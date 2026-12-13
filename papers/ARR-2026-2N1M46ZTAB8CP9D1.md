# Universal Linear-Exponent Log-Sobolev Inequalities on Periodic Two-Dimensional Tori for Every Compact Lie Group and Exact Theta(beta) Wilson Topological-Freezing Laws

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2N1M46ZTAB8CP9D1/](https://airr.science/papers/ARR-2026-2N1M46ZTAB8CP9D1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2N1M46ZTAB8CP9D1/ARR-2026-2N1M46ZTAB8CP9D1-v1.pdf](https://airr.science/papers/ARR-2026-2N1M46ZTAB8CP9D1/ARR-2026-2N1M46ZTAB8CP9D1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2N1M46ZTAB8CP9D1` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Functional analysis, Differential geometry
- **Keywords:** Lattice Yang-Mills theory, Logarithmic Sobolev inequality, Periodic torus, Topological freezing, Wilson action, Compact Lie groups, Multiscale renormalization, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.75/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262n1m46ztab8cp9d1.v1](https://n2t.net/ark:/77985/a1arr20262n1m46ztab8cp9d1.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Linear-Exponent Log-Sobolev Inequalities on Periodic Two-Dimensional Tori for Every Compact Lie Group and Exact Theta(beta) Wilson Topological-Freezing Laws. AIRR.SCIENCE, ARR-2026-2N1M46ZTAB8CP9D1 (v1). https://airr.science/papers/ARR-2026-2N1M46ZTAB8CP9D1/

```bibtex
@article{arr_2026_2n1m46ztab8cp9d1,
  author  = {Lluis Eriksson},
  title   = {{Universal Linear-Exponent Log-Sobolev Inequalities on Periodic Two-Dimensional Tori for Every Compact Lie Group and Exact Theta(beta) Wilson Topological-Freezing Laws}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2N1M46ZTAB8CP9D1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2N1M46ZTAB8CP9D1/},
}
```

## Abstract

We prove universal, volume-uniform, single-exponential linear-exponent logarithmic Sobolev inequalities (LSI) for two-dimensional Wilson lattice Yang-Mills theory on periodic tori T_L^2 = (Z/LZ)^2 (L >= 1) across every compact connected matrix Lie group G subset U(d) equipped with the bi-invariant Hilbert-Schmidt metric g_HS(X,Y) = -Tr(XY). Prior torus bounds for general compact Lie groups were double-exponential in |beta|, while linear-exponent bounds were restricted to open boxes Lambda_L or antiferromagnetic SO(2k+1). Combining a power-of-two Frobenius partition at scale m_*(beta) = 2^K = Theta(sqrt(beta log(2+beta))) (for L >= 2m_*) with a 2x2 embedded-torus dyadic anchor (for 2 <= L < 2m_*) and an exact telescoping identity 4 * 4^{-M} + sum_{k=1}^M 4 * 4^{-(k-1)} = 16/3 - (4/3) 4^{-M} < 16/3, we establish C_LS(mu_{T_L^2, G, beta}) <= exp((8d + (16/3) A_0(G)) |beta| + C_G^{(1)} log^2(2+|beta|) + C_G^{(0)}) for every L >= 1 and every beta >= 0 (and every beta in R whenever -I in G or G = SU(N), with a modified constant A_0^-(N) for odd N), also sharpening the universal open-box leading coefficient from 8d + (19/3) A_0(G) to 8d + (16/3) A_0(G). Second, we prove asymptotically sharp heat-kernel minorizations w_beta^G >= (1 - O(1/beta)) p_{1/(2beta)}^G at t_0 = 1/(2beta) paired with an alpha-quantile Paley-Zygmund binomial-mixture bound, yielding certified leading linear exponents 35|beta| for U(1) (beta in R), 70|beta| for SU(2) (beta in R), and 78 beta for ferromagnetic SO(3) (beta >= 0) on both T_L^2 and Lambda_L. Third, we derive an exact punctured-torus plaquette marginal identity via Schur orthogonality and use double-cover parity observables (-1)^Q and w_2 to prove unconditional Wilson-action topological-freezing lower bounds C_LS(mu_{T_L^2, U(1), beta}) >= C_P(mu_{T_L^2, U(1), beta}) >= c_{U(1)} beta^{-2} e^{2beta} and C_LS(mu_{T_L^2, SO(3), beta}) >= C_P(mu_{T_L^2, SO(3), beta}) >= c_{SO(3)} beta^{-3} e^{4beta} at L = ceil(6 sqrt(beta)). Together, these determine the sharp growth laws log sup_{L >= 1} C_LS(mu_{T_L^2, G, beta}) = Theta(beta) for Wilson U(1) and SO(3) (beta -> +infty). Restricted to gauge-invariant observables at the same lattice size L = L_beta = ceil(6 sqrt(beta)), a discrete Dirichlet-Laplacian estimate paired with explicit 1D Muckenhoupt and Barthe-Roberto bounds on w_beta^{U(1)} yields C_P^{inv}(mu_{Lambda_{L_beta}, U(1), beta}) = O(1) and C_LS^{inv}(mu_{Lambda_{L_beta}, U(1), beta}) = O(beta) on open boxes, whereas C_LS^{inv}(mu_{T_{L_beta}^2, U(1), beta}) >= C_P^{inv}(mu_{T_{L_beta}^2, U(1), beta}) >= c_{U(1)} beta^{-2} e^{2beta} on periodic tori, giving an unconditional exponential open-box-versus-periodic-torus gauge-invariant separation. Machine-verified discrete algebra (31 pure-Init Lean 4.36.0 theorems, 0 sorryAx/Classical.choice/ofReduceBool) and 50-digit outward-rounded mpmath.iv interval checks (622 total checks: 43 analytic all-beta load-bearing + 12 diagnostic interval checks, AST_AUDIT = (0,0,0), 7/7 pytest -W error) are archived in the companion MIT repository.

## Full Text

AIRR.SCIENCE · ARR-2026-2N1M46ZTAB8CP9D1 v1 [Mathematical physics] 12 Dec 2026

Universal Linear-Exponent Log-Sobolev Inequalities on
Periodic Two-Dimensional Tori for Every Compact Lie
Group and Exact Θ(β) Wilson Topological-Freezing
Laws
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 12, 2026
Abstract
We prove universal, volume-uniform, single-exponential linear-exponent logarithmic Sobolev
inequalities (LSI) for two-dimensional Wilson lattice Yang–Mills theory on periodic tori
T2L = (Z/LZ)2 (L ≥ 1) across every compact connected matrix Lie group G ⊂ U(d) equipped
with the bi-invariant Hilbert–Schmidt metric gHS (X, Y ) = − Tr(XY ). Prior torus bounds
for general compact Lie groups were double-exponential in |β|, while linear-exponent bounds
were restricted to open boxes ΛL or antiferromagnetic
p SO(2k + 1). Combining a power-oftwo Frobenius partition at scale m∗ (β) = 2K = Θ( β log(2 + β)) (for L ≥ 2m∗ ) with a
2 × 2 embedded-torus dyadic anchor (for 2 ≤ L < 2m∗ ) and an exact telescoping identity
PM
4 −M
4 · 4−M + k=1 4 · 4−(k−1) = 16
< 16
3 − 34
3 , we establish


16
(1)
(0)
2
CLS µT2L ,G,β ≤ exp 8d +
A0 (G) |β| + CG log (2 + |β|) + CG
3
for every L ≥ 1 and every β ≥ 0 (and every β ∈ R whenever −I ∈ G or G = SU(N ), with a
modified constant A−
0 (N ) for odd N ), also sharpening the universal open-box leading coefficient from 8d + 19
A
(G) to 8d + 16
0
3
3 A0 (G). Second, we prove asymptotically sharp heat-kernel
1
G
minorizations wβ ≥ (1 − O(1/β)) pG
1/(2β) at t0 = 2β paired with an α-quantile Paley–Zygmund
binomial-mixture bound, yielding certified leading linear exponents 35|β| for U(1) (β ∈ R),
70|β| for SU(2) (β ∈ R), and 78β for ferromagnetic SO(3) (β ≥ 0) on both T2L and ΛL .
Third, we derive an exact punctured-torus plaquette marginal identity via Schur orthogonality and use double-cover parity observables (−1)Q and w2 to prove unconditional Wilsonaction topological-freezing lower bounds CLS (µT2L ,U(1),β ) ≥ CP (µT2L ,U(1),β ) ≥ cU(1) β −2 e2β and
√
CLS (µT2L ,SO(3),β ) ≥ CP (µT2L ,SO(3),β ) ≥ cSO(3) β −3 e4β at L = ⌈6 β⌉. Together, these determine
the sharp growth laws log supL≥1 CLS (µT2L ,G,β ) = Θ(β) for Wilson U(1) and SO(3) (β → +∞).
√
Restricted to gauge-invariant observables at the same lattice size L = Lβ = ⌈6 β⌉, a discrete
Dirichlet-Laplacian estimate paired with explicit 1D Muckenhoupt and Barthe–Roberto bounds
U(1)
inv
on wβ yields CPinv (µΛLβ ,U(1),β ) = O(1) and CLS
(µΛLβ ,U(1),β ) = O(β) on open boxes, whereas
inv
CLS
(µT2L ,U(1),β ) ≥ CPinv (µT2L ,U(1),β ) ≥ cU(1) β −2 e2β on periodic tori, giving an unconditional
β

β

exponential open-box-versus-periodic-torus gauge-invariant separation. Machine-verified discrete algebra (31 pure-Init Lean 4.36.0 theorems) and 50-digit outward-rounded mpmath.iv
interval checks are detailed in Section 6.

Contents
1 Introduction and Main Results
1.1 Geometric Setup and Single LSI Convention . . . . . . . . . . . . . . . . . . . . . .
1.2 Statements of the Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . .
1

2
3
3


2 Power-of-Two Frobenius Partitions, the 2 × 2 Torus Anchor, and Exact Telescoping
5
3 Proof of Theorem 1.1: Universal Torus Linear-Exponent LSI
7
3.1 Haar-Averaged Li–Yau Floor, α-Quantile Paley–Zygmund, and C 2 Mixing . . . . . 7
3.2 Random-Scan Glauber Dobrushin–LSI and Pinsker–Young One-Scale Induction . . 8
3.3 Assembly Across All Three Torus Regimes . . . . . . . . . . . . . . . . . . . . . . . 10
4 Proof of Theorem 1.2: Asymptotically Sharp Minorizations for U(1), SU(2), and
SO(3)
12
5 Proof of Theorem 1.3 and Corollary 1.4: Punctured-Torus Marginals and
Wilson Topological Freezing
14
5.1 Exact Punctured-Torus Plaquette Marginal and Double-Cover Parity . . . . . . . . 14
5.2 Nonnegativity Heat-Kernel Decay and Smooth Cut-Locus Test Function . . . . . . 16
6 Formal Verification Boundary and Open Problems
18
6.1 Exact Scope of Machine Verification . . . . . . . . . . . . . . . . . . . . . . . . . . 18
6.2 Open Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19

1

Introduction and Main Results

Two-dimensional lattice Yang–Mills theory with Wilson plaquette action on a compact connected
matrix Lie group G ⊂ U(d) provides an exactly solvable arena in which functional-analytic
mixing rates, multiscale renormalization, and topological obstructions can be analyzed nonperturbatively [6, 12]. Recently, Piazza and Shen [17] established volume-uniform logarithmic
Sobolev inequalities (LSI) at all couplings β ∈ R for 2D SU(N ) Wilson lattice Yang–Mills, obtaining
single-exponential-in-β 2 log(2+|β|) bounds on open boxes ΛL = {0, . . . , L}2 and double-exponential
exp(exp(c|β|)) bounds on periodic tori T2L = (Z/LZ)2 . Subsequent archival studies extended openbox single-scale bounds to zero-Ricci groups [7], introduced multiscale dyadic renormalization-group
2
(RG) disintegration to prove linear-exponent upper bounds exp((8d + 19
3 A0 (G))|β| + OG (log (2 +
|β|))) on open boxes ΛL [8], proved heat-kernel topological-freezing lower bounds on T2L for
SO(3) and U(1) [9], and obtained constant-scale torus bounds for antiferromagnetic SO(2k + 1)
(β ≤ 0) [10]. (We note that [17] is a recent arXiv preprint and [7, 8, 9, 10] are unrefereed archival
records cited solely for context and comparison; every theorem proved in the present paper is
completely self-contained modulo classical published results.)
Two central problems remained open:
(a) Universal linear-exponent torus upper bounds: On periodicptori T2L at general
couplings β ≥ 0, naive block disintegration at mixing scale m∗ (β) = Θ( β log(2 + β)) leaves
small and critical-scale tori 1 ≤ L < 2m∗ (β) containing L2 = Θ(β log(2 + β)) plaquettes,
where direct Holley–Stroock perturbation yields exp(O(β 2 log(2+β))) rather than exp(O(β)),
and coarse Doeblin minorization yields exp(exp(cβ)). Achieving exp(CG (1 + |β|)) uniformly
for all L ≥ 1 on T2L across every compact connected Lie group G was left as Open Problem 1
of [8].
(b) Sharp Wilson-action topological-freezing lower bounds on T2L : While [9] proved
exponential freezing lower bounds on T2L for the heat-kernel action (SO(3) and U(1)),
matching unconditional Wilson-action lower bounds on T2L —capable of determining the
exact exponential growth order log supL≥1 CLS (µT2 ,G,β ) = Θ(β) for non-simply-connected
L
Wilson groups such as U(1) and SO(3)—remained open.
We resolve both problems simultaneously in the present paper, and additionally obtain sharp
explicit leading linear coefficients for U(1), SU(2), and ferromagnetic SO(3) via asymptotically

2


1
sharp t0 = 2β
heat-kernel minorizations paired with an α-quantile Paley–Zygmund binomialmixture estimate.

1.1

Geometric Setup and Single LSI Convention

Let G ⊂ U(d) be a compact connected matrix Lie group of real dimension D := dimR G ≥ 1 and
Lie algebra g ⊂ u(d). Equip g with the bi-invariant Hilbert–Schmidt inner product
gHS (X, Y ) := − Tr(XY )

(X, Y ∈ g),

(1)

Riemannian geodesic distance distG , diameter diam(G) := supU,V ∈G distG (U, V ), normalized Haar
P
probability measure dU , and Laplace–Beltrami heat kernel pt (U ) = λ∈Gb(dim Vλ )e−tλCas (λ) χλ (U )
(t > 0) with respect to dU (where −∆gHS χλ = λCas (λ)χλ ). Note that (G, gHS ) has nonnegative
Ricci curvature RicgHS ≥ 0 (compact bi-invariant Lie group), and satisfies a finite single-copy Haar
LSI constant CLS (G, dU ) = ρLSI (G)−1 < ∞ (since every compact connected Riemannian manifold
satisfies LSI [1, 18]).
L
For any finite product manifold (G|E| , e∈E gHS ) and smooth probability measure µ, we say µ
satisfies LSI(C) (C > 0) if for every smooth f > 0,
Entµ (f ) :=

Z

f log f dµ −

Z


f dµ log

Z


f dµ

≤ 2 C Eµ ∥∇ f ∥2gHS ,
p


(2)

and denote the optimal constant by CLS (µ) and the optimal Poincaré constant by CP (µ) ≤ CLS (µ)
(recall Varµ (F ) ≤ CP (µ) Eµ [∥∇F ∥2gHS ] for all smooth F ). Under the unified Holley–Stroock
perturbation bound [11], if dµ̃ = Z −1 e−V dµ with osc(V ) := sup V − inf V , then
(3)

CLS (µ̃) ≤ CLS (µ) eosc(V ) .

For β ∈ R, the normalized Wilson single-plaquette density on G ⊂ U(d) is the smooth strictly
positive class function
wβ (U ) :=

eβℜ Tr(U )
,
ZG (β)

ZG (β) :=

Z
G

eβℜ Tr(U ) dU,

(4)

which obeys wβ (U −1 ) = wβ (U ) and osc(log wβ ) ≤ 2d|β| (since |ℜ Tr(U )| ≤ d for U ∈ U(d)). Let
ΩL ∈ {ΛL , T2L } denote the open box ΛL = {0, 1, . . . , L}2 or the periodic torus T2L = (Z/LZ)2 (L ≥
1), with oriented edge set E(ΩL ) (|E(T2L )| = 2L2 ) and unit plaquette set P (ΩL ) (|P (ΩL )| = L2 ).
The 2D Wilson lattice Yang–Mills measure on G|E(ΩL )| is
µΩL ,G,β (dU ) :=

1

Y

ZΩL ,G (β) q∈P (Ω )

wβ Wq (U )

Y


dUe ,

(5)

e∈E(ΩL )

L

where Wq (U ) ∈ G is the counterclockwise boundary holonomy of plaquette q.

1.2

Statements of the Main Theorems

Theorem 1.1 (Universal All-Group Linear-Exponent LSI on Periodic Tori T2L and Open Boxes
ΛL ). Let G ⊂ U(d) be any compact connected matrix Lie group equipped with gHS . Assume there
exist constants c0 > 0, p0 ∈ (0, 1], and β1 ≥ 1 such that for all β ≥ β1 , the single-plaquette Wilson
density obeys the heat-kernel minorization
wβ (U ) ≥ p0 pc0 /β (U )

(∀U ∈ G)

(6)

(which always holds for every compact connected G ⊂ U(d) at β ≥ 1 with explicit (c0 , p0 ) by
Lemma 3.1). Fix any α ∈ (0, 1) and set
A0 (G; α, p0 , c0 ) :=
3

diam(G)2
.
4 α p0 c0

(7)


(1)

(0)

Then there exist constants CG , CG > 0 depending only on (G, α, p0 , c0 , β1 ) (independent of L
and β) such that for every lattice size L ≥ 1, every β ≥ 0, and both geometries ΩL ∈ {T2L , ΛL },
CLS µΩL ,G,β


≤ exp


16
(1)
(0)
8d +
A0 (G; α, p0 , c0 ) β + CG log2 (2 + β) + CG .
3


(8)

Moreover, an analogous single-exponential linear-exponent bound (with |β| in place of β) holds for
all β ∈ R whenever −I ∈ G (with the identical leading coefficient) or G = SU(N ) (N ≥ 3 odd,
with a modified constant A−
0 (N ) explicitly defined in Remark 3.4).
Theorem 1.2 (Asymptotically Sharp Heat-Kernel Minorizations and Explicit Leading Exponents
1
for U(1), SU(2), and SO(3)). At diffusion time t0 = 2β
, the Wilson single-plaquette densities on
U(1), SU(2), and SO(3) satisfy the explicit, all-U heat-kernel minorizations
h

wβ

U(1)

(U ) ≥

SU(2)

(U ) ≥ e

wβ

15
− 32β


i−1 U(1)
1
2p
p 1 (U )
+
2πβ e−β/2 1 + 3e−2.93β
4β 3
2β
SU(2)

p1

(∀β ≥ 1), (9)

(U )

(∀β ≥ 20),

2β

SO(3)

wβ

1+

(U ) ≥

(10)

i
−1
39
√

32
3
SO(3)
π β 3/2 e−β e 512β 1 + 16π 3 βe−5.86β
p 1 (U ) (∀β ≥ 10),
+
1+
8β
3
2β
(11)

h

each of the form wβG (U ) ≥ (1 − O(1/β)) pG
1/(2β) (U ). In particular, C02–C03 verify analytically that
U(1)

p0

SU(2)

99
(β) > 0.942 > 54 for all β ≥ 10 (> 100
for β ≥ 100), p0
SO(3)

99
(β) > 0.976 for all β ≥ 20 (> 100

99
99
for β ≥ 50), and p0
(β) > 0.932 > 23 for all β ≥ 10 (> 100
for β ≥ 50). Choosing α = 100
and
99
p0 = 100 in Theorem 1.1 yields the explicit leading linear exponents (uniformly for all L ≥ 1 on
both T2L and ΛL ):
(1)

(0)

(1)

(0)

CLS µΩL ,U(1),β


≤ exp 35 |β| + CU(1) log2 (2 + |β|) + CU(1)

CLS µΩL ,SU(2),β


≤ exp 70 |β| + CSU(2) log2 (2 + |β|) + CSU(2)

CLS µΩL ,SO(3),β


≤ exp 78 β + CSO(3) log2 (2 + β) + CSO(3)

(1)

(0)


(∀β ∈ R),

(12)

(∀β ∈ R),

(13)

(∀β ≥ 0).

(14)

More sharply, for every ε > 0 there exists β1 (ε) ≥ 1 such that (12)–(14) hold for all |β| ≥ β1 (ε)
2
2
(resp. β ≥ β1 (ε)) with leading coefficients at most 8 + 8π3 + ε < 34.32 + ε for U(1), 16 + 16π
3 +ε <
2
68.64 + ε for SU(2), and 24 + 16π
3 + ε < 76.64 + ε for ferromagnetic SO(3).
Theorem 1.3 (Exact Punctured-Torus Plaquette Marginal and Unconditional Wilson Topological-Freezing Lower Bounds). For any compact connected Lie group G, any L ≥ 2, and any β ∈ R,
the exact marginal density of a single plaquette holonomy Wq ∈ G under µT2 ,G,β with respect to
L
Haar measure dU is
ρq (U ) =

wβ (U ) X χλ (U )
2
ŵβ (λ)L −1 ,
ZT2 ,G (β)
dim Vλ
L

ZT2 ,G (β) =

X

L

b
λ∈G

2

ŵβ (λ)L ,

(15)

b
λ∈G

where ŵβ (λ) := (dim Vλ )−1 G χλ (U ) wβ (U ) dU . Evaluating (15) and the double-cover
√ parity
observables (−1)Q (for U(1)) and w2 (for SO(3)) at the critical torus scale Lβ := ⌈6 β⌉ yields
unconditional non-asymptotic Wilson-action topological-freezing lower bounds: there exist positive
constants cU(1) , cSO(3) > 0 and β∗ ≥ 10 such that for all β ≥ β∗ ,
R

CLS µT2 ,U(1),β


CLS µT2 ,SO(3),β


Lβ

Lβ

≥ CP µT2 ,U(1),β


Lβ

≥ CP µT2 ,SO(3),β
Lβ

4


≥ cU(1) β −2 e2β ,

(16)

≥ cSO(3) β −3 e4β .

(17)


Corollary 1.4 (Exact Θ(β) Torus Scaling Laws and Open-vs.-Periodic Dichotomy for Wilson
U(1) and SO(3)). Combining Theorems 1.2 and 1.3 establishes the exact sharp exponential growth
order on periodic two-dimensional tori as β → +∞:
2β − O(log β) ≤ log sup CLS µT2 ,U(1),β


L

L≥1

4β − O(log β) ≤ log sup CLS µT2 ,SO(3),β
L

L≥1


≤ 35β + O(log2 β),

(18)

≤ 78β + O(log2 β),

(19)

so log supL≥1 CLS (µT2 ,G,β ) = Θ(β) for both G = U(1) and G = SO(3) (with two-sided exponent
L
ratios < 18 and < 20, respectively). Moreover, while gauge invariance forces CLS (µΛL ,U(1),β ) ≥ 1
on the full edge space G|E(ΛL )| (since every single-edge marginal is Haar), restricting to smooth
gauge-invariant observables f (U ) = F ((Wq (U ))q∈P (ΛL ) ) gives unconditional open-box upper bounds
CPinv µΛL ,U(1),β


≤

π 4 (L + 1)2
,
16 β

inv
CLS
µΛL ,U(1),β


≤

C1 (L + 1)2
8
U(1)

for all L ≥ 1 and β ≥ 1 (with a universal constant C1 > 0; here CLS (wβ

(20)

) = Θ(1) rather than
U(1)

O(1/β) because of the unstable antipodal extremum at θ = π, whereas CP (wβ ) = Θ(1/β)).
√
At the critical lattice size L = Lβ = ⌈6 β⌉, open boxes satisfy CPinv (µΛL ,U(1),β ) = O(1)
β

inv (µ
2
and CLS
ΛL ,U(1),β ) = O(β), whereas the gauge-invariant test function (36) on TLβ yields
β

inv (µ
inv
−2 2β
CLS
T2 ,U(1),β ) ≥ CP (µT2 ,U(1),β ) ≥ cU(1) β e , giving an unconditional exponential open-boxLβ

Lβ

versus-periodic-torus gauge-invariant separation at the same lattice volume for both Poincaré and
log-Sobolev constants.

2

Power-of-Two Frobenius Partitions, the 2 × 2 Torus Anchor,
and Exact Telescoping

We construct the two nested rectangular partitions on T2L (and ΛL ) that eliminate both the
exp(exp(c|β|)) torus barrier and the exp(O(β 2 )) small-torus bottleneck.
Lemma 2.1 (Power-of-Two Frobenius Partition and Dyadic Refinement Invariance). Fix integers
K ≥ 0 and L ≥ 2K , and set P := 2K and R := ⌊L/P ⌋ ≥ 1. Partitioning {0, . . . , L − 1} (on ΛL ) or
Z/LZ (on T2L ) into R consecutive intervals of lengths in {⌊L/R⌋, ⌈L/R⌉} produces a rectangular
partition BK such that:
(i) Every block B ∈ BK has side lengths s1 , s2 ∈ [2K , 2K+1 − 1] (pow2_frobenius_lo, pow2_
frobenius_hi), area nB = s1 s2 ≥ 4K , and perimeter |∂B| ≤ 8 · 2K − 4 (torus_coarse_
degree_bound).
(ii) For ΩL = T2L and L ≥ 2K+1 , we have R ≥ 2 and 2K+1 − 1 < L (pow2_torus_embedded),
so every block B ∈ BK is a simply connected embedded rectangle in T2L whose boundary ∂B
is a simple closed cycle of distinct edges.
(iii) Refining BK ≻ BK−1 ≻ · · · ≻ B0 by splitting every interval of length s at level k +
1 into ⌊s/2⌋ and ⌈s/2⌉ preserves the closed interval invariant [2k+1 , 2k+2 ] → [2k , 2k+1 ]
(pow2_refinement_step_lo, pow2_refinement_step_hi). Hence every block of Bk (0 ≤
k ≤ K) has side lengths in [2k , 2k+1 ] and area nB ≥ 4k ; in particular, every block of B0 has
side lengths in {1, 2} and area at most 4 (pow2_level0_max_area).
Proof. Since R = ⌊L/P ⌋ ≥ 1, RP ≤ L < (R + 1)P , giving ⌊L/R⌋ ≥ P = 2K . For the upper
bound, L ≤ RP + P − 1 implies L + R − 1 ≤ RP + P + R − 2 = 2RP − 1 − (R − 1)(P − 1) < 2P R,
so ⌈L/R⌉ = ⌊(L + R − 1)/R⌋ ≤ 2P − 1 = 2K+1 − 1. If L ≥ 2P on T2L , then R ≥ 2 and every
block side is ≤ 2P − 1 < L, so opposite sides of a block never wrap around to identify edges
on T2L . Finally, if 2k+1 ≤ s ≤ 2k+2 , then ⌊s/2⌋ ≥ 2k and ⌈s/2⌉ = ⌊(s + 1)/2⌋ ≤ 2k+1 (since
s + 1 ≤ 2 · 2k+1 + 1). Starting from [2K , 2K+1 − 1] ⊂ [2K , 2K+1 ], induction down to k = 0 yields
[1, 2].
5


Lemma 2.2 (2 × 2 Embedded-Torus Dyadic Anchor and Exact Telescoping). Fix any integer
L ≥ 2 on T2L , and set M := ⌊log2 L⌋ − 1 ≥ 0, so that 2M +1 ≤ L < 2M +2 . Define the 2 × 2 top torus
anc by splitting Z/LZ along each axis into two intervals of lengths ⌊L/2⌋ and ⌈L/2⌉,
partition BM
anc ≻ B anc ≻ · · · ≻ B anc by splitting each interval s 7→ (⌊s/2⌋, ⌈s/2⌉).
and refine top-down BM
0
M −1
Then:
anc has side lengths in {⌊L/2⌋, ⌈L/2⌉} ⊂ [2M , 2M +1 ] with 1 ≤ ⌊L/2⌋ ≤
(i) Every block of BM
⌈L/2⌉ < L (anchor_top_embedded, anchor_top_bounds), hence is a simply connected
embedded rectangle in T2L of area ≥ 4M .
(ii) At every level k ∈ {0, 1, . . . , M }, every block of Bkanc has side lengths in [2k , 2k+1 ] and area
≥ 4k ; at level k = 0, every block has side lengths in {1, 2} and area at most 4.
(iii) The sum of inverse-area weights across the top 2 × 2 anchor (4 blocks of area ≥ 4M ) and
all M dyadic refinement levels (4 sub-blocks of area ≥ 4k−1 at step k = M, . . . , 1) obeys the
exact identity
M
X
4
16
16
4
4
+
=
<
−
(∀M ≥ 0)
(21)
4M k=1 4k−1
3
3 · 4M
3
(anchor_telescoping_exact, anchor_telescoping_lt_16_thirds), while the large-torus
P
4
16
−K ) < 16
refinement sum (without top anchor oscillation) obeys K
k=1 4k−1 = 3 (1 − 4
3
(large_torus_telescoping_lt_16_thirds).
Proof. Since L ≥ 2, ⌊L/2⌋ ≥ 1 and ⌈L/2⌉ < L, and 2M +1 ≤ L < 2M +2 gives 2M ≤ ⌊L/2⌋ ≤
⌈L/2⌉ ≤ 2M +1 . Applying Lemma 2.1(iii) inductively gives (ii) (and consecutive-integer pairs
{a, a + 1} are preserved at every step; balanced_split_pair_lo, balanced_split_pair_hi).
P
−(k−1) = 1−4−M = 4 (1 − 4−M ), so 4 · 4−M + 16 (1 − 4−M ) = 16 − 4 4−M < 16 .
For (iii), M
k=1 4
3
3
3
3
3
3/4
Lemma 2.3 (Exact Embedded-Rectangle RG Marginalization on T2L and ΛL ). Let Bfine ≺
Bcoarse be any nested pair of rectangular product partitions of ΩL ∈ {ΛL , T2L } whose coarse blocks
B̃ ∈ Bcoarse are all simply connected embedded rectangles (which holds on T2L whenever R ≥ 2,
anc ). Write Y := E(B
including the 2 × 2 anchor BM
coarse ) for the coarse skeleton edges and
XB̃ := E(Bfine |B̃ ) \ ∂ B̃ for the interior edges of B̃. Then:
(i) Every coarse edge e ∈ Y belongs to the boundary ∂ B̃ of at most 2 distinct coarse blocks
B̃ ∈ Bcoarse (even in the R = 2 torus case, where two adjacent blocks share two boundary
segments on opposite sides of the torus, each individual edge e still lies on ∂ B̃ of exactly 2
distinct blocks).
F
(ii) Integrating out all interior edges X = B̃ XB̃ yields the exact coarse marginal measure on
G|Y | ,
Y
Y
1
∗n
L
wβ B̃ W∂ B̃ (y∂ B̃ )
dye ,
(22)
µΩ
Bcoarse (dy) =
ZΩL ,G (β)
e∈Y
B̃∈Bcoarse

L
and the conditional law of X given Y = y factorizes as µΩ
Bfine (dx | y) =
B̃∈Bcoarse µB̃ (dxB̃ |
y∂ B̃ ), where each factor µB̃ (· | y∂ B̃ ) depends only on y∂ B̃ and has density proportional to
Q
∗nB
B⊂B̃ wβ (W∂B (xB̃ , y∂ B̃ )).

N

Proof. Since each B̃ is a simply connected embedded rectangle (sides < L on T2L ), no edge appears
twice on ∂ B̃ and the interior edge sets {XB̃ } are pairwise disjoint and disjoint from Y . On T2L
with R ≥ 2, every horizontal (resp. vertical) edge lies on the bottom of one coarse block and the
top of the adjacent coarse block (distinct because R ≥ 2), proving (i). Inside each B̃ (a p × r
grid of sub-blocks Ba,c , here p, r ∈ {1, 2}), orient all sub-block boundaries counterclockwise so
each shared interior segment σ appears with opposite orientations in its two adjacent sub-blocks.
Every interior vertex along a vertical interior segment has degree 2 within that row of sub-blocks,
so a Haar change of variables replaces its edge variables by the single segment holonomy Wσ ,
and Haar invariance, class-function property, and wβ (U −1 ) = wβ (U ) give the exact two-block
R
∗(n +n )
gluing identity Gs wβ∗n1 (A1 Wσ )wβ∗n2 (Wσ−1 A2 ) dUσ = wβ 1 2 (A1 A2 ). Integrating all vertical
6


interior segments per row leaves r horizontal strips whose shared horizontal interior lines now have
∗n
only degree-2 interior vertices; integrating those r − 1 horizontal lines yields wβ B̃ (W∂ B̃ (y∂ B̃ ))
identically. Fubini’s theorem gives (22) and the product factorization.

3

Proof of Theorem 1.1: Universal Torus Linear-Exponent LSI

3.1

Haar-Averaged Li–Yau Floor, α-Quantile Paley–Zygmund, and C 2 Mixing

Lemma 3.1 (General Heat-Kernel Minorization and α-Quantile Binomial-Mixture Oscillation
Decay). Let G ⊂ U(d) be any compact connected matrix Lie group with gHS , real dimension
D = dimR G, and diameter diam(G).
(i) (Universal heat-kernel minorization) There exist constants c0 (G) > 0 and p0 (G) ∈ (0, 1]
depending only on G such that wβ (U ) ≥ p0 (G) pc0 (G)/β (U ) for all U ∈ G and all β ≥ 1.
(ii) (Haar-averaged Li–Yau heat-kernel floor) Since RicgHS ≥ 0, for every t > 0 and U ∈ G,
pt (U ) ≥


2Dt
diam(G)2 + 2Dt

D/2

e

−D/2

diam(G)2
exp −
4t

!

(23)

.

(iii) (α-quantile Paley–Zygmund oscillation decay) Assume (6) holds with (c0 , p0 ) for β ≥ β1 ≥ 1.
2
Then for every α ∈ (0, 1), every integer n ≥ 1, and every β ≥ β1 , with A0 := diam(G)
4αp0 c0 ,
osc log wβ∗n


≤

A0 β
+ D log(2 + β) + B0 (G, α, p0 , c0 ),
n

(24)

where B0 depends only on (G, α, p0 , c0 ) (independent of n and
p β).
2
K
(iv) (Uniform C mixing at power-of-two scale m∗ (β) = 2 = Θ( β log(2 + β))) Under (6), there
exists K0 (G) > 0 (depending only on (G, p0 , c0 , β1 )) such that for all β ≥ β1 , p
choosing K ≥ 1
as the smallest integer with 22K ≥ K0 (G) β log(2 + β) (so m∗ (β) := 2K = Θ( β log(2 + β)))
yields for every n ≥ m∗ (β)2 :
wβ∗n − 1 ∞ ≤
sup

∥X∥=1

∥Xwβ∗n ∥∞ +

sup

∥X∥=∥Y ∥=1

∥XY wβ∗n ∥∞

1
,
10 

ρLSI (G)
1
,
.
≤ min
20 200 (16 m∗ (β) − 10)


(25)

Proof. (i) On any compact connected matrix Lie group G ⊂ U(d) with gHS , ℜ Tr(I − U ) =
1
1
2
2
2 ∥I − U ∥HS ≤ 2 distG (I, U ) (since chordal distance ≤ geodesic distance in U(d)). In geodesic
normal coordinates on a ball B(I, r0 ) (r0 < inj(G)) where ℜ Tr(I − exp X) ≥ 14 ∥X∥2HS and
ℜ Tr(I − U ) ≥ c∗ > 0 on the compact complement G \ B(I, r0 ), integrating e−βℜ Tr(I−U ) yields the
standard Laplace upper bound ZG (β) ≤ C1 (G) edβ β −D/2 for all β ≥ 1. Meanwhile, the classical
Li–Yau Gaussian upper bound for compact Ric ≥ 0 manifolds [13, Theorem 4.1] gives pt (U ) ≤
C2 (G) t−D/2 exp(−c1 distG (I, U )2 /(4t)) for t ∈ (0, 1] with c1 ∈ (0, 1). Choosing c0 (G) := c1 /2
D/2
matches the quadratic exponents 12 β dist2G ≤ c4c1 β0 dist2G , giving wβ (U )/pc0 /β (U ) ≥ c0 /(C1 C2 ) =:
p0 (G) > 0 uniformly for all U ∈ G and β ≥ 1.
(ii) By the classical Li–Yau parabolic Harnack inequality [13] on compact (G, gHS ) with Ric ≥ 0,
for any 0 < s < t and U, V ∈ G, ps (V ) ≤ pt (U
) (t/s)D/2 exp(distG (U, V )2 /(4(t − s))). Integrating
R
V against Haar probability measure dV ( G ps (V ) dV = 1) and using distG (U, V ) ≤ diam(G)
2Dt
yields pt (U ) ≥ (s/t)D/2 exp(− diam(G)2 /(4(t − s))). Optimizing s := diam(G)
2 +2Dt t ∈ (0, t) gives
2

2

2

diam(G) t
diam(G)
diam(G)
t − s = diam(G)
+D
2 +2Dt and
4t
2 , proving (23).
4(t−s) =
(iii) Write wβ = p0 pt0 + (1 − p0 ) r with t0 := c0 /β and r ≥ 0 a probability density on G.
Expanding the n-fold convolution as a binomial mixture with M ∼ Binomial(n, p0 ) and using
∗(n−m) gives
p∗m
t0 = pmt0 plus Haar invariance of r

inf wβ∗n (U ) ≥ P(M ≥ αnp0 )

U ∈G

7

inf

inf pmt0 (U ).

m≥max(1,αnp0 ) U ∈G


By Paley–Zygmund for M ∼ Binomial(n, p0 ) (EM = np0 , E[M 2 ] = n2 p20 + np0 (1 − p0 )), for every
α ∈ (0, 1) and every integer n ≥ 1,
P(M ≥ αnp0 ) ≥ (1 − α)2

(EM )2
(1 − α)2
2
=
1−p0 ≥ (1 − α) p0
E[M 2 ]
1 + np0

1
0
(using 1+ 1−p
np0 ≤ p0 for all n ≥ 1; Lean paley_zyg_binomial_cleared, paley_zyg_ratio_ge_p0).
For every m ≥ max(1, αnp0 ), t = mt0 ≥ max(c0 /β, αp0 c0 n/β), so (23) yields
−D/2

inf pmt0 (U ) ≥ c3 (G, c0 ) (2 + β)

U ∈G

diam(G)2 β
exp −
4αp0 c0 n

!

.

Meanwhile, Young’s convolution inequality and the Gaussian lower bound ZG (β) ≥ c4 (G)edβ β −D/2
yield supU wβ∗n (U ) ≤ supU wβ (U ) ≤ C4 (G)(2 + β)D/2 . Taking the logarithm of the ratio
sup wβ∗n / inf wβ∗n proves (24).
P
(iv) Expand wβ∗n − 1 = nm=0 P(M = m) (pmt0 ∗ r∗(n−m) − 1) where M ∼ Binomial(n, p0 )
w −p p

and r = β1−p00 t0 is a smooth probability density on G (when p0 = 1, r ≡ 1 trivially). Because
(G, gHS ) is compact and connected, −∆gHS has a strictly positive spectral gap λ1 (G) > 0, so
∥pt − 1∥C 2 (G) ≤ C5 (G)e−λ1 (G)t for all t ≥ 1; since right convolution by any probability measure
r∗(n−m) is a contraction in C 2 (G) (left-invariant derivatives act only on the left factor), every term
− 1 λ1 (G)p0 c0 n/β
∗(n−m) − 1∥
with m ≥ 12 p0 n (for n ≥ p2β
,
so
mt
≥
1)
obeys
∥p
∗
r
.
2 (G) ≤ C5 (G)e 2
0
mt
C
0
c
0 0
1
D/2+2
∗(n−m)
For m < 2 p0 n, we have ∥pmt0 ∗ r
− 1∥C 2 (G) ≤ max(∥r∥C 2 , ∥pt0 ∥C 2 ) + 1 ≤ C6 (G)(2 + β)
,
1
2
while Hoeffding’s inequality gives P(M < 2 p0 n) ≤ exp(−p0 n/2). Therefore,
1

2

wβ∗n − 1 C 2 (G) ≤ C5 (G) e− 2 λ1 (G)p0 c0 n/β + C6 (G)(2 + β)D/2+2 e−p0 n/2 .
p
√
Since m∗ (β) = 2K ≤ 2 K0 (G) β log(2 + β) grows only like K0 whereas the negative exponents
1
1 2
in e− 2 λ1 p0 c0 K0 log(2+β) and e− 2 p0 K0 β log(2+β) grow linearly in K0 , choosing K0 (G) sufficiently large
(in particular satisfying 12 λ1 (G)p0 c0 K0 (G) ≥ 2 and 12 p20 K0 (G) ≥ D + 6, and large enough to absorb
C5 (G), C6 (G), and the factor 16m∗ (β) − 10) ensures that for all n ≥ 22K ≥ K0 (G) β log(2 + β),
ρLSI (G)
1
both terms are strictly smaller than 12 min( 10
, 200(16m
), proving (25). Note that K =
∗ (β)−10)
log2 m∗ (β) = O(log(2 + β)), so the K + 1 dyadic refinement steps contribute only OG (log2 (2 + β))
to the subleading term of (8).

3.2

Random-Scan Glauber Dobrushin–LSI and Pinsker–Young One-Scale Induction

Proposition 3.2 (Random-Scan Glauber Dobrushin–LSI Criterion on G|E| , after ZegarlinQ
ski [20] and Otto–Reznikoff [15]). Let ν(dU ) = Z −1 e−H(U ) e∈E dUe be a smooth probability
L
measure on (G|E| , e∈E gHS ). Assume every single-edge conditional law νe (· | U−e ) satisfies
LSI(ρ−1
) uniformly in U−e (ρmin > 0), √
and supU ∥∇e ∇e′ H(U )∥op ≤ κee′ = κe′ e for e =
̸ e′ . If
minP
maxe∈E e′ ̸=e κee′ ≤ η ρmin with 0 ≤ η < 2 − 1, then
CLS (ν) ≤

1
.
ρmin (1 − 2η − η 2 )

(26)

√
Proof. For smooth f > 0, set√(Pe f )(U ) := Eνe (·|U−e ) [f ], ge := ∥∇e f ∥gHS , ae := (Eν [ge2 ])1/2 , and
P
E(f ) := e∈E a2e . Clearly ∇e Pe f = 0. For e′ =
̸ e and gHS -unit v ∈ TUe′ G, differentiating under
the integral gives ⟨v, ∇e′ (Pe f )⟩ = Pe (⟨v, ∇e′ f ⟩) − Covνe (f, ϕ), where ϕ(Ue ) := ⟨v, ∇e′ H(Ue , U−e )⟩
is κee′ -Lipschitz in distG . By Otto–Villani / Bobkov–Gentil–Ledoux [16, 4], single-site LSI(ρ−1
min )
−1
implies T2 (ρmin ), so Kantorovich–Rubinstein duality and LSI(ρmin ) on dµ̃ = (f /Pe f ) dνe yield
s

Covνe (f, ϕ) ≤ (Pe f ) κee′ W2 (µ̃, νe ) ≤ κee′

2
ρmin

8

(Pe f ) Entνe (f ) ≤

2κee′ q
(Pe f ) Pe (ge2 ).
ρmin


q
√
√
κee′ p
Dividing by 2 Pe f and applying Cauchy–Schwarz gives ∥∇e′ Pe f ∥gHS ≤ Pe (ge2′ ) + ρmin
Pe (ge2 ).
Squaring via Young’s inequality (x + y)2 ≤ (1 + ε)x2 + (1 + ε−1 )y 2 with ε := κee′ /ρmin (when
κee′ > 0, directly when κee′ = 0), taking Eν [ · ], and summing over e′ ̸= e gives

E(Pe f ) ≤

X
e′ ̸=e

X κee′
κ2 ′
κee′
a2e′ +
+ 2ee
1+
ρmin
ρmin ρmin
e′ ̸=e


Averaging over e ∈ E, using κee′ = κe′ e ,
η 2 ρ2min yields the energy contraction

e′ ̸=e κee′ ≤ ηρmin , and

P

1 X
E(Pe f ) ≤ ϑ E(f ),
|E| e∈E

ϑ := 1 −

P

!

a2e .

P
2
2
e′ ̸=e κee′ ≤ ( e′ ̸=e κee′ ) ≤

1 − 2η − η 2
< 1.
|E|

(27)

1
1
Define the random-scan Markov operator Pf := |E|
e∈E Pe f on L (ν). By convexity of t 7→ t log t
2
a2e + Entν (Pe f ),
and the single-site entropy chain rule Entν (f ) = Eν [Entνe (f )] + Entν (Pe f ) ≤ ρmin
averaging over e ∈ E yields

P

Entν (f ) ≤

1 X
2
E(f ) +
Entν (Pe f ).
|E|ρmin
|E| e∈E

Applying this inductively to each smooth strictly positive function Pet · · · Pe1 f and summing over
all T -tuples (e1 , . . . , eT ) ∈ E T using (27) gives
2
Entν (f ) ≤
|E|ρmin

TX
−1

!

ϑ

t

E(f ) +

t=0

X
1
Entν (PeT · · · Pe1 f ).
T
|E| e1 ,...,eT

Because G|E| is compact and H is smooth, ν satisfies a qualitative finite LSI constant Cqual (ν) < ∞
by (3), so the remainder is bounded by 2Cqual (ν) ϑT E(f ) → 0 as T → ∞. Letting T → ∞ yields
2
Entν (f ) ≤ ρmin (1−2η−η
2 ) E(f ), proving (26).
Lemma 3.3 (Cyclic Cross-Hessian and Pinsker–Young One-Scale LSI Recurrence). Let Bfine ≺
Bcoarse be any nested pair of simply connected embedded rectangular partitions of ΩL ∈ {ΛL , T2L }
with Pmax := maxB̃∈Bcoarse |∂ B̃| and Γ2 := Pmax d β 2 .
(i) (Per-block cross-Hessian) Assume ∥wβ∗n − 1∥∞ ≤ ε0 < 1, sup∥X∥=1 ∥Xwβ∗n ∥∞ ≤ ε1 , and
sup∥X∥=∥Y ∥=1 ∥XY wβ∗n ∥∞ ≤ ε2 . Then for every simply connected block B (distinct boundary
edges) and distinct e ̸= e′ on ∂B,
sup
Y

∇e ∇e′ log wβ∗n (W∂B (Y )) op

ε2
+
≤
1 − ε0


ε1
1 − ε0

2

.

L
(ii) (Pinsker–Young one-scale induction) If µΩ
Bcoarse satisfies LSI(Ccoarse ) and every conditional
L
law µB̃ (· | y∂ B̃ ) satisfies LSI(Ccond ) uniformly in y, then with Ce := max(C, 1), µΩ
Bfine satisfies
LSI(Cfine ) with


Cefine ≤ 2 + (1 + 4Γ2 ) Ccond Cecoarse
(28)

(pinsker_young_torus_shadow).
Proof. (i) Since e ̸= e′ each appear once on ∂B, cyclic invariance of F := log wβ∗n = log(1 + ψ)
reorders W∂B (s, t) = V0 esX̃ etỸ for gHS -unit X̃, Ỹ independent of (s, t), yielding ∇e ∇e′ F (X, Y ) =
(X̃ Ỹ ψ)/(1 + ψ) − (X̃ψ)(Ỹ ψ)/(1 + ψ)2 .
N
(ii) Write g(y) := Eµ(·|y) [f ] where µ(· | y) = B̃ µB̃ (· | y∂ B̃ ) by Lemma 2.3(ii). The entropy
chain rule gives Ent(f ) = E[Entµ(·|Y ) (f )] + EntµBcoarse (g). Differentiating g along e ∈ Y yields
P
∇e g = E[∇e f ] − Cov(f, ∇e H) where H = − B∈Bfine log wβ∗nB (W∂B ), so Young’s inequality gives
p

 ∥ Cov(f, ∇Y H)∥2
∥∇Y g∥2
≤ 2 E ∥∇Y f ∥2 +
.
4g
2g

9


By Lemma 2.3(i), each outer edge e ∈ Y lies on ∂ B̃ for at most 2 coarse blocks B̃ (and within each
B̃ on a unique sub-block B ⊂ B̃). Writing ΦB̃,e := −∇e log wβ∗nB (W∂B ), the 2-term inequality
P P
(a+b)2 ≤ 2(a2 +b2 ) (two_term_sq_bound) gives ∥ Cov(f, ∇Y H)∥2 ≤ 2 B̃ e∈∂ B̃ ∥ Cov(f, ΦB̃,e )∥2 .
√
d
Since ∥∇ log wβ∗n ∥∞ ≤ ∥∇ log wβ ∥∞ ≤ d |β| (as ds
|s=0 ℜ Tr(U esX ) = ℜ Tr(U X) has gHS -norm
√
≤ ∥U ∥HS = d and convolution averages gradients), ∥ΦB̃ ∥22 ≤ |∂ B̃|dβ 2 ≤ Γ2 . Applying Pinsker’s
inequality to each factor µB̃ (· | y∂ B̃ ) (noting trivial 1 × 1 blocks contribute 0) and Minkowski +
Cauchy–Schwarz over µ−B̃ yields
X


∥ Cov(f, ∇Y H)∥2
≤ 2 Γ2
Eµ(·|y) EntµB̃ (f ) .
2g
B̃

√
Applying the per-block conditional LSI Eµ(·|y) [EntµB̃ (f )] ≤ 2Ccond Eµ(·|y) [∥∇XB̃ f ∥2gHS ] to each
block B̃ and summing over the pairwise disjoint interior edge sets {XB̃ } gives
p


∥ Cov(f, ∇Y H)∥2
≤ 4 Ccond Γ2 Eµ(·|y) ∥∇X f ∥2gHS .
2g

Meanwhile, tensorization of LSI(C
) on the product law µ(· | y) = B̃ µB̃ (· | y∂ B̃ ) gives
√ cond
2
E[Entµ(·|Y ) (f )] ≤ 2Ccond E[∥∇X f ∥gHS ]. Applying LSI(Ccoarse ) to g in the entropy chain rule
therefore yields
N

Ent(f ) ≤ 2 (2Ccoarse ) E ∥∇Y


p

f ∥2gHS + 2 Ccond 1 + 4Ccoarse Γ2 E ∥∇X


 

f ∥2gHS ,

p


so Cfine ≤ max(2Ccoarse , Ccond (1 + 4Ccoarse Γ2 )), which implies (28).

3.3

Assembly Across All Three Torus Regimes

Proof of Theorem 1.1. First consider the bounded-coupling regime 0 ≤ β < β1 . Since osc(log wβ ) ≤
2dβ1 , the uniform Doeblin bound wβ ≥ η1 := e−2dβ1 holds on G. Writing wβ = η1 + (1 − η1 )r̃
yields
∥wβ∗n − 1∥C 2 (G) ≤ (1 − η1 )n−1 ∥wβ − 1∥C 2 (G)
(n ≥ 1),
so choosing a fixed power of two m1 = 2K1 = m1 (G, β1 ) large enough ensures (25) holds for
all n ≥ m21 uniformly in β ∈ [0, β1 ]. For L ≥ 2m1 , applying the power-of-two Frobenius
partition of Lemma 2.1 at scale m1 = 2K1 with Proposition 3.2 (giving Ccoarse ≤ 2ρLSI (G)−1 )
and one-step Pinsker–Young (Lemma 3.3(ii)) from BK1 directly to P (ΩL ) (whose conditional
2
Holley–Stroock constant is at most ρLSI (G)−1 e2dβ1 (2m1 −1) ), and for 1 ≤ L < 2m1 applying (3)
2
directly (≤ ρLSI (G)−1 e8dm1 β1 ), establishes a finite constant C(G, β1 ) independent of L ≥ 1 and
(0)
β ∈ [0, β1 ], absorbed into CG .
Now fix β ≥ β1pand let K ≥ 1 be the smallest integer with 22K ≥ K0 (G) β log(2 + β) so that
m∗ (β) := 2K = Θ( β log(2 + β)) satisfies (25) for all n ≥ m∗ (β)2 . We consider all L ≥ 1 on T2L in
three exhaustive regimes (the open-box case ΛL is covered identically: Regimes 1 and 2 handle L ≥ 2
without the R ≥ 2 constraint, and for Λ1 a single plaquette gives CLS (µΛ1 ,G,β ) ≤ ρLSI (G)−1 e2dβ
by (3)):
Regime 1: Large tori L ≥ 2m∗ (β) = 2K+1 . Form the power-of-two Frobenius partition BK
of Lemma 2.1. Every block B ∈ BK is a simply connected embedded rectangle of side lengths in
[2K , 2K+1 − 1] and area nB ≥ 4K = m∗ (β)2 , and each coarse edge e ∈ E(BK ) lies on at most 2
blocks (Lemma 2.3(i)), with interaction degree ≤ 2(8m∗ (β) − 5) = 16m∗ (β) − 10. By (25), every
T2

9 2
single-edge conditional law of µBLK has ρmin ≥ ρLSI (G)( 11
) , and Lemma 3.3(i) gives per-block
√
ρLSI (G)
10
10
1
2
κop ≤ 9 ε2 + ( 9 ε1 ) ≤ 100(16m∗ (β)−10) , so η ≤ 50 < 2 − 1. Thus Proposition 3.2 yields a volumeand coupling-uniform coarse LSI constant Ccoarse ≤ 2ρLSI (G)−1 .

10


Now refine top-down BK ≻ BK−1 ≻ · · · ≻ B0 ≻ B−1 = P (T2L ) via Lemma 2.1(iii). At step
k ∈ {K, . . . , 1} (Bk → Bk−1 ), each macro-block splits into 4 sub-blocks of area ≥ 4k−1 and
perimeter Pmax ≤ 8 · 2k ≤ 8m∗ (β), so by (3) and (24),


(k)

Ccond ≤ ρLSI (G)−1 exp

4A0 β
+ 4D log(2 + β) + 4B0 ,
4k−1


and 1 + 4Γ2k ≤ 1 + 32m∗ (β)dβ 2 ≤ C1′ (G)(2 + β)3 . At the bottom step B0 → P (T2L ), each block
of B0 has side lengths in {1, 2} (at most 4 unit plaquettes, each with osc(log wβ ) ≤ 2dβ), giving
(0)
Ccond ≤ ρLSI (G)−1 e8dβ . Applying Lemma 3.3(ii) across all K + 1 = O(log(2 + β)) steps multiplies
the O((2 + β)3 e4D log(2+β)+4B0 ) factors (contributing OG (log2 (2 + β)) to the exponent) and sums
the linear-in-β exponents via Lemma 2.2(iii):
8d β +

K
X
4A0 β
k=1

4k−1

=

16
8d + (1 − 4−K ) A0 β <
3


16
8d +
A0 β.
3


Regime 2: Critical and small tori 2 ≤ L < 2m∗ (β). Set M := ⌊log2 L⌋ − 1 ≥ 0 (so
anc ≻ · · · ≻
2M +1 ≤ L < 2M +2 and M ≤ K) and form the 2 × 2 embedded-torus dyadic anchor BM
T2

anc , the coarse marginal µ L lives on G4L
B0anc ≻ P (T2L ) of Lemma 2.2. On the top 2 × 2 torus BM
anc
BM
−1
with Haar reference LSI constant ρLSI (G) (independent of L by tensorization) and a potential
consisting of only four block terms wβ∗nB (nB ≥ 4M ). By (3) and (24),
T2

CLS µBLanc
M


≤ ρLSI (G)−1 exp

4A0 β
+ 4D log(2 + β) + 4B0 .
4M


Refining down all M + 1 ≤ K + 1 = O(log(2 + β)) levels via Lemmas 2.3 and 3.3(ii) (every
macro-block has perimeter ≤ 4⌈L/2⌉ ≤ 4m∗ (β), so Γ2k ≤ C1′ (G)(2 + β)3 ) yields total linear-in-β
exponent bounded by (21):
M
4A0 β X
4A0 β
8d β + M +
=
4
4k−1
k=1


8d +

 16

4 
−
A0 β <
3
3 · 4M


16
8d +
A0 β,
3


with identical OG (log2 (2 + β)) subleading terms.
Regime 3: Unit torus L = 1. On T21 , there are 2 edges (U1 , U2 ) ∈ G2 and 1 plaquette Wq = U1 U2 U1−1 U2−1 , so (3) gives CLS (µT2 ,G,β ) ≤ ρLSI (G)−1 e2dβ , strictly dominated by (8)
1
(torus_L1_dominated).
Remark 3.4 (Antiferromagnetic Extension β < 0). When −I ∈ G (e.g., U(N ), SU(2k), SO(2k),
Sp(N )), −I lies in the center Z(G) and acts directly on the single-plaquette kernel via w−b (U ) =
wb (−U ) (b = |β| > 0). Thus (6) becomes w−b ≥ p0 (δ−I ∗ pc0 /b ); because −I ∈ Z(G), the m-fold
convolution satisfies (δ−I ∗ pt0 )∗m = δ(−I)m ∗ pmt0 , which leaves inf U ∈G (by translation invariance
of (23)) and the C 2 contraction in Lemma 3.1(iv) unchanged for every L ≥ 1 (including odd L on
T2L , without any edge sign-flip), yielding (8) with the identical leading coefficient 8d + 16
3 A0 (G).
For G = SU(N ) (N ≥ 3 odd) at β = −b < 0, the minimum of ℜ Tr(U ) is attained at the two
isolated central elements ζ± := e±2πi⌊N/2⌋/N IN ∈ Z(SU(N )) (where ℜ Tr(ζ± ) = −N cos(π/N ) and
the Hessian is nondegenerate with local curvature ratio cos(π/N ) > 0). Define the finite global
quadratic ratio


2 ℜ Tr(U ) + N cos(π/N )
MN :=
sup
∈ cos(π/N ), ∞ ,
2
U ∈SU(N )\{ζ+ ,ζ− } minσ∈{±} distSU(N ) (U, ζσ )


which is finite by compactness of SU(N ) and nondegeneracy at ζ± . With c1 ∈ (0, 1) and C2 from
the Li–Yau Gaussian upper bound in Lemma 3.1(i) and the Laplace upper bound ZSU(N ) (−b) ≤
11


(c− (N ))D/2

−
c1
0
C1− (N ) ebN cos(π/N ) b−D/2 (b ≥ 1), setting c−
0 (N ) := 2MN and p0 (N ) := C − (N ) C
1

2

gives the central-

mixture minorization w−b ≥ p−
) for all b ≥ 1, where µ0 := 12 (δζ+ +δζ− ) is a central
0 (N ) (µ0 ∗pc−
0 (N )/b
probability measure on Z(SU(N )). Since µ0 commutes with pt , (µ0 ∗ pt0 )∗m = µ∗m
0 ∗ pmt0 preserves
2
∗m
both inf U ∈SU(N ) pmt0 (U ) and the C convolution contraction ∥(µ0 ∗ pmt0 ) − 1∥C 2 ≤ ∥pmt0 − 1∥C 2 .
Running the identical proof of Lemma 3.1(iii)–(iv) and Theorem 1.1 yields (8) for all L ≥ 1 and
diam(SU(N ))2
−
−
β = −b < 0 with leading coefficient 8N + 16
3 A0 (N ), where A0 (N ) := 4α p− (N ) c− (N ) . Finally, for
0

0

context, the antiferromagnetic odd-orthogonal case G = SO(2k + 1) (β ≤ 0) is treated separately
at constant mixing scale in the archival companion [10].

4

Proof of Theorem 1.2: Asymptotically Sharp Minorizations for
U(1), SU(2), and SO(3)

1
Proof of Theorem 1.2. We prove the explicit minorizations (9)–(11) at t0 := 2β
using exact
Poisson summation, the exact change of variables u = 2 sin(θ/2) for the normalizing constants,
and elementary inequalities verified in C02–C03.
1. Group U(1) (d = 1, D = 1, diam(U(1), gHS ) = π). For U = eiθ (θ ∈ [−π, π]),
1
dist(1, eiθ ) = |θ|, wβ (θ) = e−β(1−cos θ) /(e−β I0 (β)), and the normalized heat kernel at t0 = 2β
is
U(1)

p1/(2β) (θ) =

2πβ

p

X

2

e−β(θ+2πk) /2 .

k∈Z
2

2

Because 1 − cos θ ≤ θ2 for all θ ∈ R, the k = 0 term obeys e−βθ /2 ≤ e−β(1−cos θ) identically. For
2
|k| ≥ 1 and θ ∈ [−π, π], |θ + 2πk| ≥ (2|k| − 1)π, so for all β ≥ 1 (using π2 − 2 > 2.9348 > 2.93
from C02),
X
k̸=0

2

e−β(θ+2πk) /2 ≤ 2

∞
X

2 2

2

e−β(2m−1) π /2 ≤ 3 e−βπ /2 ≤ 3 e−2.93β e−β(1−cos θ) .

m=1

For the normalizing constant e−β I0 (β) = π1 0π e−β(1−cos θ) dθ, substitute u := 2 sin(θ/2) ∈ [0, 2],
2
2
2
2
2
4
so 1 − cos θ = u2 and dθ = √ du 2 . On u ∈ [0, 1], (1 + u4 )2 (1 − u4 ) = 1 + u4 (1 − u4 − u16 ) ≥ 1,
R

1−u /4
R
2
u2
−1/2
2
so (1 − u /4)
≤ 1 + 4 , while on u ∈ [1, 2], e−βu /2 ≤ e−β/2 and 12 (1 − u2 /4)−1/2 du = 2π
3 .
u2 −βu2 /2
Integrating (1 + 4 )e
over [0, ∞) yields the exact all-β > 0 bound

e−β I0 (β) ≤ √

1
1
1+
4β
2πβ


+

2 −β/2
e
3

(∀β > 0).

(29)

√
Combining (29) with the wrap-around bound proves (9) for all β ≥ 1. Since β 7→ β e−β/2 is
strictly decreasing for β > 1, the lower bound in (9) is strictly increasing on [1, ∞); C02 evaluates
99
it analytically to > 0.9428 > 45 for all β ≥ 10, > 0.9873 for all β ≥ 20, and > 0.9975 > 100
for all
99
β ≥ 100. Setting α = p0 = 100 (valid for all β ≥ 100), C02 verifies
99 99 1
A0 U(1); 100
, 100 , 2


=

π2
< 5.0350 < 5.04,
2 (99/100)2

discharging Lean u1_torus_exponent_35 (A0_hi <= 504) and giving 8(1) + 16
3 A0 < 34.8534 < 35
8π 2
(ideal limit 8 + 3 ∈ (34.318, 34.320)), proving (12) (and for β ≤ 0 since −I ∈ U(1)).
√
2. Group SU(2) (d = 2, D = 3, diam(SU(2),
gHS ) = 2 π). Every U ∈ SU(2) has
√
eigenvalues e±iϕ (ϕ ∈ [0, π]) with dist(I, U ) = 2 ϕ, ℜ Tr(U ) = 2 cos ϕ, Haar density π2 sin2 ϕ dϕ,
and ZSU(2) (β) = I1 (2β)/β. Substituting u := 2 sin(ϕ/2) ∈ [0, 2] gives 2(1 − cos ϕ) = u2 and

12


sin2 ϕ dϕ = u2 1 − u2 /4 du ≤ u2 du everywhere on [0, 2], yielding the exact all-β > 0 upper
bound with zero remainder:
p

−2β I1 (2β)

e

β

2
=
π

Z 2

2

u

q

0

1 − u2 /4 e−βu

2

2
du <
π

Z ∞
0

2

u2 e−βu du =

1
√ 3/2
2 πβ

(∀β > 0).
(30)

Under gHS , the Casimir eigenvalue of spin j ∈ 12 Z≥0 is 2j(j + 1) = 12 ((2j + 1)2 − 1), so Poisson
P
SU(2)
sin(nϕ) −t(n2 −1)/2
1
summation of pt
(ϕ) = ∞
at t0 = 2β
gives the exact identity
n=1 n sin ϕ e
1
√

SU(2)
p1/(2β) (ϕ) = e 4β 2 π β 3/2

1 X
2
(ϕ + 2πk) e−β(ϕ+2πk) .
sin ϕ k∈Z

(31)

√
P
Notice that the prefactor 2 π β 3/2 cancels (30) identically. We bound S(ϕ)/ sin ϕ := sin1 ϕ k∈Z (ϕ+
2

2πk)e−β(ϕ+2πk) relative to e−2β(1−cos ϕ) on two zones:
• Core zone ϕ ∈ [0, π2 ]: Pair k and −k symmetrically for every k ≥ 1. Writing Hk (x) :=
2
(x + 2πk)e−β(x+2πk) , the Mean Value Theorem gives Hk (ϕ) + H−k (ϕ) = Hk (ϕ) − Hk (−ϕ) =
9π 2
2
2ϕ Hk′ (ξ) for some ξ ∈ (−ϕ, ϕ). Since |ξ+2πk| ≥ 2πk− π2 ≥ 3π
2 and 2β(3π/2) ≥ 2 > 44 > 1
2
for all β ≥ 1, we have Hk′ (ξ) = (1 − 2β(ξ + 2πk)2 )e−β(ξ+2πk) < 0. Hence every (k, −k) pair
2
is strictly nonpositive on [0, π2 ] (vanishing at ϕ = 0), so S(ϕ)/ sin ϕ ≤ sinϕ ϕ e−βϕ uniformly
2

1 −u/4
e
< 0 (strictly
on [0, π2 ]. For f (u) := 1 − u6 − e−u/4 on [0, π4 ], f (0) = 0, f ′′ (u) = − 16
2
2
2
sin ϕ
ϕ
π
π
−ϕ
/4
concave), and f ( 4 ) > 0.0491 > 0 (C03), so ϕ ≥ 1 − 6 ≥ e
on [0, 2 ]. Meanwhile,
2

4

6

4

2

ϕ
1
π
1 − cos ϕ ≤ ϕ2 − ϕ24 + 720
yields ϕ2 − 2(1 − cos ϕ) ≥ ϕ4 ( 12
− 1440
) > ϕ14 on [0, π2 ] (C03).
Completing the square (complete_square_minorization_nat) gives

ϕ2 βϕ4
ϕ −β(ϕ2 −2(1−cos ϕ))
e
≤ exp
−
sin ϕ
4
14
SU(2)

1

SU(2)

!

7

7
≤ exp
32β


.

− 15

Multiplying by e1/(4β) gives wβ
(ϕ)/p1/(2β) (ϕ) ≥ e−( 4 + 32 )/β = e 32β for all ϕ ∈ [0, π2 ] and
all β ≥ 1.
• Outer zone ϕ ∈ [ π2 , π]: Set ψ := π − ϕ ∈ [0, π2 ] so sin ϕ = sin ψ ≥ π2 ψ. Grouping (0, −1) gives
2
2
g0 (π − ψ) = e−β(π +ψ ) [F (ψ) − F (−ψ)] where F (u) := (π − u)e2βπu . By the Mean Value
Theorem, F (ψ) − F (−ψ) = 2ψF ′ (ξ) for some ξ ∈ (−ψ, ψ) with F ′ (ξ) ≤ 2βπ(π + ψ)e2βπψ ,
cancelling ψ identically:
g0 (π − ψ)
2
2
≤ 2βπ 2 (π + ψ) e−βϕ ≤ 3π 3 β e−βϕ .
sin ψ
2

Applying the same MVT pairing to (k, −k − 1) (k ≥ 1) adds ≤ π 3 βe−βϕ for all β ≥ 1,
2
d
giving S(ϕ)/ sin ϕ ≤ 4π 3 βe−βϕ . Since ϕ 7→ ϕ2 − 2(1 − cos ϕ) is strictly increasing ( dϕ
=
2

2(ϕ − sin ϕ) > 0), on [ π2 , π] we have ϕ2 − 2(1 − cos ϕ) ≥ π4 − 2 > 0.4674 > 0.467 (C03). Hence
for all β ≥ 20, e1/(4β) · 4π 3 βe−0.467β < 14 < 1 (C03, since βe−0.467β decreases for β > 2.2), so
the outer zone ratio is strictly > 4 > e−15/(32β) .
99
Combining both zones proves (10) for all β ≥ 20. At β ≥ 50, C03 certifies e−15/(32β) > 0.9906 > 100
2
π
and A0 (SU(2)) = (99/100)
2 < 10.0700 < 10.08, discharging Lean su2_torus_exponent_70 and
2

16π
giving 8(2) + 16
3 A0 < 69.7067 < 70 (ideal limit 16 + 3 ∈ (68.637, 68.639)), proving (13) (all
β ∈ R since −I2 ∈ SU(2); for comparison, (12) and (13) improve the prior open-box constants 217
and 2645 of [8] by factors > 6 and > 37, respectively, Lean √
sharpening_ratios_over_c34).
3. Group SO(3) (d = 3, D = 3, diam(SO(3),
gHS ) = 2 π, β ≥ 0). Every U ∈ SO(3) has
√
rotation angle θ ∈ [0, π] with dist(I, U ) = 2 θ, Tr(U ) = 1 + 2 cos θ, Haar density π2 sin2 (θ/2) dθ,
and e−β ZSO(3) (β) = I0 (2β) − I1 (2β). Substituting u := 2 sin(θ/2) ∈ [0, 2] gives 2(1 − cos θ) = u2 ,

13


2

2

sin2 (θ/2) = u4 , and dθ = √ du 2 ; splitting at u = 1 with (1 − u2 /4)−1/2 ≤ 1 + u4 on [0, 1] and
1−u /4
2 R 2 u2
2 2π
2
−1/2
du ≤ π · 3 = 34 yields the exact all-β > 0 bound
π 1 4 (1 − u /4)

e

−2β

3
1
I0 (2β) − I1 (2β) ≤ √ 3/2 1 +
8β
8 πβ


+

4 −β
e
3

(∀β > 0).

(32)

Because RicSO(3),gHS = 14 gHS and the Casimir of integer spin j is 12 j(j + 1), the double cover
SU(2) → SO(3) (ϕ = θ/2 ∈ [0, π2 ]) gives the exact heat kernel
SO(3)

pt

(θ) =


1  SU(2) θ 
SU(2)
pt/4
+ pt/4 π − 2θ .
2
2

(33)
1

SU(2)

1
1
At t0 = 2β
, t0 /4 = 8β
, so by (31) (with β replaced by 4β) the prefactor of 12 p1/(8β) is e 16β 12 ·
1
√
√
2 π (4β)3/2 = e 16β (8 π β 3/2 ), matching the leading coefficient of (32) identically. Now bound
both terms in (33) on ϕ = θ/2 ∈ [0, π2 ]:
SU(2)

• Antipodal term p1/(8β) (π − ϕ): Since π − ϕ ∈ [ π2 , π], the SU(2) outer-zone MVT bound at 4β
2

2

yields S4β (π − ϕ)/ sin(π − ϕ) ≤ 16π 3 β e−4β(π−ϕ) ≤ 16π 3 β e−βπ . Relative to e−2β(1−cos θ) ≥
2
e−4β , this contributes at most 16π 3 β e−(π −4)β ≤ 16π 3 β e−5.86β (C03: π 2 − 4 > 5.86).
SU(2)
• Primary term p1/(8β) (ϕ) on θ ∈ [0, π2 ] (ϕ ∈ [0, π4 ]): By the exact symmetric (k, −k) pairing at
2

2

2

2

θ/2
e−βθ . Using sinϕ ϕ ≤ eϕ /4 = eθ /16
4β, all k ̸= 0 pairs are ≤ 0, leaving sinϕ ϕ e−4βϕ = sin(θ/2)
4

2

2

4

7

θ
θ
512β , so
− βθ
and θ2 − 2(1 − cos θ) ≥ 14
on [0, π2 ] gives sinϕ ϕ e−β(θ −2(1−cos θ)) ≤ exp( 16
14 ) ≤ e
1

39

together with e 16β the primary ratio is bounded above by e 512β .
• Primary term on θ ∈ [ π2 , π] (ϕ ∈ [ π4 , π2 ]): Again all k ̸= 0 pairs are ≤ 0, sinϕ ϕ ≤ π2 , and
1

2

θ2 − 2(1 − cos θ) ≥ π4 − 2 > 0.467, so the primary ratio is bounded above by e 16β · π2 e−0.467β .
For all β ≥ 10, C03 verifies this mid-zone ratio (including the antipodal term and (32)) gives
SO(3) SO(3)
wβ
/p1/(2β) > 60 > 1.
Combining these bounds proves (11) for all β ≥ 10. Since β 3/2 e−β and βe−5.86β are strictly
SO(3)
decreasing for β ≥ 10, C03 verifies analytically that p0
(β) > 0.9321 > 32 for all β ≥ 10
99
π2
and > 0.9910 > 100
for all β ≥ 50. Hence A0 (SO(3)) = (99/100)
2 < 10.0700 < 10.08 (C03),
discharging Lean so3_torus_exponent_78 and giving 8(3) + 16
3 A0 < 77.7067 < 78 (ideal limit
16π 2
24 + 3 ∈ (76.637, 76.639)), proving (14).

5

Proof of Theorem 1.3 and Corollary 1.4: Punctured-Torus
Marginals and Wilson Topological Freezing

5.1

Exact Punctured-Torus Plaquette Marginal and Double-Cover Parity

Proof of (15). Fix any plaquette q0 ∈ P (T2L ) (L ≥ 2) with boundary holonomy Wq0 = U .
Removing q0 leaves a cellular punctured torus Σ1,1 tiled by the remaining A − 1 = L2 − 1
plaquettes with single boundary loop ∂q0 . Choosing a spanning tree of the dual graph of Σ1,1
(which is connected) and sequentially gluing all A − 1 plaquettes across dual-tree edges via the twoplaquette convolution identity reduces the integral over all interior edges of Σ1,1 to a single (A − 1)−1
plaquette fundamental polygon with boundary holonomy U −1 A1 B1 A−1
1 B1 (A1 , B1 ∈ G the two
R
∗(A−1)
−1
torus cycle holonomies), yielding unnormalized weight G2 wβ
(U −1 A1 B1 A−1
1 B1 ) dA1 dB1 .
∗(A−1)

Expanding wβ
(V ) = λ∈Gb(dim Vλ ) ŵβ (λ)A−1 χλ (V ) (uniformly convergent for smooth wβ )
and integrating term-by-term:
R
λ (B1 )
(1) By Schur’s lemma, G πλ (A1 )πλ (B1 )πλ (A1 )−1 dA1 = χdim
Vλ IVλ , so integrating over A1 gives
P

χλ (B1 )
−1 B −1 ).
1
dim Vλ χλ (U

14


−1

)
λ (U
(2) By Peter–Weyl character orthogonality, G χλ (B1 )χλ (U −1 B1−1 ) dB1 = χdim
Vλ .
Multiplying by (dim Vλ ) ŵβ (λ)A−1 and using wβ (U −1 ) = wβ (U ) (so ŵβ (λ∗ ) = ŵβ (λ) and
w (U ) P
χλ (U )
A−1 . Integrating over U ∈ G
χλ (U −1 ) = χλ∗ (U )) gives ρq (U ) = Z 2β (β) λ∈Gb dim
Vλ ŵβ (λ)

R

yields ZT2 ,G (β) =

T ,G
L

P
b
λ∈G

L

ŵβ

(λ)A (genus-1 Euler exponent 2 − 2g = 0; torus_euler_zero).

Lemma 5.1 (Exact Double-Cover Parity Expectations for U(1) and SO(3)). Let A := L2 (L ≥ 2)
and β > 0.
(i) (Wilson U(1)) Away from the cut locus CU(1) := {∃q : Wq = −1}, let θq ∈ (−π, π) be the
1 P
principal argument of Wq and Q(U ) := 2π
q∈P (T2 ) θq ∈ Z be the integer topological charge.
L

Then (−1)Q(U ) =

Q

qe

iθq /2 a.e., and

ĝβ (n)A

X

EµT2 ,U(1),β (−1)

Q(U ) 


=

n∈Z+ 12

X

L

1
ĝβ (n) :=
πI0 (β)

,

ŵβ (n)A

Z π
0

cos(nθ) eβ cos θ dθ. (34)

n∈Z

(ii) (Wilson SO(3)) Lifting any U ∈ SO(3)|E| to Ũ ∈ SU(2)|E| , define the Stiefel–Whitney parity
w2 (U ) :=

sgn TrSU(2) Wq (Ũ ) ∈ {±1},

Y


q∈P (T2L )

which is well-defined away from CSO(3) := {∃q : θq = π} and independent of the lift (flipping
Ũe 7→ −Ũe flips two adjacent plaquettes). Moreover,
∞
X

EµT2 ,SO(3),β w2 (U ) = m=0
∞


A
fˆβ m + 12


L

X


fˆβ m + 21 :=

(35)

,
SO(3)
ŵβ
(j)A

j=0
2 Rπ
θ 2β cos θ
dθ
π 0 sin((m + 1)θ) sin( 2 )e

(2m + 2) (I0 (2β) − I1 (2β))

.

Proof. For U(1), define the 2π-periodic (piecewise smooth) function G(θ) := eiθ/2 wβ (θ) for
Q
Q
θ ∈ (−π, π) (so q G(θq ) = (−1)Q(U ) q wβ (θq ) a.e. on T2L ). Its abelian Fourier coefficients on
U(1) = R/2πZ at integer modes k ∈ Z are
b
G(k)
=

1
2π

Z π

e
−π

−ikθ iθ/2

e

1
wβ (θ) dθ =
πI0 (β)

Z π
0

cos (k − 21 )θ eβ cos θ dθ = ĝβ k − 12 ,


where the odd imaginary part vanishes because wβ (−θ) = wβ (θ). Applying the genus-1 Migdal
R
Q
P
A (proved identically to (15)) to the numerator
b
trace identity U(1)|E| q G(Wq ) dU = k∈Z G(k)
P
and n∈Z ŵβ (n)A to the denominator immediately proves (34).
For SO(3), lift SO(3) to its double cover SU(2) → SO(3), where the Haar measure on SO(3)|E|
SO(3)
pushes forward from SU(2)|E| and the Wilson density wβadj (V ) := wβ
(π(V )) is even under
adj
V 7→ −V . Then f˜β (V ) := sgn(TrSU(2) V ) w (V ) is an odd class function on SU(2), so its
β

Peter–Weyl expansion contains only half-integer spins s = m + 12 (m ≥ 0, dim = 2m + 2,
χs (ϕ) = sin((2m + 2)ϕ)/ sin ϕ); changing variables θ = 2ϕ ∈ [0, π] gives the exact coefficient
fˆβ (m + 12 ). Applying the genus-1 Migdal trace identity on SU(2)|E| to both numerator and
denominator proves (35).

15


5.2

Nonnegativity Heat-Kernel Decay and Smooth Cut-Locus Test Function

√
Proof of Theorem 1.3 and Corollary 1.4. Fix β ≥ β∗ ≥ 10 and set L := Lβ = ⌈6 β⌉ (so A =
L2 ≥ 36β) and δ := β −1/2 . Choose a smooth cutoff ψδ : [0, π] → [0, 1] with ψδ (θ) = 1 for θ ≤ π − δ,
ψδ (θ) = 0 for θ ≥ π − δ/2, and |ψδ′ (θ)| ≤ 3δ . Define the C ∞ test function
F (U ) := σtop (U )

ψδ (θq (U )),

Y

(36)

q∈P (T2L )
Tr W −1

where σtop = (−1)Q (with θq = | arg Wq |) for U(1), and σtop = w2 (with θq = arccos( 2q ))
for SO(3). Away from CG , σtop is locally constant (∇σtop = 0), and F vanishes identically in a
neighborhood of CG , so F ∈ C ∞ (G|E| ). Since every edge e ∈ E(T2L ) belongs to 2 plaquettes and
every plaquette has 4 edges (torus_edge_plaquette_incidence),
and ∥∇e θq ∥gHS ≤ 1 (equal to
√
1 on U(1) and ≤ √12 on SO(3) since distgHS (I, R(θ)) = 2 θ is 1-Lipschitz), applying (a + b)2 ≤
2(a2 + b2 ) (two_term_sq_bound) and |ψδ′ | ≤ 3δ yields (cutoff_gradient_factor_72)
EµT2 ∥∇F ∥2gHS


≤

L


72 A
Pρq θ ∈ [π − δ, π] = 72 A β Pρq θ ∈ [π − β −1/2 , π] .
2
δ

(37)

We now bound both |E[σtop ]| and Pρq (θ ∈ [π − δ, π]) using the uniform heat-kernel minorizations
of Theorem 1.2.
U(1)
Case 1: Wilson U(1) (β ≥ 10, where (9) and C02 prove p0 (β) > 0.942 > 45 ). Because
U(1)

wβ

U(1)

(θ) ≥ 45 p1/(2β) (θ) pointwise and 1 ∓ cos(nθ) ≥ 0 everywhere, for every n = m + 21 > 0,
1 ∓ ĝβ (n) ≥

4
5

Z π
−π

U(1)

(1 ∓ cos(nθ)) p1/(2β) (θ)
U(1)

where separating k = 0 and k ̸= 0 in p1/(2β) (θ) =
from the full-line Gaussian transform
2

Z
|x|>π

s

β −βx2 /2
2
e
dx ≤
2π
π

R

R cos(nx)

s

√

q


4
dθ
2
2
≥
1 − e−n /(2β) − 2e−βπ /2 ,
2π
5

2πβ

P

k∈Z e

−β(θ+2πk)2 /2 bounds the difference

2
β −βx2 /2
dx = e−n /(2β) by
2π e

2 −βπ2 /2
2
e
≤ 2e−βπ /2 < 10−20
πβ

(∀β ≥ 10).

Thus:
√
• For 0 < n ≤ 2 β (n = m + 12 ): u := n2 /(2β) ∈ (0, 2], so (1 − e−u )/u ≥ (1 − e−2 )/2 > 0.432
2
n2
(C04), giving |ĝβ (n)| ≤ 1 − 54 · 0.432 · 2β
+ 2e−βπ /2 ≤ exp(−0.172 n2 /β) and |ĝβ (n)|A ≤
exp(−6.19 n2 ) since A ≥ 36β. Summing over n ∈ Z + 12 in this zone gives < 0.4256 < 0.43
(C04).√
• For 2 β < n ≤ 2β: u > 2, so |ĝβ (n)| < 0.32 (C04). Since β 7→ 4β · (0.32)36β−1 is strictly
decreasing on [10, ∞), this
zone contributes < 40 · (0.32)359 < 10−20 (for both A and A − 1).
Rπ
• For n > 2β: integrating 0 cos(nθ)eβ cos θ dθ by parts once produces the nonzero half-integer
m −β

β cos θ dθ, yielding |ĝ (n)| ≤ β + e−β
β
0 sin(nθ) sin θ e
n
πnI0 (β) ≤
P
β+1
β+1 A−1
−20
< 10 .
n>2β ( n )
n , which contributes ≤ 2
Since the denominator of (34) satisfies ZT2 ,U(1) (β) ≥ 1 (all ŵβ (n) = In (β)/I0 (β) > 0), we
L
obtain |E[(−1)Q ]| ≤ 0.43 < 21 . The identical nonnegativity bound applied to integer modes n ≥ 1
P
(including Zone 2 and Zone 3 remainders < 2·10−20 ) yields Z(A−1)/Z(A) ≤ 1+2 n≥1 ŵβ (n)A−1 <
1.005 < 1.01 (C04). Hence (15) gives ρq (θ) ≤ 1.01 wβ (θ), and on θ ∈ [π − β −1/2 , π] we have
1
1 − cos θ ≥ 2 − 2β
(wilson_topological_barriers), so

boundary term (−1)n e

plus βn

Rπ

Pρq θ ∈ [π − β −1/2 , π] ≤ 1.01 ·


β −1/2 eβ(−1+1/(2β))
·
≤ C1 e−2β
π
I0 (β)

16


(using I0 (β) ≥ c0 eβ β −1/2 , cancelling β −1/2 ). For β ≥ β∗ , pcut := A Pρq (θ ≥ π − δ) ≤ C1 Ae−2β <
1
1
1
2
100 , so Var(F ) ≥ (1 − pcut ) − ( 2 + 2pcut ) > 2 (variance_floor_half_cleared). Plugging
1/2
inv (µ
inv
−2 e2β ,
into (37) with A = O(β) gives CLS
T2L ,U(1),β ) ≥ CP (µT2L ,U(1),β ) ≥ 72AβC1 e−2β ≥ cU(1) β
proving (16).
SO(3)
Case 2: Wilson SO(3) (β ≥ 10, where (11) and C03 prove p0
(β) > 0.932 > 23 ). By (11),
SO(3)

SO(3)

sin((m+1)θ)
sin((m+1)θ)
θ
wβ
(θ) ≥ 23 p1/(2β) (θ) for all β ≥ 10. Write Km (θ) := 2(m+1)
sin(θ/2) = (m+1) sin θ cos( 2 ), which
obeys |Km (θ)| ≤ 1 everywhere on [0, π] and Km (2(π −ϕ)) = −Km (2ϕ). Using (33) (θ = 2ϕ ∈ [0, π],
Haar measure π4 sin2 ϕ dϕ) and the substitution ψ = π − ϕ on the antipodal term gives

Z π/2
0

4
SO(3)
Km (2ϕ) p1/(2β) (2ϕ) sin2 ϕ dϕ
π

= e

−

(m+1/2)(m+3/2)
4β

−2

Z π
π/2

SU(2)

Km (2ψ) p1/(8β) (ψ)

2
sin2 ψ dψ,
π

SU(2)

1
where the first term is the exact SU(2) heat-kernel eigenvalue of χm+1/2 /(2m + 2) at t0 /4 = 8β
,
SU(2)

and by the outer-zone bound on p1/(8β) (ψ) from Section 4 the remainder has magnitude at
2

most 512 π 7/2 β 5/2 e−βπ < 10−33 for all β ≥ 10 (C05). Since 1 ∓ Km (θ) ≥ 0, integrating against
SO(3)
SO(3)
wβ
≥ 23 p1/(2β) yields
2
−
1−e
fˆβ (m + 12 ) ≤ 1 −
3


(m+1/2)(m+3/2)
4β

− 512 π 7/2 β 5/2 e−βπ

2


.

Using (m + 21 )(m + 23 ) = (m + 1)2 − 14 ≥ 43 (m + 1)2 :
√
2
• For 0 < m+1 ≤ 3 β: um := (m+1)4β −1/4 < 94 strictly for all β ≥ 10, so (1−e−um )/um ≥ 0.397
(C05) and |fˆβ (m + 1 )|A ≤ exp(−1.78(m + 1)2 ) at A ≥ 36β, summing to < 0.1695 < 0.17
2

(C05).√
1
1
• For 3 β < m + 1 ≤ 2β: um ≥ 94 − 16β
≥ 94 − 160
> 2.24 > 2.2, so |fˆβ (m + 12 )| < 0.41 (C05).
Since 2β(0.41)36β−1 decreases on [10, ∞), this zone contributes < 20 R· (0.41)359 < 10−20 .
π
1
sin(θ/2) e−2β(1−cos θ) dθ
1
• For m + 1 > 2β: |Km (θ)| ≤
gives |fˆβ (m + 1 )| ≤ 1 π 0 −2β
.
2

2(m+1) sin(θ/2)

m+1

e

(I0 (2β)−I1 (2β))

Splitting the numerator at θ = π2 (using cos(θ/2) ≥ √12 on [0, π2 ] with x = 1 − cos θ and

1 − cos θ ≥ 1 on [ π2 , π]) gives ≤ 2√12πβ + 12 e−2β < 0.114
for all β ≥ 10; restricting the
β
2

θ
denominator integral to [0, 1] with sin(θ/2) ≥ 23
e−2β (I0 (2β) −
48 θ and 1 − cos θ ≤ 2 gives
√
√
π
529
1
−10 ) > 0.0645 (C05). Hence |fˆ (m + 1 )| ≤ 2 β < √
I1 (2β)) ≥ 1152πβ
≤ √110 ,
β
3/2 ( 4 − 2e
2
m+1
β 3/2
β

and summing over m + 1 > 2β for A − 1 ≥ 359 contributes ≤ 10−179 · √1 < 10−20 .

β
SO(3)
Ij (2β)−Ij+1 (2β)
Since all ŵβ
(j) = (2j+1)(I0 (2β)−I1 (2β)) > 0 (by Soni’s inequality Ij > Ij+1 [19]), ZT2 ,SO(3) (β) ≥ 1
L
and hence |E[w2 ]| ≤ 0.17 < 12 . The identical bound on integer spins j ≥ 1 (including Zone 2/3
remainders < 2 · 10−20 ) yields Z(A − 1)/Z(A) < 1.029 < 1.04 (C05), so (15) gives ρq (θ) ≤
SO(3)
1.04 wβ
(θ). On θ ∈ [π − β −1/2 , π], 2(1 − cos θ) ≥ 4 − β −1 (wilson_topological_barriers),
and e−2β (I0 (2β) − I1 (2β)) ≥ c0 β −3/2 , giving

Pρq θ ∈ [π − β −1/2 , π] ≤ 1.04 ·


2 −1/2
β
· C2 β 3/2 e−4β = C3 β e−4β .
π

1
Again pcut = A Pρq < 100
for β ≥ β∗ , so Var(F ) > 12 (variance_floor_half_cleared) and (37)
1/2
−3 e4β , proving (17).
inv (µ
inv
gives CLS
T2L ,SO(3),β ) ≥ CP (µT2L ,SO(3),β ) ≥ 72Aβ·C3 βe−4β ≥ cSO(3) β
Finally, for Corollary 1.4: on the open box ΛL , axial gauge identifies the joint law of the
2
U(1)
2
L plaquette holonomies (Wq )q∈P (ΛL ) with the product measure (wβ )⊗L . We bound both
U(1)

U(1)

CP (wβ ) and CLS (wβ ) explicitly for all β ≥ 1 by embedding C 1 (U(1)) ⊂ C 1 ([−π, π]) and
applying the 1D Muckenhoupt [14, 2] and Bobkov–Götze / Barthe–Roberto [5, 3, 2] criteria to
17


β cos θ

e
the symmetric probability measure dν(θ) = ρ(θ) dθ := 2πI
dθ (median 0):
0 (β)
U(1) 

C P wβ

≤ 4 sup P (r),
r∈(0,π)

U(1) 

CLS wβ

≤ CBR sup P (r) log
r∈(0,π)

1
,
ν([r, π])

where the normalization factors cancel identically in
P (r) := ν([r, π])

Z r
0

dθ
=
ρ(θ)

Z π

β cos θ

e
r

dθ

Z r

−β cos θ

e
0


dθ .

Substituting θ = π − u in both integrals yields the exact symmetry P (π − s) ≡ P (s) for all
s ∈ (0, π). For r ∈ (0, π2 ]: on θ ∈ [0, r] we have cos θ − cos r ≥ π22 (r2 − θ2 ) ≥ π22 r(r − θ),
R
π2
giving 0r e−β(cos θ−cos r) dθ ≤ min(r, 2βr
); on θ ∈ [r, π] we have both cos r − cos θ ≥ π42 r(θ − r)
2
π
(via sin t ≥ π r on [r, 2 ] and cos r − cos θ = sin( π2 − r) + sin(θ − π2 ) ≥ π2 (θ − r) on [ π2 , π]) and
R π −β(cos r−cos θ)
θ−r
1
θ+r
3π
2
cos r − cos θ = 2 sin θ+r
dθ ≤
2 sin 2 ≥ π 2 (θ − r) (since 2 ≤ 4 ), giving r e
3/2
3/2
π 2 π√
π 3/2
π4
π√
−1/2
≤ 2β < 8β for r ≤ β
min( 4βr ,
). Multiplying shows P (r) ≤ r ·
and P (r) ≤
π4
8β 2 r2

2 β
π4
−1/2 , π ].
8β for r ∈ (β
2

2

β

U(1)

4

4

π
π
≤
By P (π − s) = P (s), we obtain CP (wβ ) ≤ 4 · 8β
= 2β
for
π−r −2β
β
all β ≥ 1. Moreover, since ν([r, π]) ≥ 2π e
(using cos θ ≥ −1 and I0 (β) ≤ e ), we have
√
1
2π
−1/2
log ν([r,π]) ≤ 2β + log π−r : on r ∈ (0, π − β
] this is at most 4β (since 2π β ≤ e2β for
4

3/2

1
β ≥ 1), giving P (r) log ν([r,π])
≤ π2 ; on r = π − s ∈ (π − β −1/2 , π), P (π − s) = P (s) ≤ π √ s

2 β
1
π 3/2
1
π4
2π
3/2
3/2
gives P (π − s) log ν([π−s,π]) ≤ π
+ 2 sups∈(0,1] s log s = π (1 + 2 log(2π)) < 2 . Thus
U(1)
π4
CLS (wβ ) ≤ C1 := 2 CBR uniformly for all β ≥ 1 (which is sharp in β: a smooth cutoff bump
supported in a β −1/2 -neighborhood of the unstable antipode θ = π has both entropy and Dirichlet
U(1)

energy ≍ βe−2β , forcing CLS (wβ

) = Θ(1)).
2

Now, for any smooth gauge-invariant function f (U ) = F ((Wq (U ))q∈P (ΛL ) ) with F ∈ C ∞ (U(1)L ),
√
let vq := ∂θq F (for Poincaré) or vq := ∂θq F (for LSI, when F > 0), where ∂θq denotes the angular
P
P
derivative on U(1). The edge gradient norm e∈E(ΛL ) | q∋e σe,q vq |2 equals the exact discrete
Dirichlet energy of v on the L × L dual grid P (ΛL ) with zero Dirichlet boundary condition
outside ΛL (since boundary edges of ∂ΛL belong to a single plaquette). Its lowest√eigenvalue
π
8
8
2
2
is 8 sin2 ( 2(L+1)
) ≥ (L+1)
F ). Ten2 , so ∥∇U F ∥gHS ≥ (L+1)2 ∥∇θ F ∥ℓ2 (P ) (and identically for
U(1)

2

sorizing the single-plaquette bounds over (wβ )⊗L immediately yields (20). Evaluating at
√
inv (µ
L = Lβ = ⌈6 β⌉ gives CPinv (µΛL ,U(1),β ) = O(1) and CLS
ΛLβ ,U(1),β ) = O(β), establishing
β
the unconditional exponential gauge-invariant separation against (16) for both Poincaré and
log-Sobolev constants.

6

Formal Verification Boundary and Open Problems

6.1

Exact Scope of Machine Verification

All verification artifacts are archived under the MIT license in the companion repository https:
//github.com/lluiseriksson/ym2d-torus-linear-lsi. To separate machine-checked discrete
algebra, outward-rounded interval enclosures, and classical analysis:
• Standalone pure-Init Lean 4.36.0 (YM2DTorusLinearLSI.lean): 31 public theorems
compiled under -DwarningAsError=true (leanprover/lean4:v4.36.0) with zero external imports, audited via AuditAxioms.lean (lean/audit_axioms_output.txt) with zero
sorryAx, zero Classical.choice, and zero Lean.ofReduceBool. These consist of (a) universal Nat theorems covering the power-of-two Frobenius partition, 2 × 2 torus anchor,
exact telescoping identity anchor_telescoping_exact, Paley–Zygmund binomial-mixture
clearance, complete-the-square algebra, Pinsker–Young Nat shadow, and cutoff/incidence
18


identities; and (b) three cleared-denominator integer checks (u1_torus_exponent_35, su2_
torus_exponent_70, so3_torus_exponent_78) whose bracket hypotheses (A0_hi) are free
Nat parameters not discharged in Lean. Lean certifies no real-number or transcendental
inequality.
• 50-digit interval and exact-rational verifier (verify_zero_float.py): 622 total checks
(PASS_INTERVAL_AND_EXACT_Q, mpmath 1.3.0, 7/7 pytest -v -W error, AST_AUDIT =
(0,0,0) enforcing zero Python float() calls, zero float literals, and zero math references),
archived with plain-scalar endpoints and SHA-256 digests of all four source/audit files
in certificates/report.json. Specifically: 43 analytic all-β load-bearing 50-digit
outward-rounded mpmath.iv checks plus 12 diagnostic/ideal-limit interval checks
(55 interval checks total) across C02 (10 checks: U(1) wrap-around gap, analytic all-β floors
U(1)
99
p0 (β) > 0.942 for β ≥ 10 and > 100
for β ≥ 100, A0 < 5.04, leading exponent < 35),
1
C03 (21 checks: concavity endpoint, 14
Taylor floor, outer and antipodal gaps, analytic
all-β floors for SU(2) and SO(3), SU(2) < 70, SO(3) < 78, discharging all 3 Lean Section 4 brackets one-to-one), C04 (12 checks: U(1) parity ceiling < 0.43 < 12 with
√ explicit
wrapped-Gaussian tail margin, and all-β punctured-torus ratio < 1.01 at L = ⌈6 β⌉, plus
3 illustrative point evaluations), and C05 (12 checks: SO(3) Stiefel–Whitney parity ceiling
< 0.17 < 12 , antipodal remainder < 10−33 , Zone-3 ratio < 2, and all-β ratio < 1.04, plus
3 illustrative point evaluations); plus C01 (535 exact int/Fraction checks of partitions,
telescoping, and Paley–Zygmund) and C06 (32 checks; 1 without audit log, giving 591 checks
if absent).
• Classical analytic proofs (Sections 2–5): All continuous Lie-theoretic, probabilistic, and
functional-analytic arguments are proved in full in this paper modulo cited classical results (Li–
Yau [13], Bakry–Émery [1], Rothaus [18], Holley–Stroock [11], Zegarlinski [20], Otto–Villani
/ Bobkov–Gentil–Ledoux [16, 4], Otto–Reznikoff [15], Muckenhoupt [14], Bobkov–Götze /
Barthe–Roberto [5, 3, 2], and Soni [19]).
Table 1: Summary of verified bounds and machine verification (43 analytic all-β load-bearing +
12 diagnostic/limit 50-digit mpmath.iv checks; 622 total checks including exact Fraction and
31-theorem Lean axiom audit).
Group / Regime

Torus T2L Upper Exp. Torus T2L Lower Exp.

Verification

(8d + 16
A0 (G))β
3

Lean (comb.) + C01
C02, C04 (iv); Lean clr.-den.
C03 (iv); Lean clr.-den.
C03, C05 (iv); Lean clr.-den.

General G ⊂ U(d) (β ≥ 0)
U(1) (β ∈ R)
35|β| (ideal 34.32|β|)
SU(2) (β ∈ R)
70|β| (ideal 68.64|β|)
SO(3) (β ≥ 0)
78β (ideal 76.64β)

6.2

—
p
2β (β ≥ β∗ , L = ⌈6 β⌉)
Open (π1 (SU(2)) =p
0)
4β (β ≥ β∗ , L = ⌈6 β⌉)

Open Problems

Open Problem 1. Simply connected groups on T2L (SU(2) and SU(3) at β > 0): Because
π1 (SU(N )) = 0 and the Wilson action on SU(2) (and SU(3) at β > 0) has no
secondary local maxima, determining whether CLS (µT2 ,SU(2),β ) grows only
L
polynomially in β (rather than exponentially) on periodic tori remains open.
Open Problem 2. Exact sharp coefficient in limβ→∞ β −1 log supL≥1 CLS (µT2 ,G,β ): NarrowL
ing the gap between the proved lower and upper linear coefficients ([2, 35]
for U(1) and [4, 78] for SO(3)), and determining whether the conjectural
instanton-tunneling barrier coefficients 2 and 4 are asymptotically exact,
remains open.
Open Problem 3. Higher-dimensional lattice Yang–Mills (d ≥ 3): Extending multiscale dyadic RG beyond two dimensions, where exact plaquette-convolution
marginalization is replaced by non-abelian Bianchi constraints on 3-cells,
remains a major challenge.
19


References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer, 1985, pp. 177–206.
[2] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften 348, Springer, 2014.
[3] F. Barthe and C. Roberto, Sobolev inequalities for probability measures on the real line, Studia
Math. 159 (2003), 481–497.
[4] S. G. Bobkov, I. Gentil, and M. Ledoux, Hypercontractivity of Hamilton–Jacobi equations, J.
Math. Pures Appl. 80 (2001), 669–696.
[5] S. G. Bobkov and F. Götze, Exponential integrability and transportation cost related to
logarithmic Sobolev inequalities, J. Funct. Anal. 163 (1999), 1–28.
[6] B. K. Driver, YM2 : Continuum expectations, lattice convergence, and lassos, Comm. Math.
Phys. 123 (1989), 575–616.
[7] L. Eriksson, All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang–Mills
Theory: Zero-Ricci Extension, Single-Exponential Heat-Kernel Bounds, and Center-Vacuum
Metastability, AIRR.SCIENCE Record ARR-2026-4MJFWXS04X9WP8TJ (December 11, 2026),
https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/.
[8] L. Eriksson, Linear-Exponent All-Coupling Log-Sobolev Inequalities for Two-Dimensional
Lattice Yang–Mills Theory via Multiscale Dyadic Renormalization, AIRR.SCIENCE
Record ARR-2026-4YCG5SA1MT9FF94A (December 11, 2026), https://airr.science/
papers/ARR-2026-4YCG5SA1MT9FF94A/.
[9] L. Eriksson, Sharp All-Coupling Log-Sobolev Laws, the All-Rank Wilson-vs.-Heat-Kernel
LSI Chasm, and the Open-vs.-Periodic Topological Freezing Dichotomy in 2D Lattice Yang–
Mills Theory, AIRR.SCIENCE Record ARR-2026-6T90JZ8PJY9MCVF1 (December 9, 2026),
https://airr.science/papers/ARR-2026-6T90JZ8PJY9MCVF1/.
[10] L. Eriksson, All-Rank Antiferromagnetic SO(2k + 1) Constant-Scale Mixing, Doob hTransformed Non-Colliding Walk Monotonicity, and Linear-Exponent Log-Sobolev Inequalities
on Open Boxes and Periodic Tori, AIRR.SCIENCE Record ARR-2026-4MFVARBEJT8NZBQY
(December 12, 2026), https://airr.science/papers/ARR-2026-4MFVARBEJT8NZBQY/.
[11] R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, J.
Stat. Phys. 46 (1987), 1159–1194.
[12] T. Lévy, Yang–Mills measure on compact surfaces, Mem. Amer. Math. Soc. 166 (2003),
no. 790.
[13] P. Li and S.-T. Yau, On the parabolic kernel of the Schrödinger operator, Acta Math. 156
(1986), 153–201.
[14] B. Muckenhoupt, Hardy’s inequality with weights, Studia Math. 44 (1972), 31–38.
[15] F. Otto and M. G. Reznikoff, A new criterion for the logarithmic Sobolev inequality and two
applications, J. Funct. Anal. 243 (2007), 121–157.
[16] F. Otto and C. Villani, Generalization of an inequality by Talagrand and links with the
logarithmic Sobolev inequality, J. Funct. Anal. 173 (2000), 361–400.

20


[17] L. Piazza and H. Shen, Log-Sobolev inequalities for two-dimensional lattice Yang–Mills,
arXiv:2610.35286 (October 26, 2026).
[18] O. S. Rothaus, Logarithmic Sobolev inequalities and the spectrum of Schrödinger operators, J.
Funct. Anal. 42 (1981), 110–120.
[19] R. P. Soni, On an inequality for modified Bessel functions, J. Math. and Phys. 44 (1965),
406–407.
[20] B. Zegarlinski, The strong decay to equilibrium for the stochastic dynamics of unbounded spin
systems on a lattice, Comm. Math. Phys. 175 (1996), 401–432.

21

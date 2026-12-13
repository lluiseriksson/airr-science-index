# All-Order Off-Block Faddeev-Popov Ghost-Loop Resummation, Exact Nonlinear b=2 Balaban Hard-Blocking Constraint Jacobians, and Complete Single-Step Kotecky-Preiss Convergence on 4D Z^4 and tilde-D4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5S0KGFVZ8Y9KNSBW/](https://airr.science/papers/ARR-2026-5S0KGFVZ8Y9KNSBW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5S0KGFVZ8Y9KNSBW/ARR-2026-5S0KGFVZ8Y9KNSBW-v1.pdf](https://airr.science/papers/ARR-2026-5S0KGFVZ8Y9KNSBW/ARR-2026-5S0KGFVZ8Y9KNSBW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5S0KGFVZ8Y9KNSBW` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, Balaban renormalization group, Faddeev-Popov ghost loops, Baker-Campbell-Hausdorff Jacobian, hard-blocking constraint, D4 root lattice, Kotecky-Preiss cluster expansion, constructive quantum field theory
- **AIRR-RATING-1.4 Screening:** 6.32/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265s0kgfvz8y9knsbw.v1](https://n2t.net/ark:/77985/a1arr20265s0kgfvz8y9knsbw.v1)

## How to Cite

> Lluis Eriksson (2026). All-Order Off-Block Faddeev-Popov Ghost-Loop Resummation, Exact Nonlinear b=2 Balaban Hard-Blocking Constraint Jacobians, and Complete Single-Step Kotecky-Preiss Convergence on 4D Z^4 and tilde-D4. AIRR.SCIENCE, ARR-2026-5S0KGFVZ8Y9KNSBW (v1). https://airr.science/papers/ARR-2026-5S0KGFVZ8Y9KNSBW/

```bibtex
@article{arr_2026_5s0kgfvz8y9knsbw,
  author  = {Lluis Eriksson},
  title   = {{All-Order Off-Block Faddeev-Popov Ghost-Loop Resummation, Exact Nonlinear b=2 Balaban Hard-Blocking Constraint Jacobians, and Complete Single-Step Kotecky-Preiss Convergence on 4D Z^4 and tilde-D4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5S0KGFVZ8Y9KNSBW (v1)},
  url     = {https://airr.science/papers/ARR-2026-5S0KGFVZ8Y9KNSBW/},
}
```

## Abstract

We complete the single-step small-field measure and cluster-expansion analysis for four-dimensional SU(N) lattice Yang-Mills theory on both the hypercubic lattice Z^4 and the rescaled body-centered hypercubic lattice tilde-D4 under b=2 hard-blocking at bare mass m^2=0, closing the final two analytic components omitted in earlier block-diagonal ghost treatments. First, using the explicit J=1 curved-background scalar white-noise finite-range decomposition (WN-FRD) C_{sc,1}(U) = Lambda_{sc,ub}^{-1}(I + tilde-K_{sc}), we establish an exact all-order closed-walk expansion of the full off-block Faddeev-Popov ghost determinant ln det(I + C_{sc,1}(U) delta M_FP(U, a)). Exact cancellation of Lambda_{sc,ub}^Lambda = 2 gamma_Lambda z_Lambda gives the uniform operator bound ||B_1(a)||_op <= beta_1 = (1 + tilde-rho_{sc}^Lambda) psi(g0 R / sqrt(2)), exact two-step ghost-loop block degrees D_{gh,1}^{Z^4}=41 < 323 and D_{gh,1}^{tilde-D4}=169 = 13^2 < 1093 contained strictly inside the J=1 gauge overlap graph G_{cov,1}^Lambda, and an exact exponential tail bound comparing the J-truncated and full C_{sc}(U) = M_{FP,0}(U)^{-1} ghost log-determinants. Second, we prove that on both Z^4 and tilde-D4 every coarse link direction partitions the 16 cosets of Lambda / 2 Lambda into 8 disjoint 2-step paths whose translated 16-link sets partition all fine links across blocks without overlap, yielding an exact block-decoupled Baker-Campbell-Hausdorff (BCH) differential for the nonlinear hard-blocking constraint Q_Lambda^{nl}(a) = 0. Its transverse submersion defect obeys ||E_{Q,X,r}(a)||_op <= eps_Q(g0 R):= psi(2 arcsin(2 sin(g0 R / 2))) + g0 R / sqrt(2) + sin(g0 R / sqrt(2)) < 1 for all g0 R <= 0.25 (and up to 0.28) and all N >= 2, giving the explicit per-block log-Jacobian bound |H_{Q,X}(a)| <= d_Lambda d_G ln(1/(1 - eps_Q(g0 R))). Third, via an elementary four-line cover-root scaling inequality at t = 64 D_{gh,1}^Lambda beta_1, we pull all-order off-block ghost-loop polymers outside Finner's L^{q_1} white-noise expectation and prove complete single-step Kotecky-Preiss convergence incorporating simultaneously the Wilson action, exact Haar Jacobian, nonlinear b=2 blocking Jacobian, and all-order off-block Faddeev-Popov ghost loops on coupled J=1 backgrounds (with exact link supports |E_tot^{Z^4}|=192 and |E_tot^{tilde-D4}|=600 preserving q_1=23, 90 and D_{cov,1}=323, 1093). All 24 numerical bounds are certified with 35-digit outward-rounded interval arithmetic, accompanied by 5 standalone zero-axiom Lean 4.36.0 combinatorial checks and 7 independent numerical verification tests.

## Full Text

AIRR.SCIENCE · ARR-2026-5S0KGFVZ8Y9KNSBW v1 [Mathematical Physics] 6 Dec 2026

All-Order Off-Block Faddeev–Popov Ghost-Loop
Resummation,
Exact Nonlinear b = 2 Bałaban Hard-Blocking
Constraint Jacobians,
and Complete Single-Step Kotecký–Preiss
Convergence on 4D Z4 and D̃4
Lluís Eriksson
Independent Researcher, Östersund, Sweden
ARR-2026-5S0KGFVZ8Y9KNSBW

December 6, 2026

Abstract
We complete the single-step small-field measure and cluster-expansion analysis for fourdimensional SU(N ) lattice Yang–Mills theory on both the hypercubic lattice Z4 and the rescaled
body-centered hypercubic lattice D̃4 under b = 2 hard-blocking at bare mass m2 = 0, closing the
final two analytic components omitted in earlier block-diagonal ghost treatments [7, 6]. First,
using the explicit J = 1 curved-background scalar white-noise finite-range decomposition (WNFRD) Csc,1 (U ) = Λ−1
sc,ub (I + K̃sc ), we establish an exact all-order closed-walk expansion of the
full off-block Faddeev–Popov ghost determinant ln det(I +Csc,1 (U ) δMFP (U, a)). Exact cancella√
Λ
tion of ΛΛ
sc,ub = 2γΛ zΛ gives the uniform operator bound ∥B1 (a)∥op ≤ β1 = (1+ ρ̃sc )ψ(g0 R/ 2),
4

D̃4
Z
= 41 < 323 and Dgh,1
= 169 = 132 < 1093 conexact two-step ghost-loop block degrees Dgh,1
Λ
tained strictly inside the J = 1 gauge overlap graph Gcov,1 , and an exact exponential tail bound
comparing the J-truncated and full Csc (U ) = MFP,0 (U )−1 ghost log-determinants. Second,
we prove that on both Z4 and D̃4 every coarse link direction partitions the 16 cosets of Λ/2Λ
into 8 disjoint 2-step paths whose translated 16-link sets partition all fine links across blocks
without overlap, yielding an exact block-decoupled Baker–Campbell–Hausdorff (BCH) differential for the nonlinear hard-blocking constraint Qnl
submersion
defect
Λ (a) = 0. Its transverse
√
√
obeys ∥EQ,X,r (a)∥op ≤ εQ (g0 R) := ψ(2 arcsin(2 sin(g0 R/2))) + g0 R/ 2 + sin(g0 R/ 2) < 1 for
all g0 R ≤ 0.25 (and up to 0.28) and all N ≥ 2, giving the explicit per-block log-Jacobian bound
|HQ,X (a)| ≤ dΛ dG ln(1/(1 − εQ (g0 R))). Third, via an elementary four-line cover-root scaling
Λ
inequality at t = 64Dgh,1
β1 , we pull all-order off-block ghost-loop polymers outside Finner’s Lq1
white-noise expectation and prove complete single-step Kotecký–Preiss convergence incorporating simultaneously the Wilson action, exact Haar Jacobian, nonlinear b = 2 blocking Jacobian,
and all-order off-block Faddeev–Popov ghost loops on coupled J = 1 backgrounds. All 24 numerical bounds are certified with 35-digit outward-rounded interval arithmetic, accompanied by
5 standalone zero-axiom Lean 4.36.0 combinatorial checks and 7 independent numerical verification tests.

1

Introduction and Setup

In Bałaban’s constructive renormalization group (RG) program for four-dimensional SU(N ) lattice
Yang–Mills theory [1, 2, 3, 5, 11], a single b = 2 blocking step in the small-field region integrates
fine-lattice fluctuations a ∈ Ω1 (Λ, su(N )) around a curved background configuration U subject to
both an axial-like block gauge condition and a hard-blocking constraint Qnl
Λ (U, a) = 0. Recent
work [7, 6] established explicit infinite-volume curved-background Bochner–Weitzenböck positivity
1


at m2 = 0 on both Z4 and the rescaled root lattice D̃4 = 2−1/4 D4 [4], constructed an explicit
positive-semidefinite white-noise finite-range decomposition (WN-FRD) Cloc,J (U ) of the gauge and
scalar ghost covariances, proved exact all-SU(N ) Haar exponential-coordinate Jacobian bounds
and infinite-volume Gribov-free Faddeev–Popov positivity [8, 10], and obtained coupled J = 1
Kotecký–Preiss (KP) convergence [12] using Finner’s generalized Hölder inequality [9].
However, two genuine non-Abelian measure components remained outside the block-local treatment of [6]:
1. Off-block Faddeev–Popov ghost loops: in [6], the ghost determinant was restricted to the
Q
−1
block-diagonal part X det(I+MFP,0,XX
δMFP,XX ), deferring the multi-block loops generated
by the off-block propagation of Csc,J (U ) δMFP (U, a) and the full-versus-J truncation error of
the ghost log-determinant.
2. Nonlinear b = 2 hard-blocking constraint Jacobian: the constraint Qnl
Λ (U, a) = 0
averages 2-step gauge-covariant link products in SU(N ) rather than linear Lie-algebra sums,
producing a nonlinear BCH submersion Jacobian JQ,X (a) across each coarse block X.
The purpose of the present paper is to close both gaps rigorously and combine them with the
Wilson, Haar, and local Faddeev–Popov terms into a single unified Kotecký–Preiss theorem on the
coupled J = 1 curved-background Gaussian measure at m2 = 0.

1.1

Lattice Geometry, Inner Products, and Normalization Conventions

We use the exact geometric and inner-product conventions of [7, 6]:
G
• Lie algebra and coordinate inner product: Let {T α }dα=1
(dG = N 2 − 1) be Hermitian
generators of su(N ) satisfying Tr(T α T β ) = 21 δ αβ . A fluctuation field a = {ae }e∈E(Λ) with
P G
P G 2
ae,α T α has Frobenius norm ∥ae ∥2F := Tr(a2e ) = 21 dα=1
ae = dα=1
ae,α and coordinate inner
product

⟨a, b⟩coord :=

dG
X X

ae,α be,α = 2

e∈E(Λ) α=1

Tr(ae be ) = 2⟨a, b⟩F .

X

(1)

e∈E(Λ)

For any Hermitian matrix A ∈ su(N ) with eigenvalues µ1 , . . . , µN ( j µj = 0), its eigen√
value
spread
obeys
max
|µ
−
µ
|
≤
2∥A∥F , and its spectral radius obeys maxr |µr | ≤
r,s
r
s
q
P

N −1
N ∥A∥F < ∥A∥F [6].

• Lattices, blocks, and Wilson action: On Λ ∈ {Z4 , D̃4 }, each coarse block X ∈ B contains
4
b4 = 16 fine sites (B0Z = {0, 1}4 ; B0D̃4 = Vor16 consisting of 0, the 12 positive roots Φ+ , and
(2, 0, 0, 0), (1, 1, 1, 1), (1, 1, 1, −1)). The positive link directions have count dΛ = 4 on Z4
(zZ4 = 8 nearest neighbors, γZ4 = 1) and dΛ = 12 on D̃4 (zD̃4 = 24 nearest neighbors,
1
γD̃4 = 3√
), with coarse-block volume normalization giving the Wilson action
2
Λ
SW
(U ) =

X
cΛ
norm
Re Tr(IN − Up ),
2
g0 p

4

cZnorm = 2,

4
cD̃
norm =

√

2,

(2)

so that the quadratic fluctuation form around a curved background U with maximum plaΛ a⟩
Λ
Λ
quette angle θmax is 12 ⟨a, HU
coord with lower bound HU ≥ λ∞ I on the hard-blocked
subspace [7]. In particular, on a link with ∥ae ∥F ≤ R, the coordinate norm squared is
P 2
2
2
Λ 2
α ae,α = 2∥ae ∥F ≤ 2R , which produces the exact Chernoff ratio u := 2λ∞ R /dG in largefield tail estimates [7, 6].
• Hard-blocked scalar ghost Laplacian: On each coarse block X, the 15 zero-sum scalar
P
gauge-parameter modes satisfy x∈X ωx = 0 (rank ΠX = 15dG ). The background covariant

2


Λ
scalar Laplacian MFP,0 (U ) = γΛ ∆sc,U satisfies λΛ
sc I ≤ MFP,0 (U ) ≤ Λsc,ub I on the hardblocked scalar space, where

(

ΛΛ
sc,ub := 2γΛ zΛ =

16,
Λ = Z4 ,
√
8 2, Λ = D̃4 ,

(3)

Λ
Λ
yielding the contraction ratio ρ̃Λ
sc := 1 − λsc /Λsc,ub ∈ (0, 1) and the J-step scalar WN-FRD
covariance
2J
Csc,J (U ) := MFP,0 (U )−1 I − K̃sc
=


2J−1
X

1

ΛΛ
sc,ub k=0

K̃sc := I −

k
K̃sc
,

1
ΛΛ
sc,ub

MFP,0 (U ). (4)

For J = 1, Csc,1 (U ) = Λ−1
sc,ub (I + K̃sc ) has finite block range equal to the 1-step scalar
neighborhood Nsc (0) of cardinality 9 on Z4 and 25 on D̃4 .

2

All-Order Off-Block Faddeev–Popov Ghost-Loop Resummation

Write the full curved-background Faddeev–Popov operator in exponential coordinates Ue′ = eig0 ae Ue
as MFP (U, a) = MFP,0 (U ) + δMFP (U, a) [6], where for any hard-blocked scalar field ω,
δMFP (U, a) ω x = γΛ


X h

i

Φ(−ig0 adae ) − I ωx − Φ(ig0 adae ) − I Ue ωy Ue−1 ,


(5)

e=(x,y)

where Φ(z) := z/(1 − e−z ). For real θ ∈ (−2π, 2π), the Maurer–Cartan spectral defect satisfies
|Φ(±iθ) − 1| = ψ(|θ|/2), where
ψ(x) :=

q

x2 + (1 − x cot x)2 ,

x ∈ [0, π).

(6)

√
On the small-field
ball
R
:=
{a
:
∥a
∥
≤
R
∀e}
with
g
R
<
2π (so every eigenvalue
spread
e
0
R
F
√
√
obeys |θ| ≤ 2g0 R < 2π), every link operator satisfies ∥Φ(±ig0 adae ) − I∥op ≤ ψ(g0 R/ 2). Define
the J = 1 off-block ghost-loop transfer operator
B1 (a) := Csc,1 (U ) δMFP (U, a) =

1
ΛΛ
sc,ub

(I + K̃sc ) δMFP (U, a).

(7)

Theorem 2.1 (All-Order Off-Block Ghost-Loop Expansion and Full-vs-J Exponential Tail). Let
Λ ∈ {Z4 , D̃4 } and let U be any curved background configuration with positive hard-blocked scalar
Λ
Λ
Λ
floor λΛ
sc > 0 and contraction ratio ρ̃sc = 1 − λsc /Λsc,ub ∈ (0, 1). Let Nsc,2 (0) := Nsc (0) + Nsc (0)
Λ
denote the two-step scalar block neighborhood, with degree Dgh,1
:= |Nsc,2 (0)|. Then:
√
1. Exact normalization cancellation and operator norm: On RR with g0 R < 2π,
∥B1 (a)∥op ≤ β1 (g0 R) :=


1 + ρ̃Λ
sc ψ


g0 R
√
.
2


(8)

2. Exact two-step ghost graph and inclusion in GΛ
cov,1 : The block entries ΠX1 B1 (a)ΠX2
vanish unless X1 − X2 ∈ Nsc,2 (0), where
4

4

D̃4
D̃4
Dgh,1
= 169 = 132 < 1093 = Dcov,1
,

Z
Z
Dgh,1
= 41 < 323 = Dcov,1
,

(9)

with strict inclusion Nsc,2 (0) ⊂ GΛ
cov,1 (0) on both lattices. Moreover, every fine link entering
ΠX1 B1 (a)ΠX2 touches X2 and hence lies in EFP (X2 ) ⊂ Etot (X2 ) [6] with zero bridge blocks.

3


3. All-order closed-walk cluster decomposition: On any finite periodic volume of Nblk
Λ β < 1, the ghost log-determinant converges absolutely and admits the
blocks, whenever Dgh,1
1
exact support decomposition
ln det I + B1 (a) =


X

Ugh ({X}) +

X∈B

X

Ugh (S),

(10)

S⊂B
|S|≥2

where Ugh (S) depends only on fine links in X∈S EFP (X), vanishes unless S is connected in
the ghost-loop graph GΛ
gh,1 (edge set {X1 − X2 ∈ Nsc,2 (0)}), and obeys
S

Ugh ({X}) ≤ 15dG ln


1
,
1 − β1


(11)
|S|

Ugh (S) ≤

Λ )|S|−1 β
15dG (Dgh,1
1
Λ β
1 − Dgh,1
1

(|S| ≥ 2).

(12)

q
√
Λ := (cΛ / λΛ )ψ(g R/ 2) < 1 be the
4. Exact full-vs-J exponential ghost tail: Let ηFP
0
sc
FP
4

7/4 ). For every truncation
4
infinite-volume Gribov-free norm bound of [6] (cZFP = 4, cD̃
FP = 2
Λ
2J
Λ
Λ
order J ≥ 1 such that τJ := (ρ̃sc ) ηFP /(1 − ηFP ) < 1, on any finite periodic volume of Nblk
blocks,


1
1
ln det I + Csc (U ) δMFP − ln det I + Csc,J (U ) δMFP ≤ 15dG ln
Nblk
1 − τJ


.

(13)

√
Proof. (1) By (5), since ∥Φ(±ig0 adae ) − I∥op ≤ ψ(g0 R/ 2) and ∥Ue ωy Ue−1 ∥F = ∥ωy ∥F , triangle
inequality and Cauchy–Schwarz over the zΛ -regular graph yield


g0 R X X
g0 R
⟨η, δMFP ω⟩ ≤ γΛ ψ √
∥ηx ∥F ∥ωx ∥F + ∥ωy ∥F ≤ 2γΛ zΛ ψ √
∥η∥2 ∥ω∥2 .
2
2
x y∼x

√
√
−1
Hence ∥δMFP ∥op ≤ 2γΛ zΛ ψ(g0 R/ 2) = ΛΛ
sc,ub ψ(g0 R/ 2). Multiplying by ∥Csc,1 ∥op = Λsc,ub ∥I +
Λ
Λ
K̃sc ∥op ≤ Λ−1
sc,ub (1 + ρ̃sc ) cancels Λsc,ub identically, giving (8).
(2) Both Csc,1 (U ) = Λ−1
sc,ub (I + K̃sc ) and δMFP (U, a) couple blocks only across nearest fine
links, i.e., within Nsc (0). Hence their product B1 (a) has block range Nsc,2 (0) = Nsc (0) + Nsc (0).
Direct lattice enumeration (independently cross-checked in test_5 and Lean 4) yields |Nsc (0)| = 9,
|Nsc,2 (0)| = 41 on Z4 and |Nsc (0)| = 25, |Nsc,2 (0)| = 169 on D̃4 , with Nsc,2 (0) ⊂ GΛ
cov,1 (0) in
both cases. For any block pair (X1 , X2 ), ΠX1 B1 (a)ΠX2 = ΠX1 Csc,1 (U ) δMFP (U, a)ΠX2 ; because
δMFP (U, a) acts first on ΠX2 , only links e incident to a fine site of X2 enter δMFP (U, a)ΠX2 . Every
such link belongs to EFP (X2 ) ⊂ Etot (X2 ).
Λ β < 1 (hence β < 1), expand the real-matrix logarithm in closed block walks
(3) For Dgh,1
1
1
W = (X1 , . . . , Xm ) of length m ≥ 1 in GΛ
gh,1 :
ln det I + B1 (a) =


∞
X
(−1)m−1
m=1

m

X

Tr ΠX1 B1 ΠX2 B1 · · · ΠXm B1 ΠX1 .


(14)

W =(X1 ,...,Xm )

Grouping walks by their visited block set S = supp(W ) := {X1 , . . . , Xm } defines Ugh (S). Because
Λ
ΠXi B1 ΠXi+1 vanishes outside GΛ
gh,1 , S must be connected in Ggh,1 and every link in the trace lies
Sm
S
in i=1 EFP (Xi ) = X∈S EFP (X). Since rank(ΠX1 ) = 15dG and ∥ΠXi B1 ΠXi+1 ∥op ≤ β1 , each walk
trace has magnitude at most 15dG β1m . For S = {X}, only the unique constant walk (X, . . . , X)
P
m
exists at each length m ≥ 1, giving |Ugh ({X})| ≤ 15dG ∞
m=1 β1 /m = 15dG ln(1/(1 − β1 )). For
|S| ≥ 2, fix any anchor X ∈ S; any closed walk W = (X1 , . . . , Xm ) with supp(W ) = S has length
m ≥ |S| and visits X at some step j ∈ {1, . . . , m}. Choosing j (m choices) and the remaining m − 1
4


Table 1: Certified all-order off-block Faddeev–Popov ghost-loop bounds (Theorem 2.1) on 4D Z4
(Dgh,1 = 41) and D̃4 (Dgh,1 = 169), computed with 35-digit outward-rounded mpmath.iv. Here
Λ
Λ β (r Λ ) < 1, β (rounded up) is evaluated at g R = 10−3 ,
rloop
(rounded down) satisfies Dgh,1
1 loop
1
0
Λ
2J
−3
sc
Jsc satisfies (ρ̃sc )
≤ 10 , and ∆gh (rounded up) bounds the per-block SU(3) full-vs-Jsc logdeterminant error (13) at g0 R = 10−3 .
SU(3)

Curved-background regime

Λ
rloop
(≥)

β1 (10−3 ) (≤)

Jsc

∆gh

Z , θmax ≤ 0.00
Z4 , θmax ≤ 0.02
Z4 , θmax ≤ 0.04
Z4 , θmax ≤ 0.06

0.018395
0.018273
0.018153
0.018035

−3

1.326 × 10
1.335 × 10−3
1.344 × 10−3
1.353 × 10−3

26
29
33
38

2.321 × 10−4
2.492 × 10−4
2.550 × 10−4
2.694 × 10−4

D̃4 , θmax ≤ 0.000
D̃4 , θmax ≤ 0.002
D̃4 , θmax ≤ 0.006
D̃4 , θmax ≤ 0.010

0.004351
0.004349
0.004344
0.004340

1.360 × 10−3
1.361 × 10−3
1.362 × 10−3
1.363 × 10−3

43
44
45
46

3.029 × 10−4
2.840 × 10−4
2.949 × 10−4
3.088 × 10−4

4

(≤)

Λ
m−1 choices, including self-loops) yields at most m(D Λ )m−1 walks
steps in GΛ
gh,1 (at most (Dgh,1 )
gh,1
of length m. The factor m cancels 1/m, so

Ugh (S) ≤

∞
X

|S|

Λ
15dG (Dgh,1
)m−1 β1m =

m=|S|
−1/2

Λ )|S|−1 β
15dG (Dgh,1
1
Λ β
1 − Dgh,1
1

.

−1/2

Λ < 1 [6]. Because K̃
(4) Let KFP := MFP,0 δMFP MFP,0 , which satisfies ∥KFP ∥op ≤ ηFP
sc
1/2

commutes with MFP,0 , similarity by MFP,0 transforms I +Csc δMFP into I +KFP and I +Csc,J δMFP
2J )K . Therefore
into I + (I − K̃sc
FP
2J
2J
(I + KFP )−1 I + (I − K̃sc
)KFP = I − (I + KFP )−1 K̃sc
KFP =: I − ∆J ,


Λ )−1 (ρ̃Λ )2J η Λ = τ < 1. Since the real matrix I − ∆ acts on a space
where ∥∆J ∥op ≤ (1 − ηFP
J
J
sc
FP
of dimension 15dG Nblk , its singular values lie in [1 − τJ , 1 + τJ ] and its determinant is positive
P
(continuously connected to 1 along t 7→ I − t∆J ), so | ln det(I − ∆J )| = | k ln σk (I − ∆J )| ≤
15dG Nblk ln(1/(1 − τJ )), proving (13).
Λ
Table 1 reports the 35-digit interval-certified off-block ghost-loop convergence radii rloop
(the
Λ β < 1), the transfer bound β at g R = 10−3 , the truncation order
largest 6-digit g0 R ensuring Dgh,1
1
1
0
2Jsc ≤ 10−3 , and the resulting per-block SU(3) full-versus-J log-determinant tail
Jsc achieving (ρ̃Λ
)
sc
sc
bound ∆gh .

3

Exact Nonlinear b = 2 Bałaban Hard-Blocking Constraint Jacobian

Λ
In a b = 2 Bałaban blocking step, each coarse link (X, X + r) (r ∈ ΦΛ
+ , |Φ+ | = dΛ ) averages 2-step
fine parallel transports along direction r originating in block X. To analyze its nonlinear differential
cleanly, we first establish an exact combinatorial partition lemma valid simultaneously on Z4 and
D̃4 .

Lemma 3.1 (Exact Global 8-Pair b = 2 Disjoint 2-Step Path Partition). On both Λ = Z4 (B0 =
{0, 1}4 , coarse sublattice 2Z4 ) and Λ = D̃4 (B0 = Vor16 , coarse sublattice 2D4 ), for every positive
link direction r ∈ ΦΛ
+ the coset translation map τr : B0 → B0 defined by τr (z) ≡ z + r (mod 2Λ) is
a fixed-point-free involution (τr2 = idB0 and τr (z) ̸= z for all z ∈ B0 ). Consequently, B0 partitions
into 8 disjoint unordered orbits {zp , zp′ } (p = 1, . . . , 8). Fixing one canonical representative xp ∈
5


{zp , zp′ } per orbit defines 8 two-step paths xp → xp + r → xp + 2r whose 16 fine links have start sites
hitting all 16 distinct cosets of Λ/2Λ. As X ranges over 2Λ, the translated 16-link sets LX,r :=
S8
p=1 {(X + xp , X + xp + r), (X + xp + r, X + xp + 2r)} are globally pairwise disjoint across all (X, r)
and partition all fine links of Λ. Specifically, on Z4 choosing xp with xp + r ∈ B0 keeps all 16 links
Z4 ∪ E Z4 ); on D̃ , choosing x with x + r ∈ Vor
inside X + B0 (0 extra links outside EW
4
p
p
16 whenever
FP
available (62 of 96 orbits across the 12 positive roots) and the lexicographically smaller orbit element
D̃4
D̃4
(X), while every
(X)∪EFP
on the remaining 34 orbits places exactly 34 second-step links outside EW
D̃4
endpoint of all 34 links remains inside N0,W (X) (19 blocks).
Proof. Since r ∈ Λ \ 2Λ, adding 2r ∈ 2Λ is trivial modulo 2Λ, so τr2 = idB0 . Moreover, τr (z) = z
would imply r ∈ 2Λ, impossible because every primitive step in Z4 has odd ℓ1 parity and every root
r ∈ Φ+ of D4 has two odd coordinates (hence r/2 ∈
/ Z4 and r ∈
/ 2D4 ). Because B0 is a complete
set of 16 coset representatives of Λ/2Λ, τr partitions B0 into 8 disjoint 2-orbits {zp , zp′ }. For any
single choice xp ∈ {zp , zp′ }, the two start sites xp and xp + r represent the two distinct cosets xp and
τr (xp ) modulo 2Λ. Hence {xp , xp + r}8p=1 hits every coset of Λ/2Λ exactly once, so translating by
X ∈ 2Λ partitions all fine links of direction r in Λ into globally disjoint 16-link sets LX,r . Direct
enumeration over all 12 positive roots of Vor16 (verified independently in certify_ym237.py and
D̃4
D̃4
, and
∪ EFP
test_5) confirms the 62 + 34 = 96 orbit split, the 34 second-step links outside EW
D̃4
right-endpoint containment inside N0,W (X).
Parameterizing fluctuations a around the background-blocked coarse link U (1) in the U -paralleltransport gauge (so that Qnl
X,r (0) = 0 by construction, with any background curvature offset ab(1)
sorbed into U ), write Xp , Yp ∈ su(N ) (∥Xp ∥F , ∥Yp ∥F ≤ R) for the two fine fluctuations of pair
p ∈ {1, . . . , 8} in LX,r , and define the 2-step Lie-algebraic path product
Z(X, Y ) :=


1
ln eig0 X eig0 Y ∈ su(N ).
ig0

(15)

nl
16 → su(N ) by
Normalize the linear and nonlinear hard-blocking maps Qlin
X,r , QX,r : su(N )

Qlin
X,r (a) :=

8
1X
(Xp + Yp ),
4 p=1

Qnl
X,r (a) :=

8
1X
Z(Xp , Yp ),
4 p=1

(16)

1
lin ∗
lin ∗
16 in the coordinate inner
so that Qlin
X,r (QX,r ) = IdG with (QX,r ) (V ) = 4 (V, V, . . . , V ) ∈ su(N )
product (1). Writing the orthogonal decomposition a = a⊥ + (Qlin )∗ v with Qlin (a⊥ ) = 0 and
v = {vX,r } ∈ su(N )dΛ Nblk , Fubini’s theorem evaluates the hard-blocking Dirac delta directly on the
flat hyperplane {Qlin (a⊥ ) = 0}:

δ Qnl
Λ (a) da =


dΛ
Y Y

lin ∗
det DQnl
X,r (a) (QX,r )

X∈B r=1

 −1

da⊥ =:

Y

JQ,X (a) da⊥ ,

(17)

X∈B

where a = a⊥ + (Qlin )∗ ϕ(a⊥ ) is the unique small-field solution of Qnl
Λ (a) = 0 guaranteed by the
submersion theorem below, and the block factorization holds exactly because Lemma 3.1 ensures
that the 16 fine links entering Qnl
X,r are completely disjoint across distinct (X, r).
Theorem 3.2 (Exact Nonlinear b = 2 BCH Submersion and Block-Decoupled Jacobian Bounds).
On Λ ∈ {Z4 , D̃4 } and for every N ≥ 2, suppose g0 R satisfies 2 sin(g0 R/2) < 1 and define


θZ (g0 R) := 2 arcsin 2 sin

g0 R
,
2


 g0 R
g0 R
εQ (g0 R) := ψ θZ (g0 R) + √ + sin √
.
2
2


Then on the small-field ball RR :

6


(18)


1. Exact BCH differential: For every pair (X, Y ) with ∥X∥F , ∥Y ∥F ≤ R and every tangent
variation (δX, δY ),


DZ(X, Y )[δX, δY ] = Φ(ig0 adZ ) e−ig0 adY Φ−1 (ig0 adX ) δX + Φ−1 (ig0 adY ) δY ,
where Φ−1 (z) = (1 − e−z )/z =

(19)

R 1 −sz
ds.
0 e

lin ∗
2. Uniform transverse submersion defect: Writing DQnl
X,r (a)(QX,r ) = IdG + EQ,X,r (a),
we have
(20)
EQ,X,r (a) op ≤ εQ (g0 R)

uniformly in N ≥ 2, the background U , and a ∈ RR . Whenever εQ (g0 R) < 1 (which
holds for all g0 R ≤ 0.25 with spectral margin ≥ 0.136039, and in fact up to g0 R ≤ 0.28),
lin ∗
DQnl
X,r (a)(QX,r ) is invertible with positive determinant.
3. Per-block nonlinear blocking log-Jacobian bound: Defining HQ,X (a) := ln JQ,X (a) =
P Λ
− dr=1
ln det(IdG + EQ,X,r (a)),
1
HQ,X (a) ≤ dΛ dG ln
.
1 − εQ (g0 R)
!

(21)

Proof. (1) Differentiating eig0 Z = eig0 X eig0 Y using the standard right-trivialized exponential derivative e−ig0 A D(eig0 A )[δA] = ig0 Φ−1 (ig0 adA )δA gives
ig0 Φ−1 (ig0 adZ )DZ[δX, δY ] = e−ig0 Y ig0 Φ−1 (ig0 adX )δX eig0 Y + ig0 Φ−1 (ig0 adY )δY.


Canceling ig0 and applying Φ(ig0 adZ ) yields (19) (verified against central finite differences on live
SU(3) pairs to < 10−8 in test_4).
1 P8
lin ∗
(2) By (16), DQnl
p=1 Ap Bp V , where for each pair p = (Xp , Yp ),
X,r (a)(QX,r ) V = 8
Ap := Φ(ig0 adZp ),

1
1
Bp := e−ig0 adYp Φ−1 (ig0 adXp ) + Φ−1 (ig0 adYp ).
2
2

Since i adXp , i adYp , i adZp are real skew-symmetric on the Hermitian subspace (su(N ), ⟨·, ·⟩coord )
(equivalently, adXp , adYp , adZp are Hermitian on the complexification su(N )C ), the operators Ap , Bp
preserve su(N ) and have spectrum {Φ(iy)} and { 21 e−iy Φ−1 (ix)+ 12 Φ−1 (iy)} on R. Since |Φ−1 (iy)| =
R
| 01 e−isy ds| ≤ 1 and |e−iy | = 1 for all y ∈ R, we have the exact contraction bound ∥Bp ∥op ≤
1
2 (1 · 1 + 1) = 1. Therefore, with zero cross-term,
∥Ap Bp − I∥op = ∥(Ap − I)Bp + (Bp − I)∥op ≤ ∥Ap − I∥op + ∥Bp − I∥op .
To bound ∥Bp − I∥op , write
 1

 1
1
Bp − I = e−ig0 adYp Φ−1 (ig0 adXp ) − I + e−ig0 adYp − I + Φ−1 (ig0 adYp ) − I .
2
2
2

For
) with ∥A∥F ≤
R, the eigenvaluesR y = g0 (µr − µs ) of g0 √
adA obey |y| ≤
√ any A ∈ su(N
R
2g0 R. Hence |Φ−1 (iy) − 1| = | 01 (e−isy − 1) ds| ≤ 01 s|y| ds = 21 |y| ≤ g0 R/ 2, and |e−iy −
√
√
1| = 2 sin(|y|/2) ≤ 2 sin(g0 R/ 2). Summing the three terms gives ∥Bp − I∥op ≤ 21 (g0 R/ 2) +
√
√
√
√
sin(g0 R/ 2) + 21 (g0 R/ 2) = g0 R/ 2 + sin(g0 R/ 2).
To bound ∥Ap − I∥op , note that every eigenvalue µj of Xp or Yp satisfies |µj | ≤ R, so ∥eig0 Xp −
I∥op ≤ 2 sin(g0 R/2) and likewise for Yp . By unitary invariance of the operator norm,
∥eig0 Zp − I∥op = ∥eig0 Xp eig0 Yp − I∥op
≤ ∥e

ig0 Xp

− I∥op + ∥e

ig0 Yp

7

g0 R
.
− I∥op ≤ 4 sin
2


Table 2: Certified nonlinear b = 2 hard-blocking constraint submersion and Jacobian bounds
(Theorem 3.2), computed with 35-digit outward-rounded mpmath.iv. Rows 1–4 report the singlecoarse-link SU(3) (dG = 8) bounds across g0 R ∈ [0.01, 0.25]; rows 5–8 report the full per-block
log-Jacobian bound |HQ,X | ≤ dΛ dG ln(1/(1 − εQ )) at g0 R = 0.01 with block constraint dimension
dΛ dG .
Regime (rows 1–4: 1-link; rows 5–8: per-block)

θZ / dΛ dG

εQ (≤)

ub
HQ
(≤)

1 − εQ (≥) / status

g0 R = 0.01 (SU(3) 1-link)
g0 R = 0.05 (SU(3) 1-link)
g0 R = 0.15 (SU(3) 1-link)
g0 R = 0.25 (SU(3) 1-link)

0.020001
0.100032
0.300853
0.504017

0.034143
0.170791
0.514313
0.863961

0.277915
1.498258
5.777525
15.958464

0.965857
0.829209
0.485687
0.136039

12
32
60
96

0.034143
0.034143
0.034143
0.034143

0.416872
1.111657
2.084356
3.334969

SUBMERSION_OK
SUBMERSION_OK
SUBMERSION_OK
SUBMERSION_OK

Z4 , SU(2), g0 R = 0.01
Z4 , SU(3), g0 R = 0.01
Z4 , SU(4), g0 R = 0.01
D̃4 , SU(3), g0 R = 0.01

Consequently every eigenvalue νr of Zp satisfies 2 sin(g0 |νr |/2) ≤ 4 sin(g0 R/2), so
g0 R
g0 |νr | ≤ 2 arcsin 2 sin
2


= θZ (g0 R).

Thus g0 |νr −νs |/2 ≤ θZ (g0 R), giving ∥Ap −I∥op ≤ ψ(θZ (g0 R)). Averaging over the 8 pairs gives (20).
(3) For εQ < 1, each real dG × dG matrix IdG + EQ,X,r has singular values in [1 − εQ , 1 + εQ ] and
positive determinant (homotopic to IdG along t 7→ IdG +tEQ,X,r ). Because | ln(1±x)| ≤ ln(1/(1−x))
for x ∈ [0, 1), summing over r = 1, . . . , dΛ yields (21).
Table 2 gives the 35-digit certified values of θZ , εQ (g0 R), the spectral margin 1 − εQ , and the
ub across g R ∈ [0.01, 0.25], N ∈ {2, 3, 4}, and both Z4 and D̃ .
per-block log-Jacobian bound HQ,X
0
4

4

Complete Single-Step Coupled Kotecký–Preiss Convergence

We now assemble all four single-step interaction terms on the coupled J = 1 curved-background
white-noise Gaussian measure dµCloc,1 (U ) [7, 6]:
1. the non-Gaussian Wilson remainder VW,X (a), obeying |VW,X | ≤ MVΛ g0 R3 , where
s
4
MVZ = 2048

N −1
,
N

√

MVD̃4 = 6912

s

2

N −1
;
N

2. the exact Haar exponential-coordinate log-Jacobian HHaar,X (a) [6], obeying |HHaar,X | ≤
ub (g R) with nZ4 = 64, nD̃4 = 192, and
HHaar
0
own
own
"
ub
HHaar
(g0 R) := nΛ
own

#

N g04 R4
N 2 2
 ;
g0 R +
12
720 1 − g02 R2 /(2π 2 )

3. the exact nonlinear b = 2 hard-blocking constraint log-Jacobian HQ,X (a) from Theorem 3.2;
4. the self-block ghost loops Ugh ({X}) and all-order off-block ghost loops {Ugh (S)}|S|≥2 from
Theorem 2.1.
Λ (X) := E Λ (X) ∪ E Λ (X) ∪ E Λ (X), where E Λ (X) :=
Let Etot
W
Q
Q
FP

LX,r is the 16dΛ -link
r∈ΦΛ
+
Q
nl
support of the nonlinear blocking map QX from Lemma 3.1, and let χR,X := e∈E Λ (X) 1{∥ae ∥F ≤R} .
tot
Z4 | = 192 and |E D̃4 | = 566 + 34 = 600, while
By Lemma 3.1 and [6], we have exact cardinalities |Etot
tot
8

S


Λ (X) preserves N
4
right-endpoint ownership of all links in Etot
0,tot = N0,W (11 blocks on Z , 19 blocks
4
D̃4
Z4
on D̃4 ), Finner multiplicity q1Z = 23, q1D̃4 = 90, and overlap degree Dcov,1
= 323, Dcov,1
= 1093.
Q
loc
Setting WX (a) := VW,X (a) − HHaar,X (a) − HQ,X (a) − Ugh ({X}) and χR,S := X∈S χR,X , the
Q
Q
identity χR,S X∈B χR,X = X∈B χR,X gives the exact pointwise Mayer factorization
loc

χR,X e−WX (a)

Y

 Y

X∈B

eUgh (S) ≡

S⊂B
|S|≥2

Y


1 + f˜X (a)

X∈B

1 + gS (a) ,

Y

(22)


S⊂B
|S|≥2

where f˜X := χR,X e−WX − 1 and gS := χR,S (eUgh (S) − 1) is L∞ -bounded deterministically by
ḡS := supχR,S =1 |eUgh (S) − 1|. Because Nsc,2 (0) ⊂ GΛ
cov,1 (0) (Theorem 2.1(2)), the union of the
white-noise covariance overlap graph and the ghost-loop graph is simply GΛ
cov,1 . Grouping connected
Λ
clusters V ⊂ B of Gcov,1 gives the complete polymer partition function
loc

Zcomp = 1 +

X 1

k!
k≥1

k
Y

X

Zcomp (Vi ),

(23)

i=1
V1 ,...,Vk ⊂B
pairwise Gcov,1 -disjoint

with polymer activity
"

Zcomp (V ) =

X

ECloc,1 (U )

X∈A

(A,S) connected
on V
S
A∪ S=V

#

f˜X (a)

Y

Y

gS (a) ,

(24)

S∈S

where A ⊆ V and S ⊆ P≥2 (V ) := {S ⊆ V : |S| ≥ 2}.
Lemma 4.1 (Exact Cover-Root Scaling Inequality). Let V be a finite nonempty set, ζloc ≥ 0,
{ḡS }S∈P≥2 (V ) nonnegative weights, and t ∈ (0, 1]. Then
|A| Y
ḡS
ζloc
S∈S
A⊆V, S⊆P
(V
)
S ≥2
A∪ S=V

X

S∈P≥2

ḡS
1 + |S| .
t
(V )

|A|

P

|V |

≤ ζloc + t

Y


(25)

Proof. Expanding the right-hand side completely yields
|V |

ζloc + t

Y
S∈P≥2

ḡS
1 + |S|
t
(V )


=

X

ζloc t|V \A|−

X

S∈S

A⊆V S⊆P≥2 (V )

|S|

Y

ḡS .

S∈S

Every summand is nonnegative. Restricting the sum to covers satisfying A ∪ S =
P V implies
S
S
P
|V \A|− S∈S |S|
V \ A ⊆ S∈S S, so |V \ A| ≤ | S∈S S| ≤ S∈S |S|. Since 0 < t ≤ 1, we obtain t
≥1
term by term, proving (25).
S

Theorem 4.2 (Complete Single-Step Coupled Kotecký–Preiss Convergence). Let Λ ∈ {Z4 , D̃4 },
N ≥ 2, and suppose the curved background U has gauge floor λΛ
∞ > 0 and scalar contraction
Λ
Λ
2
ρ̃sc ∈ (0, 1). Choose R > 0 with u := 2λ∞ R /dG > 1, and let g0 > 0 satisfy εQ (g0 R) < 1,
1
Λ β (g R) ≤ 1, and u
Λ
2
Λ
tcov := 64Dgh,1
1 0
off,max := 15dG Dgh,1 β1 /(1 − Dgh,1 β1 ) ≤ 2 . Define
ub
wloc := MVΛ g0 R3 + HHaar
(g0 R) + dΛ dG ln


dG

Λ
ζloc := ewloc − 1 + |Etot
| e− 2 (u−1−ln u)


1
1 − εQ (g0 R)
1/q1Λ

ζtot := eεgh ζloc + tcov .

,

!

1
+ 15dG ln
,
1 − β1 (g0 R)

εgh :=


15dG
,
Λ
4032 Dgh,1


(26)
(27)
(28)


9


|V |

Then every polymer V ⊂ B satisfies |Zcomp (V )| ≤ ζtot . Consequently, whenever
Λ
e Dcov,1
ζtot

≤1

Λ
1 − 4e (Dcov,1
− 1) ζtot

⇐⇒

1

ζtot ≤

(29)

,

Λ
e 5Dcov,1
−4

the complete polymer cluster expansion (23) converges absolutely and uniformly in the volume
|V | → ∞ with exponential decay of truncated correlations at rate a = 1 in the Kotecký–Preiss
criterion.
Proof. Pulling the deterministic L∞ bound S∈S |gS | ≤ S∈S ḡS outside the Gaussian expectation
in (24) and applying Finner’s generalized Hölder inequality [9] on the product white-noise space of
Cloc,1 (U ) (whose overlap multiplicity is q1Λ [7, 6]) gives
Q

"

ECloc,1 (U )

Y

f˜X

X∈A

Q

#
Y

gS

S∈S

!

≤

Y

Y

ḡS

S∈S

X∈A

∥f˜X ∥ qΛ ≤ ζloc

|A| Y

L 1

ḡS ,

S∈S

Λ
Λ | links and
where ∥f˜X ∥ qΛ ≤ (ewloc − 1) + P(χR,X = 0)1/q1 ≤ ζloc by the union bound over |Etot

L 1

the exact dG -dimensional Gaussian Chernoff bound plf ≤ e−(dG /2)(u−1−ln u) [7, 6]. Dropping the
connectivity constraint in (24) and applying Lemma 4.1 at t = tcov ∈ (0, 1] yields
|V |

Zcomp (V ) ≤ (ζloc + tcov )

exp

X

ḡS

!

!

|V |

≤ (ζloc + tcov )

|S|
S∈P≥2 (V ) tcov

X ḡS
|V |
exp
max
,
2 X∈V S∋X t|S|
cov
|S|≥2

using 1 + x ≤ ex and double-counting each S with |S| ≥ 2 over its |S| ≥ 2 vertices. By Theorem 2.1(3), |Ugh (S)| ≤ uoff,max ≤ 21 for every |S| ≥ 2, and since |ez − 1| ≤ 2|z| on |z| ≤ 21 , we have
ḡS ≤ 2|Ugh (S)|. Hence
∞ 15d (D Λ )m−1 β m
X |Ugh (S)|
X
1 X ḡS
G
1
gh,1
≤
≤
,
m
|S|
|S|
2 S∋X tcov
tcov
tcov
m=2
S∋X
|S|≥2

|S|≥2
−|S|

because every closed walk W of length m with supp(W ) = S satisfies |S| ≤ m (so tcov ≤ t−m
cov for
Λ )m−1 closed walks of length m visit X (canceling 1/m in (14)).
0 < tcov ≤ 1) and at most m(Dgh,1
Λ β /t
Substituting Dgh,1
1 cov = 1/64 gives the exact geometric series
15dG (1/64)2
15dG
15dG
=
=
= εgh ,
Λ
Λ
Λ
Dgh,1 1 − 1/64
64 · 63 Dgh,1
4032 Dgh,1
|V |

proving |Zcomp (V )| ≤ [eεgh (ζloc + tcov )]|V | = ζtot . Finally, for the Kotecký–Preiss criterion [12]
at a = 1 on GΛ
cov,1 , the standard tree bound for connected k-vertex polymers rooted at a fixed
Λ
Λ
block (at most 4k−1 (Dcov,1
− 1)k−1 rooted trees of size k when each block has Dcov,1
− 1 neighbors,
Λ
multiplied by Dcov,1 for incompatibility with a reference block) yields
X

|V |

Zcomp (V ) e

V ̸∼X0

Λ
≤ Dcov,1

∞
X

k−1

Λ
4(Dcov,1
− 1)

k=1

(eζtot )k =

Λ
e Dcov,1
ζtot
Λ
1 − 4e(Dcov,1
− 1)ζtot

≤ 1,

completing the proof.
Table 3 reports the 35-digit certified complete single-step coupled Kotecký–Preiss thresholds
gKP across 8 representative curved-background regimes on Z4 and D̃4 for SU(2), SU(3), and SU(4).
Figure 1 visualizes both the nonlinear BCH submersion margin 1 − εQ (g0 R) across g0 R ∈ [0, 0.25]
and the certified complete single-step KP coupling thresholds gKP across all 8 regimes.
10


Table 3: Certified complete single-step coupled J = 1 Kotecký–Preiss thresholds (Theorem 4.2)
incorporating simultaneously Wilson remainders, exact Haar Jacobians, nonlinear b = 2 blocking
Λ β ), certified
Jacobians HQ,X , and all-order off-block Faddeev–Popov ghost loops (tcov = 64Dgh,1
1
∗
ub
with 35-digit outward-rounded mpmath.iv. Here R (rounded up), HQ and tcov (rounded up at
gKP ), and gKP (rounded down) satisfy (29) strictly.
Complete single-step regime

R∗ (≤)

ub
HQ,X
(gKP ) (≤)

tcov (gKP ) (≤)

gKP (≥)

Z4 , θmax ≤ 0.02, SU(2)
Z4 , θmax ≤ 0.02, SU(3)
Z4 , θmax ≤ 0.02, SU(4)
Z4 , θmax ≤ 0.04, SU(3)
Z4 , θmax ≤ 0.06, SU(3)

13.1803
13.8241
14.4375
17.3056
25.4705

2.232 × 10−8
4.685 × 10−8
7.593 × 10−8
2.990 × 10−8
1.380 × 10−8

1.908 × 10−6
1.502 × 10−6
1.298 × 10−6
9.645 × 10−7
4.482 × 10−7

4.132 × 10−11
3.101 × 10−11
2.567 × 10−11
1.580 × 10−11
4.958 × 10−12

D̃4 , θmax ≤ 0.002, SU(2)
D̃4 , θmax ≤ 0.002, SU(3)
D̃4 , θmax ≤ 0.006, SU(3)

37.7145
38.6339
49.6975

5.054 × 10−10
1.113 × 10−9
6.721 × 10−10

6.049 × 10−8
4.992 × 10−8
3.020 × 10−8

1.090 × 10−13
8.782 × 10−14
4.125 × 10−14

(a) BCH submersion margin 1 − εQ (g0 R)

1 − εQ
1.00

0.966

(b) Complete KP threshold log10 gKP

log10 gKP
-10

0.829

-11

0.75

-12

0.486

0.50

Z4 (Dcov,1 = 323)

D̃4 (Dcov,1 = 1093)
-13
0.136

0.25

-14

Invertible (εQ < 1, all N ≥ 2)
0.00
0.00

0.05

0.10

0.15

0.20

0.25

g0 R

Regime

-15
Z2

Z3

Z4 Z34 Z36 D2 D3 D36

Figure 1: Summary of certified nonlinear blocking and complete single-step Kotecký–Preiss results.
(a) Certified submersion margin 1 − εQ (g0 R) from Table 2, uniformly positive for all g0 R ≤ 0.25
and all SU(N ). (b) Certified complete single-step KP coupling thresholds log10 (gKP ) from Table 3,
ordered by rows 1–8: Z2, Z3, Z4 (Z4 , θmax ≤ 0.02, N = 2, 3, 4); Z34 , Z36 (Z4 , SU(3), θmax ≤
0.04, 0.06); D2, D3 (D̃4 , θmax ≤ 0.002, N = 2, 3); and D36 (D̃4 , SU(3), θmax ≤ 0.006).

5

Computational Certification, Lean Verification, and Scope

5.1

Reproducible Verification Stack

Every numerical entry in Tables 1–3 is produced deterministically by the zero-float script src/
certify_ym237.py using 35-digit outward-rounded interval arithmetic (mpmath.iv) with exact
rational interval back-verification of every formatted endpoint, serialized to artifacts/ym237_
certified.json (24 rows, runtime 1.45 s). Independent verification comprises:
• Zero-axiom Lean 4.36.0 combinatorial checks (lean/Core.lean): Five standalone
Nat theorems (ym237_ghost_loop_block_degrees, ym237_b2_eight_pair_partition_
and_jacobian_dims, ym237_cover_root_ghost_scaling_constants, ym237_combined_
supports_and_kp_denominators, and ym237_sun_dims_and_action_constants) compile
cleanly with -DwarningAsError=true and depend on zero axioms (#print axioms). As
in [7, 6], these formalize only the finite integer and combinatorial identities (such as
Dgh,1 = 41, 169, 62 + 34 = 96, 566 + 34 = 600, 64 × 63 = 4032, dΛ dG , and KP denominators), not Lie groups, Hilbert-space operators, or Gaussian measures.
• Independent pytest suite (tests/test_ym237.py, 7/7 passing): Includes an AST zerofloat audit of certify_ym237.py; schema and monotonicity checks across all 24 certified rows;
live curved SU(2) off-block ghost-loop trace summation and full-versus-J log-determinant
11


tail checks; live SU(3) 8-pair nonlinear BCH differential verification against central finite
differences (< 10−8 ) and Jacobian norm checks across g0 R ∈ {0.05, 0.15, 0.25}; independent
re-enumeration of Dgh,1 = 41, 169, the 62 + 34 Vor16 orbit partition, global 16-coset disjointD̃4
ness, |Etot
| = 600, and N0,tot = N0,W ; exact brute-force verification of Lemma 4.1 on K4 at
both ζloc = 0 (pure off-block ghost covers) and ζloc = 10−4 ; and an independent log-space
recomputation (avoiding IEEE float64 underflow on D̃4 ) of all 8 rows of Table 3.

5.2

Candid Scope and Outlook

Theorem 4.2 closes all four single-step small-field measure components (Wilson action, Haar Jacobian, nonlinear b = 2 blocking Jacobian, and all-order off-block Faddeev–Popov ghost loops)
simultaneously at m2 = 0, subject to three explicit scope boundaries:
1. Fixed J = 1 covariance truncation: While Theorem 2.1(4) bounds the full-versus-J ghost
log-determinant error exponentially in J (∆gh ≤ 3.1 × 10−4 at Jsc ≤ 46), the coupled cluster
expansion of Theorem 4.2 acts on the J = 1 finite-range gauge and ghost covariances (Cloc,1
and Csc,1 ). Passing to J → ∞ requires a scale-by-scale integration of the remaining spectral
shells K̃ 2j (j ≥ 1), which is the natural next step for a multi-scale WN-FRD RG step.
2. Implicit-function slice shift: Equation (17) bounds the exact transverse blocking Jacobian
lin ∗ −1 on the R-ball, while Theorem 4.2 evaluates the expectation over
| det(DQnl
X,r (a)(QX,r ) )|
a⊥ ∼ dµCloc,1 (U ) with VW,X , HHaar,X , HQ,X , Ugh , and χR,X evaluated at a⊥ rather than at
the shifted nonlinear slice a⊥ + (Qlin )∗ ϕ(a⊥ ). Propagating the O(g0 R2 ) implicit-function shift
ϕ(a⊥ ) into the action, Jacobians, and cutoff produces an additional small-field perturbation
of the same O(g0 R3 ) scaling as VW,X , to be incorporated when tracking the renormalized
effective action across multiple blocking steps b = 2 → b = 4 → · · · .
3. Single-step small-field regime: Large-field regions outside RR are excluded by the cutoff
χR,X and bounded via Gaussian tails in Theorem 4.2; full ultraviolet stability across arbitrarily many RG steps and infrared mass-gap generation in four-dimensional SU(N ) Yang–Mills
theory remain major open constructive problems [11].

References
[1] Tadeusz Bałaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics, 98(1):17–51, 1985.
[2] Tadeusz Bałaban. Renormalization group approach to lattice gauge field theories. I. Generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109(2):249–301, 1987.
[3] Tadeusz Bałaban. Large field renormalization. I. The basic step of the R operation. Communications in Mathematical Physics, 122(2):175–202, 1989.
[4] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review
D, 26(10):2955–2960, 1982.
[5] Jonathan Dimock. The renormalization group according to Bałaban – I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[6] Lluís Eriksson. Exact all-SU(n) Haar exponential-coordinate Jacobian bounds, Gribov-free
curved-background Faddeev–Popov ghost positivity at m2 = 0, and full Wilson–Haar–ghost
coupled Kotecký–Preiss convergence on 4D Z4 and D̃4 . AIRR.SCIENCE Preprint ARR-20261FSA48XWQG8Z2TST, 2026.

12


[7] Lluís Eriksson. Exact gauge-invariant non-Abelian curved-background Bochner–Weitzenböck
dominance on 4D Z4 and D̃4 , explicit PSD white-noise finite-range decomposition of the hardblocking m2 = 0 Bałaban covariance, and coupled finite-range Kotecký–Preiss convergence.
AIRR.SCIENCE Preprint ARR-2026-4EB1CR1Q828SBTQ5, 2026.
[8] Ludvig D. Faddeev and Victor N. Popov. Feynman diagrams for the Yang–Mills field. Physics
Letters B, 25(1):29–30, 1967.
[9] Helmut Finner. A generalization of Hölder’s inequality and some probability inequalities.
Annals of Probability, 20(4):1893–1901, 1992.
[10] Vladimir N. Gribov. Quantization of non-Abelian gauge theories. Nuclear Physics B, 139(1–
2):1–19, 1978.
[11] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In The Millennium Prize
Problems, pages 129–152. Clay Mathematics Institute and American Mathematical Society,
2006.
[12] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.

13

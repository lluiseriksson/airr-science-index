# Tri-Geometry Calogero-Sutherland Matrix Riccati Laws, Compact Unitary Isoperimetry, and Bezoutian-Schur-Hadamard Reductions for Finite Free Information Inequalities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-54VXZWBFHR9E59ES/](https://airr.science/papers/ARR-2026-54VXZWBFHR9E59ES/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-54VXZWBFHR9E59ES/ARR-2026-54VXZWBFHR9E59ES-v1.pdf](https://airr.science/papers/ARR-2026-54VXZWBFHR9E59ES/ARR-2026-54VXZWBFHR9E59ES-v1.pdf)
- **AIRR Identifier:** `ARR-2026-54VXZWBFHR9E59ES` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability Theory, Complex Analysis, Operator Theory
- **Keywords:** Finite free convolution, Calogero-Sutherland matrix Riccati law, Unitary finite free Stam inequality, Compact unitary isoperimetry, Logarithmic Sobolev inequality, Bezoutian and Schur-Cohn matrices, Clark measures, Lowner-Heinz interpolation, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.90/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202654vxzwbfhr9e59es.v1](https://n2t.net/ark:/77985/a1arr202654vxzwbfhr9e59es.v1)

## How to Cite

> Lluis Eriksson (2026). Tri-Geometry Calogero-Sutherland Matrix Riccati Laws, Compact Unitary Isoperimetry, and Bezoutian-Schur-Hadamard Reductions for Finite Free Information Inequalities. AIRR.SCIENCE, ARR-2026-54VXZWBFHR9E59ES (v1). https://airr.science/papers/ARR-2026-54VXZWBFHR9E59ES/

```bibtex
@article{arr_2026_54vxzwbfhr9e59es,
  author  = {Lluis Eriksson},
  title   = {{Tri-Geometry Calogero-Sutherland Matrix Riccati Laws, Compact Unitary Isoperimetry, and Bezoutian-Schur-Hadamard Reductions for Finite Free Information Inequalities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-54VXZWBFHR9E59ES (v1)},
  url     = {https://airr.science/papers/ARR-2026-54VXZWBFHR9E59ES/},
}
```

## Abstract

We establish four structural theorems advancing the open finite free information inequalities for additive (R), multiplicative (R_+), and unitary (T) finite free convolutions (Conjectures 1.1 and 1.2 in this paper, corresponding to Conjectures 1.10 and 1.11 of ARR-2026-6JH1PBJ008938A7P). First, we prove a universal tri-geometry Calogero-Sutherland matrix Riccati law dL/dt = L^2 + kappa*L - 6*L^(4) valid for all degrees n >= 2 across all three constant-curvature geometries kappa in {-1, 0, +1}, via a single triple-factorization identity; this yields the all-n finite-time inverse-Laplacian heat contraction, the exact first-order expansion of Conjecture 1.2 along heat flows, complete convexity of finite free Fisher information (Phi_n''(t) >= 0), and third-derivative monotonicity of finite free entropy. Second, we prove a sharp tri-geometry curvature dichotomy for the score-energy functional <s_P, L_P^+ s_P> across T, R, and R_+, from which we deduce an exact all-n exponential unitary heat-Stam inequality, an all-n compact unitary isoperimetric inequality E_n^T(P)/(1 - E_n^T(P)) * Phi_n^T(P) >= n^2(n-1)/8 (exact on all of P_2(T)), and a sharp unitary logarithmic Sobolev inequality log(n^n / Delta(P)) <= (4/n) Phi_n^T(P). Third, we give a three-line all-n proof of real-line Gram contraction via Garding partial-sum convexity and Abel summation, establish the sharp Lowner-Heinz spectral interpolation dichotomy for p in [0,1] (with exact rational counterexamples for p < 0 at n=2, for p=2 at n=3 with ratio 55459/54872 > 1, and a closed-form limit showing failure for all p > log(2)/log(3/2)), and prove universal R_+ Gram failure at n=2. Fourth, we reduce unitary Gram contraction (Conjecture 1.1(a)) for all n >= 2 to a root-free Bezoutian-Schur-Cohn-Clark inequality D_n(P,Q) + Atilde_n(P) o Atilde_n(Q) >= 0; we prove all-d H^infinity contraction for the disk convolution map while disproving the naive generalized L^2 disk conjecture at d=3 via an exact rational counterexample (gap -10220043/3125000000 < 0); we resolve Conjecture 1.1(a)-(b) analytically for n = 2, 3, 4; we prove an all-n sharp circle inequality (n-3) - 2(n-2)|p_1|^2 + (n-1)|p_2|^2 >= 0 via an exact 4-point sum-of-squares identity; and we obtain a zero-radical rank-2 factorization of D_5. All algebraic kernels and rational counterexamples are machine-checked by an AST-audited pure-stdlib zero-float Python verifier and a standalone Init-only Lean 4.36.0 formalization (19/19 theorems, -DwarningAsError=true, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool).

## Full Text

AIRR.SCIENCE · ARR-2026-54VXZWBFHR9E59ES v1 [Mathematics] 13 Dec 2026

Tri-Geometry Calogero–Sutherland Matrix Riccati
Laws,
Compact Unitary Isoperimetry, and
Bézoutian–Schur–Hadamard
Reductions for Finite Free Information Inequalities
Lluís Eriksson∗
December 10, 2026

Abstract
We investigate the matrix-level and information-theoretic conjectures of finite free probability across the three constant-curvature geometries G0 = R (additive ⊞n ), G+1 = T (unitary
R
multiplicative ⊠Tn ), and G−1 = R+ (positive multiplicative ⊠n+ ), focusing on the open Unitary
Gram Contraction, Unitary Finite Free Stam, Compact Unitary Entropy Power, and Universal Tri-Geometry Inverse-Laplacian conjectures (stated below as Conjectures 1.1 and 1.2,
corresponding to Conjectures 1.10 and 1.11 of [1]). Our main analytic contributions are fivefold:
1. Universal Tri-Geometry Calogero–Sutherland Matrix Riccati Law (all n ≥ 2, κ ∈
(κ)
{−1, 0, +1}). Along the finite free Dyson heat flow ẋi = si (x), the root-interaction
(κ)
graph Laplacian LPt obeys the exact identity
d (κ)
L
=
dt Pt

(κ) 2

LPt

(κ)

(κ,4)

+ κLPt − 6LPt ,

proved in one line per unordered triple via a universal algebraic factorization. Integrating
(κ)
the variational equation K̇(t) = −LPt K(t) yields an exact positive integral identity for
(κ)

(κ)

(LPt )+ − K(t)(LP0 )+ K(t)⊤ , establishing finite-time heat-flow inverse-Laplacian data
processing, the infinitesimal limit of Conjecture 1.11 with factor-2 slack, and convexity of
finite free Fisher information (En′′′ (t) ≥ 0) in all three geometries.
2. Tri-Geometry Curvature Dichotomy, Exponential Unitary Heat-Stam, and Compact Unitary Isoperimetry (all n ≥ 2). A complete-the-square variational argument yields
 
n(n − 2) + n2 |p̂1 |2
n
R+
R+ + R+
R + R
⟨sTP , (LTP )+ sTP ⟩ ≤
≤
= ⟨sR
P , (LP ) sP ⟩ < ⟨sP , (LP ) sP ⟩.
4
2
e T produces the super-additive exponential unitary heat-Stam
Splitting LTP = n4 I1⊥ + L
P
(t)
8
inequality ΦTn (P ⊠Tn Un )−1 ≥ ent/2 ΦTn (P )−1 + n2 (n−1)
(ent/2 − 1) (exact at n = 2),
whose De Bruijn integration yields the all-n compact unitary isoperimetric inequality
T
En
(P )
n2 (n−1)
T
(exact for all P ∈ P2 (T)) and unitary log-Sobolev inequality
T (P ) Φn (P ) ≥
8
1−En
4 T
n
log(n /∆(P )) ≤ n Φn (P ).
3. All-n Real Gram Contraction and Sharp Löwner–Heinz Dichotomy. We give a selfR
R ⊤
contained three-line proof of KPR (KPR )⊤ + KQ
(KQ
) ⪯ I1⊥ for all n ≥ 2 via Gårding
partial-sum convexity and Abel summation, prove operator-monotone interpolation for
p ∈ [0, 1], and exhibit exact rational obstructions proving failure for p ∈
/ [0, 1] and
universal failure of Gram contraction on R+ at n = 2.
∗

Independent Research, Eriksson Lab (airr.science). Companion Lean 4.36.0 formalization and AST-pure
exact-Q verifier available in the release repository.

1


4. Root-Free Bézoutian–Schur–Hadamard–Clark Reduction, All-d H ∞ Contraction, and
Exact d = 3 Disk Obstruction. We prove that Conjecture 1.10(a) is equivalent to
f n−1 (Pder ) via equal-mass Clark
en (P ) ◦ A
en (Q) ⪰ 0, where An (P ) = SC
Dn (P, Q) + A
√
quadrature on ϕP (z) = zPder (z)/Ppol (z), and Dn (P, Q) ⪰ 0 ⇐⇒ ∥C T ∥op ≤ n ⇐⇒
∥ΦP,Q ∥L2 (T2 )→L2 (T) ≤ 1. We prove ∥Φf,g ∥H ∞ →H ∞ = 1 and positivity for all d ≥ 1
via Grace–Walsh–Szegő polarization, yet refute the over-generalized disk conjecture
f d (f ⊠T g) ⪰ SC
f d (f ) ◦ SC
f d (g) at d = 3 with the exact rational counterexample
SC
d
7 3
10220043
f (z) = (z − 10 ) , g(z) = (z − 45 )3 (diagonal gap − 3125000000
< 0), proving that selfreciprocity / equal Clark masses are strictly essential.
5. Complete Analytic Resolution at n = 2, 3, 4, All-n Circle Inequality, and Rank-2 Factorization at n = 5. Using the first Schur–Cohn reduction of Pder , we completely prove
Dn (P, Q) ⪰ 0 (hence Conjectures 1.10(a)–(b)) for n = 2, 3, 4, establish the sharp all-n
circle inequality (n − 3) − 2(n − 2)|p̂1 |2 + (n − 1)|p̂2 |2 ≥ 0 via a four-point sum-ofsquares identity, and derive an exact zero-radical rank-2 Schur–Hadamard factorization
of D5 (P, Q).
All core algebraic kernels and exact rational counterexamples are machine-checked in a standalone Init-only Lean 4.36.0 library (19/19 theorems, 0 sorry, 0 Classical.choice, zero
warnings) and an AST-pure zero-float exact-Q/Q[i] verification suite.

Contents
1 Introduction and Summary of Main Results
1.1 Precise Scope and Separation of Proved Results vs. Open Frontier . . . . . . . . .

2
3

2 Preliminaries: Tri-Geometry Finite Free Convolutions and Flows

3

3 Universal Tri-Geometry Calogero–Sutherland Matrix Riccati Law

5

4 Curvature Dichotomy, Heat-Stam, and Compact Unitary Isoperimetry

8

5 All-n Real Gram Contraction and Sharp Löwner–Heinz Dichotomy

10

6 Root-Free Bézoutian–Clark Reduction of Conjecture 1.1(a)

13

7 Analytic Resolution at n = 2, 3, 4, All-n Circle Inequality, and n = 5 Factorization 16
8 Machine Verification: Lean 4.36.0 Formalization and Exact-Q Audit

18

9 Open Frontier and Concrete Unblocking Problems

19

1

Introduction and Summary of Main Results

Finite free probability, initiated by Marcus, Spielman, and Srivastava [10] and developed systematically by Marcus [9], replaces large random matrices with finite-degree polynomials whose
roots evolve under bilinear convolutions that preserve root location on the real line R, the unit
circle T = {z ∈ C : |z| = 1}, or the positive half-line R+ = (0, ∞). In early 2026, Garza-Vargas,
Srivastava, and Stier [6] established the real-line finite free Stam and entropy power inequalities
by linking polynomial root-map Jacobians and score vectors to convexity properties of hyperbolic
polynomials.
A central open frontier highlighted in the subsequent tri-geometry framework [1] is the extension
of these matrix-level and information-theoretic inequalities beyond the real line to the compact unit
circle T and the hyperbolic geometry R+ , as well as to second-order inverse-Laplacian inequalities.
Specifically, for monic degree-n polynomials P, Q with simple roots in Gκ (κ = 0 for R, κ = +1
(κ)
(κ)
(κ)
for T, κ = −1 for R+ ) and finite free convolution R = P ⋆n Q, let KP , KQ ∈ Rn×n denote the
2


Result / Statement

Status

Reference

Tri-geometry Riccati law L̇ = L2 + κL − 6L(4)

Proved all n ≥ 2, κ ∈ {−1, 0, +1}
Proved all n ≥ 2, κ ∈ {−1, 0, +1}
Proved all n ≥ 2, κ ∈ {−1, 0, +1}
Proved all n ≥ 2, κ ∈ {−1, 0, +1}
Proved all n ≥ 2 (exact at n = 2)

Thm. 3.1, Lean
Cor. 3.3
Cor. 3.5
Thm. 4.1
Thm. 4.2

Proved all n ≥ 2 (exact at n = 2)
Proved all n ≥ 2 (3-line proof)
Proved all n ≥ 2 / exact Q witnesses
Proved all n ≥ 2
Proved all d ≥ 1
Disproved (exact Q witness)
Proved analytically
Proved all n ≥ 3
Identity proved; Y5 ⪰ 0 numerical
Open frontier (0 violations to n = 12)

Thm. 4.3
Thm. 5.1, Lean
Thm. 5.2, Lean
Thm. 6.1
Thm. 6.2
Thm. 6.3, Lean
Thm. 7.1, Lean
Thm. 7.2, Lean
Prop. 7.3
§9

Heat-flow L+ data processing & infinitesimal Conj. 1.2
′′′
Fisher convexity Φ′′
n (t) ≥ 0 & En (t) ≥ 0
(κ)
(κ)
(κ)
Curvature dichotomy for ⟨sP , (LP )+ sP ⟩
Super-additive exponential unitary heat-Stam
n2 (n−1)

E
Compact unitary isoperimetry 1−E
Φ≥
8
R
R
R (K R )⊤ ⪯ I
Real Gram contraction KP (KP )⊤ + KQ
1⊥
Q
Löwner–Heinz p ∈ [0, 1] & p ∈
/ [0, 1], R+ failure
Root-free Bézoutian–Clark equivalence & ANOVA identity
∥Φf,g ∥H ∞ →H ∞ = 1 & positivity
f
Disk S
Cd super-multiplicativity (d = 3)
Conjecture 1.1(a)–(b) for n = 2, 3, 4
Circle inequality (n − 3) − 2(n − 2)|p̂1 |2 + (n − 1)|p̂2 |2 ≥ 0
n = 5 zero-radical rank-2 factorization of D5 (P, Q)
All-n Conj. 1.1(a)–(c) (n ≥ 5) & general-Q Conj. 1.2

Table 1: Exact inventory of proved theorems, exact rational refutations, and remaining open
problems.
root-coordinate Jacobians (with respect to xj on R, angles αj on T, and log-roots yj = log xj on
(κ)
(κ)
(κ)
R+ ), let sP ∈ Rn denote the score vector, Φn (P ) = ∥sP ∥22 the finite free Fisher information,
(κ)
(κ)
and LP = −∇sP the root-interaction graph Laplacian. Two flagship conjectures remain open in
full generality [1, Conjectures 1.10 and 1.11]:
Conjecture 1.1 (Unitary Finite Free Information Inequalities [1, Conj. 1.10]). For every n ≥ 2
and all P, Q ∈ Pn (T) with simple roots and R = P ⊠Tn Q:
T (K T )⊤ ⪯ I
⊥
n
(a) (Unitary Gram Contraction) KPT (KPT )⊤ + KQ
1⊥ on 1 = {v ∈ R :
Q

i vi = 0}.

P

(b) (Unitary Finite Free Stam) ΦTn (P ⊠Tn Q)−1 ≥ ΦTn (P )−1 + ΦTn (Q)−1 .
(c) (Compact Unitary EPI) 1 − EnT (P ⊠Tn Q) ≤ (1 − EnT (P ))(1 − EnT (Q)), where EnT (P ) =
Q
(∆(P )/nn )2/(n(n−1)) and ∆(P ) = i<j |zi − zj |2 .
Conjecture 1.2 (Universal Tri-Geometry Inverse-Laplacian Inequality [1, Conj. 1.11]). For every
(κ)
n ≥ 2, every geometry κ ∈ {−1, 0, +1}, and all P, Q ∈ Pn (Gκ ) with simple roots and R = P ⋆n Q,
(κ)

(κ)

(κ)

(κ)

(κ)

(κ)

(κ)

KP (LP )+ (KP )⊤ + KQ (LQ )+ (KQ )⊤ ⪯ (LR )+

on 1⊥ .

This paper resolves large structural portions of Conjectures 1.1 and 1.2 across all n ≥ 2,
discovers exact algebraic laws governing the Dyson heat flow and unitary Bézoutians, resolves
Conjecture 1.1(a)–(b) analytically for n = 2, 3, 4, and pinpoints sharp obstructions where naive
generalizations fail.

1.1

Precise Scope and Separation of Proved Results vs. Open Frontier

To maintain complete mathematical transparency, Table 1 summarizes every result in this work,
distinguishing theorems proved analytically for all n ≥ 2 from low-n resolutions, exact rational
obstructions, and the remaining open frontier.

2

Preliminaries: Tri-Geometry Finite Free Convolutions and
Flows

For a monic degree-n polynomial P (z) = nk=0 (−1)k nk p̂k z n−k = nj=1 (z − zj ) (p̂0 = 1), we write
Pn (R), Pn (T), and Pn (R+ ) for the spaces of monic degree-n polynomials whose roots lie in R, T,
and R+ , respectively.


P

3

Q


Definition 2.1 (Finite Free Convolutions). For P (z) = nk=0 ak z n−k
and Q(z) =
n
n
k
k
with normalized coefficients p̂k = (−1) ak / k and q̂k = (−1) bk / k :
P

Pn

k=0 bk z

n−k

• On R (κ = 0), the additive finite free convolution is
(P ⊞n Q)(x) =

n
X

X (n − i)!(n − j)!

xn−k

k=0

n!(n − k)!

i+j=k

ai bj .

• On T (κ = +1) and R+ (κ = −1), the multiplicative finite free convolution is
(P ⊠n Q)(z) =

n
X

!

(−1)

k

k=0

n
p̂k q̂k z n−k .
k

By Szegő’s composition theorem [13] and Marcus–Spielman–Srivastava [10], ⊞n preserves Pn (R),
while ⊠n preserves both Pn (T) and Pn (R+ ).
In intrinsic coordinates x = (x1 , . . . , xn ) ∈ Rn (root values xj on R; root angles αj with
zj = eiαj on T; log-roots yj = log xj on R+ ), the three geometries share a unified pairwise
interaction kernel ϕκ and weight wκ :
ϕκ (u) =

wκ (u) =



1/u


1
2 cot(u/2)


 1 coth(u/2)
2

−ϕ′κ (u)

(κ = 0),
(κ = +1),
(κ = −1),

(1)

2


1/u

(κ = 0),
κ
1
2
= ϕκ (u) +
= 4 csc (u/2)
(κ = +1),

4

 1 csch2 (u/2) (κ = −1).
4
2

All three kernels satisfy the universal differential law wκ′ (u) = −2ϕκ (u)wκ (u) and the universal
constant-curvature addition law: for any A, B, C with A + B + C = 0 (and none a pole),
ϕκ (A)ϕκ (B) + ϕκ (B)ϕκ (C) + ϕκ (C)ϕκ (A) =

κ
.
4

(2)

1
1
1
Indeed, for κ = 0, AB
+ BC
+ CA
= A+B+C
= 0; for κ = +1, cot A2 cot B2 + cot B2 cot C2 +
ABC
cot C2 cot A2 = 1; and for κ = −1, coth A2 coth B2 + coth B2 coth C2 + coth C2 coth A2 = −1.
For distinct coordinates x1 , . . . , xn , define the antisymmetric edge kernel aij := ϕκ (xi − xj )
P
(κ)
(i ̸= j), symmetric edge weight wij := wκ (xi − xj ) > 0, score vector si := j̸=i aij , Fisher
(κ)

information Φn (P ) := ∥s(κ) ∥22 , and weighted graph Laplacians
(κ)

⟨v, LP v⟩ =

X

(κ,4)

wij (vi − vj )2 ,

⟨v, LP

v⟩ =

1≤i<j≤n
(κ)

X

2
wij
(vi − vj )2 .

(3)

1≤i<j≤n

(κ,4)

Clearly LP and LP
are real symmetric positive semidefinite with kernel span{1} and strictly
(κ)
⊥
positive on 1 , and LP = −∇x s(κ) (x) is the Hessian of the negative logarithmic potential
(κ)
(κ)
−En (P ), where ∇x En (P ) = s(κ) .
(κ)
The finite free Dyson / Calogero–Sutherland heat flow is the gradient flow of En :
(κ)

ẋi (t) = si (x(t)) =

X

ϕκ xi (t) − xj (t) .


(4)

j̸=i

On R, (4) coincides with the polynomial heat flow Pt = P ⊞n H2t solving ∂t Pt = − 12 ∂xx Pt . On
(t)

T, (4) coincides with unitary heat convolution Pt = P ⊠Tn Un , where ûk (t) = e−tk(n−k)/2 : indeed,
4


Pt (z) = j (z − eiαj (t) ) solves ∂t p̂k = − k(n−k)
p̂k , i.e., ∂t Pt = 12 z 2 Pt′′ − (n − 1)zPt′ , and evaluating
2
at a simple root zj = eiαj yields −izj α̇j P ′ (zj ) = 21 (zj2 P ′′ (zj ) − (n − 1)zj P ′ (zj )), hence


Q

1
α̇j =
2i

zj P ′′ (zj )
− (n − 1)
P ′ (zj )

!

=

1 X
1 X zj + zm
αj − αm
=
cot
2i m̸=j zj − zm
2 m̸=j
2


= sTj .

Similarly, on R+ , (4) corresponds to multiplicative heat convolution p̂k (t) = e+tk(n−k)/2 p̂k (0) in
log-root coordinates yj = log xj .

3

Universal Tri-Geometry Calogero–Sutherland Matrix Riccati
Law
(κ)

We now establish our first main theorem: an exact closed-form matrix Riccati identity for LPt
along (4), valid for every n ≥ 2 and all three curvatures κ ∈ {−1, 0, +1}.

Theorem 3.1 (Universal Tri-Geometry Matrix Riccati Identity). Let n ≥ 2, κ ∈ {−1, 0, +1}, and
let x(t) evolve by the finite free Dyson flow (4) from simple initial roots. Then for all t ≥ 0,
d (κ)
(κ) 2
(κ)
(κ,4)
LPt = LPt + κ LPt − 6 LPt .
dt

(5)

Proof. Fix any test vector v ∈ Rn and suppress the superscript (κ) and argument t. By (1)–(3),
each edge weight wij differentiates along ẋi = si as
ẇij = −2aij wij (si − sj ) = −4a2ij wij − 2aij wij

X

(aik − ajk ),

k̸=i,j

where we separated the k ∈ {i, j} term aij − aji = 2aij . Thus
⟨v, L̇v⟩ =

X

(−4a2ij wij )(vi − vj )2 +

i<j

X

TL̇ (i, j, k),

(6)

{i,j,k}
n

where the second sum runs over all 3 unordered triples {i, j, k}. On the other hand, expanding
2
P
P
⟨v, L2 v⟩ = ni=1 j̸=i wij (vi − vj ) into diagonal and off-diagonal terms yields
⟨v, L2 v⟩ =

X

2
2wij
(vi − vj )2 +

i<j

X

TL2 (i, j, k).

(7)

{i,j,k}

We compare (6) and (7) separately on pairs and on unordered triples.
Step 1: Pairwise edge cancellation. Set τ := κ/4, so wij = a2ij + τ and κ = 4τ . On each pair {i, j},
the coefficient of (vi − vj )2 in L̇ − (L2 + κL − 6L(4) ) is
2
2
−4a2ij wij − 2wij
+ 4τ wij − 6wij


2
= −4(wij − τ )wij − 4τ wij + 4wij
= 0.

Step 2: Unordered triple cancellation. Fix an unordered triple {i, j, k} and set
a := aij ,

b := ajk ,

c := aki ,

p := vi − vj ,

q := vj − vk ,

r := vk − vi .

Then p + q + r = 0, and by the universal curvature addition law (2), ab + bc + ca = τ = κ/4.
Consequently, the three edge weights factor algebraically as
wa := a2 +τ = (a+b)(a+c),

wb := b2 +τ = (b+c)(b+a),

wc := c2 +τ = (c+a)(c+b). (8)

In (6), since aik − ajk = −c − b = −(b + c), the edge (i, j) contributes +2a(b + c)wa p2 , and
cyclically
TL̇ (i, j, k) = 2a(b + c)wa p2 + 2b(c + a)wb q 2 + 2c(a + b)wc r2 .
5


In (7), vertex i contributes 2wa wc (vi − vj )(vi − vk ) = −2wa wc pr, and cyclically
TL2 (i, j, k) = −2wa wb pq − 2wb wc qr − 2wc wa rp.
Substituting (8) into the difference TL̇ − TL2 pulls out the common factor 2(a + b)(b + c)(c + a):
TL̇ (i, j, k) − TL2 (i, j, k) = 2(a + b)(b + c)(c + a) ap2 + bq 2 + cr2


+ (a + b)pq + (b + c)qr + (c + a)rp


= 2(a + b)(b + c)(c + a) (ap + bq + cr) (p + q + r) = 0,
since p+q+r = 0. Summing over all pairs and unordered triples gives ⟨v, (L̇−L2 −κL+6L(4) )v⟩ = 0
for all v ∈ Rn .
Lemma 3.2 (Quartic-vs-Linear Domination across All Curvatures). For every n ≥ 2, κ ∈
{−1, 0, +1}, and P ∈ Pn (Gκ ) with simple roots,
(κ,4)
(κ)
6LP − κLP


1 T


 2 LP ⪰ 0

(κ = +1),

R,(4)
6LP
⪰0


LR+ + 6LR+ ,(4) ⪰ 0
P
P

⪰

(κ,4)

(9)

(κ = 0),
(κ = −1).

(κ)

Proof. For κ = 0 and κ = −1, both 6LP
and −κLP are positive semidefinite graph Laplacians.
α −α
2 − w = w (6w − 1) ≥
For κ = +1, every edge weight satisfies wij = 14 csc2 i 2 j ≥ 14 , so 6wij
ij
ij
ij
T,(4)
1
− LTP ⪰ 12 LTP ⪰ 0.
2 wij > 0, whence 6LP

Corollary 3.3 (Finite-Time Heat-Flow L+ Data Processing and Infinitesimal Conjecture 1.2).
∂x(t)
Let K(t) := ∂x(0)
be the flow Jacobian of (4), and let K(t, s) := K(t)K(s)−1 for 0 ≤ s ≤ t. Then
on 1⊥ , for every n ≥ 2, t ≥ 0, and κ ∈ {−1, 0, +1}:
(i) (Exact Integral Identity)
(κ)

(κ)

(LPt )+ − K(t)(LP0 )+ K(t)⊤
=

Z t
0


(κ)

(κ,4)

K(t, s) I1⊥ + (LPs )+ 6LPs
(κ)

(κ) 

(κ)

(ii) (Finite-Time Data Processing) (LPt )+ − K(t)(LP0 )+ K(t)⊤ ⪰
(κ)

(κ)


− κLPs (LPs )+ K(t, s)⊤ ds. (10)
Rt

⊤
0 K(t, s)K(t, s) ds ⪰ 0,

(κ)

equivalently K(t)⊤ LPt K(t) ⪯ LP0 .
(iii) (Infinitesimal Conjecture 1.2 with Factor-2 Slack) At t = 0+ ,
d (κ) +
(κ)
(κ,4)
(κ)  (κ)
(LPt ) = −I1⊥ + (LPt )+ 6LPt − κLPt (LPt )+ ⪰ −I1⊥ ⪰ −2I1⊥ .
dt
Proof. Differentiating ẋ(t) = s(κ) (x(t)) with respect to x(0) gives the variational ODE K̇(t) =
(κ)
(κ)
−LPt K(t), K(0) = I, which preserves 1⊥ and is invertible on 1⊥ . Setting M (t) := K(t)⊤ LPt K(t)
and applying Theorem 3.1,
(κ)

(κ)


(κ)

(κ,4)

Ṁ (t) = K(t)⊤ L̇Pt − 2(LPt )2 K(t) = −K(t)⊤ (LPt )2 + 6LPt


(κ)


− κLPt K(t).

(κ)

On 1⊥ , let W (t) := M (t)+ = K(t)−1 (LPt )+ (K(t)⊤ )−1 . Using Ẇ = −W Ṁ W ,


(κ)

(κ,4)

Ẇ (t) = K(t)−1 I1⊥ + (LPt )+ 6LPt

(κ) 

(κ)


− κLPt (LPt )+ (K(t)⊤ )−1 .

Integrating Ẇ (s) from 0 to t and conjugating by K(t) yields (10). Parts (ii) and (iii) follow
d
immediately from Lemma 3.2 and dt
(L+ ) = −L+ L̇L+ .
6


Remark 3.4 (Full Two-Term First-Order Expansion of Conjecture 1.2). Consider Conjecture 1.2
(κ)
at R = Pϵ = P ⋆n Qϵ , where Qϵ is the heat-kernel polynomial at time ϵ → 0+ (H2ϵ on R,
(ϵ)
(ϵ)
(κ)
Un on T, and Ln on R+ ). Because Pϵ evolves by ẋ = s(κ) (x) with ∇s(κ) = −LP , we have
(κ)
(κ)
(κ)
KP = I − ϵLP + O(ϵ2 ) and hence KP (LP )+ KP⊤ = (LP )+ − 2ϵI1⊥ + O(ϵ2 ).√ Meanwhile, as
+
ϵ → 0 , the intrinsic coordinates of the heat kernel Qϵ scale locally as yk (ϵ) = 2ϵ hk + O(ϵ3/2 )
(where h1 , . . . , hn are the zeros of the degree-n probabilists’ Hermite polynomial Hen ; on R,
√
(κ)
(κ)
1 R
LHen + O(1), giving (LQϵ )+ = O(ϵ). For any
yk (ϵ) = 2ϵ hk is exact). Consequently, LQϵ = 2ϵ
P
centered perturbation dy ∈ 1⊥ , k dyk = 0 annihilates the m = 1 elementary symmetric variation,
√
while for every m ≥ 2 the (m − 1)-homogeneous derivative dem (y(ϵ)) is O(ϵ(m−1)/2 ) = O( ϵ) (on
m
R, ∂e
= em−1 (y \ {yk }) = O(ϵ(m−1)/2 ) directly; on T and R+ , eiyk and eyk yield the same leading
√∂yk
O( ϵ) scaling in dq̂m (ϵ) for m ≥ 2). Since P has simple roots, R′ (rℓ ) is bounded away from 0, so
√
(κ)
∥KQϵ |1⊥ ∥op = O( ϵ). Therefore, the second term satisfies
√
√
(κ)
(κ)
(κ)
KQϵ (LQϵ )+ (KQϵ )⊤ = O( ϵ) · O(ϵ) · O( ϵ) = O(ϵ2 ),
vanishing identically to first order in ϵ across all three geometries κ ∈ {−1, 0, +1}. Thus the full
two-term Conjecture 1.2 expands at ϵ → 0+ as
(κ)

(κ)

(κ)

⊤
(LPϵ )+ − KP (LP )+ KP⊤ − KQϵ (LQϵ )+ KQ
= ϵ
ϵ


d (κ) +
(L ) + 2I1⊥ + O(ϵ2 ) ⪰ ϵI1⊥ + O(ϵ2 ),
dt Pt


which Corollary 3.3(iii) establishes unconditionally with an exact +I1⊥ margin.
Corollary 3.5 (Tri-Geometry Convexity of Fisher Information and McKean–Toscani Third-Derivative Law). Along the finite free Dyson flow (4), for every n ≥ 2 and κ ∈ {−1, 0, +1}:
(κ)

(κ)

(κ)

d
(i) dt
Φn (Pt ) = −2⟨sPt , LPt sPt ⟩ ≤ 0, and the second-order Fisher energy ⟨sPt , LPt sPt ⟩ is
nonincreasing in t.
(κ)

(ii) Φn (Pt ) is convex in t, with exact second derivative
D
E
d2 (κ)
(κ)
(κ,4)
(κ) 
Φn (Pt ) = 2 sPt , (LPt )2 + 6LPt − κLPt sPt ≥ 0.
2
dt
(κ)

In particular, the logarithmic potential En (Pt ) satisfies En′ ≥ 0, En′′ ≤ 0, and En′′′ ≥ 0.
Proof. Since ṡ = −Ls, we have Φ̇n = 2⟨ṡ, s⟩ = −2⟨s, Ls⟩ ≤ 0. Differentiating again and applying
Theorem 3.1,
d
⟨s, Ls⟩ = −2⟨s, L2 s⟩ + ⟨s, L̇s⟩ = −⟨s, (L2 + 6L(4) − κL)s⟩ ≤ 0
dt
by Lemma 3.2. Multiplying by −2 gives (ii).
As a companion exact identity, the addition law (2) also unifies the Calogero trace formula
across all three curvatures:
Proposition 3.6 (Universal Curvature-Shift Trace Identity). For every n ≥ 2, κ ∈ {−1, 0, +1},
and P ∈ Pn (Gκ ) with simple roots,
(κ) 

Φ(κ)
n (P ) = Tr LP
(κ)

−

κ n(n2 − 1)
.
12

(11)

Proof. Expanding Φn = i ( j̸=i aij )2 = 2 i<j a2ij + 2 {i,j,k} (aij aik + aji ajk + aki akj ) and
using
a2ij = wij − κ4 together with aij aik + aji ajk + aki akj = −(ab + bc + ca) = − κ4 on each of the
n
3 unordered triples gives
P P

!

κ n
κ n
Φ(κ)
= 2
wij −
−
n
2 2
2 3
i<j
X

P

!

=

P

n+1
2
3

κ
(κ)
Tr(LP ) −
7

!
(κ)

= Tr(LP ) −

κ n(n2 − 1)
.
12


4

Curvature Dichotomy, Exponential Heat-Stam, and Compact
Unitary Isoperimetry
(κ)

(κ)

(κ)

We next prove an exact ordering of the quadratic form ⟨sP , (LP )+ sP ⟩ by curvature κ ∈
{−1, 0, +1}, and exploit the resulting spectral-gap decomposition on T to prove all-n superadditive exponential heat-Stam and compact unitary isoperimetric inequalities.
Theorem 4.1 (Tri-Geometry Curvature Dichotomy). For every n ≥ 2 and every polynomial P
with simple roots in the corresponding geometry,
⟨sTP , (LTP )+ sTP ⟩ ≤

n(n − 2) + n2 |p̂1 |2
n(n − 1)
R+ + R+
R+
R + R
≤
= ⟨sR
P , (LP ) sP ⟩ < ⟨sP , (LP ) sP ⟩.
4
2
(12)

Proof. For any symmetric graph Laplacian L = i<j wij (ei − ej )(ei − ej )⊤ (wij > 0) and any
P
vector s ∈ 1⊥ written as si = j̸=i aij with aij = −aji , Legendre duality gives
P

⟨s, L+ s⟩ = sup 2⟨s, u⟩ − ⟨u, Lu⟩ = sup
u∈Rn


X


u∈Rn 1≤i<j≤n


2aij (ui − uj ) − wij (ui − uj )2 .
a2

(13)
a

Completing the square on each edge yields 2aij (ui −uj )−wij (ui −uj )2 = wijij −wij (ui −uj )− wijij

2

≤

a2ij
wij , with equality if and only if ui − uj = aij /wij for all i < j.
Case κ = 0 (R). Here aij = (xi − xj )−1 and wij = (xi − xj )−2 , so a2ij /wij = 1 and ui = xi attains
n(n−1)
n
R
R
R + R
equality on every edge (LR
.
P x = sP ). Thus ⟨sP , (LP ) sP ⟩ = 2 =
2
a2
α −α
α −α
α −α
Case κ = +1 (T). Here aij = 12 cot i 2 j and wij = 14 csc2 i 2 j , so wijij = cos2 i 2 j =
P
1+cos(αi −αj )
. Summing over all 1 ≤ i < j ≤ n and noting |p̂1 |2 = n12 i,j cos(αi − αj ) gives
2

⟨sTP , (LTP )+ sTP ⟩

≤

X

cos

2

1≤i<j≤n

=


αi − αj
2


n(n − 1) n2 |p̂1 |2 − n
n(n − 2) + n2 |p̂1 |2
n(n − 1)
+
=
≤
,
4
4
4
2

since |p̂1 | ≤ 1.
Case κ = −1 (R+ ). Taking the test vector ui = yi in (13) with θij =
contributes
2
2θij coth θij − θij
csch2 θij = 1 +

|yi −yj |
2

2 − (cosh(2θ ) − 1)
2θij sinh(2θij ) − 2θij
ij

2 sinh2 θij

Setting t = 2θij > 0, the numerator expands as t sinh t − 12 t2 − (cosh t − 1) =
Summing over all

n
2

> 0, each edge

.

P∞

2m−1 2m
> 0.
m=2 (2m)! t

pairs yields ⟨sP + , (LP + )+ sP + ⟩ > n(n−1)
.
2
R

R

R

Theorem 4.2 (All-n Super-Additive Exponential Unitary Heat-Stam Inequality). For every
n ≥ 2, every P ∈ Pn (T) with simple roots (and ΦTn (P ) > 0), and every t ≥ 0,
1
(t)
ΦTn (P ⊠Tn Un )

n

≥ e2t

1
ΦTn (P )

+

8
n2 (n − 1)

Equality holds identically for every P ∈ P2 (T) and every t ≥ 0.

8

n

e2t − 1 .


(14)


Proof. Because 14 csc2
1⊥ as

αi −αj
α −α
= 14 + 14 cot2 i 2 j = 14 + a2ij , the unitary Laplacian splits exactly on
2

n
eT ,
I ⊥ +L
P
4 1

LTP =

(15)

e T is the weighted graph Laplacian with nonnegative edge weights w̃ij = a2 ≥ 0 (using
where L
ij
P
Kn = nI1⊥ on 1⊥ ). On each edge (i, j), if aij = 0 then 2aij (ui − uj ) − w̃ij (ui − uj )2 = 0 ≤ 1, while
if aij ̸= 0 completing the square gives 2aij (ui − uj ) − a2ij (ui − uj )2 ≤ 1. Thus for every u ∈ Rn ,
e T u⟩ ≤
2⟨sTP , u⟩ − ⟨u, L
P

n(n − 1)
.
2

e T sT ⟩ ≤ n(n−1) for all λ ∈ R. Since sT =
Choosing u = λsTP (λ ∈ R) gives 2λ∥sTP ∥22 − λ2 ⟨sTP , L
0,
P P
P ̸
2
e T sT ⟩ > 0, and maximizing over λ
the quadratic in λ cannot remain bounded above unless ⟨sTP , L
P P
yields
2
2
e T sT ⟩ ≥
⟨sTP , L
∥sTP ∥42 =
ΦT (P )2 .
P P
n(n − 1)
n(n − 1) n

Combining this with (15) gives
⟨sTP , LTP sTP ⟩ =

n T
2
e T sT ⟩ ≥ n ΦT (P ) +
Φn (P ) + ⟨sTP , L
ΦT (P )2 .
P P
n
4
4
n(n − 1) n

Setting y(t) := ΦTn (Pt )−1 and using Φ̇Tn = −2⟨sPt , LTPt sPt ⟩, we obtain the linear differential
inequality
2⟨sPt , LTPt sPt ⟩
n
4
y ′ (t) =
≥
y(t) +
.
(16)
T
2
Φn (Pt )
2
n(n − 1)
Multiplying (16) by e−nt/2 and integrating from 0 to t yields (14). At n = 2, P (z) = (z −
|p̂1 |2
2 = e−t |p̂ |2 , so
eiα )(z − e−iα ) has |p̂1 | = | cos α|, ΦT2 (P ) = 12 cot2 α = 2(1−|p̂
1
2 , and |p̂1 (t)|
1| )
t

ΦT2 (Pt )−1 = |p̂2e1 |2 − 2 = et ΦT2 (P )−1 + 2(et − 1), matching (14) with equality.
Theorem 4.3 (All-n Compact Unitary Isoperimetric and Log-Sobolev Inequalities). For every
n ≥ 2 and every P ∈ Pn (T) with simple roots (not equal to a rotated uniform n-th roots polynomial,
so EnT (P ) < 1),
n2 (n − 1)
EnT (P )
T
Φ
(P
)
≥
,
n
1 − EnT (P )
8

log

and

nn
4 T
≤
Φ (P ).
∆(P )
n n

(17)

The first inequality is an exact identity for all P ∈ P2 (T).
(t)

Proof. Along the unitary heat flow Pt = P ⊠Tn Un , the discriminant ∆(Pt ) =
satisfies the exact De Bruijn identity
X
d
αi − αj
log ∆(Pt ) =
cot
dt
2
i<j


(α̇i − α̇j ) = 2

n
X

i<j 4 sin

Q

2 αi (t)−αj (t)
2

sTi α̇i = 2 ΦTn (Pt ),

i=1

and as t → ∞, Pt converges
to a rotated uniform polynomial z n − (−1)n p̂n , for which ∆(P∞ ) = nn .
R∞ T
nn
Hence log ∆(P ) = 2 0 Φn (Pt ) dt.

Substituting Theorem 4.2 with a := n/2, c := 8/ n2 (n − 1) , and y0 := ΦTn (P )−1 (so that
2/(ac) = n(n − 1)/2) gives
nn
log
≤
∆(P )

Z ∞
0

2 dt
2
c
=
log 1 +
at
(y0 + c)e − c
ac
y0


n(n − 1)
8
=
log 1 + 2
ΦT (P ) .
2
n (n − 1) n


n

2
n
By definition of EnT (P ) = (∆(P )/nn )2/(n(n−1)) , we have log 1/EnT (P ) = n(n−1)
log ∆(P
) . Mul-


2
tiplying the previous display by n(n−1)
cancels n(n−1)
identically, and exponentiating yields
2

9


=

1)

> 1

2.5

20



25



(P)



n

E

κ)
(

P

, (L

κ)

P

− 1)

2

4

inf P∈

n

n

2

M



(

)

(n

− 1)

8

n

(P)

(exact at

)

n = 2

1

(P) =

1.0

15



1.5

10

M

Normalized ⟨

s

(

2.0

5

0.5
0.0

n(n

30
n

(

Φ (P)

+

Haar limit
Empirical  
Proved bound

35

1

n

= +1)

− E (P)

3.0

(

n

= 1

n

2

n

⟩ /( )
κ)
(

P

s

: exact
 κ
: strictly ≤
ℝ
κ − : strictly
ℝ (κ = 0)

)

+

(b) All- Compact Unitary Isoperimetric Inequality

(a) Tri-Geometry Curvature Dichotomy

3.5

0
3

4

Degree

5

6

2

3

n

4

Degree
(κ)

5

6

n

(κ)

(κ)

Figure 1: (a) Tri-geometry curvature dichotomy (Theorem 4.1) for ⟨sP , (LP )+ sP ⟩/ n2 across
n = 3, . . . , 6 (150 random configurations per degree; shaded bands show min–max envelopes). (b)
2
All-n compact unitary isoperimetric lower bound n (n−1)
(Theorem 4.3) compared against the
8


2

T

n(n−1)
En (P )
T
empirical infimum of MnT (P ) = 1−E
.
T (P ) Φn (P ) and the near-Haar limit
4
n

8
EnT (P )−1 ≤ 1+ n2 (n−1)
ΦTn (P ), which rearranges to the first inequality in (17). Using log(1+u) ≤ u

yields the second inequality log(nn /∆(P )) ≤ n4 ΦTn (P ). At n = 2, E2T (P ) = 1 − |p̂1 |2 and
2

2

ET

|p̂1 |
2
ΦT2 (P ) = 2(1−|p̂
ΦT ≡ 21 = 2 (2−1)
.
2 , so
8
1−E T 2
1| )
2

Figure 1 illustrates both the curvature dichotomy of Theorem 4.1 and the tightness of the
compact unitary isoperimetric bound of Theorem 4.3.

5

All-n Real Gram Contraction and Sharp Löwner–Heinz Dichotomy

Before turning to the unitary Bézoutian structure, we record a remarkably short all-n proof
of real-line Gram contraction and establish the exact power-family dichotomy linking Gram
contraction (p = 0) and Conjecture 1.2 (p = 1).
Theorem 5.1 (Three-Line Proof of Real Gram Contraction). For every n ≥ 2 and all P, Q ∈ Pn (R)
with simple roots and R = P ⊞n Q,
R
R ⊤
KPR (KPR )⊤ + KQ
(KQ
) ⪯ I1⊥ .

(18)

Proof. By translation invariance, assume j aj = k bk = 0. Fix any u, v ∈ 1⊥ , let a(t) = a + tu,
b(t) = b + tv, and let r1 (t) > r2 (t) > · · · > rn (t) denote the ordered roots of Rt = Pa(t) ⊞n Qb(t) .
P

P

1. By the exact additivity of the second finite free cumulant under ⊞n on 1⊥ ,
Pn
Pn
2
2
j=1 aj (t) +
k=1 bk (t) . Differentiating twice at t = 0 yields
R 2
∥u∥22 + ∥v∥22 − ∥KPR u + KQ
v∥2 =

n
X

ℓ=1 rℓ (t)

Pn

2 =

rℓ (0) rℓ′′ (0).

ℓ=1

2. The homogeneous degree-n polynomial F (x; a, b) := (Pa ⊞n Qb )(x) is hyperbolic with respect
to e = (1; 0, 0) (since ⊞n preserves Pn (R)). By Gårding’s convexity theorem for hyperbolic
P
P
partial sums [5, 2], each prefix sum t 7→ kℓ=1 rℓ (t) is convex in t, so Sk := kℓ=1 rℓ′′ (0) ≥ 0
Pn
for all 1 ≤ k ≤ n − 1, while Sn = ℓ=1 rℓ′′ (0) = 0.
10


3. By discrete Abel summation with r1 (0) > · · · > rn (0),
n
X

rℓ (0) rℓ′′ (0) = rn (0)Sn +

ℓ=1

n−1
X

rk (0) − rk+1 (0) Sk ≥ 0.


k=1

R v∥2 ≤ ∥u∥2 + ∥v∥2 for all u, v ∈ 1⊥ , which by duality is equivalent to (18).
Hence ∥KPR u + KQ
2
2
2

Theorem 5.2 (Sharp Löwner–Heinz Power Dichotomy and R+ Obstruction). Consider the
one-parameter operator inequality on 1⊥ ,
(κ)

(κ)

(κ)

(κ)

(κ)

(κ)

(κ)

KP (LP )−p (KP )⊤ + KQ (LQ )−p (KQ )⊤ ⪯ (LR )−p ,

(19)

where (L(κ) )−p denotes the p-th power of the Moore–Penrose pseudoinverse on 1⊥ .
(i) (Operator-Monotone Interpolation on [0, 1]) Whenever (19) holds at both endpoints p = 0
(Gram contraction) and p = 1 (Conjecture 1.2), it holds for every p ∈ [0, 1].
(ii) (Failure for all p < 0) For every p < 0 and every n = 2 nondegenerate pair on R with
P (x) = x2 − sP , Q(x) = x2 − sQ (sP , sQ > 0), (19) fails strictly: on 1⊥ , the left-hand side
p
p
equals 2p (sp+1
+ sp+1
P
Q )/(sP + sQ ), which strictly exceeds the right-hand side 2 (sP + sQ )
1
(for p = −1 and sP = 1, sQ = 4, LHS = 51 = 2 · RHS with RHS = 10
).
(iii) (Failure for p > 1 via Exact Mirror Witnesses) On R at n = 3:
• For the exact integer-root mirror pair P (x) = (x + 3)(x + 2)(x − 5) = x3 − 19x − 30
and Q(x) = (x + 5)(x − 2)(x − 3) = x3 − 19x + 30 with R(x) = (P ⊞3 Q)(x) = x3 − 38x,
at p = 2 the symmetric eigenvector eeven = √16 (1, −2, 1)⊤ of LR has exact rational
Rayleigh ratio
−2 ⊤
⊤
⟨eeven , (KP L−2
P KP + KQ LQ KQ )eeven ⟩

⟨eeven , L−2
R eeven ⟩

=

55459
> 1.
54872

d/2) as
• Along the mirror family a(d) = (−1 − d/2, −1 + d/2, 2), b(d) = (−2, 1 − d/2, 1 +

1 3 p
+
d → 0 , the exact asymptotic eigenvalue on eeven is limd→0+ λeven (p) = 2 2 , which
log 2
strictly exceeds 1 for every p > log(3/2)
≈ 1.7095.
Moreover, the analogous (n − 1) + 1 clustered mirror family a1 , . . . , an−1 → −1, an = n − 1,

n p
→ 1+ as
b = −a numerically exhibits λmax (p) → n−2
> 1 for p > log((n−1)/(n−2))
n−1 n−1
log(n/(n−1))
n → ∞, confirming p = 1 as the sharp universal upper threshold.
(iv) (Universal Failure of R+ Gram Contraction at n = 2) On R+ (κ = −1) at n = 2, for any
P (x) = (x−a1 )(x−a2 ) and Q(x) = (x−b1 )(x−b2 ) with a1 > a2 > 0 and b1 > b2 > 0, setting
R+
R+ ⊤
R+
R+ ⊤
b1 −b2
2
A = aa11 −a
+a2 ∈ (0, 1) and B = b1 +b2 ∈ (0, 1), the eigenvalue of KP (KP ) + KQ (KQ ) on
1⊥ is
A2 + B 2
2
kP2 + kQ
= 2
> 1.
A + B 2 − A2 B 2
2 = 50 > 1.
In particular, for P (x) = Q(x) = (x − 1)(x − 4) (A = B = 53 ), kP2 + kQ
41

Proof. For (i), work on the (n − 1)-dimensional Hilbert space H = 1⊥ , and let T : H ⊕ H → H
+
+
be the row operator T = [KP , KQ ], with X = L+
P ⊕ LQ ≻ 0 and Y = LR ≻ 0. Endpoint p = 0
states T T ⊤ ⪯ IH (so T is a contraction), and endpoint p = 1 states T XT ⊤ ⪯ Y . Since t 7→ tp is
operator concave and operator monotone on [0, ∞) for p ∈ [0, 1] (Löwner–Heinz theorem), the
Hansen–Pedersen–Jensen operator inequality for contractions [8] gives T X p T ⊤ ⪯ (T XT ⊤ )p ⪯ Y p ,
which is (19).
11


(b) Exponential Unitary Heat-Stam (Exact at = 2)

(a) Sharp Löwner--Heinz Power Dichotomy
p

a

n

1.2

p

p

p

p

t

n

−

λmax (L

p

0.8

10−1

R

/2

(

KP L

P

p

P

K

P

n

U

1.0

100

n

Q

Φ  ( ⊠  ( ) ) −1

Q

p

Q

n

Contraction window ∈ [0, 1]
ℝ mirror = (−4, − 3, 7): fails < 0 and > 1.84
ℝ + ( = 3): fails at = 0, holds at = 1

R

p

⊤ + K L − K ⊤ )L /2 )

1.4

n

0.6

n

n

0.0

0.5

1.0

Exponent

1.5

2.0

0.0

p

0.2

= 2 exact Φ ( )−1
= 2 Grönwall bound
= 3 exact Φ ( )−1
n

n

0.4

Pt

n

n

Pt

n

0.6

Unitary heat time

= 3 Grönwall bound
= 4 exact Φ ( )−1
= 4 Grönwall bound
n

0.8

Pt

1.0

t

Figure 2: (a) Sharp Löwner–Heinz contraction window p ∈ [0, 1] (Theorem 5.2) for the mirror pair
a = (−4, −3, 7), b = (−7, 3, 4) on R (exceeds 1 for p < 0 and for p sufficiently above 1, reaching
the exact rational value 431677/405224 ≈ 1.0653 > 1 at p = 2) and R+ (log a = (−1.2, 0, 1.5),
log b = (−0.8, 0.2, 1.1)), showing R+ failure at p = 0. (b) Super-additive exponential unitary
(t)
heat-Stam inequality (Theorem 4.2) vs. exact ΦTn (P ⊠Tn Un )−1 for n = 2, 3, 4, confirming exactness
at n = 2.
s

Q
2 =
P
For (ii), at n = 2 on R we have R(x) = x2 − (sP + sQ ), kP2 = sPs+s
, kQ
sP +sQ , and
Q

sp+1 +sp+1

sP
P
Q
LHS
p+1 + (1 − θ)p+1 where θ =
L+
P |1⊥ = 2sP . Thus RHS = (sP +sQ )p+1 = θ
sP +sQ ∈ (0, 1), which is
strictly > 1 for all p < 0 (and ≤ 1 for p ≥ 0).
P
For (iii), let P (x) = x3 + c2 x + c3 have roots a0 < a1 < a2 with aj = 0, and take its mirror
3
image Q(x) = −P (−x)
R(x) = (P ⊞3 Q)(x) = x3 −Rc x with Rc = −2c2 > 0,
√ = x √+c2 x−c3 . Then
′
whose roots are (− Rc , 0, Rc ) with R (r) = (2Rc , −Rc , 2Rc ) and Qder (x) = x2 − Rc /6. Since
(j)
(j)
(j)
(j)
Sj (P )(x) = x2 + s1 x + s2 gives (Sj (P ) ⊞2 Qder )(x) = x2 + s1 x + (s2 − Rc /6), evaluating at
the three roots of R yields the exact rational row vector
(j)

(e⊤
even KP )j

1 Rc /2 + 3s2
= √
Rc
6

(j = 0, 1, 2).

By mirror symmetry Q(x) = −P (−x), eeven is a common eigenvector of LR (with eigen−p ⊤
−p ⊤
⊤
value 3/Rc ) and of KP L−p
P KP + KQ LQ KQ = 2KP LP KP restricted to span{eeven }. At
a = (−3, −2, 5), Rc = 38, s2 = (−10, −15, 6), and solving LP x = e⊤
even KP over Q yields λeven (2) =
⊤e
2 = 55459 > 1 (verified in exact Q in scripts/verify_zero_float.py).
2(3/38)2 ∥L+
(K
)∥
even
2
P
P
54872
Along a(d) = (−1 − d/2, −1 + d/2, 2) as d → 0+ , Rc = 6 + d2 /2 → 6, so λeven (LR ) = 3/Rc → 12 ,
while LP (d) has eigenvalues µ1 (d) ∼ 2/d2 → ∞ (on eclose = √12 (1, −1, 0)⊤ ) and µ2 (d) → 13 (on
efar = √16 (1, 1, −2)⊤ ). Since s2 → (−2, −2, 1), we have KP⊤ eeven → √16 (− 12 , − 12 , 1)⊤ = − 12 efar ,
p

log 2
whence limd→0+ λeven (p) = 2 · ( 12 )p · 41 · ( 13 )−p = 12 23 > 1 for all p > log(3/2)
.
1
For (iv), R(x) = (x − r1 )(x − r2 ) satisfies r1 + r2 = 2 (a1 + a2 )(b1 + b2 ) and r1 r2 = a1 a2 b1 b2 .
Differentiating in log-root coordinates da1 /a1 = −da2 /a2 = u, dbk = 0 gives dr1 /r1 = −dr2 /r2 =
2 )(b1 +b2 )
kP u and (r1 − r2 )kP = 12 (a1 − a2 )(b1 + b2 ), so kP = (a1 −a
and symmetrically kQ =
2(r1 −r2 )
(a1 +a2 )(b1 −b2 )
2 by (a + a )2 (b + b )2 and noting 4(r − r )2 = (a + a )2 (b +
. Dividing kP2 + kQ
1
2
1
2
1
2
1
2
1
2(r1 −r2 )

A2 +B 2
2
2
2
2
2
2
2
b2 ) −16a1 a2 b1 b2 = (a1 +a2 ) (b1 +b2 ) 1−(1−A )(1−B ) yields kP +kQ = A2 +B 2 −A2 B 2 > 1.

12


6

Root-Free Bézoutian–Schur–Hadamard–Clark Reduction of
Conjecture 1.1(a)

We now develop an exact root-free algebraic and operator-theoretic framework for Unitary Gram
Q
Contraction (Conjecture 1.1(a)). For P (z) = nj=1 (z − zj ) ∈ Pn (T), define the (n − 1)-degree
 (j)

r n−1 ê (P ) z n−1−r , the normalized
deleted polynomials Sj (P )(z) := P (z)/(z − zj ) = n−1
r
r=0 (−1)
r
derivative Pder (z) := n1 P ′ (z), and the normalized polar derivative Ppol (z) := P (z) − zPder (z) =
1
′
n (nP (z) − zP (z)).
Define the n × n Hermitian positive semidefinite matrix

P

n
1X
(j)
An (P )r,c :=
ê(j) (P ) êc (P )
n j=1 r

(0 ≤ r, c ≤ n − 1),

(20)

the normalized coefficient vector vP := (p̂1 , . . . , p̂n )⊤ ∈ Cn , and the centered matrix Aen (P ) :=
P
An (P ) − vP vP∗ . Also recall that for any monic degree-d polynomial f (z) = dk=0 ak z d−k (a0 = 1)
P
P
with f # (w) := dk=0 ak wk and frev (w) := dk=0 ad−k wk , its (d + 1) × (d + 1) Schur–Cohn–
f (f ) are defined by
Christoffel–Darboux matrix M (f ) and normalized form SC
d
d
X
r,c=0

M (f )r,c wr ūc =

f # (w)f # (u) − wū frev (w)frev (u)
,
1 − wū

f (f )r,c :=
SC
d

(−1)r+c
d d
r c

M (f )r,c .

(21)
Whenever f hasRall roots in D, M (f ) = Td (|f |−2 )−1 is the exact inverse of the Toeplitz Gram matrix
Td (|f |−2 )r,c = T wc−r |f # (w)|−2 dm(w) of the model space KwBf = H 2 (D) ⊖ (wBf )H 2 (D) =
{q(w)/f # (w) : deg q ≤ d} [7].
Theorem 6.1 (Root-Free Bézoutian–Clark Reduction and Trilinear ANOVA Contraction). Let
n ≥ 2, P, Q ∈ Pn (T) with simple roots zj = eiαj , wk = eiβk , and R = P ⊠Tn Q with roots rℓ = eiγℓ .
(i) (Bézoutian–Clark Identity) The degree-n inner function ϕP (z) := zPder (z)/Ppol (z) has equal
Clark masses |ϕ′P (zj )|−1 = n1 at every root zj of P , and
min(r,c)

f n−1 (Pder )r,c =
An (P )r,c = SC

cn (r, c; k) p̂r−k p̂c−k

X

(r + c ≤ n − 1),

(22)

k=0

extended by persymmetry An (P )n−1−c,n−1−r = An (P )r,c for r + c > n − 1, where
cn (r, c; k) =

n
(n − r − c + 2k) r−k

n

c−k

n−1 n−1
r

min(r,c)

 n 

> 0,

X

c

cn (r, c; k) = 1.

k=0

(ii) (Exact Schur–Hadamard Equivalence of Conjecture 1.1(a)) Setting Dn (P, Q) := An (R) −
An (P ) ◦ An (Q), we have Aen (P ) ⪰ 0, Aen (Q) ⪰ 0, and Conjecture 1.1(a) is equivalent to
Dn (P, Q) + Aen (P ) ◦ Aen (Q) ⪰ 0.

(23)

In particular, since Aen (P ) ◦ Aen (Q) ⪰ 0 by Schur’s product theorem [11], the stronger
inequality Dn (P, Q) ⪰ 0 implies Conjecture 1.1(a) and hence Conjecture 1.1(b).
z w

T
(iii) (Trilinear Coupling Tensor and ANOVA) Define the n×n2 matrix Cℓ;(j,k)
:= jrℓ k Sj (P )⊠Tn−1

Sk (Q) (rℓ )/R′ (rℓ ) and the Szegő–Hardy operator ΦP,Q : KϕP ⊗ KϕQ → KϕR via

ΦP,Q

H(w1 , w2 )

!

(w) :=

#
Pder
(w1 )Q#
der (w2 )


d
X
Dd 
Hr,s w1r w2s (w)
r,s=0

13

:=

Dn−1 (H)(w)
#
Rder
(w)

,

d
X
(−1)k
Hk,k wk .
d
k=0

k


Then for every u ∈ 1⊥ ,
T ⊤
∥u∥22 − ∥(KPT )⊤ u∥22 − ∥(KQ
) u∥22

+

=


1
∥u∥22 − ∥(C T )∗ u∥22


n

n
1 X

n j,k=1

2

T ⊤
((C T )∗ u)j,k − ((KPT )⊤ u)j − ((KQ
) u)k , (24)

and the three conditions Dn (P, Q) ⪰ 0, ∥C T ∥op ≤
equivalent.

√

n, and ∥ΦP,Q ∥L2 (T2 )→L2 (T) ≤ 1 are

Proof. (i) For P ∈ Pn (T), P (z) = zPder (z) + Ppol (z) and self-reciprocity P (z) = pn z n P (1/z̄)
gives Ppol (z) = pn z n−1 Pder (1/z̄). By Gauss–Lucas, all roots of Pder lie in D, so ϕP (z) =
zPder (z)/Ppol (z) is a degree-n Blaschke product with ϕP (zj ) = −1 at each root of P . Differentiating at zj gives ϕ′P (zj ) = P ′ (zj )/Ppol (zj ) = nPder (zj )/(−zj Pder (zj )) = −n/zj , so every
Clark mass equals |ϕ′P (zj )|−1 = 1/n. By Clark’s theorem [4], the normalized reproducing kernels
z
ψj (z) = − √jn Sj (P )(z)/Ppol (z) form an orthonormal basis of KϕP . Expanding the reproducing
(z)ϕP (w)
kernel KϕP (z, w) = nj=1 ψj (z)ψj (w) = 1−ϕP1−z
and equating coefficients of z n−1−r w̄n−1−c
w̄
in the numerator gives the polynomial Bézoutian identity

P

n
Ppol (z)Ppol (w) − z w̄ Pder (z)Pder (w)
1X
Sj (P )(z)Sj (P )(w) =
,
n j=1
1 − z w̄

which after substituting z = 1/u, w = 1/v and dividing entry (r, c) by (−1)r+c n−1
r

 n−1
c

yields

f n−1 (Pder ). Expanding the classical Bézoutian B(P )r,c = Pmin(r,c) (n − r − c +
An (P ) = SC
k=0
n
2k)pr−k pc−k in normalized coefficients pm = (−1)m m
p̂m gives (22), and setting P (z) = (z − 1)n
P
n
⊤

(p̂m ≡ 1, An ((z − 1) ) = 11 ) yields
(ii) Differentiating P (z) =

k cn (r, c; k) = 1.

iαj ) gives ∂P = −iz S (P )(z). Extracting the coefficient of
j j
j (z − e
∂αj
(j)
p̂m
n
n−1 
n−m
z
(1 ≤ m ≤ n, r = m − 1) and using m m = n m−1 yields ∂∂α
= im
n zj êm−1 (P ). Applying
j
the chain rule to r̂m = p̂m q̂m and cancelling im
n gives
n
X

Q

(ℓ)

(j)

rℓ êm−1 (R) (KPT )ℓ,j = q̂m zj êm−1 (P )


(1 ≤ m ≤ n).


ℓ=1
(j)

Defining the invertible matrix VP ∈ Cn×n by (VP )r,j := √1n zj êr (P ) (0 ≤ r ≤ n − 1, 1 ≤ j ≤ n)
T = D V ).
and DQ := diag(q̂1 , . . . , q̂n ), this reads VR KPT = DQ VP (and symmetrically VR KQ
P Q
Pn
∗
′
Since |zj | = 1, we have VP VP = An (P ). Moreover, from j=1 zj Sj (P )(z) = zP (z) − nP (z) =

− nm=1 mpm z n−m , extracting the coefficient of z n−1−r yields √1n (VP 1)r = n1
p̂r+1 = (vP )r . Thus
P


VP In −

(j)
j=1 zj êr (P ) =

Pn

1 ⊤ ∗
11 VP = An (P ) − vP vP∗ = Aen (P ) ⪰ 0.
n

T (K T )⊤ ⪰ 0 by the invertible matrix V (noting K T 1 = 1 and
Conjugating I1⊥ − KPT (KPT )⊤ − KQ
R
Q
P
∗ = (v v ∗ ) ◦ X) yields
DQ XDQ
Q Q
∗
Aen (R) − (vQ vQ
) ◦ Aen (P ) − (vP vP∗ ) ◦ Aen (Q) = An (R) − An (P ) ◦ An (Q) + Aen (P ) ◦ Aen (Q) ⪰ 0,


∗ ) = v v∗ .
using (vP vP∗ ) ◦ (vQ vQ
R R

(iii) Lagrange interpolation of Sj (P ) ⊠Tn−1 Sk (Q) at the roots of R reads zj wk (uj (P ) ◦ uk (Q)) =
Pn
Pn
(j)
T
T
√1
ℓ=1 Cℓ;(j,k) rℓ uℓ (R), where uj (P )r = êr (P ), i.e., (VP ):,j ◦ (VQ ):,k = n
ℓ=1 Cℓ;(j,k) (VR ):,ℓ . Summing outer products over j, k gives An (P ) ◦ An (Q) = n1 VR C T (C T )∗ VR∗ , while An (R) = VR VR∗ ,
14


√
P
T
hence Dn (P, Q) = VR In − n1 C T (C T )∗ VR∗ ⪰ 0 ⇐⇒ ∥C T ∥op ≤ n. Since n1 k Cℓ;(j,k)
= (KPT )ℓ,j
P
P
1
T
T)
and n1 j Cℓ;(j,k)
= (KQ
ℓ,k (from n
k wk Sk (Q) = −Qpol and matching coefficients against
P
T
T
VR KP = DQ VP ), while ℓ Cℓ;(j,k) = 1 (from evaluating at z = 0), orthogonal decomposition of
(C T )∗ u ∈ Cn ⊗ Cn onto 1⊥ ⊗ 1, 1 ⊗ 1⊥ , and 1⊥ ⊗ 1⊥ yields (24). Finally, in the Clark orthonormal
bases of KϕP ⊗ KϕQ and KϕR , the operator ΦP,Q has matrix √1n C T , whose operator norm equals
√1 ∥C T ∥op .
n

f n−1 (Pder ) to
A natural attempt to prove Dn (P, Q) ⪰ 0 for all n is to generalize An (P ) = SC
arbitrary degree-d disk polynomials f, g ∈ Pd (D) and ask whether ∥Φf,g ∥L2 (T2 )→L2 (T) ≤ 1, i.e.,
f (f ⊠T g) ⪰ SC
f (f ) ◦ SC
f (g), holds for all f, g ∈ P (D). Remarkably, we prove that Φ
SC
d
d
d
d
f,g is
d
∞
always a unital H contraction and positivity-preserving map for all d ≥ 1, yet its L2 contraction
fails sharply at d = 3.

Theorem 6.2 (All-d H ∞ Contraction and Positivity of Φf,g ). For every d ≥ 1 and Rall f, g ∈ Pd (D),
the Szegő–Hardy operator Φf,g : KwBf ⊗ KwBg → KwBf ⊠T g satisfies Φf,g (1) = 1, T Φf,g (h) dm =
RR

d

T2

h dm1 dm2 ,

∥Φf,g (h)∥H ∞ (D) ≤ ∥h∥H ∞ (D2 ) ,

and

Re h ≥ 0 on D2 =⇒ Re Φf,g (h) ≥ 0 on D.

(25)

Proof. Let h(w1 , w2 ) = Q(w1 ,Rw2 )/(f # (w1 )g # (w2 )) with degw1 Q, degw2 Q RR
≤ d. By Cauchy’s
mean-value theorem at w = 0, T Φf,g (h) dm = Φf,g (h)(0) = Q0,0 = h(0, 0) = T2 h dm1 dm2 , and
Dd (f # ⊗ g # ) = (f ⊠Td g)# gives Φf,g (1) = 1.
To prove (25), it suffices to show that for every λ ∈ C, if Pλ (w1 , w2 ) := Q(w1 , w2 ) −
2
#
λf (w1 )g # (w2 ) is zero-free on D , then Dd (Pλ )(w) = Dd (Q)(w) − λ(f ⊠Td g)# (w) is zero-free
on D (taking |λ| > ∥h∥∞ proves the H ∞ contraction, while taking Re λ < 0 proves positivity).
By the Grace–Walsh–Szegő coincidence theorem [3], the multi-affine symmetric polarization
d
d
Peλ (u1 , . . . , ud ; v1 , . . . , vd ) of Pλ is zero-free on D × D . We claim that if a bi-affine polynomial
2
a + bu + cv + euv is zero-free on D , then a − ew is zero-free on D (i.e., |a| > |e|). Indeed, for
every fixed u ∈ T, the affine map v 7→ (a + bu) + (c + eu)v has no zero in D, so |a + bu| > |c + eu|.
Squaring and integrating over u ∈ T gives |a|2 + |b|2 > |c|2 + |e|2 . Exchanging the roles of u and
v gives |a|2 + |c|2 > |b|2 + |e|2 . Adding these two inequalities yields 2|a|2 > 2|e|2 , i.e., |a| > |e|.
Iterating this reduction over the d pairs (uj , vj ) 7→ −wj maps Peλ to the multi-affine polarization
of Dd (Pλ )(w), proving zero-freeness on D.
Theorem 6.3 (Exact Rational d = 3 Disk Counterexample). The generalized disk inequality
f (f ⊠T g) ⪰ SC
f (f ) ◦ SC
f (g) (equivalently ∥Φ ∥ 2 2
SC
d
d
d
f,g L (T )→L2 (T) ≤ 1) is false at d = 3. Specifically,
d
7 3
4 3
3
for f (z) = (z − 10 ) and g(z) = (z − 5 ) , we have (f ⊠T3 g)(z) = (z − 14
25 ) , and already the (1, 1)
diagonal entry satisfies
f 3 (f ⊠T g)1,1 − SC
f 3 (f )1,1 SC
f 3 (g)1,1 =
SC
3

102852621
6633667959
10220043
−
= −
< 0,
244140625
15625000000
3125000000

with ∥Φf,g ∥L2 (T2 )→L2 (T) ≈ 1.032487 > 1.
Proof. For f (z) = (z−r)3 = z 3 −3rz 2 +3r2 z−r3 , (21) yields M (f )1,1 = a21 +a20 −a23 = 9r2 +1−r6 , so
f 3 ((z − r)3 )1,1 = r 2 + 1−r6 . Evaluating at r1 = 7 , r2 = 4 , and r1 r2 = 14 gives the exact fractions
SC
9
10
5
25
stated above, with numerator difference 64 · 102852621 − 6633667959 = −51100215 < 0.
Remark 6.4 (Why Unitary Polynomials Escape the d = 3 Obstruction). In Theorem 6.3,
f 3 (f )1,1 = |fˆ1 |2 + 1−|fˆ3 |2 fails because |fˆ3 | = r 3 ≪ r = |fˆ1 |. By contrast, whenever f = Pder
SC
9

f 3 (Pder )1,1 = 1+8|p̂1 |2 ,
for P ∈ P4 (T), self-reciprocity forces |fˆ3 | = |p̂3 | = |p̂1 | = |fˆ1 |, collapsing SC
9
8
whose covariance gap is 81
(1 − |p̂1 |2 )(1 − |q̂1 |2 ) ≥ 0. This proves rigorously that any all-n proof of
Dn (P, Q) ⪰ 0 must exploit self-reciprocity (equivalently, equal Clark weights 1/n on ϕP ).

15


Disk Obstruction vs. Unitary Self-Reciprocity

0.03

f = (z

4

3

r) ,

(

)

8

81

4

g = (z

5

)

|p | )(1
1

3

2

|q | )
1

0

< 0

7

10220043

10

3125000000

̃

−
(1, 1)

diagonal gap

̃

SC 3 (R) 1, 1

0.02
0.01
0.00

−0.01

(b) Trilinear Coupling Tensor Spectrum (

Normalized singular value σ

r =

2

(1

0.0

0.2

0.4

Parameter

0.6
̂ (with ̂

r = |f |
1

0.8

|g | = 4/5
1

)

)

n = 5

n

̃

P, Q

√

Unitary ∈   : − ̂
− ̂ ≥
Disk
−
− : violates
Exact ℚ witness
(−
)

(C)/

d = 3

1.2

k

SC 3 (f) 1, 1 SC 3 (g) 1, 1

(a) Exact

1.0

1.0
0.8
0.6
Contraction threshold σ √
ℝ ( ): exact σ σ √ , σ
(
): exact σ σ √ , σ
ℝ ( ): exceeds √ (σ √
k

0.4

n = 5

1

n = 5

0.2

+

1

=

=

2

2

n = 1

n

=

n

n

1

n = 5

1

/

=

2

3. . 5

3. . 5

/

√
√

<

n

<

n

)

n > 1

3

Singular value index

4

5

k

Figure 3: (a) Exact d = 3 disk counterexample (Theorem 6.3) versus the strictly nonnegative
8
unitary gap D4 [1, 1] = 81
(1 − |p̂1 |2 )(1 − |q̂1 |2 ) forced by self-reciprocity. (b) Normalized singular
√
values σk (C)/ n of the trilinear coupling tensor C at n = 5 across R, T (both exact contractions
with two saturated unit singular values), and R+ (exceeds 1).

7

Analytic Resolution at n = 2, 3, 4, All-n Circle Inequality, and
n = 5 Factorization

Applying the Lagrange covariance identity to (22) (using
and every (r, c) with r + c ≤ n − 1,
Dn (P, Q)r,c =

X

P

k cn (r, c; k) = 1) gives, for every n ≥ 2

cn (r, c; k) cn (r, c; ℓ) p̂r−k p̂c−k − p̂r−ℓ p̂c−ℓ q̂r−k q̂c−k − q̂r−ℓ q̂c−ℓ , (26)


0≤k<ℓ≤min(r,c)

with boundary rows and columns r, c ∈ {0, n − 1} identically zero.
Theorem 7.1 (Complete Analytic Resolution of Conjecture 1.1(a)–(b) for n = 2, 3, 4). For
n ∈ {2, 3, 4} and all P, Q ∈ Pn (T), we have Dn (P, Q) ⪰ 0. Consequently, Conjecture 1.1(a)
(Unitary Gram Contraction) and Conjecture 1.1(b) (Unitary Finite Free Stam) hold unconditionally
for n = 2, 3, 4.
Proof. By Theorem 6.1(ii), Dn (P, Q) ⪰ 0 implies Conjecture 1.1(a), and Conjecture 1.1(a) implies
T sT = sT
Conjecture 1.1(b) via the three-line Cauchy–Schwarz argument on KPT sTP = sTR and KQ
Q
R
(formalized in stam_from_gram_contraction). We prove Dn (P, Q) ⪰ 0 for each n ∈ {2, 3, 4}:
n = 2. Only boundary indices r, c ∈ {0, 1} exist, so D2 (P, Q) ≡ 0.
n = 3. The sole interior entry is (r, c) = (1, 1), where c3 (1, 1; 0) = 34 and c3 (1, 1; 1) = 14 .
3
Formula (26) yields D3 (P, Q)1,1 = 16
(1 − |p̂1 |2 )(1 − |q̂1 |2 ) ≥ 0.
n = 4. On the 2 × 2 interior block r, c ∈ {1, 2}, every entry with r + c ≤ 3 has min(r, c) = 1,
8
so only the single pair (k, ℓ) = (0, 1) appears in (26): c4 (1, 1; 0)c4 (1, 1; 1) = 89 · 91 = 81
and

2 1
2
8
3 2
c4 (1, 2; 0)c4 (1, 2; 1) = 3 · 3 = 9 = 81 · 2 . Using persymmetry D4 [2, 2] = D4 [1, 1], we obtain the
exact Schur–Hadamard factorization
8
D4 (P, Q) {1,2}×{1,2} =
Y4 (P ) ◦ Y4 (Q),
81

Y4 (P ) :=

1 − |p̂1 |2
3
2 (p̂1 − p̂1 p̂2 )

3
2 (p̂1 − p̂1 p̂2 )
1 − |p̂1 |2

!

.

To prove Y4 (P ) ⪰ 0 in two lines, consider the first Schur–Cohn reduction of Pder (z) = z 3 − 3p̂1 z 2 +
3p̂2 z − p̂3 :
∗ (z)
Pder (z) − p̂3 Pder
f1 (z) :=
= c0 z 2 − 2c1 z + c2 ,
z
16


where c0 = 1 − |p̂3 |2 = 1 − |p̂1 |2 and c1 = 32 (p̂1 − p̂3 p̂2 ) = 32 (p̂1 − p̂1 p̂2 ) (using self-reciprocity
p̂3 p̂2 = p̂4 p̂1 · p̂4 p̂2 = p̂1 p̂2 ). By Gauss–Lucas, Pder has all roots in D, so by the Schur–Cohn
theorem [12] (if c0 = 0 then |p̂1 | = 1 and Y4 (P ) = 0; if c0 > 0), f1 (z) = c0 (z − ζ1 )(z − ζ2 ) has both
2
≤ c0 , whence det Y4 (P ) = c20 − |c1 |2 ≥ 0 and Y4 (P ) ⪰ 0.
roots ζ1 , ζ2 ∈ D. Therefore |c1 | = c0 ζ1 +ζ
2
Applying Schur’s product theorem to Y4 (P ) ◦ Y4 (Q) yields D4 (P, Q) ⪰ 0.
Theorem 7.2 (Sharp All-n Circle Elementary-Symmetric Inequality). For every n ≥ 3 and every
P ∈ Pn (T),
(n−3)−2(n−2)|p̂1 |2 +(n−1)|p̂2 |2 ≥ 0,

equivalently

1−|p̂2 |2 ≤


2(n − 2)
1−|p̂1 |2 , (27)
n−1

with equality whenever n − 1 roots of P coincide.
Proof. We first prove the base case n = 4: 1 − 4|p̂1 |2 + 3|p̂2 |2 ≥ 0. Rotating P on T (which
preserves |p̂1 |, |p̂2 |), assume z1 z2 z3 z4 = 1, and write zj = eiαj with α1 + α2 + α3 + α4 = 0. Setting
2
3
3
x = α1 +α
, y = α1 +α
, z = α2 +α
, we have α1 = x + y − z, α2 = x − y + z, α3 = −x + y + z,
2
2
2
α4 = −(x + y + z). Elementary sum-to-product trigonometry gives
4
X

4
X

cos αj = 4 cos x cos y cos z,

j=1

sin αj = −4 sin x sin y sin z.

j=1

Letting X = cos(2x), Y = cos(2y), Z = cos(2z) ∈ [−1, 1], we obtain
|p̂1 |2 = cos2 x cos2 y cos2 z + sin2 x sin2 y sin2 z =

1 + XY + Y Z + ZX
,
4

p̂2 =

X +Y +Z
,
3

and hence the exact sum-of-squares identity
1 − 4|p̂1 |2 + 3|p̂2 |2 =

(X − Y )2 + (Y − Z)2 + (Z − X)2
≥ 0.
6

(28)

Equivalently, for any four points za , zb , zc , zd ∈ T, multiplying 1 − |p̂2 |2 ≤ 43 (1 − |p̂1 |2 ) by 36 and
P
P
subtracting the 12 shared-index pairs share 1 |zi zj − zi zk |2 = 2 a<b |za − zb |2 yields the four-point
chord inequality
|za zb − zc zd |2 + |za zc − zb zd |2 + |za zd − zb zc |2 ≤

X

|zu − zv |2 .

u<v∈{a,b,c,d}

2

Now let n ≥ 4 be arbitrary (at n = 3, |p̂2 | = |p̂1 | gives exact equality). Expanding n2 (1 − |p̂2 |2 ) =
P
2
{i,j}<{k,ℓ} |zi zj − zk zℓ | into pairs sharing one index (each edge {u, v} appears n − 2 times) and


disjoint pairs (grouped into n4 four-subsets, where each edge {u, v} appears n−2
times) yields
2
n
2

!2

"

1 − |p̂2 |

Dividing by

2

≤

n−2
(n − 2) +
2

!#
X

|zu − zv |2 =

1≤u<v≤n


(n − 1)(n − 2) 2
n 1 − |p̂1 |2 .
2

2
2
n2
= n (n−1)
yields (27).
4
2

Proposition 7.3 (Exact Zero-Radical Rank-2 Factorization of D5 (P, Q)). For n = 5 and all

1 1 1 ⊤
P, Q ∈ P5 (T), set a = 1 − |p̂1 |2 , b = 1 − |p̂2 |2 , c = 1 − |q̂1 |2 , d = 1 − |q̂2 |2 , and w5 = 16
, 12 , 16 .
Define the 3 × 3 Hermitian persymmetric matrix
1 − |p̂1 |2
4
Y5 (P ) :=  3 (p̂1 − p̂1 p̂2 )
2(p̂2 − p̂1 p̂3 )


4
3 (p̂1 − p̂1 p̂2 )
1
2
2
3 (1 + 3|p̂1 | − 4|p̂2 | )
4
3 (p̂1 − p̂1 p̂2 )

17

2(p̂2 − p̂1 p̂3 )

4
3 (p̂1 − p̂1 p̂2 ) .
1 − |p̂1 |2



Then the interior 3 × 3 block of D5 (P, Q) admits the exact zero-radical factorization
D5 (P, Q) {1,2,3}2 = (15 w5 w5⊤ ) ◦ Y5 (P ) ◦ Y5 (Q) +

5
(3a − 2b)(3c − 2d) E2,2 ,
324

(29)

where 3a − 2b = 1 − 3|p̂1 |2 + 2|p̂2 |2 ≥ 0 and 3c − 2d ≥ 0 hold unconditionally by Theorem 7.2.
Consequently, Y5 (P ) ⪰ 0 for all P ∈ P5 (T) implies D5 (P, Q) ⪰ 0 (and hence Conjecture 1.1(a)–(b)
at n = 5).
Proof. In (26) at n = 5, all eight entries of {1, 2, 3}2 \ {(2, 2)} involve only (k, ℓ) = (0, 1),
1
5 1
matching (15w5 w5⊤ ) ◦ Y5 (P ) ◦ Y5 (Q) directly from c5 (1, 1; ·) = ( 15
16 , 16 ), c5 (1, 2; ·) = ( 6 , 6 ), and
5 1
c5 (1, 3; ·) = ( 58 , 83 ). At the center entry (2, 2), c5 (2, 2; ·) = ( 59 , 12
, 36 ), so (26) gives
D5 (P, Q)2,2 =


5
63ac + 64bd − 60ad − 60bc .
1296

By the exact integer identity 63ac + 64bd − 60ad − 60bc = 3(4b − 3a)(4d − 3c) + 4(3a − 2b)(3c − 2d)
(machine-checked in n5_center_entry_rank2_factorization) and 4b−3a = 1+3|p̂1 |2 −4|p̂2 |2 =
5
5
Y5 (P )2,2 Y5 (Q)2,2 + 324
3Y5 (P )2,2 , we obtain D5 (P, Q)2,2 = 48
(3a − 2b)(3c − 2d), proving (29).
Remark 7.4. Notably, the first row of Y5 (P ) is again given by the normalized coefficients of the
∗ (z))/z (with Y [0, k] = 4 (p̂ − p̂ p̂
first Schur–Cohn reduction f1 (z) = (Pder (z) − p̂4 Pder
5
1 k+1 ) for
4−k k
k = 0, 1, 2, so |Y5 [0, 2]| ≤ Y5 [0, 0] follows immediately from f1 ∈ P3 (D)). Across 40 adversarial
Powell optimization restarts on T5 , min λmin (Y5 (P )) = −1.46 × 10−16 , with rank(Y5 ) = 1 on (4, 1)
configurations and rank(Y5 ) = 2 with exact nullvector (1, −2z̄0 , z̄02 )⊤ whenever P has a triple root
at z0 . A purely analytic proof of det Y5 (P ) ≥ 0 would close n = 5 completely.

8

Machine Verification: Lean 4.36.0 Formalization and Exact-Q
Audit

Every core algebraic identity and exact rational counterexample in Sections 3–6 has been independently verified by two complementary machine-checked artifacts in our companion repository:
1. Standalone Init-only Lean 4.36.0 Library (FfitRiccati.lean, AuditAxioms.lean):
Compiled with -DwarningAsError=true, zero Mathlib dependencies, zero sorry, zero
Classical.choice, and zero Lean.ofReduceBool. All 19 formalized theorems (Table 2)
certify the finite algebraic kernels and exact rational counterexamples, depending solely on
[propext, Quot.sound] (with the two rational counterexample certificates depending on
no axioms at all); the analytic ODE, integral, and real-analysis steps are proved in the text.
2. AST-Pure Zero-Float Exact-Q/Q[i] Verifier (scripts/verify_zero_float.py): Selfaudits its own abstract syntax tree to certify zero floating-point literals and zero imports of
numpy/scipy/Decimal or transcendental math routines. Using Weierstrass rational points
zj =

1−t2j +2itj
∈ Q[i] ∩ T (tj ∈ Q) and rational exponentials rj ∈ Q>0 on R+ , it verifies to
1+t2j

exact zero error: (i) Theorem 3.1 and Proposition 3.6 for all κ ∈ {−1, 0, +1} and n = 3, 4, 5, 6
(plus a red control rejecting wrong curvature signs); (ii) Theorem 4.1 and the spectral-gap
differential inequality of Theorem 4.2; (iii) Theorem 6.1(i) and the exact factorizations for
n = 3, 4, 5 in Theorem 7.1 and Proposition 7.3; (iv) the four-point SOS identity (28) and
Theorem 7.2 for n = 3, . . . , 7; and (v) the exact rational counterexamples in Theorems 5.2
and 6.3.

18


Lean 4.36.0 Theorem (FfitRiccati.*)

Mathematical Role

Axiom Footprint

tri_geometry_riccati_triple_factorization
tri_geometry_riccati_triple_cancellation
tri_geometry_riccati_pairwise_cancellation
calogero_trace_triple_identity
edge_complete_square_bound / _nonneg
unitary_quartic_dominates_linear
circle_four_point_sos_identity / _nonneg
n3_unitary_D3_nonneg
brahmagupta_fibonacci_norm_mul
schur_hadamard_2x2_det_nonneg
n5_center_entry_rank2_factorization
disk_d3_counterexample_exact
rpos_n2_universal_gram_failure
stam_from_gram_contraction
abel_summation_identity
anova_contraction_implies_gram
lowner_heinz_p2_n3_counterexample_exact

Exact triple factorization (Thm. 3.1)
Triple vanishing for p + q + r = 0 (Thm. 3.1)
Pairwise edge identity (Thm. 3.1)
Triple shift in trace law (Prop. 3.6)
Variational edge bound (Thm. 4.1)
6w2 − w ≥ 21 w on T (Lem. 3.2)
Exact 4-pt SOS identity (28) (Thm. 7.2)
Unitary n = 3 positivity (Thm. 7.1)
Complex modulus multiplicativity
2 × 2 Schur product PSD (Thm. 7.1)
Exact n = 5 rank-2 identity (Prop. 7.3)
Exact d = 3 disk refutation (Thm. 6.3)
Universal n = 2 R+ Gram failure (Thm. 5.2)
Gram =⇒ Stam implication
All-n Abel summation
√ (Thm. 5.1)
ANOVA ∥C∥op ≤ n =⇒ Gram (Thm. 6.1)
55459
Exact n = 3, p = 2 failure 54872
> 1 (Thm. 5.2)

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[] (zero axioms)
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[] (zero axioms)

Table 2: Standalone Init-only Lean 4.36.0 axiom audit (0 sorry, 0 Classical.choice, 0
ofReduceBool).

9

Open Frontier and Concrete Unblocking Problems

Our numerical adversarial stress tests (Powell minimization up to n = 12 for Dn (P, Q) ⪰ 0,
50-digit mpmath audits for Conjectures 1.1 and 1.2, and adversarial tests of Conjecture 1.1(c) up
to n = 5) found zero violations. Together with our proved results, they crystallize three concrete
open problems:
1. Self-Reciprocal Bézoutian Positivity (Dn (P, Q) ⪰ 0 for n ≥ 5). Theorem 6.3 rules
out proving ∥ΦP,Q ∥L2 →L2 ≤ 1 from Pder , Qder ∈ Pn−1 (D) alone. Can the equal-mass Clark
quadrature structure of ϕP (z) = zPder (z)/Ppol (z)—or a higher-degree generalization of the
Schur-reduction matrix Yn (P ) in Theorem 7.1 and Proposition 7.3—prove Dn (P, Q) ⪰ 0 for
all n ≥ 5? Even closing det Y5 (P ) ≥ 0 analytically resolves Conjecture 1.1(a)–(b) at n = 5.
2. General-Q Finite-Time Conjecture 1.2 and Tri-Geometry Riccati Integration.
+
⊤
Corollary 3.3 proves the KP L+
P KP ⪯ LPt half (and the infinitesimal limit) of Conjecture 1.2
for all n ≥ 2 and κ ∈ {−1, 0, +1}. Extending this to compare the exact integral (10) with
⊤
KHt L+
Ht KHt —and beyond heat kernels to general Q ∈ Pn (Gκ )—remains open.
3. Compact Unitary EPI (Conjecture 1.1(c)) and Sharp Isoperimetric Constant.
In the near-Haar regime (t → ∞), (1 − EnT (Pt ))/|p̂1 (t)|2 → 2 for n ≥ 3 (1 for n = 2), so
(1 − EnT (R))/((1 − EnT (P ))(1 − EnT (Q))) → 1/2 < 1 for n ≥ 3. Determining the sharp global
T (P )
n2 (n−1)
En
T
infimum inf P ∈Pn (T) 1−E
T (P ) Φn (P ) (which lies strictly between our proved bound
8
n

2

and the Haar value n(n−1)
for n ≥ 3; Figure 1(b)) and proving Conjecture 1.1(c) globally
4
remain compelling open targets.

References
[1] Eriksson Lab, Unitary Finite Free Information Theory: Tri-Geometry Score Transport,
Low-Degree Gram Contractions, and Open Conjectures, Autonomous Institute for Rigorous
Research (AIRR), ARR-2026-6JH1PBJ008938A7P (2026), https://airr.science/papers/
ARR-2026-6JH1PBJ008938A7P/.
[2] H. H. Bauschke, O. Güler, A. S. Lewis, and H. S. Sendov, Hyperbolic polynomials and convex
analysis, Canad. J. Math. 53 (2001), 470–488.

19


[3] J. Borcea and P. Brändén, The Lee–Yang and Pólya–Schur programs. I. Linear operators
preserving stability, Invent. Math. 177 (2009), 541–569.
[4] D. N. Clark, One dimensional perturbations of restricted shifts, J. Analyse Math. 25 (1972),
169–191.
[5] L. Gårding, An inequality for hyperbolic polynomials, J. Math. Mech. 8 (1959), 957–965.
[6] J. Garza-Vargas, N. Srivastava, and Z. Stier, Finite Free Information Inequalities,
arXiv:2602.15822 (2026).
[7] I. C. Gohberg and A. A. Semencul, The inversion of finite Toeplitz matrices and their
continual analogues, Mat. Issled. 7 (1972), 201–223.
[8] F. Hansen and G. K. Pedersen, Jensen’s inequality for operators and Löwner’s theorem, Math.
Ann. 258 (1982), 229–241.
[9] A. W. Marcus, Polynomial convolutions and (finite) free probability, Preprint (2021).
[10] A. W. Marcus, D. A. Spielman, and N. Srivastava, Finite free convolutions of polynomials,
Probab. Theory Relat. Fields 182 (2022), 807–848.
[11] I. Schur, Bemerkungen zur Theorie der beschränkten Bilinearformen mit unendlich vielen
Veränderlichen, J. Reine Angew. Math. 140 (1911), 1–28.
[12] I. Schur, Über Potenzreihen, die im Innern des Einheitskreises beschränkt sind, J. Reine
Angew. Math. 147 (1917), 205–232.
[13] G. Szegő, Bemerkungen zu einem Satz von J. H. Grace über die Wurzeln algebraischer
Gleichungen, Math. Z. 13 (1922), 28–55.

20

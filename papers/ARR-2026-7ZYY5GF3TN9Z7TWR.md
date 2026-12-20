# Breaking the e^(1/(2e)) Cube-Ball Barrier for Milman's Reverse Brunn-Minkowski Constant via Gibbs-Tilted Barthe Stability and Determinantal Projection Dichotomy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7ZYY5GF3TN9Z7TWR/](https://airr.science/papers/ARR-2026-7ZYY5GF3TN9Z7TWR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7ZYY5GF3TN9Z7TWR/ARR-2026-7ZYY5GF3TN9Z7TWR-v1.pdf](https://airr.science/papers/ARR-2026-7ZYY5GF3TN9Z7TWR/ARR-2026-7ZYY5GF3TN9Z7TWR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7ZYY5GF3TN9Z7TWR` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Convex Geometry, Functional Analysis, Probability
- **Keywords:** Reverse Brunn-Minkowski, Milman constant C70, Barthe Reverse Brascamp-Lieb, determinantal point process, convex geometry, zonotope mixed volumes, Schur-Horn majorization, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267zyy5gf3tn9z7twr.v1](https://n2t.net/ark:/77985/a1arr20267zyy5gf3tn9z7twr.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the e^(1/(2e)) Cube-Ball Barrier for Milman's Reverse Brunn-Minkowski Constant via Gibbs-Tilted Barthe Stability and Determinantal Projection Dichotomy. AIRR.SCIENCE, ARR-2026-7ZYY5GF3TN9Z7TWR (v1). https://airr.science/papers/ARR-2026-7ZYY5GF3TN9Z7TWR/

```bibtex
@article{arr_2026_7zyy5gf3tn9z7twr,
  author  = {Lluis Eriksson},
  title   = {{Breaking the e^(1/(2e)) Cube-Ball Barrier for Milman's Reverse Brunn-Minkowski Constant via Gibbs-Tilted Barthe Stability and Determinantal Projection Dichotomy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7ZYY5GF3TN9Z7TWR (v1)},
  url     = {https://airr.science/papers/ARR-2026-7ZYY5GF3TN9Z7TWR/},
}
```

## Abstract

Milman's Reverse Brunn-Minkowski Theorem (1986) asserts the existence of a dimension-free constant C_70 = C_RBM < infinity such that for every n >= 1 and every pair of centrally symmetric convex bodies B_1, B_2 in R^n, there exists u in SL_n(R) with Vol_n(u(B_1) + B_2)^(1/n) <= C_70 (Vol_n(B_1)^(1/n) + Vol_n(B_2)^(1/n)). Recent lower bounds using the cube-Euclidean ball pair (B_inf^n, r B_2^n) via Szasz's inequality and Steiner's formula converge to the exact asymptotic ceiling e^(1/(2e)) approx 1.2019433685. In this paper, we break this e^(1/(2e)) barrier unconditionally across all volume-preserving positions u in SL_n(R) by pairing the unit cube with the l_1 cross-polytope (B_inf^n, r B_1^n) and establishing four interlocked, self-contained theorems relying solely on classical peer-reviewed foundations: (1) Universal L_p Barthe Plateau (Theorem 1.1): zonotope mixed-volume expansion and Barthe's Reverse Brascamp-Lieb inequality yield the exact single-subspace baseline e^(1/(2e)) uniformly for 1 <= p <= 2 and e^(1/(pe)) for p >= 2; (2) Gibbs-Tilted Reverse Brascamp-Lieb Stability and Schur-Complement DPP Bound (Theorem 1.2): for every m-subspace H in R^n with orthogonal projector P and leverage scores c_i = P_ii, a strictly convex potential diffeomorphism Theta = nabla Phi_H, spectral Gibbs variational tilting Sigma_I = I_m + tau(M_I - I_m)(M_I + gamma I_m)^(-1), a three-line Schur-complement trace inequality, and the exact two-point correlation of the projection determinantal point process p_H(I) = det(P_{I x I}) give Vol_m(pi_H(B_1^n)) >= (2^m / m!) (m/n)^(m/2) exp(D_1(P) + D_2(P)) with certified c_* >= 0.10858819 at (gamma, tau) = (4, 11/10); (3) Orthogonal Projection Dichotomy (Theorem 1.3): exact finite-n hypergeometric second and fourth moments plus a two-line PSD doubly-stochastic bound sum M_ij^2 <= S_4(Q) certify Delta_orth >= 0.00167886 and C_70^O >= 1.20396295 > 12039/10000; (4) Unconditional Full-SL_n(R) World Record (Theorem 1.4): coupling compound-matrix Schur-Horn/Karamata and Darroch's mode theorem (Branch 1) with AM-GM + Szasz + Theorem 1.2 + an additive one-sided variational projector perturbation lemma (C_pert <= 32.298422) + an exact quartic SOS identity + disjoint diagonal/off-diagonal elimination (Branch 2) proves unconditionally over all u in SL_n(R) that C_70 = C_RBM >= 1.20221100 > 6011/5000 = 1.2022 > e^(1/(2e)) approx 1.2019433685. All transcendental enclosures, linearization endpoints, SOS identities, and rational elimination steps are certified by an AST-audited zero-float exact-Q Python verifier (C00-C09, 0 float literals/imports) and 12/12 independent adversarial pytest checks; the algebraic, SOS, linearization, PSD, elimination, and ground rational-arithmetic kernel is mechanized in 13/13 standalone Init-only Lean 4.36.0 theorems (-DwarningAsError=true, 0 Mathlib, 0 sorryAx, 0 native_decide, 0 Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-7ZYY5GF3TN9Z7TWR v1 [Mathematics] 13 Dec 2026

Breaking the e1/(2e) Cube–Ball Barrier for Milman’s
Reverse Brunn–Minkowski Constant via Gibbs-Tilted
Barthe Stability and Determinantal Projection
Dichotomy
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 11, 2026

Abstract
Milman’s Reverse Brunn–Minkowski Theorem (1986) asserts the existence of a dimensionfree constant C70 = CRBM < ∞ such that for every n ≥ 1 and every pair of centrally
symmetric convex bodies B1 , B2 ⊂ Rn , there exists u ∈ SLn (R) with Voln (u(B1 ) + B2 )1/n ≤
C70 (Voln (B1 )1/n + Voln (B2 )1/n ). Recent computer-assisted lower bounds using the cube–
n
Euclidean ball pair (B∞
, rB2n ) via Szász’s inequality and Steiner’s formula converge to the
exact asymptotic ceiling e1/(2e) ≈ 1.2019433685. In this paper, we break this e1/(2e) barrier
unconditionally across all volume-preserving positions u ∈ SLn (R) by pairing the unit cube
n
with the ℓ1 cross-polytope (B∞
, rB1n ) and establishing four interlocked, self-contained theorems
relying solely on classical peer-reviewed foundations:
1. Universal Lp Barthe Plateau (Theorem 1.2): Applying zonotope mixed-volume
n
expansion and Barthe’s Reverse Brascamp–Lieb inequality to (B∞
, rBpn ) yields the exact
1/(2e)
single-subspace baseline e
uniformly across the entire range 1 ≤ p ≤ 2 and e1/(pe)
for p ≥ 2; this explains why surpassing e1/(2e) within this framework requires both a
non-ellipsoidal second body and a simultaneous multi-subspace obstruction.
2. Gibbs-Tilted Reverse Brascamp–Lieb Stability & Schur-Complement DPP
Bound (Theorem 1.3): For every m-dimensional subspace H ⊂ Rn with orthogonal
projector P = PH and leverage scores ci = Pii , we prove via the strictly convex potential
diffeomorphism Θ = ∇Φ, spectral Gibbs variational tilting ΣI = Im + τ (MI − Im )(MI +
γIm )−1 , a three-line Schur-complement trace inequality, and the exact two-point correlation
of the projection determinantal point process pH (I) = det(PI×I ) that
Volm πH (B1n )


≥


2m  m m/2
exp D1 (P ) + D2 (P ) ,
m! n

2 
Pn
P
Pij
cmin
2
where D1 (P ) = 12 i=1 (ci ln ci −α ln α) and D2 (P ) ≥ c⋆ 1+γc
P
1−
ij
i̸
=
j,
c
,c
≥c
c
c
i j
min
min
i j
with certified c⋆ ≥ 0.10858819 at (γ, τ ) = (4, 11/10).

3. Orthogonal Projection Dichotomy (Theorem 1.4): Combining exact finite-n hypergeometric second
P and 2fourth moments
Pwith4 a two-line positive-semidefinite doublystochastic bound
M
≤
S
(Q)
=
4
ij
i,j
i,s Qis , every orthogonal position Q ∈ O(n)
incurs an exponential excess ∆orth ≥ 0.00167886, certifying an orthogonal lower bound
12039
O
C70
≥ 1.20396295 > 10000
.
4. Unconditional Full-SLn (R) World Record (Theorem
P 1.5): Coupling Branch 1
(compound-matrix Schur–Horn/Karamata lower bound
|S|=k Volk (PS ) ≥ ek (σ) plus
Darroch’s Poisson–binomial mode theorem) with Branch 2 (AM–GM + Szász + Theorem 1.3
+ an additive one-sided variational projector perturbation lemma + an exact polynomial SOS

1


quartic inequality + disjoint diagonal/off-diagonal elimination), we prove unconditionally
over all u ∈ SLn (R):
C70 = CRBM ≥ 1.20221100 >

6011
= 1.2022 > e1/(2e) ≈ 1.2019433685.
5000

All transcendental enclosures, linearization endpoints, SOS identities, and rational elimination
steps are certified by an AST-audited zero-float exact-Q Python verifier (C00–C09, 0 float
literals/imports) and 12/12 independent adversarial pytest checks; the algebraic, SOS, linearization, PSD, elimination, and ground rational-arithmetic kernel is mechanized in 13/13
standalone Init-only Lean 4.36.0 theorems (-DwarningAsError=true, 0 Mathlib, 0 sorryAx,
0 native_decide, 0 Classical.choice).

1

Introduction and Main Results

For compact sets K, L ⊂ Rn , the classical Brunn–Minkowski inequality states that Voln (K +
L)1/n ≥ Voln (K)1/n + Voln (L)1/n . In 1986, Vitali Milman [12] proved a celebrated converse
for centrally symmetric convex bodies up to relative volume-preserving linear position (see also
Pisier [15] and Bastero–Bernués–Peña [4]).
Definition 1.1 (Milman’s Reverse Brunn–Minkowski Constant C70 ). Let C70 = CRBM be the
infimum of all constants C > 0 such that for every integer n ≥ 1 and every pair of centrally
symmetric convex bodies B1 , B2 ⊂ Rn , there exists a linear map u ∈ SLn (R) (equivalently
| det u| = 1) satisfying
Voln u(B1 ) + B2

1/n


≤ C Voln (B1 )1/n + Voln (B2 )1/n .

(1)

Determining sharp quantitative bounds on C70 (Constant 70a of the Tao Optimization Problems
catalog) has attracted substantial recent interest. On the lower-bound side, the trivial scaling
inequality C70 ≥ 1 stood for decades until Patankar [13] observed that for the unit cube B1 =
[−1/2, 1/2]n and Euclidean ball B2 = rB2n , Steiner’s formula expresses Voln (u(B1 ) + rB2n ) =
Pn
n−k , while Szász’s inequality [18] and AM–GM force V (u(B )) ≥ n
1
k
k=0 Vk (u(B1 ))κn−k r
k
uniformly over all u ∈ SLn (R) (attained at u = In ). Optimizing a single Steiner term yields the
exact asymptotic cube–ball limit [13, 14]
Voln u([−1/2, 1/2]n ) + rB2n
lim sup inf
n→∞ r>0 u∈SLn (R)
1 + Voln (rB2n )1/n

1/n

= e1/(2e) = 1.201943368470 . . . ,

(2)

1
attained at α = (n − k)/n = 1/e and c = Voln (rB2n )1/n = e−1
≈ 0.581977. (Finite-dimensional
certificates in [13, 14] record C70 > 1.201927 and C70 > 1.20194336.)
Why has e1/(2e) acted as a stubborn barrier? In Section 2, we show that even if one replaces
the Euclidean ball B2n by an arbitrary ℓp ball Bpn (1 ≤ p ≤ ∞), the exact zonotope mixed-volume
expansion

Voln u([−1/2, 1/2]n ) + rBpn


=

n
X

rn−k

X

Volk (PS ) Voln−k πE ⊥ (Bpn )
S

|S|=k

k=0


(3)

combined with Barthe’s sharp single-subspace Reverse Brascamp–Lieb inequality [3] hits an exact
plateau at the very same constant e1/(2e) for all 1 ≤ p ≤ 2 (and drops strictly to e1/(pe) for p > 2).
Theorem 1.2 (Universal Lp Barthe Plateau). For every p ∈ [1, ∞], every n ≥ 1, every k ∈
{0, . . . , n} (with m = n−k), and every m-dimensional subspace H ⊂ Rn with orthogonal projection
πH , Barthe’s Reverse Brascamp–Lieb inequality yields

Volm πH (Bpn )

≥






Volm (Bpm )



Vol (B m ),
m
p

2


m
n

m 1 − 1 
p

2

,

1 ≤ p ≤ 2,
p ≥ 2.

(4)


Asymptotic volume ratio |uB∞n + rB1n|1/n/(1 + c)

p = 1 (B1n): Gibbs stability
breaks e 1/(2e)! p = 2 B2n

( ): exact
Cube--Ball ceiling

1.225

Baseline lower bound on C70

(b) Cube + Cross-Polytope Position Spectrum vs. e1/(2e)

(a) Universal Lp Barthe Plateau (Theorem 1.1)

1.250

1.200
1.175
1.150
1.125
1.100
1.075

Barthe baseline (1 ≤ p ≤ 2): e1/(2e)
Barthe baseline (p ≥ 2): e1/(pe)

1.050
1

2

3

4

5

Exponent p in (B∞
n

6

7

8

1.50
1.4447

1.45

1.4657

1.40
1.3434

1.35
1.30

1.2605

1.2828

1.25
1.20
1.15

, rBpn)

1.2019 1.2022 1.2040

e 1/(2e) Thm 1.4 Thm 1.3 H8/√ 8
(Cube+Ball)(All SLn) (All O(n)) block

H4/2

block

R45
In
Haar O(n)
block aligned (typical)

Figure 1: (a) The universal Lp Barthe plateau of Theorem 1.2: the baseline single-subspace bound
equals e1/(2e) on 1 ≤ p ≤ 2 and decays as e1/(pe) for p ≥ 2. (b) Asymptotic volume ratios√of the
⊕m
Cube + Cross-Polytope pair for exact block-product positions (In , R45
, (H4 /2)⊕m , (H8 / 8)⊕m )
and an empirical Haar-random O(n) estimate, compared with e1/(2e) and the proved universal
bounds of Theorems 1.4 and 1.5.
Consequently, substituting (4) and Szász’s bound |S|=k Volk (PS ) ≥ nk into (3) produces the exact
asymptotic single-subspace lower bound e1/(2e) uniformly for all 1 ≤ p ≤ 2 and e1/(pe) for all p ≥ 2.


P

Crucially, however, the equality case of (4) behaves completely differently at p = 2 versus
p = 1:
• At p = 2, πH (B2n ) = B2m identically for every m-subspace H, so no multi-subspace stability
improvement is possible for ([−1/2, 1/2]n , rB2n ) (reflecting the rotational invariance of B2n ; cf.
Ball’s reverse isoperimetric geometry [2]).
• At p = 1 (the cross-polytope B1n = {x ∈ Rn : ni=1 |xi | ≤ 1}), equality in Volm (πH (B1n )) ≥
2m
m/2 requires both uniform leverage scores c (H) = (P ) = m/n and that the
i
H ii
m! (m/n)
projected coordinate vectors{PH ei } collapse onto m mutually orthogonal lines [3]. For a single
position u ∈ SLn (R), the nk subspaces ES⊥ cannot simultaneously achieve both conditions!
P

Indeed, evaluating the Cube + Cross-Polytope pair ([−1/2, 1/2]n , rB1n ) reveals a substantial
margin above e1/(2e) across canonical position families: exact asymptotic block-product limits
⊕m
yield e1/e ≈ 1.444668 at√u = In , 1.343430 for 2 × 2 Hadamard blocks R45
, 1.282831 for (H4 /2)⊕m ,
⊕m
and 1.260529 for (H8 / 8) , while finite-dimensional Monte Carlo estimates for Haar-random
Q ∈ O(n) sit near 1.4657 (Figure 1).
To turn this geometric obstruction into a completely rigorous, unconditional proof over all
u ∈ SLn (R), we first establish a new exponential quantitative stability theorem for Barthe’s
projection bound on B1n .
Theorem 1.3 (Gibbs-Tilted Barthe Stability & Schur-Complement DPP Bound). Let H ⊂ Rn
be any m-dimensional subspace (1 ≤ m ≤ n − 1, α = m/n) with orthogonal projector P = PH ,
√
diagonal leverage scores ci = Pii ∈ [0, 1], and active unit vectors ui = P ei / ci (for ci > 0). Let

pH (I) = det(PI×I ) denote the projection determinantal point process on [n]
m . Then:
1. (Exact Gibbs-Tilted Stability) Defining the leverage-score entropy deficit
D1 (P ) :=

n

1X
ci ln ci − α ln α ≥ 0
2 i=1

3


(with 0 ln 0 = 0) and ψ(y) := ln r(|y|) where r(y) = ϕ(y)/(1 − Φ(y)) is the standard Gaussian
inverse Mills ratio, we have

Volm πH (B1n )

2m
≥
m!


m
n

m/2

exp D1 (P ) + D2 (P ) ,

(5)


where for any choice of positive-definite covariance matrices ΣI ≻ 0 (I ∈ [n]
m ),


D2 (P ) := EI∼pH

"
X

F (u⊤
i ΣI ui ) −

n
X

#

ci F (u⊤
i ΣI ui ) − DKL N (0, ΣI ) ∥ N (0, Im )

i=1

i∈I

√
with F (s) := EZ∼N (0,1) [ψ( s Z)].
2. (Spectral Tilt & Schur-Complement DPP Lower Bound) Choosing ΣI = Im + τ (MI − Im )(MI +
P
γIm )−1 where MI = i∈I ui u⊤
i , for (γ, τ ) = (4, 11/10) we have the exact certified constant
c⋆ ≥ 0.10858819 (and Lean-verified c⋆ ≥ 10855/105 ) such that for every cutoff cmin ∈ (0, α),
cmin
D2 (P ) ≥ c⋆
1 + γcmin

X
i̸=j
ci ,cj ≥cmin

Pij2

Pij2
1−
ci cj

!

(6)

.

Applying Theorem 1.3 to uniformly random m-subsets of columns of an orthogonal matrix
Q ∈ O(n) yields an exact conservation seesaw between D1 and D2 , controlled by the single
P
fourth-power coherence parameter s4 (Q) := n1 ni,s=1 Q4is ∈ [1/n, 1].
Theorem 1.4 (Orthogonal Projection Dichotomy). Let B1 = [−1/2, 1/2]n and B2 = rn B1n with
1
rn = c0 n/(2e) and c0 = e−1
. For every orthogonal position Q ∈ O(n) and mn = ⌊n/e⌋,
1/n

Voln Q(B1 ) + rn B1n
lim inf inf
n→∞ Q∈O(n)
1 + Voln (rn B1n )1/n


≥ exp

1
+ ∆orth
2e


≥ 1.20396295 >

12039
,
10000

with exact certified exponential gain ∆orth ≥ 0.00167886.
Finally, lifting Theorem 1.4 from O(n) to all volume-preserving linear maps u ∈ SLn (R) requires
ruling out ill-conditioned adversarial maps u = V ΣW ⊤ that attempt to bend all subspaces ES⊥
toward a single Barthe-extremal subspace H0 . We close this gap completely via a two-branch
minimax argument: any distortion of the singular values Σ triggers an exponential penalty Esv (Σ)
in Branch 1 via compound-matrix Schur–Horn majorization and Darroch’s mode theorem, while
near-orthogonal u remain trapped by our additive one-sided variational projector perturbation
bound and exact quartic SOS identity in Branch 2.
Theorem 1.5 (Unconditional Breaking of the e1/(2e) Barrier on C70 ). For B1 = [−1/2, 1/2]n and
1
B2 = rn B1n with rn = c0 n/(2e), c0 = e−1
, we have unconditionally over all volume-preserving
linear maps u ∈ SLn (R):
1/n

Voln u(B1 ) + rn B1n
C70 = CRBM ≥ lim inf inf
n→∞ u∈SLn (R)
1 + Voln (rn B1n )1/n


1
6011
≥ exp
+ ∆SL ≥ 1.20221100 >
,
2e
5000

(7)

with exact certified exponential excess ∆SL ≥ 0.00022262 > 222 × 10−6 , strictly surpassing the
cube–ball ceiling e1/(2e) ≈ 1.2019433685 by more than 2.67 × 10−4 .

4


2

Zonotope Mixed Volumes and the Universal Lp Barthe Plateau

Let B1 = [−1/2, 1/2]n (so Voln (B1 ) = 1) and let u ∈ SLn (R) have columns v1 , . . . , vn ∈ Rn with
P
| det[v1 , . . . , vn ]| = 1. Since u(B1 ) = ni=1 [− 12 vi , 12 vi ] is a zonotope generated by n line segments,
multilinearity of mixed volumes (Schneider [16, Theorem 5.3.1]) yields, for every compact convex
body K ⊂ Rn and every r > 0,
Voln u(B1 ) + rK

n
X

=


rn−k

k=0

X

Volk (PS ) Voln−k πE ⊥ (K) ,

(8)


S

S⊆[n]
|S|=k

where PS = i∈S [− 12 vi , 21 vi ] has k-volume Volk (PS ) =
and πE ⊥ is orthogonal projection onto ES⊥ .
P

q

det((u⊤ u)S,S ), ES = span{vi : i ∈ S},

S

Proof of Theorem 1.2. Let H ⊂ Rn be an m-dimensional subspace with orthogonal projector
P
√
PH , wi = PH ei , ci = ∥wi ∥22 ∈ [0, 1], and ui = wi / ci (for ci > 0), so i:ci >0 ci ui u⊤
i = Im
P
P
and
ci = m. For K = Bpn = {s ∈ Rn : ni=1 |si |p ≤ 1}, its projection πH (Bpn ) has gauge
P
P
∥z∥pπH (B n ) = inf{ |si |p : z = si wi }, and
p

Z

Γ 1 + m/p Volm πH (Bpn ) =


where setting si =

√


Rm

p

p/2−1 

ci ti gives fi (t) = exp −|t|p ci

Rm

sup
P

z=

fi (ti )ci dz,

Y

ci ti ui i:ci >0

. Evaluating the 1D integral gives
1

Z

Z

exp −∥z∥pπH (B n ) dz =

fi (t) dt = 2Γ(1 + 1/p) cip

− 12

.

R

By Barthe’s Reverse Brascamp–Lieb inequality [3, Theorem 1],

Volm πH (Bpn )

(2Γ(1 + 1/p))m Y ci p1 − 12
c
≥
Γ(1 + m/p) i:c >0 i


=

Volm (Bpm )

If 1 ≤ p ≤ 2, then p1 − 12 ≥ 0; since c 7→ c ln c is convex on [0, 1] and
inequality gives

ci

≥ (m/n)

m( p1 − 12 )

ci
ci

1
− 12
p


.

(9)

i:ci >0

i

Q ci ( p1 − 12 )

Y

i=1 ci = m, Jensen’s

Pn

. If p ≥ 2, then p1 − 12 ≤ 0 and 0 < ci ≤ 1, so every

ci ( 1 − 1 )

factor satisfies ci p 2 ≥ 1. This establishes (4).
Now normalize rn so that Voln (rn Bpn )1/n → c > 0: by Stirling’s formula, Voln (Bpn )1/n ∼
c
2Γ(1 + 1/p) (pe/n)1/p , so rn ∼ 2Γ(1+1/p)
(n/(pe))1/p . For m = ⌊αn⌋, combining Szász’s bound
P
n
|S|=k Volk (PS ) ≥ k with (4) gives for 1 ≤ p ≤ 2:
rn · Volm (Bpm )1/m


m
n

1−1
p

2


∼ c

n
m

1/p 

m
n

1−1
p

2

= c α−1/2 ,

independent of p ∈ [1, 2]. Hence the n-th root of the k-th term approaches α−α (1 −
√
α
α)−(1−α) (c/ α)α . Maximizing cα /(1 + c) over c > 0 gives c = 1−α
and value αα (1 − α)1−α , which
cancels the binomial entropy α−α (1 − α)−(1−α) identically, leaving
√
α−α (1 − α)−(1−α) (c/ α)α
sup
= sup α−α/2 = e1/(2e) ,
1+c
α∈(0,1), c>0
α∈(0,1)
1
uniquely attained at α = 1/e and c = e−1
≈ 0.581977. For p ≥ 2, the same cancellation yields
−α/p
1/(pe)
supα∈(0,1) α
=e
.

Remark 2.1 (H4 /2 Saturation and Dimension-4 Excess). For n = 4 and u = H4 /2, exact
mixed-volume computation gives Vol4 ((H4 /2)B1 + rB14 ) = 1 + 4r + 6r2 + 4r3 + 23 r4 , which saturates
√
Barthe’s single-subspace bound at m ∈ {0, 1, 2, 4} yet strictly exceeds it by the ratio 2/ 3 at
m = 3 (C08).
5


3

Gibbs-Tilted Barthe Stability and Schur-Complement DPP
Bound

We now give a completely self-contained proof of Theorem 1.3, requiring no black-box optimal
transport regularity theorem.

3.1

Step 1: Strictly Convex Potential Diffeomorphism and Exact DPP Representation

Let H ⊂ Rn be an m-dimensional subspace with orthogonal projector P = PH , wi = P ei ,
√
ci = Pii = ∥wi ∥22 , and active index set A = {i ∈ [n] : ci > 0} with unit vectors ui = wi / ci
P
satisfying i∈A ci ui u⊤
i = Im .
Ry
2
−1/2
Let ϕ(y) = (2π)
e−y /2 and Φ(y) = −∞
ϕ(t) dt be the standard Gaussian density and CDF,
and let r(y) := ϕ(y)/(1 − Φ(y)) (y ≥ 0) be the inverse Mills ratio. Define the odd map T0 : R → R
by


T0 (y) := sgn(y) − ln 2(1 − Φ(|y|)) .
1 −|t|
Then T0 pushes the standard Gaussian ϕ(y) dy forward to the standard
dt:
p Laplace density 2 e
1
′
specifically, T0 (0) = 0, T0 ∈ C (R) with T0 (y) = r(|y|) ≥ r(0) = 2/π > 0 everywhere, and
1 −|T0 (y)| ′
T0 (y) = ϕ(y) for all y ∈ R.
2e
Define the potential ΦH : Rm → R and its gradient Θ = ∇ΦH : Rm → Rm by

ΦH (x) :=

X 3/2 Z ⟨ui ,x⟩

ci

0

i∈A

T0 (t) dt,

Θ(x) =

X 3/2

X

i∈A

i∈A

ci T0 (⟨ui , x⟩) ui =

ci T0 (⟨ui , x⟩) wi .

Its Jacobian is
DΘ(x) = D ΦH (x) =
2

X 3/2

ci


r |⟨ui , x⟩|

ui u⊤
i

r

⪰

i∈A

2 X 3/2
c ui u⊤
i ≻ 0
π i∈A i

everywhere on Rm . Hence ΦH is strictly convex on Rm , so Θ = ∇ΦH is globally injective and a
C 1 -diffeomorphism onto its open image Θ(Rm ) ⊆ Rm .
Applying the change of variables z = Θ(x) to the exact gauge integral m! Volm (πH (B1n )) =
R
P
−∥z∥πH (B n )
1 dz, and using the representation Θ(x) =
i∈A (ci T0 (⟨ui , x⟩))wi to bound
Rm e
P
∥Θ(x)∥πH (B1n ) ≤ i∈A ci |T0 (⟨ui , x⟩)|, we obtain
−∥Θ(x)∥πH (B n )

e

1

≥

Y

e−|T0 (⟨ui ,x⟩)|

ci

=

i∈A

Y  2 ϕ(⟨ui , x⟩) ci
i∈A

r(|⟨ui , x⟩|)
!

= 2 γm (x) exp −
m

X

ci ψ(⟨ui , x⟩) ,

i∈A
2

where γm (x) = (2π)−m/2 e−∥x∥2 /2 follows from i∈A ci = m and i∈A ci ⟨ui , x⟩2 = ∥x∥22 , and
ψ(y) := ln r(|y|). Expanding det(DΘ(x)) by the Cauchy–Binet formula gives
det DΘ(x) =


P

X 

det(UI )

2

Y

ci

P

 Y

i∈I

|I|=m

|

{z

1/2
ci

i∈I


!

exp

X

ψ(⟨ui , x⟩) ,

i∈I

}

=det(PI×I )=:pH (I)

where |I|=m pH (I) = det( ci ui u⊤
i ) = det(Im ) = 1, so pH is the exact projection determinantal
point process (DPP) with marginal kernel P [11]. Multiplying and integrating over Rm yields, by
Tonelli’s theorem,
P

P

m!
1X
n 
Vol
π
(B
)
≥
E
exp
ln ci
m
H
I∼p
1
H
2m
2 i∈I
"

6

!

#

Ex∼γm exp Y (I, x)


,

(10)


where Y (I, x) := i∈I ψ(⟨ui , x⟩) − i∈A ci ψ(⟨ui , x⟩).

m
For each I ∈ [n]
m and any covariance matrix ΣI ≻ 0 on R , Gibbs’ variational inequality
dνI
with νI = N (0, ΣI )) gives
(Jensen’s inequality applied to dγ
m
P

P

ln Ex∼γm exp(Y (I, x)) ≥ Ex∼νI [Y (I, x)] − DKL (νI ∥ γm ).


Under x ∼ N (0, ΣI ), each projection satisfies ⟨ui , x⟩ ∼ N (0, u⊤
i ΣI ui ), hence Ex∼νI [ψ(⟨ui , x⟩)] =
F (u⊤
Σ
).
Finally,
applying
Jensen’s
inequality
to
E
[exp(.
. . )] in (10) and using the DPP
u
i
I∼p
I
i
H
1-point marginal PI∼pH (i ∈ I) = Pii = ci yields
"

EI∼pH

1X
ln ci
2 i∈I

#

1X
m
m
=
ci ln ci =
ln
2 i∈A
2
n


+ D1 (P ),

proving Part 1 of Theorem 1.3.

3.2

Step 2: Elementary Calculus of r(y) and F (s) (Certified in Exact Q)

Lemma 3.1 (Riccati Bounds, Concavity of F , and Exact Integral Representations). For all y ≥ 0
and all s > 0:
1. The inverse Mills ratio satisfies r′ (y) = r(y)(r(y) − y) and the elementary bounds
Q2 (y) :=

y+

y2 + 2
y + y2 + 4
< r(y) <
=: Q4 (y),
2
2

p

p

hence 0 < r′ (y) < 1 and ψ ′ (y) = r(y) − y > 0, ψ ′′ (y) = r′ (y) − 1 < 0.
q R
√
2
2. The function F (s) = π2 0∞ ln r( s z) e−z /2 dz is strictly increasing and strictly concave on
(0, ∞), with exact derivatives
Z
√
√  2
1
2 ∞
√
F (s) =
z r( s z) − s z e−z /2 dz,
2 s π 0
r Z
√
2 ∞
1
2
′′
z B( s z) e−z /2 dz,
−F (s) =
3/2
π 0
4s
r

′

(11)

where B(y) := r(y) 1 − y(r(y) − y) > 0.


3

5

y
y
3
3. For all y ≥ 3, repeated integration by parts gives y4 −y
2 +3 < r(y) < y 2 −1 and hence B(y) < y .

Proof. (1) Differentiating r(y) = e−y /2 / y∞ e−t /2 dt gives r′ (y) = r(y)(r(y) − y). For any c > 0,
p
p
Qc (y) = 12 (y + y 2 + c) satisfies Qc (y)(Qc (y) − y) = c/4 and Q′c (y) = 12 (1 + y/ y 2 + c) ∈ [1/2, 1).
R
2
2
1
Consider the Mills-ratio difference gc (y) := r(y)
− Qc1(y) = ey /2 y∞ e−t /2 dt − Qc1(y) . Differentiating
yields
2

2

R

Q′ (y)
y
−1+ c 2
Qc (y)
Qc (y)
Q′c (y) − Qc (y)(Qc (y) − y)
Q′c (y) − c/4
= y gc (y) +
=
y
g
(y)
+
.
c
Qc (y)2
Qc (y)2

gc′ (y) = y gc (y) +

2

2

2

′

d
Multiplying by the integrating factor e−y /2 gives dy
e−y /2 gc (y) = e−y /2 QcQ(y)−c/4
. Since
2
c (y)


e−y /2 gc (y) = y∞ e−t /2 dt − e−y /2 /Qc (y) → 0 as y → ∞, integrating from y to ∞ produces the
exact identity


Z ∞
1
1
c/4 − Q′c (t)
2
−y 2 /2
e
−
=
e−t /2
dt.
(12)
r(y) Qc (y)
Qc (t)2
y
2

R

2

2

7


√
At c = 4, c/4 − Q′4 (t) = 1 − 12 (1 + t/ t2 + 4) > 0 for every t ≥ 0, so (12) gives 1/r(y) > 1/Q4 (y),
i.e. r(y) < Q4 (y) and hence r′ (y) = r(y)(r(y)−y) < Q4 (y)(Q4 (y)−y) = 1. At c = 2, c/4−Q′2 (t) =
− 2√tt2 +2 < 0 for every t > 0, so (12) gives 1/r(y) < 1/Q2 (y), i.e. r(y) > Q2 (y) (cf. [5, 10]). Hence
ψ ′ (y) = r(y) − y > 0 and ψ ′′√(y) = r′ (y) − 1 < 0 on √
[0, ∞).√
√
√
′ (t) = ψ ′ ( t)/(2 t) > 0 and g ′′ (t) = ( t ψ ′′ ( t) −
(2)
Setting
g(t)
:=
ψ(
t)
gives
g
√
ψ ′ ( t))/(4t3/2 ) < 0 pointwise on (0, ∞). Substituting ψ ′ (y) = r(y) − y and ψ ′′ (y) = r(y)(r(y) −
y) − 1 gives
ψ ′ (y) − y ψ ′′ (y) = (r(y) − y) + y 1 − r(y)(r(y) − y) = r(y) 1 − y(r(y) − y) = B(y),


and differentiating F (s) = E[g(sZ 2 )] under the integralRsign yields (11).
2
2
(3) Repeated integration by parts on M (y) = ey /2 y∞ e−t /2 dt yields the classic alternating
3

bounds y1 − y13 < M (y) < y1 − y13 + y35 for all y > 0 [7]. Inverting for y ≥ 3 gives r(y) < y2y−1 and
5

2

y
2y +3
r(y) > y4 −y
2 +3 , hence 1 − y(r(y) − y) < y 4 −y 2 +3 and

y 3 (2y 2 + 3)
3
<
⇐⇒ y 4 (2y 2 + 3) < 3(y 2 − 1)(y 4 − y 2 + 3),
2
4
2
(y − 1)(y − y + 3)
y

B(y) <

which expands to y 6 − 9y 4 + 12y 2 − 9 = y 4 (y 2 − 9) + 3(4y 2 − 3) > 0 for all y ≥ 3.
Using Lemma 3.1 together with the exact monotonicity of r(y) (strictly increasing since
> 0) and r(y) − y (strictly decreasing since (r(y) − y)′ = r′ (y) − 1 < 0), we obtain
guaranteed rational enclosures for F ′ (1) and Ksec by monotone cell integration. Specifically, at
every grid node y ≥ 0, we compute exact rational enclosures [rlo (y), rhi (y)] ∋ r(y) purely in Q:
R
P
2
(−1)k y 2k+1
for y ≤ 7/2 by evaluating the strictly alternating series 0y e−t /2 dt = 31
k=0 2k k!(2k+1) (with exact
r′ (y)

Leibniz remainder) and subtracting from π/2 (via Machin’s formula); and for y > 7/2 via the
P
P
(−1)k (2k−1)!!
(−1)k (2k−1)!!
exact alternating integration-by-parts bounds 2m−1
< M (y) < 2m
.
k=0
k=0
y 2k+1
y 2k+1
p

2

2

Integrating ze−z /2 analytically on each cell [aj , bj ] ( abjj ze−z /2 dz = e−aj /2 − e−bj /2 , enclosed via
alternating Taylor series of e−q ) gives:
2

R

2

• On 250 subintervals of [0, 5], dropping the positive tail [5, ∞) gives F ′ (1) ≥ 12
 −a2 /2
j

bj e

−e

−b2j /2 

q P
249
2
π

j=0 rlo (bj )−

≥ 0.19806977.

, bj ] ⊂ [0,√5] monotonicity
of r
• For −F ′′ (t) at any t ∈ [slo , shi ] =√[29/40, 21/10],
√ cell [aj√
√ on each

and y 7→ 1 − y(r(y) − y) gives B( t z) ≤ rhi ( t bj ) 1 − t aj (rlo√
( t bj ) −p t bj ) (since r(y) − y
decreases
while
y
increases),
and
on
[5,
∞)
Lemma
3.1(3)
gives
t z ≥ 5 29/40 > 3 and hence
√
R∞
3 −25/2
3 R ∞ −z 2 /2
−z 2 /2 dz ≤ √
√
zB(
t
z)e
e
dz
≤
e
.
Evaluating
this exact upper bound on
5
t 5
5 t
10 subintervals of [slo , 1] and 10 subintervals of [1, shi ] in our zero-float verifier (C01) yields
29 21
,
,
40 10
(13)
with Ksec ≤ 0.18064223 < 18065
.
Indeed,
by
Taylor’s
theorem
with
integral
remainder,
for
any
105
′′
s ∈ [slo , 1) and any non-increasing piecewise-constant upper bound kL (t) ≥ −F (t) on [slo , 1],
substituting t = 1 − (1 − s)w (w ∈ [0, 1]) gives
F ′ (1) ≥ 0.19806977 >

′

19806
,
105

F (1) + F (1)(s − 1) − F (s) =

F (s) ≥ F (1) + F ′ (1)(s − 1) −

Ksec
(s − 1)2
2


∀s ∈

1

(1 − s)2
(t − s) −F (t) dt ≤
·2
(1 − w) kL 1 − (1 − s)w dw.
2
s
0

Z 1

′′


Z

Since kL is non-increasing, 1 − s 7→ kL (1 − (1 − s)w) is non-decreasing for every w ∈ [0, 1],
so the weighted integral is maximized over s ∈ [slo , 1) at s = slo (where it evaluates in exact
Q to ≤ 0.18064223). Symmetrically, for s ∈ (1, shi ] and any non-increasing
step upper bound
R
kR (t) ≥ −F ′′ (t) on [1, shi ], substituting t = 1 + (s − 1)w gives 2 01 (1 − w)kR (1 + (s − 1)w) dw ≤
kR (1) < 0.15 < Ksec for all s ∈ (1, shi ]. Hence (13) holds uniformly on the entire interval
[29/40, 21/10].
8


3.3

Step 3: Spectral Gibbs Tilt, 4-Endpoint Linearization, and SchurComplement DPP Bound

m
⊤
⊤
Fix γ = 4 and τ = 11/10. For any basis I ∈ [n]
i∈I ui ui =
r=1 λr er er be its
m , let MI =
Pm
eigendecomposition (with λr ≥ 0 and r=1 λr = m). Define the bounded symmetric tilt matrix


BI :=

m
X

ϕ(λr ) er e⊤
r ,

ϕ(λ) :=

r=1

P

P

λ−1
1
∈ − ,1 ,
λ+γ
γ


and set ΣI := Im + τ BI . Every eigenvalue of ΣI lies in [1 − τ /γ, 1 + τ ] = [29/40, 21/10] ⊂ (0, ∞),
so si := u⊤
i ΣI ui ∈ [29/40, 21/10] for every unit vector ui .
Proof of Theorem 1.3 (Part 2). By global concavity of F (Lemma 3.1), F (si ) ≤ F (1)+F ′ (1)(si −1)
for all i ∈ A, so
−

X

ci F (si ) ≥ −mF (1) − τ F ′ (1)

i∈A

X

′
ci (u⊤
i BI ui ) = −mF (1) − τ F (1) Tr(BI ).

i∈A

2
⊤ 2
For i ∈ I, applying (13) and Cauchy–Schwarz (u⊤
i BI ui ) ≤ ui BI ui gives

X

F (si ) ≥ mF (1) + τ F ′ (1) Tr(MI BI ) −

i∈I

Combining with DKL (N (0, ΣI ) ∥ N (0, Im )) = 12
m
X

Ksec 2
τ Tr(MI BI2 ).
2

r=1 τ ϕ(λr ) − ln(1 + τ ϕ(λr ))

Pm


yields


(λr − 1)2 Ksec 2
1
GGibbs (I, H) ≥
τ F (1)
−
τ λr ϕ(λr )2 − τ ϕ(λr ) − ln(1 + τ ϕ(λr )) . (14)
λr + γ
2
2
r=1
"

#

′

2

λ−1
To prove the bracket in (14) is ≥ c⋆ (λ−1)
λ+γ for all λ ≥ 0, substitute u = ϕ(λ) = λ+γ ∈ [−1/γ, 1),
2

2

(λ−1)
(1+γ)u
2
so λ = 1+γu
1−u and λ+γ =
1−u . Dividing by u > 0 and multiplying by (1 − u) > 0:

• For u ∈ [0, 1), ln(1 + τ u) ≥ τ u − 12 τ 2 u2 , leaving the linear condition (τ F ′ (1) − c⋆ )(1 + γ) ≥
Ksec 2
τ2
2 τ (1 + γu) + 4 (1 − u), verified identically at the two endpoints u = 0, 1.
• For u ∈ [−1/γ, 0], writing x = −τ u ∈ [0, τ /γ] and using that (−x−ln(1−x))/x2 =

P

k≥2 x

k−2 /k

u)
max )
is strictly increasing gives τ u−ln(1+τ
≤ C2kl τ 2 with Ckl = −xmax −ln(1−x
≤ 0.622659, leaving
2u2
x2max
a second linear condition verified at u = −1/γ, 0.

Exact-Q certificate C02 confirms c⋆ ≥ 0.10858819 (and Lean theorems gibbs_linear_pos_branch,
gibbs_linear_neg_branch certify c⋆ ≥ 10855/105 across all u). Thus
GGibbs (I, H) ≥ c⋆

m
X
(λr − 1)2
r=1

λr + γ

.

(15)

Next, let KI = UI⊤ UI ∈ Rm×m be the Gram matrix of {ui : i ∈ I}, which shares the exact
eigenvalues λ1 , . . . , λm of MI and has all diagonal entries (KI )ii = 1. By the algebraic identity
(λ−1)2
(1+γ)2
λ+γ = (λ + γ) − 2(1 + γ) + λ+γ , we have
m
X
(λr − 1)2
r=1

λr + γ

= (1 + γ)2 Tr (KI + γIm )−1 − (1 + γ)m.


Fix cmin ∈ (0, α), let G = {i ∈ [n] : ci ≥ cmin }, and set IG = I ∩ G of size mG = |IG |. Since
X := KI + γIm ≻ 0 has diagonal entries Xii = 1 + γ, the block Schur complement formula

9


−1
−1
(X −1 )AA = (XAA − XAB XBB
XBA )−1 ⪰ XAA
gives both (X −1 )IG ,IG ⪰ (KIG + γImG )−1 and
(X −1 )ii ≥ 1/(1 + γ) for every i ∈ I \ IG . Hence
m
X
(λr − 1)2
r=1

λr + γ


≥ (1 + γ)2 Tr (KIG + γImG )−1 +


m − mG
− (1 + γ)m
1+γ


mG
X
(µr − 1)2

= (1 + γ)2 Tr (KIG + γImG )−1 − (1 + γ)mG =


r=1

µr + γ

,

where µ1 , . . . , µmG are the eigenvalues of KIG . Because KIG has the same nonzero eigenvalues as
X

ui u⊤
i =

i∈IG

X wi w ⊤
i

ci

i∈IG

n
1 X

⪯

cmin i=1

wi wi⊤ =

1

Im ,

cmin

2

cmin
2
every eigenvalue satisfies µr ≤ 1/cmin , so (µµrr−1)
+γ ≥ 1+γcmin (µr − 1) . Summing over r and using
PmG
P
2
2
2
i̸=j∈IG ⟨ui , uj ⟩ gives the deterministic basiswise bound
r=1 (µr − 1) = ∥KIG − ImG ∥F =

GGibbs (I, H) ≥ c⋆

cmin
1 + γcmin

X

⟨ui , uj ⟩2 .

i̸=j
i,j∈I∩G

Finally, taking EI∼pH and applying the exact two-point correlation of the projection DPP,
Pii Pij
PI∼pH (i, j ∈ I) = det
Pji Pjj

!

= ci cj − Pij2 = ci cj 1 − ⟨ui , uj ⟩2 ,


P2 

gives PI∼pH (i, j ∈ I) ⟨ui , uj ⟩2 = Pij2 1 − ciij
cj , proving (6).

4

The Orthogonal Projection Dichotomy

We next convert Theorem 1.3 into a uniform lower bound over all orthogonal positions Q ∈ O(n)
(Theorem 1.4), and simultaneously extract the exact structural bounds that will feed into the
full-SLn (R) proof.
Lemma 4.1 (Pointwise Projector Floor). Let P be any rank-m orthogonal projector on Rn with
αn = m/n ∈ (0, 1), and let cmin ∈ (0, αn ). Set
−αn ln αn − (1 + ln αn )(1 − αn )
,
(1 − αn )2
cmin
β1 (αn , cmin ) :=
,
cmin ln cmin − αn ln αn − (1 + ln αn )(cmin − αn )
A(αn ) :=

cmin
and g0 := c⋆ 1+γc
. Then identically for every finite n:
min
n
A(αn ) X
(Pii − αn )2 ,
2 i=1

(16)

Pii ≤ 2 β1 (αn , cmin ) D1 (P ),

(17)

D1 (P ) ≥
X
i:Pii <cmin



1 + g0 MD1 (αn ) D1 (P ) + D2 (P ) ≥ g0 n αn (1 − αn ) −


where

1 X
c2min i̸=j



Pij4  ,

(18)

2
+ 4 β1 (αn , cmin ).
(19)
A(αn )
As αn = ⌊n/e⌋/n → α = 1/e, these continuous constants satisfy A(αn ) = A(1/e) + O(1/n)
e
with A(1/e) = (e−1)
2 ≈ 0.92067359, and β1 (αn , cmin ) = β1 (cmin ) + O(1/n) with β1 (cmin ) =
cmin
cmin ln cmin +1/e .
MD1 (αn ) :=

10


Proof. Define gαn (c) := c ln c − αn ln αn − (1 + ln αn )(c − αn ) on [0, 1], so gαn (αn ) = gα′ n (αn ) = 0,
P
P
gα′′ n (c) = 1/c is strictly decreasing on (0, 1], and ni=1 (Pii − αn ) = 0 gives D1 (P ) = 12 ni=1 gαn (Pii )
identically. By Cauchy’s mean value theorem, c 7→ gαn (c)/(c − αn )2 is strictly decreasing on
(0, 1], attaining its global minimum at c = 1: gαn (1)/(1 − αn )2 = A(αn ), proving (16). Likewise,
(gαn (c)/c)′ = c−2 cgα′ n (c) − gαn (c) = c−2 (c − αn ) < 0 on (0, αn ), so c 7→ gαn (c)/c is strictly
decreasing on (0, cmin ] ⊂ (0, αn ); hence c ≤ β1 (αn , cmin )gαn (c) for all c ∈ [0, cmin ], proving (17).
P
For (18), let B = {i : Pii < cmin } and G = [n] \ B. Since P 2 = P , nj=1 Pij2 = Pii for every i, so
X

Pij2
1−
Pii Pjj

Pij2

i̸=j∈G

!

≥

X

Pij2 −

i̸=j∈G

≥
=

X
i̸=j
n
X

Pij2 − 2

1
P4
2
cmin i̸=j ij
X

n
XX

Pij2 −

i∈B j=1

Pii (1 − Pii ) − 2

i=1

X

1
P4
2
cmin i̸=j ij

Pii −

i∈B

Using the exact identity ni=1 Pii (1−Pii ) = nαn (1−αn )−
and (6), moving the D1 (P ) terms to the left yields (18).
P

X

1
P4.
2
cmin i̸=j ij

i=1 (Pii −αn )

Pn

X

2 together with (16), (17),

Lemma 4.2 (Exact Hypergeometric Moments and PSD Doubly-Stochastic Bound). Let Q ∈ O(n),
let T ⊂ [n] be a uniformly random subset of size m (αn = m/n, 4 ≤ m ≤ n − 4), and let
Pn
4
PT = QT Q⊤
i,s=1 Qis and
T be the orthogonal projector onto span{Qes : s ∈ T }. Set S4 (Q) :=
s4 (Q) := S4 (Q)/n ∈ [1/n, 1]. Then:
n
X

E|T |=m (PT )ii − αn


2

=

i=1

X


n
αn (1 − αn ) S4 (Q) − 1 ,
n−1

E|T |=m (PT )4ij = C4,1 (n, m)


n
XX

(20)

Q4is Q4js + C4,2 (n, m)

i̸=j s=1

i̸=j

X

Mij2 ,

(21)

i̸=j

m−ℓ
where Mij := ns=1 Q2is Q2js , pr := r−1
ℓ=0 n−ℓ , C4,1 (n, m) = p1 − 7p2 + 12p3 − 6p4 , and C4,2 (n, m) =
3(p2 − 2p3 + p4 ). Moreover, the matrix M = (Q ◦ Q)(Q ◦ Q)⊤ is nonnegative, doubly stochastic,
and positive semidefinite, satisfying

P

Q

X

Mij2 ≤

n
X

Mij2 ≤

i,j=1

i̸=j

n
X

Mii = S4 (Q).

(22)

i=1

As n → ∞ with αn → α = 1/e, C4,1 (n, m) → α(1 − α)(1 − 6α(1 − α)) < 0 and C4,2 (n, m) →
3α2 (1 − α)2 , hence for all sufficiently large n:


1X
E|T |=m (PT )4ij ≤ 3α2 (1 − α)2 + o(1) s4 (Q).
n i̸=j

(23)

n
Proof. Let ξs = 1s∈T , so (PT )ij = ns=1 ξs Qis Qjs . For any a ∈ Rn , Var( ξs as ) = n−1
αn (1 −
P
P
P 2
1
2
2
αn )( as − n ( as ) ). Setting as = Qis ( as = 1) and summing over i gives (20).
P
For i ̸= j, let as := Qis Qjs , so s1 := ns=1 as = 0 by orthogonality of rows i and j of Q, and
P
P
P
set s2 := ns=1 a2s = Mij and S4 := ns=1 a4s . Grouping the expansion of ( ns=1 ξs as )4 by index
multiplicity (using ξsr = ξs and E[ξs1 · · · ξsr ] = pr for distinct s1 , . . . , sr ) gives

P

E|T |=m

" n
X

ξs as

4

P

#

= p1 S4 + 4p2 S3,1 + 3p2 S2,2 + 6p3 S2,1,1 + p4 S1,1,1,1 ,

s=1

11

(24)


where the ordered distinct-index sums reduce algebraically under s1 = 0 as follows:
S3,1 :=

X

S2,2 :=

X

a3s at =

X


a3s s1 − S4 = −S4 ,

s

s̸=t

a2s a2t

=

X

a2s at au =

s22 − S4 ,

s̸=t

S2,1,1 :=

s,t,u dist.

S1,1,1,1 :=

X

a2s at s1 − as − at


= −S3,1 − S2,2 = −s22 + 2S4 ,

s̸=t

as at au av = s41 − S4 − 4S3,1 − 3S2,2 − 6S2,1,1 = 3s22 − 6S4 .

X
s,t,u,v dist.

Substituting these four exact identities into (24) yields
E|T |=m (PT )4ij


= p1 − 7p2 + 12p3 − 6p4

n
X

Q4is Q4js + 3 p2 − 2p3 + p4 Mij2 ,


s=1

and summing over i ̸= j establishes (21) identically for every finite n ≥ 8 and 4 ≤ m ≤ n − 4.
P
P
P
For (22), M = (Q ◦ Q)(Q ◦ Q)⊤ ⪰ 0 has Mij ≥ 0, j Mij = s Q2is ( j Q2jsp
) = 1, and
P
M
=
1.
Positive
semidefiniteness
of
every
2
×
2
principal
submatrix
gives
M
≤
Mii Mjj ≤
ij
ij
i
1
(M
+
M
).
Multiplying
by
M
≥
0
and
summing
over
all
i,
j
gives
ii
jj
ij
2
X
i,j

Mij2

n
X
X
X
1X
1X
Mii = S4 (Q)
≤
Mii
Mij +
Mjj
Mij =
2 i
2 j
i=1
j
i

| {z }

| {z }

=1

=1

(formalized in Lean as psd_entry_bound and sumList_le). Finally, at α = 1/e, 6α(1 − α) ≈
1.395265 > 1 (C05 and Lean hypergeom_c41_neg), so C4,1 (n, m) < 0 for all large n, and dropping
the non-positive C4,1 term gives (23).
Proof of Theorem 1.4. For Q ∈ O(n) and k = n − m, every PS has Volk (PS ) = 1 and ES⊥ =
span{Qes : s ∈ S c }. Retaining the single k-th term of (3) with m = ⌊n/e⌋, applying Theorem 1.3
and Jensen’s inequality over the uniform average on |T | = m gives
ln


Voln (Q(B1 ) + rn B1n )1/n
1
1
≥
+ E|T |=m D1 (PT ) + D2 (PT ) − o(1).
n
1/n
2e n
1 + Voln (rn B1 )

Let ∆ := n1 E[D1 (PT ) + D2 (PT )]. By Lemmas 4.1 and 4.2 (setting cmin = 23/100, κ = 3α(1 − α),
−1
and scaleO
3 = (1/g0 + MD1 ) ),
∆ ≥

A(α)
α(1 − α) s4 (Q) − o(1)
2

and


∆ ≥ scaleO
3 α(1 − α) 1 −

κ
c2min


s4 (Q) − o(1).

Eliminating s4 (Q) ≥ 0 between these two inequalities yields ∆ ≥ ∆orth − o(1), where exact-Q
1
certificate C07 verifies ∆orth ≥ 0.00167886 and exp( 2e
+∆orth ) ≥ 1.20396295 > 12039
10000 (Figure 2).

5

Full-SLn (R) Proof: Compound Schur–Horn, Darroch, and Additive Perturbation

Let u ∈ SLn (R) be arbitrary, with singular value decomposition u = V ΣW ⊤ (V, W ∈ O(n),
Q
Σ = diag(σ1 , . . . , σn ), σi > 0, ni=1 σi = 1) and polar orthogonal factor Q := V W ⊤ ∈ O(n). Fix
m = ⌊n/e⌋, k = n − m, αn = m/n → α = 1/e, and rn = c0 n/(2e) with c0 = 1/(e − 1).

12


(a) Conservation Seesaw Across Hk Blocks (α = 3/8)

4.0

Diagonal entropy: A(2α) α(1 − α)s4
Gibbs--DPP floor: A3O − B3Os4
Certified envelope max(D1, D1 + D2)
Δorth ≥ 1.678 × 10−3
O
⇒ C70 > 1.20396

3.5

Exponential gain Δ × 103

Per-dimension invariant value

0.20

(b) Exact Orthogonal Minimax Saddle (Theorem 1.3)

0.15
Leverage entropy [D1(PT)]/n
DPP non-orthogonality [Φ(PT)]/n

0.10
0.05

3.0
2.5
2.0
1.5
1.0
0.5

0.00
In

H2

H4

H8

H16

H32

0.0
0.00

Haar O(64)

H64

0.01

0.02

0.03

0.04

0.05

Normalized fourth-power coherence s4(Q) = 1n ∑Qis4
,

i s

Figure 2: (a) Empirical conservation seesaw between leverage-score entropy E[D1 ]/n and DPP
non-orthogonality E[Φ]/n across Hadamard block positions Hk and Haar O(64) at α = 3/8. (b)
Certified orthogonal minimax saddle of Theorem 1.4 as a function of s4 (Q), yielding ∆orth ≥
O > 1.20396.
1.678 × 10−3 and C70

5.1

Branch 1: Compound-Matrix Schur–Horn and Darroch Singular-Value
Excess

Lemma 5.1 (Compound Schur–Horn / Karamata + Darroch Mode Lower Bound). For every
u = V ΣW ⊤ ∈ SLn (R) and every k ∈ {1, . . . , n − 1}, let t∗ > 0 be the unique solution to
Pn
t∗ σi
i=1 1+t∗ σi = k, let t0 := k/m = (1 − αn )/αn , and define the rescaled log-singular values

yi := ln (t∗ /t0 ) σi and convex excess
Esv (Σ) :=

n
1X
hα (yi ) ≥ 0,
n i=1 n

hα (y) := ln α + (1 − α)ey − (1 − α)y.

(25)


1
exp nH(αn ) + nEsv (Σ) ,
n+1

(26)


Then
X

Volk (PS ) ≥ ek (σ1 , . . . , σn ) ≥

|S|=k

where H(α) = −α ln α − (1 − α) ln(1 − α). Consequently, combining (26) with baseline Barthe (4)
(p = 1) gives


Voln (u(B1 ) + rn B1n )1/n
1
ln n
ln
≥
+ Esv (Σ) − O
.
(27)
2e
n
1 + Voln (rn B1n )1/n
Proof.
Let G = u⊤ u = W Σ2 W ⊤ , and consider its k-th compound matrix Ck (G) = Λk (G) of size
Q
n
n
2
2
i∈S σi . By
k × k . Its diagonal entries are det(GS,S ) = Volk (PS ) , while its eigenvalues are
the Schur–Horn
theorem [17, 8], the diagonal vector is majorized by the eigenvalue vector; since
√
P
P
Q
t 7→ t is concave on [0, ∞), Karamata’s inequality [9] gives |S|=k Volk (PS ) ≥ |S|=k i∈S σi =
ek (σ1 , . . . , σn ).
P
t∗ σi 
For the second inequality in (26), let Y = ni=1 Zi where Zi ∼ Bernoulli 1+t
are indepen∗ σi
Qn
k
dent, so E[Y ] = k and P(Y = k) = ek (σ) t∗ / i=1 (1 + t∗ σi ). By Darroch’s theorem [6], the mode
1
of a Poisson–binomial distribution with integer mean k equals k, so P(Y = k) ≥ n+1
. Using
Pn
P
y
i (so
ln
σ
=
0
and
substituting
t
σ
=
t
e
y
=
n
ln(t
/t
)
and
1
+
t
=
1/α
),
i
∗ i
0
i
∗ 0
0
n
i=1
n
X

ln(1 + t∗ σi ) − k ln t∗ = nH(αn ) +

i=1

n h
X

ln αn + (1 − αn )eyi − (1 − αn )yi


i

= nH(αn ) + nEsv (Σ).

i=1
y

α(1−α)e
Notice hα (0) = h′α (0) = 0 and h′′α (y) = (α+(1−α)e
y )2 > 0, so Esv (Σ) ≥ 0. Plugging (26) and
m

baseline Barthe Volm (πE ⊥ (B1n )) ≥ 2m! (m/n)m/2 into (3) yields (27).
S

13


5.2

Branch 2: Additive One-Sided Projector Perturbation and Quartic SOS
Bound

Crucially, for any S ⊂ [n] with |S| = k and complement T = S c (|T | = m), we have ES =
u(span{ej : j ∈ S}) and hence
HT (u) := ES⊥ = (u⊤ )−1 (span{ej : j ∈ T }) = V Σ−1 XT (Rm ),
where XT := (W ⊤ ):,T ∈ Rn×m has orthonormal columns (XT⊤ XT = Im ). Because multiplying Σ
by the positive scalar t∗ /t0 leaves the subspace HT (u) completely invariant, we may replace Σ
by Σ̃ := (t∗ /t0 )Σ = diag(ey1 , . . . , eyn ), so that PHT (u) is the orthogonal projector onto col(V AXT )
with A := diag(e−y1 , . . . , e−yn ), while PHT (Q) is the orthogonal projector onto col(V XT )!
Lemma 5.2 (Additive One-Sided Variational Projector Perturbation). Let PT (u) = PHT (u)
P
and PT (Q) = PHT (Q) , and decompose Esv (Σ) = E+ + E− where E+ := n1 yi >0 hαn (yi ) and
P
E− := n1 yi <0 hαn (yi ). For any cutoffs δ− , δ+ > 0:


1
2
−
+ 2αn Ctrunc
(δ− ) E− + 2αn R+ E+ ,
(28)
E|T |=m ∥PT (u) − PT (Q)∥2F ≤
n
hαn (−δ− )


1
2
+
2
E
+ 2(1 − αn )Ctrunc (δ+ ) E+ + 2(1 − αn )R− E− ,
∥PT (u) − PT (Q)∥F ≤
n |T |=m
hαn (δ+ )
(29)


where
R+ = R− =
2eδ (1 − αn ) + αn eδ
−
Ctrunc
(δ) =
αn (1 − αn )

2
,
αn (1 − αn )
2e
+
Ctrunc
(δ) =


,

δ α

n + (1 − αn )e

αn (1 − αn )

δ

(30)


.

In particular, at (δ− , δ+ ) = (4/5, 3/4) and αn → 1/e,


1
E|T |=m ∥PT (u) − PT (Q)∥2F ≤ Cpert + o(1) Esv (Σ),
n

Cpert ≤ 32.298422.

(31)

Proof. By unitary invariance of the Frobenius norm, drop V and set PQ := XT XT⊤ , HQ := col(XT ),
and Hu := col(AXT ), so ∥PHu − PQ ∥2F = 2Tr((In − PHu )PQ ). Let B− := {i ∈ [n] : yi < −δ− },
and define the subspace V0 := {x ∈ HQ : xi = 0 ∀i ∈ B− } ⊆ HQ . Clearly dim(HQ ∩ V0⊥ ) ≤ |B− |.
Decompose PQ = PV0 + PHQ ∩V ⊥ :
0

1. Since 0 ⪯ In − PHu ⪯ In , Tr((In − PHu )PHQ ∩V ⊥ ) ≤ Tr(PHQ ∩V ⊥ ) ≤ |B− |.
0

0

2. For every x ∈ V0 , since x ∈ HQ and xi = 0 on B− , the variational characterization of orthogonal
projection onto Hu = A(HQ ) gives ∥(In − PHu )x∥22 = minz∈HQ ∥x − Az∥22 ≤ ∥x − Ax∥22 =
P
−yi )2 x2 . Summing over an orthonormal basis of V and using P
0
V0 ⪯ PQ yields
i∈B
/ − (1 − e
i
Tr (In − PHu )PV0


≤

X

(1 − e−yi )2 (PV0 )ii ≤

i∈B
/ −

X

(1 − e−yi )2 (PQ )ii .

i∈B
/ −

Adding (1) and (2) and taking E|T |=m (noting E|T |=m [(PQ )ii ] = αn identically since W ∈ O(n))
gives
X


E|T |=m ∥PT (u) − PT (Q)∥2F ≤ 2|B− | + 2αn
(1 − e−yi )2 .
i∈B
/ −

We now bound each piece by hαn (yi ) with one-line derivative proofs:
−
• For yi < −δ− , hαn (yi ) ≥ hαn (−δ− ), so |B− | ≤ hα nE
(−δ− ) .
n

14


1
1
d
• For y ≥ 0, dy
(1 − e−y )2 = α(1 − α)(ey − 1) α+(1−α)e
hα (y) − α(1−α)
y − e2y
2
e2y ≥ ey ≥ α + (1 − α)ey , proving (1 − e−y )2 ≤ R+ hα (y).


≥ 0 since

1
d
• For y = −z ∈ [−δ− , 0], dz
hα (−z) − C − 1 (δ ) (ez − 1)2 = α(1 − α)(ez − 1) (1−α)+αe
z −


trunc

ez


eδ− ((1−α)+αeδ− )

−

−
≥ 0, proving (1 − e−y )2 ≤ Ctrunc
(δ− )hα (y).

This yields (28). Applying the exact same argument to the orthogonal complement HT (u)⊥ =
col(V A−1 YT ) (using ∥PHu − PQ ∥2F = ∥PHu⊥ − PQ⊥ ∥2F and E[(In − PQ )ii ] = 1 − αn ) yields (29).
Writing E− = qEsv and E+ = (1 − q)Esv (q ∈ [0, 1]), min(RHS of (28), RHS of (29)) is the
minimum of an increasing and a decreasing affine function of q, whose exact maximum occurs at
their intersection q∗ ; certificate C06 certifies Cpert ≤ 32.298422.
Lemma 5.3 (Exact Universal Quartic SOS Perturbation). For every a ∈ [−1/2, 1/2] and every
b ∈ R,
3
a4 ≤ 2b4 + (a − b)2 .
(32)
2
Proof. Set u = 2b and v = 2(a − b), so u + v = 2a ∈ [−1, 1]. Direct algebraic expansion verifies the
exact sum-of-squares identity (C04; Lean sos_quartic_identity_uv, sos_quartic_nonneg_uv):
3
16 2b + (a − b)2 − a4
2


5.3

4


= u2 − 2uv − 2v 2

2

+ 6v 2 (1 − 4a2 ) + v 4 ≥ 0.

Assembly of the Three-Branch Minimax Proof (Theorem 1.5)

Proof of Theorem 1.5. Retaining the k-th term of (3) with m = ⌊n/e⌋, let
∆n := ln

Voln (u(B1 ) + rn B1n )1/n
1
− .
n
1/n
2e
1 + Voln (rn B1 )

We obtain three simultaneous lower bounds on ∆ := ∆n + o(1) (as n → ∞):
1. Branch 1 (Compound Schur–Horn + Darroch): By Lemma 5.1, ∆ ≥ Esv (Σ).
2. Branch 2 (AM–GM + Szász + Gibbs-Tilted Barthe): Writing aS = Volk (PS ) and
bS = exp(D1 (PS c (u)) + D2 (PS c (u))), unweighted AM–GM combined with Szász’s inequality
1/ n
Q
Vol (P ) (k ) ≥ (det(u⊤ u))k/(2n) = 1 gives
|S|=k

k

S

1

X

n
k

1/(n)


|S|=k

aS bS ≥ 

k

Y


exp E|T |=m D1 (PT (u)) + D2 (PT (u))

aS 


.

|S|=k

Hence ∆ ≥ n1 E[D1 (PT (u)) + D2 (PT (u))] ≥ n1 E[D1 (PT (u))].
Decompose the squared Frobenius perturbation into its disjoint diagonal and off-diagonal
parts:


n
X
2
1
εdiag := E|T |=m
PT (u)ii − PT (Q)ii
,
n
i=1

"



X
2
1
εoff := E|T |=m 
PT (u)ij − PT (Q)ij  ,
n
i̸=j

#

so that εdiag + εoff = n1 E[∥PT (u) − PT (Q)∥2F ] ≤ Cpert Esv (Σ) by Lemma 5.2.
Diagonal perturbation (Branch 2a): For any w > 0, (x + y)2 ≤ (1 + w)x2 + (1 + 1/w)y 2
1
implies x2 ≥ 1+w
(x + y)2 − w1 y 2 . Applying this with x = PT (u)ii − αn and y = PT (Q)ii − PT (u)ii
inside (16) and using (20) (noting (S4 (Q) − 1)/n = s4 (Q) − 1/n and A(αn ) = A(α) + O(1/n))
yields
1
∆ ≥ E[D1 (PT (u))] ≥ c1 (w) s4 (Q) − p1 (w) εdiag ,
(33)
n
15


A(α)
where c1 (w) = 2(1+w)
α(1 − α) and p1 (w) = A(α)
2w .
Off-diagonal perturbation (Branch 2b): Every orthogonal projector P (0 ⪯ P ⪯ In )
satisfies Pij2 ≤ min(Pii Pjj , (1 − Pii )(1 − Pjj )) ≤ 14 , so |PT (u)ij | ≤ 12 for all i ̸= j! Applying
Lemma 5.3 entrywise with a = PT (u)ij ∈ [−1/2, 1/2] and b = PT (Q)ij gives









1 X
2 X
3
3
E
PT (u)4ij  ≤ E PT (Q)4ij  + εoff ≤ 2κ α(1 − α) s4 (Q) + εoff + o(1),
n i̸=j
n i̸=j
2
2
by (23) (with κ = 3α(1 − α)). Substituting into (18) and dividing by 1 + g0 MD1 (setting
scale3 = (1/g0 + MD1 )−1 ) gives
∆ ≥ A3 − B3 s4 (Q) − C3 εoff ,

(34)

where
A3 = scale3 α(1 − α),

B3 = scale3

2κ α(1 − α)
,
c2min

C3 = scale3

3
.
2c2min

(35)

Disjoint Elimination: Adding Bc13 times (33) to (34) eliminates s4 (Q) identically:


B3
B3 p1
B3 p 1
1+
∆ ≥ A3 −
εdiag − C3 εoff ≥ A3 − max
, C3 (εdiag + εoff ).
c1
c1
c1


Using εdiag + εoff ≤ Cpert Esv (Σ) ≤ Cpert ∆ (Lean disjoint_diag_offdiag_elimination) yields
∆ ≥

A

.
B3
B3 p 1
1+
+ max
, C3 Cpert
c1
c1
3

(36)

Evaluating (36) at cmin = 3/10 and w = 7/2 in exact-Q certificate C07 (and Lean theorems
cert_exact_Delta_SL_plug_in and cert_headline_full_SLn_exceeds_6011_over_5000) certifies ∆SL ≥ 0.00022262 > 222 × 10−6 and
1
C70 ≥ exp
+ ∆SL
2e


≥ 1.20221100 >

6011
= 1.2022 > e1/(2e) ≈ 1.2019433685.
5000

Remark 5.4 (Uniformity of O( lnnn ) Terms over u ∈ SLn (R)). Every o(1) error term in Theo
rems 1.4 and 1.5 is uniformly O( lnnn ) across all u ∈ SLn (R): (i) Robbins’ Stirling bound on nk /m!
1
and Darroch’s mode factor n+1
depend only on n and contribute O( lnnn ); (ii) the constants A(αn ),
β1 (αn , cmin ), Cpert (αn ), and C4,1 (n, m), C4,2 (n, m) depend solely on αn = ⌊n/e⌋/n = 1/e + O(1/n)
and are completely independent of u (in particular, C4,1 (n, m) < 0 holds deterministically for
all sufficiently large n since 6α(1 − α) > 1.395 > 1); and (iii) the only u-dependent quantity
P
multiplying an O(1/n) coefficient in (20)–(23) is s4 (Q) = n1 i,s Q4is ∈ [1/n, 1], which is universally bounded by 1 for every Q ∈ O(n) (so the finite-n shift (S4 (Q) − 1)/n = s4 (Q) − 1/n and
pr − αnr = O(1/n) are uniformly O(1/n) in u). Because ∆SL ≥ 0.00022262 is strictly positive and
independent of n and u, ([−1/2, 1/2]n , rn B1n ) beats both e1/(2e) and 6011
5000 uniformly over SLn (R)
for all sufficiently large n.

6

Exact-Q Certificates, Lean 4.36.0 Formalization, and Verification Boundary

Table 1 summarizes the certified rational enclosures produced by our AST-audited zero-float
Python verifier src/verify_zero_float.py (C00–C09) and our standalone Init-only Lean 4.36.0
formalization lean/C70RbmBreakthrough.lean.
16


(a) Full-SLn(ℝ) Three-Branch Minimax Portrait
Minimax saddle ΔSL

(b) Exact 4-Endpoint Linearization of c ⋆ ≥ 0.10855
9.2

≥ 2.226 × 10−4

7.6

4

6.8
6.0

3

5.2
2

4.4
3.6

1

Linearized budget & penalty

5

0

0.60

8.4

Guaranteed Δ × 104

Singular-value excess Esv(Σ) × 104

6

0.55
0.50
0.45
0.40

Linear gain budget (τF (1) − c ⋆ )(1 + γ)
Quadratic+KL penalty (u ∈ [0, 1], λ ≥ 1)
Quadratic+KL penalty (u ∈ [−1/4, 0], λ ≤ 1)
0

2.8
0.0

0.5

1.0

1.5

2.0

2.5

3.0

Orthogonal coherence s4(Q) × 102

3.5

4.0

0.35

2.0

−0.2

0.0

0.2

0.4

0.6

0.8

Spectral coordinate u = (λ − 1)/(λ + 4) ∈ [−1/4, 1)

1.0

Figure 3: (a) Three-branch minimax phase portrait of Theorem 1.5 in (s4 (Q), Esv (Σ)), showing
the global floor ∆SL ≥ 2.226 × 10−4 across all u ∈ SLn (R). (b) Exact four-endpoint linearization
certificate (C02) proving c⋆ ≥ 0.10855 for all λ ≥ 0 via u = (λ − 1)/(λ + 4) ∈ [−1/4, 1).
Remark 6.1 (Honest Verification Boundary and Open Directions). The Lean 4.36.0 file
lean/C70RbmBreakthrough.lean compiles cleanly under -DwarningAsError=true with zero
Mathlib dependencies, zero sorryAx, zero native_decide, and zero Classical.choice (all 8
general algebraic/SOS/linearization/elimination theorems use only [propext, Quot.sound],
and all 5 ground arithmetic certificates depend on no axioms at all). The analytic integration,
diffeomorphism, and classical matrix theorems (zonotope mixed volumes, Szász, Schur–Horn,
Karamata, Darroch, and the exact-Q Riemann/Taylor enclosures of F ′ (1), −F ′′ (s), and Cpert )
are proved completely in the text and independently verified by src/verify_zero_float.py
and 12/12 adversarial pytest checks (including brute-force DPP, exact ConvexHull, and
scipy.integrate.quad cross-checks).
Two natural
remain: (i) empirically, Cube + Cross-Polytope exceeds 1.26
√ open directions
⊕m
even at H8 / 8 and 1.34 at R45
, suggesting that sharper higher-order Gibbs tilts (incorporating
the H4 Hermite mode of ψ or exact 3-point DPP correlations) could lift the unconditional lower
bound on C70 well past 1.22–1.25; (ii) formally mechanizing the analytic change-of-variables and
Darroch steps in Mathlib would close the remaining gap between the algebraic Lean kernel and
the full measure-theoretic statement of Theorem 1.5.

Reproducibility and Code Availability
All source code, exact-Q certificates (certificates/cert_report.json), adversarial tests
(tests/test_adversarial.py), figure generation scripts, and standalone Lean 4.36.0 proofs
(lean/C70RbmBreakthrough.lean) are released under the MIT License at https://github.com/
lluiseriksson/c70-rbm-gibbs-barthe.

References
[1] K. Ball, Volumes of sections of cubes and related problems, Geometric Aspects of Functional
Analysis (1987–88), Lecture Notes in Math. 1376 (1989), 251–260.
[2] K. Ball, Volume ratios and a reverse isoperimetric inequality, J. London Math. Soc. (2) 44
(1991), no. 2, 351–359.
[3] F. Barthe, On a reverse form of the Brascamp–Lieb inequality, Invent. Math. 134 (1998),
no. 2, 335–361.
17


ID

Quantity / Identity

Certified Exact-Q Bound

Lean 4.36.0 / Check

C00
C01

1.201943368470 ± 10−12
F ′ (1) ≥ 0.19806977, Ksec ≤ 0.18064223

cert_headline_strictly_beats
test_02 (scipy.quad)

c⋆ ≥ 0.10858819 > 10855/105

gibbs_linear_pos/neg_branch

A ≥ 0.92067359, β1 ≤ 44.85914314

Closed-form exact Q

a4 ≤ 2b4 + 23 (a − b)2

sos_quartic_nonneg_uv

6α(1 − α) ≥ 1.395264, κ ≤ 0.69763247

hypergeom_c41_neg

Cpert ≤ 32.298422 (δ− = 54 , δ+ = 43 )

test_08 (200 trials)

C08

Lp plateau & H4 /2 poly

C09

AST zero-float
self-audit

∆orth ≥ 0.00167886,
O
12039
C70
≥ 1.20396295 > 10000
∆SL ≥ 0.00022262,
6011
C70 ≥ 1.20221100 > 5000
aH√
=
[1,
4,
6,
4,
2/3],
m = 3 excess
4
2/ 3
0 floats, 0 float(), 0 float imports

cert_headline_orthogonal

C07b

Standing ceiling e1/(2e)
F ′ (1) and Ksec on
[29/40, 21/10]
Gibbs constant
c⋆ (4, 11/10)
Entropy A(1/e),
β1 (3/10)
Quartic SOS on
|a| ≤ 1/2
Hypergeom. C4,1 < 0,
κ = 3α(1 − α)
Additive perturbation
Cpert
Orthogonal O(n)
(Thm 1.4)
Full SLn (R) (Thm 1.5)

C02
C03
C04
C05
C06
C07a

disjoint_diag_offdiag +
cert_headline_full_SLn
cert_H4_barthe_exact
Pure stdlib fractions.Fraction

Table 1: Summary of exact-Q certificates (C00–C09) and standalone Init-only Lean 4.36.0
theorems. Report SHA-256: 1d654a76717eed90...2fbd62eac.
[4] J. Bastero, J. Bernués, and A. Peña, An extension of Milman’s reverse Brunn–Minkowski
inequality, Geom. Funct. Anal. 5 (1995), no. 3, 572–581.
[5] Z. W. Birnbaum, An inequality for Mill’s ratio, Ann. Math. Statist. 13 (1942), no. 2, 245–246.
[6] J. N. Darroch, On the distribution of the number of successes in independent trials, Ann.
Math. Statist. 35 (1964), no. 3, 1317–1321.
[7] R. D. Gordon, Values of Mills’ ratio of area to bounding ordinate and of the normal probability
integral for large values of the argument, Ann. Math. Statist. 12 (1941), no. 3, 364–366.
[8] A. Horn, Doubly stochastic matrices and the diagonal of a rotation matrix, Amer. J. Math.
76 (1954), no. 3, 620–630.
[9] J. Karamata, Sur une inégalité relative aux fonctions convexes, Publ. Math. Univ. Belgrade 1
(1932), 145–148.
[10] Y. Komatsu, Elementary inequalities for Mills’ ratio, Rep. Statist. Appl. Res. Un. Jap. Sci.
Engrs. 4 (1955), 69–70.
[11] O. Macchi, The coincidence approach to stochastic point processes, Adv. in Appl. Probab. 7
(1975), no. 1, 83–122.
[12] V. D. Milman, Inégalité de Brunn–Minkowski inverse et applications à la théorie locale des
espaces normés, C. R. Acad. Sci. Paris Sér. I Math. 302 (1986), no. 1, 25–28.
[13] V. Patankar, Lower bound C70 > 1.201927 via cube–ball Steiner terms, unrefereed contribution
recorded on teorth/optimizationproblems (Constant 70a), 2026.
[14] R. Pinho, Optimization of the cube–ball lower bound for Milman’s reverse Brunn–
Minkowski constant (C70 > 1.20194336, limit e1/(2e) ), unrefereed certificate recorded on
teorth/optimizationproblems (Constant 70a), 2026.

18


[15] G. Pisier, The Volume of Convex Bodies and Banach Space Geometry, Cambridge Tracts in
Math. 94, Cambridge Univ. Press, 1989.
[16] R. Schneider, Convex Bodies: The Brunn–Minkowski Theory, 2nd ed., Encyclopedia of Math.
and its Appl. 151, Cambridge Univ. Press, 2014.
[17] I. Schur, Über eine Klasse von Mittelbildungen mit Anwendungen auf die Determinantentheorie,
Sitzungsber. Berl. Math. Ges. 22 (1923), 9–20.
[18] O. Szász, Über eine Verallgemeinerung des Hadamardschen Determinantensatzes, Monatsh.
Math. Phys. 28 (1917), 253–257.

19

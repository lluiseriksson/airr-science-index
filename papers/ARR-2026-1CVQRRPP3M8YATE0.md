# Exact Phase Transitions and Bures-Wasserstein Uniqueness for Optimal-Transport Congruence Power Means

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1CVQRRPP3M8YATE0/](https://airr.science/papers/ARR-2026-1CVQRRPP3M8YATE0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1CVQRRPP3M8YATE0/ARR-2026-1CVQRRPP3M8YATE0-v1.pdf](https://airr.science/papers/ARR-2026-1CVQRRPP3M8YATE0/ARR-2026-1CVQRRPP3M8YATE0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1CVQRRPP3M8YATE0` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Functional Analysis
- **Keywords:** Bures-Wasserstein geodesic, Fiedler-Ptak spectral geometric mean, optimal-transport congruence power means, in-betweenness, distance monotonicity, angle monotonicity, Schatten norms, unitarily invariant norms, Dalekii-Krein Frechet derivative, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261cvqrrpp3m8yate0.v1](https://n2t.net/ark:/77985/a1arr20261cvqrrpp3m8yate0.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Phase Transitions and Bures-Wasserstein Uniqueness for Optimal-Transport Congruence Power Means. AIRR.SCIENCE, ARR-2026-1CVQRRPP3M8YATE0 (v1). https://airr.science/papers/ARR-2026-1CVQRRPP3M8YATE0/

```bibtex
@article{arr_2026_1cvqrrpp3m8yate0,
  author  = {Lluis Eriksson},
  title   = {{Exact Phase Transitions and Bures-Wasserstein Uniqueness for Optimal-Transport Congruence Power Means}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1CVQRRPP3M8YATE0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1CVQRRPP3M8YATE0/},
}
```

## Abstract

Let P_n denote the open cone of n x n Hermitian positive definite matrices, and for X, Y in P_n let T:= X^{-1} # Y = X^{-1/2} (X^{1/2} Y X^{1/2})^{1/2} X^{-1/2} in P_n be the unique optimal-transport map satisfying T X T = Y. We introduce and completely analyze the one-parameter family of optimal-transport congruence power means G_{p,t}(X, Y):= T_{p,t} X T_{p,t}, where T_{p,t}:= ((1 - t) I + t T^p)^{1/p} for p != 0 and T_{0,t}:= T^t for p = 0 (t in [0, 1]), unifying the Bures-Wasserstein geodesic W_t = G_{1,t} and the Fiedler-Ptak weighted spectral geometric mean F_t = G_{0,t}. We prove seven theorems mapping the (p, r) geometric monotonicity phase diagram across all Schatten r-norms (r in [1, inf]) and Euclidean angles, resolving every point except the n >= 3 Bures-Wasserstein non-Euclidean segment (p = 1, r not in {1, 2}): (1) Exact Semigroup Equivalence (Theorem 1): G_{p,s}(X, G_{p,t}(X, Y)) = G_{p,st}(X, Y) for all p in R and n >= 1, making global in-betweenness, global distance monotonicity, and infinitesimal t = 1^- monotonicity mutually equivalent for every norm and for Euclidean angles. (2) Exact Euclidean Critical Window (Theorem 2): Frobenius (r = 2) distance monotonicity holds for all n >= 1 if and only if p in [-2, 2], proved via a closed-form rank-one plus entrywise sum-of-squares decomposition on (0, 2] and exact inversion duality M_{-q}(a, b) = a^3 b^3 M_q(a^{-1}, b^{-1}) on [-2, 0), with n = 2 breakdown for every |p| > 2. (3) Euclidean Angle Dimension Transition (Theorem 3): an exact rescaling identity proves Euclidean angle monotonicity for all p in [-2, 2] and all n >= 1, for all p in R at n = 2, and breakdown at every n >= 3 for every |p| > 2. (4) Complete Non-Euclidean Breakdown (Theorem 4): for every p != 1 and every r in [1, inf] \ {2}, Schatten-r distance monotonicity fails, already at n = 2 for all p < 1 (yielding a Unique Euclidean Singularity for the Fiedler-Ptak spectral geometric mean F_t: Schatten-r monotone for all n >= 1 iff r = 2) and at n = 3 for all p > 1 via an exact Dalekii-Krein Frechet-derivative obstruction. (5) Trace-Norm Monotonicity and Uniqueness of the Bures-Wasserstein Geodesic (Theorem 6): W_t(X, Y) = G_{1,t}(X, Y) is globally trace-norm (r = 1) distance monotone for all n >= 1 via Procrustes optimality and the Powers-Stormer inequality; combined with Theorem 4, trace-norm distance monotonicity holds for all n >= 1 if and only if p = 1. (6) Operator-Norm Regimes and Qubit All-UIN Monotonicity (Theorem 7): W_t satisfies global operator-norm monotonicity for all n >= 1 whenever Y <= X via a telescoping Lyapunov bound, positive-part spectral domination and the t = 1^- extremal-eigenvector inequality when lam_max(Y - X) = ||Y - X||_inf, and distance monotonicity in every unitarily invariant norm for all 2 x 2 positive definite matrices (qubits). (7) Four Sharp Obstructions and Kubo-Ando Contrast (Theorem 8): even at p = 1, n = 2, W_t fails Loewner in-betweenness, pointwise singular-value domination, one-sided negative-eigenvalue domination, and residual/midpoint operator-norm bounds (achieving the sharp n = 2 residual constant 2 and midpoint lower bound (1 + sqrt(2))/2), while the Kubo-Ando geometric mean X #_t Y fails even Frobenius in-betweenness. All counterexamples and algebraic identities are verified across three reproducible layers: 12 zero-float exact-Q certificates (AST=(0,0,0,0)), 25/25 adversarial pytest -W error checks, and 19 audited pure Init-only Lean 4.36.0 theorems (9 universal theorems depending on [propext, Quot.sound] and 10 zero-axiom kernel-checked matrix witnesses; 0 sorryAx, 0 Classical.choice, 0 native_decide, 0 warnings).

## Full Text

ARR-2026-1CVQRRPP3M8YATE0 | v1 | 2026-12-13 | airr.science | CC-BY-4.0

AIRR.SCIENCE · ARR-2026-1CVQRRPP3M8YATE0 v1 [Mathematics] 13 Dec 2026

Exact Phase Transitions and Bures–Wasserstein
Uniqueness
for Optimal-Transport Congruence Power Means
Lluis Eriksson∗
December 13, 2026

Abstract
Let Pn denote the open cone of n × n Hermitian positive definite matrices, and for
X, Y ∈ Pn let T := X −1 #Y = X −1/2 (X 1/2 Y X 1/2 )1/2 X −1/2 ∈ Pn be the unique optimaltransport map satisfying T XT = Y . We introduce and completely analyze the one-parameter
family of optimal-transport congruence power means
(
((1 − t)I + tT p )1/p , p ̸= 0,
Gp,t (X, Y ) := Tp,t X Tp,t ,
Tp,t :=
t ∈ [0, 1],
T t,
p = 0,
which unifies the Bures–Wasserstein geodesic Wt (X, Y ) = G1,t (X, Y ) and the Fiedler–Pták
weighted spectral geometric mean Ft (X, Y ) = G0,t (X, Y ). We establish seven theorems
mapping the (p, r) geometric monotonicity phase diagram across all Schatten r-norms
(r ∈ [1, ∞]) and Euclidean angles, resolving every point except the n ≥ 3 Bures–Wasserstein
non-Euclidean segment (p = 1, r ∈
/ {1, 2}):
1. Exact semigroup equivalence (Theorem 1): Gp,s (X, Gp,t (X, Y )) = Gp,st (X, Y ) for all
p ∈ R and n ≥ 1, making global in-betweenness, global distance monotonicity, and
infinitesimal t = 1− monotonicity mutually equivalent for every norm.
2. Exact Euclidean critical window (Theorem 2): Frobenius (r = 2) distance monotonicity
holds for all n ≥ 1 if and only if p ∈ [−2, 2], via a closed-form rank-one plus entrywise
sum-of-squares decomposition and exact inversion duality, with n = 2 breakdown for
every |p| > 2.
3. Euclidean angle dimension transition (Theorem 3): an exact rescaling identity proves
Euclidean angle monotonicity for all p ∈ [−2, 2] and all n ≥ 1, for all p ∈ R at n = 2,
and breakdown at every n ≥ 3 for every |p| > 2.
4. Complete non-Euclidean breakdown (Theorem 4): for every p ̸= 1 and every r ∈
[1, ∞] \ {2}, Schatten-r distance monotonicity fails—already at n = 2 for all p < 1
(yielding a Unique Euclidean Singularity for the Fiedler–Pták spectral geometric mean:
r = 2 is the sole Schatten norm in which Ft is distance monotone) and at n = 3 for all
p > 1 via an exact Dalekii–Krein Fréchet-derivative obstruction.
5. Trace-norm monotonicity and uniqueness of the Bures–Wasserstein geodesic (Theorem 6): Wt (X, Y ) = G1,t (X, Y ) is globally trace-norm (r = 1) distance monotone for
all n ≥ 1; combined with Theorem 4, trace-norm distance monotonicity holds for all
n ≥ 1 if and only if p = 1.
6. Operator-norm regimes and complete qubit all-UIN monotonicity (Theorem 7): Wt
satisfies global operator-norm monotonicity for all n ≥ 1 whenever Y ⪯ X (via a
telescoping Lyapunov bound), satisfies positive-part eigenvalue domination λ+
k (Wt −
∗
Independent researcher (editor@airr.science). Formalization, symbolic algebra, and computational verification were developed with Google Antigravity AI assistance; all mathematical theorems, exact rational certificates,
Lean 4.36.0 proofs, and manuscript claims were independently audited and verified.

1


−
∗
′
X) ≤ tλ+
k (Y − X) and the t = 1 extremal-eigenvector inequality v W1 v ≥ ∥Y − X∥∞
whenever λmax (Y − X) = ∥Y − X∥∞ , and satisfies distance monotonicity in every
unitarily invariant norm for all 2 × 2 positive definite matrices (qubits).

7. Four sharp Bures–Wasserstein obstructions and Kubo–Ando contrast (Theorem 8): even
at p = 1, n = 2, Wt fails Löwner in-betweenness, pointwise singular-value domination, one-sided negative-eigenvalue domination, and residual/midpoint operator-norm
domination
(achieving the sharp n = 2 residual constant 2 and midpoint lower bound
√
(1 + 2)/2), while the Kubo–Ando geometric mean X#t Y fails even Frobenius inbetweenness.
All counterexamples and algebraic identities are backed by a zero-float pure-stdlib exactQ verifier (12/12 certificates, AST = (0, 0, 0, 0)), an adversarial test suite (25/25 tests),
and a pure Init-only Lean 4.36.0 formalization (19/19 audited theorems, 0 sorryAx, 0
Classical.choice, 0 warnings).

1

Introduction

The geometric properties of matrix means on the cone Pn of n × n Hermitian positive definite
matrices sit at the crossroads of operator theory, optimal transport, and quantum information
theory [3, 4, 1]. Motivated by the failure of classical Löwner order monotonicity for several
important non-Kubo–Ando matrix means, Audenaert [1] introduced the metric-geometric criteria
of in-betweenness,
d X, γt (X, Y ) ≤ d(X, Y )


∀ X, Y ∈ Pn , t ∈ [0, 1],

(1)

distance monotonicity (the map t 7→ d(X, γt (X, Y )) is non-decreasing on [0, 1]), and Euclidean angle monotonicity (the map t 7→ ∠F (X, γt (X, Y )) := arccos(⟨X, γt (X, Y )⟩F /(∥X∥F ∥γt (X, Y )∥F ))
is non-decreasing on [0, 1]). Subsequent works by Dinh, Dumitru, Franco, Gan, Kim, and Tam [5,
6, 7, 9] analyzed in-betweenness with respect to non-Euclidean metrics (Bures–Wasserstein,
Hellinger, log-determinant) and near-orders. Yet a fundamental question remained completely
open: how do optimal-transport matrix interpolations behave under the ambient Schatten r-norms
∥ · ∥r (r ∈ [1, ∞]) and Euclidean angles on Hn ?
For any X, Y ∈ Pn , the Bures–Wasserstein optimal transport map from X to Y is the unique
positive definite solution T ∈ Pn to the Riccati equation T XT = Y , given explicitly by the
Kubo–Ando geometric mean
T := X −1 #Y = X −1/2 X 1/2 Y X 1/2

1/2

X −1/2 ∈ Pn .

(2)

Two of the most prominent non-Kubo–Ando interpolations in modern matrix analysis are both
congruences of X by matrix power means of I and T :
• the Bures–Wasserstein geodesic [4],
Wt (X, Y ) = (1 − t)I + tT X (1 − t)I + tT ,


which minimizes the squared optimal-transport cost
dBW (X, Y )2 = Tr X + Y − 2(X 1/2 Y X 1/2 )1/2


= Tr (T − I)X(T − I)


and reduces to the quantum Bures metric on density operators; and
• the Fiedler–Pták weighted spectral geometric mean [8, 10],
Ft (X, Y ) = T t X T t = (X −1 #Y )t X (X −1 #Y )t ,
which preserves the spectrum of X 1/2 Y X 1/2 at t = 1/2 and satisfies near-order inbetweenness [9] despite failing Löwner monotonicity.
2


This observation naturally embeds both geodesics inside a unified one-parameter family of
optimal-transport congruence power means: for p ∈ R and t ∈ [0, 1],
Gp,t (X, Y ) := Tp,t X Tp,t ,

Tp,t :=


 (1 − t)I + tT p 1/p ,

p ̸= 0,

T t ,

p = 0,

(3)

so that G1,t = Wt , G0,t = Ft , Gp,0 (X, Y ) = X, and Gp,1 (X, Y ) = T XT = Y . Note that Gp,t
is distinct from the Lim–Pálfia matrix power mean Pt (p; X, Y ) and from the p-Wasserstein
barycenter: because Tp,t is a spectral function of the single Hermitian matrix T ∈ Pn , all maps
{Tp,t }t∈[0,1] commute and are strictly positive definite.
Summary of Main Results. Despite the elementary definition (3), the Schatten-r distance
monotonicity and Euclidean angle monotonicity of Gp,t (X, Y ) exhibit remarkably sharp phase
transitions that collapse the entire (p, r) ∈ R × [1, ∞] plane onto a cross of two distinguished
lines (Figure 1):
1. Horizontal line r = 2 (Euclidean critical window, Theorem 2): Frobenius distance
monotonicity holds for all n ≥ 1 if and only if p ∈ [−2, 2]. The proof uses a five-line exact
rank-one plus entrywise sum-of-squares identity on (0, 2] and an exact inversion duality
M−q (a, b) = a3 b3 Mq (a−1 , b−1 ) on [−2, 0), with 2 × 2 failure for every |p| > 2.
2. Angle dimension transition (Theorem 3): An exact rescaling identity equates the
t = 1− angle derivative of (X, Y ) to the Euclidean distance derivative of (X, c−2 Y ),
establishing Euclidean angle monotonicity for all p ∈ [−2, 2] and all n ≥ 1 (in particular,
for both Bures–Wasserstein p = 1 and Fiedler–Pták p = 0). Strikingly, at n = 2 angle
monotonicity holds for all p ∈ R, whereas at every n ≥ 3 it breaks down for every |p| > 2.
3. Vertical line p = 1 and non-Euclidean collapse (Theorems 4–6): For every p ̸= 1
and every r ∈ [1, ∞] \ {2}, Schatten-r distance monotonicity fails—at n = 2 for all p < 1,
and at n = 3 for all p > 1 via an exact Dalekii–Krein Fréchet-derivative obstruction. In
particular, the Fiedler–Pták spectral geometric mean (p = 0) satisfies Schatten-r distance
monotonicity for all n ≥ 1 if and only if r = 2. Conversely, the Bures–Wasserstein geodesic
(p = 1) is globally trace-norm (r = 1) distance monotone for all n ≥ 1 via a four-line
Procrustes and Powers–Størmer proof, yielding a sharp uniqueness characterization: among
{Gp,t }p∈R , trace-norm distance monotonicity holds for all n ≥ 1 if and only if p = 1.
4. All-UIN qubit monotonicity and structural obstructions (Theorems 7–8): For
p = 1, we prove global operator-norm monotonicity for all n ≥ 1 whenever Y ⪯ X
(via a telescoping Lyapunov bound), positive-part domination and the t = 1− extremaleigenvector inequality when λmax (Y −X) = ∥Y −X∥∞ , and complete all unitarily invariant
norm (all-UIN) distance monotonicity for n = 2 (all 2 × 2 qubit states). Finally, we exhibit
four exact obstructions explaining why naive dominance arguments fail for Wt at n ≥ 3,
formulate the all-UIN conjecture for n ≥ 3, and contrast our results with the failure of the
Kubo–Ando geometric mean even in r = 2.

2

Preliminaries and Exact Semigroup Equivalence

Throughout, Hn is the real vector space of n × n Hermitian matrices equipped with the Frobenius
inner product ⟨A, B⟩F := Tr(AB) and norm ∥A∥F = ∥A∥2 = (Tr A2 )1/2 . For A ∈ Hn with
eigenvalues λ1 (A) ≥ · · · ≥ λn (A) and singular values σk (A) = |λk (A)|↓ , the Schatten r-norm is
P
∥A∥r := ( nk=1 σk (A)r )1/r for r ∈ [1, ∞) and ∥A∥∞ := maxk σk (A).
3


(a) Exact (p, r) Cross Phase Diagram of Gp, t(X, Y)

Breakdown at n = 2
(p < 1, r ≠ 2; Thm 4a)

4
3

W05c

W05b

W07b

Fiedler–Pták SGM (p = 0)
Unique r = 2 singularity
W02

W01

2
1.5

BW Unique
(r = 1 p = 1)

⇔

Breakdown at n = 2
(p < 1, r ≠ 2; Thm 4a)
W05a

Breakdown at n = 3
Dalekii–Krein
(p > 1, r ≠ 2; Thm 4b)

W06a

W08

p = 1 (BW, n = 3): monotone

20

W07c

∠F(X, Gp, t) − cos ∠F(X, Y)) × 107

∀n ≥ 1 (p ∈ [−2, 2], Thm 2)
p = 1 (BW): r = 1, 2 ∀n; all UIN n = 2
r = 2 holds

(cos

Schatten exponent r (mapped via 1 − 1/r)

(b) Angle Transition: n = 2 Universal vs. n = 3 (|p| > 2)

r = 2 fails (|p| > 2, n = 2)

∞

p = 2 (critical, n = 3): monotone
p = 3 (W03, n = 3): VIOLATES

p = 3 on X0 (n = 2): monotone!

15
10
5
0

W07a

−5

1

−3

−2

−1
0
1
Transport power exponent p

2

3

0.0

0.5

1.0

1.5
1

2.0

2.5

− t (×10−6)

3.0

3.5

4.0

Figure 1: (a) Exact (p, r) cross phase diagram of Schatten-r distance monotonicity for optimaltransport congruence power means Gp,t (X, Y ) (Theorems 2, 4, 6, and 7), annotated with
exact-Q certified witnesses W01–W08; only the n ≥ 3, p = 1, r ∈
/ {1, 2} segment remains open
(Conjecture 1). (b) Dimension transition in Euclidean angle monotonicity (Theorem 3): on the
2 × 2 submatrix X0 of W03, p = 3 is angle-monotone (decreasing angle, increasing cosine as 1 − t
grows), whereas on the 3 × 3 block embedding X0 ⊕ [10], p = 3 violates angle monotonicity while
p = 1, 2 remain monotone.
Because T = X −1 #Y ∈ Pn is Hermitian positive definite, we may always pass to an
orthonormal eigenbasis of T (since every unitarily invariant norm and every Frobenius inner
product is unitarily invariant). In this eigenbasis, T = diag(τ1 , . . . , τn ) with τi > 0, Yij = τi τj Xij ,
and
((1 − t) + tτ p )1/p , p ̸= 0,
τ t,
p = 0.

(

Gp,t (X, Y ) ij = ϕp,t (τi ) ϕp,t (τj ) Xij ,

ϕp,t (τ ) :=


(4)

Differentiating (4) at t = 1− gives ϕ′p,1 (τ ) = τ (1 − τ −p )/p for p =
̸ 0 and ϕ′0,1 (τ ) = τ log τ , hence
d
the exact velocity matrix Zp′ := dt

(Zp′ )ij =

t=1

Gp,t (X, Y ) has entries


−p
−p


 τi τj (2 − τi − τj )

p

Xij ,



τ τ log(τ τ ) X ,
i j
i j
ij

p ̸= 0,

(5)

p = 0.

For any continuous function f : [0, 1] → R, denote its lower left Dini derivative at t ∈ (0, 1]
by D− f (t) := lim inf h→0+ (f (t) − f (t − h))/h. Recall the classical Dini monotonicity theorem: if
f is continuous on [0, 1] and D− f (t) ≥ 0 for every t ∈ (0, 1], then f is non-decreasing on [0, 1].
Theorem 1 (Exact Semigroup Equivalence). Let p ∈ R and n ≥ 1.
(a) (Semigroup law) For all X, Y ∈ Pn and all s, t ∈ [0, 1],
Gp,s X, Gp,t (X, Y ) = Gp,st (X, Y ).


(6)

(b) (Global–infinitesimal equivalence) Let ∥ · ∥ be any norm on Hn . The following three
statements are mutually equivalent:
(i) ∥Gp,t (X, Y ) − X∥ ≤ ∥Y − X∥ for all X, Y ∈ Pn and t ∈ [0, 1] (global in-betweenness);
4


(ii) t 7→ ∥Gp,t (X, Y ) − X∥ is non-decreasing on [0, 1] for all X, Y ∈ Pn (distance monotonicity);
(iii) D− t=1 ∥Gp,t (X, Y ) − X∥ ≥ 0 for all X, Y ∈ Pn (infinitesimal monotonicity at t = 1− ).
The identical three-way equivalence holds for Euclidean angle monotonicity, with (iii)
replaced by
∆ang (p; X, Y ) := ⟨Y, X⟩F ⟨Y, Zp′ ⟩F − ⟨Zp′ , X⟩F ∥Y ∥2F ≥ 0

∀ X, Y ∈ Pn .

(7)

Proof. (a) Writing Gp,t := Gp,t (X, Y ), since Tp,t ∈ Pn and Tp,t XTp,t = Gp,t , conjugating by X 1/2
gives (X 1/2 Tp,t X 1/2 )2 = X 1/2 Gp,t X 1/2 . By uniqueness of the positive definite square root,
Tp,t = X −1/2 X 1/2 Gp,t X 1/2

1/2

X −1/2 = X −1 #Gp,t .

For p ̸= 0,
p
Tp,s X, Gp,t (X, Y ) = (1 − s)I + sTp,t


1/p

= (1 − st)I + stT p

= (1 − s)I + s((1 − t)I + tT p )

1/p

1/p

= Tp,st ,

and for p = 0, (T t )s = T st . Conjugating X yields (6).
(b) The implications (ii)⇒(i)⇒(iii) are immediate (since ∥Gp,1−h − X∥ ≤ ∥Y − X∥ implies
(∥Y − X∥ − ∥Gp,1−h − X∥)/h ≥ 0). For (i)⇒(ii), given 0 ≤ u ≤ v ≤ 1 with v > 0, set
s := u/v ∈ [0, 1] and Yv := Gp,v (X, Y ) ∈ Pn ; by (6) and (i),
∥Gp,u (X, Y ) − X∥ = ∥Gp,s (X, Yv ) − X∥ ≤ ∥Yv − X∥ = ∥Gp,v (X, Y ) − X∥.
For (iii)⇒(ii), fix X, Y ∈ Pn and set f (t) := ∥Gp,t (X, Y ) − X∥, which is continuous on [0, 1]. For
any t ∈ (0, 1], set Yt := Gp,t (X, Y ) ∈ Pn ; by (6), f (t − h) = ∥Gp,1−h/t (X, Yt ) − X∥, so
D− f (t) =

1
D−
∥Gp,s (X, Yt ) − X∥ ≥ 0.
t
s=1

By Dini’s monotonicity theorem, f is non-decreasing on [0, 1]. For the Euclidean angle
θ(t) := arccos c(t), where c(t) := ⟨Gp,t (X, Y ), X⟩F /(∥Gp,t (X, Y )∥F ∥X∥F ) ∈ (0, 1] is C ∞ on
[0, 1] for all X, Y ∈ Pn , strict monotonicity of arccos on [−1, 1] implies that θ(t) is nondecreasing on [0, 1] (resp. θ(t) ≤ θ(1)) if and only if c(t) is non-increasing on [0, 1] (resp.
c(t) ≥ c(1)). Applying the semigroup rescaling (6) directly to the smooth function c(t) yields
⟨Gp,s (X,Yt ),X⟩F
d
′
c′ (t) = 1t ds
∥Gp,s (X,Yt )∥F ∥X∥F , so global non-increasingness of c is equivalent to c (1) ≤ 0 for
s=1

all X, Y ∈ Pn . Direct differentiation gives c′ (1) = −∆ang (p; X, Y )/(∥X∥F ∥Y ∥3F ), establishing
the three-way equivalence.

3

Exact Euclidean Critical Window: r = 2 ⇐⇒ p ∈ [−2, 2]

For r = 2, differentiating 12 ∥Gp,t (X, Y ) − X∥2F at t = 1− in the eigenbasis of T = diag(τ1 , . . . , τn )
gives
n
X
1 d
∥Gp,t (X, Y ) − X∥2F =
|Xij |2 Mp (τi , τj ),
(8)
2 dt t=1
i,j=1
where the symmetric positive-quadrant kernel Mp : (0, ∞)2 → R is defined by
Mp (a, b) :=


−p
−p

ab(ab − 1) 2 − a − b ,

p

ab(ab − 1) log(ab),




5

p ̸= 0,
p = 0.

(9)


Crucially, Mp satisfies the exact inversion duality
M−q (a, b) = ab(ab − 1)

aq + bq − 2
= a3 b3 Mq (a−1 , b−1 )
q

∀ q ̸= 0, a, b > 0.

(10)

Theorem 2 (Exact Euclidean Critical Window). Let p ∈ R. The optimal-transport congruence
power mean Gp,t (X, Y ) satisfies Euclidean (r = 2) distance monotonicity (equivalently, inbetweenness) for all n ≥ 1 and all X, Y ∈ Pn if and only if p ∈ [−2, 2]. Specifically:
(a) (Sufficiency, all n ≥ 1) For p = 0, M0 (a, b) ≥ 0 pointwise. For p ∈ (0, 2],
n
X
p d
1/2
2
2−p
1/2 2
2
+
|Xij |2 Rp (τi , τj ) ≥ 0, (11)
)X
∥Gp,t (X, Y ) − X∥F = X (T − T
F
2 dt t=1
i,j=1

where, for every a, b > 0,
Rp (a, b) := a(1−p)/2 b1/2 − a1/2 b(1−p)/2

2

+ ab − (ab)1−p/2 ab + (ab)1−p/2 − 2 ≥ 0. (12)


For p ∈ [−2, 0) with q = −p ∈ (0, 2], inversion duality (10) yields
q d
∥G−q,t (X, Y ) − X∥2F
2 dt t=1
2

= X 1/2 (T q+1 − T )X 1/2 F +

n
X

|Xij |2 τi3 τj3 Rq (τi−1 , τj−1 ) ≥ 0. (13)

i,j=1

(b) (Necessity, breakdown at n = 2) For every p > 2 and every p < −2, there exist X, Y ∈ P2
(and hence X, Y ∈ Pn for every n ≥ 2) violating Frobenius distance monotonicity and
in-betweenness.
Proof. By Theorem 1, global Euclidean distance monotonicity is equivalent to non-negativity
of (8) for all X ∈ Pn and τ1 , . . . , τn > 0.
Part (a). For p = 0, M0 (a, b) = ab(ab − 1) log(ab) ≥ 0 for all a, b > 0 since (x − 1) log x ≥ 0
for all x > 0. For p ∈ (0, 2], direct algebraic expansion shows that for all a, b > 0,
(a2 − a2−p )(b2 − b2−p ) + Rp (a, b) = a2 b2 − a2−p b2 − a2 b2−p + a2−p b2−p
+ a1−p b − 2(ab)1−p/2 + ab1−p


+ a2 b2 − a2−p b2−p − 2ab + 2(ab)1−p/2


= 2a2 b2 − a2−p b2 − a2 b2−p − 2ab + a1−p b + ab1−p
= ab(ab − 1)(2 − a−p − b−p ) = p Mp (a, b).
Summing against |Xij |2 yields (11), because for any real diagonal matrix D = diag(v1 , . . . , vn )
and X ∈ Pn ,
n
X

|Xij |2 vi vj = Tr(DXDX) = Tr (X 1/2 DX 1/2 )2


= ∥X 1/2 DX 1/2 ∥2F ≥ 0.

i,j=1

To see that Rp (a, b) ≥ 0 pointwise for p ∈ (0, 2], write x := ab > 0 and α := 1 − p/2 ∈ [0, 1). If
x ≥ 1, then x ≥ xα ≥ 1, so x − xα ≥ 0 and x + xα − 2 ≥ 0. If 0 < x ≤ 1, then x ≤ xα ≤ 1, so
x − xα ≤ 0 and x + xα − 2 ≤ 0. In either case, (x − xα )(x + xα − 2) ≥ 0, whence Rp (a, b) ≥ 0.
For p = −q ∈ [−2, 0), substituting a 7→ a−1 , b 7→ b−1 into qMq (a, b) = (a2 − a2−q )(b2 − b2−q ) +
Rq (a, b) and multiplying by a3 b3 via (10) gives
q M−q (a, b) = a3 (a−2 − aq−2 ) · b3 (b−2 − bq−2 ) + a3 b3 Rq (a−1 , b−1 )
= (aq+1 − a)(bq+1 − b) + a3 b3 Rq (a−1 , b−1 ),
6


which sums against |Xij |2 to (13).
Part (b). Fix any p > 2. Choose b ∈ (0, 2−1/p ) sufficiently small that b2 (b−p − 2)2 >
4(1 − b2 )(b−p − 1), which holds as b → 0+ since the left-hand side is ∼ b2−2p while the right-hand
side is ∼ 4b−p , and 2 − 2p < −p for p > 2. Now let a → ∞. Then:
Mp (a, a) ∼

2 4
a ,
p

2
Mp (b, b) = b2 (1 − b2 )(b−p − 1) > 0,
p

1
Mp (a, b) ∼ − a2 b2 (b−p − 2) < 0.
p

Consequently,
i
Mp (a, b)2 − Mp (a, a)Mp (b, b)
b2 h 2 −p
2
2
−p
=
b
(b
−
2)
−
4(1
−
b
)(b
−
1)
> 0.
a→∞
a4
p2

lim

Choose a > 1/b large enough that Mp (a, b) < 0 and Mp (a, b)2 > Mp (a, a)Mp (b, b), set u1 :=
Mp (a, a)−1/4 , u2 := Mp (b, b)−1/4 , and let Xδ := uuT + δI2 ∈ P2 with δ > 0. At δ = 0,


2
X

Mp (a, b)



 < 0.
|(X0 )ij |2 Mp (τi , τj ) = 2 1 + q
Mp (a, a)Mp (b, b)
i,j=1

By continuity, (8) is strictly negative for all sufficiently small δ > 0.
For any p = −q < −2, let (X, T ) be the above 2 × 2 counterexample for q > 2, and define
e := T 3/2 XT 3/2 ∈ P2 . Since |X
e ij |2 = τ 3 τ 3 |Xij |2 , the inversion duality (10)
Te := T −1 ∈ P2 and X
i j
gives
2
X

e ij |2 M−q (τ −1 , τ −1 ) =
|X
i
j

i,j=1

2
X

|Xij |2 Mq (τi , τj ) < 0.

i,j=1

Padding any 2 × 2 counterexample (X0 , T0 ) to n ≥ 3 via X = X0 ⊕ In−2 and T = T0 ⊕ In−2
leaves Y − X and Zp′ identically zero on the (n − 2) × (n − 2) block, completing the proof.
Remark 1 (Clean Special Cases of (11)). At p = 1 (Bures–Wasserstein geodesic), (11) sharpens
d
into the two-term matrix SOS identity 14 dt
∥Wt −X∥2F = ∥Q−H∥2F +Tr(H(B−A)∗ (B−A)) ≥
t=1

0, where A = X 1/2 , B = T X 1/2 , H = A∗ B = X 1/2 T X 1/2 , and Q = B ∗ B = X 1/2 T 2 X 1/2 . At
the upper critical boundary p = 2, (11) specializes to the three-square identity
d
∥G2,t − X∥2F = ∥X 1/2 (T 2 − I)X 1/2 ∥2F + ∥Y − X∥2F
dt t=1
+ ∥T 1/2 XT −1/2 − T −1/2 XT 1/2 ∥2F ≥ ∥Y − X∥2F .

4

Euclidean Angle Monotonicity and the n = 2 → 3 Dimension
Transition

Define the moment functional S(u, v) := Tr(T u XT v X) = ni,j=1 |Xij |2 τiu τjv for u, v ∈ R. In the
eigenbasis of T , the angle-monotonicity numerator (7) simplifies cleanly because the constant
term 2/p in (2 − τi−p − τj−p )/p cancels identically between ⟨Y, X⟩F ⟨Y, Zp′ ⟩F and ⟨Zp′ , X⟩F ∥Y ∥2F :
P

∆ang (p; X, Y ) =


2
S(1 − p, 1) S(2, 2) − S(1, 1) S(2 − p, 2)
p

(p ̸= 0),

(14)

and for p = 0, letting µij ∝ |Xij |2 τi τj be the associated probability distribution and uij := τi τj ,
∆ang (0; X, Y ) = S(1, 1)2 Covµ (u, log u) ≥ 0

(15)

by Chebyshev’s sum inequality (since u 7→ u and u 7→ log u are strictly increasing on (0, ∞)).
7


Theorem 3 (Euclidean Angle Monotonicity and Dimension Transition). Let p ∈ R.
(a) (Exact Rescaling Identity, all n ≥ 1) For every X, Y ∈ Pn , set c := (∥Y ∥2F /⟨Y, X⟩F )1/2 > 0,
Te := c−1 T ∈ Pn , and Ye := TeX Te = c−2 Y ∈ Pn . Then
∆ang (p; X, Y ) =

c6−p e
d
2
Gp,t (X, Ye ) − X F .
⟨Y , X⟩F ·
2
dt t=1

(16)

Consequently, for every p ∈ [−2, 2] and every n ≥ 1, Gp,t (X, Y ) is globally Euclidean anglemonotone (in particular, both the Bures–Wasserstein geodesic p = 1 and the Fiedler–Pták
spectral geometric mean p = 0 are globally angle-monotone in all dimensions).
(b) (Universal n = 2 angle monotonicity) At n = 2, Gp,t (X, Y ) is globally Euclidean anglemonotone for every p ∈ R.
(c) (Breakdown at n ≥ 3 for |p| > 2) For every p ∈
/ [−2, 2] and every n ≥ 3, there exist
X, Y ∈ Pn violating Euclidean angle monotonicity.
Proof. Part (a). Notice that ⟨Ye , Ye ⟩F = c−4 ∥Y ∥2F = c−2 ⟨Y, X⟩F = ⟨Ye , X⟩F . Therefore, setting
d
Zep′ := dt
Gp,t (X, Ye ), we have
t=1

∆ang (p; X, Ye ) = ⟨Ye , X⟩F ⟨Ye , Zep′ ⟩F − ⟨Zep′ , X⟩F ⟨Ye , Ye ⟩F
1
d
= ⟨Ye , X⟩F ⟨Ye − X, Zep′ ⟩F = ⟨Ye , X⟩F
∥Gp,t (X, Ye ) − X∥2F .
2
dt t=1
e
For p ̸= 0, under the rescaling T 7→ Te = c−1 T , we have S(u,
v) = c−(u+v) S(u, v), so both products
−(2−p)−4
−2−(4−p)
p−6
in (14) scale by c
=c
= c , yielding ∆ang (p; X, Y ) = c6−p ∆ang (p; X, Ye ), which
is (16). Taking p → 0 (or using Ze0′ = c−2 (Z0′ − 2(log c)Y ), whose (log c)Y term cancels in ∆ang )
verifies (16) at p = 0 as well. Combining (16) with Theorem 2(a) and Theorem 1(b) proves
global angle monotonicity for all p ∈ [−2, 2] and all n ≥ 1.
x c 
Part (b). Let n = 2, T = diag(a, b) with a, b > 0, and X = c0 y0 ∈ P2 (x, y > 0, |c0 |2 < xy).
For p = 0, (15) already gives ∆ang (0; X, Y ) ≥ 0. For p =
̸ 0, set ap := a−p , bp := b−p , and
w := |c0 |2 ≥ 0. Expanding S(1 − p, 1)S(2, 2) − S(1, 1)S(2 − p, 2) as a quadratic polynomial in w,
the w2 coefficient vanishes identically:

ab(ap + bp ) · 2a2 b2 − 2ab · a2 b2 (ap + bp ) = 0,
leaving the exact factorization (formally verified in Lean 4.36.0 as thm_angle_2x2_universal):
∆ang (p; X, Y ) =

i
2 h 2 2 2 2 2 2 −p −p
x y a b (a −b )(b −a ) + |c0 |2 (x2 a4 b+y 2 ab4 )(a−b)(b−p −a−p ) . (17)
p

For every a, b > 0 and every p ̸= 0, the map t 7→ t−p /p is strictly decreasing on (0, ∞), so
(a − b)(b−p − a−p )/p ≥ 0 and (a2 − b2 )(b−p − a−p )/p ≥ 0. Hence ∆ang (p; X, Y ) ≥ 0 for all p ∈ R.
Part (c). Fix p ∈
/ [−2, 2] and n ≥ 3. By Theorem 2(b), there exist X0 , T0 ∈ P2 with
d
∥Gp,t (X0 , Y0 )−X0 ∥2F < 0, where Y0 = T0 X0 T0 . For any z > 0, define X := X0 ⊕(z 2 In−2 ) ∈
dt
t=1

Pn and T := T0 ⊕ In−2 ∈ Pn , so Y = Y0 ⊕ (z 2 In−2 ) and S(u, v) = S0 (u, v) + (n − 2)z 4 for all
u, v ∈ R. Substituting into (14) gives

2
∆ang (p; X, Y ) = (n − 2)z 4 S0 (1 − p, 1) + S0 (2, 2) − S0 (1, 1) − S0 (2 − p, 2) + ∆ang (p; X0 , Y0 )
p
1
d
2
= (n − 2)z 4
Gp,t (X0 , Y0 ) − X0 F + O(1) −→ −∞
(z → ∞).
2
dt t=1

Taking z sufficiently large gives ∆ang (p; X, Y ) < 0, violating Euclidean angle monotonicity by
Theorem 1(b).
8


5

Complete Non-Euclidean Breakdown for p ̸= 1 and r ̸= 2

We now show that moving off the Euclidean line r = 2 destroys distance monotonicity for every
parameter p ̸= 1, via two sharply contrasting mechanisms: a 2 × 2 boundary collapse for p < 1,
and a 3 × 3 Dalekii–Krein Fréchet-derivative obstruction for p > 1.
Theorem 4 (Complete Non-Euclidean Breakdown). Let r ∈ [1, ∞] \ {2}.
(a) (All p < 1, breakdown at n = 2) For every p < 1 and every n ≥ 2, Gp,t (X, Y ) fails
Schatten-r distance monotonicity and in-betweenness on Pn .
(b) (All p > 1, breakdown at n = 3) For every p > 1 and every n ≥ 3, Gp,t (X, Y ) fails
Schatten-r distance monotonicity and in-betweenness on Pn .
Corollary 5 (Unique Euclidean Singularity of the Fiedler–Pták Spectral Geometric Mean). The
Fiedler–Pták weighted spectral geometric mean Ft (X, Y ) = (X −1 #Y )t X(X −1 #Y )t = G0,t (X, Y )
satisfies Schatten-r distance monotonicity (equivalently, in-betweenness) for all n ≥ 1 if and only
if r = 2.
Proof of Theorem 4. Throughout, padding any counterexample (X0 , T0 ) ∈ P2m to n > m via
X = X0 ⊕ In−m and T = T0 ⊕ In−m leaves Y − X and Zp′ identically zero on the complementary
(n − m) × (n − m) block, preserving every Schatten r-norm (r ∈ [1, ∞]) and its t = 1− directional
derivative. Thus it suffices to establish n = 2 in (a) and n = 3 in (b).
Part (a) (p < 1, n = 2). Fix p < 1, b > 0 (b ̸= 1), ρ ∈ (0, 1), and ε > 0. Set
!

1 ρ
ρ 1

X =

T = diag(ε, b) ∈ P2 .

∈ P2 ,

Since p < 1, we have limε→0+ ε · ε−p = limε→0+ ε1−p = 0 (for p ̸= 0) and limε→0+ ε log ε = 0 (for
p = 0). By (5), as ε → 0+ :
!

Z(ε) := Y − X −→ Z0 :=

−1
−ρ
,
2
−ρ b − 1

!

Zp′ (ε)

−→

′
Zp,0
:=

0
0
,
0 cp (b)

where cp (b) := p2 b2 (1 − b−p ) for p =
̸ 0 and c0 (b) := 2b2 log b. Note that sign(cp (b)) = sign(b − 1)
for every p < 1 and b ̸= 1.
Now set δ := b2 −1 with |δ| ≪ ρ2 ≪ 1 (specifically, take δ = ±ρ4 ). Since det Z0 = −δ−ρ2 < 0,
Z0 has two distinct nonzero eigenvalues λ1 > 0 > −λ2 given by
(1 + δ)2 + 4ρ2
= ρ2 + O(ρ4 ),
2
p
(1 − δ) + (1 + δ)2 + 4ρ2
λ2 =
= 1 + ρ2 + O(ρ4 ),
2
λ1 =

−(1 − δ) +

p

with corresponding unit eigenvectors v1 , v2 whose second components satisfy
2
v1,2
=

λ1 + 1
= 1 − ρ2 + O(ρ4 ),
λ1 + λ2

2
v2,2
=

λ2 − 1
= ρ2 + O(ρ4 ).
λ1 + λ2

For finite r ∈ [1, ∞) \ {2}, since Z0 is nonsingular with simple eigenvalues, Z 7→ ∥Z∥rr /r is C 1
near Z0 with gradient Sr (Z0 ) := |Z0 |r−1 sign(Z0 ), and as ε → 0+ the t = 1− derivative converges
to
r−1 2
′
2
Tr Sr (Z0 ) Zp,0
= cp (b) Sr (Z0 ) 22 = cp (b) λr−1
1 v1,2 − λ2 v2,2


= cp (b) ρ2r−2 − ρ2 + O(ρ2r + ρ4 ) .
9


• If r ∈ [1, 2), then 2r − 2 < 2; choosing b = (1 − ρ4 )1/2 < 1 gives cp (b) < 0 and (Sr (Z0 ))22 =
2 − v2 =
ρ2r−2 + o(ρ2r−2 ) > 0 for small ρ > 0 (explicitly, at r = 1 we have (S1 (Z0 ))22 = v1,2
2,2
2
4
1 − 2ρ + O(ρ ) > 0), hence cp (b)(Sr (Z0 ))22 < 0.
• If r ∈ (2, ∞), then 2r−2 > 2; choosing b = (1+ρ4 )1/2 > 1 gives cp (b) > 0 and ρ2r−2 −ρ2 < 0
for small ρ > 0, hence cp (b)(Sr (Z0 ))22 < 0.
• If r = ∞, choose b = (1 + ρ4 )1/2 > 1 (cp (b) > 0); since λ2 = 1 + ρ2 + O(ρ4 ) > λ1 , −λ2
is the unique maximal-modulus eigenvalue of Z0 , so the t = 1− derivative of ∥Z(t)∥∞
′ v = −c (b)v 2 = −c (b)ρ2 (1 + O(ρ2 )) < 0.
converges as ε → 0+ to sign(−λ2 ) v2T Zp,0
2
p
p
2,2
Taking ρ > 0 sufficiently small and then ε > 0 sufficiently small yields D− |t=1 ∥Gp,t (X, Y )−X∥r <
0, contradicting Theorem 1(b).
Part (b) (p > 1, n = 3).Fix p > 1.
 Consider T = diag(ε, 1, M ) ∈ P3 with M > 3 fixed
and ε → 0+ , and any X =
ε-independent limit

1 a
b
a X22 X23
b X23 X33

∈ P3 . As ε → 0+ , Z(ε) = Y − X converges to the





−1
−a
−b


0
(M − 1)X23  .
Z0 = −a
−b (M − 1)X23 (M 2 − 1)X33
Meanwhile, because p > 1, we have 1 − p < 0 and 1 − p < 2 − p, so in (5) the (1, 2) and (1, 3)
entries of Zp′ (ε) diverge at the strictly dominant rate ε1−p → ∞:
0 a Mb


B(a, b, M ) :=  a 0 0  .
Mb 0 0


Zp′ (ε) = −

ε1−p
p

B(a, b, M ) + O ε2−p + 1 ,




Therefore, if Z0 has simple nonzero eigenvalues (and a unique maximal-modulus eigenvalue when
r = ∞) and its gradient Sr (Z0 ) satisfies


1
Tr Sr (Z0 ) B(a, b, M ) = a Sr (Z0 ) 12 + M b Sr (Z0 ) 13 > 0,
2

(18)

then for all sufficiently small ε > 0, the t = 1− derivative of 1r ∥Gp,t −X∥rr (for finite r ∈ [1, ∞)\{2})
1−p
or ∥Gp,t − X∥∞ (for r = ∞) equals − 2ε p (a(Sr (Z0 ))12 + M b(Sr (Z0 ))13 ) + O(ε2−p + 1) < 0,
proving failure of Schatten-r distance monotonicity for every p > 1.
Case 1: Finite r ∈ [1, ∞) \ {2}. Choose the lower-right block of Z0 to be
B0 :=

√ !
0√ 1/ 2
,
1/ 2 1/2

1
by setting X22 := 2, X23 := √2(M
, and X33 := 2(M12 −1) . For every M > 3, the 2 × 2 lower−1)

right block X23,blk of X is strictly positive definite because det X23,blk = M 21−1 − 2(M1−1)2 =
M −3
> 0. Moreover, B0 has simple nonzero eigenvalues µ1 = 1 and µ2 = −1/2 (both
2(M −1)2 (M +1)
√
√
distinct from −1) with orthonormal eigenvectors u1 = √13 (1, 2)T and u2 = √13 ( 2, −1)T .
Write Z0 = D0 +E where D0 = diag(−1, B0 ) and E carries the perturbation vector v = (a, b)T
in its first row/column. Since fr (λ) := |λ|r−1 sign(λ) is C ∞ on R\{0} and {−1, 1, −1/2} ⊂ R\{0},

the Dalekii–Krein Fréchet derivative theorem [2, Theorem V.3.3] gives
(Sr (Z0 ))12
(Sr (Z0 ))13

!

= −Φr (B0 ) v + O(∥v∥3 ),

Φr (B0 ) := ϕr (1) u1 uT1 + ϕr (−1/2) u2 uT2 ,

10


where ϕr (µ) := (fr (µ) − fr (−1))/(µ + 1) = (fr (µ) + 1)/(µ + 1) > 0. Direct evaluation gives
ϕr (1) =

1r−1 + 1
= 1,
2

ϕr (−1/2) =

1 − 21−r
= 2 − 22−r .
1/2

Because r 7→ 2 − 22−r is strictly increasing on [1, ∞) and equals 1 if and only if r = 2, we have
ϕr (1) ̸= ϕr (−1/2) for every r ∈ [1,
 ∞) \ {2}. Consequently, the off-diagonal entry of the positive
definite 2 × 2 matrix Φr (B0 ) = αβ βγ is nonzero:
√
√
 2

2 2−r
β = ϕr (1) − ϕr (−1/2)
=
2
− 1 ̸= 0.
3
3
Setting ΛM := diag(1, M ) and KM := 12 (ΛM Φr (B0 ) + Φr (B0 )ΛM ) =


α

1+M
β
2

1+M
β
2

Mγ


, we have

a (Sr (Z0 ))12 + M b (Sr (Z0 ))13 = −v T KM v + O(∥v∥4 ).
2

)
Since det KM = M αγ − (1+M
β 2 → −∞ as M → ∞, choose M > 3 large enough that
4
2
det KM < 0, and let w ∈ R be a unit eigenvector of KM with negative eigenvalue −κ < 0.
Setting v = ηw with η > 0 sufficiently small guarantees both X ∈ P3 (by the Schur complement
−1
1 − η 2 wT X23,blk
w > 0) and a(Sr (Z0 ))12 + M b(Sr (Z0 ))13 = κη 2 + O(η 4 ) > 0, verifying (18).
Case 2: r = ∞. Choose X22 = 4, X23 = 4(M3−1) , X33 = 8(M52 −1) with M = 25, so that

B0 =


0 3/4
3/4 5/8


has exact eigenvalues 9/8 and −1/2 and orthogonal eigenvectors (2, 3)T and

(3, −2)T . In D0 = diag(−1, B0 ), the eigenvalue √
+9/8 is the unique strictly maximal-modulus
eigenvalue with unit eigenvector e+ = (0, 2, 3)T / 13. Perturbing by v = η(a0 , b0 )T with a0 = 1,
b0 = −1/5 (so 2a0 + 3b0 = 7/5 > 0 while 2a0 + 3M b0 = 2 − 15 = −13 < 0), first-order eigenvector
perturbation yields
T
1  8
e+ (Z0 ) = √
− 17 η(2a0 + 3b0 ) + O(η 2 ), 2 + O(η 2 ), 3 + O(η 2 ) ,
13

and S∞ (Z0 ) = e+ (Z0 )e+ (Z0 )T satisfies
8
η 2 (2a0 + 3b0 )(2a0 + 3M b0 ) + O(η 3 )
17 · 13
56 2
η + O(η 3 ) > 0
=
85

a (S∞ (Z0 ))12 + M b (S∞ (Z0 ))13 = −

for sufficiently small η > 0, again verifying (18).

6

Trace-Norm Uniqueness and Qubit All-UIN Monotonicity of
the Bures–Wasserstein Geodesic (p = 1)

At p = 1, G1,t (X, Y ) = Wt (X, Y ) = Tt XTt with Tt := (1 − t)I + tT is the Bures–Wasserstein
geodesic [4]. Setting Z(t) := Wt (X, Y ) − X and E(t) := (Tt − I)X(Tt − I) ⪰ 0, direct
differentiation yields the exact Bures–Wasserstein velocity identity for all t ∈ (0, 1]:
t Z ′ (t) = t (T − I)XTt + Tt X(T − I) = (Tt − I)XTt + Tt X(Tt − I) = Z(t) + E(t).


(19)

Theorem 6 (Trace-Norm Monotonicity and Uniqueness of the Bures–Wasserstein Geodesic).
For every n ≥ 1 and every X, Y ∈ Pn , the Bures–Wasserstein geodesic Wt (X, Y ) = G1,t (X, Y )
satisfies global trace-norm (r = 1) distance monotonicity: t 7→ ∥Wt (X, Y )−X∥1 is non-decreasing
on [0, 1].
Consequently, combined with Theorem 4, among the entire family {Gp,t }p∈R , trace-norm
distance monotonicity (equivalently, trace-norm in-betweenness) holds for all n ≥ 1 if and only if
p = 1.
11


Proof. Fix X, Y ∈ Pn and t ∈ (0, 1]. Since E(t) = (Tt − I)X(Tt − I) ⪰ 0, its trace norm equals its
trace, which is precisely the squared Bures–Wasserstein distance between X and Wt = Wt (X, Y )
(since Tt = X −1 #Wt ):
2

1/2

∥E(t)∥1 = Tr (Tt − I)X(Tt − I) = dBW (X, Wt )2 ≤ Wt

− X 1/2 F ≤ ∥Wt − X∥1 = ∥Z(t)∥1 .
(20)
Here the first inequality is the Procrustes optimality of the Bures–Wasserstein metric,


dBW (X, Wt )2 =

1/2

min ∥Wt

U ∈U(n)

1/2

U − X 1/2 ∥2F ≤ ∥Wt

− X 1/2 ∥2F

(evaluating at U = I), and the second inequality is the classical Powers–Størmer inequality
∥A1/2 − B 1/2 ∥2F ≤ ∥A − B∥1 for all A, B ⪰ 0 [2, Theorem X.1.3].
Since ∥ · ∥1 is convex on Hn , its subdifferential at Z(t) is ∂∥ · ∥1 (Z(t)) = {G ∈ Hn :
∥G∥∞ ≤ 1, Tr(GZ(t)) = ∥Z(t)∥1 }, and the left Dini derivative of f (t) := ∥Z(t)∥1 satisfies
D− f (t) = minG∈∂∥·∥1 (Z(t)) Tr(GZ ′ (t)). For every G ∈ ∂∥ · ∥1 (Z(t)), combining (19) and (20)
yields
t Tr GZ ′ (t) = Tr GZ(t) +Tr GE(t) ≥ ∥Z(t)∥1 −∥G∥∞ ∥E(t)∥1 ≥ ∥Z(t)∥1 −∥E(t)∥1 ≥ 0.


Thus D− f (t) ≥ 0 for all t ∈ (0, 1], so f is non-decreasing on [0, 1]. Uniqueness of p = 1 follows
immediately from Theorem 4 applied at r = 1.
We now analyze the operator norm (r = ∞) and general unitarily invariant norms for the
Bures–Wasserstein geodesic Wt (X, Y ), establishing all-n global operator-norm monotonicity in
the Löwner-ordered regime Y ⪯ X, positive-part spectral domination and the t = 1− extremaleigenvector inequality when λmax (Y − X) = ∥Y − X∥∞ , and complete all-UIN monotonicity in
the qubit dimension n = 2.
Theorem 7 (Operator-Norm Regimes and Qubit All-UIN Bures–Wasserstein Monotonicity).
Let Wt (X, Y ) = G1,t (X, Y ) be the Bures–Wasserstein geodesic.
(a) (Positive-part domination and all-n operator-norm regimes) For every n ≥ 1 and X, Y ∈ Pn :
+
(i) Wt (X, Y ) ⪯ (1 − t)X + tY for all t ∈ [0, 1], hence λ+
k (Wt − X) ≤ t λk (Y − X) for all
k = 1, . . . , n.

(ii) If λmax (Y − X) = ∥Y − X∥∞ , then for every unit eigenvector v of Y − X with
eigenvalue ∥Y − X∥∞ , v ∗ W1′ (X, Y )v = ∥Y − X∥∞ + ∥X 1/2 (T − I)v∥22 ≥ ∥Y − X∥∞
(yielding D− |t=1 ∥Wt − X∥∞ ≥ ∥Y − X∥∞ whenever λmax (Y − X) > |λmin (Y − X)|).
(iii) If Y ⪯ X, then 0 ≺ T ⪯ I, Wt (X, Y ) ⪯ X for all t ∈ [0, 1], and the residual satisfies
the telescoping Lyapunov bound
(I − T ) X (I − T ) ⪯ ∥X − Y ∥∞ (I − T )(I + T )−1 ⪯ ∥X − Y ∥∞ I

(21)

(with strict inequality ≺ on the right whenever Y ̸= X), whence
D−

t=1

∥Wt (X, Y ) − X∥∞ ≥

2λmin (T )
∥X − Y ∥∞ ≥ 0
1 + λmin (T )

(strictly positive when Y ̸= X), and consequently t 7→ ∥Wt (X, Y ) − X∥∞ is globally
non-decreasing on [0, 1] for every Löwner-ordered pair Y ⪯ X.
(b) (Complete Qubit All-UIN Monotonicity, n = 2) For every X, Y ∈ P2 and every unitarily
invariant norm ||| · ||| on H2 , the map t 7→ |||Wt (X, Y ) − X||| is non-decreasing on [0, 1].

12


Proof. Part (a). (i) Expanding Wt (X, Y ) = ((1 − t)I + tT )X((1 − t)I + tT ) gives the exact
identity
(1 − t)X + tY − Wt (X, Y ) = t(1 − t) (T − I)X(T − I) ⪰ 0,
+
so Wt − X ⪯ t(Y − X), and Weyl’s monotonicity theorem gives λ+
k (Wt − X) ≤ tλk (Y − X).
′
∗
′
∗
(ii) By (19) at t = 1, W1 (X, Y ) = (Y − X) + (T − I)X(T − I), so v W1 v = v (Y − X)v +
1/2
∥X (T − I)v∥22 = ∥Y − X∥∞ + ∥X 1/2 (T − I)v∥22 .
(iii) If Y = T XT ⪯ X, then Part (a)(i) gives Wt (X, Y ) ⪯ (1 − t)X + tY ⪯ X for all t ∈ [0, 1],
so the Löwner ordering Yt ⪯ X is invariant along the geodesic. Conjugating T XT ⪯ X by X 1/2
gives (X 1/2 T X 1/2 )2 = X 1/2 T XT X 1/2 ⪯ X 2 ; by the Löwner–Heinz theorem (s 7→ s1/2 is operator
monotone), X 1/2 T X 1/2 ⪯ X, hence 0 ≺ T ⪯ I. For any ε ∈ (0, 1), set Tε := (1 − ε)T ≺ I.
Then Tε XTε = (1 − ε)2 Y ⪯ (1 − ε)2 X ⪯ X, so X − Tε XTε ⪰ 0 and µε := ∥X − Tε XTε ∥∞ =
λmax (X − Tε XTε ) → ∥X − Y ∥∞ as ε → 0+ . Since Tεk XTεk → 0 as k → ∞, telescoping gives

X =

∞
X

Tεk X − Tε XTε Tεk ⪯ µε


k=0

∞
X

Tε2k = µε (I − Tε2 )−1 .

k=0

Conjugating by (I −Tε ) yields (I −Tε )X(I −Tε ) ⪯ µε (I −Tε )(I +Tε )−1 ; letting ε → 0+ yields (21).
If Y = X, both sides are zero and D− |t=1 ∥Wt − X∥∞ = 0. If Y ̸= X, then µ := ∥X − Y ∥∞ > 0,
(I − T )(I + T )−1 ≺ I, and for every unit eigenvector v of X − Y with eigenvalue µ,


−v ∗ W1′ v = µ − v ∗ (I − T )X(I − T )v ≥ µ 1 −

1 − λmin (T )
1 + λmin (T )


=

2λmin (T )
µ > 0.
1 + λmin (T )

Since Wt (X, Y ) ⪯ X for all t ∈ [0, 1], semigroup rescaling (Theorem 1(a)) and Dini’s monotonicity
theorem yield global non-decreasingness of t 7→ ∥Wt (X, Y ) − X∥∞ on [0, 1].
Part (b). By Ky Fan’s dominance theorem [2, Theorem IV.2.2], for 2×2 matrices monotonicity
in every unitarily invariant norm is equivalent to monotonicity in both ∥ · ∥1 (already proved in
Theorem 6) and ∥ · ∥∞ . By Theorem 1(b), it suffices to prove D− |t=1 ∥Wt (X, Y ) − X∥∞ ≥ 0 for
all X, Y ∈ P2 ; if Y = X the derivative vanishes trivially, so assume Y ̸= X.
In the eigenbasis of T = diag(a,
b) (a, b > 0), write X = ( xc yc ) with x, y > 0 and s := |c|2 ∈

′
z11
(2ab−a−b)c
z11
(ab−1)c
and Z ′ := W1′ = (2ab−a−b)c
, where
′
(ab−1)c z22
z22
2
2
′
′
z11 = (a − 1)x, z22 = (b − 1)y, z11 = 2a(a − 1)x, z22 = 2b(b − 1)y. Let λ1 ≥ λ2 be the

[0, xy). Set Z := Y − X =

eigenvalues of Z. We exhaust all four cases:

• Case 1 (Tr Z ≥ 0, i.e., λ1 ≥ |λ2 |): If λ1 > −λ2 , Part (a)(ii) immediately yields D− |t=1 ∥Wt −
X∥∞ ≥ λ1 > 0. If λ1 = −λ2 > 0, then Tr Z = 0 and the active set contains both ±λ1 , so
we must check both v1∗ Z ′ v1 ≥ 0 (given by Part (a)(ii)) and −v2∗ Z ′ v2 ≥ 0, which is included
in Cases 3–4 below (Tr Z ≤ 0).
• Case 2 (Tr Z ≤ 0 and det Z ≥ 0): Both eigenvalues of Z are non-positive with Z =
̸ 0, so
Y ⪯ X and Y ̸= X, and Part (a)(iii) gives D− |t=1 ∥Wt − X∥∞ > 0.
• Case 3 (Tr Z ≤ 0, det Zp< 0, and Tr Z ′ ≤ 0): Here λ1 > 0 > λ2 with |λ2 | ≥ λ1 , so
∥Z∥1 = λ1 − λ2 = R := (Tr Z)2 − 4 det Z and |λ2 | = 12 (− Tr Z + R). Differentiating at
t = 1− gives
2

d
d
|λ2 (t)| = − Tr Z ′ +
∥Wt − X∥1 ≥ 0 + 0 = 0
dt t=1
dt t=1

by Theorem 6.
• Case 4 (Tr Z ≤ 0, det Z < 0, and T ′ := Tr Z ′ > 0): Since Tr Z ≤ 0 and Tr Z ′ > 0,
we cannot have a, b ≤ 1 (which gives Tr Z ′ ≤ 0) nor a, b ≥ 1 (which gives Tr Z ≥ 0).
′ > 0 > z ′ . Set
By symmetry, assume a > 1 > b > 0, so z11 > 0 > z22 and z11
22
13


2
R0 := z11
q − z22 = z11 + |z22 | ≥ 2z11 = 2(a − 1)x > 0 (since z11 + z22 ≤ 0) and

Rmax :=

R02 + 4(ab − 1)2 xy. Notice that

′
′
′
0 < T ′ = z11
+ z22
< z11
=
d
We need to prove 2R dt

q

t=1

2a
z11 < 2z11 ≤ R0 .
a+1

(22)

|λ2 (t)| = (Tr Z)T ′ − 2(det Z)′ − T ′ R ≥ 0, where R =

R02 + 4(ab − 1)2 s ∈ [R0 , Rmax ) (with Rmax the rank-one limit s → xy − ). Expand′ + z z ′ ) = (z − z )(z ′ − z ′ ) (verified in Lean 4.36.0 as
ing β := (Tr Z)T ′ − 2(z11 z22
22 11
11
22
11
22
thm_qubit_case4_identities) gives
q

f (s) := β + 4(ab − 1)(2ab − a − b) s − T ′ R02 + 4(ab − 1)2 s.
′ ) > 0. Assume ab ̸= 1 and set
If ab = 1, then R ≡ R0 and f (s) ≡ β − T ′ R0 = 2R0 (−z22
k := (2ab − a − b)/(ab − 1); substituting 4(ab − 1)2 s = R2 − R02 transforms f (s) into the
quadratic polynomial in R ∈ [R0 , Rmax ]:

q(R) := k R2 − T ′ R + (β − kR02 ).
′ | > 0. At the right endpoint (s = xy,
At the left endpoint, q(R0 ) = β − T ′ R0 = 2R0 |z22
rank-one X = uu∗ , Y = vv ∗ with S0 = ∥u∥2 , S1 = ⟨u, v⟩, S2 = ∥v∥2 ≤ S0 and S12 ≤ S0 S2 ),
we have


q(Rmax ) = 2 (S0 + S2 − Rmax )(S2 − S1 ) + 2S1 (S0 − S1 ) .
√
Since S1 ≤ S0 S2 ≤ S0 and S0 − S2 ≤ Rmax ≤ S0 + S2 : if S2 ≥ S1 , both terms are
non-negative; if S2 < S1 , then S0 + S2 − Rmax ≤ 2S2 and S0 ≥ S12 /S2 yield

q(Rmax ) ≥ 4 S2 (S2 − S1 ) + S1 (S0 − S1 ) ≥ 4


(S1 − S2 )2 (S1 + S2 )
≥ 0.
S2

We now check the four subcases for k:
(i) If k ≤ 0, then q ′ (R) = 2kR − T ′ < 0 on [R0 , Rmax ], so q(R) ≥ q(Rmax ) ≥ 0.
(ii) If ab < 1, then k = 1+ (a−1)(1−b)
> 1 > 21 , so by (22), q ′ (R0 ) = 2kR0 −T ′ > R0 −T ′ >
1−ab
0; thus q is strictly increasing on [R0 , Rmax ] and q(R) ≥ q(R0 ) > 0.
(iii) If ab > 1 and k ≥ 21 , then again q ′ (R0 ) = 2kR0 − T ′ ≥ R0 − T ′ > 0, so q(R) ≥
q(R0 ) > 0.
(iv) If ab > 1 and 0 < k < 12 , then q is convex with global minimum at R∗ := T ′ /(2k).
If R∗ ∈
/ (R0 , Rmax ), then min[R0 ,Rmax ] q = min{q(R0 ), q(Rmax )} ≥ 0. Suppose R∗ ∈
(R0 , Rmax ). Writing u := a − 1 > 0 and v := 1 − b ∈ (0, 1), the condition k > 0 with
ab > 1 gives 2ab − a − b > 0, hence b > 1/2; and k < 1/2 gives 3ab − 2a − 2b + 1 =
u − v − 3uv < 0, hence
v >

u
,
3u + 1

ab − 1 = u − v − uv <

2
u
3
2

xy
(since 3(ab−1) < 2(a+b−2) = 2(u−v) < 2u). Using R∗ −R0 < Rmax −R0 ≤ 2(ab−1)
R0
and T ′ < 2a(a − 1)x = 2(u + 1)ux, the drop from q(R0 ) to q(R∗ ) satisfies

1
1
q(R0 ) − q(R∗ ) = (T ′ − 2kR0 )(R∗ − R0 ) < T ′ (Rmax − R0 )
2
2
T ′ (ab − 1)2 xy
8 (u + 1)u3 x2 y
≤
<
,
R0
9
R0
14


whereas using b > 1/2, v > u/(3u + 1), and R0 ≥ 2(a2 − 1)x = 2u(u + 2)x gives
8u3 (u + 2)2 x2 y
4b(1 − b)R02 y
>
R0
(3u + 1)R0
2

9(u + 2)
8 (u + 1)u3 x2 y
=
> 3 q(R0 ) − q(R∗ ) ,
·
(u + 1)(3u + 1) 9
R0

q(R0 ) =

where 9(u+2)2 > 3(u+1)(3u+1) holds for all u ≥ 0 because 9(u+2)2 −3(u+1)(3u+1) =
24u + 33 > 0 (verified in Lean 4.36.0 as thm_qubit_case4_identities). Hence
q(R∗ ) > 23 q(R0 ) > 0.
This completes the proof of all-UIN monotonicity for n = 2.

7

Four Sharp Bures–Wasserstein Obstructions, Kubo–Ando
Contrast, and Open Conjecture

Why did the four-line trace-norm proof of Theorem 6 not directly lift to r = ∞ for n ≥ 3? The
next theorem pinpoints four sharp obstructions that already appear at n = 2, alongside the stark
contrast with the classical Kubo–Ando geometric mean X#t Y = X 1/2 (X −1/2 Y X −1/2 )t X 1/2 .
Theorem 8 (Sharp Structural Obstructions at p = 1 and Kubo–Ando Contrast).
(a) For the Bures–Wasserstein geodesic Wt (X, Y ) = G1,t (X, Y ) on P2 :
(i) Löwner in-betweenness fails: X ≺ Y does not imply W1/2 (X, Y ) ⪰ X (W09a: taking
X = ( 52 21 ) and T = diag(2, 10) yields Y − X ≻ 0 while v T (W1/2 − X)v < 0 for
v = (5, −2)T ).
(ii) Pointwise singular-value domination fails: σ2 (W1/2 − X) > σ2 (Y − X) occurs (W09bc:
X = ( 94 42 ), T = diag(2, 10) gives σ2 (W1/2 − X) ≈ 2.530 > 2 > 1.895 ≈ σ2 (Y − X)).
(iii) One-sided negative-eigenvalue domination fails: on the same pair W09bc, λmax (X −
W1/2 ) > 2 > λmax (X − Y ) > 0.
(iv) Residual and symmetrized-midpoint operator-norm bounds fail: with E := (T −
I)X(T − I) and S := 21 (T X + XT ),
√
∥E∥∞
∥S − X∥∞
1+ 2
sup
= 2,
sup
≥
≈ 1.2071,
2
X,Y ∈P2 , X̸=Y ∥Y − X∥∞
X,Y ∈P2 , X̸=Y ∥Y − X∥∞
achieved asymptotically along Tm = diag(m, 1/m), Xm =


1
m
m m2 +1


(m → ∞;

6
certified at m = 500 in W09d with ∥E∥∞ > 19
10 ∥Y −X∥∞ and ∥S−X∥∞ > 5 ∥Y −X∥∞ ).

(b) (Kubo–Ando Euclidean failure) Unlike every optimal-transport mean Gp,t with p ∈ [−2, 2],
the Kubo–Ando geometric mean X#1/2 Y fails Frobenius (r = 2) in-betweenness already at


1 −1
2
2
1 ), B = 1
n = 2 (W10): with A = ( 11 10
2 −1 2 , X = A , Y = AB A, and X#1/2 Y = ABA,
we have
369
2743
∥X#1/2 Y − X∥2F =
= 184.5 > 171.4375 =
= ∥Y − X∥2F .
2
16

Proof. Parts (a)(i)–(iii) and (b) are verified by direct exact rational matrix arithmetic on the
stated witnesses (W09a, W09bc, W10, all kernel-checked in Lean 4.36.0). For (a)(iv), along
1
m
Tm = diag(m, 1/m) and Xm = m
m2 +1 ∈ P2 , direct computation gives
!

−2

m

(Ym − Xm ) →

1 0
,
0 −1

!

−2

m

Em →

1 −1
,
−1 1
15

−2

m

(Sm − Xm ) →

0 1/2
1/2 −1

!


(a) Euclidean Critical Window p ∈ [−2, 2] (W01, n = 2)

‖Ft(X, Y) − X‖r/‖Y − X‖r

−10
−20
−30
−40

p = 0 (SGM)
p = 1 (BW)

−50

0.90
0.85

r = 1 on W05a (max > 1.033)

r = 2 on W05a (monotone ≤ 1)

0.80

p = 2 (critical)

p = 3 (W01 violation)

0.995

0.95

0.996

0.997

0.998

0.999

r = 4 on W05b ( > 1 at t = 1/2)

r = ∞ on W05c ( > 1 at t = 1/2)

0.75
0.0

1.000

0.2

0.4

0.6

0.8

t

t

(c) n = 3 Trace-Norm Breakdown for p > 1 vs. BW p = 1

(d) Kubo–Ando Failure vs. Transport Monotonicity (W10)

1.0

p = 1 (BW): strictly ≤ 1

2.5

p = 2 (W07a): overshoots > 1

1.0

p = 3/2 (W08, rescaled 104 × ): > 1

2.0

‖γt(X, Y) − X‖F/‖Y − X‖F

(‖Gp, t − X‖F/‖Y − X‖F − 1) × 104
(‖Gp, t − X‖1/‖Y − X‖1 − 1) (scaled)

1.00

0

−60

(b) Fiedler–Pták (p = 0) Unique r = 2 Singularity (W05)

1.05

10

1.5
1.0
0.5
0.0

−0.5

0.8
0.6
0.4
Kubo–Ando X#tY (W10: 1.037 at t = 1/2)
Bures–Wasserstein Wt(X, Y) ( ≤ 1)
Fiedler–Pták Ft(X, Y) ( ≤ 1)

0.2

−1.0
−1.5
0.00

0.25

0.50

1 − t (×10

0.75
−6

1.00

1.25

for p = 1, 2; ×10

−10

1.50

1.75

for p = 3/2)

0.0
0.0

2.00

0.2

0.4

0.6

0.8

1.0

t

Figure 2: Exact normalized distance trajectories t 7→ ∥Gp,t (X, Y ) − X∥r /∥Y − X∥r on certified
witnesses. (a) Euclidean critical window on W01: p ∈ {0, 1, 2} stay strictly ≤ 1 while p = 3
overshoots > 1. (b) Unique r = 2 singularity of Fiedler–Pták (p = 0) on W05: r = 1, 4, ∞ all
overshoot > 1 while r = 2 stays monotone. (c) n = 3 trace-norm breakdown for p > 1 (W07a,
W08) versus strict monotonicity at p = 1. (d) Kubo–Ando X#t Y overshooting ∥Y − X∥F on
W10 while Wt and Ft stay monotone.
√

as m → ∞, whose operator norms are 1, 2, and 1+2 2 , respectively. For the matching upper
bound on P2 , since E ⪰ 0 and the trace-norm bound of Theorem 6 gives ∥E∥1 = dBW (X, Y )2 ≤
∥Y − X∥1 , we obtain ∥E∥∞ ≤ ∥E∥1 ≤ ∥Y − X∥1 ≤ 2∥Y − X∥∞ , establishing the exact equality
supX,Y ∈P2 , X̸=Y ∥E∥∞ /∥Y − X∥∞ = 2.
Despite the four obstructions of Theorem 8(a), exhaustive multi-start optimization across
n ∈ {2, 3, 4, 5}, Schatten exponents r ∈ {1, 1.5, 2, 3, 4, 8, ∞}, and all Ky Fan k-norms (1 ≤ k ≤ n)
finds zero violations for the Bures–Wasserstein geodesic Wt (X, Y ). We therefore formulate the
following open conjecture.
Conjecture 1 (Bures–Wasserstein All-UIN Distance Monotonicity for n ≥ 3). For every n ≥ 3,
every X, Y ∈ Pn , and every unitarily invariant norm ||| · ||| on Hn , the map t 7→ |||Wt (X, Y ) − X|||
is non-decreasing on [0, 1]. In particular, for r = ∞, by Theorem 1(b) and Theorem 7(a)(ii),
operator-norm monotonicity reduces to the single extremal-eigenvector inequality
Re v ∗ XT v


≥ v ∗ T XT v

for every unit eigenvector v of X − T XT corresponding to λmax (X − T XT ) = ∥X − T XT ∥∞ > 0.

16


(a) Bures–Wasserstein (p = 1): Valid Norms vs. Obstructions
In-betweenness ceiling (= 1)

1.992

2.00
1.75
1.50

1.335

1.25

1.204

1.00
0.75
0.50

0.327

0.319

0.25
0.00

1.1

Normalized quadratic margin q(R)/q(R0)

Ratio relative to endpoint difference

2.25

1.0
0.9
0.8
0.7
0.6
0.5
0.0

Trace norm Operator norm Midpoint
Small s.v.
BW residual
‖ΔW‖1/‖ΔY‖1
‖ΔW‖∞/‖ΔY‖∞
‖S − X‖∞/‖ΔY‖∞ σ2(ΔW)/σ2(ΔY)
‖E‖∞/‖ΔY‖∞
(W09bc, Thm 6)(W09bc, Thm 7b) (W09d, Thm 8) (W09bc, Thm 8) (W09d, Thm 8)

(b) Qubit (n = 2) All-UIN Proof: Case-4 Quadratic Margin

W12: a = 3, b = 0.61, y = 15 (k = 5/83)
a = 4, b = 0.56, y = 25 (k = 0.39)
a = 2, b = 0.72, y = 7 (k = 0.36)
a = 10, b = 0.52, y = 140 (k = 0.029)
Proved universal Case-4 floor (q(R * )/q(R0) > 2/3)

0.2

0.4

0.6

0.8

Normalized spectral gap (R − R0)/(Rmax − R0) ∈ [0, 1]

1.0

Figure 3: (a) Comparison of valid Bures–Wasserstein norms (r = 1, 2, ∞ ≤ 1, Theorems 6
and 7) against three
√ sharp obstructions (Theorem 8, W09bc and W09d): symmetrized midpoint
(1.204 → (1 + 2)/2), smaller singular value (1.335), and BW residual (1.992 → 2). (b)
Normalized Case-4 quadratic margin q(R)/q(R0 ) on [R0 , Rmax ] from the qubit all-UIN proof
(Theorem 7(b), W12), staying strictly above the proved universal floor 2/3.

8

Three-Layer Certificate-First Verification Architecture

Every counterexample, finite-t violation, and algebraic identity in this paper is backed by an
independent multi-layer verification artifact suite:
1. Layer 1 (Zero-Float Exact-Q Verifier): The script verify_zero_float.py uses only
Python’s standard library (fractions.Fraction, json, hashlib, pathlib) with zero
floating-point constants, zero float calls, and zero numerical/symbolic library imports,
audited mechanically to AST = (0, 0, 0, 0). It verifies 12/12 exact-Q certificates (W01–W12,
Table 1), including certified finite-t violations via exact integer-bisection root bracketing
and Weyl perturbation bounds, writing MANIFEST.json.
2. Layer 2 (Adversarial Test Suite): The suite tests/test_adversarial.py executes
25/25 tests under pytest -q -W error, including 50-digit mpmath cross-checks of W07–
W08, randomized verification of Theorems 1–7, and 5 red negative controls confirming that
non-PD matrices, asymmetric matrices, swapped norm bounds, invalid eigenvalue brackets,
and valid p ∈ [−2, 2] parameters are rejected.
3. Layer 3 (Lean 4.36.0 Formalization): Compiling TransportMeansCert.lean and
AuditAxioms.lean with -DwarningAsError=true using only Init certifies 19/19 theorems: 9 universal matrix and algebraic theorems over arbitrary Int and Sym2 inputs
(axioms: exactly [propext, Quot.sound] for all 9, with zero Classical.choice, zero
sorryAx, and zero native_decide) together with 10 kernel-checked matrix witness theorems covering W01–W03, W05–W06, and W09–W10 (strictly zero axioms).

9

Conclusion

By unifying the Bures–Wasserstein geodesic (p = 1) and the Fiedler–Pták spectral geometric
mean (p = 0) inside the optimal-transport congruence power family Gp,t (X, Y ) = Tp,t XTp,t ,
we have mapped the (p, r) geometric monotonicity phase diagram across all Schatten norms
and Euclidean angles, leaving only the n ≥ 3, p = 1, r ∈
/ {1, 2} segment open (Conjecture 1).
The resulting phase structure is extraordinarily rigid: Euclidean distance monotonicity holds
17


Table 1: Summary of the 12 exact-Q certificates (verify_zero_float.py) and 19 audited
Lean 4.36.0 theorems (TransportMeansCert.lean). All witness matrices are verified positive
definite by Sylvester’s criterion over Q and Z.
ID

Theorem

(p, r, n)

Certified Property

Lean Theorem

Ax.

W01
W02
W03
W04
W05
W06
W07
W08
W09
W10
W11
W12

Thm 2(b)
Thm 2(b)
Thm 3(c)
Thm 3(c)
Thm 4(a)
Thm 4(a)
Thm 4(b)
Thm 4(b)
Thm 8(a)
Thm 8(b)
Thms 1–3,6
Thm 7(b)

(3, 2, 2)
(−3, 2, 2)
(3, ∠, 3)
(−3, ∠, 3)
(0, {1, 4, ∞}, 2)
(1/2, {1, 4, ∞}, 2)
(2, {1, 4, ∞}, 3)
(3/2, {1, ∞}, 3)
(1, obstr., 2)
(#, 2, 2)
3 × 3 / all Z
(1, UIN, 2)

⟨Z, Z ′ ⟩F < 0 & finite-t r = 2 failure
⟨Z, Z ′ ⟩F < 0 & finite-t r = 2 failure
∆ang < 0 & finite-t cosine failure
∆ang < 0 & finite-t cosine failure
t = 1/2 SGM failures (r = 1, 4, ∞)
Polynomial G1/2,t failures (r = 1, 4, ∞)
Finite-t r = 1, ∞ & Tr(Z 3 Z ′ ) < 0
Finite-t r = 1, ∞ in (1, 2) window
Löwner, σ2 , λmax , ∥E∥∞ , ∥S − X∥∞
Kubo–Ando 369
> 2743
(r = 2)
2
16
SOS, rescaling, semigroup, velocity
Case-4 identities & q(R∗ ) > 32 q(R0 )

cert_W01_euclid_p3
cert_W02_euclid_pm3
cert_W03_angle_p3
exact-Q + W02 dual
cert_W05a, cert_W05bc
cert_W06a_phalf_r1
exact-Q + 50d mpmath
exact-Q + 50d mpmath
cert_W09a/bc/d (3)
cert_W10_kubo_ando_r2
8 universal Lean thms
thm_qubit_case4_id.

none
none
none
–
none
none
–
–
none
none
p,Q
p,Q

Note: p,Q denotes Lean 4.36.0 axioms [propext, Quot.sound] with 0 Classical.choice, 0 sorryAx, and 0
native_decide.

precisely on p ∈ [−2, 2], Euclidean angle monotonicity exhibits a sharp n = 2 → 3 dimension
transition across |p| = 2, every non-Euclidean Schatten norm r ̸= 2 breaks down for every p =
̸ 1
(at n = 2 for p < 1 and at n = 3 for p > 1), and trace-norm monotonicity uniquely singles out
the Bures–Wasserstein geodesic p = 1 in all dimensions. Proving or refuting Conjecture 1 for
n ≥ 3 remains a compelling open problem at the boundary of matrix optimal transport and
unitarily invariant norm theory.

References
[1] K. M. R. Audenaert, In-betweenness, a geometrical monotonicity property for operator means,
Linear Algebra Appl. 438 (2013), no. 4, 1769–1778.
[2] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, vol. 169, Springer, New York,
1997.
[3] R. Bhatia, Positive Definite Matrices, Princeton Series in Applied Mathematics, Princeton
University Press, 2007.
[4] R. Bhatia, T. Jain, and Y. Lim, On the Bures–Wasserstein distance between positive definite
matrices, Expo. Math. 37 (2019), no. 2, 165–191.
[5] T. H. Dinh, R. Dumitru, and J. A. Franco, Some geometric properties of matrix means with
respect to different distance functions, Positivity 24 (2020), 1419–1434 (arXiv:1910.04833).
[6] R. Dumitru and J. A. Franco, Geodesic in-betweenness for means of several matrices, Linear
Algebra Appl. 644 (2022), 1–15.
[7] R. Dumitru, J. A. Franco, and S. Kim, In-betweenness and Heinz mean inequalities, Banach
J. Math. Anal. 19 (2025), Article 38.
[8] M. Fiedler and V. Pták, A new positive definite geometric mean of two positive definite
matrices, Linear Algebra Appl. 251 (1997), 1–20.
[9] L. Gan and T.-Y. Tam, Order relations and inequalities for the weighted spectral geometric
mean and Wasserstein mean, Linear Multilinear Algebra 72 (2024), 2158–2176.

18


[10] S. Kim and H. Lee, Relative operator entropy related with the spectral geometric mean, Anal.
Math. Phys. 5 (2015), 233–240.

19

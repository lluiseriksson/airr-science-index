# Wick Creation-Operator Positivity, Universal All-Order Permanent-Minor Spectral Bounds, and Bilinear Resolution of Lavi's Conjecture for Asymmetric Two-Block Characters (S_{n-r} x S_r, 1 x sgn)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1BW734MQEM9MBBD2/](https://airr.science/papers/ARR-2026-1BW734MQEM9MBBD2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1BW734MQEM9MBBD2/ARR-2026-1BW734MQEM9MBBD2-v1.pdf](https://airr.science/papers/ARR-2026-1BW734MQEM9MBBD2/ARR-2026-1BW734MQEM9MBBD2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1BW734MQEM9MBBD2` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra
- **Keywords:** permanents, permanent minors, Wick theorem, Bargmann-Fock space, Lavi quadratic permanent inequality, Lieb permanental dominance conjecture, Young subgroups, hyperoctahedral group, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261bw734mqem9mbbd2.v1](https://n2t.net/ark:/77985/a1arr20261bw734mqem9mbbd2.v1)

## How to Cite

> Lluis Eriksson (2026). Wick Creation-Operator Positivity, Universal All-Order Permanent-Minor Spectral Bounds, and Bilinear Resolution of Lavi's Conjecture for Asymmetric Two-Block Characters (S_{n-r} x S_r, 1 x sgn). AIRR.SCIENCE, ARR-2026-1BW734MQEM9MBBD2 (v1). https://airr.science/papers/ARR-2026-1BW734MQEM9MBBD2/

```bibtex
@article{arr_2026_1bw734mqem9mbbd2,
  author  = {Lluis Eriksson},
  title   = {{Wick Creation-Operator Positivity, Universal All-Order Permanent-Minor Spectral Bounds, and Bilinear Resolution of Lavi's Conjecture for Asymmetric Two-Block Characters (S_{n-r} x S_r, 1 x sgn)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1BW734MQEM9MBBD2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1BW734MQEM9MBBD2/},
}
```

## Abstract

Yair Lavi's December 2026 generalized quadratic permanent conjecture asserts that for every order n >= 1, every subgroup H <= S_n, every linear character chi: H -> C^x, and every pair of Hermitian positive semidefinite matrices A, B in H_n^+(C), det(A) det(B) <= C_{H,chi}(A, B) <= per(A) per(B). Prior records ARR-2026-01KXW9BETB8EMV9X and ARR-2026-4PRJVRCBFA99BVR0 resolved the symmetric two-block characters 1 x 1 and sgn x sgn on S_{n-r} x S_r (every (n, r) for 1 x 1, and r in {2, 3} across all n plus n >= 8r for sgn x sgn), leaving the asymmetric mixed-sign characters 1 x sgn and sgn x 1 open for n >= 6, together with the r >= 4 permanent-minor spectral lower bound problem. Here we resolve both problems via a Bargmann-Fock Wick creation-operator framework yielding five interlocking theorems at arbitrary matrix rank: (1) Exact two-term truncation, singular-block vanishing, and bidegree Schur expansion: For every n >= 2, every 1 <= r <= n - 1, and all A, B in H_n^+(C), every double coset D_t (t >= 2) of S_{n-r} x S_r in S_n vanishes identically under 1 x sgn, giving C_{S_{n-r} x S_r, 1 x sgn}(A, B) = S_0^{1 x sgn}(A) S_0^{1 x sgn}(B) + S_1^{1 x sgn}(A) S_1^{1 x sgn}(B) / (r (n - r)). Whenever det(A[J]) = 0, both S_0 and S_1 vanish; whenever G = A[J] > 0, orthogonal Schur factorization produces bidegree polynomials F_k in Sym^{p-k}(C^{d_1}) tensor Sym^k(C^r) (p = n - r) simultaneously expanding S_0, -S_1, and per(A). (2) Wick creation-operator positivity and affine-convex master criterion: Normal ordering on F(C^r) yields a_r... a_1 a_1^dag... a_r^dag = per(G) Id + dGamma((B^* PerMinor(G) B)^T) + sum_{m=0}^{r-2} O_m with every O_m >= 0 by permanental compound positivity. Consequently, Phi_p(G):= (per(G) + p lambda_min(G^{1/2} PerMinor(G) G^{1/2})) / det(G) >= sqrt(1 + p/r) across correlation matrices G in H_r^+(C) implies the full bilinear inequality C_{S_p x S_r, 1 x sgn}(A, B) <= per(A) per(B) at arbitrary rank. (3) Two universal all-r spectral lower bounds on PerMinor(G): For every r >= 2 and correlation matrix G = I_r + E in H_r^+(C) with lambda = lambda_min(G) > 0 and eta = ||E||_F, a six-line Bargmann-Fock w-subset telescoping identity proves PerMinor(G) >= C_max(r, lambda)^{-1} I_r >= (4 lambda / (r^2 - (r^2 - 4) lambda)) I_r >= (4 lambda / r^2) I_r (resolving the r >= 4 open problem of ARR-2026-4PRJVRCBFA99BVR0), while a cycle-generating-function permanent bound via Schur's inequality proves the dimension-free bound PerMinor(G) >= (1 - eta e^{-eta}/(1-eta)^2) I_r (eta < 1) paired with -ln det(G) >= eta^2 / (2(1 + eta)). (4) Complete bilinear resolution across four infinite families and all n <= 24: Combining sharp bounds Phi_k(G) >= sqrt(2k + 1) (r = 2) and ab >= 16/81 > 1/6 (r = 3) with our two all-r spectral estimates resolves C_{S_{n-r} x S_r, 1 x sgn}(A, B) <= per(A) per(B) (and sgn x 1) at arbitrary rank for: all n >= 3 with r in {1, 2, 3}; all n >= p + 1 with p = n - r in {1, 2, 3, 4, 5, 6}; all n >= 2 with r >= 8p (single rational threshold eta_0 = 43/100); and every two-block partition up to n <= 24. All four linear characters of every two-block Young subgroup are now unconditionally resolved for all n >= 2 with min(r, n - r) in {1, 2, 3}, including all 10/10 two-block Young characters at n = 6 and 10/10 at n = 7. (5) Wedderburn multiplicity-free spectral analysis, order-6 hyperoctahedral structure, and exact Q[i] sharp obstructions: We prove C_{H,1}(A) <= per(A)^2 iff d_{H,1}(A) <= per(A) for every subgroup H <= S_n having two double cosets in S_n (such as PGL_2(5) <= S_6), establish multiplicity-freeness of all four linear characters of S_2 wr S_3 <= S_6 and rank <= 2 vanishing of (S_2 wr S_3, chi_block * sgn), and exhibit three explicit Q[i] obstructions: double-coset negativity S_{(3)}(V_neg) = -192 < 0 on S_2 wr S_3; the regular-octahedron CP^1 rank-2 witness giving lambda_max(rho_{(3,3)}(T_A))/per(A) = 7/5 > 1; and the complex-vs-real ratio separation 12/5 = 2.4 < sqrt(6) at (k, r) = (2, 2). All results are verified across four reproducible layers: 12 zero-float exact-Q[i] certificates (W01-W12, AST=(0,0,0,0)), 28/28 adversarial pytest -W error checks, 31/31 pure Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 Quot.sound, 0 warnings), and SHA-256 manifest provenance.

## Full Text

AIRR.SCIENCE · ARR-2026-1BW734MQEM9MBBD2 v1 [Mathematics] 13 Dec 2026

Wick Creation-Operator Positivity, Universal
All-Order Permanent-Minor Spectral Bounds, and
Bilinear Resolution of Lavi’s Conjecture for
Asymmetric Two-Block Characters (Sn−r × Sr , 1 ⊗ sgn)
Lluis Eriksson∗
December 13, 2026

Abstract
Yair Lavi’s December 2026 generalized quadratic permanent conjecture asserts that for
every order n ≥ 1, every subgroup H ≤ Sn , every linear character χ : H → C× , and every
pair of Hermitian positive semidefinite matrices A, B ∈ H+
n (C),
det(A) det(B) ≤ CH,χ (A, B) ≤ per(A) per(B).
Prior papers ARR-2026-01KXW9BETB8EMV9X and ARR-2026-4PRJVRCBFA99BVR0 resolved the
symmetric two-block characters 1 ⊗ 1 and sgn ⊗ sgn on Sn−r × Sr (every (n, r) for 1 ⊗ 1,
and r ∈ {2, 3} across all n plus n ≥ 8r for sgn ⊗ sgn), leaving the asymmetric mixed-sign
characters 1 ⊗ sgn and sgn ⊗1 open for n ≥ 6, together with the r ≥ 4 permanent-minor
spectral lower bound problem. Here we resolve both problems by introducing a Bargmann–
Fock Wick creation-operator framework that yields five interlocking theorems at arbitrary
matrix rank:
1. Exact two-term truncation, singular-block vanishing, and bidegree Schur expansion: For
every n ≥ 2, every 1 ≤ r ≤ n−1, and all A, B ∈ H+
n (C), every double coset Dt (t ≥ 2) of
Sn−r × Sr in Sn vanishes identically under 1 ⊗ sgn, yielding the exact two-term bilinear
formula CSn−r ×Sr ,1⊗sgn (A, B) = S01⊗sgn (A)S01⊗sgn (B)+S11⊗sgn (A)S11⊗sgn (B)/(r(n−r)).
Whenever det(A[J]) = 0, both S01⊗sgn (A) and S11⊗sgn (A) vanish; whenever G = A[J] ≻
0, orthogonal Schur factorization produces bidegree polynomials Fk ∈ Symp−k (Cd1 ) ⊗
Symk (Cr ) (p = n − r) simultaneously expanding S01⊗sgn (A), −S11⊗sgn (A), and per(A).
2. Wick creation-operator positivity and affine-convex master criterion: For any B ∈
GLr (C) with G = BB ∗ ≻ 0, normal ordering on F(Cr ) gives ar · · · a1 a†1 · · · a†r =
Pr−2
per(G) Id + dΓ((B ∗ PerMinor(G)B)T ) + m=0 Om with every Om ⪰ 0 by permanental compound positivity. Consequently, if the diagonal-scaling-invariant spectral functional
Φp (G) := (per(G) + p λmin (G1/2 PerMinor(G)G1/2 ))/ det(G) satisfies
p
Φp (G) ≥ 1 + p/r for all correlation matrices G ∈ H+
r (C), then the full bilinear inequality CSp ×Sr ,1⊗sgn (A, B) ≤ per(A) per(B) holds unconditionally at arbitrary rank.
3. Two universal all-r spectral lower bounds on PerMinor(G): For every r ≥ 2 and every
correlation matrix G = Ir + E ∈ H+
r (C) with λ = λmin (G) > 0 and η = ∥E∥F , an
exact six-line Bargmann–Fock w-subset telescoping identity proves PerMinor(G) ⪰
Cmax (r, λ)−1 Ir ⪰ r2 −(r4λ2 −4)λ Ir ⪰ 4λ
r 2 Ir (resolving the r ≥ 4 open problem of ARR-20264PRJVRCBFA99BVR0), while a cycle-generating-function permanent bound proves the
dimension-free estimate PerMinor(G) ⪰ (1 − ηe−η /(1 − η)2 )Ir (η < 1) paired with
− ln det(G) ≥ η 2 /(2(1 + η)).
∗
Independent Researcher. Correspondence: editor@airr.science. Computational verification, exact-Q[i]
certificate synthesis, and pure Init-only Lean 4.36.0 formalization were carried out with assistance from Google
Antigravity; every mathematical proof, formal theorem, and certificate was independently verified and audited by
the author.

1


4. Complete bilinear resolution
√ across four infinite families and all n ≤ 24: Combining the
sharp bounds Φk (G) ≥ 2k + 1 (r = 2) and ab ≥ 16/81 > 1/6 (r = 3) with our two
all-r spectral estimates proves CSn−r ×Sr ,1⊗sgn (A, B) ≤ per(A) per(B) (and by block
swap, sgn ⊗1) at arbitrary rank for: (i) all n ≥ 3 with r ∈ {1, 2, 3}; (ii) all n ≥ p + 1
with p = n − r ∈ {1, 2, 3, 4, 5, 6}; (iii) all n ≥ 2 with r ≥ 8p (single rational threshold
η0 = 43/100); and (iv) every two-block partition (n − r, r) with n ≤ 24. In particular,
all four linear characters of every two-block Young subgroup are now unconditionally
resolved at arbitrary rank for every n ≥ 2 with min(r, n − r) ∈ {1, 2, 3}, including all
10/10 two-block Young characters at n = 6 and all 10/10 at n = 7.
5. Wedderburn multiplicity-free spectral analysis, order-6 hyperoctahedral structure, and
exact rational obstructions: For any subgroup H ≤ Sn having two double cosets in
Sn (equivalently IndSHn (1) = V(n) ⊕ Vλ with Vλ irreducible, such as PGL2 (5) ≤ S6 ),
we prove the exact equivalence CH,1 (A) ≤ per(A)2 ⇐⇒ dH,1 (A) ≤ per(A); we prove
multiplicity-freeness of all four linear characters of S2 ≀ S3 ≤ S6 and exact rank-≤ 2
vanishing of (S2 ≀ S3 , χblock · sgn); and we exhibit three explicit Q[i] sharp obstructions:
double-coset negativity S(3) (Vneg ) = −192 < 0 on S2 ≀ S3 ; the regular-octahedron CP1
rank-2 witness achieving λmax (ρ(3,3) (TA ))/ per(A) = 7/5 > 1; and the complex-vs-real
√
permanent ratio separation 12/5 = 2.4 < 6 at (k, r) = (2, 2).
All results are verified across four reproducible layers: 12 zero-float exact-Q[i] certificates (W01–
W12, AST (0, 0, 0, 0)), 28/28 adversarial pytest -W error checks with red negative controls,
31/31 pure Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 Quot.sound,
0 warnings), and SHA-256 manifest provenance paired with publication figures.

1

Introduction and Main Results

Let H+
matrices. For a subn (C) denote the cone of n × n complex Hermitian positive semidefinite
P
×
−1
group H ≤ Sn and a linear character χ : H → C , let eH,χ := |H|
χ(h) h ∈ C[Sn ] be the
h∈H
P
Q
corresponding orthogonal idempotent in the group algebra, and let TA := σ∈Sn ni=1 Ai,σ(i) σ ∈
C[Sn ] be the Schur–Marcus element associated with A ∈ H+
n (C). In December 2026, Yair Lavi [1]
introduced the bilinear matrix functional
CH,χ (A, B) := |H|

X

eH,χ TA eH,χ σ eH,χ TB eH,χ σ = |H| τreg eH,χ TA eH,χ TB


(1)

σ∈Sn

(writing CH,χ (A) := CH,χ (A, A) on the diagonal) and formulated the generalized quadratic
permanent conjecture unifying Lieb’s permanental dominance conjecture [2], Chollet’s inequality,
and his earlier quadratic permanent inequality:
det(A) det(B) ≤ CH,χ (A, B) ≤ per(A) per(B)

(∀ A, B ∈ H+
n (C)).

(2)

The lower bound det(A) det(B) ≤ CH,χ (A, B) follows directly from Schur’s theorem [4] via
det(A) ≤ dH,χ (A) when χ = sgn |H and positivity of the group-algebra trace, whereas the upper
bound CH,χ (A, B) ≤ per(A) per(B) had been verified in [1] only through order n ≤ 5.
In our preceding series [5, 6, 7, 8], we systematically attacked (2) at arbitrary order n ≥ 6
and arbitrary matrix rank:
• ARR-2026-5C8MZJ2RE69Z7TGR and ARR-2026-48Z2E97PM78148P1 [5, 6] resolved pointstabilizer characters (Sn−1 × S1 , χ), alternating point stabilizers (An−1 , 1), and Bargmann–
Fock block-diagonal families across all n ≥ 2.
• ARR-2026-01KXW9BETB8EMV9X [7] established partial-trace positivity of the first two-block
coupling permanent and proved the full bilinear inequality for all trivial two-block Young
subgroups (Sn−r × Sr , 1 ⊗ 1) and wreath products (Sr ≀ S2 , 1) across all n and r.

2


• ARR-2026-4PRJVRCBFA99BVR0 [8] introduced a principal-submatrix PSD polynomial decomposition of the permanent-minor matrix PerMinor(B) (defined in adjugate-aligned
indexing by PerMinor(B)ji := per(B(i|j))), resolving (Sn−r × Sr , sgn ⊗ sgn) for r ∈ {2, 3}
at all n ≥ 2r, for all r ≥ 2 with n ≥ 8r, and resolving (S3 ≀ S2 , sgn) at n = 6.
Two glaring gaps remained at the close of [8]: (a) the asymmetric mixed-sign two-block
characters (Sn−r ×Sr , 1⊗sgn) and (Sn−r ×Sr , sgn ⊗1) were completely open at n ≥ 6 (preventing
complete closure of S4 × S2 and S3 × S3 even at order 6); and (b) no general spectral lower
bound PerMinor(G) ⪰ cr λmin (G)Ir was known for correlation matrices of size r ≥ 4 without
exponential decay in r.
The present paper resolves both gaps simultaneously. The key structural discovery is that
whereas (Sn−r × Sr , 1 ⊗ 1) and (Sn−r × Sr , sgn ⊗ sgn) involve all min(r, n − r) + 1 double
cosets D0 , . . . , Dmin(r,n−r) , the asymmetric character 1 ⊗ sgn annihilates every double coset Dt
with t ≥ 2 identically (Theorem 2.1). Combining the resulting two-term Schur-complement
bidegree expansion with normal ordering (Wick’s theorem) in Bargmann–Fock space reduces
the full bilinear conjecture
for (Sp × Sr , 1 ⊗ sgn) to a single diagonal-scaling-invariant spectral
p
inequality Φp (G) ≥ 1 + p/r on r × r correlation matrices (Theorem 3.1). We then prove
two complementary all-r spectral lower bounds on PerMinor(G) (Theorem 4.1)—one global in
λ = λmin (G) via a six-line Bargmann–Fock w-subset telescoping identity, and one completely
dimension-free in ∥E∥F via cycle generating functions—closing four infinite all-order families
plus every two-block partition up to order n = 24 (Theorem 5.1). Finally, we chart the remaining
order-6 frontier via Wedderburn multiplicity-free spectral analysis and three exact Q[i] sharp
obstructions (Theorem 6.1).

2

Exact Two-Term Truncation and Bidegree Bargmann–Fock
Expansion

Throughout, fix n ≥ 2, 1 ≤ r ≤ n − 1, and p := n − r, with block partition I := {1, . . . , p}
∼ Sp × Sr . We use the adjugate-aligned convention
and J := {p + 1, . . . , n} so H := SI × SJ =
PerMinor(M )ji := per(M (i|j)) (matching adj(M )ji := (−1)i+j det(M (i|j)) and [7, 8]), so that
d
Tr(PerMinor(M ) X) = dt
and PerMinor(G) is Hermitian positive semidefinite
per(M + tX)
for every G ∈ H+
r (C).

t=0

Theorem 2.1 (Exact Two-Term Truncation, Singular-Block Vanishing, and Bidegree Schur
Expansion).
1. (Exact two-term truncation and bilinear formula.) For every n ≥ 2, every 1 ≤ r ≤ n − 1,
and all A, B ∈ H+
n (C) of arbitrary rank, every double coset Dt = {σ ∈ Sn : |σ(J) ∩ I| = t}
with t ≥ 2 satisfies (eH,1⊗sgn TA eH,1⊗sgn )σ = 0 identically. Only t = 0 and t = 1 survive,
yielding
CSp ×Sr ,1⊗sgn (A, B) = S01⊗sgn (A) S01⊗sgn (B) +
where

S11⊗sgn (A) S11⊗sgn (B)
,
pr

S01⊗sgn (A) = per(A[I]) det(A[J]) ≥ 0,
S11⊗sgn (A) = − Tr PerMinor(A[I]) A[I, J] adj(A[J]) A[J, I] ≤ 0.


(3)

(4)

1⊗sgn
2. (Singular-block vanishing.) If A ∈ H+
(A) =
n (C) satisfies det(A[J]) = 0, then S0
S11⊗sgn (A) = 0, and hence CSp ×Sr ,1⊗sgn (A, B) = 0 for every B ∈ H+
(C).
n

3


3. (Exact bidegree Bargmann–Fock Schur expansion.) Suppose G := A[J] ≻ 0. Let
X := A[I, J]G−1 A[J, I] ⪰ 0 and let S := A[I]−X ⪰ 0 be the Schur complement, with factor1 ), G = BB ∗ (B ∈ GL (C)), and W := A[I, J](B ∗ )−1 ∈ Cp×r
izations S = U U ∗ (U ∈ Cp×d
r
W  W ∗
so that A = (S ⊕ 0r ) + B B ∗ . Denote the rows of U, W, B by ui , wi , bj , and define in
Bargmann–Fock space F(Cd1 ⊕Cr ) with coordinates (u, v) the bidegree-(p−k, k) polynomials


Fk (u, v) :=

g(v) :=

X


Y


T ⊆I
|T |=k
r
Y

⟨ui , u⟩

i∈I\T

!
Y

⟨wi , v⟩

∈ Symp−k (Cd1 ) ⊗ Symk (Cr ),

i∈T

⟨bj , v⟩,

j=1

where ⟨x, y⟩ :=
equality,

P

α xα yα (complex bilinear in y).

S01⊗sgn (A) =
per(A) =

p
X
k=0
p
X

Then, simultaneously and with exact

−S11⊗sgn (A) =

det(G) ∥Fk ∥2BF ,

p
X

k det(G) ∥Fk ∥2BF ,

k=0

(5)

∥Fk (u, v) g(v)∥2BF .

k=0

Proof. (1) Let χ := 1 ⊗ sgn on H = SI × SJ . For any σ ∈ Dt , two-sided averaging gives
eH,χ TA eH,χ σ =


1 X
χ(u)χ(v) a(u−1 σv −1 ),
|H|2 u,v∈H

a(π) :=

n
Y

Ai,π(i) .

i=1

If t ≥ 2, then there exist two distinct indices j1 , j2 ∈ J whose images i1 := σ(j1 ) and i2 := σ(j2 )
lie in I. Set τI := (i1 i2 ) ∈ SI and τJ := (j1 j2 ) ∈ SJ , so (τI , τJ ) ∈ H satisfies τI στJ =
σ while χ(τI )χ(τJ ) = (+1)(−1) = −1. Re-indexing (u, v) 7→ (τI u, vτJ ) sends u−1 σv −1 7→
u−1 (τI−1 στJ−1 )v −1 = u−1 σv −1 unchanged while multiplying the sum by χ(τI )χ(τJ ) = −1, forcing
(eH,χ TA eH,χ )σ = 0.
P
For t = 0, D0 = H has size |H| = p!r!, and (eH,χ TA eH,χ )e = |H|−1 h∈H χ(h)a(h) =
|H|−1 per(A[I]) det(A[J]) = |H|−1 S01⊗sgn (A). For t = 1, let σ1 = (i0 j0 ) swap one index
i0 ∈ I with one j0 ∈ J. Its double coset D1 = Hσ1 H has size pr|H|, and every π ∈ D1 is
uniquely determined by the swapped pair (i, j) ∈ I × J with π(i) = j, the inverse-swapped
pair (j ′ , i′ ) ∈ J × I with π(j ′ ) = i′ , a bijection πI : I \ {i} → I \ {i′ }, and a bijection
πJ : J \ {j ′ } → J \ {j}. Writing π = u−1 σ1 v −1 with u = (uI , uJ ) and v = (vI , vJ ) in
−1
−1 ′
′
SI × SJ , the product π̃J := u−1
J vJ ∈ SJ maps j 7→ j (since vJ (j ) = j0 , σ1 (j0 ) = i0 , and
−1
−1 −1 ′
uJ (j0 ) = j on the reverse swap, so uJ vJ (j ) = j) and agrees with πJ on J \{j ′ }. Consequently
′
χ(u)χ(v) = sgn(uJ ) sgn(vJ ) = sgn(π̃J ) = (−1)j +j sgnrel (πJ ), which is precisely the cofactor sign
in det(A[J](j ′ |j)) giving adj(A[J])jj ′ . Summing over all (u, v) ∈ H 2 counts each π ∈ D1 with
multiplicity |H|2 /|D1 | = |H|/(pr), yielding
eH,χ TA eH,χ σ1 =


X X

1
S 1⊗sgn (A)
per A[I](i|i′ ) Aij adj(A[J])jj ′ Aj ′ i′ = − 1
.
pr|H| i,i′ ∈I j,j ′ ∈J
pr|H|

Because PerMinor(A[I]) ⪰ 0 and adj(A[J]) ⪰ 0 (hence A[I, J] adj(A[J])A[J, I] ⪰ 0), the trace is
real and nonnegative, so S11⊗sgn (A) ≤ 0 and (eH,χ TA eH,χ )σ1 ≥ 0. Substituting D0 and D1 into (1)
(since (eTA e)σ (eTB e)σ is constant on each double coset, and (−S1 (A))(−S1 (B)) = S1 (A)S1 (B))
gives (3).
1⊗sgn
(2) Suppose A ∈ H+
(A) = 0. If rank(A[J]) ≤ r − 2,
n (C) has det(A[J]) = 0. Clearly S0
then adj(A[J]) = 0 identically and S11⊗sgn (A) = 0. If rank(A[J]) = r − 1, let w ∈ ker(A[J]) \ {0};
4


then adj(A[J]) = c ww∗ for some c ≥ 0. Because A ⪰ 0, the Schur-complement range inclusion
range(A[J, I]) ⊆ range(A[J]) = ker(A[J])⊥ implies w∗ A[J, I] = 0, so A[I, J] adj(A[J])A[J, I] = 0
and S11⊗sgn (A) = 0.
(3) When G = A[J] ≻ 0, we have adj(G) = det(G)G−1 , and therefore −S11⊗sgn (A) =
det(G) Tr(PerMinor(A[I]) X). In Bargmann–Fock space F(Cd1 ⊕Cr ) equipped with the standard
inner product ⟨z α , z β ⟩BF = α! δαβ , the permanent of any Gram matrix M M ∗ equals the squared
Q
norm of the product
of its linear forms i ⟨mi , z⟩ [7]. For A[I] = S + X and any t > 0, expanding
√
Q
Pp
k/2 F (u, v) and using orthogonality of distinct bidegrees (p −
k
i∈I (⟨ui , u⟩ + t⟨wi , v⟩) =P k=0 t
P
p
k
k, k) yields per(S + tX) = k=0 t ∥Fk ∥2BF . Evaluating at t = 1 gives per(A[I]) = pk=0 ∥Fk ∥2BF ,
P
and differentiating at t = 1 gives Tr(PerMinor(A[I]) X) = pk=0 k∥Fk ∥2BF ; multiplying both by
 W ∗
det(G) yields the first two identities in (5). Finally, the linear forms of A = (S ⊕ 0r ) + W
B
B∗
P
are ⟨ui , u⟩ + ⟨wi , v⟩ (i ∈ I) and ⟨bj , v⟩ (j ∈ J). Their product is pk=0 Fk (u, v)g(v), whose
summands have distinct u-degrees p − k and are therefore mutually orthogonal in F(Cd1 ⊕ Cr ),
P
giving per(A) = pk=0 ∥Fk (u, v)g(v)∥2BF .

3

Wick Creation-Operator Positivity and Master Bilinear Criterion

For B ∈ GLr (C) with rows b1 , . . . , br ∈ Cr and Gram matrix G = BB ∗ ≻ 0, define the
Bargmann–Fock creation operators a†j : f (v) 7→ ⟨bj , v⟩f (v) and their adjoints (annihilation
operators) aj := (a†j )∗ =
relations (CCR)
[ai , aj ] = 0,

Pr

α=1 bjα ∂vα

[a†i , a†j ] = 0,

on F(Cr ). They obey the canonical commutation
[ai , a†j ] =

r
X

biα bjα = (BB ∗ )ji = Gji .

(6)

α=1

For any M ∈ Cr×r , let dΓ(M ) :=
F(Cr ).

α,β=1 Mαβ vα ∂vβ denote the second-quantized derivation on

Pr

Theorem 3.1 (Wick Creation-Operator Positivity and Affine-Convex Master Criterion).
1. (Wick positivity identity.) For every r ≥ 1 and B ∈ GLr (C) with G = BB ∗ ≻ 0, the
normal-ordered expansion on F(Cr ) is
ar · · · a1 a†1 · · · a†r

∗

= per(G) Id + dΓ (B PerMinor(G)B)

T

+

r−2
X

Om ,

(7)

m=0
†
where Om := |U |=|V |=m per(G[U, V ]) i∈U
/ ai
j ∈V
/ aj ⪰ 0 is positive semidefinite on
r
F(C ) for every 0 ≤ m ≤ r − 2. In particular, for every k ≥ 0 and every F ∈ Symk (Cr ),

P

 Q

Q

∥F (v) g(v)∥2BF ≥


per(G) + k λmin G1/2 PerMinor(G)G1/2


∥F ∥2BF .

(8)

2. (Diagonal-scaling invariance and affine-convex master criterion.) Define for G ∈ H+
r (C)
(G ≻ 0) and k ≥ 0 the functional
per(G) + k λmin G1/2 PerMinor(G)G1/2
Φk (G) :=
.
det(G)


(9)

Then Φk (DGD) = Φk (G)
fixed (p, r)
p for every positive diagonal matrix D. Moreover, for
(p, r ≥ 1), if Φp (G) ≥ p
1 + p/r holds for all correlation matrices G ∈ H+
(C)
(G ≻ 0,
r
2
Gii = 1), then Φk (G) ≥ 1 + k /(pr) holds for all 0 ≤ k ≤ p, and the full bilinear Lavi
inequality
CSp ×Sr ,1⊗sgn (A, B) ≤ per(A) per(B)
holds unconditionally for all A, B ∈ H+
p+r (C) of arbitrary rank.
5


Proof. (1) Moving each annihilation operator ai to the right of a†1 · · · a†r via (6) (Wick’s theorem
for bosonic CCR) sums over all matchings of m ∈ {0, . . . , r} contracted pairs (is , js ) between
{a1 , . . . , ar } and {a†1 , . . . , a†r }. Fixing the contracted index subsets U = {j1 , . . . , jm } (among
the a† ’s) and V = {i1 , . . . , im } (among the a’s), the sum over all bijections π : V → U of
Qm
Qm
†
s=1 [ais , aπ(is ) ] =
s=1 Gπ(is ),is equals per(G[U, V ]), leaving the uncontracted normal-ordered
Pr
† Q
†
†
i∈U
/ ai )( j ∈V
/ aj ). Thus ar · · · a1 a1 · · · ar =
m=0 Om .
(m)
r
r
For each 0 ≤ m ≤ r, the m × m permanental compound matrix MU,V := per(G[U, V ])
W
is the Gram matrix of the symmetric tensors { i∈U bi }|U |=m in Symm (Cr ), hence M (m) ⪰ 0.
Q
P
P
P
Writing M (m) = ν wν wν∗ gives Om = ν L†ν Lν ⪰ 0 with Lν := |V |=m wν,V j ∈V
/ aj . The

product (

Q

m = r term is Or = per(G) Id. The m = r − 1 term has U = [r] \ {i}, V = [r] \ {j}, coefficient
per(G(i|j)) = PerMinor(G)ji , so
Or−1 =
=

r
X

PerMinor(G)ji a†i aj

i,j=1
r X
r
X


Biα PerMinor(G)ji Bjβ vα ∂vβ = dΓ (B ∗ PerMinor(G)B)T .


α,β=1 i,j=1

Now (B ∗ PerMinor(G)B)T = B ∗ PerMinor(G)B is Hermitian and shares the spectrum of
B ∗ PerMinor(G)B, which in turn matches the spectrum of BB ∗ PerMinor(G) = G PerMinor(G)
and hence of G1/2 PerMinor(G)G1/2 . Putting µ := λmin (G1/2 PerMinor(G)G1/2 ), we obtain
(B ∗ PerMinor(G)B)T ⪰ µIr . On Symk (Cr ), this implies
dΓ (B ∗ PerMinor(G)B)T


⪰ µ dΓ(Ir ) = µk IdSymk (Cr ) ,

because dΓ(Ir ) = rα=1 vα ∂vα is the Euler degree operator. Dropping r−2
⪰ 0 yields (8).
m=0 O
Qmr
(2) For any positive diagonal matrix D = diag(d1 , . . . , dr ) with Π := j=1 d2j , one has
per(DGD) = Π per(G), det(DGD) = Π det(G), and
P

P

PerMinor(DGD) = Π D−1 PerMinor(G) D−1 ,
(DGD) PerMinor(DGD) = Π D G PerMinor(G) D−1 .


Thus (DGD) PerMinor(DGD) has spectrum Π times that of G PerMinor(G), so Φk (DGD) =
Φk (G) and it suffices to verify the bound on correlation matrices (Gii = 1).
Write Φk (G) = a + kb with a := per(G)/ det(G) ≥ 1 (by Marcus [3] and Hadamard) and b :=
λmin (G1/2 PerMinor(G)G1/2 )/ det(G) ≥ 0. Suppose (a + pb)2 ≥ 1 + p/r. For every 0 ≤ k ≤ p, an
elementary two-line algebraic identity (formalized over Z in affine_convex_master_reduction)
gives
p2 r(a + kb)2 − k 2 r(a + pb)2 = ra2 (p2 − k 2 ) + 2rpkab(p − k) ≥ r(p2 − k 2 ),
whence p2 r(a + kb)2 ≥ k 2 (r + p) + r(p2 − k 2 ) = p(pr + k 2 ), so Φk (G) = a + kb ≥ 1 + k 2 /(pr).
Finally, let A, B ∈ H+
p+r (C). If det(A[J]) = 0 or det(B[J]) = 0, then CSp ×Sr ,1⊗sgn (A, B) =
0 ≤ per(A) per(B) by Theorem 2.1(2). Otherwise, tensoring (8) with IdSymp−k (Cd1 ) and setting
p
ck := det(G)∥Fk ∥2BF ≥ 0 in (5) gives ∥Fk (u, v)g(v)∥2BF ≥ Φk (G) ck ≥ 1 + k 2 /(pr) ck . By
Minkowski’s triangle inequality in R2 ,
p

q

CSp ×Sr ,1⊗sgn (A) =

p
X

k
1, √
pr

ck

k=0

≤

p
X

!

≤
2

p
X

s

1+

k=0

k2
ck
pr

∥Fk (u, v)g(v)∥2BF = per(A).

k=0

The identical estimate holds for B, and applying Cauchy–Schwarz to (3) yields
CSp ×Sr ,1⊗sgn (A, B) ≤

q

CSp ×Sr ,1⊗sgn (A)
6

q

CSp ×Sr ,1⊗sgn (B) ≤ per(A) per(B).


4

Two Universal All-r Permanent-Minor Spectral Lower Bounds

To evaluate Φp (G) across arbitrary dimension r ≥ 2, we require spectral lower bounds on
PerMinor(G) valid for all r ≥ 2 without exponential degradation in r. We prove two complementary estimates: a global Bargmann–Fock telescoping bound in λ = λmin (G) (resolving the
r ≥ 4 open problem left in [8]), and a completely dimension-free Frobenius perturbation bound
in η = ∥G − Ir ∥F .
Theorem 4.1 (Universal All-r Spectral Lower Bounds on PerMinor(G)). Let r ≥ 2 and let
G = Ir + E ∈ H+
r (C) be any correlation matrix (Gii = 1, Eii = 0) with λ := λmin (G) > 0 and
η := ∥E∥F .
1. (Six-line Bargmann–Fock w-subset telescoping bound.) Define
Cmax (r, λ) :=

max


1≤t≤r−1

1−λ
t(r − t)
− (r − t − 2) .
λ


(10)

Then Cmax (r, λ) > 0 and
PerMinor(G) ⪰

1
4λ
4λ
Ir ⪰ 2
Ir ⪰ 2 Ir .
2
Cmax (r, λ)
r − (r − 4)λ
r

(11)

In particular, (11) recovers the sharp bound PerMinor(G) ⪰ λI2 at r = 2 and yields
λ
PerMinor(G) ⪰ 2−λ
I3 at r = 3. Moreover, it is asymptotically sharp as λ → 1− : for every
fixed r ≥ 2, one has Cmax (r, λ)−1 = 1 − O(r(1 − λ)).
2. (Dimension-free cycle-generating-function Frobenius bound.) For every m ≥ 1 and every
m × m matrix E0 with zero diagonal and ∥E0 ∥F ≤ η < 1,
per(Im + E0 ) ≤ per Im + |E0 | ≤


e−η
.
1−η

(12)

Consequently, for every r ≥ 2 and every correlation matrix G = Ir + E ∈ H+
r (C) with
η = ∥E∥F < 1,
!
η e−η
PerMinor(G) ⪰ 1 −
Ir ,
(13)
(1 − η)2
completely independent of r. Moreover, for all η ≥ 0 (without assuming η < 1),
− ln det(G) ≥

η2
.
2(1 + η)

(14)

Proof. (1) Write G = X + λIr with X ⪰ 0 and Xii = 1 − λ. Factoring X = V V ∗ (V ∈ Cr×d ,
rows v1 , . . . , vr with ∥vi ∥√2 = 1 − λ), the Bargmann–Fock linear forms of G in F(Cd ⊕ Cr )
are ℓm (z, w) = ℓ̃m (z) + λ wm , where ℓ̃m (z) = ⟨vm , z⟩. For any i, j ∈ [r], PerMinor(G)ij =
Q
Q
per(G(j|i)) = ⟨ m̸=i ℓm , m̸=j ℓm ⟩BF (since ⟨ℓa , ℓb ⟩BF = Gba ). Fix any unit vector c ∈ Cr
√
P
Q
( ri=1 |ci |2 = 1). Expanding m̸=i (ℓ̃m (z) + λwm ) in the orthonormal monomial basis {wS :=
Q
m∈S wm }S⊆[r] gives the exact identity
∗

c PerMinor(G)c =

r
X
i=1

2

ci

Y
m̸=i

=

ℓm

r−1
X
s=0

BF

Qs ,

Qs := λs

X

∥FS ∥2BF ,

|S|=s

where PT (z) := m∈T ℓ̃m (z) and FS (z) := i∈S
/ ci PS c \{i} (z) (homogeneous of degree r − |S| − 1).
Fix any subset S ⊆ [r] of size s ∈ {0, . . . , r − 1} and set m := r − s ≥ 1. For every p ∈
/ S, we
have the algebraic identity cp PS c \{p} = FS − up , where up := ℓ̃p FS∪{p} (understanding up = 0
Q

P

7


when m = 1). Summing up over all p ∈
/ S counts each term ci PS c \{i} (i ∈
/ S) exactly m − 1
P
P
2
times, so p∈S
/ up = (m − 1)FS . Expanding
p∈S
/ ∥FS − up ∥BF therefore collapses with zero
Cauchy–Schwarz loss to
X

|cp |2 ∥PS c \{p} ∥2BF = m∥FS ∥2BF − 2 Re FS , (m − 1)FS BF +

p∈S
/

X

∥up ∥2BF

p∈S
/

(2 − m)∥FS ∥2BF +

=

X

∥ℓ̃p FS∪{p} ∥2BF .

p∈S
/

Multiply by λs and sum over all S ⊆ [r] (|S| ≤ r − 1). On the left-hand side, because λIr−1
P
is diagonal, S⊆[r]\{p} λ|S| per(X[([r] \ {p}) \ S]) = per((X + λIr )(p|p)) = per(G(p|p)) ≥ 1
P
by Marcus’s inequality [3], so the left-hand side equals rp=1 |cp |2 per(G(p|p)) ≥ 1. On the
right-hand side, for s ≤ r − 2 the polynomial FS∪{p} is homogeneous of degree r − s − 2, so the
elementary creation-operator bound ∥ℓ̃p q∥2BF ≤ (deg q + 1)∥ℓ̃p ∥2 ∥q∥2BF (proved in one line by
unitarily rotating ℓ̃p to ∥ℓ̃p ∥z1 ) gives ∥ℓ̃p FS∪{p} ∥2BF ≤ (r − s − 1)(1 − λ)∥FS∪{p} ∥2BF . Re-indexing
T = S ∪ {p} of size t = s + 1 ∈ {1, . . . , r − 1} (each T arises from t pairs (S, p)) and noting that
the Q0 coefficient is 2 − r ≤ 0 yields
1 ≤

r
X

|cp |2 per(G(p|p))

p=1

≤ (2 − r)Q0 +

r−1
X
t=1

r−1
X
1−λ
t(r − t)
Qt ,
− (r − t − 2) Qt ≤ Cmax (r, λ)
λ
t=0


proving PerMinor(G) ⪰ Cmax (r, λ)−1 Ir . For every 1 ≤ t ≤ r−1, t(r−t) ≤ r2 /4 and −(r−t−2) ≤
2
r2 −(r2 −4)λ
r2
1, so Cmax (r, λ) ≤ 1 + r4 1−λ
≤ 4λ
, yielding (11).
λ =
4λ
(2) Let F := |E0 | (entrywise modulus, nonnegative with Faa = 0 and ∥F ∥F = ∥E0 ∥F ≤
η < 1), and let σ1 , . . . , σm ∈ C be the eigenvalues of F counted with algebraic multiplicity. By
P
2
2
2
Schur’s unitary triangularization inequality, m
a=1 |σa | ≤ ∥F ∥F ≤ η ; hence for every L ≥ 2,
P
P
P
m
m
m
L
L
L
2
L/2
L
Tr(F ) = a=1 σa ≤ a=1 |σa | ≤ ( a=1 |σa | )
≤ η . Denote by CL the total weight
of all directed L-cycles in F modulo cyclic shifts, so CL ≤ L−1 Tr(F L ) ≤ η L /L. Since every
permutation in Sm is a vertex-disjoint collection of cycles of lengths L ≥ 2 (plus fixed points of
weight 1), dropping vertex-disjointness gives
| per(Im +E0 )| ≤ per(Im +F ) ≤

m X
∞
Y
C kL
L

L=2 kL =0

kL !

= exp

m
X

!

CL

L=2

≤ exp

∞
X
ηL
L=2

L

!

=

e−η
,
1−η

proving (12).
Now apply (12) to G = Ir + E (F = |E|). Every diagonal entry of PerMinor(G) satisfies
PerMinor(G)ii = per(G(i|i)) ≥ 1. For i =
̸ j, every permutation contributing to PerMinor(G)ji =
per(G(i|j)) decomposes uniquely into a simple directed path j = v0 → v1 → · · · → vℓ = i (ℓ ≥ 1)
together with a permutation on the remaining r − 1 − ℓ vertices, whose permanent has modulus
≤ e−η /(1 − η) by (12). Hence, entrywise for i ̸= j,
| PerMinor(G)ji | ≤

X
e−η r−1
(F ℓ )ji .
1 − η ℓ=1

Letting M := PerMinor(G)−diag(PerMinor(G)), submultiplicativity of the Frobenius norm gives
ηe−η
e−η P∞
e−η P∞
ℓ
ℓ
∥M ∥2 ≤ ∥M ∥F ≤ 1−η
ℓ=1 ∥F ∥F ≤ 1−η
ℓ=1 η = (1−η)2 . Weyl’s inequality then gives (13).
Finally, let µ1 , . . . , µr > 0 be the eigenvalues of G and put xi := µi − 1 ∈ (−1, η], so
Pr
Pr
P∞
2
2
m m
2
i=1 xi = 0 and
i=1 xi = η . For x ∈ (−1, 0), x − ln(1 + x) =
m=2 (−1) x /m ≥ x /2 >
x2 /(2(1 + η)). For x ∈ [0, η], h(x) := x − ln(1 + x) − x2 /(2(1 + η)) satisfies h(0) = 0 and
h′ (x) = x(η − x)/((1 + x)(1 + η)) ≥ 0. Summing over i = 1, . . . , r proves (14).
8


5

Complete Bilinear Resolution Across Four Infinite Families
and All n ≤ 24

We combine Theorems 3.1 and 4.1 with two exact sharp bounds at r ∈ {2, 3} and exact rational
monotone-interval certificates to resolve (Sn−r × Sr , 1 ⊗ sgn) (and by block transposition I ↔ J,
(Sn−r × Sr , sgn ⊗1)) across four infinite families and all two-block orders n ≤ 24.
Theorem 5.1 (Unconditional Bilinear Resolution of Asymmetric Two-Block Characters). The
full two-matrix bilinear Lavi inequality CSp ×Sr ,1⊗sgn (A, B) ≤ per(A) per(B) (and equivalently
CSr ×Sp ,sgn ⊗1 (A, B) ≤ per(A) per(B)) holds unconditionally for all A, B ∈ H+
p+r (C) of arbitrary
rank in every one of the following regimes:
1. (All n ≥ 2√with r ∈ {1,
p2, 3}.) For r = 1 (1 ⊗ sgn = 1 ⊗ 1); for r = 2 via the sharp identity
Φk (G) ≥ 2k + 1 > 1 + k/2 (∀ k ≥ 1); and for r = 3 via PerMinor(G) ⪰ λI3 yielding
k
Φk (G)2 ≥ 1 + 32
81 k > 1 + 3 (∀ k ≥ 1).
2. (Universal aspect-ratio tail r ≥ 8p, all p ≥ 1.) Using the single universal Frobenius
43
threshold η0 = 100
in Theorem 4.1(2), every (p, r) with r ≥ 8p (equivalently r ≥ 89 n) is
unconditionally closed for all p ≥ 1.
3. (All n ≥ p + 1 with p ∈ {1, 2, 3, 4, 5, 6}.) Pairing Regime (2) (r ≥ 8p) with 162 exactQ monotone-interval certificates of Theorem 4.1(1) across 2 ≤ r ≤ 8p resolves every
p ∈ {1, 2, 3, 4, 5, 6} for all orders n ≥ p + 1.
4. (Every two-block partition up to order n ≤ 24.) Pairing Regime (1) (r ≤ 3) with 210
exact-Q monotone-interval certificates of Theorem 4.1(1) across 4 ≤ r < n ≤ 24 resolves
(Sn−r × Sr , 1 ⊗ sgn) and (Sn−r × Sr , sgn ⊗1) for every n ≤ 24 and every 1 ≤ r ≤ n − 1.
Proof. By Theorem 3.1(2), it suffices in each regime to prove Φp (G) ≥ 1 + p/r for every r × r
correlation matrix G = Ir + E ≻ 0 with λ = λmin (G) ∈ (0, 1] and η = ∥E∥
 F.
Regime (1). The case r = 1 is (Sn−1 × S1 , 1) [6]. For r = 2, G = ρ̄1 ρ1 with ρ0 := |ρ| ∈ [0, 1),
p

det(G) = 1 − ρ20 , per(G) = 1 + ρ20 , and PerMinor(G) = G, so λmin (G1/2 PerMinor(G)G1/2 ) =
(1 − ρ0 )2 . Hence Φk (G) =
r2_wick_exact_sos)

(k+1)(1+ρ20 )−2kρ0
.
1−ρ20

The exact sum-of-squares identity (formalized in

2

2

(k + 1)(1 + ρ20 ) − 2kρ0 − (2k + 1)(1 − ρ20 )2 = k(1 + ρ20 ) − 2(k + 1)ρ0 ≥ 0
√
p
proves Φk (G) ≥ 2k + 1 > 1 + k/2 for all k ≥ 1. For r = 3, the sharp 3 × 3 bound
PerMinor(G) ⪰ λI3 of [8, Theorem 1] gives λmin (G1/2 PerMinor(G)G1/2 ) ≥ λ2 , while AM–
GM on the other two eigenvalues gives det(G) ≤ λ((3 − λ)/2)2 ≤ 94 λ. With per(G) ≥ 1,
putting a = per(G)/ det(G) ≥ 1 and b = λmin (G1/2 PerMinor(G)G1/2 )/ det(G) yields ab ≥
k
λ2 / det(G)2 ≥ (4/9)2 = 16/81 > 1/6, whence Φk (G)2 = (a + kb)2 ≥ 1 + 2kab ≥ 1 + 32
81 k > 1 + 3
for all k ≥ 1.
43
Regime (2). Fix η0 := 100
and suppose r ≥ 8p (p ≥ 1). Note that η 7→ ηe−η /(1 − η)2 is
strictly increasing on [0, 1) (its derivative is e−η (1 + η 2 )/(1 − η)3 > 0), and η 7→ η 2 /(1 + η) is
strictly increasing on [0, ∞) (derivative η(2 + η)/(1 + η)2 > 0 for η > 0).
• Case η ≤ η0 : By monotonicity and the alternating-series bound e−η0 ≤ 1−η0 +η02 /2−η03 /6+
η04 /24, exact rational arithmetic (certificate W04 and Lean theorem frob_eta0_43_100_
57
universal_r_ge_8p) verifies λmin (G) ≥ 1 − η0 = 100
and λmin (PerMinor(G)) ≥ 1 −
1
−η
2
0
η0 e /(1 − η0 ) > 0.1389, so µlb := (1 − η0 )λmin (PerMinor(G)) > 0.07917 > 16
. Hence
p
p
2
2
Φp (G) ≥ (1 + pµlb ) ≥ 1 + 2pµlb > 1 + 8 ≥ 1 + r .
1849
• Case η > η0 : By (14) and monotonicity of η 2 /(1 + η), setting y0 := η02 /(1 + η0 ) = 14300
,
9
1
2
−2
y
2
3
0
we have Φp (G) ≥ det(G) ≥ e > 1 + y0 + y0 /2 + y0 /6 > 1.1380 > 8 = 1 + 8 ≥ 1 + pr .

9


Regimes (3) and (4). For any r ≥ 2 and λ = λmin (G) ∈ (0, 1], AM–GM on the rer−1
maining r − 1 eigenvalues gives det(G) ≤ Dr (λ) := λ r−λ
, while Theorem 4.1(1) yields
r−1
1/2
1/2
λmin (G PerMinor(G)G ) ≥ λ/Cmax (r, λ), hence Φp (G) ≥ Np,r (λ)/Dr (λ) where Np,r (λ) :=
1 + pλ/Cmax (r, λ). Crucially, both Np,r (λ) and Dr (λ) are strictly increasing on (0, 1]: each term
t(r − t) 1−λ
(r, λ) is strictly decreasing in λ (so λ/Cmax (r, λ) is strictly
λ − (r − t − 2) in Cmax

r−λ r−2 r(1−λ)
′
increasing), and Dr (λ) = r−1
r−1 > 0 on (0, 1). Therefore, given any finite rational
partition 0 < λ1 < λ2 < · · · < λM = 1, the exact rational inequalities


p
1+
Dr (λ1 )2 ≤ 1,
r


p
1+
Dr (λi+1 )2 ≤ Np,r (λi )2
r


(1 ≤ i ≤ M − 1)

(15)

unconditionally certify Φp (G) ≥ 1 + p/r for all λ ∈ (0, 1]. Certificates W06 (162 pairs covering
p ∈ {1, . . . , 6} and 2 ≤ r ≤ 8p, max 11 grid points) and W07 (210 pairs covering 4 ≤ r < n ≤ 24,
max 8 grid points) verify (15) in exact Q arithmetic, and eight small-denominator 2- and 3-point
grids for orders n ∈ {6, 7, 8} are additionally verified inside the Lean 4.36.0 kernel.
p

Corollary 5.2 (Complete Two-Block Young Subgroup Resolution at min(r, n − r) ∈ {1, 2, 3}
and Orders n ≤ 7). Combining Theorem 5.1 with [6, 7, 8], all four linear characters {1 ⊗ 1, 1 ⊗
sgn, sgn ⊗1, sgn ⊗ sgn} of Sn−r × Sr satisfy Lavi’s inequality (2) unconditionally at arbitrary
matrix rank for every n ≥ 2 with min(r, n − r) ∈ {1, 2, 3}. In particular, every linear character
of every two-block Young subgroup at order n = 6 (S5 × S1 , S4 × S2 , S3 × S3 ; 10/10 characters)
and at order n = 7 (S6 × S1 , S5 × S2 , S4 × S3 ; 10/10 characters) is now completely resolved.

6

Wedderburn Multiplicity-Free Structure, Order-6 Hyperoctahedral Frontier, and Exact Sharp Obstructions

To understand the remaining unresolved maximal-subgroup characters at order n = 6, we pass
L
to the Wedderburn decomposition of C[Sn ] ∼
= λ⊢n End(Vλ ) (with dim Vλ = dλ ). Writing
Pλ := ρλ (eH,χ ) (an orthogonal projection of rank mλ := ⟨IndSHn (χ), Vλ ⟩), the trace formula (1)
becomes

|H| X
dλ Tr Pλ ρλ (TA )Pλ ρλ (TB ) .
(16)
CH,χ (A, B) =
n! λ⊢n
When (H, χ) is multiplicity-free (mλ ∈ {0, 1} for all λ, with Pλ = uλ u∗λ for unit vectors uλ ∈ Vλ
on Λ := {λ : mλ = 1}), (16) collapses to a convex combination of squared diagonal matrix
elements of ρλ (TA ) ⪰ 0:
CH,χ (A) =

X |H|dλ
λ∈Λ

n!

2

uλ , ρλ (TA ) uλ ,

X |H|dλ
λ∈Λ

n!

= 1.

(17)

Theorem 6.1 (Multiplicity-Free Structure at Order 6 and Exact Q[i] Sharp Obstructions).
1. (Two-double-coset equivalence.) For any subgroup H ≤ Sn of index k + 1 (k ≥ 1) having
exactly two double cosets in Sn (equivalently, IndSHn (1) = V(n) ⊕ Vλ with Vλ irreducible,
with double-coset sizes |H| and k|H|), writing P := per(A) > 0 and s0 := dH,1 (A) ≥ 0, the
exact algebraic identity
k P 2 − CH,1 (A) = (P − s0 ) (k − 1)P + (k + 1)s0


establishes the exact equivalence CH,1 (A) ≤ per(A)2 ⇐⇒ dH,1 (A) ≤ per(A) (Lavi’s
quadratic conjecture holds for (H, 1) if and only if Lieb’s permanental dominance holds for
6
(H, 1)). In particular, this applies to PGL2 (5) ≤ S6 (|H| = 120, k = 5, IndSPGL
(1) =
2 (5)
1
2
2
V(6) ⊕ V(2,2,2) ); on rank ≤ 2, S(2,2,2) (C ) = 0 implies CPGL2 (5),1 (A) = 6 per(A) ≤ per(A)2
(cf. [7]).
10


Figure 1: Unconditional bilinear resolution atlas for (Sp × Sr , 1 ⊗ sgn) across (r, p) ∈ {1, . . . , 36}2 ,
combining Theorem 5.1 regimes (1)–(4) and the 6-line Bargmann–Fock boundary pmax (r).
Along n = 6 (solid red), all 10/10 linear characters of all two-block Young subgroups are now
unconditionally closed at arbitrary rank.
2. (Hyperoctahedral S2 ≀ S3 ≤ S6 irrep spectra and rank-≤ 2 vanishing.) The hyperoctahedral
subgroup S2 ≀ S3 ≤ S6 (order 48) has three double cosets of sizes 48, 288, 384,
P and all four
of its linear characters {1, χblock , sgn, χblock · sgn} (where sgn(π) = (−1) flips and χblock
is the sign of the block permutation) are multiplicity-free:
Ind(1) = V(6) ⊕ V(4,2) ⊕ V(2,2,2) ,

Ind(χblock ) = V(4,1,1) ⊕ V(3,3) ,

Ind(sgn) = V(3,3) ⊕ V(2,2,1,1) ⊕ V(16 ) ,

Ind(χblock · sgn) = V(3,1,1,1) ⊕ V(2,2,2) .

Both χblock and χblock ·sgn annihilate the size-288 double coset identically (truncating to two
double cosets of sizes 48 and 384). Furthermore, every constituent of Ind(χblock · sgn) has
≥ 3 rows, so by Schur–Weyl duality CS2 ≀S3 ,χblock ·sgn (A) = 0 identically for all A ∈ H+
6 (C)
of rank ≤ 2.
3. (Three exact Q[i] sharp obstructions.)

11


Figure 2: (a) Universal all-r Bargmann–Fock telescoping lower bound Cmax (r, λ)−1 (solid) and
closed form r2 −(r4λ2 −4)λ (dotted) on λmin (PerMinor(G)) for r ∈ {3, 4, 6, 10}, compared against
the sharp r ∈ {2, 3} line λ (dashed). (b) Master lower bound curves Φlb
(λ)/D (λ)
p (λ) = N
√p,r √ pr
for the three order-6 asymmetric cases (4, 2), (3, 3), (2, 4) versus their targets 3, 2, 3/2,
overlaid with the Lean-certified 2- and 3-point rational monotone-interval staircases.
∗ with
(a) Double-coset negativity on S2 ≀ S3 : On Aneg = Vneg Vneg

1
1

0

Vneg = 
0

1
1


1 0
1 0

1 1

 ∈ Z6×3 ,
1 1

0 −1
0 −1


the three double-coset sums of S2 ≀ S3 are 624, 1152, and S(3) (Aneg ) = −192 < 0
(summing to per(Aneg ) = 1584), ruling out termwise double-coset positivity even for
the Gelfand pair (S6 , S2 ≀ S3 ).
(b) Irrep spectral-norm obstruction at λ = (3, 3): On the regular-octahedron CP1 rank-2
∗ with
witness Aoct = Voct Voct
1 0
0 1 


1 1 


Voct = 
 ∈ Z[i]6×2 ,
1 −1


1
i 
1 −i




Schur–Weyl duality gives rank(ρ(3,3) (TAoct )) ≤ dim S(3,3) (C2 ) = 1, so its sole nonzero
eigenvalue equals its trace:
λmax ρ(3,3) (TAoct ) = Imm(3,3) (Aoct ) = 336 =


7
per(Aoct ) > per(Aoct ) = 240.
5

Hence naive uniform operator domination ρλ (TA ) ⪯ per(A)Idλ fails already at n = 6,
even though CPGL2 (5),sgn (Aoct ) ≤ per(Aoct )2 remains true.
(c) Complex-vs-real permanent ratio separation at (k, r) = (2, 2):
√ Over R, numerical
optimization indicates inf per(Q)/(per(W W ∗ ) det(BB ∗ )) ≈ 6 ≈ 2.4495 for W ∈
12


Figure 3: (a) Complex vs. real separation of the Schur-factorized permanent√ratio γ(k, 2) for
k ∈ {1, . . . , 5}, showing the exact (k, r) = (2, 2) complex witness 12/5 = 2.4 < 6 (and √
factored
Z[i] witness 687/286 ≈p2.4021) sitting strictly above our universal Wick lower bound 2k + 1
and Lavi’s threshold 1 + k/2. (b) Exact status of the 20 linear characters across the six
conjugacy classes of maximal subgroups of S6 : all 10/10 two-block Young characters and 12/20
total maximal-subgroup characters are now unconditionally resolved at arbitrary rank, with 2
additional characters closed on rank ≤ 2.
R2×2 , B ∈ GL2 (R). Over C, however, taking B =


1 1+i
(det(BB ∗ ) = 5) and the
1 −1
3
2
exact Q[i]-coefficient quadratic polynomial f (z) = (Bz)21 + 9i
4 (Bz)1 (Bz)2 − 2 (Bz)2
√
12
achieves
∥f g∥2BF /(∥f ∥2BF det(BB ∗ )) = 5 = 2.4 < 6 (and the factored Z[i] matrix

√
1−i
W = 55 2−6i
achieves 687
2.4021
<
6), while both remain strictly above our
≈
286

universal complex Wick lower bound

√

2k + 1 =

√

5 ≈ 2.2361.

Proof. (1) When H ≤ Sn has index k + 1 and exactly two double cosets in Sn , the decomposition
Sn = H ⊔D1 has |D1 | = k|H|, so s0 +s1 = per(A) = P and CH,1 (A) = s20 +s21 /k = s20 +(P −s0 )2 /k.
Direct expansion (formalized in two_transitive_lavi_iff_lieb) gives k(P 2 − CH,1 (A)) =
(P − s0 )((k − 1)P + (k + 1)s0 ). Since P > 0, s0 ≥ 0, k ≥ 1, the second factor is strictly
positive whenever s0 > P (and nonnegative always), giving CH,1 (A) ≤ P 2 ⇐⇒ s0 ≤ P . For
PGL2 (5) ≤ S6 on rank ≤ 2, ρ(2,2,2) (TA ) = 0 in (17) leaves only the V(6) term 16 per(A)2 .
(2) Each element of S2 ≀ S3 permutes three blocks of size 2 and applies fb ∈ {0, 1} flips inside
block b. Swapping two blocks of size 2 is a product of two disjoint transpositions (even permutation
in S6 ), so the S6 -sign of h ∈ S2 ≀S3 equals (−1)f1 +f2 +f3 , independent of the block permutation sign
P
χblock . Exact Murnaghan–Nakayama inner products ⟨IndSH6 (χ), Vλ ⟩ = |H|−1 h∈H χ(h)χλ (h)
and double-coset stabilizer checks (certificate W09) establish the four decompositions and the
vanishing of the size-288 coset for χblock and χblock · sgn. Because Sλ (C2 ) = 0 whenever λ has
≥ 3 rows, ρ(3,1,1,1) (TA ) = ρ(2,2,2) (TA ) = 0 on every A ∈ H+
6 (C) of rank ≤ 2, so (17) forces
CS2 ≀S3 ,χblock ·sgn (A) = 0.
(3) Parts (a), (b), and (c) are direct exact evaluations over Q[i] certified with zero floating-point
operations in W10, W11, and W12, respectively (with the inequalities 5 < 7 and 5 · 52 < 122 < 6 · 52
additionally verified in Lean).

13


Table 1: Summary of the 12 zero-float exact-Q[i] certificates (W01–W12), adversarial controls,
and pure Init-only Lean 4.36.0 theorems.
Cert Target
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

7

Thm. 2.1(1,2)
Thm. 2.1(3), 3.1(1)
Thm. 4.1(1)
Thm. 4.1(2)
Thm. 5.1(1)
Thm. 5.1(3)
Thm. 5.1(4)
Cor. 5.2
Thm. 6.1(1,2)
Thm. 6.1(2,3a)
Thm. 6.1(3b)
Thm. 6.1(3c)

Exact Verified Outcome

Lean 4.36.0 Counterparts

6/6 pairs exact; rank-(r−1) S0 =S1 =0
Bidegree exact; 3/3 Wick Om ⪰0
−1
Telescoping exact; PerMinor ⪰Cmax
Ir (r=2..5)
η0 =43/100√(r≥8p); η0 =45/100; r=3, 4, 5
r=2 SOS 2k+1; r=3 16/81 > 1/6
162/162 pairs p∈{1..6}, r≤8p (≤11 pts)
210/210 pairs 4≤r<n≤24 (≤8 pts)
12/12 order-6 two-block bilinear audits
S2 ≀S3 ([48, 288, 384]), PGL2 (5) ([120, 600])
Rank-2 vanishing = 0; S(3) (Vneg )= − 192
Octahedron CP1√
: Imm(3,3) / per =336/240=7/5
√
Complex 12/5< 6 (Z[i]: 687/286< 6)

bilinear_cauchy_schwarz_exact
affine_convex_master_reduction
telescoping_coeff_amgm, _collapse
frob_eta0_43_100_*, _47_100_*
r2_wick_exact_sos, r3_product_*
order6_bf_cert_*, order7_*, order8_*
minkowski_2d_exact
order6_bf_cert_r2_p4, _r3_p3, _r4_p2
two_transitive_lavi_iff_lieb
order6_wreath_and_pgl_counts
w11_imm33_obstruction_exceeds_one
w12_complex_beats_real_*

Four-Layer Certificate Verification and Open Frontier

Every algebraic identity, rational Taylor certificate, monotone-interval partition, Murnaghan–
Nakayama irrep decomposition, and Q[i] witness in Theorems 2.1–6.1 is independently audited
across four reproducible layers (Table 1):
1. Zero-float exact-Q[i] verifier (verify_zero_float.py): Pure Python standard-library
implementation using exact Fraction Gaussian rationals, passing an AST self-audit
of (0, 0, 0, 0) (zero float literals, zero float() calls, zero numerical/math imports, zero
complex float literals) and certifying all 12/12 bundles W01–W12 (including 162 + 210 = 372
monotone-interval proofs).
2. Adversarial pytest suite (tests/test_adversarial.py): 28/28 tests passing under
pytest -q -W error, including red negative controls verifying breakdown of singularblock vanishing for non-PSD matrices, strict positivity of O0 , sharpness of constant 1
in PerMinor(G)
√ ⪰ λIr at r ∈ {2, 3}, breakdown of the Frobenius bound at η = 47/100,
sharpness of 2k + 1 at r = 2, and failure of generic 6-line Bargmann–Fock certification
beyond pmax (r) (at r = 4, p = 160).
3. Pure Init-only Lean 4.36.0 formalization (LaviWickAsymmetric.lean): 31/31 machinechecked theorems compiling under lean -DwarningAsError=true with zero external imports, zero sorry, zero Classical.choice, zero Quot.sound, zero native_decide, and
zero warnings (15 theorems depend on zero axioms; 16 use only propext).
4. SHA-256 provenance manifest and visual verification (MANIFEST.json, Figures 1–3):
Complete SHA-256 hash sealing of the verifier and certificate outputs paired with three
300 DPI figures and a zero-warning, zero-overfull 3-pass pdflatex manuscript.
Open frontier. Two crisp problems remain cleanly isolated by the present work. First,
numerical minimization across r ∈ {3, 4, 5} suggests that the sharp dimension-independent
lower bound PerMinor(G) ⪰ λmin (G)Ir holds for all correlation matrices G ∈ H+
r (C) (r ≥ 2);
establishing this single conjecture (or even PerMinor(G) ⪰ c λmin (G)Ir with c > e2 /(2r)) would
immediately close (Sn−r × Sr , 1 ⊗ sgn) for every pair (n, r) via Theorem 3.1(2). Second, among
the 20 linear characters of maximal subgroups of S6 , 12/20 (including all 10/10 two-block
Young subgroup characters) are now unconditionally resolved at arbitrary rank and 2 additional
characters are closed on rank ≤ 2; the remaining unresolved maximal-subgroup characters at
order 6 are the two block-swap characters of S3 ≀ S2 , the four characters of S2 ≀ S3 at rank
≥ 3 (three at rank 2), and the two characters of PGL2 (5) at rank ≥ 3 (one at rank 2), where
14


Theorem 6.1(3) shows that any successful proof must go beyond both termwise double-coset
positivity and naive uniform irrep spectral domination.

References
[1] Y. Lavi, A generalized quadratic inequality for permanents, preprint, December 2026, https:
//yair-lavi.com/publications/generalized-quadratic-inequality-permanents/.
[2] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), 127–134.
[3] M. Marcus, The permanent analogue of the Hadamard determinant theorem,
Bull. Amer. Math. Soc. 69 (1963), 494–496.
[4] I. Schur, Über endliche Gruppen und Hermitesche Formen, Math. Z. 1 (1918), 184–207.
[5] L. Eriksson, Laplace–Hafnian duality, exponential permanent-on-top blowup, point-stabilizer
breakdown at order eight, and all-order survival of Lavi’s quadratic permanent inequality,
AIRR Record ARR-2026-5C8MZJ2RE69Z7TGR, December 2026.
[6] L. Eriksson, Unconditional all-order resolution of Lavi’s generalized quadratic permanent
conjecture for point-stabilizer linear characters, alternating point-stabilizers, and Bargmann–
Fock block subgroups, AIRR Record ARR-2026-48Z2E97PM78148P1, December 2026.
[7] L. Eriksson, Partial-trace positivity of two-block coupling permanents, canonical-correlation
spectral formulas, and all-order bilinear resolution of Lavi’s conjecture for Young subgroups
and wreath products Sr ≀ S2 , AIRR Record ARR-2026-01KXW9BETB8EMV9X, December 2026.
[8] L. Eriksson, Principal-submatrix PSD polynomial decomposition of permanent minors, exact
three-by-three entropy–permanent tightness, and complete all-order resolution of Lavi’s conjecture for signed two-block subgroups (r ∈ {2, 3}) and (S3 ≀ S2 , sgn), AIRR Record ARR-20264PRJVRCBFA99BVR0, December 2026.

15

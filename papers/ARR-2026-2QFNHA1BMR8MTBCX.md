# An Exact Real-versus-Complex Exponential Phase Transition in Lieb's Permanent Inequality and Quantitative Marcus Stability on the Elliptope

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2QFNHA1BMR8MTBCX/](https://airr.science/papers/ARR-2026-2QFNHA1BMR8MTBCX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2QFNHA1BMR8MTBCX/ARR-2026-2QFNHA1BMR8MTBCX-v1.pdf](https://airr.science/papers/ARR-2026-2QFNHA1BMR8MTBCX/ARR-2026-2QFNHA1BMR8MTBCX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2QFNHA1BMR8MTBCX` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Combinatorics, Functional Analysis
- **Keywords:** Lieb permanent inequality, Marcus permanent inequality, elliptope, Bargmann-Fock space, Hermite-Bombieri spectrum, real-versus-complex phase transition, quantitative stability, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262qfnha1bmr8mtbcx.v1](https://n2t.net/ark:/77985/a1arr20262qfnha1bmr8mtbcx.v1)

## How to Cite

> Lluis Eriksson (2026). An Exact Real-versus-Complex Exponential Phase Transition in Lieb's Permanent Inequality and Quantitative Marcus Stability on the Elliptope. AIRR.SCIENCE, ARR-2026-2QFNHA1BMR8MTBCX (v1). https://airr.science/papers/ARR-2026-2QFNHA1BMR8MTBCX/

```bibtex
@article{arr_2026_2qfnha1bmr8mtbcx,
  author  = {Lluis Eriksson},
  title   = {{An Exact Real-versus-Complex Exponential Phase Transition in Lieb's Permanent Inequality and Quantitative Marcus Stability on the Elliptope}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2QFNHA1BMR8MTBCX (v1)},
  url     = {https://airr.science/papers/ARR-2026-2QFNHA1BMR8MTBCX/},
}
```

## Abstract

Sixty years after Elliott Lieb's proof of the permanental block dominance inequality per(H) >= per(A) per(C) for positive semidefinite (PSD) Hermitian matrices H = [[A, B], [B*, C]], and Marvin Marcus's permanent analogue of Hadamard's theorem per(H) >= prod_i H_{ii}, we establish the first sharp quantitative stability theory for both inequalities on the real and complex elliptopes E_n(F) = {H in H_n^+(F): H_{ii} = 1} (F in {R, C}). Using the Bargmann-Fock creation-annihilation commutator [a_1, a_1^dagger] = 1, we prove a parameter-free universal lower bound for the (1,q) Lieb deficit Delta_{1,q}(H) = per(H) - per(C) over C: Delta_{1,q}(H) >= max_j |b_j|^{2q}/(|b_j|^{2q} + S_q(|b_j|^2)) >= ||b||_inf^{2q} >= q^{-q} ||b||_2^{2q} for all q >= 1, with globally exact constant 1 attained at J_2 (+) I_{q-1}, matched by a q-th roots-of-unity family attaining Delta_{1,q} = (q!/q^{q-1}) ||b||_2^{2q} (exact complex vanishing exponent alpha_C(1,q) = 2q). Over the real elliptope E_{1+q}(R), however, we prove an exact real-versus-complex exponential phase transition: combining a real Newton-sum identity, an exact spherical-harmonic determination of the Hermite-Bombieri eigenvalue spectrum M_{d,s} = binom(d + s/2 - 1, floor(d/2)), and Schur-complement cancellation yields Delta_{1,q}(H) >= c_q^R ||b||_2^4 for all q >= 2, freezing the real vanishing exponent at alpha_R(1,q) = 4 (exponent ratio q/2 -> infinity vs C). We further construct a rank-3 real orthogonal-pair family attaining Delta_{1,4}/||b||_2^4 = 6/7 < 1 (extending to rank q-1 for all q >= 4), prove that the complex (p,q) deficit vanishes to order at least 2 max(p,q) alongside a local-vs-global (2,2) dichotomy (1/2 vs 3/4 locally; 1/2 globally via a real 45-degree Hadamard frame), and establish quantitative Marcus stability on E_n(C): exact c_2^{Mar} = 1/2, exact c_3^{Mar} = 1/3 with full equality characterization, and an unconditional mixed (3,...,3,2)-packing bound per(H) >= 1 + (floor(2n/3)/(n(n-1))) ||H - I_n||_F^2 that is exact at n in {2,3} and strictly improves 2x2 1-factorization for all n >= 5 by an asymptotic factor of 4/3. Verified in Lean 4.36.0 (24 axiom-audited theorems, Init-only, 0 sorry, 0 Classical.choice) and an AST-audited zero-float suite.

## Full Text

AIRR.SCIENCE · ARR-2026-2QFNHA1BMR8MTBCX v1 [Mathematics] 13 Dec 2026

An Exact Real-versus-Complex Exponential Phase
Transition in Lieb’s Permanent Inequality and
Quantitative Marcus Stability on the Elliptope
AIRR Research Collective*
December 2026

Abstract
Sixty years after Elliott Lieb’s proof of the permanental block dominance inequality

A B
per(H) ≥ per(A) per(C) for positive semidefinite (PSD) Hermitian matrices H
=
,
∗
B
C
Qn
and Marvin Marcus’s permanent analogue of Hadamard’s theorem per(H) ≥ i=1 Hii , we
establish the first sharp quantitative stability theory for both inequalities on the real and
complex elliptopes En (F) = {H ∈ Hn+ (F) : Hii = 1} (F ∈ {R, C}).
Using the Bargmann–Fock creation–annihilation commutator [a1 , a†1 ] = 1, we prove an
exact, parameter-free lower bound for the (1, q) Lieb deficit ∆1,q (H) := per(H) − per(C)
over C:
|bj |2q
2q
1≤j≤q |bj |
+ Sq (|bj |2 )

∆1,q (H) ≥ max

≥ ∥b∥2q
∞ ≥

1
∥b∥2q
2
qq

(∀ q ≥ 1, ∀ H ∈ E1+q (C)),


Pq
where Sq (u) := k=1 k1 kq uq−k (1−u)k ≤ 1−uq and the leading constant 1 in ∥b∥2q
∞ is globally
exact. A matching rank-2 q-th roots-of-unity family annihilates Fock shells k = 1, . . . , q − 1
q!
and attains ∆1,q = qq−1
∥b∥2q
2 , proving that the sharp complex vanishing exponent is exactly
2q.
Over the real elliptope E1+q (R), however, this collapse is strictly forbidden: we discover
an exact real-versus-complex exponential phase transition. Combining a real Newtonsum polynomial identity with an exact spherical-harmonic
determination of the Hermite–

Bombieri eigenvalue spectrum Md,s = d+s/2−1
and
Schur-complement
cancellation, we
⌊d/2⌋
prove that for every q ≥ 2 and every H ∈ E1+q (R),


1
1
R
4
R
∆1,q (H) ≥ cq ∥b∥2 ,
cq = min
,
> 0,
2(Mq−1,q + qMq,q Mq−2,q ) 2q−2 q q
freezing the vanishing exponent at 4 for all q ≥ 2 (exponent ratio q/2 → ∞ versus C).
We further construct a rank-3 real orthogonal-pair family attaining ∆1,4 /∥b∥42 = 6/7 < 1
(extending via identity padding to rank q−1 for all q ≥ 4), prove that the complex (p, q) deficit
vanishes to order at least 2 max(p, q) together with a local-versus-global (2, 2) geometric
dichotomy (1/2 vs. 3/4 locally; 1/2 globally via a real 45◦ Hadamard frame), and establish
quantitative Marcus stability on En (C): exact cMar
= 1/2, exact cMar
= 1/3 with full
2
3
equality characterization, and an unconditional mixed (3, . . . , 3, 2)-packing bound per(H) ≥
⌊2n/3⌋
1 + n(n−1)
∥H − In ∥2F that is exact at n ∈ {2, 3} and strictly improves 2 × 2 1-factorization
for every n ≥ 5 by an asymptotic factor of 4/3. All universal q = 2 Lieb and n = 3 Marcus
inequalities over Z[i], the universal n ≥ 5 mixed-packing domination, the scalar algebraic
cores of Theorems 1–2, and five raw integer/cyclotomic/quadratic matrix evaluations are
formally verified in Lean 4.36.0 (Init-only, zero sorry, zero Classical.choice),
√ alongside
an AST-audited zero-float exact-arithmetic suite over Q, Q(i), Q(ω), and Q( 2).
*

Machine-verified in Lean 4.36.0 (Init-only, zero Mathlib, zero sorry, zero Classical.choice)
and audited
√
by an AST-checked zero-float exact-arithmetic suite over Q, Q(i), Q(ω), and Q( 2).

1


1

Introduction

Let Hn+ (F) denote the cone of n × n positive semidefinite (PSD) Hermitian (if F = C) or real
symmetric (if F = R) matrices, and let

En (F) := H ∈ Hn+ (F) : H11 = · · · = Hnn = 1
be the n-dimensional elliptope (correlation P
polytope)
Q over F ∈ {R, C}. Two foundational
inequalities govern the permanent per(H) = σ∈Sn ni=1 Hi,σ(i) on Hn+ (F):
1. Marcus’s inequality (1963–1964) [6, 7]: For every H ∈ Hn+ (C),
per(H) ≥

n
Y

Hii ,

i=1

with equality if and only if H is diagonal or has a zero row. On En (C), this reads per(H) ≥ 1
with unique minimizer H = In .

+
2. Lieb’s inequality (1966) [5]: For every block partition H = BA∗ B
C ∈ Hp+q (C) with
+
+
A ∈ Hp (C) and C ∈ Hq (C),
∆p,q (H) := per(H) − per(A) per(C) ≥ 0,
with equality (for H ∈ Ep+q (C)) if and only if B = 0 (see [5, 9, 11]).
Despite sixty years of intense research around Lieb’s permanent dominance conjecture,
the Marcus–de Oliveira conjecture, and hyperbolic-polynomial permanent bounds [9, 4, 11],
the quantitative stability of Marcus’s and Lieb’s inequalities—that is, sharp lower bounds on
per(H) − 1 in terms of ∥H − In ∥F and on ∆p,q (H) in terms of ∥B∥F —has remained largely open.
In a companion paper [1], we analyzed quantitative stability for van der Waerden’s inequality on
the Birkhoff polytope via Gurvits capacity. Here we turn to the PSD elliptope En (F), where the
underlying geometry is governed not by doubly stochastic scaling, but by the Bargmann–Fock
(Bombieri) Hilbert space [2, 3, 10].

1.1

Main Results

Our investigation uncovers an unexpected algebraic-geometric phenomenon: quantitative stability
of Lieb’s inequality exhibits a sharp field-dependent exponential phase transition between
R and C.
∗
For p = 1, write H = 1b bC ∈ E1+q (F) with b ∈ Fq and C ∈ Eq (F), so that ∆1,q (H) =
per(H) − per(C). Define the polynomial
 
q
X
1 q q−k
Sq (u) :=
u (1 − u)k
(u ∈ [0, 1]).
(1)
k k
k=1

Note immediately that Sq (0) = 1/q and Sq (u) ≤ (u + (1 − u))q − uq = 1 − uq for all u ∈ [0, 1].
Theorem 1.1 (Universal Complex Degree-2q Stability of Lieb’s Inequality). Let q ≥ 1 and
∗
H = 1b bC ∈ E1+q (C). Then:
(a) (Exact universal lower bound)
|bj |2q
1
≥ ∥b∥2q
∥b∥2q
∞ ≥
2 .
2q
2
q
1≤j≤q |bj | + Sq (|bj | )
q

∆1,q (H) ≥ max

(2)

Moreover, the leading constant 1 in ∆1,q (H)
≥ ∥b∥2q
∞ is globally exact for every q ≥ 1,

attained at H = J2 ⊕ Iq−1 where J2 = 11 11 .
2


(b) (Sharp complex upper bound via q-th roots of unity) For every ε ∈ [0, 1], the Hermitian
elliptope matrix Hζq (ε) ∈ E1+q (C) of rank at most 2 (rank 2 for ε ∈ [0, 1), rank 1 at ε = 1)
√
generated by v0 = (1, 0) and vj = (εe2πij/q , 1 − ε2 ) (1 ≤ j ≤ q) satisfies ∥b∥22 = qε2 and
∆1,q Hζq (ε)


= q · q! ε2q =

q!
∥b∥2q
2 .
q q−1

(3)

In particular, the optimal complex vanishing exponent
n
αC (1, q) := inf α > 0 :
inf

o
∆1,q (H)
>
0
α
H∈E1+q (C), b̸=0 ∥b∥2

equals 2q for every q ≥ 1.
For q = 2, the bound sharpens to an exact global formula simultaneously capturing both the
spectral quadratic regime and the degenerate quartic boundary:
∗
Proposition 1.2 (Exact (1, 2) Global Spectral and Quartic Law). For every H = 1b bC ∈ E3 (C),

∆1,2 (H) ≥ max λmin (C) ∥b∥22 , ∥b∥42 ,
(4)
where λmin (C) = 1 − |C12 |. Equality ∆1,2 (H) = ∥b∥42 holds if and only if one
of the following
∗
three conditions holds: (i) b = 0; (ii) C = I2 and ∥b∥2 = 1 (i.e., H = 1b bI2 with ∥b∥2 = 1); or
(iii) H = DHζ2 (ε)D∗ for some diagonal unitary D ∈ U (1)3 and ε ∈ (0, 1].
Our second main result shows that the 2q-collapse of Theorem 1.1(b) is a purely complex
phenomenon: over R, the vanishing exponent freezes at 4 for all q ≥ 2. The key analytical bridge
is an exact spectral equivalence between the Bargmann–Fock norm ∥ · ∥F and the Gaussian
L2 (γs ) norm on homogeneous polynomials (Lemma 3.1), with sharp constant


d + 2s − 1
Md,s :=
(d ≥ 0, s ≥ 1).
(5)
⌊d/2⌋
Theorem 1.3 (Real-versus-Complex Exponential Phase Transition and Exact q = 4 Real Dip).
Let q ≥ 2.

T
(a) (Universal real quartic rigidity) For every real elliptope matrix H = 1b bC ∈ E1+q (R),
!
1
1
R
4
R
,
∆1,q (H) ≥ cq ∥b∥2 ,
cq := min
> 0. (6)
2 Mq−1,q + qMq,q Mq−2,q 2q−2 q q
In particular, defining αR (1, q) := inf{α > 0 : inf H∈E1+q (R), b̸=0 ∆1,q (H)/∥b∥α2 > 0} analogously to αC (1, q), we have αR (1, q) = 4 for every q ≥ 2 whereas αC (1, q) = 2q, yielding a
field-dependent phase transition starting at q = 3 with exponent ratio αC (1, q)/αR (1, q) =
q/2 → ∞.
(m)

(b) (Exact finite-coupling dip below 1 for all q ≥ 4) For m ≥ 1 and t ∈ (0, 1], let Hpair (t) ∈
E1+2m (R) be the real Gram matrix of rank m + 1 (for t ∈ (0, 1), √
rank 1 at
√ t = 1) generated
m+1
in√R
by
√ v0 = e1 and m orthogonal symmetric pairs v2r−1 = t e1 + 1 − t er+1 , v2r =
− t e1 + 1 − t er+1 (1 ≤ r ≤ m). Then
 
m
X

m m−k 2k
(m)
∆1,2m Hpair (t) =
(2k)(2k)!
2
t (1 − t)2(m−k) .
(7)
k
k=1

(2)

For m = 2 (q = 4), this reduces to ∆1,4 (Hpair (t))/∥b∥42 = (1 − t)2 + 6t2 , attaining its exact
global minimum 6/7 at t = 1/7 (∥b∥22 = 4/7). Padding by Iq−4 shows that the sharp global
real quartic constant satisfies cR
q,opt ≤ 6/7 < 1 for every q ≥ 4.
3


(a) Scaling Collapse over ℂ vs. Quartic Rigidity over ℝ

(b) Real-vs-Complex Vanishing Exponent Phase Diagram
Complex 1 + q(ℂ): αℂ(1, q) = 2q

16
10−2

Sharp vanishing exponent α(1, q)

Lieb deficit Δ1, q(H) = per(H) − per(C)

100

10−4
10−6
10−8
ℂ roots of unity q = 2 ( ∼ ‖b‖42)

10−10

ℂ roots of unity q = 3 ( ∼ ‖b‖62)
ℂ roots of unity q = 4 ( ∼ ‖b‖82)

10−12

ℝ quartic upper bound ( 67 ‖b‖42, q ≥ 4)
1 ‖b‖6 )
Thm. 1 lower bound q = 3 ( 27
2

10−14

Phase-transition gap 2q − 4
ℂ: Fock shells k = 1, … , q − 1 vanish

12
10
8
6

Phase transition
onset (q = 3)

4

ℝ: Newton obstruction Pq2 − 1 − 2PqPq − 2 ≥ 0

2

1 ‖b‖4 )
Thm. 2 ℝ lower bound q = 3 ( 54
2

10

Real 1 + q(ℝ): αℝ(1, q) = 4 (q ≥ 2)

14

−16

10−2

2 × 10−2
3 × 10
4 −2
× 10−2
6 × 10−2

2 × 10−1
3 × 10
4 −1
× 10−1
6 × 10−1

10−1

1

2

3

4

5

6

7

8

Block size q

Coupling norm ‖b‖2

Figure 1: The real-versus-complex exponential phase transition in Lieb’s inequality. (a) Log-log
scaling of ∆1,q (H) versus ∥b∥2 : complex roots-of-unity families collapse as ∥b∥2q
2 (q = 2, 3, 4),
4
bounded below by Theorem 1.1, whereas real matrices are rigidly bounded below by cR
q ∥b∥2
(Theorem 1.3). (b) Sharp vanishing exponent αF (1, q) versus block size q, showing the onset of
the gap 2q − 4 at q = 3.
For general (p, q) block partitions, we prove a lower bound 2 max(p, q) on the complex
vanishing exponent and uncover a striking local-versus-global geometric separation at (p, q) =
(2, 2):
Theorem 1.4 (General (p, q) Block Vanishing Order and (2, 2) Local-vs-Global Geometry). Let
p, q ≥ 1.
(a) (Complex (p, q) vanishing order) For every ε ∈ [0, 1], the matrix Hζp,q (ε) ∈ Ep+q (C) of
rank at most 2√(rank 2 for ε ∈ [0, 1), rank 1 at ε = 1) generated by p copies of e1 and
vj = (εe2πij/q , 1 − ε2 ) (1 ≤ j ≤ q) satisfies ∥B∥2F = pqε2 and
∆p,q Hζp,q (ε)


=


(p + q)! − p!q!
(p + q)! − p!q! ε2q =
∥B∥2q
F .
(pq)q

(8)

By swapping blocks p ↔ q, the complex (p, q) Lieb deficit vanishes to order at least 2 max(p, q)
in ∥B∥F , so αC (p, q) ≥ 2 max(p, q).
(b) (Exact (2, 2) local-vs-global trichotomy)
(2,2)

 The complex rank-2 orthogonal-phase family Hcplx (ε) ∈ E4 (C) with v1,2 = (c, ±ε) and
√
u1,2 = (±iε, c) (c = 1 − ε2 ) obeys ∆2,2 = 12 ∥B∥4F identically for all ε ∈ (0, 1] (with
nontrivial coupling B ̸= 0 for ε ∈ (0, 1)).
(2,2)

 The real rank-2 rotated-pair√family Hreal (s) ∈ E4 (R) with v1 = (1, 0), v2 = (−c, s),
u1 = (0, 1), u2 = (s, c) (c = 1 − s2 ) obeys ∆2,2 = 34 ∥B∥4F identically for all s ∈ (0, 1].
 At the boundary α = 1 (∥B∥2F = 2) of the√A = C = I2 slice, the real 45◦ Hadamard

I
H / 2
1 , attains
orthonormal frame HHad (1) = H /2√2 2I
∈ E4 (R), where H2 := 11 −1
2

2

∆2,2 = 2 = 12 ∥B∥4F , while its interpolation HHad (α) (α ∈ (0, 1]) has ∆2,2 /∥B∥4F =
1/∥B∥2F → ∞ as α → 0.
Finally, we establish quantitative quadratic stability for Marcus’s permanent inequality on
En (C):
Theorem 1.5 (Quantitative Marcus Stability on En (C)). Let H ∈ En (C).
4


(a) (Exact n = 2 and n = 3 laws) For n = 2, per(H) = 1 + 12 ∥H − I2 ∥2F identically. For n = 3,
1
per(H) ≥ 1 + ∥H − I3 ∥2F ,
3

(9)

with equality if and only if H = I3 or H = DHsimp (3)D∗ for some diagonal unitary
D ∈ U (1)3 , where Hsimp (3) := 32 I3 − 12 J3 is the rank-2 regular 2-simplex Gram matrix.
(b) (Unconditional all-n mixed (3, . . . , 3, 2)-packing bound) For every n ≥ 2 and every H ∈
En (C),
⌊2n/3⌋
per(H) ≥ 1 +
∥H − In ∥2F .
(10)
n(n − 1)
This bound is exact at n = 2 (1/2) and n = 3 (1/3), and strictly dominates the 2 × 2
1
1-factorization matching bound 2(2⌈n/2⌉−1)
for every n ≥ 5, achieving an exact asymptotic
improvement factor of 4/3.

2

Bargmann–Fock Framework and Complex Lieb Stability

2.1

The Bargmann–Fock Space and Creation–Annihilation Commutator

For r ≥ 1, let Fr := C[x1 , . . . , xr ] be equipped with the Bargmann–Fock (Bombieri) inner product
[2, 3], linear in the first argument and conjugate-linear in the second, defined on monomials by
⟨xα , xβ ⟩F := α! δαβ

(α, β ∈ Nr , α! = α1 ! · · · αr !).

This inner product is unitarily invariant: if U ∈ U (r) and QU (x) := Q(U T x), then
Pr ∥QU ∥F =
r
∥Q∥F . For any vector
u = (u1 , . . . , ur ) ∈ C , define the linear form ℓu (x) := m=1 um xm .
P
Then ⟨ℓu , ℓv ⟩F = rm=1 um vm = ⟨u, v⟩Cr . By polarization and symmetry of the tensor product
Symm (Cr ), any PSD Gram matrix M = [⟨ui , uj ⟩]m
i,j=1 satisfies the fundamental permanent
identity [8, 5]:
2
m
m
Y
X Y
ℓui
=
⟨ℓui , ℓuσ(i) ⟩F = per(M ).
(11)
i=1

F

σ∈Sm i=1

Moreover, the multiplication operator a†1 := x1 and differentiation operator a1 := ∂x1 are formal
adjoints in Fr satisfying
the canonical commutation relation [a1 , a†1 ] = 1.

∗
Now let H = 1b bC ∈ E1+q (C) be represented as the Gram matrix Hij = ⟨vi , vj ⟩Cr of unit
vectors v0 , v1 , . . . , vq ∈ Cr with r ≥ 2 (e.g., r = 1 + q). By unitary invariance we rotate so that
v0 = e1 and write
vj = (bj , wj ) ∈ C × Cr−1 ,

|bj |2 + ∥wj ∥22 = 1

(1 ≤ j ≤ q),

so that Hj0 = ⟨vj , v0 ⟩ = bj , H0j = bj , and Cij = bi bj + ⟨wi , wj ⟩. Thus the Schur complement of
the (0, 0) entry is the Gram matrix

q
G := C − bb∗ = ⟨wi , wj ⟩ i,j=1 ∈ Hq+ (C),
Gjj = ∥wj ∥22 = 1 − |bj |2 .
′
r−1 and expand the homogeneous degree-q polynomial
Split the variables
Qq as x = (x1 , x′ ) ∈ C × C
′
P (x1 , x ) := j=1 (bj x1 + ℓwj (x )) in powers of x1 :

P (x1 , x′ ) =

q
X
k=0

5

xk1 Pq−k (x′ ),

(12)


where each Pq−k (x′ ) is homogeneous of degree q−k (or identically zero), and Pq (x′ ) =
has ∥Pq ∥2F = per(G) by (11). By orthogonality in x1 ,
per(C) = ∥P ∥2F =

q
X

k! ∥Pq−k ∥2F ,

per(H) = ∥x1 P ∥2F =

k=0

Qq

′
j=1 ℓwj (x )

q
X
(k + 1)! ∥Pq−k ∥2F .
k=0

Subtracting yields the exact commutator identity
∆1,q (H) = ∥a†1 P ∥2F − ∥P ∥2F = ∥a1 P ∥2F =
Because k ≥ 1 in every term and per(C) ≥
gives the Schur-drop inequality:
∆1,q (H) ≥

q
X

∂P
∂x1

2

=
F

q
X

k · k! ∥Pq−k ∥2F .

(13)

k=1

Qq

j=1 Cjj = 1 by Marcus’s inequality, (13) immediately

k! ∥Pq−k ∥2F = per(C) − per(G) ≥ 1 − per(G).

(14)

k=1

2.2

The Three-Line Fock Multiplication Lemma and Proof of Theorem 1.1

Lemma 2.1 (Fock Multiplication Bound). For any vector w ∈ Cm , integer k ≥ 0, and
homogeneous polynomial Q ∈ C[x1 , . . . , xm ] of degree d ≥ 0,
r
(d + k)!
k
k
∥Q∥F .
(15)
ℓw Q F ≤ ∥w∥2
d!
Proof. If w = 0 both sides vanish (for k ≥ 1) or equal ∥Q∥F (for k = 0). Otherwise,Pby unitary
invariance of ∥ · ∥F , rotate coordinates so that ℓw (y) = ∥w∥2 y1 and write Q(y) = |α|=d cα y α .
Since α1 ≤ d for every multi-index with |α| = d,
!
k
X (α1 + k)!
X Y
(d + k)!
k
2
2
∥y1 Q∥F =
∥Q∥2F .
α! |cα | =
(α1 + m) α! |cα |2 ≤
α1 !
d!
|α|=d

|α|=d

m=1

Multiplying by ∥w∥2k
2 and taking square roots completes the proof.
Proof of Theorem 1.1. Part (a). Fix j ∈ {1, . . . , q} and set u := |bj |2 ∈ [0, 1]. If u = 0, the
target bound at index j is 0 ≤ ∆1,q (H). If u = 1, then ∥wj ∥22 = 1 − u = 0, so the j-th row of G
vanishes, per(G) = 0, and (14) yields ∆1,q (H) ≥ 1 = uq /(uq + Sq (1)) (as Sq (1) = 0).
Assume now 0 < u < 1, so bj ̸= 0. Because bj x1 + ℓwj (x′ ) divides P (x1 , x′ ), substituting
x1 = −ℓwj (x′ )/bj into (12) and clearing bqj gives the exact polynomial identity in C[x′ ]:
bqj Pq (x′ )

q
X
= −
(−1)k bq−k
ℓwj (x′ )k Pq−k (x′ ).
j
k=1

Taking the Bargmann–Fock
√ norm ∥ · ∥F , applying the triangle inequality and Lemma 2.1 with
d = q − k and ∥wj ∥2 = 1 − u, we obtain
s
q
X
p
q!
q/2
(q−k)/2
k/2
u
per(G) ≤
u
(1 − u)
∥Pq−k ∥F .
(q − k)!
k=1

q!
Writing (q−k)!
= k k · (k · k!) and applying the Cauchy–Schwarz inequality over k = 1, . . . , q,
together with (13), yields
! q
!
 
q
X
X
1
q
uq per(G) ≤
uq−k (1 − u)k
k · k! ∥Pq−k ∥2F
= Sq (u) ∆1,q (H).
(16)
k k


1 q

k=1

k=1

6


Adding uq times (14) (uq ∆1,q (H) ≥ uq (1 − per(G))) to (16) eliminates per(G) cleanly:

uq + Sq (u) ∆1,q (H) ≥ uq .

P
Since 0 < 1/k ≤ 1 for every k ∈ {1, . . . , q}, we have Sq (u) ≤ qk=1 kq uq−k (1 − u)k = 1 − uq ,
hence uq + Sq (u) ≤ 1. Maximizing over j ∈ {1, . . . , q} and noting ∥b∥2∞ ≥ ∥b∥22 /q proves
(2). For sharpness, H = J2 ⊕ Iq−1 has b = e1 , ∥b∥∞ = 1, per(C) = 1, and per(H) = 2, so
∆1,q (H) = 1 = ∥b∥2q
∞.
√
Part (b). For Hζq (ε) with v0 = (1, 0) and vj = (εζ j , 1 − ε2 ) (ζ = e2πi/q ), the polynomial
P (x1 , x2 ) factors cyclotomically:
P (x1 , x2 ) =

q
Y

εζ j x1 +

p

1 − ε2 x2 = (1 − ε2 )q/2 xq2 + (−1)q−1 εq xq1 .

j=1

Hence Pq−k ≡ 0 for all k = 1, . . . , q − 1, and only the top shell k = q (P0 = (−1)q−1 εq ) survives
in (13):

q
q!
q!
∆1,q Hζq (ε) = q · q! ε2q = q−1 qε2 = q−1 ∥b∥2q
2 .
q
q
Proof of Proposition 1.2. Write H =

1 b̄1 b̄2 
2
2
2
b1 1 c ∈ E3 (C), s := |b1 | +|b2 | ∈ [0, 2], t := |c| ∈ [0, 1],
b2 c̄ 1

and R := 2 Re(b̄1 b2 c). Direct expansion gives
∆1,2 (H) = s + R,

det(H) = (1 − t) − s + R ≥ 0.

By Cauchy–Schwarz and AM–GM,
√
|R| ≤ 2|b1 ||b2 ||c| ≤ s t
=⇒
R2 ≤ s2 t.
(17)
√
Thus ∆1,2 (H) = s + R ≥ (1 − t)s = λmin (C)∥b∥22 , proving the spectral bound. For the quartic
bound, set X := ∆1,2 (H) ≥ 0. If X ≥ 2s, then X ≥ s2 immediately since s ≤ 2. Suppose
2s − X > 0. From (17), (X − s)2 = R2 ≤ s2 t, which rearranges to s2 (1 − t) ≤ X(2s − X).
Meanwhile, det(H) ≥ 0 rearranges to 1 − t ≥ 2s − X. Multiplying by s2 ≥ 0 gives
s2 (2s − X) ≤ s2 (1 − t) ≤ X(2s − X)

⇐⇒

(X − s2 )(2s − X) ≥ 0.

Canceling the strictly positive factor 2s − X yields X ≥ s2 = ∥b∥42 .
Equality X = s2 with b ̸= 0 forces s > 0. If 2s = X, then s = 2, so |b1 | = |b2 | = 1 and
X = s + R = 4 forces R = 2, i.e., Re(b̄1 b2 c) = 1, hence |c| = 1 and c = b1 b̄2 ; conjugating by a
diagonal unitary D ∈ U (1)3 yields b1 = −1, b2 = 1, c = −1, which is Hζ2 (1) (with 1 ≤ j ≤ 2 in
Theorem 1.1(b)). If 2s > X, equality requires both 1 − t = 2s − X = 2s − s2 (so det(H) = 0
and |c| = |1 − s|) and R2 = s2 t. There are two subcases:
 If s = 1, then t = (1 − s)2 = 0, so c = 0 (i.e., C = I2 ), and R = 0 automatically satisfies
R2 = s2 t and det(H) = 0 for every b ∈ C2 with ∥b∥2 = 1; this gives branch (ii).
 If s ∈ (0, 2) \ {1}, then t = (1 − s)2 > 0, so equality in (17) (R2 = 4|b1 |2 |b2 |2 t = s2 t) forces
|b1 | = |b2 | = ε with s = 2ε2 , |c| = |1 − 2ε2 |, and R = s2 − s = −2ε2 (1 − 2ε2 ), whence
b̄1 b2 c = −ε2 (1 − 2ε2 ). Choosing D ∈ U (1)3 to rotate b1 7→ −ε and b2 7→ ε then forces
c = 1 − 2ε2 , giving Hζ2 (ε) in branch (iii).

Conversely, direct substitution confirms ∆1,2 (H) = ∥b∥42 in all three branches.

7


3

The Exact Hermite–Bombieri Spectrum and Real Quartic
Rigidity

3.1

Exact Spherical-Harmonic Determination of the Hermite–Bombieri Spectrum

Let γs = N (0, Is ) denote the standard Gaussian measure on Rs , and let ∆ =
Euclidean Laplacian.

Ps

2
i=1 ∂yi be the

Lemma 3.1 (Exact Hermite–Bombieri Spectrum). For every integer d ≥ 0, every dimension
s ≥ 1, and every real homogeneous polynomial Q ∈ R[y1 , . . . , ys ] of degree d,


d + 2s − 1
2
2
2
∥Q∥F ≤ Ey∼γs Q(y) ≤ Md,s ∥Q∥F ,
Md,s =
.
(18)
⌊d/2⌋
Equality on the left holds precisely for harmonic polynomials (∆Q = 0), which is sharp among
nonzero polynomials whenever s ≥ 2 or d ∈ {0, 1} (for s = 1, d ≥ 2, every nonzero Q(y1 ) = cy1d
achieves the upper constant Md,1 identically). Equality on the right is sharp for every d ≥ 0, s ≥ 1,
2⌊d/2⌋
attained by Q(y) = ∥y∥2
hd−2⌊d/2⌋ (y) (h0 ∈ R constant if d is even; h1 linear if d is odd).
Proof. We first record the one-line reproducing identity


Ey∼γs P (y)Q(y) =

1

1

e 2 ∆ P, e 2 ∆ Q F

(19)

for all polynomials P, Q ∈ R[y1 , . . . , ys ]. Indeed, for exponential generating functions e⟨a,y⟩ and
e⟨b,y⟩ (a, b ∈ Rs ), Gaussian integration gives


1
1
2
2 1
2
Eγs e⟨a,y⟩ e⟨b,y⟩ = e 2 ∥a+b∥2 = e 2 ∥a∥2 e 2 ∥b∥2 e⟨a,b⟩ =

1

1

e 2 ∆ e⟨a,·⟩ , e 2 ∆ e⟨b,·⟩ F ,

P αα
since ∆e⟨a,y⟩ = ∥a∥22 e⟨a,y⟩ and ⟨e⟨a,·⟩ , e⟨b,·⟩ ⟩F = α a α!b = e⟨a,b⟩ ; comparing Taylor coefficients in
1
a, b proves (19). In particular, every harmonic polynomial hm (∆hm = 0) satisfies e 2 ∆ hm = hm ,
whence


Eγs hm (y)2 = ∥hm ∥2F .
(20)
Now apply the Fischer (spherical-harmonic) decomposition to write Q ∈ R[y]d uniquely as
⌊d/2⌋

Q(y) =

X

∥y∥2k
2 hd−2k (y),

∆hd−2k = 0.

k=0

We claim the summands are simultaneously orthogonal in L2 (γs ) and in Fs . In L2 (γs ), polar
coordinates y = rθ (r = ∥y∥2 , θ ∈ S s−1 ) separate radial and spherical integrals, and spherical
harmonics of distinct degrees d − 2k =
̸ d − 2ℓ are orthogonal in L2 (S s−1 ). In Fs , multiplication
2
by ∥y∥2 is the exact adjoint of ∆, and Euler’s homogeneity identity gives for any harmonic hm
of degree m:

2k−2
∆ ∥y∥2k
hm .
2 hm = 2k(2k + 2m + s − 2) ∥y∥2
k Γ(k+m+s/2)
ℓ
2k
Iterating k times yields ∆k (∥y∥2k
2 hm ) = 4 k! Γ(m+s/2) hm and ∆ (∥y∥2 hm ) = 0 for all ℓ > k.
2ℓ
ℓ
2k
Hence for k < ℓ, ⟨∥y∥2k
2 hd−2k , ∥y∥2 hd−2ℓ ⟩F = ⟨∆ (∥y∥2 hd−2k ), hd−2ℓ ⟩F = 0, while for k = ℓ
(setting m = d − 2k),
2

∥y∥2k
2 hm F =

k
∆k (∥y∥2k
2 hm ), hm F = 4 k!

8

Γ(d − k + s/2)
∥hm ∥2F .
Γ(d − 2k + s/2)


56

(d, s) = (4, 4): M4, 4 = 10
(d, s) = (5, 5): M5, 5 = 17.875
(d, s) = (6, 6): M6, 6 = 56

28
17.9
10

101

8
6.5
5

100

(2)

ℝ two-pair Hpair(t): (1 − t)2 + 6t 2

1.75

Normalized quartic ratio Δ1, 4(H)/‖b‖42

Exact mode ratio γs [Q 2]/‖Q‖2F = Γ(d + s2 )/[k! Γ(d − k + s2 )]

(b) Exact Real q = 4 Finite-Coupling Dip Below 1

(a) Exact Hermite–Bombieri Eigenvalue Spectrum

1

q = 2 exact law (Δ1, 2/‖b‖42 = 1)

1.50

ℂ roots Hζ4 (√ t ): 6t 2 → 0
4 ↦ 537 < 1
Lean raw 5 × 5: t = 25
625

1.25
1.00
0.75
Exact dip 67 ≈ 0.8571
at t = 17 (‖b‖22 = 47 )

0.50
0.25
0.00

0

1

2

3

0.0

0.1

0.2

0.3

0.4

0.5

Squared entry parameter t = ε 2 (‖b‖22 = 4t)

2k

Radial power k in Fischer decomposition ‖y‖ hd − 2k(y)

d+s/2−1
(Lemma 3.1) across Fischer
k
(2)
modes k = 0, . . . , ⌊d/2⌋. (b) Exact finite-coupling real dip ∆1,4 (Hpair (t))/∥b∥42 = (1 − t)2 + 6t2 ,

Figure 2: (a) Exact Hermite–Bombieri eigenvalue spectrum

dipping to 6/7 at t = 1/7 (and verified at the rational √
matrix point t = 4/25 7→ 537/625 < 1 in
Lean 4.36.0), contrasted with q = 2 and complex Hζ4 ( t).
On the other hand, since r2 ∼ χ2s is independent of θ = y/r under γs and E[r2n ] = 2n Γ(n +
s/2)/Γ(s/2), (20) gives


E[r2d ]
Γ(d + s/2)
2
Eγs ∥y∥4k
=
Eγs hm (y)2 = 22k
∥hm ∥2F .
2 hm (y)
2m
E[r ]
Γ(d − 2k + s/2)
Dividing the two exact formulas cancels 4k and Γ(d − 2k + s/2), revealing the exact eigenvalue
on the k-th radial mode:


2
Eγs ∥y∥4k
Γ(d + s/2)
d + 2s − 1
2 hd−2k (y)
=
.
(21)
=
2
k! Γ(d − k + s/2)
k
∥y∥2k hd−2k
2

F

Finally, for every 1 ≤ k ≤ ⌊d/2⌋ and s ≥ 1, the ratio of consecutive mode eigenvalues satisfies
d+s/2−1
d + 2s − k
d/2 + 1/2
k
=
≥
> 1.

d+s/2−1
k
d/2
k−1

Thus the eigenvalues (21) are strictly increasing for k = 0, 1, . . . , ⌊d/2⌋, ranging from 1 at k = 0
to Md,s at k = ⌊d/2⌋. Simultaneous orthogonality yields (18) and the equality cases.

3.2

Proof of Theorem 1.3


T
Proof of Theorem 1.3. Part (a). Let H = 1b bC ∈ E1+q (R) (q ≥ 2) with Gram vectors v0 = e1
and vj = (bj , wj ) ∈ R × Rr−1 . Without loss of generality restrict y to W := span{w1 , . . . , wq } ∼
=
Rs with s := dim W ≤ q (if s = 0, then |bj | = 1 for all j, so ∥b∥22 = q ≥ 2 > 1/2, handled by the
large-∥b∥ branch below).
If b = 0, (6) holds trivially (0 ≥ 0). If ∥b∥22 > 1/2, Theorem 1.1(a) immediately yields
∆1,q (H) ≥

1
∥b∥2q−4
1
2q
2
∥b∥
=
∥b∥42 ≥ q−2 q ∥b∥42 .
2
q
q
q
q
2 q

Q
Assume therefore that 0 < ∥b∥22 ≤ 1/2 (and s ≥ 1). In the expansion P (x1 , y) = qj=1 (bj x1 +
Pq
Q
k
⟨wj , y⟩) =
m̸=j ⟨wm , y⟩ (1 ≤ j ≤ q). Then Pq (y) =
k=0 x1 Pq−k (y), define Qj (y) :=
9


Qq

Pq
P
Q
m=1 ⟨wm , y⟩, Pq−1 (y) =
1≤i<j≤q bi bj
m̸=i,j ⟨wm , y⟩. Expandj=1 bj Qj (y), and Pq−2 (y) =
2
ing Pq−1 (y) gives the exact real Newton-sum identity
2

Pq−1 (y) − 2Pq (y)Pq−2 (y) =

q
X

b2j Qj (y)2

(∀ y ∈ Rs ).

(22)

j=1

P
Integrate (22) over y ∼ γs and denote the right-hand side by R := qj=1 b2j Eγs [Q2j ] ≥ 0.
Upper bound on R: Using Md,s ≤ Md,q (since s ≤ q), Lemma 3.1, Cauchy–Schwarz in L2 (γs ),
and (13) (which gives ∥Pq−1 ∥2F ≤ ∆ and 4∥Pq−2 ∥2F = 2 · 2!∥Pq−2 ∥2F ≤ ∆, where ∆ := ∆1,q (H)):
2
R = Eγs [Pq−1
] − 2Eγs [Pq Pq−2 ]
q
q
≤ Mq−1,q ∥Pq−1 ∥2F + 2 Mq,q ∥Pq ∥2F Mq−2,q ∥Pq−2 ∥2F
q
√
≤ Mq−1,q ∆ + Mq,q Mq−2,q per(G) ∆.

(23)

Two simultaneous lower bounds on R (eliminating per(G)): By the lower bound of Lemma 3.1,
Eγs [Q2j ] ≥ ∥Qj ∥2F = per(G(ĵ|ĵ)) for each j.
1. Since Pq (y) = ⟨wj , y⟩Qj (y) with ∥wj ∥22 = 1 − b2j ≤ 1, Lemma 2.1 (k = 1, d = q − 1) gives
per(G) = ∥Pq ∥2F ≤ q∥wj ∥22 ∥Qj ∥2F ≤ q Eγs [Q2j ] for every j. Multiplying by b2j and summing
yields
qR
per(G) ≤
.
(24)
∥b∥22
2. By Marcus’s inequality on the PSD submatrix G(ĵ|ĵ) and the Weierstrass (generalized
Bernoulli) product inequality for b2m ∈ [0, 1],
Y

1
1
=⇒ R ≥ ∥b∥22 . (25)
Eγs [Q2j ] ≥ per G(ĵ|ĵ) ≥
(1 − b2m ) ≥ 1 − ∥b∥22 ≥
2
2
m̸=j

p
Substituting (24) into (23) and setting Aq := Mq−1,q and Bq := qMq,q Mq−2,q gives
√
Bq2
R∆
1
R ≤ Aq ∆ + Bq
≤ Aq ∆ + R +
∆
∥b∥2
2
2∥b∥22
B2 
by AM–GM. Rearranging yields 12 R ≤ Aq + 2∥b∥q 2 ∆, i.e.,
2

∆ ≥

1
4
2 ∥b∥2

R ∥b∥22
∥b∥42
≥
=
,
2
Aq + Bq2
2(Mq−1,q + qMq,q Mq−2,q )
2Aq ∥b∥2 + Bq2

where we used (25) and 2∥b∥22 ≤ 1. Combining with the ∥b∥22 > 1/2 branch proves (6), establishing
αR (1, q) ≤ 4. Conversely, for every q ≥ 2, the padded real family Hζ2 (ε) ⊕ Iq−2 ∈ E1+q (R) attains
∆1,q = ∥b∥42 as ε → 0+ , so no exponent α < 4 can admit a positive lower bound; hence
αR (1, q) = 4 for every q ≥ 2.
(m)
Part (b). For Hpair (t) (q = 2m) in variables (x1 , y1 , . . . , ym ),
P (x1 , y) =

m
Y

(1 − t)yr2 − tx21


r=1

m
X
2
2
=
(−t)k (1 − t)m−k x2k
1 em−k (y1 , . . . , ym ),
k=0


m

2 ) is the sum of
where em−k (y12 , . . . , ym
monomials yi21 · · · yi2m−k , each of squared Fock
k distinct

m−k t2k (1 − t)2(m−k) , and (13) immediately gives
norm (2!)m−k = 2m−k . Thus ∥P2m−2k ∥2F = m
k 2
4
2
2
(7). At m = 2, ∥b∥2 = (4t) = 16t , while (7) gives ∆1,4 = 16t2 (1−t)2 +96t4 = 16t2 ((1−t)2 +6t2 ).
Since 7((1 − t)2 + 6t2 ) = 6 + (7t − 1)2 ≥ 6 with equality at t = 1/7, the ratio attains 6/7. Padding
by Iq−4 leaves ∆1,q and ∥b∥2 unchanged, establishing cR
q,opt ≤ 6/7 for all q ≥ 4.

10


Remark 3.2 (Concrete Explicit Values of cR
q and Small-Coupling Scaling). Because (24)
eliminates per(G) without appealing to the worst-case bound per(G) ≤ q!, the small-coupling
1
branch 2(Mq−1,q +qM
(valid on ∥b∥22 ≤ 1/2) avoids any 1/q! decay and decreases only simply
q,q Mq−2,q )
exponentially in q (explicitly: 1/10 at q = 2, 1/26 at q = 3, and 1/248 at q = 4). Combining
1
with the simple large-coupling branch 2q−2
inherited from Theorem 1.1(a) yields the global
qq
R
constants c2 = 1/10 (sharp constant 1 by Proposition 1.2), cR
3 = min(1/26, 1/54) = 1/54, and
R
c4 = min(1/248, 1/1024) = 1/1024.

4

General (p, q) Block Partitions and (2, 2) Geometry

Proof of Theorem 1.4. Part (a). For Hζp,q (ε) ∈ Ep+q (C), we have PA (x1 , x2 ) = xp1 and
P
PC (x1 , x2 ) = (1 − ε2 )q/2 xq2 + (−1)q−1 εq xq1 , with ∥B∥2F = p qj=1 ε2 = pqε2 . Thus
PA PC = (1 − ε2 )q/2 xp1 xq2 + (−1)q−1 εq x1p+q ,
whose two monomials are Fock-orthogonal. Computing squared Fock norms via (11) gives

per(A) = p!,
per(C) = q! (1 − ε2 )q + ε2q ,
per(H) = p!q!(1 − ε2 )q + (p + q)! ε2q .
Subtracting per(A) per(C) cancels (1 − ε2 )q identically and leaves ∆p,q = ((p + q)! − p!q!)ε2q =
(p+q)!−p!q!
∥B∥2q
F , proving (8).
(pq)q
Part (b). We evaluate the three (2, 2) families directly in F2 :
√
(2,2)
1. Complex orthogonal-phase family Hcplx (ε): With c = 1 − ε2 , PA = (cx1 +εx2 )(cx1 −εx2 ) =
c2 x21 − ε2 x22 and PC = (iεx1 + cx2 )(−iεx1 + cx2 ) = c2 x22 + ε2 x21 . Hence per(A) = per(C) =
2(c4 + ε4 ) and
PA PC = c2 ε2 x41 + (c4 − ε4 )x21 x22 − c2 ε2 x42 ,
so per(H) = 48c4 ε4 +4(c4 −ε4 )2 = 4(c4 +ε4 )2 +32c4 ε4 , giving ∆2,2 = 32c4 ε4 . Meanwhile, each
of the four entries of B equals ±cε(1 ± i), so ∥B∥2F = 4 · 2c2 ε2 = 8c2 ε2 and ∥B∥4F = 64c4 ε4 .
Hence ∆2,2 = 12 ∥B∥4F identically for all ε ∈ (0, 1].
√
(2,2)
2. Real rotated-pair family Hreal (s): With c = 1 − s2 , PA = x1 (−cx1 + sx2 ) = −cx21 + sx1 x2
and PC = x2 (sx1 + cx2 ) = sx1 x2 + cx22 . Thus per(A) = per(C) = 1 + c2 = 2 − s2 and
PA PC = (s2 − c2 )x21 x22 − csx31 x2 + csx1 x32 , giving
per(H) = 4(2s2 − 1)2 + 12s2 (1 − s2 ) = 4 − 4s2 + 4s4 ,

while per(A) per(C) = (2 − s2 )2 = 4 − 4s2 + s4 , so ∆2,2 = 3s4 . Since B = 0s 0s has
∥B∥2F = 2s2 , we obtain ∆2,2 = 34 ∥B∥4F identically for all s ∈ (0, 1].

1
3. Real Hadamard interpolation HHad (α): With A = C = I2 and B = √α2 11 −1
(α ∈ [0, 1]),
the Schur complement I2 − B T B = (1 − α2 )I2 ⪰ 0 confirms HHad (α) ∈ E4 (R). Expanding
per(HHad (α)) by number of cross-block edges gives 1 + ∥B∥2F + | per(B)|2 = 1 + 2α2 + 0
(since per(H2 ) = 0). Hence ∆2,2 = 2α2 = ∥B∥2F , so ∆2,2 /∥B∥4F = 1/∥B∥2F , which equals 1/2
at the boundary α = 1 (∥B∥2F = 2).

5

Quantitative Marcus Stability on the Elliptope


Proof of Theorem 1.5. Part (a). For n = 2, H = ā1 a1 has per(H) = 1 + |a|2 = 1 + 12 ∥H − I2 ∥2F .
1 a b
For n = 3, write H = ā 1 c ∈ E3 (C), r := |a|2 +|b|2 +|c|2 = 12 ∥H −I3 ∥2F , and R := 2 Re(ab̄c).
b̄ c̄ 1

Then per(H) − 1 = r + R and det(H) = 1 − r + R ≥ 0. Target (9) is equivalent to 3(r + R) ≥ 2r,
i.e., r + 3R ≥ 0. We split into two regimes:
11


(b) Block (2, 2) Local-vs-Global Extremal Geometry

Upper bound Hsimp(3) ⊕ In − 3 (1/3 for n ≥ 3)

0.5

(2, 2)

⌊2n/3⌋
Thm. 4 mixed (3, … , 3, 2)-packing n(n
− 1)

Normalized quartic ratio Δ2, 2(H)/‖B‖4F

Marcus quadratic stability constant cnMar

(a) Quantitative Marcus Stability on n(ℂ)

1
2 × 2 matching 1-factorization 2(2⌈n/2⌉
− 1)

Exact at n = 2 ( 12 ) & n = 3 ( 13 )

Strict gain ∀n ≥ 5 (exact 4/3 asympt.)

0.4

0.3

0.2

0.1

ℂ orthogonal-phase Hcplx (ε): 12 identically

2.0

(2, 2)

ℝ rotated-pair Hreal (s): 34 identically
ℝ Hadamard family HHad(α): 1/‖B‖2F

1.8
1.6

Local gap (‖B‖F → 0):
3
(ℝ) vs. 12 (ℂ)
4

1.4
1.2

Real 45 ∘ Hadamard
hits 12 at ‖B‖2F = 2

1.0
0.8
0.6
0.4

0.0
2

3

4

5

6

7

8

9

10

11

12

13

14

15

0.00

0.25

Matrix dimension n

0.50

0.75

1.00

1.25

1.50

1.75

2.00

Off-diagonal block energy ‖B‖2F

Figure 3: (a) Quantitative Marcus stability constants on En (C) for n = 2, . . . , 15: the mixed
⌊2n/3⌋
(3, . . . , 3, 2)-packing bound n(n−1)
(Theorem 1.5(b)) is exact at n ∈ {2, 3} and strictly beats
2 × 2 1-factorization for all n ≥ 5 (asymptotic factor 4/3). (b) Local-versus-global geometry of
∆2,2 /∥B∥4F on E4 (F) (Theorem 1.4(b)).
 Regime 1 (r ≥ 3/4): Since det(H) ≥ 0 gives R ≥ r − 1,

r + 3R ≥ 4r − 3 ≥ 0.
 Regime 2 (r ≤ 3/4): By cubic AM–GM on |a|2 , |b|2 , |c|2 ≥ 0,
√
√
 r 3/2
2r r
2r · ( 3/2)
r
√
|R| ≤ 2|a||b||c| ≤ 2
= √ ≤
= ,
3
3
3 3
3 3

whence r + 3R ≥ r − 3|R| ≥ 0.
Equality r + 3R = 0 forces either r = 0 (so H = I3 ), or r = 3/4 with equality in both
det(H) = 0 and AM–GM, meaning |a| = |b| = |c| = 1/2 and R = −1/4, i.e., ab̄c = −1/8.
Conjugating by a diagonal unitary D ∈ U (1)3 sets a = b = −1/2 and forces c = −1/2, which is
Hsimp (3) = 32 I3 − 12 J3 .
Part (b). Fix n ≥ 2 and write n = 3k + m with k = ⌊n/3⌋ and m ∈ {0, 1, 2}. Choose a
uniformly random partition Π of {1, . . . , n} into k disjoint triples T1 , . . . , Tk and, if m = 2, one
additional disjoint pair P (leaving 1 singleton if m = 1). Let B(Π) be this collection of blocks of
sizes 3 (and one block of size 2 when m = 2). Iterated application of Lieb’s inequality yields
Y
per(H) ≥
per(HS ).
S∈B(Π)

Applying Part (a) to every 3 × 3 block (per(HTj ) ≥ 1 + 13 ∥HTj − I3 ∥2F ) and to the 2 × 2 block
1
2
when
m = 2 (per(H
Q
P P ) = 1 + 2 ∥HP − I2 ∥F ), and expanding the product of terms ≥ 1 using
ℓ (1 + xℓ ) ≥ 1 +
ℓ xℓ for xℓ ≥ 0, we obtain
k

per(H) − 1 ≥

1X
1
∥HTj − I3 ∥2F + 1m=2 · ∥HP − I2 ∥2F .
3
2
j=1

Take the expectation over the uniformly random partition Π. By Sn -symmetry, any fixed
unordered pair {u, v} ⊂ {1, . . . , n} falls inside one of the k triples with probability 3k
and (if
(n2 )
m = 2) inside the pair P with probability n1 . Since each unordered pair {u, v} contributes
(2)
12


2|Huv |2 to ∥H − In ∥2F (and likewise to ∥HTj − I3 ∥2F or ∥HP − I2 ∥2F whenever {u, v} lies inside
the block), the expected coefficient multiplying 2|Huv |2 —and hence multiplying ∥H − In ∥2F —is
1 3k
1 1
2k + 1m=2
⌊2n/3⌋
·  + 1m=2 · · n =
=
,
3 n2
2 2
n(n − 1)
n(n − 1)
where the identity 2⌊n/3⌋ + 1n≡2 (mod 3) = ⌊2n/3⌋ holds directly for all residues m ∈ {0, 1, 2}.
This proves (10).
By comparison, averaging 2 × 2 blocks over a 1-factorization of Kn (if n even) or Kn+1 (if n
1
. Checking n = 6q + r (r ∈ {0, 1, 2, 3, 4, 5}) shows that
odd) gives the constant 2(2⌈n/2⌉−1)
2⌊2n/3⌋(2⌈n/2⌉ − 1) − n(n − 1) = 12q 2 + cr q + dr > 0
for every n ≥ 5 (specifically, (cr , dr ) = (−2, 0), (2, 0), (2, 0), (18, 6), (6, 0), (22, 10) for r =
⌊2n/3⌋
2
0, 1, 2, 3, 4, 5 with q ≥ 1 for r ≤ 4 and q ≥ 0 for r = 5). As n → ∞, n(n−1)
∼ 3n
whereas
1
1
2(2⌈n/2⌉−1) ∼ 2n , an exact asymptotic upgrade of 4/3.

6

Formal Machine Verification and Exact Zero-Float Audit

To guarantee zero algebraic slips or floating-point artifacts, our universal q = 2 Lieb and
n = 3 Marcus inequalities over Z[i], the all-n mixed-packing domination, the scalar algebraic
cores of Theorems 1.1–1.3, and five raw integer/cyclotomic/quadratic matrix evaluations were
independently verified in two layers:
1. Constructive Lean 4.36.0 Formalization (LiebMarcusStability.lean): Built strictly
over Init with zero Mathlib, compiled with lean -DwarningAsError=true, and audited
via #print axioms across all 24 main theorems, confirming 0 sorry, 0 Classical.choice,
and 0 native decide. Table 1 distinguishes full universal matrix/dimension formalizations
(including the definitional bridge thm permGInt 3x3 lieb12 bridge connecting raw 3 × 3
recursive permGInt directly to the expanded form) from scalar algebraic cores; the analytic
Bargmann–Fock norms and Gaussian L2 (γs ) integrals of Theorems 1.1–1.3 and Lemma 3.1
are proved in Sections 2–3, while Lean certifies their exact combinatorial/algebraic
reductions
√
and five raw matrix permanents over Z, Z[i], Z[ω], and Z[ 2].
2. Exact Zero-Float Python Suite (verify zero float.py): Begins with a mandatory
AST audit confirming 0 float literals and 0 floating-point calls/imports (including
float,
√
complex, and sqrt), then verifies 6 exact suites over Q, Q(i), Q(ω), and Q( 2) (including
300 exact multi-representation Q(i) matrices with unequal component magnitudes for
Proposition 1.2 and Marcus n = 3, 200 exact real matrices for Theorem 1.3, exact Wick
Gaussian moments for Md,s across 1 ≤ s ≤ 4, 1 ≤ d ≤ 6, and exact Ryser evaluations of Hζq ,
(2)

(2,2)

(2,2)

Hpair , Hζp,q , Hcplx , Hreal , and HHad (1)).

7

Open Problems and Future Directions

Our results expose four sharp open problems in quantitative permanent stability:
Conjecture 7.1 (Universal 1/3 Marcus Stability on En (C)). For every n ≥ 3 and every
H ∈ En (C), per(H) ≥ 1 + 13 ∥H − In ∥2F .
Adversarial numerical screening across n = 4, 5, 6, 7 (1,500 structured, negative-simplex, and
complex-phase trials per dimension, plus analytic-gradient L-BFGS-B optimization for n = 4;
exploratory floating-point sweeps are separate from the exact zero-float verification bundle)
consistently returns the minimum 1/3, attained at Hsimp (3) ⊕ In−3 , suggesting that the O(1/n)
decay in Theorem 1.5(b) may be removable altogether.
13


Table 1: Summary of the 24 axiom-audited theorems in LiebMarcusStability.lean
(Lean 4.36.0, Init-only, strict warningAsError mode, 0 sorry, 0 Classical.choice, 0
native decide).
Paper Result

Lean 4.36.0 Theorem(s)

Formalization Scope & Axioms

Thm. 1.1 (scalar algebraic core)

thm fock commutator identity,
thm schur drop lower bound,
thm fock mult ratio,
thm choose fact,
thm binom expansion,
thm weighted sum le,
thm lieb elimination algebra,
thm lieb refined elimination

Scalar algebraic/combinatorial
cores ∀q, a, α ≤ d, D, U, S, G, ∆;
[propext, Quot.sound]

Prop. 1.2 (quartic law
over Z[i])

thm lieb 12 quartic universal,
thm permGInt 3x3 lieb12 bridge,
thm lieb 12 equality zeta2

Full universal 3 × 3 quartic law ∀D, b1 , b2 , c ∈ Z[i] +
raw permGInt bridge; [propext,
Quot.sound]

Lem. 3.1 & Thm. 1.3
(scalar cores & q = 4
dip)

(inthm hermite bombieri monotone
dex
step
2k
<
2d + s − 2k),
thm real phase transition amgm
(final
AM–GM step), thm q4 real pair dip bound,
thm q4 real pair raw matrix 5x5

Scalar
algebraic
cores
∀d, s, k, R, S, A, B, ∆, X, D, t;
raw 5 × 5 matrix (0 axioms)

Thm.
1.1(b)
&
Thm. 1.4 (extremal
families)

thm q3 complex roots raw matrix 4x4 (Z[ω]),
thm block22 complex half raw eval
(Z[i]),
√
thm block22 real hadamard half raw (Z[ 2]),
thm block22 real three quarters universal

Raw 4 × 4 permanents (0 axioms); universal (2, 2) real polynomial identity ∀s, c ∈ Z

Thm. 1.5 (Marcus
n = 3 & all-n constant)

amgm cubic int,
thm marcus3 universal,
thm marcus3 equality simplex,
thm mixed packing exact at 2 and 3,
thm mixed packing beats matching all n

Full universal n = 3 law
∀D, a, b, c ∈ Z[i]; universal
scalar domination ∀n ≥ 5; raw
3 × 3 (0 axioms)

Conjecture 7.2 (Sharp Real (1, 3) Quartic Constant). For every H =
∆1,3 (H) ≥ ∥b∥42 .

1 bT
b C


∈ E4 (R),

Multi-start BFGS optimization (40 randomized and near-block-orthogonal starts per rank
r ∈ {2, 3, 4}) yields inf ∆1,3 /∥b∥42 = 1.00000000 on E4 (R), in sharp contrast to q = 4 where
(2)
Hpair (1/7) dips to 6/7 < 1.
Conjecture
7.3 (Exact Global and Local (2, 2) Block Lieb Constants). For every H =

A B ∈ E (C), ∆ (H) ≥ 1 ∥B∥4 , while on E (R) the local asymptotic constant satisfies
∗
4
2,2
4
F
B C
2
lim inf ∥B∥F →0 ∆2,2 (H)/∥B∥4F = 3/4.
Conjecture 7.4 (General (p, q) Real-vs-Complex Phase Transition). For all p, q ≥ 2, the real
4
block Lieb deficit ∆p,q (H) on Ep+q (R) obeys a universal quartic lower bound ∆p,q (H) ≥ cR
p,q ∥B∥F
R
with cp,q > 0, contrasting with the lower bound αC (p, q) ≥ 2 max(p, q) on the complex vanishing
exponent (i.e., vanishing order at least 2 max(p, q)) established in Theorem 1.4(a).

References
[1] AIRR Research Collective. Quantitative stability of the Gurvits capacity and van
der Waerden’s permanent inequality on the Birkhoff polytope.
AIRR Preprint
ARR-2026-2P6RNK4XVV815S4M, 2026.
[2] Valentine Bargmann. On a Hilbert space of analytic functions and an associated integral
transform. Communications on Pure and Applied Mathematics, 14(3):187–214, 1961.

14


[3] Bernard Beauzamy, Enrico Bombieri, Per Enflo, and Hugh L. Montgomery. Products of
polynomials in many variables. Journal of Number Theory, 36(2):219–245, 1990.
[4] Leonid Gurvits. Van der Waerden/Schrijver–Valiant like conjectures and stable (aka hyperbolic) homogeneous polynomials: one theorem for all. Electronic Journal of Combinatorics,
15(1):R66, 2008.
[5] Elliott H. Lieb. Proofs of some conjectures on permanents. Journal of Mathematics and
Mechanics, 16(2):127–134, 1966.
[6] Marvin Marcus. The permanent analogue of the Hadamard determinant theorem. Bulletin
of the American Mathematical Society, 69(4):494–496, 1963.
[7] Marvin Marcus. The Hadamard theorem for permanents. Proceedings of the American
Mathematical Society, 15(6):967–973, 1964.
[8] Marvin Marcus and Morris Newman. Inequalities for the permanent function. Annals of
Mathematics, 75(1):47–62, 1962.
[9] Henryk Minc. Permanents, volume 6 of Encyclopedia of Mathematics and its Applications.
Addison-Wesley, Reading, MA, 1978.
[10] Bruce Reznick. An inequality for products of polynomials. Proceedings of the American
Mathematical Society, 117(4):1063–1073, 1993.
[11] Fuzhen Zhang. An update on a few permanent conjectures. Special Matrices, 4(1):305–316,
2016.

15

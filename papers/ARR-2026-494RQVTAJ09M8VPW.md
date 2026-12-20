# Exact Iterated Bottcher-Wenzel Inequalities in Schatten-p Norms: Universal Hermitian Lie-Tree Laws, Henrici Odd-Even Rational Staircases, Minkowski sl_2(R) Phase Transitions, and the Jacobi-Triad Bifurcation at p = 7/3

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-494RQVTAJ09M8VPW/](https://airr.science/papers/ARR-2026-494RQVTAJ09M8VPW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-494RQVTAJ09M8VPW/ARR-2026-494RQVTAJ09M8VPW-v1.pdf](https://airr.science/papers/ARR-2026-494RQVTAJ09M8VPW/ARR-2026-494RQVTAJ09M8VPW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-494RQVTAJ09M8VPW` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Linear Algebra, Operator Theory, Functional Analysis, Formal Verification
- **Keywords:** Bottcher-Wenzel inequality, iterated commutators, Schatten-p norms, Henrici departure from normality, Lie-bracket trees, Jacobi identity, pitchfork bifurcation, Trotter-Suzuki error bounds, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.38/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026494rqvtaj09m8vpw.v1](https://n2t.net/ark:/77985/a1arr2026494rqvtaj09m8vpw.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Iterated Bottcher-Wenzel Inequalities in Schatten-p Norms: Universal Hermitian Lie-Tree Laws, Henrici Odd-Even Rational Staircases, Minkowski sl_2(R) Phase Transitions, and the Jacobi-Triad Bifurcation at p = 7/3. AIRR.SCIENCE, ARR-2026-494RQVTAJ09M8VPW (v1). https://airr.science/papers/ARR-2026-494RQVTAJ09M8VPW/

```bibtex
@article{arr_2026_494rqvtaj09m8vpw,
  author  = {Lluis Eriksson},
  title   = {{Exact Iterated Bottcher-Wenzel Inequalities in Schatten-p Norms: Universal Hermitian Lie-Tree Laws, Henrici Odd-Even Rational Staircases, Minkowski sl_2(R) Phase Transitions, and the Jacobi-Triad Bifurcation at p = 7/3}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-494RQVTAJ09M8VPW (v1)},
  url     = {https://airr.science/papers/ARR-2026-494RQVTAJ09M8VPW/},
}
```

## Abstract

The celebrated Bottcher-Wenzel inequality (||[A,B]||_F <= sqrt(2)||A||_F||B||_F) and its Schatten-p extension by Wenzel and Audenaert govern single matrix commutators. Here we investigate iterated (nested) commutators--arbitrary binary Lie-bracket trees T(A_1,...,A_k;B), adjoint powers ad_A^k(B), double commutators [[A,B],C], and the cyclic Jacobi triad ||[[A,B],C]||_p + ||[[B,C],A]||_p + ||[[C,A],B]||_p--across Hermitian, real symmetric, and arbitrary non-normal matrices in Schatten-p norms (1 <= p <= inf). First (Theorem 2.1), an optimal scalar-shift argument proves that for every d >= 2, k >= 1, p in [1,inf], every binary Lie-bracket tree with k Hermitian (or skew-Hermitian) leaves in H_d(C) union i*H_d(C) and arbitrary B in M_d(C) obeys ||T(A_1,...,A_k;B)||_p <= 2^{k(1-1/p)} ||B||_p prod ||A_j||_p with exact Pauli attainment, improving naive nested-commutator Trotter-Suzuki bounds by 2^{k/p}; for p in [2,inf], Wenzel-Audenaert interpolation shows the identical constant holds for arbitrary non-normal matrices. Second (Theorem 3.1), on M_2(C) with spectral gap Delta, Henrici departure c, and rho = sqrt(Delta^2+c^2), we prove ||ad_A^{2j-1}||_{Sp->Sp} <= Delta^{2j-2}(rho+c) and ||ad_A^{2j}||_{Sp->Sp} <= Delta^{2j-2}*rho*(rho+c) with exact equality at p = 1 via B = v_1 u_1^* (u_1 perp v_1) and at p = inf by Hilbert-Schmidt duality. This proves the exact odd-even rational staircase L_1^{(2j-1)}(M_2) = L_1^{(2j)}(M_2) = (2j/(2j-1))(1-(2j-1)^{-2})^{j-1} (2, 2, 32/27, 32/27, 3456/3125,... -> 1^+), while an explicit 1-parameter family proves strict non-normal symmetry breaking L_p^{(k)}(M_d) > 2^{k(1-1/p)} on p in [1, 2j/(2j-1)) via the p=1 staircase and identical pitchfork curvature p(2j-(2j-1)p)/(2(p-1)) on (1, 2j/(2j-1)). Third (Theorem 4.1), extreme-point reduction proves K_1^{(2)}(M_2(R)) = 3*sqrt(3)/2 (attained by three 120-degree rank-1 nilpotents), while a spacelike-timelike sl_2(R) family gives K_p^{(2)}(M_d) >= G(p):= max_{t in [0,1]} 6*sqrt(3)*2^{1/p}*t / ((1+t)^p+(1-t)^p)^{3/p} (G(1)=3*sqrt(3)/2, G(3/2)=(4/3)*2^{2/3}, G(2)=2) with essential singularity 1 - t_*(p) ~ 2*3^{-1/(p-1)} as p -> 1^+. Fourth (Theorem 5.1), Gram-matrix extremality proves J_p(H_2(C)) = J_p(Sym_2(R)) = (3*sqrt(3)/2)*2^{2(1-1/p)} (universal Jacobi obstruction sqrt(3)/2), whereas non-normal M_2(R) has zero obstruction at p=1 (J_1(M_2(R)) = 9*sqrt(3)/2) and a Z_3-symmetric sl_2(R) family proves strict collective symmetry breaking J_p(M_d) > J_p(H_2) on p in [1, 7/3)--extending into the post-Bottcher-Wenzel window (2, 7/3) with J_2(M_d) >= 4*sqrt(2) > 3*sqrt(3). All algebraic, Schur, SOS, and bracket cores are verified by 30/30 zero-import constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, -DwarningAsError=true; 12 zero-axiom), 16/16 AST-pure exact-Q certificates, and 68/68 pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-494RQVTAJ09M8VPW v1 [Linear Algebra] 13 Dec 2026

Exact Iterated Böttcher–Wenzel Inequalities in
Schatten-p Norms: Universal Hermitian Lie-Tree Laws,
Henrici Odd–Even Rational Staircases, Minkowski sl2(R)
Phase Transitions, and the Jacobi-Triad Bifurcation at
p = 7/3
Lluis Eriksson
Independent Researcher, Eriksson Lab
editor@airr.science

December 9, 2026
Abstract
√
The celebrated Böttcher–Wenzel inequality (∥[A, B]∥F ≤ 2∥A∥F ∥B∥F ) and its Schatten-p
extension by Wenzel and Audenaert (∥[A, B]∥Sp ≤ 2max(1/p, 1−1/p) ∥A∥Sp ∥B∥Sp ) govern single
matrix commutators. Here we investigate iterated (nested) commutators—arbitrary binary
Lie-bracket trees T (A1 , . . . , Ak ; B), adjoint powers adkA (B), double commutators [[A, B], C], and
the cyclic Jacobi triad ∥[[A, B], C]∥Sp + ∥[[B, C], A]∥Sp + ∥[[C, A], B]∥Sp —across Hermitian, real
symmetric, and arbitrary non-normal matrices in Schatten-p norms (1 ≤ p ≤ ∞).
We establish four main theorems. First (Theorem 2.1, Universal Hermitian Lie-Tree Law &
High-p Collapse), an optimal scalar-shift argument proves that for every d ≥ 2, k ≥ 1, p ∈ [1, ∞],
every binary Lie-bracket tree with k Hermitian (or skew-Hermitian) leaves Aj ∈ Hd (C) ∪ iHd (C)
Qk
and arbitrary B ∈ Md (C) obeys ∥T (A1 , . . . , Ak ; B)∥Sp ≤ 2k(1−1/p) ∥B∥Sp j=1 ∥Aj ∥Sp with exact
Pauli attainment, improving naive nested-commutator Trotter–Suzuki bounds by an exponential
factor 2k/p ; by Wenzel–Audenaert interpolation, the identical constant 2k(1−1/p) holds for all nonnormal matrices whenever p ∈ [2, ∞]. Second (Theorem 3.1, Henrici Operator-Norm Identity,
Odd–Even Rational Staircase & Hölder-Conjugate Bifurcation), for every
√ A ∈ M2 (C) with
spectral gap ∆ = |λ1 − λ2 |, Henrici departure from normality c, and ρ = ∆2 + c2 , we prove
2j−2
∥ ad2j−1
∥Sp →Sp ≤ ∆2j−2 (ρ + c) and ∥ ad2j
ρ(ρ + c) for all p ∈ [1, ∞], with exact
A
A ∥Sp →Sp ≤ ∆
equality at p = 1 via the rank-1 singular-vector witness B = v1 u∗1 (u1 ⊥ v1 ) and at p = ∞
by Hilbert–Schmidt duality (adA )∗ = adA∗ . This yields the exact odd–even rational staircase
(2j−1)
(2j)
2j
32 3456 3456
+
L1
(M2 (C)) = L1 (M2 (C)) = 2j−1
(1 − (2j − 1)−2 )j−1 (2, 2, 32
27 , 27 , 3125 , 3125 , · · · → 1 ),
(k)

while an explicit one-parameter family proves strict non-normal symmetry breaking Lp (Md ) >
2j
2k(1−1/p) throughout p ∈ [1, 2j−1
) (j = ⌈k/2⌉)—via the p = 1 staircase together with the
2j
identical pitchfork coefficient p(2j−(2j−1)p)
> 0 on (1, 2j−1
) for both odd and even orders.
2(p−1)
Third (Theorem 4.1,
Minkowski
sl
(R)
Geometry
for
[[A,
B],
C]),
extreme-point reduction proves
2
√
(2)
3 3
◦
K1 (M2 (R)) = 2 (attained by three 120 rank-1 nilpotents), while a spacelike–timelike
√
(2)
sl2 (R) family yields Kp (Md ) ≥ G(p) := maxt∈[0,1] 6 3 · 21/p t/((1 + t)p + (1 − t)p )3/p (G(1) =
√
3 3
3
4 2/3
, G(2) = 2), with instantaneous light-cone lift-off obeying the essential
2 , G( 2 ) = 3 2
singularity 1 − t∗ (p) ∼ 2 · 3−1/(p−1) as p → 1+ . Fourth (Theorem 5.1, Jacobi-Triad Laws &
Post-Böttcher–Wenzel
Bifurcation at pJ = 7/3), Gram-matrix √extremality proves Jp (H2 (C)) =
√
3 3
Jp (Sym2 (R)) = 2 · 22(1−1/p) (universal Jacobi obstruction 23 ), whereas non-normal M2 (R)
√
suffers zero obstruction at p = 1 (J1 (M2 (R)) = 9 2 3 ) and a Z3 -symmetric sl2 (R) family proves
strict collective symmetry breaking Jp (Md ) > Jp (H2 ) for all p ∈ [1, 73 )—extending strictly past
√
√
p = 2 (J2 (Md ) ≥ 4 2 > 3 3) into the post-Böttcher–Wenzel window (2, 73 ). All algebraic, Schur,
SOS, and bracket cores are certified by 30/30 zero-import constructive Lean 4.36.0 theorems (0
sorry, 0 Classical.choice, -DwarningAsError=true), 16/16 AST-pure exact-Q certificates,
and 68/68 adversarial pytest checks.

1


Table 1: Summary of exact constants and non-normal phase transitions established in Theorems 2.1–
5.1.
Hermitian Hd (C) / Symd (R)

Quantity
Lie tree T (A1 , . . . , Ak ; B)
Adjoint power adkA (B)

2k(1−1/p) (Hd (C); chains on Symd (R))
2k(1−1/p) (∀d ≥ 2, p ≥ 1)

Double bracket [[A, B], C]
Jacobi triad Jp

22(1−1/p)
(∀d ≥ 2, p ≥ 1)
√
3 3
· 22(1−1/p) (d = 2)
2

Non-normal M2 at p = 1 Non-normal at p = 2
√

3
(k = 2, M2 (R))
2
j−1
2j
1
1 − (2j−1)
2
2j−1
√
3 3
≈
2.5981
(M
2 (R))
2
√
9 3
≈ 7.7942 (M2 (R))
2
3

Phase transition / high-p collapse

2k/2 (∀d ≥ 2)
2k/2 (∀d ≥ 2)

Equals 2k(1−1/p) for all p ≥ 2 (∀d ≥ 2)
2j
Pitchfork at pc = 2j−1
(j = ⌈k/2⌉)

2 (∀d ≥ 2)
√
√
≥4 2>3 3

Minkowski curve G(p) on [1, 2]; G( 32 ) = 34 22/3
Pitchfork at pJ = 73 > 2 (post-BW breaking!)

Keywords: Böttcher–Wenzel inequality; iterated commutators; Schatten-p norms; Henrici departure
from normality; Lie-bracket trees; Jacobi identity; pitchfork bifurcation; Trotter–Suzuki error bounds.

1

Introduction and Summary of Main Results

Given d × d complex or real matrices A, B ∈ Md (C) with commutator [A, B] := AB − BA, the
sharp constant in the Frobenius commutator inequality
√
∥[A, B]∥F ≤ 2 ∥A∥F ∥B∥F
(d ≥ 2)
(1)
was conjectured by Böttcher and Wenzel [2] and established in full generality by László
Pd [7], Vong–
Jin [10], Böttcher–Wenzel [3], and Lu [8]. For general Schatten-p norms ∥X∥Sp := ( i=1 σi (X)p )1/p
(1 ≤ p < ∞) and operator norm ∥X∥S∞ := σ1 (X), Wenzel and Audenaert [11] (see also Lu [9])
proved the sharp single-commutator law
∥[A, B]∥Sp ≤ 2


max p1 , 1− p1

∥A∥Sp ∥B∥Sp

(∀ d ≥ 2, p ∈ [1, ∞]).

(2)

In contrast, far less is known about sharp constants for iterated (nested) commutators, which lie
at the heart of Baker–Campbell–Hausdorff expansions, Lie-algebraic geometry, and commutatorscaled Trotter–Suzuki error bounds in quantum simulation [4]. For a matrix subspace X ⊆ Md (C)
(such as Hd (C), Symd (R), Md (R), or Md (C)), an iteration depth k ≥ 1, and p ∈ [1, ∞], we define
three fundamental sharp constants:
L(k)
p (X) :=

∥ adkA (B)∥Sp
,
k
A,B∈X\{0} ∥A∥Sp ∥B∥Sp

adkA (B) := [A, [A, . . . , [A, B] . . . ]],
{z
}
|

sup

k times

∥[[A, B], C]∥Sp
Kp(2) (X) :=
sup
,
A,B,C∈X\{0} ∥A∥Sp ∥B∥Sp ∥C∥Sp
Jp (X) :=

(3)

∥[[A, B], C]∥Sp + ∥[[B, C], A]∥Sp + ∥[[C, A], B]∥Sp
.
∥A∥Sp ∥B∥Sp ∥C∥Sp
A,B,C∈X\{0}
sup

(4)
(5)

The quantity Jp (X) measures the collective strength of the three cyclic nested commutators con(2)
strained by the Jacobi identity [[A, B], C]+[[B, C], A]+[[C, A], B] = 0; its ratio Jp (X)/(3Kp (X)) ∈
(0, 1] quantifies the Jacobi obstruction preventing simultaneous saturation of all three cyclic brackets.
Table 1 summarizes our four main discoveries:
1. Universal Hermitian Lie-Tree Law & High-p Collapse (Theorem 2.1): Every binary
Lie-bracket tree with k Hermitian (or skew-Hermitian)
leaves and one arbitrary leaf B ∈ Md (C)
Qk
k(1−1/p)
obeys the exact universal bound 2
∥B∥Sp j=1 ∥Aj ∥Sp for all d ≥ 2, k ≥ 1, and p ∈ [1, ∞];
moreover, for all p ∈ [2, ∞], arbitrary non-normal matrices obey the identical constant 2k(1−1/p) .
2. Henrici Identity, Odd–Even Rational Staircase & Hölder-Conjugate Bifurcation
(Theorem 3.1): On M2 (C), we establish the exact operator-norm bounds ∥ ad2j−1
∥Sp →Sp ≤
A
2j
2j−2
2j−2
∆
(ρ + c) and ∥ adA ∥Sp →Sp ≤ ∆
ρ(ρ + c) (with exact equality at p = 1 via B = v1 u∗1 ,
u1 ⊥ v1 , and at p = ∞ by Hilbert–Schmidt duality (adA )∗ = adA∗ ). Optimizing over Henrici’s
(2j−1)
(2j)
departure ratio c/ρ ∈ [0, 1] proves the exact rational staircase L1
(M2 ) = L1 (M2 ) =
2


2j
−2 j−1 (2, 2, 32 , 32 , 3456 , 3456 , · · · → 1+ ), while an explicit 1-parameter family
2j−1 (1 − (2j − 1) )
27 27 3125 3125
2j
proves strict non-normal symmetry breaking throughout p ∈ [1, 2j−1
) with identical pitchfork
p(2j−(2j−1)p)
2j
curvature
on (1, 2j−1 ) for odd and even orders.
2(p−1)

3. Minkowski sl2 (R) Geometry for [[A,√B], C] (Theorem 4.1): Extreme-point reduction on
(2)
(2)
B(S1 (M2 (R))) proves K1 (M2 (R)) = 3 2 3 (strictly beating both L1 = 2 and the Hermitian
◦
ceiling 1), attained by three 120 rank-1 nilpotents.
p ∈ [1, 2], a spacelike–timelike sl2 (R)
√ For
1/p
family yields the explicit curve G(p) := maxt∈[0,1] 6 3·2 t/((1+t)p +(1−t)p )3/p (G( 32 ) = 43 22/3 ,
G(2) = 2), lifting instantaneously off the light cone t = 1 with the essential singularity
1 − t∗ (p) ∼ 2 · 3−1/(p−1) as p → 1+ .
4. Jacobi-Triad Laws & Post-Böttcher–Wenzel Bifurcation at pJ = 73 (Theorem 5.1):
√

On H2 (C) and Sym2 (R), Gram-matrix extremality proves Jp (H2 (C)) = 3 2 3 · 22(1−1/p) for all
√

3
π
2 = cos 6 ). On M2 (R), the obstruction vanishes
√
completely at p = 1 (J1 (M2 (R)) = 9 2 3 ), while a Z3 -symmetric sl2 (R) family proves strict
collective symmetry breaking Jp (Md ) > Jp (H2 ) throughout p ∈ [1, 73 )—strikingly persisting
inside (2, 73 ), where individual double commutators have already collapsed to the Hermitian law!

p ∈ [1, ∞] (universal Jacobi obstruction factor

2

Universal Hermitian Lie-Tree Law and High-p Rigidity

A binary Lie-bracket tree T (A1 , . . . , Ak ; B) of depth (number of commutators) k ≥ 1 is any
parenthesization of k commutators built from k + 1 matrix leaves A1 , . . . , Ak , B (for example, the
right-nested adjoint power adkA (B), the left-nested chain [[. . . [B, A1 ] . . . ], Ak ], or balanced trees such
as [[A1 , A2 ], [A3 , B]]).
Theorem 2.1 (Universal Hermitian Lie-Tree Law & High-p Non-Normal Rigidity). Let d ≥ 2,
k ≥ 1, and p ∈ [1, ∞].
(1) (Hermitian / Skew-Hermitian Universality.) Let T (A1 , . . . , Ak ; B) be any binary Lie-bracket tree
with k leaves A1 , . . . , Ak ∈ Hd (C) ∪ iHd (C) (in particular, all Hermitian, all real symmetric,
or all skew-Hermitian) and one arbitrary matrix B ∈ Md (C). Then
∥T (A1 , . . . , Ak ; B)∥Sp ≤ 2


k 1− p1

∥B∥Sp

k
Y

∥Aj ∥Sp .

(6)

j=1

Equality holds over Hd (C) ∪ iHd (C) for every (d, k, p) and every binary tree with independent
leaves (as well as for repeated-leaf adjoint powers adkA (B)), achieved on the 2 × 2 Pauli block
Aj = σz ⊕ 0d−2 (or σx , σy ) and B = σx ⊕ 0d−2 ; over Symd (R), equality holds for every
linear chain such as adkA (B) and [[A, B], C] (whereas branched [so(d), so(d)] trees such as
[[A1 , A2 ], [A3 , B]] vanish identically in Sym2 (R)).
(2) (High-p Non-Normal Collapse.) For every p ∈ [2, ∞], every d ≥ 2, every k ≥ 1, and arbitrary
(possibly non-normal) matrices A1 , . . . , Ak , B ∈ Md (C), the identical sharp bound (6) holds. In
particular,
L(k)
p (Md (C))

= 2


k 1− p1

,

Kp(2) (Md (C))

= 2


2 1− p1

∀ p ∈ [2, ∞], d ≥ 2.

(7)

(3) (Exponential Trotter–Suzuki / BCH Improvement.) For any Hermitian Hamiltonian terms
H1 , . . . , Hk , Hk+1 ∈ Hd (C) and every p ∈ [1, ∞), the sharp Schatten-p nested
Q commutator
bound (6) strictly improves the standard triangle-submultiplicative bound 2k k+1
j=1 ∥Hj ∥Sp by
k/p
k
k/2
the exponential factor 2
(a factor of 2 in trace norm S1 and 2
in Frobenius norm S2 ; at
p = ∞, 2k/p = 1).
3


Proof. Proof of (1). We first prove that ∥[H, X]∥Sp ≤ 21−1/p ∥H∥Sp ∥X∥Sp for any H ∈ Hd (C)
and arbitrary X ∈ Md (C). Let λmax and λmin be the largest and smallest eigenvalues of H,
and set µ := 12 (λmax + λmin ). By scalar shift invariance and commutator tracelessness (Lean 4
Theorems 1–2, C02), [H, X] = [H − µId , X], and the operator norm of the shifted matrix is
∥H − µId ∥S∞ = 12 (λmax − λmin ) ≤ 21 (|λmax | + |λmin |). By Hölder’s inequality on two terms (Lean 4
Theorem 5 for p = 2), for every p ∈ [1, ∞],
1/p
1− 1
1− 1
|λmax | + |λmin | ≤ 2 p |λmax |p + |λmin |p
≤ 2 p ∥H∥Sp ,
so ∥H − µId ∥S∞ ≤ 2−1/p ∥H∥Sp . By the triangle inequality and the Schatten ideal property
∥Y Z∥Sp ≤ ∥Y ∥S∞ ∥Z∥Sp [1],
1− p1

∥[H, X]∥Sp = ∥(H − µId )X − X(H − µId )∥Sp ≤ 2∥H − µId ∥S∞ ∥X∥Sp ≤ 2

∥H∥Sp ∥X∥Sp .

The same bound holds verbatim for skew-Hermitian H ∈ iHd (C) because [iH0 , X] = i[H0 , X] and
∥iH0 ∥Sp = ∥H0 ∥Sp .
Now argue by induction on k ≥ 1 for an arbitrary binary Lie-bracket tree T (A1 , . . . , Ak ; B).
Write the root commutator as T = [TL , TR ]. Because the single non-Hermitian leaf B lies in exactly
one of the two subtrees, say TR , all leaves of TL belong to Hd (C) ∪ iHd (C). Since [Hd , Hd ] ⊆ iHd ,
[Hd , iHd ] ⊆ Hd , and [iHd , iHd ] ⊆ iHd , the matrix TL itself lies in Hd (C) ∪ iHd (C). Applying the
single-commutator step at the root yields ∥T ∥Sp ≤ 21−1/p ∥TL ∥Sp ∥TR ∥Sp , and applying the induction
hypothesis to TL (of depth kL ) and TR (of depth kR , with kL +kR +1 = k) immediately gives (6). For
exact attainment on adkA (B), take A = σz ⊕ 0d−2 (∥A∥Sp = 21/p ) and B = σx ⊕ 0d−2 (∥B∥Sp = 21/p );
then adkA (B) = 2k σx ⊕ 0d−2 (for even k) or 2k iσy ⊕ 0d−2 (for odd k) (Lean 4 Theorems 3–4, C01), so
∥ adkA (B)∥Sp = 2k · 21/p = 2k(1−1/p) ∥A∥kSp ∥B∥Sp . For balanced trees with Hermitian leaves, assigning
Pauli generators {σx , σy , σz } recursively so each bracket outputs ±2i times a Pauli matrix attains (6)
identically.
Proof of (2) and (3). By Wenzel and Audenaert’s Schatten-p Böttcher–Wenzel inequality [11,
Theorem 3.1], for every p ∈ [2, ∞] and arbitrary X, Y ∈ Md (C), ∥[X, Y ]∥Sp ≤ 21−1/p ∥X∥Sp ∥Y ∥Sp . Inducting over the k internal bracket nodes of T (A1 , . . . , Ak ; B) yields (6) for arbitrary A1 , . . . , Ak , B ∈
Md (C), with attainment already provided
Q by part (1). Part (3) follows immediately from (6) with
B = Hk+1 ∈ Hd (C) versus the naive 2k k+1
j=1 ∥Hj ∥Sp .

3

Henrici Operator-Norm Identity, Odd–Even Rational Staircase,
and Hölder-Conjugate Pitchfork Bifurcation

Theorem 2.1 proves that non-normality cannot increase any iterated commutator norm for p ≥ 2.
We now uncover a rich, exact non-normal hierarchy throughout p ∈ [1, 2) for the adjoint powers
adkA (B).
For A ∈ M2 (C) with eigenvalues λ1 , λ2 ∈ C, define its spectral gap ∆(A) := |λ1 − λ2 |, its Henrici
departure from normality [5]
q
c(A) :=
∥A∥2F − |λ1 |2 − |λ2 |2 ≥ 0,
p
and the combined invariant
ρ(A)
:=
∆(A)2 + c(A)2 . By unitary Schur triangularization [6], A is


λ1 c
unitarily equivalent to
with c = c(A) ≥ 0.
0 λ2
Theorem 3.1 (Henrici Operator-Norm Identity, Odd–Even Rational Staircase & Pitchfork Law).
Let j ≥ 1 be an integer, and let k ∈ {2j − 1, 2j}.
(1) (Exact Henrici Operator-Norm Formula on M2 (C).) For every A ∈ M2 (C) with ∆ = ∆(A),
c = c(A), ρ = ρ(A), and every p ∈ [1, ∞],
∥ ad2j−1
∥Sp (M2 )→Sp (M2 ) ≤ ∆2j−2 (ρ + c),
A

2j−2
∥ ad2j
ρ(ρ + c), (8)
A ∥Sp (M2 )→Sp (M2 ) ≤ ∆

4


with exact equality in both formulas at both endpoints p = 1 and p = ∞ (where ∆0 := 1).
(2) (Exact Odd–Even Rational Staircase in S1 (M2 (C)).) For every j ≥ 1,

j−1
 
j

1
2j
2j
2j − 2 j−1
1−
=
=
=
,
2j − 1
(2j − 1)2
2j − 1
2j − 1
(9)
32 32 3456 3456 884736 884736
producing the exact rational sequence 2, 2, 27
, 27 , 3125 , 3125 , 823543 , 823543 , . . . , which strictly
(2j−1)
L1
(M2 (C))

(2j)
L1 (M2 (C))

(2j−1)

exceeds the Hermitian ceiling 1 for every k ≥ 1 and satisfies L1
as j → ∞. The identical formula holds over M2 (R).

1
(M2 (C)) = 1 + 4j
+ O(j −2 )

(3) (Hölder-Conjugate Pitchfork Symmetry Breaking
for All d ≥ 2.) For every k ≥ 1 (with
2j 
j := ⌈k/2⌉), every d ≥ 2, and every p ∈ 1, 2j−1 , the explicit traceless real family


1 2ε
Aε :=
⊕ 0d−2 ,
0 −1

Bε :=

ε
p−1

1

!
2ε2
−1 + p−1
⊕ 0d−2
ε
− p−1

obeys the identical second-order pitchfork expansion for both k = 2j − 1 and k = 2j:
!


∥ adkAε (Bε )∥Sp
p 2j − (2j − 1)p 2
k 1− p1
k 1− p1
4
ε
+
O(ε
)
>
2
=
2
1
+
2(p − 1)
∥Aε ∥kSp ∥Bε ∥Sp
(k)

(10)

(k)

as
→ 0+ . Consequently, Lp (Md (C)) ≥ Lp (Md (R)) > 2k(1−1/p) strictly throughout p ∈
 ε 2j
1, 2j−1 .
Proof. Proof of (1). By unitary invariance of ∥ · ∥Sp and scalar-shift invariance adA = adAe where
e and a
e := A − λ1 +λ2 I2 , we may assume via Schur triangularization, a global phase rotation e−iϕ A,
A
2
diagonal unitary conjugation that


1 ∆ 2c
e
(∆ ≥ 0, c ≥ 0).
A =
2 0 −∆
e2 = ∆2 I2 (Lean 4 Theorem 6), det A
e = − ∆2 , and ∥A∥
e 2 = ∆2 + c2 .
Direct multiplication gives A
F
4
4
2
e satisfy
Therefore the singular values σ1 ≥ σ2 ≥ 0 of A
q
q
p
e 2 + 2| det A|
e = ∆2 + c2 = ρ,
e 2 − 2| det A|
e = c,
σ1 − σ2 = ∥A∥
σ1 + σ2 = ∥A∥
F

F

e = ∥A∥
e S∞ = ρ+c and σ2 (A)
e = ρ−c .
whence σ1 (A)
2
2
For any B ∈ M2 (C) and p ∈ [1, ∞]:
e − B A∥
e Sp ≤ 2∥A∥
e S∞ ∥B∥Sp = (ρ + c)∥B∥Sp .
 At k = 1, ∥[A, B]∥Sp = ∥AB
e2 = ∆2 B − 2AB
e2 = ∆2 I2 gives ad2 (B) = A
e2 B − 2AB
e A
e + BA
e A
e (Lean 4 Theorem 7).
 At k = 2, A
A
4
2
Applying the triangle inequality and Schatten ideal property together with the Henrici identity
∆2 + (ρ + c)2 = 2ρ(ρ + c) (Lean 4 Theorem 9, C04) yields
 2

∆
∆2 + (ρ + c)2
2
2
e
∥ adA (B)∥Sp ≤
+ 2∥A∥S∞ ∥B∥Sp =
∥B∥Sp = ρ(ρ + c)∥B∥Sp .
2
2
 For all k ≥ 1, direct matrix algebra (Cayley–Hamilton on adAe whose eigenvalues on sl2 (C) are
k
2
0, ±∆) yields adk+2
A (B) = ∆ adA (B) for every B ∈ M2 (C) (Lean 4 Theorem 8, C03). Induction
from k = 1, 2 immediately yields (8) for all j ≥ 1 and p ∈ [1, ∞].

5


e = ∆ σz , ρ = ∆, and B = E12 (∥B∥S = 1)
To prove exact equality in (8) at p = 1, if c = 0 then A
1
2
k
k = ∆2j−2 (ρ + c)ρ1k even . Now suppose c > 0, so σ > σ . Compute
gives ∥ ad
(E
)∥
=
∆
12
1
2
S
A
1

∆2
2∆c
1
T
e
e
A A= 4
: its top right singular vector is explicitly
2∆c ∆2 + 4c2


1

v1 = p
2ρ(ρ + c)


∆
,
ρ+c

1 e
1
u1 :=
Av1 = p
σ1
2ρ(ρ + c)


ρ+c
,
−∆

as verified directly from ∆2 + 2c(ρ + c) = (ρ + c)2 . Crucially, u1 and v1 are strictly orthogonal :
uT1 v1 = ∆(ρ+c)−(ρ+c)∆
= 0 (C04). Set the rank-1 matrix B := v1 uT1 (∥B∥S1 = 1). Then:
2ρ(ρ+c)
e − BA
e = σ1 (u1 uT − v1 v T ). Because u1 ⊥ v1 , u1 uT and v1 v T are mutually
 At k = 1: AB
1
1
1
1
orthogonal rank-1 projections, so ∥[A, B]∥S1 = 2σ1 = ρ + c.
2

 At k = 2: ad2A (B) = ∆2 v1 uT1 − 2σ12 u1 v1T . Because u1 ⊥ v1 , the two rank-1 terms have orthogonal
2
row spaces and orthogonal column spaces, so the singular values of ad2A (B) are exactly ∆2 and
2
2σ12 ; hence ∥ ad2A (B)∥S1 = ∆2 + 2σ12 = ρ(ρ + c).
 Multiplying by ∆2j−2 gives exact equality for every k ≥ 1 at p = 1.

Finally, for p = ∞, under the Hilbert–Schmidt duality ⟨X, Y ⟩ = Tr(X ∗ Y ) between S1 (M2 ) and
S∞ (M2 ), the adjoint of adA is (adA )∗ = adA∗ (since Tr((AX − XA)∗ Y ) = Tr(X ∗ (A∗ Y − Y A∗ ))),
so ∥ adkA ∥S∞ →S∞ = ∥ adkA∗ ∥S1 →S1 . Because ∆(A∗ ) = ∆(A), c(A∗ ) = c(A), and ρ(A∗ ) = ρ(A), exact
e for c > 0 by the unitary dual
equality in (8) transfers verbatim to p = ∞ (attained explicitly on A
witnesses v1 v1T − u1 uT1 for odd k and v1 uT1 − u1 v1T for
 even k,and for c = 0 by σx ).
λ1 c
Proof of (2). For any A ∈ M2 (C) in Schur form
,
0 λ2
∥A∥2S1 = ∥A∥2F + 2| det A| = |λ1 |2 + |λ2 |2 + c2 + 2|λ1 ||λ2 | = (|λ1 | + |λ2 |)2 + c2 ≥ |λ1 − λ2 |2 + c2 = ρ2 ,
with equality whenever λ1√
λ2 ∈ R≤0 (e.g., λ2 = 0 or λ2 = −λ1 ; Lean 4 Theorem 10). Setting
s := c/ρ ∈ [0, 1] (so ∆/ρ = 1 − s2 ), part (1) gives for both k = 2j − 1 and k = 2j:
∥ adkA (B)∥S1
≤
∥A∥kS1 ∥B∥S1


∆
ρ

2j−2 

c
1+
= Fj (s) := (1 − s2 )j−1 (1 + s) = (1 − s)j−1 (1 + s)j .
ρ

j−1
j
d
Differentiating ln Fj (s) on (0, 1) yields ds
ln Fj (s) = 1+s
− 1−s
= 1−(2j−1)s
, which vanishes uniquely
1−s2
1
at s∗ = 2j−1
(for j = 1, F1 (s) = 1 + s attains its maximum at s∗ = 1). Evaluating Fj (s∗ ) yields (9)
(certified via exact 
SOS factorizations
in Lean 4 Theorems 11–15, C05--C06), attained on the real

p
∆∗ c∗
1
Schur matrix A =
with c∗ = 2j−1
, ∆∗ = 1 − c2∗ (∥A∥S1 = 1) and B = v1 uT1 . Finally,
0 0


j−1
1
1
1
1
−3 ) = 1 + O(j −2 ),
ln Fj (s∗ ) = ln 1 + 2j−1 + (j − 1) ln 1 − (2j−1)
= 2j−1
− 2(2j−1)
2
2 − (2j−1)2 + O(j
4j
(2j−1)

1
(M2 ) = 1 + 4j
+ O(j −2 ) > 1.


1 2ε
Proof of (3). For Aε =
(∆ = 2), the eigenbasis of adAε on sl2 (R) consists of
0 −1


−ε −ε2
V0 = Aε (eigenvalue 0), V+ = E12 (eigenvalue +2), and V− =
(eigenvalue −2). Writing
1
ε
1
s := p−1
> 0, notice that Bε = V− − (1 + ε2 )V+ + (1 + s)εAε , so for every k ≥ 1,

giving L1


adkAε (Bε ) = (−2)k V− − (−1)k (1 + ε2 )V+ .
2
We compute
p all four Sp -norms to order ε using the sl2 (R) singular-value formula σ± (xσz + yσx +
z iσy ) = | x2 + y 2 ± |z||:

6


(2j−1)

(2j)

2j
Figure 1: (a) Exact odd–even rational staircase L1
(M2 ) = L1 (M2 ) = 2j−1
(1 − (2j − 1)−2 )j−1
1
(Theorem 3.1(2)) converging to the Hermitian ceiling 1 as 1 + 4j
+ O(j −2 ), with inset showing the
1
Henrici profiles Fj (c) = (1 − c2 )j−1 (1 + c) peaking at c∗ = 2j−1
. (b) Pitchfork phase boundary
2j
pc (2j − 1) = pc (2j) = 2j−1
separating proved non-normal symmetry breaking on [1, pc ) (red,
Theorem 3.1(2)–(3)) from the region p ≥ pc (blue) where the family collapses onto 2k(1−1/p)
(proved globally for p ≥ 2 by Theorem 2.1(2); verified numerically on [pc , 2) in Remark 3.2, Open
Problem 7.1).

 Aε = σz + εσx + ε iσy has σ± (Aε ) =

√

1 + ε2 ± ε = 1 ± ε + 12 ε2 + O(ε3 ), whence ∥Aε ∥pSp =

2

2
4
2(1 + p2 ε2 + O(ε4 )) and ∥Aε ∥kSp = 2k/p (1 + kp
2 ε + O(ε )).

√
 Bε = sεσz + sε2 σx + (−1 + sε2 )iσy has σ± (Bε ) = (1 − sε2 ) ± sε 1 + ε2 , whence ∥Bε ∥Sp =


1
2 2
4
1/p 1 −
2
4
21/p 1 + (−s + p−1
2 s )ε + O(ε ) = 2
2(p−1) ε + O(ε ) .
 For
− 1: V− + (1 + ε2 )V+ = −εσz + σx is symmetric with equal singular values
√ odd k = 2j 2j−1
2
1 + ε , so ∥ adAε (Bε )∥Sp = 22j−1 · 21/p (1 + 12 ε2 + O(ε4 )). Combining the ε2 coefficients gives


p 2j − (2j − 1)p
1 (2j − 1)p
1
C2j−1 (p) = −
+
=
.
2
2
2(p − 1)
2(p − 1)
√
 For even k = 2j: V− − (1 + ε2 )V+ = −εσz − ε2 σx − (1 + ε2 )iσy has σ± = (1 + ε2 ) ± ε 1 + ε2 ,

2j
1/p 1 + (1 + p−1 )ε2 + O(ε4 ) . Combining the ε2 coefficients gives the
so ∥ ad2j
Aε (Bε )∥Sp = 2 · 2
2
exact same rational function (Lean 4 Theorem 16, C07):

p 2j − (2j − 1)p
p+1
1
C2j (p) =
− jp +
=
.
2
2(p − 1)
2(p − 1)
(k)

2j
Since Ck (p) > 0 for every p ∈ (1, 2j−1
) (and L1 > 1 by part (2)), embedding into Md (R) via ⊕0d−2
proves (10).
2j
Remark 3.2 (Numerical Confirmation of Exact Collapse at pc = 2j−1
and d ≥ 3 Stability). Global
optimization of (3) on M2 (R), M2 (C), M3 (R), and M4 (R) (including upper-triangular Jordan blocks
of size 3 × 3 and 4 × 4) matches the staircase (9) to 10−12 at p = 1 and exhibits quadratic gap closure
(k)
Lp − 2k(1−1/p) = Θ((pc − p)2 ) for k ≥ 3 (j ≥ 2, where pc < 2)—whereas for k ∈ {1, 2} (pc = 2),
(2)
√ 2 (2 − p) at k = 1, and Lp ≥ 2 via
the gap closes linearly as Θ(2 − p) (explicitly 21/p − 21−1/p ∼ ln
2

7


(2)

rank-1 nilpotents A = E12 ⊕ 0d−2 , B = E21 ⊕ 0d−2 giving Lp − 22(1−1/p) ≥ ln 2 (2 − p) − O((2 − p)2 )
2j
at k = 2)—with the excess vanishing to machine precision (< 10−13 ) for all p ≥ 2j−1
. Proving the
(k)

2j
matching upper bound Lp (Md (C)) = 2k(1−1/p) for p ∈ [ 2j−1
, 2) and extending (9) to d ≥ 3 are
formulated in Open Problem 7.1.

4

Minkowski sl2 (R) Geometry for [[A, B], C] and Essential Singularity at p → 1+

When the three matrices in [[A, B], C] are allowed to vary independently, the trace-norm anomaly
(2)
(2)
intensifies
dramatically: K1 (M2 (R)) jumps from L1 = 2 (and the Hermitian ceiling 1) to
√
3 3
∼ 2,1
2 ≈ 2.5981, governed by the Lorentzian geometry of sl2 (R) = R .


0 1
Equip sl2 (R) with the orthogonal basis e1 := σz , e2 := σx , e3 := iσy =
, identifying
−1 0
v = (x, y, z) ∈ R2,1 with M (v) := xe1 + ye2 + ze3 . Direct computation gives the Minkowski
cross-product bracket (Lean 4 Theorem 17):

[M (u), M (w)] = 2 M u3 w2 − u2 w3 , u1 w3 − u3 w1 , u1 w2 − u2 w1 ,
(11)
while the singular values of M (v) depend solely on the cylindrical radius r :=
Minkowski height |z|:
σ± (M (v)) = r ± |z| ,

p
x2 + y 2 and

det M (v) = z 2 − r2 .

∥M (v)∥S1 = 2 max(r, |z|),

(12)

Thus nilpotent rank-1 matrices in sl2 (R) form precisely the Minkowski light cone r = |z|; symmetric
matrices form the spacelike plane z = 0; and skew-symmetric matrices form the timelike axis r = 0.
Theorem 4.1 (Nilpotent S1 Extremality and Minkowski sl2 (R) Curve for Double Commutators).
(1) (Exact S1 Constant on M2 (R).) Over real 2 × 2 matrices,
(2)
K1 (M2 (R))

√
∥[[A, B], C]∥S1
3 3
=
sup
=
,
2
A,B,C∈M2 (R)\{0} ∥A∥S1 ∥B∥S1 ∥C∥S1
√

(13)
√

attained by three 120◦ rank-1 nilpotents A = 12 M (− 21 , 23 , 1), B = 12 M (− 12 , − 23 , 1), C =
1
2 M (1, 0, 1).
(2) (Exact Spacelike–Timelike Minkowski Curve on p √∈ [1, 2] for All d ≥ 2.) For √every d ≥ 2
and every p ∈ [1, 2], the sl2 (R) family At = M (− 12 , 23 , t) ⊕ 0d−2 , Bt = M (− 12 , − 23 , t) ⊕ 0d−2
(spacelike, r = 1 > t) and Ct = M (−t, 0, −1) ⊕ 0d−2 (timelike, r = t < 1) yields
√
6 3 · 21/p t
(2)
(14)
Kp (Md (R)) ≥ G(p) := max gp (t),
gp (t) :=
3/p .
t∈[0,1]
(1 + t)p + (1 − t)p
In particular, G(p) achieves the exact closed algebraic values
√

√ 

3 3
4
G(1) =
(t∗ = 1),
G 32 = 22/3 t∗ = 23 ,
2
3

G(2) = 2


t∗ = √12 , (15)

strictly
exceeds both the Hermitian ceiling 22(1−1/p) and the rank-1 nilpotent branch gp (1) =
√
3 3
1/p−1 on the entire open interval p ∈ (1, 2), and lifts instantaneously off the light cone
2 ·2
t = 1 with the essential singularity
1 − t∗ (p) = 2 · 3

1
− p−1

8


1 + o(1)

(p → 1+ ).

(16)


Proof. Proof of (1). Since (A, B, C) 7→ ∥[[A, B], C]∥S1 is convex in each argument separately and
the unit ball B(S1 (M2 (R))) is the convex hull of real rank-1 matrices uv T (∥u∥2 = ∥v∥2 = 1), the
(2)
supremum K1 (M2 (R)) is attained at three rank-1 matrices A = u1 v1T , B = u2 v2T , C = u3 v3T .
Parameterizing ui = (cos θi , sin θi )T and vi = (cos ϕi , sin ϕi )T and setting ψi := θi + ϕi , si :=
sin(ϕi − θi ) ∈ [−1, 1], the traceless part of Ai = ui viT is
ei = Ai − 1 Tr(Ai )I2 = 1 M (cos ψi , sin ψi , si ),
A
2
2
which does not alter any commutator. For fixed angles (ψ1 , ψ2 , ψ3 ), the map (s1 , s2 , s3 ) 7→
e1 , A
e2 ], A
e3 ]∥S is the norm of a multiaffine function on [−1, 1]3 , so its maximum is attained at a
∥[[A
1
ei 7→ −A
ei , which leaves ∥[[A, B], C]∥S
vertex si ∈ {±1}. Replacing (ψi , si ) 7→ (ψi + π, −si ) sends A
1
unchanged; hence we may set s1 = s2 = s3 = +1 without loss of generality.
By SO(2) rotation invariance in the (e1 , e2 ) plane (orthogonal conjugation in M2 (R)), we may
e1 , A
e2 ], A
e3 ] = M (x, y, z) with
assume ψ1 = −a, ψ2 = +a, ψ3 = b. Applying (11) twice gives [[A
x = sin a cos a sin b,

y = sin a (1 − cos a cos b),

z = sin a sin b.

Hence the cylindrical radius squared simplifies cleanly to
r2 = x2 + y 2 = sin2 a cos2 a sin2 b + (1 − cos a cos b)2


= sin2 a 1 + cos2 a − 2 cos a cos b .

Since − cos a cos b ≤ | cos a|, we obtain r ≤ | sin a| (1 + | cos a|), while |z| = | sin a sin b| ≤ | sin a| ≤
| sin a|(1 + | cos a|). Setting u := | cos a| ∈ [0, 1], (12) and the exact SOS factorization 27 − 16(1 +
u)2 (1 − u2 ) = (2u − 1)2 (4u2 + 12u + 11) ≥ 0 (Lean 4 Theorems 18–19, C09) yield
√
p
3 3
2
∥[[A, B], C]∥S1 = 2 max(r, |z|) ≤ 2(1 + u) 1 − u ≤
,
2
with equality at u = 21 (a = π3 , b = π, i.e., three 120◦ nilpotents).
√
Proof of (2). Applying (11) twice to At , Bt , Ct gives [At , Bt ] = 3 M (−2t, 0, 1) and
√
√
[[At , Bt ], Ct ] = 6 3 t M (0, 1, 0) = 6 3 t σx
(C08),
√
√
whose singular values are both 6 3 t, so ∥[[At , Bt ], Ct ]∥Sp = 21/p · 6 3 t. Meanwhile, by (12), all
three matrices At , Bt , Ct share the identical singular values {1 + t, 1 − t}, giving ∥At ∥Sp = ∥Bt ∥Sp =
∥Ct ∥Sp = ((1 + t)p + (1 − t)p )1/p and proving (14).
√

√

At p = 1, g1 (t) = 3 2 3 t peaks at t∗ = 1 with G(1) = 3 2 3 . For p ∈ (1, 2], setting gp′ (t) = 0 gives
the first-order optimality equation

(1 + t)p + (1 − t)p = 3t (1 + t)p−1 − (1 − t)p−1 .
(17)
1−r
2
p
p−1 ),
Setting r := 1−t
1+t ∈ [0, 1] (so t = 1+r and 1 + t = 1+r ) rewrites (17) as 2(1 + r ) = 3(1 − r)(1 − r
whose left-hand side is strictly increasing and right-hand side is strictly decreasing on [0, 1] (crossing
from 2 < 3 at r = 0 to 4 > 0 at r = 1), proving existence and uniqueness of the maximizer
t∗ (p) ∈ (0, 1) for √every p ∈ (1, 2]√(Lean 4 Theorem 20 verifies the p = 32 algebra). At p = 32 ,
substituting u = 1 + t and v = 1 − t (u2 + v 2 = 2) reduces (17) to (u √
+ v)(u2 − 4uv + v 2 ) = 0
√
(Lean 4 Theorem 21), solved uniquely by u/v = 2 + 3, i.e., t∗ = 23 (with singular-value
√
√ 2
√
3/2 + (1 − t )3/2 = 3 3 and G( 3 ) = 4 22/3
∗
ratio 1−t
∗
1+t∗ = (2 − 3) = 7 − 4 3), yielding (1 + t∗ )
2
2
3
(Lean 4 Theorem 22, C10). At p = 2, g2 (t)2 = 27t2 /(1 + t2 )3 ≤ 4 by the exact SOS identity
4(1 + t2 )3 − 27t2 = (2t2 − 1)2 (t2 + 4) ≥ 0 (Lean 4 Theorem 23, C11), attaining G(2) = 2 at t∗ = √12 .
For every p ∈ (1, 2), evaluating (17) at t → 1− gives (1 + t)p − 3t(1√+ t)p−1 → −2p−1 < 0, so
gp′ (1− ) < 0 and therefore t∗ (p) < 1 strictly, giving G(p) > gp (1) = 3 2 3 · 21/p−1 . Moreover, by

9


Figure 2: (a) Non-normal explosion of the double commutator [[A, B], C] on p ∈ [1, 2): exact
Minkowski sl2 (R) lower-bound curve G(p) (red, Theorem 4.1(2); matching global upper bounds at
p = 1 on M2 (R) by Theorem 4.1(1), at p ≥ 2 on all Md (C) by Theorem 2.1(2), and numerically
on (1, 2) in Remark 4.2) strictly dominating both the rank-1 nilpotent branch (orange) and the
Hermitian Lie-tree law 22(1−1/p) (blue). (b) Instantaneous lift-off from the Minkowski light cone
1 − t∗ (p) matching the essential singularity 2 · 3−1/(p−1) across twelve orders of magnitude.
p

p

strict monotonicity of the power mean Mp (x, y) := ( x +y
)1/p < M2 (x, y) for p ∈ [1, 2) and x ̸= y,
q 2
evaluating at t = √12 (where M2 (1 + √12 , 1 − √12 ) = 32 ) gives
G(p) ≥ gp


√1
2


√
√


3 6
3 6
2 1− p1
− p2
− p2
− p2
·
2
·
2
=
>
=
4
·
2
=
2
(3/2)3/2
Mp (1 + √12 , 1 − √12 )3

for every p ∈ [1, 2). Finally, setting s := 1 − t ∈ (0, 1) rewrites (17) as 3(1 − s)sp−1 + sp =
(2 − s)p−1 (1 − 2s). At s = 0 the left-hand side is 0 < 2p−1 , while for any fixed s0 ∈ (0, 12 ), as
p → 1+ we have 3(1 − s0 )sp−1
+ sp0 → 3 − 2s0 > 1 − 2s0 ← (2 − s0 )p−1 (1 − 2s0 ). By uniqueness
0
of the root, s ∈ (0, s0 ) for all p sufficiently close to 1+ , so s → 0+ . Consequently 3sp−1 =
2p−1 (1 + O(s)), which forces exponential decay s = O((2/3)1/(p−1) ) (hence s/(p − 1) → 0) and thus
s = (2p−1 /3)1/(p−1) (1 + O(s/(p − 1))) = 2 · 3−1/(p−1) (1 + o(1)), establishing (16).
Remark 4.2 (Global Numerical Agreement of G(p) Across M2 (C), M3 (R), M4 (R)). Unconstrained
optimization of (4) over M2 (R), M2 (C), M3 (R), and M4 (R) matches G(p) to 12 significant digits
across all p ∈ [1, 2] (e.g., 2.116534735958 = 43 22/3 at p = 32 in d = 2, 3, 4). Proving the matching
(2)

(2)

√

upper bound Kp (Md (C)) = G(p) for p ∈ (1, 2) and d ≥ 2 (and K1 (Md (C)) = 3 2 3 ) is Open
Problem 7.2.

5

Jacobi-Triad Laws and Post-Böttcher–Wenzel Bifurcation at
pJ = 7/3

We now turn to the cyclic Jacobi triad Jp (X) defined in (5). Because [[A, B], C] + [[B, C], A] +
[[C, A], B] = 0, the three summands cannot align arbitrarily; yet remarkably, whether this algebraic
constraint imposes a strict norm penalty depends dramatically on normality and on p.
Theorem 5.1 (Hermitian Jacobi Obstruction, Zero S1 Obstruction, and Post-BW Bifurcation at
pJ = 37 ).
10


(1) (Exact Hermitian Jacobi-Triad Law on H2 (C) and Sym2 (R).) For every p ∈ [1, ∞],
√


3 3 2 1− p1
Jp (H2 (C)) = Jp (Sym2 (R)) =
·2
,
2
(2)

establishing a universal Jacobi obstruction factor Jp (H2 )/(3Kp (H2 )) =
attained by three 120◦ coplanar traceless real symmetric matrices.

(18)

√

3
π
2 = cos 6 < 1,

(2) (Complete Vanishing of the Jacobi Obstruction in S1 (M2 (R)).) At p = 1,
√
9 3
(2)
J1 (M2 (R)) =
= 3 K1 (M2 (R)),
2

(19)

so the Jacobi obstruction
√ factor jumps to 1: all three cyclic commutators simultaneously attain
the global maximum 3 2 3 while summing to zero!
√
√
(3) (Exact Z3 -Symmetric Curve, Frobenius Separation 4 2 vs. 3 3, and Bifurcation at pJ = 73 .)
For every d ≥√2 and every p ∈ [1, ∞], the Z
-symmetric sl2 (R) family At = M (1, 0, t) ⊕ 0d−2 ,
√3
Bt = M (− 12 , 23 , t) ⊕ 0d−2 , Ct = M (− 21 , − 23 , t) ⊕ 0d−2 yields
√


1 + 2t2
3 3 2 1− p1
max 
(20)
Jp (Md (R)) ≥ H(p) :=
·2

2
t∈[0,1] (1+t)p +(1−t)p 3/p
2

(where the denominator is understood by its limit (1 + t)3 at p = ∞). Expanding around the
Hermitian point t = 0 yields
1 + 2t2


= 1+

p 3/p

(1+t)p +(1−t)
2

7 − 3p 2
t + O(t4 ),
2

(21)

proving strict collective non-normal symmetry breaking Jp (Md (R)) > Jp (H2 (C)) for ev

(2)
ery p ∈ 1, 73 —including the entire post-Böttcher–Wenzel window p ∈ (2, 73 ) where Kp (Md ) =
√
(2)
Kp (Hd )! At p = 2 (Frobenius), the unique maximizer t∗ = √12 yields J2 (Md (R)) ≥ 4 2 >
√
√
√
3 3 = J2 (H2 (C)) (obstruction ratio 2 3 2 ≈ 0.9428 > 23 ), while p = 1 (t∗ = 1) recovers (19).
Proof. Proof of (1). Write any A ∈ H2 (C) as A = a0 I2 + ⃗a · ⃗σ with a0 ∈ R and ⃗a ∈ R3 . Its singular
values are |a0 ± ∥⃗a∥2 |, and by convexity of u 7→ |u|p ,
∥A∥pSp = |a0 + ∥⃗a∥2 |p + |a0 − ∥⃗a∥2 |p ≥ 2∥⃗a∥p2 =⇒ ∥A∥Sp ≥ 21/p ∥⃗a∥2 ,
with equality at a0 = 0 (uniquely iff a0 = 0 when p > 1, whereas at p = 1 equality holds for
all |a0 | ≤ ∥⃗a∥2 ; setting a0 = 0 leaves all commutators invariant while minimizing ∥A∥Sp ). Since
[⃗a · ⃗σ , ⃗b · ⃗σ ] = 2i(⃗a × ⃗b) · ⃗σ , we have [[A, B], C] = −4((⃗a × ⃗b) × ⃗c) · ⃗σ , whose Schatten-p norm is
4 · 21/p ∥(⃗a × ⃗b) × ⃗c∥2 . Rescaling to unit vectors ⃗a, ⃗b, ⃗c ∈ S 2 ⊂ R3 gives
Jp (H2 (C)) =


4 · 21/p
sup ∥u∥2 + ∥v∥2 + ∥w∥2 ,
3/p
2
⃗a,⃗b,⃗c∈S 2

where u := (⃗a×⃗b)×⃗c, v 
:= (⃗b×⃗c)×⃗a, and w := (⃗c×⃗a)×⃗b. Let α := ⃗a·⃗b, β := ⃗b·⃗c, γ := ⃗c·⃗a, so the Gram
1 α γ

matrix G = α 1 β  ⪰ 0 has nonnegative determinant det G = 1 + 2αβγ − (α2 + β 2 + γ 2 ) ≥ 0.
γ β 1
By the vector triple-product identity u = γ⃗b − β⃗a, we have ∥u∥22 = β 2 + γ 2 − 2αβγ, and cyclically
for v and w, so by Cauchy–Schwarz,

(∥u∥2 + ∥v∥2 + ∥w∥2 )2 ≤ 3(∥u∥22 + ∥v∥22 + ∥w∥22 ) = 6 α2 + β 2 + γ 2 − 3αβγ ≤ 6(1 − αβγ),
11


where the last step uses α2 + β 2 + γ 2 ≤ 1 + 2αβγ. We claim −αβγ ≤ 81 : if αβγ ≥ 0 this is trivial; if
s := −αβγ > 0, then AM–GM gives α2 + β 2 + γ 2 ≥ 3(α2 β 2 γ 2 )1/3 = 3s2/3 , so setting r := s1/3 > 0,
det G ≥ 0 forces 0 ≤ 1 − 3r2 − 2r3 = (1 + r)2 (1 − 2r) (Lean 4 Theorem 24, C12), hence r ≤ 12 and
s = r3 ≤ 18 . Substituting into the Cauchy–Schwarz bound yields (Lean 4 Theorem 25)
√


27
3 3
1
2
=
=⇒ ∥u∥2 + ∥v∥2 + ∥w∥2 ≤
.
(∥u∥2 + ∥v∥2 + ∥w∥2 ) ≤ 6 1 +
8
4
2
√

Multiplying by 4 · 2−2/p = 22(1−1/p) proves Jp (H2 (C)) ≤ 3 2 3 · 22(1−1/p) . Equality is achieved
inside Sym2 (R) ⊂ H2 (C) by taking ⃗a, ⃗b, ⃗c coplanar in the (e1 , e2 ) plane at 120◦ (α = β = γ = − 12 ,
det G = 0), proving (18).
Proof
of (2). By Theorem 4.1(1), each of √
the three cyclic summands in (5) is bounded above
√
3 3
9 3
by 2 ∥A∥S1 ∥B∥S1 ∥C∥S1 , so J1 (M2 (R)) ≤ 2 . Conversely, the Z3 -symmetric nilpotent triple
√

A1 , B1 , C1 from part (3) below (at t = 1) attains 9 2 3 identically (Lean 4 Theorem 29, C13).
√
√
Proof of (3). Applying (11) twice to At , Bt , Ct gives [At , Bt ] = 3 M (t, 3t, 1) and
 √

√
[[At , Bt ], Ct ] = 2 3 (1 + 2t2 ) M − 23 , 21 , 0
(C13),
√
which is purely symmetric (z = 0) with equal singular values 2 3(1 + 2t2 ), so ∥[[At , Bt ], Ct ]∥Sp =
√
21/p ·2 3(1+2t2 ). By Z3 rotational symmetry in the (e1 , e2 ) plane, all
√ three cyclic terms [[At , Bt ], Ct ],
[[Bt , Ct ], At ], [[Ct , At ], Bt ] have identical Schatten-p norm 21/p · 2 3(1 + 2t2 ) (while
√ summing to
0), and ∥At ∥Sp = ∥Bt ∥Sp = ∥Ct ∥Sp = ((1 + t)p + (1 − t)p )1/p . Dividing 3 · 21/p · 2 3(1 + 2t2 ) by
((1 + t)p + (1 − t)p )3/p yields (20).
p
p
p
p 3/p
Expanding (1+t) +(1−t)
= 1 + p(p−1)
= 1 + 3(p−1)
t2 + O(t4 ) gives (1+t) +(1−t)
t2 + O(t4 ),
2
2
2
2
2
4
whence the ratio in (20) expands as 1 + (2 − 3(p−1)
)t2 + O(t4 ) = 1 + 7−3p
2
2 t + O(t ) (Lean 4
√

Theorem 28, C14), proving H(p) > 3 2 3 · 22(1−1/p) for every p ∈ [1, 37 ). At p = 2, the exact SOS
identity 32(1 + t2 )3 − 27(1 + 2t2 )√2 = (2t2 − 1)2 (8t2 + 5) ≥ 0 (Lean 4 Theorems 26–27, √C14) proves
√
√
maxt∈[0,1] (1 + 2t2 )/(1 + t2 )3/2 = 43√23 attained uniquely at t∗ = √12 , giving H(2) = 3 3 · 34√23 = 4 2 >
√
√
√
3 3
9 3
3 3 (Lean 4 Theorem 30, C15). At p = 1, (1+t)+(1−t)
=
1,
so
t
=
1
gives
H(1)
=
·
3
=
∗
2
2
2 .
Remark 5.2 (Global Numerical Agreement of Jp Across d = 2, 3, 4). Adversarial optimization
across H3 (C), H4 (C), Sym3 (R), Sym4 (R) (p ∈ {1, 2, ∞}) never exceeds the d = 2 Hermitian
ceiling (18) (agreement within 10−10 across p ∈ {1, 2, ∞}), while unconstrained
optimization over
√
M2 (R), M2 (C), M3 (R), and M4 (R) matches H(p) identically, including 4 2 at p = 2 and exact
quadratic closure Jp (M2 ) − Jp (H2 ) = Θ(( 73 − p)2 ) vanishing to < 10−12 for p ≥ 37 .

6

Three-Tier Verification Stack and Formalization Scope

√
All finite algebraic, matrix-identity, Schur/Henrici, SOS polynomial, Q( 3) Lie-bracket, and rationalbracket cores of Theorems 2.1–5.1 are independently verified across three tiers (AIRR verification
level L2):
1. Standalone Lean 4.36.0 (IteratedBottcherWenzel.lean in src/lean/): 30/30 zero-import
constructive theorems verified under the compiler flag -DwarningAsError=true with zero
sorry, zero Classical.choice, and zero native decide (12 pure zero-axiom theorems and
18 depending solely on propext and Quot.sound), certifying commutator tracelessness and
shift invariance, Pauli attainment, the Schur square and ad2T identities, Cayley–Hamilton
3456
ad3A = ∆2 adA , Henrici’s norm identity, exact SOS ceilings for j = 2 ( 32
27 ) and j = 3 ( 3125 ),
(2)

√

odd–even pitchfork coincidence, the sl2 (R) Minkowski bracket, SOS proofs of K1 = 3 2 3 ,
G( 32 ) = 43 22/3 , G(2) = 2, the Gram cubic factorization (1 + r)2 (1 − 2r), the Frobenius Jacobi
√
√
SOS (J2 ≥ 4 2 > 3 3), and the pitchfork threshold pJ = 37 .
12


Figure 3: (a) Jacobi triad Jp across p ∈ [1, 4]: non-normal Z3 -symmetric lower-bound curve H(p)
(red, Theorem 5.1(3); exact global upper bound at p = 1√on M2 (R) by part (2) and matched
numerically in Remark 5.2) versus exact Hermitian law 3 2 3 · 22(1−1/p) (blue, Theorem 5.1(1)),
highlighting the post-Böttcher–Wenzel collective symmetry-breaking window p ∈ (2, 73 ) (gold
shading). (b) Non-normal family obstruction ratio H(p)/(3G(p))
(with G(p) = 22(1−1/p) for p√≥ 2),
√
2 2
dropping from 1 (zero obstruction at p = 1) through 3 (p = 2) to the Hermitian value 23 at
p ≥ 73 (matching global upper bounds for p > 1 are Open Problem 7.3).
2. AST-Pure Zero-Float Exact-Q (src/python/verify zero float.py): 16/16 SHA-256
JSON certificates (C01--C16 + MANIFEST.json)
using only arbitrary-precision integers and
√
fractions.Fraction (including exact Q( 3) arithmetic for sl2 (R) triple commutators and
Pythagorean singular-vector witnesses for u1 ⊥ v1 ), with self-AST audit C16 certifying 0/0/0/0/0
float literals, float() calls, numeric imports, complex literals, and dynamic eval/exec.
3. Adversarial Numerical Suite (src/tests/test adversarial.py): 68/68 passing pytest
checks verifying Hermitian Lie-tree bounds across d = 2..5 and p ∈ [1, ∞], high-p non-normal
collapse in d = 3, Henrici operator-norm identities and S1 /S∞ attainment on random complex
2j
pairs, the odd–even rational staircase for j = 1..6, exact pitchfork slopes at pc = 2j−1
, 3000(2)

√

sample adversarial tests of K1 = 3 2 3 , the essential singularity 1 − t∗ (p) ∼ 2 · 3−1/(p−1) via
exact root finding, Hermitian Jacobi bounds, and the pJ = 73 pitchfork slope.
Scope boundary: Continuous analytic steps—spectral/Schur decompositions over C, Schattenp ideal inequalities, Wenzel–Audenaert interpolation for p ≥ 2, Krein–Milman extreme-point
reduction, Taylor asymptotics, and root-finding asymptotics (16)—are proved analytically in Sections 2–5 rather than formalized in Lean 4. Likewise, matching global upper bounds in d ≥ 3 and
(2)
for p ∈ (1, 2) / p ∈ (2, 73 ) beyond the proved M2 (C) (adkA at p ∈ {1, ∞}), M2 (R) (K1 , J1 ), H2 (C)
(2)

(Jp ), and p ≥ 2 results (in particular, K1 (M2 (C)) and J∞ (M2 ) remain open) are strictly separated
from our theorems and stated as Open Problems 7.1–7.3.

7

Open Problems

2j
Open Problem 7.1 (Global d ≥ 3 Staircase and Exact Critical Collapse pc (k) = 2j−1
for
k
adA (B)). Does the odd–even rational staircase (9) hold in every matrix dimension d ≥ 3 (i.e.,
(2j−1)
(2j)
(k)
2j
L1
(Md (C)) = L1 (Md (C)) = 2j−1
(1 − (2j − 1)−2 )j−1 ), and does Lp (Md (C)) = 2k(1−1/p) hold
2j
2j
for all p ≥ 2j−1
(j = ⌈k/2⌉), making pc (2j − 1) = pc (2j) = 2j−1
the exact global phase boundary?

13


(2)

Open Problem √
7.2 (Global Upper Bound Kp (Md (C)) = G(p) on p ∈ [1, 2)). Theorem 4.1 proves
(2)
(2)
(2)
3 3
K1 (M2 (R)) = 2 and Kp (Md (R)) ≥ G(p) for all d ≥ 2 and p ∈ [1, 2]. Does Kp (Md (C)) = G(p)
hold as an exact global upper bound across all complex matrices Md (C) (d ≥ 2) and all p ∈ [1, 2]?
Open Problem 7.3 (Higher-Dimensional Jacobi-Triad
Laws Jp (Hd (C)) and Jp (Md (C)) = H(p)).
√
3 3 2(1−1/p)
Does the Hermitian Jacobi-triad law Jp (Hd (C)) = 2 ·2
extend from d = 2 (Theorem 5.1(1))
to all d ≥ 3 and p ∈ [1, ∞]? And for arbitrary matrices, does
√ Jp (Md (C)) = H(p) hold globally
for all d ≥ 2 and p ∈ [1, ∞]—in particular, is J2 (Md (C)) = 4 2 the exact Frobenius Jacobi-triad
constant and pJ = 73 the exact post-Böttcher–Wenzel collapse point?

References
[1] R. Bhatia. Matrix Analysis, volume 169 of Graduate Texts in Mathematics. Springer-Verlag,
New York, 1997.
[2] A. Böttcher and D. Wenzel. How big can the commutator of two matrices be and how big is it
typically? Linear Algebra and its Applications, 403:216–228, 2005.
[3] A. Böttcher and D. Wenzel. The Frobenius norm and the commutator. Linear Algebra and its
Applications, 429(8–9):1864–1885, 2008.
[4] A. M. Childs, Y. Su, M. C. Tran, N. Wiebe, and S. Zhu. Theory of Trotter error with
commutator scaling. Physical Review X, 11(1):011020, 2021.
[5] P. Henrici. Bounds for iterates, inverses, spectral variation and fields of values of non-normal
matrices. Numerische Mathematik, 4:24–40, 1962.
[6] R. A. Horn and C. R. Johnson. Matrix Analysis. Cambridge University Press, 2nd edition,
2013.
[7] L. László. Proof of Böttcher and Wenzel’s conjecture on commutator norms for 3-by-3 matrices.
Linear Algebra and its Applications, 422(2–3):659–663, 2007.
[8] Z. Lu. Normal scalar curvature conjecture and its applications. Journal of Functional Analysis,
261(5):1284–1308, 2011.
[9] Z. Lu. Remarks on Böttcher–Wenzel inequality. Linear Algebra and its Applications, 436(7):2531–
2535, 2012.
[10] S.-W. Vong and X.-Q. Jin. Proof of Böttcher and Wenzel’s conjecture. Operators and Matrices,
2(3):435–442, 2008.
[11] D. Wenzel and K. M. R. Audenaert. Impressions of convexity: an illustration for commutator
bounds. Linear Algebra and its Applications, 433(11–12):1726–1759, 2010.

14

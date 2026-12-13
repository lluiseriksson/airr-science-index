# Quantitative Strong-BMV Commutator Stability, Sharp Indefinite Parity Dichotomy, Exact Phase-Boundary Monotonicity, and All-m Higher-Order l = 2 Stability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/](https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/ARR-2026-33E6B3RX2W8ZYRMA-v2.pdf](https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/ARR-2026-33E6B3RX2W8ZYRMA-v2.pdf)
- **AIRR Identifier:** `ARR-2026-33E6B3RX2W8ZYRMA` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis
- **Keywords:** Bessis-Moussa-Villani conjecture, strong BMV property, Hurwitz product, commutator stability, positive semidefinite matrices, golden ratio extremizer, palindromic polynomial, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731813](https://doi.org/10.5281/zenodo.24731813) · **ARK:** [ark:/77985/a1arr202633e6b3rx2w8zyrma.v2](https://n2t.net/ark:/77985/a1arr202633e6b3rx2w8zyrma.v2)

## How to Cite

> Lluis Eriksson (2026). Quantitative Strong-BMV Commutator Stability, Sharp Indefinite Parity Dichotomy, Exact Phase-Boundary Monotonicity, and All-m Higher-Order l = 2 Stability. AIRR.SCIENCE, ARR-2026-33E6B3RX2W8ZYRMA (v2). https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/ https://doi.org/10.5281/zenodo.24731813

```bibtex
@article{arr_2026_33e6b3rx2w8zyrma,
  author  = {Lluis Eriksson},
  title   = {{Quantitative Strong-BMV Commutator Stability, Sharp Indefinite Parity Dichotomy, Exact Phase-Boundary Monotonicity, and All-m Higher-Order l = 2 Stability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-33E6B3RX2W8ZYRMA (v2)},
  url     = {https://airr.science/papers/ARR-2026-33E6B3RX2W8ZYRMA/},
  doi     = {10.5281/zenodo.24731813},
}
```

## Abstract

Upgrades ARR-2026-33E6B3RX2W8ZYRMA v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/StrongBMVStabilitySharp.lean, 30/30 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_strong_bmv_stability_sharp.py, pytest -W error).

## Full Text

Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026

arr:version:99f712b2-e26b-4770-a186-b951f61d8a57

AIRR.SCIENCE · ARR-2026-33E6B3RX2W8ZYRMA v2 [math.FA] 08 Dec 2026

Quantitative Strong-BMV Commutator Stability,
Sharp Indefinite Parity Dichotomy, Exact
Phase-Boundary Monotonicity, and All-m
Higher-Order l = 2 Stability

Abstract
The Bessis–Moussa–Villani (BMV) theorem guarantees Tr(Sm,l (A, B)) ≥ 0 for the Hurwitz
dl
m
|t=0 of positive semidefinite (PSD) Hermitian
matrix products Sm,l (A, B) = l!1 dt
l (A + tB)
matrices A, B ⪰ 0. By contrast, Damase and Khare (with an Appendix by Pingali) recently
introduced the strong BMV property—matrix positive semidefiniteness Sm,l (A, B) ⪰ 0—and established qualitative commutativity and partial-commutativity characterizations in C ∗ -algebras
from positivity at infinitely many exponents m, together with finite-m non-commuting counterexamples. In this self-contained paper we establish four sharp quantitative single-m stability,
equality-manifold, phase-monotonicity, and higher-order l = 2 theorems with explicit constants
and infinite-dimensional operator extensions.
First (Theorem 2.1), if A, B ⪰ 0 are n × n PSD matrices and Sm,1 (A, B) ⪰ 0 for a single
integer m ≥ 2, then
!


n
X
6
1
6
2
2
2
2
∥[A, B]∥F ≤
∥A∥op (Tr B) −
1−
∥A∥2op (Tr B)2 ,
Bii ≤
2−1
m2 − 1
m
n
i=1
where Bii are the diagonal entries of B in an eigenbasis of A. The proof is purely algebraic,
extends rigorously to any bounded pure-point self-adjoint A ⪰ 0 and trace-class
B ⪰ 0 on a
√
separable Hilbert space, and yields the exact m = 2 golden-ratio ceiling 10 5 − 22. We classify
the complete nontrivial equality manifold at m = 2: equality in the diagonal-subtracted
bound holds if and only if B has exact diagonal support
size 2 in the eigenbasis of A, forming
√
b1
η∗ b1 b2 
the full two-parameter 2 × 2 family B = √
(b1 , b2 > 0, η∗ = φ−1 ) together with
η∗ b1 b2

b2

all n ≥ 3 zero-padded extensions B2 ⊕ 0n−2 (for A = diag(1, ρ∗ , λ̃3 , . . . , λ̃n ) with ρ∗ = φ−3 and
0 ≤ λ̃k ≤ 1); equal diagonals b1 = b2 and n = 2 are forced only in the weaker (1 − 1/n)(Tr B)2
bound. We also give a rigorous uniform-limit proof that limm→∞ m2 supρ∈(0,1) hm (ρ) = c∗ :=
supu>0 4u4 / sinh2 u with pure rational certification c∗ ∈ [4881031/106 , 4881033/106 ].
Second (Theorem 3.1), for indefinite self-adjoint A = A∗ and B ⪰ 0 (both finite-dimensional
and pure-point/trace-class on a separable Hilbert space), we establish a sharp parity dichotomy: a single even m = 2k ≥ 2 with S2k,1 (A, B) ⪰ 0 forces B|H− = 0 and restores the
O(1/m) bound for ∥[A, B]∥HS , whereas a single odd m = 2k + 1 ≥ 3 satisfies the universal
sharp upper bound
!
X
16(ln(2m))2
2
2
4
2
2
∥[A , B]∥HS ≤
∥A∥op (Tr B) −
Bii ,
(m − 1)2
i
matched to its exact leading constant 16 by an explicit rank-1 2 × 2 witness family A =
diag(1, −rm ), B = 11T (with Sm,1 (A, B) ≻ 0 for every odd m ≥ 3 at rm = 1 − lnmm ). Third

1


(Theorem 4.1), an exact positive-coefficient polynomial factorization proves strict all-m phaseboundary monotonicity ηm (ρ) > ηm+1 (ρ) for every ρ ∈ (0, 1), giving constructive single-step
flips at every threshold M ≥ 1. Fourth (Theorem 5.1), for the second Hurwitz product
Sm,2 (A, B) on arbitrary 2 × 2 PSD matrices, we derive the exact closed form for general
diagonals b1 , b2 ≥ 0, prove a canonical positive-coefficient decomposition Dm = Am + Bm + Ãm
showing det Sm,2 (A, B) < 0 for every non-commuting rank-1 2 × 2 PSD B and every m ≥ 3,
and deduce an unconditional 2 × 2 single-m O(1/m) commutator stability bound ∥[A, B]∥2F ≤
18
√
√
∥A∥2op ((Tr B)2 − (b21 + b22 )) from Sm,2 (A, B) ⪰ 0. Matrix-level identities
2
(

(m−2)(m+1)+3 2)

and all-m polynomial/variance cores are verified in standalone zero-import Lean 4.36.0 (30
theorems, -DwarningAsError=true, zero sorry, zero Classical.choice) and an AST-audited
zero-float Python suite (6/6 pytest).

Keywords: Bessis–Moussa–Villani conjecture; strong BMV property; Hurwitz matrix products;
commutator stability; golden ratio extremizer; indefinite parity dichotomy; palindromic polynomial
factorization; Lean 4 formalization.

1

Introduction

The Bessis–Moussa–Villani (BMV) conjecture [1], reformulated by Lieb and Seiringer [5] in terms
of traces of Hurwitz matrix products and proved by Stahl [7], asserts that Tr(Sm,l (A, B)) ≥ 0 for
all positive semidefinite (PSD) Hermitian matrices A, B ⪰ 0 and all integers 0 ≤ l ≤ m, where
Sm,l (A, B) :=

X
1 dl
m
w
(A
+
tB)
=
l! dtl
t=0
w∈{A,B}m

(1)

#B (w)=l
m

is the sum of all l words of length m in {A, B} containing exactly l factors of B [4]. While scalar
trace nonnegativity holds unconditionally, matrix positive semidefiniteness Sm,l (A, B) ⪰ 0—the
strong BMV property—is a stringent obstruction to non-commutativity.
A natural quantitative problem—building on the recent qualitative framework of Damase and
Khare (with an Appendix by Pingali) [3], who introduced the strong BMV property Sm,l (A, B) ⪰ 0
and proved in full C ∗ -algebra generality that Sm,1 (A, B) ⪰ 0 for infinitely many m forces AB = BA
(for A, B ⪰ 0) or A2 B = BA2 (for general self-adjoint A = A∗ and B ⪰ 0, with AB = BA and
B|H− = 0 for infinitely many even m), whereas finitely many m do not force commutativity—is
how sharply Sm,l (A, B) ⪰ 0 constrains the commutator [A, B] := AB − BA (or [A2 , B] when
A = A∗ is indefinite) at a single finite exponent m, without spectral-gap or dimension assumptions.
In this self-contained paper we resolve this question across four quantitative theorems (summarized
in Figure 1), recovering the finite-dimensional and pure-point/trace-class cases of the qualitative
criteria in [3] as immediate corollaries while supplying explicit constants, exact equality manifolds,
constructive single-step phase flips, and 2 × 2 higher-order l = 2 stability:
(1) Single-m PSD Stability, Complete m = 2 Equality Manifold, and Hilbert-Space
2
Extension (Section 2): For A, B ⪰ 0 and a single m ≥ 2 with
√ Sm,1 (A, B) ⪰ 0, ∥[A, B]∥HS ≤
P 2
6
2
2
∥A∥op ((Tr B) − i Bii ), with exact m = 2 ceiling 10 5 − 22, complete if-and-only-if
m2 −1
classification of the two-parameter and zero-padded equality manifold, rigorous uniform limit
c∗ = supu>0 4u4 / sinh2 u ∈ [4.881031, 4.881033], and separable Hilbert-space extension.
(2) Sharp Indefinite Parity Dichotomy (Section 3): For indefinite A = A∗ and B ⪰
0, a single even m = 2k ≥ 2 annihilates B|H− and restores O(1/m) stability for [A, B],
whereas a single odd m = 2k + 1 ≥ 3 satisfies the universal upper bound ∥[A2 , B]∥2HS ≤
P
16(ln(2m))2
∥A∥4op ((Tr B)2 − i Bii2 ), matched to exact leading constant 16 by explicit rank-1
(m−1)2
2 × 2 witnesses.
(3) Exact Phase-Boundary Monotonicity (Section 4): A positive-coefficient polynomial
factorization proves ηm (ρ) > ηm+1 (ρ) for all m ≥ 1, ρ ∈ (0, 1), constructing non-commuting
pairs with Sm,1 ≻ 0 for 1 ≤ m ≤ M and det Sm,1 < 0 for all m ≥ M + 1.
2


(a) PSD Single-m Commutator Stability (A, B ⪰ 0, Thm. 2.1) & Phase Monotonicity (Thm. 4.1):


Single m ≥ 2 with Sm,1 (A, B) ⪰ 0 =⇒ ∥[A, B]∥2HS ≤ m26−1 ∥A∥2op (Tr B)2 −
B 2 (finite-n and
i ii
pure-point/trace-class H).
√
√
b
η∗ b1 b2 
⊕ 0n−2 (b1 , b2 > 0);
Exact m = 2 ceiling 10 5 − 22: complete equality manifold |I| = 2, B = √ 1

P

η ∗ b1 b2

b2

η1 > η2 > · · · → 0.
(b) Sharp Indefinite Dichotomy (Thm. 3.1):

(c) Higher-Order l = 2 (2 × 2, Thm. 5.1):

Single even m = 2k: 2kλ2k−1 Bii ≥ 0 (λ < 0)
=⇒ B|H− = 0, compression to A+ , full O(1/m)
bound.

Canonical Dm = Am + Bm + Ãm (> 0 coeffs, all
m ≥ 3) =⇒ det Sm,2 < 0 for ALL rank-1 B
(b1 , b2 > 0).

Single odd m = 2k + 1: sharp two-sided law

Single-m bound:
P 2
18
∥[A, B]∥2F ≤ (m−2)(m+1)
∥A∥2op ((Tr B)2 −
Bii ).

sup

∥[A2 ,B]∥2
HS

P
2

∥A∥4
op ((Tr B) −

2 )
Bii

∼

16(ln m)2
m2

(exact con-

stant 16).

Figure 1: Overview of the four quantitative strong-BMV theorems established in Sections 2–5,
with matrix-level and all-m algebraic cores verified in lean/StrongBMVStabilitySharp.lean (30
theorems) and src/verify_strong_bmv_stability_sharp.py.
(4) All-m Higher-Order l = 2 Decomposition and 2 × 2 Stability (Section 5): Exact
closed form for Sm,2 (A, B) for arbitrary 2 × 2 PSD matrices, positive-coefficient decomposition
Dm = Am + Bm + Ãm proving strict rank-1 negativity for all b1 , b2 > 0 and m ≥ 3, and an
unconditional 2 × 2 single-m O(1/m) commutator stability bound from Sm,2 (A, B) ⪰ 0.

2

Single-m Quantitative Stability, Complete m = 2 Equality Manifold, and Hilbert-Space Extension

Let A, B ⪰ 0 be n × n PSD Hermitian matrices. By the spectral theorem [2], diagonalize
A = U diag(λ1 , . . . , λn )U ∗ (λi ≥ 0) and work in this eigenbasis, writing Bij := (U ∗ BU )ij (so
Pn
Bii ≥ 0, |Bij |2 ≤ Bii Bjj , and Tr B =
i=1 Bii ). The first Hurwitz product Sm,1 (A, B) =
Pm−1 j
m−1−j is a Schur (Hadamard) product [2] with entries
A
BA
j=0
Sm,1 (A, B) ij = ψm (λi , λj ) Bij ,


ψm (λ, µ) :=

m−1
X

λr µm−1−r =

r=0



mλm−1

λm − µm


λ−µ

(λ = µ),
(λ ̸= µ).

(2)

If Sm,1 (A, B) ⪰ 0, every 2 × 2 principal minor is nonnegative [2]:
ψm (λi , λj )2 |Bij |2 ≤ m2 λm−1
λm−1
Bii Bjj
i
j

(∀ 1 ≤ i, j ≤ n).

(3)

Theorem 2.1 (Single-m Quantitative Stability, Complete m = 2 Equality Manifold, and Hilbert-Space Extension). Let A, B ⪰ 0 be n × n PSD Hermitian matrices, and suppose Sm,1 (A, B) ⪰ 0 for
a single integer m ≥ 2. Writing Bii for the diagonal entries of B in an eigenbasis of A,
∥[A, B]∥2F

n
X
6
2
2
≤
∥A∥op (Tr B) −
Bii2
m2 − 1
i=1

!

6
1
≤
1−
∥A∥2op (Tr B)2 ,
2
m −1
n


(4)

independent of the spectral gaps of A. Moreover:
(i) (Exact m = 2 golden-ratio
√ ceiling and complete equality manifold) At m = 2, the constant
6
=
2
sharpens
to
10
5 − 22 ≈ 0.3606798:
2
m −1
∥[A, B]∥2F

n
X
√

2
2
≤ 10 5 − 22 ∥A∥op (Tr B) −
Bii2
i=1


√

1
≤ 10 5 − 22 1 −
∥A∥2op (Tr B)2 .
n

3

!

(5)


Let I := {i ∈ {1, . . . , n} : Bii > 0}. Nontrivial equality ([A, B] ̸= 0) holds in the first
(diagonal-subtracted) inequality of (5) if and only if |I| = 2 and, up to positive scaling of A
and unitary conjugation,
A = diag(1, ρ∗ , λ̃3 , . . . , λ̃n ) (0 ≤ λ̃k ≤ 1),
!
√
b
η
b
b
1
∗
1
2
B = √
⊕ 0n−2 (b1 , b2 > 0),
η∗ b1 b2
b2

(6)

√
√
√
−1 (φ = 1+ 5 ). In particular, |I| ≥ 3 always
where ρ∗ = 5 − 2 = φ−3 and η∗ = 5−1
=
φ
2
2
forces strict inequality, while at |I| = 2 arbitrary ratios b1 /b2 > 0 (producing non-conjugate
2 × 2 blocks) and arbitrary n ≥ 3 zero-paddings attain exact equality. By contrast, nontrivial
equality in the weaker (1 − n1 )(Tr B)2 inequality of (5) holds if and only if n = 2 and b1 = b2
(unique up to positive scaling of A, B and unitary conjugation).
2 m−1

4

,
(ii) (Uniform asymptotic sharpness and certified constant c∗ ) Defining hm (ρ) := m ρ(1−ρm(1−ρ)
)2
4u4
= 4u2∗ (4 − u2∗ ) ∈
2
u>0 sinh u

lim m2 sup hm (ρ) = c∗ := sup

m→∞

ρ∈(0,1)


4881031 4881033
,
, (7)
106
106


where u∗ ∈ (0, 2) is the unique positive root of u = 2 tanh u. Thus the O(1/m) rate is
unimprovable and the closed-form constant 6 lies within a factor 6/c∗ ≈ 1.2292 of the
asymptotic optimum.
(iii) (Separable Hilbert-space extension) Let H be a separable complex Hilbert space, A ∈ B(H)
be a bounded self-adjoint positive operator (A ⪰ 0) with pure-point spectrum (admitting
an orthonormal eigenbasis {ei }i∈I with eigenvalues λi ≥ 0, supi∈I λi = ∥A∥op < ∞; in
particular, every compact PSD operator), and B ∈ S1 (H) be positive trace-class (B ⪰ 0,
P
Tr B = i∈I Bii < ∞, where Bij := ⟨ei , Bej ⟩). If Sm,1 (A, B) ⪰ 0 for a single m ≥ 2, then
[A, B] ∈ S2 (H) satisfies
∥[A, B]∥2HS

X
6
2
2
≤
∥A∥
Bii2
(Tr
B)
−
op
m2 − 1
i∈I

6

!

≤

m2 − 1

∥A∥2op (Tr B)2 ,

√
and at m = 2 the constant m26−1 = 2 likewise sharpens to 10 5 − 22.
Proof. Since ∥[A, B]∥2F = i̸=j (λi − λj )2 |Bij |2 , consider any ordered pair (i, j) with λi =
̸ λj ; by
2m−2
2
symmetry assume λi > λj ≥ 0. If λj = 0, then (3) reads λi
|Bij | ≤ 0, forcing Bij = 0. If
√
λi > λj > 0, set ρ := λj /λi ∈ (0, 1), t := ρ ∈ (0, 1), and z := t + t−1 − 2 = (1 − t)2 /t > 0.
Dividing (3) by λ2m−2
gives
i
P

(λi − λj )2 |Bij |2 ≤ λ2i hm (ρ) Bii Bjj ,

hm (ρ) =

m2 (1 − t2 )2
m2 ρm−1 (1 − ρ)4
=
,
(1 − ρm )2
Sm (t2 )2

(8)

P⌊m/2⌋−1

2j
where Sm (t2 ) := t−(m−1) m−1
(t−(m−1−2j) + tm−1−2j ) + 1m odd . For every integer
j=0 t√ =
j=0
P
r−1−2a ≥ r
r ≥ 1 and t > 0, putting s := t > 0 and applying reciprocal-pair AM–GM r−1
a=0 s
yields

P

t

−r

−r 2

+ t − 2 = (s − s
r

r

−1 2

) = (s − s

)

r−1
X

!2

≥ r2 (s − s−1 )2 = r2 z.

r−1−2a

s

a=0

Summing over r = m − 1 − 2j (0 ≤ j < ⌊m/2⌋) and applying 6
(pairedSumSq_exact_all_m in Lean 4) gives Sm (t2 ) ≥ m+
4

P⌊m/2⌋−1
j=0

m(m2 −1)
6

(m − 1 − 2j)2 = m(m2 − 1)

z. By AM–GM (amgm_single_


m_denominator), Sm (t2 )2 ≥ 23 m2 (m2 − 1)z. Meanwhile, for t ∈ (0, 1], (1 − t2 )2 = t(1 + t)2 z ≤ 4z
(one_minus_rho_sq_le_4z). Dividing gives
hm (ρ) ≤

4m2 z
2 2
2
3 m (m − 1)z

=

6
m2 − 1

(∀ m ≥ 2, ∀ ρ ∈ (0, 1)).

Summing (8) over all ordered pairs i ̸= j and using λi ≤ ∥A∥op and i̸=j Bii Bjj = (Tr B)2 −
Pn
1
2
2
i=1 Bii ≤ (1 − n )(Tr B) (Cauchy–Schwarz) proves (4).
√
2
For (i), at m = 2, h2 (ρ) = 4ρ(1−ρ)
satisfies the exact Z[ 5][ρ] factorization (m2_golden_ratio_
(1+ρ)2
zsqrt5_exact):
√
√
2 √
(∀ ρ ∈ [0, 1]),
(10 5 − 22)(1 + ρ)2 − 4ρ(1 − ρ)2 = ρ − ( 5 − 2) (2 5 + 2 − 4ρ) ≥ 0
√
√
√
since 2 5 + 2 − 4ρ ≥ 2 5 − 2 > 0 on [0, 1], with equality uniquely at ρ = ρ∗ = 5 − 2 = φ−3 . This
yields (5). To classify the nontrivial equality manifold ([A, B] ̸= 0, hence ∥A∥op > 0 and |I| ≥ 2),
observe that for every unordered pair {i, j} ⊂ I (i ̸= j, so Bii Bjj > 0) with λi ≥ λj ≥ 0, equality
in the sum over all i ̸= j forces equality in every step:
√
√
(λi − λj )2 |Bij |2 ≤ λ2i h2 (λj /λi )Bii Bjj ≤ (10 5 − 22)λ2i Bii Bjj ≤ (10 5 − 22)∥A∥2op Bii Bjj .
P

Thus for every distinct pair i, j ∈ I, max(λi , λj ) = ∥A∥op and min(λi , λj ) = ρ∗ ∥A∥op . In particular,
{λi : i ∈ I} ⊆ {∥A∥op , ρ∗ ∥A∥op }. If |I| ≥ 3, then by the pigeonhole principle√two distinct indices
i, j ∈ I share the same eigenvalue λi = λj , yielding (λi − λj )2 |Bij |2 = 0 < (10 5 − 22)∥A∥2op Bii Bjj
and hence strict inequality. Therefore |I| = 2. Relabeling so I = {1, 2} with λ1 = ∥A∥op and
λ2 = ρ∗ ∥A∥op (and arbitrary 0 ≤ λk ≤ ∥A∥op for k ≥ 3), Cauchy–Schwarz |Bjk |2 ≤ Bjj Bkk = 0
for all k ∈
/ I forces B = B2 ⊕ 0n−2 . Equality in (3) on {1, 2} gives |B12 |2 = η2 (ρ∗ )B11 B22 = η∗ b1 b2
4ρ∗
−1 < 1, and conjugating by diag(1, eiθ , 1, . . . , 1) (which commutes with A)
with η∗ = (1+ρ
2 = φ
√∗ )
makes B12 = η∗ b1 b2 > 0, yielding (6). Conversely, every pair (6) satisfies B ⪰ 0 (since η∗ < 1),
2
S2,1 (A, B) = S2,1 (A2 , B
√2 ) ⊕ 0n−2 ⪰ 0 (with det S2,1 (A2 , B2 ) = 0), and exact equality ∥[A, B]∥F =
2
2(1 − ρ∗ ) η∗ b1 b2 = (10 5 − 22)(2b1 b2 ) (verified in Lean 4: mat2_m2_golden_equality_two_param,
matN_m2_zero_pad_equality). Note that Tr(B2 )2 / det(B2 ) = (b1 /b2 + 2 + b2 /b1 )/(1 − η∗ ) depends
strictly on b1 /b2 + b2 /b1 , so distinct ratios b1 /b2 ≥ 1 are not unitarily conjugate up to scaling.
P
Finally, equality in the second inequality (Tr B)2 − ni=1 Bii2 ≤ (1 − n1 )(Tr B)2 holds iff all n
diagonals B11 = · · · = Bnn are equal (mat2_weaker_bound_forces_equal_diag); combined with
|I| = 2, this forces n = 2 and b1 = b2 .
For (ii), substitute ρ = e−2u/m (u ∈ (0, ∞)). Writing x := u/m > 0 and noting 1 − e−2x =
−x
2xe (sinh x)/x gives the exact identity
m hm (e
2

−2u/m

−2x
m4 e−2u(1−1/m) (1 − e−2u/m )4
4u4
2x 1 − e
=
·
e
) =
(1 − e−2u )2
2x
sinh2 u

!4

.

We control all three regimes uniformly in m ≥ 2:
−2x

• Near u = 0+ : For all u ∈ (0, 1] and m ≥ 2, sinh u ≥ u, x = u/m ≤ 1/2, and 0 < 1−e2x
(since 1 − e−t ≤ t for t ≥ 0), hence m2 hm (e−2u/m ) ≤ 4u2 e2x ≤ 4eu2 .

≤1

• Tail u ≥ 1: For all u ≥ 1 and m ≥ 2, 2(1−1/m) ≥ 1 =⇒ e−2u(1−1/m) ≤ e−u , m4 (1−e−2u/m )4 ≤
16u4 , and (1 − e−2u )−2 ≤ (1 − e−2 )−2 , giving the m-uniform exponential tail bound
m2 hm (e−2u/m ) ≤

16u4 e−u
(1 − e−2 )2

(∀ u ≥ 1, ∀ m ≥ 2).

• Compact core [a, b]: Fix a = 1/4 (where 4ea2 = e/4 < 1) and b = 20 (where 16 · 204 e−20 /(1 −
−2x
e−2 )2 < 1, and u4 e−u decreases for u ≥ 4). On [a, b], x = u/m → 0 uniformly, so e2x ( 1−e2x )4 →
1 uniformly and m2 hm (e−2u/m ) → F (u) := 4u4 / sinh2 u uniformly on [a, b].
5


′

(u)
u−u)
For F (u) = 4u4 / sinh2 u, FF (u)
= 2(2utanh
. Setting γ(u) := 2 tanh u − u, one has γ(0) = 0,
tanh u
2
′
γ (u) = 2 sech u − 1 changes sign once from positive to negative, and γ(u) → −∞, so γ has a
unique positive root u∗ ∈ (0, 2) (as 2 tanh u < 2). Hence F attains its unique global maximum
c∗ = F (u∗ ) > 4.88 > 1 at u∗ ∈ [a, b]. Combining the uniform bounds on (0, a], [a, b], and [b, ∞)
u2∗ /4
yields limm→∞ m2 supρ∈(0,1) hm (ρ) = c∗ . Moreover, tanh u∗ = u∗ /2 implies sinh2 u∗ = 1−u
2 /4 =
∗

u2∗
, so c∗ = 4u2∗ (4 − u2∗ ). Because w 7→ 4w(4 − w) is strictly decreasing for w > 2, exact rational
4−u2∗
Taylor brackets on sinh, cosh at uL = 191500804
(γ(uL ) > 0) and uR = 191500805
(γ(uR ) < 0) certify
108
108
2
2
2
u∗ ∈ (uL , uR ) and 4uR (4 − uR ) < c∗ < 4uL (4 − u2L ), placing c∗ strictly inside [ 4881031
, 4881033
]
106
106

(checked in exact Q in Section 6).
For (iii), since B ∈ S1 (H) ⊂ S2 (H) and A ∈ B(H), the two-sided ideal property [6] ensures
P
P
P
[A, B] ∈ S1 (H) ⊂ S2 (H) with ∥[A, B]∥2HS = i∈I ∥[A, B]ei ∥2 = i,j∈I |⟨ei , [A, B]ej ⟩|2 = i̸=j (λi −
λj )2 |Bij |2 . For every distinct pair i, j ∈ I, compressing the positive operator Sm,1 (A, B) ⪰ 0 to
span{ei , ej } √
gives the exact 2 × 2 PSD minor (3), hence (8) holds for every (i, j) ∈ I 2 with i ̸= j
P
(and with 10 5 − 22 at m = 2). Because all summands are nonnegative and i∈I Bii = Tr B < ∞,
P
P
P
P
Tonelli’s theorem gives i̸=j Bii Bjj = ( i∈I Bii )2 − i∈I Bii2 = (Tr B)2 − i∈I Bii2 ≤ (Tr B)2 < ∞,
and summing (8) termwise yields the Hilbert-space bound.
Corollary 2.2 (Qualitative Commutativity Criterion [3]). Under the hypotheses of Theorem 2.1(iii)
(in particular for finite-dimensional A, B ⪰ 0), Sm,1 (A, B) ⪰ 0 for infinitely many m ≥ 2 if and
only if AB = BA (recovering the pure-point/trace-class and matrix case of Damase–Khare [3]
quantitatively).
Proof. If AB = BA, then Sm,1 (A, B) = mAm−1 B ⪰ 0 for all m. Conversely, letting m → ∞ along
the admissible sequence in Theorem 2.1 forces ∥[A, B]∥HS = 0, hence AB = BA.
Remark 2.3 (Sharpness of (Tr B)2 − i Bii2 vs. (Tr B)2 − Tr(B 2 )). Because Tr(B 2 ) = i Bii2 +
P
P 2
Pn
9
2
2
2
i̸=j |Bij | ≥  i Bii , one cannot replace
i=1 Bii in (4) by Tr(B ). At m = 2, A = diag(1, 10 ),
9
2
and B = 1b 1b with b2 = η2 ( 10
) = 360
361 (so S2,1 (A, B) ⪰ 0 with rank 1), one has ∥[A, B]∥F =
720
6
360
4
2
2
2
2
36100 ≈ 0.01994, whereas 22 −1 ∥A∥op ((Tr B) −Tr(B )) = 2·2(1− 361 ) = 361 ≈ 0.01108 < ∥[A, B]∥F
(remark_tr_B_sq_counterexample in Lean 4).
P

3

P

Sharp Parity Dichotomy for Indefinite Self-Adjoint A = A∗

When A = A∗ is allowed to have negative eigenvalues, decompose the underlying Hilbert space (finitedimensional Cn or separable H with orthonormal eigenbasis {ei }i∈I of A) as H = H+ ⊕ H0 ⊕ H−
according to λi > 0, = 0, < 0, and write A+ := A|H+ ⊕H0 ⪰ 0. The parity of m creates a sharp
quantitative dichotomy with exact asymptotic constants on both sides.
Theorem 3.1 (Single-Even-m H− Collapse vs. Sharp Single-Odd-m Θ( lnmm ) Law). Let A = A∗ ∈
B(H) be bounded self-adjoint with pure-point spectrum (in particular, any n × n Hermitian matrix)
and let B ∈ S1 (H) be positive trace-class (B ⪰ 0).
(i) (Single-even-m H− annihilation and compression) If S2k,1 (A, B) ⪰ 0 for a single even integer
m = 2k ≥ 2, then B|H− = 0 (and B vanishes on all cross-terms involving H− ), S2k,1 (A+ , B+ )
is the exact principal compression of S2k,1 (A, B) to H+ ⊕ H0 (where B+ := B|H+ ⊕H0 ⪰ 0),
and consequently
X
6
2
2
≤
∥A
∥
(Tr
B)
−
Bii2 ,
+
op
m2 − 1
i∈I
!

∥[A, B]∥2HS

√
with the sharp constant 10 5 − 22 at m = 2.

6


(ii) (Universal sharp single-odd-m upper bound) If Sm,1 (A, B) ⪰ 0 for a single odd integer
m = 2k + 1 ≥ 3, then [A2 , B] ∈ S2 (H) satisfies
X
16 (ln(2m))2
≤
∥A∥4op (Tr B)2 −
Bii2 ,
2
(m − 1)
i∈I
!

2

∥[A , B]∥2HS

(9)

with an extra factor (1 − n1 ) on (Tr B)2 when dim H = n < ∞.
(iii) (Matching single-odd-m lower-bound witness family and exact constant 16) For every odd
m = 2k + 1 ≥ 3 and r ∈ (0, 1), setting A = diag(1, −r) and rank-1 B = 11 11 ,
Sm,1 (A, B) ≻ 0

m r(m−1)/2 (1 + r) > 1 + rm .

⇐⇒

(10)

Taking rm (c) := 1 − c lnmm for any fixed c ∈ (0, 2) yields Sm,1 (A, B) ≻ 0 strictly for all
sufficiently large odd m—and for every odd m ≥ 3 when c = 1—while

∥[A2 , B]∥2F
4c2 (ln m)2
2 2
=
(1
−
r
(c)
)
=
1 + o(1) .

P
m
2
2
2
4
2
m
∥A∥op (Tr B) − i=1 Bii

Combining (ii) and (iii) (letting c ↑ 2) determines the exact sharp odd-m asymptotic constant:
m2
(ln m)2
m odd

lim
m→∞

sup

A=A∗ , B⪰0
Sm,1 (A,B)⪰0, ∥A∥op ≤1

∥[A2 , B]∥2HS
P
= 16.
(Tr B)2 − i Bii2

(11)

Proof. For (i), let ei ∈ H− be an eigenbasis vector of A with λi < 0. Because 2k − 1 is odd,
2kλ2k−1
< 0, while Bii = ⟨ei , Bei ⟩ ≥ 0, so
i
0 ≤ ⟨ei , S2k,1 (A, B)ei ⟩ = 2k λi2k−1 Bii ≤ 0
forces Bii = 0. Since B ⪰ 0, Cauchy–Schwarz |Bij |2 ≤ Bii Bjj = 0 forces Bij = Bji = 0 for
every j ∈ I (certified on n × n matrices in Lean 4: matN_single_even_m_kills_neg_eigenspace).
Hence B vanishes on H− and leaves H+ ⊕ H0 invariant (B = B+ ⊕ 0H− ). Because H+ ⊕ H0
reduces A, every word Ar BA2k−1−r vanishes on H− and acts on H+ ⊕ H0 as Ar+ B+ A2k−1−r
, so
+
S2k,1 (A+ , B+ ) is the exact principal compression of S2k,1 (A, B) to H+ ⊕H0 (S1_mat_compression_
when_Hneg_zero). Thus S2k,1 (A+ , B+ ) ⪰ 0, and Theorem 2.1 applies directly to (A+ , B+ ).
For (ii), let m = 2k + 1 ≥ 3 be odd. Since m − 1 = 2k is even, the diagonal entries
(Sm,1 (A, B))ii = mλm−1
Bii ≥ 0 for all λi ∈ R. Consider any ordered pair (i, j) ∈ I 2 with λ2i =
̸ λ2j ;
i
by symmetry assume |λi | > |λj | ≥ 0.
• Case λj = 0: Since m − 1 ≥ 2, (Sm,1 )jj = 0 and (Sm,1 )ij = λm−1
Bij . The 2 × 2 minor of
i
2 ≤ 0, forcing B = 0.
Sm,1 (A, B) ⪰ 0 gives λ2m−2
|B
|
ij
ij
i
• Case λi λj > 0 (same sign): Putting ρ := λj /λi ∈ (0, 1), the 2 × 2 minor (3) coincides with the
PSD case of Theorem 2.1, so (λi − λj )2 |Bij |2 ≤ m26−1 λ2i Bii Bjj . Since |λi + λj | = |λi |(1 + ρ) <
2|λi |, multiplying yields
(λ2i − λ2j )2 |Bij |2 ≤

24
16(ln(2m))2 4
4
λ
B
B
<
λi Bii Bjj ,
ii
jj
i
m2 − 1
(m − 1)2

1
3/2 < 6 ≤
where the final inequality holds for every m ≥ 3 because m21−1 < (m−1)
2 and e

2m =⇒ ln(2m) > 32 =⇒ 16(ln(2m))2 > 36 > 24.

7


• Case λi λj < 0 (opposite sign): Set r := −λj /λi ∈ (0, 1). Because m is odd, (−r)m = −rm and
1+rm
(−r)m−1 = rm−1 , so ψm (λi , λj ) = λm−1
i
1+r . The 2 × 2 minor (3) of Sm,1 (A, B) ⪰ 0 gives
|Bij |2 ≤

m2 rm−1 (1 + r)2
Bii Bjj < 4m2 rm−1 Bii Bjj
(1 + rm )2

(as 1 + r < 2 and 1 + rm > 1), while B ⪰ 0 simultaneously gives |Bij |2 ≤ Bii Bjj . Set
2u
u := −(m − 1) ln r > 0, so r = e−u/(m−1) , rm−1 = e−u , and 1 − r2 = 1 − e−2u/(m−1) ≤ m−1
−t
2
(using 1 − e ≤ t). Combining both bounds on |Bij | ,
(λ2i − λ2j )2 |Bij |2 = λ4i (1 − r2 )2 |Bij |2 ≤ λ4i


4u2
min 1, 4m2 e−u Bii Bjj .
2
(m − 1)

Put u0 := 2 ln(2m). Since m ≥ 3, 2m ≥ 6 > e, so u0 > 2. If 0 < u ≤ u0 , then
u2 min(1, 4m2 e−u ) ≤ u20 = 4(ln(2m))2 . If u > u0 , then since u 7→ u2 e−u has derivative
u(2 − u)e−u < 0 on (2, ∞), we have 4m2 u2 e−u < 4m2 u20 e−u0 = u20 = 4(ln(2m))2 . In both
2
subcases, (λ2i − λ2j )2 |Bij |2 ≤ 16(ln(2m))
λ4i Bii Bjj .
2
(m−1)
Noting that (λ2i − λ2j )2 = 0 whenever λ2i = λ2j , summing over all i =
̸ j in I via Tonelli’s theorem
and using |λi | ≤ ∥A∥op yields (9).

For (iii), with A = diag(1, −r) and B = 11 11 at odd m = 2k + 1, (2) gives


Sm,1 (A, B) = 



1 + rm
1+r 
,


m
1 + rm
1+r

mrm−1



whose diagonals are strictly positive, so Sylvester’s criterion yields (10). For any fixed c ∈ (0, 2)
and rm (c) = 1 − c lnmm (large odd m), rm (c)(m−1)/2 = m−c/2 (1 + o(1)), hence mrm (c)(m−1)/2 (1 +
rm (c)) = 2m1−c/2 (1 + o(1)) → ∞ > 1 = lim(1 + rm (c)m ), giving Sm,1 (A, B) ≻ 0 strictly while
2
P
m)2
(1 − rm (c)2 )2 = 4c (ln
(1 + o(1)). Because ∥A∥op = 1 and (Tr B)2 − 2i=1 Bii2 = 4 − 2 = 2, the
m2
2 2

normalized commutator squared is 2(1−rm2 (c) ) = (1 − rm (c)2 )2 . Taking lim inf m→∞ and then c ↑ 2
gives ≥ 16, while (9) gives lim sup ≤ 16, proving (11).
Finally, to prove explicitly that c = 1 satisfies (10) for every odd m ≥ 3, define y(x) :=
ln x
(x−1)/2 (2 − y(x)) for real x ≥ 3. Since x ≥ 3 > e, we have
x ∈ (0, 1/e] and G(x) := x(1 − y(x))
′
−y (x)
y
−y ′ (x) = ln xx−1
> 0, so 2−y(x)
> 0. Using the elementary inequality ln(1 − y) > − 1−y
(y ∈ (0, 1),
2
R
y
y
t
as ln(1 − y) + 1−y = 0 (1−t)2 dt > 0), the log-derivative satisfies
G′ (x)
1 1
x − 1 −y ′ (x) −y ′ (x)
(2x − 2 ln x) − x ln x + (x − 1)(ln x − 1)
=
+ ln(1 − y) +
+
>
.
G(x)
x 2
2 1−y
2−y
2x2 (1 − y)
By exact algebraic cancellation (odd_m_monotonicity_cancel in Lean 4), the numerator simplifies
identically to h(x) := x − 3 ln x + 1. Since h′ (x) = 1 − x3 ≥ 0 for x ≥ 3 and h(3) = 4 − ln 27 > 0 (as
e4 > 27), we have G′ (x) > 0 for all x ≥ 3. Thus G(x) is strictly increasing on [3, ∞). At x = 3, since
11
49
931
m
e11/10 > 3 gives ln 3 < 10
, we have G(3) = 3(1 − ln33 )(2 − ln33 ) > 3 · 19
30 · 30 = 300 > 3 > 2 > 1 + rm ,
m for every odd m ≥ 3.
proving G(m) > 1 + rm
Corollary 3.2 (Qualitative Indefinite Commutativity Criteria [3]). Under the hypotheses of
Theorem 3.1, if Sm,1 (A, B) ⪰ 0 for infinitely many m ≥ 2, then A2 B = BA2 ; if S2k,1 (A, B) ⪰ 0 for
infinitely many even 2k ≥ 2, then AB = BA and B|H− = 0 (recovering the pure-point/trace-class
and matrix cases of Damase–Khare [3] quantitatively).

8


Table 1: Explicit rational indefinite odd-m witnesses A = diag(1, −r), B = 11T (∥A∥op = 1,
P
(Tr B)2 − Bii2 = 2) with Sm,1 (A, B) ≻ 0 strictly, comparing the normalized squared commutator
∥[A2 ,B]∥2

Nm := ∥A∥4 ((Tr B)2 −FP B 2 ) = (1 − r2 )2 (reduced exact fractions) against the PSD [A, B] scale
op

ii

16(ln(2m))2
6
, the PSD [A2 , B] ceiling m24
2 −1 , and the sharp odd-m upper bound UBm :=
m2 −1
(m−1)2

of

Theorem 3.1(ii).

4

Odd m

r

Normalized Nm = (1 − r2 )2

PSD m26−1

Nm
6/(m2 −1)

Nm
24/(m2 −1)

Nm
UBm

5
11
21
51
101
501

2/5
7/10
4/5
9/10
19/20
49/50

441/625 = 0.7056
2601/10000 = 0.2601
81/625 = 0.1296
361/10000 = 0.0361
1521/160000 ≈ 0.00951
9801/6250000 ≈ 0.00157

1/4
1/20
3/220
3/1300
1/1700
3/125500

2.82×
5.20×
9.50×
15.64×
16.16×
65.60×

0.71×
1.30×
2.38×
3.91×
4.04×
16.40×

0.133
0.170
0.232
0.264
0.211
0.513

Exact Phase-Boundary Monotonicity and Constructive Threshold Flips

For 2 × 2 PSD matrices A = diag(1, ρ) (ρ ∈ (0, 1)) and B =
[0, 1]), (3) yields
Sm,1 (A, B) ⪰ 0

⇐⇒

η ≤ ηm (ρ) :=

b1 b12 
(b1 , b2 > 0, η := |b12 |2 /(b1 b2 ) ∈
b12 b2

m2 ρm−1 (1 − ρ)2
.
(1 − ρm )2

We prove that the sequence {ηm (ρ)}m≥1 is strictly decreasing for every ρ ∈ (0, 1) via an exact
positive-integer polynomial factorization, sharpening the finite-m non-commutativity phenomenon
of [3] into constructive single-step flips at every threshold M ≥ 1.
Theorem 4.1 (Positive-Coefficient Factorization and Strict Phase-Boundary Monotonicity). For
every integer m ≥ 1, the polynomial identity
m

m
X

t2j − (m + 1)

j=0

m−1
X

t2j+1 = (1 − t)2

j=0

2m−2
X

cm,k tk

(12)

k=0

holds identically in Z[t] with explicit nonnegative integer coefficients
cm,2r = (r + 1)(m − r) > 0
cm,2r+1 = (r + 1)(m − 1 − r) ≥ 0

(0 ≤ r ≤ m − 1),
(0 ≤ r ≤ m − 2).

Consequently, for every ρ ∈ (0, 1),
1 = η1 (ρ) > η2 (ρ) > · · · > ηM (ρ) > ηM +1 (ρ) > · · · −→ 0.
In particular, for every integer M ≥ 1 and every ρ ∈ (0, 1), choosing any η ∈ (ηM +1 (ρ), ηM (ρ))
produces an explicit non-commuting 2 × 2 PSD pair (A, B) with Sm,1 (A, B) ≻ 0 for all 1 ≤ m ≤ M
and det Sm,1 (A, B) < 0 for all m ≥ M + 1.
Proof. Extend cm,k := 0 for k < 0 and k > 2m − 2 (noting that the closed formulas vanish
P
k
identically at k ∈ {−2, −1, 2m − 1, 2m}). The coefficient of tk in (1 − t)2 2m−2
k=0 cm,k t is the second
difference cm,k − 2cm,k−1 + cm,k−2 . For even k = 2r (0 ≤ r ≤ m),
(r + 1)(m − r) − 2r(m − r) + r(m − r + 1) = m,
and for odd k = 2r + 1 (0 ≤ r ≤ m − 1),
(r + 1)(m − 1 − r) − 2(r + 1)(m − r) + r(m − r) = −(m + 1),
9


both certified for all m, r in Lean 4 (phase_monotonicity_second_diff_even, phase_mono
√
tonicity_second_diff_odd, and phase_monotonicity_coeffs_pos). Setting t := ρ ∈ (0, 1),
the inequality ηm (ρ) > ηm+1 (ρ) is equivalent to
m+1

m

Pm−1 2j >
−(m−1)
j=0 t

t

Pm
−m

t

2j
j=0 t

⇐⇒ m

m
X

t2j − (m + 1)

j=0

m−1
X

t2j+1 > 0,

j=0

which holds strictly for every t ∈ (0, 1) by (12).

5

Higher-Order l = 2: General 2 × 2 Decomposition, All-m Rank-1
Negativity, and Single-m Commutator Stability

We now analyze the second Hurwitz product Sm,2 (A, B) := i+j+k=m−2 Ai BAj BAk on arbitrary
2 × 2 PSD Hermitian matrices A, B ⪰ 0 (without restricting to equal diagonals or rank 1). Not only
does the rank-1 negativity of det Sm,2 extend to every non-commuting rank-1 2 × 2 PSD matrix
B = vv ∗ through a canonical three-term positive polynomial decomposition Dm = Am + Bm + Ãm ,
this decomposition also yields an unconditional single-m O(1/m) commutator stability bound for
Sm,2 (A, B) ⪰ 0.
P

Theorem 5.1 (General 2 × 2 Sm,2 Closed Form, Canonical Am + Bm + Ãm Factorization, and
Single-m Stability). Let A = diag(λ1 , λ2 ) ⪰ 0 (λ1 ≥ λ2 ≥ 0, ρ := λ2 /λ1 when λ1 > 0) and B =

b1 b12 
2 = ηb b ). For m ≥ 2, set M := m , P (ρ) := Pm−2 (m − 1 − j)ρj ,
0
(b
,
b
≥
0,
|b
|
⪰
1
2
12
1
2
m
j=0
2
b
b
12

2

and Qm (ρ) :=

j
m−2 P (ρ−1 ).
m
j=0 (j + 1)ρ = ρ

Pm−2

(i) (Exact general-2 × 2 closed form) For λ1 = 1 and every m ≥ 2,
Sm,2 (A, B) =

M b21 + |b12 |2 Pm (ρ)

b12 b1 Pm (ρ) + b2 Qm (ρ)

!

b12 b1 Pm (ρ) + b2 Qm (ρ)


.

M b22 ρm−2 + |b12 |2 Qm (ρ)

(13)

(ii) (Canonical positive-coefficient decomposition and general rank-1 negativity) For every integer
P
k
m ≥ 3, there exist explicit positive-integer polynomials Am (ρ) = 2m−6
k=0 am,k ρ , Ãm (ρ) :=
P
2m−6
ρ2m−6 Am (ρ−1 ), and palindromic Bm (ρ) = k=0 bm,k ρk such that
Pm (ρ)2 − M Qm (ρ) = (1 − ρ)2 Am (ρ),

Pm (ρ)Qm (ρ) − M 2 ρm−2 = (1 − ρ)2 Bm (ρ), (14)

with am,k , bm,k ∈ Z>0 given for 0 ≤ k ≤ m − 3 by
(k + 1)(k + 2)(k + 3) k 2 − 10km + 9k + 10m2 − 30m + 20
am,k =
,
120
(k + 1)(k + 2)(k + 3)(k + 4)(5m − 5 − k)
bm,k =
,
120


(15)
(16)

and for m − 3 ≤ k ≤ 2m − 6 (setting r := (2m − 6) − k ∈ {0, . . . , m − 3}) by am,k = r+5
5
P
k
and palindromic reflection bm,k = bm,r . Their sum Dm := Am + Bm + Ãm = 2m−6
k=0 dm,k ρ is
palindromic with coefficients, for 0 ≤ k ≤ m − 3,


(k + 1)(k + 2)(k + 3) k 2 − 5km + 9k + 10m2 − 10m + 20
dm,k =
120


∈ Z>0 ,

(17)

and dm,2m−6−k = dm,k for m − 3 ≤ k ≤ 2m − 6. Consequently, for every m ≥ 3, every
λ1 > λ2 ≥ 0, and every rank-1 PSD B with b1 , b2 > 0 (η = 1, w := b1 /b2 > 0),


− det Sm,2 (A, B) = λ2m−4
b21 b22 (1 − ρ)2 w Am (ρ) + Bm (ρ) + w−1 Ãm (ρ)
1
10

> 0.

(18)


(iii) (Unconditional 2×2 single-m l = 2 commutator stability) If A, B ⪰ 0 are 2×2 PSD Hermitian
matrices and Sm,2 (A, B) ⪰ 0 for a single integer m ≥ 3, then
18

√ 2 ∥A∥op (Tr B) − (b1 + b2 )
(m − 2)(m + 1) + 3 2

18
≤
∥A∥2op (Tr B)2 − (b21 + b22 ) ,
(m − 2)(m + 1)

∥[A, B]∥2F ≤

2

2

2

2 

p

(19)

with strict inequality in the second bound whenever A ̸= 0 and b1 , b2 > 0. Moreover, for every
m ≥ 3, ρ ∈ (0, 1), and w = b1 /b2 > 0, the strictly convex quadratic η 7→ det Sm,2 (diag(1, ρ), B)
has a unique root ηm,2 (ρ, w) ∈ (0, 1) characterizing Sm,2 (A, B) ⪰ 0 ⇐⇒ η ≤ ηm,2 (ρ, w).
Proof. For (i), computing Ai BAj BAk entrywise for i + j + k = m − 2 (with A = diag(1, ρ)):
the (1, 1) entry is b21 + |b12 |2 ρj , summing over i + k = m − 2 − j to M b21 + |b12 |2 Pm (ρ); the
(2, 2) entry is b22 ρm−2 + |b12 |2 ρm−2−j , summing to M b22 ρm−2 + |b12 |2 Qm (ρ); and the (1, 2) entry is
b12 (b1 ρk + b2 ρj+k ), summing to b12 (b1 Pm (ρ) + b2 Qm (ρ)) (inductively verified on 2 × 2 matrices for
all m ≥ 2 in Lean 4: S2_mat2_diag_closed_form).
For (ii), we verify both polynomial factorizations in (14) via exact second differences.
• For Bm : Both Pm Qm − M 2 ρm−2 and (1 − ρ)2 Bm (ρ) are palindromic of degree 2m − 4, so it
suffices to match coefficients of ρk for 0 ≤ k ≤ m − 2. For 0 ≤ k ≤ m − 3, [ρk ](Pm Qm ) =
Pk
1
a=0 (m − 1 − a)(k − a + 1) = 6 (k + 1)(k + 2)(3m − 3 − k) ∈ Z. Extending bm,k to k ∈ {−1, −2}
gives bm,−1 = bm,−2 = 0, and the interior second difference bm,k −2bm,k−1 +bm,k−2 = [ρk ](Pm Qm )
holds identically (l2_Bm_interior_second_diff). At the central peak k = m − 2, palindromy
gives 2bm,m−4 − 2bm,m−3 = 16 (m − 1)m(2m − 1) − M 2 = [ρm−2 ](Pm Qm − M 2 ρm−2 ) (l2_Bm_
peak_second_diff). Integrality bm,k ∈ Z follows inductively from bm,−1 = bm,−2 = 0 and
[ρk ](Pm Qm ) ∈ Z; strict positivity bm,k > 0 is immediate from 5m − 5 − k ≥ 4m − 2 ≥ 10 > 0
for 0 ≤ k ≤ m − 3 (l2_Bm_coeff_pos).
k
2 − MQ ) =
• For Am : For 0 ≤ k ≤ m − 2, the integer polynomial convolution [ρk ](Pm
m
a=0 (m −
1
2
2
1 − a)(m − 1 − k + a) − M (k + 1) = 6 (k + 1)(k − 6km + 5k + 3m − 9m + 6) ∈ Z. For
2 − M Q ) (l2_Am_
0 ≤ k ≤ m − 3, am,−1 = am,−2 = 0 and am,k − 2am,k−1 + am,k−2 = [ρk ](Pm
m
interior_second_diff). At the splice k = m − 3, am,m−3 = m+2
,
matching
the
upper-tail
5
r+5
m+1
m+2
formula am,2m−6−r = 5 identically; at k = m − 2, 5 − 2 5 + am,m−4 = − 13 m(m −
2 − M Q ) (l2_Am_splice_and_peak). Finally, for m − 1 ≤ k ≤ 2m − 4
1)(m − 2) = [ρm−2 ](Pm
m
2 =
(setting r = 2m − 4 − k ∈ {0,
. . . , m− 3}), M
Qm has
zero coefficient while [ρ2m−4−r ]Pm
Pr
r+3
r+5
r+4
r+3
= 5 − 2 5 + 5 (standard Pascal second difference, with
a=0 (a + 1)(r − a + 1) =
3
n
=
0
for
n
<
5).
Integrality
a
m,k ∈ Z follows inductively from am,−1 = am,−2 = 0 and integer
5
polynomial convolution; strict positivity for 0 ≤ k ≤ m − 3 follows by writing m = k + 3 + s
(s ≥ 0), which transforms the quadratic factor into k 2 + 9k + 20 + 10s(k + 3) + 10s2 ≥ 20 > 0
(l2_Am_coeff_pos), while for m − 3 ≤ k ≤ 2m − 6, r+5
≥ 1.
5

P

Adding am,k + bm,k + k+5
= dm,k for 0 ≤ k ≤ m − 3 (l2_palindromic_decomp_exact) yields (17)
5
(with independent SOS positivity 4(k 2 − 5km + 9k + 10m2 − 10m + 20) = (2k − 5m)2 + 15(m −
2)2 + 20m + 36k + 20 ≥ 20 in Lean 4: l2_palindromic_coeff_sos_pos). By (13), for λ1 > 0 and
b1 , b2 > 0 (putting w := b1 /b2 > 0 and using Q2m − M ρm−2 Pm = (1 − ρ)2 Ãm by ρ 7→ ρ−1 ),


det Sm,2 (A, B)
= M 2 ρm−2 − η(2 − η)Pm (ρ)Qm (ρ)
2 b2
λ2m−4
b
1
1 2
− η(1 − ρ) w Am (ρ) + w
2

−1

(20)

Ãm (ρ) .


Setting η = 1 and substituting Pm Qm − M 2 ρm−2 = (1 − ρ)2 Bm (ρ) gives
(18), which is strictly
m−1
positive for all m ≥ 3, ρ ∈ [0, 1), and w > 0 (at ρ = 0, am,0 = 2 > 0, bm,0 = m − 1 > 0,
ãm,0 = 1 > 0).
11


Table 2: Canonical positive-integer polynomial decomposition Dm (ρ) = Am (ρ) + Bm (ρ) + Ãm (ρ)
for m = 3, . . . , 6 (Theorem 5.1(ii)), verified identically against direct m
2 -word 2 × 2 matrix sums
with unequal diagonals (b1 = 2, b2 = 5) in verify_strong_bmv_stability_sharp.py.
m

Am (ρ) coefficients

Palindromic Bm (ρ) coefficients

Palindromic Dm (ρ) coefficients

3
4
5
6

[1]
[3, 6, 1]
[6, 16, 21, 6, 1]
[10, 30, 51, 56, 21, 6, 1]

[2]
[3, 14, 3]
[4, 19, 54, 19, 4]
[5, 24, 69, 154, 69, 24, 5]

[4]
[7, 26, 7]
[11, 41, 96, 41, 11]
[16, 60, 141, 266, 141, 60, 16]

For (iii), if λ1 = λ2 , b1 = 0, or b2 = 0, then [A, B] = 0 and (19) is trivial. Assume λ1 > λ2 ≥ 0
and b1 , b2 > 0, and scale λ1 = 1 (ρ = λ2 /λ1 ∈ [0, 1)). If ρ = 0, then (20) at m ≥ 3 reads
0 ≤ −η(2 − η)(m − 1) − η(wam,0 + w−1 ) ≤ 0, forcing η = 0 and hence [A, B] = 0. For ρ ∈ (0, 1),
because Am (ρ) > 0, Ãm (ρ) > 0, and 2 − η ≥ 1 for η ∈ [0, 1], the hypothesis det Sm,2 (A, B) ≥ 0
in (20) implies
M 2 ρm−2
0 ≤ M 2 ρm−2 − ηPm (ρ)Qm (ρ) =⇒ η ≤
.
Pm (ρ)Qm (ρ)
2

> 0. Using ρd + ρ−d = 2 + (ρd/2 − ρ−d/2 )2 ≥ 2 + d2 y for every
Now write y := ρ + ρ−1 − 2 = (1−ρ)
ρ
integer d ≥ 1, we expand
ρ−(m−2) Pm (ρ)Qm (ρ) =

m−2
X m−2
X

(m − 1 − i)(m − 1 − j)ρj−i

i=0 j=0

≥

m−2
X

(m − 1 − i)2 +

i=0
2

X

(m − 1 − i)(m − 1 − j) 2 + (j − i)2 y


0≤i<j≤m−2

= M + Cm y,
where Cm := 12

2
2
2
i,j=0 (m − 1 − i)(m − 1 − j)(j − i) = S0 S2 − S1 is M times the variance of the
Pm−2
triangular weights m − 1 − i (Sr := i=0 (m − 1 − i)ir ). Exact summation gives S0 = M = m(m−1)
,
2
m(m−1)(m−2)
m(m−1)2 (m−2)
(m−2)(m+1)
2
S1 =
, and S2 =
, whence Cm =
M (inductively verified
6
12
18
for all m ≥ 1 in Lean 4: l2_triangular_variance_all_m). Put K := (m−2)(m+1)
> 0. Then
18
1
1
2
η ≤ 1+Ky . Moreover, ρ(1 + y) = ρ + (1 − ρ) = 1 − ρ(1 − ρ) < 1 implies ρ < 1+y
, and
√
√
2
2
(1 + y)(1 + Ky) − ( K + 1) y = (1 − K y) ≥ 0 (l2_stability_amgm_denom). Therefore

Pm−2

ρy
y
1
<
≤ √
1 + Ky
(1 + y)(1 + Ky)
( K + 1)2
18
18
= p
.
√ 2 <
(m
−
2)(m
+ 1)
(m − 2)(m + 1) + 3 2

(1 − ρ)2 η ≤

Multiplying by 2λ21 b1 b2 = ∥A∥2op ((Tr B)2 − (b21 + b22 )) yields (19), with strict inequality in the
18
18
√
second bound whenever λ1 > 0 and b1 , b2 > 0 (since 0 < √
< (m−2)(m+1)
).
2
( (m−2)(m+1)+3 2)
2m−4 2 2
Finally, by (20), η 7→ det Sm,2 (diag(1, ρ), B)/(λ1
b1 b2 ) is strictly convex in η (leading coefficient
Pm Qm > 0), positive at η = 0 (M 2 ρm−2 > 0), and strictly negative at η = 1 by (18), so it possesses

a unique root ηm,2 (ρ, w) ∈ (0, 1) with Sm,2 (A, B) ⪰ 0 ⇐⇒ 0 ≤ η ≤ ηm,2 (ρ, w).

6

Machine Verification in Lean 4.36.0 and Exact Python

We separate clearly what is formally verified in standalone Lean 4.36.0 from the real-analytic steps
(uniform limits, logarithms, and separable Hilbert-space Tonelli arguments) proved in Sections 2–3:
12


Table 3: Summary of the 30 audited theorems in standalone zero-import lean/StrongBMV
StabilitySharp.lean (Lean 4.36.0, -DwarningAsError=true, exit 0, 0 sorry, 0 warnings, 0
Classical.choice; verbatim audit in data/lean_axioms_audit.txt).
Theorem Group
(Count)

Formalized Matrix & Algebraic Content

Axiom Footprint

Sec. 1: Single-m PSD &
m = 2 Manifold (10)

S1_mat2 word-sum entries, 2 × 2 commutator norm,
√
sum-of-squares, Chebyshev & AM–GM bounds, Z[ 5]
factorization, 2-parameter equality family, n ≥ 3
zero-padding equality, weaker-bound equal-diagonal
rigidity, Remark 2.3
n × n single-even-m H− & cross-term annihilation,
Sm,1 (A, B) = Sm,1 (A+ , B) compression, odd-m
log-derivative cancellation, Table 1 witnesses
(m = 5, 11, 21)
Even/odd
identities for
P second-difference
(1 − t)2
cm,k tk , strict positivity cm,2r ≥ 1
Inductive all-m ≥ 2 S2_mat2 word-sum closed form
(general b1 , b2 , b12 ), Dm = Am + Bm + Ãm ,
am,k , bm,k , dm,k positivity & interior/peak/splice second
differences, triangular variance 72(S0 S2 − S12 ), AM–GM
stability denominator

propext,
Quot.sound; 0 axioms
(Rem. 2.3)

Sec. 2: Indefinite
Dichotomy (4)

Sec. 3: Phase
Monotonicity (3)
Sec. 4: Higher-Order
l = 2 (13)

propext,
Quot.sound; propext
(comp.); 0 axioms
(cert)
propext, Quot.sound
propext, Quot.sound

(1) Standalone zero-import Lean 4.36.0 kernel (lean/StrongBMVStabilitySharp.lean,
toolchain leanprover/lean4:v4.36.0): defines concrete 2 × 2 (Mat2) and n × n (Mat n)
matrices,
matrix powers, exact Hurwitz word sums Sm,1 and Sm,2 , commutators, and exact
√
Z[ 5] arithmetic. It compiles with exit code 0 under lean with -DwarningAsError=true,
yielding 30 audited theorems, zero sorry, zero warnings, zero custom axioms, and zero
Classical.choice (verbatim axiom audit in data/lean_axioms_audit.txt; summary in
Table 3).
(2) AST-audited pure-stdlib exact-Z/Q Python verifier (verify_strong_bmv_stability_
sharp.py under src/ and test_strong_bmv_stability_sharp.py under tests/, 6/6 sideeffect-free pytest -W error pass, AST audit float_consts=0, float_calls=0, div_ops=0):
verifies (i) sum-of-squares (m = 1..30), 72 rational Chebyshev/AM–GM pairs, the complete
two-parameter equality family across 4 (b1 , b2 ) pairs (confirming strict inequality in the weaker
bound for b1 =
̸ b2 ), n = 4 zero-padded equality, Remark 2.3, a 3 × 3 PSD m = 4 Sylvester
check, and exact rational Taylor certification c∗ ∈ [ 4881031
, 4881033
]; (ii) analytical constant
106
106
11/10
4
3/2
certificates (e
> 3, e > 27, e
< 6), 3 × 3 even-m compression, and all 6 normalized
odd-m witnesses in Table 1 with strict compliance below UBm ; (iii) exact phase-monotonicity

factorization (m = 1..15) and single-step flips (M = 1..12); and (iv) direct m
2 -word 2 × 2
matrix sums with unequal diagonals (b1 = 2, b2 = 5, m = 2..7), exact Am , Bm , Dm polynomial
factorizations and triangular variances (m = 3..15), and 72 rational l = 2 stability checks
(m = 3..10). The sealed report is stored in data/verification_report.json (SHA-256
120c1d91fbbeebc9...).

7

Open Frontiers

Three concrete quantitative problems remain open:
(i) Dimension-free n ≥ 3 stability for higher orders 2 ≤ l ≤ m − 1: Theorem 5.1(iii) establishes
an explicit O(1/m) single-m commutator bound from Sm,2 (A, B) ⪰ 0 for all 2 × 2 PSD
matrices. For n ≥ 3 and l ≥ 2, the (i, j) entry of Sm,l (A, B) couples off-diagonal entries
through intermediate indices k ∈
/ {i, j} and does not reduce directly to 2 × 2 principal minors.
Establishing an explicit dimension-free commutator bound ∥[A, B]∥2F ≤ Cm,l ∥A∥2op (Tr B)2
13


from Sm,l (A, B) ⪰ 0 for n ≥ 3 and general 2 ≤ l ≤ m − 1 remains open (at l = m,
Sm,m (A, B) = B m ⪰ 0 holds unconditionally without constraining [A, B]).
(ii) Exact asymptotic l = 2 stability constant: Determining the exact limit
c∗,2 := lim m2
m→∞

sup

(1 − ρ)2 ηm,2 (ρ, w)

ρ∈(0,1), w>0

(strictly below our closed-form ceiling 18; on the equal-diagonal slice w = 1, m2 supρ (1 −
ρ)2 ηm,2 (ρ, 1) approaches roughly 2.6 for large m) and sharp finite-m ceilings for m ≥ 3 at
l = 1 remain open.
(iii) Continuous-spectrum Hilbert-space extension: Extending Theorems 2.1(iii) and 3.1 from
bounded self-adjoint operators with pure-point spectrum to arbitrary bounded self-adjoint
operators A ∈ B(H) via spectral-measure double operator integrals is a natural analytic
continuation.

References
[1] Daniel Bessis, Pierre Moussa, and Matteo Villani. Monotonic converging variational approximations to the functional integrals in quantum statistical mechanics. Journal of Mathematical
Physics, 16(11):2318–2325, 1975.
[2] Rajendra Bhatia. Matrix Analysis, volume 169 of Graduate Texts in Mathematics. SpringerVerlag, New York, 1997.
[3] Sujit Sakharam Damase and Apoorva Khare. Strong Bessis–Moussa–Villani property, commutation of operators, and applications. arXiv preprint arXiv:2611.37945, 2026. With an
Appendix by Vamsi P. Pingali, 27 November 2026.
[4] Christopher J. Hillar and Charles R. Johnson. Eigenvalues of words in two positive definite
letters. SIAM Journal on Matrix Analysis and Applications, 23(4):916–928, 2002.
[5] Elliott H. Lieb and Robert Seiringer. Equivalent forms of the Bessis–Moussa–Villani conjecture.
Journal of Statistical Physics, 115(1–2):185–190, 2004.
[6] Barry Simon. Trace Ideals and Their Applications, volume 120 of Mathematical Surveys and
Monographs. American Mathematical Society, Providence, RI, 2nd edition, 2005.
[7] Herbert R. Stahl. Proof of the BMV conjecture. Acta Mathematica, 211(2):255–290, 2013.

14

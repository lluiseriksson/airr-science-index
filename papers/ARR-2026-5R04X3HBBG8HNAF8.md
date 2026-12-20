# Smith Normal Form Arithmetic of Exterior Quantum Fourier Transforms, Asymptotic 1/(2e) Design Optimality, Universal Dyson Beta-Trichotomy, and Quaternionic Flat-Minor Ceilings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5R04X3HBBG8HNAF8/](https://airr.science/papers/ARR-2026-5R04X3HBBG8HNAF8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5R04X3HBBG8HNAF8/ARR-2026-5R04X3HBBG8HNAF8-v1.pdf](https://airr.science/papers/ARR-2026-5R04X3HBBG8HNAF8/ARR-2026-5R04X3HBBG8HNAF8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5R04X3HBBG8HNAF8` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Linear Algebra, Combinatorics
- **Keywords:** Quantum Fourier Transform, Smith Normal Form, exterior powers, Euler generating function, Dyson beta-trichotomy, quaternionic Grassmannian, Pfaffian Cauchy-Binet, Dieudonne determinant, spherical 2-design, Naimark complement, non-PPT entanglement, John-Barthe whitening
- **AIRR-RATING-1.4 Screening:** 6.33/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265r04x3hbbg8hnaf8.v1](https://n2t.net/ark:/77985/a1arr20265r04x3hbbg8hnaf8.v1)

## How to Cite

> Lluis Eriksson (2026). Smith Normal Form Arithmetic of Exterior Quantum Fourier Transforms, Asymptotic 1/(2e) Design Optimality, Universal Dyson Beta-Trichotomy, and Quaternionic Flat-Minor Ceilings. AIRR.SCIENCE, ARR-2026-5R04X3HBBG8HNAF8 (v1). https://airr.science/papers/ARR-2026-5R04X3HBBG8HNAF8/

```bibtex
@article{arr_2026_5r04x3hbbg8hnaf8,
  author  = {Lluis Eriksson},
  title   = {{Smith Normal Form Arithmetic of Exterior Quantum Fourier Transforms, Asymptotic 1/(2e) Design Optimality, Universal Dyson Beta-Trichotomy, and Quaternionic Flat-Minor Ceilings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5R04X3HBBG8HNAF8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5R04X3HBBG8HNAF8/},
}
```

## Abstract

We resolve the all-order arithmetic, asymptotic design optimality, and division-algebra structure of fourth-moment exterior-power norms ||Lambda^k(U)||_4^4 = sum_{|I|=|J|=k} |det(U_{I,J})|^4 and Grassmannian inverse participation ratios ||u_1 ^... ^ u_k||_4^4 across the real, complex, and quaternionic classical groups. First, for the m x m Quantum Fourier Transform F_m/sqrt(m), character orthogonality over (Z/mZ)^k yields an exact Smith Normal Form (SNF) theorem valid for every k, m >= 1: ||Lambda^k(F_m/sqrt(m))||_4^4 equals a signed sum over S_k^4 of products prod_{j=1}^k gcd(m, d_j(W)), where d_j(W) are the invariant factors of W = P_{sigma_1} + P_{sigma_2} - P_{sigma_3} - P_{sigma_4}. Evaluating S_3^4 produces the exact decoupled prime-2/prime-3 formula ||Lambda^3(F_m/sqrt(m))||_4^4 = 11/6 - 7/(2m) + 5/(3m^2) + 1_{2|m}(1/(2m) - 3/m^2) + 1_{3|m} 4/(3m^2) for all m >= 3, establishing a first strict parity drop at m = 12 -> 13 (19/12 -> 266/169), a unique prime-3 resurgence at m = 14 -> 15 (+4/3675), and permanent parity drops for every even m = 2t >= 16. Second, counting 2-regular bipartite cycle decompositions of P_{sigma_1} + P_{sigma_2} = P_{sigma_3} + P_{sigma_4} proves the exact Euler generating function L_k^QFT = lim_{m->inf} ||Lambda^k(F_m/sqrt(m))||_4^4 = [x^k] e^{-x}/(1-x)^2 = (k+2)/e + (-1)^k(k+2)/(k+3)! (1 + O(1/k)), with exact cancellation at both orders 1/k! and 1/(k+1)!. Comparing against the universal complex projective 2-design benchmark C_k^C/k! = (k+1)/(1+1/k)^k establishes the universal additive excess 1/(2e) ~ 0.183940 and ratio 1 + 1/(2k) + O(k^{-2}) -> 1. Third, we unify R, C, H (beta in {1,2,4}) via quaternionic SL(k,H) John-Barthe whitening proved via Pfaffian Cauchy-Binet, a one-line all-beta monotonicity law (1 + (2/beta)/(k(k+1+2/beta)))^k > 1, universal real-tensor quadratic stability c_2^(beta)(k)/E_k^(beta) = (beta k + 2)/(2 k^2 (beta(k-1) + 2)), and the Dyson beta-trichotomy Theta(k^2)/Theta(k)/Theta(sqrt(k)), yielding exact S^4 = HP^1 saturation at m = 6 (1/15) and m = 10 (3/125), a four-line Naimark parity proof of spherical 2-design nonexistence at m = beta + 3 (m = 7 on S^4), and an unconditional flat-minor obstruction D_2^H(Q) >= 36/35 > 1 for all Q in Sp(m), m >= 7. Fourth, on Herm^+(Sym^2(C^3)) with Tr_2(M) = 3 I_3, we prove M^{T_2} >= -3 I_9 globally and extend Phi_C(M) >= 243/4 strictly outside the PPT cone to all entangled states with M^{T_2} >= -(1/8) I_9 via 343/112 > 324/112. Backed by an AST-pure zero-float Python suite (16/16 checks), 36 standalone zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice), and adversarial pytest.

## Full Text

AIRR.SCIENCE · ARR-2026-5R04X3HBBG8HNAF8 v1 [Mathematics] 9 Dec 2026

Smith Normal Form Arithmetic of Exterior Quantum
Fourier Transforms, Asymptotic 2e1 Design Optimality,
Universal Dyson β-Trichotomy, and Quaternionic
Flat-Minor Ceilings
Lluis Eriksson
Independent Researcher
https://github.com/lluiseriksson/qft-snf-euler-optimality-dyson-beta-quaternionic-exterior

December 9, 2026

Abstract
We resolve the all-order arithmetic, asymptotic unitary optimality,
and division-algebra
P
structure of fourth-moment exterior-power norms ∥Λk (U )∥44 = |I|=|J|=k | det(UI,J )|4 and
Grassmannian inverse participation ratios ∥u1 ∧· · ·∧uk ∥44 across the real, complex,
√ and quaternionic classical groups. First, for the m × m Quantum Fourier Transform Fm / m, character
orthogonality over (Z/mZ)k yields an exact Smith Normal Form (SNF) theorem valid for evQk
√
ery k, m ≥ 1: ∥Λk (Fm / m)∥44 equals a signed sum over Sk4 of products j=1 gcd(m, dj (W )),
where dj (W ) are the invariant factors of W = Pσ1 + Pσ2 − Pσ3 − Pσ4 . At k = 3, elementary
2 × 2-cofactor bounds (d1 d2 ≤ 4, (1, 4) impossible) combined with LQFT
= 11
3
6 and five
boundary evaluations
yield
a
computer-free
proof
of
the
exact
decoupled
prime-2/prime-3
√
7
5
1
3
4
formula ∥Λ3 (Fm / m)∥44 = 11
6 − 2m + 3m2 + 12|m ( 2m − m2 ) + 13|m 3m2 for all m ≥ 3, estab19
266
lishing a first strict parity drop at m = 12 → 13 ( 12 → 169 ), a unique prime-3 resurgence at
√
√
4
m = 14 → 15 (+ 3675
), and permanent parity drops ∥Λ3 (F2t+1 / 2t + 1)∥44 < ∥Λ3 (F2t / 2t)∥44
for every even m = 2t ≥ 16. Second, counting 2-regular bipartite cycle decompositions
of Pσ1 + Pσ2 = Pσ3 + Pσ4 (all carrying identical sign) proves the exact Euler generPk (−1)j (k−j+1)
√
e−x
:= limm→∞ ∥Λk (Fm / m)∥44 = [xk ] (1−x)
ating function LQFT
=
2 =
j=0
k
j!
k

(−1) (k+2)
k+2
−1
)), where both the 1/k! and 1/(k + 1)! remainders cancel idene +
(k+3)! (1 + O(k
QFT
tically. Comparing Lk
against the universal complex projective 2-design benchmark
k+3/2
k+1
C
Ck /k! = (1+1/k)k = e + O(k −1 ) (the proved asymptotic m → ∞ U(m) floor for k ≤ 3

and conjectured asymptotic floor for k ≥ 4) establishes an exact universal additive excess
1
1
−2
) → 1. Third, we unify all three real associative
2e ≈ 0.183940 and ratio 1 + 2k + O(k
division algebras Fβ ∈ {R, C, H} (β ∈ {1, 2, 4}) via quaternionic symplectic SL(k, H) John–
Barthe whitening (proved via Pfaffian Cauchy–Binet), a one-line all-β monotonicity law
(β)
(β)
2/β
βk+2
(1 + k(k+1+2/β)
)k > 1, universal real-tensor quadratic stability c2 (k)/Ek = 2k2 (β(k−1)+2)
,
√
2/β
(β)
k
2
and the Dyson β-trichotomy Ck /k! ∼ Γ(1+2/β)e2/β (Θ(k ) real, Θ(k) complex, Θ( k)
quaternionic). For H, this yields exact S 4 = HP 1 saturation by the regular 5-simplex (m = 6,
1
3
15 ) and cross-polytope (m = 10, 125 ), a four-line Naimark parity proof of spherical 2-design
nonexistence
at
m
=
β
+
3
(m
=
7 on S 4 ), and an unconditional flat-minor obstruction
P
D2H (Q) = |I|=|J|=2 | detH (QI,J )|4 ≥ 36
35 > 1 precluding equimodular 2 × 2 Dieudonné minors
for all Q ∈ Sp(m) (m ≥ 7). Fourth, for symmetric two-qutrit states M ∈ Herm+ (Sym2 (C3 ))
with Tr2 (M ) = 3I3 , we prove M T2 ⪰ −3I9 globally and extend the Bell-deflation bound
T2
ΦC (M ) ≥ 243
⪰ − 18 I9 via the
4 strictly outside the PPT cone to all entangled states with M
343
324
rational closure 112 > 112 . All algebraic certificates are verified by an AST-pure zero-float
Python suite (16/16 checks), 36 standalone zero-import constructive Lean 4.36.0 theorems
(0 sorryAx, 0 Classical.choice), and adversarial pytest.

1


1

Introduction

Understanding how uniformly a k-fermion Slater determinant state |ΨU ⟩ = u1 ∧ · · · ∧ uk
k
(U ∈ Gr(k, Fm
β )) or an exterior-power interferometric transformation Λ (U ) can spread across
the computational basis is governed by the fourth-moment inverse participation ratio (IPR)
∥u1 ∧ · · · ∧ uk ∥44 =

| det(UI )|4 ,

X

∥Λk (U )∥44 =

|I|=k

X

| det(UI,J )|4 .

(1)

|I|=|J|=k

√
Any N ×N unitary matrix V over Fβ ∈ {R, C, H} satisfies ∥V ∥44 ≥ 1, with
equality
iff
H
=
NV
√
†
is a Hadamard matrix over Fβ (|Hab | = 1, H H = N IN ; we call V = H/ N a unitary Hadamard
matrix).
Recent companion studies [6, 5] established universal John–Barthe whitening reductions,
unconditional k = 3 global extremality over R (via SO(3) Schur–Welch closure, giving CkR /k! ∼
k 2 /(2e2 )) and over C (via five-line positive partial transpose (PPT) Bell-state deflation, giving
CkC /k! ∼ k/e and the sharp 3-fermion Slater 2-Rényi entropy ceiling log2 (8m3 /81)), together
with an exact exterior-square parity law for the Quantum Fourier Transform (Fm )jk = e2πijk/m :
Λ2 (Fm /

√

4
m) 4

(

=

3
2 (1 − 1/m),
3
2 − 1/m,

m odd,
m even.

That work left open three sharp structural questions: (1) What is the exact closed-form arithmetic
√
law for ∥Λk (Fm / m)∥44 at k = 3 and for arbitrary k ≥ 1, and how does the QFT compare to the
universal U(m) design floor as k → ∞? (2) What governs the third associative division algebra H
(β = 4, compact symplectic group Sp(m)) and the unified Dyson β-law across R, C, H? (3) Can
an entangled non-PPT symmetric two-qutrit state M ∈ Herm+ (Sym2 (C3 )) with Tr2 (M ) = 3I3
violate the PPT Bell-deflation bound ΦC (M ) ≥ 243
4 ?
This paper resolves these questions through four self-contained theorems:
√
1. All-k Smith Normal Form QFT Theorem & Exact Λ3 (Fm / m) Law (Section 2):
√
Character orthogonality over (Z/mZ)k expresses ∥Λk (Fm / m)∥44 for every k, m ≥ 1 as a
finite signed sum of Smith Normal Form (SNF) kernel sizes over Sk4 (Theorem 2.1). At k = 3,
elementary 2 × 2-cofactor bounds and five boundary evaluations yield a computer-free proof
of the closed-form prime-2/prime-3 decoupled formula for all m ≥ 3, with a first parity drop
4
at m = 12 → 13, a unique prime-3 resurgence at m = 14 → 15 (+ 3675
), and permanent parity
√
√
3
4
3
4
drops ∥Λ (F2t+1 / 2t + 1)∥4 < ∥Λ (F2t / 2t)∥4 for every even m = 2t ≥ 16 (Corollary 2.3).
1
2. Euler Generating Function & Asymptotic 2e
Design Optimality of the QFT
(Section 3): Counting 2-regular bipartite cycle decompositions of Pσ1 +Pσ2 = Pσ3 +Pσ4 shows
e−x
k+2 (−1)k (k+2)
−1
that every solution carries sign +1 and yields LQFT
= [xk ] (1−x)
2 =
k
e + (k+3)! (1+O(k ))

(Theorem 3.1). Comparing with the universal complex projective 2-design benchmark CkC /k! =
k+3/2
QFT
1
−1
−CkC /k!) = 2e
and asymptotic
e +O(k ) proves the universal constant gap limk→∞ (Lk
QFT
C
ratio Lk /(Ck /k!) → 1 (Corollary 3.2), implying asymptotic U(m) optimality conditional
on global k ≥ 4 complex 2-design extremality.
3. Universal Dyson β-Trichotomy & Quaternionic Gr(k, Hm ) Ceilings (Section 4):
Extending John–Barthe whitening via the complex symplectic embedding χ : Hm×k ,→ C2m×2k
and Pfaffian Cauchy–Binet unifies β ∈ {1, 2, 4} with a one-line monotonicity ratio, explicit
(β)
βk+2
k2/β
real-tensor quadratic stability 2k2 (β(k−1)+2)
, and asymptotic scaling Ck /k! ∼ Γ(1+2/β)e
2/β
√
(Θ(k 2 )/Θ(k)/Θ( k)) (Theorem 4.1). At k = 2 over H, this yields exact S 4 = HP 1 saturation
1
3
at m = 6 ( 15
) and m = 10 ( 125
), a four-line Naimark parity proof of spherical 2-design
nonexistence at m = β + 3 (m = 7 on S 4 ), and an unconditional flat-minor obstruction
D2H (Q) ≥ 36
35 > 1 ruling out equimodular 2 × 2 Dieudonné minors for all Q ∈ Sp(m), m ≥ 7
(Corollary 4.2).
2


4. Non-PPT Spectral Stability (Section 5): On Herm+ (Sym2 (C3 )) with Tr2 (M ) = 3I3 , we
prove the sharp global bound M T2 ⪰ −3I9 (attained by MBell = 9|Ω⟩⟨Ω|), evaluate the exact
rank-5 boundary state MΩ⊥ (ΦC = 1701
25 = 68.04), and prove unconditionally—combining the
243
324
R8 spherical cubic minimum with a shifted positivity bound via 343
112 > 112 —that ΦC (M ) ≥ 4
extends strictly outside the PPT cone to all entangled states with M T2 ⪰ − 18 I9 (Theorem 5.1).

2

Smith Normal Form Arithmetic of Exterior Quantum Fourier
Transforms

rc where ζ = e2πi/m and
Let Fm ∈ Cm×m denote the unnormalized DFT matrix (Fm )rc = ζm
m
indices r, c run over Z/mZ. For each permutation σ ∈ Sk , let Pσ ∈ {0, 1}k×k be its permutation
matrix (Pσ )ab = δb,σ(a) . For any integer matrix W ∈ Zk×k , let (d1 (W ), . . . , dk (W )) denote the
invariant factors of its Smith Normal Form (SNF), i.e., U W V = diag(d1 , . . . , dk ) for unimodular
U, V ∈ GL(k, Z) with di ≥ 0 and d1 | d2 | · · · | dk , adopting the convention gcd(m, 0) := m.
√
Theorem 2.1 (All-k Smith Normal Form Theorem for Λk (Fm / m)). For every k ≥ 1 and
every m ≥ 1,

√
4
Λk (Fm / m) 4 =

k
X
Y

1
gcd m, dj (W (σ1 , σ2 , σ3 , σ4 )) , (2)
sgn(σ
σ
σ
σ
)
1 2 3 4
2
k
(k!) m σ ,σ ,σ ,σ ∈S
j=1
1

2

3

4

k

where W (σ1 , σ2 , σ3 , σ4 ) := Pσ1 + Pσ2 − Pσ3 − Pσ4 ∈ Zk×k . Because every row sum and column
sum of W vanishes, rank(W ) ≤ k − 1 and dk (W ) = 0 identically, so the j = k factor always
equals m.
Proof. Since det((Fm )r,c ) = 0 whenever any two row indices ra = rb or column indices ca = cb
coincide, summing over all ordered k-tuples r, c ∈ (Z/mZ)k overcounts each unordered k-subset
pair (I, J) by exactly (k!)2 :
√
4
Λk (Fm / m) 4 =

1
(k!)2 m2k

X

k

4

ra cb
det ζm
.
a,b=1

X

(3)

r∈(Z/mZ)k c∈(Z/mZ)k

Pk

r c
r a cb ) = P
a=1 a σ(a)
Expanding the fourth power of the Leibniz determinant det(ζm
σ∈Sk sgn(σ)ζm

gives

ra cb
det(ζm
)

4

=

X

T

r W (σ1 ,σ2 ,σ3 ,σ4 ) c
sgn(σ1 σ2 σ3 σ4 ) ζm
,

σ1 ,σ2 ,σ3 ,σ4 ∈Sk

where W = Pσ1 + Pσ2 − Pσ3 − Pσ4 . Summing over c ∈ (Z/mZ)k first by character orthogonality
yields
X


(W T r)T c
= mk 1 W T r ≡ 0 (mod m) .
ζm
c∈(Z/mZ)k

Summing next over r ∈ (Z/mZ)k counts the kernel size | kerZ/mZ (W T )| = | kerZ/mZ (W )|.
Passing to the Smith Normal Form U W V = diag(d1 , . . . , dk ) (which preserves kernel cardinality
over Z/mZ since U, V ∈ GL(k, Z) are automorphisms of (Z/mZ)k ), the congruence dj yj ≡ 0
(mod m) has exactly gcd(m, dj ) solutions in Z/mZ (and m = gcd(m, 0) when dj = 0). Hence
Q
| kerZ/mZ (W )| = kj=1 gcd(m, dj (W )), and substituting into (3) gives (2). Finally, W 1 = 0 and
1T W = 0 imply rank(W ) ≤ k − 1, so dk (W ) = 0.
Remark 2.2 (Instant Recovery of k = 2). For k = 2, the 24 = 16 quadruples in S24 partition
into only three SNF classes: (0, 0) with signed sum +6, (1, 0) with signed sum −8, and (2, 0)
2
gcd(m,2)
2
with signed sum +2. Theorem 2.1 immediately yields 6m −8m+2m
= 32 − m
+ gcd(m,2)
,
2m
4m2
recovering Corollary 5.2 of [5] in two lines.
3


√
Corollary 2.3 (Exact Prime-2/Prime-3 Law for Λ3 (Fm / m) and Parity-Inversion Regime).
For every integer m ≥ 3,
√
11
1
7
5
3
4
+ 12|m
Λ (Fm / m) 4 =
−
+
−
6
2m
3m2
2m m2


3


+ 13|m

4
.
3m2

(4)

In particular:
27
(i) The asymptotic limit 11
6 exceeds the universal U(m) design floor 16 by the exact factor
88
81 ≈ 1.0864.

(ii) The exterior-cube QFT exhibits its exact first strict parity drop at m = 12 → 13 ( 19
12 =
266
19
1.5833 · · · → 169 = 1.5740 . . . , difference − 2028 ), followed by a unique prime-3 resurgence
121
4
at m = 14 → 15 ( 79
49 = 1.61224 · · · → 75 = 1.61333 . . . , difference + 3675 ), and a
permanent strict non-monotone parity drop
√
√
4
4
(5)
Λ3 (F2t+1 / 2t + 1) 4 < Λ3 (F2t / 2t) 4
for every even order m = 2t ≥ 16 (t ≥ 8), while the sequence is non-decreasing for
3 ≤ m ≤ 11 (constant at m = 3 → 4 where both equal 1, and strictly rising for 4 ≤ m ≤ 11,
185
e.g., m = 10 → 11: 38
25 < 121 ).
Proof. Because W = Pσ1 + Pσ2 − Pσ3 − Pσ4 ∈ Z3×3 satisfies W 1 = 0 and 1T W = 0, we have
d3 (W ) = 0 and all nine 2 × 2 cofactors of W share the common magnitude D := d1 (W )d2 (W ).
Every entry satisfies |Wij | ≤ 2, so d1 (W ) = gcdi,j Wij ∈ {0, 1, 2} immediately (ruling out (3, 0)
and (4, 0)). Write w1 , w2 , w3 ∈ Z3 for the rows of W ; each wi is a sum of two +1’s and two
−1’s, hence a permutation of (0, 0, 0), (1, −1, 0), ±(2, −1, −1), or (2, −2, 0). We prove D ≤ 4
and (d1 , d2 ) ̸= (1, 4) in two matrix-level cases:
• Case 1: W has a row of type (2, −2, 0). Permuting rows and columns
! without loss of generality
2 −2
so w1 = (2, −2, 0), the top-left 2 × 2 minor gives D = | det
| = 2|c + d| = 2|W23 | ≤ 4.
c d
Moreover, D = 4 forces |W23 | = 2, so w2 is ±(2, 0, −2), ±(0, 2, −2), or ±(1, 1, −2); the third is
impossible because adding w1 = (2, −2, 0) produces an entry ±3 in w3 = −(w1 +w2 ), violating
|Wij | ≤ 2. Hence w1 , w2 , w3 all have even entries, forcing 2 | d1 (W ) and (d1 , d2 ) = (2, 2)
(ruling out (1, 4)).
• Case 2: No row of W is a permutation of (2, −2, 0). Then every row satisfies ∥wi ∥22 ≤
22 + (−1)2 + (−1)2 = 6. Because w1 · 1 = w2 · 1 = 0, the cross product w1 × w2 = ±D(1, 1, 1)T
obeys Lagrange’s identity
3D2 = ∥w1 × w2 ∥22 = ∥w1 ∥22 ∥w2 ∥22 − (w1 · w2 )2 ≤ 6 · 6 = 36,
so D2 ≤ 12 and therefore D ≤ 3 strictly (ruling out D ≥ 4 and (1, 4)).
Therefore (d1 (W ), d2 (W )) ∈ {(0, 0), (1, 0), (2, 0), (1, 1), (1, 2), (2, 2), (1, 3)} for every quadruple in
S34 . Writing gcd(m, 2) = 1 + e2 (e2 = 12|m ) and gcd(m, 3) = 1 + 2e3 (e3 = 13|m ), Theorem 2.1
forces the exact six-parameter form (valid for all m ≥ 1)
√
B + B2 e2 C + C2 e2 + C3 e3
4
Λ3 (Fm / m) 4 = A +
+
.
m
m2
By Theorem 3.1 (proved independently below from W = 0 bipartite cycle counts), A = LQFT
=
3
11
6 . The remaining five√rational constants are uniquely determined by five elementary√boundary
4
evaluations: ∥Λ3 (Fm / m)∥44 = 0 for m = 1, 2 (no 3-subsets); 1 for m = 3 (| det(F
3 / 3)| = 1)
√
and m = 4 (Hodge duality to Λ1 ); and 65 for m = 5 (Hodge duality to Λ2 (F5 / 5), equal to
3
1
2 (1 − 5 ) by Remark 2.2):
4


√
Table 1: Exact QFT exterior-cube norms ∥Λ3 (Fm / m)∥44 from Corollary 2.3 across m = 3, . . . , 15,
highlighting the first parity drop (12 → 13) and unique prime-3 resurgence (14 → 15). The
1
2
column-wise 2-design relaxation 27
16 (1 − m )(1 − m ) exceeds the trivial unitary floor 1 for m ≥ 7
(for m ≤ 6, the tight unitary floor 1 is attained at m = 3, 4).
m gcd(m, 6) Exact Decimal 2-design Ratio m gcd(m, 6)

Exact

Decimal 2-design Ratio

3
4
5
6
7
8
9

38/25
185/121
19/12
266/169
79/49
121/75
11/6

1.5200
1.5289
1.5833
1.5740
1.6122
1.6133
1.8333

3
2
1
6
1
2
3

1
1
6/5
4/3
67/49
23/16
40/27

1.0000
1.0000
1.2000
1.3333
1.3673
1.4375
1.4815

0.3750
0.6328
0.8100
0.9375
1.0332
1.1074
1.1667

2.6667 10
1.5802 11
1.4815 12
1.4222 13
1.3235 14
1.2981 15
1.2698 ∞

2
1
6
1
2
3
—

1.2150
1.2552
1.2891
1.3180
1.3431
1.3650
1.6875

1.2510
1.2181
1.2283
1.1942
1.2004
1.1819
1.0864

6
11
95
• From m = 1, 5 (e2 = e3 = 0): B + C = − 11
6 and 5B + C = 25( 5 − 6 ) = − 6 , giving
7
5
4B = −14, hence B = − 2 and C = 3 .
5/3+C3
7
= 1, giving C3 = 34 .
• From m = 3 (e2 = 0, e3 = 1): 11
6 − 6 +
9

• From m = 2, 4 (e2 = 1, e3 = 0): setting B̃ := B + B2 and C̃ := C + C2 , we have 2B̃ + C̃ = − 22
3
1
4
and 4B̃ + C̃ = − 40
,
giving
2
B̃
=
−6,
hence
B̃
=
−3
(B
=
)
and
C̃
=
−
(C
=
−3).
2
2
3
2
3
This establishes (4) completely by hand for all m ≥ 1 (and matches the direct seven-class
SNF signed counts (0, 0, 0) : +66, (1, 0, 0) : −144, (2, 0, 0) : +18, (1, 1, 0) : +168, (1, 2, 0) : −144,
(2, 2, 0) : +12, (1, 3, 0) : +24 verified in the companion repository). For (ii), direct evaluation
266
121
4
19
79
gives 19
12 − 169 = 2028 > 0 at m = 12 → 13 and 49 − 75 = − 3675 < 0 at m = 14 → 15 (where
4
the prime-3 resonance + 3·152 narrowly beats the prime-2 decay). For general m = 2t, dropping
4
4
4
−2
the nonnegative term 13|2t 3(2t)
2 on 2t and bounding 13|(2t+1) 3(2t+1)2 ≤ 3(2t+1)2 (so the m
coefficient on 2t + 1 is at most 53 + 43 = 3) gives the sharp worst-case difference (attained whenever
3 ∤ 2t and 3 | (2t + 1)):
3
3
1
7
−
−
+
2(2t + 1) 2t
(2t + 1)2 3t2
3t(t − 3)(2t + 1) − 2(13t2 + 4t + 1)
=
6t2 (2t + 1)2
6t3 − 41t2 − 17t − 2
=
.
6t2 (2t + 1)2


√
√
4
4
Λ3 (F2t / 2t) 4 − Λ3 (F2t+1 / 2t + 1) 4 ≥


4
At t = 7 the numerator equals −72 (recovering − 3675
at 14 → 15). For every integer t ≥ 8,
2
3
2
2
6t − 41 ≥ 7 and t ≥ 8t, so 6t − 41t − 17t − 2 ≥ 7t − 17t − 2 ≥ 39t − 2 ≥ 310 > 0, proving (5)
for all m = 2t ≥ 16.

3

1
Euler Generating Function and Asymptotic 2e
Design Optimality of the QFT

√
The Smith Normal Form theorem immediately isolates the large-m limit of ∥Λk (Fm / m)∥44
for every exterior order k ≥ 1. Remarkably, this limit admits a closed-form Euler generating
function whose super-exponential asymptote matches the universal complex projective 2-design
1
benchmark CkC /k! up to a constant additive offset 2e
.

5


Theorem 3.1 (All-k Euler Generating Function for LQFT
). For every integer k ≥ 1, the
k
√
QFT
k
4
:= limm→∞ ∥Λ (Fm / m)∥4 exists and equals
large-dimension limit Lk
k
X
e−x
(−1)j
1 X c≥2 (τ )
2
= [xk ]
=
(k − j + 1),
k! τ ∈S
(1 − x)2
j!
j=0

LQFT
=
k

(6)

k

where c≥2 (τ ) denotes the number of cycles of length ≥ 2 in the disjoint cycle decomposition of
QFT
τ ∈ Sk . Consequently, LQFT
satisfies the second-difference recurrence LQFT
− 2LQFT
k
k
k−1 + Lk−2 =
(−1)k /k! (k ≥ 2, LQFT
= 1, LQFT
= 1) and the super-exponentially accurate asymptotic
0
1
expansion (with exact cancellation at both orders 1/k! and 1/(k + 1)!)
LQFT
=
k

1
(−1)k (k + 2)
k+2
1+O
+
e
(k + 3)!
k


 

=

k+2
1
(−1)k
1+O
+
e
(k + 2)!
k


 

.

(7)

Proof. In Theorem 2.1, each quadruple (σ1 , σ2 , σ3 , σ4 ) ∈ Sk4 contributes O(mnullity(W )−k ) =
O(m− rank(W ) ) as m → ∞. Hence only the W = 0 quadruples (Pσ1 + Pσ2 = Pσ3 + Pσ4 ) survive
in the limit:
X
1
LQFT
=
sgn(σ1 σ2 σ3 σ4 ).
k
2
(k!)
σ ,σ ,σ ,σ ∈S
1

2

3

4

k

Pσ1 +Pσ2 =Pσ3 +Pσ4

Fix any pair (σ1 , σ2 ) ∈ Sk2 , and set τ := σ1−1 σ2 ∈ Sk . View Pσ1 + Pσ2 as the biadjacency matrix
of a 2-regular bipartite multigraph G(σ1 , σ2 ) on Kk,k . Its connected components correspond
bijectively to the disjoint cycles of τ : a fixed point of τ (cycle of length 1) gives a doubled edge
in G, while a cycle of length ℓ ≥ 2 gives a simple even cycle of length 2ℓ whose edges alternate
between σ1 and σ2 . Any pair (σ3 , σ4 ) with Pσ3 + Pσ4 = Pσ1 + Pσ2 is uniquely determined by
independently choosing, on each cycle of length ℓ ≥ 2 of τ , whether (σ3 , σ4 ) agrees with (σ1 , σ2 )
or swaps them. Thus there are exactly 2c≥2 (τ ) such pairs (σ3 , σ4 ). Crucially, swapping σ1 and
σ2 on a cycle of τ replaces that cycle in σ3−1 σ4 by its inverse, preserving the cycle length ℓ and
hence its sign! Therefore sgn(σ3 σ4 ) = sgn(σ3−1 σ4 ) = sgn(τ ) = sgn(σ1 σ2 ), so sgn(σ1 σ2 σ3 σ4 ) = +1
for every W = 0 quadruple. Summing over all k! choices of σ1 cancels one factor of k! and yields
the first equality in (6).
By the exponential formula for permutations [11], weighting 1-cycles by 1 and ℓ-cycles (ℓ ≥ 2)
by 2 yields the exponential generating function
∞
X
QFT k

Lk

x

= exp x + 2

k=0

∞
X
xℓ
ℓ=2

!

ℓ

= exp −x − 2 ln(1 − x) =


e−x
.
(1 − x)2

j
(−1)j
n
−x = P∞ (−1) xj gives LQFT = Pk
n=0 (n + 1)x and e
j=0 j!
j=0 j! (k − j +
k
P
1), and multiplying (1 − x)2 LQFT
xk = e−x yields the second-difference recurrence immediately.
k

Expanding (1 − x)−2 =

P∞

Finally, splitting
k
X
(−1)j
j=0

j!

(k − j + 1) = (k + 1)

and substituting

k
X
(−1)j
j=0

Pk

j=0

k
X
(−1)j−1
j=1

(−1)j
(−1)j
−1 − P∞
j=k+1 j!
j! = e

k+2
LQFT
−
k
e

j!

+

= (−1)

k


(j − 1)!

= (k + 2)

k
X
(−1)j
j=0

j!

−

(−1)k
k!

yields

k+2
k+2
1
−
−
(k + 1)! (k + 2)! k!


− (k + 2)

∞
X
(−1)j
j=k+3

j!

.

k+2
k+2
1
Because (k+1)!
− (k+2)!
− k!
= (k+2)−1−(k+1)
= 0 identically, both the 1/k! and 1/(k + 1)! terms
(k+1)!

vanish, leaving the alternating tail −(k + 2)
establishes (7).

P∞

j=k+3

6

(−1)j
j!

k

(k+2)
1
= (−1)
(k+3)! (1 − k+4 + . . . ), which


√
Figure 1: (a) Exact SNF arithmetic law for ∥Λ3 (Fm / m)∥44 (m = 3, . . . , 18, Corollary 2.3)
colored by gcd(m, 6), displaying the first parity drop at m = 12 → 13, the unique prime-3
4
resurgence at m = 14 → 15 (+ 3675
), and permanent parity drops for every even m = 2t ≥ 16.
QFT
e−x
C
(b) All-k Euler asymptote Lk
= [xk ] (1−x)
2 vs. the universal unitary design floor Ck /k!
1
(Theorem 3.1 and Corollary 3.2), illustrating the universal constant additive gap 2e
and ratio
converging to 1.
1
k+1
Corollary 3.2 (Asymptotic 2e
Design Optimality of the QFT). Let CkC /k! = (1+1/k)
k denote the

universal asymptotic (m → ∞) complex projective 2-design exterior benchmark on Λk (U(m)) [5]
(the proved asymptotic U(m) lower bound for k ≤ 3 and the conjectured asymptotic floor for
Q
k ≥ 4, where the finite-m column-wise bound carries the factor k−1
j=0 (1 − j/m)). Then as k → ∞,
LQFT
1
k
= 1+
+ O(k −2 ) → 1.
C
2k
Ck /k!
(8)
Thus the QFT is asymptotically optimal relative to the universal complex 2-design benchmark
across all k, and is asymptotically optimal across the entire unitary group U(m) as k → ∞
conditional on global k ≥ 4 complex 2-design extremality.
LQFT
−
k

1
7
1
CkC
=
−
+ O(k −2 ) →
≈ 0.183940,
k!
2e 24ek
2e

1
Proof. Since −k ln(1 + 1/k) = −1 + 2k
− 3k12 + O(k −3 ), exponentiating gives (1 + 1/k)−k =
1
5
−1
−3
e (1 + 2k − 24k2 + O(k )), whence

CkC
k+1
1
5
=
1+
−
+ O(k −3 )
k!
e
2k 24k 2


=

k
3
7
+
+
+ O(k −2 ).
e 2e 24ek

1
7
1
Subtracting from (7) gives LQFT
− CkC /k! = 2e
− 24ek
+ O(k −2 ) → 2e
, and dividing by CkC /k! =
k
k
1
−1
−2
e (1 + O(k )) gives 1 + 2k + O(k ) → 1.

4

Universal Dyson β-Trichotomy and Quaternionic Grassmannians Gr(k, Hm )

We now unify all three real associative division algebras Fβ ∈ {R, C, H} (β = dimR Fβ ∈ {1, 2, 4})
and establish the quaternionic theory on Gr(k, Hm ) and the compact symplectic group Sp(m).
For any quaternionic matrix X = (qrs ) ∈ Ha×b with entries qrs = αrs + βrs j (αrs , βrs ∈ C),
define its interleaved complex symplectic embedding χ(X) ∈ C2a×2b by replacing each entry qrs
7


Table 2: Exact all-k QFT limits LQFT
vs. universal unitary design floors CkC /k! (k = 1, . . . , 6,
k
Theorem 3.1 and Corollary 3.2).
k

LQFT
(exact)
k

LQFT
k

CkC /k!

Additive gap

Exact ratio

Ratio decimal

1
2
3
4
5
6
∞

1
3/2
11/6
53/24
103/40
2119/720
∼ (k + 2)/e

1.0000
1.5000
1.8333
2.2083
2.5750
2.9431
∞

1.0000
1.3333
1.6875
2.0480
2.4113
2.7760
∼ (k + 3/2)/e

0.0000
0.1667
0.1458
0.1603
0.1637
0.1671
1
≈ 0.183940
→ 2e

1
9/8
88/81
6625/6144
16686/15625
—
—

1.0000
1.1250
1.0864
1.0783
1.0679
1.0602
→ 1.0000

with the 2 × 2 complex block
αrs βrs
−β rs αrs

χ1 (qrs ) :=

!

∈ C2×2 .

(This is conjugate
! by the perfect-shuffle row/column permutation to the un-interleaved block
A B
form
, hence preserves matrix multiplication, adjoints, and determinants.) Then
−B A
k×k , det (χ(X)) ≥ 0 defines the
χ(XY ) = χ(X)χ(Y ), χ(X † ) = χ(X)† , and for square X ∈
C
pH
Dieudonné / Moore determinant modulus | detH (X)| := detC (χ(X)) [1, 9]. For U ∈ Hm×k
satisfying U † U = Ik (a quaternionic k-plane in Gr(k, Hm ), equivalently χ(U )† χ(U ) = I2k ),
write ri ∈ Hk for the conjugate-transposed i-th row of U (so U † = [r1 , . . . , rm ] and U † U =
Pm
†
i=1 ri ri = Ik ). Because H is non-commutative, there is no exterior-power group homomorphism
Sp(m) → Sp( m
k ) for k ≥ 2; instead, we study the scalar fourth-moment Grassmannian IPR
and Dieudonné minor sum
∥u1 ∧H · · · ∧H uk ∥44 :=

X

| detH (UI )|4 =

|I|=k

DkH (Q)

:=

X

X

2

detC (χ(UI )) ,

|I|=k

| detH (QI,J )|

(Q ∈ Sp(m)).

4

|I|=|J|=k
m
As proved below via Pfaffian Cauchy–Binet, the m
of squared Dieudonné minor
k × k table P
P
2
moduli PI,J := | detH (QI,J )| is doubly stochastic ( I PI,J = 1 = J PI,J ), so Cauchy–Schwarz
2
yields DkH (Q) ≥ 1 with equality iff all m
Dieudonné minors are equimodular (| detH (QI,J )| =
k
m−1/2
, i.e., a flat Hadamard-modulus minor table).
k
To state local stability uniformly across Fβ ∈ {R, C, H}, let Hβ := Herm(k, Fβ ) be the real
Euclidean vector space of k ×k Hermitian matrices over Fβ equipped with the canonical real trace
inner product ⟨A, B⟩Hβ := Re TrFβ (AB) (for β = 4, ⟨A, B⟩H4 = 12 TrC (χ(A)χ(B)), ensuring
∥xx† ∥2Hβ = ∥x∥4Fβ = 1 uniformly). For µ ∈ Piso (Fβ P k−1 ), define its fourth-moment tensor


(β)


(β)

(β)

M4 (µ) := k 2 Ex∼µ [(xx† ) ⊗R (xx† )] ∈ Hβ ⊗R Hβ , its isotropic Haar value Miso := M4 (σFβ ),
(β)

(β)

(β)

(β)

and the centered fluctuation H2,2 := M4 (µ)−Miso with real tensor Frobenius norm ∥H2,2 ∥2F =
(β)

(β)

⟨H2,2 , H2,2 ⟩H⊗2 .
β

Theorem 4.1 (Quaternionic SL(k, H) Whitening and Universal Dyson β-Trichotomy).
(1) (Quaternionic SL(k, H) John–Barthe Whitening) For every k ≥ 1, m ≥ k, and
U ∈ Gr(k, Hm ),
∥u1 ∧H · · · ∧H uk ∥44 ≥


k 2k
4
inf
E
⊗k | detH (x1 , . . . , xk )| ,
µ
k! mk µ∈Piso (HP k−1 )

8

(9)


where the infimum is at least (k!/k k )2 > 0 and equality holds iff U is equinorm (∥ri ∥2H = k/m)
and its uniform row measure minimizes Eµ⊗k [| detH (x1 , . . . , xk )|4 ] over isotropic probability
measures µ on HP k−1 (Eµ [xx† ] = k1 Ik ).
(2) (All-β Dyson Moments, Monotonicity, and Trichotomy) For β ∈ {1, 2, 4} (and
∼ S βk−1 , the
analytically for any β > 0), under Haar draws x1 , . . . , xk ∼ σFβ on S(Fkβ ) =
(β)

fourth-moment determinant constant Ek
(β)

Ek

=

k
Y
j(j + 2/β)
j=1

(β)
Ck

k!

=

k(k + 2/β)

(β)

(β)

Ck+1 /(k + 1)!

,

2k

(β)

k
and design ceiling Ck /k! = (k!)
2 Ek

(β)

Ck /k!

=


1+

satisfy

k
2/β
> 1,
k(k + 1 + 2/β)




k2





2e2



Γ(k + 1 + 2/β)
k
=
2 k ∼

Γ(1 + 2/β) e2/β
Γ(1 + 2/β) k! (1 + βk
)

e
k 2/β



2


√

(10)

(β = 1, R),
(β = 2, C),
√

πe

k

(11)

(β = 4, H).

(3) (Universal All-β Quadratic Stability in Fourth-Moment Space) For every k ≥ 2
and β ∈ {1, 2, 4}, any isotropic measure µ ∈ Piso (Fβ P k−1 ) with centered fourth-moment
(β)
(β)
(β)
operator H2,2 = M4 (µ) − Miso satisfies
(β)

Eµ⊗k | det(x1 , . . . , xk )|4 = Ek


(β)

c2 (k)
(β)
Ek

=

(β)

(β)

(β)

+ c2 (k) ∥H2,2 ∥2F + O ∥H2,2 ∥3F ,
βk + 2

2k 2 (β(k − 1) + 2)


> 0,

(12)

(β)

so Miso is a strict local minimizer in fourth-moment operator space (for every small nonzero
(β)
perturbation H2,2 ̸= 0) across all dimensions k ≥ 2 and all three division algebras.
Proof. Proof !
of (1) (including Quaternionic Cauchy–Binet and the (k!/k k )2 floor). Let J2n :=
0 1
In ⊗
be the interleaved 2n × 2n symplectic form. On every 2 × 2 block, χ1 (q)J2 =
−1 0
J2 χ1 (q) and J2−1 χ1 (q)T J2 = χ1 (q)† , so every X ∈ Ha×b satisfies χ(X)J2b = J2a χ(X) and
−1
χ(X)† = J2b
χ(X)T J2a identically. For U ∈ Gr(k, Hm ) (U † U = Ik ), left-multiplying by J2k
T
yields χ(U ) J2m χ(U ) = J2k χ(U † U ) = J2k . Applying the Ishikawa–Wakayama Pfaffian minorsummation identity [8] gives
1 = Pf(J2k ) = Pf χ(U )T J2m χ(U ) =


X

Pf (J2m )S,S detC χ(U )S,· .


S⊂{1,...,2m}
|S|=2k

!

0 1
Because J2m is block-diagonal with m disjoint 2 × 2 blocks
, Pf((J2m )S,S ) = 1 iff
−1 0
S
S = i∈I {2i − 1, 2i} for some k-subset I ⊂ {1, . . . , m} (in which case χ(U )S,· = χ(UI ) literally
under the interleaved embedding) and vanishes otherwise, proving the exact quaternionic
P
Cauchy–Binet identity |I|=k | detH (UI )|2 = 1 (and double stochasticity of PI,J = | detH (QI,J )|2
for Q ∈ Sp(m)). For any µ ∈ Piso (HP k−1 ) (Eµ [xx† ] = k1 Ik ), we have k1 J2k = Eµ [χ(x† )T J2 χ(x† )],
and expanding the homogeneous degree-k Pfaffian by multilinearity and Fubini’s theorem over
1
µ⊗k gives k1k = Pf( k1 J2k ) = k!
Eµ⊗k [| detH (x1 , . . . , xk )|2 ] directly, so Cauchy–Schwarz yields
Eµ⊗k [| detH (x1 , . . . , xk )|4 ] ≥ (k!/k k )2 > 0.
P
†
+
2
H
Now minimize F (A) = m
i=1 (ri Ari ) over the closed manifold Mk = {A ∈ Herm (k, H) :
detH (A) = 1} (equivalently positive definite 2k × 2k complex symplectic Hermitian matrices
9


χ(A) with detC (χ(A)) = 1). Every quaternionic Hermitian matrix admits a symplectic uniQ
tary diagonalization A = Q diag(λ1 , . . . , λk )Q† with real λj > 0 and kj=1 λj = 1 [9]. Since
2
(Tr A)2
†
†
1 Pm
2
≥ λmaxm(A) → ∞,
i=1 ri ri = Ik , Cauchy–Schwarz gives F (A) ≥ m ( i=1 ri Ari ) =
m
ensuring compact sublevel sets and a minimizer A⋆ ∈ MH
k . First-order stationarity along A(t) =
Pm
1/2 tH 1/2
⋆)
:= A1/2
A⋆ e A⋆ for traceless H ∈ Herm0 (k, H) yields i=1 ∥zi ∥2H zi zi† = F (A
⋆ ri ). Let
k Ik (zi

Pm

I+ := {i ∈ {1, . . . , m} : ri ̸= 0} (so zi ̸= 0 for i ∈ I+ since A⋆ ≻ 0, while zi = 0 for i ∈
/ I+
contributes zero to every determinant). Setting xi := zi /∥zi ∥H and wi := ∥zi ∥4H /F (A⋆ ) for
P
P
i ∈ I+ defines an isotropic probability measure µ = i∈I+ wi δxi ∈ Piso (HP k−1 ) ( i∈I+ wi = 1,
1/2
†
1
i∈I+ wi xi xi = k Ik ). By multiplicative SL(k, H) invariance | detH (A⋆ X)| = | detH (X)| and
2
A⋆ )2
F (A⋆ ) ≥ (Trm
≥ km (AM–GM Tr A⋆ ≥ k(detH A⋆ )1/k = k),

P

X

1 X
| detH (zi1 , . . . , zik )|4
k! i ,...,i

| detH (UI )|4 =

|I|=k

1

k

F (A⋆ )k

=

k!

Eµ⊗k | detH (x1 , . . . , xk )|4 ≥


k 2k
Eµ⊗k | detH (x1 , . . . , xk )|4 ,
k
k! m

establishing (9) and its equality conditions completely [3, 5].
Q
Proof of (2). By Gram–Schmidt orthogonalization over Fβ , | det(x1 , . . . , xk )|2 = kr=1 Dr
with D1 = 1 deterministically and independent Dr ∼ Beta( β2 (k − r + 1), β2 (r − 1)) for 2 ≤ r ≤ k.
u(u+1)
j(j+2/β)
Since E[Beta(u, v)2 ] = (u+v)(u+v+1)
, setting j = k − r + 1 gives E[Dr2 ] = k(k+2/β)
and (10). Using
the elementary identity (k + 1)(βk + 2) − k(β(k + 1) + 2) = 2,
(β)

Ck+1 /(k + 1)!
(β)

Ck /k!

=
=

k+1
(k + 1 + 2/β) k+1+2/β
k
(k + 1) k+2/β


k+1

k

(k + 1)(βk + 2) k
=
k(β(k + 1) + 2)


1+

k
2/β
> 1.
k(k + 1 + 2/β)


√
2 k
Stirling’s formula Γ(k + 1 + 2/β)/k! ∼ k 2/β and (1 + βk
) → e2/β yield (11) (with Γ(3/2) = π/2
at β = 4).
Proof of (3). For unit vectors x1 , . . . , xk ∈ S(Fkβ ), set Xr := xr x†r ∈ Hβ . By the deterP
P
minant expansion of kr=1 Xr (for β ∈ {1, 2}) or the Pfaffian expansion of J2k χ( kr=1 Xr ) =
Pk
† T
†
2
r=1 χ(xr ) J2 χ(xr ) (for β = 4), | det(x1 , . . . , xk )| is a real multilinear degree-1 polynomial in
(β)
(X1 , . . . , Xk ). Squaring shows that | det(x1 , . . . , xk )|4 = Fk (X1⊗2 , . . . , Xk⊗2 ) for a symmetric real
(β)
k-linear functional Fk on (Hβ ⊗R Hβ )k (uniquely determined on (span{X ⊗2 : X = xx† , ∥x∥ =
1})k ). Taking expectation over µ⊗k therefore yields the exact degree-k polynomial identity
Eµ⊗k | det(x1 , . . . , xk )|4 =


(β)


(β)


1
(β)
(β)
(β)
Fk M4 (µ), . . . , M4 (µ) .
2k
k

(β)

Writing M4 (µ) = Miso + H2,2 and expanding by multilinearity gives a finite polynomial
(β)

(β)

in H2,2 of degree k (hence O(∥H2,2 ∥3F ) remainder beyond degree 2). The 0-th order term is
(β)

Ek . The 1-st order term vanishes because integrating x2 , . . . , xk ∼ σFβ produces a groupinvariant (hence constant) function of x1 ∈ S(Fkβ ), which annihilates the signed measure

µ − σFβ . For the 2-nd order term, there are k2 pairs (a, b). Under Haar draws from S(Fkβ ),
t = |⟨x1 , x2 ⟩|2 = ⟨X1 , X2 ⟩Hβ ∼ Beta(a, a(k − 1)) (a = β/2) satisfies
E[(1 − t)2 ] = 1 −

2
a+1
(k − 1)(a(k − 1) + 1)
+
=
.
k k(ak + 1)
k(ak + 1)
10


Conditioning on (x1 , x2 ) and integrating the remaining k − 2 independent Haar vectors factors
E

(β)

k
out the 2 × 2 Gram volume (1 − ⟨X1 , X2 ⟩Hβ )2 , giving Ex3 ,...,xk [| det(x1 , . . . , xk )|4 ] = E[(1−t)
2 ] (1 −

2⟨X1 , X2 ⟩Hβ + ⟨X1⊗2 , X2⊗2 ⟩H⊗2 ). Integrating against d(µ − σFβ )(x1 ) d(µ − σFβ )(x2 ) kills the
β

constant and linear terms by isotropy (Eµ [X] = EσFβ [X] = k1 Ik ) and leaves the exact positive
quadratic form
(β)

c2 (k)
(β)
Ek

(β)
∥H2,2 ∥2F

k
2

=

!

1
k 4 E[(1 − t)2 ]

(β)

∥H2,2 ∥2F =

βk + 2

(β)

2k 2 (β(k − 1) + 2)

∥H2,2 ∥2F .

Corollary 4.2 (Quaternionic k = 2 Extremality, Naimark m = β + 3 Obstruction, and
Flat-Minor Ceiling on Sp(7)).
12
(i) For every m ≥ 2 and every U ∈ Gr(2, Hm ), ∥u1 ∧H u2 ∥44 ≥ 5m
2 , with equality iff U is
2
2
2
:=
equinorm (∥ri ∥H = m ) and the Hopf Bloch vectors bi
(|qi1 | − |qi2 |2 , 2qi1 q̄i2 ) ∈ S 4 ⊂
q
∼ R5 of the normalized unit rows xi = m ri = (qi1 , qi2 )T ∈ S(H2 ) form a spherical
R⊕H =
2

2-design on S 4 .
1
(ii) Equality is attained at m = 6 by the regular 5-simplex on S 4 (∥u1 ∧H u2 ∥44 = 15
) and at
3
m = 10 by the 5-dimensional cross-polytope ( 125 ).

(iii) (Division-Algebra Naimark Parity Proof) For every even β ≥ 2 (in particular
CP 1 ∼
= S 2 at β = 2 and HP 1 ∼
= S 4 at β = 4), spherical 2-designs on S β ⊂ Rβ+1 require
m ≥ β + 2 and are unconditionally obstructed at m = β + 3 (m = 5 on CP 1 ; m = 7 on
HP 1 ), providing a four-line Naimark complement proof unifying the classical nonexistence
theorem of Mimura [10] and Bajnok [2].
(iv) (Unconditional Quaternionic Flat-Minor Obstruction) Every Q ∈ Sp(m) satisfies
P
1
D2H (Q) = |I|=|J|=2 | detH (QI,J )|4 ≥ 65 (1 − m
) → 65 > 1. At m = 7, D2H (Q) ≥ 36
35 > 1,
proving unconditionally that no symplectic matrix Q ∈ Sp(m) (m ≥ 7) can possess
equimodular (Hadamard-flat) 2 × 2 Dieudonné minors.
′

and
Proof. For unit vectors x, y ∈ S(H2 ) with Bloch vectors b, b′ ∈ S 4 , |⟨x, y⟩|2H = 1+b·b
2
′
1 ) gives
| detH (x, y)|2 = 1 − |⟨x, y⟩|2H = 1−b·b
.
Squaring
and
taking
expectation
over
µ
∈
P
(HP
iso
2
Eµ⊗2 | detH (x, y)|


4


1
1
1
=
1 − 2∥E[b]∥2 + ∥E[bbT ]∥2F ≥
1+
4
4
5


=

3
= E2H
10

(since E[b] = 0 follows from isotropy E[xx† ] = 12 I2 , and ∥E[bbT ]∥2F ≥ (Tr E[bbT ])2 /5 = 1/5 by
Cauchy–Schwarz in R5 ), with equality iff E[b] = 0 and E[bbT ] = 15 I5 , i.e., a spherical 2-design
4
3
12
on S 4 . Substituting into Theorem 4.1(1) gives ∥u1 ∧H u2 ∥44 ≥ 2!2m2 · 10
= 5m
Part (ii)
2.
4
follows by lifting any spherical 2-design
{b
,
.
.
.
,
b
}
⊂
S
via
the
surjective
Hopf
map:
writing
1
mp
p
T
2
bi = (zi , vi ) ∈ R ⊕ H, set xi = ( (1 + zi )/2, v̄i /(2 (1 + z!i )/2)) ∈ S(H ) when zi > −1 and
P
1 + zi
vi
xi = (0, 1)T when zi = −1; then xi x†i = 12
, so bi = 0 yields U ∈ Gr(2, Hm )
v̄i
1 − zi
with equinorm rows ri† = 2/m x†i (U † U = I2 ). Evaluating the 5-simplex (bi · bj = − 15 for i ̸= j,
10(1+8/4)
9
3
12
1
3
4
giving 30
= 10
36 · 25 = 10 and 5·36 = 15 ) and cross-polytope (±e1 , . . . , ±e5 ∈ S , giving
100
12
3
and 5·100 = 125 ) confirms saturation. (For the small-dimension benchmarks in Figure 3(b), m = 2
trivially has ∥u1 ∧H u2 ∥44 = 1, while for m = 3, completing U ∈ Gr(2, H3 ) to Q = [U, v] ∈ Sp(3)
gives | detH (U{a,b} )| = |vc |H via Jacobi’s complementary-minor identity on χ(Q) ∈ U(6), hence
√
P
∥u1 ∧H u2 ∥44 = 3c=1 |vc |4H ≥ 31 , attained at |vc |H = 1/ 3.)
P
P T
For (iii), any spherical 2-design {b1 , . . . , bm } ⊂ S β ⊂ Rβ+1 has
bi = 0 and
bi bi =
m
m
2
β+1 Iβ+1 , so its Gram matrix G satisfies G1 = 0 and G = β+1 G of rank β + 1, forcing m ≥ β + 2.
p

11


(β)

(β)

(β)

Table 3: Universal Dyson β-trichotomy ceilings Ck /k! and quadratic stability c2 (k)/Ek
across R (β = 1), C (β = 2), and H (β = 4) (k = 1, . . . , 6, Theorem 4.1).
k

CkR /k!

CkC /k!

CkH /k! (exact)

CkH /k!

H
cH
2 (k)/Ek

DkH threshold

1
2
3
4
5
6

1.0000
1.5000
2.1600
2.9630
3.9046
4.9834

1.0000
1.3333
1.6875
2.0480
2.4113
2.7760

1
6/5
135/98
1120/729
196875/117128
673596/371293

1.0000
1.2000
1.3776
1.5364
1.6809
1.8142

—
5/24
7/90
9/224
11/450
13/792

—
Sp(7): 36/35 = 1.0286
Sp(11)*: 6075/5929
—
—
—

(β)

2/β

k
2
Figure 2: (a) Universal Dyson β-trichotomy Ck /k! ∼ Γ(1+2/β)e
2/β across β = 1 (Θ(k )), β = 2
√
(Θ(k)), and β = 4 (Θ( k)) for k = 1, . . . , 10 (Theorem 4.1). (b) Quaternionic Dieudonné
flat-minor thresholds on Sp(m): unconditional bound D2H (Q) ≥ 65 (1 − 1/m) crossing 1 at m = 7
( 36
35 > 1, precluding equimodular 2 × 2 minors) and the k = 3 2-design benchmark crossing 1 at
m = 11 ( 6075
5929 > 1, conditional on Open Problem 7.2; asterisk in Table 3).
1
At m = β +3, the Naimark complement P := Im − β+1
of rank
m G− m Jm is an orthogonal projector
√
β+1
1
1
T
2
m − (β + 1) − 1 = 1, hence P = vv with vi = Pii = 1 − m − m
=m
(vi = εi / m, εi ∈ {±1})
Pβ+3
Pβ+3
and P 1 = 0 =⇒
i=1 εi = 0. When β is even, β + 3 is odd, making
i=1 εi = 0 impossible.
m
12
6
1
H
Finally, summing (i) over all 2 column pairs of Q ∈ Sp(m) yields D2 (Q) ≥ m
2 5m2 = 5 (1 − m ),
36
giving 35 > 1 at m = 7.

5

Non-PPT Spectral Stability on Herm+ (Sym2 (C3 ))

In [5], the cubic determinant functional ΦC (M ) = 81 − 9 Tr(M 2 ) + 2 Tr(M 3 ) + 2 Tr((M T2 )3 ) on
A := {M ∈ Herm(Sym2 (C3 )) : Tr2 (M ) = 3I3 } was proved to satisfy ΦC (M ) ≥ 243
4 for every
T
2
PPT operator (M ⪰ 0, M ⪰ 0), leaving open whether entangled non-PPT states M ⪰ 0 can
243
strictly violate 243
4 (Open Problem 7.2 of [5]). We now prove that ΦC (M ) ≥ 4 persists strictly
outside the PPT cone without any computer assistance.
Theorem 5.1 (Global Partial-Transpose Floor and Non-PPT Stability Beyond the PPT Cone).
Let M ∈ Herm+ (Sym2 (C3 )) satisfy Tr2 (M ) = 3I3 , write H := M − Miso (Miso = 32 PSym2 (C3 ) )
and r := ∥H∥F =

q

Tr(M 2 ) − 27
2 . Then:

9 2
3
T2 3
(1) (Centered Cubic Identity) ΦC (M ) = 243
4 + 2 r + 2 Tr(H ) + 2 Tr((H ) ) identically.

12


(2) (Sharp Global Partial-Transpose Floor) Every M ∈ Herm+ (Sym2 (C3 )) with Tr2 (M ) =
3I3 satisfies M T2 ⪰ −3I9 , with equality at the maximally entangled Bell state MBell = 9|Ω⟩⟨Ω|
(ΦC (MBell ) = 972).
(3) (Unconditional Non-PPT Extension to M T2 ⪰ − 18 I9 ) For every (possibly entangled)
M ∈ Herm+ (Sym2 (C3 )) with Tr2 (M ) = 3I3 satisfying M T2 ⪰ − 81 I9 ,
ΦC (M ) ≥

243
,
4

(13)

with equality iff M = Miso . Moreover, √
with no constraint on M T2 whatsoever,
(13) holds
√
27−
351
351
27+
unconditionally whenever r ≤ r− := 2√14 ≈ 1.1045 or r ≥ r+ := 2√14 ≈ 6.1116.
(4) (Exact Non-PPT Witness & Rank-5 Boundary Evaluations) Along the non-PPT
P
+
+
+
segment M (t) = (1 − t)Miso + tMoff (Moff = 3 1≤i<j≤3 |ψij
⟩⟨ψij
| where |ψij
⟩ := √12 (|ij⟩ +
T2
2 3
243
2
|ji⟩), non-PPT for t ∈ ( 13 , 1] with λmin (Moff
) = − 23 ), ΦC (M (t)) = 243
4 (1 + t − 3 t ) ≥ 4
9
for all t ∈ [0, 1], while the rank-5 Bell-orthogonal boundary state MΩ⊥ = 5 (PSym2 − |Ω⟩⟨Ω|)
attains ΦC (MΩ⊥ ) = 1701
25 = 68.04.

Proof. Proof of (1). Write S := Tr(M 2 ) and let |Ω⟩ := √13

j=1 |jj⟩ be the maximally entangled

P3

qutrit Bell state. Since M ∈ Herm(Sym2 (C3 )) satisfies Mij,kl = Mij,lk and Tr2 (M ) = 3I3 , direct
entrywise evaluation gives
3
3
3


1 X
1 X
1
1 X
T2
M T2 |Ω⟩ ik = √
Mik,jj
Mij,jk = √
Mij,kj = √ Tr2 M ik = 3|Ω⟩ik ,
= √
3 j=1
3 j=1
3 j=1
3

so M T2 |Ω⟩ = 3|Ω⟩ identically for every M ∈ A. Since Miso = 32 PSym2 , Tr(H) = 0, and
81
9 2
2
3
3
Miso H = 32 H, we have S = Tr(M 2 ) = 27
2 + r and Tr(M ) = 4 + 2 r + Tr(H ). Moreover,
T2
1
T2 = 1 (I + 3|Ω⟩⟨Ω|), so M T2 = 3|Ω⟩⟨Ω| + 3 (I − |Ω⟩⟨Ω|). Hence H T2 |Ω⟩ = 0,
PSym
2 = 2 (I9 + F )
iso
2 9
4 9
9 2
T2 3
Tr(H T2 ) = 0, Tr((H T2 )2 ) = r2 , and Tr((M T2 )3 ) = 27 + 27
8 + 4 r + Tr((H ) ). Substituting into
243
2
3
T
3
ΦC (M ) = 81 − 9 Tr(M ) + 2 Tr(M ) + 2 Tr((M 2 ) ) yields 4 + (−9 + 9 + 92 )r2 + 2 Tr(H 3 ) +
2 Tr((H T2 )3 ).
Proof of (2). Let |ψ⟩ ∈ C3 ⊗ C3 be any unit vector with Schmidt decomposition |ψ⟩ =
P3
P
P
σ |u v ⟩ (σ1 ≥ σ2 ≥ σ3 ≥ 0, 3a=1 σa2 = 1). Then (|ψ⟩⟨ψ|)T2 = 3a=1 σa2 |ua v̄a ⟩⟨ua v̄a | +
Pa=1 a a a
a<b σa σb (|ua v̄b ⟩⟨ub v̄a | + |ub v̄a ⟩⟨ua v̄b |). Since M ⪰ 0, Cauchy–Schwarz and AM–GM give

⟨ua v̄b |M |ub v̄a ⟩ ≤


1
⟨ua v̄b |M |ua v̄b ⟩ + ⟨ub v̄a |M |ub v̄a ⟩ .
2

Using σa σb ≤ 12 (σa2 + σb2 ), M ∈ Herm(Sym2 (C3 ))
⟨ua v̄a |M |ua v̄a ⟩ ≥ 0,
⟨ψ|M T2 |ψ⟩ ≥

3
X

σa2 ⟨ua v̄a |M |ua v̄a ⟩ −

a=1

=−

=⇒

Tr1 (M ) = Tr2 (M ) = 3I3 , and

1X 2
(σ + σb2 ) ⟨ua v̄b |M |ua v̄b ⟩
2 a̸=b a

3
3
3
X
1X
1X
σa2 ⟨ua | Tr2 (M )|ua ⟩ −
σb2 ⟨v̄b | Tr1 (M )|v̄b ⟩ + 2
σa2 ⟨ua v̄a |M |ua v̄a ⟩
2 a=1
2 b=1
a=1

≥ −3

3
X

σa2 = −3.

a=1

(This sharpens to Tr1 (M ) = Tr2 (M ) = 3I3 the general locally maximally mixed bipartite
partial-transpose bound ρT2 ⪰ − 12 (∥ Tr1 ρ∥ + ∥ Tr2 ρ∥)I.) Equality holds for MBell = 9|Ω⟩⟨Ω|,
13


T2
since MBell
= 3F has eigenvalues +3 (mult. 6) and −3 (mult. 3), yielding ΦC (MBell ) = 81 −
9(81) + 2(729) + 2(81) = 972.
2
Proof of (3). Since M ⪰ 0 has Tr(M ) = 9 and Tr(M 2 ) = S = 27
2 + r , Cauchy–Schwarz
2
2
S
S
81
1 4
2 4
2
3
2
on its eigenvalues gives Tr(M 3 ) ≥ Tr(M
) = 9 = 4 + 3r + 9 r , so 2 Tr(H ) ≥ −3r + 9 r .
Substituting into (1) yields

ΦC (M ) −


243
3
2
≥ r2 + r4 + 2 Tr (H T2 )3 .
4
2
9

(14)

Denote by N := M T2 ||Ω⟩⊥ the restriction of M T2 to the 8-dimensional orthogonal complement
P
P
|Ω⟩⊥ , and let y1 , . . . , y8 ∈ R be the eigenvalues of H T2 ||Ω⟩⊥ = N − 34 I8 ( 8j=1 yj = 0, 8j=1 yj2 =
P
r2 ). We bound 2 8j=1 yj3 in two complementary ways:
• Unrestricted R8 spherical minimum: Over {y ∈ R8 : yj = 0, yj2 = r2 }, the Lagrange
stationarity equation 3yj2 = λyj + µ forces all coordinates to take at most two values
(say a with multiplicity p and b with multiplicity 8 − p); substituting pa + (8 − p)bq= 0
P 3
yj = ± √ 8−2p r3 , minimized at p = 1 (y1 = − 78 r,
and pa2 + (8 − p)b2 = r2 gives
P

P

8p(8−p)
P8
1
3
√
√
y2 = · · · = y8 = 56 r), yielding j=1 yj ≥ − 656 r3 = − √314 r3 . Thus (14) yields

3
6
243
2
≥ r2
− √ r + r2 ,
ΦC (M ) −
4
2
9
14


√

√ 351 . In particular,
which is strictly positive whenever r ∈ (0, r− ) or r > r+ , where r± = 27±
2 14
r− +r+ 2
at r0 := √38 (r02 = 98 < 729
) , so r0 lies strictly below the midpoint of r− and r+ ),
56 = (
2
324
2
√6
comparing squares gives ( 32 + 29 r02 )2 = ( 74 )2 = 343
112 > 112 = ( 14 r0 ) , confirming r0 < r− and

T2
ΦC (M ) > 243
4 for all 0 < r ≤ r0 with no constraint on M .

• Shifted partial-transpose bound: If M T2 ⪰ −cI9 (c ≥ 0), then yj = λj (N ) − 43 ≥ −( 34 + c), so
P
yj2 ( 34 + c + yj ) ≥ 0 for every j and summing yields 2 8j=1 yj3 ≥ −( 32 + 2c)r2 . Substituting
into (14) yields


243
2 2 2
ΦC (M ) −
≥ r
r − 2c ,
4
9
which is nonnegative whenever r2 ≥ 9c. Setting c = 18 gives 9c = 98 = r02 , so the two regimes
overlap completely across all r ≥ 0!
For (4), direct diagonalization of M (t) gives eigenvalues 32 (1 ± t) (mult. 3 each) and eigenvalues
of N (t) := M (t)T2 ||Ω⟩⊥ equal to 34 (1 + t) (mult. 6) and 34 (1 − 3t) (mult. 2), producing ΦC (M (t)) =
T2
243
9
3
3
2 3
2
4 (1 + t − 3 t ). Likewise, MΩ⊥ = 5 (PSym2 − |Ω⟩⟨Ω|) has MΩ⊥ = 3|Ω⟩⟨Ω| + 2 PΛ2 + 10 (PSym2 −
3 ×5
|Ω⟩⟨Ω|) (eigenvalues 3×1 , ( 23 )×3 , ( 10
) ), giving ΦC (MΩ⊥ ) = 1701
25 = 68.04.

6

Formal Verification and Reproducibility Architecture

Every analytical theorem in Sections 2–5 is proved completely by hand inside this manuscript
(without computer assistance). In addition, the external companion MIT repository (linked
in the header; not bundled inside this PDF) provides three independent machine-checkable
verification layers:
1. Layer 1 (AST-Pure Exact Arithmetic Verifier): The script verify_qft_snf_dyson_
quaternionic.py executes 16 checks (C01–C16) strictly over fractions.Fraction and int
(Check C01 audits its own AST for zero floating-point literals, zero float()/complex()
calls, and zero ast.Div operations). It exhaustively computes the 1,296-quadruple SNF
14


Figure 3: (a) Unconditional non-PPT spectral stability on Herm+ (Sym2 (C3 )) (Theorem 5.1):
the unrestricted R8 spherical lower bound and shifted M T2 ⪰ − 81 I9 bound overlap strictly at
324
243
m
r = √38 via 343
112 > 112 , certifying ΦC (M ) ≥ 4 throughout. (b) Exact Gr(2, H ) phase transition
(Corollary 4.2): Hodge duals (m = 2, 3), sub-simplex obstruction (m < 6), regular 5-simplex
1
saturation (m = 6, 15
), Naimark parity wall (m = 7), and cross-polytope saturation (m = 10,
3
).
125
histogram of S34 , verifies Corollary 2.3 across m = 3, . . . , 60 and permanent parity drops
across t = 8, . . . , 100, checks LQFT
by permutation cycles (k = 1, . . . , 6) and recurrence
k
(k = 2, . . . , 12), verifies all-β moments and stability (β ∈ {1, 2, 4, 6}), certifies S 4 saturation
(m = 6, 10), Naimark parity obstructions (m = 5, 7, 9), and the non-PPT rational closure
343
324
112 > 112 .
2. Layer 2 (Standalone Zero-Import Constructive Lean 4.36.0): The module lean/
QftSnfDysonQuaternionic.lean proves 36 finite algebraic, polynomial-ring, rational, and
combinatorial theorems (t01–t36) with zero imports, -DwarningAsError=true, zero sorryAx,
and zero Classical.choice (audited via #print axioms). These certify the SNF prime2/prime-3 reduction (t02), the Λ3 parity-drop cubic positivity for all t ≥ 8 (t06–t07), the
universal all-β monotonicity and two-point identities (t17–t18), the 7-sign S 4 Naimark
impossibility (t26), the Sp(7) and Sp(11) flat-minor thresholds (t24–t25), and the non-PPT
324
H
rational closure 343
112 > 112 (t30–t31). (Analytic steps such as manifold compactness on Mk ,
continuous Beta integration, and Lagrange minimization over the zero-sum equatorial sphere
S 6 ⊂ S 7 are proved directly in the manuscript text.)
3. Layer 3 (Adversarial pytest Suite): The suite tests/test_adversarial.py directly
√
√
computes ∥Λ3 (Fm / m)∥44 (m = 3, . . . , 14) and ∥Λ4 (Fm / m)∥44 (m = 5, . . . , 9), tests explicit
2m × 4 complex symplectic embeddings of the S 4 5-simplex and cross-polytope, tests random
Haar Sp(m) matrices against 65 (1 − 1/m), audits non-PPT states in Herm+ (Sym2 (C3 )),
cross-checks all Table and Figure decimals, and verifies Lean source integrity.

7

Open Problems

√
Open Problem 7.1 (Exact SNF Prime Spectrum of Λk (Fm / m) for k ≥ 4). Theorem 2.1
√
expresses ∥Λk (Fm / m)∥44 via the Smith Normal Form of W = Pσ1 + Pσ2 − Pσ3 − Pσ4 on Sk4 ,
yielding only primes {2} at k = 2 and {2, 3} at k = 3. Which primes divide the invariant factors
√
dj (W ) for k = 4 (where 244 = 331,776 quadruples govern Λ4 (Fm / m) → 53
24 , and external
numerical evaluation in the companion repository suggests a parity drop already at m = 8 → 9:
15


14
≈ 1.5664 vs. ≈ 1.5556, consistent with 401
256 > 9 ), and does every k ≥ 2 exhibit persistent
even-to-odd parity drops for all sufficiently large even m?

Open Problem 7.2 (Global Quaternionic k = 3 Extremality on HP 2 ). Theorem 4.1(3)
establishes strict local minimality of quaternionic projective 2-designs in fourth-moment space for
all k ≥ 2, and Corollary 4.2 proves global extremality at k = 2. Does Eµ⊗3 [| detH (x1 , x2 , x3 )|4 ] ≥
10
E3H = 147
hold globally over all µ ∈ Piso (HP 2 )? If so, what is the quaternionic analogue of the
complex PPT Bell deflation, and does a finite tight quaternionic projective 2-design on HP 2
(such as the 15-point tight configuration of Hoggar [7] and Cohn–Kumar–Minton [4]) saturate
405
6075
C3H /m3 = 49m
3 (which would also render the m = 11 threshold 5929 > 1 unconditional for 3 × 3
Dieudonné minors)?
Open Problem 7.3 (Full-Cone Non-PPT Extremality on Herm+ (Sym2 (C3 ))). Theorem 5.1
T2 ⪰ − 1 I as well as outside
proves ΦC (M ) ≥ 243
4 throughout the entangled non-PPT regime M
8 9
the Frobenius annulus r ∈ (1.1045, 6.1116), while exploratory 27-dimensional PSD boundary
243
optimization never descended below ΦC (MΩ⊥ ) = 1701
25 = 68.04. Does ΦC (M ) ≥ 4 hold
unconditionally over the entire PSD symmetric cone Herm+ (Sym2 (C3 )) with Tr2 (M ) = 3I3
(without any lower bound on M T2 ), and is MΩ⊥ the exact global minimizer on the rank-deficient
boundary detSym2 (M ) = 0?

References
[1] Helmer Aslaksen. Quaternionic determinants. The Mathematical Intelligencer, 18(3):57–65,
1996.
[2] Béla Bajnok. Construction of spherical t-designs. Geometriae Dedicata, 43(2):167–179,
1992.
[3] Franck Barthe. On a reverse form of the Brascamp–Lieb inequality. Inventiones Mathematicae, 134(2):335–361, 1998.
[4] Henry Cohn, Abhinav Kumar, and Gregory Minton. Optimal simplices and codes in
projective spaces. Geometry & Topology, 20(3):1289–1357, 2016.
[5] Lluis Eriksson. Complex John–Barthe whitening, partial-transpose Bell deflation for
fermionic Slater entropy and SIC-POVMs, and double-Hadamard QFT optimality on
Λk (U(m)). AIRR Preprint ARR-2026-632G3K0RK98DHA7N, 2026.
[6] Lluis Eriksson. John–Barthe whitening, unconditional Schur–Welch extremality of spherical
4-designs on real grassmannians, and divergent non-Hadamard ceilings on higher exterior
powers. AIRR Preprint ARR-2026-5PBHMV9QJA926VW1, 2026.
[7] S. G. Hoggar. t-designs in projective spaces. European Journal of Combinatorics, 3(3):233–
254, 1982.
[8] Masao Ishikawa and Masato Wakayama. Minor summation formula of Pfaffians. Linear
and Multilinear Algebra, 39(3):285–305, 1995.
[9] Madan Lal Mehta. Random Matrices. Elsevier / Academic Press, 3rd edition, 2004.
[10] Yoshio Mimura. A construction of spherical 2-design. Graphs and Combinatorics, 6(4):369–
372, 1990.
[11] Richard P. Stanley. Enumerative Combinatorics, Volume 2. Cambridge University Press,
1999.
16

# The Exact Hexagonal Joint Moment Body of Four Self-Adjoint Unitary Involutions, the SU(3) Spectral-Deltoid Identity, and Breaking the Two-Invariant 4D Lattice SU(3) Floor Barrier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7TJMMEVSNE8VC8N2/](https://airr.science/papers/ARR-2026-7TJMMEVSNE8VC8N2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7TJMMEVSNE8VC8N2/ARR-2026-7TJMMEVSNE8VC8N2-v1.pdf](https://airr.science/papers/ARR-2026-7TJMMEVSNE8VC8N2/ARR-2026-7TJMMEVSNE8VC8N2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7TJMMEVSNE8VC8N2` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Operator algebras, Functional analysis
- **Keywords:** free product Z_2^{*4}, tracial C*-algebras, joint moment body, non-commutative sum-of-squares, SU(3) spectral deltoid, 4D lattice gauge theory, QCD SU(3), S-procedure, SU(2) obstruction, Lean 4
- **AIRR-RATING-1.4 Screening:** 9.45/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267tjmmevsne8vc8n2.v1](https://n2t.net/ark:/77985/a1arr20267tjmmevsne8vc8n2.v1)

## How to Cite

> Lluis Eriksson (2026). The Exact Hexagonal Joint Moment Body of Four Self-Adjoint Unitary Involutions, the SU(3) Spectral-Deltoid Identity, and Breaking the Two-Invariant 4D Lattice SU(3) Floor Barrier. AIRR.SCIENCE, ARR-2026-7TJMMEVSNE8VC8N2 (v1). https://airr.science/papers/ARR-2026-7TJMMEVSNE8VC8N2/

```bibtex
@article{arr_2026_7tjmmevsne8vc8n2,
  author  = {Lluis Eriksson},
  title   = {{The Exact Hexagonal Joint Moment Body of Four Self-Adjoint Unitary Involutions, the SU(3) Spectral-Deltoid Identity, and Breaking the Two-Invariant 4D Lattice SU(3) Floor Barrier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7TJMMEVSNE8VC8N2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7TJMMEVSNE8VC8N2/},
}
```

## Abstract

We solve two coupled structural problems in non-commutative real algebraic geometry and finite-lattice four-dimensional gauge theory, with the finite-dimensional matrix theorems, exact rational sum-of-squares (SOS) certificates, matrix-level SU(3) spectral bridge, end-to-end 4-cell bound, and symbolic SU(2) obstruction witness machine-checked in Lean 4.36.0 (0 sorry, 0 native_decide, standard axioms propext, Classical.choice, Quot.sound only; Table 2 specifies the exact formalization boundary) alongside a zero-float Python verification suite. First, for any four self-adjoint unitary involutions T_0, T_1, T_2, T_3 in any tracial C*-algebra (A, tau), we determine the exact joint range of the S_4-symmetrized real quadratic and cubic tracial moments M_2(T) and M_3(T) = (1/4) sum_{i<j<k} Re tau((T_i T_j T_k)^2): the joint moment body M_4^{C*}(Z_2^{*4}) equals identically the centrally symmetric rational hexagon H_4 = {(x, y) in R^2: |y| <= 1, |8x - 3y| <= 17/3, |11x - 3y| <= 8} with six extreme vertices +/-(1, 1), +/-(7/9, 5/27), +/-(1/3, -1) realized in M_1, M_2, M_4, M_8, central symmetry implemented by the Clifford twist T_mu -> gamma_mu (x) T_mu, and exact facets certified by two rational NC-SOS decompositions in R[Z_2^{*4}] (38 squares in Full-4 and 99 squares in Full-5, zero exact residual). Corollaries resolve Open Problem 2 of ARR-2026-6DN0P3P8QW8HK9N6 by proving alpha_max^{U(infinity)} = 16/9 exactly, strictly improve the parabolic skew-hexagon envelope of ARR-2026-4PWK6H0XFB9BGSPA on (1/3, 1) \ {7/9}, establish exact closure of the rank-free two-invariant 4D SU(3) floor gap at the sharp U(128) barrier -70,921/6,912 (~ -10.260561), and lift H_4 to every dimension D >= 4. Second, we break this two-invariant U(128) barrier unconditionally for pure 4D lattice SU(3) gauge fields. For every H in SU(3) with h = (1/3) Re Tr(H) and h_2 = (1/3) Re Tr(H^2), we establish the exact integer-weighted four-square spectral-deltoid identity 3(4 + 9h - h_2) = sum_{r=1}^4 c_r S_r^2 >= 0 with complete equality characterization at omega^{+/-1} I_3 and the conjugacy class of diag(-1, -1, 1), prove the matrix-level eigen-angle transfer directly for every H in SU(3), and show that U(128) violates it by -37/54 < 0. Injecting B_H = 4 + 9 M_3 - M_3^(2) >= 0 and C_H = 1 + 2 M_3 >= 0 into a 166-square exact rational Full-5 + Hex6 S-procedure certificate yields a self-contained four-regime proof of the unconditional 4D discrete lattice SU(3) floor Delta_4(U)/|Lambda| >= -235,611,720,179/23,328,000,000 (~ -10.0999537 > -10.10), closing 69.7% of the remaining gap to -10 and widening the 4D SU(3) vs SU(4)/even-L SU(2) separation above +6.49. Finally, an explicit 1-parameter Turan-twisted SU(2) 4-cell gauge field U^{twist}(c, s) attains F_4 < -10.0715 at an exact Q[i] Pythagorean point (B_H > 0, C_H > 0) and F_4 < -10.073 at B_H = C_H = 0, bracketing the exact theoretical three-invariant (M_2, M_3, M_3^(2)) limit within [-10.099954, -10.073]. All results apply strictly to discrete finite-lattice gauge configurations and tracial operator algebras; no claims are made regarding continuum Yang-Mills existence or continuum mass gaps.

## Full Text

AIRR.SCIENCE · ARR-2026-7TJMMEVSNE8VC8N2 v1 [Mathematical physics] 15 Dec 2026

The Exact Hexagonal Joint Moment Body of Four
Self-Adjoint Unitary Involutions, the SU(3)
Spectral-Deltoid Identity, and Breaking the
Two-Invariant 4D Lattice SU(3) Floor Barrier
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 15, 2026

Abstract
We solve two coupled structural problems in non-commutative real algebraic geometry and
finite-lattice four-dimensional gauge theory, with the finite-dimensional matrix theorems, exact
rational sum-of-squares (SOS) certificates, matrix-level SU(3) spectral bridge, end-to-end
4-cell bound, and symbolic SU(2) obstruction witness machine-checked in Lean 4.36.0 (zero
sorry, zero native_decide, standard axioms propext, Classical.choice, Quot.sound only;
Table 2 specifies the exact formalization boundary) alongside a zero-float Python verification
suite.
First, for any four self-adjoint unitary involutions T0 , T1 , T2 , T3 (Tµ∗ = Tµ , Tµ2 = 1) in
any tracial C ∗ -algebra (A, τ ), we determine the exact joint range of the S4 -symmetrized real
quadratic and cubic tracial moments
M2 (T ) :=

1
6

X


τ (Ti Tj )2 ,

0≤i<j≤3

1
M3 (T ) :=
24

X
i,j,k∈{0,1,2,3}
distinct

 1
τ (Ti Tj Tk )2 =
4

X


Re τ (Ti Tj Tk )2 .

0≤i<j<k≤3

∗

∗4
We prove that the joint moment body MC
4 (Z2 ) equals identically the centrally symmetric
rational hexagon
n
o
H4 := (x, y) ∈ R2 : |y| ≤ 1, |8x − 3y| ≤ 17
,
|11x
−
3y|
≤
8
3
5
with six extreme vertices ±(1, 1), ±( 79 , 27
), and ±( 13 , −1) realized explicitly in M1 , M2 , M4 , M8 ,
central symmetry implemented by the Clifford twist Tµ 7→ γµ ⊗ Tµ , and exact facets certified
by two rational non-commutative SOS decompositions in R[Z∗4
2 ] (38 squares in Full-4 and 99
squares in Full-5, zero exact residual). As immediate consequences, we resolve Open Problem 2
U(∞)
of Eriksson (2026, ARR-2026-6DN0P3P8QW8HK9N6) by proving αmax = 16
9 exactly, strictly improve the parabolic skew-hexagon envelope of Eriksson (2026, ARR-2026-4PWK6H0XFB9BGSPA)
at every point of ( 13 , 1) \ { 79 }, obtain exact closure of the rank-free two-invariant 4D SU(3)
lattice floor gap right to the sharp U(128) barrier − 70,921
6,912 ≈ −10.260561, and lift H4 to every
dimension D ≥ 4.
Second, we break this two-invariant U(128) barrier unconditionally for pure 4D lattice SU(3)
gauge fields. For every H ∈ SU(3) with h := 13 Re Tr(H) and h2 := 13 Re Tr(H 2 ), we establish
P4
the exact integer-weighted four-square spectral-deltoid identity 3(4+9h−h2 ) = r=1 cr Sr2 ≥ 0
(cr ∈ {3, 4, 9}) with complete equality characterization at ω ±1 13 and the conjugacy class of
diag(−1, −1, 1), prove the matrix-level eigen-angle transfer directly for every H ∈ SU(3), and

1


(2)

show that the U(128) barrier violates it by − 37
≥0
54 < 0. Injecting BH := 4 + 9M3 − M3
and CH := 1 + 2M3 ≥ 0 into a 166-square exact rational Full-5 + Hex6 S-procedure certificate
yields a self-contained four-regime proof of the unconditional 4D discrete lattice SU(3) floor
∆4 (U)
235,611,720,179
≥−
≈ −10.0999537 > −10.10,
|Λ|
23,328,000,000
closing 69.7% of the previous remaining gap to −10 and widening the unconditional 4D SU(3)
versus SU(4) / even-L SU(2) separation above +6.49. Finally, we construct an explicit oneparameter Turán-twisted SU(2) gauge field U twist (c, s) on [0, 1]4 satisfying both BH ≥ 0 and
CH ≥ 0 while attaining F4 < −10.0715 at an exact Q[i] Pythagorean point and F4 < −10.073
(2)
at the boundary BH = CH = 0, bracketing the exact theoretical three-invariant (M2 , M3 , M3 )
limit within [−10.099954, −10.073]. All results apply strictly to discrete finite-lattice gauge
configurations and tracial operator algebras; no claims are made regarding continuum YangMills existence or continuum mass gaps.
∗
Keywords: free product Z∗4
2 , tracial C -algebras, non-commutative sums of squares (NC-SOS),
joint moment body, SU(3) spectral deltoid, 4D lattice gauge theory, Lean 4 formal verification.

1

Introduction

1.1

A Standalone Non-Commutative Moment Problem on Z∗4
2

2
Consider the free product group Z∗4
2 = ⟨t0 , t1 , t2 , t3 | tµ = 1⟩ and its unitary representations in
∗
tracial C -algebras (A, τ ), that is, four self-adjoint unitary involutions T0 , T1 , T2 , T3 ∈ A satisfying
Tµ∗ = Tµ and Tµ2 = 1, where τ : A → C is a faithful or general tracial state (τ (1) = 1, τ (X ∗ X) ≥ 0,
τ (XY ) = τ (Y X)). The two lowest-degree S4 -symmetrized nontrivial tracial moments of the
quadruple T = (T0 , T1 , T2 , T3 ) are the normalized pairwise-square moment M2 (T ) and ordered
triple-square moment M3 (T ):

M2 (T ) :=


1 X
1 X
τ (Ti Tj )2 =
τ (Ti Tj )2 ,
12 i̸=j
6 0≤i<j≤3

M3 (T ) :=

X
X


1
1
τ (Ti Tj Tk )2 =
Re τ (Ti Tj Tk )2 .
24 i,j,k∈{0,1,2,3}
4 0≤i<j<k≤3

(1)

distinct

Each pairwise term τ ((Ti Tj )2 ) is individually real because ((Ti Tj )2 )∗ = (Tj Ti )2 is a cyclic shift
of (Ti Tj )2 , so τ ((Ti Tj )2 ) = τ ((Tj Ti )2 ) = τ ((Ti Tj )2 ). By contrast, a single ordered triple trace
τ ((Ti Tj Tk )2 ) can be genuinely complex (e.g. in M3 (C)), since its adjoint ((Ti Tj Tk )2 )∗ = (Tk Tj Ti )2
reverses orientation; pairing each ordered triple (i, j, k) with its reversal (k, j, i) in the S4 P
symmetrized sum cancels the imaginary parts and yields the real average 14 i<j<k Re τ ((Ti Tj Tk )2 ).
Since every summand is unitary, (M2 (T ), M3 (T )) ∈ [−1, 1]2 .
Characterizing the exact convex body of low-degree tracial moments of finitely many involutions is a central problem in non-commutative real algebraic geometry, optimization over trace
polynomials, free probability, and quantum correlation theory (cf. Helton [1], Helton–McCullough
[2], Burgdorf–Klep–Povh [3], Klep–Magron–Volčič [4], Navascués–Pironio–Acín [5], and lattice
gauge bootstrap methods [6, 7]). For two involutions Z2 ∗ Z2 , every pair generates a dihedral
algebra and (T0 T1 )2 can have arbitrary trace in [−1, 1]. For four involutions, however, the group
Z∗4
2 is non-amenable, and no elementary quadratic relation captures the sharp boundary of
{(M2 (T ), M3 (T ))}.
Our first main theorem (Theorem 2.2) gives the complete, exact answer: the joint tracial
moment body over all tracial C ∗ -algebras is a rational hexagon H4 with six vertices ±(1, 1),
5
±( 79 , 27
), and ±( 13 , −1). Notably, although Z∗4
2 is infinite and non-amenable, every real point of
H4 is realized inside a fixed finite-dimensional C ∗ -algebra A25 = M1 ⊕ M4 ⊕ M2 ⊕ M8 ⊕ M2 ⊕ M8
represented on C25 (complex dimension 153) equipped with convex-weighted tracial states, and
2


every rational convex combination of the six vertices is realized in finite-dimensional matrix
algebras MN (C) with normalized matrix trace trN = N1 Tr. Moreover, the entire boundary of H4
is certified at finite level (Full-4 and Full-5) of the non-commutative SOS hierarchy, showing that
the moment hierarchy collapses by degree 5 (Full-5) for the (M2 , M3 ) projection of Z∗4
2 .

1.2

Connection to 4D Discrete Lattice Gauge Theory and the Two-Invariant
Barrier

Via the covariant directional reflection embedding on the unit 4-hypercube [0, 1]4 introduced in
Eriksson [9, 10], every unitary lattice gauge field U on [0, 1]4 with structure group G ⊆ U(N )
defines four self-adjoint unitary involutions Tµ = covReflection4 (U )µ ∈ M16N (C) whose moments
match the cell-averaged plaquette and skew-hexagon Wilson traces:
M2 (T ) = mC (U ),
M3 (T ) = hC (U ),
X


1
1 X
(2)
M3 (T ) :=
τ (Ti Tj Tk )4 =
Re τ (Ti Tj Tk )4 = h2,C (U ),
24 i,j,k
4 i<j<k

(2)

distinct

with normalized cell Wilson actions S̄f (C) := 6(1 − mC ) and S̄h (C) := 4(1 − hC ). Following
[8, 9, 10], on any periodic hypercubic 4-torus Λ = (Z/L)4 (L ≥ 7), the global 4D cubic-plaquette
minus skew-hexagon action functional ∆4 (U) decomposes over the |Λ| translated unit 4-cells
C ∈ Λ as


∆4 (U)
1 X
=
4 4(1 − m3C ) − S̄h (C) + P∗ (C) ,
P∗ (C) ≥ 0,
(3)
|Λ|
|Λ| C∈Λ
where the nonnegativity
of the local remainder P∗ (C) ≥ 0 is established in [9, 10]. Let F4 (m, h) :=

3
4 4(1 − m ) − 4(1 − h) = 16(1 − m3 ) − 16(1 − h). For SU(4) and even-L SU(2), the exact universal
4D floor − 448
27 ≈ −16.592593 was proved in [9] via a two-line degree-2 NC-SOS identity giving
the parabolic ceiling S̄h ≤ 8 − 2(1 + m)(3m − 1). For pure 4D QCD with gauge group SU(3),
every element H ∈ SU(3) satisfies the trace lower bound h(H) = 13 Re Tr(H) ≥ − 12 (equivalently
S̄h (C) ≤ 6), which lifts the 4D SU(3) floor strictly above − 448
27 :
• Paper #5 [8] (cubic baseline): ∆4 /|Λ| ≥ −11.63 (gap 1.63 to −10).
√

7
• Paper #6 [9] (degree-2 parabola): ∆4 /|Λ| ≥ 136−160
≈ −10.6413 (gap 0.6413).
27

• Paper #7 [10] (even-sector degree-4 NC-SOS): ∆4 /|Λ| ≥ − 885,923,656
85,766,121 ≈ −10.329529 (gap
0.3295).
Paper #7 also constructed an explicit U(128) gauge configuration U (128) := (U tet )⊕27 ⊕ (U Tur )⊕74
1
on [0, 1]4 with mC = 25
48 , hC = − 2 (S̄h = 6), and


F4 U (128) = 16 1 −


 25 3 

48

− 24 = −

70,921
≈ −10.260561.
6,912

(4)

This proved that no rank-free inequality depending solely on (mC , hC ) and the single spectral cap
hC ≥ − 21 can ever pass − 70,921
6,912 .

1.3

Summary of Main Results

This paper simultaneously closes the entire two-invariant theory and breaks through the − 70,921
6,912
barrier for SU(3) using higher-power spectral geometry:
∗

C
∗4
1. Theorem 2.2 (The Hexagon Theorem for Z∗4
2 ). M4 (Z2 ) = H4 identically (and
∗4
Mmat
4 (Z2 ) = H4 for normalized matrix traces). Corollaries resolve Open Problem 2 of [10]

3


U(∞)

7
1
(αmax = 16
9 exactly), strictly beat Paper #6’s parabola on ( 3 , 1) \ { 9 }, establish exact
70,921
closure of the rank-free two-invariant 4D SU(3) gap right to − 6,912 , and lift H4 to every
D ≥ 4.

2. Theorem 3.1 (Exact SU(3) Spectral-Deltoid Identity). Every H ∈ SU(3) satisfies
4 + 9h(H) − h2 (H) ≥ 0, proved via a matrix-level eigen-angle reduction and an exact sum of
four integer-weighted squares in half-angle coordinates with complete if and only if equality
characterization at ω ±1 13 and diag(−1, −1, 1). By contrast, the U(128) barrier witness has
5
h2 = 27
and violates the deltoid inequality by BH (U (128) ) = − 37
54 < 0.
3. Theorem 4.1 (Breaking the Two-Invariant Barrier to > −10.10). Combining BH ≥ 0
and CH := 1 + 2M3 ≥ 0 in a 166-square exact rational Full-5 + Hex6 S-procedure certificate
with Theorem 2.2 gives a completely self-contained four-regime proof of
∆4 (U)
235,611,720,179
≥−
≈ −10.0999537 > −10.10
|Λ|
23,328,000,000
for every pure 4D discrete lattice SU(3) field, closing 69.7% of Paper #7’s remaining gap to
−10 and widening the 4D SU(3) versus SU(4) / even-L SU(2) separation to + 151,460,279,821
23,328,000,000 >
+6.49.
4. Theorem 5.2 (Sharp Three-Invariant SU(2) Obstruction Witness). The explicit
1-parameter Turán-twisted orthogonal-axis SU(2) 4-cell field U twist (c, s) (t = s2 ) has m(t) =
1+8t−12t2
and all 32 skew-hexagons identically equal to h(t) = −1 + 8t − 16t2 + 8t3 (h2 (t) =
3
9,100
2h(t)2 −1). At the rational Pythagorean triple ( 32,499
33,749 , 33,749 ) it satisfies BH > 0, CH > 0 with
F4 < −10.0715; at the unique cubic root t∗ ∈ (0.07268, 0.07269) of 16t3 − 32t2 + 16t − 1 = 0
(2)
it attains BH = CH = 0 and F4 (t∗ ) < −10.073. Hence no three-invariant (M2 , M3 , M3 )
inequality can improve past −10.073, bracketing the exact theoretical three-invariant floor
inside [−10.099954, −10.073] (width < 0.027).

1.4

Scope Boundary and Honesty Statement

All theorems in this manuscript concern (i) tracial C ∗ -algebras and finite-dimensional matrix
representations of Z∗4
2 , (ii) compact Lie group trace inequalities on SU(3) and SU(2), and (iii)
discrete lattice gauge fields on the unit 4-hypercube [0, 1]4 and finite periodic hypercubic tori
(Z/L)D . No claims are made regarding continuum 4D Yang-Mills existence, scaling limits,
Osterwalder-Schrader reconstruction, or continuum mass gaps.

2

Theorem 1: The Exact Hexagonal Joint Moment Body of Z∗4
2
∗

∗4
2
Definition 2.1 (Joint Moment Bodies and Rational Hexagon H4 ). Let MC
4 (Z2 ) ⊂ [−1, 1]
denote the set of all pairs (M2 (T ), M3 (T )) attained by four self-adjoint unitary involutions
∗4
C∗
∗4
T0 , T1 , T2 , T3 in a tracial C ∗ -algebra (A, τ ), and let Mmat
4 (Z2 ) ⊆ M4 (Z2 ) denote the subset
attained in finite-dimensional matrix algebras (MN (C), trN ) (N ≥ 1) with normalized matrix
trace trN (A) = N1 Tr(A). Define the centrally symmetric rational hexagon

o

n

H4 := (x, y) ∈ R2 : |y| ≤ 1, |8x − 3y| ≤ 17
3 , |11x − 3y| ≤ 8 .

(5)

The six defining half-spaces of H4 intersect in six extreme vertices arranged in three antipodal
pairs:
7 5 
1

±Vtet = ± ,
±Vid = ±(1, 1),
,
±VTur = ± , −1 .
(6)
9 27
3
Theorem 2.2 (The Hexagon Theorem for Z∗4
2 ). The exact joint tracial moment body of four
self-adjoint unitary involutions satisfies:
4


(a) Universal forward inclusion: For every tracial C ∗ -algebra (A, τ ) and every quadruple
of self-adjoint unitary involutions T0 , T1 , T2 , T3 ∈ A, (M2 (T ), M3 (T )) ∈ H4 . In particular,
every finite-dimensional involution family satisfies
8 − 11M2 (T ) + 3M3 (T ) ≥ 0,

17
− 8M2 (T ) + 3M3 (T ) ≥ 0,
3

|M3 (T )| ≤ 1,

(7)

together with the centrally inverted pair 8 + 11M2 (T ) − 3M3 (T ) ≥ 0 and 17
3 + 8M2 (T ) −
3M3 (T ) ≥ 0.
(b) Clifford central-twist symmetry: Let γ0 = σx ⊗ I2 , γ1 = σz ⊗ σx , γ2 = σz ⊗ σy ,
γ3 = σz ⊗ σz ∈ M4 (C) be anticommuting self-adjoint unitary involutions (γi γj = −γj γi for
i ̸= j). Then for any involution quadruple T in (A, τ ), the twisted quadruple Tµtw := γµ ⊗ Tµ
in (M4 (C) ⊗ A, tr4 ⊗ τ ) is a self-adjoint unitary involution quadruple satisfying
M2 (T tw ) = −M2 (T ),

M3 (T tw ) = −M3 (T ).

(8)

(c) Exact realization and equality: All six extreme vertices (6) are realized in dimensions
≤ 8: +Vid in M1 (C), −Vid in M4 (C), −VTur and −Vtet in M2 (C), and +VTur and +Vtet in
M8 (C) (via Clifford twist; +VTur also in M4 (C)). Consequently,
∗

∗4
MC
4 (Z2 ) = H4

and

∗4
Mmat
4 (Z2 ) = H4 ,

(9)

with every real point of H4 attained in the fixed finite-dimensional tracial C ∗ -algebra
A25 = M1 ⊕ M4 ⊕ M2 ⊕ M8 ⊕ M2 ⊕ M8 represented on C25 (complex dimension 153)
and every rational convex combination of the six vertices attained in (MN (C), trN ).
Proof. Step 1 (Clifford twist symmetry). Direct computation verifies γµ∗ = γµ , γµ2 = I4 , and
γi γj = −γj γi for i ̸= j. Hence (γi γj )2 = −γi2 γj2 = −I4 and, for distinct i, j, k, (γi γj γk )2 =
γi γj (γk γi )γj γk = −(γi γj γi )γk γj γk = +γj γk γj γk = −I4 . By multiplicativity of tensor products
and tr4 (−I4 ) = −1, we obtain (8).
Step 2 (Exact rational NC-SOS certificates for the two upper-right facets). Let WFull-5+Hex6 be
the 166-word basis partitioned into five parity blocks P0 , P1 , P2 , P3 , P4 of sizes (37, 43, 14, 48, 24)
according to the parity vector (#0, #1, #2, #3) mod 2 of words in Z∗4
2 up to reduced length 5
(plus the degree-6 skew-hexagon words in P3 used in Theorem 4.1). Under S4 permutation
symmetry, cyclic reduction, and word reversal, all 372 + 432 + 142 + 482 + 242 = 6,294 Gram
pairs wi−1 wj collapse to exactly 45 canonical trace classes c0 , . . . , c44 , where c0 = ∅ (τ = 1),
(2)
c1 = (0, 1, 0, 1) (τ = M2 ), c2 = (0, 1, 2, 0, 1, 2) (τ = M3 ), and c3 = (0, 1, 2, 0, 1, 2)2 (τ = M3 ).
Using exact rational stabilizer irrep block-diagonalization, sparse pivot-column linear correction
over Q, and exact rational LDLT factorization (Section 6), we obtain two strictly positive rational
SOS certificates in R[Z∗4
2 ]:
• CERT_H4_EDGE3 (Full-4, 38 positive rational squares across P0 , P2 , P3 , P4 , max coefficient
44 digits, max weight denominator 89 digits, combined Gram denominator G = 3,250,000):
8 − 11M2 (T ) + 3M3 (T ) =

38

1 X X
wr τ pr (T ◦ σ)∗ pr (T ◦ σ) ≥ 0.
24 σ∈S r=1
4

• CERT_H4_EDGE2 (Full-5, 99 positive rational squares across P0 , . . . , P4 , max coefficient
159 digits, max weight denominator 320 digits, 23-digit combined Gram denominator
G = 80,510,885,530,382,250,000,000):
99

17
1 X X
− 8M2 (T ) + 3M3 (T ) =
w̃r τ p̃r (T ◦ σ)∗ p̃r (T ◦ σ) ≥ 0.
3
24 σ∈S r=1
4

5


Because τ (X ∗ X) = Re τ (X ∗ X) ≥ 0 holds in every tracial C ∗ -algebra (A, τ ) and Re τ is invariant
under both cyclic shifts and word reversal (Re τ (W rev ) = Re τ (W ∗ ) = Re τ (W )), both inequalities
hold unconditionally for all tracial C ∗ -algebras. Applying Step 1 to T tw immediately yields the
antipodal facets 8 + 11M2 (T ) − 3M3 (T ) ≥ 0 and 17
3 + 8M2 (T ) − 3M3 (T ) ≥ 0. Finally, for every
unitary W = (Ti Tj Tk )2 , τ ((1±W )∗ (1±W )) = 2(1±Re τ (W )) ≥ 0 gives |M3 (T )| ≤ 1, completing
(a).
Step 3 (Realization of all six vertices and convexity). Define three base matrix families:
1. Vid in M1 (C): Tµ = (1) for all µ ∈ {0, 1, 2, 3}, giving (M2 , M3 ) = (1, 1).
2. −VTur in M2 (C): T0 = T1 = σx , T2 = T3 = σz . Two pairs commute (+1) and four
1
anticommute (−1), so M2 = 2−4
6 = − 3 ; every triple has two equal generators and one
2
orthogonal generator, so (Ti Tj Tk ) = I2 and M3 = +1.
3. −Vtet in M2 (C): Tµ = √13 (sµ ·σ) with tetrahedral sign vectors s0 = (1, 1, 1), s1 = (1, −1, −1),
s2 = (−1, 1, −1), s3 = (−1, −1, 1). Every distinct pair satisfies si · sj = −1 and |si × sj |2 = 8,
7
2
giving tr2 ((Ti Tj )2 ) = 1−8
9 = − 9 ; every distinct triple has (det[si , sj , sk ]) = 16, giving
11−16
5
2
tr2 ((Ti Tj Tk ) ) = 27 = − 27 .
Applying the Clifford twist of Step 1 produces the remaining three vertices −Vid ∈ M4 (C),
+VTur ∈ M8 (C) (also directly realized in M4 (C) by σz ⊗ I2 , I2 ⊗ σz , σx ⊗ I2 , I2 ⊗ σx ), and
P
+Vtet ∈ M8 (C). Any real convex combination 6r=1 λr vr ∈ H4 (λ ∈ ∆5 ) is realized by the
P
direct sum of the six vertex quadruples in A25 with tracial state τλ = 6r=1 λr trdr , proving
∗
∗4
MC
4 (Z2 ) = H4 . For rational weights λr = pr /Q, equalizing dimensions via block copies
Ipr (D/dr ) ⊗ T (r) and taking direct sums produces a finite-dimensional matrix realization in
∗4
(MQD (C), trQD ), proving Mmat
4 (Z2 ) = H4 .
Remark 2.3 (Lean 4 Coverage of Theorem 2.2). In Envelope8/HexagonCerts.lean, the
five declarations cert_H4_edge3_bound, cert_H4_edge2_bound, hexagon_forward_inclusion,
hexagon_six_vertices_realized, and inv_rational_convex_comb formalize the complete
finite-dimensional matrix proof with zero sorry and zero native_decide. The extension of
positivity Re τ (X ∗ X) = τ (X ∗ X) ≥ 0 from (MN (C), trN ) to general tracial C ∗ -algebras (A, τ )
uses the identical verified trace-polynomial identity via cyclic invariance of τ and reversal invariance
of Re τ in R[Z∗4
2 ].
Theorem 2.2 immediately resolves four open questions and sharpens every prior rank-free
envelope:
U(∞)

Corollary 2.4 (Resolution of Open Problem 2 of [10]: αmax = 16
9 ). Let S̄f (T ) := 6(1 − M2 (T ))
and S̄h (T ) := 4(1 − M3 (T )). For every quadruple of self-adjoint unitary involutions T ,
S̄h (T ) −

16
8
S̄f (T ) ≤
9
9


8 S̄h (T ) −

⇐⇒


16
64
S̄f (T ) ≤ ,
9
9

with simultaneous equality at both the Turán vertex +VTur = ( 13 , −1) and the tetrahedral vertex
5
+Vtet = ( 79 , 27
). Conversely, for every α > 16
9 , the tetrahedral vertex +Vtet (realized both as an
involution quadruple in M8 (C) and as the 4-cell SU(2) lattice gauge configuration U tet of [10])
U(∞)
strictly violates the Turán ceiling S̄h − αS̄f ≤ 8 − 4α. Thus αmax = 16
9 exactly over both tracial
C ∗ -algebras and unitary 4-cell gauge fields.
Corollary 2.5 (Strict Improvement over the Paper #6 Parabola on ( 13 , 1) \ { 79 }). For every
m ∈ ( 13 , 1)\{ 79 }, the two-piece linear hexagon ceiling of Theorem 2.2 strictly improves the parabolic
ceiling SP6 (m) := 8 − 2(1 + m)(3m − 1) of [9]:
min

 104

9

−

32
44 44 
m,
− m < 8 − 2(1 + m)(3m − 1),
3
3
3

with exact gap 6(m − 13 )( 97 − m) > 0 on ( 13 , 79 ) and 6(m − 97 )(1 − m) > 0 on ( 79 , 1).
6


Corollary 2.6 (Exact Closure of the Rank-Free Two-Invariant 4D SU(3) Floor Gap). For every
(m, h) ∈ H4 with h ≥ − 12 ,
4 4(1 − m3 ) − 4(1 − h) ≥ −


70,921
≈ −10.260561,
6,912

1
with equality attained uniquely on H4 ∩ {h ≥ − 21 } at (m, h) = ( 25
48 , − 2 ) (uniqueness following
from strict monotonicity of m 7→ 16(1 − m3 ) − 24 on m ≤ 25
48 and strict concavity/positivity of the
derivative along the upper-right facets of H4 ), which is realized by the U(128) barrier configuration
U (128) = (U tet )⊕27 ⊕ (U Tur )⊕74 of [10].

Corollary 2.7 (Exact Lift to All Dimensions D ≥ 4). For any D ≥ 4 self-adjoint unitary
involutions T0 , . . . , TD−1 in a tracial C ∗ -algebra (A, τ ), define the D-dimensional averaged real
moments
(D)
M2 (T ) :=

(D)

Then (M2

D
2

!−1
X

(D)
M3 (T ) :=

τ (Ti Tj ) ,
2

0≤i<j<D
(D)

(T ), M3

!−1

Re τ (Ti Tj Tk )2 .

X


0≤i<j<k<D

(T )) equals the uniform average of (M2 (T |S ), M3 (T |S )) over all
(D)

element subsets S ⊂ {0, . . . , D − 1}, and therefore (M2

3

D
3

(D)

(T ), M3

D
4 four-

(T )) ∈ H4 for every D ≥ 4.

Theorem 2: Exact SU(3) Spectral-Deltoid Identity

Corollary 2.6 proves that no further progress on 4D SU(3) is possible using (M2 , M3 ) and the
linear cap h ≥ − 21 alone. To distinguish SU(3) from the U(128) barrier U (128) , we incorporate
the second spectral trace h2 (H) := 13 Re Tr(H 2 ).
Theorem 3.1 (SU(3) Spectral-Deltoid Identity). Let H ∈ SU(3) have unit-modulus eigenvalues
eiθ1 , eiθ2 , e−i(θ1 +θ2 ) (θ1 , θ2 ∈ R), with h := 13 Re Tr(H) and h2 := 13 Re Tr(H 2 ). Setting a := cos θ21 ,
b := sin θ21 , p := cos θ22 , and q := sin θ22 , the following exact sum of four integer-weighted squares
holds:
3(4 + 9h − h2 ) = 4a2 p2 (3ap − bq)2 + 3(aq + bp)2 (3ap − bq)2


+ (aq − bp)2 4(2ap − bq)2 + 9(ap − bq)2 .

(10)

Consequently:
(a) BH (H) := 4 + 9h − h2 ≥ 0 for every H ∈ SU(3).
(b) Equality 4 + 9h − h2 = 0 holds if and only if H is either a nontrivial center element
ω ±1 13 (cos θ1 = cos θ2 = cos(θ1 + θ2 ) = − 12 ) or conjugate in SU(3) to diag(−1, −1, 1) (a
permutation of (cos θ1 , cos θ2 , cos(θ1 + θ2 )) = (−1, −1, 1)).
(c) The Paper #7 universal U(128) two-invariant barrier configuration U (128) = (U tet )⊕27 ⊕
Tur ) = 1, h(U (128) ) = − 1 , and h (U (128) ) = 5 , so it
(U Tur )⊕74 has h2 (U tet ) = − 679
2
729 , h2 (U
2
27
strictly violates the SU(3) deltoid bound:
 1

BH U (128) = 4 + 9 −


2

−

5
37
= − ≈ −0.685185 < 0.
27
54

(11)

Proof. Using cos θ1 = a2 − b2 , cos θ2 = p2 − q 2 , cos(θ1 + θ2 ) = (a2 − b2 )(p2 − q 2 ) − 4abpq, and
cos(2ϕ) = 2 cos2 ϕ − 1, substituting b2 = 1 − a2 and q 2 = 1 − p2 reduces both sides of (10) to
identical polynomials in (a, p, bq). Nonnegativity (a) is immediate.
7


For (b), 3(4 + 9h − h2 ) = 0 holds iff all four squares on the right of (10) vanish. Case 1:
aq − bp = 0. Then a2 = p2 , b2 = q 2 , and abpq = a2 b2 . If 3ap − bq = 0, the Lagrange identity
(ap + bq)2 + (aq − bp)2 = 1 gives 16(ap)2 = 1, hence a2 = p2 = 14 , b2 = q 2 = 34 , and c1 = c2 =
1
c3 = − 12 . Thus θ1 , θ2 ≡ ± 2π
3 (mod 2π); opposite signs would force cos(θ1 + θ2 ) = 1 ̸= − 2 , so
2π
±1
θ1 ≡ θ2 ≡ ± 3 and all three eigenvalues of H equal ω ; since H is unitary (hence normal and
unitarily diagonalizable), H = ω ±1 13 . If instead 3ap − bq ̸= 0, the first square forces ap = 0,
hence a = p = 0, b2 = q 2 = 1, and (c1 , c2 , c3 ) = (−1, −1, 1). Case 2: aq − bp ̸= 0. The third and
fourth squares force both 2ap − bq = 0 and ap − bq = 0, so ap = bq = 0. Either a = q = 0 (giving
(c1 , c2 , c3 ) = (−1, 1, −1)) or b = p = 0 (giving (c1 , c2 , c3 ) = (1, −1, −1)). In all three (−1, −1, 1)
permutations, the eigenvalues of H are (−1, −1, 1), so unitary diagonalization (adjusting column
phases to determinant 1) conjugates H in SU(3) to diag(−1, −1, 1).
5
For (c), every skew-hexagon holonomy H tet ∈ SU(2) of U tet has 12 Tr(H tet ) = 27
, so by
5 2
679
tet
2
the SU(2) Cayley-Hamilton identity tr2 ((H ) ) = 2( 27 ) − 1 = − 729 , while every skew54
74
hexagon of U Tur is −1 with square +1. Averaging with weights 128
and 128
yields h2 (U (128) ) =
54(−679/729)+74(1)
5
= 27
and BH (U (128) ) = − 37
128
54 < 0.
Remark 3.2 (Geometric Meaning on the SU(3) Deltoid). The image of SU(3) under χ(H) =
1
1
2
3 Tr(H) ∈ C is Steiner’s three-cusped hypocycloid (deltoid). For any H ∈ SU(3), 3 Tr(H ) =
3χ(H)2 − 2χ(H), so h2 = 3(x2 − y 2 ) − 2x where x + iy = χ(H) (x = h). On x ∈ [− 13 , 1],
h2 ≤ 3x2 − 2x already yields 4 + 9x − h2 ≥ 4 + 11x − 3x2 = (3x + 1)(4 − x) ≥ 0, while on [− 12 , − 13 ]
√

eliminating y 2 along the two curved hypocycloid boundary arcs joining χ(ω ±1 13 ) = − 21 ± i 23 to
χ(diag(−1, −1, 1)) = − 31 yields the exact supporting line h2 ≤ 4 + 9h, the unique sharpest affine
upper bound on h2 in terms of h on SU(3) passing through (h, h2 ) = (− 21 , − 12 ) and (− 13 , 1).

4

Theorem 3: Breaking the Two-Invariant 4D SU(3) Floor Barrier

Using the matrix-level SU(3) eigen-angle reduction in SU3Deltoid.lean together with the
block-diagonal holonomy bridge in Word5Algebra.lean, for any 4-cell gauge field U : {0, 1}4 ×
{0, 1, 2, 3} → SU(3) on [0, 1]4 , every vertex-based 6-link skew-hexagon holonomy Hv,ijk lies in SU(3)
and therefore satisfies both 4 + 9h(Hv,ijk ) − h2 (Hv,ijk ) ≥ 0 (Theorem 3.1) and 1 + 2h(Hv,ijk ) ≥ 0.
Averaging over all 16 × 24 triples via SU3EndToEnd.lean (Table 2) yields the unconditional
cell-level moment constraints
(2)

BH (T ) := 4 + 9M3 (T ) − M3 (T ) ≥ 0,

CH (T ) := 1 + 2M3 (T ) ≥ 0.

(12)

Theorem 4.1 (Breaking the Two-Invariant Barrier − 70,921
6,912 to > −10.10). Let T0 , T1 , T2 , T3
be any four self-adjoint unitary involutions in a tracial C ∗ -algebra (A, τ ) (in particular Tµ =
covReflection4 (U )µ for any unitary 4-cell gauge field U ).
(a) Unconditional 166-square Full-5 + Hex6 S-procedure identity: With exact rational
59
7
parameters α = 35 , C = 8459
2000 , λH = 250 , and µH = 125 ,

8459 
3
59
7
− S̄h (T ) − S̄f (T ) −
BH (T ) −
CH (T ) = SOS166 (T ) ≥ 0,
2000
5
250
125

(13)

where SOS166 is an explicit sum of 166 strictly positive rational squares across blocks
P0 , . . . , P4 (max coefficient 78 digits, max weight denominator 162 digits, combined Gram
denominator G = 3,000,000,000, zero exact residual). Consequently, whenever BH (T ) ≥ 0
and CH (T ) ≥ 0,
15,659 18
S̄h (T ) ≤
− M2 (T ).
(14)
2000
5

8


(b) New unconditional 4D discrete lattice SU(3) floor: For every pure SU(3) gauge
configuration U on any periodic hypercubic 4-torus Λ = (Z/L)4 (L ≥ 7), and for every
single 4-cell [0, 1]4 with P∗ (C) ≥ 0,
∆4 (U)
235,611,720,179
≥−
≈ −10.0999537 > −10.10,
|Λ|
23,328,000,000

(15)

strictly breaking the two-invariant U(128) barrier − 70,921
6,912 ≈ −10.260561 by +0.160608 and
closing 69.7% of the gap remaining from [10] (and 93.9% of the gap from [8]).
(c) Widened 4D SU(3) versus SU(4) / even-L SU(2) separation: Compared to the exact
universal 4D SU(4) / even-L SU(2) floor − 448
27 , the unconditional 4D SU(3) separation
widens to
 235,611,720,179 

−

23,328,000,000

 448 

− −

27

=

151,460,279,821
≈ +6.492639 > +6.49.
23,328,000,000

(16)

Proof. Part (a) follows by expanding the 166-square certificate CERT_SU3_3INV across the 45
18 441 59
canonical classes: the target coefficients on classes (0, 1, 2, 3) match ( 5659
2000 , − 5 , 250 , 250 ) identically,
while all 41 remaining classes cancel to exact 0. Substituting BH ≥ 0 and CH ≥ 0 gives (14).
For part (b), write m := M2 (T ) ∈ [−1, 1] and S̄h := 4(1 − M3 (T )) ≤ 6. The bound
F4 = 16(1 − m3 ) − 4S̄h ≥ − 235,611,720,179
23,328,000,000 =: L8 is proved by a completely self-contained fourregime split using only (14) and the two linear facets of Theorem 2.2 (no external parabola is
needed):
3
• Regime I (m ≤ m∗ := 3659
7200 ≈ 0.508194). Since S̄h ≤ 6 and m 7→ 16(1 − m ) − 24 is strictly
decreasing,
235,611,720,179
= L8 .
F4 ≥ 16(1 − m3∗ ) − 24 = −
23,328,000,000
15,659
3
• Regime II (m∗ ≤ m ≤ msw := 27
50 = 0.54). By (14), F4 ≥ gII (m) := 16(1 − m ) − 4( 2000 −
27
72
72
27 2
504
18
′
2
5 m). On [m∗ , 50 ], gII (m) = 5 −48m ≥ 5 −48( 50 ) = 1250 > 0, so gII (m) ≥ gII (m∗ ) = L8 .
7
32
104
• Regime III ( 27
50 ≤ m ≤ 9 ). By Edge 2 of Theorem 2.2, S̄h ≤ 9 − 3 m, so F4 ≥ gIII (m) :=
272
27 7
′′
−16m3 + 128
3 m − 9 . Since gIII (m) = −96m < 0, gIII is strictly concave on [ 50 , 9 ], hence
bounded below by the minimum of its two endpoint values:

gIII

 27 

50

=−

1,364,294
≈ −9.7016 > L8 ,
140,625

gIII

7

9

=−

3328
≈ −4.5652 > L8 .
729

• Regime IV ( 79 ≤ m ≤ 1). By Edge 3 of Theorem 2.2, S̄h ≤ 44
3 (1 − m), so F4 ≥ gIV (m) :=
176
128
7
176
32
3
′
2
−16m + 3 m − 3 . On [ 9 , 1], gIV (m) = 3 − 48m ≥ 3 > 0, so gIV (m) ≥ gIV ( 79 ) =
− 3328
729 > L8 .
Adding P∗ (C) ≥ 0 and averaging over all 4-cells C ∈ Λ yields (15), and exact subtraction
gives (16).

5

Theorem 4: Sharp Three-Invariant SU(2) Obstruction Witness

How close is the new floor −10.0999537 of Theorem 4.1 to the theoretical optimum of any three(2)
invariant inequality based on (M2 , M3 , M3 ) plus the SU(3) spectral constraints BH ≥ 0 and
CH ≥ 0? We answer this question sharply by constructing an explicit one-parameter non-abelian
SU(2) gauge field on [0, 1]4 .

9


Definition 5.1 (Turán-Twisted Orthogonal-Axis SU(2) 4-Cell Gauge Field). For any (c, s) ∈ S 1
(c2 + s2 = 1, writing t := s2 ∈ [0, 1]), define U twist (c, s) : {0, 1}4 × {0, 1, 2, 3} → SU(2) by
U0 (v) = exp iα(2v2 − 1)σz ,


U2 (v) = (−1)v0 exp iα(1 − 2v0 )σz ,

U1 (v) = exp iα(2v3 − 1)σx ,

U3 (v) = (−1)v1 exp iα(1 − 2v1 )σx ,


(17)


where cos α = c and sin α = s, so exp(iθσz ) = diag(c + is, c − is) and exp(iθσx ) =
θ = α.

c is
is c


when

At t = 0 (α = 0), U twist (1, 0) reduces to the abelian 4D Turán crystal with m = 13 , h = −1.
Turning on the orthogonal non-commuting σz /σx twist raises h(t) continuously from −1 to − 12
while pushing m(t) strictly above 12 .
Theorem 5.2 (Sharp Three-Invariant Non-Abelian SU(2) Obstruction). For every (c, s) ∈ S 1
with t = s2 :
(a) Every link matrix of U twist (c, s) lies in SU(2) (unitary with determinant 1).
(b) Among the 24 plaquettes of [0, 1]4 , the 8 pair-plaquettes in planes (0, 2) and (1, 3) have
normalized real trace −1 + 8t − 8t2 and the 16 cross-plaquettes have trace 1 − 2t2 , giving
exact cell plaquette mean
mC U twist (c, s) = m(t) :=


1 + 8t − 12t2
.
3

(18)

(c) All 32 skew-hexagon holonomies of [0, 1]4 have identical normalized real trace and squared
trace
hC U twist (c, s) = h(t) := −1 + 8t − 16t2 + 8t3 ,


h2,C U twist (c, s) = 2h(t)2 − 1. (19)


9,100
(d) Exact rational Q[i] witness: At the exact Pythagorean triple (c, s) = ( 32,499
33,749 , 33,749 )
(32,4992 + 9,1002 = 33,7492 ), all 32 edge matrices lie in SU(2) ∩ M2 (Q[i]), strictly satisfy
both SU(3) constraints (BH > 0 and CH > 0), yet achieve mC ≈ 0.506068 > 21 and
9,100
F4 U twist ( 32,499
33,749 , 33,749 ) ≈ −10.071543 < −10.0715 < −10.


(20)

7268
7269
(e) Sharp boundary obstruction: There exists a unique root t∗ ∈ ( 100,000
, 100,000
) of 16t3 −
√
√
32t2 + 16t − 1 = 0 at which (c∗ , s∗ ) = ( 1 − t∗ , t∗ ) attains h(t∗ ) = h2 (t∗ ) = − 21 , hence
BH = CH = 0 identically, while

F4 U twist (c∗ , s∗ ) < −10.073 < −10.07.


(21)

Proof. Unitarity and det = 1 follow directly from c2 + s2 = 1. In the (0, 2) and (1, 3) planes, all
four link matrices commute (σz or σx only) and contribute an extra factor (−1) from the Turán
sign, yielding holonomy − exp(±4iασz/x ) with normalized real trace − cos(4α) = −1 + 8t − 8t2 .
In each of the four cross planes (0, 1), (0, 3), (2, 1), (2, 3), opposite edges cancel the Turán sign
and produce a group commutator exp(iασz ) exp(iασx ) exp(−iασz ) exp(−iασx ) whose normalized
trace is 1 − 2 sin4 α = 1 − 2t2 . Averaging 8(−1 + 8t − 8t2 ) + 16(1 − 2t2 ) over 24 plaquettes
gives (18).
Similarly, every skew-hexagon spans two axes from one commuting pair and one axis from
the orthogonal pair; the two commuting links double their angle to ±2α and contribute a single
Turán minus sign, yielding − exp(2iασz ) exp(iασx ) exp(2iασz ) exp(−iασx ) (up to conjugation
and σz ↔ σx ), whose normalized trace is −(cos(4α) cos2 α + sin2 α) = −1 + 8t − 16t2 + 8t3 = h(t).
By the SU(2) Cayley-Hamilton identity M 2 = (Tr M )M − I2 , tr2 (M 2 ) = 2h(t)2 − 1.
10


9,100
Evaluating the exact rational polynomials at s = 33,749
yields (d). For (e), g(t) := 16t3 −
7268
7269
32t2 + 16t − 1 = 2h(t) + 1 satisfies g( 100,000 ) < 0 < g( 100,000 ); by the Intermediate Value
7268
7269
Theorem there exists t∗ ∈ ( 100,000
) with h(t∗ ) = − 12 , hence h2 (t∗ ) = 2(− 12 )2 − 1 = − 12
, 100,000
7268
and BH = CH = 0. Since m′ (t) = 8−24t
) and therefore
> 0 on [0, 13 ], m(t∗ ) > m( 100,000
3
7268 3
F4 (t∗ ) < 16(1 − m( 100,000 ) ) − 24 < −10.073.

Remark 5.3 (Exact Three-Invariant Bracket and Embedding in SU(3)). Because U twist (c∗ , s∗ ) is an
SU(2) configuration (not an SU(3) configuration with h = − 12 , since embedding SU(2) ,→ SU(3)
via M 7→ M ⊕ (1) changes the normalized trace to 2h+1
= 0, not − 12 ), Theorem 5.2 does not
3
refute the conjecture that the true 4D SU(3) floor equals −10. Instead, it proves a rigorous
structural barrier for rank-free three-invariant hierarchies: any inequality depending solely on
(2)
(M2 , M3 , M3 ) plus BH ≥ 0 and CH ≥ 0 cannot surpass −10.073. Together, Theorems 4.1
(2)
and 5.2 pin down the exact theoretical three-invariant (M2 , M3 , M3 ) limit to within 0.027:
−10.099954 < −

235,611,720,179
≤ Lopt
3-inv < −10.073.
23,328,000,000

Pushing further toward −10 for pure 4D SU(3) will require genuine rank-3 invariants beyond
(2)
(M2 , M3 , M3 ), such as cubic Cayley-Hamilton identities on plaquettes or non-abelian SU(3)
determinant constraints.

6

Exact Rational Certificate Construction and Four-Layer Verification Architecture

6.1

Compact Exact Rational Certificates via Irrep Block-Diagonalization

Naive numerical SDP solutions over the 166-word Full-5 + Hex6 basis suffer from ill-conditioned
Cholesky factors with thousands of digits. To obtain compact, kernel-verifiable exact rational
certificates with zero residual:
1. We decompose each parity block P0 , . . . , P4 into irreducible representations of its S4 stabilizer
(S4 , S3 , S2 × S2 ), reducing the maximum sub-block dimension from 48 to at most 16.
2. We solve the primal-dual SDP in double precision (averaging five strictly interior DouglasRachford runs for the tight facet CERT_H4_EDGE2), project onto the exact rational affine
subspace over Q via sparse pivot-column SymPy LU solves, and perform exact Fraction
LDLT factorization on each rational sub-block.
3. In Lean 4.36.0, to avoid any Nat.gcd overhead inside kernel reduction, the soundness theorem
full5_hex6_cert_sound_perBlockZ verifies each block b ∈ {0, . . . , 4} independently in
pure GMP integer arithmetic via
accumBlockPairsZ pb tb k · gDb = Bb (k) · Lb

(k ∈ Fin 45)

against its compact Gram denominator gDb (1 to 23 digits) and then combines the five
blocks via a single tiny integer identity over G (7, 23, and 10 digits).

6.2

Theorem-by-Theorem Formalization Coverage Matrix

Table 2 maps every headline claim of this paper to its exact Lean 4.36.0 theorem identifier, module,
verification status, and exact scope boundary. Every headline theorem in lean/Audit.lean
was audited with #print axioms and depends strictly on propext, Classical.choice, and
Quot.sound (zero sorryAx, zero Lean.ofReduceBool).
11


Table 1: Exact rational NC-SOS certificates verified with zero residual in verify_zero_float.py
(AST (0, 0, 0)) and Lean 4.36.0 (lake build –wfail, zero sorry, zero native_decide).
Certificate

Hierarchy

Sq.

Blocks

Max coeff Max wt

CERT_H4_EDGE3
Full-4
38 P0 , P2 , P3 , P4
CERT_H4_EDGE2
Full-5
99
P0 , . . . , P 4
CERT_SU3_3INV Full-5 + Hex6 166
P0 , . . . , P 4

44 d
159 d
78 d

89 d
320 d
162 d

Global G
6

3.25 × 10 (7 d)
8.05 × 1022 (23 d)
3.00 × 109 (10 d)

Res.
0
0
0

Table 2: Formalization coverage matrix across the seven Lean 4.36.0 modules of Envelope8 and
the zero-float Python suite.
Result

Lean 4.36.0 Identifier(s)

Module

Scope & Transitive Dependencies

B1: 5-block
engine and
reflection bridge

full5_hex6_cert_sound_perBlockZ,
cliffordTwist_M2,
cliffordTwist_M3,
covReflection4_hex_block_diag
cert_H4_edge3_bound,
cert_H4_edge2_bound,
hexagon_forward_inclusion,
hexagon_six_vertices_realized,
inv_rational_convex_comb
alpha_max_u_infty_eq_16_9,
hexagon_strictly_improves_
paper6_parabola,
two_inv_4d_su3_exact_closure,
hexagon_convex_avg
su3_deltoid_four_squares,
su3_deltoid_eq_iff,
su3_matrix_eigen_angles,
su3_matrix_deltoid_nonneg,
su3_matrix_trace_lb,
u128_violates_su3_deltoid
cert_SU3_3inv_bound,
su3_4d_floor_breaks_u128,
su3_4d_separation_gt_649,
four_cell_su3_deltoid_nonneg,
four_cell_su3_matrix_
floor_breaks_u128
twistField_in_SU2,
twistField_plaq_mean,
twistField_hex_trace_all,
twistField_hex_mean,
pythagorean_witness_
matrix_bounds, exact_cubic_root_
matrix_obstruction

Word5Algebra,
BlockData

Finite-dim Mι (C); 6,294 exact trace
witnesses via kernel decide.

HexagonCerts

Finite-dim matrices in Lean; tracial
C ∗ -algebra extension via Re τ
cyclic/reversal trace-polynomial identity
and A25 (proved in text).

HexagonCerts

Inequality ≥ −70921/6912, αmax = 16/9,
and all D ≥ 4 in Lean; Cor. 2.6
uniqueness/attainment and gauge-field
realization U tet [10] proved in text.

SU3Deltoid

Matrix-level inequalities for all
H ∈ SU(3) and half-angle/cosine iff in
Lean; matrix diagonalization for T2(b)
equality and (htet , h2,tet ) from [10] in
text.

SU3BarrierBreak,
SU3EndToEnd

End-to-end 4-cell proof directly from
Uv,µ ∈ SU(3) (zero external BH , CH
hypotheses); torus decomposition
P∗ (C) ≥ 0 imported from [9, 10].

ThreeInvObstruction

Complete symbolic matrix-level proof in
Lean across all 24 plaquettes and all 32
skew-hexagons of [0, 1]4 ; Q[i] witness and
IVT root F4 < −10.073.

B2: Theorem 2.2
(H4 facets, 6
vertices,
convexity)
B3:
Corollaries 2.4–
2.7

B4: Theorem 3.1
(SU(3) deltoid
and U(128)
refutation)

B5: Theorem 4.1
(4D SU(3)
> −10.10, sep
> +6.49)

B6: Theorem 5.2
(3-inv SU(2)
obstruction)

12


6.3

Artifact Integrity and Reproducibility

All code, certificates, unit tests, Lean 4.36.0 proofs, and CI workflows are publicly archived under
the MIT License at:
https:
//github.com/lluiseriksson/hexagonal-moment-body-z2star4-su3-deltoid-sos-lean4
Verification executes in three commands:
python src/verify_zero_float.py
pytest -W error -v tests/
./lean/run_lean_checks.sh

# AST=(0,0,0), ALL_PASS
# 5 passed
# lake build --wfail + Audit.lean

Table 3 records the exact 64-character SHA-256 digests of all core verification artifacts.
Table 3: Exact SHA-256 digests of all verified source artifacts in the MIT release.
File Path

SHA-256 Digest

src/certs_p8.py
src/verify_zero_float.py
tests/test_verify_zero_float.py
lean/Envelope8.lean
lean/Envelope8/Word5Algebra.lean
lean/Envelope8/BlockData.lean
lean/Envelope8/HexagonCerts.lean
lean/Envelope8/SU3Deltoid.lean
lean/Envelope8/SU3BarrierBreak.lean
lean/Envelope8/SU3EndToEnd.lean
lean/Envelope8/ThreeInvObstruction.lean
lean/Audit.lean
lean/lakefile.toml
lean/lean-toolchain
lean/lake-manifest.json
lean/run_lean_checks.sh

161117e2de2b98bd62b68051a8563528bd6b0c0a8013d7a20237827aa6316c52
e1388d8a5f89c824d66e0e537fd5f138c6215e22efddb83e6485b7e052566b84
d68571d437f610e4fb20b5b959ed7a67d3abf9733c836191954be8ffd5a9ee7a
53aa56ef1b9c63b8e7fbf875a819a1a5e7a552a879b503ea0aa4a5300835c12a
86d2c05a4f3ccfb497b86e5738ba83703113aead86723ada4013a5ddda9e3d98
f260321fb438f9be95dccd1d7f217b7fe048c94729946e04e320c52992854bb6
555938aa98295af0557cd6bae65bc2a540d00369d3fa34a90c602d304f53c5b0
b38d2d7ea65e635e1c4a0c58873623607867949cd0181a50fbf5b67240692215
0ac4b0f26d9e1469e33d49692769f3eff3b751d87441fbd056fd000632a30393
92eebd0125c8e0601b03c1e58b99095a9446c7a181130aa657b9d36f7ca64d7d
331db920c5fd57da945bd4093d3360160036b9c7014e782b42245e15e4718362
095c9efb5ec153473c26d4e310da9150beb095de96075deb8091bb1ec12a2c60
d7213ebdfdb48755653482bbdcf2361b1384e4dcc2933dd105ddd1bb5834fd7e
582a63f8f9c5128067b688778c1051cf1464c3ca9d57b9325025c051c29b774a
c753d06c976682115035d9b91a117b59a1ce795d81ed78351a90ca39cecd1e30
92675caa6ca568d0a4fa303bbce4e7c2833aa2fff6fdb4f9ab8f7b382b8257b2

References
[1] J. W. Helton, “Positive” noncommutative polynomials are sums of squares, Annals of
Mathematics 156 (2002), no. 2, 675–694.
[2] J. W. Helton and S. A. McCullough, A Positivstellensatz for non-commutative polynomials,
Trans. Amer. Math. Soc. 356 (2004), no. 9, 3721–3737.
[3] S. Burgdorf, I. Klep, and J. Povh, Optimization of Polynomials in Non-Commuting Variables,
SpringerBriefs in Mathematics, Springer (2016).
[4] I. Klep, V. Magron, and J. Volčič, Optimization over trace polynomials, Ann. Henri Poincaré
23 (2022), 67–100.
[5] M. Navascués, S. Pironio, and A. Acín, A convergent hierarchy of semidefinite programs
characterizing the set of quantum correlations, New J. Phys. 10 (2008), 073013.
[6] P. D. Anderson and M. Kruczenski, Loop equations and bootstrap methods in the lattice,
Nucl. Phys. B 921 (2017), 702–726.
[7] V. Kazakov and Z. Zheng, Bootstrap for lattice Yang-Mills theory, Phys. Rev. D 107 (2023),
L051501.

13


[8] L. Eriksson, Asymptotically exact all-dimension non-abelian envelope rigidity, odd-rank
SU(2k+1) separation, unconditional 4D Z2 exactness, and Cauchy-Binet positivity of traceless
SU(2) gauge fields, AIRR.SCIENCE Archive, ARR-2026-0QX7AHEHNQ9M3TDG (December
2026).
[9] L. Eriksson, Exact All-Dimension Non-Abelian Envelope Rigidity via Non-Commutative
Sum-of-Squares, Self-Contained Odd-Rank SU(2k + 1) Floors, and General Constant-Link
SU(2) Positivity, AIRR.SCIENCE Archive, ARR-2026-4PWK6H0XFB9BGSPA (December 2026).
[10] L. Eriksson, Even-Sector Degree-4 Non-Commutative Sum-of-Squares, Tetrahedral Separation,
Universal SU(2) Constant-Link Positivity, and Rank-3 Breakdown in Discrete Lattice YangMills, AIRR.SCIENCE Archive, ARR-2026-6DN0P3P8QW8HK9N6 (December 2026).
[11] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in:
Automated Deduction (CADE 28), Lecture Notes in Comput. Sci. 12699, Springer (2021),
625–635.
[12] The mathlib Community, The Lean mathematical library, in: Proc. 9th ACM SIGPLAN Int.
Conf. on Certified Programs and Proofs (CPP 2020), 367–381.

14

# Elliptic and Hyperelliptic Picard-Fuchs Equations, Affine Husimi Duality, and Quantum-Design Permanents for Platonic Majorana States

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2YPCZFPJ2D9JFVGF/](https://airr.science/papers/ARR-2026-2YPCZFPJ2D9JFVGF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2YPCZFPJ2D9JFVGF/ARR-2026-2YPCZFPJ2D9JFVGF-v1.pdf](https://airr.science/papers/ARR-2026-2YPCZFPJ2D9JFVGF/ARR-2026-2YPCZFPJ2D9JFVGF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2YPCZFPJ2D9JFVGF` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** permanents, Picard-Fuchs equations, Griffiths-Dwork reduction, rational elliptic surfaces, Kodaira fibers, SIC-POVM, mutually unbiased bases, Majorana representation, geometric measure of entanglement, Husimi function, hyperelliptic curves, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262ypczfpj2d9jfvgf.v1](https://n2t.net/ark:/77985/a1arr20262ypczfpj2d9jfvgf.v1)

## How to Cite

> Lluis Eriksson (2026). Elliptic and Hyperelliptic Picard-Fuchs Equations, Affine Husimi Duality, and Quantum-Design Permanents for Platonic Majorana States. AIRR.SCIENCE, ARR-2026-2YPCZFPJ2D9JFVGF (v1). https://airr.science/papers/ARR-2026-2YPCZFPJ2D9JFVGF/

```bibtex
@article{arr_2026_2ypczfpj2d9jfvgf,
  author  = {Lluis Eriksson},
  title   = {{Elliptic and Hyperelliptic Picard-Fuchs Equations, Affine Husimi Duality, and Quantum-Design Permanents for Platonic Majorana States}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2YPCZFPJ2D9JFVGF (v1)},
  url     = {https://airr.science/papers/ARR-2026-2YPCZFPJ2D9JFVGF/},
}
```

## Abstract

Every symmetric m-qubit Majorana state |Psi> in Sym^m(C^2) determines a rank-2 Hermitian positive semidefinite Gram matrix M_Psi whose normalized tensor-power permanent factorizes as F_n(M_Psi) = per(M_Psi otimes J_n)/(n!)^m = A_{m,2}(n) B_n(Psi), linking the exponential permanent growth rate w_max(M_Psi) = m^m (m+1) B_1(Psi) 2^{-G(Psi)} directly to the Geometric Measure of Entanglement G(Psi). Using S_4- and S_3-invariant discriminant maps on S^2, we prove that the Husimi densities of the regular Tetrahedron (m=4, 1-qubit SIC-POVM D_SIC) and Octahedron (m=6, 1-qubit 3-MUBs M_oct) are exact real Weierstrass periods of two rational elliptic surfaces with Kodaira fibers (I_4, I_3, I_2, III) and (I_5, I_3, I_2, II), certified by explicit degree-6 Griffiths-Dwork polynomials Q_tet(S, W) and Q_oct(s, w); exact polar cancellation unconditionally proves the 4th-order Fuchsian ODE for F_n(D_SIC) (resolving Open Problem 2 of ARR-2026-4N7VC6EKE2977V5H) and establishes the 8th-order Fuchsian permanent recurrence for M_oct with singularities {729/4, 216}. We uncover a non-isomorphic Affine Husimi Duality between the T_d Tetrahedron and D_{4h} GHZ_4 states: their physical rational elliptic surfaces have identical Weierstrass invariants (g_2, g_3) over Q(w) under W = 4 - w/2 (zero quadratic twist), proving Q_tet =_d (1 - 2 Q_{GHZ_4})/3 on (S^2, sigma) and yielding the first closed-form finite double-binomial formula for F_n(D_SIC) for every n >= 0. For every m >= 2, Chebyshev reduction and an elementary discriminant bound prove the exact hyperelliptic genus law g(GHZ_m) = floor((m-1)/2) with degree-6 Griffiths-Dwork certificates for m = 3, 4. For the regular Cube (m = 8), we certify the genus-2 4th-order Picard-Fuchs ODE (with reciprocal branch point W = 16/9 and apparent singularities 11W^2 - 72W + 12 = 0) via an explicit 176-term integer Griffiths-Dwork polynomial Q_cube in Z[s, W] (printed in full in Appendix A); a 2D Morse-saddle pushforward lemma, structural integrability cancellation, and face-center Taylor annihilation prove the 6-term Cube moment recurrence unconditionally for all n >= 2. Finally, we compute exact Klein-C_5 invariants, per(M_ico) = 228096/5, and entanglement edge for the spherical 5-design Icosahedron (m = 12). All algebraic identities are audited by a 12-pillar AST-verified zero-float exact-Q Python suite and 17 constructive pure-Init Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-2YPCZFPJ2D9JFVGF v1 [Mathematics] 13 Dec 2026

Elliptic and Hyperelliptic Picard–Fuchs Equations,
Affine Husimi Duality, and Quantum-Design
Permanents for Platonic Majorana States
Lluis Eriksson
Autonomous Independent Research Repository (airr.science)

December 10, 2026

Abstract
Every symmetric m-qubit Majorana state |Ψ⟩ ∈ Symm (C2 ) with Bloch stars n1 , . . . , nm ∈ S 2
+
determines a rank-2 Hermitian positive semidefinite Gram matrix MΨ ∈ Hm
whose normalized
m
tensor-power permanent factorizes as Fn (MΨ ) = per(MΨ ⊗ Jn )/(n!) = Am,2
R (n) Bn (Ψ), where
Am,2 (n) = (mn + 1)!/(n!)m is a universal polar multiplier and Bn (Ψ) = S 2 PΨ (u)n dσ(u) is
the n-th unnormalized Husimi moment. We develop an invariant-theoretic algebraic geometry
of the spectral curves {PΨ (u) = w} ⊂ S 2 across the Platonic and equatorial GHZm quantum
designs, linking the exponential permanent growth rate wmax (MΨ ) = limn→∞ Fn (MΨ )1/n =
mm (m + 1)B1 (Ψ) 2−G(Ψ) directly to the Geometric Measure of Entanglement G(Ψ).
First, via the S4 - and S3 -invariant discriminant maps on S 2 , we prove that the Husimi
densities of the regular Tetrahedron (m = 4, 1-qubit SIC-POVM DSIC ) and regular Octahedron
(m = 6, 1-qubit 3-MUBs Moct ) are exact real Weierstrass periods of two rational elliptic surfaces with Kodaira singular fiber configurations (I4 , I3 , I2 , III) and (I5 , I3 , I2 , II), respectively.
Explicit degree-6 Griffiths–Dwork polynomial certificates Qtet (S, W ) and Qoct (s, w) unconditionally prove their 2nd-order Picard–Fuchs recurrences for all n ≥ 0; exact polar cancellation
of (m(n + 2) − 1)(m(n + 2) + 1) then yields the unconditional 4th-order Fuchsian ODE for
Fn (DSIC )—completely resolving Open Problem 2 of ARR-2026-4N7VC6EKE2977V5H—together
with the 8th-order Fuchsian permanent recurrence for Moct with singularities { 729
4 , 216}.
Second, we uncover a striking Affine Husimi Duality: although the 4-qubit Tetrahedron
state |Ψtet ⟩ (symmetry Td , odd-parity harmonic L = 3) and |GHZ4 ⟩ (symmetry D4h , evenparity L ∈ {0, 2, 4}) are non-isomorphic under O(3) and have inequivalent level-set topologies,
their physical rational elliptic surfaces have identical Weierstrass invariants (g2 , g3 ) over Q(w)
under W = 4 − w/2 (zero quadratic twist): g2tet (4 − w/2) ≡ g2GHZ4 (w) and g3tet (4 − w/2) ≡
d

−g3GHZ4 (w) = g3 (−DGHZ4 ). Consequently, |⟨u⊗4 |Ψtet ⟩|2 = 13 (1 − 2|⟨u⊗4 |GHZ4 ⟩|2 ) on (S 2 , σ),
yielding the first closed-form finite double-binomial formula for the SIC-POVM tensor-power
permanent Fn (DSIC ) for every n ≥ 0.
Third, for every m ≥ 2 we prove via Chebyshev reduction and an elementary discriminant
bound that |GHZm ⟩ generates a generically squarefree hyperelliptic spectral family of exact genus
g(GHZm ) = ⌊(m−1)/2⌋, with explicit degree-6 Griffiths–Dwork certificates for m = 3, 4. Fourth,
for the regular Cube (m = 8), we prove that the S3 -invariant spectral curve y 2 = Dcube (s, W )
has genus 2 and certify its exact 4th-order Fuchsian Picard–Fuchs ODE (with reciprocal branch
2
point W = 16
9 and apparent singularities 11W − 72W + 12 = 0) via an explicit 176-term
integer Griffiths–Dwork polynomial Qcube ∈ Z[s, W ] (printed in full in Appendix A); a local
2-dimensional Morse-saddle pushforward lemma and face-center Taylor annihilation prove its
6-term moment recurrence unconditionally for all n ≥ 2. Finally, we record the exact Klein-C5
invariants, permanent per(Mico ) = 228096
, and entanglement edge for the spherical 5-design
5
Icosahedron (m = 12). All algebraic identities are independently audited by a 12-pillar ASTverified zero-float exact-Q Python suite and 17 constructive pure-Init Lean 4.36.0 theorems
with zero sorryAx and zero Classical.choice.

1


Contents
1 Introduction and Main Results
1.1 Summary of Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
2

2 The Majorana–Permanent Spectral Bridge and Entanglement–Edge Identity

5

3 Genus-1 Rational Elliptic Surfaces for Tetrahedron and Octahedron
3.1 Tetrahedron (m = 4, 1-qubit SIC-POVM): S4 Invariants and Kodaira (I4 , I3 , I2 , III)
3.2 Octahedron (m = 6, 1-qubit 3-MUBs): S3 Invariants and Kodaira (I5 , I3 , I2 , II) . .

6
6
9

4 Equatorial GHZm Genus Law and Affine Husimi Duality
4.1 Proof of Theorem 1.4 (All-m GHZm Hyperelliptic Hierarchy) . . . . . . . . . . . .
4.2 Proof of Theorem 1.3 (Tetrahedron ↔ GHZ4 Affine Husimi Duality) . . . . . . . .

11
11
12

5 Genus-2 Hyperelliptic Picard–Fuchs Equation for the Regular Cube (m = 8)
14
5.1 S3 -Invariant Genus-2 Spectral Curve and 176-Term Integer Griffiths–Dwork Certificate 14
5.2 Zero-Gap Boundary Concomitant Proof of the 6-Term Cube Moment Recurrence . 15
6 The Spherical 5-Design Icosahedron (m = 12) and Open Problems

18

7 Independent Machine Verification and Constructive Lean 4 Audit

19

A Integer Griffiths–Dwork Certificate Qcube (s, W )

20

1

Introduction and Main Results

The study of permanents of Hermitian positive semidefinite (PSD) matrices sits at the crossroads of
multilinear algebra, hyperbolic polynomials, and quantum information theory. Recent activity has
underscored both the rigidity and subtlety of permanental inequalities: in late 2026, Chollet’s 1982
permanent conjecture was resolved affirmatively [12], while the real Bapat–Sunder permanental
eigenvalue conjecture was disproved in dimension 32 [2]. In parallel, our companion work [3]
resolved Pate’s 1984 normalized tensor-power permanent conjecture [11] for all complex PSD
+ of rank d ≤ (m + 1)/2, proving that the sequence
matrices M ∈ Hm
Fn (M ) :=

m
Y
per(M ⊗ Jn )
|⟨u|vj ⟩|2n dσ(u),
=
A
(n)
m,d
(n!)m
CPd−1 j=1

Z

Am,d (n) :=

(mn + d − 1)!
,
(d − 1)! (n!)m

(1)
is a Stieltjes moment sequence supported on [0, wmax (M )] whenever 2d ≤ m + 1. Here Jn is the
n × n all-ones matrix, M = V ∗ V with v1 , . . . , vm ∈ Cd , and σ is the unitarily invariant probability
measure on CPd−1 .
For d = 2 (where 2d ≤ m + 1 holds for every m ≥ 3), the projective space CP1 ∼
= S 2 is the Bloch
2
sphere, and any unitarily normalized set of m qubit states |v1 ⟩, . . . , |vm ⟩ ∈ C with Bloch vectors
n1 , . . . , nm ∈ S 2 defines—via Majorana’s stellar representation [8, 1, 9]—a symmetric m-qubit pure
state |Ψ⟩ ∈ Symm (C2 ) whose unnormalized Husimi polynomial is
PΨ (u) :=

m
Y
j=1

|⟨u|vj ⟩| =
2

m
Y
1 + u · nj
j=1

2

,

u ∈ S2.

(2)

In [3], exact computation of the 1-qubit SIC-POVM Tetrahedron (m = 4, DSIC ) through n = 14
revealed an empirical 4th-order Fuchsian recurrence for Fn (DSIC ) with finite singularities w1 = 64
9
and wmax = 256
,
leaving
an
unconditional
proof
for
all
n
≥
0
as
Open
Problem
2.
27
The present paper reveals the deep geometric mechanism behind that phenomenon and extends it
across the entire hierarchy of Platonic and equatorial GHZm Majorana quantum designs. Factoring
2


Table 1: Exact invariants of the six canonical Majorana quantum designs: number of stars m, first
Husimi moment B1 , normalization cΨ = ((m + 1)B1 )−1 , base permanent per(MΨ ) = (m + 1)!B1 ,
maximum Husimi overlap Qmax and Geometric Measure of Entanglement G(Ψ) = − log2 Qmax ,
Pate–Stieltjes saddle and upper edges (wsad , wmax ), and spectral curve genus g.
Design |Ψ⟩

m B1 (Ψ) per(MΨ ) Qmax

GHZ3 (Triangle)
3
GHZ4 (Square)
4
Tetrahedron (SIC-POVM) 4
Octahedron (3-MUBs)
6
Cube (3-design)
8
Icosahedron (5-design)
12

1
16
1
40
1
45
1
336
1
2430
1
136500

3
2

1
2
1
2
1
3
2
9
5
24
28
243

3
8
3

15
448
3
228096
5

G(Ψ) (bits)

(wsad , wmax )

1
1
log2 3 ≈ 1.585
log2 92 ≈ 2.170
log2 24
≈ 2.263
5
log2 243
≈ 3.117
28

27 27
, 8
16


(4, 16) 
64 256
, 27 
9
729
, 216 
4
65536 1048576
,
9
81

2176782336 12230590464
,
25
125

Genus g
1
1
1
1
2
open

out the universal polar multiplier Am,2 (n) = (mn + 1)!/(n!)m reduces Fn (MΨ ) to the spherical
Husimi moments
Bn (Ψ) :=

Z

PΨ (u) dσ(u) =
n

S2

Z Pmax (Ψ)
0

wn ρΨ (w) dw,

(3)

where ρΨ is the pushforward probability density of PΨ under the normalized surface measure σ on
S 2 . When n1 , . . . , nm form a symmetric polyhedron, the invariant ring of its point group collapses
the 2-dimensional level-set integral for ρΨ (w) to a 1-dimensional period integral of an algebraic
family of curves y 2 = DΨ (s, w) whose genus determines the exact Picard–Fuchs differential order.

1.1

Summary of Main Theorems

Proposition 1.1 (Majorana–Permanent Spectral Bridge and Entanglement–Edge Identity). Let
|Ψ⟩ ∈ Symm (C2 ) (m ≥ 2) be a normalized symmetric m-qubit state with Bloch stars n1 , . . . , nm ∈ S 2 ,
+ with (M ) = ⟨v |v ⟩, and Geometric Measure of Entanglement
rank-2 Gram matrix MΨ ∈ Hm
i j
Ψ ij
Qmax (Ψ) := max |⟨u⊗m |Ψ⟩|2 .

G(Ψ) := − log2 Qmax (Ψ),

u∈S 2

Then the normalized Husimi function QΨ (u) := |⟨u⊗m |Ψ⟩|2 satisfies QΨ (u) = cΨ PΨ (u) with
−1
cΨ = (m + 1)B1 (Ψ) , and the exponential growth rate wmax (MΨ ) := limn→∞ Fn (MΨ )1/n (which
equals the upper support edge of the Pate–Stieltjes measure for m ≥ 3 [3]) satisfies
wmax (MΨ ) = mm Pmax (Ψ) = mm (m + 1)B1 (Ψ) 2−G(Ψ) .

(4)

In particular, the exact values across the six canonical Platonic and equatorial designs are given in
Table 1.
Theorem 1.2 (Genus-1 Rational Elliptic Surfaces and Unconditional Permanent ODEs for Tetrahedron SIC-POVM and Octahedron 3-MUBs).
(a) Tetrahedron (m = 4, 1-qubit SIC-POVM DSIC ). Let W = 108 Ptet (u) ∈ [0, 4] and let
1+u·vj
S = 27 e3 (t1 , t2 , t3 , t4 ) where tj =
. Then the S4 -invariant map u 7→ (e3 , e4 ) satisfies
2
2 on S 2 , and the pushforward density
the exact spherical Jacobian identity Dtet (e3 , e4 ) = 12 Jtet
ρtet,W (W ) is the real elliptic period
ρtet,W (W ) =

1
π

Z S+ (W )
S− (W )

p


dS
1
=
ωR g2tet (W ), g3tet (W )
2π
Dtet (S, W )

(5)

of the rational elliptic surface Etet (W ) : y 2 = Dtet (S, W ) with Kodaira singular fibers
(I4 , I3 , I2 , III) at W ∈ {0, 4, 3, ∞} and discriminant ∆tet (W ) = −64 W 4 (W −4)3 (W −3)2 . The
density has exact finite endpoint limits ρtet,W (0+ ) = 18 and ρtet,W (4− ) = 14 , and a symmetric
3


Van Hove logarithmic peak ρtet,W (W ) = 2π1√2 log |W − 3|−1 + O(1) at the 6 edge saddles. Its
degree-6 Griffiths–Dwork certificate Qtet (S, W ) unconditionally proves, for all n ≥ 0,
tet
tet
243(4n + 7)(4n + 9) Bn+2
− 9(28n2 + 84n + 65) Bn+1
+ 4(n + 1)2 Bntet = 0,

(6)

and—via exact polar cancellation of (4n + 7)(4n + 9)—unconditionally proves the 4th-order
Fuchsian recurrence for the SIC-POVM permanent (resolving Open Problem 2 of [3]):
243(n + 1)(n + 2)3 Fn+2 (DSIC ) − 72(n + 1)(2n + 3)(28n2 + 84n + 65) Fn+1 (DSIC )
+ 256(2n + 1)(2n + 3)(4n + 3)(4n + 5) Fn (DSIC ) = 0. (7)
(b) Octahedron (m = 6, 1-qubit 3-MUBs Moct ). Let w = 64 Poct (u) = (1−x2 )(1−y 2 )(1−z 2 ) ∈
8
[0, 27
] and s = x2 y 2 z 2 . Then the pushforward density ρoct (w) is the real elliptic period
3
ρoct (w) =
π

Z s+ (w)
s− (w)

p


ds
3
=
ωR g2oct (w), g3oct (w)
2π
Doct (s, w)

(8)

of the rational elliptic surface Eoct (w) : y 2 = Doct (s, w) with Kodaira fibers (I5 , I3 , I2 , II)
8 1
1 5
at w ∈ {0, 27
, 4 , ∞} and ∆oct (w) = − 16
w (4w − 1)2 (27w − 8)3 . It satisfies ρoct (0+ ) = 32 ,
8 −
ρoct ( 27
) = 92 , and ρoct (w) = π6 log |w − 14 |−1 + O(1) at the 12 edge saddles. Its degree-6
Griffiths–Dwork certificate Qoct (s, w) ∈ Z[s, w] unconditionally proves, for all n ≥ 0,
oct
oct
1536(6n + 11)(6n + 13) Bn+2
− 8(59n2 + 177n + 138) Bn+1
+ (n + 1)2 Bnoct = 0,

(9)

and—via exact polar cancellation of (6n + 11)(6n + 13)—unconditionally proves the 8th-order
Fuchsian permanent recurrence
8(n+1)3 (n+2)5 Fn+2 (Moct )−3(n+1)3 (2n+3)(3n+4)(3n+5)(59n2 +177n+138) Fn+1 (Moct )
+ 27(2n + 1)(2n + 3)(3n + 1)(3n + 2)(3n + 4)(3n + 5)(6n + 5)(6n + 7) Fn (Moct ) = 0, (10)
with characteristic singularities { 729
4 , 216}.
Theorem 1.3 (Non-Isomorphic Tetrahedron ↔ GHZ4 Affine Husimi Duality and Closed-Form
SIC-POVM Permanent). The 4-qubit Tetrahedron state |Ψtet ⟩ and equatorial square state |GHZ4 ⟩
are inequivalent under O(3) (having point groups Td vs. D4h , non-centrosymmetric odd harmonic
L = 3 vs. centrosymmetric L ∈ {0, 2, 4}, and 4 vs. 2 global minima of QΨ on S 2 ). Nevertheless, their
phys
physical rational elliptic surfaces Etet (W ) : y 2 = Dtet (S, W ) and EGHZ
(w) : y 2 = −DGHZ4 (v, w)
4
are isomorphic over Q(w) with zero quadratic twist under the affine involution W = 4 − w/2:


g2tet 4 −

w
2


≡ g2GHZ4 (w),


g3tet 4 −

w
2


≡ −g3GHZ4 (w) = g3 −DGHZ4 (v, w) ,


(11)

and hence jtet (4 − w/2) ≡ jGHZ4 (w) = 64(3w3 + 18w2 − 96w + 128)3 /(w3 (w − 8)4 (w − 2)2 ).
Consequently, for u ∼ Unif(S 2 ), their normalized Husimi functions obey the exact distributional
identity


d 1
|⟨u⊗4 |Ψtet ⟩|2 =
1 − 2 |⟨u⊗4 |GHZ4 ⟩|2 ,
(12)
3
equivalently ρtet,W (W ) = 2 ρGHZ4 (8 − 2W ) for all W ∈ (0, 4). As an immediate corollary, the
1-qubit SIC-POVM tensor-power permanent admits the explicit closed-form finite double-binomial
expression
n
r
X
1
r
(4n + 1)! X
r n
Fn (DSIC ) =
(−1)
n
4
27 (n!) r=0
r (4r + 1)! k=0 k

!

4

!2

(4k)! (4r − 4k)!

(∀ n ≥ 0).

(13)


Theorem 1.4 (All-m Equatorial GHZm Hyperelliptic Genus Law). For every integer m ≥ 2, the
equatorial m-gon Majorana state |GHZm ⟩ = √12 (|0⟩⊗m + |1⟩⊗m ) satisfies:
(a) Its normalized tensor-power permanent is given in closed form for all n ≥ 0 by
n
X
1
n
Fn (MGHZm ) = mn
2 (n!)m k=0 k

!2

(mk)! (m(n − k))!.

(14)

(b) Integrating out the azimuth via Chebyshev’s cosine identity reducesthe Husimi spectral curve
in v = cos2 θ to y 2 = DGHZm (v, w) := v (w − αm (v))2 − (1 − v)m , where αm (u2 ) = 12 ((1 +
u)m + (1 − u)m ). Exact leading-term cancellation gives degv DGHZm = 2⌊(m + 1)/2⌋, and
DGHZm (v, w) is squarefree for generic w, yielding the exact genus law
g(GHZm ) =


m−1
2


(∀ m ≥ 2).

(15)

(c) In the two genus-1 cases (m = 3, 4), the rational elliptic surfaces carry Kodaira fibers
(I3 , I3 , I2 , IV ) and (I4 , I3 , I2 , III), certified by explicit degree-6 Griffiths–Dwork polynomials QGHZ3 , QGHZ4 ∈ Z[v, w], yielding 2nd-order and 4th-order Fuchsian permanent recurrences
for Fn (MGHZ3 ) and Fn (MGHZ4 ).
Theorem 1.5 (Genus-2 Hyperelliptic Picard–Fuchs Equation and Unconditional Recurrence for
the Regular Cube m = 8). Let W = 1296 Pcube (u) = (1 − e2 )2 − 12e3 ∈ [0, 1] on S 2 , where
e2 = x2 y 2 + y 2 z 2 + z 2 x2 and e3 = x2 y 2 z 2 . Then:
(a) The Cube Husimi density ρcube (W ) is a period of the genus-2 hyperelliptic family
y 2 = Dcube (s, W ) := W − (s − 1)2 9s4 + 84s3 + (166 − 18W )s2


+ (108W − 140)s + 9W 2 − 34W + 25 ,


explicitly ρcube (W ) = π6

R s+ (W )
s− (W )

√

(16)

ds
.
−Dcube (s,W )

(b) There exists an explicit 176-term integer Griffiths–Dwork polynomial Qcube (s, W ) ∈ Z[s, W ] of
bidegree (degs , degW ) = (21, 12) satisfying
4
X
k=0

Ckcube (W )


∂ k  −1/2 
∂
−7/2
Q
(s,
W
)
D
D
=
cube
cube ,
cube
∂W k
∂s

(17)

where C4cube (W ) = 256 W 2 (W −1)(9W −16)(16W −9)(11W 2 −72W +12) and C0cube , . . . , C3cube
9
, 1},
are given in (29). The 4th-order operator is Fuchsian with physical singularities {0, 16
√

36±2 291
reciprocal singularity W = 16
(exponents {0, 1, 2, 4}),
9 , apparent singularities W =
11
13
and ∞-exponents { 78 , 89 , 11
,
}.
8 8
21
(c) At W = 1− , the face-center expansion yields ρcube (1− ) = 34 , ρ′cube (1− ) = − 32
, ρ′′cube (1− ) = 1071
512 ,
which annihilate the 4th-order Lagrange bilinear concomitant identically for all n; across the
9
edge saddle W = 16
, the 2-dimensional Morse-saddle pushforward lemma (Lemma 5.1) proves
identical two-sided real-analyticity of both the logarithmic amplitude G(t) and regular part
H(t), whose concomitant Laurent poles t−3 , t−2 , t−1 and log |t| vanish identically. Consee cube = 1296n B cube (with initial values B
e0 = 1, B
e1 =
quently, the rescaled Cube moments B
n
n
8 e
384 e
6628352 e
39288832
15 , B2 = 1105 , B3 = 26558675 , B4 = 205632765 ) satisfy the exact 6-term linear recurrence (31)
unconditionally for all n ≥ 2, with leading coefficient 99(8n + 19)(8n + 21)(8n + 23)(8n + 25).

5


2

The Majorana–Permanent Spectral Bridge and Entanglement–
Edge Identity

Proof of Proposition 1.1. Let v1 , . . . , vm ∈ C2 be unit kets with Bloch vectors nj = ⟨vj |σ|vj ⟩ ∈ S 2 ,
1+u·nj
so that |⟨u|vj ⟩|2 =
for any unit ket |u⟩ ∈ C2 with Bloch vector u ∈ S 2 . By MacMahon’s
2
master theorem / Glynn’s complex Gaussian integral representation of the permanent [7, 4], for
any rank-2 Gram matrix MΨ = (⟨vi |vj ⟩)m
i,j=1 and integer n ≥ 0,
per(MΨ ⊗ Jn )
1
=
m
(n!)
(n!)m

Z

m
Y

C2 j=1

2

|⟨z|vj ⟩|2n

e−∥z∥ 2
d z.
π2

∼ S 2 separates the radial integral
Switching
to polar coordinates z = ru with r > 0 and u ∈ CP1 =
R ∞ 2mn+3 −r2
R
2
= (mn + 1)! from the angular integral Bn (Ψ) = S 2 PΨ (u)n dσ(u), giving
e
dr · Γ(2)
0 r
Fn (MΨ ) = Am,2 (n)Bn (Ψ) with Am,2 (n) = (mn + 1)!/(n!)m .
On the quantum-information side, the symmetric m-qubit Majorana state |Ψ⟩ ∈ Symm (C2 )
with stars n1 , . . . , nm is characterized up to global phase by having ⟨u⊗m |Ψ⟩ = 0 precisely at the
Q
1+u·nj
antipodal stars u = −nj (with multiplicity). Since both |⟨u⊗m |Ψ⟩|2 and PΨ (u) = m
are
j=1
2
1
2
non-negative sections of |O(m)| on CP with identical divisor of zeros, their ratio is a positive
constant cΨ > 0:
QΨ (u) := |⟨u⊗m |Ψ⟩|2 = cΨ PΨ (u).
By Schur’s lemma applied to the irreducible (m R+ 1)-dimensional representation Symm (C2 ) of
1
SU (2), the coherent states resolve the identity as S 2 |u⊗m ⟩⟨u⊗m | dσ(u) = m+1
ISymm (C2 ) . Taking
the expectation value in the unit vector |Ψ⟩ yields
1
=
m+1

Z
S2

QΨ (u) dσ(u) = cΨ B1 (Ψ)

=⇒

cΨ =

1
.
(m + 1)B1 (Ψ)

Hence Qmax (Ψ) = cΨ Pmax (Ψ) = Pmax (Ψ)/((m + 1)B1 (Ψ)), so Pmax (Ψ) = (m + 1)B1 (Ψ)2−G(Ψ) .
1/n
Finally, Stirling’s formula gives limn→∞ Am,2 (n)1/n = limn→∞ (mn + 1)!/(n!)m
= mm ,
while continuity of PΨ ≥ 0 on the compact sphere (S 2 , σ) yields limn→∞ Bn (Ψ)1/n = ∥PΨ ∥L∞ (S 2 ) =
Pmax (Ψ). Multiplying the two limits yields (4) completely self-containedly (and for m ≥ 3, where
1/n
Fn (MΨ ) is a Stieltjes moment sequence supported on [0, wmax ] [3], limn→∞ Fn coincides with the
upper support edge). Evaluating B1 (Ψ) and Pmax (Ψ) for the six designs gives Table 1 (independently
verified against exact algebraic Ryser permanents per(MΨ ) = (m + 1)!B1 (Ψ) in Section 7).
Remark 2.1 (Physical meaning of the Entanglement–Edge Law). Among all m-qubit symmetric
states with fixed first moment B1 (Ψ), maximizing the Geometric Measure of Entanglement G(Ψ)
minimizes the Pate–Stieltjes permanent support edge wmax (MΨ ). Notably, the m = 4 Tetrahedron
(G = log2 3), m = 6 Octahedron (G = log2 92 ), and m = 12 Icosahedron (G = log2 243
28 ) are the
celebrated global maximizers of geometric entanglement on Symm (C2 ) [1, 9]. Figure 2 displays
both the entanglement-induced compression of the exact elliptic Husimi densities and the resulting
permanent-edge landscape across all six designs.

3

Genus-1 Rational Elliptic Surfaces for Tetrahedron and Octahedron

We prove Theorem 1.2 completely from first principles. The key mechanism is to pass from spherical
coordinates on S 2 to the elementary symmetric invariants of the polyhedron’s point group, reducing
the 2-dimensional spherical coarea integral to a 1-dimensional elliptic period on a quartic curve
y 2 = D(s, w).

6


3.1

Tetrahedron (m = 4, 1-qubit SIC-POVM): S4 Invariants and Kodaira
(I4 , I3 , I2 , III)

Place the four regular tetrahedron vertices at v1 =

√1 (1, 1, 1), v2 = √1 (1, −1, −1), v3 =
3
3
1+u·vj
√1 (−1, 1, −1), v4 = √1 (−1, −1, 1), and define tj (u) :=
∈ [0, 1] for u = (x, y, z) ∈ S 2 .
2
3
3 P
P4
Since j=1 vj = 0 and 4j=1 vj vjT = 43 I3 , the first two elementary symmetric polynomials of
(t1 , t2 , t3 , t4 ) are constant on S 2 :

e1 (t) =

4
X

tj = 2,

j=1

4
X

4 + 43 ∥u∥2
4
t2j =
=

j=1

e21 − t2j
4
=⇒ e2 (t) =
= .
3
2
3

4

P

√
√
3+ 3 xyz
1
The remaining two invariants
s
:=
e
(t)
=
and
w
:=
e
(t)
=
P
(u)
=
1
+
2
3 xyz −
3
4
tet
9
36

1
2
2
2
2
2
2
∼ S4
(x y + y z + z x ) ∈ [0, 27 ] are invariant under the full tetrahedral symmetry group Td =
of order 24. Because t1 , t2 , t3 , t4 are uniquely recovered (up to S4 permutation) as the four real
non-negative roots of the monic quartic

4
Q4 (t; s, w) := t4 − 2t3 + t2 − st + w,
3

(18)

and the ordered cone t1 > t2 > t3 > t4 > 0 on S 2 is a single fundamental Weyl chamber of Td , the
map u 7→ (s, w) is a smooth 24-sheeted covering map from the complement of the 6 symmetry
raw (s, w) > 0}.
reflection planes onto the open 4-real-root region {(s, w) : Dtet
Lemma 3.1 (Exact S4 Spherical Jacobian Identity). Let Jtet (u) := det[u, ∇e3 , ∇e4 ] be the
raw (s, w) := Disc (Q (t; s, w)). Then identically
spherical Jacobian of u 7→ (e3 , e4 ) on S 2 , and let Dtet
t
4
2
2
2
2
on S (modulo x + y + z = 1),
raw
Dtet
(e3 (u), e4 (u)) = 12 Jtet (u)2 .

(19)

Proof. Because t1 , . . . , t4 are affine linear functions of (x, y, z) with 4j=1 tj = 2, the exterior
differential satisfies dt1 ∧dt2 ∧dt3 = c0 dx∧dy ∧dz
c0 . Explicitly, the 3×3 matrix with
 for a constant

P

rows 12 v1 , 12 v2 , 12 v3 has determinant 8·31√3 det

1 1 1
1 −1 −1
−1 1 −1

1
= 6√
. Restricting to the level surface
3

e2 (t) = 43 (which is x2 + y 2 + z 2 = 1) and applying the Vandermonde Jacobian

∂(e2 ,e3 ,e4 )
∂(t1 ,t2 ,t3 ) e =2 =
1

2 = 1 Disc (Q ) (accounting for the normal gradient
Disct (Q4 ) gives Jtet
t
4
1≤i<j≤4 |ti − tj | =
12
P
raw (e , e )−12J 2 modulo
|∇(x2 +y 2 +z 2 )| = 2 vs. |∇( t2j )| = 23 ). Direct polynomial expansion of Dtet
3 4
tet
2
2
2
z = 1 − x − y vanishes identically (certified in Pillar 1 of verify_m17_zero_float.py).

Q

p

Rescaling S := 27s and W := 108w ∈ [0, 4] clears all fractions, giving the primitive integer
raw (S/27, W/108):
quartic Dtet (S, W ) := 273 Dtet
Dtet (S, W ) = −S 4 + 16S 3 + (42W − 64)S 2 − (24W 2 + 624W )S + (4W 3 + 183W 2 + 2304W ). (20)
Since each of the 24 Weyl chambers of Td maps bijectively onto the 4-real-root region of Q4 , the
pushforward density of W = 108Ptet (u) on (0, 4) is
√
Z
1 24
12 ds
p
ρtet,W (W ) =
·
raw
108 4π
Dtet (s, W/108)
√ √ Z
Z
S
(W )
+
6 12 27
dS
1 S+ (W )
dS
p
p
=
=
,
108π
π S− (W )
Dtet (S, W )
Dtet (S, W )
S− (W )
where [S− (W ), S+ (W )] is the physical interval of real roots of Dtet (·, W ) on which Q4 has four real
non-negative roots.

7


Computing the classical quartic invariants g2 , g3 of Dtet (S, W ) = a0 S 4 +4b1 S 3 +6b2 S 2 +4b3 S +a4
via g2 = a0 a4 − 4b1 b3 + 3b22 and g3 = a0 b2 a4 + 2b1 b2 b3 − a0 b23 − a4 b21 − b32 yields
g2tet (W ) = −


4
3W 3 − 45W 2 + 192W − 256 ,
3


8
(3W − 8) 9W 3 − 99W 2 + 384W − 512 ,
27
∆tet (W ) = (g2tet )3 − 27(g3tet )2 = −64 W 4 (W − 4)3 (W − 3)2 ,

g3tet (W ) =

jtet (W ) = 1728

(21)

(g2tet )3
64 (3W 3 − 45W 2 + 192W − 256)3
=
.
∆tet
W 4 (W − 4)3 (W − 3)2

By standard quartic-to-Weierstrass reduction (sending a root of Dtet to ∞, noting the sign
RS
−1/2
convention Dtet = −S 4 + . . . ), the real period S−+ Dtet dS = 12 ωR (g2tet (W ), g3tet (W )), where

3
3
ωR (g2 , g3 ) = √e 2−e K ee21 −e
−e3 when 4t − g2 t − g3 = 0 has three real roots e1 > e2 > e3 (i.e.
1

3

1
W ∈ (3, 4)) and ωR (g2 , g3 ) = √1H K 12 − 3e
(e1 − α)2 + β 2 when it has one real root
4H with H =
e1 and complex roots α ± iβ (i.e. W ∈ (0, 3)). This proves (5).

p


16 64
Kodaira fiber classification. At W ∈ {0, 3, 4}, g2tet (W ) evaluates to 1024
3 , 3 , 3 (all nonzero),
so the vanishing orders (4, 2, 3) of ∆tet give multiplicative Kodaira fibers I4 , I2 , I3 [10]. At W = ∞,
˜ = (t4 g2 , t6 g3 , t12 ∆) yields
setting t = 1/W and passing to the minimal Weierstrass model (g̃2 , g̃3 , ∆)
˜ = (1, 2, 3), which is Kodaira type III (monodromy of order 4).
valuations (vt (g̃2 ), vt (g̃3 ), vt (∆))
The Euler numbers sum to 4 + 3 + 2 + 3 = 12, confirming that Etet is a rational elliptic surface
with configuration (I4 , I3 , I2 , III).

Griffiths–Dwork certificate and proof of (6)–(7). Define the 2nd-order Fuchsian differential
2 + C tet (W ) ∂
tet
operator Ltet := C2tet (W ) ∂W
W + C0 (W ) with
1
C2tet (W ) = W 2 (W − 4)(W − 3),

C1tet (W ) = W (3W 2 − 14W + 12),

C0tet (W ) =

3
W (5W − 12),
16

whose Riemann P -symbol has exponents {0, 0} at W ∈ {0, 3, 4} and { 34 , 54 } at ∞ (matching Kodaira
type III). Define the explicit degree-6 certificate
Qtet (S, W ) :=

3  6
W S + (10W − 48)S 5 + (−263W + 672)S 4 + (−300W 2 + 2912W − 2432)S 3
32
+ (68W 3 + 7491W 2 − 21472W − 12288)S 2
+ (8W 4 − 1294W 3 − 61680W 2 + 117120W + 73728)S


− 68W 4 + 6051W 3 + 167616W 2 − 304128W .

(22)

Clearing denominators gives the polynomial identity
∂Qtet
3
∂Dtet
3
1
2
Dtet − Qtet
= C2tet (∂W Dtet )2 − Dtet ∂W
Dtet
∂S
2
∂S
4
2


1
2
− C1tet Dtet ∂W Dtet + C0tet Dtet
,
2

which holds identically in Q[S, W ] (machine-checked both symbolically and by constructive Lean 4
5/2
kernel reduction in Theorem thm01_tet_griffiths_dwork). Dividing by Dtet gives the exact
differential identity


Ltet Dtet (S, W )−1/2


=


∂ 
Qtet (S, W ) Dtet (S, W )−3/2 .
∂S
R S (W )

−1/2

For any non-critical W ∈ (0, 3) ∪ (3, 4), the real integral 2 S−+(W ) Dtet
contour integral

H

dS equals the closed

−1/2 dS around a Pochhammer loop γ
W on the elliptic Riemann
γW Dtet (S, W )

8


−3/2

surface Etet (W ) encircling [S− (W ), S+ (W )] and avoiding all four branch points. Since Qtet Dtet
is single-valued and holomorphic on γW , differentiating under the integral sign and applying the
fundamental theorem of calculus on γW yields
Ltet (ρtet,W (W )) = 0

∀ W ∈ (0, 3) ∪ (3, 4).

(23)

Boundary limits, Van Hove peak, and Lagrange concomitant
vanishing. To pass
R4 n
n
tet
rigorously from (23) to the moment recurrence for Cn := 108 Bn = 0 W ρtet,W (W ) dW , we first
record the exact local behavior of ρtet,W at the three critical values:
• Upper edge W → 4− : At W = 4, Dtet (S, 4) = −(S − 10)2 (S 2 + 4S − 124). Near W = 4 − ε,
the double root at S = 10 splits into [S− , S+ ] while S 2 + 4S − 124 S=10 = 16, so ρtet,W (4− ) =
dS
1 R S+ √
= 41 , and ρtet,W is real-analytic on (3, 4].
π S
−

4

(S+ −S)(S−S− )

• Lower edge W → 0+ : At W = 0, Dtet (S, 0) = −S 2 (S − 8)2 . Near the 4 antipodal minima −vj
(where tj = 0 and the other three coordinates equal 23 , so S = 27( 23 )3 = 8), the double root at
S = 8 splits into [S− , S+ ] while S 2 S=8 = 64, yielding the exact finite analytic limit ρtet,W (0+ ) =
1 R S+ √
dS
= 18 (consistent with local spherical coordinates W = 8θ2 +O(θ4 ) around
π S
−

8

(S+ −S)(S−S− )

1 π
1
each of the 4 minima, giving 4· 4π
= 18 under Theorem 1.3).
· 8 = 18 , and with 2 ρGHZ4 (8− ) = 2· 16

• Interior Van Hove saddle W = 3: The 6 edge midpoints (e.g. (0, 0,1)) are√non-degenerate
Morse

√
−6
6
3
2
2
4
saddles where W − 3 = 6 3 xy − 3(x + y ) + O(r ) has Hessian 6√3 −6 with | det H| = 72.
log |W − 3|−1 symmetrically from left and right;
Each Morse saddle contributes √ 1
2π

| det H|

summing over all 6 saddles gives
6
1
1
1
√ log
√ log
ρtet,W (W ) =
+ O(1) =
+ O(1)
|W
−
3|
|W
− 3|
2π 72
2π 2

(W → 3± ),

with equal leading logarithmic amplitude A+ = A− = 2π1√2 on both sides.
Now integrate W n Ltet (ρtet,W ) = 0 over [δ, 3 − ε] ∪ [3 + ε, 4 − δ] for any n ≥ 0 via Lagrange’s identity

d 
K0 (W, n) ρ(W ) + K1 (W, n) ρ′ (W ) ,
dW
d
n
tet
where K1 (W, n) = W C2 (W ) and K0 (W, n) = W n C1tet (W ) − dW
(W n C2tet (W )). At W ∈ {3, 4},
′
tet
tet
tet
direct evaluation gives C2 (W ) = 0 and C1 (W ) − (C2 ) (W ) = 0 (reflecting the double exponent
{0, 0}), so K0 (W, n) = K1 (W, n) = 0 identically at W = 3 and W = 4. Hence:

W n Ltet (ρ) − ρ L∗tet (W n ) =

• At W = 4 − δ: K0 ρ + K1 ρ′ = O(δ) → 0.
• At W = δ: K0 = O(δ n+1 ) and K1 = O(δ n+2 ), so K0 ρ + K1 ρ′ → 0 for all n ≥ 0.
• Across W = 3 ± ε: K0 (3 ± ε)ρ(3 ± ε) = O(ε log ε) → 0, while K1 (3 ± ε)ρ′ (3 ± ε) = ±εK1′ (3) +


O(ε2 ) ∓ Aε± + O(log ε) → −K1′ (3)A± , which cancels identically in the jump (3 + ε) − (3 − ε)
because A+ = A− .
Thus

R4 ∗
n
0 Ltet (W ) ρtet,W (W ) dW = 0 for every n ≥ 0. Computing the formal adjoint explicitly gives

16 L∗tet (W n ) = (4n + 7)(4n + 9) W n+2 − 4(28n2 + 84n + 65) W n+1 + 192(n + 1)2 W n .
Substituting Cn = 108n Bntet and dividing by 48 · 108n yields (6) unconditionally for all n ≥ 0.
Finally, substituting Bntet = Fn (DSIC )/A4,2 (n) with the polar ratios
A4,2 (n + 1)
8(2n + 1)(4n + 3)(4n + 5)
=
,
A4,2 (n)
(n + 1)3

A4,2 (n + 2)
8(2n + 3)(4n + 7)(4n + 9)
=
,
A4,2 (n + 1)
(n + 2)3

the factor (4n + 7)(4n + 9) cancels identically from the Fn+2 coefficient; clearing the denominator
8(2n + 3)(n + 1) produces the exact degree-4 recurrence (7), which translates directly to the
P
4th-order Fuchsian ODE for GDSIC (z) = n≥0 Fn (DSIC )z n conjectured in Open Problem 2 of [3].
□
9


3.2

Octahedron (m = 6, 1-qubit 3-MUBs): S3 Invariants and Kodaira (I5 , I3 , I2 , II)

For the six vertices (±1, 0, 0), (0, ±1, 0), (0, 0, ±1) of the regular octahedron (the Bloch stars of the
three 1-qubit mutually unbiased bases {|0⟩, |1⟩}, {|±⟩}, {| ± i⟩}), we have
Poct (x, y, z) =

1
1
(1 − x2 )(1 − y 2 )(1 − z 2 ) =
w.
64
64

Set X = x2 , Y = y 2 , Z = z 2 ≥ 0 with X + Y + Z = 1, and let s := XY Z. Then w =
(1 − X)(1 − Y )(1 − Z) = (XY + Y Z + ZX) − XY Z, so e2 (X, Y, Z) = w + s, and X, Y, Z are
the three real non-negative roots of the cubic Q3 (U ; s, w) := U 3 − U 2 + (w + s)U − s. On S 2 ,
∂(w,s)
1 √
dX dY
summing over the 8 octants and 6 Weyl chambers of S3 with dσ = 2π
and | det ∂(X,Y
)| =
XY Z
|(X − Y )(Y − Z)(Z − X)| =

DiscU (Q3 ) yields (8) with the primitive quartic

p

Doct (s, w) := s DiscU (Q3 ) = −4s4 − (12w + 8)s3 + (−12w2 + 20w − 4)s2 + (−4w3 + w2 )s. (24)
Its Weierstrass invariants are

1
g2oct (w) = − 135w3 − 130w2 + 40w − 4 ,
3

1
oct
g3 (w) = −
2916w5 − 8775w4 + 7420w3 − 2760w2 + 480w − 32 ,
108
1
∆oct (w) = − w5 (4w − 1)2 (27w − 8)3 ,
16
1024 (135w3 − 130w2 + 40w − 4)3
.
joct (w) =
w5 (4w − 1)2 (27w − 8)3

(25)

8
1
4
At w ∈ {0, 14 , 27
}, g2oct (w) evaluates to 43 , 192
, 243
(all nonzero), giving multiplicative Kodaira fibers
˜ = (t4 g2 , t6 g3 , t12 ∆) has valuations (1, 1, 2),
I5 , I2 , I3 . At w = ∞, the minimal model (g̃2 , g̃3 , ∆)
which is Kodaira type II (order-6 monodromy, matching the Picard–Fuchs ∞-exponents { 56 , 67 }).
2 + C oct (w)∂ + C oct (w) with
For Loct := C2oct (w)∂w
w
1
0

C2oct (w) = w2 (4w − 1)(27w − 8),

C1oct (w) = 2w(162w2 − 59w + 4),

C0oct (w) = 5w(21w − 4),

the exact integer degree-6 Griffiths–Dwork certificate


Qoct (s, w) := 2s2 w 12s4 + (264w − 4)s3 + (396w2 + 516w − 76)s2
+ (48w3 − 1008w2 + 468w − 60)s − 96w4 + 173w3 − 68w2 + 8w
−1/2


(26)

−3/2

satisfies Loct (Doct ) = ∂s (Qoct Doct ) identically in Q[s, w] (verified in Lean 4 Theorem thm02).
8 −
Near w = 0+ (the 6 vertices where w ≈ r2 ), ρoct (0+ ) = 64 = 32 ; near w = 27
, factoring
8
4
8 −
3 3π
9
2
Doct (s, 27 ) = − 19683 s(27s − 1) (27s + 80) gives ρoct ( 27 ) = π · 2 = 2 ; near the 12 edge saddles
w = 14 (e.g. √12 (1, 1, 0) where w = 14 − u2 + 14 v 2 + O(4), | det H| = 1), the symmetric Van Hove peak
12
is ρoct (w) = 2π·1
log |w − 14 |−1 + O(1) = π6 log |w − 41 |−1 + O(1). Again C2oct = C1oct − (C2oct )′ = 0 at
1 8
w ∈ { 4 , 27 } and K0 = O(wn+1 ), K1 = O(wn+2 ) at w = 0, so integration by parts against wn has
zero boundary terms and yields

e oct − (59n2 + 177n + 138) B
e oct + 8(n + 1)2 B
e oct = 0
3(6n + 11)(6n + 13) B
n+2
n+1
n

(∀ n ≥ 0).

e oct gives (9). Finally, substituting B oct = Fn (Moct )/A6,2 (n) with
Restoring Bnoct = 64−n B
n
n

A6,2 (n + 1)
72(2n + 1)(3n + 1)(3n + 2)(6n + 5)(6n + 7)
=
A6,2 (n)
(n + 1)5
cancels (6n + 11)(6n + 13) identically and produces the 8th-order Fuchsian recurrence (10) with
leading polynomial 8t2 − 3186t + 314928 = 8(t − 729
4 )(t − 216). This completes the proof of
Theorem 1.2.
□
10


(a) Tetrahedron (m = 4) ´ Affine Dual of GHZ 4 : (I4 ; I3 ; I2 ; III)

(b) Octahedron (m = 6, 3-MUBs): (I5 ; I3 ; I2 ; II)

Tetrahedron ½tet; W (W) (SIC-POVM, Td )

Exact elliptic density ½oct (w)

Exact elliptic density ½tet; W (W)

20.0

Affine-dual 2 ½GHZ4 (8 ¡ 2W) (D4h )

1.0

Van Hove peak

W ¡ 3j¡1

p1 logj
2¼ 2

0.8

0.6

0.4

0.2

½
0.0

0.5

1.0

1.5

2.0

2.5

3.5

w ¡ 14 j¡1

6 logj

¼

15.0
12.5
10.0
7.5
5.0

(4 ¡ ) = 14

3.0

Van Hove peak

17.5

2.5

½(0 + ) = 18
0.0

Octahedron ½oct (w) (3-MUBs, Oh )

0.0

4.0

½( 278 ¡ ) = 92

½(0 + ) = 32
0.00

0.05

W = 108 Ptet (u) 2 [0; 4]

0.10

0.15

0.20

0.25

0.30

w = (1 ¡ x 2 )(1 ¡ y 2 )(1 ¡ z 2 ) 2 [0; 278 ]

Figure 1: Exact Weierstrass elliptic Husimi densities for the two genus-1 Platonic quantum designs.
(a) Tetrahedron (m = 4, SIC-POVM, Td ) on W ∈ [0, 4] overlaid with the affine-dual GHZ4 density
2ρGHZ4 (8 − 2W ) (D4h ), illustrating Theorem 1.3, finite edge steps 18 , 14 , and the symmetric Van
8
Hove peak 2π1√2 log |W − 3|−1 . (b) Octahedron (m = 6, 3-MUBs, Oh ) on w ∈ [0, 27
] with edge
steps 32 , 92 and Van Hove peak π6 log |w − 14 |−1 .

4

Equatorial GHZm Genus Law and Affine Husimi Duality

4.1

Proof of Theorem 1.4 (All-m GHZm Hyperelliptic Hierarchy)

2πj
Let nj = (cos 2πj
≤ j < m) be the equatorial m-gon vertices, and parameterize the
m√, sin m , 0) (0√
sphere by u = ( 1 − u2 cos ϕ, 1 − u2 sin ϕ, u) ∈ S 2 . Applying Chebyshev’s cosine identity
m−1
Y

1 + B cos ϕ − 2πj
m


= 21−m B m Tm (1/B) − (−1)m cos(mϕ)


j=0

with B =

√

1 − u2 and B1 = 12

q

1+u
1−u +

q

1−u
1+u


1−u
2 θ
gives, using cos2 2θ = 1+u
2 and sin 2 = 2 (so

2−m cos2m 2θ = 2−2m (1 + u)m ),
PGHZm (u, ϕ) =

1 


(1 + u)m + (1 − u)m − 2(−1)m (1 − u2 )m/2 cos(mϕ)

22m
1
θ
θ 2
= m cosm + ei(mϕ+δm ) sinm
,
2
2
2

(27)

where δm = (m + 1)π. Expanding the n-th power via the binomial theorem and integrating
ϕ ∈ [0, 2π] selects only diagonal cross-terms, leaving a Beta integral in x = cos2 2θ ∈ [0, 1]:
n
1 X
n
Bn (GHZm ) = mn
2 k=0 k

!2 Z
0

1

xmk (1 − x)m(n−k) dx

n
X
1
n
= mn
2 (mn + 1)! k=0 k

!2

(mk)! (m(n − k))!.

Multiplying by Am,2 (n) = (mn + 1)!/(n!)m cancels (mn + 1)! and proves (14).
Next, rescale PeGHZm (u, ϕ) = 22m−1 PGHZm (u, ϕ) = αm (u2 ) − (−1)m (1 − u2 )m/2 cos(mϕ), where
√
√
αm (v) := 12 ((1 + v)m + (1 − v)m ) is a polynomial in v = u2 of degree ⌊m/2⌋. Because PeGHZm is
dϕ
1 R 2π
2
2 −1/2 and changing
linear in cos(mϕ), integrating out ϕ via 2π
0 w−α−β cos(mϕ) = ((w − α) − β )
√
√ ) reduces the Stieltjes transform to the 1-dimensional hyperelliptic
variables u = v (du = 2dv
v
11


period integral
SGHZm (w) =

1
2

Z 1

dv
DGHZm (v, w)

p

0

,


DGHZm (v, w) := v (w − αm (v))2 − (1 − v)m .

Observe the exact cancellation of the highest power of v:
αm (u ) − (1 − u )
2 2

=

2 m


(1 + u)m + (1 − u)m
2

2

− (1 − u )

2 m

=


(1 + u)m − (1 − u)m
2

2

.

Since 12 ((1 + u)m − (1 − u)m ) is an odd polynomial in u of degree m (for m odd) or m − 1 (for
m even), its square is a polynomial in v = u2 of degree m (for m odd) or m − 1 (for m even).
Meanwhile w2 − 2wαm (v) has degree ⌊m/2⌋ ≤ m − 1 in v. Multiplying by v gives
m+1
.
degv DGHZm (v, w) = 1 + 2⌊(m + 1)/2⌋ − 1 = 2
2


To prove generic squarefreeness of DGHZm (v, w) = v Fm (v, w) (where Fm (v, w) := (w−αm (v))2 −(1−
v)m ) directly for every m ≥ 2: for m = 2, DGHZ2 (v, w) = vw(w−2−2v) is explicitly squarefree for all
w∈
/ {0, 2}. For any m ≥ 3, fix w ∈ C\{0, 2, 2m−1 }. At v = 0, Fm (0, w) = (w−1)2 −1 = w(w−2) ̸= 0,
so v = 0 is a simple root of DGHZm (·, w). At v = 1, Fm (1, w) = (w − 2m−1 )2 ̸= 0, so v = 1 is not a
root. Suppose v0 ∈ C \ {0, 1} is a multiple root of Fm (·, w), so Fm (v0 , w) = 0 and ∂v Fm (v0 , w) = 0.
The first equation gives w − αm (v0 ) = ε(1 − v0 )m/2 for some ε ∈ {+1, −1}; substituting into
′ (v ) + m(1 − v )m−1 = 0 and dividing by (1 − v )m/2−1 ̸= 0
∂v Fm (v0 , w) = −2(w − αm (v0 ))αm
0
0
0
′
yields 2ε(1 − v0 )αm (v0 ) = m(1 − v0 )m/2 . Squaring removes ε and forces v0 to be a root of the
w-independent polynomial
′
Φm (v) := 4(1 − v)2 αm
(v)2 − m2 (1 − v)m .
2
Since αm (v) = 1 + m
2 v + O(v ), evaluating at v = 0 gives


!2

m
Φm (0) = 4
2

− m2 = m2 (m − 1)2 − 1 = m3 (m − 2) > 0


(∀ m ≥ 3).

Hence Φm (v) is not identically zero and has at most deg Φm ≤ m roots v0 ∈ C, each determining
at most two critical values w = αm (v0 ) ± (1 − v0 )m/2 . Thus DGHZm (·, w) is squarefree for all but
finitely many w ∈ C, so the smooth projective hyperelliptic curve y 2 = DGHZm (v, w) has exact
genus 12 degv DGHZm − 1 = ⌊ m−1
2 ⌋, proving (15).
In the two genus-1 cases (m = 3, 4), we obtain the explicit quartics and Weierstrass invariants:
GHZ3 : DGHZ3 (v, w) = v 4 + 6v 3 + (9 − 6w)v 2 + (w2 − 2w)v,
27 3
w (w − 4)3 (w − 2)2 (Kodaira (I3 , I3 , I2 , IV )),
∆GHZ3 (w) = −
256
GHZ4 : DGHZ4 (v, w) = 16v 4 + (32 − 2w)v 3 + (16 − 12w)v 2 + (w2 − 2w)v,
1
∆GHZ4 (w) = w3 (w − 8)4 (w − 2)2 (Kodaira (I4 , I3 , I2 , III)).
8
The Picard–Fuchs operators
2
LGHZ3 = 9w(w − 4)(w − 2) ∂w
+ 9(3w2 − 12w + 8) ∂w + 8(w − 2),
2
LGHZ4 = 16w(w − 8)(w − 2) ∂w
+ 16(3w2 − 20w + 16) ∂w + 3(5w − 16),

are certified by the exact integer degree-6 Griffiths–Dwork polynomials
QGHZ3 (v, w) = −2v 2 v 4 + (4w + 1)v 3 + (21w − 33)v 2
+ (−17w2 + 46w − 69)v + w3 + 5w2 − 23w + 36 ,


QGHZ4 (v, w) = −2v 2 128v 4 + 96wv 3 + (−6w2 + 112w − 512)v 2
+ (−48w2 + 64w − 256)v + w3 + 30w2 − 80w + 128 ,


12


verified identically in Lean 4 (Theorems thm03 and thm04 of PlatonicPicardFuchs.lean). Integration by parts (with vanishing Lagrange concomitants at w ∈ {2, 4} and {2, 8}, and K0 =
O(nwn ), K1 = O(wn+1 ) at w = 0) and polar cancellation yield the exact permanent recurrences
128(n + 2)2 Fn+2 (MGHZ3 ) − 24(27n2 + 81n + 62)Fn+1 (MGHZ3 )
+ 81(3n + 2)(3n + 4)Fn (MGHZ3 ) = 0,
(n + 1)(n + 2)3 Fn+2 (MGHZ4 ) − (n + 1)(2n + 3)(10n2 + 30n + 23)Fn+1 (MGHZ4 )
+ (2n + 1)(2n + 3)(4n + 3)(4n + 5)Fn (MGHZ4 ) = 0,
completing the proof of Theorem 1.4.

4.2

□

Proof of Theorem 1.3 (Tetrahedron ↔ GHZ4 Affine Husimi Duality)

Proof of Theorem 1.3. First, |Ψtet ⟩ and |GHZ4 ⟩ are inequivalent under O(3): in Cartesian coordinates on S 2 ,
Qtet (x, y, z) =

√

1
1 + 2 3 xyz − (x2 y 2 + y 2 z 2 + z 2 x2 ) ,
4

QGHZ4 (x, y, z) =


1
(1 + z 2 )2 − 4x2 y 2 .
8

Thus Qtet (−u) ̸= Qtet (u) (it contains the nonzero L = 3 spherical harmonic xyz and has symmetry
group Td , with 4 maxima and 4 minima on S 2 ), whereas QGHZ4 (−u) = QGHZ4 (u) (it has only
L ∈ {0, 2, 4} harmonics, symmetry group D4h , 2 maxima at (0, 0, ±1) where Q = 12 , and 4 minima
√
at (±1, ±1, 0)/ 2 where Q = 0).
2 = 4∂ 2 )
Now substitute the affine involution W = 4 − w2 (so w = 8 − 2W , ∂W = −2∂w , ∂W
w
into the Weierstrass invariants (21) and the Picard–Fuchs operator Ltet . For GHZ4 , the physical
phys
spectral curve is EGHZ
(w) : y 2 = −DGHZ4 (v, w) (matching the negative quartic leading sign of
4
Dtet (S, W )), whose Weierstrass invariants are (g2GHZ4 (w), −g3GHZ4 (w)) with
1
g2GHZ4 (w) = (3w3 + 18w2 − 96w + 128),
6

−g3GHZ4 (w) =

1
(3w − 8)(9w3 − 18w2 + 96w − 128).
54

Direct polynomial expansion (certified in Lean 4 Theorems thm05–thm09 and thm17) gives

1
3w3 + 18w2 − 96w + 128 ,
8

1
3
2
9W − 99W + 384W − 512 = − 9w3 − 18w2 + 96w − 128 ,
8

3W 3 − 45W 2 + 192W − 256 = −

1
3W − 8 = − (3w − 8),
2

which yields g2tet (4 − w/2) ≡ g2GHZ4 (w) and g3tet (4 − w/2) ≡ −g3GHZ4 (w) = g3 (−DGHZ4 (v, w))
identically in Q[w]. Since two Weierstrass elliptic curves over Q(w) with identical (g2 , g3 ) are
isomorphic over Q(w) via the identity scaling u = 1 (zero quadratic twist), this proves (11) and
∼Q(w) E phys (w). Moreover, the differential operators match up to a
establishes Etet (4 − w/2) =
GHZ4
single linear factor:
4C2tet

w
w
w
2
4−
∂w
− 2C1tet 4 −
∂w + C0tet 4 −
2
2
2


=

w−8
LGHZ4 .
64

(28)

Define the affine-flipped density ρ̃(W ) := 2 ρGHZ4 (8 − 2W ) on [0, 4] (the probability density of
W ′ := 4 − 12 PeGHZ4 (u), where PeGHZ4 = 128PGHZ4 ∈ [0, 8]). By (28), ρ̃(W ) satisfies the exact same
differential equation Ltet (ρ̃) = 0 on (0, 3) ∪ (3, 4), with identical vanishing Lagrange concomitants
at
W ∈ {0, 3, 4} (inherited directly from ρGHZ4 at w ∈ {8, 2, 0}). Hence its moments Cen :=
R4 n
n tet
0 W ρ̃(W ) dW satisfy the exact same 2nd-order recurrence as Cn = 108 Bn :
(4n + 7)(4n + 9) Xn+2 − 4(28n2 + 84n + 65) Xn+1 + 192(n + 1)2 Xn = 0
13

(∀ n ≥ 0).


GHZ3 (Qmax = 12 ; G = 1 bit)
GHZ4 (Qmax = 12 ; G = 1 bit)
Tetrahedron (Qmax = 13 ; G = log2 3)
Octahedron (Qmax = 29 ; G = log2 92 )

Probability density ½Qª (Q)

12
10
8
6
4
2
0
0.0

0.1

0.2

0.3

­

0.4

®

Normalized Husimi overlap Qª (u) = j u­m jª j2

Per-qubit permanent edge m1 log2 wmax (Mª )

(a) Entanglement Compression of Exact Elliptic Husimi Densities

14

0.5

(b) Entanglement-Edge Law Across All 6 Platonic/GHZ Designs
Icosahedron (m = 12)

2.25
2.00
1.75

Cube (g = 2)

1.50
Oct 3-MUBs (g = 1)

1.25
GHZ4 (g = 1)

1.00

Tet SIC (g = 1)

0.75
0.50

GHZ3 (g = 1)

1.0

1.5

2.0

2.5

3.0

Geometric Measure of Entanglement G(ª) = ¡log2 Qmax (ª) (bits)

Figure 2: (a) Exact normalized Husimi densities QΨ (u) = |⟨u⊗m |Ψ⟩|2 for all four genus-1 designs
on the common probability axis [0, 21 ], showing entanglement compression of the upper edge from
1
2
1
2 (GHZ3 , GHZ4 ) to 3 (Tetrahedron) and 9 (Octahedron). (b) The Entanglement–Edge Identity
(Proposition 1.1) relating Geometric Measure of Entanglement G(Ψ) to the per-qubit exponential
1
log2 wmax (MΨ ) across all six designs.
permanent rate m
Check the two initial conditions (n = 0, 1): C0 = Ce0 = 1, and since E[PeGHZ4 ] = 128B1 (GHZ4 ) =
128
16
40 = 5 ,


1e
8
12
1
e
C1 = E 4 − PGHZ4 = 4 − =
= 108 ·
= C1 .
2
5
5
45
Because the leading coefficient (4n + 7)(4n + 9) is nonzero for all n ≥ 0, induction yields Cn = Cen
for every n ≥ 0. By uniqueness of the Hausdorff moment problem on [0, 4], the pushforward
d

1
W and
measures coincide: W = 4 − 12 PeGHZ4 . Converting to normalized Husimi overlaps Qtet = 12
d

1 e
QGHZ4 = 16
PGHZ4 gives Qtet = 31 (1 − 2QGHZ4 ), proving (12).
d

1
1
unit ) where P unit = 2Q
Finally, since Ptet = 108
(1 − PGHZ
W = 27
GHZ4 ∈ [0, 1] has r-th moment
GHZ4
4

Pr
r 2
1
unit
n
k=0 k (4k)!(4r − 4k)!, expanding (1 − PGHZ4 ) by the binomial theorem and multiplying
(4r+1)!
by A4,2 (n) = (4n + 1)!/(n!)4 yields (13) for all n ≥ 0.

Remark 4.1 (Wehrl and Rényi entropy duality). Theorem 1.3 implies that for every continuous
R
R
1−2QGHZ4 (u) 
function φ, S 2 φ(Qtet (u)) dσ(u) = S 2 φ
dσ(u). Thus the entire family of Wehrl–Rényi
3
entropies of the maximally entangled 4-qubit Platonic Tetrahedron state is determined algebraically
by the 4-qubit GHZ state, even though the two states sit at opposite extremes of 4-qubit symmetric
entanglement (G = log2 3 vs. G = 1 bit).

5

Genus-2 Hyperelliptic Picard–Fuchs Equation for the Regular
Cube (m = 8)

We now prove Theorem 1.5, demonstrating how the invariant-curve framework crosses cleanly from
genus 1 to genus 2.

5.1

S3 -Invariant Genus-2 Spectral Curve and 176-Term Integer Griffiths–Dwork
Certificate

The eight vertices of the regular cube are the union of two dual tetrahedra, so
Pcube (x, y, z) = Ptet (x, y, z) Ptet (−x, −y, −z) =
14


1 
W
(1 − e2 )2 − 12e3 =:
,
1296
1296


where e2 = XY + Y Z + ZX and e3 = XY Z for (X, Y, Z) = (x2 , y 2 , z 2 ) on X + Y + Z = 1. Solving
2
linearly for e3 = (1−s)12 −W in terms of s := e2 exhibits X, Y, Z as the three real non-negative roots of
2

1
3
2
U 3 − U 2 + sU − (1−s)12 −W = 0. Since | ∂W
∂e3 | = 12 and e3 DiscU (U − U + sU − e3 ) = − 576 Dcube (s, W )
2
with Dcube (s, W ) given by (16), the S3 -invariant pushforward measure on S yields

ρcube (W ) =

3
π

Z s+ (W )
s− (W )

ds
6
=
π
12 −Dcube (s, W )/576
p

Z s+ (W )
s− (W )

ds
p

−Dcube (s, W )

.

Here degs Dcube (s, W ) = 6, and its s-discriminant factors over Z[W ] as
Discs (Dcube ) = −146081389744226304 W 5 (W − 1)4 (9W − 16)(16W − 9)2 ,
showing that y 2 = Dcube (s, W ) is a smooth hyperelliptic curve of genus 2 for every W ∈
/
9
16
{0, 16 , 1, 9 , ∞}.
1 (C ) of this genus-2 curve, Griffiths–Dwork
In the 4-dimensional first de Rham cohomology HdR
W
−1/2
k
pole-order reduction of ∂W (Dcube ) (k = 0, 1, 2, 3, 4) produces the minimal 4th-order Fuchsian
P
k with exact integer polynomial coefficients:
Picard–Fuchs operator Lcube
:= 4k=0 Ckcube (W ) ∂W
4
C4cube (W ) = 256 W 2 (W − 1)(9W − 16)(16W − 9)(11W 2 − 72W + 12),
C3cube (W ) = 256 W (17424W 5 − 166744W 4 + 360607W 3 − 268680W 2 + 71508W − 6912),
C2cube (W ) = 96(131868W 5 − 1248865W 4 + 2003270W 3 − 945740W 2 + 150856W − 9216), (29)
C1cube (W ) = 1008(9108W 4 − 89491W 3 + 86580W 2 − 18196W + 2640),
C0cube (W ) = 567(1573W 3 − 18216W 2 + 4420W − 1056).
−1/2

−9/2

Computing Lcube
(Dcube ) = Ncube (s, W ) Dcube (degs Ncube = 24) and solving the linear system
4
∂Q
7 ∂Dcube
= Ncube yields a unique polynomial Qcube (s, W ) ∈ Z[s, W ] of bidegree (21, 12)
∂s Dcube − 2 Q ∂s
with 176 nonzero integer terms and denominator 1, printed in full in Appendix A (and independently
verified in Pillar 6 of verify_m17_zero_float.py). Integrating (17) around the closed Pochhammer
9
9
) ∪ ( 16
, 1).
cycle encircling [s− (W ), s+ (W )] on CW (C) gives Lcube
(ρcube (W )) = 0 on (0, 16
4
cube
Computing the indicial polynomial of L4
at each singularity reveals its full Riemann scheme:
9
W = 0 (vertex) W = 16
(saddle) W = 1 (face) W = 16
(recip.) 11W 2 − 72W + 12 = 0
9

{0, 0, 1, 1}

{0, 1, 1, 2}

{0, 1, 1, 2}

{0, 1, 1, 2}

{0, 1, 2, 4} (app.)

W =∞
{ 87 , 98 , 11
, 13
}
8
8

√
Notice that the two roots W = 36±211 291 of 11W 2 − 72W + 12 = 0 are genuine apparent singularities
13
(classic Wronskian zeros of genus-2 Picard–Fuchs equations), while the ∞-exponents { 78 , 98 , 11
8 , 8 }

produce the exact leading recurrence factor (8n + 19)(8n + 21)(8n + 23)(8n + 25) matching m = 8.

5.2

Zero-Gap Boundary Concomitant Proof of the 6-Term Cube Moment
Recurrence

9
To handle the interior edge saddle W = 16
(as well as the genus-1 saddles in Section 3) with complete
analytic rigor, we first prove a general local normal-form lemma for 2-dimensional Morse-saddle
pushforwards.

Lemma 5.1 (Two-Sided Smoothness of 2D Morse-Saddle Pushforward Densities). Let f : S 2 → R
be real-analytic, and suppose that the critical set of f inside the level curve f −1 (c) consists solely
of finitely many non-degenerate Morse saddle points p1 , . . . , pK ∈ S 2 . Then there exists ε0 > 0
and functions G, H ∈ C ∞ ((−ε0 , ε0 )) (real-analytic near 0) such that the pushforward density ρf of
(S 2 , σ) under f satisfies
ρf (c + t) = G(t) log

1
+ H(t)
|t|

∀ t ∈ (−ε0 , ε0 ) \ {0},

(30)

with identical G(t) and H(t) (and all derivatives G(j) (0), H (j) (0)) on both sides t > 0 and t < 0.
15


2
Proof. Choose a C ∞ partition of unity χreg + K
j=1 χj = 1 on S where χreg vanishes in a
neighborhood of {p1 , . . . , pK } and each χj is supported inside a small chart Uj around pj . Since
∇S 2 f =
̸ 0 on Rf −1 (c)∩supp(χreg ), the implicit function theorem implies that the regular contribution
ρreg (c + t) = f =c+t χreg 4π|∇dℓ 2 f | is C ∞ across t = 0.
S
Inside each chart Uj , the real-analytic Morse lemma provides local real-analytic coordinates
(ξ, η) centered at pj on a square [−R, R]2 ⊂ Uj in which f (ξ, η) = c + ξη and the surface measure is
P
hj (ξ, η) dξ dη with hj (ξ, η) = a,b≥0 cab ξ a η b converging absolutely on [−R, R]2 . Choose r ∈ (0, R)
so that χj ≡ 1 on [−r, r]2 ; the outer annulus [−R, R]2 \ (−r, r)2 contains no critical points of f ,
so its pushforward contribution is again C ∞ across t = 0. On the inner square [−r, r]2 , for any
t ∈ (−r2 , r2 ) \ {0}, the level set {ξη = t} ∩ [−r, r]2 consists of two hyperbola branches parameterized
by ξ ∈ [|t|/r, r] and ξ ∈ [−r, −|t|/r] with η = t/ξ and coarea measure dξ/|ξ|. For any monomial
ξ a η b , on the positive branch ξ > 0 we have ξ a η b = tb ξ a−b , while on the negative branch ξ = −u < 0
we have (−u)a (−t/u)b = (−1)a+b tb ua−b , for both signs of t. Summing both branches yields, for
every t ∈ (−r2 , r2 ) \ {0}:

P

Ia,b (t) :=

Z
ξη=t
|ξ|,|η|≤r

ξaηb


dξ
= 1 + (−1)a+b tb
|ξ|

Z r

ua−b−1 du.

|t|/r

Evaluating the elementary integral in the three cases:
• If a + b is odd, then Ia,b (t) = 0 identically for both t > 0 and t < 0.
• If a = b, then Ia,a (t) = 2ta 2 log r − log |t| identically for both t > 0 and t < 0.


• If a ̸= b and a + b is even, then a − b is also even, so |t|a−b = ta−b for both signs of t, giving
2 b a−b ta−b
Ia,b (t) =
t r
− a−b
a−b
r

!

=


2
ra−b tb − rb−a ta ,
a−b

which is the exact same polynomial in t on both sides t > 0 and t < 0.
Summing the absolutely convergent series

2
a,b≥0 cab Ia,b (t) on |t| < r /2 (together with the smooth
P P
(j)
outer and regular pieces) yields (30) with G(t) = 2 j a≥0 caa ta and H(t) both real-analytic

P

across t = 0.

For the Cube function W = (1 − e2 )2 − 12e3 on the simplex X + Y + Z = 1 (X, Y, Z ≥ 0), the
9
critical points inside W −1 ( 16
) are readily classified: by Lagrange multipliers, any interior critical
point satisfies −2(1−e2 )(1−X)−12Y Z = λ (and cyclic), which forces at least two coordinates equal
(say X = Y and Z = 1 − 2X with X ∈ (0, 12 )). Along this line e2 = 2X − 3X 2 and e3 = X 2 (1 − 2X),
giving W (X) = 9X 4 + 12X 3 − 2X 2 − 4X + 1 with derivative W ′ (X) = 4(X + 1)(3X − 1)(3X + 1),
whose sole root in (0, 12 ) is X = 13 (the 8 vertices, where W = 0). On the boundary Z = 0
9
(X + Y = 1), W = (1 − XY )2 attains its critical value 16
uniquely at X = Y = 12 , Z = 0,
√
i.e., precisely at the 12 edge √midpoints (±1, ±1,
0)/ 2 and cyclic permutations. In exact local
√
2 −v 2 +u
2 −v 2 −u
1−u√
1−u√
orthonormal coordinates x =
,y=
, z = v, we have e2 = 14 − u2 + 12 v 2 + O(4)
2
2

9
2
and e3 = 14 v 2 + O(4), yielding W − 16
= 32 u2 − 15
4 v + O(4), confirming that all 12 edge midpoints
45
9
are non-degenerate Morse saddles with | det H| = 2 . Thus Lemma 5.1 applies verbatim at W = 16
.
For a 4th-order operator Lcube
,
Lagrange’s
integration-by-parts
identity
takes
the
form
4

W n Lcube
(ρ) − ρ (Lcube
)∗ (W n ) =
4
4
k−1−j

3
d X
Kj (W, n) ρ(j) (W ),
dW j=0

d
n cube (W ) . Unlike the genus-1 cases, K , K , K
where Kj (W, n) = 4k=j+1 (−1)k−1−j dW
0
1
2
k−1−j W Ck
9
do not vanish individually at W = 1 or W = 16 ; instead, their combination against ρcube vanishes
identically by exact local cancellation:

P


16


(i) Lower edge W = 0+ : Inspecting (29) directly, C4cube (W ) = O(W 2 ), C3cube (W ) = O(W ), and
P
C2cube (W ), C1cube (W ) = O(1) as W → 0. Hence in Kj (W, n) = 4k=j+1 (−1)k−1−j (W n Ckcube )(k−1−j) ,
each term k = 4, 3, 2, 1 differentiates a function of order O(W n+2 ), O(W n+1 ), O(W n ), O(W n )
respectively (3 − j), (2 − j), (1 − j), (−j) times, giving explicitly Kj (W, n) = O(W n+j−1 ) for
every j ∈ {0, 1, 2, 3}. Meanwhile, around each of the 8 cube vertices vi where W = 0, the single
i
antipodal factor 1−u·v
= 14 θ2 +O(θ4 ) vanishes quadratically in geodesic polar coordinates (θ, ϕ)
2
while the remaining 7 factors are strictly positive and real-analytic
√
√in (θ cos ϕ, θ sin ϕ). Writing
P
W = θ2 (a0 + k≥1 ak (ϕ)θk ) with a0 > 0, inverting for θ = W ψ( W , ϕ) via the real-analytic
θ ∂θ
implicit function theorem, and integrating sin
4π ∂W dϕ over ϕ ∈ [0, 2π] cancels all odd powers of
√
W under the involution (θ, ϕ) 7→ (−θ, ϕ + π). Therefore ρcube (W ) is real-analytic on [0, ε), so
P
(j)
(j)
all derivatives ρcube (W ) are bounded as W → 0+ and 3j=0 Kj (W, n)ρcube (W ) = O(W n−1 ) → 0
for every n ≥ 2.
(ii) Upper edge W = 1− (exact face-center Taylor annihilation):
Around any of the 6 face
√
2
centers, e.g. (0, 0, 1), write x = r cos ϕ, y = r sin ϕ, z = 1 − r and set u = r2 , c = sin2 (2ϕ).
Then e2 = u − u2 + 14 cu2 , e3 = 14 cu2 (1 − u), and
7
7
1
1
ε := 1 − W = 2u − 3 − c u2 + 2 − c u3 − 1 − c + c2 u4 .
2
2
2
16


Reverting this power series for u(ε, c) to order ε4 and averaging ρcube (1 − ε) = 32 Eϕ √∂u/∂ε


1−u(ε,c)

 −k
via Eϕ [sin2k (2ϕ)] = 2k
yields the exact rational Taylor expansion
k 4

ρcube (1 − ε) =

3 21
1071 2 12621 3
+ ε+
ε +
ε + O(ε4 ),
4 32
1024
8192

1071
′′
−
so ρcube (1− ) = 34 , ρ′cube (1− ) = − 21
32 , and ρcube (1 ) = 512 . Meanwhile K3 (1, n) = 0 and

K0 (1, n) = −5488(98n + 347),

K1 (1, n) = −1568(392n − 1111),

K2 (1, n) = 1229312.

Evaluating the Lagrange concomitant at W = 1− gives
K0 (1, n) ·

3
21
1071
+ K1 (1, n) · −
+ K2 (1, n) ·
4
32
512
= (−403368 + 403368) n + (−1428252 − 1143219 + 2571471) ≡ 0


identically for all n (certified in Lean 4 Theorem thm12)!
9
(iii) Interior edge saddle W = 16
(structural integrability proof of concomitant cancel9
lation): Let p := 16 and t := W − p. By Lemma 5.1, ρcube (p + t) = G(t) log |t|−1 + H(t) on
(−ε0 , ε0 )\{0} where G and H are real-analytic across t = 0 with identical values and derivatives
on both sides t > 0 and t < 0. Since Lcube
(ρcube ) = 0 on (−ε0 , 0) ∪ (0, ε0 ), Lagrange’s identity
4
gives


d 
1
B (p + t)n , ρcube (p + t) = −ρcube (p + t) (Lcube
)∗ (p + t)n = O log
4
dt
|t|


because (Lcube
)∗ ((p + t)n ) is a polynomial in t. Since log |t|−1 is L1 -integrable at t = 0,
4
its antiderivative B[(p + t)n , ρcube (p + t)] has finite one-sided limits C± := limt→0± B[(p +
t)n , ρcube (p + t)] and cannot have any singular term t−3 , t−2 , t−1 , or log |t| as t → 0± . On the
other hand, substituting ρcube (p + t) = −G(t) log |t| + H(t) into B[(p + t)n , ρcube (p + t)] =
P3
(j)
0
j=0 Kj (p + t, n) ρcube (p + t) produces a Laurent–logarithmic expansion whose constant (t )
(m)

coefficient b0 is a universal bilinear expression in {Kj (p, n), G(m) (0), H (m) (0)}—identical
for t > 0 and t < 0 by Lemma 5.1. Hence C+ = b0 = C− , and therefore
 


lim B (p + ε)n , ρcube (p + ε) − B (p − ε)n , ρcube (p − ε)


ε→0+

17

= b0 − b0 = 0


(a) Genus-2 Regular Cube (m = 8): Exact Density & Face-Center Law (b) Cube 4th-Order PF Singularities & Genus Hierarchy
m
Exact genus-2 density ½cube (W)
Face-center Taylor ( 34 + 2132 " + … )

2.5

Edge saddle
W = 169

2.0

©1 (face)ª
0; 1; 1; 2

© 0 ª
0; 0; 1; 1

1.5
1.0
0.5
0.0

½(1 ¡ ) = 34
(B[W n ; ½]j1 ¡ ´ 0)

0.0

0.2

0.4

Genus Law g(GHZm ) = b 2¡ 1 c

4

Spectral genus g

Exact genus-2 density ½cube (W)

3.0

0.6

0.8

©

¡
wapp

2
1

©

2

(saddle)
ª

16
©9

1

2

3

4 5 6 7 8
Number of qubits m

W = 1296 Pcube (u) = (1 ¡ e2 )2 ¡ 12e3 2 [0; 1]

0

ª

9

10

(recip.)ª

0; 1; 1; 2

ª

0; 1; 2; 4

1.0

+
wapp

0; 1; 2; 4

0

0; 1; 1; 2

9
16
©

3

Physical support W 2 [0; 1]

3

4

5©

6ª

Complex W-plane (Re W axis; 1 exponents 78 ; 98 ; 118 ; 138 )

Figure 3: (a) Exact genus-2 hyperelliptic density ρcube (W ) on [0, 1] overlaid with the exact face1071 2
12621 3
center Taylor expansion 34 + 21
32 ε + 1024 ε + 8192 ε (ε = 1 − W ) whose values annihilate the
−
4th-order Lagrange concomitant at W = 1 . (b) Singularity portrait of Lcube
showing√physical
4
16
9
±
singularities {0, 16 , 1}, reciprocal branch point 9 , apparent quadratic roots wapp = 36±211 291 , and
inset illustrating the GHZm genus law g = ⌊(m − 1)/2⌋ alongside the Platonic solids.
unconditionally for every n ≥ 0, without any appeal to external computation. (As an indepen20909 2
66509681 3
4
dent symbolic cross-check, substituting G(t) ∝ 1 + 133
450 t + 18000 t + 72900000 t + O(t ) in Pillar 7
of verify_m17_zero_float.py directly confirms that the coefficients of log |t|, t−3 , t−2 , t−1
vanish identically as polynomials in n.)
Therefore 01 (Lcube
)∗ (W n ) ρcube (W ) dW = 0 holds unconditionally for every n ≥ 2. Computing
4
en := 1296n B cube :
the formal adjoint explicitly yields the exact 6-term linear recurrence for B
n
R

en+3
99(8n + 19)(8n + 21)(8n + 23)(8n + 25) B
en+2
− 8(501088n4 + 3683776n3 + 10586156n2 + 14217914n + 7543221) B
en+1
+ 4(2665664n4 + 14240448n3 + 29630992n2 + 29036448n + 11448423) B
en
− 96(111968n4 + 403200n3 + 565740n2 + 363282n + 95011) B
en−1 − 442368n2 (n − 1)2 B
en−2 = 0
+ 768n2 (5380n2 + 8444n + 6529) B

(∀ n ≥ 2),

(31)

which we also independently verified to hit exact 0 across all 15 consecutive checks n = 2, . . . , 16
e0 , . . . , B
e19 . Figure 3 displays ρcube (W ) together with its
against the directly integrated moments B
face-center Taylor law and the singularity portrait of Lcube
.
□
4

6

The Spherical 5-Design Icosahedron (m = 12) and Open Problems

Placing one vertex of the regular icosahedron (m = 12) at the north pole (0, 0, 1), its antipode at
(0, 0, −1), and two staggered pentagonal rings at latitudes z = ± √15 (radius √25 ), Chebyshev’s k = 5
cosine identity shows that Pico (u, ϕ) is quadratic in c5 := cos(5ϕ):
Pico (u, ϕ) =

(u2 − 1)(u2 − 5)(11u4 − 10u3 + 10u + 5)(11u4 + 10u3 − 10u + 5)
12800000
11u(1 − u2 )7/2 (u4 + 10u2 + 5)
(1 − u2 )6 2
+
c5 −
c .
3200000
3200000 5

18


1
Its three symmetry-induced critical values on S 2 are Pmin = 0 (12 vertices), Psad = 102400
(30
1
edge midpoints), and Pmax = 91125
(20 face centers). Averaging over ϕ (E[c5 ] = 0, E[c25 ] = 12 ) and
integrating over u ∈ [−1, 1] yields

B1ico =

1
,
136500

cico =

1
= 10500,
13 B1ico

per(Mico ) = 13! B1ico =

228096
.
5

28
By Proposition 1.1, Qmax (Ψico ) = 10500/91125 = 243
(recovering the exact Geometric Measure of
243
Entanglement G(Ψico ) = log2 28 ≈ 3.117458 bits [1]), while the Pate–Stieltjes permanent edges are

2176782336
12230590464
,
wmax (Mico ) =
.
25
125
Because Pico (u, ϕ) is quadratic (rather than linear) in cos(5ϕ), integrating out ϕ does not immediately
yield a single hyperelliptic curve, pointing naturally to the following open problems:
wsad (Mico ) =

Open Problem 6.1 (Klein-Invariant Spectral Genus and Picard–Fuchs Equation of the Icosahedron
(m = 12) and Dodecahedron (m = 20)). By Klein’s invariant theory of the icosahedral group Ih ,
Pico (u) lies in the polynomial ring generated by the degree-6 icosahedral invariant f6 and degree-10
2 = K(f , f ). Determine the exact spectral
dodecahedral invariant f10 subject to Klein’s syzygy f15
6 10
genus and minimal Fuchsian Picard–Fuchs ODE for Bnico (m = 12) and Bndodec (m = 20), and test
whether the ∞-exponents continue the universal odd-factor polar cancellation pattern observed for
m = 3, 4, 6, 8.
Open Problem 6.2 (Classification of Non-Isomorphic Affine Husimi Dual Pairs). Beyond the
sporadic 4-qubit Tetrahedron ↔ GHZ4 duality (12), do there exist any other O(3)-inequivalent
pairs of symmetric m-qubit Majorana states (|Ψ1 ⟩, |Ψ2 ⟩) (m ≥ 5) whose Husimi functions on (S 2 , σ)
d

are affinely equidistributed, QΨ1 = a + b QΨ2 ?
Open Problem 6.3 (Higher-Rank Quantum Designs (d ≥ 3)). For d-dimensional SIC-POVMs
(m = d2 ) and complete sets of d + 1 MUBs (m = d(d + 1)) in Cd , note that 2d ≤ m + 1 holds for
every d ≥ 2, so Theorem 1.7 of [3] guarantees that Fn (M ) is Stieltjes. Determine the minimal
Picard–Fuchs ODE order for the d = 3 Hesse SIC-POVM (m = 9) and d = 3 4-MUBs (m = 12) on
CP2 .

7

Independent Machine Verification and Constructive Lean 4
Audit

Although every theorem above has been proved self-containedly in this manuscript, all algebraic
identities, exact moments, and boundary concomitants have been independently machine-verified
without floating-point arithmetic:
(1) AST-Audited Zero-Float Exact-Q Python Suite (verify_m17_zero_float.py): Executes 12/12 passing pillars covering: (P1) exact symbolic S4 Jacobian identity Dtet (e3 , e4 ) −
2 ≡ 0 (mod x2 +y 2 +z 2 −1); (P2–P4) all four genus-1 degree-6 Griffiths–Dwork certificates
12Jtet
(Qtet , Qoct , QGHZ3 , QGHZ4 ) and Weierstrass invariants (g2 , g3 , ∆, j); (P5) affine j-invariant isomorphism jtet (4 − w/2) ≡ jGHZ4 (w), ODE pullback (28), and double-binomial SIC-POVM
permanent identity (13) for n = 0, . . . , 20; (P6) reconstruction and exact polynomial verification of the 176-term integer genus-2 Cube certificate Qcube ∈ Z[s, W ] together with exact
e0 , . . . , B
e19 ; (P7) Lagrange concomitant vanishing across all five ODEs
0 check of (31) on B
(including Cube face-center Taylor expansion and Picard–Lefschetz Laurent-pole cancellation
9
at W = 16
); (P8) polar-multiplier cancellation and characteristic singularity roots for all four
√ √
permanent recurrences; (P9) exact symbolic Ryser permanent cross-checks over Q( 2, 3, i) for
Mtet , Moct , MGHZ3 , MGHZ4 , Mcube (n = 1) and MGHZ3 , Mtet (n = 2); (P10) squarefreeness and
genus law g(GHZm ) = ⌊(m − 1)/2⌋ for m = 2, . . . , 10; (P11) Icosahedron B1ico , per(Mico ), Qmax
and all six Entanglement–Edge laws; and (P12) self-AST audit confirming zero float literals
and zero floating-point library imports/calls.
19


(2) Constructive Pure-Init Lean 4.36.0 Formalization (PlatonicPicardFuchs.lean):
Compiles cleanly under lean -DwarningAsError=true with zero Mathlib dependencies, zero
sorryAx, zero Classical.choice, and zero Lean.ofReduceBool. It builds a constructive
bivariate polynomial ring Poly2 over Int with proved evaluation soundness (p2Eval_mul,
p2Eval_zero_of_trim_nil) and formally certifies 17 flagship theorems (thm01–thm17): all
four genus-1 cleared-Z Griffiths–Dwork polynomial identities, the direct (g2 , g3 ) and j-invariant
isomorphisms and three ODE pullback identities, Lagrange concomitant vanishing for Tetrahedron, Octahedron, and the genus-2 Cube upper edge for all n ∈ Z, characteristic permanent
roots, and all six cleared-Z Entanglement–Edge and base-permanent laws.

A

Integer Griffiths–Dwork Certificate Qcube (s, W )

To make Theorem 1.5 100% self-contained and verifiable directly from this manuscript without
external files, we print the entire unique primitive integer Griffiths–Dwork polynomial
Qcube (s, W ) =

21
X

qk (W ) sk ∈ Z[s, W ]

k=0
−1/2

cube
cube
satisfying ∂Q∂s
Dcube − 27 Qcube ∂D∂s
= Ncube (s, W ) identically in Q[s, W ] (where Lcube
(Dcube ) =
4

−9/2

Ncube Dcube ):

20


q0 (W ) = 986337W 12 − 34416090W 11 − 10238967W 10
+ 2477294448W 9 − 13705609530W 8 + 35742110100W 7
− 57391396230W 6 + 66838372872W 5 − 64021951803W 4
+ 50669886390W 3 − 29112038787W 2 + 10082324760W
− 1535323500,
q1 (W ) = −1082565W 12 + 807759702W 11 − 4315488273W 10
− 22184369424W 9 + 216694921602W 8 − 717555283980W 7
+ 1394879491110W 6 − 1893287564664W 5 + 1919205184791W 4
− 1428817933146W 3 + 730588066635W 2 − 231112739688W
+ 35099037900,
q2 (W ) = −2339062110W 11 + 10862997642W 10 + 192943700784W 9
− 1752346128048W 8 + 6389588491548W 7 − 13829425086036W 6
+ 20669647486488W 5 − 22231563025896W 4 + 16476035381778W 3
− 7806287722662W 2 + 2211290470632W − 328407504120,
q3 (W ) = 336461202W 11 + 13108678254W 10 − 672679280880W 9
+ 6431126425488W 8 − 27182422374756W 7 + 66832025481732W 6
− 111070213841544W 5 + 130131376150632W 4 − 100800249332574W 3
+ 46027046371902W 2 − 11253931570008W + 1544476830552,
q4 (W ) = −11410884639W 10 + 704578358088W 9 − 10121150290752W 8
+ 57037301331912W 7 − 168958700852298W 6 + 318509716399512W 5
− 415120976264700W 4 + 349844565182808W 3 − 159727476240591W 2
+ 30779909421696W − 3057202447884,
q5 (W ) = −713843361W 10 − 157030000056W 9 + 6156001665360W 8
− 58368402920952W 7 + 227067519724122W 6 − 484257932327208W 5
+ 689781334295148W 4 − 648903117619944W 3 + 305541452295999W 2
− 29918508090048W − 4482521882676,
q6 (W ) = 67673495736W 9 − 1905153353208W 8 + 29207830313592W 7
− 160972663321176W 6 + 345395361304200W 5 − 392804512281864W 4
+ 364024541581224W 3 − 167418622671240W 2 − 76810451105376W
+ 42858983607264,
q7 (W ) = −2392035624W 9 + 522060012216W 8 − 8434753752456W 7
+ 56001236945976W 6 − 46936500016728W 5 − 436440664328952W 4
+ 886581189917544W 3 − 592586487287448W 2 + 312780845269152W
− 115874355790944,
q8 (W ) = −84722547294W 8 + 731320672356W 7 + 5015196520614W 6
− 98084794845576W 5 + 777846131100678W 4 − 1876543628095404W 3
+ 1480004297735562W 2 − 473641062690096W + 164518819427880,
q9 (W ) = 10636417638W 8 − 533047899708W 7 − 6794541502182W 6
+ 98997391822968W 5 − 397816008321342W 4 + 1230083485269876W 3
− 1339897548825306W 2 + 327280232018640W − 117983890323432,
q10 (W ) = −20193734484W 7 + 2119148467884W 6 − 27280815408792W 5
+ 64376725181832W 4 − 15599627772420W 3 + 244435200542172W 2
− 27286164946128W + 15667400584368,

21


q11 (W ) = −15731834580W 7 + 190270519236W 6 + 553553171208W 5
+ 18367958590200W 4 − 254034482779812W 3 + 374083864947828W 2
− 86945613214800W + 33300464560272,
q12 (W ) = 104788298538W 6 + 610855031016W 5 − 14021781414444W 4
+ 31516602345720W 3 − 156673417624326W 2 + 23975745945120W
− 15004994203512,
q13 (W ) = 10636417638W 6 − 102409284312W 5 − 1044122542884W 4
+ 22170504996792W 3 − 57470958951930W 2 + 13207449327264W
− 4181085534600,
q14 (W ) = −55964857608W 5 + 241917361128W 4 − 1442837405880W 3
+ 24822804003192W 2 − 2364310494432W + 2767773754080,
q15 (W ) = −2392035624W 5 − 4514650344W 4 − 391005221112W 3
+ 7907702797800W 2 − 1741844042208W + 509067983520,
q16 (W ) = −5536453923W 4 + 271359710118W 3 − 1267611972039W 2
− 207925463592W − 236775954492,
q17 (W ) = −713843361W 4 + 75166179606W 3 − 713370709233W 2
+ 93556619352W − 59363790948,
q18 (W ) = 7732545282W 3 − 95175736614W 2 + 50200252200W
+ 4826988936,
q19 (W ) = 336461202W 3 − 4452255234W 2 + 10520957160W
+ 2873560536,
q20 (W ) = −27785835W 2 + 1050809760W + 333430020,
q21 (W ) = −1082565W 2 + 40940640W + 12990780.

References
[1] M. Aulbach, D. Markham, and M. Murao, The maximally entangled symmetric state in terms
of the geometric measure, New J. Phys. 12 (2010), 073025.
[2] L. R. Chalmers, A counterexample to the real Bapat–Sunder permanental eigenvalue conjecture,
preprint, arXiv:2611.23269 (November 2026).
[3] L. Eriksson, The Pate–Stieltjes Moment Phenomenon: Exact Elliptic and Hypergeometric Stieltjes Measures for Real-Stable Diagonals and Positive Semidefinite Permanents, Autonomous Independent Research Repository, ARR-2026-4N7VC6EKE2977V5H (December 2026),
https://airr.science/papers/ARR-2026-4N7VC6EKE2977V5H/.
[4] D. G. Glynn, The permanent of a square matrix, European J. Combin. 31 (2010), 1887–1891.
[5] P. A. Griffiths, On the periods of certain rational integrals: I, II, Ann. of Math. (2) 90 (1969),
460–541.
[6] E. H. Lieb, Proofs of some conjectures on permanents, J. Math. Mech. 16 (1966), 127–134.
[7] P. A. MacMahon, Combinatory Analysis, Vol. 1, Cambridge Univ. Press, 1915.
[8] E. Majorana, Atomi orientati in campo magnetico variabile, Nuovo Cimento 9 (1932), 43–50.
[9] J. Martin, O. Giraud, P. A. Braun, D. Braun, and T. Bastin, Multiqubit symmetric states with
high geometric entanglement, Phys. Rev. A 81 (2010), 062347.

22


[10] R. Miranda and U. Persson, On extremal rational elliptic surfaces, Math. Z. 193 (1986),
537–558.
[11] T. H. Pate, A characterization of a matrix inequality, Linear and Multilinear Algebra 16
(1984), 217–224.
[12] T. Zhang, Proof of Chollet’s permanent conjecture, preprint, arXiv:2612.07595 (December
2026).

23

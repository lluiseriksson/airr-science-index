# Congruence Classes of Characteristic Polynomials of Complex Seidel Matrices and an Infinite Frobenius Law

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3KAT2P2BNP8J0AWR/](https://airr.science/papers/ARR-2026-3KAT2P2BNP8J0AWR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3KAT2P2BNP8J0AWR/ARR-2026-3KAT2P2BNP8J0AWR-v1.pdf](https://airr.science/papers/ARR-2026-3KAT2P2BNP8J0AWR/ARR-2026-3KAT2P2BNP8J0AWR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3KAT2P2BNP8J0AWR` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer and information sciences
- **Keywords:** complex Seidel matrix, characteristic polynomial congruence, Gaussian integers, cyclotomic integers, Pfaffian minor identity, matching involution, Cassini identity, complex equiangular lines, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263kat2p2bnp8j0awr.v1](https://n2t.net/ark:/77985/a1arr20263kat2p2bnp8j0awr.v1)

## How to Cite

> Lluis Eriksson (2026). Congruence Classes of Characteristic Polynomials of Complex Seidel Matrices and an Infinite Frobenius Law. AIRR.SCIENCE, ARR-2026-3KAT2P2BNP8J0AWR (v1). https://airr.science/papers/ARR-2026-3KAT2P2BNP8J0AWR/

```bibtex
@article{arr_2026_3kat2p2bnp8j0awr,
  author  = {Lluis Eriksson},
  title   = {{Congruence Classes of Characteristic Polynomials of Complex Seidel Matrices and an Infinite Frobenius Law}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3KAT2P2BNP8J0AWR (v1)},
  url     = {https://airr.science/papers/ARR-2026-3KAT2P2BNP8J0AWR/},
}
```

## Abstract

Let A in C^{N x N} be a Hermitian shifted complex Seidel matrix with diagonal +1 and off-diagonal entries in a cyclic group of roots of unity mu_q. Extending the real congruence-class theory of Greaves-Yatsyna (2023) and Greaves-Phan (2024) into cyclotomic rings, we determine for every exponent e >= 1 and all sufficiently large N the exact number |C_N(mu_q, I)| of congruence classes of the characteristic polynomial chi_A(x) = det(x I_N - A) modulo powers of the ramified prime above p in the real cyclotomic subring O_q^+ = Z[zeta_q + zeta_q^{-1}], for all odd primes q = p and for Gaussian Seidel matrices q = 4. First (Theorem 1.1), for every odd prime p >= 3, every e >= 1, and all N >= (p-1)(2e^2 - e - 3)p^{e-1} (e >= 2), |C_N(mu_p, p_+^e)| = p^{(e-1)^2}, saturating the ramified Newton upper bound via 4-orientation end-edge toggle path gadgets T_{L,r} whose toggle differences form a Chebyshev Z-basis of O_p^+. Second (Theorem 1.2), for odd-order Gaussian Seidel matrices (q = 4, N odd), we prove an infinite all-degree generating-function identity over F_2[[y]]: the normalized parity bits b_j = (c_j / 2^{floor(j/2)}) mod 2 depend solely on the simple graph G of +-i-edges and satisfy y A(y) B(y) = E(y) + P(y) + 1 (mod 2), proved via Sherman-Morrison-Woodbury reduction, Jacobi diagonal elimination, Cayley's Pfaffian minor identity, and two fixed-point-free matching symmetric-difference involutions. Its specializations lock every bit b_{4r-1} (e.g. b_7 = b_4 + (1+b_3)b_5, b_{11} = b_4 + b_4 b_5 + b_6 + b_3 b_9), force the exact finite-N transition |C_7(mu_4, 16)| = 128, |C_9(mu_4, 16)| = 192 = 3*2^6, and |C_N(mu_4, 16)| = 256 for every odd N >= 11 (Corollary 4.1), and create an exact parity deficit floor((e-2)/2). Third (Theorems 1.3 and 1.4), a two-stage construction combining Cassini path-unions over F_2[x] with additive Q == 1 (mod 2^e) single-edge and end-edge toggle gadgets proves |C_N(mu_4, 2^e)| = 2^{(e-1)^2 - floor((e-2)/2)} for odd N >= (6e^2 - 16e + 5)2^{e-1} and |C_N(mu_4, 2^e)| = 2^{(e-2)(e-1)} for even N >= (5e^2 - 13e + 2)2^{e-1} (e >= 4). Finally (Theorems 6.1 and 6.3), we derive minimal-degree power-sum realizations, the unconditional even-N Gaussian valuation bound v_2(Tr(A^k) - N^k) >= ceil(k/2) (exact for all odd k >= 3), and a mod-16 Frobenius elimination for mu_4 complex equiangular lines at angle alpha = 1/sqrt(5) with N = 2d - 3 and even d >= 4 forcing 4 | a_3. Backed by 50 choice-free Init-only Lean 4.36.0 theorems for the supporting arithmetic and algebraic identities and an AST-audited zero-float Python verifier (69,670 exact assertions, 7/7 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-3KAT2P2BNP8J0AWR v1 [Mathematics] 13 Dec 2026

Congruence Classes of Characteristic Polynomials of
Complex Seidel Matrices and an Infinite Frobenius
Law
Lluı́s Eriksson*
December 2026

Abstract
Greaves and Yatsyna (2019) and Greaves and Phan (2024) established that for sufficiently
large order N , the number of congruence classes modulo 2e of characteristic polynomials of
e−2
e−2
real Seidel matrices (µ2 = {±1}) equals 2( 2 ) for even N and 2( 2 )+1 for odd N (e ≥ 3). We
resolve the analogous all-e congruence-class counting problem for Hermitian complex Seidel
matrices with off-diagonal entries in cyclotomic root groups µp (p an odd prime, notably
Eisenstein µ3 ) and Gaussian µ4 = {±1, ±i}, proving matching exact upper and constructive
lower bounds for every e ≥ 1 and N ≥ N0 (e):
1. Odd primes µp (Theorem 1.1): Over the maximal real subring Op+ = Z[ζp + ζp−1 ]
modulo pe+ = ((1 − ζp )(1 − ζp−1 ))e , for every residue class of N mod p and every N ≥
(p−1)(2e2 −e−3)pe−1 (e ≥ 2), the exact class count saturates the Newton polygon bound
2
2
with zero hidden relations: |CN (µp , pe+ )| = p(e−1) (in particular |CN (µ3 , 3e )| = 3(e−1) ).
2. Gaussian µ4 , even N (Theorem 1.4): For every e ≥ 2 and every sufficiently large
even N , |CN (µ4 , 2e )| = 2(e−2)(e−1) , again saturating the Newton bound.
3. Gaussian µ4 , odd N and an Infinite Frobenius Law (Theorems 1.2 and 1.3):
In sharp contrast to both even N and the linear (e − 3)-bit loss of real odd-N matrices,
the normalized parity bits bj = (cj /2⌊j/2⌋ ) mod 2 of det(IN − zA) depend solely on the
underlying simple graph G of ±i-edges and satisfy an exact infinite nonlinear generatingfunction identity in F2 [[y]]:
y A(y)B(y) = E(y) + P (y) + 1

(mod 2),

proved via Cayley’s Pfaffian minor theorem and a symmetric-difference involution on
matchings. This law locks b4r−1 for every r ≥ 2 (beginning with c7 + 2c4 + 2c5 + c3 c5 ≡ 0
2
(mod 16)), yielding the exact all-e count |CN (µ4 , 2e )| = 2(e−1) −⌊(e−2)/2⌋ for e ≥ 2 and
explaining the Frobenius-induced non-power-of-2 count |C9 (µ4 , 16)| = 192 = 3 · 26 in the
transition regime N ≥ 2e − 1.
As applications, our path-toggle and Cassini path-union constructions establish minimal-degree
k-th power-sum realizability for all k ≥ 3 across µp and even-N µ4 (including unconditional
all-odd-k sharpness of the universal even-N Gaussian trace bound v2 (tr(Ak ) − N k ) ≥ ⌈k/2⌉),
and the degree-7 Frobenius law forces 4 | a3 —eliminating the entire parity class a3 ≡ 2 (mod 4)
(asymptotically √
half of Newton-admissible candidate spectra)—for µ4 complex equiangular lines
at angle α = 1/ 5 with N = 2d − 3 in every even dimension d ≥ 4. The auxiliary arithmetic
and algebraic core (all closed-form exponent sums, Cassini’s F2 [[x]] identity for all n ∈ N,
finite-N Frobenius bit-pattern counts, toggle-gadget valuations, and the parity-elimination
algebra of Theorem 6.3) is formally verified in standalone choice-free Lean 4.36.0 (50 theorems,
0 sorryAx, 0 Classical.choice), while Theorems 1.1–1.4 are proved in full in the text and
cross-checked by an AST-audited zero-float Python verifier (including 100% constructive
bijections onto all 19,683 mod-81 µ3 classes, 4,096 mod-32 even-µ4 classes, and 32,768 mod-32
odd-µ4 classes).
*
Independent researcher, Eriksson Lab. Companion code, exact zero-float certificates, and standalone Lean 4.36.0
formalization are publicly archived at https://github.com/lluiseriksson/complex-seidel-congruence-class
es.

1


Table 1: Exact congruence-class counts |CN (µq , pe )| for sufficiently large N ≥ N0 (e) across real,
Gaussian, and odd-prime cyclotomic Seidel matrices.
Family

Order N

Real µ2 [4, 2]

Even

Real µ2 [4, 2]
Odd prime µp (Thm. 1.1)
Gaussian µ4 (Thm. 1.4)
Gaussian µ4 (Thm. 1.3)

1

Odd
All N
Even
Odd

Ring / Ideal

Newton Bound
e−2
2

2( )
e−1
2( 2 )

Z/2e Z
e

Z/2 Z
Op+ /pe+
Z/2e Z
Z/2e Z

2

p(e−1)
2(e−2)(e−1)
2
2(e−1)

Exact Count |CN |
e−2
2

2( ) (e ≥ 2)
e−2
2( 2 )+1 (e ≥ 3)

Deficit
0

e−3
2
p(e−1) (e ≥ 1)
0
2(e−2)(e−1) (e ≥ 2)
0
(e−1)2 −⌊(e−2)/2⌋
2
(e ≥ 2) ⌊ e−2
⌋
2

Introduction

Let µq = {ζqr : 0 ≤ r < q} denote the group of q-th roots of unity. A Hermitian µq -Seidel matrix
of order N (in the shifted all-ones convention) is an N × N Hermitian matrix A = (Auv ) with
Auu = 1 for all u and Auv ∈ µq for all u ̸= v; equivalently, S = A − IN has zero diagonal and
off-diagonal entries in µq , as arises directly from Gram matrices G = IN + αS of equiangular
line systems in Rd or Cd [1, 3, 5]. Denote the set of all order-N Hermitian µq -Seidel matrices by
SN (µq ) and write the reciprocal characteristic polynomial of A ∈ SN (µq ) as
RA (z) := det(IN − zA) =

N
X

cj (A) z j = z N χA (z −1 ),

j=0

where χA (x) = det(xIN − A). Because A is Hermitian with entries in Z[ζq ], every cj (A) lies in the
maximal totally real cyclotomic subring Oq+ := Z[ζq + ζq−1 ] (in particular, O2+P
= O3+ = O4+ = Z),
2
with c0 (A) = 1, c1 (A) = −N , and c2 (A) = 0 (since tr(A) = N and tr(A ) = u,v |Auv |2 = N 2 ).
Note that shifting S = A − IN induces an automorphism x 7→ x + 1 of Oq+ [x]/I[x] for any ideal I,
so the number of congruence classes of χA (x), χS (x), and RA (z) modulo I are identical.
For real Seidel matrices (q = 2), Greaves and Yatsyna [4] discovered that χA (x) mod 2e Z[x]
lies in a remarkably thin subset of polynomials, proved exact upper bounds on the number of
congruence classes |CN (µ2 , 2e )|, and conjectured that for all sufficiently large N the bounds are
sharp:
( e−2
2( 2 ) ,
N even, e ≥ 2,
e
|CN (µ2 , 2 )| =
e−2
+1
(
)
2 2
, N odd, e ≥ 3.
Greaves and Phan [2] subsequently confirmed this conjecture for all e ≥ 1 via a walk-polynomial

lifting construction. In the real case the naive 2-adic Newton bound gives e−2
bits for even
2

e−1
N (zero hidden relations) but 2 bits for odd N , meaning real odd-N Seidel matrices incur a
linear (e − 3)-bit deficit caused by 2-adic Hensel factorization around the unique odd eigenvalue.
This motivates a central structural problem for complex equiangular line theory: what is the
exact congruence-class count of χA (x) modulo prime-ideal powers for complex Hermitian Seidel
matrices over µ4 and µp (p an odd prime)? Because 2 ramifies in Z[i] (2 = i(1 − i)2 ) and p totally
ramifies in Z[ζp ] with π+ := (1 − ζp )(1 − ζp−1 ) generating the unique prime ideal p+ of Op+ above p
(so Op+ /p+ ∼
= Fp , and for p = 3, O3+ = Z, p+ = (3)), the p-adic Newton slopes drop from 1 to 1/2,
fundamentally altering both the valuation bounds and the parity structure of higher coefficients.

1.1

Main Results

Our main theorems, summarized in Table 1 and Figure 1, uncover a sharp trichotomy governed
by ramification and Pfaffian parity.
Theorem 1.1 (Odd-Prime Cyclotomic Congruence Classes). Let p be an odd prime, Op+ =
Z[ζp + ζp−1 ], and p+ = (π+ ) where π+ = (1 − ζp )(1 − ζp−1 ). For every integer e ≥ 1 and every
2


integer N ≥ N0 (p, e) := (p − 1)(2e2 − e − 3)pe−1 (for e ≥ 2; N ≥ 1 for e = 1), regardless of the
residue class of N mod p, the number of congruence classes of χA (x) mod pe+ Op+ [x] as A ranges
over SN (µp ) is
2
|CN (µp , pe+ )| = p(e−1) .
In particular, for Eisenstein Seidel matrices (µ3 = {1, ω, ω 2 }), we have |CN (µ3 , 3e )| = 3(e−1)
(1, 3, 81, 19,683, . . . ) for every e ≥ 1 and every N ≥ 2(2e2 − e − 3)3e−1 .

2

Theorem 1.2 (Infinite Frobenius Congruence Law for Odd-Order
Gaussian Seidel Matrices). Let
P
j . Define b = b = 1, b = 0,
N ≥ 1 be odd and A ∈ SN (µ4 ), with RA (z) = 1 − N z + N
c
z
0
1
2
j
j=3
⌊j/2⌋
bj := (cj /2
) mod 2 ∈ F2 for 3 ≤ j ≤ N , and bj := 0 for j > N . Write
X
X
P (x) :=
b2m+1 xm = A(x2 ) + xB(x2 ),
E(y) :=
b2m y m in F2 [[y]],
m≥0

where A(y) =

P

s≥0 b4s+1 y

m≥2
s and B(y) =

t
t≥0 b4t+3 y . Then:

P

(a) Graph invariance: The entire binary vector (b3 , b4 , . . . , bN ) depends exclusively on the
underlying simple graph G of off-diagonal ±i-entries of A (independent of all ±i-orientations
and all −1-entries), with P (t2 ) = det(IN + tG) (mod 2).
(b) Universal Frobenius identity: In F2 [[y]],
y A(y) B(y) = E(y) + P (y) + 1

(mod 2),

(1)

(mod 2).

(2)

equivalently, for every integer r ≥ 1,
r−1
X

b4s+1 b4(r−1−s)+3 ≡ b2r + b2r+1

s=0

In particular, r = 2 yields the universal degree-7 quadratic congruence
b7 ≡ b4 + (1 + b3 )b5

(mod 2) ⇐⇒ c7 + 2c4 + 2c5 + c3 c5 ≡ 0

(mod 16),

and r = 3 yields b11 ≡ b6 + b7 + b5 b7 + b3 b9 ≡ b4 + b4 b5 + b6 + b3 b9 (mod 2).
Theorem 1.2 immediately explains a striking finite-N transition phenomenon: whenever
4r − 1 > N , the boundary condition bj = 0 (j > N ) converts (2) into an extra algebraic
constraint on the lower even bits b2r . At e = 4 (mod 16), r = 3 forces b6 = b4 (1 + b5 ) when
N = 7 (leaving 8/32 bit patterns and |C7 (µ4 , 16)| = 128) and b6 = b4 (1 + b5 ) + b3 b9 when
N = 9, locking b6 if and only if b3 = 0 and yielding the Frobenius-induced intermediate count
|C9 (µ4 , 16)| = 12 · 16 = 192 = 3 · 26 (Corollary 4.1). Once N ≥ 11, b11 enters the polynomial,
unlocking b6 to 256 = 28 classes for every odd N ≥ 11.
Theorem 1.3 (Gaussian µ4 Congruence Classes, Odd N ). For every e ≥ 1 and every odd
N ≥ N0odd (e) (explicitly N0odd (e) = O(e2 2e ) as in Proposition 5.3), the exact number of congruence
classes of χA (x) mod 2e Z[x] over SN (µ4 ) is
(
1,
e = 1,
e
|CN (µ4 , 2 )| =
2 −⌊(e−2)/2⌋
(e−1)
2
, e ≥ 2.
Theorem 1.4 (Gaussian µ4 Congruence Classes, Even N ). For every e ≥ 1 and every even
N ≥ N0even (e) (in both residue classes N ≡ 0, 2 (mod 4)), the exact number of congruence classes
of χA (x) mod 2e Z[x] over SN (µ4 ) is
(
1,
e = 1,
|CN (µ4 , 2e )| =
(e−2)(e−1)
2
, e ≥ 2.
3


(b) Finite-N Transition of |N(μ4, 16)| (odd N)

(a) Exact Congruence Exponent logp |N(μq, 𝔭e)|
60

Exponent logp |N|

50

Exact congruence classes mod 16

Frobenius deficit ⌊(e − 2)/2⌋
Odd prime μp (all N): (e − 1)2
Gaussian μ4 (odd N): (e − 1)2 − ⌊(e − 2)/2⌋
Gaussian μ4 (even N): (e − 2)(e − 1)
Real μ2 (odd N, GYP): ( e 2 2 ) + 1
Real μ2 (even N, GYP): ( e 2 2 )
−

−

40
30

Deficit = 3 bits
(b7, b11, b15 locked)

20
10
0
1

2

3

4

5

6

Modulus exponent e

7

8

400

Non-power-of-2 anomaly:
b11 = 0 locks b6 iff b3 = 0
(12/32 bit patterns -> 192)
Frobenius ceiling = 256 (2^8)

300

256

256

256

11

13

15

192
(3 x 64)

200
128

100
0

9

Newton ceiling = 512 (2^9)

500

3

3

31

5

7

9

Matrix order N (odd)

Figure 1: (a) Exact congruence exponent logp |CN (µq , pe )| versus modulus exponent e across real µ2
(Greaves–Yatsyna–Phan), Gaussian µ4 even/odd N , and odd-prime µp , highlighting the Frobenius
deficit ⌊(e − 2)/2⌋ for odd-N Gaussian matrices. (b) Finite-N phase transition of |CN (µ4 , 16)|
across odd N = 3, . . . , 15, displaying the non-power-of-2 anomaly |C9 (µ4 , 16)| = 192 = 3 · 26 forced
by setting b11 = 0 in the r = 3 Frobenius law.
Our constructions yield two direct spectral applications developed in Section 6: (i) minimaldegree k-th power-sum perturbation realizability for all k ≥ 3 across µp and even-N µ4 , together
with unconditional all-odd-k sharpness of the universal even-N Gaussian bound v2 (tr(Ak ) − N k ) ≥
⌈k/2⌉ (Theorem 6.1), and (ii) an exact closed-form proof that the degree-7 Frobenius law forces
4 | a3 —eliminating the entire residue class a3 ≡ 2 (mod 4) (asymptotically √
half of all Newtonadmissible candidate spectra)—for µ4 complex equiangular lines at angle α = 1/ 5 with N = 2d−3
in every even dimension d = 2t ≥ 4 (Theorem 6.3).

2

Self-Contained Foundations: SMW Decomposition and Newton
Bounds

To keep the exposition completely self-contained, we prove the unified Sherman–Morrison–
Woodbury (SMW) factorization, the disjoint-union composition law, and the exact p-adic Newton
valuation bounds for SN (µq ) directly from first principles.
Let A ∈ SN (µq ) (q = 4 or q = p an odd prime). Write π := 1 − ζq (so π = 1 − i for q = 4 and
π = 1 − ζp for q = p) and set
e := JN − A = πB,
B
where JN = 11T is the all-ones matrix and B ∈ Z[ζq ]N ×N has zero diagonal (since Auu = 1 and
e is Hermitian.
(1 − ζqr )/(1 − ζq ) = 1 + ζq + · · · + ζqr−1 ∈ Z[ζq ]). Because A is Hermitian, B
Lemma 2.1
(Unified SMW Decomposition and Disjoint-Union Law). Define QA (z) := det(IN +
e = 1 + PN qj z j ∈ O+ [z] and the walk generating series
z B)
q
j=2
∞
 X
e −1 1 =
WA (z) := z N − 1T (IN + z B)
(−1)r−1 ur z r+1 ∈ z 2 Oq+ [[z]],

e r 1.
ur := 1T B

r=1

Then:

(i) RA (z) = det(IN − zA) = QA (z) 1 − N z + WA (z) , with q1 = 0 and q2 = −u1 .

4


e=B
e1 ⊕ · · · ⊕ B
es ⊕ 0t is a block-diagonal direct sum of Hermitian blocks Br of sizes nr
(ii) IfPB
s
( r=1 nr + t = N ), then
!
!
s
s
Y
X
RA (z) =
QBr (z)
1 − Nz +
WBr (z) .
(3)
r=1

r=1

e − z11T , the matrix determinant lemma gives
Proof. Since IN − zA = (IN + z B)


e 1 − z1T (IN + z B)
e −1 1 = QA (z) 1 − N z + WA (z) .
RA (z) = det(IN + z B)
e is Hermitian with zero diagonal, q1 = tr(B)
e = 0, ur = 1T B
e r 1 = ur ∈ Oq+ , and
Because B
Q
e = s QBr (z) and 1T (IN + z B)
e −1 1 = t +
0 = c2 (A) = q2 + u1 . For (ii), det(IN + z B)
r=1
Ps
P
T
e −1
nr yields (3).
r=1 1nr (Inr + z Br ) 1nr ; substituting t = N −
Lemma 2.2 (Tree Orientation Invariance). Let T be a tree with edges weighted in µq \ {1}.
eT )
Reversing the orientation of any edge of T (replacing Auv = ζ by ζ̄) leaves QT (z) = det(I + z B
completely unchanged.
Proof. Because T has no cycles, every permutation with nonzero weight in the Leibniz expansion
eT ) decomposes into fixed points and disjoint transpositions on edges {u, v} of T . Each
of det(I + z B
euv B
evu z 2 = −|1−Auv |2 z 2 , which is invariant under Auv 7→ Auv .
edge {u, v} contributes only −B
Proposition 2.3 (Newton Polygon Valuation Bounds). Let A ∈ SN (µq ) and RA (z) = 1 − N z +
PN
j
j=3 cj z .
(a) Odd prime q = p: For every N ≥ 1 and j ≥ 1, vp+ (qj ) ≥ ⌈j/2⌉, vp+ (ur ) ≥ ⌈r/2⌉
(vp+ (u1 ) ≥ 1), and vp+ (cj ) ≥ ⌈(j − 1)/2⌉. Consequently,

P2e−1
2
e−⌈(j−1)/2⌉
e
j=3
|CN (µp , p+ )| ≤ p
= p(e−1) .
(b) Gaussian q = 4: For every N ≥ 1, v2 (qj ) ≥ ⌈j/2⌉ and v2 (ur ) ≥ ⌈(r + 1)/2⌉. Consequently:
P2e−2

 If N is even, v2 (cj ) ≥ ⌈j/2⌉ for all j ≥ 1, giving |CN (µ4 , 2e )| ≤ 2
2(e−2)(e−1) (e ≥ 2).

j=3

(e−⌈j/2⌉)

=

 If N is odd, v2 (cj ) ≥ ⌊j/2⌋ = ⌈(j − 1)/2⌉ for all j ≥ 1, giving the naive Newton upper

bound 2

P2e−1
j=3

(e−⌊j/2⌋)

2

= 2(e−1) .

e = πB has entries in πZ[ζq ], every j × j principal minor of B
e lies in π j Z[ζq ], and
Proof. Because B
r
T
r
r
+
2
every walk sum ur = π 1 B 1 lies in π Z[ζq ]. Since qj , ur ∈ Oq and (π) = (π+ ) in Z[ζq ] (with
π+ = 2 for q = 4), membership in π m Z[ζq ]∩Oq+ implies vp+ (·) ≥ ⌈m/2⌉. This yields vp+ (qj ) ≥ ⌈j/2⌉
P
P
and vp+ (ur ) ≥ ⌈r/2⌉. For q = p, u1 = u<v ((1 − Auv ) + (1 − Auv )) = u<v |1 − Auv |2 ∈ π+ Op+ ,
so vp+ (u1 ) ≥ 1.
For q = 4, reducing B = (JN − A)/(1 − i) modulo π = 1 − i produces a symmetric zero-diagonal
×N
matrix G ∈ FN
whose 1-entries mark the ±i-edges of A. In 1T Gr 1 mod 2, pairing each r-walk
2
with its reversal cancels all non-palindromic walks; odd-length palindromic walks
P do not exist (zero
diagonal), and even-length palindromic walks of length r = 2k contribute v (Gk 1)2v ≡ 1T Gk 1
(mod 2), which vanishes by induction on v2 (r). Hence π | 1T B r 1 for all r ≥ 1, upgrading π r | ur
to π r+1 | ur and v2 (ur ) ≥ ⌈(r + 1)/2⌉.
P
r−1 u q
Expanding cj = qj − N qj−1 + j−1
r j−1−r from Lemma 2.1(i):
r=1 (−1)
 For q = p: vp+ (qj ) ≥ ⌈j/2⌉, vp+ (N qj−1 ) ≥ ⌈(j −1)/2⌉, vp+ (u1 qj−2 ) ≥ 1+⌈(j −2)/2⌉ = ⌈j/2⌉,
and for r ≥ 2, vp+ (ur qj−1−r ) ≥ ⌈r/2⌉ + ⌈(j − 1 − r)/2⌉ ≥ ⌈(j − 1)/2⌉.

5


 For q = 4: v2 (ur qj−1−r ) ≥ ⌈(r + 1)/2⌉ + ⌈(j − 1 − r)/2⌉ ≥ ⌈j/2⌉. When N is even,
v2 (N qj−1 ) ≥ 1 + ⌈(j − 1)/2⌉ ≥ ⌈j/2⌉; when N is odd, v2 (N qj−1 ) ≥ ⌊j/2⌋.
Since Op+ /p+ ∼
= Fp , each cj mod pe+ with vp+ (cj ) ≥ vj takes at most pmax(0,e−vj ) values; induction
P
2
on e (formalized in CongruenceExponents.lean) gives 2e−1
j=3 (e − ⌈(j − 1)/2⌉) = (e − 1) and
P2e−2
j=3 (e − ⌈j/2⌉) = (e − 2)(e − 1).

3

Proof of Theorem 1.1: All Odd Primes µp
2

To prove surjectivity onto all p(e−1) Newton-permitted congruence classes modulo pe+ for every
odd prime p, we combine the 4-orientation end-edge toggle gadget with a Chebyshev Z-basis of
Op+ .
Lemma 3.1 (Cyclotomic Power Cancellation). Let p be a prime (p = 2 or odd), let R = Op+ with
maximal ideal p+ = (π+ ) (for p = 2, take R = Z, π+ = 2), and let Q(z) ∈ 1 + π+ z 2 R[z]. Then for
every e ≥ 1,
e−1
Q(z)p
≡ 1 (mod pe+ R[z]).
Proof. Write Q(z) = 1 + π+ g(z) with g(z) ∈ R[z], and set dp := vp+ (p) (d2 = 1, dp = (p − 1)/2 ≥ 1
e−1 
for odd p). For 1 ≤ j ≤ pe−1 with t := vp (j), we have j ≥ pt and vp p j
= e − 1 − t. Therefore
 e−1  
p
j
vp+
π+
= (e − 1 − t)dp + j ≥ (e − 1 − t) + pt ≥ e,
j
because pt ≥ t + 1 for all p ≥ 2, t ≥ 0.
Proof of Theorem 1.1. The upper bound is Proposition 2.3(a); for e = 1 the bound is 1, realized
by JN . Assume e ≥ 2 and let dp := (p − 1)/2 = [Op+ : Z] and α := ζp + ζp−1 = 2 − π+ .
For each length L ∈ {3, 4, . . . , 2e−1} and each index r ∈ {1, 2, . . . , dp }, consider the path PL on
L vertices with edges e0 , e1 , . . . , eL−2 . Define wr,+ := 1−ζpr , wr,− := 1−ζp−r = wr,+ , and abbreviate
w± := w1,± . Fix the alternating interior orientation τ = (+1, −1, +1, −1, . . . ) ∈ {±1}L−3 on edges
(σ ,σ
)
e1 , . . . , eL−3 . For σ0 , σL−2 ∈ {±1}, let PL,r0 L−2 denote the Hermitian µp -block on PL where:
 edge e0 receives weight wr,+ (if σ0 = +1) or wr,− (if σ0 = −1),
 edges e1 , . . . , eL−3 receive weights w± according to τ ,
 edge eL−2 receives weight w+ (if σL−2 = +1) or w− (if σL−2 = −1).

Define the 4-orientation formal difference
(+1,+1)

TL,r := PL,r

(−1,−1)

+ PL,r

(+1,−1)

− PL,r

(−1,+1)

− PL,r

.

For any integer aL,r ∈ {0, 1, . . . , pe−1 − 1}, realize aL,r TL,r physically as the disjoint union of aL,r
(+,+)
(−,−)
(+,−)
(−,+)
copies each of PL,r , PL,r and (pe−1 − aL,r ) copies each of PL,r , PL,r . Each pair (L, r) uses
a constant 2pe−1 copies of PL (2Lpe−1 vertices), so summing over 3 ≤ L ≤ 2e − 1 and 1 ≤ r ≤ dp
uses exactly
2e−1
X
N0 (p, e) =
dp · 2Lpe−1 = (p − 1)(2e2 − e − 3)pe−1
L=3

vertices. For any N ≥ N0 (p, e), pad with N − N0 (p, e) isolated vertices. By Lemma 2.2, all four
orientations of PL,r share the same QPL,r (z) ∈ 1 + π+ z 2 Op+ [z], so Lemma 2.1(ii) and Lemma 3.1
yield
dp
2e−1
XX
RA (z) ≡ 1 − N z +
aL,r WTL,r (z) (mod pe+ Op+ [z]).
L=3 r=1

We now compute WTL,r (z) explicitly:
6


1. For every walk length k < L − 1, no k-walk on PL can traverse both end edges e0 and eL−2 ;
thus every k-walk cancels either in the σ0 -sum or in the σL−2 -sum, giving [z d ]WTL,r (z) = 0
identically over Op+ for all 2 ≤ d < L.
2. For k = L − 1, only the two end-to-end paths 0 → 1 → · · · → L − 1 and its reversal survive.
Observe that
α
α
wr,+ − wr,− = ζp−r − ζpr = Ur−1
(ζp−1 − ζp ) = Ur−1
(w+ − w− ),
2
2
where U0 (α/2) = 1, U1 (α/2) = α, and Uk (α/2) = αUk−1 (α/2) − Uk−2 (α/2) is a monic
polynomial of degree k in α = ζp + ζp−1 over Z. Moreover,
(w+ − w− )2 = (ζp−1 − ζp )2 = ζp−2 (1 − ζp2 )2 = −(1 + ζp )2 ζp−1 π+ = −up π+ ,
where up := 4−π+ ≡ 4 (mod p+ ) is a unit in Op+ /pe+ (since p is odd). The L−3 interior edges
under τ pair into ⌊(L − 3)/2⌋ factors w+ w− = π+ plus either 0 leftover edges (L = 2m + 1)
or 1 edge w+ (L = 2m). Summing the forward and reverse end-to-end paths gives


α
L−1
vL
[z L ]WTL,r (z) = Ur−1
,
· εL up π+
,
vL :=
2
2
where ε2m+1 = 2 and ε2m = −1 (using w+ + w− = π+ in the even case).
Since Op+ = Z[α] has Z-basis {1, α, . . . , αdp −1 } [6] and each Ur−1 (α/2) is monic of degree
r − 1 in α over Z, the set {U0 (α/2), . . . , Udp −1 (α/2)} is a Z-basis of Op+ . Because εL up ∈
e−1 +
(Op+ /pe+ )× , as (aL,1 , . . . , aL,dp ) ranges over {0, 1, . . . , pe−1 − 1}dp (note pe−1 Op+ ⊆ p+
Op and
P
dp
vL
e−1
e
+
L
vL ≥ 1, so p π+ ∈ p+ Op ), the leading term r=1 aL,r [z ]WTL,r (z) sweeps over every residue
class of pv+L /pe+ . Since [z d ]WTL,r (z) = 0 for d < L and vp+ ([z d ]WTL,r (z)) ≥ vd for d > L
(Proposition 2.3(a)), choosing (aL,r ) sequentially for L = 3, 4, . . . , 2e − 1 solves a unitriangular
2
system over Op+ /pe+ and realizes all p(e−1) Newton-permitted polynomials.

4

Proof of Theorem 1.2: The Infinite Frobenius Law

We now prove the central structural discovery of this paper: for odd-order Gaussian µ4 Seidel
matrices, the normalized parity bits of RA (z) obey an exact infinite Frobenius generating-function
identity over F2 [[y]].
e = JN − A = (1 − i)B. Let
Proof of Theorem 1.2. Let N be odd and A ∈ SN (µ4 ), with B
N
×N
G ∈ {0, 1}
be the symmetric zero-diagonal integer adjacency matrix of the underlying simple
graph of ±i-edges of A (soPGuv = 1 iff Auv ∈ {±i}, and Guv = 0 iff Auv ∈ {±1} or u = v). Write
j
DG (t) := det(IN + tG) = N
j=0 dj (G)t ∈ Z[t] and define the cofactor-sum polynomial
FG (t) := DG (t) 1T (IN + tG)−1 1 = 1T adj(IN + tG) 1 ∈ Z[t].
We proceed in three completely self-contained steps.
Step 1: Graph invariance and SMW reduction to FG,odd (t)/2. Recall from Lemma 2.1(i)
and Proposition 2.3(b) that RA (z) = QA (z)(1 − N z + WA (z)) with q0 = 1, q1 = 0, 2⌈j/2⌉ | qj , and
2⌈(r+1)/2⌉ | ur . Write
q̂2m :=

q2m
,
2m

q̃2m+1 :=

q2m+1
,
2m+1

û2k−1 :=

u2k−1
∈ Z.
2k

We first verify that q̂2m , q̃2m+1 , and û2k−1 modulo 2 depend only on G:

7


euv = 2 ∈ (1 − i)2 Z[i], whereas every ±i-edge
 Even minors q̂2m mod 2: Every −1-edge has B
euv ∈ {1 − i, 1 + i}. In any 2m × 2m principal minor det(B[S]),
e
has B
any permutation σ using
m+1
−1
at least one −1-edge contributes 0 (mod 2
): if σ = σ is a fixed-point-free involution
(product of m disjoint transpositions), each −1-edge transposition contributes −|2|2 = −4
instead of −|1 − i|2 = −2, so 2m+1 | wt(σ) directly; if σ ̸= σ −1 , then wt(σ) ∈ 2(1 − i)2m−1 Z[i],
so wt(σ) + wt(σ −1 ) = 2 Re(wt(σ)) ∈ 2m+1 Z. Thus
X
X
q2m
Pf(G[S]) =: pm (G) (mod 2),
det(G[S]) ≡
q̂2m = m ≡
2
|S|=2m

|S|=2m

since det(G[S]) ≡ Pf(G[S])2 ≡ Pf(G[S]) (mod 2) over F2 , where Pf(G[S]) mod 2 is the
number of perfect
matchings of G[S] modulo 2. Note also that d2m (G) ≡ pm (G) (mod 2),
P
so DG (t) ≡ m≥0 pm (G)t2m = P (t2 ) (mod 2).
e
with |S| = 2m + 1, every derangement σ on S has
 Odd minors q̃2m+1 mod 2: In det(B[S])
−1
an odd cycle, hence σ ̸= σ . Pair each σ with σ −1 . If σ uses any −1-edge (weight 2),
wt(σ) ∈ 2(1 − i)2m Z[i] = 2m+1 Z[i], so wt(σ) + wt(σ −1 ) = 2 Re(wt(σ)) ∈ 2m+2 Z, contributing
0 (mod 2) to q̃2m+1 . If σ uses only ±i-edges, wt(σ) ∈ (1−i)2m+1 Z[i] is of the form 2m (±1±i),
so wt(σ) + wt(σ −1 ) = 2 Re(wt(σ)) = ±2m+1 ≡ 2m+1 (mod 2m+2 ), independent
of signs
P
and orientations! Because the same pairing {σ, σ −1 } in d2m+1 (G) = |S|=2m+1 det(G[S])
contributes ±2 per pair, 2 | d2m+1 (G) and
d2m+1 (G)
2

q̃2m+1 ≡

(mod 2).

 Odd-length walks û2k−1 mod 2: Every (2k − 1)-walk w in KN has odd length and zerodiagonal steps, so w =
̸ wrev . Pairing w with wrev : any walk using a −1-edge has wt(w) ∈
2(1 − i)2k−2 Z[i] = 2k Z[i], so 2 Re(wt(w)) ∈ 2k+1 Z (0 (mod 2) in û2k−1 ). Every (2k − 1)-walk
using only ±i-edges has wt(w) = 2k−1 (±1 ± i), so 2 Re(wt(w)) = ±2k ≡ 2k (mod 2k+1 ),
independent of all ±i-orientations! Hence

û2k−1 ≡

1T G2k−1 1
2

(mod 2).

Now extract bj = (cj /2⌊j/2⌋ ) mod 2 from cj = qj − N qj−1 +
(mod 2)):

Pj−1

r−1 u q
r j−1−r (with N ≡ 1
r=1 (−1)

 For odd j = 2m + 1 (m ≥ 1): v2 (q2m+1 ) ≥ m + 1 and v2 (ur q2m−r ) ≥ ⌈(r + 1)/2⌉ + ⌈(2m −
r)/2⌉ ≥ m + 1 for every 1 ≤ r ≤ 2m. Only −N q2m survives modulo 2m+1 , yielding

b2m+1 ≡ q̂2m ≡ pm (G)

(mod 2).

 For even j = 2m (m ≥ 2): v2 (u2k q2m−1−2k ) ≥ (k + 1) + (m − k) = m + 1 vanishes modulo
2m+1 . The surviving terms modulo 2m+1 are q2m , −N q2m−1 , and u2k−1 q2m−2k (1 ≤ k ≤ m),
yielding
m
X
b2m ≡ q̂2m + q̃2m−1 +
û2k−1 q̂2m−2k (mod 2).
k=1

This immediately proves part (a) (graph invariance of (b3 , . . . , bN ) and P (t2 ) ≡ DG (t) (mod 2)).
Moreover, summing the formula for b2m + b2m+1 (recalling b2m+1 ≡ q̂2m cancels q̂2m , and b2 + b3 =
b3 = û1 at m = 1) over m ≥ 1 gives in F2 [[y]]:
E(y) + P (y) + 1 =

∞
X

(b2m + b2m+1 )y m

m=1

≡y

∞
X
d2m+1 (G)
m=1

2

y m + P (y)

∞
X
1T G2k−1 1
k=1

8

2

(4)

!
y k−1

(mod 2).


e odd (t2 ) and 1T (IN + tG)−1 1 = Weven (t2 ) −
On the other hand, write DG (t) = Deven (t2 ) + 2tD
P
d2m+1 (G) m
1T G2k−1 1 k−1
codd (t2 ), where D
e odd (y) =
codd (y) = P
2tW
(noting
y and W
y
m≥1
k≥1
2
2
d1 (G) = 0). Expanding the product


e odd (t2 ) Weven (t2 ) − 2tW
codd (t2 )
FG (t) = Deven (t2 ) + 2tD
isolates the odd-degree part explicitly as
FG,odd (t)
e odd (t2 ) Weven (t2 ) − Deven (t2 ) W
codd (t2 ).
=D
2t
P
As shown in Proposition 2.3, 2 | 1T Gr 1 for all r ≥ 1, so Weven (t2 ) = N + k≥1 (1T G2k 1)t2k ≡
e odd (t2 ) +
N ≡ 1 (mod 2), while Deven (t2 ) ≡ P (t2 ) (mod 2). Reducing modulo 2 therefore yields D
codd (t2 ), matching (4) at y = t2 :
P (t2 )W
FG,odd (t)
E(t2 ) + P (t2 ) + 1
≡
2
t
2t

(mod 2).

(5)

Step 2: Diagonal elimination and Cayley’s Pfaffian minor identity. Because IN + tG is
symmetric, adj(IN + tG) is symmetric, so
X

FG (t) = tr adj(IN + tG) + 2
adj(IN + tG)ij .
1≤i<j≤N


d
By Jacobi’s identity dt
DG (t) = tr adj(IN + tG)G and tr adj(IN + tG)(IN + tG) = N DG (t), the
′ (t). Its [t2m+1 ]-coefficient is (N − (2m +
diagonal trace equals tr(adj(IN + tG)) = N DG (t) − tDG
1))d2m+1 (G), which is divisible by 4 because N is odd (so N − (2m + 1) is even) and 2 | d2m+1 (G)!
Therefore the diagonal sum vanishes in FG,odd (t)/2 (mod 2), leaving
hF

G,odd (t)

2t

i

≡
2m

t

X

h

adj(IN + tG)ij

1≤i<j≤N

i
t2m+1

(mod 2).


Expanding the cofactor adj(IN +tG)ij = (−1)i+j det (IN +tG)(j,i) over F2 [t] by selecting diagonal
1-entries outside a subset S ⊆ [N ] \ {i, j} of size 2m gives
h
i
X

adj(IN + tG)ij 2m+1 ≡
det G[S ∪ {i}, S ∪ {j}] (mod 2).
t

S⊆[N ]\{i,j}
|S|=2m

Let T := S ∪ {i, j} (|T | = 2m + 2 even) and H := G[T ]. Over any commutative ring (and hence
e with H
e ≡ H (mod 2)), Cayley’s
over F2 by lifting H to an integer skew-symmetric matrix H
e
e · K = Pf(H)I
e
Pfaffian minor identity holds: for any skew-symmetric matrix H of even order, H
2
(i,j)
e
e
e
e
e
e
where Kij = ± Pf(H
), while H · adj(H) = det(H)I = Pf(H) I; cancelling Pf(H) over the
e ij = ± Pf(H)
e Pf(H
e (i,j) ). Reducing
polynomial ring of generic skew-symmetric entries gives adj(H)
modulo 2 yields

det G[S ∪ {i}, S ∪ {j}] ≡ Pf(G[T ]) Pf(G[S]) (mod 2).
Summing over all unordered pairs {i, j} and S ⊆ [N ] \ {i, j} with |S| = 2m, we obtain
hF
i
X
X
G,odd (t)
≡
Ψ
(G)
:=
Pf(G[T
])
Pf(G[S]) (mod 2).
m
2t
t2m
|T |=2m+2

(6)

S⊂T
|S|=2m

Step 3: Symmetric-difference
matching involution. Recall that [y m ](A(y)B(y)) =
P
[x2m ](P (x)P ′ (x)) =
a+b=2m+1, b odd pa (G)pb (G) (mod 2). We show that Ψm (G) equals this
same sum modulo 2 via a direct involution on pairs of matchings of G:
9


 On the left-hand side, Ψm (G) mod 2 counts ordered pairs (M, M ′ ) of matchings of G with
|M | = m + 1, |M ′ | = m, and V (M ′ ) ⊂ V (M ) (so V (M ) \ V (M ′ ) = {i, j} consists of two
vertices). Consider the symmetric difference M △M ′ . Every vertex of V (M ′ ) has degree 1
in M and 1 in M ′ (hence degree 0 or 2 in M △M ′ ), while i, j have degree 1 in M and 0
in M ′ . Therefore M △M ′ consists of exactly one alternating path P of odd length 2k + 1
(k + 1 edges in M , k edges in M ′ ) connecting i and j, plus zero or more alternating even
cycles, while M ∩ M ′ consists of m − k vertex-disjoint shared edges. If M △M ′ contains any
even cycle, swapping M ↔ M ′ on the lexicographically first even cycle is a fixed-point-free
involution preserving |M | = m + 1, |M ′ | = m, and V (M ′ ) ⊂ V (M ). Thus Ψm (G) mod 2
equals the parity of the set Um (G) of configurations consisting of one simple odd-length path
P (length 2k + 1 ≥ 1) together with m − k vertex-disjoint edges outside V (P ).
P
 On the right-hand side, a+b=2m+1, b odd pa (G)pb (G) mod 2 counts ordered pairs (M1 , M2 )
of matchings of G with |M1 | + |M2 | = 2m + 1 and |M2 | odd. Consider M1 △M2 , whose
connected components are alternating even cycles, alternating even-length paths, and
alternating odd-length paths:

1. If M1 △M2 has any even cycle or even-length path, swapping M1 ↔ M2 on the
lexicographically first such component preserves both |M1 | and |M2 |, giving a fixedpoint-free involution.
2. Among remaining pairs (only s odd-length alternating paths plus shared edges M1 ∩M2 ),
since |M1 | + |M2 | = 2m + 1 is odd and each shared edge contributes 2, the number s of
odd-length paths must be odd (s ≥ 1). If s ≥ 3, simultaneously swapping M1 ↔ M2
along the lexicographically first two odd-length paths P1 , P2 changes |M2 | by 0 or
±2, preserving both |M1 | + |M2 | = 2m + 1 and the odd parity of |M2 |, giving a
fixed-point-free involution.
3. The sole survivors have s = 1: a single odd-length path P of length 2k + 1 plus m − k
vertex-disjoint shared edges M1 ∩ M2 . For each configuration in Um (G), there are two
ways to alternate the edges of P between M1 and M2 , yielding |M2 | = (m − k) + k = m
or |M2 | = (m − k) + k + 1 = m + 1; exactly one of these two has odd |M2 |!
Hence both Ψm (G) and [y m ](A(y)B(y)) equal |Um (G)| mod 2 for every m ≥ 0. Combining (5)
and (6) yields yA(y)B(y) = E(y) + P (y) + 1 (mod 2), completing the proof.
Corollary 4.1 (Finite-N Transition and Intermediate Count 192 at Modulus 16). For odd order
N and modulus 24 = 16, let b = (b3 , b4 , b5 , b6 , b7 ) ∈ F52 .
(i) At N = 7, setting b9 = b11 = 0 in (2) (r = 2, 3) forces both b7 = b4 + (1 + b3 )b5 and b6 =
b4 (1 + b5 ), leaving at most 8 of 32 parity patterns and giving |C7 (µ4 , 16)| ≤ 16 · 8 = 128 = 27 ,
with equality attained.
(ii) At N = 9, setting b11 = 0 in (2) (r = 3) forces b6 = b4 (1 + b5 ) + b3 b9 , which locks
b6 = b4 (1 + b5 ) whenever b3 = 0 (4 patterns) while leaving b6 ∈ {0, 1} free whenever b3 = 1
(8 patterns), leaving at most 12 of 32 parity patterns and yielding the Frobenius-induced
non-power-of-2 count
|C9 (µ4 , 16)| = 16 · 12 = 192 = 3 · 26 .
(iii) For every odd N ≥ 11, |CN (µ4 , 16)| = 256 = 28 .
Proof. From (2) at r = 2 and r = 3, b7 = b4 + (1 + b3 )b5 and b11 = b6 + b7 (1 + b5 ) + b3 b9 =
b6 +b4 (1+b5 )+b3 b9 (using (1+b5 )2 = 1+b5 and b5 (1+b5 ) = 0 in F2 ). Setting b9 = b11 = 0 (N = 7)
or b11 = 0 (N = 9) proves the upper bounds 128, 192, and 256 (N ≥ 11) purely algebraically.
For exact attainment across all odd N ≥ 11, observe the periodic padding monotonicity from
e 7→ B
e ⊕ 016 , shifting N 7→ N + 16) gives
Lemma 2.1(ii): adjoining 16 isolated vertices (B

RA⊕016 (z) = QA (z) 1 − (N + 16)z + WA (z) ≡ RA (z) (mod 16Z[z]),
10


so |CN +16 (µ4 , 16)| ≥ |CN (µ4 , 16)| for every N ≥ 1. Our zero-float verifier (Section 7) constructs
explicit realizing matrices attaining all 128 classes at N = 7, all 192 classes at N = 9, and all
256 classes at each of the eight odd orders N ∈ {11, 13, 15, 17, 19, 21, 23, 25} (a complete residue
period modulo 16). Periodic padding N 7→ N + 16 therefore proves |CN (µ4 , 16)| = 256 for every
odd N ≥ 11.

5

Proofs of Theorems 1.3 and 1.4: Gaussian µ4 All-e Bijections

We prove matching all-e upper and lower bounds for Gaussian µ4 Seidel matrices (both odd
and even N ) in two cleanly decoupled stages: Stage 1 (Cassini path-unions realizing the entire
admissible mod-2 base layer) and Stage 2 (additive Q ≡ 1 (mod 2e ) single-edge and end-edge
path-toggle gadgets realizing every higher bit independently).

5.1

Stage 1: Cassini Path-Unions for the Base Layer
(+)

For any n ≥ 0, let Pn be the path on n vertices with all n − 1 edges weighted by w+ = 1 − i (so
e (+) ) along the last vertex, QPn (z) obeys the Chebyshev
Aj,j+1 = i). By expanding det(In + z B
Pn
recurrence
Q
=
Q
=
1,
Q
(z)
=
QPn−1 (z) − 2z 2 QPn−2 (z). Setting Fn (x) := PPn (x) =
P
P
P
n
0
1 j
P
2j
j
j≥0 [z ]QPn (z)/2 x ∈ F2 [x], we obtain the Fibonacci polynomial recurrence over F2 [x]:
F0 (x) = 1,

F1 (x) = 1,

Fn+2 (x) = Fn+1 (x) + xFn (x)

(mod 2).

Lemma 5.1 (Cassini Identity over F2 [x] and Path-Union Generators). For every n ≥ 0,
Fn+2 (x) Fn (x) + Fn+1 (x)2 = xn+1

in F2 [x].

(7)

Consequently, for every e ≥ 2, choose S := 2s ≥ max(2e−1 , 2e) (specifically S = 2e−1 for e ≥ 4,
and S = 8 for e = 2, 3). For every k ≥ 1, the disjoint union of paths
(+)

(+)

(+)

Gk := Pk+1 ⊔ Pk−1 ⊔ (S − 2)Pk
(+)

(where P0

= ∅) satisfies PGk (x) ≡ 1 + xk + O(xk+1 ) (mod xS ) in F2 [[x]].

Proof. We prove (7) by induction on n (formalized choice-free in FrobeniusAlgebra.lean). For
n = 0, F2 F0 + F12 = (1 + x) · 1 + 1 = x. For n + 1,
2
Fn+3 Fn+1 + Fn+2
= (Fn+2 + xFn+1 )Fn+1 + Fn+2 (Fn+1 + xFn )

2
= x Fn+2 Fn + Fn+1
= x · xn+1 = xn+2 (mod 2).

Since Fk (x) ∈ 1 + xF2 [x] and S = 2s , Frobenius gives Fk (x)S = Fk (xS ) ≡ 1 (mod xS ). Because
PG⊔H (x) = PG (x)PH (x), we obtain
PGk (x) = Fk+1 (x)Fk−1 (x)Fk (x)S−2
≡

5.2

Fk+1 (x)Fk−1 (x)
xk
=
1
+
≡ 1 + xk + O(xk+1 )
Fk (x)2
Fk (x)2

(mod xS ).

Stage 2: Additive Q ≡ 1 (mod 2e ) Walk-Toggle Gadgets

For Gaussian µ4 , the 4-orientation gadget TL has double-toggle factor (w+ − w− )2 = (−2i)2 = −4,
which loses one factor of 2 compared to Eisenstein µ3 ; we recover the exact valuation 2k+1 z 2k+1
at odd degrees via a single-edge toggle with subpath subtraction.
Lemma 5.2 (Gaussian Single-Edge and End-Edge Toggle Gadgets). Let e ≥ 2 and Se := 2e−1 .

11


(1)

(+)

(+1,+1,...,+1)

(−)

(−1,+1,...,+1)

(a) Odd-degree gadget ∆2k+1 (k ≥ 1): Let PL = PL
and PL = PL
(identical except edge e0 is flipped from +i to −i). Define the formal difference
(1)
(−)
(+) 
(−)
(+) 
∆2k+1 := P2k+1 − P2k+1 − P2k − P2k ,

(−)

(+)

realized physically for any multiplicity a ∈ {0, 1, . . . , Se − 1} by taking a copies of P2k+1 , P2k
(+)

(−)

and (Se − a) copies of P2k+1 , P2k . Then:
 Q∆(1) (z) ≡ 1 (mod 2e Z[z]);
2k+1

 [z d ]W∆(1) (z) = 0 identically over Z for all 2 ≤ d ≤ 2k;
2k+1

 [z 2k+1 ]W∆(1) (z) = ±2k+1 (specifically −2k+1 if k ≡ 1, 2 (mod 4) and +2k+1 if k ≡ 0, 3
2k+1

(mod 4));

 for every d > 2k+1, v2 [z d ]W∆(1) (z) ≥ ⌊d/2⌋+1 (in particular, 2j+1 | [z 2j ]W∆(1) (z)
2k+1

2k+1

for every even d = 2j).
(+,τ,+)

+
(b) Even-degree gadget T2r (r ≥ 2): Using the 4-orientation end-edge toggle T2r = P2r
(−,τ,−)
(+,τ,−)
(−,τ,+)
P2r
− P2r
− P2r
with alternating interior τ (realized with 2Se copies of P2r ),
we have QT2r (z) ≡ 1 (mod 2e Z[z]), [z d ]WT2r (z) = 0 for 2 ≤ d < 2r, [z 2r ]WT2r (z) = ±2r+1 ,
and v2 ([z d ]WT2r (z)) ≥ ⌈d/2⌉ + 1 for all d > 2r.
Proof. In both (a) and (b), Q ≡ 1 (mod 2e ) follows immediately from Lemma 2.2 and Lemma 3.1
(p = 2).
For (a), consider any walk w of length r on P2k+1 . If w never traverses edge e0 , it cancels
(−)
(+)
between P2k+1 and P2k+1 (and similarly on P2k ). If w traverses e0 but never reaches vertex 2k (i.e.
never traverses the last edge e2k−1 ), it lies completely inside P2k and cancels identically between
(−)
(+)
(−)
(+)
(P2k+1 − P2k+1 ) and (P2k − P2k ). Thus every walk of length r < 2k vanishes identically, proving
[z d ]W∆(1) = 0 for 2 ≤ d ≤ 2k.
2k+1

At r = 2k, only the two end-to-end walks survive, giving


2k−1
[z 2k+1 ]W∆(1) = (−1)2k−1 · 2 Re (w− − w+ )w+
= −2 Re (2i)(1 − i)2k−1 .
2k+1

Since (1 − i)2 = −2i, we have (2i)(1 − i)2k−1 = (2 + 2i)(−2i)k−1 , whose real part is ±2k (period 4
in k, formalized in GadgetValuations.lean), so [z 2k+1 ]W∆(1)

= ±2k+1 .

2k+1

For general d = r + 1 > 2k + 1, let a walk w of length r traverse edge e0 a times forward
and b times backward, with m = min(a, b) and s = |a − b| ≥ 1 (if s = 0, edge e0 contributes
|1 − i|2m = 2m in both orientations and cancels). Since (1 + i)(1 − i) = 2, the toggled edge e0
contributes


±2m (1 + i)s − (1 − i)s = ±2m · 2i Im (1 + i)s ∈ 2m+⌊s/2⌋+1 iZ,
which has π-adic valuation at least 2m + 2⌊s/2⌋ + 2. The remaining r − 2m − s steps lie in
π r−2m−s Z[i], so the total π-adic valuation of wt∆ (w) is at least
2m + 2⌊s/2⌋ + 2 + (r − 2m − s) = r + 2 + 2⌊s/2⌋ − s ≥ r + 1.
Summing w and wrev takes 2 Re(wt∆ (w)):
 If d = 2j is even (r = 2j − 1), wt∆ (w) ∈ π 2j Z[i] = 2j Z[i], so 2 Re(wt∆ (w)) ∈ 2j+1 Z.
 If d = 2j + 1 is odd (r = 2j), wt∆ (w) ∈ π 2j+1 Z[i] = 2j (1 − i)Z[i], so 2 Re(wt∆ (w)) ∈ 2j+1 Z.

Hence v2 ([z d ]W∆(1) ) ≥ ⌊d/2⌋ + 1 for every d ≥ 2k + 1.
2k+1

For (b), every walk in T2r must traverse both e0 and e2r−2 (each contributing vπ ≥ 2 from
±2i), killing all
at d = 2r, the two end-to-end paths contribute (−1)2r−2 · (−4) · 2 Re (1 −
 d < 2r; r−2
r−1
r−2
i) (1+i)
= −8·2
= −2r+1 . For d = r′ +1 > 2r, both end edges contribute 2i Im((1±i)sj )
′
so the total π-adic valuation is at least r′ + 2, yielding 2 Re(·) ∈ 2⌈(r +1)/2⌉+1 Z = 2⌈d/2⌉+1 Z.
12


5.3

Completing the Proofs of Theorems 1.3 and 1.4

Proof of Theorem 1.3 (Gaussian µ4 , Odd N ). For e = 1 the bound is 1; assume e ≥ 2.
Upper bound: By Proposition 2.3(b), the Newton polygon permits at most (e − 1)2 independent
bits across c3 , . . . , c2e−1 (mod 2e ). By Theorem 1.2(b), for each integer r with 2 ≤ r ≤ ⌊e/2⌋
(giving ⌊(e − 2)/2⌋ constraints corresponding to 4r − 1 ≤ 2e − 1), equation (2) uniquely expresses
b4r−1 as a Boolean polynomial in strictly lower-degree bits (b3 , . . . , b4r−2 ). Each such r removes
one independent bit, giving
2
|CN (µ4 , 2e )| ≤ 2(e−1) −⌊(e−2)/2⌋ .
Lower bound (Stage 1 + Stage 2): For Stage 1, let Ke := {1, 2, . . . , e − 1} ∪ {2m − 1 :
⌊e/2⌋ + 1 ≤ m ≤ e − 1}; note |Ke | = (e − 1) + (e − 1 − ⌊e/2⌋) = (2e − 3) − ⌊(e − 2)/2⌋. For
any target Frobenius-admissible
base bit vector (b3 , b4 , . . . , b2e−1 ) ∈ F2e−3
, define the polynomial
2
P2e−3
k
P (x) = 1 + k=1 pk x ∈ 1 + xF2 [x] by setting:
 pm := b2m+1 for 1 ≤ m ≤ e − 1,
P
 p2m−1 := b2m + b2m+1 + m−1
s=1 p2s p2(m−1−s)+1 for ⌊e/2⌋ + 1 ≤ m ≤ e − 1 (with b2e−1 = pe−1
and p2s := 0 for 2s ≥ e).

By Lemma 5.1, the multiplicative group (1 + xF2 [x])/(x2e−2 ) is generated unitriangularly by
{PGk (x) = 1 + xk + O(xk+1 )}2e−3
k=1 (in fact, since p2s for 2s ≥ e does not affect b3 , . . . , b2e−1 , only
the |Ke | generators {Gk : k ∈ Ke } are required, each included with multiplicity 0 or 1!). By
Theorem 1.2, the resulting Stage-1 block A0 (with Q0 (z), W0 (z)) realizes (b3 , b4 , . . . , b2e−1 ) exactly.
(1)
For Stage 2, add disjoint copies of ∆2k+1 (1 ≤ k ≤ e − 2) and T2r (2 ≤ r ≤ e − 2) to A0 . Since
Qgadget (z) ≡ 1 (mod 2e ), Lemma 2.1(ii) gives
RA0 ⊕G (z) ≡ RA0 (z) + Q0 (z) WG (z)

(mod 2e ).
(1)

Because v2 (q0,j ) ≥ ⌈j/2⌉ and v2 ([z d ]WG ) ≥ ⌊d/2⌋ + 1 for every gadget G ∈ {∆2k+1 , T2r }, every
product term q0,j · [z d ]WG at degree D = j + d satisfies
   


 
j
d
j+d
D
d
v2 (q0,j · [z ]WG ) ≥
+
+1≥
+1=
+ 1,
2
2
2
2
which is strictly greater than the odd-N base valuation ⌊D/2⌋ at every degree D! Thus Stage 2
never alters the Stage-1 base bits (b3 , . . . , b2e−1 ), while the leading terms ±2k+1 z 2k+1 of Q0 W∆(1)
2k+1

and ±2r+1 z 2r of Q0 WT2r form a unitriangular basis over Z/2e Z for all remaining higher bits of
c3 , . . . , c2e−3 . Solving sequentially in increasing degree d = 3, . . . , 2e − 3 realizes every single one
2
of the 2(e−1) −⌊(e−2)/2⌋ congruence classes.
Proof of Theorem 1.4 (Gaussian µ4 , Even N ). The upper bound 2(e−2)(e−1) (e ≥ 2) is Proposition 2.3(b). For the lower bound, let N be even and write beven
:= (cj /2⌈j/2⌉ ) mod 2 for
j
3 ≤ j ≤ 2e − 2.
Stage 1 (Even-degree base bits beven
, beven
, . . . , beven
4
6
2e−2 ): Take any bipartite graph G on an even
number N of vertices (e.g. any disjoint union of our Cassini path-unions G2m−1 , 2 ≤ m ≤ e − 1),
and form the auxiliary graph G′ := G ⊔ K1 on N ′ := N + 1 (odd) vertices by adjoining one isolated
e the invariants Q(z)
vertex. Because adjoining an isolated vertex adds a 0-row and 0-column to B,
and W (z) (hence q̂2m , û2k−1 , and PG (x)) are identical for G and G′ . Moreover, in c2m for even
N , the term −N q2m−1 vanishes modulo 2m+1 (since 2 | N and 2m | q2m−1 ), while for bipartite G′
we also have q̃2m−1 (G′ ) = 0 identically (no odd cycles). Comparing with Step 1 of Theorem 1.2
applied to the odd-order matrix G′ therefore yields
beven
2m (G) ≡ q̂2m (G) +

m
X

û2k−1 (G) q̂2m−2k (G)

k=1
m

′
= bodd
2m (G ) = [y ] 1 + PG (y) + yAG (y)BG (y)

13


(mod 2).


For G2m−1 (2 ≤ m ≤ e−1), Lemma 5.1 gives PG2m−1 (x) = 1+x2m−1 +O(x2m ), so A(y) = 1+O(y m )
and B(y) = y m−1 + O(y m ), hence 1 + P (y) + yA(y)B(y) = y m + O(y m+1 ). Therefore the (e − 2)
e−2
Cassini path-unions {G3 , G5 , . . . , G2e−3 } act unitriangularly on (beven
, beven
, . . . , beven
4
6
2e−2 ) ∈ F2 ,
realizing every target even-degree base bit vector via a Stage-1 block A0 (with Q0 , W0 ).
(1)
Stage 2 (All odd-degree bits and all higher even-degree bits): Add disjoint copies of ∆2k+1
(1 ≤ k ≤ e − 2) and T2r (2 ≤ r ≤ e − 2) to A0 . Notice that:
1. At any even degree D = 2ℓ, every term q0,j · [z d ]W∆(1)

(j + d = 2ℓ) satisfies v2 (q0,j ·

2k+1

[z d ]W∆(1) ) ≥ ⌈j/2⌉ + ⌊d/2⌋ + 1: if j, d are both even, this equals ℓ + 1; if j = 2a + 1, d =
2k+1

2b + 1 are both odd, ⌈j/2⌉ + ⌊d/2⌋ + 1 = (a + 1) + b + 1 = ℓ + 1. Similarly, for T2r ,
(1)
⌈j/2⌉ + ⌈d/2⌉ + 1 ≥ ℓ + 1. Thus neither ∆2k+1 nor T2r ever modifies any even-degree base
even
bit b2ℓ !
2. At odd degree d = 2k + 1 (1 ≤ k ≤ e − 2), Q0 W∆(1)

has leading term ±2k+1 z 2k+1 —the

2k+1

exact even-N Newton valuation ⌈(2k + 1)/2⌉ = k + 1—so it controls both the base bit beven
2k+1
and all higher bits of c2k+1 mod 2e simultaneously!
3. At even degree d = 2r (2 ≤ r ≤ e − 2), Q0 WT2r has leading term ±2r+1 z 2r , controlling all
higher bits of c2r mod 2e above beven
2r .
Solving sequentially in increasing degree d = 3, 4, . . . , 2e − 3 realizes all 2(e−2)(e−1) congruence
classes (valid identically for N ≡ 0 (mod 4) and N ≡ 2 (mod 4)).
Proposition 5.3 (Explicit Polynomial-Times-2e Vertex Thresholds). In Theorems 1.3 and 1.4,
the two-stage constructions succeed for all e ≥ 4 (Se = 2e−1 ) whenever
N ≥ N0even (e) := (5e2 − 13e + 2) 2e−1

(even N ),

N ≥ N0odd (e) := (6e2 − 16e + 5) 2e−1

(odd N ),

and for small exponents e ∈ {1, 2, 3} whenever N ≥ N0even (1) = N0even (2) = 2, N0even (3) = 64,
N0odd (1) = 1, N0odd (2) = 3, and N0odd (3) = 96 (using S = 8 in Lemma 5.1; empirically, N = 6, 7
already suffice).
Proof. Each Cassini block Gk = Pk+1 ⊔ Pk−1 ⊔ (Se − 2)Pk uses (k + 1) + (k − 1) + (Se − 2)k = kSe
(1)
vertices; each ∆2k+1 uses ((2k + 1) + 2k)Se = (4k + 1)Se vertices; each T2r uses 2(2r)Se = 4rSe
vertices. Summing over Stage 1 and Stage 2 for even N gives
e−1
X

(2m − 1) = e2 − 2e,

m=2

e−2
X

(4k + 1) = 2e2 − 5e + 2,

e−2
X

4r = 2e2 − 6e,

r=2

k=1

whose total is (5e2 − 13e + 2)2e−1 . For odd N , replacing the Stage-1 sum by
2e2 − 5e + 3 gives at most (6e2 − 16e + 5)2e−1 vertices.

P

k∈Ke k ≤

P2e−3
k=1

k=

6

Applications to Complex Trace Towers and Equiangular Lines

6.1

Complex Trace-Tower Perturbations and Even-N Gaussian Sharpness

In the spectral theory of Seidel matrices, one asks for the sharpest divisibility laws satisfied by
power sums tr(Ak ) − N k as A varies over SN (µq ). Our congruence constructions yield exact
minimal-degree k-th power-sum realizations for all k ≥ 3 across µp and even-N µ4 , and settle
all-odd-k sharpness of the universal even-N Gaussian trace bound.
Theorem 6.1 (Minimal-Degree Trace Perturbations and Even-N Gaussian Sharpness). Let k ≥ 3
be any integer.
14


(a) Odd-prime µp (all N , minimal-degree perturbations): Set ek := ⌈(k−1)/2⌉+vp+ (k)+1.
For every N ≥ N0 (p, ek ) (regardless of N mod p), there exists A ∈ SN (µp ) with c3 (A) ≡
· · · ≡ ck−1 (A) ≡ 0 (mod pe+k ) achieving


k−1
k
k
vp+ tr(A ) − N = vp+ (k) +
.
2
(b) Gaussian µ4 (even N , universal lower bound and all-odd-k sharpness): For every
even N ≥ 2, every k ≥ 3, and every A ∈ SN (µ4 ),
 

k
.
v2 tr(Ak ) − N k ≥
2
Conversely, setting ek := ⌈k/2⌉ + v2 (k) + 1, for every even N ≥ N0even (ek ) there exists
A ∈ SN (µ4 ) with c3 (A) ≡ · · · ≡ ck−1 (A) ≡ 0 (mod 2ek ) achieving
 

k
k
k
.
v2 tr(A ) − N = v2 (k) +
2
In particular, the universal lower bound v2 (tr(Ak ) − N k ) ≥ ⌈k/2⌉ is exact for every odd
k ≥ 3 and every even N ≥ N0even (⌈k/2⌉ + 1).
Proof. For the universal lower bound in (b), let N be even, A ∈ SN (µ4 ), and pj := tr(Aj ). We
prove v2 (pj ) ≥ ⌈j/2⌉ for all j ≥ 1 by strong induction on j: for j = 1, 2, v2 (p1 ) = v2 (N ) ≥ 1 and
P
v2 (p2 ) = v2 (N 2 ) ≥ 2 ≥ 1. For j ≥ 3, Newton’s identity gives pj = N pj−1 − j−1
r=3 cr pj−r − jcj . By
Proposition 2.3(b) and the induction hypothesis: v2 (N pj−1 ) ≥ 1 + ⌈(j − 1)/2⌉ ≥ ⌈j/2⌉; for each
3 ≤ r ≤ j −1, v2 (cr pj−r ) ≥ ⌈r/2⌉+⌈(j −r)/2⌉ ≥ ⌈j/2⌉; and v2 (jcj ) = v2 (j)+⌈j/2⌉ ≥ ⌈j/2⌉. Thus
v2 (pj ) ≥ ⌈j/2⌉, and since v2 (N j ) ≥ j ≥ ⌈j/2⌉, we obtain v2 (tr(Ak ) − N k ) ≥ ⌈k/2⌉ unconditionally.
For the constructive realizations in both (a) and (b), Theorem 1.1 (resp. Theorem 1.4) applied at
modulus ek supplies A ∈ SN (µp ) (resp. SN (µ4 ) with even N ) satisfying c3 (A) ≡ · · · ≡ ck−1 (A) ≡ 0
(mod pe+k ) and vp+ (ck (A)) = vk , where vk = ⌈(k − 1)/2⌉ for µp and vk = ⌈k/2⌉ for even-N µ4 .
Induction on j = 1, . . . , k − 1 via Newton’s identities gives pj ≡ N j (mod pe+k ), and at j = k,
pk − N k = (pk − N pk−1 ) + N (pk−1 − N k−1 ) ≡ −k ck (A)

(mod pe+k ).

Because vp+ (kck (A)) = vp+ (k)+vk = ek −1 < ek , we conclude vp+ (tr(Ak )−N k ) = vp+ (k)+vk .
Remark 6.2. In Theorem 6.1(a), note that ⌈(k − 1)/2⌉ is not a universal lower bound on
vp+ (tr(Ak ) − N k ) over all A ∈ SN (µp ): when p ∤ kN , the term −kc3 N k−3 in Newton’s identity can
give vp+ (tr(Ak ) − N k ) = 1 (already realized via Theorem 1.1 with vp+ (c3 ) = 1, c4 = · · · = ck = 0),
and even when p | N , cross terms can drop below ⌈(k − 1)/2⌉ (e.g. at p = 3, 3 | N , k = 8,
Theorem 1.1 realizes c3 ≡ 3, c5 ≡ 9, c4 ≡ c6 ≡ c7 ≡ c8 ≡ 0 (mod 35 ), yielding p5 ≡ −5c5 ≡ −45
(mod 35 ) and p8 ≡ −c3 p5 ≡ 135 (mod 34 ), which has v3 = 3 < 4 = ⌈7/2⌉). In contrast, for
even-N Gaussian matrices the lower bound v2 (tr(Ak ) − N k ) ≥ ⌈k/2⌉ holds unconditionally for all
k because v2 (N ) ≥ 1 and ⌈r/2⌉ + ⌈(j − r)/2⌉ ≥ ⌈j/2⌉.

6.2

Frobenius Parity Pruning for µ4 Complex Equiangular Line Spectra

√
Consider a system of N complex equiangular lines in Cd with common angle α = 1/ 5 and phases
in µ4 = {±1, ±i} [1, 3]. Its Hermitian Gram matrix G = IN + √15 S (A = IN + S ∈ SN (µ4 ))
√
has rank at most d, so A has minimum
eigenvalue
1
−
5 of multiplicity m ≥ N − d. Because
√
χA (x) ∈ Z[x], its Galois conjugate 1 + 5 also occurs with multiplicity m, giving the factorization
RA (z) = (1 − 2z − 4z 2 )m Rf (z),

deg Rf = N − 2m.

In the critical near-boundary regime N = 2d − 3 (so N is odd, m = d − 3, and Rf (z) =
1 + a1 z + a2 z 2 + a3 z 3 is cubic), the degree-7 Frobenius law eliminates an entire residue class
modulo 4 of the free parameter a3 across every even dimension d ≥ 4.
15


√
Theorem 6.3 (Universal Parity-Class Pruning at α = 1/ 5). Let d = 2t ≥ 4 be any even integer,
N = 2d − 3, and m = d − 3 (odd). Suppose A ∈ SN (µ4 ) has reciprocal characteristic polynomial
RA (z) = (1 − 2z − 4z 2 )m (1 + a1 z + a2 z 2 + a3 z 3 ) with a1 , a2 , a3 ∈ Z. Then:
(i) c1 = −N and c2 = 0 force a1 = −3 and a2 = −2m2 .
(ii) The Newton polygon bound 2 | c3 forces 2 | a3 (write a3 = 2u), which suffices to guarantee
v2 (cj ) ≥ ⌊j/2⌋ for every j ≥ 3, together with 8 | c5 (b5 = 0) and 16 | c7 (b7 = 0).
(iii) The degree-7 Frobenius law b7 ≡ b4 + (1 + b3 )b5 (mod 2) forces b4 = 0, i.e. 8 | c4 , which
holds if and only if 2 | u, i.e. 4 | a3 . Thus Theorem 1.2 eliminates every Newton-admissible
candidate with a3 ≡ 2 (mod 4) (asymptotically half of all real-rooted Newton survivors).

P
m
j
Proof. Expanding (1 − 2z − 4z 2 )m = 2m
j=0 fj z gives f0 = 1, f1 = −2m, and f2 = 4 2 − 4m =
2m(m − 3). From c1 = a1 + f1 = −(2m + 3) we get a1 = −3; from c2 = a2 + f1 a1 + f2 = 0 we get
a2 = −2m(m − 3) − 6m = −2m2 , proving (i).
For (ii), every monomial (−2z)a (−4z 2 )b of degree j = a + 2b in (1 − 2z − 4z 2 )m has 2-adic
valuation a + 2b = j, so v2 (fj ) ≥ j for every j ≥ 0 (with fj = 0 for j > 2m). Multiplying by
1 − 3z − 2m2 z 2 + 2uz 3 gives, for every j ≥ 3,
cj = fj − 3fj−1 − 2m2 fj−2 + 2ufj−3 ,
whose four terms have 2-adic valuations at least j, j − 1, j − 1, and j − 2, respectively. Hence
v2 (cj ) ≥ j − 2 ≥ ⌊j/2⌋ holds unconditionally for all j ≥ 3 (checking j = 3: 3 − 2 = 1 = ⌊3/2⌋; for
j ≥ 4: j − 2 ≥ j/2).
For (iii), expanding ((1 − 2z) − 4z 2 )m modulo 16 retains only the 0-th and 1-st powers of −4z 2 :
 


 
m
m
2 m
2
(1 − 2z − 4z ) ≡ 1 − 2mz + 4
− m z + 8 m(m − 1) −
z 3 (mod 16),
2
3
so fj ≡ 0 (mod 16) for all j ≥ 4. Multiplying by 1 − 3z − 2m2 z 2 + 2uz 3 :
 c7 ≡ f7 + (−3)f6 + (−2m2 )f5 + (2u)f4 ≡ 0 (mod 16), so b7 = 0.


 c5 ≡ f5 + (−3)f4 + (−2m2 )f3 + (2u)f2 ≡ 8 m
2 − m u ≡ 0 (mod 8), so b5 = 0.


 c4 ≡ f4 + (−3)f3 + (−2m2 )f2 + (2u)f1 ≡ 0 + 8(· · · ) − 8m2 m
2 − m − 4mu ≡ −4mu (mod 8).

Since m = d − 3 is odd, c4 ≡ 4u (mod 8), so b4 ≡ u (mod 2). Substituting b5 = b7 = 0 into
Theorem 1.2 (r = 2) forces b4 = 0, hence 2 | u and 4 | a3 .

7

Computational Verification, Lean 4.36.0 Formalization, and
Open Problems

Every theorem, table, and constructive bijection in this paper is backed by two independent
formal/exact verification layers archived in the companion MIT repository:
1. Standalone Choice-Free Lean 4.36.0 Auxiliary Core (lean/, -DwarningAsError=tru
e): 50 theorems across 4 zero-Mathlib (Init-only) modules (CongruenceExponents.lean,
FrobeniusAlgebra.lean, GadgetValuations.lean, EquiangularAndTraceCerts.l
ean) formally verify the arithmetic and algebraic core supporting our proofs: all closedform Newton/Frobenius exponent sums, cross-family strict inequalities, Cassini’s identity
2
Fn+2 Fn + Fn+1
= xn+1 over F2 [[x]] for all n ∈ N, the finite-N exact bit-pattern counts
(1)

(8, 12, 16 and 192 = 3 · 26 ), the period-4 leading term ±2k+1 of ∆2k+1 , the Stage-2 Q0 

m
multiplication valuation bounds, the matching-path parity identity m
3 + m 2 ≡ 0 (mod 2),
and the parity-elimination algebra of Theorem 6.3 for all odd m (while the matrix-theoretic
Theorems 1.1–1.4 are proved in full in Sections 2–5). Audited by AuditAxioms.lean: 0
sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool (50/50 strictly choice-free).
16


Table 2: Exhaustive exact congruence-class counts |CN (µq , pe )| for small orders N (fixing
row/column 1 to all-1 by switching equivalence).
Family

Order N

Matrices

e=1

e=2

e=3

e=4

e=5

Gaussian µ4
Gaussian µ4
Gaussian µ4

N =3
N =4
N =5

4
64
4,096

1
1
1

2
1
2

3
3
8

3
6
31

3
7
44

Eisenstein µ3
Eisenstein µ3
Eisenstein µ3
Eisenstein µ3

N =3
N =4
N =5
N =6

3
27
729
59,049

1
1
1
1

2
3
3
3

2
4
13
53

2
4
14
80

—
—
—
—

Table 3: Exact constructive bijection verification of Theorems 1.1, 1.4, and 1.3 via zero-float
integer arithmetic.
Theorem / Regime

Modulus
3

Thm. 1.1 (µ3 , all N )
3 = 27
Thm. 1.1 (µ3 , all N )
34 = 81
Thm. 1.4 (µ4 , even N ) 24 = 16
Thm. 1.4 (µ4 , even N ) 25 = 32
Thm. 1.3 (µ4 , odd N ) 24 = 16
Thm. 1.3 (µ4 , odd N ) 25 = 32

Formula
4

3
39
26
212
28
215

Realized / Target

Status

Stage-1 Basis Ke

81/81
19,683/19,683
64/64
4,096/4,096
256/256
32,768/32,768

100% Bijection
100% Bijection
100% Bijection
100% Bijection
100% Bijection
100% Bijection

— (T3 , . . . , T5 )
— (T3 , . . . , T7 )
{G3 , G5 }
{G3 , G5 , G7 }
{G1 , G2 , G3 , G5 }
{G1 , G2 , G3 , G4 , G5 , G7 }

2. AST-Audited Zero-Float Stdlib Python Verifier (scripts/verify_congruences
.py) + Adversarial pytest: Passes a strict self-AST check (0 float literals, 0 float()
calls, 0 ast.Div nodes) and executes 69,670 exact integer assertions (SHA-256 certificate
47f6782add4c4da8fd41f1ea824c0da27da7099cd2a99dbe0605bc2731dfcfc1 archived in
data/verification_report.json; 7/7 adversarial pytest tests pass in 0.63 s), certifying:
N −1
 Exhaustive switching-normalized counts across all 4( 2 ) Gaussian matrices (N = 3, 4, 5)
N −1
and 3( 2 ) Eisenstein matrices (N = 3, 4, 5, plus N = 6 with 59,049 matrices); see
Table 2.

 100% Constructive Bijections: Running our explicit algorithms realizes 81/81 (µ3 ,
e = 3), 19,683/19,683 (µ3 , e = 4), 64/64 (µ4 even, e = 4), 4,096/4,096 (µ4 even, e = 5),
256/256 (µ4 odd, e = 4), and 32,768/32,768 (µ4 odd, e = 5); see Table 3.
 Full-matrix Frobenius checks up to degree 19 (N = 21, r = 1, . . . , 5) and explicit
realization of all 128/128 (N = 7), all 192/192 (N = 9), and all 256/256 mod-16
classes across the complete residue period N ∈ {11, 13, 15, 17, 19, 21, 23, 25} (proving
Corollary 4.1(iii) for every odd N ≥ 11 via N 7→ N + 16 padding).
√
 Exact α = 1/ 5 elimination table for d = 4, 6, 8, 10, 12, 14, 16 (Newton vs. Frobenius
survivors: 5 → 3, 37 → 19, 149 → 75, 391 → 195, 815 → 407, 1477 → 739, 2423 →
1211).

7.1

Open Problems

Open Problem 7.1 (Sharp Minimum Stabilization Thresholds Nmin (q, e)). Our explicit thresholds
even/odd
N0 (p, e) = O(e2 pe ) and N0
(e) = O(e2 2e ) grow exponentially in e, whereas empirical data
show much earlier stabilization: for Eisenstein µ3 at e = 3, N = 6 gives 53/81 while N = 7 already
reaches 81/81; for Gaussian µ4 at e = 4, even N = 8 already reaches 64/64 and odd N = 11
already reaches 256/256. Does the minimal stabilization order Nmin (µq , pe ) grow linearly in e (e.g.
e
Nmin (µodd
4 , 2 ) = 4⌊e/2⌋ + 3)?
17


Open Problem 7.2 (Composite Cyclotomic Groups µ2p and µ2a ). Determine exact congruenceclass counts for Hermitian µ6 = {±1, ±ω, ±ω 2 } Seidel matrices modulo 2e and 3e (note µ6 combines
2-adic and 3-adic structure and governs complex equiangular lines with sixth-root phases [3]), and
for µ8 modulo (1 − ζ8 )e . Does an analogous Frobenius law hold for µ2a (a ≥ 3) at odd N ?
Open Problem 7.3 (Finite-N Exact Counting Formula for |CN (µ4 , 2e )|). Corollary 4.1 shows
that the degree-truncation conditions b4r−1 = 0 (4r − 1 > N ) in the Infinite Frobenius Law
produce exact non-power-of-2 counts such as |C9 (µ4 , 16)| = 192 = 3 · 26 . Characterize the complete
finite-N sequence |CN (µ4 , 2e )| for all odd N in the transition zone 2e − 1 ≤ N < 4e − 5.

References
[1] B. G. Bodmann and H. J. Elwood, Complex equiangular Parseval frames and Seidel matrices
containing pth roots of unity, Proc. Amer. Math. Soc. 138 (2010), 4387–4404.
[2] G. R. W. Greaves and T. H. Phan, Congruence classes of characteristic polynomials of Seidel
matrices, European J. Combin. 118 (2024), 103937.
[3] G. R. W. Greaves, S. Suda, and H. Wajima, Complex equiangular lines and Seidel matrices
containing roots of unity, J. Algebraic Combin. 56 (2022), 1003–1028.
[4] G. R. W. Greaves and P. Yatsyna, On equiangular lines in 17 dimensions and the characteristic
polynomial of a Seidel matrix, Math. Comp. 88 (2019), 3041–3061.
[5] F. Szőllősi, A note on equiangular lines in C7 , Linear Algebra Appl. 526 (2017), 44–52.
[6] L. C. Washington, Introduction to Cyclotomic Fields, 2nd ed., Graduate Texts in Mathematics
83, Springer, New York, 1997.

18

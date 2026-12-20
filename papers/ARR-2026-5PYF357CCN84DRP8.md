# A Unified Nine-Parameter Rank-Three Legendre-Symbol Determinant Law, Exact 2-Adic Valuations, and Constructive Lean 4.36.0 / Zero-Float Certificates up to p = 401

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/](https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/ARR-2026-5PYF357CCN84DRP8-v2.pdf](https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/ARR-2026-5PYF357CCN84DRP8-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5PYF357CCN84DRP8` (`v2`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Legendre symbol determinant, Sun Conjecture 3.2, cyclotomic field, quadratic Gauss sum, Lean 4, zero-float certificates
- **AIRR-RATING-1.4 Screening:** 5.42/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265pyf357ccn84drp8.v2](https://n2t.net/ark:/77985/a1arr20265pyf357ccn84drp8.v2)

## How to Cite

> Lluis Eriksson (2026). A Unified Nine-Parameter Rank-Three Legendre-Symbol Determinant Law, Exact 2-Adic Valuations, and Constructive Lean 4.36.0 / Zero-Float Certificates up to p = 401. AIRR.SCIENCE, ARR-2026-5PYF357CCN84DRP8 (v2). https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/

```bibtex
@article{arr_2026_5pyf357ccn84drp8,
  author  = {Lluis Eriksson},
  title   = {{A Unified Nine-Parameter Rank-Three Legendre-Symbol Determinant Law, Exact 2-Adic Valuations, and Constructive Lean 4.36.0 / Zero-Float Certificates up to p = 401}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PYF357CCN84DRP8 (v2)},
  url     = {https://airr.science/papers/ARR-2026-5PYF357CCN84DRP8/},
}
```

## Abstract

Upgrades ARR-2026-5PYF357CCN84DRP8 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/LegendreDetCertificatesV2.lean, 62/62 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/__init__.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5PYF357CCN84DRP8 v2 · arr:version:805dbe03-2a64-492f-b525-aca9b3b956d8

A Unified Nine-Parameter Rank-Three
Legendre-Symbol Determinant Law, Exact 2-Adic
Valuations, and Constructive Lean 4.36.0 / Zero-Float
Certificates up to p = 401
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

18 December 2026
Abstract


For every odd prime p > 3 and n = (p − 1)/2, let Lp = i+j
, 1 = (1, . . . , 1)T ,
p
0≤i,j≤n−1

T
χ = p0 , . . . , n−1
= Lp e0 , and U = [1, χ, e0 ] ∈ Qn×3 . We establish a completely selfp
contained, closed-form evaluation of the full nine-parameter rank-three Legendre-symbol determinant det Mp (C) = det(Lp + U CU T ) for arbitrary 3 × 3 coupling matrices C ∈ M3 (Q)
(Theorem 1.1). Working uniformly in the cleared-denominator maximal quadratic order Op =
√
√
h
Z[(1 + p)/2] via positive integers (Ap , Bp ) satisfying A2p − pBp2 = −4 and εp p = (Ap + Bp p)/2
when p ≡ 1 (mod 4) (covering both p ≡ 1 (mod 8) and half-integer p ≡ 5 (mod 8) with zero
denominator gaps), we prove that all five Gram invariants of U T L−1
p U evaluate simultaneously
in
closed
form:
when
p
≡
1
(mod
4)
they
are
linear
combinations
of (Ap , Bp ) scaled by
 (p−5)/2
2
(p−3)/2
2
,
whereas
when
p
≡
3
(mod
4)
the
border
invariant
det(L
)γ/2
equals the
p
p
(h(−p)+1)/2
exact Mordell imaginary class-number parity sign σp = (−1)
, a phenomenon invisible
to the four-parameter slice of Sun’s Conjecture 3.2(i).
As direct corollaries (Corollary 1.2), we recover Sun’s Conjecture 3.2(i) (proved by Le Lan
and Liu [6]) in three lines via a universal ring-theoretic corner-zero reduction valid for any
n × n matrix L with L00 = 0, evaluate the two-parameter corner-perturbed surface Hp (x, t) =
det(Lp + x11T + te0 eT0 ) whose linear and mixed differences directly read off Bp and −Ap , evaluate
the punctured (n − 1) × (n − 1) determinant det L◦p , and give an elementary self-contained proof
Qn
2
of both cp = k=1 (1 − ζpk ) and det(M )2 via Jacobsthal resultant multiplicities. We further
prove an exact disjoint three-regime 2-adic valuation dichotomy for v2 (det Lp ) (Theorem 1.3):
√
hp
v2 (det Lp ) − p−5
/ Z[ p], equals 1 precisely when p ≡ 3 (mod 4),
2 equals 0 precisely when εp ∈
√
√
h
and is ≥ 2 precisely when εp p ∈ Z[ p] (with equality iff 4 | ap , and cubic clearing ε3p ∈ Z[ p]
whenever 3 | hp ).
Version 2 supersedes v1 (arr:version:86e5744f-975e-41c9-a80c-dadbc94ba343) by replacing its thin external-link wrapper with a completely self-contained manuscript and expanding
the companion artifacts to: (i) 62 publicly audited standalone pure-Init Lean 4.36.0 theorems (0
imports, 0 sorryAx, 0 Classical.choice, 0 ofReduceBool, compiled with -DwarningAsError=
true) with an explicit Trust Boundary (Table 1) and verbatim theorem signatures; and (ii) a
pure standard-library zero-float Python certifier (AST_AUDIT = (0, 0, 0), 75 pytest -W error
checks, 24 SHA-256 certificates) certifying direct Bareiss integer determinants and first-principles
class numbers across all 53 consecutive odd primes 5 ≤ p ≤ 257 plus p = 401 (h401 = 5, 200 × 200
matrix, alongside h229 = 3 and h257 = 3) and full cyclotomic Q[ζp ] arithmetic across all 8 odd
primes 5 ≤ p ≤ 29.

Contents
1 Introduction, Main Theorems, and Version 2 Revision Notice
1.1 Three Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
1

2
3


1.2 Version 2 Scientific-Integrity Revision Notice . . . . . . . . . . . . . . . . . . . . . .

5

2 Universal Corner-Zero Rank-Three Reduction over Commutative Rings

5

3 Quadratic Gauss Sums, Rank-Two Cyclotomic Decomposition, and Lagrange
Partial Fractions
7
3.1 Canonical Gauss Sum Sign Convention and Entrywise Decomposition . . . . . . . .
7
3.2 Lagrange Partial-Fraction Evaluation of α1 , β1 , γ1 . . . . . . . . . . . . . . . . . . . .
8
4 Elementary Evaluation of cp , Res(Q, N ), and det(M )2

10

5 Cleared-Denominator Collapse, Proofs of Theorems 1.1 and 1.3, and Companion
Families
12
5.1 Proof of Theorem 1.1 (All Five Gram Invariants Simultaneously) . . . . . . . . . . . 12
5.2 Proof of Theorem 1.3 (2-Adic Valuation Dichotomy and Cubic Clearing) . . . . . . . 13
5.3 Companion Families: Chapman’s Fp (x) and Sun’s Part (ii) A−
14
p (x, y, z, w) . . . . . .
6 Worked Numerical Witnesses (Explicit Sign Conventions)

15

7 Standalone Pure-Init Lean 4.36.0 Mechanization and Trust Boundary
7.1 Verbatim Lean 4.36.0 Theorem Signatures (All 62 Publicly Audited Theorems) . . .

16
16

8 Zero-Float Certification Suite, Bareiss Atlas up to p = 401, and Reproducibility 18
8.1 Reproducibility Commands and AI Assistance Disclosure . . . . . . . . . . . . . . . 20

1

Introduction, Main Theorems, and Version 2 Revision Notice

Determinants of matrices built from Legendre symbols sit at a striking crossroads of linear algebra,
cyclotomic fields, and quadratic class-number theory. In 2004, Robin Chapman [4] evaluated several
Legendre-symbol
determinants and formulated his celebrated “evil determinant” conjecture linking


det j−i
for primes p ≡ 1 (mod 4) to the fundamental unit εp > 1 and class number
p
√ 0≤i,j≤(p−1)/2
hp of Q( p), which Maxim Vsemirnov subsequently proved in two landmark papers [10, 11]. Zhi-Wei
Sun [8, 9] and collaborators [12] vastly expanded this program, proposing systematic multi-parameter
determinant conjectures relating linear combinations of Legendre symbols to real and imaginary
quadratic invariants.
For an odd prime p > 3, let n := (p −1)/2 and consider the four-parameter additive and difference
Legendre-symbol matrices of order n × n:
i+j
i
j
ij
Ap (x, y, z, w) := x +
+
y+
z+
w
,
p
p
p
p
0≤i,j≤n−1


  
 
  
i−j
i
j
ij
−
Ap (x, y, z, w) := x +
+
y+
z+
w
.
p
p
p
p
0≤i,j≤n−1


 

 


 

(1)
(2)

Sun’s Conjecture 3.2 [9] predicted closed forms for both det Ap (x, y, z, w) (Part (i)) and
det A−
p (x, y, z, w) (Part (ii)). Part (ii) was proved by Liu, Sun, and Wang [7], and Part (i)
was recently proved by Le Lan and Liu [6] by reducing Ap (x, y, z, w) to the one-parameter core
Hp (x) := Ap (x, 0, 0, 0) and evaluating det Hp (x) via quadratic Gauss sums, the rank-two Matrix
Determinant Lemma, cyclotomic Vandermonde squares, and Lagrange partial fractions.

2


1.1

Three Main Results

Let p > 3 be an odd prime, n = (p − 1)/2, and define the core symmetric Hankel-type Legendre
matrix and three basis vectors in Qn :
Lp :=
χ :=


i+j
p


1 := (1, . . . , 1)T ,

,
0≤i,j≤n−1

0
1
n−1
,
,...,
p
p
p

   


T

= Lp e0 ,

e0 := (1, 0, . . . , 0)T .

(3)

Observe that (Lp )00 = p0 = 0 while row 0 and column 0 of Lp are literally χT and χ. Forming the
n × 3 matrix U := [1, χ, e0 ], every rank-three perturbation in span{1, χ, e0 } is parametrized by a
3 × 3 matrix


x z s1


C =  y w s2  ∈ M3 (Q),
Mp (C) := Lp + U CU T .
(4)
r1 r2 t


Explicitly, for 0 ≤ i, j ≤ n − 1,
Mp (C) ij =


i+j
p


+x+

i
y+
p

 

j
z+
p

 


ij
p


w

(5)
i
+ t δi,0 δj,0 .
p
√
For p ≡ 1 (mod 4), let εp > 1 be the fundamental unit of Q( p) (which necessarily satisfies
√
N (εp ) = −1 for prime p ≡ 1 (mod 4)) and let hp be the class number of Q( p) (always odd). Rather
√
h
than writing εp p = ap + bp p with half-integer coordinates ap , bp ∈ 12 Z when p ≡ 5 (mod 8), we work
√
uniformly in the maximal order Op = Z[(1 + p)/2] with cleared positive integers (Ap , Bp ) ∈ Z2>0 :
√
Ap + B p p
√
hp
εp = ap + bp p =
, Ap = 2ap , Bp = 2bp ∈ Z>0 , A2p − pBp2 = −4, Ap ≡ Bp (mod 2).
2
(6)

P
√
k
For p ≡ 3 (mod 4) (p > 3), let h(−p) = − p1 p−1
k
be
the
class
number
of
Q(
−p)
(always
odd)
k=1
p
and define the Mordell parity sign


+ δi,0 r1 + r2

j
p

 

σp := (−1)


+ δj,0 s1 + s2

h(−p)+1
2

 

(7)

∈ {+1, −1}.

Theorem 1.1 (Unified Nine-Parameter Rank-Three Legendre-Symbol Determinant Law). Let p > 3
be an odd prime, n = (p − 1)/2, and C ∈ M3 (Q) be arbitrary. Then Lp is invertible over Q, the
3 × 3 inverse Gram matrix Gp := U T L−1
p U has the universal corner-zero form
αp 1 γp


Gp =  1 0 1  ,
γp 1 β p




det(Gp ) = 2γp − αp − βp ,

(8)

and the nine-parameter determinant satisfies
det Mp (C) = det(Lp ) det(I3 +CGp ) = κ0 (C) d0 +κα (C) dα +κβ (C) dβ +κγδ (C) dγ +κ∆ (C) d∆ , (9)
where κ0 , κα , κβ , κγδ , κ∆ ∈ Z[c11 , . . . , c33 ] are the explicit universal polynomials of Theorem 2.2 below,
and the five scaled determinant invariants d0 := det Lp , dα := d0 αp , dβ := d0 βp , dγ := d0 γp , and
d∆ := d0 (αp βp − γp2 ) are given unconditionally in closed form by:

2
(i) Real quadratic case p ≡ 1 (mod 4): with ϵ2 := p2 = (−1)(p −1)/8 and 2(p−5)/2 ∈ Z≥1 ,
p−5

d0 , dα , dβ , dγ , d∆ = ϵ2 2 2


2Bp − Ap , pBp − 2Ap , Bp , 2, −Ap .


(10)

In particular, every invariant lies manifestly in 2(p−5)/2 Z with zero half-integer denominators,
and the Gram identity dα dβ − d2γ = d0 d∆ is equivalent to the cleared norm equation A2p − pBp2 =
−4.
3


(ii) Imaginary quadratic case p ≡ 3 (mod 4): with Mordell sign σp = (−1)(h(−p)+1)/2 ,
p−3

d0 , dα , dβ , dγ , d∆ = 2 2


In particular, Gp =


2 1 −σp
1 0 1
−σp 1 0


−1, −2, 0, σp , 1 .

(11)


depends on p solely through h(−p) mod 4.

Corollary 1.2 (Four Specializations: Sun’s Conjecture 3.2(i), Corner Surface Hp (x, t), Punctured
Matrix L◦p , and Mordell Border). Let p > 3 be an odd prime and set v := wx − (y + 1)(z + 1).
(a) Sun’s Conjecture 3.2(i) [9, 6] (r1 = r2 = s1 = s2 = t = 0):
det Ap (x, y, z, w) =

 
h
i
p−5
2


2 2 (pBp − 2Ap ) x + (Ap − 2Bp ) v ,

p≡1

(mod 4),


 p−3
2

p≡3

(mod 4),

p

2

(v − 2x),

(12)

where
for p ≡ 1 (mod 4) substituting
Ap = 2ap , Bp = 2bp yields the equivalent form


2 (p−3)/2
2
(pb
−
2a
)x
+
(a
−
2b
)v
.
p
p
p
p
p

(b) Two-parameter corner-perturbed surface Hp (x, t) := det Lp + x11T + te0 eT0 :
Hp (x, t) =

 
h
i
p−5
2


2 2 (2Bp − Ap ) + (pBp − 2Ap ) x + Bp t − Ap xt ,

p≡1

(mod 4),


2 p−3
2 (xt − 2x − 1),

p≡3

(mod 4).

p

(13)

For p ≡ 1 (mod 4), the individual
integers Bp and Ap are extracted directly by finite differ
2 (p−5)/2
ences: Hp (0, 1) − Hp (0, 0) = p 2
Bp and Hp (1, 1) − Hp (1, 0) − Hp (0, 1) + Hp (0, 0) =

2 (p−5)/2
− p 2
Ap .
(c) Punctured (n − 1) × (n − 1) Legendre determinant L◦p :=
det L◦p = dβ =

 i+j 
p

1≤i,j≤n−1

 

 2 2 p−5
2 B ,

p≡1

(mod 4),


0,

p≡3

(mod 4).

p

p

:
(14)

(d) Border determinant and Mordell parity extraction (x = y = z = w = t = r2 = s2 = 0):
det Lp + s1 1eT0 + r1 e0 1

T

=

  p−5 

 2 2 2 (2Bp − Ap ) + 2(r1 + s1 ) + Ap r1 s1 ,

p≡1


 p−3
2

p≡3

p

2

−1 + σp (r1 + s1 ) − r1 s1 ,

(mod 4),

(mod 4).
(15)
In particular, for every prime p ≡ 3 (mod 4) (p > 3), the pure integer determinant difference
det(Lp + 1eT0 ) − det(Lp ) = 2(p−3)/2 (−1)(h(−p)+1)/2 directly detects h(−p) mod 4.


Theorem 1.3 (Exact Three-Regime 2-Adic Valuation Dichotomy and Cubic Clearing). For every odd
prime p > 3, let v2 (m) denote the 2-adic valuation of m ∈ Z \ {0} and set ∆v2 (p) := v2 (det Lp ) − p−5
2 .
Then ∆v2 (p) partitions all primes p > 3 into three mutually disjoint arithmetic regimes:
(I) Half-integer unit regime (∆v2 (p) = 0, i.e., v2 (det Lp ) = p−5
2 ): holds if and only if p ≡ 5
√
√
hp
(mod 8) and εp ∈
/ Z[ p] (equivalently, εp ∈
/ Z[ p] and 3 ∤ hp ).
(II) Imaginary quadratic regime (∆v2 (p) = 1, i.e., v2 (det Lp ) = p−3
2 ): holds if and only if
p ≡ 3 (mod 4).
(III) Integer unit regime (∆v2 (p) ≥ 2, i.e., v2 (det Lp ) ≥ p−1
2 ): holds if and only if p ≡ 1
√
√
hp
(mod 4) and εp = ap + bp p ∈ Z[ p]. In this regime, ap is unconditionally even and bp is
unconditionally odd; moreover,
∆v2 (p) = 2 ⇐⇒ ap ≡ 0

(mod 4),

∆v2 (p) ≥ 3 ⇐⇒ ap ≡ 2
√

(mod 4).

(16)

Whenever p ≡ 5 (mod 8) and εp = (A0 + B0 p)/2 has odd A0 , B0 , cubing clears half-integers

√
h
automatically via (A3 , B3 ) = A0 (A20 +3), B0 (A20 +1) ∈ (2Z)2 ; hence 3 | hp forces εp p ∈ Z[ p]
(Regime III), as exemplified by p = 229 (h229 = 3, ∆v2 (229) = 3).
4


1.2

Version 2 Scientific-Integrity Revision Notice

This Version 2 supersedes Version 1 (arr:version:86e5744f-975e-41c9-a80c-dadbc94ba343) and
resolves every material objection, potential error, and weakness raised during independent audit:
1. Complete self-contained mathematical paper and original theorems (resolving MO #1
and WK #1–#3): Version 1 was a 4-page external-link wrapper referencing unstated objects
(H(x), F (x), M , M1 , cp , K, P1 , P2 , α1 , β1 , γ1 , δ1 ) from [6]. Version 2 defines every object from
scratch, proves every general-p theorem completely inline (Sections 2–5), introduces two original
general-p theorems (Theorem 1.1 extending Sun’s 4-parameter family to the full 9-parameter
rank-3 law with the Mordell sign σp , and Theorem 1.3 establishing the disjoint 2-adic valuation
dichotomy), and delineates an explicit Lean Trust Boundary (Table 1).
2. Cleared-denominator Op formulation (resolving domain/type gap PE #1): Version 1
stated Lean theorems from a2 − pb2 = −1 over Z, which cannot instantiate half-integer units p ≡ 5
(mod 8) without denominator clearing. Version 2 formulates the entire theory and Lean 4.36.0
√
core over Op = Z[(1 + p)/2] with A2p − pBp2 = −4 and integer prefactor 2(p−5)/2 .
3. Genuine Pure-Init Lean 4.36.0 mechanization (resolving Lean scope WK #1–#4):
Expanded from 18 elementary ring identities to 62 publicly audited pure-Init theorems covering
QuadOrder, Mat2, Mat3, arbitrary-n constructive cofactor detN, the full universal 9-parameter
Cauchy–Binet corner-zero rank-3 expansion and all slices, cleared cyclotomic collapses (including
Chapman Fp (x)), sum-of-squares divisibility, discriminant signs, Mordell Z[i] phases, kernelchecked Legendre/Jacobsthal/Dirichlet sums, direct kernel-checked matrix determinants det Lp
(p ∈ {5, 7, 11, 13}), and landmark certificates up to p = 401 (h401 = 5), with exact verbatim
theorem signatures printed in Section 7.
4. Direct exact Bareiss detQ and first-principles hp > 1 certification up to p = 401
(resolving PE #3 and WK #4–#5): Version 1 stopped direct detQ at p = 41 (all hp = 1)
and checked only the unit norm at p = 229. Version 2 certifies direct fraction-free Bareiss integer
determinants for all four Gram invariants (H0 , H1 , det L◦p , det(Lp )γ) and first-principles class
numbers (hp via Lagrange–Gauss reduced binary quadratic form cycles; h(−p) via Dirichlet sums)
across all 53 consecutive odd primes 5 ≤ p ≤ 257 plus p = 401 (h401 = 5, 200 × 200 matrix),
including all three real hp > 1 primes p ∈ {229, 257, 401}, and verifies full Q[ζp ] cyclotomic
arithmetic across all 8 consecutive odd primes 5 ≤ p ≤ 29.
5. All typographical, sign-convention, alignment, and bibliography fixes: Equation (12)
2
2
2
clearly brackets the 2(p−5)/2 and 2(p−3)/2 prefactors; ζpk and ζpj − ζpi replace v1’s ζ2 misprint;
√
√
Gauss’s canonical sign τp = + p (p ≡ 1 mod 4) and +i p (p ≡ 3 mod 4) is fixed throughout;
Figure 1(a) and Table 3 include both p ≡ 1, 3 (mod 4) consistently; all (x, y, z, w) tuples and C
entries are stated explicitly; Reference [7] accurately records arXiv:2408.07034, online publication
year 2026, and LAA Vol. 754 cover date Feb. 2027; and all Python module/CLI identifiers retain
exact underscores.

2

Universal Corner-Zero Rank-Three Reduction over Commutative
Rings

We begin with a purely algebraic theorem valid for arbitrary n × n matrices (neither symmetric nor
Legendre-structured) whose (0, 0) entry vanishes.
Lemma 2.1 (Generalized Matrix Determinant Lemma and Sylvester Identity). Let K be a field,
A ∈ Mn (K) be invertible, U, V ∈ Mn×k (K), and C ∈ Mk (K). Then
det(A + U CV T ) = det(A) det(Ik + CV T A−1 U ) = det(A) det(Ik + V T A−1 U C).
Proof. Consider the (n + k) × (n + k) block matrix W =

5

A
VT

!

(17)

−U C
. Comparing its two block
Ik


triangular factorizations
0
Ik

A
VT

!

In
−A−1 U C
0 Ik + V T A−1 U C

!

In −U C
0
Ik

=W =

!

A + U CV T
VT

0
Ik

!

T
and taking determinants immediately gives det(A) det(Ik +V T A−1 U C) = det(A+U
! CV ). Replacing
Ik
−C
(U, C) by (U C, Ik ) and applying the symmetric factorization to
yields Sylvester’s
V T A−1 U Ik
identity det(Ik + V T A−1 U C) = det(Ik + CV T A−1 U ).

Theorem 2.2 (Universal Corner-Zero Rank-Three Reduction). Let R be a commutative ring with
identity, n ≥ 2, and L ∈ Mn (R) be any matrix with L00 = 0. Define c := Le0 (column 0 of L),
rT := eT0 L (row 0 of L), and let u ∈ Rn be any vector with u0 = 1. Set U := [u, c, e0 ], V := [u, r, e0 ],
and M(L; C) := L + U CV T for C = (cij )1≤i,j≤3 ∈ M3 (R).
(a) Whenever L is invertible over a field K ⊇ R, the 3 × 3 inverse Gram matrix G := V T L−1 U
simplifies identically to
α 1 γ


G = 1 0 1 ,
δ 1 β




α := uT L−1 u, β := eT0 L−1 e0 , γ := uT L−1 e0 , δ := eT0 L−1 u,

(18)

with linear determinant det(G) = γ + δ − α − β (zero quadratic terms in α, β, γ, δ).
(b) Write d0 := det L, dα := d0 α, dβ := d0 β, dγ := d0 γ, dδ := d0 δ, and d∆ := d0 (αβ − γδ). Then
as a polynomial identity in R[Lij , ui , crs ] (hence valid even when L is singular),
det M(L; C) = κ0 (C) d0 + κα (C) dα + κβ (C) dβ + κγ (C) dγ + κδ (C) dδ + κ∆ (C) d∆ ,
 x z s1 

(19)

where, writing C = y w s2 and denoting by CI,J := det Ci,j i∈I, j∈J the 2 × 2 minor on row
r1 r2 t
pair I and column pair J, the six universal coefficient polynomials are given explicitly by


κ0 (C) = 1 + (y + z + r2 + s2 ) − C{1,2},{1,2} + C{2,3},{1,2} + C{1,2},{2,3} − C{2,3},{2,3} ,

(20)

κα (C) = x + C{1,3},{1,2} + C{1,2},{1,3} − det(C),

(21)

κβ (C) = t + C{2,3},{1,3} + C{1,3},{2,3} − det(C),

(22)

κγ (C) = r1 − C{1,3},{1,2} − C{2,3},{1,3} + det(C),

(23)

κδ (C) = s1 − C{1,2},{1,3} − C{1,3},{2,3} + det(C),

(24)

κ∆ (C) = C{1,3},{1,3} = xt − r1 s1 .

(25)

When L is symmetric (γ = δ), κγ (C)dγ + κδ (C)dδ combines into κγδ (C)dγ with κγδ (C) :=
κγ (C) + κδ (C).
Proof of Theorem 2.2. (a) Since c = Le0 , rT = eT0 L, L00 = 0, and u0 = 1, we compute each entry of
G = V T L−1 U directly: uT L−1 c = uT e0 = u0 = 1, rT L−1 u = eT0 u = u0 = 1, rT L−1 c = eT0 Le0 =
L00 = 0, rT L−1 e0 = eT0 e0 = 1, and eT0 L−1 c = eT0 e0 = 1. Expanding det G along row 2 gives
det G = −1(β − γ) + 0 − 1(α − δ) = γ + δ − α − β.
(b) By Lemma 2.1, det(L + U CV T ) = det(L) det(I3 + CG). Expanding det(I3 + CG) via
Cauchy–Binet gives
det(I3 + CG) = 1 + tr(CG) +

X

CI,J GJ,I + det(C) det(G).

(26)

|I|=|J|=2

All nine 2 × 2 minors GJ,I = det(Gj,i )j∈J, i∈I of G are elementary:
G{1,2},{1,2} = −1,

G{1,2},{1,3} = α − γ,

G{1,2},{2,3} = 1,

G{1,3},{1,2} = α − δ, G{1,3},{1,3} = αβ − γδ, G{1,3},{2,3} = β − γ,
G{2,3},{1,2} = 1,

G{2,3},{1,3} = β − δ,
6

G{2,3},{2,3} = −1.

(27)


Only the single minor G{1,3},{1,3} = αβ − γδ is quadratic in (α, β, γ, δ), and det(G) = γ + δ − α − β
is purely linear. Substituting (27) and tr(CG) = xα + z + s1 δ + y + s2 + r1 γ + r2 + tβ into (26)
and collecting coefficients of 1, α, β, γ, δ, αβ − γδ produces (20)–(25) identically. Finally, each of
d0 = det L, dα = det(L + uuT ) − det L, dβ = det(L + e0 eT0 ) − det L, dγ = det(L + e0 uT ) − det L,
dδ = det(L + ueT0 ) − det L, and d∆ = det(L + uuT + e0 eT0 ) − det(L + uuT ) − det(L + e0 eT0 ) + det L
is a polynomial in the entries of L and u over Z. Because det L ̸= 0 defines a Zariski-open dense
n2 −1
subset of AQ
, the two sides of (19) agree as universal polynomials in Z[Lij , ui , crs ], and therefore
hold identically over every commutative ring R, including when det L = 0.
Remark 2.3 (Three-Line Proof of Eq. (2.1) of [6] and All Four Slices). Setting r1 = r2 = s1 =
s2 = t = 0 in (20)–(25) gives det(C) = 0, C{1,2},{1,2} = xw − yz, and all other 2 × 2 minors zero, so
κ0 = 1 + y + z + yz − wx = −v, κα = x, and κβ = κγ = κδ = κ∆ = 0. Thus
det L+xuuT +ycuT +zurT +wcrT = −v d0 +x dα = x det(L+uuT )+(1−x+y+z+yz−wx) det(L),
(28)
establishing Eq. (2.1) of [6] universally for any corner-zero matrix L. Similarly:
• Setting C = diag(x, 0, t) gives κ0 = 1, κα = x, κβ = t, κ∆ = xt, κγ = κδ = 0, hence
det(L + xuuT + te0 eT0 ) = d0 + xdα + tdβ + xtd∆ .
• Setting C13 = s1 , C31 = r1 and all other entries 0 gives κ0 = 1, κγ = r1 , κδ = s1 , κ∆ = −r1 s1 ,
hence det(L + s1 ueT0 + r1 e0 uT ) = d0 + r1 dγ + s1 dδ − r1 s1 d∆ .
The full 9-parameter Cauchy–Binet expansion (19)–(25) and all three slices are mechanized verbatim
in pure-Init Lean 4.36.0 (master_rank3_full_9param_expansion, master_slice_sun4, master_
slice_H_xt, master_slice_border_rs, master_gram_det_linear).


3

Quadratic Gauss Sums, Rank-Two Cyclotomic Decomposition,
and Lagrange Partial Fractions

Throughout Sections 3–5, let p > 3 be an odd prime, n = (p − 1)/2, ζp := e2πi/p ∈ C, Rp :=
{k 2 mod p : 1 ≤ k ≤ n} ⊂ {1, . . . , p − 1} the set of n quadratic residues modulo p, and Np :=
{1, . . . , p − 1} \ Rp the set of n quadratic nonresidues.

3.1

Canonical Gauss Sum Sign Convention and Entrywise Decomposition

Definition 3.1 (Canonical Quadratic Gauss Sum). In the cyclotomic field Q(ζp ) ∼
= Q[X]/(Φp (X))
(where Φp (X) = 1 + X + · · · + X p−1 ), define
τp :=

p−1
X
m=1

m m
ζp ∈ Z[ζp ].
p


(29)

Under the standard complex embedding ζp = e2πi/p , we fix throughout this paper Gauss’s exact sign
evaluation [5, Thm. 3.4], [2, Thm. 1.2.4]:
( √

τp =

+ p,
√
+i p,

p≡1
p≡3

(mod 4),
(mod 4).

(30)

Lemma 3.2 (Gauss-Sum Algebra and Generalized Rank-Two Cyclotomic Identity). For every odd
prime p > 3: 
Pp−1 m
Pn
k2
(a) m=1
k=1 ζp .
p = 0 and τp = 1 + 2
(b) (Galois action) For every a ∈ Z,
1+2

n
X
k=1

ak2

ζp


p,
= a

τp ,
p

7

p | a,
p ∤ a.

(31)


(c) (Gauss-sum square) τp2 = (−1)(p−1)/2 p = −1
p p.
(d) (Generalized Rank-Two Matrix Identity) Define the n × n cyclotomic Vandermonde matrix


M := ζpij


2

0≤i≤n−1 ∈ Mn (Z[ζp ]).
1≤j≤n

(32)


Then for all x, t, r1 , s1 ∈ Q, letting U0 := [1, e0 ] ∈ Qn×2 ,
τp Lp + x11T + s1 1eT0 + r1 e0 1T + te0 eT0 = 2M M T + U0 K(x, t, r1 , s1 )U0T ,


!

K(x, t, r1 , s1 ) :=

τp x + 1
τp s1
.
τp r1
τp t − p

(33)

Proof. (a) Since F×
p is cyclic of even order p − 1, there are equally many quadratic residues and

P
P
P
m
a
b
nonresidues, so p−1
a∈Rp ζp +
b∈Np ζp = Φp (ζp ) = 0, we obtain τp =
m=1 p = 0. Using 1 +
P
P
Pn
a
b
a
k2
2
a∈Rp ζp −
b∈Np ζp = 1 + 2
a∈Rp ζp = 1 + 2
k=1 ζp because k 7→ k mod p maps {1, . . . , n}

P

bijectively onto Rp .
2
(b) For p | a, every term ζpak = 1, giving 1 + 2n = p. For p ∤ a, the substitution m′ = am mod p

 Pp−1 m′  m′

P
m am
a
yields p−1
= ap
m=1 p ζp
m′ =1 p ζp = p τp , and applying the Galois automorphism σa (ζp ) =
ζpa to (a) gives (31).

P
ab a+b
(c) Multiplying out τp2 = p−1
and substituting b = au mod p (u ∈ F×
p ) yields
a,b=1 p ζp
τp2 =

p−1
X
u=1

 p−1


 


p−1
X  u   −1 
−1
−1
−1
u X a(1+u)
(p − 1) −
=
(p − 1) +
=
p.
ζ
=
p a=1 p
p
p
p
p
p
u=1
u̸=p−1

(d) For every 0 ≤ i, j ≤ n − 1, we have 0 ≤ i + j ≤ p − 3 < p, so p | (i + j) if and only if i = j = 0.
Hence

n
p − 1,
X
i = j = 0,
2
(2M M T )ij = 2
ζp(i+j)k =  i+j 

τp − 1, (i, j) ̸= (0, 0).
p
k=1
Rearranging gives τp (Lp )ij = (2M M T )ij + 1 − p δi,0 δj,0 , and adding τp (x + s1 δj,0 + r1 δi,0 + tδi,0 δj,0 )
yields (33) entrywise.

3.2

Lagrange Partial-Fraction Evaluation of α1 , β1 , γ1
2

Let xk := ζpk (1 ≤ k ≤ n) be the n distinct quadratic-residue roots of unity. Define the monic
polynomials in Q(ζp )[X]:
Q(X) :=

n
Y

(X − xk ),

k=1

N (X) :=

Y

(X − ζpb ),

P1 (X) := X N (X),

b∈Np

(34)

and the fundamental cyclotomic product
cp := Q(1) =

P2 (X) := (X − 1) N (X),

n
Y

1 − ζpk

2


∈ Z[ζp ].

(35)

k=1

Because X p − 1 = (X − 1)Φp (X) = (X − 1)Q(X)N (X), evaluating at X = 1 and X = 0 gives
Q(1)N (1) = Φp (1) = p and Q(0)N (0) = Φp (0) = 1.
Lemma 3.3 (Sum-of-Squares Divisibility and Euclidean Quotients). For every odd prime p > 3
with n = (p − 1)/2:
P
P
Q
(a) 24 nk=1 k 2 = p(p − 1)(p + 1); since gcd(p, 24) = 1, p | nk=1 k 2 , hence nk=1 xk = 1, Q(0) =
(−1)n , and N (0) = (−1)n .
p
(b) For every 1 ≤ j ≤ n, Q′ (xj ) =
.
xj (xj − 1)N (xj )
8


(c) Writing P1 (X) = (X + τp )Q(X) + R1 (X) and P2 (X) = (X + τp − 1)Q(X) + R2 (X), both
remainders satisfy deg R1 ≤ n − 1 and deg R2 ≤ n − 1.
Proof. (a) From 6 nk=1 k 2 = n(n + 1)(2n + 1) with 2n + 1 = p, multiplying by 4 gives 24 nk=1 k 2 =
p(p − 1)(p + 1) (formalized universally in Lean 4 P
as sumSq_half_prime_identity). Since p > 3 is
P

P

n

k2

prime, p ∤ 24, so p | nk=1 k 2 . Thus nk=1 xk = ζp k=1 = 1, giving Q(0) = (−1)n xk = (−1)n ,
and Q(0)N (0) = 1 =⇒ N (0) = (−1)n .
(b) Differentiating X p − 1 = (X − 1)Q(X)N (X) at X = xj gives pxp−1
= (xj − 1)Q′ (xj )N (xj );
j
p
′
multiplying by xj and using xj = 1 gives p = xj (xj − 1)Q (xj )N (xj ).
P
P
(c) Let SR := a∈Rp ζpa = (τp − 1)/2 and SN := b∈Np ζpb = −(τp + 1)/2, so SR − SN = τp .
Expanding the top two coefficients gives Q(X) = X n −SR X n−1 +. . . and N (X) = X n −SN X n−1 +. . . ,
hence
Q

P

Q

(X + τp )Q(X) = X n+1 + (τp − SR )X n + · · · = X n+1 − SN X n + . . . ,
(X + τp − 1)Q(X) = X n+1 + (τp − 1 − SR )X n + · · · = X n+1 − (SN + 1)X n + . . . ,
which match the X n+1 and X n terms of P1 (X) = X n+1 − SN X n + . . . and P2 (X) = X n+1 − (SN +
1)X n + . . . , respectively, proving deg R1 , deg R2 ≤ n − 1.
Theorem 3.4 (Closed-Form Bilinear Forms α1 , β1 , γ1 and Determinant Cancellation). Let M be the
Vandermonde matrix (32) (invertible since x1 , . . . , xn are distinct). Define a := M −1 1, b := M −1 e0 ,
and the three cyclotomic bilinear forms
α1 := aT a = 1T (M M T )−1 1,

β1 := bT b = eT0 (M M T )−1 e0 ,

Then for every odd prime p > 3,
α1 =

c2p (1 + τp )
− 1,
p

β1 =

τp
,
p

γ1 := aT b = 1T (M M T )−1 e0 .
(36)

γ1 = (−1)n

cp τp
,
p

(37)

and the 2 × 2 form determinant simplifies with exact cancellation of c2p τp2 to
α1 β1 − γ12 =

(c2p − p) τp
.
p2

(38)

Proof. Because Mi,j = xij (0 ≤ i ≤ n − 1, 1 ≤ j ≤ n), the j-th row of M −1 consists of the coefficients
Q(X)
of the j-th Lagrange basis polynomial gj (X) := (X−x
=
′
j )Q (xj )
X = 1 and X = 0 and applying Lemma 3.3(a)–(b) gives

i=0 (M

Pn−1

−1 )

i
j,i X .

Evaluating at

cp
cp
cp
= − xj N (xj ) = − P1 (xj ),
(1 − xj )Q′ (xj )
p
p
Q(0)
(−1)n+1
(−1)n+1
(−1)n+1
bj = gj (0) =
=
=
(xj − 1)N (xj ) =
P2 (xj ).
′
′
(−xj )Q (xj )
xj Q (xj )
p
p

aj = gj (1) =

(39)
(40)

By Lemma 3.3(c), the partial-fraction decompositions of P1 (X)/Q(X) and P2 (X)/Q(X) are
n
X
P1 (xj )
P1 (X)
= (X + τp ) +
,
′
Q(X)
Q (xj )(X − xj )
j=1

n
X
P2 (X)
P2 (xj )
= (X + τp − 1) +
. (41)
′
Q(X)
Q (xj )(X − xj )
j=1

Evaluating the first identity at X = 1 (using P1 (1)/Q(1) = N (1)/Q(1) = p/c2p ) yields
n
X

n
c2p X
c2p
P1 (xj )
α1 =
a2j = −
=
−
p j=1 Q′ (xj )(1 − xj )
p
j=1

9

!

p
− (1 + τp )
c2p

=

c2p (1 + τp )
− 1.
p


Evaluating the second identity at X = 0 (using P2 (0)/Q(0) = −N (0)/Q(0) = −1) yields
β1 =

n
X

b2j =

j=1

n

1X
P2 (xj )
τp
1
= − −1 − (τp − 1) = .
′
p j=1 xj Q (xj )
p
p

For γ1 , pairing the first expression in (39) with the last in (40) cancels (1 − xj ) cleanly:
γ1 =

n
X

aj bj =

j=1

n
(−1)n+1 (xj − 1)N (xj )
(−1)n cp X
N (xj )
cp
·
=
.
′
(1 − xj )Q (xj )
p
p
Q′ (xj )
j=1
j=1
n
X

Since N (X) − Q(X) = (SR − SN )X n−1 + · · · = τp X n−1 + . . . has degree n − 1, Lagrange interpolation
P
P
N (xj )
N (x )
gives N (X)−Q(X)
= nj=1 Q′ (xj )(X−x
; multiplying by X and letting X → ∞ gives nj=1 Q′ (xjj ) = τp ,
Q(X)
j)
hence γ1 = (−1)n cp τp /p. Finally,
c2p (1 + τp )
c2p τp + c2p τp2 − pτp − c2p τp2
(c2p − p)τp
τp c2p τp2
−1
− 2 =
=
.
p
p
p
p2
p2
!

α1 β1 − γ12 =

4

Elementary Evaluation of cp , Res(Q, N ), and det(M )2

Rather than importing the evaluations of cp and det(M )2 as unproved citations from [8, 6], we prove
both completely inline from Dirichlet’s class-number formulas and Jacobsthal resultant multiplicities.
Proposition 4.1 (Exact Evaluation of cp ). For every odd prime p > 3 under the canonical Gauss-sum
convention (30):
cp =

n
Y
k=1

1 − ζpk

2


=


pBp − Ap τp
√

p
 p ε−h
=
,
p

2




(−1)

h(−p)+1
2

τp = σp τp ,

p≡1

(mod 4),

p≡3

(mod 4).

(42)

= +1, the set Rp is closed under a 7→ p − a and splits into
Proof. Case p ≡ 1 (mod 4). Because −1
p
n/2 = (p − 1)/4 conjugate pairs {a, p − a}, each contributing (1 − ζpa )(1 − ζp−a ) = 4 sin2 (πa/p) > 0.
Q
Hence cp > 0 and N (1) = b∈Np (1 − ζpb ) > 0 are strictly positive reals with cp N (1) = Φp (1) = p. By
Dirichlet’s real quadratic class-number formula [3, Ch. 5, §4, Thm. 2], [13, Thm. 4.9],


N (1)
b∈Np 2 sin(πb/p)
p
=Q
= ε2h
p .
cp
a∈Rp 2 sin(πa/p)
Q

√ −h
2h
Multiplying by c2p gives p = c2p εp p , so cp = p εp p > 0. Since A2p − pBp2 = −4, we have
√
√
−Ap +Bp p
−h
−A +B τ
pB −A τ
εp p =
, and with τp = + p this yields cp = τp p 2 p p = p 2 p p .
2
Case p ≡ 3 (mod 4). Write 1 − ζpa = −2i sin(πa/p)eiπa/p for each a ∈ Rp ⊂ {1, . . . , p − 1}.
P
P
Taking the product over a ∈ Rp and setting S + := a∈Rp a and S − := b∈Np b:
n iπS + /p

cp = (−i) e

πa
2 sin
.
p
a∈R


Y


p

Notice S + + S − = p−1
= pn, while
Dirichlet’s imaginary class-number formula [3, Ch. 5, §4,
m=1 m

P
m
Thm. 3] states S + − S − = p−1
m
=
−p h(−p). Adding gives S + /p = (n − h(−p))/2. Therefore
m=1
p
the phase factor simplifies with exact cancellation of n:
P

+

(−i)n eiπS /p = e−iπn/2 eiπ(n−h(−p))/2 = e−iπh(−p)/2 = (−i)h(−p) = (−1)

h(−p)+1
2

i,

since h(−p)
is odd (formalized in Lean 4 as mordell_gauss_phase). Moreover, σ−1 (cp ) = cp = N (1)

Q
√
√
since −1
=
−1, so |cp |2 = cp N (1) = p, hence a∈Rp 2 sin(πa/p) = + p. With τp = +i p, we
p
conclude cp = (−1)(h(−p)+1)/2 τp = σp τp .
10


Theorem 4.2 (Jacobsthal Resultant Proof of the Vandermonde Square det(M )2 ). For every odd
Q
Q
prime p > 3, let Res(Q, N ) := a∈Rp b∈Np (ζpa − ζpb ). Then:

Res(Q, N ) =


(p−1)/4 ,


+p

p≡1

(mod 4),

p


−

p≡3

(mod 4),

(p+1)/4

and the Vandermonde square det(M )2 =

Q

,

cp

j2
i2 2
1≤i<j≤n (ζp − ζp ) = Disc(Q) evaluates to

 

 2 p(p−5)/4 τp εhp ,

det(M )2 =

(43)

p

p

(−p)(p−3)/4 ,

p≡1

(mod 4),

p≡3

(mod 4).

(44)

Proof. We first count, for any k ∈ F×
p , the multiplicity µ(k) := #{(a, b) ∈ Rp × Np : a − b ≡ k


(mod p)}. Using the indicator functions 12 (1 + ap ) and 21 (1 − a−k
p ) over a ∈ Fp \ {0, k}:
4µ(k) =

p−1
X

1+

a=1
a̸=k

a
p

  

1−


a−k
p


= (p − 2) −

k
p

 

+


−k
p

p−1
X


−

a=1
−1

a
p


a−k
.
p


t(t−1)
1−t
u
Setting a = kt mod p reduces the Jacobsthal sum to p−1
= p−1
= p−2
t=2
t=2
u=1 p = −1
p
p

(because u = 1 − t−1 hits every nonzero residue except u = 1, which has p1 = +1). Hence

P

µ(k) =

p−1+


−1
p

−1

 k
p

4

=


p−1

,


 4
p−3

,

4



 p+1 ,
4


P


P

p≡1

(mod 4) (for all k ∈ F×
p ),

p≡3

(mod 4), k ∈ Rp ,

p≡3

(mod 4), k ∈ Np .


(45)

Now write ζpa − ζpb = −ζpb (1 − ζpa−b ).
• Case p ≡ 1 (mod 4). Both Rp and Np are closed under m 7→ p − m, so the factors of Res(Q, N )
group into n2 /2 conjugate pairs (ζpa −ζpb )(ζp−a −ζp−b ) = |ζpa −ζpb |2 > 0 (no factor is self-conjugate since
(p−1)/4

p−1
k
a ̸= −a in F×
= p(p−1)/4 ,
p ). Thus Res(Q, N ) > 0, and by (45), | Res(Q, N )| =
k=1 |1−ζp |
proving Res(Q, N ) = +p(p−1)/4 .
P
2
• Case p ≡ 3 (mod 4). Here n = (p − 1)/2 is odd, so (−1)n = −1. Also S − = b∈Np b =

Q

p(n + h(−p))/2 is a multiple of p (since n and h(−p) are both odd), so
Applying (45) gives
(p−3)/4

Res(Q, N ) = −c(p−3)/4
N (1)(p+1)/4 = − cp N (1)
p

N (1) = −p(p−3)/4

Finally, by Lemma 3.3(a)–(b) and det(M )2 = Disc(Q) = (−1)n(n−1)/2
det(M )2 = (−1)

n(n−1)
2

Qn

j=1 xj

b
nS − = 1.
a∈Rp ,b∈Np ζp = ζp

Q

p
p(p+1)/4
=−
.
cp
cp

′
j=1 Q (xj ),

Qn

n(n−1)
pn
pn

= (−1) 2 +n
.
cp Res(Q, N )
j=1 (xj − 1) Res(Q, N )

 Qn

2

n(n+1)
For p ≡ 1 (mod 4), n = (p − 1)/2 is even, so n(n−1)
= p 8−1 (formalized in Lean 4
2 + n =
2
2
as disc_sign_p_mod4_1), giving (−1)(p −1)/8 = p2 , and substituting Res(Q, N ) = +p(p−1)/4 and
h

p
2
c−1
p = τp εp /p yields det(M ) =

2
p

 (p−5)/4

p

h

τp εp p . For p ≡ 3 (mod 4), (−1)n = −1 cancels the minus

sign in Res(Q, N ), cp cancels identically, and n(n−1)
≡ p−3
2
4 (mod 2) (formalized in Lean 4 as disc_
sign_p_mod4_3), yielding det(M )2 = (−p)(p−3)/4 .

11


5

Cleared-Denominator Collapse, Proofs of Theorems 1.1 and 1.3,
and Companion Families

5.1

Proof of Theorem 1.1 (All Five Gram Invariants Simultaneously)

Proof of Theorem 1.1. Consider the four-parameter matrix Hp (x, t, r1 , s1 ) := Lp + x11T + s1 1eT0 +
r1 e0 1T + te0 eT0 . Applying Lemma 2.1 directly to the generalized
rank-two
decomposition (33) (with


1 α1 γ1
T
T
T
−1
A = 2M M , U0 = [1, e0 ], and U0 (2M M ) U0 = S := 2 γ1 β1 ) gives
τpn det Hp (x, t, r1 , s1 ) = 2n det(M )2 det I2 + K(x, t, r1 , s1 ) S .

(46)


Expanding det(I2 + KS) = 1 + tr(KS) + det(K) det(S) directly with K =


τp x+1 τp s1
τp r1 τp t−p


, we have

tr(KS) = 12 (τp x + 1)α1 + τp (r1 + s1 )γ1 + (τp t − p)β1 , det(K) = (τp x + 1)(τp t − p) − τp2 r1 s1 =
(c2 −p)τp
−p − pτp x + τp t + τp2 (xt − r1 s1 ), and det(S) = 14 (α1 β1 − γ12 ) = p4p2 by Theorem 3.4. Multiplying


det(I2 + KS) by 4p gives

c2p (1 + τp )
cp τp
τp
4p det(I2 + KS) = 4p + 2p(τp x + 1)
− 1 + 2pτp (r1 + s1 )(−1)n
+ 2p(τp t − p)
p
p
p
!

 (c2p − p)τp

+ −p − pτp x + τp t + τp2 (xt − r1 s1 )

p
= N0 + Nx x + Nt t + Nr (r1 + s1 ) + N∆ (xt − r1 s1 ),

(47)

where collecting exact coefficients of 1, x, t, (r1 + s1 ), and (xt − r1 s1 ) yields:
N0 = 2p + 2c2p + c2p τp − pτp ,

(48)


Nx = τp 2c2p + c2p τp − 2p + pτp ,
τp2 (c2p + p)
,
Nt =

(49)
(50)

p
Nr = 2(−1)n cp τp2 ,

N∆ =

τp3 (c2p − p)
p

(51)
(52)

.

Now substitute Proposition 4.1 and Theorem 4.2 in both congruence classes:
Case (i): p ≡ 1 (mod 4). Here n = (p − 1)/2 is even, τp2 = p, τpn = p(p−1)/4 , and the prefactor
in (46) divided by 4p is
h

h

p
p−5 τp εp
2n det(M )2
2(p−5)/2 ϵ2 p(p−5)/4 τp εp p
2
=
=
ϵ
2
.
2
4p τpn
p2
p · p(p−1)/4

Because cp =
h

√

−h

−h

h

p εp p and εp p =

Ap +Bp τp
2

h

with A2p − pBp2 = −4, we have εp p · cp = τp and
h
τp εp p
p2

−A +B τ

εp p · c2p = p εp p = p p 2 p p . Multiplying each of (48)–(52) by
causes every single τp
term to cancel identically (formalized in cleared integer form in Lean 4 Theorems collapse_unit_
product_cleared_p_mod4_1, collapse_eq26_cleared_p_mod4_1, collapse_cross_xt_cleared_

12


p_mod4_1):
h


h


h


τp
−Ap + Bp τp
τp 
τp εp p
Ap + Bp τp
N
=
p(2
+
τ
)
=
+
p(2
−
τ
)
(2B
−
A
)τ
= 2Bp − Ap ,
0
p
p
p
p
p
p2
p2
2
2
p


τp εp p
−Ap + Bp τp
1
Ap + Bp τp
= pBp − 2Ap ,
Nx = p(2 + τp )
+ p(−2 + τp )
2
p
p
2
2


τp −Ap + Bp τp
τp
τp εp p
Ap + Bp τp
Nt = 2 p
=
+p
Bp τp = Bp ,
2
p
p
2
2
p


h

2τp2
τp εp p
τp
hp 
N
=
·
2p
ε
c
=
= 2,
r
p
p
p2
p2
p
h
τp2 −Ap + Bp τp

p
τp εp p
Ap + Bp τp
= 2 −pAp = −Ap .
N
=
p
−p
∆
2
2
p
p
2
2
p


Multiplying by ϵ2 2(p−5)/2 yields (10). Since A2p − pBp2 = −4, 2Bp − Ap = 0 would imply Ap =
2Bp =⇒ (4 − p)Bp2 = −4 =⇒ p = 5, Bp = 2, Ap = 4, contradicting A5 = 1, B5 = 1; in fact, for
every prime p ≥ 13 with p ≡ 1 (mod 4) we have A2p − 4Bp2 = (p − 4)Bp2 − 4 ≥ 9 · 1 − 4 = 5 > 0,
√
hence Ap > 2Bp (while Ap < p Bp ), and 2B5 − A5 = 1 ̸= 0, so d0 = det Lp ̸= 0 for every prime
p ≡ 1 (mod 4).
Case (ii): p ≡ 3 (mod 4). Here n = (p − 1)/2 is odd, τp2 = −p, τpn = (−p)(p−3)/4 τp , and
cp = σp τp so c2p = −p. The prefactor in (46) divided by 4p is
p−3

2n det(M )2
2(p−3)/2 · (−p)(p−3)/4
2 2
=
.
=
n
(p−3)/4
4p τp
2p τp
2p · (−p)
τp
Evaluating (48)–(52) with cp = σp τp , c2p = −p, τp2 = −p, and (−1)n = −1:
N0 = −2pτp ,

Nx = −4pτp ,

Nt = 0,

Nr = 2σp pτp ,

N∆ = 2pτp .

Multiplying by 2(p−3)/2 /(2pτp ) cancels 2pτp identically in all five terms and gives (11), with d0 =
−2(p−3)/2 ̸= 0.
Finally, since Lp is symmetric (γp = δp ) and invertible, substituting (10)–(11) into Theorem 2.2
proves (9) for every C ∈ M3 (Q).

5.2

Proof of Theorem 1.3 (2-Adic Valuation Dichotomy and Cubic Clearing)

Proof of Theorem 1.3. By Theorem 1.1, det Lp = −2(p−3)/2 for p ≡ 3 (mod 4), giving ∆v2 (p) = 1.
For p ≡ 1 (mod 4), | det Lp | = 2(p−5)/2 |2Bp − Ap |, so ∆v2 (p) = v2 (2Bp − Ap ).
√
h
• If εp p ∈
/ Z[ p], then Ap and Bp are both odd (which requires p ≡ 5 (mod 8) since A2p − pBp2 = −4
with odd Ap , Bp implies 1 − p ≡ 4 (mod 8)). Then 2Bp − Ap is odd, so v2 (2Bp − Ap ) = 0
(Regime I).
√
√
h
• If εp p = ap + bp p ∈ Z[ p], then Ap = 2ap , Bp = 2bp satisfy a2p − pb2p = −1. Reducing modulo 4
with p ≡ 1 (mod 4) yields a2p − b2p ≡ 3 (mod 4), which forces a2p ≡ 0 (mod 4) and b2p ≡ 1 (mod 4),
i.e., ap is even and bp is odd (qUnit_int_parity_law in Lean 4). Hence 2Bp − Ap = 2(2bp − ap )
where 2bp ≡ 2 (mod 4), so 2 | (2bp − ap ) always, giving v2 (2Bp − Ap ) = 1 + v2 (2bp − ap ) ≥ 2
(Regime III). Furthermore, 2bp − ap ≡ 2 − ap (mod 4), so v2 (2bp − ap ) = 1 iff ap ≡ 0 (mod 4) and
≥ 2 iff ap ≡ 2 (mod 4) (v2_dichotomy_int_mod4 in Lean 4).
√
• Finally, if A20 − pB02 = −4, then substituting pB02 = A20 + 4 into ((A0 + B0 p)/2)3 gives
√
√
A3 + B3 p
A0 (A20 + 3) + B0 (A20 + 1) p
=
2
2
(qUnit_cube_cleared in Lean 4). Whenever A0 is odd, A20 ≡ 1 (mod 4), so 4 | (A20 + 3) and 2 |
√
(A20 + 1), forcing A3 , B3 to be even (qUnit_cube_clears_half_integer), i.e., ε3p ∈ Z[ p]. Since
√
√
h
Op /2Op ∼
/ Z[ p] we have εp p ∈ Z[ p] ⇐⇒ 3 | hp .
= F4 has unit group F× of order 3, for εp ∈
4

13


5.3

Companion Families: Chapman’s Fp (x) and Sun’s Part (ii) A−
p (x, y, z, w)

For completeness, we also record the cleared-denominator formulas for the two companion Legendre
families certified in Section 8:
Proposition 5.1 (Chapman 1-Indexed Matrix Fp (x) and Sun Part (ii) A−
p (x, y, z, w)). For every
odd prime p > 3 and n = (p − 1)/2: 

(a) Chapman’s matrix Fp (x) := x + i+j
satisfies τpn det Fp (x) = 2n−1 det(M1 )2 2 +
p
1≤i,j≤n
2

j2
j=1 ζp

(τp x+1)1T (M1 M1T )−1 1 where M1 := ζpij 1≤i,j≤n has det(M1 ) =
by Lemma 3.3(a), and evaluates in cleared form to


Qn


 

p−3

 2 2 2 Bp − Ap x ,
p
det Fp (x) =
p−1



−2 2 x,

p≡1

(mod 4),

p≡3

(mod 4).


det(M ) = det(M )

(53)

In particular, comparing (53) with (13) reveals the structural identity det Fp (x) = 2(dβ + x d∆ )
for p ≡ 1 (mod 4).

2
(2− p )hp

(b) Sun Part (ii) difference matrix [7]: with v = wx − (y + 1)(z + 1) and εp
√
(A′p + Bp′ p)/2,
det A−
p (x, y, z, w) =


  ′
′

− Ap x − 2 Bp v,

p≡1

(mod 4),




p≡3

(mod 4).

2

p

2

x,

=

(54)

Notice that whenever p ≡ 5 (mod 8), p2 = −1, so 2 − p2 = 3, and by Theorem 1.3’s cubic
clearing law, A′p and Bp′ are always even, ensuring det A−
p (x, y, z, w) ∈ Z[x, y, z, w].


Proof of Proposition 5.1(a). For 1 ≤ i, j ≤ n, we have 1 ≤ i + j ≤ p − 1, so p ∤ (i + j); hence
Lemma 3.2(b) yields τp Fp (x) = 2M1 M1T + (τp x + 1)11T , where M1 = M diag(x1 , . . . , xn ) (xj =

Qn
2
ζpj ). By Lemma 3.3(a), det(M1 ) =
j=1 xj det(M ) = det(M ), and by Lemma 2.1 (rank-1),
P
2
τpn det Fp (x) = 2n−1 det(M )2 2 + (τp x + 1)αM1 where αM1 := 1T (M1 M1T )−1 1 = nj=1 x−2
j aj with
−1
aj = (M 1)j . Substituting (39) gives
n
c2p X
N (xj )
cp −1
cp
N
(x
)
=
−
αM1 =
·
−
x
j
j
′
(1 − xj )Q (xj )
p
p j=1 Q′ (xj )
j=1
n
X


1
1
+
xj
1 − xj

!

.

(X)
Because N (X) and Q(X) are monic of equal degree n, Lagrange interpolation gives N
Q(X) =
N (xj )
j=1 Q′ (xj )(X−xj ) . Evaluating at X = 0 (where N (0)/Q(0) = 1 by Lemma 3.3(a)) gives
Pn
Pn
N (xj )
N (xj )
N (1)
p
j=1 xj Q′ (xj ) = 0, while evaluating at X = 1 gives
j=1 (1−xj )Q′ (xj ) = Q(1) − 1 = c2p − 1. Hence
c2
αM1 = pp − 1, and
(p + c2p ) + τp x(c2p − p)
2 + (τp x + 1)αM1 =
.

1+

Pn

p

we have c2p

When p ≡ 3 (mod 4),
= −p, so p + c2p = 0, c2p − p = −2p, and τpn det Fp (x) =
−2h
2n−1 (−p)(p−3)/4 (−2τp x), yielding det Fp (x) = −2(p−1)/2 x. When p ≡ 1 (mod 4), c2p = pεp p ;
h

n−1
ε p
)2
multiplying the display above by 2 det(M
= p2 2(p−3)/2 τpp gives
τpn
det Fp (x) =
h

−h

" h

−h


p−3
εp p + εp p
2
p
2 2
− x εhp p − ε−h
=
p
p
τp

 

h

#

−h


p−3
2
2 2 B p − Ap x ,
p

 

using εp p + εp p = Bp τp and εp p − εp p = Ap (formalized in Lean 4, Pillar 4: chapman_F_collapse_
cleared_p_mod4_1).
14


6

Worked Numerical Witnesses (Explicit Sign Conventions)

We display three worked witnesses demonstrating every algebraic step, sign convention, and exact
rational check.
√
Example 6.1 (Worked Witness 1: p = 13 ≡ 5 (mod 8), Half-Integer
Unit ε13 = (3 + 13)/2). Here

2
n = 6, h13 = 1, (A13 , B13 ) = (3, 1) (32 − 13 · 12 = −4), 13
= −1, and 2(p−5)/2 = 16. Fixing Gauss’s
√
canonical sign τ13 = + 13 (Definition 3.1):
3
3
13
• c13 = 13·1−3τ
= 13
2
2 − 2 τ13 and Res(Q, N ) = +13 = 2197.

13
• det(M )2 = (−1) · 132 · τ13 · 3+τ
= −169 τ13 23 + 12 τ13 .
2
• By Theorem 1.1(i), (d0 , dα , dβ , dγ , d∆ ) = −16(−1, 7, 1, 2, −3) = (16, −112, −16, −32, 48). Thus
H13 (0) = 16, H13 (1) = −96, det L◦13 = −16, v2 (H13 (0)) = 4 = 13−5
(Regime I), and H13 (x, t) =
2
16(1 − 7x − t + 3xt).
• Evaluating the full nine-parameter matrix M13 (Cstd ) at
3/5 −2/7 5/3


4/9 −3/4
Cstd :=  1/2
−7/6 2/3 11/5




(55)

3 1
5704
2 4
gives det M13 (Cstd ) = 3631942
14175 (certificate C12), Sun slice det A13 ( 5 , 2 , − 7 , 9 ) = − 105 , corner
3 11
2
576
slice H13 ( 5 , 5 ) = − 25 , Chapman det F13 ( 3 ) = 32 (C20), and Sun Part (ii) with (x, y, z, w) =
√
′ = 10), yielding det A− = − 2783 (C22).
( 35 , − 21 , 23 , 47 ) invokes ε313 = 18 + 5 13 (A′13 = 36, B13
13
210

Example 6.2 (Worked Witness 2: p = 23 ≡ 7 (mod 8), Non-Trivial h(−23) = 3 and Mordell
k
1 P22
(3+1)/2 = +1, and
Sign σ23 = +1). Here n = 11, h(−23) = − 23
k=1 k
23 = 3, σ23 = (−1)
√
2(p−3)/2 = 1024. Fixing Gauss’s canonical sign τ23 = +i 23:
• c23 = +τ23 , Res(Q, N ) · c23 = −236 , and det(M )2 = (−23)5 = −6436343.
• By Theorem 1.1(ii), (d0 , dα , dβ , dγ , d∆ ) = 1024(−1, −2, 0, +1, +1). In particular, v2 (H23 (0)) =
10 = 23−3
(Regime II), det L◦23 = 0, and det(L23 + 1eT0 ) − det(L23 ) = +1024 detects h(−23) ≡ 3
2
(mod 4).
• At Cstd of (55), direct 11 × 11 elimination gives det M23 (Cstd ) = 7316864
(C14), matching
405
7 3
2 5
7
Theorem 1.1(ii) exactly; Sun Part (ii) at (x, y, z, w) = ( 11 , 4 , − 5 , 3 ) evaluates to det A−
23 = 11 = x
(C23).
Example 6.3 (Worked Witness 3: First Direct Bareiss hp > 1 Certifications at p = 229, 257, 401).
Using first-principles Lagrange–Gauss reduced binary quadratic form cycle enumeration and exact
fraction-free Bareiss integer elimination [1] on n × n matrices directly in Z (certificate √
C03):
• p = 229 ≡ 5 (mod 8) (114×114 matrix, h229 = 3, 14 reduced forms): ε229 = (15+ 229)/2 has
odd (A0 , B0 ) = (15, 1),
√ yet cubing clears half-integers via Theorem 1.3 to (A229 , B229 ) = (3420, 226)
3
(ε229 = 1710 + 113 229, a229 = 1710 ≡ 2 (mod 4)). Direct 114 × 114 Bareiss elimination
certifies H229 (0)/2112 = 2968, H229 (1)/2112 = −41946, det L◦229 /2112 = −226, dγ /2113 = −1, and
v2 (H229 (0)) = 115 = 229−5
+ 3 (Regime IIIb).
2
• p = 257 ≡ 1 (mod 8) (128 × 128 matrix, h257 = √
3, 18 reduced forms): (A0 , B0 ) = (32, 2),
(A257 , B257 ) = (32864, 2050) (ε3257 = 16432 + 1025 257, a257 ≡ 0 (mod 4)). Direct 128 × 128
Bareiss certifies H257 (0)/2126 = −28764, H257 (1)/2126 = 432358, det L◦257 /2126 = 2050, dγ /2127 =
+1, and v2 (H257 (0)) = 128 = 257−1
(Regime IIIa).
2
• p = 401 ≡ 1 (mod 8) (200 × 200 matrix, h401 = 5, 38 reduced
√ forms): (A0 , B0 ) = (40, 2),
5
(A401 , B401 ) = (102720200, 5129602) (ε401 = 51360100 + 2564801 401, a401 ≡ 0 (mod 4)). Direct
200×200 Bareiss certifies H401 (0)/2198 = −92460996, H401 (1)/2198 = 1759069006, det L◦401 /2198 =
5129602, dγ /2199 = +1, and v2 (H401 (0)) = 200 = 401−1
(Regime IIIa).
2

15


7

Standalone Pure-Init Lean 4.36.0 Mechanization and Trust
Boundary

To eliminate any ambiguity about what is machine-checked universally in Lean 4 versus proved
analytically in prose or certified on finite primes in Python, Table 1 states the exact Trust Boundary
of this paper.
Table 1: Explicit Verification Trust Boundary for ARR-2026-5PYF357CCN84DRP8 Version 2.
Verification Layer

Scope / Quantifier

Exact Statements Covered

A. Pure-Init
Lean 4.36.0

Universal
(∀p, A, B, x, y, z, w, n, k)

B. Inline Analytic
Proofs

Universal
(∀ prime p > 3)

C. Kernel &
Zero-Float Finite
Certificates

Finite exact instances
(5 ≤ p ≤ 401)

62 theorems in lean/LegendreDetCertificatesV2.lean (0
imports, 0 sorryAx, 0 Classical.choice, 0 ofReduceBool):
QuadOrder ring & norm multiplicativity, cubic half-integer clearing,
integer-unit parity & 2-adic dichotomy, Mat2/Mat3 det
multiplicativity & Sylvester, arbitrary-n cofactor detN
(upper-triangular/id/diag), full 9-parameter Cauchy–Binet
corner-zero rank-3 expansion & slices, cleared
P 2rational collapse for
p ≡ 1, 3 (mod 4) and Chapman Fp (x), 24
k = p(p − 1)(p + 1),
(2/p) mod-8 & discriminant signs, Mordell Z[i] phase.
Complete prose proofs in Sections 2–5: arbitrary-n Matrix
Determinant Lemma (Lemma 2.1), Galois Gauss-sum identity &
Rank-2 decomposition (Lemma 3.2), Lagrange partial fractions
(Theorem 3.4), Jacobsthal resultant Res(Q, N ) & det(M )2
(Theorem 4.2), citing only classical Dirichlet class-number
formulas [3, 13] and Gauss’s complex-embedding sign [5].
Lean kernel rfl checks: Legendre orthogonality & Jacobsthal sums
(p ≤ 29), Dirichlet h(−p) (p ≤ 59), direct det Lp (p ∈ {5, 7, 11, 13}),
landmark units up to p = 401. Python zero-float (AST=(0,0,0)):
all 53 consecutive primes 5 ≤ p ≤ 257 plus p = 401 via exact
Bareiss detZ & first-principles hp , h(−p); all 8 primes 5 ≤ p ≤ 29 in
full Q[ζp ]; 8 direct 9-param detQ up to p = 71.

7.1

Verbatim Lean 4.36.0 Theorem Signatures (All 62 Publicly Audited Theorems)

The standalone source lean/LegendreDetCertificatesV2.lean compiles cleanly under lean
-DwarningAsError=true with Lean 4.36.0 (lean-toolchain: leanprover/lean4:v4.36.0). Automated #print axioms auditing of every public theorem (scripts/audit_lean_axioms.py,
archived verbatim in data/lean_axioms_audit.txt) reports 62/62 theorems passing with 0
forbidden axioms (distinct axioms across all 62 theorems: only propext and Quot.sound, with
zero Classical.choice, zero sorryAx, and zero Lean.ofReduceBool). Below we display verbatim
the representative core theorem signatures across all six pillars (the full list of 62 theorem names
appears in Table 2):
-- Pillar 1: Cleared-Denominator Quadratic Order O_p & 2-Adic Dichotomy
theorem qNorm4_mul (p : Int) (z w : QuadOrder) :
qNorm4 p (qMulRaw p z w) = qNorm4 p z * qNorm4 p w
theorem qNorm4_powRaw (p : Int) (z : QuadOrder) (k : Nat) :
qNorm4 p (qPowRaw p z k) = (qNorm4 p z) ^ k
theorem qUnit_inv_neg4 (p A B : Int) (hNorm : A * A - p * (B * B) = -4) :
qMulRaw p <A, B> <-A, B> = <4, 0>
theorem qUnit_cube_cleared (p A B : Int) (hNorm : A * A - p * (B * B) = -4) :
A * (A * A) + 3 * p * (A * (B * B)) = 4 * (A * (A * A + 3)) /\
3 * (A * A) * B + p * (B * (B * B)) = 4 * (B * (A * A + 1))
theorem qUnit_cube_clears_half_integer (A B : Int) (hA : A % 2 = 1) :
(A * (A * A + 3)) % 2 = 0 /\ (B * (A * A + 1)) % 2 = 0
theorem qUnit_int_parity_law (p a b : Int) (hp : p % 4 = 1)
(hNorm : a * a - p * (b * b) = -1) : a % 2 = 0 /\ b % 2 = 1
theorem v2_dichotomy_int_mod4 (a b : Int) (ha : a % 2 = 0) (hb : b % 2 = 1) :

16


(2 * b - a) % 2 = 0 /\ ((2 * b - a) % 4 = 0 <-> a % 4 = 2) /\
((2 * b - a) % 4 = 2 <-> a % 4 = 0)
-- Pillar 2 & 3: Matrix Algebra, Arbitrary-n Cofactor detN, & Corner-Zero Rank-3
theorem m2_sylvester (A B : Mat2) :
m2Det (m2Add m2Id (m2Mul A B)) = m2Det (m2Add m2Id (m2Mul B A))
theorem detN_upper_tri {n : Nat} (A : Mat n)
(hUp : forall i j : Fin n, i.val < j.val -> A i j = 0) :
detN A = prodFin (fun i => A i i)
theorem master_gram_det_linear (al be ga de : Int) :
m3Det (cornerZeroGram al be ga de) = ga + de - al - be
theorem master_slice_sun4 (x y z w al be ga de : Int) :
let C : Mat3 := <x, z, 0, y, w, 0, 0, 0, 0>
let v := w * x - (y + 1) * (z + 1)
m3Det (m3Add m3Id (m3Mul C (cornerZeroGram al be ga de))) = -v + x * al
theorem master_slice_border_rs (r1 s1 al be ga de : Int) :
let C : Mat3 := <0, 0, s1, 0, 0, 0, r1, 0, 0>
m3Det (m3Add m3Id (m3Mul C (cornerZeroGram al be ga de))) =
1 + s1 * de + r1 * ga - (r1 * s1) * (al * be - ga * de)
-- Pillar 4, 5 & 6: Cleared Collapse, Sum-of-Squares, Mordell Phase, & Direct det L_p
theorem lagrange_forms_det_S_cancellation (p c2 tau : Int) :
(c2 * (1 + tau) - p) * tau - c2 * (tau * tau) = (c2 - p) * tau
theorem gram_consistency_cleared_p_mod4_1 (p A B : Int) (hNorm : A * A - p * (B * B) = -4) :
(p * B - 2 * A) * B - 4 = (-A) * (2 * B - A)
theorem sumSq_half_prime_identity (n : Nat) :
let p := 2 * n + 1; 24 * sumSq n = p * (p - 1) * (p + 1)
theorem mordell_gauss_phase (m : Nat) :
giPow <0, -1> (2 * m + 1) = <0, if (m + 1) % 2 = 0 then 1 else -1>
theorem direct_det_L_p13 :
detN (legendreMatrixL 13 6) = 16 /\ detN (legendreMatrixH1 13 6) = -96 /\
detN (legendreMatrixLcirc 13 5) = -16 /\
detN (legendreMatrixBorder 13 6) - detN (legendreMatrixL 13 6) = -32
theorem landmark_p401_h5_cert :
qNorm4 401 <40, 2> = -4 /\ qPowRaw 401 <20, 1> 5 = <51360100, 2564801> /\
qNorm4 401 <102720200, 5129602> = -4 /\
51360100 * 51360100 - 401 * (2564801 * 2564801) = -1

Table 2: Complete Inventory of All 62 Audited Pure-Init Lean 4.36.0 Theorems in the Standalone
Formalization.
Pillar

Count

Exact Public Theorem Names (Verified in data/lean_axioms_audit.txt)

1

14

2

10

3

9

4

11

5

9

6

9

qMulRaw_comm, qMulRaw_assoc, qConj_involutive, qConj_mul, qNorm4_conj, qNorm4_mul,
qNorm4_powRaw, qUnit_inv_neg4, qUnit_cube_cleared, qUnit_cube_clears_half_integer,
qUnit_cube_norm_neg4, qUnit_int_parity_law, v2_dichotomy_half_int, v2_dichotomy_int_
mod4
m2Det_mul, m2_mul_adj, m2_sylvester, vandermonde_3x3, sumFin_zero, sumFin_congr, detN_
upper_tri, detN_id, detN_diag, rank2_schur_det_identity
master_gram_det_linear, master_rank3_full_9param_expansion, master_slice_sun4,
master_slice_H_xt, master_slice_border_rs, master_slice_punctured_t, eq21_v_
parameter_identity, thm11_reduction_cleared_p_mod4_1, thm11_reduction_p_mod4_3
lagrange_forms_det_S_cancellation, eq22_to_eq24_general_identity, gram_consistency_
cleared_p_mod4_1, collapse_unit_product_cleared_p_mod4_1, collapse_eq26_cleared_p_
mod4_1, collapse_cross_xt_cleared_p_mod4_1, collapse_p_mod4_3_exact, mordell_gamma1_
collapse, chapman_F_cleared_bridge, chapman_F_collapse_cleared_p_mod4_1, H_xt_
extracts_Ap_Bp
six_mul_sumSq, sumSq_half_prime_identity, legendre_two_mod8_law, disc_sign_p_mod4_1,
disc_sign_p_mod4_3, mordell_gauss_phase, legendre_orthogonality_primes, jacobsthal_
sum_primes, dirichlet_imag_class_numbers_certified
direct_det_L_p5, direct_det_L_p7, direct_det_L_p11, direct_det_L_p13, cleared_units_
p5_to_p73, landmark_p229_h3_cert, landmark_p257_h3_cert, landmark_p401_h5_cert,
master_rank3_witness_p5

17


Zero-Float Certification Suite, Bareiss Atlas up to p = 401, and
Reproducibility

8

Our companion verifier src/verify_legendre_det_v2.py uses exclusively Python standard-library
exact integer (int) and rational (fractions.Fraction) arithmetic. Its built-in static AST auditor
verifies AST_AUDIT = (0, 0, 0): zero floating-point literals, zero ast.Div operators (all rational
inversions use exact numerator/denominator swaps, and all filesystem joins use Path.joinpath),
zero float() calls, and zero third-party numeric imports. Every JSON certificate is parsed with
strict duplicate-key, float-literal, and non-finite-constant rejection, and the suite is stress-tested by
75 unit, invariant, and adversarial forgery tests in tests/test_legendre_det_v2.py (pytest -W
error: 75/75 passing).
(a) Exact Bareiss Determinant Scaling (54 Primes)

10

6

p = 13, t = 1: −4x (slope shift +3)

p = 401, h401 = 5
p ≡ 3 (mod 4) (exact const.\ 2)

105
p=229 (h=3)
p=257 (h=3)

104
10

p = 13, t = 2: −1 − x

10

Hp(x, t)/2(p − 5)/2

Normalized |Hp(0)|/2(p − 5)/2

10

p = 13, t = 0: 1 − 7x

p=401 (h=5)

p ≡ 1 (mod 4), hp = 3
7

(b) Corner-Perturbed Hp(x, t) Extracting Ap, Bp
15

p ≡ 1 (mod 4), hp = 1

108

3

p = 23, t = 1: 2(−x − 1)

5

0

−5

102
101

−10

100
0

50

100

150

200

250

300

350

400

−2.0

−1.5

−1.0

−0.5

0.0

0.5

1.0

1.5

2.0

Parameter x

Odd prime p (all 53 primes 5 ≤ p ≤ 257 plus p = 401)

Figure 1: Exact Bareiss determinant scaling across all 54 certified odd primes (5 ≤ p ≤ 257 plus
p = 401, covering both p ≡ 1, 3 (mod 4) consistently) and the two-parameter corner-perturbed
surface Hp (x, t)/2(p−5)/2 directly extracting Bp and −Ap .

(a) Exact Three-Regime 2-Adic Dichotomy (Theorem 1.3)

(b) Certified Real Quadratic Regulators hpRp up to p = 401

hp

20.0

Regime I (Δv2 = 0): εp ∉ ℤ[√ p ]

5

Reference envelope √ p

17.5

Regime IIIa (Δv2 = 2): ap ≡ 0 (mod 4)

4

p=401 (h=5)

Regime IIIb (Δv2 ≥ 3): ap ≡ 2 (mod 4)
hp

Product hpRp = ln(εp )

Excess v2(Hp(0)) − (p − 5)/2

Regime II (Δv2 = 1): p ≡ 3 (mod 4)

p = 229 (h = 3, cubed into IIIb)

3

2

1

15.0
12.5
10.0

p=229 (h=3)
p=257 (h=3)

7.5
5.0
2.5

0

0.0
0

50

100

150

200

250

300

350

400

0

Odd prime p

50

100

150

200

250

300

350

400

Prime p ≡ 1 (mod 4)

Figure 2: (a) Empirical confirmation of Theorem 1.3’s disjoint three-regime 2-adic valuation dichotomy
across all 54 certified primes, highlighting p = 229 (h229 = 3) cubing from half-integer ε229 into
h
Regime IIIb (∆v2 = 3). (b) Certified real quadratic regulators hp Rp = ln(εp p ) up to p = 401
(h401 = 5).

18


(a) Mordell Border Sign & h(−p) Across p ≡ 3 (mod 4)
det(Lp)γ/2(p − 3)/2 = +1 (h(−p) ≡ 3 (mod 4))

Imaginary class number h(−p)

14

(b) Version 1 vs. Version 2 Certification Frontier
54

Direct exact det_Q
primes certified

det(Lp)γ/2(p − 3)/2 = −1 (h(−p) ≡ 1 (mod 4))

6

12

200

Max matrix order n
in direct det_Q

10

20

8

Full Q[zeta_p]
primes certified

8

2

6

62

Pure-Init Lean 4
audited theorems

4

18

75

Adversarial pytest
checks passing

2

Version 1
Version 2 (this work)

38

0
0

50

100

150

200

250

0

50

100

150

200

Verified count / dimension

Prime p ≡ 3 (mod 4) (all 28 primes 7 ≤ p ≤ 251)

Figure 3: (a) Exact Mordell border invariant dγ /2(p−3)/2 = (−1)(h(−p)+1)/2 paired with exact
imaginary class numbers h(−p) across all 28 primes p ≡ 3 (mod 4) with 7 ≤ p ≤ 251. (b) Scope
expansion from Version 1 to Version 2 across direct Bareiss detQ , matrix dimension n, full Q[ζp ]
verification, pure-Init Lean 4 theorems, and adversarial pytest checks.

Table 3: Selected Exact Bareiss Integer Determinant Atlas Rows from Certificates C01–C03 (All 53
Odd Primes 5 ≤ p ≤ 257 Plus p = 401 Verified; Showing Every Prime p ≤ 73 Plus All hp > 1 Real
Landmarks).
p

n

p mod 8

h

Ap (or σp )

Bp

H0 /s

H1 /s

det L◦p /s

v2 (H0 )

5
7
11
13
17
19
23
29
31
37
41
43
47
53
59
61
67
71
73

2
3
5
6
8
9
11
14
15
18
20
21
23
26
29
30
33
35
36

5
7
3
5
1
3
7
5
7
5
1
3
7
5
3
5
3
7
1

1
1
1
1
1
1
3
1
3
1
1
1
5
1
3
1
1
7
1

1
σ = −1
σ = −1
3
8
σ = −1
σ = +1
5
σ = +1
12
64
σ = −1
σ = −1
7
σ = +1
39
σ = −1
σ = +1
2136

1
—
—
1
2
—
—
1
—
2
10
—
—
1
—
5
—
—
250

−1
−1
−1
1
−4
−1
−1
3
−1
8
−44
−1
−1
5
−1
29
−1
−1
−1636

−4
−3
−3
−6
14
−3
−3
−16
−3
−42
238
−3
−3
−34
−3
−198
−3
−3
12342

−1
0
0
−1
2
0
0
−1
0
−2
10
0
0
−1
0
−5
0
0
250

0
2
4
4
8
8
10
12
14
19
20
20
22
24
28
28
32
34
36

I (∆v2 = 0)
II (∆v2 = 1)
II (∆v2 = 1)
I (∆v2 = 0)
IIIa (∆v2 = 2)
II (∆v2 = 1)
II (∆v2 = 1)
I (∆v2 = 0)
II (∆v2 = 1)
IIIb (∆v2 = 3)
IIIa (∆v2 = 2)
II (∆v2 = 1)
II (∆v2 = 1)
I (∆v2 = 0)
II (∆v2 = 1)
I (∆v2 = 0)
II (∆v2 = 1)
II (∆v2 = 1)
IIIa (∆v2 = 2)

229
257
401

114
128
200

5
1
1

3
3
5

3420
32864
102720200

226
2050
5129602

2968
−28764
−92460996

−41946
432358
1759069006

−226
2050
5129602

115
128
200

IIIb (∆v2 = 3, cubed)
IIIa (∆v2 = 2)
IIIa (∆v2 = 2)

Regime (Thm. 1.3)

Note: s = 2(p−5)/2 for p ≡ 1 (mod 4) and s = 2(p−3)/2 for p ≡ 3 (mod 4); h = hp for p ≡ 1 (mod 4) and h = h(−p)
for p ≡ 3 (mod 4). Complete 54-prime records are stored verbatim in data/verification_report.json.

19


Table 4: Complete Manifest of All 24 Canonical Zero-Float JSON Certificates (C01–C24) Verified by
src/verify_legendre_det_v2.py.
ID

Mode

Prime(s)

Exact Certified Output / Parameters

SHA-256 (16-hex)

C01
C02
C03
C04

Bareiss sweep
Bareiss sweep
Bareiss sweep
Full Q[ζp ]

5 ≤ p ≤ 73 (19)
79 ≤ p ≤ 199 (25)
211..257, 401 (10)
p = 5 (φ = 4)

a14de36a76c74e93
5e930070551a9e2c
c4fde0f3fb5f6a1d
0de6e600d362c484

C05
C06
C07
C08
C09
C10

Full Q[ζp ]
Full Q[ζp ]
Full Q[ζp ]
Full Q[ζp ]
Full Q[ζp ]
Full Q[ζp ]

p = 7 (φ = 6)
p = 11 (φ = 10)
p = 13 (φ = 12)
p = 17 (φ = 16)
p = 19 (φ = 18)
p = 23 (φ = 22)

C11

Full Q[ζp ]

p = 29 (φ = 28)

C12
C13
C14
C15
C16
C17
C18
C19
C20
C21

Master 9-param
Master 9-param
Master 9-param
Master 9-param
Master 9-param
Master 9-param
Master 9-param
Master 9-param
Chapman Fp (x)
Chapman Fp (x)

p = 13 (Cstd )
p = 17 (Cstd )
p = 23 (Cstd )
p = 29 (Calt )
p = 31 (Calt )
p = 41 (Cstd )
p = 47 (Calt )
p = 71 (Cstd )
p = 13 (x = 23 )
p = 23 (x = − 35 )

C22
C23
C24

Sun Part (ii)
Sun Part (ii)
Rank-3 Schur

p = 13
p = 23
6 × 6, k = 3

All 19 primes: H0 , H1 , det L◦p , dγ , hp /h(−p), Thm. 1.3
All 25 primes: H0 , H1 , det L◦p , dγ , hp /h(−p), Thm. 1.3
Incl. h229 = 3, h257 = 3, h401 = 5 (200 × 200 Bareiss)
All 9 cyclotomic checks; (x, t, r) = ( 43 , − 53 , 72 ),
det = − 1193
294
All 9 checks; (x, t, r) = (− 32 , 75 , − 34 ), det = 27
20
All 9 checks; (x, t, r) = ( 56 , − 47 , 35 ), det = − 13168
175
1 3
2
All 9 checks; (x, t, r) = ( 2 , 5 , − 3 ), det = − 208
15
All 9 checks; (x, t, r) = (− 53 , 23 , 45 ), det = − 9344
75
All 9 checks; (x, t, r) = ( 53 , − 12 , 14 ), det = − 4400
3
All 9 checks (h(−23) = 3); (x, t, r) = (− 13 , 54 , 25 ),
det = 1024
25
All 9 checks (half-int); (x, t, r) = ( 52 , − 34 , 13 ),
det = − 1334272
45
, det A = − 5704
, H = − 576
det M = 3631942
14175
105
25
50944
det M = − 59502976
,
det
A
=
, H = 1024
14175
105
25
det M = 7316864
, det A = − 215552
, H = − 22528
405
105
25
55525760
det M =
, det A = 104448, H = 98432
189
det M = 11894272
, det A = 94208
, H = 16896
105
3
det M = − 426629660672
, det A = 3682598912
1575
105
det M = − 360841216
(h(−47) = 5), det A = 24117248
945
3
(h(−71) = 7)
det M = 122756607770624
405
2
Exact Q[ζ13 ] identity & closed form: det F13 ( 3 ) = 32
Exact Q[ζ23 ] identity & closed form:
det F23 (− 35 ) = 6144
5
2783
(x, y, z, w) = ( 35 , − 12 , 23 , 74 ): det A−
13 = − 210
7
7 3
=
=x
(x, y, z, w) = ( 11 , 4 , − 52 , 53 ): det A−
23
11
Direct non-symmetric rational Lemma 2.1:
det = − 10003880597
2041200

8.1

642898425ff3931d
c7522a2792d0bdd2
3d2c5b0e5cd3d56b
88f781e02ce91ccc
b4639595a76f973d
0d1650bd3681b554
eba594f0d42118de
265d70090e269785
604ccf5e1a6a58a5
7e8b3598f5244953
2c2787378bd11c50
2197f2d09b6eae33
ab82a537ef118c05
a9e6bea68ecc2812
7b1b10abba70e420
d5fb7327cc5ee70a
647bdc6979433964
9d2e81c6444be8a9
a93604492a8605d7
9e519e7fe6f617e7

Reproducibility Commands and AI Assistance Disclosure

All artifacts are bundled directly in this AIRR.SCIENCE record under CC-BY-4.0 (manuscript
and figures), CC0-1.0 (metadata), and MIT (Lean 4, Python, and data). Independent end-to-end
verification from the bundle root requires five commands:
lean -DwarningAsError=true lean/LegendreDetCertificatesV2.lean
python scripts/audit_lean_axioms.py
python -m src.verify_legendre_det_v2 --ast-audit
python -m src.verify_legendre_det_v2 data/certificates
python -m pytest -W error tests/test_legendre_det_v2.py

AI Assistance Disclosure. Google Antigravity assisted with Lean 4.36.0 proof engineering,
zero-float Python certifier implementation, figure generation, and LaTeX drafting. All mathematical
derivations, theorem proofs, Lean axiom audits, certificate hashes, and visual inspections were
verified by the author, who takes full responsibility for every claim in this manuscript.

References
[1] Erwin H. Bareiss. Sylvester’s identity and multistep integer-preserving Gaussian elimination.
Mathematics of Computation, 22(103):565–578, 1968.
[2] Bruce C. Berndt, Ronald J. Evans, and Kenneth S. Williams. Gauss and Jacobi Sums. Canadian
Mathematical Society Series of Monographs and Advanced Texts. John Wiley & Sons, 1998.
[3] Zenon I. Borevich and Igor R. Shafarevich. Number Theory, volume 20 of Pure and Applied
Mathematics. Academic Press, 1966.
20


[4] Robin Chapman. Determinants of Legendre symbol matrices. Acta Arithmetica, 115(3):231–244,
2004.
[5] Henryk Iwaniec and Emmanuel Kowalski. Analytic Number Theory, volume 53 of Colloquium
Publications. American Mathematical Society, 2004.
[6] Roman Le Lan and Keqin Liu. Symmetric identities and determinants for matrices composed
of Legendre symbols, November 2026. Preprint, arXiv:2611.33667v1.
[7] Keqin Liu, Zhi-Wei Sun, and Li-Yuan Wang. On a determinant involving linear combinations
of Legendre symbols. Linear Algebra and its Applications, 754:216–237, 2026. arXiv:2408.07034;
published online 2026 (issue cover date Feb. 2027).
[8] Zhi-Wei Sun. Quadratic residues and related permutations and identities. Finite Fields and
Their Applications, 59:246–283, 2019.
[9] Zhi-Wei Sun. Problems and results on determinants involving Legendre symbols, 2024.
arXiv:2405.03626; accepted in Bull. Math. Soc. Sci. Math. Roumanie.
[10] Maxim Vsemirnov. On the evaluation of R. Chapman’s “evil determinant”. Linear Algebra and
its Applications, 436(10):4101–4106, 2012.
[11] Maxim Vsemirnov. On R. Chapman’s “evil determinant”: case p ≡ 1 (mod 4). Acta Arithmetica,
159(4):331–344, 2013.
[12] Li-Yuan Wang and Hai-Liang Wu. On certain determinants involving Legendre symbols. The
Ramanujan Journal, 58:43–56, 2022.
[13] Lawrence C. Washington. Introduction to Cyclotomic Fields, volume 83 of Graduate Texts in
Mathematics. Springer-Verlag, 2nd edition, 1997.

21

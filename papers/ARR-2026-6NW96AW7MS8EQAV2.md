# Resolution of the Conca-Iyengar-Nguyen-Romer Conjecture on the Backelin-Roos Property of Veronese Subrings and its Segre Counterpart

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6NW96AW7MS8EQAV2/](https://airr.science/papers/ARR-2026-6NW96AW7MS8EQAV2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6NW96AW7MS8EQAV2/ARR-2026-6NW96AW7MS8EQAV2-v1.pdf](https://airr.science/papers/ARR-2026-6NW96AW7MS8EQAV2/ARR-2026-6NW96AW7MS8EQAV2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6NW96AW7MS8EQAV2` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Backelin-Roos property, Veronese subrings, Segre products, Koszul algebras, Hilbert series, Conca-Iyengar-Nguyen-Romer conjecture, multisection formula, Bernstein polynomial certificate, commutative algebra, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.20/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266nw96aw7ms8eqav2.v1](https://n2t.net/ark:/77985/a1arr20266nw96aw7ms8eqav2.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Conca-Iyengar-Nguyen-Romer Conjecture on the Backelin-Roos Property of Veronese Subrings and its Segre Counterpart. AIRR.SCIENCE, ARR-2026-6NW96AW7MS8EQAV2 (v1). https://airr.science/papers/ARR-2026-6NW96AW7MS8EQAV2/

```bibtex
@article{arr_2026_6nw96aw7ms8eqav2,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Conca-Iyengar-Nguyen-Romer Conjecture on the Backelin-Roos Property of Veronese Subrings and its Segre Counterpart}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6NW96AW7MS8EQAV2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6NW96AW7MS8EQAV2/},
}
```

## Abstract

Conca, Iyengar, Nguyen, and Romer (Acta Math. Vietnam. 40 (2015), 353-374) identified the Veronese subrings S^(c) = k[x_1,...,x_n]^(c) with (n-3)(c-1) <= 3 and the two-factor Segre products S_{m,n} = k[x_1,...,x_m] # k[y_1,...,y_n] (1 <= m <= n) with (m-2)(n-3) <= 2 as algebras having the Backelin-Roos property over an algebraically closed field k of characteristic zero. They conjectured that their Veronese list is complete, observed empirically that every Veronese subring outside the list appears to violate their Hilbert-series non-negativity criterion (that F_R(z) = 1 - h_R(-z)/(1-z)^(codim R) must have non-negative coefficients), and noted that the same obstruction mechanism applies to Segre products. We prove this Hilbert-series equivalence unconditionally for all integers n, c >= 1 and all integers 1 <= m <= n, establishing both directions by elementary methods: (i) F^Ver_{n,c}(z) has all non-negative coefficients if and only if (n-3)(c-1) <= 3; (ii) F^Seg_{m,n}(z) has all non-negative coefficients if and only if (m-2)(n-3) <= 2. The key mechanism is a real-evaluation criterion: if every coefficient of F_R(z) is non-negative, then h_R(-t) <= (1-t)^(codim R) for every t in [0, 1) and h_R(-1) <= 0 whenever codim R >= 1. Even when h_R(-1) <= 0, interior sign oscillations of h_R(-t) violate this bound. For Veronese subrings with n(c-1) >= 4c, evaluating the exact multisection formula at the phase-aligned point u_* = sin(2*pi*k/n)/sin(pi/c + 2*pi*k/n) with k = floor(n(c-1)/(4c)) yields h^Ver_{n,c}(-u_*^c) > 1 >= (1-u_*^c)^(codim S^(c)) uniformly in every dimension. For Segre products with 4 <= m <= n and (m,n) != (4,4), evaluating at t_* = 10/((m-1)(n-1)) and truncating at degree 7 reduces the inequality to a bidegree-(6,6) Bernstein certificate with minimum coefficient 461/2646 > 1/11 > (1-t_*)^((m-1)(n-1)). Combining these theorems with Backelin-Froberg (1985) and Conca-Iyengar-Nguyen-Romer (2015) settles the completeness conjecture in full: over any field of arbitrary characteristic, no Veronese subring with (n-3)(c-1) > 3 and no Segre product with (m-2)(n-3) > 2 has the Backelin-Roos property; over an algebraically closed field of characteristic zero, these hyperbolas give exact necessary and sufficient characterizations (and for c = 2, n <= 6 is exact over every field). Selected algebraic and combinatorial identities, integer inequalities, and the complete denominator-cleared Bernstein certificate are formalized in pure-Init Lean 4.36.0; exact rational scripts, high-precision calculations, and automated tests provide additional verification.

## Full Text

AIRR.SCIENCE · ARR-2026-6NW96AW7MS8EQAV2 v1 [Mathematics] 18 Dec 2026

Resolution of the Conca-Iyengar-Nguyen-Römer
Conjecture on the Backelin-Roos Property of Veronese
Subrings and its Segre Counterpart
Lluis Eriksson
Independent Researcher, editor@airr.science

December 2026
Abstract
Conca, Iyengar, Nguyen, and Römer (Acta Math. Vietnam. 40 (2015), 353-374) identified
the Veronese subrings S (c) = k[x1 , . . . , xn ](c) with (n − 3)(c − 1) ≤ 3 and the two-factor Segre
products Sm,n = k[x1 , . . . , xm ]#k[y1 , . . . , yn ] (1 ≤ m ≤ n) with (m − 2)(n − 3) ≤ 2 as algebras
having the Backelin-Roos property over an algebraically closed field k of characteristic zero.
They conjectured that their Veronese list is complete, observed empirically that every Veronese
subring outside the list appears to violate their Hilbert-series non-negativity criterion (that
FR (z) = 1 − hR (−z)/(1 − z)codim R must have non-negative coefficients), and noted that the
same obstruction mechanism applies to Segre products.
We prove this Hilbert-series equivalence unconditionally for all integers n, c ≥ 1 and all
integers 1 ≤ m ≤ n, establishing both directions by elementary methods:
Ver
(i) Fn,c
(z) has all non-negative coefficients if and only if (n − 3)(c − 1) ≤ 3;
Seg
(ii) Fm,n (z) has all non-negative coefficients if and only if (m − 2)(n − 3) ≤ 2.
The key mechanism is a real-evaluation criterion: if every coefficient of FR (z) is non-negative,
then hR (−t) ≤ (1 − t)codim R for every t ∈ [0, 1) and hR (−1) ≤ 0 whenever codim R ≥ 1. Even
when hR (−1) ≤ 0, interior sign oscillations of hR (−t) violate this bound. For Veronese subrings
with n(c − 1) ≥ 4c, evaluating the exact multisection formula at the phase-aligned point u∗ =
c
c codim S (c)
sin(2πk/n)/ sin(π/c + 2πk/n) with k = ⌊n(c − 1)/(4c)⌋ yields hVer
n,c (−u∗ ) > 1 ≥ (1 − u∗ )
uniformly in every dimension. For Segre products with 4 ≤ m ≤ n and (m, n) ̸= (4, 4), evaluating
at t∗ = 10/((m − 1)(n − 1)) and truncating at degree 7 reduces the inequality to a bidegree(6, 6) Bernstein certificate with minimum coefficient 461/2646 > 1/11 > (1 − t∗ )(m−1)(n−1) .
Combining these theorems with Backelin-Fröberg (1985) and Conca-Iyengar-Nguyen-Römer
(2015) settles the completeness conjecture in full: over any field of arbitrary characteristic, no
Veronese subring with (n − 3)(c − 1) > 3 and no Segre product with (m − 2)(n − 3) > 2 has the
Backelin-Roos property; over an algebraically closed field of characteristic zero, these hyperbolas
give exact necessary and sufficient characterizations (and for c = 2, n ≤ 6 is exact over every
field). Selected algebraic and combinatorial identities, integer inequalities, and the complete
denominator-cleared Bernstein certificate are formalized in pure-Init Lean 4.36.0; exact rational
scripts, high-precision calculations, and automated tests provide additional verification.

1

Introduction

L
Let k be a field and let R = i≥0 Ri be a standard graded k-algebra with R0 = k. A central
question in homological commutative algebra is determining when every finitely generated graded
R-module has a rational Poincaré series with a common denominator (the “good” property of Roos
[9]). One of the strongest structural mechanisms guaranteeing this property is the Backelin-Roos
property: R is said to have the Backelin-Roos property if there exist a standard graded complete
intersection Q and a surjective Golod homomorphism Q → R [2, 5]. When R is Koszul and has the
Backelin-Roos property, every finitely generated graded R-module has finite linearity defect (so R
is absolutely Koszul in the sense of Herzog and Iyengar [6]), and hence a rational Poincaré series
with a universal denominator.
1


In their foundational L
study [5], Conca, Iyengar, Nguyen, and Römer investigated which
Veronese subrings S (c) = m≥0 Smc of the standard graded polynomial ring S = k[x1 , . . . , xn ]
(regraded so that (S (c) )m = Smc , with n, c ≥ 1) and which two-factor Segre products Sm,n =
k[x1 , . . . , xm ]#k[y1 , . . . , yn ] (1 ≤ m ≤ n) possess the Backelin-Roos property. Using general hyperplane sections and Gorenstein Artinian reductions of socle degree 3, they proved that over an
algebraically closed field k of characteristic 0:
 S (c) has the Backelin-Roos property whenever c = 1, or n ≤ 3, or (n = 4, c ≤ 4), or
(n ≤ 6, c = 2) ([5, Corollary 5.4], and over any field k when c = 2 by [5, Corollary 5.6]);
 Sm,n (1 ≤ m ≤ n) has the Backelin-Roos property whenever m ≤ 2, or (m = 3, n ≤ 5), or
(m, n) = (4, 4) ([5, Proposition 5.9]).
Observe that for integers n, c ≥ 1, the positive Veronese list is defined by the single integer hyperbola
(n − 3)(c − 1) ≤ 3,

(1)

while for integers 1 ≤ m ≤ n, the positive Segre list is defined by the integer hyperbola
(m − 2)(n − 3) ≤ 2.

(2)

On the negative side, Conca, Iyengar, Nguyen, and Römer proved a general numerical obstruction
([5, Proposition 3.12]): if R is a standard graded Koszul k-algebra with the Backelin-Roos property,
codimension C = codim R, and h-polynomial hR (z), then the formal power series
∞

FR (z) := 1 −

X
hR (−z)
bN (R) z N ∈ Z[[z]]
=
C
(1 − z)

(3)

N =0

must have all coefficients bN (R) ≥ 0. As a consequence ([5, Corollary 3.13]), if R is not a
complete intersection and hR (z) = (1 + z)s g(z) with g(−1) ̸= 0, then g(−1) < 0; in particular,
hR (−1) ≤ 0. Using the elementary inequality hR (−1) > 0, they ruled out the minimal boundary
cases (n, c) ∈ {(7, 2), (5, 3), (5, 4)} ∪ {(4, c) : c ≥ 5} ([5, Lemma 5.7]) and (m, n) ∈ {(3, 6), (4, 5)}.
Because every other excluded pair contains one of these minimal pairs as an algebra retract,
they conjectured in the abstract of [5] that their positive list of Veronese subrings with the
Backelin-Roos property is complete, and noted after [5, Proposition 5.9] that the same retract
argument applies to Segre products. However, whether the Backelin-Roos property passes to
algebra retracts ([5, Question 3.11]) remained open, and even the full residual obstruction of [5,
Corollary 3.13] fails to detect pairs where hR (−1) < 0 (so s = 0 and g(−1) = hR (−1) < 0):
for instance, hVer
6,7 (−1) = −521 < 0, although direct series expansion still produces a negative
coefficient b121 ≈ −1.5994 × 10152 in (3). This led Conca, Iyengar, Nguyen, and Römer to remark
([5, Remark 5.8]) that computational evidence suggests the only Veronese algebras satisfying [5,
Proposition 3.12] are those in (1).
Subsequently, Nguyen [8] introduced a syzygy-propagation criterion combined with Macaulay2
searches to classify absolutely Koszul Segre products in characteristic 0 ([8, Theorem 1.5]) and rule
out absolute Koszulness for Veronese subrings with c = 2 (n ≥ 7), c ∈ {3, 4} (n ≥ 5), and c = 5
(n ≥ 4) in characteristic 0 ([8, Theorem 1.4]), leaving n ≥ 4, c ≥ 6 open for absolute Koszulness.
For the Backelin-Roos property, while [5] had already excluded the boundary family (4, c ≥ 5) and
isolated examples such as (6, 7), a general classification across the remaining excluded (n, c) region
(and in arbitrary characteristic), as well as the full Hilbert-series characterization of [5, Remark 5.8]
and its Segre counterpart, remained unresolved.

Main results
In this paper we completely resolve the Conca-Iyengar-Nguyen-Römer completeness conjecture
for Veronese subrings, the Hilbert-series obstruction observation of [5, Remark 5.8], and the
corresponding Segre-product classification, bypassing [5, Question 3.11] entirely and working
uniformly in every dimension and every characteristic.
2


P
Throughout, for a polynomial h(z) = dj=0 hj z j , we adopt the convention hj = 0 for all j > d.

Pn−1
Ver = n+c−1 − n and hVer (z) =
i
For integers n, c ≥ 1, let Cn,c
n,c
i=0 hi z be the codimension and
c
(c)
(c)
(c)
h-polynomial of S = k[x1 , . . . , xn ] (with standard regrading (S )m = Smc ), where

∞ 
X
hVer
n − 1 + mc m
n,c (z)
HS (c) (z) =
z =
,
n−1
(1 − z)n
m=0


i
X
n
i−j n − 1 + jc
hi =
.
(−1)
n−1
i−j

(4)

j=0

Seg
For integers 1 ≤ m ≤ n, let Cm,n
= (m−1)(n−1) and hSeg
m,n (z) be the codimension and h-polynomial
of Sm,n = k[x1 , . . . , xm ]#k[y1 , . . . , yn ], where

HSm,n (z) =


∞ 
X
m−1+j
n−1+j
m−1

j=0

hSeg
m,n (z) =

m−1
X
i=0

m−1
i


n−1

n−1 i
z.
i

zj =

hSeg
m,n (z)
,
(1 − z)m+n−1
(5)

Seg
Seg
Ver
Both hVer
n,c (z) and hm,n (z), together with the codimensions Cn,c and Cm,n , are independent of the
base field k.

Theorem 1.1 (Complete Hilbert-series characterization for Veronese subrings). Let n, c ≥ 1 be
Ver
Ver (z) = 1 − hVer (−z)/(1 − z)Cn,c
Ver (z) is
integers, and let Fn,c
∈ Z[[z]]. Then every coefficient of Fn,c
n,c
non-negative if and only if (n − 3)(c − 1) ≤ 3.
Theorem 1.2 (Complete Hilbert-series characterization for Segre products). Let 1 ≤ m ≤ n be
Seg
(m−1)(n−1) ∈ Z[[z]]. Then every coefficient of
integers, and let Fm,n
(z) = 1 − hSeg
m,n (−z)/(1 − z)
Seg
Fm,n (z) is non-negative if and only if (m − 2)(n − 3) ≤ 2.
Since S (c) and Sm,n are standard graded Koszul algebras over every field k by Backelin and
Fröberg [1] (see also [3]), combining Theorems 1.1 and 1.2 with [5, Proposition 3.12, Corollary 5.4,
Corollary 5.6, and Proposition 5.9] yields the complete resolution of the Conca-Iyengar-NguyenRömer conjecture and its Segre counterpart:
Corollary 1.3 (Resolution of the Conca-Iyengar-Nguyen-Römer conjecture). Let k be a field.
(a) (Arbitrary characteristic, negative direction.) For every field k (of any characteristic), if
n, c ≥ 1 satisfy (n − 3)(c − 1) > 3, then k[x1 , . . . , xn ](c) does not have the Backelin-Roos
property; if 1 ≤ m ≤ n satisfy (m − 2)(n − 3) > 2, then Sm,n does not have the Backelin-Roos
property.
(b) (Algebraically closed fields of characteristic 0, exact classification.) If k is algebraically closed
with char k = 0, then k[x1 , . . . , xn ](c) (n, c ≥ 1) has the Backelin-Roos property if and only
if (n − 3)(c − 1) ≤ 3, and Sm,n (1 ≤ m ≤ n) has the Backelin-Roos property if and only if
(m − 2)(n − 3) ≤ 2.
(c) (Quadratic Veronese subrings over arbitrary fields.) For every field k (of any characteristic)
and every integer n ≥ 1, the second Veronese subring k[x1 , . . . , xn ](2) has the Backelin-Roos
property if and only if n ≤ 6.
The paper is organized as follows. Section 2 proves the real-evaluation criterion (Proposition 2.1)
and the elementary positive-side identities (Lemma 2.2). Section 3 proves Theorem 1.1 via the
phase-aligned multisection construction. Section 4 proves Theorem 1.2 via the t∗ = 10/C evaluation
and the bidegree-(6, 6) Bernstein certificate. Section 5 summarizes the exact verification tables,
computational audit, and pure-Init Lean 4.36.0 formalization. Appendix A records the complete
28-entry symmetric Bernstein certificate and exact reproduction instructions.

3


2

Real-evaluation obstruction and positive-side identities

The key conceptual insight behind both Theorems 1.1 and 1.2 is that non-negativity of all Taylor
coefficients of 1 − h(−z)/(1 − z)C forces a pointwise upper bound across the entire real interval
[0, 1), not merely at the endpoint t = 1.
P
Proposition 2.1 (Real-evaluation criterion). Let h(z) = dj=0 hj z j ∈ Z[z] satisfy h(0) = 1, let
C ∈ Z≥0 , and expand
∞
X
h(−z)
Fh,C (z) := 1 −
=
bN z N ∈ Z[[z]].
(1 − z)C
N =0

If bN ≥ 0 for all N ≥ 0, then:
(a) h(−t) ≤ (1 − t)C for every real number t ∈ [0, 1);
(b) if C ≥ 1, then h(−1) ≤ 0.
Contrapositively, if either (i) C ≥ 1 and h(−1) > 0, or (ii) there exists t∗ ∈ (0, 1) with h(−t∗ ) >
(1 − t∗ )C , then Fh,C (z) has at least one strictly negative coefficient bN < 0 (with N ≥ 1, and N ≥ 2
whenever h1 = C).
Proof. For C = 0, Fh,0 (z) = 1 − h(−z) is a polynomial, so bN ≥ 0 for all N gives 1 − h(−t) =
Pd
N
N =0 bN t ≥ 0 for all t ∈ [0, 1). Now assume C ≥ 1 and fix t ∈ [0, 1). The binomial series
−C

(1 − t)


∞ 
X
m+C −1 m
=
t
C −1
m=0

P
converges absolutely. Multiplying by the finite polynomial h(−t) = dj=0 (−1)j hj tj yields the
absolutely convergent Cauchy product




min(N,d)
∞
∞
X
X
X
h(−t)
N −j+C −1  N
j

=
bN tN .
(−1) hj
t =1−
(1 − t)C
C −1
N =0

j=0

N =0

P
N ≥ 0.
Since bN ≥ 0 and tN ≥ 0 for every N ≥ 0, we obtain 1 − h(−t)/(1 − t)C = ∞
N =0 bN t
Multiplying by (1−t)C > 0 gives h(−t) ≤ (1−t)C , proving (a). Letting t → 1− and using continuity
of the polynomial h(−t) together with limt→1− (1 − t)C = 0 (as C ≥ 1) gives h(−1) ≤ 0, proving
(b). Finally, b0 = 1 − h0 = 0 and b1 = h1 − C, so any strictly negative bN satisfies N ≥ 1, and
N ≥ 2 whenever h1 = C.
We next collect the elementary positive-side coefficient identities needed for the “if” directions
of Theorems 1.1 and 1.2.
P
Lemma 2.2 (Positive-side closed-form non-negativity). Let h(z) = dj=0 hj z j ∈ Z[z] satisfy h0 = 1
and h1 = C ∈ Z≥0 , and let bN = [z N ](1 − h(−z)/(1 − z)C ). Then b0 = b1 = 0, and bN ≥ 0 for all
N ≥ 2 in each of the following cases:
(a) C = 0 and h(z) = 1 (where bN = 0 for all N ≥ 0);
(b) C ≥ 1 and h(z) = 1 + Cz, for which


N + C − 2 (C − 1)(N − 1)
bN =
≥0
(N ≥ 2);
C −1
N
(c) C ≥ 2 and h(z) = 1 + Cz + h2 z 2 with h2 ≤ C − 1, for which writing D = C − 1 − h2 ≥ 0 and
m = N − 2 ≥ 0 gives, for every N ≥ 2,


N + C − 3 Dm2 + ((C − 1)(C − 2) + 3D)m + ((C − 1)(C − 2) + 2D)
bN =
≥ 0;
C −1
N (N − 1)

4


(d) C ≥ 4 and h(z) = 1 + Cz + Cz 2 + z 3 , for which b2 = C2 − C > 0 and


N + C − 4 (C − 1)(C − 3)(N + C − 2)
bN =
>0
(N ≥ 3).
C −1
N (N − 2)
Proof. Part (a) is immediate. For C ≥ 1, the binomial coefficient identity

 
 Qd−1
N −r+C −1
N −d+C −1
s=r (N − s + C − 1)
=
Qd−1
C −1
C −1
s=r (N − s)

reduces bN to a rational multiple of N −d+C−1
for N ≥ d. For (b) (d = 1, N ≥ 2),
C−1

 

N +C −2
N +C −1
bN = C
−
C −1
C −1


N + C − 2 CN − (N + C − 1)
N + C − 2 (C − 1)(N − 1)
=
=
≥ 0.
C −1
N
N
C −1

+C−3
For (c) (d = 2, N = m + 2 ≥ 2), factoring N C−1
/(N (N − 1)) yields numerator
P2 (C, h2 , m) = −(m + C + 1)(m + C) + C(m + 2)(m + C) − h2 (m + 2)(m + 1)


= Dm2 + (C − 1)(C − 2) + 3D m + (C − 1)(C − 2) + 2D ≥ 0,
since C ≥ 2, D = C
direct
 − 1 − h2 ≥ 0, and m ≥ 0. For (d) (d = 3),
 check gives b2 =
C
N +C−4
C+1
2
C − 2 − C = 2 − C = C(C − 3)/2 > 0. For N ≥ 3, factoring C−1 /(N (N − 1)(N − 2))
yields numerator
P3 (C, N ) = −(N + C − 1)(N + C − 2)(N + C − 3) + CN (N + C − 2)(N + C − 3)
− CN (N − 1)(N + C − 3) + N (N − 1)(N − 2)
= (C − 1)(C − 3)(N − 1)(N + C − 2) > 0.
Canceling the common factor N − 1 > 0 yields the stated formula.

3

Proof of Theorem 1.1 (Veronese subrings)

3.1

Hyperbola equivalence and positive direction

Lemma 3.1. For integers n, c ≥ 1, (n − 3)(c − 1) ≤ 3 holds if and only if at least one of the
following holds: c = 1, n ≤ 3, (n = 4 and c ≤ 4), or (n ≤ 6 and c = 2).
Proof. If c = 1 or n ≤ 3, then (n − 3)(c − 1) ≤ 0 ≤ 3. For n = 4, (4 − 3)(c − 1) ≤ 3 ⇐⇒ c ≤ 4.
For n ≥ 5 and c ≥ 2, we have (n − 3)(c − 1) ≥ 4 unless c = 2 and n ∈ {5, 6}, in which case
(n − 3)(c − 1) ∈ {2, 3}.
Proof of the “if ” direction of Theorem 1.1. Assume (n − 3)(c − 1) ≤ 3. By Lemma 3.1, we verify
every case directly via Lemma 2.2:
Ver = 0 and hVer (z) = 1, covered by Lemma 2.2(a).
 c = 1 (any n ≥ 1) or n = 1 (any c ≥ 1): Cn,c
n,c
Ver = c − 1 ≥ 1 and hVer (z) = 1 + (c − 1)z, covered by Lemma 2.2(b).
 n = 2, c ≥ 2: C2,c
2,c

Ver = c+2 − 3 = (c − 1)(c + 4)/2 ≥ 3 and hVer (z) = 1 + C Ver z + h z 2 where
 n = 3, c ≥ 2: C3,c
2
3,c
3,c
2
Ver = (c − 1)(c − 2)/2. Thus D = C Ver − 1 − h = 3c − 4 ≥ 2 > 0, covered by
h2 = c2 − 1 − C3,c
2
3,c
Lemma 2.2(c).
2
 (n, c) ∈ {(4, 2), (5, 2), (4, 3)}: direct evaluation of (4) gives hVer
4,2 (z) = 1+6z+z (C = 6, D = 4),
2
Ver
2
hVer
5,2 (z) = 1 + 10z + 5z (C = 10, D = 4), and h4,3 (z) = 1 + 16z + 10z (C = 16, D = 5), all
covered by Lemma 2.2(c).
2
3
 (n, c) ∈ {(4, 4), (6, 2)}: direct evaluation of (4) gives hVer
4,4 (z) = 1 + 31z + 31z + z (C = 31)
Ver
2
3
and h6,2 (z) = 1 + 15z + 15z + z (C = 15), both covered by Lemma 2.2(d).
Hence bN ≥ 0 for all N ≥ 0 whenever (n − 3)(c − 1) ≤ 3.
5


3.2

Negative direction via phase-aligned multisection

We first record the exact partition of the obstructed region (n − 3)(c − 1) > 3.
Lemma 3.2. Let n, c ≥ 1 be integers satisfying (n − 3)(c − 1) > 3. Then n ≥ 4, c ≥ 2, and either
(1) n(c − 1) < 4c, which holds if and only if (n, c) ∈ {(7, 2), (5, 3), (5, 4)} ∪ {(4, c) : c ≥ 5}; or
(2) n(c − 1) ≥ 4c (in which case n ≥ 5 and c ≥ 2).
Proof. Since (n − 3)(c − 1) > 3, we have c ≥ 2 and n ≥ 4. If n ≥ 8, then n(c − 1) ≥ 8(c − 1) =
4c + 4(c − 2) ≥ 4c. For n = 7, 7(c − 1) < 4c ⇐⇒ 3c < 7 ⇐⇒ c = 2. For n = 6,
6(c − 1) < 4c ⇐⇒ c = 2, excluded by (6 − 3)(2 − 1) = 3 ̸> 3. For n = 5, 5(c − 1) < 4c ⇐⇒ c ≤ 4,
and (5 − 3)(c − 1) > 3 ⇐⇒ c ≥ 3, giving (5, 3) and (5, 4). For n = 4, 4(c − 1) < 4c always and
(4 − 3)(c − 1) > 3 ⇐⇒ c ≥ 5.
Roots-of-unity multisection and root-location properties of Veronese h-polynomials have been
studied extensively in algebraic combinatorics, notably by Brenti and Welker [4] and Jochemko [7].
Our contribution in Case (2) below is an explicit, uniform phase-aligned evaluation on the standard
Veronese multisection formula that forces hVer
n,c (−t∗ ) > 1 across the entire two-parameter regime
n(c − 1) ≥ 4c.
Lemma 3.3 (Veronese multisection identity). For all integers n, c ≥ 1 and every real number
u ∈ [0, 1],
c−1
(1 + uc )n X
1
c
 .
hVer
(−u
)
=
(6)
n,c
iπ(2r+1)/c n
c
1
−
ue
r=0
Proof. Let ωr = eiπ(2r+1)/c for 0 ≤ r ≤ c − 1. Since ωrc = −1 and the ratios ωr /ω0 = e2πir/c run
over all c-th roots of unity, for every integer k ≥ 0 we have
(
c−1
c−1
(−1)m if k = mc for some m ∈ Z≥0 ,
1X k
eiπk/c X 2πirk/c
ωr =
e
=
c
c
0
if c ∤ k.
r=0
r=0
 k k
P
n−1+k
For any real u ∈ [0, 1), expanding (1 − uωr )−n = ∞
k=0
n−1 ωr u (absolutely convergent since
|uωr | = u < 1) and averaging over r = 0, . . . , c − 1 gives


c−1
∞
c
X
hVer
1X
1
n,c (−u )
m n − 1 + mc
mc
c
=
(−1)
u
=
H
(−u
)
=
.
(c)
S
c
(1 − uωr )n
n−1
(1 + uc )n
r=0

m=0

Multiplying both sides by (1 + uc )n establishes (6) for u ∈ [0, 1). Because ωr ̸= 1 for every
0 ≤ r ≤ c − 1, both sides are continuous functions of u on [0, 1], so (6) holds at u = 1 as well.
Lemma 3.4 (Phase-aligned integer bound). Let n ≥ 5 and c ≥ 3 be integers satisfying n(c−1) ≥ 4c,
and set k = ⌊n(c − 1)/(4c)⌋. Then k ≥ 1 and 12k ≥ n.
Proof. Since n(c − 1) ≥ 4c, we immediately have k ≥ 1. If n ≤ 12, then 12k ≥ 12 ≥ n. Since c ≥ 3,
we have 3(c − 1) ≥ 2c, so n(c − 1)/(4c) ≥ n/6. If 13 ≤ n ≤ 17, then n(c − 1)/(4c) ≥ 13/6 > 2, so
k ≥ 2 and 12k ≥ 24 > 17 ≥ n. If n ≥ 18, then k + 1 > n(c − 1)/(4c) ≥ n/6, so 12(k + 1) > 2n, i.e.,
12k > 2n − 12 = n + (n − 12) > n.
Ver =
Proof of the “only if ” direction of Theorem 1.1. Assume (n − 3)(c − 1) > 3. Note that Cn,c


n+c−1
− n ≥ 52 − 4 = 6 ≥ 1. By Lemma 3.2, we consider two cases.
c

Case 1: n(c − 1) < 4c. By Lemma 3.2(1), (n, c) is one of (7, 2), (5, 3), (5, 4), or (4, c) with c ≥ 5.
Ver
Direct computation from (4) (matching [5, Lemma 5.7]) gives hVer
7,2 (−1) = 8 > 0, h5,3 (−1) = 11 > 0,

6


hVer
5,4 (−1) = 56 > 0, and for all c ≥ 1,


 


c+3
2c + 3
c+3
Ver
h4,c (−1) = 1 −
−4 +
−4
+6
3
3
3


3c + 3
2c + 3
c+3
1
−
−4
+6
− 4 = (c − 4)(c2 + 4c − 6),
3
3
3
3
Ver (z) has a strictly negative
which is strictly positive for all c ≥ 5. Proposition 2.1(b) implies that Fn,c
coefficient.

Case 2: n(c − 1) ≥ 4c. Define


n(c − 1)
π  πi
k :=
≥ 1,
α := ∈ 0,
,
4c
c
2

β :=

2πk
,
n

u∗ :=

sin β
,
sin(α + β)

t∗ := uc∗ .

Since 1 ≤ k ≤ n(c − 1)/(4c), we have 0 < β ≤ π(c−1)
= π2 − α2 , whence
2c
0<β <α+β ≤

π α
3π
+ ≤
<π
2
2
4

and

α + β ≤ π − β.

Consequently 0 < sin β ≤ sin(α + β), so u∗ ∈ (0, 1] and t∗ = uc∗ ∈ (0, 1]. We will prove that
hVer
n,c (−t∗ ) > 1.

(7)

Once (7) is established, there are two possibilities for u∗ : if u∗ = 1, then t∗ = 1 and hVer
n,c (−1) > 1 > 0,
Ver
so Proposition 2.1(b) gives a strictly negative coefficient in Fn,c (z); if u∗ < 1, then t∗ ∈ (0, 1) and
Ver

Cn,c
Ver (z).
hVer
, so Proposition 2.1(a) gives a strictly negative coefficient in Fn,c
n,c (−t∗ ) > 1 > (1 − t∗ )
To prove (7), observe first the exact complex identity

1 − u∗ e±iα =

sin(α + β) − sin β(cos α ± i sin α)
sin α(cos β ∓ i sin β)
=
= d0 e∓iβ ,
sin(α + β)
sin(α + β)

where d0 := sin α/ sin(α + β) > 0. Since nβ = 2πk ∈ 2πZ, the conjugate pair r = 0 (θ0 = α) and
r = c − 1 (θc−1 = 2π − α) in Lemma 3.3 contributes

1
1
e2πik + e−2πik = 2d−n
+
= d−n
0 .
0
iα
n
−iα
n
(1 − u∗ e )
(1 − u∗ e )

(8)

Subcase 2a: c = 2 (hence n ≥ 8). There are no remaining terms (r ∈ {0, 1} exhausts the sum in
(6)). Here α = π/2, sin(α + β) = cos β, u∗ = tan β, and d0 = 1/ cos β, so 1 + u2∗ = 1/ cos2 β and

n
(1 + u2∗ )n
1
−n
Ver
hn,2 (−t∗ ) =
· 2d0 =
> 1,
2
cos β
since 0 < β ≤ π/4. This proves (7) for c = 2.
Subcase 2b: c ≥ 3 (hence n ≥ 5). By Lemma 3.4, 12k ≥ n, so β = 2πk/n ≥ π/6. Combined
with α ≤ π/3 and β ≤ π2 − α2 , we obtain
π α
2π
5π
π
≤β <α+β ≤ + ≤
<
,
6
2
2
3
6
and therefore sin β ≥ 1/2 and sin(α + β) ≥ 1/2.
For each 1 ≤ r ≤ c − 2, let θr = (2r + 1)α and dr := |1 − u∗ eiθr |. Then

d2r = (1 + u2∗ − 2u∗ cos α) + 2u∗ (cos α − cos θr ) = d20 + 4u∗ sin (r + 1)α sin(rα).
Dividing by d20 = sin2 α/ sin2 (α + β) and substituting u∗ = sin β/ sin(α + β) yields
d2r
sin((r + 1)α) sin(rα)
sin((r + 1)α) sin(rα)
= 1 + 4 sin β sin(α + β)
≥1+
,
2
2
d0
sin α
sin2 α
7

(9)


since 4 sin β sin(α + β) ≥ 1. Because dc−1−r = dr , letting M := ⌊(c − 1)/2⌋ ≥ 1, we have

c−2 
X
d0 n
r=1

dr

≤2


M 
X
d0 n
dr

r=1

.

For every 1 ≤ r ≤ M , we have 2r + 1 ≤ c, so 0 < rα < (r + 1)α ≤ π − rα and rα ∈ (0, π/2). Hence
sin((r + 1)α) ≥ sin(rα). By Jordan’s inequality on (0, π/2], sin(rα) ≥ π2 rα > π2 r sin α, so
4
d2r
> 1 + 2 r2
2
π
d0

(1 ≤ r ≤ M ).

For r = 1, directly sin(2α) sin α/ sin2 α = 2 cos α ≥ 2 cos(π/3) = 1, giving d21 /d20 ≥ 2.
Since n ≥ 5
PM
2
5
and π < 22/7 (so π < 10 and π < 310), each term that appears in the finite sum r=1 (d0 /dr )n
satisfies:
 r = 1: (d0 /d1 )n ≤ 2−5/2 < 0.177 (as 10002 < 32 · 1772 );
 if 2 ≤ M , then (d0 /d2 )n < (1 + 16/10)−5/2 = (13/5)−5/2 < 0.092 (as 10002 · 55 < 135 · 922 );
 if 3 ≤ M , then (d0 /d3 )n < (1 + 36/10)−5/2 = (23/5)−5/2 < 0.023 (as 10002 · 55 < 235 · 232 );
 for the finite tail 4 ≤ r ≤ M (understood as 0 if M ≤ 3),

M 
X
d0 n
r=4

dr

≤

∞
 π 5 X

2

r−5 <

r=4

 π 5 Z ∞
2

x−5 dx =

3

310
π5
<
< 0.030.
32 · 324
10368

Therefore, for every c ≥ 3 and n ≥ 5,

c−2 
X
d0 n
r=1

dr

< 2(0.177 + 0.092 + 0.023 + 0.030) = 0.644 < 1.

Combining this remainder bound with (6) and (8) yields
(1 + t∗ )n −n
d0
hVer
n,c (−t∗ ) ≥
c

2−


c−2 
X
d0 n
r=1

dr

!
>

(1 + uc∗ )n
.
c dn0

(10)

It remains to show that (1 + uc∗ )n /(c dn0 ) > 1 for all c ≥ 3 with n(c − 1) ≥ 4c.
√
 Case c = 3 (hence n ≥ 6). Here α = π/3 and β ∈ [π/6, π/3], so sin(π/3 + β) ∈ [ 3/2, 1] and
sin3 β
sin(π/3 + β) + sin3 β
1 + u3∗
sin(π/3 + β)
√
√
+ √
≥
.
=
d0
3/2
( 3/2) sin2 (π/3 + β)
3/2
√ √
If β ∈ [π/6, π/4], then π/2 ≤ π/3+β ≤ 7π/12, so sin(π/3+β) ≥ sin(7π/12)
=
(
√
√6+ 2)/4 >
3
3
0.965 and sin β ≥ 1/8, giving (1 +√u∗ )/d0 > (0.965 +√0.125)/( 3/2) = 2.18/ 3 > 5/4.
√ If
β ∈ [π/4, π/3], then sin(π/3 + β) ≥ 3/2 and sin3 β ≥ 2/4, giving (1 + u3∗ )/d0 ≥ 1 + 1/ 6 >
5/4. In both subintervals, (1 + u3∗ )n /(3dn0 ) > (5/4)6 /3 = 15625/12288 > 1.
 Case c = 4 (hence n ≥ 6). Dropping u4∗ > 0, we note that π/6 + π/4
p ≤√α + β ≤
1
π/2 + π/8, so sin(α + β) ≥ min(sin(5π/12), cos(π/8)) = cos(π/8) = 2 2 + 2. Thus
q
p
√
−1
d0 ≥ cos(π/8)/ sin(π/4) = 1 + 2/2 > 17/10, whence (1 + u4∗ )n /(4dn0 ) > d−6
0 /4 >
3
(17/10) /4 = 4913/4000 > 1.
π
 Case c ≥ 5 (hence n ≥ 5). Again dropping uc∗ > 0, observe that π6 + πc ≤ π2 − 2c
for all c ≥ 5
3
1
(as 2c ≤ 3 ). By concavity of sin on [0, π] and (9), sin(α + β) ≥ min(sin(π/6 + α), cos(α/2)) =
sin(π/6 + α). Therefore
√
sin(π/6 + α)
cos α
3
−1
d0 ≥
=
+
.
sin α
2 sin α
2
8


√
Since α = π/c ≤ π/5, we have√cos α ≥ cos(π/5) = (1 + 5)/4 > 4/5, sin α < π/c, π < 22/7 <
16/5 (so 2/(5π) > 1/8), and 3/2 > 4/5. Hence
√
2c
3
c 4
−1
d0 >
+
> + > 1.
5π
2
8 5
Define g(x) = (x/8 + 4/5)5 − x for real x ≥ 5. Then g(5) = (57/40)5 − 5 > 0 and
g ′ (x) = 58 (x/8 + 4/5)4 − 1 ≥ 58 (57/40)4 − 1 > 0 for all x ≥ 5, so g(c) > 0 for every c ≥ 5.
5
Hence (1 + uc∗ )n /(c dn0 ) > d−5
0 /c > (c/8 + 4/5) /c > 1.
By (10), hVer
n,c (−t∗ ) > 1 in all cases of Subcase 2b, completing the proof of Theorem 1.1.

4

Proof of Theorem 1.2 (Segre products)

4.1

Hyperbola equivalence and positive direction

Lemma 4.1. For integers 1 ≤ m ≤ n, (m − 2)(n − 3) ≤ 2 holds if and only if m ≤ 2, or
(m = 3 and n ≤ 5), or (m, n) = (4, 4).
Proof. If m = 1 and n ≥ 1, then (−1)(n − 3) = 3 − n ≤ 2. If m = 2, then (m − 2)(n − 3) = 0 ≤ 2.
If m = 3, then (3 − 2)(n − 3) ≤ 2 ⇐⇒ n ≤ 5. If m = 4 and n ≥ 4, then 2(n − 3) ≤ 2 ⇐⇒ n = 4.
If m ≥ 5 and n ≥ m, then (m − 2)(n − 3) ≥ 3 · 2 = 6 > 2.
Proof of the “if ” direction of Theorem 1.2. Assume 1 ≤ m ≤ n and (m − 2)(n − 3) ≤ 2. By
Lemma 4.1 and (5):
Seg
 m = 1, n ≥ 1: C1,n
= 0 and hSeg
1,n (z) = 1, covered by Lemma 2.2(a).
Seg
 m = 2, n ≥ 2: C2,n
= n − 1 ≥ 1 and hSeg
2,n (z) = 1 + (n − 1)z, covered by Lemma 2.2(b).

Seg
n−1 2
 (m, n) ∈ {(3, 3), (3, 4), (3, 5)}: C3,n = 2(n − 1) and hSeg
3,n (z) = 1 + 2(n − 1)z +
2 z , giving
(C, h2 , D) = (4, 1, 2), (6, 3, 2), and (8, 6, 1), all covered by Lemma 2.2(c).
Seg
2
3
 (m, n) = (4, 4): C4,4
= 9 and hSeg
4,4 (z) = 1 + 9z + 9z + z , covered by Lemma 2.2(d).
Thus bN ≥ 0 for all N ≥ 0 whenever (m − 2)(n − 3) ≤ 2.

4.2

Negative direction via exact Bernstein certificate

Seg
For 4 ≤ m ≤ n with (m, n) ̸= (4, 4), let a = m − 1 ≥ 3, b = n − 1 ≥ a, and C = Cm,n
= ab ≥ 12.
Setting x = 1/a ∈ (0, 1/3], w = 1/b ∈ (0, 1/3], and t∗ = 10/C ∈ (0, 5/6], we rewrite (5) at z = −t∗
as
j−1
a
X
10j Y
Seg
j
hm,n (−t∗ ) =
(−1) Tj ,
Tj :=
(1 − rx)(1 − rw).
(11)
(j!)2
r=0

j=0

Notice that as both
dominated convergence
(with summable majorant 10j /(j!)2 ) gives
√
P∞a, b → ∞,
Seg
j
j
2
hm,n (−10/C) → j=0 (−1) 10 /(j!) = J0 (2 10) ≈ 0.22884 > 0. Remarkably, a purely rational
degree-7 truncation suffices uniformly for all a, b ≥ 3 with (a, b) ̸= (3, 3), with zero transcendental
analysis.
Lemma 4.2 (Bernoulli upper bound). For every integer C ≥ 12, (1 − 10/C)C < 1/11.
Proof. Since C ≥ 12, we have (C + 10)(C − 10) = C 2 − 100 < C 2 , so (C + 10)C (C − 10)C < C 2C .
By Bernoulli’s inequality (proved by induction on k: (C + 10)k ≥ C k + 10kC k−1 for all k ≥ 0),
taking k = C gives (C + 10)C ≥ C C + 10C · C C−1 = 11C C . Multiplying by (C − 10)C > 0 yields
11C C (C − 10)C ≤ (C + 10)C (C − 10)C < C 2C , and canceling C C > 0 gives 11(C − 10)C < C C , i.e.,
(1 − 10/C)C < 1/11.
Lemma 4.3 (Bidegree-(6, 6) Bernstein lower bound). Define the bivariate polynomial
S7 (x, w) :=

7
X
j=0

j−1

(−1)j

10j Y
(1 − rx)(1 − rw) ∈ Q[x, w].
(j!)2
r=0

9

(12)


Then S7 (u/3, v/3) has bidegree (6, 6) in (u, v) and admits the exact bivariate Bernstein expansion
 
 
6 X
6
u v  X
6 i
6−i 6
S7 ,
=
v j (1 − v)6−j ,
(13)
u (1 − u)
ci,j
3 3
j
i
i=0 j=0

where the symmetric rational coefficients ci,j = cj,i (listed in full in Appendix A) all have common
denominator D = 14999390784 = 26 · 314 · 72 and satisfy
min ci,j = c0,0 =

0≤i,j≤6

461
.
2646

Consequently, for all real numbers x, w ∈ [0, 1/3], we have S7 (x, w) ≥ 461/2646.
Q
Proof. For 0 ≤ j ≤ 7, the r = 0 factor in j−1
r=0 (1 − rx)(1 − rw) equals 1, so each summand has
degree at most max(0, j − 1) ≤ 6 in each variable. Expanding S7 (u/3, v/3) and the right-hand
side of (13) in the monomial basis {up v q : 0 ≤ p, q ≤ 6} (equivalently, after clearing denominators
by Da6 b6 via u = 3/a, v = 3/b) matches all 49 exact integer coefficients identically; this identity
and the bound Dci,j ≥ 2613272544 = D · 461/2646 for all 0 ≤ i, j ≤ 6 are certified in both exact
rational arithmetic (verify/verify zero float.py) and kernel-checked pure-Init Lean 4.36.0
(segre S7 eq bern poly, M bern lower bound, and segre S7 cleared lower bound). For any
x, w ∈ [0, 1/3], setting u = 3x ∈ [0, 1] and
Bernstein basis polyno v = 3w ∈ [0, 1] ensures that everyP
mial Bi,6 (u)Bj,6 (v) = 6i ui (1 − u)6−i 6j v j (1 − v)6−j is non-negative and 6i,j=0 Bi,6 (u)Bj,6 (v) =
(u + (1 − u))6 (v + (1 − v))6 = 1, whence S7 (x, w) ≥ mini,j ci,j = 461/2646.
Proof of the “only if ” direction of Theorem 1.2. Assume 1 ≤ m ≤ n and (m − 2)(n − 3) > 2. By
Lemma 4.1, either m = 3 and n ≥ 6, or 4 ≤ m ≤ n with (m, n) ̸= (4, 4).
Seg
Case 1: m = 3 and n ≥ 6. Here C3,n
= 2(n − 1) ≥ 10 ≥ 1 and


n−1
n2 − 7n + 8
(n − 6)(n − 1) + 2
Seg
h3,n (−1) = 1 − 2(n − 1) +
=
=
≥ 1 > 0.
2
2
2
Seg
By Proposition 2.1(b), F3,n
(z) has a strictly negative coefficient.

Case 2: 4 ≤ m ≤ n and (m, n) ̸= (4, 4). Set a = m − 1 ≥ 3, b = n − 1 ≥ a, C = ab ≥ 12,
x = 1/a ∈ (0, 1/3], w = 1/b ∈ (0, 1/3], and t∗ = 10/C ∈ (0, 5/6] ⊂ (0, 1). Extend Tj in (11) to all
j ≥ 0 by the same product formula: note that Tj = 0 for all j > a because the factor (1 − ax) = 0
Pmax(a,7)
appears whenever j ≥ a + 1. Thus hSeg
(−1)j Tj .
m,n (−t∗ ) =
j=0
For every j ≥ 0, we have Tj ≥ 0 (since 0 ≤ rx < 1 and 0 ≤ rw < 1 for 0 ≤ r < a ≤ b, and
Tj = 0 for j > a). Moreover, for every j ≥ 3,
Tj+1 = Tj ·

10
10
(1 − jx)(1 − jw) ≤ Tj ≤ Tj
(j + 1)2
16

(when j < a, 0 < (1 − jx)(1 − jw) ≤ 1; when j ≥ a, Tj+1 = 0 ≤ Tj ). Hence (Tj )j≥8 is non-increasing
and non-negative. Grouping the tail past j = 7 into non-negative pairs (T8 − T9 ) + (T10 − T11 ) + . . .
(plus a final non-negative even term if max(a, 7) is even; the integer-valued analogue is formalized
as altSum ge odd trunc) yields
max(a,7)

hSeg
m,n (−t∗ ) =

X

(−1)j Tj ≥

j=0

7
X
(−1)j Tj = S7 (x, w).
j=0

(In particular, for a ∈ {3, 4, 5, 6, 7}, equality hSeg
m,n (−t∗ ) = S7 (x, w) holds identically.) Applying
Lemma 4.3 and Lemma 4.2, we obtain


Seg
461
1
10 C
hSeg
(−t
)
≥
S
(x,
w)
≥
>
>
1
−
= (1 − t∗ )Cm,n ,
∗
7
m,n
2646
11
C
Seg
since 461 · 11 = 5071 > 2646. By Proposition 2.1(a), Fm,n
(z) has a strictly negative coefficient.

10


(b) Sign oscillation of h6,Ver7 (−t) (C = 786, N0 = 121)

10

BR

BR

BR

252

248

330

9

BR

BR

BR

216

192

240

list (BR in char 0)1112
458 Positive
Case630
1: n(c − 1)847
< 4c, h(−1) > 0
Case 2: n(c − 1) ≥ 4c, h(−1) > 0
316 Case414
2: n(c − 1)534
≥ 4c, h(−675
1) ≤ 0

8

BR

BR

BR

187

148

172

214

267

329

399

600

7

BR

BR

BR

166

112

121

142

168

198

231

400

6

BR

BR

BR

157

85

84

92

104

116

130

(−t)

5

BR

BR

BR

184

66

58

59

63

67

72

Ver
h6,
7

Veronese degree c

(a) Veronese k[x1, … , xn](c): exact first N0

4

BR

BR

BR

BR

54

41

38

38

39

40

3

BR

BR

BR

BR

65

33

27

24

23

23

−200

2

BR

BR

BR

BR

BR

BR

36

23

19

17

−400

1

BR

BR

BR

BR

BR

BR

BR

BR

1

2

3

4
5
6
7
Number of variables n

8

9

10

BR

BR

800

Ver
h6,
7

(−t * ) ≈ 281.7 > 1

200
0

−600

0.0

(−t)
(−t) > (1 − t)786
Phase point t * ≈ 0.3726
Ver
h6,
7
Ver
h6,
7

0.2

Ver
h6,
7

(−1) = −521 < 0

0.4
0.6
Evaluation point t ∈ [0, 1]

0.8

1.0

Figure 1: (a) Complete phase diagram of Veronese subrings k[x1 , . . . , xn ](c) for 1 ≤ n, c ≤ 10,
Ver (z)
showing the exact hyperbola (n − 3)(c − 1) = 3 and the exact first negative index N0 of Fn,c
Ver
in every obstructed cell. (b) High-precision plot of hVer
6,7 (−t) on [0, 1] (C6,7 = 786): although
786
Ver
Ver
h6,7 (−1) = −521 < 0, the shaded region shows where h6,7 (−t) > (1 − t) , and the phase-aligned
witness t∗ = u7∗ ≈ 0.3726 yields hVer
6,7 (−t∗ ) ≈ 281.7 > 1, guaranteeing the existence of a negative
coefficient (whose exact first index N0 = 121 with b121 ≈ −1.5994 × 10152 is computed directly from
(3) and matches [5, Remark 5.8]).
Proof of Corollary 1.3. For every field k, both S (c) (n, c ≥ 1) and Sm,n (1 ≤ m ≤ n) are standard
graded Koszul algebras [1]. By [5, Proposition 3.12], if such an algebra has the Backelin-Roos
property, then FR (z) has all non-negative coefficients. Part (a) therefore follows immediately from
Theorems 1.1 and 1.2. Combining Part (a) with [5, Corollary 5.4 and Proposition 5.9] (noting that
c = 1, n = 1, and m = 1 are polynomial rings and hence trivially Backelin-Roos over any field)
yields Part (b). Combining Part (a) at c = 2 with [5, Corollary 5.6] yields Part (c).

5

Numerical diagnostics, figures, and verification architecture

Figures 1 and 2 illustrate the sharp hyperbola boundaries (n − 3)(c − 1) = 3 and (m − 2)(n − 3) = 2,
the exact first negative coefficient indices N0 = min{N ≥ 1 : bN < 0}, the interior sign oscillation
of hVer
6,7 (−t), and the uniform Bernstein separation 461/2646 > 1/11 across all obstructed Segre
pairs with 4 ≤ m ≤ n.
Table 1 collects exact codimensions, endpoint values hR (−1), classification statuses, and first
negative indices N0 across representative boundary and sign-oscillating pairs for both families,
all computed in exact integer arithmetic by verify/verify zero float.py. Note the distinction
between the elementary test hR (−1) > 0 and the full residual criterion g(−1) < 0 of [5, Corollary 3.13] (where hR (z) = (1 + z)s g(z) with g(−1) ̸= 0): for cases with hR (−1) = 0 (such as (6, 6)
and (10, 2) Veronese or (6, 6) and (8, 8) Segre), the residual polynomial g(−1) can still be inspected,
whereas for cases with hR (−1) < 0 (such as (6, 7), (7, 4), (8, 3) Veronese and (4, 10), (5, 8), (6, 7),
(7, 7) Segre), one has s = 0 and g(−1) = hR (−1) < 0, so even the full residual [5, Corollary 3.13] is
blind while our interior real-evaluation criterion immediately produces a strict violation.
Table 2 documents the exact scope and boundaries of our four verification artifacts (noting that
tests/test all.py imports verify/verify zero float.py and verify/check tex parity.py
consumes the generated JSON manifests). We emphasize precisely what is and is not mechanized
in Lean 4.36.0: the pure-Init development in lean/BackelinRoos.lean uses standard axioms
⊆ {propext, Quot.sound} (zero Classical.choice, zero sorry, zero admit, zero native decide)
and formally proves 19 theorems: 18 universally quantified algebraic, combinatorial, and Bern11


(a) Segre Sm, n: exact first negative index N0
Positive list (BR in char 0)
Case 1: m = 3, n ≥ 6, h(−1) > 0
Case 2: Bernstein (h(−1) > 0)
9
Case 2: Bernstein (h(−1) ≤ 0)

10

1.75

9

9

9

1.50

10

10

9

9

1.25

11

11

10

10

9

16

13

12

11

10

10

BR

26

17

14

13

12

11

BR

BR

BR

73

28

20

17

15

0.50

BR

BR

BR

BR

BR

BR

BR

BR

BR

0.25

BR

BR

BR

BR

BR

BR

BR

BR

BR

BR

1

2

3

4
5
6
7
Larger factor dimension n

8

9

10

8
7
6
5
4
3
2
1

9

Value at t * = 10/C

Smaller factor dimension m ≤ n

9

(b) Uniform Bernstein separation for all 4 ≤ m ≤ n

2.00

9

h4,Segn (−10/C)
h5,Segn (−10/C)
h6,Segn (−10/C)
Diagonal hn,Segn (−10/C)
J0(2√ 10) ≈ 0.2288
Bernstein min 461/2646 ≈ 0.1742
Bernoulli upper bound 1/11 ≈ 0.0909

1.00
0.75

0.00

5.0

7.5

10.0

12.5 15.0 17.5
Parameter n

20.0

22.5

25.0

Figure 2: (a) Complete phase diagram of Segre products Sm,n for 1 ≤ m ≤ n ≤ 10, showing the exact
Seg
hyperbola (m−2)(n−3) = 2 and the exact first negative index N0 of Fm,n
(z) in every obstructed cell.
Seg
(b) Exact evaluation of hm,n (−10/C) along horizontal slices m = 4, 5, 6 and the diagonal m = n. For

Pa
j a
j
fixed m = a + 1, hSeg
m,n (−10/C) approaches the Laguerre limit
j=0 (−1) j (10/a) /j! as n → ∞
(121/81 ≈ 1.4938 for m = 4, 123/128 ≈ 0.9609 for √
m = 5, and 11/15 ≈ 0.7333 for m = 6), whereas
along the diagonal m = n → ∞ it converges to J0 (2 10) ≈ 0.22884; all evaluations remain uniformly
above the certified Bernstein lower bound 461/2646 ≈ 0.17423 > 1/11 ≈ 0.09091 > (1 − 10/C)C .
stein/Bernoulli/Leibniz results (including the denominator-cleared Segre Bernstein certificate
segre S7 cleared lower bound for all a, b ≥ 3, the universal Bernoulli bound segre bernoulli
bound for all C ≥ 12, the universal Veronese integer lemma veronese k lower bound for all c ≥ 3
with n(c − 1) ≥ 4c, the positive-side numerator identities, positivity of the factored (4, c ≥ 5)
and (3, n ≥ 6) expressions, and the integer alternating-tail lemma altSum ge odd trunc), plus 1
closed rational-inequality bundle (veronese rational core bounds). The general Hilbert-series
derivations (4) and (5), Proposition 2.1, the specialization of altSum ge odd trunc to the rational
sequence Tj , and the real-analytic steps of Section 3 (complex multisection, trigonometric identities,
and Jordan’s inequality) are proved mathematically in Sections 2 through 4; selected numerical
consequences and identities are checked at 50-digit working precision in verify/hp check.py.

6

Conclusion

We have completely settled the Conca-Iyengar-Nguyen-Römer (2015) completeness conjecture on
the Backelin-Roos property of Veronese subrings, the Hilbert-series obstruction observation of [5,
Remark 5.8], and the corresponding classification for two-factor Segre products. For all integers
n, c ≥ 1 and 1 ≤ m ≤ n, the formal power series 1 − hR (−z)/(1 − z)codim R has all non-negative
coefficients if and only if (n − 3)(c − 1) ≤ 3 in the Veronese case and (m − 2)(n − 3) ≤ 2 in
the Segre case. Consequently, over every field of arbitrary characteristic, no Veronese subring
outside (n − 3)(c − 1) ≤ 3 and no Segre product outside (m − 2)(n − 3) ≤ 2 has the Backelin-Roos
property; over algebraically closed fields of characteristic zero (and over arbitrary fields for c = 2),
these inequalities characterize the Backelin-Roos property completely. We note explicitly that the
Hilbert-series obstruction of [5, Proposition 3.12] targets the Backelin-Roos property rather than
absolute Koszulness in general, so the question of Nguyen [8] whether k[x1 , . . . , xn ](c) is absolutely
Koszul for n ≥ 4, c ≥ 6 remains distinct from the Backelin-Roos classification established here.

12


Table 1: Representative boundary and sign-oscillating Veronese subrings k[x1 , . . . , xn ](c) and
Segre products Sm,n (1 ≤ m ≤ n), with exact integer values verified by the zero-float script
verify/verify zero float.py.
Veronese S (c) = k[x1 , . . . , xn ](c)
Ver
(n − 3)(c − 1) Cn,c
hVer
N0 Status
n,c (−1)

(n, c)

Segre Sm,n (m ≤ n)
Seg
(m, n) (m − 2)(n − 3) Cm,n
hSeg
m,n (−1)

N0 Status

(4, 2)
(4, 3)
(4, 4)
(5, 2)
(6, 2)

1
2
3
2
3

6
16
31
10
15

−4
−5
0
−4
0

none
none
none
none
none

Positive
Positive
Positive
Positive
Positive

(2, 5)
(3, 3)
(3, 4)
(3, 5)
(4, 4)

0
0
1
2
2

4
4
6
8
9

−3
−2
−2
−1
0

none
none
none
none
none

Positive
Positive
Positive
Positive
Positive

(4, 5)
(4, 6)
(5, 3)
(5, 4)
(7, 2)
(6, 3)
(6, 6)
(6, 7)
(7, 4)
(8, 3)
(10, 2)

4
5
4
6
4
6
15
18
12
10
7

52
80
30
65
21
50
456
786
203
112
45

13
36
11
56
8
43
0
−521
−160
−85
0

184
157
65
54
36
33
84
121
38
24
17

Case 1
Case 1
Case 1
Case 1
Case 1
Case 2
Case 2
Case 2
Case 2
Case 2
Case 2

(3, 6)
(3, 7)
(4, 5)
(4, 6)
(4, 10)
(5, 5)
(5, 8)
(6, 6)
(6, 7)
(7, 7)
(8, 8)

3
4
4
6
14
6
15
12
16
20
30

10
12
12
15
27
16
28
25
30
36
49

1
4
3
6
−2
6
−6
0
−10
−20
0

73
28
26
17
11
16
11
11
11
10
9

Case 1
Case 1
Case 2
Case 2
Case 2
Case 2
Case 2
Case 2
Case 2
Case 2
Case 2

A

Exact Bernstein certificate and reproducibility guide

A.1

Complete 28-entry symmetric Bernstein certificate for S7 (u/3, v/3)

Table 3 lists the complete upper triangle (0 ≤ i ≤ j ≤ 6) of the symmetric rational Bernstein
coefficients ci,j = cj,i in Lemma 4.3, satisfying
 
 
6 X
6
u v  X
6 i
6−i 6
S7 ,
=
ci,j
u (1 − u)
v j (1 − v)6−j ,
3 3
i
j
i=0 j=0

with common denominator D = 14999390784 = 26 · 314 · 72 and minimum value c0,0 = 461/2646
(Dc0,0 = 2613272544). Every entry satisfies ci,j ≥ 461/2646 > 1/11.

A.2

Environment and step-by-step reproduction commands

The public MIT companion repository is hosted on branch main (with CI workflow .github/
workflows/verify.yml) at
https://github.com/lluiseriksson/veronese-segre-backelin-roos
and contains all verification scripts, Lean 4.36.0 sources, figure generators, and LF-normalized
SHA256SUMS. Reference CI environment: Ubuntu 24.04, Python 3.12 (tested with mpmath 1.4.1 and
pytest 9.2.0; matplotlib is needed only to regenerate figures via scripts/make figures.py), and
Lean 4.36.0 installed via elan from lean/lean-toolchain (leanprover/lean4:v4.36.0). From
the repository root, all verification steps and checksum checks reproduce via:
pip install mpmath pytest
elan toolchain install "$(cat lean/lean-toolchain)"
python3 verify/verify_zero_float.py
python3 verify/hp_check.py
PYTHONPATH=. pytest -v -W error tests/test_all.py
python3 verify/check_tex_parity.py
(cd lean && lean -DwarningAsError=true -o BackelinRoos.olean BackelinRoos.lean \
13


Table 2: Verification coverage matrix across all four artifacts in the companion MIT repository.
Artifact

Exact Scope Verified

Method and Audit Guarantees

verify/verify zero float.py

Exact bidegree-(6, 6) Bernstein
expansion of S7 (u/3, v/3) (all 49
coefficients ≥ 461/2646); positive-side
closed forms on selected ranges (C ≤ 12,
c ≤ 10, N ≤ 50); rational core
inequalities of Section 3; exact integer
first negative indices N0 on 58
obstructed Veronese pairs
(4 ≤ n ≤ 10, 2 ≤ c ≤ 10) and 48
obstructed Segre pairs
(3 ≤ m ≤ 10, m ≤ n ≤ 12).

Pure int / fractions.Fraction; strict
AST self-audit (0, 0, 0) (zero float
literals, zero float calls, zero
float-module imports); writes
verify/manifest.json.

verify/hp check.py

Multisection identity (6) (max rel. err.
< 10−48 across 299 Veronese pairs in
[5, 20] × [2, 20] with n(c − 1) ≥ 4c);
numerical remainder bound
(< 0.6354 < 1, observed max ratio
< 0.0096); hVer
n,c (−t∗ ) ≥ 3.8819 > 1;
Segre hSeg
m,n (−10/C) > 461/2646 >
1/11 > (1 − 10/C)C on the 377 ordered
pairs 4 ≤ m ≤ n ≤ 30 excluding (4, 4).

50-digit working precision mpmath
(mp.dps = 50); checks numerical
consequences and direct polynomial vs.
multisection agreement; outputs
verify/hp summary.json.

tests/test all.py

9 automated tests (importing
pytest -v -W error; all 9 tests pass in
verify zero float) covering hyperbola < 0.1 s with warnings treated as errors.
boundary sharpness, sign-oscillating
h(−1) ≤ 0 cases, manifest/HP
consistency, and 3 adversarial negative
controls (y-perturbation, broken
Gorenstein symmetry, c = 2 edge case).

lean/BackelinRoos.lean

19 theorems: hyperbola equivalences,
Lean 4.36.0 pure-Init
regime partition, 12⌊n(c − 1)/(4c)⌋ ≥ n (-DwarningAsError=true), zero sorry,
(c ≥ 3, n(c − 1) ≥ 4c), factored (4, c ≥ 5) admit, or native decide; all 19 axioms
and (3, n ≥ 6) bounds, positive-side
⊆ {propext, Quot.sound} (3
degree-1/2/cubic numerators, universal zero-axiom, 16 {propext, Quot.sound},
Bernoulli 11(C − 10)C < C C , integer
0 Classical.choice); leanchecker
Leibniz alternating-tail lemma, exact
--fresh exit code 0.
bidegree-(6, 6) cleared Bernstein
identity and lower bound for all a, b ≥ 3,
and closed rational core bounds.

&& LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean \
&& LEAN_PATH=. leanchecker --fresh BackelinRoos)
sha256sum --check SHA256SUMS

References
[1] J. Backelin and R. Fröberg, Koszul algebras, Veronese subrings and rings with linear resolutions,
Rev. Roumaine Math. Pures Appl. 30 (1985), 85-97.
[2] J. Backelin and J.-E. Roos, When is the double Yoneda Ext-algebra of a local Noetherian ring
again Noetherian?, in Algebra, Algebraic Topology and Their Interactions (Stockholm, 1983),
Lecture Notes in Math. 1183, Springer, Berlin (1986), 101-119.
[3] Ş. Bărcănescu and N. Manolache, Betti numbers of Segre-Veronese singularities, Rev. Roumaine
Math. Pures Appl. 26 (1981), 549-565.
[4] F. Brenti and V. Welker, The Veronese construction for formal power series and graded algebras,
Adv. in Appl. Math. 42 (2009), 545-556; preprint arXiv:0712.2645.
14


Table 3: Exact symmetric upper-triangle Bernstein coefficients ci,j = cj,i (0 ≤ i ≤ j ≤ 6) of
S7 (u/3, v/3) in reduced form. Minimum entry is c0,0 = 461/2646 ≈ 0.174225.
i\j

0

1

2

3

4

5

6

0

461
2646

32171
95256
226451
571536

58319
142884
1394317
2571912
2660593
3857868

324451
571536
2432681
3429216
13516187
15431472
22041251
20575296

990371
1285956
5388457
5786802
9626728
8680203
88215679
69441624
432402613
312487308

4083763
3857868
1190122
964467
71280763
52081218
16625239
11573604
1332099059
937461924
204675089
156243654

121
81
388
243
3517
2187
1114
729
989
729
2392
2187
539
729

1
2
3
4
5
6

[5] A. Conca, S. B. Iyengar, H. D. Nguyen, and T. Römer, Absolutely Koszul algebras and the
Backelin-Roos property, Acta Math. Vietnam. 40 (2015), 353-374; preprint arXiv:1411.7938v1.
[6] J. Herzog and S. B. Iyengar, Koszul modules, J. Pure Appl. Algebra 201 (2005), 154-188.
[7] K. Jochemko, On the real-rootedness of the Veronese construction for rational formal power
series, Int. Math. Res. Not. IMRN 2018 (2018), no. 15, 4780-4798; preprint arXiv:1602.09139.
[8] H. D. Nguyen, The absolutely Koszul property of Veronese subrings and Segre products, J. Pure
Appl. Algebra 222 (2018), 2342-2358; preprint arXiv:1704.01654v4.
[9] J.-E. Roos, Good and bad Koszul algebras and their Hochschild homology, J. Pure Appl. Algebra
201 (2005), 295-327.

15

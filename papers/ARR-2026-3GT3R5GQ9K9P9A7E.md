# An Unconditional Proof of Vinroot's Conjecture 7.1 on Character Degree Sums of Finite Reductive Groups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3GT3R5GQ9K9P9A7E/](https://airr.science/papers/ARR-2026-3GT3R5GQ9K9P9A7E/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3GT3R5GQ9K9P9A7E/ARR-2026-3GT3R5GQ9K9P9A7E-v1.pdf](https://airr.science/papers/ARR-2026-3GT3R5GQ9K9P9A7E/ARR-2026-3GT3R5GQ9K9P9A7E-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3GT3R5GQ9K9P9A7E` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem169
- **AIRR-RATING-1.4 Screening:** 7.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263gt3r5gq9k9p9a7e.v1](https://n2t.net/ark:/77985/a1arr20263gt3r5gq9k9p9a7e.v1)

## How to Cite

> Lluis Eriksson (2026). An Unconditional Proof of Vinroot's Conjecture 7.1 on Character Degree Sums of Finite Reductive Groups. AIRR.SCIENCE, ARR-2026-3GT3R5GQ9K9P9A7E (v1). https://airr.science/papers/ARR-2026-3GT3R5GQ9K9P9A7E/

```bibtex
@article{arr_2026_3gt3r5gq9k9p9a7e,
  author  = {Lluis Eriksson},
  title   = {{An Unconditional Proof of Vinroot's Conjecture 7.1 on Character Degree Sums of Finite Reductive Groups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3GT3R5GQ9K9P9A7E (v1)},
  url     = {https://airr.science/papers/ARR-2026-3GT3R5GQ9K9P9A7E/},
}
```

## Abstract

We prove Conjecture 7.1 of C.~Ryan Vinroot (2010): for every connected reductive linear algebraic group over _q with connected center (), defined over _q (with standard Frobenius endomorphism, all characteristics including p = 2), of dimension d and rank r, the sum of the degrees of the irreducible complex characters of G = (_q) satisfies \[ q^(d-r)/2(q-1)^r _ (G) (1) q^(d-r)/2(q+1)^r, \] with equality in the upper bound if and only if is isomorphic over _q to the anisotropic torus _1^r. (The lower bound is due to Vinroot; we prove the upper bound and the equality characterization.) The proof avoids Deligne-Lusztig character formulas for individual groups. Using Lang's theorem on the connected center (), the Cauchy-Schwarz inequality, and monotonicity under Weil restriction, the entire conjecture reduces to proving the stronger conjugacy-class inequality k((_q)) < (q+1)^2r_ /q^r_ and the order bound | (_q)| < q^d_ for each of the 13 families of absolutely simple adjoint algebraic groups over _q (6 classical and 7 exceptional). For the exceptional types, the polynomial bounds of Fulman and Guralnick settle every q 2 directly. For the classical types, we combine Clifford theory, Burnside's lemma, a self-contained derivation of the exact generating functions for self-negative conjugacy classes k_ (_2n(_q)) and k_ (^+_2n(_q)) + k_ (^-_2n(_q)), a -domination lemma, elementary rational linearization bounds, exact Bernoulli-tail bounds at q \2,3\, and exact checks on the finitely many small-rank residuals. The accompanying repository provides five verification layers: an AST (0,0,0) zero-float exact symbolic and rational verification script, a LaTeX-to-JSON parity checker, a 50-digit-working-precision mpmath cross-check, a pytest suite with adversarial negative controls, and a Pure- Init Lean~4.36.0 development. Scope of the Lean formalization: Lean verifies the

## Full Text

AIRR.SCIENCE · ARR-2026-3GT3R5GQ9K9P9A7E v1 [Mathematics] 20 Dec 2026

An Unconditional Proof of Vinroot’s Conjecture 7.1 on Character
Degree Sums of Finite Reductive Groups
Lluis Eriksson
December 2026

Abstract
We prove Conjecture 7.1 of C. Ryan Vinroot (2010): for every connected reductive linear
algebraic group G over Fq with connected center Z(G), defined over Fq (with standard
Frobenius endomorphism, all characteristics including p = 2), of dimension d and rank r, the
sum of the degrees of the irreducible complex characters of G = G(Fq ) satisfies
X
q (d−r)/2 (q − 1)r ≤
χ(1) ≤ q (d−r)/2 (q + 1)r ,
χ∈Irr(G)

with equality in the upper bound if and only if G is isomorphic over Fq to the anisotropic
torus Ur1 . (The lower bound is due to Vinroot; we prove the upper bound and the equality
characterization.)
The proof avoids Deligne-Lusztig character formulas for individual groups. Using Lang’s
theorem on the connected center Z(G), the Cauchy-Schwarz inequality, and monotonicity
under Weil restriction, the entire conjecture reduces to proving the stronger conjugacy-class
inequality k(H(Fq )) < (q + 1)2rH /q rH and the order bound |H(Fq )| < q dH for each of the 13
families of absolutely simple adjoint algebraic groups over Fq (6 classical and 7 exceptional).
For the exceptional types, the polynomial bounds of Fulman and Guralnick settle every
q ≥ 2 directly. For the classical types, we combine Clifford theory, Burnside’s lemma, a
self-contained derivation of the exact generating functions for self-negative conjugacy classes
−
kself (Sp2n (Fq )) and kself (O+
2n (Fq )) + kself (O2n (Fq )), a GL-domination lemma, elementary
rational linearization bounds, exact Bernoulli-tail bounds at q ∈ {2, 3}, and exact checks on
the finitely many small-rank residuals.
The accompanying repository provides five verification layers: an AST (0, 0, 0) zero-float
exact symbolic and rational verification script, a LaTeX-to-JSON parity checker, a 50-digitworking-precision mpmath cross-check, a pytest suite with adversarial negative controls,
and a Pure-Init Lean 4.36.0 development. Scope of the Lean formalization: Lean verifies
the discrete Cauchy-Schwarz inequality, the abstract central-quotient and Weil-restriction
reductions, the twisted order-factor pairing lemmas, the polynomial inequalities for all
7 exceptional adjoint types and small-rank classical types (A1 , A2 , 2 A2 , B2 , B3 , C3ad , C4ad ),
all 7 finite residual classical inequalities, and the disconnected-center negative control for
Sp4 (Fq ). External inputs (the classification of reductive groups over Fq , Lang’s theorem,
the characteristic-2 exceptional isogeny, Wall’s generating functions, Macdonald’s formulas,
k(GLm (Fq )) ≤ q m , Fulman-Guralnick Table 1, and Vinroot’s lower bound) are cited rather
than formalized; the Python layers check selected algebraic identities, coefficient comparisons,
rational tail bounds, and finite instances derived from those inputs.

1

Introduction

Let q be a prime power and Fq the finite field of order q, with algebraic closure Fq . For a finite
group G, denote by Irr(G) the set of irreducible complex characters
P of G, by k(G) = |Irr(G)| =
|Cl(G)| the number of conjugacy classes of G, and by T (G) = χ∈Irr(G) χ(1) the sum of the
degrees of its irreducible complex characters.
1


In [4], C. Ryan Vinroot studied character degree sums and real representations of finite
classical groups, establishing the universal lower bound T (G(Fq )) ≥ q (d−r)/2 (q − 1)r for every
connected reductive group G defined over Fq of dimension d and rank r, proving the upper
bound T (G(Fq )) ≤ q (d−r)/2 (q + 1)r for GLn (Fq ), GUn (Fq ), and (for odd q) GSp2n (Fq ), and
formulating the general upper bound as Conjecture 7.1.

1.1

Main Result

Theorem 1.1 (Resolution of Vinroot Conjecture 7.1). Let G be a connected reductive linear
algebraic group over Fq with connected center Z(G), defined over Fq (with standard Frobenius
endomorphism, all characteristics including p = 2), of dimension d and rank r. Then the sum
of the degrees of the irreducible complex characters of G = G(Fq ) satisfies
X
q (d−r)/2 (q − 1)r ≤
χ(1) ≤ q (d−r)/2 (q + 1)r .
(1)
χ∈Irr(G)

Moreover, equality holds in the upper bound if and only if G is isomorphic over Fq to the
anisotropic torus Ur1 , i.e., the r-fold direct product of the one-dimensional norm-one torus U1
over Fq (with |U1 (Fq )| = q + 1).
Remark 1.2 (Standard Frobenius hypothesis). Conjecture 7.1 applies to connected reductive
linear algebraic groups defined over Fq , so the Frobenius map is a standard Fq -Frobenius
endomorphism (giving untwisted Chevalley groups and twisted Steinberg groups of types
2 A , 2 D , 3 D , 2 E ). Non-Frobenius Steinberg endomorphisms whose squares are Frobenius maps
r
r
4
6
(yielding the Suzuki and Ree groups 2 B2 , 2 G2 , 2 F4 ) do not arise from Fq -rational structures and
are outside the scope of Theorem 1.1.
Remark 1.3 (Adjoint class-number bound and connected center). In the adjoint reduction
below, the stronger class-number bound k(H(Fq )) < (q + 1)2rH /q rH relies on H being adjoint
(obtained from connected center). For the simply connected group Sp4 (Fq ) (q odd, center {±I}),
k(Sp4 (Fq )) = q 2 + 5q + 10 > (q + 1)4 /q 2 = q 2 + 4q + 6 + 4/q + 1/q 2 for every q ≥ 2 (formalized
as sp4 simply connected exceeds bound in Lean). This refutes the stronger class-number
estimate for simply connected groups without asserting that connected center is necessary for
(1) itself.

1.2

Overview of the Proof

The argument proceeds in four steps:
1. Central, product, and Weil-restriction reduction (Section 2). Because Z(G) is
connected, Lang’s theorem gives an exact sequence 1 → Z(G)(Fq ) → G(Fq ) → H(Fq ) →
1,
Q where H = G/Z(G) is semisimple adjoint and splits over Fq as a direct product
j ResFqej /Fq (Hj ) of Weil restrictions of absolutely simple adjoint groups. Combining the
torus bound |Z(G)(Fq )| ≤ (q + 1)rZ , Cauchy-Schwarz, and Weil-restriction monotonicity
reduces Theorem 1.1 to showing
|H(Fq )| < q dH

and

k(H(Fq )) <

(q + 1)2rH
q rH

(2)

for every absolutely simple adjoint group H over Fq (all q ≥ 2, all characteristics).
2. Order bounds and exceptional types (Section 3). We verify |H(Fq )| < q dH for all
13 families of absolutely simple adjoint groups and verify the second inequality in (2) for
all 7 exceptional families (G2 , 3 D4 , F4 , E6 , 2 E6 , E7 , E8 ) directly from the polynomial upper
bounds of Fulman and Guralnick [2].
2


3. Self-negative classes and Clifford reduction (Section 4). For types Cr , Dr , 2 Dr in
odd characteristic, the adjoint group H(Fq ) contains PSp2r (Fq ) or PSO±
2r (Fq ) as a normal
subgroup of index at most 2. Clifford theory and Burnside’s lemma give k(H(Fq )) ≤
k(K) + kself (K), where kself (K) counts conjugacy classes C ∈ Cl(K) with C = −C. We
give a self-contained derivation of the exact generating functions for kself (Sp2n (Fq )) and
−
kself (O+
2n (Fq )) + kself (O2n (Fq )) for odd q.
4. Classical types for all ranks and all q (Section 5). Using a GL-domination lemma
on Wall’s generating functions, Euler’s pentagonal number theorem, elementary rational
linearization bounds, exact Bernoulli-tail rational bounds at q ∈ {2, 3}, and exact checks
on the finitely many small-rank residuals, we verify (2) for all 6 classical adjoint families
(Ar for r ≥ 1, 2 Ar for r ≥ 2, Br for r ≥ 2, Cr for r ≥ 3, Dr and 2 Dr for r ≥ 4).
The lower bound q (d−r)/2 (q − 1)r ≤ T (G(Fq )) is already proved in [4, Proposition 7.1] (for all
connected reductive groups over Fq and all q, with no connected-center hypothesis). Throughout
the remainder of the paper we focus on the upper bound and equality characterization.

2

Reduction to Absolutely Simple Adjoint Groups

Lemma 2.1 (Torus upper bound and equality). Let T be an algebraic torus of dimension r
defined over Fq (with standard Frobenius endomorphism F , all characteristics including p = 2).
Then |T(Fq )| ≤ (q + 1)r , with equality if and only if T ∼
=Fq Ur1 .
Proof. The Frobenius map induces an endomorphism F ∗ = qτ on the character lattice X ∗ (T) ∼
=
Zr , where τ ∈ GLr (Z) has finite order. Hence τ is diagonalizable over C with eigenvalues
λ1 , . . . , λr that are roots of unity (|λi | = 1). By the standard order formula for finite tori,
|T(Fq )| = | det(qIr − τ )| =

r
Y

|q − λi | ≤

i=1

r
Y

(q + |λi |) = (q + 1)r .

i=1

Equality holds if and only if |q − λi | = q + 1 for every i, which for q > 0 and |λi | = 1 holds if and
only if λi = −1 for every i. Since τ is diagonalizable over C, this holds if and only if τ = −Ir on
X ∗ (T), which uniquely characterizes the Fq -isomorphism class T ∼
=Fq Ur1 .
Proposition 2.2 (Central quotient and adjoint reduction). Let G be a connected reductive
linear algebraic group over Fq with connected center Z = Z(G), defined over Fq (with standard
Frobenius endomorphism, all characteristics including p = 2), of dimension d and rank r. Let
H = G/Z be its adjoint quotient, of dimension dH and rank rH , and let rZ = dim Z. Then
d = dH + rZ , r = rH + rZ , (d − r)/2 = (dH − rH )/2, and
T (G(Fq ))2 ≤ |Z(Fq )|2 · k(H(Fq )) · |H(Fq )|.

(3)

In particular, if H is trivial then T (G(Fq )) = |Z(Fq )| ≤ (q + 1)r with equality if and only if
G∼
=Fq Ur1 ; if H is nontrivial and satisfies
k(H(Fq )) · |H(Fq )| < q dH −rH (q + 1)2rH ,

(4)

then T (G(Fq )) < q (d−r)/2 (q + 1)r strictly.
Proof. Since Z is the scheme-theoretic center of the connected reductive group G over Fq and
is assumed connected, its reduced subgroup Zred is a smooth connected diagonalizable group
over the perfect field Fq , hence an Fq -torus of dimension rZ = dim Z = dim Zred satisfying
Z(Fq ) = Zred (Fq ) and Z(Fq ) = Zred (Fq ). Let H = G/Z be the quotient by the full schemetheoretic center, which is a connected semisimple adjoint group defined over Fq of dimension
3


dH = d − rZ and rank rH = r − rZ . Because π : G → H is surjective on Fq -points, any h ∈ H(Fq )
lifts to some g ∈ G(Fq ), which satisfies g −1 F (g) ∈ ker(π)(Fq ) = Z(Fq ) = Zred (Fq ). Applying
Lang’s theorem to the smooth connected group Zred yields c ∈ Zred (Fq ) with c−1 F (c) = g −1 F (g),
so gc−1 ∈ G(Fq ) lifts h. Hence the sequence
π

1 −→ Z(Fq ) −→ G(Fq ) −→ H(Fq ) −→ 1
is exact. Let z = |Z(Fq )| = |Zred (Fq )|. Then |G(Fq )| = z|H(Fq )|. Moreover, for each conjugacy
class C ⊆ H(Fq ), its preimage π −1 (C) is a union of G(Fq )-conjugacy classes. Picking g0 ∈ π −1 (C),
every element of π −1 (C) is G(Fq )-conjugate to cg0 for some c ∈ Z(Fq ), so π −1 (C) contains at most
z conjugacy classes of G(Fq ). Summing over all C ∈ Cl(H(Fq )) gives k(G(Fq )) ≤ z · k(H(Fq )).
Applying Cauchy-Schwarz to the character degrees of G = G(Fq ) yields

2
X
X
T (G)2 = 
χ(1) ≤ |Irr(G)|
χ(1)2 = k(G) · |G| ≤ z 2 · k(H(Fq )) · |H(Fq )|,
χ∈Irr(G)

χ∈Irr(G)

r
proving (3). By Lemma 2.1 applied to Zred , we have z ≤ (q + 1)rZ with equality iff Zred ∼
=Fq U1Z .
If H = 1, then since G is smooth and connected we have G = Zred (an abelian Fq -torus of rank
r), so T (G) = |G| = z ≤ (q + 1)r with equality iff G ∼
=Fq Ur1 . If H ̸= 1 and (4) holds, then

T (G)2 ≤ (q + 1)2rZ · k(H(Fq ))|H(Fq )| < q dH −rH (q + 1)2(rZ +rH ) = q d−r (q + 1)2r ,
and taking square roots gives strict inequality. (The underlying natural-number inequalities are
formalized in Lean as cauchy schwarz nat, central quotient reduction, and
central quotient reduction strict.)
Lemma 2.3 (Weil restriction monotonicity). For all integers q ≥ 1 and e ≥ 1, we have
q e + 1 ≤ (q + 1)e . Consequently, if a semisimple adjoint group H over Fq decomposes as a direct
product of Fq -simple adjoint factors
H∼
=Fq

m
Y

ResF ej /Fq (Hj ),
q

j=1

where each Hj is an P
absolutely simple P
adjoint group defined over Q
Fqej (with dimension dj and
m
m
m
e
rank
Qm rj ), then dH = j=1 ej dj , rH = j=1 ej rj , and |H(Fq )| = j=1 |Hj (Fq j )|, k(H(Fq )) =
e
k(H
(F
)).
If
every
factor
H
satisfies
j q j
j
j=1
|Hj (Fqej )| < (q ej )dj

and

k(Hj (Fqej )) <

(q ej + 1)2rj
,
(q ej )rj

(5)

then for m ≥ 1 the product H satisfies (4).

P
e k
e
Proof. By the binomial theorem, (q + 1)e = q e + e−1
k=1 k q + 1 ≥ q + 1 for q ≥ 1, e ≥ 1. For
each factor Hj , multiplying the two strict inequalities in (5) gives
k(Hj (Fqej ))|Hj (Fqej )| < (q ej )dj −rj (q ej + 1)2rj ≤ q ej (dj −rj ) (q + 1)2ej rj .
Multiplying over j = 1, . . . , m yields (4). (The arithmetic steps are formalized in Lean as
pow add one le add one pow and weil factor step.)
By the classification of semisimple adjoint algebraic groups over finite fields, every Fq -simple
adjoint group is a Weil restriction of an absolutely simple adjoint group H over some finite
extension Fqe . The isomorphism classes of absolutely simple adjoint groups over Fq fall into 13
non-redundant families (avoiding the low-rank exceptional isomorphisms B1 ∼
= C1 ∼
= 2 A1 ∼
= A1 ,
2
2
2
∼
∼
∼
∼
∼
C2 = B2 , D2 = A1 × A1 , D2 = ResFq2 /Fq (A1 ), D3 = A3 , and D3 = A3 ):
4


 6 classical families: Ar (r ≥ 1), 2 Ar (r ≥ 2), Br (r ≥ 2), Cr (r ≥ 3), Dr (r ≥ 4), 2 Dr
(r ≥ 4);
 7 exceptional families: G2 , 3 D4 , F4 , E6 , 2 E6 , E7 , E8 .

Remark 2.4 (Adjoint group H(Fq ) in characteristic 2). In characteristic p = 2, the groups
2
Sp2r (type Cr ) and SO±
2r (the connected index-2 orthogonal subgroups of types Dr , Dr , cut
out on Fq -points by the Dickson invariant) have infinitesimal scheme-theoretic center µ2 with
±
µ2 (Fq ) = {1}. The canonical central isogenies Sp2r → (Sp2r )ad and SO±
2r → (SO2r )ad therefore
have trivial Fq -kernels, so Lang’s theorem gives group isomorphisms
(Sp2r )ad (Fq ) ∼
= Sp2r (Fq )

and

±
∼
(SO±
2r )ad (Fq ) = SO2r (Fq )

(p = 2).

For type Br in characteristic 2 (which remains distinct as an algebraic type from Cr for r ≥ 3), the
exceptional inseparable isogeny SO2r+1 → Sp2r has infinitesimal noncentral kernel (isomorphic to
α22r as a group scheme) and is Frobenius-equivariant and bijective on Fq -points, yielding the finitegroup isomorphism SO2r+1 (Fq ) ∼
= Sp2r (Fq ) (q even). In all characteristics, the adjoint groups
of types Ar , 2 Ar , Br (p odd), Cr (p odd), and Dr , 2 Dr (p odd) are respectively PGLr+1 (Fq ),
±,◦
±,◦
×
PGUr+1 (Fq ), SO2r+1 (Fq ), PGSp2r (Fq ) = GSp2r (Fq )/F×
q , and PCO2r (Fq ) = CO2r (Fq )/Fq . In
±,◦
each quotient case, the ambient group (GLr+1 , GUr+1 , GSp2r , or CO2r ) is connected reductive
with connected center Gm (or U1 for GUr+1 ), so Lang’s theorem identifies H(Fq ) with the stated
finite quotient.

3

Order Bounds and All 7 Exceptional Adjoint Types

Lemma 3.1 (Twisted factor pairing). For all integers q ≥ 2 and 1 ≤ a < b, we have (q a −
1)(q b + 1) < q a+b .
Proof. Expanding gives q a+b − (q a − 1)(q b + 1) = q b − q a + 1 > 0 since b > a and q ≥ 2.
(Formalized as pair twisted order lt in Lean.)
Proposition 3.2 (Universal adjoint order bound). For every absolutely simple adjoint group H
over Fq (q ≥ 2, all characteristics) of dimension dH , we have |H(Fq )| < q dH .
types (Ar , Br , Cr , DP
Proof. For all 9 untwisted
r , G2 , F4 , E6 , E7 , E8 ), the order formula has the
Q
form |H(Fq )| = q N ri=1 (q di − 1) with N + ri=1 di = dH and di ≥ 2; each factor satisfies
q di − 1 < q di . For the 4 twisted types:
Q
i
i
2k
2k+1 +
 2 Ar (r ≥ 2): |H(Fq )| = q r(r+1)/2 r+1
i=2 (q − (−1) ). Pair consecutive terms (q − 1)(q
1) < q 4k+1 by Lemma 3.1; if r is odd, the last factor (q r+1 − 1) is < q r+1 .
Q
2i
2
 2 Dr (r ≥ 4): |H(Fq )| = q r(r−1) (q r + 1) r−1
i=1 (q − 1). Pair the smallest factor (q − 1)
with (q r + 1): since 2 < r for r ≥ 4, Lemma 3.1 gives (q 2 − 1)(q r + 1) < q r+2 , and all
remaining factors (q 2i − 1) satisfy q 2i − 1 < q 2i . (Note that pairing with (q 2r−2 − 1) would
fail since 2r − 2 > r.)
 3 D4 : |H(Fq )| = q 12 (q 2 − 1)(q 6 − 1)(q 8 + q 4 + 1). Expanding gives (q 2 − 1)(q 8 + q 4 + 1) =
q 10 − q 8 + q 6 − q 4 + q 2 − 1 < q 10 , and q 6 − 1 < q 6 , so |H(Fq )| < q 28 . (Formalized as
triality d4 order lt in Lean.)
 2 E6 : |H(Fq )| = q 36 (q 2 −1)(q 5 +1)(q 6 −1)(q 8 −1)(q 9 +1)(q 12 −1). Pairing (q 2 −1)(q 5 +1) < q 7
and (q 6 − 1)(q 9 + 1) < q 15 by Lemma 3.1, together with q 8 − 1 < q 8 and q 12 − 1 < q 12 ,
gives |H(Fq )| < q 78 .

5


Proposition 3.3 (All 7 exceptional adjoint types). For each of the 7 algebraic exceptional adjoint
types G2 , 3 D4 , F4 , E6 , 2 E6 , E7 , E8 , all prime powers q ≥ 2, and all characteristics (including
p = 2, 3), we have k(H(Fq )) < (q + 1)2rH /q rH .
Proof. By [2, Table 1] (valid for both adjoint and simply connected forms in all characteristics,
based on Lübeck’s exact tables), k(H(Fq )) ≤ PH (q) for the polynomial PH (q) listed in Table 1.
In each case, the shifted polynomial (q + 1)2r − q r PH (q) evaluated at q = x + 2 has strictly
positive constant term and all non-negative coefficients in x, proving q r PH (q) < (q + 1)2r for all
q ≥ 2. Every one of these 7 inequalities is also formally verified in Pure-Init Lean 4.36.0 (see
Appendix A).

Table 1: Exceptional adjoint types: Fulman-Guralnick Table 1 upper bounds PH (q) versus
(q + 1)2r /q r for all q ≥ 2. All 7 polynomial inequalities are proved for all q ≥ 2 in Lean 4.36.0.
Type
G2
3
D4
F4
E6
2
E6
E7
E8

r

dH

PH (q) ([2, Table 1])

PH (2)

2

2
14 q + 2q + 9
4
28 q 4 + q 3 + q 2 + q + 6
4
52 q 4 + 2q 3 + 7q 2 + 15q + 31
6
78 q 6 + q 5 + 2q 4 + 2q 3 + 15q 2 + 21q + 60
6
78 q 6 + q 5 + 2q 4 + 4q 3 + 18q 2 + 26q + 62
7 133 q 7 + q 6 + 2q 5 + 7q 4 + 17q 3 + 35q 2 + 71q + 103
8 248 q 8 + q 7 + 2q 6 + 3q 5 + 10q 4 + 16q 3 + 40q 2 + 67q + 112

(2 + 1)2r /2r

∆(2)

17
81/4
13
36
6561/16
5985
121
6561/16
4625
306
531441/64
511857
346
531441/64
509297
889
4782969/128
4669177
1302 43046721/256 42713409

Here ∆(q) = (q + 1)2r − q r PH (q).

4

Self-Negative Conjugacy Classes and Clifford Reduction

For a finite matrix group K containing −I, let kself (K) denote the number of conjugacy classes
C ∈ Cl(K) such that C = −C.
Lemma 4.1 (Index-2 Clifford and Burnside bound). Let q be odd.
1. For every r ≥ 1, k(PGSp2r (Fq )) ≤ 2k(PSp2r (Fq )) = k(Sp2r (Fq )) + kself (Sp2r (Fq )).
2. For every r ≥ 2 and ϵ ∈ {+, −},
ϵ
ϵ
ϵ
k(PCOϵ,◦
2r (Fq )) ≤ 2k(PSO2r (Fq )) = k(SO2r (Fq )) + kself (SO2r (Fq ))

−
≤ k(SOϵ2r (Fq )) + 2 kself (O+
2r (Fq )) + kself (O2r (Fq )) .

Proof. For any finite group H with a normal subgroup N of index at most 2, Clifford theory shows
that every θ ∈ Irr(N ) either induces to 1 irreducible character of H or extends to 2 irreducible
characters of H; in either case k(H) = |Irr(H)| ≤ 2|Irr(N )| = 2k(N ). For any finite matrix
group K containing −I, the conjugacy classes of K/{±I} are in bijection with the orbits of the
involution C 7→ −C on Cl(K), so Burnside’s lemma yields k(K/{±I}) = (k(K) + kself (K))/2.
×
× 2
For H = PGSp2r (Fq ) (resp. PCOϵ,◦
2r (Fq )), the similitude multiplier µ maps Fq I onto (Fq )
× 2 ∼
and has kernel Sp2r (Fq ) (resp. SOϵ2r (Fq )), inducing an injection H/N ,→ F×
q /(Fq ) = C2 where
ϵ
N = PSp2r (Fq ) (resp. PSO2r (Fq )). Thus [H : N ] ≤ 2, giving (1) and the first two relations of
(2).
Finally, each SOϵ2r (Fq )-conjugacy class C with C = −C is contained in an Oϵ2r (Fq )-conjugacy
e which also satisfies C
e = −C.
e Because [Oϵ (Fq ) : SOϵ (Fq )] = 2, each C
e splits into at most
class C
2r
2r
ϵ
ϵ
ϵ
2 conjugacy classes of SO2r (Fq ). Hence kself (SO2r (Fq )) ≤ 2kself (O2r (Fq )) ≤ 2(kself (O+
2r (Fq )) +
kself (O−
(F
))).
2r q

6


Remark 4.2 (Adversarial negative control on O− (4, 3)). It is tempting to bound the nonϵ
square multiplier coset of PCOϵ,◦
2r (Fq ) directly by kself (O2r (Fq )). Direct enumeration over F3
−
(Table 2) refutes this naive shortcut: for O (4, 3) we have kself (O− (4, 3)) = 0, whereas the
−,◦
non-square multiplier coset of PCO−,◦
4 (F3 ) contains 5 conjugacy classes (and PCO4 (F3 ) has 6
classes inside PSO−
4 (F3 ) and 11 classes total). By contrast, Lemma 4.1 holds unconditionally:
−
−
11 ≤ 2 · k(PSO−
(F
3 )) = 14 = k(SO4 (F3 )) + kself (SO4 (F3 )), and for ϵ = +, 25 ≤ 2 · 14 = 28 =
4
20 + 8 ≤ 20 + 2 · 7 = 34.
Table 2: Direct matrix enumeration over F3 verifying Lemma 4.1 and the generating-function
−
value kself (O+
4 (F3 )) + kself (O4 (F3 )) = 7.
Group

Order

k

kself

O+
4 (F3 )
O−
4 (F3 )
SO+
4 (F3 )
SO−
4 (F3 )

1152
1440
576
720

25
22
20
14

7
0
8
0

Proposition 4.3 (Exact generating functions for self-negative classes). For every odd prime
−
power q, adopting the empty-space conventions kself (Sp0 ) = 1, kself (O+
0 ) = 1, and kself (O0 ) = 0,
we have as formal power series in t,
∞
X

kself (Sp2n (Fq )) tn =

n=0
∞
X

 n
−
kself (O+
2n (Fq )) + kself (O2n (Fq )) t =

∞
Y
(1 + tm )(1 + t2m )2
m=1
∞
Y
m=1

n=0

1 − qt2m

,

(1 + tm )(1 + t2m−1 )2
.
1 − qt2m

(6)
(7)

Proof. Let F be the set of monic irreducible polynomials ϕ ∈ Fq [x] with ϕ(0) ̸= 0. Two
commuting involutions act on F: the reciprocal ϕ∗ (x) = ϕ(0)−1 xdeg ϕ ϕ(1/x) and negation
ϕ̃(x) = (−1)deg ϕ ϕ(−x). By Wall’s parametrization [5] (see also [1]), a conjugacy class of g in
−
Sp2n (Fq ) or in P
O+
2n (Fq ) ⊔ O2n (Fq ) is specified by attaching a partition λϕ to each ϕ ∈ F with
λϕ = λϕ∗ and ϕ deg(ϕ)|λϕ | = 2n, subject at ϕ = x ± 1 to the multiplicity restrictions that
odd parts have even multiplicity in Sp2n and even parts have even multiplicity in O±
2n , together
with signs ϵ ∈ {±1} attached to each part size i with positive multiplicity in λx±1 of even size
(for Sp) or odd size (for O± ). (For ϕ = ϕ∗ ̸= x ± 1, the form on the primary component Vϕ is
Hermitian and unique up to isometry for each λϕ ; in O+ ⊔ O− its type is determined by |λϕ |,
and summing over both orthogonal forms removes any global discriminant parity constraint.)
Defining the local unipotent forms and signs at V±1 via the normalized unipotent operators
±g|V±1 − I, replacing g by −g sends each ϕ to ϕ̃ while mapping the normalized unipotent
operator on V1 directly to that on V−1 (and preserving all Jordan block sizes and local form
types). Hence g ∼ −g if and only if the Wall data are invariant under ∼.
Contribution of ϕ ̸= x ± 1. For each ϕ ∈ F \ {x ± 1}, the product of the elements in its
∼-orbit equals (up to sign) f (x2 ) for a unique monic irreducible polynomial f ∈ Fq [y] with
f (0) ̸= 0 and f (y) ̸= y − 1. (Indeed, since q is odd, if f (x2 ) is reducible with root β and
α = β 2 , then β ∈ Fq (α), so the minimal polynomial ϕ of β cannot satisfy ϕ = ϕ̃ and thus
f (x2 ) = ±ϕ(x)ϕ̃(x) with ϕ ̸= ϕ̃.) This gives a bijection between ∼-orbits in F \ {x ± 1} and
F \ {y − 1} that intertwines the reciprocal involution ∗ on ϕ with ∗ on f . The polynomial
f (y) = y + 1 corresponds to x2 + 1 (irreducible of degree 2 if q ≡ 3 (mod 4), or the self-negative
dual pair {x − i,Qx + i} if q ≡ 1 (mod 4)); in both cases it contributes weight 2 in x, i.e., t in
t = x2 , yielding m≥1 (1 − tm )−1 . For every other f ∈ F \ {y ± 1}, if f = f ∗ then deg f is even
Q
and f (x2 ) has degree 2 deg f (contributing m≥1 (1 − tm deg f )−1 ), while each dual pair {f, f ∗ }
Q
(f ̸= f ∗ ) contributes m≥1 (1 − t2m deg f )−1 .
7


Now observe the exact identity for monic self-reciprocal polynomials over Fq : for every n ≥ 1,
there are exactly q n monic polynomials P (y) of degree 2n satisfying P (y) = y 2n P (1/y), and
unique factorization into (y − 1)2a (y + 1)2b , self-reciprocal irreducibles f ̸= y ± 1 (all of even
degree and constant term 1, since q is odd), and pairs f f ∗ gives
Y
Y
1
1
1
1
=
.
2
2
2
deg
f
1 − qu
(1 − u )
1−u
1 − u2 deg f
∗
∗
{f,f }
f ̸=f ∗

f =f
f ̸=y±1

Setting u = tm and multiplying over m ≥ 1 together with the f (y) = y + 1 factor yields the
exact non-{x ± 1} contribution
Φ(t) =

∞
Y
m=1

(1 − t2m )2
.
(1 − tm )(1 − qt2m )

Contribution of ϕ = x ± 1. Write s for the dimension-counting variable, so that t = s2 . For a
single polynomial ϕ = x − 1, the allowed signed partitions in Sp (odd parts with even multiplicity,
even parts with two signs when present) and in O± (even parts with even multiplicity, odd parts
with two signs when present) have generating functions
USp (s) =

∞
Y
m=1

1 + s2m
,
(1 − s2m )(1 − s4m−2 )

UO (s) =

∞
Y
m=1

1 + s2m−1
.
(1 − s2m−1 )(1 − s4m )

Since ∼ swaps x − 1 and x + 1, invariance forces the local data at x − 1 and x + 1 to match
identically, doubling the dimension of each contribution (replacing s by s2 = t). Thus the {x ± 1}
contribution to the half-dimension generating functions in t is exactly USp (t) for Sp and UO (t)
for O+ ⊔ O− .
Q
Q
Q
Finally, apply Euler’s identities m≥1 (1 − z 2m )/(1 − z m ) = m≥1 (1 + z m ) = m≥1 (1 −
z 2m−1 )−1 :
 For Sp: Φ(t)USp (t) =

Q
(1+tm )(1+t2m )2
1−t2m
1
1+t2m
.
m≥1
m≥1 1−tm · 1−t4m−2 · 1−qt2m =
1−qt2m

Q

Q
2m 1−t2m
1−t2m
1
1+t2m−1
 For O+ ⊔O− : Φ(t)UO (t) = m≥1 1−t
1−tm · 1−t4m · (1−t2m−1 )(1−qt2m ) . Since 1−t4m = 1+t2m and
Q
Q
Q
1
1+t2m−1
2m−1 ), this equals
m≥1 (1+t2m )(1−t2m−1 ) =
m≥1 (1+t2m−1 )(1+t2m )(1−t2m−1 ) =
m≥1 (1 + t
m
2m−1
2
Q
(1+t )(1+t
)
.
m≥1
1−qt2m

5

All 6 Classical Adjoint Families

5.1

Three Elementary Analytic Tools

Q
P∞
1−ti
k
Lemma 5.1 (GL-domination lemma). Let F (t) = ∞
i=1 1−qti =
k=0 k(GLk (Fq )) t . Then
0 ≤ [tk ]F (t) ≤ q k for all k ≥ 0 and all prime
P∞powers mq ≥ 2 [2]. Consequently, for any integer
a ≥ 1 and any formal power series G(t) = m=0 gm t that converges absolutely at t = q −1/a ,
[tn ] F (ta )G(t)


≤ q n/a

∞
X

|gm | q −m/a .

m=0

In particular, if gm ≥ 0 for all m, then [tn ](F (ta )G(t)) ≤ q n/a G(q −1/a ). Moreover, if a = 2 and
gm ≥ 0 for all m, then only even indices m = 2k contribute to [t2n ](F (t2 )G(t)), so

G(q −1/2 ) + G(−q −1/2 )
[t2n ] F (t2 )G(t) ≤ q n ·
.
2
8


Proof. Since F (ta ) has nonzero coefficients only at multiples of a, with 0 ≤ [taj ]F (ta ) ≤ q j , the
triangle inequality gives

[tn ](F (ta )G(t)) =

X

[tn−m ]F (ta ) · gm ≤

n
X

q (n−m)/a |gm | ≤ q n/a

m=0

0≤m≤n
a|(n−m)

When a = 2 and gm ≥ 0, replacing n by 2n forces m even, and
G(−q −1/2 ))/2.

∞
X

|gm |q −m/a .

m=0

P∞

k=0 g2k q

−k = (G(q −1/2 ) +

Lemma 5.2 (Product and Euler-pentagonal
bounds).
1. For every x ∈ (0, 1), Euler’s penQ∞
i ) > 1 − x − x2 . In particular, for x ∈ (0, 1/2],
tagonal number
theorem
implies
(1
−
x
i=1
Q
i )−1 < (1 − x − x2 )−1 .
we have ∞
(1
−
x
i=1
P
Q
P
2. For any sequence 0 ≤ ai < 1 with i≥1 ai < 1, we have i≥1 (1 − ai ) ≥ 1 − i≥1 ai and
Q
Q
P
−1 ≤ (1 −
−1
i≥1 (1 + ai ) ≤
i≥1 (1 − ai )
i≥1 ai ) .
3. (Bernoulli tail lemma.) For a ∈ (0, 1) and K ≥ 1 with aK+1 /(1 − a) < 1,
QK
QK
∞
∞
i −1
i
Y
Y
1
i
i=1 (1 − a )
i=1 (1 + a )
≤
,
,
(1
+
a
)
≤
1 − ai
1 − aK+1 /(1 − a)
1 − aK+1 /(1 − a)
i=1

i=1

and analogously for subproducts indexed by 2i − 1 (with tail a2K+1 /(1 − a2 )) and 4i − 2
(with tail a4K+2 /(1 − a4 )).

Q
P∞  p
i
2
2k + xq2k ) − (xp2k+1 + xq2k+1 ) ,
Proof. (1) Grouping terms of ∞
i=1 (1 − x ) = 1 − x − x +
k=1 (x
where pj = j(3j − 1)/2 < qj = j(3j + 1)/2 < pj+1 , every bracketed difference is strictly positive
for x ∈ (0, 1). For x ∈ (0, 1/2], 1 − x − x2 ≥ 1/4 > 0. (2) Induction on partial products gives
(1 − S)(1 − a) = 1 − S − a + Sa ≥ 1 − (S + a), and 1 + a ≤ (1 − a)−1 since 1 − a2 ≤ 1. (3) Apply
(2) to the tail i > K and bound the geometric tail sum.
Lemma 5.3 (Rational linearization). For 0 < y ≤ y0 < 1, we have (1 − y)−1 = 1 + y/(1 − y) ≤
1 + y/(1 − y0 ). For 0 < u ≤ u0 , we have u + u2 ≤ (1 + u0 )u and u2 + u4 ≤ (1 + u20 )u2 .
In particular, setting u = 1/q:
 for q ≥ 3 (u ≤ 1/3): (1 − u − u2 )−1 ≤ 1 + 12
5 u;
2
4 −1 ≤ 1 + 272 u2 ≤ 1 + 6 u2 ;
 for q ≥ 4 (u ≤ 1/4): (1 − u − u2 )−1 ≤ 1 + 20
11 u and (1 − u − u )
239
5
2
4 −1 ≤ 1 + 650 u2 ≤ 1 + 11 u2 .
 for q ≥ 5 (u ≤ 1/5): (1 − u − u2 )−1 ≤ 1 + 30
19 u and (1 − u − u )
599
10

5.2

Case-by-Case Proof for the 6 Classical Families

Let u = 1/q and t = q −1/2 throughout. We verify k(H(Fq )) < (q + 1)2r /q r = q r (1 + u)2r for every
classical family, characteristic, rank r, and prime power q ≥ 2. Note that all exact generating
functions for GU, SO2r+1 , Sp2r , SO±
2r are due to Wall [5] and recorded in [2].
1. Type Ar : PGLr+1 (Fq ), r ≥ 1, all q ≥ 2.
 r = 1: k(PGL2 (Fq )) = q + 1 (q even) or q + 2 (q odd), both < q + 2 + 1/q = (q + 1)2 /q.
(Lean: a1 bound.)
 r = 2: using k(GL3 (Fq )) = q 3 − q and k(GL1 (Fq )) = q − 1, Macdonald’s formula [3] gives
k(PGL3 (Fq )) = q 2 + q + 213|(q−1) ≤ q 2 + q + 2 < q 2 + 4q + 6 + 4/q + 1/q 2 = (q + 1)4 /q 2
for all q ≥ 2. (Lean: a2 bound.)

9


 r ≥ 3, q = 2: k(PGLr+1 (F2 )) = k(GLr+1 (F2 )) ≤ 2r+1 = 2 · 2r < (9/4)r · 2r = (2 + 1)2r /2r .
 r ≥ 3, q ≥ 3: by Macdonald’s formula [3] (see [2]), for n = r + 1,

k(PGLn (Fq )) =
Since k(GLm (Fq )) ≤ q m and
−1, we obtain

1
q−1

X

φ(d) k(GLn/d (Fq )).

d|gcd(n,q−1)

P

d|(q−1), d≥2 φ(d) = q − 2, and since r ≥ 3 implies (1 − r)/2 ≤

k(PGLr+1 (Fq ))
q + (q − 2)q (1−r)/2
q + (q − 2)q −1
q+1
≤
≤
<
.
r
q
q−1
q−1
q−1
2
3
4
4
6
2r
For q ≥ 3, q+1
q−1 = 1 + q−1 ≤ 1 + q < 1 + q < (1 + u) < (1 + u) ≤ (1 + u) .

2. Type 2 Ar : PGUr+1 (Fq ), r ≥ 2, all q ≥ 2.
X

k(GUn (Fq ))z n =

Y 1 + zi
i≥1

n≥0

Wall’s generating function is

1 − qz

= F (z)
i

By Lemma 5.1, k(GUn (Fq )) ≤ CU (q)q n where CU (q) =
ald’s formula [3], for n = r + 1,
k(PGUn (Fq )) =

1
q+1

X

Y 1 + zi
i≥1

1 − zi

.

Q
1+ui
1−u2i
i≥1 1−ui =
i≥1 (1−ui )2 . By Macdon-

Q

φ(d) k(GUn/d (Fq ))

d|gcd(n,q+1)

≤ CU (q)


q
q n + q · q n/2
= CU (q) q r
1 + q −(r−1)/2 .
q+1
q+1

 r = 2: gcd(3, q + 1) ∈ {1, 3}, so k(PGU3 (Fq )) ≤ (k(GU3 (Fq )) + 2k(GU1 (Fq )))/(q + 1) =
q 2 + q + 4 < (q + 1)4 /q 2 for all q ≥ 2. (Lean: twisted a2 bound.)
q
q
(1 + q −(r−1)/2 ) ≤ q+1
(1 + 1q ) = 1, hence
 r ≥ 3: we have q −(r−1)/2 ≤ q −1 , so q+1
r
k(PGUr+1 (Fq ))/q ≤ CU (q).
24
2
– q ≥ 3: by Lemmas 5.2(1) and 5.3, CU (q) < (1 − u − u2 )−2 ≤ (1 + 12
5 u) = 1 + 5 u +
144 2
2
6
2r
25 u < 1 + 6u + 15u < (1 + u) ≤ (1 + u) .

– q = 2: Lemma 5.2(3) (K = 4) gives CU (2) ≤ 4352/525 < 729/64 = (3/2)6 ≤ (3/2)2r
(Table 4).
3. Type Br : SO2r+1 (Fq ), r ≥ 2, odd q ≥ 3.
∞
X

n

k(SO2n+1 (Fq ))z =

n=0

∞
Y
i=1

4i

4i

Wall’s generating function is
∞

Y (1 + z 2i )2 (1 + z i )2
(1 − z 4i )2
=
F
(z)
,
(1 − z 4i−2 )2 (1 − z i )2 (1 − qz i )
(1 − z 4i−2 )2 (1 − z i )
i=1

2i

using 1−z
= 1−z
· 1−z
= (1 + z 2i )(1 + z i ). Every coefficient of the cofactor is non-negative,
1−z i
1−z 2i
1−z i
Q
(1−u4i )2
so Lemma 5.1 yields k(SO2r+1 (Fq )) ≤ CB (q) q r where CB (q) = i≥1 (1−u4i−2
.
)2 (1−ui )3
 r = 2: k(SO5 (Fq )) = q 2 + 3q + 7 < (q + 1)4 /q 2 for all q ≥ 3. (Lean: b2 bound.)
 r = 3: k(SO7 (Fq )) = q 3 + 3q 2 + 10q + 14 < (q + 1)6 /q 3 for all q ≥ 3. (Lean: b3 bound.)

10


Q
Q
 r ≥ 4, q ≥ 5: dropping (1−u4i )2 < 1 and using i≥1 (1−u4i−2 ) > i≥1 (1−u2i ) > 1−u2 −u4
(by Lemma 5.2(1) at x = u2 ), Lemmas 5.2(1) and 5.3 give
CB (q) <

1
(1 − u − u2 )3 (1 − u2 − u4 )2


 
 

30 3
30 3
11 2 2
11 2
≤ 1+ u
≤ 1+ u
1+ u
1+ u ,
19
10
19
50
11 2
3
since u ≤ 1/5 implies u2 ≤ u/5. The difference (1 + u)8 − (1 + 30
19 u) (1 + 50 u) has zero
constant term and strictly positive coefficients in degrees 1 through 8 (the subtracted
product has linear term 2459/475, so the difference has linear term 8 − 2459/475 =
1341/475 > 0; verified exactly in verify zero float.py).

 r ≥ 4, q = 3: Lemma 5.2(3) gives CB (3) < 7.23 < 9.98 < 65536/6561 = (4/3)8 ≤ (4/3)2r
(Table 4).

4. Types Br and Cr (char 2): SO2r+1 (Fq ) ∼
= Sp2r (Fq ), r ≥ 2, even q ≥ 2.
function is
∞
X

k(Sp2n (Fq ))z n =

n=0

∞
Y
i=1

Wall’s generating

∞

Y (1 + z 2i )(1 + z i )
1 − z 4i
= F (z)
.
4i−2
i
i
(1 − z
)(1 − z )(1 − qz )
(1 − z 4i−2 )(1 − z i )
i=1

By Lemma 5.1, k(Sp2r (Fq )) ≤ CCe (q) q r with CCe (q) =

1−u4i
i≥1 (1−u4i−2 )(1−ui )2 .

Q

 r ≥ 2, q ≥ 4 (u ≤ 1/4): by Lemmas 5.2(1) and 5.3,

CCe (q) <

1
(1 − u − u2 )2 (1 − u2 − u4 )


 

20 2
6 2
≤ 1+ u
1 + u = 1 + c1 u + c2 u2 + c3 u3 + c4 u4 ,
11
5
with c1 = 40/11 < 4, c2 = 2726/605 < 6, c3 = 48/11, and c4 = 480/121. Folding the excess
at u3 and u4 into u2 via u ≤ 1/4 gives


c3 − 4 c4 − 1
3
4
(c3 − 4)u + (c4 − 1)u ≤
+
u2 ,
4
16
−1
1
359
46291
and c2 + c34−4 + c416
= 2726
605 + 11 + 1936 = 9680 < 6 (since 6 · 9680 = 58080). Hence
4
2r
CCe (q) < (1 + u) ≤ (1 + u) for all r ≥ 2, q ≥ 4.

 q = 2, r = 2: k(Sp4 (F2 )) = 11 < 81/4. (Lean: sp4 q2 bound.)
 q = 2, r = 3: k(Sp6 (F2 )) = 30 < 729/8. (Lean: sp6 q2 bound.)
 q = 2, r ≥ 4: Lemma 5.2(3) gives CCe (2) < 16.31 < 25.62 < 6561/256 = (3/2)8 ≤ (3/2)2r
(Table 4).

5. Type Cr (odd char): PGSp2r (Fq ), r ≥ 3, odd q ≥ 3. By Lemma 4.1(1), k(PGSp2r (Fq )) ≤
k(Sp2r (Fq )) + kself (Sp2r (Fq )). Wall’s generating function for Sp2n (Fq ) (q odd) is
Y (1 + z i )4
i≥1

1 − qz i

= F (z)

Y (1 + z i )4
i≥1

11

1 − zi

,


and by Proposition 4.3 the generating function for kself (Sp2n (Fq )) is F (z 2 )
Both cofactors have non-negative coefficients, so Lemma 5.1 yields

Q

m≥1

(1+z m )(1+z 2m )2
.
1−z 2m

k(PGSp2r (Fq ))
≤ CSp (q) + CselfSp (q) q −r/2 ,
qr
where
CSp (q) =

Y (1 + ui )4
i≥1

CselfSp (q) =

1 − ui

=

Y (1 − u2i )4

i≥1
Y (1 + ti )(1 + ui )2

1 − ui

i≥1

(1 − ui )5
=

Y
i≥1

,

(1 − u2i )2
,
(1 − ti )(1 − ui )2

using 1 + ti = (1 − ui )/(1 − ti ).
 r = 3, all odd q ≥ 3: k(Sp6 (Fq )) + kself (Sp6 (Fq )) = q 3 + 5q 2 + 16q + 28 < (q + 1)6 /q 3 .
(Lean: c3 ad bound.)
 r = 4, q = 3: k(Sp8 (F3 )) + kself (Sp8 (F3 )) = 528 + 28 = 556 < 65536/81. (Lean:
c4 ad q3 bound.)
 r ≥ 4, q ≥ 5 (u ≤ 1/5, t < 5/11, since (11/5)2 = 121/25 < 5): by Lemmas 5.2(1)
5
2 4
and 5.3, CSp (q) < (1 − u2 )4 (1 − u − u2 )−5 ≤ (1 − 3u2 )(1 + 30
19 u) (using (1 − u ) =
2
4
6
8
2
4
2
8
6
1 − 4u + 6u − 4u + u < 1 − 3u for 0 < u ≤ 1/5, since 6u < u and u < 4u ), and

CselfSp (q) <

1
(1 − t − t2 )(1 − u − u2 )2

≤

1
75625
=
< 6.
2
(41/121)(19/25)
14801

30 5
2
2
8
Hence CSp (q) + CselfSp (q)q −r/2
 < (1 − 3u )(1 + 19 u) + 6u . The difference (1 + u) −
30 5
2
2
(1 − 3u )(1 + 19 u) + 6u has zero constant term and strictly positive coefficients
in degrees 1 through 8 (linear term 2/19, quadratic term 25/361, verified exactly in
verify zero float.py), proving < (1 + u)8 ≤ (1 + u)2r for all q ≥ 5, r ≥ 4.

 r ≥ 5, q = 3: using the rational upper bound t = 3−1/2 < 7/12 (since 49/144 > 1/3) and
Lemma 5.2(3), CSp (3) + CselfSp (3)(7/12)5 < 11.73 < 17.75 < 1048576/59049 = (4/3)10 ≤
(4/3)2r (Table 4).

6. Types Dr and 2 Dr (odd char): PCO±,◦
2r (Fq ), r ≥ 4, odd q ≥ 3. By Lemma 4.1(2),
ϵ,◦
+
ϵ
k(PCO2r (Fq )) ≤ k(SO2r (Fq )) + 2(kself (O2r (Fq )) + kself (O−
2r (Fq ))). From Wall’s generating
− = k(SO− (F )) (q odd, n ≥ 1):
functions [2] for k + = k(SO+
(F
))
and
k
2n q
2n q
!
∞
∞
2i )2
2i−1 )4
Y
Y
3
(1
−
z
1
(1
+
z
k + + k − = [z 2n ]
+
,
2
(1 − z 4i )2 (1 − qz 2i ) 2
1 − qz 2i
i=1
i=1
!
∞
Y
1
k + − k − = [z n ] 2
.
(1 + z i )(1 − qz 2i )
i=1

Factoring out F (z 2 ) and applying Lemma 5.1 (using the termwise bound |[z 2m ](1 + z 2i )−1 | ≤
[z 2m ](1 − z 2i )−1 on the first term, the even-part cancellation identity on the second term, and
+
−
+
−
|[z m ](1 + z i )−1 | ≤ [z m ](1 − z i )−1 on k + − k − ), we obtain for k ϵ = k +k
+ ϵ k −k
:
2
2
k(SOϵ2r (Fq ))
≤ CSO (q) + Cdiff (q) q −r/2 ,
qr

12


where
∞

∞

∞

i=1

i=1

i=1

3Y
1
1 Y (1 + t2i−1 )4 1 Y (1 − t2i−1 )4
CSO (q) =
+
+
,
4
(1 − ui )(1 − u2i ) 8
1 − ui
8
1 − ui
Cdiff (q) =

∞
Y
i=1

1
(1 − ti )(1 − ui )

.
m

1
1+t
Similarly, Proposition 4.3 and Lemma 5.1 (using 1−t
2m = 1−tm ) give
−
kself (O+
2r (Fq )) + kself (O2r (Fq ))
≤ CselfO (q) q −r/2 ,
qr

CselfO (q) =

∞
Y
(1 + t2m−1 )2
m=1

1 − tm

.

−
+
−
 r = 4, q = 3: k(SO+
8 (F3 )) = 250, k(SO8 (F3 )) = 224, and kself (O8 (F3 )) + kself (O8 (F3 )) =
37, giving upper bounds 324 and 298, both < 65536/81. (Lean: d4 ad plus q3 bound,
d4 ad minus q3 bound.)
P
 r ≥ 4, q ≥ 5 (u ≤ 1/5, t < 5/11): let τ = i≥2 t2i−1 = t3 /(1 − t2 ). Then τ ≤ 121
96 tu ≤
55
11
1
−4
4
on [0, 1/8] (and (8/7) = 4096/2401 <
96 u ≤ 96 < 8 . By convexity of y 7→ (1 − y)
7/4 = 1 + 6/8), (1 − τ )−4 ≤ 1 + 6τ . Since (1 + t)4 ≤ (16/11)4 = 65536/14641 < 5 and
1
4
4 = 1 (1 + 6u + u2 ), Lemma 5.2(2) gives
8 (1 + t) + (1 − t)
4
∞

∞

i=1

i=1

1Y
1
1Y
1
(1 + t2i−1 )4 +
(1 − t2i−1 )4 ≤ (1 + t)4 (1 + 6τ ) + (1 − t)4
8
8
8
8
1
1
55
≤ (1 + 6u + u2 ) + · 5 · 6 · u
4
8
96
1 9
1 2
< + u+ u .
4 2
4
−1
(Here 1650/768 < 3.) Moreover, Cdiff (q) < (41/121)(19/25)
= 3025/779 < 4 and
CselfO (q) ≤

(16/11)2
16384
(1 + t)2
≤
=
< 9,
2
2
2
(1 − τ ) (1 − t − t )
(7/8) (41/121)
2009

so (Cdiff (q) + 2CselfO (q))u2 < 22u2 . Combining with Lemmas 5.2(1) and 5.3 yields
CSO (q) + (Cdiff (q) + 2CselfO (q))u2


 


3
30
11 2
1 9
1 2
30
<
1+ u 1+ u +
+ u+ u
1 + u + 22u2 .
4
19
10
4 2
4
19
22937 2 129 3
2
Expanding the right-hand side gives 1+ 231
38 u+ 760 u + 76 u . Folding the excess at u into
231
1657 1
1303
129
8
u via u ≤ 1/5 yields 38 + 760 · 5 = 200 < 8 (and 76 < 56), proving < (1 + u) ≤ (1 + u)2r
for all q ≥ 5, r ≥ 4.

 r ≥ 5, q = 3: with t = 3−1/2 < 7/12 and Lemma 5.2(3),

CSO (3) + (Cdiff (3) + 2CselfO (3))(7/12)5 < 10.47 < 17.75 <
(Table 4).

13

1048576
= (4/3)10 ≤ (4/3)2r
59049


7. Types Dr and 2 Dr (char 2): SO±
2r (Fq ), r ≥ 4, even q ≥ 2. From Wall’s generating
±
±
functions [2] for k = k(SO2n (Fq )) (q even, n ≥ 1),
! ∞
∞
∞
X
Y
1 Y (1 + z i )2 3 Y 1
1
+
− n
2+
(k + k )z =
+
,
2
1 − zi
2
1 + zi
1 − qz i
2+

n=1
∞
X

i=1

i odd

(k + − k − )z n = 2

n=1

∞
Y
i=1

1
(1 + z i )(1 − qz 2i )

i=1

.

1
1
Factoring out F (z) in the first equation (noting (1+z i )(1−z
i ) = 1−z 2i , so both cofactors have
non-negative coefficients) and F (z 2 ) in the second, Lemma 5.1 yields k(SOϵ2r (Fq ))/q r ≤ CDe (q) +
Cdiff (q) q −r/2 , where
∞

∞

i=1

i=1

1 Y (1 + ui )2 Y 1
3Y
1
CDe (q) =
+
.
i
i
4
1−u
1−u
4
1 − u2i
i odd

−
 r = 4, q = 2: k(SO+
8 (F2 )) = 53 and k(SO8 (F2 )) = 39, both < 6561/16. (Lean:
d4 plus q2 bound, d4 minus q2 bound.)

 r ≥ 4, q ≥ 4 (u ≤ 1/4, t ≤ 1/2): bounding the odd subproduct by the full product
Q
(1−u2i )2
2 −3 gives C (q) < 1 (1 − u − u2 )−4 + 3 (1 − u2 − u4 )−1 , and
De
i≥1 (1−ui )3 < (1 − u − u )
4
4
Cdiff (q) < ((1 − 1/2 − 1/4)(1 − 1/4 − 1/16))−1 = 64/11 < 6. By Lemma 5.3,


1
20 4 3
6
CDe (q) + Cdiff (q)u2 <
1+ u +
1 + u2 + 6u2 .
4
11
4
5

6 2
2 has zero constant term and strictly
4 3
The difference (1+u)8 − 14 (1+ 20
11 u) + 4 (1+ 5 u )+6u
positive coefficients in degrees 1 through 8 (the subtracted polynomial has linear term 20/11,
so the difference has linear term 8 − 20/11 = 68/11 > 0), proving < (1 + u)8 ≤ (1 + u)2r .
 r ≥ 5, q = 2: using the rational upper bound t = 2−1/2 < 5/7 (since 25/49 > 1/2) and
Lemma 5.2(3), CDe (2) + Cdiff (2)(5/7)5 < 28.27 < 57.66 < 59049/1024 = (3/2)10 ≤ (3/2)2r
(Table 4).

Table 3: All 7 finite residual classical cases (verified in Lean 4.36.0 and verify zero float.py).
Group H(Fq )

Bound source

Sp4 (F2 )
Sp6 (F2 )
PGSp8 (F3 )
PCO+,◦
8 (F3 )
PCO−,◦
8 (F3 )
SO+
(F
2)
8
SO−
(F
2)
8

Exact k(Sp4 (F2 ))
Exact k(Sp6 (F2 ))
k(Sp8 (F3 )) + kself (Sp8 (F3 )) = 528 + 28
k(SO+
8 (F3 )) + 2kself (O8 (F3 )) = 250 + 74
k(SO−
8 (F3 )) + 2kself (O8 (F3 )) = 224 + 74
Exact k(SO+
8 (F2 ))
Exact k(SO−
8 (F2 ))

Value / UB

Target (q + 1)2r /q r

11
30
556
324
298
53
39

81/4
729/8
65536/81
65536/81
65536/81
6561/16
6561/16

Proof of Theorem 1.1. The lower bound is [4, Proposition 7.1]. For the upper bound and equality
characterization, let G be a connected reductive linear algebraic group over Fq with connected
center Z(G), defined over Fq (with standard Frobenius endomorphism, all characteristics including
p = 2), of dimension d and rank r, and let H = G/Z(G). If H is trivial, Proposition 2.2
and Lemma 2.1 give T (G(Fq )) ≤ (q + 1)r with equality iff G ∼
=Fq Ur1 . If H is nontrivial,
Propositions 3.2 and 3.3 together with Cases 1 through 7 of Section 5 establish (5) for every
absolutely simple adjoint factor in the Weil-restriction decomposition of H. By Lemma 2.3 and
Proposition 2.2, we obtain the strict inequality T (G(Fq )) < q (d−r)/2 (q + 1)r .
14


Table 4: Fixed-q exact rational Bernoulli-tail upper bounds (rounded up to 2 decimals) versus
normalized targets (q + 1)2r0 /q 2r0 = (1 + 1/q)2r0 (rounded down to 2 decimals). Exact truncation
parameters appear in Appendix A; exact fractions are stored in verify/results.json.
Family and range

Exact UB (⌈·⌉0.01 )

Target (⌊·⌋0.01 )

Exact target

8.29
7.23
16.31
11.73
10.47
28.27

11.39
9.98
25.62
17.75
17.75
57.66

729/64
65536/6561
6561/256
1048576/59049
1048576/59049
59049/1024

2

Ar (q = 2, r ≥ 3)
Br (q = 3, r ≥ 4)
Br = Cr (q = 2, r ≥ 4)
Cr (q = 3, r ≥ 5)
Dr , 2 Dr odd (q = 3, r ≥ 5)
Dr , 2 Dr even (q = 2, r ≥ 5)

6

Conclusion

We have established Conjecture 7.1 of Vinroot (2010) unconditionally for every connected
reductive linear algebraic group G over Fq with connected center Z(G), defined over Fq (with
standard Frobenius endomorphism, all characteristics including p = 2), of dimension d and rank
r, together with the exact equality characterization G ∼
=Fq Ur1 . In particular, the adjoint-quotient
2r
r
H
H
class-number inequality k(H(Fq )) < (q + 1) /q holds for all 13 families of absolutely simple
adjoint groups over Fq and may be of independent interest in counting problems and asymptotic
character theory of finite groups of Lie type.
Regarding the scope of our Lean 4.36.0 Pure-Init formalization, it verifies the discrete
Cauchy-Schwarz inequality, the abstract central-quotient and Weil-restriction reductions, the
twisted order-factor pairing lemmas, the polynomial inequalities for all 7 exceptional adjoint types
and the small-rank classical types (A1 , A2 , 2 A2 , B2 , B3 , C3ad , C4ad ), all 7 finite residual classical
inequalities, and the disconnected-center negative control for Sp4 (Fq ). External mathematical
inputs (the classification of reductive groups over Fq , Lang’s theorem, the characteristic-2
exceptional isogeny, Wall’s generating functions, Macdonald’s formulas, k(GLm (Fq )) ≤ q m ,
Fulman-Guralnick Table 1, and Vinroot’s lower bound) are cited rather than formalized; the
Python layers verify selected consequences, coefficient identities, rational tail bounds, finite
instances, and exact parity with the manuscript tables.

A

Verification Manifest for Read-Only Referee

A.1

Five-Layer Verification Suite

All scripts are self-contained inside the public MIT repository. Table 5 summarizes the five
verification layers and the exact finite ranges checked.

A.2

Exact Fixed-q Bernoulli-Tail Expressions
(4i−2)

odd (a), P odd (a), and I
Writing IK (a), PK (a), IK
(a) for the exact Bernoulli-tail upper bounds
K
K
of Lemma 5.2(3) with truncation K, and setting a3 = 7/12 > 3−1/2 and a2 = 5/7 > 2−1/2 ,
Table 4 evaluates:

 2 Ar (q = 2, r ≥ 3): P4 (1/2)I4 (1/2) = 4352/525 < 8.29;
(4i−2)

 Br (q = 3, r ≥ 4): I3 (1/3)3 I2

(1/3)2 < 7.23;
(4i−2)

 Br = Cr (q = 2, r ≥ 4): I4 (1/2)2 I2

(1/2) < 16.31;

 Cr (q = 3, r ≥ 5): P3 (1/3)4 I3 (1/3) + P4 (a3 )P3 (1/3)2 I3 (1/3)a53 < 11.73;

15


Table 5: Verification scripts, layers, and exact finite ranges checked.
Layer

File

1a

AST (0, 0, 0) gate on verify zero float.py:
0 float literals, 0 float/round calls, 0
floating-point imports.
verify/verify zero float.py Exact integer/Fraction/SymPy proofs: 7
exceptional polys (q ≥ 2); order bounds for all
13 types (2 Ar for 2 ≤ r ≤ 10, 2 Dr for
4 ≤ r ≤ 10, pairing lemma 1 ≤ a < b ≤ 8);
small-rank classical polys; all 6 rational
linearization polys; fixed-q Bernoulli tails
(q ∈ {2, 3}); Wall kself orbit check (p = 3, n ≤ 4
and p = 5, n ≤ 3); direct enumeration of
±,◦
±
O±
4 (F3 ), SO4 (F3 ), PCO4 (F3 ).
Parses Tables 1, 2, 3, 4 directly from
verify/check tex parity.py
paper/main.tex, checks exact parity with
verify/results.json, prose hygiene, and
presence of all 29 Lean theorems.
50-digit working-precision mpmath evaluation
verify/hp check.py
(N = 300 terms; truncation scale ≲ 10−45 at
t = 2−1/2 ) of all 6 classical infinite products at
q ∈ {2, 3, 4, 5, 7, 8, 9, 11}, printing
HP ALL PASS.
tests/test vinroot.py
pytest -v -W error: AST gate, closed-form
character degree sums (GLn , GUn for
1 ≤ n ≤ 6, q ≤ 9; GSp2n for 1 ≤ n ≤ 5, odd
q ≤ 9), Ur1 optimality negative control, Sp4
disconnected-center negative control, O− (4, 3)
non-square coset negative control, 2 Dr
pairing-order negative control, ATLAS checks
for k(PSL2 (q)) and k(PSp4 (3)) = 20.
lean/Vinroot/*.lean
Pure-Init Lean 4.36.0
(-DwarningAsError=true, zero sorry, admit,
native decide, or custom axioms), audited
via AuditAxioms.lean and leanchecker
--fresh Vinroot.

1b

1c

2

3

4

Exact check and finite ranges

verify/ast gate.py

 Dr , 2 Dr odd (q =3, r ≥ 5): 34 I3 (1/3)I2 (1/9) +
2P3odd (a3 )2 I4 (a3 ) a53 < 10.47;

1 odd
1
4
8 P3 (a3 ) + 8


I3 (1/3) + I4 (a3 )I3 (1/3) +

 Dr , 2 Dr even (q = 2, r ≥ 5): 14 P3odd (1/2)2 I3odd (1/2)I4 (1/2) + 34 I3 (1/4) + I6 (a2 )I4 (1/2)a52 <
28.27.

A.3

Verbatim List of Lean 4.36.0 Theorems

All 29 audited theorems reside in namespace Vinroot (files lean/Vinroot/Reduction.lean and
lean/Vinroot/AdjointBounds.lean) and depend only on axioms in {propext, Quot.sound}
(with the 7 concrete decide theorems depending on zero axioms):
Reduction and order lemmas (Reduction.lean):
 cauchy schwarz nat (propext, Quot.sound)
 pow add one le add one pow (propext, Quot.sound)
 central quotient reduction (propext, Quot.sound)

16


 central quotient reduction strict (propext, Quot.sound)
 weil factor step (propext, Quot.sound)
 pair twisted order lt (propext, Quot.sound)
 triality d4 order lt (propext, Quot.sound)

Exceptional and classical polynomial bounds (AdjointBounds.lean):
 g2 bound, triality d4 bound, f4 bound, e6 bound, twisted e6 bound, e7 bound,
e8 bound (propext, Quot.sound)
 a1 bound, a2 bound, twisted a2 bound, b2 bound, b3 bound, c3 ad bound, c4 ad bound
(propext, Quot.sound)

Finite residual bounds and negative control (AdjointBounds.lean):
 sp4 q2 bound, sp6 q2 bound, c4 ad q3 bound, d4 ad plus q3 bound,
d4 ad minus q3 bound, d4 plus q2 bound, d4 minus q2 bound (no axioms)
 sp4 simply connected exceeds bound (propext, Quot.sound)

References
[1] J. Fulman, A probabilistic approach to conjugacy classes in the finite symplectic and orthogonal
groups, J. Algebra 234 (2000), no. 1, 207-224 (arXiv:math/0003037).
[2] J. Fulman and R. Guralnick, Bounds on the number and sizes of conjugacy classes in finite
Chevalley groups with applications to derangements, Trans. Amer. Math. Soc. 364 (2012),
no. 6, 3023-3070 (arXiv:0902.2127).
[3] I. G. Macdonald, Numbers of conjugacy classes in some finite classical groups, Bull. Austral. Math. Soc. 23 (1981), 23-48.
[4] C. R. Vinroot, Character degree sums and real representations of finite classical groups of
odd characteristic, J. Algebra Appl. 9 (2010), no. 4, 633-658 (arXiv:0908.2398).
[5] G. E. Wall, On the conjugacy classes in the unitary, symplectic, and orthogonal groups,
J. Aust. Math. Soc. 3 (1963), 1-63.

17

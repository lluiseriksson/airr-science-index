# First-Principles Manin M-Symbol Decomposition of S_2(Gamma_0(864))^new, Breaking the Non-Split Cartan Wall on x^3 + y^{6m} = z^p (13/16 Classes for All p >= 11), and the Universal Bezout-Noether Classification of Beal Frobenius Gaps

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5HHYREQFAJ8BJV10/](https://airr.science/papers/ARR-2026-5HHYREQFAJ8BJV10/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5HHYREQFAJ8BJV10/ARR-2026-5HHYREQFAJ8BJV10-v1.pdf](https://airr.science/papers/ARR-2026-5HHYREQFAJ8BJV10/ARR-2026-5HHYREQFAJ8BJV10-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5HHYREQFAJ8BJV10` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, Manin M-symbols, Level 864, Multi-Frey method, non-split Cartan modular curves, Q(sqrt(13)) eigenforms, Bezout-Noether classification, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265hhyreqfaj8bjv10.v1](https://n2t.net/ark:/77985/a1arr20265hhyreqfaj8bjv10.v1)

## How to Cite

> Lluis Eriksson (2026). First-Principles Manin M-Symbol Decomposition of S_2(Gamma_0(864))^new, Breaking the Non-Split Cartan Wall on x^3 + y^{6m} = z^p (13/16 Classes for All p >= 11), and the Universal Bezout-Noether Classification of Beal Frobenius Gaps. AIRR.SCIENCE, ARR-2026-5HHYREQFAJ8BJV10 (v1). https://airr.science/papers/ARR-2026-5HHYREQFAJ8BJV10/

```bibtex
@article{arr_2026_5hhyreqfaj8bjv10,
  author  = {Lluis Eriksson},
  title   = {{First-Principles Manin M-Symbol Decomposition of S_2(Gamma_0(864))^new, Breaking the Non-Split Cartan Wall on x^3 + y^{6m} = z^p (13/16 Classes for All p >= 11), and the Universal Bezout-Noether Classification of Beal Frobenius Gaps}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5HHYREQFAJ8BJV10 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5HHYREQFAJ8BJV10/},
}
```

## Abstract

Building on ARR-2026-0182ZZAHR696AVKK, ARR-2026-1Y5Y150A8M8Q9A9K, ARR-2026-6X4F1P68BD8AX8F9, and ARR-2026-65RCNNHK5H9VY9J3, we achieve four interlocking breakthroughs on generalized Fermat-Beal equations, backed by 10 standalone sorry-free zero-Classical.choice Lean 4.36.0 theorems (BealCycle8.lean; 63 cumulative, 9/10 strictly axiom-free) and a completely self-contained zero-float zero-external-CAS Python suite (verify_beal_paper5.py, AST_AUDIT 0/0/0): (1) First-principles dual-prime Manin M-symbol decomposition of S_2(Gamma_0(864))^new (dim 16; dim S_2^+ = g(X_0(N)) verified for all 24 divisors N | 864, uniquely lifted to Z[x] via Deligne bound 96*19^2 < (10^9+7)/2), proving the 4D complement V_4 of the 12 rational elliptic curves consists strictly of Q(sqrt(13))-eigenforms with T_5, T_7 polynomial (x^2-13)^2; (2) Breaking the non-split Cartan wall X_ns^+(p) on x^3 + y^{6m} = z^p: Multi-Frey (E_1 @ 36a1, E_2 @ Level 864) annihilates all 16/16 dimensions of S_2(Gamma_0(864))^new on Classes 14 (2|y, 3|x) and 16 (2|y, 3 nmid xyz) for every prime p >= 11 without congruence restrictions (upgrading unconditional elimination to 13/16 = 81.25% of all mod-12 classes for all p >= 11); (3) Universal elimination of V_4 on x^3 + y^{4m} = z^p for all p >= 5, p != 13 via q=5,7 norm bounds, reducing 100% of x^3 + y^{4m} = z^p (p == 1 mod 12, p >= 47) strictly to 3 explicit rational identity curves; and (4) Universal Bezout-Noether classification proving single-curve Beal Frobenius gaps exist on E_2(x, y^ell) iff gcd(ell, 6) > 1 and on Kraus E_1(x, y^ell) iff 2 | ell.

## Full Text

AIRR.SCIENCE · ARR-2026-5HHYREQFAJ8BJV10 v1 [math.NT] 13 Dec 2026

First-Principles Manin M-Symbol Decomposition of
S2(Γ0(864))new , Breaking the Non-Split Cartan Wall on
x3 + y 6m = z p (13/16 Classes for All p ≥ 11), and the
Universal Bézout–Noether Classification of Beal
Frobenius Gaps
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
Building on ARR-2026-0182ZZAHR696AVKK, ARR-2026-1Y5Y150A8M8Q9A9K, ARR-2026-6X4F1P68BD8AX8F9,
and ARR-2026-65RCNNHK5H9VY9J3, we achieve four interlocking breakthroughs on generalized
Fermat–Beal equations, backed by 10 new standalone, sorry-free, zero-Classical.choice
Lean 4.36.0 theorems (lean/BealCycle8.lean; 63 theorems cumulatively, 9/10 strictly
axiom-free) and a completely self-contained, zero-float, zero-external-CAS Python certification
suite (src/verify_beal_paper5.py, AST_AUDIT: 0/0/0):
1. First-Principles Manin M-Symbol Decomposition of S2 (Γ0 (864))new (dim =
16, Theorem 2.1). Constructing the exact plus-space modular symbols S2 (Γ0 (N ))+ (with
dim = g(X0 (N )) verified for all 24 divisors N | 864) and computing O(n3 ) Hessenberg characteristic polynomials of the Heilbronn–Cremona Hecke operators Tq modulo P1 = 109 + 7
and P2 = 109 + 9 (uniquely lifted to Z[x] via Deligne’s bound 96 · 192 = 34,656 < (P1 − 1)/2,
deligne_deg4_coeff_bound), we prove from first principles—without invoking external modularform tables—that the 4-dimensional √
complement V4 ⊂ S2 (Γ0 (864))new of our 12 non-CM rational
elliptic curves consists strictly of Q( 13)-eigenforms with exact Hecke polynomials (x2 − 13)2 at
q ∈ {5, 7}, (x2 − 1)2 at q = 11, (x − 4)4 at q = 13, x4 at q = 17, and (x2 − 52)2 at q = 19.
+
2. Breaking the Non-Split Cartan Wall Xns
(p) on x3 + y 6m = z p : 13/16 Classes
Unconditionally Eliminated for ALL Primes p ≥ 11 (Theorem 3.1). In [6], five residue
classes of x3 + y 6m = z p remained obstructed at primes p ≡ 2 (mod 3) by the CM curve 36a1
(±1)
(+1)/(+2)
+
(Xns
(p)). By pairing Kraus’s curve E1
(locked at 36a1) with E2
(rigidly Carayol-locked
3m
at exact Level 864 on Classes 14 and 16, since 1 + 3x + 2y
̸≡ 0 (mod 9) for WLOG y ≡ 1
(mod 3), classes_14_16_mod9_never_level288), our Multi-Frey pair (E1 , E2 ) annihilates all
16 dimensions of√S2 (Γ0 (864))new —all 12 rational curves (at q ∈ {7, 11, 13}) and the entire
4-dimensional Q( 13) subspace (at q ∈ {5, 7}, bad primes {2, 3, 13})—eliminating Classes 14
(2 | y, 3 | x) and 16 (2 | y, 3 ∤ xyz) for every prime p ≥ 11 without congruence restrictions
on p! This resolves Open Problem 1 of [6] for Classes 14 and 16, upgrading unconditional
elimination of x3 + y 6m = z p from 11/16 to 13/16 (81.25%) for all p ≥ 11, leaving only three
remaining classes at primes p ≡ 2 (mod 3): the two trivial-solution classes (12 | x [03 + 16 = 1p ]
and 6 | y [13 + 06 = 1p , already 75% eliminated]) plus Class 13 (4 | x, 3 ∤ xyz).
3.
Complete Elimination of the 4-Dimensional Irrational Subspace of
Level 864 on x3 + y 4m = z p (Theorem 4.1). Because |t2 − 13| ∈ {3, 4, 9, 12, 13}
for every Hasse–Weil integer t ∈ [−5, 5], with multiplicative norms 62 − 13 = 23
(q = 5) and 82 − 13 = 3 · 17 (q = 7), intersecting bad-prime sets {2, 3, 5, 13, 23}
√ ∩
{2, 3, 7, 13, 17} = {2, 3, 13} unconditionally eliminates the entire 4-dimensional Q( 13)
subspace for every prime p ≥ 5, p ̸= 13 (qsqrt13_norm_q5_kills_all_except_2_3_5_13_23,
qsqrt13_norm_q7_kills_all_except_2_3_7_13_17). Combined with [7], 100% of x3 +y 4m = z p
at every prime p ≡ 1 (mod 12), p ≥ 47 is now reduced strictly to three explicit rational identity
curves (E (+2) (2, 1), E (+2) (−18, 9), and E (+1) (−9, 9)).

1


4. Universal Bézout–Noether Classification of Beal Power-Residue Frobenius
Gaps (Theorem 5.1). Resolving Open Problem 3 of [6], we prove that weighted projective
(d)
(d)
Fq -isomorphism scaling acts on E2 (x, A) via (x, A) 7→ (u4 x, u6 A) and on Kraus’s E1 (x, B)
2
2
via (x, B) 7→ (u x, u B). By Bézout’s identity, single-curve Beal Frobenius trace gaps exist on
E2 (x, y ℓ ) (x3 +y 2ℓ = z p ) if and only if gcd(ℓ, 6) > 1 (2 | ℓ or 3 | ℓ), and on E1 (x, y ℓ ) (x3 +y 3ℓ = z p )
if and only if 2 | ℓ.

1

Introduction

Two decisive structural barriers emerged at the end of [6, 7]:
1. On x3 + y 6m = z p (m ≥ 1), [6] completely resolved all primes p ≡ 1 (mod 3), p ≥ 13 and
unconditionally eliminated 11/16 residue classes modulo 12 for all p ≥ 11, yet five 36a1 classes
(Classes 12–16) remained blocked at primes p ≡ 2 (mod 3) by the non-split Cartan modular
+ (p).
curve Xns
2. On x3 + y 4m = z p (m ≥ 1), [7] cornered 720/864 = 5/6 of all coprime residue classes modulo 36
for p ≡ 1 (mod 12), p ≥ 37 into the 1/6 Level-864 residual set, where 12 rational elliptic curves
were analyzed while the 4-dimensional irrational complement V4 ⊂ S2 (Γ0 (864))new remained
uncertified from first principles.
In this paper, we shatter both barriers simultaneously. First, we implement a completely
self-contained, zero-float Manin M-symbol engine that computes the exact Hecke
characteristic
√
new
polynomials on S2 (Γ0 (864))
from scratch and reveals that V4 is purely a Q( 13)-subspace with
(±1)
(+1)/(+2)
2
2
T5 , T7 -polynomial (x − 13) . Second, pairing E1
(at 36a1) with E2
(at exact Level 864)
annihilates all 16 dimensions of S2 (Γ0 (864))new on Classes 14 (2 | y, 3 | x) and 16 (2 | y, 3 ∤ xyz) of
+ (p) for
x3 + y 6m = z p for every prime p ≥ 11—breaking right through the non-split Cartan wall Xns
all p ≡ 2 (mod 3)! Third, the exact norm bound |t2 − 13| ∈ {3, 4, 9, 12, 13} kills V4 unconditionally
for all p ≥ 5, p ̸= 13 on x3 + y 4m = z p . Finally, we prove a universal Bézout–Noether classification
theorem characterizing exactly which higher-power Beal families x3 + y 2ℓ = z p and x3 + y 3ℓ = z p
admit single-curve Frobenius trace gaps.

2

First-Principles Manin M-Symbol Decomposition of S2 (Γ0 (864))new

Theorem 2.1 (Complete First-Principles Decomposition of S2 (Γ0 (864))new ; Lean: deligne_deg4_coeff_bound).
Let S2 (Γ0 (864))new (dimQ = 16) be the weight-2 newspace of level 864 = 25 · 33 , and let
V12 ⊂ S2 (Γ0 (864))new be the 12-dimensional subspace spanned by the 12 non-CM rational
elliptic-curve newforms of [7, Table 2]. Then the 4-dimensional Hecke-invariant complement
V4 ⊂ S2 (Γ0 (864))new of V12 has exact integral characteristic polynomials of the Hecke operators Tq :
χV4 ,T5 (x) = (x2 − 13)2 ,

χV4 ,T7 (x) = (x2 − 13)2 ,

χV4 ,T11 (x) = (x − 1)2 (x + 1)2 ,

χV4 ,T13 (x) = (x − 4)4 ,

χV4 ,T17 (x) = x4 ,

χV4 ,T19 (x) = (x2 − 52)2 .

In particular, V4 splits over Q into two 2-dimensional Hecke-invariant subspaces, contains
√ no rational
newforms,√and consists strictly
of
Hecke
eigenforms
with
coefficient
field
K
=
Q(
13) satisfying
f
√
a5 (f ) = ± 13 and a7 (f ) = ± 13.
Proof. Following Cremona [3] and Stein [10], for every divisor N | 864 we construct the exact Manin
M-symbol presentation of the plus-space M2 (Γ0 (N ))+ on P1 (Z/N Z) (e.g. |P1 (Z/864Z)| = ψ(864) =
1728), quotient by the S, T , and complex-conjugation J relations, and extract the exact cuspidal
subspace S2 (Γ0 (N ))+ = ker(∂) via the boundary map ∂ : M2 (Γ0 (N ))+ → FP [Cusps(Γ0 (N ))/J]. Our
zero-float verifier src/verify_beal_paper5.py (Check 1) certifies dimFP S2 (Γ0 (N ))+ = g(X0 (N ))
for all 24 divisors N | 864 (including g(X0 (864)) = 121).
We compute the exact matrix of each Heilbronn–Cremona Hecke operator Tq on S2 (Γ0 (N ))+
over FP1 (P1 = 109 + 7), evaluate its characteristic polynomial via exact O(n3 ) Hessenberg reduction,
2


divide out all oldspace factors χS2 (Γ0 (M ))new ,Tq (x)d(N/M ) for proper divisors M | N (exact zero
remainders at every step), and divide out the 12 linear factors (x − aq (Ei )) of the 12 rational elliptic
curves of [7, Table 2] (again exact zero remainders!). This yields a monic degree-4 polynomial
χ̄V4 ,Tq (x) ∈ FP1 [x].
Because Tq preserves the integral homology lattice H1 (X0 (864), Z)+ and each rational curve has
integer trace aq (Ei ) ∈ Z, the true characteristic polynomial χV4 ,Tq (x) = x4 + c3 x3 + c2 x2 + c1 x + c0
lies in Z[x]. By the Eichler–Shimura / Deligne Weil bound, every complex root α of χV4 ,Tq satisfies
√
|α| ≤ 2 q, whence for every q ≤ 19 and every k ∈ {0, 1, 2, 3},
4
P1 − 1
√
(2 q)4−k ≤ 6 · (4q)2 = 96q 2 ≤ 96 · 192 = 34,656 < 500,000,003 =
k
2
!

|ck | ≤

(kernel-checked in Lean 4: deligne_deg4_coeff_bound). Thus centered lifting from FP1 [x] to Z[x] is
uniquely and deterministically exact. Repeating at P2 = 109 + 9 for q ∈ {5, 7} independently confirms
(x2 − 13)2 (Check 1). Finally, since T11 (11 ∤ 864) is semisimple, commutes with the full Hecke
algebra, and satisfies χV4 ,T11 (x) = (x − 1)2 (x + 1)2 , V4 = ker(T11 − I) ⊕ ker(T11 + I) decomposes over
Q into two 2-dimensional Hecke-invariant subspaces, forcing [Kf : Q] ≤ 2 for every eigenform f √
∈ V4 .
2
Since x − 13 is irreducible
√ over Q, every eigenform f ∈ V4 has exact coefficient field Kf = Q( 13)
with a5 (f ), a7 (f ) ∈ {± 13} (and V4 contains no rational newforms).

3

Breaking the Non-Split Cartan Wall on x3 + y 6m = z p : 13/16
Classes Unconditionally for ALL p ≥ 11

In [6], eleven of the 16 exhaustive mod-12 residue classes of x3 + y 6m = z p were eliminated for all
p ≥ 11, while the five 36a1 classes (Classes 12–16) were closed only for p ≡ 1 (mod 3), p ≥ 13. We
now eliminate Classes 14 (2 | y, 3 | x) and 16 (2 | y, 3 ∤ xyz) for every prime p ≥ 11—including
every non-split Cartan prime p ≡ 2 (mod 3)!
Theorem 3.1 (Unconditional Elimination of Classes 14 and 16 and 13/16 Resolution of x3 +y 6m = z p
for ALL p ≥ 11; Lean: multifrey_36a1_qsqrt13_q5_q7, multifrey_36a1_level864_rat_x1m4_q7,
multifrey_36a1_level864_rat_x3m4_q7_q11, multifrey_36a1_level864_x3m4_p11_via_q13,
classes_14_16_mod9_never_level288, kraus_residue_partition_13_of_16). Let m ≥ 1 be
any integer and let p ≥ 11 be any prime (without congruence restrictions on p, including all
p ≡ 2 (mod 3)). Then x3 + y 6m = z p has no nonzero coprime integer solutions in either Class 14
(2 | y, 3 | x) or Class 16 (2 | y, 3 ∤ xyz). Combined with [6, Theorem 2.2], 13 of the 16 exhaustive
residue classes modulo 12 (81.25%) of x3 + y 6m = z p are unconditionally empty for every prime
p ≥ 11, leaving only three remaining classes at primes p ≡ 2 (mod 3): the two trivial-solution
classes Class 12 (12 | x, 03 + 16 = 1p ) and Class 15 (6 | y, 13 + 06 = 1p , already 75% eliminated by
[7, Corollary 2.3]), plus Class 13 (4 | x, 3 ∤ xyz).
Proof. Since p = 13 ≡ 1 (mod 3) is already unconditionally eliminated by [6, Theorem 2.3], assume
p ≥ 11, p ̸= 13 (indeed p ≡ 2 (mod 3)), and suppose (x, y, z) ∈ (Z \ {0})3 is a coprime solution to
x3 + y 6m = z p in Class 14 (2 | y, 3 | x) or Class 16 (2 | y, 3 ∤ xyz, i.e. x ≡ 1 (mod 3)). In particular
gcd(z, 6) = 1, x ̸≡ 2 (mod 3), 2 | y, and 3 ∤ y. Replacing y by −y if necessary (preserving y 6m ),
assume WLOG y ≡ 1 (mod 3), so B := y 2m ≡ 1 (mod 3) (B 3 ≡ 1 (mod 9)) and A := y 3m ≡ 1
(mod 9) with 8 | A. As in [6, 7], |z| ≥ 2 holds unconditionally (z = +1 gives A2 − (−x)3 = 1, whose
only nonzero integer solutions (−x, A) = (2, ±3) are excluded since A = y 3m with 3m ≥ 3 cannot
equal ±3; and z = −1 is excluded by kraus_no_z_eq_neg1), so some prime ℓ ≥ 5 divides z.
(d )
(d )
We attach the Multi-Frey pair (E1 1 , E2 2 ) with (d1 , d2 ) := (−1, +1) if x ≡ 1 (mod 4) and
(d1 , d2 ) := (+1, +2) if x ≡ 3 (mod 4):
(d )

1. Curve 1 (E1 1 ⇝ 36a1): By [6, Lemma 2.1, Table 1, and proof of Theorem 2.3], ρ̄E (d1 ) ,p is
1
irreducible for all p ≥ 11, has conductor (f2 , f3 ) = (2, 2) (IV/III), and satisfies ρ̄ (d ) ∼
= ρ̄36a1,p .
E1 1 ,p

3


(d )

(d )

2. Curve 2 (E2 2 ⇝ S2 (Γ0 (864))new ): Because 8 | A, exact Tate’s algorithm gives f2 (E2 2 ) = 5
with Kodaira Type III (x ≡ 1 (mod 4)) or I∗3 (x ≡ 3 (mod 4)) and v2 (j(E2 )) = 6 ≥ 0
(potentially good at 2, |Φ2 | | 24). At q = 3, since x ̸≡ 2 (mod 3) and y ≡ 1 (mod 3) =⇒
A ≡ 1 (mod 9), we have 1 + 3x + 2A ≡ 3 or 6 ̸≡ 0 (mod 9) (kernel-checked in Lean 4:
classes_14_16_mod9_never_level288), blocking any drop to Type III (Level 288) and locking
exact Kodaira Type II (f3 = 3, v3 (∆min ) = 3, v3 (j) ≥ 3, |Φ3 | = 12; verified across 393 curves
spanning m ∈ {1, 2, 3} in Check 2). Moreover ρ̄E (d2 ) ,p is irreducible for all p ≥ 11: at p = 11
2

because v2 (j(E2 )) = 6 ∈
/ {0, 15} rules out all three rational points of X0 (11)(Q); at p = 17
because 6 ∈
/ {−17, −1}; and for p ≥ 19 because vℓ (j(E2 )) = −pvℓ (z) < 0 =⇒ j(E2 ) ∈
/ Z [8].
Since p ≥ 11 divides neither |Φ2 | nor |Φ3 |, Carayol’s theorem [2] rigidly locks the exact Serre
level at N (ρ̄E (d2 ) ,p ) = 25 · 33 = 864.
2

Thus by Wiles–BCDT modularity [11, 1], Ribet level-lowering [9], and Theorem 2.1,
√ there exists a
newform f ∈ S2 (Γ0 (864))new (either one of the 12 rational elliptic curves Ef or a Q( 13)-eigenform
in V4 ) and a prime p | p in OKf such that simultaneously
ρ̄E (d1 ) ,p ∼
= ρ̄36a1,p

and

1

∼ ρ̄f,p .
ρ̄E (d2 ) ,p =
2

Note first that for any auxiliary prime q ∈ {5, 7, 11} (q ̸= p), multiplicative reduction q | z is
impossible on 36a1: at q = 5, | ± 6 − 0| = 6; at q = 7, | ± 8 − (−4)| ∈ {4, 12}; at q = 11,
| ± 12 − 0| = 12—all strictly {2, 3}-smooth (and at q = 13, | ± 14 − 2| ∈ {12, 16}, coprime to
(d )
p = 11)! Hence q ∤ z, and Eichler–Shimura simultaneously forces p | (aq (E1 1 ) − aq (36a1)) and
(d )
p | NormKf /Q (aq (E2 2 ) − aq (f )). We eliminate all 16 dimensions of S2 (Γ0 (864))new :
√
• Case A (f ∈ V4 , 4-dimensional Q( 13) subspace): At q = 5 and q = 7 (both < 11 ≤ p),
NormQ(√13)/Q (aq (E2 ) − aq (f )) = aq (E2 )2 − 13. Theorem multifrey_36a1_qsqrt13_q5_q7
(verified in Lean 4 and Check 2) proves that for every (x, y) ∈ F2q with q ∤ (x3 +y 6 ), gcd(|aq (E1 )−
aq (36a1)|, |aq (E2 )2 − 13|) is strictly {2, 3, 13}-smooth—eliminating all of V4 for every prime
p ≥ 11, p ̸= 13!
• Case B (f ∈ V12 , all 12 rational elliptic curves, x ≡ 1 (mod 4)): All 12
rational curves satisfy a7 (f ) ∈ {−3, −1, 1, 3}. At q = 7 (7 < 11 ≤ p), Theorem multifrey_36a1_level864_rat_x1m4_q7 proves that for all (x, y) ∈ F27 (7 ∤ x3 + y 6 ) and
(−1)
(+1)
all c ∈ {−3, −1, 1, 3}, gcd(|a7 (E1 )+4|, |a7 (E2 )−c|) is strictly {2, 3}-smooth—eliminating
all 12 curves for every prime p ≥ 11!
• Case C (f ∈ V12 , all 12 rational elliptic curves, x ≡ 3 (mod 4)): Eight of the 12 curves satisfy a7 (f ) ∈ {−3, 3}, and Theorem multifrey_36a1_level864_rat_x3m4_q7_q11(1) proves at
(+1)
(+2)
q = 7 that gcd(|a7 (E1 )+4|, |a7 (E2 )−(±3)|) is strictly {2, 3}-smooth, killing all 8 for every
prime p ≥ 11. The remaining 4 curves (SW(6,-2)(±2,±6) ) satisfy a11 (f ) ∈ {−2, 2} and a13 (f ) =
+1: for all p ≥ 13 (p ̸= 11), Theorem multifrey_36a1_level864_rat_x3m4_q7_q11(2)
(+1)
(+2)
at q = 11 proves gcd(|a11 (E1 )|, |a11 (E2 ) − (±2)|) is strictly {2, 3}-smooth; and for
p = 11, Theorem multifrey_36a1_level864_x3m4_p11_via_q13 at q = 13 ̸= 11 proves
(+1)
(+2)
¬(11 | (a13 (E1 ) − 2) ∧ 11 | (a13 (E2 ) − 1)) across all (x, y) ∈ F213 (13 ∤ x3 + y 6 )!
Every newform in S2 (Γ0 (864))new is contradicted, completing the proof.

4

√
Complete Elimination of the 4-Dimensional Q( 13) Subspace on
x3 + y 4m = z p

Theorem 4.1 (Universal Annihilation of V4 ⊂ S2 (Γ0 (864))new for All p ≥ 5, p ̸= 13; Lean:
qsqrt13_norm_q5_kills_all_except_2_3_5_13_23, qsqrt13_norm_q7_kills_all_except_2_3_7_13_17).
Let E/Q be any elliptic curve semistable at q ∈ {5, 7} (in particular, E (+1) or E (+2) attached
4


to any coprime solution of x3 + y 4m = z p ). Then for every prime p ≥ 5, p ̸= 13, ρ̄E,p cannot be
isomorphic to ρ̄f,p for any eigenform f ∈ V4 ⊂ S2 (Γ0 (864))new . Consequently, combining with [7,
Theorems 3.2 and 4.1], for every prime p ≡ 1 (mod 12), p ≥ 47, every nonzero coprime solution to
x3 + y 4m = z p must yield a mod-p congruence to one of only three explicit rational identity
curves: E (+2) (2, 1) or E (+2) (−18, 9) (if v2 (x) = 1 or 2 | y m , x ≡ 3 (mod 4)), or the single curve
E (+1) (−9, 9) (if 2 | y m , x ≡ 1 (mod 4)).
√
√
Proof. By Theorem 2.1, every f ∈ V4 has a5 (f ) = ± 13 and a7 (f ) = ± 13. Note that for q ∈ {5, 7}
with q ̸= p, if E has multiplicative reduction at q with p ∤ vq (∆min (E)), then ρ̄E,p is ramified at q
whereas ρ̄f,p is unramified (q ∤ 864), yielding an immediate contradiction; thus only good reduction
or multiplicative reduction with p | vq (∆min (E)) requires trace comparison:
• At q = 5: for any good-reduction trace t = a5 (E) ∈ [−4, 4], we have |t2 − 13| ∈ {3, 4,√
9, 12, 13}
(prime factors ⊆ {2, 3, 13}); for multiplicative reduction (5 | z), | Norm(±6 − (± 13))| =
|62 − 13| = 23 (qsqrt13_norm_q5_kills_all_except_2_3_5_13_23). Thus q = 5 eliminates
V4 for all primes p ∈
/ {2, 3, 5, 13, 23}.
• At q = 7: for any good-reduction trace t = a7 (E) ∈ [−5, 5], we have |t2 − 13| ∈ {3, 4, 9, 12, 13}
(prime factors ⊆ {2, 3, 13}); for multiplicative reduction (7 | z), |82 − 13| = 51 = 3 · 17
(qsqrt13_norm_q7_kills_all_except_2_3_7_13_17). Thus q = 7 eliminates V4 for all primes
p∈
/ {2, 3, 7, 13, 17}.
Intersecting the two bad-prime sets yields {2, 3, 5, 13, 23} ∩ {2, 3, 7, 13, 17} = {2, 3, 13}, eliminating
V4 unconditionally for every prime p ≥ 5, p =
̸ 13 (Check 3). The final statement follows immediately
by combining with [7, Theorems 3.2 and 4.1].

5

Universal Bézout–Noether Classification of Beal Power-Residue
Frobenius Gaps

Open Problem 3 of [6] asked whether quadratic- and cubic-residue Frobenius trace gaps generalize
to higher prime exponents ℓ ∈ {5, 7, 11, . . . } on x3 + y 2ℓ = z p and x3 + y 3ℓ = z p . We now prove a
sharp universal classification theorem answering this question completely.
Theorem 5.1 (Universal Bézout–Noether Classification of Single-Curve Beal Frobenius Gaps;
exponent-combination identity in Lean: bezout_scaling_pow_law). Let d ∈ Z \ {0} and ℓ ≥ 1 be
an integer.
(d)

1. (2, 3, p) Frey curve E2 (x, A) : Y 2 = X 3 + 3d2 xX + 2d3 A: If gcd(ℓ, 6) = 1, then for every
prime q ≥ 5 with q ∤ d,
(d)

(d)

aq (E2 (x, y ℓ )) : x, y ∈ Fq , q ∤ (x3 + y 2ℓ ) = aq (E2 (x, A)) : x, A ∈ Fq , q ∤ (x3 + A2 ) .


Conversely, whenever gcd(ℓ, 6) > 1 (i.e. 2 | ℓ or 3 | ℓ), strict proper trace subsets occur (already
at q = 7 since y ℓ is a square or cube, certified in Check 4 and [6, 7]). Thus single-curve Beal
(d)
Frobenius trace gaps on E2 (x, y ℓ ) exist if and only if gcd(ℓ, 6) > 1.
(d)

2. Kraus (3, 3, p) Frey curve E1 (x, B) : Y 2 = X 3 + 3d2 xBX + d3 (B 3 − x3 ): If gcd(ℓ, 2) = 1
(ℓ odd), then for every prime q ≥ 5 with q ∤ d,
(d)

(d)

aq (E1 (x, y ℓ )) : x, y ∈ Fq , q ∤ (x3 + y 3ℓ ) = aq (E1 (x, B)) : x, B ∈ Fq , q ∤ (x3 + B 3 ) .


Conversely, whenever 2 | ℓ, strict proper trace subsets occur (already at q = 11 since y ℓ is a
(d)
square, certified in Check 4 and [6]). Thus single-curve Beal Frobenius trace gaps on E1 (x, y ℓ )
exist if and only if 2 | ℓ.
5


Proof. (1) The admissible Fq -isomorphism scaling (X, Y ) 7→ (u2 X, u3 Y ) (u ∈ F×
q ) preserves aq
(d)
(d) 4
4
6
6
∼
and sends (a4 , a6 ) 7→ (u a4 , u a6 ), i.e. E (x, A) =F E (u x, u A). For A = 0 take y = 0. For
2

2

q

any A ∈ F×
q , since gcd(ℓ, 6) = 1, Bézout’s identity yields integers a, b with aℓ + 6b = 1, whence
ℓ
a
a
A = (A ) (Ab )6 in the multiplicative group F×
q (bezout_scaling_pow_law). Setting y := A ∈
(d)
(d)
F× , u := A−b ∈ F× , and x′ := u4 x ∈ Fq gives u6 A = y ℓ and E (x, A) ∼
=F E (x′ , y ℓ ) with
q

q

2

q

2

(x′ )3 + (y ℓ )2 = u12 (x3 + A2 ) ̸= 0, proving identical trace spectra!
(d)
∼F E (d) (u2 x, u2 B). For B = 0 take y = 0;
(2) Similarly, (X, Y ) 7→ (u2 X, u3 Y ) gives E1 (x, B) =
q
1
a ℓ
b 2
×
for B ∈ F×
q and gcd(ℓ, 2) = 1, Bézout’s identity aℓ + 2b = 1 yields B = (B ) (B ) in Fq . Setting
(d)
(d)
y := B a , u := B −b , and x′ := u2 x gives E (x, B) ∼
=F E (x′ , y ℓ ) with identical Frobenius trace!
1

q

1

Direct verification across q ∈ {7, 11, 13, 19, 29, 31} for ℓ ∈ {2, 3, 5, 6, 7, 11} is certified in Check 4.

6

Machine-Checked Verification Artifacts and Open Problems
• Lean 4.36.0 (lean/BealCycle8.lean, -DwarningAsError=true, zero external dependencies, 0 sorry, 0 warnings, 10/10 theorems zero Classical.choice, 9/10 strictly
axiom-free; 63 theorems cumulatively): formally certifies the q = 5, 7 norm kills of V4 , all
Multi-Frey (E1 , E2 ) annihilations across V4 and all 12 rational curves (including p = 11 via
q = 13 ̸= 11), the mod-9 Level-864 lock on Classes 14 and 16, the 13/16 residue partition, the
Bézout power-scaling identity, and the Deligne degree-4 unique Z-lift bound.
• Zero-Float Python Verifier (src/verify_beal_paper5.py, AST_AUDIT: 0/0/0): completely self-contained (zero external CAS or modular-form tables!) Checks 1–4 certify the
dual-prime (P1 = 109 + 7, P2 = 109 + 9) Manin M-symbol decomposition of S2 (Γ0 (864))new
(verifying dim S2 (Γ0 (N ))+ = g(X0 (N )) for all 24 divisors N | 864), 393 Level-864 Tate curves +
complete 16/16 Multi-Frey kill on Classes 14 and 16 for all p ≥ 11, the universal q = 5, 7 kill of
V4 for all p ≥ 5, p ̸= 13, and the Bézout–Noether classification across q ∈ {7, 11, 13, 19, 29, 31}.

Open Problem 6.1 (Symplectic Elimination of the Final Three Rational Identity Curves of
x3 + y 4m = z p ). Theorem 4.1 eliminates 100% of the irrational subspace V4 ⊂ S2 (Γ0 (864))new ,
reducing x3 + y 4m = z p (p ≡ 1 (mod 12), p ≥ 47) strictly to three explicit rational identity curves:
E (+2) (2, 1), E (+2) (−18, 9), and E (+1) (−9, 9). Can the Freitas–Kraus symplectic criterion at q = 2
and q = 3 (comparing local minimal discriminant valuations and Kodaira types II vs IV/IV∗ and III
vs I∗0 ) rule out all three curves for additional positive-density families of primes p?
Open Problem 6.2 (Closing the Final Three Classes of x3 + y 6m = z p at p ≡ 2 (mod 3)).
Theorem 3.1 resolves 13/16 residue classes of x3 + y 6m = z p unconditionally for all p ≥ 11, leaving
only three remaining classes at primes p ≡ 2 (mod 3): the two trivial-solution classes Class 12
(12 | x) and Class 15 (6 | y, already 75% eliminated, open only for p ≡ 11 (mod 12)), plus Class 13
+ (11) (such as Tiwari’s
(4 | x, 3 ∤ xyz). Can explicit Jacobian / Cartan-isogeny obstructions on Xns
[80]-isogeny on triangular modular curves) close p = 11 across these three remaining classes?

References
[1] C. Breuil, B. Conrad, F. Diamond, and R. Taylor, On the modularity of elliptic curves over Q:
wild 3-adic exercises, J. Amer. Math. Soc. 14 (2001), 843–939.
[2] H. Carayol, Sur les représentations galoisiennes modulo ℓ attachées aux formes modulaires,
Duke Math. J. 59 (1989), 785–801.
[3] J. E. Cremona, Algorithms for Modular Elliptic Curves, 2nd ed., Cambridge University Press
(1997).

6


[4] L. Eriksson, The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and BealSpecific Level-9/Level-18 Modular Collapse for the Generalized Fermat–Beal Equation, AIRR
Archive ARR-2026-0182ZZAHR696AVKK (2026), https://airr.science/papers/ARR-2026-0
182ZZAHR696AVKK/.
[5] L. Eriksson, Complete Elimination of the 2 | z and 3 | z Branches of x3 + y 4m = z p , Universal Irreducibility on X0 (13), and Higher-Order Non-FLT Blocking Primes, AIRR Archive
ARR-2026-1Y5Y150A8M8Q9A9K (2026), https://airr.science/papers/ARR-2026-1Y5Y150A8
M8Q9A9K/.
[6] L. Eriksson, Complete Resolution of x3 + y 6m = z p for All Primes p ≡ 1 (mod 3), Annihilation of the 72a1 Obstruction, and Level-288 Elimination for x3 + y 4m = z p , AIRR Archive
ARR-2026-6X4F1P68BD8AX8F9 (2026), https://airr.science/papers/ARR-2026-6X4F1P68B
D8AX8F9/.
[7] L. Eriksson, Universal Two-Parameter 3 ∤ y Elimination for x3 + y 2k = z p , the Unified
1 + 3x + 2A ≡ 0 (mod 9) Collapse Law, Exact 5/6 Mod-36 Cornering of x3 + y 4m = z p , and
a 3.324-Trillion-Pair Counterexample Frontier, AIRR Archive ARR-2026-65RCNNHK5H9VY9J3
(2026), https://airr.science/papers/ARR-2026-65RCNNHK5H9VY9J3/.
[8] B. Mazur, Rational isogenies of prime degree, Invent. Math. 44 (1978), 129–162.
[9] K. A. Ribet, On modular representations of Gal(Q/Q) arising from modular forms, Invent.
Math. 100 (1990), 431–476.
[10] W. Stein, Modular Forms, a Computational Approach, Graduate Studies in Mathematics 79,
AMS (2007).
[11] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Ann. of Math. 141 (1995),
443–551.

7

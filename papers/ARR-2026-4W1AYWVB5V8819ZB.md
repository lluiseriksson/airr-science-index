# Exact Minimax Duality and Sharp World Records for the Two-Copy Matus-Csirmaz Sum-Difference Hierarchy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4W1AYWVB5V8819ZB/](https://airr.science/papers/ARR-2026-4W1AYWVB5V8819ZB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4W1AYWVB5V8819ZB/ARR-2026-4W1AYWVB5V8819ZB-v1.pdf](https://airr.science/papers/ARR-2026-4W1AYWVB5V8819ZB/ARR-2026-4W1AYWVB5V8819ZB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4W1AYWVB5V8819ZB` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Number Theory, Information Theory
- **Keywords:** Sum-difference inequality, Gyarmati-Hennecart-Ruzsa constant C_3a, Non-Shannon information inequalities, Matus inequalities, Csirmaz-Csirmaz inequalities, Madiman-Ruzsa submodularity, Exact minimax duality, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264w1aywvb5v8819zb.v1](https://n2t.net/ark:/77985/a1arr20264w1aywvb5v8819zb.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Minimax Duality and Sharp World Records for the Two-Copy Matus-Csirmaz Sum-Difference Hierarchy. AIRR.SCIENCE, ARR-2026-4W1AYWVB5V8819ZB (v1). https://airr.science/papers/ARR-2026-4W1AYWVB5V8819ZB/

```bibtex
@article{arr_2026_4w1aywvb5v8819zb,
  author  = {Lluis Eriksson},
  title   = {{Exact Minimax Duality and Sharp World Records for the Two-Copy Matus-Csirmaz Sum-Difference Hierarchy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4W1AYWVB5V8819ZB (v1)},
  url     = {https://airr.science/papers/ARR-2026-4W1AYWVB5V8819ZB/},
}
```

## Abstract

We sharpen the universal two-set sum-difference inequality in arbitrary abelian groups and the Gyarmati-Hennecart-Ruzsa (GHR) sum-difference constant C_3a, and we establish the exact minimax ceiling of the two-copy Matus-Csirmaz-Madiman-Ruzsa entropic framework introduced by Kleinwaks (2026). First, via a compact pure-integer direct-symmetric two-copy certificate employing only 22 elemental Shannon inequalities, 1 support bound, and 9 non-Shannon inequalities across 5 symmetry orbits (driven by a new 5-variable M_1[acbd] cut on (X_1+Y_2, Y_1+X_2) and (X_1-X_2, Y_1-Y_2)), we prove that for every abelian group G and all finite subsets X, Y in G, |X-Y| <= |X+Y|^{lambda_infty} with lambda_infty = (814e - 237)/(455e + 122) = 1.453970341222..., and consequently C_3a <= 2 - 1/lambda_infty = (1173e - 596)/(814e - 237) = 1.312228061571..., strictly improving Kleinwaks's standing records (1.454277448906... and 1.312373302115...) while compressing the certificate from 10 orbits (27 Shannon rows, symmetrized denominator 22882) to 5 orbits (22 Shannon rows, symmetrized denominator 2925). Second, we discover the exact closed-form infinite grid extremizer g*(i,j) = L* - alpha p_{j-1} + i alpha p_j (0 <= i <= j, j >= 2), with alpha = 359/(455e+122) and p_j = sum_{m=j+1}^infty (m-j)/m!, proving exact sharpness of the infinite Madiman-Ruzsa grid lemma. Third, we construct an explicit symbolic primal polymatroid h*(beta) in (Q + Q*beta)^181 (beta = (455e+122)^{-1}, common denominator D = 7,371,000) on the 24-form (588-subspace) two-copy lattice K_sym, uniquely pinned at full rank 181/181, matching g* on the boundary, satisfying all 3,521 elemental Shannon inequalities and all 7 copy-independence identities over exact Q(beta), and exhaustively certified with zero floating-point operations (exact 128-bit integer arithmetic) to satisfy every M_k and C_k inequality for all k in N across all 462 rank-<=3 subspaces (13,046,880 five-tuples checked, 0 failures). All dual, grid, Taylor bracket, world-record gap, and extremizer theorems are kernel-verified in standalone Init-only Lean 4.36.0 (-DwarningAsError=true, zero sorryAx, zero compiler-trust axioms), and all certificates are independently verified with zero floating-point arithmetic.

## Full Text

AIRR.SCIENCE · ARR-2026-4W1AYWVB5V8819ZB v1 [Mathematics] 9 Dec 2026

Exact Minimax Duality and Sharp World Records for
the Two-Copy Matúš–Csirmaz Sum–Difference
Hierarchy
Lluı́s Eriksson
Eriksson Lab (airr.science)

·

Record ID: ARR-2026-4W1AYWVB5V8819ZB

December 9, 2026

Abstract
We sharpen the universal two-set sum–difference inequality in arbitrary abelian groups
and the Gyarmati–Hennecart–Ruzsa (GHR) sum–difference constant C3a , and we establish the
exact minimax ceiling of the two-copy Matúš–Csirmaz–Madiman–Ruzsa entropic framework
introduced by Kleinwaks (2026). First, via a compact pure-integer direct-symmetric two-copy
certificate employing only 22 elemental Shannon inequalities, 1 support bound, and 9 non-Shannon
inequalities across 5 symmetry orbits (driven by a new 5-variable M1 [acbd] cut on (X1 +Y2 , Y1 +X2 )
and (X1 − X2 , Y1 − Y2 )), we prove that for every abelian group G and all finite subsets X, Y ⊂ G,
|X − Y | ≤ |X + Y |λ∞ ,

λ∞ =

814 e − 237
= 1.453970341222 . . . ,
455 e + 122

and consequently, via the multiscale packing transfer,
C3a ≤ 2 −

1173 e − 596
1
=
= 1.312228061571 . . . .
λ∞
814 e − 237

This strictly improves Kleinwaks’s standing records 9451e−3286
5378e+787 = 1.454277448906 . . . and
13524e−7359
=
1.312373302115
.
.
.
while
reducing
the
two-copy
certificate from 10 non-Shannon
9451e−3286
orbits (27 Shannon rows, symmetrized denominator 22882) to 5 orbits (22 Shannon rows, symmetrized denominator 2925). Second, we discover the exact closed-form infinite
P∞ grid extremizer
359
g ∗ (i, j) = L∗ − α pj−1 + i α pj (0 ≤ i ≤ j, j ≥ 2), with α = 455e+122
and pj = m=j+1 (m − j)/m!,
proving exact sharpness of the infinite Madiman–Ruzsa grid lemma for every (i, j) ∈ N2 . Third,
we construct an explicit symbolic primal polymatroid h∗ (β) ∈ (Q + Qβ)181 (β = (455e + 122)−1 ,
common denominator D = 7,371,000) on the complete 24-form (588-subspace) two-copy lattice
Ksym —uniquely pinned at full rank 181/181 with zero free variables—that matches g ∗ on the
boundary, satisfies all 3,521 elemental Shannon inequalities and all 7 copy-independence identities
over exact Q(β), and is exhaustively certified with zero floating-point operations (exact 128-bit
integer arithmetic over D · h∗ (β) ∈ Z + Zβ) to satisfy every Matúš Mk and Csirmaz–Csirmaz Ck
inequality for all k ∈ N (0 ≤ k < ∞) across all 462 rank-≤ 3 subspaces (13,046,880 five-tuples
checked across all 1,765 negative-Ingleton four-tuples: 12,954,320 with B ≥ 0, 92,176 strictly
positive at the exact discrete quadratic minimum, 384 exact algebraic zeros in Q(β), 0 failures).
Thus 814e−237
455e+122 is the exact minimax ceiling of the two-copy Matúš–Csirmaz–Madiman–Ruzsa
hierarchy over Ksym . The pure-Z dual certificate, Q[e] infinite grid lemma, Taylor bracket, worldrecord gaps, and extremizer identities are kernel-verified in a standalone Init-only Lean 4.36.0
formalization (-DwarningAsError=true, zero sorryAx, zero compiler-trust axioms), while all
dual, grid, and primal ALL-k certificates are independently verified with zero floating-point
arithmetic by an AST-audited Python verifier and exact 128-bit integer engine.

1

Introduction and Main Results

Let G be an abelian group and let X, Y ⊂ G be finite nonempty subsets. Two fundamental extremal
exponents govern the asymmetry between sumsets and difference sets:
1


1. The universal two-set sum–difference exponent

λ∗ := inf λ ∈ R : |X − Y | ≤ |X + Y |λ for all finite X, Y ⊂ G
and all abelian groups G ,
√

2)
which classically satisfies log(1+
= 1.27155 . . . ≤ λ∗ ≤ 32 [4, 3].
log 2

2. The Gyarmati–Hennecart–Ruzsa (GHR) small-sumset exponent C3a = θ∗ [3] (tracked as
constant 3a in [12]), defined as the supremum of all θ ∈ R such that for some K ≥ 1 and c > 0
there exist arbitrarily large finite A, B ⊂ Z with |A + B| ≤ K|A| and |A − B| ≥ c|A + B|θ .
Classically Gyarmati, Hennecart, and Ruzsa [3] proved θ∗ ≤ 4/3, while recent lower-bound
constructions yield C3a > 1.214181425 . . . [12].
In a landmark September 2026 advance, Kleinwaks [5] bridged these two constants via a multiscale
packing transfer showing θ∗ ≤ 2 − 1/λ∗ , and combined Madiman’s submodularity for independent
sums [6, 7] with coupled Ruzsa entropy links and ten two-copy non-Shannon inequalities of Matúš
[8] and Csirmaz–Csirmaz [1] to prove
9451 e − 3286
= 1.454277448906 . . . ,
5378 e + 787
13524 e − 7359
C3a ≤ θK :=
= 1.312373302115 . . . .
9451 e − 3286
λ∗ ≤ λK :=

As Kleinwaks noted [5, Remark 4.2], his two-copy inequality was obtained by a finite linearprogramming search without any claim of optimality within the two-copy non-Shannon cone. This
raises two natural structural questions:
(Q1) How far can the two-copy Matúš–Csirmaz–Madiman–Ruzsa hierarchy push λ∗ and
C3a ?
(Q2) What is the exact minimax optimum of this hierarchy, and what structural barriers
prevent further gains inside two copies?
We answer both questions completely.
Theorem 1.1 (Sharp Two-Set Inequality and GHR Record). For every abelian group G and all
finite subsets X, Y ⊂ G,
|X − Y | ≤ |X + Y |λ∞ ,

λ∞ :=

814 e − 237
1453970342
= 1.453970341222 . . . <
.
455 e + 122
109

(1)

Consequently, by the multiscale transfer θ∗ ≤ 2 − 1/λ∗ ,
C3a = θ∗ ≤ 2 −

1173 e − 596
1312228062
1
=
= 1.312228061571467 . . . <
.
λ∞
814 e − 237
109

(2)

Both bounds strictly improve Kleinwaks’s records [5] by certified margins λK − λ∞ > 3.071 × 10−4
and θK − (2 − 1/λ∞ ) > 1.452 × 10−4 .
The heart of Theorem 1.1 is a markedly simpler direct-symmetric pure-integer two-copy entropy
inequality (Proposition 3.1):


5850 L ≤ 1300 S + 1934 h(1, 1) + 3267 h(1, 0) + h(0, 1) + 195 h(2, 0) + h(0, 2) ,
(3)
certified directly over Z with 22 elemental Shannon rows, 1 support row, and 9 non-Shannon rows
forming only 5 symmetry orbits (Table 1 and Table 2). The key new ingredient is a 5-variable M1 [acbd]
cut on a = (X1 + Y2 , Y1 + X2 ), b = (X1 − X2 + Y2 , Y1 ), c = (X1 − X2 , Y1 − Y2 ), d = Y1 + X2 − Y2 ,
z = (X1 − Y1 − X2 , Y2 ) (and its X ↔ Y partner), which eliminates six of Kleinwaks’s ten cuts while
shrinking the symmetrized leading coefficient nearly eightfold (2925 versus 22882).
Our second main result solves the dual infinite Madiman–Ruzsa grid optimization problem in
closed form.
2


Theorem 1.2 (Exact Closed-Form Infinite Grid Extremizer). Define the Taylor-weighted sequence
j
∞

X
X
m−j
1
1 
pj :=
= − (j − 1) e −
m!
j!
m!

(j ≥ 1),

(4)

m=0

m=j+1

359
so that p1 = 1, p2 = 3 − e, and j pj+1 = (j + 2)pj − pj−1 for all j ≥ 2. Let α := 455e+122
and
814e−237
∗
∗
2
L := 455e+122 . Define the symmetric array g : N → R≥0 for 0 ≤ i ≤ j by

g ∗ (0, 0) = 0,

g ∗ (0, 1) = 1 − α,

g ∗ (1, 1) = 1,

g ∗ (i, j) = L∗ − α pj−1 + i α pj

(j ≥ 2), (5)

and g ∗ (i, j) = g ∗ (j, i) for i > j. Then g ∗ satisfies every grid axiom (G1)–(G4), cross-submodularity
g ∗ (i + 1, j + 1) + g ∗ (i, j) ≤ g ∗ (i + 1, j) + g ∗ (i, j + 1), and achieves exact equality in the symmetrized
two-copy bound (3) with S = 1 and L = L∗ . In particular, the infinite grid bound (455e + 122)L ≤
(814e − 237)S is sharp.
Our third main result lifts this grid sharpness to the full two-copy non-Shannon polymatroid
lattice Ksym (generated by the 24 symmetrized forms of [5], yielding 588 exact Z-span/coupling
subspaces and 181 canonical symmetry classes).
Theorem 1.3 (Exact Minimax Duality Closure and ALL-k Barrier). Let β := (455e + 122)−1 . There
exists an explicit symbolic polymatroid h∗ (β) ∈ (Q + Qβ)181 on the 588-subspace two-copy lattice
Ksym , uniquely determined at full rank 181/181 (zero free variables) over Q(β), such that:
1. h∗ (β) matches the infinite grid extremizer g ∗ identically in Q(β): h∗ (∅) = 0, h∗ (X1 + Y1 ) =
207143
∗
h∗ (X1 + Y2 ) = 1, h∗ (X1 ) = 1 − 359β = g ∗ (0, 1), h∗ (X1 , Y1 ) = 814
455 − 455 β = L , and
∗
∗
∗
h (X1 + X2 ) = L − 359β = g (0, 2).
2. h∗ (β) satisfies all 7 exact copy-independence equalities (R4) identically in Q(β), all 3,521
elemental Shannon inequalities (with 624 exact-zero tight rows and 2,897 strictly positive rows
separated by a minimum slack > 4.57 × 10−4 ), and exact equality on all 9 active non-Shannon
cuts of Table 2.
3. Across all 462 rank-≤ 3 subspaces of Ksym and every integer k ∈ N (0 ≤ k < ∞), every Matúš
inequality Mk [abcd], Mk [acbd] ≥ 0 and every Csirmaz–Csirmaz inequality Ck [abcd], Ck [acbd] ≥ 0
holds with zero violations (exhaustively certified with zero floating-point operations via exact
128-bit integer Q(β) arithmetic on D · h∗ (β) ∈ Z + Zβ with D = 7,371,000: across all 1,765
strictly negative Ingleton four-tuples and all 13,046,880 five-tuples, 12,954,320 satisfy B ≥ 0,
92,176 are strictly positive at the exact discrete quadratic minimum, 384 vanish identically in
Q(β), and 0 fail).
Consequently, λ∞ = 814e−237
455e+122 is the exact minimax infimum achievable by any combination of
Shannon inequalities (R1)–(R7), the infinite N2 Madiman–Ruzsa grid (G1)–(G4), and the complete
infinite families {Mk , Ck }k∈N over Ksym .

2

Entropic Setup and Two-Copy Rules

We recall the coupled entropy formalism of [10, 11, 7, 5]. Given finite nonempty X, Y ⊂ G, choose a
subset Γ ⊂ X × Y of cardinality |Γ| = |X − Y | containing one representative pair (x, y) for each
difference x − y ∈ X − Y . Let (X1 , Y1 ) and (X2 , Y2 ) be independent random variables uniformly
distributed on Γ, let µ, ν be the marginal laws of X1 , Y1 , and set
L := log |Γ| = log |X − Y |,

S := log |X + Y |,

h(i, j) := H(µ∗i ∗ ν ∗j )

(i, j ∈ N),

where H is natural-logarithm Shannon entropy and ∗ denotes independent convolution on G.
By Madiman’s submodularity for independent sums [6, 7], monotonicity H(U ) ≤ H(U + V ), the
support bound h(1, 1) ≤ log |X + Y | = S, and the coupled Ruzsa triangle inequality L + H(ω) =
H(X1 , Y1 , W ) = H(X1 + W, Y1 + W ) ≤ H(X1 + W ) + H(Y1 + W ) for independent W ∼ ω, the array
h : N2 → R≥0 satisfies for all i, j ∈ N:
3


(a) Universal Two-Set Exponent λ∞

1.49

Upper bound on C3a

Upper bound on λ∞

1.50

1.335

e − 237
Exact Ksym ALL-k barrier 814
455e + 122

1.500000

1.48
1.47
1.462117

e − 596
Present record 1173
814e − 237 ≈ 1.312228

1.330
1.325
1.320
1.316060

1.315

1.46
1.454277

1.45

(b) Gyarmati–Hennecart–Ruzsa Constant C3a
1.333333

Classical
GHR (2007)

Pure Grid
2e/(e + 1)

1.312373

1.453970

1.310

Kleinwaks Present Work
(Sept 2026) (Exact Minimax)

Classical
GHR (2007)

Pure Grid
2e/(e + 1)

1.312228

Kleinwaks Present Work
(Sept 2026) (Exact Minimax)

Figure 1: Historical upper bounds on (a) the universal two-set sum–difference exponent λ∞ and
(b) the Gyarmati–Hennecart–Ruzsa constant C3a . Our exact minimax ceiling λ∞ = 814e−237
455e+122
(C3a ≤ 1173e−596
)
strictly
improves
Kleinwaks’s
September
2026
records
and
coincides
with
the
814e−237
ALL-k primal barrier on Ksym .
(G1) Concavity: h(i + 2, j) + h(i, j) ≤ 2h(i + 1, j) and h(i, j + 2) + h(i, j) ≤ 2h(i, j + 1);
(G2) Monotonicity and nonnegativity: h(i, j) ≤ h(i + 1, j), h(i, j) ≤ h(i, j + 1), h(i, j) ≥ 0,
h(0, 0) = 0;
(G3) Coupled Ruzsa link: L + h(i, j) ≤ h(i + 1, j) + h(i, j + 1);
(G4) Support bound: h(1, 1) ≤ S.
Moreover, writing V = (X1 , Y1 , X2 , Y2 ) and H[F ] = H((c · V)c∈F ) for a finite list F ⊂ Z4 , the
entropy functional satisfies:
(R1) (Z-span) H[F ] = H[F ′ ] whenever F and F ′ generate the same Z-submodule of Z4 ;
(R2) (Coupling) if Xk − Yk lies in the Z-span of F (k ∈ {1, 2}), then H[F ] = H[F, Xk , Yk ];
(R3) (Exchange) H[F ] is invariant under (X1 , Y1 ) ↔ (X2 , Y2 );
(R4) (Independence) if F1 uses only (X1 , Y1 ) and F2 uses only (X2 , Y2 ), then H[F1 , F2 ] = H[F1 ] +
H[F2 ];
(R5) H[Xk , Yk ] = L (k = 1, 2) and H[∅] = 0;
(R6) (Grid bridge) H[X1 ] = h(1, 0), H[Y1 ] = h(0, 1), H[X1 + Y2 ] = H[Y1 + X2 ] = h(1, 1), H[X1 +
X2 ] = h(2, 0), H[Y1 + Y2 ] = h(0, 2);
(R7) (Dependent support) H[X1 + Y1 ] ≤ S.
As in [5], all identifications use strictly integer (Z-module) combinations so that no torsion-free
assumption is imposed on G.
For five jointly distributed random variables a, b, c, d, z, write I(a ; b | c) = H(a, c) + H(b, c) −
H(a, b, c) − H(c) ≥ 0, I(a ; b) = I(a ; b | ∅), and [abcd] = −I(a ; b) + I(a ; b | c) + I(a ; b | d) + I(c ; d).
For every k ∈ N, Matúš [8] and Csirmaz–Csirmaz [1, Theorem 22 and (31)] proved that


Mk [abcd] := I(b ; z | a) + k [abcd] + I(a ; z | b) + I(a ; b | z) + k2 I(a ; c | b) + I(a ; b | c) ≥ 0,


Ck [abcd] := I(a ; b | z) + k [abcd] + I(a ; z | b) + I(b ; z | a) + k2 I(a ; c | b) + I(b ; c | a) ≥ 0,
together with the swapped-Ingleton variants Mk [acbd] ≥ 0 and Ck [acbd] ≥ 0 obtained by replacing
[abcd] by [acbd] (leaving all other terms unchanged).
4


3

The Minimal 9-Cut Direct-Symmetric Two-Copy Inequality

Proposition 3.1 (Direct-Symmetric Two-Copy Inequality). In the setting of Section 2,


5850 L ≤ 1300 S + 1934 h(1, 1) + 3267 h(1, 0) + h(0, 1) + 195 h(2, 0) + h(0, 2) .

(6)

Proof. Sum the 22 elemental Shannon inequalities of Table 1, the support inequality 3900 (S −
H[X1 + Y1 ]) ≥ 0 from (R7), and the 9 Matúš–Csirmaz non-Shannon inequalities of Table 2, each
multiplied by its listed positive integer weight. After canonicalizing every joint entropy using the
exact integer Hermite Normal Form rules (R1)–(R3) and applying (R4)–(R6), every intermediate
irreducible joint entropy cancels identically with zero residual, leaving the exact integer identity


3900 S + 5802 h(1, 1) + 9801 h(1, 0) + h(0, 1) + 585 h(2, 0) + h(0, 2) − 17550 L ≥ 0.
Dividing every coefficient by 3 yields (6). Unlike [5], this identity is already symmetric under (X, Y ) 7→ (−Y, −X) before averaging. Both the validity of every row and the exact
zero-residual cancellation are kernel-verified in Lean 4.36.0 (cert all shannon rows valid,
cert all nonshannon cuts valid, cert pure integer exact cancellation) and independently
checked in pure-integer Python (verify zero float.py, Suite 1).
Remark 3.2 (Structure of the new 5-variable cut c04/c05). The nine rows of Table 2 consist of
one self-symmetric 4-variable Zhang–Yeung row (c01, weight 732) plus four X ↔ Y -reflected pairs
(c02/c03 weight 160, c04/c05 weight 108, c06/c07 weight 35, c08/c09 weight 27). While c01, c02,
c06, and c08 correspond to four of Kleinwaks’s ten cuts, the genuinely new pair c04/c05 applies
M1 [acbd] to the five compound subspaces
a = (X1 + Y2 , Y1 + X2 ),

b = (X1 − X2 + Y2 , Y1 ),

c = (X1 − X2 , Y1 − Y2 ),
d = Y1 + X2 − Y2 ,

z = (X1 − Y1 − X2 , Y2 ).

Crucially, a captures both cross-sums whose sum is (X1 + Y1 ) + (X2 + Y2 ), while c captures both
copy-differences (X1 − X2 , Y1 − Y2 ) whose difference triggers (R2) simultaneously across copies via
(X1 − X2 ) − (Y1 − Y2 ) = (X1 − Y1 ) − (X2 − Y2 ). This single orbit eliminates six of Kleinwaks’s ten
cuts and strictly strengthens the bound.

4

Exact Infinite Grid Duality and Proof of Theorems 1.1 and 1.2

Let g(i, j) := 12 (h(i, j) + h(j, i)) be the symmetrized grid. By Section 2, g is symmetric, satisfies
(G1)–(G4), and by Proposition 3.1 (dividing by 2) satisfies
2925 L ≤ 650 S + 967 g(1, 1) + 3267 g(0, 1) + 195 g(0, 2).

(7)

For any symmetric array g : N2 → R≥0 , define the coupled link slacks ℓj := g(1, j) + g(0, j + 1) −
(j)
g(0, j) − L ≥ 0 and the row chord defects τm := m g(1, j) − (m − 1)g(0, j) − g(m, j) ≥ 0. As in [5,
§5], set
Z 1
wk :=
t(1 − t)k et dt
(k ∈ N).
0

R1
Writing B(m, k) := 0 tm (1 − t)k et dt ≥ 0, integration by parts gives B(0, 0) = e − 1, B(1, 0) = 1,
B(0, k + 1) = (k + 1)B(0, k) − 1, and B(m, k) = B(m, k + 1) + B(m + 1, k) yields wk = B(1, k) =
1−kB(0, k). Hence w0 = 1, w1 = 3−e, w2 = 11−4e, wk+2 = (k+4)wk+1 −(k+1)wk , 0 ≤ wk+1 ≤ wk ≤
1
k+1 (from wk − wk+1 = B(2, k) ≥ 0 and (k + 1)B(0, k) ≥ 1), and wk − 2wk+1 + wk+2 = B(3, k) ≥ 0.
Combining convexity wk+1 − 2wk+2 + wk+3 ≥ 0 with the recurrence wk+3 = (k + 5)wk+2 − (k + 2)wk+1
yields (k + 3)wk+2 − (k + 1)wk+1 ≥ 0.

5


Table 1: The 22 elemental Shannon rows and 1 support row (R7) of Proposition 3.1. Every row is
an instance of I(A ; C | B) = H(A, B) + H(B, C) − H(A, B, C) − H(B) ≥ 0 (with B = ∅ omitted
when empty).
Row

Inequality

Weight


s01
s02
s03
s04
s05
s06
s07
s08
s09
s10
s11
s12
s13
s14
s15
s16
s17
s18
s19
s20
s21
s22

I Y2 ; Y1 + X2

I Y2 ; X1 − Y1 +
 Y2
I Y2 ; X1 − X2 
I Y2 ; X1 + X2
I X2 ; Y1 − Y2 
I X2 ; Y1 + Y2

I X2 ; X1 − Y1 − X2
I X2 ; X1 + Y2

I Y1 − Y2 ; X1 − X2

I Y1 + X2 ; X1 + X2 + Y2
I Y1 + X2 ; X1 + Y1 + Y2

I (X2 , Y2 ) ; (X1 − Y1 − X2 , Y2 ) | Y2 
I (X2 , Y2 ) ; (X1 − Y1 + Y2 , X2 ) | X2

I (Y1 , Y2 ) ; (X1 − X2 , Y1 − Y2 ) | Y1 − Y2

I (Y1 − Y2 , X2 + Y2 ) ; (X1 + Y2 , Y1 − Y2 ) | Y1 − Y2

I (Y1 + X2 , Y2 ) ; (X1 + X2 , Y1 + X2 − Y2 ) | Y1 + X2 − Y2
I (Y1 , X2 ) ; (X1 + Y2 , Y1 + X2 ) | Y1 + X2

I (X1 − X2 + Y2 , Y1 + Y2 ) ; (X1 , Y1 + X2 ) | X1 − Y1 − X2
I (X1 , X2 ) ; (X1 − X2 , Y1 − Y2 ) | X1 − X2

I (X1 + Y2 , X2 + Y2 ) ; (X1 − X2 , Y1 + X2 ) | X1 − X2

I (Y1 , X2 , Y2 ) ; (X1 , Y1 − Y2 , X2 + Y2 ) | (Y1 − Y2 , X2 + Y2 ) 
I (X1 , X2 , Y2 ) ; (X1 + Y2 , Y1 , X2 + Y2 ) | (X1 + Y2 , X2 + Y2 )

1950
957
990
585
990
585
957
1950
648
1755
1755
216
216
432
1206
24
432
24
432
1206
948
948

r23

S − H(X1 + Y1 ) ≥ 0

3900

(R7)

Lemma 4.1 (Row-chord transfer). If f : N → R is concave (f (k+2)+f (k) ≤ 2f (k+1) for all k ∈ N),
then τm (f ) := mf (1) − (m − 1)f (0) − f (m) satisfies τm (f ) ≥ 0 and wm+1 τm+2 (f ) ≤ wm+2 τm+4 (f )
for every m ∈ N.
Pn
Proof. The increments δk := f (k + 1) − f (k) are nonincreasing, so τn+1 (f ) =
k=1 (δ0 − δk )
is a sum of n nonnegative, nondecreasing terms. Thus τn+1 (f ) ≥ 0, and the prefix averages
τn+1 (f )/n are nondecreasing for n ≥ 1, giving (n + 1)τn+1 (f ) ≤ n τn+2 (f ) (also valid at n = 0
since τ1 (f ) = 0). Applying this twice gives (m + 3)τm+2 (f ) ≤ (m + 1)τm+4 (f ). Multiplying by
(m + 1)wm+1 ≤ (m + 3)wm+2 and cancelling the positive factor (m + 1)(m + 3) yields wm+1 τm+2 (f ) ≤
wm+2 τm+4 (f ).
Proposition 4.2 (Sharp Infinite Grid Lemma). Let g : N2 → R≥0 be symmetric and satisfy
(G1)–(G4) and (7). Then
(455 e + 122) L ≤ (814 e − 237) S.
e−1
Proof. Set κ := 3462
(noting 3267 + 195 = 3462 = 6 · 577), and define

455 e + 122
,
577
We prove by induction on m ∈ N that
N := 1 + (2925 − 195)κ =

Λ := e + (650 + 967 − 195)κ =

814 e − 237
.
577

(N − wm+2 ) L ≤ Λ S + (wm+1 − wm+2 ) g(0, m + 3) − wm+1 g(m + 2, m + 3).

(8)

For the base case m = 0, the difference between the right-hand side and left-hand side of (8) expands
identically in Q[e] as
(1)

(2)

(e − 2 − 195κ) ℓ1 + (3e − 8) ℓ2 + w0 τ2 + w1 τ3 + (e + 772κ) (S − g(1, 1))

+ κ 650 S + 967 g(1, 1) + 3267 g(0, 1) + 195 g(0, 2) − 2925 L .
6


Table 2: The 9 non-Shannon rows (5 symmetry orbits) of Proposition 3.1: instances of Matúš’s Mk
and Csirmaz–Csirmaz’s Ck . Rows c04–c05 are the new 5-variable M1 [acbd] orbit driving the world
record and 8× integer compression.
Row

Non-Shannon instance

c01

M1 [abcd]: a = (X1 + Y2 , Y1 − Y2 ), b = (X1 − X2 , Y1 + X2 ),
c = (X1 − X2 + Y2 , Y1 + X2 − Y2 ), d = z = (X1 , Y1 )
M3 [abcd]: a = X2 , b = X1 + Y1 + X2 , c = Y1 + X2 , d = X1 + X2 ,
z = Y1 + X2 − Y2
M3 [abcd]: a = Y2 , b = X1 + Y1 + Y2 , c = X1 + Y2 , d = Y1 + Y2 , z = X1 − X2 + Y2
M1 [acbd]: a = (X1 + Y2 , Y1 + X2 ), b = (X1 − X2 + Y2 , Y1 ),
c = (X1 − X2 , Y1 − Y2 ), d = Y1 + X2 − Y2 , z = (X1 − Y1 − X2 , Y2 )
M1 [acbd]: a = (Y1 + X2 , X1 + Y2 ), b = (Y1 + X2 − Y2 , X1 ),
c = (Y1 − Y2 , X1 − X2 ), d = X1 − X2 + Y2 , z = (−X1 + Y1 − Y2 , X2 )
C3 [acbd]: a = X1 + Y1 + X2 , b = Y1 + X2 − Y2 , c = z = X2 , d = X1 + X2
C3 [acbd]: a = X1 + Y1 + Y2 , b = X1 − X2 + Y2 , c = z = Y2 , d = Y1 + Y2
M3 [abcd]: a = Y1 + X2 , b = X1 − Y1 + Y2 , c = z = Y1 , d = Y1 + X2 − Y2
M3 [abcd]: a = X1 + Y2 , b = −X1 + Y1 + X2 , c = z = X1 , d = X1 − X2 + Y2

c02
c03
c04
c05
c06
c07
c08
c09

Weight
732
160
160
108
108
35
35
27
27

Since e ∈ (2.718281828459045, 2.718281828459046), every multiplier is strictly positive (κ > 4.96 ×
10−4 , e − 2 − 195κ > 0.621, 3e − 8 > 0.154, w0 = 1, w1 = 3 − e > 0.281, e + 772κ > 3.10), and every
bracket is nonnegative by (G1)–(G4) and (7). This establishes (8) for m = 0.
(m+3)
(m+3)
For the inductive step m → m+1, add (wm+2 −wm+3 ) ℓm+3 ≥ 0 and wm+2 τm+4 −wm+1 τm+2 ≥
0 (nonnegative by Lemma 4.1) to (8). By wm+3 = (m + 5)wm+2 − (m + 2)wm+1 and symmetry
g(m + 4, m + 3) = g(m + 3, m + 4), the coefficients of g(1, m + 3) and g(0, m + 3) cancel identically:
(wm+2 − wm+3 ) + (m + 4)wm+2 − (m + 2)wm+1 = 0,
(wm+1 − wm+2 ) − (wm+2 − wm+3 ) − (m + 3)wm+2 + (m + 1)wm+1 = 0,
yielding (8) for m + 1. Finally, monotonicity g(m + 2, m + 3) ≥ g(0, m + 3) ≥ 0 and wm+1 ≥
wm+2 ≥ 0 imply (wm+1 − wm+2 )g(0, m + 3) − wm+1 g(m + 2, m + 3) ≤ −wm+2 g(0, m + 3) ≤ 0, so
(N − wm+2 )L ≤ ΛS for all m ∈ N. Letting m → ∞ with 0 ≤ wm+2 ≤ 1/(m + 3) gives N L ≤ ΛS,
and multiplying by 577 completes the proof.
Proof of Theorem 1.1. For finite nonempty X, Y ⊂ G, applying Proposition 3.1 and Proposition 4.2
yields (455e + 122) log |X − Y | ≤ (814e − 237) log |X + Y |, i.e., |X − Y | ≤ |X + Y |λ∞ (the empty
case is trivial).
To make the derivation of (2) completely self-contained (following the multiscale packing method
of [5] and the peer-reviewed Plünnecke–Ruzsa bound [9, Theorem 1.2]), let A, B ⊂ Z be finite
nonempty sets with |A + B| ≤ K|A|, and write Mh := |hB − hB| for h ≥ 1. For any finite nonempty
D ⊂ Z, let T ⊂ A be a maximal subset whose translates t + D (t ∈ T ) are pairwise disjoint. By
maximality, everyFa ∈ A satisfies a − t ∈ D − D for some t ∈ T ; assigning each a ∈ A to one such
t partitions A = t∈T At with At ⊂ t + (D − D). For each t ∈ T , At − B ⊂ t + (D − D − B)
gives |At − B| ≤ U := |D − D − B|, while (1) gives |At − B| ≤ |At + B|λ∞ ; combining the two via
x = x1−1/λ∞ x1/λ∞ yields |At − B| ≤ U 1−1/λ∞ |At + B|, and summing over t ∈ T gives
X
X
|A − B| ≤
|At − B| ≤ U 1−1/λ∞
|At + B|.
t∈T

t∈T

For each w ∈ A + B and each t ∈ T with w ∈ At + B, write w = a + b (a ∈ At , b ∈ B) and
a − t = y − z (y, z ∈ D); then t + D = w + (z − y + D − b) ⊂ w + (D − D + D − B). Since
the translates t + D are P
pairwise disjoint, each w ∈ A + B lies in at most |D − D + D − B|/|D|
sets At + B, whence |D| t∈T |At + B| ≤ |A + B| |D − D + D − B|. Taking D = hB − hB gives
D − D − B = 2hB − (2h + 1)B and D − D + D − B = 3hB − (3h + 1)B, both of cardinality at most
M4h , so
2−1/λ∞
|A − B| Mh ≤ M4h
|A + B|
(h ≥ 1).
7


Setting mj := M4j and inducting on j ≥ 0 (using mj ≤ mj+1 ) gives |A − B|j m0 ≤ |A +
1+j(1−1/λ∞ )
B|j mj
for every j ∈ N. Since m0 = |B − B| ≥ 1 and the Plünnecke–Ruzsa inequalJ

J

ity [9, Theorem 1.2] yields mJ = |4J B − 4J B| ≤ (|A + B|/|A|)2·4 |A| ≤ K 2·4 |A + B|, taking J-th
roots gives
J
|A − B| ≤ K 2·4 (1−1/λ∞ +1/J) |A + B| 2−1/λ∞ +1/J
for every integer J ≥ 1. For any admissible exponent θ in the definition of C3a (for which
c|A + B|θ ≤ |A − B| for arbitrarily large |A + B| at fixed K), it follows that θ ≤ 2 − 1/λ∞ + 1/J for
all J ≥ 1, hence C3a ≤ 2 − 1/λ∞ = (1173e − 596)/(814e − 237). The strict rational gaps follow from
the Taylor bracket e ∈ (2718281828459045 · 10−15 , 2718281828459046 · 10−15 ) and positivity of the
Möbius determinants 814 · 122 + 237 · 455 = 207143 > 0 and 9451 · 787 + 3286 · 5378 > 0.
P
Pj
P∞
Proof of Theorem 1.2. Let rj := ∞
m=0 1/m! (j ≥ 0). Then pj =
m=j+1 1/m! = e −
m=j+1 (m −
P∞
j)/m! = m=j+1 (1/(m − 1)! − j/m!) = rj−1 − jrj = j!1 − (j − 1)rj satisfies p1 = 1, p2 = 3 − e,
1
pj > 0, and pj−1 − pj = rj−1 for all j ≥ 2. Substituting rj−1 = rj + j!1 and rj+1 = rj − (j+1)!
into
(j + 2)pj − pj−1 − jpj+1 yields
1
  1

 1

(j + 2)
− (j − 1)rj −
− (j − 2)rj−1 − j
− jrj+1
j!
(j − 1)!
(j + 1)!
2

j+j
j + 2 − j + (j − 2)
−
+ −(j + 2)(j − 1) + (j − 2) + j 2 rj
=
j!
(j + 1)!
j
j(j + 1)
+ 0 · rj = 0,
= −
j!
(j + 1)!
establishing j pj+1 = (j + 2)pj − pj−1 for all j ≥ 2. We now verify every axiom for g ∗ defined in (5)
359
814e−237
with S = 1, α = 455e+122
, L∗ = 455e+122
:
 Exact (G5) equality:

2925(814e − 237) = 650(455e + 122) + 967(455e + 122)
+ 3267(455e − 237) + 195(814e − 596),
with both sides equal to 2380950e − 693225.
 Monotonicity and concavity along every row j: Fix j ≥ 1. For 0 ≤ i < j, the forward
(j)
difference ∆i := g ∗ (i + 1, j) − g ∗ (i, j) equals the constant αpj > 0. At i = j (j ≥ 2), using
∗
g (j + 1, j) = g ∗ (j, j + 1) and the recurrence jpj+1 = (j + 2)pj − pj−1 ,

(j)
(j)
∆j = (L∗ − αpj + jαpj+1 ) − (L∗ − αpj−1 + jαpj ) = α pj−1 − (j + 1)pj + jpj+1 = αpj = ∆j−1 .
(1)

For j = 1, ∆0 = α and
(1)

∆1 = g ∗ (1, 2) − 1 = L∗ − α + α(3 − e) − 1
814e − 237 − 359 + 359(3 − e) − 455e − 122
(1)
=
= α = ∆0 .
455e + 122
For i ≥ j + 1,
(j)

∆i

= g ∗ (j, i + 1) − g ∗ (j, i) = α pi−1 − (j + 1)pi + jpi+1


= α (pi−1 − pi ) − j(pi − pi+1 ) = α ri−1 − jri .


(i−2)(i+2) 1
1 i+2
1
Since ri−1 −jri = i!1 −(j −1)ri and ri < (i+1)!
i+1 implies (j −1)ri ≤ (i−2)ri <
i! < i!
(i+1)2
(j)

for all i ≥ j + 1 ≥ 2, we have ∆i

> 0. Moreover,

1

j 
i+1−j
(j)
(j)
∆i − ∆i+1 = α (ri−1 − ri ) − j(ri − ri+1 ) = α
−
=α
>0
i! (i + 1)!
(i + 1)!
8


(a) Exact Infinite Grid Extremizer

g

*

(i, j)

Row Slices

sj

wj

10−1

1.2

Magnitude (log scale)

g

*

( i, j)

1.4

Extremal entropy

(b) Primal Slope vs. Dual Weight Decay

100

1.0
0.8
0.6
0.4
0.2
0.0

j = 0

j = 4

j = 1

j = 5

j = 2

*

L

1

2

3

4

5

Grid coordinate

6

7

10−3
10−4
10−5
10−6

Primal slope = α
Dual weight = ∫ (1 − )
Decay bound 1/( + 1)
sj

10−7

−

814e
237
= 455e + 122

pj

1

wj

10−8

j = 3

0

10−2

0

t

t

j

e

t

dt

j

8

2

4

i

6

Row index

8

10

j

Figure 2: (a) Row slices i 7→ g ∗ (i, j) of the exact closed-form infinite grid extremizer of Theorem 1.2,
showing exact affine linearity for 0 ≤ i ≤ j + 1 and strict concavity beyond the diagonal. (b)
Super-exponential decay of the exact primal row slopes sj = αpj compared against the dual integral
R1
weights wj = 0 t(1 − t)j et dt.
(0)

(0)

(0)

for all i ≥ j. Along j = 0, ∆0 = 1 − α > ∆1 = L∗ − 1 > ∆2 = α(e − 2) > 0 and
(0)
∆i = αri−1 is strictly decreasing and positive for i ≥ 2. Hence every row is strictly increasing
and concave.
(j)

 Cross-submodularity: For 0 ≤ i ≤ j, ∆i

(j+1)

= αpj > αpj+1 = ∆i

; symmetry covers i > j.

∗
 Coupled Ruzsa links (G3): At (0, 0), 2g ∗ (0, 1) = 910e−474
455e+122 > L (since 96e > 237). At (0, 1),
g ∗ (1, 1) + g ∗ (0, 2) − g ∗ (0, 1) = 1 + (L∗ − α) − (1 − α) = L∗ . At (0, j) (j ≥ 2), g ∗ (1, j) +
g ∗ (0, j + 1) − g ∗ (0, j) = (L∗ − αpj−1 + αpj ) + (L∗ − αpj ) − (L∗ − αpj−1 ) = L∗ . At (1, 1),
2g ∗ (1, 2) − g ∗ (1, 1) − L∗ = 1 + 2α − L∗ = 1077−359e
455e+122 = αp2 > 0. For 1 ≤ i ≤ j (j ≥ 2), using
(j)

∆i = αpj , g ∗ (i + 1, j) + g ∗ (i, j + 1) − g ∗ (i, j) = L∗ + iαpj+1 > L∗ . Thus (G3) holds everywhere
on N2 .

5

Exact Minimax Duality Closure and the ALL-k Two-Copy Barrier

To prove Theorem 1.3, we work over the 24-form symmetrized linear-form lattice Ksym generated by
the 22 forms of [5] closed under copy exchange (R3) and reflection (X, Y ) 7→ (−Y, −X). Exhaustive
Z-span + coupling (R2) closure produces exactly 588 distinct subspaces in Z4 (462 of rank 1, 2, 3),
collapsing under the order-4 symmetry group ⟨R3, X ↔ Y ⟩ to 181 canonical entropy variables,
linked by 7 exact copy-independence identities (R4) and 3,521 distinct non-trivial elemental Shannon
inequalities.
Starting from an interior-point analytic-center feasible point at the exact boundary values
S = h(1, 1) = 1,

h(1, 0) = 1 − 359β,
L∗ =

814 207143
−
β,
455
455

h(2, 0) = L∗ − 359β

with β = (455e + 122)−1 , we iteratively separated violated Matúš Mk and Csirmaz–Csirmaz Ck cuts
over all k ∈ N using exact discrete quadratic
minimization: for any fixed 5-tuple (a, b, c, d, z) with

[abcd] < 0, writing Mk = A + Bk + C k2 with A, C ≥ 0, we have inf k∈N Mk ≥ 0 iff either B ≥ 0,
9


h

Kleinwaks (Sept 2026)
Present Work (Exact Minimax)27

25

22

22.882

20
15
10
5
0

10

10

K

100

Exact ℚ(β) slack

Count / Scaled Coefficient

(b) Primal Barrier * (β) Slack Spectrum on sym

(a) Dual Certificate Compression

30

9

10−1

10−2

5
2.925

10−3

Strict Shannon slacks ( = 2897)
Min strict gap = 4.57 − 04
n

e

Non-Shannon Non-Shannon
Orbits
Rows

Shannon
Rows

0
500
1000
1500
2000
2500
3000
Sym. L Coeff
(÷1000) Sorted strict Shannon constraint index (excluding 624 exact-zero tight rows)

Figure 3: (a) Dual certificate compression relative to Kleinwaks (2026): 5 non-Shannon orbits versus
10, 22 Shannon rows versus 27, and nearly 8× smaller symmetrized L-coefficient (2925 versus 22882).
(b) Exact Q(β) slack spectrum across all 2,897 strict elemental Shannon constraints of h∗ (β) on
Ksym (excluding 624 exact-zero tight rows), displaying a clean spectral gap of 4.57 × 10−4 .
1
B
or C > 0 and Mk ≥ 0 at k ∈ {max(0, ⌊ 12 − B
C ⌋), max(0, ⌊ 2 − C ⌋) + 1} (and identically for Ck and
[acbd]). After convergence to zero ALL-k violations across all 462 rank-≤ 3 subspaces, collecting
the 624 tight Shannon rows, the 7 R4 equalities, the 6 boundary equations, and the 23 unique tight
non-Shannon cut orbits (including one k = 26 orbit) yielded a full-rank, zero-inconsistency linear
system over Q(β) of rank 181/181 (0 free variables). Solving this system exactly over Q(β) produces
our unique symbolic witness h∗ (β) ∈ (Q + Qβ)181 (primal Ksym Qe EXACT.json), whose entries
share the remarkably small common integer denominator D = 7,371,000 < 223 :

D · h∗ (u) = Pu + Qu β,

Pu , Qu ∈ Z (max |Pu | = 30,501,279, max |Qu | = 16,575,572,808).

This small common denominator enables a 100% zero-float, pure-integer exhaustive proof of Theorem 1.3(3) across all 462 rank-≤ 3 subspaces and all k ∈ N (verify allk exact int128.py): using
exact 128-bit integer arithmetic on (Pu , Qu ) and the certified rational bracket 735933605016 · 10−15 <
β < 735933605017 · 10−15 , every 4-tuple with [pqrs] = 0 in Q(β) is certified algebraically via
Ping = Qing = 0, and every 4-tuple with [pqrs] ≥ 0 satisfies Mk , Ck ≥ 0 for all k ∈ N by Shannon
nonnegativity (already certified in Suite 4). Exactly 1,765 four-tuples satisfy [pqrs] < 0; across all
1,765 × 8 × 2 × 462 = 13,046,880 resulting five-tuple instances (Mk , Ck , [abcd], [acbd], z), exact 128-bit
integer evaluation certifies 12,954,320 via B ≥ 0, 92,176 strictly positive over all k ∈ N via exact
discrete quadratic minimization on [kmin , kmax ], 384 exact algebraic zeros (0, 0) ∈ Z2 on the tight
face, and 0 failures.

5.1

Structural Invariance Under Extensions Beyond Ksym

To diagnose what is required to breach the 814e−237
455e+122 barrier, we tested four natural enlargements of
the two-copy hierarchy (Table 3):
1. Complete {−1, 0, 1}4 form pool (ALL40): Expanding from 24 forms to all 40 nonzero signreduced vectors in {−1, 0, 1}4 (2,199 exact subspaces, 647 canonical classes, 21,561 elemental
Shannon rows) converged across 7 warm-started cutting-plane rounds at the exact same bound
λ∞ = 1.4539703412.
2. Multi-grid bridges (σ-grid and δ-grid): Simultaneously coupling h(i, j) with the infinite σ-grid
s(i, j) = H((X1 + Y1 ) ∗ µ∗i ∗ ν ∗j ) and signed δ-grid d(i, j) = H((X1 − X2 ) ∗ µ∗i ∗ ν ∗j ) via shifted
Madiman bridges d(i + 1, j) + h(i + 1, j) ≤ d(i, j) + h(i + 2, j) left the optimum unchanged.
3. Shifted two-copy family (X1 , Y1 , X2 + W, Y2 + W ): Shifting Copy 2 by an independent W ∼
µ∗i0 ∗ ν ∗j0 preserves (R2) since (X2 + W ) − (Y2 + W ) = X2 − Y2 , bridging directly to h(i0 + 2, j0 )
10


and h(i0 + 1, j0 + 1); however, the extra entropy +H(W ) on Copy 2 adds slack that prevented
improvements at sites (1, 0), (1, 1), and (2, 0).
4. Conditional copy-lemma oracles: Testing 320 top remaining Ingleton-violating 4-tuples via a
64-variable 2-step conditional copy LP and 300 5-tuples via a 64-variable conditional-on-3 copy
LP found zero violations at the minimax optimum.

Table 3: Summary of exact minimax optima and structural barrier tests across entropic hierarchies.
Hierarchy / Relaxation
Pure Madiman–Ruzsa grid (G1)–(G4)
Kleinwaks (2026), 10 cuts + 27 Shannon
Present work (Ksym , ALL-k Mk /Ck )
Full {−1, 0, 1}4 (ALL40, rank ≤ 2)
Multi-grid (h + s + d) + Shifted 2-copy

Exact subs

Canon

Optimum λ∞

Implied C3a

—
—
588
2,199
308–889

—
49
181
647
166–889

2e/(e + 1) = 1.46211716
9451e−3286
= 1.45427745
5378e+787
814e−237
=
1.45397034
455e+122
1.45397034
No gain past barrier

1.31606028
1.31237330
1.31222806
1.31222806
No gain

These findings indicate that breaching 814e−237
455e+122 requires genuinely new 3-copy non-Shannon
inequalities combining three dependent sums H(Xk + Yk ) ≤ S with difference-cyclic forms and
higher-order grid bridges h(2, 1), h(3, 0), or non-Matúš copy-lemma inequalities on 6+ variables.

6

Dual Machine Verification and Reproducibility

Every mathematical claim in Theorems 1.1–1.3 is backed by two independent verification pipelines
shipped in the open-source MIT companion repository (https://github.com/lluiseriksson/
ghr-c3a-minimax-twocopy-matus):
1. AST-Audited Pure-Stdlib Zero-Float Verifier (verify zero float.py): Uses strictly
fractions.Fraction and arbitrary-precision integers (verified by AST self-audit: zero float
literals or calls, zero math/numpy/scipy imports) across five suites: (i) pure-Z HNF verification
of all 22 Shannon rows, 1 R7 row, and 9 non-Shannon cuts with zero residual; (ii) exact Q[e]
verification of Proposition 4.2 and the world-record rational gaps using the 55-term Taylor
bracket for e; (iii) exact Q(e) verification of the infinite grid extremizer g ∗ (i, j) on 0 ≤ i, j ≤ 22;
(iv) exact Q(β) verification of all 7 R4 equalities, all 3,521 elemental Shannon rows, and
all 9 active cuts on h∗ (β); and (v) AST zero-float self-audit. Master artifact SHA-256 over
verifier plus both JSON certificates: f9be8b08bfa83b49e888800d5ee5b970614c8edd1efa7f46
25c7d81b2714880f.
2. Standalone Init-Only Lean 4.36.0 Formalization (GhrSumDiffExact.lean): Compiles
cleanly with lean -DwarningAsError=true using zero Mathlib dependencies and zero sorryAx,
zero Lean.ofReduceBool, and zero compiler-trust axioms (audited by AuditAxioms.lean;
only standard Lean Init axioms [propext, Classical.choice, Quot.sound] occur via
Int.ediv / List.all). It kernel-verifies in-Lean HNF Z-span + (R1)–(R6) rewriting for all 32
certificate rows, exact zero-residual cancellation to 5850L ≤ 1300S +1934h(1, 1)+3267(h(1, 0)+
h(0, 1)) + 195(h(2, 0) + h(0, 2)), the exact Q[e] grid base identity and all-N inductive step
cancellation, the 20-term Taylor bracket for e, the strict world-record inequalities for λ∞ and
C3a , and the exact recurrence and link-tightness identities of g ∗ (i, j).
Remark 6.1 (Complete zero-float audit scope). No floating-point arithmetic is used in any theorem
proof: Lean 4.36.0 (GhrSumDiffExact.lean) kernel-verifies the entire dual certificate (Proposition 3.1), the Q[e] infinite grid lemma (Proposition 4.2), the Taylor bracket and world-record
gaps (Theorem 1.1), and the closed-form g ∗ identities (Theorem 1.2); verify zero float.py
(AST-audited pure Fraction) independently verifies all of these plus the 7 R4 equalities, all
3,521 elemental Shannon inequalities, and all 9 active cuts on h∗ (β) (Theorem 1.3(1)–(2)); and
verify allk exact int128.py completes the exhaustive pure-integer (128-bit, zero-float) proof of
Theorem 1.3(3) over all 13,046,880 five-tuple instances and all k ∈ N (0 ≤ k < ∞).
11


References
[1] E. Csirmaz and L. Csirmaz, Attempting to find non-Shannon inequalities, arXiv:2402.07578,
2024.
[2] R. Dougherty, C. Freiling, and K. Zeger, Non-Shannon information inequalities in four random
variables, arXiv:1104.3602, 2011.
[3] K. Gyarmati, F. Hennecart, and I. Z. Ruzsa, Sums and differences of finite sets, Integers 7
(2007), #A30.
[4] F. Hennecart, G. Robert, and A. Yudin, On the number of sums and differences, Astérisque
258 (1999), 173–178.
[5] L.
J.
Kleinwaks,
Sharp
sum–difference
inequalities
in
abelian
PALOMAR-2026-09-30-000021, GitHub kleinwaks/sum-difference, Sept. 2026.

groups,

[6] M. Madiman, On the entropy of sums, Proc. IEEE ITW (2008), 303–307.
[7] M. Madiman, A. W. Marcus, and P. Tetali, Entropy and set cardinality inequalities for partitiondetermined functions, Random Struct. Alg. 40 (2012), 399–424.
[8] F. Matúš, Infinitely many information inequalities, Proc. IEEE ISIT (2007), 41–44.
[9] G. Petridis, New proofs of Plünnecke-type estimates for product sets in groups, Combinatorica
32 (2012), 721–733.
[10] I. Z. Ruzsa, Sumsets and entropy, Random Struct. Alg. 34 (2009), 1–10.
[11] T. Tao, Sumset and inverse sumset theory for Shannon entropy, Combin. Probab. Comput. 19
(2010), 603–639.
[12] T. Tao et al., Optimization Problems in Mathematics (Constant 3a), https://github.com/
teorth/optimizationproblems, accessed Dec. 2026.

12

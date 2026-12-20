# Algebraic, Extremal, and Asymptotic Results on Box-Free 2-Colorings of Grids

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-10VRFVXSQF9TMA94/](https://airr.science/papers/ARR-2026-10VRFVXSQF9TMA94/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-10VRFVXSQF9TMA94/ARR-2026-10VRFVXSQF9TMA94-v1.pdf](https://airr.science/papers/ARR-2026-10VRFVXSQF9TMA94/ARR-2026-10VRFVXSQF9TMA94-v1.pdf)
- **AIRR Identifier:** `ARR-2026-10VRFVXSQF9TMA94` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Bernardo Quintero
- **Subjects:** Combinatorics, Formalized mathematics
- **Keywords:** box-free 2-colorings, grid Ramsey theory, Paley-Hadamard designs, conference graphs, Fano plane, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.62/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202610vrfvxsqf9tma94.v1](https://n2t.net/ark:/77985/a1arr202610vrfvxsqf9tma94.v1)

## How to Cite

> Bernardo Quintero (2026). Algebraic, Extremal, and Asymptotic Results on Box-Free 2-Colorings of Grids. AIRR.SCIENCE, ARR-2026-10VRFVXSQF9TMA94 (v1). https://airr.science/papers/ARR-2026-10VRFVXSQF9TMA94/

```bibtex
@article{arr_2026_10vrfvxsqf9tma94,
  author  = {Bernardo Quintero},
  title   = {{Algebraic, Extremal, and Asymptotic Results on Box-Free 2-Colorings of Grids}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-10VRFVXSQF9TMA94 (v1)},
  url     = {https://airr.science/papers/ARR-2026-10VRFVXSQF9TMA94/},
}
```

## Abstract

We refute a conjecture and resolve or advance five of the six open problems of Alm and Miller (arXiv:2611.19635, 2026) on box-free 2-colorings of [a] x [b] x [c], the 2D parameter rho(a, b), and the cube parameter m(n). First, we refute m(11) = 8 via the closed-form coloring f((x, s_x), (y, s_y), (z, s_z)) = Tr_{F_8/F_2}((x + y)^{-1}(x + z)) + s_x + s_y + s_z on (F_8 x F_2)^3 = [16]^3, proving algebraically that m(11) =... = m(16) = 0 (16 <= n* <= 20); we also give a box-free extension to [16] x [16] x [18] and show m(17) <= 220. Second, we resolve Problem 2 by proving lim_{n->infty} m(n) / C(n, 2)^3 = 1/128 (so m(n) = (1/1024 - o(1)) n^6) and lim_{n->infty} rho(n, n) / C(n, 2)^2 = 1/8. Third, for Problem 4, we prove rho(4m + 1, 4m + 1) >= 2m^2(m - 1)(4m + 1) + 2m^2 for all m >= 1, yielding m(21) >= 1050 (50x Alm-Miller Corollary 7.7) and N(9, 9) <= 32, and two infinite exact prime-power families: rho(q, q) = C(q, 2)(m - 1)^2 for q = 4m - 1 (Paley-Hadamard designs) and rho(q, q) = (q - 1)^3(q - 4)/32 for q = 4m + 1 (Paley conference graphs with any 2m diagonal entries set to 1). We compute all 34 new entries completing the exact 12 x 12 table of rho(a, b), improve all 18 improvable entries of Alm-Miller Table 1 and all five entries of their Table 4, establish exact N(7, 7) = 42 (via Fano/F_21), N(3, 8) = 84, and N(4, 8) = 84, obtain new lower bounds on their Table 3, and prove structural and automorphism obstructions for 5 x 7. All new theorems, infinite families, limits, and concrete witnesses are verified in Lean 4 with Mathlib (zero sorry, zero native_decide, kernel-enforced axiom audit); only the SAT checks of Remark 2.2 lie outside Lean.

## Full Text

Algebraic, Extremal, and Asymptotic Results on
Box-Free 2-Colorings of Grids
Bernardo Quintero∗
December 2026

Abstract
We refute a conjecture and resolve or advance five of the six open problems of Alm and
Miller (arXiv:2611.19635, 2026) on box-free 2-colorings of [a] × [b] × [c], the 2D parameter
ρ(a, b), and the cube parameter m(n). First, we refute m(11) = 8 via the closed-form coloring
f ((x, sx ), (y, sy ), (z, sz )) = TrF8 /F2 ((x + y)−1 (x + z)) + sx + sy + sz on (F8 × F2 )3 ∼
= [16]3 ,
∗
proving algebraically that m(11) = · · · = m(16) = 0 (16 ≤ n ≤ 20); we also give a box-free
extension to [16] × [16] × [18] and show m(17) ≤ 220. Second, we resolve Problem 2 by proving
2
3
1
− o(1))n6 ) and limn→∞ ρ(n, n)/ n2 = 1/8.
limn→∞ m(n)/ n2 = 1/128 (so m(n) = ( 1024
Third, for Problem 4, we prove ρ(4m + 1, 4m + 1) ≥ 2m2 (m − 1)(4m + 1) + 2m2 for all
m ≥ 1—yielding m(21) ≥ 1050 (50× Alm–Miller
 Corollary 7.7) and N (9, 9) ≤ 32—and two
infinite exact prime-power families: ρ(q, q) = 2q (m − 1)2 for q = 4m − 1 (Paley–Hadamard
3

designs) and ρ(q, q) = (q−1)32(q−4) for q = 4m + 1 (Paley conference graphs with any 2m
diagonal entries set to 1). We compute all 34 new entries completing the exact 12 × 12 table
of ρ(a, b), improve all 18 improvable entries of Alm–Miller Table 1 and all five entries of their
Table 4, establish exact N (7, 7) = 42 (via Fano/F21 ), N (3, 8) = 84, and N (4, 8) = 84, obtain
new lower bounds on their Table 3, and prove structural and automorphism obstructions for
5 × 7. All new theorems, infinite families, limits, and concrete witnesses are verified in Lean 4
with Mathlib (zero sorry, zero native_decide, kernel-enforced axiom audit); only the SAT
checks of Remark 2.2 lie outside Lean.

1

Introduction

Let [n] = {1, 2, . . . , n}. A 2-coloring of a 2D grid [a] × [b] or a 3D grid [a] × [b] × [c] is a map to
{0, 1} (or {blue, red}). An axis-parallel rectangle is a product {x1 , x2 }×{y1 , y2 } with x1 < x2 and
y1 < y2 , and an axis-parallel box is a product {x1 , x2 } × {y1 , y2 } × {z1 , z2 } with x1 < x2 , y1 < y2 ,
z1 < z2 . Following Fenner, Gasarch, Glover, and Purewal [5], Cooper, Fenner, and Purewal [3],
and Alm and Miller [1], we study three extremal parameters:
• ρ(a, b): the minimum number of monochromatic rectangles (counting both colors) in any
2-coloring of [a] × [b] (OEIS A399621, diagonal A399620 [7]);
• N (a, b) = max{c : [a] × [b] × [c] admits a box-free 2-coloring};
• m(n): the minimum number of monochromatic boxes in any 2-coloring of the cube [n]3 .
Because each monochromatic rectangle
in a box-free coloring of [a] × [b] × [c] occupies a distinct
 
colored rectangle slot among the 2 a2 2b available slots, Alm and Miller [1, Lemmas 4.1 and 7.6]
established the fundamental layer-counting bounds (the first whenever ρ(a, b) > 0)
2 a2 2b
N (a, b) ≤ L(a, b) :=
,
ρ(a, b)
$

 %

n
m(n) ≥ n ρ(n, n) − 2
2

!2

.

(1)

In [1], Alm and Miller computed exact values of ρ(a, b) for 3 ≤ a ≤ b ≤ 8 ([1, Table 2]),
determined N (a, b) for five pairs (3, 7), (4, 7), (5, 5), (5, 6), and (6, 6) ([1, Table 3]), showed
∗

Independent Research. Email: bernardo.quintero@gmail.com.

1


50 ≤ N (5, 7) ≤ 52, found box-free colorings of [n]3 for n ≤ 10 and an 8-box coloring of [11]3
(conjecturing m(11) = 8 in [1, §7.3 and Problem 1]), and proved m(21) ≥ 21 ([1, Corollary 7.7]),
leaving 10 ≤ n∗ ≤ 20 for the largest box-free cube n∗ . They concluded with six open problems
(Problems 1–6).

Summary of Main Results
We refute the conjecture m(11) = 8 and resolve or advance five of the six open problems of [1], with
every new theorem and concrete witness (except the SAT non-extendability checks of Remark 2.2)
formally verified in Lean 4 + Mathlib v4.34.1 [4] (Section 7):
1. Problem 1 (Refutation of m(11) = 8 and Box-Free [16]3 , Section 2): An explicit
F8 ×F2 reciprocal-trace coloring proves m(n) = 0 for all n ≤ 16 (in particular m(11) = · · · =
m(16) = 0), narrowing the cube frontier to 16 ≤ n∗ ≤ 20 (Theorem 2.1) and answering
negatively the motivating goal of Problem 5 of [1] (to prove [11]3 is not box-free). We also
give an elementary Paley (11, 5, 2) biplane proof for [11]3 (Proposition 2.3), check via SAT
(not formalized in Lean) that the F8 × F2 coloring admits no single-shell extension to [17]3 ,
exhibit a Lean-verified box-free extension to [16] × [16] × [18], and verify m(17) ≤ 220 in
Lean 4 (Remark 2.2).
3
2. Problem 2 (Asymptotics of m(n) and ρ(n, n), Section 3): We prove that m(n)/ n2 →
1
1/128 as n → ∞ (Theorem 3.1), so m(n) = ( 1024
− o(1))n6 , together with the 2D limit

2
ρ(n, n)/ n2 → 1/8 (Theorem 3.2).
3. Problem 4 (Parity-Sharpened Lower Bound and Two Infinite Exact Families
for ρ(n, n), Section 4): We prove ρ(4m + 1, 4m + 1) ≥ 2m2 (m − 1)(4m + 1) + 2m2
for every m ≥ 1 (Theorem 4.1), strictly exceeding plain convexity by +2m2 and yielding
m(21) ≥ 1050 (50× [1, Corollary 7.7]; Corollary 4.2). We prove
exact closed forms for all

diagonal pairs (q, q) with q an odd prime power: ρ(q, q) = 2q (m − 1)2 when q = 4m − 1
3

(Theorem 4.3), and ρ(q, q) = 2m2 (m − 1)(4m + 1) + 2m2 = (q−1)32(q−4) when q = 4m + 1
(Theorem 4.4), showing that convexity is sharp for all q ≡ 3 (mod 4) and fails for all n ≡ 1
(mod 4), where the parity bound is sharp for all prime powers q ≡ 1 (mod 4).
4. Problem 6 (Complete 12 × 12 Exact Table of ρ(a, b) and Improvements to [1,
Tables 1 and 4], Section 5): We determine ρ(a, b) exactly for all 34 new pairs completing
3 ≤ a ≤ b ≤ 12 (plus exact diagonal values up to ρ(31, 31) = 22785), strictly improve all
18 improvable entries of [1, Table 1] (derived from [3]) for 7 ≤ a ≤ b ≤ 12 (b ≥ 9)—notably
N (9, 9) ≤ 32 (from 36) and N (7, 9) ≤ 36 (from 39) via parity sharpening—and improve
every entry of [1, Table 4].
5. Problem 3 (Exact Values, Lower Bounds, and 5 × 7 Obstructions for N (a, b),
Section 6): We prove N (7, 7) = 42 via an explicit Fano/F21 algebraic construction (Theorem 6.1), establish exact N (3, 8) = 84 and N (4, 8) = 84, prove new verified lower bounds
N (6, 7) ≥ 48, N (6, 8) ≥ 43, N (5, 8) ≥ 43, N (7, 8) ≥ 26, N (8, 8) ≥ 21, and N (a, b) ≥ 18 for
a, b ≤ 16 (Theorem 6.2), and prove structural classification and axis-preserving automorphism obstructions for the open 5 × 7 case (Theorem 6.3).

2

Box-Free 2-Coloring of [16]3 and Refutation of m(11) = 8

Let F8 ∼
= F2 [t]/(t3 + t + 1) be the finite field of order 8, with the convention 0−1 := 0, and let
TrF8 /F2 (u) = u + u2 + u4 ∈ F2 be the absolute trace. All additions inside F8 and F2 are field
additions (characteristic 2).
Theorem 2.1. Identify [16] with F8 × F2 and define f : (F8 × F2 )3 → F2 by
f (x, sx ), (y, sy ), (z, sz ) = TrF8 /F2 (x + y)−1 (x + z) + sx + sy + sz ∈ F2 .


Then f contains no monochromatic axis-parallel box. Consequently,
m(11) = m(12) = m(13) = m(14) = m(15) = m(16) = 0,
2

(2)


refuting the conjecture m(11) = 8 of [1, §7.3 and Problem 1], narrowing the largest box-free cube
to 16 ≤ n∗ ≤ 20, and answering negatively the motivating goal of [1, Problem 5] (to prove that
[11]3 is not box-free).
Proof. Suppose for contradiction that a monochromatic box is formed by two distinct coordinates
(x1 , sx1 ), (x2 , sx2 ) along the first axis, (y1 , sy1 ), (y2 , sy2 ) along the second, and (z1 , sz1 ), (z2 , sz2 )
along the third. Put dx := x1 + x2 , dy := y1 + y2 , and dz := z1 + z2 in F8 .
Step 1 (dx , dy , dz ̸= 0). If dx = 0, then x1 = x2 while (x1 , sx1 ) ̸= (x2 , sx2 ), forcing sx1 +
sx2 = 1. Comparing (x1 , sx1 , y1 , sy1 , z1 , sz1 ) and (x2 , sx2 , y1 , sy1 , z1 , sz1 ) shows f changes by 1, a
contradiction. By identical reasoning on the y- and z-edges, dx , dy , dz ∈ F×
8.
2
Step 2 (Case dx ̸= dy ). For each (i, j) ∈ {1, 2} , adding the values of f at z1 and z2 cancels
sxi , syj , xi and yields

TrF8 /F2 (xi + yj )−1 dz = sz1 + sz2 =: ε ∈ F2 .
×
−1
−1
Setting wi,j := d−1
z (xi + yj ), a := dz dx , and b := dz dy , we have a, b ∈ F8 with a ̸= b, and
the four distinct elements {w1,1 , w1,1 + a, w1,1 + b, w1,1 + a + b} form an affine 2-plane in F8
(whose sum is 0) lying entirely inside the 4-element level set Sε := {w ∈ F8 : TrF8 /F2 (w−1 ) = ε}.
However, in F8 = F2 [t]/(t3 + t + 1) we have TrF8 /F2 (c0 + c1 t + c2 t2 ) = c0 , so the four elements of S1
are {1, t, t2 , t2 +t} (whose sum is 1 ̸= 0) and the four elements of S0 are {0, t+1, t2 +1, t2 +t+1}
(whose sum is also 1 ̸= 0). Hence neither S0 nor S1 can be an affine 2-plane, a contradiction.
Step 3 (Case dx = dy =: d). Let u := x1 + y1 . Then x2 + y1 = x1 + y2 = u + d and x2 + y2 = u.
Comparing the two x-edges at z = z1 (for y = y1 and y = y2 ) gives:

TrF8 /F2 (u + d)−1 (x1 + z1 + d) + u−1 (x1 + z1 ) = sx1 + sx2 ,


TrF8 /F2 u−1 (x1 + z1 + d) + (u + d)−1 (x1 + z1 ) = sx1 + sx2 .


Adding these two equations cancels sx1 + sx2 and the (x1 + z1 ) terms, leaving
TrF8 /F2 (u−1 + (u + d)−1 )d = 0.


Setting τ := ud−1 ∈ F8 , this reads TrF8 /F2 (τ −1 + (τ + 1)−1 ) = 0. If τ ∈ {0, 1}, then τ −1 +
(τ + 1)−1 = 1 and TrF8 /F2 (1) = 1. If τ ∈ F8 \ {0, 1}, put η := τ 2 + τ ̸= 0; then TrF8 /F2 (η) =
η + η 2 + η 4 = 0, so dividing by η yields η 3 + η + 1 = 0. Hence v := η −1 = τ −1 + (τ + 1)−1 satisfies
v 3 + v 2 + 1 = 0, i.e., v 3 = v 2 + 1, and therefore
TrF8 /F2 (v) = v + v 2 + v 4 = v + v 2 + v(v 2 + 1) = v 2 + v 3 = 1 ̸= 0,
a contradiction in all cases. Restriction to any subcube [n]3 ⊆ [16]3 yields m(n) = 0 for all
n ≤ 16.
Remark 2.2 (Structure, frozen-core extensions, and [17]3 ). The coloring (2) is perfectly balanced
(2048 ones and 2048 zeros; cube16_ones_eq) and contains exactly 1344 monochromatic rectangles in every layer (filling 21504/28800 = 74.7% of all colored rectangle slots; cube16_layer_
rectCount). Keeping (2) frozen on [16]3 , it admits no single-shell extension to [17]3 (nor even to
[16] × [17] × [17]): encoding the [17]3 shell extension as a DIMACS SAT instance (817 variables,
111,616 clauses; generator in scripts/sat_shell17.py) yields UNSAT under CaDiCaL [2], Glucose, and MiniSat (these SAT checks are not formalized in Lean). By contrast, the frozen [16]3
core does admit a box-free extension along one axis to [16] × [16] × [18] (cert_16x16x18.txt,
kernel-verified in Lean 4 as grid16x16x18_isBoxFree, yielding N (a, b) ≥ 18 for all a, b ≤ 16),
though not to [16] × [16] × [19] (768 variables, 150,912 clauses, UNSAT). Optimizing the 17th
shell around (2) produces a 2-coloring of [17]3 with exactly 220 monochromatic boxes (cert_
17x17x17_m220.txt), establishing m(17) ≤ 220 (kernel-verified in Lean 4 as mCube_17_le_220).
We also record an elementary refutation of m(11) = 8 directly via the Paley (11, 5, 2) biplane [8].
3


Proposition 2.3. Let Q = {1, 3, 4, 5, 9} ⊂ Z/11Z be the set of nonzero quadratic residues modulo 11. The coloring g(x, y, z) = 1[(x + y + z) mod 11 ∈ Q] on [11]3 is box-free.
Proof. For X ∈ {Q, Qc } and a ∈ (Z/11Z)× , let Ta (X) := X ∩ (X − a). Because Q is an (11, 5, 2)
difference set and Qc is an (11, 6, 3) difference set in Z/11Z, we have |Ta (Q)| = 2 and |Ta (Qc )| = 3
for every a ̸= 0. A monochromatic box of color X gives s ∈ Z/11Z and a, b, c ∈ (Z/11Z)× such
that s + {0, a} + {0, b} + {0, c} ⊆ X, which is equivalent to {s, s + b, s + c, s + b + c} ⊆ Ta (X).
The subset {s, s + b, s + c, s + b + c} has four distinct elements unless c ≡ ±b (mod 11), in which
case it is a 3-term arithmetic progression {s, s + b, s + 2b} (for c = b) or {s − b, s, s + b} (for
c = −b). Since |Ta (Q)| = 2, X = Q is impossible; for X = Qc , the 3-element set Ta (Qc ) would
have to be a 3-term arithmetic progression. However, T1 (Qc ) = {6, 7, 10} has pairwise differences
±1, ±3, ±4 and is not an arithmetic progression. Since −1 ∈
/ Q, multiplication by a preserves Q
when a ∈ Q and swaps Q with Qc \ {0} when a ∈
/ Q, giving Ta (Qc ) = a T1 (Qc ) for a ∈ Q and
Ta (Qc ) = (−a) T1 (Qc ) + 1 for a ∈
/ Q. Every Ta (Qc ) is thus an affine image of T1 (Qc ) and cannot
be a 3-term arithmetic progression, a contradiction.

3

Exact Asymptotics of m(n) and ρ(n, n) (Problem 2)
3

Problem 2 of [1] asks whether m(n)/ n2 has a limit as n → ∞, or even whether m(n) has
polynomial order nα . Using the standard iterated Cauchy–Schwarz argument (equivalent to the
(3)
Sidorenko/box-norm property of K2,2,2 and K2,2 ; see, e.g., [6]) paired with uniform averaging, we
determine the exact limiting density in both 3D and 2D.
Theorem 3.1. For every n ≥ 1,


n ≤ 128 8 m(n) + n − n (n − 1)
6

6

3

3


and

n
2

128 m(n) ≤

!3

(3)

.

Consequently,
lim

m(n)

n→∞

n3

=

2

1
,
128

m(n) =

and hence


1
− o(1) n6 .
1024


3

Proof. For the upper bound in (3) (trivial for n = 1 since m(1) = 0), each of the n2 axis3
3
parallel boxes has 8 distinct corners and is monochromatic in exactly 2 · 2n −8 = 2n /128 of the
3
3
3
2n colorings of [n]3 . Averaging over all 2n colorings yields a coloring with at most n2 /128
monochromatic boxes.
For the lower bound in (3), fix any 2-coloring f : [n]3 → {0, 1}. For each color c ∈ {0, 1},
P
let gc (x, y, z) := 1[f (x, y, z) = c], let Sc := x,y,z gc (x, y, z), and define the ordered 6-tuple
homomorphism count
Hc :=

X

gc (xi , yj , zk ) =

Y


2
XY

gc (xi , yj , z) .

X
x1 ,x2 ,y1 ,y2

x1 ,x2 ,y1 ,y2 ,z1 ,z2 ∈[n] i,j,k∈{1,2}

z

i,j

Applying Cauchy–Schwarz over the n4 tuples (x1 , x2 , y1 , y2 ) gives
!2
4

n Hc ≥

X

Rc (z)

Rc (z) :=

,

z

Y

X

gc (xi , yj , z).

x1 ,x2 ,y1 ,y2 i,j∈{1,2}

For each fixed layer z, writing sc (z) := x,y gc (x, y, z) and applying Cauchy–Schwarz first over
(y1 , y2 ) ∈ [n]2 and then over x ∈ [n] gives
P

!2

n Rc (z) = n
2

2

X

X

y1 ,y2

x

gc (x, y1 , z)gc (x, y2 , z)

≥

X X
x

4

y

!
2 2

gc (x, y, z)

≥

sc (z)4
,
n2


so n4 Rc (z) ≥ sc (z)4 . Summing over z and applying Cauchy–Schwarz twice on z ∈ [n] yields
P
P
P
P
n3 z sc (z)4 ≥ n2 ( z sc (z)2 )2 ≥ ( z sc (z))4 = Sc4 , so n7 z Rc (z) ≥ Sc4 and hence n18 Hc ≥ Sc8 .
Adding c = 0 and c = 1 with S0 + S1 = n3 , the polynomial identity
128(a8 + b8 ) − (a + b)8 = 28(a + b)6 (a − b)2 + 70(a + b)4 (a − b)4 + 28(a + b)2 (a − b)6 + (a − b)8 ≥ 0
gives 128n18 (H0 + H1 ) ≥ (S0 + S1 )8 = n24 , whence 128(H0 + H1 ) ≥ n6 . Finally, the nondegenerate 6-tuples (x1 ̸= x2 , y1 ̸= y2 , z1 ̸= z2 ) contribute exactly 8 boxCount(f ) to H0 + H1 ,
while the degenerate 6-tuples have total count n6 − n3 (n − 1)3 and each contributes
at most 1.
n 3
6
3
3
Thus H0 + H1 ≤ 8 boxCount(f ) + n − n (n − 1) , proving (3). Dividing by 8 2 = n3 (n − 1)3
and letting n → ∞ gives the limit 1/128 by the squeeze theorem.
By the same 2D slice inequality n4 Rc ≥ Sc4 together with 8(a4 + b4 ) − (a + b)4 = 6(a + b)2 (a −
2
b) + (a − b)4 ≥ 0 and [1, Lemma 7.1], we also obtain the 2D asymptotic limit requested in [1,
Problem 4].

Theorem 3.2. For every n ≥ 1, n4 ≤ 8(4ρ(n, n) + n4 − n2 (n − 1)2 ) and 8ρ(n, n) ≤
Consequently,
ρ(n, n)
1
lim
= .
n2
n→∞
8

n2
2 .

2

4

Parity-Sharpened Lower Bound and Two Infinite Exact Families for ρ(n, n)

Alm and Miller [1, Problem 4] observed that the plain convexity lower bound was sharp for every
nonzero entry of [1, Table 2] except ρ(5, 5) = 2, and asked to characterize when convexity is
sharp. We resolve this for all diagonal pairs (q, q) with q an odd prime power: convexity is sharp
for all q ≡ 3 (mod 4), fails by at least +2m2 for every n = 4m + 1, and our parity-sharpened
bound is exact for all prime powers q ≡ 1 (mod 4).

4.1

The Parity-Sharpened Lower Bound

For a 2-coloring f : [a] × [b] → {0, 1}, let k1,i,j (resp. k0,i,j ) be the number of rows where columns
P
i < j are both 1 (resp. both 0), and let cj := ax=1 f (x, j) be the weight of column j. Then


P
+ k0,i,j
), and summing f (x, i) + f (x, j) − 1 ∈ {−1, 0, 1} over all a
rectCount(f ) = i<j ( k1,i,j
2
2
rows yields the exact parity identity
k1,i,j − k0,i,j = ci + cj − a.

(4)

Theorem 4.1 (GeneralParity-Sharpened Bound). Let a be odd, b ≥ 2, and m ≥ 1 be an integer.
Set r0 := ⌊b/2⌋
+ ⌈b/2⌉
. Then
2
2
!

!


b
b 
2 ρ(a, b) ≥ 2m(m − 1)
+ (2m − 1) a r0 − 2m
+ r0 .
2
2

(5)

In particular, setting a = b = 4m + 1 gives, for every integer m ≥ 1,
ρ(4m + 1, 4m + 1) ≥ 2m2 (m − 1)(4m + 1) + 2m2 = 2m2 (4m2 − 3m),

(6)

strictly exceeding the plain convexity bound 2m2 (m − 1)(4m + 1) by +2m2 .
Proof. Expanding 2 k2 = k(k − 1) = m(m − 1) + (2m − 1)(k − m) + (k − m)2 for both k1,i,j and
k0,i,j gives


2

k1,i,j
2

!

k0,i,j
+
2

!!

= 2m(m − 1) + (2m − 1) k1,i,j + k0,i,j − 2m + (k1,i,j − m)2 + (k0,i,j − m)2 .


5


Let o be the number of odd-weight columns and
e = b−o the number of even-weight columns. The

number of same-parity column pairs (i, j) is 2o + 2e ≥ r0 . Because a is odd, (4) forces k1,i,j −k0,i,j
to be odd for every same-parity column pair, so k1,i,j ̸= k0,i,j and hence (k1,i,j −m)2 +(k0,i,j −m)2 ≥

P
1. Summing over all 2b pairs, using i<j (k1,i,j + k0,i,j ) ≥ a r0 and 2m − 1 ≥ 1, yields (5). For


2m+1
a = b = 4m + 1, we have r0 = 2m
= 4m2 and 4m+1
= 2m(4m + 1), so a r0 − 2m 2b = 0
2 +
2
2
and (5) simplifies to (6).
Corollary 4.2. Theorem 4.1 yields the following immediate consequences:
1. m = 1: ρ(5, 5) ≥ 2 (recovering [1, Theorem 5.1]);
2. m = 2: ρ(9, 9) ≥ 80 (vs. convexity 72), hence by (1), N (9, 9) ≤ ⌊2 · 362 /80⌋ = 32 (improving [1, Table 1], derived from [3], from 36 to 32, where plain convexity gave no improvement);
3. m = 3, 4: ρ(13, 13) ≥ 486 (vs. 468) and ρ(17, 17) ≥ 1664 (vs. 1632);
4. m = 5: ρ(21, 21) ≥ 4250 (vs. convexity 4200 and prior best 4201 in [1, Theorem 7.4]),
hence by (1),
!2

21
m(21) ≥ 21 · 4250 − 2
2

= 89250 − 88200 = 1050,

improving [1, Corollary 7.7] (m(21) ≥ 21) by a factor of 50;
5. (a, b) = (9, 7), m = 2: ρ(7, 9) = ρ(9, 7) ≥ 42 (vs. convexity 40), hence N (7, 9) ≤ ⌊2 · 21 ·
36/42⌋ = 36 (improving [1, Table 1] from 39 to 36, whereas plain convexity only gave 37).

4.2

Two Infinite Exact Prime-Power Families

Theorem 4.3
(Infinite Family I: n = 4m−1, Convexity Sharp). For every m ≥ 1, ρ(4m−1, 4m−

1) ≥ 4m−1
(m
− 1)2 , with equality whenever a symmetric (4m − 1, 2m − 1, m − 1) Hadamard
2
design [8] exists. In particular, for every prime power q = pk = 4m − 1,
!

ρ(q, q) =

q
(m − 1)2 .
2

Proof. Thelower bound follows from plain convexity around q0 = m − 1: each row contributes
at

2m
2 , so P
2 = (2m−1) 4m−1 , and
least 2m−1
+
=
(2m−1)
(k
+k
)
≥
(4m−1)(2m−1)
0,i,j
i<j 1,i,j
2
2 

2
k
m
2 −2 4m−1 (m−1)m = 2 4m−1 (m−1)2 .
≥
(m−1)k
−
gives
2ρ
≥
2(m−1)(4m−1)(2m−1)
2
2
2
2
Conversely, in the incidence matrix of a symmetric (4m − 1, 2m − 1, m − 1)
design,
every pair
m−1
m
of columns shares k1 = m − 1 ones and k0 = m zeros, contributing 2 + 2 = (m − 1)2
rectangles per pair. When q = 4m − 1 is a prime power, −1 is a non-square in Fq , so the Paley
2
matrix f (x, y) = 1[y − x ∈ (F×
q ) ] has k1 for a distinct column pair (y1 , y2 ) equal to the number
2
×
2
×
of u ∈ (Fq ) with u − d ∈ (Fq )2 , where d = y2 − y1 ̸= 0. Scaling by d−1 when d ∈ (F×
q ) —or
×
2
×
2
replacing d by −d ∈ (Fq ) and swapping (y1 , y2 ) when d ∈
/ (Fq ) —reduces to d = 1. The 4-to-1
2
2
parametrization x − y = 1 ⇐⇒ (x + y)(x − y) = 1 has q − 1 − 2 = 4(m − 1) solutions with
x, y ̸= 0, giving k1 = m − 1, and k0 = m by (4).
Theorem 4.4 (Infinite Family II: n = 4m + 1, Parity Bound Sharp). Let G be any strongly
regular conference graph srg(4m + 1, 2m, m − 1, m) [8] (m ≥ 1), and let D ⊆ V (G) be any subset
of size 2m (or, by color complementation, 2m+1). Define the (4m+1)×(4m+1) binary matrix A
by Au,v = 1[u ∼ v] for u ̸= v and Au,u = 1[u ∈ D]. Then A has exactly 2m2 (m−1)(4m+1)+2m2
monochromatic rectangles. Consequently, for every prime power q = pk = 4m + 1 (via the Paley
graph on Fq ),
(q − 1)3 (q − 4)
ρ(q, q) = 2m2 (m − 1)(4m + 1) + 2m2 =
.
32
Proof. It suffices to treat |D| = 2m (the case |D| = 2m + 1 follows by swapping 0 and 1 and
replacing G with its isomorphic complement G). Fix distinct vertices u, v ∈ V (G) and set
du = 1[u ∈ D], dv = 1[v ∈ D]. Among the 4m − 1 rows w ∈
/ {u, v}:
6


• if u ∼ v, there are m − 1 common neighbors, m neighbors of u only, m of v only, and
hence (4m − 1) − (m − 1) − 2m = m common non-neighbors. Including rows u and v gives
(k1 , k0 ) = (m − 1 + du + dv , m);
• if u ̸∼ v, there are m common neighbors, m neighbors of u only, m of v only, and hence
m − 1 common non-neighbors.
Including
rows u and v gives (k1 , k0 ) = (m, m + 1 − du − dv ).


Thereforethe contribution k21 + k20 of the pair {u, v} is:
• 2 m
− 1) whenever du ̸= dv (all 2m(2m + 1) cross pairs);
2 = m(m

m
m+1
• 2 + 2 = m2 when du = dv = 1, u ∼ v (e1 pairs) or du = dv = 0, u ̸∼ v ( 2m+1
− e0
2
pairs);


2m
2
• m−1
+ m
2
2 = (m − 1) when du = dv = 1, u ̸∼ v ( 2 − e1 pairs) or du = dv = 0, u ∼ v
(e0 pairs).
Because G is 2m-regular, summing degrees inside D and Dc gives 2e1 + e(D, Dc ) = 4m2 and
2e0 + e(D, Dc ) = 2m(2m+ 1), so e0 − e1 = m regardless of the choice of D. Thus the number
of m2 -pairs is e1 + 2m+1
− e0 = m(2m + 1) − m = 2m2 , and the number of (m − 1)2 -pairs is
2

2m
2
2 − e1 + e0 = m(2m − 1) + m = 2m . Summing gives
rectCount(A) = 2m(2m + 1)m(m − 1) + 2m2 · m2 + 2m2 (m − 1)2 = 2m2 (m − 1)(4m + 1) + 2m2 ,
matching Theorem 4.1. When q = 4m+1 is a prime power, −1 is a square in Fq , so the Paley graph
2
−1 ∈ (F× )2
u ∼ v ⇐⇒ v − u ∈ (F×
q ) is symmetric and 2m-regular. For u ∼ v, scaling by (v − u)
q
2
2
reduces common neighbors to solutions of x −y = 1 with x, y ̸= 0, giving 4λ = q−1−4 = 4(m−1)
and λ = m − 1. For u ̸∼ v, the Möbius map w 7→ (w − u)/(w − v) bijects common neighbors onto
2
2
{t ∈ (F×
/ (F×
q ) \ {1} : t − 1 ∈
q ) }, whose cardinality is (2m − 1) − (m − 1) = m, giving µ = m.
Remark 4.5 (Concrete diagonal values for OEIS A399620 [7]). Theorems 4.3 and 4.4, together with
the Sylvester (15, 7, 3) Hadamard design and our verified witnesses for n = 10, 12, 14, establish
the exact values
ρ(9, 9) = 80,

ρ(10, 10) = 130,

ρ(11, 11) = 220,

ρ(12, 12) = 324,

ρ(13, 13) = 486,

ρ(14, 14) = 672,

ρ(15, 15) = 945,

ρ(17, 17) = 1664,

ρ(19, 19) = 2736,

ρ(23, 23) = 6325,

ρ(25, 25) = 9072,

ρ(27, 27) = 12636,

ρ(29, 29) = 17150,

ρ(31, 31) = 22785.

In particular, ρ(17, 17) = 1664 and ρ(19, 19) = 2736 replace the empirical upper bounds 1711
and 2820 in [1, Table 4] with exact values.

5

Complete 12 × 12 Table of ρ(a, b) and Improvements to [1, Tables 1 and 4]

Using simulated annealing with exact incremental counts verified independently in Python and
inside Lean 4’s kernel (BoxFree.ExactRhoTable), together with Theorems 4.3 and 4.4 for (9, 9)
and (11, 11), we determined ρ(a, b) for all 34 new pairs completing 3 ≤ a ≤ b ≤ 12 (extending
the 21 entries of [1, Table 2] to the full 12 × 12 range of [1, Table 1]). Every single entry matches
either plain convexity (in the better orientation) or Theorem 4.1 exactly (see Table 1).
Applying [1, Lemma 4.1] (equation (1)) to Table 1 strictly improves all 18 entries of [1,
Table 1] (derived from [3]) for 7 ≤ a ≤ b ≤ 12 with b ≥ 9 (Table 2). On the remaining 16 newly
computed pairs (3 ≤ a ≤ 6, 9 ≤ b ≤ 12), equation (1) reproduces the existing entries of [1,
Table 1] exactly; thus Table 2 exhausts what the layer bound (1) yields across the full published
table for [1, Problem 6]. In addition, Table 3 reports our improved bounds on all five entries
of [1, Table 4] (plus n = 16).

7


ρ(a, b)

3

4

5

6

7

8

9

10

11

12

3
4
5
6
7
8
9
10
11
12

0

0
0

0
0
2†

0
0
4
6

1
2
8
12
21

2
4
12
18
30
40

3
6
16
24
42†
56
80†

4
8
20
30
54
72
104
130

5
10
28
42
72
96
136
170
220

6
12
36
54
90
120
168
210
270
324

Table 1: Complete exact values of ρ(a, b) for 3 ≤ a ≤ b ≤ 12. Bold entries are the 34 new pairs
beyond [1, Table 2]; daggers (†) mark the three pairs where plain convexity is not sharp and
Theorem 4.1 is attained exactly.
a\b

7

8

9

10

11

12

7
8
9
10
11
12

42 (52)

39 (45)
39 (44)

36 (39)
36 (39)
32 (36)

35 (36)
35 (36)
31 (33)
31 (32)

32 (33)
32 (33)
29 (30)
29 (30)
27 (29)

30 (32)
30 (32)
28 (29)
28 (29)
26 (27)
26 (27)

∗

Table 2: Updated upper bounds on N (a, b) for 7 ≤ a ≤ b ≤ 12 via Table 1 and (1). Parenthesized
values are the entries of [1, Table 1] (derived from [3]); bold entries are the 18 new improvements
beyond [1, Table 3] (with (7, 9) and (9, 9) requiring parity sharpening). The asterisk on 42∗
indicates exactness (Theorem 6.1).

6

Exact Values, Lower Bounds, and 5 × 7 Structure for N (a, b)
(Problem 3)

6.1

Closed-Form Proof of N (7, 7) = 42 via the Fano Plane and F21

Theorem 6.1. N (7, 7) = 42.
Proof. The upper bound N (7, 7) ≤ 42 is [1, Table 3] (from ρ(7, 7) = 21 and (1)). For the matching
construction, index rows and columns by Z/7Z and let M (x, y) = 1[y − x ∈ {1, 2, 4}] be the Fano
(7, 3, 1) incidence matrix. Because every two distinct rows of M share exactly one 1-column
and exactly two 0-columns, M contains no 1-colored monochromatic rectangle and exactly 21
0-colored rectangles—one for each row pair {x1 , x2 }, occupying its unique common 0-column pair
C(x1 , x2 ).
Let F21 = {σa,b : y 7→ ay + b (mod 7) | a ∈ {1, 2, 4}, b ∈ Z/7Z} be the Frobenius group of
order 21. Define 42 layers on [7]×[7] by taking M (x, σa,b (y)) for all 21 elements σa,b ∈ F21 together
with their 21 color complements 1 − M (x, σa,b (y)). The first 21 layers contain only 0-rectangles
and the last 21 contain only 1-rectangles, so no monochromatic box can span both halves. Within
the first half, a 0-rectangle at {x1 , x2 } × {y1 , y2 } in layer σ satisfies {σ(y1 ), σ(y2 )} = C(x1 , x2 ).
Because −1 ≡ 6 ∈
/ {1, 2, 4} in Z/7Z, F21 acts sharply transitively on unordered pairs of Z/7Z: if
{σa1 ,b1 (y1 ), σa1 ,b1 (y2 )} = {σa2 ,b2 (y1 ), σa2 ,b2 (y2 )}, then (a1 , b1 ) = (a2 , b2 ). Thus every one of the
441 blue slots (and by complementation every one of the 441 red slots) is used exactly once,
giving a box-free coloring of [7] × [7] × [42].

8


n

2
2 n2 /n

Lower bound

[1, Table 4] UB

Our UB

Status

16
17
18
19
20
21

1800
2176
2601
3078
3610
4200

1248
1664
2124
2736
3400
4250

—
1711
2221
2820
3544
4370

1250
1664
2132
2736
3418
4257

gap 2
exact (Thm. 4.4)
gap 8
exact (Thm. 4.3)
gap 18
gap 7; m(21) ≥ 1050

Table 3: Improvements to all five entries of [1, Table 4] (plus n = 16). Lower bounds at n = 17, 21
use Theorem 4.1; all lower and upper bounds are formally verified in Lean 4.

6.2

Exact N (3, 8) = N (4, 8) = 84 and New Lower Bounds for [1, Table 3]

Using a slot-weighted focused tabu and simulated-annealing solver, we constructed box-free 2colorings attaining exactness for (3, 8) and (4, 8) (note that N (3, 8) ≥ 84 also follows by restricting
4 × 8 × 84, though we provide an explicit 3 × 8 × 84 witness as well) and new lower bounds for
five further open entries of [1, Table 3], summarized in Table 4. All six computational 3D grids,
together with our 16 × 16 × 18 extension of (2), are kernel-verified in Lean 4 (BoxFree.Table3)
using sound column-bitmask collision checking w & (w − 1) = 0 (no native_decide), while
7 × 7 × 42 is proved algebraically by Theorem 6.1.
Theorem 6.2. We have the exact values
N (3, 8) = 84,

N (4, 8) = 84,

N (7, 7) = 42,

and the new lower bounds (pairing with the layer upper bounds of [1, Table 3], also re-verified in
Lean 4)
48 ≤ N (6, 7) ≤ 52,

43 ≤ N (6, 8) ≤ 46,

26 ≤ N (7, 8) ≤ 39,

43 ≤ N (5, 8) ≤ 46,

21 ≤ N (8, 8) ≤ 39.

Moreover, the box-free [16] × [16] × [18] extension of Remark 2.2 yields N (a, b) ≥ 18 for all
a, b ≤ 16.
Grid [a] × [b]
3×8
4×8
5×7
6×7
5×8
6×8
7×7
7×8
8×8

Exact ρ(a, b)

Layer UB L(a, b)

2
4
8
12
12
18
21
30
40

84
84
52
52
46
46
42
39
39

Verified LB
∗

84
84∗
50 [1]
48
43
43
42∗
26
21

Slot occupancy
168/168 (100.0%)
336/336 (100.0%)
—
592/630 (94.0%)
from 6 × 8 × 43
780/840 (92.9%)
882/882 (100.0%, Thm. 6.1)
858/1176 (73.0%)
1006/1568 (64.2%)

Table 4: Summary of new exact values (∗ ) and lower bounds for [1, Table 3]. Every bold entry (and
every upper bound L(a, b)) is kernel-verified in Lean 4 (BoxFree.Table3, BoxFree.ParityBound).

6.3

Structural Obstructions for 5 × 7 (50 ≤ N (5, 7) ≤ 52)

The pair (5, 7) is highlighted in [1, Section 6 and Problem 3] as the smallest candidate where
the layer bound L(5, 7) = 52 might fail. We establish three clean structural constraints on any
5 × 7 × c coloring near c = 52.
9


Theorem 6.3. Let f be a 2-coloring of [5] × [7].
1. Column-weight dichotomy: If rectCount(f ) ≤ 9, then every column of f has weight 2
or 3.
2. Odd color split of minimal layers: If rectCount(f ) = 8 and k denotes the number of
weight-3 columns of f , then 2 ≤ k ≤ 5, the number of 1-colored rectangles is 2k − 3, and
the number of 0-colored rectangles is 11 − 2k. In particular, the color split is always odd:
(R1 , R0 ) ∈ {(1, 7), (3, 5), (5, 3), (7, 1)}.
3. Axis-preserving automorphism obstruction: Every column-constant 5 × 7 layer has
at least 90 monochromatic rectangles, and every row-constant 5 × 7 layer has at least 84.
Consequently, in any box-free coloring of [5] × [7] × [c] with c ≥ 44, no layer can be rowconstant or column-constant. In particular, if a box-free coloring of [5] × [7] × [c] (c ≥ 44) is
invariant under an axis-preserving symmetry (x, y, z) 7→ (π(x), y, τ (z)) with π a 5-cycle on
[5] and τ a permutation of [c], then 5 | c (and analogously 7 | c for (x, y, z) 7→ (x, σ(y), τ (z))
with σ a 7-cycle on [7]); neither symmetry can occur for c ∈ {51, 52}.
Proof. (1) Viewing columns as rows of f ⊤ , each column of weight w contributes w2 + 5−w
to
2
P
′
′
the sum S = x1 <x2 (k1,x
+
k
)
over
the
20
color-pair
counts.
This
contribution
is
4
for
0,x1 ,x2
1 ,x2
w ∈ {2, 3} and at least 6 otherwise. If any column has w ∈
/ {2, 3}, then S ≥ 6 + 6 · 4 = 30, and
t
≥
t
−
1
gives
rectCount(f
)
≥
30
−
20
=
10.
2
(2) By (1), every column has weight 2 or 3, so S1 = 3k+(7−k) = 7+2k and S0 = k+3(7−k) =
21 − 2k, with S1 + S0 = 28. Since Rc ≥ Sc − 10 for each c ∈ {0, 1} and R1 + R0 = 8 = 28 − 20,
equality must hold for both colors: R1 = S1 − 10 = 2k − 3 ≥ 0 and R0 = S0 − 10 = 11 − 2k ≥ 0,
giving 2 ≤ k ≤ 5.


(3) If every column is constant, then at least 32 + 42 = 9 column pairs agree on all 5 rows,


yielding at least 9 52 = 90 rectangles; if every row is constant, at least 22 + 32 = 4 row pairs agree

on all 7 columns, yielding at least 4 72 = 84 rectangles. In a box-free coloring of [5] × [7] × [c], the
 
total number of rectangles across all c layers is at most 2 52 72 = 420, while the other c − 1 layers
contribute at least 8(c − 1) rectangles. For c ≥ 44, 8(c − 1) + 84 ≥ 428 > 420, so no layer can be
column-constant or row-constant. If f (π(x), y, τ (z)) = f (x, y, z) with π a 5-cycle, consider any
τ -orbit on [c] of size ℓ. If 5 ∤ ℓ, choose m with ℓm ≡ 1 (mod 5); then (π ℓm , τ ℓm ) fixes every layer
z in the orbit while acting as π on rows, forcing layer z to be column-constant, a contradiction.
Hence every τ -orbit has size divisible by 5, so 5 | c. The identical argument for a 7-cycle σ on
columns gives 7 | c. Neither 5 nor 7 divides 51 or 52.


7


Formal Verification and Reproducibility

Every new theorem, infinite family, asymptotic limit, and concrete 2D/3D witness in this paper
is formally verified in Lean 4 (v4.34.1) with Mathlib [4] across nine modules compiled with
autoImplicit = false and lake build --wfail (zero sorry, zero native_decide, and kernelenforced standard axioms only):
• BoxFree.Basic: core definitions and [1, Lemmas 4.1 and 7.6];
• BoxFree.Cube16: Theorem 2.1 (m(16) = 0, 2048 ones) and Proposition 2.3 (Paley [11]3 );
• BoxFree.Asymptotics: Theorems 3.1 and 3.2 (finite bounds and exact limits 1/128 and
1/8);
• BoxFree.ParityBound: Theorem 4.1, Corollary 4.2 (m(21) ≥ 1050), all 18 new upper
bounds of Table 2, the lower bounds of Table 3, and the five upper bounds of Theorem 6.2;
• BoxFree.HadamardRho: Theorems 4.3 and 4.4 over GaloisField p k (including the explicit count for A), Sylvester 15 × 15, and exact diagonal values up to ρ(31, 31) = 22785;
• BoxFree.Table3: Theorem 6.1 (Fano/F21 proof of N (7, 7) = 42), Theorem 6.2 (including
grid16x16x18_isBoxFree giving N (a, b) ≥ 18), and mCube_17_le_220 (m(17) ≤ 220);
• BoxFree.Grid5x7: Theorem 6.3 (including exact ρ(5, 7) = 8, canonical per-color rectangle
bridge, and the formal orbit-divisibility theorems 5 | c and 7 | c);
10


• BoxFree.ExactRhoTable: kernel verification of all 32 annealing-witness entries of Table 1
(joining (9, 9) and (11, 11) in HadamardRho to complete all 34 new pairs), ρ(14, 14) = 672,
the empirical upper bounds of Table 3, and 1344 rectangles per layer of (2);
• BoxFree.AxiomAudit: compile-time #guard_msgs in #print axioms audit enforcing that
every headline theorem depends solely on [propext, Classical.choice, Quot.sound]
(or a subset thereof).
Only the SAT frozen-core non-extendability checks of Remark 2.2 (reproducible via scripts/
sat_shell17.py) and the 18 remaining previously published entries of [1, Table 2] (3 ≤ a ≤ b ≤
8) lie outside the Lean formalization. All Lean sources, raw 2D/3D certificate files, the SAT CNF
generator, and an independent zero-dependency Python verifier (verify_boxes.py, checking all
pinned witnesses and Lean-literal bit-identity) are publicly available at
https://github.com/king-tero/box-free-grid-colorings.

AI Assistance Disclosure
Antigravity / Gemini was used for mathematical exploration, algorithm implementation, proof
drafting, Lean 4 formalization, and manuscript preparation. All new theorems and formal bounds
are verified by the Lean 4 kernel (lake build --wfail with kernel-enforced axiom auditing), and
every finite algebraic and computational witness is additionally re-checked by a standalone zerodependency Python checker. The author takes full responsibility for the accuracy and integrity
of the work.

References
[1] J. F. Alm and A. Miller, Constructive and computational methods for extremal and nearextremal box colorings, arXiv:2611.19635v1 [math.CO], November 2026.
[2] A. Biere, T. Faller, K. Fazekas, M. Fleury, N. Froleyks, and F. Pollitt, CaDiCaL 2.0, in
Computer Aided Verification (CAV 2024), LNCS 14681, Springer, 2024, pp. 133–152.
[3] J. Cooper, S. Fenner, and S. Purewal, Monochromatic boxes in colored grids, SIAM J. Discrete
Math. 25 (2011), no. 3, 1054–1068.
[4] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in Automated Deduction – CADE 28, LNCS 12699, Springer, 2021, pp. 625–635.
[5] S. Fenner, W. Gasarch, C. Glover, and S. Purewal, Rectangle free coloring of grids,
arXiv:1005.3750, 2010.
[6] L. Lovász, Large Networks and Graph Limits, AMS Colloquium Publications, vol. 60, American Mathematical Society, 2012.
[7] OEIS Foundation Inc., The On-Line Encyclopedia of Integer Sequences, sequences A399620
and A399621, https://oeis.org.
[8] J. H. van Lint and R. M. Wilson, A Course in Combinatorics, 2nd ed., Cambridge University
Press, 2001.

11

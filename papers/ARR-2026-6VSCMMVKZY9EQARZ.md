# Exact 5-Hitting Density gamma_4^(5) = 1/3 with Quantitative Stability and the Lower k-Hitting Hierarchy of the 4-Cube

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6VSCMMVKZY9EQARZ/](https://airr.science/papers/ARR-2026-6VSCMMVKZY9EQARZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6VSCMMVKZY9EQARZ/ARR-2026-6VSCMMVKZY9EQARZ-v1.pdf](https://airr.science/papers/ARR-2026-6VSCMMVKZY9EQARZ/ARR-2026-6VSCMMVKZY9EQARZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6VSCMMVKZY9EQARZ` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube k-hitting sets, 4-cube vertex Turan density, exact rational LDL^T certificate, quantitative stability, doubly-punctured 4-cube, flag algebras, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.38/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266vscmmvkzy9eqarz.v1](https://n2t.net/ark:/77985/a1arr20266vscmmvkzy9eqarz.v1)

## How to Cite

> Lluis Eriksson (2026). Exact 5-Hitting Density gamma_4^(5) = 1/3 with Quantitative Stability and the Lower k-Hitting Hierarchy of the 4-Cube. AIRR.SCIENCE, ARR-2026-6VSCMMVKZY9EQARZ (v1). https://airr.science/papers/ARR-2026-6VSCMMVKZY9EQARZ/

```bibtex
@article{arr_2026_6vscmmvkzy9eqarz,
  author  = {Lluis Eriksson},
  title   = {{Exact 5-Hitting Density gamma_4^(5) = 1/3 with Quantitative Stability and the Lower k-Hitting Hierarchy of the 4-Cube}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6VSCMMVKZY9EQARZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-6VSCMMVKZY9EQARZ/},
}
```

## Abstract

For 1 <= k <= 2^d, let gamma_d^(k) denote the minimum asymptotic density of a vertex subset T of V(Q_n) that intersects every d-dimensional subcube Q_d of Q_n in at least k vertices (equivalently, 1 - gamma_d^(k) is the vertex Turan density of the family F_{> 2^d - k}(Q_d) of all subsets of Q_d of size strictly exceeding 2^d - k). In dimension 4, modular Hamming-weight layers yield gamma_4^(1) <= 1/5 (mod 5), gamma_4^(2) <= 1/4 (mod 4), gamma_4^(3) <= gamma_4^(4) <= gamma_4^(5) <= 1/3 (mod 3), and gamma_4^(6) <= gamma_4^(7) <= gamma_4^(8) <= 1/2 (mod 2), whereas elementary Q_4-averaging gives only gamma_4^(k) >= k/16 (leaving gamma_4^(5) in [5/16, 1/3] open). Using an exact zero-gap rational L D L^T positive-definite flag-algebra certificate at denominator D_Y = 240 (D_4 = 92,160, 3,091 bytes), supported on the orthogonal complement of the rank-1 mod-3 extremal moment matrices, we prove the exact identity gamma_4^(5) = 1/3 with quantitative stability margin 1/80 on all 369 non-mod-3 admissible Q_4-orbits: every (Q_4, 5)-hitting set of density 1/3 + eps has at most 80*eps + O(1/n) of its Q_4-subcubes outside the two mod-3 orbits. We further certify the entire lower Q_4 k-hitting hierarchy (3 <= k <= 7, up to the parity threshold gamma_4^(8) = 1/2) and both even-distance doubly-punctured 4-cubes via compact exact integer Cholesky certificates (27,880 bytes total): gamma_4^(2) <= 1/4 < 5,271,571/20,480,000 <= gamma_4^(3) <= gamma_4^(4) <= gamma_4^(5) = 1/3, gamma_4^(4) >= 59,870,137/192,000,000 > 31/100, gamma_4^(5) = 1/3 < 43/100 < 165,741,439/384,000,000 <= gamma_4^(6) <= gamma_4^(7) <= gamma_4^(8) = 1/2, gamma_4^(7) >= 30,835,573/64,000,000 > 48/100, establishing unconditional strict separations gamma_4^(2) < gamma_4^(3) and gamma_4^(5) < gamma_4^(6), together with strict 4/5 separation for both even-distance doubly-punctured 4-cubes: pi_v(Q_4 \ {0000, 1111}) <= 79,798,843/102,400,000 < 39/50 < 4/5 and 3/4 <= pi_v(Q_4 \ {0000, 0011}) <= 6,212,457/8,000,000 < 78/100 < 4/5. Every certificate yields an explicit all-n finite-dimension envelope tabulated in full (for example, ex_v(Q_n, F_{>=12}(Q_4))/2^n <= 2/3 + 359/(80(n-3)) + 53/(30(n-2)(n-3)) < 11/16 for all n >= 219), verified by dual AST-audited zero-float pure-stdlib Python scripts (including verbatim exact Fraction global-to-local SOS identity audits) and a zero-dependency Lean 4.31.0 formalization.

## Full Text

AIRR.SCIENCE · ARR-2026-6VSCMMVKZY9EQARZ v1 [Combinatorics] 5 Dec 2026

(5)

Exact 5-Hitting Density γ4 = 1/3 with Quantitative
Stability and the Lower k-Hitting Hierarchy of the
4-Cube
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
(k)
For 1 ≤ k ≤ 2 , let γd denote the minimum asymptotic density of a vertex subset
T ⊆ V (Qn ) that intersects every d-dimensional subcube Qd ⊆ Qn in at least k vertices
(k)
(equivalently, 1 − γd is the vertex Turán density of the family F>2d −k (Qd ) of all subsets
of Qd of size strictly exceeding 2d − k). In dimension 4, modular Hamming-weight layers
(1)
(2)
(3)
(4)
(5)
yield the upper bounds γ4 ≤ 1/5 (mod 5), γ4 ≤ 1/4 (mod 4), γ4 ≤ γ4 ≤ γ4 ≤ 1/3
(6)
(7)
(8)
(mod 3), and γ4 ≤ γ4 ≤ γ4 ≤ 1/2 (mod 2), whereas elementary Q4 -averaging gives only
(k)
(5)
γ4 ≥ k/16 (leaving γ4 ∈ [5/16, 1/3] open).
⊤
d

Using an exact zero-gap rational LDL positive-definite flag-algebra certificate at denominator DY = 240 (D4 = 92,160, 3,091 bytes), supported on the orthogonal complement
of the rank-1 mod-3 extremal moment matrices, we prove the exact identity
(5)

γ4

=

1
3

with quantitative stability margin

1
80

on all 369 non-mod-3 admissible Q4 -orbits: every (Q4 , 5)-hitting set of density 1/3+ε has at
most 80ε + O(1/n) of its Q4 -subcubes outside the two mod-3 orbits. We further certify the
(8)
entire lower Q4 k-hitting hierarchy (3 ≤ k ≤ 7, up to the parity threshold γ4 = 1/2) and
both even-distance doubly-punctured 4-cubes via compact exact integer Cholesky certificates
(27,880 bytes total):
1
5,271,571
1
(3)
(4)
(5)
<
≤ γ4 ≤ γ4 ≤ γ4 = ,
4
20,480,000
3
1
43
165,741,439
1
(5)
(6)
(7)
(8)
γ4 = <
<
≤ γ4 ≤ γ4 ≤ γ4 = ,
3
100
384,000,000
2
(2)

γ4

≤

(2)

(3)

59,870,137
31
>
,
192,000,000
100
30,835,573
48
(7)
γ4 ≥
>
,
64,000,000
100
(4)

γ4

(5)

≥

(6)

establishing unconditional strict separations γ4 < γ4 and γ4 < γ4 , together with strict
4/5 separation for both even-distance doubly-punctured 4-cubes: πv (Q4 \ {0000, 1111}) ≤
79,798,843
6,212,457
39
4
3
78
4
102,400,000 < 50 < 5 and 4 ≤ πv (Q4 \ {0000, 0011}) ≤ 8,000,000 < 100 < 5 . Every certificate yields an explicit all-n finite-dimension envelope tabulated in full (for example,
359
53
exv (Qn , F≥12 (Q4 ))/2n ≤ 23 + 80(n−3)
+ 30(n−2)(n−3)
< 11/16 for all n ≥ 219), verified by
dual AST-audited zero-float pure-stdlib Python scripts (including verbatim exact Fraction
global-to-local SOS identity audits) and a zero-dependency Lean 4.31.0 formalization.

1

Introduction

Let Qn denote the n-dimensional hypercube graph on vertex set V (Qn ) = {0, 1}n . The
vertex-hitting problem for d-dimensional subcubes Qd ⊆ Qn —originating with Kostochka [8]

1


and Johnson–Entringer [7], and developed systematically by Alon–Krech–Szabó [1], Johnson–
Talbot [6], Baber [2], and Goldwasser et al. [5]—asks for the minimum asymptotic density of a
vertex subset T ⊆ V (Qn ) intersecting every Qd -subcube in at least k vertices.
Definition (k-hitting density of Qd -subcubes). For integers d ≥ 1 and 1 ≤ k ≤ 2d , a subset
T ⊆ V (Qn ) is a k-hitting set for Qd if |T ∩V (C)| ≥ k for every Qd -subcube C ⊆ Qn ; equivalently,
its complement S = V (Qn ) \ T satisfies |S ∩ V (C)| ≤ 2d − k for every C ∈ Qd (Qn ), i.e., S avoids
the family F>2d −k (Qd ) of all subsets of Qd of size > 2d −k. By subcube averaging, the minimum
density minT |T |/2n is non-decreasing in n, so the limit
(k)

γd

(k)

exists and satisfies k/2d ≤ γd

:= lim

n→∞

(k+1)

≤ γd

min

T ⊆V (Qn )
∀C∈Qd (Qn ), |T ∩V (C)|≥k

|T |
2n

.
(1)

(2)

In dimension 2, Kostochka [8] and Johnson–Entringer [7] determined γ2 = 1/3, while γ2 =
1/2 follows trivially from Q2 -averaging and parity. In dimension 3, Baber [2] used Razborov’s
(2)
(1)
(2)
flag algebras [9] to prove the exact value γ3 = 1/3 (strictly separating γ3 ≤ 1/4 < γ3 = 1/3),
(4)
while γ3 = 1/2 is immediate from Q3 -averaging (4/8 = 1/2). In dimension 4, companion Q5 (1)
lifted flag-algebra certificates established γ4 > 3/20 [3] and the strict 2-hitting separation
(1)
(2)
γ4 ≤ 1/5 < 21/100 < γ4 ≤ 1/4 [4]. In the upper half 9 ≤ k ≤ 16, the complement of a
(9)
(10)
mod-3 layer gives γ4 ≤ γ4 ≤ 2/3 (since each mod-3 layer hits every Q4 in at most 6 vertices,
(13)
(14)
(15)
(16)
leaving ≥ 10), whereas γ4 = γ4 = γ4 = γ4 = 1 follow immediately by a radius-1 double
count: if |S ∩ V (C)| ≤ 3 for every Q4 -subcube C, then every Hamming ball B1 (w) contains at
most 3 vertices of S (any 4 vertices in B1 (w) lie in a common Q4 ), yielding (n + 1)|S| ≤ 3 · 2n
(k)
and |S|/2n → 0. However, no non-trivial exact value of γ4 for k ∈ {1, . . . , 7} ∪ {9, . . . , 12} was
previously known, nor were strict separations established across the lower hierarchy 3 ≤ k ≤ 7
(8)
up to the parity threshold γ4 = 1/2.

1.1

Main Results
(5)

We settle γ4 = 1/3 exactly with a quantitative stability theorem, establish strict separations
(2)
(3)
(5)
(6)
across both modular thresholds (γ4 < γ4 and γ4 < γ4 ), certify sharp bounds for all
remaining steps k ∈ {3, 4, 6, 7}, and resolve the 4/5 separation for both even-distance doublypunctured 4-cubes.
(5)

Theorem 1.1 (Exact 5-hitting density γ4
density of 4-cubes in Qn is exactly
(5)

γ4 =

1
3

⇐⇒

= 1/3 and quantitative stability). The 5-hitting

lim

n→∞

exv (Qn , F≥12 (Q4 ))
2
= .
2n
3

Furthermore, for every n ≥ 4 and every (Q4 , 5)-hitting set T ⊆ V (Qn ), let δnon-mod3 (T ) be
the fraction of Q4 -subcubes C ∈ Q4 (Qn ) whose induced complement C \ T lies outside the two
mod-3 Hamming-weight orbits (orbits 386 and 388 of B4 , of sizes 11 and 10). Then we have
the explicit finite-n stability inequality
|T |
1
1
359
53
≥ +
δnon-mod3 (T ) −
−
.
n
2
3 80
80 (n − 3) 30 (n − 2)(n − 3)

(1)

In particular, δnon-mod3 (T ) ≤ 80 (|T |/2n − 1/3) + O(1/n), and minT |T |/2n > 5/16 (strictly
beating Q4 -averaging) for every finite dimension n ≥ 219 (sharp at n = 218).
2


(a) Lower Q4 k-Hitting Hierarchy (1 ≤ k ≤ 8)

Exact γ4
(stability

0.4

1/80)

0.3
0.2

Trivial Q4-averaging (k/16)
This work: certified LB on γ4(k) (3 ≤ k ≤ 7)
Prior companion LB (k = 1, 2)
Modular layer upper bound (1/5, 1/4, 1/3, 1/2)
Exact value (γ4(5) = 1/3 [this work], γ4(8) = 1/2)

0.1
k

=1

k

=2

k

=3

k

=4

k

=5

k

=6

k

=7

k

Certified upper bound on exv(Qn, )/2n

(5) = 1/3

-hitting density γ4(k)

Q4
Q4

0.5

k

(b) Explicit All-n Finite-Dimension Envelopes

0.90
0.85
0.80

n

4/5
n

= 408

= 395

0.75
0.70
0.65

=8

∖ {0000, 1111} (d = 4, < 4/5 for n ≥ 408)
∖ {0000, 0011} (d = 2, < 4/5 for n ≥ 395)

 ≥ 12(Q4) (γ4(5) = 1/3, < 11/16 for n ≥ 219)

n

= 219

11/16
2/3

102

103
Hypercube dimension n (log scale)

104

Figure 1: Summary of Theorems 1.1–1.3. (a) Lower Q4 k-hitting hierarchy (1 ≤ k ≤ 8), visually
distinguishing prior companion bounds (k = 1, 2 [3, 4], dashed) from this work (3 ≤ k ≤ 7,
(5)
(2)
(3)
(5)
solid), showing exact γ4 = 1/3 (stability 1/80), strict separations γ4 ≤ 1/4 < γ4 and γ4 =
(6)
1/3 < γ4 , trivial Q4 -averaging (k/16), and modular layer upper bounds (1/5, 1/4, 1/3, 1/2).
(b) Explicit all-n finite-dimension envelopes for F≥12 (Q4 ) (< 11/16 for n ≥ 219) and both evendistance doubly-punctured 4-cubes (< 4/5 for n ≥ 395 and n ≥ 408), with labeled reference
thresholds 4/5, 11/16, and 2/3.
Theorem 1.2 (Lower Q4 k-hitting hierarchy (3 ≤ k ≤ 7) and strict separations). The k-hitting
densities of Q4 -subcubes satisfy the exact rational bounds
1
5,271,571
1
(3)
<
= 0.257400927734375 ≤ γ4 ≤ ,
4
20,480,000
3
31
59,870,137
1
(4)
<
= 0.311823630208333 . . . ≤ γ4 ≤ ,
100
192,000,000
3
1
43
165,741,439
1
(5)
(6)
γ4 =
<
<
= 0.431618330729166 . . . ≤ γ4 ≤ ,
3
100
384,000,000
2
48
30,835,573
1
(7)
(8)
<
= 0.481805828125 ≤ γ4 ≤ γ4 = .
100
64,000,000
2
(2)

γ4

≤

(2)

(3)

(5)

(6)

In particular, both modular threshold jumps γ4 < γ4 and γ4 < γ4 are strictly separated unconditionally. Moreover, each bound admits an explicit all-n finite-dimension envelope
exv (Qn , F>16−k (Q4 ))/2n ≤ L + C1 /(n − 3) + C2 /((n − 2)(n − 3)) with exact rational constants
(C1 , C2 ) and sharp dimension crossovers tabulated in Tables 1–2.
(−2,d)

Theorem 1.3 (Even-distance doubly-punctured 4-cubes). Let Q4
:= Q4 \ {u, v} denote the
14-vertex induced subgraph obtained by deleting two vertices at Hamming distance d ∈ {1, 2, 3, 4}
in Q4 . For both even distances (d = 2 and the antipodal 4-dimensional C6 -analogue d = 4), the
vertex Turán density strictly separates below Kostochka’s 4/5 barrier:
2
79,798,843
39
4
(−2,4) 
≤ πv Q4
≤
= 0.779285576171875 <
<
≤ πv (Q4 ),
3
102,400,000
50
5
3
6,212,457
78
4
(−2,2) 
≤ πv Q4
≤
= 0.776557125 <
<
≤ πv (Q4 ).
4
8,000,000
100
5
Moreover, finite-n separation below 4/5 holds for all n ≥ 408 (d = 4, sharp at n = 407) and for
all n ≥ 395 (d = 2, sharp at n = 394).

3


2

Modular Layer Constructions and Parity Dichotomy
(k)

Proposition 2.1 (Modular layer upper bounds on γ4
For every n ≥ 4:
(5)

and doubly-punctured lower bounds).
(3)

(a) Mod-3 layers (γ4 ≤ 1/3): Every residue class
Ln,r = {x ∈ {0,1}n : |x|1 ≡
r (mod 3)}
4
4
4
4
4
(r ∈ {0, 1, 2}) intersects every Q4 -subcube in 0 + 3 = 5, 1 + 4 = 5, or 2 = 6 vertices
(3)

(3)

(all ≥ 5). By three-way pigeonhole, minr |Ln,r | ≤ 2n /3, proving γ4
(−2,4)
and πv (Q4
) ≥ 2/3.
(8)

(b) Mod-2 parity (γ4

(4)

≤ γ4

(5)

≤ γ4

= 1/2): Each parity class intersects every Q4 in exactly

≤ 1/3

4
4
0 + 2 +

(6)
(7)
(8)
4
4
4
≤ γ4 ≤ γ4 ≤ 1/2, while Q4 -averaging gives
4 = 1 + 3 = 8 vertices, proving γ4
(8)
γ4 ≥ 8/16 = 1/2.
(−2,2)

(4)

(c) Mod-4 distance-2 avoidance (πv (Q4
) ≥ 3/4): Each mod-4 layer Ln,r intersects
a Q4 -subcube of base weight w either in {0000, 1111} (exact count 2, Hamming distance
4 ̸= 2, when w ≡ r (mod 4)) or in 4, 6, 4 ≥ 4 vertices otherwise. Hence its complement
(4)
(−2,2)
V (Qn ) \ Ln,r induces no copy of Q4
(every Q4 -subcube has either ≤ 12 vertices or
(−2,2)
misses an antipodal pair), yielding πv (Q4
) ≥ 3/4 by four-way pigeonhole.
(−2,d)

Remark 2.2 (Even vs. odd deletion distance and unique Q4 -span rigidity). Every copy of Q4
(−2,d)
in Qn (d ∈ {2, 4}) spans a unique Q4 -subcube (so forbidding Q4
inside every Q4 -subcube of
(−2,d)
Qn is equivalent to forbidding Q4
globally in Qn ). For d = 2 (say missing {0000, 0011}), the
(−2,2)
antipodal vertex 1111 has all four neighbors in Q4
(fixing four coordinate directions) and
layer-by-layer common-neighbor rigidity in Qn uniquely determines all remaining vertices of the
Q4 -subcube. For d = 4 (missing {0000, 1111}), pick a weight-1 vertex a1 : its three weight-2
neighbors b12 , b13 , b14 determine three distinct coordinate directions i2 , i3 , i4 , and their pairwise
common weight-3 neighbors c2 , c3 , c4 fix all 7 vertices of a Q3 \ {v} in coordinates {i2 , i3 , i4 }.
Next, a second weight-1 vertex a2 adjacent to b12 cannot step along i2 (which would land on
a1 ) or along i3 , i4 (which would land on c4 , c3 ), so the edge b12 a2 forces the fourth coordinate
direction i1 ; the remaining weight-1, 2, 3 vertices are then uniquely fixed by common-neighbor
rigidity inside the Q4 spanned by {i1 , i2 , i3 , i4 }. Numerically, the Q4 -level SDP separates both
even-distance deletions (d = 2: 0.7764, d = 4: 0.7792) strictly below 4/5, whereas both odddistance deletions (d = 1, 3) plateau at 4/5.

3

(5)

Exact Zero-Gap Rational LDL⊤ Proof of γ4 = 1/3 and Stability

For any vertex subset S ⊆ V (Qn ) (n ≥ 4), let N4 (n) := n4 2n−4 be the number of Q4 -subcubes
in Qn . We use two Q4 -scale positive semidefinite flag-algebra blocks:


(t)

• Q02 ∈ Z6×6
⪰0 (t ∈ {0, 1}), rooted at a vertex v with unordered Q2 -flag index f (v, {a, b}) :=
(1S (v ⊕ ea ) + 1S (v ⊕ eb )) + 3 1S (v ⊕ ea ⊕ eb ) ∈ {0, . . . , 5};
(σ)

16×16
• Q23 ∈ Z⪰0
(σ ∈ {0, 1, 3, 6, 7, 15}, zero off these 6 canonical B2 -orbit representatives),
rooted at an oriented Q2 -subcube R = (r0 , r1 , r2 , r3 ) := (v0 , v0 ⊕ ea , v0 ⊕ eb , v0 ⊕ ea ⊕ eb )
P
with root bitmask S|R := 3i=0 1S (ri ) 2i ∈ {0, . . . , 15} and parallel Q2 -extension bitmask
P3
ec := i=0 1S (ri ⊕ ec ) 2i ∈ {0, . . . , 15} along coordinate c ∈
/ {a, b} (with 0-based standard
basis e0 , . . . , e15 ∈ Z16 ).

4


At integer denominator scale Dsc (Dsc = DY = 240 for Theorem 1.1; Dsc = S 2 = 16,000,000 for
Theorems 1.2–1.3), let D4 := 384Dsc . For each Q4 -subcube H, its exact integer local score is
f4 (H) := 24Dsc |S ∩ V (H)| + 4

X

X

(1 (v))

Q02S

[f (v, I), f (v, J)]

v∈V (H) (I,J) ord. disj.

+2

(S| )

Q23 R [ec1 , ec2 ],

X
R ori. Q2 ⊂H
{c1 ,c2 }=dir(H)\dir(R)

where the first quadratic sum ranges over all 6 ordered pairs (I, J) of disjoint 2-subsets of dir(H)
P
(t)
(96 terms in H, equivalently 8 {I,J} by symmetry of Q02 ), and the second ranges over all 192
pairs of an oriented Q2 -root R ⊂ H with its unordered pair {c1 , c2 } of complementary directions
P
(σ)
(equivalently c1 ̸=c2 by symmetry of Q23 ).

Globally on Qn , for each vertex v ∈ V (Qn ) let u02 (v) ∈ Z6≥0 count the n2 coordinate
pairs {a, b} realizing each Q2 -flag index at v, and for each oriented Q2 -subcube R ⊂ Qn let
u23 (R) ∈ Z16
/ dir(R) realizing each extension bitmask.
≥0 count the n − 2 parallel directions c ∈
Setting
Σ02 (S) :=

X
1
(1 (v))
u02 (v)⊤ Q02S u02 (v) ≥ 0,
96 N4 (n) Dsc v∈V (Q )

Σ23 (S) :=

1
(S| )
u23 (R)⊤ Q23 R u23 (R) ≥ 0,
384 N4 (n) Dsc R ori. Q ⊂Q

n

X

n

2

H∈Q4 (Qn ) f4 (H)),
(1)
(2)
single-coordinate overlaps R02 (S), and diagonal terms R02 (S) and R23 (S) yields the exact

and separating each quadratic expansion into its disjoint pairs (collected into

P

global-to-local sum-of-squares identity on Qn (n ≥ 4):

X
|S|
1
(1)
(2)
+
Σ
(S)
+
Σ
(S)
=
f4 (H) + R02 (S) + R23 (S) + R02 (S).
02
23
2n
N4 (n) D4 H∈Q (Q )

(2)

n

4

Counting non-disjoint incidences directly gives the exact all-n remainder bounds
R23 (S) ≤

dmax
23
,
48Dsc (n − 3)

(1)

R02 (S) ≤

ovmax
1
,
12Dsc (n − 3)

(2)

R02 (S) ≤

dmax
02
,
4Dsc (n − 2)(n − 3)

where the three constants are local subcube-orbit sums over all Q3 - and Q2 -orbits:
dmax
23 := max

K∈Q3

ovmax
:= max
1
K∈Q3

R ori. Q2 ⊂K

X

X

v∈V (K)

I,J⊂dir(K)
|I|=|J|=2, |I∩J|=1

dmax
02 := max 2
F ∈Q2

(S| )

Q23 R [eK\R , eK\R ],

X

X

(1 (v))

Q02S

(1 (v))

Q02S

[f (v, I), f (v, J)],

[f (v, dir(F )), f (v, dir(F ))],

v∈V (F )

summing over the |B3 | = 48 oriented Q2 -faces of K, the 48 single-coordinate overlap triples
(v, I, J) in K, and the |B2 | = 8 symmetries of F , respectively. Combining the O(1/(n − 3))
ovmax
dmax
dmax
1
02
23
+
and
C
:=
terms via C1 := 48D
2
12D
4Dsc produces the explicit all-n finite-dimension
sc
sc
envelope
|S|
C1
C2
≤ L+
+
for every n ≥ 4,
(3)
2n
n − 3 (n − 2)(n − 3)
where L := (maxH adm. f4 (H))/D4 (Table 2).
5


(5)

Table 1: Exact integer certificates for Theorems 1.1–1.3 (D4 = 92,160 for γ4 ; D4 =
6,144,000,000 for the remaining six).
Problem

3.1

Certified πv UB

Orbits

(5)
γ4 (EXACT)
(3)
γ4 (|Q4 | ≤ 13)
(4)
γ4 (|Q4 | ≤ 12)
(6)
γ4 (|Q4 | ≤ 10)
(7)
γ4 (|Q4 | ≤ 9)
(−2,4)
Q4
(antipodal)
(−2,2)
Q4
(dist. 2)

Certified γ LB Cert Size

371
2/3 (exact!)
1/3 (exact!)
396
15,208,429/20,480,000
5,271,571/20,480,000
390 132,129,863/192,000,000 59,870,137/192,000,000
344 218,258,561/384,000,000 165,741,439/384,000,000
294
33,164,427/64,000,000
30,835,573/64,000,000
399 79,798,843/102,400,000 22,601,157/102,400,000
399
6,212,457/8,000,000
1,787,543/8,000,000

Sharp Crossover

3,091 B < 11/16: n ≥ 219
4,170 B < 3/4: n ≥ 2140
3,225 B
< 3/4: n ≥ 321
4,717 B < 5/8: n ≥ 1108
4,192 B < 9/16: n ≥ 577
4,342 B
< 4/5: n ≥ 408
4,143 B
< 4/5: n ≥ 395

Orthogonal-Complement Projection onto the Mod-3 Extremal Nullspace
(5)

To prove γ4 = 1/3 with zero rounding loss (avoiding any floating-point gap above 2/3), observe
that on a mod-3 extremal set Sn,r = {x : |x|1 ̸≡ r (mod 3)}, every Q4 -subcube lies in one of
two B4 -orbits: orbit 386 (size 11, asymptotic frequency 2/3, and 2/3 + O(2−n ) on finite Qn ) or
orbit 388 (size 10, asymptotic frequency 1/3, and 1/3 + O(2−n ) on finite Qn ), giving limiting
1
10
2
average density 32 · 11
16 + 3 · 16 = 3 . Computing the combined extremal moment matrices
Mext := 2M [386] + M [388] reveals a striking algebraic collapse:
(σ)

(σ)

• M23,ext ≡ 0 identically for σ ∈ {0, 1, 3, 15} (so we set Q23 := 0 on those four types);
(0)

(1)

(6)

(7)

• The four remaining moment matrices M02,ext , M02,ext , M23,ext , and M23,ext each have exact
rank 1, spanned by the primitive integer vectors
(0)

w02 = (0, 0, 1, 1, 2, 0)⊤ ,

(1)

(6)

w23 = e9 + e14 ∈ Z16 .

w02 = (0, 0, 1, 0, 0, 1)⊤ ,

(7)

w23 = e11 + e13 ∈ Z16 ,
(0)

(1)

(6)

(7)

Let B02 , B02 ∈ Z5×6 and B23 , B23 ∈ Z15×16 be primitive integer bases for the orthogonal
(t)
(σ)
(t)
complements (w02 )⊥ and (w23 )⊥ . Parametrizing Q = B ⊤ Y B with reduced matrices Y02 ∈
(σ)
15×15
automatically enforces ⟨Q, Mext ⟩ = 0 identically. Maximizing the
Z5×5
≻0 and Y23 ∈ Z≻0
interior strict positive-definiteness margin together with the non-mod-3 orbit slack yields four
integer symmetric matrices at denominator DY = 240 (D4 = 92,160, stored in the 3,091-byte
file certs/cert_gamma4_5_exact.json) satisfying:
(0)

(1)

(6)

(7)

(1) All four reduced matrices Y02 , Y02 , Y23 , Y23 admit an exact rational LDL⊤ factorization
over Q with strictly positive diagonal pivots Dj > 0 (hence Q = B ⊤ Y B ⪰ 0 algebraically);
(2) f4 (386) = f4 (388) = 61,440 = 32 D4 identically (zero gap);
(3) Every one of the remaining 369 admissible Q4 -orbits (|S ∩ Q4 | ≤ 11) satisfies f4 (o) ≤
1
60,288 = 32 − 80
D4 .
1
Substituting f4 (H) ≤ 32 D4 − 80
D4 1H ∈{386,388}
into (2) and evaluating the exact residual maxima
/
max
max
max
(d23 = 10,992, ov1 = 10,176, d02 = 1,696, giving C1 = 359/80 and C2 = 53/30) yields (1)
and Theorem 1.1 immediately.

4

Dual Zero-Float Verification and Lean 4.31.0 Scope Audit

All seven compact certificates (27,880 bytes total; Table 1) are audited completely outside the
floating-point solver in three transparent layers:
6


Table 2: Exact all-n finite-dimension envelope constants (C1 , C2 ) in (3) and sharp crossover
thresholds (each threshold strictly beats either Q4 -averaging (16 − k)/16, the mod-4 barrier
3/4, or Kostochka’s 4/5 barrier).
Problem
(5)
γ4 (EXACT)
(3)
γ4
(4)
γ4
(6)
γ4
(7)
γ4
(−2,4)
Q4
(−2,2)
Q4

Exact C1

Exact C2

Target Sharp n0 (fails n0 − 1)

359/80
53/30
< 11/16 (Q4 -avg.)
7,906,709/500,000
6,032,001/8,000,000
< 3/4 (mod-4)
627,973,479/32,000,000
3,548,051/3,200,000 < 3/4 (mod-4/avg.)
200,010,841/3,200,000
5,331,481/320,000
< 5/8 (Q4 -avg.)
1,625,259,963/64,000,000
9,422,153/4,000,000
< 9/16 (Q4 -avg.)
6,696,609/800,000 32,399,807/32,000,000
< 4/5 (mod-5)
36,685,529/4,000,000
9,545,789/8,000,000
< 4/5 (mod-5)

n ≥ 219
n ≥ 2140
n ≥ 321
n ≥ 1108
n ≥ 577
n ≥ 408
n ≥ 395

Layer 1. Primary AST-audited zero-float Python verifier.
The script verify/verify_zero_float.py audits its own AST (forbidding float,
complex, /, and non-stdlib imports) and recursively checks that every numeric value
in all seven JSON certificates is an exact integer. From scratch, it enumerates all 402
B4 -orbits of Q4 , executes exact Fraction LDL⊤ strict positive-definiteness factorizations on all four reduced blocks of cert_gamma4_5_exact.json, confirms f4 (386) =
f4 (388) = 61,440 and maxo∈{386,388}
f4 (o) = 60,288 (stability margin 1/80), verifies
/
all six integer Cholesky certificates of Theorems 1.2–1.3, computes all sharp finite-n
residual constants and crossovers, and verifies modular layer witnesses across Q4 . . . Q7
(6/6 checks PASS in 0.56 s).
Layer 2. Independent cross-verifier and SOS identity audit.
In verify/, verify_cross_and_invariance.py checks Burnside orbit counts (Q2 :
6, Q3 : 22, Q4 : 402), evaluates both sides of the global-to-local SOS identity (2) in
exact Fraction arithmetic across all seven certificates on Q4 , Q5 , and asymmetric Q5
witnesses (obtaining LHS−RHS = 0 identically in every instance), verifies the stability
1
deficit ≥ 80
δnon-mod3 on a perturbed Q5 , and checks all strict hierarchy orderings (5/5
checks PASS in 0.32 s).
Layer 3. Zero-dependency Lean 4.31.0 formalization.
The module lean/KHitQ4/HierarchyAndEnvelopes.lean compiles under Lean 4.31.0
with zero external dependencies, no sorry or admit, no native_decide, and standard axioms only. It formally proves the binomial-weight layer counting inequalities
(mod3_hits_every_q4_at_least_five, mod2_hits_every_q4_exact_eight, and
mod4_dichotomy_antipodal_or_four) and modular pigeonhole bounds on N, both
PSD lemmas (dotInt_self_nonneg and weightedSqSum_nonneg), exact zero-gap
2/3 and 1/80 stability arithmetic, all ten exact rational reductions and strict hierarchy separations, and universal all-n monotonicity proving all seven sharp dimension
crossovers of Tables 1–2.
For transparency of scope: the 402-orbit B4 enumeration, exact Fraction LDL⊤ factorizations, orbit-by-orbit score evaluations, and concrete Q4 . . . Q7 hypercube incidence witnesses
execute in Layers 1 and 2 (two independently structured pure-stdlib zero-float Python verifiers),
while Layer 3 formally proves the binomial-weight layer counts, pigeonhole density bounds, PSD
sum-of-squares lemmas, rational reductions, and universal all-n envelope crossovers in Lean 4
(hypercube subcube incidence and the antipodal distance-4 geometry of Proposition 2.1(c) are
established in Section 2 and exhaustively checked on Q4 . . . Q7 in Layer 1).

7


5

Open Problems
(3)

(4)

(6)

(7)

(5)

Open Problem 5.1 (Exact values of γ4 , γ4 , γ4 , and γ4 ). Theorem 1.1 proves γ4 = 1/3
(4)
(7)
(4)
exactly, and Theorem 1.2 establishes γ4 ∈ [0.3118, 1/3] and γ4 ∈ [0.4818, 1/2]. Do γ4 = 1/3
(7)
and γ4 = 1/2 hold identically (perhaps certifiable via Q5 -lifted active-set flag algebras), or
does there exist a non-layer 4-hitting set of Q4 of density strictly below 1/3?
Open Problem 5.2 (Higher-dimensional exact mod-3 hitting constants). In general dimension d, a single mod-3 Hamming-weight layer hits every Qd -subcube in at least k3 (d) :=

P
(1)
minr∈Z3 j≡r (mod 3) dj vertices (k3 (2) = 1, k3 (3) = 2, k3 (4) = 5, k3 (5) = 10). Since γ2 = 1/3
(2)

(5)

(Kostochka), γ3 = 1/3 (Baber), and now γ4
for every d ≥ 5?

(k (d))

= 1/3 (Theorem 1.1), does γd 3

= 1/3 hold

Open Problem 5.3 (Antipodal vs. distance-2 doubly-punctured 4-cubes). Theorem 1.3 proves
(−2,4)
(−2,2)
(−2,4)
πv (Q4
) ≤ 0.7793 < 4/5 and 3/4 ≤ πv (Q4
) ≤ 0.7766 < 4/5. Does πv (Q4
) ≥ 3/4
(−2,4)
hold via a non-layer construction, or does antipodal deletion strictly satisfy πv (Q4
) < 3/4 ≤
(−2,2)
πv (Q4
)?
Reproducibility. All source code, all seven exact integer certificates, both AST-audited zerofloat verifiers, and the zero-dependency Lean 4.31.0 project are publicly archived under the MIT
license at:
https://github.com/lluiseriksson/hypercube-khitting-q4-hierarchy.

References
[1] Noga Alon, Anja Krech, and Tibor Szabó. Turán’s theorem in the hypercube. SIAM Journal
on Discrete Mathematics, 21(1):66–72, 2007.
[2] Rahil Baber. Turán densities of hypercubes. arXiv preprint arXiv:1201.3587, 2012.
[3] Lluis Eriksson. Breaking 3/20 for the 4-cube vertex-hitting density γ4 via an exact Q5
dichotomy. AIRR Preprint ARR-2026-4YJ1CWZ5XM9FFREP, 2026.
[4] Lluis Eriksson. Breaking the 4/5 barrier for punctured 4-cubes: exact rational flag(2)
algebra bounds on πv (Q4 \ v) and the 2-hitting constant γ4 . AIRR Preprint ARR-20264WZMPNYRE788QV34, 2026.
[5] John Goldwasser, Bernard Lidický, Ryan R. Martin, David Offner, John Talbot, and Michael
Young. Polychromatic colorings on the hypercube. Journal of Combinatorics, 9(4):631–657,
2018.
[6] J. Robert Johnson and John Talbot. Vertex Turán problems in the hypercube. Journal of
Combinatorial Theory, Series A, 117(4):454–465, 2010.
[7] K. A. Johnson and R. Entringer. Largest induced subgraphs of the n-cube that contain no
4-cycles. Journal of Combinatorial Theory, Series B, 46(3):346–355, 1989.
[8] E. A. Kostochka. Piercing the edges of the n-dimensional unit cube. Diskretnyı̆ Analiz,
28:55–64, 1976. In Russian.
[9] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.

8

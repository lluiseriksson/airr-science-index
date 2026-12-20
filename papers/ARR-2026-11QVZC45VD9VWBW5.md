# Exact Resolution of the 3-Cube Cherry Inducibility lambda(W_5) = 1/3 via a Zero-Gap Rational Q_5-Lifted Flag-Algebra Certificate

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-11QVZC45VD9VWBW5/](https://airr.science/papers/ARR-2026-11QVZC45VD9VWBW5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-11QVZC45VD9VWBW5/ARR-2026-11QVZC45VD9VWBW5-v1.pdf](https://airr.science/papers/ARR-2026-11QVZC45VD9VWBW5/ARR-2026-11QVZC45VD9VWBW5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-11QVZC45VD9VWBW5` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube inducibility, W_5 cherry, exact zero-gap flag algebra, Q_5 three-way partition, Sylvester LDL^T certificate, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.12/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202611qvzc45vd9vwbw5.v1](https://n2t.net/ark:/77985/a1arr202611qvzc45vd9vwbw5.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Resolution of the 3-Cube Cherry Inducibility lambda(W_5) = 1/3 via a Zero-Gap Rational Q_5-Lifted Flag-Algebra Certificate. AIRR.SCIENCE, ARR-2026-11QVZC45VD9VWBW5 (v1). https://airr.science/papers/ARR-2026-11QVZC45VD9VWBW5/

```bibtex
@article{arr_2026_11qvzc45vd9vwbw5,
  author  = {Lluis Eriksson},
  title   = {{Exact Resolution of the 3-Cube Cherry Inducibility lambda(W_5) = 1/3 via a Zero-Gap Rational Q_5-Lifted Flag-Algebra Certificate}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-11QVZC45VD9VWBW5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-11QVZC45VD9VWBW5/},
}
```

## Abstract

For a vertex subset H subset {0,1}^d, the hypercube inducibility lambda(H) is the maximum asymptotic fraction of d-dimensional subcubes of Q_n whose intersection with a coloring S subset {0,1}^n is isomorphic to H under the hyperoctahedral group B_d. Following Goldwasser and Hansen (J. Graph Theory, 2024) and the Q_4 flag-algebra classification of Bodnar and Pikhurko (arXiv:2503.03408, 2025), exactly three non-trivial 3-cube configurations remained unresolved: W_3 = {(0,0,0)}, W_4 = {(0,0,0),(1,0,0)}, and the induced cherry W_5 = {(0,0,0),(0,0,1),(0,1,0)}, where Bodnar and Pikhurko reached 1/3 + 6.4e-5 at Q_4 lift against the balanced two-part mod-3 lower bound lambda(W_5) >= 1/3. We prove the exact identity lambda(W_5) = 1/3 with zero asymptotic gap, reducing the unresolved 3-cube inducibility configurations from three to two. Our proof constructs a compact (41,717-byte) exact rational Q_5-lifted flag-algebra certificate over 38 active Q_4 orbits (1,358 masks) at common integer denominator D_Y = 27,753,076,800,000 (D_5 = 3,840 D_Y = 3 * 35,523,938,304,000,000), with 27 strictly positive definite reduced blocks certified by exact Fraction Sylvester LDL^T factorization (minimum pivot > 8.1e-6). Exhaustive zero-float integer evaluation across all 2^32 colorings of Q_5 via a three-way partition (119,552 Case-1 patterns, 2,570 Case-2b profiles, and Case-2a) verifies zero violations above 1/3, exactly 265 tight Case-1 patterns attaining F_5(H) = 1/3 identically (including all 55/55 Case-1 realizations of mu*), and a strict stability gap >= 1.995e-3 on all 119,287 remaining Case-1 patterns, Case 2a, and Case 2b. We derive the explicit all-n finite-dimension envelope ind(W_5, Q_n) <= 1/3 + 2.48296/(n-2) + 4.51851/(n-3) + 0.49493/(n-4) + 1.29834/((n-2)(n-3)) for all n >= 5, beating 1/3 + 6.4e-5 for all n >= 117,135, verified by dual AST-audited zero-float stdlib Python scripts (6/6 and 5/5 PASS including verbatim exact Fraction LHS - RHS = 0 SOS checks on Q_5 and Q_6) and a zero-dependency Lean 4.31.0 formalization of all certificate-level arithmetic inequalities, envelope monotonicity, sharp crossover n_0 = 117,135, and quantitative epsilon-N limit theorem.

## Full Text

AIRR.SCIENCE · ARR-2026-11QVZC45VD9VWBW5 v1 [Combinatorics] 6 Dec 2026

Exact Resolution of the 3-Cube Cherry Inducibility
λ(W5) = 1/3 via a Zero-Gap Rational Q5-Lifted
Flag-Algebra Certificate
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
For a vertex subset H ⊆ {0, 1} , the hypercube inducibility λ(H) is the maximum
asymptotic fraction of d-dimensional subcubes of Qn whose intersection with a coloring S ⊆
{0, 1}n is isomorphic to H under the hyperoctahedral group Bd . Following the classification
program of Goldwasser and Hansen (J. Graph Theory, 2024) and the Q4 flag-algebra
breakthroughs of Bodnár and Pikhurko (arXiv:2503.03408, 2025), exactly three non-trivial
3-cube configurations remained unresolved: W3 = {(0, 0, 0)}, W4 = {(0, 0, 0), (1, 0, 0)}, and
the induced cherry W5 = {(0, 0, 0), (0, 0, 1), (0, 1, 0)}, where Bodnár and Pikhurko reached
1/3 + 6.4 × 10−5 at Q4 lift against the balanced two-part mod-3 lower bound λ(W5 ) ≥ 1/3.
We prove the exact identity λ(W5 ) = 1/3 with zero asymptotic gap, reducing the list of
unresolved 3-cube inducibility configurations from three to two. Our proof constructs a single
compact (41,717-byte) exact rational Q5 -lifted flag-algebra certificate over a 38-orbit active
Q4 set (1,358 labeled Q4 masks) at common integer denominator DY = 27,753,076,800,000
(D5 = 3,840 DY = 3 × 35,523,938,304,000,000). Projecting onto the exact rational nullspace
of the ±1-shift extremal measure µ∗ together with its first-order tangent kernel yields integer
basis matrices Zb with entries in {−4, . . . , 4} (and {−1, 0, 1} across all 17 (3, 4) blocks) and
27 strictly positive definite blocks (10 at Q4 level and 17 at Q5 (3, 4) level, with the (1, 2)0
block identically zero), each certified by exact rational Sylvester LDL⊤ factorization with
minimum pivot > 8.1 × 10−6 . Exhaustive zero-float integer evaluation across all 232 colorings
of Q5 via a three-way partition (119,552 Case-1 patterns, 2,570 Case-2b profiles, and Case-2a)
verifies zero violations above 1/3, exactly 265 tight Case-1 patterns attaining F5 (H) = 1/3
identically (containing all 55/55 Case-1 realizations of µ∗ ), and a strict stability gap of at least
1.995 × 10−3 on all 119,287 remaining Case-1 patterns as well as on Case 2a (≥ 1.998 × 10−3 )
and Case 2b (≥ 1.879 × 10−2 ). Symbolically deriving the all-n SOS remainder yields the
4.51851
0.49493
1.29834
explicit finite-dimension bound ind(W5 , Qn ) ≤ 31 + 2.48296
n−2 + n−3 + n−4 + (n−2)(n−3) for
all n ≥ 5, beating Bodnár–Pikhurko’s 1/3 + 6.4 × 10−5 for all n ≥ 117,135. Dual AST-audited
pure-stdlib zero-float Python verifiers certify all 27 exact LDL⊤ factorizations, the exhaustive
232 partition, B4 -invariance, and verbatim exact Fraction LHS − RHS = 0 SOS identities on
Q5 and Q6 ; a zero-dependency Lean 4.31.0 module formally certifies the exact certificate-level
divisibility and stability inequalities, envelope monotonicity, sharp crossover n0 = 117,135,
and quantitative ε-N limit theorem envW5 (n) → 1/3 (it does not formalize the exhaustive
partition scan or the symbolic SOS identity).
d

1

Introduction

Let Qn denote the n-dimensional hypercube graph on vertex set {0, 1}n with edges joining binary
vectors of Hamming distance 1, and let Bd be the hyperoctahedral automorphism group of Qd

1


(|Bd | = 2d d!). For a fixed configuration H ⊆ {0, 1}d and any coloring S ⊆ {0, 1}n with n ≥ d, let
X


1
ind(H, S) :=
1 S∩C ∼
=Bd H ,
Nd (n) C∈C (Q )
d

!

Nd (n) := 2

n−d

n
,
d

n

where Cd (Qn ) is the family of all d-dimensional subcubes of Qn and S ∩ C ∼
=Bd H means that
some automorphism of Qd maps the induced pattern of S on C onto H. Setting ind(H, Qn ) :=
maxS⊆{0,1}n ind(H, S), averaging over (n − 1)-subcubes shows that ind(H, Qn ) is non-increasing
for n > d, so the hypercube inducibility constant
λ(H) := lim ind(H, Qn )
n→∞

exists. Notice that λ(H) = λ({0, 1}d \ H) by vertex complementation.
Goldwasser and Hansen [6] initiated the systematic determination of λ(H) for configurations
in Q3 and Q4 , complementing the closely related hypercube statistics program of Alon, Axenovich,
and Goldwasser [1] and earlier flag-algebra Turán bounds of Baber [2] and Balogh, Hu, Lidický,
and Liu [3]. In a recent landmark paper, Bodnár and Pikhurko [4] adapted Razborov’s flag-algebra
calculus [7] to hypercubes at Q4 lift and settled several open configurations, leaving exactly three
non-equivalent 3-cube configurations unresolved (up to B3 -isomorphism and complementation):
W3 := {(0, 0, 0)},

W4 := {(0, 0, 0), (1, 0, 0)},

W5 := {(0, 0, 0), (0, 0, 1), (0, 1, 0)}.

(For W3 , corresponding to the hypercube statistics constant λ(3, 1), a companion Q5 -lifted
study [5] recently lowered the upper bound from 0.6100426 to 0.5826430 < 59/100 against the
lower bound 1/2.)
The configuration
W5 is the induced 3-vertex path (“cherry” P3 ) in Q3 , whose B3 -orbit has

size 8 · 32 = 24. Its best-known lower bound λ(W5 ) ≥ 1/3 is attained by a balanced two-part
mod-3 product coloring µ∗ (Proposition 2.1). Using Q4 flag algebras, Bodnár and Pikhurko [4]
obtained an upper bound of ≈ 1/3 + 6.4 × 10−5 —tantalizingly close to 1/3, yet unable to close
the gap at Q4 lift, noting that closing it would likely require new ideas or higher-order machinery.
In this paper, we resolve λ(W5 ) completely and with zero asymptotic gap:
Theorem 1.1 (Exact Cherry Inducibility in Q3 ). For W5 = {(0, 0, 0), (0, 0, 1), (0, 1, 0)} ⊆ {0, 1}3 ,
1
λ(W5 ) = .
3
More precisely, for every integer n ≥ 5,
1
31,037
451,851
49,493
64,917
+
+
+
+
.
3 12,500 (n − 2) 100,000 (n − 3) 100,000 (n − 4) 50,000 (n − 2)(n − 3)
(1)
In particular, ind(W5 , Qn ) < 13 + 6.4 × 10−5 holds unconditionally for every n ≥ 117,135, and
9
ind(W5 , Qn ) < 13 + n−4
for every n ≥ 5.
ind(W5 , Qn ) ≤

The key obstacle to converting a numerical Q5 SDP bound near 1/3 into an exact zero-gap
rational proof is threefold: (i) Q5 has 232 ≈ 4.29 × 109 labeled colorings, prohibiting naive
full-Q5 enumeration; (ii) the extremal measure µ∗ induces a non-trivial exact rational nullspace
across all flag blocks (0, 2), (1, 2), (2, 3), and (3, 4) that must incorporate both +1 and −1
coordinate shifts in Z23 (reflecting whether a random vertex v ∈ {0, 1}n has bit vd = 0 or vd = 1);
and (iii) complementary slackness forces additional small-integer tangent kernel vectors (with
denominators ≤ 24) and 265 tight Q5 patterns whose linear system has exact rank only 27
in 1,333 reduced symmetric variables. Eliminating both nullspaces yields a strictly interior
feasible point at fixed λ = 1/3 with global non-tight slack +2.0 × 10−3 and minimum block
eigenvalue +2.0 × 10−4 ; inverting a single well-conditioned 27 × 27 exact integer pivot submatrix
(κ2 = 7.36 × 102 ) over Q in 0.11 s produces an exact, zero-gap rational certificate whose 27 blocks
are all strictly positive definite via exact Sylvester LDL⊤ factorization.
2


(b) Exact zero-gap certification & stability gap across 232 Q5's

Exact Q5 all-n envelope envW5(n) − 13
Bodnár–Pikhurko (2025) Q4 wall (6.4 × 10−5)
Sharp crossover n0 = 117,135

10−2

Lean 4 certified bound 9/(n − 4)

10−3

10−4

= 117,135
< + 6.4 × 10−5)

n0
( 13

10−5
103

104

105

Hypercube dimension n (log scale)

Exact threshold 1/3 = 0.333…

0.340

Exact certified maximum max F5(H)

Excess above exact limit 13 (log scale)

(a) All-n convergence ind(W5, Qn) → 13
0.335
0.330

−1.995
×10−3

−1.998
×10−3

0.325
0.320

−1.879 × 10−2

0.315
0.310
0.305

106

= 13 exact

Tight Case 1
(265 patterns;
55/55 of μ * )

Non-tight Case 1
(119,287 patterns)

Case 2a
( ≤ 1 active Q4)

Case 2b
(2,570 opposite
active pairs)

Figure 1: (a) Quantitative convergence of the certified exact all-n upper envelope envW5 (n) − 1/3
(solid navy) and the Lean 4 certified linear bound 9/(n − 4) (dash-dotted gray) compared against
the Bodnár–Pikhurko [4] Q4 wall (6.4 × 10−5 , dashed red), crossing sharply at n0 = 117,135.
(b) Exact certified maxima max F5 (H) across the exhaustive three-way Q5 partition: 265 tight
Case-1 patterns attain F5 (H) = 1/3 identically (containing all 55/55 Case-1 realizations of µ∗ ),
separated by a strict stability gap ≥ 1.995 × 10−3 from all 119,287 remaining Case-1 patterns,
Case 2a, and all 2,570 Case-2b profiles.

2

Extremal Construction µ∗ and Exact ±1-Shift Nullspace

Proposition 2.1 (Exact Finite-n Lower Bound). For every integer m ≥ 2, partition [2m] =
A1 ⊔ A2 with |A1 | = |A2 | = m and define
n

∗
S2m
:= x ∈ {0, 1}2m :

X

xi ̸≡ 2

(mod 3) and

i∈A1

Let pk (r) := 2−k

X

xj ̸≡ 2

o

(mod 3) .

j∈A2

k
j≡r (mod 3) j for k ≥ 0 and r ∈ Z3 . Then

P


2 m
∗
2 m
ind(W5 , S2m ) = 2m
3

pm−2 (0) + pm−2 (2) pm−1 (1) + pm−1 (2) ,


(2)

giving ind(W5 , S4∗ ) = 1/2, ind(W5 , S6∗ ) = 27/80, and ind(W5 , S8∗ ) = 9/28, and converging as
m → ∞ to 43 · 23 · 32 = 13 . Consequently λ(W5 ) ≥ 1/3.
Proof. A 3-dimensional subcube C ∈ C3 (Q2m ) chooses 3 free coordinates F ⊂ [2m] and fixes the
remaining 2m − 3 coordinates, whose sums mod 3 on A1 \ F and A2 \ F are denoted (a0 , b0 ) ∈ Z23 .
If |F ∩ A1 | = 3 (all 3 free axes in A1 ), then every vertex of C has the same second residue
∗ ∩ C| = 0, whereas if b ∈ {0, 1} then the weights along F take values
b0 ; if b0 = 2 then |S2m
0
∗ ∩ C| ∈ {5, 6} (5, 5, or 6 for a = 0, 1, 2 respectively)—never 3,
a0 + {0, 13 , 23 , 3}, yielding |S2m
0
so C never induces W5 . By symmetry, |F ∩ A2 | = 3 also gives
0 copies of W5 .
m
Suppose
|F
∩
A
|
=
2
and
|F
∩
A
|
=
1
(there
are
m
such
triples, and symmetrically
1
2
2
m
2 m with 1 in A1 and 2 in A2 ). Along the single A2 -axis, the second residue takes the pair
∗ ∩ C| is even
{b0 , b0 + 1} (mod 3): if b0 = 0, both parallel Q2 -facets of C have b ∈ {0, 1}, so |S2m
(4 or 6) and never 3. If b0 ∈ {1, 2}, exactly one of the two parallel Q2 -facets has b ∈ {0, 1} while
the other is all-0. On that active Q2 -facet, the first residue takes {a0 , a0 + 1, a0 + 1, a0 + 2}
(mod 3), which avoids 2 (mod 3) on exactly 3 vertices (necessarily forming an induced cherry
P3 = W5 in Q3 ) if and only if a0 ∈ {0, 2} (when a0 = 1, it gives 2 opposite vertices). Since the
fixed coordinates on A1 \ F and A2 \ F are independent uniform binary strings of lengths m − 2
3


and m − 1, the exact probability of hitting W5 conditional on |F ∩ A1 | = 2, |F ∩ A2 | = 1 is
(pm−2 (0) + pm−2 (2))(pm−1 (1) + pm−1 (2)), establishing (2).

k
Finally, letting ω = e2πi/3 , the discrete Fourier identity pk (r) = 13 1 + 2 Re(ω −r ( 1+ω
2 ) )
satisfies |pk (r) − 13 | ≤ 23 · 2−k (since |1 + ω| = 1), so pk (r) → 1/3 exponentially fast while
2(m
m
3m(m−1)
∗ ) → 3 · 2 · 2 = 1.
2)
= (2m−1)(2m−2)
→ 43 . Thus ind(W5 , S2m
2m
4 3 3
3
(3)
Remark 2.2 (The ±1-Shift Limiting Measure µ∗ ). As m → ∞, when a random d-subcube C is
anchored at a uniform vertex v ∈ {0, 1}2m with residue state (a0 , b0 ) ∈ Z23 and d random distinct
directions e1 , . . . , ed , flipping coordinate ek shifts its part sum by +1 (mod 3) if vek = 0 and by
−1 ≡ 2 (mod 3) if vek = 1, each with probability 1/2. Hence each axis independently carries
one of the four shifts
S := {(1, 0), (2, 0), (0, 1), (0, 2)} ⊂ Z23
uniformly at random (probability 1/4 each). Accounting for both signs ±1 is essential: restricting
to +1 shifts breaks positive semidefiniteness of the averaged (2, 3) flag-product matrices on
µ∗ , whereas with the true shift set S and full ordered (r0 , r1 ) symmetrization (r0 =
̸ r1 ), every
averaged moment matrix Eµ∗ [Mb ] is exact positive semidefinite and vanishes identically on the
(µ∗ )
exact rational orthogonal complement Zb
of the rooted flag vectors {ub (τ ; µ∗ )}. Under µ∗ ,
exactly 10 of the 402 B4 -orbits of Q4 carry positive probability, and exactly 55 of the 119,552
Case-1 Q5 patterns lie in suppQ5 (µ∗ ).

3

Symbolic Q5 -Lifted Flag-Algebra Identity and All-n Envelope

Let S ⊆ {0, 1}n be any vertex coloring for n ≥ 5, written as c : {0, 1}n → {0, 1}. Let O4
(|O4 | = 402) be the B4 -orbits of Q4 colorings, and let A ⊂ O4 be an active set of |A| = 38 orbits
(comprising 1,358 labeled Q4 masks, including all 10 orbits of suppQ4 (µ∗ )). Let R3 (|R3 | = 17)
denote the canonical B3 -orbit representatives of Q3 -facets appearing inside active Q4 -masks; for
each r ∈ R3 , let E(r) ⊆ {0, . . . , 255} be the set of active Q3 -extensions e such that the Q4 -mask
(r, e) belongs to A, with stabilizer Stab(r) = {g ∈ B3 : g · r = r}.
We combine three Q4 -level PSD block families and one Q5 -level (3, 4) PSD block family:
• Block (0, 2) (t ∈ {0, 1}): Rooted at a vertex v of color t, extending by a Q2 -face {a, b}
classified into 6 isomorphism types f (v; a, b) := (c(v ⊕ ea ) + c(v ⊕ eb )) + 3 c(v ⊕ ea ⊕ eb ) ∈
{0, . . . , 5}; PSD matrix Q02,t ∈ Q6×6
⪰0 .
• Block (1, 2) (e ∈ {0, 1, 2}): Rooted at an oriented edge (v, d0 ) with c(v) ≤ c(v ⊕ ed0 ) and
c(v) + c(v ⊕ ed0 ) = e, extending along d =
̸ d0 into 4 binary patterns f ∈ {0, 1, 2, 3}; PSD
4×4
matrix Q12,e ∈ Q⪰0 (in our certificate, Q12,0 ≡ 0).
• Block (2, 3) (σ ∈ Σ2 = {0, 1, 3, 6, 7, 15}): Rooted at an oriented Q2 -face (v; r0 , r1 ) with
r0 ̸= r1 whose ordered 4-bit pattern (c(v), c(v ⊕ er0 ), c(v ⊕ er1 ), c(v ⊕ er0 ⊕ er1 )) matches a
canonical representative σ ∈ Σ2 , extending along e ∈
/ {r0 , r1 } into 16 labeled 4-bit masks;
PSD matrix Q23,σ ∈ Q16×16
.
(Only
oriented
faces
whose
4-bit pattern equals a canonical
⪰0
σ ∈ Σ2 contribute, identically in both the global SOS and the local Q4 evaluator.)
• Block (3, 4) (r ∈ R3 ): Rooted at a Q3 -subcube R whose canonical B3 -representative
is r ∈ R3 , extending along e ∈
/ dir(R) into active extensions i ∈ E(r) (canonicalized
via the fixed g ∈ B3 mapping R 7→ r), with Stab(r)-averaged PSD matrix Qsym
34,r :=
| Stab(r)|−1

P

|E(r)|×|E(r)|
.
g∈Stab(r) g · Q34,r ∈ Q⪰0

4


For each Q4 mask H ∈ {0, 1}16 , define its B4 -invariant local Q4 score
f4 (H) := cW5 (H) +

X

1 X
Q02,c(v) [f1 , f2 ] + Q02,c(v) [f2 , f1 ]
96 v∈V (Q ) {{a,b},{c,d}}
4

X

1 X
+
Q12,c0 +c1 [f1 , f2 ] + Q12,c0 +c1 [f2 , f1 ]
384 (v,d ): {d ,d }⊂[4]\{d }
a

0

c0 ≤c1

+

0

b

X
1
384 r ,r ∈[4]

Q23,σ [fe0 , fe1 ] + Q23,σ [fe1 , fe0 ] ,

X


v∈V (Q4 ):
1
r0 ̸=r1 mask(v;r0 ,r1 )=σ∈Σ2

0

where {e0 , e1 } = [4] \ {r0 , r1 } and cW5 (H) ∈ 18 {0, . . . , 8} is the fraction of the 8 Q3 -facets of H
isomorphic to W5 . Because the (2, 3) sum ranges over all 12 ordered pairs r0 ̸= r1 (192 oriented
embeddings ×2 = 384 ordered terms), f4 (H) is strictly B4 -invariant and depends only on the
orbit [H] ∈ O4 .
For any Q5 coloring K ∈ {0, 1}32 , define its local Q5 score
F5 (K) :=


1 X
1 X
f4 (H) +
1act (R; K) Qsym
i1 (R, K), i2 (R, K) ,
34,canon(R)
10 H⊂K
40 R⊂K

where the first sum runs over the 10 Q4 -facets of K, the second runs over all 40 Q3 -subcubes
R ⊂ K, and 1act (R; K) indicates that both Q4 -facets of K containing R lie in the active set A
(contributing their canonicalized extension indices i1 , i2 ∈ E(canon(R))).
Proposition 3.1 (Symbolic Global-to-Local Q5 SOS Identity and All-n Envelope). Let d02 :=
maxt,i Q02,t [i, i], d12 := maxe,i Q12,e [i, i], d23 := maxσ,i Q23,σ [i, i], and d34 := maxr,i Qsym
34,r [i, i].
n
For every integer n ≥ 5 and every coloring S ⊆ {0, 1} ,
(1)

(2)

ind(W5 , S) + (G02 − E02 − E02 ) + (G12 − E12 )
X
1
F5 (K),
+ (G23 − E23 ) + (G34 − E34 ) =
N5 (n) K∈C (Q )

(3)

n

5

where G02 , G12 , G23 , G34 ≥ 0 are explicit sums of squares and the remainders satisfy
(1)

E02 ≤

4 d02
,
n−3

(2)

E02 ≤

2 d02
,
(n − 2)(n − 3)

E12 ≤

d12
,
n−2

E23 ≤

d23
,
n−3

E34 ≤

d34
.
n−4

Consequently, letting M5 := maxK∈{0,1}32 F5 (K), every n ≥ 5 satisfies
d12
4 d02 + d23
d34
2 d02
+
+
+
.
n−2
n−3
n − 4 (n − 2)(n − 3)

ind(W5 , Qn ) ≤ M5 +

(4)

Proof. First, uniform incidence gives N4 (n) = 2n−4 n4 , N5 (n) = 2n−5 n5 , and the exact doublecounting identities


96 N4 (n) = 2

n

n
2

!

n−2
,
2
!

384 N4 (n) = 2n n(n − 1)(n − 2)(n − 3),

10 N5 (n) = (n − 4) N4 (n),

80 N5 (n) = N3 (n)(n − 3)(n − 4).

Averaging cW5 over Q4 ’s and then over Q5 ’s gives ind(W5 , S) = N51(n)
For (0, 2), set
G02 :=


1 P
K∈C5 10
H⊂K cW5 (H).

P

X

⊤
X X
1
ef (v;a,b) Q02,c(v)
ef (v;c,d) ≥ 0.
96N4 (n) v∈{0,1}n {a,b}
{c,d}

5


Splitting ordered pairs ({a, b}, {c, d}) by intersection size k = |{a, b} ∩ {c, d}| ∈ {0, 1, 2}:
the disjoint (k = 0) pairs lie in unique Q4 -subcubes and match the (0, 2) contribution to

P
(1)
1
n n
H∈C4 f4 (H) identically; the k = 1 overlap sum E02 has 2 2 · 2(n − 2) terms, each
N4 (n)
(1)

d02
02
bounded by d02 via Cauchy–Schwarz for PSD Q02,t , giving E02 ≤ 2(n−2)
= 4d
n−3 ; and the
(n−2
2 )

(2)
(2)
d02
2d02
k = 2 diagonal sum E02 has 2n n2 terms, giving E02 ≤ n−2
= (n−2)(n−3)
.
( 2 )
For (1, 2), set

G12 :=

X 
X  X ⊤
1
ef ≥ 0.
e
Q
12,c0 +c1
f
2n n(n − 1)(n − 2) (v,d ): d̸=d
d̸=d
0

0

0

c0 ≤c1

Each off-diagonal triple ((v, d0 ), da , db ) spans a Q3 contained in (n − 3) Q4 -subcubes; since
2n n(n − 1)(n − 2)(n − 3) = 384N4 (n), the off-diagonal sum matches the (1, 2) contribution
P
to N41(n) H∈C4 f4 (H) identically. The diagonal (da = db ) sum has at most 2n n(n − 1) terms
d12
(strictly fewer when c0 ̸= c1 ), yielding E12 ≤ n−2
.
For (2, 3), set
⊤
X
X
X
1
G23 :=
ef Q23,σ
384N4 (n) σ∈Σ (v;r ,r ): e∈{r
/
,r }


2

0


0

1

1


X


ef

≥ 0.

e∈{r
/ 0 ,r1 }

mask=σ

Each off-diagonal ordered quadruple (r0 , r1 , e0 , e1 ) fixes a unique Q4 containing v, matching the
P
(2, 3) contribution to N41(n) H f4 (H) identically, while the diagonal (e0 = e1 ) sum has at most
d23
2n n(n − 1)(n − 2) terms, yielding E23 ≤ n−3
.
For (3, 4), set

1
G34 :=
80N5 (n)

 X

X

⊤

ei(R,e)

Qsym
34,canon(R)

 X


ei(R,e) ≥ 0.

e active

e active
R∈C3 :
canon(R)∈R3

Each off-diagonal ordered pair of distinct active extensions (e1 , e2 ) spans a unique Q5 -subcube
K ⊃ R and contributes twice by symmetry of Qsym
34 , matching the local (3, 4) average
X X
1
1act (R; K) Qsym
34,canon(R) [i1 , i2 ]
40 N5 (n) K∈C R⊂K
5

d34
identically. The diagonal (e1 = e2 ) sum has at most N3 (n)(n − 3) terms, yielding E34 ≤ n−4
.
Summing all five identities gives (3); dropping G02 + G12 + G23 + G34 ≥ 0 and applying
F5 (K) ≤ M5 yields (4).

3.1

Exhaustive Three-Way Q5 Partition Over All 232 Colorings

Any Q5 coloring K ∈ {0, 1}32 falls into at least one of three mutually exhaustive cases depending
on its 10 Q4 -facets (since any two non-opposite facets of Q5 are adjacent and intersect in a Q3 ):
1. Case 2a (≤ 1 active Q4 -facet): No Q3 -subcube of K has two active Q4 -extensions, so
the (3, 4) sum vanishes identically and F5 (K) ≤ M2a , where


M2a := max max f4 (H),

1
9
f4 (H) + 10
max f4 (H)
10 max
H∈A
H ∈A
/

H ∈A
/

6


.


2. Case 2b (exactly 2 active Q4 -facets, opposite in Q5 ): Up to B5 -symmetry, fix the
x4 = 0 facet F0 to the canonical representative of an orbit o ∈ A, let the opposite x4 = 1
facet F1 range over all 1,358 labeled active masks in A, and require all 8 side Q4 -facets
(formed by pairing corresponding Q3 -facets of F0 and F1 ) to lie outside A. Again the
1 P
(3, 4) sum vanishes, and F5 (K) ≤ M2b := max(F0 ,F1 ) 10
H⊂K f4 (H) over all 2,570 distinct
sorted 10-orbit profiles.
3. Case 1 (≥ 2 adjacent active Q4 -facets sharing a Q3 -subcube R): Up to B5 symmetry, place R at x3 = x4 = 0 with canonical B3 -representative r ∈ R3 ; its two
adjacent active facets (r, e1 ) and (r, e2 ) satisfy e1 , e2 ∈ E(r), enumerated up to Stab(r)equivalence with e1 ≤ e2 (explicitly including diagonal pairs e1 = e2 ), while the remaining
8 vertices (x3 = x4 = 1, byte c ∈ {0, . . . , 255}) range freely over all 256 possibilities. This
yields 119,552 = 467 × 256 explicit 32-bit masks covering every Case-1 coloring, with
M1 := maxK∈Case 1 F5 (K).
Hence M5 = max(M1 , M2b , M2a ) holds unconditionally across all 232 colorings of Q5 .

4

Exact Zero-Gap Rational Certificate and Verification

4.1

Nullspace Reduction and Exact 27 × 27 Rational Projection

Starting from the active set A of |A| = 38 tight Q4 -orbits (1,358 masks, 17 canonical Q3 -roots),
we first projected every (0, 2), (1, 2), (2, 3), and (3, 4) block onto the exact rational orthogonal
(µ∗ )
complement Zb
of the ±1-shift flag vectors of µ∗ . Cutting-plane SDP optimization at Q5
converged to UB − 1/3 = 1.097 × 10−8 with 265 tight Case-1 patterns separated by a spectral gap
> 10−4 from all other 119,287 Case-1 patterns. Inspecting the zero-eigenspaces of the projected
matrices revealed exact small-denominator rational tangent vectors (for instance, [−1, 0, 0, 1, 0, 0]
in (0, 2)1 , [−1, 1, 1, 1] killing (1, 2)0 identically, [−1, 1, 0, 0] in (1, 2)1 , and half/quarter-integer
(µ∗ )
vectors in (2, 3)6 , (2, 3)7 ). Intersecting Zb
with the exact rational orthogonal complements of
these tangent vectors produced integer basis matrices Zb with entries in {−4, . . . , 4} (and purely
in {−1, 0, 1} across all 17 (3, 4) blocks), reducing the 10 surviving Q4 blocks and 17 (3, 4) blocks
to 1,333 symmetric scalar variables.
Remarkably, the 265 linear equality constraints F5 (K) = 1/3 have exact rank only 27 over
those 1,333 variables. Solving the strictly interior cutting-plane SDP over the 27 independent
equalities with CLARABEL converged in 2 iterations (83.5 s on an 8-core AMD Ryzen 7
5800X server) to an optimal interior point with strict non-tight slack +2.000 × 10−3 across
all 119,287 non-tight Case-1 patterns, Case 2a, and Case 2b, and minimum reduced block
eigenvalue +2.000 × 10−4 (in QR coordinates; +8.77 × 10−6 in exact integer Zb coordinates).
Rounding the 1,333 entries to denominator S = 105 and applying exact rational correction
round ) via Gauss–Jordan inversion of a single well-conditioned 27 × 27
∆yB = A−1
B (beq − Aeq y
integer pivot submatrix AB (κ2 (AB ) = 736.0, 0.11 s) yielded an exact rational certificate with
common integer denominator
DY = 27,753,076,800,000,
D5 = 3,840 DY = 106,571,814,912,000,000 = 3 × 35,523,938,304,000,000.
The complete certificate (certs/cert_w5_exact_one_third.json) occupies 41,717 bytes.

4.2

Three-Layer Independent Verification and Honest Scope

To guarantee zero floating-point rounding risk and full reproducibility, the repository https:
//github.com/lluiseriksson/hypercube-w5-inducibility-exact (MIT license) ships three
independent verification layers run continuously in Ubuntu GitHub Actions CI:
7


Table 1: Summary of the exact zero-gap Q5 partition audit and finite-dimension envelope
constants certified at common denominator D5 = 3,840 DY = 106,571,814,912,000,000 (D5 /3 =
35,523,938,304,000,000).
Regime / Quantity
Tight Case 1 (F5 = 1/3)
Non-tight Case 1 (F5 < 1/3)
Case 2a (≤ 1 active Q4 )
Case 2b (opposite active pair)
Violations (F5 > 1/3)

Count

Exact Integer Value (×D5 )

Margin Below 1/3

265 (55/55 of µ∗ )
119,287
All other Q5 ’s
2,570 profiles
0

35,523,938,304,000,000
35,311,282,998,640,128
35,310,986,574,758,016
33,520,999,555,252,608
—

0 (exact equality)
> 1.9954 × 10−3
> 1.9981 × 10−3
> 1.8794 × 10−2
0 across 232 masks

Exact Diagonal Bounds & All-n Envelope Constants (n ≥ 5, denominators divide 105 ):
DY d02 = 18,016,464,866,256 (d02 = 64,917/105 )
DY d12 = 68,909,779,571,328 (d12 = 31,037/12,500)
DY d23 = 53,336,695,586,544 (d23 = 192,183/105 )
48 DY d34 = 659,319,854,429,952 (d34 = 49,493/105 )

Cn−2 = 31,037/12,500 = 2.48296
Cn−3 = 451,851/100,000 = 4.51851
Cn−4 = 49,493/100,000 = 0.49493
C(n−2)(n−3) = 64,917/50,000 = 1.29834

Table 2: Dimensions and exact integer basis bounds of all 27 strictly positive definite reduced
blocks (10 at Q4 level + 17 at Q5 (3, 4) level; block (1, 2)0 is identically 0), each verified
strictly positive definite via exact Fraction Sylvester LDL⊤ factorization (minimum exact pivot
> 8.1 × 10−6 ).
Block

Full

Red.

max |Z|

Block

Full

Red.

max |Z|

Block

Full

Red.

max |Z|

(0, 2)0
(0, 2)1
(1, 2)1
(1, 2)2
(2, 3)0
(2, 3)1
(2, 3)3
(2, 3)6
(2, 3)7

6
6
4
4
16
16
16
16
16

2
4
2
3
6
10
13
14
14

4
2
2
1
1
2
1
1
1

(2, 3)15
(3, 4)0
(3, 4)1
(3, 4)6
(3, 4)7
(3, 4)15
(3, 4)23
(3, 4)24
(3, 4)25

16
42
11
12
16
4
6
18
6

15
22
10
5
8
4
5
12
4

1
1
1
1
1
1
1
1
1

(3, 4)31
(3, 4)60
(3, 4)63
(3, 4)105
(3, 4)107
(3, 4)111
(3, 4)126
(3, 4)127
(3, 4)255

1
8
6
12
10
5
10
6
16

1
6
3
12
8
5
7
6
16

1
1
1
1
1
1
1
1
1

1. Primary AST-audited zero-float stdlib verifier (verify/verify_zero_float.py,
6/6 PASS): parses its own AST to ban all floating-point/complex literals, calls, and
scientific libraries; checks schema and D5 = 3 · target; certifies strict positive definiteness
of all 27/27 reduced matrices Yb via exact Fraction Sylvester LDL⊤ factorization (every
pivot > 8.1 × 10−6 ); evaluates f4 across all 402 Q4 -orbits and checks Case 2a and all 2,570
Case-2b profiles; exhaustively scans all 119,552 Case-1 masks in exact integer arithmetic
(0 violations, 265 exact equalities including all 55/55 Case-1 realizations of µ∗ , strict slack
> 1.995 × 10−3 on all 119,287 remaining masks); and extracts all exact diagonal bounds.
2. Independent cross-verifier and finite-n exact SOS check (verify/verify_cross_
and_invariance.py, 5/5 PASS): independently AST-audited zero-float; checks exact B4 invariance of f4 across all 402 orbits; evaluates both sides of Proposition 3.1 (3) directly
in exact Fraction arithmetic on four finite hypercubes (Q5 and Q6 under both µ∗ and
asymmetric colorings), verifying LHS − RHS = 0 verbatim (with RHS = 1/3 identically
on Q5 (µ∗ ) and Q6 (µ∗ )) and all five remainder inequalities; verifies (2) by brute force
on Q4 , Q6 , Q8 ; and confirms the exact reduced envelope constants in Table 1 and sharp
crossover n0 = 117,135.
3. Zero-dependency Lean 4.31.0 formalization (under lean/): compiles with zero warnings, zero sorry/admit/native_decide, and standard axioms only (propext, Quot.sound,
Classical.choice). It formally certifies exact divisibility D5 = 3 · target, all three strict
8


stability inequalities below 1/3 (Case 2a, Case 2b, and non-tight Case 1), the four reduced envelope constants in Table 1, strict one-step monotonicity of rem(n), the sharp
crossover at n0 = 117,135 (and non-crossing at 117,134), and the quantitative limit theorem ∀k ≥ 1, ∀n ≥ 9k + 5, rem(n) < 1/k (envW5_tendsto_one_third). As stated in the
Abstract, Lean certifies the arithmetic inequalities, monotone all-n envelope, and ε-N limit
theorem rather than re-running the 232 partition scan or the symbolic SOS derivation.

5

Conclusion and Remaining Open 3-Cube Inducibilities

Theorem 1.1 settles the exact inducibility λ(W5 ) = 1/3 with zero gap and a quantitative O(1/n)
convergence rate, leaving only two unresolved 3-cube configurations in the classification of
Goldwasser–Hansen [6] and Bodnár–Pikhurko [4]: the single vertex W3 = {(0, 0, 0)} (where
λ(3, 1) ∈ [1/2, 0.5826430] [5]) and the single edge W4 = {(0, 0, 0), (1, 0, 0)}.
Open Problem 5.1 (Stability and Uniqueness of µ∗ ). Does the strict Q5 -level stability gap
(≥ 1.995 × 10−3 outside the 265 tight patterns) yield a global structural stability theorem
showing that every sequence Sn ⊆ {0, 1}n with ind(W5 , Sn ) → 1/3 is asymptotically close in edit
distance to the balanced two-part mod-3 product construction µ∗ (or characterize all limiting
flag measures supported on the 265 tight Q5 patterns)?

References
[1] Noga Alon, Maria Axenovich, and John Goldwasser.
arXiv:2410.20498 [math.CO], 2024.

On hypercube statistics.

[2] Rahil Baber. Turán densities of hypercubes. arXiv:1201.3587 [math.CO], 2012.
[3] József Balogh, Ping Hu, Bernard Lidický, and Hong Liu. Upper bounds on the size of 4- and
6-cycle-free subgraphs of the hypercube. European Journal of Combinatorics, 35:75–85, 2014.
[4] Levente Bodnár and Oleg Pikhurko. Some exact values of the inducibility and statistics
constants for hypercubes. arXiv:2503.03408 [math.CO] (submitted March 2025; revised
October 2025), 2025.
[5] Lluis Eriksson. Breaking Baber’s 24/35 barrier for λ(2, 1) and all seven open hypercube
statistics bounds in dimensions ≤ 4 via exact Q5 -lifted flag algebras. AIRR.SCIENCE record
ARR-2026-3Q7A5NDYMH9SFR8D (v1), 2026.
[6] John Goldwasser and Ryan Hansen. Inducibility in the hypercube. Journal of Graph Theory,
105(4):501–522, 2024. arXiv:2209.04740 [math.CO].
[7] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.

9

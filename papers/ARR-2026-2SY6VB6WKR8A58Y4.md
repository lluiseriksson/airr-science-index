# Breaking Baber's 32/105 Barrier for Single-Edge 3-Cube Inducibility lambda(W_4) via Exact Q_5-Lifted Flag Algebras and a Universal Free-Coordinate Transfer Law

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2SY6VB6WKR8A58Y4/](https://airr.science/papers/ARR-2026-2SY6VB6WKR8A58Y4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2SY6VB6WKR8A58Y4/ARR-2026-2SY6VB6WKR8A58Y4-v1.pdf](https://airr.science/papers/ARR-2026-2SY6VB6WKR8A58Y4/ARR-2026-2SY6VB6WKR8A58Y4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2SY6VB6WKR8A58Y4` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube inducibility, single-edge 3-cube W_4, Q_5-lifted flag algebras, Sylvester LDL^T certificate, free-coordinate transfer law, Hamming[3,1,3] blow-up, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.55/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262sy6vb6wkr8a58y4.v1](https://n2t.net/ark:/77985/a1arr20262sy6vb6wkr8a58y4.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking Baber's 32/105 Barrier for Single-Edge 3-Cube Inducibility lambda(W_4) via Exact Q_5-Lifted Flag Algebras and a Universal Free-Coordinate Transfer Law. AIRR.SCIENCE, ARR-2026-2SY6VB6WKR8A58Y4 (v1). https://airr.science/papers/ARR-2026-2SY6VB6WKR8A58Y4/

```bibtex
@article{arr_2026_2sy6vb6wkr8a58y4,
  author  = {Lluis Eriksson},
  title   = {{Breaking Baber's 32/105 Barrier for Single-Edge 3-Cube Inducibility lambda(W_4) via Exact Q_5-Lifted Flag Algebras and a Universal Free-Coordinate Transfer Law}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2SY6VB6WKR8A58Y4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2SY6VB6WKR8A58Y4/},
}
```

## Abstract

For a configuration H subset {0,1}^d, the hypercube inducibility lambda(H) is the maximum asymptotic fraction of d-subcubes of Q_n whose intersection with a vertex coloring S subset {0,1}^n is isomorphic to H under the hyperoctahedral group B_d. Among the 14 non-equivalent configurations in the 3-cube Q_3 (up to B_3-symmetry and complementation), recent work resolved lambda(W_5) = 1/3 exactly and broke the Q_4 flag-algebra wall for W_3 = {(0,0,0)}, leaving the single edge W_4:= {(0,0,0),(0,0,1)} as the last configuration in Q_3 whose Q_4 flag-algebra upper bound 32/105 ~ 0.3047619 (Baber 2013; Goldwasser-Hansen 2024; Bodnar-Pikhurko 2025) against the lower bound 8/27 ~ 0.2962963 remained completely unbroken. We break this 32/105 barrier unconditionally and prove the exact rational upper bound lambda(W_4) <= 301,941/1,000,000 = 0.301941 < 32/105, closing 33.32% (a full third) of the open interval [8/27, 32/105], together with an explicit finite-dimension O(1/n) envelope strictly beating 32/105 for every n >= 4,451 and satisfying rho(W_4, n) < 0.301941 + 14/(n-4) for all n >= 5. Our proof constructs a compact (70,035-byte) exact integer Q_5-lifted flag-algebra certificate over 48 active Q_4 orbits (2,448 masks) at denominator D_Y = 10^6 (D_5 = 3.84 x 10^9), with all 30 symmetric blocks certified strictly positive definite via exact Fraction Sylvester LDL^T factorization (minimum pivot 10^-6) and exhaustively verified across all 2^32 colorings of Q_5 via a B_5-invariant three-way partition (305,664 Case-1 patterns, 3,770 Case-2b profiles, and Case 2a). On the structural side, we prove a Universal Free-Coordinate Tensor Transfer Law lambda(H x {0,1}^r) >= C(d+r, d) (d^d r^r / (d+r)^{d+r}) lambda(H) (with exact finite-n equality for independent-set base colorings), which specializes to lambda(W_4) >= (4/9) lambda(2,1) and explains both 8/27 = (4/9)(2/3) and Baber's 32/105 = (4/9)(24/35). Transferring the two known non-isomorphic 2/3 constructions for lambda(2,1) yields two non-isomorphic extremal families for W_4, and we prove that the binary linear code blow-up Hamming[3,1,3] x free strictly dominates Goldwasser-Hansen's Z_3-layering construction at every finite dimension n = 9k >= 9. The universal transfer law, the exact iff characterization and strict finite-n dominance of Hamming[3,1,3] x free, and all certificate envelope and crossover inequalities are formalized in zero-dependency constructive Lean 4.31.0 (15 audited theorems, 0 warnings, 0 sorry, 0 Classical.choice), backed by dual AST-audited zero-float stdlib Python verifiers checking all 30 LDL^T factorizations, the exhaustive 2^32 partition, and verbatim exact Fraction global-to-local SOS identities on Q_5 and Q_6.

## Full Text

AIRR.SCIENCE · ARR-2026-2SY6VB6WKR8A58Y4 v1 [Combinatorics] 6 Dec 2026

Breaking Baber’s 32/105 Barrier for Single-Edge
3-Cube Inducibility λ(W4) via Exact Q5-Lifted Flag
Algebras and a Universal Free-Coordinate Transfer
Law
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
For a configuration H ⊆ {0, 1}d , the hypercube inducibility λ(H) is the maximum
asymptotic fraction of d-subcubes of Qn whose intersection with a vertex coloring S ⊆ {0, 1}n
is isomorphic to H under the hyperoctahedral group Bd . Among the 14 non-equivalent
configurations in the 3-cube Q3 (up to B3 -symmetry and complementation), recent work
resolved λ(W5 ) = 1/3 exactly and broke the Q4 flag-algebra wall for W3 = {(0, 0, 0)},
leaving the single edge W4 := {(0, 0, 0), (0, 0, 1)} as the last configuration in Q3 whose
Q4 flag-algebra upper bound 32/105 ≈ 0.3047619 (Baber 2013; Goldwasser–Hansen 2024;
Bodnár–Pikhurko 2025) against the lower bound 8/27 ≈ 0.2962963 remained completely
unbroken.
We break this 32/105 barrier unconditionally and prove the exact rational upper bound
λ(W4 ) ≤

301,941
32
= 0.301941 <
,
1,000,000
105

closing 33.32% (a full third) of the open interval [8/27, 32/105], together with an explicit
finite-dimension O(1/n) envelope strictly beating 32/105 for every n ≥ 4,451 and satisfying
ρ(W4 , n) < 0.301941 + 14/(n − 4) for all n ≥ 5. Our proof constructs a compact (70,035-byte)
exact integer Q5 -lifted flag-algebra certificate over 48 active Q4 orbits (2,448 masks) at
denominator DY = 106 (D5 = 3.84 × 109 ), with all 30 symmetric blocks certified strictly
positive definite via exact Fraction Sylvester LDL⊤ factorization (minimum pivot 10−6 )
and exhaustively verified across all 232 colorings of Q5 via a B5 -invariant three-way partition
(305,664 Case-1 patterns, 3,770 Case-2b profiles, and Case 2a). On the structural side, we
 dd rr
prove a Universal Free-Coordinate Tensor Transfer Law λ(H × {0, 1}r ) ≥ d+r
λ(H)
d
(d+r)d+r
(with exact finite-n equality for independent-set base colorings), which specializes to λ(W4 ) ≥
4
4
4
2
24
9 λ(2, 1) and explains both 8/27 = 9 · 3 and Baber’s 32/105 = 9 · 35 . Transferring the
two known non-isomorphic 2/3 constructions for λ(2, 1) yields two non-isomorphic extremal
families for W4 , and we prove that the binary linear code blow-up Hamming[3, 1, 3] × free
strictly dominates Goldwasser–Hansen’s Z3 -layering construction at every finite dimension
n = 9k ≥ 9. The universal transfer law, the exact iff characterization and strict finite-n
dominance of Hamming[3, 1, 3]×free, and all certificate envelope and crossover inequalities are
formalized in zero-dependency constructive Lean 4.31.0 (15 audited theorems, 0 warnings, 0
sorry, 0 Classical.choice), backed by dual AST-audited zero-float stdlib Python verifiers
checking all 30 LDL⊤ factorizations, the exhaustive 232 partition, and verbatim exact
Fraction global-to-local SOS identities on Q5 and Q6 .

1


1

Introduction and Main Results

Let Qn be the n-dimensional hypercube graph on {0, 1}n . A d-subcube of Qn is obtained by fixing
n − d coordinates and
allowing the remaining d coordinates (the flip bits) to vary over {0, 1}d ;
n n−d
there are Nd (n) := d 2
distinct d-subcubes in Qn . For a target configuration H ⊆ {0, 1}d and
a host coloring S ⊆ {0, 1}n , a d-subcube C ⊆ {0, 1}n induces a copy of H in S if there exists an
automorphism φ ∈ Bd of Qd mapping C ∩S onto H. Write Λ(H, S) for the number of d-subcubes
inducing H in S, ρ(H, S) := Λ(H, S)/Nd (n) for its density, ρ(H, n) := maxS⊆{0,1}n ρ(H, S), and
λ(H) := lim ρ(H, n),
n→∞

where the limit exists by monotonicity via averaging over (n − 1)-subcubes [8].
Motivated by Pippenger and Golumbic’s graph inducibility problem [9], Goldwasser and
Hansen [7, 8] initiated the systematic classification of λ(H), and Baber [2] and Bodnár and
Pikhurko [3] applied Razborov’s flag-algebra method [10] at lift order Q4 to settle five further
3-cube constants (W7 , W8 , W9 , W10 , W12 ). Up to B3 -symmetry and complementation (H 7→
{0, 1}3 \ H), there are exactly 14 configurations W1 , . . . , W14 in Q3 . Following [3], exactly three
non-trivial configurations in Q3 remained open: the single vertex W3 := {(0, 0, 0)} (equivalently
the hypercube statistic (3, 1) of [1]), the single edge W4 := {(0, 0, 0), (0, 0, 1)}, and the induced
cherry W5 := {(0, 0, 0), (0, 0, 1), (0, 1, 0)}. Recent Q5 -lifted rational flag-algebra certificates broke
the Q4 wall for W3 = (3, 1) [4] and settled λ(W5 ) = 1/3 with zero asymptotic gap [6] (while a
separate join-graph local injection resolved Goldwasser–Hansen’s two-parity Conjecture 9.4 [5]).
This left the single edge W4 = {(0, 0, 0), (0, 0, 1)} as the sole remaining configuration in Q3
whose Q4 flag-algebra upper bound
32
8
≈ 0.2962963 ≤ λ(W4 ) ≤
≈ 0.3047619
27
105
(lower bound by Goldwasser and Hansen [8, Section 7, Table 2];1 Q4 upper bound 32/105 ≈
0.304762 by Baber 2013, reported in [8, Table 2]) had never been improved. Our first main
result breaks this 32/105 wall unconditionally and provides an explicit finite-n envelope.
Theorem 1.1 (Exact Rational Q5 -Lifted Upper Bound and All-n Envelope for W4 ). For the
single-edge 3-cube configuration W4 = {(0, 0, 0), (0, 0, 1)}, every hypercube dimension n ≥ 5
satisfies
301,941
527
9,847,823
ρ(W4 , n) ≤
+
+
1,000,000
1,000,000 (n − 2)
1,000,000 (n − 3)
(1)
674,237
553,947
+
.
+
250,000 (n − 4)
500,000 (n − 2)(n − 3)
In particular:
301,941
14
1. ρ(W4 , n) < 1,000,000
+ n−4
for every n ≥ 5;
32
2. ρ(W4 , n) < 105
strictly for every n ≥ 4,451 (sharp crossover: E(4450) > 32/105 >
E(4451));

3. letting n → ∞ gives the exact rational asymptotic bound
λ(W4 ) ≤

301,941
32
= 0.301941 <
,
1,000,000
105

59,239
improving Baber’s 32/105 barrier by 21,000,000
≈ 0.0028209 and closing 33.32% of the open
gap [8/27, 32/105].
1

We note that Bodnár and Pikhurko [3, p. 3] inadvertently printed λ(W4 ) ≥ 4/9 when quoting [8]; the actual
lower bound in [8, Section 7, Table 2] is 8/27, whereas 4/9 is the exact value of λ(W6 ) = λ(W13 ).

2


Structurally, W4 = {(0, 0)} × {0, 1} is the 1-coordinate cylinder over the single-vertex 2-cube
configuration H0 := {(0, 0)} ⊆ {0, 1}2 , whose inducibility is the famous hypercube statistic
λ(2, 1) ∈ [2/3, 0.67763544] [1, 3, 4]. Our second theorem formalizes this cylinder phenomenon in
full generality.
Theorem 1.2 (Universal Free-Coordinate Tensor Transfer Law). Let d, r ≥ 1 be integers, let
H ⊆ {0, 1}d be any configuration, and let H × {0, 1}r ⊆ {0, 1}d+r denote its r-free-coordinate
cylinder. For every n ≥ d + r, every split n = m + k with m ≥ d and k ≥ r, and every base
coloring SA ⊆ {0, 1}m , the lifted coloring S := SA × {0, 1}k ⊆ {0, 1}n satisfies
ρ(H × {0, 1} , S) ≥
r

m k 
d r
ρ(H, SA ),
m+k
d+r

(2)

d
and taking m = ⌊ d+r
n⌋ and n → ∞ yields the universal asymptotic transfer law

d+r
d

λ(H × {0, 1} ) ≥
r

!

dd rr
λ(H).
(d + r)d+r

(3)

Moreover, if H has no dummy coordinate (no coordinate j ∈ [d] such that H is invariant under
flipping bit j) and SA ⊆ {0, 1}m is an independent set in Qm (containing no monochromatic
edge), then (2) holds with exact equality for every m, k when H = {(0, . . . , 0)} (or whenever no
(d + s)-subcube of SA with s ≥ 1 has s dummy coordinates).
For H0 = {(0, 0)} ⊂ Q2 (d = 2, r = 1), Theorem 1.2 gives
λ(W4 ) ≥

3 22 ·11
4
2 33 = 9 , hence

4
λ(2, 1).
9

8
This single factor 4/9 explains both the known lower bound 49 · 23 = 27
and the striking coincidence
32
4 24
that Baber’s Q4 flag-algebra upper bound 105 equals 9 · 35 (where 24/35 was Baber’s Q4 wall
for λ(2, 1)).
Bodnár and Pikhurko [3, Section 5] noted that λ(2, 1) ≥ 2/3 is achieved by two structurally
distinct families: the non-linear mod-3 layering {x : |x| ≡ 0 (mod 3)} and the uniform blow-up
of the binary linear Hamming code Hamming[3, 1, 3] = {(0, 0, 0), (1, 1, 1)}. Transferring both
via Theorem 1.2 yields two non-isomorphic families attaining λ(W4 ) ≥ 8/27, and our third
theorem proves that the linear-code family strictly dominates Goldwasser–Hansen’s Z3 -layering
construction at every finite dimension n = 9k.

Theorem 1.3 (Dual Non-Isomorphic 8/27 Families and Strict Finite-n Dominance). Partition
[n] into A ⊔ B with |A| = m, |B| = n − m, and further partition A = B1 ⊔ B2 ⊔ B3 with |Bj | = nj
(n1 + n2 + n3 = m, n4 := n − m). Define:
(1)

• Family A (Z3 -layering × free, Goldwasser–Hansen [8]): Sm,n−m := {x ∈ {0, 1}n :
P
j∈A xj ≡ 0 (mod 3)};
(2)

• Family B (Hamming[3, 1, 3]×free): Sn1 ,n2 ,n3 ,n4 := {x ∈ {0, 1}n : π1 (x) = π2 (x) = π3 (x)},
P
where πt (x) := j∈Bt xj mod 2.
Then:
1. For every n ≥ 3 and every 4-part partition (n1 , n2 , n3 , n4 ), a 3-subcube with flip axes
{a, b, c} induces W4 in S (2) if and only if exactly one axis lies in B4 and the other two lie
in two distinct parity blocks among B1 , B2 , B3 . Consequently,
Λ(W4 , Sn(2)
) = 2n−3 (n1 n2 + n1 n3 + n2 n3 ) n4 ,
1 ,n2 ,n3 ,n4
ρ(W4 , Sn(2)
) =
1 ,n2 ,n3 ,n4

(n1 n2 + n1 n3 + n2 n3 ) n4
n
3

3

.

(4)


Table 1: Complete post-2026 classification of all 14 hypercube inducibility constants in Q3 (up
to B3 -symmetry and complementation, notation of Goldwasser–Hansen [8, Table 2]). Every
configuration is now either solved exactly (12/14) or strictly broken beyond its Q4 flag-algebra
wall (2/14).
Config.

Representative in {0, 1}3 Known bounds / exact value

Status & source

W1
W2
W3
W4
W5
W6 , W13
W7
W8
W9
W10
W11
W12
W14

∅
{000, 110} = E(3, 1)
{000} = (3, 1)
{000, 001} (edge)
{000, 001, 010}
H(3, 1), H(3, 2)
{000, 111}
{001, 010, 100}
{000, 001, 010, 111}
{000, 001, 111}
Induced P4
{000, 001, 010, 100}
Even-weight vertices

Exact (trivial) [8]
Exact [8, 5]
Open; Q4 broken [4]
Open; Q4 broken (Thm. 1.1)
Exact zero-gap [6]
Exact [8]
Exact [2, 3]
Exact [2, 3]
Exact [2, 3]
Exact [2, 3]
Exact [7]
Exact [2, 3]
Exact (trivial) [8]

λ=1
λ = 3/4
1/2 ≤ λ ≤ 0.594452 (Q4 : 0.602533)
8/27 ≤ λ ≤ 301,941/106 (Q4 : 32/105)
λ = 1/3 (Q4 : 1/3 + 6.4 × 10−5 )
λ = 4/9
λ = 1/3
λ = 2/3
λ = 4/9
λ = 5/12
λ = 3/8
λ = 1/2
λ=1

2. At every balanced dimension n = 9k (k ≥ 1, n1 = n2 = n3 = 2k, n4 = 3k, m = 6k),
6k(6k − 1)
2
8
=
−
(9k − 1)(9k − 2) 3 3 · 26k
8
24k 2
(2)
>
,
ρ(W4 , S2k,2k,2k,3k ) =
(9k − 1)(9k − 2)
27


(1)
ρ(W4 , S6k,3k )


<

24k 2 − 4k
,
(9k − 1)(9k − 2)

(5)
(6)

so Family B strictly exceeds 8/27 from above and strictly dominates Family A at every
4k
4
n = 9k ≥ 9 by more than (9k−1)(9k−2)
= 81k
+ O(k −2 ), while both converge to 8/27 as
k → ∞.
Together with [7, 8, 3, 4, 6], Theorem 1.1 completes the Q5 -lifted program across all 14
configurations in Q3 (Table 1): 12 constants are now known exactly, and both remaining open
constants (W3 and W4 ) have been strictly pushed past their Q4 flag-algebra barriers.

2

Proofs of the Transfer Law and Dual Extremal Families

Proof of Theorem 1.2. Write [n] = A ⊔ B with |A| = m, |B| = k, and consider the lifted coloring
S = SA × {0, 1}k . Call a (d + r)-subcube C ⊆ Qn with flip-bit set F ⊆ [n] (|F | = d + r) split if
|F ∩ A| = d and |F ∩ B| = r. Each split (d + r)-subcube decomposes uniquely as a Cartesian
product C = CA × CB where CA is a d-subcube of Qm and CB is an r-subcube of Qk . Because
membership in S depends only on the coordinates in A, we have C ∩ S = (CA ∩ SA ) × CB . Thus
if φ ∈ Bd maps CA ∩ SA onto H, then the lifted
automorphism φ × idr ∈ Bd+r maps C ∩ S onto

H × {0, 1}r . Summing over all Nr (k) = kr 2k−r choices of CB yields
!

k k−r
Λ(H × {0, 1}r , S) ≥ Λ(H, SA )
2 .
r
m+k−d−r cancels 2m+k−d−r identically and gives (2). Choosing
Dividing by Nd+r (m+k) = m+k
d+r 2
 k
n 
d+r d d r r
d
m = ⌊ d+r
n⌋ and k = n − m and letting n → ∞ gives m
d r / d+r →
d ( d+r ) ( d+r ) ,
proving (3).
For the exact-equality clause when H = {(0, . . . , 0)} and SA is an independent set in Qm :
suppose a (d + r)-subcube C with flip set F induces H × {0, 1}r in S = SA × {0, 1}k . Then C ∩ S


4


is a copy of Qr (size 2r , with r dummy coordinates and d active coordinates). Every coordinate
in F ∩ B is automatically dummy in C ∩ S, so |F ∩ B| ≤ r. Conversely, if |F ∩ B| < r, then at
least one coordinate j ∈ F ∩ A would have to be dummy in C ∩ S; since C ∩ S =
̸ ∅, picking any
x ∈ C ∩ S yields x ⊕ ej ∈ C ∩ S, so (x|A , (x|A ) ⊕ ej ) would form a monochromatic edge in SA ,
contradicting independence of SA . Hence |F ∩ B| = r and |F ∩ A| = d, so only split subcubes
contribute and (2) is an exact equality.
Proof of Theorem 1.3. (1) Exact characterization of Family B. Fix any partition A = B1 ⊔B2 ⊔B3 ,
B4 = [n] \ A, any base vertex v ∈ {0, 1}n , and any three distinct flip axes a, b, c ∈ [n].
Let p(x) := (π1 (x), π2 (x), π3 (x)) ∈ F32 . Toggling bit j ∈ [n] shifts p(x) by the standard
basis vector et ∈ F32 if j ∈ Bt (t ∈ {1, 2, 3}) and by 0 if j ∈ B4 . Thus the restriction of
S (2) = {x : p(x) ∈ {(0, 0, 0), (1, 1, 1)}} to the 3-subcube C = (v; a, b, c) depends solely on
p(v) ∈ F32 and the block triple (blk(a), blk(b), blk(c)) ∈ {1, 2, 3, 4}3 :
• If one axis (say c) lies in B4 and a ∈ Bs , b ∈ Bt with s ̸= t in {1, 2, 3}, then as the
bits (a, b) vary over {0, 1}2 , the pair (πs , πt ) visits all four elements of F22 while the third
parity πu (u ∈
/ {s, t}) stays fixed; hence exactly one of the four (a, b)-settings matches
(πu , πu , πu ) ∈ {(0, 0, 0), (1, 1, 1)}. Because bit c ∈ B4 is free, C ∩ S (2) consists of exactly
two vertices differing solely in bit c—an exact copy of W4 , independently of v!
• If |F ∩ B4 | ≥ 2, every vertex in C ∩ S (2) appears in a multiple of 4, so |C ∩ S (2) | =
̸ 2.
• If F ∩ B4 = {c} and a, b lie in the same block Bs , then p only changes along es , so C ∩ S (2)
has size 0 or 4.
• If F ∩ B4 = ∅, then S (2) |A is an independent set (every bit flip in A alters exactly one of
π1 , π2 , π3 , breaking π1 = π2 = π3 ), so C ∩ S (2) cannot contain an adjacent edge W4 .
Every valid triple {a, b, c} therefore contributes all 2n−3 subcubes and every invalid triple
contributes 0, establishing (4).
(2) Exact finite-n comparison at n = 9k. For Family B at n1 = n2 = n3 = 2k, n4 = 3k,
equation (4) yields
(2)

ρ(W4 , S2k,2k,2k,3k ) =

3(2k)2 (3k)
9k
3

=

36k 3
24k 2
=
.
9k(9k − 1)(9k − 2)/6
(9k − 1)(9k − 2)

Since 27(24k 2 ) − 8(9k − 1)(9k − 2) = 648k 2 − (648k 2 − 216k + 16) = 216k − 16 > 0 for all k ≥ 1,
this strictly exceeds 8/27 and converges to 8/27 as k → ∞.
(1)
For Family A (S6k,3k ), SA = {x ∈ {0, 1}6k : |x| ≡ 0 (mod 3)} is also an independent set in
Q6k (any bit flip changes |x| mod 3 by ±1 ̸≡ 0), so by the exact-equality clause of Theorem 1.2,
(1)
ρ(W4 , S6k,3k )

=

6k 3k
2
1
ρ(H0 , SA )
9k
3

=

6k(6k − 1)
ρ(H0 , SA ).
(9k − 1)(9k − 2)

In Q6k , a 2-subcube with M := 6k − 2 fixed bits summing to w induces H0 = {(0, 0)} iff w ≡ 0 or
1 (mod 3) (when w ≡ 2, two vertices (0, 1), (1, 0) lie in SA ). Using ω = e2πi/3 with 1 + ω = eiπ/3 ,
X
w≡2

(mod 3)

M
w

!

2M + 2 cos
2M + ω −2 (1 + ω)M + ω 2 (1 + ω 2 )M
=
=
3
3

Because M − 4 = 6(k − 1), cos(π(M − 4)/3) = cos(2π(k − 1)) = 1, giving
ρ(H0 , SA ) = 1 −

26k−2 + 2
2
8
2
= −
< .
3 · 26k−2
3 3 · 26k
3
5

π(M −4) 
3

.


Substituting into the transfer identity yields (5), and comparing with (6) shows
(2)

(1)

ρ(W4 , S2k,2k,2k,3k ) − ρ(W4 , S6k,3k ) >

4k
24k 2 − (24k 2 − 4k)
=
> 0
(9k − 1)(9k − 2)
(9k − 1)(9k − 2)

for every integer k ≥ 1.

Exact Q5 -Lifted Flag-Algebra Certificate and Three-Way Partition

3

To prove Theorem 1.1, we employ the symbolic Q5 -lifted flag-algebra identity and B5 -invariant
three-way partition framework introduced in [6], adapted here with full edge-type coverage in
(1, 2) and strictly positive definite direct integer blocks (without nullspace projection, since our
bound breaks 32/105 with a generous 2.82 × 10−3 interior margin).

3.1

Global-to-Local Q5 Sum-of-Squares Identity

Fix an active set A of 48 B4 -orbits of Q4 (2,448 binary masks out of 65,536), and let R3 be the
set of 19 canonical B3 -representatives of Q3 -facets appearing inside active Q4 masks. For each
τ ∈ R3 , let E(τ ) ⊆ {0, 1}8 be the set of active 1-step extensions of τ (so that τ ∪ e ∈ A), and let
StabB3 (τ ) act on E(τ ).
We assemble 30 symmetric integer matrices at common denominator DY = 1,000,000:
(0,2)

(1,2)

• 11 blocks at Q4 level: Yt
∈ Z6×6 (t ∈ {0, 1}, vertex-rooted 2-flags), Yet
∈ Z4×4
(2,3)
(et ∈ {0, 1, 2}, directed-edge-rooted 2-flags), and Yσ
∈ Z16×16 (σ ranging over the 6
canonical B2 -types of Q2 , ordered-square-rooted 3-flags);
(3,4)

• 19 blocks at Q5 level: Yτ
∈ Z|E(τ )|×|E(τ )| (τ ∈ R3 ), each strictly invariant under
(3,4)
(3,4)
StabB3 (τ ): (Yτ
)g·e1 ,g·e2 = (Yτ
)e1 ,e2 for all g ∈ StabB3 (τ ).
For each Q4 mask H ∈ {0, 1}16 , define the exact integer Q4 density numerator f4num (H) at
denominator 384 DY by
f4num (H) := 48 DY cW4 (H) + 4 s02 (H) + s12 (H) + s23 (H),
where cW4 (H) ∈ {0, . . . , 8} counts Q3 -facets of H inducing W4 , and s02 , s12 , s23 are the exact
integer off-diagonal incidence sums of Y (0,2) , Y (1,2) , Y (2,3) in H (summing both (f1 , f2 ) and
(f2 , f1 ) over all 16 × 3 vertex-rooted disjoint axis pairs, all valid directed-edge-rooted pairs with
c0 ≤ c1 and 3 unordered pairs of remaining axes, and all 16 × 12 ordered rooted Q2 ’s). For each
Q5 mask K ∈ {0, 1}32 , define the exact integer Q5 numerator at denominator D5 := 3,840 DY =
3,840,000,000 by
F5num (K)

:=

10
X

f4num (K|j ) + 96

40
X

Q(3,4) (K, s),

s=1

j=1

where the first sum ranges over the 10 Q4 -facets of K and the second ranges over the 40 triples
(C0 , C1 , C2 ) consisting of a Q3 -subcube C0 ⊂ K and its two adjacent Q4 -extensions C1 , C2 in K,
(3,4)
contributing (Yτ
)e1 ,e2 whenever C0 ∼
= τ ∈ R3 and both C1 , C2 are active (0 otherwise).
Proposition 3.1 (Exact Finite-n Global-to-Local SOS Identity and Remainder Bounds).
(0,2)
(1,2)
(2,3)
(3,4)
is positive semidefinite, and let
Suppose every matrix Yt
, Yet , Yσ , Yτ
(0,2)

d02 := max
t,i

(Yt
)ii
,
DY

(1,2)

(2,3)

(Yet )ii
,
et,i
DY

d12 := max

d23 := max
σ,i

6

(Yσ )ii
,
DY

(3,4)

d34 := max
τ,i

(Yτ
)ii
.
DY


Then for every dimension n ≥ 5 and every coloring S ⊆ {0, 1}n ,
X F num (K ∩ S)
1
5
= ρ(W4 , S) + ΣSOS (S)
N5 (n) K⊂Q
D5

(7)

n

(1)
(2)
− E02 (S) − E02 (S) − E12 (S) − E23 (S) − E34 (S),

where ΣSOS (S) ≥ 0 is a sum of non-negative quadratic forms g ⊤ Y g, and the five diagonal/overlap
remainders satisfy
4 d02
,
n−3
d34
E34 (S) ≤
.
n−4

2 d02
,
(n − 2)(n − 3)
d23
E23 (S) ≤
,
n−3

(2)

(1)

E02 (S) ≤

E02 (S) ≤

E12 (S) ≤

d12
,
n−2

f num (K| )

j
10
1
4
over all N5 (n) Q5 -subcubes recovers the exact average of
Proof. Averaging 10
j=1 384 DY
f4num /(384 DY ) over all N4 (n) Q4 -subcubes, whose constant term is ρ(W4 , S). For each of the
four block families, expressing the sum of off-diagonal pairs over all Q4 (or Q5 ) subcubes as the
P
global sum of squared flag vectors g ⊤ Y g ≥ 0 minus the diagonal (f1 = f2 ) and 1-axis-overlap
terms (in (0, 2) only) yields (7). The exact double-counting denominators are:

P

• (0, 2): 96 N4 (n) = 14 n(n−1)(n−2)(n−3)2n . Each of the 2n vertices contributes n2 diagonal
terms (bounded by d02 ) and n(n − 1)(n − 2) ordered 1-axis-overlapping pairs (each bounded
p
2n (n)d02
2 d02
by |Yf1 f2 | ≤ Yf1 f1 Yf2 f2 ≤ d02 by PSD Cauchy–Schwarz), yielding 96 N24 (n) = (n−2)(n−3)


n

d02
d02
and 2 n(n−1)(n−2)
= 4n−3
.
96 N4 (n)

• (1, 2): 384 N4 (n) = n(n−1)(n−2)(n−3)2n . Each directed edge (v, u) with c0 ≤ c1 (at most
n2n in total across et ∈ {0, 1, 2}) has n − 1 remaining axes, and each ordered pair (da , db )
(n−3)·n2n (n−1) d12
d12
lies in n − 3 distinct Q4 -subcubes, giving diagonal remainder ≤ n(n−1)(n−2)(n−3)2
n = n−2 .
• (2, 3): 384 N4 (n) = n(n − 1)(n − 2)(n − 3)2n . At most n(n − 1)2n ordered rooted Q2 ’s
n(n−1)(n−2)2n d23
d23
each have n − 2 diagonal extensions, giving ≤ n(n−1)(n−2)(n−3)2
n = n−3 .
1
1
• (3, 4): 80 N5 (n) = 48
n(n − 1)(n − 2)(n − 3)(n − 4)2n . At most N3 (n) = 48
n(n − 1)(n − 2)2n
Q3 -subcubes each have n − 3 diagonal extensions (each counted once in ordered pairs),
d34
d34
giving ≤ N3 (n)(n−3)
= n−4
.
80 N5 (n)

Exact equality (7) (LHS − RHS = 0 verbatim in Fraction) and all five individual remainder
inequalities are additionally verified directly on five colorings of Q5 and Q6 in our cross-verifier
verify_cross_and_invariance.py.

3.2

Three-Way Partition of {0, 1}32 and Exact Certification

Every Q5 coloring K ∈ {0, 1}32 falls into one of three exhaustive, B5 -invariant cases depending
on how many of its 10 Q4 -facets lie in the active set A:
Case 2a (≤ 1 active Q4 -facet): No two active Q4 -facets exist, so the (3, 4) sum vanishes
identically (Q(3,4) ≡ 0). Hence


F5num (K) ≤ max 10 max f4num (H), max f4num (H) + 9 max f4num (H) .
H∈A

H ∈A
/

H ∈A
/

Case 2b (exactly 2 active Q4 -facets, opposite/disjoint): Again no two active Q4 -facets
share a Q3 , so Q(3,4) ≡ 0. Fixing the first active facet to a canonical orbit representative
H0 ∈ A and ranging over all 2,448 active masks H1 ∈ A for the opposite facet such that
all 8 side Q4 -facets lie outside A produces exactly 3,770 distinct sorted 10-orbit profiles,
whose exact integer sums are evaluated exhaustively.
7


Table 2: Progression of Q5 -lifted W4 upper bounds with active Q4 -orbit count K. At K = 48,
exact integer certification at DY = 106 yields 301,941/1,000,000, closing 33.32% of [8/27, 32/105].
K

|A|

0 (Q4 )
21
26
32
36
42
48

—
600
952
1,168
1,440
1,968
2,448

|R3 | Case-1 M1
—
10
15
17
17
18
19

—
57,600
88,832
115,456
161,792
239,104
305,664

|C2b |

Upper bound

—
32/105 ≈ 0.30476190
317
0.30294841
653
0.30286185
1,150
0.30271784
1,374 302,347/106 = 0.30234700
2,090
0.30226497
3,770 301,941/106 = 0.30194100

Gap closed in [8/27, 32/105]
0.00% (Baber 2013)
21.42% (SDP)
22.44% (SDP)
24.15% (SDP)
28.53% (exact integer)
29.50% (SDP)
33.32% (exact integer)

Table 3:
Summary of all 30 strictly positive definite integer blocks in
certs/cert_w4_q5_exact.json (70,035 bytes, 5,494 symmetric entries, DY = 106 ,
D5 = 3.84 × 109 ). Every block passes exact Fraction Sylvester LDL⊤ factorization.
Block family

Sym. vars

Max diag. DY db

Min LDL⊤ pivot (×DY−1 )

6, 6
4, 4, 4
166
1 to 44

42
30
816
4,606

553,947
527
7,632,035
2,696,948

4.371 × 10−6
1.000 × 10−6
2.431 × 10−6
2.323 × 10−6

—

5,494

# Blocks

Dimensions

(0, 2) vertex-rooted
(1, 2) edge-rooted
(2, 3) square-rooted
(3, 4) Q3 -rooted

2
3
6
19

Total

30

— 1.000 × 10−6 (exact 1/106 )

Case 1 (≥ 2 adjacent active Q4 -facets): Since two active Q4 -facets share a Q3 , by B5 symmetry we place the shared Q3 at the canonical representative τ ∈ R3 (bits 0..7),
the two adjacent active Q4 -extensions at (e1 , e2 ) ∈ E(τ )2 modulo StabB3 (τ ) and the swap
e1 ↔ e2 (including diagonal pairs e1 = e2 ), and exhaust all 256 values of the remaining
opposite Q3 (bits 24..31). This yields exactly M1 = 305,664 explicit 32-bit masks covering
every Case-1 coloring up to B5 -symmetry.
Using Clarabel SDP optimization over an increasing sequence of active Q4 -orbit budgets
K ∈ {21, 26, 32, 36, 42, 48} (Table 2 and Figure 1), we obtained a compact K = 48 solution
at 0.30193373, rounded all 30 symmetric stabilizer-invariant blocks to exact integers at DY =
1,000,000 with minimal diagonal interiority shift ε ∈ {1, 2} (Table 3), and certified every single
block strictly positive definite via exact Fraction Sylvester LDL⊤ factorization.
Proof of Theorem 1.1. All 30 integer blocks in certs/cert_w4_q5_exact.json are symmetric,
stabilizer-invariant, and strictly positive definite by exact Fraction Sylvester LDL⊤ factorization
(minimum pivot 1/106 ). Exhaustive exact integer evaluation across all three partition cases at
denominator D5 = 3,840,000,000 yields:

max

301,941
D5 ,
1,000,000
F5num (K) = 1,159,428,640 < 1,159,453,440,

max

F5num (K) = 1,075,846,656 < 1,159,453,440.

max F5num (K) = 1,159,453,440 =

K∈Case 1

K∈Case 2a
K∈Case 2b

Thus F5num (K)/D5 ≤ 301,941/1,000,000 for all 232 colorings K ∈ {0, 1}32 . Substituting the
exact diagonal maxima from Table 3—d02 = 553,947/106 , d12 = 527/106 , d23 = 7,632,035/106 ,
d34 = 2,696,948/106 , so 4d02 + d23 = 9,847,823/106 , d34 = 674,237/250,000, and 2d02 =
553,947/500,000—into Proposition 3.1 immediately establishes (1). Strict monotonicity of the
envelope E(n) for n ≥ 5, the simple bound E(n) < 301,941/106 + 14/(n − 4) for all n ≥ 5, the
sharp crossover E(4450) ≈ 0.30476226 > 32/105 > 0.30476163 ≈ E(4451), and the asymptotic
limit λ(W4 ) ≤ 301,941/106 follow by exact rational arithmetic (and are formally proved in
Lean 4).
8


(a) Q5-Lifted Progression for λ(W4)

0.44

Baber Q4 wall: 32/105 ≈ 0.304762
Lower bound: 8/27 ≈ 0.296296
Q5-lifted upper bound (exact at K = 48)

0.304

Exact finite-n density ρ(W4, S)

Certified upper bound on λ(W4)

0.306

0.302
0.300

Certified exact

301,941/106

(33.32% closed)

0.298

(b) Finite-n Dominance of Dual 8/27 Families (n = 9k)
Family B: Hamming[3, 1, 3] × free
Family A: ℤ3-layering × free (GH24)
Common limit 8/27 ≈ 0.296296
New asymptotic UB: 0.301941 (beats 32/105 ∀n ≥ 4451)

0.42
0.40
0.38

Strict gap > 814k

0.36
0.34
0.32
0.30

0.296
0

10

20

30

40

Active Q4 orbits K in three-way Q5 partition

50

20

40

60

80

100

Hypercube dimension n = 9k

120

Figure 1: (a) Progression of the Q5 -lifted upper bound on λ(W4 ) as a function of active Q4 orbits
K, breaking Baber’s 32/105 barrier down to the exact certified rational 301,941/106 = 0.301941
at K = 48 (33.32% of [8/27, 32/105] closed). (b) Exact finite-dimension densities of the two
non-isomorphic 8/27 lower-bound families at n = 9k, showing strict dominance of Family B
(Hamming[3, 1, 3] × free) over Family A (Z3 -layering ×free) by > 4/(81k) for all k ≥ 1.

4

Three-Layer Verification and Open Problems

The MIT-licensed companion repository
https://github.com/lluiseriksson/hypercube-w4-single-edge-q5
provides three independent verification layers run continuously in Ubuntu GitHub Actions CI:
1. Zero-dependency constructive Lean 4.31.0 formalization (under lean/): compiles
with strict -DwarningAsError=true, zero warnings, zero sorry, admit, or native_decide,
and zero Classical.choice (all 15 #print axioms statements in Main.lean depend solely
on propext and Quot.sound, or on no axioms at all). Lean universally proves Theorem 1.2’s
subcube transfer (free_coord_transfer_copy) and 4/9 transfer ratio, Theorem 1.3’s exact
iff characterization of Hamming[3, 1, 3]×free over all n (hamming313_free_w4_iff), strict
finite-n dominance over 8/27 and Z3 × free, and constructive convergence to 8/27, together
with all certificate inequalities, envelope monotonicity, sharp crossover n0 = 4,451, the
clean 14/(n − 4) envelope, and the constructive ε-N limit theorem for (1).
2. Primary AST-audited zero-float stdlib Python verifier (verify/verify_zero_
float.py, 6/6 PASS): AST-enforces zero floats, complex numbers, or external libraries;
certifies all 30/30 integer blocks strictly positive definite by exact Fraction Sylvester
LDL⊤ factorization and checks exact stabilizer invariance; exhaustively checks Case 2a,
all 3,770 Case-2b profiles, and all 305,664 Case-1 Q5 patterns; verifies all diagonal bounds,
n0 = 4,451, and finite-n Family A/B formulas.
3. Independent zero-float cross-verifier (verify/verify_cross_and_invariance.py,
5/5 PASS): verifies B4 -invariance across all 402 Q4 orbits (1,608 direct evaluations),
verifies Proposition 3.1’s exact Fraction global-to-local SOS identity (LHS − RHS = 0
verbatim) and all five individual remainder inequalities on five colorings of Q5 and Q6 ,
tests Theorem 1.2 on Q5 , Q6 , and audits all 14 Q3 equivalence classes.
The 30 LDL⊤ factorizations, the exhaustive 232 three-way partition scan, and the symbolic
Proposition 3.1 SOS derivation are verified by the paper proofs and the dual zero-float Python
verifiers rather than inside Lean 4.
9


Open Problem 4.1 (Exact Inducibility of W4 and Cylinder Sharpness). Does λ(W4 ) = 8/27
hold? More generally, for W4 = {(0, 0)} × {0, 1}, does the free-coordinate transfer inequality
λ(W4 ) ≥ 49 λ(2, 1) hold with equality (note that our K = 48 bound 0.301941 already approaches
4
9 · 0.67763544 ≈ 0.301171 from [4])? Because both Z3 × free and Hamming[3, 1, 3] × free attain
8/27, any future zero-gap Q5 or Q6 certificate for λ(W4 ) = 8/27 must vanish simultaneously on
both non-isomorphic extremal measures.

References
[1] Noga Alon, Maria Axenovich, and John Goldwasser. Hypercube statistics, 2024.
[2] Rahil Baber. Turán densities of hypercubes, 2012.
[3] Levente Bodnár and Oleg Pikhurko. Inducibility in the hypercube, 2025.
[4] Lluis Eriksson. Breaking Baber’s 24/35 barrier for λ(2, 1) and all seven open hypercube
statistics bounds in dimensions ≤ 4 via exact Q5 -lifted flag algebras. AIRR.SCIENCE,
Record ARR-2026-3Q7A5NDYMH9SFR8D, 2026.
[5] Lluis Eriksson. Complete resolution of Goldwasser and Hansen’s conjecture on the hypercube inducibility of two-parity configurations e(d, i). AIRR.SCIENCE, Record ARR-20264FE2QCMEJY9JV9VJ, 2026.
[6] Lluis Eriksson. Exact resolution of the 3-cube cherry inducibility λ(w5 ) = 1/3 via a
zero-gap rational Q5 -lifted flag-algebra certificate. AIRR.SCIENCE, Record ARR-202611QVZC45VD9VWBW5, 2026.
[7] John Goldwasser and Ryan Hansen. The inducibility of the 4-vertex path in the hypercube.
Electronic Journal of Combinatorics, 28(1):P1.38, 2021.
[8] John Goldwasser and Ryan Hansen. Inducibility in the hypercube. Journal of Graph Theory,
105(4):501–522, 2024. arXiv:2209.04740.
[9] Nicholas Pippenger and Martin Charles Golumbic. The inducibility of graphs. Journal of
Combinatorial Theory, Series B, 19(3):189–203, 1975.
[10] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.

10

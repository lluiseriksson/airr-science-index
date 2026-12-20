# Exact Second-Order Euler Generating Functions, Universal All-k Parity Inversion, Prime-{2,3,5} Quartic Exterior QFT Arithmetic, and Sharp 6D Non-PPT Stability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6M19GR06KF9E1BMR/](https://airr.science/papers/ARR-2026-6M19GR06KF9E1BMR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6M19GR06KF9E1BMR/ARR-2026-6M19GR06KF9E1BMR-v1.pdf](https://airr.science/papers/ARR-2026-6M19GR06KF9E1BMR/ARR-2026-6M19GR06KF9E1BMR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6M19GR06KF9E1BMR` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Combinatorics, Linear Algebra
- **Keywords:** Quantum Fourier Transform, Smith Normal Form, exterior powers, Euler generating function, parity inversion, bipartite path decomposition, quartic frame potential, prime-5 arithmetic, non-PPT entanglement, tangent-cubic floor, Sym^2(C^3), Lean 4
- **AIRR-RATING-1.4 Screening:** 6.70/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266m19gr06kf9e1bmr.v1](https://n2t.net/ark:/77985/a1arr20266m19gr06kf9e1bmr.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Second-Order Euler Generating Functions, Universal All-k Parity Inversion, Prime-{2,3,5} Quartic Exterior QFT Arithmetic, and Sharp 6D Non-PPT Stability. AIRR.SCIENCE, ARR-2026-6M19GR06KF9E1BMR (v1). https://airr.science/papers/ARR-2026-6M19GR06KF9E1BMR/

```bibtex
@article{arr_2026_6m19gr06kf9e1bmr,
  author  = {Lluis Eriksson},
  title   = {{Exact Second-Order Euler Generating Functions, Universal All-k Parity Inversion, Prime-{2,3,5} Quartic Exterior QFT Arithmetic, and Sharp 6D Non-PPT Stability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6M19GR06KF9E1BMR (v1)},
  url     = {https://airr.science/papers/ARR-2026-6M19GR06KF9E1BMR/},
}
```

## Abstract

We resolve two main open problems and substantially advance a third posed in ARR-2026-5R04X3HBBG8HNAF8 on the exterior quartic frame potential ||Lambda^k(F_m/sqrt(m))||_4^4 of the discrete quantum Fourier transform F_m and on non-PPT spectral stability of the symmetric qutrit cubic functional Phi_C. First, we classify all rank-1 integer permutation differences W = P_{sigma_1} + P_{sigma_2} - P_{sigma_3} - P_{sigma_4} for every exterior order k >= 2: they fall into exactly seven finite shapes with invariant factor d_1(W) in {1,2} only, proving universal odd-prime immunity at order 1/m. Using a bipartite alternating-path decomposition of the residual graph H = A' = B', we derive closed-form exponential generating functions for all seven shapes and prove their algebraic collapse to B^odd(x) = e^{-x}[-2x^2/(1-x)^3 + (x^2+x^4)/(2(1-x)^2)] and B^even(x) = e^{-x}[-2x^2/(1-x)^3 + (2x^2+x^4)/(2(1-x)^2)]. Exact Poisson(-1) moment cancellation (sum (-1)^j j^2/j! = 0) yields the sharp asymptotics B_k^odd = -k^2/e + O(1/(k-2)!) and B_k^even = -(k^2 - k/2)/e + O(1/(k-2)!), and the universal even-minus-odd parity jump Delta_1(k) = (1/2) L_{k-2}^QFT > 0 proves unconditionally that ||Lambda^k(F_{2t+1}/sqrt(2t+1))||_4^4 < ||Lambda^k(F_{2t}/sqrt(2t))||_4^4 for every k >= 2 and all sufficiently large even m = 2t. Second, we establish the complete 15-class Smith Normal Form histogram of S_4^4 (331,776 quadruples, certified in exact integer arithmetic), revealing the exact prime spectrum {2,3,5} -- including the first appearance of prime 5 via (1,1,5,0), prime power 4 via (1,1,4,0), and composite divisor 6 via (1,1,6,0) -- and the closed-form law for ||Lambda^4(F_m/sqrt(m))||_4^4 for all m >= 1. Unlike k = 3 (which suffers a prime-3 resurgence at m = 14 -> 15), we prove by hand via the shifted strictly positive degree-5 polynomial P_5(s+5) = 72s^5 + 1514s^4 + 12121s^3 + 44697s^2 + 69950s + 26212 > 0 that k = 4 undergoes permanent, zero-resurgence strict parity drops m = 2t -> 2t+1 for every even m >= 8. Third, on Herm^+(Sym^2(C^3)) with Tr_2(M) = 3 I_3, combining the R^6 spherical bound with the Cauchy-Schwarz / tangent-cubic envelope establishes the sharp universal 6D floor Tr(H^3) >= -(6/5) r^2 (attained uniquely at the rank-5 Bell-orthogonal boundary M_{Omega^perp} at r^2 = 27/10), extending Phi_C(M) > 243/4 strictly outside the PPT cone to all entangled states with M^{T_2} >= -(3/10) I_9 in one line (2.4x deeper than -(1/8) I_9) and expanding the unrestricted lower stability ball by 33% to r < 1.46859 (rationally certified on r <= 405/277). Backed by an AST-pure zero-float verifier (16/16 checks), 36 zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice), and 15/15 adversarial pytest.

## Full Text

AIRR.SCIENCE · ARR-2026-6M19GR06KF9E1BMR v1 [Mathematics] 10 Dec 2026

Exact Second-Order Euler Generating Functions,
Universal All-k Parity Inversion, Prime-{2, 3, 5}
Quartic Exterior QFT Arithmetic, and Sharp 6D
Non-PPT Stability
Lluis Eriksson
December 10, 2026

Abstract
We resolve two main open problems and
√ substantially advance a third posed in [3] on the
exterior quartic frame potential ∥Λk (Fm / m)∥44 of the discrete quantum Fourier transform Fm
and on non-PPT spectral stability of the symmetric qutrit cubic functional ΦC .
First, we classify all rank-1 integer permutation differences W = Pσ1 + Pσ2 − Pσ3 − Pσ4 ∈
Zk×k for every exterior order k ≥ 2: they fall into exactly seven finite shapes with invariant
factor d1 (W ) ∈ {1, 2} only, proving universal odd-prime immunity at order 1/m. Using a
bipartite alternating-path decomposition of the residual graph H = A′ = B ′ , we derive closedform exponential generating functions for all seven shapes and prove their algebraic collapse
to


−2x2
x2 + x4
−2x2
2x2 + x4
odd
−x
even
−x
B (x) = e
+
,
B
(x) = e
+
.
(1 − x)3
2(1 − x)2
(1 − x)3
2(1 − x)2
P
Exact Poisson(−1) moment cancellation ( j≥0 (−1)j j 2 /j! = 0) yields the sharp asymptotics
2

2

+O(1/(k−2)!), and the universal even-minusBkodd = − ke +O(1/(k−2)!) and Bkeven = − k −k/2
e
√
>
0
proves
unconditionally
that ∥Λk (F2t+1 / 2t + 1)∥44 <
odd parity jump ∆1 (k) = 12 LQFT
k−2
√
∥Λk (F2t / 2t)∥44 for every k ≥ 2 and all sufficiently large even m = 2t (resolving Open Problem 7.1(b) of [3]).
Second, we establish the complete 15-class Smith Normal Form histogram of S44 (331,776
quadruples, certified in exact integer arithmetic), revealing the exact prime spectrum {2, 3, 5}—
including the first appearance of prime 5 via (1, 1, 5, 0), prime √
power 4 via (1, 1, 4, 0), and crossprime 6 via (1, 1, 6, 0)—and the closed-form law for ∥Λ4 (Fm / m)∥44 for all m ≥ 1. Unlike the
cubic case k = 3 (which exhibits a prime-3 resurgence at m = 14 → 15), we prove by hand that
k = 4 undergoes permanent, zero-resurgence strict parity drops m = 2t → 2t + 1 for every even
m ≥ 8 (resolving Open Problem 7.1(a) of [3]).
Third, on Herm+ (Sym2 (C3 )) with Tr2 (M ) = 3I3 , a three-line proof combining the R6
zero-sum spherical bound with a tangent-cubic / Cauchy–Schwarz envelope establishes the
sharp universal 6D floor Tr(H 3 ) ≥ − 56 r2 (attained at the rank-5 Bell-orthogonal boundary
243
state MΩ⊥ at r2 = 27
10 ). This immediately extends ΦC (M ) ≥ 4 strictly outside the PPT
3
T2
cone to all entangled states satisfying M ⪰ − 10 I9 in one line (2.4× deeper than the prior
(6D)
− 18 I9 threshold), while expanding the unrestricted lower stability ball by 33% to r < r− ≈
405
1.46859 (rationally certified on r ≤ 277 ≈ 1.46209). All algebraic and combinatorial certificates
are machine-checked by an AST-pure zero-float verifier (16/16 checks) and 36 zero-import
constructive Lean 4.36.0 theorems.

1

Introduction and Summary of Main Results

Let Fm ∈ Cm×m denote the unnormalized discrete quantum Fourier transform (Fm )a,b = e2πiab/m ,
and let Λk (U ) denote the k-th exterior compound matrix of U ∈ U(m) whose entries are the k × k
1


minors det(UI,J ) indexed by k-subsets I, J ⊂ {0, . . . , m − 1}. Its quartic Schatten/entrywise frame
potential
X
4
4
det(UI,J )
Λk (U ) 4 :=
|I|=|J|=k

governs both the flatness of exterior minors of unitary matrices and complex Grassmannian 2design optimality [6, 7, 2, 1]. In [3], the exact Smith Normal Form (SNF) bridge
k

√

Λ (Fm / m)

4
4

1
=
(k!)2 mk

rank(W )

X

k−rank(W )

sgn(σ1 σ2 σ3 σ4 ) m

(σ1 ,σ2 ,σ3 ,σ4 )∈Sk4

Y


gcd m, dj (W ) ,

j=1

(1)
where W := Pσ1 + Pσ2 − Pσ3 − Pσ4 ∈ Zk×k and (d1 (W ), . . . , dr (W ), 0, . . . , 0) is the SNF of W
(d1 | d2 | · · · | dr ), was established for every k, m ≥ 1. For the leading m0 term (rank(W ) = 0), [3]
proved the universal Euler limit
:= lim
LQFT
k
m→∞


k
X
√
(−1)j
e−x
k+2
1
4
k
Λ (Fm / m) 4 =
,
(k − j + 1) = [x ]
=
+O
j!
(1 − x)2
e
(k + 2)!
k

j=0

and computed the full finite-m laws for k = 2 (prime spectrum {2}) and k = 3 (prime spectrum
{2, 3}, exhibiting even-to-odd parity drops with a single prime-3 resurgence at m = 14 → 15).
That investigation left open three flagship structural questions (Open Problems 7.1(a), 7.1(b),
and 7.3 of [3]):
(i) Universal all-k second-order arithmetic and parity inversion: What is the exact 1/m co√
efficient Bk (m) in ∥Λk (Fm / m)∥44 = LQFT
+ Bk (m)/m + Ok (m−2 ) for arbitrary
k ≥ 2,
k
√
and does√every k ≥ 2 exhibit persistent even-to-odd parity drops ∥Λk (F2t+1 / 2t + 1)∥44 <
∥Λk (F2t / 2t)∥44 for large t?
(ii) Quartic exterior QFT (k = 4): What is the exact SNF prime spectrum and finite-m law for
√
∥Λ4 (Fm / m)∥44 , does prime 5 appear, and does k = 4 suffer arithmetic parity resurgence
like k = 3?
(iii) Sharp non-PPT stability on Herm+ (Sym2 (C3 )): Can the global non-PPT threshold M T2 ⪰
− 81 I9 and unrestricted open annulus (1.1045, 6.1116) for ΦC (M ) ≥ 243
4 be improved without
computer assistance?
The present paper resolves (i) and (ii) completely and breaks through the Cauchy–Schwarz
barrier in (iii):
 Theorem 2.1 & Corollary 2.3 (Section 2): Proved completely by hand. Every rank-1
matrix W belongs to exactly seven finite shapes with d1 (W ) ∈ {1, 2} (odd-prime immunity
at order 1/m). Bipartite path decomposition of H = A′ = B ′ yields all seven shape EGFs,
their miraculous collapse to B odd (x) and B even (x), the double-cancelled asymptotics Bkodd =
−k 2 /e + O(1/(k − 2)!) and Bkeven = −(k 2 − k/2)/e + O(1/(k − 2)!), and the universal all-k parity
jump ∆1 (k) = 21 LQFT
k−2 > 0.
 Theorem 3.1 & Corollary 3.2 (Section 3): Complete 15-class SNF histogram of S44 (printed
in full in Table 2, machine-certified in exact integer arithmetic over all 13,824 S4 -reduced triples
and independently cross-checked by Hodge duality and direct DFT minors up to m = 11),
establishing the exact prime spectrum {2, 3, 5}, the closed-form law (11), and a computer-free
shifted-polynomial proof of zero-resurgence strict parity drops for every even m = 2t ≥ 8.
 Theorem 4.1 (Section 4): Proved completely by hand in three lines. Pairing the R6 zero-sum
spherical bound on r2 ≤ 27
10 with the large-radius Cauchy–Schwarz / tangent-cubic bound on
r2 ≥ 27
raises
the
universal
spectral floor on Herm+ (Sym2 (C3 )) from − 23 r2 to the sharp bound
10

2


T2 ⪰ − 3 I (2.4× deeper, zero
Tr(H 3 ) ≥ − 65 r2 , immediately extending ΦC (M ) ≥ 243
4 to M
10 9
(6D)

crossover needed) and expanding the unrestricted lower ball to r < r−
405
certified on r ≤ 277
).

≈ 1.46859 (rationally

Section 5 details our five-layer verification architecture (exact Q/Z verifier, 36 zero-import constructive Lean 4.36.0 theorems, adversarial pytest suite), and Section 6 formulates three concrete
open problems.

2

Complete Rank-1 Classification, Second-Order Euler Generating Functions, and Universal All-k Parity Inversion

In the SNF bridge (1), the terms of order m−1 arise precisely from quadruples (σ1 , σ2 , σ3 , σ4 ) ∈ Sk4
whose difference matrix W = Pσ1 + Pσ2 − Pσ3 − Pσ4 satisfies rank(W ) = 1. Writing W = s uv T
with s = d1 (W ) ∈ Z≥1 and primitive nonzero vectors u, v ∈ Zk , let
Ss (k) :=

1
(k!)2

X

sgn(σ1 σ2 σ3 σ4 )

(σ1 ,σ2 ,σ3 ,σ4 )∈Sk4
rank(W )=1, d1 (W )=s

so that (1) yields the exact asymptotic expansion
√
Bk (m)
4
+
+ Ok (m−2 ),
Λk (Fm / m) 4 = LQFT
k
m

Bk (m) =

X

gcd(m, s) Ss (k).

(2)

s≥1

Theorem 2.1 (Complete Rank-1 Classification and Exact Second-Order Euler Generating Functions). For every exterior order k ≥ 2, the following hold:
(1) (Seven-Shape Classification and Odd-Prime Immunity) Every rank-1 matrix W =
Pσ1 + Pσ2 − Pσ3 − Pσ4 ∈ Zk×k has d1 (W ) ∈ {1, 2} exclusively (so Ss (k) = 0 for all s ≥ 3, and
no odd prime p ≥ 3 ever enters Bk (m)). Writing τ (w) ∈ {2, 3, 4} for the support size of a
primitive zero-sum vector w ∈ Zk with ∥w∥1 ≤ 4, the triple (τ (u), τ (v), s) belongs to exactly
seven shapes:

S1 = (2, 2, 2), (4, 4, 1), (2, 3, 1), (3, 2, 1), (2, 4, 1), (4, 2, 1), (2, 2, 1) .
P
e−x
xn = (1−x)
(2) (Exact Seven-Shape Generating Functions) Setting L(x) := n≥0 LQFT
n
2 , the
P
k
signed generating function Gsh (x) := k≥2 Ssh (k) x of each shape in S1 is given identically
by
x2
x2 e−x
x4
x4 e−x
L(x) =
,
G
(x)
=
L(x)
=
,
(4,4,1)
2
2(1 − x)2
2
2(1 − x)2
2x3 e−x
2x3
G(2,3,1) (x) = G(3,2,1) (x) =
L(x) =
,
1−x
(1 − x)3
3x4
3x4 e−x
G(2,4,1) (x) = G(4,2,1) (x) =
L(x) =
,
2
(1 − x)
(1 − x)4
−2x2 (1 + x + x2 )
−2x2 (1 + x + x2 )e−x
G(2,2,1) (x) =
L(x)
=
.
(1 − x)2
(1 − x)4
G(2,2,2) (x) =

(3)
(4)
(5)
(6)

(3) (Algebraic Collapse and Exact Asymptotics) Summing the six d1 = 1 shapes collapses
the order-4 pole to order 3:


X
X
−2x2
x4
x2
k
−x
:=
S1 (x) :=
S1 (k)xk = e−x
+
,
S
(x)
S
(k)x
=
e
.
2
2
(1 − x)3 2(1 − x)2
2(1 − x)2
k≥2

k≥2

(7)
3


Consequently Bk (m) = Bkodd + e2 (m) ∆1 (k) where e2 (m) := 12|m , with generating functions
B

odd

(x) = e

−x


−2x2
x2 + x4
,
+
(1 − x)3 2(1 − x)2

B

even

−x

(x) = e


−2x2
2x2 + x4
,
+
(1 − x)3 2(1 − x)2

(8)

and sharp super-exponential asymptotics (with exact cancellation of both linear and constant
e−1 terms in Bkodd )
Bkodd = −


k2
(−1)k
+
1 + O(k −1 ) ,
e
2(k − 2)!

Bkeven = −


k 2 − 21 k
(−1)k
+
1 + O(k −1 ) . (9)
e
2(k − 2)!

Proof. Proof of (1). Each row and column of W = Pσ1 + Pσ2 − Pσ3 − Pσ4 is a difference of two
nonnegative integer vectors of sum 2, hence has coordinate sum 0 and ℓ1 -norm at most 4. Writing
W = s uv T with s = d1 (W ) ≥ 1 and primitive u, v ∈ Zk \ {0}, every nonzero row sur v T has sum 0
and ℓ1 -norm s|ur | ∥v∥1 ≤ 4; symmetrically, s|vc | ∥u∥1 ≤ 4. Because u, v are nonzero primitive zerosum integer vectors, ∥u∥1 , ∥v∥1 ∈ {2, 4} (any zero-sum integer vector has even ℓ1 -norm ≥ 2). Up
to permutation of coordinates and overall sign, the only primitive zero-sum vectors with ℓ1 -norm
≤ 4 have three types:
 Type 2 (τ = 2, ∥w∥1 = 2, ∥w∥∞ = 1): (1, −1, 0, . . . , 0);
 Type 3 (τ = 3, ∥w∥1 = 4, ∥w∥∞ = 2): (2, −1, −1, 0, . . . , 0);
 Type 4 (τ = 4, ∥w∥1 = 4, ∥w∥∞ = 1): (1, 1, −1, −1, 0, . . . , 0).

Applying the joint constraint s∥u∥∞ ∥v∥1 ≤ 4 and s∥v∥∞ ∥u∥1 ≤ 4: (a) if τ (u) = 3, then 2s∥v∥1 ≤ 4
forces s = 1 and ∥v∥1 = 2, i.e. τ (v) = 2 (symmetrically, τ (v) = 3 forces s = 1, τ (u) = 2); (b)
if τ (u) = 4, then 4s∥v∥∞ ≤ 4 forces s = 1 and ∥v∥∞ = 1, so τ (v) ∈ {2, 4} (symmetrically for
τ (v) = 4); (c) if τ (u) = τ (v) = 2, then 2s ≤ 4 forces s ∈ {1, 2}. This yields precisely the seven
shapes in S1 and proves d1 (W ) = s ∈ {1, 2} universally.
Proof of (2). Write A := Pσ1 + Pσ2 and B := Pσ3 + Pσ4 , so A − B = W . Regard A (resp.
B) as a 2-regular bipartite multigraph between the k row vertices and k column vertices. Recall
two elementary facts about 2-regular bipartite multigraphs M =PPπ1 + Pπ2 : (i) M decomposes
uniquely into vertex-disjoint even cycles of lengths 2ℓ1 , . . . , 2ℓr ( ℓi = k, where ℓi = 1 denotes
a double edge); (ii) an ℓ-cycle (ℓ ≥ 2) admits exactly 2 ordered factorizations into two perfect
matchings, each with sign product sgn(π1 |cyc ) sgn(π2 |cyc ) = (−1)ℓ−1 (since π1−1 π2 is an ℓ-cycle on
the ℓ rows), whereas a double edge (ℓ = 1) admits 1 factorization with sign product +1. Moreover,
on any set of n free rows and n free columns where A|free = B|free is an arbitrary 2-regular bipartite
by the rankmultigraph, the total signed count of pairs ((σ1 , σ2 ), (σ3 , σ4 )) is identically (n!)2 LQFT
n
e−x
0 evaluation (1) (where L(x) = (1−x)
[3]).
We
now
evaluate
each
of
the
seven
shapes
in S1 by
2
factoring out the free rank-0 complement.
Case 1: Zero open exterior paths—shapes (2, 2, 2) and (4, 4, 1). For (2, 2, 2), W = 2(ea −
2
2
2
eb )(ec −ed )T gives 2 k2 = k (k−1)
distinct matrices (choosing unordered {a, b}, {c, d}, and the sign
2
of (a, c)). The entries ±2 force A|{a,b}×{c,d} to consist of two double edges (a, c), (b, d) (weight 1, sign
+1) and B|{a,b}×{c,d} to consist of two double edges (a, d), (b, c) (weight 1, sign (−1)(−1) = +1).
All four vertices {a, b, c, d} are saturated, leaving a free rank-0 complement on k − 2 rows and k − 2
columns:
S(2,2,2) (k) =

2
1
k 2 (k − 1)2
1 QFT
2 QFT
k x
·
1
·
((k
−
2)!)
L
L
L(x).
·
=
=
[x
]
k−2
(k!)2
2
2 k−2
2

2
(k!)2
k
For (4, 4, 1), W = (ea1 + ea2 − eb1 − eb2 )(ec1 + ec2 − ed1 − ed2 )T gives 12 2,2,k−4
= 32((k−4)!)
2 distinct
matrices (modding out the simultaneous swap (ai ↔ bi , ci ↔ di )). Every entry of the 4×4 support
is ±1, saturating all four rows and four columns: A is the disjoint union of two 4-cycles K2,2 on
{a1 , a2 }×{c1 , c2 } and {b1 , b2 }×{d1 , d2 } (giving 2·2 = 4 factorizations, each of sign (−1)(−1) = +1),
4


and B is the disjoint union of the complementary two K2,2 blocks on {a1 , a2 } × {d1 , d2 } and
{b1 , b2 } × {c1 , c2 } (also 4 factorizations, sign +1, since swapping {c1 , c2 } ↔ {d1 , d2 } is an even
permutation). Leaving a free complement on k − 4 rows and k − 4 columns gives
S(4,4,1) (k) =

1
(k!)2
1
x4
·
· (4 · 4) · ((k − 4)!)2 LQFT
= LQFT
= [xk ] L(x).
k−4
k−4
2
2
(k!) 32((k − 4)!)
2
2

Case 2: One open exterior path—shapes (2, 3, 1) and (3, 2, 1). By transpose symmetry
G(3,2,1) (x) = G(2,3,1) (x). For (2, 3, 1), W = (ea − eb )(2ec − ed1 − ed2 )T uniquely determines the
 k2 (k−1)2 (k−2)
=
ordered pair (a, b), column c, and unordered pair {d1 , d2 }, giving k(k − 1) · k k−1
2
2
distinct matrices. The entries force double edges (a, c) in A and (b, c) in B, plus single edges
(b, d1 ), (b, d2 ) in A and (a, d1 ), (a, d2 ) in B. This saturates rows {a, b} and column c, leaving columns
d1 , d2 with remaining degree 1 in both A and B. Since A − B = 0 outside {a, b} × {c, d1 , d2 }, the
residual graph H on the k − 2 exterior rows and k − 3 exterior columns together with {d1 , d2 }
is common to A and B, has degree 1 at d1 , d2 , and degree 2 at all exterior vertices. Hence H
consists of a unique simple path P from d1 to d2 visiting j + 1 exterior rows and j exterior
columns (0 ≤ j ≤ k − 3), plus a free rank-0 complement on the remaining k − 3 − j rows and
k − 3 − j columns. Because d1 and d2 are distinct labeled columns, orienting P from min(d1 , d2 ) to
max(d1 , d2 ) establishes an exact bijection between undirected simple paths P and ordered vertex
tuples ((r0 , . . . , rj ), (c1 , . . . , cj )), yielding precisely (k−2)!(k−3)!
paths of length j. In A, closing P
((k−3−j)!)2
through b forms a single cycle of length j + 2 ≥ 2 (2 factorizations, sign (−1)j+1 ) alongside the
double edge (a, c); in B, closing P through a forms an identical cycle of length j+2 (2 factorizations,
sign (−1)j+1 ) alongside (b, c). Swapping a ↔ b in both σ3 and σ4 contributes (−1)2 = +1, so the
joint sign is (−1)j+1 (−1)j+1 = +1 for every j ≥ 0, with factorization multiplicity 2 · 2 = 4.
Summing over j:
S(2,3,1) (k) =

k−3

k−3

j=0

j=0

X QFT
k 2 (k − 1)2 (k − 2) X (k − 2)!(k − 3)!
1
·
· 4 · ((k − 3 − j)!)2 LQFT
=2
Lk−3−j ,
k−3−j
2
2
(k!)
2
((k − 3 − j)!)
2x3

which equals [xk ] 1−x L(x).
Case 3: Two disjoint open exterior paths—shapes (2, 4, 1) and (4, 2, 1). By transpose
symmetry G(4,2,1) (x) = G(2,4,1) (x). For (2, 4, 1), W = (ea − eb )(ec1 + ec2 − ed1 − ed2 )T yields
 k(k−1) k!
k
1
2 k(k − 1) 2,2,k−4 = 8(k−4)! distinct matrices. Rows {a, b} are saturated by A linking a to {c1 , c2 }
and b to {d1 , d2 }, and B linking a to {d1 , d2 } and b to {c1 , c2 }. The residual common graph H has
degree 1 at the four columns {c1 , c2 , d1 , d2 } and degree 2 at all k −2 exterior rows and k −4 exterior
columns, hence decomposes into two vertex-disjoint simple paths P1 , P2 matching {c1 , c2 , d1 , d2 } in
one of 3 perfect matchings, plus a free rank-0 complement. If P1 , P2 use (j1 + 1, j1 ) and (j2 + 1, j2 )
exterior (rows, columns) respectively (j1 , j2 ≥ 0, j1 + j2 ≤ k − 4), orienting each path from its
(k−2)!(k−4)!
smaller-labeled to its larger-labeled endpoint column yields exactly ((k−4−j
2 pairs (P1 , P2 )
1 −j2 )!)
for each fixed matching:
 Matching I ({c1 , c2 } and {d1 , d2 }): Both A and B form two cycles of lengths j1 + 2 and j2 +
2 (swapping a ↔ b between A and B), yielding (2 · 2)2 = 16 factorizations, all with sign
(−1)2(j1 +j2 +2) = +1.
 Matchings II & III ({c1 , d1 }, {c2 , d2 } and {c1 , d2 }, {c2 , d1 }): Both A and B merge P1 , P2 , a, b
into a single cycle of length j1 + j2 + 4, yielding 2 · 2 = 4 factorizations per matching, all with
sign (−1)2(j1 +j2 +3) = +1.

The combined matching-orientation weight is 1 · 16 + 2 · 4 = 24 (all positive), and cancelling
factorials gives
X
24
3x4
k
LQFT
=
[x
]
S(2,4,1) (k) =
L(x).
k−4−j1 −j2
8
(1 − x)2
j1 ,j2 ≥0
j1 +j2 ≤k−4

5


Case 4: Four mixed terminals and exact three-matching cancellation—shape (2, 2, 1).
2
2
2
For (2, 2, 1), W = (ea − eb )(ec − ed )T gives 2 k2 = k (k−1)
distinct matrices. Subtracting the
2
forced edges P+ = {(a, c), (b, d)} from A and P− = {(a, d), (b, c)} from B leaves an identical residual
bipartite multigraph H := A − P+ = B − P− with degree 1 at each of the four terminals {a, b}
(rows) and {c, d} (columns) and degree 2 at all k − 2 exterior rows and k − 2 exterior columns.
Notice that H automatically accounts for all multiplicity-2 entries in A or B (which occur simply
when H contains a direct edge of length 1 between {a, b} and {c, d}!). Thus H consists of two
vertex-disjoint simple paths pairing {a, b, c, d} in one of 3 perfect matchings, plus a free rank-0
complement:
 Matching I (row-to-column: a ⇝ c and b ⇝ d): Let a ⇝ c use j1 ≥ 0 exterior rows and j1
exterior columns, and b ⇝ d use j2 ≥ 0 exterior rows and j2 exterior columns (j1 + j2 ≤ k − 2).
In A = H ∪ P+ , a ⇝ c closes with (a, c) into a cycle of length j1 + 1 (contributing weight 1 if
j1 = 0 and 2(−1)j1 if j1 ≥ 1) and b ⇝ d closes with (b, d) into a cycle of length j2 + 1 (weight
1 if j2 = 0 and 2(−1)j2 if j2 ≥ 1). In B = H ∪ P− , the two paths merge with (a, d), (b, c) into
a single cycle of length j1 + j2 + 2 ≥ 2 (always contributing weight 2 and sign (−1)j1 +j2 +1 !).
Because (−1)j1 (−1)j2 (−1)j1 +j2 +1 = −1 for all j1 , j2 ≥ 0, every pair (j1 , j2 ) carries a negative
sign, and the generating weight is



2

X
X
1
+
x
j
j
1
2
−2 1 +
.
2x  1 +
2x  = −2
1−x
j1 ≥1

j2 ≥1

 Matching II (row-to-column: a ⇝ d and b ⇝ c): Swapping the roles of A and B produces the

2
identical negative generating weight −2 1+x
.
1−x
 Matching III (same-side: a ⇝ b and c ⇝ d): Because a, b are both rows and c, d are both
columns, a ⇝ b visits j1 ≥ 1 exterior columns and j1 − 1 exterior rows, while c ⇝ d visits j2 ≥ 1
exterior rows and j2 − 1 exterior columns, consuming n = j1 + j2 − 1 ≥ 1 exterior rows and n
exterior columns. Both A = H ∪ P+ and B = H ∪ P− merge the two paths into a single cycle
of length j1 + j2 + 1 ≥ 3, contributing 2 · 2 = +4 with sign (−1)2(j1 +j2 ) = +1. Summing over
j1 , j2 ≥ 1 gives
X
4x
4
xj1 +j2 −1 =
.
(1 − x)2
j1 ≥1, j2 ≥1

2

2

(k−1)
Cancelling the factorials k 2(k!)
· ((k − 2)!)2 = 21 and summing the three matchings yields
2
#
" 

x2
1+x 2
4x
G(2,2,1) (x) =
L(x) −4
+
2
1−x
(1 − x)2

=

x2
−4(1 + x + x2 )
−2x2 (1 + x + x2 )e−x
L(x)
=
.
2
(1 − x)2
(1 − x)4
2 −x

x e
Proof of (3). Since only (2, 2, 2) has d1 (W ) = 2, S2 (x) = G(2,2,2) (x) = 2(1−x)
2 , while the
−x
4
numerator of S1 (x)/e over 2(1 − x) is

−4x2 (1 + x + x2 ) + 8x3 (1 − x) + 12x4 + x4 (1 − x)2 = −4x2 + 4x3 + x4 (1 − x)2
= −4x2 (1 − x) + x4 (1 − x)2 ,
which divides by 2(1 − x)4 to give (7) immediately! Evaluating (2) at gcd(m, 2) = 1 + e2 (m) yields
B odd (x) = S1 (x) + S2 (x) and B even (x) = S1 (x) + 2S2 (x), i.e. (8). Finally, extracting [xk ] from (8)
gives, for k ≥ 4,
Bkodd = −

k−2
X
(−1)j
j=0

1
1
(k − j)(k − j − 1) + LQFT
+ LQFT
.
k−2
j!
2
2 k−4
6


P∞ (−1)j
= e−1 ,
Extending each alternating sum to ∞ via the exact Poisson(−1) moments
j=0 j!
j
j
P∞ (−1)j
P
P
(−1)
∞ (−1) 2
−1
−1 − e−1 = 0, the first infinite
j=0 j! j = −e , and
j=0 j! j =
j! (j(j − 1) + j) = e
k

(−1)
k
−1
sum equals −e−1 [k(k − 1) + (2k − 1) + 0] = −(k 2 + k − 1)e−1 , while 21 LQFT
k−2 = 2e + 2k! (1 + O(k ))
k

(−1)
k−2
−1
and 21 LQFT
k−4 = 2e + 2(k−2)! (1 + O(k )). Both the linear and constant terms cancel identically:

−(k 2 + k − 1) +

k k−2
+
= −k 2 ,
2
2

and the tail of the first sum vanishes at j = k − 1 and j = k, starting only at j = k + 1 with
2(−1)k+1
1 QFT
(k+1)! . Thus the leading error comes solely from 2 Lk−4 , establishing (9).


k+2
1
Remark 2.2. Combining LQFT
=
+
O
k
e
(k+2)! [3] with the double cancellation in (9) gives the
remarkably clean two-term universal law


√
k 2 − k2 e2 (m)
k+2
1
1
4
−
+ Ok (m−2 ),
Λk (Fm / m) 4 =
+O
+O
e
(k + 2)!
em
(k − 2)! m
even = − 3973 =
which already matches the exact rational values B8odd = − 3767
160 = −23.54375 and B8
180
60
−22.07222 against − 64
=
−23.54428
and
−
=
−22.07277
to
four
significant
digits
at
k
= 8
e
e
(Table 1 and Figure 1).

Corollary 2.3 (Universal All-k Persistent Even-to-Odd Parity Inversion). For every exterior order
k ≥ 2, the exact even-minus-odd 1/m jump is strictly positive:
∆1 (k) := Bkeven − Bkodd =


1 QFT
k
(−1)k
Lk−2 =
+
1 + O(k −1 ) > 0.
2
2e
2k!

(10)

Consequently, for every fixed k ≥ 2, there exists t0 (k) ∈ Z≥1 such that
√
√
LQFT
4
4
Λk (F2t / 2t) 4 − Λk (F2t+1 / 2t + 1) 4 = k−2 + Ok (t−2 ) > 0
4t

(∀ t ≥ t0 (k)).

Proof. By (8), ∆1 (k) = S2 (k) = 21 LQFT
k−2 . For n = k − 2 ≥ 0, pairing consecutive terms of the
Pn (−1)j
QFT
alternating sum Ln
= j=0 j! (n + 1 − j) gives LQFT
= 1, LQFT
= 1, and for every n ≥ 2,
0
1
LQFT
n

⌊n/2⌋ 

= (n + 1) − n +

X
r=1

n + 1 − 2r
n − 2r
− 12r+1≤n
(2r)!
(2r + 1)!


≥ 1 > 0,

since (2r + 1)(n + 1 − 2r) > n − 2r for all r ≥ 1 and 2r ≤ n. Substituting m = 2t and m = 2t + 1
into (2) yields
√
√
B even
B odd
4
4
Λk (F2t / 2t) 4 − Λk (F2t+1 / 2t + 1) 4 = k
− k
+ Ok (t−2 )
2t
2t + 1
LQFT
∆1 (k)
−2
=
+ Ok (t ) = k−2 + Ok (t−2 ),
2t
4t
which is strictly positive for all sufficiently large t ≥ t0 (k).

7


Table 1: Exact second-order Euler coefficients Bkodd , Bkeven , and universal parity jumps ∆1 (k) =
1 QFT
2
2 Lk−2 for k = 2, . . . , 8, compared against the double-cancelled asymptote −k /e (Theorem 2.1
and Corollary 2.3).
k

S1 (k)

2
−2
3
−4
4
−13/2
5
−61/6
6
−43/3
7 −1159/60
8 −18011/720

S2 (k) = ∆1 (k)
1/2
1/2
3/4
11/12
53/48
103/80
2119/1440

Bkodd

Bkeven

−3/2
−1
−7/2
−3
−23/4
−5
−37/4
−25/3
−635/48
−97/8
−4327/240 −2009/120
−3767/160 −3973/180

Bkodd (dec.)

−k2 /e

−1.5000
−3.5000
−5.7500
−9.2500
−13.2292
−18.0292
−23.5438

−1.4715
−3.3109
−5.8861
−9.1970
−13.2437
−18.0261
−23.5443

∆1 (k) (dec.) k/(2e)
0.5000
0.5000
0.7500
0.9167
1.1042
1.2875
1.4715

0.3679
0.5518
0.7358
0.9197
1.1036
1.2876
1.4715

Figure 1: (a) Exact seven-shape decomposition of the 1/m coefficient for k = 2, . . . , 8, showing
the dramatic cancellation between the negative three-matching shape S(2,2,1) and the positive path
shapes into Bkodd , Bkeven , tightly hugging the double-cancelled asymptote −k 2 /e. (b) Universal
strictly positive parity jump ∆1 (k) = Bkeven − Bkodd = 12 LQFT
k−2 converging super-exponentially to
k/(2e) (Corollary 2.3).

3

Exact Prime-{2, 3, 5} SNF Law for Quartic Exterior QFT and
Zero-Resurgence Parity Drops

We now specialize (1) to the quartic exterior power k = 4, resolving Open Problem 7.1(a)
of [3]. By left-invariance of SNF(W ) under multiplication by Pσ−1
(which maps (σ1 , σ2 , σ3 , σ4 ) 7→
1
(id, σ1−1 σ2 , σ1−1 σ3 , σ1−1 σ4 ) preserving sgn(σ1 σ2 σ3 σ4 )), the 244 = 331,776 quadruples in S44 reduce
to 243 = 13,824 triples (σ2 , σ3 , σ4 ) ∈ S43 , each multiplied by 4! = 24.
√
Theorem 3.1 (Exact 15-Class SNF Histogram and Prime-{2, 3, 5} Law for Λ4 (Fm / m)). Over
S44 , the integer difference matrices W = Pσ1 +Pσ2 −Pσ3 −Pσ4 realize exactly 15 Smith Normal Form
classes, whose complete raw and signed multiplicities are listed in Table 2 (summing to 331,776
raw quadruples and signed sum 0, with exact prime spectrum {2, 3, 5}). Consequently, setting
ed := 1d|m , for every integer m ≥ 1,
41
21
11
√
+ 34 e2 − 24
− 98 e2 + 43 e3
53 − 23
4
4 + 4 e2 + 6e4 − 12e3 + 4e6 − 4e5
Λ4 (Fm / m) 4 =
+ 4
+
+
.
24
m
m2
m3
(11)
In particular, prime 5 enters for the first time at k = 4 via the unique class (1, 1, 5, 0) (signed
weight −576, contributing −4e5 /m3 ), prime power 4 enters via (1, 1, 4, 0) (+6e4 /m3 ), and the
composite divisor 6 enters via (1, 1, 6, 0) (+4e6 /m3 ).

8


Table 2: Complete 15-class Smith Normal Form histogram of W = Pσ1 + Pσ2 − Pσ3 − Pσ4 across
all 331,776 quadruples in S44 (certified in exact integer arithmetic by Layer 1 Check C06). Every
matrix has rank(W ) ≤ 3 and exact prime divisor spectrum {2, 3, 5}.
SNF(W )

Rank

Raw count

Signed count

SNF(W )

Rank

Raw count

Signed count

(0, 0, 0, 0)
(1, 0, 0, 0)
(2, 0, 0, 0)
(1, 1, 0, 0)
(1, 2, 0, 0)
(1, 3, 0, 0)
(2, 2, 0, 0)
(1, 1, 1, 0)

0
1
1
2
2
2
2
3

1,272
27,360
432
144,960
13,536
384
264
91,584

+1,272
−3,744
+432
−192
−1,440
+384
+264
+576

(1, 1, 2, 0)
(1, 1, 3, 0)
(1, 1, 4, 0)
(1, 1, 5, 0)
(1, 1, 6, 0)
(1, 2, 2, 0)
(2, 2, 2, 0)
Total

3
3
3
3
3
3
3
≤3

40,320
4,608
1,728
576
1,152
3,456
144
331,776

+8,064
−4,608
+1,728
−576
+1,152
−3,456
+144
0

Proof. The exhaustive integer SNF computation over all 13,824 S4 -reduced triples (σ2 , σ3 , σ4 ) ∈ S43
is certified in exact integer arithmetic (zero floating-point operations) by Check C06 of our Layer-1
verifier verify qft rank1 k4 nonppt6d.py, yielding all 15 classes in Table 2. Notice that the
rank-0 and rank-1 rows independently match Theorem 2.1 by hand: 1272/576 = 53/24 = LQFT
,
4
−3744/576 = −13/2 = S1 (4), and 432/576 = 3/4 = S2 (4).
To deduce (11) by hand from Table 2, recall the elementary divisor identities for every m ≥ 1:
gcd(m, 2) = 1 + e2 ,

gcd(m, 3) = 1 + 2e3 ,

gcd(m, 5) = 1 + 4e5 ,

gcd(m, 6) = 1 + e2 + 2e3 + 2e6 ,

2

gcd(m, 2) = 1 + 3e2 ,

gcd(m, 4) = 1 + e2 + 2e4 ,

gcd(m, 2)3 = 1 + 7e2 .

Substituting these into (1) with (4!)2 = 576 and grouping by m− rank(W ) gives:
53
 Rank 0 (m0 ): 1272/576 = 24
.


3
 Rank 1 (m−1 ): −3744 + 432(1 + e2 ) /576 = (−3312 + 432e2 )/576 = − 23
4 + 4 e2 .

 Rank 2 (m−2 ): −192 − 1440(1 + e2 ) + 384(1 + 2e3 ) + 264(1 + 3e2 ) /576 = (−984 − 648e2 +
41
768e3 )/576 = − 24
− 98 e2 + 43 e3 .
 Rank 3 (m−3 ): Expanding the eight rank-3 rows of Table 2 gives

576 + 8064(1 + e2 ) − 4608(1 + 2e3 ) + 1728(1 + e2 + 2e4 ) − 576(1 + 4e5 )

+ 1152(1 + e2 + 2e3 + 2e6 ) − 3456(1 + 3e2 ) + 144(1 + 7e2 ) /576

= 3024 + 1584e2 + 3456e4 − 6912e3 + 2304e6 − 2304e5 /576
21 11
+ e2 + 6e4 − 12e3 + 4e6 − 4e5 .
=
4
4
Because every row of W sums to 0, rank(W ) ≤ 3, so no m−4 term exists. As
 independent
consistency checks, (11) vanishes identically at m = 1, 2, 3 (as required since m
4 = 0), satisfies
√
√
exact Hodge duality ∥Λ4 (Fm / m)∥44 = ∥Λm−4 (Fm / m)∥44 at m = 4 (1), m = 5 (1), m = 6

−11 with direct evaluation of all m 2 DFT minors for
( 34 ), and m = 7 ( 67
49 ), and agrees to < 10
4
401
421
2230
m = 4, . . . , 11 (including m = 8 : 256
, m = 9 : 14
9 , m = 10 : 250 , and m = 11 : 1331 ).
Corollary 3.2 (Zero-Resurgence Strict Parity Drops for Every Even m = 2t ≥ 8). In contrast to
k = 3 (where prime-3 resurgence reverses the drop at m = 14 → 15 [3]), the quartic exterior QFT
potential rises at m = 6 → 7 ( 34 < 67
49 ) and thereafter exhibits a strict, zero-resurgence parity drop
at every even dimension m = 2t ≥ 8:
√
√
4
4
Λ4 (F2t / 2t) 4 > Λ4 (F2t+1 / 2t + 1) 4
(∀ t ≥ 4).
(12)
9


Proof. At t = 4 (m = 8 → 9), (11) yields
√ 4
√ 4
401 14
25
Λ4 (F8 / 8) 4 − Λ4 (F9 / 9) 4 =
−
=
> 0.
256
9
2304
Now let t ≥ 5, set m = 2t ≥ 10 (even, so e2 = 1 and e6 = e3 ) and u = 2t + 1 ≥ 11 (odd, so
e2 = e4 = e6 = 0). We bound the even value below and the odd value above uniformly across all
residue classes modulo 60:

8
 Uniform even lower bound (t ≥ 5): In (11) at m = 2t, the e3 -contribution is e3 4/3
−
=
2
3
4t
8t
e3 t−3
≥
0
(since
t
≥
5),
while
+6e
≥
0
and
−4e
≥
−4.
Combining
the
remaining
terms
gives
4
5
3t3
√
53
1
5
17
4
+ 3.
Λ4 (F2t / 2t) 4 ≥ LBeven (t) :=
−
−
2
24 2t 24t
2t
 Uniform odd upper bound (u = 2t + 1 ≥ 11): In (11) at u, −4e5 ≤ 0 and the e3 -contribution is
e3 3u4 2 − u123 = e3 4u−36
≥ 0 (since u ≥ 11 > 9), which is maximized at e3 = 1. Hence
3u3

√
53 23
27
3
4
−
− 2 − 3.
Λ4 (Fu / u) 4 ≤ UBodd (u) :=
24 4u 8u
4u
Clearing the positive denominator 24t3 (2t + 1)3 yields an exact degree-5 polynomial identity:

24t3 (2t + 1)3 LBeven (t) − UBodd (2t + 1) = 72t5 − 286t4 − 159t3 − 18t2 + 55t + 12
=: P5 (t).
Substituting t = s + 5 (s ≥ 0) produces strictly positive coefficients throughout:
P5 (s + 5) = 72s5 + 1514s4 + 12121s3 + 44697s2 + 69950s + 26212 > 0

(∀ s ≥ 0),

(13)

proving (12) unconditionally for every t ≥ 4.
Remark 3.3. Across all m ≥ 4, the quartic QFT exterior potential (11) also remains strictly above
Q3
CC Q
the column-wise complex 2-design benchmark 4!4 3j=0 (1−j/m) = 256
j=0 (1−j/m), approaching
125
LQFT

4
the asymptotic ratio 256/125
= 6625
6144 ≈ 1.0783 (Figure 2).

4

Sharp 6D Tangent-Cubic Floor and 2.4× Deeper Non-PPT Stability on Herm+ (Sym2 (C3 ))

We now turn to Open Problem 7.3 of [3] on the symmetric qutrit cubic determinant functional [1]

ΦC (M ) := 81 − 9 Tr(M 2 ) + 2 Tr(M 3 ) + 2 Tr (M T2 )3
defined on the convex set A+ := {M ∈ Herm+ (Sym2 (C3 )) : Tr2 (M ) = 3I3 }, where M T2 denotes
the partial transpose on the second qutrit [5, 4]. Writing Miso := 23 PSym2 (C3 ) ∈ A+ , H := M −Miso ,
and r := ∥H∥F , Theorem 5.1(1) of [3] established the exact centered cubic identity

243
9
= r2 + 2 Tr(H 3 ) + 2 Tr (H T2 )3 ,
(14)
4
2
P
together with H T2 |Ω⟩ = 0 (where |Ω⟩ = √13 3j=1 |jj⟩), Tr(H) = Tr(H T2 ) = 0, and ∥H T2 ∥F = r.
The prior proof in [3] bounded 2 Tr(H 3 ) globally via the dimension-blind Cauchy–Schwarz
inequality Tr(M 3 ) ≥ Tr(M 2 )2 / Tr(M ), which gave 2 Tr(H 3 ) ≥ (−3+ 92 r2 )r2 (losing − 23 r2 in Tr(H 3 )
as r → 0) and consequently reached only M T2 ⪰ − 18 I9 and the unrestricted lower ball r ≤ 1.1045.
27
The breakthrough below combines the exact six-dimensional zero-sum spherical bound on r2 ≤ 10
27
2
with the large-radius Cauchy–Schwarz / tangent-cubic floor on r ≥ 10 , raising the global floor of
Tr(H 3 )/r2 from − 32 to the sharp constant − 56 .
ΦC (M ) −

10


√
Figure 2: (a) Exact prime-{2, 3, 5} law (11) for ∥Λ4 (Fm / m)∥44 (m = 4, . . . , 18), highlighting
prime-5 dimensions (5 | m), the initial rise 6 → 7, permanent parity drops starting at 8 → 9, and
the column-wise 2-design bound. (b) Exact parity drops Λ4 (2t) − Λ4 (2t + 1) versus the uniform
3
strictly positive lower bound P5 (t)/(24t3 (2t+1)3 ) (t ≥ 5) and leading asymptote 8t
(Corollary 3.2).
Theorem 4.1 (Universal 6D Tangent-Cubic Floor and 2.4× Deeper Non-PPT Stability). Let
M ∈ Herm+ (Sym2 (C3 )) satisfy Tr(M ) = 9, and set H := M − 32 PSym2 (C3 ) and r := ∥H∥F .
(1) (Sharp Universal 6D Cubic Floor) Without any partial-trace or partial-transpose assumption,
6
(15)
Tr(H 3 ) ≥ − r2 ,
5
with equality attained at H = 0 and sharply at the rank-5 Bell-orthogonal boundary state
27
81
MΩ⊥ := 59 (PSym2 (C3 ) − |Ω⟩⟨Ω|), which has r2 = 10
and Tr(H 3 ) = − 25
= − 65 · 27
10 .
(2) (2.4× Deeper Non-PPT Stability Slab) For every (possibly entangled) M ∈ A+ satisfying
3
M T2 ⪰ −cI9 with 0 ≤ c ≤ 10
,


3
243
≥
− 2c r2 ≥ 0,
(16)
ΦC (M ) −
4
5
3
with strict positivity ΦC (M ) > 243
4 for every M ̸= Miso across the entire range 0 ≤ c ≤ 10 .

(3) (33% Wider Unrestricted Lower Stability Ball) With no constraint on M T2 whatsoever,
every M ∈ A+ satisfies ΦC (M ) ≥ 243
4 whenever
(6D)

r ≤ r−

:=

9/2
√8 + √6
30
14

≈ 1.46859

(17)

(6D)

(strictly for 0 < r < r− ), rationally certified on r ≤ 405
277 ≈ 1.46209, shrinking the remaining
unrestricted open annulus conservatively from (1.1045, 6.1116) to (1.4685, 6.1116).
Proof. Proof of (1). Let x1 , . . . , x6 ∈ R P
be the six eigenvalues
on Sym2 (C3 ). Since M ⪰ 0
P6 of H
6
3
and Tr(M ) = 9, they satisfy xi ≥ − 2 , i=1 xi = 0, and i=1 x2i = r2 . We split at the exact
critical radius r2 = 27
10 :
P6
 Small-radius spherical regime (r2 ≤ 27
): Over the zero-sum sphere {x ∈ R6 :
i=1 xi =
10
P6
2
2
2
0, i=1 xi = r }, the Lagrange stationarity equation 3xi = P
λxi + µ forces at most two distinct
values (a with multiplicity p, b with multiplicity 6−p), giving 6i=1 x3i = ± √ 6−2p r3 , minimized
6p(6−p)

11


q
at p = 1 (x1 = − 56 r, x2 = · · · = x6 = √130 r):
3

Tr(H ) =

6
X

x3i

i=1

since


√4
30

2

16 27
36
· 27
10 = 30 · 10 = 25 =

4
4
≥ − √ r3 ≥ − √
30
30

r

27 2
6
r = − r2 ,
10
5

(18)


6 2
5 .

27
 Large-radius regime (r2 ≥ 10
): Because xi ≥ − 23 for every i = 1, . . . , 6, the tangent cubic
polynomial satisfies


3
3 2
9
81
27
xi +
xi −
= x3i + x2i −
xi +
≥ 0.
2
10
10
100
200
P
27
81
3
Summing over i = 1, . . . , 6 and using 6i=1 xi = 0 and 6 · 200
= 100
= 10
· 27
10 yields

Tr(H 3 ) ≥ −

81
9
3
6
9 2
r −
≥ − r2 − r2 = − r2 .
10
100
10
10
5

Notice also the exact square identity comparing the prior Cauchy–Schwarz bound Tr(H 3 )/r2 ≥
2
− 23 + r9 against this tangent-cubic lower bound:

 

3 r2
9
81
(10r2 − 27)2
− − −
=
≥ 0.
− +
2
9
10 100r2
900r2
Thus Cauchy–Schwarz already dominates the tangent-cubic curve for all r2 > 27
10 and meets it
27
6
2
6
tangentially at r = 10 (with value − 5 ), while the R spherical bound (18) strictly dominates
3
6
Cauchy–Schwarz throughout 0 < r2 < 27
10 and raises the global floor from − 2 to − 5 . Moreover,
27
2
3
the tangent-cubic sum immediately characterizes equality at r = 10 : Tr(H ) = − 65 r2 holds iff
3
3 ×5
every xi ∈ {− 32 , 10
}, uniquely forcing spectrum (− 32 )×1 , ( 10
) !
3 ×5
Equality
holds at MΩ⊥ , whose centered eigenvalues on Sym2 (C3 ) are (− 23 )×1 and ( 10
) , satisfying
P
9
27
27
27
81
6 2
9
3
2
xi = 0, r = 4 + 5 · 100 = 10 , and Tr(H ) = − 8 + 5 · 1000 = − 25 = − 5 r .
P
P
Proof of (2). Let y1 , . . . , y8 be the eigenvalues of H T2 ||Ω⟩⊥ ( 8j=1 yj = 0, 8j=1 yj2 = r2 ). Since
T2
Miso
||Ω⟩⊥ = 34 I8 and M T2 ⪰ −cI9 , every yj ≥ −( 34 + c), so summing yj2 (yj + 34 + c) ≥ 0 gives
2
2 Tr((H T2 )3 ) ≥ −( 32 + 2c)r2 . Combining this with 2 Tr(H 3 ) ≥ − 12
5 r from (1) inside (14) yields in
one line:


243
9 12 3
3
2
3
ΦC (M ) −
≥
−
− − 2c r =
− 2c r2 ≥ 0
(∀ c ≤ 10
).
4
2
5
2
5
3
At c = 10
, equality with r > 0 requires both Tr(H 3 ) = − 56 r2 (forcing H to have spectrum
3 ×5
9
(− 23 )×1 , ( 10
) , hence r2 = 27
∈ Sym2 (C3 )) and
10 and M = 5 (PSym2 − |ψ⟩⟨ψ|) for a unit vector |ψ⟩
P
21
21
yj ∈ {0, − 20
} for all j = 1, . . . , 8 (since yj2 (yj + 20
) = 0), which contradicts 8j=1 yj = 0 unless
T2 ⪰ − 3 I .
every yj = 0 (r = 0). Hence ΦC (M ) > 243
4 strictly for every M ̸= Miso with M
10 9
Proof of (3). Combining the R6 spherical minimum 2 Tr(H 3 ) ≥ − √830 r3 from (18) with the R8

spherical minimum 2 Tr((H T2 )3 ) ≥ − √614 r3 (established in [3]) inside (14) yields

 

243
8
6
2 9
ΦC (M ) −
≥ r
− √ +√
r ,
4
2
30
14
(6D)

which is strictly positive on 0 < r < r− . For a completely rational certificate, observe that


64
32
480
484
22 2
36
5832
5887
29 2
22 29
277
√8
√6
and 14
= 18
30 = 15 = 225 < 225 = 15
7 = 2268 < 2268 = 18 , whence 30 + 14 < 15 + 18 = 90
(6D)

and therefore r−

9/2
> 277/90
= 405
277 ≈ 1.4621.

12


Figure 3: (a) Universal 6D cubic floor Tr(H 3 )/r2 ≥ − 65 achieved by the pointwise maximum of
the R6 spherical bound − √430 r (strictly improving on Cauchy–Schwarz on 0 < r2 < 27
10 ) and the
2

prior Cauchy–Schwarz bound − 32 + r9 of [3] on r2 ≥ 27
10 , together with the tangent-cubic curve
9
81
− 10
− 100r
meeting
Cauchy–Schwarz
tangentially
at
the
unique rank-5 saturation boundary MΩ⊥
2
27
3
2
(r = 10 ). (b) Non-PPT stability phase diagram on A+ showing the 2.4× deeper slab c ≤ 10
and
(6D)

the 33% wider unrestricted ball r < r−
Theorem 4.1).

5

405
≈ 1.46209,
≈ 1.46859 (rationally certified on r ≤ 277

Five-Layer Verification Architecture

All computational and formal artifacts are archived publicly under the MIT license1 and organized
in five independent verification layers:
Layer 1. AST-Pure Exact Q/Z Verifier (verify_qft_rank1_k4_nonppt6d.py): Self-audits its own
AST (C01: 0 floating-point literals, 0 complex, 0 ast.Div) and executes 16 exact rational/integer checks (C01–C16): direct 7-shape rank-1 enumeration for k = 2, . . . , 5 (C02),
power-series collapse to degree 15 (C03), universal parity jump positivity (C04), (2, 2, 1)
three-matching cancellation (C05), exhaustive 13,824-triple S44 integer SNF histogram
(C06), closed-form vs. SNF agreement for m = 1, . . . , 120 (C07), P5 (s + 5) positivity and
3
residue-class bounds (C08–C09), Hodge duality (C10), 6D tangent-cubic floor and c ≤ 10
405
2
closure (C11–C13), rational lower-ball certificate 277 (C14), exact −k /e double cancellation brackets (C15), and column-wise 2-design dominance (C16), emitting a SHA-256
MANIFEST.json.
Layer 2. Zero-Import Constructive Lean 4.36.0 Formalization (lean/QftRank1K4NonPPT6D.lean):
36 standalone theorems (t01–t36) compiled with -DwarningAsError=true and #print
axioms audited on every theorem (0 sorryAx, 0 Classical.choice), certifying the 7shape collapse, (2, 2, 1) cancellation, exact −2k 2 asymptotic cancellation, all 15-class
SNF reductions, shifted polynomial P5 (s + 5) > 0 for every t ≥ 5, the 6D tangent-cubic
3
405
identity and crossover, c ≤ 10
, and r ≤ 277
.
Layer 3. Adversarial pytest Suite (tests/test_adversarial.py): Independently verifies direct
√
complex DFT minor sums ∥Λ4 (Fm / m)∥44 for m = 4, . . . , 11 to < 10−11 , exact parity
drops for t = 4, . . . , 200, 2,000 random PSD Sym2 (C3 ) matrices (testing Tr(H 3 ) ≥ − 65 r2
near MΩ⊥ ) plus 400 U(3)-rotated convex combinations in A+ , all manuscript table/figure
decimals, and Lean source integrity.
Layer 4. Publication Figures (scripts/generate_figures.py): Generates Figures 1–3 at 300 DPI
1

https://github.com/lluiseriksson/qft-second-order-euler-parity-k4-prime5-nonppt-6d

13


with every numeric label formatted directly from exact rational or numerical computations.
Layer 5. Self-Contained Manuscript (paper/main.tex): Compiled via four passes of pdflatex
and bibtex with zero warnings and zero overfull boxes.

6

Open Problems

Open Problem 6.1 (Exact Rank-2 (1/m2 ) Generating Functions and First Appearance of
Prime 3). Theorem 2.1 resolves the complete 1/m coefficient for all k ≥ 2 and shows that only
primes dividing 2 appear at order 1/m, whereas prime 3 enters at order 1/m2 for k = 3 and k = 4
via (1, 3, 0, . . . , 0). Can the rank-2 integer matrices W = Pσ1 + Pσ2 − Pσ3 − Pσ4 be classified into
finitely many bipartite templates for all k ≥ 3, yielding closed-form Euler generating functions for
the 1/m2 coefficients (and testing whether any prime p ≥ 5 can appear at order 1/m2 )?
Open Problem 6.2 (Quintic Exterior QFT (k = 5) and the Prime-7 Threshold). The exact SNF
prime spectra are {2} for k = 2, {2, 3} for k = 3, and {2, 3, 5} for k = 4 (Theorem 3.1). Because
det(W4×4 ) can reach 7 or 8 for k = 5 (1203 = 1,728,000 S5 -reduced triples), does prime 7 survive
√
signed cancellation in S54 to enter the 1/m4 coefficient of ∥Λ5 (Fm / m)∥44 , and what is the maximal
prime pmax (k) surviving in Sk4 as k → ∞?
3
Open Problem 6.3 (Closing the Remaining Non-PPT Annulus (1.4685, 6.1116) Below − 10
I9 ).
243
3
T
2
Theorem 4.1 proves ΦC (M ) ≥ 4 on A+ for every entangled state with M
⪰ − 10 I9 and
unconditionally outside the open annulus r ∈ (1.4685, 6.1116). Can the joint spectral coupling
between Tr(H 3 ) and Tr((H T2 )3 ) (beyond independent eigenvalue bounds on H and H T2 ) close the
remaining annulus all the way down to the global floor M T2 ⪰ −3I9 ?

References
[1] Lluis Eriksson. Complex John–Barthe whitening, partial-transpose Bell deflation for fermionic
Slater entropy and SIC-POVMs, and double-Hadamard QFT optimality on λk (U(m)). AIRR
Science, 2026. Record ARR-2026-632G3K0RK98DHA7N, https://airr.science/papers/
ARR-2026-632G3K0RK98DHA7N/.
[2] Lluis Eriksson. John–Barthe whitening, unconditional Schur–Welch extremality of spherical 4designs on real grassmannians, and divergent non-Hadamard ceilings on higher exterior powers.
AIRR Science, 2026. Record ARR-2026-5PBHMV9QJA926VW1, https://airr.science/
papers/ARR-2026-5PBHMV9QJA926VW1/.
[3] Lluis Eriksson. Smith normal form arithmetic of exterior quantum fourier transforms, asymp1
totic 2e
design optimality, universal Dyson β-trichotomy, and quaternionic flat-minor ceilings.
AIRR Science, 2026. Record ARR-2026-5R04X3HBBG8HNAF8, https://airr.science/
papers/ARR-2026-5R04X3HBBG8HNAF8/.
[4] Michal Horodecki, Pawel Horodecki, and Ryszard Horodecki. Separability of mixed states:
necessary and sufficient conditions. Physics Letters A, 223(1–2):1–8, 1996.
[5] Asher Peres. Separability criterion for density matrices. Physical Review Letters, 77(8):1413–
1415, 1996.
[6] Joseph M. Renes, Robin Blume-Kohout, A. J. Scott, and Carlton M. Caves. Symmetric informationally complete quantum measurements. Journal of Mathematical Physics, 45(6):2171–
2180, 2004.
[7] A. J. Scott. Tight informationally complete quantum measurements. Journal of Physics A:
Mathematical and General, 39(43):13507–13530, 2006.

14

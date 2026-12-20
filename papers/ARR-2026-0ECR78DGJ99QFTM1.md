# Exact Cyclic Sum, Majorization, and Lorentzian-Cone Deficit Geometry: Shapiro Cyclic Sums and Integer Refutations (n=14, 25), Karamata-Muirhead-Birkhoff SOS Towers, Aczel-Bellman-Popoviciu Lorentzian Cones, Rado-Popoviciu Mean Gaps, and Vasc-Schur-Motzkin Positivity Certificates

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0ECR78DGJ99QFTM1/](https://airr.science/papers/ARR-2026-0ECR78DGJ99QFTM1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0ECR78DGJ99QFTM1/ARR-2026-0ECR78DGJ99QFTM1-v1.pdf](https://airr.science/papers/ARR-2026-0ECR78DGJ99QFTM1/ARR-2026-0ECR78DGJ99QFTM1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0ECR78DGJ99QFTM1` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Algebraic Inequalities, Formal Verification
- **Keywords:** Shapiro cyclic inequality, Nesbitt inequality, Karamata majorization, Muirhead partition lattice, doubly stochastic contraction, Aczel Lorentzian inequality, Bellman reverse triangle inequality, Popoviciu inequality, Rado incremental AM-GM, Vasc quartic inequality, Schur degree-4 inequality, Motzkin Hilbert-17 polynomial
- **AIRR-RATING-1.4 Screening:** 5.37/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260ecr78dgj99qftm1.v1](https://n2t.net/ark:/77985/a1arr20260ecr78dgj99qftm1.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Cyclic Sum, Majorization, and Lorentzian-Cone Deficit Geometry: Shapiro Cyclic Sums and Integer Refutations (n=14, 25), Karamata-Muirhead-Birkhoff SOS Towers, Aczel-Bellman-Popoviciu Lorentzian Cones, Rado-Popoviciu Mean Gaps, and Vasc-Schur-Motzkin Positivity Certificates. AIRR.SCIENCE, ARR-2026-0ECR78DGJ99QFTM1 (v1). https://airr.science/papers/ARR-2026-0ECR78DGJ99QFTM1/

```bibtex
@article{arr_2026_0ecr78dgj99qftm1,
  author  = {Lluis Eriksson},
  title   = {{Exact Cyclic Sum, Majorization, and Lorentzian-Cone Deficit Geometry: Shapiro Cyclic Sums and Integer Refutations (n=14, 25), Karamata-Muirhead-Birkhoff SOS Towers, Aczel-Bellman-Popoviciu Lorentzian Cones, Rado-Popoviciu Mean Gaps, and Vasc-Schur-Motzkin Positivity Certificates}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0ECR78DGJ99QFTM1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0ECR78DGJ99QFTM1/},
}
```

## Abstract

Classical inequalities across cyclic rational sums, discrete majorization, indefinite Lorentzian quadratic forms, incremental mean gaps, and ternary nonnegative polynomials are customarily established through disparate analytic tools: convexity, calculus, Lagrange multipliers, or compactness arguments. We unify five classical pillars under a single division-free polynomial sum-of-squares (SOS) and exact integer-witness framework, formalized standalone in zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms only) across 26 audited theorems and cross-verified by an AST-audited zero-float SymPy and pytest suite. Specifically: (1) for Shapiro's cyclic sum S_n(x) = sum x_i/(x_{i+1}+x_{i+2}), we give exact cleared SOS identities with equality biconditionals for n=3,4,5, universal all-N Lagrange-Cauchy-Schwarz, and kernel-decided strictly positive integer refutations at both sharp failure thresholds n=14 (even) and n=25 (odd); (2) we prove universal all-N Karamata Abel-summation majorization, Robin Hood T-transform quadratic/cubic deficits, complete degree-3 and degree-4 Muirhead partition lattices, all-N Chebyshev rearrangement, and a universal all-N doubly-stochastic L^2 contraction identity; (3) we derive universal all-N Aczel Lorentzian-cone SOS and direct uncancelled bounds, all-N Bellman Minkowski-Lorentz reverse triangle inequalities, rational Pythagorean Lorentz-boost invariance, and the two-term (N=1) conjugate-exponent (p=3, q=3/2) Popoviciu Lorentzian-Holder factorization; (4) we certify Rado (n=3,4) additive and Popoviciu (n=3,4) multiplicative incremental AM-GM tower deficits with exact equality biconditionals; and (5) we establish Vasc's global real 3-square cyclic SOS together with its exact heptagon-curve factorization 7(t^2+3)(t^3+t^2-2t-1)^2 vanishing at 2*cos(2k*pi/7), global real degree-4 Schur 2-square SOS, Motzkin's Hilbert-17 3-square multiplier certificate with exact zero locus {(+-1, +-1)}, and the Choi-Lam sextic (via a degree-18 cubic AM-GM SOS) plus all-N cyclic Laplacian cone.

## Full Text

AIRR.SCIENCE · ARR-2026-0ECR78DGJ99QFTM1 v1 [Algebraic Inequalities] 7 Dec 2026

Exact Cyclic Sum, Majorization, and Lorentzian-Cone
Deficit Geometry:
Shapiro Cyclic Sums and Integer Refutations (n = 14, 25), Karamata–Muirhead–Birkhoff
SOS Towers, Aczél–Bellman–Popoviciu Lorentzian Cones, Rado–Popoviciu Mean Gaps, and
Vasc–Schur–Motzkin Positivity Certificates
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
Classical inequalities across cyclic rational sums, discrete majorization, indefinite Lorentzian
quadratic forms, incremental mean gaps, and ternary nonnegative polynomials are customarily established through disparate analytic tools: convexity, calculus, Lagrange multipliers, or
compactness arguments. We unify five classical pillars under a single division-free polynomial
sum-of-squares (SOS) and exact integer-witness framework, formalized standalone in zero-Mathlib
Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms only) across 26 audited theorems
and cross-verified by an AST-audited
zero-float SymPy and pytest suite. Specifically: (1) for
Pn
Shapiro’s cyclic sum Sn (x) = i=1 xi /(xi+1 + xi+2 ), we give exact cleared SOS identities with
equality biconditionals for n = 3, 4, 5, universal all-N Lagrange–Cauchy–Schwarz, and kerneldecided strictly positive integer refutations at both sharp failure thresholds n = 14 (even) and
n = 25 (odd); (2) we prove universal all-N Karamata Abel-summation majorization, Robin Hood
T -transform quadratic/cubic deficits, complete degree-3 and degree-4 Muirhead partition lattices,
all-N Chebyshev rearrangement, and a universal all-N doubly-stochastic L2 contraction identity;
(3) we derive universal all-N Aczél Lorentzian-cone SOS and direct uncancelled bounds, all-N
Bellman Minkowski–Lorentz reverse triangle inequalities, rational Pythagorean Lorentz-boost invariance, and the exact conjugate-exponent (p = 3, q = 3/2) Popoviciu Lorentzian–Hölder factorization; (4) we certify Rado (n = 3, 4) additive and Popoviciu (n = 3, 4) multiplicative incremental
AM–GM tower deficits with exact equality biconditionals; and (5) we establish Vasc’s global real
3-square cyclic SOS together with its exact heptagon-curve factorization 7(t2 + 3)(t3 + t2 − 2t − 1)2
vanishing at 2 cos(2kπ/7), global real degree-4 Schur 2-square SOS, Motzkin’s Hilbert-17 3-square
multiplier certificate with exact zero locus {(±1, ±1)}, and the Choi–Lam sextic plus all-N cyclic
Laplacian cone.

Keywords: Shapiro cyclic inequality; Karamata majorization; Muirhead partition lattice; doublystochastic L2 contraction; Aczél–Bellman Lorentzian cone; Rado–Popoviciu mean gaps; Vasc quartic
inequality; Motzkin Hilbert-17 certificate; Lean 4 formal verification.

1

Introduction

Inequalities in real algebra and combinatorics often reveal far sharper structural geometry when
rewritten as exact polynomial deficit identities rather than existential nonnegativity claims. Whenever a cleared deficit D(x) decomposes explicitly into a sum of squares weighted by strictly positive
cone factors, three rewards follow simultaneously: (i) the proof becomes completely division-free and
algebraic over Z, hence valid over every commutative ring and immediately liftable to R; (ii) the
equality locus is exposed transparently as the common zero set of the squared linear or quadratic
forms; and (iii) the entire argument can be checked mechanically inside a minimal proof-assistant
kernel with zero external library dependencies.

1


In this work we construct and formally verify a cohesive 26-theorem corpus spanning five classical
inequality domains whose algebraic deficit structures interlock tightly:
1. Shapiro cyclic sums and sharp integer refutations (Section 2): Nesbitt (n = 3) [17],
Mordell–Shapiro (n = 4) [14], Shapiro (n = 5) [19, 14], all-N Lagrange–Cauchy–Schwarz, and
exact strictly positive integer refutations at both sharp failure thresholds n = 14 (even, shifted
from Troesch [20]) and n = 25 (odd, shifted from Daykin [9]; cf. Malcolm [12]), matching the
exact validity boundary established by Troesch [21] and Bushell–McLeod [6].
2. All-N Karamata, Muirhead, Chebyshev, and doubly-stochastic contraction towers
(Section 3): Karamata’s discrete Abel-summation majorization [11], Hardy–Littlewood–Pólya
Robin Hood T -transform quadratic and cubic deficits [10, 13], complete degree-3 and degree-4
Muirhead partition lattices [16], all-N Chebyshev rearrangement, and a universal all-N doublystochastic L2 variance contraction identity (cf. Birkhoff [3]).
3. All-N Aczél–Bellman–Popoviciu Lorentzian cones (Section 4): Aczél’s hyperbolic-cone
Cauchy–Schwarz deficit [1] in both cleared all-N SOS and direct uncancelled forms, Bellman’s
Minkowski–Lorentz reverse triangle law [2], rational Pythagorean Lorentz-boost covariance,
and Popoviciu’s [18] two-term (N = 1) conjugate-exponent (p = 3, q = 3/2) Lorentzian–Hölder
factorization.
4. Rado and Popoviciu incremental AM–GM towers (Section 5): Exact squared factorizations with biconditional equality loci for the additive Rado (n = 3, 4) and multiplicative
Popoviciu (n = 3, 4) incremental mean gaps [10, 4, 5].
5. Vasc–Schur–Motzkin–Choi–Lam positivity cones (Section 6): Vasc’s (Cîrtoaje [8])
global real quartic 3-square cyclic SOS and its non-equilateral heptagon zero curve P7 (t) =
t3 + t2 − 2t − 1, global real degree-4 Schur 2-square SOS [10], Motzkin’s Hilbert-17 multiplier
certificate [15], and the Choi–Lam sextic [7] paired with the universal all-N cyclic Laplacian
cone.
Every theorem is formalized in standalone zero-Mathlib Lean 4.36.0 (lean/ShapiroKaramataAc
zelVascGeometry.lean) with -DwarningAsError=true, zero sorry, and core axioms only (propext,
Classical.choice, Quot.sound), paired with an AST-audited zero-division SymPy and pytest test
suite (scripts/verify_zero_float.py, tests/test_cyclic_majorization_geometry.py). Section 7
details the exact scope boundary and real-extension lifting.

2

Shapiro Cyclic Sums (n = 3, 4, 5) and Strictly-Positive Refutations
(n = 14, 25)

For positive real (or integer) tuples x = (x1 , . . . , xn ) with cyclic indices xn+1 = x1 , xn+2 = x2 , the
Shapiro cyclic sum [19] is
n
X
xi
Sn (x) =
.
x
+ xi+2
i=1 i+1
Shapiro conjectured Sn (x) ≥ n/2 for all n ≥ 3. After decades of work by Mordell [14], Daykin [9],
Malcolm [12], Troesch [20, 21], and Bushell–McLeod [6], the complete validity threshold is known:
Sn (x) ≥ n/2 holds for all even n ≤ 12 and all odd n ≤ 23, and fails for all even n ≥ 14 and all odd
n ≥ 25.
Theorem 1 (Nesbitt n = 3 Exact SOS). (nesbitt_n3_exact_sos) For all a, b, c > 0,


2 a(a + b)(c + a) + b(b + c)(a + b) + c(c + a)(b + c) − 3(a + b)(b + c)(c + a)
= (a + b)(a − b)2 + (b + c)(b − c)2 + (c + a)(c − a)2 ≥ 0,
with equality if and only if a = b = c. Dividing by 2(a+b)(b+c)(c+a) > 0 yields S3 (a, b, c) ≥ 3/2 [17].
2


Theorem 2 (Mordell–Shapiro n = 4 SOS). (mordell_shapiro_n4_cauchy_schwarz_sos) For all a, b, c, d,
(a + b + c + d)2 − 2 a(b + c) + b(c + d) + c(d + a) + d(a + b) = (a − c)2 + (b − d)2 ≥ 0,


with equality if and only if a = c and b = d. For a, b, c, d > 0, combining this with Cauchy–Schwarz
P
P
(Theorem 4) in the form S4 (x) cyc xi (xi+1 + xi+2 ) ≥ ( 4i=1 xi )2 certifies S4 (x) ≥ 2 [14].
Theorem 3 (Shapiro n = 5 All-Pairs SOS). (shapiro_n5_all_pairs_sos) Setting S =
P
Q = 5i=1 xi (xi+1 + xi+2 ) (indices mod 5),
4S 2 − 10Q =

X

P5

i=1 xi

and

(xi − xj )2 ≥ 0,

1≤i<j≤5

with equality if and only if x1 = x2 = x3 = x4 = x5 . Together with Cauchy–Schwarz S5 (x)Q ≥ S 2 ,
this certifies S5 (x) ≥ 5/2 for all positive 5-tuples.
Theorem 4 (All-N Lagrange–Cauchy–Schwarz SOS). (all_N_weighted_cauchy_schwarz_lagrange) For every
N ∈ N and arbitrary sequences u, v : N → Z,
N
X
i=1

!

u2i

N
X
i=1

!

vi2

−

N
X

!2

ui vi

=

i=1

X

(ui vj − uj vi )2 ≥ 0.

1≤i<j≤N

To refute Shapiro’s inequality strictly inside the positive orthant Zn>0 (avoiding zero entries on the
boundary), we shift the classic boundary tuples of Troesch [20] (n = 14, scaled by 100 and shifted
by +1) and Daykin [9] (n = 25, scaled by 5 and shifted by +1) and evaluate the exact division-free
cross-multiplied integer sum (Pn , Qn ) representing Sn (w) = Pn /Qn via pure structural recursion in
the Lean 4 kernel (shapiroSumExact).
Theorem 5 (Sharp Even Threshold Refutation n = 14). (shapiro_n14_strictly_positive_refutation) For
the strictly positive integer 14-tuple
w14 = (1, 4201, 201, 4201, 401, 4101, 501, 3901, 401, 3801, 201, 3801, 1, 4001) ∈ Z14
>0 ,
its exact cyclic sum S14 (w14 ) = P14 /Q14 satisfies Q14 > 0 and P14 < 7 Q14 (numerically S14 (w14 ) ≈
6.999999066 < 7).
Theorem 6 (Sharp Odd Threshold Refutation n = 25). (shapiro_n25_strictly_positive_odd_refutation)
For the strictly positive integer 25-tuple
w25 = (1, 426, 1, 506, 1, 601, 71, 646, 206, 581, 296, 466, 321,
356, 316, 261, 301, 181, 291, 116, 291, 61, 311, 16, 356) ∈ Z25
>0 ,
its exact cyclic sum S25 (w25 ) = P25 /Q25 satisfies Q25 > 0 and 2 P25 < 25 Q25 (numerically S25 (w25 ) ≈
12.499521252 < 12.5).

3

Karamata–Muirhead Majorization, Chebyshev, and Stochastic
Contraction

Majorization y ≺ x provides the discrete comparison order governing Schur-convex functions, symmetric monomial means, and Birkhoff stochastic averaging [11, 3, 10, 13]. We certify six algebraic
theorems spanning arbitrary dimension N and complete degree-3 and degree-4 Muirhead lattices.
Theorem 7 (All-N Karamata Abel-Summation Majorization). (all_N_karamata_abel_summation_majori
Pk
Pk
zation) Let N ∈ N and write Sx (k) =
i=1 xi , Sy (k) =
i=1 yi . For any slope sequence c and any
sequences x, y,
N
+1
X


ci (xi − yi ) = cN +1 Sx (N + 1) − Sy (N + 1) +

i=1

N
X


(ck − ck+1 ) Sx (k) − Sy (k) .

k=1

Consequently, if ck+1 ≤ ck and Sy (k) ≤ Sx (k) for all 1 ≤ k ≤ N , and Sx (N + 1) = Sy (N + 1), then
PN +1
PN +1
i=1 ci yi ≤
i=1 ci xi .
3


Theorem 8 (Robin Hood T -Transform Quadratic & Cubic Deficits). (robin_hood_t_transform_quadratic
_cubic_deficit) For u, v ≥ 0, set W = u + v, x′ = ux1 + vx2 , y ′ = vx1 + ux2 . Then
W 2 (x21 + x22 ) − (x′2 + y ′2 ) = 2uv(x1 − x2 )2 ≥ 0,
W 3 (x31 + x32 ) − (x′3 + y ′3 ) = 3uvW (x1 + x2 )(x1 − x2 )2 ,
with the cubic deficit nonnegative whenever x1 + x2 ≥ 0.
Theorem 9 (Muirhead Degree-3 Lattice). (muirhead_degree3_partition_lattice_sos) Writing m300 =
2(x3 + y 3 + z 3 ), m210 = x2 y + xy 2 + y 2 z + yz 2 + z 2 x + zx2 , and m111 = 6xyz, for all x, y, z > 0 the
chain (3, 0, 0) ≻ (2, 1, 0) ≻ (1, 1, 1) [16] satisfies
m300 − m210 = (x + y)(x − y)2 + (y + z)(y − z)2 + (z + x)(z − x)2 ≥ 0,
m210 − m111 = x(y − z)2 + y(z − x)2 + z(x − y)2 ≥ 0,
with equality on either edge if and only if x = y = z.
Theorem 10 (Muirhead Degree-4 Lattice). (muirhead_degree4_partition_lattice_sos) Writing m400 =
P
2(x4 + y 4 + z 4 ), m310 = sym x3 y, m220 = 2(x2 y 2 + y 2 z 2 + z 2 x2 ), and m211 = 2xyz(x + y + z), for
all x, y, z ≥ 0 all three covering edges of (4, 0, 0) ≻ (3, 1, 0) ≻ (2, 2, 0) ≻ (2, 1, 1) satisfy
m400 − m310 =

X

m310 − m220 =

X

m220 − m211 =

X

(x2 + xy + y 2 )(x − y)2 ≥ 0,

cyc

xy(x − y)2 ≥ 0,

cyc

x2 (y − z)2 ≥ 0.

cyc

Theorem 11 (All-N Chebyshev Rearrangement Identity). (all_N_chebyshev_monotone_rearrangement_ident
ity) For every N ∈ N and arbitrary sequences a, b,
N

N
X

ai bi −

N
X

i=1

!

ai

i=1

N
X

!

bi

=

i=1

X

(ai − aj )(bi − bj ),

1≤i<j≤N

which is ≥ 0 whenever (ai −aj )(bi −bj ) ≥ 0 for all 1 ≤ i < j ≤ N , and ≤ 0 whenever (ai −aj )(bi −bj ) ≤
0 for all 1 ≤ i < j ≤ N .
Theorem 12 (All-N Doubly-Stochastic L2 Contraction). (all_N_doubly_stochastic_l2_contraction) Let
N ∈ N and let Pij ≥ 0 (1 ≤ i, j ≤ N ) be an arbitrary nonnegative matrix with constant row and
P
PN
column sums N
j=1 Pij =
i=1 Pij = W . Then for every vector x,
W2

N
X

x2j −

j=1

N
X



N
X


i=1

2

Pij xj  =

N
X

X

Pij Pik (xj − xk )2 ≥ 0.

i=1 1≤j<k≤N

j=1

Proof sketch. Each row satisfies the weighted variance identity ( j Pij )( j Pij x2j ) − ( j Pij xj )2 =
P
P
)2 . Replacing j Pij by W , summing over i = 1, . . . , N , and interchanging
j<k Pij Pik (xj − x
Pk
summation using i Pij = W yields the exact identity without invoking Birkhoff–von Neumann
decomposition.
P

4

P

P

Aczél–Bellman–Popoviciu Lorentzian-Cone Deficits and Boost
Invariance

Replacing the Euclidean inner product with the indefinite Lorentzian signature (+, −, . . . , −) reverses
both Cauchy–Schwarz and the triangle law inside the timelike cone [1, 2, 18]. Throughout this section
we set
A2 =

N
X
i=1

a2i ,

B2 =

N
X
i=1

b2i ,

AB =

N
X

ai bi ,

Q(a) = a20 − A2 ,

i=1

and establish completely algebraic all-N SOS certificates.
4

B(a, b) = a0 b0 − AB,


Theorem 13 (All-N Aczél Lorentzian-Cone SOS). (aczel_all_N_lorentzian_cone_sos) For every N ∈ N,
arbitrary a, b, and a0 , b0 satisfying A2 ≤ a20 ,
A2 B(a, b)2 − Q(a)Q(b) = (b0 A2 − a0 AB)2 + (a20 − A2 )


X

(ai bj − aj bi )2 ≥ 0.

1≤i<j≤N

Moreover, on the future cone (a0 ≥ 0, b0 ≥ 0, A2 ≤ a20 , B2 ≤ b20 ), AB ≤ a0 b0 , i.e., B(a, b) ≥ 0.
Theorem 14 (All-N Uncancelled Direct Aczél Bound). (aczel_all_N_uncancelled_direct_bound) For every
N ∈ N and all a, b, a0 , b0 with A2 ≤ a20 (covering both A2 = 0 and A2 > 0),
(a20 − A2 )(b20 − B2 ) ≤ (a0 b0 − AB)2 .
Theorem 15 (All-N Bellman Minkowski–Lorentz Reverse Triangle). (bellman_all_N_minkowski_lorentz_
triangle) For every N ∈ N and future-cone vectors (a0 , b0 ≥ 0, Q(a) ≥ 0, Q(b) ≥ 0),
Q(a + b) − Q(a) − Q(b) = 2 B(a, b) ≥ 0
certifying

p

Q(a) +

p

Q(b) ≤

p

and

2

4 Q(a)Q(b) ≤ Q(a + b) − Q(a) − Q(b) ,

Q(a + b) [2].

Theorem 16 (Rational Pythagorean Lorentz-Boost Invariance). (lorentz_rational_boost_invariance)
Under the unnormalized rational Lorentz boost (a′0 , a′1 ) = (p2 + q 2 )a0 + 2pqa1 , 2pqa0 + (p2 + q 2 )a1
and identically for (b′0 , b′1 ),
′2
2
2 2 2
2
a′2
0 − a1 = (p − q ) (a0 − a1 ),

a′0 b′0 − a′1 b′1 = (p2 − q 2 )2 (a0 b0 − a1 b1 ),

′2
′2
′2
(a′0 b′0 − a′1 b′1 )2 − (a′2
0 − a1 )(b0 − b1 )

= (p2 − q 2 )4 (a0 b0 − a1 b1 )2 − (a20 − a21 )(b20 − b21 ) .


Theorem 17 (Two-Term (N = 1) Popoviciu (p = 3, q = 3/2) Lorentzian–Hölder Factorization).
3/2
(popoviciu_lorentzian_holder_cubic_sos) Setting bk = yk2 so that bk = yk3 (k = 0, 1) for conjugate Hölder
exponents 1/3 + 2/3 = 1 in the two-term (N = 1) Lorentzian cone [18], for all 0 ≤ a1 ≤ a0 and
0 ≤ y1 ≤ y0 ,


(a0 y02 − a1 y12 )3 − (a30 − a31 )(y03 − y13 )2 = (a0 y1 − a1 y0 )2 a0 y1 (y03 − y13 ) + a1 y0 (y03 − y13 )


+ y0 y1 (a0 y02 − a1 y12 ) ≥ 0.
When a1 > 0, y1 > 0, and y1 < y0 , equality holds if and only if a0 y1 = a1 y0 .

5

Rado and Popoviciu Incremental AM–GM Towers

Writing An and Gn for the arithmetic and geometric means of n positive numbers, Rado’s additive
tower asserts n(An − Gn ) ≥ (n − 1)(An−1 − Gn−1 ) while Popoviciu’s multiplicative tower asserts
(An /Gn )n ≥ (An−1 /Gn−1 )n−1 [10, 4, 5]. Clearing radicals by natural polynomial substitutions produces exact one-line squared factorizations with sharp equality biconditionals.
Theorem 18 (Rado n = 3 Incremental AM–GM). (rado_incremental_amgm_n3_sos) Under a = x6 , b = y 6 ,
c = z 6 (G2 = x3 y 3 , G3 = x2 y 2 z 2 ), for all x, y, z > 0,
z 6 + 2x3 y 3 − 3x2 y 2 z 2 = (z 2 − xy)2 (z 2 + 2xy) ≥ 0,
with equality if and only if z 2 = xy (i.e., c = G2 ).
Theorem 19 (Rado n = 4 Incremental AM–GM). (rado_incremental_amgm_n4_sos) Under d = W 4 ,
G3 = T 4 (G4 = T 3 W ), for all W, T > 0,
W 4 + 3T 4 − 4T 3 W = (W − T )2 (W 2 + 2W T + 3T 2 ) ≥ 0,
with equality if and only if W = T (i.e., d = G3 ).
5


Theorem 20 (Popoviciu n = 3 Incremental AM–GM). (popoviciu_incremental_amgm_n3_sos) Clearing
(A3 /G3 )3 ≥ (A2 /G2 )2 by 108abc > 0 gives, for all a, b, c > 0,
4(a + b + c)3 − 27(a + b)2 c = (a + b − 2c)2 (4a + 4b + c) ≥ 0,
with equality if and only if a + b = 2c (i.e., c = A2 ).
Theorem 21 (Popoviciu n = 4 Incremental AM–GM). (popoviciu_incremental_amgm_n4_sos) Writing
S = a + b + c, clearing (A4 /G4 )4 ≥ (A3 /G3 )3 by 6912abcd > 0 gives, for all S, d > 0,
27(S + d)4 − 256S 3 d = (S − 3d)2 (27S 2 + 14Sd + 3d2 ) ≥ 0,
with equality if and only if S = 3d (i.e., d = A3 ).

6

Vasc–Schur Quartic Cones, Motzkin Hilbert-17, and Choi–Lam
Cones

The boundary between positive semidefinite (PSD) polynomials and sums of squares (SOS) is illuminated by four landmark ternary forms: Vasc’s asymmetric cyclic quartic [8], Schur’s degree-4
form [10], Motzkin’s non-SOS sextic [15], and the Choi–Lam sextic [7].
Theorem 22 (Vasc Quartic Cyclic 3-Square SOS). (vasc_quartic_cyclic_three_square_sos) For ALL
a, b, c ∈ Z (and hence all a, b, c ∈ R, without sign restrictions),
2 (a2 + b2 + c2 )2 − 3(a3 b + b3 c + c3 a) = (a2 − b2 − ab + 2bc − ca)2


+ (b2 − c2 − bc + 2ca − ab)2
+ (c2 − a2 − ca + 2ab − bc)2 ≥ 0.
A striking geometric feature of Vasc’s inequality is that it admits non-equilateral real zeros generated by the regular heptagon! Parameterizing the rational curve (a, b, c) = (t2 + t + 1, 4 − t2 , 2 − t) reveals that all three Vasc linear-quadratic forms share the irreducible cubic factor P7 (t) = t3 +t2 −2t−1,
whose three real roots are 2 cos(2π/7), 2 cos(4π/7), and 2 cos(6π/7).
Theorem 23 (Vasc Heptagon Root Curve). (vasc_heptagon_non_equilateral_root_zero) Along (a, b, c) =
(t2 + t + 1, 4 − t2 , 2 − t) with P7 (t) = t3 + t2 − 2t − 1,
(a2 + b2 + c2 )2 − 3(a3 b + b3 c + c3 a) = 7(t2 + 3) P7 (t)2 ,
and the three Vasc SOS generators factor identically as (t + 5)P7 (t), (2t − 4)P7 (t), and (−3t − 1)P7 (t),
vanishing simultaneously at all three roots r1 ≈ −1.80194, r2 ≈ −0.445042, and r3 ≈ 1.24698 of P7 (t).
Theorem 24 (Global Real Schur Degree-4 SOS). (schur_degree_four_global_two_square_sos) For ALL
x, y, z ∈ Z (and all x, y, z ∈ R, including arbitrary negative values),
4 x2 (x − y)(x − z) + y 2 (y − z)(y − x) + z 2 (z − x)(z − y)


= (2x2 − y 2 − z 2 − xy − xz + 2yz)2 + 3(y − z)2 (x − y − z)2 ≥ 0.
Theorem 25 (Motzkin Hilbert-17 Multiplier Certificate). (motzkin_hilbert17_three_square_multiplier_sos)
For Motzkin’s non-SOS polynomial M (x, y) = x4 y 2 + x2 y 4 − 3x2 y 2 + 1 [15] and ALL x, y ∈ Z (and
R),
(x2 + y 2 ) M (x, y) = x2 y 2 (x2 + y 2 − 2)2 + (x2 y − y)2 + (xy 2 − x)2 ≥ 0.
Consequently M (x, y) ≥ 0 globally (including (0, 0) where M (0, 0) = 1 > 0), and M (x, y) = 0 if and
only if x2 = 1 and y 2 = 1.
Theorem 26 (Choi–Lam Sextic and All-N Cyclic Laplacian Cone). (choi_lam_and_all_N_cyclic_laplac
ian_cone) For all a, b, c, x, y, z ∈ Z, every N ∈ N, and any sequence u : N → Z with cyclic successor

nxt(i) = 1 if i = N + 1 and i + 1 otherwise:
6


1. 2(a3 + b3 + c3 − 3abc) = (a + b + c) (a − b)2 + (b − c)2 + (c − a)2 , hence 3abc ≤ a3 + b3 + c3
whenever a + b + c ≥ 0;


2. 3x2 y 2 z 2 ≤ x4 y 2 + y 4 z 2 + z 4 x2 over all of Z (and R) [7], certified by setting U = x4 y 2 , V = y 4 z 2 ,
W = z 4 x2 (27U V W = (3x2 y 2 z 2 )3 ) in the degree-18 cubic AM–GM SOS identity
2 (U + V + W )3 − 27U V W = (U + V + W ) (U − V )2 + (V − W )2 + (W − U )2


+ 6 W (U − V )2 + U (V − W )2 + V (W − U )2 ≥ 0


and invoking strict monotonicity of t 7→ t3 ;
3.

PN +1

i=1 (ui − unxt(i) )

2 = 2 PN +1 u2 − 2 PN +1 u u
i nxt(i) ≥ 0.
i
i=1
i=1

B. Vasc Deficit on Heptagon Curve

0.5

DVasc (t)/(a2 + b2 + c2 )2

104 Sn (x + ε1)/(n/2) − 1


A. Shapiro Refutation Windows (n = 14, 25)
n = 14 (Troesch)
n = 25 (Daykin)
0
∗
w14 (δ14
≈ 0.290 × 10−3 )

−0.5

∗
w25 (δ25
≈ 2.709 × 10−3 )

−1
0

1

2

3

DVasc (t) = 7(t2 + 3)P7 (t)2 ≥ 0

0.15

0.1

5 · 10−2
r1

0
−1

4

Shift fraction 1000 δ = 1000 ε/ maxi xi

r3

r2

0

1

Curve parameter t

Figure 1: High-precision diagnostic landscapes computed verbatim by compute_fig1_coords.py (35digit mpmath). Panel A: Relative Shapiro excess 104 (Sn (x+ε1)/(n/2)−1) versus shift fraction 1000δ,
∗ ≈ 0.29009 and 1000δ ∗ ≈ 2.7086 together with
showing the negative refutation intervals below 1000δ14
25
the kernel-certified strictly positive integer witnesses w14 and w25 (markers). Panel B: Normalized
Vasc quartic deficit DVasc (t)/(a2 + b2 + c2 )2 along the heptagon rational curve (t2 + t + 1, 4 − t2 , 2 − t),
touching zero quadratically at all three non-equilateral roots rk = 2 cos 2(4 − k)π/7 (k = 1, 2, 3,
ordered r1 < r2 < r3 ) of P7 (t) = t3 + t2 − 2t − 1.

7

Formal Verification Audit, Scope Boundary, and Reproducibility

All 26 theorems are verified in standalone zero-Mathlib Lean 4.36.0 (lean/ShapiroKaramataAczelVascG
eometry.lean) compiled with -DwarningAsError=true and audited 1:1 in lean/AuditAxioms.lean (every
theorem depends solely on Lean 4 core axioms propext, Classical.choice, Quot.sound, or no axioms;
zero sorry, zero native_decide, zero dead private lemmas). Independent exact symbolic verification
is provided by scripts/verify_zero_float.py and tests/test_cyclic_majorization_geometry.py,
both enforced by a strict AST zero-float and zero-division gate banning every / and /= operator,
float/complex literal, negative integer power, and numerical solver. Figure 1 is generated separately
by scripts/compute_fig1_coords.py using 35-digit mpmath precision and pasted verbatim into the
manuscript.
Remark 27 (Scope Boundary and Exact Real-Extension Lifting). The standalone Lean 4.36.0 development works natively over Z (and finite sums over N → Z) with zero Mathlib dependency. Every
algebraic identity in Theorems 1–26 (except the concrete witness evaluations Theorems 5–6, which
are already exact inequalities in Q>0 ⊂ R>0 ) is a universal polynomial identity over Z, hence holds
identically in every commutative ring and in particular over R. Furthermore, every inequality and
equality biconditional proved in Lean relies strictly on ordered-domain reasoning—explicit sums of
7


squares, positive-factor products, positive-factor cancellation (A2 > 0 in Theorem 14 and x2 + y 2 > 0
in Theorem 25), sign extraction from squared bounds (Theorem 13), and strict monotonicity of t 7→ t3
(Theorem 26)—with zero reliance on integer discreteness or topological density, so every formalized
theorem lifts directly to any ordered field including R. Conversely, the classical real-variable corollaries noted in prose invoke elementary field, radical, or trigonometric bridge steps external to the Lean
Z-kernel: positive-denominator division (Theorems 1, 20, 21), real square roots (Theorems 2, 3, 15),
radical substitutions a = x6 , d = W 4 , bk = yk2 (Theorems 17, 18, 19), and the trigonometric identification of the roots of P7 as 2 cos(2kπ/7) (Theorem 23). Likewise, we do not claim standalone Lean
formalizations of Shapiro’s inequality across intermediate dimensions 6 ≤ n ≤ 12 or odd 7 ≤ n ≤ 23
(which require analytic convex-hull arguments [21, 6]), nor do we re-prove the non-SOS impossibility
of Motzkin’s form (cited from [15, 7]).
Table 1: Complete 1:1 Verification Matrix matching Theorems 1–26 to the standalone Lean 4.36.0 module (26/26 coreaxiom audited, zero Mathlib).
#

Lean 4.36.0 Theorem Identifier

Domain

Exact Algebraic
Certificate

1
2
3

nesbitt_n3_exact_sos

shapiro_n5_all_pairs_sos

3-term weighted SOS + eq. iff
(a − c)2 + (b − d)2 + eq. iff
10-square all-pairs SOS + iff

4

all_N_weighted_cauchy_schwarz_lagrange

a, b, c > 0
a, b, c, d ∈ Z
x1 , . . . , x 5 ∈
Z
∀N ∈ N

5
6
7

shapiro_n14_strictly_positive_refutation

8
9

robin_hood_t_transform_quadratic_cubic_deficit

mordell_shapiro_n4_cauchy_schwarz_sos

w14 ∈ Z14
>0
w25 ∈ Z25
>0
∀N ∈ N

shapiro_n25_strictly_positive_odd_refutation
all_N_karamata_abel_summation_majorization

u, v ≥ 0
x, y, z > 0

muirhead_degree3_partition_lattice_sos

aczel_all_N_lorentzian_cone_sos

x, y, z ≥ 0
∀N ∈ N
∀N ∈ N
∀N, A2 ≤ a20

14

aczel_all_N_uncancelled_direct_bound

∀N, A2 ≤ a20

15

bellman_all_N_minkowski_lorentz_triangle

16
17

lorentz_rational_boost_invariance

18
19

rado_incremental_amgm_n3_sos

20
21

popoviciu_incremental_amgm_n3_sos
popoviciu_incremental_amgm_n4_sos

a, b, c > 0
S, d > 0

22

vasc_quartic_cyclic_three_square_sos

∀a, b, c ∈ Z

10
11
12
13

muirhead_degree4_partition_lattice_sos
all_N_chebyshev_monotone_rearrangement_identity
all_N_doubly_stochastic_l2_contraction

∀N , future
cone
∀a, b, p, q ∈ Z
0 ≤ a1 ≤
a 0 , 0 ≤ y1 ≤
y0
x, y, z > 0
W, T > 0

popoviciu_lorentzian_holder_cubic_sos

rado_incremental_amgm_n4_sos

All-N Lagrange
P
2
i<j (ui vj − uj vi )
Kernel decide: P14 < 7Q14
Kernel decide: 2P25 < 25Q25
Abel summation +
majorization
2uv(x1 − x2 )2 & cubic factor
(3, 0, 0) ≻ (2, 1, 0) ≻ (1, 1, 1)
+ iff
3 covering edges deg-4 SOS
All-N pairwise product sum
P P
2
i
j<k Pij Pik (xj − xk )
Cleared SOS + future-cone
sign
Uncancelled
Q(a)Q(b) ≤ B(a, b)2
2B(a, b) ≥ 0 &
4Q(a)Q(b) ≤ (2B)2
(p2 − q 2 )2 & (p2 − q 2 )4 scaling
(a0 y1 − a1 y0 )2 · (pos) + iff

(z 2 − xy)2 (z 2 + 2xy) + iff
(W − T )2 (W 2 + 2W T + 3T 2 )
+ iff
(a + b − 2c)2 (4a + 4b + c) + iff
(S − 3d)2 (27S 2 + 14Sd + 3d2 )
+ iff
Global 3-square cyclic SOS
Continued on next page

8


#

Lean 4.36.0 Theorem Identifier

Domain

Exact Algebraic
Certificate

23
24
25
26

vasc_heptagon_non_equilateral_root_zero

∀t ∈ Z
∀x, y, z ∈ Z
∀x, y ∈ Z
∀a, . . . , z, N

7(t2 + 3)P7 (t)2 + 3 factors
Global 2-square quartic SOS
(x2 + y 2 )M 3-sq. SOS + iff
Choi–Lam sextic + all-N
Laplacian

schur_degree_four_global_two_square_sos
motzkin_hilbert17_three_square_multiplier_sos
choi_lam_and_all_N_cyclic_laplacian_cone

Acknowledgments and Verification Provenance. This research was directed by Lluis Eriksson
using Google Antigravity agentic workflows for algebraic synthesis, Lean 4.36.0 proof engineering,
and symbolic validation. All 26 theorems are independently machine-checked by the standalone
Lean 4.36.0 kernel (-DwarningAsError=true) and by the zero-float SymPy/pytest artifact suite
archived at https://github.com/lluiseriksson/exact-shapiro-cyclic-sums-karamata-muirh
ead-aczel-vasc-geometry.

References
[1] János Aczél. Some general methods in the theory of functional equations in one variable. New
applications of functional equations. Uspekhi Matematicheskikh Nauk, 11(3):3–68, 1956. In
Russian.
[2] Richard Bellman. On an inequality concerning an indefinite form. The American Mathematical
Monthly, 63(2):108–109, 1956.
[3] Garrett Birkhoff. Tres observaciones sobre el álgebra lineal. Universidad Nacional de Tucumán.
Revista. Serie A. Matemáticas y Física Teórica, 5:147–151, 1946.
[4] Peter Southcott Bullen. Rado’s inequality. Aequationes Mathematicae, 6:149–156, 1971.
[5] Peter Southcott Bullen. Handbook of Means and Their Inequalities, volume 560 of Mathematics
and Its Applications. Kluwer Academic Publishers, Dordrecht, 2003.
[6] Peter J. Bushell and J. Bryce McLeod. Shapiro’s cyclic inequality for even n. Journal of Inequalities and Applications, 7(3):331–348, 2002.
[7] Man-Duen Choi and Tsit-Yuen Lam. Extremal positive semidefinite forms. Mathematische
Annalen, 231(1):1–18, 1977.
[8] Vasile Cîrtoaje. Algebraic Inequalities: Old and New Methods. GIL Publishing House, Zalău,
2006.
[9] David Edward Daykin. Inequalities for functions of a cyclic nature. Journal of the London
Mathematical Society, 3:453–462, 1971.
[10] Godfrey Harold Hardy, John Edensor Littlewood, and George Pólya. Inequalities. Cambridge
University Press, Cambridge, 2nd edition, 1952.
[11] Jovan Karamata. Sur une inégalité relative aux fonctions convexes. Publications Mathématiques
de l’Université de Belgrade, 1:145–148, 1932.
[12] Michael A. Malcolm. A note on a conjecture of L. J. Mordell. Mathematics of Computation,
25(114):375–377, 1971.
[13] Albert W. Marshall, Ingram Olkin, and Barry C. Arnold. Inequalities: Theory of Majorization
and Its Applications. Springer Series in Statistics. Springer, New York, 2nd edition, 2011.

9


[14] Louis Joel Mordell. On the inequality nr=1 xr /(xr+1 + xr+2 ) ≥ n/2 and some others. Abhandlungen aus dem Mathematischen Seminar der Universität Hamburg, 22:229–240, 1958.
P

[15] Theodore Samuel Motzkin. The arithmetic-geometric inequality. In Oved Shisha, editor, Inequalities (Proceedings of a Symposium Held at Wright-Patterson Air Force Base, Ohio, 1965),
pages 205–224. Academic Press, New York, 1967.
[16] Robert Franklin Muirhead. Some methods applicable to identities and inequalities of symmetric
algebraic functions of n letters. Proceedings of the Edinburgh Mathematical Society, 21:144–157,
1903.
[17] Alfred Mortimer Nesbitt. Problem 15114. Educational Times, 3(New Series):37–38, 1903.
Reprinted in C. I. Marks (ed.), Mathematical Questions and Solutions from “The Educational
Times”.
[18] Tiberiu Popoviciu. On an inequality. Gazeta Matematică şi Fizică, Seria A, 11 (64):451–461,
1959. In Romanian: Asupra unei inegalităţi.
[19] Harold Seymour Shapiro.
61(8):571, 1954.

Proposed problem 4603.

The American Mathematical Monthly,

[20] B. Andreas Troesch. On Shapiro’s cyclic inequality for N = 13. Mathematics of Computation,
45(171):199–207, 1985.
[21] B. Andreas Troesch. The validity of Shapiro’s cyclic inequality. Mathematics of Computation,
53(188):657–664, 1989.

10

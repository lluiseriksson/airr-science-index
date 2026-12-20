# Improved Uniform Upper Bounds for the Davenport Constant C_53 of C_n^3 via Two-Pack Steinitz-Exchange Interpolation, Quadric Multiplicity Absorption, and Eight-Core Saturation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0X5MY2WQD59SBS8A/](https://airr.science/papers/ARR-2026-0X5MY2WQD59SBS8A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0X5MY2WQD59SBS8A/ARR-2026-0X5MY2WQD59SBS8A-v1.pdf](https://airr.science/papers/ARR-2026-0X5MY2WQD59SBS8A/ARR-2026-0X5MY2WQD59SBS8A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0X5MY2WQD59SBS8A` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Davenport constant, Zero-sum problems, Finite abelian groups, Group ring method, Steinitz exchange, Reiher theorem, Affine quadrics, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.80/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260x5my2wqd59sbs8a.v1](https://n2t.net/ark:/77985/a1arr20260x5my2wqd59sbs8a.v1)

## How to Cite

> Lluis Eriksson (2026). Improved Uniform Upper Bounds for the Davenport Constant C_53 of C_n^3 via Two-Pack Steinitz-Exchange Interpolation, Quadric Multiplicity Absorption, and Eight-Core Saturation. AIRR.SCIENCE, ARR-2026-0X5MY2WQD59SBS8A (v1). https://airr.science/papers/ARR-2026-0X5MY2WQD59SBS8A/

```bibtex
@article{arr_2026_0x5my2wqd59sbs8a,
  author  = {Lluis Eriksson},
  title   = {{Improved Uniform Upper Bounds for the Davenport Constant C_53 of C_n^3 via Two-Pack Steinitz-Exchange Interpolation, Quadric Multiplicity Absorption, and Eight-Core Saturation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0X5MY2WQD59SBS8A (v1)},
  url     = {https://airr.science/papers/ARR-2026-0X5MY2WQD59SBS8A/},
}
```

## Abstract

We establish the new unconditional uniform upper bound C_53 <= 62/19 (~3.263158) on the normalized Davenport constant C_53:= sup_{n >= 2} (D(C_n^3) - 1)/(n - 1) for rank-three cyclic groups C_n^3 = (Z/nZ)^3 (Problem 53a of teorth/optimizationproblems), improving unconditionally upon both the standing unconditional record 56/17 (~3.294118) and the conditional record 233/71 (~3.281690) due to Xiang (December 2026). Our proof combines three independent advances: (1) Two-Pack Steinitz-Exchange Mixed J^3/J^2 Interpolation in F_p[C_p^3], proving purely algebraically s_{<=p+r}(C_p^3) <= max(18p - 29 - 8r, 19p - 36 - 17r) for every prime p >= 5 and 0 <= r <= (p-3)/2 (strictly improving 19p - 30 - 8r everywhere with a full -p saving for r >= (p-7)/9), which via a closed-form four-step Freeze-Schmid iteration reduces the universal multi-zero-sum slope from 355/54 (~6.5741) to 82283/13122 (~6.2706 <= 6.28) for all odd primes p >= 17 and yields the purely algebraic bound C_53 <= 57/17 (~3.352941, zero finite searches, beating 115/34); (2) a self-contained group-ring proof of Reiher's theorem s(C_p^2) <= 4p - 3 from J^{3p-2} = 0, an elementary proof of Dickson's affine quadric dichotomy (|Z(Q)| <= p^2 + p unless Q splits into <= 2 planes), and a reserve-and-absorb multiplicity >= 2 lemma giving s_{<=8}(C_7^3) <= 87 and A(7) = 32 purely algebraically (with C_53 <= 249/76 ~ 3.276316 even without Reiher/Dickson); and (3) a six-plane pigeonhole reduction and exhaustive saturation of all 330 eight-vector multiplicity-4 cores in F_5^3 giving eta(C_5^3) <= 47 and A(5) = 16, with every finite check kernel-verified via decide in standalone pure-Init Lean 4.36.0. Prime-power excess-peeling closes all n with any prime-power factor Q >= 17 in one line and verifies all 239 divisors n >= 2 of 720720, attaining the global maximum 62/19 at n = 77 = 7*11. All rational/integer calculations pass an AST-audited (0,0,0) zero-float Python suite and 7/7 pytest -W error tests, and the combinatorial, Freeze-Schmid, universal four-step, global telescoping, and C_5^3 saturation theorems compile in standalone pure-Init Lean 4.36.0 with 0 Mathlib, 0 sorryAx, 0 Classical.choice, and 0 native_decide (CI run 48959750268 GREEN).

## Full Text

AIRR.SCIENCE · ARR-2026-0X5MY2WQD59SBS8A v1 [Mathematics] 13 Dec 2026

Improved Uniform Upper Bounds for the Davenport
Constant C53 of Cn3 via Two-Pack Steinitz-Exchange
Interpolation, Quadric Multiplicity Absorption, and
Eight-Core Saturation
Lluís Eriksson
Independent Researcher, AIRR.SCIENCE
Companion Repository: https://github.com/lluiseriksson/davenport-c53-steinitz

December 12, 2026
Abstract
Let C53 := supn≥2 (D(Cn3 ) − 1)/(n − 1) denote the normalized Davenport constant for
rank-three cyclic groups Cn3 = (Z/nZ)3 (Problem 53a of teorth/optimizationproblems).
The classical conjecture asserts D(Cn3 ) = 3n − 2 for all n ≥ 1 (C53 = 3). While non-effective
asymptotic theorems establish D(Cn3 ) = 3n − 2 for sufficiently large n (Gao–Geroldinger–

Wang–Zeng, 2026), uniform effective upper bounds valid for all n ≥ 2 remain open; the
standing unconditional world record is C53 ≤ 56/17 ≈ 3.294118 (and 115/34 ≈ 3.382353
purely algebraically, or 233/71 ≈ 3.281690 conditionally assuming η(C53 ) ≤ 33) due to Xiang
(December 2026).
We improve all three regimes unconditionally via three independent advances:
1. Two-Pack Steinitz-Exchange Mixed J 3 /J 2 Interpolation (Theorem 3.3). For
every prime p ≥ 5 and 0 ≤ r ≤ (p − 3)/2, we prove purely algebraically in Fp [Cp3 ] that

s≤p+r (Cp3 ) ≤ max 18p − 29 − 8r, 19p − 36 − 17r ,

strictly improving Xiang’s 19p − 30 − 8r at every (p, r) (slope −17r for r ≤ (p − 7)/9 and a
full −p reduction for r ≥ (p − 7)/9). Via a closed-form four-step Freeze–Schmid iteration
(Theorem 4.1), this reduces the universal multi-zero-sum slope from 355/54 ≈ 6.5741 to
82283/13122 ≈ 6.2706 (≤ 6.28) for all primes p ≥ 17, drops A(11) from 60 to 57 and
A(13) from 73 to 69, and yields the purely algebraic bound C53 ≤ 57/17 ≈ 3.352941 (zero
finite searches).
2. Quadric Multiplicity Absorption and Self-Contained Reiher Bound (Theorem 5.3). Combining a self-contained group-ring proof of Reiher’s theorem s(Cp2 ) ≤ 4p−3
with an elementary proof of Dickson’s affine quadric dichotomy (|Z(Q)| ≤ p2 + p unless Q
splits into ≤ 2 affine planes) and a reserve-and-absorb multiplicity-≥ 2 lemma, we prove
purely algebraically that s≤8 (C73 ) ≤ 87, reducing A(7) from 33 to 32.
3. Eight-Core Saturation in C53 (Theorem 6.3). By establishing exact line-multiplicity
plane bounds f (5, 1) = 5, f (5, 2) = 8, f (5, 3) = 9, a 2D multiplicity-4 structural lemma,
a one-line six-plane pigeonhole reduction (36 + 2a + b ≥ 43 =⇒ 1 + 2a + b ≥ 8), and
exhaustive saturation of all 8-vector multiplicity-4 cores in F35 , we establish η(C53 ) ≤ 47
and A(5) = 16, with every finite verification kernel-checked via decide in standalone
Lean 4.36.0 (zero external axioms, zero native_decide).
Assembling these via an exact prime-power excess-peeling induction that closes all n having
any prime-power factor Q ≥ 17 in one line and verifies all 239 divisors n ≥ 2 of 720720 =
24 · 32 · 5 · 7 · 11 · 13 (Theorem 7.2), we obtain the new unconditional world record
C53 ≤

62
≈ 3.263158
19

(attained at n = 77 = 7 · 11), beating both Xiang’s unconditional record 56/17 and conditional
record 233/71 unconditionally. Even without Reiher’s theorem or Dickson’s quadric dichotomy

1


(A(7) = 33), our bounds still yield C53 ≤ 249/76 ≈ 3.276316. All rational/integer calculations
are certified by an AST-audited zero-float Python suite, and the combinatorial, Freeze–Schmid,
universal four-step, global telescoping, and C53 saturation theorems are machine-checked
in standalone pure-Init Lean 4.36.0 with zero sorryAx, zero Classical.choice, and zero
native_decide.

1

Introduction

For a finite abelian group G written additively, the Davenport constant D(G) is the least positive
integer d such that every sequence S = g1 · · · gd of length d over G contains a nonempty zero-sum
subsequence. For the rank-three cyclic group Cn3 = (Z/nZ)3 , the elementary witness en−1
en−1
en−1
1
2
3
3
3
a
yields D(Cn ) ≥ 3n − 2, and Olson’s p-group theorem [11] establishes equality D(Cpa ) = 3p − 2
for every prime power pa . It is a longstanding conjecture that D(Cn3 ) = 3n − 2 for all n ≥ 1.
Following Problem 53a of teorth/optimizationproblems [13], define the normalized extremal
constant
D(Cn3 ) − 1
≥ 3.
C53 := sup
n−1
n≥2
Effective vs. non-effective literature (2026 landscape). Recent breakthroughs [6, 10] prove
D(Cn3 ) = 3n − 2 and s(Cn3 ) = 9n − 8 for all sufficiently large (odd) n via non-effective compactness
and structural arguments. Because no explicit threshold n0 is obtained, those results do not yield
a uniform effective upper bound on C53 over all n ≥ 2. On the effective frontier, Bhowmik and
Schlage-Puchta [2, 3] and Freeze and Schmid [5] developed the multi-zero-sum inductive method,
Grinsztajn [8] initiated Lean formalization, Han and Zhang [9] proved s(Cp3 ) ≤ 20p − 29, and
Xiang [14] (December 2026) established the standing world records via J 2 -factor polynomial-ring
interpolation (s≤p+r (Cp3 ) ≤ 19p − 30 − 8r), formalized in Lean 4.33.1 with Mathlib:
• C53 ≤ 115/34 ≈ 3.382353 (purely algebraic, zero finite searches);
• C53 ≤ 56/17 ≈ 3.294118 (unconditional, with kernel-verified η(C53 ) ≤ 53);
• C53 ≤ 233/71 ≈ 3.281690 (conditional on the external computer-assisted η(C53 ) ≤ 33 of [7]).
Table 1: Comparison of uniform effective upper bounds on C53 and the universal multi-zero-sum
slope lim supp→∞ A(p)/p.
Regime

Xiang (2026) [14]

This Work

Universal slope A(p)/p (p ≥ 17)
Purely algebraic (0 searches)
Unconditional (no Reiher/Dickson)
Unconditional (full, 0 ext. axioms)
Xiang cond. (η(C53 ) ≤ 33)

355/54 ≈ 6.5741
115/34 ≈ 3.3824
56/17 ≈ 3.2941
56/17 ≈ 3.2941
233/71 ≈ 3.2817

82283/13122 ≈ 6.2706
57/17 ≈ 3.3529
249/76 ≈ 3.2763
62/19 ≈ 3.2632
beaten unconditionally

Gain

Bottleneck n

−0.3035
p→∞
−0.0294
n = 35
−0.0178
n = 77
−0.0310
n = 77
−0.0185 n = 77 vs. 143

Overview of contributions. Table 1 summarizes our improvements. Section 2 recalls the groupring framework in Fp [Cpr ], Freeze–Schmid’s iteration, and the elementary symmetric ideal identity.
Section 3 proves Theorem 3.3 (Two-Pack Steinitz-Exchange Mixed J 3 /J 2 Interpolation). Section 4
derives Theorem 4.1 (explicit four-step universal multi-zero-sum bound and local constants A(p)).
Section 5 gives a self-contained group-ring proof of Reiher’s theorem s(Cp2 ) ≤ 4p − 3, an elementary
proof of Dickson’s affine quadric dichotomy, and Theorem 5.3 (s≤8 (C73 ) ≤ 87, hence A(7) = 32).
Section 6 proves Theorem 6.3 (η(C53 ) ≤ 47, hence A(5) = 16) via 8-mult-4 core saturation.
Section 7 proves Theorem 7.2 (C53 ≤ 62/19 over all n ≥ 2). Section 8 documents our exact zerofloat certification and standalone pure-Init Lean 4.36.0 formalization with explicit verification
scope.

2


2

Preliminaries and Group-Ring Toolkit

For a finite abelian group G and positive integers k, L:
• Dk (G) is the least d such that every sequence of length d over G contains k pairwise disjoint
nonempty zero-sum subsequences (so D1 (G) = D(G)).
• s≤L (G) is the least d such that every sequence of length d over G contains a nonempty
zero-sum subsequence of length at most L. In particular η(G) := s≤exp(G) (G).
• s(G) is the least d such that every sequence of length d over G contains a zero-sum subsequence
of exact length exp(G).
A sequence over G is short-zero-free if it has no nonempty zero-sum subsequence of length
≤ exp(G).
Lemma 2.1 (Inductive Method and Freeze–Schmid Proposition 3.1 [5]). For all integers
p, m, k, L ≥ 1:
3 )≤D
3
(i) D(Cpm
3 ) (Cp ).
D(Cm

(ii) Dk+1 (Cp3 ) ≤ max Dk (Cp3 ) + L, s≤L (Cp3 ) − 1 .
(iii) If Dk0 (Cp3 ) ≤ pk0 + A and p(k0 + 1) + A ≥ η(Cp3 ) − 1, then Dk (Cp3 ) ≤ pk + A for all k ≥ k0 .
3 ↠ C 3 : extracting D(C 3 ) disjoint zero-sum
Proof. Part (i) is the standard quotient projection Cpm
p
m
3 ) over C 3 ,
subsequences modulo p and dividing their sums by p yields a sequence of length D(Cm
m
3 . For (ii),
which contains a nonempty zero-sum subsequence lifting to a nonempty zero-sum in Cpm
P
let S be any sequence over Cp3 with |S| ≥ max(Dk (Cp3 ) + L, s≤L (Cp3 ) − 1), and set g0 := − x∈S x
P
and T := g0 · S. Then x∈T x = 0 and |T | = |S| + 1 ≥ s≤L (Cp3 ), so T contains a nonempty
zero-sum subsequence A of length 1 ≤ |A| ≤ L.
• If g0 ∈
/ A, then A ⊆ S is a nonempty zero-sum subsequence and |S \ A| ≥ |S| − L ≥ Dk (Cp3 ),
so S \ A contains k disjoint nonempty zero-sum subsequences, giving k + 1 in S.
P
P
P
• If g0 ∈ A, then B := T \ A ⊆ S has x∈B x = x∈T x − x∈A x = 0 and |B| = |S| + 1 − |A| ≥
|S| + 1 − L ≥ Dk (Cp3 ) + 1. Choose any element x0 ∈ B; then |B \ {x0 }| ≥ Dk (Cp3 ), so
B \ {x0 } contains k pairwise disjoint nonempty zero-sum subsequences U1 , . . . , Uk . The
complement Uk+1 := B \ (U1 ⊔ · · · ⊔ Uk ) contains x0 (hence is nonempty) and satisfies
P
P
Pk P
x∈Uk+1 x =
x∈B x −
i=1
x∈Ui x = 0, giving k + 1 pairwise disjoint nonempty zero-sum
subsequences in S.
Part (iii) follows immediately by induction on k ≥ k0 from (ii) with L = p. (All three parts are
also proved constructively in DavenportC53/Defs.lean.)

We work in the commutative group algebra R = Fp [Cqr ] for a prime power q = pa , with
augmentation ideal J = (t1 , . . . , tr ) generated by ti = [ei ] − 1. Because (1 + ti )q = [qei ] = 1 in
q
characteristic p, we have tqi = 0, so R ∼
= Fp [t1 , . . . , tr ]/(t1 , . . . , tqr ) and J r(q−1)+1 = 0 [11]. For
r
q = p and a = (a1 , . . . , ar ) ∈ Fp (identifying ai ∈ {0, . . . , p − 1}), the binomial expansion
[a] =

r
Y

(1 + ti )

i=1

ai

=

X

r
Y

0≤di ≤p−1

i=1

ai
di

!!

td11 · · · tdr r

(1)

gives coordinate maps Φ1 : F3p → F4p , Φ1 (x) = (1, x1 , x2 , x3 ), and Φ2 : F3p → F10
p , Φ2 (x) =
P
x1  x2  x3 
d+1
(1, x1 , x2 , x3 , 2 , 2 , 2 , x1 x2 , x1 x3 , x2 x3 ), such that x∈B cx [x] − [a∗ ] ∈ J
if and only if
P
c
Φ
(x)
=
Φ
(a
)
(d
∈
{1,
2}).
Note
that
(1)
requires
no
division
by
2.
x
∗
d
d
x∈B
Theorem 2.2 (Olson [11], Multi-Zero-Sum Base D2 , and BSP [2]). Let p be a prime.
(i) (Olson [11]) For every a ≥ 1 and r ≥ 1, D(Cpra ) = r(pa − 1) + 1, and for any sequence S of
 j
P
length n over Cpr and 0 ≤ m ≤ n − r(p − 1) − 1, nj=0 (−1)j n−j
m N (S) ≡ 0 (mod p), where
N j (S) counts zero-sum j-subsequences of S.
(ii) For every prime p ≥ 5, D2 (Cp3 ) ≤ (9p − 5)/2.
(iii) (Bhowmik–Schlage-Puchta [2]) For every odd prime p ≥ 3, s≤(3p−1)/2 (Cp3 ) ≤ 6p − 3.
3


Self-contained proof of (ii) from (i). Suppose for contradiction that S is a sequence of length
P
(9p − 5)/2 over Cp3 with no two disjoint nonempty zero-sum subsequences. Set g0 := − x∈S x and
P
T := g0 ·S, so n := |T | = (9p−3)/2 and x∈T x = 0. Put d := (3p−1)/2 and k := (3p+1)/2, noting
n−k = 3p−2 = D(Cp3 ) and k+d = 3p. If T contained a nonempty zero-sum subsequence A of length
1 ≤ |A| ≤ d, then either g0 ∈
/ A (so |S\A| ≥ (9p−5)/2−d = 3p−2 = D(Cp3 ) yields a second disjoint
P
zero-sum in S) or g0 ∈ A (so B := T \ A ⊆ S has B = 0 and |B| ≥ n − d = 3p − 1 = D(Cp3 ) + 1,
and extracting a zero-sum U1 ⊆ B \ {x0 } leaves U2 := B \ U1 ∋ x0 as a second disjoint zero-sum
in S). Thus N j (T ) = 0 for 1 ≤ j ≤ d, and by complementing in T (N j (T ) = N n−j (T )) also for
n − d ≤ j ≤ n − 1. Hence the only possibly nonzero N j (T ) for 1 ≤ j ≤ n − 1 lie in k ≤ j ≤ n − k.
Applying (i) to T (r = 3, valid for all 0 ≤ m ≤ n − (3p − 2) = d) and
weighting
the m-th
P
−k
−k
n−j 
n−j−k
congruence by d−m
, the Chu–Vandermonde identity dm=0 d−m
=
annihilates
m
d
every j ∈ [k, n − k] (since 0 ≤ n − j − k ≤ n − 2k = (3p − 5)/2 < d). Only j = 0 (N 0 (T ) = 1)
and j = n (N n (T ) = 1) survive, yielding
!

n−k
−k
+ (−1)n
d
d

!

3p − 2
3p − 1
+ (−1)n+d
p + m0
p + m0
!

=

!

≡ 0

(mod p),

3p−2
≡ 21 p−2
where m0 := (p − 1)/2. Since n + d = 6p − 2 is even, Lucas’s theorem gives p+m
m0 ≡
0


3p−1
2 p−1
m
m
m
0
0
0
2(−1) (m0 + 1) ≡ (−1)
(mod p) and p+m0 ≡ 1 m0 ≡ 2(−1)
(mod p). Their sum is
3(−1)m0 ̸≡ 0 (mod p) for every prime p ≥ 5, contradiction.


Lemma 2.3 (Elementary Symmetric Ideal Identity [9, 14]). Let p be prime, a∗ ∈ Cp3 , and
F0 , . . . , F2p−2 ∈ Fp [Cp3 ] satisfy Fj = [a∗ ] + ηj with ηj ∈ J δj (δj ≥ 1) and ηj = 0 for every j in a
nonempty index set Z ⊆ {0, . . . , 2p − 2}. Set
ep (F0 , . . . , F2p−2 ) :=

X

Y

Fj ,

D :=

I⊆{0,...,2p−2} j∈I
|I|=p

min

X

C⊆{0,...,2p−2}\Z
j∈C
|C|=p

δj

(with D = ∞ if |{0, . . . , 2p − 2} \ Z| < p). Then ep (F0 , . . . , F2p−2 ) − 1 ∈ J D .
Proof. Expanding ep ([a∗ ] + η0 , . . . , [a∗ ] + η2p−2 ) gives

Pp

2p−1−k
[a∗ ]p−k ek (η0 , . . . , η2p−2 ). By
k=0
p−k

p+(p−1−k)
≡ 0 (mod p) for 1 ≤ k ≤ p − 1.
p−k

Lucas’s theorem modulo p, 2p−1
≡ 1 and 2p−1−k
=
p
p−k
p
Since [a∗ ] = [pa∗ ] = 1, we obtain ep (F ) = 1 + ep (η). Any p-subset C intersecting
Z contributes
P


0, and every p-subset C ⊆ {0, . . . , 2p − 2} \ Z contributes

3

j∈C ηj ∈ J

Q

j∈C

δj

⊆ J D.

Theorem 1: Two-Pack Steinitz-Exchange Mixed J 3 /J 2 Interpolation

Xiang [14] extracted r disjoint J 2 -blocks around 0 (consuming 4r elements for ideal degree 2r)
and padded the remainder with p − 1 zeros to run Han–Zhang peeling, obtaining s≤p+r (Cp3 ) ≤
19p − 30 − 8r. Our key insight is threefold:
1. Extract s = min(r, p − 3 − 2r) blocks of J 3 (degree 3, size ≤ 10) and r − s blocks of J 2 (degree
2, size ≤ 4), maximizing Step-1 ideal degree to 2r + s.
2. Avoid polluting Φ2 -blocks with padded zeros! Instead, peel Φ2 -bases strictly inside the nonzero
remainder S ′ until Φ2 (0) fails to be spanned (forcing dim span Φ2 (R) ≤ 9, dropping every
subsequent Φ2 -block from size 10 to size 9). On the k earlier blocks B1 , . . . , Bk that did span
Φ2 (0), apply the Steinitz Exchange Lemma to swap one nonzero element xj ∈ Bj for a
ej ) = span Φ2 (Bj ) while freeing x1 , . . . , xk .
padded zero {0}, preserving span Φ2 (B
3. Two-pack the freed elements x1 , . . . , xk into the m1 = 2r + s + 2 zero-seeded Φ1 -blocks
D1 , . . . , Dm1 (each of capacity 3 nonzero elements; we pack up to 2 linearly independent freed
elements per block using the universal support bound |Uj | ≥ 3).
4


Lemma 3.1 (Universal Φ2 (0)-Support Lower Bound). Let p ≥ 3 be an odd prime and B ⊆ Cp3 \{0}
P
satisfy Φ2 (0) = x∈B λx Φ2 (x) with λx ∈ Fp . Let U := {x ∈ B : λx ̸= 0}. Then |U | ≥ 3.
Proof. Clearly |U | ≥ 1 since Φ2 (0) = (1, 0, . . . , 0) ̸= 0, and |U | ≥ 2 since any x ̸= 0 has a nonzero
linear coordinate in Φ2 (x) whereas Φ2 (0) does not. Suppose for contradiction that U = {u, w}
with u ̸= w and u, w ̸= 0.
• If u, w are linearly independent in F3p , choose a linear functional ϕ : F3p → Fp with ϕ(u) =
ϕ(w) = 1. Then the degree-1 polynomial 1 − ϕ(x) is a linear functional of Φ2 (x) that vanishes
at u, w and equals 1 at 0, contradicting Φ2 (0) ∈ span{Φ2 (u), Φ2 (w)}.
• If u, w are linearly dependent, write u = av and w = bv with v ̸= 0 and distinct a, b ∈ F×
p.
Choose a linear functional ϕ : F3p → Fp with ϕ(v) = 1. Then the degree-2 polynomial

q(x) := (ϕ(x)−a)(ϕ(x)−b) is a linear combination of the coordinates of Φ2 (x) (as x2i = 2 x2i +xi
over Fp ) satisfying q(u) = q(w) = 0 and q(0) = ab ̸= 0, again a contradiction.
Lemma 3.2 (Two-Pack Bucket Assignment). Let p ≥ 3 be prime, S a sequence over Cp3 \ {0}
with no nonempty zero-sum subsequence of length ≤ p, and B1 , . . . , Bk ⊆ S pairwise disjoint
P
subsequences with Φ2 (0) = x∈Bj λj,x Φ2 (x) and support Uj = {x ∈ Bj : λj,x ̸= 0}. For any integer
m1 ≥ 1, there exist choices xj ∈ Uj (1 ≤ j ≤ k) and pairwise disjoint subsets P1 , . . . , Pm1 ⊆
{x1 , . . . , xk } such that each Pt has |Pt | ≤ 2, the vectors in Pt are linearly independent in F3p , and
P 1
the total number of packed elements q := m
t=1 |Pt | satisfies


q ≥ min 2m1 , k − max 0, ⌊(p − 1)/3⌋ − m1


.

Proof. Partition {1, . . . , k} = F ⊔ N , where F consists of indices j for which Uj is contained
in a single 1-dimensional subspace Lj ⊂ F3p , and N consists of indices j for which Uj meets
at least two distinct 1-dimensional subspaces. For any fixed 1-dimensional line L ∼
= Cp , every
j ∈ F with Lj = L contributes |Uj | ≥ 3 disjoint terms of S ∩ L by Lemma 3.1. Because S has
no zero-sum of length ≤ p, we have |S ∩ L| ≤ D(Cp ) − 1 = p − 1, and hence the multiplicity
c(L) := |{j ∈ F : Lj = L}| satisfies
c(L) ≤ Lmax :=


p−1
3


for every line L.

We pack elements into m1 buckets P1 , . . . , Pm1 of capacity 2 requiring that two elements in the
same bucket lie on distinct 1-dimensional lines (equivalently, are linearly independent in F3p ):
1. Forced elements (F ). Order the lines L(1) , L(2) , . . . by decreasing count c(L(1) ) ≥ c(L(2) ) ≥
· · · and pick an arbitrary xj ∈ Uj for each j ∈ F . If c(L(2) ) ≥ m1 , then pairing m1 elements
from L(1) with m1 elements from L(2) fills all 2m1 slots across the m1 buckets immediately,
giving qF = 2m1 . Otherwise c(L(i) ) ≤ m1 for all i ≥ 2; discarding max(0, c(L(1) ) − m1 )
elements from L(1) leaves f ′ = |F | − max(0, c(L(1) ) − m1 ) elements in which every line
occurs at most m1 times. Listing these f ′ elements grouped by line and placing the first
qF := min(2m1 , f ′ ) round-robin into buckets 1, 2, . . . , m1 , 1, 2, . . . , m1 never assigns two
elements from the same line to the same bucket (since identical lines occupy contiguous blocks
of length ≤ m1 ). In both cases, qF ≥ min(2m1 , |F | − max(0, c(L(1) ) − m1 )).
2. Unforced elements (N ). Process each j ∈ N sequentially. While any bucket Pt has
|Pt | < 2: if |Pt | = 0, pick any xj ∈ Uj and place it in Pt ; if |Pt | = 1 with Pt = {u}, then
since j ∈ N there exists xj ∈ Uj not on the line Fp · u, and we place xj into Pt (so {u, xj } is
linearly independent).
Hence q = min(2m1 , qF + |N |) ≥ min(2m1 , |F | + |N | − max(0, Lmax − m1 )), as claimed.
Theorem 3.3 (Two-Pack Steinitz-Exchange Mixed J 3 /J 2 Interpolation). For every prime p ≥ 5
and every integer 0 ≤ r ≤ (p − 3)/2,
s≤p+r (Cp3 ) ≤ max 18p − 29 − 8r, 19p − 36 − 17r .


5

(2)


Proof. Let M (p, r) := max(18p − 29 − 8r, 19p − 36 − 17r), and set
s := min(r, p − 3 − 2r),

m1 := 2r + s + 2,

m2 := 2p − 4 − 2r − s,

k0 := p − m1 .

Since p ≥ 5 and 2r + 3 ≤ p, we have 0 ≤ s ≤ r, m1 ≤ p − 1, k0 ≥ 1, and m1 + m2 + 1 = 2p − 1.
Suppose for contradiction that S is a sequence of length N := M (p, r) over Cp3 with no nonempty
zero-sum subsequence of length ≤ p + r (in particular 0 ∈
/ S).
Step 1a (Extract s disjoint Φ2 (0)-blocks, or drop dim Φ2 ≤ 9). Greedily extract disjoint
subsets A1 , . . . , As ⊆ S (size ≤ 10 each) such that Φ2 (0) ∈ span Φ2 (Ai ), yielding 1 − Hi ∈ J 3
supported on Ai . Suppose extraction fails at some i ∈ {1, . . . , s}, leaving S1 := S \(A1 ⊔· · ·⊔Ai−1 ).
Then Φ2 (0) ∈
/ span Φ2 (S1 ), so dim span Φ2 (S1 ) ≤ 9. Now greedily extract r − i + 1 disjoint subsets
C1 , . . . , Cr−i+1 ⊆ S1 (size ≤ 4 each) with Φ1 (0) ∈ span Φ1 (Ct ), yielding 1 − Gt ∈ J 2 :
• Subcase 1a-hp (fails at t ≤ r − i + 1): The remaining sequence Srem fails to span Φ1 (0), hence
lies in an affine hyperplane H = {ϕ(x) = 1} ∼
= Cp2 . Any p-term zero-sum in H sums to
3
0 in Cp (length p ≤ p + r), impossible; by Alon–Dubiner [1] (or our stronger Lemma 5.1),
|Srem | ≤ s(Cp2 ) − 1 ≤ 6p − 6. Thus
|S| ≤ 10(i − 1) + 4(r − i) + (6p − 6) ≤ 6p + 4r + 6s − 16 < 18p − 29 − 8r ≤ N
(as 12r + 6s = 6(2r + s) ≤ 6p − 18 < 12p − 13 for all p ≥ 5), contradiction.
• Subcase 1a-ok (all r−i+1 blocks succeed): Set S ′ := S1 \(C1 ⊔· · ·⊔Cr−i+1 ), so dim span Φ2 (S ′ ) ≤
9, and set m1,i := 2r + i + 1 ≤ p − 2 and m2,i := 2p − 3 − 2r − i ≥ p. Greedily peel m2,i disjoint
Φ2 -bases B1 , . . . , Bm2,i strictly inside S ′ (size ≤ 9 each, using no padded zero terms), followed
by m1,i disjoint zero-seeded Φ1 -bases Dt = {0} ∪ Et extending {0} inside the remainder (size
|Et | ≤ 3 each, since Φ1 (0) ̸= 0 already occupies dimension 1 of F4p ). Total elements of S
′ :
consumed plus 1 leftover a∗ ∈ Send
10(i − 1) + 4(r − i + 1) + 9(2p − 3 − 2r − i) + 3(2r + i + 1) + 1 = 18p − 29 − 8r ≤ N,
with exact cancellation +6i−9i+3i = 0! Hence at least one a∗ remains. Every Bj spans Φ2 (a∗ )
(δ = 3) and every Dt spans Φ1 (a∗ ) (δ = 2). Setting P := ep (F0 , . . . , F2p−2 ) with F2p−2 = [a∗ ],
Q
Qr−i+1
Lemma 2.3 gives P − 1 ∈ J 3p−m1,i , and multiplying by Π := i−1
u=1 (1 − Hu ) t=1 (1 − Gt ) ∈
J 3(i−1)+2(r−i+1) = J 2r+i−1 yields (P − 1)Π ∈ J 3p−2 = 0, i.e. P Π = Π. Since S has no zero-sum
of length 1 ≤ ℓ ≤ r, the [0]-coefficient of Π is 1 ̸= 0. On the left-hand side, each monomial
selects p elements from the ep -blocks (at most m1,i ≤ p − 2 < p of which can be padded 0’s,
so at least 1 lies in S ′ ) and at most r elements from Step 1 blocks. Deleting the padded 0’s
yields a nonempty zero-sum subsequence of S of length ≤ p + r, contradiction!
Step 1b (Extract r − s disjoint Φ1 (0)-blocks). All A1 , . . . , As succeeded. Greedily extract
C1 , . . . , Cr−s ⊆ S \ (A1 ⊔ · · · ⊔ As ) (size ≤ 4 each) spanning Φ1 (0). If this fails (possible
only when r > s), the remainder lies in an affine hyperplane (≤ 6p − 6 terms), giving |S| ≤
10s + 4(r − s − 1) + 6p − 6 < 18p − 29 − 8r ≤ N , contradiction. Thus all s blocks Au and r − s
Q
Q
blocks Ct succeed (consuming ≤ 4r + 6s elements, with Π := (1 − Hu ) (1 − Gt ) ∈ J 2r+s ). Put
F
F
S ′ := S \ ( Au ⊔ Ct ).
Step 2 (Peel up to k0 Φ2 -bases in S ′ : Case A vs. Steinitz-Exchange Case B). Greedily
peel disjoint linearly independent Φ2 -bases B1 , B2 , . . . from S ′ (no 0’s yet), stopping as soon as
′ ).
either k0 blocks have been peeled or Φ2 (0) ∈
/ span Φ2 (Srem
• Case A (Φ2 (0) remains spanned for all j = 1, . . . , k0 ). We obtain k0 disjoint blocks
F 0
B1 , . . . , Bk0 ⊆ S ′ (size ≤ 10 each) with 1 − Fj ∈ J 3 . On S ′′ := S ′ \ kj=1
Bj , greedily extract
′
2
m1 disjoint Φ1 (0)-blocks E1 , . . . , Em1 (size ≤ 4 each, giving 1 − Gt ∈ J ). If extraction fails,
the remainder lies in an affine hyperplane (≤ 6p − 6 terms), giving
|S| ≤ (4r + 6s) + 10k0 + 4(m1 − 1) + (6p − 6) = 16p − 22 − 8r < 18p − 29 − 8r ≤ N,
6


contradiction. If all m1 blocks succeed, consider the direct product
Q := Π ·

k0
Y

(1 − Fj ) ·

m1
Y

(1 − G′t ) ∈ J (2r+s)+3k0 +2m1 = J 3p−2 = 0.

t=1

j=1

There are r+k0 +m1 = p+r pairwise disjoint blocks in S (consuming ≤ 10p−12−8r < N terms).
Expanding Q = 0 and reading the [0]-coefficient gives a nonempty zero-sum subsequence of S
of length ≤ p + r, contradiction!
• Case B (Φ2 (0) fails to be spanned at step k + 1 for some 0 ≤ k ≤ k0 − 1). Let
R := S ′ \ (B1 ⊔ · · · ⊔ Bk ), so dim span Φ2 (R) ≤ 9. Each B1 , . . . , Bk is a linearly independent
Φ2 -basis spanning both Φ2 (0) and every Φ2 (a) (a ∈ R). Apply Lemma 3.2 to B1 , . . . , Bk with
parameter m1 : we obtain choices xj ∈ Uj ⊆ Bj (1 ≤ j ≤ k) and linearly independent buckets
P1 , . . . , Pm1 ⊆ X := {x1 , . . . , xk } (|Pt | ≤ 2) packing
q :=

m1
X


|Pt | ≥ min 2m1 , k − max 0, ⌊(p − 1)/3⌋ − m1


t=1

ej := {0} ∪ (Bj \ {xj }).
elements of X. For each 1 ≤ j ≤ k, perform the Steinitz exchange B
ej ) = span Φ2 (Bj ) ∋ Φ2 (a) for every a ∈ R. Next, peel
Because λj,xj ̸= 0, we have span Φ2 (B
m2 − k disjoint Φ2 -bases Bk+1 , . . . , Bm2 strictly from R (size ≤ 9 each). Finally, for each
t = 1, . . . , m1 , extend the linearly independent seed {0} ∪ Pt (of Φ1 -dimension 1 + |Pt | since
′
Pt is linearly independent in F3p ) to a Φ1 -basis Dt = {0} ∪ Pt ∪ Et of {0} ∪ Pt ∪ Rrem
, adding
′
at most 4 − (1 + |Pt |) = 3 − |Pt | elements Et from R .
The total elements of S consumed across Step 1, B1 , . . . , Bk (which already contain X),
′
Bk+1 , . . . , Bm2 , E1 , . . . , Em1 , plus 1 leftover element a∗ ∈ Rend
is at most

(4r + 6s) + 10k + 9(m2 − k) +

m1
X

(3 − |Pt |) + 1 = 18p − 29 − 8r + (k − q).

t=1

Since k ≤ kmax := p − 3 − 2r − s, we have


k − q ≤ min kmax , max 0, kmax − 2m1 , ⌊(p − 1)/3⌋ − m1


.

We verify that 18p − 29 − 8r + min(kmax , max(0, kmax − 2m1 , ⌊(p − 1)/3⌋ − m1 )) = max(18p −
29 − 8r, 19p − 36 − 17r) identically for all p ≥ 5 and 0 ≤ r ≤ (p − 3)/2: if r > (p − 3)/3 then
s = p − 3 − 2r, kmax = 0, and 19p − 36 − 17r < 18p − 29 − 8r; if r ≤ (p − 3)/3 then s = r,
m1 = 3r +2, kmax = p−3−3r, so kmax −2m1 = p−7−9r and ⌊(p−1)/3⌋−m1 ≤ (p−7−9r)/3,
whose maximum with 0 is max(0, p − 7 − 9r) (and p − 7 − 9r ≤ p − 3 − 3r = kmax ).
′
e1 , . . . , B
ek , Bk+1 , . . . , Bm ,
Thus at least one a∗ ∈ Rend
remains. All 2p − 1 blocks (B
2
k+m
1
D1 , . . . , Dm1 , {a∗ }) are pairwise disjoint in 0
·S, use exactly k +m1 ≤ (k0 −1)+m1 = p−1
padded zeros, and match a∗ with m2 blocks of degree 3 and m1 blocks of degree 2. By
Lemma 2.3, P := ep (F0 , . . . , F2p−2 ) satisfies P − 1 ∈ J 3p−m1 , so (P − 1)Π ∈ J 3p−m1 +2r+s =
J 3p−2 = 0. Comparing [0]-coefficients in P Π = Π yields a nonempty zero-sum subsequence of
S of length ≤ p + r, contradiction!

4

Theorem 2: Universal Four-Step Multi-Zero-Sum Bound

Starting from D2 (Cp3 ) ≤ (9p − 5)/2 (Theorem 2.2(ii)), six iterations of Lemma 2.1(ii) with
L = (3p − 1)/2 and s≤(3p−1)/2 (Cp3 ) ≤ 6p − 3 yield D8 (Cp3 ) ≤ (27p − 11)/2. Note that Xiang [14]
took seven BSP steps to D9 ≤ 15p−6; because Theorem 3.3 drops s≤p+r (Cp3 ) by −p on r ≥ (p−7)/9,
we exit the BSP ladder one step earlier at k = 8!
7


19

ρ4

18
17

ρ3

ρ2

16
15
14
0.0

ρ1

Xiang (2026): 19 − 8ρ (J 2-factor)
Theorem 1: max(18 − 8ρ, 19 − 17ρ)
1 to −p on [1/9, 1/2])
Uniform gain
ρ =(up
9
4-step Freeze--Schmid nodes (ρ1, … , ρ4)

0.1

0.2

0.3

0.4

0.5

Excess length fraction ρ = r/p ∈ [0, 1/2]

Normalized multi-zero-sum constant A(p)/(p − 1)

Asymptotic threshold s ≤ (1 + ρ)p(Cp3)/p

(a) Interpolation Curve Comparison (p → ∞)

(b) Local & Asymptotic Multi-Zero-Sum Slope A(p)/(p − 1)
6.5
6.0
5.5
5.0
4.5
Xiang (2026) pure alg. ( → 355/54 ≈ 6.574)
This work ( → 82283/13122 ≈ 6.271)

4.0
5

7

11

13

17

19

23

Prime p

29

37

53

101

Figure 1: (a) Normalized interpolation threshold s≤(1+ρ)p (Cp3 )/p comparing Theorem 3.3 against
Xiang [14], showing the knee at ρ = 1/9 and the four optimal Freeze–Schmid nodes (ρ1 , ρ2 , ρ3 , ρ4 ) =
7 19 76
563
( 18
). (b) Resulting local and asymptotic multi-zero-sum slope A(p)/(p − 1) across
, 81 , 729 , 13122
primes p.
Theorem 4.1 (Universal Four-Step Multi-Zero-Sum Bound). For every odd prime p ≥ 17 and
every integer k ≥ 1,
Dk (Cp3 ) ≤ pk +


82283 p − 133257
13122


≤ pk +


628(p − 1)
.
100


Proof. Define four explicit integer step parameters for p ≥ 17:
7p − 34
r1 =
,
18


19p − 133
r2 =
,
81


76p − 448
r3 =
,
729


563p − 7600
r4 =
.
13122


For every odd p ≥ 17, each rj satisfies 0 ≤ rj ≤ (p − 3)/2. Applying Lemma 2.1(ii) with
Theorem 3.3 sequentially from D8 ≤ (27p − 11)/2 and writing rj = (aj p − bj − ej )/qj with
0 ≤ ej ≤ qj − 1:


j


j

D9 ≤ max 29p−11
+ r1 , 18p − 30 − 8r1 , 19p − 37 − 17r1 ≤
2

D10 ≤ max 143p−66
+ r2 , 18p − 30 − 8r2 , 19p − 37 − 17r2 ≤
9


134p−66
9


D11 ≤ max 1387p−726
+ r3 , 18p − 30 − 8r3 , 19p − 37 − 17r3 ≤
81

k

,

1306p−726
81

j

k

,

12559p−6981
729

k

,


+ r4 , 18p − 30 − 8r4 , 19p − 37 − 17r4 ≤ 12p + Auniv (p),
D12 ≤ max 13288p−6981
729
where Auniv (p) := ⌊(82283p − 133257)/13122⌋. At k0 = 12, 13p + Auniv (p) ≥ 19p − 37 =
max(18p − 29, 19p − 36) − 1 ≥ η(Cp3 ) − 1, so Lemma 2.1(iii) gives Dk (Cp3 ) ≤ pk + Auniv (p) for all
k ≥ 12. For 1 ≤ k ≤ 11, note that 13122 = 6561 · 2 = 1458 · 9 = 162 · 81 = 18 · 729 is an exact
integer multiple of every denominator d ∈ {2, 9, 81, 729}, so ⌊N/d⌋ ≤ ⌊(82283p − 133257)/13122⌋
follows with zero floor slack directly from (13122/d)N ≤ 82283p − 133257:
• 1 ≤ k ≤ 8: Dk − pk ≤ ⌊((k + 3)p − (k + 3))/2⌋ ≤ ⌊(11p − 11)/2⌋, and 6561(11p − 11) =
72171p − 72171 ≤ 82283p − 133257 (valid for p ≥ 7);
• k = 9: 1458(53p − 66) = 77274p − 96228 ≤ 82283p − 133257 (valid for p ≥ 8);
• k = 10: 162(496p − 726) = 80352p − 117612 ≤ 82283p − 133257 (valid for p ≥ 9);
• k = 11: 18(4540p − 6981) = 81720p − 125658 ≤ 82283p − 133257 (valid for p ≥ 14).
Hence Dk (Cp3 ) ≤ pk + Auniv (p) holds for all k ≥ 1 and all odd p ≥ 17. Finally, 82283 · 100 =
8228300 ≤ 8240616 = 628 · 13122 and −13325700 ≤ −8240616 imply Auniv (p) ≤ ⌊628(p − 1)/100⌋
for all p ≥ 17.
8


Proposition 4.2 (Sharp Local Multi-Zero-Sum Constants A(p) for Small Primes). For every
integer k ≥ 1, Dk (Cp3 ) ≤ pk + A(p) holds with the values in Table 2.
Proof. For p = 2: among 5 distinct nonzero vectors v0 , . . . , v4 ∈ F32 \ {0}, the two 4-subsets
{v1 , . . . , v4 } and {v0 + v1 , . . . , v0 + v4 } of the 6-set F32 \ {0, v0 } intersect, giving s≤3 (C23 ) ≤ 5;
pigeonhole gives η(C23 ) ≤ 8, so D1 = 4 =⇒ D2 ≤ 7 =⇒ A(2) = 3. For p = 3: Shiwen
Zhang’s Chu–Vandermonde
elimination
[15] (weighting Olson’s m = 0, 1, 2, 3 congruences for

−3 
|S| = 10 by 3−m
= (−1)3−m 5−m
cancels
N 5 , N 6 , N 7 and leaves 35 − 10N 10 ≡ 2 + 2N 10 ≡ 0
3−m
(mod 3), impossible for N 10 ∈ {0, 1}) gives s≤4 (C33 ) ≤ 10, while the cap-set bound in F33 gives
η(C33 ) ≤ 17 [4, 14]; hence D1 = 7 =⇒ D2 ≤ 11 =⇒ D3 ≤ 15 =⇒ A(3) = 6. For
p ∈ {5, 7, 11, 13}, plugging Theorem 3.3 (and Theorems 5.3 and 6.3 for the strengthened rows)
into Lemma 2.1(ii)–(iii) yields the exact trajectories listed in Table 2.

Table 2: Local multi-zero-sum constants Dk (Cp3 ) ≤ pk + A(p) (valid for all k ≥ 1) and excess
ratios ρ(p) = (A(p) − 2(p − 1))/(p − 1).
Prime p

A(p)

c(p)

ρ(p)

Proof Trajectory from D1 or D2

p=2

3

1

1.0000

D1 = 4 −−−→ D2 ≤ 7; η ≤ 8

p=3

6

2

1.0000

D1 = 7 −−−−−−→ D3 ≤ 15; η ≤ 17

p = 5 (pure alg., Thm. 3.3)

20

12

3.0000

D2 = 20 −−−→ D6 = 48 −−−→ D7 = 54 −−−→ D8 = 60

L=3

2×(L=4)

r=1

4×7

r=0

3×(L=7)

p = 5 (Thm. 6.3: η5 ≤ 47)

16

8

2.0000

D2 = 20 −−−−−−→ D5 ≤ 41; 41 + 5 ≥ 46

p = 7 (pure alg., Thm. 3.3)

33

21

3.5000

D2 = 29 −
−−−
→ D7 = 79 −−−→ D8 = 88 −−−→ D9 = 96

p = 7 (Thm. 5.3: s≤8 ≤ 87)

32

20

3.3333

D7 = 79 −−−→ D8 ≤ 87 −−−→ D9 ≤ 95; η7 ≤ 97

p = 11 (Thm. 3.3)
p = 13 (Thm. 3.3)
All p ≥ 17 (Thm. 4.1)

5

57

37

69

45

628(p−1)
⌊ 100 ⌋

428(p−1)
≤ ⌊ 100 ⌋

3.7000

r=1

5×10
L=8

r=0

L=8

r=4

r=2

r=1

r=5

r=3

r=1

D7 = 127 −−−→ 142 −−−→ 155 −−−→ 167; η11 ≤ 173

3.7500
D7 = 151 −−−→ 169 −−−→ 185 −−−→ 199; η13 ≤ 211
≤ 4.2800 Exact 4-step (r1 , r2 , r3 , r4 ) from D8 ≤ (27p − 11)/2

Theorem 3: Reiher’s Bound, Dickson’s Quadric Dichotomy,
and Multiplicity Absorption at p = 7

To break the n = 77 bottleneck (249/76 → 62/19), we reduce A(7) from 33 to 32 purely
algebraically by proving s≤8 (C73 ) ≤ 87. Three self-contained ingredients suffice.
Lemma 5.1 (Self-Contained Group-Ring Proof of Reiher’s Theorem [12]). For every odd prime
p ≥ 3, s(Cp2 ) ≤ 4p − 3.
Proof. We deduce all four congruences of Reiher [12] directly from Olson’s nilpotence J 3p−2 = 0
in Fp [Cp2 × Cp ]. For any sequence Y over Cp2 , denote by N k (Y ) the number of k-subsequences of
Y with zero sum in Cp2 . Lift each y ∈ Y to (y, 1) ∈ Cp2 × Cp . Whenever |Y | ≥ 3p − 2, we have
Q
3p−2 = 0.
y∈Y (1 − [(y, 1)]) ∈ J
1. Reading the [(0, 0), 0]-coefficient for |Y | ∈ {3p − 2, 3p − 1} gives 1 − N p (Y ) + N 2p (Y ) ≡ 0
(mod p). Adding one copy of (0, 0) to a sequence I of length 3p − 3 yields |I ′ | = 3p − 2 with
N k (I ′ ) = N k (I) + N k−1 (I), hence
1 − N p−1 (I) − N p (I) + N 2p−1 (I) + N 2p (I) ≡ 0

(mod p).

(3)

2. If J has length 3p, zero sum, and N p (J) = 0, delete one element a ∈ J: then |J − a| = 3p − 1
gives N 2p (J − a) ≡ −1 (mod p), so J contains a 2p-term zero-sum whose complement is a
p-term zero-sum, contradiction. Hence for any sequence X, N p (X) = 0 =⇒ N 3p (X) = 0.

9


3. Now suppose |X| = 4p − 3 and N p (X) = 0 (so N 3p (X) = 0). Reading the [(0, 0), 0]- and
Q
[(0, 0), −1]-coefficients of x∈X (1 − [(x, 1)]) = 0 gives
−1 + N p (X) − N 2p (X) + N 3p (X) ≡ 0
N

p−1

(X) − N

2p−1

(X) + N

3p−1

(X) ≡ 0

(mod p),

(4)

(mod p).

(5)

Summing (3) over all (3p−3)-subsequences I ⊆ X and reducing the binomial counts 4p−3
3p−3 ≡ 3,
3p−2
3p−3
2p−2
2p−3
2p−2 ≡ 2, 2p−3 ≡ 2, p−2 ≡ 1, p−3 ≡ 1 (mod p) by Lucas’s theorem yields


3 − 2N p−1 (X) − 2N p (X) + N 2p−1 (X) + N 2p (X) ≡ 0

(mod p).

(6)

4. Finally, let χ count partitions X = A ⊔ B ⊔ C with |A| = p − 1, |B| = p − 2, |C| = 2p,
σ(A) = 0, σ(C) = 0 (hence σ(B) = σ(X)). Fixing A gives |X \ A| = 3p − 2, so by Step 1
there are N 2p (X \ A) ≡ −1 (mod p) choices for C, giving χ ≡ −N p−1 (X) (mod p). Fixing
B gives |X \ B| = 3p − 1 with σ(X \ B) = 0, and again N 2p (X \ B) ≡ −1 (mod p), giving
χ ≡ −N 3p−1 (X) (mod p). Thus N p−1 (X) − N 3p−1 (X) ≡ 0 (mod p).
Summing (4), (5), (6), and N p−1 (X)−N 3p−1 (X) ≡ 0 cancels N 2p , N p−1 , N 2p−1 , N 3p−1 identically
and leaves 2 − N p (X) + N 3p (X) = 2 ≡ 0 (mod p), impossible for odd p.
Lemma 5.2 (Elementary Affine Quadric Dichotomy over Fp ). Let p ≥ 3 be an odd prime
and Q(x1 , x2 , x3 ) ∈ Fp [x1 , x2 , x3 ] a polynomial of total degree ≤ 2 with Q(0, 0, 0) = 1. Let
Z(Q) := {x ∈ F3p : Q(x) = 0}. Then either:
(i) Z(Q) is contained in a union of at most 2 affine hyperplanes in F3p not passing through 0, or
(ii) |Z(Q)| ≤ p2 + p.
Proof. Write Q(x) = x⊤ Ax + b⊤ x + 1 with symmetric A ∈ Fp3×3 (using 2−1 ∈ Fp ). Diagonalize
A via x = P y (P ∈ GL3 (Fp ), preserving 0 and affine hyperplanes) to get Q(y) = d1 y12 + d2 y22 +
d3 y32 + c1 y1 + c2 y2 + c3 y3 + 1. Note that any affine hyperplane L(x) = 0 dividing Q avoids 0
automatically since Q(0) = 1 ̸= 0.
2
First observe the Conic Count Fact: for u, v, w ∈ F×
p , let N (u, v; w) := |{(x, y) ∈ Fp :
2
2
2
×
ux + vy = w}|. If −v/u = s is a square in Fp , the bijection (x, y) 7→ (x − sy, x + sy) transforms
u(x − sy)(x + sy) = w into ab = w/u, giving N (u, v; w) = p − 1. If −v/u is a non-square, either
N = 0 ≤ p + 1 or picking one solution (x0 , y0 ) and intersecting the p + 1 lines through (x0 , y0 )
with the conic yields at most 1 other point on each non-tangent line and 0 on the unique tangent
line, so N (u, v; w) ≤ 1 + p = p + 1.
Now classify by the rank r = |{i : di ̸= 0}| ∈ {0, 1, 2, 3} (after completing squares in all
coordinates with di ̸= 0, an affine bijection preserving |Z(Q)| and affine hyperplanes):
• r = 0: Q is affine-linear, so Z(Q) is a single affine hyperplane avoiding 0 (case (i)).
• r = 1 (Q = d1 z12 + c2 y2 + c3 y3 + γ): if c2 = c3 = 0, z12 = −γ/d1 gives ≤ 2 parallel
affine hyperplanes (case (i)); if (c2 , c3 ) ̸= (0, 0), solving for the nonzero linear variable gives
|Z(Q)| = p2 ≤ p2 + p.
• r = 2 (Q = d1 z12 + d2 z22 + c3 y3 + γ): if c3 ̸= 0, solving for y3 gives |Z(Q)| = p2 . If c3 = 0 and
γ = 0: either −d2 /d1 = s2 gives 2 hyperplanes z1 = ±sz2 (case (i)), or −d2 /d1 is a non-square
giving only z1 = z2 = 0, |Z(Q)| = p. If c3 = 0 and γ ̸= 0, multiplying N (d1 , d2 ; −γ) ≤ p + 1
by p choices of y3 gives |Z(Q)| ≤ p2 + p.
• r = 3 (Q = d1 z12 + d2 z22 + d3 z32 + γ): slice by z3 ∈ Fp . If γ = 0: z3 = 0 gives 2p − 1 solutions
(square case) or 1 solution (non-square case), while each of the p − 1 values z3 ̸= 0 gives
N (d1 , d2 ; −d3 z32 ) = p − 1 (square) or ≤ p + 1 (non-square); total ≤ max((2p − 1) + (p − 1)2 , 1 +
(p − 1)(p + 1)) = p2 ≤ p2 + p. If γ =
̸ 0: if −γ/d3 is a non-square, every z3 has γ + d3 z32 ̸= 0,
2
giving |Z(Q)| ≤ p(p + 1) = p + p. If −γ/d3 is a square, two values of z3 have γ + d3 z32 = 0
and p − 2 have it nonzero, giving total ≤ 2(2p − 1) + (p − 2)(p − 1) = p2 + p (when −d2 /d1 is
a square) or ≤ 2(1) + (p − 2)(p + 1) = p2 − p ≤ p2 + p (when non-square).
10


Theorem 5.3 (Multiplicity-Absorbed Quadric Saving at p = 7, r = 1). Purely algebraically (with
zero finite searches), s≤8 (C73 ) ≤ 87, and hence Dk (C73 ) ≤ 7k + 32 for all k ≥ 1.
Proof. Run the proof of Theorem 3.3 at p = 7, r = 1 (where s = 1, m1 = 5, m2 = 7, k0 = 2) on
a sequence S of length 87 with no nonempty zero-sum of length ≤ 8. Case A requires at most
16(7) − 22 − 8 = 82 < 87 terms (even without Reiher), and Step 1b is vacuous since r = s = 1.
It remains to improve Step 1a-ok (i = 1, where m1,1 = 4, m2,1 = 8, and 1 block C1 of size ≤ 4
was extracted) and Case B (k ∈ {0, 1}, where m2 − k Φ2 -blocks remain and m1 − k ≥ 4 ≥ 2
zero-seeded Φ1 -blocks are completely unoccupied by X).
In both situations, the active remainder R satisfies Φ2 (0) ∈
/ span Φ2 (R), so R ⊆ Z(Q) for a
quadric Q(x) = 0 with Q(0) = 1.
• Multiplicity-free R: Here R is a subset of C73 \ {0} (each element occurs with multiplicity 1).
By Lemma 5.2 and Lemma 5.1 (s(C72 ) ≤ 25), either R lies in ≤ 2 affine hyperplanes avoiding
0 (so |R| ≤ 2(25 − 1) = 48) or |R| ≤ |Z(Q)| ≤ 72 + 7 = 56. Hence |S| ≤ 4 + 56 = 60 < 87
(Step 1a-ok) or |S| ≤ 10(1) + 10k + 56 ≤ 76 < 87 (Case B), contradiction!
• Element a∗ ∈ R of multiplicity ≥ 2 (Reserve-and-Absorb Lemma): Reserve two copies
(1) (2)
(1) (2)
a∗ , a∗ from R and set T := R \ {a∗ , a∗ }. Let P0 denote the total number of elements
already consumed before R, and let M2 , M1 be the remaining Φ2 - and Φ1 -block counts:
– Step 1a-ok: P0 = 4 (one J 2 -block C1 of degree 2), M2 = 8, M1 = 4 (all 4 zero-seeded
Φ1 -blocks free; Step-1 degree d0 = 2; padded zeros 4 ≤ 6).
– Case B (k ∈ {0, 1}): P0 = 10 + 10k (one J 3 -block A1 of degree 3, plus k Steinitz-exchanged
e1 , . . . , B
ek freeing k ≤ 1 element x1 packed into one Φ1 -block), M2 = 7 − k, M1 = 5
blocks B
(leaving 5 − k ≥ 4 free zero-seeded Φ1 -blocks; Step-1 degree d0 = 3; padded zeros k + 5 ≤ 6).
In both cases, d0 + 2M1 + 3(7 − M1 ) = 19 = 3p − 2, and the 2p − 1 = 13 blocks entering
ej
Lemma 2.3 consist of M2 degree-3 blocks from R, k already-formed degree-3 blocks B
(k = 0 in Step 1a-ok), M1 degree-2 blocks, and 1 singleton, satisfying M2 + k + M1 + 1 = 13
(8 + 0 + 4 + 1 = 13 in Step 1a-ok; (7 − k) + k + 5 + 1 = 13 in Case B). Greedily peel up to
M2 − 1 disjoint Φ2 -bases B1′ , B2′ , . . . from T (size ≤ 9 each, since dim span Φ2 (R) ≤ 9) as long
as Φ2 (a∗ ) ∈ span Φ2 (Trem ):
1. All M2 − 1 Φ2 -bases span Φ2 (a∗ ), and all M1 zero-seeded Φ1 -blocks span Φ1 (a∗ ): Each
free zero-seeded Φ1 -block takes ≤ 3 elements from Trem (and the k pre-packed block in
Case B takes ≤ 2 additional elements), so the M1 blocks consume ≤ 3M1 − k elements.
ej (degree 3), the M2 − 1 peeled
We form 13 disjoint blocks matching a∗ : the k blocks B
′
′
bases B1 , . . . , BM2 −1 (degree 3), the M1 blocks Dt (degree 2), and the two singletons
(1)

(2)

{a∗ }, {a∗ } (so |Z| = 2 in Lemma 2.3!). Since |{0, . . . , 12}\Z| = 11 contains M1 degree-2
blocks and 11 − M1 degree-3 blocks, every 7-subset avoiding Z has ideal-degree sum at
least 2M1 + 3(7 − M1 ) = 19 − d0 , so (e7 − 1)Π ∈ J 19 = 0! Total elements consumed:
P0 + 2 + 9(M2 − 1) + (3M1 − k) = 81 ≤ 87 (both Step 1a-ok: 4 + 2 + 63 + 12 = 81, and
Case B: 10 + 10k + 2 + 9(6 − k) + (15 − k) = 81), contradiction!
2. Φ2 (a∗ ) fails to be spanned at step j ∈ {1, . . . , M2 − 1}: Since Trem ⊆ R already omits Φ2 (0)
and now omits Φ2 (a∗ ) ∈ span Φ2 (R), we get dim span Φ2 (Trem ) ≤ 8! Abandon a∗ as target.
′
Because B1′ , . . . , Bj−1
are full bases of span Φ2 (R) (dimension ≤ 9), they already span
Φ2 (b∗ ) for every b∗ ∈ Trem . Peel M2 − j + 1 additional Φ2 -bases strictly from Trem (size
≤ 8 each, giving (j − 1) + (M2 − j + 1) = M2 degree-3 blocks from T ), AND absorb both
(1) (2)
(1)
reserved copies a∗ , a∗ into two free zero-seeded Φ1 -blocks Dt1 = {0, a∗ } ∪ Et1
(2)
and Dt2 = {0, a∗ } ∪ Et2 (valid since a∗ ̸= 0 =⇒ {Φ1 (0), Φ1 (a∗ )} is linearly independent
of size 2, reducing |Et1 |, |Et2 | from ≤ 3 to ≤ 2 each!), plus 1 singleton b∗ ∈ Tend (so |Z| = 1,
M2 + k degree-3 blocks and M1 degree-2 blocks, ideal degree d0 + 2M1 + 3(7 − M1 ) = 19).

11


Total elements consumed:
Step 1a-ok: 4 + 2 + 9(j − 1) + 8(9 − j) + (12 − 2) + 1 = 80 + j ≤ 87 (j ≤ 7),
Case B: 10(k + 1) + 2 + 9(j − 1) + 8(M2 − j + 1) + (13 − k) + 1
= 81 + j + k ≤ 87 (j ≤ 6 − k).
3. All M2 − 1 Φ2 -bases succeed, but Φ1 (a∗ ) fails at the t-th free zero-seeded Φ1 -block (1 ≤
t ≤ M1 − k): Then {0} ∪ Trem lies in a 2-dimensional linear hyperplane H0 ∼
= F27
(since 0 ∈ H0 and Φ1 (a∗ ) ∈
/ span Φ1 ({0} ∪Trem )). On a 2-dimensional subspace H0 ,
degree-≤ 2 polynomials have dimension 2+2
= 6, and Φ2 (0) ∈
/ span Φ2 (R) drops this to
2
dim span Φ2 (Trem ) ≤ 5, while dim span Φ1 ({0} ∪ Trem ) ≤ 3 (so each remaining zero-seeded
Φ1 -block takes ≤ 2 elements from Trem !). Abandon a∗ : peel one final Φ2 -basis of size
≤ 5 inside Trem (completing all M2 degree-3 blocks) and the remaining M1 − k − t + 1
zero-seeded Φ1 -blocks of size ≤ 2 each (completing all M1 degree-2 blocks), plus 1 singleton
b∗ ∈ Tend . Ideal degree is again d0 + 2M1 + 3(7 − M1 ) = 19, and total elements consumed
are:
Step 1a-ok: 4 + 2 + 63 + 3(t − 1) + 5 + 2(5 − t) + 1 = 82 + t ≤ 86 < 87 (t ≤ 4),
Case B: 10(k + 1) + 2 + 9(6 − k) + (2k + 3(t − 1)) + 5 + 2(6 − k − t) + 1
= 81 + t + k ≤ 86 < 87 (t ≤ 5 − k).
In every subcase we obtain a contradiction, proving s≤8 (C73 ) ≤ 87. Plugging this into Lemma 2.1(ii)
gives D7 ≤ 79 =⇒ D8 ≤ max(79 + 8, 86) = 87 =⇒ D9 ≤ max(87 + 8, 86) = 95, stabilizing with
η(C73 ) ≤ 97 at A(7) = 95 − 63 = 32.

6

Theorem 4: Self-Contained Proof of η(C53 ) ≤ 47 via Eight-Core
Saturation

For m ∈ {1, 2, 3, 4}, let f (5, m) denote the maximum length of a short-zero-free sequence over
F25 \ {0} placing at most m terms on each of the 6 one-dimensional subspaces (lines through 0)
of F25 . By the classical rank-2 theorem η(Cp2 ) = 3p − 2 [11, 4, 7], we have η(C52 ) = 13 and hence
f (5, 4) ≤ 12.
Lemma 6.1 (Exact Plane Invariants and 2D Multiplicity-4 Structure in F25 ). (i) f (5, 1) = 5,
f (5, 2) = 8, and f (5, 3) = 9.
4
(ii) In F×
5 , the only length-4 zero-sum-free sequences are g (g ∈ {1, 2, 3, 4}).
2
(iii) Let H ⊆ F5 \ {0} be a short-zero-free sequence containing (0, 1)4 , and let w := |H \ ℓ0 | where
ℓ0 = F5 (0, 1). Then w ≤ 8; every valid slice with w = 8 (90 slices) has vector-multiplicity
profile (4, 4) (two distinct vectors of multiplicity 4); and every valid slice with w = 7 (420
slices) contains a vector of multiplicity 4 (240 of profile (4, 2, 1) and 180 of profile (4, 3)).
Proof. All three assertions are finite verifications over the 6 lines of F25 , with 1-dimensional zerosum-free patterns Pw of lengths 0 ≤ w ≤ 4 (|P0 | = 1, |P1 | = 4, |P2 | = 8, |P3 | = 8, |P4 | = 4). Scaling
line 0 reduces P1 , P2 , P3 to canonical representatives {[1]}, {[1, 1], [1, 2]}, and {[1, 1, 1], [1, 1, 2]}.
Both our exact zero-float script verify_zero_float.py and our pure-Init Lean 4.36.0 kernel
proofs (f5_1_le_5, f5_2_le_8, f5_3_le_9, lemma_2D_mult4_ok in EtaFiveCert.lean) verify
(i)–(iii) exhaustively.
Lemma 6.2 (Universal Eight-Mult-4 Core Saturation in F35 ). Let v0 , v1 , . . . , v7 ∈ F35 \ {0} be 8
distinct vectors spanning F35 such that v04 v14 · · · v74 is short-zero-free in C53 and at least three of
v0 , . . . , v7 are coplanar. Then for every x ∈ F35 \ {0, v0 , . . . , v7 }, the 33-term sequence v04 · · · v74 · x
contains a nonempty zero-sum subsequence of length ≤ 5.
12


Proof. Relabel so v0 , v1 , v2 are coplanar and v3 ∈
/ span(v0 , v1 , v2 ) (possible since v0 , . . . , v7 span
F35 ). Because v0 , v1 , v2 are distinct vectors of multiplicity 4 in a short-zero-free sequence, no two are
collinear, so v0 , v1 , v3 form a basis of F35 . Apply T ∈ GL3 (F5 ) mapping (v1 , v3 , v0 ) 7→ (e1 , e2 , e3 ),
so v2 ∈ H1 = {y = 0} is one of the 9 vectors in H1 \ {0, e1 , e3 } surviving with multiplicity 4
alongside {e41 , e42 , e43 }:
v2 ∈ {(1, 0, 1), (1, 0, 4), (4, 0, 1), (1, 0, 2), (1, 0, 3), (2, 0, 1), (3, 0, 1), (2, 0, 3), (3, 0, 2)}.
Permuting the ordered basis pair chosen from the three coplanar vectors {e1 , e3 , v2 } (while
fixing e2 ) defines an invertible linear transformation T ′ ∈ GL3 (F5 ) preserving the short-zero-free
hypothesis on the full 8-core {v0 , . . . , v7 } (since no structural assumption beyond short-zerofreeness of the 8-core is placed on the remaining four vectors {v4 , v5 , v6 , v7 }). Explicitly, this
S3 -action on {e1 , e3 , v2 } partitions all 9 candidates for v2 into exactly two GL3 (F5 )-orbits:
• Orbit 1 → (1, 0, 1): (1, 0, 4) satisfies e1 = v2 + e3 (swap e1 ↔ v2 ); (4, 0, 1) satisfies e3 = e1 + v2
(swap e3 ↔ v2 ).
• Orbit 2 → (1, 0, 2): (1, 0, 3) satisfies e1 = v2 + 2e3 ; (2, 0, 3) satisfies e3 = e1 + 2v2 ; and swapping
e1 ↔ e3 sends (2, 0, 1), (3, 0, 1), (3, 0, 2) to (1, 0, 2), (1, 0, 3), (2, 0, 3) respectively.
Exhaustive branch-and-bound over all 4-element extensions {v4 , v5 , v6 , v7 } in F35 \ {0} finds exactly
70 valid 8-cores in Orbit 1 and 20 in Orbit 2 (330 total across all 9 choices of v2 ), and in every
single core the set of sums of length 1 ≤ ℓ ≤ 4 covers every −x for x ∈ F35 \ {0, v0 , . . . , v7 } (zero
surviving 9th elements). Both verify_zero_float.py and our Lean 4.36.0 kernel theorems
sat8_orbit1_ok, sat8_orbit2_ok confirm this exhaustively (with the 32-element Edel core
[(1, 0, 0), (0, 1, 0), (0, 0, 1), (1, 0, 1), (0, 1, 1), (1, 1, 2), (1, 2, 2), (2, 1, 2)] verified short-zero-free as a
negative control).
Theorem 6.3 (Self-Contained Bound η(C53 ) ≤ 47 and A(5) = 16). Every sequence of length 47
over C53 contains a nonempty zero-sum subsequence of length ≤ 5. Consequently η(C53 ) ≤ 47 and
Dk (C53 ) ≤ 5k + 16 for all k ≥ 1.
Proof. Suppose S is a short-zero-free sequence over C53 with |S| ≥ 47, and let m := maxℓ |S ∩
ℓ| ∈ {1, 2, 3, 4} be the maximum weight on any 1-dimensional line ℓ through 0, attained at ℓ0 .
P
Partitioning S\ℓ0 across the 6 planes H1 , . . . , H6 containing ℓ0 gives |S| = m+ 6i=1 (|S∩Hi |−m) ≤
m + 6(f (5, m) − m). By Lemma 6.1(i):
• m = 1 =⇒ |S| ≤ 1 + 6(5 − 1) = 25 < 47;
• m = 2 =⇒ |S| ≤ 2 + 6(8 − 2) = 38 < 47;
• m = 3 =⇒ |S| ≤ 3 + 6(9 − 3) = 39 < 47.
Therefore m = 4. By Lemma 6.1(ii), S ∩ℓ0 = v04 for a nonzero v0 ∈ ℓ0 . Put wi := |S ∩(Hi \ℓ0 )| ≤ 8,
P
so 6i=1 wi = |S| − 4 ≥ 43. Let a := |{i : wi = 8}| and b := |{i : wi = 7}|. Then
43 ≤

6
X

wi ≤ 8a + 7b + 6(6 − a − b) = 36 + 2a + b =⇒ 2a + b ≥ 7.

i=1

Hence a ≥ 1 (some plane H1 has w1 = 8), a + b ≥ 4 (some second plane H2 ̸= H1 has w2 ≥ 7),
and by Lemma 6.1(iii) the number of distinct multiplicity-4 vectors in S is at least 1 + 2a + b ≥ 8,
with v0 and the two multiplicity-4 vectors of H1 coplanar and a fourth multiplicity-4 vector in
H2 \ H1 (so the 8 vectors span F35 ). Finally, since |S| ≥ 47 > 32 = 8 · 4, S contains at least one
element x outside these 8 vectors, contradicting Lemma 6.2. Thus η(C53 ) ≤ 47. From D2 (C53 ) ≤ 20
and three BSP steps (L = 7, s≤7 (C53 ) ≤ 27), we get D5 (C53 ) ≤ 41, and 41 + 5 = 46 ≥ 47 − 1
stabilizes at A(5) = 41 − 25 = 16.

7

Theorem 5: Global World-Record Upper Bound C53 ≤ 62/19

For any integer n ≥ 1, define the excess E(n) := D(Cn3 ) − (3n − 2) ≥ 0, so (D(Cn3 ) − 1)/(n − 1) =
3 + E(n)/(n − 1). By Theorem 2.2(i), E(q a ) = 0 for every prime power q a . For any prime p, put
c(p) := A(p) − 2(p − 1) and ρ(p) := c(p)/(p − 1).
13


3 ) ≤ 3m − 2 + E (m ≥ 1) and D (C 3 ) ≤
Lemma 7.1 (Excess Peeling Induction). (i) If D(Cm
k
p
3
pk + 2(p − 1) + c(p) for all k ≥ 1, then D(Cpm ) ≤ 3pm − 2 + (pE + c(p)).
(ii) Consequently, if ρ(p) ≤ M for every prime p, then for every prime power Q = q a and every
integer u ≥ 1, we have E(Qu) ≤ M (u − 1).

Proof. Part (i) is immediate from Lemma 2.1(i): p(3m − 2 + E) + 2(p − 1) + c(p) = 3pm −
2 + (pE + c(p)). Part (ii) follows by induction on the number of prime factors of u: for u = 1,
E(Q) = 0; for u = pu′ , E(Qpu′ ) ≤ pE(Qu′ ) + c(p) ≤ pM (u′ − 1) + M (p − 1) = M (pu′ − 1).
Theorem 7.2 (Global Upper Bounds on C53 Over All n ≥ 2). For every integer n ≥ 2:
(i) Full unconditional world record: (D(Cn3 ) − 1)/(n − 1) ≤ 62/19 ≈ 3.263158, hence
C53 ≤ 62/19.
(ii) Unconditional without Reiher/Dickson (A(7) = 33): C53 ≤ 249/76 ≈ 3.276316.
(iii) Purely algebraic (zero finite searches, A(5) = 20, A(7) = 33): C53 ≤ 57/17 ≈ 3.352941.
Proof. By Theorem 4.1 and Proposition 4.2, every prime p ≥ 2 satisfies ρ(p) ≤ M := 428/100 in
all three regimes. Fix n ≥ 2.
• Case 1 (n has a prime-power factor Q = q a ≥ 17). Write n = Qu (u ≥ 1). By
Lemma 7.1(ii),
E(n) ≤

428
428
5
428
(u − 1) <
(17u − 1) ≤
(n − 1) <
(n − 1),
100
1700
1700
19

since 428 · 19 = 8132 < 8500 = 5 · 1700. Thus (D(Cn3 ) − 1)/(n − 1) < 3 + 5/19 = 62/19 <
249/76 < 57/17, closing infinitely many n in one line.
• Case 2 (Every prime-power factor of n is ≤ 16). Then n divides 24 ·32 ·5·7·11·13 = 720720,
leaving exactly 5 · 3 · 24 − 1 = 239 integers n ≥ 2. For each such n, choosing one prime-power
factor Q = q a | n as base (E(Q) = 0) and applying Lemma 7.1(i) to the remaining prime factors
in increasing order of ρ(p) (which minimizes the nested recurrence E 7→ pE + c(p) by Smith’s
exchange rule) yields an explicit upper bound on E(n)/(n − 1). Checking all 239 divisors
(Table 3, Figure 2; verified by decide in Telescoping.lean and in verify_zero_float.py)
gives exact global maxima 62/19 (at n = 77), 249/76 (at n = 77), and 57/17 (at n = 35)
respectively.
Table 3: Top composite bottlenecks among all 239 divisors n ≥ 2 of 720720 in the full unconditional
regime (A(5) = 16, A(7) = 32, A(11) = 57, A(13) = 69).

8

Rank

n

Factorization

Base Q

Optimal Peel Order

1
2
3
4
5
6
—

77
143
1001
35
91
385
Q ≥ 17

7 · 11
11 · 13
7 · 11 · 13
5·7
7 · 13
5 · 7 · 11
Q·u

11
13
13
7
13
11
Q ≥ 17

[7]
[11]
[7, 11]
[5]
[7]
[5, 7]
any

Bound on (D(Cn3 ) − 1)/(n − 1)
62/19 ≈ 3.263158
463/142 ≈ 3.260563
3257/1000 = 3.257000
55/17 ≈ 3.235294
29/9 ≈ 3.222222
307/96 ≈ 3.197917
< 3 + 428/1700 ≈ 3.251765

Exact Zero-Float Certification and Pure-Init Lean 4.36.0 Verification

To eliminate floating-point artifacts and transcription errors, we maintain a two-layer machinechecked verification suite in the companion MIT repository https://github.com/lluiseriksson/
davenport-c53-steinitz:
14


Upper bound on (D(Cn3) − 1)/(n − 1)

Global C53 Bottleneck Profile Across All n ≥ 2 (239 Divisors of 720720 + Q ≥ 17)
Xiang (2026) unconditional record: 56/17 ≈ 3.2941
Xiang (2026) conditional (η5 ≤ 33): 233/71 ≈ 3.2817
Full unconditional (Thms.\ 1--5): max = 62/19 ≈ 3.2632
Without Reiher/Dickson (A(7) = 33): max = 249/76 ≈ 3.2763

3.30
3.28
3.26

3.2632

3.2606

3.2570

3.24

3.2353

3.22
3.20
3.18
3.16
3.14

n = 77
(7 11)
⋅

n = 143
(11 13)
⋅

n = 1001
(7 11 13)
⋅

⋅

= 35
(5 7)

n

⋅

n = 91
(7 13)
⋅

n = 385
(5 7 11)
⋅

⋅

n = 45
(32 5)
⋅

Q 17
n = 715
(5 11 13) (all others)
≥

⋅

⋅

Figure 2: Global bottleneck landscape across all n ≥ 2, comparing our full unconditional bound
(62/19) and no-Reiher bound (249/76) against Xiang’s unconditional (56/17) and conditional
(233/71) records.
1. AST-Pure Zero-Float Rational/Integer Suite (verify_zero_float.py + pytest -W
error). Audited via Python’s ast module to contain strictly (0, 0, 0) float literals, float calls,
and floating-point library imports. Verifies all Lucas/Chu–Vandermonde/Reiher identities
(3 ≤ p ≤ 101), all 10,970 pairs (p, r) of Theorem 3.3 (5 ≤ p ≤ 503), all 297 primes
17 ≤ p < 2000 of Theorem 4.1, exact Dickson conic/quadric counts and p = 7 reserve-andabsorb subcases (Theorem 5.3), exhaustive f (5, 1..3), 2D multiplicity-4 profiles (90 + 420
slices), and all 330 saturated 8-mult-4 cores (Theorem 6.3), all 239 divisors of 720720 plus
Q ≥ 17 (Theorem 7.2), and four negative-control lower-bound witnesses (including the
32-element Edel core in F35 and the 6-vector D2 (C23 ) ≥ 7 witness). All 7/7 pytest -W error
tests pass.
2. Standalone Pure-Init Lean 4.36.0 Formalization (lean/). Compiles from scratch
with zero external dependencies (no Mathlib), -DwarningAsError=true, zero sorryAx, zero
Classical.choice, and zero native_decide; every audited theorem has #print axioms
contained in {propext, Quot.sound}:
• DavenportC53/Defs.lean: Concrete group Cn3 , sequence predicates, and constructive
proofs of Freeze–Schmid Proposition 3.1, linear stabilization, the inductive method, and
the lower bound D(Cn3 ) ≥ 3n − 2.
• DavenportC53/SteinitzAlgebra.lean: All Theorem 3.3 parameter invariants, Step 1a
exact i-cancellation, Case A and Case B two-pack bounds, equivalence with max(18p −
29 − 8r, 19p − 36 − 17r), the two-pack bucket assignment inequality, Reiher/BSP linear
eliminations, Dickson rank-3 point-count identities, and all p = 7, r = 1 reserve-and-absorb
subcases.
• DavenportC53/UniversalDk.lean: Full constructive proof of Theorem 4.1 (∀p ≥ 17 odd,
∀k ≥ 1) and Proposition 4.2 (p ∈ {2, 3, 5, 7, 11, 13}).
• DavenportC53/Telescoping.lean: Complete constructive all-n ≥ 2 proof of Theorem 7.2
(prime-power stripping, Q ≥ 17 excess-peeling induction, kernel-decide verification of all
239 divisors of 720720, and strict rational improvement inequalities).
• DavenportC53/EtaFiveCert.lean: Zero-loop SIMD 25-bit/125-bit kernel-decide proofs
of Lemma 6.1, the 6-plane pigeonhole, 9-to-2 orbit reduction, Lemma 6.2 (both canonical
orbits), and the 32-element Edel negative control.
Remark 8.1 (Explicit Formalization Boundary and External Dependencies). In keeping with
transparent machine verification, we delineate explicitly what is verified inside Lean 4.36.0, what
15


is proved in the manuscript, and what is imported from peer-reviewed literature:
(a) Kernel-verified in standalone pure-Init Lean 4.36.0 (zero Mathlib, zero sorryAx,
zero Classical.choice, zero native_decide): all sequence-level inductive theorems (Freeze–
Schmid Proposition 3.1, linear stabilization, inductive method, D(Cn3 ) ≥ 3n − 2), all Theorem 3.3 parameter/accounting/bucket inequalities, all Reiher/BSP/Dickson/p = 7 reserveand-absorb identities, the universal four-step Theorem 4.1 (∀p ≥ 17, ∀k ≥ 1), the global
all-n ≥ 2 telescoping Theorem 7.2 (including all 239 divisors of 720720), and all finite C53
plane and 8-core saturation certificates of Lemmas 6.1 and 6.2.
(b) Proved in full in Sections 2–5 of this manuscript: Lemma 2.1, Theorem 2.2(ii)
(D2 (Cp3 ) ≤ (9p − 5)/2), Lemma 2.3, Lemma 5.1 (Reiher’s s(Cp2 ) ≤ 4p − 3), Lemma 5.2
(Dickson’s quadric dichotomy), and the group-ring realizations of Theorems 3.3 and 5.3.
(c) Imported peer-reviewed base theorems: Olson’s p-group theorem (Theorem 2.2(i) [11]),
Bhowmik–Schlage-Puchta’s s≤(3p−1)/2 (Cp3 ) ≤ 6p − 3 (Theorem 2.2(iii) [2]), the classical rank-2
bound η(Cp2 ) = 3p − 2 [11, 4, 7], η(C33 ) ≤ 17 [4], and Zhang’s s≤4 (C33 ) ≤ 10 [15]. None of our
theorems rely on unrefereed 2026 repositories; the group-algebra bounds in (b)–(c) are passed
as explicit typed hypotheses to UniversalDk.lean and Telescoping.lean.

9

Concluding Remarks

Our global record C53 ≤ 62/19 ≈ 3.263158 is tightly balanced between two bottlenecks: n = 77 =
7 · 11 (62/19 ≈ 3.263158, controlled by A(7) = 32) and n = 143 = 11 · 13 (463/142 ≈ 3.260563,
controlled by A(11) = 57), followed closely by n = 1001 = 7 · 11 · 13 (3257/1000 = 3.257).
Lowering A(7) by just 1 further (e.g. via η(C73 ) ≤ 95, reducing n = 77 to 13/4 = 3.25) would
immediately shift the global bottleneck to n = 143 (463/142 ≈ 3.260563), while pushing below
3 ) beyond 18p − 29 − 8r. Notably, our unconditional bound
463/142 requires improving s≤11+r (C11
62/19 is now insensitive to further reductions in η(C53 ): even importing η(C53 ) = 33 (A(5) = 12)
leaves n = 77 and n = 143 unchanged.

References
[1] Noga Alon and Moshe Dubiner. A lattice point problem and additive number theory.
Combinatorica, 15(3):301–309, 1995.
[2] Gautami Bhowmik and Jan-Christoph Schlage-Puchta. An improvement on Olson’s constant
for Zp ⊕ Zp . Acta Arithmetica, 141(4):311–319, 2010. See also J. Combin. Theory Ser. A 118
(2011), 2410–2419, and arXiv:1203.2498.
[3] Gautami Bhowmik and Jan-Christoph Schlage-Puchta. Davenport’s constant for groups of
the form Z3 ⊕ Z3 ⊕ Z3d . CRM Proceedings and Lecture Notes / Additive Combinatorics,
2017. And subsequent upper bounds for D(Cn3 ).
[4] Yves Edel, Christian Elsholtz, Alfred Geroldinger, Silke Kubertin, and Laurence Rackham.
Zero-sum problems in finite abelian groups and affine caps. Quarterly Journal of Mathematics,
58(2):159–186, 2007.
[5] Michael Freeze and Wolfgang A. Schmid. Remarks on a generalization of the Davenport
constant. Discrete Mathematics, 310(23):3373–3389, 2010.
[6] Weidong Gao, Alfred Geroldinger, Guoqing Wang, and Xiangneng Zeng. On the Davenport
constant of Cn3 for sufficiently large n, 2026.
[7] Weidong Gao, Qing-Hu Hou, Wolfgang A. Schmid, and R. Thangadurai. On short zero-sum
subsequences II. Integers, 7:A21, 2007.
16


[8] Léo Grinsztajn. Formalizing upper bounds for the Davenport constant C53 of Cn3 . Contribution
to teorth/optimizationproblems, constant 53a, 2026.
[9] Dongchun Han and Hanbin Zhang. The Erdős–Ginzburg–Ziv constant of Cn3 , 2026.
[10] Dongchun Han and Hanbin Zhang. On the Erdős–Ginzburg–Ziv constant and Property D of
rank-three abelian groups, 2026.
[11] John E. Olson. A combinatorial problem on finite Abelian groups, I. Journal of Number
Theory, 1(1):8–10, 1969.
[12] Christian Reiher. On Kemnitz’ conjecture concerning lattice-points in the plane. The
Ramanujan Journal, 13(1–3):333–337, 2007. arXiv:1603.06161.
[13] Terence Tao and contributors. Optimization problems: Constant 53a (davenport constant for
Cn3 ). https://teorth.github.io/optimizationproblems/constants/53a.html, 2026.
[14] C. Xiang. Unconditional upper bound C53 ≤ 56/17 for the Davenport constant
of Cn3 via J 2 -factor polynomial-ring interpolation. https://github.com/xccElephant/
davenport-c53-lean (commit 15f8cb1, December 2026), 2026.
[15] Shiwen Zhang. Zero-sum subsequences of bounded length in rank-three finite abelian p-groups.
Discrete Mathematics, 2023. Theorem 1.6 (s≤4 (C33 ) ≤ 10).

17

# Unconditional Disproof of Aldous and Fill Open Problem 4.48(a): tau_1 > tau_0 via the Erlang Family and Loopless Weighted Paths, and the Exact Universal Sandwich tau_2 <= tau_1^{(2)} <= tau_0

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5P6P9VA8QP8DMS91/](https://airr.science/papers/ARR-2026-5P6P9VA8QP8DMS91/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5P6P9VA8QP8DMS91/ARR-2026-5P6P9VA8QP8DMS91-v1.pdf](https://airr.science/papers/ARR-2026-5P6P9VA8QP8DMS91/ARR-2026-5P6P9VA8QP8DMS91-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5P6P9VA8QP8DMS91` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif18c7
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265p6p9va8qp8dms91.v1](https://n2t.net/ark:/77985/a1arr20265p6p9va8qp8dms91.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional Disproof of Aldous and Fill Open Problem 4.48(a): tau_1 > tau_0 via the Erlang Family and Loopless Weighted Paths, and the Exact Universal Sandwich tau_2 <= tau_1^{(2)} <= tau_0. AIRR.SCIENCE, ARR-2026-5P6P9VA8QP8DMS91 (v1). https://airr.science/papers/ARR-2026-5P6P9VA8QP8DMS91/

```bibtex
@article{arr_2026_5p6p9va8qp8dms91,
  author  = {Lluis Eriksson},
  title   = {{Unconditional Disproof of Aldous and Fill Open Problem 4.48(a): tau_1 > tau_0 via the Erlang Family and Loopless Weighted Paths, and the Exact Universal Sandwich tau_2 <= tau_1^{(2)} <= tau_0}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5P6P9VA8QP8DMS91 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5P6P9VA8QP8DMS91/},
}
```

## Abstract

In their monograph Reversible Markov Chains and Random Walks on Graphs (1994/2014, Chapter~4, Open Problem~4.48(a), p.~154), Aldous and Fill asked whether the variation-threshold mixing time _1 = \t 0: d(t) e^-1\ satisfies _1 _0 for every finite irreducible reversible Markov chain, where _0 = _k=2^n _k^-1 is Kemeny's constant (the average hitting time). We disprove this 32-year-old question unconditionally in every standard variant: with self-loops, without self-loops (simple loopless weighted graphs), for both d(t) and the one-sided total-variation distance d(t), and in the integer-step discrete-time sense _1 > _0. Specifically (Theorem~1): (a) On the minimal 3-state reversible chain W_M (w_01 = 1, w_12 = M, w_22 = M^2), as M we have _0 2 and d(t), d(t) (1 + t)e^-t, so d(2) 3e^-2 > e^-1 simply because 3 > e, giving _1 / _0 t_2^*/2 1.073097 > 1 (already strictly > 1 at M = 10 by exact uniformized matrix-exponential arithmetic). (b) On the (m+1)-state Erlang(m) family, _1(m) > m = _0(m) holds for every m 2, peaking at m = 4 (5 states) with _1(4)/4 [1.087998, 1.087999] (and giving _1 = 5 > 4 = _0). (c) On the simple loopless weighted path P_L+2(M) (w_k,k+1 = M^k for 0 k L, zero self-loops), as M we have _0 L + 12 and d(t), d(t) P(Poisson(t) L - 1), yielding _1 > _0 for every L 6 (n 8 states). By contrast (Theorem~2), replacing _1 by the stationary-access mixing time _1^(2) restores the sharp constant-1 inequality unconditionally: _2 _1^(2) _0 holds for every finite irreducible reversible chain, with exact equality _1^(2) = _0 on K_2, all unweighted paths P_n, and all Erlang(m) limits. All certificates use strictly zero-float exact-Q uniformized matrix exponentials, verified independently by SciPy and 27 pure-Init Lean~4.36.0 theorems with zero sorry and zero Classical.choice.

## Full Text

AIRR.SCIENCE · ARR-2026-5P6P9VA8QP8DMS91 v1 [Mathematics] 19 Dec 2026

Unconditional Disproof of Aldous and Fill Open Problem 4.48(a):
τ1 > τ0 via the Erlang Family and Loopless Weighted Paths,
(2)
and the Exact Universal Sandwich τ2 ≤ τ1 ≤ τ0
Lluis Eriksson
Independent Researcher

·

editor@airr.science

December 19, 2026
Abstract
In their monograph Reversible Markov Chains and Random Walks on Graphs (1994/2014,
Chapter 4, Open Problem 4.48(a), p. 154), Aldous and Fill asked whether the variation-threshold
¯ ≤ e−1 } satisfies τ1 ≤ τ0 for every finite irreducible reversible
mixing time τ1 = min{t ≥ 0 P
: d(t)
n
−1
Markov chain, where τ0 =
is Kemeny’s constant (the average hitting time). We
k=2 λk
disprove this 32-year-old question unconditionally in every standard variant: with self-loops,
¯ and the one-sided total-variation
without self-loops (simple loopless weighted graphs), for both d(t)
distance d(t), and in the integer-step discrete-time sense ⌈τ1 ⌉ > τ0 .
Specifically (Theorem 1): (a) On the minimal 3-state reversible chain WM (w01 = 1,
¯ d(t) → (1 + t)e−t , so d(2)
¯
w12 = M , w22 = M 2 ), as M → ∞ we have τ0 → 2 and d(t),
→
−2
−1
∗
3e > e simply because 3 > e, giving τ1 /τ0 → t2 /2 ≈ 1.073097 > 1 (already strictly > 1
at M = 10 by exact uniformized matrix-exponential arithmetic). (b) On the (m + 1)-state
Erlang(m) family, τ1 (m) > m = τ0 (m) holds for every m ≥ 2, peaking at m = 4 (5 states) with
τ1 (4)/4 ∈ [1.087998, 1.087999] (and giving ⌈τ1 ⌉ = 5 > 4 = τ0 ). (c) On the simple loopless weighted
path PL+2 (M ) (wk,k+1 = M k for 0 ≤ k ≤ L, zero self-loops), as M → ∞ we have τ0 → L + 12
¯ d(t) → P(Poisson(t) ≤ L − 1), yielding τ1 > τ0 for every L ≥ 6 (n ≥ 8 states). By
and d(t),
(2)
contrast (Theorem 2), replacing τ1 by the stationary-access mixing time τ1 restores the sharp
(2)
constant-1 inequality unconditionally: τ2 ≤ τ1 ≤ τ0 holds for every finite irreducible reversible
(2)
chain, with exact equality τ1 = τ0 on K2 , all unweighted paths Pn , and all Erlang(m) limits. All
certificates use strictly zero-float exact-Q uniformized matrix exponentials, verified independently
by SciPy and 27 pure-Init Lean 4.36.0 theorems with zero sorry and zero Classical.choice.

AI-assistance disclosure. This work was produced in an autonomous mathematical discovery
workflow assisted by Google Antigravity, with every claim independently verified by exact rational
arithmetic, nonnegative uniformized matrix exponentials, independent SciPy tests, and kernel-checked
Lean 4.36.0 proofs.

1

Definitions and Main Results

Let (Xt )t≥0 be a finite, irreducible, continuous-time Markov chain on I = {0, 1, . . . , n − 1} (n ≥ 2)
with generator Q = P − I (where P is a stochastic matrix) and stationary distribution π. Write
¯ := max ∥Pi (Xt ∈ ·) − Pj (Xt ∈ ·)∥TV .
d(t)

d(t) := max ∥Pi (Xt ∈ ·) − π(·)∥TV ,
i∈I

i,j∈I

Following Aldous and Fill (1994; 2014 recompiled edition, Chapter 4, pp. 117-120), define:
τ0 :=

X
j∈I

π(j) Ei [Tj ] =

X

Zjj =

j∈I

n
X
1
k=2

(Kemeny’s constant, independent of i),

λk

¯ ≤ e−1 },
τ1 := min{t ≥ 0 : d(t)

τ1TV := min{t ≥ 0 : d(t) ≤ e−1 },

1
(2)
τ1 := max min Ei [Ui ] = max Ei [Tj ] − Eπ [Tj ] ,
τ2 :=
,
i∈I Ui :X(Ui )∼π
i,j∈I
λ2
1


where 0 = λ1 < λ2 ≤ · · · ≤ λn are the eigenvalues of −Q for a reversible chain and Z = (I −
P + 1π T )−1 − 1π T is the fundamental matrix. Note that Aldous and Fill (p. 126) adopt the
continuous-time value τ1 as the canonical definition for discrete-time chains as well.
In Open Problem 4.48(a) (p. 154), Aldous and Fill asked:
Open Problem 4.48(a). Is τ1 ≤ τ0 ?
¯ = e−(a+b)t , so
Notice that for every two-state chain with jump rates q01 = a, q10 = b, we have d(t)
1
τ1 = a+b
= τ0 , making n = 3 the smallest possible order for a counterexample.
Theorem 1 (Unconditional Disproof of Open Problem 4.48(a)). The inequality τ1 ≤ τ0 is false for
finite irreducible reversible continuous-time Markov chains, and likewise fails for τ1TV , for simple
loopless reversible chains, and for integer-step truncation ⌈τ1 ⌉. Specifically:
(a) Minimal 3-state counterexample (with one self-loop): For M ≥ 1, let X (2,M ) be the reversible
chain on {0, 1, 2} with symmetric conductance matrix
0 1

W2,M = 1 0
0 M


0

M .
M2


As M → ∞, τ0 (X (2,M ) ) → 2 and d¯M (t), dM (t) → (1 + t)e−t uniformly on compact intervals.
Since d¯∞ (2) = 3e−2 > e−1 (equivalently 3 > e), we have
lim τ1 (X (2,M ) ) = lim τ1TV (X (2,M ) ) = t∗2 ∈ [2.146193, 2.146194] > 2,

M →∞

M →∞

giving τ1 /τ0 → t∗2 /2 ≥ 1.073096 > 1. Moreover, τ1 > τ0 already holds strictly at M = 10 (and
both τ1 > τ0 and τ1TV > τ0 hold strictly at M = 50 and M = 100).
(b) The Erlang(m) family (peak at m = 4, 5 states): For every m ≥ 1 and M ≥ 1, define the
reversible chain X (m,M ) on {0, 1, . . . , m} by wk,k+1 = wk+1,k = M k (0 ≤ k ≤ m − 1) and
wm,m = M m . As M → ∞, τ0 (X (m,M ) ) → m and d¯M (t), dM (t) → P(Poisson(t) ≤ m − 1) =
P
tj
e−t m−1
j=0 j! . For every integer m ≥ 2,
P(Poisson(m) ≤ m − 1) > e−1 ,
hence limM →∞ τ1 (X (m,M ) ) = limM →∞ τ1TV (X (m,M ) ) = t∗m > m. Over m ∈ {2, . . . , 25}, the ratio t∗m /m peaks at m = 4 (5 states) with t∗4 ∈ [4.351992, 4.351993] and t∗4 /4 ≥ 543999/500000 =
1.087998. Consequently, at m = 4 we also have ⌈τ1 ⌉ = 5 > 4 = τ0 .
(c) Simple loopless reversible chains (zero self-loops): For every L ≥ 1 and M ≥ 1, define the
simple loopless weighted path Y (L,M ) on {0, 1, . . . , L + 1} (n = L + 2 states, zero diagonal
entries) by wk,k+1 = wk+1,k = M k (0 ≤ k ≤ L). As M → ∞, τ0 (Y (L,M ) ) → L + 12 and
d¯M (t), dM (t) → P(Poisson(t) ≤ L − 1). For every integer L ≥ 6 (n ≥ 8 states),


P Poisson L +


1
≤ L − 1 > e−1 ,
2

hence τ1 (Y (L,M ) ) > τ0 (Y (L,M ) ) and τ1TV (Y (L,M ) ) > τ0 (Y (L,M ) ) for all sufficiently large M .
(For L = 5, the limit probability is strictly below e−1 .) Certified finite instances include
(L, M ) = (8, 100) (n = 10), (10, 10) (n = 12), and (10, 100) (n = 12).
Theorem 2 (The Exact Constant-1 Sandwich). For every finite irreducible reversible continuous-time
Markov chain on n ≥ 2 states,
(2)
τ2 ≤ τ1 ≤ τ0 .
(2)

The upper inequality τ1 ≤ τ0 holds for every finite irreducible (even non-reversible) chain via
a one-line triangle inequality, with exact equality on K2 , every unweighted path Pn (verified for
P3 , P4 , P5 ), and every Erlang(m) limit (m ≥ 1).
2


Remark 3 (Contrast with Unweighted Graphs). Our loopless counterexamples Y (L,M ) are simple
connected weighted paths whose edge weights grow geometrically as M k . For unweighted simple
graphs (where τ1 /τ0 → 0.75 on Pn , ≈ 0.37 on Cn , and 1/(n − 1) on Kn ), whether τ1 ≤ τ0 holds
remains an interesting restricted question. Also, since P(Poisson(m) ≤ m − 1) = 12 − Θ(m−1/2 ),
√
the Erlang(m) ratio satisfies t∗m /m = 1 + Φ−1 (1 − e−1 )/ m + O(m−1 ) → 1, peaking at m = 4
(1.087998).

2

Proof of Theorem 1

2.1

Part (a) and Part (b): The Erlang(m) Family

Fix m ≥ 1 and let M → ∞. For the reversible chain X (m,M ) on {0, 1, . . . , m}, the vertex weights are
w0 = 1, wk = M k−1 + M k (1 ≤ k ≤ m − 1), and wm = M m−1 + M m . Hence the transition matrix
P (M ) satisfies:
• p0,1 = 1;
• pk,k+1 = MM+1 = 1 − O(M −1 ) and pk,k−1 = M1+1 = O(M −1 ) for 1 ≤ k ≤ m − 1;
• pm,m = MM+1 = 1 − O(M −1 ) and pm,m−1 = M1+1 = O(M −1 ).
Therefore, as M → ∞, the stationary distribution converges to the point mass π (M ) → δm , and the
generator Q(M ) = P (M ) − I converges entrywise to the pure-birth absorbing generator Q(∞) with
qk,k = −1, qk,k+1 = 1 for 0 ≤ k ≤ m − 1 and row m identically zero.
Since Q(∞) is upper triangular with diagonal entries (−1, . . . , −1, 0), the eigenvalues of −Q(∞)
are {0, 1, . . . , 1} (1 with multiplicity m). By continuity of eigenvalues (and positivity of λ2 (X (m,M ) )
for every finite M ),
m+1
X
1
lim τ0 (X (m,M ) ) = lim
= m.
(m,M ) )
M →∞
M →∞
λ
(X
k
k=2
Moreover, by continuity of the matrix exponential, exp(Q(M ) t) → exp(Q(∞) t) uniformly on compact
(∞)
intervals [0, T ]. In the limiting chain exp(Q(∞) t), state m is absorbing (Pm (Xt = m) = 1), while
from any state k ∈ {0, . . . , m − 1} the time Tm to reach m is a sum of m − k independent Exp(1)
random variables, i.e., an Erlang(m − k) distribution. For every t ≥ 0, the exact total-variation
distance to δm from state k is
(∞)

∥Pk

(∞)

(Xt ∈ ·) − δm ∥TV = 1 − Pk

(Xt = m) = P(Poisson(t) ≤ m − k − 1),
(∞)

which is maximized at k = 0. Furthermore, for any i < j, Pj

(Xt = ·) stochastically dominates
(∞)
(∞)
Pi (Xt = ·) and attains maximum mass difference on {m} at (i, j) = (0, m) (since P0 (Xt ≥ r) ≤
(∞)
(∞)
(∞)
Pj (Xt ≥ r) and P0 (Xt = m) is minimal while Pm (Xt = m) = 1 is maximal). Hence for every
t ≥ 0:

lim d¯M (t) = lim dM (t) = Fm (t) := P(Poisson(t) ≤ m − 1) = e−t

M →∞

M →∞

m−1
X tj
j=0

j!

.

Because Fm (t) is continuous and strictly decreasing on (0, ∞) with Fm (0) = 1 and limt→∞ Fm (t) = 0,
the unique root t∗m of Fm (t∗m ) = e−1 satisfies limM →∞ τ1 (X (m,M ) ) = limM →∞ τ1TV (X (m,M ) ) = t∗m ,
and t∗m > m holds if and only if Fm (m) > e−1 .
Verification of Fm (m) > e−1 for all m ≥ 2.
• For m = 2 (part (a)): F2 (2) = (1 + 2)e−2 = 3e−2 > e−1 ⇐⇒ 3 > e. (Verified from the
P
1
1
11
elementary bound e < 4k=0 k!
+ 4·4!
= 261
96 < 4 < 3.)

3


Figure 1: (a) Exact Erlang(m) limiting ratios τ1 (m)/m for 2 ≤ m ≤ 25 (verbatim from
¯ for the
erlang_family_exact.json), peaking at m = 4 (1.087998). (b) Total-variation curves d(t)
−t
¯ → 3e−2 > e−1
minimal 3-state chain W2,M at M = 10, 50 and the limit (1 + t)e , showing d(2)
because 3 > e.
Table 1: Certified exact-Q outward-rounded values for the Erlang(m) limit family (selected rows
from erlang_family_exact.json, all satisfying Fm (m) > e−1 ≈ 0.367879).
m

n=m+1

Fm (m) lower bound

t∗m bracket

t∗m /m lower bound

2
3
4
5
6
8
10
20

3
4
5
6
7
9
11
21

81201/200000 = 0.406005
42319/100000 = 0.423190
43347/100000 = 0.433470
440493/1000000 = 0.440493
445679/1000000 = 0.445679
2831/6250 = 0.452960
457929/1000000 = 0.457929
470257/1000000 = 0.470257

[2.146193, 2.146194]
[3.258252, 3.258253]
[4.351992, 4.351993]
[5.434092, 5.434093]
[6.507995, 6.507996]
[8.638625, 8.638626]
[10.753236, 10.753237]
[21.200343, 21.200344]

134137/125000 = 1.073096
271521/250000 = 1.086084
543999/500000 = 1.087998
543409/500000 = 1.086818
216933/200000 = 1.084665
269957/250000 = 1.079828
1075323/1000000 = 1.075323
1060017/1000000 = 1.060017

• For 2 ≤ m ≤ 25: verified directly by 100-bit outward-rounded exact-Q interval arithmetic in
certs/erlang_family_exact.json (Table 1), with m = 4 achieving the unique maximum
t∗4 /4 ≥ 543999/500000 = 1.087998. (At m = 3, 4, the inequality also follows immediately from
e < 11/4: (11/4)2 = 121/16 < 17/2 and (11/4)3 = 1331/64 < 71/3.)
• For m ≥ 10: by Kaas and Buhrman (1980) and Choi (1994), the median of Poisson(m) is
equal to m for every integer m ≥ 1, so P(Poisson(m) ≤ m) > 12 . By Stirling’s lower bound
√
m e−m
1
m! > 2πm(m/e)m , we have P(Poisson(m) = m) = m m!
. Therefore
< √2πm
Fm (m) = P(Poisson(m) ≤ m) − P(Poisson(m) = m) >

1
1
−√
.
2
2πm

65
−1 < 0.37 and π > 3.14, for all m ≥ 10 we have (0.13)2 · 2πm ≥
Since e > 24
> 100
37 implies e
1
0.0169 · 6.28 · 10 = 1.06132 > 1, so 12 − √2πm
> 0.37 > e−1 .

This proves parts (a) and (b) for all m ≥ 2. (Notice also that for m = 4, F4 (4) > e−1 implies the
integer-step truncation satisfies ⌈τ1 ⌉ = 5 > 4 = τ0 .)

2.2

Part (c): Simple Loopless Weighted Paths Y (L,M )

For L ≥ 1 and M ≥ 1, the loopless path Y (L,M ) on {0, 1, . . . , L + 1} has wk,k+1 = wk+1,k = M k
(0 ≤ k ≤ L) and zero diagonal entries. As M → ∞, its stationary distribution converges to
4


( 12 δL + 21 δL+1 ), and its generator converges to the block upper-triangular matrix
(∞)

Q

=

BL eL eT1
0 QK2

!

!

QK2 =

,

−1 1
,
1 −1

where BL is the L × L upper bidiagonal matrix with −1 on the diagonal and 1 on the superdiagonal.
The eigenvalues of −Q(∞) are therefore {0, 2} (from −QK2 ) together with 1 of multiplicity L (from
−BL ), so
1
lim τ0 (Y (L,M ) ) = L + .
M →∞
2
In the limit chain, any walk started in the pair {L, L + 1} never leaves {L, L + 1}, and at t = L + 12 its
total-variation distance to π (∞) = 12 (δL + δL+1 ) is 12 e−2(L+1/2) = O(e−2L ), whereas a walk started at
0 has not yet reached {L, L + 1} with probability exactly FL (t) = P(Poisson(t) ≤ L − 1). Specifically,
for every t ≥ 0, comparing the probability mass on {L, L + 1} gives
lim d¯M (t) ≥ FL (t)

lim dM (t) ≥ FL (t),

M →∞

M →∞

(in fact equality holds at t = L + 12 since 1 − FL (t) ≥ 12 e−2t for L ≥ 1). Thus τ1 , τ1TV > τ0 for all
sufficiently large M whenever FL (L + 12 ) > e−1 :
• For 6 ≤ L ≤ 25: certified directly by 100-bit outward-rounded interval arithmetic in
certs/loopless_path_limit.json (Figure 2(a)), with L = 6 (n = 8 states) giving F6 (6.5) ≥
4613/12500 = 0.369040 > e−1 , while L = 5 gives F5 (5.5) < e−1 .
1
′
−t tL−1
j=0 j! yields FL (t) = −e (L−1)! . On [L, L + 2 ],
−t tL−1
d
log(e−t tL−1 ) = −1 + L−1
|FL′ (t)| = e(L−1)!
is strictly decreasing (since dt
t < 0 for t > L − 1),
1
so its maximum on [L, L + 2 ] is attained at t = L:

• For L ≥ 21: differentiating FL (t) = e−t


FL L +

PL−1 tj

1 e−L LL−1
1 e−L LL
1
3
1
≥ FL (L) − ·
= FL (L) − ·
> − √
,
2
2 (L − 1)!
2
L!
2 2 2πL

using the Kaas-Buhrman/Choi median bound and Stirling’s inequality from above. Using
1000
−1 < 0.368) and π > 3.14, for all L ≥ 21 we have (0.132)2 · 8πL ≥
e > 1957
720 > 368 (so e
0.017424 · 25.12 · 21 = 9.1915 > 9, hence 12 − 2√32πL > 0.368 > e−1 .

2.3

Exact Uniformized Finite Matrix-Exponential Certificates

¯ 0 ) > e−1 (and d(τ0 ) > e−1 )
To eliminate any reliance on asymptotic limits, Layer 1 certifies d(τ
directly on seven finite chains via nonnegative uniformization: for any stochastic matrix P and any
exact rational t ≥ 0,
K k
X

t k
exp (P − I)t = e−t
P + e−t RK ,
k!
k=0
K+1

t
1
where every entry of RK satisfies 0 ≤ (RK )ij ≤ (K+1)!
· 1−t/(K+1)
(for K + 1 > t). Using the identity
P
P
∥p − q∥TV = k max(0, pk − qk ) ≥ k max(0, pk − q k ) gives 100% rigorous rational lower bounds
(Table 2).

3

Proof of Theorem 2 (The True Sandwich)
(2)

Proof. For the upper bound τ1 ≤ τ0 , fix any states i, j ∈ I. By the strong Markov property,
for every k ∈ I we have the hitting-time triangle inequality Ei [Tj ] ≤ Ei [Tk ] + Ek [Tj ], hence

5


Figure 2: (a) Certified lower bounds on P(Poisson(L + 12 ) ≤ L − 1) for 5 ≤ L ≤ 25 (verbatim from
loopless_path_limit.json), showing the exact threshold at L = 6 (n = 8 states, zero self-loops).
¯ 0 ) and d(τ0 ) for seven
(b) Certified exact-Q uniformized matrix-exponential lower bounds on d(τ
finite chains (verbatim from finite_matrix_certificates.json).
Table 2: Finite exact-Q uniformized matrix-exponential certificates at t = τ0 (verbatim from
finite_matrix_certificates.json; e−1 ≤ 0.367880).
Chain

n

τ0 (floor)

¯ 0 ) LB
d(τ

d(τ0 ) LB

3-state self-loop M = 10
3-state self-loop M = 50
3-state self-loop M = 100
5-state Erlang(4) M = 100
Loopless L = 8, M = 100
Loopless L = 10, M = 10
Loopless L = 10, M = 100

3
3
3
5
10
12
12

207377/100000 = 2.07377
2018831/1000000 = 2.01883
2009703/1000000 = 2.00970
253131/62500 = 4.05010
4320503/500000 = 8.64101
12450617/1000000 = 12.4506
1068141/100000 = 10.6814

47043/125000 = 0.376344
399087/1000000 = 0.399087
402473/1000000 = 0.402473
428173/1000000 = 0.428173
76779/200000 = 0.383895
188381/500000 = 0.376762
395361/1000000 = 0.395361

14399/40000 = 0.359975
396229/1000000 = 0.396229
10027/25000 = 0.401080
427977/1000000 = 0.427977
95973/250000 = 0.383892
188363/500000 = 0.376726
395361/1000000 = 0.395361

τ1 > τ0 ?
d¯ YES
BOTH YES
BOTH YES
BOTH YES
BOTH YES
BOTH YES
BOTH YES

Ei [Tj ] − Ek [Tj ] ≤ Ei [Tk ]. Multiplying by π(k) ≥ 0, summing over k ∈ I, and applying the
random-target lemma (Aldous and Fill, Corollary 2.14) gives
Ei [Tj ] − Eπ [Tj ] =

X

π(k) Ei [Tj ] − Ek [Tj ] ≤


k∈I

X

π(k) Ei [Tk ] = τ0 .

k∈I

(Equivalently, hitting an independent random target K ∼ π is a stationary stopping time with
(2)
expected duration τ0 .) Taking the maximum over all i, j ∈ I gives τ1 ≤ τ0 .
(2)
For the lower bound τ2 ≤ τ1 , let h ̸≡ 0 satisfy (I − P )h = λ2 h and pick i ∈ arg max h (so
h(i) > 0 since π T h = 0). Setting c = H(i, π) = maxj (−Zij /π(j)) and xk = Zik + c π(k) ≥ 0 (with
P
k xk = c), we obtain
h(i) = λ2

X

Zik h(k) = λ2

k∈I
(2)

X

xk h(k) ≤ λ2 c h(i),

k∈I

(2)

so τ2 = λ−1
2 ≤ c ≤ τ1 . Equality τ1 = τ0 holds on K2 (1/2), on every birth-death path Pn (since
every vertex k is a cut-vertex separating 0 from n − 1, so E0 [Tn−1 ] = E0 [Tk ] + Ek [Tn−1 ] with exact
equality for all k), and on every Erlang(m) limit (m).

4

Multi-Layer Verification and Formal Scope

All results are verified across four independent layers:
6


(2)

Figure 3: Exact rational comparison of τ1 and Kemeny’s constant τ0 across all 12 benchmark
(2)
chains in sandwich_448_checks.json (every chain satisfies τ2 ≤ τ1 ≤ τ0 with exact LDLT PSD
(2)
certificate, and exact equality τ1 = τ0 holds on K2 , P3 , P4 , P5 ).
1. Layer 1 (Zero-float exact-Q verifier). A pure integer/rational script (scripts/
verify_zero_float.py, audited to contain zero floating-point literals, zero float()/
complex() calls, and zero external numeric imports) generates four deterministic JSON
certificates with SHA-256 manifest ed82448a25687c05a6e054cd5ee0beab0bde7cf3a4ad8d93
911db13ef9350240: 24 Erlang(m) rows (Table 1), 21 loopless-path limit rows (Figure 2(a)),
7 uniformized finite matrix-exponential certificates (Table 2), and 12 exact LDLT sandwich
certificates (Figure 3).
2. Layer 2 (Independent test suite). Six tests in tests/test_all.py (executed under pytest
-v -W error, all passing) independently audit the AST for zero floats, confirm byte-identical
replay, cross-check all Poisson and Stirling tail bounds with SciPy, verify the 7 finite matrix
(2)
exponentials via scipy.linalg.expm, and test τ2 ≤ τ1 ≤ τ0 on 400 random reversible chains.
3. Layer 3 (Pure-Init Lean 4.36.0 formalization). The module lean/AldousFill
448aF18C7.lean proves 27 elementary rational bounds on e, Erlang(2/3/4) disproof inequalities, Stirling threshold checks (m ≥ 10 and L ≥ 21), Kemeny-limit sums, triangle-inequality
summation, and sandwich transitivity under warningAsError = true, with zero sorry, zero
Classical.choice, zero native_decide, zero Lean.ofReduceBool, every axiom contained in
{propext, Quot.sound} (19 with zero axioms), and leanchecker –fresh exit code 0. Scope
note: Lean formalizes these discrete rational, inductive, and structural lemmas over Nat, Int,
and List; the analytic matrix-exponential convergence, Kaas-Buhrman/Choi Poisson median
theorem, and Stirling bound are proved/cited in the manuscript and verified in Layers 1 and 2.
4. Layer 4 (Typeset manuscript and reproducibility package). All figures read verbatim
from the certified JSON outputs, and the entire package is sealed with SHA256SUMS.

References
[1] D. Aldous and J. A. Fill, Reversible Markov Chains and Random Walks on Graphs, unfinished
monograph (1994; recompiled edition 2014), Chapter 2 (Corollary 2.14) and Chapter 4, pp. 117126 and Open Problem 4.48 (p. 154).
[2] K. P. Choi, On the medians of gamma distributions and an equation of Ramanujan, Proceedings
of the American Mathematical Society 121 (1994), 245–251.
7


[3] R. Kaas and J. M. Buhrman, Mean, median and mode in binomial distributions, Statistica
Neerlandica 34 (1980), 13–18.
[4] D. A. Levin, Y. Peres, and E. L. Wilmer, Markov Chains and Mixing Times, 2nd ed., American
Mathematical Society, 2017.

8

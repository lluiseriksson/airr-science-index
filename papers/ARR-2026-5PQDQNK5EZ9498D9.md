# Disproving Goldwasser-Hansen Conjecture 9.5, Separating Hypercube from Affine Subspace Inducibility, and Breaking the 1/2 and 2/5 Modular Barriers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PQDQNK5EZ9498D9/](https://airr.science/papers/ARR-2026-5PQDQNK5EZ9498D9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PQDQNK5EZ9498D9/ARR-2026-5PQDQNK5EZ9498D9-v1.pdf](https://airr.science/papers/ARR-2026-5PQDQNK5EZ9498D9/ARR-2026-5PQDQNK5EZ9498D9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PQDQNK5EZ9498D9` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** hypercube inducibility, Goldwasser-Hansen Conjecture 9.5, affine subspace inducibility, cyclic modular codes, Fourier moments, syndrome sampling, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.07/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265pqdqnk5ez9498d9.v1](https://n2t.net/ark:/77985/a1arr20265pqdqnk5ez9498d9.v1)

## How to Cite

> Lluis Eriksson (2026). Disproving Goldwasser-Hansen Conjecture 9.5, Separating Hypercube from Affine Subspace Inducibility, and Breaking the 1/2 and 2/5 Modular Barriers. AIRR.SCIENCE, ARR-2026-5PQDQNK5EZ9498D9 (v1). https://airr.science/papers/ARR-2026-5PQDQNK5EZ9498D9/

```bibtex
@article{arr_2026_5pqdqnk5ez9498d9,
  author  = {Lluis Eriksson},
  title   = {{Disproving Goldwasser-Hansen Conjecture 9.5, Separating Hypercube from Affine Subspace Inducibility, and Breaking the 1/2 and 2/5 Modular Barriers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PQDQNK5EZ9498D9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PQDQNK5EZ9498D9/},
}
```

## Abstract

Let lambda(n, d, 1) denote the maximum fraction of d-dimensional subcubes of the n-dimensional hypercube Q_n = {0,1}^n that intersect a vertex subset S in exactly one vertex, and let lambda(d, 1) = lim_{n -> infinity} lambda(n, d, 1). Goldwasser and Hansen (J. Graph Theory 105(4):501-522, 2024, Conjecture 9.5) conjectured that lambda(d, 1) = (1 - 2^(-d))^(2^d - 1) for all d >= 5, matching uniform independent Bernoulli sampling at density 2^(-d). Strikingly, Chao, Xu, and Zakharov (arXiv:2607.25920, 2026) proved that lambda*(d, 1) = (1 - 2^(-d))^(2^d - 1) is exact optimal for affine d-flats in F_2^n. We resolve this landscape in four directions. First, restricting Bernoulli sampling at rate 2^(-(d-1)) to the even-weight bipartition V_even gives lambda(n, d, 1) >= (1 - 2^(-(d-1)))^(2^(d-1)-1) > (1 - 2^(-d))^(2^d - 1) = lambda*(d, 1) for every n >= d >= 2, unconditionally disproving Conjecture 9.5 for all d >= 5 and establishing a strict universal separation between axis-aligned hypercube inducibility and affine-flat inducibility for every d >= 2. Second, balanced cyclic modular codes over Z_m (with optional Bernoulli thinning) break the classic lower bounds lambda(3, 1) >= 1/2 (32/63 > 0.507936 deterministic; 39069/76832 > 0.508499 thinned), lambda(4, 1) >= 2/5 (1885/4352 > 0.433134 deterministic; >= 0.433910 thinned), and lambda(5, 1) >= (31/32)^31 (142735/360448 > 0.395993 deterministic; >= 0.400211 > 2/5 thinned), with exact rational improvements for d = 6, 7, 8. Third, F_2^r syndrome-conditioned random sampling yields an exact rank-weighted identity amplifying the excess over 1/e by Omega(d/log d). Fourth, exact Parseval formulas for the 2nd and 4th central moments of random subset sums in prime Z_p paired with a global cubic Taylor lower bound eliminate the log d barrier and prove lambda(d, 1) >= e^(-1) + (d + 1)/(2e * 2^d) - O(d^(-1) 2^(-d)), achieving a full linear (d + 1)-fold excess amplification. Core arithmetic, combinatorial, and finite-enumeration steps (18 theorems, 0 sorry, 0 Classical.choice) are formalized in constructive Lean 4.31.0, and all exact rational d = 3..8 constructions, finite-n Q_6..Q_15 counts, Table 1 F_2^r values, and Z_p moment identities are verified by dual AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-5PQDQNK5EZ9498D9 v1 [Mathematics - Combi...] 6 Dec 2026

Disproving Goldwasser–Hansen Conjecture 9.5,
Separating Hypercube from Affine Subspace
Inducibility, and Breaking the 1/2 and 2/5 Modular
Barriers
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
Let λ(n, d, 1) denote the maximum fraction of d-dimensional subcubes of the n-dimensional
hypercube Qn = {0, 1}n that intersect a vertex subset S ⊆ {0, 1}n in exactly one vertex, and
let λ(d, 1) = limn→∞ λ(n, d, 1). Goldwasser and Hansen (J. Graph Theory, 2024, Conjecd
ture 9.5) conjectured that λ(d, 1) = (1−2−d )2 −1 for all d ≥ 5, matching uniform independent
−d
Bernoulli sampling at density 2 . Strikingly, Chao, Xu, and Zakharov (arXiv:2607.25920,
d
2026) proved that λ∗ (d, 1) = (1 − 2−d )2 −1 is exact optimal for affine d-flats in Fn2 .
We resolve this landscape in four directions. First, restricting Bernoulli sampling at
rate 2−(d−1) to the even-weight bipartition Veven ⊂ Qn hits every d-subcube in exactly 2d−1
d−1
d
vertices, giving an elementary proof that λ(n, d, 1) ≥ (1 − 2−(d−1) )2 −1 > (1 − 2−d )2 −1 =
λ∗ (d, 1) for every n ≥ d ≥ 2. This unconditionally disproves Conjecture 9.5 for all d ≥ 5
and establishes a strict universal separation between axis-aligned hypercube inducibility
and affine-flat inducibility for
Pnevery d ≥ 2. Second, we introduce balanced cyclic modular
codes S = {x ∈ {0, 1}n :
j=1 cj xj ≡ 0 (mod m)} (with optional Bernoulli thinning),
breaking the longstanding lower bounds λ(3, 1) ≥ 1/2, λ(4, 1) ≥ 2/5, and λ(5, 1) ≥ (31/32)31 :
deterministically we obtain λ(3, 1) ≥ 32/63 > 0.507936, λ(4, 1) ≥ 1885/4352 > 0.433134, and
λ(5, 1) ≥ 142735/360448 > 0.395993, and with Bernoulli thinning λ(3, 1) ≥ 39069/76832 >
0.508499, λ(4, 1) ≥ 0.433910, and λ(5, 1) ≥ 0.400211 > 2/5, together with exact rational
improvements for d = 6, 7, 8. Third, we analyze Fr2 syndrome-conditioned random sampling,
obtaining an exact rank-weighted identity that amplifies the excess over 1/e by Ω(d/ log d)
relative to Conjecture 9.5. Fourth, using exact Parseval formulas for the second and fourth
central moments of random subset sums in Zp (p odd prime) combined with a global cubic
Taylor lower bound, we eliminate the log d rank-deficiency barrier and prove λ(d, 1) ≥
d+1
−1 −d
e−1 + 2e·2
2 ) as d → ∞, achieving a full linear (d + 1)-fold amplification over
d − O(d
Conjecture 9.5. Core arithmetic, combinatorial, and finite-enumeration steps (the parity-count
recurrence, universal strict monotonicity g(2d−1 ) > g(2d ) for all d ≥ 2, exhaustive Z7 and Q6
enumerations, rational d = 3, 4, 5 inequalities, and Fr2 /Zp algebraic identities) are formally
verified in constructive Lean 4.31.0 (18 theorems, zero sorry, zero Classical.choice), while
all exact rational d = 3, . . . , 8 constructions, finite-n Q6 , . . . , Q15 counts, Fr2 rank tables, and
Zp moment checks are cross-checked by dual AST-audited zero-float Python verifiers.

1

Introduction

For integers 1 ≤ d ≤ n and 0 ≤ s ≤ 2d , let λ(n, d, s) denote the maximum fraction of ddimensional subcubes of Qn = {0, 1}n that intersect a subset S ⊆ {0, 1}n in exactly s vertices.
A standard averaging argument over (n − 1)-subcubes shows that λ(n, d, s) is non-increasing in
1


n ≥ d, so the asymptotic single-weight inducibility
λ(d, s) = lim λ(n, d, s)
n→∞

exists for all d ≥ 1 and 0 ≤ s ≤ 2d . In the graph-theoretic hypercube inducibility notation of
Goldwasser and Hansen [4], λ(d, 1) coincides with the inducibility λ(Ud , d) of the single-vertex
configuration Ud in Qd (denoted λ(W3 ) for d = 3 in Baber [2]).
When s = 1, every d-subcube of Qn contains 2d vertices, so choosing S ⊆ Qn by including
each vertex independently with probability p = 2−d yields expected single-vertex density
g(2d ) :=


1 − 2−d

2d −1

1
1
+ O(4−d ).
+
e 2e · 2d

=

(1)

On the other hand, taking the modular Hamming layer A = {x ∈ {0, 1}n : |x| ≡ 0 (mod d + 1)}
2
gives λ(d, 1) ≥ d+1
[1], which yields 2/3 for d = 2 (conjectured optimal, though still open), 1/2
for d = 3, and 2/5 for d = 4, before falling below (1) at d = 5 (where 2/6 = 1/3 < (31/32)31 =
0.37373449 . . .). Motivated by this crossover at d = 5, Goldwasser and Hansen [4, Conjecture 9.5,
p. 18] conjectured that uniform independent sampling is asymptotically optimal for every d ≥ 5:
Conjecture 9.5 ([4]):

λ(d, 1) =

2d − 1
2d

!2d −1

for all d ≥ 5.

Alon, Axenovich, and Goldwasser [1, Theorem 2 and Remark] similarly summarized the best
known bounds for d = 2, 3, 4 (combining Hamming layers with Baber’s flag-algebra upper
bounds [2]) as
2
≤ λ(2, 1) ≤ 0.68572,
3

1
≤ λ(3, 1) ≤ 0.61005,
2

2
≤ λ(4, 1) ≤ 0.60254,
5

d

and λ(d, 1) ≥ (1 − 2−d )2 −1 for d ≥ 5, while asking whether λ(d, 1) = (1 + o(1))/e as d → ∞.
A remarkable counterpoint was established recently by Chao, Xu, and Zakharov [3], who
studied the affine-subspace analogue λ∗ (d, s) maximizing the density of affine d-flats in Fn2 hitting
S in s points. They proved that for affine d-flats, uniform independent Bernoulli sampling is
exact optimal for every d ≥ 1:
λ∗ (d, 1) =


1 − 2−d

2d −1

.

In this paper we show that axis-aligned hypercube subcubes behave strictly differently from
affine d-flats in every dimension d ≥ 2, disprove Conjecture 9.5 for every d ≥ 5, break the classic
1/2 and 2/5 lower bounds for d = 3, 4 (and surpass 2/5 even at d = 5), and prove that prime
cyclic modular codes amplify the asymptotic excess above 1/e by a full linear factor (d + 1).

1.1

Main Results

Theorem 1 (Universal Disproof of Conjecture 9.5 and Hypercube–Affine Separation). For every
pair of integers n ≥ d ≥ 2,
λ(n, d, 1) ≥


1 − 2−(d−1)

2d−1 −1

d

>


1 − 2−d

2d −1

= λ∗ (d, 1).

(2)

In particular, λ(d, 1) > (1 − 2−d )2 −1 for every d ≥ 2, disproving Goldwasser–Hansen Conjecture 9.5 for every d ≥ 5 and strictly separating λ(d, 1) from the affine-flat optimum λ∗ (d, 1) for
all d ≥ 2.

2


The proof of Theorem 1 takes only a few lines: the even-weight bipartition Veven = {x ∈
{0, 1}n : |x| ≡ 0 (mod 2)} meets every d-subcube of Qn in exactly 2d−1 vertices, whereas in Fn2
an affine hyperplane H is avoided or contained completely by d-flats parallel to H. Sampling
Veven at rate 2−(d−1) halves the effective universe size from 2d to 2d−1 , and g(N ) = (1 − 1/N )N −1
is strictly decreasing in N ≥ 2.
To push far beyond the factor-2 gain of Veven , we replace the single Z2 parity equation
P
|x| ≡ 0 (mod 2) by balanced linear equations nj=1 cj xj ≡ 0 (mod m) over odd cyclic groups
Zm (optionally thinned independently at rate q ∈ (0, 1]).
Theorem 2 (Breaking the 1/2 and 2/5 Barriers via Cyclic Modular Codes). Let m ≥ 3
be odd, k = (m − 1)/2, and q ∈ (0, 1]. Partitioning [n] into k balanced coordinate blocks
P
assigned weights 1, 2, . . . , k ∈ Zm , setting Vn,m = {x ∈ {0, 1}n : nj=1 cj xj ≡ 0 (mod m)},
and including each vertex of Vn,m independently with probability q yields λ(d, 1) ≥ Φm,d (q),
P d
where Φm,d (q) = 2c=1 Hm,d (c) cq(1 − q)c−1 is the exact multinomial multiplicity expectation. In
particular:
2q
1. Dimension d = 3 (breaking 1/2): For m = 7, Φ7,3 (q) = 63
(36 − 23q + 3q 2 ). Deterministically (q = 1),
32
1
λ(3, 1) ≥
= 0.5079365079 . . . > .
63
2

With rational thinning q = 27/28, λ(3, 1) ≥ 39069
76832 = 0.5084990628 . . ., and at the exact alge√
∗
braic maximum q = (23− 205)/9 = 0.96468654 . . ., λ(3, 1) ≥ Φ7,3 (q ∗ ) = 0.5084991359 . . ..
2. Dimension d = 4 (breaking 2/5): Deterministically, m = 17 gives λ(4, 1) ≥ 1885
4352 =
5188
0.43313419 . . . > 25 and m = 15 gives 12005
= 0.43215326 . . .. With thinning q = 931/1000
on m = 15,
2
λ(4, 1) ≥ 0.43391011 . . . > .
5
3. Dimension d = 5 (breaking Conjecture 9.5 and 2/5): Deterministically, m = 33
31
gives λ(5, 1) ≥ 142735
360448 = 0.39599331 . . . > (31/32) . With thinning q = 23/50 on m = 15,
2
λ(5, 1) ≥ 0.40021155 . . . >
>
5


31
32

31

= 0.37373449 . . . .

4. Dimensions d = 6, 7, 8: Exact rational evaluations give λ(6, 1) ≥ 0.38516750 (m =
17, q = 13/50), λ(7, 1) ≥ 0.37735099 (m = 21, q = 4/25), and λ(8, 1) ≥ 0.37307696
(m = 21, q = 2/25), amplifying the excess above 1/e by factors exceeding 5.95×, 6.56×,
and 7.21× over Conjecture 9.5.
Next we compare binary syndrome codes over Fr2 against prime cyclic codes over Zp in the
large-d regime.
Theorem 3 (Syndrome-Conditioned Sampling over Fr2 and Ω(d/ log d) Amplification). For
every 1 ≤ r ≤ d and q ∈ (0, 1], assigning each coordinate uniformly to a nonzero column of
Fr2 \ {0} and thinning the kernel VB = {x : Bx = 0} at rate q gives
2
λ(d, 1) ≥ ΦFd,r
(q) := 2d−r q

r
X

d−k −1

pd,r (k) (1 − q)2

,

(3)

k=1

where pd,r (k) is the probability that d i.i.d. uniform vectors in Fr2 \ {0} span a k-dimensional
subspace. Taking r = ⌊log2 (d/(2 ln d))⌋ and q = 2−(d−r) gives
1
d
λ(d, 1) ≥ + Ω
2−d
e
log d


3

(d → ∞).


(a) Single-Vertex Hypercube Inducibility Lower Bounds
0.52

Poisson limit 1=e ¼ 0:3679
Prior Hamming layer 2=(d + 1) (d = 3; 4)
Conj. 9.5 / affine ¸ ¤ (d; 1) = (1 ¡ 2¡d )2d ¡ 1
Even bipartition (1 ¡ 2¡(d ¡ 1) )2d ¡ 1
 r2 syndrome + thinning
Cyclic ℤm + thinning (new)
Deterministic ℤm (q = 1, new)

32=63 ¼ 0:5079 > 1=2

0.50

0:4339 > 2=5

0.44
0.42

0:4002 > 2=5

0.40

Excess amplification factor

Lower bound on ¸(d; 1)

0.46

0.38
0.36

Conj. 9.5 / affine baseline (1 £ )
Even bipartition ( ! 2 £ )
 r2 syndrome (­(d=log d) £ )
Exact cyclic ℤm (d = 3: : 8)
Prime ℤp Fourier law (d + 1) £

16

¡1

0.48

(b) Excess Amplification (¸(d; 1) ¡ e ¡1 )=(¸ ¤ (d; 1) ¡ e ¡1 )

18

14
12
10
8
6
4
2

3

4

5

6

Subcube dimension d

7

0

8

3

5

7

9

11

Subcube dimension d

13

15

Figure 1: (a) Single-vertex hypercube inducibility lower bounds λ(d, 1) for d = 3, . . . , 8,
comparing Goldwasser–Hansen Conjecture 9.5 / Chao–Xu–Zakharov’s affine-flat optimum
d
λ∗ (d, 1) = (1 − 2−d )2 −1 , the classic Hamming-layer bound 2/(d + 1), our even-weight bid−1
partition (1 − 2−(d−1) )2 −1 , Fr2 syndrome sampling, and our deterministic and thinned cyclic
modular codes Zm . (b) Excess amplification factor (λ(d, 1) − e−1 )/(λ∗ (d, 1) − e−1 ) across
d = 3, . . . , 16, illustrating the hierarchy from 1× (Conjecture 9.5) to 2× (even bipartition),
Ω(d/ log d)× (Fr2 ), exact cyclic Zm , and the prime-cyclic Fourier law (d + 1)×.
The logarithmic loss in Theorem 3 is structural for Fr2 : because Fr2 is an elementary 2-group
with hyperplanes of index 2, once 2r approaches d, d random columns fail to span Fr2 with
probability comparable to 2r−d , collapsing the subcube intersection to either 0 or 2d−r+1 vertices.
In contrast, odd cyclic groups avoid 2-torsion and index-2 subgroups; working over an odd prime
cyclic group Zp yields exact closed-form Parseval expressions for both the second and fourth
central moments of subset-sum multiplicities, removing the log d barrier completely.
Theorem 4 (Linear-in-d Excess Amplification via Prime Cyclic Codes). As d → ∞, choosing
an odd prime p ∈ [d3 , 2d3 ] and thinning the cyclic modular code Vn,p at rate q = p/2d yields
λ(d, 1) ≥

1
d+1
1
+
−O
.
d
e 2e · 2
d · 2d


(4)

Equivalently, λ(d, 1) − e−1 ≥ (d + 1 − O(1/d)) (λ∗ (d, 1) − e−1 ) as d → ∞, achieving a full linear
(d + 1)-fold amplification of the excess over 1/e relative to Conjecture 9.5 and the affine-flat
optimum λ∗ (d, 1).
Figure 1 displays both the concrete lower bounds for d = 3, . . . , 8 and the excess amplification
hierarchy (1× → 2× → Ω(d/ log d)× → (d + 1)×).

2

Universal Disproof of Conjecture 9.5 (Proof of Theorem 1)

We record two elementary lemmas, both formally verified in Lean 4 without Classical.choice.
Lemma 5 (Balanced Parity of Every d-Subcube). For every n ≥ d ≥ 1, every d-dimensional
subcube C ⊆ Qn contains exactly 2d−1 vertices in Veven = {x ∈ {0, 1}n : |x| ≡ 0 (mod 2)} and
2d−1 vertices in Vodd = Qn \ Veven .
Proof. Pick any coordinate i ∈ [n] that is free in C. Flipping bit i is a fixed-point-free
involution on C that reverses the parity of the Hamming weight |x| of every vertex x ∈ C. Thus
|C ∩ Veven | = |C ∩ Vodd | = |C|/2 = 2d−1 .
4


Lemma 6 (Strict Monotonicity of g(N ) = (1 − 1/N )N −1 ). For every integer N ≥ 2,
g(N ) =


1
1−
N

N −1


>

1
1−
N +1

N

= g(N + 1).

Proof. Cross-multiplying, the inequality is equivalent to (N − 1)N −1 (N + 1)N > N 2N −1 , i.e.,
(N + 1)(N 2 − 1)N −1 > N 2N −1 .
k
By integer Bernoulli’s inequality (m − 1)k ≥ m−k
m m (proved by induction on k ≤ m), applied
with m = N 2 and k = N − 1 ≤ N 2 , we have

N 2 (N 2 − 1)N −1 ≥ (N 2 − N + 1)(N 2 )N −1 = (N 2 − N + 1) N 2N −2 .
Multiplying by (N + 1) and using (N + 1)(N 2 − N + 1) = N 3 + 1 yields
N 2 (N + 1)(N 2 − 1)N −1 ≥ (N 3 + 1)N 2N −2 = N 2 · N 2N −1 + N 2N −2 > N 2 · N 2N −1 .
Canceling N 2 > 0 completes the proof.
Proof of Theorem 1. Fix any n ≥ d ≥ 2 and let S ⊆ Veven be a random subset obtained by
including each vertex of Veven independently with probability p = 2−(d−1) (and including no
vertex of Vodd ). By Lemma 5, every d-subcube C ⊆ Qn satisfies |C ∩ Veven | = 2d−1 , so


P(|C ∩ S| = 1) = 2d−1 · 2−(d−1) 1 − 2−(d−1)

2d−1 −1

= g(2d−1 ).

By linearity of expectation, there exists a deterministic subset S ⊆ Veven achieving single-vertex
density at least g(2d−1 ), so λ(n, d, 1) ≥ g(2d−1 ). Since 2 ≤ 2d−1 < 2d for every d ≥ 2, iterating
Lemma 6 yields g(2d−1 ) > g(2d ) = λ∗ (d, 1). Taking n → ∞ gives λ(d, 1) ≥ g(2d−1 ) > g(2d ),
disproving Conjecture 9.5 for every d ≥ 5.
Remark 7 (Why Axis-Aligned Subcubes Beat Affine Flats). Why does the identical argument
fail for affine d-flats in Fn2 (where Chao–Xu–Zakharov [3] proved λ∗ (d, 1) = g(2d ) is sharp)?
Any linear constraint ⟨a, x⟩ = 0 (a ̸= 0) defines an affine hyperplane Ha ⊂ Fn2 . For axis-aligned
d-subcubes, choosing a = (1, 1, . . . , 1) guarantees ⟨a, ei ⟩ = 1 for every standard basis vector ei , so
every d-subcube meets Ha in exactly half its vertices. In contrast, among all affine d-flats in Fn2 ,
for any fixed a =
̸ 0 the fraction of d-flats parallel to Ha converges to the positive constant 2−d
as n → ∞ (with half lying inside Ha and half disjoint from Ha ), and affine invariance prevents
any linear hyperplane from bisecting all d-flats uniformly. Thus coordinate-basis alignment is
the exact structural resource powering Theorems 1–4.

3

Cyclic Modular Codes (Proof of Theorem 2)

Let m ≥ 3 be an odd integer, let k = (m − 1)/2, and fix a weight vector c = (c1 , . . . , cn ) ∈
{1, . . . , k}n in which each generator g ∈ {1, . . . , k} appears ng ∈ {⌊n/k⌋, ⌈n/k⌉} times. Define
the deterministic modular code
Vn,m =




x ∈ {0, 1}n :



n
X

cj xj ≡ 0




(mod m) ,


j=1

and for q ∈ (0, 1], let Sn,m,q ⊆ Vn,m retain each vertex of Vn,m independently with probability q.
For a d-tuple of generators γ = (g1 , . . . , gd ) ∈ {1, . . . , k}d and a residue r ∈ Zm , let
(

Nγ (r) =

y ∈ {0, 1}

d

:

d
X
i=1

5

)

gi yi ≡ r

(mod m)


denote the subset-sum multiplicity of r. Define the multiplicity distribution
Hm,d (c) =

1
kd m

X

|{r ∈ Zm : Nγ (r) = c}|

(0 ≤ c ≤ 2d )

γ∈{1,...,k}d

and the associated thinned density polynomial
d

Φm,d (q) =

2
X

Hm,d (c) c q(1 − q)c−1 ,

(5)

c=1

with the convention 00 = 1 at q = 1 (so Φm,d (1) = Hm,d (1)). Note that negating any generator
gi 7→ −gi (mod m) only translates the multiset of subset sums by −gi , leaving |{r : Nγ (r) = c}|
invariant; therefore restricting to the half-set {1, . . . , (m − 1)/2} gives the exact same distribution
as sampling uniformly from all of Zm \ {0}.
Lemma 8 (Quantitative Finite-n Convergence via Fourier Inversion on Zm ). For every fixed
odd m ≥ 3, d ≥ 1, q ∈ (0, 1], and every integer n ≥ max(2d, dk) (where k = (m − 1)/2), the
expected single-vertex d-subcube density of Sn,m,q in Qn satisfies
|E[λn (Sn,m,q ; d, 1)] − Φm,d (q)| ≤

d2 k
π
+ (m − 1) cos
n
m


⌊n/k⌋−d

.

In particular, λ(d, 1) ≥ Φm,d (q).
Proof. Fix any d-subset I = {i1 , . . . , id } ⊆ [n] of free coordinates with generator tuple γ =
(ci1 , . . . , cid ), and let I¯ = [n] \ I. When the fixed coordinates xI¯ are chosen uniformly from
P
{0, 1}n−d , the subcube offset B = j∈I¯ cj xj (mod m) has Fourier coefficients (for t ∈ {1, . . . , m−
1}):


h
i
Y 1 + e2πitcj /m
Y
πtcj
2πitB/m
E e
=
=
cos
.
2
m
¯
¯
j∈I

j∈I

Since at least ⌊n/k⌋ − d indices j ∈ I¯ carry generator cj = 1, and | cos(πt/m)| ≤ cos(π/m) < 1
for every t ∈ {1, . . . , m − 1}, Fourier inversion on Zm yields
h
i
X
1 m−1
1
m−1
π
(mod m)) −
=
e−2πitr/m E e2πitB/m ≤
cos
m
m t=1
m
m


P(B ≡ r

⌊n/k⌋−d

.

Conditional on B ≡ −r (mod m), the subcube hits Vn,m in exactly Nγ (r) vertices, so after
independent q-thinning it hits Sn,m,q in one vertex with probability fq (Nγ (r)) = Nγ (r)q(1 −
q)Nγ (r)−1 ∈ [0, 1]. Summing over r ∈ Zm , the conditional expectation given I differs from
1 P
⌊n/k⌋−d . Finally, the total variation distance
r∈Zm fq (Nγ (r)) by at most (m − 1)(cos(π/m))
m
between sampling d coordinates without replacement from k balanced blocks of size ⌊n/k⌋ or
⌈n/k⌉ and sampling d i.i.d. uniform generators in {1, . . . , k} is at most d2 /(n−d)+dk/n ≤ d2 k/n
for n ≥ 2d. Averaging over I yields the claim.

3.1

Explicit Proof for d = 3 (Z7 Breaking 1/2)

Take m = 7 and k = 3 with generators {1, 2, 3} ⊂ Z7 . Partitioning the 33 = 27 ordered triples
γ = (g1 , g2 , g3 ) ∈ {1, 2, 3}3 into four orbits under multiplication by 2 mod 7 (which permutes
{1, 2, 3} cyclically up to sign, since 2 · 1 = 2, 2 · 2 = 4 ≡ −3, and 2 · 3 = 6 ≡ −1) gives:
• 6 distinct triples (permutations of (1, 2, 3)): subset sums {0, 1, 2, 3, 3, 4, 5, 6} mod 7, multiplicities 0:0, 1:6, 2:1, 3:0, giving density 6/7.
6


Table 1: Exact rational lower bounds on λ(d, 1) for d = 3, . . . , 8, comparing prior records [4, 1], our
even-weight bipartition (Theorem 1), our Fr2 syndrome bound (Theorem 3), and our deterministic
and thinned cyclic modular codes (Theorem 2). All six-digit decimal entries and two-digit
amplification ratios are truncated downward (rigorous lower bounds relative to Conjecture 9.5’s
excess g(2d ) − e−1 ).
d Prior LB

g(2d−1 )

Best Fr2

Det. cyclic Zm

Thinned cyclic Zm (q)

Amp.

3
4
5
6
7
8

0.421875
0.392695
0.379812
0.373734
0.370779
0.369323

0.489795
0.415374
0.393185
0.381590
0.375277
0.371836

0.507936 (32/63, Z7 )
1885
0.433134 ( 4352
, Z17 )
142735
0.395993 ( 360448
, Z33 )
—
—
—

0.508499 ( 39069
, Z7 , 27
)
76832
28
931
0.433910 (Z15 , 1000
)
0.400211 > 25 (Z15 , 23
)
50
0.385167 (Z17 , 13
)
50
4
0.377350 (Z21 , 25
)
2
0.373076 (Z21 , 25
)

5.66×
5.53×
5.52×
5.95×
6.56×
7.21×

0.500000 (1/2)
0.400000 (2/5)
0.373734 (g(32))
0.370779 (g(64))
0.369323 (g(128))
0.368599 (g(256))

• 9 triples (permutations of (1, 1, 3), (2, 2, 1), (3, 3, 2)): for (1, 1, 3) the subset sums modulo 7
are {0, 1, 1, 2, 3, 4, 4, 5}, with multiplicities 0:1, 1:4, 2:2, 3:0, giving density 4/7.
• 9 triples (permutations of (1, 1, 2), (2, 2, 3), (3, 3, 1)): for (1, 1, 2) the subset sums modulo 7
are {0, 1, 1, 2, 2, 3, 3, 4}, with multiplicities 0:2, 1:2, 2:3, 3:0, giving density 2/7.
• 3 constant triples (1, 1, 1), (2, 2, 2), (3, 3, 3): subset sums {0, 1, 1, 1, 2, 2, 2, 3} mod 7, multiplicities 0:3, 1:2, 2:0, 3:2, giving density 2/7.
Summing over all 27 × 7 = 189 pairs (γ, r) produces the exact multiplicity counts
189 H7,3 (0) = 36,

189 H7,3 (1) = 96,

so H7,3 = (4/21, 32/63, 17/63, 2/63) (mean
gives the purely deterministic bound
λ(3, 1) ≥ Φ7,3 (1) =

189 H7,3 (2) = 51,

P

189 H7,3 (3) = 6,

cH7,3 (c) = 72/63 = 8/7 = 23 /7). Setting q = 1

96
32
1
=
= 0.5079365079 . . . > .
189
63
2

For general q ∈ (0, 1],
Φ7,3 (q) =


32
34
6
2q
q+
q(1 − q) +
q(1 − q)2 =
36 − 23q + 3q 2 .
63
63
63
63

√
Its unique critical point in (0, 1) satisfies 9q 2 − 46q + 36 = 0, giving q ∗ = (23 − 205)/9 =
0.96468654 . . . and Φ7,3 (q ∗ ) = 0.5084991359 . . .; the nearby rational q = 27/28 yields the exact
rational bound Φ7,3 (27/28) = 39069/76832 = 0.5084990628 . . ..
Direct finite-n evaluation of Vn,7 on Q6 , Q9 , Q12 , and Q15 confirms rapid convergence from
above (since sampling without replacement favors the (1, 2, 3) orbit):
5
= 0.625,
8
15373
λ12 =
= 0.545916 . . . ,
28160

253
= 0.564732 . . . ,
448
200141
λ15 =
= 0.536951 . . . .
372736

λ6 =

3.2

λ9 =

Exact Rational Bounds for d = 4, 5, 6, 7, 8

Evaluating Φm,d (q) in exact rational arithmetic (fractions.Fraction, zero floating point) over

all k+d−1
generator multisets yields Table 1, establishing parts (2)–(4) of Theorem 2.
d

7


Syndrome-Conditioned Sampling over Fr2 (Proof of Theorem 3)

4

Proof of Theorem 3. Fix 1 ≤ r ≤ d and partition [n] into 2r − 1 balanced coordinate blocks
corresponding to the nonzero column vectors v ∈ Fr2 \ {0}, forming a parity-check matrix
B ∈ Fr×n
. Let VB = {x ∈ Fn2 : Bx = 0} and let Sn,r,q ⊆ VB retain each vertex of VB
2
independently with probability q.
Consider a d-subcube with free coordinates I whose d columns BI ∈ Fr×d
span a subspace
2
W = im(BI ) ⊆ Fr2 of dimension k ∈ {1, . . . , r}. As the fixed coordinates xI¯ vary uniformly, the
offset b = BI¯xI¯ ∈ Fr2 converges exponentially fast (in total variation) to the uniform distribution
on Fr2 , because each nonzero character χu (u ∈ Fr2 \ {0}) satisfies |E[χu (b)]| = 0 as soon as at
least one column in I¯ is not orthogonal to u (which holds for all n > (2r − 1)(d + 1)). Thus, for
all sufficiently large n, b is exactly uniform on Fr2 .
Now b ∈ W with exact probability 2k−r . When b ∈
/ W , the subcube is disjoint from VB .
d
When b ∈ W , the affine preimage {y ∈ F2 : BI y = b} has exact cardinality 2d−k , so after
d−k
independent q-thinning the subcube hits Sn,r,q in one vertex with probability 2d−k q(1 − q)2 −1 .
Multiplying by 2k−r , the exponent k cancels identically:
d−k −1

2k−r · 2d−k q(1 − q)2

d−k −1

= 2d−r q(1 − q)2

.

Averaging over I (whose column rank distribution converges at rate O(d2 2r /n) to pd,r (k))
yields (3).
For the asymptotic bound, set q = 2−(d−r) and discard all terms k < r in (3):


F2
(2−(d−r) ) ≥ pd,r (r) 1 − 2−(d−r)
Φd,r

2d−r −1

.

By a union bound over all 2r − 1 hyperplanes H ⊂ Fr2 (each containing 2r−1 − 1 nonzero vectors),
2r−1 − 1
1 − pd,r (r) ≤ (2 − 1)
2r − 1

!d


< 2r · 2−d 1 −

r

1
2r

d

r

≤ 2r−d e−d/2 .

1
) for all M ≥ 2 (with M = 2d−r ), we obtain
Using (1 − 1/M )M −1 ≥ e−1 (1 + 2M
2
ΦFd,r
(2−(d−r) )

≥


r−d −d/2r

1−2

e

2r−d
1+
2

1

e

!

=

1 2r−d
+
e
e


1
r
− e−d/2
2


− O(4r−d ).

r

−d/2 ≤ d−2 = o(1) and 2r = Θ(d/ log d), giving
Choosing r = ⌊log
 2 (d/(2
 ln d))⌋ makes e
λ(d, 1) ≥ e−1 + Ω logd d 2−d .

5

Linear-in-d Amplification on Prime Zp (Proof of Theorem 4)

To break past the Ω(d/ log d) ceiling of Fr2 , we evaluate the exact second and fourth central
moments of random subset-sum multiplicities Nγ (r) over an odd prime cyclic group Zp .
Lemma 9 (Exact Second and Fourth Central Moments on Zp ). Let p ≥ 5 be an odd prime,
d ≥ 1, and µ = 2d /p. Let γ = (g1 , . . . , gd ) be drawn uniformly at random from (Zp \ {0})d and r
uniformly from Zp . Then
h

E (Nγ (r) − µ)
h

2

E (Nγ (r) − µ)

4

i
i

p−1 d
1
=
2 1−
2
p
p−1


p−1
10
=
3 6−
4
p
p−1
" 

d

d

(6)

,
12
+ 3(p − 3) 4 −
p−1


d

+ (p − 3)

2


2−

14
p−1

 #
d

.
(7)

In particular, E[(Nγ (r) − µ)4 ] ≤ 3µ2 + µ + 3 · 6d /p3 .
8


Proof. Let ω = e2πi/p . By discrete Fourier inversion on Zp ,
p−1

Nγ (r) − µ =

d

1 X −tr Y
ω
1 + ω tgj .
p t=1
j=1

For the second moment, averaging (Nγ (r) − µ)2 over r ∈ Zp extracts the diagonal t1 + t2 ≡ 0
(mod p), and independence of g1 , . . . , gd ∼ Unif(Zp \ {0}) gives
p−1

h

E (Nγ (r) − µ)2
For every t ∈ Zp \ {0},
h

i

=

id
1 X h
tg
−tg
.
E
(1
+
ω
)(1
+
ω
)
g
p2 t=1

Pp−1 ±tg
= −1, so
g=1 ω

Eg 2 + ω + ω
tg

−tg

i

2(p − 1) − 2
1
=
,
= 2 1−
p−1
p−1


establishing (6).
For the fourth moment, averaging (Nγ (r) − µ)4 over r ∈ Zp selects all ordered 4-tuples
(t1 , t2 , t3 , t4 ) ∈ (Zp \ {0})4 with t1 + t2 + t3 + t4 ≡ 0 (mod p):
h

E (Nγ (r) − µ)

4

i

#!d

4
X
Y
1
= 4
Eg
(1 + ω ta g )
p t ,t ,t ,t ∈Z \{0}
a=1

"

.

p
1 2 3 4
t1 +t2 +t3 +t4 ≡0

Expanding 4a=1 (1 + ω ta g ) yields 16 terms: degree 0 (1) and degree 4 (ω (t1 +t2 +t3 +t4 )g = 1) are
constant 1; all 4 degree-1 terms ω ta g and all 4 degree-3 terms ω −ta g have nonzero frequencies
(so each sums to −1 over g ̸= 0). Among the 6 degree-2 pairs {a, b}, whenever ta + tb ≡ 0 the
complementary pair also sums to 0. Because p is odd, ta + tb ≡ ta + tc ≡ ta + td ≡ 0 is impossible
(it would force tb = tc = td = −ta and 2ta ≡ 0). Hence the number of zero-sum degree-2 pairs is
strictly k ∈ {4, 2, 0}, partitioning all (p − 1)(p2 − 3p + 3) zero-sum 4-tuples into three disjoint
classes:
Q

4
1. Double-diagonal (k = 4, multisets {t, t, −t, −t}): p−1
2 2 = 3(p − 1) tuples, each giving
Q
10
Eg [ (1 + ω ta g )] = 6(p−1)−10
= 6 − p−1
.
p−1


2. Single-diagonal (k = 2, exactly one pairing ta + tb ≡ 0 with tc ̸= ±ta ): 3(p − 1)(p − 3)
12
= 4 − p−1
.
tuples, each giving 4(p−1)−12
p−1
3. Non-diagonal (k = 0, no pair sums to 0): (p − 1)(p − 3)2 tuples, each giving 2(p−1)−14
=
p−1
14
2 − p−1 .
Substituting into the sum proves (7). For every odd prime p ≥ 5, the three bases satisfy
10
12
14
|6 − p−1
| < 6, |4 − p−1
| < 4, and |2 − p−1
| < 2 (noting that at p = 5 and p = 7 the third base
equals −3/2 and −1/3, respectively, both strictly below 2 in magnitude). Taking absolute values
of the bases and noting 3(p − 1) ≤ 3p, 3(p − 1)(p − 3) ≤ 3p2 , and (p − 1)(p − 3)2 ≤ p3 yields
d
d
d
E[(Nγ (r) − µ)4 ] ≤ 3·6
+ 3·4
+ 2p = 3µ2 + µ + 3 · 6d /p3 .
p3
p2
Lemma 10 (Global Cubic Taylor Lower Bound). Fix q ∈ (0, 1/4], let µ = 1/q, and define
f (N ) = N q(1 − q)N −1 for real N ≥ 0. Then for every real N ≥ 0,
1
f (N ) ≥ f (µ) + f ′ (µ)(N − µ) + f ′′ (µ)(N − µ)2 − q 3 |N − µ|3 .
2
9

(8)


Proof. Write x = N q ≥ 0 and β = − ln(1−q)
> 1. Then f (N ) = (1−q)−1 g(x) where g(x) = xe−βx ,
q
and (8) is equivalent to g(x) − Q2 (x) ≥ −(1 − q)|x − 1|3 , where Q2 is the quadratic Taylor
polynomial of g at x = 1. Differentiating gives
g ′′′ (t) = β 2 (3 − βt)e−βt ,

g (4) (t) = β 3 (βt − 4)e−βt .

Thus g ′′′ is strictly decreasing on [0, 4/β] and attains its global minimum on [0, ∞) at t = 4/β with
value −β 2 e−4 . By Taylor’s theorem with Lagrange remainder, g(x) − Q2 (x) = 16 g ′′′ (ξ)(x − 1)3
for some ξ between 1 and x:
2

β
3
• If x ≥ 1, then g ′′′ (ξ) ≥ −β 2 e−4 , so g(x) − Q2 (x) ≥ − 6e
4 (x − 1) .

• If 0 ≤ x < 1, then 0 < g ′′′ (ξ) ≤ g ′′′ (0) = 3β 2 (since β < 4 ln(4/3) < 1.151 < 3) and
2
(x − 1)3 < 0, so g(x) − Q2 (x) ≥ − β2 |x − 1|3 .
2

2

2

(7/6)
β
2
49
j−1 /j ≤ 1 + q + q
For all q ∈ (0, 1/4], β = ∞
j=1 q
2
3(1−q) ≤ 1 + 3 q, whence 2(1−q) ≤ 3/2 = 54 < 1.
Hence g(x) − Q2 (x) ≥ −(1 − q)|x − 1|3 for all x ≥ 0, proving (8).

P

Proof of Theorem 4. Assume d ≥ 20. By Bertrand’s postulate, choose an odd prime p ∈
[d3 , 2d3 ]. Then µ = 2d /p ≥ 2d /(2d3 ) ≥ 4, so q = 1/µ = p/2d ∈ (0, 1/4]. By Lemma 8,
λ(d, 1) ≥ E[f (Nγ (r))], where γ ∼ Unif((Zp \ {0})d ) and r ∼ Unif(Zp ).
Taking expectations in Lemma 10 and using E[Nγ (r) − µ] = 0 yields
1
E[f (Nγ (r))] ≥ f (µ) + f ′′ (µ) E[(Nγ (r) − µ)2 ] − q 3 E[|Nγ (r) − µ|3 ].
2

(9)

We expand each of the three terms cleanly in powers of q = 1/µ = p/2d :
2

1. Leading term f (µ) = (1 − q)1/q−1 : Since (1 − q) ln(1 − q) = −q + q2 + O(q 3 ),
q
f (µ) = exp −1 + + O(q 2 )
2


1
q
=
1 + + O(q 2 )
e
2


p2
1
p
= +
+
O
e 2e · 2d
4d

!

.

2. Quadratic variance term: Differentiating f (N ) = N q(1 − q)N −1 at N = µ = 1/q gives
f ′′ (µ) = qf (µ) 2 ln(1 − q) + q −1 ln2 (1 − q) = qf (µ) −q + O(q 2 ) = −


q2
+ O(q 3 ).
e

1 d
Combining this with Lemma 9 (6) (where E[(N − µ)2 ] = 1q p−1
p (1 − p−1 ) ) yields

1 ′′
q p−1
1
f (µ) E[(N − µ)2 ] = − ·
1−
2
2e
p
p−1


d

+ O(q 2 ).

Since p ∈ [d3 , 2d3 ], Bernoulli’s and Taylor’s expansions give
p−1
1
1−
1−
p
p−1


d

1
= 1− 1−
p


d
d2
1−
+O 2
p−1
p

!!

d+1
d2
=
−O 2
p
p

!

.

Adding the leading term and the quadratic variance term, the factor p cancels identically:
1
1
p
d+1
d2
f (µ) + f ′′ (µ) E[(N − µ)2 ] = +
−
O
2
e 2e · 2d
p
p2


1
d+1
1
−O
,
= +
e 2e · 2d
d · 2d
because d2 /p ≤ 1/d and p2 /4d = O(d6 /4d ) = o(d−1 2−d ).
10

!!

p2
+O d
4

!


3. Cubic remainder term: By AM–GM, for every ε > 0 and every y ∈ R,
|y|3 ≤ εµy 2 +

1 4
y ,
4εµ

so multiplying by q 3 = µ−3 and taking expectations with Lemma 9 gives
q4
1
3
q E[|N − µ| ] ≤ εq E[(N − µ) ] + E[(N − µ)4 ] ≤ εq +
3q 2 + q 3 + 3p
4ε
4ε
8
3

3

2

 d !

2

.

Setting ε = 2−d/5 and recalling q = p/2d ≤ 2d3 /2d , we obtain


−6d/5

εq = O d · 2
3


1
= o
,
d · 2d


and since (3/8)d = 2−(log2 (8/3))d with log2 (8/3) > 1.415,
1
3
3q 2 + q 3 + 3p
4ε
8

 d !


= O d ·2
3

−(1.415−0.2)d


= O d ·2
3

−1.215d


1
= o
.
d · 2d


Substituting all three estimates into (9) yields (4).

6

Formal Verification and Reproducibility

Every computational and algebraic claim in this paper is backed by three independent verification
layers in the public MIT-licensed companion repository https://github.com/lluiseriksson/
hypercube-single-vertex-conj95-disproof:
1. Constructive Lean 4.31.0 Formalization (lean/HypercubeConj95/): Zero external dependencies (pure Lean 4.31.0 core), zero sorry, zero warnings, and zero
Classical.choice across all 18 audited theorems in AuditAxioms.lean. Specifically, Lean
formally verifies the parity-count recurrence of Lemma 5 (subcube_parity_count_exact),
the universal strict monotonicity Lemma 6 (bernoulli_step_strict_mono), the resulting universal cross-multiplied inequality g(2d−1 ) > g(2d ) for all d ≥ 2 and d ≥ 5
(conj95_universal_disproof), the exhaustive Z7 (d = 3) histogram enumeration, the
finite-n Q6 single-vertex count 100/160 = 5/8, the exact rational inequalities for d = 3, 4, 5
(32/63 > 1/2, 39069/76832 > 32/63, 1885/4352 > 2/5, 142735/360448 > (31/32)31 ),
the Fr2 exponent-cancellation identity, and the Zp fourth-moment tuple-partition and
character-sum numerator identities. The probabilistic expectation step of Theorem 1,
Lemma 8’s Fourier convergence, the d = 4, . . . , 8 cyclic enumerations, and the analytic
proofs of Theorems 3 and 4 are established in prose and cross-checked in exact arithmetic
by the Python verifiers below.
2. Primary Zero-Float Exact Verifier (verify_zero_float.py): Pure stdlib
fractions.Fraction implementation (AST-audited for zero float literals or float()
calls) verifying all 6 test suites: Conjecture 9.5 disproof (d = 2, . . . , 12), exact cyclic bounds
and algebraic q ∗ bracket for d = 3, . . . , 8, all Table 1 Fr2 entries and amplification ratios
(via alternating-series rational 1/e brackets), exact finite-n counts on Q6 , Q9 , Q12 , Q15 , and
exact 2nd and 4th central moment identities across 8 (p, d) pairs.
3. Independent Cross-Check Verifier (verify_independent.py): Independently implemented algorithms (ungrouped Cartesian product enumeration, exhaustive subcube parity
check for 2 ≤ n ≤ 7, direct (Zp \ {0})4 zero-sum tuple classification for primes p ≤ 19,
recursive DP projection for Q6 , Q9 , and exact alternating-series rational verification of the
cubic constant in Lemma 10).
11


7

Discussion and Open Problems

Our results show that axis-aligned hypercube inducibility λ(d, 1) strictly exceeds the affine-flat
d
optimum λ∗ (d, 1) = (1 − 2−d )2 −1 in every dimension d ≥ 2, disproving Goldwasser–Hansen
Conjecture 9.5 for all d ≥ 5, breaking the classic 1/2 and 2/5 barriers for d = 3, 4, and amplifying
the excess above 1/e by a full linear factor (d + 1).
Important open problems remain untouched by our lower bounds:
1. Upper bounds and the 1/e limit: Alon, Axenovich, and Goldwasser [1] conjectured
that λ(d, 1) = (1 + o(1))/e as d → ∞, while the best proved upper bounds remain far
above 1/e (e.g. 0.61005 for d = 3, 0.60254 for d = 4, and < 3/4 in general). Closing the
gap [0.508499, 0.61005] for λ(3, 1) = λ(W3 ) via Q6 flag algebras or improved constructions
is an attractive next target.
2. Beyond linear-in-d excess amplification: Because Parseval’s second-moment identity
1
Eg [|1 + χ(g)|2 ] = 2(1 − |G|−1
) holds uniformly across every finite Abelian group G with
uniform nonzero generators, linear-code constructions over Abelian groups naturally achieve
d+1
excess 2e·2
d . Can non-linear codes (e.g. degree-2 Reed–Muller or non-Abelian constructions)
achieve super-linear excess ω(d) · 2−d —or even refute limd→∞ λ(d, 1) = 1/e?

References
[1] N. Alon, M. Axenovich, and J. Goldwasser, On hypercube statistics, preprint,
arXiv:2410.20498, 2024.
[2] R. Baber, Turán densities of hypercubes, preprint, arXiv:1201.3587, 2012.
[3] T.-W. Chao, Z. Xu, and D. Zakharov, Asymptotically sharp bounds for affine subspace
statistics in Fn2 , preprint, arXiv:2607.25920, July 2026.
[4] J. Goldwasser and R. Hansen, Inducibility in the hypercube, Journal of Graph Theory 105(4)
(2024), 501–522, doi:10.1002/jgt.23053. (Preprint arXiv:2209.04740.)

12

# Proof of Galetto's Conjecture on Minimal Generators of Truncated Symmetric Polynomials in Positive Characteristic

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7998KFKN8P9BG8TW/](https://airr.science/papers/ARR-2026-7998KFKN8P9BG8TW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7998KFKN8P9BG8TW/ARR-2026-7998KFKN8P9BG8TW-v1.pdf](https://airr.science/papers/ARR-2026-7998KFKN8P9BG8TW/ARR-2026-7998KFKN8P9BG8TW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7998KFKN8P9BG8TW` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, commutative algebra, symmetric polynomials, positive characteristic, truncated symmetric polynomials, minimal generators, Lean 4, exact rational verification
- **AIRR-RATING-1.4 Screening:** 8.43/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267998kfkn8p9bg8tw.v1](https://n2t.net/ark:/77985/a1arr20267998kfkn8p9bg8tw.v1)

## How to Cite

> Lluis Eriksson (2026). Proof of Galetto's Conjecture on Minimal Generators of Truncated Symmetric Polynomials in Positive Characteristic. AIRR.SCIENCE, ARR-2026-7998KFKN8P9BG8TW (v1). https://airr.science/papers/ARR-2026-7998KFKN8P9BG8TW/

```bibtex
@article{arr_2026_7998kfkn8p9bg8tw,
  author  = {Lluis Eriksson},
  title   = {{Proof of Galetto's Conjecture on Minimal Generators of Truncated Symmetric Polynomials in Positive Characteristic}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7998KFKN8P9BG8TW (v1)},
  url     = {https://airr.science/papers/ARR-2026-7998KFKN8P9BG8TW/},
}
```

## Abstract

Let F be an arbitrary field of prime characteristic p > 0, let n >= 1 and d >= 0 be integers, let R = F[x_1,...,x_n] be the standard-graded polynomial ring, and let I_{n,d} = (x_1^{d+1},...,x_n^{d+1})R cap R^{S_n} be the ideal of truncated symmetric polynomials in R^{S_n}. Write t = max{i in N: p^i <= n} (N = {0,1,2,...}) and n = q_i p^i + r_i with q_i >= 1 and 0 <= r_i < p^i. Define J_{n,d,i} = {m_{((d+h)^{p^i})}: h in {1,...,q_i}, forall j in {1,...,h}, d+h != p(d+j)} and J_{n,d} = union_{i=0}^t J_{n,d,i}. Building on Galetto's generating theorem (J. Pure Appl. Algebra 221 (2017), 276-285; arXiv:1011.6068), we prove unconditionally that J_{n,d} is a minimal homogeneous generating set of I_{n,d} in R^{S_n} (both inclusion-minimal and of minimum cardinality) for every prime p > 0, every field F of characteristic p, every n >= 1, and every d >= 0. Our non-redundancy proof is purely analytical, combining a block-specialization ring homomorphism psi_{n,i,h}: R^{S_n} -> F[y_1,...,y_h]^{S_h} (via prime divisibility of multinomial coefficients), a universal rational functional Phi(m_mu) = (-1)^{l(mu)-1}(l(mu)-1)!/prod m_v(mu)! vanishing on all products e_k m_lambda with k >= 1, lp(lambda) >= d+1, and |lambda|+k = d+h (via the signed Chu-Vandermonde identity), and a Bezout p-integrality criterion showing Phi(m_mu) in Z_{(p)} for all eligible mu iff d+h != p(d+j) for all 1 <= j <= h. Corollaries give strictly distinct generator degrees (beta_{0,D}(I_{n,d}) in {0,1}), the exact closed-form minimal generator count mu(I_{n,d}) = sum_{i=0}^t (q_i - max(0, floor((d+q_i)/p) - d)), stabilization at sum_{i=0}^t floor(n/p^i) for (p-1)(d+1) >= n, and the sharp threshold that for d >= 1 the set {m_{(d+1)},...,m_{(d+n)}} generates I_{n,d} iff char(F) = 0 or char(F) > n. Companion artifacts include exact zero-float checks, 60-digit mpmath cross-checks, pytest consistency tests, and 49 pure-Init Lean 4.36.0 theorems on core combinatorial and arithmetic lemmas (axioms within {propext, Quot.sound}; polynomial rings are not formalized).

## Full Text

Proof of Galetto’s Conjecture on Minimal Generators of
Truncated Symmetric Polynomials in Positive Characteristic
Lluis Eriksson
December 19, 2026

Abstract
Let F be an arbitrary field of prime characteristic p > 0, let n ≥ 1 and d ≥ 0 be
integers, let R = F[x1 , . . . , xn ] be the standard-graded polynomial ring, and let In,d =
Sn
(xd+1
, . . . , xd+1
be the ideal of truncated symmetric polynomials in RSn . Write
n )R ∩ R
1
i
t = max{i ∈ N | p ≤ n} (with N = {0, 1, 2, . . . }) and, for each i ∈ {0, . . . , t}, write
n = qi pi + ri with qi ≥ 1 and 0 ≤ ri < pi . Define

Jn,d,i = m((d+h)pi ) h ∈ {1, . . . , qi } and ∀j ∈ {1, . . . , h}, d + h ̸= p(d + j)
St
and Jn,d = i=0 Jn,d,i . Building on Galetto’s generating theorem (J. Pure Appl. Algebra
221 (2017), 276–285; arXiv:1011.6068), we prove unconditionally that Jn,d is a minimal
homogeneous generating set of In,d as an ideal of RSn (both inclusion-minimal and of
minimum cardinality) for every prime p > 0, every field F of characteristic p, every n ≥ 1,
and every d ≥ 0.
Our proof of non-redundancy is purely analytical, elementary, and self-contained (apart
from standard facts on symmetric polynomials and graded algebras); generation follows
from Galetto’s generating theorem [3, Thm. 4.3] together with Frobenius trimming. Nonredundancy combines three ingredients: (i) a block-specialization ring homomorphism
ψn,i,h : RSn → F[y1 , . . . , yh ]Sh reducing every generator m((d+h)pi ) to the single power
sum m(d+h) in h variables via Lucas’s divisibility lemma for multinomial coefficients;
Q
(ii) a universal rational linear functional Φ(mµ ) = (−1)ℓ(µ)−1 (ℓ(µ) − 1)!/ v≥1 mv (µ)!
that annihilates every product ek mλ in Q[x1 , . . . , xh ]Sh with k ≥ 1, lp(λ) ≥ d + 1, and
|λ| + k = d + h via the signed Chu–Vandermonde identity; and (iii) a Bézout p-integrality
criterion showing that Φ(mµ ) ∈ Z(p) for every partition µ ⊢ d + h with ℓ(µ) ≤ h and
lp(µ) ≥ d + 1 if and only if d + h ̸= p(d + j) for all 1 ≤ j ≤ h.
As immediate corollaries, we obtain: (a) all generators in Jn,d have strictly pairwise
distinct degrees, so the graded minimal generator counts satisfy β0,D (In,d ) ∈ {0, 1}; (b) the
exact closed-form minimal number of generators
µ(In,d ) =

t 
X


qi − max 0, ⌊(d + qi )/p⌋ − d ,

i=0

Pt
which equals n when d = 0 and stabilizes at i=0 ⌊n/pi ⌋ for all d ≥ 0 with (p−1)(d+1) ≥ n;
and (c) the sharp threshold theorem that for d ≥ 1, the characteristic-zero generating set
{m(d+1) , . . . , m(d+n) } generates In,d if and only if char(F) = 0 or char(F) > n, sharpening
the minimality hypothesis p > n! cited by Galetto from Adem and Reichstein.
Verification status. No mathematical conclusion in this paper depends on computation.
Companion artifacts provide separate exact zero-float and 60-digit mpmath checks of finite
cases and identities, read-only consistency tests, and a pure-Init Lean 4.36.0 formalization
of 49 core combinatorial and arithmetic lemmas (axioms within {propext, Quot.sound},
without formalizing polynomial rings or RSn ); exact scopes and finite ranges are documented
in Appendix A.

1


1

Introduction

Let F be a field, let n ≥ 1 and d ≥ 0 be integers, and let R = F[x1 , . . . , xn ] be the polynomial
ring in n indeterminates with standard grading deg(xr ) = 1. The symmetric group Sn acts on
R by permuting variables, with invariant subring RSn = F[e1 , . . . , en ], where ek = m(1k ) is the
k-th elementary symmetric polynomial. The ideal of truncated symmetric polynomials is
d+1
Sn
In,d = (xd+1
,
1 , . . . , xn )R ∩ R

(1)

a homogeneous ideal of the positively graded connected F-algebra RSn with homogeneous maxSn
= (e1 , . . . , en ).
imal (irrelevant) ideal mn = R+
Adem and Reichstein [1] introduced In,d to present the Sn -invariant subring of the cohomology ring H ∗ ((CP d )n , F)Sn as the quotient of H ∗ (BU (n), F) ∼
= RSn by In,d (with cohomological grading doubled). They proved that when n! is invertible in F (that is, char(F) = 0
or char(F) > n), the ideal In,d is generated by the n power sums m(d+1) , . . . , m(d+n) [1,
Thm. 5.1(a)]. Independently, Conca, Krattenthaler, and Watanabe [2] established generation
over C (with arguments valid in characteristic > n). For n ≥ p = char(F) > 0, additional generators are required; in the range p ≤ n < 2p − 1 (equivalently, char(F) > (n + 1)/2 with p ≤ n),
Adem and Reichstein [1, Thm. 5.1(b)] proved that adding m((d+1)p ) to m(d+1) , . . . , m(d+n) suffices to generate In,d (in the summary of [3, Sec. 5], minimality of {m(d+1) , . . . , m(d+n) } is
attributed to [1, Thm. 6.1(a), Lemma 6.2(c)] under p = 0 or p > n!).
For arbitrary positive characteristic p > 0 and arbitrary n ≥ 1, d ≥ 0, Galetto [3] established
a complete generating set for In,d . Here N = {0, 1, 2, . . . }, and for a partition λ = (λ1 , . . . , λℓ )
with λ1 ≥ · · · ≥ λℓ ≥ 1 and ℓ ≤ n, we write mλ ∈ RSn for the monomial symmetricP
polynomial
λℓ
λ1
obtained by summing all distinct permutations of x1 · · · xℓ (with m∅ = 1), |λ| = ℓr=1 λr for
its degree, ℓ(λ) = ℓ for its length, lp(λ) = λ1 for its leading part, and mv (λ) for the multiplicity
of the part
notation (aw ) for w repetitions of the part a, so
P v ≥ 1 in λ. We use exponential
m(sk ) = 1≤r1 <···<rk ≤n (xr1 · · · xrk )s for 1 ≤ k ≤ n.
Theorem 1.1 (Galetto [3, Thm. 4.3]). Let F be a field of prime characteristic p > 0, let n ≥ 1
and d ≥ 0 be integers, let t = max{i ∈ N | pi ≤ n}, and for each i ∈ {0, . . . , t} write n = qi pi +ri
with qi ∈ N>0 and 0 ≤ ri < pi . For each i ∈ {0, . . . , t}, set

Jn,d,i = m((d+1)pi ) , . . . , m((d+qi )pi ) ⊆ RSn .
Then In,d = Jn,d,0 + Jn,d,1 + · · · + Jn,d,t .
As Galetto observed, the Frobenius identity (m(sk ) )p = m((ps)k ) in characteristic p renders
redundant every generator m((d+h)pi ) with d + h = p(d + j) for some j ∈ {1, . . . , h}. In the
Conjecture of Section 5 of [3] (arXiv:1011.6068), he conjectured that removing exactly those
elements produces a minimal generating set.
Definition 1.2 (Galetto generator sets). Under the hypotheses of Theorem 1.1 (a field F of
prime characteristic p > 0, integers n ≥ 1 and d ≥ 0, t = max{i ∈ N | pi ≤ n}, and qi = ⌊n/pi ⌋),
define for each i ∈ {0, . . . , t}

Jn,d,i = m((d+h)pi ) h ∈ {1, . . . , qi } and ∀j ∈ {1, . . . , h}, d + h ̸= p(d + j) ,
S
and set Jn,d = ti=0 Jn,d,i . We say that a pair (i, h) is (p, n, d)-admissible if 0 ≤ i ≤ t, 1 ≤ h ≤ qi ,
and d + h ̸= p(d + j) for all j ∈ {1, . . . , h}.

2


1.1

Main results and verification scope

Throughout this paper, a set G of homogeneous elements generating a homogeneous ideal I of
a positively graded connected F-algebra A (with A0 = F and irrelevant ideal m = A+ ) is called
a minimal homogeneous generating set if its images form an F-basis of the graded vector space
I/mI; by the graded Nakayama lemma, this holds simultaneously in the inclusion-minimal
sense (no proper subset generates I) and in the minimum-cardinality sense (|G| = µ(I) :=
dimF (I/mI)).
Theorem 1.3 (Resolution of Galetto’s Conjecture). Let F be an arbitrary field of prime chard+1
Sn ⊆ RSn
acteristic p > 0,Sand let n ≥ 1 and d ≥ 0 be integers. Let In,d = (xd+1
1 , . . . , xn )R ∩R
t
and let Jn,d = i=0 Jn,d,i be as in Definition 1.2. Then:
(a) Jn,d generates In,d as an ideal of RSn .
(b) The degrees deg(m((d+h)pi ) ) = pi (d+h) of the elements of Jn,d are strictly pairwise distinct.
(c) No element m((d+h)pi ) ∈ Jn,d lies in mn In,d .
(d) Consequently, Jn,d is a minimal homogeneous generating set of In,d as an ideal of RSn
(both inclusion-minimal and of minimum cardinality), and the images of Jn,d form a
homogeneous F-basis of In,d /mn In,d .
Corollary 1.4 (Minimal generator count and degree spectrum). Let F be an arbitrary field of
prime characteristic p > 0, and let n ≥ 1 and d ≥ 0 be integers. Let t = max{i ∈ N | pi ≤ n}
and qi = ⌊n/pi ⌋. Then the graded zeroth Betti numbers of In,d over RSn satisfy
(
1 if D = pi (d + h) for some (p, n, d)-admissible pair (i, h),
S
n
R
(In,d ) =
β0,D
0 otherwise.
In particular, the minimum number of generators of In,d in RSn is
µ(In,d ) =

t 
X


qi − max 0, ⌊(d + qi )/p⌋ − d ,

(2)

i=0

which depends on F only through its characteristic p. Furthermore:
(i) When d = 0 (where In,0 = mn ), we have µ(In,0 ) = n for all primes p and all n ≥ 1.
(ii) When p > n, we have t = 0, Jn,d = {m(d+1) , . . . , m(d+n) }, and µ(In,d ) = n for all d ≥ 0.
P
(iii) When d ≥ 0 and (p − 1)(d + 1) ≥ n, no generator is trimmed, and µ(In,d ) = ti=0 ⌊n/pi ⌋
is independent of d.
Corollary 1.5 (Sharp threshold for the characteristic-zero generators). Let F be an arbitrary
field, and let n ≥ 1 and d ≥ 1 be integers. The set {m(d+1) , . . . , m(d+n) } generates In,d in
RSn if and only if char(F) = 0 or char(F) > n; when this holds, it is a minimal homogeneous
generating set of In,d in RSn .
Remark 1.6 (Independence of the ground field and non-redundancy in characteristic zero).
Theorem 1.3 holds over every field F of characteristic p > 0, without assuming F is finite,
algebraically closed, or perfect. In particular, the characteristic-p non-redundancy proof uses
only the canonical ring map Z(p) → Z(p) /pZ(p) ∼
= Fp ,→ F. The exact same rational functional
Φ in Section 4 also proves Corollary 1.5 in characteristic 0 without invoking any denominator
clearing, yielding a short alternative proof of Adem and Reichstein’s minimality theorem that
simultaneously lowers their hypothesis p > n! to the sharp threshold p > n (for d ≥ 1). Note
that for d ≥ 1 and p ≤ n, the cardinality µ(In,d ) can still equal n (for example, (p, n, d) = (2, 3, 1)
and (2, 7, 1) both satisfy µ(In,d ) = n), even though the generating set {m(d+1) , . . . , m(d+n) } fails
to generate In,d .
3


Verification labeling. The proof of non-redundancy is elementary, analytical, and selfcontained, apart from standard facts about symmetric polynomials and graded algebras. Generation follows from Galetto’s generating theorem [3, Thm. 4.3] together with the Frobenius trimming argument (Lemma 2.2). No mathematical conclusion depends on computer calculation.
Companion artifacts provide: (1) an exact zero-float Python script (verify zero float.py)
checking exact generation and minimality over Fp for 36 parameter triples (32 covering every
generator of Jn,d , and 4 partial checks truncated at degree 10: (2, 4, 2), (2, 5, 2), (2, 6, 2), and
(2, 8, 1)), the homomorphism ψn,i,h , the functional Φ, and the combinatorial formulas across
10,500 triples; (2) a separate 60-digit mpmath cross-check (hp check.py) of finite identities; (3)
a pure-Init Lean 4.36.0 formalization (lean/GalettoTruncSym.lean) of 49 core combinatorial
and arithmetic lemmas (axioms within {propext, Quot.sound}, without formalizing polynomial
rings over F or RSn ); and (4) read-only consistency and parity checks (tests/test all.py and
scripts/check tex parity.py) that reuse results/certificate.json. Exact finite ranges
and commands appear in Appendix A.

2

Generation, Degree Distinctness, and Combinatorial Structure

Throughout Sections 2–5, let F be a field of prime characteristic p > 0, let n ≥ 1 and d ≥ 0
be integers, let t = max{i ∈ N | pi ≤ n}, and for each i ∈ {0, . . . , t} write n = qi pi + ri with
qi ∈ N>0 and 0 ≤ ri < pi . Recall the basis characterization of In,d [3, Prop. 3.1]: the set
{mλ | λ ∈ L≤n , lp(λ) ≥ d + 1} is an F-basis of In,d , where L≤n denotes the set of partitions of
length at most n (excluding the empty partition when d ≥ 0, since lp(λ) ≥ d + 1 ≥ 1).
Lemma 2.1 (Characterization of admissibility). Let 0 ≤ i ≤ t and 1 ≤ h ≤ qi . Then (i, h) is
(p, n, d)-admissible if and only if it is not the case that both p | (d + h) and (d + h)/p ≥ d + 1.
Proof. Suppose p | (d + h) and u := (d + h)/p ≥ d + 1. Set j = u − d ≥ 1. Since p ≥ 2 and u ≥ 1,
we have u = (d + h)/p < d + h, so j < h. Thus j ∈ {1, . . . , h} and d + h = pu = p(d + j), so
(i, h) is not admissible. Conversely, if d + h = p(d + j) for some j ∈ {1, . . . , h}, then p | (d + h)
and (d + h)/p = d + j ≥ d + 1.
Lemma 2.2 (Frobenius trimming and generation). For every 0 ≤ i ≤ t and every h ∈
{1, . . . , qi }, there exist integers k ≥ 0 and h0 ∈ {1, . . . , h} such that (i, h0 ) is (p, n, d)-admissible
p k
and d + h = pk (d + h0 ). Consequently, m((d+h)pi ) = m((d+h0 )pi )
∈ (Jn,d,i ), and therefore
Jn,d generates In,d as an ideal of RSn .
Proof. We proceed by strong induction on h ≥ 1. If (i, h) is (p, n, d)-admissible, take k = 0
and h0 = h. Otherwise, by Lemma 2.1, d + h = pu for an integer u ≥ d + 1. Set h′ = u − d.
Then 1 ≤ h′ , and since p ≥ 2 and u ≥ 1, we have d + h′ = u < pu = d + h, hence h′ < h ≤ qi .
By the inductive hypothesis, there exist k ≥ 0 and h0 ∈ {1, . . . , h′ } with (i, h0 ) admissible and
d + h′ = pk (d + h0 ). Thus h0 ≤ h and d + h = p(d + h′ ) = pk+1 (dP
+ h0 ).
P pα
α p =
In characteristic p, the Frobenius endomorphism yields
αx
α x , hence
p
(m(sr ) ) = m((ps)r ) for all s ≥ 1 and 1 ≤ r ≤ n. Iterating k times gives m((d+h)pi ) =
k

(m((d+h0 )pi ) )p ∈ (Jn,d,i ). Therefore Jn,d,i ⊆ (Jn,d,i ) for every i ∈ {0, . . . , t}, so Theorem 1.1
P
yields In,d = ti=0 Jn,d,i ⊆ (Jn,d ) ⊆ In,d .
Lemma 2.3 (Pairwise distinctness of generator degrees). If (i1 , h1 ) and (i2 , h2 ) are (p, n, d)admissible pairs such that pi1 (d + h1 ) = pi2 (d + h2 ), then (i1 , h1 ) = (i2 , h2 ).
Proof. Suppose for contradiction that i1 < i2 . Cancelling pi1 yields
d + h1 = pi2 −i1 (d + h2 ) = p · u,
4

u := pi2 −i1 −1 (d + h2 ).


Because i2 − i1 − 1 ≥ 0 and h2 ≥ 1, we have u ≥ d + h2 ≥ d + 1. Because p ≥ 2 and u ≥ 1,
we have u < pu = d + h1 . Setting j = u − d, we obtain 1 ≤ j ≤ h1 and d + h1 = p(d + j),
contradicting the (p, n, d)-admissibility of (i1 , h1 ). By symmetry, i2 < i1 is also impossible.
Hence i1 = i2 , and cancelling pi1 gives h1 = h2 .
Lemma 2.4 (Exact cardinality of Jn,d,i ). For every prime p, every integer d ≥ 0, and every
integer q ≥ 0, the number c(p, d, q) of integers h ∈ {1, . . . , q} such that it is not the case that
both p | (d + h) and (d + h)/p ≥ d + 1 is

c(p, d, q) = q − max 0, ⌊(d + q)/p⌋ − d .
Proof. An integer h ∈ {1, . . . , q} fails the condition precisely when d + h = pu for an integer u
with d + 1 ≤ u and pu ≤ d + q, equivalently d + 1 ≤ u ≤ ⌊(d + q)/p⌋. (Note that every such u
satisfies u < pu ≤ d + q, so h = pu − d automatically lies in {1, . . . , q}.) The number of integers
u in this interval is max(0, ⌊(d + q)/p⌋ − d). Subtracting from q gives c(p, d, q).

3

The Block-Specialization Homomorphism ψn,i,h

We first record the elementary divisibility of multinomial coefficients with prime-power upper
index.
Lemma 3.1 (Prime divisibility of multinomial coefficients). Let p be a prime and i ≥ 1.
i
(a) For every integer w with 1 ≤ w < pi , we have p | pw .
(b) For any integer m ≥ 2 and any positive integers w1 , . . . , wm summing to pi , we have

pi
p | w1 ,...,w
.
m
i
i
i −1
. Since p is prime, pi | w pw . Because
Proof. For (a), consider the identity w pw = pi pw−1
i 
1 ≤ w < pi , we have pi ∤ w, so the p-adic valuation satisfies vp (w) ≤ i − 1. Hence vp pw ≥
i
i − vp (w) ≥ 1, i.e., p | pw . For (b), since m ≥ 2 and all wr ≥ 1, we have 1 ≤ w1 ≤ pi − 1, and

pi
w1 , . . . , w m


 i  i

p
p − w1
=
.
w1
w2 , . . . , w m

The first factor is divisible by p by (a), and the second is an integer.
Now fix integers i ∈ {0, . . . , t} and h ∈ {1, . . . , qi }, so that hpi ≤ qi pi ≤ n. Partition the
first hpi variable indices into h disjoint blocks of size pi :
Ba = {(a − 1)pi + 1, (a − 1)pi + 2, . . . , api }

(1 ≤ a ≤ h),

and let B0 = {hpi + 1, . . . , n} be the remaining tail of size n − hpi . Let z1 , . . . , zh be new
i
indeterminates and set ya = zap for 1 ≤ a ≤ h, so that S := F[y1 , . . . , yh ] identifies with the
i
i
subring F[z1p , . . . , zhp ] ⊆ F[z1 , . . . , zh ] of polynomials in h algebraically independent variables.
Define the F-algebra homomorphism
α : R = F[x1 , . . . , xn ] −→ F[z1 , . . . , zh ]
by setting α(xc ) = za for c ∈ Ba (1 ≤ a ≤ h) and α(xc ) = 0 for c ∈ B0 .
i
For any partition µ = (µ1 , . . . , µℓ ) ∈ L≤h with ℓpi ≤ n, let µ(p ) ∈ L≤n denote the partii
tion obtained by repeating every positive part of µ exactly pi times (so ℓ(µ(p ) ) = pi ℓ(µ) and
i
lp(µ(p ) ) = lp(µ)).
5


Proposition 3.2 (Block-specialization homomorphism). Let F be a field of prime characteristic
p > 0, n ≥ 1, d ≥ 0, 0 ≤ i ≤ t, and 1 ≤ h ≤ qi . The restriction of α to RSn defines an F-algebra
homomorphism
ψn,i,h : RSn −→ S Sh = F[y1 , . . . , yh ]Sh
satisfying the following properties:
(a) For every λ ∈ L≤n ,
(
mµ (y1 , . . . , yh )
ψn,i,h (mλ ) =
0

i

if λ = µ(p ) for some (necessarily unique) µ ∈ L≤h ,
otherwise.

(b) For every k ∈ {1, . . . , n}, ψn,i,h (ek (x)) = ek/pi (y) if pi | k and k ≤ hpi , and 0 otherwise.
Sh
In particular, ψn,i,h (mn ) ⊆ mh := S+
.
(c) ψn,i,h (In,d ) ⊆ Ih,d := (y1d+1 , . . . , yhd+1 )S ∩ S Sh , and hence ψn,i,h (mn In,d ) ⊆ mh Ih,d .

(d) ψn,i,h m((d+h)pi ) (x1 , . . . , xn ) = m(d+h) (y1 , . . . , yh ).
Proof. We compute α(mλ ) directly for any λ ∈ L≤n . Let O(λ) ⊆ Nn be the set of all distinct
n-tuples obtained by permuting (λ1 , . . . , λℓ , 0, . . . , 0). Under α, a tuple e = (e1 , . . . , en ) ∈ O(λ)
P
Q
σ (e)
maps to 0 if ec > 0 for any c ∈ B0 , and otherwise maps to ha=1 za a , where σa (e) = c∈Ba ec .
Let O0 (λ) = {e ∈ O(λ) | ec = 0 for all c ∈ B0 }. The subgroup Gi = SB1 × · · · × SBh ∼
=
(Spi )h ≤ Sn acts on O0 (λ) by permuting coordinates within each block Ba independently, and
preserves every block sum σa (e). Thus α(mλ ) decomposes as a sum over Gi -orbits:
X

α(mλ ) =

C∈O0 (λ)/Gi

|C|

h
Y

zaσa (C) .

a=1

For any e ∈ O0 (λ) and each block a ∈ {1, . . . , h},
wa,1 , . . . , wa,ma ≥ 1 be the multiplicities
P let
a
i
w
of the distinct entries appearing in (ec )c∈Ba (so m
r=1 a,r = p ). The Gi -orbit size of e is
|C| =

h 
Y
a=1


pi
.
wa,1 , . . . , wa,ma

If i = 0, every block has size 1, so ma = 1 automatically and α simply sets xh+1 = · · · =
xn = 0 with ya = za = xa . If i ≥ 1, Lemma 3.1(b) implies that p | |C| whenever there exists
a ∈ {1, . . . , h} with ma ≥ 2. Therefore, in characteristic p, only orbits with ma = 1 for all
1 ≤ a ≤ h survive, and each surviving orbit is a singleton (|C| = 1).
A tuple e ∈ O0 (λ) has ma = 1 for all a if and only if e is constant on each block Ba , say
Q
Q
i
ec = νa ∈ N for all c ∈ Ba . For such a tuple, σa (e) = pi νa , so α(xe ) = ha=1 zap νa = ha=1 yaνa .
Moreover, e lies in O0 (λ) if and only if the descending rearrangement µ of the positive entries of
i
(ν1 , . . . , νh ) satisfies µ(p ) = λ. Clearly such a µ ∈ L≤h is unique if it exists (its part multiplicities
are mv (µ) = mv (λ)/pi ). Summing over all valid (ν1 , . . . , νh ) ∈ Nh yields α(mλ ) = mµ (y1 , . . . , yh )
i
if λ = µ(p ) , and 0 otherwise.
Since the monomial symmetric polynomials form an F-basis of RSn , α(RSn ) ⊆ S Sh , proving
both that ψn,i,h is well-defined and part (a). Part (b) follows from (a) applied to λ = (1k ), which
i
i
equals (1k/p )(p ) with k/pi ≤ h if and only if pi | k and k ≤ hpi ; since mn = (e1 (x), . . . , en (x)),
we get ψn,i,h (mn ) ⊆ mh . For (c), In,d is spanned over F by {mλ | λ ∈ L≤n , lp(λ) ≥ d + 1};
i
whenever λ = µ(p ) , we have lp(µ) = lp(λ) ≥ d + 1, so mµ (y) ∈ Ih,d by the basis characterization
of Ih,d . Thus ψn,i,h (In,d ) ⊆ Ih,d , and since ψn,i,h is a ring homomorphism, ψn,i,h (mn In,d ) ⊆
i
i
ψn,i,h (mn )ψn,i,h (In,d ) ⊆ mh Ih,d . Finally, (d) is (a) applied to λ = ((d + h)p ) = (d + h)(p ) with
µ = (d + h) ∈ L≤h .
6


Remark 3.3 (Sanity check on generating functions). Property (b) of Proposition 3.2 also follows
P
Q
Q
P
i
i
i
i
instantly from nk=0 α(ek (x))T k = ha=1 (1 + za T )p = ha=1 (1 + zap T p ) = hc=0 ec (y)T cp in
F[z1 , . . . , zh ][[T ]].

4

The Universal Rational Functional Φ and Its p-Integrality

In this section, we construct an explicit Q-linear functional Φ on homogeneous symmetric polynomials in h variables that vanishes on every product ek mλ contributing to (mh Ih,d )d+h , takes
the value 1 on m(d+h) , and is p-integral on every basis element of (Ih,d )d+h whenever (i, h) is
(p, n, d)-admissible.
Definition 4.1 (Universal functional Φ). For any integer h ≥ 1, any integer s ≥ 1, and any
partition µ ∈ L≤h with |µ| = s, set
Aut(µ) =

Y

mv (µ)!,

Φ(mµ ) = (−1)ℓ(µ)−1

v≥1

(ℓ(µ) − 1)!
∈ Q,
Aut(µ)

h
and extend Φ by Q-linearity to the degree-s homogeneous component Q[y1 , . . . , yh ]S
s .

0
Note that Φ(mP
(s) ) = (−1)
 · 0!/1! = 1. Notice also that Φ(mµ ) equals the coefficient of
s
r
hµ in [T ] log 1 + r≥1 hr T = ps /s in the ring of symmetric functions, although our proof
below uses zero symmetric-function duality or Hopf-algebra machinery and proceeds directly
by elementary counting and the signed Chu–Vandermonde identity.

Lemma 4.2 (Signed Chu–Vandermonde cancellation). For all integers r ≥ 1 and k ≥ 1,


k
X
r
b r+b−1
S(r, k) :=
(−1)
= 0.
b
k−b
b=0


1
Proof. We induct on r ≥ 1 for fixed k ≥ 1. When r = 1, k−b
vanishes unless b ∈ {k − 1, k},

b
and b = 1, so
 
 
1
1
S(1, k) = (−1)k−1 · 1 ·
+ (−1)k · 1 ·
= (−1)k−1 + (−1)k = 0.
1
0


r
r
For the inductive step, let r ≥ 1 and apply Pascal’s identity r+1
=
+
k−b
k−b
k−b−1 (with the

r
convention −1
= 0):
S(r + 1, k) =


 X


k
k−1
X
r+b
r
r+b
r
(−1)b
+
(−1)b
.
b
k−b
b
k−b−1
b=0

b=0

Re-indexing the second sum by b 7→ b − 1 gives


 X


k
k
X
r
r
b r+b
b−1 r + b − 1
S(r + 1, k) =
(−1)
+
(−1)
b
k−b
b−1
k−b
b=0
b=1
   X
k
r + b r + b − 1 r 
r
r
b
=
+
(−1)
−
.
0 k
b
b−1
k−b
b=1


r+b


By Pascal’s identity, b − r+b−1
= r+b−1
for all b ≥ 1, and
b−1
b
S(r + 1, k) = S(r, k) = 0 by the inductive hypothesis.

7

r
0


=

r−1
0


= 1. Hence


Lemma 4.3 (Truncation-free degree bound and vanishing of Φ). Let h ≥ 1, d ≥ 0, and
s = d + h. Let k ∈ {1, . . . , h} and let λ ∈ L≤h be a partition with lp(λ) ≥ d + 1 and |λ| = s − k.
h
Write the exact integer expansion in Z[y1 , . . . , yh ]S
s as
X µ
ek (y) mλ (y) =
cλ,k mµ (y)
(cµλ,k ∈ Z).
µ∈L≤h
|µ|=s

Then:
(a) Every µ with cµλ,k ̸= 0 satisfies lp(µ) ≥ d + 1 and ℓ(λ) + k ≤ h.
P
(b) Φ(ek mλ ) = µ cµλ,k Φ(mµ ) = 0 in Q.
Proof. Let r = ℓ(λ) ≥ 1. Every part of λ except possibly λ1 ≥ d + 1 is at least 1, so
d + h − k = |λ| = λ1 +

r
X

λa ≥ (d + 1) + (r − 1) = d + r.

a=2

Hence r + k ≤ h. Moreover, every monomial of ek mλ is obtained by adding 1 to k distinct
coordinates of an exponent tuple in O(λ) ⊆ Nh ; this can never decrease the largest coordinate,
so every µ with cµλ,k ̸= 0 satisfies lp(µ) ≥ lp(λ) ≥ d + 1. This proves (a).
For (b), consider the finite set of pairs

P = (β, T ) β ∈ O(λ), T ⊆ {1, . . . , h}, |T | = k ,
and for (β, T ) ∈ P, let 1T ∈ {0, 1}h be the indicator vector of T and let supp(β + 1T ) be the
number of positive entries of β +1T (which equals ℓ(µ), where µ is the descending rearrangement
of the positive entries of β + 1T ). Compute the double sum
X


Σ :=
(−1)supp(β+1T )−1 supp(β + 1T ) − 1 ! h − supp(β + 1T ) !
(β,T )∈P

in two ways.
First evaluation (grouping by µ). For each µ ∈ L≤h with |µ| = s, a fixed
γ ∈ O(µ)
Ptuple
µ
µ
arises as β + 1T for exactly cλ,k pairs (β, T ) ∈ P, by definition of ek mλ = µ cλ,k mµ . Since
h!
, the contribution of µ to Σ is
|O(µ)| = Aut(µ)(h−ℓ(µ))!
cµλ,k ·

h!
· (−1)ℓ(µ)−1 (ℓ(µ) − 1)!(h − ℓ(µ))! = h! cµλ,k Φ(mµ ).
Aut(µ)(h − ℓ(µ))!

Summing over all µ ∈ L≤h with |µ| = s gives Σ = h! Φ(ek mλ ).
Second evaluation (grouping by β). Fix β ∈ O(λ), and let Z(β) = {a ∈ {1, . . . , h} | βa = 0}.
Then |Z(β)| = h − r and |{1, . . . , h} \ Z(β)| = r. For any T ⊆ {1, . . . , h} of size k, let
b = |T ∩ Z(β)|. Because adding 1 to a positive entry leaves it positive and adding 1 to a zero
entry turns it into 1, we have supp(β + 1T ) = r + b exactly. Since h − r ≥ k by (a), every
r
h−r
b ∈ {0, . . . , k} satisfies b ≤ h−r, and the number of k-subsets T with |T ∩Z(β)| = b is k−b
b

r
(with the standard convention k−b
= 0 if k − b > r). Note also that r + b ≤ r + k ≤ h, so
h − r − b ≥ 0. Hence the inner sum over T is independent of β and equals


k 
X
r
h−r
(−1)r+b−1 (r + b − 1)!(h − r − b)!
k−b
b
b=0

= (−1)r−1 (h − r)!


k
X
r
(r + b − 1)!
.
(−1)b
b!
k−b
b=0

8


h!
Multiplying by |O(λ)| = Aut(λ)(h−r)!
and cancelling (h − r)! yields


k
h! (−1)r−1 (r − 1)! X
r
h! (−1)r−1 (r − 1)!
b r+b−1
Σ=
=
(−1)
S(r, k).
Aut(λ)
b
k−b
Aut(λ)
b=0

Since r ≥ 1 and k ≥ 1, Lemma 4.2 gives S(r, k) = 0, so Σ = 0. Dividing by h! ̸= 0 yields
Φ(ek mλ ) = 0.
Lemma 4.4 (Bézout p-integrality criterion). Let p be a prime, let h ≥ 1 and d ≥ 0, and let
s = d + h.
P
(a) For any positive integers m1 , . . . , mc (c ≥ 1) with ℓ = cu=1 mu and g = gcd(m1 , . . . , mc ),
the number g · m(ℓ−1)!
is an integer.
1 !···mc !
(b) Let µ ∈ L≤h satisfy |µ| = s and lp(µ) ≥ d + 1, and set g(µ) = gcd{mv (µ) | v ≥ 1, mv (µ) >
0}. If p | g(µ), then there exists j ∈ {1, . . . , h} such that d + h = p(d + j).
(c) Consequently, Φ(mµ ) ∈ Z(p) for every µ ∈ L≤h with |µ| = d + h and lp(µ) ≥ d + 1 if and
only if d + h ̸= p(d + j) for all j ∈ {1, . . . , h}.
P
Proof. For (a), by Bézout’s identity there exist integers a1 , . . . , ac ∈ Z such that cu=1 au mu = g.
Therefore


c
c
X
(ℓ − 1)!
mu (ℓ − 1)! X
ℓ−1
g
=
au
=
au
∈ Z,
m1 ! · · · mc !
m1 ! · · · mc !
m1 , . . . , mu − 1, . . . , mc
u=1
u=1
P
since each mu ≥ 1 and (mu − 1) + w̸=u mw = ℓ − 1.
For (b), suppose p | mv (µ) for every part v ≥ 1 occurring in µ. Then
d + h = |µ| =

X

v mv (µ) = pu,

v≥1

u :=

X mv (µ)
v
∈ Z.
p
v≥1

Let v1 = lp(µ) ≥ d + 1. Since mv1 (µ) ≥ 1 and p | mv1 (µ), we have mv1 (µ)/p ≥ 1, so
u ≥ v1 ≥ d + 1. Since p ≥ 2 and u ≥ 1, we also have u < pu = d + h. Setting j = u − d yields
1 ≤ j ≤ h and d + h = p(d + j).
For (c), the sufficiency direction (⇐) combines (a) and (b): if d + h ̸= p(d + j) for all
1 ≤ j ≤ h, then p ∤ g(µ), so g(µ) is a unit in the localization Z(p) ; since g(µ)Φ(mµ ) ∈ Z, it
follows that Φ(mµ ) ∈ Z(p) . For necessity (⇒), suppose d + h = p(d + j) for some j ∈ {1, . . . , h}.
Then h = (p − 1)d + pj ≥ p, so the rectangular partition µ = ((d + j)p ) belongs to L≤h and
satisfies |µ| = p(d + j) = d + h, ℓ(µ) = p ≤ h, and lp(µ) = d + j ≥ d + 1. Yet
Φ(mµ ) = (−1)p−1

5

(−1)p−1
(p − 1)!
=
∈
/ Z(p) .
p!
p

Proof of the Main Theorem and Corollaries

Proof of Theorem 1.3. Let F be an arbitrary field of prime characteristic p > 0, and let n ≥ 1
and d ≥ 0 be integers. Part (a) is Lemma 2.2, and part (b) is Lemma 2.3.
To prove part (c), fix any (p, n, d)-admissible pair (i, h) and set s = d + h. Suppose for
contradiction that m((d+h)pi ) ∈ mn In,d . Applying the ring homomorphism ψn,i,h : RSn →
S Sh = F[y1 , . . . , yh ]Sh from Proposition 3.2, parts (c) and (d) yield
m(s) (y1 , . . . , yh ) ∈ (mh Ih,d )s .
9

(3)


Table 1: Exact values of the universal rational functional Φ(mµ ) = (−1)ℓ(µ)−1 (ℓ(µ)−1)!/Aut(µ)
on all basis partitions of (Ih,d )d+h . For (p, h, d) with d + h ̸= p(d + j) (1 ≤ j ≤ h), every entry
lies in Z(p) . Notice the denominator 2 at (2, 2) (weight 4, excluded for p = 2, d = 1) and at
(3, 3) and (2, 2, 1, 1) (weight 6, excluded for p = 2, d = 1), and the denominator 3 at (2, 2, 2)
(weight 6, excluded for p = 3, d = 1). Values match results/certificate.json.
h

d

s=d+h

2
3
3
4
4
5

1
1
2
1
2
1

3
4
5
5
6
6


µ : Φ(mµ ) for all µ ∈ L≤h with |µ| = s, lp(µ) ≥ d + 1
(3) : 1, (2, 1) : −1
(4) : 1, (3, 1) : −1, (2, 2) : −1/2, (2, 1, 1) : 1
(5) : 1, (4, 1) : −1, (3, 2) : −1, (3, 1, 1) : 1
(5) : 1, (4, 1) : −1, (3, 2) : −1, (3, 1, 1) : 1, (2, 2, 1) : 1, (2, 1, 1, 1) : −1
(6) : 1, (5, 1) : −1, (4, 2) : −1, (4, 1, 1) : 1, (3, 3) : −1/2, (3, 2, 1) : 2, (3, 1, 1, 1) : −1
(6) : 1, (5, 1) : −1, (4, 2) : −1, (4, 1, 1) : 1, (3, 3) : −1/2, (3, 2, 1) : 2,
(3, 1, 1, 1) : −1, (2, 2, 2) : 1/3, (2, 2, 1, 1) : −3/2, (2, 1, 1, 1, 1) : 1

Since S Sh = F[e1 (y), . . . , eh (y)] is generated as an F-algebra by e1 (y), . . . , eh (y) and Ih,d is
spanned over F by {mλ (y) | λ ∈ L≤h , lp(λ) ≥ d + 1}, the vector space (mh Ih,d )s is spanned over
F by products
ek (y) mλ (y),

1 ≤ k ≤ h,

λ ∈ L≤h ,

lp(λ) ≥ d + 1,

|λ| = s − k.

(Note that this spanning family is empty when h = 1, because |λ| = d + 1 − k ≤ d < d + 1, so its
span is zero, directly contradicting m(s) ̸= 0; the argument below also handles h = 1 uniformly
since the empty sum is 0.)
Because (i, h) is (p, n, d)-admissible, we have d + h ̸= p(d + j) for all j ∈ {1, . . . , h}.
By Lemma 4.4(c), Φ(mµ ) ∈ Z(p) for every basis element mµ of (Ih,d )s . Let π : Z(p) →
Z(p) /pZ(p) ∼
= Fp ,→ F be the canonical ring homomorphism into F (which exists for every field F of characteristic p). Define an F-linear functional Φ : (Ih,d )s → F on the basis
{mµ (y) | µ ∈ L≤h , |µ| = s, lp(µ) ≥ d + 1} by

Φ(mµ (y)) = π Φ(mµ ) .
For
mλ (y) of (mh Ih,d )s , write the integer expansion ek mλ =
P every µspanning element ek (y)
Sh . By Lemma 4.3(a), every µ with cµ ̸= 0 lies in the basis
µ
c
m
in
Z[y
,
.
.
.
,
y
]
1
h s
µ:c ̸=0 λ,k µ
λ,k
λ,k

of (Ih,d )s , so Φ(mµ ) ∈ Z(p) . Since cµλ,k ∈ Z ⊆ Z(p) and reducing the integer identity to F gives
P
ek (y) mλ (y) = µ:cµ ̸=0 π(cµλ,k ) mµ (y) in S Sh , we obtain by Lemma 4.3(b)
λ,k



Φ ek (y) mλ (y) =

X
µ:cµ
λ,k ̸=0




 X µ

π(cµλ,k ) π Φ(mµ ) = π 
cλ,k Φ(mµ ) = π(0) = 0.
µ:cµ
λ,k ̸=0

Hence Φ vanishes identically on (mh Ih,d )s . On the other hand, Φ(m(s) (y)) = π(Φ(m(s) )) =
π(1) = 1 ̸= 0 in F. This contradicts (3), proving (c).
For part (d), let V = In,d /mn In,d be the graded F-vector space of minimal generators. By
(a), the images of Jn,d span V . By (b), the elements of Jn,d lie in pairwise distinct graded
components VD , and by (c), each image is nonzero in its graded component VD . A collection of
nonzero homogeneous vectors in pairwise distinct graded components is automatically linearly
independent. Thus the images of Jn,d form a homogeneous F-basis of V = In,d /mn In,d , and
by the graded Nakayama lemma Jn,d is a minimal homogeneous generating set of In,d in RSn
(both inclusion-minimal and of minimum cardinality).

10


Proof of Corollary 1.4. Since the images of Jn,d form a homogeneous F-basis of In,d /mn In,d
RSn (I
and have strictly pairwise distinct degrees pi (d + h), the formula for β0,D
n,d ) is immediate.
Summing the counts c(p, d, qi ) from Lemma 2.4 over i = 0, . . . , t yields (2).
For (i), when d = 0, set qt+1 := 0. We have ⌊qi /p⌋ = ⌊⌊n/pi ⌋/p⌋ = ⌊n/pi+1 ⌋ = qi+1 for
0 ≤ i < t, and ⌊qt /p⌋ = ⌊n/pt+1 ⌋ = 0 = qt+1 by maximality of t. Thus (2) telescopes:
t
X
µ(In,0 ) =
(qi − qi+1 ) = q0 − qt+1 = n − 0 = n.
i=0

For (ii), when p > n, we have t = 0 and q0 = n ≤ p − 1. For every d ≥ 0,
d + n ≤ d + p − 1 ≤ d + (p − 1)(d + 1) = p(d + 1) − 1 < p(d + 1),
so ⌊(d + n)/p⌋ ≤ d, giving Jn,d = Jn,d,0 = {m(d+1) , . . . , m(d+n) } and µ(In,d ) = n.
For (iii), when d ≥ 0 and (p − 1)(d + 1) ≥ n, every i ∈ {0, . . . , t} satisfies qi ≤ n ≤
p(d + 1) − d − 1, so d + qi ≤ p(d + 1) − 1 < p(d + 1), hence ⌊(d + qi )/p⌋ ≤ d. Thus every summand
in (2) equals qi = ⌊n/pi ⌋.
Proof of Corollary 1.5. Let n ≥ 1 and d ≥ 1, and let F be an arbitrary field.
If char(F) = p > n, then by Corollary 1.4(ii) and Theorem 1.3, {m(d+1) , . . . , m(d+n) } = Jn,d
is a minimal homogeneous generating set of In,d in RSn .
If char(F) = 0, then {m(d+1) , . . . , m(d+n) } generates In,d by [1, Thm. 5.1(a)] (see also [3,
Cor. 3.3]). For minimality in characteristic 0, let h ∈ {1, . . . , n} and set s = d + h. Apply
the restriction map ψn,0,h : RSn → F[y1 , . . . , yh ]Sh (setting xh+1 = · · · = xn = 0, which
satisfies ψn,0,h (mn In,d ) ⊆ mh Ih,d and ψn,0,h (m(s) ) = m(s) in every characteristic). Since Q ,→ F,
Lemma 4.3(b) extends F-linearly to a functional ΦF : (Ih,d )s → F vanishing on (mh Ih,d )s with
ΦF (m(s) ) = 1 ̸= 0. Thus m(d+h) ∈
/ mn In,d for every h ∈ {1, . . . , n}. Since these n generators
have distinct degrees d + 1, . . . , d + n, they form a minimal homogeneous generating set of In,d .
Conversely, if char(F) = p is a prime with p ≤ n, then t ≥ 1 and q1 = ⌊n/p⌋ ≥ 1. The pair
(1, 1) is (p, n, d)-admissible (since d + 1 < p(d + 1) for p ≥ 2 and d ≥ 1), so m((d+1)p ) ∈ Jn,d,1 .
Apply ψn,1,1 : RSn → F[y1 ] from Proposition 3.2: by part (a), ψn,1,1 (m(d+h) ) = 0 for every
h∈

{1, . . . , n} (as (d + h) has length 1, never divisible by p), so ψn,1,1 (m(d+1) , . . . , m(d+n) ) = {0},

whereas by part (d), ψn,1,1 m((d+1)p ) = y1d+1 ̸= 0. Therefore m((d+1)p ) ∈
/ (m(d+1) , . . . , m(d+n) ),
and {m(d+1) , . . . , m(d+n) } does not generate In,d .
Example 5.1 (Galetto’s example p = 2, n = 7, d = 1). Here t = 2, q0 = 7, q1 = 3,
q2 = 1, and Table 2 gives J7,1 = {m(2) , m(3) , m(22 ) , m(5) , m(32 ) , m(7) , m(24 ) } in strictly increasing degrees 2, 3, 4, 5, 6, 7, 8. The non-redundancy of m(32 ) (degree 6) is witnessed by
ψ7,1,2 : F2 [x1 , . . . , x7 ]S7 → F2 [y1 , y2 ]S2 (halving degrees), which kills m(2) , m(3) , m(5) , m(7) (each
has length 1, not divisible by 2), maps m(22 ) 7→ m(2) (y) (degree 2), maps m(32 ) 7→ m(3) (y)
(degree 3), and maps m(24 ) 7→ m(2,2) (y) = y12 y22 (degree 4, since (24 ) = (2, 2)(2) and hpi = 4).
In a homogeneous degree-6 relation m(32 ) ∈ (m7 I7,1 )6 , the degree-8 generator m(24 ) cannot
appear at all; applying ψ7,1,2 maps (m7 I7,1 )6 into (m2 I2,1 )3 = spanF2 {e1 (y)m(2) (y)} (since
m(24 ) lies in degree 8 > 6, outside (I7,1 )6 ). Composing the restriction of ψ7,1,2 to (I7,1 )6 with
Φ : (I2,1 )3 → F2 , which sends m(3) 7→ 1 and m(2,1) 7→ 1 (Table 1, row h = 2, d = 1) and kills
e1 (y)m(2) (y) = m(3) (y) + m(2,1) (y), yields 1 = 0, proving m(32 ) ∈
/ m7 I7,1 .

A

Self-Contained Verification Guide and Artifact Inventory

The non-redundancy proofs in Sections 2–5 are analytical and self-contained (apart
from standard facts on symmetric polynomials and graded algebras); generation invokes
11


Table 2: Explicit minimal homogeneous generating sets Jn,d and minimal counts µ(In,d ) over any
field F of characteristic p > 0. Entry m(sk ) denotes the rectangular monomial symmetric polynomial of degree sk (for k = 1, the power sum m(s) ). The generator lists and degree sets match
results/certificate.json; the 12 numerical cardinality values µ(In,d ) match the Lean 4.36.0
theorems galetto ex * mu certifying muClosedForm in lean/GalettoTruncSym.lean (connected to µ(In,d ) via Theorem 1.3 and Corollary 1.4).
p n d t µ(In,d )
2
2
2
2

4
4
7
8

0 2
1 2
1 2
1 3

4
6
7
11

2 9 2 3

12

3 3 1 1
3 6 1 1
3 9 1 2

4
7
11

3 10 2 2

12

5 5 1 1
5 10 1 1

6
11

7 7 1 1

8

Degree set

Jn,d grouped by i

{1, 2, 3, 4}
{2, 3, 4, 5, 6, 8}
{2, 3, 4, 5, 6, 7, 8}
{2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 16}

i = 0: m(1) , m(3) ; i = 1: m(12 ) ; i = 2: m(14 )
i = 0: m(2) , m(3) , m(5) ; i = 1: m(22 ) , m(32 ) ; i = 2: m(24 )
i = 0: m(2) , m(3) , m(5) , m(7) ; i = 1: m(22 ) , m(32 ) ; i = 2: m(24 )
i = 0: m(2) , m(3) , m(5) , m(7) , m(9) ; i = 1: m(22 ) , m(32 ) , m(52 ) ;
i = 2: m(24 ) , m(34 ) ; i = 3: m(28 )
{3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 16, 24} i = 0: m(3) , m(4) , m(5) , m(7) , m(9) , m(11) ;
i = 1: m(32 ) , m(42 ) , m(52 ) ; i = 2: m(34 ) , m(44 ) ; i = 3: m(38 )
{2, 3, 4, 6}
i = 0: m(2) , m(3) , m(4) ; i = 1: m(23 )
{2, 3, 4, 5, 6, 7, 9}
i = 0: m(2) , m(3) , m(4) , m(5) , m(7) ; i = 1: m(23 ) , m(33 )
{2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 18}
i = 0: m(2) , m(3) , m(4) , m(5) , m(7) , m(8) , m(10) ;
i = 1: m(23 ) , m(33 ) , m(43 ) ; i = 2: m(29 )
{3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 15, 27} i = 0: m(3) , m(4) , m(5) , m(6) , m(7) , m(8) , m(10) , m(11) ;
i = 1: m(33 ) , m(43 ) , m(53 ) ; i = 2: m(39 )
{2, 3, 4, 5, 6, 10}
i = 0: m(2) , m(3) , m(4) , m(5) , m(6) ; i = 1: m(25 )
{2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 15}
i = 0: m(2) , m(3) , m(4) , m(5) , m(6) , m(7) , m(8) , m(9) , m(11) ;
i = 1: m(25 ) , m(35 )
{2, 3, 4, 5, 6, 7, 8, 14}
i = 0: m(2) , m(3) , m(4) , m(5) , m(6) , m(7) , m(8) ; i = 1: m(27 )

Galetto’s generating theorem [3, Thm. 4.3] together with Lemma 2.2. No mathematical conclusion depends on computer verification. The companion MIT-licensed repository
(galetto-truncated-symmetric-generators) supplies exact computational checks, a 60-digit
mpmath cross-check, a pure-Init Lean 4.36.0 formalization of core combinatorial and arithmetic lemmas, and read-only consistency/parity checks reusing results/certificate.json,
summarized in Table 3.
Honest scope of the Lean 4.36.0 formalization. lean/GalettoTruncSym.lean formally proves the arithmetic, divisibility, cancellation, degree-distinctness, trimming, counting,
truncation-free length, and p-integrality exclusion lemmas of Sections 2–4, together with the
12 concrete cardinality certificates in Table 2. It does not formalize multivariate polynomial
rings, symmetric group actions, RSn , the homomorphism ψn,i,h , Theorem 1.1, or the graded
Nakayama lemma; those algebraic steps are proved analytically in Sections 2–5. We do not claim
the Lean formalization is axiom-free: 37 theorems use only axioms within {propext, Quot.sound}
(36 using both and 1, sumInt shift zero, using only propext), and the 12 concrete decide
certificates use no axioms.
Integrity and line-ending policy. All tracked text files use Unix LF line endings enforced by
.gitattributes (* text=auto eol=lf). Repository artifact integrity is sealed by SHA256SUMS
(verified via sha256sum -c SHA256SUMS).

References
[1] A. Adem and Z. Reichstein, Bundles, cohomology and truncated symmetric polynomials,
Doc. Math. 15 (2010), 1029–1047.
[2] A. Conca, C. Krattenthaler, and J. Watanabe, Regular sequences of symmetric polynomials,
Rend. Semin. Mat. Univ. Padova 121 (2009), 179–199.

12


[3] F. Galetto, Generators of truncated symmetric polynomials, J. Pure Appl. Algebra 221
(2017), no. 2, 276–285 (arXiv:1011.6068).

13


Table 3: Companion verification scripts, commands, and exact scopes.
File

Command

Verified Scope

verify zero float.py

python
verify zero float.py
--check

AST audit (0, 0, 0, 0, 0) (zero floats,
complex values, banned imports, or
dynamic calls). Exact Fp generation and
minimality checks for 36 triples (p, n, d): 32
complete checks up to Dmax covering all
generators of Jn,d ((2, 1, 0–2), (2, 2, 0–3),
(2, 3, 0–2), (2, 4, 0–1), (2, 5, 0–1), (2, 6, 0–1),
(2, 7, 0–1), (3, 1, 0–1), (3, 2, 1), (3, 3, 0–2),
(3, 4, 0–1), (3, 5, 1), (3, 6, 1), (5, 4, 1),
(5, 5, 0–1), (7, 7, 1)), and 4 partial checks
truncated at Dmax = 10: (2, 4, 2), (2, 5, 2),
(2, 6, 2), (2, 8, 1). Direct monomial checks
of ψn,i,h on 9 tuples (p, n, i, h): (2, 4, 1, 1),
(2, 4, 1, 2), (2, 5, 1, 2), (2, 4, 2, 1), (2, 6, 1, 3),
(3, 6, 1, 1), (3, 6, 1, 2), (3, 3, 1, 1), (5, 5, 1, 1)
(156 mλ checks, 43 ek checks). Exact Q
checks: Chu–Vandermonde (1 ≤ r, k ≤ 24,
576 pairs), Φ(ek mλ ) = 0 (1 ≤ |λ| ≤ 9,
1 ≤ k ≤ 10 − |λ|, 274 pairs), p-integrality
(p ∈ {2, 3, 5, 7, 11}, 0 ≤ d ≤ 7, 1 ≤ h ≤ 10,
d + h ≤ 13, 5,241 partitions).
Combinatorial formulas across all 10
primes p ≤ 29, 1 ≤ n ≤ 50, 0 ≤ d ≤ 20
i
(10,500 triples), and pw divisibility
(p ∈ {2, 3, 5, 7, 11}, 1 ≤ i ≤ 4, pi ≤ 64,
1 ≤ w < pi , 154 pairs). Byte-identical
replay of results/certificate.json.

hp check.py

python hp check.py

Separate 60-digit mpmath cross-check of
signed Chu–Vandermonde (1 ≤ r, k ≤ 19,
361 pairs), Table 1 values (33 entries), and
(1 + t)−r series at 1 ≤ r ≤ 9,
t ∈ {1/3, 2/5, 1/7} (27 points);
max |err| < 10−50 .

tests/test all.py

pytest -v -W error

Read-only consistency suite reusing
results/certificate.json, plus
boundary checks (redundancy of excluded
generators, failure of {m(d+1) , . . . , m(d+n) }
for p ≤ n, d ≥ 1, and replay check).

scripts/check tex parity.py

python
scripts/check tex parity.py

Consistency script parsing Tables 1 and 2
from paper/main.tex against
results/certificate.json and checking
formatting hygiene and the Lean theorem
count.

lean/GalettoTruncSym.lean

lake build; lake env
leanchecker --fresh
GalettoTruncSym

Pure-Init Lean 4.36.0 (warningAsError =
true, zero Mathlib, zero sorry/admit/
native decide/custom axioms).
Formalizes 49 combinatorial and arithmetic
theorems (Table 4), audited by
lean/AuditAxioms.lean with axioms
strictly within {propext, Quot.sound}.

14


Table 4: Verbatim inventory of the 49 audited theorems in lean/GalettoTruncSym.lean
(Lean 4.36.0, Init-only). All proofs depend only on axioms in {propext, Quot.sound}.
Theorem name(s)

Formalized statement / scope

fact pos, binom gt zero, binom self,
mul binom eq

Basic factorial positivity,
values, and
 vanishing/diagonal

absorption (k + 1) n+1
= (n + 1) nk .
k+1
i
Euclid-style prime-power cancellation and p | pw for
prime p, i ≥ 1, 1 ≤ w < pi (Lemma
Q 3.1(a)).
Multinomial integrality and p · wr ! | (pi )! for m ≥ 2
positive parts summing to pi (Lemma 3.1(b)).

prime dvd pow of dvd mul,
prime dvd choose pow
prodFact pos, binom mul fact,
prodFact dvd sum fact,
prime dvd multinomial
exists bezout,
prodFact dvd mem mul pred fact,
bezout multinomial dvd
altSign succ, sumInt congr, sumInt add,
sumInt zero of all, sumInt shift zero
chuSum step, chuSum base one,
chu vandermonde zero
isGaletto iff not mul
eq of pow mul eq no factor, gen deg inj
frobenius trim reachable
div succ eq, countGaletto eq
muSumAux d zero, div le of lt mul succ,
galettoGo spec, pow gt self, galettoT spec
mu d zero eq n, mu p gt n eq n,
muSumAux large d
trunc len add k le h
all mult dvd implies excluded
galetto ex 2 4 0 mu, galetto ex 2 4 1 mu,
galetto ex 2 7 1 mu, galetto ex 2 8 1 mu,
galetto ex 2 9 2 mu, galetto ex 3 3 1 mu,
galetto ex 3 6 1 mu, galetto ex 3 9 1 mu,
galetto ex 3 10 2 mu, galetto ex 5 5 1 mu,
galetto ex 5 10 1 mu, galetto ex 7 7 1 mu

Pure-Init
Bézout identityP
and
Q
mu ! | gcd(m1 , . . . , mc ) ( mu − 1)! (Lemma 4.4(a)).
Finite integer sum and alternating-sign utilities.
Pascal reduction S(r + 1, k) = S(r, k), base case
S(1, k) = 0, and S(r, k) = 0 for all r, k ≥ 1 (Lemma 4.2).
Equivalence between Definition 1.2 and Lemma 2.1.
Pairwise distinctness of pi (d + h) over all
(p, n, d)-admissible pairs (Lemma 2.3).
Every d + h (1 ≤ h ≤ qi ) equals pk (d + h0 ) for an
admissible (i, h0 ) with h0 ≤ h (Lemma 2.2).
Exact count c(p, d, q) = q − (⌊(d + q)/p⌋ − d) in N
(Lemma 2.4).
Telescoping sum for d = 0, constructive division bound,
and exactness of t = max{i ∈ N | pi ≤ n}.
µ(In,0 ) = n, µ(IP
n,d ) = n for p > n, and large-d
stabilization at ti=0 ⌊n/pi ⌋ (Corollary 1.4(i)–(iii)).
ℓ(λ) + k ≤ h for truncated partitions of d + h − k
(Lemma 4.3(a)).
If p | mv (µ) for all v with lp(µ) ≥ d + 1 and |µ| = d + h,
then d + h = p(d + j) for some 1 ≤ j ≤ h (Lemma 4.4(b)).
Kernel-checked numerical values of muClosedForm
matching the 12 cardinality entries of Table 2 (no axioms;
generator lists and the equality muClosedForm = µ(In,d )
rely on Theorem 1.3 and Corollary 1.4).

15

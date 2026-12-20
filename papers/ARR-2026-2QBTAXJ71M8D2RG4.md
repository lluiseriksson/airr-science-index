# Asymptotic Optimality for Finite Additive h-Bases, the Postage Stamp Problem, and Directed Circulant Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2QBTAXJ71M8D2RG4/](https://airr.science/papers/ARR-2026-2QBTAXJ71M8D2RG4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2QBTAXJ71M8D2RG4/ARR-2026-2QBTAXJ71M8D2RG4-v1.pdf](https://airr.science/papers/ARR-2026-2QBTAXJ71M8D2RG4/ARR-2026-2QBTAXJ71M8D2RG4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2QBTAXJ71M8D2RG4` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Sergio Madrigal
- **Subjects:** Combinatorics, Graph theory, Formalized mathematics
- **Keywords:** additive h-bases, postage stamp problem, directed circulant graphs, Ben Green Problem 33, cyclotomic Vandermonde, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.78/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262qbtaxj71m8d2rg4.v1](https://n2t.net/ark:/77985/a1arr20262qbtaxj71m8d2rg4.v1)

## How to Cite

> Sergio Madrigal (2026). Asymptotic Optimality for Finite Additive h-Bases, the Postage Stamp Problem, and Directed Circulant Graphs. AIRR.SCIENCE, ARR-2026-2QBTAXJ71M8D2RG4 (v1). https://airr.science/papers/ARR-2026-2QBTAXJ71M8D2RG4/

```bibtex
@article{arr_2026_2qbtaxj71m8d2rg4,
  author  = {Sergio Madrigal},
  title   = {{Asymptotic Optimality for Finite Additive h-Bases, the Postage Stamp Problem, and Directed Circulant Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2QBTAXJ71M8D2RG4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2QBTAXJ71M8D2RG4/},
}
```

## Abstract

We determine the exact leading asymptotic constants, as the order h -> infinity, for three classical extremal problems in additive combinatorics and graph theory: the global postage stamp problem (finite additive h-bases of [0, n]), minimum additive h-bases of finite cyclic groups Z/NZ, and the degree-diameter problem for directed circulant graphs. Matching the elementary Stirling counting bound, we prove that lim_{h->infinity} (1/h) liminf_{n->infinity} F_h(n)/n^(1/h) = lim_{h->infinity} (1/h) limsup_{n->infinity} F_h(n)/n^(1/h) = 1/e, and simultaneously for cyclic groups and directed circulant graphs, lim_{h->infinity} (1/h) liminf_{N->infinity} F_h(Z/NZ)/N^(1/h) = lim_{h->infinity} (1/h) limsup_{N->infinity} F_h(Z/NZ)/N^(1/h) = 1/e. The proof combines cyclotomic companion-matrix Vandermonde spreads in GL_{hd}(Z), an exact-integer base-t carry reduction lemma with modulus-independent coordinate bounds, Chinese Remainder Theorem amplification of arbitrary finite strict-index sum covers together with an optimal non-negative base-b transfer theorem, and a two-stage probabilistic-greedy existence construction of finite seeds via pairwise-independent second moments. Applying this framework to four explicit small-order finite seeds improves the best known asymptotic bounds for cyclic h-bases and directed circulant graphs at every order h in {2, 3, 4, 5} (including Ben Green's Problem 33 at h = 2, raising L_D^-(2) from 3/8 to 7/18) and yields strictly improved non-negative postage stamp records at h in {3, 4, 5, 6} (including n(3,k)/k^3 >= 14/243). The core algebraic, carry-reduction, covering, and integer-bound lemmas, together with all explicit finite seed certificates and record comparisons, are formally machine-checked in standalone Lean 4 with zero external dependencies and zero custom axioms.

## Full Text

ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES, THE
POSTAGE STAMP PROBLEM, AND DIRECTED CIRCULANT GRAPHS
SERGIO MADRIGAL
Abstract. We determine the exact leading asymptotic constants, as the order h → ∞, for three
classical extremal problems in additive combinatorics and graph theory: the global postage stamp
problem (ﬁnite additive h-bases of [0, n]), minimum additive h-bases of ﬁnite cyclic groups Z/N Z,
and the degree–diameter problem for directed circulant graphs. Speciﬁcally, let Fh (n) denote the
minimum cardinality of a non-negative integer set A ⊆ N0 such that hA ⊇ {0, 1, . . . , n}, let n(h, k) =
max{n : Fh (n) ≤ k}, and let Fh (Z/N Z) denote the minimum size of an h-basis of Z/N Z. Matching
the elementary Stirling counting bound, we prove that
Fh (n)
Fh (n)
1
1
1
lim
lim inf
= lim
lim sup 1/h = ,
h→∞ h n→∞ n1/h
h→∞ h n→∞
e
n

1/h

equivalently limh→∞ h lim inf k→∞ n(h, k)/kh
= e, and simultaneously for cyclic groups and
directed circulant graphs,
Fh (Z/N Z)
Fh (Z/N Z)
1
1
1
= lim
= .
lim
lim inf
lim sup
h→∞ h N →∞
h→∞ h N →∞
e
N 1/h
N 1/h
The proof combines four elementary ingredients: (i) cyclotomic companion-matrix Vandermonde
spreads in GLhd (Z); (ii) an exact-integer base-t carry reduction lemma with modulus-independent
coordinate bounds; (iii) Chinese Remainder Theorem ampliﬁcation of arbitrary ﬁnite strict-index
sum covers together with an optimal non-negative base-b transfer theorem; and (iv) a two-stage
probabilistic–greedy existence construction of ﬁnite seeds via pairwise-independent second moments.
In addition, applying our ampliﬁcation and transfer framework to four explicit small-order ﬁnite
seeds improves the best known asymptotic bounds for cyclic h-bases and directed circulant graphs at
every order h ∈ {2, 3, 4, 5} (including Ben Green’s Problem 33 at h = 2, where L−
D (2) rises from 3/8
to 7/18) and yields strictly improved non-negative postage stamp records at h ∈ {3, 4, 5, 6} (including n(3, k)/k3 ≥ 14/243, beating Windecker’s 4/81 by 16.7%, and improvements of 74.5%, 145.5%,
and 238.4% for h = 4, 5, 6). The core algebraic, carry-reduction, covering, and integer-bound
lemmas—together with all explicit ﬁnite seed certiﬁcates and record comparisons—are formally
machine-checked in standalone Lean 4 with zero external dependencies and zero custom axioms.

1. Introduction and Main Results
1.1. Three classical extremal problems. Let N0 = {0, 1, 2, . . . }, and for a subset A of an
additive monoid or abelian group and an integer h ≥ 1, let
hA = {a1 + a2 + · · · + ah : a1 , . . . , ah ∈ A}
denote the h-fold sumset of A. Three closely linked extremal problems ask how small A can be
while hA covers an interval or a cyclic group.
1. The global postage stamp problem (ﬁnite additive h-bases). Following Rohrbach [21], an
additive h-basis of [0, n] = {0, 1, . . . , n} is a ﬁnite subset A ⊆ N0 such that hA ⊇ [0, n]. (Necessarily
0 ∈ A, so hA consists of all sums of at most h elements from A \ {0}; counting or omitting 0 shifts
|A| by 1 and does not aﬀect any asymptotic constant.) Deﬁne


Fh (n) = min |A| : A ⊆ N0 , hA ⊇ [0, n] ,


n(h, k) = max n ∈ N0 : Fh (n) ≤ k

(k ≥ 1),

2020 Mathematics Subject Classiﬁcation. Primary 11B13; Secondary 05C25, 05C35, 11B75, 68V20.
Key words and phrases. Additive bases, postage stamp problem, cyclic sum covers, directed circulant graphs,
degree–diameter problem, cyclotomic Vandermonde matrices, formal veriﬁcation, Lean 4.
1


2

SERGIO MADRIGAL

and the asymptotic constants
Fh (n)h
Fh (n)h
,
ch = lim sup
.
n→∞
n
n
n→∞
Because Fh (n) is non-decreasing with unit steps Fh (n + 1) ≤ Fh (n) + 1 (so every integer k ≥ 1 is
attained and Fh (n(h, k) + 1) = k + 1), we have the exact dualities lim inf k→∞ n(h, k)/k h = 1/ch
and lim supk→∞ n(h, k)/k h = 1/ch . Since an h-fold sumset of a set of size k contains at most
k+h−1
= k h /h! + Oh (k h−1 ) distinct sums, the elementary counting bound yields
h
ch = lim inf


1/h

ch ≥ h!,


ch
(h!)1/h
1
log h
≥
= +O
.
h
h
e
h

hence
l

(1.1)

m

Conversely, writing integers in base r = (n + 1)1/h gives Rohrbach’s classical trivial upper bound
l

m

1/h

Fh (n) ≤ h (n + 1)1/h , i.e., ch /h ≤ 1. Over nearly nine decades, substantial work sharpened
the lower bound on ch [15, 17, 16, 10, 8, 23, 24] (for instance, Yu [24] improved the lower bound
by a constant factor up to ≈ 1.09 in front of h!, approaching (1 − 0.0830)−1 ≈ 1.0905 as h → ∞,
1/h
which disappears upon taking h-th roots), while constructive upper bounds on ch /h moved much
more slowly: for order h = 2, Mrose [20] achieved n(2, k)/k 2 ≥ 2/7 (reproved via a diﬀerent construction by Kløve and Mossige [18]; see also Hofmeister [9] and Kohonen [13], who raised this to
85/294), while for order h = 3, Windecker [22] (see also Mrose [19] for recursive concatenation
methods and Bajnok [1]) constructed a base-3 family giving n(3, k)/k 3 ≥ 4/81, and by concatena1/h
tion n(h, k)/k h ≥ (4/3)bh/3c h−h , corresponding to ch /h ≤ (3/4)1/3 ≈ 0.90856 for 3 | h and in the
√
1/h
limit lim suph→∞ . A 2025 preprint by Faust and Tait [4] proposed ch /h ≤ 3/2 ≈ 0.86603 by
combining Jia–Shen cyclic bases with signed top-digit shifts (the preprint was subsequently withdrawn due to a gap in its companion lower-bound argument). Note also a concurrent unrefereed
online manuscript by Davis [3] that studies Conjecture 1.5 of [4] via continuous measure convolutions to deduce the iterated 1/e limit for the postage stamp problem (without cyclic/circulant
bounds, explicit small-order records, or formal veriﬁcation). In the refereed literature, it remained
1/h
open whether limh→∞ ch /h even exists, let alone equals the Stirling threshold 1/e ≈ 0.36788.
2. Finite additive h-bases of cyclic groups. For an integer N ≥ 1, let


Fh (Z/N Z) = min |A| : A ⊆ Z/N Z, hA = Z/N Z
denote the minimum cardinality of an additive h-basis (sum cover) of Z/N Z. This quantity was
studied systematically by Jia [11], Fitch and Jamison [5], Haanpää [7], Jia and Shen [12], Bevan,
Erskine, and Lewis [2], and appears for h = 2 as Problem 33 in Ben Green’s 100 Open Problems [6]
(see also Lee [14] for recent bounds on odd moduli). Following [2], deﬁne the lower and upper
asymptotic ratios
Fh (Z/N Z)
Fh (Z/N Z)
L−
inf
,
L+
.
S (h) = lim
S (h) = lim sup
1/h
N →∞
N
N 1/h
N →∞
1/h = (1/e + O( log h ))h. Because
Again, the elementary counting bound gives L−
S (h) ≥ (h!)
h
Fh (Z/N Z) ≤ Fh (N − 1) for every N ≥ 1 (reducing a non-negative h-basis of [0, N − 1] modulo N ),
we always have
1/h
+
(h!)1/h ≤ L−
(1.2)
S (h) ≤ LS (h) ≤ ch .
√
+
1
For h = 2, Jia and Shen [12] established LS (2) ≤ 3 (in particular m(2, k) ≥ ( 3 − ε)k 2 as k → ∞,
from which a base-B
√ decomposition into order-2 blocks, after absorbing inter-block carries, yields
3
L+
(h)
≤
(1
+
o(1))
S
2 h as h → ∞), and Bevan, Erskine, and Lewis [2] improved the liminf bound
3/2 3−7/6 ≈ 0.78506 using a stitching construction for directed
for all h to limh→∞ L−
S (h)/h ≤ 2
circulant graphs.


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

3

3. The degree–diameter problem for directed circulant graphs. A directed circulant graph
Cay(Z/N Z, S) with connection set S ⊆ (Z/N Z) \ {0} of out-degree k = |S| has diameter at most
h if and only if h(S ∪ {0}) = Z/N Z. Letting m(h, k) denote the largest order N of a directed
circulant graph of out-degree k and diameter at most h, we have m(h, k) = max{N : Fh (Z/N Z) ≤
k + 1} ≥ k + 1, because any h-basis A of Z/N Z can be translated to contain 0 without changing
|A| or the property hA = Z/N Z (and Fh (Z/(k + 1)Z) ≤ k + 1, so A \ {0} can always be augmented
to out-degree exactly k without increasing the diameter). Following [2], set
1/h
m(h, k)
−
and
RD
(h) = h L−
(h)
.
D
h
k→∞
k
−
−h ≤ 1/h!, so the Moore-type normalized growth rate satisﬁes
Note that L−
D (h) ≤ (LS (h))

L−
D (h) = lim inf

−
RD
(h) ≤


log h
h
=e−Θ
.
1/h
h
(h!)

−
In [2], Bevan, Erskine, and Lewis showed RD
(h) ≥ 37/6 2−3/2 ≈ 1.27379 as h → ∞, and noted that
h+1
their small-diameter direct-product method was inherently limited to L−
D (h) ≤ 2(h+2)h−1 (which
vanishes compared to 1/h! as h grows).

1.2. Main results. We resolve the exact leading asymptotic constants of all three problems simultaneously, proving that the trivial Stirling counting bound is asymptotically sharp as h → ∞ not
only along special sequences of cyclic moduli, but uniformly for all cyclic groups Z/N Z and for
strictly non-negative postage stamp bases of [0, n].
Theorem 1.1 (Asymptotic optimality for cyclic h-bases and directed circulant graphs). For every
integer h ≥ 3,


2 −h 1
2
(2h2 )1/h (h!)1/h ,
L−
(h)
≥
1
+
1+
.
D
h
h
2h2 h!
Moreover, for every integer h ≥ 4, the universal upper limit over all cyclic moduli satisﬁes
L−
S (h) ≤



1/h
L+
≤ h
S (h) ≤ ch


2
1+
h−1


2(h − 1)

2

1
h−1

((h − 1)!)
h−1

1
h−1

(1.3)

 h−1
h



.

(1.4)

Consequently,

L+ (h)
L−
1
S (h)
= lim S
= ,
and
lim R− (h) = e.
h→∞
h→∞ D
h→∞
h
h
e
Theorem 1.2 (Asymptotic optimality for the global postage stamp problem). For every integer
h ≥ 4, the non-negative postage stamp constants satisfy (1.4), and in particular
lim

1/h


ch
1
log h
,
= +O
h
e
h


1/h


ch
1
log h
.
= +O
h
e
h

Consequently,
1/h

1/h

c
c
1
lim h = lim h = ,
h→∞ h
h→∞ h
e


n(h, k)
lim h lim inf
h→∞
k→∞
kh

1/h

= e.

The engine behind Theorems 1.1 and 1.2 is a general, completely explicit seed ampliﬁcation and
transfer theorem converting any ﬁnite strict-index sum cover of a small cyclic group Z/wZ into
arbitrarily large cyclic h-bases and non-negative postage stamp (h + 1)-bases.


4

SERGIO MADRIGAL

Deﬁnition 1.3 (Strict-index h-sum cover). For integers h ≥ 1, w ≥ 1, and s ≥ h, a tuple
W = (b0 , b1 , . . . , bs−1 ) ∈ (Z/wZ)s (possibly with repeated entries) is a strict-index h-sum cover of
Z/wZ if for every z ∈ Z/wZ there exist strictly increasing indices 0 ≤ r0 < r1 < · · · < rh−1 < s
such that
br0 + br1 + · · · + brh−1 ≡ z (mod w).
Theorem 1.4 (CRT ampliﬁcation and non-negative base-b transfer). Let h ≥ 2, w ≥ 1, and s ≥ h,
and suppose W ∈ (Z/wZ)s is a strict-index h-sum cover of Z/wZ. Let p ≥ s be any prime and set
d = p − 1. Then:
(a) Cyclic / circulant ampliﬁcation. There exists a constant C = C(h, p) ∈ N0 such that for
every integer t ≥ 1 with gcd(t, w) = 1, the cyclic group Z/(wthd )Z admits an additive hbasis A (with 0 ∈ A) of cardinality |A| ≤ s(t + 2C)d . In particular, for all suﬃciently large
k,

w
m(h, k) ≥ h k h − OW,p k h−1/d ,
s
h and L− (h) ≤ s/w 1/h .
and therefore L−
(h)
≥
w/s
D
S
(b) Non-negative postage stamp transfer. For order h + 1, every suﬃciently large integer N
admits a strictly non-negative additive (h + 1)-basis S ⊆ N0 of [0, N ] achieving
ch+1 ≤

(h + 1)h+1 sh
· ,
hh
w

n(h + 1, k)
hh
w
≥
· h.
h+1
h+1
k→∞
k
(h + 1)
s

lim inf

Theorem 1.4 immediately transforms the asymptotic problem for any ﬁxed h into a ﬁnite combinatorial search for a single strict-index seed W maximizing w/sh . By exhibiting four concrete
ﬁnite seeds for h = 2, 3, 4, 5, we obtain strict improvements over all previously published records
across both domains.
Theorem 1.5 (Explicit small-order records). Applying Theorem 1.4 to the explicit strict-index
h-sum covers W2 , W3 , W4 , W5 listed in Section 7 yields:
(a) Cyclic h-bases and directed circulant graphs:
7
7
97
310
L−
, L−
, L−
, L−
,
D (2) ≥
D (3) ≥
D (4) ≥
D (5) ≥
18
81
6561
161051
strictly improving the bounds 3/8, 9/125, 13/1296, and 17/16807 of Bevan, Erskine, and
Lewis [2] by +3.7%, +20.0%, +47.4%,
p and +90.3%, respectively. In
p particular, for Ben
Green’s Problem 33 (h = 2), L−
(2)
≤
18/7
≈
1.603567
(improving
8/3 ≈ 1.632993).
S
(b) Classical non-negative postage stamp problem:
n(3, k)
14
n(4, k)
7
≥
,
lim inf
≥
,
3
4
k→∞
k→∞
k
243
k
768
n(6, k)
24832
484375
n(5, k)
≥
,
lim inf
≥
,
lim inf
k→∞
k→∞
k5
20503125
k6
3756997728
strictly improving the previous bounds 4/81, 7225/1382976, 136/275625, and 1/26244 (from
Windecker and Kohonen [13]) by +16.7%, +74.5%, +145.5%, and +238.4%, respectively.
lim inf

1.3. Overview of the method and formal veriﬁcation. To understand why previous constructions fell short of 1/e, observe that a standard base-t decomposition of Z/th Z into h disjoint digit
blocks of size t loses a factor of h! relative to the counting bound because every residue uses exactly
one element from each of the h blocks (so only 1/h! of the unordered h-tuples of blocks are used).
To capture nearly all hs combinations of s blocks, we need s linear subspaces (or lattice blocks)
B0 , . . . , Bs−1 inside Zhd such that every choice of h distinct blocks Br0 , . . . , Brh−1 generates the
entire lattice Zhd unimodularly (a unimodular spread).


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

5

In Section 2, we construct such spreads explicitly for arbitrary h and arbitrary s ≤ p (p prime)
∼ Z[ζp ], where Zd ∈ Md (Z)
by evaluating a Vandermonde matrix over the cyclotomic ring Z[Zd ] =
(d = p − 1) is the companion matrix of Φp (X) = 1 + X + · · · + X p−1 . Crucially, the partial sums
P
j
αr = r−1
j=0 Zd (0 ≤ r < p) have pairwise diﬀerences that are units in Z[Zd ] (Lemma 2.1), so every
h×h block-Vandermonde matrix L built from h distinct indices is invertible over Z (Proposition 2.3).
In Section 3, we convert lattice unimodularity into base-t cyclic covering
without ever leaving
Pn−1 n−1−k k
exact integer arithmetic: using the explicit shift-matrix identity (tIn − N ) k=0
t
N = tn In ,
we represent every residue modulo thd as πt (Lw) with coordinate bounds −C ≤ wi ≤ t + C − 1,
where C = kL−1 N Lk∞ is independent of t (Lemma 3.1). Section 4 lifts this construction via
the Chinese Remainder Theorem to prove Theorem 1.4(a), and Section 5 proves the non-negative
base-b transfer Theorem 1.4(b) using only 8 lines of elementary arithmetic.
2
In Section
j 26,wekshow that for every h ≥ 3, a strict-index h-sum cover of Z/wZ with s = h +2h−3
h
and w = h−1 /h exists via a two-stage construction: Stage 1 uses exact pairwise independence of
(h − 1)-subset sums and Cauchy–Schwarz to cover at least a h/(h + 1) fraction of Z/wZ, and Stage 2
greedily covers the remaining residues in 2h − 3 steps. Pure-integer Bernoulli inequalities for falling
factorials then complete the proofs of Theorems 1.1 and 1.2. Section 7 presents the explicit record
seeds for Theorem 1.5, and Section 8 documents our formal certiﬁcation of the core structural
lemmas and explicit seed and record certiﬁcates in pure Lean 4, together with our independent
computational veriﬁcation.
2. Cyclotomic Vandermonde Unimodular Spreads
Let p ≥ 2 be a prime and set d = p − 1 ≥ 1. Consider the p-th cyclotomic polynomial
Φp (X) = 1 + X + X + · · · + X
2

p−1

=

d
X

X j ∈ Z[X].

j=0

Let Zd ∈ Md (Z) be the companion matrix of Φp (X), whose entries are



1

if j < d − 1 and i = j + 1,
(Zd )i,j = −1 if j = d − 1,


0
otherwise,

(0 ≤ i, j < d).

∼ Zd in the
Equivalently, Zd represents multiplication by X on the free Z-module Z[X]/(Φp (X)) =
Pp−1 j
d−1
monomial basis 1, X, . . . , X
. Hence j=0 Zd = 0, and multiplying by Zd − Id yields Zdp = Id .
For each integer r with 0 ≤ r < p, deﬁne the partial-sum matrix
αr =

r−1
X

Zdj ∈ Z[Zd ] ⊆ Md (Z),

j=0

with α0 = 0 and α1 = Id . Note that Z[Zd ] is a commutative subring of Md (Z).
Lemma 2.1 (Cyclotomic unit diﬀerences). For every prime p ≥ 2 and all integers 0 ≤ r < r0 < p,
the matrix αr0 −αr is invertible in Z[Zd ] (and hence in Md (Z)). Explicitly, choosing k ∈ {1, . . . , p−1}
with (r0 − r)k ≡ 1 (mod p), the matrix
β = Zdp−r

k−1
X
i=0

satisﬁes (αr0 − αr )β = β(αr0 − αr ) = Id .

i(r0 −r)

Zd

∈ Z[Zd ]


6

SERGIO MADRIGAL

Proof. Write δ = r0 − r ∈ {1, . . . , p − 1}. Since p is prime, gcd(δ, p) = 1, so there exist integers
k ∈ {1, . . . , p − 1} and q ≥ 0 such that δk = 1 + qp. Observe that
αr 0 − αr =

0 −1
rX

Zdj = Zdr

j=r

δ−1
X

Zdj .

j=0

Multiplying by β in the commutative ring Z[Zd ] and using Zdp = Id gives


(αr0 − αr )β = Zdp 

δ−1
X
j=0



Zdj 

k−1
X

!

Zdiδ

=

δk−1
X

Zdm =

m=0

i=0

qp
X

Zdm .

m=0

P

j
Grouping the ﬁrst qp terms into q consecutive blocks of length p, each equal to Zdbp p−1
j=0 Zd = 0,
leaves only the ﬁnal term Zdqp = (Zdp )q = Id . Commutativity of Z[Zd ] gives β(αr0 − αr ) = Id as
well.
□

We now show that any Vandermonde matrix over an arbitrary commutative ring R whose pairwise diﬀerences are units is invertible over R.
Lemma 2.2 (Vandermonde invertibility over commutative rings). Let R be a commutative ring
with unity 1R , let h ≥ 1, and let a0 , . . . , ah−1 ∈ R. Suppose that for all 0 ≤ i < j < h, the diﬀerence
aj − ai is a unit in R. Then the h × h Vandermonde matrix


V (a0 , . . . , ah−1 ) = aij 0≤i,j<h ∈ Mh (R)
(with the standard convention a0j = 1R , including when aj = 0R ) admits a two-sided inverse in
Mh (R).
Proof. We proceed by induction on h. For h = 1, V (a0 ) = (1R ) is its own inverse. Assume the result
holds for h − 1 ≥ 1, and consider V = V (a0 , . . . , ah−1 ). Deﬁne the lower-bidiagonal elimination
matrix E ∈ Mh (R) by


if i = j,

1R
Ei,j = −a0 if i = j + 1,


0
otherwise.
for i ≥ j and 0 for i < j.
Then E is invertible in Mh (R), with explicit inverse (E −1 )i,j = ai−j
0
Computing the product EV gives (EV )0,j = 1R and, for i ≥ 1,
(EV )i,j = aij − a0 ai−1
= ai−1
j
j (aj − a0 ).
In particular, column 0 of EV is (1R , 0, . . . , 0)T , and the lower-right (h − 1) × (h − 1) block of EV
equals
W = V (a1 , . . . , ah−1 ) · diag(a1 − a0 , . . . , ah−1 − a0 ).
By the induction hypothesis, V (a1 , . . . , ah−1 ) has a two-sided inverse in Mh−1 (R), and by assumption each aj − a0 (1 ≤ j < h) is a unit in R, so W has a two-sided inverse W −1 ∈ Mh−1 (R). Write
EV in block form as


1 R 1T
EV =
,
where 1T = (1R , . . . , 1R ) ∈ R1×(h−1) .
0 W
Direct block multiplication conﬁrms that


U=


1R −1T W −1
∈ Mh (R)
0
W −1

is a two-sided inverse of EV , and therefore U E ∈ Mh (R) is a two-sided inverse of V .

□


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

7

Applying Lemma 2.2 to R = Z[Zd ] immediately gives our unimodular spread. For each r ∈
{0, . . . , p − 1}, deﬁne the hd × d integer block matrix




Id
 α 
 r 
 2 
α 
Br = 
 .r  ∈ Mhd×d (Z).
 . 
 . 
αrh−1
Proposition 2.3 (Cyclotomic Vandermonde unimodular spread). Let p ≥ h ≥ 1 be a prime and
set d = p − 1. For every strictly increasing h-tuple 0 ≤ r0 < r1 < · · · < rh−1 < p, the hd × hd
integer block matrix
L = Lr0 ,...,rh−1 = Br0


· · · Brh−1 ∈ Mhd (Z)

Br1

is unimodular: there exists L−1 ∈ Mhd (Z) such that LL−1 = L−1 L = Ihd .
Proof. Viewing L as the h × h matrix V (αr0 , . . . , αrh−1 ) with entries in the commutative ring
R = Z[Zd ] ⊆ Md (Z), Lemma 2.1 guarantees that αrj − αri is a unit in R for every 0 ≤ i < j < h.
By Lemma 2.2, V (αr0 , . . . , αrh−1 ) has a two-sided inverse in Mh (R), which ﬂattens to a two-sided
integer inverse L−1 ∈ Mhd (Z).
□
3. Exact-Integer Base-t Carry Reduction
To map vectors in Zn into residues modulo tn , deﬁne for any integer n ≥ 1 and t ≥ 1 the base-t
evaluation map πt : Zn → Z by
πt (x) =

n−1
X

x m tm .

m=0

Let N ∈ Mn (Z) be the lower shift matrix deﬁned by Ni,j = 1 if i = j + 1 and 0 otherwise (so
(N z)0 = 0 and (N z)i = zi−1 for 1 ≤ i < n). Set
At = tIn − N ∈ Mn (Z),

Pt =

n−1
X

tn−1−k N k ∈ Mn (Z).

k=0

Notice that (Pt )i,j

= tn−1−(i−j) for i ≥ j and 0 otherwise, and N n = 0.

Lemma 3.1 (Exact-integer base-t carry reduction). Let n ≥ 1, t ≥ 1, and let L ∈ GLn (Z) be any
unimodular integer matrix with inverse L−1 ∈ Mn (Z). Deﬁne M = L−1 N L ∈ Mn (Z) and its ℓ∞
operator norm
C(L) = kM k∞ = max

0≤i<n

n−1
X

|Mi,j | ∈ N0 ,

j=0

which depends only on L and is independent of t. Then for every integer y ∈ Z, there exists an
integer vector w ∈ Zn such that:
(i) πt (Lw) ≡ y (mod tn ), and
(ii) −C(L) ≤ wi ≤ t + C(L) − 1 for every 0 ≤ i < n.
Proof. First verify two elementary identities for At and Pt . Since N n = 0, the product telescopes:
At Pt = (tIn − N )

n−1
X
k=0

tn−1−k N k = tn In − N n = tn In .

(3.1)


8

SERGIO MADRIGAL

Second, for every z ∈ Zn , we have (At z)0 = tz0 and (At z)m = tzm − zm−1 for 1 ≤ m < n, so πt (At z)
telescopes as
πt (At z) = tz0 +

n−1
X

(tzm − zm−1 )tm = zn−1 tn ≡ 0 (mod tn ).

(3.2)

m=1

Now conjugate At and Pt by L, setting
B = L−1 At L = tIn − M ∈ Mn (Z),

Qt = L−1 Pt L ∈ Mn (Z).

By (3.1), BQt = L−1 (At Pt )L = tn In .
Given any y ∈ Z, set v = (y, 0, . . . , 0)T ∈ Zn (so πt (v) = y) and u = Qt L−1 v ∈ Zn . By Euclidean
division by tn ≥ 1 in each coordinate, write
u = tn q + r,

q ∈ Zn ,

r ∈ {0, 1, . . . , tn − 1}n .

Deﬁne w = L−1 v − Bq ∈ Zn . Then:
(i) Since LB = At L, we have Lw = v − At (Lq), so by linearity of πt and (3.2),
πt (Lw) = πt (v) − πt (At (Lq)) = y − (Lq)n−1 tn ≡ y

(mod tn ).

(ii) Multiplying w by tn and using BQt = tn In yields
tn w = tn L−1 v − tn Bq = B(Qt L−1 v − tn q) = Br = tr − M r.
For each coordinate i ∈ {0, . . . , n − 1}, since 0 ≤ rj ≤ tn − 1 for every j, we have
n−1
X
j=0

Mi,j rj ≤

n−1
X

|Mi,j |(tn − 1) ≤ C(L)(tn − 1).

j=0

Combining this with 0 ≤ tri ≤ t(tn − 1) gives
−C(L)(tn − 1) ≤ tn wi = tri − (M r)i ≤ (t + C(L))(tn − 1).
Since tn ≥ 1 and t + C(L) ≥ 1, the lower bound implies tn wi ≥ −C(L)(tn − 1) ≥ −C(L)tn ,
hence wi ≥ −C(L), and the upper bound implies tn wi ≤ (t + C(L))tn − 1 < (t + C(L))tn ,
hence wi ≤ t + C(L) − 1.
□
Remark 3.2. The proof of Lemma 3.1 uses no ﬂoating-point rounding or real geometry: the coordinate inequalities hold over Z for every t ≥ 1 (even t = 1!).
4. CRT Amplification of Finite Strict-Index Seeds
We now prove Theorem 1.4(a) by combining Proposition 2.3, Lemma 3.1, and the Chinese
Remainder Theorem.
Theorem 4.1 (CRT ampliﬁcation). Let h ≥ 2, w ≥ 1, s ≥ h, and let W = (b0 , . . . , bs−1 ) ∈ (Z/wZ)s
be a strict-index h-sum cover of Z/wZ. Let p ≥ s be prime, set d = p − 1 and n = hd, and deﬁne
the constant

C = C(h, p) =
max
C Lr0 ,...,rh−1 ∈ N0 .
0≤r0 <···<rh−1 <p

Then for every integer t ≥ 1 with gcd(t, w) = 1, letting T = thd and M = wT , there exists a subset
A ⊆ Z/M Z with 0 ∈ A and cardinality |A| ≤ s(t + 2C)d such that hA = Z/M Z.
Proof. For each r ∈ {0, . . . , s − 1}, deﬁne the r-th digit block modulo T = thd by


Er (t) = πt (Br u) mod T : u ∈ {−C, −C + 1, . . . , t + C − 1}d ⊆ Z/T Z.
Clearly |Er (t)| ≤ (t + 2C)d . Since gcd(t, w) = 1, we have gcd(w, T ) = 1, so the Chinese Remainder
Theorem provides a ring isomorphism
∼

φ : (Z/wZ) × (Z/T Z) −−→ Z/(wT )Z = Z/M Z.


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

Deﬁne
A=

s−1
[

9


φ {br } × Er (t) ⊆ Z/M Z.

r=0

P

d
Then |A| ≤ s−1
r=0 |Er (t)| ≤ s(t + 2C) .
To show that hA = Z/M Z, take an arbitrary element z ∈ Z/M Z and write φ−1 (z) = (z1 , z2 ) ∈
(Z/wZ) × (Z/T Z). Because W is a strict-index h-sum cover of Z/wZ, there exist strictly increasing
indices 0 ≤ r0 < r1 < · · · < rh−1 < s ≤ p such that

br0 + br1 + · · · + brh−1 ≡ z1

(mod w).

Let L = Lr0 ,...,rh−1 = (Br0 · · · Brh−1 ) ∈ GLhd (Z), which is unimodular by Proposition 2.3. By
deﬁnition of C, we have C(L) ≤ C. Applying Lemma 3.1 to L and any integer lift of z2 yields a
vector u = (u0 , . . . , uh−1 ) ∈ (Zd )h such that
ua ∈ {−C, . . . , t + C − 1}d
Because Lu =

(0 ≤ a < h)

Ph−1

πt (Lu) ≡ z2

and

(mod T ).

a=0 Bra ua and πt is linear,
h−1
X

πt (Bra ua ) ≡ z2

(mod T ).

a=0


Setting xa = φ bra , πt (Bra ua ) mod T ∈ A for 0 ≤ a < h, we obtain
h−1
X

xa = φ

a=0

h−1
X

bra ,

a=0

h−1
X

!

πt (Bra ua ) mod T

= φ(z1 , z2 ) = z.

a=0

Finally, since s ≥ h ≥ 2 and t + 2C ≥ 1, the set A is non-empty; picking any a0 ∈ A and replacing
A by A − a0 preserves |A| and the property hA = Z/M Z while ensuring 0 ∈ A.
□
Proof of Theorem 1.4(a). Let k be suﬃciently large; in particular, assume k ≥ s(w + 2C)d and
k is large enough that the integer t deﬁned below satisﬁes wthd > k (which holds automatically
for large k since h ≥ 2 implies wthd = ΘW,p (k h )). Let t be the largest integer satisfying t ≡ 1
(mod w) and s(t + 2C)d ≤ k. Note that t ≥ 1 and gcd(t, w) = 1, and by maximality of t we have
s(t + w + 2C)d > k, so
 1/d
k
t>
− w − 2C ≥ 0.
s
By Theorem 4.1, Z/(wthd )Z admits an additive h-basis A with 0 ∈ A and |A| ≤ s(t + 2C)d ≤ k;
hence Fh (Z/(wthd )Z) ≤ |A| ≤ k ≤ k + 1, and since wthd − 1 ≥ k, augmenting A \ {0} with arbitrary
unused non-zero residues if needed gives a directed circulant graph of out-degree exactly k and
diameter at most h. Therefore,
m(h, k) ≥ wt

hd

≥w

 1/d

k
s

!hd

− w − 2C

=


w h
k − OW,p k h−1/d .
h
s

h
hd (t ≡ 1 (mod w))
Dividing by k h and taking lim inf k→∞ yields L−
D (h) ≥ w/s , and along Nt = wt
1/h
1/h .
we have Fh (Z/Nt Z)/Nt ≤ s(t + 2C)d /(w1/h td ) → s/w1/h , giving L−
□
S (h) ≤ s/w

5. Non-Negative Base-b Transfer for the Postage Stamp Problem
We now show that any cyclic (h − 1)-basis can be lifted to a strictly non-negative additive hbasis of [0, N ] for all suﬃciently large N , using only one additional digit level and an asymptotically
negligible low-range ﬁller.


10

SERGIO MADRIGAL

l

m

Lemma 5.1 (Trivial base-r ﬁller). For all integers h ≥ 1 and M ≥ 0, setting r = (M + 1)1/h ≥ 1,
the non-negative set

D = crj : 0 ≤ j < h, 0 ≤ c < r ⊆ N0
satisﬁes |D| ≤ hr and hD ⊇ [0, M ].
Proof. Every integer s ∈ [0, M ] satisﬁes 0 ≤ s < rh , so its base-r expansion s =
0 ≤ cj < r represents s as a sum of h elements of D.

Ph−1

j=0 cj r

j with

□

Theorem 5.2 (Non-negative base-b transfer). Let h ≥ 3, b ≥ 1, and N ≥ 0. Let Acyc ⊆
{0, 1, . . . , b − 1} be an additive (h − 1)-basis of Z/bZ (i.e., for every z ∈ Z there exist a1 , . . . , ah−1 ∈
Acyc with a1 + · · · + ah−1 ≡ z (mod b)). Let D ⊆ N0 be any non-negative additive h-basis of
[0, (h − 2)b] (for instance, from Lemma 5.1). Deﬁne


S = Acyc ∪ cb : 0 ≤ c ≤ bN/bc ∪ D ⊆ N0 .
Then S is a non-negative additive h-basis of [0, N ] of cardinality
|S| ≤ |Acyc | + bN/bc + 1 + |D|.
Proof. Take any integer s ∈ [0, N ]. If s ≤ (h − 2)b, then s ∈ hD ⊆ hS by assumption on D.
Otherwise, s > (h − 2)b. Since Acyc is an (h − 1)-basis of Z/bZ, there exist a1 , . . . , ah−1 ∈ Acyc ⊆
{0, . . . , b − 1} such that
a1 + · · · + ah−1 ≡ s (mod b).
Let σ = a1 + · · · + ah−1 . Since 0 ≤ ai ≤ b − 1 for every i, we have
0 ≤ σ ≤ (h − 1)(b − 1) ≤ (h − 1)b − 1.
Because s ≡ σ (mod b), the integer c = (s − σ)/b satisﬁes s = σ + cb. Moreover,
s − σ > (h − 2)b − (h − 1)b = −b =⇒ c ≥ 0,
and since σ ≥ 0 and s ≤ N , we have cb ≤ s ≤ N , so 0 ≤ c ≤ bN/bc. Thus cb ∈ S, and
s = a1 + · · · + ah−1 + cb ∈ hS.
□
Proof of Theorem 1.4(b). Let W ∈ (Z/wZ)s be a strict-index h-sum cover of Z/wZ (h ≥ 2), let
p ≥ s be prime with d = p − 1, and set γ = s/w1/h . We construct a non-negative (h + 1)-basis of
[0, N ] for all suﬃciently large N . Set the optimal scale parameter
  h

h h+1
> 0.
γ
For any suﬃciently large N , let t be the largest integer such that t ≡ 1 (mod w) and
β∗ =

h

b = wthd ≤ β∗ N h+1 .
Since t → ∞ as N → ∞ and consecutive values of t ≡ 1 (mod w) diﬀer by w, we have
b
→1
as N → ∞.
h
β∗ N h+1
By Theorem 4.1 (applied at order h), there exists Acyc ⊆ {0, . . . , b − 1} that is an additive h-basis
of Z/bZ of size


1/h

|Acyc | ≤ s(t + 2C)d = γ + o(1) b1/h = γβ∗


1

+ o(1) N h+1 .

1

Meanwhile, bN/bc + 1 = (β∗−1 + o(1))N h+1 , and Lemma 5.1 provides a non-negative (h + 1)-basis
D of [0, (h − 1)b] of size


|D| ≤ (h + 1)

 1


h

(h − 1)b + 1 h+1 = Oh,W,p N (h+1)2


1


= o N h+1 ,


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

11

h
1
because (h+1)
2 < h+1 . By Theorem 5.2 (at order h+1 ≥ 3), the set S is a non-negative (h+1)-basis
of [0, N ] with
|S|
Fh+1 (N )
1/h
≤
≤ γβ∗ + β∗−1 + o(1).
1
1
N h+1
N h+1
1/h
−1
h/(h+1)
Evaluating γβ∗ + β∗ at β∗ = (h/γ)
gives

  1

  h

  h

γ h+1
γ
h h+1
+
= (h + 1)
γ
γ
h
h
Raising both sides to the (h + 1)-th power yields

h+1

.

(h + 1)h+1 h (h + 1)h+1 sh
Fh+1 (N )h+1
≤
γ =
· ,
N
hh
hh
w
N →∞

ch+1 = lim sup

h

h
w
and dually lim inf k→∞ n(h + 1, k)/k h+1 = 1/ch+1 ≥ (h+1)
h+1 sh .

□

6. Two-Stage Finite Seed Existence and Asymptotic Optimality
We now show that for every order h ≥ 3, there exists a strict-index h-sum cover of Z/wZ whose
eﬃciency s/w1/h matches the Stirling bound (h!)1/h up to a (1 + O( logh h )) factor.
Theorem 6.1 (Two-stage ﬁnite seed existence). For every integer h ≥ 3, set
s1 = h2 ,

s2 = 2h − 3,

s = s1 + s2 = h2 + 2h − 3,

 2 
 h 


w =  h−1  .

h

Then w ≥ 1 and there exists a strict-index h-sum cover W ∈ (Z/wZ)s of Z/wZ.
The proof proceeds in two deterministic ﬁnite-counting stages, followed by two pure-integer
inequalities veriﬁed for all h ≥ 3.
2


h
, and w =
Lemma 6.2 (Stage 1: second-moment covering). Let h ≥ 3, s1 = h2 , M = h−1
∗
s
bM/hc ≥ 1. Then there exists a tuple ω = (b0 , . . . , bs1 −1 ) ∈ (Z/wZ) 1 such that the set of strictindex (h − 1)-sums

S1 (ω ∗ ) =

nh−2
X

o

bia mod w : 0 ≤ i0 < i1 < · · · < ih−2 < s1 ⊆ Z/wZ

a=0
∗
satisﬁes (h + 1) |S1 (ω )| ≥ hw.

Proof. Let Ω = (Z/wZ)s1 (|Ω| = ws1 ) and let I be the family of all (h − 1)-element subsets
of
P
{0, . . . , s1 − 1}, so |I| = M . For each ω = (x0 , . . . , xs1 −1 ) ∈ Ω and I ∈ I, let YI (ω) = i∈I xi
(mod w). For each target residue z ∈ Z/wZ, deﬁne the representation count
X(ω, z) = {I ∈ I : YI (ω) = z} .
We compute the exact ﬁrst and second moments of X(·, z) over Ω. First, since h − 1 ≥ 2, every
I ∈ I is non-empty; choosing u ∈ I, forPany ﬁxed assignment to {xi : i 6= u} there is a unique value
of xu ∈ Z/wZ with YI (ω) = z. Hence ω∈Ω 1YI (ω)=z = ws1 −1 , and summing over I ∈ I gives
A :=

X

X(ω, z) = M ws1 −1 .

ω∈Ω

Second, for any two distinct sets I, J ∈ I, because |I| = |J| = h − 1, neither contains the other,
so there exist distinct indices u ∈ I \ J and v ∈ J \ I. Fixing all coordinates outside {u, v},


12

SERGIO MADRIGAL

the equations YI (ω) = z and YJ (ω) = z uniquely determine xu and xv independently. Hence
s1 −2 , and therefore
ω∈Ω 1YI (ω)=z 1YJ (ω)=z = w

P

X

X(ω, z)2 = M ws1 −1 + M (M − 1)ws1 −2 ≤ ws1 −2 M (M + w) =: B.

ω∈Ω

By the ﬁnite Cauchy–Schwarz inequality applied to ω 7→ X(ω, z),
A2 ≤ {ω ∈ Ω : X(ω, z) > 0} ·

X

X(ω, z)2 ≤ {ω ∈ Ω : X(ω, z) > 0} · B.

ω∈Ω

Since w = bM/hc, we have M ≥ hw, whence (h + 1)M ≥ h(M + w). Multiplying by M w2s1 −2
yields (h + 1)A2 ≥ h|Ω|B, so cancelling B ≥ 1 gives
(h + 1) {ω ∈ Ω : X(ω, z) > 0} ≥ h|Ω|

for every z ∈ Z/wZ.

Summing over all z ∈ Z/wZ and exchanging the order of summation gives
(h + 1)

X

X

|S1 (ω)| = (h + 1)

ω∈Ω

{ω ∈ Ω : X(ω, z) > 0} ≥ hw|Ω|.

z∈Z/wZ

By the pigeonhole principle, there exists ω ∗ ∈ Ω with (h + 1) |S1 (ω ∗ )| ≥ hw.

□

Lemma 6.3 (Stage 2: exact greedy covering). Let w ≥ 1, K ≥ 1, and S1 ⊆ Z/wZ satisfy
(K + 1)|S1 | ≥ Kw. For any integer s2 ≥ 0 with (K + 1)s2 > w, there exists a tuple W2 =
(c0 , . . . , cs2 −1 ) ∈ (Z/wZ)s2 such that S1 + {c0 , . . . , cs2 −1 } = Z/wZ.
Proof. Given any subset U ⊆ Z/wZ, double-counting pairs (z, c) ∈ U × (Z/wZ) with z − c ∈
/ S1
gives
X

U \ (S1 + c) = |U | · w − |S1 | .
c∈Z/wZ

Since (K + 1)|S1 | ≥ Kw, we have (K + 1)(w − |S1 |) ≤ w, so
(K + 1)

X

U \ (S1 + c) ≤ w|U |.

c∈Z/wZ

Hence there exists c ∈ Z/wZ with (K + 1) |U \ (S1 + c)| ≤ |U |. Starting from U0 = Z/wZ
(|U0 | = w) and iterating this step s2 times produces c0 , . . . , cs2 −1 ∈ Z/wZ and uncovered sets
Um = Um−1 \ (S1 + cm−1 ) satisfying
(K + 1)s2 |Us2 | ≤ w.
Since (K + 1)s2 > w, we must have |Us2 | = 0, so Us2 = ∅ and S1 + {c0 , . . . , cs2 −1 } = Z/wZ.
Lemma 6.4 (Pure-integer asymptotic seed bounds). For every integer h ≥ 3, let w =
Then:
(i) 2wh! ≥ h2h−2 , and in particular w ≥ 1;
(ii) w < (h + 1)2h−3 .

j

h2


□
k

h−1 /h .


Q

N
Proof. Write (N )k = k−1
j=0 (N − j) for the falling factorial, so k k! = (N )k .
For (i), we ﬁrst prove the pure-integer Bernoulli lower bound

2(N )k + k(k − 1)N k−1 ≥ 2N k

(1 ≤ k ≤ N )

(6.1)

by induction on k. The base case k = 1 is the identity 2N + 0 = 2N . Assuming (6.1) for k ≥ 1
with k + 1 ≤ N , multiply by N − k ≥ 1 and use N − k ≤ N in the second term:
2(N )k+1 + (k + 1)kN k = 2(N )k (N − k) + k(k − 1)N k + 2kN k


≥ 2(N )k + k(k − 1)N k−1 (N − k) + 2kN k
≥ 2N k (N − k) + 2kN k = 2N k+1 ,


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

13

proving (6.1). Applying (6.1) with N = h2 and k = h − 1 ≤ h2 gives
2(h2 )h−1 + (h − 1)(h − 2)h2h−4 ≥ 2h2h−2 .
Since (h − 1)(h − 2) + (3h − 2) = h2 , rewriting 2h2h−2 = h2h−2 + h2 h2h−4 gives
2(h2 )h−1 ≥ h2h−2 + (3h − 2)h2h−4 .

On the other hand,

h2 
h−1 ≤ hw + (h − 1), so multiplying by 2(h − 1)! and using h(h − 1)! = h! gives

!

h2
(h − 1)! ≤ 2wh! + 2(h − 1)(h − 1)!.
2(h )h−1 = 2
h−1
2

For every h ≥ 3, we have h − 1 ≤ 2h − 4, so (h − 1)! ≤ hh−1 ≤ h2h−4 , and clearly 2(h − 1) ≤ 3h − 2.
Thus 2(h − 1)(h − 1)! ≤ (3h − 2)h2h−4 , and comparing the two bounds yields 2wh! ≥ h2h−2 .
h2 
≤ (h2 )h−1 ≤ (h2 )h−1 = h2h−2 = h · h2h−3 , dividing by h gives w ≤ h2h−3 <
For (ii), since h−1
(h + 1)2h−3 because 2h − 3 ≥ 3 > 0.
□
Proof of Theorem 6.1. By Lemma 6.4(i), w ≥ 1. Lemma 6.2 yields ω ∗ = (b0 , . . . , bs1 −1 ) ∈ (Z/wZ)s1
with (h + 1)|S1 (ω ∗ )| ≥ hw. By Lemma 6.4(ii), (h + 1)s2 = (h + 1)2h−3 > w, so Lemma 6.3 (with
K = h) yields W2 = (c0 , . . . , cs2 −1 ) ∈ (Z/wZ)s2 with S1 (ω ∗ )+{c0 , . . . , cs2 −1 } = Z/wZ. Concatenate
the two tuples to form
W = (b0 , . . . , bs1 −1 , c0 , . . . , cs2 −1 ) ∈ (Z/wZ)s .
For every z ∈ Z/wZ, there exist strictly increasing indices 0 ≤ i0 < · · · < ih−2 < s1 and an index
j ∈ {0, . . . , s2 − 1} with bi0 + · · · + bih−2 + cj ≡ z (mod w). Setting ra = ia (0 ≤ a ≤ h − 2) and
rh−1 = s1 + j gives 0 ≤ r0 < · · · < rh−2 < s1 ≤ rh−1 < s, so W is a strict-index h-sum cover of
Z/wZ.
□
Proof of Theorems 1.1 and 1.2. Let h ≥ 3 and jlet W ∈k(Z/wZ)s be the strict-index h-sum cover
h2 
/h . By Lemma 6.4(i),
of Theorem 6.1, with s = h2 + 2h − 3 and w = h−1


h2h−2
h2h
s
h2 + 2h
2
(2h2 )1/h (h!)1/h .
w≥
= 2 ,
so
≤
(2h2 h!)1/h = 1 +
2
1/h
2h!
2h h!
h
h
w
Choosing any prime p ≥ s and applying Theorem 1.4(a) immediately yields (1.3). For every h ≥ 4,
choosing a prime p ≥ sh−1 and applying Theorem 1.4(b) to the order-(h−1) seed from Theorem 6.1
together with (1.2) yields
 h−1


1/h

L+
S (h) ≤ ch



≤ h

h

sh−1
1
h−1

(h − 1) wh−1







2
≤ h 1 +
h−1


1

2(h − 1)

h−1
1
2  h−1 ((h − 1)!)

h−1

 h−1
h



,

which is (1.4). By Stirling’s formula, (m!)1/m /m = e−1 (1 + O( logmm )), and (1 + 2/m)(2m2 )1/m =
1 + O( logmm ). Raising (e−1 (1 + O( logh h )))1−1/h still equals e−1 + O( logh h ). Combining this with the
counting lower bound (1.1) and (1.2) establishes all limits in Theorems 1.1 and 1.2.
□
Table 1 illustrates the quantitative convergence of our explicit closed-form bound (1.3) to 1/e ≈
0.367879.


14

SERGIO MADRIGAL

Table 1. Quantitative convergence of the two-stage bound L−
S (h)/h to 1/e ≈ 0.367879.
h Stirling (h!)1/h /h Exact s/(hw1/h ) Closed bound (1.3)/h
10
20
50
100
500
1000

0.452873
0.415218
0.389665
0.379927
0.370854
0.369492

0.871484
0.625504
0.477853
0.426861
0.382084
0.375567

0.923125
0.638004
0.480512
0.427869
0.382239
0.375641

7. Explicit New World Records for Small Fixed Orders
For small orders h ∈ {2, 3, 4, 5}, direct combinatorial optimization produces strict-index h-sum
covers Wh ∈ (Z/wZ)s that dramatically outperform both the general asymptotic formula of Section 6 and all previously known constructions:
W2 = (0, 2, 6, 7, 18, 21, 28, 35, 38, 49, 50, 54)

in Z/56Z

(s = 12, pmin = 13),

W3 = (0, 7, 22, 31, 35, 41, 47, 52, 55)

in Z/63Z

(s = 9, pmin = 11),

W4 = (0, 8, 12, 45, 46, 47, 52, 67, 82)

in Z/97Z

(s = 9, pmin = 11),

W5 = (0, 9, 14, 97, 101, 105, 128, 159, 182, 194, 210)

in Z/310Z

(s = 11, pmin = 11).

Each tuple Wh is certiﬁed by both our Lean 4 kernel proof (Section 8) and our standalone Python
script to be a strict-index h-sum cover of Z/wZ. Notice that W2 is symmetric modulo 56 (W2 =
−W2 in Z/56Z, with ﬁxed points 0 and 28 and ﬁve complementary pairs {2, 54}, {6, 50}, {7, 49},
{18, 38}, {21, 35}), and even at h = 3 the single seed W3 already achieves L−
S (3)/3 ≤ 2.261842/3 ≈
0.753947, strictly below the all-diameter asymptotic limit 23/2 3−7/6 ≈ 0.78506 of Bevan, Erskine,
and Lewis [2].
Proof of Theorem 1.5. Substituting the four certiﬁed seeds W2 , W3 , W4 , W5 into Theorem 1.4(a)
produces the cyclic and directed circulant bounds in Table 2 (for h = 2, 56/122 = 7/18; for h = 3,
63/93 = 7/81; for h = 4, 97/94 = 97/6561; for h = 5, 310/115 = 310/161051). Substituting the
same seeds into Theorem 1.4(b) produces the strictly non-negative postage stamp bounds for orders
3, 4, 5, 6 in Table 3:
22 7
14
·
=
,
3
3 18
243

33 7
7
·
=
,
4
4 81
768

44 97
24832
·
=
,
5
5 6561
20503125

55
310
484375
·
=
. □
6
6 161051
3756997728

Table 2. New cyclic h-basis and directed circulant graph records versus Bevan–
Erskine–Lewis [2] (BEL).
h

(s, w)

pmin

Prev. L−
D (h) (BEL)

2
3
4
5

(12, 56)
(9, 63)
(9, 97)
(11, 310)

13
11
11
11

3/8 (0.375000)
9/125 (0.072000)
13/1296 (0.010031)
17/16807 (0.001011)

New L−
D (h)

Gain

New L−
S (h)

−
New RD
(h)

7/18 (0.388889)
+3.7%
7/81 (0.086420)
+20.0%
97/6561 (0.014784)
+47.4%
310/161051 (0.001925) +90.3%

1.603567
2.261842
2.867805
3.492371

1.247219
1.326352
1.394795
1.431692

Remark 7.1 (Ben Green’s Problem 33 and Lee’s odd-modulus ampliﬁcation). At h = 2, Problem 33
of
admitting a subset A ⊆ Z/qZ of size
√Green [6] asks whether there exist inﬁnitely many integers q √
−
−2
2). Recall that L−
( 2 + o(1))q 1/2 with A + A = Z/qZ (that is, whether L−
(2)
=
S
D (2) ≤ (LS (2))
−
+
(while the corresponding upper limit satisﬁes LD (2) = (LS (2))−2 ). Previously, Bevan, Erskine,


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

15

p

−
and Lewis [2] established L−
8/3 ≈ 1.632993. Independently, Lee [14,
D (2) ≥ 3/8 and LS (2) ≤
Theorem S9.2] introduced a seed-ampliﬁcation mechanism for h = 2 and odd moduli w (using
2
slopes 2i on Z/qZ × Z/(q − C)Z × Z/wZ), yielding L−
D (2) ≥ w/s and the explicit odd-modulus
bound 53/144 ≈ 0.368056. Our cyclotomic Vandermonde framework extends seed ampliﬁcation
to arbitrary orders h ≥ 2 and arbitrary moduli w ≥ 1 (including
even moduli); applied to W2
p
−
in Z/56Z, it gives L−
(2)
≥
7/18
≈
0.388889
and
L
(2)
≤
18/7
≈ 1.603567, achieved along
D
S
24
Nt = 56t (t ≡ 1 (mod 56)).

Table 3. New non-negative postage stamp records versus previous best published
bounds from Windecker [22] (W) and Kohonen [13] (K), combined via optimal Mrosetype concatenation [19] for h ≥ 4.
h

Prev. lim inf n(h, k)/k h

3
4
5
6

4/81 (0.049383, W)
7225/1382976 (0.005224, K2 )
136/275625 (0.000493, W+K)
1/26244 (0.000038, W2 )

New lim inf n(h, k)/k h

Gain

14/243 (0.057613)
+16.7%
7/768 (0.009115)
+74.5%
24832/20503125 (0.001211)
+145.5%
484375/3756997728 (0.000129) +238.4%

1/h

1/h

Prev. ch

New ch

2.725681
3.719583
4.585175
5.451362

2.589163
3.236427
3.831437
4.449145

Note that Table 3 compares
against the best bounds in the refereed literature; even against
√
3 −h
of the withdrawn preprint [4] (which gives 1/144 ≈ 0.006944 at
the asymptotic curve ( 2 h)
h = 4 and 1/19683
≈
0.000051
at h = √6, while its ﬁnite signed-basis
2.4 gives the
√
√ Theorem
−4
−5
−6
weaker bounds ( 3 + 2) ≈ 0.005155, (2 3 + 1) ≈ 0.000564, and (2 3 + 2) ≈ 0.0000370 at
h = 4, 5, 6), our strictly non-negative bounds 7/768 ≈ 0.009115, 24832/20503125 ≈ 0.001211, and
484375/3756997728 ≈ 0.000129 are substantially sharper.
8. Formal Certification in Lean 4 and Computational Verification
To ensure complete freedom from sign errors, boundary-case oversights, and arithmetic mistakes,
the core algebraic, carry-reduction, covering, and integer-bound lemmas of this paper—together
with all explicit ﬁnite seed certiﬁcates—have been formally certiﬁed in a standalone Lean 4 ﬁle
AsymptoticAdditiveHBases.lean (compiled under Lean 4.37.0 with zero external library dependencies, zero sorry, zero errors, and zero warnings). Table 4 maps each certiﬁed component to its
veriﬁed Lean 4 identiﬁer.
Executing lean AsymptoticAdditiveHBases.lean terminates with exit code 0 and zero warnings; #print axioms conﬁrms that all eighteen structural and soundness theorems depend solely
on the standard Lean 4 foundations [propext, Classical.choice, Quot.sound] and that all
twelve ﬁnite seed and record comparison certiﬁcates (record_seed_h2..h5, beats_BEL_h2..h5,
beats_postage_h3..h6) depend on no axioms at all. To be completely transparent about the
boundary between mechanized and paper proofs, the following steps remain proved in the text
rather than inside pure Lean 4 (without Mathlib): (i) the combinatorial veriﬁcation of the exact
pairwise-independent moments over Ω = (Z/wZ)s1 in Lemma 6.2 and the Stage 1–2 concatenation
in Theorem 6.1; (ii) the ﬁnite cardinality bounds (|A| ≤ s(t + 2C)d , |S| ≤ |Acyc | + bN/bc + 1 + |D|)
and instantiating the abstract CRT covering lemma crt_amplification with the concrete blocks
Er (t) from Lemma 3.1 (and cyclotomic_unit_diff and cyclotomic_vandermonde_unimodular
take the modular inverse identity (r0 − r)k = 1 + q(d + 1) directly as an explicit hypothesis rather
than deriving it from primality of p = d + 1); and (iii) the asymptotic deductions in Theorems 1.1–
1.4 (selecting maximal t ≡ 1 (mod w), optimizing β∗ , and passing to the real h-th-root limit via
Stirling’s formula).


16

SERGIO MADRIGAL

Table 4. Correspondence between manuscript components and formal Lean 4 theorems in AsymptoticAdditiveHBases.lean.
Certiﬁed Component

Lean 4 Identiﬁer

Axiom Footprint

Lemma 2.1
Lemma 2.2
Proposition 2.3
Lemma 3.1
Theorem 4.1 (CRT covering)
Lemma 5.1 (covering)
Theorem 5.2 (covering)
Lemma 6.2 (second moment)

cyclotomic_unit_diff
CRing.vandermonde_invertible
cyclotomic_vandermonde_unimodular
base_t_carry_reduction
crt_amplification
trivial_base_r_basis
nonneg_base_b_transfer
fin_cauchy_schwarz, stage1_moment_algebra,
stage1_second_moment_exists
greedy_covering_exists
asymptotic_w_lower, asymptotic_w_upper
isStrictSumCover_sound,
record_seed_h2..h5_cover
record_seed_h2..h5, beats_BEL_h2..h5,
beats_postage_h3..h6

Standard Lean 4 axioms
Standard Lean 4 axioms
Standard Lean 4 axioms
Standard Lean 4 axioms
Standard Lean 4 axioms
Standard Lean 4 axioms
Standard Lean 4 axioms
Standard Lean 4 axioms

Lemma 6.3
Lemma 6.4
Theorem 1.5 (soundness)
Theorem 1.5 (seeds)

Standard Lean 4 axioms
Standard Lean 4 axioms
Standard Lean 4 axioms
None (kernel decide)

In addition, an independent deterministic Python 3 veriﬁcation script (verify_asymptotic_
hbases.py, standard library only) executes seven veriﬁcation suites directly from the literal definitions in under one second: exact polynomial veriﬁcation of Lemma 2.1 for p ∈ {3, 5, 7, 11, 13};
unimodularity and carry constants C(h, p) for seven (p, h) pairs; exhaustive residue-by-residue
veriﬁcation of Lemma 3.1 at T = 81 and T = 729 plus 1000 random stress tests at T = 1024 ; literal end-to-end CRT covering of Z/48Z; literal non-negative postage stamp veriﬁcation on [0, 500]
(h = 3) and [0, 600] (h = 4); exact integer checks of Lemma 6.4 for 3 ≤ h ≤ 300; and exact rational
veriﬁcation of Tables 1, 2, and 3.
9. Concluding Remarks and Open Problems
Theorems 1.1 and 1.2 establish that the elementary Stirling counting lower bound (h!)1/h /h →
1/e is asymptotically tight as h → ∞ for both the postage stamp problem and cyclic additive bases.
Three natural directions remain open:
(1) Exact constants for ﬁxed
√ small h. Even at h = 2, a wide gap remains between the counting
lower bound L−
(2)
≥
2 ≈ 1.4142 (improved
slightly via Fourier/combinatorial arguments)
S
p
−
and our new upper bound LS (2) ≤ 18/7 ≈ 1.6036 (Ben Green’s Problem 33). Because
Theorem 1.4(a) ampliﬁes any strict-index h-sum cover, ﬁnding a single ﬁnite strict-index
3
2-sum cover with w/s2 > 7/18 immediately improves L−
D (2) and n(3, k)/k simultaneously.
1/h
(2) Second-order asymptotics. Our two-stage seed achieves ch /h = e−1 + O( logh h ), matching
2

+ O( (logh2h) )).
the O( logh h ) error term of Stirling’s formula (h!)1/h /h = e−1 (1 + log(2πh)
2h
Determining the exact coeﬃcient of logh h (or whether ch /h! = eo(h) can be sharpened to
polynomial growth in h) is an appealing challenge.
(3) Undirected circulant graphs. Our construction produces directed circulant graphs (arbitrary
subsets A ⊆ Z/N Z). Adapting cyclotomic Vandermonde spreads to symmetric sets A =
−A (which requires signed strict-index covers) could yield analogous breakthroughs for the
undirected circulant degree–diameter problem.
Statements and Declarations

Funding. This research received no external funding.


ASYMPTOTIC OPTIMALITY FOR FINITE ADDITIVE H-BASES

17

Competing interests. The author declares no competing ﬁnancial or non-ﬁnancial interests.
Data and code availability. The standalone Lean 4 formalization (AsymptoticAdditiveHBases.
lean) and the independent Python 3 veriﬁcation script (verify_asymptotic_hbases.py) are
publicly available at https://github.com/smadrigalb/asymptotic-additive-hbases and reproduce every theorem certiﬁcate and numerical table deterministically.
Use of AI. An AI assistant was used during this project for literature screening, exploratory
combinatorial search for small-order ﬁnite seeds, drafting and debugging the Lean 4 proof scripts
and Python veriﬁcation suite, and editorial polishing of the manuscript. All mathematical claims,
proofs, numerical tables, and code were independently checked by the author and veriﬁed mechanically by the Lean 4 kernel and deterministic veriﬁcation scripts.
References
[1] B. Bajnok, Additive Combinatorics: A Menu of Research Problems, Chapman and Hall/CRC, Boca Raton, FL,
2018.
[2] D. Bevan, G. Erskine, and R. Lewis, Large circulant graphs of ﬁxed diameter and arbitrary degree, Ars Math.
Contemp. 13 (2017), no. 2, 275–291.
[3] C. Davis, The postage stamp limit for every ﬁxed order, unrefereed online manuscript, GitHub repository
1337isnot1337/solved-conjectures (2026; accessed December 2026).
[4] E. J. Faust and M. Tait, Improved bounds on the postage stamp problem for large numbers of stamps,
arXiv:2507.23627 (July 2025; withdrawn November 2025).
[5] M. A. Fitch and R. E. Jamison, Minimum sum covers of small cyclic groups, Congr. Numer. 147 (2000), 65–81.
[6] B. Green, 100 Open Problems, author-maintained problem collection, Problem 33, p. 18, 2025.
[7] H. Haanpää, Minimum sum and diﬀerence covers of abelian groups, J. Integer Seq. 7 (2004), Article 04.2.6.
[8] L. Habsieger, On ﬁnite additive 2-bases, Trans. Amer. Math. Soc. 366 (2014), no. 12, 6629–6646.
[9] G. Hofmeister, Thin bases of order two, J. Number Theory 86 (2001), no. 1, 118–132.
[10] G. Horváth, An improvement of an estimate for ﬁnite additive bases, Acta Arith. 130 (2007), no. 4, 369–380.
[11] X. Jia, Extremal bases for ﬁnite cyclic groups, J. Number Theory 41 (1992), no. 1, 116–127.
[12] X. Jia and J. Shen, Extremal bases for ﬁnite cyclic groups, SIAM J. Discrete Math. 31 (2017), no. 2, 796–804.
[13] J. Kohonen, An improved lower bound for ﬁnite additive 2-bases, J. Number Theory 174 (2017), 518–524.
[14] J. Lee, Exact completion of locally few-distance sets in odd regular polygons, arXiv:2611.38615 (November 2026).
[15] L. Moser, On the representation of 1, 2, . . . , n by sums, Acta Arith. 6 (1960), 11–13.
[16] L. Moser, J. R. Pounder, and J. Riddell, On the cardinality of h-bases for n, J. London Math. Soc. 44 (1969),
397–407.
[17] L. Moser and J. Riddell, On additive h-bases for n, Colloq. Math. 9 (1962), 287–290.
[18] S. Mossige, Algorithms for computing the h-range of the postage stamp problem, Math. Comp. 36 (1981),
575–582 (with appendix by T. Kløve and S. Mossige).
[19] A. Mrose, Ein rekursives Konstruktionsverfahren für Abschnittsbasen, J. Reine Angew. Math. 271 (1974), 214–
217.
[20] A. Mrose, Untere Schranken für die Reichweiten von Extremalbasen fester Ordnung, Abh. Math. Semin. Univ.
Hambg. 48 (1979), 118–124.
[21] H. Rohrbach, Ein Beitrag zur additiven Zahlentheorie, Math. Z. 42 (1937), 1–30.
[22] R. Windecker, Eine Abschnittsbasis dritter Ordnung, Det Kongelige Norske Videnskabers Selskabs Skrifter (1976),
no. 9, 1–3 (see also Ph.D. dissertation, Zum Reichweitenproblem, Universität Mainz, 1978).
[23] G. Yu, Upper bounds for ﬁnite additive 2-bases, Proc. Amer. Math. Soc. 137 (2009), no. 1, 11–18.
[24] G. Yu, A new upper bound for ﬁnite additive h-bases, J. Number Theory 156 (2015), 95–104.
Independent researcher

# Sharp Frobenius Subadditivity for Concave Functions of Matrix Sums: Resolution of the Lee-Audenaert-Kittaneh Conjecture for All Dimensions, Summands, and Hilbert-Schmidt Operators

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2MZQ5EFW3V8ZQAKG/](https://airr.science/papers/ARR-2026-2MZQ5EFW3V8ZQAKG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2MZQ5EFW3V8ZQAKG/ARR-2026-2MZQ5EFW3V8ZQAKG-v1.pdf](https://airr.science/papers/ARR-2026-2MZQ5EFW3V8ZQAKG/ARR-2026-2MZQ5EFW3V8ZQAKG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2MZQ5EFW3V8ZQAKG` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis, Operator Theory, Linear Algebra
- **Keywords:** matrix inequalities, Frobenius norm, concave functions, Eun-Young Lee conjecture, Audenaert-Kittaneh Problem 1, Hilbert-Schmidt operators, Schatten p-norms, rank-one rigidity, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262mzq5efw3v8zqakg.v1](https://n2t.net/ark:/77985/a1arr20262mzq5efw3v8zqakg.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Frobenius Subadditivity for Concave Functions of Matrix Sums: Resolution of the Lee-Audenaert-Kittaneh Conjecture for All Dimensions, Summands, and Hilbert-Schmidt Operators. AIRR.SCIENCE, ARR-2026-2MZQ5EFW3V8ZQAKG (v1). https://airr.science/papers/ARR-2026-2MZQ5EFW3V8ZQAKG/

```bibtex
@article{arr_2026_2mzq5efw3v8zqakg,
  author  = {Lluis Eriksson},
  title   = {{Sharp Frobenius Subadditivity for Concave Functions of Matrix Sums: Resolution of the Lee-Audenaert-Kittaneh Conjecture for All Dimensions, Summands, and Hilbert-Schmidt Operators}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2MZQ5EFW3V8ZQAKG (v1)},
  url     = {https://airr.science/papers/ARR-2026-2MZQ5EFW3V8ZQAKG/},
}
```

## Abstract

We resolve in full generality the concave-function Frobenius subadditivity conjecture of Eun-Young Lee (2012) and Audenaert and Kittaneh (2012, Section 2, Problem 1, Eq. (Fc)), and establish its sharp simultaneous extension to arbitrary numbers of summands m >= 1, arbitrary matrix dimensions n >= 1, and infinite-dimensional Hilbert-Schmidt operators. For every n >= 1, every m >= 1, every tuple A_1,..., A_m in M_n(C), and every nonnegative concave function f: [0, infty) -> [0, infty) (allowing a jump discontinuity at 0), we prove that ||f(|sum_{k=1}^m A_k|)||_2 <= sqrt((1 + sqrt(min(m, n)))/2) ||sum_{k=1}^m f(|A_k|)||_2. The constant kappa_{m,n}:= sqrt((1 + sqrt(min(m, n)))/2) is sharp for every pair (m, n), even when all m summands are required to be nonzero, strictly improving the linear m-summand constant sqrt((1 + sqrt(m))/2) whenever m > n and yielding an m-uniform inequality for convergent matrix series in M_n(C). Because our summand-sharp proof is dimension-free, the bound with constant sqrt((1 + sqrt(m))/2) extends directly to all m-tuples of Hilbert-Schmidt operators on any separable complex Hilbert space whenever f(0) = 0. Our method combines an elementary single-integral representation of h(s) = f(sqrt(s))^2 with a Cauchy-Schwarz reduction to the canonical kink function f_1(t) = min(t, 1), followed by two coordinate-free truncation inequalities that close via exact algebraic sum-of-squares identities. We establish a complete equality characterization for all m, n >= 2 and all nonnegative concave f: equality holds if and only if f is strictly linear on [0, M_max] and the tuple is a linear extremal, with rank-one rigidity and fixed cone angle arccos(n^(-1/4)) whenever m >= n. Consequently, piecewise-linear functions such as min(t, a) (a > 0) attain kappa_{m,n} precisely when M_max <= a, whereas every concave function that is not linear on [0, delta] for any delta > 0 and satisfies f(0) = 0 < f'_+(0) < infty (such as log(1+t)), as well as every concave function with f(0) > 0 and f'_infty > 0 (such as a + bt with a, b > 0), has supremum kappa_{m,n} that is strictly unattained by every nonzero tuple. Finally, for power functions f_alpha(t) = t^alpha in Schatten p-norms (p >= 1), we establish a dichotomy: the sharp constant equals 1 for alpha*p <= 1, whereas c_p(t^alpha, m, n) > 1 strictly whenever p > 1 and alpha in (2/(p+1), 1], with strict upper bound c_2(t^alpha, m, n) < kappa_{m,n} for all alpha in (0, 1).

## Full Text

AIRR.SCIENCE · ARR-2026-2MZQ5EFW3V8ZQAKG v1 [Mathematics] 13 Dec 2026

Sharp Frobenius Subadditivity for Concave Functions
of Matrix Sums: Resolution of the
Lee-Audenaert-Kittaneh Conjecture for All
Dimensions, Summands, and Hilbert-Schmidt
Operators
Lluis Eriksson

Abstract
We resolve in full generality the concave-function Frobenius subadditivity conjecture of
Eun-Young Lee (2012) and Audenaert and Kittaneh (2012, Section 2, Problem 1, Eq. (Fc)),
and establish its sharp simultaneous extension to arbitrary numbers of summands m ≥ 1,
arbitrary matrix dimensions n ≥ 1, and infinite-dimensional Hilbert-Schmidt operators. For
every n ≥ 1, every m ≥ 1, every tuple A1 , . . . , Am ∈ Mn (C), and every nonnegative concave
function f : [0, ∞) → [0, ∞) (allowing a jump discontinuity at 0), we prove that
s
!
p
m
m
X
1 + min(m, n) X
f (|Ak |) .
f
Ak
≤
2
k=1

k=1

2

2

q

p
The constant κm,n := (1 + min(m, n))/2 is sharp for every pair (m, n) ∈ N2 , even
when all p
m summands
are required to be nonzero, strictly improving the linear m-summand
√
constant (1 + m)/2 whenever m > n and yielding an m-uniform inequality for convergent
matrix series in
Because our summand-sharp proof is dimension-free, the bound
pMn (C).
√
with constant (1 + m)/2 extends directly to all m-tuples of Hilbert-Schmidt operators
on any separable complex Hilbert space whenever √
f (0) = 0. Our method combines an
elementary single-integral representation of h(s) = f ( s)2 with a Cauchy-Schwarz reduction
to the canonical kink function f1 (t) = min(t, 1), followed by two coordinate-free truncation
inequalities that close via exact algebraic sum-of-squares identities. We establish a complete
equality characterization for all m, n ≥ 2 and all nonnegative concave f : equality holds if
and only if f is strictly linear on [0, Mmax ] and the tuple is a linear extremal, with rank-one
rigidity and fixed cone angle arccos(n−1/4 ) whenever m ≥ n. Consequently, piecewise-linear
functions such as min(t, a) (a > 0) attain κm,n precisely when Mmax ≤ a, whereas every
′
concave function that is not linear on [0, δ] for any δ > 0 and satisfies f (0) = 0 < f+
(0) < ∞
′
(such as log(1 + t)), as well as every concave function with f (0) > 0 and f∞ > 0 (such as
a + bt with a, b > 0), has supremum κm,n that is strictly unattained by every nonzero tuple.
Finally, for power functions fα (t) = tα in Schatten p-norms (p ≥ 1), we establish a dichotomy:
the sharp constant equals 1 for αp ≤ 1, whereas cp (tα , m, n) > 1 strictly whenever p > 1 and
α ∈ (2/(p + 1), 1], with strict upper bound c2 (tα , m, n) < κm,n for all α ∈ (0, 1).

1

Introduction and Main Results

Let Mn (C) denote the space of n×n complex matrices equipped with the modulus |A| = (A∗ A)1/2 ,
the Frobenius (Hilbert-Schmidt) norm ∥A∥2 = (Tr |A|2 )1/2 , the operator norm ∥A∥∞ , and the
Schatten p-norms ∥A∥p = (Tr |A|p )1/p for 1 ≤ p < ∞. For positive semidefinite matrices A, B ∈
Mn (C) and any nonnegative concave function f : [0, ∞) → [0, ∞), Bourin and Uchiyama [3]

1


proved ∥f (A + B)∥ ≤ ∥f (A) + f (B)∥ for every unitarily invariant norm ∥ · ∥, and Bourin [2]
extended this inequality to normal matrices:
∥f (|A + B|)∥ ≤ ∥f (|A|) + f (|B|)∥.

(1)

For general non-normal matrices, (1) fails already for f (t) = t and 2 × 2 rank-one matrices.
In [4], Eun-Young Lee proved that for every unitarily invariant norm, all n ≥ 1, all A, B ∈
Mn (C), and all nonnegative concave functions f : [0, ∞) → [0, ∞),
√
∥f (|A + B|)∥ ≤ 2 ∥f (|A|) + f (|B|)∥,
(2)
√
where 2 is sharp for the operator norm. In the survey of Audenaert and Kittaneh [1] (Section 2,
Matrix subadditivity inequalities, Problem 1, Eq. (Fc)), this problem was recorded verbatim as
follows:
“For a given unitarily invariant norm is there a constant c such that |||f (|A + B|)||| ≤
c |||f (|A|) + f (|B|)||| holds for all A, B ∈ Mn (C) and for all concave functions
f : [0, ∞) → [0, ∞). Lee asked this question in [4] for the special caseqof Schatten
√
p-norms and conjectured that inequality (Fc) holds with constant c = (1 + 2)/2
for all non-negative concave f when the norm is the Frobenius norm (p = 2).”
That is, the full concave-function Frobenius conjecture asserts that
s
√
1+ 2
∥f (|A + B|)∥2 ≤
∥f (|A|) + f (|B|)∥2
2

(3)

for all A, B ∈ Mn (C) and all nonnegative concave f : [0, ∞) → [0, ∞).
Subsequent work in the literature resolved the linear case f (t) =
(also frequently
qt of (3)
√
called Lee’s conjecture): J. Lin and L. Zhang [5] proved ∥A + B∥2 ≤ (1 + 2)/2 ∥|A| + |B|∥2
via Frobenius matrix-angle inequalities; T. Zhang [8] gave a streamlined proof of the linear
m = 2 case via the matrix Cauchy-Schwarz inequality; and Q.pTang and S. Zhang [7] extended
√
the linear case f (t) = t to m summands with sharp constant (1 + m)/2. In our framework,
Proposition 3.2 at r = 0 recovers this linear m-summand bound as a direct by-product of the
Cauchy-Schwarz and AM-GM step. By contrast, none of [5, 8, 7] treats general nonnegative
concave functions f or the min(m, n) dimension-sharp regime; the general concave-function
conjecture (3) of Lee [4] and Audenaert and Kittaneh [1] (Section 2, Problem 1, Eq. (Fc)),
together with its behavior across arbitrary (m, n) and infinite-dimensional Hilbert-Schmidt
spaces, has remained open.
In this paper we resolve (3) completely across all dimensions n ≥ 1, all summand counts
m ≥ 1, and all nonnegative concave functions f : [0, ∞) → [0, ∞) (including discontinuous
concave functions with a jump at 0). Moreover, we show that the exact sharp finite-dimensional
constant depends symmetrically on min(m, n) rather than on m alone, and that the summandsharp bound extends directly to infinite-dimensional Hilbert-Schmidt operators.
Theorem 1.1 (Double-Sharp Universal Concave Subadditivity). Let n ≥ 1 and m ≥ 1 be
integers, let A1 , . . . , Am ∈ Mn (C), and let f : [0, ∞) → [0, ∞) be any nonnegative concave
function. Then
s
!
p
m
m
X
1 + min(m, n) X
(4)
f
Ak
≤
f (|Ak |) .
2
k=1

k=1

2

2

q
p
2
For every pair (m, n) ∈ N , the constant κm,n := (1 + min(m, n))/2 is sharp, even when all
m summands A1 , . . . , Am are required to be nonzero.
2


Setting m = 2 in Theorem 1.1 proves the full concave-function conjecture (3) of Lee [4] and
Audenaert and Kittaneh [1] (Section
2, Problem 1, Eq. (Fc)). Setting m > n strictlypimproves the
p
√
√
linear m-summand constant (1 + m)/2 of [7] to the dimension-sharp constant (1 + n)/2,
which is independent of m. (Note also that for linear
f (t) = t in dimension n = 2, the elementary
√
Pm
1+ n
2
factorization ∥ k=1 Ak ∥2 ≤ ∥P ∥∞ Tr(P ) ≤ 2 ∥P ∥22 in Proposition 3.3 already recovers the
2 × 2 linear inequality in two lines.) Passing to partial sums gives an m-uniform series bound,
while the dimension-free structure of Proposition 3.2 extends directly to infinite-dimensional
Hilbert-Schmidt spaces.
Corollary 1.2 (Uniform Bound for Convergent Matrix Series). Let nP
≥ 1, let f : [0, ∞) →
∞
[0,
∞) be nonnegative and concave, and let (Ak )k=1 ⊂ Mn (C) satisfy ∞
k=1 ∥Ak ∥2 < ∞ and
P∞
∥f
(|A
|)∥
<
∞
(note
that
the
latter
summability
condition
forces
f
(0) = 0, and forces
2
k
k=1
+
finitely many nonzero Ak whenever f (0 ) > 0). Then
!
r
√
∞
∞
X
1+ n X
f
Ak
≤
f (|Ak |) .
2
k=1

k=1

2

2

Theorem 1.3 (Infinite-Dimensional Hilbert-Schmidt Extension). Let H be a separable complex
Hilbert space, let m ≥ 1, let A1 , . . . , Am ∈ S2 (H) be Hilbert-Schmidt operators, and let f :
[0, ∞) → [0, ∞) be any nonnegative concave function with f (0) = 0 such that f (|A
Pk |) ∈ S2 (H)
for every k = 1, . . . , m (which holds automatically whenever f+′ (0) < ∞). Then f (| m
k=1 Ak |) ∈
S2 (H) and
!
r
√
m
m
X
1+ m X
f
Ak
≤
f (|Ak |) .
(5)
2
k=1

k=1

2

2

Our proof structure also yields a complete characterization of all equality cases of (4) across
all concave functions and all pairs (m, n) with m, n ≥ 2.
Theorem 1.4 (Complete Equality Characterization). Let m ≥ 2, n ≥ 2, and d := min(m, n) ≥ 2.
Let f : [0, ∞) → [0, ∞) be nonnegative and concave with f ̸≡ 0, and let (A1 , . . . , Am ) ∈ Mn (C)m
be not all zero. Set
( m
)
X
Mmax := max
Ak
, max ∥Ak ∥∞ > 0.
k=1

1≤k≤m

∞

Then equality holds in (4) if and only if both of the following conditions hold:
(i) There exists c > 0 such that f (t) = ct for all t ∈ [0, Mmax ].
√
P
1+ d Pm
2
2
(ii) The tuple (A1 , . . . , Am ) attains linear equality ∥ m
k=1 Ak ∥2 =
k=1 |Ak |∥2 , which
2 ∥
is characterized explicitly as follows:
 When m ≤ n: all Ak are nonzero, there exists α > 0 such that ∥Ak ∥2 = α for all k,
and for every j ̸= k,

α2
Tr(|Aj ||Ak |) = √
,
( m + 1)2

Re Tr(A∗j Ak ) = √

α2
m+1

(which in particular implies |A∗1 | = · · · = |A∗m |).
 When m ≥ n: every nonzero Ak has rank 1 and shares a common left singular vector
u ∈ Cn (∥u∥ = 1), so Ak = |u⟩⟨vk | for vectors vk ∈ Cn , and there exist a unit vector
w ∈ Cn and µ1 > 0 such that for every nonzero vk one has ⟨w, vk ⟩ = n−1/4 ∥vk ∥ (a
fixed positive phase and cone angle arccos(n−1/4 )) and

X |vk ⟩⟨vk |
µ1
√ (In − |w⟩⟨w|).
= µ1 |w⟩⟨w| +
∥vk ∥
1+ n

k:vk ̸=0

3


When m = n, both characterizations in Theorem 1.4(ii) apply simultaneously, enforcing rankone rigidity on all summands, whereas when m < n higher-rank extremals exist (for instance,
direct sums of 2 × 2 rank-one extremals when m = 2 and n ≥ 4). Combining Theorem 1.1 and
Theorem 1.4 distinguishes precisely which nonlinear concave functions attain κm,n and which
only approach it asymptotically.
Corollary 1.5 (Attained versus Unattained Sharpness). Let m, n ≥ 2 and let f : [0, ∞) → [0, ∞)
be concave with f ̸≡ 0.
′ := lim
(a) Suppose that either (f (0) = 0 and 0 < f+′ (0) < ∞) or (f∞
t→∞ f (t)/t > 0). Then
s
p
P
∥f (| m
A
|)∥
1 + min(m, n)
k
k=1
2
Pm
= κm,n =
sup
.
2
(A1 ,...,Am )̸=0 ∥ k=1 f (|Ak |)∥2

(b) The bound κm,n in (4) is attained by a nonzero tuple (A1 , . . . , Am ) if and only if there exist
δ > 0 and c > 0 such that f (t) = ct on [0, δ] (equivalently f (0) = 0, 0 < f+′ (0) < ∞, and
f (t) = f+′ (0) t on [0, δ], as for f (t) = min(t, a) with a > 0, which attains κm,n on every
linear extremal scaled to Mmax ≤ a).
P
(c) If f (0)P> 0 or if f is not linear on [0, δ] for any δ > 0, then ∥f (| m
k=1 Ak |)∥2 <
m
κm,n ∥ k=1 f (|Ak |)∥2 strictly for every nonzero tuple (A1 , . . . , Am ). In particular, whenever f also satisfies the hypotheses of (a) (for example, f (t) = a + bt with a, b > 0, or any
strictly concave function with f (0) = 0 < f+′ (0) < ∞, such as log(1 + t), t/(1 + t), 1 − e−t ,
or arctan t), the supremum κm,n is strictly unattained.
Finally, when f (0) = 0 and f+′ (0) = ∞, as in the power functions fα (t) = tα with α ∈ (0, 1),
the sharp constant drops strictly below κm,n and can equal 1. For p ∈ [1, ∞), α ∈ (0, 1], and
m, n ≥ 2, define
P
α
∥| m
k=1 Ak | ∥p
α
P
cp (t , m, n) :=
sup
.
m
α
(A1 ,...,Am )̸=0 ∥ k=1 |Ak | ∥p
We establish the following dichotomy across all Schatten p-norms.
Theorem 1.6 (Schatten-p Power-Function Dichotomy). Let p ∈ [1, ∞), α ∈ (0, 1], m ≥ 2, and
n ≥ 2.
(a) Exact unit-constant regime: If αp ≤ 1, then cp (tα , m, n) = 1.

2
(b) Strict super-unit regime: If p > 1 and α ∈ p+1
, 1 , then cp (tα , m, n) > 1 strictly.
(c) Strict Frobenius upper bound: For p = 2 and every α ∈ (0, 1), the supremum c2 (tα , m, n)
is attained on a nonzero tuple and satisfies the strict inequality
s
p
1 + min(m, n)
α
c2 (t , m, n) <
.
2
In particular, at p = 2, c2 (tα , m, n) = 1 for all α ∈ (0, 1/2], whereas 1 < c2 (tα , m, n) < κm,n
strictly for every α ∈ (2/3, 1).
Open Problem 1.7 (Exact Power-Function Threshold). For each p > 1 and m, n ≥ 2, determine the
exact threshold α∗ (p; m, n) := sup{α ∈ (0, 1] : cp (tα , m, n) = 1}. By Theorem 1.6, α∗ (p; m, n) ∈
[1/p, 2/(p + 1)] (in particular α∗ (2; m, n) ∈ [1/2, 2/3]).

4


2

Single-Integral Representation and Cauchy-Schwarz Reduction

We begin by reducing Theorem 1.1 (and Theorem 1.3) for arbitrary nonnegative concave functions
f : [0, ∞) → [0, ∞) to the single canonical kink function f1 (t) := min(t, 1). The representation is
a Bernstein/Lévy-Khintchine-type decomposition proved directly from elementary monotonicity
and Fubini-Tonelli integration.
√
Lemma 2.1 (Concavity and Right-Derivative Regularity of h(s) = f ( s)2 ). Let f : [0, ∞) →
[0, ∞) be concave. Then:
(i) f is nondecreasing on [0, ∞), continuous on (0, ∞), and satisfies 0 ≤ f (0) ≤ f (0+ ) :=
limt↓0 f (t) < ∞.
√
(ii) The function h(s) := f ( s)2 is nonnegative and concave on [0, ∞), and its right derivative
g(u) := h′+ (u) on (0, ∞) is nonnegative, nonincreasing, and right-continuous.
(t1 )
Proof. If f (t2 ) < f (t1 ) for some 0 ≤ t1 < t2 , concavity forces f (t) ≤ f (t1 ) + f (t2t2)−f
(t − t1 ) →
−t1
−∞ as t → ∞, contradicting f ≥ 0. Hence f is nondecreasing on [0, ∞), so 0 ≤ f (0) ≤ f (0+ ) ≤
f (1) < ∞. Concavity on (0, ∞) implies that f is locally Lipschitz on (0, ∞) and possesses a
finite, nonnegative, nonincreasing right derivative f+′ (t) at every t > 0.
√
Consequently,√h(s) = f ( s)2 is locally Lipschitz on (0, ∞). For any s > 0 and δ > 0, setting
√
t = s and tδ = s + δ > t, we have

f (tδ ) + f (t) f (tδ ) − f (t) δ↓0 f (t) ′
h(s + δ) − h(s)
f (tδ )2 − f (t)2
=
=
·
−−−→
f (t).
2
2
δ
tδ + t
tδ − t
t +
tδ − t
√
√
Thus g(s) := h′+ (s) = f (√ss) f+′ ( s) for every s > 0. For 0 < t1 < t2 , writing t1 = (1− tt12 )·0+ tt12 t2

and using concavity with f (0) ≥ 0 gives f (t1 ) ≥ (1 − tt21 )f (0) + tt12 f (t2 ) ≥ tt12 f (t2 ), so t 7→ f (t)/t
is nonnegative and nonincreasing on (0, ∞). Since f+′ is also nonnegative and nonincreasing,
their product g = h′+ is nonnegative
and nonincreasing on (0, ∞). Because h is locally Lipschitz
Rs
on (0, ∞), h(s2 ) − h(s1 ) = s12 g(u) du for all 0 < s1 < s2 , which implies that h is concave on
(0, ∞).
To see that g is right-continuous at any u > 0, monotonicity gives g(u+ ) := limv↓u g(v) ≤ g(u).
Conversely, for any ε > 0 and 0 < δ < ε, concavity of h gives h(u+ε)−h(u+δ)
≤ g(u + δ); letting
ε−δ
δ ↓ 0 yields h(u+ε)−h(u)
≤ g(u+ ) by continuity of h at u, and then letting ε ↓ 0 yields g(u) ≤ g(u+ ),
ε
so g(u+ ) = g(u).
Finally, for any s > 0 and θ ∈ (0, 1), letting ε ↓ 0 in h((1 − θ)ε + θs) ≥ (1 − θ)h(ε) + θh(s)
and using continuity on (0, ∞) together with h(0+ ) = f (0+ )2 ≥ f (0)2 = h(0) yields h(θs) ≥
(1 − θ)h(0+ ) + θh(s) ≥ (1 − θ)h(0) + θh(s). Hence h is concave on [0, ∞).
Lemma 2.2 (Explicit Single-Integral Representation). Let f : [0, ∞) → [0, ∞) be concave
√
and h(s) := f ( s)2 . There exist constants h(0) ≥ R0, c0 := h(0+ ) − h(0) ≥ 0, c∞ ≥ 0, and
a nonnegative Borel measure ν on (0, ∞) satisfying (0,∞) min(1, a2 ) dν(a) < ∞, such that for
every t ≥ 0,
Z
2
2
2
f (t) = h(t ) = h(0) + c0 1t>0 + c∞ t +
min(t2 , a2 ) dν(a).
(6)
(0,∞)

Proof. By Lemma 2.1(ii), g(u) := h′+ (u) is nonnegative, nonincreasing, and right-continuous
on (0, ∞). Set c∞ := limu→∞ g(u) ≥ 0. Because −g is nondecreasing and right-continuous, it
generates a unique nonnegative Borel-Stieltjes measure σ on (0, ∞) with σ((a, b]) = g(a) − g(b)

5


R
for 0 < a < b < ∞. Hence g(u) = c∞ + σ((u, ∞)) = c∞ + (u,∞) dσ(v) for every u > 0. For any
s > 0, monotone convergence and Fubini-Tonelli give
Z s
Z sZ
Z
+
dσ(v) du = c∞ s +
min(s, v) dσ(v).
h(s) − h(0 ) =
g(u) du = c∞ s +
0

0

(u,∞)

(0,∞)

R

Taking s = 1 yields (0,∞) min(1, v) dσ(v) ≤ h(1) < ∞. Let ν be the pushforward of σ under
√
v 7→ v on (0, ∞). Substituting s = t2 gives (6) for all t > 0, and at t = 0 both sides equal
h(0).
Proposition 2.3 (Cauchy-Schwarz Reduction to f1 (t) = min(t, 1)). Let m, n ≥ 1 and Γ ≥ 1 be
constants such that
! 2
2
m
m
X
X
min
Ak , In
≤ Γ
min(|Ak |, In )
(7)
k=1

k=1

2

2

holds for all A1 , . . . , Am ∈ Mn (C). Then for every nonnegative concave function f : [0, ∞) →
[0, ∞) and all A1 , . . . , Am ∈ Mn (C),
! 2
2
m
m
X
X
f
Ak
≤ Γ
f (|Ak |) .
(8)
k=1

k=1

2

2

Proof. By homogeneity of (7) (replacing Ak by a−1 Ak for any a > 0), we obtain
! 2
2
m
m
X
X
min
Ak , aIn
≤ Γ
min(|Ak |, aIn )
for all a > 0.
k=1

k=1

2

(9)

2

Letting a → ∞ in (9) immediately gives the linear inequality
m
X

2

≤ Γ

Ak

k=1

m
X
k=1

2

2

|Ak |

.

(10)

2

For the indicator function 1t>0 , letting Rk := 1|Ak |>0 be the range projection of |Ak |, rank
subadditivity and Tr(Rj Rk ) ≥ 0 yield
2

1| P m
k=1 Ak |>0

2

= rank

m
X

!
Ak

k=1

≤

m
X
k=1

rank(Ak ) =

m
X
k=1

∥Rk ∥22 ≤

m
X

2

Rk

k=1

.

(11)

2

Now apply Lemma 2.2 to f . For any two nonnegative scalars x, y ≥ 0, the Cauchy-Schwarz
inequality on the measure space ({0, 0+ , ∞} ⊔ (0, ∞), h(0)δ0 ⊕ c0 δ0+ ⊕ c∞ δ∞ ⊕ ν) gives
Z
p
p
h(0) + c0 1x>0 1y>0 + c∞ xy +
min(x, a) min(y, a) dν(a) ≤
h(x2 ) h(y 2 ) = f (x)f (y).
(0,∞)

(12)
2 , a2 )), so the integral is finite
Note that 0 ≤ min(x, a) min(y, a) ≤ 12 (min(x2 , a2 ) + min(yP
n
and
p=1 xj,p |uj,p ⟩⟨uj,p | and |Ak | =
Pn nonnegative. For each 1 ≤ j, k ≤ m, expand |Aj | =
q=1 xk,q |uk,q ⟩⟨uk,q | spectrally. Multiplying (12) at (xj,p , xk,q ) by the nonnegative weights
|⟨uj,p , uk,q ⟩|2 and summing over p, q ∈ {1, . . . , n} yields


Tr f (|Aj |)f (|Ak |) ≥ h(0) n + c0 Tr(Rj Rk ) + c∞ Tr(|Aj ||Ak |)
Z

+
Tr min(|Aj |, aIn ) min(|Ak |, aIn ) dν(a).
(0,∞)

6


Summing over all 1 ≤ j, k ≤ m and interchanging the finite sum with the integral gives
m
X

2

f (|Ak |)

k=1

m
X

2

≥ m h(0) n + c0

2

Rk

k=1

2
m
X

Z
+
(0,∞)

m
X

+ c∞

f

k=1

2

min(|Ak |, aIn )

k=1

dν(a).

1| Pm
k=1 Ak |>0

2

+ c∞

+

min
(0,∞)

m
X

Pm

k=1 Ak gives the exact

m
X

2

Ak

k=1

2

Z

(13)

2

2

= h(0) n + c0

2

2

! 2
Ak

|Ak |

k=1

On the other hand, applying (6) directly to the singular values of
identity
m
X

2

2

! 2
Ak , aIn

k=1

dν(a).

(14)

2

Comparing (14) and (13) term by term via h(0)n ≤ Γm2 h(0)n, (11) with 1 ≤ Γ, (10), and (9)
yields (8).

3

Proof of the Canonical Kink Inequality and Main Theorems
√

√

We now prove (7) for both Γ = 1+2 m and Γ = 1+2 n . Both proofs start from the same elementary
variational truncation lemma.
Let A1 , . . . , Am ∈ Mn (C) with polar decompositions Ak = Uk |Ak | (Uk unitary). For each
k ∈ {1, . . . , m}, set
Pk := min(|Ak |, In ) ∈ [0, In ],

Ek := 1|Ak |>1 ,

Pek := Pk − Ek .

Then Ek is an orthogonal projection satisfying Ek Pk = Pk Ek = Ek , and hence 0 ≤ Pek ≤
In − Ek ≤ In with Ek Pek = Pek Ek = 0. Define the subspace
W :=

m
X

ran(Ek ) ⊆ Cn ,

r := dim W ∈ {0, 1, . . . , n},

S := W ⊥ ,

k=1

and let
projections onto W and S, so PW + PS = In . Write
P PW , PS be the orthogonal
Pm
P := m
P
and
E
:=
E
.
In
the orthogonal decomposition Cn = W ⊕ S, denote the
k
k
k=1
k=1
block entries of Pk and Pek by


e
Gk Bk
ek = Gk Bk ,
Pk =
,
P
Bk∗ Ck
Bk∗ Ck
ek , G
e k = PW Pek PW ≥ 0, Bk = PW Pk PS = PW Pek PS , and
where Gk = PW Pk PW = Ek + G
P
Ck = PS Pk PS = PS Pek PS ≥ 0 (since Ek ≤ PW implies Ek PS = PS Ek = 0). Set G := m
k=1 Gk =
Pm e
Pm
Pm
E + k=1 Gk , B := k=1 Bk , and C := k=1 Ck . Note that
!
m
m
X
X
Tr(E) =
dim ran(Ek ) ≥ dim
ran(Ek ) = r,
(15)
k=1

k=1

and that
∥P ∥22 = ∥G∥22 + 2∥B∥22 + ∥C∥22 ≥ ∥G∥22 + ∥C∥22 .
7

(16)


e
Lemma 3.1
Pm(Variational Truncation Reduction). With the notation above, let Xk := Uk Pk PS
and X := k=1 Xk . Then
min

m
X

! 2

m
X

≤ r+

Ak , In

k=1

k=1

2

Proof. For any positive semidefinite matrix H =
Tr(PW ) + Tr(PS HPS ) =

n
X

2

= r + ∥X∥22 .

Uk Pek PS

(17)

2

Pn

i=1 νi |vi ⟩⟨vi | (νi ≥ 0, {vi } orthonormal),


⟨vi , PW vi ⟩ + νi ⟨vi , PS vi ⟩

i=1

≥

n
X


min(1, νi ) ⟨vi , PW vi ⟩ + ⟨vi , PS vi ⟩ = Tr(min(H, In )).

i=1

Pm

Apply this to H = | k=1 Ak |2 . Split Ak = Uk Pk +Uk (|Ak |−In )+ . Because (|Ak |−In )+ = (|Ak |−
In )+ Ek and EkP
PS = 0, we have
Uk (|Ak | − In )+ PS = 0. Furthermore, Pk PS = (Ek + Pek )PS =
P
m
m
Pek PS . Hence ( k=1 Ak )PS = k=1 Uk Pek PS = X, so Tr(PS HPS ) = ∥X∥22 , giving (17).

3.1

Summand-Sharp Bound: Γ = (1 +

√

m)/2

Proposition 3.2 (Summand-Sharp Kink Inequality). For all integers m ≥ 2, n ≥ 1, and all
A1 , . . . , Am ∈ Mn (C),
min

m
X

! 2
Ak , In

2
√
m
1+ m X
≤
min(|Ak |, In ) .
2

k=1

2

Pm

P

k=1

(18)

2

Proof. We bound ∥X∥22 = k=1 ∥Xk ∥22 + j̸=k Re Tr(Xj∗ Xk ) directly. First, for each k, ∥Xk ∥22 =
∥Pek PS ∥22 = Tr(PS Pek2 PS ) = ∥Bk ∥22 + ∥Ck ∥22 . Second, for each pair j =
̸ k, using PS2 = PS and
cyclicity of trace,


1/2
1/2
1/2
1/2
Tr(Xj∗ Xk ) = Tr(PS Pej Uj∗ Uk Pek PS ) = Tr (Pej Uj∗ Uk Pek )(Pek PS Pej ) .
By the Hilbert-Schmidt Cauchy-Schwarz inequality,
1/2
1/2
1/2
1/2
| Tr(Xj∗ Xk )| ≤ ∥Pej Uj∗ Uk Pek ∥2 · ∥Pek PS Pej ∥2 .

Here
1/2

∥Pej


1/2
Uj∗ Uk Pek ∥22 = Tr (Uj Pej Uj∗ )(Uk Pek Uk∗ ) ≤ ∥Uj Pej Uj∗ ∥2 ∥Uk Pek Uk∗ ∥2 = ∥Pej ∥2 ∥Pek ∥2 ,

while
1/2


1/2 2
1/2
1/2
∥2 = Tr(Pej PS Pek PS Pej ) = Tr (PS Pej PS )(PS Pek PS ) = Tr(Cj Ck ).

∥Pek PS Pej

√
√
√
m−1
m+1
1
Applying AM-GM with τ := ( m + 1)−1 > 0 (so (m−1)τ
=
and
=
2
2
2τ
2 ),
q
τ
1
∗
Re Tr(Xj Xk ) ≤
∥Pej ∥2 ∥Pek ∥2 Tr(Cj Ck ) ≤ ∥Pej ∥2 ∥Pek ∥2 +
Tr(Cj Ck ).
2
2τ
P
Pm
2
e
e 2
Summing over all j ̸= k and using ( m
k=1 ∥Pk ∥2 ) ≤ m
k=1 ∥Pk ∥2 gives
!
m
m
m
X
X
X
1
(m
−
1)τ
∥X∥22 ≤
(∥Bk ∥22 + ∥Ck ∥22 ) +
∥Pek ∥22 +
∥Ck ∥22 .
∥C∥22 −
2
2τ
k=1

k=1

8

k=1


e k ∥2 + 2∥Bk ∥2 + ∥Ck ∥2 , the coefficient of ∥Ck ∥2 cancels identically
Substituting
∥Pe ∥2 = ∥G
2
2
2
2
√
√ k 2
m+1
(1 + m−1
−
=
0),
leaving
2
2
√
√
m
m
√ X
m+1
m−1X e 2
2
2
2
∥X∥2 ≤
∥C∥2 + m
∥Bk ∥2 +
∥Gk ∥2 .
(19)
2
2
k=1

k=1

e 2 + Bk B ∗ ≤ G
e k , and taking
Because 0 ≤ Pek ≤ In , we have Pek2 ≤ Pek ; compressing to W yields G
k
k
2
2
e
e
traces gives ∥Bk ∥2 ≤ Tr(Gk ) − ∥Gk ∥2 . Substituting this into (19) yields
√
√
m
m
√ X
m+1
m+1X e 2
2
2
e
∥C∥2 + m
∥Gk ∥2 .
(20)
∥X∥2 ≤
Tr(Gk ) −
2
2
k=1

k=1

Now add r and use

Pm

k=1 Tr(Gk ) = Tr(G) − Tr(E) ≤ Tr(G) − r from (15):

√
r + ∥X∥22

≤

e

√
√
m+1
∥C∥22 + m Tr(G) − ( m − 1)r −
2

√

m

m+1X e 2
∥Gk ∥2 .
2

(21)

k=1

Let λ1 , . . . , λr ≥ 0 be the eigenvalues of G on the r-dimensional space W (if r = 0, the sum
is empty and (18) is immediate). For every λ ∈ R and every m ≥ 2, we have the exact
square-completion identity

2
√
√
√
√
m+1 2 √
m+1
m
m−2
λ − m λ + ( m − 1) =
λ− √
+ √
≥ 0.
(22)
2
2
m+1
2( m + 1)
√
√
√
2
Summing (22) over λ = λ1 , . . . , λr yields m Tr(G) − ( m − 1)r ≤ m+1
2 ∥G∥2 . Combining this
with Lemma 3.1, (21), and (16) gives
! 2
√
√
√
m
m
X
 1+ mX
1+ m
1+ m
2
2
2
e
min
Ak , In
≤
∥G∥2 +∥C∥2 −
∥Gk ∥2 ≤
∥P ∥22 . (23)
2
2
2
k=1

3.2

k=1

2

Dimension-Sharp Bound: Γ = (1 +

√

n)/2

Proposition 3.3 (Dimension-Sharp Kink Inequality). For all integers n ≥ 1, m ≥ 1, and all
A1 , . . . , Am ∈ Mn (C),
! 2
2
√
m
m
X
1+ n X
min
Ak , In
≤
min(|Ak |, In ) .
(24)
2

k=1
k=1
2
√
Proof. Set γ := 1+2 n ≥ 1, and observe the exact algebraic identity

√
γ−1 =

n−1
n−1
n−1
√
=
=
.
2
4γ
2( n + 1)

2

(25)

P
If r = n, then min(| m
k=1 Ak |, In ) ≤ In has squared Frobenius norm at most n, while Tr(P ) =
Tr(G) ≥ Tr(E) ≥ n implies ∥P ∥22 ≥ n1 (Tr P )2 ≥ n by Cauchy-Schwarz; hence the left-hand side
of (24) is at most n ≤ γ∥P ∥22 .
P
e
Assume now that 0 ≤ r ≤ n − 1, so s := dim S = n − r ≥ 1. Factor X = m
k=1 Uk Pk PS = RL,
where R ∈ Mn×mn (C) and L ∈ Mmn×n (C) are defined by
 1/2 
Pe1 PS




1/2
R := U1 Pe11/2 · · · Um Pem
,
L :=  ...  .
1/2
Pem PS
9


P
∗
∗
e
Then L∗ L = m
k=1 PS Pk PS = C (acting on S and vanishing on W ). Since LL and L L share
the same nonzero eigenvalues, ∥LL∗ ∥∞ = ∥L∗ L∥∞ = ∥C∥∞ . Consequently LL∗ ≤ ∥C∥∞ Imn , so
conjugating by R and taking traces yields
∥X∥22 = Tr(RLL∗ R∗ ) ≤ ∥C∥∞ Tr(RR∗ )
m
X

= ∥C∥∞
Tr(Pek ) = ∥C∥∞ Tr(G) − Tr(E) + Tr(C) .

(26)

k=1

Let µ1 ≥ µ2 ≥ · · · ≥ µs ≥ 0 be the eigenvalues of C on S, so ∥C∥∞ = µ1 .
If r = 0, then G = 0, E = 0, s = n, and P = C. Using (25), we obtain the exact
sum-of-squares identity
γ∥C∥22 − µ1 Tr(C)


n 
n 
X
X
µ1 2
µ1 2
n−1
2
µ1 + γ
µj −
= γ
µj −
≥ 0,
= γ−1−
4γ
2γ
2γ
j=2

j=2

(27)
which combined with (26) proves (24) when r = 0.
P
If 1 ≤ r ≤ n − 1, let λ1 , . . . , λr ≥ 0 be the eigenvalues of G on W , and set λ̄ := 1r ri=1 λi =
Tr(G)
Tr(E)
≥ 1. Using Tr(E) ≥ r in (26) and Lemma 3.1, we have
r . By (15), λ̄ ≥
r
min

m
X
k=1

! 2

≤ r + µ1 rλ̄ − r + Tr(C) .

Ak , In
2

Pr
Pr
n−s
r
2
2
2
Using γ − 1 − s−1
i=1 λi = r λ̄ +
i=1 (λi − λ̄) , we obtain the
4γ = 4γ = 4γ from (25) and
exact sum-of-squares identity


γ ∥G∥22 + ∥C∥22 − r + µ1 (rλ̄ − r + Tr(C))

r
s 
X
X
µ1 2
2
=γ
(λi − λ̄) + γ
µj −
2γ
i=1
j=2


2
1
+r
µ1 − 2γ(λ̄ − 1) + 2γ(λ̄ − 1) + (γ − 1) ≥ 0.
(28)
4γ
Every bracketed term is nonnegative because λ̄ ≥ 1 and γ ≥ 1. Combining (28) with (16)
proves (24).

3.3

Proofs of Theorem 1.1, Corollary 1.2, and Theorem 1.3

Proof of Theorem 1.1. When m = 1 or n = 1, min(m, n) = 1 and the constant is 1: for
m = 1 (4) is an identity, and for n = 1 every nonnegative
concave
P
Pm functionPfmis subadditive
(f (x+y) ≤ f (x)+f (y)) and nondecreasing, so f (| m
a
|)
≤
f
(
k
k |). For
k=1
k=1 |ak |) ≤
k=1
p f (|a√
m, n ≥ 2, combining Proposition 2.3 with Proposition 3.2 yields (4) with constant p(1 + m)/2,
√
while combining Proposition 2.3 with Proposition 3.3 yields (4) with constant (1 + n)/2.
Taking the minimum of the two bounds proves (4).
To prove sharpness for every pair (m, n) ∈ N2 , set d := min(m, n) and take f (t) = t. For
d = 1√
take any nonzero A1 = · · · = Am ∈ Mn (C) with Ak ≥ 0, giving ratio 1. For d ≥ 2, set
ω := ( d + 1)−1 ∈ (0, 1) and consider the d × d Gram matrix
Gd := (1 − ω)Id + ωJd ,
√
where Jd is
the
all-ones
matrix.
Its
eigenvalues
are
1
+
(d
−
1)ω
=
d > 0 (multiplicity 1) and
√
d
√
1 − ω = d+1 > 0 (multiplicity d − 1), so Gd is strictly positive definite. Thus there exist unit
10


vectors v1 , . . . , vd ∈ Cd ⊆ Cn with ⟨vj , vk ⟩ = ω for all j ̸= k. Fix a unit vector u ∈ Cn and define
m nonzero rank-one matrices A1 , . . . , Am ∈ Mn (C) by setting Ak := |u⟩⟨vk | for 1 ≤ k ≤ d − 1
and splitting the d-th summand into m − d + 1 identical positive copies:
1
|u⟩⟨vd |
(d ≤ k ≤ m).
m−d+1
P
Pd
Pm
Pd
Then m
k=1 Ak = |u⟩⟨ k=1 vk | and
k=1 |Ak | =
k=1 |vk ⟩⟨vk |. Hence
Ak :=

m
X

2

Ak

k=1

√
= d + d(d − 1)ω = d d,

m
X

2

|Ak |

k=1

2

√
2d d
,
= d + d(d − 1)ω = √
d+1
2

2

√
whose ratio is identically 1+2 d = κ2m,n .

PM
PM
Proof of Corollary
k=1 f (|Ak |), which converge in
P∞1.2. Let SM :=P∞k=1 Ak and TM :=
Mn√(C) to S := k=1 Ak and T := k=1 f (|Ak |) respectively. By Theorem 1.1, ∥f (|SM |)∥22 ≤
1+ n
2
2 ∥TM ∥2 for every M ≥ 1. By continuity of singular values on Mn (C), σj (SM ) → σj (S) for
each j = 1, . . . , n. If σj (S) > 0, continuity of f on (0, ∞) (Lemma 2.1(i)) gives f (σj (S)) =
limM →∞ f (σj (SM )). If σj (S) = 0, monotonicity of f on [0, ∞) (Lemma 2.1(i)) gives f (0) ≤
f (σj (SM )) for every M , hence f (0) ≤ lim inf M →∞ f (σj (SM )). Using superadditivity of lim inf
for finite sums of nonnegative sequences, we obtain
∥f (|S|)∥22 =

n
X
j=1

2

f (σj (S)) ≤

n
X
j=1

√

2

lim inf f (σj (SM ))
M →∞

1+
≤ lim inf ∥f (|SM |)∥22 ≤
M →∞
2

n

∥T ∥22 .

Proof of Theorem 1.3. For m = 1, (5) is an identity; assume m ≥ 2. First observe that for
every a > 0, because each Ak ∈ P
S2 (H) is compact, the spectral projection Ek (a) := 1|Ak |>a
has finite rank. Hence W (a) := m
k=1 ran(Ek (a)) is a finite-dimensional subspace of H with
r(a) := dim W (a) < ∞, and PW (a) is a finite-rank orthogonal projection with complement
PS (a) := IH − PW (a). Writing the polar decomposition Ak = Uk |Ak | with partial isometry Uk
(Uk∗ Uk = 1|Ak |>0 ) and setting Pk := min(|Ak |, IH ) and Pek := Pk − Ek (1), we have 0 ≤ Pek ≤
1/2
Pk ≤ |Ak | ∈ S2 (H), so Pk , Pek ∈ S2 (H) and Pek ∈ S4 (H).
Consequently, Bk := PW Pek PS ∈ S2 (H), Ck := PS Pek PS ∈ S2 (H), and Xk := Uk Pek PS ∈
e k := PW Pek PW acts on the finite-dimensional
S2 (H) all have finite Hilbert-Schmidt norms, and G
2
e
e k ) − ∥G
e k ∥2 < ∞. Because
space W (1), so Tr(Gk ) < ∞ and ∥Bk ∥2 = Tr(Bk Bk∗ ) ≤ Tr(G
2
1/2
1/2
1/2
1/2
1/2
1/2
Pej , Pek ∈ S4 (H), both products Yjk := Pej Uj∗ Uk Pek and Zjk := Pek PS Pej belong to
S2 (H). Using trace cyclicity Tr(Y Z) = Tr(ZY ) for Hilbert-Schmidt operators and PS2 = PS ,
we obtain the finite identities Tr(Xj∗ Xk ) = Tr(Yjk Zjk ), ∥Yjk ∥22 = Tr((Uj Pej Uj∗ )(Uk Pek Uk∗ )) ≤
∥Uj Pej Uj∗ ∥2 ∥Uk Pek Uk∗ ∥2 = ∥Pej ∥2 ∥Pek ∥2 (since ran Pek ⊆ ran |Ak | and Uk is isometric on ran |Ak |),
P
2
and ∥Zjk ∥22 = Tr(Cj Ck ) < ∞. Expanding H := | m
k=1 Ak | ∈ S1 (H) in a countable orthonormal
2
eigenbasis of H gives Tr(min(H, IH )) ≤ r(1) + ∥X∥2 by Tonelli’s theorem. Repeating the finite
P
e
AM-GM algebra of Proposition 3.2 and applying (22) to the r(1) eigenvalues of G = E + m
k=1 Gk
on the finite-dimensional space W (1) yields (18) on S2 (H), and by scaling yields (9) for every
a > 0.
To recover the linear bound
on the left-hand side,
Pm (10) on S2 (H), let a → ∞ in (9):P
Pm for the
∞
2
singular values (sj )j=1 of k=1 Ak , monotone convergence gives j min(sj , a) ↑ ∥ k=1 Ak ∥22 ;
P
on the right-hand side, dominated convergence gives ∥|Ak | − min(|Ak |, aIH )∥22 = j (σj (Ak ) −
P
Pm
a)2+ → 0 for each k, so m
k=1 min(|Ak |, aIH ) →
k=1 |Ak | in S2 (H).

11


Finally, apply Lemma 2.2 to f with h(0) = f (0)2 = 0. If c0 = f (0+ )2 > 0, then f (|Ak |) ∈
S2 (H) forces each Ak to have finite rank (each nonzero singular value contributes at least c0
to ∥f (|Ak |)∥22 ), so (11) holds unchanged. Expanding |Aj | and |Ak | in countable orthonormal
eigenbases of H (where ker |Aj | and ker |Ak | contribute 0 because f (0) = 0) and applying
Tonelli’s theorem to the nonnegative double sum and
P integral yields (13) and (14) on S2 (H)
(with h(0) = 0). Comparing term by term gives f (| m
k=1 Ak |) ∈ S2 (H) and (5).

4

Complete Equality Characterization and Unattained Sharpness
√

Proof of Theorem 1.4. Set Γ := κ2m,n = 1+2 d > 1 (since d = min(m, n) ≥ 2).
Necessity of (i). Suppose equality holds in (4). Comparing (14) and (13) with Γ > 1, every
nonnegative slack term must vanish:
1. From h(0)n ≤ Γm2 h(0)n and Γm2 > 1, we obtain h(0) = 0.
2. Since (A1 , . . . , Am ) ̸= 0, at least one Rk = 1|Ak |>0 is nonzero, so ∥
From (11) and Γ > 1, equality forces c0 = 0.

Pm

2
k=1 Rk ∥2

≥ 1.

3. Define the nonnegative function
∆(a) := Γ

m
X

2

min(|Ak |, aIn )

k=1

for a > 0. Equality forces
a ∈ (0, Mmax ).

R

− min

m
X

! 2

k=1

2

≥ 0

Ak , aIn
2

(0,∞) ∆(a) dν(a) = 0. We claim that ∆(a) > 0 strictly for every

−1
First
Pm suppose a < max1≤k≤m ∥Ak ∥∞ . Rescaling Ak 7→ a Ak , the excess subspace W (a) =
k=1 ran(1|Ak |>a ) has dimension r = r(a) ≥ 1.
√

 If n ≤ m (so Γ = γ = 1+2 n > 1): when r = n, Proposition 3.3 gives a2 n < γa2 n ≤
γ∥P ∥22 ; when 1 ≤ r ≤ n − 1, the exact sum-of-squares identity (28) contains the
strictly positive term a2 r(γ − 1) > 0. Hence ∆(a) > 0.
√

 If m ≤ n (so Γ = 1+2 m ): when m ≥ 3, (22) contains the strictly positive term
m−2
a2 r 2(√
> 0. When m = 2, vanishing of the slack in (23) and (22) would
m+1)
P
e k ∥2 = 0 (hence G
e1 = G
e 2 = 0 and G = E) and every
simultaneously force 2k=1 ∥G
2
√
√
P
2
eigenvalue λi of G on W to equal √2+1
= 2 − 2 < 1, contradicting ri=1 λi =
Tr(E) ≥ r ≥ 1. Thus ∆(a) > 0 for all m ≥ 2 as well.
P
Second, suppose max1≤k≤m ∥Ak ∥∞ ≤Pa < ∥ m
k=1 Ak ∥∞ . Then min(|Ak |, aIn ) = |Ak | for
m
all k, while the top singular value of k=1 Ak exceeds a, so

min

m
X

! 2
Ak , aIn

k=1

<
2

m
X
k=1

2

≤ Γ

Ak
2

m
X
k=1

2

|Ak |

= Γ
2

m
X
k=1

2

min(|Ak |, aIn )

,
2

giving ∆(a) > 0 again.
R
Since ∆(a) > 0 everywhere on (0, Mmax ), (0,∞) ∆(a) dν(a) = 0 forces ν((0, Mmax )) = 0.
Therefore, by (6), for every t ∈ [0, Mmax ] we have min(t2 , a2 ) = t2 for all a ∈ [Mmax , ∞), so

f (t)2 = c∞ + ν([Mmax , ∞)) t2 =: c2 t2 .

12


Here c = 0 would imply f (Mmax ) = 0, which together with f (0) = 0, nonnegativity, and
concavity forces f ≡ 0, a contradiction. Thus c > 0 and f (t) = ct on [0, Mmax ], proving (i).
Characterization
equality
(i), equality in (4) reduces to the homogeneous
P of linear
Pm (ii). Given
2 = Γ∥
2 . Normalizing the tuple by M −1 (so that |A | ≤ I
linear P
equality ∥ m
A
∥
|A
|∥
n
k 2
k
max
k=1 k 2
k=1
Pm
2 = ∥X∥2
and | m
A
|
≤
I
)
and
bypassing
Lemma
3.1,
we
start
directly
from
∥
A
∥
n
k
k
2
2
k=1
k=1
P
with W = {0}, r = 0, PS = In , Pk = Pek = Ck = |Ak |, and P = C = m
k=1 |Ak |.
Case m ≤ n. Tracing the proof of Proposition 3.2 from ∥X∥22 directly, equality holds if and
only if every intermediate inequality is an equality:
P
Pm
2
2
 ( m
k=1 ∥Ak ∥2 ) = m
k=1 ∥Ak ∥2 , which holds iff ∥A1 ∥2 = · · · = ∥Am ∥2 =: α > 0 (in
particular, all Ak are nonzero);
√
 AM-GM equality for every j =
̸ k at τ = ( m + 1)−1 , which holds iff Tr(|Aj ||Ak |) =
√
τ 2 ∥Aj ∥2 ∥Ak ∥2 = α2 ( m + 1)−2 ;
p
√
 Cauchy-Schwarz equality Re Tr(A∗j Ak ) = ∥Aj ∥2 ∥Ak ∥2 Tr(|Aj ||Ak |) = α2 ( m + 1)−1 for
all j ̸= k.
In particular, setting Y1 := |Aj |1/2 Uj∗ Uk |Ak |1/2 and Y2 := |Ak |1/2 |Aj |1/2 , we have ∥Y2 ∥22 =
Tr(|Aj ||Ak |) = τ 2 α2 , so τ α2 = Re Tr(A∗j Ak ) = Re Tr(Y1 Y2 ) ≤ ∥Y1 ∥2 ∥Y2 ∥2 = ∥Y1 ∥2 τ α yields
∥Y1 ∥2 ≥ α; combining this with ∥Y1 ∥22 = Tr(|A∗j ||A∗k |) ≤ ∥A∗j ∥2 ∥A∗k ∥2 = α2 forces equality in
Cauchy-Schwarz for the positive semidefinite matrices |A∗j | and |A∗k | of equal Frobenius norm α,
whence |A∗1 | = · · · = |A∗m |. Conversely, if the√ stated trace conditions hold,√direct expansion gives
P
P
√
√ m α2 , yielding exact ratio 1+ m .
∥ Ak ∥22 = m m α2 and ∥ |Ak |∥22 = 2m
2
m+1
Case m ≥ n. Tracing Proposition 3.3 from ∥X∥22 = ∥RL∥22 directly,Pequality holds if and only
if both (27) and (26) are equalities. By (27), the eigenvalues of P = m
k=1 |Ak | must be µ1 > 0
µ√
1
(multiplicity 1) and µ2 = · · · = µn = 1+ n (multiplicity n − 1). Letting w ∈ Cn be the unit
1
eigenvector of P for the simple top eigenvalue µ1 , we have P = µ1 |w⟩⟨w| + 1+µ√
(I − |w⟩⟨w|)
n n
√
and Tr(P ) = n µ1 .
Because µ1 is a simple eigenvalue of L∗ L = P , it is also a simple eigenvalue of LL∗ , with
−1/2
unique unit eigenvector ξ := µ1 Lw ∈ Cmn . Equality in (26) states Tr(R(µ1 Imn −LL∗ )R∗ ) = 0;
since µ1 Imn − LL∗ ≥ 0, this forces R(µ1 Imn − LL∗ ) = 0, so every row of R is a scalar multiple
of ξ ∗ . Hence R = β|u⟩⟨ξ| for a unit vector u ∈ Cn and scalar β ̸= 0. Comparing the k-th block
column gives
−1/2
Uk |Ak |1/2 = βµ1
|u⟩⟨w||Ak |1/2
(k = 1, . . . , m).
−1/2

Multiplying on the right by |Ak |1/2 shows Ak = βµ1
|u⟩⟨|Ak |w|, so every nonzero Ak has rank 1
−1/2
with common left singular vector u, i.e., Ak = |u⟩⟨vk | for vk = βµ1 |Ak |w ∈ Cn . Moreover,
√
−1/2
computing Tr(RR∗ ) gives |β|2 = Tr(P ) = n µ1 , so |β|µ1
= n1/4 . Taking the Frobenius
√
−1/2
norm squared of Uk |Ak |1/2 = βµ1 |u⟩⟨w||Ak |1/2 gives ∥vk ∥ = Tr(|Ak |) = n ⟨w, |Ak |w⟩ =
√
n |⟨w, vk ⟩|2 /∥vk ∥, hence |⟨w, vk ⟩| = n−1/4 ∥vk ∥. Absorbing the global phase of β into u gives
⟨w, vk ⟩ = n−1/4 ∥vk ∥ > 0 for every nonzero vk .
P
Conversely, if Ak = |u⟩⟨vk | satisfy ⟨w, vk ⟩ = n−1/4 ∥vk ∥ and P = k:vk ̸=0 |vk ⟩⟨vk |/∥vk ∥ =
1
µ1 |w⟩⟨w| + 1+µ√
(I − |w⟩⟨w|), then
n n
m
X
k=1

2

Ak

=

m
X

2

vk

k=1

2

=

n−1/4

*
≥

2
m
X

w,

m
X

+2
vk

k=1
!2

∥vk ∥

k=1

13

= n−1/2 (Tr P )2 =

√

n µ21 ,


√

µ2

2 √n 2
µ , so ∥
while ∥P ∥22 = µ21 + (n − 1) (1+√1n)2 = 1+
n 1

√

P

Ak ∥22 /∥P ∥22 ≥ 1+2 n , forcing exact equality.

Proof of Corollary 1.5. Let
P(A1 , . . . , Am ) bePthe nonzero linear extremal tuple from the proof of
Theorem 1.1, attaining ∥ Ak ∥22 = κ2m,n ∥ |Ak |∥22 . For (a), if f (0) = 0 and 0 < f+′ (0) < ∞,
then ε−1 f (εt) → f+′ (0) t as ε ↓ 0 for every t ≥ 0, so evaluating (4) on (εA1 , . . . , εAm ) and letting
′ = lim
−1
′
ε ↓ 0 yields κm,n . Likewise, if f∞
t→∞ f (t)/t > 0, then R f (Rt) → f∞ t as R → ∞, so
evaluating on (RA1 , . . . , RAm ) and letting R → ∞ again yields κm,n .
For (b), by Theorem 1.4(i), equality in (4) holds on a nonzero tuple (which has Mmax > 0)
if and only if f (t) = ct on [0, Mmax ] for some c > 0; this occurs for some nonzero tuple if and
only if f (t) = ct on [0, δ] for some δ > 0 and c > 0 (in which case c = f+′ (0) and scaling the
linear extremal tuple to Mmax ≤ δ attains equality). For (c), if f (0) > 0 or f is not linear on
[0, δ] for any δ > 0, then (b) fails and hence strict inequality holds in (4) for every nonzero
tuple; combining this with (a) shows that κm,n is a strictly unattained supremum whenever the
hypotheses of (a) also hold.

5

Power-Function Dichotomy in Schatten p-Norms

Proof of Theorem 1.6. Part (a): αp ≤ 1. Since αp ∈ (0, 1], the function t 7→ tαp is nonnegative
and concave on [0, ∞). By Rotfel’d’s subadditivity theorem for concave functions of singular
values [6] (see also Bourin and Uchiyama [3]), applied inductively to m summands,
α p
αp !
m
m
m
m
X
X
X
X


Ak
= Tr
Ak
≤
Tr |Ak |αp =
Tr Qpk ,
k=1

k=1

p

k=1

k=1

Pm
p
α ≥ 0. By the classical PSD p-th power superadditivity
where
Q
:=
|A
|
k
k
k=1 Tr(Qk ) ≤
Pm
Tr(( k=1 Qk )p ) for p ≥ 1 (proved by forming the block matrix M := V V ∗ with V :=
1/2
1/2
(Q1 , . . . , Qm )T ,P
whose diagonal blocks are Q1 , . . . , Qm and whose nonzero spectrum matches
m
p
that of V ∗ V =
k=1 Qk , and applying pinching for the convex map t 7→ t ), we obtain
α
cp (t , m, n) ≤ 1. Taking A1 = In and A2 = · · · = Am = 0 gives ratio 1; if all summands
are required to be nonzero, taking A1 = |e1 ⟩⟨e1 | and A2 = · · · = Am = ε|e2 ⟩⟨e2 | yields ratio

1/p
(1 + (m − 1)pα εpα )/(1 + (m − 1)p εpα )
→ 1 as ε ↓ 0. Thus cp (tα , m, n) = 1.
2
Part (b): p > 1 and α ∈ ( p+1 , 1]. It suffices to construct a 2 × 2 pair (A, B) with ∥|A +
α
B| ∥pp > ∥|A|α + |B|α ∥pp , since we may embed (A, B) into Mn (C) by zero-padding and set
A3 = · · · = Am = 0.
First treat α = 1. Take A = |e1 ⟩⟨v1 | and B = |e1 ⟩⟨v2 | with unit vectors v1 , v2 √
∈ R2 satisfying
⟨v1 , v2 ⟩ = 1 − ε (ε ∈ (0, 1)). Then |A + B| has single nonzero singular value 4 − 2ε, while
|A| + |B| has eigenvalues 2 − ε and ε. As ε ↓ 0,
∥|A + B|∥pp − ∥|A| + |B|∥pp = (4 − 2ε)p/2 − (2 − ε)p − εp = 2p−2 pε − εp + O(ε2 ) > 0
for every p > 1 once ε is sufficiently small.
√
2
Now treat α ∈ ( p+1
, 1), so 1 − α > 0 and αp > 2 − α. Set η1 := 1/ 2 (so 1 − η12 = 1/2),
θ0 := αη2 1 > 0, and for scale ρ ∈ (0, 1) small enough that η2 := θ0 ρ1−α ∈ (0, 1/2), take unit vectors
u1 , u2 , v1 , v2 ∈ R2 with ⟨u1 , u2 ⟩ = η1 and ⟨v1 , v2 ⟩ = η2 , and set A := ρ|u1 ⟩⟨v1 |, B := |u2 ⟩⟨v2 |.
The eigenvalues λ1 ≥ λ2 > 0 of |A + B|2 have trace and determinant
λ1 + λ2 = 1 + 2θ0 η1 ρ2−α + ρ2 ,

1
λ1 λ2 = ρ2 (1 − η22 ).
2

Since ρ2 = o(ρ2−α ) as ρ ↓ 0, we obtain λ2 = 12 ρ2 (1 + o(1)) and λ1 = 1 + 2θ0 η1 ρ2−α + O(ρ2 ),
whence
αp/2

∥|A + B|α ∥pp = λ1

αp/2

+ λ2

= 1 + αpθ0 η1 ρ2−α + 2−αp/2 ραp + o(ρ2−α ) + o(ραp ).
14


Meanwhile, |A|α + |B|α = ρα |v1 ⟩⟨v1 | + |v2 ⟩⟨v2 | has eigenvalues ζ1 > ζ2 > 0 satisfying ζ1 + ζ2 =
1 + ρα and ζ1 ζ2 = ρα (1 − η22 ). Solving the quadratic explicitly gives
q
4ρα η 2
1 + ρα + (1 − ρα ) 1 + (1−ρα2)2
ρα η22
=1+
+ O(ρ2α η24 ) = 1 + θ02 ρ2−α + o(ρ2−α ),
ζ1 =
2
1 − ρα
and ζ2 = ρα (1 − O(ρ2−2α )) = ρα (1 + o(1)). Raising to the p-th power gives
∥|A|α + |B|α ∥pp = ζ1p + ζ2p = 1 + pθ02 ρ2−α + ραp + o(ρ2−α ) + o(ραp ).
Subtracting the two expansions and using αpθ0 η1 −pθ02 =
(since αp > 2 − α) yields
∥|A + B|α ∥pp − ∥|A|α + |B|α ∥pp =

2
α2 pη12
= α8 p together with ραp = o(ρ2−α )
4

α2 p 2−α
ρ
+ o(ρ2−α ) > 0
8

for all sufficiently small ρ > 0. This proves cp (tα , m, n) > 1.
(c): Strict
at p = 2. For any α ∈ (0, 1), the ratio (A1 , . . . , Am ) 7→
PPart
Pmupper bound
m
α
α
∥| k=1 Ak | ∥2 /∥ k=1 |Ak | ∥2 is continuous
and homogeneous of degree 0 on the compact unit
P
2 = 1}, because the denominator vanishes only at
sphere {(A1 , . . . , Am ) ∈ Mn (C)m : m
∥A
∥
k
2
k=1
α
the zero tuple. Hence the supremum c2 (t , m, n) is attained by some nonzero tuple (A∗1 , . . . , A∗m ).
Since t 7→ tα is not linear on [0, δ] for any δ > 0, Theorem 1.4(i) implies strict inequality at
(A∗1 , . . . , A∗m ), giving c2 (tα , m, n) < κm,n .
Remark 5.1 (Explicit Pythagorean Rational Witnesses at p = 2). Table 1 records three explicit
rational
p 2 × 2 rank-oneppairs A = ρ|u1 ⟩⟨v1 |, B = |u2 ⟩⟨v2 | constructed from Pythagorean triples
(η1 , 1 − η12 ) and (η2 , 1 − η22 ) with rational ρ = q0q so that the right-hand side ρ2α +1+2ρα η22 is
an exact rational number. In particular, at α = 9/10 with ρ = 1, η1 = 1, and η2 = 5/13, |A + B|2
has a single nonzero eigenvalue 36/13 while ∥|A|9/10 + |B|9/10 ∥22 = 388/169, so ∥|A + B|9/10 ∥22 >
∥|A|9/10 + |B|9/10 ∥22 is equivalent to the pure integer inequality 369 · 1311 > 38810 .
Table 1: Certified Pythagorean rational witnesses establishing c2 (tα , 2, 2) > 1 strictly. The last
two columns report the certified lower margin ∥|A + B|α ∥22 − ∥|A|α + |B|α ∥22 and the 10-digit
squared-norm ratio ∥|A + B|α ∥22 /∥|A|α + |B|α ∥22 .
α

ρ

3/4
4/5
9/10

6

4

(1/3) = 1/81
(2/3)5 = 32/243
1

(η1 ,

p

1 − η12 )

(4/5, 3/5)
(4/5, 3/5)
(1, 0)

(η2 ,

p

1 − η22 )

(19/181, 180/181)
(11/61, 60/61)
(5/13, 12/13)

Squared-norm margin
5

> 7/10
> 37/104
> 1/5

Squared-norm ratio
1.0000714944
1.0035666390
1.0893770272

Companion Verification Suite and Formalization Scope

To support reproducibility, a companion MIT-licensed verification repository is archived at
https://github.com/lluiseriksson/lee-concave-matrix-conjecture. We state precisely
the scope of what is machine-checked versus what is established analytically in Sections 2 to 5:
 The operator-theoretic and matrix-analytic arguments (functional calculus, Stieltjes integration, polar decomposition, Hilbert-Schmidt trace inequalities, equality rigidity, and
infinite-dimensional compactness) are proved analytically in Sections 2 to 5 and are not
formalized in Lean.
 The Init-only Lean 4.36.0 modules LeeConjecture.lean and AuditAxioms.lean (in
lean/) formally verify the 11 scalar and integer-algebraic kernel statements summarized
in Table 2, using only axioms inside {propext, Quot.sound}.

15


√
 The exact rational verifier (verify/verify zero float.py, strictly in Q and Q( d) via
fractions.Fraction with zero floating-point operations) independently checks (22) for
2 ≤ m ≤ 20, (28) for 2 ≤ n ≤ 10 across all splits 1 ≤ r ≤ n − 1, the equiangular sharpness
ratio for 2 ≤ m, n ≤ 8, an explicit rational 2 × 2 truncation chain, and certified monotone
Newton rational-interval enclosures (upward-rounded at denominator 1024 ) for all three
witnesses of Table 1.
 The arbitrary-precision suite (verify/hp check.py, 100 decimal digits in mpmath) and
adversarial test suite (tests/test verify.py) numerically cross-check Theorems 1.1, 1.4,
and 1.6 on non-normal full-rank 3 × 3 matrices, discontinuous concave functions with
a jump at 0, and negative controls (including the 1 × 1 non-concave
counterexample
√
A = B = 1, f (t) = t2 , where ∥f (|A + B|)∥22 = 16 > 4κ22,2 = 2 + 2 2).

Table 2: Scalar and algebraic kernel theorems formally proved in lean/LeeConjecture.lean
(Init-only Lean 4.36.0).
Lean theorem

Verified scalar/algebraic statement

m bound square completion
m bound nonneg
m bound pos of ge three
n bound core sos
n bound core nonneg
n bound core pos
linear amgm cancellation
sharpness equiangular identity
discrete choquet cauchy schwarz
power nine tenths witness
nonconcave square violates bound

Cleared-denominator identity (22) over Z
Nonnegativity of cleared (22) for m ≥ 2
Strict positivity of cleared (22) for m ≥ 3
Cleared-denominator core SOS identity in (28)
Nonnegativity of core SOS in (28) (s ≥ 1, λ̄ ≥ 1)
Strict positivity of core SOS in (28) (s√≥ 2, λ̄ ≥ 1)
Cleared diagonal cancellation at τ = ( m + 1)−1 √
Cleared ratio (d + d(d − 1)ω)/(d + d(d − 1)ω 2 ) = 1+2 d
Finite-sum weighted Cauchy-Schwarz over Z (Lagrange)
Pure integer inequality 38810 < 369 · 1311 (α = 9/10 witness)
Pure integer check 8 < (16 − 2)2 (A = B = 1, f (t) = t2 )

References
[1] K. M. R. Audenaert and F. Kittaneh, Problems and conjectures in matrix and operator
inequalities, arXiv:1201.5232 [math.FA] (2012).
[2] J.-C. Bourin, A matrix subadditivity inequality for symmetric norms, Proc. Amer. Math. Soc.
138 (2010), 495-504.
[3] J.-C. Bourin and M. Uchiyama, A matrix subadditivity inequality for f (A+B) and f (A)+f (B),
Linear Algebra Appl. 423 (2007), 512-518.
[4] E.-Y. Lee, How to compare the absolute values of operator sums and the sums of absolute
values?, Operators and Matrices 6 (2012), no. 4, 613-619.
[5] J. Lin and L. Zhang, A proof of Lee’s conjecture on the sum of absolute values of matrices, J.
Math. Anal. Appl. 516 (2022), no. 2, 126542.
[6] S. Yu. Rotfel’d, The singular numbers of the sum of completely continuous operators, in
Topics in Mathematical Physics, Vol. 3, Consultants Bureau, New York, 1969, pp. 73-78.
[7] Q. Tang and S. Zhang, Generalizing Lee’s conjecture on the sum of absolute values of matrices,
arXiv:2510.16846 [math.FA] (2025).
[8] T. Zhang, A new proof of Lee’s conjecture on the Frobenius norm via the matrix CauchySchwarz inequality, arXiv:2507.02684 [math.FA] (2025).

16

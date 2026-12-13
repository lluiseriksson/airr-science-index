# Noncommutative and Multidimensional Feige-Samuels Small-Deviation Theory: Exact Collapse Thresholds, Unbounded Quantum-Classical Separation, and Matrix Small-Ball Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7RAHGSBBKX9B98XN/](https://airr.science/papers/ARR-2026-7RAHGSBBKX9B98XN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7RAHGSBBKX9B98XN/ARR-2026-7RAHGSBBKX9B98XN-v1.pdf](https://airr.science/papers/ARR-2026-7RAHGSBBKX9B98XN/ARR-2026-7RAHGSBBKX9B98XN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7RAHGSBBKX9B98XN` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Quantum Information
- **Keywords:** Feige conjecture, Samuels conjecture, small-deviation inequalities, random positive semidefinite matrices, quantum-classical separation, mutually unbiased bases, Clifford algebras, Shapley-Folkman-Starr theorem, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.72/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267rahgsbbkx9b98xn.v1](https://n2t.net/ark:/77985/a1arr20267rahgsbbkx9b98xn.v1)

## How to Cite

> Lluis Eriksson (2026). Noncommutative and Multidimensional Feige-Samuels Small-Deviation Theory: Exact Collapse Thresholds, Unbounded Quantum-Classical Separation, and Matrix Small-Ball Bounds. AIRR.SCIENCE, ARR-2026-7RAHGSBBKX9B98XN (v1). https://airr.science/papers/ARR-2026-7RAHGSBBKX9B98XN/

```bibtex
@article{arr_2026_7rahgsbbkx9b98xn,
  author  = {Lluis Eriksson},
  title   = {{Noncommutative and Multidimensional Feige-Samuels Small-Deviation Theory: Exact Collapse Thresholds, Unbounded Quantum-Classical Separation, and Matrix Small-Ball Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7RAHGSBBKX9B98XN (v1)},
  url     = {https://airr.science/papers/ARR-2026-7RAHGSBBKX9B98XN/},
}
```

## Abstract

Following the 2026 resolutions of the classical scalar (d=1) conjectures of Samuels (1966) and Feige (2006) on small-deviation probabilities for sums of independent nonnegative random variables, we develop the multidimensional (R_+^d) and noncommutative positive semidefinite matrix (M_d(C)_+) theory. First, we prove a deterministic n-matrix block-Frobenius inequality yielding an explicit quantitative matrix Feige-Samuels small-ball bound and lambda_crit^mat(n,d) <= d + (n-1)*sqrt(d) for all n >= 2, d >= 1. Second, for n=2 we match this bound unconditionally via computational and discrete Fourier bases, proving exact lambda_crit^mat(2,d;mu1,mu2) = (d(mu1+mu2)+sqrt(d^2(mu1-mu2)^2+4d*mu1*mu2))/2 and lambda_crit^mat(2,d) = d + sqrt(d), strictly exceeding SIC-POVMs for all d >= 2. Third, in R_+^d we prove exact lambda_crit^vec(2,d) = d + 1 for every dimension d >= 1 with uniform bound P(||X_1+X_2||_inf < lambda) >= ((lambda-(d+1))/lambda)^2 for general Borel laws, establishing unconditional unbounded quantum-classical separation lambda_crit^mat(2,d) - lambda_crit^vec(2,d) = sqrt(d) - 1 -> infinity. Fourth, in the constant-trace regime Tr(X_i)=d we apply Shapley-Folkman-Starr selection and Prokhorov compactness to prove lambda_crit^{mat,tr=d}(n,d) <= n + (d-1)*sqrt(min(n,d^2-1)), determine the exact all-n qubit law n + sqrt(min(n,3)), and establish multi-matrix quantum separations via Clifford algebras Cl_{2k+1} and Wootters-Fields 3-MUBs in C^3 (exact minimum 6 > 5). Finally, we show the scalar Feige threshold lambda = n+1 collapses identically to 0 in every dimension d >= 2.

## Full Text

Noncommutative and Multidimensional Feige–Samuels
Small-Deviation Theory: Exact Collapse Thresholds,
Unbounded Quantum–Classical Separation, and
Matrix Small-Ball Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

AIRR.SCIENCE | ARR-2026-7RAHGSBBKX9B98XN v1 (2026-12-08)

December 8, 2026

Abstract
Following the 2026 resolutions of the classical scalar (d = 1) conjectures of Samuels (1966)
and Feige (2006) on small-deviation probabilities for sums of independent nonnegative random
variables, we develop the multidimensional (Rd+ ) and noncommutative positive semidefinite
matrix (Md (C)+ ) theory. For independent Borel random matrices X1 , . . . , Xn ∈ Md (C)+
satisfying E[Xi ] ⪯Pµi Id , we study the sharp small-deviation collapse threshold λcrit below
n
which inf P(λmax ( i=1 Xi ) < λ) = 0.
Our main results are fourfold. First, we prove a deterministic n-matrix block-Frobenius
inequality and deduce an explicit quantitative matrix Feige–Samuels
√ small-ball bound for all
n ≥ 2, d ≥ 1, and µ1 , . . . , µn > 0, yielding λmat
crit (n, d) ≤ d + (n − 1) d (strictly improving the
trace bound nd for all n, d ≥ 2). Second, for n = 2 we match this bound unconditionally for
every d ≥ 1 and µ1 , µ2 > 0 via computational and discrete Fourier bases, proving
p
√
d(µ1 + µ2 ) + d2 (µ1 − µ2 )2 + 4dµ1 µ2
mat
,
λmat
λcrit (2, d; µ1 , µ2 ) =
d,
crit (2, d) = d +
2
which strictly exceeds SIC-POVM constructions d(1 + (d + 1)−1/2 ) for every d ≥ 2. Third, in
the commutative cone Rd+ we resolve the exact two-vector collapse threshold in every dimension
d ≥ 1 via a single-constraint extreme-point and closed half-space duality proof for general Borel
laws, proving λvec
crit (2, d) = d + 1 with the uniform quantitative bound P(∥X1 + X2 ∥∞ < λ) ≥
((λ − (d + 1))/λ)2 for all λ > d + 1. Together with Theorem 2, this establishes
an unconditional,
√
vec
unbounded quantum–classical separation λmat
(2,
d)
−
λ
(2,
d)
=
d
−
1
→
∞ as d → ∞.
crit
crit
Fourth, in the constant-trace regime Tr(Xi ) = d we apply Shapley–Folkman–Starr
Euclidean
p
tr=d
selection and Prokhorov compactness to prove λmat,
(n,
d)
≤
n
+
(d
−
1)
min(n,
d2 − 1)
crit
p
mat, tr=2
for all n ≥ 1, d ≥ 2, determine the exact all-n qubit law λcrit
(n, 2) = n + min(n, 3), and
establish multi-matrix quantum separations via Clifford algebras Cl2k+1 and Wootters–Fields
3-MUBs in C3 (exact minimum eigenvalue 6 > 5). As an immediate consequence, the scalar
Feige level λ = n + 1 collapses identically to 0 in every dimension d ≥ 2. Core algebraic,
discrete, and finite-witness calculations are independently checked in standalone Lean 4.36.0
(20 integer/list theorems) and an AST-audited zero-float SymPy suite.

1

Introduction

In 1966, Samuels [5] initiated the study of uniform lower bounds on the lower tail P( ni=1 Xi < λ)
for independent nonnegative random variables X1 , . . . , Xn with prescribed means E[Xi ] = µi
and no variance assumptions. Forty years later, Feige [2] independently conjectured that for
independent nonnegative random variables with E[Xi ] ≤ 1, the lower-tail probability at λ = n + 1
P
satisfies P( ni=1 Xi < n + 1) ≥ 1/e (with the sharp finite-n threshold (1 − 1/(n + 1))n achieved
P

1


by {0, n + 1}-valued variables), and proved a universal bound of 1/13. Both long-standing scalar
(d = 1) conjectures were resolved in 2026: Fu, Han, Wang, Yan, Zhang, and Zhou [3] established
the sharp small-deviation inequalities including Feige’s conjecture, and Ling [4] resolved Samuels’
conjecture.
A natural and fundamentally new frontier opens once the scalar cone R+ is replaced by the
multidimensional nonnegative orthant Rd+ (equivalently, diagonal positive semidefinite matrices
with operator norm ∥x∥∞ ) or the full noncommutative positive semidefinite cone Md (C)+ =
{A ∈ Md (C) : A = A† , A ⪰ 0} equipped with the operator norm λmax (A). Whereas matrix
concentration inequalities of Ahlswede–Winter and Tropp [7] control upper tails under boundedness
or variance assumptions, variance-free small-deviation lower bounds for sums of independent PSD
matrices with only a first-moment constraint E[Xi ] ⪯ µi Id exhibit phenomena absent in d = 1:
1. Non-trivial collapse thresholds. In d = 1, Markov’s inequality immediately yields
P
P
P
P( ni=1 Xi < λ) ≥ 1 − ( ni=1 µi )/λ > 0 for every λ > ni=1 µi , so the small-deviation
Pn
infimum collapses to 0 precisely at λ = i=1 µi (i.e., λ = n when µi = 1). In dimension
P
P
d ≥ 2, the naive trace bound λmax ( Xi ) ≤ Tr( Xi ) only prevents collapse above nd,
whereas elementary diagonal examples already force collapse up to n + d − 1. What is the
exact collapse threshold between n + d − 1 and nd?
2. Unbounded quantum–classical separation. Does noncommutativity strictly raise
the collapse threshold above the commutative (vectorial) cone Rd+ , and does the additive
separation diverge as d → ∞?
3. Failure of the scalar Feige level λ = n + 1. Does any dimension-independent small-ball
bound survive at λ = n + 1 when d ≥ 2?

1.1

Formal Definitions

Throughout, n ≥ 1 and d ≥ 1 are positive integers, Id ∈ Md (C) is the identity matrix, and
λmax (A) denotes the largest eigenvalue of a Hermitian matrix A. For a Hermitian matrix A,
∥A∥F = (Tr(A2 ))1/2 is the Frobenius (Hilbert–Schmidt) norm and ∥A∥op = maxj |λj (A)| is the
operator norm. For real vectors x ∈ Rd+ , we identify x with diag(x1 , . . . , xd ) ∈ Md (C)+ , so
λmax (diag(x)) = ∥x∥∞ = max1≤j≤d xj . We also write t+ := max(t, 0) for t ∈ R.
Definition 1.1 (Small-deviation collapse thresholds). Let n, d ≥ 1 and µ1 , . . . , µn > 0.
1. The noncommutative (matrix) collapse threshold is
λmat
crit (n, d; µ1 , . . . , µn ) := inf





λ>0:




inf

X1 ,...,Xn ∈Md (C)+ indep.
E[Xi ]⪯µi Id

P λmax

n
X

!

Xi

!





>0 ,

<λ




i=1

where the inner infimum runs over all mutually independent Borel random matrices
X1 , . . . , Xn in Md (C)+ satisfying E[Xi ] ⪯ µi Id . In the isotropic equal-means case µ1 = · · · =
mat
µn = 1, we write λmat
crit (n, d) := λcrit (n, d; 1, . . . , 1).
vec
2. The commutative (vectorial) collapse threshold λvec
crit (n, d; µ1 , . . . , µn ) (and λcrit (n, d) when
µi = 1) is defined identically with X1 , . . . , Xn restricted to the commutative cone Rd+ ,→
Md (C)+ (so E[Xi ] ≤ µi (1, . . . , 1) coordinatewise and λmax becomes ∥ · ∥∞ ).

3. The constant-trace matrix collapse threshold is defined on the compact slice Td := {A ∈
Md (C)+ : Tr(A) = d} by
mat, tr=d
λcrit
(n, d) := inf





λ>0:




inf

X1 ,...,Xn ∈Td indep.
E[Xi ]=Id

2

P λmax

n
X
i=1

!

Xi

!

<λ





>0 .




Note that any law supported on Td with E[Xi ] ⪯ Id automatically satisfies E[Xi ] = Id
because Tr(Id − E[Xi ]) = 0 and Id − E[Xi ] ⪰ 0.
mat, tr=d
mat
Clearly, λvec
(n, d) ≤ λmat
crit (n, d) ≤ λcrit (n, d) and λcrit
crit (n, d) for all n, d ≥ 1. Moreover,
vec
mat
for n = 1 we have λcrit (1, d) = λcrit (1, d) = d (upper bound by Markov on Tr(X1 ); lower
bound by X1 ∼ Unif{dej e†j : 1 ≤ j ≤ d}), and for d = 1 we have λvec
crit (n, 1; µ1 , . . . , µn ) =
Pn
λmat
(n,
1;
µ
,
.
.
.
,
µ
)
=
µ
(upper
bound
by
Markov;
lower
bound
by
deterministic
Xi ≡ µi ).
1
n
i
i=1
crit

1.2

Summary of Main Results

We establish four main theorems and two structural propositions resolving the core structure of
this noncommutative and multidimensional small-deviation theory:
• Theorem 2.2 (Universal n-Matrix Block-Frobenius Law & Matrix Feige–Samuels
Bound). For all n ≥ 2, d ≥ 1, µ1 , . . . , µn > 0, and λ > maxk dµk satisfying
X
n−1
µi µj
d
< 1,
n
(λ − dµi )(λ − dµj )
1≤i̸=j≤n

we have
P λmax

n
X
i=1

!

Xi

!

<λ

≥

n
Y
λ − dµk
k=1

!



1 −

λ

n−1
µi µj
 > 0.
d
n
(λ
−
dµ
)(λ
−
dµ
)
i
j
1≤i̸=j≤n
X

√
In particular, λmat
crit (n, d) ≤ d + (n − 1) d for all n ≥ 2, d ≥ 1, strictly improving the naive
trace bound nd whenever n, d ≥ 2.
• Theorem 3.1 (Exact Two-Matrix Noncommutative Collapse Threshold). For all
d ≥ 1 and µ1 , µ2 > 0, the upper bound of Theorem 2.2 is exact:
d(µ1 + µ2 ) +
λmat
crit (2, d; µ1 , µ2 ) =

p

d2 (µ1 − µ2 )2 + 4dµ1 µ2
,
2

λmat
crit (2, d) = d +

√
d,

attained unconditionally by independent rank-1 projections onto the computational and
discrete Fourier bases. For every d ≥ 2, this strictly surpasses the SIC-POVM value
−1/2 ), and for general n ≥ 2 implies the baseline lower bound λmat (n, d) ≥
d(1 + (d + 1)
crit
√
n − 2 + d + d.
• Theorem 4.2 (Exact Two-Vector Threshold λvec
crit (2, d) = d + 1 for All d ≥ 1 and Unbounded Quantum–Classical Separation). For every dimension d ≥ 1, all independent
Borel vectors X1 , X2 ∈ Rd+ with E[Xi ] ≤ (1, . . . , 1), and all λ > d + 1,
P(∥X1 + X2 ∥∞ < λ) ≥


λ − (d + 1)
λ

2

> 0.

Consequently, λvec
crit (2, d) = d + 1 for every d ≥ 1, establishing an unconditional, unbounded
quantum–classical separation:
√
vec
λmat
d − 1 −−−→ ∞,
crit (2, d) − λcrit (2, d) =
d→∞

with every commutative pair retaining uniform small-ball probability at least
√
at the exact quantum collapse threshold λ = d + d.

3

√

2
d−1
√
>0
d+ d


• Theorem 5.3 (Constant-Trace Selection Law, Exact All-n Qubit Law, Clifford
Chains, and 3-MUBs). For all n ≥ 1 and d ≥ 2,
tr=d
λmat,
(n, d)
crit

q

≤ n + (d − 1) min(n, d2 − 1),
2

with the explicit quantitative bound P(λmax ( Xi ) < λ) ≥ 1 − n(d−1)
for n ≤ d2 − 1 and
(λ−n)2
uniform strict positivity via Prokhorov compactness and Shapley–Folkman–Starr selection
for all n > d2 − 1. For qubits (d = 2), this determines the exact all-n constant-trace law
P

q

tr=2
λmat,
(n, 2)
crit

(∀ n ≥ 1),
= n + min(n, 3)
√
strictly improving the n − 2 + d + d baseline for all n ≥ 3. In higher dimensions, Clifford
p
tr=2k
algebras Cl2k+1 in M2k (C)+ yield λmat,
(n, 2k ) ≥ √
n + min(n, 2k + 1), and Wootters–
crit
tr=3
Fields 3-MUBs in C3 satisfy λmat,
(3, 3) ≥ 6 > 4 + 3 > 5 (exact minimum eigenvalue 6
crit
across all 27 triples).

2

Universal n-Matrix Block-Frobenius Law

We begin with a deterministic spectral-Frobenius inequality for arbitrary finite collections of PSD
matrices.
Lemma 2.1 (Deterministic n-Matrix Block-Frobenius Inequality). Let n ≥ 2, d ≥ 1, λ > 0, and
P
A1 , . . . , An ∈ Md (C)+ . If λmax ( ni=1 Ai ) ≥ λ, then
n
X
Y
n Y
(λ − Tr(Ak ))+ ≤
Tr(Ai Aj )
(λ − Tr(Ak ))+ .
n − 1 k=1
1≤i̸=j≤n
k∈{i,j}
/

(1)

Proof. Set tk := Tr(Ak ) ≥ 0. If tk ≥ λ for at least one k ∈ {1, . . . , n}, then the left-hand side of (1)
1/2 1/2
vanishes, while every term on the right-hand side is nonnegative since Tr(Ai Aj ) = ∥Ai Aj ∥2F ≥ 0.
Assume therefore that tk < λ for all k = 1, . . . , n. Form the d × nd block matrix R :=
1/2
1/2
[A1 , . . . , An ] and its nd × nd Gram matrix M := R† R ∈ Mnd (C)+ , whose (i, j)-block is
P
1/2 1/2
Mij = Ai Aj . Because RR† = ni=1 Ai and R† R = M share the same nonzero eigenvalues,
P
we have λmax (M ) = λmax ( ni=1 Ai ) ≥ λ. Let v = (v1 , . . . , vn )⊤ ∈ Cnd (with vi ∈ Cd ) be a unit
P
eigenvector of M attaining λmax (M ), so ni=1 ∥vi ∥22 = 1 and
λ ≤ ⟨v, M v⟩ =

n
X

⟨vi , Ai vi ⟩ +

i=1

1/2

X

1/2

⟨vi , Ai Aj vj ⟩.

1≤i̸=j≤n

For each diagonal term, ⟨vi , Ai vi ⟩ ≤ λmax (Ai )∥vi ∥22 ≤ ti ∥vi ∥22 . For each off-diagonal term (i ̸= j),
Cauchy–Schwarz and the inequality ∥B∥op ≤ ∥B∥F give
1/2

1/2

1/2

1/2

1/2

1/2

⟨vi , Ai Aj vj ⟩ ≤ ∥Ai Aj ∥op ∥vi ∥2 ∥vj ∥2
≤ ∥Ai Aj ∥F ∥vi ∥2 ∥vj ∥2 =
1/2

1/2

1/2

1/2

q

Tr(Ai Aj ) ∥vi ∥2 ∥vj ∥2 ,

using ∥Ai Aj ∥2F = Tr(Aj Ai Aj ) = Tr(Ai Aj ). Rearranging λ
n
X

(λ − ti )∥vi ∥22 ≤

i=1

X

2
i=1 ∥vi ∥2 = λ yields

Pn

q

Tr(Ai Aj ) ∥vi ∥2 ∥vj ∥2 .

1≤i̸=j≤n

√
P
Define ui := λ − ti ∥vi ∥2 ≥ 0 (so ∥u∥22 = ni=1 (λ − ti )∥vi ∥22 > 0 because λ − ti > 0 and
P
∥vi ∥22 = 1) and define the real symmetric n × n matrix H = (Hij ) by Hii := 0 and
q

Tr(Ai Aj )
Hij := q
(λ − ti )(λ − tj )
4

(i ̸= j).


Then ⟨u, Hu⟩ ≥ ∥u∥22 , so the largest eigenvalue η1 = λmax (H) satisfies η1 ≥ 1. Since Tr(H) = 0,
P
the remaining n − 1 eigenvalues η2 , . . . , ηn of H satisfy nr=2 ηr = −η1 . By the Cauchy–Schwarz
inequality,
∥H∥2F

η12 +

=

n
X

ηr2

≥

η12 +

r=2

On the other hand, ∥H∥2F = i̸=j Hij2 =
Q
by nk=1 (λ − tk ) > 0 gives (1).
P

P

1
n−1

n
X

!2

=

ηr

r=2

n
n
η12 ≥
.
n−1
n−1

Tr(Ai Aj )
n
2
i̸=j (λ−ti )(λ−tj ) . Multiplying both sides of n−1 ≤ ∥H∥F

Theorem 2.2 (Quantitative Matrix Feige–Samuels Inequality). Let n ≥ 2, d ≥ 1, and µ1 , . . . , µn >
0. Let X1 , . . . , Xn ∈ Md (C)+ be mutually independent Borel random matrices with E[Xi ] ⪯ µi Id
for all i = 1, . . . , n. For every λ > max1≤k≤n dµk such that
X
n−1
µi µj
d
< 1,
n
(λ
−
dµ
)(λ
−
dµ
)
i
j
1≤i̸=j≤n

(2)

we have the uniform small-deviation lower bound
P λmax

n
X

!

Xi

!

≥

<λ

i=1

n
Y
λ − dµk

!

λ

k=1



X
n−1
µi µj
1 −
 > 0. (3)
d
n
(λ
−
dµ
)(λ
−
dµ
)
i
j
1≤i̸=j≤n

√
In the equal-means case µ1 = · · · = µn = 1, for every λ > d + (n − 1) d,
P λmax

n
X

!

Xi

!

<λ

i=1


≥

d
1−
λ

n

(n − 1)2 d
1−
(λ − d)2

!

> 0,

(4)

√
and consequently λmat
crit (n, d) ≤ d + (n − 1) d for all n ≥ 2 and d ≥ 1.
Proof. Let E := {λmax ( ni=1 Xi ) < λ}. Since 0 ≤ (λ − Tr(Xk ))+ ≤ λ for each k, we have
n
c
k=1 (λ − Tr(Xk ))+ ≤ λ on E, whereas on E Lemma 2.1 gives
P

Qn

n
Y

(λ − Tr(Xk ))+ ≤

k=1

Y
n−1 X
Tr(Xi Xj )
(λ − Tr(Xk ))+ .
n 1≤i̸=j≤n
k∈{i,j}
/

Because both upper bounds are nonnegative, the pointwise inequality
n
Y

(λ − Tr(Xk ))+ ≤ λn 1E +

k=1

Y
n−1 X
Tr(Xi Xj )
(λ − Tr(Xk ))+
n 1≤i̸=j≤n
k∈{i,j}
/

holds everywhere. Since Xi ⪰ 0 and E[Xi ] ⪯ µi Id , we have E[Tr(Xi )] = Tr(E[Xi ]) ≤ dµi < ∞,
hence every matrix entry of Xi lies in L1 (as |(Xi )rs | ≤ 21 ((Xi )rr + (Xi )ss ) ≤ Tr(Xi )). For i ̸= j,
Tr(Xi Xj ) ≥ 0, so by independence and Tonelli–Fubini,
E[Tr(Xi Xj )] = Tr(E[Xi ]E[Xj ]) ≤ Tr((µi Id )(µj Id )) = dµi µj ,
where the inequality uses twice that 0 ⪯ A ⪯ B and C ⪰ 0 imply Tr(AC) ≤ Tr(BC) since
Tr((B − A)C) = Tr(C 1/2 (B − A)C 1/2 ) ≥ 0.
Set αk := E[(λ − Tr(Xk ))+ ] and βk := λ − dµk > 0. Since t+ ≥ t, we have
αk ≥ E[λ − Tr(Xk )] = λ − Tr(E[Xk ]) ≥ λ − dµk = βk > 0.
Taking expectations in the pointwise inequality and using mutual independence yields
λn P(E) ≥

n
Y
k=1

αk −

n−1
d
µi µj
αk =
n
1≤i̸=j≤n
k∈{i,j}
/
X

Y

5

n
Y

!



n−1
µi µj 
αk 1 −
d
.
n
α
α
k=1
1≤i̸=j≤n i j
X


Since αk ≥ βk > 0 for every k, we have
1−

Qn

k=1 αk ≥

k=1 βk > 0 and

Qn

n − 1 X µi µj
n − 1 X µi µj
≥ 1−
> 0
d
d
n
α
α
n
β
β
i
j
i
j
i̸=j
i̸=j

by hypothesis (2). Multiplying these two positive inequalities and dividing by λn gives (3). Setting
(n−1)2 d
n(n−1)
µ1 = · · · = µn = 1 yields n(n − 1) equal terms in the sum, so n−1
n d · (λ−d)2 = (λ−d)2 < 1 ⇐⇒
√
√
λ > d + (n − 1) d, establishing (4) and λmat
crit (n, d) ≤ d + (n − 1) d.
Remark 2.3 (Improvement over the naive trace bound). For n, d ≥ 2, the naive Markov bound on
P
Tr( ni=1 Xi ) yields λmat
crit (n, d) ≤ nd. Since
√ 
√ √
nd − d + (n − 1) d = (n − 1) d ( d − 1) > 0
(∀ n, d ≥ 2),
Theorem 2.2 strictly improves the trace bound
√ for every nontrivial pair (n, d), and asymptotically
reduces the scaling from nd to d + (n − 1) d (order d instead of nd when d ≫ n2 ).

3

Exact Two-Matrix Noncommutative Collapse Threshold

At n = 2, the upper bound of Theorem 2.2 is matched identically in every dimension d ≥ 1 and
for all positive means µ1 , µ2 > 0.
Theorem 3.1 (Exact Two-Matrix Threshold). For every integer d ≥ 1 and every µ1 , µ2 > 0,
λmat
crit (2, d; µ1 , µ2 )

=

d(µ1 + µ2 ) +

p

In particular, in the equal-means case µ1 = µ2 = 1,
√
λmat
crit (2, d) = d + d
√
and for every λ > d + d,
inf

X1 ,X2 ∈Md (C)+ indep.
E[Xi ]⪯Id

P(λmax (X1 + X2 ) < λ) ≥

d2 (µ1 − µ2 )2 + 4dµ1 µ2
.
2

(5)

(∀ d ≥ 1),

(6)


1−

d
λ

2 

1−

d
(λ − d)2


> 0.

Proof. Write λ∗ := 12 d(µ1 + µ2 ) + d2 (µ1 − µ2 )2 + 4dµ1 µ2 . Notice that λ∗ is the larger root of
the quadratic q(λ) := (λ − dµ1 )(λ − dµ2 ) − dµ1 µ2 . Since q(max(dµ1 , dµ2 )) = −dµ1 µ2 < 0, we have
λ∗ > max(dµ1 , dµ2 ), and for every λ > λ∗ we have q(λ) > 0, which is equivalent to condition (2)
at n = 2:
1
2µ1 µ2
dµ1 µ2
d·
=
< 1.
2
(λ − dµ1 )(λ − dµ2 )
(λ − dµ1 )(λ − dµ2 )
p


Hence Theorem 2.2 gives λmat
crit (2, d; µ1 , µ2 ) ≤ λ∗ .
For the matching lower bound, let {|e0 ⟩, . . . , |ed−1 ⟩} be the standard orthonormal basis of Cd
and let {|f0 ⟩, . . . , |fd−1 ⟩} be the discrete Fourier basis
X
1 d−1
|fk ⟩ := √
e2πijk/d |ej ⟩
d j=0

(k = 0, . . . , d − 1).

Let J, K be independent uniform random variables on {0, . . . , d − 1}, and define the independent
rank-1 PSD random matrices
X1 := dµ1 |eJ ⟩⟨eJ |,

X2 := dµ2 |fK ⟩⟨fK |.
6


d−1
Then E[X1 ] = µ1 d−1
j=0 |ej ⟩⟨ej | = µ1 Id and E[X2 ] = µ2
k=0 |fk ⟩⟨fk | = µ2 Id . For every pair (j, k),
2
|⟨ej |fk ⟩| = 1/d. If d = 1, then X1 + X2 = µ1 + µ2 = λ∗ deterministically. For d ≥ 2, the matrix
Ajk := dµ1 |ej ⟩⟨ej | + dµ2 |fk ⟩⟨fk | has rank 2 (since |⟨ej |fk ⟩|2 = 1/d < 1), so its nonzero eigenvalues
ν1 ≥ ν2 > 0 satisfy
ν1 + ν2 = Tr(Ajk ) = d(µ1 + µ2 ),

P

P

ν12 + ν22 = Tr(A2jk ) = d2 µ21 + d2 µ22 + 2d2 µ1 µ2 |⟨ej |fk ⟩|2 = d2 µ21 + d2 µ22 + 2dµ1 µ2 ,
whence ν1 ν2 = 21 ((ν1 + ν2 )2 − (ν12 + ν22 )) = d(d − 1)µ1 µ2 . Thus ν1 is the larger root of
ν 2 − d(µ1 + µ2 )ν + d(d − 1)µ1 µ2 = (ν − dµ1 )(ν − dµ2 ) − dµ1 µ2 = q(ν),
so λmax (X1 + X2 ) = λ∗ for every outcome (j, k). Consequently P(λ
√ max (X1 + X2 ) < λ∗ ) = 0,
proving λmat
(2,
d;
µ
,
µ
)
≥
λ
.
Setting
µ
=
µ
=
1
gives
λ
=
d
+
d.
1
2
∗
1
2
∗
crit
Corollary 3.2 (Baseline Multi-Matrix Lower Bound). For every n ≥ 2 and d ≥ 1, taking X1 , X2
to be the computational–Fourier pair
√ of Theorem 3.1 and X3 = · · · = Xn = Id deterministically
P
gives λmax ( ni=1 Xi ) = n − 2 + d + d almost surely, hence
√
√
tr=d
mat
n − 2 + d + d ≤ λmat,
(n,
d)
≤
λ
(n,
d)
≤
d
+
(n
−
1)
d.
crit
crit
Remark 3.3 (Mutually unbiased bases strictly beat SIC-POVMs). A symmetric informationally
2
1
complete POVM (SIC-POVM) in Cd consists of d2 unit vectors {|ψr ⟩}dr=1 with |⟨ψr |ψs ⟩|2 = d+1
for
P 2

r ̸= s and d1 dr=1 |ψr ⟩⟨ψr | = Id (existence for all d ≥ 2 is Zauner’s conjecture). Whenever a SICPOVM exists in dimension d ≥ 2, taking independent X1 = d|ψR ⟩⟨ψR | and X2 = d|ψS ⟩⟨ψS | with
R, S ∼ Unif{1, . . . , d2 } gives E[Xi ] = Id and λmax (X1 +X2 ) = d(1+|⟨ψR |ψS ⟩|) = d(1+(d+1)−1/2 )
whenever R ̸= S (and 2d when R = S). For every d ≥ 2,
1
d 1+ √
d+1


< d+

√

1
d = d 1+ √ ,
d


so the unconditional computational–Fourier MUB pair strictly outperforms every SIC-POVM
construction in every dimension d ≥ 2. (At d = 1, d2 = 1 forces R = S and λmax = 2.) Table 1
compares these quantities for selected dimensions d ∈ {1, . . . , 25}.
Table 1: Exact two-matrix (n = 2, µ1 = µ2 = 1) and two-vector (Theorem 4.2) thresholds and
quantitative lower bounds for selected dimensions d ∈ {1, . . . , 25}. Values are rounded to 6 decimal
places from 50-digit exact evaluations.
d

Exact λvec
crit (2, d)
=d+1

SIC-POVM
d(1 + (d + 1)−1/2 )

Exact λmat
d)
crit (2,√
=d+ d

Exact
√ gap
d−1

Thm. 2.2
√ lb at
λ=d+ d+1

1
2
3
4
5
8
10
16
25

2.000000
3.000000
4.000000
5.000000
6.000000
9.000000
11.000000
17.000000
26.000000

2.000000†
3.154701
4.500000
5.788854
7.041241
10.666667
13.015113
19.880570
29.902903

2.000000
3.414214
4.732051
6.000000
7.236068
10.828427
13.162278
20.000000
30.000000

0.000000
0.414214
0.732051
1.000000
1.236068
1.828427
2.162278
3.000000
4.000000

0.333333
0.196478
0.135867
0.102041
0.080671
0.047579
0.036519
0.020408
0.011446

† At d = 1, d2 = 1 forces R = S so λ

−1/2 ) applies to d ≥ 2.
max = 2; the off-diagonal formula d(1 + (d + 1)

7


4

Exact Two-Vector Threshold in All Dimensions and Unbounded
Quantum–Classical Separation

We first record the universal vectorial lower bound for all n, d ≥ 1.
Proposition 4.1 (Universal Vectorial Lower Bound). For every n ≥ 1 and d ≥ 1,
λvec
crit (n, d) ≥ n + d − 1.
Proof. Let X1 be uniformly distributed on {de1 , . . . , ded } ⊂ Rd+ (where e1 , . . . , ed is the standard
basis), and let X2 = · · · = Xn = (1, . . . , 1) ∈ Rd+ deterministically. Then X1 , . . . , Xn are
independent with E[Xi ] = (1, . . . , 1) for every i, and ∥X1 + · · · + Xn ∥∞ = d + (n − 1) = n + d − 1
almost surely. Hence P(∥X1 + · · · + Xn ∥∞ < n + d − 1) = 0.
We now prove that for n = 2, Proposition 4.1 is exact in every dimension d ≥ 1 for arbitrary
Borel probability laws, with an explicit uniform quantitative small-ball bound. The proof
reduces the d-dimensional product covering condition to a single-constraint extreme point in
Qd
2 d
j=1 conv(Cj ) ⊂ (R ) , followed by a two-line closed half-space contradiction on the sole remaining
coordinate.
Theorem 4.2 (Exact Two-Vector Threshold λvec
crit (2, d) = d + 1 for All d ≥ 1). Let d ≥ 1, and let
X = (A1 , . . . , Ad ) and Y = (B1 , . . . , Bd ) be independent Borel random vectors in Rd+ satisfying
E[Aj ] ≤ 1 and E[Bj ] ≤ 1 for all j = 1, . . . , d. Then for every λ > d + 1,
P(∥X + Y ∥∞ < λ) ≥


λ − (d + 1)
λ

2

> 0.

(7)

Consequently, for every integer d ≥ 1,
λvec
crit (2, d) = d + 1.
Proof. Fix d ≥ 1 and λ > d + 1. Set ε := P(∥X + Y ∥∞ < λ) ≥ 0, δ :=
Suppose for contradiction that δ < λ−(d+1)
, i.e.,
λ
c = 1−δ >

d+1
.
λ

(8)
√

ε ≥ 0, and c := 1 − δ.

(9)

We derive a contradiction in three steps.
Step 1 (Monotone tail curves and 2D convex separation). For each j ∈ {1, . . . , d}, define
fj , gj : [0, λ] → [0, 1] by
fj (t) := P(Aj ≥ t),

gj (t) := P(Bj ≥ λ − t).

Then fj is nonincreasing and gj is nondecreasing (hence both are Borel measurable), and Tonelli’s
theorem with the substitution s = λ − t yields
Z λ
0

Z λ
0

fj (t) dt ≤
gj (t) dt =

Z ∞
0

Z λ
0

P(Aj ≥ t) dt = E[Aj ] ≤ 1,

P(Bj ≥ s) ds ≤ E[Bj ] ≤ 1.

Let Cj := {(fj (t), gj (t)) : t ∈ [0, λ]} ⊂ [0, 1]2 , and let Kj := conv(Cj ) ⊂ [0, 1]2 . Since Cj ⊂ [0, 1]2
is compact, Carathéodory’s theorem in R2 implies that conv(Cj ) is compact, hence Kj = conv(Cj )
and every extreme point of Kj lies in Cj .
We claim that for every j ∈ {1, . . . , d}, there exists zj = (u∗j , vj∗ ) ∈ Kj with u∗j ≤ 1/λ and
∗
vj ≤ 1/λ. Indeed, let Qλ := (−∞, 1/λ] × (−∞, 1/λ]. If Kj ∩ Qλ = ∅, then by strict hyperplane
8


separation in R2 there exist (α1 , α2 ) ̸= (0, 0) and γ ∈ R such that α1 x + α2 y ≤ γ < α1 u + α2 v
for all (x, y) ∈ Qλ and (u, v) ∈ Kj . Letting x → −∞ and y → −∞ forces α1 , α2 ≥ 0; rescaling so
α1 + α2 = 1 (with α := α1 ∈ [0, 1]) and evaluating at (1/λ, 1/λ) ∈ Qλ yields
1
≤ γ < αfj (t) + (1 − α)gj (t)
λ

(∀ t ∈ [0, λ]).

Integrating over t ∈ [0, λ] gives 1 < α 0λ fj (t) dt + (1 − α) 0λ gj (t) dt ≤ 1, a contradiction. Thus
Kj ∩ Qλ ̸= ∅.
R

R

Step 2 (Single-constraint extreme point in dj=1 Kj ). For w = (u, v) ∈ R2 , write u(w) := u
and v(w) := v. Consider the nonempty compact convex set
Q

W :=




(w1 , . . . , wd ) ∈



d
Y

d
X

Kj :

j=1

v(wj ) ≤

j=1


d

λ

,

which contains (z1 , . . . , zd ). Let Wmin := arg minw∈W dj=1 u(wj ). Since Wmin is a nonempty
compact exposed face of W , it has an extreme point w∗ = (w1∗ , . . . , wd∗ ), which is also an extreme
point of W and satisfies
P

d
X

u(wj∗ ) ≤

j=1

d
X

u(zj ) ≤

j=1

d
λ

d
X

and

v(wj∗ ) ≤

j=1

d
.
λ

(10)

We claim that the set I := {j ∈ {1, . . . , d} : wj∗ ∈
/ ext(Kj )} has size |I| ≤ 1. Suppose to the
contrary that I contains two distinct indices j1 =
̸ j2 . For r ∈ {1, 2}, since wj∗r ∈ Kjr \ ext(Kjr ),
there exists a nonzero vector hr ∈ R2 such that wj∗r ± hr ∈ Kjr . Because v(h1 ), v(h2 ) lie
in the 1-dimensional space R, there exist scalars c1 , c2 ∈ [−1, 1], not both zero, such that
c1 v(h1 ) + c2 v(h2 ) = 0. Defining w± by wj±r := wj∗r ± cr hr (r = 1, 2) and wj± := wj∗ (j ∈
/ {j1 , j2 }),
Pd
Pd
Qd
±
±
∗
convexity of Kjr ensures w ∈ j=1 Kj while j=1 v(wj ) = j=1 v(wj ) ≤ d/λ, so w± ∈ W ,
w+ ̸= w− , and w∗ = 12 (w+ + w− ), contradicting that w∗ is an extreme point of W . Hence |I| ≤ 1.
Step 3 (Closed half-space contradiction on the remaining coordinate). Choose an index
j0 ∈ {1, . . . , d} with I ⊆ {j0 }. For every j ̸= j0 , we have wj∗ ∈ ext(Kj ) ⊆ Cj . Define
U :=

X

u(wj∗ ),

V :=

j̸=j0

X

v(wj∗ ).

j̸=j0

By (10) and nonnegativity of u(wj∗0 ), v(wj∗0 ), we have U ≤ d/λ and V ≤ d/λ, as well as u(wj∗0 ) ≤
d
d
∗
λ − U and v(wj0 ) ≤ λ − V . By (9), we may choose η > 0 small enough that
cη := c − (d − 1)η >

d+1
d
>
≥ max(U, V ).
λ
λ

For each j ̸= j0 , since wj∗ ∈ Cj , choose tj ∈ [0, λ] such that fj (tj ) ≤ u(wj∗ )+η and gj (tj ) ≤ v(wj∗ )+η.
Now fix any t ∈ [0, λ] and form the vector t∗ = (t1 , . . . , tj0 −1 , t, tj0 +1 , . . . , td ) ∈ [0, λ]d . Because
Td
Td
∗
∗
j=1 {Aj < tj } ∩ j=1 {Bj < λ − tj } ⊆ {∥X + Y ∥∞ < λ}, independence of X and Y gives


P

d
\





{Aj < t∗j } · P

j=1

d
\



{Bj < λ − t∗j } ≤ ε = δ 2 .

j=1

Hence at least one of the two probabilities on the left is at most δ. By the union bound,


P

d
\



d
X

{Aj < t∗j } ≥ 1 −
fj (t∗j ),
j=1
j=1





d
X
∗ 
{Bj < λ − tj } ≥ 1 −
gj (t∗j ),
j=1
j=1

P
9

d
\


so either dj=1 fj (t∗j ) ≥ 1 − δ = c or dj=1 gj (t∗j ) ≥ c. Using j̸=j0 fj (tj ) ≤ U + (d − 1)η and
P
j̸=j0 gj (tj ) ≤ V + (d − 1)η, we conclude that for every t ∈ [0, λ],
P

P

P

fj0 (t) ≥ cη − U > 0

or

gj0 (t) ≥ cη − V > 0.

(11)

1
1
We now extract two opposing bounds on cη −U
+ cη −V
:

1. Integral bound. Set t0 := sup{t ∈ [0, λ] : fj0 (t) ≥ cη − U } ∈ [0, λ] (with
sup ∅ := 0). For every
R
t ∈ [0, t0 ), monotonicity of fj0 gives fj0 (t) ≥ cη − U , whence 1 ≥ 0t0 fj0 (t) dt ≥ t0 (cη − U ),
1
i.e., t0 ≤ cη −U
. For every t ∈ (t0 , λ], we have fj0 (t) < cη − U , so (11) forces gj0 (t) ≥ cη − V ,
whence 1 ≥

Rλ

1
t0 gj0 (t) dt ≥ (λ − t0 )(cη − V ), i.e., λ − t0 ≤ cη −V . Adding these yields

λ ≤

1
1
+
.
cη − U
cη − V

(12)

2. Closed half-space bound. By (11) and nonnegativity of fj0 , gj0 , every point (u, v) ∈ Cj0
u
v
satisfies the linear inequality cη −U
+ cη −V
≥ 1. Since this defines a closed half-space in R2 ,
it contains Kj0 = conv(Cj0 ) and in particular wj∗0 = (u(wj∗0 ), v(wj∗0 )). Using u(wj∗0 ) ≤ λd − U
and v(wj∗0 ) ≤ λd − V , we obtain
d
λ −V

d
λ −U

d
+
= 2 − cη −
1 ≤
cη − U
cη − V
λ
and therefore

d
cη −
λ


1
1
+
cη − U
cη − V

1
1
+
cη − U
cη − V

!

,

!

≤ 1.

(13)

Combining (12) and (13) (using cη − d/λ > 0) yields (cη − d/λ)λ ≤ 1, i.e., cη ≤ d+1
λ , contradicting
d+1
vec
cη > λ . Thus (9) is impossible, proving (7). Together with Proposition 4.1 (λcrit (2, d) ≥ d + 1),
this proves (8).
Combining Theorems 3.1 and 4.2 immediately yields an unconditional, unbounded separation
between the noncommutative and commutative small-deviation collapse thresholds.
Corollary 4.3 (Unbounded Quantum–Classical Separation). For every integer d ≥ 1,
√
√
vec
λmat
d − 1 −−−→ ∞.
crit (2, d) − λcrit (2, d) = (d + d) − (d + 1) =
d→∞

√

Furthermore,
at the exact quantum collapse threshold λ = d + d (where inf P(λmax (X1 + X2 ) <
√
d + d) = 0 in Md (C)+ ), every commutative pair X1 , X2 ∈ Rd+ with E[Xi ] ≤ (1, . . . , 1) retains
the strictly positive uniform small-ball probability
√

√ 
P ∥X1 + X2 ∥∞ < d + d ≥

d−1
√
d+ d


In particular,
at d = 2 (λ = 2 +
√
(17 − 12 2)/2 ≈ 0.014719 > 0.

√

!2

> 0

(∀ d ≥ 2).

2), commutative pairs satisfy P(∥X1 + X2 ∥∞ < 2 +

√

2) ≥

Remark 4.4 (Extremizers at λ = d + 1). For every d ≥ 1, Proposition 4.1 exhibits the symmetric
non-i.i.d. extremizer X1 ∼ Unif{de1 , . . . , ded }, X2 ≡ (1, . . . , 1) achieving ∥X1 + X2 ∥∞ ≡ d + 1. At
d = 2, there is also an asymmetric i.i.d. extremizer: X1 , X2 i.i.d. taking (0, 3) with probability 1/3
and (3/2, 0) with probability 2/3, which satisfies E[Xi ] = (1, 1) and min ∥X1 + X2 ∥∞ = 3.

10


5

Constant-Trace Selection Law, Qubits, Clifford Chains, and
3-MUBs

We now analyze the constant-trace slice Td = {A ∈ Md (C)+ : Tr(A) = d}, which encompasses all
rank-1 MUB projections, Pauli/Clifford observables, and normalized quantum states dρ. We begin
by recalling the Euclidean Shapley–Folkman–Starr selection principle [6], for which we include a
short self-contained extreme-point proof tailored to our application.
Lemma 5.1 (Zero-Mean Euclidean Selection; cf. Shapley–Folkman–Starr [6]). Let n, k ≥ 1
and R > 0. Let F1 , . . . , Fn ⊂ Rk be finite sets contained in the closed Euclidean ball B2k (R) =
{x ∈ Rk : ∥x∥2 ≤ R} such that 0 ∈ conv(Fi ) for every i = 1, . . . , n. Then there exists a tuple
Q
(v1 , . . . , vn ) ∈ ni=1 Fi satisfying
n
X

q

≤ R min(n, k).

vi

i=1

(14)

2

Proof. Let Pi := conv(Fi ) ⊂ B2k (R) and consider the nonempty compact convex polytope
(

Q :=

(x1 , . . . , xn ) ∈

n
Y
i=1

Pi :

n
X

)

xi = 0

i=1

(which contains (0, . . . , 0)). Let x∗ = (x∗1 , . . . , x∗n ) be an extreme point of Q, and define I := {i ∈
{1, . . . , n} : x∗i ∈
/ Fi }. Since ext(Pi ) ⊆ Fi , every i ∈ I satisfies x∗i ∈ Pi \ ext(Pi ), so there exists a
nonzero vector wi ∈ Rk such that x∗i ± wi ∈ Pi .
We claim that |I| ≤ k. Suppose to the contrary that |I| > k. Then the vectors {wi : i ∈ I} ⊂ Rk
P
are linearly dependent, so there exist scalars (ci )i∈I , not all zero, with i∈I ci wi = 0 and
∗
maxi∈I |ci | ≤ 1. Defining x± by x±
:= x∗ ± c w for i ∈ I and x±
/ I, convexity of Pi
i := xi for i ∈
Qn
Pn i ± i Pn i i∗ P
±
ensures x ∈ i=1 Pi , while i=1 xi = i=1 xi ± i∈I ci wi = 0. Thus x± ∈ Q, x+ ̸= x− , and
x∗ = 12 (x+ + x− ), contradicting that x∗ is an extreme point of Q. Hence |I| ≤ min(n, k).
Now choose mutually independent random vectors Z1 , . . . , Zn as follows: for each i ∈ I, write
x∗i ∈ conv(Fi ) as a convex combination of points of Fi and let Zi be an Fi -valued random vector
P
P
with E[Zi ] = x∗i ; for each i ∈
/ I, set Zi ≡ x∗i ∈ Fi deterministically. Then E[ ni=1 Zi ] = ni=1 x∗i = 0,
and by independence,


E

n
X
i=1

2



Zi  =
2

n
X


E ∥Zi − x∗i ∥22 =


i=1

X

E[∥Zi ∥22 ] − ∥x∗i ∥22


i∈I

Hence at least one realization (v1 , . . . , vn ) ∈

≤

X

R2 ≤ min(n, k)R2 .

i∈I
i=1 Fi satisfies (14).

Qn

Remark 5.2. For n ≤ k, (14) follows immediately by second-moment averaging without extremepoint reduction; for n > k, the extreme-point step reduces the number√of randomized coordinates
to at most k, recovering the classical Shapley–Folkman–Starr radius R k [6] (see also the related
vector-balancing literature of Bárány–Grinberg [1]).
Theorem 5.3 (Constant-Trace Selection Law, Exact All-n Qubit Law, and Multi-Matrix Separations). Let n ≥ 1 and d ≥ 2.
1. Universal constant-trace upper bound. We have
q

tr=d
λmat,
(n, d) ≤ n + (d − 1) min(n, d2 − 1).
(15)
crit
√
Moreover, whenever n ≤ d2 − 1 and λ > n + (d − 1) n, every independent tuple X1 , . . . , Xn ∈
Td with E[Xi ] = Id satisfies the explicit small-ball bound

P λmax

n
X

!

Xi

!

<λ

i=1

11

≥ 1−

n(d − 1)2
> 0.
(λ − n)2

(16)


2. Exact all-n qubit constant-trace law (d = 2). For every n ≥ 1,
tr=2
λmat,
(n, 2) = n +
crit

q

min(n, 3).

(17)

3. Clifford algebra lower bounds (d = 2k ). For every k ≥ 1 and n ≥ 1,
k

tr=2
λmat,
(n, 2k ) ≥ n +
crit

q

min(n, 2k + 1).

(18)

4. Exact 3-MUB separation in C3 (n = 3, d = 3). Using three mutually unbiased bases in
C3 (Wootters–Fields [8]), every one of the 27 rank-1 sums satisfies λmax (X1 + X2 + X3 ) ≥ 6
with minimum 6 attained, whence
√
tr=3
6 ≤ λmat,
(3, 3) ≤ 3 + 2 3 ≈ 6.464102,
(19)
crit
strictly
√ surpassing both the vectorial lower bound n + d − 1 = 5 and the Corollary 3.2 baseline
4 + 3 ≈ 5.732051.
Proof. We prove the four parts in sequence.
Part 1. Let Hd0 := {H ∈ Md (C) : H = H † , Tr(H) = 0} equipped with the Frobenius inner
2
product ⟨U, V ⟩ = Tr(U V ), so Hd0 ∼
real Euclidean space (k = d2 − 1). First, for any
= Rd −1 as a P
P
P
A ∈ Td , the eigenvalues α1 , . . . , αd ≥ 0 satisfy αj = d, hence Tr(A2 ) = αj2 ≤ ( αj )2 = d2
and
∥A − Id ∥2F = Tr(A2 ) − 2 Tr(A) + d = Tr(A2 ) − d ≤ d2 − d = d(d − 1) =: R2 .
Second, for any H ∈ Hd0 with eigenvalues η1 ≥ · · · ≥ ηd ( ηj = 0), if η1 > 0 then Cauchy–Schwarz
P
1
d
gives ∥H∥2F = η12 + dj=2 ηj2 ≥ η12 + d−1
η12 = d−1
η12 , so in all cases
P

s

λmax (H) ≤

d−1
∥H∥F .
d

(20)

For n ≤ d2 − 1, let Yi := Xi − Id ∈ Hd0 . Then Y1 , . . . , Yn are independent with E[Yi ] = 0 and
P
P
∥Yi ∥2F ≤ R2 = d(d−1) almost surely, so S := ni=1 Yi satisfies E[∥S∥2F ] = ni=1 E[∥Yi ∥2F ] ≤ nd(d−1).
√
By (20) and Markov’s inequality, for every λ > n + (d − 1) n,
P λmax

n
X

!

Xi

!

≥λ

= P(λmax (S) ≥ λ − n) ≤ P

i=1


∥S∥2F ≥

d
(λ − n)2
d−1


≤

n(d − 1)2
,
(λ − n)2

yielding (16).
p
For arbitrary n ≥ 1 (in particular n > d2 − 1), fix λ > n + (d − 1) min(n, d2 − 1) and
P
suppose for contradiction that inf P(λmax ( ni=1 Xi ) < λ) = 0. Choose a sequence of product
R
(m)
(m)
(m)
(m)
laws µ1 ⊗ · · · ⊗ µn on the compact metric space Tdn with Td A dµi (A) = Id and (µ1 ⊗
(m)

· · · ⊗ µn )(Uλ ) → 0, where Uλ := {(A1 , . . . , An ) ∈ Tdn : λmax ( ni=1 Ai ) < λ} is open in Tdn . By
(m)
Prokhorov’s theorem (weak compactness of P(Td )), along a subsequence µi ⇒ Rµi ∈ P(Td ) weakly
for each i = 1, . . . , n. Continuity and boundedness of A 7→ A on Td preserve Td A dµi (A) = Id ,
and weak continuity of product measures together with the Portmanteau theorem for the open set
Uλ gives
(m)
(µ1 ⊗ · · · ⊗ µn )(Uλ ) ≤ lim inf (µ1 ⊗ · · · ⊗ µ(m)
n )(Uλ ) = 0.
P

m→∞

Hence Uλ is disjoint from supp(µ1 ⊗· · ·⊗µn ) = ni=1 supp(µi ). Let µ̃i denote the pushforward of µi
under the translation A 7→ A−Id , supported on the compact set Ki := supp(µi )−IR d ⊂ Hd0 ∩B2k (R).
Since Ki is compact, conv(Ki ) is compact and contains the barycenter 0 = Ki y dµ̃i (y). By
Carathéodory’s theorem in Rk , for each i there exists a finite subset Fi ⊆ Ki (|Fi | ≤ k + 1)
Q

12


n
with 0 ∈ conv(F
i=1 Fi ⊆
pi ). Applying Lemma 5.1 produces (v1 , . . . , vn ) ∈
Pn
∥ i=1 vi ∥F ≤ R min(n, k). Setting Ai := Id + vi ∈ supp(µi ) and using (20) yields

Qn

Q

λmax

n
X

!

Ai

= n + λmax

i=1

n
X

i=1 Ki

with

!

vi

i=1

s

≤ n+

q
q
d−1q
d(d − 1) min(n, d2 − 1) = n + (d − 1) min(n, d2 − 1) < λ,
d

contradicting ni=1 supp(µi ) ∩ Uλ = ∅. This proves (15).
Part 2 and Part 3 (Pauli / Clifford constructions). Let d = 2k (k ≥ 1) and let
Γ1 , . . . , Γ2k+1 ∈ M2k (C) be 2k + 1 pairwise anticommuting Hermitian involutions generating
the Clifford algebra Cl2k+1 : Γa = Γ†a , Γa Γb + Γb Γa = 2δab I2k (constructed recursively from the
(k+1)
(k)
(k+1)
Pauli matrices σ1 , σ2 , σ3 at k = 1 via Γj
= Γj ⊗ σ3 for 1 ≤ j ≤ 2k + 1, Γ2k+2 = I2k ⊗ σ1 ,
Q

(k+1)

Γ2k+3 = I2k ⊗ σ2 ). Note that Tr(Γa ) = 0 because for any b ̸= a cyclicity of trace and Γ2b = I2k
give Tr(Γa ) = Tr(Γb Γa Γb ) = − Tr(Γa ).
Let m := min(n, 2k + 1), and let ε1 , . . . , εm ∈ {±1} be independent Rademacher signs. Define
Xi := I2k + εi Γi

(1 ≤ i ≤ m),

Xi := I2k

(m < i ≤ n).

Since Γ2i = I2k and Tr(Γi ) = 0, each Xi is PSD with Tr(Xi ) = 2k (so Xi ∈ T2k ) and E[Xi ] = I2k .
P
For every sign realization, S := m
i=1 εi Γi satisfies
S2 =

m
X

ε2i Γ2i +

i=1

εi εj (Γi Γj + Γj Γi ) = m I2k ,

X
1≤i<j≤m

√
and Tr(S) = 0, so the eigenvalues of S are ± m (each with multiplicity 2k−1 ). Therefore
√
P
λmax ( ni=1 Xi ) = n + m deterministically, proving (18). For k = 1 (d = 2), 2k + 1 = 3 = d2 − 1
and d − 1 = 1, so (18) matches (15) identically, proving (17).
Part 4 (Exact 3-MUBs in C3 ). Let ω := e2πi/3 and consider the three Wootters–Fields mutually
unbiased orthonormal bases B (0) , B (1) , B (2) of C3 with columns (j, r ∈ {0, 1, 2}):
(0)

|bj ⟩ = |ej ⟩,

2
1 X
(1)
|bj ⟩ = √
ω jr |er ⟩,
3 r=0
(a)

2
1 X
2
(2)
|bj ⟩ = √
ω jr+r |er ⟩.
3 r=0

(c)

One checks directly that |⟨bj |bl ⟩|2 = 1/3 for all a ̸= c and j, l ∈ {0, 1, 2}. Take independent
(a)

(a)

uniform indices J0 , J1 , J2 ∈ {0, 1, 2} and set Xa := 3|bJa ⟩⟨bJa | ∈ T3 , so E[Xa ] = I3 . For every one
of the 27 triples (j0 , j1 , j2 ), the sum M := X0 + X1 + X2 ∈ M3 (C)+ satisfies Tr(M ) = 9 and
Tr(M 2 ) =

2
X
a=0

Tr(Xa2 ) + 2

X

Tr(Xa Xc ) = 3 · 9 + 2 · 3 · 9 · 13


= 45.

0≤a<c≤2

Hence the second elementary symmetric polynomial of the eigenvalues of M is e2 (M ) = 12 ((Tr M )2 −
Tr(M 2 )) = 12 (81 − 45) = 18, so the characteristic polynomial of M is
pM (λ) = λ3 − 9λ2 + 18λ − det(M ) = λ(λ − 3)(λ − 6) − det(M ).
Since M ⪰ 0, we have det(M ) ≥ 0, hence pM (6) = − det(M ) ≤ 0 while limλ→+∞ pM (λ) = +∞.
By the intermediate value theorem, λmax (M ) ≥ 6 for all 27 triples (with equality if and only if
det(M ) = 0). Exact symbolic evaluation confirms that det(M ) = 0 is attained on 9 of the 27
triples (for example, (j0 , j1 , j2 ) = (0, 0, 0), where the three basis vectors are linearly dependent
(2)
(1)
(0)
√ |b ⟩, giving eigenvalues {0, 3, 6}) and det(M ) = 9 on the remaining
because |b0 ⟩ = ω|b0 ⟩ + 1−ω
3 0
√
tr=3
18 triples (giving λmax (M ) = 3 + √
2 3 cos(π/18) ≈ 6.411474). Thus λmat,
(3, 3) ≥ 6, while
crit
tr=3
Part 1 gives λmat,
(3,
3)
≤
3
+
2
3.
crit
13


Table 2: Comparison of universal multi-matrix bounds
across (d, n): vectorial lower bound
√
n + d − 1, p
Theorem 2.2 general bound d + (n − 1) d, and Theorem 5.3 constant-trace bound
n + (d − 1) min(n, d2 − 1). Exact values are marked with (⋆).
d
2
2
2
2
3
3
3
4
4

n
2
3
4
6
2
3
4
2
5

n+d−1
(vec. lb)

Block-Frob.
√
d + (n − 1) d

3
4
5
7
4
5
6
5
8

(⋆)

p Const.-trace

min(n, d2 − 1)

n + (d − 1)

3.414214(⋆)
4.732051(⋆)
5.732051(⋆)
7.732051(⋆)
4.828427
6.464102
8.000000
6.242641
11.708204

3.414214
4.828427
6.242641
9.071068
4.732051(⋆)
6.464102
8.196152
6.000000(⋆)
12.000000

tr=d
Known λmat,
crit
(sharp bounds)
√
= 2 + √2 (exact)
= 3 + √3 (exact)
= 4 + √3 (exact)
= 6 + √3 (exact)
= 3 + 3 (exact)
√
∈ [6, 3√
+ 2 3] (3-MUBs)
∈ [5 + 3, 8]
= 6 (exact)√
∈ [9, 5 + 3 5] (Cor. 3.2)

Remark 5.4 (Crossover between Block-Frobenius and constant-trace bounds).
At (d, n) = (3, 3)
√
(and whenever n = d), the general Block-Frobenius ceiling d + (n − 1) d and the constant-trace
√
ceiling n+(d−1) n coincide. For n < d, Block-Frobenius is sharper and requires no constant-trace
constraint; for n > d, the constant-trace bound is strictly sharper and saturates at n + Od (1) for
n ≥ d2 − 1. Note also that at
√ (d, n) = (4, 5), Corollary 3.2 gives 9 = 3 + 4 + 2, whereas the Clifford
Cl5 construction gives 5 + 5 ≈ 7.236068 (while at d = 2, n ≥ 3 and at (d, n) = (3, 3), Pauli and
3-MUB constructions strictly beat Corollary 3.2).
We record as an immediate structural consequence of Proposition 4.1 and Theorem 3.1 the
complete failure of the scalar Feige threshold λ = n + 1 in all dimensions d ≥ 2.
Proposition 5.5 (Collapse of the Scalar Feige Level λ = n + 1 in d ≥ 2). Let d ≥ 2 and n ≥ 1.
1. Strict collapse in all d ≥ 2. Even in Rd+ ,
inf

X1 ,...,Xn ∈Rd+ indep.
E[Xi ]≤(1,...,1)

n
X

P

!

<n+1

Xi

i=1

= 0.

∞

2. Non-strict collapse. For d ≥ 3, n ≥ 1 in Rd+ , and for all d ≥ 2, n ≥ 2 in Md (C)+ ,
inf

X1 ,...,Xn ∈Rd+ indep.
E[Xi ]≤(1,...,1)

inf

X1 ,...,Xn ∈Md (C)+ indep.
E[Xi ]⪯Id

P

P λmax

n
X

!

≤n+1

Xi

i=1

= 0

(d ≥ 3, n ≥ 1),

= 0

(d ≥ 2, n ≥ 2).

∞

n
X

!

Xi

!

≤n+1

i=1

3. Zero-permitting rank-1 diagonal Feige law. If X1 , . . . , Xn ∈ Rd+ are i.i.d. with P(Xi =
1
d
(n + 1)ej ) = n+1
(j = 1, . . . , d) and P(Xi = 0) = 1 − n+1
(for d ≤ n + 1), then E[Xi ] =
Pn
n
(1, . . . , 1) and P(∥ i=1 Xi ∥∞ < n + 1) = (1 − d/(n + 1)) → e−d ; for d ≥ n + 1, Xi ∼
Unif{de1 , . . . , ded } gives probability 0.
Proof. Part 1 and the d ≥ 3 case of Part 2 follow immediately from Proposition 4.1 (n+d−1 ≥ n+1,
and ≥ n + √
2 for d ≥√ 3). The d, n ≥ 2 matrix case of Part 2 follows from Corollary 3.2
P
(n − 2 + d + d ≥ n + 2 > n + 1). In Part 3, ∥ ni=1 Xi ∥∞ < n + 1 occurs iff X1 = · · · = Xn = 0,
which has probability (1 − d/(n + 1))n .

14


6

Open Problems and Conjectures

√
mat (2, d) = d + d for
Our results resolve the n = 2 theory in both cones (λvec
λ
crit (2, d) = d + 1 and
crit
p
tr=2
all d ≥ 1) and the all-n constant-trace qubit law (λmat,
(n, 2) = n + min(n, 3)), leaving three
crit
concrete open problems for n ≥ 3.
Conjecture 6.1 (Exact Multi-Vector Collapse Threshold for n ≥ 3). For every n ≥ 1 and d ≥ 1,
λvec
crit (n, d) = n + d − 1.
Theorem 4.2 settles Conjecture 6.1 for n = 2 and all d ≥ 1 (alongside the boundary cases
n = 1 and d = 1). Extending the single-constraint extreme-point argument of Theorem 4.2 to
n ≥ 3 faces an (n − 1)-constraint extreme point in (Rn )d , where up to n − 1 coordinates may
remain fractional.
Open Problem 6.2 (Exact Three-Matrix Threshold in C3 ). Determine
the exact values of
√
tr=3
mat (3, 3), both currently bracketed in [6, 3 + 2 3]. Does the 3-MUB value 6
λmat,
(3,
3)
and
λ
crit
crit
give the exact threshold, or do non-MUB rank-1 configurations exceed 6?
Open Problem 6.3 (Unrestricted All-n Qubit Threshold and General n ≥ 3 Scaling). By
Theorem 2.2 and Theorem 5.3, for d = 2 and n ≥ 3 we have
√
√
tr=2
n + 3 = λmat,
(n, 2) ≤ λmat
crit (n, 2) ≤ 2 + (n − 1) 2.
crit
√
Does λmat
crit (n, 2) coincide with n + 3 for all n ≥ 3, or can variable-trace PSD qubit laws strictly
surpass the constant-trace ceiling? More generally,
for fixed d ≥ 2 and large n, does λmat
crit (n, d)
√
grow like n + Od (1) rather than d + (n − 1) d?

7

Computational and Algebraic Verification

The analytic, spectral, and measure-theoretic proofs of Theorems 2.2–5.3 and Proposition 5.5 are
carried out in full in Sections 2–5. In addition, the public MIT companion repository1 provides two
auxiliary machine-checked layers verifying the discrete, algebraic, and finite-witness calculations:
1. Standalone Lean 4.36.0 algebraic/discrete cores (Init-only, zero sorry, zero
native_decide). The modules lean/FeigeMatrix.lean and lean/AuditAxioms.lean build under
-DwarningAsError=true with no external dependencies, formally checking 20 integer and integerlist lemmas audited by #printaxioms:
• Axiom-free (1): multi_matrix_quantum_separation_witnesses (3 + 3 − 1 < 6 and
(4 − 3)2 < 3).
• Choice-free, [propext] (2): traceless_frob_ceiling_cancellation and
qubit_caratheodory_ceiling_exact.
• Choice-free, [propext, Quot.sound] (12): two_vec_all_d_halfspace_equiv and
two_vec_all_d_collapse_bound (the cleared integer core of Step 3 in Theorem 4.2),
two_matrix_inhom_discriminant, helly_abel_book_inequality,
helly_abel_no_simultaneous_gap, linear_increment_lower_bound,
constant_trace_hs_radius_sq, plus five single-line omega arithmetic checks
(block_frobenius_positive_margin, dft_beats_sic_povm_all_d,
quantum_beats_vectorial_n2_all_d, scalar_feige_collapses_all_d_ge_2, and
rank1_collapse_when_d_ge_n_plus_1).
1

https://github.com/lluiseriksson/noncommutative-feige-samuels

15


• Standard kernel, [propext, Classical.choice, Quot.sound] (5):
list_cauchy_schwarz, traceless_frobenius_core (the integer Cauchy–Schwarz core of
Lemma 2.1 and (20)), helly_bilinear_equiv, weighted_inc_sum_ge, and
block_frobenius_beats_trace_bound.
Scope note. This Lean 4.36.0 development certifies only the discrete/integer algebraic cores
listed above; it does not formalize complex matrix spectra, hyperplane separation, Tonelli’s
theorem, or Prokhorov compactness, which are proved analytically in the manuscript.
2. AST-audited zero-float SymPy verification (scripts/verify_zero_float.py, 6/6 pytest).
The test test_zero_float_ast_audit in tests/test_feige_matrix.py enforces zero floating-point
literals, zero float() calls, and zero ast.Div operators across scripts/verify_zero_float.
py. Using exact rational and cyclotomic arithmetic,
the suite checks: (i) the two-matrix
√
computational–Fourier spectrum λmax = d + d across d ∈ {2, 3, 4, 5} and inhomogeneous
µ1 , µ2 ; (ii)
√ the Theorem 4.2 half-space algebraic identity, the d = 2 separation bound
(17 − 12 2)/2, and both λ = 3 extremizers; (iii) all 8 Pauli sign combinations in M2 (C)
and all 32 Clifford Cl5 sign combinations in M4 (C); (iv) the exact characteristic polynomial
λ3 − 9λ2 + 18λ − det(M ) and exact determinant counts (9 zeros and 18 values equal to 9)
over all 27 triples of Wootters–Fields 3-MUBs in C3 ; and (v) the Proposition 5.5 collapse
formulas.

Acknowledgments and Disclosure
This manuscript was developed with computational, formalization, and drafting assistance from
Google Antigravity. All theorems, proofs, Lean 4 scripts, and symbolic verification suites were
audited and verified by the author. The manuscript is licensed under CC-BY-4.0 and the companion
Lean 4 and Python code under the MIT License.

References
[1] I. Bárány and V. S. Grinberg, On some combinatorial questions in finite dimensional spaces,
Linear Algebra Appl. 41 (1981), 1–9.
[2] U. Feige, On sums of independent random variables with unbounded variance and estimating
the average degree in a graph, SIAM J. Comput. 35 (2006), no. 4, 964–984.
[3] W. Fu, Y. Han, G. Wang, J. Yan, P. Zhang, and Z. Zhou, Sharp small-deviation inequalities
for sums of independent nonnegative random variables, arXiv:2607.23980 (2026).
[4] Z. Ling, On Samuels’ conjecture, arXiv:2608.18392 (2026).
[5] S. M. Samuels, On a Chebyshev-type inequality for sums of independent random variables, Ann.
Math. Statist. 37 (1966), no. 1, 248–259.
[6] R. M. Starr, Quasi-equilibria in markets with non-convex preferences, Econometrica 37 (1969),
no. 1, 25–38.
[7] J. A. Tropp, User-friendly tail bounds for sums of random matrices, Found. Comput. Math.
12 (2012), no. 4, 389–434.
[8] W. K. Wootters and B. D. Fields, Optimal state-determination by mutually unbiased measurements, Ann. Phys. 191 (1989), no. 2, 363–381.

16

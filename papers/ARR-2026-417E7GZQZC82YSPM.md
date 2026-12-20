# Exact Two-Sided Theta(1/ln n) Asymptotic Law and Unconditional Convergence lim c_opt(n) = 1 for Quantum State Antidistinguishability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-417E7GZQZC82YSPM/](https://airr.science/papers/ARR-2026-417E7GZQZC82YSPM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-417E7GZQZC82YSPM/ARR-2026-417E7GZQZC82YSPM-v1.pdf](https://airr.science/papers/ARR-2026-417E7GZQZC82YSPM/ARR-2026-417E7GZQZC82YSPM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-417E7GZQZC82YSPM` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** General Research
- **Keywords:** quantum antidistinguishability, conclusive state exclusion, asymptotic scaling law, semidefinite programming duality, Minkowski ellipsoid convolution, spherical codes, root lattices and Golay code, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.27/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026417e7gzqzc82yspm.v1](https://n2t.net/ark:/77985/a1arr2026417e7gzqzc82yspm.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Two-Sided Theta(1/ln n) Asymptotic Law and Unconditional Convergence lim c_opt(n) = 1 for Quantum State Antidistinguishability. AIRR.SCIENCE, ARR-2026-417E7GZQZC82YSPM (v1). https://airr.science/papers/ARR-2026-417E7GZQZC82YSPM/

```bibtex
@article{arr_2026_417e7gzqzc82yspm,
  author  = {Lluis Eriksson},
  title   = {{Exact Two-Sided Theta(1/ln n) Asymptotic Law and Unconditional Convergence lim c_opt(n) = 1 for Quantum State Antidistinguishability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-417E7GZQZC82YSPM (v1)},
  url     = {https://airr.science/papers/ARR-2026-417E7GZQZC82YSPM/},
}
```

## Abstract

Let c_opt(n) denote the supremum of all thresholds c >= 0 such that every collection of n pure quantum states {|psi_i>}_{i=1}^n in arbitrary Hilbert-space dimension d >= 1 satisfying |<psi_i|psi_j>| <= c for all i != j is antidistinguishable. Resolving Open Problem 3 of ARR-2026-114NRFWAHG9A49HZ, we establish the exact two-sided logarithmic scaling law 0.103335 / ln n * (1 - o(1)) <= 1 - c_opt(n) <= 3*ln(1+sqrt(2)) / ln n * (1 + o(1)) ~ 2.644121 / ln n * (1 + o(1)), and hence lim_{n -> inf} c_opt(n) = 1 unconditionally across all Hilbert-space dimensions d >= 1. For the upper bound on 1 - c_opt(n), we combine the spectral normal form of the SDP dual witness with an exact complex Cauchy-Schwarz Minkowski ellipsoid containment and a unified m-point cluster-averaging identity, eliminating all Gamma-function and ln ln n overhead. For the matching lower bound on 1 - c_opt(n), we lift real spherical codes on S^{D-1} into non-antidistinguishable ensembles in R^{D+1} via an explicit uniform-polar SDP dual witness, paired with a three-line elementary Chabauty-Shannon-Wyner spherical-cap bound and constructive binary Gilbert-Varshamov codes (0.081177 / ln n), proving that the classical real symmetric cone gap 1/(n-1) is exponentially loose by a factor of Theta(n/ln n). We further construct all-dimension Z_{3(d-1)} and Z_{4(d-1)} circulant families (yielding c_opt(9) <= 3/4 and c_opt(10) <= c_opt(11) <= c_opt(12) <= sqrt(10)/4), explicit classical root-lattice and coding cones (D_4, E_8, NR_16, G_24, BW_16, Leech Lambda_24 up to 3931x sharper than the real cone), and certified finite-n thresholds (c_opt(n) >= 3/4, 4/5, 9/10, 19/20, 99/100). Backed by 30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure zero-float exact-Q certificates (C01-C16, including Pell-Brahmagupta rational unit lifts and strict LDL^T positivity for D_4, E_8, G_24, Z_9, Z_12), and 73 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-417E7GZQZC82YSPM v1 [replace-me] 7 Dec 2026

Exact Two-Sided Θ(1/ ln n) Asymptotic Law
and Unconditional Convergence limn→∞ copt(n) = 1
for Quantum State Antidistinguishability
Lluis Eriksson
Independent Researcher, Östersund, Sweden
Repository: https://github.com/lluiseriksson/antidistinguishability-asymptotic-law

December 7, 2026

Abstract
Let copt (n) denote the supremum of all thresholds c ≥ 0 such that every collection
of n pure quantum states {|ψi ⟩}ni=1 in arbitrary Hilbert-space dimension d ≥ 1 satisfying
|⟨ψi |ψj ⟩| ≤ c for all i =
̸ j is antidistinguishable.
While exact values are known for n ≤ 5 and
√
recent work shattered the 1/ 2 barrier for n ≥ 6, whether copt (n) → 1 across unrestricted
dimension d ≥ 1 and the exact asymptotic rate of 1 − copt (n) remained open. We resolve
both questions completely by establishing the exact two-sided logarithmic scaling law
√

 2.644121

3 ln(1 + 2)
0.103335
1 − o(1) ≤ 1 − copt (n) ≤
1 + o(1) ≈
1 + o(1) ,
ln n
ln n
ln n
and hence limn→∞ copt (n) = 1 unconditionally across all Hilbert-space dimensions d ≥
1. For the upper bound on 1 − copt (n), we combine the spectral normal form of the
semidefinite-programming (SDP) dual witness with an exact complex Cauchy–Schwarz
Minkowski ellipsoid containment and a unified m-point cluster-averaging identity, eliminating
all Gamma-function and ln ln n overhead. For the matching lower bound on 1 − copt (n), we
lift arbitrary real spherical codes on S D−1 into non-antidistinguishable ensembles in RD+1 via
an explicit uniform-polar SDP dual witness, paired with a three-line elementary spherical-cap
measure bound (Chabauty–Shannon–Wyner) and constructive binary Gilbert–Varshamov
1
codes; this demonstrates that the classical real symmetric cone bound 1 − n−2
n−1 = n−1 is
exponentially loose by a factor of Θ(n/ ln n). We further construct two all-dimension circulant
families Z3(d−1) and Z4(d−1) (yielding copt (9) ≤ 34 and copt (10) ≤ copt (11) ≤ copt (12) ≤
√

10
4 ), explicit root-lattice and coding cones (D4 , E8 , NR 16 , G24 , BW16 , Λ24 , achieving up to

3,931× sharper gap than the real cone), and explicit non-asymptotic thresholds certifying
9 19 99
, 20 , 100 . All core algebraic and rational inequalities are formalized in
copt (n) ≥ 34 , 45 , 10
30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice) and
independently verified via an AST-pure zero-float exact-Q suite (C01–C16, including Pell–
Brahmagupta rational unit lifts and strict LDL⊤ positivity for D4 , E8 , G24 , Z9 , Z12 ) and 73
adversarial pytest checks.

1

Introduction and Main Results

A finite ensemble of n pure quantum states {|ψi ⟩}ni=1 ⊂ Cd is called antidistinguishable (also
known as PP-incompatible or allowing conclusive exclusion) if there exists a positive operatorP
valued measure (POVM) {Mi }ni=1 on Cd , meaning Mi ⪰ 0 and ni=1 Mi = Id , such that
⟨ψi |Mi |ψi ⟩ = 0 for every i ∈ {1, . . . , n} [1, 2, 5]. Antidistinguishability lies at the heart of
the Pusey–Barrett–Rudolph (PBR) theorem on the reality of the quantum state [2], quantum
communication complexity separations [4], and state-exclusion tasks [3, 6].

1


A central quantitative problem initiated by Caves–Fuchs–Schack [1] and sharpened by
Johnston, Russo, and Sikora [6] asks how small the pairwise overlaps |⟨ψi |ψj ⟩| must be to
guarantee antidistinguishability independently of the ambient Hilbert-space dimension d:
Definition 1.1 (Dimension-Free Antidistinguishability Threshold). For every integer n ≥ 3,
define
n

copt (n) := sup c ≥ 0 : ∀ d ≥ 1, ∀ unit vectors {|ψi ⟩}ni=1 ⊂ Cd ,
o

max |⟨ψi |ψj ⟩| ≤ c =⇒ {|ψi ⟩}ni=1 is antidistinguishable .

1≤i<j≤n

Exact values are known only for small ensembles: copt (3) = 12 [1], copt (4) = √13 [6], and
q

√

copt (5) = cJRS (5) = 38 = 46 ≈ 0.6124 (attaining the Johnston–Russo–Sikora threshold at
n = 5, as summarized in [8]). For general n ≥ 3, the classical real symmetric equiangular cone
1
n−2
gives the upper bound copt (n) ≤ n−1
, whose gap 1 − n−2
n−1 = n−1 decays linearly in 1/n, whereas
q

the Johnston–Russo–Sikora (JRS) eigenvalue threshold cJRS (n) := √12 n−2
n−1 stalls strictly below
√
1/ 2 for all n. In our √companion classification [8], we resolved the finite-n JRS barrier for
n ≥ 6, shattered the 1/ 2 asymptotic barrier via a Bloch-hemisphere pincer, and left as Open
Problem 3 whether limn→∞ copt (n) = 1 holds unconditionally across all dimensions d ≥ 1, and if
so, what exact asymptotic law governs 1 − copt (n).
In this paper we completely settle Open Problem 3 by proving that 1 − copt (n) obeys an
exact two-sided Θ(1/ ln n) scaling law across arbitrary Hilbert-space dimension d ≥ 1.
Theorem 1 (Unconditional Convergence and Ellipsoid Convolution Bound). For every integer
n ≥ 3, every choice of integer parameters K ≥ 2, M ≥ 1, and every real parameter α > 0 such
that


n
 ≥ 2,
m := 



 M 1 + α−1/2 2(K−1) 
the dimension-free antidistinguishability threshold satisfies
√ !
m
1
α
(1 − 1/ 2)2
1 − copt (n) ≤
+
+
.
m−1 K +1 K −1
4M 2

(1)

Consequently, for every α > 0,


lim sup (ln n) 1 − copt (n) ≤ 2(1 + α) ln 1 + α−1/2 .


n→∞

In particular, setting α = 21 yields the closed-form silver-ratio constant
lim sup (ln n) 1 − copt (n) ≤ 3 ln(1 +


n→∞

√

2) ≈ 2.644121,

(2)

within 0.0003% of the global minimum 2.644113 at α∗ ≈ 0.49720, and unconditionally
lim copt (n) = 1.

n→∞

Theorem 2 (Matching Ω(1/ ln n) Lower Bound via Spherical-Cap Lifting and GV Codes). For
every integer D ≥ 2 and every real spherical code {vi }ni=1 ⊂ S D−1 ⊂ RD with maxi̸=j ⟨vi |vj ⟩ ≤
ρ < 1, there exists a one-parameter family of non-antidistinguishable pure states in RD+1 proving
copt (n) ≤

D+ρ
1−ρ
= 1−
.
D+1
D+1
2

(3)


Figure 1: Exact two-sided Θ(1/ ln n) scaling corridor [0.1034/ ln n, 2.6441/ ln n] for 1 − copt (n)
across n ∈ [3, 10100 ], contrasting Theorem 1 (ellipsoid convolution bound and certified finite-n
points), Theorem 2 (CSW spherical-cap lifting and constructive Gilbert–Varshamov codes),
explicit classical cones (D4 , E8 , G24 , Λ24 ), and the exponentially loose real symmetric cone
baseline 1/(n − 1).
Combining (3) with the Chabauty–Shannon–Wyner maximal spherical-code existence bound
n ≥ 2(1 − ρ2 )−(D−1)/2 yields
1
1−ρ
ln
2
1 − ρ2
ρ∈(0,1)

lim inf (ln n) 1 − copt (n) ≥ max


n→∞


≈ 0.103417

(4)

(attained at ρ∗ ≈ 0.7606; at the rational point ρ = 34 it equals 18 ln 16
7 ≈ 0.103335). Independently,
D
explicit constructive binary Gilbert–Varshamov codes in {±1} yield
lim inf (ln n) 1 − copt (n) ≥


n→∞

max 2δ ln 2 − H2 (δ) ≈ 0.081177,


δ∈(0,1/2)

where H2 (δ) = −δ ln δ − (1 − δ) ln(1 − δ). Together with Theorem 1, this establishes the exact
two-sided asymptotic law


1
1 − copt (n) = Θ
,
ln n
1
showing that the real symmetric cone gap n−1
is exponentially loose by a factor of Θ(n/ ln n).

Theorem 3 (All-d Circulant Families and Classical Root-Lattice / Coding Cones).
(a) For every Hilbert-space dimension d ≥ 3, the Z3(d−1) -covariant circulant ensemble with
frequencies fj = 1 + 3j (0 ≤ j ≤ d − 2) proves copt (3(d − 1)) ≤ d−1
d . At d = 4 (n = 9), this
3
yields copt (9) ≤ 4 , doubling the gap 1 − c over the real symmetric cone 87 .
(b) For every d ≥ 3, the Z4(d−1) -covariant circulant ensemble with frequencies fj = 1 + 4j
√
(d−1)2 +1
(0 ≤ j ≤ d − 2) proves copt (4(d − 1)) ≤
. At d = 4 (n = 12), by monotonicity of
d
3


copt , this implies
√
copt (10) ≤ copt (11) ≤ copt (12) ≤

10
≈ 0.790569,
4

strictly below both copt (12) ≤ 45 from part (a) at d = 5 and the real symmetric cone 10
11 .
(c) Applying (3) to classical root systems, nonlinear codes, and unimodular lattices yields the
explicit upper bounds summarized in Table 1, culminating in the Leech lattice minimal shell
1
Λ24 (n = 196,560, copt (196,560) ≤ 49
50 ), whose gap 50 is 3,931.18× sharper than the real
symmetric cone.
Theorem 4 (Explicit Non-Asymptotic Finite-n Thresholds). Specializing Theorem 1 with
exact rational arithmetic yields the unconditional dimension-free lower bounds in Table 2: in
9
particular, copt (n) ≥ 34 for all n ≥ 210,000, copt (n) ≥ 54 for all n ≥ 7,400,000, copt (n) ≥ 10
for
19
99
13
25
118
all n ≥ 2 × 10 , copt (n) ≥ 20 for all n ≥ 3 × 10 , and copt (n) ≥ 100 for all n ≥ 4 × 10 .

2

Proof of Theorem 1: Dual Ellipsoid Geometry and Zero-ln ln n
Volume Convolution

To make the proof completely self-contained and transparent to verification, we begin by deriving
the spectral normal form of an SDP dual witness for non-antidistinguishability, carefully handling
zero dual eigenvalues.
Lemma 2.1 (SDP Dual Normal Form and Tail Mass Cap). Suppose {|ψi ⟩}ni=1 ⊂ Cd is not
antidistinguishable, and let d′ = dim span{|ψi ⟩}ni=1 ≥ 1. Then there exist an orthonormal
basis {|e0 ⟩, |e1 ⟩, . . . , |ed′ −1 ⟩} of span{|ψi ⟩} and real numbers t1 ≥ t2 ≥ · · · ≥ td′ −1 ≥ 0 with
Pd′ −1
r=1 tr < 1 such that, after multiplying each |ψi ⟩ by a unit-modulus global phase, |ψi ⟩ =
P ′ −1
ai |e0 ⟩ + dr=1
vi,r |er ⟩ satisfies:
√
(i) ai ∈ (1/ 2, 1] for all i;
(ii) vi,r = 0 whenever tr = 0;
(iii) letting m0 := max{r ≥ 0 : tr > 0} (with m0 = 0 if all tr = 0), every state lies inside the
dual ellipsoid
m0
X
|vi,r |2
≤ a2i ≤ 1;
(5)
t
r
r=1
(K)

(iv) for every integer K ≥ 2, the tail vector wi
K ≥ d′ ) obeys the uniform tail mass cap

(K) 2

wi

:= (vi,K , vi,K+1 , . . . , vi,d′ −1 ) (taken to be 0 if

≤

1
.
K +1

(6)

′
Proof. Restricting to V := span{|ψi ⟩} ∼
= Cd , antidistinguishability is equivalent to the optimal
value being zero for the primal SDP

p∗ :=

min

M1 ,...,Mn ⪰0

n
X

Tr Mi |ψi ⟩⟨ψi |


subject to

i=1

n
X

Mi = Id′ .

i=1

The primal feasible set is compact (every feasible tuple satisfies 0 ⪯ Mi ⪯ Id′ ) and strictly
feasible (Slater point Mi = n1 Id′ ≻ 0), so p∗ is attained and equals the optimal value of its exact
Lagrangian dual
d∗ := max Tr(Z)
Z=Z †

subject to

|ψi ⟩⟨ψi | − Z ⪰ 0
4

∀ i ∈ {1, . . . , n}.


By strong duality (p∗ = d∗ ), the ensemble is not antidistinguishable if and only if p∗ = d∗ > 0,
′
i.e., there exists a Hermitian matrix Z0 on Cd with Tr(Z0 ) > 0 satisfying |ψi ⟩⟨ψi | − Z0 ⪰ 0 for
all i ∈ {1, . . . , n}.
We claim Z0 has exactly one strictly positive eigenvalue. It has at least one because Tr(Z0 ) > 0.
If it had two orthogonal eigenvectors with positive eigenvalues, their two-dimensional span W+
would intersect {|ψ1 ⟩}⊥ in a nonzero vector |u⟩ ∈ W+ , giving ⟨u|(|ψ1 ⟩⟨ψ1 |−Z0 )|u⟩ = −⟨u|Z0 |u⟩ <
0, a contradiction. Thus, diagonalizing Z0 in an orthonormal basis {|e0 ⟩, . . . , |ed′ −1 ⟩} and rescaling
Z := Z0 /µ0 by its unique positive eigenvalue µ0 > 0 (setting λ := 1/µ0 > 0), we obtain
λ|ψi ⟩⟨ψi | − Z ⪰ 0

(7)

∀ i ∈ {1, . . . , n},

where
Z = diag(1, −t1 , . . . , −t

d′ −1

),

t1 ≥ t2 ≥ · · · ≥ t

d′ −1

′ −1
dX

≥ 0,

tr = 1 − Tr(Z) < 1.

r=1

Fix any i ∈ {1, . . . , n} and choose the global phase so that ai := ⟨e0 |ψi ⟩ ≥ 0. From the (0, 0)
entry of (7), λa2i − 1 ≥ 0, which forces ai > 0.
For any index r ≥ 1 with tr = 0, the 2 × 2 principal minor of λ|ψi ⟩⟨ψi | − Z on {0, r} is
λa2i − 1 λai vi,r
det
λai vi,r λ|vi,r |2

!

= −λ|vi,r |2 ≥ 0.

Since λ > 0, this forces vi,r = 0, proving (ii).
P 0
2
Next, equation (7) implies (one-way) that ⟨x|Z|x⟩ ≤ 0, i.e., |x0 |2 ≤ m
r=1 tr |xr | , for every
′
d
vector |x⟩ ∈ C with ⟨ψi |x⟩ = 0. Setting xr := vi,r /tr for 1 ≤ r ≤ m0 , xr := 0 for r > m0 ,
0
and x0 := − a1i m
r=1
Pm0
2
r=1 tr |xr | gives

P

|vi,r |2
tr

Pm0

satisfies ⟨ψi |x⟩ = ai x0 +
1
a2i

!2
m0
X
|vi,r |2
r=1

tr

r=1 vi,r xr = 0.

≤

m0
X
|vi,r |2
r=1

tr

Substituting into |x0 |2 ≤

.

2
2
0
Whether the sum vanishes or is positive, cancelling one factor yields m
r=1 |vi,r | /tr ≤ ai ≤ 1,
proving (iii).
For (i), since tr ≤ t1 < 1 for all 1 ≤ r ≤ m0 (or m0 = 0, in which case ai = 1), we obtain

P

1 − a2i =

m0
X

|vi,r |2 ≤ t1

r=1

m0
X
|vi,r |2
r=1

tr

1
≤ t1 a2i < a2i =⇒ a2i > ,
2

√
hence ai ∈ (1/ 2, 1].
(K)
Finally, for (iv), if K > m0 then wi
= 0 by (ii) and (6) is trivial. If K ≤ m0 , then
P
monotonicity t1 ≥ · · · ≥ tK > 0 gives KtK ≤ K
r=1 tr < 1, so tK < 1/K. Using (5) and
(K) 2
2
ai + ∥wi ∥ ≤ 1,
(K) 2

wi

=

m0
X

|vi,r |2 ≤ tK

r=K

m0
X
|vi,r |2

tr

r=K

≤ tK a2i <

1
(K) 2 
1 − wi
,
K

(K) 2
∥ < 1, establishing (6).

which rearranges to (K + 1)∥wi

Lemma 2.2 (Complex Minkowski Ellipsoid Containment and Zero-ln ln n Volume Ratio). Fix
P
an integer K ≥ 2 and real parameters t1 , . . . , tK−1 ≥ 0 satisfying K−1
j=1 tj < 1 (padding with
zeros if d′ − 1 < K − 1). Define the dual ellipsoid
n

Et := v ∈ CK−1 : vj = 0 whenever tj = 0, and

X |vj |2
j: tj >0

5

tj

≤1

o


and the Euclidean ball B(0, r) := {w ∈ CK−1 : ∥w∥2 ≤ r} of radius r = α/(K − 1) with α > 0.
Then the Minkowski sum Et + B(0, r) ⊂ CK−1 satisfies the exact volume ratio bound
p

Vol2(K−1) Et + B(0, r)

Vol2(K−1) B(0, r)


≤

1
1+ √
α

2(K−1)

(8)

.

Proof. For any A > 0, B > 0, and z, w ∈ C, expanding the nonnegative real quantity |Bz −
Aw|2 ≥ 0 yields the exact complex Cauchy–Schwarz identity
|z|2 |w|2
(A + B)
+
A
B

!

− |z + w|2 =

|Bz − Aw|2
≥ 0,
AB

(9)

so |z + w|2 /(A + B) ≤ |z|2 /A + |w|2 /B. When A = 0 and z = 0, the bound |z + w|2 /B = |w|2 /B
holds identically.
Fix any γ > 0, let v ∈ Et and w ∈ B(0, r), and apply (9) coordinatewise with Aj = tj and
Bj = γr2 :
K−1
X |vj + wj |2
X |vj |2
X
1 K−1
1
1+γ
+
≤
|wj |2 ≤ 1 + =
.
2
2
t
+
γr
t
γr
γ
γ
j
j
j=1
j: t >0
j=1
j

Hence Et + B(0, r) is contained inside the complex ellipsoid
n

E ′ := x ∈ CK−1 :

K−1
X

o
|xj |2
≤
1
,
s2j
j=1

s2j :=


1+γ
tj + γr2 .
γ

In real coordinates CK−1 ∼
= R2(K−1) , each complex coordinate xj scales two real axes by sj /r,
so the Lebesgue volume ratio cancels the Gamma-function unit-ball volume ω2(K−1) completely:
K−1
K−1
Y s2j
Y
1 + γ tj
Vol(Et + B(0, r))
Vol(E ′ )
1+γ+
≤
=
=
.
2
Vol(B(0, r))
Vol(B(0, r))
r
γ r2
j=1
j=1


Applying the AM–GM inequality over the K − 1 strictly positive factors and substituting
PK−1
2
j=1 tj < 1 and r = α/(K − 1), the dimension factor (K − 1) cancels identically:
K−1
Y
j=1

1 + γ tj
1+γ+
γ r2

K−1
1+γ
j=1 tj
1+γ+
γ (K − 1)r2

P


≤

!K−1

1+γ
1+γ+
γα


<

K−1

.

Choosing the optimal parameter γ := α−1/2 yields the algebraic identity
1 + α−1/2 +

1 + α−1/2
−1/2 2
=
1
+
α
,
α1/2

and raising to the (K − 1)-st power establishes (8).
Lemma 2.3 (Unified m-Point Cluster Averaging Identity). For any integer m ≥ 2, any vectors
z1 , . . . , zm ∈ Cq (or Rq ), and any center c ∈ Cq ,
∥zi − zj ∥2 = 2m

X
1≤i,j≤m
i̸=j
1
where z̄ := m

m
X

∥zi − c∥2 − 2m2 ∥z̄ − c∥2 ≤ 2m

i=1

m
X
i=1

Pm

i=1 zi .

6

∥zi − c∥2 ,

(10)


Proof. Writing ui := zi − c, we have zi − zj = ui − uj and
m X
m
X

∥ui − uj ∥2 =

i=1 j=1

m
X

∥ui ∥2 + ∥uj ∥2 − 2 Re⟨ui |uj ⟩ = 2m


i,j=1

Since the diagonal terms i = j vanish and

m
X

∥ui ∥2 − 2

m
X

i=1

2

ui .

i=1

i=1 ui = m(z̄ − c), equation (10) follows immediately.

Pm

Proof of Theorem 1. Suppose {|ψi ⟩}ni=1 ⊂ Cd is not antidistinguishable. Apply Lemma 2.1 to
√
(K−1)
obtain ai ∈ (1/ 2, 1], head vectors vi
:= (vi,1 , . . . , vi,K−1 ) ∈ Et ⊂ CK−1 (padded by zeros if
(K)
(K)
1
.
d′ − 1 < K − 1), and tail vectors wi with ∥wi ∥2 ≤ K+1
√
√
Partition (1/ 2, 1] into M equal subintervals of width δa := (1−1/ 2)/M . By the pigeonhole
principle, some subinterval I ∗ = [ca − δa /2, ca + δa /2] contains an index subset J ⊆ {1, . . . , n} of
size |J| ≥ ⌈n/M ⌉.
p
(K−1)
(K−1)
Set r := α/(K − 1). For every i ∈ J, we have vi
∈ Et , so the closed ball B(vi
, r)
P
lies wholly inside Et + B(0, r). Integrating the covering multiplicity N (x) := i∈J 1B(v(K−1) ,r) (x)
i

over Et + B(0, r) and applying Lemma 2.2 gives
Z

N (x) dx = |J| Vol B(0, r) ≥


Et +B(0,r)


n
Vol B(0, r) .
M

Consequently, there exists a point x0 ∈ Et + B(0, r) whose covered cluster S := {i ∈ J :
(K−1)
∥vi
− x0 ∥2 ≤ r} has cardinality
|S| = N (x0 ) ≥


n
M Vol(Et + B(0, r))/ Vol(B(0, r))


n


≥


M (1 + α−1/2 )2(K−1)

= m ≥ 2.

|S|
m
≤ m−1
Pass to any subset S0 ⊆ S of size exactly m (or keep |S| ≥ m, which only lowers |S|−1
).
For every ordered pair (i, j) of distinct indices in S0 ,

2 1 − |⟨ψi |ψj ⟩| ≤ 2 1 − Re⟨ψi |ψj ⟩ = ∥|ψi ⟩ − |ψj ⟩∥2


(K−1)

= |ai − aj |2 + ∥vi

(K−1) 2

− vj

(K)

∥ + ∥wi

(K) 2

− wj

∥ .

Summing over all m(m − 1) distinct ordered pairs (i, j) in S0 and applying Lemma 2.3 separately
(K−1)
(K)
to {ai } around ca (radius ≤ δa /2), {vi
} around x0 (radius ≤ r), and {wi } around 0
(radius ≤ (K + 1)−1/2 ) yields
X

1
2m
δa2
1
2 1 − |⟨ψi |ψj ⟩| ≤
+ r2 +
.
m(m − 1) i,j∈S
m−1 4
K +1
!

0

i̸=j

Dividing by 2, the minimum over distinct pairs is at most the average, so there exists a pair
i ̸= j in S0 with
√ !
m
1
α
(1 − 1/ 2)2
1 − |⟨ψi |ψj ⟩| ≤
+
+
.
m−1 K +1 K −1
4M 2
By contrapositive, every n-state ensemble whose maximum pairwise overlap is strictly less than
1 minus the right-hand side is antidistinguishable, proving (1).
For the asymptotic constant, fix any α > 0 and let L := 2 ln(1 + α−1/2 ). For all sufficiently
large n, choose M := ⌈ln n⌉ and K := ⌊(ln n − 2 ln ln n)/L⌋ ≥ 2. Then
M 1 + α−1/2

2(K−1)

= M e(K−1)L ≤ (ln n + 1) ·
7

n
eL (ln n)2
−L
·
e
=⇒
m
≥
→ ∞,
(ln n)2
ln n + 1


√

2

2)
m
while K = lnLn (1 − o(1)), m−1
= 1 + o(1), and (1−1/
= O(1/ ln2 n). Substituting into (1)
4M 2
yields


(ln n) 1 − copt (n) ≤ (1 + o(1)) · (1 + α)L = 2(1 + α) ln 1 + α−1/2 (1 + o(1)).


At α = 12 , 2(1 + 12 ) ln(1 +
1.

√

2) = 3 ln(1 +

√

2) ≈ 2.644121, establishing (2) and limn→∞ copt (n) =

Remark 2.4 (Elimination of ln ln n Overhead).
naive covering of the sphere S 2(K−1)−1 by
√ A 2(K−1)
∼ K K−1 , which introduces an extra
ε-balls incurs a volume ratio proportional to ( K/ε)
ln ln n
ln ln n factor and degrades the asymptotic rate to O( ln n ). Exploiting the anisotropic SDP dual
P
ellipsoid Et with tj < 1 via Minkowski convolution and AM–GM cancels the K-dependent
radius scaling completely, recovering the sharp Θ(1/ ln n) rate.

3

Proof of Theorem 2: Uniform-Polar Lifting and Elementary
Spherical-Cap Packing

We first record the exact monotonicity of copt (n) and our general all-D uniform-polar lifting
lemma.
Lemma 3.1 (Monotonicity and All-D Uniform-Polar Lifting).
(a) For all 3 ≤ n ≤ n′ , copt (n) ≤ copt (n′ ).
(b) Let D ≥ 1 and let {vi }ni=1 ⊂ S D−1 ⊂ RD be any real unit vectors with maxi̸=j ⟨vi |vj ⟩ ≤ ρ < 1.
1−ρ
Then copt (n) ≤ D+ρ
D+1 = 1 − D+1 .
Proof. (a) If a subset S ⊆ S ′ of size n inside an n′ -state ensemble S ′ were antidistinguishable via a
POVM {Mi }i∈S , then adjoining Mj := 0 for all j ∈ S ′ \ S yields a valid POVM antidistinguishing
S ′ . By contrapositive, if S ′ is not antidistinguishable, neither is any n-element subset S ⊆ S ′ .
Therefore copt (n) ≤ copt (n′ ).
1
(b) Fix any perturbation ε ∈ (0, D+1
) and define n real unit vectors in RD+1 by
(ε)
|ψi ⟩ := a|0⟩ + b

D
X

s

a :=

vi,r |r⟩,

r=1

s

D
+ ε,
D+1

b :=

1
− ε.
D+1

Clearly a2 + b2 ∥vi ∥2 = a2 + b2 = 1. Consider the Hermitian dual matrix Zε := diag(1, −t, . . . , −t)
on RD+1 with t := 1−(D+1)ε
> 0. Then:
D
• Tr(Zε ) = 1 − Dt = (D + 1)ε > 0;
2

• the exact elliptic margin satisfies a2 − bt =
ε > 0.


D
D+1 + ε


1/(D+1)−ε
− (1−(D+1)ε)/D
=
(ε)


D
D+1 + ε


D
− D+1
=

(ε)

For any scalar λ > ta2t−b2 = 1ε , the matrix Mi := λ|ψi ⟩⟨ψi | − Zε = diag(−1, t, . . . , t) +
(ε)

(ε)

λ|ψi ⟩⟨ψi | is strictly positive definite for every i: indeed, its trailing D × D principal submatrix
is tID + λb2 vi vi⊤ ≻ 0, and by the matrix determinant lemma
det(Mi ) = tD−1 λ(ta2 − b2 ) − t = tD (λε − 1) > 0,


(ε)

(ε)

so Sylvester’s criterion guarantees Mi ≻ 0. Dividing by λ > 0 gives |ψi ⟩⟨ψi | − (Zε /λ) ≻ 0
for all i with Tr(Zε /λ) = (D + 1)ε/λ > 0, certifying dual feasibility with positive objective and
(ε)
hence that {|ψi ⟩}ni=1 is not antidistinguishable.
8


Finally, for every pair i ̸= j, since ⟨vi |vj ⟩ ∈ [−1, ρ],
0 ≤

D+ρ
D−1
(ε) (ε)
+ 2ε = a2 − b2 ≤ ⟨ψi |ψj ⟩ = a2 + b2 ⟨vi |vj ⟩ ≤
+ (1 − ρ)ε.
D+1
D+1
(ε)

(ε)

Because the inner product is nonnegative, |⟨ψi |ψj ⟩| ≤ D+ρ
̸ j. Thus
D+1 + (1 − ρ)ε for all i =
D+ρ
+
copt (n) ≤ D+1 + (1 − ρ)ε; letting ε ↓ 0 establishes (3).
Lemma 3.2 (Three-Line Elementary Spherical-Cap Bound). Let µS D−1 be the normalized
surface measure on S D−1 ⊂ RD (D ≥ 2). For every angular radius θ ∈ [0, π2 ], the spherical cap
Cap(θ) := {u ∈ S D−1 : ⟨u|e1 ⟩ ≥ cos θ} satisfies
µS D−1 Cap(θ) ≤


1
(sin θ)D−1 .
2

(11)

Consequently, for every D ≥ 2 and ρ ∈ (0, 1), there exists a spherical code on S D−1 with pairwise
inner products at most ρ and cardinality N ≥ 2(1 − ρ2 )−(D−1)/2 .
Proof. In polar angle ϕ ∈ [0, π], substituting sin ϕ = sin θ sin t (t ∈ [0, π/2]) gives cos ϕ dϕ =
sin θ cos t dt and 0 ≤ ϕ ≤ t ≤ π2 , whence cos t/ cos ϕ ≤ 1. Therefore,
µS D−1 Cap(θ) =


Rθ

D−2 ϕ dϕ
0 sin
R π/2
2 0 sinD−2 t dt

(sin θ)D−1
=
·
2

R π/2
0

cos t
sinD−2 t cos
ϕ dt

R π/2
0

sinD−2 t dt

≤

1
(sin θ)D−1 ,
2

proving (11) with zero Gamma functions. Setting θ := arccos ρ ∈ (0, π/2) so sin θ = 1 − ρ2 ,
take a maximal θ-separated subset {v1 , . . . , vN } ⊂ S D−1 (i.e., ⟨vi |vj ⟩ < cos θ = ρ for i =
̸ j). By
maximality, the caps Capvi (θ) cover S D−1 , so 1 ≤ N µS D−1 (Cap(θ)) ≤ N2 (1 − ρ2 )(D−1)/2 , yielding
N ≥ 2(1 − ρ2 )−(D−1)/2 .
p

Proof of Theorem 2. Fix any ρ ∈ (0, 1). For every n ≥ 3, choose the integer dimension
2 ln(n/2)
 + 1 ≥ 2.
D(n) :=
ln 1/(1 − ρ2 )
'

&

1
D(n)−1 with
Then (D(n) − 1) ln 1−ρ
2 ≥ 2 ln(n/2), so Lemma 3.2 guarantees a spherical code on S

pairwise inner products ≤ ρ and size N ≥ 2(1 − ρ2 )−(D(n)−1)/2 ≥ n. Selecting any n codewords
(or invoking Lemma 3.1(a)) and applying Lemma 3.1(b) gives
1−ρ
1 − copt (n) ≥
=
D(n) + 1

1−ρ
1
=
ln
2
1 − ρ2
+ O(1)

1−ρ
2 ln(n/2)
ln(1/(1−ρ2 ))


1 − o(1)
.
ln n

1
∗
Maximizing Clo (ρ) := 1−ρ
2 ln 1−ρ2 over ρ ∈ (0, 1) gives the peak 0.103417 at ρ ≈ 0.7606, and at
the exact rational point ρ = 43 yields Clo ( 34 ) = 18 ln 16
7 ≈ 0.103335, proving (4).
For the independent constructive Gilbert–Varshamov lower bound, fix any δ ∈ (0, 21 ) and any
D
η ∈ (0, ln 2 − H2 (δ)). For every D ≥ 2 and dmin := ⌈δD⌉, a greedy maximal subset of {±1}

P
d
−1
D
min
with minimum Hamming distance dmin has cardinality NGV (D, dmin ) ≥ 2D / r=0
r ≥
√ D

D−1
exp D(ln 2 − H2 (δ)) − O(ln D) and normalized vectors vi ∈ {±1/ D} ⊂ S
satisfying
ln n
maxi̸=j ⟨vi |vj ⟩ ≤ 1 − 2δ =: ρ. Choosing D(n) := ⌈ ln 2−H
⌉ for all sufficiently large n
2 (δ)−η
guarantees NGV (D(n), ⌈δD(n)⌉) ≥ n; taking any n codewords and applying Lemma 3.1(b) with
1 − ρ = 2δ gives


lim inf (ln n) 1 − copt (n) ≥ 2δ ln 2 − H2 (δ) − η .
n→∞

Letting η ↓ 0+ and optimizing over δ ∈ (0, 12 ) achieves 0.081177 at δ ∗ ≈ 0.1545 (ρ∗ = 1 − 2δ ∗ ≈

0.6910). Figure 2 compares both optimization landscapes against the ellipsoid constant of
Theorem 1.
9


Figure 2: Exact optimization of the asymptotic constants in Theorems 1 and 2. (a) Ellipsoid
convolution constant Cup (α) = 2(1 + α) ln(1 + α−1/2 ): the clean silver-ratio point α = 12 yields
√
3 ln(1 + 2) ≈ 2.644121, within 0.0003% of the global minimum 2.644113. (b) Spherical-cap
1
3
1
16
constant Clo (ρ) = 1−ρ
2 ln 1−ρ2 (peak 0.103417, rational ρ = 4 giving 8 ln 7 ≈ 0.103335) versus
constructive binary Gilbert–Varshamov codes 2δ(ln 2 − H2 (δ)) (peak 0.081177).

4

Proof of Theorems 3 and 4: All-d Circulants, Classical Cones,
and Finite-n Thresholds

Proof of Theorem 3. (a) Z3(d−1) circulants. Fix d ≥ 3, set n := 3(d − 1), ω := e2πi/n , and
frequencies fj := 1 + 3j for j = 0, . . . , d − 2. For ε ∈ (0, 1/d), define n unit vectors in Cd by
s
(ε)
|ψk ⟩ :=

d−1
+ ε |0⟩ +
d

s

X
ε d−2
1
ω kfj |j + 1⟩,
−
d(d − 1) d − 1 j=0

k ∈ Zn .

The same uniform-polar dual witness Zε = diag(1, −t, . . . , −t) on Cd with t = 1−dε
d−1 satisfies
2

Tr(Zε ) = dε > 0 and elliptic margin a2 − 1−a
= ε > 0, certifying non-antidistinguishability
t
+
for all ε ∈ (0, 1/d). Sending ε ↓ 0 , the Gram matrix is circulant with off-diagonal entries
Pd−2 k(1+3j)
1
gk = d−1
for k ∈ {1, . . . , n − 1}. Because ω 3k = e2πik/(d−1) is a (d − 1)-st
j=0 ω
d + d(d−1)
root of unity, the geometric sum evaluates to
d−2
X

(

ω

k(1+3j)

=

j=0

(d − 1)ω k , if (d − 1) | k,
0,
otherwise.

When (d − 1) ∤ k, |gk | = d−1
d . When (d − 1) | k with k ̸≡ 0 (mod n), we have k ∈ {d − 1, 2(d − 1)},
k
±2πi/3
so ω = e
and
d − 1 e±2πi/3
|gk | =
+
d
d
2

2

=

(d − 1)2 − (d − 1) + 1
(d − 1)2
<
d2
d2

(∀ d ≥ 3).

d−1
3
Hence maxk̸=0 |gk | = d−1
d , proving copt (3(d − 1)) ≤ d . At d = 4 (n = 9), copt (9) ≤ 4 gives gap
1
1
7
4 = 2 × 8 compared to the real symmetric cone 8 .
(b) Z4(d−1) circulants. Set n := 4(d − 1), ω := e2πi/n , and fj := 1 + 4j (0 ≤ j ≤ d − 2). By
the identical geometric sum over ω 4k = e2πik/(d−1) ,
d−2
X
j=0

(d − 1)ω k , if (d − 1) | k,
0,
otherwise.

(

ω k(1+4j) =

10


Table 1: Explicit upper bounds on copt (n) obtained by lifting classical spherical codes and
root/unimodular lattices via Theorem 2 (Equation (3)), compared against the real symmetric
cone gap 1/(n − 1).
Spherical Code / Lattice

D

D4 root system (24-cell)
±
Signed Hadamard H16
E8 root system
Nordstrom–Robinson NR16
Extended Binary Golay G24
Barnes–Wall shell BW16
Leech lattice shell Λ24

4
24
16
32
8
240
16
256
24 4,096
16 4,320
24 196,560

n

ρ

Upper Bound copt (n) Gap 1 − c Gain vs. Cone

1/2
0
1/2
1/4
1/3
1/2
1/2

9/10 (0.9000)
16/17 (0.9412)
17/18 (0.9444)
65/68 (0.9559)
73/75 (0.9733)
33/34 (0.9706)
49/50 (0.9800)

1/10
1/17
1/18
3/68
2/75
1/34
1/50

2.30×
1.82×
13.28×
11.25×
109.20×
127.03×
3,931.18×

Figure 3: Finite-n phase landscape (n = 3 . . . 256) comparing known exact values (n = 3, √
4, 5),
the two all-d circulant families Z3(d−1) and Z4(d−1) (highlighting copt (9) ≤ 34 and copt (12) ≤ 410 ),
±
classical root/coding cones (D4 , H16
, E8 , NR16 ), and the real symmetric cone (n − 2)/(n − 1).
√

2

(d−1) +1 d−2
For (d − 1) | k with k ̸≡ 0 (mod n), we have ω k ∈ {i, −1, −i}, giving |gk | ∈ {
, d }.
d
√
√
(d−1)2 +1
(d−1)2 +1
Thus maxk̸=0 |gk | =
, proving copt (4(d−1)) ≤
. At d = 4 (n = 12), this yields
d
d
√
10
copt (12) ≤ 4 ≈ 0.790569, and monotonicity (Lemma 3.1(a)) implies copt (10) ≤ copt (11) ≤
√
copt (12) ≤ 410 .

(c) Classical root-lattice and coding cones. Every entry of Table 1 follows directly by
substituting the classical spherical-code parameters (D, n, ρ) [7] into (3): D4 (24 roots in R4 ,
ρ = 12 ), E8 (240 roots in R8 , ρ = 12 ), the Nordstrom–Robinson nonlinear binary code NR16 (256
1
codewords in {±1}16 , minimum Hamming distance 6, ρ = 16−12
16 = 4 ), the extended binary Golay
code G24 (4,096 codewords in {±1}24 , minimum Hamming distance 8, ρ = 13 ), the Barnes–Wall
lattice minimal shell BW16 (4,320 vectors in R16 , ρ = 12 ), and the Leech lattice minimal shell
Λ24 (196,560 vectors in R24 , ρ = 12 ). Figure 3 displays the resulting finite-n landscape for
n ≤ 256.
√
3
Proof of Theorem 4. Using the exact rational bounds 1 − 1/ 2 < 10
(since 2 · 72 = 98 < 100)
11


Table 2: Certified non-asymptotic finite-n lower bounds on copt (n) (Theorem 4) via Theorem 1
using exact rational parameters (no floating-point arithmetic).
Target copt (n) ≥ c0

K

α

M

m

Certified Threshold n0

Formal Verification

c0 = 3/4 (0.75)
c0 = 4/5 (0.80)
c0 = 9/10 (0.90)
c0 = 19/20 (0.95)
c0 = 99/100 (0.99)

5
8
16
31
151

1/4
1/2
1/2
1/2
1/2

2
2
4
10
40

17
17
16
27
140

n ≥ 210,000
n ≥ 7,400,000
n ≥ 2 × 1013
n ≥ 3 × 1025
n ≥ 4 × 10118

Lean Thm 26 & C04
Lean Thm 27 & C05
Lean Thm 28 & C06
Lean Thm 29 & C06
Exact-Q C07

√
√
583
4
2
and (1 + 2)2 = 3 + 2 2 < 582843
100000 < 100 (since 8 · 10 < 283 = 80,089), any parameter tuple
(K, α, M, m) with K ≥ 2, M ≥ 1, m ≥ 2 integers and α ∈ Q>0 satisfying
(m − 1) M 1 + α−1/2

2(K−1)

< n0

m
1
α
9
+
+
m − 1 K + 1 K − 1 400M 2


and


< 1 − c0

unconditionally certifies copt (n) ≥ c0 for all n ≥ n0 via (1). Table 2 lists the five explicit tuples
verified in exact integer arithmetic (both in Lean 4.36.0 Theorems 26–29 and in C04–C07 of our
exact-Q verifier).

5

Formal Verification in Lean 4.36.0 and AST-Pure Exact-Q
Certificates

To maintain complete transparency between analytic arguments and machine-checked certificates,
our companion artifact separates three verification layers:
1. Purely Analytic Steps (Sections 2–4): SDP strong duality (Slater’s condition), Lebesgue
volume integration in CK−1 ∼
= R2(K−1) , AM–GM, the Chabauty–Shannon–Wyner integral
+
bound, and the ε ↓ 0 limit.
2. Standalone Zero-Import Lean 4.36.0 Kernel: The standalone file in the companion repository (lean/ directory, file AntidistinguishabilityAsymptoticLaw.lean) compiles
cleanly under lean -DwarningAsError=true (EXIT 0), mechanizing 30 constructive theorems (15 axiom-free and 15 depending solely on [propext, Quot.sound]; 0 sorry, 0
Classical.choice). These formally prove the exact complex Cauchy–Schwarz ellipsoid
identity and inequality (Theorems 1–3), the optimal γ = α−1/2 identity (Theorem 4), the
dual tail-mass cap (Theorem 5), the arbitrary-length list m-point cluster-averaging identity
and bound (Theorems 6–9), the scale-homogeneous polar floor a2 > 12 (Theorems 10–11),
the all-D uniform-polar lifting dual identity and gap formula (Theorems 12–14), rational
constant brackets (Theorem 15), the Z3(d−1) and Z4(d−1) circulant inequalities (Theorems 16–
19), the classical lattice cone bounds (Theorems 20–25), and the finite-n rational thresholds
(Theorems 26–30).
3. AST-Pure Zero-Float Exact-Q Verification (verify_asymptotic_law.py, C01–C16)
and 73 Adversarial pytest Checks: Audited by its own AST walker (C16: zero float
literals, zero float(), zero / or **, zero math/numpy imports, zero limit_denominator).
Crucially, to avoid all floating-point square roots in the explicit lifting certificates, we
parameterize exact rational unit vectors on the Pell–Brahmagupta conic a2 + k b̃2 = 1 via
2 −kn2
a= m
, b̃ = m22mn
:
m2 +kn2
+kn2
24
6
1
• C09 (D4 , 24 roots in Z4 , k = 2, (a, b̃) = ( 17
19 , 19 )): checks all 2 = 276 pairs (ρ = 2 ,
⊤
lifted overlap 325
361 < 0.9003) and strict 5 × 5 LDL positivity on all 24 states;


12


240
132
• C10 (E8 , 240 scaled roots in Z8 , k = 8, (a, b̃) = ( 1057
= 28,680
1121 , 1121 )): checks all
2
⊤
1
1186945
pairs (ρ = 2 , lifted overlap 1256641 < 0.9446) and strict 9 × 9 LDL positivity on all 240
states;


• C11 (Extended Binary Golay G24 , 4,096 codewords in {±1}24 built from the 12 × 24
388
Paley generator matrix over F2 , k = 24, (a, b̃) = ( 9313
9505 , 9505 )): verifies the exact weight
enumerator {0 : 1, 8 : 759, 12 : 2576, 16 : 759, 24 : 1} (proving ρ = 13 across all 8,386,560
⊤
73
−5
distinct pairs by linearity), lifted overlap 87936321
90345025 < 75 + 10 , and strict 25 × 25 LDL
positivity across representative weights (and hence all 4,096 states by O(24)-invariance
of Zε );
• C13–C14 (quantized Z9 and Z12 ququart circulants in Q[i]4 via rational unit-circle points):
verify all pairwise overlaps and strict 8 × 8 real-embedded LDL⊤ positivity on every
state.

6

Open Problems

Our exact two-sided Θ(1/ ln n) theorem resolves the asymptotic scaling of copt (n) across all
dimensions and naturally opens three sharp structural problems:
Open Problem 1 (Exact Leading Asymptotic Constant C ∗ ). Does the asymptotic limit C ∗
of (ln n) 1 − copt (n) as n → ∞ exist? Theorems 1 and 2 confine C ∗ to [0.103417, 2.644121] (a
factor of 25.6×). Can complex spherical codes in CP D−1 improve the lower constant beyond
0.103417, and can linear-programming
bounds of Kabatiansky–Levenshtein type sharpen the
√
upper constant 3 ln(1 + 2)?
Open Problem 2 (Exact Finite-n Optima for n = 6, 7, 8, 9, 10). We now know copt (6) ≤ 23 ,
√

copt (9) ≤ 34 , and copt (10) ≤ copt (11) ≤ copt (12) ≤ 410 . Are the circulant bounds for n = 6 and
n = 9 exact, or do non-circulant complex configurations in dimensions d = 3, 4 achieve strictly
smaller maximal pairwise overlaps while remaining non-antidistinguishable?
Open Problem 3 (Dimension-Constrained Phase Transition copt (n, d)). Let copt (n, d) denote the analogous threshold restricted to Hilbert-space dimension d. For
√ fixed d ≥ 2, since
dimR (CP d−1 ) = 2(d − 1) and geodesic balls of overlap c have radius Θ( 1 − c) and volume
Θ((1 − c)d−1 ), volume packing in CP d−1 implies 1 − copt (n, d) = Θd (n−1/(d−1) ) (for example,
Θ(1/n) for qubits at d = 2), whereas Theorems 1 and 2 yield Θ(1/ ln n) for unrestricted d.
Characterize the sharp phase transition curve along the joint scaling d ≍ ln n where n−1/(d−1)
meets 1/ ln n and optimal non-antidistinguishable configurations transition from fixed-dimension
spherical codes to dimension-free dual-ellipsoid packings.

References
[1] C. M. Caves, C. A. Fuchs, and R. Schack, Conditions for compatibility of quantum-state
assignments, Physical Review A 66, 062111 (2002).
[2] M. F. Pusey, J. Barrett, and T. Rudolph, On the reality of the quantum state, Nature Physics
8, 475–478 (2012).
[3] S. Bandyopadhyay, R. Jain, J. Oppenheim, and C. Perry, Conclusive exclusion of quantum
states, Physical Review A 89, 022336 (2014).
[4] M. S. Leifer, Is the quantum state real? An extended review of ψ-ontology theorems, Quanta
3, 67–155 (2014).

13


[5] T. Heinosaari and O. Kerppo, Antidistinguishability of pure quantum states, Journal of
Physics A: Mathematical and Theoretical 51, 365303 (2018).
[6] N. Johnston, V. Russo, and J. Sikora, Tight bounds for antidistinguishability and circulant
sets of pure quantum states, Quantum 9, 1622 (2025).
[7] J. H. Conway and N. J. A. Sloane, Sphere Packings, Lattices and Groups, 3rd ed., SpringerVerlag, New York (1999).
[8] L. Eriksson, Complete classification
√ of the Johnston–Russo–Sikora antidistinguishability
bound (n ≥ 6), shattering of the 1/ 2 asymptotic barrier, and exact circulant upper bounds,
AIRR Science Preprint ARR-2026-114NRFWAHG9A49HZ (2026).

14

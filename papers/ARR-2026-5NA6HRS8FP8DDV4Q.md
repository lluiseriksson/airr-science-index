# Sharp Spectral Phase Transitions, Two-by-Two Monotonicity, and Determinant Log-Convexity for the Heinz Singular-Value Function

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5NA6HRS8FP8DDV4Q/](https://airr.science/papers/ARR-2026-5NA6HRS8FP8DDV4Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5NA6HRS8FP8DDV4Q/ARR-2026-5NA6HRS8FP8DDV4Q-v1.pdf](https://airr.science/papers/ARR-2026-5NA6HRS8FP8DDV4Q/ARR-2026-5NA6HRS8FP8DDV4Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5NA6HRS8FP8DDV4Q` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Matrix Theory, Operator Theory
- **Keywords:** Heinz mean, singular values, Zhan Problem 28, positive semidefinite matrices, phase transition, Hadamard three-lines theorem, determinant log-convexity, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265na6hrs8fp8ddv4q.v1](https://n2t.net/ark:/77985/a1arr20265na6hrs8fp8ddv4q.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Spectral Phase Transitions, Two-by-Two Monotonicity, and Determinant Log-Convexity for the Heinz Singular-Value Function. AIRR.SCIENCE, ARR-2026-5NA6HRS8FP8DDV4Q (v1). https://airr.science/papers/ARR-2026-5NA6HRS8FP8DDV4Q/

```bibtex
@article{arr_2026_5na6hrs8fp8ddv4q,
  author  = {Lluis Eriksson},
  title   = {{Sharp Spectral Phase Transitions, Two-by-Two Monotonicity, and Determinant Log-Convexity for the Heinz Singular-Value Function}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5NA6HRS8FP8DDV4Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-5NA6HRS8FP8DDV4Q/},
}
```

## Abstract

For n x n positive semidefinite matrices A, B and each index 1 <= j <= n, let f_j(t):= s_j(A^t B^{1-t} + A^{1-t} B^t), t in [0, 1], denote the j-th singular value of the unnormalized Heinz mean M(t) = A^t B^{1-t} + A^{1-t} B^t, whose properties were posed as an open problem by Xingzhi Zhan (ICCM 2007, Problem 28; following Zhan 2000 and 2002). While Bhatia and Davis (1993, 1995) established convexity for j = 1 and unitarily invariant norms, and Audenaert (2007) proved the universal upper bound f_j(t) <= f_j(0) = f_j(1) while noting a single rank-2 3 x 3 counterexample to the midpoint lower bound f_2(1/2) <= f_2(t) on 0 < t < 0.13, the complete shape, monotonicity, curvature, and extremal structure of f_j(t) across all dimensions n, indices j, and parameters t remained uncharacterized. We establish sharp universal inequalities, parameter-regime phase transitions, two-dimensional monotonicity, curvature criteria, and extremal collapse across all dimensions n >= 1. First (Theorem 1.1), for all n >= 1 and strictly positive definite A, B, the determinant t -> det M(t) = prod_{j=1}^n f_j(t) satisfies the complex vertical-strip bound |det M(t + iy)| <= det M(t) and is log-convex on R (strictly so whenever A != B; non-strict real log-convexity also follows from Bourin and Shao 2020). By contrast, even f_1(t) fails log-convexity on (0, 1) for n >= 3 (Remark 2.2), and every intermediate compound product prod_{i=1}^k f_i(t) with n >= 3 and 2 <= k <= n - 1 suffers total collapse: its infimum relative to t = 1/2 over strictly positive definite pairs is 0 at every t in (0, 1) \ {1/2}. Second (Theorem 1.2), for n = 2 and all positive semidefinite A, B, f_2(t) is monotone nondecreasing on [1/2, 1] (proved via a finite spectral-projection integral identity), yet fails both convexity and log-convexity on [0, 1] and fails monotonicity on [1, 1 + delta] for every delta > 0. Third (Theorem 1.3), the smallest singular value f_n(t) exhibits a sharp universal phase transition at t = 1/4 and t = 3/4: for all n >= 1, positive semidefinite A, B, and t in [0, 1/4] U [3/4, 1], we prove f_n(t) >= f_n(1/2) via a noncommutative sum-of-squares identity and Hadamard three-lines interpolation; conversely, for every n >= 3 and every t in (1/4, 3/4) \ {1/2}, inf f_n(t)/f_n(1/2) = 0 over strictly positive definite pairs. Fourth (Theorem 1.4), for every n >= 3, every intermediate index 2 <= j <= n - 1, and every t in (0, 1) \ {1/2}, inf f_j(t)/f_j(1/2) = 0 over strictly positive definite pairs. Fifth (Theorem 1.5 and Proposition 7.1), we derive an exact midpoint-curvature identity for f_j''(1/2) explaining the structural transition between n = 2 (where sign rigidity forces f_2''(1/2) >= 0) and n >= 3 (where strict local maxima occur for every 2 <= j <= n and every intermediate compound 2 <= k <= n - 1). Finite rational witnesses W1 through W4 and selected algebraic and root-separation skeletons are formalized in Lean 4.36.0 (Init-only, standard axioms subset of {propext, Quot.sound}); all witnesses including curvature certificates W5a, W5b, W3 compound curvature, and W6 are certified in exact rational arithmetic (AST (0, 0, 0)) and cross-checked at 100-digit working precision.

## Full Text

AIRR.SCIENCE · ARR-2026-5NA6HRS8FP8DDV4Q v1 [Mathematics] 17 Dec 2026

Sharp Spectral Phase Transitions, Two-by-Two Monotonicity,
and Determinant Log-Convexity for the Heinz Singular-Value
Function
Lluis Eriksson
December 17, 2026
Abstract
For n × n positive semidefinite matrices A, B ∈ H+
n and each index 1 ≤ j ≤ n, let

fj (t) := sj At B 1−t + A1−t B t ,
t ∈ [0, 1],
denote the j-th singular value of the unnormalized Heinz mean M (t) = At B 1−t + A1−t B t ,
whose properties were posed as an open problem by Xingzhi Zhan (ICCM 2007, Problem 28;
following Zhan 2000 and 2002). While Bhatia and Davis (1993, 1995) established convexity
for j = 1 and unitarily invariant norms, and Audenaert (2007) proved the universal upper
bound fj (t) ≤ fj (0) = fj (1) while noting a single rank-2 3 × 3 counterexample to the
midpoint lower bound f2 (1/2) ≤ f2 (t) on 0 < t < 0.13, the complete shape, monotonicity,
curvature, and extremal structure of fj (t) across all dimensions n, indices j, and parameters
t remained uncharacterized.
We establish sharp universal inequalities, parameter-regime phase transitions, twodimensional monotonicity, curvature criteria, and extremal collapse across all dimensions
n
1. First (Theorem 1.1), for all n ≥ 1 and A, B ∈ H++
n , the determinant t 7→ det M (t) =
Q≥
n
j=1 fj (t) satisfies the complex vertical-strip bound | det M (t + iy)| ≤ det M (t) and is
log-convex on R (strictly so whenever A ̸= B; non-strict real log-convexity also follows
from Bourin and Shao 2020). By contrast, even f1 (t) fails log-convexity on (0, 1) for
Qk
n ≥ 3 (Remark 3.2), and every intermediate compound product i=1 fi (t) with n ≥ 3 and
++
2 ≤ k ≤ n − 1 suffers total collapse: its infimum relative to t = 1/2 over H++
is 0
n × Hn
+
at every t ∈ (0, 1) \ {1/2}. Second (Theorem 1.2), for n = 2 and all A, B ∈ H2 , f2 (t) is
monotone nondecreasing on [1/2, 1] (proved via a finite spectral-projection integral identity),
yet fails both convexity and log-convexity on [0, 1] and fails monotonicity on [1, 1 + δ] for
every δ > 0. Third (Theorem 1.3), the smallest singular value fn (t) exhibits a sharp universal
phase transition at t = 1/4 and t = 3/4: for all n ≥ 1, A, B ∈ H+
n , and t ∈ [0, 1/4] ∪ [3/4, 1],
we prove fn (t) ≥ fn (1/2) via a noncommutative sum-of-squares identity and Hadamard
three-lines interpolation; conversely, for every n ≥ 3 and every t ∈ (1/4, 3/4) \ {1/2},
inf A,B∈H++
fn (t)/fn (1/2) = 0. Fourth (Theorem 1.4), for every n ≥ 3, every intermediate
n
index 2 ≤ j ≤ n − 1, and every t ∈ (0, 1) \ {1/2}, inf A,B∈H++
fj (t)/fj (1/2) = 0. Fifth (Theon
rem 1.5 and Proposition 7.1), we derive an exact midpoint-curvature identity for fj′′ (1/2)
explaining the structural transition between n = 2 (where sign rigidity forces f2′′ (1/2) ≥ 0)
and n ≥ 3 (where strict local maxima occur for every 2 ≤ j ≤ n and every intermediate
compound 2 ≤ k ≤ n − 1). Finite rational witnesses W1 through W4 and selected algebraic
and root-separation skeletons are formalized in Lean 4.36.0 (Init-only, standard axioms
⊆ {propext, Quot.sound}); all witnesses including curvature certificates W5a, W5b, W3
compound curvature, and W6 are certified in exact rational arithmetic (AST (0, 0, 0))
and cross-checked at 100-digit working precision.

1

Introduction and Main Results

Let Hn be the space of n × n complex Hermitian matrices, H+
n ⊂ Hn the cone of positive
+ the open cone of strictly positive definite matrices. For
semidefinite matrices, and H++
⊂
H
n
n
1


X ∈ Cn×n , let s1 (X) ≥ s2 (X) ≥ · · · ≥ sn (X) ≥ 0 denote its singular values in nonincreasing
order, and write ∥X∥op := s1 (X) and ∥X∥F := (tr(X ∗ X))1/2 .
For A, B ∈ H+
n and t ∈ [0, 1], the (unnormalized) matrix Heinz mean is
M (t) = MA,B (t) := At B 1−t + A1−t B t = 2Ht (A, B),
which satisfies M (1 − t) = M (t), M (0) = M (1) = A + B, and M (1/2) = 2A1/2 B 1/2 . When
z 1−z + A1−z B z extends to an entire matrix-valued function
A, B ∈ H++
n , the formula M (z) = A B
of z ∈ C. For each index 1 ≤ j ≤ n, define the j-th Heinz singular-value function

fj (t) = fj (t; A, B) := sj At B 1−t + A1−t B t .

1.1

Historical Context and Prior Art

√
The scalar Heinz inequality 2 ab ≤ at b1−t + a1−t bt ≤ a + b (a, b ≥ 0, t ∈ [0, 1]) was lifted
to unitarily invariant norms by Bhatia and Davis [2] (following Heinz [5] and Bhatia and
Kittaneh [3]): for every unitarily invariant norm ||| · |||, the function t 7→ |||M (t)||| is convex on
[0, 1], symmetric about t = 1/2, nondecreasing on [1/2, 1], and satisfies
|||2A1/2 B 1/2 ||| ≤ |||At B 1−t + A1−t B t ||| ≤ |||A + B|||.

(1)

In particular, taking the operator norm gives convexity, monotonicity on [1/2, 1], and both
endpoint bounds for f1 (t) = s1 (M (t)) in every dimension n ≥ 1.
For individual singular values sj , Bhatia and Kittaneh [3] proved the arithmetic-geometric
mean inequality sj (2A1/2 B 1/2 ) ≤ sj (A + B) for all 1 ≤ j ≤ n. Xingzhi Zhan [9, 10] conjectured
the upper bound fj (t) ≤ fj (0) = sj (A + B) for all t ∈ [0, 1] and 1 ≤ j ≤ n, and subsequently
posed the broader investigation of fj (t) as Problem 28 in his ICCM 2007 survey [11]. After Tao [7]
proved the upper bound at t = 1/4, 3/4, Koenraad M. R. Audenaert [1] (arXiv:math/0609130,
2006; published in Linear Algebra Appl. 422 (2007), 279-283) proved the full upper bound

sj At B 1−t + A1−t B t ≤ sj (A + B)
∀ A, B ∈ H+
(2)
n , t ∈ [0, 1], 1 ≤ j ≤ n.
At the end of Section 1 of [1], Audenaert also recorded an explicit remark demonstrating that
the lower bound sj (2A1/2 B 1/2 ) ≤ sj (M (t)) fails in general. Verbatim, Audenaert [1, Section 1,
Remark] exhibited the rank-2 positive semidefinite pair




2 4 2
5 0 4
AAud = 4 8 4 ,
BAud = 0 0 0 ,
(3)
2 4 4
4 0 4
1/2

1/2

and observed that σ2 (AAud BAud ) > σ2 (Hν (AAud , BAud )) for 0 < ν < 0.13 (equivalently 0.87 <
t < 1).
Audenaert’s rank-2 remark leaves open every structural question about the landscape of
fj (t):
1. What is the exact behavior for n = 2 (where j = 2 is the only non-leading singular
value): does f2 (t) satisfy midpoint minimality, monotonicity on [1/2, 1], convexity, or
log-convexity?
2. For n ≥ 3, how small can the ratio fj (t)/fj (1/2) become over strictly positive definite
++
pairs (A, B) ∈ H++
n × Hn , and does the answer depend on the index j (intermediate
2 ≤ j ≤ n − 1 versus smallest j = n) or on the parameter t ∈ (0, 1)?
3. Can t = 1/2 be a strict local maximum (fj′′ (1/2) < 0), and what mechanism separates
n = 2 from n ≥ 3?
Q
4. Which multiplicative combinations ki=1 fi (t) (1 ≤ k ≤ n) preserve convexity, log-convexity,
or midpoint minimality?
2


1.2

Summary of Main Theorems

We answer all four structural questions unconditionally across all dimensions n ≥ 1.
Theorem 1.1 (Universal Determinant Log-Convexity vs. Intermediate Compound Collapse).
Let n ≥ 1.
Qn
(a) For every A, B ∈ H++
n , the function t 7→ det MA,B (t) =
j=1 fj (t; A, B) is log-convex on
the entire real line R and satisfies the complex vertical-strip bound
|det MA,B (t + iy)| ≤ det MA,B (t)

∀ t, y ∈ R.

Whenever A ̸= B, log det MA,B (t) is strictly convex on R, attains its unique global minimum n log 2 + 12 log det(AB) at t = 1/2 (equivalently, det MA,B (t) attains its unique
global minimum 2n (det A det B)1/2 at t = 1/2), and is strictly increasing on [1/2, ∞). By
continuity, for all A, B ∈ H+
n , det MA,B (t) satisfies the multiplicative log-convexity inequality det MA,B ((1 − θ)t1 + θt2 ) ≤ (det MA,B (t1 ))1−θ (det MA,B (t2 ))θ for all t1 , t2 , θ ∈ [0, 1]
(permitting zero values).
(b) By contrast, for every n ≥ 3, every intermediate compound order 2 ≤ k ≤ n − 1, and every
t ∈ (0, 1) \ {1/2},
Qk
si (MA,B (t))
= 0.
inf
Qk i=1
++
A,B∈Hn
i=1 si (MA,B (1/2))
Q
In particular, every intermediate compound product ki=1 fi (t) (2 ≤ k ≤ n − 1) fails
midpoint minimality, monotonicity on [1/2, 1], convexity, and log-convexity across all of
(0, 1) \ {1/2}.
Theorem 1.2 (Exact 2 × 2 Dichotomy). Let n = 2.
t 1−t + A1−t B t ) is monotone nondecreasing
(a) For all A, B ∈ H+
2 , the function f2 (t) = s2 (A B
on [1/2, 1] and monotone nonincreasing on [0, 1/2]. In particular,


s2 2A1/2 B 1/2 ≤ s2 At B 1−t + A1−t B t ≤ s2 (A + B)
∀ t ∈ [0, 1].

(b) Both convexity and log-convexity fail on [0, 1] even for strictly positive definite A, B ∈ H++
2 :
++
++
there exist explicit rational matrices (A, B) ∈ H2 × H2 (Witness W1) satisfying
f2 (3/4) >

f2 (1/2) + f2 (1) p
≥ f2 (1/2)f2 (1).
2

(c) The interval [0, 1] is sharp for monotonicity: for every δ > 0, there exist A, B ∈ H++
such
2
that f2 (1 + δ) < f2 (1 + δ/2) (and symmetrically f2 (−δ) < f2 (−δ/2)). Concretely, explicit
++
rational matrices (A, B) ∈ H++
(Witness W2) satisfy f2 (3) < f2 (2).
2 × H2
Theorem 1.3 (Sharp Phase Transition at t = 1/4, 3/4 for the Smallest Singular Value). Let
n ≥ 1.
(a) Universal outer-regime lower bound: For every n ≥ 1, every A, B ∈ H+
n , and every
t ∈ [0, 1/4] ∪ [3/4, 1],


sn At B 1−t + A1−t B t ≥ sn 2A1/2 B 1/2 .
(b) Total inner-regime collapse: Conversely, for every n ≥ 3 and every t ∈ (1/4, 3/4) \
{1/2},

sn At B 1−t + A1−t B t

inf
= 0.
sn 2A1/2 B 1/2
A,B∈H++
n
3


Theorem 1.4 (Complete Collapse for All Intermediate Singular Values). For every n ≥ 3, every
intermediate index 2 ≤ j ≤ n − 1, and every t ∈ (0, 1) \ {1/2},

sj At B 1−t + A1−t B t

= 0.
inf
sj 2A1/2 B 1/2
A,B∈H++
n
Theorem 1.5 (Midpoint-Curvature Identity and n = 2 vs. n ≥ 3 Sign Rigidity). Let A, B ∈ H++
n ,
put X := log A, Y := log B, M0 := A1/2 B 1/2 , and suppose σj := fj (1/2) = sj (2M0 ) > 0 is
a simple singular value of 2M0 with unit left and right singular vectors (uj , vj ) satisfying
M0 vj = (σj /2)uj and M0∗ uj = (σj /2)vj . Then fj is real-analytic in a neighborhood of t = 1/2,
fj′ (1/2) = 0, and

fj′′ (1/2) = σj ∥Xuj ∥22 + ∥Y vj ∥22 − 4 Re⟨Xuj , M0 Y vj ⟩.
(4)
Consequently:
(a) For all n ≥ 1 and j = 1, f1′′ (1/2) ≥ 0.
(b) For n = 2 and j = 2, f2′′ (1/2) ≥ 0 always holds due to two-dimensional sign rigidity.
with a simple midpoint
(c) For every n ≥ 3 and every 2 ≤ j ≤ n, there exist A, B ∈ H++
n
′′
singular value σj > 0 satisfying fj (1/2) < 0, so that fj (t) attains a strict local maximum
at t = 1/2.
Table 1 summarizes the universal inequality and extremal phase diagram across every (n, j).
Table 1: Universal spectral phase diagram of fj (t) = sj (At B 1−t + A1−t B t ) on [0, 1] and its
Q
compound products Πk (t) := ki=1 fi (t). Here Iout := [0, 1/4] ∪ [3/4, 1] and Iin := (1/4, 3/4) \
{1/2}.
Quantity

Upper bound
f ≤ f (1)

Midpoint lower bound
f (t) ≥ f (1/2)

Monotone on
[1/2, 1]

Convex /
log-convex

Local max
f ′′ (1/2) < 0

f1 (t) (all n ≥ 1)
f2 (t) (n = 2)
fj (t) (n ≥ 3, 2 ≤ j ≤ n − 1)
fn (t) (n ≥ 3)
Πn (t) = det M (t) (all n ≥ 1)
Πk (t) (n ≥ 3, 2 ≤ k ≤ n − 1)

Yes [2]
Yes [1]
Yes [1]
Yes [1]
Yes (Thm. 1.1)
Yes [1]

Yes (all t) [2]
Yes (all t, Thm. 1.2)
No; inf = 0 ∀t ∈ (0, 1) \ { 21 }
Yes on Iout ; inf = 0 on Iin
Yes (all t ∈ R, A, B ∈ H++
n )
No; inf = 0 ∀t ∈ (0, 1) \ { 21 }

Yes [2]
Yes (Thm. 1.2)
No
No
Yes (on [ 21 , ∞))
No

Yes / No (n ≥ 3, W6)
No / No (W1)
No / No
No / No
Yes / Yes [4]
No / No

Never
Never (Thm. 1.5)
Yes (W5a)
Yes (W5b)
Never
Yes (Prop. 7.1, W3)

2

Preliminaries: The Hadamard Representation

∗
Whenever A, B ∈ H+
n have spectral decompositions A = U diag(a1 , . . . , an )U and B =
V diag(b1 , . . . , bn )V ∗ with U, V ∈ U (n) and ai , bj ≥ 0, setting Q := U ∗ V ∈ U (n) yields

U ∗ MA,B (t)V = Q ◦ K(t),

K(t)ij := ati b1−t
+ ai1−t btj ,
j

(5)

where ◦ denotes the Hadamard (entrywise) product. By unitary invariance of singular values,
++
sj (MA,B (t)) = sj (Q ◦ K(t))
p for all 1 ≤ j ≤ n and t ∈ [0, 1] (and for all t ∈ R when A, B ∈ Hn ).
At t = 1/2, K(1/2)ij = 2 ai bj has rank at most 1 (rank 0 if A = 0 or B = 0), so
√
√
Q ◦ K(1/2) = 2 diag( a) Q diag( b).
Moreover, for any A, B ∈ H++
and any z ∈ C, MA,B (z) admits the exact factorization
n

MA,B (z) = A1−z A2z−1 + B 2z−1 B 1−z ,

(6)

because A1−z A2z−1 = Az and B 2z−1 B 1−z = B z hold identically on C by the functional calculus
of positive definite matrices.
4


3

Proof of Theorem 1.1: Determinant Log-Convexity and Compound Collapse

Proof of Theorem 1.1. Part (a). Fix A, B ∈ H++
and define F (z) := det MA,B (z) for z ∈ C.
n
Since z 7→ Az = exp(z log A) and z 7→ B z = exp(z log B) are entire matrix-valued functions, F
is an entire holomorphic function on C. For any closed vertical strip S[a,b] := {z = t + iy : a ≤
t ≤ b, y ∈ R}, ∥Az ∥op = ∥At ∥op ≤ max(∥Aa ∥op , ∥Ab ∥op ) because Aiy is unitary, and similarly
for B z ; hence F is bounded on S[a,b] .
For z = t + iy ∈ C, put u := 2t − 1 ∈ R and v := 2y ∈ R, so 2z − 1 = u + iv. Using (6) and
| det(A1−z )| = (det A)1−t , | det(B 1−z )| = (det B)1−t , we obtain

|F (t + iy)| = (det A)1−t (det B)1−t det Au+iv + B u+iv .
Define W := B −u/2 Au/2 . Since B u/2 commutes with the unitary matrix B iv and Au/2 commutes
with the unitary matrix Aiv , we have the exact identity


Au+iv + B u+iv = B u/2 B iv I + B −iv W Aiv W ∗ B u/2 .
Set X := (B −iv W )(Aiv W ∗ ), and let µ1 , . . . , µn ∈ C be the eigenvalues of X ordered so that
|µ1 | ≥ · · · ≥ |µn |. If det(I + X) = 0, then |F (t + iy)| = 0 < F (t) holds trivially. Assume therefore
that det(I + X) ̸= 0. By Weyl’s multiplicative inequality [8] and Horn’s singular-value product
inequality [6], combined with the unitary invariance of singular values sj (B −iv W ) = sj (W ) =
sj (Aiv W ∗ ), we obtain for every 1 ≤ k ≤ n:
k
Y
j=1

|µj | ≤

k
Y
j=1

sj (X) ≤

k
Y

sj (B

−iv

iv

∗

W )sj (A W ) =

j=1

k
Y

2

sj (W ) =

j=1

k
Y

λj (W W ∗ ),

j=1

with equality at k = n because | det X| = | det W |2 = det(W W ∗ ) > 0. Writing xj := log |µj |
and yj := log λj (W W ∗ ) gives the majorization xP
≺ y. Since ϕ(r) := log(1 + er ) is strictly convex
and strictly increasing on R, Schur-convexity of nj=1 ϕ(rj ) together with the triangle inequality
yields
log | det(I + X)| =

n
X

log |1 + µj | ≤

j=1

≤

n
X

n
X

log(1 + |µj |)

j=1

log(1 + λj (W W ∗ )) = log det(I + W W ∗ ).

j=1

Exponentiating and multiplying by (det A)1−t (det B)1−t (det B)u gives
|F (t + iy)| ≤ (det A)1−t (det B)1−t det(Au + B u ) = F (t)

∀ t, y ∈ R,

since B u/2 (I + W W ∗ )B u/2 = B u + Au ≻ 0 implies F (t) > 0.
Now fix any t1 < t2 in R. On the strip S[t1 ,t2 ] , F is holomorphic and bounded, with
|F (tk + iy)| ≤ F (tk ) for k = 1, 2 and all y ∈ R. By Hadamard’s three-lines theorem, for every
θ ∈ [0, 1],
F ((1 − θ)t1 + θt2 ) ≤ F (t1 )1−θ F (t2 )θ .
Taking logarithms shows that g(t) := log F (t) is convex on R. Furthermore, since W W ∗ =
B −u/2 Au B −u/2 satisfies det(W W ∗ ) = (det A)u (det B)−u , factoring (det(W W ∗ ))1/2 from det(I +
W W ∗ ) gives the exact hyperbolic identity

n


Y
1
cosh
log λj B −u/2 Au B −u/2
.
(7)
F (t) = 2n (det A det B)1/2
2
j=1

5


Thus F (t) ≥ 2n (det A det B)1/2 = F (1/2), with equality at any t ̸= 1/2 if and only if
λj (B −u/2 Au B −u/2 ) = 1 for all j, i.e., Au = B u , i.e., A = B. Because g is convex and
real-analytic on R, g ′′ (t) ≥ 0 everywhere; if g failed to be strictly convex on some nondegenerate
interval, then g ′′ would vanish on that interval and hence identically on R by analyticity, forcing
g to be affine. Symmetry g(1 − t) = g(t) would then force g to be constant, contradicting
F (1) > F (1/2) whenever A ̸= B. Therefore g is strictly convex on R and strictly increasing on
[1/2, ∞) whenever A ̸= B. Finally, for general A, B ∈ H+
n , applying the result to Aε = A + εI
and Bε = B + εI and letting ε ↓ 0 gives FA,B ((1 − θ)t1 + θt2 ) ≤ FA,B (t1 )1−θ FA,B (t2 )θ for all
t1 , t2 ∈ [0, 1].
Part (b). Fix n ≥ 3, 2 ≤ k ≤ n − 1, and t ∈ (0, 1) \ {1/2}. In Section 6 we construct for
(3)
(3)
++
every ε > 0 a 3 × 3 strictly positive definite pair (Aε , Bε ) ∈ H++
such that as ε ↓ 0,
3 × H3
s1 (Mε(3) (t)) → c1 (t) ∈ (0, ∞),
(3)

s2 (Mε(3) (t)) → 0,

s1 (Mε(3) (1/2))s2 (Mε(3) (1/2)) → c12 > 0.

(3)

Choose C > supε∈(0,1] s1 (Mε (t)) + s1 (Mε (1/2)) and δ ∈ (0, min(ε, 1)) small enough that
(3)

(3)

2δ < min(s3 (Mε (1/2)), s3 (Mε (t))), and form the block-diagonal n × n matrices
Aε := CIk−2 ⊕ A(3)
ε ⊕ δIn−k−1 ,

Bε := CIk−2 ⊕ Bε(3) ⊕ δIn−k−1 .

Then the top k singular values of MAε ,Bε (τ ) for τ ∈ {1/2, t} consist of (k − 2) copies of 2C
(3)
(3)
together with s1 (Mε (τ )) and s2 (Mε (τ )). Hence
Qk
(3)
(3)
si (MAε ,Bε (t))
s1 (Mε (t)) s2 (Mε (t))
ε↓0 c1 (t) · 0
=
−−→
= 0.
Qk i=1
(3)
(3)
c12
s1 (Mε (1/2)) s2 (Mε (1/2))
i=1 si (MAε ,Bε (1/2))
This proves Part (b).
Remark 3.1 (Relation to Bourin and Shao (2020) and Cauchy-Binet Expansion). Real logconvexity of t 7→ det MA,B (t) on R follows from Theorem 1 of Bourin and Shao [4], which proves
joint convexity of (r, s) 7→ tr log(Ar + B s ) = log det(Ar + B s ) on R2 : setting r = s = 2t − 1
and adding the affine prefactor (1 − t) log det(AB) yields convexity
of log det MA,B (t). Alterna ∗

U
tively, writing A2z−1 + B 2z−1 = U V diag(a2z−1 , b2z−1 )
and applying the Cauchy-Binet
V∗
P
formula expresses det MA,B (z) as a finite sum S cS eγS z with coefficients cS ≥ 0 and real
exponents γS , which also yields both | det M (t + iy)| ≤ det M (t) and log-convexity directly.
Theorem 1.1(a) packages the complex vertical-strip bound, the exact hyperbolic identity (7),
and the strict-convexity characterization A ̸= B, contrasting sharply with the total collapse of
all intermediate compounds 2 ≤ k ≤ n − 1 in Part (b).
Remark 3.2 (Failure of Log-Convexity for f1 (t) in Dimension n ≥ 3 (Witness W6)). Although
f1 (t) = ∥MA,B (t)∥op is convex on [0, 1] by [2], it is not universally log-convex on (0, 1) once n ≥ 3.
Following arank-2 construction with R := 4096, a := (1, R2 , 0), b := (R, R3 , 0), t0 := 3/4, and
2 1 , define the 2 × 2 matrix T := H /K (t ) on the positive supports (i, j ∈ {1, 2}),
H := −2
ij
ij
ij 0
2
put d := ∥T ∥op , and extend T /d (whose singular values are 1 and ρ ≤ 1) to a real orthogonal
matrix Q ∈ O(3) via its singular value decomposition. Setting A = diag(a) and B = Q diag(b)QT ,
−1
2u v
for t = t0 + logR r the nonzero 2 × 2 block of d W (t) is −2u
2u with u = (64r + r )/65 and
3
3
−3
3
v = (64 r + r )/(64 + 1), whose operator norm is
p
16u2 + (2u + v)2 + |2u − v|
.
g(r) := df1 (t0 + logR r) =
2
At the symmetric points t0 ± logR (4/3) ∈ (0, 1) (r ∈ {3/4, 1, 4/3}), exact rational arithmetic (verify/verify zero float.py) certifies g(1) = 3, g(3/4) = 2.349394997838, g(4/3) =
3.787944421635, and
g(3/4)g(4/3) = 8.899377676278 < 9 = g(1)2 .
6


Strict failure persists under strictly positive definite regularization Aε = A + εI, Bε = B + εI for
small ε > 0 (verified at ε = 10−80 in verify/hp check.py), and lifts to all n ≥ 3 by direct-summing
with εIn−3 .

4

Proof of Theorem 1.2: Exact 2 × 2 Dichotomy

Proof of Theorem 1.2. Part (a). By continuity of singular values applied to A + εI, B + εI as
ε ↓ 0, it suffices to prove that f2 (t) is nondecreasing on [1/2, 1] for all A, B ∈ H++
2 .
Let A = U diag(a1 , a2 )U ∗ and B = V diag(b1 , b2 )V ∗ with a1 ≥ a2 > 0, b1 ≥ b2 > 0, and
U, V ∈ U (2). Every 2 × 2 unitary matrix Q = U ∗ V ∈ U (2) admits a factorization Q = D1 R(θ)D2
where D1 , D2 are diagonal unitary matrices and


c −s
R(θ) =
,
c = cos θ ≥ 0, s = sin θ ≥ 0, θ ∈ [0, π/2].
s c
Since D1 , D2 commute with diag(a1 , a2 ) and diag(b1 , b2 ), absorbing them into U and V reduces
the singular-value problem identically to the real Hadamard matrix


ck11 (t) −sk12 (t)
t
W (t) := R(θ) ◦ K(t) =
,
kij (t) := ati bj1−t + a1−t
i bj > 0.
sk21 (t) ck22 (t)
If c = 0 or s = 0, then A and B commute and f2 (t) is the minimum of two scalar Heinz means,
each nondecreasing on [1/2, 1]. Assume henceforth that c > 0 and s > 0.
On (1/2, 1), the function W (t) is real-analytic, and its singular values coincide if and only if
∥W (t)∥2F − 2 det W (t) = c2 (k11 (t) − k22 (t))2 + s2 (k12 (t) − k21 (t))2 = 0.
If this real-analytic function vanishes identically on (1/2, 1), then k11 (t) ≡ k22 (t) and k12 (t) ≡
k21 (t), which forces a1 = a2 and b1 = b2 , making W (t) a scalar multiple of R(θ) whose singular
t
value is at1 b1−t
+ a1−t
1
1 b1 , clearly nondecreasing on [1/2, 1]. Otherwise, the singular values of W (t)
are distinct (σ1 (t) > σ2 (t) > 0) outside a finite subset E ⊂ [1/2, 1]. Since f2 is continuous on
[1/2, 1] and real-analytic on (1/2, 1) \ E, it suffices to prove that f2′ (t) ≥ 0 at every t ∈ (1/2, 1) \ E.
Fix t ∈ (1/2, 1) \ E and write W = W (t), kij = kij (t), σ2 = s2 (W ) > 0, and let u2 =
(u2,1 , u2,2 )T ∈ R2 , v2 = (v2,1 , v2,2 )T ∈ R2 be real unit singular vectors satisfying W v2 = σ2 u2
and W T u2 = σ2 v2 .
Step 1: Exact four-sign law for (u2 , v2 ). Since a1 ≥ a2 > 0, b1 ≥ b2 > 0, and both exponents
t and 1 − t are strictly positive, the function x 7→ xt y 1−t + x1−t y t is nondecreasing in each
variable on (0, ∞). Therefore k11 ≥ k21 , k12 ≥ k22 , k11 ≥ k12 , and k21 ≥ k22 . Consequently:
(W T W )12 = −cs(k11 k12 − k21 k22 ) ≤ 0,
(W W T )12 = cs(k11 k21 − k12 k22 ) ≥ 0.

For any 2 × 2 real symmetric matrix αβ βγ with β ≤ 0, the eigenvector for its smaller eigenvalue
can be chosen in the closed first quadrant; hence replacing (u2 , v2 ) by (−u2 , −v2 ) if necessary,
we have v2,1 ≥ 0 and v2,2 ≥ 0. From σ2 u2,2 = sk21 v2,1 + ck22 v2,2 ≥ 0, we get u2,2 ≥ 0. Since
(W W T )12 ≥ 0, the minimizing eigenvector u2 of W W T satisfies u2,1 u2,2 ≤ 0; if u2,2 > 0 this
immediately forces u2,1 ≤ 0, while if u2,2 = 0 then v2,1 = v2,2 = 0 (impossible since c, s, kij > 0
and ∥v2 ∥ = 1). Thus we obtain the four-sign law
v2,1 ≥ 0,

v2,2 ≥ 0,

u2,1 ≤ 0,

u2,2 ≥ 0,

(8)

and in particular σ2 u2,1 = ck11 v2,1 − sk12 v2,2 ≤ 0, i.e.,
0 ≤ ck11 v2,1 ≤ sk12 v2,2 .

7

(9)


Step 2: Finite spectral-projection integral. Define the difference matrix
D := R(θ) ◦ δ,

t
δij := ati bj1−t − a1−t
i bj .

Differentiating W (t) entrywise yields W ′ (t) = (log Ã)D − D(log B̃), where Ã := diag(a1 , a2 ) and
B̃ := diag(b1 , b2 ), and by standard first-order perturbation of a simple singular value,
D
 E
f2′ (t) = ⟨u2 , W ′ (t)v2 ⟩ = u2 , (log Ã)D − D(log B̃) v2 .
Choose 0 < ε < min(a2 , b2 ) and R > max(a1 , b1 ). For every x ∈ (ε, R), log x − log ε =
RR
dλ
ε 1(λ,∞) (x) λ . Letting Pλ := 1(λ,∞) (Ã) and Qλ := 1(λ,∞) (B̃) be the diagonal spectral
projections, the constant (log ε)(ID − DI) = 0 cancels, giving the exact finite integral
Z R
dλ
f2′ (t) =
Φ(λ) ,
Φ(λ) := ⟨u2 , (Pλ D − DQλ )v2 ⟩ .
(10)
λ
ε
Step 3: Pointwise nonnegativity of Φ(λ) in every spectral regime. For each λ ∈ (ε, R) \
{a1 , a2 , b1 , b2 }, the pair of ranks (rA , rB ) := (rank Pλ , rank Qλ ) ∈ {0, 1, 2}2 determines Pλ D −
DQλ . Whenever rA = rB ∈ {0, 2}, Pλ D − DQλ = 0. The remaining seven cases reduce to four
by symmetry:
 Case (1, 1) (a1 > λ > a2 and b1 > λ > b2): Here δ12 > 0 (as a1 > b2 ) and δ21 < 0 (as
a2 < b1 ), while Pλ D − DQλ = −sδ0 21 −sδ0 12 . By (8),

Φ(λ) = (−u2,1 )sδ12 v2,2 + u2,2 s(−δ21 )v2,1 ≥ 0.
 Case (1, 0) (a1 > λ > a2 , b1 , b2 ): Here δ11 , δ12 > 0 and Pλ D − DQλ =

cδ11 −sδ12
0
0


, so

Φ(λ) = (−u2,1 )(sδ12 v2,2 − cδ11 v2,1 ) .
Since a1 > b1 ≥ b2 > 0 and u = 2t − 1 > 0, we have ab21 ≥ ab11 > 1 and therefore


δ12
u
a1
a1
u
δ11
= tanh
log
log
> 0.
≥ tanh
=
k12
2
b2
2
b1
k11
Combining this with (9) yields sδ12 v2,2 = kδ12
(sk12 v2,2 ) ≥ kδ11
(ck11 v2,1 ) = cδ11 v2,1 , whence
12
11
Φ(λ) ≥ 0 (formalized algebraically as Zhan28.thm2 case10 sign in Lean 4).

12
 Case (2, 1) (a1 ≥ a2 > λ and b1 > λ > b2 ): Here δ12 , δ22 > 0 and Pλ D − DQλ = 00 −sδ
cδ22 ,
so by (8),
Φ(λ) = (−u2,1 )sδ12 v2,2 + u2,2 cδ22 v2,2 ≥ 0.
 Case (2, 0) (a1 ≥ a2 > λ > b1 ≥ b2 ): Here all δij > 0 and Pλ D − DQλ = D, so

Φ(λ) = (−u2,1 )(sδ12 v2,2 − cδ11 v2,1 ) + u2,2 (sδ21 v2,1 + cδ22 v2,2 ) ≥ 0,
where the first term is nonnegative by the identical argument of Case (1, 0) and the second
is nonnegative by (8).
 Dual Cases (0, 1), (1, 2), (0, 2): Let J := diag(1, −1) and set ũ2 := −Jv2 = (−v2,1 , v2,2 )T
and ṽ2 := −Ju2 = (−u2,1 , u2,2 )T . Then W̃ := JW T J = R(θ) ◦ K T (the Hadamard
matrix with a and b exchanged) satisfies W̃ ṽ2 = −JW T u2 = σ2 ũ2 , W̃ T ũ2 = σ2 ṽ2 , and
(ũ2 , ṽ2 ) obeys the exact four-sign law (8): ṽ2,1 , ṽ2,2 , ũ2,2 ≥ 0 and ũ2,1 ≤ 0. Likewise
D̃ := J(−DT )J = R(θ) ◦ (−δ T ) is the difference matrix with a and b exchanged. Since J
commutes with diagonal matrices Pλ , Qλ and J 2 = I,

⟨u2 , (Pλ D − DQλ )v2 ⟩ = ⟨v2 , (Qλ (−DT ) − (−DT )Pλ )u2 ⟩ = ⟨ũ2 , (Qλ D̃ − D̃Pλ )ṽ2 ⟩.
Hence Cases (0, 1), (1, 2), and (0, 2) reduce identically to Cases (1, 0), (2, 1), and (2, 0),
respectively.
8


Thus Φ(λ) ≥ 0 for almost every λ ∈ (ε, R), and (10) gives f2′ (t) ≥ 0. Symmetry f2 (1 − t) = f2 (t)
yields nonincreasingness on [0, 1/2].

1 24 −7
∈ O(2, Q), A = diag(16, 1), and
Part (b) (Witness W1). Take Q25 := 25
7 24
++
T
1/4
B = Q25 diag(16, 256)Q25 ∈ H2 . Since a
= (2, 1) and b1/4 = (2, 4), the matrices W (1/2),
W (3/4), and W (1) are exact rational matrices with common denominator 25 (recorded verbatim in Appendix A). Their squared singular values satisfy the characteristic quadratics
qt (x) = x2 − T (t)x + D0 (t)2 = 0, where exact integer arithmetic (verified by W1 convexity and
logconvexity refutation in Lean 4 and verify zero float.py) certifies
q1/2 (202 ) < 0,

q3/4 (262 ) > 0 with 2 · 262 < T (3/4),

q1 (312 ) < 0.

By quadratic root separation (quad root lt of neg and quad root gt of pos),
f2 (1/2) < 20,

f2 (3/4) > 26,

f2 (1) < 31.

Hence 2f2 (3/4) > 52 > 51 > f2 (1/2) + f2 (1) (refuting convexity) and f2 (3/4)2 > 676 >
620 > f2 (1/2)f2 (1) (refuting log-convexity). To 12 decimal places, f2 (1/2) = 19.341942393845,
f2 (3/4) = 26.380928919297, and f2 (1) = 30.752516511353.
Part (c) (Sharpness of [0, 1] and Witness W2). To prove that monotonicity fails on
[1, 1 +
ε ∈ (0, 1), set s := b1+2h ∈ (0, 1),
√δ] for every δ > 0, put h := δ/2 > 0. For b ∈ (0, 1) and
c := 1 − s2 , A = diag(1, ε), and B = R(θ) diag(1, b)R(θ)T ∈ H++
where sin θ = s, cos θ = c.
2
For any fixed t > 1 (so 1 − t < 0), the entries of W (t) satisfy k11 = 2, k12 = b1−t + bt ,
k21 = ε1−t + εt , and k22 = ε1−t bt + εt b1−t . Rescaling W (t) by εt−1 as ε ↓ 0 gives
p
εt−1 det W (t) → 2c2 bt + s2 (bt + b1−t ),
εt−1 s1 (W (t)) → s2 + c2 b2t ,
whence f2 (t) = det W (t)/s1 (W (t)) converges as ε ↓ 0 to
ψb (t) :=

2c2 bt + s2 (bt + b1−t )
√
.
s2 + c2 b2t

Evaluating ψb at t = 1 + h and t = 1 + 2h with s = b1+2h and letting b ↓ 0 yields
2c2 + b2+4h + b1+2h
√
= 2,
b↓0
b2h + c2

lim ψb (1 + h) = lim
b↓0

2c2 + b2+4h + b √
√
= 2.
b↓0
1 + c2

lim ψb (1 + 2h) = lim
b↓0

Choosing b sufficiently small and then ε sufficiently small yields A, B ∈ H++
with f2 (1 + δ) <
2
f2 (1 + δ/2) (and symmetrically f2 (−δ) < f2 (−δ/2)).

1 11 −60
For a concrete rational certificate (Witness W2), take Q61 := 61
∈ O(2, Q), A =
60 11
++
T
diag(16, 1), and B = Q61 diag(8, 32)Q61 ∈ H2 . At t = 2 and t = 3, both W (2) and W (3) are exact rational matrices; exact integer arithmetic (W2 nonmonotonicity outside unit interval)
certifies
q2 (252 ) > 0 with 2 · 252 < T (2),
q3 (252 ) < 0,
whence f2 (3) < 25 < f2 (2). To 12 decimal places, f2 (2) = 27.521887792906 > 22.879224208877 =
f2 (3).

5

Proof of Theorem 1.3: Sharp Phase Transition for sn (M (t))

Proof of Theorem 1.3. Part (a). By continuity applied to A + εI, B + εI (ε ↓ 0) and symmetry
t ↔ 1 − t, it suffices to prove the inequality for A, B ∈ H++
and t ∈ [3/4, 1]. Put u := 2t − 1 ∈
n
1−u
[1/2, 1], so 1 − t = 2 ∈ [0, 1/4].

9


By simultaneous scaling (A, B) 7→ (λA, λB) (λ > 0), we may assume without loss of generality
that sn (A1/2 B 1/2 ) = 1, i.e., sn (2A1/2 B 1/2 ) = 2. Since sn (X) = ∥X −1 ∥−1
op for invertible X, the
normalization sn (A1/2 B 1/2 ) = 1 gives
∥B −1/2 A−1/2 ∥op = 1 =⇒ A−1/2 B −1 A−1/2 ⪯ I ⇐⇒ B −1 ⪯ A.
Using the factorization (6), we must prove that
1−u

1−u

MA,B (t)−1 op = B − 2 (Au + B u )−1 A− 2

1
≤ .
2
op

Set C := Au ≻ 0, D := B u ≻ 0, and θ := 1−u
u . Because u ∈ [1/2, 1], we have both u ∈ (0, 1] and
θ ∈ [0, 1]. By the Löwner-Heinz theorem, x 7→ xu is operator monotone on (0, ∞) for u ∈ (0, 1],
so B −1 ⪯ A implies
D−1 = (B −1 )u ⪯ Au = C.
(11)
Moreover, B −(1−u)/2 = D−θ/2 and A−(1−u)/2 = C −θ/2 , so it suffices to prove that for all
C, D ∈ H++
satisfying (11) and all θ ∈ [0, 1],
n
D−θ/2 (C + D)−1 C −θ/2

1
≤ .
2
op

(12)

Endpoint θ = 0 (t = 1). By (11) and the scalar inequality x−1 + x ≥ 2 for x > 0, we have
C + D ⪰ D−1 + D ⪰ 2I. Taking inverses yields 0 ≺ (C + D)−1 ⪯ 21 I, so ∥(C + D)−1 ∥op ≤ 12 .
Endpoint θ = 1 (t = 3/4). We prove ∥D−1/2 (C + D)−1 C −1/2 ∥op ≤ 12 . Squaring the operator
norm and inverting positive definite operators, this bound is equivalent to
1
1
C −1/2 (C + D)−1 D−1 (C + D)−1 C −1/2 ⪯ I ⇐⇒ (C + D)−1 D−1 (C + D)−1 ⪯ C
4
4
−1
⇐⇒ (C + D)D(C + D) ⪰ 4C .
Define X := D1/2 CD1/2 ≻ 0 and Y := D2 ≻ 0. Conjugating (11) by D1/2 gives X ⪰ I, so
P := X − I ⪰ 0 and X −1 ⪯ I. Notice that

2
D1/2 (C + D)D(C + D)D1/2 = D1/2 CD1/2 + D2 = (I + P + Y )2 ,
while C −1 = D1/2 X −1 D1/2 gives
4D1/2 C −1 D1/2 = 4DX −1 D ⪯ 4D2 = 4Y.
By the exact noncommutative ring identity (formalized in Lean 4 as Zhan28.noncomm loewner
endpoint identity),
(I + P + Y )2 − 4Y = (P + Y − I)2 + 4P.
(13)
Because P + Y − I ∈ Hn is Hermitian, (P + Y − I)2 ⪰ 0, and 4P ⪰ 0. Hence (I + P + Y )2 ⪰
4Y ⪰ 4D1/2 C −1 D1/2 . Conjugating by D−1/2 yields (C + D)D(C + D) ⪰ 4C −1 , proving (12) at
θ = 1.
Interpolation for θ ∈ (0, 1). Fix arbitrary unit vectors x, y ∈ Cn and consider the scalar
entire function
D
E
h(z) := x, D−z/2 (C + D)−1 C −z/2 y ,
0 ≤ Re z ≤ 1.
On the strip 0 ≤ Re z ≤ 1, h is holomorphic and bounded. Because D−iη/2 and C −iη/2 are
unitary for every η ∈ R, the two boundary estimates give
1
|h(iη)| ≤ ∥(C + D)−1 ∥op ≤ ,
2

1
|h(1 + iη)| ≤ ∥D−1/2 (C + D)−1 C −1/2 ∥op ≤ .
2
10


By Hadamard’s three-lines theorem, |h(θ)| ≤ 21 for all θ ∈ [0, 1]. Taking the supremum over unit
vectors x, y ∈ Cn establishes (12) and completes the proof of Part (a).
Part (b). Fix n ≥ 3 and, by symmetry, t ∈ (1/2, 3/4). Consider the symmetric involutory
orthogonal matrix
√ 

1/2
1/2
1/ √2

Qbot :=  1/2
QTbot = Qbot = Q−1
1/2
bot .
√ −1/ 2 ∈ O(3),
√
0
1/ 2 −1/ 2
(3)

(3)

(3)

For any parameter L ≥ 2, define AL := diag(L, 1, L−1 ) and BL := Qbot AL Qbot ∈ H++
3 .
(3)
By (5), ML (τ ) has the same singular values as WL (τ ) := Qbot ◦ KL (τ ).
At τ = 1/2, we have WL (1/2) = 2DL Qbot DL where DL = diag(L1/2 , 1, L−1/2 ), so
 1 −1

1 −1/2
√1
2L
2L
2
1 −1
1
1
−1
− √12 L1/2 
WL (1/2)−1 = DL
Qbot DL
=  12 L−1/2
.
2
2
2
1
1/2
√1
√
− 2L
0
2
Its squared Frobenius norm is 14 (L + 54 + 12 L−1 + 14 L−2 ) ≤ 41 (L + 2) ≤ L for all L ≥ 2, whence
∥WL (1/2)−1 ∥op ≤ ∥WL (1/2)−1 ∥F ≤ L1/2 and therefore
s3 (WL (1/2)) ≥ L−1/2

∀ L ≥ 2.

At τ = t ∈ (1/2, 3/4), the real symmetric matrix WL (t) is


L c12 c13
Lt + L1−t
L2t−1 + L1−2t
√
WL (t) = c12 1 c23  , c12 =
,
, c13 =
2
2
c
c
0
13

(14)

c23 = −

23

L−t + Lt−1
√
.
2

The top-left 2 × 2 determinant simplifies identically (Zhan28.thm3 cramer det identity) to
∆12 := L − c212 = −

2

1 t
L
L(x − 1)2
L − L1−t = − x + x−1 − 2 = −
< 0,
4
4
4x

x := L2t−1 > 1.

Solving the first two linear equations (WL (t)v)1 = (WL (t)v)2 = 0 with v3 = 1 yields the unique
test vector v = (v1 , v2 , 1)T ∈ R3 given by v1 = (−c13 + c12 c23 )/∆12 and v2 = (c12 c13 − Lc23 )/∆12 .
Direct algebraic expansion of the third component (WL (t)v)3 = c13 v1 + c23 v2 gives

4x x2 + x−2 + 23 (x + x−1 ) + 3
−c213 + 2c12 c13 c23 − Lc223
(WL (t)v)3 =
=
.
∆12
L(x − 1)2
Let L ≥ 21/(2t−1) (note 21/(2t−1) > 4 since 0 < 2t − 1 < 1/2), so that x = L2t−1 ≥ 2. Then
x − 1 ≥ x/2 and
3
1 3
3 3
x2 + x−2 + (x + x−1 ) + 3 ≤ x2 + + x2 + + x2 ≤ 3x2 .
2
4 4
4 4
Because ∥v∥2 ≥ |v3 | = 1, Courant-Fischer gives
s3 (WL (t)) ≤

∥WL (t)v∥2
4x · 3x2
48x
≤ |(WL (t)v)3 | ≤
=
= 48L2t−2 .
2
∥v∥2
L(x /4)
L

Combining this with (14) gives
s3 (WL (t))
L→∞
≤ 48L2t−3/2 −−−−→ 0,
s3 (WL (1/2))
11


because 2t − 3/2 < 0 for all t ∈ (1/2, 3/4).
(3)
(3)
To extend to all n ≥ 3, set AL := L2 In−3 ⊕ AL and BL := L2 In−3 ⊕ BL . For every τ ∈ [0, 1]
and L ≥ 2, every entry of WL (τ ) has magnitude at most L, so ∥WL (τ )∥op ≤ ∥WL (τ )∥F ≤ 3L <
2L2 (for L ≥ 2). Hence the (n − 3) appended singular values equal 2L2 > s1 (WL (τ )), leaving
sn (MAL ,BL (τ )) = s3 (WL (τ )) for both τ = 1/2 and τ = t. Letting L → ∞ completes the
proof.
Remark 5.1 (Concrete Rational Witness W4). Replacing Qbot by the Pythagorean rational
orthogonal matrix


16 12
15
1 
12
9
−20 ∈ O(3, Q)
Qrat :=
25
15 −20
0
and taking a = b = (256, 1, 1/256) (a1/8 = (2, 1, 1/2)) gives exact rational matrices W (1/2)
1
and W (5/8) with s3 (M (5/8))2 < 50
< s3 (M (1/2))2 (certified in Lean 4 as W4 j3 inner
regime refutation), giving s3 (M (5/8))/s3 (M (1/2)) = 0.797633714948.

6

Proof of Theorem 1.4: Intermediate Singular-Value Collapse

Proof of Theorem 1.4. Fix n ≥ 3, 2 ≤ j ≤ n − 1, and t ∈ (0, 1) \ {1/2}. Define
√
2 2
α = α(t) := t
.
2 + 21−t
√
Since t ̸= 1/2, strict AM-GM gives 2t + 21−t > 2 2, so α ∈ (0, 1). Consider the explicit 3 × 3
matrix
√


1
α
2α
√
1 
Q(α) :=
α
− 2α .
√
√1
1+α
− 2α
2α 1 − α
Direct inspection shows Q(α)T Q(α) = I3 : each row has squared norm (1 + α2 + 2α)/(1 + α)2 = 1
or (4α + (1 − α)2 )/(1 + α)2 = 1, and all pairwise row inner products vanish identically. Thus
Q(α) ∈ O(3).
(3)
(3)
For ε ≥ 0, set Aε := diag(2, 1, ε) and Bε := Q(α) diag(2, 1, ε)Q(α)T , which lie in H++
3
(3)
for every ε > 0. By (5) (with U = I and V = Q(α)), Mε (τ ) has the same singular values as
Wε (τ ) := Q(α) ◦ Kε (τ ). At the rank-2 boundary ε = 0, the third row and column of W0 (τ )
vanish identically for all τ ∈ (0, 1), and the top-left 2 × 2 subblock is


4
α(2τ + 21−τ )
f0 (τ ) = 1
W
.
2
1 + α α(2τ + 21−τ )
Evaluate its determinant at τ = 1/2 and at τ = t:
8(1 − α)
8(1 − α2 )
=
> 0,
2
(1 + α)
1+α
2 t
1−t 2
f0 (t) = 8 − α (2 + 2 ) = 8 − 8 = 0.
det W
(1 + α)2
(1 + α)2

f0 (1/2) =
det W

(3)

(3)

(3)

(3)

Consequently, s1 (M0 (t)) > 0, s2 (M0 (t)) = 0, and s1 (M0 (1/2)) ≥ s2 (M0 (1/2)) > 0. By
continuity of singular values in ε ≥ 0 (since 0τ = 0 and 01−τ = 0 for τ ∈ (0, 1)),
(3)

lim

s2 (Mε (t))

ε↓0 s (M (3) (1/2))
ε
2

=

0
(3)
s2 (M0 (1/2))

12

= 0,


(3)

and likewise limε↓0

(3)

s1 (Mε (t))s2 (Mε (t))
(3)
(3)
s1 (Mε (1/2))s2 (Mε (1/2))

= 0 (used in Theorem 1.1(b)).
(3)

(3)

Finally, for arbitrary n ≥ 3 and 2 ≤ j ≤ n−1, pick C > supε∈(0,1] (s1 (Mε (t))+s1 (Mε (1/2)))
(3)

(3)

and δε ∈ (0, ε) with 2δε < min(s3 (Mε (1/2)), s3 (Mε (t))), and set
Aε := CIj−2 ⊕ A(3)
ε ⊕ δε In−j−1 ,

Bε := CIj−2 ⊕ Bε(3) ⊕ δε In−j−1 ∈ H++
n .

(3)

Then sj (MAε ,Bε (τ )) = s2 (Mε (τ )) for τ ∈ {1/2, t}, so the ratio converges to 0 as ε ↓ 0.
Remark 6.1 (Concrete Rational Witness W3). Setting α = 1/2 yields the pure rational orthogonal
2 1 2 
matrix Q(1/2) = 13 1 2 −2 ∈ O(3, Q). With a = b = (81, 1, 1/256) (a1/4 = (3, 1, 1/4)), exact
−2 2 1

cubic root separation (W3 j2 and compound2 refutation in Lean 4) simultaneously certifies
s2 (M (3/4))2 <

4
< 1 < s2 (M (1/2))2
5

and

(s1 s2 )(M (3/4))2 < (s1 s2 )(M (1/2))2 ,

with numerical ratios
(s1 s2 )(M (3/4))
= 0.768780514096.
(s1 s2 )(M (1/2))

s2 (M (3/4))
= 0.763333824080,
s2 (M (1/2))

7

Proof of Theorem 1.5: Midpoint-Curvature Identity and Sign
Rigidity

Proof of Theorem 1.5. Write t = 1/2 + ε. Expanding A1/2±ε = A1/2 e±εX and B 1/2∓ε =
e∓εY B 1/2 in powers of ε yields

ε2
X 2 M0 − 2XM0 Y + M0 Y 2 + O(ε3 ),
2

ε2
X 2 M0 − 2XM0 Y + M0 Y 2 + O(ε3 ).
A1/2−ε B 1/2+ε = M0 − ε(XM0 − M0 Y ) +
2

A1/2+ε B 1/2−ε = M0 + ε(XM0 − M0 Y ) +

Adding the two expansions cancels the O(ε) term identically:
M (1/2 + ε) = 2M0 + ε2 N + O(ε4 ),

N := X 2 M0 − 2XM0 Y + M0 Y 2 .

Hence the Hermitian Gram matrix G(ε) := M (1/2 + ε)∗ M (1/2 + ε) is a real-analytic function
of η := ε2 given by
G(ε) = 4M0∗ M0 + 2η(M0∗ N + N ∗ M0 ) + O(η 2 ).
Since σj2 > 0 is a simple eigenvalue of 4M0∗ M0 with unit eigenvector vj , standard analytic
eigenvalue perturbation (the Hellmann-Feynman formula in η) shows that λj (η) := fj (1/2 + ε)2
is real-analytic near η = 0 with
λj (η) = σj2 + 4η Re⟨M0 vj , N vj ⟩ + O(η 2 ) = σj2 + 2ησj Re⟨uj , N vj ⟩ + O(η 2 ),
where we used M0 vj = (σj /2)uj . Taking the positive square root yields
fj (1/2 + ε) = σj + ε2 Re⟨uj , N vj ⟩ + O(ε4 ),
so fj′ (1/2) = 0 and fj′′ (1/2) = 2 Re⟨uj , N vj ⟩. Since X and Y are Hermitian, M0 vj = (σj /2)uj ,
and M0∗ uj = (σj /2)vj , we compute
2 Re⟨uj , N vj ⟩ = 2 Re⟨Xuj , XM0 vj ⟩ + 2 Re⟨M0∗ uj , Y 2 vj ⟩ − 4 Re⟨Xuj , M0 Y vj ⟩
= σj ∥Xuj ∥22 + σj ∥Y vj ∥22 − 4 Re⟨Xuj , M0 Y vj ⟩,
13


which proves (4).
Part (a). For j = 1, ∥M0 ∥op = σ1 /2, so Cauchy-Schwarz gives 4|⟨Xu1 , M0 Y v1 ⟩| ≤
2σ1 ∥Xu1 ∥2 ∥Y v1 ∥2 , whence f1′′ (1/2) ≥ σ1 (∥Xu1 ∥2 − ∥Y v1 ∥2 )2 ≥ 0.
Part (b). Let n = 2 and j = 2 with simple singular value σ2 < σ1 . Write σ̃k := σk /2
(k = 1, 2), so M0 = σ̃1 u1 v1∗ + σ̃2 u2 v2∗ . Expand Xu2 = c1 u1 + c2 u2 and Y v2 = d1 v1 + d2 v2 in the
orthonormal bases {u1 , u2 } and {v1 , v2 }, where ck = ⟨uk , Xu2 ⟩ and dk = ⟨vk , Y v2 ⟩. Substituting
into (4) yields

f2′′ (1/2) = 2σ̃2 |c2 − d2 |2 + 2σ̃2 |c1 |2 + |d1 |2 − 4σ̃1 Re(c̄1 d1 ).
(15)
If A or B is a scalar multiple of I2 , then X or Y is scalar, so c1 = 0 or d1 = 0, giving c̄1 d1 = 0 and
f2′′ (1/2) ≥ 0. Otherwise, A has distinct eigenvalues a1 > a2 > 0 and B has distinct eigenvalues
b1 > b2 > 0. By two-point Lagrange interpolation on the spectrum of a 2 × 2 Hermitian matrix,
there exist real constants α̃0 , β0 and strictly positive slopes
α̃1 :=

log(a1 /a2 )
−1 > 0,
a−1
2 − a1

β1 :=

log(b1 /b2 )
>0
b1 − b2

such that X = log A = α̃0 I2 − α̃1 A−1 and Y = log B = β0 I2 + β1 B. Since u1 ⊥ u2 and v1 ⊥ v2 ,
the identity terms drop out:
c1 = −α̃1 ⟨u1 , A−1 u2 ⟩,

d1 = β1 ⟨v1 , Bv2 ⟩.

Using vk = σ̃k M0−1 uk = σ̃k B −1/2 A−1/2 uk (k = 1, 2), we compute
D
E
d1 = β1 σ̃1 σ̃2 B −1/2 A−1/2 u1 , BB −1/2 A−1/2 u2 = β1 σ̃1 σ̃2 ⟨u1 , A−1 u2 ⟩.
Multiplying c̄1 and d1 gives the exact two-dimensional sign-rigidity identity
c̄1 d1 = −α̃1 β1 σ̃1 σ̃2 ⟨u1 , A−1 u2 ⟩

2

≤ 0.

Substituting Re(c̄1 d1 ) ≤ 0 into (15) proves f2′′ (1/2) ≥ 0 (formalized algebraically as Zhan28.
thm5 n2 sign rigidity nonneg).
Part (c) (Witnesses W5a and W5b). For any Q ∈ O(3, Q) and L = m2 (m ∈ Z≥2 ), put
a = b = (L, 1, L−1 ), A(3) = diag(a), and B (3) = Q diag(a)QT . Then X = log A(3) = (log L)J0 ,
f0 QT , where J0 := diag(1, 0, −1)
Y = log B (3) = Q((log L)J0 )QT , and M0 = A1/2 B 1/2 = M
f0 := diag(m, 1, m−1 )Q diag(m, 1, m−1 ) is an exact rational matrix. Setting ṽj := QT vj ,
and M
f0 ṽj = σ̃j uj , ∥Y vj ∥2 = (log L)∥J0 ṽj ∥2 , and ⟨Xuj , M0 Y vj ⟩ = (log L)2 ⟨J0 uj , M
f0 J0 ṽj ⟩,
we have M
so (4) factors as

f0 J0 ṽj ⟩.
fj′′ (1/2) = (log L)2 · Kj ,
Kj := 2σ̃j ∥J0 uj ∥22 + ∥J0 ṽj ∥22 − 4⟨J0 uj , M
Exact rational Davis-Kahan enclosure (verify/verify zero float.py, cross-checked by central
finite differences at 100-digit working precision in verify/hp check.py) certifies:
 Witness W5a (n = 3, j = 2): Q = Q(1/2), L = 25 (m = 5) yields a simple singular value
σ2 > 0, K2 = −0.087187805349 < 0, and f2′′ (1/2) = −0.903366938667 < 0.
 Witness W5b (n = 3, j = 3): Q = Qrat , L = 64 (m = 8) yields a simple singular value
σ3 > 0, K3 = −0.044327749115 < 0, and f3′′ (1/2) = −0.766706423855 < 0.
(3)

(3)

For general n ≥ 3: if 2 ≤ j ≤ n − 1, form CIj−2 ⊕ AW5a ⊕ δIn−j−1 and CIj−2 ⊕ BW5a ⊕ δIn−j−1
(3)
(3)
(3)
(3)
(3)
with 2C > σ1 (AW5a , BW5a ) and 0 < 2δ < σ3 (AW5a , BW5a ); if j = n, form CIn−3 ⊕ AW5b and
(3)
(3)
(3)
CIn−3 ⊕ BW5b with 2C > σ1 (AW5b , BW5b ). In every case, the j-th singular value at t = 1/2
remains simple and inherits the strictly negative second derivative fj′′ (1/2) < 0.
14


Proposition 7.1 (Strict Local Maximum at t = 1/2 for Intermediate Compound Q
Products). For
++
every n ≥ 3 and every 2 ≤ k ≤ n − 1, there exist A, B ∈ Hn such that Πk (t) := ki=1 fi (t; A, B)
is smooth near t = 1/2 and satisfies Π′k (1/2) = 0 and Π′′k (1/2) < 0.
Proof. For Witness W3 (Q = Q(1/2), A(3) = diag(81, 1, 1/256), B (3) = Q diag(81, 1, 1/256)QT ),
the three midpoint singular values σ1 > σ2 > σ3 > 0 are simple. Because f1′ (1/2) = f2′ (1/2) = 0,
the product rule gives Π′2 (1/2) = 0 and
Π′′2 (1/2) = f1′′ (1/2)f2 (1/2) + f1 (1/2)f2′′ (1/2).
Evaluating f1′′ (1/2) and f2′′ (1/2) via (4) in the exact rational Davis-Kahan enclosure (verify/
verify zero float.py, cross-checked by central finite differences in verify/hp check.py) certifies
Π′′2 (1/2) = −1173.434961054 < 0. For n ≥ 3 and 2 ≤ k ≤ n − 1, pick 2C > σ1 and 0 < 2δ < σ3 ,
and form
A := CIk−2 ⊕ A(3) ⊕ δIn−k−1 ,

B := CIk−2 ⊕ B (3) ⊕ δIn−k−1 ∈ H++
n .

Near t = 1/2, this multiplies Π2 (t) by (2C)k−2 > 0, preserving Π′′k (1/2) = (2C)k−2 Π′′2 (1/2) <
0.

8

Formal Verification and Reproducibility Scope

All computational claims and algebraic skeletons are organized into a five-layer verification
package in the public MIT repository:
https://github.com/lluiseriksson/heinz-singular-values-classification
1. Exact rational certification: The script verify/verify zero float.py uses pure Python
fractions.Fraction arithmetic with AST audit (0, 0, 0) (zero floating-point literals,
zero floating-point or scientific library imports, and zero float or complex calls). It
certifies W1 through W4, W5a, W5b, W3 compound curvature, and W6, and writes
verify/constants.json.
2. High-precision cross-check (verify/hp check.py): Independent mpmath script running
at 100-digit working precision, verifying agreement within 10−11 against the 12-decimal
constants in verify/constants.json (and 10−8 for the 9-decimal compound curvature of
W3), together with the Qbot bound 48L2t−3/2 , the Q(α) rank-2 limit, the sharpness limit
of Theorem 1.2(c), strictly positive definite regularization of W6, and Audenaert’s 2007
rank-2 example (3).
3. Adversarial test suite (tests/test zhan28.py): Regression and negative-control suite
run under pytest -W error, testing Theorems 1.1 through 1.5 across real and complex
Hermitian matrices and direct-sum lifts n = 4, 5, 6.
4. Lean 4.36.0 formalization (lean/Zhan28.lean and lean/AuditAxioms.lean): Built
with -DwarningAsError=true, zero Mathlib dependencies (Init-only), zero sorry, admit, or
native decide, and audited standard axioms ⊆ {propext, Quot.sound}.
Table 2 records the exact correspondence between paper theorems and Lean 4 declarations.
Analytical components relying on complex analysis (Hadamard three-lines theorem), operator
monotonicity (Löwner-Heinz theorem), Weyl-Horn majorization, and analytic eigenvalue perturbation are proved in full detail in Sections 3 through 6 of this paper and are not formalized in
the Init-only Lean module.

15


Table 2: Honest scope mapping between paper results and Lean 4.36.0 declarations in
lean/Zhan28.lean (standard axioms ⊆ {propext, Quot.sound}).
Paper Result

Lean 4 Declaration(s)

Formalized Scope

Thm. 1.2(a)
Thm. 1.2(b)

thm2 case10 sign
W1 Q25 orth, W1 matrices exact,
W1 convexity and logconvexity refutation
W2 Q61 orth,
W2 nonmonotonicity outside unit interval
noncomm loewner endpoint identity
thm3 cramer det identity, W4 Qrat orth,
W4 j3 inner regime refutation, cubic *
W3 Qhalf orth,
W3 j2 and compound2 refutation
thm5 j1 curvature nonneg,
thm5 n2 sign rigidity nonneg

Ordered-ring sign inequality for Case (1, 0)
Exact W1 quadratic root bounds (f2 ( 12 ) < 20,
f2 ( 43 ) > 26, f2 (1) < 31) + quad root *
Exact W2 root separation at τ = 25
(f2 (3) < 25 < f2 (2))
Exact noncommutative ring identity (13)
Cramer identity + exact W4 Sylvester PD
1
< s3 ( 12 )2 )
and cubic separation (s3 ( 58 )2 < 50
Exact W3 Sylvester PD, cubic separation
(s2 ( 43 )2 < 45 < 1 < s2 ( 12 )2 ) and s1 s2 gap
Curvature nonnegativity algebraic skeletons
for j = 1 and n = 2 sign rigidity

Thm. 1.2(c)
Thm. 1.3(a)
Thm. 1.3(b)
Thms. 1.1(b), 1.4
Thm. 1.5(a),(b)

A

Exact Rational Certificate Parameters and Constants

For complete self-contained reproducibility, we record every matrix parameter and certified
constant verbatim (matched digit-for-digit to verify/constants.json). In each witness below,
A = diag(a) and B = Q diag(b)QT , so U = I, V = Q, and U ∗ MA,B (t)V = W (t) = Q ◦ K(t).
Witness W1 (Theorem 1.2(b): n = 2 non-convexity and non-log-convexity).


1 24 −7
,
a = (16, 1),
b = (16, 256).
Q25 =
25 7 24
The exact rational matrices 25W (t) are


768 −1120
768 −896
,
, 25W (3/4) =
25W (1/2) =
70
1632
56
768


25W (1) =


768 −1904
,
119 6168

with exact squared Frobenius norms and determinants
79424
,
25
4512548
T (3/4) =
,
625
1690937
T (1) =
,
25
T (1/2) =

D0 (1/2) = 1024,
1331776
,
625
198544
D0 (1) =
,
25

D0 (3/4) =

f2 (1/2) = 19.341942393845,
f2 (3/4) = 26.380928919297,
f2 (1) = 30.752516511353.

Convexity excess: f2 (3/4) − 12 (f2 (1/2) + f2 (1)) = 1.333699466698 > 0.
Witness W2 (Theorem 1.2(c): n = 2 non-monotonicity for t > 1).


1 11 −60
Q61 =
,
a = (16, 1),
b = (8, 32).
61 60 11
Exact certified values at t = 2, 3:
f2 (2) = 27.521887792906,

f2 (3) = 22.879224208877,

16

f2 (3)
= 0.831310133267 < 1.
f2 (2)


Witness W3 (Theorems 1.1(b) and 1.4: n = 3, j = 2 and 2-compound failure at
t = 3/4).




2 1 2
1
1
1 2 −2 ,
.
Q(1/2) =
a = b = 81, 1,
3
256
−2 2 1
The exact integer-scaled matrices 384W (t) are


41472 2304 288
384W (1/2) =  2304 512 −32 ,
−288
32
1




41472 3840 1740
512 −68  .
384W (3/4) =  3840
−1740 68
1

Certified singular values and 2-compound products:
s2 (M (1/2)) = 1.012259749198,

s2 (M (3/4)) = 0.772692105317,

(s1 s2 )(M (1/2)) = 109.669790298546,

(s1 s2 )(M (3/4)) = 84.311997766538,

with ratios s2 (M (3/4))/s2 (M (1/2)) = 0.763333824080 and (s1 s2 )(M (3/4))/(s1 s2 )(M (1/2)) =
0.768780514096, and midpoint 2-compound curvature Π′′2 (1/2) = −1173.434961054 < 0.
Witness W4 (Theorem 1.3(b): n = 3, j = 3 inner-regime failure at t = 5/8).




16 12
15
1 
1

12
9
−20 ,
a = b = 256, 1,
.
Qrat =
25
256
15 −20
0
The exact integer-scaled matrices 6400W (t) are


2097152 98304 7680
4608 −640 ,
6400W (1/2) =  98304
7680
−640
0


2097152 122880 16320
4608
−800  .
6400W (5/8) =  122880
16320
−800
0
Certified smallest singular values:
s3 (M (1/2)) = 0.153922125893,

s3 (M (5/8)) = 0.122773477089,

with ratio s3 (M (5/8))/s3 (M (1/2)) = 0.797633714948.
Witnesses W5a and W5b (Theorem 1.5(c): strict local maxima at t = 1/2).
 W5a (j = 2): Q = Q(1/2), a = b = (25, 1, 1/25) yields K2 = −0.087187805349 and
f2′′ (1/2) = −0.903366938667.
 W5b (j = 3): Q = Qrat , a = b = (64, 1, 1/64) yields K3 = −0.044327749115 and
f3′′ (1/2) = −0.766706423855.

Witness W6 (Remark 3.2: n = 3 failure of log-convexity
for f1 (t)). With R = 4096,

2 1 , the rescaled operator norm g(r) =
a = (1, R2 , 0), b = (R, R3 , 0), t0 = 3/4, and H = −2
2
df1 (t0 + logR r) satisfies
g(3/4) = 2.349394997838,

g(1) = 3,

g(4/3) = 3.787944421635,

with product g(3/4)g(4/3) = 8.899377676278 < 9 = g(1)2 .
17


References
[1] K. M. R. Audenaert, A singular value inequality for Heinz means, Linear Algebra Appl.
422 (2007), 279-283; arXiv:math/0609130 (2006).
[2] R. Bhatia and C. Davis, More matrix forms of the arithmetic-geometric mean inequality,
SIAM J. Matrix Anal. Appl. 14 (1993), 132-136; see also R. Bhatia and C. Davis, A
Cauchy-Schwarz inequality for operators with applications, Linear Algebra Appl. 223/224
(1995), 119-129.
[3] R. Bhatia and F. Kittaneh, On the singular values of a product of operators, SIAM J. Matrix
Anal. Appl. 11 (1990), 272-277.
[4] J.-C. Bourin and J. Shao, Convex maps on Rn and positive definite matrices, C. R. Math.
Acad. Sci. Paris 358 (2020), no. 6, 645-649.
[5] E. Heinz, Beiträge zur Störungstheorie der Spektralzerlegung, Math. Ann. 123 (1951),
415-438.
[6] A. Horn, On the singular values of a product of completely continuous operators, Proc. Natl.
Acad. Sci. USA 36 (1950), no. 7, 374-375.
[7] Y. Tao, More results on singular value inequalities of matrices, Linear Algebra Appl. 416
(2006), 724-729.
[8] H. Weyl, Inequalities between the two kinds of eigenvalues of a linear transformation, Proc.
Natl. Acad. Sci. USA 35 (1949), 408-411.
[9] X. Zhan, Some research problems on the Hadamard product and singular values of matrices,
Linear Multilinear Algebra 47 (2000), 191-194.
[10] X. Zhan, Matrix Inequalities, Lecture Notes in Mathematics, vol. 1790, Springer, Berlin,
2002.
[11] X. Zhan, Open problems in matrix theory, in Proceedings of the Fourth International Congress
of Chinese Mathematicians (ICCM 2007), Higher Education Press and International Press,
2008 (Problem 28); see also X. Zhan, Matrix Theory, Graduate Studies in Mathematics,
vol. 147, AMS, Providence, RI, 2013.

18

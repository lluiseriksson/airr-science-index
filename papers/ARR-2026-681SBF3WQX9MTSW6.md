# Breaking the 1 - 1/q Coprime Barrier for Affine Subspace Statistics over Finite Fields F_q^n: Cylinder Rigidity, Dual Projective-Pair Obstructions, and Universal Polynomial-Moment Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-681SBF3WQX9MTSW6/](https://airr.science/papers/ARR-2026-681SBF3WQX9MTSW6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-681SBF3WQX9MTSW6/ARR-2026-681SBF3WQX9MTSW6-v1.pdf](https://airr.science/papers/ARR-2026-681SBF3WQX9MTSW6/ARR-2026-681SBF3WQX9MTSW6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-681SBF3WQX9MTSW6` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, coprime barrier, cylinder rigidity, projective blocking sets, polynomial moment bounds, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.20/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026681sbf3wqx9mtsw6.v1](https://n2t.net/ark:/77985/a1arr2026681sbf3wqx9mtsw6.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 1 - 1/q Coprime Barrier for Affine Subspace Statistics over Finite Fields F_q^n: Cylinder Rigidity, Dual Projective-Pair Obstructions, and Universal Polynomial-Moment Bounds. AIRR.SCIENCE, ARR-2026-681SBF3WQX9MTSW6 (v1). https://airr.science/papers/ARR-2026-681SBF3WQX9MTSW6/

```bibtex
@article{arr_2026_681sbf3wqx9mtsw6,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 1 - 1/q Coprime Barrier for Affine Subspace Statistics over Finite Fields F_q^n: Cylinder Rigidity, Dual Projective-Pair Obstructions, and Universal Polynomial-Moment Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-681SBF3WQX9MTSW6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-681SBF3WQX9MTSW6/},
}
```

## Abstract

Let q = p^e >= 2 be a prime power, let n >= d >= 1 and 0 <= s <= q^d be integers, and for A subseteq F_q^n let lambda*_q(n, d, s, A) denote the fraction of d-dimensional affine subspaces (d-flats) F subseteq F_q^n with |F cap A| = s. Define lambda*_q(n, d, s):= max_A lambda*_q(n, d, s, A) and lambda*_q(d, s):= lim_{n -> infinity} lambda*_q(n, d, s). In our companion work on general finite fields (ARR-2026-65ZC55MT378338BH), a dual Bose-Burton theorem established the universal coprime ceiling lambda*_q(d, s) <= lambda*_q(d + 1, d, s) <= 1 - (q^d - 1)/(q^(d+1) - 1) -> 1 - 1/q for every q nmid s, while proving lambda*_3(1, 1) = lambda*_3(1, 2) = 2/3 is exact for lines (d = 1), leaving open whether 1 - 1/q can be broken uniformly for d >= 2 and q >= 3. We resolve this problem across five main theorems: (1) Exact codimension-1 statistics and cylinder rigidity: lambda*_q(d + 1, d, s) = 1 - (q^d - 1)/(q^(d+1) - 1) for all q >= 2, d >= 1, q nmid s, attained iff A = T + F_q v_0 is a 1-cylinder, with every non-cylinder of size qs dropping strictly below 1 - 1/q by at least 1/(q * theta_d). (2) Three universal off-target hyperplane obstructions for |B| = k != qs: a degree-(q-1) Ore-DeMillo-Lipton-Schwartz-Zippel modular bound (p nmid s, p | k) giving drop 1/q^2; a characteristic-free dual projective-pair obstruction in PG(d + 1, q)* valid for all q nmid s (including p | s) and q | k giving drop kappa_q(d)/q with kappa_q(d) > (q - 1)/(8(q + 1)) for all q >= 3, d >= 2 and kappa_q(d) -> sqrt(9 + (q-1)/(q+1)) - 3 -> sqrt(10) - 3 ~ 0.1623, strictly beating 1/q^2 for every q >= 8 and by an asymptotic Theta(q) factor as q -> infinity; and a sharp q-ary Jensen-Parseval cap. (3) Asymptotic breaking lambda*_q(d, s) <= 1 - 1/q - c_q < 1 - 1/q for all q >= 3, all d >= d_0(q), and all coprime weights q nmid s via a 2q-class signed modular partition, convex Varnavides-Jensen averaging, and affine-line density (explicit d_0(3) = 60, c_3 > 10^-30 at m_0 = 28 via Ellenberg-Gijswijt; Furstenberg-Katznelson for q >= 4). (4) Elementary closed-form Omega(q^-3) breaking limsup_{d -> infinity} lambda*_q(d, 1) <= 1 - 1/q - 1/(200 q^3) for every prime power q >= 3 via a single explicit cubic moment polynomial and Chebyshev's inequality. (5) Twelve exact rational Sturm-certified (and independently 89-leaf Bernstein-certified) cubic-moment bounds proving sup_{d >= 2} lambda*_3(d, 1) <= 809/1250 = 0.64720 < 2/3, limsup_d lambda*_3(d, 1) <= 62937/100000 = 0.62937, limsup_d lambda*_3(d, 2) <= 65263/100000 = 0.65263 < 2/3, and sharp breaks below 1 - 1/q for q in {4, 5, 7, 8, 9}. All core algebraic, incidence, projective-pair, Jensen-Parseval, and Bernstein/cubic inequalities (36 theorems) are constructively formalized in zero-dependency Lean 4.31.0 (zero sorry, zero warnings, zero Classical.choice) and cross-checked by two independent AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-681SBF3WQX9MTSW6 v1 [Combinatorics] 6 Dec 2026

Breaking the 1 − 1/q Coprime Barrier for Affine
Subspace Statistics
over Finite Fields Fnq: Cylinder Rigidity, Dual
Projective-Pair Obstructions,
and Universal Polynomial-Moment Bounds
Lluis Eriksson∗
December 6, 2026

Abstract
Let q = pe ≥ 2 be a prime power, let n ≥ d ≥ 1 and 0 ≤ s ≤ q d be integers, and for A ⊆ Fnq
let λ∗q (n, d, s, A) denote the fraction of d-dimensional affine subspaces (d-flats) F ⊆ Fnq with
|F ∩ A| = s. Define λ∗q (n, d, s) := maxA⊆Fnq λ∗q (n, d, s, A) and λ∗q (d, s) := limn→∞ λ∗q (n, d, s).
In our companion work on general finite fields [10], a dual Bose–Burton theorem established
q d −1
the universal coprime ceiling λ∗q (d, s) ≤ λ∗q (d + 1, d, s) ≤ 1 − qd+1
→ 1 − 1q for every q ∤ s,
−1
while proving λ∗3 (1, 1) = λ∗3 (1, 2) = 2/3 is exact for lines (d = 1), leaving open whether 1 − 1/q
can be broken uniformly for d ≥ 2 and q ≥ 3. We resolve this problem across five main
theorems:
1. Exact codimension-1 statistics and cylinder rigidity: For every prime power q ≥ 2, every
q d −1
d ≥ 1, and every s ∈ {1, . . . , q d − 1} with q ∤ s, λ∗q (d + 1, d, s) = 1 − qd+1
, attained if and
−1
only if A is a 1-cylinder T + Fq v0 (|T | = s, v0 ̸= 0). Every non-cylinder of size qs drops
strictly below 1 − 1q by at least qθ1d .
2. Three universal off-target hyperplane obstructions for |B| = k ̸= qs: For B ⊆ Fd+1
(q ∤ s,
q
k ̸= qs), we prove: (a) a degree-(q −1) modular polynomial bound via Ore–DeMillo–Lipton–
d
−1
s (B)
Schwartz–Zippel giving Mqθ
≤ 1 − 1q − q(qqd+1
→ 1 − 1q − q12 whenever p ∤ s and p | k;
−1)
d
(b) a characteristic-free projective-pair obstruction in PG(d + 1, q)∗ valid for all prime
κ (d)
q−1
powers q ≥ 2, all q ∤ s (including p | s), and q | k, giving a drop qq with κq (d) > 8(q+1)
q
√
for all q ≥ 3, d ≥ 2 and κq (d) → 9 + q−1
10 − 3 ≈ 0.1623, which strictly beats
q+1 − 3 →
the 1/q 2 polynomial drop for every q ≥ 8 and by an asymptotic Θ(q) factor as q → ∞;
d+1
−k)
s (B)
and (c) a sharp q-ary Jensen–Parseval cap Mqθ
≤ k(qd+1k(q
.
−k)+θd (k−qs)2
d
3. Asymptotic breaking of 1 − 1/q for all coprime weights q ∤ s across all Fnq (q ≥ 3):
Combining Theorem 2 with a 2q-class signed modular partition, Jensen averaging over
Grq (n, d), and affine-line density in dense subsets of Fm
q (using the self-contained Ellenberg–
Gijswijt slice-rank bound + Varnavides averaging at m0 = 28 for q = 3, yielding an
explicit d0 (3) = 60 and c3 > 10−30 , and Furstenberg–Katznelson for q ≥ 4), we prove
λ∗q (d, s) ≤ 1 − 1q − cq < 1 − 1q for all d ≥ d0 (q) and all q ∤ s.
4. Elementary closed-form Ω(q −3 ) breaking for λ∗q (d, 1) across all q ≥ 3: Using a single
explicit degree-3 moment polynomial and Chebyshev’s inequality (requiring neither cap
1
sets nor ergodic theory), we prove lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 200q
3 for every prime
power q ≥ 3.
∗

Independent Researcher, Östersund, Sweden (editor@airr.science). AIRR ID: ARR-2026-681SBF3WQX9MTSW6.
Code and Lean 4 proofs: https://github.com/lluiseriksson/affine-subspace-coprime-barrier.

1


5. Sturm-certified sharp bounds breaking 1 − 1/q for all d ≥ 2: Twelve exact rational Sturmcertified (and independently Bernstein-certified) cubic-moment bounds establish λ∗3 (2, 1) ≤
809/1250 = 0.64720, λ∗3 (d, 1) ≤ 64379/100000 = 0.64379 uniformly for all d ≥ 3 (hence
supd≥2 λ∗3 (d, 1) ≤ 0.64720 < 2/3), lim supd→∞ λ∗3 (d, 1) ≤ 62937/100000 = 0.62937 (removing over 35% of the gap to c3 (∞, 0)), lim supd→∞ λ∗3 (d, 2) ≤ 65263/100000 = 0.65263 < 2/3,
and sharp breaks below 1 − 1/q across q ∈ {4, 5, 7, 8, 9}.
All core algebraic, incidence, projective-pair, Jensen–Parseval, and Bernstein/cubic inequalities
(36 theorems) are constructively formalized in zero-dependency Lean 4.31.0 (zero sorry, zero
warnings, zero Classical.choice), while the standard finite-geometry, Schwartz–Zippel,
Furstenberg–Katznelson, and moment-averaging bridge steps are proved in prose and crosschecked by two independent AST-audited zero-float Python verifiers.

1

Introduction and Main Results

For a prime power q = pe ≥ 2, integers n ≥ d ≥ 1, 0 ≤ s ≤ q d , and a subset A ⊆ Fnq , define
λ∗q (n, d, s, A) :=

Pr

|F ∩ A| = s ,


F ∈Aff q (n,d)


λ∗q (n, d, s) := maxn λ∗q (n, d, s, A).
A⊆Fq

Averaging over affine hyperplanes shows that λ∗q (n, d, s) is non-increasing in n, so the asymptotic
limit λ∗q (d, s) := limn→∞ λ∗q (n, d, s) = inf n≥d λ∗q (n, d, s) exists for every triple (q, d, s) and satisfies
λ∗q (d, s) = λ∗q (d, q d − s).
Following the hypercube statistics program of Alon, Axenovich, and Goldwasser [1] and the
binary affine theory of Xu [17], Chao, Xu, and Zakharov [5], and the present author [8, 9], our
companion paper [10] initiated the study of λ∗q (d, s) over general finite fields Fnq (q ≥ 3). For
every s = j · q k ∈ {1, . . . , q d − 1} with q ∤ j (0 ≤ k ≤ d − 1), a union of j parallel cosets of a
codimension-(d − k) linear subspace yields the universal lower bound
λ∗q (d, s) ≥ cq (d, k) :=

d
Y

1 − q −i ,


i=k+1
d

q−2
which for coprime weights (k = 0, q ∤ s) satisfies cq (d, 0) > q−1
≥ 12 > 49 ≥ (1 − q −d )q −1 , globally
refuting the binary Poisson 1/e optimality law across all q ≥ 3 and d ≥ 1. On the upper-bound
side, a 7-line dual Bose–Burton theorem in PG(d + m, q)∗ [10, Theorem 2] gave the universal
coprime ceiling

λ∗q (d, s) ≤ λ∗q (d + 1, d, s) ≤ 1 −

q d − 1 d→∞
1
−−−→ 1 −
d+1
q
−1
q

(∀q ∤ s),

(1)
n−1

while exact U 2 Fourier analysis over Fn3 [10, Theorem 3] proved λ∗3 (n, 1, 1) = λ∗3 (n, 1, 2) = 2·3
3n −1 →
2
1
∗ (d, s) drop strictly below the
=
1
−
for
lines
(d
=
1).
This
left
Open
Problem
2
of
[10]:
does
λ
q
3
3
1 − 1/q coprime barrier for d ≥ 2 and q ≥ 3, and by how much?
Over Fn2 , the author broke the binary 1/2 barrier for all d ≥ 2 and odd s [8] by pairing two
parallel cosets of a d-subspace into a (d + 1)-flat and exploiting an Fd+1
centroid parity obstruction
2
together with binary self-convolution. Passing from q = 2 to q ≥ 3 introduces three genuine
obstacles: (i) q collinear cosets in Fnq /U ∼
form an affine line rather than an independent
= Fn−d
q
pair, so naive q-fold self-convolution fails on hyperplane-structured sets; (ii) when q = pe (e ≥ 2)
and p | s while q ∤ s (e.g. q = 4, s = 2), characteristic-p polynomials vanish modulo p and cannot
see q ∤ s; and (iii) for q ≥ 3, a non-uniform parallel class can still contain q − 1 good hyperplanes
out of q.
In this paper, we overcome all three obstacles and break the 1 − 1/q barrier across every
r+1
prime power q ≥ 3. Throughout, write θr := |PG(r, q)| = q q−1−1 for r ≥ 0, and for B ⊆ Fd+1
let
q
d+1
d+1
Ms (B; Fq ) denote the number of affine hyperplanes (d-flats) H ⊂ Fq with |H ∩ B| = s, and
B1 (B) the complementary set of qθd − Ms (B; Fd+1
q ) off-target hyperplanes.
2


1.1

Statements of the Main Theorems

Theorem 1 (Exact Codimension-1 Statistics and Cylinder Rigidity). Let q ≥ 2 be a prime power,
d ≥ 1, and s ∈ {1, . . . , q d − 1} with q ∤ s. Then
λ∗q (d + 1, d, s) = 1 −

q d+1 − q d
qd − 1
=
,
q d+1 − 1
q d+1 − 1

(2)

d

q −1
with equality λ∗q (d + 1, d, s, A) = 1 − qd+1
if and only if A ⊆ Fd+1
is a 1-cylinder A = T + Fq v0
q
−1
d+1
for some nonzero direction v0 ∈ Fq \ {0} and some s-element section T ⊂ Fd+1
q /Fq v0 . Moreover,
d+1
every non-cylinder S ⊆ Fq of size |S| = qs satisfies |B1 (S)| ≥ θd + 1, hence

Ms (S; Fd+1
1
1
1
q )
≤1− −
<1− .
qθd
q qθd
q
e
Theorem 2 (Three Universal Off-Target Hyperplane Obstructions in Fd+1
q ). Let q = p ≥ 2 be a
prime power, d ≥ 1, s ∈ {1, . . . , q d − 1} with q ∤ s, and B ⊆ Fd+1
with k := |B| =
̸ qs.
q

(a) Modular polynomial obstruction (p ∤ s and p | k): Whenever p ∤ s and p | k (with k ̸= qs),
Ms (B; Fd+1
1
qd − 1
(q 2 − q − 1)q d − (q − 2) d→∞
1
1
q )
≤1− −
=
−−−→ 1 − − 2 . (3)
d+1
d+1
qθd
q q(q
− 1)
q(q
− 1)
q q
(b) Characteristic-free projective-pair obstruction (all q ∤ s and q | k): Whenever q ∤ s (including
p | s) and q | k (with k ̸= qs), the excess E := |B1 (B)| − θd ≥ 0 satisfies
θd + E
2

!

+ 2qθd−1 E ≥

q2
θd θd−1 .
q+1

(4)
2

q
θd θd−1 /θd , we have
Consequently, defining κq (d) := min E ∈ Z≥0 : θd +E
+ 2qθd−1 E ≥ q+1
2


Ms (B;Fd+1
)
κ (d)
q−1
q
≤ 1 − 1q − qq , with the uniform finite-dimension lower bound κq (d) > 8(q+1)
for
qθd

every q ≥ 3 and every d ≥ 2, and the asymptotic limit
s

lim κq (d) = κq :=

d→∞

9+

q−1
q − 1 q→∞ √
−3>
−−−→ 10 − 3 ≈ 0.162278.
q+1
7(q + 1)

In particular, κq > 1/q holds for every q ≥ 8, so (4) strictly beats (3) for all q ≥ 8 and by an
asymptotic Θ(q) factor as q → ∞.
(c) Sharp q-ary Jensen–Parseval cap (all k ̸= qs): For every k ∈ {0, . . . , q d+1 } \ {qs},
Ms (B; Fd+1
k(q d+1 − k)
(q − 1)k
q )
≤
≤
d+1
2
qθd
k(q
− k) + θd (k − qs)
(q − 1)k + (k − qs)2

(k ≥ 1).

(5)

Theorem 3 (Asymptotic Breaking of 1 − 1/q for All Coprime Weights q ∤ s Across All Fnq ). For
every prime power q ≥ 3, there exist constants cq > 0 and d0 (q) ≥ 2 such that for every d ≥ d0 (q)
and every s ∈ {1, . . . , q d − 1} with q ∤ s,
λ∗q (d, s) ≤ 1 −

1
1
− cq < 1 − .
q
q

(6)

For q = 3, using solely the self-contained Ellenberg–Gijswijt slice-rank cap bound [7] at m0 = 28
and Varnavides averaging [16] yields explicit verified parameters d0 (3) = 60 and c3 > 10−30 .

3


Theorem 4 (Elementary Closed-Form Ω(q −3 ) Breaking for λ∗q (d, 1) Across All q ≥ 3). For every
prime power q ≥ 3,
1
1
lim sup λ∗q (d, 1) ≤ 1 − −
,
(7)
q 200q 3
d→∞
proved via a single explicit degree-3 moment polynomial and Chebyshev’s inequality, without
cap-set or density Hales–Jewett theorems.
Theorem 5 (Sturm-Certified Sharp Bounds Breaking 1 − 1/q for All d ≥ 2). Exact rational
Sturm root-isolation (independently re-certified by adaptive Bernstein-basis subdivision) proves
the following strict breaks below 1 − 1/q:
(a) Ternary single-point statistics for EVERY dimension d ≥ 2:
809
= 0.647200,
1250
63443
λ∗3 (4, 1) ≤
= 0.634430,
100000
31791
sup λ∗3 (d, 1) ≤
= 0.635820,
50000
d≥4

15941
= 0.637640,
25000
64379
sup λ∗3 (d, 1) ≤
= 0.643790,
100000
d≥3
62937
lim sup λ∗3 (d, 1) ≤
= 0.629370.
100000
d→∞

λ∗3 (2, 1) ≤

λ∗3 (3, 1) ≤

809
In particular, supd≥2 λ∗3 (d, 1) ≤ 1250
= 0.647200 < 23 , and the asymptotic bound 0.629370
removes over 35% of the gap between c3 (∞, 0) > 0.560126 and 2/3.
65263
= 0.652630 < 23 .
(b) Ternary weight s = 2: lim supd→∞ λ∗3 (d, 2) ≤ 100000

(c) Higher prime powers (s = 1):
2311
3
= 0.739520 < ,
3125
4
d→∞
6
21397
= 0.855880 < ,
lim sup λ∗7 (d, 1) ≤
25000
7
d→∞
5551
8
lim sup λ∗9 (d, 1) ≤
= 0.888160 < .
6250
9
d→∞
lim sup λ∗4 (d, 1) ≤

79443
4
= 0.794430 < ,
100000
5
d→∞
2732
7
lim sup λ∗8 (d, 1) ≤
= 0.874240 < ,
3125
8
d→∞

lim sup λ∗5 (d, 1) ≤

Figure 1 illustrates the narrowed ternary window across all d ≥ 2, the margins below 1 − 1/q
across q ∈ {3, . . . , 9}, and the Theorem 2 crossover at q = 8.

2

Proof of Theorem 1: Codimension-1 Cylinder Rigidity
d

q −1
is [10, Theorem 2(b)]: for any
Proof of Theorem 1. The upper bound λ∗q (d + 1, d, s) ≤ 1 − qd+1
−1
d+1
A ⊆ Fq , if |A| =
̸ qs, then each of the θd parallel classes of hyperplanes contains at least one
d

q −1
off-target hyperplane, giving |B1 (A)| ≥ θd and good density ≤ 1 − 1q < 1 − qd+1
; if |A| = qs,
−1
∗
∗
∗ } into
then dualizing AG(d + 1, q) = PG(d + 1, q) \ H∞ to PG(d + 1, q) turns B1 (A) ∪ {H∞
∗
a blocking set for all projective lines in PG(d + 1, q) , so the Bose–Burton theorem [3] yields
|B1 (A)| + 1 ≥ θd , i.e. |B1 (A)| ≥ θd − 1 = qθd−1 (codim1_cylinder_exact_count).
∼ d
For the lower bound, fix v0 ∈ Fd+1
\ {0}, let π : Fd+1
→ Fd+1
q
q
q /Fq v0 = Fq be the quotient map,
choose any T ⊆ Fdq of size s, and set A := π −1 (T ) = T + Fq v0 . Then |A| = qs, every hyperplane
H parallel to v0 (qθd−1 hyperplanes) satisfies |H ∩ A| ∈ qZ (hence ̸= s as q ∤ s), whereas every
hyperplane H transverse to v0 (q d+1 hyperplanes) meets each coset of Fq v0 in one point, giving
d+1
q d −1
|H ∩ A| = |T | = s. Hence λ∗q (d + 1, d, s, A) = qqθd = 1 − qd+1
, proving (2).
−1
d

q −1
For uniqueness of extremizers, suppose λ∗q (d + 1, d, s, A) = 1 − qd+1
. Since |A| =
̸ qs forces
−1
1
∗
∗
good density ≤ 1 − q , we must have |A| = qs and |B1 (A) ∪ {H∞ }| = θd . By the equality

4


(b) Breaking 1 ¡ 1=q Across nq (s = 1)

3

0.68

3

¸3¤ (d; 1)

0.66

d 1
3
d+1 1

3

Full gap (1 ¡ 1=q) ¡ cq (1; 0)
Thm. 5 Sturm break (s = 1)
Thm. 4 universal q

10−1

1
200

Margin strictly below 1 ¡ 1=q

Coprime ceiling 2=3
Codim-1 exact 1 ¡ ¡¡
Thm. 5 Sturm UB (d ¸ 2)
Thm. 5 asymp. 0:62937
Subspace LB c (d; 0)

3

10−2

0.64

10−3

0.62
0.60

10−1

Thm. 2(a) modular 1=q (p ∤ s)
Thm. 2(b) proj.-pair ∙q =q (all q ∤ s)

10−5

0.56
2

3

4

5

6

7

Subspace dimension d

8

9

10

Crossover at q = 8
(∙q > 1=q for all q ¸ 8)

10−2

10−4

0.58

(c) Dual Off-Target Drop (q j jBj; jBj ≠ qs)
Hyperplane drop below 1 ¡ 1=q

(a) Ternary n Window (s = 1, All d ¸ 2)

0.70

2

3

4

5

7

Prime power q

8

9

5

10

15

Prime power q

20

25

Figure 1: Summary of results breaking the 1 − 1/q coprime barrier. (a) Narrowed ternary window
for λ∗3 (d, 1) across all d ≥ 2: exact codimension-1 ceiling (Theorem 1), coprime barrier 2/3,
Theorem 5 Sturm-certified upper bounds (0.64720 at d = 2 down to 0.62937 asymptotic), and
subspace lower bound c3 (d, 0). (b) Strict margins below 1 − 1/q for lim supd→∞ λ∗q (d, 1) across
1
q ∈ {3, 4, 5, 7, 8, 9}: Theorem 5 Sturm breaks, Theorem 4 universal closed-form 200q
3 , and full
gap to cq (∞, 0). (c) Theorem 2 off-target hyperplane drop below 1 − 1/q for q | |B|, |B| =
̸ qs:
2
modular polynomial drop 1/q versus characteristic-free projective-pair drop κq /q, with exact
crossover at q = 8.
characterization of Bose and Burton [3], a blocking set of lines in PG(d + 1, q)∗ of cardinality θd is
∗ ∈ Π∗ , the dual of Π∗ is a point
necessarily a projective hyperplane Π∗ ⊂ PG(d + 1, q)∗ . Since H∞
∗ } is precisely the
∞
d+1
at infinity v0 ∈ H∞ , representing a nonzero direction v0 ∈ Fq \{0}, so Π∗ \{H∞
set of qθd−1 affine hyperplanes parallel to v0 . Thus every affine hyperplane Hξ,b = {x : ⟨ξ, x⟩ = b}
[
d+1 ∼ d+1
transverse to v0 (⟨ξ, v0 ⟩ ̸= 0) satisfies |Hξ,b ∩ A| = s. Identifying F
via the additive
=F
q

q
TrFq /Fp (⟨ξ,x⟩)
trace characters χξ (x) := ζp
, character orthogonality [10, Eq. (2)] yields 1c
A (ξ) = 0
d+1
⊥
c
for every ξ ∈ Fq with ⟨ξ, v0 ⟩ ̸= 0, so supp(1A ) ⊆ v0 (the Fq -orthogonal complement of v0 ).
Fourier inversion immediately yields 1A (x + cv0 ) = 1A (x) for all x ∈ Fd+1
and all c ∈ Fq , meaning
q

A = T + Fq v0 is a 1-cylinder with |T | = |A|/q = s.
Finally, let S ⊆ Fd+1
have |S| = qs and suppose S is not a 1-cylinder. Three exhaustive cases
q
∗ } ⊂ PG(d + 1, q)∗ :
occur for the line-blocking set K := B1∗ (S) ∪ {H∞

∗ , then Π∗ ⊆ B ∗ (S). Equality B ∗ (S) = Π∗
• If K contains a projective hyperplane Π∗ avoiding H∞
1
1
is impossible: dualizing Π∗ to an affine point x0 ∈ AG(d + 1, q) would mean that every
hyperplane avoiding x0 has size s, so in every parallel class the q − 1 hyperplanes avoiding
x0 have size s, forcing the remaining hyperplane through x0 to have size qs − (q − 1)s = s
as well (codim1_affine_point_hyperplane_impossible), contradicting Π∗ ⊆ B1∗ (S). Hence
the containment is strict (Π∗ ⊊ B1∗ (S)), giving |B1 (S)| ≥ |Π∗ | + 1 = θd + 1.
∗ (corresponding to some v =
• If K contains a projective hyperplane Π∗ ∋ H∞
0 ̸ 0), then B1 (S)
contains all θd − 1 hyperplanes parallel to v0 . Since S is not a 1-cylinder in direction v0 , at least
one parallel class transverse to v0 is non-uniform; because |S| = qs, a non-uniform parallel
class cannot have exactly one off-target hyperplane, so it contributes at least 2 additional bad
hyperplanes, giving |B1 (S)| ≥ (θd − 1) + 2 = θd + 1.

• If K contains no projective hyperplane at all, then by the Bruen–Beutelspacher–Heim blockingset stability theorem [4, 2, 12], any nontrivial blocking set of lines in PG(d + 1, q)∗ has size at
√
least θd + ⌈q d−1 q⌉ ≥ θd + 2 for q ≥ 3 (and at least θd + 2d−1 for q = 2, d ≥ 2, while none
exists for q = 2, d = 1), so |B1 (S)| = |K| − 1 ≥ θd + 1.
In all three cases |B1 (S)| ≥ θd + 1, whence Ms (S; Fd+1
q ) = qθd − |B1 (S)| ≤ (q − 1)θd − 1 (Lean 4:
codim1_noncylinder_strict_gap), proving

Ms (S;Fd+1
)
q
≤ 1 − 1q − qθ1d .
qθd

5


3

Proof of Theorem 2: Three Universal Off-Target Obstructions

Proof of Theorem 2(a): Modular Polynomial Obstruction. Assume p ∤ s and p | k with k = |B| =
̸
qs. Consider the polynomial
F (ξ) := s +

X

⟨ξ, x⟩q−1 ∈ Fq [ξ1 , . . . , ξd+1 ],

x∈B

where s is read modulo p in the prime subfield Fp ⊆ Fq . Clearly deg(F ) ≤ q − 1, and F (0) = s ̸= 0
in Fq (since p ∤ s), so F is not the zero polynomial. By the Ore–DeMillo–Lipton–Schwartz–Zippel
lemma [13, 6, 14, 18] (proved in six lines by induction on m = d + 1, expanding F (ξ1 , . . . , ξm ) =
Pr
j
m−2
j=0 gj (ξ1 , . . . , ξm−1 )ξm with gr ̸≡ 0 and r ≤ deg F : by induction at most (deg F − r)q
m−1
m−1
prefixes in Fq
vanish on gr , each extending to q tuples for at most (deg F − r)q
zeros, while
m−1
every non-vanishing prefix has at most r roots in ξm , totaling at most (deg F )q
zeros),
{ξ ∈ Fd+1
: F (ξ) = 0} ≤ (q − 1)q d .
q
Moreover, F (uξ) = s + x∈B uq−1 ⟨ξ, x⟩q−1 = F (ξ) for every u ∈ F×
q and F (0) ̸= 0, so the zero
set of F is a union of projective points in PG(d, q) of size q − 1 each. Thus at most q d projective
directions P = ⟨ξ⟩ ∈ PG(d, q) satisfy F (ξ) = 0.
Now suppose a parallel class P = ⟨ξ⟩ ∈ PG(d, q) contains at least q − 1 hyperplanes of size
s. Since |B| = k ̸= qs, it cannot contain q hyperplanes of size s; hence q − 1 hyperplanes have
size s and the remaining hyperplane Hξ,b0 has size k − (q − 1)s ≡ 0 − (−1)s ≡ s (mod p) (using
p | k and p | q). Thus |Hξ,b ∩ B| ≡ s (mod p) for every b ∈ Fq . Using the standard finite-field
P
power-sum identity b∈Fq bq−1 = (q − 1) · 1 = −1 in Fq , we obtain
P

X

⟨ξ, x⟩q−1 =

x∈B

X

bq−1 |Hξ,b ∩ B| = s

b∈Fq

X

bq−1 = −s in Fq ,

b∈Fq

so F (ξ) = 0. Consequently, at most q d parallel classes contribute q − 1 good hyperplanes, while
each of the remaining at least θd − q d = θd−1 parallel classes contributes at most q − 2 good
hyperplanes. Summing gives
d
Ms (B; Fd+1
q ) ≤ (q − 1)q + (q − 2)θd−1 = (q − 1)θd − θd−1
d+1

(mod_poly_bound_exact_form, mod_poly_numerator_identity). Dividing by qθd = q q q−1−1
d

−1
5
proves (3) (recovering 2d at q = 2 and 3(35·3
d+1 −1) → 9 at q = 3, mod_poly_specializations_
q2_q3).

Proof of Theorem 2(b): Characteristic-Free Projective-Pair Obstruction. Assume q ∤ s (allowing
p | s when q = pe , e ≥ 2) and k = qr with r =
̸ s. Write b := |B1 (B)| = θd + E (E ≥ 0), and
for j ∈ {1, . . . , q} let tj be the number of parallel classes containing exactly j bad hyperplanes.
P
P
Since k =
̸ qs, every parallel class has j ≥ 1, so qj=1 tj = θd and E = qj=2 (j − 1)tj . Partition
∗ } into M∗ (the t bad hyperplanes belonging to (q−1)-saturated
S := B1∗ (B) ⊂ PG(d+1, q)∗ \{H∞
1
1
parallel classes, each having size k − (q − 1)s = s + q(r − s)) and R∗ := S \ M∗1 . Since j ≤ 2(j − 1)
for every j ≥ 2 (proj_pair_R_le_2E),
∗

|R | =

q
X
j=2

jtj ≤ 2

q
X

(j − 1)tj = 2E.

j=2

∗ , dual to the affine
Let Laff be the set of projective lines L ⊂ PG(d + 1, q)∗ avoiding H∞
d+1
(d − 1)-flats U ⊂ Fq . Counting directly gives

d+2
d+1
q2
|Laff | =
− θd = q 2
=
θd θd−1 .
2 q
2 q
q+1
"

#

"

6

#


Fix any L ∈ Laff , dual to an affine (d − 1)-flat U ⊂ Fd+1
contained in q + 1 affine hyperplanes
q
P
H ⊃ U . Double-counting incidences yields H⊃U |H ∩ B| = (q + 1)|U ∩ B| + (qr − |U ∩ B|):
• If |L ∩ S| = 0, all q + 1 hyperplanes through U have size s, giving (q + 1)s = (q + 1)|U ∩ B| +
qr − |U ∩ B|, whence q(|U ∩ B| + r − s) = s (dual_incidence_no_all_good), contradicting
q ∤ s.
• If |L ∩ S| = 1 with its unique point in M∗1 , then q hyperplanes through U have size s and the
remaining one has size s + q(r − s), giving qs + s + q(r − s) = (q + 1)|U ∩ B| + qr − |U ∩ B|,
whence q|U ∩ B| = s (dual_incidence_no_single_simple), again contradicting q ∤ s.
Therefore, every line L ∈ Laff with |L ∩ S| = 1 must pass through a point of R∗ . Since each point
∗ } lies on θ − 1 = qθ
of PG(d + 1, q)∗ \ {H∞
d
d−1 lines of Laff , the number N1 of lines in Laff with
∗
|L ∩ S| = 1 satisfies N1 ≤ |R |qθd−1 ≤ 2qθd−1 E. Each of the remaining |Laff | − N1 lines
in Laff

meets S in at least 2 points and therefore determines at least one unordered pair in S2 . Hence
q2
θd θd−1 − 2qθd−1 E ≤ |Laff | − N1 ≤
q+1

θd + E
,
2
!

proving (4).
Clearing denominators via qθd−1 = θd − 1 gives (q + 1) (θd + E)(θd + E − 1) +

4(θd − 1)E ≥ 2qθd (θd − 1). Using (θd + E)(θd + E − 1) + 4(θd − 1)E ≤ θd2 + 6θd E + E 2 , if


q−1
x := E/θd ≤ 8(q+1)
, then 64(q+1)2 2qθd (θd −1) exceeds (q+1) 64(q+1)2 +48(q 2 −1)+(q−1)2 θd2

by (q + 1)θd (q − 1)(15q + 17)θd − 128q(q + 1) > 0 for every q ≥ 3 and every d ≥ 2 (θd ≥ q 2 + q + 1;
q−1
Lean 4: proj_pair_finite_d_kappa_lb). Hence κq (d) > 8(q+1)
for all q ≥ 3, d ≥ 2. Dividing (4)
q
2
by θd and letting d → ∞ (where θd−1 /θd → 1/q) shows that x satisfies 12 (1 + x)2 + 2x ≥ q+1
, i.e.
q−1
x2 + 6x ≥ q+1
, giving limd→∞ κq (d) =

q

q−1
q−1
− 3 = κq . Direct algebra confirms κq > 7(q+1)
9 + q+1

for all q ≥ 2 (proj_pair_kappa_gt_one_seventh) and κq > 1q ⇐⇒ (6q + 1)(q + 1) < q 2 (q − 1)
for all q ≥ 8 (proj_pair_beats_mod_poly_all_q_ge_8).
Proof of Theorem 2(c): Sharp q-Ary Jensen–Parseval Cap. Set M := q d+1 . For each projective
direction P = ⟨ξ⟩ ∈ PG(d, q), let aP,b := |Hξ,b ∩ B| (b ∈ Fq ) and let mP ∈ {0, . . . , q − 1} be the
number of hyperplanes in class P with aP,b = s (note mP ≤ q − 1 since k =
̸ qs). By Parseval’s
d+1
identity on Fq and character orthogonality along each 1-subspace Fq ξ,
q

X

X

aP,b −

P ∈PG(d,q) b∈Fq

k
q

2

=

X

2
|1c
B (ξ)| = k(M − k).

[
ξ∈Fd+1
\{0}
q

In a fixed class P , the mP good hyperplanes each contribute (s − k/q)2 = (k − qs)2 /q 2 , while
the remaining q − mP ≥ 1 hyperplanes have sum k − mP s, so by Cauchy–Schwarz their squared

m2 (k−qs)2
k 2
Ps
deviations from k/q sum to at least (q − mP ) k−m
= q2P(q−mP ) . Combining both
q−mP − q
contributions via (q − mP )mP + m2P = qmP (jensen_parseval_class_identity) yields
q

X

aP,b −

b∈Fq

k
q

2

≥

mP
(k − qs)2 .
q − mP

m
Since m 7→ q−m
is convex on [0, q), Jensen’s inequality over the θd parallel classes with average

m̄ := Ms (B; Fd+1
q )/θd = qρ (where ρ :=
θd ·

Ms (B;Fd+1
)
q
) gives
qθd

ρ
m̄
(k − qs)2 = θd ·
(k − qs)2 ≤ k(M − k).
1−ρ
q − m̄

Solving for ρ proves the first inequality of (5); the second inequality follows for all 1 ≤ k ≤ M
from M − k ≤ M − 1 = (q − 1)θd (jensen_parseval_finite_le_inf).
7


4

Proof of Theorem 3: Breaking 1 − 1/q for All Coprime Weights
q∤s

Proof of Theorem 3. Fix a prime power q ≥ 3, an integer d ≥ 2, a weight s ∈ {1, . . . , q d − 1}
with q ∤ s, and a subset A ⊆ Fnq with m := n − d sufficiently large. Sample a uniformly random
affine (d + 1)-flat H ∈ Aff q (n, d + 1) in two steps: first choose a uniformly random d-subspace
U ∈ Grq (n, d), and then choose a uniformly random affine line L ∈ Aff q (m, 1) in the quotient
F
space Fnq /U ∼
Fm
= Fm
q , setting HL := x∈L (x + U ). Let X(x) := |A ∩ (x + U )| (x ∈ P
q ), let a(U ) :=
∗
Prx [X(x) = s] (so EU [a(U )] = λq (n, d, s, A) =: λ), and let Y (L) := |A ∩ HL | = x∈L X(x).
For every (d + 1)-flat HL :
q−1
• if Y (L) = qs, then Theorem 1 gives good d-subflat density ≤ 1− 1q +εq,d , where εq,d := q(qd+1
;
−1)

• if q ∤ Y (L), then Y (L) ̸= qs gives good density ≤ 1 − 1q ;
• if q | Y (L) and Y (L) ̸= qs, then Theorem 2(a)–(b) gives good density ≤ 1 − 1q − ∆q,d , where
d

κ (d)

−1
∆q,d := q(qqd+1
when p ∤ s and ∆q,d := qq in general. By Theorem 2(b), for all q ≥ 3
−1)
and all d ≥ 2 we have ∆q,d ≥ ∆q > 0 bounded away from 0 independently of d and s (for
q−1
8
1
q = 3, d ≥ 2, ∆3,d ≥ 78
> 10
; in general for all q ≥ 3, d ≥ 2, ∆q,d > 8q(q+1)
).

Averaging over HL yields
λ≤1−

h 
i
1
+ εq,d − ∆q,d EU Pr q | Y (L) and Y (L) ̸= qs | U .
L
q

(8)

To lower-bound the expectation in (8) without assuming anything about individual a(U ), fix
U ∈ Grq (n, d) and partition the bad coset set B(U ) := {x ∈ Fm
q : X(x) ̸= s} (of density 1 − a(U ))
into the 2q signed modular classes
Br,+ (U ) := {x ∈ B(U ) : X(x) ≡ r

(mod q), X(x) > s},

Br,− (U ) := {x ∈ B(U ) : X(x) ≡ r

(mod q), X(x) < s}

for r ∈ {0, 1, . . . , q − 1}. Crucially, for every affine line L ⊂ Br,+ (U ) (or L ⊂ Br,− (U )), all q points
P
x ∈ L satisfy X(x) ≡ r (mod q) and X(x) > s (resp. X(x) < s), so Y (L) = x∈L X(x) ≡ qr ≡ 0
(mod q) and Y (L) > qs (resp. Y (L) < qs), guaranteeing q | Y (L) and Y (L) ̸= qs unconditionally!
By the pigeonhole principle, the largest class S ∗ (U ) among the 2q classes has density δ(U ) ≥
1−a(U )
m0 containing no affine line, and
2q . Let capq (m0 ) denote the maximum size of a subset of Fq
m
set γq (m0 ) := capq (m0 )/q 0 . By the Furstenberg–Katznelson affine-line density theorem [11] (and
for q = 3, the self-contained Ellenberg–Gijswijt slice-rank theorem [7, 15]), limm0 →∞ γq (m0 ) = 0.
Choose m0 such that γq (m0 ) ≤ 4q12 . For every m ≥ m0 , averaging |W ∩ S ∗ (U )| over all m0 -flats
W ∈ Aff q (m, m0 ) (Varnavides’ trick [16]) shows that the fraction of m0 -flats containing strictly
more than capq (m0 ) points of S ∗ (U )—and hence containing at least one affine line of S ∗ (U )—is
at least max 0,

δ(U )−γq (m0 ) 
. Since every affine line in Fm
q lies in the same number of m0 -flats,
1−γq (m0 )



1
Pr q | Y (L) and Y (L) ̸= qs | U ≥
max0,
L
|Aff q (m0 , 1)|


Because a 7→ max 0,
yields
h

L

1 − γq (m0 )

.

(1−a)/(2q)−γq (m0 ) 
is convex on [0, 1], Jensen’s inequality over U ∈ Grq (n, d)
1−γq (m0 )

EU Pr q | Y (L) and Y (L) ̸= qs | U




1−a(U )
− γq (m0 )
2q


i

1
≥
max 0,
|Aff q (m0 , 1)|
8

!
1−λ
2q − γq (m0 )

1 − γq (m0 )

.


d

q −1
3
By (1), 1 − λ ≥ qd+1
for all q ≥ 3 and d ≥ 2 (thm3_jensen_deficit_margin), so
> 4q
−1
1−λ
3
1
2q > 8q 2 > 4q 2 ≥ γq (m0 ) (thm3_modular_pigeonhole_margin). Letting n → ∞ in (8) gives a
2)
strictly positive d-independent penalty ∆q · ηq > 0, where ηq := (1−γq (m1/(8q
. Choosing
0 ))|Aff q (m0 ,1)|
1
1
d0 (q) large enough that εq,d ≤ 2 ∆q ηq for all d ≥ d0 (q) yields (6) with cq := 2 ∆q ηq > 0.
P
m0 !
For q = 3, Ellenberg–Gijswijt [7] bounds cap3 (m0 ) ≤ 3 a+b+c=m0 , b+2c≤⌊2m0 /3⌋ a!b!c!
. Exact
1
2
1−λ
integer arithmetic in verify_zero_float.py verifies γ3 (28) < 24 < 39 ≤ 6 (for all d ≥ 2, as
2/39−γ3 (28)
32 −1
4
1
1
2
−30 , and ε
= 13
), giving ∆3,d > 10
, c3 := 20
3,d = 3(3d+1 −1) ≤ c3 for
(1−γ3 (28))|Aff 3 (28,1)| > 10
33 −1

all d ≥ d0 (3) = 60.

5

Proof of Theorem 4: Elementary Closed-Form Ω(q −3 ) Bound

We first record the exact 3-moment identities for Y = |H ∩ A| over H ∈ Aff q (n, d + 1) (M := q d+1 )
and a 2-line solo-hyperplane lemma for small k.
Lemma 1 (Three-Moment Identities and Small-k Hyperplane Caps). Fix a prime power q ≥ 3,
d ≥ 2, M := q d+1 , and A ⊆ Fnq of density α := |A|/q n ∈ [0, 1], and set λ := M α. For
H ∈ Aff q (n, d + 1) uniformly random and Y := |H ∩ A|:
1 λ
) 2 + Od (q −n ), and Var(Y ) = λ(1 − α) +
(i) E[Y ] = λ, E[ Y2 ] = M (M2 −1) α2 + Od (q −n ) = (1 − M
−n
−n
Od (q ) ≤ λ + Od (q ).
2


−1)(q−2) 2
−q) 3
2
−n ).
(ii) E[ Y3 ] ≤ M (M −1)(M
λ + M (M6M
λ + Od (q −n ) ≤ λ6 + q−2
2
6 λ + Od (q
6M 3
3


(iii) Let cq;d,1 (k) := max|B|=k
and:

M1 (B;Fd+1
)
q
.
qθd

2 ≤ k ≤ q − 1 : cq;d,1 (k) ≤

Then cq;d,1 (0) = 0, cq;d,1 (1) = 1q , cq;d,1 (q) = MM−1 q−1
q ,

M
k(q − 1)
·
,
M −1
q2

M k(q − 1)2
(q − 1)k
q−1
k ≥ q + 1 : cq;d,1 (k) ≤ min
,
,
.
3
2
M −1
q
(q − 1)k + (k − q)
q
!

so its marginal over
Proof. (i) Every 1- or 2-tuple of distinct points in H is affinely independent,

j
−n ) for
H ∈ Aff q (n, d + 1) is uniform over all distinct tuples in Fnq , giving E[ Yj ] = M
j α + Od (q
j = 1, 2, and Var(Y ) = E[Y (Y − 1)] + E[Y ] − λ2 = λ(1 − α) + Od (q −n ) ≤ λ + Od (q −n ).

M (M −1)(M −2)
(M −1)
(ii) Among all M
unordered triples of distinct points in H, the Mq(q−1)
3 =
6
(M −1) q
M (M −1)(q−2)
affine lines of H contribute exactly Mq(q−1)
collinear triples, and the remaining
3 =
6


M (M −1)(M −q)
triples are affinely independent (each lying in A with probability α3 + O(q −n )).
6
Every collinear triple {x1 , x2 , x3 } lies in A with probability at most Pr[x1 , x2 ∈ A] = α2 + O(q −n ),

yielding (ii).
d+1
θd
(iii) Clearly cq;d,1 (0) = 0, cq;d,1 (1) = qθ
= 1q , and cq;d,1 (q) = qqθd = MM−1 q−1
q (Theorem 1).
d
If 2 ≤ k ≤ q − 1, pick any x ∈ B and any other y ∈ B \ {x}; x lies in θd hyperplanes and
shares θd−1 hyperplanes with y, so at most θd − θd−1 = q d hyperplanes meet B solely at x
d
(thm5_solo_hyperplane_identities). Summing over x ∈ B gives M1 (B; Fd+1
q ) ≤ kq , hence
d

M k(q−1)
ratio ≤ kq
qθd = M −1 q 2 . If k ≥ q + 1, no affine line contains all of B, so every x ∈ B determines
at least two distinct secant lines L1 , L2 with other points y1 , y2 ∈ B \ {x}. By inclusion–exclusion,
the number of hyperplanes through x avoiding both y1 and y2 is θd − 2θd−1 + θd−2 = (q − 1)q d−1
d−1 ,
(thm5_solo_hyperplane_identities). Summing over x ∈ B gives M1 (B; Fd+1
q ) ≤ k(q − 1)q
2

hence ratio ≤ MM−1 k(q−1)
. Combining with Theorem 2(c) and the trivial bound q−1
q (for k ̸= q)
q3
proves (iii).
9


Proof of Theorem 4. Fix a prime power q ≥ 3 and denote by c̄q (k) the limiting (M → ∞)
upper bound in Lemma 1(iii): c̄q (0) = 0, c̄q (1) = 1q , c̄q (k) = k(q−1)
for 2 ≤ k ≤ q − 1,
q2
(q−1)k
q−1
c̄q (q) = q−1
q , and c̄q (k) = min q , JPq (k) for k > q, where JPq (k) := (q−1)k+(k−q)2 . Note that


cq;d,1 (k) ≤ MM−1 c̄q (k) for every finite d ≥ 2 and every k ≥ 0. Define the explicit cubic polynomial
1
Pq (k) := 1 −
q


1
6
1
9
k
+
√ (k − q) − 4 (k − q)2 +
3
6
20 5q q
q
10q 3
"

!#

(9)

.

Step 1 (Pointwise dominance Pq (k) ≥ c̄q (k) for ALL integers k ≥ 0).
• Zone 0 (0 ≤ k ≤ q − 1): Set u := q − k ∈ {1, . . . , q}. For k = 0, (1 − 1/q) − 0 ≥ u/q 2 ; for
k = 1, (1 − 1/q) − 1/q ≥ (q − 1)/q 2 as q(q − 2) ≥ q − 1 for q ≥ 3 (thm4_zone0_k_eq_1_gap);
k
9
for 2 ≤ k ≤ q − 1, (1 − 1/q) − k(q − 1)/q 2 = (q − 1)u/q 2 ≥ u/q 2 . Dropping 10q
6 3 ≥ 0, we
2

u
u
6
1
√
have (1 − 1/q) − Pq (k) ≤ 20
( 5q6u
+ 1) < qu2 , so Pq (k) > c̄q (k).
3 √q + q 4 ) ≤ 20q 3 (
5 3
q
9
1
• Center (k = q): Pq (q) = (1 − 1q ) + 200q
6 3 > 1 − q = c̄q (q).


√
• Zone A (k = q + u with u ≥ 1 and 100u2 ≤ 169q, i.e. x := u/ q ≤ 13/10): Since u ≥ 1 and

q+u
4 3
9
2
q ≥ 3, q+u
≥ (q+1)q(q−1)
≥ 27
q (thm4_zoneA_binom_lb), so 10q
≥ 15q
6
3 . Hence
3
6
3


Pq (q + u) − 1 −

1
q


1
6
2
x − x2 +
3
20q 5
15


≥


=

(13 − 10x)(30x + 3) + 1
>0
6000q 3

(thm4_zoneA_poly_pos_identity), giving Pq (q + u) > 1 − 1q ≥ c̄q (q + u).
• Zone B (k = q + u with 100u2 > 169q and u ≤ 3q): Every integer pair (q, u) with q ≥ 3, u ≥
1, 100u2 > 169q satisfies 9(u2 − u − q) ≥ u2 (thm4_zoneB_quad_gap), while u ≤ 3q gives
(q − 1)(q + u) + u2 ≤ 13q 2 (thm4_zoneB_denom_bound) and q − 1 ≥ 23 q. Thus


1−

1
q


− JPq (q + u) =

2
q · 19 u2
(q − 1)(u2 − u − q)
2u2
18u2
u2
 ≥ 3
=
≥
>
13q 3
351q 2
351q 4
20q 4
q (q − 1)(q + u) + u2

(using q 2 ≥ 9 and 18 · 20 = 360 > 351, thm4_zoneB_final_margin). Dropping the nonnegative
linear and cubic terms in (9) gives Pq (q + u) > JPq (q + u) ≥ c̄q (q + u).
4
• Zone C (k = q+u with u > 3q): First, u > 3q implies JPq (q+u) < 13
(thm4_zoneC_jp_bound).

3
q+u
u
2
Second, using 3 > 6 and setting t := u/q > 0,

1
Pq (q + u) > 1 −
q


1
3
2
1 1600
82
4
+
−t2 + t3 ≥ −
·
=
>
> JPq (q + u),
20
20
3 20 243
243
13


2

(9t−40) (9t+20)
3 3
where 20
t − t2 + 1600
≥ 0 (thm4_zoneC_cubic_min_identity) and 82 · 13 =
243 =
4860
1066 > 972 = 4 · 243 (thm4_zoneC_final_margin).

Step 2 (Two-regime moment bound over λ = M α ∈ [0, M ]). Fix A ⊆ Fnq of density α and let
λ := M α.
• Regime 1 (λ ∈ [0, 4q]): Write λ = tq with t ∈ [0, 4]. By Lemma 1(i)–(ii), E[(Y − q)2 ] =

3
2
3 3
2
2
(λ − q)2 + λ − λM + Od (q −n ) and E[ Y3 ] ≤ λ +(q−2)λ
+ Od (q −n ) ≤ q (t 6+t ) + Od (q −n ). Taking
6
expectations of (9) and carrying MM−1 = 1 + Oq (q −d ) yields E[cq;d,1 (Y )] ≤ MM−1 E[Pq (Y )] ≤
Qq (t) + Oq (q −d ) + Od (q −n ), where
1
Qq (t) := 1 −
q


1 6√
3
+
q(t − 1) − q(t − 1)2 − t + (t3 + t2 ) .
20q 3 5
20


10


√
Split −q(t − 1)2 = − 32 q(t − 1)2 − 13 q(t − 1)2 ≤ − 23 s2 − (t − 1)2 (with s := q(t − 1) and q ≥ 3).
2
9 2
27
Completing the square gives 65 s − 23 s2 = 27
50 − 3 (s − 10 ) ≤ 50 (thm4_regime1_complete_
3 3
1
2
2
square). For the remaining cubic h(t) := −(t−1) −t+ 20 (t +t ), we have − 13
20 −h(t) = 20 (7−
20t+17t2 −3t3 ) > 0 across all t ∈ [0, 4]: its degree-3 Bernstein coefficients are strictly positive on
17 1
2
1 5 4
[0, 32 ] (7, 23
9 , 27 , 3 ), on [ 3 , 1] ( 3 , 27 , 9 , 1), and on [1, 4] (1, 6, 35, 7) (formalized in Lean 4 as thm4_
regime1_bernstein_0_two_thirds, thm4_regime1_bernstein_two_thirds_1, and thm4_
11
13
regime1_bernstein_14). Therefore the bracketed expression is at most 27
50 − 20 = − 100 ,
whence
1
11
1
1
Qq (t) ≤ 1 − −
<1− −
3
q 2000q
q 200q 3
(thm4_regime1_final_margin).
Var(Y )
• Regime 2 (λ > 4q): By Chebyshev’s inequality and Lemma 1(i), Pr[Y ≤ 2q] ≤ (λ−2q)
2 ≤
4q
λ
−n ) = 1 + O (q −n ). Since c̄ (k) ≤ JP (2q + 1) = (q−1)(2q+1)
+ Od (q −n ) ≤ (2q)
q
q
2 + Od (q
d
q
(λ−2q)2
3q 2 +q
1
M
−d
for all k ≥ 2q + 1 and c̄q (k) ≤ 1 − q for all k ≤ 2q, carrying M −1 = 1 + Oq (q ) gives

M
E[c̄q (Y )]
M
−1 


1
1
1
− 1−
1 − − JPq (2q + 1) + Oq (q −d ) + Od (q −n )
≤ 1−
q
q
q
1
1
<1− −
+ Oq (q −d ) + Od (q −n ),
q 200q 3

E[cq;d,1 (Y )] ≤

2

q−1
1
> 200q
because (1 − 1q ) − JPq (2q + 1) = 3q+1
, so (1 − 1q ) (1 − 1q ) − JPq (2q + 1) = (q−1)
3 holds
3q 2 +q
3
2
2
since 200q (q − 1) > 3q + q for all q ≥ 3 (thm4_regime2_chebyshev_margin).


Maximizing over A ⊆ Fnq , letting n → ∞, and then taking lim supd→∞ proves (7).

6

Proof of Theorem 5: Exact Small-k Profiles and Sturm Certificates

To obtain sharp numerical breaks below 1 − 1/q—including across every finite dimension d ≥ 2
over Fn3 —we first sharpen c3;d,1 (k) at k ∈ {4, 5} and c3;d,2 (k) at k ∈ {2, 3, 4}.
d+1 ):
Proposition 1 (Exact Small-k Hyperplane Profiles in Fd+1
3 ). For every d ≥ 2 (M = 3
14 M
4 M
(i) For s = 1: c3;d,1 (4) = 27
M −1 and c3;d,1 (5) = 9 M −1 .
−3
1
2 M
4 M
(ii) For s = 2: c3;d,2 (2) = 91 M
M −1 < 9 , c3;d,2 (3) ≤ 9 M −1 , and c3;d,2 (4) ≤ 9 M −1 .

Proof. For any B ⊆ Fd+1
of size k > s spanning an affine subspace W := aff(B) ∼
= Fm
3 (m ≤
3
min(k −1, d+1)), any hyperplane H with |H ∩B| = s cannot contain W , so H ∩W is a hyperplane
of W extending to exactly 3d+1−m hyperplanes of Fd+1
3 . Thus

Ms (B;Fd+1
)
(B;W )
3
= MM−1 · 2M3sm+1
.
3θd

• For s = 1, k = 4: m ∈ {2, 3}. Exhaustive enumeration of all 94 = 126 subsets of F23 gives
max M1 = 7 (attained by a line plus one point, 3 · 2 + 1 = 7, thm5_solo_hyperplane_
M
identities), yielding 14
27 M −1 . For m = 3, the unique affine-basis class gives M1 = 16, ratio
32
14
81 < 27 .


• For s = 1, k = 5: m ∈ {2, 3, 4}. Exhaustive enumeration gives max M1 = 6 in F23 (ratio 49 ),
4
max M1 = 16 over all 23 fifth-point extensions of an affine basis in F33 (ratio 32
81 < 9 ), and
80
M1 = 40 for an affine basis in F43 (ratio 243
< 94 ).

11


Table 1: Exact rational Sturm-certified (and independently Bernstein-certified) cubic-moment
upper bounds of Theorem 5 strictly breaking the 1 − 1/q coprime barrier. Upper bounds (Decimal
UB and Cheb. UB2 ) are exact or rounded strictly upward to 6 places; guaranteed lower-bound
Break Margins (1 − 1/q) − T are exact or rounded strictly downward to 6 places.
Ceiling 1−1/q

Exact T

q = 3, s = 1, d = 2
q = 3, s = 1, d = 3
q = 3, s = 1, d = 4
q = 3, s = 1, all d ≥ 3
q = 3, s = 1, all d ≥ 4
q = 3, s = 1, d → ∞

2/3
2/3
2/3
2/3
2/3
2/3

809/1250
15941/25000
63443/100000
64379/100000
31791/50000
62937/100000

0.647200
0.637640
0.634430
0.643790
0.635820
0.629370

0.019466
0.029026
0.032236
0.022876
0.030846
0.037296

(12, 6)
(12, 6)
(12, 6)
(12, 6)
(12, 6)
(9, 5)

0.498969
0.523216
0.530090
0.536112
0.534252
0.625000

q = 3, s = 2, d → ∞

2/3

65263/100000

0.652630

0.014036

(19, 12)

0.470749

q = 4, s = 1, d → ∞
q = 5, s = 1, d → ∞
q = 7, s = 1, d → ∞
q = 8, s = 1, d → ∞
q = 9, s = 1, d → ∞

3/4
4/5
6/7
7/8
8/9

2311/3125
79443/100000
21397/25000
2732/3125
5551/6250

0.739520
0.794430
0.855880
0.874240
0.888160

0.010480
0.005570
0.001262
0.000760
0.000728

(12, 7)
(15, 9)
(21, 14)
(24, 16)
(27, 18)

0.672000
0.692308
0.701299
0.700000
0.698413

Regime

Decimal UB Break Margin (Λ, Kch ) Cheb. UB2

• For s = 2: at k = 2, the two points determine a unique line lying in θd−1 hyperplanes
θd−1
−3
( 3θ
= 19 M
M −1 ); at k = 3, m = 1 gives M2 = 0 and m = 2 (non-collinear) gives M2 = 3 (ratio
d
2 M
4 M
9 M −1 ); at k = 4, m = 2 has max M2 = 6 (a 4-arc, ratio 9 M −1 ) and m = 3 gives M2 = 12
8
< 94 ).
(ratio 27
Proof of Theorem 5. For each of the 12 regimes in Table 1, we specify an explicit rational
cubic polynomial P (k) = y0 + y1 k + y2 k2 + y3 k3 with y3 > 0 (and y2 < 0), together with a
Regime 1/Regime 2 cutoff Λ and Chebyshev threshold Kch < Λ:
1. Pointwise dominance P (k) ≥ c̄(k) for all k: In finite-d modes (M = 3d+1 ), exact rational
checks verify P (k) ≥ c3;d,1 (k) for every 0 ≤ k ≤ M . In uniform-d ≥ d0 modes (M0 = 3d0 +1 ,
0
valid for all d ≥ d0 simultaneously because MM−1 ≤ MM0 −1
and the finite-M Jensen–Parseval
cap is bounded above by the asymptotic cap via Theorem 2(c)) and asymptotic modes
(d → ∞), exact rational checks verify P (k) ≥ c̄(k) for 0 ≤ k ≤ Kc , together with P (Kc ) ≥ 1,
∆P (Kc ) > 0, ∆2 P (Kc ) > 0, and ∆3 P = y3 > 0, which guarantees P (k) > 1 > c̄(k) for every
integer k ≥ Kc .
2. Regime 1 (λ ∈ [0, Λ]): By Lemma 1(i)–(ii), E[P (Y )] ≤ Q(λ) + Od (q −n ), where Q(λ) =
y0 + y1 λ + c2 λ2 + c3 λ3 uses exact finite-M factors in finite modes, worst-case M = M0 on
y2 < 0 and M = ∞ on y3 > 0 in uniform-d ≥ d0 modes, and M = ∞ in asymptotic modes.
Exact rational Sturm root-isolation (verify_zero_float.py)—independently re-certified
by adaptive Bernstein-basis subdivision (verify_independent.py, 89 total leaves)—proves
T − Q(λ) > 0 across all λ ∈ [0, Λ].
Λ
−n ), yielding
3. Regime 2 (λ > Λ): Chebyshev’s inequality gives Pr[Y ≤ Kch ] ≤ (Λ−K
2 + Od (q
ch )
an exact rational upper bound UB2 ≤ T in every regime.

All 12 certified values T strictly break 1 − 1/q (Lean 4: thm5_ternary_certs_break_two_thirds
809
and thm5_higher_q_certs_break_ceiling). In particular, combining d = 2 ( 1250
) with uniform
64379
809
2
∗
d ≥ 3 ( 100000 ) yields supd≥2 λ3 (d, 1) ≤ 1250 = 0.647200 < 3 .

12


7

Formal Verification, Computational Audits, and Open Problems

7.1

Lean 4.31.0 and Dual Zero-Float Verification Scope

• Constructive Lean 4.31.0 (Lean4/FiniteFieldAffineStatsCoprime/MainTheorems.lean):
36 audited theorems (AuditAxioms.lean: zero sorry, zero warnings, zero Mathlib dependencies, zero Classical.choice, using only core propext and Quot.sound, with 5 purely
decidable theorems using zero axioms) formalize the complete algebraic, polynomial, incidence,
projective-pair, Jensen–Parseval, and Bernstein/cubic core across Theorems 1–5, including
a verified bivariate ring reflection engine (BExpr.norm_eval, bexpr_nonneg_of_norm), the
q−1
uniform finite-d projective-pair bound κq (d) > 8(q+1)
(proj_pair_finite_d_kappa_lb) and
q ≥ 8 crossover (proj_pair_beats_mod_poly_all_q_ge_8), the complete 3-zone and 2-regime
algebra of Theorem 4, and all 12 strict ceiling-break checks of Theorem 5. Standard finitegeometry, harmonic-analysis, and density bridge steps (Bose–Burton [3], Bruen–Beutelspacher–
Heim [4, 2, 12], Ore–DeMillo–Lipton–Schwartz–Zippel [13, 6, 14, 18], Ellenberg–Gijswijt [7],
Furstenberg–Katznelson [11], and affine-flat averaging) are proved in prose in Sections 2–6.
• Dual AST-audited zero-float Python verifiers: verify_zero_float.py (6/6 checks PASS)
and verify_independent.py (4/4 checks PASS) use strictly Python standard-library exact
integer and Fraction arithmetic, self-auditing their ASTs for zero floating-point literals or
calls. They exhaustively verify Theorem 1 on all 2,925 3-subsets of F33 (117 exact line cylinders),
cross-check Theorem 2 across q ∈ [2, 101] and direct dot-product Parseval identities on F33 and
F34 , compute the exact Ellenberg–Gijswijt + Varnavides threshold m0 = 28, d0 (3) = 60, verify
Theorem 4 across 17 prime powers q ∈ [3, 64], classify Proposition 1 exhaustively, and certify all
12 Theorem 5 bounds independently via exact Sturm sequences and adaptive Bernstein-basis
subdivision (89 leaves).

7.2

Open Problems

1
1. Upgrading Ω(q −3 ) to the optimal Θ(q −2 ) scale: Theorem 4 breaks 1 − 1/q by 200q
3 , whereas
1
1
1
−4
the subspace construction satisfies 1 − q − cq (∞, 0) = q2 − q3 + O(q ). Does a degree-4
moment polynomial (incorporating U 2 affine-2-flat counts) or a (d + 2)-flat hierarchy yield
lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − qc2 for all q ≥ 3?
809
∗
2. Exact value of λ∗3 (d, 1): Theorem 5 narrows λ∗3 (2, 1) to [ 16
27 , 1250 ] ≈ [0.5926, 0.6472] and λ3 (∞, 1)
∗
to [0.5601, 0.6294]. Is the linear subspace lower bound λ3 (d, 1) = c3 (d, 0) exact for all d ≥ 2,
or does a non-subspace construction strictly beat c3 (d, 0)?

3. Uniform small-d breaking for all q ∤ s: Theorem 3 breaks 1 − 1/q for all q ∤ s and d ≥ d0 (q),
while Theorem 5 covers every d ≥ 2 for (q, s) = (3, 1). Can a finite-d stability refinement of
Theorem 1 eliminate the +εq,d term and prove supd≥2,q∤s λ∗q (d, s) < 1 − 1/q for every prime
power q ≥ 3?

References
[1] N. Alon, M. Axenovich, and J. Goldwasser, Hypercube statistics, arXiv:2410.20498 (2024).
[2] A. Beutelspacher, Blocking sets and partial spreads in finite projective spaces, Geom. Dedicata
9 (1980), 425–449.
[3] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.

13


[4] A. Bruen, Baer subplanes and blocking sets, Bull. Amer. Math. Soc. 76 (1970), 342–344.
[5] T.-W. Chao, Z. Xu, and D. Zakharov, Asymptotically sharp bounds for affine subspace
statistics in Fn2 , arXiv:2607.25920 (2026).
[6] R. A. DeMillo and R. J. Lipton, A probabilistic remark on algebraic program testing, Inform.
Process. Lett. 7 (1978), 193–195.
[7] J. S. Ellenberg and D. Gijswijt, On large subsets of Fnq with no three-term arithmetic
progression, Ann. of Math. (2) 185 (2017), 339–343.
[8] L. Eriksson, Breaking the 1/2 parity barrier for odd-weight affine subspace statistics in Fn2 ,
AIRR.SCIENCE, ARR-2026-0EY32WXTVW8NN8NZ (2026).
[9] L. Eriksson, Quadratic-order sharp bounds for even-weight affine subspace statistics in Fn2 via
a multi-scale Bonferroni–Fourier hierarchy, AIRR.SCIENCE, ARR-2026-6EXR6BCV149TARQD
(2026).
[10] L. Eriksson, Affine subspace statistics over general finite fields Fnq : Dual Bose–Burton
obstructions, quadratic-order q-adic bounds, exact ternary line statistics, and refutation of
the Poisson 1/e law, AIRR.SCIENCE, ARR-2026-65ZC55MT378338BH (2026).
[11] H. Furstenberg and Y. Katznelson, A density version of the Hales–Jewett theorem, J. Anal.
Math. 57 (1991), 64–119.
[12] U. Heim, Blockierende Mengen in endlichen projektiven Räumen, Mitt. Math. Sem. Giessen
226 (1996), 4–82.
[13] Ø. Ore, Über höhere Kongruenzen, Norsk Mat. Forenings Skrifter Ser. I 7 (1922), 15 pp.
[14] J. T. Schwartz, Fast probabilistic algorithms for verification of polynomial identities, J. ACM
27 (1980), 701–717.
[15] T. Tao, A symmetric formulation of the Croot–Lev–Pach–Ellenberg–Gijswijt capset bound,
blog post, May 18, 2016.
[16] P. Varnavides, On certain sets of positive density, J. London Math. Soc. 34 (1959), 358–360.
[17] Z. Xu, Affine subspace statistics in the hypercube, arXiv:2604.04198 (2026).
[18] R. Zippel, Probabilistic algorithms for sparse polynomials, in Symbolic and Algebraic Computation (EUROSAM ’79), Lecture Notes in Comput. Sci. 72, Springer (1979), 216–226.

14

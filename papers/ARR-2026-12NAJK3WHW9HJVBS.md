# Exact Affine Subspace Statistics lambda*_q(d, 1) = c_q(d, 0) over Large Finite Fields F_q^n, Local Subspace Stability, and Optimal Theta(q^{-2}) Breaking of the 1 - 1/q Coprime Barrier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-12NAJK3WHW9HJVBS/](https://airr.science/papers/ARR-2026-12NAJK3WHW9HJVBS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-12NAJK3WHW9HJVBS/ARR-2026-12NAJK3WHW9HJVBS-v1.pdf](https://airr.science/papers/ARR-2026-12NAJK3WHW9HJVBS/ARR-2026-12NAJK3WHW9HJVBS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-12NAJK3WHW9HJVBS` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, exact extremal combinatorics, Baer subplane barrier, subspace stability, Fourier rigidity, Freiman-4/3 subgroup lemma, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.80/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202612najk3whw9hjvbs.v1](https://n2t.net/ark:/77985/a1arr202612najk3whw9hjvbs.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Affine Subspace Statistics lambda*_q(d, 1) = c_q(d, 0) over Large Finite Fields F_q^n, Local Subspace Stability, and Optimal Theta(q^{-2}) Breaking of the 1 - 1/q Coprime Barrier. AIRR.SCIENCE, ARR-2026-12NAJK3WHW9HJVBS (v1). https://airr.science/papers/ARR-2026-12NAJK3WHW9HJVBS/

```bibtex
@article{arr_2026_12najk3whw9hjvbs,
  author  = {Lluis Eriksson},
  title   = {{Exact Affine Subspace Statistics lambda*_q(d, 1) = c_q(d, 0) over Large Finite Fields F_q^n, Local Subspace Stability, and Optimal Theta(q^{-2}) Breaking of the 1 - 1/q Coprime Barrier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-12NAJK3WHW9HJVBS (v1)},
  url     = {https://airr.science/papers/ARR-2026-12NAJK3WHW9HJVBS/},
}
```

## Abstract

For a prime power q = p^e >= 3 and integers n >= d >= 1, let lambda*_q(n, d, 1, A) denote the fraction of d-dimensional affine subspaces (d-flats) F subseteq F_q^n satisfying |F cap A| = 1, and define lambda*_q(d, 1):= lim_{n -> infinity} max_{A subseteq F_q^n} lambda*_q(n, d, 1, A). A codimension-d affine subspace achieves c_q(d, 0):= prod_{i=1}^d (1 - q^{-i}) = 1 - 1/q - 1/q^2 + O(q^{-5}), while our companion paper (ARR-2026-681SBF3WQX9MTSW6) broke the universal 1 - 1/q coprime ceiling by 1/(200 q^3), leaving open both the optimal Theta(q^{-2}) scale and whether lambda*_q(d, 1) = c_q(d, 0) holds exactly. We resolve both open problems across five main theorems: (1) Universal Omega(q^{-3/2}) non-line hyperplane cliff for all q >= 3 and all d >= 2: every subset B subseteq F_q^{d+1} not a single affine line satisfies M_1(B; F_q^{d+1})/(q theta_d) <= 1 - 1/q - Delta^{nl}(q) with Delta^{nl}(q) > 1/(6 q sqrt(q)) for all q >= 3, tightening to the exact Baer-barrier scale (q - 1)/(q(q + 1)(sqrt(q) + 1)) for all q >= 25 (> 3/(4 q sqrt(q)) for q >= 25, > 9/(10 q sqrt(q)) for q >= 256). (2) Exact local optimality and quantitative L^1 subspace stability for all q >= 3 and all d >= 1: lambda*_q(n, d, 1, A) <= c_q(d, 0) - (2 c_q(d, 0) - 1) Delta_1 + Delta_1^2/2 + O_d(q^{-n}) where Delta_1 = |A triangle C*|/|C*|, establishing C* as a strict local maximizer inside Delta_1 < 2(2 c_q(d, 0) - 1) (radius > 0.2405 for q = 3, >= 2/3 -> 2 for q >= 4). (3) Self-contained quantitative full-line Fourier rigidity in F_q^n via a 4-line Freiman-4/3 subgroup lemma and Lagrange's theorem: whenever mu_line(A) >= (1 - eta_0) alpha^2 + q^{-n} (eta_0 = 1/450 for q >= 4; 1/1800 for q >= 3), the large Fourier spectrum generates an exact F_q-subspace H = Gamma + Gamma and A lies inside the Theorem 2 stability ball of a single coset C* of H^perp, forcing lambda*_q(n, d, 1, A) <= c_q(d, 0) + O_d(q^{-n}). (4) Exact determination lambda*_q(d, 1) = c_q(d, 0) (with global L^1 stability) for every prime power q >= 320,000 and every finite dimension d >= 2, uniting Theorems 1-3 with projective Paley-Zygmund and one-sided Paley-Zygmund on (|H cap A| - q)_+. (5) Optimal universal Theta(q^{-2}) breaking limsup_{d -> infinity} lambda*_q(d, 1) <= 1 - 1/q - 1/(8000 q^2) for every prime power q >= 3, together with 14 Sturm- and 109-leaf Bernstein-certified cubic-moment bounds breaking 1 - 1/q uniformly for all d >= 2 across q in {4, 5, 7, 8, 9, 11, 13} and sharpening prior asymptotic breaks by 1.67x-3.13x. All core algebraic, non-line cliff, Bonferroni, Freiman-4/3, Paley-Zygmund, and threshold inequalities (41 theorems, including polymorphic OrderedCommRing reflection covering all real sqrt(q)) are constructively formalized in zero-dependency Lean 4.31.0 (zero sorry, zero warnings, zero Classical.choice) and cross-checked by two AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-12NAJK3WHW9HJVBS v1 [Combinatorics] 6 Dec 2026

Exact Affine Subspace Statistics λ∗q (d, 1) = cq (d, 0) over
Large Finite Fields Fnq,
Local Subspace Stability, and Optimal Θ(q −2) Breaking
of the 1 − 1/q Coprime Barrier
Lluis Eriksson∗
December 6, 2026

Abstract
Let q = pe ≥ 3 be a prime power, let n ≥ d ≥ 1 be integers, and for A ⊆ Fnq let
∗
λq (n, d, 1, A) denote the fraction of d-dimensional affine subspaces (d-flats) F ⊆ Fnq satisfying
|F ∩A| = 1. Define λ∗q (n, d, 1) := maxA⊆Fnq λ∗q (n, d, 1, A) and λ∗q (d, 1) := limn→∞ λ∗q (n, d, 1). A
codimension-d affine subspace C ∗ ⊂ Fnq yields the universal lower bound λ∗q (d, 1) ≥ cq (d, 0) :=
Qd
1
1
−i
−5
), whereas our companion paper [7] broke the 1 − 1/q
i=1 (1 − q ) = 1 − q − q 2 + O(q
1
coprime barrier at the cubic-moment scale lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 200q
3 , leaving open
whether the optimal Θ(q −2 ) scale—or even the exact subspace value cq (d, 0)—can be achieved.

We resolve both questions across five main theorems, using purely elementary finite-geometry,
Fourier, and additive-combinatorial methods:
1. Universal Ω(q −3/2 ) non-line hyperplane cliff: For every prime power q ≥ 3, every d ≥ 2,
and every subset B ⊆ Fd+1
that is not a single affine line (of size q), the fraction of affine
q
M1 (B;Fd+1
)
q
≤ 1 − 1q − 6q1√q , tightening for all
qθd
q−1
3√
√
q ≥ 25 and d ≥ 2 to the exact Baer-barrier scale q(q+1)(
q+1) (> 4q q for q ≥ 25 and
> 10q9√q for q ≥ 256).

hyperplanes meeting B in 1 point satisfies

2. Exact local optimality and quantitative L1 stability of codimension-d affine subspaces: For
every prime power q ≥ 3, every d ≥ 1, every codimension-d affine subspace C ∗ ⊂ Fnq , and
every A ⊆ Fnq with normalized symmetric difference ∆1 := |A△C ∗ |/|C ∗ |,

∆2
λ∗q (n, d, 1, A) ≤ cq (d, 0) − 2cq (d, 0) − 1 ∆1 + 1 + Od (q −n ),
2
proving that C ∗ is a strict quantitative local maximizer inside the L1 ball ∆1 < 2(2cq (d, 0)−
1) (radius > 0.2405 for q = 3, and ≥ 2/3 → 2 for all q ≥ 4).
3. Self-contained quantitative full-line Fourier rigidity in Fnq : Using an elementary 4-line
Freiman-4/3 subgroup lemma and Lagrange’s theorem, we prove that whenever the full-line
density µline (A) := PrL∈Aff q (n,1) [L ⊂ A] satisfies µline (A) ≥ (1 − η0 )α2 + q −n (η0 = 1/450
for q ≥ 4; η0 = 1/1800 for q ≥ 3), the large Fourier spectrum generates an exact Fq -linear
subspace H = Γ + Γ of size q r and A lies inside the Theorem 2 stability ball of a single
coset C ∗ of H ⊥ , forcing λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n ).
4. Exact determination λ∗q (d, 1) = cq (d, 0) for all large prime powers and every dimension
d ≥ 2: Uniting Theorems 1–3 with a projective Paley–Zygmund single-line
Qdbound and
one-sided Paley–Zygmund on (|H ∩ A| − q)+ , we prove λ∗q (d, 1) = cq (d, 0) = i=1 (1 − q −i )
exactly for every prime power q ≥ 320,000 and every finite dimension d ≥ 2.
∗

Independent Researcher, Östersund, Sweden (editor@airr.science). AIRR ID: ARR-2026-12NAJK3WHW9HJVBS.
Code and Lean 4 proofs: https://github.com/lluiseriksson/affine-subspace-exact-large-q.

1


5. Optimal universal Θ(q −2 ) breaking for all q ≥ 3 and 14 certified bounds across q ∈
1
{4, 5, 7, 8, 9, 11, 13}: For every prime power q ≥ 3, lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 8000q
2
(resolving Open Problem 1 of [7]); moreover, combining Theorem 1 with exact rational
Sturm and adaptive Bernstein certification establishes uniform all-d ≥ 2 breaking of
1 − 1/q for every q ∈ {4, 5, 7, 8, 9, 11, 13} and sharpens all prior asymptotic breaks for
q ∈ {4, 5, 7, 8, 9} by factors of 1.67× to 3.13×.
All core algebraic, non-line cliff, Bonferroni, Freiman-4/3, Paley–Zygmund, and threshold
inequalities (41 theorems, including polymorphic reflection over arbitrary ordered commutative
√
rings covering all real q) are constructively formalized in zero-dependency Lean 4.31.0 (no
sorry, warnings, or Classical.choice); the harmonic-analysis, projective incidence, and
affine-flat averaging bridges are proved in prose and cross-checked by two AST-audited
zero-float Python verifiers.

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
extremal density λ∗q (d, s) := limn→∞ λ∗q (n, d, s) = inf n≥d λ∗q (n, d, s) exists. Following the hypercube statistics program of Alon, Axenovich, and Goldwasser [1] and the binary affine theory of
Xu [11], Chao, Xu, and Zakharov [3], and the author [4, 5], our companion papers [6, 7] developed
the general finite-field theory over Fnq (q ≥ 3).
For single-point intersections (s = 1), a codimension-d affine subspace C ∗ ⊂ Fnq (of density
α = q −d ) intersects a uniformly random d-flat F ∈ Aff q (n, d) in exactly 1 point with probability
cq (d, 0) :=

d
Y
i=1

1−q

−i 

1
> 1−
q


1
1−
q(q − 1)


=1−

1
1
− 2,
q q

(1)

strictly refuting the binary Poisson 1/e law across all q ≥ 3 and d ≥ 1 [6]. On the upperbound side, dual Bose–Burton in PG(d + 1, q)∗ yields the universal coprime ceiling λ∗q (d, 1) ≤
d

q −1
1 − qd+1
→ 1 − 1q [6], which is exact for ternary lines (λ∗3 (1, 1) = 2/3). In [7], we broke the 1 − 1/q
−1
coprime barrier across all prime powers q ≥ 3, establishing an elementary cubic-moment bound
1
lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 200q
3 and twelve Sturm-certified breaks for q ∈ {3, 4, 5, 7, 8, 9}.
Two fundamental open problems remained from [7]:

(1) Optimal Θ(q −2 ) scale (Open Problem 1 of [7]): Why did the 3-moment relaxation plateau
at Ω(q −3 ) when the subspace gap (1 − 1/q) − cq (∞, 0) = q12 + O(q −5 ) is Θ(q −2 )? Indeed, a
synthetic 2-point distribution putting probability 1 − q −3 at Y = q and q −3 at Y = q + q 2
2
matches the first three moment inequalities of [7] (due to the q−2
6 λ collinear-triple slack)
−3
while staying within O(q ) of 1 − 1/q, demonstrating that beating Ω(q −3 ) requires genuine
structural information beyond the 3-moment relaxation.
(2) Exact optimality of codimension-d subspaces (Open Problem 2 of [7]): Is λ∗q (d, 1) = cq (d, 0)
exact for d ≥ 2, or can a non-subspace perturbation beat cq (d, 0)?
In this paper we resolve both questions. First, we uncover a sharp Ω(q −3/2 ) non-line hyperplane
cliff in Fd+1
(Theorem 1): every subset B ⊆ Fd+1
that is not a single affine line drops below
q
q
√
−3/2
1 − 1/q by Ω(q
), matching the Baer projective subplane scale at |B| = q + q + 1 and
√
exceeding the subspace gap q −2 by a Θ( q) factor! Second, we prove that codimension-d affine
subspaces are strict quantitative local maximizers of λ∗q (n, d, 1, ·) for every q ≥ 3 and every d ≥ 1
(Theorem 2). Third, we establish a completely self-contained full-line Fourier rigidity theorem
2


in Fnq (Theorem 3) via a 4-line Freiman-4/3 subgroup lemma and Lagrange’s theorem, proving
that any set with full-line density µline (A) ≥ (1 − η0 )α2 lies inside the Theorem 2 stability ball
of a codimension-d affine subspace (and hence satisfies λ∗q (d, 1, A) ≤ cq (d, 0)). Fourth, whenever
µline (A) < (1−η0 )α2 , combining the projective Paley–Zygmund single-line bound (for λ ≤ (1+β)q)
and one-sided Paley–Zygmund on (|H ∩ A| − q)+ (for λ > (1 + β)q) with the Ω(q −3/2 ) non-line
cliff beats cq (d, 0) for every finite dimension d ≥ 2 once q ≥ 320,000, giving the first exact
determination of λ∗q (d, 1) across all d ≥ 2 in any finite field (Theorem 4). Finally, combining the
same machinery at q ≥ 41 with [7] for q ≤ 40 establishes the universal optimal Θ(q −2 ) bound
1
lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 8000q
2 for all q ≥ 3, while plugging Theorem 1 into exact rational
Sturm/Bernstein optimization produces 14 certified bounds breaking 1 − 1/q uniformly for all
d ≥ 2 across q ∈ {4, 5, 7, 8, 9, 11, 13} (Theorem 5).
r+1
Throughout, write θr := |PG(r, q)| = q q−1−1 for r ≥ 0, M := q d+1 , and for B ⊆ Fd+1
let
q
d+1
d+1
M1 (B; Fq ) be the number of affine hyperplanes (d-flats) H ⊂ Fq satisfying |H ∩ B| = 1.

1.1

Statements of the Main Theorems

Theorem 1 (Universal Ω(q −3/2 ) Non-Line Hyperplane Cliff for All q ≥ 3, d ≥ 2). Let q ≥ 3
be a prime power, let d ≥ 2, and let B ⊆ Fd+1
be any subset that is not a single affine line (of
q
cardinality q). Then
M1 (B; Fd+1
1
q )
≤ 1 − − ∆nl (q),
(2)
qθd
q
where:
(a) for every prime power q ≥ 3 and every d ≥ 2, ∆nl (q) > 6q1√q ;
q−1
3√
√
(b) for every prime power q ≥ 25 and every d ≥ 2, ∆nl (q) ≥ q(q+1)(
q+1) > 4q q ;
q−1
9√
√
(c) for every prime power q ≥ 256 and every d ≥ 2, ∆nl (q) ≥ q(q+1)(
q+1) > 10q q .

Theorem 2 (Exact Local Optimality and Quantitative L1 Subspace Stability). Let q ≥ 3 be a
prime power, let n ≥ d ≥ 1, let C ∗ ⊂ Fnq be any codimension-d affine subspace (of size q n−d ), and
∗

|
let A ⊆ Fnq have normalized symmetric difference ∆1 := |A△C
|C ∗ | . Then

∆21
+ Od (q −n ).
(3)
2
Consequently, for every sequence An ⊆ Fnq whose normalized
symmetric difference satisfies

0 < lim inf n→∞ ∆1 (An ) ≤ lim supn→∞ ∆1 (An ) < 2 2cq (d, 0) − 1 (radius > 0.2405 for q = 3, and
2
∗
> 2(q−3)
q−1 ≥ 3 → 2 for all q ≥ 4), lim supn→∞ λq (n, d, 1, An ) < cq (d, 0) strictly.
λ∗q (n, d, 1, A) ≤ cq (d, 0) − 2cq (d, 0) − 1 ∆1 +


Theorem 3 (Self-Contained Quantitative Full-Line Fourier Rigidity in Fnq ). Let q = pe ≥ 3 be a
prime power, let A ⊆ Fnq have density α := |A|/q n > 0, and let µline (A) := PrL∈Aff q (n,1) [L ⊂ A].
Suppose τ ∈ (0, 81 ) and η0 > 0 satisfy
1
4
η0
<
1−
2
(1 − 4τ )
3
τ


1−

and

η0
2η0
1
−
>
.
2
τ
τ (1 − τ )
2(1 − 4τ )2

(4)

If µline (A) ≥ (1 − η0 )α2 + q −n , then the large Fourier spectrum Γ := {ξ ∈ Fnq : |1c
A (ξ)| ≥ (1 − τ )α}
generates an exact Fq -linear subspace H := Γ + Γ ≤ Fnq of size |H| = q r (r ∈ Z≥0 ) satisfying
1
1 − ητ0 ≤ q r α ≤ (1−4τ
, and there exists a coset C ∗ of the codimension-r subspace W := H ⊥ with
)2
normalized symmetric difference
|A△C ∗ |
1
2η0
≤
.
−1+
∗
2
|C |
(1 − 4τ )
τ
In particular, for every d ≥ 1 and n sufficiently large:
3

(5)


(a) Universal Non-Line Cliff (d ¸ 2)

(b) Local L 1 Subspace Stability (Thm. 2)

10−2

10−5
10−6

10−2

−0.1

10−3
10−4

0.0

Margin strictly below 1 ¡ 1=q

Asymptotic excess ¸q¤ (n; d; 1; A) ¡ cq (d; 0)

Hyperplane drop below 1 ¡ 1=q

10−1

(c) Optimal £(q ¡2 ) & Certified Breaks
10−1

10−3

−0.2

Baer scale
q ¡p1
q(q + 1)( q + 1)

Thm. 1 all-d ¸ 2 cliff
Universal 6q1p q (q ¸ 3)
Subspace gap q ¡2

101

102

103

10−5

q = 3 (radius r = 0:24)
q = 4 (radius r = 0:75)
q = 5 (radius r = 1:04)
q = 9 (radius r = 1:51)
q = 25 (radius r = 1:83)

−0.4

Prime power q

Full gap (1 ¡ 1=q) ¡ cq (1; 0)
Thm. 5(b) asymp. (1.67–3.13£)
Thm. 5(b) uniform all d ¸ 2
Prior [7] asymp.
Thm. 5(a) universal 8000q1

10−4

−0.3

q ¡3=2

2

10−6

0.00 0.25 0.50 0.75 1.00 1.25 1.50 1.75

4

Normalized symmetric difference ¢1 = jA △ C ¤ j=jC ¤ j

5

7

8

9

Prime power q

11

13

Figure 1: Summary of the main theorems. (a) Universal Ω(q −3/2 ) non-line hyperplane cliff of
Theorem 1 across prime powers q ∈ [3, 997] (d ≥ 2): exact monotone all-d ≥ 2 drop vs. the Baerq−1
−2
1
√
barrier scale q(q+1)(
q+1) and the subspace gap q . (b) Exact local L subspace stability profile of
Theorem 2: asymptotic (n → ∞) upper bound λ∗q (n, d, 1, A)−cq (d, 0) ≤ −(2cq (d, 0)−1)∆1 +∆21 /2
across q ∈ {3, 4, 5, 9, 25}. (c) Optimal Θ(q −2 ) breaking of Theorem 5 across q ∈ {4, 5, 7, 8, 9, 11, 13}:
1
uniform all-d ≥ 2 breaks, 1.67×–3.13× sharpened asymptotic breaks vs. [7], and universal 8000q
2
curve.
1
1
1
• if q ≥ 4 and (τ, η0 ) = ( 55
, 450
), then µline (A) ≥ (1 − 450
)α2 + q −n implies λ∗q (n, d, 1, A) ≤
−n
cq (d, 0) + Od (q );
1
1
1
• if q ≥ 3 and (τ, η0 ) = ( 90
, 1800
), then µline (A) ≥ (1 − 1800
)α2 + q −n implies λ∗q (n, d, 1, A) ≤
−n
cq (d, 0) + Od (q ).

Theorem 4 (Exact Determination λ∗q (d, 1) = cq (d, 0) for All q ≥ 320,000 and All d ≥ 2). For
every prime power q ≥ 320,000 and every finite dimension d ≥ 2,
λ∗q (d, 1) = cq (d, 0) :=

d
Y

1 − q −i .


(6)

i=1

Moreover, any sequence of sets An ⊆ Fnq attaining limn→∞ λ∗q (n, d, 1, An ) = cq (d, 0) satisfies
minC ∗ |An △C ∗ |/|C ∗ | → 0 over codimension-d affine subspaces C ∗ ⊂ Fnq .
Theorem 5 (Optimal Θ(q −2 ) Breaking and 14 Certified Bounds). (a) Universal Θ(q −2 ) breaking: For every prime power q ≥ 3,
lim sup λ∗q (d, 1) ≤ 1 −
d→∞

1
1
−
.
q 8000q 2

(7)

(b) Uniform all-d ≥ 2 and sharpened asymptotic certificates: Combining Theorem 1 with exact
rational Sturm root-isolation (independently re-certified by 109-leaf adaptive Bernstein subdivision) proves all 14 strict ceiling breaks in Table 1, including uniform breaking across every
finite d ≥ 2 for all q ∈ {4, 5, 7, 8, 9, 11, 13} and 1.67×–3.13× larger asymptotic break margins
than [7] across q ∈ {4, 5, 7, 8, 9}.
Figure 1 summarizes the Ω(q −3/2 ) non-line cliff across d ≥ 2, the local L1 subspace stability
profiles of Theorem 2, and the sharpened Theorem 5 bounds across q ∈ {4, . . . , 13}.

2

Proof of Theorem 1: Universal Ω(q −3/2 ) Non-Line Hyperplane
Cliff

We first record the exact projective avoidance inequality for solo hyperplanes through a point
x ∈ B.
4


Lemma 1 (Projective Bonferroni–Paley–Zygmund Solo-Hyperplane Bound). Let q ≥ 3, d ≥ 2,
B ⊆ Fd+1
q , and x ∈ B. Let Sx ⊂ PG(d, q) denote the set of r(x) := |Sx | directions of affine
lines through x meeting B \ {x}, and let M1 (x) be the number of affine hyperplanes H ∋ x with
H ∩ B = {x}. Then for every integer 1 ≤ r ≤ r(x):
(i) M1 (x) ≤ θd − rθd−1 + 2r θd−2 , hence


M1 (x)
q 2 − 1 r(r − 1)
≤1−r 3
+
;
θd
q −1
2q 2
2

2
r· q3 −1
rθd−1
M1 (x)
q −1
≤
1
−
(ii) M1 (x) ≤ θd − θd−1 +(r−1)θ
,
hence
θd
1+(r−1)/q ;
d−2

is any affine line with x ∈
/ L and m := |L ∩ B| ≥ 1, then M1 (x) ≤ (q + 1 − m)q d−1 ,
(iii) if L ⊂ Fd+1
q
3

hence Mθ1d(x) ≤ q3q−1 · (q−1)(q+1−m)
.
q2
Proof. A hyperplane H ∋ x satisfies H ∩ B = {x} if and only if its projective direction H ∗ ∈
PG(d, q)∗ avoids every point of Sx . Fix any r-element subset Sx′ ⊆ Sx (1 ≤ r ≤ r(x)) and
let mH := |H ∗ ∩ Sx′ | ∈ Z≥0 . Since every point of PG(d, q) lies in θd−1 hyperplanes
and every
P
P
mH
r
unordered pair lies in θd−2 hyperplanes, H ∗ mH = rθd−1 and H ∗ 2 = 2 θd−2 .
(i) For every integer m ≥ 0, 1m=0 ≤ 1−m+ m
2 (thm2_bonf2_indicator), so summing over all

θd−1
q d −1
q 2 −1
θd = q d+1 −1 ≥ q 3 −1
θ
q d−1 −1
1
for all d ≥ 2 (thm1_theta_ratio_monotone) together with d−2
(i).
θd = q d+1 −1 < q 2 proves P
( mH )2
(ii) By Cauchy–Schwarz on the θd −M1 (x) hyperplanes with mH ≥ 1, θd −M1 (x) ≥ P m2 =
H
2
r2 θd−1
θd−2
θd−1
q 2 −1
1
rθd−1 +r(r−1)θd−2 . Dividing by θd and applying θd ≥ q 3 −1 and θd−1 < q proves (ii).

θd hyperplanes gives M1 (x) ≤ θd −rθd−1 + 2r θd−2 . Dividing by θd and using


(iii) Let Π := aff(L, x) be the affine 2-plane spanned by L and x. Any hyperplane H ∋ x
either contains Π (hitting all m points of L ∩ B), intersects Π in the unique line through x
parallel to L (θd−1 − θd−2 = q d−1 hyperplanes), or intersects Π in one of the q lines joining x
to a point y ∈ L (avoiding L ∩ B only for the q − m points y ∈ L \ B, each contributing q d−1
d−1
3
hyperplanes). Thus M1 (x) ≤ (1 + q − m)q d−1 . Since q θd = MM−1 q−1
for all d ≥ 2
≤ q3q−1 q−1
q2
q2
(thm1_M_prefactor_monotone), (iii) follows.
Proof of Theorem 1. For q = 3 and d ≥ 2, Proposition 1 of [7] (with the 2-line bound for k ≤ 3

M1 (B;Fd+1
)
M
14 27
7
3
≤ 14
3θd
27 M −1 ≤ 27 · 26 = 13 for all non-line subsets of size k ≤ 5, while for
M (B;Fd+1 )
all k ≥ 6 the q-ary Jensen–Parseval cap [7, Theorem 2(c)] gives 1 3θd 3
≤ JP3 (6) = 47 (since
d+1
7
4
drops below 23 by at
13 < 7 and JP3 (k) decreases for k ≥ 6). Hence every non-line B ⊆ F3
2
4
2
1√
least 3 − 7 = 21 > 6·3 3 (thm1_q3_jp6_drop_beats_cliff).
P
Assume now q ≥ 4 and d ≥ 2, and set k := |B|. Since M1 (B; Fd+1
q ) =
x∈B M1 (x), we

non-line) gives

consider three exhaustive ranges for k.
1 (B)
Range 1 (0 ≤ k ≤ q, B not a single affine line). If k ∈ {0, 1}, Mqθ
≤ 1q ≤ 1 − 1q − 21 . If
d
d

3

2

1 (B)
2 ≤ k ≤ q − 1, every x ∈ B has r(x) ≥ 1, giving M1 (x) ≤ q d and Mqθ
≤ (q−1)q
≤ q3q−1 (q−1)
.
qθd
q2
d
d−1
If k = q and B is not a single line, every x ∈ B has r(x) ≥ 2, giving M1 (x) ≤ (q − 1)q
and the
q(q−1)q d−1
q 3 (q−1)2
1
≤ q3 −1 q2 . Its drop below 1 − q is
identical upper bound
qθd

q − 1 q(q − 1)2
(q − 1)(q 2 − 1)
9
− 3
=
>
√
3
q
q −1
q(q − 1)
10q q
(thm1_le_q_nonline_gap).

5

(∀q ≥ 3)


√
Range 2 (k = q + u with u ≥ q + 1, i.e. (u − 1)2 ≥ q). By the sharp q-ary Jensen–Parseval
cap [7, Theorem 2(c)] (valid for every finite d ≥ 1),


1
q

1−


M1 (B; Fd+1
1
q )
≥ 1−
qθd
q


−


− JPq (q + u) =

(q − 1)(u2 − u − q)
.
q (q − 1)(q + u) + u2

2

u −u−q
The function u 7→ (q−1)(q+u)+u
2 is strictly increasing for all real u ≥ 1, since for any d > 0 its cross
difference factors identically as dq q(2u+d)+u(u+d) > 0 (thm1_jp_monotone_in_u). Evaluating
√
at u = s+1 with s := q uses u2 −u−q = s and the exact factorization (q−1)(q+s+1)+(s+1)2 =
(q + 1)s(s + 1) (thm1_jp_at_sqrt_q_plus_1_identity), giving the exact Baer-barrier drop


1−

1
q


− JPq (q + u) ≥

q−1
.
√
q(q + 1)( q + 1)

(8)

Polymorphic ring reflection over arbitrary ordered commutative rings (hence valid for all real
√
q−1
1
√
√
s = q, square or non-square) confirms that (8) satisfies q(q+1)(
q+1) < q q (thm1_baer_
lt_inv_qs), exceeds 3q1√q > 6q1√q for all real q ≥ 4 (thm1_jp_cliff_all_q_ge_4), exceeds
3√
9√
4q q for all real q ≥ 25 (thm1_jp_cliff_all_q_ge_25), and exceeds 10q q for all real q ≥ 256

(thm1_jp_cliff_all_q_ge_256).
√
√
Range 3 (k = q + u with 1 ≤ u < q + 1, i.e. (u − 1)2 < q). Write s := q ∈ R>0 and define
2
the Bonferroni-2 upper-bound profile from Lemma 1(i) by fq (r) := 1 − r qq3 −1
+ r(r−1)
. For any
−1
2q 2
real 0 ≤ r1 ≤ r2 ≤ q,
fq (r1 ) − fq (r2 ) = (r2 − r1 )

2q 2 (q 2 − 1) − (r1 + r2 − 1)(q 3 − 1)
≥0
2q 2 (q 3 − 1)

because r1 + r2 − 1 ≤ 2q − 1 and 2q 2 (q 2 − 1) − (2q − 1)(q 3 − 1) = (q − 1)(q 2 − q + 1) > 0
(thm1_bonf2_monotone_in_r). Let m := maxL |L ∩ B| ∈ {2, . . . , q} and fix a line L attaining
|L ∩ B| = m. Split into three exhaustive cases on m:
• Case M1 (m ≥ u + 2): Every x ∈ L ∩ B (m points) has r(x) ≥ 2, hence M1 (x) ≤ (q − 1)q d−1 ;
every x ∈ B \ L (q + u − m points) satisfies M1 (x) ≤ (q + 1 − m)q d−1 by Lemma 1(iii)
(with m ≥ 3). By the exact quadratic identity m(q − 1) + (q + u − m)(q + 1 − m) =
q 2 − q + u − (m − u − 2)(q − m) ≤ q 2 − q + u (thm1_case_M1_quadratic_identity), we obtain


1−

1
q


−

M1 (B)
q − 1 q2 − q + u
q 2 − qu − 1
≥
− 2
=
.
qθd
q
q +q+1
q(q 2 + q + 1)

Since u < s + 1, for every real q ≥ 9 (s ≥ 3, setting a := s − 3 ≥ 0),
q 2 − qu − 1
1
s5 − 2s4 − s3 − s2 − s − 1
a5 + 13a4 + 65a3 + 152a2 + 155a + 41
−
>
=
>0
q(q 2 + q + 1) qs
s3 (s4 + s2 + 1)
s3 (s4 + s2 + 1)
q−1
1
.
(thm1_case_M1_all_real_q_ge_9), strictly exceeding qs
> q(q+1)(s+1)

• Case M2 (m = u + 1): Every x ∈ L ∩ B (u + 1 points) has the q − 1 points of B \ L
covered by lines other than L, each containing at most m − 1 = u points of B \ {x}, so
s2 −1
r(x) ≥ 1 + ⌈(q − 1)/u⌉. Since u < s + 1, we have q−1
u = u > s − 1, hence r(x) ≥ ⌈s⌉ =: r2
uniformly for all 1 ≤ u < s + 1 (with s ≤ r2 ≤ q). Applying Lemma 1(i) with r2 on L ∩ B
(using fq (r2 ) ≤ fq (s)) and Lemma 1(iii) (with m = u + 1 ≥ 2) on B \ L yields
1
1−
q


−

M1 (B)
q−1 u+1
q−1
q3
(q − 1)(q − u)
≥ DM2 (q, u, s) :=
−
fq (s) −
· 3
·
.
qθd
q
q
q
q −1
q2
6


6

5

4

3

2

−3s +s −s+1
Observe that DM2 (s2 , u, s) is affine-linear in u with positive slope 2s −5s2s+3s
>0
5 (s4 +s2 +1)
for all real s ≥ 3 (thm1_case_M2_coeff_u_pos), so its minimum over u ≥ 1 occurs at u = 1.
Evaluating at u = 1 with a := s − 4 ≥ 0 gives, for every real q ≥ 16 (s ≥ 4),


s5 (s6 − 1) DM2 (s2 , 1, s) −

1
s3


= a8 + 28a7 + 337a6 + 2264a5 + 9198a4
+ 22755a3 + 32357a2 + 22169a + 3795 > 0

q−1
1
> q(q+1)(s+1)
.
(thm1_case_M2_all_real_q_ge_16), again strictly beating qs
q
• Case M3 (2 ≤ m ≤ u, so u ≥ 2): Every x ∈ B has r(x) ≥ ⌈ q+u−1
m−1 ⌉ ≥ 1 + ⌈ u−1 ⌉. Since
q
1 ≤ u − 1 < s, we have u−1 > s, so r(x) ≥ ⌈s⌉ + 1 =: r3 uniformly (with r3 ≤ q for q ≥ 4).
Write r3 = s + 1 + δ with δ := ⌈s⌉ − s ∈ [0, 1); then u ≤ ⌈s⌉ = r3 − 1 = s + δ holds for every
integer u with (u − 1)2 < q. Since fq (r3 ) > 0, the drop DM3 (q, u, r3 ) := (1 − 1q ) − q+u
q fq (r3 )
6
is minimized over u ≤ s + δ at u = s + δ. Clearing the positive denominator 2s (s6 − 1)
in DM3 (s2 , s + δ, s + 1 + δ) − s13 produces a cubic in δ whose δ 3 coefficient is identically
−(s6 − 1) < 0. Using δ 3 ≤ 1 (valid on δ ∈ [0, 1)) strictly lowers the numerator to a bivariate
polynomial in (a, δ) = (s − 4, δ) whose every coefficient is strictly positive for all real s ≥ 4
q−1
1
(q ≥ 16) and δ ∈ [0, 1) (thm1_case_M3_all_real_q_ge_16), proving DM3 > qs
> q(q+1)(s+1)
for all real q ≥ 16.

Finally, for the seven remaining prime powers q ∈ {4, 5, 7, 8, 9, 11, 13} below 16, exact integer arith√
metic in Lean 4 (thm1_small_prime_powers_4_to_13) verifies that Cases M1, M2 (r2 = ⌈ q⌉),
√
and M3 (r3 = min(q, ⌈ q⌉ + 1)) all exceed 6q1√q for every valid u (and verify_zero_float.py
cross-checks all 113 prime powers 3 ≤ q ≤ 500 plus large prime powers up to 320,003). Thus for
every q ≥ 16, Range 2 (8) is the unique bottleneck of Ranges 1–3, completing the non-asymptotic
proof of Theorem 1(a)–(c).

3

Proof of Theorem 2: Exact Local Optimality and L1 Stability

Proof of Theorem 2. Let C ∗ ⊂ Fnq be a codimension-d affine subspace (|C ∗ | = q n−d ), and write
D := C ∗ \ A (size δ|C ∗ |) and E := A \ C ∗ (size ϵ′ |C ∗ |), so ∆1 = δ + ϵ′ . For a uniformly random
d-flat F ∈ Aff q (n, d), set XD (F ) := |F ∩ D|, XE (F ) := |F ∩ E|, and let
p1 (n, d) :=

Pr

F ∈Aff q (n,d)


cq (d, 0)
−n
 = cq (d, 0) + Θd (q ) ∈ cq (d, 0), 1 .
−(n−j)
j=0 1 − q

|F ∩ C ∗ | = 1 = Qd−1


Partition Aff q (n, d) according to |F ∩ C ∗ | ∈ {0, 1, q, q 2 , . . . , q d }:
1. When |F ∩C ∗ | = 1 (probability p1 (n, d)): We have |F ∩A| = 1 if and only if XD (F )+XE (F ) = 0.
By the integer Bonferroni-2 indicator inequality (thm2_bonf2_indicator),
XD (F ) + XE (F )
1 − XD (F ) − XE (F ) +
2

!!

1|F ∩C ∗ |=1, |F ∩A|=1 ≤ 1|F ∩C ∗ |=1

.

By affine symmetry of Aff q (n, d) acting transitively on points of C ∗ (resp. Fnq \ C ∗ ), every
point x ∈ C ∗ lies in a d-flat F meeting C ∗ solely at x iff dir(F ) ⊕ dir(C ∗ ) = Fnq , and every
point e ∈ Fnq \ C ∗ lies in a d-flat F meeting C ∗ in 1 point iff dir(F ) ⊕ dir(C ∗ ) = Fnq , both
occurring with exact probability p1 (n, d). Hence
E 1|F ∩C ∗ |=1 XE (F ) = p1 (n, d) ϵ′ .

E 1|F ∩C ∗ |=1 XD (F ) = p1 (n, d) δ,


7


Moreover, since every pair of distinct points in Fnq is affinely independent, |D ∪ E| = ∆1 q n−d ,
d

d−n for all n ≥ d,
and qqn−1
−1 ≤ q

"

E 1|F ∩C ∗ |=1

XD (F ) + XE (F )
2

!#

|F ∩ (D ∪ E)|
2

"

!#

≤E

∆21
q d |D ∪ E|(|D ∪ E| − 1)
≤
.
q n (q n − 1)
2
2
!

=

2. When |F ∩ C ∗ | = 0: We have |F ∩ A| = 1 =⇒ XE (F ) ≥ 1, so 1|F ∩C ∗ |=0, |F ∩A|=1 ≤
1|F ∩C ∗ |=0 XE (F ). Every point e ∈ E satisfies PrF ∋e [|F ∩ C ∗ | = 0] ≤ 1 − PrF ∋e [|F ∩ C ∗ | =
1] = 1 − p1 (n, d), giving E[1|F ∩C ∗ |=0 XE (F )] ≤ (1 − p1 (n, d)) ϵ′ .
3. When |F ∩ C ∗ | ≥ q: We have |F ∩ A| = 1 =⇒ XD (F ) ≥ |F ∩ C ∗ | − 1 ≥ q − 1, so
1
1|F ∩C ∗ |≥q, |F ∩A|=1 ≤ q−1
1|F ∩C ∗ |≥q XD (F ). Since E[XD (F )] = δ and E[1|F ∩C ∗ |=1 XD (F )] =
1 (n,d)
p1 (n, d) δ, we have E[1|F ∩C ∗ |≥q XD (F )] = (1 − p1 (n, d)) δ, contributing at most 1−pq−1
δ.

Summing all three expectations yields
λ∗q (n, d, 1, A) ≤ p1 (n, d) − 2p1 (n, d) − 1 ϵ′ −


q p1 (n, d) − 1
∆2
δ + 1.
q−1
2

Since p1 (n, d) ∈ (cq (d, 0), 1], replacing p1 (n, d) by cq (d, 0) in the two negative linear coefficients
only relaxes the upper bound, while p1 (n, d) − cq (d, 0) = Od (q −n ) is uniform in A. For every q ≥ 3
(q−2)(1−c)
and every c ∈ (0, 1), qc−1
> 0 (thm2_removal_dominates_addition),
q−1 − (2c − 1) =
q−1
6
5601
2404
> 25
proving (3). Finally, c3 (d, 0) > c3 (∞, 0) > 10000 gives radius 2(2c3 (d, 0) − 1) > 10000
2(q−3)
q−2
(thm2_q3_stability_radius), while cq (d, 0) > q−1
for all q ≥ 4 gives radius > q−1 ≥ 23
(thm2_q_ge_4_stability_radius).

4

Proof of Theorem 3: Self-Contained Full-Line Fourier Rigidity

We first prove the elementary 4-line additive-subgroup lemma powering Theorem 3.
Lemma 2 (4-Line Elementary Freiman-4/3 Subgroup Lemma). Let G be a finite abelian group
and let Γ ⊆ G satisfy 0 ∈ Γ = −Γ and |Γ + Γ| < 34 |Γ|. Then H := Γ + Γ is a subgroup of G.
Proof. For every a ∈ Γ, both Γ and a + Γ lie inside Γ + Γ (since 0 ∈ Γ), so
2
|Γ ∩ (a + Γ)| = 2|Γ| − |Γ ∪ (a + Γ)| ≥ 2|Γ| − |Γ + Γ| > |Γ|.
3
Now fix any u = a1 + a2 ∈ Γ + Γ (a1 , a2 ∈ Γ). Inside a1 + Γ (of size |Γ|), both Γ ∩ (a1 + Γ) and
(a1 + Γ) ∩ (a1 + a2 + Γ) = a1 + (Γ ∩ (a2 + Γ)) have size > 23 |Γ|, so their intersection has size > 13 |Γ|,
giving |Γ ∩ (u + Γ)| > 13 |Γ|. Finally, for any c ∈ Γ, the two subsets Γ ∩ (u + Γ) (size > 13 |Γ|)
and Γ ∩ (−c + Γ) (size > 32 |Γ|) of Γ must intersect (thm3_freiman_4_3_intersection_sizes):
picking g = u + g1 = −c + g2 (g1 , g2 ∈ Γ) gives u + c = g2 − g1 ∈ Γ − Γ = Γ + Γ. Thus
(Γ + Γ) + Γ = Γ + Γ, so H = Γ + Γ is closed under addition (and negation, as Γ = −Γ), hence is a
subgroup of G.
TrF /F (⟨ξ,x⟩)

q p
n
cn ∼
Proof of Theorem 3. Identify F
,
q = Fq via the additive trace characters χξ (x) := ζp
P
2
b
with Fourier normalization f (ξ) := Ex∈Fnq [f (x)χξ (x)], so 1c
|1c
A (0) = α and
A (ξ)| = α. Fix
ξ∈Fn
q
any scalar c ∈ Fq \ {0, 1} (existing since q ≥ 3). Every ordered pair (x, y) ∈ (Fnq )2 with x ̸= y

8


determines a unique affine line L(x, y) ∈ Aff q (n, 1), and L(x, y) ⊂ A =⇒ x, y, (1 − c)x + cy ∈ A.
Hence
(1−η0 )α2 ≤ µline (A)−q −n ≤ Ex,y 1A (x) 1A (y) 1A ((1−c)x+cy) =


X

c
c
1c
A ((1−c)ξ) 1A (cξ) 1A (ξ).

ξ∈Fn
q

(9)

Step 1 (Lower bound on |Γ|). By triple Hölder’s inequality applied to (9),
(1 − η0 )α2 ≤

X

3
|1c
A (ξ)| ≤ α

ξ∈Fn
q

whence

P

2
|1c
A (ξ)| + (1 − τ )α

X

X

2
2
|1c
A (ξ)| = α − τ α

ξ ∈Γ
/

ξ∈Γ

X

2
|1c
A (ξ)| ,

ξ ∈Γ
/

P
η0
η0
2
2
c
c
c
ξ ∈Γ
/ |1A (ξ)| ≤ τ α and
ξ∈Γ |1A (ξ)| ≥ (1 − τ )α. Since |1A (ξ)| ≤ α for all ξ,

|Γ| ≥

1 − η0 /τ
.
α

(10)

Step 2 (Additive subgroup H = Γ + Γ via Lemma 2). Clearly 0 ∈ Γ = −Γ (since 1A is
n
c
c
real-valued, |1c
A (−ξ)| = |1A (ξ)|). For any ξ ∈ Fq , write ϵ(ξ) := 1 − |1A (ξ)|/α ∈ [0, 1] and
1 P
iθ
1
−iθ
c
c
ξ
ξ
pick e ∈ S so that 1A (ξ) = e
|1A (ξ)|. Direct expansion gives |A| x∈A |χξ (x) − eiθξ |2 =
iθξ minimizes ∥χ − z∥
1
2 − 2 Re eiθξ 1c
A (ξ)/α = 2ϵ(ξ), and moreover z = e
ξ
L2 (A) over all z ∈ S .
Applying the L2 (A) triangle inequality to χξ1 +ξ2 − ei(θξ1 +θξ2 ) = χξ1 (χξ2 − eiθξ2 ) + eiθξ2 (χξ1 − eiθξ1 )
p
p
p
p
therefore yields 2ϵ(ξ1 + ξ2 ) ≤ ∥χξ1 +ξ2 −ei(θξ1 +θξ2 ) ∥L2 (A) ≤ 2ϵ(ξ1 )+ 2ϵ(ξ2 ), i.e. ϵ(ξ1 + ξ2 ) ≤
p
p
ϵ(ξ1 ) + ϵ(ξ2 ). Hence every ξ ∈ Γ + Γ satisfies ϵ(ξ) ≤ 4τ , i.e. |1c
A (ξ)| ≥ (1 − 4τ )α. By Parseval’s
identity,
1
|Γ + Γ| ≤
.
(11)
(1 − 4τ )2 α


Combining (10), (11), and the first hypothesis of (4) gives |Γ + Γ| < 43 |Γ|, so H := Γ + Γ is an
additive subgroup of Fnq by Lemma 2.
Step 3 (Fq -linearity via Lagrange’s theorem). For any c ∈ Fq \{0, 1}, applying Cauchy–Schwarz
to (9) with weight |1c
A (cξ)| yields
(1 − η0 )α2 ≤

sX

2
c
|1c
A (cξ)| |1A ((1 − c)ξ)| ·

sX

ξ

ξ

s

≤ α α2 − τ α

2
2
|1c
A (ξ)| ≤ α −

X
ξ ∈c
/ −1 Γ

using

√

2
c
|1c
A (cξ)| |1A (ξ)|

τα X c
|1A (ξ)|2 ,
2
−1
ξ ∈c
/

1 − x ≤ 1 − x/2 (thm3_sqrt_one_minus_x_le). Thus
|Γ \ c−1 Γ| ≤

Γ

2η0
2
c
ξ ∈c
/ −1 Γ |1A (ξ)| ≤ τ α, so

P

2η0
.
τ (1 − τ )2 α

By (10), (11), and the second hypothesis of (4), the additive subgroup H ∩ c−1 H satisfies
−1

|H ∩ c

−1

H| ≥ |Γ ∩ c

η0
2η0
Γ| ≥ 1 −
−
τ
τ (1 − τ )2


1
1
> |H|.
α
2

By Lagrange’s theorem, H ∩ c−1 H = H, so cH = H for every c ∈ F×
q . Therefore H is an Fq -linear
1
n
r
subspace of Fq , hence |H| = q for an integer r ≥ 0, and (10)–(11) give 1 − ητ0 ≤ q r α ≤ (1−4τ
.
)2
Step 4 (L1 proximity to a coset C ∗ of W := H ⊥ ). For each coset C ∈ Fnq /W , let f (C) :=
P
|A ∩ C|/|W | ∈ [0, 1], so C f (C) = q r α =: S. By Parseval’s identity on Fnq /W ,
X
X
1 X
η0
η0
2
2
f (C)2 =
|1c
|1c
α= 1−
A (ξ)| ≥
A (ξ)| ≥ 1 −
r
q C
τ
τ
ξ∈H
ξ∈Γ


9


S
.
qr


Choosing a coset C ∗ maximizing f (C) gives f (C ∗ ) · S ≥
1 − ητ0 . Therefore

P

η0
2
∗
C f (C) ≥ (1 − τ )S, hence f (C ) ≥


|A△C ∗ |
1
2η0
= 1 − f (C ∗ ) + S − f (C ∗ ) = S + 1 − 2f (C ∗ ) ≤
−1+
,
∗
2
|C |
(1 − 4τ )
τ

proving (5).
Step 5 (Specialization to λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n )). Exact rational arithmetic (thm3_
1
5299
1
), giving ∆1 ≤ 13005
params_freiman_q4 for q ≥ 4, (τ, η0 ) = ( 55
, 450
< 23 ; and thm3_params_
3609
1
1
6
freiman_all_q3 for q ≥ 3, (τ, η0 ) = ( 90
, 1800
), giving ∆1 ≤ 18490
< 25
) verifies (4) and places
∆1 strictly inside the Theorem 2 stability radius 2(2cq (d, 0) − 1). Three cases arise for r:
• If r = d, Theorem 2 immediately yields λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n ).
1
5
5601
• If r ≥ d + 1, then λ = q d+1 α ≤ (1−4τ
< 45 , so λ∗q (n, d, 1, A) ≤ E[|F ∩ A|] = λq < 4q
< 10000
<
)2
cq (d, 0) (thm3_wrong_codimension_eliminated).
19
• If r ≤ d − 1, then λ = q d+1 α ≥ (1 − ητ0 )q 2 (with 1 − ητ0 = 79
90 for q ≥ 4 and 20 for q = 3). If
2
q ≥ 5, λ ≥ 79
90 q > 4q; applying Chebyshev’s inequality to Y = |H ∩ A| at threshold 2q gives
λ
M
1
1
1
1
Pr[Y ≤ 2q] ≤ (λ−2q)
2 ≤ q (where each flat has good density ≤ M −1 (1 − q ) ≤ 1 − q + q(q+1) for
1
all d ≥ 1), while Y > 2q satisfies JPq (Y ) ≤ JPq (2q) = 2(q−1)
3q−2 . Averaging drops below 1− q by at
2

(q−2)
1
least (q−1)
− q2 (q+1)
> q12 for all q ≥ 5, d ≥ 1 (thm3_wrong_codimension_eliminated),
q 2 (3q−2)
giving λ∗q (n, d, 1, A) < cq (d, 0) + Od (q −n ). If q ∈ {3, 4} and r ≤ d − 1, consider the transverse
Q
intersection event T := {|F ∩ C ∗ | = q d−r }, which has exact probability Pr[T ] ≥ di=d−r+1 (1 −
q −i ) ≥ 1 − 1q for every finite n ≥ d. Conditioned on T , every point of C ∗ lies in the
∗

d−r ≤ η0 q d−r . Since
same number of transverse d-flats, so E[|F ∩ (C ∗ \ A)| | T ] = |C|C\A|
∗| q
τ
d−r , Markov’s inequality
|F ∩ A| = 1 on T requires |F ∩ (C ∗ \ A)| ≥ q d−r − 1 ≥ q−1
q q
q η0
q η0
η0
1
1
1
∗
yields Pr[|F ∩ A| = 1 | T ] ≤ q−1
τ , hence λq (n, d, 1, A) ≤ q + (1 − q ) q−1 τ = q + τ : for
η0
1
11
67
1
1
q = 4 ( ητ0 = 11
90 ) this is 4 + 90 = 180 < 2 < c4 (d, 0), and for q = 3 ( τ = 20 ) this is
1
23
1
1
3 + 20 = 60 < 2 < c3 (d, 0) (thm3_wrong_codimension_eliminated).

This completes the proof of Theorem 3.

5

Proof of Theorem 4: Exact Determination for q ≥ 320,000, d ≥ 2

We first prove the universal projective Paley–Zygmund upper bound on the probability that a
random (d + 1)-flat intersects A in a single affine line.
Lemma 3 (Projective Paley–Zygmund Single-Line Bound). Let q ≥ 3, n > d + 1 ≥ 3, and
A ⊆ Fnq of density α := |A|/q n with λ := M α (M := q d+1 ) and full-line density µline (A) :=
PrL∈Aff q (n,1) [L ⊂ A] = (1 − η)α2 . Then the single-line (d + 1)-flat probability pline (A) :=
PrH∈Aff q (n,d+1) [H ∩ A ∈ Aff q (n, 1)] satisfies
pline (A) ≤ (1 − η)

M −1
λ2
·
+ Od (q −n ).
M
q(q − 1) + (1 − q −d )λ

(12)

Proof. Every (d + 1)-flat H whose intersection H ∩ A is a single affine line L corresponds uniquely
to a pair (L, H) with L ∈ L(A) (the set of full affine lines contained in A) and H ⊃ L avoiding
A \ L. Double counting gives
|L(A)| n−1
d q


pline (A) =


|Aff q (n, d + 1)|

h

i

EL∈L(A) Pr H ∩ (A \ L) = ∅ .


H⊃L

10


n (q n −1)
[n−1
d ]q
M −1
, the prefactor equals
Using |Aff q (n, 1)| = q q(q−1)
and |Aff q (n,d+1)|
= qn−d−1
(q n −1)

µline (A) q n (q n − 1)
M −1
M −1
λ2
· n−d−1 n
= (1 − η)
·
.
q(q − 1)
q
(q − 1)
M
q(q − 1)
Now fix any L ∈ L(A), and quotient Fnq by dir(L) via π : Fnq → Fn−1
sending L to 0. Uniformly
q
random (d + 1)-flats H ⊃ L correspond bijectively to uniformly random (d − 1)-dimensional
projective subspaces P ∈ Grq (n−1, d) in PG(n−2, q). Let SL ⊂ PG(n−2, q) be the set of projective
points whose preimage affine 2-plane Q ⊃ L meets A \ L. Then H ∩ (A \ L) = ∅ ⇐⇒ P ∩ SL = ∅.
|A|−q
Since the 2-planes Q ⊃ L partition Fnq \L into blocks of size q 2 −q = q(q−1), we have |SL | ≥ q(q−1)
,
−n
so the density δL := |SL |/|PG(n − 2, q)| satisfies δL ≥ α − O(q ).
Let Z := |P ∩ SL |. Every point of PG(n − 2, q) lies in the same fraction of P ∈ Grq (n − 1, d),
and every unordered pair of distinct points is linearly independent, giving
E[Z] = θd−1 δL =: µL ≥
"

E

Z
2

!#

1 − q −d
λ − Od (q −n ),
q(q − 1)

µ2
θd−1
|SL |(|SL | − 1)
≤ L.
|PG(n − 2, q)|(|PG(n − 2, q)| − 1)
2
2
!

=

Hence E[Z 2 ] = E[Z] + 2E[ Z2 ] ≤ µL + µ2L , so Paley–Zygmund [9] gives


Pr[Z = 0] = 1 − Pr[Z ≥ 1] ≤ 1 −

q(q − 1)
1
µ2L
≤
+ Od (q −n ).
=
2
1 + µL
q(q − 1) + (1 − q −d )λ
µL + µL

2
Since every full line contains q ≥ 3 distinct points, µline (A) ≤ |A|(|A|−1)
q n (q n −1) < α (hence 1 − η < 1).
Multiplying by the prefactor (with Od (q −n ) allowing dependence on fixed q, d) proves (12).

Proof of Theorem 4. Fix any prime power q ≥ 320,000, any finite dimension d ≥ 2, and any
subset A ⊆ Fnq (with n sufficiently large) of density α, setting λ := M α (M = q d+1 ≥ q 3 ). Set
√
1
1
1
η0 := 450
, τ := 55
, and β := 12000
, and write s := q > 565.
1
1
Case 1 (µline (A) ≥ (1 − η0 )α2 + q −n ). By Theorem 3 (with (τ, η0 ) = ( 55
, 450
)), λ∗q (n, d, 1, A) ≤
cq (d, 0) + Od (q −n ), with strict quantitative stability (3).
Case 2 (µline (A) < (1−η0 )α2 +q −n ). Sample a uniformly random (d+1)-flat H ∈ Aff q (n, d+1)
and set Y := |H ∩ A|. Every single-line flat H has good d-flat density MM−1 (1 − 1q ) ≤ 1 − 1q + q13
q−1
1
(as d ≥ 2 implies q(qd+1
≤ q(qq−1
3 −1) < q 3 ), whereas by Theorem 1(c) (since q ≥ 320,000 > 256),
−1)
9
every non-line (d + 1)-flat H has good d-flat density at most 1 − 1q − 10qs
. Averaging over H yields

λ∗q (n, d, 1, A) ≤ 1 −


1
1
9
+ 3 − 1 − pline (A) ·
.
q q
10qs

(13)

By (1) (thm4_cq_lower_bound_identity), cq (d, 0) > 1 − 1q − q12 , so it suffices to show (1 −
9
pline (A)) 10qs
> q12 + q13 (up to Od (q −n )).
• Subcase 2a (λ ≤ (1 + β)q): Substituting µline (A) = (1 − η)α2 < (1 − η0 )α2 + q −n directly
into (1 − η)λ2 = M 2 µline (A) < (1 − η0 )λ2 + M 2 q −n in Lemma 3 (without dividing by
α2 , so the +M 2 q −n term is uniformly Od (q −n ) for all α ≥ 0 at fixed q, d), and using that
λ2
−2 )(1+β)q = q 2 +βq− 1+β > q 2
λ 7→ q(q−1)+(1−q
−d )λ is increasing on [0, ∞) with q(q−1)+(1−q
q
(as βq 2 > 8 × 106 > 2), gives
1 − pline (A) ≥ 1 − (1 − η0 )(1 + β)2 − Od (q −n ) >

1
− Od (q −n )
487

(thm4_subcase2a_pbad_lb). Since s > 565, polymorphic reflection over ordered commutative
1
9
rings confirms 487
· 10qs
> q12 + q13 (thm4_subcase2a_beats_cq).
11


• Subcase 2b (λ > (1 + β)q): Set Z+ := max(0, Y − q) ≥ 0. Since E[Y ] = λ > (1 + β)q and
Var(Y ) ≤ λ holds exactly for all n > d + 1 [7, Lemma 1(i)], we have E[Z+ ] ≥ E[Y − q] = λ − q
2 ] ≤ E[(Y − q)2 ] = (λ − q)2 + Var(Y ) ≤ (λ − q)2 + λ. By Paley–Zygmund on Z ,
and E[Z+
+
1 − pline (A) ≥ Pr[Y > q] = Pr[Z+ > 0] ≥

(λ − q)2
β2q
≥ 2
,
2
(λ − q) + λ
β q+1+β

2

1
t
because t 7→ t2 +q+t
is strictly increasing for t = λ − q > 0. Since s > 565 and β = 12000
,
2

β q
9
Lean 4 verifies β 2 q+1+β
· 10qs
> q12 + q13 for all real s ≥ 565 (thm4_subcase2b_pz_beats_cq).

In both subcases of Case 2, lim supn→∞ λ∗q (n, d, 1, A) < cq (d, 0) strictly (by an explicit q-dependent
gap). Combining Case 1 and Case 2 with the subspace lower bound λ∗q (d, 1) ≥ cq (d, 0) proves
λ∗q (d, 1) = cq (d, 0) and forces any near-extremizing sequence An into Case 1, where (3) yields
minC ∗ |An △C ∗ |/|C ∗ | → 0.

6

Proof of Theorem 5: Optimal Θ(q −2 ) Bound and 14 Certified
Breaks

Proof of Theorem 5(a). Fix any prime power q ≥ 3.
1
1
1
• If 3 ≤ q ≤ 40, then [7, Theorem 4] gives lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 200q
3 ≤ 1 − q − 8000q 2 .
√
1
1
1
• If q ≥ 41 (so s := q > 6), set η0 := 450
, τ := 55
, and β := 1000
. By Theorem 1(b) (valid
3
for all q ≥ 25, d ≥ 2), every non-line (d + 1)-flat drops below 1 − 1q by at least 4qs
. For any
n
A ⊆ Fq :

– if µline (A) ≥ (1 − η0 )α2 + q −n , Theorem 3 gives λ∗q (n, d, 1, A) ≤ cq (d, 0) + Od (q −n ) →
1
cq (∞, 0) < 1 − 1q − q12 + q13 < 1 − 1q − 8000q
2;
– if µline (A) < (1 − η0 )α2 + q −n and λ ≤ (1 + β)q, substituting (1 − η)λ2 < (1 − η0 )λ2 + M 2 q −n
1
into Lemma 3 and letting n → ∞ then d → ∞ yields 1−pline (A) ≥ 1−(1−η0 )(1+β)2 > 4500
,
1
3
1
giving drop > 4500 · 4qs > 8000q2 (thm5_universal_theta_q2_crossover);
– if µline (A) < (1 − η0 )α2 + q −n and λ > (1 + β)q, one-sided Paley–Zygmund on (Y − q)+ gives
β2q
3
1
drop ≥ β 2 q+1+β
· 4qs
> 8000q
2 for all s ≥ 6 (thm5_universal_theta_q2_crossover).
Proof of Theorem 5(b). For each prime power q ∈ {4, 5, 7, 8, 9, 11, 13} and each mode (uniform
all d ≥ 2 or asymptotic d → ∞), let c̄nl
q,dmin (k) denote the exact monotone rational upper bound
on cq;d,1 (k) obtained by combining Lemma 1(i)–(iii) (maximized over m ∈ {2, . . . , min(k, q)})
with the q-ary Jensen–Parseval cap [7, Theorem 2(c)]. Notice that every ingredient of c̄nl
q,2 (k) is
provably monotone in d ≥ 2 (thm1_theta_ratio_monotone, thm1_M_prefactor_monotone), so
c̄nl
q,2 (k) upper-bounds cq;d,1 (k) simultaneously for every finite dimension d ≥ 2.
For each of the 14 regimes in Table 1, verify_zero_float.py
specifies an explicit rational

cubic polynomial P (k) = y0 + y1 k + y2 k2 + y3 k3 (y3 > 0, y2 < 0), cutoff Λ, and Chebyshev
threshold Kch < Λ, verifying in exact integer/Fraction arithmetic: (1) P (k) ≥ c̄nl (k) for all
0 ≤ k ≤ Kc , with P (Kc ) ≥ 1, ∆P (Kc ) > 0, ∆2 P (Kc ) > 0, ∆3 P = y3 > 0 (hence P (k) > 1
for all k ≥ Kc ); (2) T − Q(λ) > 0 across all λ ∈ [0, Λ] via exact rational Sturm root-isolation,
independently re-certified by adaptive Bernstein-basis subdivision in verify_independent.py
(109 total leaves); and (3) Chebyshev’s Regime 2 bound UB2 ≤ T . All 14 certified values strictly
break 1−1/q, and all 5 overlapping asymptotic values strictly beat [7] (Lean 4: thm5_uniform_d2_
certs_break_ceiling, thm5_asymp_certs_break_ceiling, thm5_asymp_certs_beat_prior).

12


Table 1: Exact rational Sturm-certified (and independently 109-leaf Bernstein-certified) cubicmoment upper bounds of Theorem 5(b) breaking the 1 − 1/q coprime barrier across q ∈
{4, 5, 7, 8, 9, 11, 13}. Upper bounds (Decimal UB, Cheb. UB2 ) are exact or rounded strictly
upward to 6 places; guaranteed lower-bound Break Margins (1 − 1/q) − T are exact or rounded
strictly downward to 6 places.
Regime
q = 4, all d ≥ 2
q = 4, d → ∞
q = 5, all d ≥ 2
q = 5, d → ∞
q = 7, all d ≥ 2
q = 7, d → ∞
q = 8, all d ≥ 2
q = 8, d → ∞
q = 9, all d ≥ 2
q = 9, d → ∞
q = 11, all d ≥ 2
q = 11, d → ∞
q = 13, all d ≥ 2
q = 13, d → ∞

Ceiling 1−1/q

Exact T

3/4
3/4
4/5
4/5
6/7
6/7
7/8
7/8
8/9
8/9
10/11
10/11
12/13
12/13

74699/100000
73247/100000
79773/100000
4937/6250
85629/100000
42677/50000
43723/50000
43631/50000
44427/50000
3549/4000
22723/25000
45411/50000
92299/100000
2883/3125

Decimal UB Break Margin (Λ, Kch ) Cheb. UB2
0.746990
0.732470
0.797730
0.789920
0.856290
0.853540
0.874460
0.872620
0.888540
0.887250
0.908920
0.908220
0.922990
0.922560

0.003010
0.017530
0.002270
0.010080
0.000852
0.003602
0.000540
0.002380
0.000348
0.001638
0.000170
0.000870
0.000086
0.000516

(12, 7)
(12, 7)
(15, 9)
(15, 9)
(21, 14)
(21, 14)
(24, 16)
(24, 16)
(27, 18)
(27, 18)
(33, 22)
(33, 22)
(39, 26)
(39, 26)

0.677715
0.672000
0.694996
0.692308
0.702373
0.701299
0.700643
0.700000
0.698820
0.698413
0.695374
0.695188
0.692405
0.692308

7

Formal Verification, Computational Audits, and Open Problems

7.1

Lean 4.31.0 and Dual Zero-Float Verification Scope

• Constructive Lean 4.31.0 (Lean4/FiniteFieldAffineStatsExact/MainTheorems.lean): 41
audited theorems (AuditAxioms.lean: zero sorry, zero warnings, zero Mathlib dependencies,
zero Classical.choice; 32 theorems depend only on core propext and Quot.sound, and
9 purely decidable theorems use zero axioms) formalize the complete algebraic, non-line
cliff (Ranges 1–3 including Cases M1–M3 for all real q ≥ 16 and exact decidable verification for q ∈ {3, 4, 5, 7, 8, 9, 11, 13}), monotonicity, Bonferroni-indicator, Freiman-4/3, Paley–
Zygmund, and threshold core across Theorems 1–5. In particular, Section 0B defines a
self-contained OrderedCommRing typeclass and proves the bivariate polynomial reflection theorems (norm_evalR, bexpr_nonneg_of_normR) over arbitrary ordered commutative rings (in
√
particular R), so every square-root inequality involving s = q holds formally for all real
s ≥ s0 (both square and non-square prime powers q). The file also formalizes exact Baer
factorization (thm1_jp_at_sqrt_q_plus_1_identity), both Freiman-4/3 parameter sets,
wrong-codimension elimination for all q ≥ 3, d ≥ 1, the exact large-q threshold q0 = 320,000
1
(thm4_subcase2a_beats_cq, thm4_subcase2b_pz_beats_cq), the universal 8000q
2 crossover
(thm5_universal_theta_q2_crossover), and all 14 Theorem 5(b) ceiling-break and priorimprovement checks. Standard finite-geometry, trace-character Fourier, Lagrange subgroup,
and affine-flat averaging steps are proved in prose in Sections 2–6.
• Dual AST-audited zero-float Python verifiers: verify_zero_float.py (6/6 checks PASS) and
verify_independent.py (4/4 checks PASS) use strictly Python standard-library exact integer
and Fraction arithmetic, self-auditing their ASTs for zero floating-point literals or calls. They
exhaustively verify Theorem 1 across all 113 prime powers q ∈ [3, 500] plus large prime powers
up to 320,003 (confirming exact Baer dominance for every q ≥ 16), exhaustively audit all 65,536
subsets of F24 (20 exact lines at 16/20, all 65,516 non-line subsets ≤ 13/20, d → ∞ lift ≤ 39/64,
d = 2 lift ≤ 13/21, Baer k = 6 max 12/20), check Theorem 2 on all single-point perturbations
of a hyperplane in F33 , verify Lemma 2 directly on F33 , verify Theorems 4 and 5(a), and certify
all 14 Table 1 bounds independently via exact Sturm sequences and 109-leaf adaptive Bernstein
13


subdivision.

7.2

Open Problems

1. Lowering the exact threshold q0 down to q = 3: Theorem 4 proves λ∗q (d, 1) = cq (d, 0) for all
q ≥ 320,000 and all d ≥ 2, while Theorem 2 proves local optimality for every q ≥ 3. Does
λ∗q (d, 1) = cq (d, 0) hold for all prime powers q ≥ 3 and all d ≥ 2 (including q = 3)? Replacing
Lemma 2 by sharp Kneser/Freiman-3/2 bounds and optimizing the (d + 1)-flat line-counting
step should lower q0 substantially, though closing small q ∈ {3, 4, 5} likely requires a global
stability theorem beyond µline .
2. Exact statistics for general coprime weights s ≥ 2 (q ∤ s): For s = 2 and large q, a union of
two parallel codimension-d affine subspaces achieves cq (d, 0). Does an analogue of Theorem 1
(characterizing 2-cylinder rigidity) yield λ∗q (d, s) = cq (d, 0) for every fixed s ≥ 2 and q ≥ q0 (s)?
n−1

3. Exact line statistics for q ≥ 4 (d = 1): Our companion work [6] resolved λ∗3 (n, 1, 1) = 2·3
3n −1 →
2/3 for q = 3, whereas Theorem 4 requires d ≥ 2 because for d = 1 the subspace lower
bound cq (1, 0) = 1 − 1/q already equals the coprime ceiling. Can Theorem 4’s Fourier-rigidity
framework determine λ∗q (n, 1, s) exactly for finite n ≥ 3 and q ≥ 4?

References
[1] N. Alon, M. Axenovich, and J. Goldwasser, Hypercube statistics, arXiv:2410.20498 (2024).
[2] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.
[3] T.-W. Chao, Z. Xu, and D. Zakharov, Asymptotically sharp bounds for affine subspace
statistics in Fn2 , arXiv:2607.25920 (2026).
[4] L. Eriksson, Breaking the 1/2 parity barrier for odd-weight affine subspace statistics in Fn2 ,
AIRR.SCIENCE, ARR-2026-0EY32WXTVW8NN8NZ (2026).
[5] L. Eriksson, Quadratic-order sharp bounds for even-weight affine subspace statistics in Fn2 via
a multi-scale Bonferroni–Fourier hierarchy, AIRR.SCIENCE, ARR-2026-6EXR6BCV149TARQD
(2026).
[6] L. Eriksson, Affine subspace statistics over general finite fields Fnq : Dual Bose–Burton
obstructions, quadratic-order q-adic bounds, exact ternary line statistics, and refutation of
the Poisson 1/e law, AIRR.SCIENCE, ARR-2026-65ZC55MT378338BH (2026).
[7] L. Eriksson, Breaking the 1−1/q coprime barrier for affine subspace statistics over finite fields
Fnq : Cylinder rigidity, dual projective-pair obstructions, and universal polynomial-moment
bounds, AIRR.SCIENCE, ARR-2026-681SBF3WQX9MTSW6 (2026).
[8] G. A. Freiman, Foundations of a Structural Theory of Set Addition, Translations of Mathematical Monographs 37, Amer. Math. Soc., Providence, RI (1973).
[9] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.
[10] T. Tao and V. H. Vu, Additive Combinatorics, Cambridge Studies in Advanced Mathematics
105, Cambridge Univ. Press (2006).
[11] Z. Xu, Affine subspace statistics in the hypercube, arXiv:2604.04198 (2026).

14

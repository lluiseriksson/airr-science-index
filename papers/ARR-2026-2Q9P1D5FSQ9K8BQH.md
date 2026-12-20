# Sharp Higher-Order Katkova-Vishnyakova Criteria for Total Positivity via Gauge-Renormalized Octahedron Recurrences

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2Q9P1D5FSQ9K8BQH/](https://airr.science/papers/ARR-2026-2Q9P1D5FSQ9K8BQH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2Q9P1D5FSQ9K8BQH/ARR-2026-2Q9P1D5FSQ9K8BQH-v1.pdf](https://airr.science/papers/ARR-2026-2Q9P1D5FSQ9K8BQH/ARR-2026-2Q9P1D5FSQ9K8BQH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2Q9P1D5FSQ9K8BQH` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem87
- **AIRR-RATING-1.4 Screening:** 7.28/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262q9p1d5fsq9k8bqh.v1](https://n2t.net/ark:/77985/a1arr20262q9p1d5fsq9k8bqh.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Higher-Order Katkova-Vishnyakova Criteria for Total Positivity via Gauge-Renormalized Octahedron Recurrences. AIRR.SCIENCE, ARR-2026-2Q9P1D5FSQ9K8BQH (v1). https://airr.science/papers/ARR-2026-2Q9P1D5FSQ9K8BQH/

```bibtex
@article{arr_2026_2q9p1d5fsq9k8bqh,
  author  = {Lluis Eriksson},
  title   = {{Sharp Higher-Order Katkova-Vishnyakova Criteria for Total Positivity via Gauge-Renormalized Octahedron Recurrences}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2Q9P1D5FSQ9K8BQH (v1)},
  url     = {https://airr.science/papers/ARR-2026-2Q9P1D5FSQ9K8BQH/},
}
```

## Abstract

A classical theorem of Katkova and Vishnyakova (2006), sharpening results of Hutchinson (1923), Craven and Csordas (1998), and Dimitrov and Pe\~na (2005), shows that a strictly entrywise positive (_1) matrix A ^p q is totally nonnegative of order s (_s, 2 s (p,q)) whenever every contiguous 2 2 cross-ratio a_i,ja_i+1,j+1/(a_i,j+1a_i+1,j) is at least 4 ^2(/(s+1)), and strictly totally positive of order s (_s) under strict inequality (or non-strict inequality with constant 4 for all orders), with sharp thresholds. Extending this local-to-global principle to higher orders, namely finding a quantitative sufficient condition involving minors of order at most k forcing a strictly _k-1 matrix to be strictly and determining the smallest threshold constant, was posed as Problem~1.65 on the AIM Problem List on Total Positivity by Charles R.~Johnson and Steven Karp. We provide a sharp affirmative resolution of Problem~1.65 across all orders 2 k s (p,q) within the natural two-parameter family of two-level contiguous-minor cross-ratio criteria, establishing both a sharp impossibility theorem and a sharp universal sufficiency theorem. For a strictly _k-1 matrix A, let M^(r)_i,j = A_[i,i+r-1],[j,j+r-1] denote its contiguous r r minors and let R^(r)_i,j = M^(r)_i,j M^(r)_i+1,j+1 / (M^(r)_i,j+1 M^(r)_i+1,j) denote its contiguous r-minor cross-ratios (with M^(0)_i,j = R^(0)_i,j = 1). Consider the two-level weighted excess criterion \[ R^(k-1)_i,j - 1 \; \; \, (R^(k-2)_i,j)^ (R^(k-2)_i+1,j+1)^ (1 i p-k+1,\; 1 j q-k+1) \] and its multiplicative counterpart R^(k-1)_i,j (R^(k-2)_i,j)^ (R^(k-2)_i+1,j+1)^, both expressible purely in terms of contiguous minors of orders k-2, k-1, and k. We prove that for every 3 k < s (p,q), a finite sufficient constant or exists if and only if (,) lies in the closed cone C = \(,) ^2: 0,\; 0,\; + 1\. In particular, every unweighted single-level cri

## Full Text

AIRR.SCIENCE · ARR-2026-2Q9P1D5FSQ9K8BQH v1 [Mathematics] 19 Dec 2026

SHARP HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR
TOTAL POSITIVITY VIA GAUGE-RENORMALIZED OCTAHEDRON
RECURRENCES
LLUIS ERIKSSON
Abstract. A classical theorem of Katkova and Vishnyakova (2006), sharpening results of Hutchinson (1923), Craven and Csordas (1998), and Dimitrov and Peña (2005), shows that a strictly entrywise positive (TP1 ) matrix A ∈ Rp×q is totally nonnegative of order s (TNs , 2 ≤ s ≤ min(p, q))
whenever every contiguous 2 × 2 cross-ratio ai,j ai+1,j+1 /(ai,j+1 ai+1,j ) is at least 4 cos2 (π/(s + 1)),
and strictly totally positive of order s (TPs ) under strict inequality (or non-strict inequality with
constant 4 for all orders), with sharp thresholds. Extending this local-to-global principle to higher
orders, namely finding a quantitative sufficient condition involving minors of order at most k forcing
a strictly TPk−1 matrix to be strictly TP and determining the smallest threshold constant, was
posed as Problem 1.65 on the AIM Problem List on Total Positivity by Charles R. Johnson and
Steven Karp.
We provide a sharp affirmative resolution of Problem 1.65 across all orders 2 ≤ k ≤ s ≤
min(p, q) within the natural two-parameter family of two-level contiguous-minor cross-ratio criteria,
establishing both a sharp impossibility theorem and a sharp universal sufficiency theorem. For a
(r)
strictly TPk−1 matrix A, let Mi,j = det A[i,i+r−1],[j,j+r−1] denote its contiguous r × r minors and
(r)

(r)

(r)

(r)

(0)

(r)

let Ri,j = Mi,j Mi+1,j+1 /(Mi,j+1 Mi+1,j ) denote its contiguous r-minor cross-ratios (with Mi,j =
(0)
Ri,j = 1). Consider the two-level weighted excess criterion
(k−1)

Ri,j

(k−2) α

− 1 ≥ µ Ri,j

(k−2)

Ri+1,j+1

β

(1 ≤ i ≤ p − k + 1, 1 ≤ j ≤ q − k + 1)

(k−2)
(k−2)
(k−1)
≥ λ(Ri,j )α (Ri+1,j+1 )β , both expressible purely in terms
and its multiplicative counterpart Ri,j

of contiguous minors of orders k − 2, k − 1, and k. We prove that for every 3 ≤ k < s ≤ min(p, q), a
finite sufficient constant µ or λ exists if and only if (α, β) lies in the closed cone C = {(α, β) ∈ R2 :
α ≥ 0, β ≥ 0, α+β ≥ 1}. In particular, every unweighted single-level criterion (α = β = 0) fails for
every k ≥ 3 and every threshold Λ > 0: indeed, there exist strictly TPk matrices whose (k − 1)-th
Dodgson condensed matrix M (k−1) (A) is itself strictly TP with all 2 × 2 cross-ratios exceeding Λ,
yet det A[1,k+1],[1,k+1] < 0. Conversely, for every (α, β) ∈ C and every 2 ≤ k < s ≤ min(p, q), the
exact sharp threshold is independent of (α, β) and equals


π
π
µ∗ (s, k) = 4 cos2
− 1,
λ∗ (s, k) = 4 cos2
,
s−k+3
s−k+3
yielding strict TPs already under non-strict inequality for all s ≥ k + 1 (sharpening Katkova and
Vishnyakova’s finite-s statement at k = 2 for s ≥ 3), giving the uniform dimension-free constants
µ∗ = 3 and λ∗ = 4 for all s and k, and requiring strict inequality at the boundary s = k where
µ∗ (k, k) = 0. Sufficiency is proved by an exact gauge renormalization of the Desnanot-Jacobi octahedron recurrence paired with a Chebyshev inductive invariant, while sharpness for every (k, s, p, q)
is established via a (k − 2)-fold iterated integral lift Lε (T ) = S diag(1, εT )S T . The algebraic induction engine is formally verified over an abstract linearly ordered field OrderedField (directly
instantiating R at the irrational constants c = 2 cos(π/(L + 1)) and Um , with consistency certified
by a constructive rational model RatQ) alongside exact determinant identities and explicit integer witnesses in Lean 4.36.0 (Init-only, standard axioms subset of {propext, Quot.sound}), while
trigonometric evaluations, general-n Desnanot-Jacobi/Fekete, and asymptotic lift limits are proved
analytically; all thresholds and finite witnesses are corroborated by a zero-float exact-rational and
ball-arithmetic suite.

Date: December 16, 2026.

1


2

LLUIS ERIKSSON

1. Introduction and Main Results
A real matrix A ∈ Rp×q is strictly totally positive of order s (written TPs , where 1 ≤ s ≤
min(p, q)) if every minor of A of order r ∈ {1, . . . , s} is strictly positive, and totally nonnegative of
order s (TNs ) if all such minors are nonnegative; it is strictly totally positive (TP) if it is TPmin(p,q)
[15, 9]. Checking total positivity directly from the definition involves exponentially many minors.
While Fekete’s theorem [10] reduces the test to contiguous minors and Gasca and Peña’s initialminor criterion [12] requires only O(pq) minors, those characterizations still involve minors of all
orders up to min(p, q), which is often intractable symbolically for high-dimensional or parametric
families. This has motivated a century-long search for local sufficient criteria depending only on
low-order minors.
For polynomials with positive coefficients, Hutchinson [13] proved in 1923 that the local ratio
condition a2j ≥ 4aj−1 aj+1 forces all zeros to be real and negative; by the Aissen-SchoenbergWhitney-Edrei theorem [2, 7], this is equivalent to total nonnegativity of the associated infinite
lower-triangular Toeplitz matrix. Extending this local principle to general matrices (building on
their study of complex zero decreasing sequences [3, 5]), Craven and Csordas [4] proved that an
entrywise positive matrix satisfying ai,j ai+1,j+1 ≥ c̃ ai,j+1 ai+1,j with c̃ ≈ 4.0796 (the unique real
root of x3 − 5x2 + 4x − 1 = 0) is strictly TP. Dimitrov and Peña [6] sharpened this uniform
threshold down to the optimal constant 4 for strict total positivity, and Katkova and Vishnyakova
[14] resolved every finite order s ≥ 2 sharply by proving that for an entrywise positive matrix
A ∈ Rp×q and cs := 4 cos2 (π/(s + 1)), the non-strict condition


ai,j ai+1,j+1
π
2
≥ 4 cos
(1 ≤ i ≤ p − 1, 1 ≤ j ≤ q − 1)
(1)
ai,j+1 ai+1,j
s+1
implies TNs , while the strict inequality (>) implies strict TPs (and non-strict inequality with
constant 4 implies strict TP), with sharp constants cs . As a byproduct of our general proof below,
Theorem 1.1(a) at k = 2 shows that for s ≥ 3 non-strict inequality in (1) already implies strict
TPs whenever A is strictly TP1 (because every contiguous 2 × 2 cross-ratio is finite), whereas s = 2
genuinely requires strict inequality.
A natural open question was posed as Problem 1.65 on the AIM Problem List Theory and
Applications of Total Positivity by Charles R. Johnson and Steven Karp [1]:
Suppose λ ≥ 4. Given a (strictly)TP1 square matrix A, it is known that if ad−λbc >
0 for every 2 × 2 submatrix ac db of A, then A is (strictly) TP. The question is if
this fact can be extended to higher orders of total positivity. Namely, can the above
result be extended to finding a quantitative (in λ > 0) sufficient condition, ideally
involving k × k or smaller minors of A, such that every (strictly) TPk−1 matrix
satisfying this condition is automatically (strictly) TP? If yes, what is the smallest
value of λ for each such k?
In this paper we answer the existence question affirmatively for every k ≥ 2 and every target
order s ≥ k (including full TP), and we completely classify the feasible weight cone and exact
sharp thresholds within the natural two-parameter family of two-level contiguous-minor cross-ratio
criteria (4) and (5) introduced below. Whether qualitatively different conditions on minors of order
at most k outside this two-level cross-ratio family yield alternative sufficient criteria remains an
interesting open direction.
1.1. Contiguous Minors and Cross-Ratios. For A ∈ Rp×q , r ∈ {0, 1, . . . , min(p, q)}, and 1 ≤
i ≤ p − r + 1, 1 ≤ j ≤ q − r + 1, define the contiguous r × r minor
(r)

Mi,j (A) := det A[i, i+r−1], [j, j+r−1] ,

(0)

Mi,j (A) := 1,


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

3

(r)

where [u, v] := {u, u+1, . . . , v}. Whenever Mi,j (A) > 0 for all 1 ≤ i ≤ p−r+1 and 1 ≤ j ≤ q−r+1,
define the contiguous r-minor cross-ratio
(r)

(r)
Ri,j (A)

:=

(r)

Mi,j (A) Mi+1,j+1 (A)
(r)

(1 ≤ i ≤ p − r, 1 ≤ j ≤ q − r),

(r)

(2)

Mi,j+1 (A) Mi+1,j (A)
(0)

with the convention Ri,j (A) := 1 for 1 ≤ i ≤ p, 1 ≤ j ≤ q. When A is strictly TPk−1 (k ≥ 2), the
Desnanot-Jacobi identity (Lemma 2.2 below) gives
(k−1)
Ri,j (A) − 1
(k)

=

(k−2)

(k)

(k−1)

(k−1)

Mi+1,j+1 (A) Mi,j (A)

,

(3)

Mi,j+1 (A) Mi+1,j (A)

(k−1)

(A) > 1. Moreover, if k ≥ 3 and A is strictly TPk−1 , then
(k−1)
(k−2)
Mi,j (A) > 0 implies Ri,j (A) > 1 strictly for every 1 ≤ i ≤ p − k + 2 and 1 ≤ j ≤ q − k + 2.
so Mi,j (A) > 0 if and only if Ri,j

A first naive attempt to generalize (1) to k ≥ 3 is to apply the 2 × 2 cross-ratio condition
(k−1)
directly to the (k − 1)-th Dodgson condensed matrix M (k−1) (A) = (Mi,j (A)), i.e., to require
(k−1)

Ri,j

(A) ≥ Λ. Our first discovery is that this fails catastrophically for every k ≥ 3 and every
(k)

(k−2)

Λ > 0, because the octahedron recurrence for Ri,j divides by Ri+1,j+1 , which is identically 1 when
k = 2 but unbounded above when k ≥ 3. To compensate this denominator exactly, we introduce
the two-parameter family of two-level weighted conditions with exponents (α, β) ∈ R2 :
α (k−2)
β
(k−1)
(k−2)
Form (I) (additive excess): Ri,j (A) − 1 ≥ µ Ri,j (A) Ri+1,j+1 (A) ,
(4)


α
β
(k−1)
(k−2)
(k−2)
Form (II) (multiplicative): Ri,j (A) ≥ λ Ri,j (A) Ri+1,j+1 (A) ,
(5)
required for all 1 ≤ i ≤ p − k + 1 and 1 ≤ j ≤ q − k + 1. By (3), both conditions depend exclusively
on contiguous minors of A of orders k − 2, k − 1, and k (and for k = 2, since R(0) ≡ 1, both reduce
identically to (1) with λ = 1 + µ). Notably, the corner weights (α, β) = (1, 0) and (0, 1) are purely
rational in minors (free of square roots), while (α, β) = ( 21 , 12 ) is symmetric under row-column
reversal.
1.2. Main Theorems. For integers 2 ≤ k ≤ s, define the sharp threshold constants


π
π
2
2
,
µ∗ (s, k) := λ∗ (s, k) − 1 = 4 cos
− 1,
λ∗ (s, k) := 4 cos
s−k+3
s−k+3
and define the closed feasible exponent cone

C := (α, β) ∈ R2 : α ≥ 0, β ≥ 0, α + β ≥ 1 .

(6)

(7)

Theorem 1.1 (Sharp Higher-Order Sufficiency). Let p, q, k, s be integers with 2 ≤ k ≤ s ≤
min(p, q), let (α, β) ∈ C, and let A ∈ Rp×q be strictly TPk−1 .
(a) (Case s ≥ k + 1.) Suppose A satisfies Form (I) (4) with µ = µ∗ (s, k) for all 1 ≤ i ≤ p − k + 1
and 1 ≤ j ≤ q − k + 1. Then A is strictly TPs . Moreover, writing θ := π/(s − k + 3),
Um := sin((m + 1)θ)/ sin θ, α̃ := α/(α + β), and β̃ := β/(α + β), every intermediate
cross-ratio satisfies the strict Chebyshev lower bound
α̃ (k−2)
β̃
(k−2+m)
(k−2)
2
Ri,j
(A) > Um
Ri,j (A) Ri+m,j+m (A)
(8)
for all 2 ≤ m ≤ s − k + 1, 1 ≤ i ≤ p − (k − 2 + m), and 1 ≤ j ≤ q − (k − 2 + m). The same
conclusion holds if A satisfies Form (II) (5) with λ = λ∗ (s, k), which is strictly stronger
than Form (I) whenever k ≥ 3.


4

LLUIS ERIKSSON

(b) (Boundary case s = k.) Here µ∗ (k, k) = 0 and λ∗ (k, k) = 1. If A satisfies Form (I)
(k−1)
(k−1)
with strict inequality Ri,j (A) − 1 > 0 (or Form (II) with strict inequality Ri,j (A) >
(k−2) α

(Ri,j

(k−2)

) (Ri+1,j+1 )β ), then A is strictly TPk . Non-strict inequality in Form (I) at s = k
(k−1)

does not suffice: there exist strictly TPk−1 matrices with R1,1 (A) = 1 and det A[1,k],[1,k] =
0.
(c) (Uniform dimension-free threshold.) If A ∈ Rp×q is strictly TPk−1 (2 ≤ k ≤ min(p, q)) and
satisfies Form (I) with µ = 3 (or Form (II) with λ = 4) for all 1 ≤ i ≤ p − k + 1 and
1 ≤ j ≤ q − k + 1, then A is strictly TP.
Theorem 1.2 (Exact Sharpness for Every (k, s, p, q)). Let p, q, k, s be integers with 2 ≤ k < s ≤
min(p, q), let (α, β) ∈ R2 be arbitrary, and let ε > 0. Then there exists a matrix A ∈ Rp×q (which
may be chosen with exact rational entries) such that:
(i) A is strictly TPs−1 (all minors of orders 1, . . . , s − 1 are strictly positive);
(ii) for every 1 ≤ i ≤ p − k + 1 and 1 ≤ j ≤ q − k + 1,
 (k−2)
α (k−2)
β
(k−1)
Ri,j (A) − 1 > µ∗ (s, k) − ε Ri,j (A) Ri+1,j+1 (A)
and

 (k−2)
α (k−2)
β
(k−1)
Ri,j (A) > λ∗ (s, k) − ε Ri,j (A) Ri+1,j+1 (A) ;
(iii) det A[1,s],[1,s] < 0, so A is not TPs (and in particular not TP).
Consequently, for every (α, β) ∈ C and every 2 ≤ k < s ≤ min(p, q), the constants µ∗ (s, k) and
λ∗ (s, k) in Theorem 1.1 are exact and cannot be decreased, and the uniform constants µ∗ = 3 and
λ∗ = 4 over all sizes p, q ≥ k are sharp for every k ≥ 2.
Theorem 1.3 (Complete Exponent Obstruction and Dodgson-TP Separation). Let p, q, k, s be
integers with 3 ≤ k < s ≤ min(p, q), let (α, β) ∈ R2 \ C (that is, α < 0, or β < 0, or α + β < 1),
and let Λ > 0 be arbitrary. Then there exists a matrix A ∈ Rp×q such that:
(i) A is strictly TPk (all minors of orders 1, . . . , k are strictly positive);
(ii) for every 1 ≤ i ≤ p − k + 1 and 1 ≤ j ≤ q − k + 1, both
α (k−2)
β
(k−1)
(k−2)
Ri,j (A) − 1 > Λ Ri,j (A) Ri+1,j+1 (A) ,
α (k−2)
β
(k−1)
(k−2)
Ri,j (A) > Λ Ri,j (A) Ri+1,j+1 (A)
hold;
(iii) A has a strictly negative contiguous (k + 1) × (k + 1) minor, hence fails TPk+1 and therefore
fails TPs and TP.
Moreover, in the unweighted case (α, β) = (0, 0) with p = q = k + 1 (k ≥ 3) and any Λ ≥ 4, the
matrix A can be chosen strictly TPk with det(A) < 0 while its (k − 1)-th Dodgson condensed matrix
D = (bi,j ) := M (k−1) (A) ∈ R3×3 is itself strictly TP and satisfies bi1 ,j1 bi2 ,j2 > Λ bi1 ,j2 bi2 ,j1 for every
2 × 2 submatrix of D.
Corollary 1.4 (Complete Dichotomy for Weighted Two-Level Criteria). Fix integers 3 ≤ k <
s ≤ min(p, q) and exponents (α, β) ∈ R2 . A finite constant µ < ∞ (equivalently, λ < ∞) exists
such that every strictly TPk−1 matrix A ∈ Rp×q satisfying (4) (respectively, (5)) is strictly TPs
if and only if (α, β) ∈ C. Whenever (α, β) ∈ C, the exact infimal sufficient constant is µ∗ (s, k)
(respectively, λ∗ (s, k)), independent of (α, β).
Remark 1.5 (Precise Comparison with Fallat, Gupta, and Johnson (2024)). Fallat, Gupta, and
Johnson [8] recently studied the interaction between total positivity, compound matrices Cr (A),
and Dodgson condensed matrices Dr (A) := M (r+1) (A). They proved four main results: (i) if
A ∈ Rn×n is TPr+2 (2 ≤ r ≤ n − 2), then Cr (A) is not TP3 ; (ii) if A is TPr+2 (respectively,
TPr+3 ), then Dr (A) is TP2 (respectively, TP3 ); (iii) for TP Hankel matrices, every Dr (A) is TP;


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

5

and (iv) most closely related to our setting, if A is TPr (1 ≤ r ≤ n − 2) and Dr (A) = M (r+1) (A) is
TP2 , then A is TPr+2 . In our indexing (r = k − 2), result (iv) shows that A ∈ TPk−2 together with
M (k−1) (A) ∈ TP2 forces A ∈ TPk , a qualitative two-step jump closely aligned with our boundary
case Theorem 1.1(b). Our Theorem 1.3 establishes the exact ceiling of that Dodgson-condensation
mechanism: no quantitative strengthening of M (k−1) (A) alone can push total positivity even one
order higher to TPk+1 for any k ≥ 3, even when M (k−1) (A) is itself strictly TP with all 2 × 2 cross(k−1)
ratios exceeding an arbitrary Λ ≫ 4. Conversely, Theorem 1.1 shows that weighting Ri,j (A) − 1
against R(k−2) (A) inside the cone C overcomes this barrier and propagates strict total positivity
across all orders s ≥ k + 1 up to full TP.
Remark 1.6 (Limitation of Leibniz Permutation-Ratio Criteria). One might ask whether replacing
cross-ratios by a k × k Leibniz even-versus-odd permutation ratio
k
X Y
σ∈Ak t=1

ait ,jσ(t) > Λ

k
X Y

ait ,jσ(t)

σ ∈A
/ k t=1

avoids the weight R(k−2) . For k = 3 and any TP2 3 × 3 submatrix B, every even product is at most
b11 b22 b33 while the odd sum exceeds b12 b21 b33 + b11 b23 b32 , so requiring the Leibniz ratio of B to
exceed 3Λ already implies b11 b22 /(b12 b21 ) > Λ and b22 b33 /(b23 b32 ) > Λ. Applied to all contiguous
(1)
3 × 3 submatrices of A ∈ Rp×q (p, q ≥ 3), this forces Ri,j (A) > Λ on every contiguous 2 × 2 block
that occurs as the top-left or bottom-right submatrix of a 3 × 3 block, i.e., for every contiguous
(i, j) except the two off-diagonal corners (1, q − 1) and (p − 1, 1). Consequently, a Leibniz-ratio
threshold cannot detect higher-order total positivity in the genuinely higher-order regime where
(1)
Ri,i (A) → 1+ (in particular, it fails on every lifted matrix Lε (T ) as ε → 0+ ), whereas our two-level
condition (4) remains sharp precisely in this regime.
2. Algebraic Preliminaries: Fekete’s Lemma and the Octahedron Recurrence
For completeness and to make the proof of Theorem 1.1 self-contained, we record short proofs of
Fekete’s criterion for partial total positivity TPs and the exact cross-ratio octahedron recurrence (a
normalized form of Dodgson condensation and the octahedron recurrence of Robbins and Rumsey
[16], Fomin and Zelevinsky [11], and Speyer [17]).
Lemma 2.1 (Fekete’s Criterion for Partial Total Positivity [10, 15]). Let A ∈ Rp×q and 1 ≤ s ≤
(r)
min(p, q). If Mi,j (A) > 0 for every 1 ≤ r ≤ s, 1 ≤ i ≤ p − r + 1, and 1 ≤ j ≤ q − r + 1, then A is
strictly TPs .
Proof. We proceed by induction on the minor order r ∈ {1, . . . , s}. The base case r = 1 holds
immediately since every 1 × 1 minor is contiguous. Fix 2 ≤ r ≤ s and assume every minor of order
at most r − 1 is strictly positive. For an r-element row set I = {i1 < · · · < ir } ⊆ [1, p] and column
set J = {j1 < · · · < jr } ⊆ [1, q], define the dispersion
disp(I, J) := (ir − i1 − r + 1) + (jr − j1 − r + 1) ≥ 0.
We induct on disp(I, J). If disp(I, J) = 0, then I and J are contiguous and det AI,J > 0 by
hypothesis. Otherwise, by symmetry (replacing A by AT if necessary), assume ir − i1 > r − 1, so
there exists an integer a ∈ (i1 , ir ) \ I. Set S := I \ {i1 , ir } and T := J \ {j1 , jr } (each of cardinality
r − 2). Consider the 3 × 2 matrix B with rows indexed by (i1 , a, ir ) and columns indexed by (j1 , jr )
whose entries are the sorted (r − 1) × (r − 1) minors Bu,v := det AS∪{u}, T ∪{v} . Expanding the
vanishing 3 × 3 determinant obtained by repeating the first column of B along its third column
gives
det B{i1 ,ir },{j1 ,jr } Ba,j1 = det B{i1 ,a},{j1 ,jr } Bir ,j1 + det B{a,ir },{j1 ,jr } Bi1 ,j1 .


6

LLUIS ERIKSSON

To relate each 2 × 2 minor of B to r × r minors of A, let πS (u) := |{x ∈ S : x > u}| and
eu,v := det A(S,u),(T,v) = (−1)πS (u)+πT (v) Bu,v for the minor
πT (v) := |{y ∈ T : y > v}|, and write B
with u appended after S and v appended after T . For any pair u < w in {i1 , a, ir }, sorting
(S, u, w) requires πS (u) + πS (w) adjacent transpositions (since u already precedes w). Writing
σ(u, w) := πS (u) + πS (w) + πT (j1 ) + πT (jr ), Sylvester’s determinantal identity [9] with pivot (S, T )
(and det A∅,∅ := 1 when r = 2) gives
e{u,w},{j ,j } = (−1)σ(u,w) det AS,T det AS∪{u,w}, J .
(−1)σ(u,w) det B{u,w},{j1 ,jr } = det B
1 r
Cancelling the common sign yields det B{u,w},{j1 ,jr } = det AS,T det AS∪{u,w}, J for all three ordered
pairs (i1 , ir ), (i1 , a), and (a, ir ). Substituting into the 3 × 2 identity and dividing by det AS,T > 0
gives
det AI,J Ba,j1 = det AS∪{i1 ,a}, J Bir ,j1 + det AS∪{a,ir }, J Bi1 ,j1 .
Both S ∪ {i1 , a} and S ∪ {a, ir } have strictly smaller span than I (since i1 < a < ir ), so their
dispersions with J are strictly less than disp(I, J). By the induction hypotheses on order and
dispersion, all four factors on the right-hand side and Ba,j1 on the left-hand side are strictly positive,
whence det AI,J > 0.
□
Lemma 2.2 (Desnanot-Jacobi and Exact Cross-Ratio Octahedron Recurrence). Let A ∈ Rp×q and
1 ≤ r ≤ min(p, q) − 1.
(a) For every 1 ≤ i ≤ p − r and 1 ≤ j ≤ q − r, the Desnanot-Jacobi identity holds:
(r)

(r)

(r)

(r)

(r−1)

(r+1)

Mi,j Mi+1,j+1 − Mi,j+1 Mi+1,j = Mi+1,j+1 Mi,j
(r−1)

.

(9)

(r)

(b) If Mu,v > 0 and Mu,v > 0 for all valid contiguous indices (u, v), then for every 1 ≤ i ≤
(r+1)
(r)
p − r and 1 ≤ j ≤ q − r, Mi,j
> 0 if and only if Ri,j > 1.
(r+1)

(r)

(c) If furthermore Mu,v > 0 for all 1 ≤ u ≤ p − r and 1 ≤ v ≤ q − r (equivalently Ru,v > 1),
then for every 1 ≤ i ≤ p − r − 1 and 1 ≤ j ≤ q − r − 1,
 (r)

(r)
Ri,j − 1 Ri+1,j+1 − 1
1
(r+1)
(10)
Ri,j
= (r−1) ·

.
(r)
(r)
Ri+1,j+1 1 − (Ri,j+1 )−1 1 − (Ri+1,j )−1
Proof. Part (a) is Sylvester’s determinantal identity [9] applied to the (r + 1) × (r + 1) contiguous
block A[i,i+r],[j,j+r] with interior pivot block [i + 1, i + r − 1] × [j + 1, j + r − 1] of size r − 1 (for r = 1,
(9) is simply the definition of a 2 × 2 determinant with M (0) = 1). Part (b) follows immediately
(r)
(r)
by dividing (9) by Mi,j+1 Mi+1,j > 0:
(r−1)

(r)
Ri,j − 1

=

(r+1)

Mi+1,j+1 Mi,j
(r)

(r)

.

(11)

Mi,j+1 Mi+1,j
(r+1)

For Part (c), we apply (11) to all four contiguous (r + 1)-minors in the cross-ratio Ri,j :
 (r)

(r−1)
(r−1)
(r)
(r)
(r)
(r)
(r)
Mi+1,j+2 Mi+2,j+1 Mi,j+1 Mi+1,j Mi+1,j+2 Mi+2,j+1 Ri,j − 1 Ri+1,j+1 − 1
(r+1)
Ri,j
= (r−1)
· (r)
·
 (r)
.
(r−1)
(r)
(r)
(r)
(r)
Mi+1,j+1 Mi+2,j+2 Mi,j+2 Mi+1,j+1 Mi+1,j+1 Mi+2,j
Ri,j+1 − 1 Ri+1,j − 1
(r−1)

The first fraction is (Ri+1,j+1 )−1 . The second fraction factors identically as
(r)

(r)

(r)

(r)

Mi,j+1 Mi+1,j+2 Mi+1,j Mi+2,j+1
(r)
(r)
· (r)
= Ri,j+1 Ri+1,j .
(r)
(r)
(r)
Mi,j+2 Mi+1,j+1 Mi+1,j+1 Mi+2,j
(r)

(r)

(r)

(r)

(r)

(r)

Combining Ri,j+1 /(Ri,j+1 − 1) = (1 − (Ri,j+1 )−1 )−1 and Ri+1,j /(Ri+1,j − 1) = (1 − (Ri+1,j )−1 )−1
yields (10).
□


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

7

Lemma 2.3 (Chebyshev Reference Sequence and Cassini Identity). For any integer L ≥ 3, set
θ := π/(L + 1) ∈ (0, π/4], c := 2 cos θ, and Um := sin((m + 1)θ)/ sin θ for m ∈ {0, 1, . . . , L}. Then:
(a) U0 = 1, U1 = c, Um+1 = c Um − Um−1 for all 1 ≤ m ≤ L − 1, UL−1 = 1, and UL = 0.
(b) Um > 1 for every 1 ≤ m ≤ L − 2, and U12 = 4 cos2 (π/(L + 1)), U2 = U12 − 1 > 0.
2 −1=U
(c) (Cassini identity.) For every 1 ≤ m ≤ L − 1, Um
m−1 Um+1 .
Proof. Part (a) is the standard angle-addition identity sin((m+2)θ)+sin(mθ) = 2 cos θ sin((m+1)θ),
together with Lθ = π − θ and (L + 1)θ = π. For Part (b), if 1 ≤ m ≤ L − 2, then 2θ ≤ (m + 1)θ ≤
(L − 1)θ = π − 2θ, and since sin is strictly increasing on [0, π/2] and symmetric about π/2, we
obtain sin((m + 1)θ) ≥ sin(2θ) > sin θ > 0, whence Um > 1. Part (c) follows by induction on m (or
directly from sin2 ((m + 1)θ) − sin2 θ = sin(mθ) sin((m + 2)θ)): for m = 1, U12 − 1 = c2 − 1 = U0 U2 ;
for the step m → m + 1,
2
2
Um+1
− Um Um+2 = Um+1 (cUm − Um−1 ) − Um (cUm+1 − Um ) = Um
− Um−1 Um+1 = 1.

□

3. Proof of Theorem 1.1: Gauge Renormalization and Chebyshev Induction
Proof of Theorem 1.1. We first handle the boundary case s = k (Part (b)). Since A is strictly
(r)
(k−2)
TPk−1 , all contiguous minors Mi,j (A) (1 ≤ r ≤ k−1) are strictly positive, and hence Ri,j (A) ≥ 1
(equal to 1 when k = 2, strictly greater than 1 when k ≥ 3 by Lemma 2.2(b)). If Form (I) holds
(k−1)
strictly with µ∗ (k, k) = 0, then Ri,j (A) > 1 for all 1 ≤ i ≤ p − k + 1 and 1 ≤ j ≤ q − k + 1;
(k−1)

if Form (II) holds strictly with λ∗ (k, k) = 1, then Ri,j

(k−2)

(A) > (Ri,j

(k−2)

(A))α (Ri+1,j+1 (A))β ≥ 1

(k)

because α, β ≥ 0. In either case, Lemma 2.2(b) yields Mi,j (A) > 0 for all contiguous indices, so A
is strictly TPk by Lemma 2.1. That non-strict inequality in Form (I) fails at s = k is shown by the
3 × 3 strictly TP2 matrix (for k = 3; and lifted (k − 3) times via Section 4 for k ≥ 4, or 11 11 for
k = 2)


2 2 2
Abdry = 2 3 6  ,
2 6 18

6 ), so R(2) (A
whose contiguous 1×1 and 2×2 minors are all strictly positive (M (2) = 26 18
bdry ) = 1,
1,1
while det(Abdry ) = 0.
Now assume 2 ≤ k < s ≤ min(p, q) and (α, β) ∈ C (Part (a)). Set L := s − k + 2 ≥ 3,
θ := π/(L + 1), and let U0 , U1 , . . . , UL be the Chebyshev sequence of Lemma 2.3, so λ∗ (s, k) = U12
and µ∗ (s, k) = U12 − 1 = U2 > 0. Define the normalized exponents
β
α
≥ 0,
β̃ :=
≥ 0,
α̃ + β̃ = 1.
α̃ :=
α+β
α+β
(k−2)

Since α + β ≥ 1, we have α̃ ≤ α and β̃ ≤ β. Because A is strictly TPk−1 , Ru,v (A) ≥ 1 for every
1 ≤ u ≤ p − k + 2 and 1 ≤ v ≤ q − k + 2, and hence
α̃ (k−2)
β̃
α (k−2)
β
(k−2)
(k−2)
≥ Ri,j (A) Ri+1,j+1 (A)
≥ 1.
Ri,j (A) Ri+1,j+1 (A)
(k−2)

(k−2)

Furthermore, if Form (II) holds with λ = λ∗ (s, k) = 1 + µ∗ (s, k), let g := (Ri,j )α̃ (Ri+1,j+1 )β̃ .
Since g ≥ 1, we have (1 + µ∗ (s, k))g = g + µ∗ (s, k)g ≥ 1 + µ∗ (s, k)g, so Form (II) immediately
implies Form (I) with exponents (α̃, β̃). Thus it suffices to prove Part (a) assuming Form (I) with
(α̃, β̃):
(k−1)
(1)
Ri,j (A) − 1 ≥ U2 gi,j
(1 ≤ i ≤ p − k + 1, 1 ≤ j ≤ q − k + 1),
(12)
where for every 0 ≤ m ≤ L − 1, 1 ≤ i ≤ p − (k − 2 + m), and 1 ≤ j ≤ q − (k − 2 + m), we define
the gauge factor
α̃ (k−2)
β̃
(m)
(k−2)
gi,j := Ri,j (A) Ri+m, j+m (A)
≥ 1.
(13)


8

LLUIS ERIKSSON
(0)

(k−2)

Because α̃ + β̃ = 1, we have gi,j = Ri,j (A), and for every 1 ≤ m ≤ L − 2 and valid (i, j) the
gauge factors satisfy the exact cancellation identity
(k−2) α̃

(m) (m)

gi,j gi+1,j+1
(m−1)
gi+1,j+1
(k−2+m)

Whenever Mu,v

=

(k−2)

(k−2)

(k−2)

) (Ri+m,j+m )β̃ (Ri+1,j+1 )α̃ (Ri+m+1,j+m+1 )β̃

(Ri,j

(k−2)
(k−2)
(Ri+1,j+1 )α̃ (Ri+m,j+m )β̃

(m+1)

= gi,j

.

(14)

(A) > 0 for all contiguous (u, v), define the gauge-renormalized cross-ratio
(k−2+m)

(m)

rei,j

:=

Ri,j

(A)

(m)

.

gi,j

(1)

Level m = 1. From (12) and gi,j ≥ 1, every contiguous (k − 1)-minor cross-ratio satisfies
(k−1)

Ri,j

(1)

(A) ≥ 1 + U2 gi,j ≥ 1 + U2 = U12 > 1

(k−1)

(k)

(and is finite because Mu,v (A) > 0). By Lemma 2.2(b), every contiguous k × k minor Mi,j (A)
is strictly positive. Moreover, for all 1 ≤ i ≤ p − k + 1 and 1 ≤ j ≤ q − k + 1:
(k−1)

(1)
rei,j −

(1) −1
gi,j

=

Ri,j

(A) − 1

(1)
gi,j
(k−2)

(k−1)

≥ U2 ,

(k−1)

1 − Ri,j

−1
1
U2
(A)
≥ 1 − 2 = 2.
U1
U1

(15)

(k)

Level m = 2. Since Mu,v , Mu,v , Mu,v > 0 for all valid contiguous indices, Lemma 2.2(c) applies
(k−1)
(k−1)
at r = k − 1. For every 1 ≤ i ≤ p − k and 1 ≤ j ≤ q − k, both Ri,j+1 (A) and Ri+1,j (A) lie strictly
(k−1)

(k−1)

in (1, ∞), so their reciprocal factors satisfy 0 < 1 − (Ri,j+1 )−1 < 1 and 0 < 1 − (Ri+1,j )−1 < 1.
Dropping these two factors from the denominator of (10) yields the strict inequality
 (k−1)

(k−1)
Ri,j (A) − 1 Ri+1,j+1 (A) − 1
(k)
Ri,j (A) >
.
(k−2)
Ri+1,j+1 (A)
(2)

(1) (1)

(0)

(0)

(k−2)

Dividing both sides by gi,j = gi,j gi+1,j+1 /gi+1,j+1 (using (14) and gi+1,j+1 = Ri+1,j+1 ) gives
!
!
1
1
(1)
(2)
(1)
rei,j > rei,j − (1)
rei+1,j+1 − (1)
.
(16)
gi,j
gi+1,j+1
From the first inequality in (15), we immediately obtain
(2)

rei,j > U2 · U2 = U22 .
(17)

(1)
(1)
(1)
(k−1)
Next, note that reu,v − (gu,v )−1 = reu,v 1 − (Ru,v )−1 . Combining (16) with (15) gives both
one-sided ratio bounds:
!
!
(2)
rei,j
1
1
U2
U22
(1)
>
r
e
−
1
−
≥
U
·
=
,
(18)
2
i,j
(1)
(1)
(k−1)
U12
U12
rei+1,j+1
gi,j
Ri+1,j+1
!
!
(2)
rei,j
1
1
U2
U22
(1)
>
1
−
r
e
−
≥
·
U
=
.
(19)
2
i+1,j+1
(1)
(k−1)
(1)
U12
U12
re
R
g
i,j

i,j

i+1,j+1

(k)
(2) (2)
Since L ≥ 3, Lemma 2.3 gives U2 ≥ 1, so Ri,j (A) = gi,j rei,j > U22 ≥ 1 strictly, and Lemma 2.2(b)
(k+1)
yields Mi,j (A) > 0 for all contiguous (i, j). If L = 3 (i.e., s = k + 1), all contiguous minors of

orders 1, . . . , s are now strictly positive and the induction terminates.


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

9

Inductive Step (2 ≤ m ≤ L − 2 =⇒ m + 1). Assume L ≥ 4 and suppose inductively that at
(r)
level m ∈ {2, . . . , L − 2} all contiguous minors Mu,v (A) (1 ≤ r ≤ k − 1 + m) are strictly positive,
and for every 1 ≤ i ≤ p − (k − 2 + m) and 1 ≤ j ≤ q − (k − 2 + m):
(m)

(m)

rei,j

2
> Um
,

rei,j

(m−1)

>

rei+1,j+1

2
Um
,
2
Um−1

(m)

rei,j

(m−1)

>

rei,j

2
Um
.
2
Um−1

(20)

At m = 2, (20) is precisely (17), (18), and (19). Since m ≤ L − 2, Lemma 2.3(b) gives Um > 1,
(m)
(k−2+m)
2 < r
so 1 < Um
eu,v ≤ Ru,v
(A) < ∞ for all contiguous (u, v). Applying Lemma 2.2(c) at
(k−2+m) −1
(k−2+m) −1
r = k − 2 + m, dropping the strict off-diagonal factors (1 − (Ri,j+1
) ) and (1 − (Ri+1,j
) ) in
(m+1)

(m)

(0, 1), dividing by gi,j
via (14), and using (gu,v )−1 ≤ 1, we obtain for every 1 ≤ i ≤ p−(k−1+m)
and 1 ≤ j ≤ q − (k − 1 + m):
 (m)

(m)
(m)
(m)
rei,j − (gi,j )−1 rei+1,j+1 − (gi+1,j+1 )−1
(m+1)
rei,j
>
(m−1)
rei+1,j+1
!
!
 (m)

(m) (m)
(m)
rei,j rei+1,j+1
rei,j − 1 rei+1,j+1 − 1
1
1
=
1 − (m)
1 − (m)
.
≥
(m−1)
(m−1)
rei+1,j+1
rei+1,j+1
rei,j
rei+1,j+1
By the first inequality of (20) and Cassini’s identity (Lemma 2.3(c)), for each (u, v) we have
1
1
Um−1 Um+1
1 − (m) > 1 − 2 =
> 0
2
Um
Um
reu,v
(where Um+1 ≥ 1 > 0 since m + 1 ≤ L − 1). Substituting this bound into the display above gives
(m) (m)

(m+1)
rei,j

2
2
rei,j rei+1,j+1 Um−1
Um+1
.
>
·
4
(m−1)
Um
re
i+1,j+1

(m)

(m−1)

2 /U 2
Now apply the third inequality of (20) at (i + 1, j + 1) to bound rei+1,j+1 /e
ri+1,j+1 > Um
m−1 ,
yielding
(m+1)
2
2
2
2
rei,j
Um−1
Um+1
Um+1
Um
>
·
=
.
2
4
2
(m)
Um
Um
Um−1
re
i,j

(m)

(m−1)

2 /U 2
Symmetrically, applying the second inequality of (20) at (i, j) to bound rei,j /e
ri+1,j+1 > Um
m−1
yields
(m+1)
2
rei,j
Um+1
>
.
2
(m)
Um
re

i+1,j+1
(m+1) (m)
(m)
(m+1)
2
2
2 gives r
2
Multiplying rei,j
/e
ri,j > Um+1 /Um by rei,j > Um
ei,j
> Um+1
. Since m + 1 ≤ L − 1
(k−1+m)
(m+1) (m+1)
2
implies Um+1 ≥ 1, we obtain Ri,j
(A) = gi,j
rei,j
> Um+1 ≥ 1, so Lemma 2.2(b) yields
(k+m)
Mi,j
(A) > 0 for all valid contiguous indices. This completes the induction through m = L − 1 =
(r)
s − k + 1, establishing (8) and proving Mi,j (A) > 0 for all 1 ≤ r ≤ s. By Lemma 2.1, A is strictly
TPs .
Finally, Part (c) follows immediately from Parts (a) and (b) since µ∗ (s, k) = 4 cos2 (π/(s − k +

3)) − 1 < 3 and λ∗ (s, k) < 4 for every s ≥ k ≥ 2 (and strictly positive excess 3 > 0 holds at s = k
as well).
□


10

LLUIS ERIKSSON

4. The Iterated Integral Lift and Proof of Theorem 1.2
To prove that µ∗ (s, k) and λ∗ (s, k) are exact for every (k, s, p, q), we introduce a simple linearalgebraic lifting operator that raises both the matrix dimensions and the order of total positivity
by 1 while shifting the entire cross-ratio hierarchy up by one level.
Definition 4.1 (One-Step Integral Lift). For integers p0 , q0 ≥ 1, let Sm ∈ Rm×m denote the lowertriangular all-ones matrix with (Sm )i,j = 1 for i ≥ j and 0 for i < j. Given T ∈ Rp0 ×q0 and ε > 0,
define the one-step integral lift Lε (T ) ∈ R(p0 +1)×(q0 +1) by


j−1
i−1 X
X

1 0
SqT0 +1 ,
Lε (T ) i,j = 1 + ε
Tu,v ,
(21)
Lε (T ) := Sp0 +1
0 εT
u=1 v=1

where empty sums equal 0.
Lemma 4.2 (Exact Minor and Cross-Ratio Shift of Lε ). Let T ∈ Rp0 ×q0 and ε > 0, and write
A(ε) := Lε (T ) ∈ R(p0 +1)×(q0 +1) .
(a) (Exact leading minors.) For every 1 ≤ r ≤ min(p0 , q0 ),
det A(ε)[1,r+1], [1,r+1] = εr det T[1,r], [1,r] .

(22)

(b) (Contiguous minor asymptotics.) For every 1 ≤ i ≤ p0 + 1 and 1 ≤ j ≤ q0 + 1, A(ε)i,j =
1 + O(ε). For every 2 ≤ r ≤ min(p0 , q0 ) + 1, 1 ≤ i ≤ p0 − r + 2, and 1 ≤ j ≤ q0 − r + 2,

(r)
(r−1)
Mi,j A(ε) = εr−1 Mi,j (T ) + O(εr )
(ε → 0+ ).
(23)
(c) (Preservation of partial TP and cross-ratio shift.) If T is strictly TPt (1 ≤ t ≤ min(p0 , q0 )),
then for all sufficiently small ε > 0, A(ε) is strictly TPt+1 , and as ε → 0+ :


(1)
(r)
(r−1)
Ri,j A(ε) −→ 1
and
Ri,j A(ε) −→ Ri,j (T ) (2 ≤ r ≤ t + 1)
for all valid contiguous indices (i, j).
Proof. For Part (a), because Sp0 +1 is lower triangular and SqT0 +1 is upper triangular, the leading
T . Taking determinants and
(r + 1) × (r + 1) block of A(ε) is identically Sr+1 diag(1, εT[1,r],[1,r] )Sr+1
using det Sr+1 = 1 yields (22).
For Part (b), fix r ≥ 2 and consider the r × r contiguous submatrix W := A(ε)[i,i+r−1],[j,j+r−1] .
Perform the elementary row operations wℓ ← wℓ − wℓ−1 sequentially for ℓ = r, r − 1, . . . , 2, followed
by the analogous column operations cℓ ← cℓ − cℓ−1 for ℓ = r, r − 1, . . . , 2. None of these operations
change det W . From (21):
• the (1, 1) entry remains A(ε)i,j = 1 + O(ε);
Pi−1
• for 2 ≤ ℓ ≤ r, the (1, ℓ) entry is A(ε)i,j+ℓ−1 − A(ε)i,j+ℓ−2 = ε u=1
Tu,j+ℓ−2 = O(ε), and
similarly the (ℓ, 1) entry is O(ε);
• for 2 ≤ ℓ, m ≤ r, the (ℓ, m) double difference is identically ε Ti+ℓ−2, j+m−2 .
Thus W is transformed without changing its determinant into the block matrix


1 + O(ε)
O(ε)
f
.
W =
O(ε)
ε T[i, i+r−2], [j, j+r−2]
f along the first row gives (1 + O(ε))εr−1 det T[i,i+r−2],[j,j+r−2] + O(εr ), which is
Expanding det W
(23).
(r−1)
For Part (c), if T is strictly TPt , then Mi,j (T ) > 0 for all 2 ≤ r ≤ t + 1 and all contiguous
(i, j). By (23) and A(ε)i,j = 1 + O(ε) > 0, all contiguous minors of A(ε) of orders 1, . . . , t + 1
are strictly positive for sufficiently small ε > 0, so A(ε) is strictly TPt+1 by Lemma 2.1. Since


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

11

(1)

A(ε)i,j = 1 + O(ε), Ri,j (A(ε)) → 1. For 2 ≤ r ≤ t + 1, substituting (23) into (2) cancels ε2(r−1)
(r)

(r−1)

between numerator and denominator and yields Ri,j (A(ε)) → Ri,j

(T ).

□

Proof of Theorem 1.2. Fix 2 ≤ k < s ≤ min(p, q), (α, β) ∈ R2 , and ε > 0. Set L := s − k + 2 ≥ 3,
P := p − k + 2 ≥ L, and Q := q − k + 2 ≥ L. Choose a rational number b ∈ (0, 1) such that λ := b−2
satisfies


 
π
ε
2
2 π
= λ∗ (s, k)
and
λ∗ (s, k) − λ < .
< λ < 4 cos
4 cos
L
L+1
2
(Note that 4 cos2 (π/L) < 4 cos2 (π/(L + 1)) strictly for all L ≥ 3.) For a small rational parameter
η ∈ (0, λ−1 ), define the Toeplitz matrix T (η) ∈ QP ×Q (symmetric when P = Q) by
T (η)i,j := b|i−j| η |i−j|(|i−j|−1)/2

(1 ≤ i ≤ P, 1 ≤ j ≤ Q).

(24)

(1)

Let us compute every contiguous 2 × 2 cross-ratio Ri,j (T (η)) directly. Setting d := |i − j| ≥ 0:
(1)

• if d = 0, then Ri,i (T (η)) = 1/b2 = λ;
• if d ≥ 1, then since |i − (j + 1)| and |(i + 1) − j| are d − 1 and d + 1, the powers of b cancel
(2d−(d−1)−(d+1) = 0) while the exponent of η is d(d−1)− 12 (d−1)(d−2)− 21 (d+1)d = −1,
(1)

so Ri,j (T (η)) = η −1 > λ.
(1)

Thus every entry of T (η) is positive and every Ri,j (T (η)) ≥ λ > 4 cos2 (π/L) = λ∗ (L − 1, 2). By
Theorem 1.1 applied at k = 2 and order L − 1 (note L − 1 ≥ 2, and strict inequality holds when
L − 1 = 2 since λ > 4 cos2 (π/3) = 1), T (η) is strictly TPL−1 for every η ∈ (0, λ−1 ).
Now examine the leading L × L principal submatrix T (η)[1,L],[1,L] . As η → 0+ , it converges
entrywise to the symmetric tridiagonal matrix JL (b) having 1 on the main diagonal and b on the
L
first super- and sub-diagonals. A standard Laplace expansion
√ gives det JL (b) = b 2 UL (1/(2b)) =
L
b sin((L + 1)φ)/ sin φ, where φ := arccos(1/(2b)) = arccos( λ/2). Because 4 cos (π/L) < λ <
4 cos2 (π/(L + 1)), we have
π
π
L+1
< φ < ,
whence
π < (L + 1)φ <
π < 2π.
L+1
L
L
Therefore sin((L + 1)φ) < 0, so det JL (b) < 0. By continuity of the determinant, fix a rational
η ∈ (0, λ−1 ) small enough that det T (η)[1,L],[1,L] < 0.
(1)

If k = 2, set A := T (η); then A is strictly TPs−1 , det A[1,s],[1,s] < 0, and Ri,j (A) ≥ λ > λ∗ (s, 2)−ε
(1)

(and Ri,j (A) − 1 ≥ λ − 1 > µ∗ (s, 2) − ε), completing the proof for k = 2.
If k ≥ 3, define A0 := T (η) and inductively set Ar := Lεr (Ar−1 ) ∈ Q(P +r)×(Q+r) for r =
1, . . . , k − 2, choosing positive rationals ε1 , . . . , εk−2 successively small. By k − 2 applications of
Lemma 4.2(a) and (c):
• A := Ak−2 ∈ Qp×q is strictly TP(L−1)+(k−2) = TPs−1 ;
L+1
• det A[1,s],[1,s] = εL
· · · εs−1
1 ε2
k−2 det T (η)[1,L],[1,L] < 0 identically;
(k−2)

• as ε1 , . . . , εk−2 → 0+ sequentially, Ru,v (A) → 1 for all 1 ≤ u ≤ p − k + 2, 1 ≤ v ≤ q −k + 2,
(k−1)
(1)
while Ri,j (A) → Ri,j (T (η)) ≥ λ for all 1 ≤ i ≤ p − k + 1, 1 ≤ j ≤ q − k + 1.
(k−2)

(k−2)

Since lim(Ri,j (A))α (Ri+1,j+1 (A))β = 1α+β = 1 for every (α, β) ∈ R2 and λ > λ∗ (s, k) − ε/2,
choosing ε1 , . . . , εk−2 > 0 sufficiently small guarantees both inequalities in (ii) simultaneously. □
5. Proof of Theorem 1.3: Complete Exponent Obstruction
We construct explicit N1 × N2 matrices at base order k = 3 directly from their contiguous 2 × 2
cross-ratio matrices, and then lift k − 3 times via Lemma 4.2. Recall that any array R(1) = (ρi,j ) of


12

LLUIS ERIKSSON

strictly positive real numbers of size (N1 − 1) × (N2 − 1) uniquely determines a matrix A ∈ RN1 ×N2
with first row and first column identically 1 via the recursion
Ai,j+1 Ai+1,j
A1,j = Ai,1 = 1,
Ai+1,j+1 = ρi,j
,
(25)
Ai,j
(1)

whose contiguous 2 × 2 cross-ratios satisfy Ri,j (A) = ρi,j identically. In particular, if ρi,j > 1 for
all (i, j), then A is strictly TP2 by Lemma 2.1 and Lemma 2.2(b).
Proof of Theorem 1.3. Fix 3 ≤ k < s ≤ min(p, q), (α, β) ∈ R2 \ C, and Λ > 0. Without loss of
generality assume Λ ≥ 1. Set P := p − k + 3 ≥ 4 and Q := q − k + 3 ≥ 4. We first construct a base
matrix B ∈ RP ×Q that is strictly TP3 , satisfies
α (1)
β
(2)
(1)
Ri,j (B) − 1 ≥ 2Λ Ri,j (B) Ri+1,j+1 (B)
(1 ≤ i ≤ P − 2, 1 ≤ j ≤ Q − 2),
(26)
(2)

and has a strictly negative contiguous 4 × 4 minor. Note that (26) automatically implies Ri,j (B) >
(1)

(1)

2Λ(Ri,j )α (Ri+1,j+1 )β as well.
We partition R2 \ C into three cases.
Case 1: α + β < 1. Choose a large parameter q0 ≥ 4 and a small parameter δ ∈ (0, 1] specified
below. Define the (P − 1) × (Q − 1) cross-ratio array ρi,j > 1 as follows:
• On the main diagonal (i = j): set ρ2,2 := q0 , and ρi,i := 1 + δ for all i ̸= 2.
• On the first off-diagonals (|i − j| = 1): choose η1 , η2 ∈ (0, 1) (and η3 ∈ (0, 1) whenever
max(P, Q) ≥ 5) and set
−1
1 − ρ−1
2,3 = 1 − ρ3,2 := η2 ,

−1
1 − ρ−1
1,2 = 1 − ρ2,1 := η1 ,

and 1−ρ−1
i,j := η3 for all other pairs with |i−j| = 1 (which occur precisely when max(P, Q) ≥
5).
• On all remaining entries (d := |i − j| ≥ 2): choose τ ∈ (0, 12 ] and set
d(d−1)
1 − ρ−1
.
i,j := τ
(1)

Let B ∈ RP ×Q be the strictly TP2 matrix defined from ρ via (25). Since Ri,j (B) = ρi,j > 1,
Lemma 2.2(c) at r = 1 (where R(0) ≡ 1) gives
(2)

Ri,j (B) =

(ρi,j − 1)(ρi+1,j+1 − 1)
.
−1
(1 − ρ−1
i,j+1 )(1 − ρi+1,j )

(27)

First choose q0 ≥ 4 large enough that
1
q0 ,
4
which is possible because α + β < 1. Next choose δ ∈ (0, 1] small enough that
4Λ2 2|α|+|β| q0α+β <

δ(q0 − 1)
1 + 2Λ(1 + δ)α q0β
and define η1 , η2 ∈ (0, 1) by
s
η1 :=

< 1

δ(q0 − 1)
1 + 2Λ(1 + δ)α q0β

and

δ(q0 − 1)
< 1,
1 + 2Λq0α (1 + δ)β
s

,

η2 :=

δ(q0 − 1)
.
1 + 2Λq0α (1 + δ)β

By (27), this tunes the first two diagonal entries identically to
(2)

R1,1 (B) − 1 = 2Λ(1 + δ)α q0β ,

(2)

R2,2 (B) − 1 = 2Λq0α (1 + δ)β .

(28)


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

13

Whenever max(P, Q) ≥ 5, pick η3 ∈ (0, 1), and if furthermore min(P, Q) ≥ 5, choose η3 ∈ (0, 1)
(2)
small enough that Rr,r (B) = δ 2 /η32 > 1 + 2Λ(1 + δ)α+β for every 3 ≤ r ≤ min(P, Q) − 2.
(2)
Now examine every off-diagonal entry Ri,j (B) with d := |i − j| ≥ 1. For τ ∈ (0, 12 ], every entry
ρu,v with |u − v| ≥ 2 satisfies ρu,v = (1 − τ |u−v|(|u−v|−1) )−1 ∈ (1, 2], so the weight ραi,j ρβi+1,j+1 is
bounded above by a constant W = W (q0 , δ, η1 , η2 , η3 , α, β) independent of τ ∈ (0, 21 ]. Meanwhile,
in (27):
• if d = 1, then ρi,j − 1 and ρi+1,j+1 − 1 are strictly positive constants independent of τ (since
ρ − 1 = η/(1 − η) > η), while one of the two factors in the denominator has |u − v| = 2
(2)
and equals τ 2 (the other has |u − v| = 0 and is < 1); hence Ri,j (B) ≥ c1 τ −2 for a positive
constant c1 independent of τ ;
• if d ≥ 2, then ρi,j − 1 = ρi+1,j+1 − 1 > τ d(d−1) , while the denominator is at most τ (d+1)d · 1
(if d = 2) or τ (d+1)d τ (d−1)(d−2) (if d ≥ 3); in both subcases the net exponent of τ is
2d(d − 1) − (d + 1)d = −2 (for d = 2) or 2d(d − 1) − [d(d + 1) + (d − 1)(d − 2)] = −2 (for
(2)
d ≥ 3), so Ri,j (B) ≥ τ −2 .
(2)

Hence, choosing τ ∈ (0, 12 ] sufficiently small ensures both Ri,j (B) > 1 + 2ΛW ≥ 1 + 2Λραi,j ρβi+1,j+1
(2)

(2)

(2)

for every off-diagonal (i, j), and R1,2 (B) > 2, R2,1 (B) > 2. In particular, every Ri,j (B) > 1, so by
Lemma 2.2(b) and Lemma 2.1, B is strictly TP3 and satisfies (26).
Finally, check the leading 4 × 4 determinant det B[1,4],[1,4] . By Lemma 2.2(b) and (c) applied at
(3)

r = 2, det B[1,4],[1,4] < 0 if and only if R1,1 (B) < 1, which is equivalent to
!
!
 (2)

1
1
(2)
(1)
R1,1 (B) − 1 R2,2 (B) − 1 < R2,2 (B) 1 − (2)
1 − (2)
.
R1,2 (B)
R2,1 (B)
(2)

(2)

Since R1,2 (B), R2,1 (B) > 2, the right-hand side exceeds 14 q0 . Meanwhile, since 1 < 1 + δ ≤ 2, the
left-hand side satisfies
 (2)

1
(2)
R1,1 (B) − 1 R2,2 (B) − 1 = 4Λ2 (1 + δ)α+β q0α+β ≤ 4Λ2 2|α|+|β| q0α+β < q0
4
by (28). Therefore det B[1,4],[1,4] < 0.
Case 2: α < 0 (and arbitrary β ∈ R). Use the same cross-ratio architecture as in Case 1, except
place the large parameter at (1, 1): set ρ1,1 := q0 ≥ 4 and ρi,i := 1 + δ for all i ≥ 2. First choose
q0 ≥ 4 large enough that
1
4Λ2 2|α|+2|β| q0α < ,
4
which holds for large q0 because α < 0. Next choose δ ∈ (0, 1] small enough that both δ(q0 −
1)/(1 + 2Λq0α (1 + δ)β ) < 1 and δ 2 /(1 + 2Λ(1 + δ)α+β ) < 1, and define η1 , η2 ∈ (0, 1) so that
(2)

R1,1 (B) − 1 = 2Λq0α (1 + δ)β ,

(2)

R2,2 (B) − 1 = 2Λ(1 + δ)α+β .
(2)

Choose η3 ∈ (0, 1) whenever max(P, Q) ≥ 5 (and small enough to make Rr,r (B) > 1 + 2Λ(1 + δ)α+β
for 3 ≤ r ≤ min(P, Q) − 2 if min(P, Q) ≥ 5) and τ ∈ (0, 21 ] small exactly as in Case 1 so that B is
(2)

(2)

strictly TP3 , satisfies (26) for all (i, j), and has R1,2 (B), R2,1 (B) > 2. Then
 (2)

1
1
(2)
R1,1 (B) − 1 R2,2 (B) − 1 = 4Λ2 (1 + δ)α+2β q0α <
< (1 + δ)
4!
4
!
1
1
(1)
< R2,2 (B) 1 − (2)
1 − (2)
,
R1,2 (B)
R2,1 (B)
so again det B[1,4],[1,4] < 0.


14

LLUIS ERIKSSON

Case 3: β < 0 (and arbitrary α ∈ R). Apply Case 2 with the swapped pair (β, α) to obe ∈ RP ×Q satisfying R(2) (B)
e − 1 ≥ 2Λ(R(1) (B))
e β (R(1)
e α
tain a strictly TP3 matrix B
i,j
i,j
i+1,j+1 (B)) and
e[1,4],[1,4] < 0. Let Jm be the m × m reversal permutation matrix with (Jm )i,j = δi,m+1−j ,
det B
e Q . Reversing both rows and columns preserves the sign of every minor (since
and set B := JP BJ
reversing r rows and r columns multiplies any r × r minor by (−1)r(r−1)/2 · (−1)r(r−1)/2 = +1),
so B is strictly TP3 and has a strictly negative contiguous 4 × 4 minor (namely B[P −3,P ],[Q−3,Q] ).
(r)
(r)
e which swaps R(1) and R(1)
Moreover, R (B) = R
(B),
and thus yields (26)
i,j

P −r+1−i, Q−r+1−j

i,j

i+1,j+1

for (α, β).
Lifting from k = 3 to general k ≥ 3. If k = 3, set A := B (since 2Λ > Λ and every
(1)
(1)
weight (Ri,j (B))α (Ri+1,j+1 (B))β > 0, (26) immediately implies both strict inequalities in (ii) with
constant Λ). If k ≥ 4, define A0 := B and inductively set Ar := Lεr (Ar−1 ) ∈ R(P +r)×(Q+r) for
r = 1, . . . , k − 3. Letting (i0 , j0 ) denote the contiguous index of the strictly negative 4 × 4 minor
(4)
of B (so Mi0 ,j0 (A0 ) < 0), we maintain by stepwise induction on r that Ar is strictly TP3+r and
(4+r)

(3+r)

Mi0 ,j0 (Ar ) < 0. Indeed, given Ar−1 strictly TP2+r with Mi0 ,j0 (Ar−1 ) < 0, Lemma 4.2(b) yields

(4+r)
(3+r)
4+r
(εr → 0+ ),
Mi0 ,j0 Lεr (Ar−1 ) = ε3+r
r Mi0 ,j0 (Ar−1 ) + O(εr )
(4+r)

where the implied constant depends only on the already fixed matrix Ar−1 , so Mi0 ,j0 (Ar ) < 0 for
every sufficiently small εr > 0 (and in Cases 1 and 2, where (i0 , j0 ) = (1, 1), Lemma 4.2(a) gives the
(4+r)
(3+r)
exact equality M1,1 (Ar ) = ε3+r
(Ar−1 ) < 0). Simultaneously, by Lemma 4.2(c), choosing
r M1,1
(k−2)

ε1 , . . . , εk−3 > 0 successively small keeps Ar strictly TP3+r at each step and drives Ru,v (Ak−3 )
(k−1)
(1)
(2)
and Ri,j (Ak−3 ) arbitrarily close to Ru,v (B) and Ri,j (B), respectively. Since (26) holds with the
(1)

(1)

strict margin 2Λ > Λ and every weight (Ri,j (B))α (Ri+1,j+1 (B))β > 0, choosing ε1 , . . . , εk−3 > 0
sufficiently small yields A := Ak−3 ∈ Rp×q strictly TPk , satisfying both strict inequalities in (ii)
(k+1)
with constant Λ, and having Mi0 ,j0 (A) < 0 (so A fails TPk+1 , and hence fails TPs and TP).
Dodgson-TP separation clause. Finally, take (α, β) = (0, 0), p = q = k + 1, and Λ ≥ 4. In
(2)
Case 1 above with P = Q = 4, our 4 × 4 strictly TP3 matrix B satisfies Ri,j (B) ≥ 1 + 2Λ > 2Λ ≥ 8
for all i, j ∈ {1, 2}, and after k − 3 lifts we obtain A ∈ R(k+1)×(k+1) strictly TPk with det(A) < 0
(k−1)
and Ri,j (A) > Λ ≥ 4 for all i, j ∈ {1, 2}. Consider the 3 × 3 Dodgson condensed matrix
D = (bi,j ) := M (k−1) (A). Its entries are strictly positive (since A is TPk−1 ), and its four contiguous
(k−1)
2 × 2 cross-ratios are precisely Ri,j (A) > Λ ≥ 4. Every non-contiguous 2 × 2 cross-ratio of a 3 × 3
entrywise positive matrix is a product of contiguous 2×2 cross-ratios (specifically b1,1 b3,3 /(b1,3 b3,1 ) =
(k−1) (k−1) (k−1) (k−1)
R1,1 R1,2 R2,1 R2,2 > Λ4 > Λ, and similarly for the four 2-factor edge submatrices), so every
2 × 2 submatrix of D satisfies bi1 ,j1 bi2 ,j2 > Λ bi1 ,j2 bi2 ,j1 . Since Λ ≥ 4 > 2 = 4 cos2 (π/4), the classical
Katkova-Vishnyakova theorem (Theorem 1.1 at k = 2, s = 3) implies that D = M (k−1) (A) is itself
strictly TP.
□
6. Exact Verification, Machine-Checked Core, and Quantitative Certificates
To eliminate algebraic or computational oversights, all main mechanisms and finite witnesses
have been verified across four independent layers in the companion MIT-licensed repository https:
//github.com/lluiseriksson/higher-order-katkova-vishnyakova-tp:
(1) Zero-float exact-rational and ball-arithmetic layer (script verify/verify_zero_
float.py, AST-enforced with zero float literals, zero float() calls, and zero floating-point


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

15

imports): verifies over Q (via exact fractions.Fraction Gaussian elimination) and 80digit flint.arb interval arithmetic: (i) Cassini’s identity in Q[c] for m = 1, . . . , 18 and
exact minimal polynomials and ball enclosures of λ∗ (s, k) and µ∗ (s, k) for L = s − k + 2 ∈
{3, . . . , 10}; (ii) 10 exact-rational sharpness witnesses for Theorem 1.2 across 2 ≤ k <
s ≤ n ≤ 6 (including the partial case s < n); (iii) explicit rational obstruction witnesses
for Theorem 1.3 at Λ ∈ {10, 100, 1000} (k = 3), lifted k ∈ {4, 5} (Λ = 100), subcritical
(α, β) = ( 14 , 14 ), and negative-exponent pairs (−1, 2) and (2, −1); and (iv) exact DesnanotJacobi and octahedron identities on a 5 × 5 spike matrix satisfying Theorem 1.1.
(2) High-precision independent verification (verify/hp_check.py): 100-digit mpmath
cross-check of Chebyshev identities up to L = 12, 14 sharpness witnesses up to n = 7
within 2 × 10−5 of λ∗ (s, k), exact lift determinant scaling, and 1,000 randomized supersolution trials across L ∈ {3, . . . , 8} and four valid weight pairs (α, β) ∈ C with R(k−2)
spikes up to 108 .
(3) Adversarial test suite (tests/test_verification.py, run via pytest -W error): 10
tests enforcing AST (0, 0, 0) and testing negative controls (below-threshold failure vs. abovethreshold positivity, boundary s = k non-strict zero-determinant failure, Dodgson-TP separation at Λ = 1000, and exact lift scaling).
(4) Lean 4.36.0 Init-only formalization (modules HigherOrderKV and AuditAxioms in
directory lean/): builds cleanly with -DwarningAsError=true, zero placeholder tactics,
and zero native evaluation; all 17 audited declarations use only standard axioms subset of
{propext, Quot.sound}. Crucially, the entire algebraic induction engine of Theorem 1.1 is
proved universally over an abstract linearly ordered field OrderedField F (whose consistency is certified by a constructive quotient model RatQ), so every theorem in namespace
OF applies directly to R at the actual irrational constants c = 2 cos(π/(L + 1)), irrational
(k−2)
(k−2)
Um , and arbitrary real positive gauge profiles pA (i, j) = (Ri,j )α̃ and pB (i, j) = (Ri,j )β̃ .
Table 1 states the exact correspondence between the manuscript results and the 17 machinechecked Lean 4.36.0 declarations, separating the formally verified OrderedField/Z kernel layer
from the real-analytic steps proved in the paper. Appendix B reproduces the exact Lean 4.36.0
signatures so the formal scope can be audited directly from this manuscript.
Appendix A. Certified Thresholds and Exact-Rational Witnesses
Table 2 lists the exact sharp constants λ∗ (s, k) and µ∗ (s, k) as functions of the horizon L = s−k+2
together with their minimal polynomials and 14-digit ball enclosures from verify/verify_zero_
float.py. Tables 3 and 4 summarize all exact-rational sharpness and obstruction certificates
verified over Q.
Appendix B. Lean 4.36.0 Formal Signatures
To make the correspondence in Table 1 directly auditable from this manuscript, we summarize
the exact formal signatures proved in lean/HigherOrderKV.lean (compiled under Lean 4.36.0 with
-DwarningAsError=true and audited by lean/AuditAxioms.lean with standard axioms subset of
{propext, Quot.sound}).
• class OrderedField (F : Type) axiomatizes a linearly ordered field
(F, 0, 1, +, −, ·, (·)−1 , <) with standard field axioms (add assoc, add comm, zero add,
add left neg, mul assoc, mul comm, one mul, left distrib, mul inv cancel) and order
axioms (zero lt one, lt trans, lt irrefl, lt trichotomy, add lt add left, mul pos).
Consistency is certified by RatQ.instOrderedField over RatQ := Quot RawRat.equiv.
• OF.cassini identity ([OrderedField F], c : F , m : N): proves
(chebU c (m + 1))2 − 1 = (chebU c m) · (chebU c (m + 2)), where chebU c 0 = 1,
chebU c 1 = c, and chebU c (m + 2) = c · chebU c (m + 1) − chebU c m.


16

LLUIS ERIKSSON

Table 1. Exact correspondence between manuscript results and Lean 4.36.0 (Initonly) declarations in lean/HigherOrderKV.lean. Every declaration is audited by
lean/AuditAxioms.lean with standard axioms subset of {propext, Quot.sound}.
Manuscript Result

Lean 4.36.0 Declaration(s)

Formalized Scope vs. Analytic Layer

Ordered-field model

OrderedField,
RatQ.instOrderedField

Lemma 2.3(c)
(Cassini)

OF.cassini identity

Theorem 1.1 (Form II
⇒ I, gauge)

OF.form2 implies form1,
OF.gauge cancellation,
OF.gauge cancellation grid

Theorem 1.1
(Induction engine)

OF.one minus inv gt,
OF.base step form1,
OF.inductive step chebyshev,
OF.octahedron gauge reduction,
OF.full grid induction,
OF.theorem1 algebraic engine

Lemma 2.2(a)

desnanot jacobi 3x3,
det4 neg of 3x3 minor gap

Lemma 4.2(a)

lift det 2 to 3

Theorem 1.2 (witness)

sharpness k3 n4 witness

Theorem 1.3 (witness)

obstruction 4x4 lambda100 witness

Theorem 1.1(b)
(boundary)

boundary s eq k nonstrict witness

Formal: standard linearly ordered field
axioms plus constructive rational model
RatQ certifying consistency.
Formal: all m ∈ N and c ∈ F in any
OrderedField F (including
c = 2 cos(π/(L + 1)) ∈ R). Analytic: trig
evaluation Um = sin((m + 1)θ)/ sin θ > 1.
Formal: any OrderedField F and
arbitrary positive real-power profiles
pA , pB : N → N → F . Analytic:
monotonicity of xα for (α, β) ∈ C.
Formal: complete base (m = 1 → 2),
gauge-reduction step, inductive step
(m → m + 1), and arbitrary-L closure
over any OrderedField F (instantiating R
directly). Analytic: general-n
Desnanot-Jacobi, Fekete, and trig
positivity of Um .
Formal: universal 3 × 3 Desnanot-Jacobi
over Z and 4 × 4 negativity criterion.
Analytic: general-r Sylvester identity.
Formal: universal 2 × 2 → 3 × 3 identity
det Lε (T ) = ε2 det T over Z. Analytic:
general r and ε → 0+ asymptotics.
Formal: exact integer 4 × 4 strictly TP3
witness (k = 3, s = 4) certifying squared
normalized inequalities > (198/100)2
(Form II) and > (98/100)2 (Form I) at
symmetric weights ( 12 , 12 ) with det < 0.
Formal: exact integer 4 × 4 strictly TP3
witness with M (2) strictly TP, all
(2)
Ri,j > 100, and det < 0.
Formal: exact 3 × 3 strictly TP2 witness
(2)
with R1,1 = 1 and det = 0.

Table 2. Exact sharp constants λ∗ (s, k) = 4 cos2 (π/(L + 1)) and µ∗ (s, k) =
λ∗ (s, k) − 1 for L = s − k + 2 ∈ {3, . . . , 10}, certified by 80-digit flint.arb ball
arithmetic.
L=s−k+2
3
4
5
6
7
8
9
10

Closed form / minimal polynomial of λ∗

λ∗ (s, k)

µ∗ (s, k)

2
√
(3 + 5)/2 (λ2 − 3λ + 1 = 0)
3
root√of λ3 − 5λ2 + 6λ − 1 = 0
2 + 2 (λ2 − 4λ + 2 = 0)
root √
of λ3 − 6λ2 + 9λ − 1 = 0
(5 + 5)/2 (λ2 − 5λ + 5 = 0)
4 cos2 (π/11)

2.00000000000000
2.61803398874989
3.00000000000000
3.24697960371747
3.41421356237310
3.53208888623796
3.61803398874989
3.68250706566236

1.00000000000000
1.61803398874989
2.00000000000000
2.24697960371747
2.41421356237310
2.53208888623796
2.61803398874989
2.68250706566236


HIGHER-ORDER KATKOVA-VISHNYAKOVA CRITERIA FOR TOTAL POSITIVITY

17

Table 3. Exact-rational sharpness witnesses for Theorem 1.2 evaluated at the symmetric weight pair (α, β) = ( 21 , 12 ) and certified over Q in verify/verify_zero_
float.py using Toeplitz base (24) with η = 10−3 and (k − 2)-fold lift L10−6 (k ≥ 3).
Every witness is strictly TPs−1 with det A[1,s],[1,s] < 0.
(k, s, n) L
(2, 3, 3)
(2, 4, 4)
(2, 5, 5)
(3, 4, 4)
(3, 5, 5)
(3, 6, 6)
(4, 5, 5)
(4, 6, 6)
(5, 6, 6)
(3, 4, 5)

3
4
5
3
4
5
3
4
3
3

b
71/100
62/100
58/100
71/100
62/100
58/100
71/100
62/100
71/100
71/100

min q

R(k−1)
(k−2)

R(k−2) R++

1.983733386
2.601456816
2.972651605
1.983731390
2.601454819
2.972649608
1.983731390
2.601454819
1.983731390
1.983731388

λ∗ (s, k)
2.000000000
2.618033989
3.000000000
2.000000000
2.618033989
3.000000000
2.000000000
2.618033989
2.000000000
2.000000000

min q R

(k−1)

−1
(k−2)

R(k−2) R++

0.9837333862
1.601456816
1.972651605
0.9837323896
1.601455819
1.972650608
0.9837323896
1.601455819
0.9837323896
0.9837323882

µ∗ (s, k)
1.000000000
1.618033989
2.000000000
1.000000000
1.618033989
2.000000000
1.000000000
1.618033989
1.000000000
1.000000000

Table 4. Exact-rational unweighted obstruction witnesses ((α, β) = (0, 0), Theorem 1.3) certified over Q in verify/verify_zero_float.py. This table uses a
simplified rational parameterization tailored to (α, β) = (0, 0) (setting ρ1,1 = ρ3,3 =
1 + 1/K, ρ2,2 = q0 , ρ1,2 = ρ2,1 = ρ2,3 = ρ3,2 = 2, and ρ1,3 = ρ3,1 = 1 + 1/τ0 ,
avoiding the general-exponent square-root tuning of Case 1 in Section 5); higher
orders k ∈ {4, 5} apply positive power-of-10 scalar normalization (preserving all
cross-ratios and minor signs) followed by L10−9 . Every witness is strictly TPk , has
M (k−1) (A) strictly TP, and satisfies det(A) < 0.
(k−1)

(k, n)

Target Λ

Parameters (q0 , K, τ0 )

Exact min Ri,j

M (k−1) (A) TP

det(A)

(3, 4)
(3, 4)
(3, 4)
(4, 5)
(5, 6)

10
100
1000
100
100

(400, 100, 100)
(40000, 1000, 1000)
(4000000, 10000, 10000)
1-step lift (ε = 10−9 )
2-step lift (ε = 10−9 )

399/25 = 15.96000000
39999/250 = 159.9960000
3999999/2500 = 1599.999600
159.9960000 . . .
159.9960000 . . .

Yes
Yes
Yes
Yes
Yes

<0
<0
<0
<0
<0

• OF.form2 implies form1 ([OrderedField F], r, g, µ : F ): if 1 ≤ g and (1 + µ)g ≤ r, then
1 + µg ≤ r.
• OF.gauge cancellation grid ([OrderedField F], pA , pB : N → N → F ): with
gm (i, j) := gaugeFactor pA pB m i j := pA (i, j) · pB (i + m, j + m), if pA > 0, pB > 0, and
m ≥ 1, then (gm (i, j) · gm (i + 1, j + 1))/gm−1 (i + 1, j + 1) = gm+1 (i, j).
• OF.octahedron gauge reduction ([OrderedField F]): if g1 , g2 ≥ 1, gprev > 0,
gnext = g1 g2 /gprev , R1 > g1 , R2 > g2 , Rprev > 0, and Rnext > (R1 − 1)(R2 − 1)/Rprev , then
Rnext /gnext > ((R1 /g1 ) − 1)((R2 /g2 ) − 1)/(Rprev /gprev ).
• OF.theorem1 algebraic engine ([OrderedField F], L : N, c : F , pA , pB : N → N → F ,
R : N → N → N → F ): assuming c > 1, chebU c m > 0 (m + 1 ≤ L), chebU c m > 1
(1 ≤ m ≤ L − 2), pA , pB > 0, gm (i, j) ≥ 1 (m ≥ 1), Form (I)
R1 (i, j) ≥ 1 + (chebU c 2) · g1 (i, j), the level-2 raw octahedron inequality
R2 (i, j) > (R1 (i, j) − 1)(R1 (i + 1, j + 1) − 1)/g0 (i + 1, j + 1), and the higher-level raw
octahedron inequalities Rm+1 (i, j) > (Rm (i, j) − 1)(Rm (i + 1, j + 1) − 1)/Rm−1 (i + 1, j + 1)
(2 ≤ m ≤ L − 2), proves Rm (i, j) > (chebU c m)2 · gm (i, j) for all 2 ≤ m ≤ L − 1 and all


18

LLUIS ERIKSSON

i, j ∈ N. (Although indexed on N2 for notational simplicity, each step at (m + 1, i, j)
accesses only (m, i, j), (m, i + 1, j + 1), and (m − 1, i + 1, j + 1), so every finite p × q
matrix satisfying the hypotheses on valid contiguous indices embeds into N2 by extending
out-of-range values recursively large.)
• desnanot jacobi 3x3, lift det 2 to 3, det4 neg of 3x3 minor gap: universal integer
identities for 3 × 3 Desnanot-Jacobi, 2 × 2 → 3 × 3 lift determinant scaling, and 4 × 4
negativity from m11 m22 < m12 m21 .
• sharpness k3 n4 witness, obstruction 4x4 lambda100 witness, and
boundary s eq k nonstrict witness: kernel-checked integer matrices via decide
certifying the (k, s, n) = (3, 4, 4) sharpness witness at ( 12 , 21 ) (squared Form II
> (198/100)2 and Form I > (98/100)2 ), the 4 × 4 Λ = 100 Dodgson-TP obstruction
witness, and the 3 × 3 boundary zero-determinant witness Abdry .
References
[1] American Institute of Mathematics, AIM Problem Lists: Theory and Applications of Total Positivity, Problem 1.65 (contributed by C. R. Johnson and S. Karp), workshop held July 24 to 28, 2023, http://aimpl.org/
totalpos.
[2] M. Aissen, I. J. Schoenberg, and A. M. Whitney, On the generating functions of totally positive sequences. I, J.
Analyse Math. 2 (1952), pp. 93 to 103.
[3] T. Craven and G. Csordas, Complex zero decreasing sequences, Methods Appl. Anal. 2 (1995), pp. 420 to 441.
[4] T. Craven and G. Csordas, A sufficient condition for strict total positivity of a matrix, Linear and Multilinear
Algebra 45 (1998), pp. 19 to 34.
[5] T. Craven and G. Csordas, Composition theorems, multiplier sequences and complex zero decreasing sequences,
in Value Distribution Theory and Related Topics, Adv. Complex Anal. Appl. 3, Kluwer, Boston, 2004, pp. 131
to 166.
[6] D. K. Dimitrov and J. M. Peña, Almost strict total positivity and a class of Hurwitz polynomials, J. Approx.
Theory 132 (2005), pp. 212 to 223.
[7] A. Edrei, On the generating functions of totally positive sequences. II, J. Analyse Math. 2 (1952), pp. 104 to 109.
[8] S. Fallat, H. Gupta, and C. R. Johnson, Sufficient conditions for total positivity, compounds, and Dodgson
condensation, preprint arXiv:2405.06069 (2024).
[9] S. M. Fallat and C. R. Johnson, Totally Nonnegative Matrices, Princeton Series in Applied Mathematics, Princeton University Press, Princeton, NJ, 2011.
[10] M. Fekete and G. Pólya, Über ein Problem von Laguerre, Rend. Circ. Mat. Palermo 34 (1912), pp. 89 to 120.
[11] S. Fomin and A. Zelevinsky, The Laurent phenomenon, Adv. in Appl. Math. 28 (2002), pp. 119 to 144.
[12] M. Gasca and J. M. Peña, Total positivity and Neville elimination, Linear Algebra Appl. 165 (1992), pp. 25 to
44.
[13] J. I. Hutchinson, On a remarkable class of entire functions, Trans. Amer. Math. Soc. 25 (1923), pp. 325 to 332.
[14] O. M. Katkova and A. M. Vishnyakova, On sufficient conditions for the total positivity and for the multiple
positivity of matrices, Linear Algebra Appl. 416 (2006), pp. 1083 to 1097.
[15] A. Pinkus, Totally Positive Matrices, Cambridge Tracts in Mathematics 181, Cambridge University Press,
Cambridge, 2010.
[16] D. P. Robbins and H. Rumsey, Jr., Determinants and alternating-sign matrices, Adv. in Math. 62 (1986), pp. 169
to 184.
[17] D. E. Speyer, Perfect matchings and the octahedron recurrence, J. Algebraic Combin. 25 (2007), pp. 309 to 348.

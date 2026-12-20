# Sharp Factor-1 Affine-Line Spectral Gaps Across All Prime Powers q >= 3, 3/16-Closure Rigidity, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Across 15 New Prime Powers Down to q = 17 (Including Baer Squares 64, 81, 121), and Sharpened Universal O(1)-Constant Theta(q^{-2}) Breaking

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1NTM6KM2NK81S8VE/](https://airr.science/papers/ARR-2026-1NTM6KM2NK81S8VE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1NTM6KM2NK81S8VE/ARR-2026-1NTM6KM2NK81S8VE-v1.pdf](https://airr.science/papers/ARR-2026-1NTM6KM2NK81S8VE/ARR-2026-1NTM6KM2NK81S8VE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1NTM6KM2NK81S8VE` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, affine-line closure rigidity, spectral gap, finite-group convolution, Baer subplane barrier, exact extremal combinatorics, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.38/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261ntm6km2nk81s8ve.v1](https://n2t.net/ark:/77985/a1arr20261ntm6km2nk81s8ve.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Factor-1 Affine-Line Spectral Gaps Across All Prime Powers q >= 3, 3/16-Closure Rigidity, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Across 15 New Prime Powers Down to q = 17 (Including Baer Squares 64, 81, 121), and Sharpened Universal O(1)-Constant Theta(q^{-2}) Breaking. AIRR.SCIENCE, ARR-2026-1NTM6KM2NK81S8VE (v1). https://airr.science/papers/ARR-2026-1NTM6KM2NK81S8VE/

```bibtex
@article{arr_2026_1ntm6km2nk81s8ve,
  author  = {Lluis Eriksson},
  title   = {{Sharp Factor-1 Affine-Line Spectral Gaps Across All Prime Powers q >= 3, 3/16-Closure Rigidity, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Across 15 New Prime Powers Down to q = 17 (Including Baer Squares 64, 81, 121), and Sharpened Universal O(1)-Constant Theta(q^{-2}) Breaking}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1NTM6KM2NK81S8VE (v1)},
  url     = {https://airr.science/papers/ARR-2026-1NTM6KM2NK81S8VE/},
}
```

## Abstract

For a prime power q = p^e >= 3 and integers n >= d >= 1, let lambda*_q(d, 1) denote the asymptotic maximum fraction of d-dimensional affine subspaces in F_q^n intersecting a subset A in a single point, where a codimension-d affine subspace attains c_q(d, 0) = prod_{i=1}^d (1 - q^{-i}). Recent physical-space closure rigidity and non-square hyperplane-cliff amplification drove exact determination lambda*_q(d, 1) = c_q(d, 0) from q >= 320,000 down to all q >= 125 plus 10 non-square prime powers down to q = 37, leaving 28 prime powers open—stalled by a factor-2 quadratic spectral gap p(z)(1 - p(z)) <= 2 eta_0 and an eta_0 < (sqrt(2) - 1)/4 ~ 0.10355 closure ceiling. We remove both bottlenecks via elementary finite-field injections (zero Fourier analysis, zero black boxes): (1) Universal sharp factor-1 affine-line spectral gaps across all q >= 3 and finite-group convolution laws: for every q >= 4 (odd or even) and every s in F_q \ {0, 1, 2}, pairing s with its reciprocal-dilation companion s' = s/(s - 1) yields an explicit 2-branch injection Phi: G_s x H_{s'} -> B with disjoint first-coordinate domains (H_{s'} cap G_{s'} = empty), proving p_s(z)(1 - p_s(z)) <= 1*|B|/|A|^2 <= 1*eta_0 in six lines of field algebra; at q = 3, a 6-case explicit injection proves p(z)(1 - p(z)) <= 1*eta_0 (sharp to 1 - |A|^{-1} -> 1 on W \ {0}); a 3-line symmetrized finite-group convolution law e_S(U, A) + e_S(A, U) <= 2|S||U cap A| + 2|U \ A||A \ U| (valid in arbitrary non-abelian finite groups) yields the single-scalar factor-1 bound p_s(z)(1 - p_s(z)) <= eps_s(A) for all powers of 2 (q = 2^e >= 4), while Pollard's theorem (and Kneser's theorem for |U \ A| = 1) yields the unsymmetrized tail-sum bound in Z_p. (2) 3/16-affine-line closure rigidity across all q >= 3 and breaking 1/9 at q = 3: tightening the closure preimage count from |A| to min(|A_{z1}|, |A_{z2}|) lifts closure rigidity over 1.81x to eta_0 < 3/16 = 0.1875 with exact L^1 proximity Delta_1(A, C*) <= (r_- + eta_0)/(1 - eta_0), yielding global finite-n stability for all q >= 4, d >= 1 at eta_0 = 187/1000 and lifting q = 3, d >= 2 stability to eta_0 = 79/1000 (finite n, > 36.3x over 1/460) and eta_0 = 223/2000 > 1/9 (asymptotic, > 51.2x over 1/460). (3) Exact determination lambda*_q(d, 1) = c_q(d, 0) across 15 new prime powers down to q = 17: settles q in {17, 27, 29, 31, 32, 41, 43, 47, 59, 61, 64, 79, 81, 97, 121} across every d >= 2, leaving only 13 prime powers open ({3, 4, 5, 7, 8, 9, 11, 13, 16, 19, 23, 25, 49})—settling all q >= 53 (>6,037x below 320,000), all primes >= 29, all 2^e >= 32, three Baer squares below 169 (64, 81, 121, the first Baer squares settled below 169), and q = 17 (>18,823x below 320,000). (4) Sharpened universal O(1)-constant Theta(q^{-2}) breaking: 1/(3 q^2) for all q >= 17 (d >= 2, purely analytic for all real s = sqrt(q) >= 5) and all q >= 11 (d >= 3); 1/(4 q^2) for q >= 11 (d >= 2); 1/(11 q^2) for q >= 7 (d >= 2); 1/(6 q^2) for q >= 7 (d >= 3); and 1/(13 q^2) for q = 3 and all q >= 5 (d >= 3, first B_cut breaking of q = 5). All 24 core theorems are verified in zero-dependency Lean 4.31.0 (0 sorry, 0 Classical.choice) and dual AST-audited zero-float stdlib Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-1NTM6KM2NK81S8VE v1 [Combinatorics] 7 Dec 2026

Sharp Factor-1 Affine-Line Spectral Gaps Across All
3
Prime Powers q ≥ 3, 16
-Closure Rigidity, Exact
Determination λ∗q (d, 1) = cq (d, 0) Across 15 New Prime
Powers Down to q = 17 (Including Baer Squares
64, 81, 121), and Sharpened Universal O(1)-Constant
Θ(q −2) Breaking
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
For a prime power q = p ≥ 3 and integers n ≥ d ≥ 1, let λ∗q (n, d, 1, A) denote the fraction
of d-dimensional affine subspaces (d-flats) F ⊆ Fnq satisfying |F ∩ A| = 1, and let λ∗q (d, 1) :=
Qd
limn→∞ maxA⊆Fnq λ∗q (n, d, 1, A). A codimension-d affine subspace attains cq (d, 0) := i=1 (1 −
q −i ). Recent physical-space closure rigidity [7] and non-square hyperplane-cliff amplification [8] drove the exact determination λ∗q (d, 1) = cq (d, 0) from q ≥ 320,000 [5] down to all q ≥
125 plus 10 non-square prime powers down to q = 37, leaving 28 prime
powers open—stalled
√
2−1
by a factor-2 quadratic spectral gap p(z)(1 − p(z)) ≤ 2η0 and an η0 < 4 ≈ 0.10355 closure
ceiling. In this paper we remove both bottlenecks via elementary finite-field injections (zero
Fourier analysis, zero black boxes):
e

(1) Universal sharp factor-1 affine-line spectral gaps across all q ≥ 3 and finite-group convolution laws: For every q ≥ 4 (odd or even) and every s ∈ Fq \ {0, 1, 2}, pairing s with its
s
reciprocal-dilation companion s′ := s−1
∈ Fq \ {0, 1, s} yields a 2-branch explicit injection Φ : Gs × Hs′ ,→ B with disjoint first-coordinate domains (Hs′ ∩ Gs′ = ∅), proving
ps (z)(1 − ps (z)) ≤ 1 · |B|/|A|2 ≤ 1 · η0 in six lines of field algebra. At q = 3, an explicit
6-case injection Ψ : G × H ,→ B proves p(z)(1 − p(z)) ≤ 1 · η0 (asymptotically sharp to
1 − |A|−1 → 1 on W \ {0}). In addition, a 3-line symmetrized finite-group convolution inequality eS (U, A)+eS (A, U ) ≤ 2|S||U ∩A|+2|U \A||A\U | (valid in arbitrary non-abelian finite groups) yields the single-scalar sharp factor-1 bound ps (z)(1−ps (z)) ≤ 1·εs (A) across
all powers of 2 (q = 2e ≥ 4), while Pollard’s theorem [12] (and Kneser’s theorem [10] for
|U \A| = 1) yields the unsymmetrized tail-sum bound eS (U, A) ≤ |S||U ∩A|+|U \A||A\U |
in prime cyclic groups Zp .
3
(2) 16
-affine-line closure rigidity across all q ≥ 3 and breaking 19 at q = 3: Tightening the
closure preimage count from |A| to min(|Az1 |, |Az2 |)
yields ps0 ((1−t)z1 +tz2 ) ≥ r+ −2r− >
√
3
= 0.1875 (over 1.81× above 2−1
and 12.3× above Fourier rigidity
r− ⇐⇒ η0 < 16
4
r− +η0
1
187
1
∗
66 ), with exact L proximity ∆1 (A, C ) ≤ 1−η0 . At η0 = 1000 , this yields global finite-n
79
stability across all q ≥ 4, d ≥ 1; at q = 3, d ≥ 2, it lifts stability to η0 = 1000
(finite n,
223
1
1
1
> 36.3× over 460 ) and η0 = 2000 > 9 (asymptotic, > 51.2× over 460 ).

(3) Exact determination λ∗q (d, 1) = cq (d, 0) across 15 new prime powers down to q = 17 (in187
cluding Baer squares 64, 81, 121): Combining Theorem 2 at η0 = 1000
with the amplified
tail cutoff Bcut (q) settles q ∈ {17, 27, 29, 31, 32, 41, 43, 47, 59, 61, 64, 79, 81, 97, 121} across
every d ≥ 2, leaving only 13 prime powers open in all of mathematics ({3, 4, 5, 7, 8, 9, 11,

1


13, 16, 19, 23, 25, 49})—settling every prime power q ≥ 53 (> 6,037× below 320,000), every prime p ≥ 29, every power of 2 with q ≥ 32, three Baer squares below 169 (64, 81, 121,
the first Baer squares settled below 169), and q = 17 (> 18,823× below 320,000).
(4) Sharpened universal O(1)-constant Θ(q −2 ) breaking: supd≥2 λ∗q (d, 1) ≤ 1 − 1q − 3q12 for all
√
q ≥ 17 (proved purely analytically for all real s = q ≥ 5), ≤ 1 − 1q − 4q12 for all q ≥ 11
1
(d ≥ 2), ≤ 1 − 1q − 3q12 for all q ≥ 11 (d ≥ 3), ≤ 1 − 1q − 11q
2 for all q ≥ 7 (d ≥ 2),
1
1
1
1
≤ 1 − q − 6q2 for all q ≥ 7 (d ≥ 3), and ≤ 1 − q − 13q2 for q = 3 and all q ≥ 5 (d ≥ 3,
first Bcut breaking of q = 5).
All 24 core algebraic, polymorphic OrderedCommRing, and rational-certificate theorems are formally verified in zero-dependency Lean 4.31.0 (0 sorry, 0 warnings, 0 Classical.choice),
independently cross-checked by dual AST-audited zero-float stdlib Python verifiers.

1

Introduction and Main Results

For a prime power q = pe ≥ 3 and integers n ≥ d ≥ 1, let Aff q (n, d) be the set of all d-dimensional
affine subspaces (d-flats) in Fnq . For a subset A ⊆ Fnq , define the single-hit d-flat density
λ∗q (n, d, 1, A) :=

{F ∈ Aff q (n, d) : |F ∩ A| = 1}
,
|Aff q (n, d)|

λ∗q (d, 1) := lim maxn λ∗q (n, d, 1, A).
n→∞ A⊆Fq

When A is a codimension-d affine subspace, every d-flat F whose direction space is transverse to
Q
−(n−j) ) →
A meets A in a unique point, giving λ∗q (n, d, 1, A) = p1 (n, d) := cq (d, 0)/ d−1
j=0 (1 − q
Qd
cq (d, 0) := i=1 (1 − q −i ) as n → ∞. The Bose–Burton theorem [1] (and Jamison [9] / Brouwer–
Schrijver [2] for affine blocking sets) establishes the universal ceiling 1− 1q , while the true extremal
and cq (∞, 0) = 1 − 1q − q12 + O(q −5 ).
threshold lies Θ(q −2 ) below 1 − 1q since cq (2, 0) = 1 − 1q − q−1
q3
A rapid progression of work—first via Fourier-analytic full-line rigidity (q ≥ 320,000 [5],
then q ≥ 4,900 odd / 7,396 all [6]), then via physical-space affine-line closure rigidity (q ≥
157 [7]), and most recently via non-square hyperplane-cliff amplification and the amplified tail
cutoff Bcut (q) [8]—settled exact determination λ∗q (d, 1) = cq (d, 0) for every q ≥ 125 together with
10 non-square prime powers down to q = 37, leaving exactly 28 prime powers open:
{3, 4, 5, 7, 8, 9, 11, 13, 16, 17, 19, 23, 25, 27, 29, 31, 32, 41, 43, 47, 49, 59, 61, 64, 79, 81, 97, 121}.
Two elementary bottlenecks held the closure defect threshold η0 at

√

2−1
≈ 0.10355:
4

(i) The off-diagonal two-step bound ps (z)(1 − ps′ (z)) ≤ 2η0 in [7] counted two potentially overlapping bad events in B, losing a factor of 2;
(ii) The affine-closure lemma in [7] bounded the preimage multiplicity of (x1 , x2 ) 7→ (1−t)x1 +tx2
−1
on Az1 × Az2 by |A| rather than min(|Az1 |, |Az2 |), losing a factor of r+
.
In this paper we resolve both bottlenecks in full generality across all prime powers q ≥ 3.
The key discovery for q ≥ 4 is astonishingly short: for any scalar s ∈ Fq \ {0, 1, 2}, choosing
s
the exact companion scalar s′ := s−1
makes 1 − s′ = (1 − s)−1 , so x 7→ w := (1 − s)x + sz is
∼
a bijection Gs −
→ Gs′ forcing ps (z) = ps′ (z) and separating the two bad events into the disjoint
first-coordinate regions Hs′ × Gs and Gs′ × A inside B! Combined with a 6-case injection at q = 3
3
and the sharpened preimage-count closure bound, this boosts η0 all the way to 16
= 0.1875,
settles 15 more prime powers down to q = 17 (including the Baer squares 64, 81, 121 and every
power of 2 with q ≥ 32), slashes the remaining open prime powers across all of mathematics to
13, and halves (or better) every universal O(1)-constant Θ(q −2 ) bound.

2


1.1

Statements of the Main Theorems

Throughout, for a, b ∈ Fnq write ℓ(a, b) := {(1 − t)a + tb : t ∈ Fq } for the affine span of a and b,
and for a nonempty set A ⊆ Fnq of density α := |A|/q n , write
ps (z) :=


1 X
1A (1−s)x+sz ,
|A| x∈A

B := (a, b) ∈ A2 : ∃ t ∈ Fq \{0, 1}, (1−t)a+tb ∈
/ A , (1)


and Bs := {(a, b) ∈ A2 : (1 − s)a + sb ∈
/ A} with εs (A) := |Bs |/|A|2 . By the zero-error
pair conversion [7, Lemma 1(i)] (thm2_mu_line_zero_error), µline (A) ≥ (1 − η0 )α2 implies
Q
−(n−j) ) → c (d, 0).
|B| ≤ η0 |A|2 with zero q −n error. Also write p1 (n, d) := cq (d, 0)/ d−1
q
j=0 (1 − q
Theorem 1 (Universal Sharp Factor-1 Affine-Line Spectral Gaps and Finite-Group Convolution
Laws). Let q ≥ 3 be a prime power, let n ≥ 1, and let A ⊆ Fnq be nonempty.
(a) All prime powers q ≥ 4 (odd and even) via a 2-branch explicit injection: For every s ∈
Fq \ {0, 1, 2} (a set of size q − 2 ≥ 2 when 2 = 0 in Fq and q − 3 ≥ 2 when q ≥ 5 is odd),
s
set s′ := s−1
∈ Fq \ {0, 1, s}. For every z ∈ Fnq , defining Gs := {x ∈ A : (1 − s)x + sz ∈ A},
Gs′ := {w ∈ A : (1 − s′ )w + s′ z ∈ A}, and Hs′ := A \ Gs′ , the map x 7→ w := (1 − s)x + sz is
∼
a bijection Gs −
→ Gs′ (so ps (z) = ps′ (z)), and the 2-branch map Φ : Gs × Hs′ → B given by
(
′

Φ(x, x ) :=

(x′ , x) ∈ Hs′ × Gs
(w, m) ∈ Gs′ × A

−1 ′
x + s−1
/ A,
if m := s−2
s−2 x ∈
if m ∈ A

(2)

is injective into B. Consequently,
ps (z) 1 − ps (z) ≤


|B|
≤ 1 · η0
|A|2

∀ z ∈ Fnq

(3)

whenever µline (A) ≥ (1 − η0 )α2 .
(b) Ternary field q = 3 via an explicit 6-case injection: For every nonempty A ⊆ Fn3 and every
z ∈ Fn3 , shifting z = 0 and setting G := {x ∈ A : −x ∈ A}, H := A \ G, u := −x − y,
and v := x − y, the 6-branch map Ψ : G × H → B defined piecewise on G × H by (x, y)
(u ∈
/ A), (y, −x) (u ∈ A, v ∈
/ A), (u, v) (u, v ∈ H), (u, v) (u, v ∈ G), (−x, −u) (u ∈ G, v ∈
H), and (−v, x) (u ∈ H, v ∈ G) has pairwise-disjoint invertible branches in B, proving
p(z)(1 − p(z)) ≤ |B|/|A|2 ≤ 1 · η0 . On punctured subspaces A = W \ {0} (|W | = 3k ≥ 3)
at z ∈ A, p(z)(1 − p(z))/(|B|/|A|2 ) = 1 − |A|−1 → 1, proving constant 1 is asymptotically
sharp; for q = 4, an explicit 10-point witness in F24 attains ps (z)(1 − ps (z))/(|B|/|A|2 ) = 65 .
(c) Symmetrized finite-group convolution law and single-scalar / prime-order sharpenings: For
any finite group Γ (not necessarily abelian) and any subsets U, A, S ⊆ Γ, letting eS (U, A) :=
|{(u, s) ∈ U × S : us ∈ A}|,
eS (U, A) + eS (A, U ) ≤ 2|S| · |U ∩ A| + 2|U \ A| · |A \ U |.

(4)

In every characteristic-2 field F2e (q = 2e ≥ 4), S = sA satisfies −S = S, so (4) yields
the single-scalar sharp factor-1 bound ps (z)(1 − ps (z)) ≤ 1 · εs (A) for every s ∈ Fq \ {0, 1}
(asymptotically sharp to 1 − |A|−1 → 1 on W \ {0}). Moreover, in every prime cyclic
group Γ = Zp (via Pollard’s theorem [12]), and in every finite abelian group Γ whenever
|U \ A| = 1 or |A \ U | = 1 (via Kneser’s theorem [10]), the unsymmetrized tail-sum inequality
eS (U, A) ≤ |S||U ∩ A| + |U \ A||A \ U | holds.
3
-Affine-Line Closure Rigidity Across All q ≥ 3 and Breaking 19 at q = 3). Let q ≥ 3
Theorem 2 ( 16
be a prime power, let n ≥ 1, and let A ⊆ Fnq be nonempty of density α with µline (A) ≥ (1 − η0 )α2
3
for some 0 < η0 < 16
= 0.1875. Fix any single scalar s0 ∈ Fq \ {0, 1, 2} if q ≥ 4 (or s0 = 2 if

3


√

0
q = 3), set r± := 1± 1−4η
(r+ + r− = 1, r+ r− = η0 ), and define C ∗ := {z ∈ Fnq : ps0 (z) ≥ r+ }.
2
Then C ∗ is a nonempty exact Fq -affine subspace of Fnq obeying the sharp L1 proximity bounds

∆1 (A, C ∗ ) :=

|A△C ∗ |
r− + η0
,
≤
∗
|C |
1 − η0

|C ∗ \ A|
r−
,
≤
∗
|C |
1 − η0

r+ ≤

|A|
1
.
≤
∗
|C |
r+

(5)

In particular:
187
3
(a) All prime powers q ≥ 4 at η0 = 1000
< 16
: ∆1 (A, C ∗ ) ≤ 0.5363 < 0.5655 < 32 (2cq (d, 0) − 1),
and for every d ≥ 1 and every finite n ≥ d, λ∗q (n, d, 1, A) ≤ p1 (n, d) (with global finite-n L1
stability [6, Theorem 1] when codim(C ∗ ) = d).

(b) Ternary field q = 3 breaking 91 asymptotically: For every d ≥ 2, λ∗3 (n, d, 1, A) ≤ p1 (n, d) holds
79
1
for every finite n ≥ d whenever η0 ≤ 1000
(∆1 ≤ 0.1797 < 0.1803, a 36.3× lift over 460
in [6]),
223
1
and asymptotically as n → ∞ whenever η0 ≤ 2000 = 0.1115 > 9 (∆1 ≤ 0.2694 < 0.2705, a
1
51.29× lift over 460
).
Theorem 3 (Exact Determination Across 15 New Prime Powers Down to q = 17, Including Baer
Squares 64, 81, 121). For every finite dimension d ≥ 2 and every prime power
q ∈ {17, 27, 29, 31, 32, 41, 43, 47, 59, 61, 64, 79, 81, 97, 121},
we have exact determination λ∗q (d, 1) = cq (d, 0) =
stability. Combined with [7, 8], this settles:

i=1 (1 − q

Qd

(6)

−i ) with global quantitative L1

• every prime power q ≥ 53 (> 6,037× below [5] and 2.36× below [8]);
• every prime p ≥ 29, plus p = 17 (> 18,823× below 320,000);
• every power of 2 with q ≥ 32 (q = 2e , e ≥ 5);
• three Baer squares below 169 (q = 64 = 82 , q = 81 = 92 , and q = 121 = 112 ), the first Baer
squares settled below 169;
leaving only 13 prime powers open: {3, 4, 5, 7, 8, 9, 11, 13, 16, 19, 23, 25, 49}.
Theorem 4 (Sharpened Universal O(1)-Constant Θ(q −2 ) Breaking). Applying Theorem 2(a) at
187
η0 = 1000
yields the following unconditional universal bounds:
√
√
q
(a) Analytic 3q12 for all q ≥ 17, d ≥ 2: Using standard B2 (q) and t = 6 for all real s = q ≥ 5
(formally verified in polymorphic OrderedCommRing) together with Bcut (q) for q ∈ {19, 23}
and Theorem 3 at q = 17,
sup λ∗q (d, 1) ≤ 1 −
d≥2

1
1
− 2
q 3q

∀ q ≥ 17.

(b) Small-q Bcut (q) hierarchy:
1
1
− 2
q 4q
d≥2
1
1
sup λ∗q (d, 1) ≤ 1 − −
q 11q 2
d≥2
sup λ∗q (d, 1) ≤ 1 −

∀ q ≥ 11,
∀ q ≥ 7,

1
1
− 2
q 3q
d≥3
1
1
sup λ∗q (d, 1) ≤ 1 − − 2
q 6q
d≥3
sup λ∗q (d, 1) ≤ 1 −

∀ q ≥ 11,
∀ q ≥ 7,

and for q = 3 (via [4, Theorem 5(a)]) and every prime power q ≥ 5 (first Bcut breaking of
q = 5),
1
1
sup λ∗q (d, 1) ≤ 1 − −
∀ q ∈ {3} ∪ {q ≥ 5}.
2
q
13q
d≥3
3
Figure 1 summarizes the factor-1 spectral gap and 16
closure lift (Theorem 1–2), the 15 newly
settled prime powers down to q = 17 (Theorem 3), and the sharpened O(1)-constant breaking
hierarchy (Theorem 4).

4


(a) Sharp Factor-1 Gap & Closure
223
q = 3: 2000
> 19

Prior (´ = 0:1035, all < 1)
New odd non-square (´ = 0:187)
Baer squares (64; 81; 121)
0

1

1
66

0.4

3
16

p

0.2

¡1

2
4

Factor-1 forbidden band (r ¡ ; r )
p
r § = § ¡ ´ (all q ¸ 3)
Prior factor-2 gap (2´ )

1

Min Case-2 drop-to-gap ratio

0

187
q ¸ 4: 1000

0.6

1.5

1.0

0.5

+

1
2

4 0

0

0.05

0.10

0.15

Full-line defect ´

0.20

0.25

0.0

0

10
8
6
4
2
0

5

17
27
29
31
32
41
43
47
59
61
64
79
81
97
12
1

1

0.0
0.00

New d ¸ 2 (´ = 0:187)
New d ¸ 3 (incl. q = 5!)
C = 3 (q ¸ 17 d ¸ 2; q ¸ 11 d ¸ 3)
C = 4 (q ¸ 11 d ¸ 2)
C = 6 (q ¸ 7 d ¸ 3)
C = 11 (q ¸ 7 d ¸ 2)
C = 13 (q ¸ 5 d ¸ 3)

12

Effective constant C in 1 ¡ q ¡ Cq

2.0

14

Power of 2 (q = 32)
Smallest exact (q = 17)
2

0

0.8

Coverage score ps (z)

(c) Sharpened Universal O(1) Breaking

(b) 15 New Exact Prime Powers (13 Open Left)

3
16

1.0

7

15 newly settled prime powers q

0

8

9

11

13

16

17

Small prime powers q

19

23

25

49

Figure 1: Summary of the main results. (a) Sharp factor-1 spectral gap ps0 (z)(1 − ps0 (z)) ≤ η0
1
across all q ≥ 3 (Theorem 1) versus the prior factor-2 curve [7], showing the closure lift from 66
√

3
(Fourier) and 2−1
≈ 0.1036 to 16
= 0.1875 (Theorem 2), together with the q = 3 asymptotic
4
223
1
threshold 2000 > 9 . (b) Minimum Case 2 drop-to-gap safety margins across all 15 newly settled
prime powers (Theorem 3), lifting every case from < 1 (prior η0 = 0.1035) to > 1 (η0 = 0.187),
including Baer squares 64, 81, 121 and q = 17, 32. (c) Sharpened universal O(1)-constant Θ(q −2 )
breaking (Theorem 4), including the first Bcut breaking of q = 5 (d ≥ 3) and q = 7, 8, 9 (d ≥ 2).

2

Proof of Theorem 1: Sharp Factor-1 Spectral Gaps and Group
Convolution Laws

Proof of Theorem 1(a) (q ≥ 4, 2-branch explicit injection). Fix any prime power q ≥ 4, any z ∈
Fnq , and any s ∈ Fq \ {0, 1, 2}. Note that such an s always exists: if char(Fq ) = 2 then 2 = 0 and
|Fq \ {0, 1, 2}| = q − 2 ≥ 2; if char(Fq ) is odd then q ≥ 5 and |Fq \ {0, 1, 2}| = q − 3 ≥ 2. Since
s ̸= 1 and s ̸= 2, both (s − 1)−1 and (s − 2)−1 exist in F×
q . Set
s′ :=

s
∈ Fq .
s−1

Clearly s′ ̸= 0 (since s ̸= 0), s′ ̸= 1 (since s ̸= s − 1), and s′ ̸= s (since s(s − 2) ̸= 0). Moreover,
1 − s′ = 1 −

s
−1
=
= (1 − s)−1 ,
s−1
s−1

and for every x ∈ Fnq , setting w := (1 − s)x + sz, direct expansion yields
′

′

−1

(1 − s )w + s z = (1 − s)

s
(1 − s)x + sz +
z =x+
s−1


s
s
+
z = x.
1−s s−1


Thus x ∈ A and w ∈ A hold if and only if w ∈ A and (1 − s′ )w + s′ z ∈ A, so x 7→ w is a
∼
bijection Gs −
→ Gs′ (CommRing.thm1a_companion_scalar_identities). In particular, |Gs | =
|Gs′ |, hence ps (z) = ps′ (z), and w ∈ Gs′ for every x ∈ Gs .
Now take any (x, x′ ) ∈ Gs × Hs′ , so x ∈ A, w = (1 − s)x + sz ∈ Gs′ ⊆ A, x′ ∈ A, and
y := (1 − s′ )x′ + s′ z ∈
/ A. Define
m :=

−1 ′ s − 1
x +
x.
s−2
s−2

Its affine weights sum to −1+(s−1)
= 1, and neither equals 0 or 1 (since s ̸= 1). Furthermore,
s−2

s−2
1
−1 ′
1
m+
w=
x +x+
(1 − s)x + sz = (1 − s′ )x′ + s′ z = y ∈
/ A,
s−1
s−1
s−1
s−1

5


1
where the affine weights s−2
s−1 and s−1 sum to 1 and lie in Fq \ {0, 1} (since s ̸= 2). All five
characteristic-free ring identities above are formally verified in CommRing.thm1a_companion_
scalar_identities.
Define Φ : Gs × Hs′ → A2 by (2):

• Branch 1 (m ∈
/ A): Φ(x, x′ ) = (x′ , x). Since x′ ∈ Hs′ ⊆ A, x ∈ Gs ⊆ A, and m ∈ ℓ(x′ , x) \ A,
′
we have (x , x) ∈ B ∩ (Hs′ × Gs ).
• Branch 2 (m ∈ A): Φ(x, x′ ) = (w, m). Since w ∈ Gs′ ⊆ A, m ∈ A, and y ∈ ℓ(w, m) \ A, we
have (w, m) ∈ B ∩ (Gs′ × A).
Because Hs′ ∩ Gs′ = ∅, the first coordinates of Branch 1 and Branch 2 are completely disjoint!
Branch 1 is manifestly injective ((a, b) 7→ (b, a)), and Branch 2 is inverted explicitly via
x = (1 − s′ )w + s′ z,

x′ = (s − 1)x − (s − 2)m.

Hence Φ : Gs × Hs′ ,→ B is injective, giving
ps (z) 1 − ps (z) |A|2 = ps (z) 1 − ps′ (z) |A|2 = |Gs | · |Hs′ | ≤ |B| ≤ η0 |A|2 ,


which proves (3).
Proof of Theorem 1(b) (q = 3, 6-case explicit injection). Translate z = 0, so p(0) = |G|/|A| with
G := {x ∈ A : −x ∈ A}, H := A \ G = {y ∈ A : −y ∈
/ A}, and B = {(a, b) ∈ A2 : −a − b ∈
/ A}.
Partition B into the four disjoint quadrants BGH , BHG , BHH , BGG . For any (x, y) ∈ G × H, set
u := −x − y and v := x − y. Since char(F3 ) = 3, direct ring arithmetic (CommRing.thm1b_f3_
six_case_identities) gives
−u − v = −y,
(−x) − (−u) = v,

u − v = x,
−(−v) − x = −y,

−(−x) − (−u) = −y,
(−v) − x = −u.

Define Ψ : G × H → B across the six exhaustive, mutually exclusive cases:
1. u ∈
/ A: Ψ(x, y) := (x, y) ∈ BGH (since −x − y = u ∈
/ A); inverse (a, b) 7→ (a, b).
2. u ∈ A, v ∈
/ A: Ψ(x, y) := (y, −x) ∈ BHG (since −y − (−x) = v ∈
/ A and −x ∈ G); inverse
(a, b) 7→ (−b, a).
3. u ∈ H, v ∈ H: Ψ(x, y) := (u, v) ∈ BHH (since −u − v = −y ∈
/ A); inverse x = a − b, y = a + b.
4. u ∈ G, v ∈ G: Ψ(x, y) := (u, v) ∈ BGG (here a − b = u − v = x ∈ G); inverse x = a − b,
y = a + b.
5. u ∈ G, v ∈ H: Ψ(x, y) := (−x, −u) ∈ BGG (since −x, −u ∈ G, −(−x) − (−u) = −y ∈
/ A, and
a − b = v ∈ H); inverse x = −a, y = a + b.
6. u ∈ H, v ∈ G: Ψ(x, y) := (−v, x) ∈ BGG (since −v, x ∈ G, −(−v) − x = −y ∈
/ A, and
a − b = −u ∈
/ A because u ∈ H!); inverse x = b, y = a + b.
Branches 1–3 land in distinct quadrants BGH , BHG , BHH , while Branches 4–6 all land in BGG
with a−b lying respectively in the three pairwise-disjoint sets G, H, and Fn3 \A. Thus all six images
are pairwise disjoint and each branch is invertible, yielding |G| · |H| ≤ |B|, i.e. p(0)(1 − p(0)) ≤
|B|/|A|2 ≤ η0 .
For sharpness, on A = W \ {0} (W ≤ Fn3 , |W | = 3k ≥ 3) at any z ∈ A, −x − z =
0 ⇐⇒ x = −z ∈ A fails for a unique x ∈ A, so p(z)(1 − p(z)) = |A|−1
, while B =
|A|2
−1
2
{(a, −a) : a ∈ A} has |B| = |A|, giving ratio 1 − |A| → 1. Over F4 , the explicit 10-point
set A = {(0, 1), (0, 2), (1, 0), (1, 1), (1, 2), (1, 3), (2, 0), (2, 1), (3, 1), (3, 3)} verified in verify_zero_
float.py attains ps (z)(1 − ps (z))/(|B|/|A|2 ) = 65 .
6


Proof of Theorem 1(c) (Finite-group convolution laws). Let Γ be any finite group and U, A, S ⊆
Γ. Set T := Γ \ S, K := U ∩ A, W := U ∪ A, P := U \ A, and Q := A \ U . Expanding U = K ⊔ P
and A = K ⊔ Q gives the exact decomposition
eT (U, A) + eT (A, U ) = eT (K, W ) + eT (W, K) + eT (P, Q) + eT (Q, P ).


For every k ∈ K, |(kT ) ∩ W | ≥ |kT | + |W | − |Γ| = |W | + |T | − |Γ|, and likewise |W ∩ (kT −1 )| ≥
|W | + |T | − |Γ|. Summing over k ∈ K and dropping eT (P, Q) + eT (Q, P ) ≥ 0 gives eT (U, A) +
eT (A, U ) ≥ 2|K|(|W | + |T | − |Γ|), which is algebraically identical to (4) (thm1c_symmetrized_
group_conv_equivalence). In Fn2e (q = 2e ≥ 4), shifting z = 0 and setting U := (1 − s)A and
S := sA, characteristic 2 forces −S = S, so eS (A, U ) = e−S (U, A) = eS (U, A) = |A|2 − |Bs |.
Dividing (4) by 2 gives |A|2 − |Bs | ≤ |A| · |K| + (|A| − |K|)2 , which rearranges identically to
|K|(|A| − |K|) ≤ |Bs | (thm1c_char2_single_scalar_factor1), i.e. ps (0)(1 − ps (0)) ≤ 1 · εs (A)
(sharp to 1 − |A|−1 → 1 on W \ {0}).
Finally, for any finite abelian group Γ and U, A, S ⊆ Γ, setting V := −S, rA,V (x) := |{(a, v) ∈
A×V : a+v = x}|, Q := A\U , q ′ := |Q|, and P := U \A, writing eS (U, A) = eS (A\Q, A)+eS (P, A)
P
and eS (A \ Q, A) = |S|(|A| − q ′ ) − k∈A\Q (|V | − rA,V (k)) shows that eS (U, A) ≤ |S||K| + |P ||Q|
for all U is equivalent to
X
a∈Q

rA,V (a) +

X

min rA,V (p), q ′ ≥ q ′ |V |


∀ Q ⊆ A.

p∈Ac

If q ′ ≥ |V | or q ′ = 0, this is immediate from p∈Ac rA,V (p) = a∈A (|V | − rA,V (a)). If 1 ≤
q ′ ≤ min(|A|, |V |) and Γ = Zp is prime cyclic: when |A| + |V | − q ′ ≥ p, every x ∈ Zp has
rA,V (x) ≥ |A| + |V | − p ≥ q ′ so the LHS is at least q ′ (|A| + |V | − p) + (p − |A|)q ′ = q ′ |V |;
P
when |A| + |V | − q ′ ≤ p, Pollard’s theorem [12] gives x∈Zp min(rA,V (x), q ′ ) ≥ q ′ (|A| + |V | − q ′ ),
P
and bounding k∈A\Q min(rA,V (k), q ′ ) ≤ q ′ (|A| − q ′ ) and min(rA,V (a), q ′ ) ≤ rA,V (a) on Q yields
q ′ |V | (thm1c_pollard_prime_reduction). For general finite abelian Γ and q ′ = 1 (Q = {a0 }),
let V0 := {v ∈ V : a0 − v ∈
/ A} (|V0 | = |V | − rA,V (a0 )). If V0 = ∅, then rA,V (a0 ) = |V |
and the inequality holds immediately; otherwise V0 ̸= ∅ and we set H := Stab(A + V0 ). Since
a0 ∈ A\(A+V0 ) and A+V0 is H-invariant, (a0 +H)∩(A+V0 ) = ∅, so |A+H| ≥ |H|+|A∩(A+V0 )|;
Kneser’s theorem [10] then gives |(A + V ) \ A| ≥ |(A + V0 ) \ A| = |A + V0 | − |A ∩ (A + V0 )| ≥
|A + H| + |V0 + H| − |H| − |A ∩ (A + V0 )| ≥ |V0 |, establishing the case |Q| = 1 (and by symmetry
|P | = 1).
P

P

3

3
Proof of Theorem 2: 16
-Closure Rigidity Across All q ≥ 3

Lemma 1 (Sharpened Preimage-Count Closure Bound). Let q ≥ 3, n ≥ 1, and A ⊆ Fnq be
nonempty with |B| ≤ η0 |A|2 . Fix s0 , t ∈ Fq \ {0, 1}, z1 , z2 ∈ Fnq with min(ps0 (z1 ), ps0 (z2 )) > 0,
and set z3 := (1 − t)z1 + tz2 . Then
ps0 (z3 ) ≥ max ps0 (z1 ), ps0 (z2 ) −


2η0
.
min ps0 (z1 ), ps0 (z2 )

(7)

Proof. For each z ∈ Fnq , write Az := {x ∈ A : (1 − s0 )x + s0 z ∈ A}, so |Az | = ps0 (z)|A|. Assume
without loss of generality that 0 < |Az1 | ≤ |Az2 |. For (x1 , x2 ) ∈ Az1 ×Az2 , set w := (1−t)x1 +tx2 ,
ui := (1 − s0 )xi + s0 zi ∈ A (i = 1, 2), and y := (1 − s0 )w + s0 z3 = (1 − t)u1 + tu2 . The event
{w ∈
/ A} occurs for at most |B| ≤ η0 |A|2 pairs (x1 , x2 ) ∈ Az1 × Az2 , and since (x1 , x2 ) 7→ (u1 , u2 )
is injective (1 − s0 ̸= 0), the event {y ∈
/ A} also occurs for at most |B| ≤ η0 |A|2 pairs. Thus
at least |Az1 | · |Az2 | − 2η0 |A|2 pairs (x1 , x2 ) ∈ Az1 × Az2 yield w ∈ Az3 . Crucially, for any fixed
w ∈ Az3 and any x1 ∈ Az1 , the relation (1 − t)x1 + tx2 = w uniquely determines x2 ∈ Az2 (as
t ̸= 0), so each w ∈ Az3 has at most |Az1 | preimages in Az1 × Az2 ! Therefore
|Az3 | · |Az1 | ≥ |Az1 | · |Az2 | − 2η0 |A|2 ,
and dividing by |Az1 | · |A| = ps0 (z1 )|A|2 gives (7).
7


Remark 1 (Factor-2 lift as a bonus). Even under the weaker factor-2
spectral gap p(z)(1−p(z)) ≤
√
2−1
2η0 of [7], Lemma 1 immediately lifts the closure threshold from 4 ≈ 0.10355 to 19 ≈ 0.11111
1
0
(thm2_exact_3_16_and_1_9_thresholds), because r+ − 2η
r+ = r+ − r− > r− ⇐⇒ r− < 3 ⇐⇒
2η0 < 92 .
3
Proof of Theorem 2. Assume 0 < η0 < 16
, and fix s0 ∈ Fq \ {0, 1, 2} (q ≥ 4) or s0 = 2
/ (r− , r+ )
(q = 3). By Theorem 1(a)–(b), ps0 (z)(1 − ps0 (z)) ≤ η0 for every z ∈ Fnq , so ps0 (z) ∈
√

3
0
where r± = 1± 1−4η
(r+ + r− = 1, r+ r− = η0 , and r− < 14 since η0 < 16
, verified in
2
thm2_exact_3_16_and_1_9_thresholds).
Nonemptiness and exact Fq -affine closure. Write ain := |A ∩ C ∗ |, aout := |A \ C ∗ |, and
P
cout := |C ∗ \A|. Since z∈A (1−ps0 (z)) = |Bs0 |/|A| ≤ |B|/|A| ≤ η0 |A| and 1−ps0 (z) ≥ 1−r− = r+
on A \ C ∗ , we obtain

r+ aout ≤

X

(1 − ps0 (z)) ≤ η0 |A| =⇒ aout ≤

z∈A\C ∗

η0
|A| = r− |A| < |A|,
r+

so ain ≥ r+ |A| > 0 and C ∗ ̸= ∅. For any z1 , z2 ∈ C ∗ and any t ∈ Fq \ {0, 1}, Lemma 1 yields
ps0 (1 − t)z1 + tz2 ≥ r+ −


2η0
= r+ − 2r− = 1 − 3r− > r−
r+

(since r− < 41 ). By the spectral gap ps0 (z) ∈
/ (r− , r+ ), this forces ps0 ((1 − t)z1 + tz2 ) ≥ r+ , i.e.
∗
(1 − t)z1 + tz2 ∈ C . Because t ∈ Fq \ {0, 1} is arbitrary, C ∗ is an exact Fq -affine subspace of Fnq .
P
Sharp L1 proximity bounds (5). From z∈A∩C ∗ (1 − ps0 (z)) ≤ η0 |A| − r+ aout , we have
P
P
P
ps0 (z) is at least z∈A∩C ∗ ps0 (z)+
z∈A∩C ∗ ps0 (z) ≥ ain −η0 |A|+r+ aout . Meanwhile, |A| =
z∈Fn
q
r+ cout , so cancelling ain from ain + aout = |A| gives
2
r+ cout ≤ (1 − r+ )aout + η0 |A| = r− aout + η0 |A| ≤ (r−
+ r+ r− )|A| = r− |A|,

|A|. Moreover, r+ |C ∗ | ≤
so cout ≤ rr−
+

z∈C ∗ ps0 (z)

P

≤ |A| and r+ |A| ≤ ain ≤ |C ∗ |, giving

x+y
−1
r+ ≤ |A|/|C ∗ | ≤ r+
. Writing x := aout /|A| ∈ [0, r− ] and y := cout /|A| ∈ [0, r− /r+ ], since 1−x+y
is increasing in both x and y (for x ≤ r− < 14 < 12 ), its maximum is achieved at x = r− , y = rr−
:
+

∆1 (A, C ∗ ) =

x+y
r− + r− /r+
r− (1 + r+ )
r− + η0
≤
=
=
,
2
1−x+y
r+ + r− /r+
1 − η0
r+ + r−

2 + r = 1 − η and r (1 + r ) = r + η (thm2_l1_proximity_
using the exact identities r+
−
0
−
+
−
0
r− /r+
r−
y
∗
∗
identities). Similarly, |C \ A|/|C | = 1−x+y ≤ r+ +r− /r+ = 1−η0 .
Stability and wrong-codimension elimination for (a) and (b). Let r := codim(C ∗ ). By [6,
Theorem 1], if r = d then λ∗q (n, d, 1, A) ≤ p1 (n, d) holds with quantitative L1 stability whenever
∆1 (A, C ∗ ) < 23 (2p1 (n, d)−1) (for every finite n ≥ d, where p1 (n, d) ≥ cq (∞, 0)) and asymptotically
2c (d,0)−1
whenever ∆1 (A, C ∗ ) < 32 · cqq(d−1,0) . For wrong codimension r ̸= d, the uniform transverse-Markov
bounds [7, Proof of Theorem 1] give:
|A|
−(r−d) ≤ 1 ;
• r ≥ d + 1: λ∗q (n, d, 1, A) ≤ q|A|
n−d = |C ∗ | · q
qr+
∗

r−
q
q
1
1
• r ≤ d − 1: λ∗q (n, d, 1, A) ≤ q(q−1)
+ q−1
· |C|C\A|
≤ q(q−1)
+ q−1
· 1−η
.
∗|
0
6885
56012
Using c4 (∞, 0) > 10000
(q = 4), cq (∞, 0) > q−2
q−1 (q ≥ 5), and c3 (∞, 0) > 100000 (q = 3, with c3 (d −
1, 0) ≤ 32 for d ≥ 2), exact rational checks (thm2a_q4_187_stability_and_wrong_codim, thm2a_
all_q_ge_5_wrong_codim, and thm2b_q3_finite_79_and_asymp_223_above_one_ninth) confirm:

8


187
• At q ≥ 4 and η0 = 1000
: r+ ≥ 0.750998, r− ≤ 0.249002, ∆1 ≤ 0.5363 < 0.5655 <
r−
1
1
4
3
2 (2c4 (∞, 0) − 1), 4r+ < 0.3329 < 0.6885, 12 + 3 · 1−η0 < 0.4918 < 0.6885, and both wrongcodimension bounds hold uniformly for all q ≥ 5;
79
• At q = 3, d ≥ 2 finite-n (η0 = 1000
): ∆1 ≤ 0.1797 < 0.1803 < 32 (2c3 (∞, 0) − 1) and both
wrong-codimension bounds are < 0.365 < 0.56012;
223
> 19 ): ∆1 ≤ 0.2694 < 0.2705 < 94 (2c3 (∞, 0) − 1) and
• At q = 3, d ≥ 2 asymptotic (η0 = 2000
both wrong-codimension bounds are < 0.383 < 0.56012.

4

Proof of Theorem 3: Exact Determination Across 15 New
Prime Powers

3
187
< 16
.
Proof of Theorem 3. Fix any of the 15 prime powers q in (6), any d ≥ 2, and set η0 := 1000
n
d+1
Let A ⊆ Fq (n large) have density α and λ := q α.
Case 1 (µline (A) ≥ (1 − η0 )α2 ). By Theorem 2(a), λ∗q (n, d, 1, A) ≤ p1 (n, d) → cq (d, 0) with
global quantitative L1 stability.
Case 2 (µline (A) < (1 − η0 )α2 ). Averaging over H ∈ Aff q (n, d + 1) as in [7, 8], recall
the exact non-line hyperplane drop dmin (q) := min0≤k≤2q dropd=2 (q, k), the linear slope Aq :=
min1≤u≤q dropd=2 (q, q + u)/u, the standard cutoff B2 (q) := dropJP (q, 2q) = (q−1)(q−2)
q(3q−2) , the amplified tail cutoff Ucut (q) := ⌊B2 (q)/Aq ⌋ ≥ q and Bcut (q) := dropJP (q, q + Ucut (q)) (global monotonicity proved in [8, Lemma 5] and thm3_d2_gap_and_F_monotonicity), and the single-line flat
q−1
excess excd (q) := q(qd+1
. Since (1− 1q )−cq (2, 0) = q−1
exactly at d = 2 and (1− 1q )−cq (d, 0) < q12
q3
−1)
with excd (q) ≤ exc3 (q) for all d ≥ 3, it suffices for each q and split t = t(q) > 0 to verify:
2

(q+t)
• Subcase 2a (λ ≤ q + t): Letting Pd (t) := (1 − η0 ) q(q−1)+(1−q
−d )(q+t) be the projective Paley–

Zygmund bound [11, 5] on the single-line flat fraction, (1 − P2 (t)) dmin (q) − P2 (t) exc2 (q) > q−1
q3
(d = 2) and (1 − P3 (t)) dmin (q) − P3 (t) exc3 (q) > q12 (all d ≥ 3);
• Subcase 2b (λ > q + t): Aq (t2 + q + t) ≤ 2Bcut (q) t, and FAq ,Bcut (q) (t) := Aq t −

A2q (t2 +q+t)
4Bcut (q)

satisfies FAq ,Bcut (q) (t) − exc2 (q) > q−1
(d = 2) and FAq ,Bcut (q) (t) − exc3 (q) > q12 (all d ≥ 3).
q3
187
breaks
Table 1 lists all 15 exact rational certificates. Notably, the factor-1 lift to η0 = 1000
through the Baer subplane barrier [3] (dmin /∆Baer = 1.00×) for the first time below q = 169,
settling q = 64 = 82 (1.0464×), q = 81 = 92 (1.2226×), and q = 121 = 112 (1.5937×), while
also settling q = 32 = 25 (1.0570×) and driving the smallest settled prime power all the way
down to q = 17 (1.0206×, aided by its 2.97× hyperplane-cliff jump above 42 ). All 15 rational
certificates and the exact 48 = 20 + 15 + 13 partition of prime powers in [3, 151] are kernel-verified
in Lean 4 (thm3_exact_15_prime_powers_verified, thm3_48_prime_power_partition_and_
milestones).

5

Proof of Theorem 4: Universal O(1)-Constant Breaking

187
Proof of Theorem 4. Throughout, set η0 := 1000
. Case 1 (µline (A) ≥ (1−η0 )α2 ) immediately gives
λ∗q (d, 1) ≤ cq (d, 0) < 1 − 1q − 3q12 for every q ≥ 4 and d ≥ 2 (as cq (2, 0) = 1 − 1q − q−1
≤ 1 − 1q − 4q32 ).
q3
2

(q+t)
In Case 2, because both the projective Paley–Zygmund fraction Pd (t) = (1−η0 ) q(q−1)+(1−q
−d )(q+t)
q−1
and the single-line excess excd (q) = q(qd+1
are strictly decreasing in d ≥ 2, verifying Subcase 2a
−1)
and Subcase 2b at d = d0 ∈ {2, 3} yields the target bound uniformly for all d ≥ d0 .
√
√
Part (a) (Purely analytic 3q12 for all real s = q ≥ 5). For every real s = q ≥ 5 (q ≥ 25),
∆Baer (q)
q−1
s−1
using the universal Baer lower bounds ∆Baer (q) = q(q+1)(s+1)
= s2 (s
2 +1) , A :=
s+1 , standard

9


Table 1: Exact rational Bcut (q) certificates settling all 15 new prime powers across every d ≥ 2
187
at η0 = 1000
(Theorem 3), including the three Baer squares 64, 81, 121 (dmin /∆Baer = 1.00×) and
q = 17, 32. Verified in exact integer arithmetic in thm3_exact_15_prime_powers_verified.
q dmin /∆Baer Ucut
17
27
29
31
32
41
43
47

2.97×
2.79×
2.36×
1.94×
1.75×
2.30×
1.96×
1.31×

57
137
180
241
281
347
438
746

t min ratio
37/50
19/20
19/20
19/20
19/20
23/20
23/20
6/5

q dmin /∆Baer

1.0206×
1.4651×
1.3312×
1.1514×
1.0570×
1.7174×
1.5170×
1.0904×

59
61
64
79
81
97
121

1.68×
1.40×
1.00×
1.24×
1.00×
1.32×
1.00×

t min ratio

Ucut

907
27/20
1141
27/20
1718 137/100
2097
31/20
2687
31/20
2917
7/4
5791
39/20

1.6503×
1.4053×
1.0464×
1.4885×
1.2226×
1.8183×
1.5937×

2

q +4q+1
s
1
B := B2 (q) = (q−1)(q−2)
q(3q−2) , split t := 6 , and target 3q 2 + exc2 (q) = 3q 2 (q 2 +q+1) , clearing strictly
positive denominators and canceling common positive factors yields three polynomials in s of
exact degrees (13, 6, 14):
3

(i) Subcase 2a (exact degree 13 in s): Setting Qd (s) := 6s5 + 6s3 + s2 + 6s + 1 = s6s
2 −1 q(q − 1) +

1
−2
(1 − q )(q + t) > 0, (1 − P2 (t))∆Baer (q) > 3q2 + exc2 (q) reduces (after multiplying by the
positive denominator 6000s4 (s + 1)(q + 1)(q 2 + q + 1)Qd (s) and canceling (s − 1) > 0) to
q(q 2 + q + 1) 6000(q − 1)Qd (s) − 813s5 (6s + 1)2 − 2000(s + 1)(q + 1)Qd (s)(q 2 + 4q + 1) ≥ 1;


(ii) Interior condition (exact degree 6 in s): 2Bt > A(t2 + q + t) reduces (after dividing by
(q − 1) > 0) to
12(q − 2)(q + 1)(s + 1)2 − (3q − 2)(37s + 6) ≥ 1;
2

2

+q+t)
(iii) Subcase 2b (exact degree 14 in s): At − A (t4B
> 3q12 + exc2 (q) reduces to

s3 (s − 1)(q 2 + q + 1) 24(q − 2)(q + 1)(s + 1)2 − (3q − 2)(37s + 6)


− 48(q − 2)(q + 1)2 (s + 1)3 (q 2 + 4q + 1) ≥ 1.
Expanding all three polynomials in u := s − 5 ≥ 0 produces strictly positive integer coefficients
for every single monomial (all 14, 7, and 15 coefficients strictly positive!), proved with strict
√
margin ≥ 1 over any OrderedCommRing R (hence over R for all real s = q ≥ 5, square or nonsquare!) in thm4a_analytic_s_ge_5_subcase2a_strict, thm4a_analytic_s_ge_5_interior_
strict, and thm4a_analytic_s_ge_5_subcase2b_strict. Combining with q = 17 (exact by
Theorem 3) and q ∈ {19, 23} (Table 2) establishes supd≥2 λ∗q (d, 1) ≤ 1 − 1q − 3q12 for all q ≥ 17.
Part (b) (Small-q Bcut (q) profiles). Table 2 records all 17 exact rational Bcut (q) profiles
verified in Lean 4 (thm4b_small_q_bcut_profiles_verified), including the first Bcut breaking
of q = 5 (d ≥ 3, C = 13) and q ∈ {7, 8, 9} (d ≥ 2, C = 11). Together with the published q = 3
809
1
bound 1250
< 23 − 13·3
2 [4, Theorem 5(a)] (thm4c_q3_published_cert_beats_13_and_12), this
completes every inequality in Theorem 4.

6

Formal Verification, Reproducibility, and Open Problems

All 24 theorems in Lean4/FiniteFieldAffineStatsFactor1/MainTheorems.lean compile in
zero-dependency Lean 4.31.0 (0 sorry, 0 warnings, 0 Classical.choice, audited via #print
axioms in AuditAxioms.lean: 8 zero-axiom, 2 [propext]-only, and 14 [propext, Quot.sound]
theorems). Specifically, thm3_exact_15_prime_powers_verified and thm4b_small_q_bcut_
10


187
Table 2: Exact small-q Bcut (q) breaking profiles at η0 = 1000
(Theorem 4(b)), verified in
thm4b_small_q_bcut_profiles_verified. All 17 rows satisfy both Subcase 2a and Subcase 2b
strictly.

q d≥

C Ucut

5
7
7
8
8
9
9
11
11

13
11
6
11
6
11
6
4
3

3
2
3
2
3
2
3
2
3

t min ratio

11
8/25
17 43/100
17 21/50
27 11/25
27 11/25
44 23/50
44
9/20
29 57/100
29 57/100

1.0548×
1.2831×
1.3267×
1.3183×
1.2845×
1.0953×
1.0981×
1.9175×
1.6609×

q d≥ C
13
13
16
16
19
23
25
49

2
3
2
3
2
2
2
2

Ucut

t min ratio

4
51
3/5
3
51
3/5
4 129
16/25
3 129 63/100
3
81
19/25
3 181
4/5
3 294
41/50
3 1037 119/100

1.7932×
1.5261×
1.1793×
1.0370×
2.6958×
1.9455×
1.4449×
2.5498×

profiles_verified certify in Lean 4 the rational inequalities from the exact (dmin (q), Aq ) tables,
while the exhaustive calculation of (dmin (q), Aq ) across 0 ≤ k ≤ 2q together with every numerical, exhaustive, and algebraic check is confirmed independently by two AST-audited stdlib-only
zero-float Python verifiers (verify_zero_float.py 6/6 PASS and verify_independent.py 4/4
PASS). Source code and CI logs are released under the MIT license at https://github.com/
lluiseriksson/affine-subspace-factor1-rigidity.
Open Problems.
1. The universal finite-group tail-sum conjecture: Does the unsymmetrized convolution inequality eS (U, A) ≤ |S||U ∩ A| + |U \ A||A \ U | (proved here for all prime cyclic groups Zp via
Pollard [12], all symmetric S = S −1 , and all |U \ A| = 1 or |A \ U | = 1 via Kneser [10],
and verified with zero counterexamples exhaustively on Z8 , S3 and adversarially on Z12 –
Z50 , D8 , D12 , S4 ) hold for every finite group Γ? An affirmative answer for Fnq would yield the
single-scalar factor-1 spectral gap ps (z)(1 − ps (z)) ≤ 1 · εs (A) for all odd q ≥ 5 as well.
2. Closing the final 13 open prime powers: Only {3, 4, 5, 7, 8, 9, 11, 13, 16, 19, 23, 25, 49} remain
open for exact determination λ∗q (d, 1) = cq (d, 0). Notably, q = 19 (0.9671× under coupled Paley–Zygmund moment duality) and q = 49 (0.8795×) lie within striking distance of
3
1.0000×: pushing affine-line closure rigidity past η0 = 16
toward the η0 = 12 phase transition,
or sharpening the d = 2 non-line hyperplane drop at k ∈ (q, 2q), would immediately capture
q = 19 and q = 49.

References
[1] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.
[2] A. E. Brouwer and A. Schrijver, The blocking number of an affine space, J. Combin.
Theory Ser. A 24 (1978), 251–253.
[3] A. A. Bruen, Blocking sets in finite projective planes, SIAM J. Appl. Math. 21 (1971),
380–392.
[4] L. Eriksson, The Coprime Affine-Subspace 1-Hitting Barrier in Fnq , Sharp Ternary
Asymptotics λ∗3 (d, 1) ≤ 809/1250, and Exact Uniqueness in F2q , AIRR.SCIENCE
ARR-2026-681SBF3WQX9MTSW6 (2026).

11


[5] L. Eriksson, Exact Determination of the Affine-Subspace 1-Hitting Threshold
Q
λ∗q (d, 1) = di=1 (1 − q −i ) for Large Finite Fields and Universal Θ(q −2 ) Breaking of the
Bose–Burton Ceiling, AIRR.SCIENCE ARR-2026-12NAJK3WHW9HJVBS (2026).
[6] L. Eriksson, Sharp Quantitative L1 Stability of the Affine-Subspace 1-Hitting Problem, 65×
Reduction of the Exact Threshold q0 , and Unconditional Θ(q −2 ) Breaking of the
Bose–Burton Ceiling Across All Prime Powers q ≥ 3, AIRR.SCIENCE
ARR-2026-77AHEGFZCG81ZB5M (2026).
[7] L. Eriksson, Elementary Affine-Line Closure Rigidity in Fnq , Exact Determination
λ∗q (d, 1) = cq (d, 0) Down to q ≥ 157, O(1)-Constant Universal Θ(q −2 ) Breaking, and Conic
Freiman–Kneser Structure, AIRR.SCIENCE ARR-2026-6XG0C8JXNX9C18EY (2026).
[8] L. Eriksson, Ω(q) Conic Doubling in F3q , Symmetric Ternary Affine-Line Closure Rigidity,
Non-Square Hyperplane-Cliff Amplification, and Exact Determination λ∗q (d, 1) = cq (d, 0)
Across 20 New Prime Powers Down to q = 37, AIRR.SCIENCE
ARR-2026-27NJFP2FZX8MTAGP (2026).
[9] R. E. Jamison, Covering finite fields with cosets of subspaces, J. Combin. Theory Ser. A 22
(1977), 253–266.
[10] M. Kneser, Abschätzung der asymptotischen Dichte von Summenmengen, Math. Z. 58
(1953), 459–484.
[11] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.
[12] J. M. Pollard, A generalisation of the theorem of Cauchy and Davenport, J. London Math.
Soc. (2) 8 (1974), 460–462.

12

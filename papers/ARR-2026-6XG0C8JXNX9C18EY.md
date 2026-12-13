# Elementary Affine-Line Closure Rigidity in F_q^n, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Down to q >= 157, O(1)-Constant Universal Theta(q^{-2}) Breaking, and Conic Freiman-Kneser Structure

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6XG0C8JXNX9C18EY/](https://airr.science/papers/ARR-2026-6XG0C8JXNX9C18EY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6XG0C8JXNX9C18EY/ARR-2026-6XG0C8JXNX9C18EY-v1.pdf](https://airr.science/papers/ARR-2026-6XG0C8JXNX9C18EY/ARR-2026-6XG0C8JXNX9C18EY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6XG0C8JXNX9C18EY` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, affine-line closure rigidity, spectral gap, exact extremal combinatorics, conic Freiman-Kneser theorem, punctured projective line, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.88/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266xg0c8jxnx9c18ey.v1](https://n2t.net/ark:/77985/a1arr20266xg0c8jxnx9c18ey.v1)

## How to Cite

> Lluis Eriksson (2026). Elementary Affine-Line Closure Rigidity in F_q^n, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Down to q >= 157, O(1)-Constant Universal Theta(q^{-2}) Breaking, and Conic Freiman-Kneser Structure. AIRR.SCIENCE, ARR-2026-6XG0C8JXNX9C18EY (v1). https://airr.science/papers/ARR-2026-6XG0C8JXNX9C18EY/

```bibtex
@article{arr_2026_6xg0c8jxnx9c18ey,
  author  = {Lluis Eriksson},
  title   = {{Elementary Affine-Line Closure Rigidity in F_q^n, Exact Determination lambda*_q(d, 1) = c_q(d, 0) Down to q >= 157, O(1)-Constant Universal Theta(q^{-2}) Breaking, and Conic Freiman-Kneser Structure}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6XG0C8JXNX9C18EY (v1)},
  url     = {https://airr.science/papers/ARR-2026-6XG0C8JXNX9C18EY/},
}
```

## Abstract

For a prime power q = p^e >= 3 and integers n >= d >= 1, let lambda*_q(n, d, 1, A) denote the fraction of d-dimensional affine subspaces (d-flats) F subseteq F_q^n satisfying |F cap A| = 1, and let lambda*_q(d, 1):= lim_{n -> infinity} max_{A subseteq F_q^n} lambda*_q(n, d, 1, A). A codimension-d affine subspace achieves c_q(d, 0):= prod_{i=1}^d (1 - q^{-i}) (converging as d -> infinity to 1 - 1/q - 1/q^2 + O(q^{-5})). Previous Fourier-analytic rigidity proofs (ARR-2026-12NAJK3WHW9HJVBS, ARR-2026-77AHEGFZCG81ZB5M) established exact determination lambda*_q(d, 1) = c_q(d, 0) for q >= 320,000 and then q >= 4,900 (odd q) / 7,396 (all q), while proving universal Theta(q^{-2}) bounds with constants C = 400 (all d >= 2) and C = 80 (d -> infinity). We eliminate Fourier analysis, Kneser's theorem, and Lagrange's subgroup index from full-line rigidity altogether via a 10-line elementary combinatorial closure mechanism: (1) Elementary affine-line closure rigidity with zero q^{-n} error (all q >= 3): the physical-space affine-line coverage score p(z) obeys the universal quadratic spectral gap p(z)(1 - p(z)) <= 2 eta_0 for all q >= 4 (and p(z)(1 - 2 eta_0 - p(z)) <= 2 eta_0 for q = 3). Whenever eta_0 < (sqrt(2) - 1)/4 ~ 0.10355 (q >= 4, breaking 1/10) or eta_0 < 1/15 (q = 3, applied at eta_0 = 1/16), C* = {z: p(z) >= r_+} is an exact F_q-affine subspace with |A triangle C*|/|C*| <= 2 r_- / (2 - r_-) (and <= r~_- < 1/5 for q = 3), forcing lambda*_q(n, d, 1, A) <= p_1(n, d) for every finite n >= d. (2) 31x-47x slashing of exact q_0 (>2,000x below 320,000): combining Theorem 1 with exact d = 2 vs. d >= 3 excess cancellation (<= 1/q^2 + 1/q^4) proves exact lambda*_q(d, 1) = c_q(d, 0) (with global L^1 stability) for every finite dimension d >= 2 and every prime power q >= 157, leaving only 48 prime powers 3 <= q <= 151 open. (3) O(1)-constant universal Theta(q^{-2}) breaking across every prime power q >= 3: limsup_{d -> infinity} lambda*_q(d, 1) <= 1 - 1/q - 1/(8 q^2) (10x sharper), sup_{d >= 3} lambda*_q(d, 1) <= 1 - 1/q - 1/(21 q^2) (and <= 1 - 1/q - 1/(15 q^2) for q = 3 and all q >= 7, d >= 3), sup_{d >= 2} lambda*_q(d, 1) <= 1 - 1/q - 1/(36 q^2) (>11x sharper), and purely analytically sup_{d >= 2} lambda*_q(d, 1) <= 1 - 1/q - 1/(9 q^2) for every q >= 11 (44x sharper, zero cubic certificates needed for q >= 11). (4) Conic Freiman-Kneser structure (|Gamma + Gamma| >= (2 - 1/(3q - 2))|Gamma| for F_q*-cones with Gamma + Gamma != Stab(Gamma + Gamma), plus punctured-line family sharp at 23/9 over all 8,191 cones in F_3^3) and exact parallel 2-coset phase sharpness at eta_0 = 1/2. All 28 core inequalities are constructively formalized in zero-dependency Lean 4.31.0 (0 sorry, 0 warnings, 0 Classical.choice, polymorphic OrderedCommRing reflection for all real sqrt(q)) and cross-checked by two AST-audited zero-float Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-6XG0C8JXNX9C18EY v1 [Combinatorics] 6 Dec 2026

Elementary Affine-Line Closure Rigidity in Fnq, Exact
Determination λ∗q (d, 1) = cq (d, 0) Down to q ≥ 157,
O(1)-Constant Universal Θ(q −2) Breaking, and Conic
Freiman–Kneser Structure
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026
Abstract
For a prime power q = p ≥ 3 and integers n ≥ d ≥ 1, let λ∗q (n, d, 1, A) denote the
fraction of d-dimensional affine subspaces (d-flats) F ⊆ Fnq satisfying |F ∩ A| = 1, and
let λ∗q (d, 1) := limn→∞ maxA⊆Fnq λ∗q (n, d, 1, A). A codimension-d affine subspace achieves
Qd
cq (d, 0) := i=1 (1 − q −i ) (converging as d → ∞ to 1 − 1q − q12 + O(q −5 )). Previous Fourieranalytic rigidity proofs [8, 9] established exact determination λ∗q (d, 1) = cq (d, 0) for q ≥ 320,000
and then q ≥ 4,900 (odd q) / 7,396 (all q), while proving universal Θ(q −2 ) bounds with
constants C = 400 (all d ≥ 2) and C = 80 (d → ∞). In this paper we eliminate Fourier
analysis, Kneser’s theorem, and Lagrange’s subgroup index from full-line rigidity altogether
via a 10-line elementary combinatorial closure mechanism:
e

(1) Elementary affine-line closure rigidity with zero q −n error (all q ≥ 3): Given A ⊆ Fnq with
µline (A) ≥ (1 − η0 )α2 , the affine-line coverage score p(z) := Px∈A, s∈Fq \{0,1} [(1 − s)x + sz ∈
A] obeys the universal quadratic spectral gap p(z)(1 −
p(z)) ≤ 2η0 for all q ≥ 4 (and
√
p(z)(1 − 2η0 − p(z)) ≤ 2η0 for q = 3). Whenever η0 < 2−1
≈ 0.10355 (q ≥ 4, breaking
4
1
1
1
the 10
barrier!) or η0 < 15
(q = 3, a 30.67× closure lift over 460
in [9], applied
1
∗
at η0 = 16 , 28.75×), the superlevel set C := {z : p(z) ≥ r+ } is an exact Fq -affine
2r−
subspace with |A△C ∗ |/|C ∗ | ≤ 2−r
(and identically ≤ r̃− < 15 for q = 3), forcing
−
λ∗q (n, d, 1, A) ≤ p1 (n, d) → cq (d, 0) via a single uniform transverse-Markov bound.
(2) 31×–47× slashing of exact q0 (> 2,000× below 320,000): Combining Theorem 1 with exact
d = 2 vs. d ≥ 3 single-line excess cancellation (≤ q12 + q14 ) proves exact λ∗q (d, 1) = cq (d, 0)
(with global L1 stability) for every finite dimension d ≥ 2 and every prime power q ≥ 157
(all primes p ≥ 157, all squares q ≥ 169, all powers of 2 with q ≥ 256), leaving only 48
prime powers 3 ≤ q ≤ 151 open.
(3) O(1)-constant universal Θ(q −2 ) breaking (resolving Open Problem 3 of [9]): For every
prime power q ≥ 3, lim supd→∞ λ∗q (d, 1) ≤ 1 − 1q − 8q12 (10× sharper than [9] and 1,000×
1
1
1
sharper than [8]), supd≥3 λ∗q (d, 1) ≤ 1 − 1q − 21q
2 (and ≤ 1 − q − 15q 2 for q = 3 and every
1
1
∗
q ≥ 7, d ≥ 3), and supd≥2 λq (d, 1) ≤ 1 − q − 36q2 (> 11× sharper than [9]); moreover,
supd≥2 λ∗q (d, 1) ≤ 1 − 1q − 9q12 holds purely analytically for every q ≥ 11 (44× sharper,
eliminating all 8 Sturm/Bernstein certificates for 16 ≤ q ≤ 31).
(4) Conic Freiman–Kneser structure and sharpness of the η0 = 12 phase transition: Every
n
F×
q -invariant cone Γ ⊆ Fq (0 ∈ Γ) whose sumset is not a subspace satisfies |Γ + Γ| ≥
1
(2 − 3q−2 )|Γ|, with an explicit punctured-line family attaining ratio q − 1 + 2q − q12 (proved
3
sharp at 23
9 over all 8,191 cones in F3 ), while parallel 2-coset unions witness exact failure
1
at η0 = 2 .
All 28 core algebraic, spectral-gap, closure, excess-cancellation, threshold, and conic-doubling
inequalities are constructively formalized in zero-dependency Lean 4.31.0 (no sorry, warnings,

1


or Classical.choice, using polymorphic OrderedCommRing reflection valid for all real
cross-checked by two AST-audited zero-float Python verifiers.

1

√

q),

Introduction and Main Results

For a prime power q = pe ≥ 2, integers n ≥ d ≥ 1, and A ⊆ Fnq of density α := |A|/q n , write
λ∗q (n, d, 1, A) := PF ∈Aff q (n,d) |F ∩ A| = 1 ,


λ∗q (d, 1) := lim maxn λ∗q (n, d, 1, A),


n→∞ A⊆Fq

and µline (A) := PL∈Aff q (n,1) [L ⊂ A]. Following the hypercube statistics program of Alon, Axenovich, and Goldwasser [1] and binary affine subspace statistics [13, 3, 4, 5], our finite-field
series [6, 7, 8, 9] proved the dual Bose–Burton ceiling 1 − 1q [2], established exact determination
λ∗q (d, 1) = cq (d, 0) := di=1 (1 − q −i ) across all d ≥ 2 first for q ≥ 320,000 [8] and then for odd
1
q ≥ 4,900 and all q ≥ 7,396 [9], and proved universal bounds supd≥2 λ∗q (d, 1) ≤ 1 − 1q − 400q
2 and
1
1
∗
lim supd→∞ λq (d, 1) ≤ 1 − q − 80q2 for all q ≥ 3.
1
1
Why did Fourier-analytic full-line rigidity stall near η0 ≈ 66
(odd q) and 82
(even q) in [9],
−2
forcing q0 ∼ η0 ≈ 4,900–7,396 and C = 400? Two structural artefacts of Fourier space created
an artificial ceiling:
Q

2
(i) Passing from the large spectrum Γ = {ξ : |1c
A (ξ)| ≥ (1 − τ )α} to Γ + Γ via the L (A) triangle
inequality degraded the spectral threshold by a factor of 4 to (1 − 4τ )α, pinning τ ≤ 18 ;

(ii) Recovering Fq -linearity of the additive subgroup H = Γ + Γ via Lagrange’s subgroup index
imposed an extra penalty dependent on the characteristic p (hurting powers of 2 most
severely).
The central insight of this paper is to work directly in physical space Fnq . For any nonempty
A ⊆ Fnq (q ≥ 3), define the affine-line coverage score
p(z) :=

X
X
X

1
1
1A (1 − s)x + sz =
ps (z) ∈ [0, 1],
(q − 2)|A| x∈A s∈F \{0,1}
q − 2 s∈F \{0,1}
q

(1)

q

1
n
where ps (z) := |A|
x∈A 1A ((1 − s)x + sz). Using only elementary affine bijections on Fq (zero
Fourier analysis, zero additive-combinatorial black boxes, and zero q −n error), we prove that p(z)
obeys a sharp quadratic spectral gap p(z)(1 − p(z)) ≤ 2η0 for all q ≥ 4 (and p(z)(1 − 2η0 − p(z)) ≤
1
2η0 for q = 3), immediately shattering the η0 = 10
barrier and cutting q0 down to 157 while
−2
collapsing all universal Θ(q ) constants to O(1).

P

1.1

Statements of the Main Theorems

Throughout, write p1 (n, d) := cq (d, 0)/

j=0 (1 − q

Qd−1

−(n−j) ) → c (d, 0) (n ≥ d ≥ 1).
q

Theorem 1 (Elementary Affine-Line Closure Rigidity in Fnq with Zero q −n Error). Let q ≥ 3
be a prime power, let n ≥ 1, and let A ⊆ Fnq be nonempty of density α := |A|/q n satisfying
µline (A) ≥ (1 − η0 )α2 for some η0 ∈ (0, 1). Define p(z) and ps (z) by (1).
(a) All prime powers q ≥ 4 up to η0 <

√

2−1
≈ 0.10355: For every z ∈ Fnq ,
4

p(z) 1 − p(z) ≤ 2η0 .

(2)


√

√
1± 1−8η0
Whenever 0 < η0 < 2−1
,
set
r
:=
. Then C ∗ := {z ∈ Fnq : p(z) ≥ r+ } is a
±
4
2
n
nonempty exact Fq -affine subspace of Fq (with ps (z) ≥ r+ for every z ∈ C ∗ and every

s ∈ Fq \ {0, 1}) satisfying

2r−
|A△C ∗ |
≤
,
|C ∗ |
2 − r−

r+ ≤

|A|
2
≤
,
|C ∗ |
2 − r−
2

|C ∗ \ A|
r−
≤
.
|C ∗ |
2 − r−

(3)


1
103
In particular, writing ∆1 := |A△C ∗ |/|C ∗ |, for η0 = 10
(∆1 ≤ 0.3208 < 12 ) and η0 = 1000
1
∗
(∆1 ≤ 0.3396 < 2 ), every d ≥ 1 and n ≥ d satisfy λq (n, d, 1, A) ≤ p1 (n, d) (with exact finite-n
quantitative L1 stability [9, Theorem 1] when codim(C ∗ ) = d).
1
(b) Universal q ≥ 3 (including q = 3) up to η0 < 15
: For every q ≥ 3 and every z ∈ Fnq ,

p(z) 1 − 2η0 − p(z) ≤ 2η0 .
(4)
√
1−2η0 ± 1−12η0 +4η02
1
Whenever 0 < η0 < 15
, set r̃± :=
. Then C ∗ := {z ∈ Fnq : p(z) ≥ r̃+ } is a
2
nonempty exact Fq -affine subspace satisfying the exact identity bound


∆1 :=

|A△C ∗ |
1
≤ r̃− (η0 ) < .
|C ∗ |
5

(5)

1
2877
1803
In particular, for q = 3, d ≥ 2, and η0 = 16
(∆1 ≤ 16000
< 10000
< 32 (2p1 (n, d) − 1), a 28.75×
1
lift over 460
in [9]), every finite n ≥ d satisfies λ∗3 (n, d, 1, A) ≤ p1 (n, d).

Theorem 2 (Exact Determination λ∗q (d, 1) = cq (d, 0) Down to q ≥ 157 Across All d ≥ 2). For
every finite dimension d ≥ 2 and every prime power q ≥ 157 (in particular, every prime p ≥ 157,
every square q ≥ 169, and every power of 2 with q = 2e ≥ 256),
λ∗q (d, 1) = cq (d, 0) :=

d
Y

1 − q −i


i=1

holds exactly, with global L1 stability minC ∗ |An △C ∗ |/|C ∗ | → 0 for every near-extremizing
sequence An ⊆ Fnq . This lowers the exactness threshold by 31×–47× below [9] (> 2,000×
below [8]), leaving only 48 prime powers 3 ≤ q ≤ 151 open.
Theorem 3 (O(1)-Constant Universal Θ(q −2 ) Breaking Across All Prime Powers q ≥ 3). For
every prime power q ≥ 3:
(a) 10× sharpened universal asymptotic bound (1,000× over [8]):
lim sup λ∗q (d, 1) ≤ 1 −
d→∞

1
1
− 2.
q 8q

(6)

(b) Purely analytic 44× sharpened all-d ≥ 2 bound for all q ≥ 11 (no cubic certificates needed):
sup λ∗q (d, 1) ≤ 1 −
d≥2

1
1
− 2
q 9q

(every prime power q ≥ 11).

(7)

(c) Universal O(1) finite-dimension bounds across every q ≥ 3:
sup λ∗q (d, 1) ≤ 1 −
d≥3

1
1
−
q 21q 2

and

sup λ∗q (d, 1) ≤ 1 −
d≥2

1
1
−
,
q 36q 2

(8)

1
with the sharper bound supd≥3 λ∗q (d, 1) ≤ 1 − 1q − 15q
2 holding for q = 3 and purely analytically
for every prime power q ≥ 7.

Theorem 4 (Fq -Conic Freiman–Kneser Theorem and Exact Phase-Transition Sharpness). Let
q ≥ 3 be a prime power.
(a) Exact Fq -conic Freiman–Kneser theorem: Let Γ ⊆ Fnq satisfy 0 ∈ Γ and cΓ = Γ for all c ∈ F×
q ,
and let H := Stab(Γ + Γ). Then H is automatically an Fq -linear subspace of Fnq , and if
Γ + Γ ̸= H then


1
|Γ + Γ| ≥ 2 −
|Γ|.
3q − 2
In the opposite direction, the punctured projective line plus an external point in PG(2, q) yields
3
2
3
2
an F×
q -invariant cone Γ ⊂ Fq with Stab(Γ + Γ) = {0}, |Γ| = q , and |Γ + Γ| = q − q + 2q − 1
(ratio q − 1 + 2q − q12 ). For q = 3, exhaustive enumeration over all 8,191 nonempty cones in
F33 proves this attains the exact global minimum doubling 23
9 .
3


101

Forbidden band (r ¡ ; r + ) (q ¸ 4)
r § (´0 ) (q ¸ 4, p(1 ¡ p) ∙ 2´0 )
r~ § (´0 ) (q = 3, ´0 < 1=15)
Prior [9] ´0 = 1=66 (odd q)

0.6
0.4

p

2 ¡1
4

¼ 0:1036

1
15

0.2
0.0
0.00

0.02

0.04

0.06

0.08

Line-defect parameter ´0

0.10

0.12

(c) O(1)-Constant £(q ¡2 ) Break (Thm. 3)
10−1
10−2

q0 = 157
( > 2;000 £ drop)

q0 = 320;000 [8]

Margin strictly below 1 ¡ 1=q

Case 2 drop / exactness gap

0.8

Coverage score p(z)

(b) > 2;000 £ Slashing of q0 (Thm. 2)

(a) Spectral Gap & Closure (Thm. 1)

1.0

10−3
10−4

100

10−5

Thm. 2 (
,
)
Thm. 2 (
,
)
Prior [9] odd q (q0 = 4;900)
Prior [9] all q (q0 = 7;396)
Prior [8] (q0 = 320;000)
103 q = 157
´0 = 1000
0
´0 = 101 q0 = 163

102

103

104

Prime power q (all finite d ¸ 2)

Subspace gap ¼ q ¡2
Thm. 3(a) asymp. 8q1 (10 £ )
Thm. 3(b) q ¸ 11, d ¸ 2: 9q1 (44 £ )
Thm. 3(c) all q ¸ 3; d ¸ 2: 36q1
Prior [9] all-d ¸ 2: 400q1
Small-q certs (q ∙ 9)
Thm. 2–3 analytic (q ¸ 11)
2

10−6

2

2

2

10−7

105

101

Prime power q

102

Figure 1: Summary of the main results. (a) Universal quadratic spectral gap p(z)(1 − p(z)) ≤ 2η0
(q ≥ 4) and p(z)(1 − 2η0 − p(z)) ≤ 2η0 (q
= 3) of Theorem 1, showing the forbidden band (r− , r+ )
√
2−1
1
1
and affine-closure thresholds 15 and 4 ≈ 0.1036 versus the prior Fourier threshold 66
[9].
(b) Case 2 drop-to-gap ratio illustrating the > 2,000× reduction of the exactness threshold q0
from 320,000 [8] and 4,900/7,396 [9] down to q0 = 157 (Theorem 2). (c) O(1)-constant universal
Θ(q −2 ) breaking of Theorem 3: asymptotic 8q12 (all q ≥ 3), purely analytic all-d ≥ 2 9q12 (all
1
q ≥ 11), and universal all-d ≥ 2 36q
2 (all q ≥ 3) vs. [9].
(b) Exact sharpness of the η0 = 12 phase transition: For any union A = W ⊔ (g + W ) of two
parallel cosets of a linear subspace W < Fnq (g ∈
/ W ), µline (A) = 12 α2 − O(q −n ) (η0 → 12 as
1
|W | → ∞), while (1) evaluates identically to p(z) = 12 on A, p(z) = q−2
on (W ⊕ Fq g) \ A,
and p(z) = 0 outside W ⊕ Fq g. Thus Theorem 1(a)’s threshold
factor < 5 of the absolute phase transition 21 .

√

2−1
≈ 0.10355 lies within a
4

Figure 1 summarizes the quadratic spectral gap of Theorem 1, the > 2,000× cumulative
slashing of q0 down to 157 in Theorem 2, and the O(1)-constant universal Θ(q −2 ) bounds of
Theorem 3.

2

Proof of Theorem 1: Elementary Affine-Line Closure Rigidity

We first record the exact zero-error conversion from µline (A) to ordered pairs in A × A and the
basic identities of the coverage score p(z).
Lemma 1 (Zero-Error Pair Conversion and Subadditivity of f (z) := 1 − p(z)). Let q ≥ 3,
n ≥ 1, and A ⊆ Fnq be nonempty with α = |A|/q n and µline (A) ≥ (1 − η0 )α2 (η0 ∈ (0, 1)). Define
p(z), ps (z) by (1) and set f (z) := 1 − p(z). Then:
(i) P(x,y)∈A2 ∀ s ∈ Fq , (1 − s)x + sy ∈ A ≥ 1 − η0 (with zero q −n error);


(ii)


1 P
p(z) = |A| and |A|
z∈Fn
z∈A f (z) ≤ η0 ;
q

P

(iii) For every z1 , z2 ∈ Fnq , every t ∈ Fq \ {0, 1}, and z3 := (1 − t)z1 + tz2 :
ps (z3 ) ≥ ps (z1 ) ps (z2 ) − 2η0

∀ s ∈ Fq \ {0, 1},

(9)

and consequently f (z3 ) ≤ f (z1 ) + f (z2 ) + 2η0 .
Proof. (i) Writing Q := q n , each full affine line L ⊂ A contains q(q − 1) ordered pairs of distinct
points, out of Q(Q − 1) ordered pairs of distinct points in Fnq , so the number of ordered pairs
(x, y) ∈ A2 (including the |A| = Qα diagonal pairs x = y) satisfying ∀s ∈ Fq , (1 − s)x + sy ∈ A is
Q(Q − 1)µline (A) + Qα ≥ Q(Q − 1)(1 − η0 )α2 + Qα ≥ (1 − η0 )(Qα)2 = (1 − η0 )|A|2 ,
4


since the difference equals Qα(1 − (1 − η0 )α) ≥ 0 (thm1_mu_line_zero_error).
(ii) For each fixed x ∈ A and s ∈ Fq \ {0, 1} (s =
̸ 0), the map z 7→ (1 − s)x + sz is a bijection
P
P
on Fnq , so z∈Fnq 1A ((1 − s)x + sz) = |A|; averaging over (x, s) yields z p(z) = |A|. Moreover,
1 P
/ A] ≤ η0 by (i).
z∈A f (z) = Px,z∈A, s [(1 − s)x + sz ∈
|A|
(iii) Fix s, t ∈ Fq \ {0, 1} and sample (x1 , x2 ) uniformly in A × A. Set w := (1 − t)x1 + tx2 ,
u1 := (1 − s)x1 + sz1 , u2 := (1 − s)x2 + sz2 , and y := (1 − s)w + sz3 . Direct expansion gives the
exact affine identity
y = (1 − s) (1 − t)x1 + tx2 + s (1 − t)z1 + tz2 = (1 − t)u1 + tu2 .


For every x ∈ A, let µ(x) := Px1 ,x2 ∈A [w = x]. Since t ̸= 0, each x1 ∈ A determines at most one
1
x2 ∈ A with (1 − t)x1 + tx2 = x, so µ(x) ≤ |A|
. Therefore,
ps (z3 ) =

X 1
x∈A

1A (1 − s)x + sz3 ≥


|A|

X

µ(x) 1A (1 − s)x + sz3 = Px1 ,x2 ∈A w ∈ A and y ∈ A .


x∈A

Now compare {w ∈ A and y ∈ A} with {u1 ∈ A and u2 ∈ A}: by independence of x1 , x2 ,
P[u1 ∈ A and u2 ∈ A] = ps (z1 )ps (z2 ). On the complement, P[w ∈
/ A] ≤ η0 by (i); and since
1 − s ̸= 0, the map (x1 , x2 ) 7→ (u1 , u2 ) is injective on A × A, so the number of pairs with u1 , u2 ∈ A
and y = (1 − t)u1 + tu2 ∈
/ A is at most η0 |A|2 by (i). Subtracting both bad-event probabilities
yields (9). Finally, since ps (z1 )ps (z2 ) ≥ ps (z1 ) + ps (z2 ) − 1 for all ps ∈ [0, 1], averaging (9) over
s ∈ Fq \ {0, 1} gives p(z3 ) ≥ p(z1 ) + p(z2 ) − 1 − 2η0 , i.e. f (z3 ) ≤ f (z1 ) + f (z2 ) + 2η0 .
Proof of Theorem 1. We prove (a) and (b) via two completely elementary spectral-gap bootstraps.
Proof of (a) (q ≥ 4). Fix any z ∈ Fnq and any two distinct scalars s, s′ ∈ Fq \ {0, 1} (possible
since q−2 ≥ 2). Sample (x, x′ ) uniformly in A×A, and set w := (1−s)x+sz and y := (1−s′ )x′ +s′ z.
Solving for z = (1 − s−1 )x + s−1 w yields the exact two-step affine decomposition
y = (1 − s′ s−1 ) m + (s′ s−1 ) w,

where

m :=

1 − s′
s′ (1 − s−1 )
′
x
+
x ∈ L(x′ , x)
1 − s′ s−1
1 − s′ s−1

(well-defined since s′ ̸= s =⇒ s′ s−1 ̸= 1, and the coefficients of m sum to 1 with neither equal to
0 or 1). By independence of x, x′ , P[w ∈ A and y ∈
/ A] = ps (z)(1 − ps′ (z)). On the other hand, if
w ∈ A and y ∈
/ A, then either (1) m ∈
/ A (occurring with probability ≤ η0 by Lemma 1(i) since
(x′ , x) is uniform in A2 ), or (2) m ∈ A, w ∈ A, and y = (1 − s′ s−1 )m + (s′ s−1 )w ∈
/ A. Because
1 − s ̸= 0 and 1 − s′ ̸= 0, the map (x, x′ ) 7→ (m, w) is injective on A × A (w uniquely determines
x, which together with m uniquely determines x′ ), so event (2) also has probability at most η0 .
Thus

ps (z) 1 − ps′ (z) ≤ 2η0
∀ s ̸= s′ ∈ Fq \ {0, 1}.
(10)
Summing (10) over all m(m − 1) ordered pairs s ̸= s′ (m := q − 2 ≥ 2, S1 :=
P
S2 := s ps (z)2 ) and applying the exact variance identity

s ps (z) = m p(z),

P

m (m − 1)S1 − (S12 − S2 ) − (m − 1)S1 (m − S1 ) = mS2 − S12 ≥ 0


(thm1a_jensen_offdiag_gap, Cauchy–Schwarz) yields m(m−1) p(z)(1−p(z)) ≤ s̸=s′ ps (z)(1−
ps′ (z)) ≤ m(m − 1) · 2η0 , proving
(2).
√
√
2−1
0
Now assume 0 < η0 < 4 and set r± := 1± 1−8η
(r+ + r− = 1, r+ r− = 2η0 ). By (2),
2
n
every z ∈ Fq obeys either p(z) ≤ r− or p(z) ≥ r+ . Since Ez∈A [p(z)] ≥ 1 − η0 > r− , the superlevel
set C ∗ := {z ∈ Fnq : p(z) ≥ r+ } is nonempty. Moreover, for any z ∈ C ∗ , letting s0 ∈ Fq \ {0, 1}
minimize ps (z), the average of ps′ (z) over s′ =
̸ s0 is at least p(z) ≥ r+ ; averaging (10) over s′ ̸= s0
0
gives r+ (1 − ps0 (z)) ≤ 2η0 , so 1 − ps0 (z) ≤ 2η
r+ = r− , i.e. ps (z) ≥ r+ for every s ∈ Fq \ {0, 1}.
Consequently, for any two distinct points z1 , z2 ∈ C ∗ and any z3 = (1 − t)z1 + tz2 ∈ L(z1 , z2 )
2 − 2η for all s, hence p(z ) ≥ r 2 − 2η . Because
(t ∈ Fq \ {0, 1}), (9) yields ps (z3 ) ≥ r+
0
3
0
+
P

5


√
2 − 2η > r (thm1a_closure_equivalence), the
16η02 + 8η0 < 1 ⇐⇒ 1 − 8η0 > 4η0 ⇐⇒ r+
0
−
∗
spectral gap (2) forces p(z3 ) ≥ r+ , so z3 ∈ C . Thus C ∗ is closed under affine lines; translating
0 ∈ C ∗ shows C ∗ is closed under all Fq -scalar multiples (cx = (1 − c) · 0 + cx) and sums
(x + y = (1 − c)((1 − c)−1 x) + c(c−1 y) for any c ∈ Fq \ {0, 1}), so C ∗ is an exact Fq -affine subspace
of Fnq .
η0
|A| = rη+0 |A| =
For the L1 bounds (3): by Markov’s inequality on Lemma 1(ii), |A \ C ∗ | ≤ 1−r
−
P
r−
z p(z) = |A|,
2 |A|; by conservation
r+ |C ∗ \ A| ≤

X

p(z) ≤ |A| −

z∈C ∗ \A

giving |C ∗ \ A| ≤ rη+0 |A| = r2− |A|. Also r+ |C ∗ | ≤

X

p(z) ≤ η0 |A|,

z∈A

∗
∗
z∈C ∗ p(z) ≤ |A| and |A| = |A ∩ C | + |A \ C | ≤
|A|
2
∗
∗
|C ∗ |+ r2− |A| give r+ ≤ |C
∗ | ≤ 2−r . Adding |A\C |+|C \A| ≤ r− |A| (thm1a_delta1_identity)
−

P

proves (3).
1 103
Finally, for η0 ∈ { 10
, 1000 }, exact verification (thm1a_params_one_tenth_and_103) confirms
2r−
291
r− ≤ 1000
and ∆1 ≤ 2−r
< 12 , strictly inside the s = 1 stability ball of [9, Theorem 1] for all
−
q ≥ 4, d ≥ 1. Let r := codim(C ∗ ):

q−2
≥ 23 and p1 (n − 1, d − 1) ≤ 1, the exact finite-n stability
• If r = d, since p1 (n, d) ≥ cq (d, 0) > q−1
radius of [9, Theorem 1] is at least 32 (2p1 (n, d) − 1) > 12 > ∆1 , giving λ∗q (n, d, 1, A) ≤ p1 (n, d)
(with quantitative L1 stability).
∗

|
• If r ≥ d + 1, Markov’s inequality gives λ∗q (n, d, 1, A) ≤ q d α ≤ |A|/|C
≤ (2−r2− )q < q−2
q
q−1 <
cq (d, 0) ≤ p1 (n, d) for all q ≥ 4 (thm1a_wrong_codimension_all_q_ge_4).

• If r ≤ d − 1, let T := {F ∈ Aff q (n, d) : |F ∩ C ∗ | = q d−r } be the transverse event; then
Q∞
Q
1−q −(d−j)
1
−i
∗
P[T ] = r−1
i=2 (1 − q ) > 1 − q(q−1) . Conditioned on T , F ∩ C is uniformly
j=0 1−q −(n−j) ≥
∗

distributed over (d − r)-flats inside C ∗ , so E[|F ∩ (C ∗ \ A)| | T ] = q d−r |C|C\A|
∗ | . On T , |F ∩ A| = 1
∗
d−r
forces |F ∩ (C \ A)| ≥ q
− 1, so Markov’s inequality yields
λ∗q (n, d, 1, A) <

1
q
|C ∗ \ A|
1
q
r−
q−2
+
·
≤
+
·
<
< p1 (n, d)
∗
q(q − 1) q − 1
|C |
q(q − 1) q − 1 2 − r−
q−1

uniformly for every q ≥ 4 and every d ≥ 1 (thm1a_wrong_codimension_all_q_ge_4).
Proof of (b) (q ≥ 3, including q = 3). Fix any z ∈ Fnq with p(z) > 0, and let E(z) := {(x, s) ∈
A × (Fq \ {0, 1}) : w := (1 − s)x + sz ∈ A}, so |E(z)| = p(z)(q − 2)|A|. For every (x, s) ∈ E(z), z =
(1−s−1 )x+s−1 w with s−1 ∈ Fq \{0, 1}, so Lemma 1(iii) gives f (z) ≤ f (x)+f (w)+2η0 . Summing
over (x, s) ∈ E(z)—using f ≥ 0, injectivity of x 7→ w for each fixed s, and Lemma 1(ii)—gives
|E(z)| f (z) ≤ 2(q − 2) η0 |A| + 2η0 |E(z)|.
1
Dividing by (q − 2)|A| yields p(z)(1 − p(z)) ≤ 2η0 + 2η0 p(z), i.e. (4). Whenever 0 < η0 < 15
,
2
the roots r̃± satisfy r̃+ + r̃− = 1 − 2η0 , r̃+ r̃− = 2η0 , and r̃+ > 3 ⇐⇒ 2r̃+ − 1 − 2η0 > r̃−
1 P
14
1
(thm1b_closure_one_fifteenth). By Lemma 1(ii), |A|
z∈A p(z) ≥ 1 − η0 > 15 > 5 > r̃− , so
∗
∗
C := {z : p(z) ≥ r̃+ } is nonempty. Hence Lemma 1(iii) forces C to be an exact affine subspace,
and the exact same Markov/conservation bounds yield
η0
η0
|A△C ∗ |
1
1−r̃− + r̃+
≤
= r̃− <
η0
|C ∗ |
1 − 1−r̃
5
−
5601
1
(thm1b_delta1_exact_identity). At q = 3, d ≥ 2 and η0 = 16
, since p1 (n, d) ≥ c3 (d, 0) > 10000
and p1 (n−1, d−1) ≤ 1, the exact finite-n stability radius of [9, Theorem 1] is at least 32 (2p1 (n, d)−
1803
27
2877
1803
1) > 10000
(and > 100
as n → ∞); thm1b_q3_one_sixteenth verifies ∆1 ≤ r̃− ≤ 16000
< 10000
5601
and eliminates r ≥ d + 1 and r ≤ d − 1 against c3 (d, 0) > 10000
for every finite n ≥ d ≥ 2.

6


3

Proof of Theorem 2: Exact Determination Down to q ≥ 157

Recall from [8, 9] that for q ≥ 16 (s :=
∆Baer (q) :=

√

q−1
,
q(q + 1)(s + 1)

q ≥ 4) and d ≥ 2,
A(q) :=

∆Baer (q)
,
s+1

B(q) :=

(q − 1)(q − 2)
,
q(3q − 2)

and every non-line subset B ⊆ Fd+1
drops below 1− 1q by at least ∆Baer (q), with drop(B) ≥ A(q) u
q
for |B| = q + u (1 ≤ u ≤ q) and drop(B) ≥ B(q) for |B| ≥ 2q.
1
Proof of Theorem 2. Fix d ≥ 2, set t := 65 , and set η0 := 10
if q ≥ 169 (or q ∈ {163, 167}) and
103
n
η0 := 1000 if q = 157. Let A ⊆ Fq (n sufficiently large) have density α and λ := q d+1 α.
Case 1 (µline (A) ≥ (1 − η0 )α2 ). By Theorem 1(a), λ∗q (n, d, 1, A) ≤ p1 (n, d) → cq (d, 0) with
strict quantitative L1 stability.
Case 2 (µline (A) < (1 − η0 )α2 ). Averaging over (d + 1)-flats H ∈ Aff q (n, d + 1), each single-line
q d+1
q−1
flat has good d-flat density qd+1
(1 − 1q ) = 1 − 1q + excd (q) where excd (q) := q(qd+1
. Crucially,
−1
−1)

we cancel the O(q −3 ) term across all d ≥ 2:
1
• At d = 2, cq (2, 0) = 1 − 1q − q12 + q13 , so (1 − 1q + exc2 (q)) − cq (2, 0) = q12 − q13 + q(qq−1
3 −1) < q 2
(thm2_d2_excess_cancellation);

• For d ≥ 3, cq (d, 0) > (1 − q −1 )(1 −

P∞

i=2 q

−i ) = (1 − q −1 )(1 −

1
1
1
q(q−1) ) = 1 − q − q 2

and

1
excd (q) ≤ q(qq−1
4 −1) < q 4 (thm2_d2_excess_cancellation).

Thus for every d ≥ 2 it suffices to prove that the expected non-line drop exceeds q12 + q14 (up to
Od (q −n )).
• Subcase 2a (λ ≤ q + t): By the projective Paley–Zygmund bound [11] of [8, Lemma 3],
1 − pline (A) ≥ 1 − (1 − η0 )

(q + t)2
− Od (q −n ).
q(q − 1) + (1 − q −2 )(q + t)

• Subcase 2b (λ > q + t): By the Cauchy–Schwarz linear-plus-tail bound [9, Lemma 3] (whose
monotonicity F ′ (u) > 0 on (0, 3q] and u > 3q Chebyshev fallback hold for all real q ≥ 16;
thm2_cs_tail_monotone_and_fallback), the expected non-line drop is at least F (t).
1
For all real q ≥ 169 (s ≥ 13) with η0 = 10
, polymorphic ring reflection over arbitrary ordered
commutative rings verifies Subcase 2a (thm2_analytic_q_ge_169_subcase2a), x∗ (t) ≤ t (thm2_
analytic_q_ge_169_xstar_le_t), and Subcase 2b (thm2_analytic_q_ge_169_subcase2b) all
strictly exceed q12 + q14 . The only prime powers in [157, 168] are q ∈ {157, 163, 167}, for
103
which exact decidable rational-bracket verification confirms all three inequalities at η0 = 1000
1
(thm2_prime_157_163_167_exact, and already at η0 = 10
for q ∈ {163, 167}, thm2_prime_163_
∗
167_one_tenth). Hence lim supn→∞ λq (n, d, 1, A) < cq (d, 0) in Case 2, proving λ∗q (d, 1) = cq (d, 0)
with global L1 stability for every prime power q ≥ 157 (leaving exactly the 48 prime powers
3 ≤ q ≤ 151).

4

Proof of Theorem 3: Universal O(1)-Constant Θ(q −2 ) Breaking

1
Proof of Theorem 3. Throughout the analytic regimes we take η0 = 10
(valid for all q ≥ 4 by
Theorem 1(a)). In Case 1, cq (d, 0) ≤ 1 − 1q − q12 + q13 (d ≥ 2) strictly beats 1 − 1q − 8q12 for all
q ≥ 2 (as q12 − q13 ≥ 2q12 > 8q12 ).
Proof of (a) and (b):

7


Table 1: Quantitative progression across the finite-field affine subspace statistics series [7, 8, 9]
and the present work (Theorems 1–3).
Quantity (all d ≥ 2 unless noted)

[7]

Full-line rigidity η0 (q ≥ 7 odd / even)
Full-line rigidity η0 (q = 4, 5 / q = 3)
Exact λ∗q (d, 1) = cq (d, 0) threshold q0
Asymptotic universal break (q ≥ 3, d → ∞)
Uniform all-d ≥ 2 break (q ≥ 11)
Uniform all-d ≥ 3 / all-d ≥ 2 break (q ≥ 3)

—
—
—

[8]

[9]

This paper
√

1
200q 3
1
200q 3
1
200q 3

1/450
1/66 / 1/82 103/1000 (< 2−1
)
4
1/450 / 1/1800 1/170 / 1/460 103/1000 / 1/16
320,000
4,900 / 7,396
157 (48 q left)
1
1
1
(10×)
8000q 2
80q 2
8q2
1
1
—
(44×,
analytic)
400q 2
9q2
1
1
1
—
/
400q 2
21q2
36q2

√
s
1. All real q ≥ 16 (s = q ≥ 4): Choose the single linear-in-s threshold t := 12
∈ (0, 3q].
Polymorphic ring reflection over arbitrary ordered commutative rings verifies simultaneously
for every real s ≥ 4 that x∗ (t) ≤ t and that both Subcase 2a and Subcase 2b strictly exceed 9q12 +
q−1
(thm3_analytic_q_ge_16_all_d2_9q2) and strictly exceed 8q12 (thm3_analytic_q_
q(q 3 −1)

ge_16_asymp_8q2). This proves both (6) and (7) purely analytically for every prime power
q ≥ 16.

2. Prime powers q ∈ {11, 13}: Using the exact all-d ≥ 2 non-line drop profiles of [8, Theorem 1]
18
18
90
84
(verified in verify_zero_float.py: dmin = 407
, A11 = 2035
, B11 = 341
at q = 11; dmin = 3133
,
84
132
1
A13 = 15665 , B13 = 481 at q = 13) with t = 3 , exact decidable verification (thm3_small_q11_
q13_analytic) checks F ′ (u) > 0 on (0, 3q], Aq t < (1 − 1q )Bq (for the u > 3q Chebyshev
fallback), x∗ (t) ≤ t, and confirms that both Subcases 2a and 2b strictly beat 9q12 + q(qq−1
3 −1) (giving
C11 < 6.02, C13 < 5.84) and 8q12 (giving C11,∞ < 4.02, C13,∞ < 4.13). This completes (7) for
all q ≥ 11.
3. Prime powers q ∈ {3, 4, 5, 7, 8, 9} for (a): The 6 prior asymptotic (d → ∞) certificates of [7,
Theorem 5] (q = 3) and [8, Table 1] (q ∈ {4, 5, 7, 8, 9}) all strictly beat 1 − 1q − 8q12 (worst
constant C9,∞ < 7.54 < 8; thm3_prior_certs_asymp_8q2). This completes (6) for all q ≥ 3.
1
1
1
Proof of (c): For q ≥ 11, (7) already gives 9q12 > 15q
2 > 21q 2 > 36q 2 uniformly for all d ≥ 2.
809
For q ∈ {3, 4, 5, 7, 8, 9}, the 6 published all-d ≥ 2 certificates of [7, Theorem 5(a)] ( 1250
at q = 3)
74699
79773
85629 43723 44427
1
and [8, Table 1] ( 100000 , 100000 , 100000 , 50000 , 50000 at q = 4, 5, 7, 8, 9) all strictly beat 1 − 1q − 36q
2
1
1
(worst constant C9 < 35.39 < 36), while q ∈ {3, 4, 5} already beat 1 − q − 21q2 (C3 < 5.72 < 15,
C4 < 20.77 < 21, C5 < 17.63 < 21; thm3_prior_certs_finite_d). Finally, for q ∈ {7, 8, 9} and
d ≥ 3 (where the single-line excess is excd (q) ≤ exc3 (q) = q(qq−1
4 −1) and occurs only on the pline (A)
15
15
30
fraction of (d+1)-flats), using the exact all-d ≥ 2 non-line profiles (dmin = 287
, A7 = 1148
, B7 = 133
7
1
1
7 21
1
56
at q = 7; 200 , 800 , 88 at q = 8; 45 , 180 , 225 at q = 9) with t = 4 , exact decidable verification
(thm3_small_q7_q8_q9_all_d3_15q2) checks F ′ (u) > 0, Aq t < (1 − 1q )Bq , and verifies both
1
1
(1−pline )dmin −pline exc3 > 15q
2 (Subcase 2a) and F (t)−exc3 > 15q 2 (Subcase 2b), proving (8).

5

Proof of Theorem 4: Conic Freiman–Kneser and Phase Sharpness

Proof of Theorem 4. (a) Let Γ ⊆ Fnq satisfy 0 ∈ Γ and cΓ = Γ for all c ∈ F×
q , and let H :=
n
×
−1
−1
Stab(Γ+Γ) ≤ Fq . For any c ∈ Fq and h ∈ H, (ch)+(Γ+Γ) = c(h+c Γ+c Γ) = c(h+Γ+Γ) =
c(Γ + Γ) = Γ + Γ, so ch ∈ H; hence H is automatically an Fq -linear subspace of Fnq .
Pass to the quotient Fq -vector space V := Fnq /H, and let Γ := (Γ + H)/H ⊆ V (k := |Γ| ≥ 1).
Since 0 ∈ Γ and cΓ = Γ for all c ∈ F×
q , Γ is a union of m ≥ 0 distinct 1-dimensional Fq -subspaces
of V , so k = m(q − 1) + 1. Assume Γ + Γ ̸= H:
8


• m = 0 (k = 1) gives Γ ⊆ H; since 0 ∈ Γ gives H ⊆ Γ + Γ, this forces Γ + Γ = H, contradiction;
• m = 1 (k = q) makes Γ = L1 a 1-dimensional Fq -subspace, so Γ + Γ = L1 has stabilizer
L1 ̸= {0}, contradicting H = Stab(Γ + Γ);
• m = 2 (k = 2q − 1) makes Γ = L1 ∪ L2 , so Γ + Γ = L1 + L2 is an exact 2-dimensional
Fq -subspace of V , again contradicting Stab(Γ + Γ) = {0}.
Therefore m ≥ 3, so k ≥ 3q − 2. By Kneser’s theorem [10, 12], |Γ + Γ| ≥ (2k − 1)|H| while
1
|Γ| ≤ k|H|; hence |Γ + Γ| ≥ 2k−1
k |Γ| ≥ 2 − 3q−2 |Γ| (thm4a_conic_kneser_step).
For the upper construction in PG(2, q), let P := ({x2 = 0}\{(1, 0, 0)})∪{(0, 0, 1)} (|P | = q +1)
3
2
(2) omits
and Γ := {0} ∪ F×
q P ⊂ Fq . Then |Γ| = (q − 1)(q + 1) + 1 = q , while the secant union P
precisely the q − 1 points on the line joining (1, 0, 0) and (0, 0, 1) other than those two endpoints,
giving |P (2) | = (q 2 + q + 1) − (q − 1) = q 2 + 2 and |Γ + Γ| = (q − 1)(q 2 + 2) + 1 = q 3 − q 2 + 2q − 1
(thm4a_punctured_line_ratio). Since 0 ∈ Γ + Γ, any nonzero p ∈ Stab(Γ + Γ) satisfies p ∈ Γ + Γ
(hence its projective class lies in P (2) ), so every projective line L through p hitting a missing
point lies outside P (2) except at p, requiring at least q missing points—impossible since only q − 1
points are missing; thus Stab(Γ + Γ) = {0}. At q = 3, verify_independent.py enumerates all
213 − 1 = 8,191 nonempty cones in F33 , finding 702 trivial-stabilizer cones with exact minimum
doubling 23
9 (attained by 468 punctured-line cones).
(b) Let A = W ⊔(g +W ) (g ∈
/ W ). A line L(x, y) (x, y ∈ A) lies in A iff x, y belong to the same
coset (otherwise L(x, y) meets all q cosets cg + W of W ⊕ Fq g), giving µline (A) = 12 α2 − O(q −n ).
For z ∈ A (say z ∈ W ), (1−s)x+sz ∈ W ⊂ A whenever x ∈ W (probability 12 ) and (1−s)x+sz ∈
(1 − s)g + W misses A whenever x ∈ g + W (since s ∈
/ {0, 1} =⇒ 1 − s ∈
/ {0, 1}), so p(z) = 12
identically on A. For z ∈ cg + W with c ∈ Fq \ {0, 1}, x ∈ W gives sc ∈ {0, 1} ⇐⇒ s = c−1
(unique valid s) and x ∈ g + W gives 1 + s(c − 1) ∈ {0, 1} ⇐⇒ s = (1 − c)−1 (unique valid s), so
1
p(z) = q−2
. Finally, for z ∈
/ W ⊕ Fq g, (1 − s)x + sz ∈
/ W ⊕ Fq g ⊃ A for all x ∈ A and s ̸= 0, so
p(z) = 0.

6

Formal Verification, Computational Audits, and Open Problems

6.1

Lean 4.31.0 and Dual Zero-Float Verification Scope

• Constructive Lean 4.31.0 (Lean4/FiniteFieldAffineStatsClosure/MainTheorems.lean):
28 audited theorems (AuditAxioms.lean: zero sorry, zero warnings, zero Mathlib dependencies, zero Classical.choice; 18 theorems depend only on core propext and Quot.sound,
and 10 purely decidable/algebraic theorems use zero axioms) formalize the complete zero-error
pair conversion, off-diagonal Jensen variance identity, spectral-gap closure equivalences, exact
∆1 identities, uniform q ≥ 4 and q = 3 wrong-codimension elimination, d = 2 excess cancellation, exact determination for q ≥ 157, O(1)-constant universal Θ(q −2 ) bounds, and conic
Freiman–Kneser inequalities across Theorems 1–4. Polymorphic OrderedCommRing reflection
proves all square-root inequalities over arbitrary ordered commutative rings (in particular R).
Finite-geometry incidence, affine-bijection counting, and Kneser’s theorem are proved in
prose in Sections 2–5; three sets of external rational inputs consumed by Lean’s decidable
5601
theorems—c3 (d, 0) > 10000
, the five exact non-line triples (dmin , Aq , Bq ) for q ∈ {7, 8, 9, 11, 13},
and the twelve published prior certificates for q ∈ {3, 4, 5, 7, 8, 9} from [7, 8]—are independently
recomputed and audited in verify_zero_float.py.
• Dual AST-audited zero-float Python verifiers: verify_zero_float.py (6/6 checks PASS) and
verify_independent.py (4/4 checks PASS) use strictly Python standard-library exact integer
and Fraction arithmetic, self-auditing their ASTs for zero floating-point literals or calls. They
verify Theorems 1–4 across all regimes, directly execute Theorem 1’s spectral gap and exact
affine-subspace recovery on perturbed subspaces in F34 and F33 , exhaustively enumerate all
9


8,191 cones in F33 (sharp 23
9 ), audit punctured-line cones in PG(2, 5) and PG(2, 7), verify exact
2-coset coverage scores in F33 and F35 , and directly check exact finite-d products cq (d, 0) for
d ∈ {2, 3, 4, 5, 10}.

6.2

Open Problems

1. Closing the final 48 prime powers 3 ≤ q ≤ 151 for exact λ∗q (d, 1) = cq (d, 0): Theorem 2 reduces
exact determination across
all d ≥ 2 to just 48 prime powers (3 ≤ q ≤ 151). Pushing affine-line
√
2−1
closure rigidity from 4 ≈ 0.1036 closer to the 12 phase transition (e.g. η0 ≥ 14 would lower
q0 to ≈ 30) or pairing Case 2a with the variance of Y = |H ∩ A| could settle every remaining
q ≥ 16.
2. True doubling constant of F×
q -invariant cones with trivial stabilizer: Theorem 4(a) proves
1
|Γ + Γ|/|Γ| ≥ 2 − 3q−2 via Kneser’s theorem, while our punctured-line construction gives
q − 1 + 2q − q12 (sharp 23
9 at q = 3). Does |Γ + Γ|/|Γ| = Ω(q) hold universally for every
×
Fq -invariant cone with Stab(Γ + Γ) = {0}?
3. Uniform C ≤ 10 across all q ≥ 3 and d ≥ 2: Theorem 3 achieves C = 8 asymptotically
(d → ∞), C = 9 for all q ≥ 11, d ≥ 2, C = 15 for q = 3 and all q ≥ 7, d ≥ 3, C = 21 for
all q ≥ 3, d ≥ 3, and C = 36 for all q ≥ 3, d ≥ 2, leaving only q ∈ {4, 5} at d ≥ 3 and
q ∈ {4, 5, 7, 8, 9} at d = 2 above C = 15.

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
[8] L. Eriksson, Exact affine subspace statistics λ∗q (d, 1) = cq (d, 0) over large finite fields
Fnq , local subspace stability, and optimal Θ(q −2 ) breaking of the 1 − 1/q coprime barrier,
AIRR.SCIENCE, ARR-2026-12NAJK3WHW9HJVBS (2026).
[9] L. Eriksson, Uniform all-dimension Θ(q −2 ) breaking of the 1 − 1/q coprime barrier, exact
determination λ∗q (d, 1) = cq (d, 0) down to q ≥ 4,900, and quantitative L1 stability of parallel
s-coset unions in Fnq , AIRR.SCIENCE, ARR-2026-77AHEGFZCG81ZB5M (2026).

10


[10] M. Kneser, Abschätzung der asymptotischen Dichte von Summenmengen, Math. Z. 58 (1953),
459–484.
[11] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.
[12] T. Tao and V. H. Vu, Additive Combinatorics, Cambridge Studies in Advanced Mathematics
105, Cambridge Univ. Press (2006).
[13] Z. Xu, Affine subspace statistics in the hypercube, arXiv:2604.04198 (2026).

11

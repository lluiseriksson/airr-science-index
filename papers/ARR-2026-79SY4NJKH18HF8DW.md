# Counting Partial Hadamard Matrices in the Quadratic Regime via Row-by-Row Real-Integrand Fourier Peeling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-79SY4NJKH18HF8DW/](https://airr.science/papers/ARR-2026-79SY4NJKH18HF8DW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-79SY4NJKH18HF8DW/ARR-2026-79SY4NJKH18HF8DW-v1.pdf](https://airr.science/papers/ARR-2026-79SY4NJKH18HF8DW/ARR-2026-79SY4NJKH18HF8DW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-79SY4NJKH18HF8DW` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Probability
- **Keywords:** partial Hadamard matrices, asymptotic enumeration, Fourier analysis, Constant 23c, Bernstein inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202679sy4njkh18hf8dw.v1](https://n2t.net/ark:/77985/a1arr202679sy4njkh18hf8dw.v1)

## How to Cite

> Lluis Eriksson (2026). Counting Partial Hadamard Matrices in the Quadratic Regime via Row-by-Row Real-Integrand Fourier Peeling. AIRR.SCIENCE, ARR-2026-79SY4NJKH18HF8DW (v1). https://airr.science/papers/ARR-2026-79SY4NJKH18HF8DW/

```bibtex
@article{arr_2026_79sy4njkh18hf8dw,
  author  = {Lluis Eriksson},
  title   = {{Counting Partial Hadamard Matrices in the Quadratic Regime via Row-by-Row Real-Integrand Fourier Peeling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-79SY4NJKH18HF8DW (v1)},
  url     = {https://airr.science/papers/ARR-2026-79SY4NJKH18HF8DW/},
}
```

## Abstract

Let N_{n,4t} denote the number of n x 4t partial Hadamard matrices (H in {+-1}^{n x 4t} with H H^T = 4t I_n) and A_{n,4t}:= 2^{4nt + (n-1)^2} (8*pi*t)^{-n(n-1)/4} be the de Launey-Levin asymptotic scale. Improving de Launey-Levin (t/n^{12} -> inf), Canfield (t/n^4 -> inf), and Davis (2026, arXiv:2603.30013, t >= C_0 n^3, C_{23c} <= 3), we break the cubic barrier and prove an explicit, non-asymptotic two-sided enclosure valid for every integer n >= 2 and every integer t >= 1024 n^2 log n: exp(-n^2(n-1)^2/(160 t^2)) <= N_{n,4t} / (A_{n,4t} exp(-n(n-1)(2n-1)/(96 t))) <= exp(+n^2(n-1)^2/(180 t^2)). Consequently: (i) N_{n,4t} = (1 + o(1)) A_{n,4t} exp(-C(n,3)/(8t)) whenever t/(n^2 log n) -> inf, lowering Constant C_{23c} from <= 3 down to 1 <= C_{23c} <= 2; (ii) in the cubic regime t/n^3 -> Theta, lim N_{n,4t}/A_{n,4t} = exp(-1/(48 Theta)) holds for every Theta in (0, inf); and (iii) on the sub-cubic window n^2 log n << t << n^3, N_{n,4t}/A_{n,4t} decays super-polynomially as exp(-(1+o(1)) n^3/(48t)). Our proof replaces the C(n,2)-dimensional complex-integrand walk with an m-dimensional purely real-integrand row-by-row Fourier peeling identity, combining a universal all-peak +1 sign congruence, a deterministic Gaussian core enclosure with exact Gram-Wick variance Var_gamma(Q_m) <= m^3/(24 t^2), a one-sided nonnegative Bernstein shell bound on S^{m-1}, and a one-line Fubini-Cauchy-Schwarz far-arc bound. We also prove an exact dual-lattice peak dichotomy for repeated Hadamard matrices showing that pointwise-in-H_m upper and lower asymptotics both fail for all m >= 4 (exact ratio 0 for odd K and 2(m/4)^{m/2} for even K). All algebraic identities, general parity theorems, exact rational margins, and small-case certificates are independently machine-checked in standalone Init-only Lean 4.36.0 and AST-audited zero-float exact-Q Python.

## Full Text

AIRR.SCIENCE · ARR-2026-79SY4NJKH18HF8DW v1 [Mathematics] 10 Dec 2026

Counting Partial Hadamard Matrices in the Quadratic
Regime
via Row-by-Row Real-Integrand Fourier Peeling
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026
AIRR Identifier: ARR-2026-79SY4NJKH18HF8DW | Code & Lean 4.36.0:
github.com/lluiseriksson/partial-hadamard-quadratic-c23c

Abstract
Let Nn,4t denote the number of n × 4t partial Hadamard matrices, that is, matrices
2
H ∈ {±1}n×4t satisfying HH ⊤ = 4tIn , and let An,4t := 24nt+(n−1) (8πt)−n(n−1)/4 be the de
Launey–Levin asymptotic scale. Improving earlier polynomial-range bounds of de Launey–Levin
(t/n12 → ∞) and Canfield (t/n4 → ∞), Davis (2026, arXiv:2603.30013) recently established

2
Nn,4t /An,4t = 1 − n3 /(8t) + O(n2 /t + n5/2 /t3/2 + n6 /t2 + e−cn ) for t ≥ C0 n3 , leaving the
asymptotics below the cubic scale t ≍ n3 open and establishing the upper bound C23c ≤ 3 on
the uniform asymptotic counting exponent.
We break the cubic barrier and prove an explicit, non-asymptotic two-sided formula valid
all the way down to the quadratic-logarithmic threshold t ≥ 1024 n2 log n: for every integer
n ≥ 2 and every integer t ≥ 1024 n2 log n,
 2
 2


n (n − 1)2
n (n − 1)2
Nn,4t

 ≤ exp +
exp −
≤
.
n(n − 1)(2n − 1)
160 t2
180 t2
An,4t exp −
96 t


As immediate consequences: (i) Nn,4t = (1+o(1)) An,4t exp − n3 /(8t) whenever t/(n2 log n) →
∞ (in fact already with error O((log n)−2 ) at t = 1024 n2 log n), lowering the admissible
counting exponent from C23c ≤ 3 to C23c ≤ 2; (ii) in the cubic regime t/n3 → Θ, the exact limit
lim Nn,4t /An,4t = exp(−1/(48Θ)) holds for every Θ ∈ (0, ∞), upgrading Davis’s large-Θ linear
approximation; and (iii) on the sub-cubic window n2 log n ≪ t ≪ n3 , the ratio Nn,4t /An,4t
decays super-polynomially as exp(−Θ(n3 /t)).
Our proof replaces the n2 -dimensional complex-integrand Fourier walk of de Launey–Levin
and Davis by an m-dimensional purely real-integrand row-by-row Fourier peeling identity.
This eliminates cubic phase oscillation completely and rests on four elementary, self-contained
ingredients: (1) a universal all-peak +1 sign congruence holding for every partial Hadamard
matrix; (2) a universal deterministic Gaussian core enclosure with exact Wick variance bound
Varγ (Qm ) ≤ m3 /(24t2 ); (3) an intermediate-shell bound via one-sided nonnegative Bernstein
concentration on S m−1 ; and (4) a one-line Fubini–Cauchy–Schwarz far-arc bound. Finally,
we prove an exact dual-lattice peak dichotomy for repeated Hadamard matrices showing that
pointwise-in-Hm upper and lower asymptotics both fail for every m ≥ 4, confirming that
global minor-arc averaging is structurally unavoidable. All algebraic identities, general parity
theorems, exact rational margins, and small-case certificates are independently machine-checked
in standalone Init-only Lean 4.36.0 and AST-audited zero-float exact-Q Python.

1

Introduction and Main Results

An n × s partial Hadamard matrix is a matrix H ∈ {±1}n×s with pairwise orthogonal rows, i.e.,
HH ⊤ = sIn . Let Pn,s be the set of all n × s partial Hadamard matrices and Nn,s := |Pn,s |.
1


Table 1: Progress on uniform asymptotic counting of n × 4t partial Hadamard matrices (C23c ).
Reference

Regime

de Launey–Levin (2010) [3]
Canfield (2011) [1]
Davis (2026) [2]
This work (Theorem 1.1)

12

t/n → ∞
t/n4 → ∞
t ≥ C 0 n3
t ≥ 1024 n2 log n

Uniform asymptotic formula

C23c

An,4t
An,4t


An,4t 1 − n3 /(8t)

An,4t exp − n(n−1)(2n−1)
96t

≤ 12
≤4
≤3
≤2

Whenever n ≥ 3, orthogonality forces 4 | s, so we write s = 4t with t ∈ N. The celebrated
Hadamard conjecture asserts that N4t,4t > 0 for every t ≥ 1.
In a foundational
paper, de Launey and Levin [3] introduced a Fourier-analytic framework
n
encoding the d = 2 pairwise row inner products as a random walk on Zd , proving that for every
fixed n ≥ 2,
Nn,4t = (1 + o(1)) An,4t

2

An,4t := 24nt+(n−1) (8πt)−n(n−1)/4 .

(t → ∞),

(1)

Subsequent work sought uniform asymptotic formulas when n grows simultaneously with t in
regimes t/nα → ∞. As summarized in [2], the proofs of [3] yield Nn,4t ∼ An,4t for t/n12 → ∞, and
Canfield [1] improved this to t/n4 → ∞. Recently, Davis [2] extended the Fourier-walk method to
the cubic threshold t ≥ C0 n3 , establishing
n
n2 n5/2 n6
Nn,4t
2
=1− 3 +O
+ 3/2 + 2 + e−cn
An,4t
8t
t
t
t


!

(t ≥ C0 n3 ).

(2)

Equation (2) settles the exact threshold α = 3 for the uncorrected asymptotic Nn,4t ∼ An,4t :
when t = Θn3 with Θ ≥ C0 fixed, Nn,4t /An,4t deviates from 1 by ≈ 1/(48Θ). Accordingly, the
optimization-constants repository [5] defines Constant C23c to be the smallest admissible exponent
α ≥ 1 for which Nn,4t admits a uniform asymptotic formula (allowing explicit correction factors)
throughout t/nα → ∞, explicitly noting that while α = 3 is sharp for An,4t alone, “what remains
open is whether a corrected asymptotic formula already holds for some exponent below 3.” Prior
to the present work, the best known range was 1 ≤ C23c ≤ 3 (Table 1).

1.1

Main results

Define the corrected asymptotic scale
n(n − 1)(2n − 1)
Mn,4t := An,4t exp −
96 t


= An,4t exp −

n
3

8t

−

n
2

16t

!

(3)

,

with M1,4t := 24t = N1,4t . Our principal theorem gives a completely explicit, non-asymptotic
two-sided enclosure for Nn,4t /Mn,4t down to t ≥ 1024 n2 log n.
Theorem 1.1 (Explicit quadratic-regime counting enclosure). For every integer n ≥ 2 and every
integer t ≥ 1024 n2 log n,
n2 (n − 1)2
exp −
160 t2

!

Nn,4t
n2 (n − 1)2

 ≤ exp +
≤
n(n − 1)(2n − 1)
180 t2
An,4t exp −
96 t

!

.

(4)

Three corollaries follow immediately from (4).
Corollary 1.2 (Improvement of C23c from 3 to 2). Along any sequence (n, t) with n ≥ 2 and
t ≥ 1024 n2 log n such that either n → ∞ or t → ∞,
!


n

n(n
−
1)(2n
−
1)
Nn,4t = 1 + O(n4 /t2 ) An,4t exp −
= (1 + o(1)) An,4t exp − 3 .

96 t
2

8t


In particular, a uniform asymptotic formula holds throughout t/nα → ∞ for every α > 2, establishing 1 ≤ C23c ≤ 2.
Corollary 1.3 (Exact cubic-scale limit for all Θ > 0). For every fixed Θ ∈ (0, ∞), as n → ∞ with
t/n3 → Θ,


Nn,4t
1
lim
= exp −
.
n→∞ An,4t
48Θ
Corollary 1.4 (Sub-cubic exponential extinction of the de Launey–Levin scale). If n → ∞ with
t ≥ 1024 n2 log n and t = o(n3 ), then
Nn,4t
n3
n2
= (1 + o(1)) exp −
+O
An,4t
48 t
t

1.2

!!
3

n
= exp −(1 + o(1)) 48t
−→ 0.


Why the cubic barrier breaks: real-integrand Fourier peeling

In the n2 -dimensional walk framework [3, 2], the characteristic function is complex-valued with a
non-trivial cubic phase:





 X


ψ(λ) := Eexp i

λjk ξj ξk  ,

Im log ψ(λ) = −

j<k

X

λjk λkℓ λjℓ + · · · .

j<k<ℓ

Linearizing cos(4tT (λ)) produces an O(n6 /t2 ) remainder (stalling at t ≫ n3 ), while even sophisticated complex-martingale bounds (such as Isaev–McKay [4]) pay an exp(+ 12 V0 (Im Z)) penalty
that offsets imaginary cubic decay.

Our proof bypasses the n2 -dimensional complex walk entirely. We count Nn,4t inductively
one row at a time: given a fixed m × 4t partial Hadamard matrix Hm ∈ Pm,4t with columns
v1 , . . . , v4t ∈ {±1}m , the conditional probability pm+1 (Hm ) that a uniform random (m + 1)-th row
y ∈ {±1}4t is orthogonal to all m rows of Hm is the m-dimensional purely real Fourier integral
1
pm+1 (Hm ) =
(2π)m

Z

4t
Y

Tm c=1

cos(θ · vc ) dθ.

(5)

Because the integrand 4t
c=1 cos(θ · vc ) is real-valued and strictly positive near every peak, there is
1
zero phase oscillation. Around each peak, log cos(θ · vc ) = − 12 (θ · vc )2 − 12
(θ · vc )4 − · · · , where:
Q

• the quadratic term − 12
Pm,4t ;

2
2
c (θ · vc ) = −2t∥θ∥2 is deterministically isotropic for every Hm ∈

P

1
4
• the quartic term Qm (θ) = 12
c (θ · vc ) ≥ 0 has exact Hm -independent Gaussian expectation
2
µm = m
16t , which telescopes over m = 1, . . . , n − 1 into

P

n
n
m2
n(n − 1)(2n − 1)
=
= 3 + 2 ;
16t
96 t
8t
16t
m=1
n−1
X


3


n
• even when the cumulative exponent 48t
is arbitrarily large (in the sub-cubic regime n2 log n ≪
2
−4 and deterministic
t ≪ n3 ), every single peeling step has tiny quartic mean µm = m
16t < 10
3
m
4 2
variance Varγ (Qm ) ≤ 24t
2 , whose sum over m = 1, . . . , n − 1 is Θ(n /t ) = o(1) for t ≥
2
1024 n log n.

3


1.3

Structural sharpness and second-order behavior

A natural question is whether the core estimate for pm+1 (Hm ) holds pointwise for every Hm ∈ Pm,4t ,
or whether averaging over Hm ∈ Pm,4t is genuinely necessary to suppress non-canonical peaks
in (5). Our second theorem settles this completely with an exact dichotomy for repeated Hadamard
matrices.
Theorem 1.5 (Exact dual-lattice peak dichotomy for repeated Hadamard matrices). Let W ∈
{±1}m×m be any m × m Hadamard matrix (W W ⊤ = mIm ) and let K ≥ 1 be an integer such that
(W,K)
4t = Km is divisible by 4. Let Hm
:= [W | W | · · · | W ] ∈ Pm,4t denote K horizontal copies of
2 /(16t)
gen
2m−1
−m/2
−m
W , and let pm+1 := 2
(8πt)
e
be the generic extension probability.
(W,K) 

(W,K)

1. (Odd K extinction.) If K is odd, then pm+1 Hm
= 0: Hm
Hadamard matrix admitting no orthogonal (m + 1)-th row.

is a maximal partial

2. (Even K super-exponential excess.) If K is even, then
!!m

(W,K) 
pm+1 Hm
=

2

−K

K
K/2

m m/2 gen
m4
=2
pm+1 · exp O 3
4
t


!!

.

(W,K)

In particular, for every Hadamard order m ≥ 4, the ratio pm+1 (Hm
)/pgen
m+1 equals
m/2
2(m/4)
(2 at m = 4, 32 at m = 8, 1458 at m = 12), matching the exact ratio
|{θ ∈ Tm : W ⊤ θ ∈ πZm }|/|Λm | = 2m mm/2 /22m−1 .
Hence neither a pointwise-in-Hm upper bound nor a pointwise-in-Hm lower bound matching pgen
m+1
can hold across Pm,4t for any m ≥ 4.
Finally, we identify the exact second-order Gaussian Wick–sextic structure explaining the
O(n4 /t2 ) scale in Theorem 1.1 and matching exact finite-n combinatorial expansions.
Theorem 1.6 (Exact Gram–Wick variance and second-order constants). For every Hm ∈ Pm,4t
1 P4t
with Gram entries rc,c′ := vc · vc′ , let γ = N (0, (4t)−1 Im ), Qm (θ) := 12
(θ · vc )4 , and let
P
P4tc=1
4t
1
6
R6,m (θ) := 45 c=1 (θ · vc ) denote the exact sixth-order Taylor term of − c=1 log cos(θ · vc ) (so
3
1
m3
Eγ [R6,m ] = 45
· 15m
= 48t
2 ). Then:
16t2
1. (Exact Wick variance.)

2
2
c,c′ =1 rc,c′ = 16t m and

P4t

Varγ (Qm ) =

4t
X
m3
1
m3
4
+
r
≤
.
′
32 t2 1536 t4 c,c′ =1 c,c
24 t2

(W,K)

2. (Sylvester cancellation.) For Hm
1
γ [R6,m ] =
2 Varγ (Qm ) − E
m
K
−K
in log 2
.
K/2

(6)

4
2 3
c,c′ rc,c′ = 16t m achieves equality in (6), yielding
1
1
−2 term
64 + 192 − 48 t2 = 0, matching the exact absence of a K

,

P


1 m3

3. (Exact n = 4 second-order asymptotic.) For m = 3 (n = 4), every H3 ∈ P3,4t satisfies
P
1
17
18
1
4
2
c,c′ rc,c′ = 336t , giving 2 Varγ (Q3 ) − Eγ [R6,3 ] = 32t2 − 32t2 = − 32t2 and consequently the
1
−3 ) as t → ∞.
exact asymptotic expansion log(N4,4t /M4,4t ) = − 32t
2 + O(t

2

Row-by-Row Fourier Representation and All-Peak +1 Sign
Lemma

Throughout Sections 2–6, fix integers n ≥ 2, 1 ≤ m ≤ n − 1, and t ≥ 1. For Hm ∈ Pm,4t , let
r1 , . . . , rm ∈ {±1}4t denote its rows and v1 , . . . , v4t ∈ {±1}m its columns.
4


Lemma 2.1 (Row-by-row real-integrand Fourier identity). For every m ≥ 1 and t ≥ 1,
Nm+1,4t = 24t

pm+1 (Hm ),

X

pm+1 (Hm ) =

Hm ∈Pm,4t

1
(2π)m

4t
Y

Z

Tm c=1

cos(θ · vc ) dθ,

where Tm = (R/2πZ)m is identified with [−π, π]m .
⊤ | y]⊤ lies in P
Proof. An (m + 1) × 4t matrix [Hm
m+1,4t if and only if Hm ∈ Pm,4t and Hm y = 0 in
R
m
m
Z . For each z ∈ Z , 1z=0 = (2π)−m [−π,π]m eiθ·z dθ. Averaging uniformly over y ∈ {±1}4t and
exchanging the finite sum with the integral gives

1
pm+1 (Hm ) =
(2π)m

Z
[−π,π]m

Ey

" 4t
Y

#
iyc (θ·vc )

e

c=1

1
dθ =
(2π)m

4t
Y

Z

[−π,π]m c=1

cos(θ · vc ) dθ.

Define the canonical peak set Λm ⊂ Tm by
n

Λm := λ = (λ1 , . . . , λm ) ∈ 0, π2 , π, − π2


m

o

: |S(λ)| is even ,

where S(λ) := {j ∈ {1, . . . , m} : λj ∈ { π2 , − π2 }}. Since the parity of |S(λ)| is equidistributed over
{0, π2 , π, − π2 }m for every m ≥ 1, we have |Λm | = 12 · 4m = 22m−1 , and
2
2(n−1) .

m=1 |Λm | = 2

Qn−1

Pn−1

m=1

(2m−1)

=

Lemma 2.2 (Universal all-peak +1 sign lemma). For every Hm ∈ Pm,4t , every λ ∈ Λm , and
every u ∈ Rm ,
4t
Y

cos (λ + u) · vc =


c=1

4t
Y

cos(u · vc ).

(7)

c=1

Proof. Write λj = kj π2 with kj ∈ {0, 1, 2, −1}, and express kj = 2bj + 1j∈S(λ) where bj ∈ {0, 1, −1}.
P
Since |S(λ)| is even and every vjc ∈ {±1} is odd, j∈S(λ) vjc is even for every column c. Hence
Mc :=

m
m
X
1 X
1X
bj vjc +
kj vjc =
vjc ∈ Z,
2 j=1
2 j∈S(λ)
j=1

so λ · vc = πMc and cos((λ + u) · vc ) = (−1)Mc cos(u · vc ). It remains to prove that 4t
c=1 Mc is
even.
P
For each row j ∈ {1, . . . , m}, write vjc = 1 − 2ajc with ajc ∈ {0, 1} and let Aj := 4t
c=1 ajc be
P4t
the number of −1 entries in row j, so c=1 vjc = 4t − 2Aj . Summing Mc over c = 1, . . . , 4t yields
P

4t
X

Mc =

c=1

m
X

bj (4t − 2Aj ) +

j=1

=

m
X

1 X
(4t − 2Aj )
2 j∈S(λ)

bj (4t − 2Aj ) + 2t |S(λ)| −

j=1

X
j∈S(λ)

Aj ≡

X

Aj

(mod 2).

j∈S(λ)

If m = 1, then |S(λ)| even forces S(λ) = ∅, so the sum is 0. If m ≥ 2, then for any two distinct
rows i ̸= j, orthogonality gives
0=

4t
X

(1 − 2aic )(1 − 2ajc ) = 4t − 2Ai − 2Aj + 4

c=1

4t
X

aic ajc ,

c=1

and dividing by 2 yields Ai + Aj = 2t + 2 4t
a common
c=1 aic ajc ≡ 0 (mod 2). Thus all Aj share
P
Q
Mc =
parity p ∈ {0, 1}, and therefore j∈S(λ) Aj ≡ |S(λ)| p ≡ 0 (mod 2). Consequently 4t
c=1 (−1)
+1, proving (7).
P

5


Partition Tm (up to measure-zero boundaries) into 4m closed cubes C(λ) := λ + [−π/4, π/4]m
indexed by λ ∈ {0, π2 , π, − π2 }m . Since 1/4 < π/4, the Euclidean balls B1/4 (λ) for λ ∈ Λm lie strictly
inside the interiors of their respective even-parity cubes C(λ) and are pairwise disjoint on Tm . Fix
the core radius
s
16(m + log t)
δcore :=
.
(8)
t
Whenever δcore ≤ 1/4, we decompose Tm disjointly into cores, intermediate shells, and far minor
arcs:
Tm =

G

Bδcore (λ) ⊔

λ∈Λm

B1/4 (λ) \ Bδcore (λ) ⊔ Rm ,

G

Rm := Tm \


λ∈Λm

G

B1/4 (λ).

λ∈Λm

By Lemma 2.2, the integral over every ball around λ ∈ Λm equals the integral around the origin,
yielding for every Hm ∈ Pm,4t the exact decomposition
pm+1 (Hm ) = 22m−1 Icore (Hm ) + 22m−1 Ishell (Hm ) + Ifar (Hm ),

(9)

where

3

1
Icore (Hm ) :=
(2π)m

Z

Ishell (Hm ) :=

1
(2π)m

Z

Ifar (Hm ) :=

1
(2π)m

Z

4t
Y

Bδcore (0) c=1

cos(θ · vc ) dθ,
4t
Y

B1/4 (0)\Bδcore (0) c=1
4t
Y

Rm c=1

cos(θ · vc ) dθ,

cos(θ · vc ) dθ.

Universal Deterministic Core Enclosure

We first record the elementary Taylor enclosure for log cos u.
Lemma 3.1 (Elementary sextic enclosure for log cos u). For every u ∈ R with |u| ≤ 1/2,
1
1
1
1
1
− u2 − u4 − u6 ≤ log cos u ≤ − u2 − u4 .
2
12
40
2
12

(10)

2

Moreover, cos u ≤ e−u /2 holds for all |u| ≤ π/2.
d
Proof. By evenness, take u ≥ 0. For u ∈ [0, π/2), tan u ≥ u, so du
(− log cos u− 12 u2 ) = tan u−u ≥ 0,
2
d
proving cos u ≤ e−u /2 . Likewise, du
(tan u − u − 31 u3 ) = tan2 u − u2 ≥ 0, so integrating from 0 to
1 4
u gives − log cos u ≥ 12 u2 + 12
u , proving the upper bound in (10).
1 4
1 6
For the lower bound on [0, 1/2], set h(u) := 12 u2 + 12
u + 40
u + log cos u. Then h(0) = 0 and
1 3
3 5
′
h (u) cos u = (u + 3 u + 20 u ) cos u − sin u. By the alternating Taylor series, cos u ≥ 1 − 12 u2 +
1 4
1 5
1 6
1 3
3
24 u − 720 u and sin u ≤ u − 6 u + 120 u on [0, 1/2]. Expanding the product cancels the u and u
terms identically and leaves

1
1
25 9
1 11
1
1
1
h (u) cos u ≥ u5 − u7 +
u −
u ≥ u5
−
−
60
16
4320
4800
60 64 307200


′


> 0,

1
1
1
1
since 60
− 64
= 960
> 307200
. Hence h(u) ≥ 0 on [0, 1/2].

Now let γ := N (0, (4t)−1 Im ) denote the centered Gaussian probability measure on Rm with
2
density (2t/π)m/2 e−2t∥θ∥2 , and define the nonnegative polynomials
Qm (θ) :=

4t
1 X
(θ · vc )4 ,
12 c=1

Sm (θ) :=
6

4t
1 X
(θ · vc )6 .
40 c=1


Lemma 3.2 (Gaussian moments and exact Gram–Wick variance). For every Hm ∈ Pm,4t with
Gram entries rc,c′ := vc · vc′ ,
1.

2
2
m
c=1 (θ · vc ) = 4t∥θ∥2 for all θ ∈ R ;

P4t

2. µm := Eγ [Qm ] =
3.

m2
3m3
;
and Eγ [Sm ] =
16t
128t2

P4t
2
2
4
2 3
c,c′ =1 rc,c′ = 16t m,
c,c′ =1 rc,c′ ≤ 16t m , and

P4t

4t
X
1
m3
m3
4
+
.
r
′ ≤
c,c
32 t2 1536 t4 c,c′ =1
24 t2

Varγ (Qm ) =
⊤ = 4tI , we have
Proof. (1) Since Hm Hm
m

c=1 (θ · vc )

P4t

2 = θ ⊤ (H H ⊤ )θ = 4t∥θ∥2 .
m m
2

∥v ∥2

c 2
(2) Under θ ∼ γ, each Xc := θ · vc is centered Gaussian with variance σ 2 := 4t
= m
4t .
2
3
3m
15m
4
4
6
6
Therefore E[Xc ] = 3σ = 16t2 and E[Xc ] = 15σ = 64t3 . Summing over c = 1, . . . , 4t gives
2
4t 3m2
3m3
4t 15m3
Eγ [Qm ] = 12
· 16t2 = m
16t and Eγ [Sm ] = 40 · 64t3 = 128t2 .
(3) For any jointly centered Gaussian pair (X, Y ) with Var(X) = Var(Y ) = σ 2 and Cov(X, Y ) =
ρ, write Y = αX + βW with α = ρ/σ 2 , β 2 = 1 − α2 , and W ∼ N (0, σ 2 ) independent of X.
Expanding directly yields

E[X 4 Y 4 ] = α4 E[X 8 ] + 6α2 β 2 E[X 6 ]E[W 2 ] + β 4 E[X 4 ]E[W 4 ]
= σ 8 105α4 + 90α2 (1 − α2 ) + 9(1 − α2 )2 = σ 8 (24α4 + 72α2 + 9),


so Cov(X 4 , Y 4 ) = 24ρ4 + 72σ 4 ρ2 . Applying this to Xc , Xc′ with σ 2 = m
4t and ρ =
2
4
4t
m2 rc,c
rc,c
′
′
1 X
Varγ (Qm ) =
72
+
24
4
144 c,c′ =1
(4t)
(4t)4

!

=

rc,c′
4t

gives

4t
4t
X
1
m2 X
2
r
+
r4 ′ .
′
512t4 c,c′ =1 c,c
1536t4 c,c′ =1 c,c

⊤ H ) ′ , cyclicity of the trace yields
Since rc,c′ = (Hm
m c,c
4t
X

⊤ 2
2
⊤
2
= Tr (Hm Hm
) = Tr(16t2 Im ) = 16t2 m.
rc,c
′ = Tr (Hm Hm )


c,c′ =1
4 ≤ m2 r 2
Furthermore, |rc,c′ | = |vc · vc′ | ≤ m, so rc,c
′
c,c′ and

4
2 3
c,c′ rc,c′ ≤ 16t m . Substituting both
m3
m3
m3
identities into the variance formula gives (6) and Varγ (Qm ) ≤ 32t
2 + 96t2 = 24t2 .

P

Proposition 3.3 (Universal deterministic core enclosure). Suppose 1 ≤ m ≤ n − 1, t ≥ 2816,
√
2
−3
m δcore ≤ 1/2, and µm = m
16t ≤ 10 . Then for every Hm ∈ Pm,4t ,
m2
m3
−
exp −
16t 42 t2

!

m2
m3
≤ (8πt)m/2 Icore (Hm ) ≤ exp −
+
16t 47 t2

!

.

(11)

Proof. Let E := Bδcore (0). Since (2π)−m (π/(2t))m/2 = (8πt)−m/2 , changing to the Gaussian
measure γ = N (0, (4t)−1 Im ) gives
"

(8πt)m/2 Icore (Hm ) = Eγ 1E (θ) e

2t∥θ∥22

4t
Y

#

cos(θ · vc ) .

c=1

√
√
For every θ ∈ E and every column vc ∈ {±1}m , |θ · vc | ≤ ∥θ∥2 m ≤ δcore m ≤ 1/2. Applying
2
Lemma 3.1 to each factor and using Lemma 3.2(1) to cancel e2t∥θ∥2 identically, we obtain
Eγ 1E e−Qm −Sm


≤ (8πt)m/2 Icore (Hm ) ≤ Eγ 1E e−Qm .


7


(12)


Upper bound. Since e−Qm > 0, we drop 1E . For any x ≥ 0 and µ ≥ 0, Taylor’s theorem
with Lagrange remainder gives e−x = e−µ − e−µ (x − µ) + 12 e−ξ (x − µ)2 for some ξ ≥ 0; since
e−ξ ≤ 1 = e−µ eµ , we have
1
e−x ≤ e−µ 1 − (x − µ) + eµ (x − µ)2 .
2


Taking Eγ at x = Qm ≥ 0 and µ = µm = Eγ [Qm ] and applying Lemma 3.2(3) together with
1 + z ≤ ez gives
Eγ [e

−Qm

−µm

]≤e


eµm m3
1
1 + eµm Varγ (Qm ) ≤ exp −µm +
2
48 t2


!

m2
m3
≤ exp −
+
16t 47 t2

!

,

because µm ≤ 10−3 implies eµm < 48/47.
Lower bound. Under θ ∼ γ, the random variable X := 4t∥θ∥22 has the χ2m distribution, so
2
E[eX/4 ] = 2m/2 . By exponential Markov’s inequality and 4tδcore
= 64(m + log t),
ηE := γ(E c ) = P X ≥ 64(m + log t) ≤ 2m/2 e−16(m+log t) ≤ e−15m t−16 ,

(13)


since 12 log 2 < 1. In particular, pE := γ(E) = 1 − ηE ≥ 1 − t−16 > 1/2. Applying Jensen’s
inequality under the conditional probability measure γ(· | E) and using Qm + Sm ≥ 0 to drop 1E
in the numerator gives


Eγ 1E e

−Qm −Sm 

Eγ [1E (Qm + Sm )]
≥ pE exp −
pE


µm + Eγ [Sm ]
≥ pE exp −
.
pE


Using 1 − ηE ≥ e−2ηE and 1/(1 − ηE ) ≤ 1 + 2ηE (valid for ηE ∈ [0, 1/2]), along with µm + Eγ [Sm ] ≤
3m3
−3 implies m3 /t2 = 16µ · m/t < 1), we obtain
10−3 + 128t
m
2 < 1 (since µm ≤ 10


−Qm −Sm 

Eγ 1E e

3m3
− 4ηE
≥ exp −µm −
128 t2

!

m2
m3
≥ exp −
−
16t 42 t2

!

,

3
1
1
− 128
= 2688
> 4 · 2816−14 ≥ 4t−14 ≥ 4ηE t2 /m3 .
where the final step uses 42

4

Intermediate Shell via One-Sided Nonnegative Bernstein on
S m−1

To control Ishell (Hm ) on B1/4 (0) \ Bδcore (0), define the even, piecewise-smooth truncated quadratic
g6 : R → [0, ∞) by

2

|w| ≤ 3,

w ,
1
2
3
g6 (w) := 2w − 3 |w| , 3 < |w| < 6,


0,
|w| ≥ 6.
Clearly g6 is continuous (since 2 · 9 − 27/3 = 9 at |w| = 3 and 2 · 36 − 216/3 = 0 at |w| = 6), satisfies
0 ≤ g6 (w) ≤ w2 everywhere (since 2 − |w|/3 ∈ [0, 1] on [3, 6]), and has derivative |g6′ (w)| = 2|w| ≤ 6
on (0, 3), |g6′ (w)| = |4|w| − w2 | ≤ 12 on (3, 6), and 0 on (6, ∞); hence g6 is 12-Lipschitz on R.
Moreover, for every r ∈ [0, 1/4] and w ∈ R:
1
| cos(rw)| ≤ exp − r2 g6 (w) .
2


(14)

Indeed, if |w| ≥ 6 then g6 (w) = 0 and (14) is trivial; if |w| < 6 then |rw| < 3/2 < π/2, so
1 2
2
Lemma 3.1 gives | cos(rw)| ≤ e−(rw) /2 ≤ e− 2 r g6 (w) .
Define the good matrix set Gm ⊆ Pm,4t and bad complement Bm := Pm,4t \ Gm by
(

Gm :=

Hm ∈ Pm,4t : ∀θ̂ ∈ S
8

m−1

4t
X

3
,
g6 (θ̂ · vc ) ≥ t .
2
c=1
)


Lemma 4.1 (Bad-set bound via one-sided nonnegative Bernstein). For every m ≥ 1 and t ≥ 1,
√
|Bm | ≤ 24mt (193 m)m e−t/16 .
(15)
Proof. Consider a uniform random matrix Hm ∈ {±1}m×4t with i.i.d. columns v1 , . . . , v4t ∼
P
unif({±1}m ). Fix θ̂ ∈ S m−1 and let W := θ̂ · v1 = m
j=1 θ̂j v1j . Expanding the symmetric
Rademacher moments directly gives
E[W 2 ] =

m
X



θ̂j2 = 1,

E[W 4 ] = 3 

j=1

m
X

2

θ̂j2  − 2

j=1



E[W 6 ] = 15 

m
X

3

θ̂j2  − 30

j=1

X

θ̂i4 θ̂j2 − 14

m
X

θ̂j4 ≤ 3,

j=1
m
X

θ̂j6 ≤ 15.

j=1

i̸=j

Because 0 ≤ w2 − g6 (w) ≤ w2 1|w|>3 ≤ w6 /34 = w6 /81, the random variable Y := g6 (W ) ≥ 0
satisfies
E[W 6 ]
15
22
E[Y ] ≥ 1 −
≥1−
= ,
E[Y 2 ] ≤ E[W 4 ] ≤ 3.
81
81
27
For every y ≥ 0 and λ > 0, Taylor’s theorem gives e−λy ≤ 1 − λy + 12 λ2 y 2 . Setting λ = 1/10 yields
E[e

−λY

22
3
359
359
.
]≤1−
+
=1−
≤ exp −
270 200
5400
5400


By Chernoff’s bound on the 4t i.i.d. columns,
P

4t
X

!

g6 (θ̂ · vc ) ≤ 2t

≤ e2t/10 E[e−Y /10 ]

4t

 

≤ exp 4t

c=1

1
359
−
20 5400


= exp −

89
t ≤ e−t/16 ,
1350


since 89 · 16 = 1424 > 1350.
1
Now let ϵ := 96√
and choose a maximal ϵ-separated subset Nϵ ⊂ S m−1 . The open balls
m
Bϵ/2 (x) (x ∈ Nϵ ) are pairwise disjoint and contained in B1+ϵ/2 (0) ⊂ Rm , so comparing volumes
yields


√
√
2 m
= (1 + 192 m)m ≤ (193 m)m .
|Nϵ | ≤ 1 +
ϵ
√
m−1
′
For any θ̂ ∈ S
, pick θ̂ ∈ Nϵ with ∥θ̂ − θ̂′ ∥2 ≤ ϵ. Because g6 is 12-Lipschitz and ∥vc ∥2 = m,
4t
X

g6 (θ̂ · vc ) −

c=1

4t
X

√
t
g6 (θ̂′ · vc ) ≤ 4t · 12 · ϵ m = .
2
c=1

′
′
Hence Hm ∈ Bm implies 4t
c=1 g6 (θ̂ · vc ) < 2t for at least one θ̂ ∈ Nϵ . Taking a union bound over
Nϵ and multiplying by 24mt yields (15).

P

Lemma 4.2 (Intermediate-shell decay on Gm ). For every Hm ∈ Gm ,
(8πt)m/2 |Ishell (Hm )| ≤ e−5m t−6 .

(16)

Proof. For any θ ∈ B1/4 (0)\{0}, write θ = rθ̂ with r = ∥θ∥2 ∈ (0, 1/4] and θ̂ ∈ S m−1 . Applying (14)
and the definition of Gm yields
4t
Y

4t
1 2X
cos(θ · vc ) ≤ exp − r
g6 (θ̂ · vc )
2 c=1
c=1

Integrating over ∥θ∥2 ≥ δcore and substituting z =
1
|Ishell (Hm )| ≤
(2π)m

Z

e

− 34 t∥θ∥22

∥θ∥2 ≥δcore

9

q

!

3
≤ exp − t∥θ∥22 .
4


3
2 t θ gives

dθ = (3πt)

−m/2


P

3 2
χ2m ≥ tδcore
2


.


2
Since 32 tδcore
= 24(m + log t), the exponential Markov bound P(χ2m ≥ A) ≤ 2m/2 e−A/4 gives

(8πt)m/2 |Ishell (Hm )| ≤

8
3

 m/2

· 2m/2 e−6(m+log t) =


16
3

m/2

e−6m t−6 ≤ e−5m t−6 ,

because 21 log(16/3) < 0.84 < 1.

5

Far Minor Arcs via One-Line Fubini and Cauchy–Schwarz

Lemma 5.1 (Global far-arc bound). For every m ≥ 1 and t ≥ 1,
|Ifar (Hm )| ≤ 24mt e−t/9 .

X

(17)

Hm ∈Pm,4t

Proof. Extending the sum from Pm,4t to all 24mt matrices in {±1}m×4t and applying Fubini’s
theorem to the independent columns v1 , . . . , v4t yields
X

1
(2π)m

|Ifar (Hm )| ≤

Hm ∈Pm,4t

Z

X

Rm

4t
Y

| cos(θ · vc )| dθ = 24mt

Hm ∈{±1}m×4t c=1

1
(2π)m

Z

ϕ(θ)4t dθ,

Rm

where ϕ(θ) := Ev∼unif({±1}m ) [| cos(θ · v)|]. By Cauchy–Schwarz and the half-angle identity,
1 + Re
1 + Ev [cos(2θ · v)]
ϕ(θ) ≤ Ev cos (θ · v) =
=
2
2


2

j=1 Evj [e

Qm


2iθj vj ]

2

=

1+

j=1 cos(2θj )

Qm

2

.

Now let θ ∈ Rm , and pick the cube C(λ) = λ + [−π/4, π/4]m containing θ, writing θ = λ + u
with u ∈ [−π/4, π/4]m . For each coordinate j, 2uj ∈ [−π/2, π/2] so cos(2uj ) ≥ 0, and cos(2θj ) =
+ cos(2uj ) if λj ∈ {0, π} while cos(2θj ) = − cos(2uj ) if λj ∈ {±π/2}. Hence
m
Y

cos(2θj ) = (−1)|S(λ)|

j=1

m
Y

cos(2uj ).

j=1

There are two cases:
• Odd cube (λ ∈
/ Λm , |S(λ)| odd):

j=1 cos(2θj ) ≤ 0, so ϕ(θ)

Qm

2 ≤ 1/2 and ϕ(θ)4t ≤ 2−2t < e−t/9 .
2

• Punctured even cube (λ ∈ Λm , ∥u∥2 ≥ 1/4): By Lemma 3.1, cos(2uj ) ≤ e−2uj , so
Qm
−2∥u∥22 ≤ e−1/8 ≤ 1 − 1 + 1 = 113 . Therefore
j=1 cos(2uj ) ≤ e
8
128
128
ϕ(θ)2 ≤

1 + 113/128
241
15
15
=
=1−
≤ exp −
,
2
256
256
256


15
and hence ϕ(θ)4t = (ϕ(θ)2 )2t ≤ exp(− 128
t) ≤ e−t/9 , since 15 · 9 = 135 > 128.

Since (2π)−m Vol(Rm ) ≤ (2π)−m Vol(Tm ) = 1, integrating ϕ(θ)4t ≤ e−t/9 over Rm proves (17).

6

Threshold Dominance and Inductive Proof of Theorem 1.1

We verify all threshold inequalities analytically at C0 = 1024 with uniform rational margins.
Lemma 6.1 (Analytic threshold dominance at C0 = 1024). Let n ≥ 2, 1 ≤ m ≤ n − 1, and
t ≥ 1024 n2 log n. Then:
√
2
−3
1. t ≥ 2816, µm = m
m δcore ≤ 1/2;
16t ≤ 10 , δcore ≤ 1/4, and
10


2. all three error ratios satisfy
24t |Bm |
≤ t−6 ,
Mm+1,4t

|Bm |
≤ t−6 ,
Mm,4t

24(m+1)t e−t/9
≤ t−6 .
Mm+1,4t

(18)

1
1
2
Proof. Since log 2 = 2 artanh(1/3) > 2( 13 + 81
+ 1215
) > 11
16 , we have t ≥ t0 (n) := 1024 n log n ≥
2
n
−4 < 10−3 . Using log x ≤ x − 1 at x = log n
1024 · 4 · 11
16 = 2816. Also µm ≤ 16·1024 n2 log 2 < 10
gives log log n ≤ log n − 1, whence log t0 (n) = log 1024 + 2 log n + log log n < 6 + 3 log n and
log(8πt0 (n)) < 10 + 3 log n.
√
For δcore ≤ 1/4 (equivalently (256m + 256 log t)/t ≤ 1) and m δcore ≤ 1/2
(equivalently

b−a−b log t
d a+b log t
(64m2 + 64m log t)/t ≤ 1), note that for any a, b > 0 the derivative dt
=
is
t
t2
strictly negative for all t ≥ e; hence both left-hand sides are strictly decreasing in t ≥ 2816, and it
suffices to check at t = t0 (n). Using m ≤ n−1, 256(n−1)+256(6+3 log n) = 256n+1280+768 log n,
n ≥ 2, and log 2 > 11
16 :

256m + 256 log t0 (n)
256(n − 1) + 1536 + 768 log n
256n + 1280 + 768 log n
≤
=
2
2
n log n
n log n
n2 log n
128
320
448 · 16
≤
+
+ 192 <
+ 192 < 844 < 1024,
log 2 log 2
11
64m2 + 64m log t0 (n)
64n2 + 384n + 192n log n
≤
n2 log n
n2 log n
192
256 · 16
64
+
+ 96 <
+ 96 < 469 < 1024.
≤
log 2 log 2
11
2

For (18), recalling Mk,4t = 24kt+(k−1) (8πt)−k(k−1)/4 exp(− k(k−1)(2k−1)
) and Lemma 4.1, taking
96t
logarithms shows that all three inequalities in (18) follow simultaneously from the single bound
√
m(m + 1)
m(m + 1)(2m + 1)
t
log(8πt) + m log(193 m) +
+ 6 log t ≤
,
4
96t
16

(19)

t
because −m2 log 2 ≤ 0, −(m − 1)2 log 2 ≤ 0, m(m−1)
, and 16
≤ m(m+1)
≤ 9t . Dividing (19) by t,
4
4
2
every term on the left has the form c1 /t, c2 /t , c3 (log t)/t, or c4 (log(8πt))/t with ci > 0, each
d log(κt)
= 1−log(κt)
< 0 for κ ≥ 1, t ≥ e), so it suffices to check
strictly decreasing for t ≥ e (since dt
t
t2
√
2
at t = t0 (n). Using m(m + 1) ≤ n , m(m + 1)(2m + 1) ≤ 2n3 , log(193 m) < 5.3 + 0.5 log n, and
2n3
2
96t0 (n) < 0.001 n, dividing the left-hand side of (19) by n log n gives
n2
4 (10 + 3 log n) + n(5.3 + 0.5 log n) + 0.001 n + 6(6 + 3 log n)
n2 log n

≤

2.5 + 2.65 + 9
14.15 · 16
1024
+ 0.75 + 0.25 + 0.001 + 4.5 <
+ 5.501 < 26.1 < 64 =
.
log 2
11
16

This establishes (19) and completes the proof.
Proof of Theorem 1.1. Fix n ≥ 2 and t ≥ 1024 n2 log n, and define Rk := Nk,4t /Mk,4t for k =
1, . . . , n. We prove by induction on k ∈ {1, . . . , n} that
k 2 (k − 1)2
exp −
160 t2

!

k 2 (k − 1)2
≤ Rk ≤ exp +
180 t2

!

.

(20)

The base case k = 1 holds with equality since N1,4t = 24t = M1,4t and (1 − 1)2 = 0.
n4
1
Assume (20) holds for some m ∈ {1, . . . , n − 1}. Observe first that Rm ≥ exp(− 160t
2) > 2
(in fact Rm > 0.9999), because t ≥ 1024 n2 log 2 > 700 n2 . Also, using the elementary algebraic
identity (m + 1)m(2m + 1) − m(m − 1)(2m − 1) = 6m2 , the exact step ratio of Mk,4t is
Mm+1,4t
2
= 24t · 22m−1 (8πt)−m/2 e−m /(16t) .
Mm,4t
11


By Lemma 2.1, the decomposition (9), and 0 ≤ pm+1 (Hm ) ≤ 1 on Bm ,
Nm+1,4t = 24t

22m−1 Icore (Hm ) + 22m−1 Ishell (Hm ) + Ifar (Hm ) + 24t

X


Hm ∈Gm

pm+1 (Hm ).

X
Hm ∈Bm

Divide through by Mm+1,4t and apply Proposition 3.3, Lemma 4.2 (noting eµm ≤ 2), Lemma 5.1,
and Lemma 6.1:
Upper induction step. Using |Gm | ≤ Nm,4t and pm+1 (Hm ) ≤ 1 on Bm ,
!

Rm+1 ≤ Rm

m3
exp
47t2

!

≤ Rm

m3
exp
47t2

!

+ 2e

−5m −6

+

t

24t |Bm |
24(m+1)t e−t/9
+
Mm+1,4t
Mm+1,4t

!

+ 2t

−6

+ 2t−6 .

Since Rm ≥ 1/2, we have 2t−6 ≤ 4t−6 Rm , and since ex + y ≤ ex+y for x, y ≥ 0,
m3
+ 6t−6
Rm+1 ≤ Rm exp
47t2

!

m3
≤ Rm exp
45t2

!

,

1
6
1
2 2
2
2
where the last step uses 47
+ 2816
4 < 45 (as m ≥ 1 and t ≥ 2816). Because (m+1) m −m (m−1) =
2

2

m
4m3 , multiplying by the inductive upper bound on Rm gives Rm+1 ≤ exp + (m+1)
.
180t2
Lower induction step. Dropping the nonnegative sum over Bm and using |Gm | = Nm,4t − |Bm |,

Rm+1 ≥

|Bm |
Rm −
Mm,4t
−6

≥ (Rm − t

!

m3
exp − 2
42t

m3
) exp − 2
42t

!

!

− 2e−5m t−6 −

!


24(m+1)t e−t/9
Mm+1,4t

!

− 2t

−6

− t−6 .

Since Rm ≥ 1/2, exp(−m3 /(42t2 )) ≥ 1/2, and 1 − u ≥ e−2u for u ∈ [0, 1/2], we have Rm − t−6 ≥
−6
Rm e−4t , exp(−m3 /(42t2 ))−2t−6 ≥ exp(−m3 /(42t2 )−8t−6 ), and subtracting t−6 from a quantity
−6
≥ 41 Rm multiplies by at least 1 − 4t−6 ≥ e−8t . Thus
m3
Rm+1 ≥ Rm exp − 2 − 20t−6
42t

!

m3
≥ Rm exp − 2
40t

!

,
2

2

(m+1) m
1
20
1
2 2
2
2
3
using 42
+ 2816
.
4 < 40 . Applying 4m = (m + 1) m − m (m − 1) yields Rm+1 ≥ exp −
160t2
Setting k = n in (20) proves Theorem 1.1.
2


2

1
Proof of Corollaries 1.2–1.4. Under t ≥ 1024 n2 log n, n (n−1)
≤ 10242 (log
→ 0 as n → ∞, and
t2
n)2
n
2
2
(2)
n (n−1)
1
→ 0 as t → ∞ for fixed n. Moreover, 16t
≤ 32·1024
log n → 0 as n → ∞ (and trivially → 0
t2
as t → ∞ for fixed n), yielding Corollary 1.2. For any fixed Θ > 0 and t/n3 → Θ, t ≥ 1024 n2 log n
n3
1
holds for all large n, while n(n−1)(2n−1)
= 48t
+O(n2 /t) → 48Θ
, proving Corollary 1.3. Corollary 1.4
96t
2
3
follows identically when n log n ≪ t ≪ n .

7

Structural Sharpness and Second-Order Calibration

Proof of Theorem 1.5. Decompose a candidate (m + 1)-th row y ∈ {±1}Km into K blocks
P
(b) ∈ Zm . Then H (W,K) y = PK W y (b) = W s.
y (1) , . . . , y (K) ∈ {±1}m , and set s := K
m
b=1 y
b=1
(W,K)
⊤
Since W W = mIm is invertible over R, we have Hm
y = 0 if and only if s = 0, meaning
PK
(b)
b=1 yj = 0 independently for every j ∈ {1, . . . , m}.
12


1. If K is odd, a sum of K elements of {±1} is always odd and can never equal 0; hence
(W,K)
pm+1 (Hm
) = 0.
(W,K)
K 
K
)=
K/2 zero-sum choices out of 2 , so pm+1 (Hm
p
K m
K 
−K
−K
−3
2
. By Stirling’s expansion 2
2/(πK) exp(−1/(4K) + O(K )) with
K/2
K/2 =

2. If K is even, each coordinate j has
K = 4t/m,

(W,K) 
pm+1 Hm
=
1
Dividing by pgen
m+1 = 2 2/(πt)


m
2πt

m/2

m/2 −m2 /(16t)

e

m2
m4
exp −
+O 3
16t
t

!!

.

yields 2(m/4)m/2 exp(O(m4 /t3 )).

Finally, the dual-lattice peak set L∗ (W ) := {θ ∈ Tm : W ⊤ θ ∈ πZm } is the preimage of πZm
under the linear map θ 7→ W ⊤ θ, whose fundamental parallelotope has volume (2π)m | det W | =
(2π)m mm/2 ; dividing by π m gives |L∗ (W )| = 2m mm/2 , and |L∗ (W )|/|Λm | = 2m mm/2 /22m−1 =
2(m/4)m/2 . For Sylvester H4 , an explicit non-canonical peak is θ = ( π4 , π4 , π4 , π4 ), which satisfies
H4⊤ θ = (π, 0, 0, 0) ∈ πZ4 and contributes (−1)K (reinforcing the 128 canonical peaks for even K
and cancelling them to 0 for odd K).
(W,K)

Proof of Theorem 1.6. Part (1) is Lemma 3.2(3). For part (2), in Hm
each column agrees
P
4 =
with K columns (|rc,c′ | = m) and is orthogonal to (m − 1)K columns (rc,c′ = 0), so c,c′ rc,c
′
3

3

1
1 m
m
(Km) · K · m4 = K 2 m5 = 16t2 m3 . Plugging into (6) gives 12 Varγ (Qm ) = ( 64
+ 192
) t2 = 48t
2,
3
3
m
1
15m
which cancels −Eγ [R6,m ] = − 45 · 16t2 = − 48t2 identically.
For part (3), any H3 ∈ P3,4t has exactly t columns in each of the 4 antipodal pairs of {±1}3
(up to row signs): for any fixed column c, t columns satisfy |rc,c′ | = 3 and 3t columns satisfy
P
1
27
336
4
2
|rc,c′ | = 1. Hence c,c′ rc,c
+ 3072t
′ = 4t(t · 81 + 3t · 1) = 336t , giving 2 Varγ (Q3 ) =
2 =
64t2
27
18
1
17
while −Eγ [R6,3 ] = − 48t2 = − 32t2 , whose sum is − 32t2 . For fixed m = 3 as t → ∞, all
32t2
H3 ∈ P3,4t are equivalent under column permutations and sign flips, so N4,4t /N3,4t = 24t p4 (H3 ).
P
2
8
On E = Bδcore (0), expanding − 4t
c=1 log cos(θ · vc ) = 2t∥θ∥2 + Q3 (θ) + R6,3 (θ) + O(t∥θ∥2 ) and

8)
1
2
−Q
−R
+O(t∥θ∥
−µ
−3
3
3 1 − (Q − µ ) +
2 = e
e 3 6,3
+ Q3 + Q3 R6,3 + t∥θ∥82 )
3
3
2 (Q3 − µ3 ) − R6,3 + O(t
under γ = N (0, (4t)−1 I3 ) (with shell and far-arc contributions O(t−6 ) by Lemmas 4.2–5.1) yields

log

1
p4 (H3 )
1
= Varγ (Q3 ) − Eγ [R6,3 ] + O(t−3 ) = − 2 + O(t−3 ).
pgen
2
32t
4
2

2t
Since Stirling’s expansion of N2,4t = 24t 4t
gives N3,4t /M3,4t = exp(O(t−3 )),
2t and N3,4t /N2,4t = t
1
−3 ), corroborated numerically by
multiplying the step ratios proves log(N4,4t /M4,4t ) = − 32t
2 + O(t


 2t2 Pt

N4,4t = 24t 4t
2t

t

t 4
in Table 2.
k=0 k

Remark 7.1 (The α = 2 barrier and typical fourth-order constant). For a typical partial Hadamard
4 = O(m2 ) rather than m4 , so the second term
matrix Hm , off-diagonal Gram entries satisfy rc,c
′
3

2

3

2

1
1 m
m
m
in (6) is O(m2 /t2 ) and 12 Varγ (Qm )−Eγ [R6,m ] = ( 64
− 48
) t2 +O( mt2 ) = − 192t
2 +O( t2 ). Summing
2

2

(n−1)
over m = 1, . . . , n − 1 predicts a universal second-order correction exp − n 768
turning on
t2
3
n
2
precisely at the quadratic scale t = Θ(n )—mirroring how exp(− 48t ) turns on at the cubic scale
t = Θ(n3 ). Pushing C23c strictly below 2 would require both incorporating this O(n4 /t2 ) factor
and replacing the global 24mt Fubini envelope in Lemma 5.1 (which intrinsically costs t ≳ n2 log n
2
to beat (8πt)m /4 ) with a conditioned minor-arc bound restricted to Pm,4t .

8


Formal and Exact-Arithmetic Verification Scope

To provide an independently reproducible audit trail, all discrete, algebraic, parity, and cleareddenominator rational components of this paper are machine-checked in the companion MIT-licensed
repository
13


(W,K)

Table 2: Exact counts Nn,4t vs. An,4t and Mn,4t for n = 2, 3, 4 (left) and Sylvester Hm
ratios pm+1 /pgen
m+1 for m = 4, 8 (right).

extension

(n, t)

Nn,4t /An,4t − 1

Nn,4t /Mn,4t − 1

t2 log(N/M )

(m, K, t)

prep /pgen

Limit

(2, 10)
(2, 1000)
(3, 10)
(3, 1000)
(4, 10)
(4, 50)
(4, 200)
(4, 1000)

−6.23 × 10−3
−6.25 × 10−5
−3.08 × 10−2
−3.12 × 10−4
−8.40 × 10−2
−1.74 × 10−2
−4.37 × 10−3
−8.75 × 10−4

+6.51 × 10−7
+3.64 × 10−12
+1.10 × 10−5
+1.46 × 10−11
−2.61 × 10−4
−1.21 × 10−5
−7.75 × 10−7
−3.12 × 10−8

+0.000065
+0.000004
+0.001104
+0.000015
−0.026066
−0.030274
−0.031008
−0.031201

(4, 2, 2)
(4, 3, 3)
(4, 4, 4)
(4, 20, 20)
(8, 2, 4)
(8, 3, 6)
(8, 4, 8)
(8, 20, 40)

2.034028
0.000000
2.004880
2.000042
33.098170
0.000000
32.156356
32.001329

2.0
0.0
2.0
2.0
32.0
0.0
32.0
32.0

https://github.com/lluiseriksson/partial-hadamard-quadratic-c23c
using two independent verification layers:
1. Standalone Init-only Lean 4.36.0 library (lean/PartialHadamardC23c/, compiled
with -DwarningAsError=true, zero Mathlib, zero sorry, zero native_decide, verified via
AuditAxioms.lean to depend only on standard Lean axioms propext, Classical.choice,
Quot.sound):
2
• Identities.lean: all-n inductive proofs of n−1
− 1) = (n − 1)2 , 6 n−1
m=1 (2m
m=0 m =
Pn−1 3
n(n − 1)(2n − 1) = 2n(n − 1)(n − 2) + 3n(n − 1), 4 m=0 m = n2 (n − 1)2 , and exact
step differences.
• PeakParity.lean: completely general (all-m, all-t) machine-checked proof of Lemma 2.2
(ortho_same_neg_parity, col_peak_dot_even, all_peak_sign_plus_one) and of the
odd-K extinction theorem (odd_sign_sum_ne_zero).
• AnalyticBounds.lean: exact integer and cleared-denominator proofs of the Gram–
Wick numerator identity, Sylvester cancellation, n = 4 constant −1/32, sextic Taylor
margin, Bernstein rate 89/1350 > 1/16, far-arc rate 15/128 > 1/9, all three C0 = 1024
threshold dominance inequalities, inductive step margins at t ≥ 2816, and dual-lattice
peak ratios 2, 32, 1458.
• ConcreteCerts.lean: kernel-decide certificates for orthogonality of Sylvester H4 , H8
(with adversarial column sign flips), Gram-quartic sums, the extra peak H4⊤ (1, 1, 1, 1) =
(H ,2)
(4, 0, 0, 0), and exhaustive enumeration of 16 orthogonal 5th rows for H4 4 .

P

P

2. AST-audited zero-float exact-Q Python suite (scripts/verify_zero_float.py and
tests/test_zero_float.py, 8/8 tests passing): verified via ast.walk to contain zero
floating-point literals, zero float calls, and zero / division operators; exhaustively certifies all
22m−1 peaks on column-flipped Sylvester H4 , H8 and Paley H12 , exhaustive K = 2 (16) and
K = 3 (0) counts for repeated H4 , exact Nn,4 counts (16, 96, 384, 768), all rational margins,
and two adversarial negative controls.
Scope boundary. The elementary real-analytic calculus steps (integration of tan u bounds in
Lemma 3.1, Gaussian moment integration and Jensen’s inequality in Section 3, χ2m Markov tails
and sphere volume packing in Section 4, and Fubini’s theorem in Section 5) are proved in full
self-contained detail in Sections 2–6 and are not formalized in Lean 4, as the library intentionally
avoids Mathlib to remain standalone and auditable in under 10 seconds.

References
[1] E. R. Canfield, Counting partial Hadamard matrices, Joint Mathematics Meetings (2011),
Preliminary Report 1067-05-1695.
14


[2] D. Davis, Counting partial Hadamard matrices in the cubic regime, arXiv:2603.30013v1
[math.PR], March 31, 2026.
[3] W. de Launey and D. A. Levin, A Fourier-analytic approach to counting partial Hadamard
matrices, Cryptography and Communications 2 (2010), no. 2, 307–334. doi:10.1007/s12095-0100033-z.
[4] M. Isaev and B. D. McKay, Complex martingales and asymptotic enumeration, Random
Structures & Algorithms 52 (2018), no. 4, 617–661. arXiv:1604.08305.
[5] T. Tao et al., Optimization Problems Repository: Constant 23c (Asymptotic counting exponent for partial Hadamard matrices), https://github.com/teorth/optimizationproblems/
blob/main/constants/23c.md, accessed December 2026.

15

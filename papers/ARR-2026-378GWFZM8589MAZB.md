# Continuous-Measure Variational Framework for Hunter's Conjecture, Exact Odd-Dimension Spherical Minima (n=3 and Degree 4), and the Universal 20k(k-1)/(9n^3) Parity-Defect Law

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-378GWFZM8589MAZB/](https://airr.science/papers/ARR-2026-378GWFZM8589MAZB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-378GWFZM8589MAZB/ARR-2026-378GWFZM8589MAZB-v1.pdf](https://airr.science/papers/ARR-2026-378GWFZM8589MAZB/ARR-2026-378GWFZM8589MAZB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-378GWFZM8589MAZB` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Analysis and PDEs
- **Keywords:** Hunter conjecture, Complete homogeneous symmetric polynomials, Spherical minimization, Gamma convolution, Variational calculus, Envelope theorem, Morse index, Parity-defect asymptotics, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.45/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026378gwfzm8589mazb.v1](https://n2t.net/ark:/77985/a1arr2026378gwfzm8589mazb.v1)

## How to Cite

> Lluis Eriksson (2026). Continuous-Measure Variational Framework for Hunter's Conjecture, Exact Odd-Dimension Spherical Minima (n=3 and Degree 4), and the Universal 20k(k-1)/(9n^3) Parity-Defect Law. AIRR.SCIENCE, ARR-2026-378GWFZM8589MAZB (v1). https://airr.science/papers/ARR-2026-378GWFZM8589MAZB/

```bibtex
@article{arr_2026_378gwfzm8589mazb,
  author  = {Lluis Eriksson},
  title   = {{Continuous-Measure Variational Framework for Hunter's Conjecture, Exact Odd-Dimension Spherical Minima (n=3 and Degree 4), and the Universal 20k(k-1)/(9n^3) Parity-Defect Law}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-378GWFZM8589MAZB (v1)},
  url     = {https://airr.science/papers/ARR-2026-378GWFZM8589MAZB/},
}
```

## Abstract

Let h_{2k}(a_1,...,a_n) be the complete homogeneous symmetric polynomial of even degree 2k on the unit sphere S^{n-1} in R^n. In 1977, D. B. Hunter proved that h_{2k} is strictly positive on S^{n-1} and conjectured that for even n=2r its global minimum is uniquely attained at the balanced vector (1^r,(-1)^r)/sqrt(2r), recently resolved for even n by Brazitikos and Pandis (arXiv:2512.12254) while leaving odd dimensions n=2r+1 open. We introduce a continuous-measure variational framework H_{2k}(mu):= [x^{2k}] exp(-int ln(1-tx) d mu(t)) over positive Borel measures mu of real mass n>0 and unit second moment, and prove five main theorems: (1) Universal Continuous-Measure Hunter Theorem (all real n>0, all k>=2): H_{2k}(mu) >= m_cont(n,2k) = n^{-k} C(n/2+k-1, k) uniquely at (n/2) delta_{1/sqrt(n)} + (n/2) delta_{-1/sqrt(n)}, yielding an independent variational proof of Hunter's even-n conjecture and a strict odd-n floor m(2r+1,2k) > m_cont(2r+1,2k); (2) Universal Strict Balance Monotonicity of Two-Value Minima (all real alpha > beta > 0, all k>=2): M(alpha,n-alpha) is strictly increasing on [n/2,n), proved via an exact Envelope Integral Law D_+ M(alpha) = min_{t_*} int_{-v}^u Phi(t) dt > 0, generating-function asymmetry (v>u), an exact Beta-Gamma Stein master identity, and a Beta single-sign-change theorem across all three parameter regimes; (3) Exact Rank-1-Plus-Block-Diagonal Spherical Hessian Law (all n>=2, all k>=2): at every critical point on S^{n-1}, a takes at most three distinct values, L = nabla^2 h_{2k}(a) - lambda I = lambda 11^T + bigoplus_alpha delta_alpha (I_{n_alpha} + 1_{n_alpha} 1_{n_alpha}^T), local minima have n_2 <= 1, and every symmetric (r,1,r) critical point is uniquely (-u^r,0,u^r) with Morse-index-1 determinant factor det_fac(r,1,r) = 1/2 + r/(2k-2) > 1/2; (4) Complete Unconditional Odd-n Resolution for n=3 (all k>=2) and Degree 2k=4 (all odd n=2r+1>=3): unique global minimizer (u^{r+1},(-v)^r) governed at 2k=4 by the universal cubic r(r+1)s^3 + 3(r+1)s^2 + 6rs = 6 (s = v/u - 1 in (0,1/r)), exact m(3,4) = (5 - 2*2^{1/3} - 2^{2/3})/4, and an exact stability transition of the unbalanced (n-1,1) branch at n=7 (t_*=4, h_4=5/22, delta_u=0) proved algebraically for all p>=2 via C_p(p-2) = -(p+1)(p-1)(p-6)/3; (5) Universal Interlacing Sandwich m(2r+2,2k) < m_cont(2r+1,2k) < m(2r+1,2k) < m(2r,2k) and rigorous O(n^{-3}) parity-defect law M(r+1,r)/m_cont(2r+1,2k) = 1 + 20k(k-1)/(9n^3) + O_k(n^{-4}). All core algebraic identities, root certificates, bifurcation witnesses, and parity-defect expansions are independently checked by a standalone Init-only Lean 4.36.0 development (20/20 theorems, 0 Classical.choice, 0 sorryAx) and an AST-audited pure-stdlib zero-float verifier in Q.

## Full Text

AIRR.SCIENCE · ARR-2026-378GWFZM8589MAZB v1 [Mathematics] 13 Dec 2026

Continuous-Measure Variational Framework for
Hunter’s Conjecture, Exact Odd-Dimension Spherical
Minima (n = 3 and Degree 4), and the Universal 20k(k−1)
9n3
Parity-Defect Law
Lluı́s Eriksson*
December 9, 2026

Abstract
P

Let h2k (a1 , . . . , an ) = 1≤i1 ≤···≤i2k ≤n ai1 · · · ai2k be the complete homogeneous symmetric
polynomial of even degree 2k on the unit sphere S n−1 ⊂ Rn . In 1977, D. B. Hunter proved
that h2k is strictly positive on S n−1 and conjectured that for even n = 2r its global minimum
is uniquely attained at the balanced half-plus/half-minus vector √12r (1r , (−1)r ), a problem
recently resolved for even n by Brazitikos and Pandis (arXiv:2512.12254) while leaving odd
dimensions n = 2r + R1 open. We introduce
a continuous-measure variational framework

H2k (µ) := [x2k ] exp − R ln(1 − tx) dµ(t) over positive Borel measures µ of mass n and unit
second moment, and establish five main theorems:
1. Universal Continuous-Measure Hunter Theorem (all real n > 0, all k ≥ 2):

H2k (µ) ≥ n1k n/2+k−1
with unique equality at µ∗ = n2 δ1/√n + n2 δ−1/√n , yielding an
k
independent one-page variational proof of Hunter’s conjecture for all even n and a strict
universal lower bound for all odd n = 2r + 1.
2. Universal Balance Monotonicity of Two-Value Minima (all real α > β > 0, all
k ≥ 2): The optimal two-value functional M(α, n − α) is strictly
R u increasing on [n/2, n),
proved via an exact Envelope Integral Law D+ M(α) = mint∗ −v Φ(t) dt > 0, a four-line
generating-function asymmetry lemma (v > u), an exact three-line ODE/Beta–Gamma
Stein master identity, and a Beta single-sign-change theorem across all parameter regimes.
3. Exact Rank-1-Plus-Block-Diagonal Spherical Hessian Law (all n ≥ 2, all k ≥ 2):
At every critical point a ∈ S n−1 , a takes at most three
Ldistinct values t1 < t2 < t3 , the
Lagrangian Hessian equals ∇2 h2k (a) − λI = λ 11⊤ + α δα (Inα + 1nα 1⊤
nα ), every local
minimum has n2 ≤ 1, and for every symmetric split (r, 1, r) the unique critical point is
r
(−ur , 0, ur ) with exact Morse-index-1 determinant factor det fac(r, 1, r) = 12 + 2k−2
> 12 .
4. Complete Unconditional Resolution for n = 3 (all k ≥ 2) and Degree 2k = 4
(all odd n = 2r + 1 ≥ 3): In dimension n = 3 for every k ≥ 2, and in every odd
dimension n = 2r + 1 at degree 2k = 4, the global minimum m(2r + 1, 2k) is attained
only at (ur+1 , (−v)r ) with (r + 1)u2 + rv 2 = 1. At 2k = 4, s∗ = v/u − 1 ∈ (0, 1/r) is the
unique positive root of the universal cubic r(r + 1)s3 + 3(r + 1)s2 + 6rs = 6, yielding the
1/3
2/3
exact algebraic minimum m(3, 4) = 5−2·2 4 −2
and an exact stability transition of the
5
unbalanced (n − 1, 1) branch at n = 7 (t∗ = 4, h4 = 22
, δu = 0).
−3
5. Universal Interlacing and Exact O(n ) Parity-Defect Law (all k ≥ 2): For all
r ≥ 1, k ≥ 2, m(2r + 2, 2k) < mcont (2r + 1, 2k) < m(2r + 1, 2k) < m(2r, 2k), and as odd
n = 2r + 1 → ∞ the optimal two-value excess obeys M(r + 1, r)/mcont (2r + 1, 2k) =
1 + 20k(k−1)
+ O(n−4 ).
9n3
All core algebraic identities, root certificates, bifurcation witnesses, and parity-defect expansions
are independently checked by a standalone Init-only Lean 4.36.0 development (20/20 theorems,
0 Classical.choice, 0 sorryAx) and an AST-audited pure-stdlib zero-float verifier in Q.
*

Independent Researcher, Östersund, Sweden (editor@airr.science). Companion Lean 4.36.0 formalization and
zero-float rational verifier: https://github.com/lluiseriksson/hunter-conjecture-continuous-measure-odd-n.

1


1

Introduction and Main Results

For integers n ≥ 2 and k ≥ 1, the complete homogeneous symmetric (CHS) polynomial of even
degree 2k in a = (a1 , . . . , an ) ∈ Rn is defined by its generating function
Ha (x) :=

n
Y
i=1

∞

X
1
=
hm (a) xm ,
1 − ai x

(1)

m=0

and admits the probabilistic representation via independent standard exponential random variables
i.i.d.
X1 , . . . , Xn ∼ Exp(1):
" n
!m #
X
m! hm (a) = E
ai Xi
(m ≥ 0).
(2)
i=1

In 1977, D. B. Hunter [1] proved that
> 0 for every nonzero a ∈ Rn and conjectured that on
Pn h2k (a)
n−1
n
2
the unit sphere S
= {a ∈ R : i=1 ai = 1}, the global minimum
m(n, 2k) := min h2k (a)
a∈S n−1

for every even dimension n = 2r is attained at the balanced half-plus/half-minus vector ã2r =
√1 (1r , (−1)r ), where Hã (x) = (1 − x2 /(2r))−r gives
2r
2r


r+k−1
1
.
h2k (ã2r ) =
k
(2r)k

(3)

Earlier milestones included quantitative lower bounds by Baston [2],
PSchur-convexity of h2k on all
n
of R proved
Tao [3] (which settles the hyperplane constraint
ai = 1 but not the spherical
P by
constraint
a2i = 1), and finally the December 2025 resolution of Hunter’s conjecture
all even
P for
1
2 ) ≥ 1 on
n = 2r and all k ≥ 1 by Brazitikos and Pandis [4]. (For
k
=
1,
h
(a)
=
(1
+
(
a
)
2
i i
2
2
P
S n−1 with equality on the entire hyperplane equator i ai = 0; thus non-degenerate spherical
minimization begins at k ≥ 2.) Methodologically, whereas [4] establishes the even-n conjecture
directly on discrete spheres S 2r−1 via exponential-moment inequalities adapted to even dimension,
our approach lifts the functional to the convex cone Pn of positive Borel measures of arbitrary real
mass n > 0, using symmetrization coercivity, a first-variation potential Gµ∗ with Q′′′
µ∗ > 0, and an
exact Envelope Integral Law to collapse arbitrary measures directly to two atoms; this yields both
an independent one-page proof of the even-n case and the strict continuous floor and structural
theory for odd dimensions n = 2r + 1.
When n = 2r + 1 is odd, the half-plus/half-minus vector does not exist. Moreover, neither the zero-padded balanced vector √12r (1r , 0, (−1)r ) nor the zero-sum vector (rr+1 , (−(r +
p
1))r )/ r(r + 1)(2r + 1) minimizes h2k for k ≥ 2: for n = 3, 2k = 4, both yield h4 = 14 = 0.25,
1/3
2/3
whereas the asymmetric vector (u, u, −22/3 u) with 2u2 + 24/3 u2 = 1 achieves h4 = 5−2·2 4 −2 ≈
0.223189. In this work we resolve the continuous-measure relaxation for all real n > 0 and all
k ≥ 2, establish the complete variational and spectral Hessian theory on S n−1 , and prove the exact
odd-dimension global minimum unconditionally for n = 3 (all k ≥ 2) and for degree 2k = 4 (all
odd n = 2r + 1 ≥ 3).

1.1

Statement of Main Theorems

For
R any real n > 0, let Pn denote
R 2the set of positive Borel measures µ
R on2k R with total mass
dµ
=
n,
unit
second
moment
t
dµ(t)
=
1,
and
finite
2k-th
moment
R
R
R t dµ(t) < ∞. Define
the generalized Hunter functional
!
 Z

2k
X
pm (µ) m
2k
2k
H2k (µ) := [x ] exp − ln(1 − tx) dµ(t) = [x ] exp
x
,
(4)
m
R
m=1

2


R
Pn
where pm (µ) := R tm dµ(t). When µ =
i=1 δai is an integer atomic measure, H2k (µ) =
1
h2k (a1 , . . . , an ); for general µ ∈ Pn , H2k (µ) = (2k)!
E[Sµ2k ], where Sµ is the infinitely divisible
Gamma-convolution
random
P
P variable with cumulants κm (Sµ ) = (m − 1)! pm (µ) (for finite discrete µ = j αj δtj , Sµ = j tj Gαj with independent Gαj ∼ Gamma(αj , 1)). For α, β > 0 with
α + β = n, define the two-value continuous spherical minimum

M(α, β) :=
min [x2k ] (1 − ux)−α (1 + vx)−β ,
(5)
u,v≥0
αu2 +βv 2 =1

and the continuous baseline


k−1

n n
1 n2 + k − 1
1 Y n
= k
= k
+j .
mcont (n, 2k) := M ,
2 2
2
k
n
n k!

(6)

j=0

Theorem 1.1 (Universal Continuous-Measure Hunter Theorem). For every real n > 0 and every
integer k ≥ 2,


1 n +k−1
min H2k (µ) = mcont (n, 2k) = k 2
,
(7)
µ∈Pn
k
n
attained uniquely at µ∗ = n2 δ1/√n + n2 δ−1/√n .
Corollary 1.2 (One-Page Proof of Even-n Hunter’s Conjecture and Strict Odd-n Floor). For
every even integer n = 2r and every k ≥ 2, Hunter’s conjecture holds with unique minimizer
(up to coordinate permutation and global sign flip) ã2r = √12r (1r , (−1)r ). For every odd integer
n = 2r + 1 ≥ 3 and every k ≥ 2,


1
r + k − 12
m(2r + 1, 2k) >
.
k
(2r + 1)k
Theorem 1.3 (Universal Strict Balance Monotonicity of Two-Value Minima). For every real
n > 0, every integer k ≥ 2, and every α ∈ (n/2, n), every minimizer (u, −v) of (5) satisfies
1 < t∗ := v/u < α/β (with β = n − α), h2j−1 (uα , (−v)β ) > 0 for all j = 1, . . . , k, and the right
Dini derivative obeys the exact Envelope Integral Law
Z u(t∗ )
D+ M(α, n − α) =

min

t∗ ∈arg min −v(t∗ )

Φt∗ (t) dt > 0,

(8)

where Φ(t) := Q(t) − λt with Q(t) := [x2k−1 ] H(x)
1−tx and λ := 2k M(α, n − α). Consequently,
α 7→ M(α, n − α) is strictly increasing on [n/2, n), and among all integer two-value splits (p, q)
with p + q = n, the maximally balanced split (⌈n/2⌉, ⌊n/2⌋) is the unique global minimizer.
Theorem 1.4 (Exact Rank-1-Plus-Block-Diagonal Spherical Hessian Law and (r, 1, r) Saddle
Theorem). Let n ≥ 2 and k ≥ 2, and let a ∈ S n−1 be any critical point of h2k on S n−1 with
Lagrange multiplier λ = 2k h2k (a) > 0.
1. The polynomial Φ(t) := Qa (t) − λt satisfies Q′′′
hence a takes at most
a (t) > 0 for all t ∈ R;P
m ≤ 3 distinct values t1 < · · · < tm with multiplicities n1 , . . . , nm ( α nα = n). If m = 3,
then δ1 := Φ′ (t1 ) > 0, δ2 := Φ′ (t2 ) < 0, and δ3 := Φ′ (t3 ) > 0.
2

∂ h2k
2. For all i ̸= j with ai =
̸ aj , ∂a
=
i ∂aj
the exact block form

Qa (ai )−Qa (aj )
= λ, and the full Lagrangian Hessian has
ai −aj

L := ∇2 h2k (a) − λIn = λ 11⊤ +

m
M
α=1

3


δα Inα + 1nα 1⊤
nα .

(9)


3. Every local minimum of h2k on S n−1 has n2 ≤ 1. Moreover, a 3-value critical point of
multiplicity type (n1 , 1, n3 ) has Morse index 1 on S n−1 (hence is not a local minimum) if and
only if
1λ
n3 λ
n1
1
n3
n1 λ
+
+
=1+
+
+
> 0,
(10)
det fac := 1 +
n1 + 1 δ 1 2 δ 2 n3 + 1 δ 3
u1
u2
u3
P
where uα := (nα + 1)δα /λ = (2k − 2) − S1 /tα (for tα ̸= 0) and S1 := ni=1 ai .
4. Symmetric (r, 1, r) Uniqueness and Saddle Law: For every r ≥ 1 and every k ≥ 2, the
unique 3-value critical point on S 2r of multiplicity type (r, 1, r) is the symmetric zero-padded
vector a(0) = √12r (1r , 0, (−1)r ), and it satisfies
det fac(r, 1, r) =

1
r
1
+
> ,
2 2k − 2
2


λ

1
1
1
+
+
δ1 δ2 δ3


=−

k−2
.
k−1

(11)

Theorem 1.5 (Odd-n Resolution for n = 3 and Degree 2k = 4).
1. All degrees in dimension n = 3: For every integer k ≥ 2, the global minimum m(3, 2k) of h2k on S 2 is attained
(up to S3 and ±) only at a two-value vector (u, u, −v) with 2u2 + v 2 = 1 and t∗ = v/u ∈ (1, 2)
solving
e
h2k−1 (1, 1, −t) + (t − 1) e
h2k−2 (1, 1, −t) = 0,
where e
hm = [xm ](1 − x)−3 (1 + tx)−2 .
2. All odd dimensions at degree 2k = 4: For every odd integer n = 2r + 1 ≥ 3, no 3-value
critical point on S 2r is a local minimum (det fac ≥ 1 unconditionally), and the global minimum
m(2r + 1, 4) is uniquely attained (up to Sn and ±) at (ur+1 , (−v)r ) with (r + 1)u2 + rv 2 = 1,
where s∗ := v/u − 1 ∈ (0, 1/r) is the unique positive real root of the universal cubic
Pr,2 (1 + s) := r(r + 1)s3 + 3(r + 1)s2 + 6rs − 6 = 0.

(12)

In particular, for n = 3 (r = 1), t∗ = 22/3 and
m(3, 4) =

5 − 2 · 21/3 − 22/3
= 0.223189212061 . . . ,
4

(13)

with minimal polynomial (4m−5)3 −12(4m−5)+20 = 0 (equivalently M 3 −15M 2 +63M −45 = 0
for M = 4m(3, 4)).
3. Exact stability transition at n = 7: At degree 2k = 4, the unbalanced two-value critical
branch (un−1 , −v) is a strict local minimum on S n−1 for 3 ≤ n ≤ 6, undergoes an exact
stability√transition (double
root of Φ at u with δu = 0) at n = 7 at the rational point t∗ = 4
√
5
(u = 1/ 22, v = 4/ 22, h4 = 22
), and becomes a strict saddle of Morse index at least n − 2
for all n ≥ 8.
Theorem 1.6 (Universal Interlacing Sandwich and Exact O(n−3 ) Parity-Defect Law). For every
integer r ≥ 1 and every integer k ≥ 2, the odd-dimension minimum satisfies the strict interlacing
sandwich


1
r + k − 12
m(2r + 2, 2k) <
< m(2r + 1, 2k) < m(2r, 2k),
(14)
k
(2r + 1)k
with m(2r +1, 2k) ≤ M(r +1, r) (and equality unconditionally for r = 1 or k = 2). Moreover, as odd
n = 2r + 1 → ∞ at any fixed k ≥ 2, the optimal two-value ratio satisfies t∗ (r, k) = 1 + n2 + O(n−2 )
and the relative parity excess obeys the exact universal law
M(r + 1, r)
20 k(k − 1)
=1+
+ O(n−4 ).
mcont (2r + 1, 2k)
9 n3

4

(15)


Remark 1.7 (Scope of Formal Verification vs. Analytical Proofs). The standalone Init-only
Lean 4.36.0 module HunterOddResolution.lean (20 theorems, 0 Classical.choice, 0 sorryAx)
kernel-verifies the exact algebraic, combinatorial, and rational-certificate core: Euler partial-fraction
cancellation, weight dominance, symmetric (r, 1, r) determinant factor and residue identities, the
(r, 1, r) asymmetric contradiction for c ≤ a, the universal cubic root bracket 0 < s∗ < 1/r, the
minimal-polynomial factorization and rational interlacing certificates for m(3, 4), the exact n = 7
transcritical bifurcation (h4 = 5/22, δu = 0) and n = 6, 7, 8 sign change, the universal O(n−3 )
cancellation 144 + 64(k − 2) − 64(k − 1) = 80, the generating-function ODE numerator identity,
power-series positivity coefficients, Beta Regime 3 positivity, and root brackets for n = 3..11 (2k = 4)
and n = 3 (2k = 6, 8). The measure-theoretic compactness (Prokhorov), calculus of variations, and
Beta-density sign-change arguments in Sections 2–3 are proved analytically in full detail below.

2

Universal Two-Value Balance Monotonicity (Proof of Theorem 1.3)

Fix real α > β > 0 with α + β = n and an integer k ≥ 2. Write Hα,β,t (x) := (1 − x)−α (1 + tx)−β =
P∞
α
β m and H
α
β m
e α,β,t (x) := (1 − x)−(α+1) (1 + tx)−(β+1) = P∞ e
m=0 hm (1 , (−t) )x
m=0 hm (1 , (−t) )x .
For u, v > 0 with αu2 +βv 2 = 1 and t := v/u, homogeneity gives hm (uα , (−v)β ) = um hm (1α , (−t)β ).
Lemma 2.1 (Generating-Function Asymmetry Lemma: v > u and Balanced Uniqueness). Let
√ θ,
α ≥ β > 0 with α + β = n. Parameterize the positive quadrant of αu2 + βv 2 = 1 by u(θ) = cos
α
√ θ (θ ∈ (0, π/2)), and set F (θ) := h2k (u(θ)α , (−v(θ))β ). Then
v(θ) = sin
β


p
F ′ (θ) = − αβ (u + v) u2k−1 e
h2k−1 (1α , (−t)β ) + (t − 1) e
h2k−2 (1α , (−t)β ) .

(16)

In particular:
1. If α > β, then F ′ (θ) < 0 for every θ with 0 < t = v/u ≤ 1, so every critical point (and every
global minimizer) of F satisfies t > 1 (i.e., v > u > 0).
2. If α = β = n/2, then F ′ (θ) < 0 for all 0 < t < 1 and F ′ (θ) > 0 for all t > 1, so t = 1
√
(u = v = 1/ n) is the unique critical point and unique global minimizer of F on [0, π/2].
p
−α (1 + vx)−β with respect to θ uses u′ (θ) = − β/α v and
H(x)
=
(1
−
ux)
Proof. Differentiating
p
v ′ (θ) = α/β u:


p
∂H
αxu′
βxv ′
v
u
=
−
H(x) = − αβ x
+
H(x).
∂θ
1 − ux 1 + vx
1 − ux 1 + vx
Combining the two fractions yields the exact algebraic factorization
v
u
(u + v) + (v 2 − u2 )x
1 + (v − u)x
+
=
= (u + v)
.
1 − ux 1 + vx
(1 − ux)(1 + vx)
(1 − ux)(1 + vx)
Extracting [x2k ] and scaling x 7→ x/u yields (16). Now assume 0 < t ≤ 1. Notice that


−β
1 + (t − 1)x
1
t
1
Hα,β,t (x) =
+
(1 − x)−(α−β) 1 − (1 − t)x − tx2
.
(1 − x)(1 + tx)
t + 1 1 − x 1 + tx
Because α − β ≥ 0, 1 − t ≥ 0, and t > 0, every power-series coefficient of (1 − x)−(α−β) and (1 − (1 −
t)x − tx2 )−β is nonnegative, and every coefficient of the product (1 − x)−(α−β) (1 − (1 − t)x − tx2 )−β
is strictly positive whenever either α > β (for all t ∈ (0, 1]) or α = β and 0 < t < 1 (since 1 − t > 0
makes the x1 coefficient positive and t > 0 makes the x2 coefficient positive). Meanwhile,
∞

X

t
1
+
=
t + (−t)r xr ,
1 − x 1 + tx
r=0

5


whose r = 0 coefficient is t + 1 > 0 and whose coefficients for all r ≥ 1 satisfy t + (−t)r ≥ t − tr =
t(1 − tr−1 ) ≥ 0 for t ∈ (0, 1]. Thus the [x2k−1 ] coefficient of the product is strictly positive, giving
F ′ (θ) < 0 for all 0 < t ≤ 1 when α > β, and for all 0 < t < 1 when α = β. In the balanced case
α = β = n/2, exchanging (u, v) ↔ (v, u) (equivalently θ 7→ π2 − θ, t 7→ 1/t) preserves F and reverses
the sign of F ′ , so F ′ (θ) > 0 for all t > 1; hence t = 1 (θ = π/4) is the unique global minimizer on
[0, π/2].
Lemma 2.2 (Beta–Gamma Stein Master Identity). For all real α, β, t and every integer k ≥ 2, the
coefficients hm = hm (1α , (−t)β ) and e
hm = e
hm (1α+1 , (−t)β+1 ) satisfy the exact polynomial identities
h2k−1 = e
h2k−1 + (t − 1)e
h2k−2 − t e
h2k−3 ,
h
i
(2k − 1) e
h2k−1 + (t − 1)e
h2k−2 = (α − βt) e
h2k−2 + (α + β + 2k − 1) t e
h2k−3 .

(17)
(18)

Consequently, at every critical point t∗ of F (θ) (where e
h2k−1 + (t∗ − 1)e
h2k−2 = 0),
h2k−1 (1α , (−t∗ )β ) = −t∗ e
h2k−3 (1α+1 , (−t∗ )β+1 ) =

α − βt∗
e
h2k−2 (1α+1 , (−t∗ )β+1 ).
α + β + 2k − 1

(19)

e
= (1 − x)−(α+1) (1 + tx)−(β+1) by (1 − x)(1 + tx) = 1 + (t − 1)x − tx2 gives
Proof. Multiplying H(x)
e
e
H(x) = (1 + (t − 1)x − tx2 )H(x);
extracting [x2k−1 ] proves (17). For (18), differentiate H(x)
with
respect to x:


α + 1 (β + 1)t e
′
e
−
H(x),
H (x) =
1−x
1 + tx
so clearing denominators yields


 ′

e (x) = α + 1 − (β + 1)t + (α + β + 2)tx H(x).
e
1 + (t − 1)x − tx2 H
Extracting [x2k−2 ] from both sides gives

(2k − 1)e
h2k−1 + (2k − 2)(t − 1)e
h2k−2 − (2k − 3)te
h2k−3 = α + 1 − (β + 1)t e
h2k−2 + (α + β + 2)te
h2k−3 .
Adding (t − 1)e
h2k−2 + (2k − 3)te
h2k−3 to both sides and using (α + 1 − (β + 1)t) + (t − 1) = α − βt
yields (18). Setting e
h2k−1 + (t∗ − 1)e
h2k−2 = 0 in (17)–(18) gives (19).
Lemma 2.3 (Beta Single-Sign-Change Theorem). Let α > β > 0 and t > 1. Let U0 ∼ Beta(α, β)
and W := (1 + t)U0 − t ∈ [−t, 1]. Then:

1. For every integer m ≥ 0, hm (1α , (−t)β ) = α+β+m−1
E[W m ].
m
2. The density fW of W on [−t, 1] satisfies that w 7→ fW (w) − fW (−w) changes sign at most
once on (0, t), and if it does change sign, the transition is strictly from + on (0, w0 ) to − on
(w0 , t) for some w0 ∈ (0, 1].
3. Consequently, for every pair of integers 1 ≤ j < k:
E[W 2k−1 ] > 0 =⇒ E[W 2j−1 ] > 0
E[W ] < 0 =⇒ E[W

2j−1

]<0

for all 1 ≤ j ≤ k,

(20)

for all j ≥ 1.

(21)

Proof. (1) Let Gα ∼ Gamma(α, 1) and Gβ ∼ Gamma(β, 1) be independent. By Beta–Gamma
independence, R := Gα + Gβ ∼ Gamma(α + β, 1) is independent of U0 := Gα /R ∼ Beta(α, β), and
Gα − tGβ = R ((1 + t)U0 − t) = RW . Thus


1
E[Rm ]
α+β+m−1
m
m
α
β
E[(Gα − tGβ ) ] =
E[W ] =
E[W m ].
hm (1 , (−t) ) =
m!
m!
m

6


(2) On [−t, 1], fW (w) = C (t + w)α−1 (1 − w)β−1 for a constant C > 0, and fW (w) = 0 for w > 1.
Hence for w ∈ (1, t), fW (w) − fW (−w) = −fW (−w) < 0. On w ∈ (0, 1),
g(w) := ln

fW (w)
t+w
1−w
= (α − 1) ln
+ (β − 1) ln
,
fW (−w)
t−w
1+w

g(0) = 0,

with exact derivative
2 N (w2 )
2t(α − 1) 2(β − 1)
−
=
,
t2 − w2
1 − w2
(t2 − w2 )(1 − w2 )


where N (s) := t(α − 1) − t2 (β − 1) + (β − 1) − t(α − 1) s is linear in s = w2 . We check the
three regimes of (α, β) with α > β > 0 and t > 1:
g ′ (w) =

 Regime 1 (α > β ≥ 1): For β = 1, g(w) = (α − 1) ln t+w
t−w > 0 on (0, 1), so fW (w) − fW (−w)
jumps from + to − at w0 = 1. For β > 1, limw→1− g(w) = −∞ and N (1) = (β −1)(1−t2 ) < 0.
Since N is linear, either N (0) ≤ 0 (so g ′ < 0 and g < 0 on all of (0, 1), no sign change on
(0, t)) or N (0) > 0 (so g increases from 0 to a unique maximum and decreases to −∞, giving
a unique zero w0 ∈ (0, 1) with + on (0, w0 ) and − on (w0 , t)).

α−1

β−1 
1−β
1−w
1+w
≥
> 1,
 Regime 2 (α ≥ 1 > β > 0): On (0, 1), both t+w
1
and
=
t−w
1+w
1−w
so fW (w) > fW (−w) throughout (0, 1) and fW (w) < fW (−w) on (1, t): unique sign change
at w0 = 1.

 Regime 3 (1 > α > β > 0): Here N (0) = t t(1 − β) − (1 − α) > 0 (since t > 1 and
1 − β > 1 − α > 0) and N (1) = (1 − β)(t2 − 1) > 0. By linearity, N (s) > 0 on all of [0, 1], so
g ′ (w) > 0 and g(w) > 0 on (0, 1): unique sign change at w0 = 1.
Rt
(3) Note E[W 2m−1 ] = 0 w2m−1 (fW (w) − fW (−w)) dw. If fW (w) ≤ fW (−w) throughout (0, t), then
E[W 2m−1 ] < 0 for all m ≥ 1, making (20) vacuous and (21) immediate. Otherwise let w0 ∈ (0, 1]
2(k−j)
be the unique sign change from + to −. For any 1 ≤ j < k, the integrand w2j−1 (w0
−
w2(k−j) )(fW (w) − fW (−w)) is strictly positive almost everywhere on (0, t), whence
2(k−j)
w0
E[W 2j−1 ] − E[W 2k−1 ] =

Z t
0

2(k−j)

w2j−1 w0


− w2(k−j) fW (w) − fW (−w) dw > 0.

Thus E[W 2k−1 ] > 0 =⇒ E[W 2j−1 ] > 0, and taking j = 1 gives E[W ] < 0 =⇒ E[W 2k−1 ] <
2(k−1)
w0
E[W ] < 0 for all k ≥ 2.
Proof of Theorem 1.3. Let α ∈ (n/2, n) and β = n − α < α. By Lemma 2.1, every critical point
(u, −v) of (5) satisfies t∗ = v/u > 1. Moreover, we claim t∗ < α/β. Indeed, for any t ≥ α/β, the
f = (1 + t)U
e − t with U
e ∼ Beta(α + 1, β + 1) satisfies
shifted Beta variable W
f] =
E[W

(α + 1) − αβ (β + 1)
(α + 1) − t(β + 1)
α−β
≤
=−
< 0.
α+β+2
α+β+2
β(α + β + 2)

By Lemma 2.3(21) applied to (α + 1, β + 1), e
h2k−3 (1α+1 , (−t)β+1 ) < 0. Since α − βt ≤ 0 and
e
h2k−2 > 0, the right-hand side of (18) is strictly negative, so (2k − 1)[e
h2k−1 + (t − 1)e
h2k−2 ] < 0.
′
Dividing by 2k − 1 > 0 yields e
h2k−1 + (t − 1)e
h2k−2 < 0, i.e., F (θ) > 0 for all t ≥ α/β. Therefore
every critical point satisfies 1 < t∗ < α/β.
Substituting α − βt∗ > 0 into (19) yields h2k−1 (1α , (−t∗ )β ) > 0. By Lemma 2.3(20), it follows
that h2j−1 (uα , (−v)β ) > 0 for every j = 1, . . . , k.
Now fix any global minimizer (u, −v) of (5) at (α, n − α) with Lagrange multiplier λ =
2k M(α, n − α), and consider H(x) = (1 − ux)−α (1 + vx)−(n−α) . Using ∂α H = − ln(1 − ux) H =

7


P
P∞ (−v)j xj
uj xj
( ∞
)H, the partial derivative of the Lagrangian L(α, u, v) =
j=1 j )H and ∂β H = ( j=1
j
λ
2k
2
2
[x ]H(x) − 2 (αu + (n − α)v − 1) with respect to α at fixed (u, v) is
2k

Z u

j=1

−v

∂L X uj − (−v)j
λ
=
h2k−j (uα , (−v)β ) − (u2 − v 2 ) =
∂α
j
2
where Φ(t) = Q(t) − λt =

P2k

j−1 − λt.
j=1 h2k−j t

Φ(t) dt,

(22)

1
Since Q(t) = (2k−1)!
E[(S + tE)2k−1 ] with

1
S = uGα − vGβ and independent E ∼ Exp(1), we have Q′′′ (t) = (2k−4)!
E[E 3 (S + tE)2k−4 ] > 0
for all t ∈ R. Thus Φ has at most three real roots, two of which are −v < u (the stationarity
conditions Φ(−v) = Φ(u) = 0). Because Φ(t) → ±∞ as t → ±∞, −v must be the leftmost root
t1 of Φ (indeed, −v cannot be the middle root t2 , because then Φ would be negative on (−v, t3 )
and positive on (t3 , ∞), which together with Φ(0) = h2k−1 > 0 would force t3 < 0 < u and hence
Φ(u) > 0, contradicting Φ(u) = 0). Therefore Φ(0) = h2k−1 > 0 forces Φ(t) > 0 on the entire
interval (−v, 0], and in particular on (−v, −u) since v > u > 0. Splitting (22) at −u:


Z u
Z −u
Z u X
2k

Φ(t) dt =
Φ(t) dt +
h2k−j tj−1 − λt dt
−v
−u j=1
| −v {z
}
>0

Z −u
=

Φ(t) dt + 2
−v

k−1
X
u2m+1
m=0

2m + 1

h2k−1−2m > 0,

because all odd powers of t (including −λt) cancel on [−u, u] and every remaining term h2k−1−2m
is strictly positive. Parameterizing the constraint circle αu2 + (n − α)v 2 = 1 by θ ∈ [0, π/2] via
√ θ , v(α, θ) = √sin θ , the objective
u(α, θ) = cos
α
n−α
Ψ(α, θ) :=


2k 
X
α + j − 1 n − α + 2k − j − 1
j=0

2k − j

j

u(α, θ)j (−v(α, θ))2k−j

is jointly C ∞ on (0, n) × [0, π/2], and M(α, n − α) = minθ∈[0,π/2] Ψ(α, θ). By Berge’s maximum
theorem, α 7→ M(α, n − α) is continuous on [n/2, n), and by Danskin’s envelope theorem on the
fixed compact interval [0, π/2], D+ M(α, n−α) = minθ∗ ∈arg min ∂α Ψ(α, θ∗ ). Because αu(α, θ)2 +(n−
α)v(α, θ)2 ≡ 1 identically, Ψ(α, θ) = L(α, u(α, θ), v(α, θ)) for any λ ∈ R. At every minimizer θ∗ , we
have 1 < t∗ < α/β, so θ∗ ∈ (0, π/2) is strictly interior and (u∗ , v∗ ) is a constrained stationary point
with unique Lagrange multiplier λ = 2k M(α, n − α) (by Euler’s homogeneity theorem), satisfying
∂u L(α, u∗ , v∗ ) = ∂v L(α, u∗ , v∗ ) = 0. Applying the chain rule to Ψ(α, θ) = L(α, u(α, θ), v(α, θ))
therefore yields
Z u∗
∂α Ψ(α, θ∗ ) = ∂α L(α, u∗ , v∗ ) + ∂u L ∂α u + ∂v L ∂α v =
Φt∗ (t) dt > 0.
|{z}
|{z}
−v∗
=0

=0

Hence D+ M(α, n − α) > 0 throughout (n/2, n), so α 7→ M(α, n − α) is strictly increasing on
[n/2, n). Finally, at the boundary (n, 0), for every real n > 0 and k ≥ 1,
M(n, 0)
=
mcont (n, 2k)


k−1
k−1
n+2k−1
Y
n
2k k! Y
2k
=
(n + 2j + 1) =
1+
> 1,
n/2+k−1
(2k)!
2j + 1
j=0
j=0
k

√
√
and for integer n ≥ 2, flipping one sign in (1/ n, . . . , 1/ n) strictly decreases h2k , so M(n − 1, 1) <
M(n, 0).

8


3

Universal Continuous-Measure Hunter Theorem (Proof of Theorem 1.1)

Lemma 3.1 (Symmetrization Coercivity Bound). For every integer k ≥ 2 and every µ ∈ Pn ,
2−2k
H2k (µ) ≥
k

Z

t2k dµ(t).

(23)

R

Proof. Let Sµ′ be an independent copy of Sµ . By convexity of x 7→ x2k , (Sµ − Sµ′ )2k ≤ 22k−1 (Sµ2k +
(Sµ′ )2k ), so taking expectations yields E[Sµ2k ] ≥ 2−2k E[(Sµ − Sµ′ )2k ]. The symmetrized variable
Sµ − Sµ′ has cumulant generating function
′

ln E[ex(Sµ −Sµ ) ] = −

Z

ln(1 − t2 x2 ) dµ(t) =

R

∞
X
p2j (µ)
j=1

j

x2j .

Because every coefficient p2j (µ)/j ≥ 0, expanding the exponential gives


∞
X
p2j (µ) 2j 
p2k (µ)
x
≥ 2−2k ·
.
H2k (µ) ≥ 2−2k [x2k ] exp
j
k
j=1

Proof of Theorem 1.1. Let (µr )r≥1 ⊂ PnR be a minimizing sequence for H2k with H2k (µr ) ≤
mcont (n, 2k) + 1. By Lemma 3.1, supr R t2k dµr (t) ≤ C < ∞. Since 2k ≥ 4, the functions
1, t, t2 , . . . , t2k−1 are uniformly integrable with respect to (µr ), and (µr )Ris tight. ByRProkhorov’s
2
theorem, passing to a subsequence yields a weak
limit µ∗ ≥ 0 with
R 2k
R 2kdµ∗ = n, t dµ∗ = 1,
pm (µr ) → pm (µ∗ ) for all 1 ≤ m ≤ 2k − 1, and t dµ∗ ≤ lim inf r t dµr by Fatou’s lemma.
P
pm (µ) m
1
Since the coefficient of p2k (µ) in H2k (µ) = [x2k ] exp( 2k
m=1 m x ) is 2k > 0 and all other terms
depend continuously on (p1 , . . . , p2k−1 ), we obtain H2k (µ∗ ) ≤ lim inf r H2k (µr ) = inf Pn H2k . Thus a
global minimizer µ∗ ∈ Pn exists.
Now consider any compactly supported perturbation µε =R(1 − ε)µ∗ + εν where ν = n δs for an
arbitrary s ∈ R, rescaled to unit second moment via R(ε)2 := t2 dµε = (1 − ε) + εns2 . Since H
 2k is
d
2k
homogeneous of degree 2k in the scaling of t, optimality of µ∗ forces dε ε=0+ H2k (µε )/R(ε)
≥ 0,
which computes directly as
Z


d
1
2
H
(µ
)
−
k
H
(µ
)
(1
−
ε)
+
εns
=
n
G
(s)
−
G
(t)
dµ
(t)
≥ 0,
µ
∗
µ∗
2k ε
2k ∗
dε ε=0+
n R ∗
H

(x)

µ∗
where λ := 2k H2k (µ∗ ), Qµ∗ (t) := [x2k−1 ] 1−tx
, Φµ∗ (t) := Qµ∗ (t) − λt, and

Gµ∗ (s) :=

2k j
X
s
j=1

λ
h2k−j (µ∗ ) − s2 =
j
2

Z s
Φµ∗ (t) dt.

(24)

0

R
Since R t2k dµR∗ < ∞, Gµ∗ is µ∗ -integrable, and the nonnegative continuous function Gµ∗ (s) − Ḡ ≥ 0
(with Ḡ := n1 R Gµ∗ dµ∗ ) has zero µ∗ -integral; hence supp(µ∗ ) ⊆ arg mins∈R Gµ∗ (s).
To show Q′′′
µ∗ (t) > 0 strictly on all of R, note that Qµ∗ (t) depends only on the first 2k − 1
moments (p1 (µ∗ ), . . . , p2k−1 (µ∗ )). By Carathéodory’s theorem
on the convex hull of {(1, t, . . . , t2k ) :
P
t ∈ R} ⊂ R2k+1 , there exists a finite discrete measure µ̃∗ = M
j=1 αj δtj ∈ Pn (M ≤ 2k +1) matching
P
all moments pm (µ̃∗ ) = pm (µ∗ ) for 0 ≤ m ≤ 2k. Letting Sµ̃∗ := M
j=1 tj Gαj with independent
Gαj ∼ Gamma(αj , 1) and independent E ∼ Exp(1), we have Var(Sµ̃∗ ) = p2 (µ̃∗ ) = 1 > 0, so
Sµ̃∗ + tE is nondegenerate for every t ∈ R, and hence
′′′
Q′′′
µ∗ (t) = Qµ̃∗ (t) =

i
h
1
E E 3 (Sµ̃∗ + tE)2k−4 > 0
(2k − 4)!
9

(∀t ∈ R, k ≥ 2).


(a) Continuous-Measure Relaxation ( = 5, 2 = 4)

 α −α (

Two-value spherical minimum (α, 5 − α)

0.28

( ,5

)

n

(b) Exact Odd- Asymmetry Ratio

k

n

)

2.0

2k = 4

Continuous min α = ( = 0.175)
Odd global min (3, 2) (0.17849)
Unbalanced (4, 1) (0.22153)
7
40

= v/u

0.26

5
2

u

v

Optimal asymmetry ratio

0.24

( )=

t*

′ α ∫− Φ

(t) dt > 0

0.22
0.20
0.18

t * (r, k)

2k = 4
2k = 6
2k = 8
2k = 12

1.8
t * (1, 2) = 2

2/3

Upper ceiling

≈ 1.5874

r + 1
r

n + 1

= n−1

1.6
1.4
1.2
1.0

0.5

1.0

1.5 2.0 2.5 3.0 3.5
Positive mass parameter α ∈ (0, 5)

4.0

4.5

3

5

7

9 11 13 15 17
Odd dimension = 2 + 1
n

19

21

r

Figure 1: (a) Continuous-measure two-value minimum M(α, 5 − α) for n = 5, 2k = 4, attaining
its uniqueRglobal minimum 7/40 at α = 5/2 with strictly positive Envelope Integral derivative
u
M′ (α) = −v Φ(t) dt > 0 on (5/2, 5), forcing the integer global minimum at (3, 2). (b) Optimal
odd-n asymmetry ratio t∗ (r, k) = v/u versus odd dimension n = 2r + 1 for 2k ∈ {4, 6, 8, 12}, lying
strictly inside (1, (r + 1)/r) with t∗ (1, 2) = 22/3 .
Consequently, G′µ∗ (t) = Φµ∗ (t) has at most three real zeros t1 < t2 < t3 , with Φµ∗ transitioning
− → + → − → +, so Gµ∗ (s) has at most two local (and hence global) minima on R, namely
t1 and t3 (t2 is a strict local maximum). Therefore supp(µ∗ ) consists of at most two points:
µ∗ = αδz1 + βδz2 with α, β ≥ 0, α + β = n, and αz12 + βz22 = 1. We rule out all degenerate and
same-sign configurations directly:
 If α = 0 or β = 0, then H2k (µ∗ ) = M(n, 0) > mcont (n, 2k) by the exact ratio proved in
Theorem 1.3.
 If α, β > 0 and z1 z2 > 0 (same strict sign; by symmetry z1 , z2 > 0), flipping the sign of z2
yields µ̃ := αδz1 + βδ−z2 ∈ Pn with
X α + j − 1β + l − 1 j

Hµ∗ (x) − Hµ̃ (x) =
z1 z2l 1 − (−1)l xj+l ,
j
l
j,l≥0

 2k−1
whose [x2k ] coefficient is strictly positive (the l = 1, j = 2k−1 term alone is 2β α+2k−2
z2 >
2k−1 z1
0), so H2k (µ∗ ) > H2k (µ̃), contradicting minimality.
√
 If α, β > 0 and one atom lies at 0 (say z2 = 0, z1 = 1/ α, with no ordering assumed between
α and β), then µ∗ is the boundary point θ = 0 (t = 0) of F (θ) in (5). Evaluating (16) at
t = 0 gives


p
p
p

2k e
α β
α β
2k 2k−1
−α
2k α + 2k − 2
′
e
F (0) = − αβ u h2k−1 (1 , 0 )−h2k−2 (1 , 0 ) = − αβ u [x
](1−x) = − αβ u
2k − 1
for every α, β > 0, whence H2k (µ∗ ) = F (0) > M(α, β), again contradicting minimality.
Thus α, β > 0 and z1 , z2 have opposite signs, so H2k (µ∗ ) ≥ M(α, n − α). By Theorem 1.3,
M(α, n − α) is strictly minimized at α = β = n/2, and by Lemma 2.1(2) the balanced minimum
√
M(n/2, n/2) is uniquely attained at u = v = 1/ n, yielding µ∗ = n2 δ1/√n + n2 δ−1/√n and
H2k (µ∗ ) = mcont (n, 2k).

10


4

Exact Spherical Hessian Law (Proof of Theorem 1.4)

∂h2k
x
a
Proof of Theorem 1.4. (1) From ∂H
∂ai = 1−ai x Ha (x), we have ∂ai = Qa (ai ), where Qa (t) :=
a (x)
1
[x2k−1 ] H1−tx
= (2k−1)!
E[(Sa + tE)2k−1 ]. Stationarity on S n−1 gives Φ(ai ) = Qa (ai ) − λai = 0 for
P
all i = 1, . . . , n, with λ = i ai ∂i h2k (a) = 2k h2k (a) > 0 by Euler’s theorem. Since Q′′′
a (t) =
1
3
2k−4
] > 0 on R, Rolle’s theorem implies that Φ has at most three real roots
(2k−4)! E[E (Sa + tE)

t1 < t2 < t3 . Since Φ(t) = t2k−1 + O(t2k−2 ) → ±∞ as t → ±∞, when three distinct roots exist we
must have δ1 = Φ′ (t1 ) > 0, δ2 = Φ′ (t2 ) < 0, and δ3 = Φ′ (t3 ) > 0.
x
a
(2) Differentiating ∂H
∂ai = 1−ai x Ha (x) a second time yields
∂ 2 Ha
2x2
=
Ha (x),
(1 − ai x)2
∂a2i

x2
∂ 2 Ha
=
Ha (x)
∂ai ∂aj
(1 − ai x)(1 − aj x)
2

(i ̸= j).

2

Ha (x)
∂ h2k
∂ h2k
Since Q′a (t) = [x2k−2 ] (1−tx)
= 2Q′a (ai ), and ∂a
= Q′a (ai ) whenever
2 , we immediately get
∂a2i
i ∂aj
i ̸= j and ai = aj . For ai ̸= aj , the partial-fraction identity


1
x2
x
1
=
−
(1 − ai x)(1 − aj x)
ai − aj 1 − ai x 1 − aj x

gives upon extracting [x2k ]:
Qa (ai ) − Qa (aj )
λai − λaj
∂ 2 h2k
=
=
= λ.
∂ai ∂aj
ai − aj
ai − aj
Writing δα = Q′a (tα ) − λ on each level block of size nα , the Lagrangian Hessian L = ∇2 h2k (a) − λIn
has entry λ between distinct blocks, λ + δα off-diagonal within block α, and λ + 2δα on the diagonal
of block α; this is precisely (9).
(3) If n2 ≥ 2 with ai = aj = t2 (i =
̸ j), then v = ei −ej ∈ a⊥ satisfies v ⊤ Lv = 2δ2 < 0, impossible
at a local minimum. Hence n2 ≤ 1. Now suppose m = 3 and n2 = 1. On the orthogonal complement
of the 3-dimensional block-constant subspace B := span(e(1) , e(2) , e(3) ), every eigenvector of L is
a within-block
in block 1 or 3 with strictly positive eigenvalue δ1 > 0 or δ3 > 0. On B,
P3 contrast
(α)
writing v = α=1 cα e and yα := nα cα , we have
v ⊤ Lv = y ⊤ Ay,

A := λ 13 1⊤
3 + diag(d1 , d2 , d3 ),

dα :=

nα + 1
δα .
nα

Here d1 > 0, d2 = 2δ2 < 0, and d3 > 0. By Cauchy interlacing for the rank-1 positive-semidefinite
update A = diag(d1 , d2 , d3 ) + λ13 1⊤
3 , the eigenvalues µ1 ≤ µ2 ≤ µ3 of A satisfy d2 ≤ µ1 ≤
min(d1 , d3 ) ≤ µ2 ≤ max(d1 , d3 ) ≤ µ3 ; in particular µ2 > 0 and µ3 > 0 unconditionally, so A has a
negative eigenvalue (µ1 < 0, Morse index 1) if and only if det(A) = µ1 µ2 µ3 < 0 (while det(A) = 0
yields µ1 = 0, i.e., Morse index 0). Moreover, by Euler’s homogeneity theorem for the degree-2k
polynomial h2k , La = (∇2 h2k (a) − λI)a = (2k − 2)λa, so a ∈ B is an exact eigenvector of L|B with
strictly positive eigenvalue (2k − 2)λ > 0. Therefore L|B∩a⊥ has exact Morse index 1 if and only if
det(A) < 0. By the matrix determinant lemma,
!
3
X
1
.
det(A) = d1 d2 d3 1 + λ
dα
α=1

P3

Since d1 d2 d3 < 0, det(A) < 0 ⇐⇒ 1 + λ α=1 d1α > 0, which is (10). Finally, writing La =
(2k − 2)λa in block coordinates gives λS1 + (nα + 1)δα tα = (2k − 2)λtα for α = 1, 2, 3, whence
uα := (nα + 1)δα /λ = (2k − 2) − S1 /tα whenever tα ̸= 0.
(4) Let a = (tr1 , t2 , tr3 ) ∈ S 2r be any 3-value critical point of type (r, 1, r) with
t1 < t2 < t3 , and

by a 7→ −a symmetry assume S1 = r(t1 + t3 ) + t2 ≥ 0. From (2k − 2)λ − 2δ2 t2 = λS1 and δ2 < 0,
t2 has the same sign as S1 , so t2 ≥ 0 (with t2 = 0 ⇐⇒ S1 = 0). Also t1 cannot be positive (else
0 < t1 < t2 gives S1 /t1 > S1 /t2 > 2k − 2 =⇒ u1 < 0, contradicting δ1 > 0) nor zero (if S1 > 0),
so t1 = −a < 0 ≤ b = t2 < c = t3 with a, c > 0, b ≥ 0.
11


 Case c ≤ a: Then S1 = b + r(c − a) ≤ b. If b > 0, then S1 /b ≤ 1 < 2 ≤ 2k − 2, giving
u2 = (2k − 2)√
− S1 /b > 0, contradicting δ2 < 0. Hence b = 0, forcing 0 ≤ S1 = r(c − a) ≤ 0,
so c = a = 1/ 2r and a = a(0) .
 Case c > a: The stationarity conditions Qa (c) = λc and Qa (−a) = −λa force aQa (c) +
cQa (−a) = 0. However,


c
(a + c)(1 − (c − a)x)
acx2
a
.
+
=
= (a + c) 1 +
1 − cx 1 + ax
(1 − cx)(1 + ax)
1 − (c − a)x − acx2

Multiplying by Ha (x) = (1 − bx)−1 (1 − (c − a)x − acx2 )−r and extracting [x2k−1 ] gives

a Qa (c) + c Qa (−a)
1
2k−1
= [x
]
a+c
(1 − bx)(1 − (c − a)x − acx2 )r

acx2
+
> 0,
(1 − bx)(1 − (c − a)x − acx2 )r+1
because b ≥ 0, c − a > 0, and ac > 0 make every series coefficient nonnegative and the [x2k−1 ]
coefficient strictly positive—a contradiction.
Thus a(0) = √12r (1r , 0, (−1)r ) is the unique (r, 1, r) critical point. At a(0) , S1 = 0 gives u1 =

u3 = 2k − 2 (so λ/δ1 = λ/δ3 = (r + 1)/(2k − 2)), while Q′ (0) = h2k−2 (a(0) ) = (2r)1k−1 r+k−2
and
k−1

2k r+k−1
r
k−1
2k−2
(0)
′
λ = 2k h2k (a ) = (2r)k
yield Q (0)/λ = r+k−1 , whence δ2 /λ = − r+k−1 and u2 = − r+k−1 .
k
Substituting into (10) gives
det fac(r, 1, r) = 1 +

2r
r+k−1
1
r
1
−
= +
> ,
2k − 2
2k − 2
2 2k − 2
2

r+1
k−2
and λ(δ1−1 + δ2−1 + δ3−1 ) = k−1
− r+k−1
k−1 = − k−1 .

5

Complete Resolution of n = 3 (All k ≥ 2) and Degree 2k = 4 (All
Odd n)

Proof of Theorem 1.5. (1) In dimension n = 3, the only partition of 3 into three positive
√ integers
√ is
2
(1, 1, 1). By Theorem 1.4(4) with r = 1, the unique 3-value critical point on S is (−1/ 2, 0, 1/ 2)
1
and it has Morse index 1 (det fac = 12 + 2k−2
> 21 ) for every k ≥ 2. Therefore every global minimizer
of h2k on S 2 takes at most two distinct values. By the same sign-flip and boundary-exclusion
argument as in the proof of Theorem 1.1, no one-value, same-sign, or zero-coordinate two-value
vector can minimize h2k on S 2 ; hence every global minimizer has opposite-sign two-value type (2, 1)
up to S3 and ±, solving F ′ (θ) = 0 with t∗ = v/u ∈ (1, 2) by Lemma 2.1 and Theorem 1.3.
(2) Fix degree 2k = 4 and any dimension n ≥ 3. For any 3-value critical point a of multiplicity
type (n1 , 1, n3 ) on S n−1 , Φ(t) = Qa (t) − λt = t3 + h1 t2 + (h2 − λ)t + h3 is a monic cubic polynomial
with three distinct real roots t1 < t2 < t3 . By Euler’s partial-fraction identity for any cubic,
1
1
1
1
1
1
+
+
=
+
+
δ1 δ2 δ3
(t1 − t2 )(t1 − t3 ) (t2 − t1 )(t2 − t3 ) (t3 − t1 )(t3 − t2 )
(t3 − t2 ) − (t3 − t1 ) + (t2 − t1 )
=
= 0.
(t2 − t1 )(t3 − t1 )(t3 − t2 )
1
3
Since n1 ≥ 1 and n3 ≥ 1, we have n1n+1
≥ 12 and n3n+1
≥ 12 , while δ1 , δ3 > 0 > δ2 and λ > 0.
Hence (10) obeys


n1 λ
1λ
n3 λ
λ 1
1
1
det fac = 1 +
+
+
≥1+
+
+
= 1 > 0.
n1 + 1 δ1 2 δ2 n3 + 1 δ3
2 δ1 δ2 δ3

12


Thus no 3-value critical point of h4 on S n−1 is a local minimum in any dimension n ≥ 3. By
Theorem 1.3, for every odd n = 2r + 1, the global minimum m(2r + 1, 4) is attained uniquely among
all two-value splits at (r + 1, r). Computing the derivative of fr (t) = h4 (1r+1 , (−t)r )/(r + 1 + rt2 )2
directly gives
r(r + 1)(r + 2)(t + 1) Pr,2 (t)
fr′ (t) =
,
6 (r + 1 + rt2 )3
where shifting t = 1 + s yields Pr,2 (1 + s) = r(r + 1)s3 + 3(r + 1)s2 + 6rs − 6. Because all coefficients
of s, s2 , s3 are strictly positive, s 7→ Pr,2 (1 + s) is strictly increasing on [0, ∞) with Pr,2 (1) = −6 < 0
and Pr,2 (1 + 1/r) = 4(r+1)
> 0, establishing uniqueness of the minimizer s∗ ∈ (0, 1/r).
r2
At r = 1 (n = 3), P1,2 (t) = 2(t3 − 4), so t∗ = 22/3 . Setting x := 21/3 (x3 = 2), we have t∗ = x2 ,
2 + t2∗ = 2(x + 1), and h4 (1, 1, −t∗ ) = t4∗ − 2t3∗ + 3t2∗ − 4t∗ + 5 = 3(x4 − 1) = 3(2x − 1) (using t4∗ = 4t∗
3
and t3∗ = 4). Since (x + 1)(x2 − x + 1) = x3 + 1 = 3, substituting x+1
= x2 − x + 1 gives
m(3, 4) =

(x2 − x + 1)2 (2x − 1)
3(2x − 1)
(x2 − 1)(2x − 1)
5 − 2x − x2
=
=
=
.
4(x + 1)2
12
4
4

Setting y := 2x + x2 = 5 − 4m(3, 4), direct expansion gives y 3 − 12y − 20 = (x3 − 2)(x3 + 6x2 +
12x + 10) = 0. Substituting y = −(4m − 5) yields (4m − 5)3 − 12(4m − 5) + 20 = 0, equivalently
M 3 − 15M 2 + 63M − 45 = 0 for M = 4m(3, 4).
(3) Consider the unbalanced two-value split (p, 1) with n = p + 1 ≥ 3 at 2k = 4 and t = v/u > 0.
e
Expanding H(x)
= (1 − x)−(p+1) (1 + tx)−2 yields the critical-point cubic
p(p + 1)(p + 2)
(p + 1)(p − 2)
Cp (t) := e
h3 + (t − 1)e
h2 = −t3 + (p − 2)t2 −
t+
.
2
6
Its derivative Cp′ (t) = −3t2 + 2(p − 2)t − (p+1)(p−2)
has discriminant −2(p − 2)(p + 7) ≤ 0 for all
2
p ≥ 2, so Cp is strictly decreasing on (0, ∞) with Cp (0) > 0 and limt→∞ Cp (t) = −∞, giving a
unique positive critical ratio t∗ (p) > 0. By the Euler identity in Theorem 1.4(3) (S1 = (p − t)u,
2k − 2 = 2),
(p + 1)δu
S1
=2−
= t∗ (p) − (p − 2),
λ
u

2δ−v
S1
p
=2−
=1+
> 0.
λ
−v
t∗ (p)

Evaluating Cp at the threshold t = p − 2 gives the exact factorization
Cp (p − 2) = −

(p + 1)(p − 2)2 p(p + 1)(p + 2)
(p + 1)(p − 1)(p − 6)
+
=−
.
2
6
3

Since Cp is strictly decreasing on (0, ∞):
 For p ∈ {2, 3, 4, 5} (3 ≤ n ≤ 6), Cp (p − 2) > 0, so t∗ (p) > p − 2, giving δu > 0 and δ−v > 0;
by (9), L = λ11⊤ + δu (Ip + 1p 1⊤
p ) ⊕ 2δ−v ≻ 0, so (p, 1) is a strict local minimum.
√
√
 For p = 6 (n = 7), C6 (4) = 0, giving t∗ (6) = 4 (u = 1/ 22, v = 4/ 22); (1 − x)−6 (1 + 4x)−1
has h0 = 1, h1 = 2, h2 = 13, h3 = 4, h4 = 110, so h4 (u6 , −v) = 110/222 = 5/22, λ = 10/11,
and δu = 0. Since Φ(t) = (t + v)(t − u)(t − trem ) gives δu = (u + v)(u − trem ), the third root
trem of Φ crosses u from (−v, u) to (u, ∞) precisely at n = 7.
 For all p ≥ 7 (n ≥ 8), Cp (p − 2) < 0, so t∗ (p) < p − 2 and δu < 0; every within-block contrast
w = ei − ej ∈ a⊥ (1 ≤ i < j ≤ p) gives w⊤ Lw = 2δu < 0, so (p, 1) is a strict saddle of Morse
index at least p − 1 = n − 2 ≥ 6 (Figure 2(a)).

13


(a) Transcritical Bifurcation of n −
(

0.4

(k
2

(b) Universal O n − Parity-Defect Law k kn −

)

= 4

(

2)

, 2

0.3

cont

(

Strict saddle
n − annihilated
2)

= 2

= 3

= 4

= 5

(limit
(limit
(limit
(limit

40
9

(

9

1)

3

= 4.44

120
9
240
9
400
9

)

20

)

)
)
)

= 13.33

= 26.67

= 44.44

30

+ 1,

)/

r m

(1, 1,

0.2

20

3

(

(

r

0.1
0.0

−0.1

40

k
k
k
k

3

)

n k −

(1, 1,

1)

Strict local min
n − saddle exists

n

Within-block Hessian eigenvalue δu

0.5

1, 1)

on n −
Bifurcation n : t
δu = Q ′ (u) − λ

(

= 7

3

4

5

*

10

1, 1)
= 4,

6

h

4

=

5
22

,

δu = 0

7
8
9
Dimension n

10

11

0

12

101
Odd dimension n

r

= 2

+ 1

(log scale)

102

Figure 2: (a) Exact stability transition of the unbalanced (n − 1, 1) branch at 2k = 4: δu crosses
zero at n = 7 (t∗ = 4, h4 = 5/22), transitioning from a strict local minimum (3 ≤ n ≤ 6) to a strict
saddle of Morse index ≥ n − 2 (n ≥ 8; numerically accompanied by collision with a (1, 1, n − 2)
saddle branch). (b) Convergence of n3 (M(r + 1, r)/mcont (2r + 1, 2k) − 1) to the exact universal
horizontal asymptotes 20k(k−1)
for k = 2, 3, 4, 5.
9
Table 1: Exact certified odd-n Hunter minima m(2r + 1, 2k) versus the continuous lower bound

mcont (2r + 1, 2k) = n1k n/2+k−1
and even neighbors m(2r + 2, 2k) < mcont < m(2r + 1, 2k) <
k
m(2r, 2k) (certified by pure-stdlib rational bisection in verify/verify zero float.py).
m(n − 1, 2k)

(n, 2k)

m(n + 1, 2k)

mcont (n, 2k)

m(n, 2k) (certified)

(3, 4)
(5, 4)
(7, 4)
(9, 4)
(11, 4)

3/16 = 0.18750000
1/6 = 0.16666667
5/32 = 0.15625000
3/20 = 0.15000000
7/48 = 0.14583333

5/24 = 0.20833333
7/40 = 0.17500000
9/56 = 0.16071429
11/72 = 0.15277778
13/88 = 0.14772727

0.2231892121
0.1784922631
0.1620572470
0.1534320462
0.1480943651

1/4 = 0.25000000 22/3 = 1.58740105
3/16 = 0.18750000
1.37113433
1/6 = 0.16666667
1.27106917
5/32 = 0.15625000
1.21342848
3/20 = 0.15000000
1.17597134

0.0919330803
0.0361314646
0.0137771087
0.0051439550

1/8 = 0.12500000
1/16 = 0.06250000
1/32 = 0.03125000
1/64 = 0.01562500

(3, 6)
1/16 = 0.06250000
35/432 = 0.08101852
(3, 8) 5/256 = 0.01953125
35/1152 = 0.03038194
(3, 10) 3/512 = 0.00585938
77/6912 = 0.01113947
(3, 12) 7/4096 = 0.00170898 1001/248832 = 0.00402279

6

Optimal t∗ = v/u

1.42972792
1.34444280
1.29015500
1.25218558

Universal Interlacing and Exact 20k(k−1)
Parity-Defect Law
9n3

Proof of Theorem 1.6. For the strict interlacing (14):
1
 m(2r + 2, 2k) < mcont (2r + 1, 2k) follows because n 7→ mcont (n, 2k) = k!
strictly decreasing in n for k ≥ 2;

Qk−1 1
j
j=0 ( 2 + n ) is

 mcont (2r + 1, 2k) < m(2r + 1, 2k) is Corollary 1.2;
 m(2r + 1, 2k) < m(2r, 2k) follows directly from Theorem 1.4(4): the zero-padded vector
a(0) = √12r (1r , 0, (−1)r ) ∈ S 2r satisfies h2k (a(0) ) = m(2r, 2k) and is a strict Morse-index-1
r
saddle on S 2r (det fac(r, 1, r) = 12 + 2k−2
> 0), so there exist nearby points on S 2r with strictly
smaller h2k . Moreover m(2r + 1, 2k) ≤ M(r + 1, r) trivially, with equality unconditionally for
r = 1 or k = 2 by Theorem 1.5.

Now we prove the universal O(n−3 ) parity-defect law (15) rigorously for any fixed k ≥ 2
as odd n = 2r + 1 → ∞, with uniform error control over the entire minimizing interval. Let
α = (n + 1)/2, β = (n − 1)/2. By Theorem 1.3, every minimizer (u, −v) of M(r + 1, r) satisfies
1+γ/(2n)
t−1
n+1
1 < t∗ = v/u < r+1
r = n−1 . Writing t = 1−γ/(2n) , this is equivalent to γ = 2n t+1 ∈ (0, 2), so every
14


minimizer lies in the fixed compact interval γ ∈ [0, 2]. Parameterize the sphere αu2 + βv 2 = 1
explicitly on γ ∈ [0, 2] by
1+ γ
γ(γ − 4)
n v(γ) := p 2n ,
D(γ) := 1 +
,
4n2
D(γ)
√
√
where the spherical normalization identity α( n u)2 + β( n v)2 = n holds identically for every
γ 2
γ 2
n−1
n ≥ 3 and γ ∈ [0, 2] (since n+1
2 (1 − 2n ) + 2 (1 + 2n ) = nD(γ)). Set η := 1/n ∈ (0, 1/5] and
define the normalized ratio
P


p̃m (γ) m
2k
2k ] exp
α
β
[x
x
m=1 m
h2k u(γ) , (−v(γ))
Rn,k (γ) :=
=
,
2k
mcont (n, 2k)
[x ] H0 (x)

P
√
√
n/2+j−1 2j
m n−1
m
where H0 (x) := (1−x2 )−n/2 = ∞
x and p̃m (γ) := n+1
j=0
j
2 ( n u(γ)) + 2 (− n v(γ)) .
Note two exact identities for all n ≥ 3 and γ ∈ [0, 2]:
√

1− γ
n u(γ) := p 2n ,
D(γ)

√

1 − γ/2
p̃1 (γ) = p
,
D(γ)

p̃2 (γ) ≡ n.

(25)

m
−m/2 = (1 + γ(γ−4) η 2 )−m/2 shows that p̃ (γ)
For every 1 ≤ m ≤ 2k, expanding (1 ∓ γη
m
2 ) and D(γ)
4
is a real-analytic function of (η, γ) on [0, 1/5] × [0, 2], with uniform expansions (all Ok (·) constants
depend only on k):

2
 For odd m = 2j − 1: p̃2j−1 (γ) = 1 − 2j−1
2 γ + Ok (η ) uniformly on [0, 2], with p̃1 (γ) =
(1 − γ2 )(1 + O(η 2 )) from (25).
2

−4jγ
γη 2j
γη 2j
n−1
 For even m = 2j ≥ 4: the O(η) term of n+1
η,
equals j(2j−1)γ
2 (1 − 2 ) + 2 (1 + 2 )
4
2

2

while D(γ)−j = 1 − j(γ 4−4γ) η 2 + Ok (η 4 ) contributes − j(γ 4−4γ) η after multiplying by n; the
±jγη terms cancel identically, leaving
p̃2j (γ) − n =
Set Lodd (x) :=

Pk

j=1

j(j − 1)γ 2
η + Ok (η 3 )
2

(2 ≤ j ≤ k).

P
p̃2j−1 (γ) 2j−1
p̃ (γ)−n
and Leven (x) := kj=2 2j 2j x2j , so
2j−1 x
Rn,k (γ) =

1


2k
.
[x
]
H
(x)
exp
L
(x)
+
L
(x)
0
even
odd
(0)
h2k

Notice that every coefficient of Lodd is Ok (1), every coefficient of Leven is Ok (η) (starting at x4 ),
and for each fixed 1 ≤ r ≤ k, the exact binomial ratio obeys
ρr (n) :=


[x2k−2r ]H0
2r k!/(k − r)!
2r k!
Q
=
=
η r 1 + Ok (η) .
r
2k
(k − r)!
[x ]H0
i=1 (n + 2k − 2i)

Truncating exp(Lodd +Leven ) at degree 2k in x, each monomial x2r (r ≥ 1) multiplies ρr (n) = Ok (η r ).
1. Coarse localization (|γ∗ − 2| = Ok (η 1/2 )): Uniformly for γ ∈ [0, 2], only the x2 term
2
[x2 ]( 12 L2odd ) = 12 p̃1 (γ)2 = (2−γ)
(1 + O(η 2 )) contributes at order η, while every other term
8
≥4
2
4
(x in Lodd , Lodd , . . . or Leven ) multiplies ρr (n) (r ≥ 2) and is Ok (η 2 ). Thus
Rn,k (γ) = 1 +

k(2 − γ)2
η + Ok (η 2 )
4

uniformly on γ ∈ [0, 2].

Evaluating at γ = 2 gives p̃1 (2) = 0, so [x2 ]L2odd = 0, [x4 ]L2odd = 0, and every surviving
term is Ok (η 3 ), i.e., Rn,k (2) = 1 + Ok (η 3 ). Consequently any minimizer γ∗ ∈ [0, 2] satisfies
k
2
2
′ 1/2 where s := γ − 2.
4 (2 − γ∗ ) η ≤ Ck η , whence |s∗ | ≤ Ck η
15


2. Uniform O(η 3 ) expansion on |s| ≤ Ck′ η 1/2 : Write s = γ − 2, so p̃1 (γ) = − 2s (1 + O(η 2 )) and
p̃3 (γ)
= 13 − γ2 + Ok (η 2 ) = − 32 − 2s + Ok (η 2 ). Tracking every monomial x2r contributing above
3
Ok (η 4 ) when |s| ≤ Ck′ η 1/2 :
2

2

 x2 from 12 L2odd : s8 (1 + O(η 2 )) · ρ1 (n) = ks4 η + Ok (s2 η 2 );

 x4 from 12 L2odd : p̃1 · p̃33 · ρ2 (n) = 3s + Ok (s2 + |s|η 2 ) ρ2 (n) = 4k(k−1)
s η 2 + Ok (s2 η 2 + |s|η 3 );
3
2

 x4 from Leven : γ4η (1 + Ok (η 2 )) · ρ2 (n) = 4k(k − 1)η 3 + Ok (|s|η 3 + η 4 );

 x6 from 12 L2odd : 12 ( p̃33 )2 ρ3 (n) = 29 + Ok (|s| + η 2 ) ρ3 (n) = 16k(k−1)(k−2)
η 3 + Ok (|s|η 3 + η 4 ).
9

All remaining terms are uniformly Ok (s4 η 2 + s2 η 3 + η 4 ) = Ok (η 4 ) on |s| ≤ Ck′ η 1/2 : specifically,
1 4
1 4
[x4 ]( 24
Lodd )ρ2 = Ok (s4 η 2 ) = Ok (η 4 ), [x6 ]( 24
Lodd )ρ3 = Ok (|s|3 η 3 ) = Ok (η 9/2 ), [x6 ](Leven )ρ3 =
1 2
4
6
2
4
Ok (η ), [x ]( 2 Lodd Leven )ρ3 = Ok (s η ), and every x2r with r ≥ 4 has coefficient Ok (1) times
ρr (n) = Ok (η 4 ).
3. Exact completion of the square and Ok (η 4 ) bootstrap: Summing the four leading terms and
completing the square in s yields, uniformly on |s| ≤ Ck′ η 1/2 ,


k
8(k − 1) 2
16(k − 2) 16(k − 1)
η3
Rn,k (2 + s) = 1 + η s +
η + k(k − 1) 4 +
−
4
3
9
9
+ Ok (s2 η 2 + |s|η 3 + η 4 )


k
8(k − 1) 2 20k(k − 1) 3
=1+ η s+
η +
η + Ok (s2 η 2 + |s|η 3 + η 4 ),
4
3
9

(26)

η
where the k 3 terms cancel identically. Evaluating (26) at the explicit trial point s0 := − 8(k−1)
3
gives the rigorous upper bound
min Rn,k (γ) ≤ Rn,k (2 + s0 ) = 1 +

γ∈[0,2]

20k(k − 1) 3
η + Ok (η 4 ).
9

Conversely, comparing any global minimizer s∗ against Rn,k (2 + s0 ) in (26) forces k4 η(s∗ +
8(k−1) 2
η) ≤ Ck′′ (s2∗ η 2 + |s∗ |η 3 + η 4 ), which for sufficiently large n immediately bootstraps to
3
|s∗ | = Ok (η). Substituting |s∗ | = Ok (η) back into the error term of (26) makes Ok (s2∗ η 2 +
|s∗ |η 3 + η 4 ) = Ok (η 4 ), yielding both the matching lower bound
Rn,k (2 + s∗ ) = 1 +

20k(k − 1) 3
η + Ok (η 4 )
9

∗ )η/2
2
−2
and |s∗ + 8(k−1)
η| = Ok (η 3/2 ), whence t∗ = 1+(2+s
3
1−(2+s∗ )η/2 = 1 + n + Ok (n ).

Moreover, writing g(ε) := M( n2 + ε, n2 − ε), the second-order Taylor approximation at the half-unit
1 1 2 g ′′ (0)
1 g ′′ (0)
shift ε = 12 is g(1/2)
g(0) ≈ 1 + 2 ( 2 ) g(0) = 1 + 8 g(0) , and for fixed small k this exact finite-n curvature
′′

(0)
g(ε)
term 18 gg(0)
= 14 [ε2 ] g(0)
is a closed rational function of n: e.g.,

k=2:

8(5n + 12)
,
9n(n + 2)3

k=3:

8(125n3 + 1190n2 + 3648n + 3680)
,
75n(n + 2)2 (n + 4)3

20k(k−1)
40
40
whose leading n → ∞ terms are 9n
identically.
3 and 3n3 , matching
9n3

7

Open Conjecture and Reproducibility

Theorem 1.4 and Theorem 1.3 reduce the complete resolution of Hunter’s spherical minimization
problem for all odd dimensions n = 2r + 1 ≥ 5 and all even degrees 2k ≥ 6 to a single explicit
spectral inequality:
16


Conjecture 7.1 (Asymmetric Three-Value Saddle Conjecture for k ≥ 3). For every n ≥ 4, every
k ≥ 3, and every asymmetric 3-value critical point a = (tn1 1 , t2 , tn3 3 ) ∈ S n−1 (n1 ̸= n3 , t1 < t2 < t3 ),
the Hessian determinant factor (10) satisfies det fac > 0 (equivalently, Morse index equals 1).
Extensive numerical verification across n ≤ 26 and 2k ≤ 20 strongly supports Conjecture 7.1 via
two sharper phenomena: (i) the single parameter-free test vector vD := 1 − (n + 2k − 2)e0 (which
⊤ Lv < 0 on every tested asymmetric (n , 1, n )
is exact at every symmetric (r, 1, r) point) yields vD
1
3
D
critical point; and (ii) the real-root residue sum satisfies λ(δ1−1 + δ2−1 + δ3−1 ) ≥ − k−2
>
−1
(whereas
k−1
> −2 suffices for det fac > 0). Proving Conjecture 7.1 immediately upgrades Theorem 1.5 to all
odd n ≥ 3 and all k ≥ 2.
Verification artifacts. The companion MIT repository https://github.com/lluiseriksson/
hunter-conjecture-continuous-measure-odd-n provides three independent verification layers:
1. lean/HunterOddResolution.lean and lean/AuditAxiomsHunter.lean: standalone Initonly Lean 4.36.0 (-DwarningAsError=true), 20/20 theorems, 13 literally zero-axiom, 6
[propext], 1 [propext, Quot.sound], 0 Classical.choice, 0 sorryAx.
2. verify/verify zero float.py: AST-audited pure-stdlib exact-Q verifier (0 float literals,
0 ast.Div, 5/5 suites, 1,540 Beta–Gamma Stein polynomial checks for k = 2..8, 30 exact
(r, 1, r) Hessian matrix checks, exact n = 7 bifurcation check, exact rational bisection
certificates for Table 1, and exact Q-series parity-defect checks for k = 2..6), with deterministic
digest
MASTER SHA256 = 18f15f2fb7415455873015b1d20ec7fe2fa7731a5a637049f9684328fd353786

3. tests/test c34.py and scripts/generate figures.py: 6/6 pytest checks and deterministic STIX 300-DPI figure generation.

References
[1] D. B. Hunter, The positive-definiteness of the complete symmetric functions of even order, Math.
Proc. Cambridge Philos. Soc. 82 (1977), 255–258.
[2] V. J. Baston, Extreme values of the complete symmetric functions of even order, Math. Proc.
Cambridge Philos. Soc. 84 (1978), 493–495.
[3] T. Tao, Schur convexity of complete homogeneous symmetric polynomials, Blog post (2017),
https://terrytao.wordpress.com/2017/08/06/.
[4] S. Brazitikos and C. Pandis, Sharp inequalities for symmetric polynomials, Hunter’s conjecture,
and moments of exponential random variables, preprint (2025), arXiv:2512.12254.

17

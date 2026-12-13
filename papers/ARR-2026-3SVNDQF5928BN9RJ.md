# The Spherical Tomaszewski Theorem Across All Dimensions d = 6 through d = 24: Quartic Moment Minorants, Hadamard Cumulant Absorption, and Exact Rational Certification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3SVNDQF5928BN9RJ/](https://airr.science/papers/ARR-2026-3SVNDQF5928BN9RJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3SVNDQF5928BN9RJ/ARR-2026-3SVNDQF5928BN9RJ-v1.pdf](https://airr.science/papers/ARR-2026-3SVNDQF5928BN9RJ/ARR-2026-3SVNDQF5928BN9RJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3SVNDQF5928BN9RJ` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability
- **Keywords:** Tomaszewski conjecture, spherical random walks, Kluyver integral, Bessel functions, Hadamard cumulant expansion, Sonine-Polya energy bound, quartic moment minorants, exact rational interval arithmetic, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263svndqf5928bn9rj.v1](https://n2t.net/ark:/77985/a1arr20263svndqf5928bn9rj.v1)

## How to Cite

> Lluis Eriksson (2026). The Spherical Tomaszewski Theorem Across All Dimensions d = 6 through d = 24: Quartic Moment Minorants, Hadamard Cumulant Absorption, and Exact Rational Certification. AIRR.SCIENCE, ARR-2026-3SVNDQF5928BN9RJ (v1). https://airr.science/papers/ARR-2026-3SVNDQF5928BN9RJ/

```bibtex
@article{arr_2026_3svndqf5928bn9rj,
  author  = {Lluis Eriksson},
  title   = {{The Spherical Tomaszewski Theorem Across All Dimensions d = 6 through d = 24: Quartic Moment Minorants, Hadamard Cumulant Absorption, and Exact Rational Certification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3SVNDQF5928BN9RJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-3SVNDQF5928BN9RJ/},
}
```

## Abstract

Let u_1,...,u_n be independent random vectors uniformly distributed on the Euclidean unit sphere S^{d-1} in R^d, and let a = (a_1,...,a_n) in S^{n-1} be any deterministic unit weight vector. Extending Tomaszewski's 1986 conjecture (proved for d = 1 Rademacher variables by Keller and Klein, Annals of Mathematics, 2022, and treated for d in {2,3,4,5} in a companion preprint), we prove unconditionally that P(||sum_{i=1}^n a_i u_i||_2 <= 1) >= 1/2 for every integer n >= 1, every a in S^{n-1}, and all nineteen dimensions d in {6,7,...,24}, with equality if and only if |supp(a)| = 2. Two new exact structural ingredients drive the proof. For large weights a_1 = max_i |a_i| >= a_0(d), exact third- and fourth-moment identities for R^2 = ||sum_{j>=2} a_j u_j||_2^2 with strictly negative finite-n quartic correction -96/(d^2(d+2)) sum_{i<j} a_i^4 a_j^4, combined with a one-line monotonicity identity in the rescaled variable v = (R^2-mu)/(2 a_1 sqrt(mu)), reduce the entire regime a_1 in [a_0(d), 1] to a single 1D rational quartic minorant Q_4(v) <= F_d(v; lambda_0) and one scalar balance inequality. For small weights a_1 <= a_0(d), cell-wise (M_4, M_6) Hadamard cumulant absorption into the Kluyver Fourier-Bessel reference integrand, uniform-in-n simplex envelopes on mid- and high-frequency ranges via a self-contained Sonine-Polya energy bound, and explicit cell-to-center and midpoint quadrature error formulas certify inf_{a_1 <= a_0(d)} P_d(a) >= LB_small(d) >= 0.501488 > 1/2 across all nineteen dimensions. All finite-regime inequalities are certified by AST-audited zero-float exact-Q/Z interval arithmetic (0 float literals, 0 float calls, 6/6 pytest), and the discrete algebraic kernel is verified in zero-import Lean 4.36.0 (17 constructive theorems, 0 sorry, 0 Classical.choice). We also prove two all-dimension laws: the exact Laplace asymptotic L_1(d) = (4 sqrt(2)/pi^{3/2}) d^{-1/2} (e/2)^{d/4}(1 + O(d^{-1})) for the Gaussian-weighted Kluyver L^1 norm, and the exact closed-form slope coeff(d) = (c_d^2 sqrt(pi)/(2d-3)) Gamma(d-2)/Gamma(d-3/2) ~ (4 sqrt(pi d))^{-1} for extreme three-weight vectors, together with a complete proof that coeff(d) is strictly decreasing for all d >= 3.

## Full Text

The Spherical Tomaszewski Theorem Across All
Dimensions d = 6 through d = 24:
Quartic Moment Minorants, Hadamard Cumulant Absorption, and Exact Rational
Certification
Lluís Eriksson
Independent Researcher

December 8, 2026

Abstract
Let u1 , . . . , un be independent random vectors uniformly distributed on the Euclidean unit
sphere S d−1 ⊂ Rd , and let a = (a1 , . . . , an ) ∈ S n−1 be any deterministic unit weight vector.
Extending Tomaszewski’s 1986 conjecture—proved for d = 1 Rademacher variables by Keller and
Klein (Annals of Mathematics, 2022) and treated for d ∈ {2, 3, 4, 5} in a companion preprint—we
prove unconditionally that
!
n
X
1
P
ai ui ≤ 1 ≥
2
i=1
2

for every integer n ≥ 1, every a ∈ S n−1 , and all nineteen dimensions d ∈ {6, 7, . . . , 24}, with
equality if and only if | supp(a)| = 2. This extends the resolved spherical range by nineteen
consecutive dimensions up to d = 24.
Two new exact structural ingredients drive the proof. For large weights a1 = maxi |ai | ≥ a0 (d),
2
P
we derive exact third- and fourth-moment identities for R2 =
whose finite-n quartic
j≥2 aj uj
2
P
96
4 4
correction − d2 (d+2) i<j ai aj is strictly negative for every n ≥ 3, and pair them with a one-line
√
monotonicity identity in the rescaled variable v = (R2 −µ)/(2a1 µ); this reduces the entire regime
a1 ∈ [a0 (d), 1] to a single 1D rational quartic minorant Q4 (v) ≤ Fd (v; λ0 ) and one scalar balance
inequality. For small weights a1 ≤ a0 (d), we absorb cell-wise (M4 , M6 ) Hadamard cumulants
directly into the Kluyver Fourier–Bessel reference integrand, prove uniform-in-n simplex envelopes
on both mid-frequency and high-frequency ranges via a self-contained Sonine–Pólya energy bound,
and establish explicit cell-to-center and midpoint quadrature error formulas.
All finite-regime inequalities across d = 6, . . . , 24 are certified by AST-audited zero-float
exact-Q/Z interval arithmetic (zero float literals, zero float calls). The algebraic kernel—integerlist Newton–Maclaurin bounds, fourth-moment negativity, rescaled v-monotonicity, Hadamard
c4,d and c6,d identities, Cauchy–Schwarz moment bounds, and all nineteen rational quartic
balance inequalities—is checked in zero-import Lean 4.36.0 (17 constructive theorems, 0 sorry, 0
Classical.choice). √
Finally, we prove two all-dimension analytic theorems: the exact Laplace
4 2 −1/2
asymptotic L1 (d) = π3/2 d
(e/2)d/4 (1 + O(d−1 )) for the Gaussian-weighted Kluyver L1 norm,
√
√
c2d π Γ(d−2)
−1
and the exact closed-form slope coeff(d) = 2d−3
for extreme three-weight
Γ(d−3/2) ∼ (4 πd)
√
vectors aε = ( 1 − 2ε2 , ε, ε), together with a complete proof that coeff(d) is strictly decreasing
for all d ≥ 3.

1

Introduction and Main Results

In 1986, Bogusław Tomaszewski [5] conjectured that for any unit vector a = (a1 , . . . , an ) ∈ S n−1
and independent Rademacher signs ε1 , . . . , εn ∈ {−1, +1} = S 0 ,
P

n
X

!

ai εi ≤ 1

i=1

1

1
≥ .
2

(1)


Following landmark partial bounds by Holzman and Kleitman [6] (3/8), Bentkus and Dzindzalieta
[2], and Boppana and Holzman [3], Tomaszewski’s conjecture in dimension d = 1 was proved
unconditionally by Keller and Klein [7].
A natural isotropic generalization replaces Rademacher signs on S 0 by independent uniform
random unit vectors u1 , . . . , un ∼ Unif(S d−1 ) in Rd :
n
X

Pd (a) := P

!

i=1

Notice that E[∥
a1 , a2 > 0,

2
i=1 ai ui ∥2 ] =

Pn

≤1

ai ui

≥

2

1
2

for all n ≥ 1, a ∈ S n−1 .

(2)

2
i=1 ai = 1, and for any two-point support a = (a1 , a2 , 0, . . . , 0) with

Pn

∥a1 u1 + a2 u2 ∥22 = 1 + 2a1 a2 ⟨u1 , u2 ⟩ ≤ 1 ⇐⇒ ⟨u1 , u2 ⟩ ≤ 0,

which occurs with probability exactly 1/2 in every dimension d ≥ 1. On the other hand, as n → ∞
P
d
with equal weights ai = n−1/2 , the central limit theorem yields ∥ ai ui ∥22 −
→ χ2d /d, whose cumulative
distribution at the mean is strictly above 1/2 for every finite d ≥ 1 and approaches 1/2 from above
as 12 + 3√1πd + O(d−3/2 ) when d → ∞.
In the author’s companion preprint [4], the cases d ∈ {2, 3, 4, 5} were treated by splitting on
P
a1 = maxi |ai |: conditioning on R =
with a linear tangent minorant closes a1 ≥ alin
j≥2 aj uj
0 (d),
2

2

while unabsorbed Kluyver inversion against the Gaussian reference e−t /(2d) closes a1 ≤ δFB (d).
At d = 6, however, the linear-tangent threshold climbs to alin
0 (6) ≈ 0.6469 (and approaches 1 as
d → ∞), opening an unclosed threshold gap above the unabsorbed Fourier–Bessel
limit. Moreover,
R
2
in high dimensions, the Gaussian-weighted Kluyver L1 norm L1 (d) = 0∞ |Kd (t)|e−t /(2d) dt grows
exponentially as (e/2)d/4 , magnifying unabsorbed characteristic-function deviations as d increases.
In this paper, we replace both mechanisms simultaneously: quartic moment minorants drop
the large-weight threshold below 0.57 across d = 6, . . . , 24, while (M4 , M6 ) Hadamard cumulant
absorption and uniform-in-n simplex tail envelopes close the entire complementary regime a1 ≤ a0 (d)
across all nineteen dimensions d ∈ {6, 7, . . . , 24}.

1.1

Notation

Without loss of generality, by rotational invariance and antipodal symmetry ui 7→ −ui , we assume
P
a1 ≥ a2 ≥ · · · ≥ an > 0 with ni=1 a2i = 1 and n ≥ 3 (since n = 1 gives Pd (a) = 1 and n = 2 gives
Pd (a) = 1/2). For d ≥ 2, let ν := d/2 − 1, let Jα be the Bessel function of the first kind, and let the
normalized spherical Bessel characteristic function be
jν (x) := Γ(ν + 1)

 ν
2

x

Jν (x) =

 
∞
X
(−1)m Γ(ν + 1) x 2m
m=0

m! Γ(ν + m + 1)

2

h

i

= Eu∼Unif(S d−1 ) eix⟨e1 ,u⟩ . (3)

The marginal density of a single coordinate X = ⟨e1 , u⟩ ∈ [−1, 1] on S d−1 is
d−3

cd := √

gd (x) = cd (1 − x2 ) 2 ,

Γ(d/2)
,
π Γ((d − 1)/2)

(4)

d−3

with cumulative distribution Φd (t) := P(⟨e1 , u⟩ ≤ t) = 12 +cd 0t (1−x2 ) 2 dx for t ∈ [−1, 1] (extended
by Φd (t) = 0 for t < −1 and Φd (t) = 1 for t > 1).
√
R

Given a1 ∈ (0, 1), set µ := 1 − a21 =

2
j=2 aj , λ(a1 ) :=

Pn

1−a21
> 0, R2 :=
2a1

2
j=2 aj uj 2 , and the

Pn

elementary symmetric polynomials in the remaining squared weights bj := a2j (j ≥ 2):
e1 :=

X
j≥2

bj = µ,

e2 :=

X

bi bj ,

e3 :=

2≤i<j

X

e4 :=

bi bj bk ,

2≤i<j<k

Finally, denote the fourth and sixth weight moments by M4 (a) :=
2

X

bi bj bk bℓ .

2≤i<j<k<ℓ

Pn
4
6
i=1 ai and M6 (a) :=
i=1 ai .

Pn


1.2

Statement of Main Theorems

Theorem 1.1 (Universal Moment Identities, v-Monotonicity, and Quartic Minorant Principle). Let
d ≥ 2 and let a1 , . . . , an be real weights.
(a) Exact central moments through order 4: For any finite collection of weights c1 , . . . , cm ≥ 0
P
with bj := c2j , µ := m
j=1 bj > 0, elementary symmetric polynomials er = er (b1 , . . . , bm ),
R2 :=

2
2
j=1 cj uj 2 , and Y := R − µ:

Pm

E[Y ] = 0,

4
e2 ,
d


Var(R2 ) = E[Y 2 ] =

(5)

4µ
48
e3 ∈ 0,
Var(R2 ) ,
2
d
d


X
24
96
48 2 1152
4
2 2
2 6
Var(R2 ).
E[Y ] = 2 e2 + 3 e4 − 2
b b ≤ µ
+
d
d
d (d + 2) 1≤i<j≤m i j
d d2


E[Y 3 ] =

(6)
(7)

In particular, the finite-m quartic correction is strictly negative, so the Gaussian moment ratio
bound in (7) holds identically for every m ≥ 2 (both for m = n − 1 remaining weights with
µ = 1 − a21 and for all m = n weights with µ = 1).
2
2
(b) Universal rescaled v-monotonicity: Now let n ≥ 3, a ∈ S n−1 with a√
1 ∈ (0, 1), µ = 1 − a1 , R =
2
2
Pn
√
1−a1
2
j=2 aj uj 2 , and v := (R − µ)/(2a1 µ) ∈ [−λ, ∞) where λ =
2a1 . Then conditionally
on R,
!
!
n
X
−v
P
ai ui ≤ 1 R = Fd (v; λ) := Φd p
1 + v/λ
i=1
2

(with Fd (−λ; λ) = 1). For every fixed v > −λ, the argument t(v; λ) := −v/ 1 + v/λ satisfies
p

∂
v2
t(v; λ) = − 2
≤ 0,
∂λ
2λ (1 + v/λ)3/2

(8)

so Fd (v; λ) is pointwise non-increasing in λ (equivalently, non-decreasing in a1 ).
√ 2
1−a
(c) Single-quartic large-regime criterion: Fix a0 ∈ (0, 1) with λ0 := 2a0 0 , and let b2 , b3 , b4 > 0
satisfy the strict balance condition
b2 >

λ20


6 24
+
b4
d d2


(9)

and the global pointwise minorant inequality
Q4 (v) :=


1
+ cd −v + b2 v 2 + b3 v 3 − b4 v 4 ≤ Fd (v; λ0 )
2

for all v ≥ −λ0 .

(10)

Then Pd (a) > 21 for every n ≥ 3 and every unit weight vector a ∈ S n−1 with maxi |ai | ≥ a0
and | supp(a)| ≥ 3.
Theorem 1.2 (Hadamard Cumulant Absorption and Sonine–Pólya Energy Tail Envelope). Let
d ≥ 4, ν = d/2 − 1 ≥ 1, and let r1 := jν,1 > 0 denote the first positive zero of Jν .
(a) Exact Kluyver representation: For every a ∈ S n−1 with n ≥ 3 and a1 < 1,
Pd (a) =

Z ∞
0

Kd (t)

n
Y

jν (ak t) dt,

k=1

3

Kd (t) :=

1
tν Jν+1 (t).
2ν Γ(ν + 1)

(11)


(b) Exact Hadamard cumulant expansion and monotonicity: On [0, r1 ),
x2
+ c4,d x4 + c6,d x6 + R8,d (x),
2d
1
1
c4,d = 2
,
c6,d = 3
,
4d (d + 2)
3d (d + 2)(d + 4)

− log jν (x) =

(12)

where every Taylor coefficient of − log jν (x) is strictly positive. Hence both R6,d (x)/x4 :=
c6,d x2 + R8,d (x)/x4 and R8,d (x)/x6 are nonnegative and strictly increasing on [0, r1 ). Thus for
any a ∈ S n−1 with a1 ≤ a0 and any t ∈ [0, r1 /a0 ),
t2
M6
exp − − c4,d M4 t4 − c6,d M6 t6 − 6 R8,d (a0 t)
2d
a0

n
Y

!

≤

jν (ak t)

k=1

!

t2
≤ exp − − c4,d M4 t4 − c6,d M6 t6 ,
2d
(13)
where the moments obey the universal inequalities M42 ≤ M6 ≤ a20 M4 ≤ a40 .
(c) Self-contained
Sonine–Pólya energy tail bound: For every order µ > 12 and every t∗ >
p
2
µ − 1/4, the energy functional
t2
Eµ (t) := t Jµ (t)2 + 2
t − µ2 + 1/4


satisfies Eµ′ (t) ≤ 0 for all t ≥ t∗ . In particular, |Jµ (t)| ≤

 2
d √
t Jµ (t)
dt


(14)

q

Eµ (t∗ )/t for all t ≥ t∗ .

Combining Theorems 1.1 and 1.2 with Propositions 3.1–3.2 and exact rational Q/Z interval
certificates yields our main theorem.
Theorem 1.3 (Unconditional Spherical Tomaszewski Theorem for d = 6, . . . , 24). For every
dimension d ∈ {6, 7, . . . , 24}, every integer n ≥ 1, and every unit vector a ∈ S n−1 ,
n
X

P

i=1

!

≤1

ai ui

≥

2

1
,
2

with equality if and only if | supp(a)| = 2.
Remark 1.4 (Combined Range 1 ≤ d ≤ 24). Theorem 1.3 is unconditional and self-contained for all
nineteen dimensions d ∈ {6, . . . , 24} (including d = 8, the octonionic sphere S 7 ). Combined with
Keller and Klein [7] (d = 1) and the author’s unrefereed companion preprint [4] (d ∈ {2, 3, 4, 5}), the
spherical Tomaszewski inequality (2) is covered across all dimensions 1 ≤ d ≤ 24.
We also establish two all-dimension analytic laws governing the high-dimensional behavior of
(2), and record an exact third-cumulant identity motivating future all-d work.
Theorem 1.5 (All-Dimension Structural Laws). Let d ≥ 3.
(a) Exact Laplace asymptotic of the Kluyver L1 norm: The Gaussian-weighted Kluyver L1 norm
satisfies
√
 
Z ∞

4 2 −1/2 e d/4
−t2 /(2d)
L1 (d) :=
|Kd (t)| e
dt = 3/2 d
1 + O(d−1 )
(d → ∞). (15)
2
π
0
In particular, while 0∞ Kd (t)e−t /(2d) dt = P(χ2d ≤ d) → 12 remains O(1) by cancellation, its
L1 norm grows exponentially in d with base (e/2)1/4 ≈ 1.0797.
R

2

4


(b) Exact extreme-weight linear √
slope and strict dimensional monotonicity: For every d ≥ 3, the
near-two-point family aε := ( 1 − 2ε2 , ε, ε) ∈ S 2 satisfies, as ε → 0+ ,
Pd

p

1 − 2ε2 , ε, ε


=

1
+ coeff(d) ε + Od (ε2 ),
2

(16)

with the exact closed form
c2 2d−3
d−2 d−1
coeff(d) = d
B
,
2d − 3
2
2


√
c2d π Γ(d − 2)
1
=
∼ √
2d − 3 Γ(d − 3/2)
4 πd

(d → ∞).

(17)

Moreover, coeff(d + 1) < coeff(d) strictly for every integer d ≥ 3. For odd d ∈ {3, 5, 7, 9}, (17)
3
5
70
yields coeff(3) = 16 , coeff(5) = 35
, coeff(7) = 77
, and coeff(9) = 1287
.
Proposition 1.6 (Exact Standardized Skewness and Formal Edgeworth Heuristic). For any d ≥ 2
P
and any a ∈ S n−1 with | supp(a)| ≥ 3, let X := ∥ ni=1 ai ui ∥22 − 1, σa2 := Var(X) = d4 e2 (a2 ), and
Za := X/σa . Then the standardized third cumulant of Za is identically
κ3 (Za ) =

E[X 3 ]
6 e3 (a2 )
√
≥ 0.
=
σa3
d e2 (a2 )3/2

Remark 1.7 (Formal Edgeworth Cancellation and Dimensional Monotonicity). In the formal Edge

κ2
worth expansion P(Z ≤ z) ≈ Φ(z) − ϕ(z) κ63 H2 (z) + κ244 H3 (z) + 723 H5 (z) + . . . , every odd-degree
probabilist’s Hermite polynomial vanishes at z = 0 (H2m+1 (0) = 0) while H2 (0) = −1. Thus, formally, the kurtosis and squared-skewness terms annihilate at z = 0, leaving the positive leading shift
e3 (a2 )
1
+ κ63√(Z2πa ) = √2πd
≥ 0. Making this expansion rigorous with an explicit finite-d, uniform-in-a
e2 (a2 )3/2
remainder remains an open problem.
Separately, while [4] exhibited vectors where P2 (a) < P3 (a), Theorem 1.5(b) shows strict decay
coeff(d + 1) < coeff(d) for all d ≥ 3, and numerical quadrature (‘1e-11‘ tolerance) across extreme and
balanced vectors in dimensions d = 3, . . . , 30 uncovered zero violations of the following conjecture.
Conjecture 1.8 (Dimensional Monotonicity for d ≥ 3). For every n ≥ 1, every unit weight vector
a ∈ S n−1 , and every integer d ≥ 3,
Pd (a) ≥ Pd+1 (a).
√ P
Since limd→∞ Pd (a) = 12 for every fixed a ∈ S n−1 (as d(∥ ai ui ∥22 − 1) converges in distribution
to a centered Gaussian), a proof of Conjecture 1.8 for all d ≥ d0 (for any d0 ≤ 24) would immediately
prove (2) for all d ≥ 1.

2

Proof of Theorem 1.1: Exact Moments, v-Monotonicity, and
Quartic Minorants

2.1

Exact Central Moments of R2 Through Order 4

We first record the elementary isotropic spherical expectations used in expanding Y = R2 − µ =
P
2 2≤i<j ai aj ⟨ui , uj ⟩.
Lemma 2.1 (Isotropic Inner-Product Moments on S d−1 ). Let u1 , u2 , u3 , u4 be independent uniform
random vectors on S d−1 (d ≥ 2). Then:
1
1
1
2
2
2
(i) E[u1 u⊤
1 ] = d Id , hence E[⟨u1 , u2 ⟩ ] = d and E[⟨u1 , u2 ⟩ ⟨u1 , u3 ⟩ ] = d2 .
3
(ii) E[⟨u1 , u2 ⟩4 ] = d(d+2)
.

(iii) E[⟨u1 , u2 ⟩⟨u2 , u3 ⟩⟨u3 , u1 ⟩] = d12 and E[⟨u1 , u2 ⟩⟨u2 , u3 ⟩⟨u3 , u4 ⟩⟨u4 , u1 ⟩] = d13 .
(iv) If a product of inner products
its expectation is 0.

Qk

r=1 ⟨uir , ujr ⟩ has some index occurring an odd number of times,

5


Proof. Part (iv) follows immediately from invariance of Unif(S d−1 ) under uv 7→ −uv . For (i),
2
rotational invariance forces E[u1 u⊤
1 ] = αId , and taking the trace gives 1 = E[∥u1 ∥2 ] = dα, so
2
α = 1/d. Conditioning on u1 then yields E[⟨u1 , u2 ⟩2 | u1 ] = d1 ∥u1 ∥2 = d1 and E[⟨u1 , u2 ⟩2 ⟨u1 , u3 ⟩2 |
u1 ] = d12 . For (iii), iteratively taking expectations over u2 , u3 (and u4 ) using E[uu⊤ ] = d1 Id
gives E[⟨u1 , u2 ⟩⟨u2 , u3 ⟩⟨u3 , u1 ⟩] = E[⟨u1 , d12 u1 ⟩] = d12 and similarly d13 for the 4-cycle. For (ii),
d

by rotational invariance ⟨u1 , u2 ⟩ = Z1 / ∥Z∥2 where Z ∼ N (0, Id ) is independent of ∥Z∥2 . Since
Z14 = (⟨u1 , u2 ⟩4 ) ∥Z∥42 with E[Z14 ] = 3 and E[∥Z∥42 ] = E[(χ2d )2 ] = d(d + 2), we obtain E[⟨u1 , u2 ⟩4 ] =
3
d(d+2) .
Lemma 2.2 (Elementary Newton–Maclaurin Inequalities). For any real numbers b2 , . . . , bn ≥ 0
P
P
P
P
with e1 = bj , e2 = i<j bi bj , e3 = i<j<k bi bj bk , and e4 = i<j<k<ℓ bi bj bk bℓ ,
2e2 ≤ e21 ,

3e3 ≤ e1 e2 ,

4e4 ≤ e1 e3 ,

12e4 ≤ e21 e2 .

Proof. Expanding the symmetric products in the commutative ring R directly yields e2 − 2e =

2
1
P 2
P
P
2
2
i bi ≥ 0, e1 e2 − 3e3 =
i̸=j bi bj ≥ 0, and e1 e3 − 4e4 =
i∈{j,k},
/
j<k bi bj bk ≥ 0. Multiplying 4e4 ≤

e1 e3 by 3 and substituting 3e3 ≤ e1 e2 gives 12e4 ≤ e21 e2 . (Our Lean 4 file checks these four inequalities
over arbitrary lists of nonnegative integers List Int; equivalently, each homogeneous polynomial
m
m
inequality extends from Zm
≥0 to Q≥0 by clearing denominators and to R≥0 by continuity.)
Proof of Theorem 1.1. Part (a). Write Y = 2 e∈E we ξe over E = {{i, j} : 2 ≤ i < j ≤ n},
where w{i,j} := ai aj and ξ{i,j} := ⟨ui , uj ⟩. By Lemma 2.1(iv), E[Y ] = 0, and in E[Y 2 ] =
P
P
4 e,f ∈E we wf E[ξe ξf ] only diagonal pairs e = f survive, yielding E[Y 2 ] = d4 i<j a2i a2j = d4 e2 .
P
In E[Y 3 ] = 8 e1 ,e2 ,e3 ∈E we1 we2 we3 E[ξe1 ξe2 ξe3 ], every surviving triple must have even degree at
every vertex, hence must form a triangle {i, j}, {j, k}, {k, i} on three distinct indices 2 ≤ i < j <
k ≤ n. Each triangle appears in 3! = 6 orderings and has expectation 1/d2 by Lemma 2.1(iii), so
P

E[Y 3 ] = 8 · 6 ·

1 X 2 2 2
48
a a a = 2 e3 .
d2 i<j<k i j k
d

2
Since 0 ≤ 3e3 ≤ µe2 by Lemma 2.2, we obtain 0 ≤ E[Y 3 ] ≤ 16µ
e = 4µ
d Var(R ).
d2 2
P
Q
Q
In E[Y 4 ] = 16 e1 ,e2 ,e3 ,e4 ∈E 4r=1 wer E[ 4r=1 ξer ], every 4-edge multigraph with all vertex degrees
even belongs to exactly one of three isomorphism classes:
3
1. One edge repeated four times (e1 = e2 = e3 = e4 = {i, j}): contributes 16 · d(d+2)
48 P
4 4
i<j ai aj by Lemma 2.1(ii).
d(d+2)

P

4 4
i<j ai aj =

2. Two distinct edges each repeated twice (either sharing
one vertex or vertex-disjoint): for each
4
unordered pair {e, f } of distinct edges there are 2 = 6 placements, and in both the incident
P
and disjoint configurations E[ξe2 ξf2 ] = 1/d2 by Lemma 2.1(i). Since 6 {e,f }, e̸=f we2 wf2 =


P
P
P
P
3 ( e we2 )2 − e we4 = 3 e22 − i<j a4i a4j , this class contributes d482 e22 − d482 i<j a4i a4j .
3. A simple 4-cycle on four distinct indices 2 ≤ i < j < k < ℓ ≤ n: there are 3 distinct 4cycles on {i, j, k, ℓ} and 4! = 24 orderings of the four edges of each cycle, giving 3 · 24 = 72
terms per quadruple, each with expectation 1/d3 by Lemma 2.1(iii). This class contributes
e .
16 · 72 · d13 e4 = 1152
d3 4
48
96
Summing the three classes and observing d(d+2)
− d482 = − d2 (d+2)
< 0 yields the exact identity in (7).
2
Dropping the non-positive finite-n term and applying 2e2 ≤ µ and 12e4 ≤ µ2 e2 from Lemma 2.2
gives

E[Y 4 ] ≤

48 µ2
1152 µ2
6 24
·
e
+
· e2 = µ2
+
2
2
3
d
2
d
12
d d2


4
6 24
e2 = µ2
+
Var(R2 ).
d
d d2


Part (b). Let S ′ := nj=2 aj uj so R = ∥S ′ ∥2 . Conditionally on S ′ , the event ∥a1 u1 + S ′ ∥22 ≤ 1
is equivalent to a21 + R2 + 2a1 R⟨u1 , Ŝ ′ ⟩ ≤ 1 (where Ŝ ′ = S ′ /R when R > 0, and the event holds
P

6


√
√
surely when R = 0 since a1 ≤ 1). Using 1 − a21 = µ, Y = R2 − µ = 2a1 µ v, and λ = µ/(2a1 ), we
have R2 = µ(1 + v/λ) and
−v
1 − a21 − R2
−Y
= p
=: t(v; λ).
=
√ p
2a1 R
2a1 µ 1 + v/λ
1 + v/λ
Differentiating t(v; λ) = −v(1 + v/λ)−1/2 with respect to λ for any v > −λ yields
∂
v
1
(1 + v/λ)−3/2 − 2
t(v; λ) = (−v) −
∂λ
2
λ


= −

v2
≤ 0.
2λ2 (1 + v/λ)3/2

Since Φd is non-decreasing, Fd (v; λ) = Φd (t(v; λ)) is non-increasing in λ for every v ≥ −λ.
2)
Part (c). Let a ∈ S n−1 satisfy a1 ≥ a0 and | supp(a)| ≥ 3, so e2 > 0 and Var(v) = Var(R
> 0.
4a21 µ
√ 2
1−a
Since a1 ≥ a0 implies λ = 2a1 1 ≤ λ0 , Part (b) and (10) give
Fd (v; λ) ≥ Fd (v; λ0 ) ≥ Q4 (v) =


1
+ cd −v + b2 v 2 + b3 v 3 − b4 v 4
2

for every v ≥ −λ ≥ −λ0 . Taking expectations and using E[v] = 0, E[v 3 ] ≥ 0 (from (6)), b3 > 0, and
4]
√ 4 ≤ λ2 ( 6 + 24
E[v 4 ] = (2aE[Y
)E[v 2 ] ≤ λ20 ( d6 + d242 )E[v 2 ] (from (7) and λ ≤ λ0 ), we conclude that
d
d2
1 µ)
6 24
1
1
+ 2 b4 E[v 2 ] > ,
Pd (a) = E Fd (v; λ) ≥ + cd b2 − λ20
2
d d
2


by (9) and E[v 2 ] > 0.

2.2

Exact Rational Pythagorean Thresholds and Zero-Float Certification of (10)

Selecting a0 ∈ Q ∩ (0, 1) from a primitive Pythagorean triple makes s :=
ously:

q

1 − a20 rational simultane-

231
231
• For d ∈ {6, 7}: the triple (160, 231, 281) gives a0 = 160
281 ≈ 0.5694, s = 281 , λ0 = 320 , and exact
11
0
0
saturation endpoints v− = − 1−a
= − 21
and v+ = 1+a
= 21
s
s
11 .
153
153
• For d ∈ {8, . . . , 24}: the triple (104, 153, 185) gives a0 = 104
185 ≈ 0.5622, s = 185 , λ0 = 208 , and
9
0
0
exact saturation endpoints v− = − 1−a
= − 17
and v+ = 1+a
= 17
s
s
9 .

Define the normalized functions Hd (v) := (Fd (v; λ0 ) − 21 )/cd and Pd (v) := (Q4 (v) − 12 )/cd =
−v + b2 v 2 + b3 v 3 − b4 v 4 , so (10) is equivalent to Gd (v) := Hd (v) − Pd (v) ≥ 0 for all v ≥ −λ0 . Because
t(v; λ0 ) ≥ 1 on [−λ0 , v− ] and t(v; λ0 ) ≤ −1 on [v+ , ∞), the certification splits into four exact rational
regions:
1. Local convexity around v = 0 (v ∈ [−1/50, 1/50]): Observe that Gd (0) = 0 and G′d (0) =
−1 − (−1) = 0 identically (canceling cd ), while G′′d (0) = λ10 − 2b2 > 0. Certifying G′′d (v) > 0
via exact rational interval arithmetic on [−1/50, 1/50] implies Gd (v) ≥ 0 on [−1/50, 1/50] by
Taylor’s theorem.
2. Tail region (v ≥ v+ ): Here Fd (v; λ0 ) = 0, so Gd (v) = − 2c1d − Pd (v) ≥ 0 reduces to certifying
′
Q4 (v+ ) ≤ 0 together with Q′4 (v+ ), Q′′4 (v+ ), Q′′′
4 (v+ ) ≤ 0 (which enforces Q4 (v) ≤ 0 for all
v ≥ v+ since b4 > 0).
3. Left saturation region (v ∈ [−λ0 , v− ]): Here Fd (v; λ0 ) = 1, so 1 − Q4 (v) > 0 is certified by
adaptive exact-Q interval evaluation (using an exact rational enclosure of π via Machin’s
formula for cd ).

7


4. Active interior regions (v ∈ [v− , −1/50] and v ∈ [1/50, v+ ]): Here Fd (v; λ0 ) = Φd (t(v; λ0 )) is
strictly decreasing in v, while Φd (t) is enclosed in exact-Q via the closed-form binomial integral
of (1 − x2 )(d−3)/2 (exact polynomial for odd d; exact algebraic term plus alternating arcsin
series for even d). Adaptive bisection certifies Gd (v) > 0 on every subinterval.
The AST-audited zero-float script src/verify_large_regime_exact_q.py executes all four checks
across d = 6, . . . , 24 in under 30 seconds, producing data/large_regime_certs.json. All nineteen
rational parameter tuples (a0 , λ0 , b2 , b3 , b4 ) and adaptive subinterval counts are tabulated in Table 1.

3

Proof of Theorem 1.2 and Complete Small-Regime Envelopes

3.1

Kluyver’s Integral, Hadamard Cumulants, and Sonine–Pólya Energy

Proof of Theorem 1.2(a)–(b). Part (a). For S = nk=1 ak uk , independence and rotational invariQ
ance give E[ei⟨ξ,S⟩ ] = nk=1 jν (ak ∥ξ∥2 ) for all ξ ∈ Rd . Integrating this characteristic function against
the Fourier transform of the unit ball indicator 1{∥x∥2 ≤1} ,
P

1d
B (ξ) =

Z

−i⟨ξ,x⟩

e

1

∥x∥2 ≤1

dx =

2π
∥ξ∥2

!d/2

Jd/2 (∥ξ∥2 ),

d/2

2π
in spherical coordinates (with surface area |S d−1 | = Γ(d/2)
and ν = d/2 − 1) yields Kluyver’s radial
inversion formula [8, 12]:

1
(2π)d

Pd (a) =

Z
Rd

n
Y

1d
B1 (ξ)

jν (ak ∥ξ∥2 ) dξ =

Z ∞
0

k=1

n
tν Jν+1 (t) Y
jν (ak t) dt,
2ν Γ(ν + 1) k=1

where absolute convergence holds whenever n ≥ 3 and a1 < 1 because |Jν+1 (t)| = O(t−1/2 ) and
|jν (ak t)| = O(t−(d−1)/2 ) as t → ∞, giving an integrand decaying as O(td/2−3/2−3(d−1)/2 ) = O(t−d ).
Q
2 2
Part (b). By Hadamard’s infinite product [12, §15.41], jν (x) = ∞
m=1 (1 − x /jν,m ) where
0 < r1 = jν,1 < jν,2 < . . . are the positive zeros of Jν . Taking − log for x ∈ [0, r1 ) and expanding
P
r
− log(1 − u) = ∞
r=1 u /r yields
− log jν (x) =

∞
X
σ2r (ν)

r

r=1

σ2r (ν) :=

x2r ,

∞
X

1

> 0,

j 2r
m=1 ν,m

(18)

whose first three Rayleigh sums [12, §15.51] are
1
1
1
1
=
,
σ4 (ν) =
= 2
,
2
4(ν + 1)
2d
16(ν + 1) (ν + 2)
2d (d + 2)
1
1
σ6 (ν) =
= 3
.
3
32(ν + 1) (ν + 2)(ν + 3)
d (d + 2)(d + 4)
σ2 (ν) =

1
1
1
Dividing by r = 1, 2, 3 yields c2,d = 2d
, c4,d = 4d2 (d+2)
, and c6,d = 3d3 (d+2)(d+4)
, proving (12). (These
2

4

6

x
x
coefficients also follow directly by matching powers in − log 1 − x2d + 8d(d+2)
− 48d(d+2)(d+4)
+ ... ;
both rational identities are verified in Lean 4.)
P
σ2r (ν) 2r−6
Since every coefficient σ2r (ν)/r in (18) is strictly positive, R8,d (x)/x6 = ∞
is
r=4
r x
nonnegative and strictly increasing on [0, r1 ) (and analogously for R6,d (x)/x4 ). Therefore, for any
a ∈ S n−1 with ak ≤ a0 and any t ∈ [0, r1 /a0 ),

0 ≤

n
X

R8,d (ak t) =

k=1

n
X

R8,d (ak t)
a6k
a6k
k=1

≤

n
X
k=1

2

!

a6k


R8,d (a0 t)
M6
= 6 R8,d (a0 t).
6
a0
a0

t
Exponentiating − nk=1 log jν (ak t) = 2d
+ c4,d M4 t4 + c6,d M6 t6 + nk=1 R8,d (ak t) yields (13). Finally,
P 2
P
3
Cauchy–Schwarz on (ak , ak ) with ak = 1 yields M42 ≤ M6 , and M6 = a2k a4k ≤ a20 M4 ≤ a40 .

P

P

8


√
Proof of Theorem 1.2(c). Let y(t) := t Jµ (t) for t > 0. Substituting Jµ (t) = t−1/2 y(t) into Bessel’s
equation t2 Jµ′′ + tJµ′ + (t2 − µ2 )Jµ = 0 yields the Liouville normal form
y ′′ (t) + φ(t) y(t) = 0,

φ(t) := 1 −

µ2 − 1/4
.
t2
2

When µ > 1/2 and t > µ2 − 1/4, we have φ(t) > 0 and φ′ (t) = 2(µ t−1/4)
> 0. Differentiating
3
Eµ (t) := y(t)2 + y ′ (t)2 /φ(t) [11, 10] and substituting y ′′ = −φy gives
p

Eµ′ (t) = 2yy ′ +

2y ′ y ′′
φ′ (t) ′ 2
φ′ (t) ′ 2
y
(t)
=
−
y (t) ≤ 0.
−
φ(t)
φ(t)2
φ(t)2

Hence tJµ (t)2 = y(t)2 ≤ Eµ (t) ≤ Eµ (t∗ ) for all t ≥ t∗ , so |Jµ (t)| ≤

3.2

q

Eµ (t∗ )/t.

Uniform-in-n Mid-Frequency and High-Frequency Simplex Envelopes

Fix d ∈ {6, . . . , 24}, ν = d/2 − 1, a0 ∈ {160/281, 104/185} (note 1/a20 > 3 in both cases), and set
the Sonine–Pólya activation point
tson := ⌊d/2⌋ + 3 >
By Theorem 1.2(c), setting CJν :=

q
q
d
= ν + 1 > (ν + 1)2 − 14 > ν 2 − 41 .
2

Eν (tson ) and CJν+1 :=

p

d−3

Eν+1 (tson ), we have for all t ≥ tson :

p

d−1

|jν (t)| ≤ Bd (t) := Cjν t− 2 ,

|Kd (t)| ≤ CKd t 2 ,

(19)

CJ

ν+1
where CKd := 2ν Γ(ν+1)
and Cjν := 2ν Γ(ν +1)CJν . The following proposition gives completely explicit,
Q
uniform-in-n bounds on Φa (t) := nk=1 jν (ak t) over both [T0 , Tref ] and [Tref , ∞).

Proposition
3.1 (Uniform-in-n Mid-Frequency and High-Frequency Envelopes). Let d ≥ 6, a0 ∈
√
(0, 1/ 3), and r1 = jν,1 .
(a) Mid-frequency simplex envelope: For any t > 0, define
1
log |jν (x)|
Λd (t) := max − , sup
2d x∈[r1 , a0 t]
x2

!

(20)

(with the convention sup∅ = −∞ and log 0 = −∞). Then for every n ≥ 1 and every a ∈ S n−1
with maxk ak ≤ a0 ,
Φa (t) =

n
Y

jν (ak t) ≤ exp Λd (t) t2


=: Emid (t).

(21)

k=1

(b) High-frequency tail envelope: Suppose Tref > tson satisfies a0 Tref ≥ tson , Bd (a0 Tref ) < 1, and
αd∗

− log Bd (a0 Tref )
:= min −Λd (Tref ),
(a0 Tref )2


> 0.

(22)

Then for every n ≥ 1, every a ∈ S n−1 with maxk ak ≤ a0 , and every t ≥ Tref ,


2

Φa (t) ≤ max exp −αd∗ t2 , Bd (a0 t)1/a0


≤ exp −αd∗ t2 + Bd (a0 t)3 .

(23)


d−3
1
∗
Moreover, if βα := 1 − 4αT
2 > 0 holds for both α = 2d and α = αd , then for any nonnegative
ref

2

t
m4 , m6 ≥ 0, setting Ψ(t) := exp(− 2d
− c4,d m4 t4 − c6,d m6 t6 ),
(d−1)/2

2

(d−1)/2

∗

2

CKd Tref
e−Tref /(2d) CKd Tref
e−αd Tref
|Kd (t)| |Φa (t)| + Ψ(t) dt ≤
+
2 /d) β
2 β ∗
(Tref
2αd∗ Tref
Tref
αd
1/(2d)

Z ∞


(d−1)/2

+

CKd Tref
9

Bd (a0 Tref )3
.
d−1

(24)


Proof. Part (a). Fix t > 0 and any index k ∈ {1, . . . , n}. If ak t ∈ (0, r1 ), Theorem 1.2(b)
a2 t2

1 2 2
k
gives 0 < jν (ak t) ≤ exp(− 2d
), so log |jν (ak t)| ≤ − 2d
ak t ≤ Λd (t)a2k t2 . If ak t ∈ [r1 , a0 t], then
2
2
by definition (20) we also have log |jν (ak t)| ≤ Λd (t)ak t . Summing over k = 1, . . . , n and using
Pn
Pn
2
2
k=1 ak = 1 yields
k=1 log |jν (ak t)| ≤ Λd (t)t , proving (21).
Part (b). Fix t ≥ Tref . For x ∈ (0, a0 Tref ], Part (a) gives − logx|j2ν (x)| ≥ −Λd (Tref ) ≥ αd∗ .
For x ∈ [a0 Tref , a0 t], since x ≥ tson , (19) gives − log |jν (x)| ≥ − log Bd (x) = d−1
2 log x − log Cjν .
− log Bd (x)
Differentiating ψ(x) :=
yields
x2
d−1
2 − 2 − log Bd (x)
x3


′

ψ (x) =

,

whose numerator is strictly decreasing in x. Thus ψ has no interior local minimum on [a0 Tref , a0 t],
so its minimum on [a0 Tref , a0 t] is attained at one of the two endpoints:
− log |jν (x)|
− log Bd (a0 Tref ) − log Bd (a0 t)
inf
≥ min −Λd (Tref ),
,
2
x
(a0 Tref )2
(a0 t)2
x∈(0, a0 t]


− log Bd (a0 t)
.
= min αd∗ ,
(a0 t)2


Multiplying by t2 =


Pn
2 2
∗ 2 1
k=1 ak t gives
k=1 (− log |jν (ak t)|) ≥ min αd t , a2 (− log Bd (a0 t)) . Expo0
nentiating and using 1/a20 > 3 together with Bd (a0 t) ≤ Bd (a0 Tref ) < 1 yields (23).
2
Finally, to prove (24), note Ψ(t) ≤ e−t /(2d) and |Kd (t)| ≤ CKd t(d−3)/2 on [Tref , ∞). For any
d−3
α > 0 with βα = 1 − 4αT
2 > 0, differentiating yields for all t ≥ Tref :
Pn

ref

d
t(d−5)/2 −αt2
−
e
dt
2αβα
Integrating over [Tref , ∞) gives

R∞

!

d−5
1 − 4αt
2
βα

(d−3)/2 −αt2

= t

e

2

!

(d−5)/2 −αT 2
ref
e

Tref

2

≥ t(d−3)/2 e−αt .

=

(d−1)/2 −αT 2
ref
e
2 β
2αTref
α

Tref

. Applying this
2αβα
∗
at α =
and α = αd gives the first two terms of (24). For the power term, since Bd (a0 t) =
Bd (a0 Tref )(Tref /t)(d−1)/2 ,
(d−3)/2 e−αt dt ≤
Tref t

1
2d

Z ∞
Tref

3.3

3(d−1)

CKd t(d−3)/2 Bd (a0 t)3 dt = CKd Bd (a0 Tref )3 Tref 2

Z ∞
Tref

(d−1)/2

t−d dt =

CKd Tref

Bd (a0 Tref )3
.
d−1

Explicit Cell-Wise Lower Bound and Exact-Q/Z Certification on [0, Tref ]

Fix d ∈ {6, . . . , 24}, grid spacing h = 1/hden , low-frequency cutoff T0 = nlow h < r1 /a0 , and
truncation Tref = ntot h ∈ Z with a0 Tref ≥ tson . Partition the feasible (M4 , M6 )-region
−2 2 2
4
0 ≤ M4 ≤ M4,max (a0 ) := ⌊a−2
0 ⌋a0 + (1 − ⌊a0 ⌋a0 ) ,

M42 ≤ M6 ≤ a20 M4
m− +m+ m− +m+

−
+
+
4
4
into disjoint rectangular cells C = [m−
, 62 6)
4 , m4 ]×[m6 , m6 ] with cell center (m4 , m6 ) := (
2
4
(for d ≤ 11, we set c6,d 7→ 0 and use a 1D partition in M4 with remainder R6,d (a0 t)/a0 in place
t2
of R8,d (a0 t)/a60 ). Let Ψ(t) := Ψd,m4 ,m6 (t) = exp(−E(t)) with E(t) := 2d
+ c4,d m4 t4 + c6,d m6 t6 ,
and write Ik := [tk , tk+1 ] = [kh, (k + 1)h] for 0 ≤ k < ntot , Kk,+ := max(0, supIk Kd ), and
Kk,− := max(0, supIk (−Kd )).

Proposition 3.2 (Uniform Cell-Wise Lower Bound on Pd (a)). For every a ∈ S n−1 with a1 ≤ a0
−
−
−
+
+
+
+
and (M4 (a), M6 (a)) ∈ C = [m−
4 , m4 ] × [m6 , m6 ], let ∆4 := c4,d (m4 − m4 ), ∆4 := c4,d (m4 − m4 ),

2
3
−
−
+
x
x
∆+
for x ≥ 0.
6 := c6,d (m6 − m6 ), and ∆6 := c6,d (m6 − m6 ), and set ϕ(x) := min 1, x − 2 + 6
Then
Pd (a) ≥ Imid (C) − Equad (C) − Llow (C) − Lmid (C) − Ttail ,
(25)
10


where Ttail is the right-hand side of (24) and:
Imid (C) := h
Equad (C) :=

ntot
−1
X

k=0
−1
3 ntot
X

h
24

Llow (C) := h
Lmid (C) := h


Kd tk + h2 Ψ tk + h2 ,

k=0
nlow
X−1

(26)


Ψ(tk ) sup |Kd′′ | + 2E ′ (tk+1 ) sup |Kd′ | + E ′ (tk+1 )2 + E ′′ (tk+1 ) sup |Kd | , (27)


Ik

Ik

Ik


Kk,+ Ψ(tk ) ϕ(δk+ ) + Kk,− Ψd,m− ,m− (tk ) ϕ(δk− ) ,

k=0
ntot
−1 
X

(28)

6

4


emid,k + Kk,− max 0, E
emid,k − Ψ(tk+1 ) ,
Kk,+ Ψ(tk ) + E


(29)

k=nlow
m+

emid,k := exp Λd (tk+1 ) t2 , δ + := ∆+ t4 + ∆+ t6 + 66 R8,d (a0 tk+1 ), and δ − := ∆− t4 +
with E
4 k+1
6 k+1
4 k+1
k
k
k
a


0

6
∆−
6 tk+1 .

Proof. Splitting (11) into [0, T0 ], [T0 , Tref ], and [Tref , ∞) gives
Pd (a) =

Z Tref
0

Kd Ψ dt +

Z T0
0

Kd (Φa − Ψ) dt +

Z Tref

Kd (Φa − Ψ) dt +

T0

Z ∞
Tref

Kd (Φa − Ψ) dt.

The tail integral is bounded in absolute value by Ttail via Proposition 3.1(b). On [0, Tref ], the
3
midpoint rule remainder on each Ik is at most h24 supIk |(Kd Ψ)′′ |; since Ψ′ = −E ′ Ψ, Ψ′′ = (E ′2 −E ′′ )Ψ
(hence
|Ψ′′ | ≤ (E ′2 + E ′′ )Ψ), and E ′ , E ′′ are increasing while Ψ is decreasing, Leibniz’s rule gives
R Tref
Kd Ψ dt − Imid (C) ≤ Equad (C).
0
−
+
+
For t ∈ Ik ⊂ [0, T0 ], Theorem 1.2(b) together with m−
4 ≤ M4 ≤ m4 and m6 ≤ M6 ≤ m6 gives
Ψ(t) ≥ Ψd,m− ,m− (t) exp(−δk− ).

Ψ(t) exp(−δk+ ) ≤ Φa (t) ≤ Ψd,m− ,m− (t),
4

6

4

2

6

3

Since alternating Taylor expansion yields e−x ≥ 1 − x + x2 − x6 for all x ≥ 0, we have 1 − e−x ≤ ϕ(x),
so Ψ(t)−Φa (t) ≤ Ψ(tk )ϕ(δk+ ) and Φa (t)−Ψ(t) ≤ Ψd,m− ,m− (tk )ϕ(δk− ) uniformly for t ∈ Ik . Separating
4

6

Kd = Kd,+ − Kd,− yields 0T0 Kd (Φa − Ψ) dt ≥ −Llow (C).
Finally, for t ∈ Ik = [tk , tk+1 ] ⊂ [T0 , Tref ], because Λd is non-decreasing in t and strictly
negative (Λd (t) ≤ Λd (tk+1 ) < 0) while t2 ≥ t2k , we have Λd (t) t2 ≤ Λd (tk+1 ) t2 ≤ Λd (tk+1 ) t2k . Hence
Proposition 3.1(a) yields the valid per-interval uniform bound
R

|Φa (t)| ≤ exp Λd (t) t2


≤ exp Λd (tk+1 ) t2k


emid,k
= E

for all t ∈ Ik ,

which is the exact bound computed by src/verify_small_regime_exact_q.py (updating the
running upper bound rate_hi over [r1 , a0 tk+1 ] before multiplying by t2k ). Consequently, Ψ(t) −
R
emid,k and Φa (t) − Ψ(t) ≤ max(0, E
emid,k − Ψ(tk+1 )) on Ik , yielding Tref Kd (Φa −
Φa (t) ≤ Ψ(tk ) + E
T0
Ψ) dt ≥ −Lmid (C).
In src/verify_small_regime_exact_q.py (AST-audited at 0 float literals, 0 float calls, 0 forbidden imports), every quantity in Propositions 3.1 and 3.2 is evaluated in exact scaled integer arithmetic (SCALE = 1018 ): Λd (t) is upper-bounded on [r1 , tson + 2] via subinterval Taylor bounds using
|jν′ (x)| = xd |jν+1 (x)| ≤ xd and on [tson +2, a0 Tref ] via (19); Kd , Kd′ , Kd′′ are enclosed from the exact alterν

ν−1

Jν (t)
ν (t)−tJν+1 (t))
nating Bessel power series (using the recurrence Kd′ (t) = 2νt Γ(ν+1)
and Kd′′ (t) = t (2νJ
);
2ν Γ(ν+1)
and (25) is certified strictly above 1/2 on every cell across all nineteen dimensions d = 6, . . . , 24
(Table 1). Together with Section 2, this completes the unconditional proof of Theorem 1.3.

11


Table 1: Complete exact-Q certification parameters and bounds for all nineteen dimensions d =
6, . . . , 24. Columns N− , N+ report the adaptive large-regime subinterval counts on [v− , −1/50] and
[1/50, v+ ]. Small-regime columns list grid denominator hden , exact cutoffs T0 , Tref , cell count, tail
bound Ttail , and worst certified cell lower bound LBsmall (d) > 1/2 across all (M4 , M6 ) cells.
d

a0

b2

b3

b4

N−

N+ hden

6 160/281 471/2000 197/400 529/2000 226 563
7 160/281
7/25
309/500 781/2000 239 626
8 104/185 583/2000 1441/2000 953/2000 249 905
9 104/185 629/2000 104/125 1191/2000 259 773
10 104/185 667/2000 471/500 1439/2000 269 671
11 104/185 177/500 2107/2000 857/1000 310 670
12 104/185 371/1000 2327/2000 1993/2000 331 665
13 104/185 771/2000 1273/1000 569/500 350 670
14 104/185 397/1000 691/500 2559/2000 366 675
15 104/185 407/1000 373/250
57/40
383 681
16 104/185 83/200 1603/1000 629/400 407 687
17 104/185 843/2000 857/500 3439/2000 439 697
18 104/185 213/500
73/40
1863/1000 469 716
19 104/185 429/1000 3871/2000 1003/500 500 723
20 104/185 54/125
256/125
539/250 525 729
21 104/185 217/500
54/25
2303/1000 583 809
22 104/185 109/250 909/400 4911/2000 619 832
23 104/185 877/2000 1193/500
209/80 732 959
24 104/185 441/1000 5001/2000 111/40 934 1147

0.8
0.7

0.4

= 16

= 24

d

d

0.5

= 8 (S 7 )

0.6

d

Large-weight threshold a0(d)

0.9

Linear tangent a0lin(d) → 1 [3G]
Quartic minorant a0Q4(d) (Thm. 1.1)
Certified Pythagorean a0(d) (d = 6 … 24)
Unconditionally closed d ∈ {6, … , 24}

101
Ambient dimension d (log scale)

32
33
34
35
36
37
38
39
40
40
41
42
42
43
44
44
45
45
46

Ttail LBsmall (d)

8 1.4×10−5
8 4.2×10−6
8 1.5×10−6
8 6.1×10−7
8 2.4×10−7
8 1.2×10−7
36 5.0×10−8
36 2.8×10−8
36 1.4×10−8
36 1.2×10−8
36 6.1×10−9
48 4.1×10−9
48 3.3×10−9
48 2.4×10−9
48 1.4×10−9
72 1.6×10−9
144 1.0×10−9
144 1.3×10−9
192 8.7×10−10

0.531011
0.525088
0.521652
0.516585
0.511748
0.507964
0.517014
0.515088
0.512658
0.510693
0.507699
0.507306
0.504416
0.504025
0.501573
0.502723
0.503269
0.502213
0.501488

(b) Normalized Minorant Pd(v) ≤ Hd(v) (d = 8, 24)

(a) Linear Barrier Breakdown vs. Quartic Minorant Collapse
Normalized shift (Fd(v; λ0) − 1/2)/cd

1.0

T0 Tref Cells

24 215/24
24 241/24
24 271/24
24
99/8
24 161/12
24
29/2
36
140/9
36 299/18
36 635/36
36
56/3
36
59/3
36 745/36
36 781/36
48 1091/48
48 1139/48
48 1187/48
64 823/32
64 855/32
80 2217/80

= 8 exact H8(v)
= 8 quartic P8(v) ≤ H8(v)
= 24 exact H24(v)
d = 24 quartic P24(v) ≤ H24(v)

0.6

d

0.4

d

d

0.2
0.0

−0.2
−0.4
−0.6
−0.8
−0.5

102

0.0
0.5
1.0
1.5
Rescaled variable v = (R 2 − μ)/(2a1√ μ )

2.0

Figure 1: (a) Collapse of the large-weight threshold from the linear-tangent barrier alin
0 (d) → 1 to the
Q4
quartic minorant threshold a0 (d) and certified Pythagorean thresholds a0 (d) ∈ {160/281, 104/185}
across d = 6, . . . , 24. (b) Normalized conditional shift Hd (v) = (Fd (v; λ0 ) − 1/2)/cd versus the
rational quartic minorant Pd (v) = (Q4 (v) − 1/2)/cd = −v + b2 v 2 + b3 v 3 − b4 v 4 for d = 8 and d = 24.

12


4

Proof of Theorem 1.5 and Proposition 1.6

Proof of Theorem 1.5.
Part (a) (Exact Laplace asymptotic of L1 (d)). Write Kd (t) = tν Jν+1 (t)/(2ν Γ(ν + 1)) with
t2
ν = d/2 − 1, and set ψd (t) := ν log t − 2d
. The unique global maximum of ψd on (0, ∞) is
√
d
−1
′′
√
t∗ := dν = 2 (1 + O(d )), where ψd (t∗ ) = −2/d. Split [0, ∞) at t1 := 54 (ν + 1) = 58 d and t2 := 2d:
1. Transition and Airy region [0, t1 ]: Using the elementary universal bound |Jν+1 (t)| ≤ 1 (valid
for all ν ≥ −1/2 and t ≥ 0, [12, §2.2]) and the fact that ψd is strictly increasing on (0, t∗ ) with
5
< 1, we have for all t ∈ [0, t1 ]:
t1 /t∗ → 4√
2
5
1 25
ψd (t) − ψd (t∗ ) ≤ ψd (t1 ) − ψd (t∗ ) = ν log √ + −
4 2 2 64


+ O(1) ≤ −0.014 d + O(1),

7
5
since log 4√
+ 64
= −0.1235 · · · + 0.1093 · · · < −0.014. Integrating over [0, t1 ] of length O(d)
2

shows that the entire contribution of [0, t1 ] is O(d e−0.014d ) times the saddle prefactor, hence
exponentially negligible compared to the main term.

2. Outer tail [t2 , ∞): Similarly, on [2d, ∞) we have |Jν+1 (t)| ≤ 1, ψd′ (t) = νt − dt ≤ 41 − 2 = − 74 ,
and using d = 2ν + 2,
 q

ν
7 3
= −
− log 2 ν + O(1) ≤ −1.23 d + O(1),
2
2 2


ψd (2d) − ψd (t∗ ) = ν log 2 d/ν − 2d +
since 72 − 32 log 2 ≈ 2.4603. Hence

R∞


2

|Kd (t)|e−t /(2d) dt is exponentially negligible as well.

t2

3. Oscillatory saddle region [t1 , t2 ]: Because t/(ν + 1) ∈ [ 54 , 4] is bounded uniformly away from 1,
Debye’s asymptotic expansion [12, §8.4] gives uniformly on [t1 , t2 ]:
−3/2

Jν+1 (t) = Ad (t) cos ω(t) + O(d


where the phase satisfies ω ′ (t) =
Wd (t) :=

2
tν e−t /(2d)
2ν Γ(ν+1)

),

Ad (t) :=

r

−1/4
2 2
,
t − (ν + 1)2
π

1 − (ν + 1)2 /t2 ∈ [ 35 , 1] and |ω ′′ (t)| = O(d−1 ). Setting

p

Ad (t), we expand | cos ω| in its uniformly convergent Fourier series
| cos ω| =

∞
2
4 X
(−1)m−1
+
cos(2mω).
π π m=1 4m2 − 1

1 d
For each harmonic m ≥ 1, integrating by parts once using cos(2mω) = 2mω
′ dt sin(2mω) gives

Wd (t1 ) + Wd (t2 )
1
Wd (t) cos(2mω(t)) dt ≤
+
3
2m
2m · 5
t1

Z t2

Z t2
t1

d Wd (t)
dt ω ′ (t)


dt.

√
SinceR Wd is smooth and unimodal
around t∗ with width Θ( d)
and |(1/ω ′ )′ |√= O(d−1 ), we

R
t2
t
have t1 |(Wd /ω ′ )′ | dt = O Wd (t∗ ) , whereas the leading integral t12 Wd (t) dt = πd Wd (t∗ )(1+
√
O(d−1 )) is larger by a factor Θ( d). Even Rbetter, integrating by parts a second time (since
Wd (t1 ), Wd (t2 ) are exponentially small and |(Wd /ω ′ )′′ | dt = O(d−1/2 Wd (t∗ ))) yields
Z t2
t1

Wd (t) cos(2mω(t)) dt = O


P∞

Wd (t∗ )
√
m2 d


= O


1
m2 d

Z t2
t1


Wd (t) dt .

1
2
Summing m=1 m2 (4m
2 −1) < ∞ proves that replacing | cos(ω(t))| by its mean π incurs a
relative error of O(d−1 ).

13


Finally, evaluating the Laplace saddle integral π2
√
2πν ν ν e−ν (1 + O(d−1 )) with d = 2(ν + 1) yields

R t2

t1 Wd (t) dt by Stirling’s formula Γ(ν + 1) =

2


(2ν(ν + 1))ν/2 e−ν/2
tν∗ e−t∗ /(2d)
√
=
1 + O(d−1 )
ν
ν
ν
−ν
2 Γ(ν + 1)
2 2πν ν e
r
√  ν/2
 

e
e
2 e d/4
−1 
= √
1 + O(d ) =
1 + O(d−1 ) .
πd 2
2πν 2
q

At t = t∗ , Ad (t∗ ) = π2 (ν + 1)−1/2 (1 + O(d−1 )) = √2πd (1 + O(d−1 )), and the Gaussian saddle width
q
√
√
is 2π/|ψd′′ (t∗ )| = πd. Multiplying π2 · πd · Wd (t∗ ) gives (15).
√ Part (b) (Exact extreme-weight slope and strict decay for all d ≥ 3). Let aε =
( 1 − 2ε2 , ε, ε) with 0 < ε < 1/2, and let C := ⟨u2 , u3 ⟩ ∈ [−1, 1], which has density gd (c) =
d−3
cd (1 − c2 ) 2 . Then R2 = ∥ε(u2 + u3 )∥22 = 2ε2 (1 + C) and µ = 2ε2 , so conditionally on C ∈ (−1, 1],
P(∥a1 u1 + ε(u2 + u3 )∥2 ≤ 1 | C) = Φd

C
−ηε √
1+C


ηε := p

,

ε
.
2(1 − 2ε2 )

d−3

Split [−1, 1] at cε := −1 + 2ηε2R. On [−1, cε ], gd (c) = Od ((1 + c) 2 ), so P(C ≤ cε ) = Od (εd−1 ) =
cε
c
c
Od (ε2 ) (d ≥ 3), and likewise −1
,
|ηε √1+c
|gd (c) dc = Od (εd−1 ). On [cε , 1], set tε (c) := −ηε √1+c
√
1
′
′′
so |tε (c)| ≤ 1/ 2. Because Φd (0) = 2 , Φd (0) = cd , and Φd (0) = 0, Taylor’s theorem gives
√
|Φd (t) − 12 − cd t| ≤ Md |t|3 on |t| ≤ 1/ 2, and
Z 1
cε

|tε (c)| gd (c) dc = Od ε
3

3

Z 1

u

d−6
2


2


O(ε )

!

=

du

ηε2

O(ε3 log(1/ε))



O (ε3 )
d

d = 3,
d = 4,
d ≥ 5.

Since ηε = √ε2 + O(ε3 ), we obtain Pd (aε ) = 12 + cd √ε2 E √−C
+ Od (ε2 ). Substituting 1 + c = 2u
1+C


d−1
with α := d−2
2 and β := 2 yields

c
−C
√d E √
= c2d 2d−3
1+C
2


Z 1
0

(1 − 2u) uα−1 (1 − u)β−1 du

2α
c2 2d−3
d−2 d−1
B(α, β) = d
B
,
.
α+β
2d − 3
2
2
√
d−3 B( d−2 , d−1 ) =
Legendre’s duplication formula Γ(z)Γ(z + 12 ) = π 21−2z Γ(2z) at z = d−2
2 gives 2
2
2
√ Γ(d−2)
π Γ(d−3/2) , establishing (17); Stirling’s formula yields coeff(d) ∼ 4√1πd .
To prove coeff(d+1) < coeff(d) strictly for every d ≥ 3, first observe from (17) and Γ(z+1) = zΓ(z)
that
coeff(d + 1)
2d − 3 c2d+1 d − 2
2(d − 2) c2d+1
=
· 2 ·
=
· 2 .
coeff(d)
2d − 1 cd d − 3/2
2d − 1
cd


= c2d 2d−3 1 −


2

Γ(x+1/2)
Now let h(x) := (x−1/4)Γ(x)
2 for x > 1/4. Because
1
x3 + 34 x2 − 16
h(x + 1)
(x + 1/2)2 (x − 1/4)
=
=
< 1,
h(x)
x2 (x + 3/4)
x3 + 34 x2

h(x + k) is strictly decreasing in k ∈ N and converges to 1 as k → ∞ by Stirling’s formula, hence
2
h(x) > 1 for all x > 1/4. That is, Γ(x+1/2)
> x − 14 for all x > 1/4, and replacing x by x + 12 in
Γ(x)2
2

2

2

x
x
Γ(x + 1) = xΓ(x) yields the matching upper bound Γ(x+1/2)
= Γ(x+1)2 /Γ(x+1/2)
2 < x+1/4 . Applying
Γ(x)2

14


2d−3
d
2
the lower bound at x = d−1
2 gives cd > 4π , and applying the upper bound at x = 2 gives
2
d
c2d+1 < π(2d+1)
. Therefore, for every d ≥ 3,

coeff(d + 1)
2(d − 2)
4d2
8d3 − 16d2
<
·
=
< 1,
coeff(d)
2d − 1 (2d + 1)(2d − 3)
8d3 − 12d2 − 2d + 3
since (8d3 − 12d2 − 2d + 3) − (8d3 − 16d2 ) = 4d2 − 2d + 3 > 0 for all d ∈ R.
Proof of Proposition 1.6. Applying Theorem 1.1(a) to all m = n weights cj = aj with µ =

2
j=1 aj =
2
3 (a )
1 gives E[X] = 0, σa2 = d4 e2 (a2 ), and E[X 3 ] = d482 e3 (a2 ) ≥ 0, whence κ3 (Za ) = (4/d)3/2 e e(a
2 )3/2 =
2
2
)
√6 e3 (a
≥ 0.
d e2 (a2 )3/2

Pn

48/d2

(a) Certified Small-Regime Lower Bounds (d = 6 … 24)

(b) Exponential (e/2)d/4 Blowup of the Kluyver Kernel

Hadamard absorption (d = 6 … 11)
(M4, M6) Hadamard absorption (d = 12 … 24)
Tomaszewski threshold 1/2

∞

M4

0.530
d

= 8: ≥ 0.5217

norm (log scale)

0.525

101

Kluyver L 1 norm ∫0 |Kd(t)|e−t2/(2d) dt
Exact Laplace law 4π√3/22 d −1/2(e/2)d/4

0.520
0.515
0.510

L1

Certified exact-ℚ lower bound on ℙd(a)

0.535

0.505

d

100

= 24: ≥ 0.5015

0.500
7.5

10.0

12.5

15.0 17.5
Dimension d

20.0

22.5

10

20

30
40
Dimension d

50

60

Figure 2: (a) Certified exact-Q small-regime lower bounds LBsmall (d) > 1/2 across all nineteen
dimensions d = 6, . . . , 24 via M4 (d ≤ 11) and (M4 , M6 ) (d ≥ 12) Hadamard cumulant absorption. (b)
Exponential growth of√the unabsorbed Kluyver L1 norm L1 (d) compared against the parameter-free
Laplace asymptotic π43/22 d−1/2 (e/2)d/4 of Theorem 1.5(a).

5

Formal Verification in Lean 4.36.0 and Honest Formalization
Boundary

The algebraic kernel of Theorems 1.1, 1.2, and 1.5(b) is checked in the zero-import Lean 4.36.0
file lean/SphericalTomaszewskiAll24.lean (compiled under lean -DwarningAsError=true with
17/17 theorems, 0 sorry, and 0 Classical.choice). Table 2 enumerates all seventeen theorems
and their exact #print axioms footprints.
Honest Formalization Boundary. We delineate explicitly what is verified at each layer of the
proof:
1. Inside Lean 4.36.0 (kernel-checked): Only the discrete algebraic core listed in Table 2—integerlist Newton–Maclaurin and Cauchy–Schwarz inequalities, cleared-denominator fourth-moment
domination, v-monotonicity inequalities, Hadamard rational coefficient identities, Pythagorean
threshold identities, and all nineteen strict quartic balance and curvature inequalities for
d = 6, . . . , 24. None of the real-analytic steps (Kluyver inversion, conditioning, interval
certificates, or Bessel envelopes) are formalized in Lean 4.

15


Table 2: All 17 constructive theorems in lean/SphericalTomaszewskiAll24.lean verified by
Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 Classical.choice).
Theorem identifier

Mathematical content

Axioms (#print axioms)

P 2

thm1_elemSym2_identity
thm1_newton_e2_bound
thm1_elemSym2_nonneg
thm1_elemSym3_nonneg
thm1_newton_e3_bound
thm1_newton_e4_bound
thm1_newton_12_e4_bound
thm1_fourth_moment_finite_n_negative
thm1_fourth_moment_universal_bound
thm2_v_monotonicity_pos
thm2_v_monotonicity_neg
thm3_hadamard_c4_identity

e21 =
xi + 2e2 (all List Int)
2e2 ≤ e21 (all List Int)
xi ≥ 0 =⇒ e2 ≥ 0
xi ≥ 0 =⇒ e3 ≥ 0
xi ≥ 0 =⇒ 3e3 ≤ e1 e2
xi ≥ 0 =⇒ 4e4 ≤ e1 e3
xi ≥ 0 =⇒ 12e4 ≤ e21 e2
48d − 48(d + 2) = −96 < 0
Cleared-denominator eq. (7) universal bound
λ1 ≤ λ0 , v ≥ 0 =⇒ t(v; λ1 ) ≥ t(v; λ0 )
λ1 ≤ λ0 , −λ1 < v ≤ 0 =⇒ t(v; λ1 ) ≥ t(v; λ0 )
1
Exact − log jν (x) x4 -cumulant c4,d = 4d2 (d+2)

propext, Quot.sound
propext, Quot.sound
propext
propext
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound

thm3_hadamard_c6_identity
thm3_moment_M4_sq_le_M2_M6
thm4_pythagorean_thresholds
thm4_all19_quartic_balances_d6_to_d24
thm4_extreme_slope_odd_d_identities

1
Exact − log jν (x) x6 -cumulant c6,d = 3d3 (d+2)(d+4)
Cauchy–Schwarz M42 ≤ M2 M6 (all List Int)
1602 + 2312 = 2812 , 1042 + 1532 = 1852
Eq. (9) and 1/(2λ0 ) > b2 for all d = 6, . . . , 24
Exact coeff(d) for d ∈ {3, 5, 7, 9} and strict decay

propext, Quot.sound
propext, Quot.sound
none (zero axioms)
none (zero axioms)
none (zero axioms)

2. Inside AST-audited zero-float exact-Q/Z Python verifiers (bundled with the deposit): All
nineteen large-regime pointwise quartic minorant certificates Q4 (v) ≤ Fd (v; λ0 ) (src/verify_
large_regime_exact_q.py, 0 float literals, 0 float calls; SHA-256 prefix 40aa14130eb2) and
all nineteen small-regime (M4 , M6 ) Hadamard–Kluyver–Sonine–Pólya lower-bound certificates
via (25) (src/verify_small_regime_exact_q.py, 0 float literals, 0 float calls; SHA-256
prefix a647cb4c4398), independently cross-checked by the test suite tests/test_spherical_
tomaszewski_all24.py (6/6 tests passing).
3. Classical real analysis proved in the text (Sections 2–4): Conditioning on S d−1 , isotropic
spherical expectations (Lemma 2.1), Kluyver’s radial inversion, Hadamard’s infinite product
for Jν , the Sonine–Pólya energy differentiation, Propositions 3.1–3.2, and Theorem 1.5.

6

Open Frontier: Closing All Dimensions d ≥ 25

Theorem 1.3 resolves the spherical Tomaszewski problem unconditionally across d = 6, . . . , 24, while
Theorem 1.5(a) quantifies the exponential (e/2)d/4 growth of the d-dimensional Kluyver L1 norm as
d → ∞. Three concrete avenues stand out for closing all dimensions d ≥ 25 simultaneously:
1. 1D Scalar Hubbard–Stratonovich / Gil-Pelaez inversion: Linearizing ∥S∥22 = dj=1 Sj2 via an
auxiliary isotropic Gaussian vector G ∼ N (0, Id ) gives the 1D characteristic function
P

h

ψa (ξ) := E e

iξ∥S∥22

i

= ERg ∼χd

" n
Y

jν

p

−2iξ ak Rg


#

,

k=1

whose 1D Gil-Pelaez inversion formula Pd (a) = 12 − π1
dimensional Bessel kernel Kd (t) altogether.

R∞
0

Im e−iξ ψa (ξ) dξ
ξ avoids the d

2. Quantitative 1D Edgeworth / Stein bound on Za = (∥S∥22 − 1)/σa : Turning Proposition 1.6
and its formal zero-annihilation of even cumulants at z = 0 into an explicit finite-d, uniformin-a Berry–Esseen-with-skewness bound would close all d ≥ d0 for small a1 without radial
oscillation.
3. Dimensional Monotonicity (Conjecture 1.8): Proving Pd (a) ≥ Pd+1 (a) (or Pd (a) ≥ Pd+2 (a))
for all d ≥ 3—perhaps via a direct spherical projection or bisubharmonic coupling in the spirit
of Baernstein–Culverhouse [1] and König–Kwapień [9]—would resolve every dimension d ≥ 3
in a single stroke.
16


A

Complete SHA-256 Artifact Manifest and Exact Enclosure Specification

To make every computational step of Theorem 1.3 auditable directly against the bundled verification
bundle, we record the complete 64-hex SHA-256 digests of all scripts, certificates, and formal
proof files (Table 3), together with the exact cell partitions and directed-rounding enclosure rules
implemented in src/verify_small_regime_exact_q.py.
Table 3: Complete SHA-256 digests of all code, Lean 4, parameter, certificate, and test artifacts
accompanying this deposit.
Artifact path

SHA-256 (64 hex)

lean/SphericalTomaszewskiAll24.lean
q4_rational_params.json
src/verify_large_regime_exact_q.py
src/verify_small_regime_exact_q.py
data/large_regime_certs.json
data/small_regime_certs.json
tests/test_spherical_tomaszewski_all24.py

24a22f84b6e89ac0b349a332ecc77e0864d6e1618683a72bdfce4822b8dec8a4
eff07960e1ca7f14bed68eda60bda011c1473ad143f286ced142dec66ea7716e
eb49496b58300dd983a9c87b6f0bb6052028ea13b85d784e2bf64686c6373e56
022fc1e2fdce86690ba12899352b153585e20bd933486e33f550e3c70da463ef
40aa14130eb27c0041f3ae2e4d3dd3892e54005c6a8c113b720211ad56bb8357
a647cb4c439861d6d73c23fe883bc1bd1437967acb7746bccc00c3dfd1021dde
4d3f6afae0cd74355208fc4c2e41be3929fc8b16b5431c7a7685c10497f5bb45

−2 2 2
4
1. Explicit (M4 , M6 ) cell partitions: With M4,max (a0 ) = ⌊a−2
0 ⌋a0 + (1 − ⌊a0 ⌋a0 ) , the interval
+
[0, M4,max ] is partitioned uniformly into N4 bands [m−
4 , m4 ], and for each band when d ≥ 12
− 2 2 +
+
the feasible M6 -range [(m4 ) , a0 m4 ] is partitioned uniformly into N6 subintervals [m−
6 , m6 ]:
(N4 , N6 ) = (8, 1) for 6 ≤ d ≤ 11; (12, 3) for 12 ≤ d ≤ 16; (16, 3) for 17 ≤ d ≤ 20; (24, 3)
for d = 21; (36, 4) for d ∈ {22, 23}; and (48, 4) for d = 24. Since (M4 (a), M6 (a)) satisfies
0 ≤ M4 ≤ M4,max and M42 ≤ M6 ≤ a20 M4 , the union of cells covers every feasible (M4 , M6 )
pair.

2. Exact alternating Bessel-series enclosures: Every rational evaluation of jν (x) via the alternating
series (3) (and of Kd , Kd′ , Kd′′ via jν+1 and jν ) sums exact Fraction terms until x2 /(4m(ν +
m)) < 1/2 and the next term magnitude is below 10−22 ; by Leibniz’s alternating-series theorem,
the true value is strictly bracketed between consecutive partial sums and rounded outward
onto the integer grid SCALE = 1018 .
3. Per-subinterval enclosure of Λd (tk+1 ): On each mid-frequency step Ik = [tk , tk+1 ], the verifier
covers [xL , xH ] := [max(r1 , a0 tk ), a0 tk+1 ] as follows: if xL ≥ tson +2, (19) yields |jν (x)| ≤ Bd (xL )
directly; otherwise [xL , xH ] is bisected into two subintervals [mL , mH ] with midpoint mm and
x
x
′
half-width δm = (mH − mL )/2, where |jν′ (x)| = xd |jν+1 (x)|, |jν+1
(x)| = d+2
|jν+2 (x)| ≤ d+2
,
and the mean-value theorem give the exact upper bound
sup

|jν (x)| ≤ |jν (mm )| +

x∈[mL ,mH ]

δm mH
δm mH
|jν+1 (mm )| +
d
d+2


.

Converting this upper bound to an upper bound on log |jν (x)|/x2 ≤ log(ub)/m2H (since
1
log(ub) ≤ 0 and x ≤ mH ) and taking the running maximum over [r1 , a0 tk+1 ] with − 2d
emid,k =
certifies an exact upper bound on Λd (tk+1 ), which is then multiplied by t2k to form E
2
exp(Λd (tk+1 )tk ) in (29).

References
[1] Albert Baernstein and Robert C. Culverhouse. Majorization of sequences, sharp vector Khintchine inequalities, and bisubharmonic functions. Studia Mathematica, 152(3):231–248, 2002.
[2] Vidmantas Bentkus and Dainius Dzindzalieta. A tight Gaussian bound for weighted sums of
Rademacher random variables. Bernoulli, 21(2):1231–1237, 2015.
17


[3] Ravi B. Boppana and Ron Holzman. Tomaszewski’s problem on randomly signed sums: breaking
the 3/8 barrier. Electronic Journal of Combinatorics, 24(3):Paper 3.40, 11 pp., 2017.
[4] Lluís Eriksson. The spherical Tomaszewski theorem in dimensions 2, 3, 4, and 5. AIRR.SCIENCE
Preprint Registry, Record ARR-2026-3G35ZE5R679T3SF7, 2026.
[5] Richard K. Guy. Any answers anent these analytical enigmas? American Mathematical Monthly,
93(4):279–281, 1986. Poses Bogusław Tomaszewski’s problem on randomly signed sums.
[6] Ron Holzman and Daniel J. Kleitman. On the product of sign vectors and unit vectors.
Combinatorica, 12(3):303–316, 1992.
[7] Nathan Keller and Ohad Klein. Proof of Tomaszewski’s conjecture on randomly signed sums.
Annals of Mathematics, 196(3):1077–1125, 2022.
[8] Jan Cornelis Kluyver. A local probability problem. Nederlandse Akademie van Wetenschappen,
Proceedings, 8:341–350, 1906.
[9] Hermann König and Stanisław Kwapień. Best Khintchine type inequalities for sums of independent, rotationally invariant random vectors. Positivity, 5(2):115–152, 2001.
[10] Endre Makai. On a monotonic property of certain Sturm–Liouville functions. Acta Mathematica
Academiae Scientiarum Hungaricae, 3:165–172, 1952.
[11] Gábor Szegő. Orthogonal Polynomials, volume 23 of American Mathematical Society Colloquium
Publications. American Mathematical Society, Providence, RI, 4th edition, 1975.
[12] George Neville Watson. A Treatise on the Theory of Bessel Functions. Cambridge University
Press, Cambridge, 2nd edition, 1944.

18

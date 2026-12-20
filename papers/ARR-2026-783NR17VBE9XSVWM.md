# The 2^d-Granular Parseval Theorem, Sparse (d+1)-Node Lagrange-Farkas Duality, and Block-Sensitivity Bounds Below (1/2)d^2 for Degree-d Boolean Functions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-783NR17VBE9XSVWM/](https://airr.science/papers/ARR-2026-783NR17VBE9XSVWM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-783NR17VBE9XSVWM/ARR-2026-783NR17VBE9XSVWM-v1.pdf](https://airr.science/papers/ARR-2026-783NR17VBE9XSVWM/ARR-2026-783NR17VBE9XSVWM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-783NR17VBE9XSVWM` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computational Complexity, Combinatorics
- **Keywords:** Boolean functions, block sensitivity, polynomial degree, Walsh-Fourier analysis, Parseval identity, symmetrization, Lagrange-Farkas duality, Kushilevitz function, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026783nr17vbe9xsvwm.v1](https://n2t.net/ark:/77985/a1arr2026783nr17vbe9xsvwm.v1)

## How to Cite

> Lluis Eriksson (2026). The 2^d-Granular Parseval Theorem, Sparse (d+1)-Node Lagrange-Farkas Duality, and Block-Sensitivity Bounds Below (1/2)d^2 for Degree-d Boolean Functions. AIRR.SCIENCE, ARR-2026-783NR17VBE9XSVWM (v1). https://airr.science/papers/ARR-2026-783NR17VBE9XSVWM/

```bibtex
@article{arr_2026_783nr17vbe9xsvwm,
  author  = {Lluis Eriksson},
  title   = {{The 2^d-Granular Parseval Theorem, Sparse (d+1)-Node Lagrange-Farkas Duality, and Block-Sensitivity Bounds Below (1/2)d^2 for Degree-d Boolean Functions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-783NR17VBE9XSVWM (v1)},
  url     = {https://airr.science/papers/ARR-2026-783NR17VBE9XSVWM/},
}
```

## Abstract

Every Boolean function f: {0,1}^N -> {0,1} of real multilinear polynomial degree deg(f) <= d has a 2^d-granular Walsh-Fourier spectrum: 2^d f_hat(S) in Z for all S and f_hat(S) = 0 for |S| > d. Combining this classical granularity property with Parseval's identity yields an exact level-wise 2^d-Granular Parseval Inequality for the level-j Fourier sums F_j = sum_{|S|=j} f_hat(S) and their integer scalings S_j = 2^d F_j in Z: sum_{j=0}^d Psi(|S_j|, C(n, j)) <= 2^d S_0 and sum_{j=1}^d |F_j| <= 2^d F_0(1 - F_0) <= 2^{d-2}, where Psi(S, N) is the exact piecewise-linear minimum of sum_{i=1}^N m_i^2 over integers m_i with |sum m_i| = S. We prove that this inequality is attained with exact zero margin by both NAE_3 (n=3, d=2) and Kushilevitz's function h (n=6, d=3). Coupling the tangent linearization of 2^d-Granular Parseval to the classical Nisan-Szegedy univariate symmetrization polynomial p(k) = E_{|x|=k}[g(x)] yields a Sparse (d+1)-Node Lagrange-Farkas Duality Theorem: any rational pair (t_0, sigma) in [0,1] x [-1,1]^d and (d+1) rational weights {w_k} matching the (d+1) binomial-basis moments with w_1 + sum_{k>=2} min(w_k, 0) > t_0^2 give an immediate, zero-branching proof that bs(f) <= n - 1 for every degree-<= d Boolean function f. Constructing explicit exact-Q dual certificates for all 21 degrees d in {4,...,24}, we obtain: (1) a five-node, single-line arithmetic proof of the sharp bound B_4 = 9 (margin +5/128) and a six-node proof of B_5 <= 14 (margin +8737/225280); (2) strict improvements over the Nisan-Szegedy univariate symmetrization LP (~0.583 d^2) at every degree d = 4..24, reaching B_18 <= 162 = (1/2) 18^2 and falling strictly below (1/2) d^2 across six formally certified degrees d = 19..24 (180, 198, 217, 238, 260, and 283 = 0.49132 d^2 at d = 24); (3) an ablation showing that the top-level bound |A_d| <= 4^{d-1} alone remains trapped at ~0.583 d^2 while multi-level L_1 Fourier constraints drive the gain; and (4) exact integer Newton-profile pruning at degree 5 eliminating 8/8 profiles at n = 15 and 218/247 (88.3%) profiles at the critical frontier n = 14. All general theorems, all 21 degree bounds (d = 4..24), and both zero-margin sharpness witnesses are verified in standalone pure-Init Lean 4.36.0 (GranularParseval.lean, 106 theorems, 0 sorryAx, 0 ofReduceBool) and in an AST-audited zero-float exact-Q Python suite.

## Full Text

AIRR.SCIENCE · ARR-2026-783NR17VBE9XSVWM v1 [cs.CC] 13 Dec 2026

The 2d-Granular Parseval Theorem, Sparse (d + 1)-Node
Lagrange–Farkas Duality, and Block-Sensitivity Bounds
Below 12 d2 for Degree-d Boolean Functions
Lluis Eriksson
Independent Research
https://airr.science

December 10, 2026
Abstract
Every Boolean function f : {0, 1}N → {0, 1} of real multilinear polynomial degree deg(f ) ≤ d
has a 2d -granular Walsh–Fourier spectrum: 2d fˆ(S) ∈ Z for all S ⊆ [N ] and fˆ(S) = 0 for |S| > d.
Combining this classical granularity property with Parseval’s identity
P yields an exact level-wise
2d -Granular Parseval Inequality for the level-j Fourier sums Fj = |S|=j fˆ(S) and their integer
scalings Sj = 2d Fj ∈ Z:

 
d
d
X
X
n
Ψ |Sj |,
≤ 2d S0 ,
|Fj | ≤ 2d F0 (1 − F0 ) ≤ 2d−2 ,
j
j=0
j=1
PN
2
where
P Ψ(S, N ) is the exact piecewise-linear minimum of i=1 mi over integers mi ∈ Z with
| i mi | = S. We prove that this inequality is attained with exact zero margin by both NAE3
(n = 3, d = 2) and Kushilevitz’s function h (n = 6, d = 3).
Coupling the tangent linearization of 2d -Granular Parseval to the classical Nisan–Szegedy
univariate symmetrization polynomial p(k) = E|x|=k [g(x)] yields a Sparse (d + 1)-Node Lagrange–
Farkas Duality Theorem: any rational pair (t0 , σ) ∈ [0, 1] × [−1, 1]d and P
(d + 1) rational node
weights {wk }k∈S matching the (d + 1) binomial-basis moments with w1 + k≥2 min(wk , 0) > t20
give an immediate, zero-branching proof that bs(f ) ≤ n − 1 for every degree-≤ d Boolean function
f.
Constructing explicit exact-Q dual certificates for all 21 degrees d ∈ {4, 5, . . . , 24}, we obtain:
1. A five-node, single-line arithmetic proof of the sharp bound bs(f ) ≤ 9 for deg(f ) ≤ 4 (margin
+5/128, replacing branch-and-bound MILP) and a six-node proof of bs(f ) ≤ 14 for deg(f ) ≤ 5
(margin +8737/225280).
2. Strict improvements over the Nisan–Szegedy univariate symmetrization LP (≈ 0.583 d2 ) at
every finite degree d = 4, . . . , 24, reaching the exact threshold bs(f ) ≤ 162 = 12 · 182 at
d = 18, and falling strictly below 12 d2 across the six formally certified degrees d = 19, . . . , 24:
bs(f ) ≤ 180 (0.49861 d2 ), 198 (0.49500 d2 ), 217 (0.49206 d2 ), 238 (0.49174 d2 ), 260 (0.49149 d2 ),
2
and 283 (0.49132
are finite-degree bounds; proving an all-d asymptotic bound
pd ). (These
below Wellens’s 2/3 d2 or improving the asymptotic degree–sensitivity exponent C37 remains
open.)
3. An ablation showing that the top-level constraint |Ad | ≤ 4d−1 alone does not improve
upon nsym (d), whereas multi-level L1 Fourier constraints do; heuristically, the optimal
dual multipliers closely track the closed-form period-4 sign wave σj = −(−1)⌊(d−j)/2⌋ (and
exploratory floating-point LP extensions reach 0.4846 d2 at d = 36).
4. Exact integer Newton-profile pruning at degree 5, eliminating 8/8 profiles at n = 15 and
218/247 (88.3%) profiles at the critical frontier n = 14.
All general theorems, all 21 degree bounds (d = 4, . . . , 24), and both zero-margin sharpness witnesses are formally verified in two independent layers: (i) a standalone pure-Init Lean 4.36.0 development (GranularParseval.lean, 106 theorems, zero Mathlib, zero sorryAx, zero ofReduceBool
or trustCompiler), and (ii) a self-auditing zero-float exact-Q Python suite.

1


1

Introduction and Main Results

Understanding the quantitative relationship between the real multilinear polynomial degree deg(f )
of a Boolean function f : {0, 1}N → {0, 1} and its block sensitivity bs(f ) (and point sensitivity
s(f ) ≤ bs(f )) is a central problem in Boolean function complexity [1, 3, 5, 8]. Recall that for
x ∈ {0, 1}N , the block sensitivity bs(f, x) is the maximum integer n for which there exist pairwise
disjoint nonempty blocks B1 , . . . , Bn ⊆ [N ] such that f (x ⊕ 1Bi ) ̸= f (x) for every i ∈ [n], and
bs(f ) = maxx bs(f, x). Let
Bd := max bs(f ) : f : {0, 1}N → {0, 1}, deg(f ) ≤ d, N ≥ 1 .


In their foundational paper, Nisan and Szegedy [1] established bs(f ) ≤ 2 deg(f )2 by restricting
f to n = bs(f, x0 ) disjoint sensitive blocks, averaging over the symmetric group Sn to obtain a
univariate polynomial p : R → R of degree ≤ d satisfying
p(0) = 0,

p(1) = 1,

0 ≤ p(k) ≤ 1

(k = 0, 1, . . . , n),

(1)

and applying Markov–Ehlich–Zeller inequalities for polynomials bounded on an integer grid. Subsequent
analytic refinements improved the all-d leading constant from 2 to 1 (Tal [5]) and then to
p
2/3 ≈ 0.8165 via Wellens’s inductive inequality bs(f )2 − bs(f ) ≤ 23 (deg(f )4 − deg(f )2 ) [8].
Meanwhile, the pure univariate symmetrization linear program nsym (d)—defined as the largest
integer n admitting a real degree-≤ d polynomial p satisfying (1)—already imposes a sharper
finite-degree ceiling: nsym (d) equals 10, 15, 21, 29, 38, . . . , 233, . . . , 336 for d = 4, . . . , 24, scaling
asymptotically as nsym (d) ≈ 0.583 d2 . For small degrees, tightening past nsym (d) historically required
heavy combinatorial or solver-based casework: Stepanovs [4] excluded (n, d) = (15, 5) to prove
B5 ≤ 14, and Koshta [10] excluded (n, d) = (10, 4) via a 479-leaf branch-and-bound MILP to prove
the sharp equality B4 = 9 (matched by NAE3 ◦ NAE3 ). On the lower-bound side, Kushilevitz’s
degree-3 function h on 6 variables (reported in [2]) attains s(h) = bs(h) = 6, yielding the standing
degree–sensitivity exponent lower bound log3 6 ≈ 1.63093 tracked as Constant C37 in [9].
Why univariate symmetrization stalls at 0.583 d2 . Every constraint in (1) sees only the
real values p(k) ∈ [0, 1] on the integer grid {0, . . . , n}. A real polynomial p of degree d can easily
respect (1) up to n ≈ 0.583 d2 by overshooting the interval [0, 1] continuously between k = 1
and k = 2, whereas a polynomial bounded in [0, 1] on the continuous interval [0, n] is capped by
Chebyshev’s bound n ≤ sin−2 (π/(2d)) ∼ π42 d2 ≈ 0.4053 d2 . Yet (1) completely discards two rigid
arithmetic facts about the underlying Boolean function g : {0, 1}n → {0, 1}:
1. By Möbius inversion, g has integer multilinear coefficients cT ∈ Z, forcing every Walsh–Fourier
coefficient to lie in the lattice 2−d Z.
2. By Parseval’s identity,

P

|S|≤d ĝ(S)

2 = E[g 2 ] = E[g] = ĝ(∅).

Prior uses of 2d -granularity and our contribution. The fact that a degree-≤ d Boolean
function has 2d -granular Fourier coefficients (and consequently satisfies the coarse spectral L1
P
P
bound S |ĝ(S)| ≤ 2d S ĝ(S)2 ) is a classical observation in Boolean function analysis, used since
Nisan–Szegedy [1] to bound the number of relevant variables and developed further in [6, 7, 8]. Our
contribution is twofold: first, we sharpen the granularity–Parseval bound to the exact piecewise-linear
level-sum inequality (2) (which is tight with zero margin on both NAE3 and Kushilevitz’s h); second,
we linearize its L1 consequence and dualize it directly against the Nisan–Szegedy symmetrization
LP (1) to obtain minimal-support (d + 1)-node rational Farkas certificates. These certificates strictly
beat nsym (d) at every degree d = 4, . . . , 24, give a five-node proof of the known sharp bound B4 = 9
and a six-node proof of the known bound B5 ≤ 14, and certify new finite-degree bounds below 12 d2
for d = 19, . . . , 24. We emphasize that
p all certified bounds in this paper are finite-degree (d ≤ 24);
neither the all-d asymptotic constant 2/3 of [8] nor the degree–sensitivity exponent C37 is improved
here.
2


Theorem 1.1 (The 2d -Granular Parseval Theorem). Let g : {0, 1}n → {0, 1} be any Boolean function
P
of multilinear degree deg(g) ≤ d ≤ n. For each 0 ≤ j ≤ d, let Fj := |S|=j ĝ(S) be the level-j
Walsh–Fourier sum and set Sj := 2d Fj . Then:
(a) Integrality: 2d ĝ(S) ∈ Z for every S ⊆ [n], ĝ(S) = 0 for |S| > d, and Sj ∈ Z for all 0 ≤ j ≤ d.
(b) Exact piecewise-linear bound: Defining Ψ(S, N ) := (N − r)q 2 + r(q + 1)2 where S = N q + r
(0 ≤ r < N ),
!!
d
X
n
Ψ |Sj |,
≤ 2d S0 .
(2)
j
j=0
(c) Linear L1 bound:
d
X

|Fj | ≤ 2d F0 (1 − F0 ) ≤ 2d−2 .

(3)

j=1

(d) Tangent linearization: For every t0 ∈ R and every multiplier vector σ = (σ1 , . . . , σd ) ∈
[−1, 1]d ,
Mt0 ,σ (g) := (2t0 − 1)F0 + 2−d

d
X

(4)

σj Fj ≤ t20 .

j=1

Crucially, Theorem 1.1(b) is not a loose relaxation: it is tight with zero slack on the two canonical
extremal low-degree Boolean functions.
Theorem 1.2 (Exact Zero-Margin Sharpness). Both the degree-2 function NAE3 (x1 , x2 , x3 ) =
x1 + x2 + x3 − x1 x2 − x1 x3 − x2 x3 (n = 3) and Kushilevitz’s degree-3 function h on {0, 1}6 (n = 6)
attain exact equality in (2):
NAE3 : 9 + 0 + 3 = 12 = 22 · 3,

Kushilevitz h : 16 + 6 + 0 + 10 = 32 = 23 · 4.

Next, because Fj depends on g solely through its symmetrization p(k) = E|x|=k [g(x)], the tangent
inequality (4) dualizes cleanly into an explicit finite-support certificate.
Theorem 1.3 (Sparse (d + 1)-Node Lagrange–Farkas Duality). Fix integers 1 ≤ d ≤ n, t0 ∈ Q, and
σ = (σ1 , . . . , σd ) ∈ (Q ∩ [−1, 1])d . For 0 ≤ r ≤ d, define the exact binomial-basis moment


min(d,r)

µn,d (t0 , σ; r) := (2t0 − 1) + 2−d

X

!

(−1) σj
j

j=1

!

r  n −r
2 .
j
r

(5)

Suppose there exist a subset S ⊆ {0, 1, . . . , n} containing 1 and rational weights {wk }k∈S ⊂ Q
satisfying the (d + 1) linear identities
X
k∈S

wk

k
r

!

= µn,d (t0 , σ; r)

for all r = 0, 1, . . . , d,

(6)

together with the strict Farkas inequality
w1 +

X

min(wk , 0) > t20 .

(7)

k∈S, k≥2

Then no Boolean function g : {0, 1}n → {0, 1} of degree ≤ d satisfies g(0n ) = 0 and g(ei ) = 1 for all
i ∈ [n]. Consequently, every Boolean function f of degree deg(f ) ≤ d satisfies bs(f ) ≤ n − 1 (and
hence s(f ) ≤ n − 1).
Applying Theorem 1.3 with exact rational certificates of minimal support size |S| = d + 1
establishes our main quantitative theorem.
3


Theorem 1.4 (Certified Block-Sensitivity Upper Bounds for d = 4, . . . , 24). For every d ∈
{4, 5, . . . , 24} and every Boolean function f : {0, 1}N → {0, 1} of degree deg(f ) ≤ d, we have
bs(f ) ≤ BdGP , where BdGP is listed in Table 2. In particular:
• B4 = 9 (sharp, certified by 5 nodes {0, 1, 2, 8, 10} with margin +5/128);
• B5 ≤ 14 (certified by 6 nodes {0, 1, 2, 5, 13, 15} with margin +8737/225280);
• B18 ≤ 162 = 21 · 182 ;
• BdGP < 12 d2 strictly for all six degrees d ∈ {19, 20, 21, 22, 23, 24}, descending to B24 ≤ 283 =
0.49132 · 242 (53 below the Nisan–Szegedy symmetrization LP bound 336).
Every bound in Table 2, together with Theorems 1.1–1.3, is kernel-verified in Lean 4.36.0
(GranularParseval.lean, 106 theorems, zero sorryAx, zero ofReduceBool) and independently
checked in zero-float exact-Q Python.

2

Block-Sensitivity Reduction and Exact Fourier–Möbius Identities

We begin with the standard reduction from block sensitivity on {0, 1}N to full point sensitivity at
the origin on {0, 1}n , verifying that multilinear integrality and degree are preserved.
Lemma 2.1 (Block-Sensitivity Reduction). If f : {0, 1}N → {0, 1} satisfies deg(f ) ≤ d and
bs(f ) ≥ n, then there exists a Boolean function g : {0, 1}n → {0, 1} of multilinear degree deg(g) ≤ d
such that g(0n ) = 0, g(ei ) = 1 for every standard basis vector ei ∈ {0, 1}n (1 ≤ i ≤ n), and
g(x1 , . . . , xn ) =

X

cT

Y

xi

(8)

i∈T

T ⊆[n], |T |≤d

with unique integer coefficients cT ∈ Z.
Proof. Choose x0 ∈ {0, 1}N and pairwise disjoint nonempty blocks B1 , . . . , Bn ⊆ [N ] with f (x0 ⊕
1Bi ) ̸= f (x0 ) for all i ∈ [n]. Define g : {0, 1}n → {0, 1} by
g(y1 , . . . , yn ) := f x0 ⊕

n
M

!

yi 1Bi

⊕ f (x0 ),

i=1

where ⊕ denotes bitwise XOR and a ⊕ b = a + b − 2ab ∈ {0, 1}. On each coordinate r ∈ [N ], the
S
input bit to f is constant if r ∈
/ i Bi , equals yi if r ∈ Bi and (x0 )r = 0, and equals 1 − yi if r ∈ Bi
and (x0 )r = 1. Since substituting affine linear forms in y1 , . . . , yn into a real polynomial of degree
≤ d (and replacing z by 1 − z if f (x0 ) = 1) cannot increase total degree, reducing modulo yi2 = yi
yields a unique multilinear representation (8) of degree ≤ d. By Möbius inversion on the Boolean
lattice,
X
cT =
(−1)|T |−|U | g(1U ) ∈ Z
U ⊆T

because g(1U ) ∈ {0, 1} ⊂ Z. Finally, g(0n ) = f (x0 ) ⊕ f (x0 ) = 0 and g(ei ) = f (x0 ⊕ 1Bi ) ⊕ f (x0 ) = 1
for every i ∈ [n].
We adopt the standard {0, 1}n Walsh–Fourier convention: for S, x ∈ {0, 1}n (identifying bitstrings
with subsets of [n]), define the character χS (x) := (−1)|S∩x| and the Walsh–Fourier coefficient
ĝ(S) := 2−n

X

g(x) χS (x).

x∈{0,1}n

By orthogonality 2−n x∈{0,1}n χS (x)χT (x) = δS,T , every g : {0, 1}n → {0, 1} obeys Parseval’s
identity:
X
X
X
ĝ(S)2 = 2−n
g(x)2 = 2−n
g(x) = ĝ(∅).
(9)
P

S⊆[n]

x∈{0,1}n

x∈{0,1}n

4


Lemma 2.2 (Monomial Walsh–Fourier Transform and 2d -Granularity). For every subset T ⊆ [n],
Q
the monomial mT (x) := i∈T xi has exact Walsh–Fourier transform
(−1)|S| 2−|T |
0

(
d
m
T (S) =

if S ⊆ T,
otherwise.

(10)

Consequently, for any degree-≤ d integer multilinear polynomial g(x) =
we have ĝ(S) = 0 whenever |S| > d, and for every S ⊆ [n] with |S| ≤ d,
mS := 2d ĝ(S) = (−1)|S|

|T |≤d cT mT (x) (cT ∈ Z),

P

cT 2d−|T | ∈ Z.

X

(11)

T ⊇S
|T |≤d
xi

xi

Proof. Since xi = 1−(−1)
on {0, 1}, expanding mT (x) = i∈T 1−(−1)
= 2−|T | S⊆T (−1)|S| χS (x)
2
2
immediately gives (10) by character orthogonality. Linearity of the Walsh–Fourier transform then
gives
X
X
|S|
d
2d ĝ(S) =
cT 2d m
cT 2d−|T | .
T (S) = (−1)
Q

P

T ⊇S
|T |≤d

|T |≤d

If |S| > d, no subset T ⊇ S has |T | ≤ d, so ĝ(S) = 0. If |S| ≤ d, then every term has d − |T | ≥ 0
and cT ∈ Z, hence mS ∈ Z.
We now connect the monomial level sums Ar := |T |=r cT ∈ Z simultaneously to the Fourier
P
P
level sums Sj = |S|=j mS = 2d Fj and to the Hamming-weight layer counts ck := |x|=k g(x).
P

Proposition 2.3 (Level-Sum and Hamming-Layer Symmetrization Identities). Let g(x) =
P
P
n
|T |≤d cT mT (x) on {0, 1} with Ar :=
|T |=r cT . Then:
(a) For every 0 ≤ j ≤ d,
d
X
r
j

Sj = 2d Fj = (−1)

r=j

!

2d−r Ar .

j

(b) For every 0 ≤
k ≤ n, the Hamming-weight-k count ck =
n
p(k) := ck / k satisfy
min(d,k)

ck =

X
r=0

!

n−r
Ar ,
k−r

(12)

P

|x|=k g(x) and symmetrized value

!
d
X
Ar k
p(k) =
.
n
r=0

r

r

(13)

Proof. For (a), sum (11) over all S ⊆ [n] with |S| = j and interchange sums: each T with |T | = r ≥ j
contains exactly rj subsets S of size j, yielding
Sj = (−1)

j

d
X
r=j

2

d−r

X

r
j

cT

|T |=r

!

= (−1)

j

d
X
r
r=j

j

!

2d−r Ar .

For (b), sum g(x) = |T |≤d cT mT (x) over all x ∈ {0, 1}n with |x| = k. Each T of size r ≤ k is


contained in exactly n−r
the first identity in (13). Dividing by nk > 0
k−r weight-k vectors x, giving
 n
k n
k
and applying the binomial absorption identity n−r
k−r / k = r / r (with r = 0 for r > k) gives the
second identity.
P

5


3

Proof of the 2d -Granular Parseval Theorem and Zero-Margin
Sharpness

The heart of Theorem 1.1 is an elementary integer-lattice sharpening of Cauchy–Schwarz.
Lemma 3.1 (Piecewise-Linear Integer Cauchy–Schwarz). Let N ≥ 1 and m1 , . . . , mN ∈ Z with
PN
S :=
i=1 mi . Writing S = N q + r with q = ⌊S/N ⌋ and 0 ≤ r < N , we have
N
X

m2i ≥ Ψ(S, N ) := (N − r)q 2 + r(q + 1)2 ≥ S,

(14)

i=1

with equality in the first inequality if and only if N − r of the signed integers ±mi equal q and the
remaining r equal q + 1.
Proof. For every m, q ∈ Z, the two consecutive integers m − q and m − q − 1 have the same sign (or
one is zero), so (m − q)(m − q − 1) ≥ 0, which rearranges to the supporting tangent inequality
m2 ≥ (2q + 1)m − q(q + 1).
Choose ε ∈ {+1, −1} so that
over i = 1, . . . , N yields
N
X

m2i =

i=1

N
X

(15)

i=1 (εmi ) = S = N q + r. Applying (15) to each εmi ∈ Z and summing

PN

(εmi )2 ≥ (2q + 1)(N q + r) − N q(q + 1)

i=1

= N q 2 + 2rq + r = (N − r)q 2 + r(q + 1)2 = Ψ(S, N ).
Setting q = 0 in (15) (or noting x2 ≥ x for x ∈ N) directly yields Ψ(S, N ) ≥ S. Equality in (15)
holds iff εmi ∈ {q, q + 1} for all i, which forces N − r values equal to q and r values equal to q + 1.
Proof of Theorem 1.1. Part (a) was proved in Lemma 2.2 and Proposition 2.3(a). For part (b),
multiply Parseval’s identity (9) by 4d and use ĝ(S) = 0 for |S| > d:
d X
X

m2S = 2d S0 .

(16)

j=0 |S|=j

At each level 0 ≤ j ≤ d, the nj integers {mS : |S| = j} sum to Sj . Applying Lemma 3.1 to each
level j and summing over j = 0, . . . , d immediately yields (2):


d
X

n
Ψ |Sj |,
j
j=0
For part (c), note that at j = 0 we have
Ψ(|Sj |, nj ) ≥ |Sj |. Therefore (2) implies
S02 +

d
X

!!

n
0

≤

d X
X

m2S = 2d S0 .

j=0 |S|=j

= 1, so Ψ(|S0 |, 1) = S02 , while for 1 ≤ j ≤ d we have

|Sj | ≤ 2d S0 =⇒

j=1

d
X

|Sj | ≤ S0 (2d − S0 ).

j=1

Dividing by 2d (with Fj = 2−d Sj ) gives dj=1 |Fj | ≤ 2d F0 (1 − F0 ) ≤ 2d−2 since F0 (1 − F0 ) ≤ 1/4 on
R.
For part (d), for any t0 ∈ R we have (F0 − t0 )2 ≥ 0, so F02 ≥ 2t0 F0 − t20 . Combining this with
Pd
Pd
d
2
d
j=1 σj Fj ≤
j=1 |Fj | ≤ 2 (F0 − F0 ) for σ ∈ [−1, 1] yields
P

2−d

d
X

σj Fj ≤ F0 − F02 ≤ F0 − (2t0 F0 − t20 ) = (1 − 2t0 )F0 + t20 ,

j=1

which rearranges directly to (4).
6


Proof of Theorem 1.2. (1) NAE3 (n = 3, d = 2). The polynomial g(x1 , x2 , x3 ) = x1 + x2 + x3 −
x1 x2 − x1 x3 − x2 x3 vanishes on {000, 111} and equals 1 on the six remaining inputs, so g is Boolean
of degree 2 with g(000) = 0 and g(ei ) = 1. Its monomial level sums are (A0 , A1 , A2 ) = (0, 3, −3).
By (12):
S0 = 2 · 3 + (−3) = 3,

S1 = −(2 · 3 + 2(−3)) = 0,

S2 = +(−3) = −3.

Hence Ψ(|S0 |, 1) = 32 = 9, Ψ(|S1 |, 3) = 0, and Ψ(|S2 |, 3) = Ψ(3, 3) = 3 · 12 = 3, giving
2
X

3
Ψ |Sj |,
j
j=0

!!

= 9 + 0 + 3 = 12 = 22 · 3 = 22 S0 .

Indeed, every degree-2 Fourier coefficient has m{i,j} = −1, saturating (15) at q = 0.
(2) Kushilevitz’s function h (n = 6, d = 3). Consider the 10-triple projective-plane/icosahedral
function
h(x1 , . . . , x6 ) =

6
X

xi −

i=1

X

xi xj + x1 x2 x3 + x2 x3 x4 + x3 x4 x5 + x4 x5 x1 + x5 x1 x2

1≤i<j≤6

+ x1 x3 x6 + x2 x4 x6 + x3 x5 x6 + x4 x1 x6 + x5 x2 x6 .
Direct evaluation over all 64 inputs in {0, 1}6 (kernel-checked in Lean as kushilevitz_exact_zero_
margin) verifies that h(x) ∈ {0, 1}, h(06 ) = 0, and h(ei ) = 1 for all 1 ≤ i ≤ 6. Its monomial level
sums are (A0 , A1 , A2 , A3 ) = (0, 6, −15, 10). By (12):
S0 = 4 · 6 + 2(−15) + 10 = 4,

S1 = − 4 · 6 + 2 · 2(−15) + 3 · 10 = 6,

S2 = + 2(−15) + 3 · 10 = 0,

S3 = −10.


Thus Ψ(4, 1) = 16, Ψ(6, 6) = 6, Ψ(0, 15) = 0, and Ψ(10, 20) = 10 (since q = 0, r = 10), giving
3
X

6
Ψ |Sj |,
j
j=0

!!

= 16 + 6 + 0 + 10 = 32 = 23 · 4 = 23 S0 .

Remark 3.2. Even the iterated composition NAE3 ◦ NAE3 (n = 9, d = 4, which attains the sharp
bound B4 = 9) has small positive margin +9/128 in (2) (F0 = 9/16 versus granular lower bound
63/128), demonstrating how tightly the 2d -Granular Parseval surface hugs genuine extremal Boolean
functions.

4

Sparse (d+1)-Node Lagrange–Farkas Duality and Hand-Verifiable
Proofs for d = 4, 5, 6

We now prove Theorem 1.3 and exhibit explicit, hand-checkable dual certificates for d = 4, 5, 6.
Proof of Theorem 1.3. Suppose for contradiction that there exists a Boolean function g : {0, 1}n →
P
{0, 1} of degree deg(g) ≤ d with g(0n ) = 0 and g(ei ) = 1 for all i ∈ [n]. Let Ar = |T |=r cT ∈ Z (0 ≤
 P


P
r ≤ d), ck = |x|=k g(x), and p(k) = ck / nk = dr=0 ar kr where ar := Ar / nr (Proposition 2.3(b)).
Because g is Boolean with g(0n ) = 0 and g(ei ) = 1, we have
p(0) = 0,

p(1) = 1,

0 ≤ p(k) ≤ 1

7

(2 ≤ k ≤ n).

(17)


On the other hand, substituting (12) (Fj = 2−d Sj = (−1)j dr=j rj 2−r Ar ) into the linear functional
Mt0 ,σ (g) from (4) and swapping the sums over j and r yields


P

Mt0 ,σ (g) = (2t0 − 1)

d
X

2−r Ar + 2−d

r=0

=

d
X

r=0

=

r=j

j

X

!

2−r Ar
!

min(d,r)

Ar 2−r (2t0 − 1) + 2−d

d
X

σj (−1)

j=1



d
X

d
X
r
j

(−1)j σj

j=1

r 
j

ar µn,d (t0 , σ; r),

r=0

where we wrote Ar = nr ar and invoked (5). Now substitute the (d + 1) moment identities (6) and
interchange sums once more:


Mt0 ,σ (g) =

d
X

X

ar

r=0

wk

k∈S

k
r

!

=

X

wk

k∈S

d
X

ar

r=0

k
r

!

=

X

wk p(k).

k∈S

Applying the boundary values and box bounds (17) term-by-term (for k ≥ 2, wk p(k) ≥ min(wk , 0)
because 0 ≤ p(k) ≤ 1), and combining with Theorem 1.1(d) and (7), we obtain
t20 ≥ Mt0 ,σ (g) =

X

wk p(k) ≥ w1 +

k∈S

X

min(wk , 0) > t20 ,

k∈S, k≥2

a contradiction. The final implication bs(f ) ≤ n − 1 follows immediately from Lemma 2.1.
Remark 4.1 (Zero-Denominator Clearance in Lean 4). In GranularParseval.lean,
Theorem 1.3
Q
n
> 0, the exact
is proved in pure integer arithmetic without constructing Q: setting L = nm=0 m


n k
integer identity (L/ nk ) n−r
k−r = (L/ r ) r replaces rational division while L cancels from the final
strict inequality.

Explicit Hand-Verifiable Certificates for d = 4, 5, 6
Table 1 lists the complete rational data for our first three certificates (d = 4, 5, 6). Every single
moment identity (6) and strict Farkas bound (7) can be verified with elementary fractions in under
two minutes.
Table 1: Complete exact-Q sparse (d + 1)-node Lagrange–Farkas certificates for d = 4, 5, 6. Each
certificate proves bs(f ) ≤ n − 1 with zero branching.
(d, n) ⇒ Bd

(t0 , σ)

Support nodes and weights (k : wk )

Exact Farkas check

(4, 10) ⇒ B4 = 9

5
t0 = 16

0 : − 269
,
512
75
8 : − 512 ,

w1 + w2 + w8 = 880−735−75
512

σ = (+1, +1, +1, −1)
(5, 15) ⇒ B5 ≤ 14 t0 = 12
σ = (−1, +1, +1, −1, −1)

1 : 55
, 2 : − 735
,
32
512
7
10 : 512

35
= 256
=

4395
525
0 : − 31
, 1 : 4096
, 2 : − 704
,
80
8295
197
273
5 : 40960 , 13 : 90112 , 15 : − 5120

5 2
5
+ 128
> t20
16


65057
w1 + w2 + w15 = 225280
1
8737
2
= 4 + 225280 > t0

5269
16239
969
20013
(6, 21) ⇒ B6 ≤ 20 t0 = 12
0 : − 10240
, 1 : 10240
, 2 : − 525
, 6 : 5120
, w1 + w2 + w20 = 66560
416
237
103
1
3373
969
2
σ = (−1, −1, +1, +1, +1, −1) 15 : 66560 , 20 : − 10240 , 21 : 10240
= 4 + 66560 > t0

Verification of (d = 4, n = 10) by hand. For t0 = 5/16 (2t0 −1 = −3/8) and σ = (+1, +1, +1, −1),
equation (5) gives the five exact binomial-basis moments:
3
µ(0) = − ,
8

µ(1) = −

35
,
16

µ(2) = −
8

315
,
64

µ(3) = −

105
,
16

µ(4) = −

945
.
128


With w = (−269/512, 880/512, −735/512, −75/512, 7/512) supported on S = {0, 1, 2, 8, 10}, all five
identities (6) hold identically:
r = 0 : (−269 + 880 − 735 − 75 + 7)/512 = −192/512 = −3/8,
r = 1 : (880 · 1 − 735 · 2 − 75 · 8 + 7 · 10)/512 = −1120/512 = −35/16,
r = 2 : (−735 · 1 − 75 · 28 + 7 · 45)/512 = −2520/512 = −315/64,
r = 3 : (−75 · 56 + 7 · 120)/512 = −3360/512 = −105/16,
r=4:

(−75 · 70 + 7 · 210)/512 = −3780/512 = −945/128.

35
Since w1 + min(w2 , 0) + min(w8 , 0) + min(w10 , 0) = 880−735−75
= 256
=
512
immediately proves B4 ≤ 9, matching NAE3 ◦ NAE3 sharply.

5


5 2
5
2
16 + 128 > t0 , Theorem 1.3

Breaking the 12 d2 Barrier: Complete Table (d = 4, . . . , 24) and
Multi-Level Mechanism

How are the exact rational certificates in Theorem 1.4 constructed? For a candidate pair (n, d)
17 5
and a fixed dyadic t0 ∈ { 12 , 15
32 , 32 , 16 }, we first solve the primal linear program minimizing (2t0 −
P
1)F0 (p)+2−d dj=1 Wj over degree-≤ d polynomials p (represented in the well-conditioned Chebyshev
basis Tm (1 − 2k/n)) subject to (1) and Wj ≥ ±Fj (p). Dual multipliers on the Wj constraints yield
σ ∈ [−1, 1]d (snapped to {−1, +1}d or dyadic rationals with denominator ≤ 256). Re-solving the
fixed-σ primal LP identifies the (d + 1) active support nodes S ⊆ {0, 1, . . . , n} (always containing 0
and 1). Finally, solving the (d + 1) × (d + 1) generalized Vandermonde system (6) in exact rational
arithmetic (fractions.Fraction) produces the exact weights {wk }k∈S ; once (6) and (7) pass in
exact arithmetic (and subsequently inside Lean 4’s kernel), the numerical LP solver plays no role
whatsoever in the proof.
Table 2: Complete formally certified block-sensitivity upper bounds for d = 4, . . . , 24. Here nsym (d) is
the Nisan–Szegedy univariate symmetrization LP bound (1), BdP4 is the bound from the single closedform period-4 sign wave σj = −(−1)⌊(d−j)/2⌋ (t0 = 1/2), and BdGP is our exact-Q and Lean 4.36.0
kernel-verified 2d -Granular Parseval bound. Every certificate has minimal support size |S| = d + 1.
d

nsym (d)

BdP4

BdGP

BdGP /d2

Gain vs. nsym

|S|

t0

Exact margin

4
5
6
7
8
9
10
11
12
13
14
15
16
17

10
15
21
29
38
47
58
71
84
99
114
131
149
168

9
14
20
26
34
42
52
62
74
87
100
115
131
148

9
14
20
26
33
42
51
62
73
86
99
114
129
145

0.56250
0.56000
0.55556
0.53061
0.51562
0.51852
0.51000
0.51240
0.50694
0.50888
0.50510
0.50667
0.50391
0.50173

−1
−1
−1
−3
−5
−5
−7
−9
−11
−13
−15
−17
−20
−23

5
6
7
8
9
10
11
12
13
14
15
16
17
18

5/16
1/2
1/2
1/2
17/32
1/2
15/32
1/2
17/32
1/2
15/32
1/2
17/32
1/2

+0.039062
+0.038783
+0.050676
+0.015442
+0.000265
+0.010304
+0.001747
+0.015674
+0.014398
+0.021760
+0.021108
+0.021927
+0.012428
+0.001514

18
19
20
21
22
23
24

189
210
233
257
282
308
336

166
186
207
228
251
276
301

162
180
198
217
238
260
283

0.50000
0.49861
0.49500
0.49206
0.49174
0.49149
0.49132

−27
−30
−35
−40
−44
−48
−53

19
20
21
22
23
24
25

1/2
1/2
1/2
1/2
1/2
1/2
1/2

+0.000933
+0.014213
+0.005484
+0.000957
+0.002718
+0.003891
+0.005554

9


(a) Normalized Upper Bounds on bs( )/ 2 ( = 4–24)
f

0.8

d

i

0.6

0.5

d

d

d

d

d

d

0.58
0.56
0.54
0.52
0.50

d

0.4

Ad

0.60
Bd d

z

d

d

Top-level only (| | ≤ 4 − 1 ): ≈ 0.583 2
Full 2 -Granular Parseval (Exact-ℚ, ≤ 24)
Full 2 -Granular Parseval (LP extension, ≤ 36)

0.62

d

0.7

(b) Multi-Level Interference vs. Top-Level Constraint ( ≤ 36)

0.64

Normalized bound / 2

Bd d

Normalized upper bound / 2

d

Wellens (2022) √ 2/3 ≈ 0.8165
1 2 barrier (0.500)
2
Continuous Chebyshev 4/π 2 ≈ 0.4053
Nisan–Szegedy Symmetrization LP
Closed-Form Period-4 Wave ( = )
2 -Granular Parseval (Exact-ℚ & Lean 4)

= 18 : 162 = 12 2
d

5.0

7.5

10.0

0.48

d

12.5

= 24 : 283 (0.4913 2 )
d

15.0

Multilinear degree

17.5

20.0

d

0.46

22.5

5

10

d

15

20

Multilinear degree

= 36 : 628 (0.4846 2 )
d

25

30

35

d

Figure p
1: (a) Normalized upper bounds Bd /d2 for d = 4, . . . , 24, comparing Wellens’s all-d analytic
bound 2/3, the Nisan–Szegedy univariate symmetrization LP (≈ 0.583), our closed-form period-4
wave (z = i), and our exact-Q / Lean 4.36.0 2d -Granular Parseval bounds hitting 12 d2 at d = 18
and breaking strictly below 12 d2 across d = 19, . . . , 24. (b) Ablation up to d = 36 (numerical LP
extension for d > 24): imposing only the top-level bound |Ad | ≤ 4d−1 leaves the bound completely
unchanged at ≈ 0.583 d2 , whereas the full multi-level L1 Fourier constraint descends to 0.4846 d2 at
d = 36.

Exploratory Observations: Top-Level Ablation and the Period-4 Sign Wave
While Theorems 1.1–1.4 are strictly proved in exact arithmetic for d ≤ 24, inspecting the dual
certificates and running exploratory floating-point LP ablations up to d = 36 reveals two instructive
empirical phenomena (Figures 1–2).
1. The top-level constraint alone does not beat nsym (d). At j = d, the single inequality |Fd | ≤
2d−2 reduces via (12) to |Ad | ≤ 4d−1 , capping the leading coefficient of the symmetrization polynomial
p(k). In floating-point LP ablations (Figure 1(b)), imposing only the constraint |Ad | ≤ 4d−1 reproduces the unconstrained symmetrization values nsym (d) = 10, 21, 38, 58, 84, 149, 233, 336, 456, 593, 755
(≈ 0.583 d2 ) for all tested d ∈ {4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36}. Thus, the improvement below
0.583 d2 and below 12 d2 relies essentially on simultaneous multi-level L1 Fourier constraints across
levels j ≈ d/2, . . . , d.
2. Heuristic Period-4 Sign Wave and d ≤ 36 LP extension. Plotting the optimal dual
multipliers σj against the lag ℓ = d − j (Figure 2(b)) exhibits a coherent empirical period-4 wave:
σjP4 := −(−1)⌊(d−j)/2⌋

(ℓ = 0, 1, 2, 3, 4, 5, · · · 7→ −1, −1, +1, +1, −1, −1, . . . ).

As a heuristic motivating ansatz, note that Re (1 + i) ij−d = (−1)⌊(d−j)/2⌋ , so weighting Fj by σjP4

P
evaluates − Re (1 + i)i−d dj=0 Fj ij , which corresponds via the Krawtchouk generating identity
Pn
j
k
n−k to sampling the generating polynomial at z = i. Empirically
j=0 Kj (k; n)z = (1 − z) (1 + z)
(Table 2, floating-point LP column BdP4 ), fixing σ = σ P4 and t0 = 1/2 already improves on nsym (d)
across d = 4, . . . , 24 (reaching 301 = 0.5226 d2 at d = 24), while optimizing σ introduces gentle
phase shifts that yield our certified sub- 12 d2 bounds for d = 19, . . . , 24. Exploratory floatingpoint LP evaluations (not exact-Q certified) at larger degrees give 384/282 = 0.48980 (d = 28),
499/322 = 0.48730 (d = 32), and 628/362 = 0.48457 (d = 36).


10


(b) Period-4 Fourier Sign Wave σ ≈ − (−1)⌊( − )/2⌋

(a) Exact ( + 1)-Node Dual Support vs. Chebyshev Extrema

d

d

i

1.00

22.5

d

0.75

20.0

0.4
0.2

0.25

15.0

j

d

0.6

0.50

17.5

0.00

12.5

−0.25

10.0

−0.50

7.5

−0.75

5.0
5.0

7.5

10.0

12.5

15.0

Multilinear degree

17.5

20.0

22.5

0

d

Dual multiplier σ ∈ [−1, 1]

Chebyshev–Lobatto sin2 ( 2π )

0.8

0.0

j

j

Multilinear degree

Normalized dual support node /

k n

1.0

2

4

6

8

10

12

14

Lag from top degree

d

16

−j

18

20

22

−1.00

Figure 2: (a) Normalized support nodes k/n of all 21 exact (d + 1)-node Lagrange–Farkas certificates
πi
(d = 4, . . . , 24) compared against the Chebyshev–Lobatto curves sin2 ( 2d
). (b) Heatmap of the
optimal dual multipliers σj ∈ [−1, 1] indexed by degree d and lag d − j, revealing the coherent
period-4 Fourier sign wave σj ≈ −(−1)⌊(d−j)/2⌋ .

6

Exact Integer Newton-Profile Pruning at Degrees 4 and 5

Because Ar ∈ Z and 0 ≤ ck ≤ nk for all k = 0, . . . , n (with A0 = 0, A1 = n when g(0n ) = 0 and
g(ei ) = 1), the exact integer layer counts (13) restrict (A2 , . . . , Ad ) ∈ Zd−1 to a finite lattice polytope
that can be enumerated exhaustively for d = 4, 5 and filtered by the full piecewise-linear 2d -Granular
Parseval inequality (2).


Theorem 6.1 (Exact Integer Newton-Profile Pruning
for d = 4, 5). Evaluating (2) over all integer
n
d−1
vectors (A2 , . . . , Ad ) ∈ Z
satisfying 0 ≤ ck ≤ k for 0 ≤ k ≤ n (with A0 = 0, A1 = n) yields:
(a) At (n, d) = (10, 4): there is exactly 1 feasible integer Newton profile, (A2 , A3 , A4 ) =
(−45, 70, −35), and it violates (2) with exact margin −10/256 = −5/128 (0/1 survivors).
(b) At (n, d) = (15, 5): there are exactly 8 feasible integer Newton profiles, and all 8 violate (2) with
maximum margin −70/1024 = −35/512 (0/8 survivors).
(c) At (n, d) = (14, 5): there are exactly 247 feasible integer Newton profiles, of which 218 (88.3%)
violate (2) and only 29 survive, with maximum positive margin +28/1024 = +7/256.
The case (n, d) = (14, 5) is of particular interest for the degree–sensitivity exponent C37 : because
log5 14 ≈ 1.63974 > log3 6 ≈ 1.63093 > log5 13 ≈ 1.59369, (14, 5) is the only remaining degree-5 pair
capable of improving Kushilevitz’s thirty-year-old exponent lower bound log3 6. Figure 3(b) displays
the complete margin landscape across all 247 profiles at (14, 5) and all 8 profiles at (15, 5).
Remark 6.2 (Supplementary Solver-Based Exclusions at (14, 5)). Separate from our formally
certified Theorems 1.1–6.1, exploratory HiGHS MILP searches ruled out any degree-5 (14, 5) function
invariant under nine major transitive or block symmetry groups on 14 coordinates (PSL(2, 13),
PGL(2, 13), the Heawood group PGL(2, 7), S2 ≀ D7 , S2 ≀ C7 , AGL(1, 7) × C2 , S5 × S5 × S4 , S42 × S32 ,
and S34 × S2 ), as well as all 329 weighted compositions (k ≤ 8) of NAE3 and Kushilevitz’s h for
d = 5, . . . , 10. Resolving the 29 remaining asymmetric Newton profiles at (14, 5) remains an appealing
open target.

7

Dual-Layer Formal Verification and Reproducibility

To eliminate any risk of floating-point rounding artifacts, solver tolerances, or transcription errors,
every theorem in this paper is backed by two completely independent formal verification artifacts
published under the MIT license at:
11


5 )
(a) Five-Node Exact Proof of 4 ≤ 9 ( 0 = 165 , margin + 128
B

2.0

55
32

wk

Exact dual weight

1.0
0.5

7
512

0.0

−75
512

−0.5

−269
512

−1.0
w

Exact 25 -Granular Parseval margin

0.02

1.5

−1.5

(b) Degree-5 Exact Integer Layer-Profile Pruning

t

2
55 810 35
25 −735
1 + ∑ min( , 0) = 32 − 512 = 256 > 256 =
5120
k

≥2

0

wk

t

1

2

8

Hamming-weight support node ∈ {0, 1, 2, 8, 10}

0.00

−0.02
−0.04
−0.06
−0.08
−0.10

10

k

(14, 5) eliminated (218/247)
(14, 5) survivors (29/247)
(15, 5) all eliminated (8/8)

0.25

0.30

0.35

0.40

0.45

0.50

Mean value 0 = [ ] = 0 /32
F

g

0.55

0.60

S

Figure 3: (a) Exact five-node dual weights of our hand-verifiable proof of B4 = 9 (d = 4, n = 10,
margin +5/128). (b) Exact 25 -Granular Parseval margins across all 8 integer Newton profiles of
(15, 5) (all eliminated, max margin −35/512) and all 247 profiles of (14, 5) (218 eliminated, 29
survivors, max margin +7/256).
https://github.com/lluiseriksson/granular-parseval-degree-sensitivity
(release tag v1.0.0, commit 545eda3b947bc347d7e8faa0aff357ec4c819ad0)

1. Layer 1: AST-Audited Zero-Float Exact-Q Python (verify_zero_float.py, test_
verify.py). Using only the Python standard library (fractions.Fraction, math.comb, json,
ast), the verifier self-audits its own abstract syntax tree to enforce (0, 0, []) (zero float literals,
zero float() calls, zero floating-point modules or functions). It independently verifies: (i) exact
zero-margin sharpness of NAE3 and Kushilevitz h over their full 8- and 64-element truth tables,
(ii) all 21 sparse (d + 1)-node certificates in c37_exact_q_certs_d4_d24.json (d = 4, . . . , 24),
(iii) the exact integer Newton-profile enumerations in Theorem 6.1, and (iv) a negative control
confirming that corrupting a single certificate weight triggers immediate rejection (5/5 pytest
checks pass in 2.63 s).
2. Layer 2: Standalone Pure-Init Lean 4.36.0 Formalization (GranularParseval.lean,
AuditAxioms.lean). Containing 2,290 lines and 106 machine-checked theorems with zero Mathlib
dependencies, GranularParseval.lean compiles cleanly under lean -DwarningAsError=true (zero
errors, zero warnings) and proves end-to-end from first principles on {0, 1}n :
• Binomial absorption (choose_mul_choose) and exact piecewise-linear integer Cauchy–Schwarz
(list_sum_sq_ge_psi);
• Walsh–Fourier orthogonality (chi_orthogonality), Boolean Parseval (parseval_bool),
monomial transforms (fourier_monomial), and 2d -Granularity (granular_2d_fourier and
granular_parseval_cube);
• Exact Fourier level-sum (fourier_level_sum_eq) and Hamming-layer count (hamming_layer_
count_eq) identities, plus the tangent 2d -Granular Parseval bound (granular_parseval_
tangent_cube);
• The Master Sparse Lagrange–Farkas Duality Theorem (lagrange_farkas_contradiction)
together with a proved-correct O(nd) Pascal-row evaluator (pascalRow_getD_eq_choose);
• All 21 kernel-checked degree bounds bs_deg4_le_9 through bs_deg24_le_283 (discharged
solely by kernel decide, with no native_decide), plus exact zero-margin sharpness theorems
nae3_exact_zero_margin and kushilevitz_exact_zero_margin.
Running AuditAxioms.lean confirms that every theorem depends exclusively on standard Lean
foundational axioms ([propext, Classical.choice, Quot.sound], or [propext] alone for the
12


sharpness witnesses), with zero sorryAx, zero Lean.ofReduceBool, and zero Lean.trustCompiler.
Both verification layers execute automatically in GitHub Actions CI (.github/workflows/ci.yml,
passing green on release v1.0.0).

8

Open Problems

Our results immediately suggest three concrete research directions:
Open Problem 8.1 (All-d Asymptotic Behavior of 2d -Granular Parseval). Determine whether
the asymptotic ratio limd→∞ BdGP /d2 exists and lies strictly below 1/2. Our exact-Q certified finitedegree values reach 0.49132 at d = 24, and exploratory floating-point LP values reach 0.48457 at
d = 36, but no all-d upper or lower bound on this limit is proved here. Can an explicit phase-shifted
deformation of the closed-form period-4 sign wave σjP4 = −(−1)⌊(d−j)/2⌋ yield a purely analytic proof
of bs(f ) ≤ 12 deg(f )2 for all sufficiently large d?
Open Problem 8.2 (Closing the (14, 5) Frontier). Only 29 integer Newton profiles survive Theorem 6.1(c) at (n, d) = (14, 5). Can combining 25 -Granular Parseval with second-order degree-5
restriction or correlation constraints eliminate all 29 survivors and prove B5 ≤ 13 (confirming that
no degree-5 Boolean function beats Kushilevitz’s exponent log3 6)?
Open Problem 8.3 (Subcube-Restriction and Higher-Order Granular Hierarchies). Theorem 1.1
applies 2d -granularity solely to the full function g on {0, 1}n . Every codimension-1 subcube restriction
g|xi =b (b ∈ {0, 1}) has multilinear degree at most d − 1 (if xi appears in every top-degree monomial,
or at most d in general, with the partial derivative ∂i g = g|xi =1 − g|xi =0 having degree at most
d − 1 and hence 2d−1 -granular Fourier spectrum). Combining 2d -Granular Parseval for g with
2d−1 -granularity for its derivatives ∂i g—or with semidefinite Delsarte–Parseval constraints—may
yield sharper bounds for both fixed and asymptotic degrees.

References
[1] N. Nisan and M. Szegedy, On the degree of Boolean functions as real polynomials, Computational
Complexity 4 (1994), 301–313.
[2] N. Nisan and A. Wigderson, On rank vs. communication complexity, Combinatorica 15 (1995),
557–565. (Credits E. Kushilevitz for the degree-3, sensitivity-6 Boolean function.)
[3] H. Buhrman and R. de Wolf, Complexity measures and decision tree complexity: a survey,
Theoretical Computer Science 288 (2002), 21–43.
[4] I. Stepanovs, Degree vs. sensitivity of Boolean functions, Master’s thesis, University of Latvia
(2012).
[5] A. Tal, Properties and applications of Boolean function composition, in Proceedings of the 4th
Conference on Innovations in Theoretical Computer Science (ITCS 2013), pp. 441–454, ACM,
2013.
[6] R. O’Donnell, Analysis of Boolean Functions, Cambridge University Press, 2014.
[7] J. Chiarelli, P. Hatami, and M. Saks, An asymptotically tight bound on the number of relevant
variables in a bounded degree Boolean function, Combinatorica 40 (2020), 237–244.
[8] J. Wellens, Relationships between the number of inputs and other complexity measures of Boolean
functions, Discrete Analysis 2022:20, 21 pp. (arXiv:2005.00566).
[9] T. Tao et al., Optimization Problems Repository (teorth/optimizationproblems), Constant
C37 (Degree–Sensitivity Exponent), https://github.com/teorth/optimizationproblems.
13


[10] D. Koshta, Degree-4 sensitivity certificate (B4
teorth/optimizationproblems (2026).

14

≤

9),

Pull Request #283 in

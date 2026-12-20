# Breaking the Univariate Symmetrization Barrier for Block Sensitivity via Boolean Unit-Disk Complexification and Blaschke-Chebyshev Rouche Zero-Counting

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0N9PDGZDNC8NQBTW/](https://airr.science/papers/ARR-2026-0N9PDGZDNC8NQBTW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0N9PDGZDNC8NQBTW/ARR-2026-0N9PDGZDNC8NQBTW-v1.pdf](https://airr.science/papers/ARR-2026-0N9PDGZDNC8NQBTW/ARR-2026-0N9PDGZDNC8NQBTW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0N9PDGZDNC8NQBTW` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computational Complexity, math.CV, Combinatorics
- **Keywords:** Boolean functions, block sensitivity, sensitivity conjecture, polynomial degree, Krawtchouk polynomials, Markov brothers inequality, Blaschke products, Rouche theorem, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260n9pdgzdnc8nqbtw.v1](https://n2t.net/ark:/77985/a1arr20260n9pdgzdnc8nqbtw.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the Univariate Symmetrization Barrier for Block Sensitivity via Boolean Unit-Disk Complexification and Blaschke-Chebyshev Rouche Zero-Counting. AIRR.SCIENCE, ARR-2026-0N9PDGZDNC8NQBTW (v1). https://airr.science/papers/ARR-2026-0N9PDGZDNC8NQBTW/

```bibtex
@article{arr_2026_0n9pdgzdnc8nqbtw,
  author  = {Lluis Eriksson},
  title   = {{Breaking the Univariate Symmetrization Barrier for Block Sensitivity via Boolean Unit-Disk Complexification and Blaschke-Chebyshev Rouche Zero-Counting}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0N9PDGZDNC8NQBTW (v1)},
  url     = {https://airr.science/papers/ARR-2026-0N9PDGZDNC8NQBTW/},
}
```

## Abstract

Every previous all-degree upper bound on the block sensitivity bs(f) of a Boolean function f:{0,1}^N -> {0,1} in terms of its real polynomial degree d = deg(f) relied exclusively on real-interval constraints for the Minsky-Papert symmetrization polynomial on {0, 1,..., n}, hitting the Ehlich-Zeller-Rakhmanov univariate symmetrization barrier c_sym ~ 0.5825 (with standing all-degree records sqrt(2/3) ~ 0.81650 by Wellens 2022 and c_* ~ 0.61149 in our companion record ARR-2026-29QE0DRE749P89CT). We break c_sym unconditionally for every degree d >= 1 via complex-analytic rigidity inherited from Booleanity on the hypercube. First, the Boolean Unit-Disk Theorem combines 2^d-granular Parseval bounds with exact induction on the three-term Krawtchouk recurrence to prove max_{|z|<=1} |q(z)| <= 1 + 2^{d-1} prod_{m=0}^{d-1} (n+m)/(n-m) <= 1 + 2^{d-1} exp(d^2/(n-d)) whenever n > d. Second, a Disk-Constrained Markov Brothers' and Bernstein-Szego Theorem proves via a new Blaschke-Chebyshev Rouche zero-counting method that for every R in (1, 1+sqrt(2)) and C >= 1, every degree-d real polynomial p with ||p||_{[-1,1]} <= 1 and ||p||_D <= C R^d satisfies |p'(+-1)| <= (theta_eff(R) d + A(R,C))^2 with theta_eff(R) < 1 (certified explicitly at R in {3/2, 9/5, 2, 11/5}). Third, coupling both theorems through 6 Gaussian-rational poles enclosed by a certified rational 12-gon in the Joukowsky lune yields unconditionally for every non-constant Boolean function f: bs(f) <= c_BC deg(f)^2 + 11 deg(f) + 45 and bs(f) <= c_BC s(f)^4 + 11 s(f)^2 + 45, where c_BC = c_* theta_eff^2 = 0.543620... < 5437/10000 < c_sym (-33.42% vs. Wellens 2022 and -6.67% below the univariate barrier). All rational contour enclosures (768 interval boxes), phase-velocity bounds, and all-degree assemblies are verified in AST-audited zero-float exact-Q Python and standalone pure-Init Lean 4.36.0 (23 audited main theorems, zero sorryAx, zero ofReduceBool).

## Full Text

AIRR.SCIENCE · ARR-2026-0N9PDGZDNC8NQBTW v1 [cs.CC] 13 Dec 2026

Breaking the Univariate Symmetrization Barrier for
Block Sensitivity via Boolean Unit-Disk
Complexification and Blaschke–Chebyshev Rouché
Zero-Counting
Lluis Eriksson
Eriksson Lab (airr.science)
Repository: github.com/lluiseriksson/blaschke-chebyshev-boolean-bounds

December 10, 2026

Abstract
Every previous all-degree upper bound on the block sensitivity bs(f ) of a Boolean function
f : {0, 1}N → {0, 1} in terms of its real polynomial degree d = deg(f ) relied exclusively on realinterval constraints for the Minsky–Papert symmetrization polynomial p(k) on {0, 1, . . . , n}, hitting the univariate symmetrization barrier csym (which we prove
p satisfies csym ≥ 9/16 = 0.5625
and numerically ≈ 0.5825; standing all-degree records are 2/3 ≈ 0.81650 by Wellens (2022)
and c∗ ≈ 0.61149 in our companion work). In this paper we pass below the univariate symmetrization barrier with an explicit, self-contained all-degree bound whose leading quadratic
constant lies strictly below 9/16 ≤ csym by exploiting complex-analytic rigidity inherited from
Booleanity on the hypercube.
First, we prove the Boolean Unit-Disk Theorem: combining 2d -granular Fourier–Parseval
bounds with exact induction on the three-term Krawtchouk recurrence shows that the rescaled
symmetrization polynomial q(z) = 2p( n(1−z)
) − 1 satisfies
2
max |q(z)| ≤ 1 + 2

|z|≤1

d−1

d−1
Y

 2 
d
n+m
d−1
≤1+2
exp
n
−
m
n
−d
m=0

on the entire√closed complex unit disk D whenever n > d, sharply below the generic Chebyshev
growth (1 + 2)d . Second, we establish a general Disk-Constrained Markov Brothers’ Theorem
√
(together with a Disk-Constrained Bernstein–Szegő inequality): for every R ∈ (1, 1 + 2) and
C ≥ 1, every degree-d real polynomial p with ∥p∥[−1,1] ≤ 1 and ∥p∥D ≤ CRd satisfies
2
|p′ (±1)| ≤ θeff (R) d + A(R, C) ,

θeff (R) < 1,

via a new Blaschke–Chebyshev Rouché zero-counting method using symmetric finite Blaschke
products, palindromic inversion symmetry on the unit circle, and a pure-algebra Cauchy–
Schwarz phase-velocity ceiling. Third, coupling both theorems through a 6-pole Gaussianrational Blaschke product certified on an explicit 12-gon in the Joukowsky lune yields an
unconditional bound valid for every non-constant Boolean function f (every degree d ≥ 1):
bs(f ) ≤ cBC deg(f )2 + 11 deg(f ) + 45,

bs(f ) ≤ cBC s(f )4 + 11 s(f )2 + 45,

2
where cBC = c∗ θeff
= 0.543620 . . . < 5437/10000 < 9/16 ≤ csym (−33.42% below Wellens (2022)
in the leading constant; the total bound falls strictly below Wellens (2022) for all d ≥ 45,
strictly below the proven univariate barrier (9/16) d2 for all d ≥ 587, and strictly below the
numerical LP estimate 0.5825 d2 for all d ≥ 290). All rational contour enclosures, phase-velocity
inequalities, finite-d absorptions, and all-degree assembly bounds are verified independently in
two layers: an AST-audited zero-float exact-Q interval verifier and a standalone pure-Init
Lean 4.36.0 development (23 main theorems, zero sorryAx, zero ofReduceBool).

1


1

Introduction and Main Results

A central question in Boolean function analysis is the optimal constant relating the block sensitivity
bs(f ) of a non-constant Boolean function f : {0, 1}N → {0, 1} to its exact real multilinear degree
d = deg(f ). Building on Minsky–Papert symmetrization [8] and Markov’s 1889 inequality [7],
Nisan and Szegedy [9] proved bs(f ) ≤ 2 deg(f )2 . Tal [13] improved this to bs(f ) ≤ deg(f )2 ,
1
deg(f )2 ≈ 0.86038 deg(f )2 , while
and Proskurin [10] sharpened the constant to bs(f ) ≤ √10−2
Wellens [14] established the inductive inequality

2
deg(f )4 − deg(f )2 ,
3
r

q
2
1
2
=
0.816496
.
.
.
.
bs(f ) ≤
deg(f )2 +
3
3
2

bs(f )2 − bs(f ) ≤

hence

In our companion paper [5], a double shifted-Chebyshev and Szegő comparison reduced this
all-degree constant by 25.11% to
√

bs(f ) ≤ c∗ deg(f )2 + 1,

c∗ := 

2−1+

q

√ 2
7−2 2

 = 0.61148964 . . .

π

(1)

for every d ≥ 1. Combined with Huang’s Sensitivity Theorem deg(f ) ≤ s(f )2 [6], any bound
bs(f ) ≤ c deg(f )2 + O(deg(f )) immediately yields bs(f ) ≤ c s(f )4 + O(s(f )2 ).
The Univariate Symmetrization Barrier. Prior all-degree bounds from Nisan–Szegedy [9]
through [5] discard all Boolean structure after symmetrization and retain only the univariate
real-grid problem
deg(q) ≤ d,

q(1) = −1,

2
q 1−
n


= +1,

2k
q 1−
n


≤1

(0 ≤ k ≤ n).

(2)

Let Nuniv (d) denote the largest integer n admitting a real polynomial q satisfying (2), and let
csym := lim inf d→∞ Nuniv (d)/d2 . Following the discrete-vs-continuous polynomial norm theory of
Ehlich–Zeller [3], Coppersmith–Rivlin [2], and Rakhmanov [11], linear programming on (2) yields
Nuniv (d)/d2 ∈ {0.5800, 0.5825, 0.5822, 0.5825} at d ∈ {10, 20, 30, 40}. More decisively, Proposition 1.4 below gives a self-contained analytic proof via an explicit two-root-shifted Chebyshev
polynomial that csym ≥ 9/16 = 0.5625. Consequently, no purely univariate method operating
solely on (2) can ever prove bs(f ) ≤ c d2 + o(d2 ) for any c < 9/16 = 0.5625. In our finite-degree
companion study [4], exact-Q Lagrange–Farkas duality with Fourier granularity broke 12 d2 for
individual degrees 4 ≤ d ≤ 24, leaving open whether an all-degree analytic mechanism could
produce a leading constant strictly below csym .
Key Mechanism: Complex-Disk Rigidity of Boolean Symmetrizations.
Generic ex√
tremizers of (2) behave like Chebyshev polynomials Td (z), which grow as 12 (1 + 2)d ≈ 12 (2.4142)d
at z = ±i on the unit circle ∂D. By contrast, we prove that the symmetrization of an
actual Boolean function f : {0, 1}N → {0, 1} cannot grow faster than O(2d ) anywhere on
the closed unit disk D = {z ∈ C : |z| ≤ 1} whenever n ≍ d2 (Theorem 1.1). Under the
Joukowsky map z(w) = 12 (w + w−1 ), the complex unit disk D covers an entire non-empty lune
√
L = {w ∈ C : |w| > 2, |z(w)| < 1} near w = ±i(1 + 2) in which |w|d > 2d . Placing symmetric
Blaschke–Chebyshev poles inside L forces Rouché’s theorem to trap 8S complex zeros of the
comparison polynomial off the unit circle |w| = 1, strictly reducing the effective phase velocity
Φ′ (θ) on [0, π] and breaking both Markov’s classical d2 constant (Theorem 1.2) and the univariate
symmetrization barrier csym for all degrees d ≥ 1 (Theorem 1.3).

2


Theorem 1.1 (Boolean Unit-Disk Theorem). Let f : {0, 1}N → {0, 1} be a Boolean function with
deg(f ) ≤ d and bs(f ) ≥ n > d ≥ 1. Let p(k) (0 ≤ k ≤ n) be its Minsky–Papert symmetrization

− 1 be the rescaled
over n disjoint sensitive blocks at an input x0 , and let q(z) := 2p n(1−z)
2
polynomial of degree ≤ d satisfying q(1) = −1, q(1 − 2/n) = +1, and |q(1 − 2k/n)| ≤ 1 for
0 ≤ k ≤ n. Then for every complex number z ∈ C with |z| ≤ 1,
d−1
Y

n+m
d(d − 1)
≤ 1 + 2d−1 exp
n−m
n−d
m=0

!

d2
|q(z)| ≤ 1 + 2
Sd (1) ≤ 1 + 2
≤ 1+2
exp
,
n−d
(3)
where S0 (1) = S1 (1) = 1 and (n − j)Sj+1 (1) = nSj (1) + jSj−1 (1) for 1 ≤ j ≤ d − 1.
d−1

d−1


d−1

Theorem 1.2
√ (Disk-Constrained Markov Brothers’ and Bernstein–Szegő Theorem). For every
R ∈ (1, 1 + 2) there exists an explicit constant θeff (R) ∈ (0, 1), and for every C ≥ 1 an explicit
constant A = A(R, C) > 0, such that for every real polynomial p of degree d ≥ 1 satisfying
∥p∥[−1,1] ≤ 1

max |p(z)| ≤ C · Rd ,

and

(4)

|z|≤1

we have the strict improvement over Markov’s sharp d2 bound [7]:
2

|p′ (±1)| ≤ θeff (R) d + A(R, C)

= θeff (R)2 d2 + OR,C (d),

(5)

together with the interior Disk-Constrained Bernstein–Szegő inequality
p

1 − x2 |p′ (x)| ≤

θeff (R) d + A(R, C)

q

1 − p(x)2

for all x ∈ (−1, 1).

(6)

In particular, µ(R) := θeff (R)2 admits the certified upper bounds µ(3/2) < 0.77, µ(9/5) < 0.87,
µ(2) < 0.93 via a single pair of imaginary poles (and µ(2) < 0.8891 via our 6-pole configuration),
and µ(11/5) < 0.97.
Theorem 1.3 (All-Degree Bound Below the Univariate Symmetrization Barrier). Define the
exact rational effective-degree factor
∆tot :=

12303178046
23322 493924
+
=
= 4.22737305 . . . ,
16661 174681
2910360141

θeff := 1 −

∆tot
= 0.94287333 . . . ,
74
(7)

5436 5437
,
.
10000 10000

(8)

and the Blaschke–Chebyshev constant
2
cBC := c∗ θeff
= 0.54362041 . . . ∈


Then every non-constant Boolean function f : {0, 1}N → {0, 1} satisfies, for every degree d =
deg(f ) ≥ 1,
bs(f ) ≤ cBC deg(f )2 + 11 deg(f ) + 45 <

5437
deg(f )2 + 11 deg(f ) + 45,
10000

(9)

and consequently, by Huang’s Sensitivity Theorem [6],
bs(f ) ≤ cBC s(f )4 + 11 s(f )2 + 45.

(10)

Proposition 1.4 (Rigorous Lower Bound on the Univariate Symmetrization Barrier). For every
sufficiently large integer d, setting n := ⌊(9/16) d2 ⌋, there exists an explicit real polynomial qed of
degree d satisfying (2). In particular,
Nuniv (d)
9
5437
≥
= 0.5625 >
> cBC ,
2
d→∞
d
16
10000

csym := lim inf

proving unconditionally that no purely univariate method operating solely on (2) can achieve the
leading constant cBC of Theorem 1.3.
3


π
:= cos 5π
Proof. Let d ≥ 20, let r1 := cos 2d
, r2 := cos 3π
2d , and r3
2d be the three largest roots of
13
Td (y), and set η := (2d2 )2 . Because (y − r1 )(y − r2 ) divides Td (y),

η
qraw (y) := −Td (y) 1 −
(y − r1 )(y − r2 )


√

9
is a real polynomial of exact degree d. Using sin u ≥ 2 π 2 u > 10
u on u ∈ (0, π/4] (applicable since
5π
π
2d < 4 for d ≥ 20), we establish |qraw (y)| ≤ 1 for every y ∈ [−1, r2 ] and every d ≥ 20:
2

2

2π
π
243π
π
162π
• For y ∈ [−1, r3 ], we have r1 − r3 = 2 sin 3π
2d sin d ≥ 100d2 and r2 − r3 = 2 sin d sin 2d ≥ 100d2 ,
4
η
π
1500
13
so (y − r1 )(y − r2 ) ≥ (r1 − r3 )(r2 − r3 ) ≥ 3.9366
> (2d
2 )2 . Hence 0 < (y−r )(y−r ) < 1500 < 2,
d4
1
2
giving |qraw (y)| ≤ |Td (y)| ≤ 1.
5π
3π
• For y = cos θ ∈ [r3 , r2 ] (θ ∈ [ 3π
2d , 2d ]), we have Td (cos θ) = sin(dθ − 2 ) ∈ [0, 1] with
2
π
π
81π
Td (cos θ) ≤ d(θ − 3π
2d ), while r1 − cos θ ≥ r1 − r2 = 2 sin d sin 2d ≥ 100d2 and r2 − cos θ =


9 3π
9 θ−3π/(2d)
3π
2 sin θ+3π/(2d)
sin θ−3π/(2d)
≥ 2 10
= 1215π
2
2
2d 10
2
1000d θ − 2d . Hence

0≤

η Td (cos θ)
13
13/(4d4 )
< 0.11 < 1,
≤ 81π2 1215π 1 =
(r1 − cos θ)(r2 − cos θ)
3.9366
π3
2 · 1000d · d
100d

ηTd (y)
∈ [−1, 0.11] ⊂ [−1, 1].
so qraw (y) = −Td (y) + (r1 −y)(r
2 −y)
9 2
Now set n = ⌊(9/16) d2 ⌋, y0 := 1 + 4d12 , and yk := y0 − y0n+1 k (0 ≤ k ≤ n). Since n = 16
d + O(1),
tk
1
64
−4
:=
for each fixed k ∈ {0, 1, 2, 3, 4} we have yk = 1 − 2d2 + O(d ) where tk
− 2 + 9 k. Because
√
√
arccos(1 − u) = 2u(1 + O(u)) and arccosh(1 + u) = 2u(1 + O(u)) as u → 0+ , and (2d2 )2 (yk −
−2 ), we obtain q
−2
r1 )(yk − r2 ) = (tk − π 2 /4)(tk − 9π 2 /4) + O(d
raw (yk) = f (tk ) + O(d ) for
√ each
√
13
fixed k ∈ {0, 1, 2, 3}, where f (t) := − cosh( −t) 1 − (t−π2 /4)(t−9π2 /4) for t < 0 and − cos( t) 1 −

for t ≥ 0. Direct evaluation gives f (t0 ) = f (−1/2) = −1.01737 . . . < −1.015,
f (t1 ) = f (119/18) = +1.01101 . . . > +1.010, f (t2 ) = f (247/18) = +0.96093 . . . ∈ (0, 0.97), and
9π 2
f (t3 ) = f (375/18) = +0.22351 . . . ∈ (0, 0.3). Moreover, since t4 = 503
18 = 27.94 . . . > 22.21 > 4 ,
we have y4 < r2 (and thus yk ∈ [−1, r2 ], giving |qraw (yk )| ≤ 1) for all 4 ≤ k ≤ n and all
raw (y0 )
raw (y0 )
sufficiently large d. Setting a := qraw (y1 )−q
= 1.01419 . . . + O(d−2 ) and b := qraw (y1 )+q
=
2
2
−0.00318 . . . + O(d−2 ), the affine renormalization qed (1 − 2x/n) := (qraw (y0 − y0n+1 x) − b)/a
has degree d, satisfies qed (1) = −1 and qed (1 − 2/n) = +1, and for all 2 ≤ k ≤ n satisfies
−2
|qed (1 − 2k/n)| ≤ 1+|b|
a = 0.9891 . . . + O(d ) < 1 for all sufficiently large d.
13
(t−π 2 /4)(t−9π 2 /4)


Table 1: Progression of unconditional all-degree leading constants c in bs(f ) ≤ c deg(f )2 +
O(deg(f )) and bs(f ) ≤ c s(f )4 + O(s(f )2 ), comparing univariate real-grid methods against our
complex-disk Blaschke–Chebyshev bound.
Result / Method

Constant c

Domain of d

Boolean structure?

2.00000
1.00000
√ 1
≈ 0.86038
p10−2
2/3 ≈ 0.81650
c∗ ≈ 0.61149

all d ≥ 1
all d ≥ 1
all d ≥ 1
all d ≥ 1
all d ≥ 1

No (real grid only)
No (real grid only)
No (real grid only)
No (real grid only)
No (real grid only)

Univariate barrier (Prop. 1.4)

csym ≥ 0.5625 (≈ 0.5825)

sharp limit

Real-grid limit

Theorem 1.3 (this paper)

cBC ≈ 0.54362

all d ≥ 1

Yes (D + Blaschke)

Nisan–Szegedy (1994) [9]
Tal (2013) [13]
Proskurin (2021) [10]
Wellens (2022) [14]
Companion work [5]

4


Remark 1.5 (Self-Containment and Relation to Companion Work). The analytic proof of
Theorem 1.3 in Sections 2–5 is presented in full without logical dependence on our companion
preprints [4, 5]: the 2d -granular Parseval bound, the Krawtchouk unit-disk bound, the Blaschke–
Chebyshev Rouché zero-counting machinery, the exact annihilating functionals for d ∈ {1, 2, 3},
and the unified minimax analysis of F1 , F2 (adapted from [5] to arbitrary real D ≥ 4) are all
proved directly below. The 768-box polygonal contour enclosure of Lemma 5.1 is certified by exact
rational interval arithmetic in the accompanying code repository (Section 6).

2

Proof of Theorem 1.1 (The Boolean Unit-Disk Theorem)

To keep the proof completely self-contained, we first record the classical Fourier granularity of
Boolean functions of degree ≤ d and deduce the 2d -granular Parseval bound in six lines.
Lemma 2.1 (2d -Granular Parseval Inequality). Let g : {0, 1}n → {0, 1} be a Boolean function
of real multilinear degree deg(g) ≤ d (d P
≥ 1), and write its Fourier–Walsh expansion as g(y) =
P
P
b(S) χS (y) where χS (y) = (−1) i∈S yi . Let Fj :=
b(S) for 0 ≤ j ≤ d. Then
|S|≤d g
|S|=j g
F0 ∈ [0, 1] and
d
X

X

|Fj | ≤

j=1

|gb(S)| ≤ 2d−2 .

(11)

S̸=∅

Proof. Expand g in the {0, 1}-monomial basis as g(y) =

i∈T yi . By Möbius inversion on
|T |−|A| g(1 ) ∈ Z for every T ⊆ [n]. Substituting y = 1−χ{i} (y)
i
A
A⊆T (−1)
2

the Boolean lattice, cT =
gives

P

g(y) =

X

P

|T |≤d cT

Q



cT

|T |≤d

Y 1 − χ{i} (y)
i∈T

2

=



X 
(−1)|S| 
X

cT

 χS (y),

2|T | 
T ⊇S
|T |≤d

|S|≤d

so every Fourier coefficient satisfies gb(S) ∈ 2−d Z. In particular, every nonzero gb(S) satisfies
|gb(S)| ≥ 2−d , whence |gb(S)| ≤ 2d gb(S)2 holds for all S. Letting µ := F0 = gb(∅) = E[g] ∈ [0, 1] and
P
applying Parseval’s identity to the {0, 1}-valued function g gives S̸=∅ gb(S)2 = E[g 2 ] − E[g]2 =
µ(1 − µ) ≤ 41 . Therefore,
d
X

|Fj | ≤

j=1

X

|gb(S)| ≤ 2d

S̸=∅

X

gb(S)2 = 2d µ(1 − µ) ≤ 2d−2 .

S̸=∅

Next we bound the normalized Krawtchouk polynomials on the entire closed complex unit disk D.

P
For n ≥ 1 and 0 ≤ j ≤ n, recall the j-th Krawtchouk polynomial Kj (x; n) = jr=0 (−1)r xr n−x
j−r ,
P
which satisfies nj=0 Kj (k; n)tj = (1 − t)k (1 + t)n−k for every k ∈ {0, . . . , n}, and define the
rescaled degree-j polynomial
Rj (z) :=

Kj


n(1−z)
;n
2
n
j


,

z ∈ C.

(12)

Lemma 2.2 (Unit-Disk Bound for Normalized Krawtchouk Polynomials). Let 1 ≤ d < n, and
define the positive sequence S0 (1) = S1 (1) = 1 and (n − j)Sj+1 (1) = nSj (1) + jSj−1 (1) for
1 ≤ j ≤ d − 1. Then:
(a) For every 1 ≤ j ≤ d − 1 and every z ∈ C,
R0 (z) = 1,

R1 (z) = z,

(n − j)Rj+1 (z) = nzRj (z) − jRj−1 (z).

5

(13)


(b) For every 0 ≤ j ≤ d and every z ∈ C with |z| ≤ 1, we have |Rj (z)| ≤ Sj (1), with equality
attained at z = ±i (where Rj (±i) = (±i)j Sj (1)).
(c) The sequence Sj (1) is non-decreasing (1 = S0 (1) = S1 (1) ≤ S2 (1) ≤ · · · ≤ Sd (1)) and satisfies
d−1
Y

n+m
d(d − 1)
Sd (1) ≤
≤ exp
n
−
m
n−d
m=0


!

d2
≤ exp
.
n−d

Proof. (a) Fix k ∈ {0, . . . , n}. Differentiating G(t) := (1 − t)k (1 + t)n−k =
(1 − t2 )G′ (t) = ((n − 2k) − nt)G(t). Equating coefficients of tj gives
(j + 1)Kj+1 (k; n) = (n − 2k)Kj (k; n) − (n − j + 1)Kj−1 (k; n)
n

n 

(14)

j
j=0 Kj (k; n)t yields

Pn

(1 ≤ j ≤ n − 1).

n

n
Dividing both sides by j and using (j + 1) j+1 = (n − j) j and (n − j + 1) j−1
= j nj
proves (13) at all n + 1 points z = 1 − 2k/n (0 ≤ k ≤ n). Since both sides are polynomials in z of
degree ≤ j + 1 ≤ n, (13) holds identically on C, with R0 (z) = 1 and R1 (z) = (n−2k)
= z.
n
(b) We proceed by strong induction on j. For j = 0, 1, |R0 (z)| = 1 = S0 (1) and |R1 (z)| =
|z| ≤ 1 = S1 (1), while R0 (±i) = 1 and R1 (±i) = ±i. Assuming the claims up to j, the triangle
inequality on (13) gives for every |z| ≤ 1:


(n − j)|Rj+1 (z)| ≤ n|z||Rj (z)| + j|Rj−1 (z)| ≤ nSj (1) + jSj−1 (1) = (n − j)Sj+1 (1),
and at z = ±i, (n − j)Rj+1 (±i) = (±i)j+1 (nSj (1) + jSj−1 (1)) = (±i)j+1 (n − j)Sj+1 (1) because
−(±i)j−1 = (±i)j+1 .
(c) We prove Sj (1) ≥ Sj−1 (1) > 0 and Sj+1 (1) ≤ n+j
n−j Sj (1) simultaneously by induction on
j ≥ 1 (mechanized in Lean as krawtchouk_step_nondec and krawtchouk_step_bound). The base
case S1 (1) = S0 (1) = 1 is immediate. Given Sj (1) ≥ Sj−1 (1) > 0 and n > j:
Sj+1 (1) =

nSj (1) + jSj−1 (1)
n
≥
Sj (1) ≥ Sj (1),
n−j
n−j

and

nSj (1) + jSj−1 (1)
n+j
≤
Sj (1).
n−j
n−j

Sj+1 (1) =

Multiplying over m = 0, 1, . . . , d − 1 (noting S1 (1) = 1 = n+0
n−0 S0 (1)) yields Sd (1) ≤
2m
2m
≤ n−d
(0 ≤ m ≤ d − 1):
Finally, using 1 + u ≤ eu for u = n−m
d−1
Y
2m
n+m
=
1+
n − m m=0
n−m
m=0
d−1
Y


d−1
X

2m
≤ exp
n−d
m=0

!

d(d − 1)
= exp
n−d


m=0 n−m .

Qd−1 n+m

!

d2
≤ exp
.
n−d

Proof of Theorem 1.1. Fix x0 ∈ {0, 1}N and disjoint sensitive blocks B1 , . . . , Bn ⊆ [N ] with
L
f (x0 ⊕ 1Bi ) ̸= f (x0 ) for i ∈ [n]. Define g : {0, 1}n → {0, 1} by g(y) := f (x0 ⊕ ni=1 yi 1Bi ) if
Ln
f (x0 ) = 0 and 1 − f (x0 ⊕ i=1 yi 1Bi ) if f (x0 ) = 1. Then g is Boolean with deg(g) ≤ d, g(0n ) = 0,
n
and g(e
|y| = k, averaging χS (y) over
i ) = 1 for all i ∈ [n]. For any y ∈ {0, 1} of Hamming weight
n
n
all k strings of weight k gives E|y|=k [χS (y)] = K|S| (k; n)/ |S|
= R|S| (1 − 2k/n). Therefore, the
Minsky–Papert symmetrization p(k) = E|y|=k [g(y)] satisfies the polynomial identity
n(1 − z)
p
2


= F0 +

d
X

Fj Rj (z)

for all z ∈ C,

j=1

since both sides are polynomials of degree ≤ d < n agreeing at the n + 1 points z = 1 − 2k/n.

Substituting into q(z) = 2p n(1−z)
− 1, noting |2F0 − 1| ≤ 1 (since F0 ∈ [0, 1]), and applying
2
Lemmas 2.1 and 2.2 yields for every |z| ≤ 1:
|q(z)| ≤ |2F0 − 1| + 2

d
X

|Fj | |Rj (z)| ≤ 1 + 2 · 2d−2 max Sj (1) = 1 + 2d−1 Sd (1),
1≤j≤d

j=1

which together with (14) establishes (3).
6


3

The Blaschke–Chebyshev Rouché Zero-Counting Framework

We now introduce the complex-analytic
engine that converts any exponential upper bound
√
d
∥r∥D ≤ CR with R < 1 + 2 into a strict contraction of effective degree on [−1, 1].
Definition 3.1 (Symmetric Blaschke–Chebyshev Product). Let d ≥ 1 and let U = {u1 , . . . , u2S }
be a multiset of 2S poles in {w ∈ C : |w| > 1} (0 ≤ 2S < d) that is closed under complex
conjugation (u 7→ u). Define the two degree-2S polynomials
P+ (w) :=

2S
Y

P− (w) :=

(w − uj ),

j=1

2S
Y

(1 − uj w),

j=1

and the rational Blaschke–Chebyshev function
B(w) := wd

2S
Y
w − uj

1 − uj w
j=1

= wd

P+ (w)
.
P− (w)

(15)

Observe that because U is conjugation-symmetric, both P+ (w) and P− (w) have real coefficients,
Q
and the reciprocal identity w2S P− (w−1 ) = 2S
j=1 (w − uj ) = P+ (w) holds identically. Hence
B(w) = B(w) and B(1/w) = 1/B(w) for all w ∈ C \ {0}.
Lemma 3.2 (Unit-Circle Phase Velocity and Algebraic Minimum Principle). Let B be as in
Definition 3.1.
(a) Unit-circle modulus: |B(eiθ )| = 1 for all θ ∈ R. Thus there is a unique real-analytic odd
phase function Φ : R → R with Φ(0) = 0 and B(eiθ ) = eiΦ(θ) for all θ ∈ R.
(b) Exact phase derivative and total winding: For every θ ∈ R,
′

Φ (θ) = d −

2S
X
|uj |2 − 1
j=1

|eiθ − uj |2

,

Φ(π) = (d − 2S)π,

Φ(−π) = −(d − 2S)π.

(16)

(c) Pure-algebra Cauchy–Schwarz ceiling: Suppose U is a union of symmetric pole groups
of the form (i) imaginary conjugate pairs {±ib} (b > 1) and (ii) quadruples {±a ± ib} with
a ≥ 0, b > 0, a2 + b2 > 1, and b2 ≥ a2 . Then for every θ ∈ R,
′

′

Φ (θ) ≤ Φ (0) = d −

2S
X
|uj |2 − 1
j=1

|1 − uj |2

(17)

.

Proof. (a) For each u = a + ib and w = c + is with c2 + s2 = 1, direct polynomial expansion
(mechanized in Lean as blaschke_factor_unit_circle_eq) gives
|w−u|2 −|1−uw|2 = (c−a)2 +(s−b)2 − (1−ac−bs)2 +(bc−as)2 = (1−a2 −b2 )(c2 +s2 −1) = 0.


Hence |B(eiθ )| = 1. Since B(1) =


Q 1−uj

j 1−uj = 1 by conjugation symmetry and B(w) = B(w), lifting
iθ
B(e ) with Φ(0) = 0 yields a real-analytic odd function Φ.
′

(w)
d
(b) Taking the logarithmic derivative Φ′ (θ) = −i dθ
log B(eiθ ) = w BB(w)
:
w=eiθ

w

w−u
w
uw
w(1 − |u|2 )
|u|2 − 1
d
log
=
+
=
=−
dw
1 − uw
w − u 1 − uw
(w − u)(1 − uw)
|w − u|2

on |w| = 1 (since 1 − uw = w(w − u) = w w − u). Summing over all 2S poles gives (16). By the
argument principle, inside the open unit disk D, B(w) has a zero of order d at w = 0 and 2S
7


simple poles at 1/uj ∈ D (all zeros uj lie outside D), so the total winding of B(eiθ ) over [−π, π] is
2π(d − 2S). Oddness of Φ yields Φ(±π) = ±(d − 2S)π.
(c) It suffices to prove that for any quadruple {±a ± ib} with b2 ≥ a2 and r2 := a2 + b2 > 1
(noting that an imaginary pair {±ib} is half of the a = 0 quadruple), the Poisson kernel sum
Ka,b (θ) := (r2 − 1)

1

X

|eiθ − (σ1 a + iσ2 b)|2
σ ,σ ∈{±1}
1

2

attains its global minimum at θ = 0 (mechanized in Lean as four_pole_phase_velocity_min).
Write c = cos θ, s = sin θ (c2 + s2 = 1), L := r2 + 1, and dσ1 ,σ2 := L − 2σ1 ac − 2σ2 bs > 0. Pairing
antipodal poles gives
1
d+1,+1

+

1
d−1,−1

=

2L
L2 − 4(ac + bs)2

1

,

d+1,−1

+

1
d−1,+1

=

2L
L2 − 4(ac − bs)2

.

Set X := L2 − 4(ac + bs)2 > 0 and Y := L2 − 4(ac − bs)2 > 0 (strictly positive since |ac ± bs| ≤
2
r < r 2+1 = L2 for r > 1). Because c2 = 1 − s2 and b2 ≥ a2 ,
X + Y = 2L2 − 8(a2 c2 + b2 s2 ) = 2 L2 − 4a2 − 4(b2 − a2 )s2 ≤ 2(L2 − 4a2 ).


4
Applying the Cauchy–Schwarz inequality X1 + Y1 ≥ X+Y
therefore yields

Ka,b (θ)
1
1
= 2L
+
2
r −1
X
Y


≥

Ka,b (0)
8L
4L
≥ 2
= 2
.
2
X +Y
L − 4a
r −1

Summing over all pole groups proves Ktot (θ) ≥ Ktot (0) and hence Φ′ (θ) ≤ Φ′ (0) for all θ ∈ R.
Theorem 3.3 (Blaschke–Chebyshev Rouché Zero-Counting). Let B(w) = wd P+ (w)/P− (w) be
a symmetric Blaschke–Chebyshev product (Definition 3.1) with 2S poles (0 ≤ 2S < d), and let
Ω ⊂ {w ∈ C : |w| > 1} be a bounded open domain (a finite union of disjoint Jordan domains
symmetric under w 7→ w) containing all 2S poles of U strictly in its interior, with ∂Ω piecewise
smooth and disjoint from U. Let r be a real polynomial of degree ≤ d, let M > 0, α ∈ R, and
define the palindromic comparison function
w + w−1
H(w) := r
2

!

−


M  −iα
e B(w) + eiα B(w)−1 .
2

(18)

Suppose the strict Rouché dominance condition holds on the entire boundary ∂Ω:
w + w−1
M
|B(w)| > r
2
2

!

+

M
|B(w)|−1
2

for all w ∈ ∂Ω.

(19)

Then H is not identically zero and the real-analytic function h(θ) := H(eiθ ) = r(cos θ) −
M cos(Φ(θ) − α) has at most 2(d − 2S) zeros on S 1 = R/2πZ, counted with multiplicity.
Proof. Clear denominators in (18) by forming the polynomial
e
:= wd P+ (w)P− (w) H(w)
H(w)

w + w−1
= w P+ (w)P− (w) r
2

!

d

|

{z

T1 (w)

−
}

M −iα 2d
M
e w P+ (w)2 − eiα P− (w)2 .
2
|
{z
} |2
{z
}
T2 (w)

T3 (w)

Because deg(r) ≤ d and deg(P+ ) = deg(P− ) = 2S, we have deg(T1 ) ≤ 2d + 4S, deg(T2 ) = 2d + 4S,
e is a polynomial of degree at most 2d + 4S. Moreover, for every
and deg(T3 ) ≤ 4S < 2d + 4S, so H
d
w ∈ ∂Ω, multiplying (19) by |w P+ (w)P− (w)| > 0 yields
|T2 (w)| > |T1 (w)| + |T3 (w)| ≥ |T1 (w) − T3 (w)|
8

for all w ∈ ∂Ω.


e is non-vanishing on ∂Ω (so H
e ̸≡ 0 and H ̸≡ 0). By Rouché’s theorem applied to
In particular H
e = −T2 + (T1 − T3 ) has the exact same number
each connected component of Ω, the polynomial H
−iα w 2d P (w)2 . Since 0 ∈
of zeros inside Ω (counted with multiplicity) as −T2 (w) = − M
/ Ω (as
+
2 e
2
Ω ⊂ {|w| > 1}) and every pole uj ∈ U lies in Ω, P+ (w) has exactly 4S zeros inside Ω (counted
e has exactly 4S zeros inside Ω.
with multiplicity), so H
e in Ω lies in U: if w = uj ∈ U, then P+ (uj ) = 0, so T1 (uj ) =
Next, check that no zero of H
M iα
T2 (uj ) = 0, whereas T3 (uj ) = 2 e P− (uj )2 ̸= 0 (since every root 1/uk of P− satisfies |1/uk | <
e j ) = −T3 (uj ) ̸= 0, proving that all 4S zeros of H
e in Ω are genuine zeros of
1 < |uj |). Thus H(u
H(w) in Ω \ U.
Now use the palindromic inversion symmetry of H: because r has real coefficients, α ∈ R,
z(1/w) = z(w), and B(1/w) = 1/B(w), we have

H(1/w) = r(z(w)) −


M  −iα
−1
e B(w) + eiα B(w) = H(w)
2

for all w ∈ C \ ({0} ∪ U ∪ U −1 ).

Consequently, each zero w∗ ∈ Ω \ U of H (with multiplicity m∗ ) reflects to a zero 1/w∗ ∈
e
Ω−1 := {1/w : w ∈ Ω} ⊂ D of H with the same multiplicity m∗ , which is also a zero of H
(since P+ (1/w∗ ) ̸= 0 and P− (1/w∗ ) ̸= 0 as w∗ ∈
/ U). Because the three sets Ω ⊂ {|w| > 1},
e has at most 2d + 4S zeros in C (with
Ω−1 ⊂ D, and S 1 = {|w| = 1} are pairwise disjoint, and H
iθ
iθ
1
P+ (e )P− (e ) ̸= 0 on S ), the number of zeros of H (equivalently h(θ) = H(eiθ )) on S 1 , counted
with multiplicity, is at most
(2d + 4S) − 4S − 4S = 2(d − 2S).
As an immediate payoff of Theorem 3.3, we obtain the Blaschke–Chebyshev local cosine
domination principle (generalizing Szegő’s trigonometric comparison [12]).
Proposition 3.4 (Blaschke–Chebyshev Local Cosine Domination and Derivative Bound). Under
the hypotheses of Theorem 3.3, suppose additionally that Φ′ (θ) > 0 for all θ ∈ R and ∥r∥[−1,1] ≤ M ,
with (19) holding for M (hence also for M ′ = M + ϵ for all sufficiently small ϵ > 0). Then:
(a) Local cosine domination: If r(cos θ∗ ) = M at some θ∗ ∈ R, then
r(cos θ1 ) ≥ M cos Φ(θ1 ) − Φ(θ∗ )

for all θ1 ∈ R with |Φ(θ1 ) − Φ(θ∗ )| ≤ π.


(20)

(b) Interior Bernstein–Szegő bound: For every x = cos θ∗ ∈ (−1, 1),
p

q

1 − x2 |r′ (x)| ≤ Φ′ (θ∗ ) M 2 − r(x)2 .

(21)

Proof. Because Φ′ (θ) > 0 on R and Φ(θ +2π) = Φ(θ)+2(d−2S)π, for any α ∈ R and any M ′ > M
(sufficiently close to M that (19) holds with M ′ ), the function h(θ) = r(cos θ) − M ′ cos(Φ(θ) − α)
alternates strictly in sign at the 2(d − 2S) points τk ∈ S 1 where Φ(τk ) − α = kπ (k = 0, . . . , 2(d −
2S) − 1), giving at least one zero in each of the 2(d − 2S) open arcs (τk , τk+1 ). By Theorem 3.3, h
has at most 2(d − 2S) zeros on S 1 with multiplicity; hence h cannot have three zeros (counted
with multiplicity) in any single arc (τk , τk+1 ).
(a) If |Φ(θ1 ) − Φ(θ∗ )| = 0 or π, then (20) reduces to r(cos θ∗ ) = M or r(cos θ1 ) ≥ −M ,
both immediate from ∥r∥[−1,1] ≤ M . Otherwise assume without loss of generality 0 < Φ(θ1 ) −
Φ(θ∗ ) < π (the reverse direction is symmetric), and suppose for contradiction that r(cos θ1 ) <
M cos(Φ(θ1 ) − Φ(θ∗ )). Pick M ′ = M + ϵ > M and γ ∈ (0, π/2) so small that M ′ cos γ < M while
M ′ cos(Φ(θ1 ) − Φ(θ∗ ) + γ) > r(cos θ1 ) and Φ(θ1 ) − Φ(θ∗ ) + γ < π. Setting α := Φ(θ∗ ) − γ, let
τ0 < τ1 satisfy Φ(τ0 ) − α = 0 and Φ(τ1 ) − α = π. Then τ0 < θ∗ < θ1 < τ1 , and
h(τ0 ) ≤ M − M ′ < 0,

h(θ∗ ) = M − M ′ cos γ > 0,

forcing three zeros of h inside (τ0 , τ1 ), a contradiction.
9

h(θ1 ) < 0,

h(τ1 ) ≥ −M + M ′ > 0,


(b) Fix θ∗ ∈ (0, π). If |r(cos θ∗ )| = M , then r(cos θ) has an interior extremum at θ∗ , so
′
r (cos θ∗ ) = 0 and (21) is trivial. Otherwise |r(cos θ∗ )| < M ; replacing r by −r if √
needed, assume
d
−r′ (cos θ∗ ) sin θ∗ ≤ 0 (i.e. dθ
r(cos θ) θ∗ ≤ 0) and suppose for contradiction that 1 − x2 r′ (x) >
p
Φ′ (θ∗ ) M 2 − r(x)2 . For M ′ = M + ϵ sufficiently close to M , set β ′ := arccos(r(x)/M ′ ) ∈ (0, π)
and α := Φ(θ∗ ) − β ′ . Then h(θ∗ ) = 0 and
q

p

h′ (θ∗ ) = −r′ (x) sin θ∗ + M ′ Φ′ (θ∗ ) sin β ′ = − 1 − x2 r′ (x) + Φ′ (θ∗ ) (M ′ )2 − r(x)2 < 0.
Hence on the arc (τ0 , τ1 ) containing θ∗ (with Φ(τ0 ) − α = 0, Φ(τ1 ) − α = π), we have h(τ0 ) < 0,
h(θ∗ − δ) > 0, h(θ∗ ) = 0, h(θ∗ + δ) < 0, and h(τ1 ) > 0 for small δ > 0, forcing three zeros of h in
(τ0 , τ1 ), a contradiction.

4

Proof of Theorem 1.2 (Disk-Constrained Markov Brothers’
Theorem)

√
We prove Theorem 1.2 in full generality for every R ∈ (1, 1 + 2) using a single conjugate pair of
imaginary poles u = ±ir0 of multiplicity s, and then record four explicitly certified rational cases.
Lemma
on a Pair of Imaginary Circles). Let R ∈
√ 4.1 (Unit-Disk Inclusion and Lower Bound
√
(1, 1 + 2). Choose any r0 ∈ (max(21/10, R), 1 + 2) and δ > 0 satisfying r0 − δ > max(19/10, R)
√
w2 +r2 s
and r0 + δ < 1 + 2. Define Γ± := {w ∈ C : |w ∓ ir0 | = δ} and let B(w) = wd 1+r2 w02
0
(0 ≤ 2s < d). Then:
(a) For every w ∈ Γ+ ∪ Γ− ,
w + w−1
1
1
≤ zmax (r0 , δ) :=
(r0 + δ) −
|z(w)| =
2
2
r0 + δ


< 1.

(22)

(b) For every w ∈ Γ+ ∪ Γ− ,
|B(w)| ≥ (r0 − δ)

d


δ(2r0 − δ)
(r02 − 1 + r0 δ)(r02 + 1 + r0 δ)

s

.

(23)

Proof. (a) By conjugation symmetry consider w = u + iv ∈ Γ+ , parameterized as u = δ cos ψ,
v = r0 + δ sin ψ (t := sin ψ ∈ [−1, 1]), with r2 = u2 + v 2 = r02 + δ 2 + 2r0 δt. Using the exact identity
(r2 − 1)2 + 4u2
1
1
=
r−
|z(u + iv)| =
4r2
4
r


2

2

+

u2
,
r2

2 : define f (t) := 4r 2 (|z(w)|2 − z 2 ) = r 4 − (2 + 4z 2 )r 2 + 1 + 4δ 2 (1 − t2 ).
we verify |z(w)|2 ≤ zmax
max
max
2
Since zmax < 1, we have 2 + 4zmax
< 6, so
2
f ′ (t) = 2r0 δ 2r2 − (2 + 4zmax
) − 8δ 2 t > 2r0 δ(2r2 − 6) − 8δ 2 .


√
From r ≥ r0 − δ > 1.9, r0 > 2.1, and δ < (1 + 2) − 2.1 < 0.32, we have 2r2 − 6 > 1.22, hence
2r0 (2r2 − 6) > 5.12 > 2.56 > 8δ, so f ′ (t) > 0 for all t ∈ [−1, 1]. Thus f (t) ≤ f (1) = 0 (since
t = 1 gives w = i(r0 + δ), where u = 0 and |z|
√ = zmax ), proving (22). Note zmax < 1 ⇐⇒
(r0 + δ)2 − 2(r0 + δ) − 1 < 0 ⇐⇒ r0 + δ < 1 + 2.
(b) On |w − ir0 | = δ, the triangle inequality gives |w| ≥ r0 − δ, |w − ir0 | = δ, |w + ir0 | ≥ 2r0 − δ,
|1+ir0 w| = |(1−r02 )+ir0 (w−ir0 )| ≤ r02 −1+r0 δ, and |1−ir0 w| = |(1+r02 )−ir0 (w−ir0 )| ≤ r02 +1+r0 δ.
Multiplying yields (23).

10


√ 
√
2
Proof of Theorem 1.2. Fix R ∈ (1, 1 + 2) and C ≥ 1. Choose r0 := max 21
and
, R+1+
10
2
√
√
1+ 2−r0
δ :=
∈ (0, 0.16), so r0 − δ > max(1.94, R) and r0 + δ < 1 + 2, satisfying Lemma 4.1.
2
Define the ratio
δ(2r0 − δ)
ρ := 2
∈ (0, 1).
(r0 − 1 + r0 δ)(r02 + 1 + r0 δ)

Since (r0 − δ)/R > 1, choose the integer period


Q := max 7,
so that
and set


ln(1/ρ)
+1 ,
ln((r0 − δ)/R)


2

2(r −1)
r0 −δ Q
ρ > 1. Let ∆0 := r20+1 be the phase drop of the conjugate pair {±ir0 } at θ = 0,
R
0

∆0
∈ (0, 1).
Q

θeff (R) := 1 −

3.1
Notice that for every θ ∈ R, the phase-velocity drop satisfies K0 (θ) ≤ 2 rr00 +1
−1 ≤ 2 · 1.1 < 5.64 <
′
7 ≤ Q, so
for any integer 0 ≤ s ≤ d/Q we have the uniform positivity Φ (θ) = d − sK0 (θ) ≥

5.64
1 − 7 d > 0.19 d > 0 on all of R.
Now choose the integer absorption offset s0 ≥ 1 large enough that (1/ρ)s0 > 2(C + 1), and
π
choose the threshold degree d0 (R) ≥ 1 large enough that for all d ≥ d0 (R), γmax := 0.19
d satisfies

2zmax (r0 , δ) + 1 − cos γmax
≤1
1 + cos γmax

(24)

(possible since zmax < 1 and γmax
→ 0 as d → ∞). Set s(d) := max(0, ⌊d/Q⌋ − s0 ) and

:=
A(R, C)
max (s0 + 1)∆0 , d0 (R) .
Let p be any real polynomial of degree d ≥ 1 satisfying (4). By replacing p(x) with p(−x) for
x = −1, it suffices to bound |p′ (1)| and prove (6).
′
2
• If d <
√d0 (R) or′ s(d) = 0,
p then classical Markov [7] and Bernstein–Szegő [12] give |p (1)| ≤ d
2
2
and 1 − x |p (x)| ≤ d 1 − p(x) , while d ≤ θeff (R)d + A(R, C) (either d < d0 (R) ≤ A, or
d < Q(s0 + 1) whence (1 − θeff (R))d = ∆Q0 d < (s0 + 1)∆0 ≤ A).

• Suppose now d ≥ d0 (R) and s = s(d) ≥ 1. For Ω = {|w − ir0 | < δ} ∪ {|w + ir0 | < δ},
Lemma 4.1(b) gives on ∂Ω:
|B(w)| ≥ (r0 − δ)d ρs = Rd

"

r0 − δ
R

d

#

ρ⌊d/Q⌋ ρ−s0 ≥ Rd · ρ−s0 > 2(C + 1)Rd .

Hence for any real polynomial r of degree ≤ d with max∂Ω |r(z(w))| ≤ CRd and any M ′ > 1,
M′
M′
M′
|B(w)| > (C + 1)Rd > CRd +
|B(w)|−1 ≥ |r(z(w))| +
|B(w)|−1
2
2
2
(for M ′ ≤ 2, since |B(w)| > 2), so Theorem 3.3 holds on ∂Ω.
Interior bound (6): Taking r = p directly (since z(∂Ω) ⊂ D), Proposition 3.4(b) and
Lemma 3.2(c) yield
p

1 − x2 |p′ (x)| ≤ Φ′ (arccos x)

q

1 − p(x)2 ≤ Φ′ (0)

q

1 − p(x)2 ,

d
and Φ′ (0) = d − s∆0 ≤ d − ( Q
− s0 − 1)∆0 = θeff (R)d + (s0 + 1)∆0 ≤ θeff (R)d + A(R, C).

Endpoint bound (5): Replacing p by −p if needed, assume p′ (1) ≥ 0. Fix any M ′ ∈ (1, 2).
Since |p(1)| ≤ 1 < M ′ , we have β ′ := arccos(p(1)/M ′ ) ∈ (0, π) = (Φ(0), Φ(τ1 )), and since Φ
is continuous and strictly increasing on [0, π], there exists a unique angle γ ∈ (0, τ1 ) with
π
Φ(γ) = β ′ . Because Φ′ (θ) > 0.19 d, we have γ < 0.19
d = γmax , so by (24) the inverse affine
11


γ
shift σγ−1 (z) := 2z+1−cos
satisfies |σγ−1 (z(w))| ≤ 1 on all of ∂Ω. Thus r(x) := p(σγ−1 (x))
1+cos γ
satisfies |r(z(w))| ≤ CRd on ∂Ω, and Theorem 3.3 applies to h(θ) := M ′ cos(Φ(θ)) − r(cos θ)
(with α = 0, so h is even).

Suppose for contradiction that
p′ (1) > M ′ Φ′ (γ)

i
sin Φ(γ) 1 + cos γ
dh ′
.
M cos Φ(arccos(σγ (y)))
=
sin γ
2
dy
y=1

At θ = γ, we have h(γ) = M ′ cos β ′ − p(1) = 0. Differentiating h(θ) = M ′ cos(Φ(θ)) −
2 sin γ
d −1
p(σγ−1 (cos θ)) at θ = γ (where σγ−1 (cos γ) = 1 and dθ
σγ (cos θ) θ=γ = − 1+cos
γ ) yields
2 sin γ
1 + cos γ


2 sin γ
sin Φ(γ) 1 + cos γ
=
p′ (1) − M ′ Φ′ (γ)
> 0,
1 + cos γ
sin γ
2

h′ (γ) = −M ′ Φ′ (γ) sin Φ(γ) + p′ (1)

so h(γ +ϵ) > 0 for all sufficiently small ϵ > 0. Meanwhile, every extremum τj (j = 1, . . . , d−2s,
where Φ(τj ) = jπ) satisfies τj ≥ τ1 > γ, so σγ−1 (cos τj ) ∈ [−1, 1] and |r(cos τj )| ≤ 1 < M ′ ,
giving (−1)j h(τj ) = M ′ − (−1)j r(cos τj ) > 0 (in particular h(τ1 ) < 0). Hence h has a zero at
γ, a sign-change zero in (γ + ϵ, τ1 ), and d − 2s − 1 sign-change zeros in (τ1 , τ2 ), . . . , (τd−2s−1 , π),
totaling d − 2s + 1 distinct zeros strictly in (0, π). By evenness h(−θ) = h(θ), h has at least
2(d − 2s) + 2 distinct zeros on S 1 , contradicting Theorem 3.3. Therefore, for every M ′ ∈ (1, 2),
γ
1
1
using Φ′ (γ) ≤ Φ′ (0), sin Φ(γ) ≤ Φ(γ) ≤ Φ′ (0)γ, and 1+cos
2 sin γ = 2 tan(γ/2) ≤ γ (γ ∈ (0, π)):
p′ (1) ≤ M ′ Φ′ (γ)

 1
sin Φ(γ) 1 + cos γ
≤ M ′ Φ′ (0) · Φ′ (0)γ · = M ′ Φ′ (0)2 .
sin γ
2
γ
2

Letting M ′ ↓ 1 gives p′ (1) ≤ Φ′ (0)2 ≤ θeff (R) d + A(R, C) .
Finally, Table 2 lists four explicitly certified rational 1-circle parameter choices (each verified in
Lean 4.36.0 via disk_markov_R_3_2 through disk_markov_R_11_5 and in verify_m11_zero_float.py)
proving µ(3/2) < 0.77, µ(9/5) < 0.87, µ(2) < 0.93, and µ(11/5) < 0.97; for R = 2, our 6-pole
2 = 0.889010 . . . < 0.8891.
configuration in Section 5 further sharpens µ(2) ≤ θeff
Table 2: Explicitly certified rational 1-circle Blaschke–Chebyshev bounds for Theorem 1.2 (µ(R) =
θeff (R)2 < 1), each mechanized in exact-Q Python and pure-Init Lean 4.36.0.
Growth base R

Pole r0

Radius δ

Period Q

θeff = 1 − ∆0 /Q

2
Certified µ(R) = θeff

3/2 = 1.50
9/5 = 1.80
2 = 2.00
11/5 = 2.20

231/100
235/100
237/100
239/100

10/100
6/100
4/100
2/100

11
20
34
85

0.87557 . . .
0.93066 . . .
0.95895 . . .
0.98348 . . .

0.76662 . . . < 0.77
0.86613 . . . < 0.87
0.91959 . . . < 0.93
0.96723 . . . < 0.97

11
9
± 119
50 i, ± 20 ± 4 i

74

0.94287 . . .

0.88901 . . . < 0.8891

2 (6-pole 12-gon)

5

Proof of Theorem 1.3 (All-Degree Bound Below csym )

For Boolean functions (where Theorem 1.1 yields growth base R = 2), a single pair of imaginary
poles already achieves c∗ µ(2) ≈ 0.61149 × 0.91950 ≈ 0.5623 < 9/16. Placing six symmetric
Gaussian-rational poles inside the Joukowsky lune L = {|w| > 2, |z(w)| < 1} surrounded by a
certified rational 12-gon further reduces the leading constant to cBC = 0.543620 . . . < 5437/10000.
12


5.1

The Six-Pole Gaussian-Rational Configuration and Certified 12-Gon

Fix the period Q := 74 and the six symmetric Gaussian-rational poles
w0 =

119
i,
50

w0 = −

119
i,
50

11 9
± i
20 4

(25)

2S = 6 s(d).

(26)

±

each with equal integer multiplicity


s(d) := max 0,


d
−1 ,
74


9 2
81
11 2
121
2
2
2
2
Notice b20 = ( 119
50 ) > 0 = a0 and b1 = ( 4 ) = 16 > 400 = ( 20 ) = a1 , so Lemma 3.2(c) applies
directly. The exact rational phase-velocity drops at θ = 0 are

∆0 = 2

(119/50)2 − 1
23322
=
,
2
(119/50) + 1
16661

∆1 = 2(r12 − 1)

1
1
11 2
9 2 +
11 2
(1 − 20 ) + ( 4 )
(1 + 20 ) + ( 94 )2

!

=

493924
,
174681

9 2
1073
2
where r12 = ( 11
20 ) + ( 4 ) = 200 , yielding (mechanized in Lean as exact_delta0, exact_delta1,
exact_delta_tot):

12303178046
∆tot = ∆0 + ∆1 =
∈ (4.22737, 4.22738),
2910360141

∆tot
θeff = 1 −
∈
74


9428 9429
,
.
10000 10000


Furthermore, for every θ ∈ R, the pointwise upper bound on the 6-pole Poisson kernel satisfies
(Lean: phase_velocity_strictly_positive):
r0 + 1
r2 + 1
Ktot (θ) ≤ 2
+ 4 12
< 11,
r0 − 1
r1 − 1
(a) Upper -Plane Lune 2 and Rouché 12-gon ∂ +
w

119
0 = 50 i

w

2.3

11 9
1 = 20 + 4 i

w

Im( )

d

1.025
d

2.4

2.2
2.1

Joukowski image of | | = 1: | | = sin ψ + √ 1 + sin2 ψ
Bernstein ellipse 2 : | | = 2
Certified rational 12-gon ∂ + (| | ≤ 0.992)
Gaussian-rational poles 0 , 1 , − 1
z

2.0

E

w

w

−1.00 −0.75 −0.50 −0.25

0.00
Re( )

w

0.50

0.975
0.950
0.925
0.900
0.875

Classical Chebyshev : Φ′ (θ)/ = 1
6-pole Blaschke–Chebyshev ( = 74): Φ′ (θ)/
Global ceiling θeff = Φ′ (0)/ ≈ 0.9429
Td

0.850

w

0.25

1.000

d

Q

z

w


(b) Algebraic Phase-Velocity Ceiling (Φ′ (θ) ≤ θeff )

w

Normalized phase velocity Φ′ (θ)/

2.5

85
11
d>
d > 0.
Φ (θ) = d − s(d) Ktot (θ) > 1 −
74
100


′

0.75

1.00

0.0

w

d

d

0.2

0.4
0.6
Angle θ/π ∈ [0, 1]

0.8

1.0

Figure 1: (a) Upper half of the Joukowsky lune L+ = {w : |w| > 2, |z(w)| < 1, Im w > 0}
11
9
containing our three upper Gaussian-rational poles w0 = 119
by the
50 i and ± 20 + 4 i enclosed
Q6
w−uj
74
certified rational 12-gon ∂K+ (Table 3). (b) Exact Rouché ratio profile (|w|/2)
j=1 1−uj w
along the six right-half edges of ∂K+ (strictly > 1 everywhere, certified by 768 exact-Q interval
boxes).
Let K+ ⊂ {Im w > 0} be the symmetric 12-gon whose seven right-half vertices V0 , . . . , V6
are listed in Table 3 (completed by left-half reflections (−xk , yk ) for k = 5, 4, 3, 2, 1), and set
Ω := K+ ∪ K+ .
13


Table 3: Exact rational right-half vertices of the symmetric 12-gon ∂K+ in Im(w) > 0, certified to
9
enclose w0 and ± 11
20 + 4 i strictly inside the open Joukowsky lune with |z(w)| ≤ 199/200 along all
12 edges.
Vertex

V0

V1

V2

V3

V4

V5

(u, v)

226
(0, 100
)

( 13 , 224
100 )

58
( 100
, 218
100 )

76
( 100
, 217
100 )

56
( 100
, 228
100 )

3
( 10
, 236
100 )


240
Top vertex: V6 = 0, 100
. Left-half vertices: (−uk , vk ) for k = 5, 4, 3, 2, 1.

Lemma 5.1 (Exact-Q Certified 12-Gon Enclosure). With the 6 poles (25) and the 12-gon boundary
∂Ω = ∂K+ ∪ ∂K+ of Table 3:
9
(a) All three upper poles w0 , ± 11
20 + 4 i lie strictly inside the Jordan domain K+ , and by conjugation
all six poles lie strictly inside Ω ⊂ {|w| > 2}.

(b) Every point w ∈ ∂Ω satisfies |z(w)| ≤ 199
200 (strictly inside the open unit disk D).
(c) Every point w ∈ ∂Ω satisfies both the exact per-period Rouché inequality and the finite-d
absorption inequality:
|w|2
4

!74 6
Y

w − uj
1 − uj w
j=1

2

> 1,

2
6
Y
1 − uj w
j=1

w − uj

> 106 .

(27)

Proof. Because both U and ∂Ω are invariant under w 7→ w and w 7→ −w, it suffices to verify (a)
on K+ and (b)–(c) on the six right-half edges Vk Vk+1 (0 ≤ k ≤ 5). Part (a) is verified by exact
rational horizontal ray-casting (odd crossing count 1 for each of the three upper poles, with no
vertex sharing their imaginary coordinate and no edge hit). For (b) and (c), partitioning each of
the six right-half edges into 128 equal rational subsegments (768 axis-aligned rational boxes in
total) and evaluating |z(w)|2 , (|w|2 /4)74 , and each factor |w − uj |2 /|1 − uj w|2 via outward-rounded
exact-Q interval arithmetic (grid denominator D = 1018 ) in verify_m11_zero_float.py certifies
|z(w)|2 ≤ (199/200)2 (maximum |z| < 0.992), minimum squared Rouché ratio > 1.65 > 1, and
minimum squared absorption factor > 106 across all 768 boxes (all 7 right-half vertices are also
verified directly in Lean as twelve_gon_vertices_in_unit_disk).

5.2

Blaschke–Chebyshev Shifted Comparison Lemmas with Effective Degree
deff

Before proving the three coupled comparison lemmas, we recall the elementary Half-Split zerocounting identity (mechanized in Lean as half_split_zero_count_ge), adapted cleanly for even
functions on S 1 .
Lemma 5.2 (Even Half-Split Zero-Counting on S 1 ). Let h : R → R be a nonzero even 2πperiodic real-analytic function, and let 0 < t0 < t1 < · · · < tm = π (m ≥ 1) be points such that
(−1)j h(tj ) ≥ 0 for all 0 ≤ j ≤ m (or (−1)j h(tj ) ≤ 0 for all 0 ≤ j ≤ m). Suppose that at every
interior node tj (1 ≤ j ≤ m − 1), if h(tj ) = 0 then h′ (tj ) = 0 (zero multiplicity ej ≥ 2). Then h
has at least 2m zeros on S 1 = R/2πZ, counted with multiplicity.
Proof. Let ej ∈ N be the multiplicity of h at tj (0 ≤ j ≤ m), and oj ∈ N be the sum of multiplicities
of zeros in (tj , tj+1 ) (0 ≤ j ≤ m − 1). Because h is even and 2π-periodic, h(π + δ) = h(π − δ),
so if h(π) = 0 then h′ (π) = 0 and hence em ≥ 2 automatically. Thus on every interval [tj , tj+1 ]
(0 ≤ j ≤ m − 1): if h(tj ) ̸= 0 and h(tj+1 ) ̸= 0 then oj ≥ 1; if h(tj ) = 0 then ej ≥ 2 (for j > 0) or
e0 ≥ 1 (for j = 0); if h(tj+1 ) = 0 then ej+1 ≥ 2 (for all j ≤ m − 1, including j = m − 1). Hence
for every 0 ≤ j ≤ m − 1,
2 ≤ 2oj + (ej + ej+1 ) + 1j=0 e0 .
14


Summing over j = 0, . . . , m − 1 and using the telescoping identity
P
2 m−1
j=0 ej + em gives
2m ≤ 2

m−1
X

oj + 2

m−1
X

j=0

j=0 (ej + ej+1 ) + e0 =

Pm−1

ej + em .

j=0

Because the sets [t0 , π), (−π, −t0 ], and {π} are pairwise disjoint in S 1 and h(−θ) = h(θ), the total
P
Pm−1
multiplicity of zeros of h on S 1 is at least 2 m−1
j=0 oj + 2
j=0 ej + em ≥ 2m.
Now fix d ≥ 148 (so s = s(d) = ⌊d/74⌋ − 1 ≥ 1), let deff := Φ′ (0) = d − s(d)∆tot > 0.85 d > 125,
and define the two trigonometric comparison functions from [5] evaluated at the real parameter
D = deff > 4:
F1 (ϕ, D) :=

ϕ
cos2 2D

sin 2D sin

π


,
π/2−ϕ 

F2 (ϕ, D) :=

D

cos2 π−ϕ
2D


ϕ ∈ (0, π/2) .


ϕ

sin D sin D

π

Lemma 5.3 (Blaschke–Chebyshev Coupled Comparison Lemmas for d ≥ 148). Let d ≥ 148 and
n > cBC d2 + 11d + 45. Let q be the degree-≤ d rescaled Boolean symmetrization polynomial of
Theorem 1.1 (so q(1) = −1, q(1 − 2/n) = +1, |q(1 − 2k/n)| ≤ 1 for 0 ≤ k ≤ n, and |q(z)| ≤
1 + 2d−1 exp(d2 /(n − d)) on D). Let M := maxy∈[−1,1] |q(y)| ≥ 1 and ϕ := arccos(1/M ) ∈ [0, π/2).
Then:
(a) Rouché dominance under small shifts: For any angle γ ∈ [0, 1/10], the affine shift
γ
σγ−1 (z) = 2z+1−cos
maps z(∂Ω) into D, and the shifted polynomial r(x) := q(σγ−1 (x)) satisfies
1+cos γ
the strict Rouché condition (19) on ∂Ω for every amplitude M ′ ∈ [1, 2M ].
(b) Endpoint jump: n ≤ F1 (ϕ, deff ).
(c) Boundary-interval overshoot: If M > 1 is attained at some y∗ ∈ (−1, −1 + 2/n) ∪ (1 −
2/n, 1), then n ≤ F2 (ϕ, deff ).
If M > 1 is attained at some y∗ ∈ (1 − 2(k + 1)/n, 1 −
(d) Interior-interval Szegő overshoot:
√
2−1)
2k/n) with 1 ≤ k ≤ n − 2 and deff√(n−2
≤ π, then

√
deff ( 2 − 1)
ϕ≤ √
.
n−2

(28)
2

199
1
1
Proof. (a) Since |z(w)| ≤ 200
on ∂Ω (Lemma 5.1(b)) and 1 − cos γ ≤ γ2 ≤ 200
for
< 100
γ ∈ [0, 1/10], we have (Lean: shifted_map_stays_in_unit_disk)

|σγ−1 (z(w))| ≤

2|z(w)| + 1 − cos γ
2(199/200) + γ 2 /2
≤
≤ 1.
1 + cos γ
2 − γ 2 /2

Hence |r(z(w))| ≤ 1 + 2d−1 exp(d2 /(n − d)) on ∂Ω by Theorem 1.1. Because d ≥ 148 and
d2
n > cBC d2 + 11d + 45 > 12 d2 + d, we have n−d
< 2, so exp(d2 /(n − d)) < e2 < 8 and therefore
d
d
|r(z(w))| < 1 + 4 · 2 < 5 · 2 . Meanwhile, by (27) and s(d) = ⌊d/74⌋ − 1:
|B(w)| = 2

d


|w|
2

d Y
6

w − uj
1 − uj w
j=1

⌊d/74⌋

·

6
Y
1 − uj w
j=1

w − uj

> 2d · 1 ·

√

106 = 1000 · 2d
′

on ∂Ω (since |w| > 2 gives (|w|/2)d−74⌊d/74⌋ ≥ 1). For any M ′ ∈ [1, 2M ], we have M2 |B(w)| >
′
M
d
d
500 · 2d , while |r(z(w))| + M2 |B(w)|−1 < 5 · 2d + 1000·2
d < 6 · 2 (since M ≤ maxD |q| < 5 · 2 ).
Thus (19) holds on ∂Ω with a margin exceeding 80×.
(b) Let τj ∈ (0, π] (j = 1, . . . , d − 2S) satisfy Φ(τj ) = jπ. Suppose for contradiction that
γ
Φ(θ1 ) < π − ϕ where Φ(γ) = ϕ and cos γ − cos θ1 = 1+cos
. Choose Mη = M + η (η > 0
n
15


small), ϕη = arccos(1/Mη ) > ϕ, and δ > 0 tiny so that the unique angle γη,δ with Φ(γη,δ ) =
ϕη + δ < π/2 and the corresponding θ1,η,δ still satisfy Φ(θ1,η,δ ) < π − ϕη . Since Φ′ (θ) > 0.85 d,
π/2
1
we have γη,δ < 0.85×148
< 0.013 < 10
, so Part (a) applies to r(x) = q(σγ−1
(x)) and h(θ) :=
η,δ
−Mη cos(Φ(θ)) − r(cos θ) (even, α = 0). Then:
• at γη,δ : −Mη cos(ϕη + δ) > −1 = q(1) = r(cos γη,δ ) =⇒ h(γη,δ ) > 0;
• at θ1,η,δ ∈ (γη,δ , τ1 ): −Mη cos(Φ(θ1,η,δ )) < 1 = q(1 − 2/n) = r(cos θ1,η,δ ) =⇒ h(θ1,η,δ ) < 0;
• at τj (j = 1, . . . , d − 2S): since τj > γη,δ , σγ−1
(cos τj ) ∈ [−1, 1], so (−1)j+1 h(τj ) ≥ η > 0.
η,δ
This produces d − 2S + 1 distinct sign-change zeros strictly in (0, π) and hence 2(d − 2S) + 2
zeros on S 1 , contradicting Theorem 3.3. Therefore Φ(θ1 ) ≥ π − ϕ. Since Φ(0) = 0 and Φ′ (θ) ≤
deff everywhere (Lemma 3.2(c)), we have γ ≥ γ0 := dϕeff and ∆ := θ1 − γ ≥ ∆0 := π−2ϕ
deff .
π/2
Moreover, because γ < 0.85×148
< 0.013 (so cos γ > 0.999) and n > cBC · 1482 > 11900, we
γ
have cos θ1 = cos γ − 1+cos
> 0.998 > 0, whence γ + ∆ = θ1 ∈ (0, π/2). On the domain
n
sin(∆/2)
{(γ, ∆) : γ ≥ 0, ∆ > 0, γ + ∆ < π/2}, the function g(γ, ∆) := sin(γ+∆/2)
is strictly
cos2 (γ/2)
increasing in both variables, since


∂ 
1
sin(γ + ∆/2) sin(∆/2) = sin(γ + ∆) > 0,
∂∆
2

cos γ+∆
∂ sin(γ + ∆/2)
2
=
> 0.
∂γ
cos2 (γ/2)
cos3 (γ/2)


Hence substituting γ ≥ γ0 and ∆ ≥ ∆0 gives
1
cos γ − cos θ1
1
=
= g(γ, ∆) ≥ g(γ0 , ∆0 ) =
.
n
1 + cos γ
F1 (ϕ, deff )
(c) Replacing q(y) by q(−y) if y∗ ∈ (−1, −1 + 2/n) (which preserves maxD |q|) and by −q(y)
if q(y∗ ) = −M , assume y∗ ∈ (1 − 2/n, 1) and q(y∗ ) = +M . Let γ ∈ (0, τ1 ) satisfy Φ(γ) = π − ϕ
γ
π
1
(so γ < 0.85×148
< 0.025 < 10
), and let θ1 ∈ (γ, π) satisfy cos γ − cos θ1 = 1+cos
. Suppose for
n
contradiction that Φ(θ1 ) < π + ϕ < 2π = Φ(τ2 ). Applying Part (a) to r(x) = q(σγ−1 (x)) and
h(θ) := −M cos(Φ(θ)) − r(cos θ) on the d − 2S + 2 strictly ordered nodes
0 < γ < θ∗ < θ1 < τ2 < τ3 < · · · < τd−2S = π
(where σγ−1 (cos θ∗ ) = y∗ ): h(γ) = 1 − q(1) ≥ 0; h(θ∗ ) = −M cos(Φ(θ∗ )) − M ≤ 0 (with h′ (θ∗ ) = 0 if
h(θ∗ ) = 0); h(θ1 ) = −M cos(Φ(θ1 ))−q(1−2/n) > M cos ϕ−1 = 0 (so h ̸≡ 0); and (−1)j+1 h(τj ) ≥ 0
for j = 2, . . . , d − 2S (with h′ (τj ) = 0 whenever h(τj ) = 0 for 2 ≤ j ≤ d − 2S − 1). By Lemma 5.2
with m = d − 2S + 1, h has at least 2(d − 2S) + 2 zeros on S 1 with multiplicity, contradicting
2ϕ
Theorem 3.3. Hence Φ(θ1 ) ≥ π + ϕ, so γ ≥ π−ϕ
deff and θ1 − γ ≥ deff . Since γ < 0.025 and n > 11900
γ
give cos θ1 = cos γ − 1+cos
> 0.998 > 0, we have θ1 ∈ (0, π/2), and the same monotonicity of
n
g(γ, ∆) yields n ≤ F2 (ϕ, deff ).
(d) Apply Part (a) with γ = 0 (unshifted r = ±q,pchosen so r(cos θ∗ ) = +M ) and Proposition 3.4(a). Let θ(k) := arccos(1 − 2k/n) = 2 arcsin k/n. Because x 7→ θ′ (x) = √ 1
is
x(n−x)

symmetric about n/2 and strictly decreasing on (0, n/2], the distance from θ∗ ∈ (θ(k), θ(k + 1))
(1 ≤ k ≤ n − 2) to the nearer grid endpoint θe ∈ {θ(k), θ(k + 1)} satisfies
√
√
r
r
θ(2) − θ(1)
2
1
2−1
1
2−1
p
|θe − θ∗ | ≤
= arcsin
− arcsin
≤ √
=√
.
2
n
n
n
n−2
1 − 2/n
√

2−1)
1
Hence |Φ(θe ) − Φ(θ∗ )| ≤ deff |θe − θ∗ | ≤ deff√(n−2
≤ π, so Proposition 3.4(a) yields cos ϕ = M
≥
r(cos θe )
≥ cos(Φ(θe ) − Φ(θ∗ )), proving (28).
M

16


5.3

Self-Contained Minimax Lemma for All Real D ≥ 4 and Unified Assembly

To make Theorem 1.3 completely self-contained (with zero logical dependence on [5]), we establish
the minimax balance for every real D ≥ 4, covering both the classical specialization s = 0
(D = d ∈ [4, 147]) and our 6-pole regime s ≥ 1 (D = deff > 125).
Lemma 5.4 (Self-Contained Minimax Balance for All Real D ≥ 4). Let D ≥ 4 be any real
number and n ≥ 4 be an integer. Suppose q is a real polynomial with q(1) = −1, q(1 − 2/n) = +1,
|q(1 − 2k/n)| ≤ 1 for 0 ≤ k ≤ n, M := maxy∈[−1,1] |q(y)| ≥ 1, and ϕ := arccos(1/M ) ∈ [0, π/2),
such that:
(1) n ≤ F1 (ϕ, D);
(2) if M > 1 is attained in (−1, −1 + 2/n) ∪ (1 − 2/n, 1), then n ≤ F2 (ϕ, D);
√

2−1)
(3) if M > 1 is attained in (1 − 2(k + 1)/n, 1 − 2k/n) (1 ≤ k ≤ n − 2) and D(√n−2
≤ π, then
√

2−1)
ϕ ≤ D(√n−2
.

Then n ≤ c∗ D2 + 1.
Proof. Recall that c∗ =

√

√
2−1+

√
7−2 2 2

π

∈ (0.611489, 0.611490) and ϕ∗ :=

√
√2−1 ∈ (0.529699, 0.529700)
c∗

2
satisfy π(π/2−ϕ
= c∗ . Suppose for contradiction that n > c∗ D2 + 1 (so n ≥ 11).
∗)
cos(a+b)
Step 1 (Monotonicity of F1 and F2 ). For a, b ∈ (0, π/2), cot a − tan b = sin
a cos b > 0 iff
a + b < π/2. For real D ≥ 4 and ϕ ∈ (0, π/2), logarithmic differentiation gives

∂
1
ϕ
π/2 − ϕ
ln F1 (ϕ, D) =
− tan
cot
> 0,
∂ϕ
D
D
2D


1
π−ϕ
ϕ
∂
ln F2 (ϕ, D) =
tan
− cot
< 0,
∂ϕ
D
2D
D


ϕ
ϕ
π−ϕ
π+ϕ
π
π
3π
π
because π/2−ϕ
+ 2D
= π−ϕ
D
2D < 8 < 2 and D + 2D = 2D < 16 < 2 (continuity extends strict
monotonicity of F1 (·, D) to [0, π/2)).
√
2−1)
Step 2 (Upper bound on ϕ). Set ϕ0 := D(√n−2
. Since n > c∗ D2 +1, we have n−2 > c∗ D2 (1−u)

u
1
with u := c∗1D2 ≤ 16c
(16 − 55u − 25u2 ) ≥ 1, so
< 18 . On [0, 1/8], (1 + 58 u)2 (1 − u) = 1 + 64
∗
(1 − u)−1/2 ≤ 1 + 58 u and hence


ϕ0 < ϕ∗

5
1+
8c∗ D2


= ϕ∗ +

π
K1
=: ϕ̄(D) < 0.564 < ,
2
D
2

K1 :=

5ϕ∗
< 0.5415.
8c∗

Next, we prove F2 (ϕ∗ , D) < c∗ D2 + 1 for every real D ≥ 4. Using sin u ≥ u(1 − u2 /6) (u > 0)
2
4
∗)
and cos2 v = 1+cos(2v)
≤ 1 − v 2 + v3 , set c2 := πϕ1 ∗ < 0.6010, a2 := (π−ϕ
> 1.705, b2 :=
2
4
2
2
(π−ϕ∗ )4
< 0.970, p2 := π6 < 1.645, q2 := ϕ6∗ < 0.047, and x := D12 ∈ (0, 1/16]. Then F2 (ϕ∗ , D) ≤
48
c2 D2 (1−a2 x+b2 x2 )
b2
2
(1−p2 x)(1−q2 x) . Since (1 − p2 x)(1 − q2 x) ≥ 1 − (p2 + q2 )x and b2 x ≤ 16 x, we obtain

(c∗ + x)(1 − p2 x)(1 − q2 x) − c2 (1 − a2 x + b2 x2 ) ≥ A + Bx − Cx2 ,
where A := c∗ − c2 > 0.0105, B := 1 − c∗ (p2 + q2 ) + c2 (a2 − b2 /16) > 0.95, and C := p2 + q2 < 1.70.
Since x ≤ 1/16, A + Bx − Cx2 ≥ A + (0.95 − 1.70/16)x > 0, proving F2 (ϕ∗ , D) < c∗ D2 + 1 < n.
By hypothesis (2) and strict decrease of F2 (·, D), a boundary maximum forces ϕ ≤ ϕ∗ ; by
hypothesis (3), an interior maximum forces ϕ ≤ ϕ0 ; if M = 1, ϕ = 0. In all cases, ϕ ≤
max(ϕ0 , ϕ∗ ) < ϕ̄(D).

17


Step 3 (Contradiction via F1 ). By hypothesis (1) and strict increase of F1 (·, D), n ≤
2
2
K1
∗)
F1 (ϕ̄(D), D). Let K2 := π/2−ϕ
, p := π24 , q := (π/2−ϕ
, and S := K2 + p + q < 1.112. Us6
∗
2
2
ing cos ≤ 1, sin u ≥ u(1 − u /6), and (1 − x)(1 − y)(1 − z) ≥ 1 − (x + y + z) for x, y, z ∈ [0, 1]:
c∗ D2
c∗ D2
≤


K2
1 − S/D2
1 − D2 1 − D
1 − Dq2
2
c∗ S
c∗ S
= c∗ D2 +
≤ c∗ D2 +
< c∗ D2 + 0.74 < c∗ D2 + 1 < n,
2
1 − S/D
1 − S/16

n ≤ F1 (ϕ̄(D), D) ≤

p 

a contradiction. Thus n ≤ c∗ D2 + 1.
Proof of Theorem 1.3. Let d = deg(f ) ≥ 1 and n = bs(f ), and let p(k) = (q(1 − 2k/n) + 1)/2
(p(0) = 0, p(1) = 1, p(k) ∈ [0, 1] for 0 ≤ k ≤ n) be the symmetrization polynomial of degree ≤ d.
Case 1: d ∈ {1, 2, 3}. If d = 1, p(k) = k gives p(2) = 2 > 1, so n ≤ 1. If d = 2, any
quadratic satisfies the exact identity −2p(0) + 5p(1) − 3p(2) − p(3) + p(4) = 0; if n ≥ 4, then
5 = 3p(2) + p(3) − p(4) ≤ 4, contradiction, so n ≤ 3. If d = 3, any cubic satisfies −12p(0) +
35p(1) − 28p(2) + 7p(5) − 2p(7) = 0; if n ≥ 7, then 35 = 28p(2) − 7p(5) + 2p(7) ≤ 30, contradiction,
so n ≤ 6. In all three cases n < c∗ d2 + 1 < cBC d2 + 11d + 45.
Case 2: 4 ≤ d ≤ 147. Specializing to s = 0 (B(w) = wd , Φ(θ) = dθ, deff = d), no Rouché contour
is needed because wd H(w) is already a polynomial of degree ≤ 2d with at most 2d zeros on S 1 .
The exact zero-counting arguments of Proposition 3.4(a) and Lemma 5.3(b)–(d) (with S = 0
and Φ(θ) = dθ; for 4 ≤ d ≤ 147, θ1 < π/2 automatically whenever n > c∗ d2 + 1 ≥ 10, since
γ
γ = ϕ/d < π8 and cos θ1 = cos γ − 1+cos
> 0) therefore satisfy hypotheses (1)–(3) of Lemma 5.4
n
6115
5436
2
with D = d ≥ 4, yielding n ≤ c∗ d + 1. Since c∗ < 10000
and cBC > 10000
, we have for every
1 ≤ d ≤ 147 (mechanized in Lean as small_d_subsumed_by_unified_bound):
(c∗ − cBC )d2 + 1 <

679
· 147 d + 1 < 10 d + 1 < 11 d + 45,
10000

so n ≤ c∗ d2 + 1 ≤ cBC d2 + 11d + 45.
Case 3: d ≥ 148. Suppose for contradiction that n > cBC d2 + 11d + 45. Let D := deff =
d
d − s(d)∆tot > 0.85 d > 125 > 4. Because s(d) = ⌊d/74⌋ − 1 > 74
− 2, we have D <
θeff d + 2∆tot . Squaring and multiplying by c∗ (verified in verify_m11_zero_float.py and Lean
large_d_effective_degree_assembly):
c∗ D2 + 1 < c∗ θeff d + 2∆tot

2

+1

= cBC d + 4c∗ θeff ∆tot d + 4c∗ ∆2tot + 1
2


< cBC d2 + 10 d + 45 < cBC d2 + 11 d + 45 < n.

(29)

Yet by Lemma 5.3(b)–(d), q satisfies hypotheses (1)–(3) of Lemma 5.4 with D = deff > 4, which
forces n ≤ c∗ D2 + 1, contradicting (29).
Hence bs(f ) ≤ cBC d2 + 11d + 45 holds for every d ≥ 1. Substituting Huang’s theorem
deg(f ) ≤ s(f )2 [6] yields (10).

6

Dual-Layer Verification and Open Problems

All numerical, algebraic, and interval-enclosure claims in this paper are independently verified in the
public MIT-licensed repository lluiseriksson/blaschke-chebyshev-boolean-bounds (release
v1.0.0, commit d471521890bcc6af2d50005c4a49b42a06aba069, GitHub Actions CI green):

18


p

p

CR

d

)

(b) First All-Degree Bound Breaking the Univariate Barrier
f
o

2.0

Univariate symmetrization barrier sym ≈ 0.5825
1 2 benchmark
2
c

2.00

d

c

f

0.9

1.5

f

0.8

R

c

0.7
0.6

Classical Markov Brothers (1889): μ = 1
1-circle Blaschke–Chebyshev bound μ1c ( )
6-pole 12-gon at = 2: μ ≤ 0.8890
Numerical LP optimum ( = 32)
R

0.5

R

d

1.4

1.6
1.8
2.0
2.2
Unit-disk exponential growth base ∈ (1, 1 + √ 2)

1.00

1.0

0.8604

0.8165
0.6115

0.5

0.5436

d

p

d

Markov constant μ( ) = limsup| ′ (1)|/ 2

1.0

All- leading constant in bs( ) ≤ deg( )2 + (deg( )2 )

(a) Disk-Constrained Markov Theorem (‖ ‖[−1, 1] ≤ 1, ‖ ‖ⅅ ≤

2.4

R

0.0

Nisan–Szegedy
(1994)

Tal
(2013)

Proskurin
(2021)

Wellens
(2022)

Double Cheb.
This work
(2026) (Blaschke–Cheb.)

Figure 2: (a)√Certified Disk-Constrained Markov Brothers’ constants µ(R) = θeff (R)2 < 1 across
R ∈ (1, 1 + 2) (Theorem 1.2, Table 2), strictly beating Markov’s sharp constant 1.00. (b)
Effective all-degree ratio bs(f )/ deg(f )2 comparing Wellens (2022) [14], companion work [5], the
univariate symmetrization barrier (csym ≥ 9/16, numerically ≈ 0.5825), and Theorem 1.3 (falling
below Wellens (2022) for d ≥ 45, below (9/16) d2 for d ≥ 587, below 0.5825 d2 for d ≥ 290, and
converging to cBC = 0.54362 . . .).
(1) Layer 1 (AST-Audited Zero-Float Exact-Q Python, verify_m11_zero_float.py): Audited by Python’s ast module for zero floating-point literals, zero float() calls, and zero
floating-point
math imports (math, cmath, numpy, scipy). Certifies exact rational brackets
√
for π, 2, c∗ , ∆0 , ∆1 , ∆tot , θeff , cBC ; exact ray-casting for all three upper poles inside K+ ;
768 outward-rounded exact-Q interval boxes (D = 1018 ) across all right-half edges of the
12-gon proving |z(w)|2 ≤ (199/200)2 , Rouché ratio > 1, and squared absorption factor > 106 ;
all four 1-circle Disk-Constrained Markov cases; and the Krawtchouk recurrence up to d = 16
(5/5 pytest checks pass with -W error).
(2) Layer 2 (Standalone Pure-Init Lean 4.36.0, BlaschkeChebyshev.lean and
AuditAxioms.lean): Compiles under lean -DwarningAsError=true with zero errors, zero
warnings, zero sorryAx, zero Lean.ofReduceBool, and zero Lean.trustCompiler across 23
audited main theorems covering the Krawtchouk recurrence (krawtchouk_step_bound,
krawtchouk_step_nondec), the unit-circle modulus identity (blaschke_factor_unit_circle_
eq), the Cauchy–Schwarz phase-velocity minimum principle (harmonic_mean_le_arith, four_
pole_phase_velocity_min, four_pole_sum_sq_ge), zero-counting accounting (rouche_unit_
circle_zero_cap, half_split_zero_count_ge), exact rational phase drops and bounds
(exact_delta0, exact_delta1, exact_delta_tot, delta_tot_bracket, theta_eff_lt_9429,
phase_velocity_strictly_positive, c_bc_beats_univariate_and_wellens), unified all-degree
assembly (small_d_subsumed_by_unified_bound, large_d_effective_degree_assembly), the
four 1-circle Disk-Constrained Markov cases (disk_markov_R_3_2, R_9_5, R_2, R_11_5), and
contour/shift disk inclusions (twelve_gon_vertices_in_unit_disk, shifted_map_stays_in_
unit_disk).
Scope of Machine Verification. To maintain strict intellectual transparency: Lean 4.36.0
mechanizes the exact algebraic recurrences, unit-circle modulus identity, Cauchy–Schwarz phasevelocity minimum principle, combinatorial zero-counting accounting, exact rational parameter
inequalities, all-degree assembly bounds, vertex disk inclusions, and shifted-map unit-disk preservation, while exact-Q Python certifies the 768-box polygonal contour enclosure. Standard classical
complex-analysis theorems (Rouché’s theorem, the argument principle, the Intermediate Value
Theorem, and elementary trigonometric Taylor inequalities) are proved cleanly in the prose of
19


Sections 2–5.
Open Problems. Our Blaschke–Chebyshev complexification framework opens three sharp
directions:
Open Problem 6.1 (Breaking 12 d2 Unconditionally for All Degrees). Can a multi-pole Blaschke
product (or its continuum logarithmic-potential limit supportedpon the Joukowsky lune L =
{|w| > 2, |z(w)| < 1}) reduce the effective degree factor θeff below 0.5/c∗ = 0.90425 . . ., thereby
proving bs(f ) ≤ 21 deg(f )2 + O(deg(f )) for all d ≥ 1? (Our finite-degree exact-Q duals [4] already
break 12 d2 for 4 ≤ d ≤ 24, while a continuum potential measure inside L faces an intrinsic capacity
ceiling that remains to be determined.)
Open Problem 6.2√(Exact Sharp Constant µ∗ (R) in the Disk-Constrained Markov Theorem).
For each R ∈ (1, 1 + 2), determine the exact sharp extremal constant
µ∗ (R) := lim sup
d→∞

sup
deg(p)≤d
∥p∥[−1,1] ≤1, ∥p∥D ≤Rd

|p′ (1)|
.
d2

In particular, is µ∗ (R) governed by the equilibrium Green potential of the lune {|w| > R, |z(w)| <
1}?
Open Problem 6.3 (Complex-Disk Bounds for Approximate Degree). For ε-approximating
polynomials P : {0, 1}N → [−ε, 1 + ε], exact Fourier granularity Pb (S) ∈ 2−d Z no longer holds, yet
|P (x)| ≤ 1 + ε on {0, 1}N still constrains the L2 norm of each Fourier level. Can a Parseval-only
unit-disk bound or subcube-averaging envelope break the univariate approximate-degree barrier
g (f )2 ?
for bs(f )/deg
ε

References
[1] R. Beals, H. Buhrman, R. Cleve, M. Mosca, and R. de Wolf, Quantum lower bounds by
polynomials, Journal of the ACM 48 (2001), no. 4, 778–797.
[2] D. Coppersmith and T. J. Rivlin, The growth of polynomials bounded at equally spaced
points, SIAM Journal on Mathematical Analysis 23 (1992), no. 4, 970–983.
[3] H. Ehlich and K. Zeller, Schwankung von Polynomen zwischen Gitterpunkten,
Mathematische Zeitschrift 86 (1964), 41–44.
[4] L. Eriksson, A 2d -Granular Parseval Theorem, Sparse (d + 1)-Node Lagrange–Farkas Duality,
and Sub- 12 d2 Block-Sensitivity Bounds, AIRR.SCIENCE Record
ARR-2026-783NR17VBE9XSVWM (2026).
[5] L. Eriksson, Improved All-Degree Block-Sensitivity, Sensitivity, and Approximate-Degree
Bounds via Double Shifted-Chebyshev Zero-Counting, AIRR.SCIENCE Record
ARR-2026-29QE0DRE749P89CT (2026).
[6] H. Huang, Induced subgraphs of hypercubes and a proof of the Sensitivity Conjecture, Annals
of Mathematics 190 (2019), no. 3, 949–955.
[7] A. A. Markov, On a question by D. I. Mendeleev, Zapiski Imperatorskoi Akademii Nauk 62
(1889), 1–24.
[8] M. Minsky and S. Papert, Perceptrons: An Introduction to Computational Geometry, MIT
Press, Cambridge, MA, 1969.
20


[9] N. Nisan and M. Szegedy, On the degree of Boolean functions as real polynomials,
Computational Complexity 4 (1994), no. 4, 301–313.
[10] N. V. Proskurin, On separation between the degree of a Boolean function and the block
sensitivity, arXiv:2101.08600 (2021).
[11] E. A. Rakhmanov, Bounds for polynomials with a unit discrete norm, Annals of Mathematics
165 (2007), no. 1, 55–88.
[12] G. Szegő, Über einen Satz des Herrn Serge Bernstein, Schriften der Königsberger Gelehrten
Gesellschaft 5 (1928), 59–70.
[13] A. Tal, Properties and applications of Boolean function composition, Proceedings of the 4th
Conference on Innovations in Theoretical Computer Science (ITCS 2013), pp. 441–454.
[14] J. Wellens, Relationships between the number of inputs and other complexity measures of
Boolean functions, Proceedings of the 37th Computational Complexity Conference (CCC
2022), LIPIcs 234, 25:1–25:20.

21

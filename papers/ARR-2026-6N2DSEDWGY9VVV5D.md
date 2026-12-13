# Exact-Slope Quantitative Resolution of Complex Polydisc Slicing Resilience in l_p^n(C): Vanishing O(n^-2) Cancellation, Dimension-Free Partial-Coordinate Kernels, and Closure for p >= 20

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6N2DSEDWGY9VVV5D/](https://airr.science/papers/ARR-2026-6N2DSEDWGY9VVV5D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6N2DSEDWGY9VVV5D/ARR-2026-6N2DSEDWGY9VVV5D-v1.pdf](https://airr.science/papers/ARR-2026-6N2DSEDWGY9VVV5D/ARR-2026-6N2DSEDWGY9VVV5D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6N2DSEDWGY9VVV5D` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis, math.MG, Mathematical Analysis
- **Keywords:** complex polydisc slicing, l_p^n(C) sections, Fourier-Bessel integral, resilience threshold, partial-coordinate kernel, exact rational interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.80/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266n2dsedwgy9vvv5d.v1](https://n2t.net/ark:/77985/a1arr20266n2dsedwgy9vvv5d.v1)

## How to Cite

> Lluis Eriksson (2026). Exact-Slope Quantitative Resolution of Complex Polydisc Slicing Resilience in l_p^n(C): Vanishing O(n^-2) Cancellation, Dimension-Free Partial-Coordinate Kernels, and Closure for p >= 20. AIRR.SCIENCE, ARR-2026-6N2DSEDWGY9VVV5D (v1). https://airr.science/papers/ARR-2026-6N2DSEDWGY9VVV5D/

```bibtex
@article{arr_2026_6n2dsedwgy9vvv5d,
  author  = {Lluis Eriksson},
  title   = {{Exact-Slope Quantitative Resolution of Complex Polydisc Slicing Resilience in l_p^n(C): Vanishing O(n^-2) Cancellation, Dimension-Free Partial-Coordinate Kernels, and Closure for p >= 20}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6N2DSEDWGY9VVV5D (v1)},
  url     = {https://airr.science/papers/ARR-2026-6N2DSEDWGY9VVV5D/},
}
```

## Abstract

Oleszkiewicz and Pelczynski (2000) proved that among all complex hyperplanes a^perp in C^n, the maximal (2n-2)-dimensional volume of central sections of the complex polydisc B_inf^n(C) is attained uniquely at a^(2) = (1,1,0,...,0)/sqrt(2). Unlike the real cube, Jakimiuk and Konig (Studia Math. 283 (2025), 177-201) discovered a dimension-dependent resilience transition in l_p^n(C): a^(2) fails to maximize section volume for n >= (5/2)p (p >= 9) or n >= p (p >= 140), yet remains globally maximal for p > 10^56 and n < p/1520. We prove four main theorems resolving the quantitative and exact-slope structure of this transition: (1) an exact p=inf diagonal expansion (1/2)A_{n,inf}(a^(n)) = 1 - 1/(3n) + 0*n^-2 + 1/(45 n^3) + O(n^-4) (exact cancellation 4!/72 - 3!/18 = 0), yielding p_0(n) = (6 ln 2)n - (ln 2 + pi^2/(3 ln 2)) + O(1/n) for every crossing sequence in [3, inf) and 13 exact-Q certified crossing brackets p_0(n) for n in {3..10,15,20,30,50,100}; (2) a five-step elementary Bernoulli non-resilience proof showing A_{n,p}(a^(n)) > 2^(1-2/p) for all p >= 3 and all n >= p/(6 ln 2) + 6 (both even and odd n); (3) unconditional exact-slope quantitative resilience A_{n,p}(a) <= 2^(1-2/p) with strict uniqueness of a^(2) for all p >= 20 and all 2 <= n <= max(6, floor(p/(6 ln 2))); and (4) dimension-free resilience for all p >= 20 and all n >= 2 whenever ||a||_inf^2 >= 2/5 via a Partial-Coordinate Kernel K_p^C(a_1, r) and an exact C^inf first-lobe Cauchy-Schwarz smooth-corner envelope U_p(delta, rho). Continuous inequalities are certified across 50 uniform exact-Q slabs covering u = 1/p in [0, 1/20] by an AST-audited zero-float interval verifier (0 violations), complemented by 18 constructive Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool).

## Full Text

AIRR.SCIENCE · ARR-2026-6N2DSEDWGY9VVV5D v1 [Mathematics] 10 Dec 2026

Exact-Slope Quantitative Resolution of Complex
Polydisc Slicing Resilience in ℓnp(C):
Vanishing O(n−2) Cancellation, Dimension-Free
Partial-Coordinate Kernels, and Closure for p ≥ 20
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026
Abstract
Oleszkiewicz and Pełczyński (2000) proved that among all complex hyperplanes a⊥ ⊂ Cn
(a ∈ SCn−1 ), the maximal (2n−2)-dimensional volume of central sections of the complex polydisc
n
B∞
(C) = Dn is attained uniquely (up to complex unimodular coordinate permutations) at
(2)
n
a
= √12 (1, 1, 0, . . . , 0). Unlike the real cube B∞
(R)—whose slicing extremizer remains
resilient for all dimensions n ≥ 2 above Oleszkiewicz’s threshold p0 ≈ 26.265—Jakimiuk
and König (Studia Math. 283 (2025), 177–201) discovered that complex ℓnp (C) balls exhibit
a dimension-dependent resilience transition: a(2) ceases to maximize vol2n−2 (Bpn (C) ∩ a⊥ )
whenever n ≥ 52 p (p ≥ 9) or n ≥ p (p ≥ 140), yet remains globally maximal in the asymptotic
regime p > 1056 and n < p/1520.
We resolve the quantitative and exact-slope structure of this complex slicing phase transition
across four main theorems:
1. Exact asymptotic phase boundary and vanishing O(n−2 ) law: Writing An,p (a) for the
normalized complex section volume (so An,p (a(2) ) = 21−2/p ), the main diagonal a(n) =
√1 (1, . . . , 1) at p = ∞ satisfies the exact expansion
n
1
1
1
An,∞ (a(n) ) = 1 −
+ 0 · n−2 +
+ O(n−4 ),
2
3n
45n3
3!
4!
owing to the exact algebraic cancellation 72
− 18
= 0. Consequently, every sequence of
diagonal crossing exponents p0 (n) ∈ [3, ∞) (where An,p0 (n) (a(n) ) = 21−2/p0 (n) ) satisfies
2 
p0 (n) = (6 ln 2) n − ln 2 + 3πln 2 + O(n−1 ), identifying the sharp diagonal slope c∗ =
1
6 ln 2 ≈ 0.240449, which we complement with 13 exact-Q certified crossing brackets p0 (n)
for n ∈ {3, . . . , 10, 15, 20, 30, 50, 100} (in particular p0 (6) ∈ [19.68, 19.74] < 20 < 23.79 <
p0 (7)).

2. Sharp unconditional non-resilience at the diagonal slope: Via a five-step elementary
Bernoulli lower bound using only the global alternating truncation of 2J1 (y)/y and logp
convexity of Γ, we prove An,p (a(n) ) > 21−2/p for all p ≥ 3 and every integer n ≥ 6 ln
2 +6
(both even and odd n), sharpening Jakimiuk–König’s linear slope to the exact constant
1
c∗ = 6 ln
2.
3. Unconditional exact-slope quantitative
20: For every p ≥ 20 and
 resilience for all p ≥1−2/p
p
every dimension n ≤ max 6, ⌊ 6 ln
⌋
,
we
prove
A
(a)
≤
2
for all a ∈ SCn−1 , with
n,p
2
(2)
strict uniqueness of a up to complex unimodular coordinate permutations. This lowers
Jakimiuk–König’s resilience threshold p > 1056 and slope 1/1520 to p ≥ 20 and the sharp
diagonal slope 1/(6 ln 2).
4. Dimension-free resilience away from delocalized vectors: Forp
every p ≥ 20 and every n ≥ 2
(uniformly as n → ∞), whenever ∥a∥2∞ ≥ 2/5 (i.e., ∥a∥∞ ≥ 2/5), An,p (a) ≤ 21−2/p with
strict uniqueness of a(2) .

1


The analytic proof combines a Partial-Coordinate Kernel KpC (a1 , r), an exact C ∞ first-lobe
Cauchy–Schwarz smooth-corner envelope Up (δ, ρ) (eliminating the p = ∞ singularity of a(2) ), a
Gaussian-factored exterior decomposition, and a concave cubic Hölder majorant Qu (t) paired
with exact trigamma u3 -factorization on u = 1/p ∈ [0, 1/100] and O(∆r2 ) convexity-accelerated
certification across 50 uniform exact-Q slabs covering u ∈ [0, 1/20]. All continuous analytic
inequalities are certified by an AST-audited zero-float exact-Q interval verifier (0 float violations,
fully specified in Appendix A), while all algebraic cancellations, cubic tangent factorizations,
three-regime gluing steps, and slab-partition contiguity are formally verified by 18 constructive
Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool).

1

Introduction and Main Results

For 0 < p < ∞, let Bpn (C) = {z ∈ Cn : nj=1 |zj |p ≤ 1} denote the unit ball of ℓnp (C), and
n (C) = Dn = {z ∈ Cn : max
n ∼
2n
let B∞
1≤j≤n |zj | ≤ 1} be the unit complex polydisc in C = R .
n
2n
⊥
Identifying C with R equipped with standard Euclidean volume, a complex hyperplane a =
P
{z ∈ Cn : ⟨z, a⟩ = 0} for a unit vector a ∈ SCn−1 = {a ∈ Cn : nj=1 |aj |2 = 1} has real
codimension 2. Determining the extremal (2n − 2)-dimensional volumes vol2n−2 (Bpn (C) ∩ a⊥ ) is
the complex counterpart of the Meyer–Pajor [9] and Ball [1] real ℓnp (R) slicing problems.
Meyer and Pajor [9] and Koldobsky and Zymonopoulou [6] showed that for 0 < p ≤ 2
n
⊥
(n) =
the coordinate hyperplane e⊥
1 maximizes vol2n−2 (Bp (C) ∩ a ) while the main diagonal a
√1 (1, . . . , 1) minimizes it, and for 2 < p ≤ ∞ the coordinate hyperplane e⊥ minimizes the
1
n
P

section volume. Maximizing vol2n−2 (Bpn (C) ∩ a⊥ ) for p > 2 is substantially subtler. At p = ∞,
Oleszkiewicz and Pełczyński [11] established the complex analogue of Ball’s cube-slicing theorem:
for every n ≥ 2,
n
n
max vol2n−2 B∞
(C)∩a⊥ = vol2n−2 B∞
(C)∩(a(2) )⊥ = 2π n−1 ,


a∈SCn−1

 1

1
a(2) = √ , √ , 0, . . . , 0 ,
2 2

with strict uniqueness up to complex unimodular coordinate permutations (multiplying coordinates
by eiθj and permuting indices).
In the real case Bpn (R), Oleszkiewicz [10] showed that H∗ = √12 (1, 1, 0, . . . , 0)⊥ remains

superior to the Gaussian main-diagonal limit for all p ≥ pR
0 ≈ 26.265, and Eskenazis, Nayar,
15
and Tkocz [2] proved dimension-free resilience for p > 10 (recently closed down to p ≥ pR
0
in [3, 4]). By contrast, König and Koldobsky [7, 8] and Jakimiuk and König [5] uncovered a
striking structural divergence in Cn : at p = ∞, the limiting normalized section volume along a(n)
equals limn→∞ An,∞ (a(n) ) = 2 = An,∞ (a(2) ) identically! Consequently, for every finite p < ∞,
2
(2)
1−2/p
the asymptotic diagonal limit limn→∞ An,p (a(n) ) = 2 Γ(1+2/p)
Γ(1+4/p) strictly exceeds An,p (a ) = 2
(since 2 ln Γ(1 + 2u) − ln Γ(1 + 4u) + 2u ln 2 > 0 for all u = 1/p ∈ (0, 1/2)). Thus complex
polydisc slicing never exhibits dimension-free resilience over all a ∈ SCn−1 at any finite p < ∞:
instead, resilience holds only below a finite dimension curve n ≤ nmax (p), equivalently above a
dimension-dependent critical exponent p ≥ p0 (n).
By the König–Koldobsky Fourier–Bessel formula [7, 5], for every p ∈ (2, ∞] and a ∈ SCn−1 , the
volume of the central complex section is proportional to the normalized functional
An,p (a) :=

Z
n
vol2n−2 (Bpn (C) ∩ a⊥ )
Γ(1 + 2u) ∞ Y
=
s
γp (|aj |s) ds,
2
vol2n−2 (Bpn (C) ∩ e⊥
0
1)
j=1

u :=

1
∈ [0, 1/2), (1)
p

where the complex characteristic kernel γp : [0, ∞) → R is defined for p = ∞ (u = 0) by
γ∞ (w) := 2J1w(w) (with γ∞ (0) = 1) and for p ∈ (2, ∞) by the Exp(1) scale mixture
1
γp (w) :=
Γ(1 + 2u)

Z ∞
0

2u −t

γ∞ (wt ) t e
u

dt =

∞
X
(−1)k Rk (u)
k=0

2

k!(k + 1)!

w2
4

!k

,

(2)


where Rk (u) := Γ(1+2(k+1)u)
. For the two-coordinate diagonal a(2) = √12 (1, 1, 0, . . . , 0), exact
Γ(1+2u)
Hankel orthogonality yields An,p (a(2) ) = 21−2u for every n ≥ 2 and every p ∈ (0, ∞] (Lemma 2.2
of [5]).
Jakimiuk and König [5] established the first quantitative bounds on this complex phase
transition:
• Non-resilience ([5, Theorem 1.1]): An,p (a(n) ) > 21−2/p whenever p ≥ 9 and n ≥ 52 p, or p ≥ 140
and n ≥ p.
• Resilience ([5, Theorem 1.2]): An,p (a) ≤ 21−2/p for all a ∈ SCn−1 whenever p > 1056 and
n < p/1520.
This leaves a 55-order-of-magnitude gap in the exponent threshold p and a 1520× gap between
the upper and lower linear dimension slopes n/p.

1.1

Statement of Main Results

Let OC (a(2) ) ⊂ SCn−1 denote the orbit of a(2) = √12 (1, 1, 0, . . . , 0) under coordinate permutations
and coordinatewise multiplication by unimodular complex numbers eiθj .

Theorem 1.1 (Exact Asymptotic Phase Boundary, Vanishing O(n−2 ) Law, and Certified Crossing
Brackets).
(a) At p = ∞, the normalized main-diagonal section volume satisfies the exact asymptotic
expansion
1
1
1
An,∞ (a(n) ) = 1 −
+ 0 · n−2 +
+ O(n−4 )
2
3n
45 n3

(n → ∞),

(3)

4!
3!
where the n−2 coefficient vanishes identically via the exact cancellation 72
− 18
= 0.

(b) For every integer n ≥ 3, there exists at least one crossing exponent p0 (n) ∈ [3, ∞) satisfying
An,p0 (n) (a(n) ) = 21−2/p0 (n) , and every sequence of crossing exponents p0 (n) ∈ [3, ∞) satisfies
as n → ∞
!
π2
p0 (n) = (6 ln 2) n − ln 2 +
+ O(n−1 ),
(4)
3 ln 2
1
so the exact optimal asymptotic diagonal resilience slope is c∗ = 6 ln
2 ≈ 0.24044917348 . . . .

(c) For all 13 benchmark dimensions n ∈ {3, 4, 5, 6, 7, 8, 9, 10, 15, 20, 30, 50, 100}, An,p (a(n) ) >
21−2/p at p = plo (n) and An,p (a(n) ) < 21−2/p at p = phi (n) for the exact rational brackets
[plo (n), phi (n)] listed in Table 1. In particular,
p0 (6) ∈

h 19680

1000

,

19740 i
⊂ (19.68, 20),
1000

p0 (7) ∈

h 23790

1000

,

23870 i
⊂ (23.79, 24),
1000

showing that the transition between n = 6 (certified globally resilient at p = 20 by Theorem 1.3)
and n = 7 (certified non-resilient at p = 23.79) brackets p = 20 tightly.
1
Theorem 1.2 (Sharp Unconditional Non-Resilience at Optimal Slope c∗ = 6 ln
2 ). For every real
p
exponent p ≥ 3 and every integer dimension n ≥ 6 ln 2 + 6 (both even and odd n),

An,p (a(n) ) > 21−2/p = An,p (a(2) ),
and hence a(2) fails to maximize vol2n−2 (Bpn (C) ∩ a⊥ ) over SCn−1 .

3


Theorem 1.3 (Unconditional Exact-Slope Quantitative Resilience for p ≥ 20). For every real
exponent p ∈ [20, ∞] and every integer dimension


2 ≤ n ≤ max 6,


p
6 ln 2


(5)

,

every unit vector a ∈ SCn−1 satisfies
An,p (a) ≤ 21−2/p = An,p (a(2) ),
with equality if and only if a ∈ OC (a(2) ).
Theorem 1.4 (Dimension-Free Resilience Away from Delocalized Vectors). For every real exponent
n−1
p ∈ [20, ∞], every
satisfying ∥a∥∞ =
pinteger dimension n ≥ 2, and every unit vector a ∈ SC
max1≤j≤n |aj | ≥ 2/5,
An,p (a) ≤ 21−2/p = An,p (a(2) ),
with equality if and only if a ∈ OC (a(2) ).
Remark 1.5 (Sharpness and Comparison with Prior Literature). Comparing Theorems 1.2 and 1.3,
the resilience boundary in (p, n)-space is now pinned down for all p ≥ 20 to an additive strip of
p
width at most 7 around the exact optimal line n = 6 ln
2:


n ≤ max 6,


p
6 ln 2


=⇒ resilient,

n≥

p
+ 6 =⇒ non-resilient.
6 ln 2
2

In fact, because the second-order shift in (4) is − ln 2 + 3πln 2 ≈ −5.439, the diagonal crossing
p
−1
curve behaves asymptotically as ndiag (p) = 6 ln
2 + 1.308 + O(p ), so Theorem 1.3 tracks the
asymptotic diagonal boundary up to an O(1) additive offset for all p ≥ 20.

2


Elementary Analytic Machinery

A core design goal of this paper is that every analytic estimate entering our exact-Q interval
verifier rests on short, completely elementary proofs requiring no external special-function tables
or black-box asymptotic expansions. Throughout, we write u = 1/p ∈ [0, 1/20] unless stated
otherwise.
Lemma 2.1 (Global Derivative and u-Lipschitz Bounds for γp ). For all u ∈ [0, 1/20] and all
w ≥ 0, the kernel γp (w) in (2) is C ∞ in (w, u) and satisfies
2
|γp′ (w)| ≤ ,
5

1
|γp′′ (w)| ≤ ,
2

2
|γp′′′ (w)| ≤ ,
5

9
|∂u γp (w)| ≤ .
2

(6)

R1 √
Proof. Recall Poisson’s integral γ∞ (x) = π2 −1
1 − v 2 cos(xv) dv. Differentiating m times under
√
(m)
2 R1
the integral gives |γ∞ (x)| ≤ π −1 1 − v 2 |v|m dv, yielding immediately

1
′′
|γ∞
(x)| ≤ ,
4

′′′
|γ∞
(x)| ≤

8
< 0.170.
15π

′ (x) = − 2J2 (x) satisfies |2J (x)/x| ≤ x ≤ 2 for x ∈ [0, 8/5] (from the
For the first derivative, γ∞
2
x
4
5
2
2
alternating series J2 (x) = x8 (1 − x12 + . . . )), |2J2 (x)/x| ≤ x1 ≤ 25 for x ≥ 5/2 (since |J2 (x)| ≤ 21
2
x4
globally), and on x ∈ [8/5, 5/2] the alternating upper bound x4 (1 − x12 + 384
) attains maximum
2
< 0.364 < 5 . Differentiating (2) m times in w yields

|γp(m) (w)| ≤

Γ(1 + (m + 2)u)
(m)
(m)
sup |γ∞
(x)| ≤ sup |γ∞
(x)|
Γ(1 + 2u)
x≥0
x≥0
4

(m = 1, 2, 3),


because Γ(1 + s) is strictly decreasing on s ∈ [0, 0.46] and (m + 2)u ≤ 5/20 = 1/4 < 0.46. This
gives |γp′ | ≤ 2/5, |γp′′ | ≤ 1/4 < 1/2, and |γp′′′ | ≤ 8/(15π) < 2/5.
′ (x) = 2J (x)
For ∂u γp (w), differentiating (2) in u and using the Bessel identity 2γ∞ (x) + xγ∞
0
yields
Z ∞
1
∂u γp (w) =
2J0 (wtu ) (ln t) t2u e−t dt − 2ψ(1 + 2u) γp (w).
Γ(1 + 2u) 0
On u ∈R [0, 1/20], we have |2J0 (x)| ≤ 2, |γp (w)| ≤ 1, |ψ(1 + 2u)| R≤ γEM < 0.578, and
∞
1
2u −t dt < 1.542 (since Γ(1 + 2u) ≥ Γ(1.1) > 0.951, 1 (− ln t)e−t dt < 0.80,
0
Γ(1+2u) 0 | ln t| t e
and

R∞
1

(ln t)t1/10 e−t dt < 0.65), whence
9
|∂u γp (w)| ≤ 2 · 1.542 + 2 · 0.578 = 4.240 < .
2

Lemma 2.2 (Two-Line Watson–Nicholson Global Bessel Decay). For every u ∈ [0, 1/20] and
every w ≥ 12,
 3/2
12
161 Γ(1 + u/2) −3/2
41
.
(7)
|γp (w)| ≤
w
<
100 Γ(1 + 2u)
1000 w
Proof. By Nicholson’s integral identity [12, §13.73], for every y > 0,
J1 (y)2 + Y1 (y)2 =

8
π2

Z ∞
0

4y +v 2

R∞
0

K0 (v) dv =

8 1
J1 (y)2 ≤ 2 ·
π 2y


2

Substituting v = 2y sinh t (so dt = √ dv2
evaluations

K0 (2y sinh t) 1 + 2 sinh2 t dt.

2
v
≤ dv
2y and 1 + 2 sinh t = 1 + 2y 2 ) and using the exact

R∞ 2
π
0 v K0 (v) dv = 2 gives

π
π
+ 2
2 4y


2
1
=
1+ 2 ,
πy
2y


s

|γ∞ (y)| ≤

8
1
1 + 2 y −3/2 .
π
2y


In (2) (for u > 0; the case u = 0 is immediate), split the integral at tw := (8/w)1/u :
• For t ≥ tw , y = wtu ≥ 8, so

q

Γ(1+u/2) −3/2
8
1
.
π (1 + 128 ) < 1.6021, contributing at most 1.6021 Γ(1+2u) w

• For 0 ≤ t ≤ tw , |γ∞ (y)| ≤ 1 contributes at most
1
Γ(1 + 2u)

Z tw
0

t2u e−t dt ≤

1+2u
tw
(8/w)2+1/u
(8/12)20.5 83/2 −3/2
=
≤
w
,
(1 + 2u)Γ(1 + 2u)
(1 + 2u)Γ(1 + 2u)
Γ(1 + 2u)

since 2 + 1/u ≥ 22 and w ≥ 12.
Because (2/3)20.5 83/2 < 0.00557 and Γ(1 + u/2) > 0.985 on u ∈ [0, 1/20], combining both parts
yields


0.00557 Γ(1 + u/2) −3/2 161 Γ(1 + u/2) −3/2
|γp (w)| ≤ 1.6021 +
w
<
w
.
0.985
Γ(1 + 2u)
100 Γ(1 + 2u)
Γ(1+u/2)
−3/2 < 41 across all 50 slabs covering u ∈
At w = 12, Module 1A certifies 161
100 Γ(1+2u) 12
1000
[0, 1/20].

3

Proof of Theorem 1.1: Exact Vanishing O(n−2 ) Law and Phase
Boundary
2

4

w
Proof of Theorem 1.1. (a) Vanishing O(n−2 ) law at p = ∞. From γ∞ (w) = 1 − w8 + 192
−
6
8
w
w
9216 + 737280 − · · · , taking logarithms on the first lobe |w| < j1,1 ≈ 3.8317 yields

ln γ∞ (w) = −

w2
w4
w6
w8
−
−
−
− O(w10 ).
8
384 9216 184320
5


2

3

4

z
z
Indeed, let z = w2 /8, so γ∞ (w) = 1 − z + z3 − 18
+ 180
− · · · . Then

ln γ∞ (w) = −z −

z3
z4
z2
−
−
− O(z 5 ),
6
18 45

1
1
1
1
1
− 18
− 18
where the coefficients follow directly from 13 − 12 = − 16 , − 18
+ 13 − 13 = − 18
, and 180
+ 13 − 14 =
1
− 45
(formally verified in Lean 4.36.0 as thm_L1_c4_exact and thm_L1_o_n_minus_3).
2

In (1) at u = 0 and a = a(n) , substitute x = s8 , so w = √sn =
p
R
R∞
√ n
1 ∞
n
2 0 s γ∞ (s/ n) ds = 2 0 γ∞ ( 8x/n) dx. Dividing by 2:
1
An,∞ (a(n) ) =
2

Z cn

−x

e
0

x2
x3
x4
x5
exp −
−
−
−
O
6n 18n2 45n3
n4

q

8x
n,

z = nx , and

!!

dx + O(e−δn ),

where the tail w ≥ w1 (x ≥ cn) decays exponentially as O(0.133n ) since |γ∞ (w)| ≤ 0.1323 past
the first zero j1,1 (Watson’s lemma). Expanding the second exponential in powers of n−1 :
x4
x3
x2
exp −
−
−
6n 18n2 45n3

!

x2
=1−
+
6n

Integrating term-by-term via
[n−1 ] :
[n−2 ] :
[n−3 ] :

x4 x3
−
72 18

!

x6
1
x5
x4
+
−
+
−
n2
1296 108 45

!

1
+ O(n−4 ).
n3

R ∞ m −x
dx = m! yields:
0 x e

2!
1
=− ,
6
3
3!
24
6
1 1
4!
−
=
−
= − = 0,
72 18
72 18
3 3
6!
5!
4!
5 10
8
1
−
+
−
=− +
−
=+ ,
1296 108 45
9
9
15
45
−

which are all kernel-verified in Lean 4.36.0 (thm_L1_slope_one_third, thm_L1_o_n_minus_3,
and thm_L1_vanishing_n_minus_2).
(b) Existence and uniform asymptotic expansion of the crossing curve p0 (n). First,
we establish existence of a crossing exponent p0 (n) ∈ (2, ∞) for every n ≥ 3. By Oleszkiewicz–
Pełczyński [11], An,∞ (a(n) ) < 2 = limp→∞ 21−2/p strictly for every n ≥ 3. On the other hand,
for n ≥ 7 Theorem 1.2 (whose proof in Section 4 is completely independent of Theorem 1.1)
yields An,3 (a(n) ) > 21−2/3 , while for n ∈ {3, 4, 5, 6} Module 5 certifies An,plo (n) (a(n) ) > 21−2/plo (n)
explicitly (Table 1). Since p 7→ An,p (a(n) ) − 21−2/p is continuous on (2, ∞), the intermediate value
theorem guarantees at least one crossing p0 (n) ∈ (2, ∞) for every n ≥ 3. Furthermore, for all
sufficiently large n, Theorems 1.2 and 1.3 (proved independently below) trap every crossing p0 (n)
inside the linear strip
(6 ln 2)(n − 6) < p0 (n) < (6 ln 2)(n + 1),
so un := 1/p0 (n) = Θ(n−1 ) automatically.
P
k
2
k
Now let u ∈ [0, 1/20] with u = O(n−1 ). Because γp (w) = ∞
k=0 (−1) Rk (u)(w /4) /(k!(k + 1)!)
is an entire function of w whose coefficients Rk (u) are smooth on [0, 1/20] and satisfy |γp (w)| ≥ 0.017
on [0, 3.75] and |γp (w)| ≤ 0.15 on [3.4, ∞) uniformly in u ∈ [0, 1/20] (certified in Module 1), the
Taylor expansion of ln γp (w) around w = 0 holds with uniform remainder on w ∈ [0, 2]:
ln γp (w) = −c2 (u)w2 − c4 (u)w4 − c6 (u)w6 + O(w8 ),
where
the O(w8 ) constant is uniform over u ∈ [0, 1/20]. Substituting x = nc2 (u)w2 (w =
p
x/(nc2 (u))) into (1) and splitting the integral at w = 2 (the tail w ≥ 2 contributes O(e−δn )
2
uniformly in u ∈ [0, 1/20] because |γp (w)| ≤ e−c2 w ≤ e−0.48 on [2, 3.75] and |γp (w)| ≤ 0.15 on
[3.75, ∞)) yields uniformly for u ∈ [0, 1/20]:
1
Γ(1 + 2u)2
An,p (a(n) ) =
2
Γ(1 + 4u)

Z 4nc2 (u)

−x

e
0

x2
x3
x4
exp −λc (u) − µ6 (u) 2 + O 3
n
n
n
6

!!

dx + O(e−δn ),


Table 1: Exact-Q certified crossing brackets p0 (n) ∈ [plo (n), phi (n)] where An,p (a(n) ) = 21−2/p
(Module 5, zero floats), compared against the two-term asymptotic expansion pasymp
(n) =
0
π2
(6 ln 2)n − (ln 2 + 3 ln 2 ).
n

Exact-Q plo (n)

Exact-Q phi (n)

pasymp
(n)
0

Cert. status

3
4
5
6
7
8
9
10
15
20
30
50
100

6200/1000
11600/1000
15460/1000
19680/1000
23790/1000
27930/1000
32070/1000
36210/1000
56900/1000
77600/1000
118900/1000
201500/1000
406000/1000

7250/1000
11800/1000
15540/1000
19740/1000
23870/1000
28020/1000
32170/1000
36330/1000
57150/1000
78000/1000
119800/1000
203600/1000
415000/1000

7.037
11.196
15.355
19.514
23.673
27.832
31.991
36.150
56.944
77.738
119.327
202.505
410.449

PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS
PASS

R2 (u)
c6 (u)
1
where λc (u) = 12 − 3R
2 and µ6 (u) = c (u)3 = 18 + O(u). Crucially, λc (u) has zero linear term
1 (u)
2
2

in u: using ln Γ(1 + z) = −γEM z + π12 z 2 + O(z 3 ),
ln

π2
2π 2 2
R2 (u)
2
3
=
ln
Γ(1+2u)+ln
Γ(1+6u)−2
ln
Γ(1+4u)
=
(4+36−32)
u
+O(u
)
=
u +O(u3 ),
R1 (u)2
12
3
2

whence 2λc (u) = 13 − 4π9 u2 + O(u3 ). Expanding the exponential inside the Laplace integral up to
O(n−3 ) (with uniform error control on x ≤ 4nc2 (u)) and applying the exact O(n−2 ) cancellation
24
6
4!
2
−1
2 λc (0) − 3!µ6 (0) = 72 − 18 = 0 gives, uniformly for u = O(n ),
1
Γ(1 + 2u)2
1
An,p (a(n) ) =
1−
+ O(u2 n−1 + un−2 + n−3 )
2
Γ(1 + 4u)
3n


Γ(1 + 2u)2
1
−3
=
1−
+ O(n ) .
Γ(1 + 4u)
3n


2


2

2π 2
1
1
1
3
−3
−3
Using ln Γ(1+2u)
Γ(1+4u) = − 3 u + O(u ) and ln(1 − 3n + O(n )) = − 3n − 18n2 + O(n ), equating

ln( 21 An,p (a(n) )) = ln(2−2u ) = −(2 ln 2)u at u = un = 1/p0 (n) = Θ(n−1 ) gives
(2 ln 2) un −

1
1
2π 2 2
u =
+
+ O(n−3 ).
3 n 3n 18n2
2

1
Substituting un = 6(ln12)n + nc22 + O(n−3 ) determines 2(ln 2)c2 − 2π3 · 36(ln1 2)2 = 18
, so c2 =
1
π2
2
−1
36 ln 2 + 108(ln 2)3 , and inverting p0 (n) = 1/un = (6 ln 2)n − (6 ln 2) c2 + O(n ) yields (4):

π2
p0 (n) = (6 ln 2) n − ln 2 +
3 ln 2

!

+ O(n−1 ) ≈ 4.158883 n − 5.439252 + O(n−1 ).

(c) Certified crossing brackets. Module 5 of our AST-audited exact-Q certifier encloses

1
(n) ) − 2−2/p at both rational endpoints p (n) and p (n) for all 13 benchmark dimensions
lo
hi
2 An,p (a

via 2nd-order trapezoidal integration on the first lobe [0, 3.75], signed side-lobe summation on
[3.75, 12] (properly tracking sign changes for odd n), and the Watson–Nicholson absolute tail
bound on [12, ∞). All 13 sign changes are certified strictly in Q (Table 1 and Figure 1).

7


4

Proof of Theorem 1.2: Five-Line Elementary Non-Resilience

p
Proof of Theorem 1.2. Let u = 1/p ∈ (0, 1/3] and n ≥ 6 ln
2 + 6 (so n√≥ 7).
Step 1 (Global alternating lower bound). For all y ∈ [0, 80], the alternating series
P
(−1)k
y2
2
k
γ∞ (y) = ∞
k=0 k!(k+1)! (y /4) has non-increasing term magnitudes for k ≥ 3 (since 4(k+1)(k+2) ≤
80
80 = 1), so truncating after k = 3 gives a lower bound:

γ∞ (y) ≥ 1 −

y4
y6
y2
+
−
.
8
192 9216

√
2
2
3
For y > 80, writing v = y 2 /8 > 10, the right-hand side equals 1−v + v3 − v18 = 1−v − v18 (v −6) <
−31 < −1 ≤ γ∞ (y). Thus the bound holds globally for every y ≥ 0.
Step 2 (Term-by-term integration and Γ log-convexity). Integrating against the
2
t2u e−t
probability measure Γ(1+2u)
dt over t ∈ [0, ∞) yields, for all w ≥ 0, setting z := R1 (u)w
≥ 0,
8
γp (w) ≥ 1 − z + α(u) z 2 − β(u) z 3 ,

R2 (u)
,
3R1 (u)2

α(u) :=

β(u) :=

R3 (u)
.
18R1 (u)3

(u)
Γ(1+2u)Γ(1+6u)
By log-convexity of Γ on (0, ∞), RR12(u)
≥ 1, so α(u) ≥ 13 for all u ≥ 0. Moreover,
2 =
Γ(1+4u)2
for u ∈ (0, 1/3],
β(u)
Γ(1 + 8u)Γ(1 + 2u)
1
=
≤ ,
α(u)
6 Γ(1 + 6u)Γ(1 + 4u)
3

because, using the digamma series ψ(1 + x) = −γEM +

P∞

1
1
k=1 ( k − k+x ),

∞
d
Γ(1 + 8u)Γ(1 + 2u) X
12u
8u
4u
ln
=
+
−
du Γ(1 + 6u)Γ(1 + 4u) k=1 (k + 6u)(k + 8u) (k + 4u)(k + 8u) (k + 2u)(k + 4u)


>0

12
8
>
for every u ∈ (0, 1/3] (each summand is strictly positive since (k+6u)(k+8u)
+ (k+4u)(k+8u)
4
(k+2u)(k+4u) for all k ≥ 1 and u ≤ 1/3). Thus β(u)/α(u) attains its maximum on [0, 1/3] at
2

10 Γ(2/3)
1
u = 1/3, where Γ(11/3)Γ(5/3)
6 Γ(3)Γ(7/3) = 27 · Γ(1/3) < 0.254 < 3 . Consequently, for all z ∈ [0, 1] and all
p ≥ 3,


z
z2 z3
γp (w) ≥ 1 − z + α(u)z 2 1 −
≥1−z+
−
> 0.
3
3
9
2

3

Step 3 (Polynomial multiplication and Bernoulli’s inequality). Since ez ≥ 1+z+ z2 + z6
for z ≥ 0, direct polynomial expansion gives, for all z ∈ [0, 1],
e γp (w) ≥
z

z2 z3
1+z+
+
2
6

!

z2 z3
1−z+
−
3
9

!

=1−

z2 z3 z4
z6
z2 z3
−
−
−
≥1−
− ,
6
9
9
54
6
4

1
1
1
1
5
using 19 + 19 + 54
= 13
54 < 4 (notice the z term vanishes identically: − 18 + 18 = 0). Setting
z = x/n ∈ [0, 1] (x ∈ [0, n]) and applying Bernoulli’s inequality (1 − ε)n ≥ 1 − nε yields

s

γp

8x
nR1 (u)

!n

≥e

−x

x2
x3
1−
− 2
6n 4n

!

∀ x ∈ [0, n].

2
Step 4 (Universal odd-n negative tail bound). Since miny≥0 γ∞ (y) > −0.1323 > − 15
,
2u
−t
t e
2
averaging against Γ(1+2u) dt implies γp (w) ≥ − 15 globally for every p > 0 and w ≥ 0. Hence, for
every odd n ≥ 3 (and trivially for even n, where γpn ≥ 0),

Γ(1 + 2u)
2

√
Γ(1 + 2u)
2
s |γp (s/ n)|n ds ≤
·n
√
2
15
{γp (s/ n)<0}


Z

2
=n
15


8

n−2

2−2u ,

n−2 Z ∞
0

w γp (w)2 dw


using the exact L2 identity Γ(1+2u)
2

R∞
0

w γp (w)2 dw = 21 A2,p (a(2) ) = 2−2u .

Step 5 (Assembly). Substituting w =

q

8x
4
nR1 (u) (s ds = R1 (u) dx) into (1) and integrating
R
R
R
over x ∈ [0, n] (using 0n e−x dx = 1 − e−n , 0n x2 e−x dx < 2, 0n x3 e−x dx < 6) gives

1
An,p (a(n) )
3
≥ eh(u) 1 − e−n −
−
21−2u
3n 2n2


2
−n
15


n−2

,

where h(u) := 2u ln 2 + 2 ln Γ(1 + 2u) − ln Γ(1 + 4u). Since h′′ (u) = 8ψ1 (1 + 2u) − 16ψ1 (1 + 4u)
satisfies
h′′′ (u) = 16ψ2 (1 + 2u) − 64ψ2 (1 + 4u) = 32

∞ 
X
k=1

4
1
−
3
(k + 4u)
(k + 2u)3


>0

1/3

4 −1
′′
for all u ∈ [0, 1/3] (as k + 4u < 41/3 (k + 2u) holds whenever u ≤ 4−2·4
1/3 k ≈ 0.711k), h (u)
2

is strictly increasing on [0, 1/3], so h′′ (u) ≥ h′′ (0) = − 4π3 everywhere on [0, 1/3]. Therefore
2
h(u) ≥ (2 ln 2)u − 2π3 u2 , and:
• For p ≥ 12 (u ∈ (0, 1/12]): notice that for fixed u > 0, the lower bound


L(u, x) := e

h(u)

1−e

−x

1
3
−
− 2
3x 2x


2
−x
15


x−2

1
is strictly increasing in x for all x ≥ 7 (every term −e−x , − 3x
, − 2x32 , and −x(2/15)x−2
increases strictly with x on [7, ∞)). Thus, for every integer n ≥ x0 := (6 ln1 2)u + 6, we have
L(u, n) ≥ L(u, x0 ). Setting y := x0 − 6 = (6 ln1 2)u ≥ 6 12
ln 2 > 2.885 (so x0 = y + 6 > 8.885 and
1
u = (6 ln 2)y exactly), we retain the cubic Taylor term from h′′′ (u): since every summand of
P
4
1
h′′′ (u) = 32 ∞
k=1 ( (k+4u)3 − (k+2u)3 ) is positive on [0, 1/12], bounding the positive terms at
u = 1/12 and the negative terms at u = 0 for k = 1, 2, 3 gives
′′′

h (u) ≥ 32


27
−1 +
16


108 1
−
343 8


+


27
1
−
250 27


> 30.3 > 30,

2

2

whence h(u) ≥ (2 ln 2)u − 2π3 u2 + 5u3 on [0, 1/12]. Using eh ≥ 1 + h + h2 (valid for all h ≥ 0,
2
1
) > 0 on (0, 1/12]) gives
and h(u) ≥ u(2 ln 2 − 2π3 · 12
2π 2
4π 2 ln 2
6−
+ 2(ln 2)2 u2 + 5 −
u3
3
3
!

e

h(u)

− 1 + (2 ln 2)u − 6u

2

≥

!

> 0.381 u2 − 4.122 u3 = u2 (0.381 − 4.122u) > 0
7
for all u ∈ (0, 1/12] (as 4.122/12 < 0.344 < 0.381). Since 6/(6 ln 2)2 < 0.3469 < 20
, we obtain

eh(u) ≥ 1 + (2 ln 2)u − 6u2 ≥ 1 +

1
7
−
.
3y 20 y 2

Direct algebraic expansion yields the exact rational identity


1
7
−
1+
3y 20 y 2

1
3
1−
−
3(y + 6) 2(y + 6)2


−1=

14y 2 + 2430y − 4095
.
360 y 2 (y + 6)2

For all y ≥ 2.885, 1430y > 4125 > 4095, so the numerator exceeds 14y 2 + 1000y > 14y 2 ,
14y 2
7
′′
′′
giving main excess > 360y
2 x2 = 180 x2 . Meanwhile, since h (u) < 0 on [0, 1/12] (as h (1/12) =
0

0

8ψ1 (7/6) − 16ψ1 (4/3) < 0), h(u) ≤ (2 ln 2)u ≤ ln62 < 0.116, so eh(u) ≤ e0.116 < 1.13. Hence
eh(u) e−x0 + x0


2
15

x0 −2

≤ 1.13 e−x0 + x0


2
15

x0 −2

<

7
180 x20

7
for all x0 ≥ 8.885 (at x0 = 8.885, the left-hand side is < 1.65 × 10−4 < 4.92 × 10−4 = 180·8.885
2,
2
−x
3
x−2
and x e and x (2/15)
are strictly decreasing on [8.885, ∞)). Hence L(u, n) ≥ L(u, x0 ) >
1.

9


• For p ∈ [3, 12] (u ∈ [1/12, 1/3], n ≥ 7): because h′′ is increasing and h′ (0) > 0 while
h′′ (0) < 0, h is concave on [0, u0 ] and convex on [u0 , 1/3], and in fact h′ (u) > 0 on [0, 0.20]
and h′ (u) < 0 on [0.21, 1/3], so minu∈[1/12,1/3] eh(u) = min(eh(1/12) , eh(1/3) ) = eh(1/12) >
1.0818 (and on [1/8, 1/3], eh(u) ≥ eh(1/3) > 1.0865). For p ∈ [8, 12] we have n ≥ 8, giving
1
3
1.0818(1 − e−8 − 24
) − 8(2/15)6 > 1.011 > 1; for p ∈ [3, 8] we have n ≥ 7, giving
− 128
1
3
1.0865(1 − e−7 − 21
− 98
) − 7(2/15)5 > 1.0001 > 1.

5

Proof of Theorems 1.3 and 1.4: Three-Regime Architecture

Without loss of generality, assume a1 ≥ a2 ≥ · · · ≥ an ≥ 0 with nj=1 a2j = 1, and set tj :=
P
a2j ∈ [0, 1] ( nj=1 tj = 1). Following the exact partition threshold tsplit = 2/5 < 1/2 ≤ 22u−1
(kernel-verified in Lean thm_L5_split_below_half), we partition SCn−1 into three exhaustive
regimes:
√
1. Regime I (Geometric Projection, t1 ≥ 22u−1 ): a1 ≥ 22u−1 .
P

2. Regime II (Partial-Coordinate Kernel, 2/5 ≤ t1 ≤ 22u−1 ): proves Theorem 1.4 uniformly
for all n ≥ 2.
3. Regime III (Hölder Concave-Cubic Gluing, t1 ≤ 2/5): proves Theorem 1.3 for all
n ≤ max(6, ⌊p/(6 ln 2)⌋).

5.1

Regime I: Exact Geometric Projection Bound (a1 ≥

√
22u−1 )

By the geometric projection inequality of König–Koldobsky [7] (Lemma 3.1 of [5]), projecting the
section Bpn (C) ∩ a⊥ onto the orthogonal complement of e1 scales volume by a−2
1 and lands inside
n−1
Bp (C), yielding
An,p (a) ≤

1
1
=
≤ 21−2u
2
t1
a1

whenever t1 ≥ 22u−1 .

Strict inequality holds for t1 > 22u−1 . At the boundary t1 = 22u−1 , for u = 0 (t1 = 1/2) equality
holds if and only if a ∈ OC (a(2) ), while for u > 0 strict inequality An,p (a) < 21−2u follows
immediately from the overlapping Regime II Partial-Coordinate Kernel certificate below (since
t1 = 22u−1 ∈ (1/2, 0.5359] lies strictly inside the smooth corner box δ = 2t1 − 1 ∈ [−0.10, +0.075]
with δ > 0; formalized in Lean as thm_L4_regime_I_gluing).

5.2

Regime II: Dimension-Free Partial-Coordinate Kernel (2/5 ≤ t1 ≤ 22u−1 )

Suppose a21 = t1 ∈ [2/5, 22u−1 ] and nj=2 a2j = 1 − t1 > 0. Applying Hölder’s inequality to the
P
1
n − 1 residual coordinates a2 , . . . , an with exponents rj := 1−t
≥ 1 ( nj=2 r1j = 1) while keeping
a2
P

j

the leading coordinate a1 uncoupled gives
An,p (a) ≤

n
Y

KpC (a1 , rj )1/rj ≤ sup KpC (a1 , r),

(8)

r≥1

j=2

√
p
where the Complex Partial-Coordinate Kernel is defined for a1 ∈ [ 2/5, 22u−1 ] and r ≥ 1 by
KpC (a1 , r) :=

Γ(1 + 2u)
2

Z ∞
0

s

s |γp (a1 s)| |γp (a2 s)|r ds,

a2 :=

1 − a21
.
r

√
Notice that KpC (1/ 2, 1) = A2,p (a(2) ) = 21−2u identically, and KpC (a1 , r) is completely independent
of the ambient dimension n! We decompose the parameter strip (t1 , r) ∈ [2/5, 22u−1 ] × [1, ∞) into
three overlapping regions certified in Module 4 across all 50 slabs of u ∈ [0, 1/20]:
10


Module 4A: Exact First-Lobe Cauchy–Schwarz Smooth-Corner Envelope
Set δ := 2t1 − 1 ∈ [−0.10, +0.075] (covering t1 ∈ [0.45, 0.5375], which contains [0.45, 22u−1 ] for all
u ∈ [0, 1/20] since 21/10−1 < 0.5359 < 0.5375) and ρ := r − 1 ∈ [0, 0.10]. A classic obstruction
C (a , r) is not C 2 at the extremal point (δ, ρ) = (0, 0)
at p = ∞
(u = 0) is that the integral K∞
1
R∞
because 0 s |γ∞ (a1 s)| |γ∞ (a2 s)| ds has slowly decaying s−2 tails when a1 = a2 .
We resolve this completely by splitting
the integral at S0 = 5, which
√
√ lies strictly inside the
first positive lobe for both a1 s ≤ 5 0.5375 < 3.67 < 3.75 and a2 s ≤ 5 0.55 < 3.71 < 3.75! On
175
[S0 , ∞), sincep|γp (w)| ≤ Mtail := 1000
for all w ≥ 3.24 (certified in Module 1A across all 50 slabs)
and a2 S0 ≥ 5 0.4625/1.10 > 3.242, applying Cauchy–Schwarz on [S0 , ∞) yields
Γ(1 + 2u)
2

Z ∞
S0

s |γp (a1 s)| |γp (a2 s)|

1+ρ

where the residual L2 energy Φ2 (W ) := Γ(1+2u)
2
first-lobe formula
Φ2 (W ) = 2−2u −

Γ(1 + 2u)
2

Z W

Φ2 (a1 S0 ) Φ2 (a2 S0 )
,
a1 a2

p

ρ
ds ≤ Mtail
·

R∞

W w γp (w)

2 dw admits the exact zero-tail-error

w γp (w)2 dw = 2−2u −

0

Γ(1 + 2u)
4

Z W2
0

ψp (x)2 dx,

(9)

√
with ψp (x) := γp ( x). Defining the smooth envelope
Γ(1 + 2u)
Up (δ, ρ) :=
2

Z S0
0

s γp (a1 s) γp (a2 s)

1+ρ

ρ
ds + Mtail

Φ2 (a1 S0 ) Φ2 (a2 S0 )
− 21−2u ,
a1 a2

p

we have KpC (a1 , 1 + ρ) − 21−2u ≤ Up (δ, ρ) everywhere on the corner box, Up ∈ C ∞ uniformly down
to u = 0, Up (0, 0) = 0, and ∂δ Up (0, 0) = 0 by exact symmetry a1 ↔ a2 at ρ = 0! Module 4A
certifies via 2nd-order exact-Q quadrature across all 50 slabs that
∂δδ Up (δ, 0) < 0

(δ ∈ [−0.10, +0.075]),

∂ρ Up (δ, ρ) < 0

((δ, ρ) ∈ [−0.10, +0.075] × [0, 0.10]).

By our Lean-verified theorem thm_L4_smooth_corner_uniqueness, this immediately implies
Up (δ, ρ) < 0 everywhere on the wide corner except at (δ, ρ) = (0, 0), giving strict uniqueness of
a(2) !
Module 4B: Gaussian-Factored Exterior (r ∈ [1, 6] outside corner)
Outside thepcorner box with r ∈ [1, 6], naive interval evaluation suffers from rlo /rhi dependency
when a2 = (1 − t1 )/r. We eliminate this completely via the Gaussian-Factored Identity: define
2 −2R (u)
2
2
> 0. Module 1B certifies
ϕp (w) := ec2 (u)w γp (w), where c2 (u) = R18(u) and c4 (u) = 3R1 (u)384
across all 50 slabs that ϕp (w) is positive, strictly decreasing (ϕ′p (w) < 0), and satisfies the zero-loss
4
quartic sub-Gaussian bound ϕp (w) ≤ e−c4 (u)w on the entire first-lobe domain w ∈ [0, 3.75] (via
w6 -factored power-series certification on [0, 1.75] and interval grid certification on [1.75, 3.75],
detailed in Appendix A). Therefore, whenever a1 s ≤ 3.75 and a2 s ≤ 3.75, since a21 + ra22 = 1,
2


ϕp (a1 s) ϕp (a2 s)r

2


ϕp (a1 s) min ϕp (a2 s)rlo , e−c4 (u)(1−t1 ) s /rhi .

s γp (a1 s) γp (a2 s)r = se−c2 (u)s
≤ se−c2 (u)s


2

2 4


Integrating the exact Gaussian weight se−c2 s in closed form over each cell [sk , sk+1 ] and combining
with the Cauchy–Schwarz tail bound on [14, ∞), Module 4B certifies KpC (a1 , r) < 21−2u on the
entire exterior region across all 50 slabs via adaptive branch-and-bound.

11


Module 4C: Infinite Ray Closure (r ≥ 6)
For √
all r ≥ 6 and t1 ∈ [2/5, 22u−1 ], partition [0, ∞) at S∗ := 3.75/a2 = 3.75 r/(1 − t1 ) ≥
2
3.75 10 > 11.85. On [0, S∗ ], a2 s ≤ 3.75 implies |γp (a2 s)|r ≤ e−c2 (1−t1 )s ; because the integrands
R S∗
R 12 R ∞
are non-negative, bounding 0 ≤ 0 + 12 (using |γp (a1 s)| ≤ 1 on [12, ∞), valid regardless of
whether S∗ ≤ 12 or S∗ > 12) gives
p

Γ(1 + 2u)
2

Z S∗
0

Γ(1 + 2u) 12
2
s |γp (a1 s)| e−c2 (1−t1 )s ds
2
0
Γ(1 + 2u) −144c2 (1−t1 )
+
e
.
4c2 (1 − t1 )
Z

s |γp (a1 s)| |γp (a2 s)|r ds ≤

On [S∗ , ∞), where a2 s ≥ 3.75 and |γp (a2 s)| ≤ 15/100, using |γp (a1 s)| ≤ 1 and substituting
w = a2 s yields
Γ(1 + 2u)
2

Z ∞
S∗

15 r−2 Φ2 (3.75)
100
a22
r(15/100)r−2
243 Φ2 (3.75)
=
Φ2 (3.75) ≤
,
·
1 − t1
80000
1 − t1

s |γp (a1 s)| |γp (a2 s)|r ds ≤


243
since r(15/100)r−2 ≤ 6(3/20)4 = 80000
for all r ≥ 6. Summing both bounds gives the r-uniform
enclosure

KpC (a1 , r) ≤

Γ(1 + 2u)
2

Z 12
0

2

s |γp (a1 s)| e−c2 (1−t1 )s ds +

Γ(1 + 2u) −144c2 (1−t1 )
243 Φ2 (3.75)
e
+
·
,
4c2 (1 − t1 )
80000 1 − t1

which Module 4C certifies is strictly below 21−2u for all t1 ∈ [2/5, 22u−1 ] across all 50 slabs,
completing the proof of Theorem 1.4.

5.3

Regime III: Concave Cubic Majorant and Exact-Slope Hölder Gluing
(t1 ≤ 2/5)

Now assume tj = a2j ∈ [0, 2/5] for all j = 1, . . . , n, with
inequality to (1) with exponents rj = 1/tj ≥ 5/2 gives
An,p (a) ≤

n
Y

j=1 tj = 1. Applying full n-fold Hölder’s

Pn



IpC (1/tj )tj = 21−2u exp

j=1

n
X



gp (tj ) ,

(10)

j=1

where IpC (r) := Γ(1+2u)
r 0∞ w|γp (w)|r dw and gp (t) := t ln IpC (1/t)/21−2u for t ∈ (0, 2/5], with
2
gp (0) := 0.


R

Lemma 5.1 (Exact Concave Cubic Majorant on t ∈ [0, 1/10]). For every u ∈ [0, 1/20] and every
t ∈ [0, 1/10],
gp (t) ≤ Qu (t) := A(u) t − B(u) t2 + C(u) t3 ,
(11)
(u)
R2 (u)
1
where, setting λc (u) := cc24(u)
2 = 2 − 3R (u)2 ∈ (0, 1/6],
1

A(u) := 2u ln 2 + 2 ln Γ(1 + 2u) − ln Γ(1 + 4u),
2R2 (u)
1065
B(u) := 2λc (u) = 1 −
,
C(u) :=
λc (u)2 .
2
3R1 (u)
100
Proof. Set r = 1/t ≥ 10 and split IpC (r) at w = 3.75. On [0, 3.75], the certified quartic domination
|γp (w)| ≤ exp(−c2 w2 − c4 w4 ) gives, upon substituting x = rc2 w2 ,
Γ(1 + 2u)
r
2

Z 3.75
0

Γ(1 + 2u)
w|γp (w)| dw ≤
4c2
r

Z ∞

−x −λc tx2

e
0

12

e

Γ(1 + 2u)2
dx = 2
Γ(1 + 4u)

Z ∞
0

2

e−x e−λc tx dx.


2

Using the elementary inequality e−y ≤ 1 − y + y2 for y = λc tx2 ≥ 0 yields
Z ∞
0

2

e−x e−λc tx dx ≤ 1 − 2λc t + 12λ2c t2 .

On [3.75, ∞), Module 1A certifies |γp (w)| ≤ 15/100, and using the trivial exact bound Φ2 (3.75) ≤
Φ2 (0) = 2−2u ≤ 1, for r = 1/t ≥ 10 the tail adds at most r(15/100)r−2 Φ2 (3.75) ≤ 10(0.15)8 <
2.57 × 10−6 . Dividing by the prefactor 2Γ(1 + 2u)2 /Γ(1 + 4u) > 1.97 on u ∈ [0, 1/20], the
1
relative tail contribution is at most 1.97
t−1 (0.15)1/t−2 ≤ 0.01 λ2c t2 uniformly on t ∈ (0, 1/10] (since
t 7→ t−3 (0.15)1/t−2 is strictly increasing on (0, 1/10] with maximum 103 (0.15)8 < 2.57×10−4 , giving
relative ratio < 1.31 × 10−4 < 2.62 × 10−4 < 0.01λ2c as λc > 0.162). Setting θ := λc t ∈ [0, 1/60]
and v := −2θ + 10.65θ2 ∈ [−1/30, 0], direct Taylor expansion gives
ev ≥ 1 + v +

v2 v3
+
≥ 1 − 2θ + (10.65 + 2)θ2 − 22.6θ3 ≥ 1 − 2θ + 12.27θ2 > 1 − 2θ + 12.01θ2 ,
2
6

whence ln(1 − 2λc t + 12.01λ2c t2 ) ≤ −2λc t + 10.65λ2c t2 . Multiplying by t yields (11).
Zero-Calculus Tangent Factorization and Exact-Slope Gluing
For any s ∈ [0, 1/10] and t ∈ [0, 1/10], direct algebra (kernel-verified in Lean as
thm_L2_cubic_majorant_tangent) yields the exact identity
Qu (t) − Qu (s) − Q′u (s)(t − s) = −(t − s)2 B(u) − C(u)(t + 2s) .


(12)

Module 2 certifies across all 50 slabs covering u ∈ [0, 1/20] that:
1. Strict concavity of Qu : Q′′u (t) = −2B(u) + 6C(u)t < 0 on t ∈ [0, 22/100] (so B(u) − C(u)(t +
2s) > 0 for all t, s ∈ [0, 1/10]).
√

2

2. Exact-slope root bound t∗ (u) < (6 ln 2)u: Let t∗ (u) = B− B2C−4AC be the unique positive root
of Qu (t∗ ) = 0.
• On the asymptotic slabs u ∈ [0, 1/100] (p ≥ 100), where Qu ((6 ln 2)u) = O(u3 ) vanishes
to third order as u → 0+ , we factor out u3 analytically via the exact trigamma bound
f ′′ (u) = 8ψ1 (1 + 2u) − 16ψ1 (1 + 4u) ≤ − 1155
100 on [0, 1/100] (whence 2 ln Γ(1 + 2u) − ln Γ(1 +
2 ) and (1/3) − B(u) ≤ 5u2 , proving
4u) ≤ − 1155
u
200
Qu ((6 ln 2)u)
1155
≤ −(6 ln 2)
+ (6 ln 2)2 · 5u + (6 ln 2)3 C(u) < 0
3
u
200

∀ u ∈ (0, 1/100].

• On u ∈ [1/100, 1/20], exact cancellation of the linear 2(ln 2)u term in
1
Qu ((6 ln 2)u)
= f (u) + (6 ln 2)u
− B(u) + (6 ln 2)2 u2 C(u) < 0
(6 ln 2)u
3


is certified directly across all 40 slabs (subdivided into 10 micro-slabs each).
√
3. Global supporting tangent on [9/100, 2/5]:
Setting α∗ (u) := Q′u (t∗ (u)) = −t∗ (u) B 2 − 4AC <

0, we certify gp (t) < α∗ (u) t − t∗ (u) for all t ∈ [9/100, 2/5] across all 50 slabs using our
R
O(∆r2 ) convexity-accelerated bound on F (r) = 012 w|γp (w)|r dw (since F is convex and
decreasing in r, rF (r) ≤ max(rlo F (rlo ), rhi F (rhi )) + 14 (rhi − rlo )(F (rlo ) − F (rhi ))).
Summing gp (tj ) ≤ α∗ (u)(tj − t∗ (u)) over j = 1, . . . , n (Lean thm_L3_jensen_tangent_gluing)
yields
n
X

gp (tj ) ≤ α∗ (u) 1 − n t∗ (u) < 0


j=1
p
6 ln 2
whenever n ≤ t∗ 1(u) , which holds for every integer n ≤ ⌊ 6 ln
2 ⌋ since t∗ (u) < (6 ln 2)u = p !

13


(B) Vanishing O(n−2) Law ( 4!72 − 3!18 = 0)

(A) Global (n, p) Phase Diagram of Complex Polydisc Slicing
Prior resilience record:
p > 1056, n < p/1520
(off-scale by 55 orders)

10−2

Residual from 1 − 31n (log scale)

120

Exponent p

100
80
60
p
Certified Resilient (p ≥ 20, n ≤ max(6, ⌊ 6ln2
⌋))
p
Certified Non-Resilient (n ≥ 6ln2
+ 6)
π2 )
Asymptotic p0(n) = (6ln2)n − (ln2 + 3ln2
Exact-ℚ certified p0(n)
Jakimiuk–König (2025) n ≥ p (p ≥ 140)
Jakimiuk–König (2025) n ≥ 52 p (p ≥ 9)

40
20
5

10

15

20

25

Complex dimension n

10−3
10−4
10−5
10−6
10−7
10−8

30

|12A , ∞(a( )) − (1 − 31 )|
n

n

n

Exact leading residual 451 n−3 (O(n−2) vanishes!)
Reference O(n−2) slope (absent)

101

102

Dimension n (log scale)

Figure 1: Exact (p, n) resilience phase diagram of complex polydisc slicing in ℓnp (C), comparing
our unconditional exact-slope resilience theorem (p ≥ 20, n ≤ max(6, ⌊p/(6 ln 2)⌋)), sharp nonresilience (n ≥ p/(6 ln 2) + 6), the 13 exact-Q certified crossing brackets p0 (n), the asymptotic
curve (4), and the prior Jakimiuk–König [5] bounds.
(A) Regime III: Strict Tangent Domination gp(t) ≤ α * (u)(t − t * (u))

0.75

(B) Uniform Zero-Gap Overlap Across All p ∈ [20, ∞]

Maximal coordinate amplitude a1 = ‖a‖∞

gp(t) and Jensen tangent α * (u)(t

− t * (u))

0.01
0.00

−0.01
−0.02
−0.03

gp(t), p = 20
gp(t), p = 50

−0.04
0.00

gp(t), p =

∞ (u = 0)

0.05

0.10

0.15

0.20

0.25

0.30

Squared coordinate weight t = aj2 ∈ [0, 2/5]

0.35

0.70
0.65
0.60
0.55
Zero-gap overlap window [aker(p), atan(p)]
Regime I cutoff aproj = 2u − 1/2
Regime III upper edge atan(p)
Regime II lower edge aker(p)
Uniform rational split asplit = √ 2/5 ≈ 0.6325

0.50
0.45

0.40

0.00

0.01

0.02

0.03

Inverse exponent u = 1/p ∈ [0, 1/20]

0.04

0.05

Figure 2: Regime III supporting-line geometry on t ∈ [0, 2/5]: exact concave cubic majorant Qu (t)
on [0, 1/10], supporting tangent α∗ (u)(t − t∗ (u)) certifying n ≤ ⌊p/(6 ln 2)⌋, and universal rational
line α6 (t − 1/6) (α6 = −565/10000) certifying n ≤ 6 down to p = 20.
Module 3: Sharp n = 6 Closure on p ∈ [20, 25]
p
For p ≥ 25, ⌊ 6 ln
2 ⌋ ≥ 6 already follows from Module 2. On the remaining 10 slabs u ∈
[40/1000, 50/1000] (p ∈ [20, 25]), Module 3 certifies that the single explicit rational support565
ing line through t0 = 1/6 with constant slope α6 := − 10000
strictly dominates Qu (t) on [0, 1/10]
and strictly dominates gp (t) on [1/10, 2/5]:

565
1
gp (t) < −
t−
10000
6


∀ t ∈ [0, 2/5], ∀ p ∈ [20, 25].

565
Summing over n ≤ 6 gives nj=1 gp (tj ) < − 10000
(1 − n6 ) ≤ 0, proving An,p (a) < 21−2/p strictly for
all n ≤ 6 and all p ∈ [20, 25]. Combining Regimes I, II, and III via Lean’s master gluing theorem
thm_L5_master_three_regime_gluing completes the proof of Theorem 1.3.

P

14


(B) Exact-ℚ Certified Margins Across All 50 Slabs

(A) Regime II Wide Smooth Corner (S0 = 5, Mtail = 0.175)
Certified strict safety margin ( > 0, log scale)

Smooth corner envelope 103 ⋅ Up(δ, ρ)

0

−5
−10
−15
−20
−25

= ∞, ρ = 0.00
p = ∞, ρ = 0.04
p = ∞, ρ = 0.10

= 20, ρ = 0.00
p = 20, ρ = 0.04
p = 20, ρ = 0.10
p

−0.08 −0.06 −0.04 −0.02

p

0.00

0.02

0.04

0.06

Asymmetry parameter δ = 2a12 − 1 ∈ [−0.08, 0.075]

10−1
10−2
10−3
10−4
10−5
Regime III tangent margin −max(gp − ℓu)
Regime II exterior margin −max(Kpℂ − 21 − 2u)
Regime II r ≥ 6 ray margin
Corner radial slope −max ∂ρUp

10−6
10−7

0.08

0.00

0.01

0.02

0.03

0.04

Inverse exponent u = 1/p ∈ [0, 1/20] (50 contiguous slabs)

0.05

Figure 3: Regime II dimension-free closure (a1 ≥ 2/5) and worst-case certified exact-Q margins
across all 50 uniform slabs covering u = 1/p ∈ [0, 1/20].
p

6

Exact-Q Interval Certification and Constructive Lean 4.36.0
Formalization

To eliminate floating-point rounding hazards entirely, our computational certification is implemented in pure arbitrary-precision integer arithmetic (FP = 1012 ) with outwardly rounded interval
primitives (src/fp_iv.py) audited by a strict AST verifier (src/verify_zero_float.py) forbidding all float/complex literals, binary / and ** operators, and floating-point library imports
(math, numpy, scipy, mpmath). All 50 uniform slabs [k/1000, (k + 1)/1000] (k = 0, . . . , 49) cover
u ∈ [0, 1/20] with zero gaps, and every module’s worst-case certified margin is summarized in
Table 2.
Complementing the exact-Q certifier, the algebraic and logical skeleton of the proof
is formally verified in constructive Init-only Lean 4.36.0 (lean/ComplexPolydisc.lean +
lean/AuditAxioms.lean, compiled with -DwarningAsError=true); we emphasize clearly that
Lean verifies the exact rational identities, tangent factorization, three-regime gluing logic, and
slab-partition contiguity, while all continuous analytic inequalities (Modules 1–5) are certified by
the AST-audited exact-Q Python interval verifier detailed in Appendix A:
• 18/18 theorems verified, 0 sorry, 0 Classical.choice, 0 Lean.ofReduceBool (11
theorems depend on no axioms at all; 7 depend only on [propext, Quot.sound]).
• Level 1 (thm_L1_*): Exact rational verification of c4 = 1/384, slope 1/3, vanishing O(n−2 )
cancellation 24/72−6/18 = 0, O(n−3 ) coefficient +1/45, quartic w6 cancellation, and Bernoulli
x3 coefficient 1/9216.
• Levels 2–5 (thm_L2_*–thm_L5_*): Zero-calculus algebraic cubic tangent factorization (12),
strict Jensen tangent-line gluing, Regime II smooth-corner uniqueness, Regime I geometric
projection gluing, master three-regime gluing, kernel-verified gap-free contiguity of all 50
u-slabs covering [0, 1/20] and all 10 Module-3 slabs covering [40/1000, 50/1000], 1974/100 < 20,
and 2/5 < 1/2.

7

Scope, Limitations, and Open Problems

We highlight three precise boundaries of our results and natural open directions:
1. Even vs. odd dimension parity at small n: For even n, γp (w)n ≥ 0 everywhere, whereas
for odd n negative side lobes introduce an exponentially small O(0.133n ) signed correction.
15


Table 2: Summary of AST-audited exact-Q certificate (50 uniform slabs covering u ∈ [0, 1/20])
and cryptographic SHA-256 artifact hashes.
Module

Certified Inequality

Worst-Case Value (Status)

Module 1A (Tail)
Module 1A (Watson)

supw≥3.4 |γp (w)| < 0.15
1.61 Γ(1+u/2)
12−3/2 < 0.041
Γ(1+2u)

≤ 0.135529 (50/50 PASS)
≤ 0.040159 (50/50 PASS)

Module 1B (Quartic, w ≤ 1.75)
Module 1B (Quartic, w ≥ 1.75)
Module 2 (Slope)
Module 2 (Tangent)
Module 3 (n ≤ 6)
Module 4A (Corner)
Module 4B (Exterior)
Module 4C (Ray r ≥ 6)

w6 -factored e−c2 w −c4 w ≥ γp (w)
2
4
min[1.75,3.75] (e−c2 w −c4 w − γp ) > 0
−Qu ((6 ln 2)u) > 0 (u3 -factored on [0, 0.01])
max[0.09,0.40] (gp (t) − α∗ (t − t∗ )) < 0
565
max[0,0.40] (gp (t) + 10000
(t − 16 )) < 0
max ∂δδ Up (δ, 0), max ∂ρ Up < 0
max(KpC − 21−2u ) < 0 on r ∈ [1, 6]
max(KpC − 21−2u ) < 0 on r ≥ 6

2

4

certified > 0 (50/50 PASS)
≥ +9.43 × 10−4 (50/50 PASS)
≥ +7.62 × 10−5 (50/50 PASS)
≤ −8.79 × 10−8 (50/50 PASS)
≤ −8.48 × 10−7 (10/10 PASS)
≤ −1.12 × 10−3 , −3.31 × 10−7
≤ −1.67 × 10−6 (50/50 PASS)
≤ −9.34 × 10−5 (50/50 PASS)

Verified Artifact

Cryptographic SHA-256 Digest

src/fp_iv.py (C01 Pure)
src/cert_complex_polydisc.py
complex_polydisc_certificate.json
lean/ComplexPolydisc.lean (18/18)

20710540abf8314cc97a5d91b12b0610b7415f4242e972b9075e12772c481dc9
3bb1431818ae1762ba731cbc08eace3c554808066854d88cf51cf23ccd25d4a4
6fd7df498492c149c572881aecc9e75983547e1ba0ad7d0287a7459bd73c6e16
0d3292e01be6206e93ea457e72cd938462646315bd0288257634a23d8bf75f2e

Our exact-Q Module 5 brackets rigorously track signed side lobes for odd n (certifying
p0 (3) ∈ [6.20, 7.25] bracketing pasymp
(3) ≈ 7.04, Table 1), and Theorem 1.2 absorbs them
0
uniformly via n(2/15)n−2 .
2. Finite-exponent region 2 < p < 20: Theorem 1.1(c) shows p0 (3) ∈ [6.20, 7.25], p0 (4) ∈
[11.60, 11.80], and p0 (5) ∈ [15.46, 15.54]. Extending our Partial-Coordinate Kernel and
smooth-corner analysis into p ∈ [p0 (n), 20) for n ∈ {3, 4, 5} remains open.
3. Exact critical-curve resilience: Does a(2) remain the global maximizer of An,p (a) over all
a ∈ SCn−1 all the way down to the exact diagonal crossing exponent p = p0 (n) for every n ≥ 3,
or can an asymmetric unit vector beat a(2) strictly before a(n) does at some finite n?

Reproducibility and Availability
The complete source code, AST-audited exact-Q certifier, cryptographic certificate manifest,
adversarial pytest suite, figure-generation scripts, and Init-only Lean 4.36.0 formalization are publicly released under the MIT License at https://github.com/lluiseriksson/
complex-polydisc-slicing-threshold.

A

Exact-Q Interval Quadrature, Slab-Uniformity, and Certification Specification

To ensure that Theorems 1.3 and 1.4 are completely reproducible from the manuscript alone,
this appendix documents every numerical enclosure, derivative remainder, and slab-uniformity
mechanism implemented in src/fp_iv.py and src/cert_complex_polydisc.py.

A.1

Fixed-Point Exact-Q Arithmetic and Alternating Series Enclosures

Every real quantity is enclosed by a pair of integers (a, b) ∈ Z2 representing the exact rational
interval [a/FP, b/FP] with FP := 1012 . All arithmetic operations (add_iv, mul_iv, div_iv,
sqrt_iv, exp_iv, log_iv, gamma_1_plus_iv) use strictly integer floor/ceiling rounding so that
every computed interval is a sound outer enclosure of the exact real value. An AST verifier

16


(src/verify_zero_float.py) enforces zero float/complex literals, zero binary / and ** operators, and zero floating-point library imports across all core verification modules.
For any u-interval U = [ulo , uhi ] ⊂ [0, 1/20], we precompute exact outer enclosures of the series
ratios Rk (U ) = Γ(1 + 2(k + 1)U )/Γ(1 + 2U ) for 0 ≤ k ≤ kmax (kmax = 18 on [0, 3.75], kmax = 28
√
on [0, 12]). Evaluating γp (w) and ψp (x) := γp ( x) via the alternating power series (2) with ratio
x/4
recurrence bk = bk−1 · k(k+1)
avoids fixed-point underflow and uses exact alternating remainder
bounds once term magnitudes decrease (k ≥ 12 on w ≤ 3.75; k ≥ 22 on w ≤ 12).
2
4
To certify the quartic sub-Gaussian domination γp (w) ≤ e−c2 w −c4 w across the entire first-lobe
domain [0, 3.75] for all u ∈ [0, 1/20] without 0/0 loss near w = 0, Module 1B splits [0, 3.75] into
[0, 1.75] and [1.75, 3.75]:
2

4

• On w ∈ [0, 1.75] (m1_q01_ok, 50/50 PASS): expanding e−c2 w −c4 w and γp (w) around w = 0,
the w0 , w2 , and w4 terms cancel identically by definition of c2 = R1 /8 and c4 = (3R12 −
2
3
2R2 )/384. Using the exact alternating lower bound e−y ≥ 1−y+ y2 − y6 for y = c2 w2 +c4 w4 ≥ 0
R2 4
R3
R4
w − 9216
w6 + 737280
w8 , factoring out w6
and the alternating upper bound γp (w) ≤ 1−c2 w2 + 192
2
reduces the inequality on [0, 1.75] to a strictly positive polynomial in w (with leading constant
c32
R3
1
9216 − 6 + c2 c4 > 0, equal to 9216 > 0 at u = 0, verified in Lean thm_L1_quartic_w6_coeff)
certified directly in exact Q over [0, 1.75] across all 50 slabs, together with γp′ (w) < 0 and
ϕ′p (w) < 0.
• On w ∈ [1.75, 3.75] (m1_q138_ok, 50/50 PASS): direct interval verification on 200 uniform
2
4
cells of width 1/100 certifies e−c2 w −c4 w − γp (w) ≥ +9.43 × 10−4 > 0, γp (w) ≥ 0.017 > 0,
γp′ (w) < 0, and ϕ′p (w) < 0.

A.2

Handling Non-Smooth Integrands |γp |r Without Differentiating Across
Zeros

Because |γp (w)|r is non-smooth at the zeros of γp , our certifier never applies smooth quadrature
rules across zeros. Every integral over [0, ∞) is split strictly into three disjoint regimes:
1. Strictly positive first lobe w ∈ [0, 3.75] (x = w2 ∈ [0, 225/16]): Module 1B certifies
across all 50 slabs that γp (w) ≥ 0.017 > 0, γp′ (w) < 0, and ϕ′p (w) < 0 on (0, 3.75]. Hence
f (x) := ψp (x)r is C ∞ and positive on [0, 225/16], with second derivative
f ′′ (x) = r(r − 1)ψp (x)r−2 ψp′ (x)2 + r ψp (x)r−1 ψp′′ (x) ≥ r ψp (x)r−1 ψp′′ (x).
We partition [0, 225/16] = [0, 4] ∪ [4, 225/16] into two uniform zones (M1 = 160 cells of width
h1 = 1/40 on [0, 4], eliminating the Euler–Maclaurin f ′ (0) bias near x = 0, and M2 = 60 cells
of width h2 = 161/960 on [4, 225/16]). On each cell [xk , xk+1 ], the exact one-sided convexity
remainders for the trapezoidal upper bound and midpoint lower bound are
 h3
h
f (xk ) + f (xk+1 ) − f ′′ (ξk )
2
12
xk
 h3
h
′′ 
≤ f (xk ) + f (xk+1 ) +
r ψhi (xk )r−1 max 0, −ψlo
,
2
12
Z xk+1
h3
f (x) dx = h f (xk+1/2 ) + f ′′ (ηk )
24
xk
h3
′′ 
≥ h f (xk+1/2 ) −
r ψhi (xk )r−1 max 0, −ψlo
,
24
Z xk+1

f (x) dx =

′′ on [x , x
where ψlo
k k+1 ] is bounded from below via endpoint/midpoint series evaluations minus

h/100, using |ψ ′′′ (x)| ≤

P∞

k=3

Rk (u)(225/64)k−3
1
64(k−3)!(k+1)! < 0.002 < 100 on [0, 225/16].

17


2. Oscillating side lobes w ∈ [3.75, 12]: Zero-derivative monotone outer enclosure. We
divide [0, 12] into uniform cells [j/S, (j + 1)/S] (S ∈ {80, 160, 200}), enclose γp on each
cell via its midpoint series value plus the certified global Lipschitz radius |γp′ | ≤ 2/5, set
|γp |hi := max(|glo |, |ghi |), and integrate

R (j+1)/S
j/S

w dw = 2j+1
in exact closed form.
2S 2

41
, bounding the tail of IpC (r) by
3. Infinite tail w ∈ [12, ∞): Lemma 2.2 gives |γp (w)| < 1000
r−2
r (41/1000) Φ2 (12) with Φ2 (12) enclosed from (9).

A.3

Reconciling u-Slab Uniformity with Tight Margins

A crucial architectural feature is that the global u-Lipschitz bound |∂u γp | ≤ 9/2 (Lemma 2.1) is
never applied on the first positive lobe [0, 3.75] (which governs the 10−7 -scale margins in Modules 2,
3, and 4A). Instead:
• On [0, 3.75] (Modules 1B, 2, 3, 4A, and 5), every γp (w) and ψp (x) enclosure is computed
directly from the alternating series with interval ratios Rk ([ulo , uhi ]), whose interval width
scales proportionally to ∆u with tiny constant (< 0.15 ∆u near w = 1).
• The bound |∂u γp | ≤ 9/2 (radius 94 ∆u around umid ) is used only on the far side-lobe table
w ∈ [3.75, 12] to avoid alternating-series cancellation at large w; because |γp (w)| < 0.15 there,
raising to power r ≥ 2.5 attenuates this radius by r · 0.15r−1 ≤ 0.02 (and < 10−4 at r = 6).
• Whenever a coarse slab of width ∆u = 10−3 is tight, the certifier automatically subdivides U
into nsub ∈ {4, 6, 8} contiguous micro-slabs (width down to ∆u = 1.25 × 10−4 in Module 3 at
p = 20 and ∆u = 5 × 10−4 in Module 4B for u ≥ 0.04).

A.4

Uniform Handling of (α∗ (u), t∗ (u)) and O(∆r2 ) Convexity Acceleration

On every slab U = [ulo , uhi ] with ulo√> 0, we enclose A(U ), B(U ), C(U ) directly and compute sound
B(U )−

B(U )2 −4A(U )C(U )

interval enclosures t∗ (U ) =
and α∗ (U ) = −t∗ (U ) B(U )2 − 4A(U )C(U ).
2C(U )
On the boundary slab U = [0, 1/1000] containing u = 0, to avoid 0/0 cancellation we use the alreadycertified root bound t∗ (u) ∈ [0, (6 ln 2)uhi ] and evaluate α∗ (U ) = A(U )−2B(U )t∗ (U )+3C(U )t∗ (U )2
(clamped above at 0 since Q′u (t∗ (u)) ≤ 0).
To enclose IpC (r) over a t-cell [tk , tk+1 ] (r ∈ [rlo , rhi ] := [1/tk+1 , 1/tk ]) without first-order
R
derivative widening, observe that F (r) := 012 w|γp (w)|r dw is convex and non-increasing on (2, ∞).
For every r = (1 − θ)rlo + θrhi (θ ∈ [0, 1]),
p

rF (r) ≤ (1 − θ)rlo F (rlo ) + θrhi F (rhi ) + θ(1 − θ)(rhi − rlo ) F (rlo ) − F (rhi ) ,


and using θ(1 − θ) ≤ 14 yields the exact O((rhi − rlo )2 ) outer bound
Γ(1 + 2u)
IpC (r) ≤


2

+ rhi


41
1000


1
max rlo Fhi (rlo ), rhi Fhi (rhi ) + (rhi − rlo ) Fhi (rlo ) − Flo (rhi )
4

rlo −2


Φ2 (12).

Node values (Flo , Fhi ) are reused across adjacent cells, with adaptive 4-way subdivision (down to
width 1/1600 in Module 2 and 1/3200 in Module 3) whenever a coarse cell fails to clear 0.

A.5

Full Specification of Modules 4A, 4B, and 4C

• Module 4A (Corner): Encloses ∂δδ Up (δ, 0) over δ ∈ [−0.10, +0.075] (480-cell midpoint
quadrature on s ∈ [0, 5]) and ∂ρ Up (δ, ρ) over [−0.10, +0.075] × [0, 0.10], using exact meanvalue derivative enclosures of (γp , γp′ , γp′′ ) on [0, 3.75] and 2nd-order trapezoidal enclosures of
d2
2
(Φ2 (W ), Φ′2 (W ), Φ′′2 (W )) via (9) (nquad = 80, remainder ≤ W 6 /(144n2quad ) from | dx
2 ψp (x) | <
1/12).
18


• Module 4B (Exterior, r ∈ [1, 6] outside corner): Covers (t1 , r) ∈ [2/5, 22u−1 ] × [1, 6] \
([0.45, 0.5375] × [1, 1.10]) via adaptive branch-and-bound up to depth 4 (splitting the wider
box dimension or both), splitting s ∈ [0, ∞) at Sext = 14. On s ∈ [0, 14] with uniform step
1/sden (sden ∈ {20, 40, 80} by depth): whenever both a1 s ≤ 3.75 and a2 s ≤ 3.75, we apply the
R (k+1)/s
2
Gaussian-factored bound with precomputed closed-form cell weights k/sden den se−c2,lo s ds;
whenever either a1 s > 3.75 or a2 s > 3.75 (still inside s ≤ 14), we fall back directly to the
2k+1
side-lobe monotone table (|γp (a1 s)|hi , |γp (a2 s)|hi ) with exact cell weight 2s
. On s ∈ [14, ∞),
2
den

Cauchy–Schwarz yields tail bound (15/100)rlo −1

q

Φ2 (14a1,lo )Φ2 (14a2,lo )/(a1,lo a2,lo ).

• Module 4C (Infinite Ray, r ≥ 6): Partitions t1 ∈ [2/5, 22u−1 ] into cells of width 1/200
(adaptively refined to 1/800),R evaluating the r-uniform Gaussian-weighted integral on [0, 12]
2
with closed-form cell weights se−c2,lo (1−t1,hi )s ds (sden ∈ {20, 40}), adding the exact Gaussian
243
tail on [12, ∞) plus 80000
Φ2 (3.75)/(1 − t1,hi ). Across all 50 slabs, the worst-case certified
−5
excess
pis ≤ −9.34 × 10 < 0 (even at the tightest boundary p = 20, t1 = 2/5, where the limit
C ( 2/5, ∞) ≈ 1.863 clears 20.9 ≈ 1.866 by > 3 × 10−3 ).
K20

References
[1] K. Ball, Cube slicing in Rn , Proc. Amer. Math. Soc. 97 (1986), 465–473.
[2] A. Eskenazis, P. Nayar, and T. Tkocz, Resilience of cube slicing in ℓp , Duke Math. J. 173 (2024),
3377–3412.
[3] L. Eriksson, Quantitative resilience of Ball’s ℓp cube slicing and Szarek’s ℓq projection inequalities in
the asymptotic regimes p ≥ 100 and 1 ≤ q ≤ 1.01, AIRR.SCIENCE, ARR-2026-67V91J7X9Q9QMT1J
(2026).
[4] L. Eriksson, Exact-threshold resolution of Ball’s ℓp cube slicing and Szarek’s ℓq projection inequalities,
AIRR.SCIENCE, ARR-2026-0TM06P5GP89B3A96 (2026).
[5] J. Jakimiuk and H. König, Volume of sections of complex ℓnp -balls, Studia Math. 283 (2025), 177–201;
arXiv:2402.12552.
[6] A. Koldobsky and M. Zymonopoulou, Extremal sections of complex lp -balls, 0 < p ≤ 2, Studia Math.
159 (2003), 185–194.
[7] H. König and A. Koldobsky, Volumes of low-dimensional slabs and sections in the cube, Adv. in Appl.
Math. 47 (2011), 894–907.
[8] H. König and A. Koldobsky, On the maximal measure of sections of the n-cube, in Geometric Analysis,
Mathematical Relativity, and Nonlinear Partial Differential Equations, Contemp. Math. 599, AMS
(2013), 123–155.
[9] M. Meyer and A. Pajor, Sections of the unit ball of Lnp , J. Funct. Anal. 80 (1988), 109–123.
[10] K. Oleszkiewicz, On p-pseudostable random variables, Rosenthal spaces and lpn ball slicing, in Geometric
Aspects of Functional Analysis, Lecture Notes in Math. 1807, Springer (2003), 188–210.
[11] K. Oleszkiewicz and A. Pełczyński, Polydisc slicing in Cn , Studia Math. 142 (2000), 281–294.
[12] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge Univ. Press, 1944.

19

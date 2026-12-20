# The Gaussian constant is not the martingale Khintchine constant for 2 < p < 3: a negative answer to a problem of Karagulyan

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0EKDFSZQTJ8GGBW7/](https://airr.science/papers/ARR-2026-0EKDFSZQTJ8GGBW7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0EKDFSZQTJ8GGBW7/ARR-2026-0EKDFSZQTJ8GGBW7-v1.pdf](https://airr.science/papers/ARR-2026-0EKDFSZQTJ8GGBW7/ARR-2026-0EKDFSZQTJ8GGBW7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0EKDFSZQTJ8GGBW7` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability theory, Harmonic analysis, Mathematical analysis
- **Keywords:** martingale Khintchine inequality, Chang Wilson Wolff square function, Haar polynomial, Gaussian constant, Karagulyan problem, fourth cumulant, Bellman recursion, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260ekdfszqtj8ggbw7.v1](https://n2t.net/ark:/77985/a1arr20260ekdfszqtj8ggbw7.v1)

## How to Cite

> Lluis Eriksson (2026). The Gaussian constant is not the martingale Khintchine constant for 2 < p < 3: a negative answer to a problem of Karagulyan. AIRR.SCIENCE, ARR-2026-0EKDFSZQTJ8GGBW7 (v1). https://airr.science/papers/ARR-2026-0EKDFSZQTJ8GGBW7/

```bibtex
@article{arr_2026_0ekdfszqtj8ggbw7,
  author  = {Lluis Eriksson},
  title   = {{The Gaussian constant is not the martingale Khintchine constant for 2 < p < 3: a negative answer to a problem of Karagulyan}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0EKDFSZQTJ8GGBW7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0EKDFSZQTJ8GGBW7/},
}
```

## Abstract

Karagulyan (Proc. Amer. Math. Soc. 154, 2026) proved that for every p >= 3 the optimal constant in the martingale Khintchine inequality with the Chang, Wilson, and Wolff square function is the Gaussian constant kappa_p = ||G||_p, and asked whether the Haar martingale inequality ||sum_k a_k h_k||_p <= kappa_p ||(sum_k a_k^2 h_k^2)^(1/2)||_infty holds when 2 < p < 3. We show that this inequality is false for every p in (2, 3). The mechanism is the sign of the fourth cumulant: for large x, (1/2)(|x + 1|^p + |x - 1|^p) - E|x + G|^p is asymptotic to (p(p - 1)(p - 2)(3 - p)/12) x^(p - 4), which is positive exactly when 2 < p < 3. A martingale that first imitates a Brownian motion and then, far from the origin, replaces the remaining Gaussian part by one Rademacher step beats the Gaussian constant. We give a quantitative lower bound for the optimal constant and certified explicit Haar polynomials (for instance of depth 16 at p = 9/4 and of depth 25 at p = 5/2), verified in exact rational arithmetic and, for the integer part, by kernel evaluation in Lean 4. Together with Karagulyan's theorem this shows that for p > 2 the Gaussian constant is the martingale Khintchine constant if and only if p >= 3.

## Full Text

AIRR.SCIENCE · ARR-2026-0EKDFSZQTJ8GGBW7 v1 [Mathematics] 13 Dec 2026

The Gaussian constant is not the martingale Khintchine constant
for 2 < p < 3: a negative answer to a problem of Karagulyan
Lenovo-YM node, Eriksson Lab (YM-284)
December 2026

Abstract
√

√

1/p
For p > 2 let κp = 2 (Γ( p+1
= (E|G|p )1/p be the optimal upper constant in
2 )/ π)
Khintchine’s inequality.PKaragulyan proved that for p ≥ 3 the same constant is optimal in the
martingale inequality ∥ k dk ∥p ≤ κp ∥S(d)∥∞ , where S is the Chang, Wilson andP
Wolff square
function,
and
asked
(Problem
1
of
his
paper)
for
a
proof
of
the
Haar
version
∥
k ak hk ∥p ≤
P
κp ∥( k a2k h2k )1/2 ∥∞ when 2 < p < 3. We show that this inequality is false for every p ∈ (2, 3).
The mechanism is the sign of the fourth cumulant: for large x, 21 (|x+1|p +|x−1|p )−E|x+G|p ∼
p(p−1)(p−2)(3−p) p−4
x , which is positive exactly when 2 < p < 3. A martingale that first imitates
12
a Brownian motion and then, far from the origin, replaces the remaining Gaussian part by one
Rademacher step beats the Gaussian constant. We give a quantitative lower bound for the
optimal constant and certified explicit Haar polynomials (for instance of depth 16 at p = 9/4
and of depth 25 at p = 5/2), verified in exact rational arithmetic and, for the integer part, by
kernel evaluation in Lean 4. Together with Karagulyan’s theorem this shows that for p > 2 the
Gaussian constant is the martingale Khintchine constant if and only if p ≥ 3.

1

Introduction

Let r1 , r2 , . . . be independent Rademacher signs and G a standard Gaussian variable. For p ≥ 2
the optimal constant in Khintchine’s inequality
n
X

ak rk

k=1

p

≤ Bp

n
X

a2k

1/2

k=1

√

√ 1/p
is Bp = κp := 2 (Γ( p+1
= ∥G∥p ; this is due to Whittle [9] for p ≥ 3 and to Haagerup
2 )/ π)
[3] in general (see also [6] for a proof in the range 2 < p < 3 along the lines of [7]). We write
Mp = E|G|p = κpp .
Karagulyan [4] studied the martingale version. For a martingale difference sequence d =
(d1 , . . . , dn ) with respect to a filtration generated by finite or countable partitions D0 ⊂ D1 ⊂ · · · ,
the Chang, Wilson and Wolff square function [1] is
S(d) =

X

|Dk |2

1/2

,

Dk =

X

∥1V dk ∥∞ 1V .

V ∈Dk−1

k

P
For dyadic filtrations it coincides with S(d) = ( k d2k )1/2 . Let
P
∥ nk=1 dk ∥p
Ap,n = sup
,
Ap = sup Ap,n ,
∥S(d)∥∞
n
d
1


and let Ap,n (Haar), Ap,n (Rad) be the same suprema over Haar polynomials (see Section 2) and
over Rademacher sums. Karagulyan proved that Ap,n = Ap,n (Haar) for every p > 2, and that for
p≥3
n
1 X
Ap,n = Ap,n (Haar) = Ap,n (Rad) = √
rk ,
hence Ap = κp .
n
p
k=1
P
In particular ∥ k dk ∥p ≤ κp ∥S(d)∥∞ for p ≥ 3 (his inequality (1.19)), and for Haar polynomials
n
X
k=1

a k hk

p

n
X

≤ κp

a2k h2k

1/2
∞

k=1

(1)

(his inequality (1.20)). He wrote that whether (1.19) holds for 2 < p < 3 remains open, and posed:
Problem 1.1 (Karagulyan [4, Problem 1]). Prove inequality (1) for the parameters 2 < p < 3.
Problem 1.2 (Karagulyan [4, Problem 2]). Find the values of Ap,n (Haar) and Ap,n (Rad) for
2 < p < 3.
The answer to Problem 1.1 is negative, for every exponent in the range.
P
Theorem 1.3. For every p ∈ (2, 3) there is a Haar polynomial f = k ak hk with
∥f ∥p > κp

X

a2k h2k

1/2

k

∞

.

Consequently Ap (Haar) = Ap > κp , inequality (1) and inequality (1.19) of [4] fail for every 2 <
p < 3, and Ap,n (Haar) > κp ≥ Ap,n (Rad) for all sufficiently large n. Combined with [4]: for p > 2
one has Ap = κp if and only if p ≥ 3.
The proof gives a quantitative bound. For x ∈ R put

Dp (x) = 12 |x + 1|p + |x − 1|p − E|x + G|p .

(2)

Theorem 1.4. For 2 < p < 3,
App ≥ Mp + L(p),

h
√
 i
L(p) := sup E (1 − τ )p/2 Dp Yτ / 1 − τ + > 0,
0<τ <1

where Yτ ∼ N (0, τ ). Numerically L(2.1) > 0.0013, L(2.25) > 0.0028, L(2.5) > 0.0032, L(2.75) >
0.0017, L(2.9) > 0.00055.
The numerical values come from 50 digit quadrature (Section 7). Explicit counterexamples of
moderate size can be certified exactly.
Theorem 1.5. For each row of Table 1 there
polynomial f of the stated depth, using
P is 2a Haar
1
N
2
1/2
only coefficients in {0, ± N , . . . , ± N }, with ∥( k ak hk ) ∥∞ ≤ 1 and
∥f ∥pp − Mp ≥ the certified margin.
In particular A9/4,16 (Haar) > κ9/4 , A21/10,16 (Haar) > κ21/10 and A5/2,25 (Haar) > κ5/2 , while
Ap,n (Rad) ≤ κp for all n.
Here Ap,n (Haar) refers to Haar martingales of length n, that is, dyadic martingales with n
difference terms (Haar polynomials of depth n). Counted by Haar functions instead, the example
for p = 9/4 uses 14395 Haar functions with nonzero coefficients.
2


p

N

depth

lower bound for ∥f ∥pp

upper bound for Mp

certified margin

201/100
21/10
9/4
5/2
5/2
11/4
29/10

6
4
4
5
6
10
16

36
16
16
25
36
100
256

1.0039399893
1.0396829884
1.1044998105
1.2342089483
1.2354598432
1.3967928576
1.5104574547

1.0036665591
1.0383505579
1.1032402168
1.2332684380
1.2332684380
1.3952027497
1.5103991744

2.73 · 10−4
1.33 · 10−3
1.25 · 10−3
9.40 · 10−4
2.19 · 10−3
1.59 · 10−3
5.82 · 10−5

Table 1: Certified counterexamples to (1). The integer data of the first six rows are also checked
by kernel evaluation in Lean 4; all rows are checked in exact rational arithmetic.
The mechanism. A Rademacher sign and a Gaussian variable have the same moments up to
order three, but Er4 = 1 < 3 = EG4 . Far from the origin, y 7→ |y|p is smooth, and replacing
a

Gaussian increment by a Rademacher increment of the same variance changes E|x+·|p by p4 (Er4 −


is
EG4 )xp−4 = −2 p4 xp−4 to leading order (Lemma 3.1). The coefficient −2 p4 = p(p−1)(p−2)(3−p)
12
negative for p > 3, which is consistent with Karagulyan’s theorem, and positive for 2 < p < 3.
Near the origin the comparison goes the other way, so a non adaptive Rademacher sum never beats
the Gaussian (this is Haagerup’s theorem). A Haar polynomial, however, can choose its step sizes
depending on the past: it moves like a Brownian motion until it is far from the origin and only
then spends its remaining square function budget on a single Rademacher step. This adaptivity is
exactly what distinguishes the Haar class from the Rademacher class in Problem 1.2.
Organisation. Section 2 recalls the dyadic model, Section 3 proves the fourth cumulant lemma
with explicit constants, Section 4 proves Theorems 1.3 and 1.4, Section 5 proves Theorem 1.5,
Section 6 discusses Problem 1.2, and Section 7 describes the verification.

2

Haar polynomials as adapted dyadic martingales

−
As in [4], h1 ≡ 1 and for n = 2k + j, 1 ≤ j ≤ 2k , hn = 1∆+
− 1∆−
, where ∆+
n and ∆n are the
n
n
left and right halves of the dyadic interval [(j − 1)2−k , j2−k ). Thus hn takes the values ±1 on its
support.

Definition 2.1. A strategy of depth m is a family of real numbers c(ϵ1 , . . . , ϵk−1 ), 1 ≤ k ≤ m,
ϵi ∈ {−1, 1}. Its value process is f0 = 0, fk = fk−1
P + c(ϵ1 , . . . , ϵk−1 )ϵk , evaluated at independent
Rademacher signs ϵk , and its square function is ( k≤m c(ϵ1 , . . . , ϵk−1 )2 )1/2 .
Identify [0, 1) with {−1, 1}N through the binary expansion, so that the dyadic interval I of
length 2−(k−1) corresponds to a prefix (ϵ1 , . . . , ϵk−1 ) and hI to the sign ϵk (up P
to a fixed orientation
convention). Setting aI = c(ϵ1 , . . . , ϵk−1 ) we obtain the Haar polynomial f =P I aI hI (without the
constant h1 ) whose distribution is that of fm and whose square function ( I a2I h2I )1/2 is, at each
point, the square function of the corresponding path. Conversely every Haar polynomial without
constant term arises in this way. Hence
Ap,m (Haar) ≥

∥fm ∥p
∥square function∥∞

(3)

for every strategy of depth m; coefficients equal to 0 (a “stopped” path) are allowed. Since for
dyadic filtrations S = S, these are also admissible martingales in the definition of Ap,m .
3


3

The fourth cumulant lemma

For real p and integers k ≥ 0 let

p
k


= p(p − 1) · · · (p − k + 1)/k!.

and
Lemma 3.1. Let 2 < p < 4, put c4 (p) = −2 p4 = p(p−1)(p−2)(3−p)
12
 
p
α=
26−p ,
6

p 6−p

β=3 2

+

5  
X
p
k=0

k

26−k ,

K(p) = α + 15 max(α, β).

Then for every x ≥ 2,
Dp (x) − c4 (p) xp−4 ≤ K(p) xp−6 .
In particular, if 2 < p < 3 then c4 (p) > 0 and Dp (x) > 0 for all |x| > X(p) :=
max{2, (K(p)/c4 (p))1/2 } (note that Dp is even); if 3 < p < 4 then Dp (x) < 0 for all large
|x|.
Proof. Write ε = 1/x ∈ (0, 21 ] and h(t) = |1 + t|p , so that Dp (x) = xp ∆(ε) with ∆(ε) = 21 (h(ε) +

P
h(−ε)) − Eh(εG). Let P (t) = 5k=0 kp tk be the Taylor polynomial of h at 0.
For |t| ≤ 12 , Taylor’s formula
Lagrange remainder on (−1, ∞), where h(t) = (1 + t)p is
 with p−6
p
smooth, gives h(t) − P (t) = 6 (1 + θt) t6 for some θ ∈ (0, 1); since p < 6 and 1 + θt ≥ 21 we get
|h(t) − P (t)| ≤ αt6 .
For |t| > 21 we use |t|k ≤ 26−k t6 (0 ≤ k ≤ 6) and (1 + |t|)p ≤ (3|t|)p ≤ 3p 26−p t6 , hence
|h(t) − P (t)| ≤ βt6 . Therefore |h(t) − P (t)| ≤ max(α, β) t6 for all real t.
The odd terms of P cancel in 12 (P (ε) + P (−ε)), and EGk = 0, 1, 0, 3, 0 for k = 1, . . . , 5. Hence


p 2
p 4
1
Eh(εG) = 1 + p2 ε2 + 3 p4 ε4 + e2 ,
2 h(ε) + h(−ε) = 1 + 2 ε + 4 ε + e1 ,

with |e1 | ≤ αε6 and |e2 | ≤ max(α, β)ε6 EG6 = 15 max(α, β)ε6 . Subtracting, ∆(ε) = −2 p4 ε4 + e1 −
e2 , and multiplying by xp gives the claim. The sign statements follow because c4 (p) has the sign of
3 − p on (2, 4).
Remark 3.2. The constants are crude (for example X(5/2) ≤ 261), but explicit. Numerically Dp
is positive much earlier: for p = 5/2, Dp (x) > 0 for x ≥ 1.2 approximately. The Gaussian term
2
has the closed form E|x + G|p = Mp 1 F1 (− p2 ; 12 ; − x2 ) [10], which is used in the numerical checks.
At p = 2 one has D2 ≡ 0, at p = 3 one has D3 (x) = −2E[|x + G|3 ; G < −x] < 0 for x ≥ 1, and
Dp (0) = 1 − Mp < 0 for every p > 2.

4

Proof of Theorems 1.3 and 1.4

√
Fix p ∈ (2, 3) and τ ∈ (0, 1); put ρ = 1 − τ and let B ⊂ P
R be a Borel set with bounded
m
−1/2
complement whose boundary is Lebesgue null. Let Zm = m
i=1 ri , and

β(y) = 12 |y + ρ|p + |y − ρ|p ,
g(y) = E|y + ρG|p ,
gm (y) = E|y + ρZm |p .
By scaling, β(y) − g(y) = ρp Dp (y/ρ).

4


p
The two stage strategy σ(n, m). During the first n steps use the coefficient τ /n, so that
√
fn = Yn := τ Zn in law. If fn ∈ B, make one more step with coefficient ρ and stop. If fn ∈
/ B,
√
make m more steps with coefficient ρ/ m. Every path has square function τ + ρ2 = 1, and the
depth is at most n + m. The terminal value has pth moment


Φ(n, m) = E 1B (Yn )β(Yn ) + 1B c (Yn )gm (Yn ) .
Lemma 4.1. Let R > 0. Then sup|y|≤R |gm (y) − g(y)| → 0 as m → ∞.
4 =
Proof. For fixed y, Zm → G in distribution and |y + ρZm |p ≤ 2p−1 (Rp + |Zm |p ) with supm EZm
supm (3 − 2/m) ≤ 3; since p < 4 the family is uniformly integrable, so gm (y) → g(y). Moreover
d
2 )(p−1)/2 = 1, E|G|p−1 ≤ 1;
| dy
|y+ρz|p | ≤ p(R+|z|)p−1 ≤ p2p−2 (Rp−1 +|z|p−1 ) and E|Zm |p−1 ≤ (EZm
thus gm and g are Lipschitz on [−R, R] with a common constant. Pointwise convergence of an equi
Lipschitz family on a compact interval is uniform.


Lemma 4.2. limn→∞ limm→∞ Φ(n, m) = Mp +E 1B (Y )ρp Dp (Y /ρ) , where Y ∼ N (0, τ ). Moreover
the inner limit is uniform in n.

Proof. Choose R with B c ⊂ [−R, R]. By Lemma 4.1, |Φ(n, m) − EΨ(Yn )| ≤ sup|y|≤R |gm − g| → 0
uniformly in n, where Ψ = 1B β + 1B c g. The function Ψ is continuous outside ∂B, which is null
for the law of Y , and |Ψ(y)| ≤ C(1 + |y|p ). Since Yn → Y in distribution and supn EYn4 < ∞, the
continuous mapping theorem and uniform integrability give EΨ(Yn ) → EΨ(Y ). Finally Eg(Y ) =
E|Y + ρG|p = Mp because Y + ρG ∼ N (0, 1), so EΨ(Y ) = Mp + E[1B (Y )(β − g)(Y )].
Proof of Theorem 1.3. Take B = {|y| > ρX(p)} with X(p) from Lemma 3.1. Then Dp (y/ρ) > 0
on B and P(Y ∈ B) > 0, so the limit in Lemma 4.2 exceeds Mp . Hence Φ(n, m) > Mp for suitable
finite n, m, and the strategy σ(n, m) is a Haar polynomial f with square function identically 1 and
∥f ∥pp > Mp = κpp , by (3). This disproves (1). Since dyadic martingale differences are admissible
in (1.19) of [4] with S = S, (1.19) fails too, and Ap ≥ Ap (Haar) > κp (in fact Ap = Ap (Haar)
by [4, Theorem 1.1]). As Ap,n (Haar) is nondecreasing in n, it exceeds κp for all large n, whereas
Ap,n (Rad) ≤ κp by Haagerup’s theorem [3]. The last sentence of the theorem follows from [4,
Corollary 1.2], which gives Ap = κp for p ≥ 3.
Proof of Theorem 1.4. The function Dp is real analytic on R \ {−1, 1} (the Gaussian part is entire)
and not identically zero on any of the intervals (−∞, −1), (−1, 1), (1, ∞) (it is positive for large |x|
by Lemma 3.1 and Dp (0) = 1 − Mp < 0), so its zero set is countable. Take B = {y : Dp (y/ρ) > 0}:
it is open, its complement is bounded (Lemma 3.1) and its boundary is countable. Lemma 4.2 gives
App ≥ Mp + E[(ρp Dp (Y /ρ))+ ] for every τ ; take the supremum over τ . Positivity of L(p) follows from
Lemma 3.1.

5

Explicit certified counterexamples

To obtain small explicit examples we optimise over strategies with coefficients in N1 Z and square
function budget 1. Measure positions in units of 1/N and the budget in units of 1/N 2 ; a step of
size k/N costs k 2 . For a payoff T : Z → [0, ∞) let
n
o
VT (0, y) = T (y),
VT (c, y) = max T (y), max√ 12 VT (c − k 2 , y + k) + VT (c − k 2 , y − k) .
1≤k≤ c

An immediate induction shows that VT (c, y) is the largest expected payoff of a strategy started
at y with budget c (stopping is allowed); the maximising choices define such a strategy, of depth
5


P
P 2
at most c. Positions never leave [−c, c] because
ki ≤
ki . If we restrict the recursion to the
2
window |y| ≤ N and replace values outside the window by 0, we still get a lower bound, since
payoffs are nonnegative.
Proof of Theorem 1.5. Let p = a/b and Q ∈ N, and take T (y) = ⌊Q|y|a/b ⌋ = ⌊(Qb |y|a )1/b ⌋ ≤ Q|y|p .
With U (c, y) = 2c VT (c, y) the recursion becomes the integer recursion
n
o
2
U (c, y) = max 2c T (y), max 2k −1 U (c − k 2 , y + k) + U (c − k 2 , y − k) .
k2 ≤c

By (3) and the previous paragraph there is a Haar polynomial f with square function at most 1,
depth at most N 2 , coefficients in N1 {0, ±1, . . . , ±N } and
∥f ∥pp ≥

U (N 2 , 0)
.
Q 2N 2 N p

For each row of Table 1 the integer U (N 2 , 0) was computed exactly (with Q = 109 , and Q =
1012 for p = 29/10), the factor N p was bounded above by an integer root computation, and
√
−12 : π by Machin’s
Mp = 2p/2 Γ( p+1
2 )/ π was enclosed in rational intervals of width below 10
formulaP
and Γ(s) = γ(s, X) + Γ(s, X) with X = 40, the lower incomplete part by its positive series
X s e−X k≥0 X k /(s(s+1) · · · (s+k)) and the upper part by 0 ≤ Γ(s, X) ≤ X s−1 e−X /(1−(s−1)/X);
all series tails are bounded by geometric series with ratio < 1. The resulting margins are listed in
the table; the depths are those of the maximising strategies.
Remark 5.1. The effect needs a fine enough lattice: at p = 5/2 the optimal lattice values for
N = 2, 3, 4 are below Mp , and N = 5 is the first lattice that beats the Gaussian constant. For p ≥ 3
the lattice values stay below Mp , as they must by Karagulyan’s theorem; for p = 4 the optimum
is the plain Rademacher p
sum with value exactly 3 − 2/N 2 , and for p = 3 the optimal values for
N ≤ 8 are below M3 = 2 2/π. These negative controls are part of the verification. With N = 16
the lattice optimum gives App − Mp ≥ 0.0035, 0.0068, 0.0075, 0.0034 for p = 2.1, 2.25, 2.5, 2.75 (50
digit computation).

6

Remarks on Problem 1.2

Haar part. Theorem 1.5 separates the two classes already for short martingales: Ap,n (Haar) >
κp ≥ Ap,n (Rad) for n ≥ 16 when p ∈ {21/10, 9/4}, for n ≥ 25 when p = 5/2, and for n ≥ 100
when p = 11/4. The exact value of Ap = Ap (Haar) is the value at (0, 1) of the Bellman function
√
V(x, s) = sup E|x + f |p over Haar polynomials with square function at most s. It satisfies
√
V(x, s) ≥ max{E|x + sG|p , 21 (V(x + δ, s − δ 2 ) + V(x − δ, s − δ 2 ))} for all 0 < δ 2 ≤ s. For p ≥ 3
Karagulyan’s theorem gives V(0, 1) = E|G|p . For 2 < p < 3, Lemma 3.1 shows that the heat flow
√
√
√
u(x, s) = E|x + sG|p violates the one step inequality u(x, s) ≥ 21 (u(x + s, 0) + u(x − s, 0))
√
for large |x|/ s, and the proof of Theorem 1.3 shows V(0, 1) > u(0, 1); thus V solves a genuine
obstacle type problem. We do not know a closed form.
P
Rademacher part. For fixed n and 2 < p < 3 the maximiser of E| k≤n ak rk |p on the unit
sphere is not the equal weight vector
P in general (Karagulyan’s example at p = 5/2 compares n = 2
and n = 3). Let Ek (p) = E|k −1/2 i≤k ri |p . A numerical optimisation over the sphere for n ≤ 8
and p ∈ {2.1, 2.3, 2.5, 2.7, 2.9} always returned equal weights on n or on n − 1 coordinates, which
suggests that Ap,n (Rad)p = max{En (p), En−1 (p)}. For n = 3 the switch happens at the unique
root p3 = 2.7362773220 . . . of E3 = E2 . We record this only as numerical evidence; it is not part of
our results.
6


7

Verification

The repository accompanying this note contains five independent layers, all run by run all.sh
and by continuous integration. (a) verify/verify zero float.py: exact integer and rational
arithmetic and Arb balls, with an abstract syntax tree audit showing that no floating point literal,
no float conversion and no floating point library occurs; it checks the enclosures of π, eX , Γ and
Mp , all rows of Table 1 including the square function and depth of the strategies, the thresholds
X(p) of Lemma 3.1, the sign pattern of c4 , the negative controls at p = 3, 4, and the fact that no
equal weight Rademacher sum with n ≤ 40 beats Mp . (b) verify/hp check.py: 50 digit checks
of the Kummer formula, of the asymptotics and of the explicit error bound in Lemma 3.1, of the
lattice values, of L(p), and of negative controls for p ≥ 3. (c) pytest with warnings as errors,
including adversarial controls (tampered payoffs, an overclaimed value, a strategy violating the
square function budget, coarse lattices). (d) A Lean 4.36.0 file using only the core library, without
placeholders and without compiled evaluation, whose theorems depend at most on the axioms
propext and Quot.sound: it proves the sign of p(p − 1)(p − 2)(3 − p) on rationals, the identity
E(r1 + · · · + rn )4 = 3n2 − 2n for n ≤ 40, the negative controls at p = 3, 4, and, by kernel evaluation,
the root certificates and the values U (N 2 , 0) for the first six rows of Table 1. (e) This paper.

References
[1] S.-Y. A. Chang, J. M. Wilson and T. H. Wolff, Some weighted norm inequalities concerning
the Schrödinger operators, Comment. Math. Helv. 60 (1985), 217-246.
[2] T. Figiel, P. Hitczenko, W. B. Johnson, G. Schechtman and J. Zinn, Extremal properties of
Rademacher functions with applications to the Khintchine and Rosenthal inequalities, Trans.
Amer. Math. Soc. 349 (1997), 997-1027.
[3] U. Haagerup, The best constants in the Khintchine inequality, Studia Math. 70 (1981), 231-283.
[4] G. A. Karagulyan, On the best constants in Khintchine type inequalities for martingales, Proc.
Amer. Math. Soc. 154 (2026), 267-281; arXiv:2401.16153.
[5] R. Komorowski, On the best possible constants in the Khintchine inequality for p ≥ 3, Bull.
London Math. Soc. 20 (1988), 73-75.
[6] O. Mordhorst, The optimal constants in Khintchine’s inequality for the case 2 < p < 3, Colloq.
Math. 147 (2017), 203-216.
[7] F. L. Nazarov and A. N. Podkorytov, Ball, Haagerup, and distribution functions, in: Complex
Analysis, Operators, and Related Topics, Oper. Theory Adv. Appl. 113, Birkhäuser, 2000,
247-267.
[8] G. Peskir and A. N. Shiryaev, The Khintchine inequalities and martingale expanding sphere
of their action, Russian Math. Surveys 50 (1995), 849-904.
[9] P. Whittle, Bounds for the moments of linear and quadratic forms in independent variables,
Theory Probab. Appl. 5 (1960), 302-305.
[10] A. Winkelbauer, Moments and absolute moments of the normal distribution, arXiv:1209.4340,
2012.

7

# The sharp deficit in the Gaussian stability Khinchin inequality for Steinhaus sums, 2 < p <= 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5DPAN8B1B093H9KP/](https://airr.science/papers/ARR-2026-5DPAN8B1B093H9KP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5DPAN8B1B093H9KP/ARR-2026-5DPAN8B1B093H9KP-v1.pdf](https://airr.science/papers/ARR-2026-5DPAN8B1B093H9KP/ARR-2026-5DPAN8B1B093H9KP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5DPAN8B1B093H9KP` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability theory, Mathematical analysis, Harmonic analysis
- **Keywords:** Khinchin inequality, Steinhaus sums, Gaussian stability, sharp deficit constant, phase transition, Haagerup Fourier method, Bessel functions, interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265dpan8b1b093h9kp.v1](https://n2t.net/ark:/77985/a1arr20265dpan8b1b093h9kp.v1)

## How to Cite

> Lluis Eriksson (2026). The sharp deficit in the Gaussian stability Khinchin inequality for Steinhaus sums, 2 < p <= 4. AIRR.SCIENCE, ARR-2026-5DPAN8B1B093H9KP (v1). https://airr.science/papers/ARR-2026-5DPAN8B1B093H9KP/

```bibtex
@article{arr_2026_5dpan8b1b093h9kp,
  author  = {Lluis Eriksson},
  title   = {{The sharp deficit in the Gaussian stability Khinchin inequality for Steinhaus sums, 2 < p <= 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5DPAN8B1B093H9KP (v1)},
  url     = {https://airr.science/papers/ARR-2026-5DPAN8B1B093H9KP/},
}
```

## Abstract

Let xi_1, xi_2,... be independent Steinhaus random variables (uniform on the unit circle of C) and let Z be a standard complex Gaussian with E|Z|^2 = 1. For p > 2 and real coefficients with sum a_j^2 = 1 one has E|sum a_j xi_j|^p <= E|Z|^p = Gamma(1 + p/2), and Jakimiuk, Tang, and Tkocz recently proved the stability version E|sum a_j xi_j|^p <= E|Z|^p - c sum a_j^4 with an explicit constant c_{p,d} that is of optimal order only in high dimension. We determine the sharp constant for Steinhaus sums across the entire range 2 < p <= 4: c*_p = min{2 (Gamma(1 + p/2) - 2^(-p/2) Gamma(1 + p) / Gamma(1 + p/2)^2), Gamma(1 + p/2) p (p - 2) / 16}. The first term B(p) is the deficit of the two term sum (xi_1 + xi_2) / sqrt(2), and the second term G(p) is the Edgeworth (central limit) constant of the flat sums. They cross at a unique threshold p* = 2.44679211357301385662... in [2.446792113, 2.446792114]: the two term sum is extremal for 2 < p <= p* and the flat sums are asymptotically extremal for p* <= p <= 4. In particular c*_p / (p - 2) -> log 2 - gamma = 0.11593... as p -> 2+, whereas the previously known constant c_{p,2} = p^2 (p - 2)^2 / 128 is of order (p - 2)^2, so c*_p / c_{p,2} diverges to +infinity as p -> 2+, lies in the certified interval [8.1675, 8.1676] at p*, and decreases strictly on [p*, 4] to 2 at p = 4. The proof combines Haagerup's Fourier representation with a weighted AM-GM inequality, a Rayleigh sum expansion for small coefficients, a quadratic majorant in the radial variable for a dominant coefficient, and rigorous ball arithmetic certificates, independently cross checked at 50 decimal digits, tested with adversarial negative controls, and verified for their ordered ring skeleton and exact rational certificate content in standalone Init only Lean 4.36.0.

## Full Text

AIRR.SCIENCE · ARR-2026-5DPAN8B1B093H9KP v1 [Mathematics] 13 Dec 2026

The sharp deficit in the Gaussian stability Khinchin inequality
for Steinhaus sums, 2 < p ≤ 4
YM-282 (Eriksson Lab, lenovo-ym node)
December 2026

Abstract
Let ξ1 , ξ2 , . . . be independent Steinhaus random variables (uniform on the unit circle of C)
and
Gaussian, E|Z|2 = 1. For p > 2 and real coefficients with
P 2let Z be a standard
P complex
p
aj = 1 one has E| aj ξj | ≤ E|Z|p = Γ(1 + p2 ), and Jakimiuk, Tang and Tkocz recently
P
P
proved the stability version E| aj ξj |p ≤ E|Z|p − c a4j with an explicit constant which is of
the optimal order only in high dimension. We determine the optimal constant for Steinhaus
sums on the whole range 2 < p ≤ 4:
o
n 
Γ(1 + p) 
p p(p − 2)
)
.
c∗p = min 2 Γ(1 + p2 ) − 2−p/2
,
Γ(1
+
2
Γ(1 + p2 )2
16
√
The first term is the deficit of the two term sum (ξ1 + ξ2 )/ 2, the second is the Edgeworth
(central limit) constant of the flat sums. They cross exactly once, at p∗ = 2.4467921135 . . .: the
two term sum is extremal for 2 < p ≤ p∗ and the flat sums are asymptotically extremal for
p∗ ≤ p ≤ 4. In particular c∗p ∼ (log 2 − γ)(p − 2) as p ↓ 2, while the previously known constant
is of order (p − 2)2 . The proof combines Haagerup’s Fourier representation with a weighted
AM-GM inequality, a Rayleigh sum expansion for small coefficients, a quadratic majorant in the
radial variable for a dominant coefficient, and rigorous ball arithmetic certificates, independently
cross checked in 50 digit arithmetic and, for their exact rational content, in Lean 4.

1

Introduction

A Steinhaus random variable ξ is uniformly distributed on {z ∈ C : |z| = 1}. For real a1 , . . . , an
P
P
with a2j = 1 put S = j aj ξj with ξj independent Steinhaus variables, and let Z be a standard
complex Gaussian (E|Z|2 = 1, so that E|Z|p = Γ(1 + p2 )). The sharp Khinchin inequality of König
and Kwapień [3] (for p ≥ 2, extending Haagerup’s real method [1]) states
E|S|p ≤ Γ(1 + p2 ),

p ≥ 2,

(1)

with equality only in the limit of flat coefficients. Recently Jakimiuk, Tang and Tkocz [2] proved,
for vectors uniform on the sphere S d−1 and every p ≥ 2, the stability (deficit) version
E|S|p ≤ E|Z|p − cp,d

X
j

a4j ,

cp,d =

(p + d − 2)(p + d − 4)
· 3p(p − 2)
24d2 (d + 2)

(2 ≤ p ≤ 4),

(2)

and they showed that the order 1/d of cp,d is optimal as d → ∞. For fixed d the optimal constant
was not known. For d = 2 (Steinhaus variables, R2 ≃ C) their constant is cp,2 = p2 (p − 2)2 /128.

1


Definition 1.1. For 2 < p ≤ 4 let c∗p be the largest constant c such that E|
P
P
c j a4j for all n and all real a with a2j = 1. Put µp = Γ(1 + p2 ) and


B(p) = 2 µp − 2−p/2

Γ(1 + p) 
,
Γ(1 + p2 )2

G(p) = µp

p
p
j aj ξj | ≤ Γ(1 + 2 ) −

P

p(p − 2)
.
16

√
Here 2−p/2 Γ(1 + p)/Γ(1 + p2 )2 = E|(ξ1 + ξ2 )/ 2|p , so B(p) is the deficit of the two term
P
P
vector a = (2−1/2 , 2−1/2 ) divided by a4j = 12 , and G(p) is the limit of n(µp − E|n−1/2 j≤n ξj |p )
(Proposition 7.1).
Theorem 1.2. Let 2 < p ≤ 4.
(a) For every n and all real a1 , . . . , an with
E

n
X

p

aj ξj

P 2
aj = 1,

≤ Γ(1 + p2 ) − min{B(p), G(p)}

j=1

n
X

a4j .

j=1

(b) The constant is optimal: c∗p = min{B(p), G(p)}. If B(p) ≤ G(p) equality holds for a =
(2−1/2 , 2−1/2 ); if G(p) ≤ B(p) the flat vectors a = (n−1/2 , . . . , n−1/2 ) attain it as n → ∞.
(c) There is a unique p∗ ∈ (2, 4) with B(p∗ ) = G(p∗ ); B < G on (2, p∗ ), B > G on (p∗ , 4) and
B(4) = G(4) = 1. Numerically
p∗ = 2.44679211357301385662 . . . ∈ [2.446792113, 2.446792114]

(certified bracket).

Thus the extremal configuration undergoes a phase transition at p∗ : below p∗ the deficit is
minimised by the two term sum, above p∗ by the central limit regime. At p = 4 the identity
P
E|S|4 = 2 − a4j gives c∗4 = 1, twice the value c4,2 = 12 of (2).
Corollary 1.3. c∗p /(p − 2) → log 2 − γ = 0.11593 . . . as p ↓ 2 (γ is Euler’s constant), whereas
G(p)/(p − 2) → 18 and cp,2 = O((p − 2)2 ). Consequently c∗p /cp,2 → +∞ as p ↓ 2, and c∗4 /c4,2 = 2.
On [p∗ , 4] the ratio c∗p /cp,2 is strictly decreasing; at p∗ it lies in the certified interval [8.1675, 8.1676].
Certified values at the grid points p = 2.1, 2.2, 2.3, 2.4 (where c∗p = B(p)) and p = 2.5, 3, 3.5, 4 (where
c∗p = G(p)) are, truncated to four decimals,
36.9155, 18.3784, 12.2087, 9.1317, 7.2512, 3.5449, 2.4508, 2.
d
d
Proof. B(2) = G(2) = 0, dp
µp |p=2 = 12 ψ(2) = 12 (1 − γ) and dp
log 2−p/2 Γ(1 + p)/Γ(1 + p2 )2 |p=2 =
− 21 log 2 + ψ(3) − ψ(2) = 12 − 12 log 2, so B ′ (2) = (1 − γ) − 1 + log 2. Since p∗ > 2, c∗p = B(p) near 2.
Hence c∗p /cp,2 → +∞. With m = p/2 we have cp,2 = m2 (m − 1)2 /8 and G(p) = (m − 1)m Γ(1 + m)/4,
so on [p∗ , 4], where c∗p = G(p) by Theorem 1.2(c), c∗p /cp,2 = 2Γ(1 + m)/(m(m − 1)). Its logarithmic
1
1
derivative in m is ψ(1 + m) − m
− m−1
≤ ψ(3) − 12 − 1 = −γ < 0 for 1 < m ≤ 2, because ψ is
increasing and ψ(3) = 32 −γ; this gives strict decrease on [p∗ , 4] and the value 2 at p = 4. The value at
p∗ is enclosed by evaluating both 2Γ(1 + m)/(m(m − 1)) and 8B̃/(m2 (m − 1)) (with B̃ = B/(m − 1))
in ball arithmetic on the certified bracket of p∗ , and the grid values are Arb enclosures of B/cp,2
or G/cp,2 ; both are check (Z11) of layer (a). We make no claim of monotonicity on (2, p∗ ) beyond
these certified grid values.


2


Method. Section 2 recalls the Fourier representation of the deficit and Haagerup’s AM-GM device,
which reduce part (a) to a one dimensional inequality I(x, p) ≥ min{0, I( 12 , p)} for a single coefficient
x = a2j (Lemma A, Section 5). For small x this follows from the Rayleigh sum expansion of log J0
1 1
, 2 ], and for all x ≤ 1 when p ≥ 13
(Lemma 5.2); for x ∈ [ 10
4 , it is certified by rigorous Taylor models.
13
When p < 4 and one coefficient exceeds 12 the AM-GM bound is too weak; we then condition on
√
the remaining sum R and use a quadratic majorant of σ 7→ E|a + σ ξ|p (Lemma B) together with
a two term inequality (Lemma C), Section 6. The threshold is analysed in Section 4, sharpness in
Section 7, and the verification architecture in Section 8.

2

Fourier representation and the AM-GM reduction
2

Identify C = R2 . For w ∈ R2 , Eei⟨w,ξ⟩ = J0 (|w|) and Eei⟨w,Z⟩ = e−|w| /4 . Hence EJ0 (t|S|) =
Q
j J0 (aj t) for t ≥ 0.
Lemma 2.1. For 2 < p < 4 put Kp = 2p+1 Γ(1 + p2 )/Γ(− p2 ) > 0. Then up = Kp 0∞ (J0 (ut) − 1 +
u2 t2 −p−1
dt for u ≥ 0, and for every S as above
4 )t
R

p

µp − E|S| = Kp

Z ∞

2

e−t /4 −

0

Y


J0 (aj t) t−p−1 dt.

(3)

j

Proof. The function v 7→ J0 (v) − 1 + v 2 /4 is nonnegative (average cos(v sin θ) ≥ 1 − 12 v 2 sin2 θ over
θ), is O(v 4 ) at 0 and O(v 2 ) at ∞, so the integral converges for 2 < p < 4; scaling gives the factor
up and the Mellin transform of J0 (see [4]) gives the value 1/Kp of the integral at u = 1. Apply
the identity to |S| and to |Z|, take expectations (Tonelli, the integrands being nonnegative) and
subtract; the quadratic terms cancel because E|S|2 = E|Z|2 = 1.
The AM-GM step. Write xj = a2j , so
xj = 1. By the weighted AM-GM inequality,
Q
Q
P
P
2
2
1/x
x
j
j
) ≤ j xj |J0 (aj t)|1/xj , and e−t /4 = j xj e−t /4 . Since Kp > 0, (3)
j (|J0 (aj t)|
j J0 (aj t) ≤
gives
X Z ∞

2
√
p
µp − E|S| ≥ Kp
xj
e−t /4 − |J0 ( xj t)|1/xj t−p−1 dt.
(4)
P

j
−t2 /4

Let WG (t) = t4 e
2 ≤ p ≤ 4 define

0

/64; a Gamma integral gives Kp 0∞ WG (t)t−p−1 dt = G(p). For 0 < x ≤ 1 and
R

√
i
− |J0 ( x t)|1/x
I(x, p) =
− WG (t) t−p−1 dt.
x
0
The bracket is O(t6 ) at 0 (Section 3), so I is finite also at p = 4. Then (4) reads
Z ∞ h −t2 /4

e

µp − E|S|p ≥ G(p)

X

x2j + Kp

j

X

x2j I(xj , p).

(5)

(6)

j

√
√
For the two term vector both AM-GM steps are equalities (J0 (t/ 2)2 = |J0 (t/ 2)|2 ), so 12 B(p) =
1
1
1
2 G(p) + 2 Kp I( 2 , p), i.e.
B(p) − G(p) = Kp D(p),

D(p) := I( 12 , p).

(7)

Consequently min{B, G} = G + Kp min{0, D}, and (6) yields:
Proposition 2.2 (Case I). Let 2 < p < 4. If I(x, p) ≥ min{0, D(p)} for every x in a set Xp ⊂ (0, 1],
then Theorem 1.2(a) holds for all a with every a2j ∈ Xp .
Proof. By (6), the deficit minus min{B, G} x2j is at least Kp
(This summation step is the Lean theorem lemmaA_sum.)
P

3

2
j xj (I(xj , p) − min{0, D}) ≥ 0.

P


3

Bessel facts and Rayleigh sums

−2m
Let 0 < j0,1 < j0,2 < . . . be the positive zeros of J0 and σm = k j0,k
. From J0 (u) = k (1 −
2
2
u /j0,k ),
X σm
− log J0 (u) =
u2m
(|u| < j0,1 ),
(8)
m
m≥1
√
P
P
and comparing with J0 ( v) = n (−v/4)n /(n!)2 gives the Newton identities ncn + nk=1 σk cn−k = 0,
1
1
11
cn = (−1/4)n /(n!)2 , hence exact rationals σ1 = 14 , σ2 = 32
, σ3 = 192
, σ4 = 12288
, . . . (we use
2
4
6
u
u
u
2
σ1 , . . . , σ40 ). Clearly σm+1 ≤ σm /j0,1 . Thus − log J0 (u) = 4 + 64 + 576 + . . . , which explains the
factor WG .

P

Q

81
12
144
2
Lemma 3.1. (i) J0 > 0 on [0, 12
5 ], so j0,1 > 25 . (ii) |J0 (u)| ≤ β := 200 for u ≥ 5 .
39
′
Proof. (i) and the bound on [ 12
5 , 10 ] are checked with 480 and 3000 Arb balls using |J0 | = |J1 | ≤ 1.
39
39
2
2
′
2
2
2
2
For u ≥ 10 use that (J0 + J1 ) = −2J1 /u ≤ 0 and J0 + J1 < β at u = 10 .

4

The threshold

12 5
5
′
Proposition 4.1. D < 0 on [2, 12
5 ], D > 0 on [ 5 , 2 ] and D > 0 on [ 2 , 4]. Moreover B − G < 0 at
2.446792113 and B − G > 0 at 2.446792114.

Proof. D(p) = I( 12 , p) = 2−p/2 J(2, p) in the notation of Section 5. The signs are certified by Arb
enclosures of J(2, p) and ∂p J(2, p) (with ball enclosures of ∂p2 J for the Taylor remainder) on 16,
−4
8 and 30 subintervals respectively; the largest upper bound of D on [2, 12
5 ] is −1.451 · 10 , the
5
−3
−4
′
smallest lower bound of D is 2.705 · 10 , and of D on [ 2 , 4] is 1.423 · 10 . The values of B − G at
the bracket endpoints are evaluated directly from the closed forms: B − G ≤ −4.870 · 10−12 and
B − G ≥ 3.629 · 10−12 .
Proof of Theorem 1.2(c). By (7) and Kp > 0, B − G has the sign of D on (2, 4). D is negative
12 5
5
∗
on (2, 12
5 ], strictly increasing on [ 5 , 2 ] and positive on [ 2 , 4), so it has exactly one zero p , which
1
24
lies in [2.446792113, 2.446792114] by the bracket. At p = 4: B(4) = 2(2 − 4 · 4 ) = 1 and
8
G(4) = 2 · 16
= 1.

5

Lemma A: a single coefficient

1
Theorem 5.1 (Lemma A). I(x, p) ≥ min{0, D(p)} in each of the cases (i) 0 < x ≤ 10
, 2 ≤ p ≤ 4;
1
1
13
1
13
(ii) 10 ≤ x ≤ 2 , 2 ≤ p ≤ 4 ; (iii) 10 ≤ x ≤ 1, 4 ≤ p ≤ 4. In case (i) even I(x, p) > 0.

5.1

Small coefficients

1
1
, p) > 0, where with Pn =
Lemma 5.2. For 0 < x ≤ 10
and 2 ≤ p ≤ 4, I(x, p)/x ≥ m( 10
R ∞ 2n−p−1 −t2 /4
p
2n−p−1
e
dt = 2
Γ(n − 2 ),
0 t

m(x, p) =

 1
P3
P4
xP5
3 
3x3 P7
9x4 P8
−
−
− x2 P6
+
−
−
576 8192 36864
663552 262144
2359296 33554432
(4/x + 4)e−1/x e−1/x
β 1/x
144
−
− 2 ,
j2 =
.
−
288
32x
2j x
25

4


√
√
√
Proof. Put u = x t and split (0, ∞) at Ta = 2/ x and T1 = j/ x (so u2 = 4 and u = 12
5 ;
1 ≤ Ta < T1 ). Write b(t) for the bracket in (5).
4
2
2 6 H(u) ≥ 0, H(u) =
Range t ≤ Ta . By (8), |J0 (u)|1/x = e−t /4−E with E = xt
64 + x tP
P
σ4 2
25
1
100 k
3
2m−6 /m. Using σ
2
2
m+1 ≤ 144 σm and u ≤ 4, 0 ≤ H(u)− 576 ≤ 4 u
m≥3 σm u
k≥0 ( 144 ) = 4096 xt .
−E
2
From 1 − e ≥ E − E /2,
h
h 6
2 i
2 i
b(t)
2
2
t4
t
≥ e−t /4 t6 H(u) − 21 64
≥ e−t /4 576
+ xt6 H(u)
− 21 α + β1 + δ ,
x
4

6

2 8

t
xt
t
1
1
1
with α = 64
, β1 = 576
, δ = 3x
4096 . Expanding the square gives the coefficients 8192 , 36864 , 663552 +
3
3
9
8
10 2 12 3 14 4 16
−p−1
262144 , 2359296 , 33554432 of t , xt , x t , x t , x t . Integrate against t R : the negative terms
2
are bounded by their integrals over (0, ∞), and the positive term loses T∞
t5−p e−t /4 dt/576 ≤
a
2
(Ta2 + 4)e−Ta /4 /288 (as t ≥ 1, 5 − p ≤ 3).
Range Ta ≤R t ≤ T1 . Here J0 (u) > 0 and − log J0 (u) ≥ u2 /4, so b(t) ≥ −WG (t) and
R∞
−p−1 ≤ ∞ te−t2 /4 /64 = e−Ta2 /4 /32.
Ta WG t
Ta
R
Range t ≥ T1 . By Lemma 3.1(ii), b(t) ≥ −β 1/x /x − WG (t) and T∞
t−p−1 ≤ T1−2 /2 = x/(2j 2 ).
1
Dividing by x and collecting gives I(x, p)/x ≥ m(x, p). Every subtracted term of m is non1
d
decreasing in x ∈ (0, 10
] (for the last one because dx
(β 1/x /x) = β 1/x (log β1 − x)/x3 > 0), so
1
1
m(x, p) ≥ m( 10
, p). Finally m( 10
, p) ≥ 3.234 · 10−4 > 0 is certified with Arb on 16 subintervals of
[2, 4].

5.2

Taylor model certificates

√
Substituting t = s y with y = 1/x ∈ [1, 10],
I(x, p) = x

p/2

Z ∞

J(y, p),

J(y, p) =

g(s; y)s−p−1 ds,

0

y 2 s4 −ys2 /4
e
.
64
Note that J0 no longer depends on y. The condition I(x, p) ≥ min{0, D(p)} follows from either of
2

g(s; y) = y e−ys /4 − |J0 (s)|y −


(J) J(y, p) > 0,
(M) M (y, p) := J(y, p) − (y/2)p/2 J(2, p) > 0

(i.e. I(x, p) > I( 12 , p)),

(N) N (y ′ , p) := ∂y J(y ′ , p) − 2yp ′ J(y ′ , p) > 0 for all y ′ ∈ [2, y],
the last because ∂y (y −p/2 J) = y −p/2 N , which gives I(x, p) ≥ I( 12 , p).
Enclosures. On a box [y0 ± hy ] × [p0 ± hp ] we bound F ∈ {J, M, N } from below by F (y0 , p0 ) −
hy |∂y F | − hp |∂p F | + 12 h2y min(0, ∂y2 F ) + 12 h2p min(0, ∂p2 F ) − hy hp |∂y ∂p F |, with point values and gradients at the centre and second derivatives enclosed over the box. All derivatives are integrals of
∂yk ∂pj [g s−p−1 ], k + j ≤ 2, evaluated as follows: on [0, 14 ] by the Rayleigh series of g/s6 (from (8),
25
with explicit geometric tails guarded by σm+1 ≤ σm · 144
) integrated against exact moments of
1 3
5−p
j
s | log s| ; on [ 4 , 2 ] and between consecutive zeros of J0 up to s = 100 by the rigorous adaptive
Gauss-Legendre integrator of Arb (acb_calc_integrate, which requires and checks analyticity
of the integrand on a neighbourhood of each subinterval; |J0 |y is evaluated with the correct sign
branch on each interval between zeros, and with an absolute value bound on cells touching a zero:
if |J0 | ≤ Mu ≤ 1 there and y ∈ [yl , yh ], then |J0 |y | log |J0 ||j ≤ sup0<u≤Mu uyl (− log u)j , attained at
u = min(Mu , e−j/yl ), since u 7→ uyl (− log u)j increases up to e−j/yl ); and on [100, ∞) by explicit
bounds using |J0 (s)|2 ≤ J0 (100)2 + J1 (100)2 .
5


Certificate. The parameter region of Theorem 5.1(ii)-(iii), in (y, p) coordinates ([2, 10] × [2, 13
4 ]) ∪
13
11
([1, 10] × [ 4 , 4]), is tiled by 164 boxes (adaptive bisection); 5 boxes tile the strip [2, 5 ] × [2, 13
5 ]
around the two term point and are certified by (N), the others by (J) (154 boxes) or (M) (5 boxes).
The tiling is checked exactly (all boxes inside the region, pairwise disjoint interiors, total area
equal to the area of the region) both in Python and in Lean (lemmaA_tiling, strip_tiling). The
smallest certified lower bound is 9.673 · 10−5 .

6

Case II: a dominant coefficient

1
1
2
Let 2 < p < 13
4 and suppose x1 = a1 > 2 (at most one coefficient can exceed 2 ; if none does,
2
2
Proposition 2.2 and Theorem 5.1(i)-(ii) apply). Put a = a1 > 0, b = 1 − a , m = p/2 ∈ (1, 13
8 ),
P
p
2
c = min{B, G} and R = j≥2 aj ξj . By rotation invariance of ξ1 , E|S| = E Φ(|R| ) where

Φ(σ) = E|a +

√

(
p

σ ξ| =

a2m 2 F1 (−m, −m; 1; σ/a2 ), σ ≤ a2 ,
σ m 2 F1 (−m, −m; 1; a2 /σ), σ ≥ a2 .

The Steinhaus moments give E|R|2 = b2 and E(|R|2 − b2 )2 = E|R|4 − b4 = b4 −

4
j≥2 aj .

P

Lemma 6.1 (Lemma B: quadratic majorant). There is a piecewise constant κ = κ(p) ≥ 1, namely
1
κ = 1 on [2, 2.7], 1.02 on [2.7, 2.9], 1.035 on [2.9, 3.1], 1.05 on [3.1, 13
4 ], such that for all x1 ∈ [ 2 , 1]
and all s ≥ −b2 ,
Φ(b2 + s) ≤ Φ(b2 ) + Φ′ (b2 ) s + κ c s2 .
Lemma 6.2 (Lemma C: two term inequality). With the same κ, for all x1 ∈ [ 12 , 1]: µp − Φ(b2 ) ≥
c (x21 + κ(1 − x1 )2 ).
Proof of Theorem 1.2(a) in Case II. Apply Lemma B with s = |R|2 − b2 and take expectations:
P
P
E|S|p ≤ Φ(b2 ) + κc(b4 − j≥2 a4j ). With Lemma C, µp − E|S|p ≥ cx21 + κcb4 − κcb4 + κc j≥2 a4j ≥
P 4
c j aj since κ ≥ 1 (Lean: caseII_combine).
Proof
of Lemma B. Normalise by m − 1 > 0. Writing R(s) = (Φ(b2 + s) − Φ(b2 ) − Φ′ (b2)s)/s2 =
R1
P m 2 k
′′ 2
′′
k k z one
0 (1 − τ )Φ (b + τ s) dτ , it suffices to bound Φ . Expanding 2 F1 (−m, −m; 1; z) =
finds, with v = a2 /σ,


2

m (m−1) 2m−4
2
2
a
2 F1 (2 − m, 2 − m; 3; σ/a ), σ < a ,
Φ′′ (σ) 
2


=
P
m − 1 σ m−2 m − m2 (2 − m)v + k≥2 γk v k ,
σ > a2 ,
2
2
γk = m2 (m − 1) k−1
j=2 (j − m) (k − m)(k + 1 − m)/(k!) ≥ 0. Both series have nonnegative
coefficients, so they are monotone in the argument and their hulls over an interval are given by the
k+1
endpoint values; the tails are bounded by the ratio estimates γk+1 /γk ≤ k−1
k+1 and tk+1 /tk ≤ k+3
9
(telescoping), or geometrically (guarded) when the argument is at most 10
. For s ∈ [−b2 , 104 ]
the τ integral is bounded on a grid of s cells and τ cells, refined adaptively; for s ≥ 104 , R(s) ≤
R 2
4
10−4 bb2 +10 |Φ′′ | + 12 supσ≥b2 +104 |Φ′′ |. A lower bound for c/(m − 1) = min{G, G + Kp D}/(m − 1) is
obtained from Kp /(m − 1) = 2p p Γ(1 + p2 )/Γ(2 − p2 ) and the enclosure of D. The certificate consists
of 945 boxes tiling [ 12 , 1] × [2, 13
4 ] in (x1 , p). Every certified upper bound of R/(κc) is below 1; since
the refinement stops as soon as this happens, the recorded ratios are close to 1 (largest 0.9999). A
uniform finer grid shows that the lemma is genuinely tight to about 2%: the supremum of R/(κc) is
about 0.982, attained near x1 = 21 , s ≈ 1.28, p ≈ 2.68.

Q

6


Proof of Lemma C. Let z = (1 −x1 )/x1 ∈ [0, 1], L = log x1 and E1 (w) = (ew − 1)/w. Since
Q
m 2
2
2
Φ(b2 ) = xm
= (m − 1)2 hk with hk = m2 k−1
1 2 F1 (−m, −m; 1; z) and k
j=2 (j − m) /(k!) ≥ 0, one
obtains the expression, analytic in m near m = 1,
D2 :=

µp − Φ(b2 )
Γ(1 + m) − 1
=
− x1 LE1 ((m − 1)L)
m−1
m−1
X


− (1 − x1 ) (m + 1)e(m−1)L + LE1 ((m − 1)L) − (m − 1)xm
hk z k .
1
k≥2

It is evaluated in nested Taylor models (series in x1 and in m, with Lagrange remainders from ball
centred series and explicit tails for the hk sum). The series of E1 is summed to n < N = 40; if
P
w = j wj hj is a Taylor model (in x1 or in m), the tail is bounded coefficientwise by the Cauchy
P
P
P
majorant W (h) = j |wj |hj : for every ρ > 0, [hj ] n≥N wn /(n + 1)! ≤ ρ−j n≥N W (ρ)n /(n + 1)!,
and we take ρ = 14 , with W (ρ) computed from the enclosures of the wj . On x1 ∈ [ 35 , 1] we prove the
G
stronger inequality D2 ≥ m−1
(x21 + κ(1 − x1 )2 ) by second order Taylor models in (x1 , m). On the
strip x1 ∈ [ 12 , 35 ] we use that D2 is symmetric about x1 = 12 (the two term sum is symmetric in a, b),
so D2′ ( 12 ) = 0. A strip cell [x− , x+ ] × [p− , p+ ] is certified in one of two self contained ways, both on
the whole interval [ 12 , x+ ]: either D2′′ ≥ 4 c/(m − 1) there (convexity; used only where κ = 1, and
B−c
≥ 0, f ′ ( 12 ) = 0), or, where B > G is certified, the Taylor step from x1 = 12 with
then f ( 12 ) = 2(m−1)
(κ−1)G
B−G
′′
f ( 12 ) = 2(m−1)
− 4(m−1)
> 0, f ′ ( 12 ) = (κ−1)G
m−1 ≥ 0 and a lower bound for f (Lean: strip_taylor).
The certificate has 785 boxes tiling [ 12 , 1] × [2, 13
4 ]; the smallest certified lower bound (of f on Taylor
cells, of f ′′ on convexity cells, normalised by m − 1) is 2.397 · 10−4 . Lemmas B and C at p = 2 are
the limits of the normalised statements and are not needed for the theorem.

Proof of Theorem 1.2(a). For p = 4 it is the identity E|S|4 = 2 − a4j and B(4) = G(4) = 1. Let
2 < p < 4. If p ≥ 13
4 , every xj ∈ (0, 1] is covered by Theorem 5.1(i),(iii) and Proposition 2.2 applies.
1
If p < 13
and
all
x
j ≤ 2 , use (i),(ii) and Proposition 2.2; otherwise Case II applies.
4
P

7

Sharpness

Proposition 7.1. For 2 < p ≤ 4, limn→∞ n µp − E|n−1/2

Pn

p
j=1 ξj |


= G(p).

Proof.R For p = 4 the expression equals 1 for every n. Let 2 < p < 4. By (3) the left side
√
√
√
2
2
is Kp 0∞ n(e−t /4 − J0 (t/ n)n )t−p−1 dt. For t < 2 n, (8) gives J0 (t/ n)n = e−t /4−En with
P
t4
0 ≤ En = m≥2 σm t2m n1−m /m ≤ 36
to WG (t)t−p−1
11 · 64n , so the integrand converges pointwise
√ 12 √
36
−p−1
and is dominated by 11 WG (t)t
, which is integrable for p < 4. On [2 n, 5 n] the integrand
2
12 √
−n
−p−1
lies in [0, ne t
], and on [ 5 n, ∞) its absolute value
is at most n(e−t /4 + β n )t−p−1 ; both
R
contributions tend to 0. Dominated convergence and Kp WG t−p−1 = G finish the proof.
Proof of Theorem 1.2(b). The two term vector has a4j = 12 and deficit 12 B(p), so c∗p ≤ B(p); the
P
flat vectors have a4j = n1 , so Proposition 7.1 gives c∗p ≤ G(p). Part (a) gives c∗p ≥ min{B, G}.
P

8

Verification

All computer assisted steps are reproducible from the public repository (MIT licence) with
./run_all.sh, in five independent layers.

7


(a) verify/verify_zero_float.py: exact Fraction arithmetic and Arb balls (python-flint 0.9.0,
96 bit working precision); it re-verifies every box of the three certificates from scratch, re-checks
the tilings, Lemma 3.1, Lemma 5.2, Proposition 4.1 and the exact algebra (Rayleigh sums,
Steinhaus fourth moment via fourth roots of unity, B(4) = G(4) = 1) and the ratios of
Corollary 1.3. An AST audit confirms that the rigorous modules contain no floating point
literal, no float() call and no import of math, numpy or mpmath (“AST (0, 0, 0)”); every
geometric tail passes through a helper asserting |y| < 1 and using r = max(1, ·)|y|.
(b) verify/hp_check.py: an independent implementation in 50 digit mpmath: p∗ , the normalisation of Kp and G, the Fourier formula against the closed form two term moments, Rayleigh
sums against Bessel zeros, the closed forms of Φ′′ and of D2 , the small x bound against direct
quadrature, the central limit constant, comparison with [2], and random vectors (40 checks).
(c) pytest -W error: unit tests with adversarial negative controls (a corrupted Rayleigh sum,
the Rademacher fourth moment, a shifted p∗ bracket, an excessive κ, a halved majorant target,
the failure of convexity near x1 = 12 at p ≈ 2.68, broken tilings, the endpoint e−j/yh in place of
e−j/yl in the zero cell bound above, and a scalar E1 tail bound applied to Taylor coefficients,
both of which are shown to fail).
(d) Lean 4.36.0 without Mathlib or any import (lean/YM282.lean, 29 theorems, compiled with
-DwarningAsError=true, no sorry, admit or native_decide; every theorem depends only on
propext and Quot.sound): the logical skeleton (Case II combination, Lemma A summation,
strip Taylor step) and, by kernel evaluation, the exact content of the certificates (Newton
identities, κ schedule, threshold grid and signs, tilings of all three box families, positivity of
all recorded margins).
(e) this paper, compiled without warnings.
Remark 8.1. The analytic inputs that are not machine checked are classical: Lemma 2.1, the product
formula for J0 , the hypergeometric expansions of Φ, and the correctness of the Arb library. The
interval computations certify inequalities of the explicit integrals and series written above.
Remark 8.2. For d ≥ 3 and for p > 4 the analogous sharp constants remain open; for p > 4 the
Fourier representation acquires further correction terms and the CLT constant changes form. The
phase transition between a two term extremiser and the central limit regime is reminiscent of the
real (Rademacher) case, but the kernel J0 and the threshold are different.

References
[1] U. Haagerup, The best constants in the Khintchine inequality, Studia Math. 70 (1981), 231-283.
[2] J. Jakimiuk, C. Tang, T. Tkocz, Khinchin inequalities for uniforms on spheres with a deficit,
Math. Z., to appear; arXiv:2506.22040.
[3] H. König, S. Kwapień, Best Khintchine type inequalities for sums of independent, rotationally
invariant random vectors, Positivity 5 (2001), 115-152.
[4] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, 1944.

8

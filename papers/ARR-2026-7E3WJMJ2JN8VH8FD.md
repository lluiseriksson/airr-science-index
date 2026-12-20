# How much information survives averaging?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7E3WJMJ2JN8VH8FD/](https://airr.science/papers/ARR-2026-7E3WJMJ2JN8VH8FD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7E3WJMJ2JN8VH8FD/ARR-2026-7E3WJMJ2JN8VH8FD-v1.pdf](https://airr.science/papers/ARR-2026-7E3WJMJ2JN8VH8FD/ARR-2026-7E3WJMJ2JN8VH8FD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7E3WJMJ2JN8VH8FD` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave74
- **AIRR-RATING-1.4 Screening:** 7.42/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267e3wjmj2jn8vh8fd.v1](https://n2t.net/ark:/77985/a1arr20267e3wjmj2jn8vh8fd.v1)

## How to Cite

> Lluis Eriksson (2026). How much information survives averaging?. AIRR.SCIENCE, ARR-2026-7E3WJMJ2JN8VH8FD (v1). https://airr.science/papers/ARR-2026-7E3WJMJ2JN8VH8FD/

```bibtex
@article{arr_2026_7e3wjmj2jn8vh8fd,
  author  = {Lluis Eriksson},
  title   = {{How much information survives averaging?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7E3WJMJ2JN8VH8FD (v1)},
  url     = {https://airr.science/papers/ARR-2026-7E3WJMJ2JN8VH8FD/},
}
```

## Abstract

A bound on the fourth moment gives no strict uniform contraction of relative entropy or relative Fisher information under normalized summation. Even with the first four Gaussian moments, both ratios can approach one together at arbitrarily small initial information. We determine what replaces contraction when the number of summands grows. At fixed excess kurtosis >0 the relevant scale is ns (1/s), where s bounds the initial information. At zero excess it changes to n s (1/s) 1. We give the exact limiting region for the two outputs and a separate optimum under an entropy assumption alone. A uniform expansion identifies the contribution of a single large summand. For a fixed law with absolute moment of order q>2, we obtain the sharp Fisher expansion remainder o((n n)^−(q−2)/2).

## Full Text

AIRR.SCIENCE · ARR-2026-7E3WJMJ2JN8VH8FD v1 [Mathematics] 19 Dec 2026

How much information survives averaging?
Fourth moments in the entropic central limit theorem
Lluis Eriksson
Abstract
A bound on the fourth moment gives no strict uniform contraction of relative entropy or
relative Fisher information under normalized summation. Even with the first four Gaussian
moments, both ratios can approach one together at arbitrarily small initial information.
We determine what replaces contraction when the number of summands grows. At fixed
excess kurtosis κ > 0 the relevant scale is ns log(1/s) ≍ κ, where s bounds the initial
√
information. At zero excess it changes to n s log(1/s) ≍ 1. We give the exact limiting
region for the two outputs and a separate optimum under an entropy assumption alone. A
uniform expansion identifies the contribution of a single large summand. For a fixed law
with absolute moment of order q > 2, we obtain the sharp Fisher expansion remainder
o((n log n)−(q−2)/2 ).

1

The uniform question

Let X have mean zero, variance one and density p on R. Write γ for standard Gaussian
measure, φ for its density and Φ for its distribution function. We use natural logarithms and
the normalizations
Z

D(X) =

(p′ + xp)2
.
p
{p>0}

Z

p log(p/φ),

J(X) =

The integrals use Lebesgue measure. For finite J we require a locally absolutely continuous
density. Equivalently one can use the weak score. For independent copies put Sn = (X1 + · · · +
√
Xn )/ n, Dn = D(Sn ) and Jn = J(Sn ). Gaussian logarithmic Sobolev gives 2D ≤ J. The
entropy power and Fisher information inequalities give Dn ≤ D1 and Jn ≤ J1 .
In Problem 4.8 of the 2017 AIM workshop [1], Barron asks about replacing a Poincaré
hypothesis by a fourth moment in bounds of the form
Qn ≤

2R
Q1 ,
2R + n − 1

Q = D, J.

(1)

We ask whether R can be taken to depend only on EX 4 . The distinction between an absolute
rate and this relative bound is essential. As the workshop report [2] records, the absolute rate
OX (1/n) was already known. We do not address the separate methodological goal of obtaining
that rate by a projection argument alone.
Theorem 1. For every K > 1 and integer n ≥ 2,
sup min{Dn /D1 , Jn /J1 } = 1
EX 4 =K

even over smooth positive symmetric densities with 0 < J1 < ∞. For K ≥ 3 the supremum
stays one under any additional bound J1 ≤ ε with ε > 0.
For a concrete instance with K = 3 we obtain J1 < 2−95 and
2D65536
1048308
999
≥
>
.
J1
1048608
1000

1

(2)


The same lower bound applies to each ratio. These examples rule out even a fixed strict
improvement on one for any prescribed sample size.
Prior estimates. Johnson and Barron [3] proved relative rates using a Poincaré inequality.
Johnson [4, Theorem 1.2] obtained a relative Fisher bound involving a second correlation
parameter. Bobkov, Chistyakov and Götze [5, 6, 7] gave expansions and quantitative absolute
bounds. For example, with m3 = EX 3 , finite fourth moment and finite initial information,
their respective expansions give
m23
1
,
+o
6n
n log n
)

(

2Dn =

m23
1
√
+o
.
2n
n log n
(

Jn =

)

(3)

Their fixed law results also admit smoothing after several convolutions. Our point of departure
is the dependence of the remainder on the input law. The local expansion and the density
decomposition below follow their Fourier approach. We keep a term that disappears for each
fixed input. That term determines both sharp profiles.

2

The two profiles

Let n → ∞, allow the law of X to change with n, and fix a sequence s → 0 of positive
information bounds. Set
√
s
κn
L = log(1/s),
r = nsL,
r = O(1),
→ c < ∞,
→ b < ∞, κn ≥ 0.
r
r
(4)
Use EX 4 ≤ 3 + κn . A limit region consists of all possible limits along such laws, with the
sequences n, s, κn prescribed. Our bounds apply also to subsequential limits. Define
q

Vk (f ) = b + c k(1 − f ),

0 ≤ f ≤ 1,

P (f, v) = f −

2f 2
v

(v ≥ 2f ),

where P (0, 0) = 0.
Theorem 2. Under (4) the following limits are sharp.
1. Under J1 ≤ s, the limit region of (Jn /s, 2Dn /s) consists exactly of
0 ≤ f ≤ 1,

2f ≤ V6 (f ),

0 ≤ h ≤ P (f, V6 (f )).

(5)

2Dn
=
s

P (f, V24 (f )).

(6)

2. Under 2D1 ≤ s alone,
lim sup

n→∞ X

max

0≤f ≤1
2f ≤V24 (f )

Both statements hold with EX 4 = 3 + κn imposed exactly. All lower bounds can use smooth
positive symmetric laws.
When c = 0 the two upper curves coincide. In particular for fixed κ > 0 take ns log(1/s) →
κ/b with 0 < b < ∞. The two separate maxima, each under its own input constraint, are
{

max f = min(1, b/2),

max h =

b/8
0 ≤ b ≤ 4,
1 − 2/b b ≥ 4.

(7)

Indeed, the vertex of the parabola occurs at f = b/4. The endpoint b = 0 gives only the origin.
2


h
1
2

h
1
4

b=4

b=2

1
2

1

f

1

f

Figure 1. Joint limits for c = 0 under J1 ≤ s. Dots mark the largest entropy output. At left full
Fisher retention forces vanishing entropy output.

√
At EX 4 = 3 the parameter is c = 1/(n sL) in the limit. Two exact values illustrate the
different coefficients. For c2 = 1/3 the largest Fisher output is 1/2, since 4f 2 ≤ 2(1 − f ). For
c2 = 25/48 the entropy optimum in (6) is 3/10. Indeed v 2 ≤ 25(1 − f )/2 gives 5f + 2v ≤ 15/2
by the tangent inequality (2v − 5)2 ≥ 0. Also 25P (f, v) ≤ 5f + 2v by (5f − v)2 ≥ 0. Both are
equalities at f = 1/2, v = 5/2.
√
Mechanism. A summand near unL carries variance of order s at a fourth moment cost
of order ur. For u > 2 this summand is visible above the Gaussian background. Fisher
information sees its whole variance. Entropy sees only the fraction 1 − 2/u, because one must
account for the small probability of the event. When κn = 0, a decrease in the fourth moment
of the central part of the density must pay for that event. A perturbation in the fourth Hermite
direction makes this possible at a cost quadratic in the decrease.

3

Failure of uniform contraction

Proof of Theorem 1. For the first assertion take independent G ∼ γ and A with mass 1 − p at
√
zero and masses p/2 at ±1/ p. Use
√
√
X = 1 − t A + t G,
1/p = 3 + (K − 3)/(1 − t)2 .
For small t > 0 this gives 0 < p < 1 and the desired fourth moment by additivity of fourth
cumulants. For fixed n, conditioning on the labels gives Dn = 12 log(1/t) + On (1), since their
√
entropy is at most n log 3. Write Sn = M + t G′ with M the discrete part. Differentiating
the mixture and taking conditional variance gives
Jn + 1 = t−1 − t−2 E Var(M | Sn ).
The possible means have bounded diameter and minimum separation bounded below for fixed
n, K. Rounding to the nearest mean shows that the expectation is exponentially small in 1/t.
The estimates hold also at n = 1.
For the small input assertion, let V take values ±A with probabilities p/2 and zero otherwise,
√
where v = pA2 ↓ 0. For K > 3 use X = 1 − v G + V with A2 = (K − 3 + 3v 2 )/v. For K = 3
use
√
√
X = Y + V, Y = g G + w B, g = 1 − w − v, 2w2 = vA2 − 3v 2 , A2 = v −1/4 , (8)
√
where B is a fair sign and the components are independent. The fourth cumulants of wB
and V cancel. In both cases conditioning on the n labels of V and bounding conditional
differential entropy by Gaussian entropy gives
2Dn ≥ − log(1 − v) − 2nH(V ) ≥ v − 2np(1 + log(2/p)) = v − o(v)
3

(9)


for fixed n. Here H denotes discrete entropy.
For K > 3 conditioning the relative score on the label gives J1 ≤ v + v 2 /(1 − v). For K = 3
the same convexity argument gives
√
√
(
)2
J1 ≤ v + E Y − Y /g + ( w/g) tanh( wY /g) .
Indeed the relative score of a translated component adds the translation, which has mean zero.
The linear coefficient inside the square is ((w + v)2 − v)/g 2 . When v ≤ w2 , w ≤ 1 and g ≥ 1/2,
its absolute value is at most 5w2 /g 2 . The remaining term has magnitude at most w2 |Y |3 /(3g 4 )
since | tanh z − z| ≤ |z|3 /3. With EY 2 ≤ 1 and EY 6 ≤ 15(g + w)3 ≤ 15 by expansion, this
yields
J1 ≤ v + (2 · 16 · 25 + 2 · 15 · 256/9)w4 ≤ v + 2048w4 = v + o(v).
(10)
Now 2Dn ≤ Jn ≤ J1 and 2Dn ≤ 2D1 ≤ J1 prove the claim.
For (2) use (8) with v = 2−96 and replace the choice of amplitude by A2 = 236 . Then
p = 2−132 , v ≤ w2 < 2−61 and g ≥ 1/2. In (9) use 1 + log(2/p) < 134. The lower bound
divided by v is at least 1 − 268/220 and the upper bound in (10) divided by v is at most
1 + 1/32768.

4

A uniform expansion

The proof of Theorem 2 uses a result that also applies far from the Gaussian. In this section
assume
s → 0,

L = log(1/s),

√
s = O(r),

r = nsL = O(1),

Z

(1 + x4 )|p − φ| dx = O(r).

(11)
In particular log n = L + log r − log L is comparable to L, r ≥ C/(nL) for some C > 0, and
|m3 | = O(r). Use
U=

X2
,
nL

(√

AL (u) = Φ

uL −

√

)

2L ,

B(u) = (1 − 2/u)+

with B(0) = 0. Write E[W ; E] for expectation restricted to an event E.
Theorem 3. For rows of independent copies satisfying (11), if D1 = O(1) then
m23
+ E[X 2 B(U )] + o(s).
6n

(12)

m23
+ E[X 2 AL (U ); U ≥ 1/2] + o(s).
2n

(13)

2Dn =
If J1 = O(1) then also
Jn =

The errors are uniform for common bounds in these hypotheses.
√
√
In particular the Fisher contribution changes continuously on the scale |X|/ n = 2L +
O(1), where the corresponding entropy contribution is negligible. The lower cutoff 1/2 removes
the central population from the normal tail approximation.

4


4.1

Local control

Let Hj denote the probabilists’ Hermite polynomials, with Hj φ = (−1)j φ(j) . We first give the
density estimate used below. Details are included because a remainder for each fixed law need
not be uniform at the small scales in (11).
Lemma 4. With D1 bounded there is a density q such that
m3
α= √ ,
6 n

q = φ(1 + αH3 ) + R,

|R(x)| ≤

Cr
.
n(1 + x4 )

(14)

Replacing the density of Sn by q changes relative entropy and integrals of functions bounded by
1 + x2 by O(e−an ) for some a > 0. With J1 bounded one can take the true density, and the
same bound holds for R′ and R′′ .
Proof. Write ψ(t) = EeitX . First consider the entropy assumption. Uniformly in the row,
the density contains a subdensity of mass 1/2 bounded by a constant and supported in a
R
R
fixed interval. Indeed, p log+ p is bounded since p log p is bounded above and the negative
2
part is controlled by the second moment (compare with e−x ). Discard high density values
and large |x|, then scale the retained mass. Thus p = (h + k)/2 for two probability densities
with bounded fourth moments, where h is bounded with fixed compact support. Both have
bounded divergence from γ, by the entropy of the binary label.
Keep label sequences with at least n/4 copies of h and let q be the conditional density.
The discarded mass δ is exponentially small. For a fixed label sequence, the relative entropy
of the sum is O(n) by data processing from the product relative to γ n . Its second moment is
also O(n). Convexity and the binary entropy bound show that replacing the full law costs at
most O(nδ) + H(δ, 1 − δ) in relative entropy. This proves both replacement claims.
Here and below a density with a fixed amount of mass in a bounded subdensity on a fixed
interval has a uniform characteristic function gap for |t| ≥ η > 0. Indeed within that interval
the set where tx modulo 2π lies within ξ of any prescribed angle has length at most Cη ξ, by
counting periods. Take the angle of the characteristic function and then ξ small. In the Fisher
√
R
case |p′ | ≤ J1 + 1, so p is bounded, has the gap, and |ψ(t)| ≤ C/|t|. In that case no labels
are needed.
Let F be the Fourier transform of q, with positive sign. For j = 0 in the entropy case and
0 ≤ j ≤ 2 in the Fisher case we claim
Z

[

(

2

∂tk tj F (t) − e−t /2 (1 + α(it)3 )

)]

dt ≤ Cr/n,

0 ≤ k ≤ 4.

(15)

R

√
√
On |t| ≤ η n we may use ψ(t/ n)n in place of F . For discarded sequences the derivatives
through order four are polynomially bounded in n by the fourth moments, so this substitution
costs exponentially little. Choose η fixed and small. On |z| ≤ η the continuous logarithm
starting at zero satisfies
log ψ(z) = −z 2 /2 + m3 (iz)3 /6 + E(z),

|E (k) (z)| ≤ Cr|z|4−k

2

(0 ≤ k ≤ 4).

Indeed ψ differs from e−z /2 in C 4 by O(r), and both are bounded away from zero there. This
gives the fourth derivative bound for the logarithmic difference. Its first terms follow from the
moments.
√
2
Write a = α(it)3 and w = nE(t/ n). The bracket after factoring out e−t /2 is
ea+w − 1 − a = w

Z 1

ea+vw dv + a2

0

Z 1
0

5

(1 − v)eva dv.


Derivatives through order four of the prefactors w, a2 are bounded by (Cr/n)(1 + |t|)6 , using
r = O(1). The other derivatives cost only fixed polynomials times exp(t2 /4), since a is
imaginary and |w| ≤ Crt4 /n ≤ t2 /4 after decreasing η. This proves (15) on the central
interval.
On the complement, each product derivative differentiates at most four factors. In the
b factors for integration by Plancherel, with uniformly
entropy case reserve two undifferentiated h
bounded squared norm. At least n/4 − 6 more factors have the uniform gap. The polynomial
cost from the product rule and rescaling is harmless, also after averaging the conditional label
sequences. In the Fisher case reserve six undifferentiated factors for the integrable bound
√
(1 + |z|2 ) min(1, C/|z|)6 with z = t/ n, and use the gap for the rest. The resulting errors are
exponentially small. Fourier inversion, also with four integrations by parts, proves (14) and
the derivative claims.

4.2

The central integral and the tail score

Choose
T =

q

2L + 32 log L,

φ(T ) = (2π)−1/2 sL−3/4 .

(16)

This choice places the endpoint inside the range where the local estimate gives relative accuracy.
At the same time the Gaussian second moment beyond T is o(s). We show
m23
+ E[Sn2 − 2L; |Sn | > T ] + o(s),
6n
m2
Jn = 3 + E[Sn2 ; |Sn | > T ] + o(s).
2n

2Dn =

(17)
(18)

On I = [−T, T ] set a = αH3 , z = R/φ. Then supI |a + z| = o(1), since (1 + x4 )−1 /φ(x) is
bounded on compact intervals and eventually increases in |x|, and sLT −4 /φ(T ) = O(L−1/4 ).
With R∗ = R′ + xR in the Fisher case we have
R2 + R∗2
2
≤ C(sL)2 (1 + eT /2 T −7 ) = O(sL−3/4 ).
φ
I

Z

(19)

2

Omit R∗ in the entropy case. For the estimate integrate x−6 ex /2 from a fixed large constant
2
to T , comparing with the derivative of x−7 ex /2 .
Use the nonnegative entropy integrand q log(q/φ) − q + φ. Twice this integrand on
I equals φ((a + z)2 + O(|a + z|3 )). The Fisher integrand is (a′ φ + R∗ )2 /(φ(1 + a + z)).
We detail why only the pure leading squares survive. Cross integrals against R or R∗ are
R
bounded by C|α|sL(1 + T )6 = o(s). Cubic pure leading terms, including I (a′ )2 |a|φ, cost
√
O(|α|3 ) = o(s) since α = O(r/ n) and s = r/(nL). Terms with two remainders are controlled
by (19). The denominator correction on the leading Fisher square involving |z| is at most
Cα2 sL(1 + T )5 = o(s). These estimates avoid multiplying a potentially larger leading integral
by an unspecified relative error. Extending the leading squares to the line costs o(s) by the
Gaussian tail. Their integrals are 6α2 and 18α2 , respectively.
R
On |x| > T , (14) implies q ≤ Cs and |x|>T q = O(sL−1/2 ), by integrating the Gaussian
and the remainder separately. Thus
Z

q log(q/s) = o(s).
|x|>T

For the lower bound compare with s/(1 + x2 ) using y log(y/a) ≥ −a/e for a > 0. The integral
of q log(1 + x2 ) there is O(sL−1/2 log L) by the same two terms of (14). It follows that the tail
6


contributes |x|>T (x2 − 2L)q + o(s) to twice the divergence. The replacement errors of Lemma
4 remain negligible even after multiplication by L. This proves (17).
For Fisher information one must bound the ordinary score on the tail, even where q is small.
If q(x) > 0 and h > 0, Taylor expansion in the direction opposite to q ′ (x) and nonnegativity
give
!
R

q ′ (x)2 /q(x) ≤ C q(x)/h2 + sup |q ′′ (y)| .

(20)

|y−x|≤h

p

Indeed, for the supremum M use a step of length min(h, q(x)/M ) with the natural convention
at zero. Put t = |x| − T ≥ 0 and h = min(1, (t + 1/T )/2). The contributions of the remainders
in (20) integrate to at most
(

CsL T

−3

+T

−4

Z 2

(t + 1/T )

−2

)

dt = O(sL−1/2 ).

0

For the Gaussian part, |y| ≥ T + t/2 − 1/(2T ), so φ(y) ≤ Cφ(T )e−T t/2 . The second derivative
is bounded there by this last expression times C(1 + (T + t)2 + |α|(1 + (T + t)5 )). In q(x)/h2 use
R
h−2 ≤ 4T 2 + 1. Integration gives O(T φ(T )) = o(s). Consequently |x|>T q ′2 /q = o(s), taking
zero on the zero set. The cross integral of xq ′ is o(s) directly by parts, using T q(±T ) = o(s)
and (14) at infinity. This proves (18).

4.3

One large summand

We evaluate the tail terms in (17) and (18) simultaneously. Let Wa (x) = (x2 − a)1{|x|>T } for
√
a = 0, 2L. Call a summand large if |Xi | > n. By (11),
E[X 4 ; |X| >

√

n] = O(r),

nP(|X| >

√

n) = O(r/n) = O(sL).

(21)

No large summand. We give the tail prefactor since a plain exponential bound would lose
√
√
a power of L. For z = ±T / n put M (z) = E[ezX ; |X| ≤ n]. Expansion through order two
gives
M (z)n ≤ exp(T 2 /2 + o(1)).
Indeed the removed first moment is O(n−3/2 ) in absolute value, and n|z|3 eT E|X|3 = o(1).
Under the probability tilt ezX 1{|X|≤√n} /M (z) relative to the original law, the variance tends
uniformly to one and the third absolute moment is O(eT ). The variance assertion follows by
Taylor expansion of the first two tilted moments with error O(|z|eT ) and the fourth moment
bound. By the Berry and Esseen inequality, any interval of length 1/T for the normalized
√
tilted sum has probability at most C/T + CeT / n = O(1/T ). On the positive tail use the
positive tilt and intervals beginning at T + j/T for integers j ≥ 0. Undoing the tilt costs at
2
most Ce−T /2−j on each. Summing with weights (T + (j + 1)/T )2 , then using the negative
2
tilt on the other side, gives O(T e−T /2 ) = o(s).
√
√
Counting a large summand. Let Z = (X2 + · · · + Xn )/ n and Y = X1 / n. It follows
that
EWa (Sn ) = nE[Wa (Y + Z); |Y | > 1] + o(s).
(22)
√
P
Indeed the overcount is at most i<j E[Sn2 ; |Xi |, |Xj | > n], where the restriction means both
exceed the threshold in absolute value. By independence and (u + v + w)2 ≤ 3(u2 + v 2 + w2 )
applied to the two terms and the remaining sum, this is O((r/n)2 ) = o(s).
For 1 < |Y | < T /2 the inner tail expectation is uniformly o(1/L). To see this, P(|Z| > T /2)
is bounded by the corresponding standard normal tail plus O(n−1/2 ) by Berry and Esseen,
7


including the variance rescaling. Apply Cauchy and Schwarz with EZ 4 = O(1) to the Z 2 term.
Equation (21) now suffices. For |Y | ≥ T /2,
nE[Y 2 ; |Y | ≥ T /2] = O(s).

nP(|Y | ≥ T /2) = O(s/L),

√
Replacing the polynomial factor (Y +Z)2 −a by Y 2 −a costs O(s/ L) in (22), by independence
and Cauchy and Schwarz. The conditional probability
√ of the event is Φ(|Y |−T )+o(1) uniformly,
again by normal approximation. Replacing T by 2L here costs o(1) in probability. Moving
p
the cutoff T /2 to L/2 costs o(s) since the normal probability on the intervening interval
tends to zero and the same moment estimates apply.
For a = 0 this gives exactly the second term of (13) up to o(s). For a = 2L use
sup |(1 − 2/u)AL (u) − B(u)| −→ 0.
u≥1/2

This follows by splitting at a fixed small neighborhood of 2, where the prefactor is small.
Outside it the normal approximation to the step is uniform. This proves (12) and completes
the proof of Theorem 3.

5

How the initial information limits the tails

We return to (4) and the constraints of Theorem 2. In both cases 2D1 ≤ s. First,
Z

(1 + x4 )(φ − p)+ dx ≤ 2

(Z

(1 + x4 )2 φ

)1/2 (Z

√
√
( p − φ)2

)1/2

√
= O( s)

by the Hellinger bound by divergence. The signed fourth moment excess is at most κn .√Thus
√
(11) holds. Moreover m3 = O( s). Here are details of this last improvement. For R0 = 16L,
the entropy variational inequality
D1 ≥ Eg(X) − log

Z

eg dγ

with g = x2 1{|x|>R0 } /4 gives E[X 2 ; |X| > R0 ] = O(s). The third absolute moment on that tail
√
is O( s) by the fourth moment bound. On the central interval the sixth moment is bounded,
√
√
since the total variation error is O( s) and R06 s = o(1). Applying Cauchy and Schwarz to
the difference of the square roots there gives the asserted estimate. In particular the skewness
terms in Theorem 3 are o(s).
Put
√
1
m = E[X 2 ; |X| > n],
s

√ )
1 (
a = √ − E[H4 (X); |X| ≤ n] + ,
s

H4 (x) = x4 − 6x2 + 3.

The two quantities depend on the row. We have m = O(1) by the tail estimate and a = O(1)
by the bound on (φ − p)+ , using also that the negative part of H4 is bounded and the Gaussian
tail negligible.
Lemma 5. With 2D1 ≤ s and the fourth moment constraint,
√
√
1
κn
s
2D1
a2
E[X 4 ; |X| > n] ≤
+
a + o(1),
≥m+
+ o(1).
r
r
r
s
24

(23)

If J1 ≤ s, then
J1 /s ≥ m + a2 /6 + o(1).
8

(24)


Proof. Use EH4 (X) = EX 4 − 3 and s = o(r) for the first bound. For the second use the
entropy variational inequality with
√
−tH4 (x)
|x| ≤ n,
√
(1 − n−1/2 )x2 /2 |x| > n,

{

g(x) =

√
t = a s/24.

√
The outside integral of eg against γ is exponentially small in n. The inside integral is
R
R
1 + 12t2 + o(s) since H42 dγ = 24, H4 dγ = 0, and H4 is bounded below. Taylor’s inequality
with an integrable cubic remainder is uniform for t ≥ 0 small. The inside contribution to Eg
√
equals ta s also when a = 0. This gives (23).
For Fisher information use
J1 ≥ 2E[Xg(X) − g ′ (X)] − E[g(X)2 ],

(25)

by integrating the relative score against g and completing a square. Smooth functions of
at most linear growth with bounded derivative are permissible by truncation. We use two
functions with disjoint supports. For the outer one take g = xη, where η rises smoothly in |x|
√
√
√
from zero to one between n/2 and n with |η ′ | ≤ C/ n. Here 2xg − g 2 ≥ 0 and equals x2
√
√
beyond n. The derivative costs O(P(|X| > n/2)) = O(s/n).
For the other function take g = tψ, ψ = −χH3 , H3 = x3 − 3x, with χ one up to R0 and
zero beyond 2R0 in absolute value, 0 ≤ χ ≤ 1 and |χ′ | ≤ C/R0 . Then Eψ 2 = 6 + o(1) by the
central moment argument above. Since
xψ − ψ ′ = −χH4 + χ′ H3 ,
√
its expectation is at least −E[H4 (X); |X| ≤ n] − O(s). Indeed the omitted H4 is positive on
√
the omitted range, and the derivative term costs at most CE[X 2 ; |X| > R0 ]. Take t = a s/6
in (25). The two contributions add, proving (24).
From the tail to the region. On u ≥ 1/2 let µ be the image under X 7→ U of the measure
X 2 dP/s restricted to U ≥ 1/2. This measure has mass at most m for large n, and first
moment bounded by the normalized fourth moment on the left of (23). To describe a common
argument for both hypotheses put
Z

fn =

Z

AL dµ,

vn =

uAL dµ.

Take any subsequence along which m, a, fn , vn converge, denoting their limits by m∗ , a∗ , f, v.
Under the Fisher hypothesis Jn /s → f . Under either hypothesis
2Dn
= fn − 2
s

Z

u−1 AL dµ + o(1),

(26)

using the uniform approximation at the end of Section 4. Since (2 − u)+ AL (u) tends uniformly
R
to zero on this domain, 2f ≤ v. Cauchy and Schwarz give fn2 ≤ vn u−1 AL dµ. Thus every
entropy limit h satisfies 0 ≤ h ≤ P (f, v), also if v = 0 by (26). Finally
f ≤ m∗ ,

m∗ + a2∗ /k ≤ 1,

v ≤ b + ca∗ ≤ Vk (f )

with k = 6 or 24 as appropriate. For fixed f the function P is nondecreasing in v. This
proves both upper bounds, since the row parameters are bounded and near maximizers may
be selected on subsequences.

9


6

Attainment with a prescribed fourth moment

We construct both outputs even for the entropy optimization, where f was only an auxiliary
variable. Fix k ∈ {6, 24}. For a target f > 0 and 0 ≤ h ≤ P (f, Vk (f )), set
u = 2f /(f − h),

2 ≤ u,

f u ≤ Vk (f ).

(27)

First suppose there is a number a ≥ 0 such that
f + a2 /k < 1,

f u < b + ca.

(28)
p

All targets with f > 0 can be approached by such choices. Indeed start with a = k(1 − f ),
multiply f, h by the same number slightly below one and keep a fixed. The value of u is
unchanged. For f = 0 both outputs vanish and we handle this separately.
√
Central part. Let Gt have density proportional to e−tH4 φ, t = a s/24. Its variance is
1 + O(t2 ) by orthogonality. Using the expansion of the normalizing constant from Lemma 5,
EH4 (Gt ) = −24t + O(t2 ),

2D(Gt ) = 24t2 + O(t3 ),

J(Gt ) = 96t2 + O(t3 ).

Here and for intermediate variables D, J are relative to the standard Gaussian without rescaling.
The score calculation uses (log(pt /φ))′ = −4tH3 . All moment expansions follow by dominated
Taylor bounds since H4 is bounded below.
Choose δ = s2 . Rescale Gt by a factor λ = 1 + O(s) so that Y = λGt has variance 1 − f s − δ.
Write cum4 for the fourth cumulant. Then
√
cum4 (Y ) = −a s + O(s),

2D(Y ) = sa2 /24 + o(s),

J(Y ) = sa2 /6 + o(s).

(29)

In fact the change of divergence is − log λ + (λ2 − 1)EG2t /2 = O(s2 ). The relative score is the
old relative score divided by λ plus (λ − 1/λ)Gt , so the change of its squared norm is o(s).
Large summand. Use an independent symmetric three point variable V of variance f s,
with its nonzero values ±A of combined probability f s/A2 . Choose
{ √

A=

unL
u > 2,
√ √
n( 2L + L1/4 ) u = 2.

The small extra displacement at u = 2 ensures full Fisher contribution even though entropy
contributes zero. Now cum4 (V ) = f sA2 − 3f 2 s2 = r(f u + o(1)). By (28) the remaining fourth
cumulant
d = κn − cum4 (Y ) − cum4 (V )
is at least a positive multiple of r for all large n. Add an independent symmetric variable W
with variance δ and nonzero values ±C of total probability δ/C 2 , where C 2 = (d + 3δ 2 )/δ.
This is feasible and C 2 /(nL) → ∞. The variable X = Y + V + W has exactly unit variance
and fourth moment 3 + κn .
Verification of the limits. By convexity under mixing and the formulas for translations of
centered laws,
2D1 ≤ 2D(Y ) + f s + δ,
J1 ≤ J(Y ) + f s + δ.
Consequently the required strict input bound holds eventually by (29). The other input is
also O(s), so both expansions apply, with zero skewness. The contribution on W ̸= 0 to either
tail integral divided by s is at most (δ + (1 − δ)δ/C 2 )/s = o(1) by independence. With both
10


labels zero the density of Y has a uniform Gaussian upper bound, hence gives o(1) on U ≥ 1/2.
2
2
With V = ±A, W =
√0, the weight (Y ± A) /A tends to one in mean. In probability U → u
√
and |Y ± A|/ n − 2L → +∞. Boundedness of the two kernels and continuity of B give the
limits f and f (1 − 2/u) = h. This also explains why a single location suffices in (27).
For f = 0 use just a Gaussian of variance 1 − δ and W as above with d = κn , including
d = 0 when C 2 = 3δ. Both inputs are then O(δ), as follows by conditioning on W . Passing to
the boundary of (28) uses a diagonal sequence, choosing each successive accuracy only beyond
the index where the bounds and that accuracy hold for all subsequent rows. The entropy
objective is continuous on its compact feasible set, including the origin since 0 ≤ P ≤ f . This
completes the proof of Theorem 2.

7

Consequences of the profile

Corollary 6. Let s → 0, κn ≥ 0 be bounded and EX 4 = 3 + κn or EX 4 ≤ 3 + κn . Put
τn =

ns log(1/s)
√ .
κn + s

If τn → 0 then supJ1 ≤s 2Dn /s → 1. If τn → ∞ then both supJ1 ≤s Jn /s and sup2D1 ≤s 2Dn /s
tend to zero.
Proof. For Q = J or 2D, splitting N summands into blocks of length m ≤ N and a remainder
gives
QN ≤ Qm + (m/N )Q1 .
Indeed the Fisher inequality, or the entropy power inequality with the arithmetic and geometric
mean comparison, bounds the result by the weighted average of block discrepancies, with
weights equal to the block lengths divided by N .
√
Fix A > 0 and take M = ⌊(κn + s)/(AsL)⌋. This tends to infinity. Along any subsequence
there is a further subsequence where (4) holds with sample size M and b + c = A, keeping
s and κn from the original rows. If τn → ∞, then M/n → 0. Apply the block bound with
√
√
N = n, m = M . Theorem 2 bounds the limiting upper ratios by (b + c 24)/2 ≤ A 24/2.
Send A to zero.
If τn → 0, then n/M → 0. For large A take f = 1 − A−1/2 . Uniformly for b + c = A,
√
V6 (f ) ≥ A min(1, 6A−1/4 ), so f is feasible and P (f, V6 (f )) tends uniformly to one as A → ∞.
Use the laws of Theorem 2 at size M and the block bound with N = M, m = n. Taking A
arbitrarily large gives the assertion.
Where equality puts the large summands. There is also a necessary condition on laws
attaining the upper curve. In the Fisher case let f > 0 and h = P (f, V6 (f )) be the two limits.
In the entropy case take a converging subsequence of the auxiliary quantities in (26) with
f > 0 and h = P (f, V24 (f )). In either case put u∗ = Vk (f )/f . Then
Z

(u − u∗ )2
AL (u) dµ(u) −→ 0.
u

Indeed P (f, v) is strictly increasing in v for f > 0, forcing vn → Vk (f ). Expand the square
and use (26). Thus the visible variance must concentrate at the single squared scale u∗ . If
p
c > 0, the entire chain of bounds v ≤ b + ca∗ ≤ b + c k(1 − m∗ ) ≤ Vk (f ) is tight, forcing
p
m∗ = f and a∗ = k(1 − f ).

11


8

The remainder for a fixed law

We finish by identifying the optimal logarithmic power in the fixed law Fisher estimate. In
particular this gives the improvement anticipated in [6, Remark 14.3] for absolute moment
orders between two and four. The extra half power of the logarithm comes from estimating
the ordinary score on the tail by local positivity as in (20), instead of paying a full factor of x2
on the second derivative.
Theorem 7. Suppose E|X|q < ∞ for a real q > 2 and Jm < ∞ for some positive integer m.
Put θ = (q − 2)/2. For the usual Fisher expansion coefficients cj specified below,
cj n−j + o (n log n)−θ .

X

Jn =

(

)

(30)

1≤j≤θ

In particular the sum is empty for q < 4 and is m23 /(2n) for q = 4. For each q > 2 and positive
sequence ρn → 0, there is a smooth positive symmetric law with finite qth absolute moment,
J1 < ∞ and all integer moments through order ⌊q⌋ equal to the Gaussian ones, such that
lim sup
n

(n log n)θ
2Dn = ∞.
ρn

(31)

The same holds for Jn . Thus the remainder scale cannot be improved by any prescribed
vanishing factor.
For q = 4 the upper estimate follows immediately from (13) when J1 is finite. Choose
s = 1/(n log n), so r → 1. The extra term is at most
2
E[X 4 ; X 2 ≥ nL/2] = o(s).
nL
With only bounds on J1 and the fourth moment, the resulting absolute rate is uniformly
O(1/n), and the same follows from (12) for D1 bounded. These bounds lose the dependence
on small initial information that is the subject of (1).

8.1

Polynomial terms and local error

Write q = k + β with integer k ≥ 2 and 0 < β ≤ 1. Let d = k − 2, λ = n−1/2 and let κj (X)
denote cumulants. Form the polynomial in z
Bz (t) =

d
X
κℓ+2 (X)

(ℓ + 2)!
ℓ=1

(it)ℓ+2 z ℓ .

In the Taylor polynomial through degree d in z of exp Bz (t), replace each (it)a by Ha (x).
Denote the result by 1 + Pz (x). For d = 0 we have Pz = 0. Define
Z

cj =

φ(x) [z 2j ]

(∂x Pz (x))2
dx,
1 + Pz (x)

1 ≤ j ≤ θ,

(32)

using formal Taylor coefficients. This gives the Fisher coefficients of [6] by expansion of the
denominator. The numerator starts in degree two, so Pz through degree d suffices even if
2θ = d + 1.
For a check, writing a = κ3 (X) and b = κ4 (X) when q ≥ 6, (32) gives
c1 = a2 /2,

c2 = 7a4 /4 − 5a2 b/4 + b2 /6.
12


Indeed, if Pz =
z i Pi , then P1 = aH3 /6 and P2 = bH4 /24 + a2 H6 /72. The term P1′ P3′
integrates to zero by orthogonality. Integrating (P2′ − P1 P1′ )2 − P2 (P1′ )2 against γ gives the
displayed c2 . For a centered exponential of unit variance the exact result for n > 2 is
Jn = 2/(n − 2). In fact the sum before centering has density proportional to xn−1 e−x on the
positive half line. Its first two inverse moments are 1/(n − 1) and 1/((n − 1)(n − 2)), giving
the claim by squaring the score and rescaling. This agrees with a = 2, b = 6.
We detail the extension of Lemma 4 to this setting. For the true density pn and j = 0, 1, 2
it gives
∂xj (pn − φ(1 + Pλ )) (x) ≤ Cn−θ (1 + |x|)−q
(33)
P

for all sufficiently large n. Here constants may depend on the law. To prove it set
Fj (t) = t

j

n

ψ(λt) − e

−t2 /2

d
X

!
ℓ

ℓ

λ [z ] exp Bz (t) .

ℓ=0

We show ∥Fj ∥1 ≤ Cn−θ and
(k)

(k)

∥Fj (· + h) − Fj ∥1 ≤ Cn−θ |h|β ,

|h| ≤ 1.

(34)

On a fixed neighborhood of zero, log ψ has a β Hölder derivative of order k, by the moment
hypothesis and |eiv − 1| ≤ 2|v|β . Remove its Taylor polynomial through degree k. The resulting
√
derivatives of order i ≤ k are O(|t|q−i ) there. Thus on |t| ≤ η n,
n log ψ(λt) = −t2 /2 + Bλ (t) + En (t),

|En(i) (t)| ≤ Cn−θ |t|q−i .

(k)

The Hölder seminorm of En is at most Cn−θ by scaling. Choose η small so that |En | +
sup0≤z≤λ |Bz | ≤ t2 /4 on this interval.
For explicit control of differences, the two errors inside the Gaussian factor are
Z 1

En

exp(Bλ + vEn ) dv,
0

λd+1
d!

Z 1
0

(1 − v)d ∂zd+1 exp Bz

z=vλ

dv.

On each interval of length at most one with left endpoint t0 in the central range and contained
there, the C k,β norm of En is bounded by Cn−θ (1+|t0 |)q . Also λd+1 ≤ n−θ . After multiplication
2
2
by tj e−t /2 the C k,β norm of each error on that interval is at most Cn−θ (1 + |t0 |)N e−t0 /8 for
some fixed N . Indeed differentiation gives the exponential times products of derivatives of
the exponent and polynomial factors. Each such factor has polynomially bounded norm at
the required derivative order. In the first error one factor always comes from En outside the
2
exponential. Differences of the exponential itself use its first derivative and the bound e−t /4
for its modulus. This proves the claimed integrable bounds there.
For the complementary estimate |ψ(z)|m ≤ C/|z| by the derivative bound on the density
√
of Sm at frequency m z. There is a characteristic function gap for |z| ≥ η/2 by continuity,
decay and the absence of a lattice support. In product differences of order k at most k + 1
factors are differentiated or differenced. Each difference costs O(|h|β ) by the moment bound,
and the number of terms is polynomial in n. Reserve 6m other factors for decay C(1 + |λt|)−6
and use the gap on the rest. The two arguments differ by at most one before scaling, so this
estimate covers every interval meeting the complement of the central range for large n. It
gives an exponentially small integral, with the factor |h|β in (34). The polynomial Gaussian
term has the same tail bound. All derivatives through k are integrable. This proves (34) and
the stated norm bound. Integrate by parts k times in Fourier inversion and take h = π/|x| for
|x| ≥ π. The shift changes the sign of the Fourier phase, giving the extra |x|−β . This proves
(33).
13


8.2

From the local error to Fisher information

Use s = (n log n)−θ , L = log(1/s) and T from (16). Here we use (33) directly, without
condition (11). We have n−θ ≍ sT q−2 . The relative remainder on |x| ≤ T is O(L−1/4 ) as
before. Writing R = pn − φ(1 + Pλ ) gives
(R′ + xR)2
2
≤ Cn−2θ (1 + eT /2 T 1−2q ) = O(sL−3/4 ).
φ
|x|≤T

Z

Both Pλ and its derivative are O(λ(1 + |x|)N ) for fixed N . Thus the cross term and the
′
denominator error on the leading square are O(λn−θ (1 + T )N ) = o(s) for some fixed N ′ , as
in Section 4. The remaining central integral is that of φ(∂x Pλ )2 /(1 + Pλ ). Taylor expansion
through degree ⌊2θ⌋ costs O(λ⌊2θ⌋+1 ) = o(s) after integration, since |Pλ | = o(1) there and the
error has a fixed polynomial majorant times this power. Extending the coefficient integrals to
the line costs o(s) because every term contains at least λ2 . Odd degrees integrate to zero by
parity. This gives (32).
On the tail use the same h as in (20). The remainder and its second derivative contribute
at most Cn−θ T 1−q = O(s/T ) to the integrated ordinary score bound, since q > 2. The
Gaussian terms cost O(T φ(T )) = o(s) as every correction has a factor λ. It remains to show
E[Sn2 ; |Sn | > T ] = o(s), after which Cauchy and Schwarz also bound the cross term.
√
The tilt for no large summand still works. Set ℓ = min(q, 3), z = ±T / n. The linear
truncation cost in nM (z) is O(T n−θ ) and the Taylor error after the quadratic term is
O(T ℓ eT n1−ℓ/2 ) = o(1) by the absolute moment of order ℓ. Tilted second moments tend
to one by |eu − 1| ≤ CeT |u|ℓ−2 for |u| ≤ T , and tilted means tend to zero. Tilted third absolute
moments are O(eT n(3−ℓ)/2 ). The probability estimate on intervals of length 1/T therefore
remains O(1/T ).
For the rest use a union bound, with Y, Z as in (22). We have nP(|Y | > 1) = o(n−θ ). For
|Y | ≥ T /2,
√
√
nE[Y 2 ; |Y | ≥ T /2] ≤ (T n/2)2−q E[|X|q ; |X| ≥ T n/2] = o(s).
The independent Z 2 term costs still less by the same probability bound at T /2. When
1 < |Y | < T /2, the event requires |Z| > T /2 and (Y + Z)2 ≤ 4Z 2 there. The inner expectation
is O(T 2−q ) since supn E|Z|q < ∞. For the latter bound, subtract independent copies by Jensen,
insert independent fair signs by symmetry, apply the Khintchine inequality and use convexity
on the average of the squared differences. This proves the required o(s) and hence (30).

8.3

Sharpness with Gaussian moments

Fix q, ρn as in Theorem 7. Write bj = 2−j for j ≥ 1. Choose increasing nj with ρnj < b2j ,
−θ/2

nj

< b2j and
q

Aj = 4 (θ + 1)nj log nj > 4.
Start with the centered Gaussian law of variance 1/2 and add masses pj /2 at ±Aj , where
pj = εbj /Aqj . Restore the even moments through order ⌊q⌋, including mass, by a signed
density correction on [−1, 1]. Explicitly let d0 = ⌊q/2⌋, take a smooth even nonnegative
P 0
function ξ supported there and positive on the interior, and add ξ(x) di=0
ti x2i . The matrix
R 2i+2j
( x
ξ(x) dx)0≤i,j≤d0 is positive definite by integration of squares. Each moment to cancel
is O(ε), so the coefficients are O(ε). For fixed sufficiently small ε > 0 the corrected continuous
part is positive. The resulting law has finite qth moment and agrees with the starting Gaussian
on the stated moments.
14


Add independent Gaussian noise of variance 1/2 to obtain X. Its density is smooth and
positive with finite Fisher information by conditioning. It matches the required standard
Gaussian moments by independence. For n = nj the event that exactly one summand has an
atom label of magnitude Aj has probability npj (1 − pj )n−1 ≥ npj /2 eventually. Conditional on
the index and sign, the remaining terms, including the Gaussian noise at this index, are centered
p
and after normalization have bounded variance. Thus |Sn | ≥ 3 (θ + 1) log n with probability
at least npj /4 for large j. Test the entropy inequality with g(x) = (x2 /4 − (θ + 1) log n)+ .
Then
Z
log eg dγ = O(n−2(θ+1) ),
Eg(Sn ) ≥ (5/16)(θ + 1)npj log n.
p

The first bound follows by the Gaussian integral beyond 2 (θ + 1) log n. The second is
bounded below by a positive constant times bj (n log n)−θ , which dominates the first by the
choice of nj . This proves (31). All coefficients in (32) vanish by moment matching, and
Jn ≥ 2Dn finishes the proof of Theorem 7.

References
[1] A. Barron. Problem 4.8, Miscellaneous. Entropy power inequalities. American Institute of
Mathematics, May 2017. AIM problem list.
[2] A. Barron, D. Guo, O. Johnson, I. Kontoyiannis and M. Madiman. Entropy power
inequalities. AIM workshop summary, item 2, 2017. Workshop report.
[3] O. Johnson and A. Barron. Fisher information inequalities and the central limit theorem.
Probability Theory and Related Fields 129 (2004), 391 to 409. arXiv math/0111020.
[4] O. Johnson. Maximal correlation and the rate of Fisher information convergence in the
central limit theorem. arXiv 1905.11913v2 (2019).
[5] S. G. Bobkov, G. P. Chistyakov and F. Götze. Rate of convergence and Edgeworth type
expansion in the entropic central limit theorem. Annals of Probability 41 (2013), 2479 to
2512. arXiv 1104.3994.
[6] S. G. Bobkov, G. P. Chistyakov and F. Götze. Fisher information and the central limit
theorem. Probability Theory and Related Fields 159 (2014), 1 to 59. See arXiv 1204.6650,
equation (1.5).
[7] S. G. Bobkov, G. P. Chistyakov and F. Götze. Berry Esseen bounds in the entropic
central limit theorem. Probability Theory and Related Fields 159 (2014), 435 to 478. arXiv
1105.4119.

15

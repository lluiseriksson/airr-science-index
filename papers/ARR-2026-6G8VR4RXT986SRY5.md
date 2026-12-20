# The sharp reverse Hardy inequality in discrete BMO for nonincreasing sequences: a proof of Caldera's conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6G8VR4RXT986SRY5/](https://airr.science/papers/ARR-2026-6G8VR4RXT986SRY5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6G8VR4RXT986SRY5/ARR-2026-6G8VR4RXT986SRY5-v1.pdf](https://airr.science/papers/ARR-2026-6G8VR4RXT986SRY5/ARR-2026-6G8VR4RXT986SRY5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6G8VR4RXT986SRY5` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic analysis, Mathematical analysis
- **Keywords:** reverse Hardy inequality, Cesaro operator, discrete BMO, Caldera conjecture, Korenovskii lemma, nonincreasing sequences, tent weights, Arb ball arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.70/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266g8vr4rxt986sry5.v1](https://n2t.net/ark:/77985/a1arr20266g8vr4rxt986sry5.v1)

## How to Cite

> Lluis Eriksson (2026). The sharp reverse Hardy inequality in discrete BMO for nonincreasing sequences: a proof of Caldera's conjecture. AIRR.SCIENCE, ARR-2026-6G8VR4RXT986SRY5 (v1). https://airr.science/papers/ARR-2026-6G8VR4RXT986SRY5/

```bibtex
@article{arr_2026_6g8vr4rxt986sry5,
  author  = {Lluis Eriksson},
  title   = {{The sharp reverse Hardy inequality in discrete BMO for nonincreasing sequences: a proof of Caldera's conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6G8VR4RXT986SRY5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6G8VR4RXT986SRY5/},
}
```

## Abstract

For a real sequence a = (a_k)_{k>=1} let ||a||_* be its discrete BMO seminorm, the supremum over all finite intervals of consecutive integers of the mean oscillation of a, and let (Ca)_n = (1/n) sum_{k<=n} a_k be the Cesaro operator. Caldera recently proved the sharp continuous inequality ||Hf||_BMO >= alpha_0 ||f||_BMO for nonincreasing f, with alpha_0 = 0.5212363..., and conjectured that in the discrete setting the optimal constant in ||Ca||_* >= alpha_d ||a||_* is determined by the one jump sequences e_n = (1,...,1,0,0,...). We prove this conjecture and compute the constant: for every nonincreasing sequence, ||Ca||_* >= (3371/6720) ||a||_*, the constant 3371/6720 = 0.5016369... is optimal, and it is attained exactly by the one jump sequence e_2 among all one jump sequences. Two structural facts drive the proof. First, a discrete Korenovskii lemma: for infinite nonincreasing sequences the BMO seminorm is the supremum over initial intervals (this is false for finite sequences, as shown by (1,1,0)). Second, a domination principle for the piecewise linear tent weights that represent mean oscillations of monotone sequences, which reduces the problem to tents supported on [0,v] with peak r and 2r <= v <= 4r + 1. Each of these is handled by an explicit single triangle certificate given by a rounding rule; the certificates are verified exactly for r <= 100 (2,055,250 inequalities) and by an analytic continuum argument with Arb interval arithmetic for r >= 101 (18,000 boxes). All computations are certified with exact rationals and Arb balls, cross checked at 50 digits, and the algebraic lemmas together with 648 certificate inequalities (r <= 24) and the extremal value ||Ce_2||_* = 3371/13440 are rechecked by the Lean 4 kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-6G8VR4RXT986SRY5 v1 [Mathematics] 13 Dec 2026

The sharp reverse Hardy inequality in discrete BMO
for nonincreasing sequences: a proof of Caldera’s conjecture
YM-281 (Eriksson Lab, lenovo-ym node)
December 2026
Abstract
For a real sequence a = (ak )k≥1 let ∥a∥∗ be its discrete BMO seminorm, the supremum
over
P all finite intervals of consecutive integers of the mean oscillation of a, and let (Ca)n =
1
k≤n ak be the Cesàro operator. Caldera recently proved the sharp continuous inequality
n
∥Hf ∥BMO ≥ α0 ∥f ∥BMO for nonincreasing f , α0 = 0.5212363 . . ., and conjectured that in
the discrete setting the optimal constant in ∥Ca∥∗ ≥ αd ∥a∥∗ is determined by the one jump
sequences en = (1, . . . , 1, 0, 0, . . . ). We prove this conjecture and compute the constant: for every
nonincreasing sequence,
3371
∥a∥∗ ,
∥Ca∥∗ ≥
6720
the constant 3371/6720 = 0.5016369 . . . is optimal, and it is attained exactly by the one jump
sequence e2 among all one jump sequences. Two structural facts drive the proof. First, a discrete
Korenovskii lemma: for infinite nonincreasing sequences the BMO seminorm is the supremum
over initial intervals (this is false for finite sequences). Second, a domination principle for the
piecewise linear “tent” weights that represent mean oscillations of monotone sequences, which
reduces the problem to tents supported on [0, v] with peak r and 2r ≤ v ≤ 4r + 1. Each of these
is handled by an explicit single triangle certificate given by a rounding rule; the certificates are
verified exactly for r ≤ 100 and by an analytic continuum argument with Arb interval arithmetic
for r ≥ 101. All computations are certified with exact rationals and Arb balls, cross checked at
50 digits, and the algebraic lemmas together with 648 certificate inequalities are rechecked by
the Lean 4 kernel.

1

Introduction

For a locally integrable
function f on R+ = (0, ∞) and an interval I write fI = |I|−1 I f Rand
R
Ω(f ; I) = |I|−1 I |f − fI |; the BMO seminorm is ∥f ∥BMO = supI Ω(f ; I). Let Hf (x) = x−1 0x f
be the Hardy operator. On the cone of nonincreasing functions Xiao [4] showed that the BMO
seminorm of f is controlled by that of Hf , and Korenovskii [3] proved ∥Hf ∥BMO ≥ eα4 0 ∥f ∥BMO ,
where α0 is defined by ∥Hχ(0,1) ∥BMO = α0 ∥χ(0,1) ∥BMO , and conjectured that the factor e/4 can be
removed. Caldera [1] proved this conjecture:
R

∥Hf ∥BMO ≥ α0 ∥f ∥BMO ,

α0 =

4 log γ1
= 0.5212363828 . . . ,
γ1 (1 + log γ1 )

(1)

where γ1 = 4.6487174 . . . is the nontrivial solution of log(γ/(1 + log γ)) = log γ/(1 + log γ).
Caldera also considered sequences. For a real sequence a = (ak )k≥1 and a finite interval
J = {p, p + 1, . . . , q} ⊂ N put
aJ =

1 X
ak ,
|J| k∈J

Ω(a; J) =

1 X
|ak − aJ |,
|J| k∈J
1

∥a∥∗ = sup Ω(a; J),
J


and let (Ca)n = n1 nk=1 ak be the Cesàro operator. By comparison with (1) he proved ∥Ca∥∗ ≥
α0
8 ∥a∥∗ for nonnegative nonincreasing a [1, Proposition 5.1]. Let en denote the one jump sequence,
en (k) = 1 for k ≤ n and en (k) = 0 for k > n, and
P

∥Cen ∥∗
.
n∈N ∥en ∥∗

αd = inf

Testing on en shows that no constant larger than αd is possible.
Conjecture 1.1 (Caldera [1, Conjecture 1]). For every nonincreasing sequence a, ∥Ca∥∗ ≥ αd ∥a∥∗ .
Our main results settle this conjecture and identify the constant.
Theorem 1.2 (discrete Korenovskii lemma). Let a be a nonincreasing sequence. Then ∥a∥∗ =
supt≥2 Ω(a; {1, . . . , t}). More precisely, for every interval J = {u + 1, . . . , v} and every crossing
index r of a on J there is an initial interval {1, . . . , V } with V = max(v, 2r) and Ω(a; {1, . . . , V }) ≥
Ω(a; J).
In the continuous setting the analogous statement is a lemma of Korenovskii used in [1, Lemma
2.2]. For finite sequences it fails (Remark 3.2); for infinite sequences the room to the right of J is
exactly what the proof needs.
Theorem 1.3 (Caldera’s conjecture). For every nonincreasing sequence a,
∥Ca∥∗ ≥

3371
∥a∥∗ .
6720

(2)

3371
3371
Moreover ∥en ∥∗ = 12 for all n, ∥Ce2 ∥∗ = 13440
, and ∥Cen ∥∗ > 13440
for every n ̸= 2. Consequently
3371
αd = 6720 = 0.50163690 . . ., the infimum defining αd is attained only at n = 2, Conjecture 1.1 holds,
and (2) is an equality for a = λe2 + µ.

The discrete constant is strictly smaller than the continuous one, αd < α0 ; the ratios 2∥Cen ∥∗
are 14/27 = 0.5185 . . . for n = 1, αd for n = 2, and then increase towards α0 (for instance 0.50528
and 0.51538 for n = 3, 10, and within 10−3 of α0 for n = 400). Thus the extremal sequence is not
the most “continuous looking” one but the second smallest jump, a genuinely discrete phenomenon.
Strategy. The mean oscillation of a monotone sequence on an interval is a maximum of linear
functionals, and on the cone of nonincreasing sequences each functional is a nonnegative combination
of the jumps an − an+1 with explicit piecewise linear weights (tents). Section 3 shows that every
tent is dominated by an initial tent with v ≥ 2r (which gives Theorem 1.2), and that initial tents
with v ≥ 4r are dominated by convex combinations of two initial tents in the range 2r ≤ v ≤ 4r + 1.
For the latter we exhibit, in Section 4, an explicit initial interval {1, . . . , T } and split point R for Ca
that works simultaneously for all jumps. The certificate inequalities are verified exactly for r ≤ 100;
for r ≥ 101 we compare harmonic numbers with logarithms and verify the resulting continuum
inequality on boxes with Arb. Section 5 assembles the proof.

2

Tent functionals
P

Throughout, Xm =
k≤m xk denotes partial sums of a sequence x (X0 = 0). For integers
0 ≤ u < r < v define the linear functional
Φu,r,v (x) =

r
i
X
2 h
r−u
2
(Xr − Xu ) −
(Xv − Xu ) =
(xk − xJ ),
v−u
v−u
v − u k=u+1

2

J = {u + 1, . . . , v},


and the tent weights
ωn(u,r,v) =

2 min{(r − u)(v − n), (n − u)(v − r)}
(v − u)2

(u < n < v),

ωn(u,r,v) = 0 otherwise.

As a function of a real variable n, ω (u,r,v) is the piecewise linear function that vanishes at u and v,
is linear on [u, r] and on [r, v], and has height 2(r − u)(v − r)/(v − u)2 ≤ 12 at n = r.
Lemma 2.1. Let x be a real sequence and J = {u + 1, . . . , v} with v − u ≥ 2.
(i) Φu,r,v (x) ≤ Ω(x; J) for every u < r < v; if x is nonincreasing on J, then Ω(x; J) =
maxu<r<v Φu,r,v (x).
(ii) Φu,r,v (x) =

(u,r,v)
.
n=1 (xn − xn+1 ) ωn

Pv−1

(iii) If z is nonincreasing then Φ0,R,T (z) ≥ 0 for all 1 ≤ R < T .
Proof. (i) Since k∈J (xk −xJ ) = 0 we have k∈J |xk −xJ | = 2 k∈J (xk −xJ )+ ≥ 2 rk=u+1 (xk −xJ ).
If x is nonincreasing on J, the indices with xk ≥ xJ form an initial segment {u + 1, . . . , r} of J,
P
and choosing this r gives equality. (ii) For k ≤ v we have xk = xv + v−1
n=1 (xn − xn+1 )en (k), and
Φu,r,v depends only on x1 , . . . , xv , is linear and vanishes on constants. For x = en , Xm = min(m, n):
if n ≤ u or n ≥ v then X is affine on [u, v] and Φu,r,v (en ) = 0; if u < n ≤ r then Xr − Xu =
Xv − Xu = n − u and Φu,r,v (en ) = 2(n − u)(v − r)/(v − u)2 ; if r ≤ n < v then Xr − Xu = r − u,
(u,r,v)
Xv − Xu = n − u and Φu,r,v (en ) = 2(r − u)(v − n)/(v − u)2 . In each case this is ωn
. (iii)
2R
Φ0,R,T (z) = T z{1..R} − z{1..T } ≥ 0, because the average of a nonincreasing sequence over an initial
segment decreases with the length.
P

P

P

P

In particular, for nonincreasing x all coefficients cn = xn − xn+1 in (ii) are nonnegative, so
pointwise inequalities between tents become inequalities between the functionals.
Lemma 2.2. ∥en ∥∗ = 12 for every n ≥ 1.
Proof. If J contains p indices ≤ n and q indices > n, then Ω(en ; J) = 2pq/(p + q)2 ≤ 12 , with
equality for J = {n, n + 1}.

3

Domination of tents
(u,r,v)

Lemma 3.1 (domination). For integers 0 ≤ u < r < v put V = max(v, 2r). Then ωn
for every n ≥ 1.

(0,r,V )

≤ ωn

Proof. Write a = r − u ∈ [1, r] and b = v − r. All functions involved are piecewise linear in the real
variable n, and their supports satisfy (u, v) ⊂ (0, V ).
Case b ≥ r. Then V = v, and both tents vanish at n = v, are linear on [r, v] and on [u, r], and
the second one is nonnegative at n = u where the first one vanishes. It suffices to compare the peak
heights at n = r: 2ab/(a + b)2 ≤ 2rb/(r + b)2 , that is a(r + b)2 ≤ r(a + b)2 . This holds because
r(a + b)2 − a(r + b)2 = (r − a)(b2 − ar) ≥ 0 for a ≤ r ≤ b.
(0,r,2r)
Case b < r. Then v < 2r = V , and ωn
= min(n, 2r − n)/(2r) is the symmetric tent of
1
height 2 . On [u, r] the first tent rises linearly from 0 to h = 2ab/(a + b)2 ≤ 12 (by 4ab ≤ (a + b)2 ),
n
while the symmetric tent is at least 2r
≥ 0 at n = u and equals 12 ≥ h at n = r; on [r, v] the
first tent decreases linearly from h to 0, while the symmetric tent decreases linearly from 12 to
(2r − v)/(2r) > 0. Linearity on each piece gives the claim.
3


Proof of Theorem 1.2. Let J = {u + 1, . . . , v}, v − u ≥ 2. By Lemma 2.1(i), Ω(a; J) = Φu,r,v (a) for
the crossing index r. By Lemma 2.1(ii) with cn = an − an+1 ≥ 0 and Lemma 3.1,
Ω(a; J) =

X

cn ωn(u,r,v) ≤

n<v

X

cn ωn(0,r,V ) = Φ0,r,V (a) ≤ Ω(a; {1, . . . , V }).

n<V

Remark 3.2. The proof uses indices up to V = 2r > v. For finite sequences the statement is false:
for x = (1, 1, 0) on {1, 2, 3} the interval {2, 3} has mean oscillation 12 , while the initial intervals
{1, 2} and {1, 2, 3} give 0 and 49 .
(0,r,V )

Lemma 3.3 (mixture). Let r ≥ 1, V ≥ 4r, m = ⌊V /2⌋ and λ = 2r/V . Then ωn
(0,r,2r)
(0,m,V )
λ ωn
+ (1 − λ) ωn
for all n ≥ 1.

≤

Proof. We have V ∈ {2m, 2m + 1} and m ≥ 2r. Call f the left side and g the right side. As
functions of a real variable both are piecewise linear with breakpoints in {0, r, 2r, m, V }, they vanish
(0,r,2r)
at 0, and f vanishes on [V, ∞). It suffices to check g ≥ f at n = r, 2r, m. Using ωr
= 12 ,
(0,r,2r)

(0,r,2r)

(0,m,V )

(0,r,V )

ω2r
= ωm
= 0, ωn
= 2n(V − m)/V 2 for n ≤ m, ωn
3
and clearing the denominator V :

= 2r(V − n)/V 2 for n ≥ r,

n = r : V 2 + 2(V − 2r)(V − m) − 2V (V − r) = (V − 2r)(V − 2m) ≥ 0,
n = 2r :

4r(V − 2r)(V − m) − 2rV (V − 2r) = 2r(V − 2r)(V − 2m) ≥ 0,

n=m:

2m(V − 2r)(V − m) − 2rV (V − m) = 2(V − m) V (m − r) − 2rm ≥ 0,


where the last factor is nonnegative because V ≥ 2m and m − r ≥ r.

4

Certificates

For n ≥ 1 the Cesàro means of en are (Cen )k = min(1, n/k), a nonincreasing sequence, with partial
P
sums σn (m) = m for m ≤ n and σn (m) = n(1 + Hm − Hn ) for m ≥ n, where Hm = i≤m 1/i.
Hence, for 1 ≤ R < T ,

Φ0,R,T (Cen ) =

2h
T

σn (R) −

 h
i
2n


(1
−
ρ)(1
+
H
−
H
)
−
ρ
(H
−
H
)

n
R
T
R ,


 Th
i

R
σn (T ) = 2 R − ρ n (1 + HT − Hn ) ,

T

T



0,
i

n ≤ R,
R ≤ n ≤ T,
n ≥ T,
(3)

with ρ = R/T . Let rnd(x) = ⌊x + 21 ⌋.
Proposition 4.1. Let r ≥ 1 and 2r ≤ v ≤ 4r + 1. Define (T, R) as follows: for r ≤ 3 by the table
(r, v)
(T, R)
(r, v)
(T, R)

(1, 2)
(3, 1)
(3, 6)
(13, 5)

(1, 3)
(5, 2)
(3, 7)
(13, 5)

(1, 4)
(5, 2)
(3, 8)
(13, 5)

(1, 5)
(6, 2)
(3, 9)
(13, 5)

(2, 4)
(8, 3)
(3, 10)
(13, 5)

(2, 5)
(8, 3)
(3, 11)
(15, 6)

(2, 6)
(8, 3)
(3, 12)
(15, 6)

(2, 7)
(10, 4)
(3, 13)
(17, 6)

(2, 8)
(10, 4)

(2, 9)
(12, 4)

11
17
and for r ≥ 4 by rule 1, (T, R) = (rnd( 93
20 r), rnd( 6 r)), if v ≤ ⌊ 5 r⌋, and by rule 2, (T, R) =
53
17
(rnd( 10 r), 2r), if v > ⌊ 5 r⌋. Then

Φ0,R,T (Cen ) ≥ αd ωn(0,r,v)

(1 ≤ n < v),

with equality only for (r, v, n) = (2, 4, 2).
4

αd =

3371
,
6720

(4)


The rules were found by solving, for small parameters, the linear programs that encode (4) with
a probability measure over all triangles (0, R, T ); in every case a single triangle sufficed, close to the
continuous extremal triangle (0, γ0 r, γ1 r) of [1], γ0 = γ1 /(1 + log γ1 ) = 1.8327 . . ., for v near 2r. In all
93
53
11
17
1
cases v ≤ T and R ≥ r (for r ≥ 4: rnd( 11
6 r) ≥ 6 r − 2 ≥ r, rnd( 20 r) > 5 r and rnd( 10 r) > 4r + 1).
Lemma 4.2. For integers 1 ≤ j ≤ k: log(k/j) − 1/j ≤ Hk − Hj ≤ log(k/j).
Proof. Hk − Hj =
log kj − 1j .

R k+1 dt
R k dt
1
k+1
1
k
i=j+1 i lies between j+1 t and j t , and log j+1 ≥ log j − log(1 + j ) ≥

Pk

Lemma 4.3 (reductions). Let (T, R) be as in Proposition 4.1 and v0 ≤ v ≤ v1 the range of v in
which it is used.
(a) If (4) holds for n = r then it holds for all 1 ≤ n ≤ r.
(b) For n ≥ r and every real y0 ≤ v0 /r, y1 ≥ v1 /r with y0 ≥ 2,
max

v0 ≤v≤v1 , v>n

ωn(0,r,v) ≤ W (n/r),

W (x) =

2(y ∗ − x)
,
(y ∗ )2

y ∗ = min(max(2x, y0 ), y1 ),

and W is nonincreasing in x.
Proof. (a) For n ≤ r ≤ R, (3) shows that Φ0,R,T (Cen )/n is nonincreasing in n (only −(1 − ρ)Hn
(0,r,v)
depends on n), while ωn
/n = 2(v − r)/v 2 does not depend on n ≤ r. (b) For r ≤ n < v,
(0,r,v)
ωn
= 2(y − x)/y 2 with x = n/r, y = v/r, and y 7→ 2(y − x)/y 2 increases for y < 2x and decreases
for y > 2x. For fixed y the expression decreases in x, so the supremum W over y ∈ [y0 , y1 ] does
too.
Lemma 4.4 (analytic range). Let r ≥ 101 and let (T, R) be given by rule 1 or rule 2. Put t̂ = T /r,
r̂ = R/r, ρ = r̂/t̂, and for real x > 0

Φc (x) =

 h
i

2x


(1 − ρ) 1 + log r̂ − ρ log t̂ −

x

t̂
i
2h


 r̂ − ρ x 1 + log xt̂ ,
t̂

r̂

2
,
t̂ 101

x ≤ r̂,
x ≥ r̂.

Then Φ0,R,T (Cen ) ≥ Φc (n/r) for r ≤ n ≤ T . Moreover, with [y0 , y1 ] = [2, 17
5 ] for rule 1 and
1
1
[y0 , y1 ] = [ 17
−
,
4
+
]
for
rule
2,
Φ
(x)
>
α
W
(x)
for
all
x
∈
[1,
y
].
c
1
d
5
101
101
Proof. For n ≤ R, Lemma 4.2 gives HR − Hn ≥ log(R/n) − 1/n and HT − HR ≤ log(T /R), so by
2(1−ρ)
R
T
2
(3) Φ0,R,T (Cen ) ≥ 2n
, and 2(1−ρ)
≤ t̂r2 ≤ t̂ 101
. For R ≤ n ≤ T ,
T [(1 − ρ)(1 + log n ) − ρ log R ] −
T
T
HT − Hn ≤ log(T /n) gives the second formula with no error term. In both cases the expressions
depend on n, R, T only through x = n/r, t̂ and r̂.
11
For the second claim note that |T −τ r| ≤ 12 and |R−ϱr| ≤ 21 for the rule constants (τ, ϱ) = ( 93
20 , 6 )
1
1
1
1
or ( 53
10 , 2), so (t̂, r̂) lies in the box [τ − 2101 , τ + 2101 ] × [ϱ − 2101 , ϱ + 2101 ] (with r̂ = 2 exactly for
rule 2). We cover [1, y1 ] by 3000 intervals and each parameter box by 2 (rule 2: 2 × 1) sub-boxes
per coordinate, evaluate Φc in Arb ball arithmetic [2] (using the smaller of the two lower bounds
when an x-interval meets r̂), and compare with the exact rational value of αd W at the left endpoint
(Lemma 4.3(b)). All 12000 + 6000 boxes pass; the smallest certified margins are 0.003702 (rule 1, at
x = 1) and 0.016701 (rule 2).

5


Proof of Proposition 4.1. For r ≤ 100 all 2 055 250 inequalities (4) (every r, v, n) are checked in exact
(0,r,v)
rational arithmetic; equality occurs only at (2, 4, 2), and the smallest other ratio Φ0,R,T (Cen )/ωn
is 0.50527795, at (r, v, n) = (3, 6, 3). Let r ≥ 101. By Lemma 4.3(a) we may assume n ≥ r. Since
v ≤ T we have n < T , and by Lemmas 4.4 and 4.3(b), Φ0,R,T (Cen ) ≥ Φc (n/r) > αd W (n/r) ≥
(0,r,v)
17
1
1
α d ωn
, because v/r ∈ [2, 17
5 ] for rule 1 and v/r ∈ [ 5 − r , 4 + r ] for rule 2, and n/r ∈ [1, y1 ].

5

Proof of the main theorem

3371
Lemma 5.1. ∥Ce2 ∥∗ = 13440
, attained on {1, . . . , 8}.

Proof. By Theorem 1.2 it suffices to consider initial intervals {1, . . . , t}. For 2 ≤ t ≤ 120 the
3371
values Ω(Ce2 ; {1, . . . , t}) are computed exactly; the maximum is 13440
, at t = 8. For a nonnegative
nonincreasing x we have Ω(x; {1, . . . , t}) ≤ 2Xt /t, and Xt /t is nonincreasing in t; since 2X120 /120 <
3371
13440 for x = Ce2 , the larger t do not contribute.
Proof of Theorem 1.3. Let a be nonincreasing and cn = an −an+1 ≥ 0. We may assume ∥Ca∥∗ < ∞.
Step 1. We claim that Φ0,r,V (a) ≤ ∥Ca∥∗ /αd whenever r ≥ 1 and 2r ≤ V ≤ 4r + 1. Let
(T, R) be the certificate of Proposition 4.1 for (r, V ), and N = max(V, T ). On {1, . . . , N } we have
P
P
a = aN + n<N cn en , hence Ca = aN + n<N cn Cen there, and Φ0,R,T only sees indices ≤ T ≤ N .
By Lemma 2.1(iii) every Φ0,R,T (Cen ) is nonnegative, so by Proposition 4.1 and Lemma 2.1(i),(ii),
∥Ca∥∗ ≥ Φ0,R,T (Ca) =

X

cn Φ0,R,T (Cen ) ≥

n<N

X

cn αd ωn(0,r,V ) = αd Φ0,r,V (a).

n<V

Step 2. If V ≥ 4r, let m = ⌊V /2⌋ and λ = 2r/V . Lemma 3.3 and cn ≥ 0 give Φ0,r,V (a) ≤
λΦ0,r,2r (a) + (1 − λ)Φ0,m,V (a), and both terms are covered by Step 1, because 2m ≤ V ≤ 2m + 1 ≤
4m + 1. Hence Φ0,r,V (a) ≤ ∥Ca∥∗ /αd for all r ≥ 1 and V ≥ 2r.
Step 3. By the proof of Theorem 1.2, every Ω(a; J) is bounded by some Φ0,r,V (a) with V ≥ 2r.
Taking the supremum over J gives (2).
Sharpness. By Lemmas 2.2 and 5.1, ∥Ce2 ∥∗ /∥e2 ∥∗ = 3371
6720 , and the BMO seminorm is invariant
under adding constants and homogeneous, so a = λe2 + µ gives equality. For n =
̸ 2, Proposition 4.1
(0,n,2n)
1
applied to (r, v, n) = (n, 2n, n) (where ωn
= 2 ) gives ∥Cen ∥∗ ≥ Φ0,R,T (Cen ) > α2d , the
inequality being strict since equality in (4) occurs only at (2, 4, 2). Together with Lemma 2.2 this
shows that the infimum defining αd equals 3371
6720 and is attained only at n = 2.
Remark 5.2. The proof gives slightly more: for nonincreasing a, every functional Φ0,r,V (a) with
V ≥ 2r is controlled by a single explicit functional of Ca (one interval, one split point) when
V ≤ 4r + 1, and by two such functionals otherwise.

6

Verification

The repository accompanying this paper contains five independent layers.
(a) verify/verify_zero_float.py: exact rationals and Arb balls only; an abstract syntax tree
audit confirms that it contains no floating point literal, no call of float and no floating
point library (count (0, 0, 0)). It certifies Lemma 5.1, the 2 055 250 exact inequalities of
Proposition 4.1 for r ≤ 100 (with the equality case), the box verification of Lemma 4.4, the
counterexample of Remark 3.2, and exhaustive finite range checks of Lemmas 3.1 and 3.3.

6


(b) verify/hp_check.py: an independent 50 digit mpmath implementation that recomputes
∥Cen ∥∗ for n ≤ 40 and n = 100, 400, Caldera’s constant α0 , all certificates for r ≤ 30, the
certificates at the extremal v of Lemma 4.3 for r ≤ 100 and for several r > 100 directly from
harmonic numbers, the continuum inequality on a fine grid, and random stress tests of (2).
(c) pytest -W error with adversarial negative controls: a constant above αd , an exhaustive
search showing that no triangle beats αd at e2 , wrong rounding rules, a wrong mixture weight,
domination without the shift to max(v, 2r), the finite counterexample, a too small analytic
threshold, a constant above α0 in the continuum check, the geometric tail guard and the
floating point audit.
(d) Lean 4.36.0 with the core library only (no Mathlib), warnings as errors, no sorry, admit
or native_decide; every theorem depends at most on propext and Quot.sound. It proves
the algebraic inequalities behind Lemmas 3.1 and 3.3 for all parameters, the integer facts
about the rounding rules, the logical reduction of Steps 1 and 2, and it checks by kernel
evaluation Lemma 5.1 (including the tail bound), the extremal equality, and the 648 certificate
inequalities of Proposition 4.1 with r ≤ 24, recomputing harmonic numbers over the common
denominator lcm(1, . . . , T ).
(e) This paper; its numerical constants are generated from the certificate file.

7

Concluding remarks

Caldera also conjectured [1, Conjecture 2] that for 1 < p < ∞ the sharp constant in ∥Hf ∥BMOp ≥
αp ∥f ∥BMOp on nonincreasing functions is determined by χ(0,1) ; this remains open, and our numerical
experiments at p = 2 with two step functions are consistent with it. The tent formalism of Section 2
is special to p = 1, where the mean oscillation of a monotone sequence is a maximum of linear
functionals; for p > 1 the oscillation is a genuinely nonlinear function of the jumps.

References
[1] A. Caldera, The sharp reverse Hardy inequality in BMO for nonincreasing functions,
arXiv:2608.08093 (2026).
[2] F. Johansson, Arb: efficient arbitrary precision midpoint radius interval arithmetic, IEEE Trans.
Comput. 66 (2017), 1281-1288.
[3] A. A. Korenovskii, Estimates of oscillations of the Hardy transform, Math. Notes 72 (2002),
350-361.
[4] J. Xiao, A reverse BMO-Hardy inequality, Real Anal. Exchange 25 (2000), 673-678.

7

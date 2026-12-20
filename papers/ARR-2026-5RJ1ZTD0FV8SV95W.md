# A positive cubic on a product of free groups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5RJ1ZTD0FV8SV95W/](https://airr.science/papers/ARR-2026-5RJ1ZTD0FV8SV95W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5RJ1ZTD0FV8SV95W/ARR-2026-5RJ1ZTD0FV8SV95W-v1.pdf](https://airr.science/papers/ARR-2026-5RJ1ZTD0FV8SV95W/ARR-2026-5RJ1ZTD0FV8SV95W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5RJ1ZTD0FV8SV95W` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave134v2
- **AIRR-RATING-1.4 Screening:** 7.25/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265rj1ztd0fv8sv95w.v1](https://n2t.net/ark:/77985/a1arr20265rj1ztd0fv8sv95w.v1)

## How to Cite

> Lluis Eriksson (2026). A positive cubic on a product of free groups. AIRR.SCIENCE, ARR-2026-5RJ1ZTD0FV8SV95W (v1). https://airr.science/papers/ARR-2026-5RJ1ZTD0FV8SV95W/

```bibtex
@article{arr_2026_5rj1ztd0fv8sv95w,
  author  = {Lluis Eriksson},
  title   = {{A positive cubic on a product of free groups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5RJ1ZTD0FV8SV95W (v1)},
  url     = {https://airr.science/papers/ARR-2026-5RJ1ZTD0FV8SV95W/},
}
```

## Abstract

We give a rational element of the group algebra of ₂ ₂, supported on words of length at most three, which is positive in every unitary representation and has no decomposition into hermitian squares. A spectral comparison proves positivity. On a curved family of characters the cubic becomes the Motzkin sextic exactly. We also compute the full positivity region of a related family with two coefficients. For the cubic and large N, the least scalar correction admitting a certificate of radius N lies between cN⁶ and CN². With fixed left support, the right frequency must grow at least as the inverse cube root of the correction.

## Full Text

AIRR.SCIENCE · ARR-2026-5RJ1ZTD0FV8SV95W v1 [Mathematics] 18 Dec 2026

OPERATOR ALGEBRAS

/

POSITIVE POLYNOMIALS

A positive cubic on a product of free groups
Lluis Eriksson
Abstract. We give a rational element of the group algebra of F2 × F2 , supported on
words of length at most three, which is positive in every unitary representation and has
no decomposition into hermitian squares. A spectral comparison proves positivity. On
a curved family of characters the cubic becomes the Motzkin sextic exactly. We also
compute the full positivity region of a related family with two coefficients. For the cubic
and large N , the least scalar correction admitting a certificate of radius N lies between
cN −6 and CN −2 . With fixed left support, the right frequency must grow at least as the
inverse cube root of the correction.

1 The example
Slofstra’s AIM Problem 1.1 [1] asks for a positive element of C[Fn × Fn ] outside the cone
of sums of hermitian squares. Existence in rank two follows from earlier work [3, 4, 5].
Here we give a specific cubic, prove positivity directly and estimate the support needed
to certify its scalar perturbations. We claim neither priority for an explicit example nor
minimality of its support. Section 10 shows that the least possible radius lies between two
and three.
Let G = F(u, v) × F(w, d). Word length is the sum of the reduced lengths in the two
factors. Let A = C[G], with g ∗ = g −1 and conjugation on scalars. Write U = 12 (u + u∗ ),
and define V, W, D in the same way. Set
A = 1 − 12 (U + V ),

B = 12 (V − U ),

C = 21 (1 − W ).

Thus A, B commute with C, D across the two factors. No commutation within either pair
is assumed.
Theorem 1. In every unitary representation of G,
P = C 3 + B 2 C − 2B(CD + DC) + 2AD2 + (B − D)2 ≥ 0.
There are no qj ∈ A with P = kj=1 qj∗ qj , for any finite k. Moreover 64P ∈ Z[G] and its
support has radius three in the indicated generators and their inverses.
P

The denominator bound follows by expansion. The word w3 has coefficient −1/64 in P .
Sections 2 and 3 prove the two substantive assertions separately.

1


Lluis Eriksson

A positive cubic on a product of free groups

Prior results and the role of rank two
The 2021 record. The list for the June 2021 AIM workshop [1] says “The problem
is known for n = 2 so the general case is n ≥ 3.” It gives no reference or witness. The
organizers’ summary [2, page 1, problem (1)] poses the existence question without a rank
distinction.
The report on the October 2021 Oberwolfach meeting [3, pages 2666 and 2671] credits
Slofstra with describing an undecidability argument for existence on products of free
groups. His abstract identifies joint work in progress with Mehta and Zhao. Their 2022
extended abstract [4, after Theorem 1] explicitly includes free group algebras. Neither
announcement specifies a rank or a support bound. We cannot tell which argument the
AIM entry refers to. In particular it supplies no earlier formula against which to compare
lengths.
Why this covers rank two. A witness involves finitely many generators. We may
restrict to these since every representation extends by sending the others to the identity,
and any square decomposition would persist under inclusion. For at most n generators in
each coordinate use the embedding into F(a, b) given by
ι(xj ) = aj ba−j ,

0≤j<n

as in [5, Lemma 6.7]. Grouping equal adjacent indices in a reduced word leaves nonzero
powers of b separated by nonzero powers of a, proving injectivity. Positivity passes up by
restriction and failure of a square decomposition passes up by coset projection (Section 5).
Conversely, rank two embeds as a free factor in every higher rank in each coordinate. The
substitution takes radius R to at most (2n − 1)R, so existence alone yields no numerical
radius.
Mehta, Slofstra and Zhao [5, Theorem 1.1 and Corollary 1.2] prove existence over Q
for each n ≥ 2 in their December 2023 preprint. They reduce nonhalting to positivity. If
every positive input had a square certificate, testing successive finite Gram problems by
real quantifier elimination would enumerate the nonhalting machines. This contradiction
singles out no witness or support bound. On page 4 the authors say the group case did
not seem to have been known.
Single factors and abelian subgroups. For one free group, positivity implies a sum
of squares [14, Corollary 7.2]. Netzer and Thom [15, Theorem 6.1] attribute the scalar
theorem to Schmüdgen. See McCullough [12] on operator factorization and Ozawa [16,
Section 14] for the history. Helton [13] proves the analogous theorem for free polynomials.
For some E = {0, . . . , N }2 , Rudin [9, 16] gives a nonnegative example on two circles
supported in E −E with no decomposition using factors supported in E. With unrestricted
support, Scheiderer’s surface theorem [11] gives sums of squares for all nonnegative elements
of C[Z2 ]. In three variables there are nonnegative trigonometric polynomials with no finite
decomposition at any degree. See Netzer and Thom [15, Section 6] on Rudin [9] and
Scheiderer [10, Theorem 6.2]. Abelian subgroups of free groups are cyclic or trivial, so the
two projections embed any abelian subgroup of G into Z2 .
2


Lluis Eriksson

A positive cubic on a product of free groups

2 A comparison for the operator absolute value
Every representation gives selfadjoint contractions B, C, D, with C ≥ 0. Also
A + B = 1 − U,

A − B = 1 − V.

Both are positive. One might try to conclude that A ≥ |B|. This step fails even for real
matrices. Take
(
)
(
)
1 0
0 1/2
A=
,
B=
.
0 1/4
1/2 0
Here 0 ≤ A ± B ≤ 2I, yet |B| = I/2. These data are admissible since each selfadjoint
√
contraction X is the real part of X + i 1 − X 2 .
Lemma 2. Suppose A ± B ≥ 0 and a selfadjoint contraction D commutes with both
bounded selfadjoint operators A, B. Then
2AD2 + (B − D)2 ≥ 2|B|D2 .
Proof. Put σ(t) = 1 for t ≥ 0 and σ(t) = −1 otherwise. Splitting along the two spectral
projections of D for these signs gives AD2 ≥ BD|D|. For the rest only the commuting
pair B, D occurs. Its scalar remainder is
R(b, d) = (b − d)2 + 2bd|d| − 2|b|d2 .
For bd ≥ 0 this is (b − d)2 . For bd < 0, put s = |b|, ν = |d|. Then
R(b, d) = (s + ν)2 − 4sν 2 = (s − ν)2 + 4sν(1 − ν) ≥ 0.
The joint spectral theorem finishes the proof.
Proof of positivity in Theorem 1. Put S = |B|, E = σ(B). Both commute with
C, D, and SE = B, E 2 = 1. Direct expansion gives
P = C(C − S)2 + 2S(C − ED)2
+ 2AD2 + (B − D)2 − 2SD2 .

(1)

The first line consists of products of commuting positive operators. In the second square
the mixed term is −E(CD + DC), with both orders essential. The last line is positive by
Lemma 2. This proves universal positivity. □
A commutative comparison at the same radius. On three circles put Xj =
(1−cos θj )/2. The cubic X12 X2 +X1 X22 +X33 −3X1 X2 X3 has radius three and is nonnegative
by the inequality of arithmetic and geometric means. Taking θj = 2 arcsin xj gives (3), so
Section 3 excludes squares. In G even an arbitrary abelian subgroup is insufficient. Every
character of such a subgroup occurs on restriction of its induced representation, on the
line supported on the identity coset. Thus a universally positive element supported there
is nonnegative on a torus of dimension at most two and hence a sum of squares.
3


Lluis Eriksson

A positive cubic on a product of free groups

3 A sextic on the character space
A character assigns a phase to each generator. We prescribe the real parts of these phases
near the origin in R3 by
U = 1 − (x + y)2 /2,

V = 1 − (x − y)2 /2,

W = 1 − 2z 2 ,

D = xy.

(2)

The phases themselves can be taken real analytic. Use e2i arcsin t at t = (x+y)/2, (x−y)/2, z,
√
respectively, for the first three generators, and xy + i 1 − x2 y 2 for the fourth. Denote
evaluation by χx,y,z . Now
A = (x2 + y 2 )/2,

B = D = xy,

C = z2.

The penalty vanishes, and the restriction of P is the form of Motzkin [6]
M = x4 y 2 + x2 y 4 + z 6 − 3x2 y 2 z 2 .

(3)

Comparison with the polynomial construction. Mehta, Slofstra and Zhao [5, page
4] point out that a bivariate Motzkin polynomial gives an explicit example in a tensor
product of free polynomial algebras. They use one selfadjoint indeterminate from each
side. The two commute and setting all other variables to zero retracts onto C[x, y]. Using
one unitary from each side instead gives C[Z2 ], where the obstruction disappears [11].
Here B = D = xy on (2), so the penalty used in Lemma 2 vanishes and three parameters
recover the ternary form.
An integer separation certificate. On ternary sextics let L vanish on monomials with
any odd exponent. Its other values are
600 060 006 420 240 402 042 204 024 222
ijk
i j k
L(x y z ) 442 442
2
1
1 23 23
5
5
2
For a real cubic q with coefficients a, b, c, d, e, f, g, h, i, j in the order
x3 , xy 2 , xz 2 , y 3 , x2 y, yz 2 , x2 z, y 2 z, z 3 , xyz,
write B(a, b, c) = (a + b + 2c)2 + (21a + c)2 . Multiplication gives
2L(q 2 ) = 2B(a, b, c) + 2B(d, e, f )
+ (5g + 5h + 2i)2 + 21(g − h)2 + 4j 2 .

(4)

Thus L(|q|2 ) ≥ 0 also for complex cubics, whereas L(M ) = −2.
Completion of Theorem 1. For a sum of hermitian squares the restriction is a sum
of squared moduli of analytic functions, since inversion of each phase is analytic at the
base point. If the least order of a nonzero summand before squaring is k, its homogeneous
terms of order k and those of the others give a nonzero sum of squared moduli in degree 2k.
Thus (3) would require k = 3, contradicting (4). The same proof excludes any restriction
with leading term a positive multiple of M , even modulo a sum of commutators, since
characters kill commutators. □
4


Lluis Eriksson

A positive cubic on a product of free groups

4 An exact positivity boundary
The mixed product in P can be avoided at the cost of a fourth power. Consider
Qα,β = C 3 − 3B 2 C + 2AD2 + α(B − D)2 + βD4 .
Theorem 3. For real α, β, the characters detect positivity of Qα,β in all representations.
The exact region is
α = a(t) =

2(2 − t2 )
,
(1 − t)(2 − t)

β ≥ b(t) =

2(1 − t)
,
t3 (2 − t)

0 < t < 1.

No member of the region is a sum of hermitian squares.
Proof. Characters with A = B = C = 1, D = ν ∈ [0, 1] give the necessary test
α(1 − ν)2 + βν 4 ≥ 2(1 − ν 2 ).
At ν = 0 this forces α ≥ 2, and equality fails for small positive ν by the linear term. The
function a increases from 2 to infinity since its derivative has numerator 2(3t2 − 8t + 6) > 0
over the squared denominator. Fix a(t) = α. Taking ν = t yields β ≥ b(t).
For sufficiency it is enough to take equality. As before AD2 ≥ BD|D|. With S = |B|,
remove the positive operator
C 3 − 3B 2 C + 2S 3 = (C − S)2 (C + 2S).
It remains to show that for real scalars |ξ|, |η| ≤ 1, standing for joint spectral values of
B, D, and writing s = |ξ|, ν = |η|,
Φt (ξ, η) = a(t)(ξ − η)2 + b(t)η 4 + 2ξη|η| − 2s3 ≥ 0.
For ξη < 0, use a(t) > 2 and (s + ν)2 ≥ s(s2 + ν 2 ). For ξη ≥ 0 and ν ≥ s the last two
terms sum to 2s(ν 2 − s2 ) ≥ 0. Otherwise put h = s − ν. The identity
1 3
t (1 − t)(2 − t)Φt (ξ, η) =
2

(

)2

(1 − t)ν 2 − t2 h

+ t3 (1 − t)(2 + t)(1 − s)h2

(5)

+ 2t2 (1 − t)(ν − ts)2 h
proves the remaining case. This uses joint calculus only for B, D after the first comparison.
Finally (2) gives M + βx4 y 4 . Apply Section 3.
At t = 1/2, the two sharp coefficients are 14/3 and 16/3. Reducing either while fixing
the other makes the same character negative.

5


Lluis Eriksson

A positive cubic on a product of free groups

5 Consequences and finite certificates
Larger groups. For any group containing G, the same element stays positive by
restriction of representations. If an element of A is a sum of hermitian squares in the
larger group algebra, project that identity onto the coefficients in G. For each summand,
P
write q = r rqr over distinct left cosets rG, with qr ∈ A. The projection of q ∗ q is exactly
P ∗
r qr qr , a contradiction for our examples. In particular these formulas work in all the
ranks in [1].
They also give a short example in the product of two copies of H = Z2 ∗ Z2 ∗ Z2 . If
its involutions are r, s, t, send the two free generators to rs, rt in each factor. Indeed, the
presentation obtained by setting a = rs, b = rt is
rar = a−1 ,

r2 = 1,

rbr = b−1 .

It presents the semidirect product of the free group on a, b by the automorphism inverting
each generator. The cubic thus gives a witness of radius at most six in the involutions.
Existence for H × H follows already from [5]. In a related setting Fanizza et al. [7,
Theorem 1.3 and page 26] obtain a nonlocal game whose commuting value escapes every
finite level of the NPA hierarchy, including a construction by self reference. Our witness is
a group polynomial. We make no claim that it is the payoff of a game.
Denominators. If χ0,0,0 (q) ̸= 0 for q ∈ A, then q ∗ P q has leading form |χ0,0,0 (q)|2 M on
(2), excluding a square decomposition. More generally, form scalar expressions rj from A
by addition, multiplication, adjoint and inversion. Suppose every inverted subexpression
is defined and nonzero at χ0,0,0 . Then each rj (χx,y,z ) is real analytic locally by induction.
P
Hence χx,y,z (P ) = kj=1 |rj (χx,y,z )|2 cannot hold on any open neighborhood of zero by
Section 3. This leaves expressions singular there untreated.
The cost of a scalar correction. Write ΣN for sums of squares whose factors are
supported in the ball of radius N in G, and set
eN = inf{ε ≥ 0 : P + ε1 ∈ ΣN }.
A fixed ball gives a closed cone. Indeed a positive Gram matrix on the ball maps linearly
to the polynomial, and its trace equals the identity coefficient. Bounded traces give a
compact set of such matrices.
Theorem 4. There is a constant c0 > 0 such that eN ≥ c0 /N 6 for every N ≥ 1, with the
empty infimum taken as infinity. For integers m ≥ 1,
P+

66
1 ∈ Σ2m .
2m2 + 1

The lower bound holds even if arbitrary commutators may be added to the certificate.
The two exponents leave the exact decay rate open. The lower bound tracks the two
groups separately. For the upper bound we average squares and control the remainder.

6


Lluis Eriksson

A positive cubic on a product of free groups

6 How far support must extend in each factor
We prove a stronger statement allowing arbitrarily high frequencies in one generator. On
characters, write k ≥ 1 for a bound on the sum of absolute Fourier indices in u, v in each
square factor. Let l ≥ 0 bound the absolute Fourier index in d alone. There is no bound
on the frequency in w.
Theorem 5. If P + ε1 is a sum of hermitian squares with these bounds, even modulo
commutators, then for an absolute c > 0,
ε ≥ c(k 2 + l)−3 .
Taking k = l = N proves the lower half of Theorem 4. For a second application let Uj
span the left words of length at most j, and put Γ = F(w, d). Use the first assertion of
Jindal, Klep, Levenson and McCullough [8, Theorem 1.4] with coefficient space C, free
rank two, no finite dimensional factors, the theorem’s integer d = 1 and discrete group Γ.
Extent is reduced length. The hypotheses here are
X = X ∗ ∈ U2 ⊗ C[Γ],

X positive and invertible in C ∗ (F(u, v)) ⊗max C ∗ (Γ).

For X = P + ε1, ε > 0, the formula for P gives the support and Theorem 1 gives X ≥ ε1
in this full group algebra C ∗ (G). Thus X is a finite sum of squares with factors in
U1 ⊗ spanC E for some finite E ⊂ Γ. Taking k = 1 forces l ≥ (c/ε)1/3 − 1.
Setup of the proof. Evaluation at χ0,0,0 forces ε ≥ 0. Suppose εL3 → 0 along a
sequence, with L = k 2 + l. We may assume L → ∞, increasing the bounds slowly if
necessary. Choose z > 0 so that
√
√
ε = o(z 3 ).
z L → 0,
(
)
√
For example take z = L−1/2 (εL3 )1/12 + 1/L . Then kz ≤ z L → 0. Fix the w phase
from (2) at this z. Write f for the column of all square factors on characters. Then
∥f ∥2 = P + ε there. In particular ∥f ∥ is uniformly bounded, independently of the column
size.
Average f over independent inversions of u, v. This gives a vector polynomial in U, V
of total degree at most k, since opposite Fourier modes pair into Chebyshev polynomials.
√
Set the d phase to t + i 1 − t2 , and substitute
U = 1 − r/2 − t,

V = 1 − r/2 + t.

Call the resulting vector F (r, t). For real 2|t| ≤ r ≤ 1 these real parts are feasible, and
every phase choice in the average has B = D = t. Thus
∥F (r, t)∥2 ≤ z 6 + ε + t2 (r − 3z 2 ).

(6)

At r = t = 0 all phases coincide, giving equality. We compare φ(t) = F (0, t) at 0 and ±z 2 ,
extrapolating in r when t ̸= 0.
7


Lluis Eriksson

A positive cubic on a product of free groups

7 Extrapolation from two zeros
Fix a small square |x|, |y| ≤ ω, with coordinate ζ = x + iy. Suppose a vector function
g is holomorphic
inside its upper half, continuous up to the boundary, with ∥g(x)∥ ≤
q
µ exp(κ |x|) on the real edge, and ∥g∥ ≤ µeλ on the other three edges, where µ >
0, κ, λ ≥ 0. Then near zero in that half square,
(

q

)

∥g(ζ)∥ ≤ µ exp 2κ |ζ| + O(λ|ζ|) .
Indeed h = (2ωy + x2 − y 2 )/ω 2 is harmonic, nonnegative on the base and at least one on
the other edges. Apply the maximum principle to unit scalar projections after multiplying
√
by the exponential
of −2κ −iζ − λ(ζ 2 − 2ωiζ)/ω 2 , using the principal root. For real x,
q
√
2 Re −ix = 2|x|. Reflect the barrier for the lower half. The estimates are independent
of the vector dimension.
First variable. Fix small real t. The even polynomial p(q) = F (2|t| + q 2 , t) has degree
at most 2k and by (6) on |q| ≤ ω real,
∥p(q)∥ ≤ Θ + |t| |q|,

Θ = z3 +

√

ε + 2|t|3/2 .

On the complex square it is bounded by (Θ + |t|)eO(k) , by expansion on the real interval
in Chebyshev polynomials. Indeed each coefficient has norm at most twice the real
supremum and the recurrence gives exponential growth. For 0 < η ≤ 1 apply the estimate
to p(q)/(1 − iq/η) above, reversing the sign below. One may take µ = 2(Θ + η|t|),
κ = 0, λ =qO(k), since the
q reciprocal denominator on the outer edges is at most η/ω.
Taking η = 2|t| at q = i 2|t| yields
√
∥φ(t)∥ ≤ O(Θ)eO(k

|t|)

.

√
At t = 0 this holds directly. At t = ±z 2 , (6) gives ∥p(0)∥ ≤ ε. Taking η = ω/(4k) gives
√
∥p(q)∥ = O(z 2 /k) for |q| ≤ η. Since 2z/η = O(kz) → 0, evenness and Cauchy’s estimate
√
√
give ∥p(i 2z) − p(0)∥ = O(z 2 /k) · O((kz)2 ). Thus ∥φ(±z 2 )∥ ≤ ε + O(kz 4 ) = o(z 3 ).
Second variable. On a smaller fixed complex square φ(t) has norm at most eO(L) . For
fixed w, Parseval bounds the norms of the at most (2k + 1)2 (2l + 1) Fourier coefficients
of f uniformly. The Chebyshev factors grow at most exponentially in degree. The phase
√
t + i 1 − t2 and its reciprocal are holomorphic and bounded near zero, giving the same
estimate for all its powers. Apply the estimate to φ(t)/(1 − iLt)2 above and its counterpart
below, with µ = O(L−3/2 ), κ = O(k), λ = O(L). On the real axis Θ/(1 + L2 t2 ) = O(L−3/2 ).
Thus ∥φ(t)∥ = O(L−3/2 ) on |t| ≤ 1/L. Since Lz 2 → 0, Cauchy’s estimate gives
√
∥φ(z 2 ) + φ(−z 2 ) − 2φ(0)∥ = O( L z 4 ) = o(z 3 ),
contradicting ∥φ(0)∥ ≥ z 3 . This proves Theorem 5. □

8


Lluis Eriksson

A positive cubic on a product of free groups

8 Polynomial averaging with control of the radius
We give a quantitative construction for the upper bound. Kernel methods yield quadratic
rates in commutative settings [17, 18]. Here we average different parts of (1) separately,
keeping CD and DC intact. In particular we need no joint distribution for C, D.
For m ≥ 2, set wj = max(m − |j|, 0), Z =
on the circle with the probability kernel

2
2
j wj = m(2m + 1)/3. Convolve f (cos θ)

P

(
)2
X
K(θ) = Z −1 ( wj eijθ )
j

using normalized Haar measure. Denote the resulting polynomial in cos θ by Jf . The sum
inside the square is real. On Tk (cos θ) = cos(kθ) the multiplier is
ρk = Z

−1

j (wj − wj+k )

P
X
j

wj wj+k ,

1 − ρk =

2Z

2

≤ k 2 δ,

δ=

3
2m2 + 1

.

Indeed the adjacent squared differences sum to 2m, and telescoping gives the bound. Write
ρ = ρ1 = 1 − δ. In particular
t2 − J(t2 ) = (1 − ρ2 )T2 (t)/2.

(7)

Lemma 6. If f is continuous and nonnegative on [−1, 1], then (Jf )(B) and (Jf )(D)
belong to Σm−1 in their respective factors. On the square, (Jb Jd f )(B, D) belongs to Σ2m−2
for nonnegative continuous f .
Proof. Pair the kernel shifts by ϕ and −ϕ in the integral. The shifted real sum before
squaring has the form pϕ (t) ± sin θ qϕ (t) with t = cos θ and degrees at most m − 1, m − 2,
by the angle addition formulas. Averaging the squares gives p2ϕ + (1 − t2 )qϕ2 .
For X = B, D, the element 1 − X 2 belongs to Σ1 . In fact X is a convex combination of
signed unitary words g of length one, and averaging (g − X)∗ (g − X) gives the assertion.
This proves the bound for each paired kernel. Taking products across factors adds radii,
since the factors commute with one another and their adjoints. Integrals preserve the
conclusion by closedness of the cone.
The same proof permits continuous functions taking values in the other group algebra,
with each value a sum of squares of radius r. The resulting radius is at most m − 1 + r.

9


Lluis Eriksson

A positive cubic on a product of free groups

9 Cancellation after averaging
For m ≥ 2, decompose P as in (1) and Lemma 2. We average in the indicated scalar
arguments.
H(b) = C(C − |b|)2 + 2|b|(C − σ(b)D)2 ,
R(b, d) = (b − d)2 + 2bd|d| − 2|b|d2 ,
T (d) = 2(A − ρσ(d)B)d2 .
In the last line the multiplier ρ is intentional. All three are continuous. At each b, H(b) is
in Σ2 in the right factor since C = (1 − w)∗ (1 − w)/4. The middle function is nonnegative.
At each d, T (d) is in Σ1 in the left factor, using A ± B ∈ Σ1 and 0 ≤ ρ ≤ 1. Lemma 6
therefore puts
Y = (Jb H)(B) + (Jb Jd R)(B, D) + (Jd T )(D) in Σ2m .
The respective radii are at most m + 1, 2m − 2, m. Expanding H leaves 2|b|D2 as its only
term involving an absolute value. The two occurrences of 2ρB J(d|d|)(D) cancel. With
h = (J| · |)(B) and EX = X 2 − J(t2 )(X), expansion yields
P − Y = EB (1 + C) − 2(1 − ρ)B(CD + DC)
− 2(1 − ρ2 )BD + (1 + 2A − 2h)ED .

(8)

We bound the scalar correction for each term.
Words. For a hermitian element of radius k and coefficient ℓ1 norm at most a, adding
a1 gives an element of Σ⌈k/2⌉ . Pair each word with its adjoint, write it as g ∗ f with lengths
at most ⌈k/2⌉, and use 1 + Re(λg ∗ f ) = (g + λf )∗ (g + λf )/2 for |λ| = 1. The two middle
terms in (8) thus cost at most 4δ each at radius two, since B, C, D have coefficient norm
one and 1 − ρ2 ≤ 2δ.
Products. Say X has bound a at radius r when a1 ± X ∈ Σr . Bounds multiply across
the factors by averaging the two matching or opposite sign products. By (7), EB , ED
have bound 2δ at radius one, since 1 ± T2 (X) for X = B, D are 2X 2 , 2(1 − X 2 ), both in
Σ1 . The element 1 + C has bound two at radius one. Both h, 1 − h are in Σm−1 , and
A, 2 − A ∈ Σ1 . Hence 1 + 2A − 2h has bound five at radius m − 1. The first and last
terms cost 4δ, 10δ, at radii two and m, respectively. Indeed
5 − (1 + 2A − 2h) = 2(2 − A) + 2h,

5 + (1 + 2A − 2h) = 4 + 2A + 2(1 − h).

Adding the four corrected terms to Y gives P + 22δ 1. For m = 1, the word estimate alone
suffices. The formula gives ∥P ∥1 ≤ 1 + 1 + 4 + 4 + 4 = 14, hence P + 22 · 1 ∈ Σ2 . This
proves Theorem 4. □

10


Lluis Eriksson

A positive cubic on a product of free groups

10 Scope and reproducibility
The comparison in Lemma 2 uses the sign of a right operator to choose between A + B and
A − B on the left. The joint scalar estimate that follows it is sharp for that comparison
with BD|D|, as b = 1, d = −1 shows. This does not determine the least coefficient of
(B − D)2 in the full cubic.
What the radius proves. The minimum witness radius in G is either two or three.
Indeed, write a hermitian element of radius at most one as
c1 +

X

(cg g + cg g ∗ ).

g∈{u,v,w,d}

Choosing each phase independently to minimize its term gives c ≥ 2 g |cg | under positivity.
For cg ̸= 0 the corresponding pair plus 2|cg |1 is |cg |(1 + λg g)∗ (1 + λg g) with λg = cg /|cg |.
The remaining constant is nonnegative. Theorem 1 supplies the upper bound. This
argument leaves radius two undecided.
P

Checking the support counts. Put Q′ = 3Q14/3,16/3 . Group terms by left length,
writing A0 = A − 1 and B2 = B 2 − 1/4. Then
P = C 3 + 3D2 + (1 + C)/4
+ 2A0 D2 − 2B(CD + DC + D) + B2 (1 + C),
Q′ = 3C 3 + 20D2 + 16D4 + (14 − 9C)/4
+ 6A0 D2 − 28BD + B2 (14 − 9C).
The four inverse pairs in B 2 contribute 1/4, leaving twelve distinct words in B2 , each
of absolute coefficient 1/16. At left length one each letter pairs with the three words in
D2 and, disjointly, the ten in CD + DC + D or the two in D. At length zero expand
C = (2 − w − w∗ )/4 and D = (d + d∗ )/2, combining constants and equal powers. The
entries below give the number of words and the sum of absolute coefficients, respectively.
Left length
0
1
2
Total
P
(9, 9/2) (52, 8) (36, 3/2)
(97, 14)
′
Q
(11, 161/4) (20, 34) (36, 21/2) (67, 339/4)
1
All coefficients are in 64
Z. Those of w3 are −1/64, −3/64, so 64 is necessary in both cases.
The exact verifier also checks (8) with ordered products and rebuilds the matrix of 2L
from (4).

Formal scope. The Lean proofs cover integer identities and inequalities. They check
the scalar remainder in Lemma 2 after clearing denominators, the cubic part of (1) with
separate symbols for CD, DC, both scalar substitutions, and (4) on the ten even coefficients
for finite lists of integer cubics. For (5) they use t = p/r, s = u′ /n, ν = v ′ /n and check
the sign cases and contact. The operator and analytic arguments, passage to real and
complex coefficients, monotonicity of the boundary, subgroup arguments and all support
estimates are proved on paper.
11


Lluis Eriksson

A positive cubic on a product of free groups

References
[1] W. Slofstra. Positive elements that are not sums of squares in group algebra. Noncommutative
inequalities, American Institute of Mathematics, June 2021, Problem 1.1.
[2] I. Klep, S. McCullough and J. Volčič, organizers. Noncommutative inequalities. Summary of
AIM workshop 963, June 2021, pages 1 to 3.
[3] H. Fawzi, O. Fawzi, A. Harrow and M. Laurent, organizers. Geometry and Optimization in
Quantum Information. Oberwolfach Report 49/2021. See the introduction, page 2666, and
W. Slofstra, Decision problems for positivity and sums of squares, page 2671.
[4] A. Mehta, W. Slofstra and Y. Zhao. Positivity is undecidable in tensor products of free
algebras. MTNS 2022 Extended Abstracts, Bayreuth, PDF page 709.
[5] A. Mehta, W. Slofstra and Y. Zhao. Positivity is undecidable in tensor products of free
algebras. J. Eur. Math. Soc., online 2026. arXiv 2312.05617, v1 (2023), v2 (2026).
[6] T. S. Motzkin. The arithmetic geometric inequality. In Inequalities, proceedings of the
symposium at Wright Patterson Air Force Base, Academic Press, 1967, pages 205 to 224.
[7] M. Fanizza, L. Kroell, A. Mehta, C. Paddock, D. Rochette, W. Slofstra and Y. Zhao. The
NPA hierarchy does not always attain the commuting operator value. arXiv 2510.04943,
version 4.
[8] A. Jindal, I. Klep, J. Levenson and S. McCullough. Fejér Riesz factorization for free products.
arXiv 2611.08554, version 1.
[9] W. Rudin. The extension problem for positive definite functions. Illinois Journal of
Mathematics 7 (1963), 532 to 539.
[10] C. Scheiderer. Sums of squares of regular functions on real algebraic varieties. Transactions
of the American Mathematical Society 352 (2000), 1039 to 1069.
[11] C. Scheiderer. Sums of squares on real algebraic surfaces. Manuscripta Mathematica 119
(2006), 395 to 410.
[12] S. McCullough. Factorization of operator valued polynomials in several noncommuting
variables. Linear Algebra and its Applications 326 (2001), 193 to 203.
[13] J. W. Helton. “Positive” noncommutative polynomials are sums of squares. Annals of
Mathematics 156 (2002), 675 to 694.
[14] M. Bakonyi and D. Timotin. Extensions of positive definite functions on free groups. Journal
of Functional Analysis 246 (2007), 31 to 49.
[15] T. Netzer and A. Thom. Real closed separation theorems and applications to group algebras.
Pacific Journal of Mathematics 263 (2013), 435 to 452. arXiv 1110.5619.
[16] N. Ozawa. About the Connes embedding conjecture. Algebraic approaches. Japanese Journal
of Mathematics 8 (2013), 147 to 183. arXiv 1212.1700.
[17] M. Laurent and L. Slot. An effective version of Schmüdgen’s Positivstellensatz for the
hypercube. arXiv 2109.09528.
[18] F. Bach and A. Rudi. Exponential convergence of sum of squares hierarchies for trigonometric
polynomials. arXiv 2211.04889.

12

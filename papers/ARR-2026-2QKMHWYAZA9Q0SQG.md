# Spectral variance in three-dimensional hierarchical laminates

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2QKMHWYAZA9Q0SQG/](https://airr.science/papers/ARR-2026-2QKMHWYAZA9Q0SQG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2QKMHWYAZA9Q0SQG/ARR-2026-2QKMHWYAZA9Q0SQG-v1.pdf](https://airr.science/papers/ARR-2026-2QKMHWYAZA9Q0SQG/ARR-2026-2QKMHWYAZA9Q0SQG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2QKMHWYAZA9Q0SQG` (`v1`) · **Date:** `2026-12-18` · **License:** `CC0-1.0`
- **Authors:** Anonymous
- **Subjects:** Mathematical physics, Applied mathematics
- **Keywords:** theory of composites, hierarchical laminates, spectral variance, effective conductivity, Stieltjes functions, Milton composites
- **AIRR-RATING-1.4 Screening:** 6.58/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262qkmhwyaza9q0sqg.v1](https://n2t.net/ark:/77985/a1arr20262qkmhwyaza9q0sqg.v1)

## How to Cite

> Anonymous (2026). Spectral variance in three-dimensional hierarchical laminates. AIRR.SCIENCE, ARR-2026-2QKMHWYAZA9Q0SQG (v1). https://airr.science/papers/ARR-2026-2QKMHWYAZA9Q0SQG/

```bibtex
@article{arr_2026_2qkmhwyaza9q0sqg,
  author  = {Anonymous},
  title   = {{Spectral variance in three-dimensional hierarchical laminates}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2QKMHWYAZA9Q0SQG (v1)},
  url     = {https://airr.science/papers/ARR-2026-2QKMHWYAZA9Q0SQG/},
}
```

## Abstract

Near the coated-sphere endpoint we bound spectral variance from below at every volume fraction. A seven-stage isotropic construction attains the same order. The method uses a matrix logarithmic determinant inequality and gives a quantitative test at two reciprocal contrasts.

## Full Text

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
Spectral variance in three-dimensional
hierarchical laminates
Anonymous · 18 December 2026
Abstract. Near the coated-sphere endpoint we bound spectral variance from below at every volume
fraction. A seven-stage isotropic construction attains the same order. The method uses a matrix
logarithmic determinant inequality and gives a quantitative test at two reciprocal contrasts.
Main result
The phases have scalar conductivities z, 1 and fractions f, g = 1 − f in (0, 1). Let s(z) = tr K(z)/3
for one fixed geometry. The probability ν in (2) has mean q and variance V . Both are determined
by the expansion at z = 1,
q = s′′′(1) 2f g , V = − s(4)(1) 8f g − q2, δ = q − g/3 ≥ 0.
Theorem 1. Every finite hierarchical laminate with arbitrary normals, and every weak spectral
limit at a nonpure fraction satisfies
V ≥ √g δ3/2 max { 1 5 − √ δ/g, 4 25 ( 1 − 10 3 √ δ/g )2 + } .
For 0 < δ ≤ g/6 a laminate isotropic at every contrast attains V = √g δ3/2(1/ √ 6 − √ δ/g). Thus
the infimum of V has order δ3/2 as δ ↓ 0 at fixed f . The sharp constant is open.
SCALED VARIANCE
0
0.1
0.2
0.3
0.4
0 0.1 0.2 0.3 0.4
Square root of the relative shift in the mean
Explicit laminate
Upper bound on the minimum
All laminates
Lower bound on the minimum
Values at zero are limits.
The vertical coordinate is V /(√g δ3/2) and the horizontal coordinate is √ δ/g. The lower curve coincides with
the axis after 0.3. Shading indicates excluded values.
A test at fixed contrasts
For the half-volume test of Bogdan [2] we obtain S < 863823/3250000 at contrasts 25 and 1/25 (Sec-
tion 7). We do not exhibit a periodic cell exceeding this bound. The appendix includes executable
checks.
Anonymous · Spectral variance LAMINATES / 1

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
1 Spectral description of the two readings
Let χ indicate the phase of conductivity z, with mean f ∈ (0, 1), and put g = 1 − f . The three field
responses to unit loadings are columns of Ez , with EEz = I. Use the volume-averaged Frobenius
inner product. In a periodic cell, Γ is the orthogonal projection onto mean-zero gradients, applied
columnwise. Its Fourier symbol at nonzero wave vector k is kk⊤/|k|2.
The same projection on a tree
A laminate is a finite binary tree with pure leaves, interpreted by successive homogenization at
separated length scales. Each internal node mixes its children in positive shares along a unit normal
n. Weight leaves by volume. At a split, take the orthogonal projection onto the scalar function
supported on that node, constant on each child, with zero mean and unit norm. Tensor this projection
with nn⊤ and sum over the nodes to obtain Γ [2]. These scalar functions form an orthonormal basis
for mean-zero leaf data.
Tangential continuity puts Ez −I in the range of Γ. Normal flux continuity gives Γ[(1+(z−1)χ)Ez ] =
0. Both equations hold also for a periodic cell. With x = z − 1, v = χI, T = χΓχ and W = Γv, we
obtain
Ez = I − xΓ(χEz ), χEz = (I + xT )−1v. (1)
The matrix W is real symmetric and tr W = χ − f . Indeed, the trace of each rank-one projector is
one. Orthogonality also gives ∥W ∥2 = f g by summing the squared scalar coefficients of χ − f .
Two normalizations
T is a positive contraction. Write dω = ⟨v, dPT v⟩/f for its scalar spectral measure, where PT denotes
its spectral resolution. Then
∫
dω = 3,
∫
t dω = g, and dν = t dω/g is a probability measure on
[0, 1]. Taking the trace of the mean flux gives
s(z) = 1 + f x 3 ∫ dω(t) 1 + xt = 1 + f x − f gx2 3 ∫ dν(t) 1 + xt . (2)
Since T v = χW , the conditional average on phase χ = 1 satisfies E1 tr W 2 = ∫ t2 dω = g ∫ t dν. For
f = 1/2 define Bogdan’s score S = [841s(25)/25 + 10201s(1/25)]/16900 and C = 4321/16250. Then
C − S =
∫
D(t) dν(t), D(t) = 24 325 (t − 1/5)2 (t + 1/24)(25/24 − t) . (3)
Equation (3) explains the difficulty. A measure close to a point mass at 1/5 gives a high score. The
moment constraints alone allow that point mass. We need information specific to the electric fields
of a laminate.
Setting and prior work
Milton [1] asked whether hierarchical laminates suffice to realize all isotropic two-phase response
functions in three dimensions. Bogdan [2] obtained a variance condition from the nonvanishing of
leaf determinants and proposed this test. His later manuscript [3] reports separation in a dilute
regime. We study the quantitative behavior near q = g/3 and at equal fractions, using a different
integral estimate on the same determinants.
Anonymous · Spectral variance LAMINATES / 2

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
2 The cost of keeping a determinant nonzero
For a strictly proper matrix function U with no poles in ℜy ≥ 0, define
∥U ∥2 2 = 1 2π ∫ R ∥U (iw)∥2 F dw.
Lemma 2. Let G(y) = yI + Y + U (y) be a real rational m × m matrix with U as above, Y real
symmetric and det G ̸= 0 in ℜy ≥ 0 except possibly at 0. Write Y = P − N , where P, N are the
positive and negative parts, both positive semidefinite and P N = 0. Then
∥U ∥2 2 ≥ 1 3 tr N 3. (4)
Proof. Set B = yI + P and Z = GB−1 − I = −N/y + U B−1. In ℜy > 0 take the analytic branch
of log det(I + Z) tending to zero at infinity. Define
H(y) = tr N 2 − 2 tr(N U ) − 2y2{tr Z − log det(I + Z)}.
On y = iw, w ̸= 0, apply u − 1 − log u ≥ 0 to each squared singular value of I + Z. Expanding the
square and using B−1N = N/y gives
0 ≤ w2{∥I + Z∥2 F − m − 2 log | det(I + Z)|}
= w2∥U B−1∥2 F + ℜH(iw) ≤ ∥U (iw)∥2 F + ℜH(iw).
At zero Z = O(1/y) and the logarithm of the rational determinant grows at most logarithmically,
so H is bounded. If U = U0/y + O(y−2), then Z = −N/y + U0/y2 + O(y−3). The series of the
logarithm gives
tr Z − log det(I + Z) = tr N 2
2y2 + tr(N 3)/3 − tr(N U0) y3 + O(y−4).
Thus H(y) = −2 tr(N 3)/(3y) + O(y−2). Integrate up the imaginary axis, indenting at zero, and
close clockwise in the right half-plane. The small arc contributes zero in the limit. The large
arc contributes 2πi tr(N 3)/3. Taking real parts after division by 2πi yields ∫ R ℜH(iw) dw/(2π) =
− tr(N 3)/3. The contour is symmetrically truncated and ℜH(iw) = O(w−2) at infinity. Integration
of the boundary inequality proves (4). □
Sharpness for the analytic class
For scalar Y = −a < 0, take Gn = y(y/(y + a/n))n. The excess in (4) is the integral of w2(e−u −
1 + u) against dw/(2π), where u = n log(1 + a2/(n2w2)). It tends to zero by domination by
min(a2, a4/(2w2)). Diagonal sums cover symmetric Y after rotation, using y + c for c ≥ 0. This
establishes sharpness only for the analytic class of Lemma 2.
Anonymous · Spectral variance LAMINATES / 3

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
3 From leaf fields to a spectral inequality
Invertibility at complex contrasts
For a finite laminate, every leaf field Ez is invertible for z ∈ C \ (−∞, 0]. This is the laminate
property exploited in [3]. To see it directly, take children with tensors K1, K2 and shares u, 1 − u.
Put ∆ = K1 − K2 and b = n⊤((1 − u)K1 + uK2)n. The matrices mapping the parent field to the
children’s fields are
A1 = I − (1 − u)nn⊤∆/b, A2 = I + unn⊤∆/b.
Rotating by the scalar e−i arg(z)/2 gives both pure phases positive definite Hermitian part. This
property passes to each parent, since the effective tensor is
uK1A1 + (1 − u)K2A2 = uA∗ 1K1A1 + (1 − u)A∗ 2K2A2.
The identity follows from the common normal flux and uA1 + (1 − u)A2 = I. In particular b ̸= 0 at
each step. The determinants of A1, A2 are n⊤K2n/b and n⊤K1n/b. They are nonzero, as are their
products.
Changing the contrast
Here P denotes a scalar prefactor. Take real rational ϕ(y) = y + O(1) and P (y) = y + p + O(y−1)
with no poles on the closed right half-plane. Require that there, except at the origin, ϕ avoid (−∞, 0]
and P avoid zero. Allow ϕ(0) ≥ 0. Then 1 + 1/ϕ also avoids the slit except at the origin. On each
leaf with χ = 1 set
G = P (y)E1+1/ϕ(y), Y = pI − W, U = G − yI − Y.
Equation (1) gives the field χU = RT (y)v by spectral calculus, where
Rt(y) = P (y) ϕ(y) ϕ(y) + t − y − p + t. (5)
For each t ≥ 0 the transfer Rt is strictly proper with no poles on ℜy ≥ 0. At t = 0 cancel the common
factor ϕ. Thus the origin presents no pole of G even when its determinant vanishes. Invertibility
elsewhere permits Lemma 2.
Averaging the cost
Write Y− for the positive semidefinite negative part. By summing (4) over the indicated leaves and
using (5) we get
E1 tr Y 3 − ≤ 3
∫
∥Rt∥2 2 dω = 9 ∥R0∥2 2 + 3g
∫ ∥Rt∥2 2 − ∥R0∥2 2
t dν. (6)
For finite trees ν gives no mass to zero. For the functions below, the quotient in (6) extends
continuously to zero. No assumption about the determinant in a general periodic cell enters this
inequality.
Anonymous · Spectral variance LAMINATES / 4

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
4 A centered matrix inequality
On phase χ = 1 the matrix Y = pI − W has trace −b, where b = g − 3p. Choose p < g/3. From
Section 1 we have
E1 tr Y 2 = 3p2 − 2pg + gq = b2/3 + gδ.
This also proves δ ≥ 0, since tr Y 2 ≥ b2/3 pointwise.
Lemma 3. Let Y be real symmetric of order three with tr Y = −b < 0. If Lb = θ ≥ 717/500,
then
tr Y 2 − L tr Y 3 − ≤ b2/3 − Lb3/9. (7)
Equality holds for Y = −bI/3.
Proof. Put ui = −λi(Y )/b so ∑ i ui = 1. The desired claim is
∑
i
u2 i − 1/3 ≤ θ
(∑
i
(ui)3 + − 1/9
)
.
The parenthesis is nonnegative by convexity. It suffices to prove the claim at θ = 717/500.
All entries nonnegative
On the simplex take a maximizer of ∑ i(u2 i − θu3 i ) with the fewest positive entries. For two entries
with a fixed sum s and product r, their contribution is s2 − θs3 + (3θs − 2)r. Unequal positive entries
have product strictly inside its interval, so they could either be improved or merged without loss.
The maximizer has j equal positive entries. For j = 1, 2, 3 check 1/j − 1/3 ≤ θ(1/j2 − 1/9).
One or two positive entries
For one positive entry u ≥ 1 the other squares total at most (u−1)2. We have 2u2−2u+2/3 ≤ u3−1/9
by checking the value and derivative for u ≥ 1.
For two positive entries and a negative one, fix the sum of the positive entries and apply the same
affine-product argument. One endpoint gives the previous case. At the other, both positive entries
equal m ≥ 1/2. The inequality reduces to
717
500 (2m3 − 1/9) − 6(m − 1/3)2 ≥ 0.
This cubic has discriminant −32459307/15625000000 < 0, so it has a single real root. It is positive
at 1/2 and its leading coefficient is positive. This proves (7). □
Anonymous · Spectral variance LAMINATES / 5

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
5a A variance bound for every fraction
For 0 < a < g/3 and e > 0 choose
p = g/3 − a, d = q − p = δ + a, D = d + e, ϕ(y) = y(y + e) y + D , P (y) = y + p.
The numerator of ϕ + t is y2 + (t + e)y + Dt, stable for t > 0. Thus the slit and nonvanishing
conditions in Section 3 hold. Equation (5) gives R0 = 0 and
Rt = t (t − q)y + D(t − p) y2 + (t + e)y + Dt , H(t) := 2 ∥Rt∥2 2 t = t(t − q)2 + D(t − p)2 t + e .
The norm follows from the companion Gramian diag(1/(Dt), 1)/(2(t+e)) for t > 0, using the method
in Section 8. Extend H continuously to zero.
With b = 3a, θ = 36/25 and L = θ/b, averaging (7) and applying (6) gives
2aδ
θ + 2a3 g ≤ ∫ H(t) dν(t).
Put Q = q + e. Division about the mean, using
∫
(t − q) dν = 0, gives
∫
H dν = V + Dd2
Q + d
(
1 − 2D Q + Dd Q2
) ∫ (t − q)2
t + e dν ≤ D e V + Dd2 Q .
Indeed d < q < Q and the last integral is at most V /e. We have proved
V ≥ e D ( 2aδ θ + 2a3 g − Dd2 q + e ) . (8)
An explicit choice
Only 0 < x =
√
δ/g < 3/10 needs consideration. Set
c = 3/10 − 2x/5, h = 1 − 10x/3, u = 2h/5, a = gxc, e = gxu.
Write v = c + x, m = u + v and Q0 = 1/3 + x2 + xu. Divide the right side of (8) by g2x3. The excess
over 4h2/25 equals uJ(x)/(mQ0), with
J(x) =
(
25c/18 + 2c3 − 2hm/5 ) Q0 − mv2.
For x = 3z/[10(1 + z)] the polynomial 28125000(1 + z)5J(x) equals
5037z5 + 466951z4 + 1369255z3 + 1321050z2 + 432250z + 15625.
All coefficients are positive. Since g2x3 = √g δ3/2 the second lower estimate follows. The moments
are continuous under weak convergence. Phase exchange replaces g, q by f, 1 − q and preserves V ,
as follows by substituting zs(1/z) in (2).
Anonymous · Spectral variance LAMINATES / 6

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
5b A stronger estimate near the endpoint
We sharpen the leading lower coefficient by proving
V + δ2 ≥ 1 5 √g δ3/2. (8a)
Again write x =
√
δ/g. Only 0 < x < 1/5 requires proof. Choose
α = 71/200, d = αgx, a = (α − x)gx, p = g/3 − a, b = 3a, L = (717/500)/b.
Here p > 0 and d = q − p. Put z = y/d and take
A(z) = z4 + 2.6z3 + 4z2 + 2.6z + .3, B(z) = z3 + 3.6z2 + 6.2z + 4.8,
ϕ(y) = dA(z)/B(z), P (y) = y + p.
Appendices A and B check that A, B are Hurwitz and that ℑ[A(iw)B(−iw)]/w > 0 for w > 0. Thus
A + uB has no imaginary-axis roots for u ≥ 0, including at zero. Since all roots start on the left and
the degree stays fixed, they stay on the left. In this case ϕ(0) = d/16.
For u = t/d, r = q/d and U = A − (z − 1)B define
F (u, r) = 2u
‖‖‖‖ (u − r)B + U A + uB ‖‖‖‖ 2 2
using the norm in z. The fraction multiplied by t equals Rt. Thus R0 = 0 and 2 ∥Rt∥2 2 /t = d2F (u, r).
Put K(u, r) = [F (u, r) − F (r, r) − (u − r)∂1F (r, r)]/(u − r)2, extended by cancellation. By (6)–(7),
with θ = 717/500, dividing by g2x2 and canceling the linear term gives
B∗ := x[2(α − x)/θ + 2(α − x)3] ≤ α2F (r, r) + sup
u≥0
K(u, r) V g2x2 .
The supremum is finite and at least one by the limit at infinity. The rational test is
B∗ − α2F (r, r) − x(1/5 − x)K(u, r) > 0, r = (1/3 + x2)/(αx).
Taking the supremum of K and comparing gives V ≥ g2x3(1/5 − x), which is (8a).
Certificate
Both inner-product methods of Section 8 agree. The last fraction has numerator and denominator
of bidegrees (20, 4) and (16, 4) in (x, u). Normalize the denominator positive at (1/10, 1) and remove
the numerator factor x. In either polynomial of x-degree j, substitute x = v/(5 + 5v) and multiply
by (5 + 5v)j . Every coefficient in v is positive at u = 0 and has no positive real root by exact root
counts. The appendix instead checks the signs directly by coefficients. Each coefficient polynomial Q
has degree four, and both (1 + w)4Q(.47w/(1 + w)) and Q(.47 + w) have strictly positive coefficients.
Anonymous · Spectral variance LAMINATES / 7

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
6 An explicit family with the same power
We construct an isotropic laminate at each fixed f . Put q0 = g/3, let 0 < a < q0 and write x = z − 1.
In this section a coating is one lamination with pure phase 1 (conductivity one). Removing d means
reducing the current volume fraction v of the z phase to v − d by retaining share (v − d)/v of the
current composite.
Two inner coatings
For a diagonal tensor the normal conductivity combines harmonically and each transverse conduc-
tivity arithmetically. Thus v/(Kjj − 1) increases by d for the normal component and stays fixed for
the other components. Starting from pure z, remove 3a/2 along axis 1 and then 3a/2 along axis 2.
The fraction is v = 1 − 3a and the entries are T, T, N with
T = 1 + vx 1 + 3ax/2 , N = 1 + vx.
Two rotations and three outer coatings
Relabel the diagonal as (N, T, T ). Mix with the first-two-axis exchange in shares 1/3, 2/3 normal to
axis 3. Mix the result equally with its last-two-axis exchange normal to axis 1. The common normal
columns make both averages arithmetic, giving s0I for s0 = (N + 2T )/3 [4]. These shares work at
all contrasts.
Remove q0 − a along each of the three coordinate axes. The final fraction is f . Each of the three
transformed components receives the same increment, so the final tensor is isotropic and
f
s − 1 = v s0 − 1 + q0 − a = 1 x + q0 − a2x 2 + ax . (9)
All shares are valid since v > f > 0. At a = q0 omit the three outer coatings.
The resulting moments
Expanding (9) at x = 0 through degree four and comparing with (2) gives
δ = 3a2
2g , V = 3a3 4g − 9a4 4g2 , V√g δ3/2 = 1√ 6 − √ δ/g.
As a ranges up to q0, δ covers (0, g/6]. The family and the lower bounds in Sections 5a and 5b prove
Theorem 1. □
In particular, no positive lower bound proportional to δγ with γ < 3/2 can hold for all sufficiently
small positive shifts at fixed f . The limiting ratio for the infimum, if it exists, is between 1/5 and
1/
√
6. We have not determined it.
Interpretation in the fields
Let M = χ(W − gI/3) denote the trace-free part of the first field correction on the variable phase.
Then ∥M ∥2 = f gδ. Also ΓM = (ΓχΓ − gI/3)W , so ∥ΓM ∥2 = f g(V + δ2) by (2), or by applying T
to v. Thus (8a) says
∥ΓM ∥2 ≥ ∥M ∥3
5√f .
For our seven-stage family the ratio √f ∥ΓM ∥2/∥M ∥3 equals 1/ √ 6.
Anonymous · Spectral variance LAMINATES / 8

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
7 An improved two-reading test
Theorem 4. At f = g = 1/2, for every hierarchical laminate of any finite depth with any
normals and for limits of those readings,
S = 841 s(25)/25 + 10201 s(1/25) 16900 < 863823 3250000 = 0.2657916923076923 . . . .
The normalized trace also covers anisotropic laminates.
For this score the excluded interval below C = 4321/16250 has width 116 millionths here and 3.4
millionths in [2]. This section uses the determinant method directly, since applying Theorem 1 alone
does not yield this number.
Transfer polynomials
The decimals below are exact. Use d = .058545, q∗ = .182126, p = q∗ − d, k = 2.626, L = 11.095,
b = 1/2 − 3p. Thus Lb = 1.434106415. Let A, B, R be polynomials in ξ = y/d with the following
coefficients in ascending order.
A : (.000581, .029315, .367436, .99596, 1.619438, 1.431348, 1),
B : (.015543, .549362, 1.717361, 3.037562, 3.368192, 2.431348, 1),
R : (−.002035, −.212059, −.448697, −.438454, −.394352, −.082279).
Use the rational functions
ϕ = d ξA/B, P = d
(
ξ + p/d + R/B
)
, τ = t/d.
Appendices A and C verify that A, B and (ξ + p/d)B + R are Hurwitz. The same code proves
ℜ[A(iw)B(−iw)] > 0 for w2 ≥ 0 by exact root counting and by two coefficient tests. Thus ϕ is
nonreal on the imaginary axis except at zero. For τ > 0, ξA + τ B has no imaginary-axis root.
The root starting at zero moves left with derivative −B(0)/A(0). The others start in the open left
half-plane. Since the leading coefficient is fixed they stay there for finite positive τ . This proves the
required slit condition.
Rational form of the residual
Equation (5) becomes Rt(y) = d(g1(ξ) + τ g2(ξ)), where
g1 = R/B, g2 = ξ(A − B) + (τ − p/d)B − R ξA + τ B .
Write E = ∥g1∥2 2, J = ⟨g1, g2⟩2 and M = τ ∥g2∥2 2 using the norm in ξ. Compute for t > 0. The
rational functions J, M have finite limits at zero after cancellation even though g2 may have a pole
at ξ = 0 there. Scaling frequency gives ∥R0∥2 2 = d3E and (∥Rt∥2 2 − ∥R0∥2 2)/t = d2(M + 2J).
Anonymous · Spectral variance LAMINATES / 9

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
8 Two calculations of the certificate
Combining (6) and (7) gives
∫
F dν ≤ 0, where
F (t) = 3p2 − p + t 2 − b2 3 + Lb3 9 − L [ 9d3E + 3 2 d2(M + 2J) ] .
For D(t) from (3), the polynomial tests below establish
Ψ(t) = D(t) + 24 325k F (t) − 116 106 > 0 (0 ≤ t ≤ 1). (10)
Integration gives C − S ≥ 116/106 + min Ψ with a strictly positive margin independent of the tree.
This proves Theorem 4 including the stated limits. □
The inner products
For stable strictly proper fractions a(z)/b1(z) and c(z)/e(z) with monic denominators of degrees
m, n, solve
a(z)c(−z) = U (z)e(−z) + V (−z)b1(z), deg U < m, deg V < n.
The two denominators are coprime by stability in opposite half-planes. Divide by their product and
integrate up the imaginary axis. Closing to the left shows that the inner product is the coefficient
of zm−1 in U , the sum of the residues of U/b1.
For a second calculation, use companion realizations Ci(zI −Hi)−1bi. Each Hi has unit superdiagonal
and negated ascending denominator coefficients in the last row. The vector bi is the last unit vector
and Ci holds ascending numerator coefficients padded with zeros. Solve
HiX + XH ⊤ j = −bib⊤ j , ⟨gi, gj ⟩2 = CiXC ⊤ j .
This follows by integrating eHiubib⊤ j eH ⊤ j u over u ≥ 0 and using Plancherel. Appendices B and D
check that the resulting rational functions agree identically.
A finite sign test
After cancellation the numerator and denominator of Ψ have degrees 16 and 14. Normalize the
denominator to be positive at zero. For a polynomial Q of degree m on [j/h, (j + 1)/h], test the
coefficients of
[h(1 + X)]mQ
( j + (j + 1)X
h(1 + X)
)
.
Strict positivity of all coefficients proves positivity on the closed interval. Bisecting from [0, 1]
requires 17 final intervals for the numerator and 5 for the denominator. A common subdivision for
both polynomials has the following endpoints in units of 1/1024,
0, 1, 2, 4, 8, 16, 20, 24, 32, 64, 128, 192, 208, 224, 256, 384, 512, 1024.
Appendix D performs the bisection with integer arithmetic.
Anonymous · Spectral variance LAMINATES / 10

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
9 A geometric test for connected cells
A cubic cell can have connected paths in every direction and still have too little conducting area
along those paths. We give a screen that uses average areas of slices and allows arbitrarily many
connections. The proof uses only the spectral representation for a periodic material.
A trial potential
Take an equal-volume cell of period one. For each coordinate axis suppose there is a measurable set
of transverse slices of total width w with average χ area at most a < 1/2. The sets can differ by
axis. Put p∗ = (1/2 − wa)/(1 − w) and suppose p∗ ≤ 1. For λ > 0 let
H =
( w
1 + a/λ + 1 − w 1 + p∗/λ )−1 , M∗ = 2(H − 1).
At contrast 1 + 1/λ, impose a unit mean field along the axis. Use the trial field H/(1 + a/λ) along
that axis on the selected slices, and H/(1 + p∗/λ) elsewhere. It is a constant plus a periodic gradient.
Its energy is at most H. Indeed at the stated occupancy it is H, and decreasing occupancy shifts
the better conductor to the smaller trial field. Thus with µ = ω/3,
∫ dµ(t)
t + λ = 2(s(1 + 1/λ) − 1) ≤ M∗.
Turning this into a bound on the two readings
Write u = 1/5, m =
∫
t dµ = 1/6, G = 576/25, Q(t) = 1 + Gt(1 − t), K = 82944/8125. Then (3)
gives C − S = K
∫
t(t − u)2/Q(t) dµ. Use a real quadratic R with
t(t − u)2(t + λ) − R(t)2 = Q(t) [ (A + Bt)(t + λ) + D0 ] , D0 ≤ 0.
Dividing by Q(t)(t + λ), dropping the nonnegative square and integrating yields
C − S ≥ K(A + Bm + D0M∗).
For the example below choose y = .039036, d = 2(1 − 25y)/(1 + 25y2) and λ = [1 − (1 − d)2]/24. At
the two roots l = −1/24, r = 25/24 of Q interpolate l(l − u)(1 − d) and r(r − u)(1 + yd) by bt + c.
Set
R(t) = bt + c − b(1 − λM∗) + cM∗
Q(−λ)M∗ + G(1 + λ − m) Q(t).
Appendix E gives A, B, D0 and verifies the polynomial identity exactly.
Example. If w = 0.15 and a = 0.004987, the gap exceeds 116.0226 millionths. Even a connected
geometry of this type cannot reach the threshold in Theorem 4. The area condition counts all
material of the variable phase on the selected slices.
Anonymous · Spectral variance LAMINATES / 11

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
10 Comparison and interpretation
The response-function limit
To specify the limits in Theorem 1, consider laminates with fractions fi → f ∈ (0, 1) and νi con-
verging weakly on [0, 1]. All moments in the theorem converge. Conversely if si converge pointwise
at every positive contrast and the fractions converge to such an f , compactness gives subsequential
weak limits. Equation (2) determines all their moments by expansion near one. Polynomial density
gives uniqueness of the limiting probability, hence convergence of the entire sequence.
Theorem 4 also extends to limits of the pair of readings for fractions tending to one half. In F ,
replace −p by −2pg, t/2 by gt, b by g − 3p and 3/2 by 3g. The margin Lb > 717/500 persists nearby,
and the two score kernels converge uniformly. The strict positive minimum in (10) therefore survives
in the limit. For full response convergence, equation (2) gives si(1 + h) = 1 + fih + O(h2) uniformly
for |h| < 1/2. If the limit has a fixed nonpure fraction, taking the limit at fixed h and then h → 0
forces the fractions to converge to it. Two unrestricted readings do not warrant an assumption of
equal fractions.
Comparison with prior variance estimates
Bogdan’s common remainder estimate [2, S2.7] already implies a lower bound of order δ3/2. Choose
the pencil parameter there to be g/3, so its trace parameter vanishes. In his notation the squared
matrix norm has conditional mean gδ and the squared remainder control H has conditional mean
g(V + δ2)/4. His two eigenvalue bounds just before conditional averaging, followed by Jensen, give
gδ ≤ 98
[
g(V + δ2)/16 ]2/3 .
Rearranging gives a coefficient 16/983/2 ≃ 0.0165 in (8a). The coefficient 1/5 in (8a) is about 12.1
times the one obtained by this calculation. The family in Section 6 supplies the matching power.
This is a comparison of estimates, with no claim of a best known constant or a corresponding increase
in physical conductivity.
Relation to the earlier test
The preprint [2, Section 4] reports a half-volume laminate with 0.26548649548 < S < 0.26548649549.
We use this reported interval only as a comparison. Theorem 4 lowers the earlier upper bound by
0.0001126. It removes approximately 27% of the interval between that bound and the reported trial.
It leaves about 0.0003052 between the trial and our new upper bound.
Anonymous · Spectral variance LAMINATES / 12

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
11 Open questions and reproducibility
Two open questions
For V + δ2 the best universal coefficient multiplying √g δ3/2 is between 1/5 and 1/ √ 6. Does the
construction in Section 6 attain the best constant? It would also be useful to determine the least
variance for a prescribed fraction and mean away from the endpoint.
Can an equal-volume cubic cell attain S ≥ 863823/3250000? Such a cell would separate these two
readings from the corresponding set of equal-volume laminates. Theorem 4 alone gives no evidence
that such a cell is realizable. A stronger universal bound could also rule out this particular test as
a separator.
Reproducing the finite calculations
The five listings following this page form one Python program, tested with Python 3.12 and SymPy
1.14.0. Concatenate the blocks in order, preserving indentation, and run with assertions enabled. No
input files or network access are needed. The program checks the two norm calculations as rational
identities. It also verifies stability, polynomial positivity, the power-law example and the geometric
slice test. It does not formally verify the contour proof or the implications of homogenization.
Authorship and methods
This anonymous work was carried out with extensive use of OpenAI’s ChatGPT and Codex. The
human participant selected the research direction and requested its development. AI systems de-
veloped the mathematical arguments, wrote and ran the code, checked calculations, searched the
literature and drafted the manuscript. Repeated AI checks do not constitute independent peer re-
view. The figure plots the formulas of Theorem 1. The appendix was prepared for this paper. No
experimental data or third-party figures were used.
References
[1] G. W. Milton, Some open problems in the theory of composites, Problems 4 and 6. Preprint (2020), Phil.
Trans. R. Soc. A 379, 20200115 (2021).
[2] P. Bogdan, On fourteen problems in the theory of composites, arXiv:2611.29402v1, 22 November 2026, Sec.
4 and Supplement S2.7. Source of the test, earlier bound, determinant approach and reported trial.
[3] P. Bogdan, A periodic composite whose conductivity function no laminate approaches , December 2026,
Theorems 1–3. Repository, commit d86b313, consulted 18 December 2026. The reported negative answer to
[1, Problem 4] uses a dilute phase and does not give numerical separation for our fixed test.
[4] G. W. Milton, The Theory of Composites, Cambridge University Press (2002). See Chs. 9, 18 and Fig.
22.1 for laminates, spectral measures and isotropization.
Anonymous · Spectral variance LAMINATES / 13

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
Appendix A Rational inner products
This block defines the common functions, tests the cubic in Lemma 3 and checks stability when
called. In slit, the last two polynomial substitutions split w2 ≥ 0 at 1/2.
# BEGIN A
import sympy as s
if not __debug__:
    raise RuntimeError("Use an interpreter with assertions enabled")
Q = s.Rational
z, t, x, r = s.symbols("z t x r", real=True)
def eq(a, b):
    assert s.cancel(a - b) == 0
def hurwitz(D):
    c = s.Poly(D, z).all_coeffs()
    n = len(c) - 1
    assert c[0] == 1
    def entry(i, j):
        k = 2*j - i + 1
        return c[k] if 0 <= k <= n else 0
    H = s.Matrix(n, n, entry)
    assert all(H[:j, :j].det() > 0 for j in range(1, n+1))
def slit(A, B, parity):
    hurwitz(A)
    hurwitz(B)
    C = s.expand(A * B.subs(z, -z))
    m = int(s.degree(C, z)) // 2
    p = sum(C.coeff(z, 2*i+parity)*(-t)**i for i in range(m+1))
    P = s.Poly(p, t)
    assert P.eval(0) > 0 and P.count_roots(0, s.oo) == 0
    lo = sum(u*t**i*(2+2*t)**(m-i)
             for i,u in enumerate(P.all_coeffs()[::-1]))
    for f in [lo, p.subs(t, t+Q(1,2))]:
        assert min(s.Poly(f,t).all_coeffs()) > 0
def inner(a, b, c, e):
    m, n = int(s.degree(b, z)), int(s.degree(e, z))
    cc = s.expand(a * c.subs(z, -z))
    ee = s.expand(e.subs(z, -z))
    def entry(i, j):
        D, k = (ee, i-j) if j < m else (b, i-j+m)
        return D.coeff(z, k) if k >= 0 else 0
    L = s.Matrix(m+n, m+n, entry)
    det = L.det(method="domain-ge")
    L[:, m-1] = s.Matrix([cc.coeff(z, i) for i in range(m+n)])
    return s.cancel(L.det(method="domain-ge") / det)
theta = Q(717, 500)
crit = s.Poly(theta*(2*t**3-Q(1,9))-6*(t-Q(1,3))**2, t)
assert crit.discriminant() < 0 and crit.eval(Q(1,2)) > 0
# END A
Anonymous · Spectral variance LAMINATES / 14

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
Appendix B Gramian check and centered moment
In this block t denotes u in Section 5b. The interior rows of the Sylvester equation force alternating
signs on each antidiagonal of the unknown matrix.
# BEGIN B
def gram(a, b, c, e):
    def realize(U, D):
        m = int(s.degree(D, z))
        row = s.Matrix(1, m, lambda i, j: U.coeff(z, j))
        def entry(i, j):
            if i == m-1:
                return -D.coeff(z, j)
            return int(i+1 == j)
        return row, s.Matrix(m, m, entry), s.eye(m)[:, -1]
    C, A, v = realize(a, b)
    D, B, w = realize(c, e)
    m, n = A.rows, B.rows
    h = s.symbols("h:"+str(m+n-1))
    X = s.Matrix(m, n, lambda i, j: (-1)**i*h[i+j])
    Z = A*X + X*B.T + v*w.T
    assert Z[:-1, :-1] == s.zeros(m-1, n-1)
    M, rhs = s.linear_eq_to_matrix(list(Z[-1,:])+list(Z[:-1,-1]), h)
    sol = M.inv(method="DM") * rhs
    return s.cancel((C*X*D.T)[0].xreplace(dict(zip(h, sol))))
def both(a, b, c, e):
    U = inner(a, b, c, e)
    eq(U, gram(a, b, c, e))
    return U
A = z**4 + Q("2.6")*z**3 + 4*z**2 + Q("2.6")*z + Q(".3")
B = z**3 + Q("3.6")*z**2 + Q("6.2")*z + Q("4.8")
slit(A, B, 1)
T = s.expand(A+t*B)
N = s.expand((t-r)*B + A - (z-1)*B)
F = s.cancel(2*t*both(N, T, N, T))
F0 = s.cancel(F.subs(t, r))
slope = s.cancel(F.diff(t).subs(t, r))
K = s.cancel((F-F0-(t-r)*slope)/(t-r)**2)
assert s.limit(K, t, s.oo) == 1
alpha = Q(71, 200)
rho = (Q(1,3)+x*x)/(alpha*x)
lhs = x*(2*(alpha-x)/theta + 2*(alpha-x)**3)
gap = s.cancel(lhs-(alpha**2*F0+x*(Q(1,5)-x)*K).subs(r, rho))
# END B
Anonymous · Spectral variance LAMINATES / 15

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
Appendix C Positivity and transfer parameters
The first loop verifies Section 5b by checking two polynomials for every coefficient. From the new
definition of A onward, t denotes the spectral coordinate in Section 7.
# BEGIN C
num, den = gap.as_numer_denom()
if den.subs({x:Q(1,10), t:1}) < 0:
    num, den = -num, -den
for poly in [num, den]:
    while poly.subs(x, 0) == 0:
        poly = s.cancel(poly/x)
    v = s.Poly(poly, x).all_coeffs()[::-1]
    m = len(v)-1
    P = sum(c*x**i*(5+5*x)**(m-i) for i, c in enumerate(v))
    cut = Q(47, 100)
    for c in s.Poly(P, x).all_coeffs():
        coeff = s.Poly(c, t).all_coeffs()[::-1]
        assert len(coeff) == 5
        lo = sum(u*(cut*t)**i*(1+t)**(4-i)
                 for i, u in enumerate(coeff))
        hi = c.subs(t, cut+t)
        for part in [lo, hi]:
            v = s.Poly(part, t).all_coeffs()
            assert len(v) == 5 and min(v) > 0
print("Centered moment passed")
def polynomial(text):
    return sum(Q(c)*z**i for i, c in enumerate(text.split()))
A = polynomial(".000581 .029315 .367436 .99596 1.619438 1.431348 1")
B = polynomial(".015543 .549362 1.717361 3.037562 3.368192 2.431348 1")
R = polynomial("-.002035 -.212059 -.448697 -.438454 -.394352 -.082279")
q, d, k, L = map(Q, [".182126", ".058545", "2.626", "11.095"])
p = q-d
b = Q(1,2)-3*p
assert L*b > theta
slit(A, B, 0)
P = s.expand((z+p/d)*B + R)
hurwitz(P)
u = t/d
a2 = s.expand(z*(A-B)+(u-p/d)*B-R)
b2 = s.expand(z*A+u*B)
eq(d*P*z*A/(B*b2)-d*z-p+t, d*(R/B+u*a2/b2))
# END C
Anonymous · Spectral variance LAMINATES / 16

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
Appendix D Fixed-contrast certificate
The dyadic subdivision checks strict positivity including all endpoints. The program prints the
rational bound only after both subdivision counts agree.
# BEGIN D
E = both(R, B, R, B)
J = both(R, B, a2, b2)
M = s.cancel(u*both(a2, b2, a2, b2))
for v in [E, J, M]:
    assert v.as_numer_denom()[1].subs(t, 0) != 0
F = (3*p**2-p+t/2-b**2/3+L*b**3/9
     -L*(9*d**3*E+Q(3,2)*d**2*(M+2*J)))
def reading(h):
    return 1+h/2-h*h/(12*(1+h*t))
S = (Q(841,25)*reading(Q(24))+10201*reading(-Q(24,25)))/16900
C = Q(4321,16250)
D = Q(24,325)*(t-Q(1,5))**2/((t+Q(1,24))*(Q(25,24)-t))
eq(C-S, D)
eps = Q(116,10**6)
num, den = s.cancel(D+Q(24,325)*F/k-eps).as_numer_denom()
if den.subs(t, 0) < 0:
    num, den = -num, -den
from math import comb
def intervals(poly):
    c = s.Poly(poly, t, domain="ZZ").all_coeffs()[::-1]
    n = len(c)-1
    def visit(j, h):
        assert h <= 2**20
        val = [0]*(n+1)
        for i, a in enumerate(c):
            for l in range(i+1):
                b = a*h**(n-i)*comb(i,l)*j**(i-l)*(j+1)**l
                for v in range(n-i+1):
                    val[l+v] += b*comb(n-i,v)
        if min(val) > 0:
            return 1
        return visit(2*j, 2*h)+visit(2*j+1, 2*h)
    return visit(0, 1)
assert (intervals(num), intervals(den)) == (17, 5)
assert C-eps == Q(863823,3250000)
print("Two-reading bound passed", C-eps)
# END D
Anonymous · Spectral variance LAMINATES / 17

COMPOSITE MATERIALS / TRANSPORT PREPRINT / 18 DEC 2026
Appendix E Moment and slice identities
The last block checks the explicit choice in Section 5a, the moment expansion in Section 6 and the
numerical example in Section 9.
# BEGIN E
c = Q(3,10)-2*x/5
h = 1-10*x/3
u = 2*h/5
v = c+x
m = u+v
Q0 = Q(1,3)+x*x+x*u
J = (25*c/18+2*c**3-2*h*m/5)*Q0-m*v**2
poly = 28125000*(1+z)**5*J.subs(x, 3*z/(10+10*z))
assert s.Poly(s.cancel(poly),z).all_coeffs() == [
    5037, 466951, 1369255, 1321050, 432250, 15625]
g, a, h = s.symbols("g a h")
f = 1-g
v = 1-3*a
T = 1+v*h/(1+3*a*h/2)
N = 1+v*h
core = (2*T+N)/3
response = 1+f/(v/(core-1)+g/3-a)
eq(f/(response-1), 1/h+g/3-a*a*h/(2+a*h))
poly = s.series(response,h,0,5).removeO().expand()
q = 3*poly.coeff(h,3)/(f*g)
V = -3*poly.coeff(h,4)/(f*g)-q*q
eq(q, g/3+3*a*a/(2*g))
eq(V, 3*a**3/(4*g)-9*a**4/(4*g*g))
w, a, y = Q(".15"), Q(".004987"), Q(".039036")
d = 2*(1-25*y)/(1+25*y*y)
U, V = 1-d, 1+y*d
L = (1-U**2)/24
p = (Q(1,2)-w*a)/(1-w)
M = 2*(1/(w/(1+a/L)+(1-w)/(1+p/L))-1)
G, u, m = Q(576,25), Q(1,5), Q(1,6)
l, r = -Q(1,24), Q(25,24)
b = (r*(r-u)*V-l*(l-u)*U)/(r-l)
c = l*(l-u)*U-b*l
P = 1+G*t*(1-t)
k = -(b*(1-L*M)+c*M)/(P.subs(t,-L)*M+G*(1+L-m))
R = b*t+c+k*P
D = -R.subs(t,-L)**2/P.subs(t,-L)
A, B = (-R.subs(t,0)**2-D)/L, ((G*k)**2-1)/G
eq(t*(t-u)**2*(t+L)-R**2, P*((A+B*t)*(t+L)+D))
assert 0 < L < Q(1,24) and D <= 0 and 0 < p < 1
assert Q(82944,8125)*(A+B*m+D*M) > Q("0.0001160226")
print("Polynomial, family and slice tests passed")
# END E
Anonymous · Spectral variance LAMINATES / 18

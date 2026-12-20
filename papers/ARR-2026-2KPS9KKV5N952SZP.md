# How many measurements certify the real roots of a Kac polynomial?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2KPS9KKV5N952SZP/](https://airr.science/papers/ARR-2026-2KPS9KKV5N952SZP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2KPS9KKV5N952SZP/ARR-2026-2KPS9KKV5N952SZP-v1.pdf](https://airr.science/papers/ARR-2026-2KPS9KKV5N952SZP/ARR-2026-2KPS9KKV5N952SZP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2KPS9KKV5N952SZP` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave114v2
- **AIRR-RATING-1.4 Screening:** 7.39/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262kps9kkv5n952szp.v1](https://n2t.net/ark:/77985/a1arr20262kps9kkv5n952szp.v1)

## How to Cite

> Lluis Eriksson (2026). How many measurements certify the real roots of a Kac polynomial?. AIRR.SCIENCE, ARR-2026-2KPS9KKV5N952SZP (v1). https://airr.science/papers/ARR-2026-2KPS9KKV5N952SZP/

```bibtex
@article{arr_2026_2kps9kkv5n952szp,
  author  = {Lluis Eriksson},
  title   = {{How many measurements certify the real roots of a Kac polynomial?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2KPS9KKV5N952SZP (v1)},
  url     = {https://airr.science/papers/ARR-2026-2KPS9KKV5N952SZP/},
}
```

## Abstract

A list of rounded evaluations can certify the exact number of real roots for every coefficient vector consistent with the data and a norm bound. For independent standard Gaussian coefficients the certificate succeeds with probability tending to one. The optimal number of real linear measurements is (4/ ^2) ^2 n+O(n n). This holds even for an adaptive observer given the exact coefficient norm and asked only for a coarse upper bound. The Euclidean distance D to a change in the real root count equals the coefficient norm divided by a real condition number for zero counting. We prove that D n has an exponential limit law, whereas the condition number literature provides tail bounds. The same measurements certify balls of perturbations with the optimal limiting probability. The radius law persists for independent copies with mean zero, variance one, a finite moment above order two and no atom at zero.

## Full Text

AIRR.SCIENCE · ARR-2026-2KPS9KKV5N952SZP v1 [Mathematics] 18 Dec 2026

How many measurements certify the real roots
of a Kac polynomial?
Lluis Eriksson
Abstract
A list of rounded evaluations can certify the exact number of real roots for every coefficient
vector consistent with the data and a norm bound. For independent standard Gaussian
coefficients the certificate succeeds with probability tending to one. The optimal number of
real linear measurements is (4/π 2 ) log2 n + O(log n log log n). This holds even for an adaptive
observer given the exact coefficient norm and asked only for a coarse upper bound. The
Euclidean distance D to a change in the real root count equals the coefficient norm divided
by a real condition number for zero counting. We prove that D log n has an exponential limit
law, whereas the condition number literature provides tail bounds. The same measurements
certify balls of perturbations with the optimal limiting probability. The radius law persists for
independent copies with mean zero, variance one, a finite moment above order two and no
atom at zero.

1

A deterministic question

Write pa (x) = nk=0 ak xk , a ∈ Rn+1 , and let N (a) count distinct finite real roots of a nonzero
polynomial. Put L = log n with natural logarithms. A Gaussian input g has independent standard
normal coordinates. In the problem list of the 2019 AIM workshop on zeros of random polynomials,
Problem 1.1, attributed there to Igor Wigman [1], asks for efficiently checkable sufficient conditions
on a, holding with probability at least 1 − ε for g, that guarantee (1 + O(ε))2L/π real roots.
One could compute the root count and test it. We ask how little information can force the
conclusion. A measurement of a means one real scalar product with a specified row. The count
must hold for all inputs giving the same rounded answers and satisfying the same bound. We
permit a check ∥a∥2 ≤ R and require a correct answer throughout the resulting set of possible
inputs. We call such an answer a certificate. An observer may decline to certify.
P

Theorem 1. There are explicit rational rows, fixed before seeing a, with
4 2
L + O(L log L)
π2
√
measurements in total. Given the norm check with R = 2⌈ n⌉, a deterministic test using O(log L)
bits per measurement certifies the degree, simplicity of every real root and the exact count. It
succeeds on g with probability 1 − o(1). The decision from the rounded data takes poly(log n) bit
operations.
m+ (n) =

For fixed 0 < ε < 1, retain a success only if its count belongs to [(1 − ε)2L/π, (1 + ε)2L/π].
This is an explicit criterion for the AIM problem. By the mean asymptotic and the concentration
inequalities of Can and Nguyen [3], the Gaussian count lies in this window with probability 1 − o(1).
Together with Theorem 1, the filtered criterion holds for g with probability 1 − o(1) as n → ∞,
which is stronger than the requested 1 − ε. Rational inward rounding with relative slack ε/2
suffices for the window test.
Why the constant is sharp. After a change of variable there are two intervals of length about
2L. A grid of spacing h attenuates the unmeasured part by about exp(−π 2 /(2h)). To compensate
√
for a norm of order n one needs h near π 2 /L. The converse finds this same scale in the smallest
singular value of a matrix of evaluations.

1


Lluis Eriksson

2

Certifying real roots

Sharpness and stability

An observer may query arbitrary real linear forms, choosing each row measurably from preceding
answers and the exact Euclidean norm. Independent randomness is allowed, with soundness for
each fixed seed. Rows and answers can have unlimited precision. Success requires a logically
valid certificate on the whole fiber of identical answers, including the norm. Prediction with a
probability of error is a different task.
Theorem 2. For an absolute C and every such observer, with probability 1 − o(1) on g, the fiber
after m ≤ L2 queries contains a vector with at least
4 2
L − CL log L − m
π2

(1)

distinct real roots. The probability bound is uniform over observers. In particular, certifying even
N (a) ≤ 10L with probability bounded away from zero needs at least (4/π 2 )L2 − O(L log L) queries.
Without norm information a fiber has an affine space of dimension at least n+1−m. Evaluation
functionals on any interval span the dual of its direction space, since a polynomial vanishing there
is zero. At k ≥ 1 distinct points of the fiber direction one can therefore prescribe alternating signs,
giving k − 1 roots. This explains the value of just one extra bit confirming the norm cap.
Let D(a) be the Euclidean distance to the union of the leading coefficient hyperplane and the
set of polynomials with a multiple real root, including the zero polynomial. For a regular input,
meaning one of degree n without a multiple real root, let D∗ (a) be the infimum of distances to
degree n polynomials with a different count and no multiple real root. Put D∗ = 0 on exceptional
inputs.
Theorem 3. For every fixed s ≥ 0, both LD(g) and LD∗ (g) have limiting survival probability
8
λ= √ .
π 2π

exp(−λs),

(2)

With a radius parameter ρn ≥ 0 satisfying Lρn → s, the test of Theorem 1 certifies the same exact
count throughout every compatible closed coefficient ball of radius ρn with this limiting probability.
The norm check applies to each possible center. The ball itself can extend beyond the cap.
Rational radii with polynomial bit length in L suffice for the algorithmic assertion. Even full
information cannot improve this limiting probability, since a ball reaching a different count cannot
be certified.

3

Relation to prior work

Condition numbers for real zero counting. In the sense of the condition number theorem,
∥a∥2 /D(a) is a real condition number for counting real zeros. It is taken with respect to the
Euclidean coefficient norm in the monomial basis, and the ill posed set consists of polynomials
with a multiple real zero or a degree drop. Cucker, Krick, Malajovich and Wschebor [5, 6, 7]
introduced the corresponding condition number for real zero counting of homogeneous systems
with the Weyl norm. They proved a condition number theorem in that setting [6], gave a grid
based counting algorithm whose cost and precision are controlled by it [5], and gave probabilistic
tail bounds for Kostlan random systems [7]. Ergür, Paouris and Rojas [11] extended the tail
bounds to independent non Gaussian coefficients with sub Gaussian and small ball hypotheses,
still for the Weyl norm. Their Corollary 1.5 bounds P(κ̃ ≥ tM ) by 3t−1/2 in a range of t, and they
state that the precise asymptotics of the tail remain unknown. Cucker, Ergür and Tonelli-Cueto
[8] analysed the Plantinga-Vegter subdivision algorithm by condition numbers. Tonelli-Cueto and
Tsigaridas [22] introduced condition numbers for the cube with the ℓ1 coefficient norm. That norm
2


Lluis Eriksson

Certifying real roots

suits monomial models with independent coefficients, including Gaussian ones. Their probabilistic
bounds are tail and moment bounds polynomial in the degree, which they use for the expected
cost of Descartes, Plantinga and Vegter, and Jindal and Sagraloff solvers.
We found no statement of a limit law for any of these condition numbers under the Kac
model. The available bounds that apply to Kac polynomials, such as those of [22] for independent
Gaussian coefficients in the monomial basis, have the form P(κ ≥ t) ≤ poly(n) t−c for model
dependent norms. They give log κ = O(log n) in expectation and in probability, but neither the
√
scale n log n nor a limit law. Theorem 3 identifies the scale and the limit law: κ(g) = ∥g∥2 /D(g)
√
satisfies P(κ(g) > t nL) → 1 − e−λ/t for every t > 0. The certificate of Theorem 1 is a condition
based exclusion test on a grid, in the tradition of [5, 8, 22]. We do not claim novelty for this
design principle, nor for efficient full input isolation. Moroz [15, 16] uses hyperbolic approximation
and conditioning for fast root finding. Our new contributions are the measurement model with
soundness on a whole fiber, its sharp cost with an adaptive converse, and the limit law.
Double roots. Peled, Sen and Zeitouni [18] computed the asymptotic probability that a random
Littlewood polynomial has a double root. Feldheim and Sen [12] extended this to more general
integer valued laws. Michelen and Yakir [14] proved a limit law for complex root separation of
Kac polynomials with sub Gaussian coefficients. On the way they proved that a random Taylor
series with independent identically distributed coefficients almost surely has no double zero in
the disk away from the origin. That result is used in Lemma 12. Do, Nguyen and Vu [9] treat
real root repulsion. Our observable differs: D is a distance in coefficient space and is small also
when two nearby zeros have just become nonreal. For atomic laws such as Rademacher signs,
Theorem 4 shows that P(D = 0) → 0 is complemented by a universal exponential law at scale
1/L, consistent with [18, 12].
Sampling and interpolation. Our nodes zj = tanh(jh/2) lie on a diameter of the disk and are
separated in the pseudo hyperbolic metric, with ρ(zi , zj ) = | tanh((i − j)h/2)|. Such a sequence
is a Carleson interpolating sequence for the Hardy space H 2 [4, 21], and the products P, Q in
Lemma 2 are its Carleson constants. Lemmas 2 and 5 are quantitative versions of the Riesz
sequence property of the normalized Szegő kernels at these nodes. Density theorems of Landau [13]
and Seip [19, 20] characterize sampling and interpolation by critical densities in Paley and Wiener,
Bergman and Fock spaces. On the diameter the Szegő kernel becomes the stationary kernel
sech((t − b)/2), whose spectral density 2π sech(πξ) never vanishes but decays exponentially. Hence
there is no critical density. Every uniform density gives a Riesz sequence, but the lower Riesz
bound decays like exp(−π 2 /h). The sharp constant 4/π 2 comes from balancing this exponential
√
loss against the norm n, not from a Landau type threshold.

3


Lluis Eriksson

4

Certifying real roots

Two real charts

√
For n ≥ 2 set H = ⌈ n⌉, r = (H 2 − 1)/(H 2 + 1) and T = 2 log H. Work once with pa and once
with pa∗ , where a∗k = an−k . In either chart put
X = et/2 ,

z = tanh(t/2) =

X2 − 1
,
X2 + 1

u = 1 − z2,

F (t) =

√

u pa (z/r).

As t runs from −T to T , z/r runs from −1 to 1. Require nonvanishing at −T, 0, T on both charts.
Reversal then accounts exactly for the exterior roots, with no ambiguity at the seams. Write
√
√
∂ = 2 d/dt = X d/dX and J f = (f, ∂f ). Note ∂z = u and ∂ u = −z u.
√ k
In the Hilbert space of square summable real sequences let v(t)k = u z for k ≥ 0. Geometric
summation gives
⟨v(t), v(b)⟩ = sech((t − b)/2).
(3)
In particular v, w = ∂v are orthonormal at each t. Differentiating (3), the derivative of order i in
t has squared norm |E2i |/4i with Euler numbers E2i . These are 1, 1/4, 5/16, 61/64 for i ≤ 3. The
series can be differentiated termwise in sequence norm since |z| < 1. The row pair for J F truncates
these two vectors at n and multiplies coordinate k by r−k . We have r−n ≤ exp(2n/(H 2 − 1)) < 16.
Consequently, for every real t and i ≤ 3, the row of di F/dti has Euclidean norm at most 16.
Lemma 1. Write y = z 2 , N = n + 1, and G for the Gram matrix of this row pair. Throughout
the chart,
(
)
255(1 + 3y)
2
2
c0 I ⪯ G ⪯ B(t) I,
B(t) = min 256, 1 +
(4)
nu
for an absolute c0 > 0. Uniformly as nu → ∞, G = I + o(1).
Proof. Before dilation the omitted tail has Gram matrix
(

yn

y
zN u
zN u y + (N u)2

)

by applying ∂ to the factor z N multiplying a new copy of v. Thus the retained undilated Gram
matrix G0 has determinant Φn (x) = (1 − y N )2 − x2 y n with x = N u and y = 1 − x/N . Since
G0 ⪯ I, the larger eigenvalue is at most one and λmin (G0 ) ≥ det G0 = Φn (x). On the chart
√
x ≥ N (1 − r2 ) = 4N H 2 /(H 2 + 1)2 ≥ 1, because H ≤ n + 1, and x ≤ N .
We show inf n≥2 inf 1≤x≤N Φn (x) > 0. For x ≥ 8, since n/N ≥ 2/3, we have y n ≤ e−2x/3 and
N
y ≤ e−8 . The function x2 e−2x/3 decreases for x ≥ 3, so x2 y n ≤ 64e−16/3 < 1/3 and Φn > 1/2.
For 1 ≤ x ≤ 8, the inequality 0 ≤ e−x − (1 − x/N )N ≤ x2 e−x /N and y ≥ 1/2 for N ≥ 16 show that
Φn → φ(x) = (1 − e−x )2 − x2 e−x = e−x (4 sinh2 (x/2) − x2 ) uniformly on [1, 8]. Here φ is continuous
and positive since sinh(x/2) > x/2, so Φn ≥ 12 min[1,8] φ for n ≥ n0 . For each of the finitely many
n < n0 , Φn is continuous on the compact set [1, min(8, N )] and positive there. Indeed the first
√ √
√
√
two coordinates of the two rows form a minor u · u(u − z 2 ) + uz · uz = u2 > 0. This gives
an absolute c0 > 0. Dilation only increases the quadratic form, since r−2k ≥ 1.
P
For the upper bound, r−2k ≤ 1 + 255k/n by convexity. Summing k≥0 k(vk2 + wk2 ) = (1 + 3y)/u
√
gives the other bound, using wk = u(kuz k−1 − z k+1 ) with the first term zero at k = 0. For
N u → ∞ the tail tends to zero and r−2k − 1 = O(k/n) contributes O(1/(nu)).

4


Lluis Eriksson

5

Certifying real roots

A finite interpolation bound

Choose rational q > 1, let h = 2 log q, and take integers J ≥ K ≥ 2 with q J−K ≥ H. Query F (jh)
for |j| ≤ J in each chart, that is ν = 2J + 1 samples per chart. These rows are rational since
X = q j . The padding can put evaluation points outside the chart, but |z| < 1 still holds. Let F̂j
be the reported values, |F̂j − F (jh)| ≤ δ. Set
bi (t) = tanh((t − ih)/2),

ki (t) = sech((t − ih)/2),

W (t) =

Y

bi (t),

Wj (t) =

|i|≤J

Y

bi (t)

i̸=j

where all indices range over the grid. Our interpolant and error constants are
I(t) =

X

F̂j kj (t)

j

Wj (t)
,
Wj (jh)

τi = tanh(ih/2),

(5)

τ = τ1 ,

P =

K
Y
i=1

(

E = (ν + 1)P

16R
νδ
,
+ 2
τ
τ Q
)

τi2 ,

Q=

ν
Y

τi2 ,

i=1

4ν 3 P
M = 3 max |F̂j |.
τ Q j

(6)

Lemma 2. For ∥a∥2 ≤ R and |t| ≤ T we have ∥J (F − I)∥2 ≤ E and |∂I| + |∂ 2 I| ≤ M .
Proof. Identify sequences with their power series in the unit disk, with norm given by the square
sum of coefficients. The exact data interpolant is orthogonal projection of pa (z/r) onto the span of
√
the evaluation kernels at zi = tanh(ih/2), followed by multiplication by u. Indeed, each cardinal
√
Q
term divided by u has denominator i (1 − zzi ) and numerator of degree at most ν − 1, since
bi = (z − zi )/(1 − zzi ). This space has dimension ν and the ν kernels in it are independent by the
Vandermonde determinant. Interpolation gives orthogonality of the residual.
The residual before normalization factors as W times a series of norm at most 16R. To see this,
divide out the finite Blaschke product. The zeros cancel and all functions here extend analytically
across the unit circle, on which the factors have modulus one. Parseval gives the norm assertion.
After normalization the residual is W f with ∥J f ∥2 ≤ 16R by orthonormality.
At every point of the chart one can take K consecutive grid points on either side at distances
at most ih for 1 ≤ i ≤ K, assigning an exact hit to just one side. After at most three factors are
omitted, the remaining product is bounded in absolute value by P/τ 3 , and by P/τ e if only e ≤ 3
factors are omitted. This follows by deleting the smallest of the upper bounds first.
Now |Wj (jh)| ≥ Q. Each factor bi , ki has absolute value and first ∂ derivative at most one, and
second derivative at most two. The product rule on W f gives the first term of E. Each cardinal
pair has norm at most (ν + 1)P/(τ 2 Q) by the same rule, giving the second term. For derivatives
of orders one and two combined there are at most ν + ν(ν − 1) + 2ν units of contribution per
summand, each bounded by P/(τ 3 Q) before multiplying by |F̂j |. This proves the claimed M .

5


Lluis Eriksson

6

Certifying real roots

The decision from rounded samples

Choose a rational mesh on 1/H ≤ X ≤ H including 1 and both endpoints. For a cell [X0 , X1 ] let
∆ = (X1 − X0 )/X0 and let Bcell be the larger endpoint value of B. Indeed B is increasing in |z|.
In formulas evaluating a function at X means using t = 2 log X.
Certificate for radius ρ ≥ 0
1. Check the norm cap and the measurement tolerances. On each chart require |I| >
E + 16ρ at X = 1/H, 1, H.
2. For every cell require
∥J I(X0 )∥2 > E + M ∆ + ρBcell .

(7)

3. Add the counts from both charts. Each strict sign change between consecutive values
contributes one. Each interior mesh point with value zero contributes one.
√
√
Every quantity is rational or the square root of a nonnegative rational. Testing α1 > α2 +ρ α3
for nonnegative rationals amounts to ω0 = α1 − α22 − ρ2 α3 > 0 and ω02 > 4α22 ρ2 α3 . To test an
answer against the AIM window one only needs rational bounds on π and L.
Lemma 3. The certificate is sound for every input and every admissible report.
Proof. The cell has length at most ∆ in log X. If I had two zeros there, Rolle’s theorem would
also give a zero of ∂I. The two separate derivative bounds from the product rule in Lemma 2
have sum at most M , so ∥J I(X0 )∥2 ≤ M ∆, impossible. The same argument excludes a multiple
zero. Thus step 3 counts its roots. Throughout the cell, ∥J I∥2 > E + ρBcell . By Lemmas 1 and 2,
linear interpolation from I to any allowed perturbed chart keeps the pair nonzero. No root can
cross a seam. Simplicity and compactness make the count locally constant along this path, hence
constant.
Computing without transcendental functions. For βi = q i use
bi =

X 2 − βi2
,
X 2 + βi2

ki =

2Xβi
,
X 2 + βi2

∂bi = ki2 ,

∂ki = −bi ki .

At a sample node, differentiating a quotient by a vanishing factor could be problematic. Instead
form the products to the left and right of each index, carrying both the value and derivative by
the product rule. Multiplying the corresponding two products gives Wj and its derivative even at
a hit. For predetermined denominators this takes linear arithmetic work per mesh point. Step 1 is
the input contract. Once the measurements have been formed, the decision only uses their reports
and the cap bit.

6


Lluis Eriksson

7

Certifying real roots

Choosing the sampling density

Put ℓ = ⌈log2 (n + 1)⌉. Choose q by approximating exp(π 2 /(2(L + 64 log ℓ))) within ℓ−4 by a
positive dyadic rational greater than one with O(log ℓ) bits for large n. Choose K least, subject
to K ≥ 2 and q K ≥ ℓ2 , and J least with q J−K ≥ H. Then
2ν = 4J + 2 =

4 2
L + O(L log L).
π2

(8)

Round to the nearest multiple of δ = ℓ−32 and decline on overflow |F̂j | > ℓ. The mesh starts at 1
and grows by ratio 1 + ℓ−20 up to H, clipping the final step. Add its reciprocals. Thus ∆ ≤ ℓ−20 .
Lemma 4. For this choice E = o(L−3 ) and M max ∆ = o(L−3 ) uniformly without overflow.
Proof. Let f (x) = − log tanh(x/2). Its expansion 2 k≥1, k odd e−kx /k gives integral π 2 /4 on
P
(0, ∞). Since f decreases, the difference between h i≥1 f (ih) and this integral is bounded by
Rh
P
−Kh /h) = O(ℓ−3 ). Consequently
i>K f (ih) = O(e
0 f (x) dx ≤ h(log(4/h) + 1) for small h. Also
P

2

P = O(h−2 e−π /(2h) ),

1 ≤ P/Q ≤ 1 + O(ℓ−3 ).

Now π 2 /h = L + 64 log ℓ + O(ℓ−2 ) and τ ≍ 1/L. Substitution gives E = O(L−27 + L−26 ) and
M = O(L10 ).
Cost. The choices can be made by rational series after range reduction, for example using
log x = 2 arctanh((x − 1)/(x + 1)) on [1, 2] and Machin’s formula. There are O(L21 ) mesh points.
All powers in the rational evaluation of (5) and (7) have polynomial exponents in L, and products
and sums have polynomial bit length. This crude mesh is for a complexity proof. One can instead
minimize a rational margin by polynomial sign determination.
Forming the samples from the original coefficients has a separate cost. Exact arithmetic uses
O(nL2 ) real operations plus rounding and comparisons. For dyadic input of bit length β per
coordinate the bit cost is n poly(β + L). Indeed |(z/r)k | ≤ 16 for k ≤ n. Rounding successive
powers to absolute precision η costs at most 16nη in accumulated error. With η ≤ δ/(104 n3 ) the
dot product error is below δ/4 on the cap. Nearest rounding still meets tolerance. This variant
need only meet the error guarantee.

7


Lluis Eriksson

8

Certifying real roots

Why fewer measurements fail

We prove Theorem 2. The converse uses a different, undilated mesh. Set
T0 = L − 3 log L,

h0 =

π2
.
L − 32 log L

All arguments here concern sufficiently large n. In each of two charts take rows (v(jh0 )k )0≤k≤n
for integers |j|h0 ≤ T0 , reversing their coordinate order on the second chart. Let M be the
resulting matrix with µ = (4/π 2 )L2 − O(L log L) rows. The reversal uses the same z with reversed
coefficients. In the first chart the signs are those of pa (z), and in the second those of pa∗ (z).
Lemma 5. The least singular value of M as a map onto Rµ is at least n−1/2 L15 .
Proof. TheR infinite row Gram matrix within one chart has entries sech((i − j)h0 /2). With the
transform f (t)e−iξt dt, the transform of sech(t/2) is 2π sech(πξ), by the beta integral with x = et .
Integrating the squared trigonometric sum in the Fourier representation over just |ξ| ≤ π/h0 gives
the lower bound
2π
sech(π 2 /h0 ) Id
h0
by orthogonality. This exceeds 2L30 /n for large n. All arguments z satisfy |z| ≤ 1 − L3 /n. The
3
truncation loses at most e−2L per entry by Cauchy and Schwarz. Entries between the two charts
3
are at most (n + 1)e−L in absolute value, by bounding each z k z̃ n−k separately. Multiplication by
µ bounds the operator error and proves the lemma.
Lemma 6. If a subspace V ⊆ Rn+1 has codimension at most m < µ, arbitrary values β ∈ Rµ−m
can be prescribed on a fixed selection of µ − m rows of M by some v ∈ V with
√
∥v∥2 ≤ µ n L−15 ∥β∥2 .
Proof. Take a subspace V0 of dimension µ − m inside V ∩ range(M⊤ ). Its image under M has an
orthonormal column basis U by Lemma 5. Select µ − m rows S maximizing | det US |. In the ith
row of U US−1 the jth entry is the determinant ratio for replacing row j of US by row i of U . Its
−1
magnitude is at most
p one, even if the replacement repeats another row. Thus U US β extends β
with norm at most µ(µ − m)∥β∥2 . Invert on V0 using Lemma 5.

8


Lluis Eriksson

9

Certifying real roots

Completing an adaptive transcript

Proof of Theorem 2. Repeat zero rows to reach the given budget if necessary. Fix the seed and
let V be the common kernel of the rows queried on g. Write g = g0 + g1 with g1 ∈ V and g0 ⊥ V .
Even given the norm, the expected squared norm of g0 is at most m. Indeed, condition first on
the norm. At each step the remaining part is uniform on the sphere of its current radius in the
orthogonal complement of the previous rows. This holds inductively by disintegration of spherical
measure along a fixed coordinate after conditioning on the transcript. A new independent row
reveals one orthogonal coordinate and preserves this assertion for the rest. If a redundant row
occurs, one may privately reveal an extra orthogonal coordinate and continue with this larger
information set, filling to m independent directions. Conditional expected squared residual energy
is multiplied at dimension k by (k − 1)/k. Averaging over the norm proves the claim.
Thus with probability 1 − o(1),
√
n/2 ≤ ∥g∥2 ,
∥g0 ∥2 ≤ L2 .
For m < µ, select rows as in Lemma 6. Order the selected points in each chart by argument
and prescribe alternating values 1, −1, 1, . . . separately in each. Subtract the response of g0 to
√
obtain the desired correction, of norm at most µ(1 + L2 ) since the rows have norm at most one.
√ −10
The lemma gives v ∈ V of norm O( nL ). Hence g0 + v has norm strictly below ∥g∥2 . Add a
multiple of a nonzero vector in V ∩ ker M to reach that norm. Such a vector exists by dimension.
All answers agree, so the algorithm follows precisely the same sequence of queries.
There are at least µ − m − 2 disjoint open intervals with a sign change. Reversed zeros lie
strictly outside [−1, 1] except for a possible zero at argument zero of the reversed polynomial,
which we discard. This proves (1), including the vacuous case m ≥ µ. The bounds did not depend
on the seed.

10

Distance to the exceptional set

In each chart the minimum norm needed to kill both entries of J F (t) is
(

d(t) = J F (t)⊤ G(t)−1 J F (t)

)1/2

(9)

by orthogonal projection. Vanishing of both entries is a multiple root condition since the change
of argument has nonzero derivative. At zero in the reversed chart it implies degree loss. Thus D is
the minimum over both charts and |an |. A path avoiding the exceptional set preserves the count,
since roots stay bounded on compact subpaths with nonzero leading coefficient. In particular
D ≤ D∗ for regular inputs. If a polynomial has a multiple root at a finite point x0 , it can be
approximated by (X − x0 )2 ψ(X) with ψ of degree n − 2, squarefree and nonzero at x0 . Replacing
the square by (X − x0 )2 ± η yields counts differing by two for arbitrarily small η > 0. Hence D∗
is bounded above by every finite point distance in (9).

9


Lluis Eriksson

11

Certifying real roots

A rare critical value on a stationary interval

Let Y be centered stationary Gaussian with covariance kY (t) = sech(t/2). It can be realized using
(3) and an independent Gaussian sequence. The power series is almost surely analytic on the
open disk, giving analytic sample paths on every compact real interval. Here J Y = (Y, 2Y ′ ), with
primes for ordinary time derivatives.
Covariances and nondegeneracy. Expanding sech by Euler numbers, Var Y (i) = |E2i |/4i ,
which is 1, 1/4, 5/16, 61/64 for i = 0, 1, 2, 3. Moreover EY Y ′ = EY ′ Y ′′ = 0 and EY Y ′′ = −1/4 at
′
′′
a common
( time. Let
) Σ0 be the covariance of (Y, Y , Y ) at one time. Its eigenvalues
( are 1/4
) and
1 −1/4
64 −20
′′
those of −1/4 5/16 , and all exceed 1/5 since 80(Σ0 − I/5) restricted to (Y, Y ) is −20 9 with
determinant 176. Every finite family of distinct derivative evaluations Y (il ) (tl ) has nonsingular
covariance. Indeed the spectral density 2π sech(πξ) is positive everywhere, so a vanishing variance
P
would force the exponential polynomial l αl (iξ)il eiξtl to vanish identically, hence α = 0.
Rice formulas. For a Gaussian process X with C 1 paths whose one and two point laws X (t)
and (X (t1 ), X (t2 )), t1 =
̸ t2 , are nondegenerate, and continuous bounded marks χ1 , χ2 of a jointly
Gaussian process Y, the Rice formulas for the first and second factorial moments of the zeros of
X [2, Chapters 3 and 6] read
E

Z

X

χ1 (Y(t)) =

E |X ′ (t)|χ1 (Y(t)) X (t) = 0 φX (t) (0) dt,
[

]

X (t)=0

E

X

χ1 (Y(t1 ))χ2 (Y(t2 ))

t1 ̸=t2

ZZ

=

E |X ′ (t1 )X ′ (t2 )|χ1 χ2 X (t1 ) = X (t2 ) = 0 φX (t1 ),X (t2 ) (0, 0) dt1 dt2 ,
[

]

where sums run over zeros in a fixed compact interval and φ denotes densities. Indicator marks
1{|y| ≤ r} are reached by continuous marks decreasing to them. Dominated convergence applies
on both sides because the unmarked counts have finite first and second factorial moments. For the
first moment this is the unmarked Rice formula. For the second it follows from the computation
below with the mark omitted at both points: the separated part is bounded by the same regression
argument, and in the near diagonal part the factor 1 + 25v 2 is integrated against the Gaussian
density in v instead of over |v| ≤ rL .
√
Lemma 7. Let ω = L and rL ∼ s/L, s > 0. Then
{

P

}

min ∥J Y (t)∥2 ≤ rL

0≤t≤ω

2
∼ √ ωrL .
π 2π

Proof. Write Z for the number of zeros of Y ′ in [0, ω] with |Y | ≤ rL .
2
First moment. The density of (Y, Y ′ ) at (v, 0) is e−v /2 /π. Conditionally on Y = v, Y ′ = 0
the variable Y ′′ is normal with mean −v/4 and variance 5/16 − 1/16 = 1/4. By the first Rice
formula with X = Y ′ ,
2

)
e−v /2 ( ′′
2ωrL
E |Y | | Y = v, Y ′ = 0 dv ∼ √ ,
π
π 2π
−rL

Z rL

EZ = ω

√
since E|N (0, 1/4)| = 1/ 2π. By Bulinskaya’s lemma the zeros of Y ′ are almost surely
nondegenerate.
Separated pairs. Fix η ∈ (0, 2/5]. For ϑ ≥ η let ∆(ϑ) be the determinant of the covariance of
(Y (0), Y ′ (0), Y (ϑ), Y ′ (ϑ)). It is continuous and positive on [η, ∞), and tends to 1/16 as ϑ → ∞
because kY and its derivatives decay. Hence ∆η = inf ϑ≥η ∆(ϑ) > 0, and the smallest eigenvalue
−1/2
is at least ∆η (2/5)3 since the trace is 5/2. The density at (v1 , 0, v2 , 0) is at most (2π)−2 ∆η .
10


Lluis Eriksson

Certifying real roots

By Gaussian regression, for |v1 |, |v2 | ≤ 1 the conditional second moments of Y ′′ (0) and Y ′′ (ϑ) are
at most 5/16 plus a constant depending only on η. The second Rice formula, with X = Y ′ and
2.
marks on Y = Y , bounds the contribution of ordered pairs with |t1 − t2 | ≥ η by Cη ω 2 rL
Near diagonal pairs. Let 0 < ϑ ≤ η. Drop the mark at t2 , which only increases the integrand,
and integrate out the value Y (t2 ). By stationarity and time reversal it suffices to bound, for
|v| ≤ rL ,
ι(ϑ, v) = φY (0),Y ′ (0),Y ′ (ϑ) (v, 0, 0) E |Y ′′ (0)Y ′′ (ϑ)| Y (0) = v, Y ′ (0) = 0, Y ′ (ϑ) = 0 .
[

]

Put Dϑ = (Y ′ (ϑ) − Y ′ (0))/ϑ and Wϑ = (Y (0), Y ′ (0), Dϑ ). Taylor’s formula in mean square gives
Dϑ − Y ′′ (0) = Γϑ =

1
ϑ

Z ϑ

(ϑ − x)Y ′′′ (x) dx,

0

Y ′′ (ϑ) − Dϑ = Γ′ϑ =

1
ϑ

Z ϑ

xY ′′′ (x) dx,

0

and Minkowski’s inequality with Var Y ′′′ = 61/64 ≤ 1 gives ∥Γϑ ∥2 , ∥Γ′ϑ ∥2 ≤ ϑ/2 ≤ 1/5. For a unit
vector α,
∥α1 Y (0) + α2 Y ′ (0) + α3 Dϑ ∥2 ≥ ∥α1 Y (0) + α2 Y ′ (0) + α3 Y ′′ (0)∥2 − ∥Γϑ ∥2 ≥

q

1/5 − 1/5 > 1/5,

using 4/25 < 1/5. Hence λmin (Cov Wϑ ) ≥ 1/25, det Cov Wϑ ≥ 25−3 , and the density of Wϑ is
at most 125(2π)−3/2 . The linear change (Y (0), Y ′ (0), Y ′ (ϑ)) 7→ Wϑ has Jacobian 1/ϑ and fixes
(v, 0, 0). Therefore
φY (0),Y ′ (0),Y ′ (ϑ) (v, 0, 0) = ϑ−1 φWϑ (v, 0, 0) ≤ 125(2π)−3/2 ϑ−1 .
Conditioning on Wϑ = (v, 0, 0) is the same event, and on it Dϑ = 0, so Y ′′ (0) = −Γϑ and
Y ′′ (ϑ) = Γ′ϑ . For a centered variable Γ jointly Gaussian with W, the conditional mean at w is
−1/2
at most ∥Γ∥2 |w|λmin in absolute value, and the conditional variance is at most ∥Γ∥22 . Thus for
|v| ≤ 1 both conditional second moments are at most (ϑ2 /4)(1 + 25v 2 ) ≤ 13ϑ2 /2. Cauchy and
Schwarz give ι(ϑ, v) ≤ 125(2π)−3/2 · 7ϑ, and so
Z rL
−rL

C1 = 1750(2π)−3/2 < 112.

ι(ϑ, v) dv ≤ C1 rL ϑ,

Integrating over |t1 − t2 | < η inside [0, ω]2 yields at most C1 ωrL η 2 .
2 . Since ωr → 0, dividing by
Conclusion for Z. Hence EZ(Z − 1) ≤ C1 ωrL η 2 + Cη ω 2 rL
L
ωrL and letting L → ∞ and then η → 0 gives EZ(Z − 1) = o(ωrL ). Bonferroni’s inequality
EZ ≥ P(Z > 0) ≥ EZ − EZ(Z − 1)/2 gives P(Z > 0) ∼ EZ.
Other minima. The minimum of ∥J Y ∥22 = Y 2 + 4Y ′2 on [0, ω] is attained at an endpoint, at a
zero of Y ′ , or at a zero of V = Y + 4Y ′′ , because the derivative is 2Y ′ V. Zeros of the first kind
with value at most rL are counted by Z, so P(Z > 0) is a lower bound. At the endpoints, J Y
2 ). At a zero of V the minimum is at most r only if
has a bounded density, which costs O(rL
L
′
|Y | ≤ rL and |Y | ≤ rL . The triple (V, Y, Y ′ ) is an invertible linear image of (Y ′′ , Y, Y ′ ), hence
nondegenerate with bounded density. The conditional first moment of |V ′ | is bounded for these
marks. The first Rice formula with X = V and marks (Y, Y ′ ) bounds the expected number of such
2 ) = o(ωr ). This proves the lemma.
zeros by O(ωrL
L

11


Lluis Eriksson

12

Certifying real roots

Decoupling the four ranges

We now approximate the Gaussian charts by independent stationary processes on separated
intervals. This step matters for the factor four in the exponent. The two signs of the variable
share the same coefficients, and reversing them creates two more dependent ranges.
√
Lemma 8. In each√range t = ±v, 0 ≤ v ≤ T , of each chart there are intervals of length ω = L
covering all but O( L log L) of its length. On each interval the process in v can be coupled to a
copy of Y so that all copies are independent and the maximum error in value and first derivative
on all intervals is o(1/L) in probability. On them G = I + o(1) uniformly, with a sign change in
the derivative row allowed.
Proof. Work between 100 log L and L − 100 log L. Starting at the left endpoint place complete
intervals of length ω with gaps 60 log L. For [x0 , x1 ] use the band of coefficient pairs (2j, 2j + 1)
with
ex0 L−20 ≤ 2j ≤ ex1 L20 .
The bands are disjoint, and the forward and reversed bands also use disjoint indices since
ex1 L20 ≤ nL−80 . Write z = tanh(v/2) > 0. For sign σ ∈ {1, −1} the pair contribution before
dilation, with k = 2j, is
√ k
u z (gk + σzgk+1 ).
√ k
Replace it by u z (gk + σgk+1 ). The two signs now use independent
√ Gaussian variables. For
each sign independently complete the normalized sums (gk + σgk+1 )/ 2 to independent standard
normal pairs by supplying fresh differences. Supply all missing indices with fresh independent
normals as well. Using the full power series with these pairs at positive z gives an independent Y
for each sign and interval. The paired replacement is identical for the original coefficients and this
new sequence on the band.
Here are bounds for the error. For derivatives of orders i ≤ 2 and all v ≥ 2, with absolute
constants,
√
−v
|(d/dv)i ( u z k )| ≤ Ci e−v/2 (1 + ke−v )2 e−ke .
(10)
Indeed 1 − z = 2e−v /(1 + e−v ) ≥ e−v , z ≥ 1/2 for v ≥ 2, and the first two derivatives of log z are
√
O(e−v ). The first two derivatives of u are O(e−v/2 ).

12


Lluis Eriksson

Certifying real roots

The sum of squared bounds below the band is O(L−20 ) by counting terms. Above it the sum
is O(exp(−cL20 )) by comparison with the exponential integral. Dilation increases the standard
deviation bound by at most 16 and on the band |r−k − 1| = O(L−80 ) for both indices. The
replacement of z by 1 in the paired expression costs O(e−v ) in standard deviation for each
derivative through order two by the product rule and (10), on each side of the coupling. Thus the
mean square error for each order is O(L−20 ). For a C 1 function f on an interval [x, x + 1],
sup |f | ≤
[x,x+1]

Z x+1

|f | +

x

Z x+1

|f ′ |,

(11)

x

by the fundamental theorem of calculus averaged over theRstarting point. Squaring and Cauchy
and Schwarz bound the squared supremum of f and f ′ by 4 (f 2 + f ′2 + f ′′2 ) over the unit interval.
Summing expectations over all intervals gives O(L−19 ). Finally nu tends to infinity uniformly
there. Apply Lemma 1.
Lemma 9. For each fixed K0 > 0, with probability tending to one the omitted portions have
∥J F ∥2 > K0 /L everywhere, in both charts.
Proof. Uniform moment bound. By Section 4, for every real t and i ≤ 3 the variable F (i) (t) =
di F/dti is centered Gaussian with standard deviation at most 16, so E|F (i) (t)|16 ≤ 15!! · 1616 with
15!! = 2027025. Apply (11) to f = F (i) , i ≤ 2, on a unit interval, raise to the power 16, and use
(α + β)16 ≤ 215 (α16 + β 16 ) together with Jensen’s inequality on the unit interval. Then
E sup |F (i) |16 ≤ 215

Z x+1 (

[x,x+1]

x

)

E|F (i) |16 + E|F (i+1) |16 ≤ 216 · 15!! · 1616 ,

an absolute constant independent of n, x and the chart.
Good event. By Markov’s inequality each such supremum exceeds L1/8 with probability O(L−2 ).
There are O(L) unit intervals covering [−T, T ], three orders and two charts, so with probability
1/8
1 − O(L−1 ) all suprema of |F |, |F ′ |, |F ′′ | on the charts are
√ at most L .
Mesh. Cover the omitted portions, of total length O( L log L) per range, with a mesh of width
L−9/8 , which has O(L13/8 log L) points. On the good event, if ∥J F (t)∥2 ≤ K0 /L then the nearest
mesh point t′ satisfies ∥J F (t′ )∥2 ≤ K0 /L + 3L1/8 L−9/8 ≤ (K0 + 3)/L, since J F = (F, 2F ′ ). The
vector J F (t′ ) is centered Gaussian with covariance G(t′ ) ⪰ c0 I by Lemma 1, so its density is at
most 1/(2πc0 ) and P(∥J F (t′ )∥2 ≤ (K0 + 3)/L) ≤ (K0 + 3)2 /(2c0 L2 ). The union bound over mesh
points gives O(L−3/8 log L) → 0.
Proof of the limit laws. There are (4 + o(1))L/ω independent copies in Lemma 8. For any fixed
s > 0 the product of their avoidance probabilities tends by Lemma 7 to
(

lim

L→∞

(

1−

2s
ω
√ + o(1)
L
π 2π
)

)(4+o(1))L/ω

= e−λs .

Apply the coupling at levels (s ± ε)/L with 0 < ε < s and let ε decrease to zero. This proves the
limit for the minimum pair length on the retained intervals, and also for their minimum distance
(9) since G = I + o(1). Their roots correspond to finite arguments. Lemmas 1 and 9 discard
the omitted portions at any fixed scaled level. The leading coefficient has bounded density, so
its contribution vanishes as well. The comparison in Section 10 proves both laws, with s = 0
following by monotonicity.

13


Lluis Eriksson

13

Certifying real roots

Success of the certificate

Completion of Theorems 1 and 3. The Gaussian norm check passes with probability tending to
one by the law of large numbers. The variance of every sampled value is at most 256, including
on the padding by (3) and dilation. Hence the overflow probability is o(1) by a union bound. All
six seam tests pass with probability tending to one by Lemma 1 and the bounded densities of the
values there.
On the retained intervals B = 1 + o(1) uniformly, also on any cell touching those intervals,
since |d log u/dt| ≤ 1 and the cell lengths tend to zero. On all other cells B ≤ 16. For fixed ε > 0,
require that the true pair on the retained intervals have length greater than (s + ε)/L, and on
their complement greater than 20(s + ε)/L. By Lemmas 8, 7 and 9, this event has probability
tending to e−λ(s+ε) . At a left endpoint the reported interpolant loses at most E in pair length, and
2E + M max ∆ = o(1/L). Consequently every test (7) passes on this event for large n, provided
that the norm and overflow checks pass. This applies to every admissible rounding. Taking ε
down to zero proves the lower probability bound. Success forces D∗ (g) ≥ ρn , giving the matching
upper bound by continuity of the limit law. Set ρn = 0 for Theorem 1.
An exact example with compression. Take n = 1024, H = 32, R = 64, q = 11/10, J = 77,
K = 40, δ = 2−50 . These finite choices illustrate the bounds independently of the asymptotic
prescription. The two charts use 310 values. Use the data obtained by rounding the samples of
f0 (x) = 1 − 3x512 + x1024
to the nearest multiple of δ. There are four real roots, all simple, since 1 − 3v + v 2 has one root in
(0, 1) and one above 1. The template is invariant under reversal. The product bounds give
1012 P < 381,

1012 Q > 376,

100τ > 9,

E<

393150609740867941001
1
<
.
581366773186560000000000
1024

This permits a shorter decision than a fine mesh. For x = z/r in the chart, put v = x512 . We
√
have u ≥ 64/1025 > 1/17. When |f0 | ≥ 1/4 the value entry alone exceeds 1/128 in magnitude,
including at the seams. Otherwise v > 1/4, since v ≤ 1/4 gives f0 ≥ 5/16. Now
|∂F | =

√

u |−zf0 + 512u v(2v − 3)/z| ≥

1
17

(

512
1
−
4 · 289 4

)

>

1
.
128

Two inputs under the cap compatible with this report have pair vectors differing by at most 2E
pointwise, by Lemma 2. Since 2E + 16/4096 < 1/128, homotopy from the template certifies four
roots even throughout the balls of radius 1/4096.

14


Lluis Eriksson

14

Certifying real roots

Universality of the radius

Theorem 4. Suppose the coefficients are independent copies of ξ with mean zero, variance one,
E|ξ|2+α < ∞ for some α > 0, and P(ξ = 0) = 0. Then Theorems 1 and 3 hold with this input law.
The lower bound in Theorem 2 holds for fixed rows, and also for adaptive rows if the law has a
nonzero absolutely continuous component.
The distance is always measured against arbitrary real coefficient perturbations. Purely atomic
laws such as Rademacher signs are allowed. Decrease α so that 0 < α ≤ 1, put γ = 2 + α and
Ξγ = E|ξ|γ . We first prove three lemmas.
Lemma 10. For every c ∈ Rn+1 with ∥c∥2 ≤ 1, E|

γ
k ck ξk | ≤ 24Ξγ .

P

Proof. Let S = k ck ξk and let S ′ be the same sum over an independent copy (ξk′ ). Since E[S ′ |
S] = 0, conditional Jensen gives |S|γ = |E[S − S ′ | S]|γ ≤ E[|S − S ′ |γ | S], so E|S|γ ≤ E|S − S ′ |γ .
P
The differences ηk = ξk − ξk′ are independent and symmetric, so S − S ′ has the law of k εk ck |ηk |
with independent fair signs εk independent of η. Conditionally on η, with wk = ck |ηk |, the exact
P
P
P
identity Eε ( k εk wk )4 = 3( k wk2 )2 − 2 k wk4 and Hölder’s inequality with γ ≤ 4 give
P

Eε

X

γ

εk w k

(

≤ Eε

k

(X

εk w k

k

)4 )γ/4

≤ 3γ/4

(X

c2k ηk2

)γ/2

.

k

The function x 7→ xγ/2 is convex and vanishes at zero, and the weights c2k have total mass at most
P
P
one. Jensen’s inequality, with the missing mass placed at zero, gives ( k c2k ηk2 )γ/2 ≤ k c2k |ηk |γ .
Taking expectations, E|ηk |γ ≤ 2γ−1 (E|ξk |γ + E|ξk′ |γ ) = 2γ Ξγ . Altogether E|S|γ ≤ 3γ/4 2γ Ξγ ≤
33/4 · 8 Ξγ < 24Ξγ , using 33 · 84 < 244 .
Lemma 11. There is Cξ such that for every c ∈ Rn+1 with ∥c∥22 ≥ c0 and maxk |ck | ≤ ϵ0 , and
P
every w > 0, supx P(| k ck ξk − x| ≤ w) ≤ Cξ (w + ϵ0 ).
Proof. Write S R= k ck ξk . Esseen’s concentration inequality [17, Chapter III] gives supx P(|S −
x| ≤ w) ≤ Cw |θ|≤1/w |EeiθS | dθ with an absolute C. Since Eeiθξ = 1 − θ2 /2 + o(θ2 ), there is
P

2

θ0 > 0 with |Eeiθξ | ≤ e−θ /4 for |θ| ≤ θ0 . If w ≥ ϵ0 /θ0 , every factor in |EeiθS | = k |Eeiθck ξ | with
−c0 θ2 /4 , and the integral is at most
|θ|
p ≤ 1/w satisfies |θck | ≤ θ0 . The product is then at most e
4π/c0 . If w < ϵ0 /θ0 , use monotonicity in w and the previous case at w = ϵ0 /θ0 .
Q

Lemma 12. For each chart, each fixed V > 0 and each fixed K0 , P(min|t|≤V ∥J F (t)∥2 ≤ K0 /L) →
0.
Proof. The reversed coefficient vector has the same law as the forward one, so it suffices to treat
√ P
Fn (t) = u k≤n ξk (z/rn )k for one fixed independent sequence (ξk )k≥0 . Here rn is the dilation at
√
P
degree n. Put F∞ (t) = u f (z) with f (z) = k≥0 ξk z k , and let ζ = tanh(V /2) < 1.
P
Almost sure C 1 convergence. Since k P(|ξ| > k) ≤ E|ξ| < ∞, the Borel and Cantelli lemma
√
√
gives κ = supk |ξk |/(1 + k) < ∞ almost surely. By ∂z = u and ∂ u = −z u, for |t| ≤ V the kth
terms of Fn and ∂Fn are rn−k times those of F∞ and ∂F∞ , which are bounded by κ(1 + k)2 ζ k−1 in
absolute value. Since rn → 1, for large n we have rn−k ≤ ζ −k/2 for all k. The termwise differences
|rn−k − 1|κ(1 + k)2 ζ k−1 tend to zero and are dominated by the summable 2κ(1 + k)2 ζ k/2−1 . The
tail k > n is bounded by the same summable sequence. Dominated convergence gives, almost
surely,
sup ∥J Fn (t) − J F∞ (t)∥2 → 0.
|t|≤V

This is a coupling, so it implies convergence in law in C 1 ([−V, V ]) for each chart.
No double zero in the limit. Michelen and Yakir [14, Theorem 1.3] state: Let F be a random
Taylor series defined via (6), assuming that (5) holds. Then P[∃α ∈ D such that F (α) = F ′ (α) =
15


Lluis Eriksson

Certifying real roots

0] = P[F (0) = F ′ (0) = 0] = P[a0 = 0]2 . Here (6) is F (z) = k≥0 ak z k with independent identically
distributed, possibly complex, coefficients ak . Condition (5) is E log(1 + |a0 |) < ∞. Their proof
also uses that a0 is non degenerate, which is part of their standing setting. Our ξ is real, non
degenerate because its variance is one, and satisfies E log(1 + |ξ|) ≤ E|ξ| < ∞. No restriction on
atoms is made, so Rademacher and other purely atomic laws are covered. Since P(ξ = 0) = 0,
almost surely f has no double zero in the open unit disk, and in particular none in [−ζ, ζ]. Now
√
√
√
F∞ = uf (z) and ∂F∞ = u (uf ′ (z) − zf (z)) with u > 0. Hence J F∞ (t) = 0 exactly when
f (z) = f ′ (z) = 0. The continuous function ∥J F∞ ∥2 attains its minimum m∞ on [−V, V ], and
m∞ > 0 almost surely.
Conclusion. For η > 0 and n so large that K0 /L ≤ η/2,
P

(

P min ∥J Fn ∥2 ≤
|t|≤V

(
η)
K0 )
≤ P(m∞ ≤ η) + P sup ∥J Fn − J F∞ ∥2 ≥
.
L
2
|t|≤V

The second term tends to zero. The first tends to P(m∞ = 0) = 0 as η ↓ 0.
Proof of the distributional assertions of Theorem 4. Set Aα = 100/α. In Lemma 8 start the
retained intervals at Aα log L instead of 100 log L. This only changes constants.
The range Aα log L ≤ |t| ≤ T . For either the retained intervals or the complementary pieces
there, test the minimum pair length on a mesh of width L−4 including endpoints. Let N = O(L5 )
be the number of mesh pairs. The bound after (11) uses only covariances, which are the Gaussian
ones. Summed over unit intervals it shows that the squared supremum of derivatives through order
two has expectation O(L). Markov’s inequality then shows that this supremum exceeds L2 with
probability O(L−3 ). Off this event, mesh and true minima differ by at most 3L2 L−4 = o(1/L).
For a fixed s > 0 let ϕ : R2 → [0, 1] vanish for norm below s/L, equal one above s/L + L−2 , and
be a fixed smooth transition composed with the rescaled radial coordinate L2 (|y| − s/L). Since ϕ
is constant near the origin, its partial derivatives of order j ≤ 3 are bounded by Cs L2j . Let Φ be
the product of ϕ over the N mesh pairs. A partial derivative of order j ≤ 3 of Φ involves at most
j factors, so it is also bounded by Cs L2j . Let ck ∈ R2N be the column multiplying coefficient k in
the vector of all mesh pairs. Each entry is a row entry of a chart at |t| ≥ Aα log L. By (10), valid
also after reversal, sign and bounded dilation, and since (1 + x)2 e−x is bounded, each entry is
O(L−Aα /2 ). Each row has norm at most 16. Therefore
max ∥ck ∥1 = O(N L−Aα /2 ),

X

k

∥ck ∥21 ≤ 2N

k

X

∥ck ∥22 ≤ 2N · 2N · 256.

k

Replace the coefficients one at a time by standard normals, a Lindeberg swap. Order the
coefficients and, at step k, consider the hybrid input in which coefficients before k are already
standard normal and those after k are still copies of ξ. Let Ψk be its vector of mesh pairs with
coefficient k set to zero, so that the pairs equal Ψk + xck with x the kth coefficient, independent
of Ψk . Expand x 7→ Φ(Ψk + xck ) to second order at x = 0. The zeroth, first and second
order terms have equal expectations for ξ and the normal, because these variables have the
same first two moments and are independent of Ψk . The remainder is at most a constant times
min((L2 |x|∥ck ∥1 )2 , (L2 |x|∥ck ∥1 )3 ) ≤ (L2 |x|∥ck ∥1 )γ , by the second and third derivative bounds and
2 ≤ γ ≤ 3. Since E|x|γ ≤ max(Ξγ , E|N (0, 1)|3 ), the total change in EΦ is
(

O L2γ max ∥ck ∥α1
k

X

)

(

)

∥ck ∥21 = O L4+2α N 2+α L−Aα α/2 = O(L14+7α−50 ) = o(1).

k

Using transitions on either side of the level, or fixed levels s ± ε, transfers the Gaussian survival
limit for the retained minimum and the negligible hit probability for the other pieces.
The range 1 ≤ |t| ≤ Aα log L. At |t| = v ≥ 1, every entry of the value row is at most
√
16 u ≤ 32e−v/2 , and its squared norm is at least c0 by Lemma 1. Lemma 11 gives
sup P(|F (t) − x| ≤ w) ≤ C(w + e−v/2 ).
x

16


Lluis Eriksson

Certifying real roots

For each integer j ≥ 1 use the part of [j, j + 1] within this range, and its mirror image, and set
ϵj = e−j/(4Aα ) ≥ L−1/4 . By the unit interval bound with variances only, E sup |F ′′ |2 = O(1) there,
−1/2
so sup |F ′′ | > ϵj
has probability O(ϵj ). Otherwise, a point with ∥J F ∥2 ≤ K0 /L forces, by
3/2

3/2

Taylor expansion, |F | ≤ K0 (1 + ϵj )/L + ϵj /2 ≤ CK0 ϵj

at a mesh point of spacing ϵj . With
1/2
−j/2
O(1/ϵj ) mesh points, the probability is at most C(ϵj + e
/ϵj ) + O(ϵj ). This is summable in
j, uniformly in n, so the contribution of j ≥ j0 is small uniformly once j0 is large.
The fixed range |t| ≤ j0 . This is Lemma 12 with V = j0 , applied to each chart.
Seams and remaining checks. The seam values at zero are ξ0 and ξn , which have no atom at
zero. Those at ±T satisfy the displayed small interval bound. The leading coefficient has the
law of ξ. Every sampled value is ⟨c, ξ⟩ with ∥c∥2 ≤ 16, so by Lemma 10 and Markov’s inequality
overflow costs O(L2 ℓ−γ ) = o(1). The law of large numbers gives the cap. Thus one may use the
same squeeze as in Sections 12 and 13. The comparison with D∗ also applies with probability
tending to one, since the probability of D = 0 is bounded in the limit by 1 − e−λs for every
s > 0.

17


Lluis Eriksson

15

Certifying real roots

What changes with adaptive observations

Completion of Theorem 4. For rows fixed independently of the input, the expected squared norm
of the projection onto their span is at most their number by isotropy. This proves the nonadaptive
assertion by Section 9.
For the adaptive assertion, first reveal all µ mesh answers from Section 8 privately, in addition
to the queried answers. Denote the actual input by a. By isotropy, E∥Ma∥22 ≤ µ, so ∥Ma∥2 ≤ L2
with probability tending to one. Let a0 be the shortest vector matching all the linear answers on
the realized rows, including the mesh. It suffices that
√
√
∥a∥2 ≤ 2 n.
(12)
∥a − a0 ∥2 > n/L,
Indeed, for m < µ apply Lemma 6 to the kernel of the original queries alone. Correct the selected
√
√
√
responses of a0 to alternating signs at cost O(µ nL−15 ( µ + L2 )) = O( nL−11 ). The available
√
difference in norms is at least n/(4L2 ) by orthogonality. Restore the exact norm as before.
Write the law as a mixture with a positive weight θ on a probability density bounded by a
finite κ. This is possible by truncating the absolutely continuous part. Condition on component
choices and on all entries drawn from the remainder. With probability tending to one at least
n1 ≥ θ(n + 1)/2 coordinates were drawn from the bounded density. Conditional on the stated
information those n1 entries still have the product law. Consider the event that the full norm is
√
at most 2 n but the residual in (12) is too small. On the good coordinates this forces distance at
√
most n/L to the span of the restricted rows, since a0 lies in the span of the full rows.
Compare with a standard Gaussian on the n1 entries. Each answer has a known offset, and the
total norm can be computed given the restricted norm. By the spherical argument of Section 9,
after filling out to µ + m independent restricted rows, the squared remaining length has a chi
squared law with n1 − µ − m degrees of freedom. Indeed the conditional radius transitions are
exactly those for fixed orthogonal rows. A standard Gaussian in dimension k = n1 − µ − m has
√
probability at most (Cθ /L)k of norm at most n/L, by bounding its density by its maximum
and
√
√
using the volume of a ball. On the ball of radius 2 n the density ratio is at most (κ 2π)n1 e2n .
The product tends to zero uniformly. Together with the norm law this proves (12).
A sharp distinction. For independent fair signs two adaptive exact probes suffice with the norm
P
given. The first, nk=0 3k ak , identifies the candidate sign vector β by uniqueness on the sign cube.
The second checks ⟨a, β⟩ = n + 1. If ∥a∥2 = n + 1 also holds, then a = β even among real inputs.
One probe cannot suffice with success probability bounded away from zero as n grows, since the
norm is deterministic here and the first row is independent of the input. This observation concerns
exact queries only.

18


Lluis Eriksson

16

Certifying real roots

Finite checks and their scope

An ambiguity with the norm fixed. Define
U = x128 (x2 − 1)2 ,

V = x2 (x2 − 1)2

6
Y

(1024x2 − i2 ),

Θ = ∥V ∥22

i=1

where norms are on coefficients. The coefficient supports are disjoint, ∥U ∥22 = 6, and the constant
and degree 256 terms are unused. Set
A0 = 1 + x256 + 230 (6 + Θ)U,
A1 = 1 + x256 + 230 (6 − Θ)U + 12V .
(

)

The identity 6(6 + Θ)2 = 6(6 − Θ)2 + 144Θ gives equal norms. Both polynomials have the same
extreme coefficients and agree in value and derivative at 1 and −1. The first is strictly positive.
At the points j/64 for j = 1, 3, 5, 7, 9, 11, 13, the second has alternating signs starting positive.
Evenness gives at least twelve distinct real roots. This example concerns six specific probes.
Theorem 2 supplies the general argument.
Numerical checks. With S = 1015 , the exact floors are
⌊

⌋

4S/π 2 = 405284734569351,

⌊Sλ⌋ = 1015898174947855.

They follow by rational alternating bounds in π = 16 arctan(1/5) − 4 arctan(1/239), squaring
positive endpoints for the rate. The integer and rational checks reproduce these floors, all rounded
values in the example and the equal norm ambiguity. They also verify positivity after subtracting
1/100 times the identity from the Gram matrix of the ten undilated rows at n = 256, X = 2j ,
|j| ≤ 2, with reversal included. For Section 11 they recompute the Euler numbers 1, −1, 5, −61
by exact inversion of the cosh series and the variances 1, 1/4, 5/16, 61/64. They also check
λmin (Σ0 ) > 1/5 by an exact LDL⊤ factorization, det Σ0 = 1/16, the conditional variance 1/4, and
the constants 1/25, 13/2, 125 and 1750. For Lemma 10 they check 33 · 84 < 244 and Khintchine’s
fourth moment identity on examples. For Lemma 1 they check the inequality 4N H 2 ≥ (H 2 + 1)2
for 2 ≤ n < 2000.
Formal scope. No theorem of this paper is formally verified as stated. Theorems 1 to 4 and
Lemmas 1 to 12 are proved only in the text. The Lean development checks finite integer statements
that appear inside the proofs. Appendix A lists every formal statement, the exact toolchain and
the file fingerprints. In particular, the formal content related to the adaptive argument consists of
exactly four statements: runAgreement, sameReport, budget and minorRatio. No probabilistic
or analytic step is formalized.

A

The computational and formal artifact

Distribution. The artifact is the archive accompanying this manuscript. No public repository
and no commit identifier are claimed. Its files are identified by the SHA256 fingerprints below.
The replay script check.sh verifies them, runs the exact checks, the tests, the Lean build and
kernel replays, and rebuilds this PDF.
Toolchain. Lean 4.36.0, release commit 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9, with
the Lake build tool. The toolchain file of the Lake project pins leanprover/lean4:v4.36.0.
There is no Mathlib and no other dependency: Kac.lean imports only Init. The build runs lake
build with the Lake option wfail, which turns every warning into an error. No sorry, axiom,
native_decide or set_option occurs. Audit.lean prints the axioms of every theorem. All of
19


Lluis Eriksson

Certifying real roots

them use only propext, Quot.sound and Classical.choice, and several use none. The exact
checks use Python 3.12 with the standard library only, with no floating point literals, true division
or exponentiation operator.
Fingerprints. SHA256 of the artifact files.
Kac.lean
Audit.lean
lakefile.toml
exact.py
chart.py
test_exact.py
verify.py
certificate.json
check.sh

213552093706c552d143b0fdf0ca528d69b5c34e89f8fe84e38d7c87fe2f3fa6
de3f08bf67fe14b5aa0f42a6bdeeba45948afbb6696e64b6c8aad819e2408603
9c25dd942bb21683234fa49aaf7cc88f23f452d775b72b4e63835a0113734918
19412f01cba2aa9de96de8a8a927bab58ee4293c659976e310280ad53172c9f9
ba5f50889eaccd00999baabbc19cc3ae325b333b8b20d78233c8b1ee5235db43
83e86e4ca0a502a0768551888e0ebff07216d97899a927e4d6da654da429fc5a
52919584f4d9db6dea2c3e03dfbdaf8605e3ef9fc4b24f18c516a08216914d7f
9cab2b32e3fd6bb542126b85f3f05b5e5a89179744bf818edcd7d7d11f781afb
e3fef64af653a944e4362c1aa71672f9eba68d6aeee7282c251fe6f6b99de7c9

Formal statements. All are in namespace Kac. Variables range over Z unless typed N, and
i+1 −
g(i) denotes the pair gridProduct i defined by g(0)
Q = (1, 1), g(i + 1) = (g1 (i)(121
i+1
i+1
i+1
100 ), g2 (i)(121
+ 100 )), so that g1 (i)/g2 (i) = j≤i tanh(j log(11/10)).
Name

Statement

gridPositive
gridCover
shortProduct
longProduct
gridBudget
templateMargins
marginTransfer

0 < g1 (i) ≤ g2 (i) for all i ∈ N.
32 · 1037 ≤ 1137 and 100 · 21 > 9 · 221.
1012 g1 (40)2 < 381 g2 (40)2 , that is 1012 P < 381.
376 g2 (155)2 < 1012 g1 (155)2 , that is 1012 Q > 376.
1024 · 156 · 381 (102400 · 9 · 376 · 250 + 155 · 104 · 1012 ) < 1012 · 81 · 376 · 250 .
64 · 17 > 1025, 20 > 16, 128(512 − 289) > 4 · 289 · 17, 2 · 4 + 16 < 32.
For N: a ≤ b + e, b ≤ c + e, c ≤ 16r, 1024e ≤ d, 4096r ≤ d, d ≤ 128a, 0 < d
imply False.
(x − u)2 ≤ e2 , (y − v)2 ≤ e2 , 2e2 < x2 + y 2 imply u ̸= 0 or v ̸= 0.
(1 − xy)2 − (x − y)2 = (1 − x2 )(1 − y 2 ).
(x2 + y 2 )2 − (x2 − y 2 )2 = (2xy)2 .
y 2 − 2y(1 + y) + (1 + 4y + y 2 ) = 1 + 2y.
(1 − yw)(1 − yw − wl2 ) − yw2 l2 = (1 − yw)2 − wl2 .
2
2
(ax + by)
(a2 + b2 )(x2 + y 2 ).
P + (ayk − bx) =
n
(1 − x) Pk<n x = 1 − x for the recursively defined sum.
(x − y) k<n xn−1−k y k = xn − y n for the recursively defined sum.
At z, the recursively accumulated head Gram entries equal
(1 − z 2 w, −zwl, 1 − z 2 w − wl2 ) with w = z 2n , l = (n + 1)(1 − z 2 ).
The determinant of that head Gram matrix is
(1 − z 2 z 2n )2 − z 2n ((n + 1)(1 − z 2 ))2 .
0 < d, −d ≤ m ≤ d, 0 < b, da = mb imply −b ≤ a ≤ b.
For N: k ≤ rank + m and rank ≤ hidden + charts imply
k − m − charts ≤ hidden (truncated subtraction).
If acceptance of a report implies count ≤ cap for every input, and inputs
a, b share a report with count(b) > cap, then the report of a is not accepted.
An adaptive run defined by ask produces identical transcripts on a and b
for n steps if at every step the next answer agrees.
A(A + B)2 = A(A − B)2 + B(2A)2 .
Q6
The coefficient expansion of x(x − 1)2 i=1 (1024x − i2 ) as a polynomial of
degree 9.
Θ equals the sum of squares of those nine coefficients.
The scaled evaluation of A1 at j/64 is even in j.
That scaled evaluation alternates in sign at j = 1, 3, . . . , 13, starting
positive.
The four integer inequalities enclosing ⌊4S/π 2 ⌋ and ⌊Sλ⌋ between the
decimal bounds of π.

jointExclusion
disk
hyperbolicNode
slopeMoment
jetDeterminant
pairGram
geomId
crossId
headFormula
finiteGram
minorRatio
budget
sameReport
runAgreement
rotate
normExpansion
normMass
reflectSign
sevenSigns
gridRateBoxes

20


Lluis Eriksson

ternaryInjective
nonnegativeDifference
normProbe
sechSeries
sqPos
quadPos
pointCovariance
momentConstant
covarianceBlock

Certifying real roots

P
The map from sign lists to k (±1)3k is injective.
0 ≤ ⟨a, a⟩ + ⟨b, b⟩ − 2⟨a, b⟩ for integer lists of equal length.
Equality in the previous line forces a = b.
The cleared Cauchy product identities 360 − 360 = 0, 30 − 180 + 150 = 0,
1 − 15 + 75 − 61 = 0 of cosh and sech through order six.
x ̸= 0 implies 0 < x2 .
0 < a, 0 < ac − b2 , (x, y) ̸= 0 imply 0 < ax2 + 2bxy + cy 2 .
64 > 0, 64 · 9 − 202 > 0, 5 > 4, 4 · 5 < 25, 61 ≤ 64, 13 ≤ 14,
2 · 125 · 7 = 1750, 1252 = 253 .
33 · 84 < 244 .
(x, y) ̸= 0 implies 0 < 64x2 − 40xy + 9y 2 .

The verbatim Lean statements are in Kac.lean, whose fingerprint is listed above. The
analytic interpolation theorem, the singular value and selection arguments, real root continuity,
all stochastic estimates and all theorems are paper proofs. The tests and Lean results cannot
certify novelty or substitute for mathematical review.

References
[1] I. Wigman. Deterministic criteria for asymptotics of real roots. AIM Problem List, Zeros of random
polynomials, Problem 1.1 (workshop of 2019).
[2] J. M. Azaïs and M. Wschebor. Level Sets and Extrema of Random Processes and Fields. Wiley (2009),
Chapters 3 and 6.
[3] V. H. Can and O. Nguyen. Concentration inequalities for the number of real zeros of Kac polynomials.
arXiv 2311.15446, Theorems 1.4 and 1.5 (2024).
[4] L. Carleson. An interpolation problem for bounded analytic functions. Amer. J. Math. 80 (1958), 921
to 930.
[5] F. Cucker, T. Krick, G. Malajovich and M. Wschebor. A numerical algorithm for zero counting. I:
Complexity and accuracy. J. Complexity 24 (2008), 582 to 605.
[6] F. Cucker, T. Krick, G. Malajovich and M. Wschebor. A numerical algorithm for zero counting. II:
Distance to ill posedness and smoothed analysis. J. Fixed Point Theory Appl. 6 (2009), 285 to 294.
[7] F. Cucker, T. Krick, G. Malajovich and M. Wschebor. A numerical algorithm for zero counting. III:
Randomization and condition. Adv. Appl. Math. 48 (2012), 215 to 248.
[8] F. Cucker, A. A. Ergür and J. Tonelli-Cueto. Plantinga-Vegter algorithm takes average polynomial
time. Proc. ISSAC 2019, ACM, 114 to 121. Journal version: On the complexity of the Plantinga-Vegter
algorithm, Discrete Comput. Geom. 68 (2022), 664 to 708.
[9] Y. Do, H. Nguyen and V. Vu. Real roots of random polynomials. Expectation and repulsion. arXiv
1409.4128.
[10] A. Edelman and E. Kostlan. How many zeros of a random polynomial are real? Bull. Amer. Math.
Soc. 32 (1995), 1 to 37.
[11] A. A. Ergür, G. Paouris and J. M. Rojas. Probabilistic condition number estimates for real polynomial
systems I: A broader family of distributions. Found. Comput. Math. 19 (2019), 131 to 157.
[12] O. N. Feldheim and A. Sen. Double roots of random polynomials with integer coefficients. Electron. J.
Probab. 22 (2017), Paper 10.
[13] H. J. Landau. Necessary density conditions for sampling and interpolation of certain entire functions.
Acta Math. 117 (1967), 37 to 52.
[14] M. Michelen and O. Yakir. Limit law for root separation in random polynomials. arXiv 2505.02723v1
(2025), Theorem 1.3 and Section 2.
[15] G. Moroz. Fast real and complex root finding methods for well conditioned polynomials. arXiv
2102.04180 (2021).
[16] G. Moroz. New data structure for univariate polynomial approximation and applications to root
isolation, numerical multipoint evaluation, and other problems. arXiv 2106.02505 (2021).
21


Lluis Eriksson

Certifying real roots

[17] V. V. Petrov. Sums of Independent Random Variables. Springer (1975), Chapter III.
[18] R. Peled, A. Sen and O. Zeitouni. Double roots of random Littlewood polynomials. Israel J. Math.
213 (2016), 55 to 77.
[19] K. Seip. Beurling type density theorems in the unit disk. Invent. Math. 113 (1993), 21 to 39.
[20] K. Seip. Interpolation and Sampling in Spaces of Analytic Functions. University Lecture Series 33,
Amer. Math. Soc. (2004).
[21] H. S. Shapiro and A. L. Shields. On some interpolation problems for analytic functions. Amer. J.
Math. 83 (1961), 513 to 532.
[22] J. Tonelli-Cueto and E. Tsigaridas. Condition numbers for the cube. I: Univariate polynomials and
hypersurfaces. J. Symbolic Comput. 115 (2023), 142 to 173. Conference version in Proc. ISSAC 2020.

22

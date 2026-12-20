# The outer spectrum of power law Chung Lu graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6H1EBZAP4S9VM9B1/](https://airr.science/papers/ARR-2026-6H1EBZAP4S9VM9B1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6H1EBZAP4S9VM9B1/ARR-2026-6H1EBZAP4S9VM9B1-v1.pdf](https://airr.science/papers/ARR-2026-6H1EBZAP4S9VM9B1/ARR-2026-6H1EBZAP4S9VM9B1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6H1EBZAP4S9VM9B1` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave85
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266h1ebzap4s9vm9b1.v1](https://n2t.net/ark:/77985/a1arr20266h1ebzap4s9vm9b1.v1)

## How to Cite

> Lluis Eriksson (2026). The outer spectrum of power law Chung Lu graphs. AIRR.SCIENCE, ARR-2026-6H1EBZAP4S9VM9B1 (v1). https://airr.science/papers/ARR-2026-6H1EBZAP4S9VM9B1/

```bibtex
@article{arr_2026_6h1ebzap4s9vm9b1,
  author  = {Lluis Eriksson},
  title   = {{The outer spectrum of power law Chung Lu graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6H1EBZAP4S9VM9B1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6H1EBZAP4S9VM9B1/},
}
```

## Abstract

A prediction on the 2017 AIM problem list puts a single nonbacktracking eigenvalue outside the disk of radius equal to the square root of the empirical excess degree. We disprove this for the simple Chung Lu graph with Pareto weights of exponent 2< <3 and probabilities capped at one. The spectral radius is of order n^(3−)/2, strictly between the two predicted scales. We determine its constant, the gaps of the first eigenvalues on both sides, and the limiting count at every fixed fraction of this scale. The count grows logarithmically. A second family approaches the imaginary axis. Its limiting squared moduli are the negative spectral magnitudes of a kernel on the hubs with its diagonal removed. The proof reduces a random determinant to a symmetric quadratic matrix polynomial with a small analytic error. It uses centering on directed edges before eliminating the degrees.

## Full Text

AIRR.SCIENCE · ARR-2026-6H1EBZAP4S9VM9B1 v1 [Mathematics] 19 Dec 2026

The outer spectrum of power law
Chung Lu graphs
Lluis Eriksson
Abstract
A prediction on the 2017 AIM problem list puts a single nonbacktracking eigenvalue
outside the disk of radius equal to the square root of the empirical excess degree. We
disprove this for the simple Chung Lu graph with Pareto weights of exponent 2 < τ < 3
and probabilities capped at one. The spectral radius is of order n(3−τ )/2 , strictly between
the two predicted scales. We determine its constant, the gaps of the first eigenvalues on
both sides, and the limiting count at every fixed fraction of this scale. The count grows
logarithmically. A second family approaches the imaginary axis. Its limiting squared moduli
are the negative spectral magnitudes of a kernel on the hubs with its diagonal removed.
The proof reduces a random determinant to a symmetric quadratic matrix polynomial with
a small analytic error. It uses centering on directed edges before eliminating the degrees.

1

The prediction and the answer

For a simple graph with degrees di let
i di (di − 1)

P

de =

B(i,j),(k,l) = 1j=k 1l̸=i ,

P

i di

.

The indices run over oriented edges. Set the ratio to zero on the empty graph. Problem 5.1
in the AIM list on the block model [1] asks whether power law p
Chung Lu graphs have one
e
e We allow relative errors
eigenvalue at d and the remaining spectrum in the disk of radius d.
tending to zero in both predictions.
Take fixed c > 0, α = 1/(τ − 1) ∈ (1/2, 1), and
wi = c(n/i)α ,

ℓ=

n
X

wi ,

pij = min{1, wi wj /ℓ} (i ̸= j),

pii = 0.

(1)

i=1

Choose edges independently on unordered pairs. This is the convention of Bhamidi, Dhara and
van der Hofstad [2, (2.3), Assumption 2.1]. The weight tail has exponent τ − 1. The degree law
is the corresponding mixed Poisson law in the limit, as verified below. The cap is essential here.
A structural cutoff on the weights that prevents saturation defines a separate question.
Write
g = (c2 n2α /ℓ)1/(2α) ,

L = log g,

b = α − 12 ,

M = 2 + b−1 ,

V = 4 + b−2 .

(2)

Thus ij ≤ g 2 gives a certain edge for distinct indices. All limits below are in probability unless
specified otherwise. Multiplicities are algebraic.
Theorem 1 (The two real edges). Order all eigenvalues by decreasing modulus. For any fixed
k, with probability tending to one the first k are simple and real. For 1 ≤ m ≤ k they satisfy
!

M V π 2 m2
λm
= (−1)m+1 M −
+ oP (L−2 ) .
g
8L2

(3)

c2
ζ(2α)n2α−1 .
µ

(4)

With µ = c/(1 − α),
g ∼ (c2 /µ)1/(2α) n1−1/(2α) ,
Consequently

p

de ∼

e with both ratios tending to zero.
de ≪ g ≪ d,

1


Power law random graphs

Nonbacktracking spectra

For 0 < x < M let ω(x) > 0 be the unique solution of
x = s(ω),

s(ξ) = p

α
.
(1/4 + ξ 2 )(b2 + ξ 2 )

(5)

Set ω(x) = 0 for x ≥ M .
Theorem 2 (Counting law). Let N+ (x) and N− (x) count real eigenvalues above xg and below
−xg, respectively. Let N (x) count all eigenvalues of modulus greater than xg. For each x > 0,
N+ (x) N− (x) N (x)
,
,
L
L
2L

p

−
→

ω(x)
.
π

There are also genuinely nonreal eigenvalues at this scale. Define f (y) = min(1, y −α ) for
y > 0 and on ℓ2 (N) form
Z ∞

Cij =

f (iy)f (jy) dy,
0

d=

2α
= M/2,
2α − 1

D = diag(d/i),

U = C − D.

(6)

Here i, j are positive integer labels. The imaginary unit is written i. The diagonal of U is zero.
Theorem 3 (Imaginary limits). The negative eigenvalues of U are −νj , where ν1 ≥ ν2 ≥ · · · > 0
and jνj → d. Away from the real axis the limiting spectrum of B/g consists precisely of
√
{ ±i νj : j ≥ 1 }.
More precisely, in each bounded domain with closure disjoint from R and boundary avoiding
these points, the count agrees with the limiting count with probability tending to one.
Example. At τ = 7/3 we have α = 3/4, g ≍ n1/3 and de ≍ n1/2 . The first two moduli
divided
by g approach six with respective deficits 15π 2 /L2 and 60π 2 /L2 to leading order. Above
p
72/5 g there are asymptotically L/(4π) positive eigenvalues, and as many negative ones in
the opposite ray. Also C1,16 = 9/16. The difference of the corresponding unit vectors gives
ν1 ≥ 9/16, so the largest limiting imaginary height is at least 3/4. Section 7 sharpens this to
the enclosure (24) for its square.
Context. Bordenave, Lelarge and Massoulié [3, Theorems 3 and 4] establish the sparse
random graph picture in homogeneous and block settings. Gulikers, Lelarge and Massoulié
[5] treat degree correction with bounded weights. Stephan and Massoulié [8, Theorem 2 and
Proposition 1] compare weighted nonbacktracking spectra to the mean and give a weighted
vertex reduction. Their parameter n max pij is n here and their path length bound does not
give a growing exploration. The degree term in the usual vertex reduction can itself be much
larger than g 2 .
Pastor Satorras and Castellano [7, (9), (10)] discuss the excess degree approximation and
the role of overlapping hubs. Martin, Rogers and Zanetti [6] study subleading real eigenvalues
in a model with a core and a periphery. The power of n in g is familiar from percolation [2].
The integral in (6) also occurs, after scaling, in the intensities of paths of length two in [2,
Definition 2.4 and (2.19)]. Our conclusions concern eigenvalues of the original graph. We make
no inference from a percolation threshold. Logarithmic spectral counts have classical precedents
for truncated Hankel matrices, for instance [4]. Here the logarithm comes from an interval of
degree scales on which the mean acts by convolution followed by reflection.

2


Power law random graphs

Nonbacktracking spectra

Strategy. We center the edge weights and control the vertex resolvent between two families of
test vectors. One represents the mean by Fourier inversion. The other absorbs random diagonal
and higher order terms. This yields a determinant with the correct zeros even for complex
arguments. Its leading terms are the identity, the scaled mean, and a diagonal correction. The
mean gives the counting law and the two real edges. Removing the diagonal of its limiting
square explains the imaginary spectrum.

2

Degrees and the mean

Integral comparison gives ℓ ∼ µn. Write mi = j pij . The fraction of wi lost to the cap and
the missing loop is at most
P
w1 + j≤g2 wj
= o(1)
ℓ
P

p

uniformly, since g 2 = o(n). Independence gives di /ℓ −
→ 1 by the variance bound 2ℓ. Also
P
2α
2
E (di − mi ) ≤ ℓ = o(n ). The Euclidean triangle inequality gives (4). The two strict
exponent gaps are (2α − 1)(1 − α)/(2α) and (2α − 1)2 /(2α).
For i/n bounded below, maxj pij = o(1) and the probability generating function of di is
exp(mi (z − 1) + o(1)) uniformly on the unit circle by expanding its product. Fourier inversion
and a Riemann sum, then removal of a vanishing fraction of labels, give limiting masses
P

Z 1

−α

e−cu

0

(cu−α )k
c1/α
du =
k!
αk!

Z ∞

e−v v k−1−1/α dv ∼

c

c1/α −τ
k
α

(k → ∞)

by Stirling’s formula. Empirical frequencies concentrate since two degree indicators share just
one Bernoulli variable and their covariance is bounded in absolute value by pij .
Use the full deterministic matrix Tij = g −1 f (ij/g 2 ) including its diagonal. With ui = i−1/2
and ri = log(i/g),
Tij = ui uj h(ri + rj ),
h(s) = emin(s/2,−bs) .
(7)
The Fourier transform with phase e−iξs is α/((1/2 − iξ)(b + iξ)). Its modulus is (5). The density
h/M has mean a = 1/b − 2 and variance V , by integration.
We use ∥·∥ for operator norm and ∥·∥F for Frobenius norm. Integral comparison in the
decreasing variable j gives
X
j

Tij uj ≤ M ui ,

X

Tij2 ≤ d/i,

∥T ∥ ≤ M,

∥T ∥2F = O(L).

(8)

j

Indeed the integrals on the positive half line are M ui and d/i. The norm bound follows by
the Schur test. In particular pij ≤ gui uj . All implicit constants may depend on c, α and fixed
compact parameter sets.

3

Centering before eliminating the edges

Let A be the adjacency matrix and W = A − P with P = (pij ). Write Dn = diag( j p2ij /g 2 ).
This matrix is bounded above by diag(d/i) and converges after extension by zeros to D in
Hilbert Schmidt norm. Indeed for fixed i the diagonal sum is a Riemann sum on (0, ∞) with
mesh g −2 , a missing term of size at most g −2 , and upper endpoint n/g 2 → ∞. The square
summable bound gives convergence.
P

Proposition 4 (Reduction). For any fixed R > 0, with probability tending to one there is an
analytic matrix on a neighborhood of |t| ≤ R of the form
Jn (t) = I − tT + t2 Dn + En (t),

sup ∥En (t)∥F ≤ g −1/5 .
|t|≤R

3

(9)


Power law random graphs

Nonbacktracking spectra

It is real symmetric on the real axis and Jn (0) = I. The zeros of its determinant in this disk,
with orders, are precisely g/λ for the nonzero eigenvalues λ of B satisfying |g/λ| ≤ R.

3.1

The weighted identity

Use all ordered pairs of distinct labels. For a symmetric matrix X with zero diagonal and
entries in [−1, 1], let BX have the same transition rule as B with weight Xjl on the new edge.
At X = A putting the missing edges last gives a block triangular matrix with the additional
diagonal block zero. For z = t/g define
HX (z) = I + diag

(X
j

z 2 Xij2
1 − z 2 Xij2

)

(

−

zXij
1 − z 2 Xij2

)

.

(10)

ij

P

Let (Sv)ij = vj , (Qy)i = j̸=i Xij yij and (Ry)ij = Xij yji , using R only in this subsection
for reversal. Then BX = SQ − R. Inverting the two by two blocks of I + zR gives HX =
I − zQ(I + zR)−1 S. Hence
det(I − zBX ) = det HX (z)

Y

(1 − z 2 Xij2 ),

(11)

i<j

HX (z)−1 = I + zQ(I − zBX )−1 S = I +

X

z k Sk (X).

(12)

k≥1

The series expansion holds near zero and throughout its disk of convergence. Here Sk (X)ij
sums products on walks of length k from i to j with no immediate reversal. These identities
follow by the determinant interchange formula and multiplication, respectively.

3.2

Two endpoint estimates

Put
vi = g −2

X

pij (Aij + pij ),

√
Z = diag( vi ).

j

Let F0 be any deterministic real matrix with n rows of lengths at most Kui for a fixed K, and
set F = [F0 , Z]. In particular E∥F ∥2F = O(log n).
Lemma 5. For fixed positive integers k, m,
m 2
E∥BW
∥F ≤ Cm n3 g m (1 + log n)2m+4 ,

E∥F

∗

Sk (W )F ∥2F ≤ Ck g k (1 + log n)2k+4 .

(13)
(14)

Consequently on any fixed disk in t, with probability tending to one HW (t/g) is invertible and
sup∥∆(t)∥F ≤ g −1/3 ,
t

∆(t) = F ∗ (HW (t/g)−1 − I)F.

(15)

Proof. Expand each square as pairs of walks. Group equal vertex labels into a pattern, of which
there are boundedly many at fixed lengths. An unmarked edge used once has zero expectation.
Each distinct edge used at least twice costs at most pij ≤ gui uj since |Wij | ≤ 1 and EWij2 ≤ pij .
A vertex appearing internally on either walk has at least two distinct incident edges, since
immediate reversal is forbidden. When summing a pattern, two factors ui at a vertex thus
suffice for a cost at most 1 + log n. We may drop distinctness after taking bounds.
For (13) the two walks of m weighted edges have common initial and terminal vertices. We
allow a factor n for each of those two labels and another n for the unweighted preceding vertex.
The number of distinct weighted edges is at most m.

4


Power law random graphs

Nonbacktracking spectra

For (14) the two starts and the two ends are each paired by an entry of F F ∗ . A deterministic
pairing costs at most K 2 ui uj . A random pairing identifies its two labels and supplies vi . Expand
each such factor as one mark at its base i, with an auxiliary other endpoint. The following
accounting keeps the dependence on the walks.
1. A marked edge absent from the walks, used by just one mark, may be summed out for
P
cost 2 j p2ij /g 2 ≤ 2du2i . If both marks use the same absent edge with the same base, its
P
summed cost is at most 4 j p3ij /g 4 ≤ 4du2i /g 2 . With different bases i, j the cost is at
most 4p3ij /g 4 ≤ 4ui uj /g 2 . For distinct absent edges independence holds even if they share
labels. The unrestricted auxiliary sums only enlarge these bounds.
2. Suppose q marks fall on walk edges. Choose their positions among the finitely many
distinct edges. For each such mark use Aij +pij ≤ 2 and pij /g 2 ≤ ui /g. The expectation of
the absolute walk factor on a marked edge costs at most 2pij , even for one use. Only these
edges can be singletons. Thus the number e of distinct walk edges satisfies 2e ≤ 2k + q,
and the total power of g is at most e − q ≤ k.
Every vertex of degree one in the union of the walks is an endpoint. The pairings just bounded
give at least one further ui there, including when both random pairings have the same base.
This proves (14) by summing the labels of at most 2k + 2 walk vertices.
For the uniform assertion take a slightly larger disk of radius R′ . Since g grows as a positive
power of n, choose a fixed m with g m /n28 → ∞. By (13) and Markov’s inequality, with
probability tending to one
sup ∥(zBW )m ∥ ≤ n−12 ,

|t|≤R′

max sup ∥(zBW )j ∥ ≤ n3 ,

0≤j<m |t|≤R′

∥F ∥2F ≤ (1 + log n)2 .

Indeed the expected squared norm of the block of length m is at most Cm,R′ n3 g −m (1+log n)2m+4 .
For the middle bound apply (13) separately to the finitely many positive j. Sum in blocks
of length m in (12). The geometric series of blocks converges. The vertex inverse exists by
(11) and the part of the sandwiched series with k > m has norm in Frobenius metric at most
2∥F ∥2F n2 n3 n−12 since ∥Q∥, ∥S∥ ≤ n. For 1 ≤ k ≤ m, (14) bounds the mean square of each
uniform term by Ok (g −k (1 + log n)2k+4 ) with R′ fixed. Markov’s inequality gives (15).

3.3

Factoring the difference

Proof of Proposition 4. For brevity put Y = HA (z) − HW (z). We show that
Y = F K(t)F ∗ ,

sup∥K(t)∥ = OR (1),
t

sup∥Y + tT − t2 Dn ∥F ≤ CR g −1/2

(16)

t

with probability tending to one. The matrix K will be analytic, zero at zero and real symmetric
for real t.
The off diagonal linear term is −tP/g. To factor T , use Fourier inversion in (7). In the real
b
Hilbert space of pairs of functions with measure |h(ξ)|
dξ/(2π) use the row vectors
ui (cos(ξri ), sin(ξri )).
b
The measure is finite by (5). For θ = arg h(ξ)
insert between the rows the multiplication matrix
!

cos θ − sin θ
.
− sin θ − cos θ
This gives T exactly. Compress to the span of the rows. To remove the diagonal add a block of
rows ui ei with diagonal multiplier −Tii /u2i of norm at most one by (7). Together these rows
P
give F0 as in Lemma 5. Also i Tii2 = O(1/g) by splitting at g.
5


Power law random graphs

Nonbacktracking spectra

The leading diagonal difference is
2 −2

t g

diag

(X

)

(2pij Aij − p2ij )

.

j

It factors through Z on both sides with bounded middle diagonal, and its difference from t2 Dn
has expected squared Frobenius norm bounded uniformly, even after taking the supremum, by
P
4R4 g −4 ij p3ij = OR (L/g 2 ). The diagonal remainder is bounded entrywise by CR vi /g 2 , and the
absolute row sums of the off diagonal remainder are at most CR vi /g. Indeed when Aij = 0 the
two remainders start with p4ij and p3ij , respectively, after removing powers of z. When Aij = 1
the differences cost OR (pij ) by bounded derivatives of the rational remainders for |z| ≤ 1/2.
Any such symmetric remainder with absolute row sums bounded by Cvi factors as ZK1 Z
√
with ∥K1 ∥ ≤ C by the Schur test using weights vi , omitting zero rows. The division is
P
P
independent of t. Its Frobenius norm is at most C vi . Since
vi = OP (L), the claimed
smallness follows for these remainders. Combining these bounds with the estimate for the
omitted diagonal of T gives (16).
Finally the determinant interchange formula gives
det HA
−1
= det(I + KF ∗ HW
F ) = det(I + K∆ + KF ∗ F ).
det HW
Factoring off I + K∆, invertible by (15), leaves the determinant of
Jn = I + F (I + K∆)−1 KF ∗ .
The edge product is nonzero since |z| < 1. The factor det HW is nonzero by (11) and Lemma
5. The middle matrix equals K(I + ∆K)−1 and is symmetric. The correction to I + Y in
Frobenius norm is OR (∥F ∥2F g −1/3 ). Using the bound on F from the lemma proves (9). The
construction on a larger disk also gives the same order of control on derivatives on a smaller
disk by Cauchy’s formula.

4

How many real eigenvalues survive?

Lemma 6. For either sign σ and fixed x > 0, the number of eigenvalues of σT above x, divided
by L, tends to ω(x)/π.
Proof. Set Ii = [ri , ri+1 ) with rn+1 = log((n + 1)/g) and li = |Ii |. Represent the matrix on
the normalized indicators of these cells in L2 (R) and extend it by zero on their orthogonal
complement. Its kernel differs in squared integral by O(1) from h(r+s) on the square of the union,
taken to be zero outside. Indeed on a cell pair the absolute error is at most C(1/i+1/j)h(ri +rj ),
by the Lipschitz bound on log h and ili = 1 + O(1/i). Now use (8). Shortening the interval to
R R∞
[−L, L] costs another O(1) in squared integral, since L∞ −L
h(r + s)2 ds dr < ∞ uniformly.
Periodize h with period 2L on the shortened square. This too costs O(1) in squared integral.
The extra terms are bounded by C exp(−b(2L − |r + s|)) and the measure in the sum coordinate
q is (2L − |q|) dq. The resulting operator interchanges the Fourier modes j and −j with
conjugate coefficients of modulus s(πj/L). It has eigenvalues ±s(πj/L) for j ≥ 1 and M once.
A perturbation bounded in Hilbert Schmidt norm has at most O(ε−2 ) singular values above ε.
Apply the variational principle with thresholds x ± ε and then let ε decrease to zero.
Proof of Theorem 2. It suffices to work on any deterministic sequence of successful events for
Proposition 4 on a disk larger than needed. For r > 0 the negative index of Jn (σr) divided by L
tends to ω(1/r)/π by Lemma 6, because ∥Dn ∥F = O(1). Starting with the identity, the negative
6


Power law random graphs

Nonbacktracking spectra

index can rise by at most the nullity at each singularity, which is at most the order of the
determinant zero by multilinearity. Thus each real ray has at least the required limiting count.
A possible singular endpoint costs nothing for the strict count since its negative directions
persist just before the endpoint.
To bound all zeros together let qn (r) count those in |t| < r. Jensen’s formula gives
Z R

qn (r)
0

dr
1
=
r
2π

Z 2π

log | det 2 Jn (Reiθ )| dθ,

det 2 (I + X) = det(I + X)e− tr X .

(17)

0

The trace term averages to zero. The same formula holds for I − tT . Their right sides differ by
at most o(L) in the direction of an upper bound for Jn . Here are details. For any matrix X,
log | det 2 (I + X)| ≤ ∥X∥2F /2 by the scalar inequality and triangularization. Off fixed small arcs
about the real axis put
Y = (I − tT )−1 (t2 Dn + En ).
The inverse norm is bounded by 1/| sin θ| by symmetry of T . Multiplication of the two regularized
√
determinants shows that the log difference is at most ∥Y ∥2F /2 + ∥tT ∥F ∥Y ∥F = O(1 + L) there.
On the omitted arcs of angular radius δ, the upper bound for Jn is OR (L). For the lower bound on
the reference integral, each eigenvalue y with |Ry| ≤ 1/2 costs at most CR y 2 pointwise by Taylor
expansion. There are OR (L) remaining eigenvalues and each term is at least log | sin θ| − RM .
The total loss is OR (Lδ(1 + | log δ|)). Let n tend to infinity and then δ to zero.
R
For I − tT , the left side in (17) divided by L tends to 0R 2ω(1/r) dr/(πr) by Lemma 6 and
(8). Fatou’s lemma and the real lower counts match this upper bound for Jn . The resulting
convergence of the integrals at every radius yields convergence of qn (R)/L to 2ω(1/R)/π by
monotonicity, squeezing on intervals on both sides of R. Subtraction gives both real counts. All
disk choices in this argument can be made inside one fixed larger disk for a given R.

5

The cost of a long wavelength

We need finer control than a bounded error in Hilbert Schmidt norm to distinguish the two real
−
edges. For σ ∈ {1, −1} let m+
j = 2j − 1 and mj = 2j, j ≥ 1.
Lemma 7. For any bounded sequence γn ≥ 0, the jth lowest eigenvalue of
L2 (M I − σT + γn Dn )
tends, for each fixed j, to M V π 2 (mσj )2 /8.
Proof. We give the compactness and energy arguments, including the boundary condition. For
P
real vectors v put ai = vi /ui and m′i = j h(ri + rj )/j. Then
E(v) = M ∥v∥2 − σv ∗ T v =

X

(M − m′i )vi2 +

i

1 X h(ri + rj )
(ai − σaj )2 .
2 i,j
ij

(18)

All terms are nonnegative. In fact
√
M − m′i ≥ min( i/g, 1).

(19)
√
In the decreasing integral comparison for h(ri + log(y/g))/y, the first cell (0, 1) alone loses i/g
if i ≤ g 2 . If i > g 2 , the integral up to g 2 /i is two and the value at one is at most one.

7


Power law random graphs

Nonbacktracking spectra

Compactness. Suppose ∥v∥ ≤ 1 and L2 E(v) is bounded. On Ii /L put FL (x) =
P
put it zero elsewhere. Its squared norm is i ili vi2 , with log 2 ≤ ili ≤ 1. Consider
AL (F ) = 12

Z

Z

|F (x) − σF (−x + s/L)|2 dx ds.

h(s)
R

√

L ai and

(20)

R

For F = FL , the contribution with both arguments inside the cells is bounded by a constant
times (18), since li ≤ 1/i and h varies by a bounded factor. The part with one argument outside
corresponds, for√r ∈ Ii , to integration of h(r + y) over y < −L or y > rn+1 . These integrals are
at most C min( i/g, 1) and C(n/g 2 )−b , respectively. By (19), L2 AL (FL ) is bounded. Also the
mass for x > 1 tends to zero by (19), including the possible cell straddling one.
By Plancherel, pairing opposite frequencies and bounding the cross term by the arithmetic
mean of the two squared moduli, we obtain
AL (F ) ≥

Z

(M − s(ξ/L))|Fb (ξ)|2

R

dξ
.
2π

Since M − s(y) ≥ c0 min(y 2 , 1) for some c0 > 0, the squared Fourier mass above frequency K
in absolute value is O(K −2 ) for L ≥ K. Together with spatial tightness this proves strong
subsequential compactness in L2 by the translation criterion. Any limit F belongs to H 1 (R)
by the same estimate on bounded frequencies and is supported on [−1, 1]. Thus it has zero
traces at both endpoints. Strong convergence and (20) give F (x) = σF (−x) by continuity of
translations. Moreover ∥v∥2 − ∥FL ∥22 → 0. For fixed i the cell shrinks to the left endpoint and
has vanishing mass by strong convergence, and ili → 1 as i → ∞. Polarization gives the same
conclusion for inner products.
Sharp lower bound. Fix 0 < δ < 1 and H > 0. On |x| < 1 − δ, |s| ≤ H both cell indices in
(20) tend uniformly to infinity. Thus the corresponding part of (20) is at most (1 + o(1))E(v)
by comparison cell by cell. In L2 ( dx h(s) ds) on this rectangle project
L(FL (x) − σFL (−x + s/L))
orthogonally off the functions independent of s. The projected functions converge weakly to
−σ(s − aH )F ′ (−x), where aH is the mean of s for the restricted weight. Indeed they are
bounded in norm. Against ϕ(x)ψ(s) with ϕ smooth of compact support in the open interval
R
and ψh = 0 on [−H, H], the first term vanishes. Change variable y = −x + s/L in the second
and expand L(ϕ(−y + s/L) − ϕ(−y)) to get sϕ′ (−y) uniformly. Strong convergence, integration
by parts and density prove the assertion. Lower semicontinuity, then H → ∞ and δ ↓ 0, give
MV
lim inf L E(v) ≥
2
2

Z 1

|F ′ (x)|2 dx.

(21)

−1

Matching trial vectors. Take a smooth real F supported compactly in (−1, 1) with F (x) =
σF (−x) and use
vi = (Li)−1/2 F ((ri − a/2)/L).
On the support the indices exceed g η and are less than g 2−η for some η > 0. The norm and the
quadratic form for T are Riemann sums for the norm squared and the reflected convolution
form of GL (x) = F (x − a/(2L)). In detail, use dr cells Ii , replace lengths by 1/i, and sample
at ri . On every cell touching the support the relative length error and the variation of log h
in each variable are O(g −η ) after decreasing η if needed. The sampled smooth function has
absolute variation O(g −η /L). The integration ranges have lengths O(L), so even the bound
O(Lg −η ) for the form errors suffices. Also v ∗ Dn v ≤ dg −η ∥v∥2 . After the shift, (20) is the
average with weight h(s)/2 of ∥F (·) − F (· − (s − a)/L)∥22 . The derivative bound for translations
gives dominated convergence after multiplication by L2 , with limit the right side of (21).
8


Power law random graphs

Nonbacktracking spectra

Variational conclusion. The Dirichlet eigenvalues on (−1, 1) are (mπ/2)2 for positive integers
m, with even eigenfunctions for odd m and odd eigenfunctions for even m. Approximate the
first j eigenfunctions of the required parity in H01 by smooth compactly supported functions of
that parity. The trial estimates apply to their span by polarization, giving the upper bound.
For the lower bound take the first j orthonormal eigenvectors along a subsequence realizing the
lower limit. Nonnegativity of the diagonal term and the upper bound ensure compactness for
all j vectors. Their limits are orthonormal. Apply (21) to any fixed unit combination and use
the variational principle on the limiting span.
√
Proof of Theorem 1. Choose r0 strictly between 1/M and 1/ d. Work on the event of
Proposition 4 on a larger disk. For any complex unit vector v and 0 < |t| ≤ r0 ,
v ∗ Jn (t)v/t = 1/t − v ∗ T v + tv ∗ Dn v + ev (t),

ev (t) = v ∗ En (t)v/t.

The removable last term is real on the real axis and has derivative uniformly o(1) by Cauchy’s
formula. For nonreal t the imaginary part divided by Im t is at most −r0−2 + d + o(1) < 0, using
integration along a vertical segment. Hence all zeros here are real.
For each sign put y = 1/|t|. The matrices
yJn (σ/y) = yI − σT + Dn /y + yEn (σ/y)
increase strictly in quadratic form for y ≥ 1/r0 by the same derivative estimate, since dr02 < 1.
A singularity has order equal to its nullity. Indeed splitting off the invertible block at the
crossing gives a Schur complement with positive definite first derivative on the kernel. For fixed
real q take y = M − q/L2 . By Lemma 7, the jth lowest eigenvalue multiplied by L2 tends
to M V π 2 (mσj )2 /8 − q, since L2 g −1/5 → 0. Bracketing each of the first finitely many distinct
critical values with q on either side now gives exactly one crossing there. The matrices are
positive for sufficiently large y. Interlacing the two lists of distinct limiting deficits gives (3),
including simplicity and modulus order. The degree assertion was proved in Section 2.

6

The spectrum seen from the hubs

Take T and Dn to act on ℓ2 (N) by zero extension. For i ≤ j, integration at the two break points
gives
!
α
iα−1 j −α 1
Cij =
−
.
(22)
1 − α 2α − 1
j
In particular Cii = d/i.
Lemma 8. We have T → 0 weakly and T 2 → C strongly, where 0 ≤ C ≤ M 2 I. If λ ∈ C \ R,
then
(λI − T )−1 −→ λ(λ2 I − C)−1
in matrix elements, locally uniformly there.
Proof. The entries of T tend to zero and the norms are bounded. The entries of T 2 converge to
Cij by decreasing Riemann sums with step g −2 and endpoint n/g 2 → ∞. They are bounded
by Cij . The limiting positive form is bounded by M 2 on finite sequences. Each column is
square summable, so domination gives strong convergence first on those sequences and then
everywhere. Even powers thus converge strongly to powers of C and odd powers weakly to zero.
Polynomial approximation of (λ − x)−1 on [−M, M ] gives the assertion by taking the even part.
Uniformity follows from the resolvent bound and identity on compact sets.

9


Power law random graphs

Nonbacktracking spectra

Proof of Theorem 3. First consider U . It is a compact perturbation of a nonnegative operator,
so strictly negative spectrum consists of isolated eigenvalues of finite multiplicity with possible
accumulation only at zero. By U ≥ −D the jth negative magnitude, if present, is at most d/j.
To obtain the reverse asymptotic, compress to the first m labels. The trace of the compression
of C is of order log m, so a trace estimate at threshold 1/m alone would be insufficient.
Fix 0 < δ < 1 and restrict further to δm ≤ i ≤ m. Homogeneity gives Cij = m−1 C(i/m, j/m)
using the continuous formula (22) with symmetry. In its Gram representation (6), the continuous
family f (x ·), δ ≤ x ≤ 1, is compact in L2 (0, ∞) by dominated convergence. Project onto a
fixed finite dimensional span so that all squared residual norms are below ε2 . The compressed
C splits into a bounded rank part and a positive residual with trace at most ε2 . At most εm
residual eigenvalues exceed ε/m. On a subspace of dimension at least (1 − δ − ε)m − Oδ,ε (1)
the form of U is therefore at most −(d − ε)/m on unit vectors. Taking m just large enough for
this dimension to exceed j and then letting δ, ε decrease to zero proves jνj → d.
Now fix a compact set away from the real axis, enlarging it slightly when needed. Use
t = 1/λ and multiply (9) by λ. The matrix
An (λ) = λI − T + λEn (1/λ)
is uniformly invertible there for large n, on the event of the reduction. Extend by λI on the
complement. The determinant zeros in question are precisely those of the following finite
perturbation of the identity
I + λ−1 Dn1/2 An (λ)−1 Dn1/2 −→ I + D1/2 (λ2 I − C)−1 D1/2 .

(23)

The convergence is locally uniform in operator norm. Indeed the resolvent error tends uniformly
to zero, and the two diagonal factors can be cut at a fixed rank with norm error tending uniformly
to zero with that rank. Use Lemma 8 on each fixed block. The determinant interchange used
on the left preserves all zero orders.
For clarity we justify the multiplicity argument without an infinite determinant. Write
X = λ2 I − C. The operator on the right is invertible exactly when X + D = λ2 I − U is
√
invertible, by eliminating the two factors. At a singular point λ0 = ±i νj the kernels have
the same dimension, via v 7→ X −1 D1/2 v with inverse w 7→ −D1/2 w. The right side at λ0 is
self adjoint and differs from the identity by a compact operator. Split off its kernel. The
complementary block stays invertible on a small disk and for all large finite approximations by
norm convergence. The limiting Schur complement vanishes at the center and its derivative is
the compression of
−2λ0 D1/2 (λ20 I − C)−2 D1/2 ,
invertible on the kernel by injectivity of D1/2 . Its finite determinant thus has zero order the
kernel dimension. For the approximants this block computation can be made in the finite
span of the kernel and the first n coordinates, with identity on the orthogonal complement.
Uniform convergence and Rouché’s theorem give the same count in the disk. Off these disks the
compact remainder of the chosen region has uniformly invertible limit. This proves the claimed
convergence.

7

An integer certificate for the first imaginary pair

Here we give a reproducible enclosure at α = 3/4. It is independent of the limiting arguments
above. In this case U off its diagonal has entries 6i−1/4 j −3/4 − 3/j for i < j. We obtain
2.22659 < ν1 < 2.22665.

10

(24)


Power law random graphs

Nonbacktracking spectra

Since −U ≤ D and d = 3, there is at most one eigenvalue above 3/2. In particular the limiting
pair from (24) is simple.
Put N = 16384, t = 2226595724/109 and take the integer vector x specified below, zero
P
P
beyond N . Put H = x2i and l = |xi |. The two checks, with r = (U + tI)x, are
H −1

X

ri2 < 10−18 ,

H −1

i≤N

X

ri2 < 375/107 .

(25)

i>N

Hence the Rayleigh quotient q of −U is within 10−9 of t, since only the head contributes to
the inner product. The spectral variance is at most ∥r∥2 /H. On the spectrum the polynomial
(ν1 − y)(y − 3/2) is nonpositive, so the variance is at least (ν1 − q)(q − 3/2). Using q − 3/2 > 7/10
gives (24).
Verification recipe. Write a ÷ b = ⌊a/b⌋ and Ri (G) = ⌊Gi−1/4 ⌋, determined by iRi4 ≤ G4 <
i(Ri + 1)4 . Use G = 1030 and set Pi = Ri (G), Qi = Ri3 (G), Fi = G ÷ i. Form the symmetric
integer matrix K with zero diagonal and Kij = 6Pi Qj − 3GFj for i < j. Its scaled entries
P
approximate U within 15/G by the product rule for errors. Put A = 6(| Pi xi | + l)/G and
P
B = 3| xi |. The following rational upper bounds for the left sides in (25) pass the two strict
tests, respectively.
2
2
i≤N (|(Kx)i /G + txi | + 15l/G)

P

H

,

4A2 /128 + 2B 2 /N
.
H

For the second, |rj | ≤ Aj −3/4 + B/j beyond N .

Square using (a + b)2 ≤ 2(a2 + b2 ) and
sum by integral comparison. For the first one can use prefix sums of Pi xi , xi and suffix sums
of Qi xi , Fi xi , excluding the current index. This makes the check linear in N in arithmetic
operations.
Vector recipe. The following recurrence serves only to specify integers. It came from solving
for two initial suffix sums in the approximate eigenvector equation with first coordinate fixed.
No accuracy assumption on that solve enters the bounds. Start S = 1060 , u = q0 = S, x1 = 1018
and
a = −603467132694712346078719087556064420550294370000371194573311,
b0 = −464735690665483273981191541064003516480173307181461310604030.
For i = 2, . . . , N , put p = Ri (S), s = Ri3 (S) and compute
h = 3((q0 ÷ i) + b0 ) − 6((us + ap) ÷ S),
v = (hS) ÷ (tS − ((3S) ÷ i)),

xi = (1018 v) ÷ S,

(u, q0 , a, b0 ) ← (u + ((vp) ÷ S), q0 + v, a − ((vs) ÷ S), b0 − (v ÷ i)).
For replication, l = 3473382431919534670 and H = 1423930772800946801698672106221501204.
The accompanying integer implementation is in hub.py.

8

Extent of the conclusion

The real eigenvalues alone contradict both scales of the AIM prediction. The imaginary limits
show why replacing the random graph by its mean throughout would miss a part of the spectrum.
In the square of the mean, returning to the same hub contributes d/i. For a walk of length two
that return is precisely an immediate reversal. The correction in (9) removes it. Theorems 2 and
3 concern
p fixed thresholds and fixed regions. They give no uniform count down to the smaller
e and they make no claim about the optimization problem mentioned alongside the
radius d,
question.
11


Power law random graphs

Nonbacktracking spectra

References
[1] American Institute of Mathematics. Connecting communities via the block model, Problem
5.1, Ramanujan graphs. San Jose workshop, May 2017.
[2] S. Bhamidi, S. Dhara and R. van der Hofstad. Multiscale genesis of a tiny giant for percolation
on scale free random graphs. Annals of Probability 53 (2025), 1331 to 1381.
[3] C. Bordenave, M. Lelarge and L. Massoulié. Nonbacktracking spectrum of random graphs,
community detection and nonregular Ramanujan graphs. arXiv 1501.06087.
[4] E. Fedele. The spectral density of Hankel operators with piecewise continuous symbols.
arXiv 1903.11572.
[5] L. Gulikers, M. Lelarge and L. Massoulié. Nonbacktracking spectrum of degree corrected
stochastic block models. arXiv 1609.02487.
[6] J. Martin, T. Rogers and L. Zanetti. Percolation and localisation. Subleading eigenvalues of
the nonbacktracking matrix. arXiv 2501.17774.
[7] R. Pastor Satorras and C. Castellano. The localization of nonbacktracking centrality in
networks and its physical consequences. arXiv 2005.03913.
[8] L. Stephan and L. Massoulié. Nonbacktracking spectra of weighted inhomogeneous random
graphs. arXiv 2004.07408, version 2.

12

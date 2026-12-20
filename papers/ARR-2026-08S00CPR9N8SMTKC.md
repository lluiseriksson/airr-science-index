# The entropy of a linear image under a dependence constraint

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-08S00CPR9N8SMTKC/](https://airr.science/papers/ARR-2026-08S00CPR9N8SMTKC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-08S00CPR9N8SMTKC/ARR-2026-08S00CPR9N8SMTKC-v1.pdf](https://airr.science/papers/ARR-2026-08S00CPR9N8SMTKC/ARR-2026-08S00CPR9N8SMTKC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-08S00CPR9N8SMTKC` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave76
- **AIRR-RATING-1.4 Screening:** 7.30/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202608s00cpr9n8smtkc.v1](https://n2t.net/ark:/77985/a1arr202608s00cpr9n8smtkc.v1)

## How to Cite

> Lluis Eriksson (2026). The entropy of a linear image under a dependence constraint. AIRR.SCIENCE, ARR-2026-08S00CPR9N8SMTKC (v1). https://airr.science/papers/ARR-2026-08S00CPR9N8SMTKC/

```bibtex
@article{arr_2026_08s00cpr9n8smtkc,
  author  = {Lluis Eriksson},
  title   = {{The entropy of a linear image under a dependence constraint}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-08S00CPR9N8SMTKC (v1)},
  url     = {https://airr.science/papers/ARR-2026-08S00CPR9N8SMTKC/},
}
```

## Abstract

How small can the entropy of a linear image be when the marginal entropies and total correlation of the input are prescribed? We give the exact minimum for every real matrix of full row rank, including when its entries act on vectors of any common dimension. A strictly convex optimization traces the answer until a possible linear tail. A test on a column basis detects that tail. For one real output a Gaussian minimizer can cease to exist, although the minimum is still attained. Fixing all input marginals to be standard Gaussian after rescaling preserves the infimum but can prevent attainment. We obtain the sharp bound uniform over matrices, characterize equality on the curved part, and compute the first correction at large dependence from the contact points of an ellipsoid in the kernel.

## Full Text

AIRR.SCIENCE · ARR-2026-08S00CPR9N8SMTKC v1 [Mathematics] 17 Dec 2026

The entropy of a linear image
under a dependence constraint
Lluis Eriksson
Abstract
How small can the entropy of a linear image be when the marginal entropies and total
correlation of the input are prescribed? We give the exact minimum for every real matrix of
full row rank, including when its entries act on vectors of any common dimension. A strictly
convex optimization traces the answer until a possible linear tail. A test on a column basis
detects that tail. For one real output a Gaussian minimizer can cease to exist, although the
minimum is still attained. Fixing all input marginals to be standard Gaussian after rescaling
preserves the infimum but can prevent attainment. We obtain the sharp bound uniform over
matrices, characterize equality on the curved part, and compute the first correction at large
dependence from the contact points of an ellipsoid in the kernel.

1

The question

Morin asked at the 2017 AIM workshop [1] whether the entropy comparison of Zamir and Feder [2]
survives dependence. The unrestricted comparison fails already for two standard normal marginals.
Correlation −ρ gives their sum variance 2(1 − ρ), arbitrarily close to zero. We determine what
remains of the comparison at every prescribed cost of dependence.
Write h for differential entropy in nats, γ = 12 log(2πe) and N (U ) = exp(2h(U )/k − 2γ) for
U ∈ Rk . Our normalization gives a scalar Gaussian its variance. Let X = (X1 , . . . , Xn ) have a
joint density with Xi ∈ Rd , finite marginal entropies and finite total correlation. Set
!

1 X
t(X) =
h(Xi ) − h(X) ,
d
i

q = exp(−2t),

t ≥ 0.

Here t(X) = D(PX ∥ i PXi )/d, and t is the allowed budget. For prescribed powers vi = N (Xi ) > 0
and an m × n matrix L of rank m ≥ 1, put
N

√
A = L diag( vi ),

√
Zi = Xi / vi ,

Y = LX = AZ.

All matrices act on blocks by tensoring with Id . Thus h(Zi ) = dγ and t(Z) = t(X). Define
gA (t) =

inf

t(Z)≤t, N (Zi )=1

G(AZ),

G(Y ) = d2 h(Y ) − 2mγ = m log N (Y ).

(1)

For example, the theorem gives the following sharp answer for two standard normal marginals.
With mutual information at most t, the smallest entropy power of their sum is
(

2 1−

p

1 − e−2t .
)

It remains the smallest even if only the two marginal entropies are prescribed. Unequal powers
introduce a second regime, shown in Figure 1.

1


2

The exact minimum

For a single output using just one input, gA (t) = log det(AAT ) for all t. If n = 1 only zero cost
is possible. Otherwise any cost is realized by correlating two Gaussian blocks with correlation
√
1 − q in each coordinate. Set t∗ = 0 in this case and exclude it from Theorem 1.
For a set I of m column indices let J = I c and write AI for the selected columns in increasing
order. Call I admissible if AI is invertible and
B = A−1
I AJ ,

si = 1 − ∥Bi,∗ ∥2 > 0

(1 ≤ i ≤ m).

The index i here labels a row of B. Empty rows have norm zero. Put t∗ = − 12
such an I, and t∗ = ∞ otherwise.

(2)
P

i log si if there is

Theorem 1. There is at most one admissible set. Write C = {C = C T ≻ 0 : Cii = 1},
G(C) = log det(ACAT ) and T (C) = − 21 log det C. Then
gA (0) = G(In ),
gA (t) = G(Cε )

(0 < t < t∗ ),

(3)

gA (t) = log det(AI ATI ) − 2t

(t∗ ≤ t < ∞).

(4)

In (3) the unique ε > 0 with T (Cε ) = t is used, where
Cε = arg min{G(C) + 2(1 + ε)T (C)}.
C∈C

(5)

The objective is strictly convex. The minimum in (1) is attained with t(Z) = t. The curve is
continuous, with derivative −2(1 + ε) on (3). It is strictly convex there. A Gaussian input suffices
everywhere except when m = d = 1 and 0 < t∗ < t, in which case every minimizer is non Gaussian.
If the row space is a coordinate space, (4) starts at zero. For the other row spaces the initial
√
loss is of order t. Corollary 9 gives the corresponding result for fixed Gaussian laws, including a
change in attainment.
Relation to entropy inequalities. Anantharam, Jog and Nair [3] treat linear images of
independent blocks. Aras and Courtade [4, Theorem 1 and Corollary 3] maximize over couplings
of given laws with correlation constraints. Their sum inequality has a positive correlation term.
Here a bound must hold for every feasible coupling. The dependent inequalities of Madiman,
Melbourne and Roberto [5] use a score correction or a positive dependence condition. Our bound
uses only the matrix, the input powers and one scalar cost.
Why the answer changes form. On the curve, penalizing total correlation produces a
Gaussian minimizer. As the penalty decreases to one, a different constraint can become exact.
Conditioning the output on the omitted inputs then gives the optimum. The basis test detects
precisely when equality in this conditioning step is possible at finite cost.

2


3

A supporting inequality

We first prove the lower bound on the curved part. Write λ = 1 + ε and Fε = G + 2λT . In
direction U = U T , let
K = C −1/2 U C −1/2 ,

R = (ACAT )−1/2 AC 1/2 .

Since RRT = Im , the second differential satisfies
Fε′′ (C)[U, U ] = λ∥K∥2F − ∥RKRT ∥2F ≥ ε∥K∥2F .

(6)

This holds on the whole positive cone. In C, tr C = n. In an orthonormal basis adapted to the row
space of A, the Schur complement of the row space compression of C is at most nIn−m . Hence
det(ACAT ) ≥ det(AAT ) det C / nn−m .
Consequently Fε diverges at the singular boundary. Its unique minimizer satisfies, for some
diagonal D = diag(di ),
λC −1 = AT (ACAT )−1 A + D,
In particular every di is positive, and
minimum for C ∈ C.

P

C 1/2 DC 1/2 = λIn − RT R.

(7)

di = λn − m by taking traces. Conversely (7) certifies the

Lemma 2. For this C and every normalized input,
G(AZ) + 2λt(Z) ≥ G(C) + 2λT (C).

(8)

A Gaussian with covariance C ⊗ Id gives equality.
Proof. Use the geometric Brascamp and Lieb inequality [6, Proposition 2.8] in entropy form
P
[7, Theorem 2.1]. For maps Bj with orthonormal rows and
cj BjT Bj = I, cj > 0, it gives
P
−1/2
h(W ) ≤ cj h(Bj W ). Apply it to W = C
Z with maps R and eTi C 1/2 and weights 1/λ and
di /λ, all maps extended by Id . The decomposition is exactly (7). Substitution gives
λ h(Z) − d2 log det C ≤ h(AZ) − d2 G(C) +
(

)

X

di h(Zi ).

i

This is (8). A standard Gaussian W gives equality by the trace identity.
No moment bound is needed. Indeed the product f = fj (Bj ·)cj of the marginal densities
to the indicated powers integrates to at most one. For the density p of W , E log+ (f /p) ≤ 1. All
log densities except possibly that of the output are integrable. Thus the output log density has
integrable positive part, and Jensen gives the stated bound even if output entropy is infinite.
Q

3


4

Which costs occur?

The minimizer varies analytically with ε > 0 by (6) and the implicit function theorem on the
affine space of fixed diagonal. Write P = AT (AAT )−1 A. First suppose P is not diagonal. With
a dot denoting differentiation in ε, stationarity on the space of symmetric directions with zero
diagonal gives
2Ṫ = −Fε′′ (C)[Ċ, Ċ] < 0,
Ġ = −2(1 + ε)Ṫ .
Indeed if Ċ = 0, the first differential of T vanishes on that space by differentiating stationarity.
This forces C −1 diagonal, hence C = In , contradicting (7). At the other end C → In as ε → ∞
by comparison with In , the boundary estimate above and Hadamard’s inequality. More precisely,
setting z = 1/λ in (7) and taking the entries off the diagonal gives
C = In − zK0 + O(z 2 ),

K0 = P − diag(Pii ),

T = 41 z 2 ∥K0 ∥2F + O(z 3 ).

(9)

The derivative in C of the off diagonal part of C −1 at In is minus the identity on the tangent
space. This proves the expansion there by implicit differentiation and the series for log det.
The finite endpoint. Put τ = limε↓0 T (Cε ). If finite, the determinant stays bounded away from
zero, so compactness gives a limit point C0 ≻ 0. Equation (7) at λ = 1 makes D diagonal of rank
r = n − m. With J its support, DC0 D = D at this limit since C 1/2 DC 1/2 is a projection. Thus
DJJ = Ir and (C0 )JJ = Ir . Orthogonality of the complementary projections gives AC0 D = 0.
Consequently the columns of C0 indexed by J form a kernel basis with restriction Ir on J. This
forces AI invertible for I = J c . In the order (I, J),
!

C0 =

BB T + S −B
,
−B T
Ir

S ≻ 0,

Sii = si .

(10)

This proves necessity of (2).
Conversely, an admissible set gives (10) with S = diag(si ). For any C ∈ C take temporarily
a scalar Gaussian input Z of covariance C. The map Z 7→ (AZ, ZJ ) has absolute determinant
| det AI |. Factoring the transformed determinant by the Schur complement gives
F0 (C) = log det(AI ATI ) − log det Cov(ZJ | AZ) ≥ log det(AI ATI ).
Indeed the conditional covariance has diagonal at most one. Equality requires the identity as
conditional covariance, hence CJJ = Ir and ZJ independent of AZ. This is exactly (10). For any
such matrix (7) at λ = 1 has DJJ = Ir with remaining entries zero, by factoring the Gaussian
density into the densities of ZJ and AZ. Thus two admissible sets must coincide, since each forces
this same diagonal at any minimizer of F0 .
Comparison in Fε = F0 + 2εT with the diagonal choice of S gives T (Cε ) ≤ t∗ . At the resulting
Q
finite limit, det C0 = det S ≤ i si by Hadamard. This gives τ ≥ t∗ and proves equality.

4


5

Attainment and the change of regime

For 0 < t < τ apply Lemma 2 with T (Cε ) = t. At t = 0 let ε → ∞, using λT → 0 from (9). If
P is diagonal, the row space is a coordinate space, Cε = In by (7), and (2) holds with B = 0.
The endpoint argument still applies, with τ = t∗ = 0. At a finite positive endpoint, (10) and
Q
det S = si give continuity. On the curved part the derivative follows from the preceding page,
tending to −2 at a finite positive endpoint.
For an admissible I, put U = ZI + BZJ . The change of variables (ZI , ZJ ) 7→ (U, ZJ ) has unit
determinant. Hence
X
h(U ) ≥ h(Z) −
h(Zj ) = mdγ − dt(Z).
(11)
j∈J

Equality for finite output entropy means precisely that U and all individual Zj , j ∈ J, are mutually
independent. This follows by relative entropy with respect to the product. Since AZ = AI U , this
proves the lower bound in (4) and characterizes equality there with exhaustion of the budget.
At least two output blocks. For t ≥ t∗ choose ZJ independent standard Gaussian blocks
and independently U Gaussian with covariance S ⊗ Id , Sii = si and det S = q. One pair with
p
Q
correlation 1 − q/ si and the remaining coordinates independent suffice. Then ZI = U − BZJ
has the required individual powers. The joint entropy gives t(Z) = t.
One output block. Write b = ∥B∥2 ∈ (0, 1), so q ≤ 1 − b. Keep ZJ as above. For d ≥ 2 choose
U Gaussian with covariance
V = q diag(a, 1/a, 1, . . . , 1),

a ≥ 1.

Then det V = q d and det(V + bId ) starts at (q + b)d ≤ 1 and tends to infinity. Choose a giving
determinant one.
For d = 1 a Gaussian U of variance q works at q = 1 − b. Below it no joint Gaussian can attain
the bound. Indeed (11) forces independence, and the variance of ZI would be q + b < 1. Instead
let H be a standard normal and D uniform on M distinct integers, independent of each other and
of ZJ . Put
√
Ua = ca (H + aD), ca = q exp{γ − h(H + aD)},
a ≥ 0.
Then N (Ua ) = q. At zero N (Ua − BZJ ) = q + b and its limit at infinity is q + M 2 b. Choose M
large and interpolate. For both mixtures, nearest center decoding has error tending to zero since
√
√
q/M ≤ ca ≤ q. Thus the information about D tends to log M by Fano’s inequality, proving
the limits. Entropies are continuous on compact parameter intervals by Gaussian tail domination.
This completes Theorem 1.

5


6

Rigidity on the curved part

The support certificate also determines the input laws. We use a rotation with an auxiliary
Gaussian, working directly with densities to avoid moment assumptions.
Theorem 3. Fix 0 < t < t∗ . Join i and j for i ̸= j if Cij ̸= 0 in C = Cε at cost t. Equality in (1)
holds exactly for the following inputs, up to translation. The graph components are independent.
Singletons are arbitrary with power one. On each component E of size at least two the law is
Gaussian with covariance CEE ⊗ VE , where VE ≻ 0 and det VE = 1.
Proof. Equality forces t(Z) = t and equality in Lemma 2. Use its maps Bj and weights cj . With
W = C −1/2 Z and densities p of W and pj of Bj W , equality in the Jensen argument gives
p(x) =

Y

pj (Bj x)cj

almost everywhere.

j

√
The same factorization holds for an independent standard Gaussian H. Set U = (W + H)/ 2
√
and V = (W − H)/ 2. Rotating both factorizations together gives the joint density of (U, V ) as
the corresponding product of joint densities of (Bj U, Bj V ). Write a, aj for the densities of U, Bj U ,
and kj (· | Bj u) for the conditional density of Bj V given Bj U = Bj u. Integration in v gives
a(u) =

Y
j

aj (Bj u)

cj

Z Y

kj (Bj v | Bj u)cj dv ≤

j

Y

aj (Bj u)cj .

j

The integral is at most one by the geometric inequality. So is the integral of the right side in u,
hence equality holds almost everywhere.
For almost every u the product inside the integral is the conditional density of V given U = u.
Its Bj marginal must be kj . Indeed multiply kj by 1 + δf for bounded f of mean zero under
kj . The integral remains at most one for both signs of small δ, so differentiation gives zero
expectation of f (Bj v) under the product. Thus the conditional mean of Bj V depends only on
Bj U . These fiber means are finite by Gaussian damping, even without global moments. Gaussian
differentiation gives ∇ log a(u) = E[V | U = u] − u. Thus Bj ∇ log a is constant along the fibers of
Bj , first almost everywhere, then everywhere by continuity and positivity of a. Indeed use Fubini
in orthogonal fiber coordinates and then density of the good base points. The symmetric Hessian
of log a therefore commutes with every BjT Bj .
For a coordinate map its row space is bi ⊗ Rd , bi = C 1/2 ei . On this space the Hessian acts as
a symmetric matrix Mi on the second factor. Symmetry gives Cij (Mi − Mj ) = 0. Since the bi
are a basis, the Hessian splits over components and equals I|E| ⊗ ME on each. In orthonormal
coordinates there, mixed block derivatives vanish. The diagonal blocks each depend only on their
own variable, so identical blocks on a component of size at least two are constant. Integration and
normalizability give independent components and Gaussian laws on the larger ones.
Removing the independent Gaussian by characteristic functions preserves this factorization and
Gaussian form. Transforming back gives the claimed covariance, with determinant normalization
from the marginals. Conversely RT R splits over the same components by (7). Its restriction on a
singleton is zero or one before tensoring. Orthogonal output coordinates thus separate components.
Gaussian blocks of determinant one in the second factor preserve the comparison entropies, and
singletons contribute their prescribed entropy or nothing. Hence equality follows.

6


7

The sharp bound uniform over matrices

For 1 ≤ m < n write r = n − m. For t > 0 define 0 < x < 1 < y by
xm y r = e−2t .

mx + ry = n,

(12)

The product increases strictly with x on (0, 1) after substitution. Define P = AT (AAT )−1 A and
pi = Pii .
Theorem 4. Every full row rank A satisfies
gA (t) ≥ log det(AAT ) + m log x +

x(y − x) X
(pi − m/n)2 .
2n2
i

(13)

In particular the best universal factor multiplying the independent lower bound on N (Y ) is x. A
matrix realizes that factor exactly when its row projection has constant diagonal.
Proof. Set ε = x/(y − x) and C ′ = xP + y(In − P ). This matrix has trace n and T (C ′ ) = t. Direct
substitution gives
AT (AC ′ AT )−1 A − (1 + ε)(C ′ )−1 = −In /(y − x).
Thus C ′ is stationary under fixed trace. On the segment from C ′ to Cε all eigenvalues are at most
n, so (6) gives
ε
Fε (Cε ) ≥ Fε (C ′ ) + 2 ∥Cε − C ′ ∥2F .
2n
The diagonal of Cε − C ′ has entries (y − x)(pi − m/n), while AC ′ AT = xAAT . Retain the diagonal
terms and apply (8), which holds for any ε even outside the curved regime. This proves (13).
When pi = m/n, C ′ itself belongs to C and gives Gaussian equality. Such projections exist in
every pair of dimensions. Start with a diagonal projection of rank m and rotate two coordinates
on opposite sides of the target until one diagonal entry equals m/n. Freeze it and repeat among
the rest, using preservation of trace.
The cost of weak dependence. For a fixed matrix with K0 =
̸ 0, (9) and the derivative of G
at In give
s
X √
T
gA (t) = log det(AA ) − 2 m −
p2i t + O(t).
(14)
i

P
Indeed tr(P K0 ) = ∥K0 ∥2F = m − p2i . The same constant diagonal projections maximize the

initial loss and the loss at every positive cost, measured relative to G(In ). When K0 = 0 the exact
loss in log determinant units is 2t for m ≥ 2 and zero for m = 1. The last case was set aside in
Section 2. Lemma 2 and its proof still apply to this case, with Cε = In .

7


8

The ellipsoid in the kernel

There is a second way to compute the curve. It also explains why the approach to a linear
asymptote can have different exponential rates. Assume 1 ≤ m < n and let U be any matrix
whose r = n − m columns form a basis of ker A. Write uTi for its rows, Pi = ui uTi and
σi (H) = 1 − tr(Pi H),

KA =

det(AAT )
.
det(U T U )

Choose the basis so that Ir maximizes log det H over H ≻ 0 with all σi (H) ≥ 0. This normalization
is always possible. The positive semidefinite closure is bounded since U T U ≻ 0, and contains
small multiples of the identity in its interior. The unique optimum is positive definite by the
determinant objective. Multiply the original basis on the right by its positive square root. In
these coordinates the ellipsoid U {z : ∥z∥ ≤ 1} has greatest volume among centered ellipsoids in
the kernel section of the unit cube.
Lemma 5. For ε > 0 maximize
log det H + ε

X

log σi (H)

i

on the strict interior. Write H = Hε for the optimizer, di = ε/σi (H) and D = diag(di ). Then
H −1 = U T DU,
det Cε = (1 + ε)r ε−r

Cε = εD−1 + U HU T ,
Y

σi (H),

(15)
(16)

i

G(Cε ) + 2T (Cε ) = log KA − log det H − r log(1 + ε).

(17)

Proof. Existence and uniqueness follow by divergence at the boundary and strict concavity.
Differentiation gives the first identity. The proposed C has diagonal one. Conjugating it by D1/2
gives εIn + Q, where Q is the orthogonal projection onto the columns of D1/2 U . Also
D−1/2 AT (AD−1 AT )−1 AD−1/2 = In − Q.
The two eigenvalues ε and 1 + ε now give (7) since ACAT = εAD−1 AT . Taking determinants
gives (16). Finally
det(AD−1 AT ) = KA det(U T DU )/ det D.
To see this use the orthogonal basis with frames AT (AAT )−1/2 and U (U T U )−1/2 . The determinant
of the leading block of the inverse is that of the complementary block divided by the full determinant,
by the Schur complement. This proves (17).
In particular the entries di are precisely those in (7). Normalizing the basis is unnecessary for
the three identities.

8


9

Contact points and the first correction

Use the normalized U . A contact is a row of norm one. The multiplier condition for the ellipsoid is
X

ai ≥ 0.

ai Pi = Ir ,

(18)

contacts i

This follows by the first order condition with linear constraints, or by separating Ir from the cone
of active normals. A separating direction would increase the objective while preserving feasibility
for a short interval.
Let S consist of contacts which can have positive weight in at least one representation (18).
Let W contain the remaining contacts, and F the rows of norm less than one. Put
k = |S|,

w = |W |,

L = {V = V T : tr(Pi V ) = 0 (i ∈ S)}.

κ = k − r + w/2,

We have k ≥ r. By averaging there is a representation positive throughout S. Among these choose
P
α maximizing i∈S log ai . This choice is unique by strict concavity and compactness of the closed
P
feasible set, since ai = r. Define V∗ to be the maximizer on L of
X

log tr(Pi V ) − 21 ∥V ∥2F ,

tr(Pi V ) > 0

(i ∈ W ).

(19)

i∈W

For W empty take V∗ = 0. Otherwise the projected normals of W in L have convex hull avoiding
zero. Indeed any convex combination in the span of the S normals could be added with small
positive coefficient to (18), compensating on S, contrary to the definition of W . Strict separation
now gives a feasible direction. The quadratic term at infinity and logarithms at the boundary give
a unique maximizer.
Theorem 6. Put

2 Q
i∈F (1 − ∥ui ∥ ) i∈W tr(Pi V∗ )

Q

M=

Q

i∈S αi

.

If κ = 0 then t∗ = − 12 log M and gA (t) = log KA − 2t for t ≥ t∗ . If κ > 0 then t∗ = ∞ and
gA (t) = log KA − 2t + κ e−2t /M
(

)1/κ

(1 + o(1))

(t → ∞).

(20)

Here the single coordinate exception from Section 2 remains excluded.
In particular a contact that cannot carry weight contributes exactly half as much to the
exponent parameter as an additional contact in S. The reason is visible in (16). The slacks on
√
S are of order ε, those on W of order ε, and the others approach positive limits. Establishing
these orders with their constants is the main step of the proof.

9


Proof of Theorem 6
Let H = Hε , E = Ir − H, σi = σi (H), and let ⟨·, ·⟩ denote the trace inner product. All limits
below are as ε ↓ 0. The key estimate is
0≤

X

αi σi + tr(E 2 H −1 ) = tr(H −1 E) =

X

(

)

di σi − σi (Ir ) ≤ nε.

(21)

i

i∈S

P

The first equality uses tr E = i∈S αi σi from (18), and the second uses (15). Since H is bounded,
√
E = O( ε). Moreover σi = O(ε) on S, so those di are bounded below by a positive constant. All
di are bounded above since their sum is r + nε. On F they are O(ε).
Weak contacts. Take any V ∈ L feasible in (19). Since tr V = 0, pairing (15) with V yields
X

di ⟨Pi , V ⟩ = ⟨H −1 − Ir , V ⟩ −

i∈W

X

√
di ⟨Pi , V ⟩ = O( ε).

i∈F

√
√
Thus on W each di = O( ε), and σi / ε is bounded below away from zero. Along any convergent
√
subsequence of E/ ε its limit V0 lies in L and is strictly feasible. Pair (15) with arbitrary V ∈ L,
√
divide by ε after subtracting the identity, and use H −1 − Ir = E + O(ε). It follows that
⟨V0 , V ⟩ =

X ⟨Pi , V ⟩
i∈W

⟨Pi , V0 ⟩

.

This is stationarity for (19), so the full limit is V∗ . Taking V = V∗ gives ∥V∗ ∥2F = w.
Positive multipliers. Any subsequential limit of (di )i∈S represents Ir by (15). For any relation
P
i∈S zi Pi = 0 we have
X
X
zi /di = ε−1
zi ⟨Pi , E⟩ = 0.
i∈S

i∈S

The positive limit therefore satisfies the stationarity condition for the log product, and di → αi
on S.
Substitution. Equation (16) gives det Cε ∼ M εκ . In detail, the factors on S contribute
Q
Q
εk / i∈S αi to leading order, those on W give εw/2 i∈W ⟨Pi , V∗ ⟩, and the rest converge to the
P
remaining factors of M . Also tr E = ε i∈S αi /di ∼ kε. Consequently
− log det H − r log(1 + ε) = tr E + 21 tr E 2 − rε + o(ε) = κε + o(ε).
Apply (17). For κ > 0 invert the determinant asymptotic. For κ = 0 take the limit at t∗ and use
(4). This proves both alternatives.
□

10


10

Two inputs and a repeated signal

For two inputs the budget is mutual information per coordinate. Let a2 = N (X1 ) ≥ b2 = N (X2 ) >
√
0 with a, b > 0, and ρ = 1 − q. The exact minimum of N (X1 + X2 ) for I(X1 ; X2 ) ≤ dt is
⎧
⎨a2 + b2 − 2abρ,

ρ ≤ b/a,

⎩a2 q,

ρ ≥ b/a.

(22)

Indeed, for A = (a, b) the test gives q∗ = 1 − b2 /a2 if a > b. For a = b there is no admissible basis.
On the curved part the minimizing correlation has magnitude ρ and negative sign by minimization
of the variance. In dimension one, among joint Gaussians this variance is minimal for every ρ, even
beyond the curve. The two expressions differ by (b − aρ)2 . In particular the Gaussian expression
with a negative correlation term cannot be used throughout the interval.
output power

5
4

Gaussian minimum
unrestricted minimum
ρ = b/a

0

ρ
1/2

1

Figure 1. Scalar inputs with a = 1 and b = 1/2. The two minima coincide up to the marked point.

The noise examples in the question. For independent full dimensional X, Z of the same
dimension, allowing dependent entries within each vector leaves the usual vector entropy power
inequality N (X + Z) ≥ N (X) + N (Z) sharp by proportional Gaussian covariances. With arbitrary
dependence between vectors and fixed positive powers the infimum is zero by (22).
For the singular signal (S, S) with scalar S independent of planar noise Z, rotate the observation
√
√
to ( 2S + Z+ , Z− ), where Z± = (Z1 ± Z2 )/ 2. Applying the scalar entropy power inequality
conditionally and Jensen to u 7→ log(c + eu ) gives
N ((S, S) + Z)2 ≥ N (Z)2 + 2N (S)N (Z− ).

(23)

Here the marginal, joint and conditional entropies used are finite. Independent Gaussian
coordinates in the rotated basis and an independent Gaussian S attain equality for every prescribed
triple of positive powers on the right. Thus the optimal bound from N (S) and N (Z) alone is
N (Z), approached with N (Z− ) ↓ 0. The lower bound also follows directly by conditioning on the
√
signal. With unrestricted dependence the infimum is zero. For Gaussian S take Z+ = − 2S + H,
where H is independent Gaussian of variance δ, and Z− an independent Gaussian of variance
N (Z)2 /(2N (S) + δ). Let δ ↓ 0.

11


11

An exact curve with a weak contact

√
Take L = (1, 1, −1) and v = (1, 1, 2). In normalized coordinates A = (1, 1, − 2). A normalized
kernel basis has rows
√
(1, 0), (0, 1), (1, 1)/ 2.
The first two rows certify optimality of the unit disk by (18), and the off diagonal entry of (18)
forces the third weight to vanish. Thus k = r = 2, w = 1. The tangent maximizer has zero
√
√
diagonal and both off diagonal entries 1/ 2. We get KA = 2, M = 1/ 2 and κ = 1/2. The
prediction is
gA (t) = log(2q) + q 2 (1 + o(1)).
We can solve this example at every budget, independently of the asymptotic argument.
Proposition 7. For 0 < s < 1 let f = 1 + 2s − s2 . The entire curved part is given by
q=

sf 2
,
(1 + s)2

exp gA (t) =

2s(1 + 3s)
.
1+s

(24)

In particular q = 49/72 gives minimum power 5/3.
Proof. The first expression increases from zero to one since its derivative is f (1 − s)(1 + 6s +
3s2 )/(1 + s)3 . Consider the covariance in the original coordinates and its output variance
⎛

⎞

1
−p 1 − s
⎜
⎟
′
⎜
C = ⎝ −p
1
1 − s⎟
⎠,
1−s 1−s
2

p=

s(1 − s)
,
1+s

y = LC ′ LT .

The leading minors are positive since 0 < p < 1 and det C ′ /2 = (1 + p)(1 − p − (1 − s)2 ) = q. Also
y = 4s − 2p. To verify (7) before normalization put b = (1 − s)(1 + 3s), λ = f /b = 1 + 2s2 /b and
D′ = diag(1 + s, 1 + s, s)/b. The identities
⎛

C ′ LT
y

⎞

s
⎟
1 ⎜
⎜
⎟,
=
s
⎝
⎠
1 + 3s
−(1 + s)

C ′ D′ +

C ′ LT L
= λI3
y

√
follow by multiplication. Conjugating the inverse covariance equation by diag( vi ) gives (7) for
the normalized covariance. Lemma 2 proves (24). Finally,
y
s2 (1 + 4s − s2 )
−1=
.
2q
f2
Since q ∼ s as s ↓ 0, the leading correction agrees with (20).

12


12

Examples with several outputs

A rational construction for any row space. Given a full row rank L, let P = LT (LLT )−1 L.
For ε > 0 put λ = 1 + ε and choose input powers vi = λ − Pii . In the original coordinates
C ′ = λIn − P satisfies
LC ′ LT = εLLT ,

λ(C ′ )−1 = In + LT (LC ′ LT )−1 L.

Thus Lemma 2 certifies exp gA (t) = εm det(LLT ) at q = λn−m εm /
and
!
1 0 1 2
L=
.
0 1 1 −1

Q

i vi . For example, take ε = 1

We get v = (31, 28, 23, 20)/17, q = 83521/99820 and minimum output power
this recipe generally changes the prescribed powers when ε changes.

√

17. For a fixed L

A finite endpoint. Take A = (I2 B) where B has rows (1/2, 1/3) and (1/3, −1/2). Both slacks
are 23/36 and the line starts at q = 529/1296. In (10) choose S with those diagonal entries and
correlation 3/5. Then q = 529/2025 and the minimum power is 23/45.
Three types of rows in one kernel.
illustrate the three factors of M .
⎛

The following matrix and normalized kernel basis
⎞

−1 1 0 0 0
⎟
⎜
⎜
A = ⎝−3 0 −4 5 0⎟
⎠,
−3 0 0 0 5

!

UT =

1 1 0 3/5 3/5
.
0 0 1 4/5 0

The weights (1/2, 1/2, 1, 0, 0) certify the normalization. The first two weights sum to one and
maximize their product when equal. The fourth must vanish by the off diagonal equation, while
the last row has slack 16/25. In (19) the only variable is the common off diagonal entry z and the
objective is log(24z/25) − z 2 . Thus
KA = 625,

κ = 3/2,

M=

16 24
1536
√ 4=
√ .
25 25 2
625 2

The correction to log(625q) is asymptotic to 32 (q/M )2/3 .
Verification. All the preceding proofs are independent of software. The accompanying exact
computations check covariance certificates, including every full rank ternary matrix with two rows
and three columns in the rational construction at ε = 1/3. The Lean proofs cover algebraic steps
in (6) and (7), supporting line arithmetic and polynomial identities in Proposition 7. The entropy
and limit arguments are proved on paper.

13


13

Prescribing Gaussian marginals

One can fix the entire law of every input block to be standard Gaussian and still approach the
same minimum. We first prove a general result about the entropy visible in one linear image
while finitely many others are kept Gaussian. Manjunath and Parthasarathy [8, Corollary 2.3]
constructed non Gaussian densities with prescribed Gaussian projections. Here we prescribe the
exact relative entropy and ask how much can survive a specified projection.
Theorem 8. Let G have law µ = N (0, Σ) on RN , Σ ≻ 0. Let B1 , . . . , Bp be finitely many linear
maps and L a matrix of full row rank l ≥ 1. Suppose row L is contained in none of the row spaces
of the Bj . Fix η > 0. Among densities of X with the same mean and covariance as G, satisfying
law

Bj X = Bj G

(1 ≤ j ≤ p),

D(X∥G) = η,

we have
sup D(LX∥LG) = η,

inf h(LX) = h(LG) − η.

(25)

Both extrema are attained if and only if rank(Bj ΣLT ) < l for every j.
Here D denotes relative entropy of the indicated laws. If the row containment excluded in the
hypothesis holds, the output law is already fixed. The two formulas are equivalent by matching
moments, and data processing gives one direction.
Proof. We first prove sharpness. Include extra zero maps if needed so p ≥ 3. Choose a nonzero ℓ
in the row space of L, viewed as a column, outside the union of the prescribed row spaces. This
is possible since finitely many proper linear subspaces cannot cover a real vector space. Pick
vj ∈ ker Bj with ℓT vj = 1.
Let f be a positive smooth function of period one with mean one and 01 f log f > η. For
example, mix a constant of weight one half with a smooth bump of mass one half supported on an
interval of length δ modulo one. Jensen on the interval shows divergence of the integral as δ ↓ 0.
Choose a smooth periodic F with F (p) = f − 1 by successive integration, subtracting means at
every step.
R

Write ϕ for the density of µ. Let 0 ≤ χR ≤ 1 be smooth, supported on the ball of radius 2R
and one on the ball of radius R. Form the signed perturbation
(

)

uR,k (x) = k −p ∂v1 · · · ∂vp χR (x)ϕ(x)F (kℓT x) .

(26)

It integrates to zero against every polynomial of degree at most two and every smooth compactly
supported test function of Bj x. This follows by integration by parts, using the factor ∂vj for the
latter assertion. Thus adding any multiple preserves the required linear constraints.

14


For fixed R, the product rule and positivity of ϕ on the compact support give uniformly in x
uR,k /ϕ = χR (x) f (kℓT x) − 1 + OR (1/k).
(

)

Choose R → ∞ and then frequencies k = k(R) → ∞ so the uniform error tends to zero. The
likelihood ratios r = 1 + uR,k /ϕ eventually lie in a fixed compact subinterval of (0, ∞) and
∥r − f (kℓT ·)∥L1 (µ) → 0.
The same estimate holds for Eµ [r | LG], since the comparison function is measurable in the output.
This conditional expectation is the output likelihood ratio. The function z log z is Lipschitz on the
R
common compact interval enlarged to include 1. Thus both relative entropies tend to 01 f log f .
Indeed the periodic average follows by trigonometric approximation, since every nonconstant
Fourier mode averages to zero in the limit under a nondegenerate Gaussian.
For each sufficiently large R, interpolate ra = 1 + a(r − 1) with 0 ≤ a ≤ 1. By continuity some
a gives input divergence exactly η. Uniformly in a, the two likelihood ratios remain close in L1 (µ)
by the preceding estimates. The output divergence therefore tends to η. This proves (25).
Attainment. Equality in data processing forces the input likelihood ratio to be a function
of LG, by strict convexity of z log z. Thus the conditional kernel given the output remains the
Gaussian regression kernel. Put
Mj = Bj ΣLT (LΣLT )−1 .
In particular Bj X has the law of Mj LX plus independent Gaussian noise with the same covariance
as the regression residual for G. Its characteristic function and the prescribed marginal law force
Mj LX to have the law of Mj LG, since even a singular Gaussian has nonvanishing characteristic
function. If any Mj is injective this implies zero output divergence, impossible.
Conversely, when all ranks are deficient apply the already proved construction in the output
space to the Gaussian LG with the maps Mj and target map Il . Choose a resulting likelihood
ratio b with divergence exactly η. Tilt µ by b(LG). Then the output has this new law, and the
input has the same divergence. Gaussian regression of G on LG preserves the first two moments
of the input because the output moments were preserved. Each Bj law is unchanged by the same
regression and the prescribed Mj laws. This proves sufficiency.
An extreme case. Take n ≥ 3 standard Gaussian blocks and require that every proper
subcollection be independent. Their covariance is the identity. For m < n and a matrix A using
every input, (25) gives infimum G(In ) − 2t in the units of (1). Use the maps deleting one block
and η = dt. Some deletion leaves rank m since m independent columns suffice. Thus for every
t > 0 the infimum is strict for each individual law. An output omitting even one input has its
independent law.

15


Back to the matrix entropy problem
Corollary 9. Imposing Zi ∼ N (0, Id ) for every i leaves the infimum in (1) unchanged. With this
additional constraint the infimum fails to be attained precisely for m = 1 and 0 < t∗ < t, in every
block dimension.
Proof. The Gaussian constructions in Sections 2 to 5 already have the required marginals except
possibly on this part of the tail. There use the Gaussian law with covariance (10) at t∗ , tensored
with Id , and prescribe its individual block laws. The map A ⊗ Id uses at least two blocks, so
Theorem 8 applies with η = d(t − t∗ ). The new input entropy is lower by exactly η, hence its
cost is t, and the output entropy can drop arbitrarily close to η below the endpoint value. This
gives (4) as an infimum. Attainment would force independence in (11). Since ZI = U − BZJ
is standard Gaussian and BZJ is independent Gaussian noise of covariance bId , b = ∥B∥2 ,
division of characteristic functions forces U Gaussian of covariance (1 − b)Id . This gives cost t∗ , a
contradiction.
For instance, take two real Gaussian marginals of variances 4 and 1. For q < 3/4 the infimum
of the power of their sum is 4q, and no coupling realizes it. The joint Gaussian minimum is
√
5 − 4 1 − q. If only the two entropies are fixed, the mixture on page 5 realizes 4q.

References
[1] Y. Morin. Problem 2.4 in Entropy power inequalities, Section 2, Entropy Power Inequality
Extensions. American Institute of Mathematics, workshop of May 2017. AIM Problem Lists.
[2] R. Zamir and M. Feder. A generalization of the entropy power inequality with applications.
IEEE Transactions on Information Theory 39 (1993), 1723 to 1728.
[3] V. Anantharam, V. Jog and C. Nair. Unifying the Brascamp Lieb inequality and the entropy
power inequality. arXiv:1901.06619, version 2 (2021).
[4] E. Aras and T. A. Courtade. Entropy inequalities and Gaussian comparisons. arXiv:2206.14182
(2022).
[5] M. Madiman, J. Melbourne and C. Roberto. A quantitative entropy power inequality for
dependent random vectors. arXiv:2512.19002 (2025).
[6] J. Bennett, A. Carbery, M. Christ and T. Tao. The Brascamp Lieb inequalities. Finiteness,
structure and extremals. Geometric and Functional Analysis 17 (2008), 1343 to 1415.
[7] E. A. Carlen and D. Cordero Erausquin. Subadditivity of the entropy and its relation to
Brascamp Lieb type inequalities. Geometric and Functional Analysis 19 (2009), 373 to 405.
[8] B. G. Manjunath and K. R. Parthasarathy. A note on Gaussian distributions in Rn .
arXiv:1108.1647 (2011).

16

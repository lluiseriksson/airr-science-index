# Widths of Toral Nodal Arcs with and without Singular Points (Bourgain-Rudnick Conjecture 1)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5MTBHX7ZAT883S21/](https://airr.science/papers/ARR-2026-5MTBHX7ZAT883S21/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5MTBHX7ZAT883S21/ARR-2026-5MTBHX7ZAT883S21-v1.pdf](https://airr.science/papers/ARR-2026-5MTBHX7ZAT883S21/ARR-2026-5MTBHX7ZAT883S21-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5MTBHX7ZAT883S21` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Spectral Geometry and Harmonic Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P256, Spectral Geometry and Harmonic Analysis, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265mtbhx7zat883s21.v1](https://n2t.net/ark:/77985/a1arr20265mtbhx7zat883s21.v1)

## How to Cite

> Lluis Eriksson (2026). Widths of Toral Nodal Arcs with and without Singular Points (Bourgain-Rudnick Conjecture 1). AIRR.SCIENCE, ARR-2026-5MTBHX7ZAT883S21 (v1). https://airr.science/papers/ARR-2026-5MTBHX7ZAT883S21/

```bibtex
@article{arr_2026_5mtbhx7zat883s21,
  author  = {Lluis Eriksson},
  title   = {{Widths of Toral Nodal Arcs with and without Singular Points (Bourgain-Rudnick Conjecture 1)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5MTBHX7ZAT883S21 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5MTBHX7ZAT883S21/},
}
```

## Abstract

Let be the radius of a frequency circle on the standard flat two-torus. We prove the bound O_ (^-1/2+) for the width of every regular nodal arc in the sense of Bourgain and Rudnick. If the arc has no singular point, the exponent improves to -1+. More precisely, if the width exceeds (100N)^24/(2), an arc of length must contain at least 2 /(100N)^6 singular points, where N is the multiplicity. For the supremum of nonsingular widths D at that level, we prove (1+ D) N as N grows. The upper bounds use triangular matrices for the two components of a plane wave frequency. The lower bound uses interpolation at arbitrary directions.

## Full Text

AIRR.SCIENCE · ARR-2026-5MTBHX7ZAT883S21 v1 [Mathematics] 15 Dec 2026

Harmonic analysis

·

P256

·

Review draft

Widths of toral nodal arcs with and
without singular points
Lluis Eriksson
15 December 2026
Abstract
Let λ be the radius of a frequency circle on the standard flat two-torus. We prove the bound
Oε (λ−1/2+ε ) for the width of every regular nodal arc in the sense of Bourgain and Rudnick. If
the arc has no singular point, the exponent improves to −1 + ε. More precisely, if the width
exceeds (100N )24 /(2πλ), an arc of length ℓ must contain at least 2πλℓ/(100N )6 singular points,
where N is the multiplicity. For the supremum of nonsingular widths D at that level, we
prove log(1 + λD) ≍ log N as N grows. The upper bounds use triangular matrices for the
two components of a plane wave frequency. The lower bound uses interpolation at arbitrary
directions.

1

Results and scope

Write T2 = R2 /Z2 , E = λ2 a positive sum of two squares, E = {ξ ∈ Z2 : |ξ| = λ}, N = #E and
k = 2πλ. A real eigenfunction at this level is a nonzero sum
f (x) =

X

cξ exp(2πi ξ · x),

c−ξ = cξ .

ξ∈E

We use Definition 1 of Bourgain and Rudnick [1]. A regular arc Γ has a unit speed C 2 lift of length
0 < ℓ < 1 with curvature magnitude between κ and 2κ for some κ > 0 with 2κℓ < 1. Its width w is
the minimum distance between parallel supporting lines of the lift. The number S of points on the
arc where ∇f = 0 may be positive even for a regular arc. The tangent angle varies monotonically
through less than one radian. Thus the lift is a graph in the initial tangent direction and projects
injectively to the torus, since its length is less than one.
Theorem 1. Suppose Γ ⊂ {f = 0} is regular. Put
m = 100N,

L = kℓ,

W = kκℓ2 .

Then kw ≤ W and
W 2 < m24 L,

either W < m24

or

S ≥ L/m6 .

(1)

The same two estimates hold for any real nonzero sum of N plane waves with distinct unit directions
on the plane, using k = 1 and omitting the length restriction.
Indeed the projection onto the initial normal varies by at most
occupy Sections 2 to 4.

Rℓ

2
0 2κs ds = κℓ . The proofs of (1)

Bourgain and Rudnick [1, Conjecture 1] ask for w ≪ε λ−1+ε on every regular nodal arc. Their
Theorem 1 has exponent −1/3 + ε. Their Theorem 2 gives −1/2 + ε outside an exceptional portion
of the nodal length. The divisor bound N ≤ exp(O(log λ/ log log λ)) for large λ [1, (2.1)] now gives
w ≪ε λ−1/2+ε

on every regular arc.
1


Widths of toral nodal arcs

Lluis Eriksson

If S < L/m6 , we get w ≪ε λ−1+ε . The latter bound also holds when S ≤ Lλ−δ for any fixed δ > 0
and all sufficiently large λ. The argument leaves open the case of arcs with many singular points.
Theorem 2. Let D(E) be the supremum of widths over all eigenfunctions at level E and all their
regular arcs with S = 0. There is an absolute c > 0 such that, for all sufficiently large multiplicities
N,
cN ≤ kD(E) ≤ (100N )24 .
(2)
In particular log(1 + λD(E)) ≍ log N .
This determines the logarithmic order at each large multiplicity. It leaves the optimal power
of N undetermined. In particular no uniform O(1/λ) bound holds even with S = 0. For example
E = 5h gives N = 4(h + 1) by unique factorization in Z[i]. More generally the maximal logarithmic
order of the loss is
√
log X
.
max
log(1 + E D(E)) ≍
1≤E≤X
log log X
E a sum of two squares

For the lower estimate take the product of the first ⌊(log X)/(3 log log X)⌋ primes congruent to 1
modulo 4. By the prime number theorem in this progression the jth such prime is O(j log(2j)), so
the product is at most X for large X. Each prime gives two choices of Gaussian factor, independently.
The upper estimate follows from the divisor bound.

2

A direction and its projected frequencies

Dilate the lift by k. The resulting arc has length L, curvature between K = κ/k and 2K, and
α = KL < 1/2,

W = αL,

β = α/m2 .

The rescaled function is a linear combination of waves exp(ivj · x) with |vj | = 1. We allow zero
coefficients. For a tangent e and its perpendicular e⊥ write aj = vj · e, bj = vj · e⊥ .
Lemma 3. There is a closed subinterval of arclength L/m2 inside [L/4, 3L/4] on which
|bi | ≥ β,

|ai − aj | ≥ β|vi − vj |

(i ̸= j).

(3)

Proof. Exclude directions whose scalar product with any one of vi⊥ or (vi − vj )/|vi − vj |, i < j, has
modulus at most β. On an angular interval of length below one, each forbidden set is an interval of
length at most 2 arcsin β ≤ 4β. Monotonicity and the lower curvature bound remove at most 4β/K
of length per interval. At most N 2 intervals remove at most 4N 2 L/m2 , leaving a component longer
than L/m2 .
Start at any point in this interval, using its tangent and normal as coordinate axes. For
0 < R ≤ L/m2 , the next 2R units of arclength contain a graph (Rt, Rg(t)), 0 ≤ t ≤ 1, with
g(0) = 0,

∥g∥∞ ≤ ∥g ′ ∥∞ ≤ 8KR.

(4)

In fact the turning is at most 4KR, the horizontal speed is greater than 1/2, and the graph ends
strictly before the end of the 2R units. Absorb the translation into the coefficients cj . Put Aj = Raj .
The line and graph traces are
P (t) =

X

cj eiAj t ,

F (t) =

j

X

cj eiAj t+iRbj g(t) = 0.

(5)

j

The Aj are distinct by (3). Throughout, function norms without a domain refer to [0, 1] with
Lebesgue measure.
2


Widths of toral nodal arcs

Lluis Eriksson

A finite recurrence and a line estimate
We use the following elementary observation twice, first for estimates on lines and later for angular
interpolation.
Lemma 4. Let z1 , . . . , zd be on the complex unit circle and Mj =
for 0 ≤ j < d, then |Mj | ≤ b 2d+j for every j ≥ 0.

j
ν=1 cν zν for j ≥ 0. If |Mj | ≤ b

Pd

Proof. Induct on d from the empty sum. The differences Mj+1 − z1 Mj use d − 1 nodes and their
first d − 1 values have modulus at most 2b. They are bounded by b 2d+j by induction. The same
bound for Mj follows by induction on j, using |Mj+1 | ≤ |Mj | + |Mj+1 − z1 Mj |.
For an exponential sum p on [0, 1] with d ≤ N distinct real frequencies, we use
∥p∥∞ ≤ 6N ∥p∥2 ≤ m∥p∥2 .

(6)

A stronger Nikolskii inequality is given in [2, Theorem 2.3]. Here is a short proof of the bound we
need. For d ≥ 1 sample at t + j/(2d), 0 ≤ j < 2d, with 0 ≤ t ≤ 1/(2d). These values are moments
of d unit nodes, possibly repeated. Lemma 4 bounds their maximum by 23d times the maximum of
the first d. Squaring and integrating over t gives
Z 1
0

|p| ≤ (2d)2
2

6d

Z 1/2

|p|2 .

0

Let G(s) be the Gram matrix of the exponentials on [0, s]. It is positive definite for s > 0 by linear
independence. By the determinant derivative formula,
d
|p(s)|2
log det G(s) = tr(G(s)−1 G′ (s)) = sup R s 2 .
ds
p̸=0 0 |p|
Indeed G′ (s) is the rank one form of evaluation squared. Translating the interval to [−s, 0]
preserves the space, so the supremum is nonincreasing. The integral inequality above gives
G(1) ≤ (2d)26d G(1/2) in quadratic form order. Consequently the supremum at s = 1 is at
most 2 log(det G(1)/ det G(1/2)) ≤ 2d log((2d)26d ) ≤ 12d2 . Use an interval of length 1/2 with the
desired point as endpoint, rescaling and reflecting as needed. This proves (6).

Differentiation in an orthonormal basis
For any subset of the frequencies, apply Gram–Schmidt in their given order to the exponentials,
obtaining uj . The matrix D of −i d/dt is upper triangular with diagonal Aj , since the successive
spans are invariant. For i < j, integration by parts leaves only the endpoint term in ⟨Duj , ui ⟩, since
Dui lies in the earlier span. In particular
|Dij | ≤ 2(6N )2 ≤ m2 ,

∥D − diag(Aj )∥op ≤ m3 ,

∥u′j − iAj uj ∥2 ≤ m3 .

(7)

The multiplier B defined on the original exponentials by BeiAj t = bj eiAj t is upper triangular in the
same basis, with diagonal bj . The circle identity is
B 2 = I − D2 /R2 .
An individual B may have large norm. Its square is controlled as soon as R ≥ m3 .
3

(8)


Widths of toral nodal arcs

Lluis Eriksson

Blocks and testing
Order the Aj increasingly and cut at every gap of size at least 10m5 . A block has diameter at most
10N m5 ≤ m6 . Use (7) on each block separately. Denote the block containing j by J(j). Choose
one frequency in each block J and write bJ for its normal component. We will test using
hj (t) = eiRbJ(j) g(t) uj (t).
We also use the line version hj = uj .
Lemma 5. If R ≤ L/m12 , then the hj have norm one in L2 and |⟨hi , hj ⟩| ≤ m−2 for i ̸= j. The
P
line version holds for every R. If ∥ej ∥2 ≤ m−2 and Y = j zj (hj + ej ), then maxj |zj | ≤ 2∥Y ∥2 .
Proof. Within one block the family is orthonormal. Across blocks set ∆ = |Ai − Aj | ≥ 10m5 . By
(3),
R|bJ(i) − bJ(j) | ≤ (∆ + 2m6 )/β.
The extra phase in the scalar product therefore has derivative of modulus at most 8KR(∆+2m6 )/β ≤
∆/m4 . For the line version this derivative is zero. Differentiate hi hj and integrate. Isolating
i(Ai − Aj )⟨hi , hj ⟩, the two boundary terms cost at most 2m2 , the two remainders in (7) at most 2m3
by Cauchy–Schwarz, and the extra derivative at most ∆/m4 . The sum is at most ∆/m2 . Testing Y
against hi for a largest coefficient gives |zi | ≤ ∥Y ∥2 + 2N m−2 |zi |, proving the last assertion.

3

The bound for all regular arcs

The crucial estimate is stable under collisions of projected frequencies on one side of the circle.
Lemma 6. On a block suppose all bj have the same sign and |bj | ≥ γ, where 0 < γ ≤ 1 and
H = Rγ 2 ≥ m8 . Then
|RγBij | ≤ m3

(i < j),

∥Rγ(B − bJ I)∥op ≤ m7 .

(9)

Proof. Put X = RγB and U = γD. Equation (8) gives X 2 + U 2 = R2 γ 2 I. Above the diagonal this
says
(Xii + Xjj )Xij = − (Uii + Ujj )Uij
−

X

(Uit Utj + Xit Xtj ).

i<t<j

The first factor on the left has modulus at least H by the sign condition. The first term on the
right has modulus at most 2Hm2 by (7). Induct on j − i. Each summand costs at most m4 + m6
by the induction hypothesis, with the sum empty at the first step. Hence
H|Xij | ≤ 2Hm2 + 2m7 ≤ Hm3 .
For the diagonal, use |bj − bJ | = |a2j − a2J |/|bj + bJ | ≤ |aj − aJ |/γ, where aJ belongs to the
representative. Each entry after centering is at most m6 in modulus. The matrix norm is at most
N m6 .

4


Widths of toral nodal arcs

Lluis Eriksson

Take R = L/m12 . Suppose W 2 ≥ Lm24 . Then
Rβ 2 =

W2
≥ m8 .
Lm16

Opposite signs in a block are impossible. By (3) they would force a gap at least 2Rβ 2 > m6 .
Lemma 6 applies with γ = β. To pass from a line to the graph, expand the restriction of the wave
combination corresponding to uj in its block J. Its value is


eiRbJ g(t) uj (t) +



X (ig(t)/β)d 

(Rβ(B − bJ I))d uj (t) .

d!

d≥1


(10)

Indeed this identity holds on each original exponential, hence by linearity on its span. Each operator
power acts before multiplication by the function of t. The L2 norm of the error from hj is at most
exp ∥g∥∞ m7 /β − 1 ≤ exp(8/m3 ) − 1 ≤ m−2 .


Thus the same coefficients zj that expand P in the block bases expand F in these perturbed
functions. Since F = 0, Lemma 5 forces all zj = 0. Linear independence on the line contradicts
nontriviality. This proves the first inequality of (1).

4

Counting singular points on short pieces

Suppose W ≥ m24 . To control the graph height, set
R=

m3

L
√

√
W

,

−6

KR = m
2

,

Rβ =

W
≥ m7 .
m5

This choice makes the displacement small in absolute units, even if a block contains nearly tangent
directions of both normal signs.

The two traces
Write the rescaled wave in local coordinates as u(x, y). Let Q(t) = ∂y u(Rt, 0) = iBP (t) and
V (t) = ∂y u(Rt, Rg(t)), where B now acts on the full line space. Set p = ∥P ∥2 , q = ∥Q∥2 and
e = ∥V − Q∥2 . The trace P is nonzero by (3). By (7) on the full space ∥D∥op ≤ R + m3 ≤ 2R, hence
∥B 2 ∥op ≤ 5. The Taylor coefficients for u in the y variable on the line are given by its derivatives
∂y2d u(Rt, 0) = (−B 2 )d P (t),

∂y2d+1 u(Rt, 0) = (−B 2 )d Q(t).

In each of the series for u and ∂y u, the derivative multiplying (Rg)j /j! for j ≥ 1 has norm at most
5j (p + q). As in (10) we multiply after differentiation. Using u(Rt, Rg(t)) = 0 and |Rg| ≤ 8m−6
gives
p, e ≤ (exp(40m−6 ) − 1)(p + q) ≤ 80m−6 (p + q).
Consequently q > 0 and

p, e ≤ 100m−6 q.

5

(11)


Widths of toral nodal arcs

Lluis Eriksson

Locating the normal derivative in frequency
Call a block low if it contains an index with |Aj | ≤ R/2. All its frequencies satisfy |ai | ≤
1/2 + m6 /R ≤ 3/4, so |bi | ≥ 1/2. Opposite signs would force a gap at least Rβ > m6 . We check the
scale for Lemma 6. Since β < 1/(2m2 ) and Rβ ≥ m7 , we have R > 2m9 , in particular R/4 ≥ m8 .
Taking γ = 1/2 now gives ∥B∥op ≤ 1 + 2m7 /R ≤ 2 on each low block.
Split Q = Qlo + Qhi by the original frequencies. Lemma 5 on the line gives |zj | ≤ 2p for the
coefficients of P in the block bases. Applying iB to each low basis element and adding their norms
yields
∥Qlo ∥2 ≤ 4mp,
∥Qhi ∥2 ≤ 2q.
(12)
On the space of all high frequencies, take a fresh orthonormal basis as in (7). Every diagonal entry
of D has modulus greater than R/2. Hence ∥Dz∥2 ≥ (R/2 − m3 )∥z∥2 on this space. There is a
primitive Z of Qhi in the same space, with
∥Z∥∞ ≤ m∥Z∥2 ≤ (3m/R)∥Qhi ∥2 ≤ 6mq/R.

(13)

Use Z = 0 if the space is zero.

From a primitive to a count
Along the graph ux + g ′ uy = 0. Thus the zeros of the real function V are precisely the singular
points there. If there are infinitely many the claimed count is immediate. Otherwise let s be their
number. Integrate Qhi against the sign of V on its at most s + 1 intervals of constant sign. By (12)
and (13),
12m(s + 1)
T := ∥V ∥1 ≤
q + 4mp + e.
R
On the other hand q 2 ≤ ∥Q∥∞ ∥Q∥1 ≤ mq(T + e) by (6). Substitution of (11) gives
q≤

12m2 (s + 1)
12m2 (s + 1)
q + m(4mp + 2e) ≤
q + 21 q.
R
R

Hence s + 1 ≥ R/(24m2 ) and s ≥ R/m3 since R ≥ m7 .
In the interval of Lemma 3 use successive disjoint pieces of arclength 2R, taking the tangent at
the start of each. There are at least L/(4Rm2 ) such pieces, since L/(2Rm2 ) ≥ 2. Their graphs are
disjoint by (4) and the strict endpoint observation there. We obtain S ≥ L/(4m5 ) ≥ L/m6 . This
completes the proof of Theorem 1.

5

A lower construction for every large multiplicity

For context on approximating Helmholtz solutions on fixed rescaled balls, see Enciso, García-Ruiz
and Peralta-Salas [3]. Here we approximate a circular wave on a disk whose radius grows linearly
with the number of available directions, without any spacing hypothesis. We work at wave number
one. The weights may be large, so we estimate their moments directly.
Use any 2n + 1 distinct directions among the N , with n = ⌊(N − 1)/2⌋. Identify directions with
points zν on the unit circle, writing v(z) = (ℜz, ℑz). Choose weights by solving
X

cν zνj = 1{j=0} ,

ν

6

−n ≤ j ≤ n.


Widths of toral nodal arcs

Lluis Eriksson

After scaling columns this is an invertible Vandermonde system. For |j| > n, Lemma 4 started at −n,
or applied in the reverse direction using the inverse nodes, bounds the moment by 22n+1+n+|j| ≤ 16|j| .
In particular the error in replacing uniform angular probability by the weights vanishes on all
Laurent polynomials of degree at most n. On any Laurent polynomial of degree at most a it is
bounded by 16a times the sum of absolute coefficients.
Let
J(|x|) =

Z
|z|=1

eiv(z)·x dσ(z),

U (x) = ℜ

X

cν eiv(zν )·x ,

ν

where σ is uniform probability. Both are real solutions of ∆u + u = 0 and U (0) = 1. For any
Cartesian derivative of order at most two, the jth Taylor term of the exponential in the integral
acquires at most two factors ivi . Each component of v has Laurent coefficient sum in modulus one
and v · x has coefficient sum in modulus |x|. Thus the angular polynomial has degree at most j + 2
and coefficient norm at most |x|j /j!. For |x| ≤ (n − 1)/100 the error for each such derivative is at
most
X (16|x|)j
≤ 512 · 2−(n−1) .
(14)
256
j!
j≥n−1
Here j! ≥ (j/e)j and 16e/100 < 1/2. All Taylor expansions are legitimate for each fixed finite set of
weights.

A stable circular zero
We give details to ensure both curvature pinching and absence of singularities. The radial function
√
has J(0) = 1 and J ′′ + J ′ /r + J = 0 for r > 0. With h(r) = rJ(r),
h′′ + (1 + 1/(4r2 ))h = 0,

|(h2 + (h′ )2 )′ | ≤ (h2 + (h′ )2 )/(4r2 ).

Thus h2 + (h′ )2 stays between positive absolute constants for r ≥ 1, by uniqueness and integration.
A continuous angle of h′ + ih has derivative ((h′ )2 + (1 + 1/(4r2 ))h2 )/((h′ )2 + h2 ) ≥ 1. For large n
there is a zero ρ ∈ [n/400, n/200] with |J ′ (ρ)| ≫ n−1/2 . The equation gives |J ′′ | = O(n−1/2 ) within
one unit of ρ. On a sufficiently small fixed neighborhood of ρ, J ′ therefore has constant sign and
magnitude ≫ n−1/2 .
By (14), on every ray U has a unique simple zero in that neighborhood, at r = r(θ). The implicit
function theorem and (14) yield
∥r − ρ∥C 2 (R/2πZ) = O(n4 2−n ).
Indeed the error in polar derivatives of order at most two is O(n2 2−n ) by the chain rule. First
use the radial derivative lower bound to estimate r − ρ and r′ = −Uθ /Ur , then use Ur r′′ =
−Uθθ − 2Urθ r′ − Urr (r′ )2 . Take −1/8 ≤ θ ≤ 1/8. The curvature magnitude
|r2 + 2(r′ )2 − rr′′ |
(r2 + (r′ )2 )3/2
is (1 + o(1))/ρ uniformly, and the length is (1 + o(1))ρ/4. Taking lower curvature parameter 3/(4ρ)
verifies both strict pinching and the turning condition. The three points at the endpoints and
midpoint, divided by ρ, approach three noncollinear points on the unit circle. Their triangle has
width bounded below, so the arc has width at least an absolute constant times ρ.

7


Widths of toral nodal arcs

Lluis Eriksson

Finally U (kx) is a real toral eigenfunction since the selected vectors come from E and the negatives
are available. The scaled arc has length less than one for large N since N = λo(1) . Its gradient
never vanishes there, and its width is at least cN/k. The upper bound follows from Theorem 1.
This proves Theorem 2.

6

Verification scope

The analysis above is a paper proof. The standalone Lean file P256.lean checks its finite core over
abstract scalars with the listed modulus laws. In particular the following are separate results.
• momentGrowth proves Lemma 4 for all list lengths, including repeated nodes.
• triangularRoot proves the off-diagonal induction in Lemma 6 from the matrix rows and the
entry bounds.
• widthFromRow derives W 2 < m24 L from the scale identities and the largest-coefficient test.
Its inputs include the integration by parts bound and the geometric majorant for the graph
error when Rβ 2 ≥ m8 . The latter applies since the exponential tail is bounded termwise by
the geometric tail with ratio 8/m3 .
• densityFromTraces derives L ≤ m6 i si from the length covered and the line, graph and
sign integral inequalities on the individual pieces.
P

The geometric choices, analytic inputs, passage to the torus and construction from the radial
equation are outside the formalization. The independent checks in exact.py use integer and rational
arithmetic.

References
[1] J. Bourgain and Z. Rudnick, On the geometry of the nodal lines of eigenfunctions of the
two-dimensional torus, Ann. Henri Poincaré 12 (2011), 1027–1053. arXiv:1012.3843v2.
[2] T. Erdélyi, Inequalities for exponential sums, Sb. Math. 208 (2017), 433–464.
arXiv:1602.02315v1, Theorem 2.3.
[3] A. Enciso, A. García-Ruiz and D. Peralta-Salas, Localization properties of high energy
eigenfunctions on flat tori, arXiv:2111.06810.

8

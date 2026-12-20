# Sharp asymptotics for optimized port based teleportation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7YF9V766RJ8C0TMJ/](https://airr.science/papers/ARR-2026-7YF9V766RJ8C0TMJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7YF9V766RJ8C0TMJ/ARR-2026-7YF9V766RJ8C0TMJ-v1.pdf](https://airr.science/papers/ARR-2026-7YF9V766RJ8C0TMJ/ARR-2026-7YF9V766RJ8C0TMJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7YF9V766RJ8C0TMJ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave90
- **AIRR-RATING-1.4 Screening:** 8.25/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267yf9v766rj8c0tmj.v1](https://n2t.net/ark:/77985/a1arr20267yf9v766rj8c0tmj.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp asymptotics for optimized port based teleportation. AIRR.SCIENCE, ARR-2026-7YF9V766RJ8C0TMJ (v1). https://airr.science/papers/ARR-2026-7YF9V766RJ8C0TMJ/

```bibtex
@article{arr_2026_7yf9v766rj8c0tmj,
  author  = {Lluis Eriksson},
  title   = {{Sharp asymptotics for optimized port based teleportation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7YF9V766RJ8C0TMJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-7YF9V766RJ8C0TMJ/},
}
```

## Abstract

We determine the leading error of deterministic port based teleportation in every fixed dimension, proving Conjecture V.1 of Yoshida, Yoshida and Murao. The coefficient is the first Dirichlet eigenvalue of the ordered probability simplex divided by the dimension. We also obtain the first correction to the crossover curve of Zhang, uniformly from any positive port ratio to arbitrarily large ratios. In particular, if both d and N/d^2 tend to infinity, the infidelity is asymptotic to 9 ^2d^4/(125N^2). The next coefficient in the large dimension expansion of the simplex eigenvalue is 9 ^2/100. Both arguments use the same alternating representation of Young diagram branching. For fixed dimension we smooth along the roots of the lattice. For growing dimension we use a spectral gap to localize an exterior product near a prescribed diagram size.

## Full Text

AIRR.SCIENCE · ARR-2026-7YF9V766RJ8C0TMJ v1 [Mathematics] 19 Dec 2026

Sharp asymptotics for optimized
port based teleportation
Lluis Eriksson
Abstract
We determine the leading error of deterministic port based teleportation in every fixed
dimension, proving Conjecture V.1 of Yoshida, Yoshida and Murao. The coefficient is the
first Dirichlet eigenvalue of the ordered probability simplex divided by the dimension. We
also obtain the first correction to the crossover curve of Zhang, uniformly from any positive
port ratio to arbitrarily large ratios. In particular, if both d and N/d2 tend to infinity,
the infidelity is asymptotic to 9π 2 d4 /(125N 2 ). The next coefficient in the large dimension
expansion of the simplex eigenvalue is 9π 2 /100. Both arguments use the same alternating
representation of Young diagram branching. For fixed dimension we smooth along the roots
of the lattice. For growing dimension we use a spectral gap to localize an exterior product
near a prescribed diagram size.

1 Two limits of one fidelity
A sender and receiver share a resource with N output registers of dimension d. The sender
measures her part jointly with an input and reports a port number. The receiver keeps that
register. Write Fd∗ (N ) for the optimum over resources and measurements, with fidelity
Fe (T ) = ⟨Φ, (id ⊗ T )(|Φ⟩⟨Φ|)Φ⟩,

−1/2

Φ=d

d
X

|ii⟩.

i=1

Here d ≥ 2 and N ≥ 1. Section 8 of Christandl et al. [1] asks for the coefficient of N −2 in
the infidelity and for the limit at fixed N/d2 . The latter question is also recorded in [5]. The
correspondence of [6, Theorem 1] transfers the answers to unitary estimation with N − 1 queries.
P
Let Ωd = {x ∈ Rd : i xi = 1, x1 > · · · > xd > 0}, with the induced Euclidean metric, and
write λd for the first Dirichlet eigenvalue of −∆ there.
Theorem 1. For every fixed d, as N → ∞,
1 − Fd∗ (N ) =

h(d)
+ Od (N −3 ),
N2

h(d) =

λd
.
d

As d → ∞ the same coefficient satisfies
h(d)
9π 2
(log d)2/3
9π 2
=
+
+
O
d4
125 100d
d4/3

!

.

(1)

The equality was conjectured in [7, Conjecture V.1], whose authors establish it for d = 2, 3.
The upper bound on h(d) from the simplex was proved in [1, Theorem 1.4]. The order d4
follows from [6, Corollary 3]. The second assertion here will require an estimate uniform even
as N/d2 → ∞.
The distinction between the limits matters for error estimates. Even a uniform additive error
√
of order 1/d would exceed the scale of the entire infidelity when N/d2 is much larger than d.
We keep a factor (N/d2 + 1/2)−2 throughout the estimate. This will also allow us to invert the
answer for targets tending to perfect fidelity.

1


Lluis Eriksson

Optimized port based teleportation

2 The uniform formula
For u < 1 put
1
Ij (u) =
π

Z π
0

(cos p − u)j+ dp

(j = 1, 2),

I0 (u) =

1
{p ∈ [0, π] : cos p > u} .
π

Then Ij′ = −jIj−1 for j = 1, 2. Use the actual ratio c = N/d2 , put R = c + 1/2, and define µc
by
I2 (u)
r(µc ) = R,
r(u) =
.
(2)
2I1 (u)2
Indeed r′ = (I0 I2 − I12 )/I13 > 0 by strict Cauchy Schwarz on the active interval. The limits are
1/2 and +∞ at −∞ and 1, respectively, as is also seen below. Define
A(c) = µc +

I2 (µc )
,
I1 (µc )

B(c) =

I1 (µc )
− W (µc ),
2

W (u) =

1 − u + (−1 − u)+
.
4

(3)

Theorem 2. For every c0 > 0, uniformly over integers N ≥ c0 d2 as d → ∞,
q

B(c)
(log d)2/3
Fd∗ (N ) = A(c) +
+ Oc0
d
d4/3 R2

!

.

(4)

In particular, for any sequence with d → ∞ and N/d2 → ∞,
lim

N2
9π 2
∗
(1
−
F
(N
))
=
.
d
d4
125

√
For u ≤ −1 we have I1 = −u and I2 = u2 + 1/2. Thus c ≤ 1/4 gives A = c and B = 0.
Above 1/4, B < 0 since the chord of x 7→ (x − u)+ on [−1, 1] lies strictly above it in the interior,
and the mean of cos p vanishes. In this latter range put θ = arccos u with u = µc . Direct
integration gives
πI1 = sin θ − uθ,
πI2 = (1/2 + u2 )θ − 32 u sin θ.
For example u = 0 gives R = π 2 /8, A = π/4 and B = 1/(2π) − 1/4.
Zhang [8] gives the leading curve A2 for fixed positive ratio and uses fermionic hopping, a
raising argument and Slater trial states. We use the same branching description and raising
principle. Our proof tracks the boundary contribution to the eigenvalue sum and the cost of
fixing the diagram size separately. The shift I1 /2 comes from the staircase in a Young diagram,
while W comes from the boundary phase of a Jacobi operator. Below the transition these two
terms cancel exactly. Controlling the return to a prescribed number of ports at this precision is
the role of Section 6. No limiting formula from [8] is required for the proof.
To illustrate the operational size of the correction, let Nd (q) be the least number of ports
achieving fidelity at least q. Taking q = π 2 /16 gives
!

Nd (q) =

π2 1
−
d2 +
8
2


π 1
−
d + O (d log d)2/3 .
4 2


Thus even at a fixed target the correction to the required number of ports can grow linearly
with dimension. Section 7.1 proves the general inverse formula.

2


Lluis Eriksson

Optimized port based teleportation

3 Branching and the simplex
Let Un send each partition of n with at most d rows to the sum of all allowed successors obtained
by adding a box. The diagrams are orthonormal. We use the finite teleportation theorem [4,
Proposition 32] in the form
q
aN = d Fd∗ (N ) = ∥UN −1 ∥.

(5)

∗
Indeed, the matrix UN −1 UN
−1 counts common predecessors. Its diagonal counts removable
boxes and two distinct diagrams have one common predecessor exactly when related by one
box move. This is the teleportation matrix.
Set sd = d(d + 1)/2. The coordinates xi = λi + d + 1 − i of a partition of n are strictly
decreasing positive integers with sum n + sd . Raising adds one to a coordinate unless a collision
V
L
occurs. Equivalently, on d ℓ2 ({1, 2, . . .}), the full raising map T = n Un is the sum of the
forward shifts in the d factors. Repeated factors give zero and a legal step preserves the order
of the factors.

3.1 An exact lattice energy
Put M = N − 1 + sd and LM = {x ∈ Zd : i xi = M }. Extend a vector on the input diagrams
by alternation to LM , with value zero on repeated coordinates or any nonpositive coordinate.
P
Call the result f . Its squared norm is multiplied by d!. The sum i f (y − ei ) on LM +1 is the
same extension of the raised vector. At a repeated pair the two possible nonzero terms cancel.
With a nonpositive entry every term vanishes. At strictly ordered positive y, subtracting one
either gives a predecessor or a zero term. Writing vij = ei − ej , we get
P

D(f )
,
f ̸=0 ∥f ∥2
2

d2 (1 − Fd∗ (N )) = min

D(f ) =

X X

|f (x + vij ) − f (x)|2 ,

(6)

i<j x∈LM

over these extensions. This is the identity i<j |zi − zj |2 = d i |zi |2 − |
P
output site. Its tangent space version is i<j |∂vij g|2 = d|∇g|2 .
P

P

P

2
i zi | applied at each

3.2 Interpolation in every dimension
We prove the fixed dimension part of Theorem 1 directly. Work on the real hyperplane of sum
M , normalizing volume so a lattice cell has measure one. On the full positive simplex of sum
l > 0, the least Dirichlet quotient among alternating functions is λd /l2 . In fact their traces
vanish on the reflection planes, so restriction to one chamber gives the lower bound. Conversely
the alternating extension of a ground state belongs to H01 by zero trace on every face.
For an upper estimate in (6), let g be such an alternating ground state translated to the
region xi > 1 of sum M , extended by zero. Its quotient is λd /(M − d)2 for M > d. Take f to be
its averages on Voronoi cells of LM . These cells respect permutations and have coordinate radii
less than one. Indeed a cell centered at the origin in the space of sum zero satisfies |xi − xj | ≤ 1
by comparison with the roots. Since the coordinates sum to zero, |xi | ≤ (d − 1)/d. In particular
cells at sites with a nonpositive coordinate miss the support up to a null set. At a repeated pair
the average vanishes by transposition symmetry. Thus f is admissible. The Poincaré inequality
on a fixed convex cell gives
∥f ∥22 ≥ ∥g∥22 − Cd ∥∇g∥22 ,

D(f ) ≤

X

∥∂vij g∥22 = d∥∇g∥22 .

i<j

The latter inequality uses Jensen on a cell and on the unit parameter interval along each root,
then translation invariance.
3


Lluis Eriksson

Optimized port based teleportation

For the converse let K be the convolution on the space of sum zero of two copies of the
uniform probability measure on each segment [−vij /2, vij /2], over all i < j. This kernel and
every kernel with one factor removed have densities whose lattice translates sum to one almost
everywhere. Each contains the segments along ei − ed , i < d, forming a uniform fundamental
parallelepiped, and further convolution preserves the sum. In particular
g(y) =

X

f (x)K(y − x)

x∈LM

is alternating. Differentiating one segment in direction vij replaces it by the difference of its
endpoint masses. The resulting sum interpolates the corresponding lattice differences with the
remaining kernel on a translated lattice. Jensen and integration yield
d∥∇g∥22 ≤ D(f ),

∥g∥22 ≥ ∥f ∥22 − Cd′ D(f ).

(7)

For the second inequality the exact loss of squared norm is
1 X
2 z∈L

Z

K(w)K(w − z) dw

 X

|f (x + z) − f (x)|2 .

x∈LM

0

Only finitely many z occur. Telescoping along a fixed path of roots to each z and applying
Cauchy Schwarz proves the bound. The weak derivative estimate gives g ∈ H 1 , and its support
satisfies yi ≥ 1 − (d − 1). Translation by (d − 1)1 therefore places it strictly inside the positive
simplex of sum M + d(d − 1).
For a normalized minimizer the upper estimate gives D(f ) = Od (M −2 ). Equations (7) and
the alternating quotient give
dλd (1 − Od (M −2 ))
dλd (1 + Od (M −2 ))
≤
D(f
)
≤
.
(M + d(d − 1))2
(M − d)2
Since M = N + Od (1), this proves the first assertion of Theorem 1. The constants in this
comparison may depend on d. We next give a different argument for growing dimensions.

4 The tilted operator and its boundary phase
Let Sej = ej+1 on the positive integers and Xej = jej . On the exterior power let G multiply a
diagram of size n by n. Define, for t > 0,
Jt = 21 (S + S ∗ ) − tX,

Ht = 12 (T + T ∗ ) − tG,

E(t) = max spec Ht .

These operators are bounded perturbations of diagonal operators tending to −∞ with finite
multiplicities, with compact resolvent. Write λ1 (t) > λ2 (t) > · · · for the eigenvalues of Jt ,
simple by the recurrence at site one. On exterior products of its eigenvectors Ht adds the
corresponding eigenvalues and tsd . Hence the top eigenvector is simple and
E(t) = tsd +

d
X

λj (t),

gap(Ht ) = λd (t) − λd+1 (t).

j=1

The argument t distinguishes these eigenvalues from the simplex constant λd .

4

(8)


Lluis Eriksson

Optimized port based teleportation

4.1 Counting by order
Put z = 1/t and let Ct (x) count eigenvalues of Jt at least x. To avoid ambiguity, use Jν , Yν for
Bessel functions. Let θν (z) be the continuous phase of Jν (z) + iYν (z) starting at −π/2 at zero
for ν ≥ 0. For ν > 0 define θ−ν (z) = θν (z) + πν, as allowed by the connection formula. These
branches are continuous in order. Indeed for nonnegative order we may anchor at a common
small argument using the first zero bounds and continuity of Bessel functions in order [3]. We
will use


θzx (z) 1
.
(9)
Ct (x) =
+
π
2
Here are details of the orientation in (9). Standard Bessel identities used below are in [2,
Sections 10.2, 10.4 to 10.6, 10.18 and 10.19]. The decaying recurrence solution is uj = Jj+zx (z),
j ≥ 0. Its restriction to j ≥ 1 satisfies
(x − Jt )u = 12 u0 e1 .
The series for J gives factorial decay locally uniformly in complex x as j → ∞, also after
differentiation by Cauchy’s formula. Two square summable solutions at infinity are proportional
since their discrete Wronskian is constant and tends to zero. Thus u0 = 0 precisely at the
eigenvalues. At any such point differentiation in x gives u′0 u1 = 2∥u∥2 . With ν = zx one
has u1 = −∂z Jν (z) at the zero, so u1 Yν (z) = 2/(πz) > 0. The phase derivative in x is
−u′0 /Yν (z) < 0. As x decreases, the floor therefore jumps up by one at every eigenvalue and
nowhere else. It starts at zero for x > 1 by z < ν and the first zero bounds of [3]. This proves
(9), including its endpoint convention.
For |x| < 1 the phase inequalities of Filonov et al. [3, Theorem 1.4], first at order z|x| and
then by reflection, give
θzx (z) 1
1
3 + 2x2
+ = zI1 (x) + + ez (x),
−
≤ ez (x) ≤ 0.
(10)
π
2
4
24πz(1 − x2 )3/2
√
Indeed πI1 (x) = 1 − x2 − x arccos x on this interval, and I1 (−x) = I1 (x) + x. In particular
Ct (x) = zI1 (x) + O(1)

(x < 1, z ≥ 1).

(11)

For 0 ≤ x < 1 use (10) if z(1 − x)3/2 ≥ 1. Otherwise zI1 (x) = O(1) and the phase is greater
than −π/2. Reflection gives the bound on (−1, 0). For x ≤ −1 the phase at the positive order
lies between −π/2 and 0, and I1 (x) = −x.
4.2 Below the band
We include a quantitative argument for the second endpoint. Uniformly for x ≤ −1 − η,
0 < η < 1/2, and large z,
0≤

θzx (z) 1
+ − zI1 (x) ≤ Cz −2 + Cη −1 log(z) exp(−kzη 3/2 )
π
2

(12)

with absolute positive constants. In fact set ν = −zx ≥ z(1 + η) and Mν2 = J2ν + Yν2 . The
middle quantity equals
Z
2 z
dy
θν (z) + π/2
= 2
.
π
π 0 yMν (y)2
Nicholson’s formula and the integral for K0 [2, 10.9.30 and 10.32.9] read
8
Mν (y) = 2
π
2

Z ∞Z ∞

cosh(2νu) exp(−2y sinh u cosh v) dv du.
0

0

5


Lluis Eriksson

Optimized port based teleportation

This is increasing in nonnegative ν. For 0 < y < 1/z, use Mν (y) ≥ M1 (y) ≳ 1/y by the small
√
√
argument expansion [2, 10.7.4]. For the rest restrict both integration variables to [a η, 2a η].
Choosing an absolute a > 0 sufficiently small gives (sinh u/u) cosh v ≤ 1 + η/2 by Taylor’s
theorem. Throughout the rectangle the integrand is at least 12 exp(azη 3/2 ). Integrating the
resulting bound on 1/(yMν2 ) proves (12).

5 Summing the highest levels
The estimates must resolve energies of width R−2 even when R diverges. In this section and
the next, take
b
b
R ≥ R0 = 12 + c0 ,
t=
,
I1 (u) = dt = 3 ,
(13)
dR3
R
with b in any fixed compact interval inside (0, ∞). All constants may depend on that interval
and on c0 . As s ↓ 0 one has
√

Z 1
2 j+1/2
2 j
(1 − y ) dy + O(s) ,
j = 0, 1, 2.
(14)
Ij (1 − s) =
s
π
0
√
Indeed set 1 − cos p = sy 2 , so dp = 2s(1 − sy 2 /2)−1/2 dy. Consequently 1 − u ≍ R−2 ,
I0 (u) ≍ R−1 and u is bounded below.
Lemma 3. Uniformly in (13),
d
X

λj (t) = du +

j=1

λd (t) − λd+1 (t) ≳

I2 (u)
− W (u) + O(R−2 d−1/3 ),
2t

1
.
dR2

(15)
(16)

Proof. First, (11) gives λd (t), λd+1 (t) = u + O(1/(dR2 )). To see this, on an interval of radius
a sufficiently small constant times R−2 about u, the magnitude of the derivative of zI1 is
comparable to dR2 . Move either way from u by a large constant times 1/(dR2 ) to bracket the
two counts. Compression to sites j ≥ 2 gives Jt − t after translation, so interlacing gives a gap
at least t. This suffices when R stays in a bounded interval. Above a sufficiently large constant
R, both levels lie in (0, 1) at distance comparable to R−2 from one. The phase before taking
the floor in (9) is exactly d and d + 1 at the two levels. In (10) both errors are O(1/d), so zI1
changes by at least 1/2 between them. The derivative estimate proves (16).
Next consider the trace
Pt (u) = Tr(Jt − u)+ =

Z 1

Ct (x) dx.
u

The leading integral u1 zI1 (x) dx equals zI2 (u)/2. For the residual change variable to y =
R2 (1 − x) in [0, R2 (1 − u)], an interval of uniformly bounded length. Write q(y) = zI1 (1 − y/R2 ),
with increasing derivative q ′ = zI0 (x)/R2 . Discard the portions within δ = d−1/3 in y of√either
0 or 2R2 . By (11) the cost for the residual is O(δ) in this variable. Elsewhere q ′ ≳ d δ, by
I0 (x) = arccos(x)/π inside the band and I0 = 1 below it.
On the remaining part inside the band, (10) gives Ct (x) = ⌊q + 1/4 + O(d−1 δ −3/2 )⌋. Below
the band it gives way to ⌊q + O(d−1/2 )⌋ by (12), since that portion requires bounded R and we
may take η = δ/R2 . In either formula bound the floor above and below by using constant shifts
of magnitude Cd−1/2 . For any constant shift a the function ⌊q + a⌋ − q has mean a − 1/2 over
a period in q, with a uniformly bounded primitive after√centering. Its integral in y on either
interval differs from this mean times the length by O((d δ)−1 ). This follows by integration by
parts against the decreasing weight 1/q ′ after substitution.
R

6


Lluis Eriksson

Optimized port based teleportation

Thus the residual densities in x are −1/4 on (−1, 1) and −1/2 below −1, with integrated
error O(R−2 d−1/3 ). They give exactly −W (u). Finally du + Pt (u) differs from the top sum by
O(1/(dR2 )). Indeed (11) gives Ct (u) = d + O(1) and each surplus or missing level lies between
u and one of the two bracketed levels. This proves (15).
5.1 Minimizing the tilted energy
Set MR (b) = E(t) + tN , where R = N/d2 + 1/2. By (8) and Lemma 3,
R2 (MR (b) − d) = dPR (b) + BR (b) + O(d−1/3 ),


I2 (u)
PR (b) = R2 u − 1 +
+ b,
2I1 (u)

(17)
BR (b) = R2


I1 (u)
− W (u) .
2


In particular the term td/2 from tsd cannot be omitted. Differentiating with R fixed gives
′
PR
(b) = 1 −

r(u)
,
R

r′ (u)
> 0.
R4 I0 (u)

′′
PR
(b) =

The minimizer is b∗ = R3 I1 (µc ) and PR (b∗ ) = R2 (A(c) − 1). The values of b∗ lie in a compact
subinterval of (0, ∞). Indeed (14) gives r(1 − s) ≍ s−1/2 . Choose a larger fixed interval [b− , b+ ]
keeping all b∗ a positive distance from its ends.
′′ ≍ 1 uniformly. For large R, (14) gives r ′ (u) ≍ R3 , since the three
On this interval PR
integrals in (14) are 1, 2/3, 8/15 and 8/15 > (2/3)2 . Otherwise use compactness. Also BR is
uniformly bounded and Lipschitz, since |∂b u| = 1/(R3 I0 (u)) ≲ R−2 and W is Lipschitz. It
follows that
MR (b∗ ) = dA(c) + B(c) + O(R−2 d−1/3 ),
MR (b) ≥ dA(c) + B(c) − O(R

−2 −1/3

d

)

(18)
(b− ≤ b ≤ b+ ).

(19)

Indeed a positive multiple of d|b − b∗ |2 absorbs the linear loss in BR at cost O(1/d). At either
endpoint MR (b) − MR (b∗ ) ≳ d/R2 for large d.

6 Returning to a prescribed number of ports
Write A0 = (T + T ∗ )/2. All its matrix entries are nonnegative and ∥A0 ∥ ≤ d. With [P, Q] =
P Q − QP ,
0 ≤ [T ∗ , T ] =

d
X

(|1⟩⟨1|)i ≤ 1

i=1

on the wedge. The sum records occupancy of site one. Thus ∥T v∥ ≥ ∥T ∗ v∥, and an is
nondecreasing by restriction to grade n. For any vector supported on grades 0, . . . , N , summing
the products of norms of neighboring components gives
⟨v, A0 v⟩ ≤ aN ∥v∥2 .

(20)

6.1 The upper estimate
Start in grade N − 1 with a unit maximizing vector for UN −1 , and take successive normalized
forward iterates vj . The norm ratios ∥T vj ∥ are nondecreasing from aN , since ∥T vj+1 ∥ ≥
∥T ∗ vj+1 ∥ ≥ |⟨vj+1 , T vj ⟩|. The first L iterates, starting with j = 0, are orthonormal. Combining
them with positive weights proportional to sin((j + 1)π/(L + 1)) gives
E(t) ≥ aN cos

π
− t(N + L).
L+1
7


Lluis Eriksson

Optimized port based teleportation

Here the cosine is the sum of neighboring products of the normalized weights, by the sine
addition law. With L = ⌈Rd2/3 ⌉, b = b∗ and aN ≤ d, we obtain
aN ≤ MR (b∗ ) + O(d/L2 + tL) = dA(c) + B(c) + O(R−2 d−1/3 ).

(21)

6.2 Choosing the tilt by a median
The reverse inequality requires an expectation of A0 on grades just below N . Put
L = ⌈R(d log d)2/3 ⌉,

m = N − 2L.

(22)

For large d, N > 4L uniformly. Let v be the normalized top eigenvector of Ht , chosen real
and nonnegative by taking absolute values in the variational principle. Write pn = ∥vn ∥2 for
the probabilities of its grade components, and let G have this distribution. Here vn is the
orthogonal projection of v onto grade n.
For a real function f of the grade we have
⟨f v, (E(t) − Ht )f v⟩ = 21

X

(A0 )ij vi vj (fi − fj )2 ≥ gap(Ht ) Var(f (G)).

(23)

i,j

In this sum indices denote individual diagrams and fi is evaluated at their sizes. The equality
follows by expanding the square and using the eigenvector equation. The inequality is the
spectral estimate on the component orthogonal to v. For bounded f all terms are justified by v
belonging to the domain of G. For the truncations f (n) = min(n, K) the middle expression is
at most d/2, since neighboring grades differ by one. Taking K → ∞ in the variance yields, by
(16),
Var(G) ≲ d2 R2 .
(24)
The Rayleigh quotient on v gives, for any b′ in the interval,
MR (b′ ) ≥ MR (b) + (b′ − b)

N − EG
.
dR3

At b = b− use b′ = b∗ and the endpoint loss after (19) to get EG ≥ N + kd2 R for some fixed
k > 0. At b+ we get EG ≤ N − kd2 R. Since L = o(d2 R), Chebyshev and (24) place Pr(G ≤ m)
on opposite sides of 1/2 at the two endpoints. This probability is continuous in b for fixed d, N .
For example, as t approaches a positive t0 , the maximizing vectors have bounded mean grade
by tEG ≤ d − E(t) ≤ d (test grade zero). Their tails are uniformly small in norm, so finite
dimensional truncation gives precompactness. Passing to the eigenvector equation at each site
along any converging subsequence gives the top eigenvector at t0 , since E is finite and convex,
hence continuous there. Simplicity gives the asserted continuity of the probabilities. Choose b
with Pr(G ≤ m) = 1/2.
6.3 Mass in the window and the cutoff
Write P = Pr(|G − m| ≤ L). A median alone would allow an arbitrarily small P . The gap
prevents this. If P < 1/4, each side outside the window has mass at least 1/4. The function
obtained by clipping (n − m)/L to [−1, 1] has variance at least 1/2. Indeed its mean squared
deviation from any a is at least ((1 − a)2 + (−1 − a)2 )/4. The middle expression in (23) is at
most dP/(2L2 ), since both ends of each edge of nonzero difference are in the window. Using
the gap, and including the case P ≥ 1/4, gives
P ≳ L2 /(d2 R2 ).

8

(25)


Lluis Eriksson

Optimized port based teleportation

Use the cutoff
qn = exp(−α(|n − m| − L)+ ) ,

fn = (qn − d−2 )+ ,

α = 2 log(d)/L.

It vanishes outside [N − 4L, N ], and ∥f v∥2 ≥ (1 − d−2 )2 P . On neighboring grades |fi − fj |2 ≤
Cα2 qi qj by the ratio bound e±α , since α ≤ 1 for large d. Thus the middle expression in (23) is
at most
Cα2 d∥qv∥2 ≤ 2Cα2 d(∥f v∥2 + d−4 ) ≲ α2 d∥f v∥2 ,
where (25) was used in the last step. Applying (20) to f v now yields


aN ≥ E(t) + t(N − 4L) − O(α2 d) ≥ dA(c) + B(c) − O R−2 d−1/3 (log d)2/3


by (22) and (19). Together with (21) and (5) this proves (4).

7 Constants at large port ratios
Take s = 1 − µc . From (14) and (2),
3π
R = √ (1 + O(s)),
5 2s

1 − A(c) =

s
+ O(s2 ),
5

s
B(c) = − + O(s3/2 ).
4

In particular R2 s → 9π 2 /50. Squaring (4), with B(c) = O(R−2 ), gives uniformly for c ≥ c0
c2 (1 − Fd∗ (N )) = c2 (1 − A(c)2 ) −


2c2 A(c)B(c)
+ Oc0 d−4/3 (log d)2/3 .
d

(26)

As c → ∞ the first term tends to 9π 2 /125 and the coefficient of 1/d tends to 9π 2 /100. This
proves the joint limit in Theorem 2. For each sufficiently large fixed d let N → ∞ in the bound
(26). Its left side tends to h(d)/d4 by the fixed dimension proof. The error bound is independent
of N , giving (1) and completing Theorem 1.
In particular λd = (9π 2 /125)d5 + (9π 2 /100)d4 + o(d4 ). For a moving ratio the full functions in
(26) matter. Replacing the leading function by its limit incurs an error of order 1/c in general,
which can exceed the correction in 1/d.
7.1 The cost of a target fidelity
The uniform error in (4) gives a port count on the entire range of fidelities bounded away from
zero.
Corollary 4. Fix 0 < q0 < 1. For q0 ≤ q < 1 define c by A(c)2 = q, and set R = c + 1/2.
Uniformly for these q,
Nd (q) = cd2 −


B(c)
d + Oq0 R(d log d)2/3 .
I1 (µc )

Proof. Differentiating A = µc + 2RI1 (µc ) using (2) gives A′ = I1 (µc ) > 0. The endpoint
limits are zero and one. For c bounded away from zero, (14) and compactness give A′ ≍ R−3 ,
|A′′ | = I0 (µc )/r′ (µc ) ≲ R−4 and |B ′ | ≲ R−3 wherever differentiable. The continuous function B
has at most one corner. Set x = c − B(c)/(dA′ (c)), so |x − c| ≲ R/d. Taylor’s theorem and the
Lipschitz bound give
√
A(x) + B(x)/d = q + O(R−2 d−2 ).
On a neighborhood of radius o(R) about x, the slope of A + B/d is bounded below by a positive
constant times R−3 for large d. Move x in either direction by KRd−4/3 (log d)2/3 and round the
resulting port counts outwards. For sufficiently large fixed K these changes dominate the error
in (4). Monotonicity then brackets Nd (q) as asserted.

9


Lluis Eriksson

Optimized port based teleportation

8 Finite checks and scope
The checks test the zero extension in (6) and the phase in (9). All use integer or rational
arithmetic. For d = 2, 3, 4, 5 and N = 9, 9, 8, 6 respectively, expanding the alternating lifts
gives 1, 15, 156, 1020 distinct output sites with repeated coordinates. Their incoming sums
vanish column by column. All entries of the resulting energy matrices equal those of d! (d2 I −
∗
UN
−1 UN −1 ). The factorial reflects the unnormalized lift.
At u = 0, the trace prediction before selecting the number of levels is P1/z (0) = z/8−1/4+o(1).
The following enclosures use the compression to the first 2z + 2 sites for a lower bound. For
an upper bound cut the last bond to the tail and add 1/2 at both ends of that bond. This
dominates the omitted coupling by the square of a difference, and the separated tail is strictly
negative. Sturm counts and bisection on the two finite matrices give the indicated closed
intervals.
z

8

Positive count
2
1000(P1/z (0) − z/8) [−245, −244]

16

32

5
10
[−244, −243] [−247, −246]

64

128

20
40
[−249, −248] [−251, −250]

A separate check tests the sign of the reflected order. For z ∈ {5, 11, 23, 47} and each integer
−2z ≤ k ≤ z, the same bracketing method with a cut at 4z + 8 counts levels above k/z. The
counts agree with the sign changes of Jj+k (z) starting at j = 0 and ending when j + k = z.
The signs follow by alternating series bounds after the terms decrease, and J−n = (−1)n Jn for
integral n. In particular the counts at −k/z and k/z differ by k for 0 ≤ k ≤ z.
The Lean proofs cover finite integer identities and implications, including the frame,
cancellation, lattice defect, localization identity, a bound on the mass of a window and growth
of norm ratios under the stated inequalities. The spectral analysis, interpolation, asymptotics
and application to quantum channels are proved in the text. Neither theorem depends on the
finite checks.

References
[1] M. Christandl, F. Leditzky, C. Majenz, G. Smith, F. Speelman and M. Walter. Asymptotic
performance of port based teleportation. Communications in Mathematical Physics 381 (2021). arXiv
1809.10751.
[2] NIST. Digital Library of Mathematical Functions, Chapter 10, Bessel functions.
[3] N. Filonov, M. Levitin, I. Polterovich and D. A. Sher. Uniform enclosures for the phase and zeros of
Bessel functions and their derivatives. SIAM Journal on Mathematical Analysis 56 (2024). arXiv
2402.06956v3.
[4] M. Mozrzymas, M. Studziński, S. Strelchuk and M. Horodecki. Optimal port based teleportation. New
Journal of Physics 20 (2018), 053006. arXiv 1707.08456.
[5] QIQCOP Zoo. High dimensional crossover of optimized port based teleportation. Record
op_25342dbb8d64e728 (2026).
[6] S. Yoshida, Y. Koizumi, M. Studziński, M. T. Quintino and M. Murao. One to one correspondence
between deterministic port based teleportation and unitary estimation. IEEE Transactions on
Information Theory 72 (2026). arXiv 2408.11902v3.
[7] S. Yoshida, H. Yoshida and M. Murao. Asymptotically optimal unitary estimation in SU(3) by the
analysis of graph Laplacian. arXiv 2509.20608 (2025).
[8] Y. Zhang. The high dimensional crossover of optimized port based teleportation. Working manuscript,
24 September 2026.

10

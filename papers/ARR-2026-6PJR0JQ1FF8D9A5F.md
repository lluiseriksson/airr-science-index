# Wilson loops, information curvature and Petz horizons: A gauge-curvature dichotomy for continuous SU(N) at fixed spacing

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6PJR0JQ1FF8D9A5F/](https://airr.science/papers/ARR-2026-6PJR0JQ1FF8D9A5F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6PJR0JQ1FF8D9A5F/ARR-2026-6PJR0JQ1FF8D9A5F-v1.pdf](https://airr.science/papers/ARR-2026-6PJR0JQ1FF8D9A5F/ARR-2026-6PJR0JQ1FF8D9A5F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6PJR0JQ1FF8D9A5F` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, astrau5gaugegravity
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266pjr0jq1ff8d9a5f.v1](https://n2t.net/ark:/77985/a1arr20266pjr0jq1ff8d9a5f.v1)

## How to Cite

> Lluis Eriksson (2026). Wilson loops, information curvature and Petz horizons: A gauge-curvature dichotomy for continuous SU(N) at fixed spacing. AIRR.SCIENCE, ARR-2026-6PJR0JQ1FF8D9A5F (v1). https://airr.science/papers/ARR-2026-6PJR0JQ1FF8D9A5F/

```bibtex
@article{arr_2026_6pjr0jq1ff8d9a5f,
  author  = {Lluis Eriksson},
  title   = {{Wilson loops, information curvature and Petz horizons: A gauge-curvature dichotomy for continuous SU(N) at fixed spacing}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6PJR0JQ1FF8D9A5F (v1)},
  url     = {https://airr.science/papers/ARR-2026-6PJR0JQ1FF8D9A5F/},
}
```

## Abstract

A finite superposition of winding Wilson loops gives a common experiment for electric flux, mutual information and discrete Petz convexity. On four periodic slabs we compute every cut spectrum, both Ollivier curvatures, and the sharp two-step weight of a specified matrix inclusion. For uniform flux the maximal matrix weight exceeds one precisely at N 4 for a fixed regular Petz metric. Retaining a fluctuating flux flag until the final scalar restriction forces the weight to zero. At N=2 the flux entropy and adjacent curvature fix the matrix threshold in our family. At every N 3 identical cut entropies can give opposite answers at unit weight. We characterize the compatible thresholds and give a finite-volume Wilson filter that preserves the family after projection. The choice of state, algebra and measurement is essential.

## Full Text

AIRR.SCIENCE · ARR-2026-6PJR0JQ1FF8D9A5F v1 [Mathematics] 19 Dec 2026

Wilson loops, information curvature
and Petz horizons
A gauge-curvature dichotomy for continuous SU(N ) at fixed spacing
Lluis Eriksson
Abstract
A finite superposition of winding Wilson loops gives a common experiment for electric flux,
mutual information and discrete Petz convexity. On four periodic slabs we compute every
cut spectrum, both Ollivier curvatures, and the sharp two-step weight of a specified matrix
inclusion. For uniform flux the maximal matrix weight exceeds one precisely at N ≥ 4 for a
fixed regular Petz metric. Retaining a fluctuating flux flag until the final scalar restriction
forces the weight to zero. At N = 2 the flux entropy and adjacent curvature fix the matrix
threshold in our family. At every N ≥ 3 identical cut entropies can give opposite answers at
unit weight. We characterize the compatible thresholds and give a finite-volume Wilson filter
that preserves the family after projection. The choice of state, algebra and measurement is
essential.

1

The experiment and the scope of the result

The center of SU(N ) is itself abelian. Its characters label N -ality. A separate source of entropy
is the dimension of an irreducible representation. Our construction makes both quantities visible
and allows their effects to be separated. It combines the extended-space decomposition of [1],
the raw logarithmic metric and walk of [4], and the second-order test of [5]. The arithmetic and
harmonic mixture and isotropic calculation follow [6]. We give finite proofs of the steps used
here.
Write N ≥ 2 for the matrix size and L for the depth of a chain of inclusions. In particular
GL below is the GN of [5] when that paper’s depth is N . The curvatures K have no units. The
parameter κ weights successive losses of Fisher information. These are different observables.
slab 0

slab 1

slab 2

slab 3

0

1

3
2
Periodic seam from slab 3 to slab 0
Two occupied paths are shown. Every seam contracts matching indices. The dual cycle has four
neighboring pairs. The F2 walk also uses both opposite pairs, drawn dashed, because the common
flux label carries information.

We work with vectors in the product Haar link Hilbert space, with the site Gauss law. The
groups are continuous even though the states have finite Schmidt rank. The Wall 1V trace
moments, Wall 1W straight transports and Wall 1X pushforward [7, 8, 9] motivate the construction.
Section 6 gives its precise relation to the interacting weight. We make no identification with the
unprojected Wilson vacuum, a continuum null deformation, a mass gap or an Einstein–Yang–Mills
equation.

2

The electric cut

On a periodic lattice take four consecutive nonempty slabs perpendicular to a spatial coordinate.
Their adjacency graph is the dual cycle C4 . There is room in the transverse directions for N
disjoint straight winding paths. Enlarge the periods as needed. Put normalized Haar on positive

1


links and use the inverse on reversal. A path segment in a slab has transport U . Its two ends lie
on successive interfaces. One can assign complete links to slabs or split a crossing link by the
isometry F (g) 7→ F (g1 g2 ), which preserves the Haar norm. We keep the indices at the resulting
interfaces. Products of independent Haar links have Haar law by translation invariance.
d = dR , use the functions
√ For a nontrivial unitary irreducible representation R of dimension
∗
d R(U )ij . They are orthonormal. Indeed averaging R(U )XR(U ) gives a commuting operator,
hence Tr(X)1/d by irreducibility and trace. The mean of R(U ) projects onto invariant vectors,
so is zero. Distinct irreducibles are orthogonal by the same intertwiner argument. Consequently
a single normalized Wilson character around the cycle is
d
X

Tr R(U0 U1 U2 U3 ) = d−2

3
O

|ij−1 , ij ⟩j ,

(1)

i0 ,...,i3 =1 j=0

with indices modulo four. This is a product of four normalized maximally entangled index pairs,
one per interface. Conjugation at the base point cancels inside the trace and all internal site
matrices cancel. The state is gauge invariant. Individual open indices transform under boundary
changes of frame.
General decomposition. For a pure gauge singlet with finite representation support, split
crossing links at distinct new vertices. Let λ be the oriented tuple of irreps across the cut,
Q
Dλ = e dλe , and Pλ its probability. The reduced density commutes with the independent new
vertex actions. Decomposing into isotypic components and applying Schur’s lemma gives
ρA =

M
λ

Pλ

1Dλ
⊗ σλ ,
Dλ

SA = H(λ) + E log Dλ + ES(σλ ).

Here H is Shannon entropy in nats. The formula follows by listing eigenvalues. On the local
invariant algebra with ordinary block traces the identity factors disappear. For any coarsening Z
by center charges, H(λ) = H(Z) + H(λ | Z). A fixed center character need not specify an irrep.
For any two slabs their information is the sum of the two single entropies minus their union
entropy in the same convention. If EA bounds the mean sum of cut Casimirs, any α > 0 with
P
P
finite Zα = λ exp(−α e Cλe ) gives
H(λ) ≤ αEA + log Zα
by nonnegativity of classical relative entropy on the chosen label set. Multiplicity entropy requires
its own control.
Specified state. Take R fundamental unless stated otherwise. In branch j = 1, . . . , N occupy
the first j winding paths with (1) and put constants on unused links. Denote the resulting
normalized vector by Vj . Use
Ψp =

N
X
√

pj Vj ,

b = H(p) > 0,

m=

j=1

X

jpj ,

t = 1 − p1 ,

0 < t < 1.

j

Probabilities can vanish except where explicitly excluded. Orthogonality already holds on any
one slab by the unused versus occupied segment. A center sheet multiplies all positive links
across one oriented seam by ζ1, ζ = exp(2πi/N ). It gives phase ζ j since the winding crosses
once per occupied path. Thus Z = j mod N is injective here, with j = N neutral. This is the
flux through one oriented seam. Summing oriented charges on the entire boundary of a slab
would cancel. The coherent state permits different global fluxes. Local proper marginals are
unchanged by dephasing that label.
We use two versions, indexed by h. For h = 0 use just Ψp . For h = 1 include one additional
maximally entangled pair of dimension d per seam in gauge-invariant multiplicity spaces. For
2


each end choose d unused disjoint plaquettes inside its slab, disjoint also from all other registers.
Basis vector i has a fundamental character on plaquette i and constants elsewhere. These
orthonormal singlets support the full matrix algebra on their span. Tensor the four pairs with
Ψp . This additional state is specified explicitly so that an experiment with no access to open
color indices is possible. It adds no flux through the seams.
Theorem 1 (Cut spectrum and energy). For any nonempty proper set A of slabs let cA count
seams between A and its complement. With w = (m + h) log d the nonzero extended spectrum
and entropy are
pj
(j+h)c
A
d

with multiplicity d(j+h)cA

(pj > 0),

SA = b + cA w.

(2)

inv = b + c h log d when
For the local invariant factors keeping electric labels and multiplicities, SA
A
internal pairs are included as pure factors or omitted together. The mean electric Casimir on
one seam is E = mCR . In the fundamental normalization Tr(T a T b ) = δab /2,

CF =

N2 − 1
,
2N


SA = b + cA

2N E
+ h log N.
N2 − 1


Proof. Tracing any nonempty complement kills the coherences between different labels. Within
a branch every crossing index pair leaves one normalized identity. Internal pairs are pure. This
gives (2) and the invariant result by removing only the cut representation factors. Equivalently
one may discard open color factors at each individual slab before taking unions, which gives the
same entropy here. The link quadratic electric operator acts on each occupied matrix coefficient
P
by a TRa TRa = CR 1 and annihilates constants. The sum commutes with the representation by
orthogonal change of generator basis. In the fundamental case its trace is (N 2 − 1)/2 [2]. Count
j occupied crossings, with no Hamiltonian prefactor.
The same counts apply for another nontrivial R. If its N -ality is k, the charge is kj mod N
and need not be injective. The full electric labels still distinguish the branches. For uniform p, the
center contribution is then log(N/ gcd(k, N )) and the remaining electric entropy is log gcd(k, N ).

3

Information transport on the dual cycle

Theorem 2 (Raw metric and both optimal costs). For the extended convention set a = b + 2w.
Then I01 = a, I02 = b, with cyclic translates. In the invariant convention replace w by h log d.
In either case the F2 distances dij = log(M/Iij ) for i ̸= j, dii = 0, are a metric precisely when
M > a and M b ≥ a2 . With r = log(M/a), s = log(M/b) and Z∗ = 2a + b, the non-lazy walk
Pi (j) = Iij /Z∗ off the diagonal has
W1 (P0 , P1 ) = r(2a − b)/Z∗ ,

K01 = 2b/Z∗ ,

(3)

W1 (P0 , P2 ) = sb/Z∗ ,

K02 = 2a/Z∗ .

(4)

Here Kij = 1 − W1 (Pi , Pj )/dij . These formulas hold for every admissible common calibration.
Proof. Single slabs and adjacent unions have two crossing seams. Opposite unions have four.
Subtract entropies using Theorem 1. Every triangle has sides r, r, s with r ≤ s. This proves the
metric test without path closure.
In units of 1/Z∗ the rows at 0 and 1 are (0, a, b, a) and (a, 0, a, b). Leave mass b each at 2 and
3. Send a from 1 to 0 and a − b from 3 to 2. At least 2a − b must cross parity at cost at least r
per unit. For row 2 the only move needed is b from 2 to 0. The potential (0, r, s, r) is 1-Lipschitz
by the triangle test. Its row difference in the source minus target direction is bs in these units
and bounds every cost below by summation against a plan. Thus both plans are optimal.

3


The raw distances agree with the weighted shortest paths of the cycle when s = 2r. Even
there the walk has an opposite-site jump. Replacing it by a nearest-neighbor walk changes the
experiment. A deterministic flux gives b = 0 and no finite opposite distance by this rule.
For d > 1 the pair (b, K01 ) recovers the electric mean in the extended convention by the
identity


b
2
m=
− 3 − h.
(5)
4 log d K01
Consequently 2b/(3b + 4(N + h) log d) ≤ K01 ≤ 2b/(3b + 4(1 + h) log d). At fixed b, h, d, raising
E strictly decreases K01 and increases K02 = 1 − K01 /2 when CR > 0. No monotonicity at
uncontrolled b is implied.

4

Which algebra sees a horizon?

On a finite direct sum of matrix algebras with faithful density ρ, use the ordinary sum of matrix
traces. For a normalized symmetric operator monotone f on (0, ∞), f (1) = 1 and f (x) = xf (1/x).
On centered self-adjoint observables and Hermitian tangents Y vanishing on the identity use the
dual pair [3, 5]
∥A∥2ρ,f =

X

λj f (λi /λj )|Aij |2 ,

i,j

|Y (A)|2
2 .
A̸=0 ∥A∥ρ,f

Qρ (Y ) = sup

The sum runs within eigenbasis blocks. The empty supremum is zero. For unital nested algebras
M0 ⊃ · · · ⊃ ML with proper last inclusion, restrict state and tangent and call the resulting
forms Qi . The F4B requirement at weight κ ≥ 0 is
Qi−1 − Qi ≥ κ(Qi − Qi+1 )

(1 ≤ i < L)

for every top tangent,

GL (κ) =

L−1
X

κj .

(6)

j=0

This is a second-order condition. No full relative-entropy inequality is inferred.
Proposition 3 (Finite horizon and flux obstruction). Set cf = 2f (0+ ). Success implies
cf GL (κ) ≤ 1, strictly if cf < 1. For cf > 0 this gives GL (κ) ≤ 1/(2f (0+ )). If a nonconstant
common classical flag in the centralizer of the top state survives through ML−1 and ML = C1,
then for L ≥ 2 only κ = 0 succeeds.
Proof. We recall the finite argument of [6]. Operator monotonicity gives scalar concavity. Indeed
rotate diag(x, y) to make its first entry a = λx + (1 − λ)y. It is bounded above by diag(a + ϵ, B)
for large B by the determinant test. Apply f , take the first entry and use continuity of operator
monotone functions as ϵ decreases to zero. The chord from zero to one and symmetry give the
lower estimate below. For the upper estimate apply concavity at the convex combination of
x, 1/x with weights 1/(1 + x), x/(1 + x). Together these give
cf (1 + x)/2 + (1 − cf ) min(x, 1) ≤ f (x) ≤ (1 + x)/2.
In particular 0 ≤ cf ≤ 1. Thus for a nonzero centered observable A, cf ω(A2 ) ≤ ∥A∥20,f with
strict inequality if cf < 1, and ∥A∥2L−1,f ≤ ω(A2 ) when A ∈ ML−1 .
Choose such an A in ML−1 orthogonal to the centered last algebra in the top inner product,
possible by proper inclusion. Its top Riesz functional, extended by zero on the identity, has
QL = 0, Q0 = ∥A∥20,f and QL−1 ≥ Q20 /∥A∥2L−1,f ≥ cf Q0 . The losses Di = Qi − Qi+1 obey
Di ≥ κDi+1 . Summing backwards gives Q0 ≥ GL QL−1 . This proves the bound, vacuous for
cf = 0.
For a centered flag A commuting with the density, Y (B) = ω(AB) restricts to the same
Riesz prescription at all levels containing A, since ω(AB) = ω(BA) there. Thus Qi = ω(A2 ) > 0
up to the penultimate level and QL = 0. The last step fails for κ > 0. Zero succeeds by Petz
monotonicity under restriction [3, 5]. For a purely classical flag the same calculation is ordinary
Fisher information.
4


Two measurements on the same vector. The proper slab marginal stores the classical
flag j. For example take the direct sum of its support blocks, followed by the flag algebra and
then scalars. Each occupied block has positive density on its support. The flag is central and
Proposition 3 gives zero. This uses a marginal. A pure global density is not faithful on the full
matrix algebra.
For a different inclusion take an oriented neighboring pair x, y = x + 1 and d ≥ 2. At h = 0
read in branch j ≥ 2 the outgoing index of path 2 at x and its matching incoming index at y. In
branch 1 read instead the incoming index at x and the incoming index at y on path 1. They
belong to independent bonds. Each local matrix acts on the selected factor in each occupied
block, by the same matrix in fixed bases, with identities elsewhere. These are commuting unital
representations on the product of the local supports. The joint represented matrix algebra has no
independent flag observable. This is a measurement in extended factors and requires a boundary
frame. In particular a matrix acting on one color index need not commute with the gauge action.
For h = 1 the same protocol uses only the invariant registers. Read the matching outgoing and
incoming pair when j ≥ 2, and the two incoming registers when j = 1. The local projectors onto
j are electric observables and the register matrices act on singlets. This realizes the measurement
inside the local gauge-invariant algebras. In both cases tracing the other slabs kills cross terms.
No conditioning on a successful outcome is needed in this readout. The represented state and
test are
ρt = tP +(1−t)1/d2 ,

P = |Φd ⟩⟨Φd |,

|Φd ⟩ = d−1/2

X

|i, i⟩,

Md ⊗Md ⊃ 1⊗Md ⊃ C1. (7)

i

Indeed the unmatched pair has product tracial state. Bases on matching ends are dual. The
restriction is faithful for t < 1 and its marginal is tracial. The test allows all traceless matrix
tangents on (7), including directions transverse to the preparation family. The use of j = 1 as
the switch is a choice. Switching on another subset gives its probability instead.
Theorem 4 (Exact response and joint bounds). Set z = d2 , y = (1 − t)/z, x = y + t. The
largest weight in (7) is
κ∗ = ηf−1 − 1,

ηf = 2yf (x/y) + (z − 2)y.

(8)

Any chain with that same top, penultimate and scalar last algebra must satisfy GL ηf ≤ 1. At
depth two this condition suffices. For
fc (u) = c(1 + u)/2 + (1 − c)2u/(1 + u),

0 ≤ c ≤ 1,

one has cf = c and
1 − ηc = (1 − c)

zt2
.
2 + (z − 2)t

(9)

For c < 1 the response increases strictly with t and d for 0 < t < 1. With m recovered from (5),
let kd (t) denote this κ∗ at fixed c. Then


kd

m−1
N −1


≤ κ∗ ≤ kd (min{1, m − 1}),

H2 (t) ≤ b ≤ H2 (t) + t log(N − 1),

(10)

where H2 is binary entropy in nats and endpoint values use limits, possibly infinite.
Proof. For traceless Hermitian B set A = 1 ⊗ B, v = Tr(B 2 )/d. Then P AP = 0, Tr(P A2 ) = v
and Tr A2 = zv. Each of the two cross blocks has squared Hilbert–Schmidt norm v. The
remaining block contributes (z − 2)v. The top norm squared is ηf v, the marginal norm squared
is v. By finite Hilbert duality restriction on tangents has squared norm ηf , attained by the Riesz
functional of an included observable. Summing losses for this tangent proves the necessity. For
two steps Q2 = 0 and Q1 ≤ ηf Q0 prove sufficiency.
5


The harmonic term is operator monotone by inversion order applied to 2 − 2/(1 + u). The
arithmetic term gives η = 1. The difference at the cross blocks is (x + y) − 4xy/(x + y) =
(x − y)2 /(x + y), giving (9). The derivatives of zt2 /(2 + (z − 2)t) in t, z have respective numerators
P
zt(4 + (z − 2)t) and 2t2 (1 − t) over the squared denominator. Finally m − 1 = j≥2 (j − 1)pj
lies between t and (N − 1)t. Entropy splits into H2 (t) and t times the conditional entropy on
2, . . . , N . This proves (10).
Exact compatibility at fixed geometry. There is a finite test beyond the separate bounds.
Fix the extended data b, K01 , d > 1, N, h and use (5). For a proposed 0 < t < 1, put
u = 1 + (m − 1)/t,

v = (b − H2 (t))/t.

Exactly the following conditions are needed. First 2 ≤ u ≤ N . Next v must lie between the least
and greatest entropy on {2, . . . , N } with mean u. The minimum is the least binary entropy of
the two-point laws bracketing u with that mean, including the point mass for integral u. At an
P
λj
endpoint the maximum is zero. Otherwise it is log N
j=2 e − λu, with λ chosen to give mean u.
Indeed these are the conditional mean and entropy. Three positive probabilities admit a
nonzero variation preserving mass and mean. Continuing to an endpoint in each direction and
using concavity yields a minimizer on at most two points. For the maximum the exponential law
has strictly increasing mean with derivative its variance, and its optimality follows from relative
entropy. A segment joining the two optimizers realizes every intermediate entropy by continuity.
Conversely attach mass 1 − t at 1. This proves sufficiency, allowing zero probabilities. Together
with (8) it determines the whole response set without assuming it is an interval.

5

Gauge-curvature dichotomy

Theorem 5. Use fundamental paths, the routing rule (7) and c = 1/4. For uniform p set
∗
ZN
= 2N + 5 + 4h,

D = N (N − 1)2 ,

B = N 2 (N − 1) + 2.

Then in extended factors
S{0}
= N +2+2h,
log N

4B
< 4.
4B − 3D
(11)
The matrix test passes κ = 1 precisely for N ≥ 4. For general laws the extended entropy and
curvature data (b, K01 ) fix κ∗ at N = 2. For every N ≥ 3 there are two full-support laws with
identical entropies for every slab cut, identical electric mean and identical F2 geometry, for which
one passes κ = 1 strictly and the other fails. The last statement holds for either h, including the
invariant realization of the matrix test at h = 1.
K01 =

2
∗ ,
ZN

K02 = 1−

1
∗ ,
ZN

κ∗ =

3D
,
4B − 3D

G2 (κ∗ ) =

Proof. Uniformity gives b = log N , m = (N + 1)/2 and t = (N − 1)/N . Substitute in (3), (4)
and (9). The fraction in (9) before 1 − c is D/B, and B − D = N (N − 1) + 2 > 0. The unit test
reduces to 3D ≥ 2B, or N (N − 1)(N − 3) ≥ 4. For N = 2, (5) gives t = m − 1 for any allowed p.
For N ≥ 3 normalize the following rows separately, with A = N 4 and r0 = N − 3 trailing
ones in each row. We use
(A, 3A, 2A, 1, . . . , 1),

(2A, A, 3A, 1, . . . , 1).

They are permutations, and their first three unnormalized first moments are both 13A. Thus
b, m coincide and Theorems 1 and 2 apply with the same M . For t = P/Q, z = N 2 , the strict
unit test reads
zP (3P − 2Q) > 4Q(Q − P ).
(12)

6


Here Q = 6A + r0 . The first P = 5A + r0 gives t ≥ 5/6, which passes already at z = 4. For the
second P = 4A + r0 , 3P − 2Q = r0 and zr0 < 8A = 4(Q − P ). Since P < Q, it fails strictly. At
N = 3 these weights are 225/151 and 9/11. The states have different electric label distributions.
Equality of entropies does not imply equality of spectra.
N

CF

E

K01 , K02 at h = 0

K01 , K02 at h = 1

κ∗

G2 (κ∗ )

flag κ∗

2
3
4

3/4
4/3
15/8

9/8
8/3
75/16

2/9, 8/9
2/11, 10/11
2/13, 12/13

2/13, 12/13
2/15, 14/15
2/17, 16/17

1/3
9/11
27/23

4/3
20/11
50/23

0
0
0

Controls and interpretation. Take the same path occupancy with charge-one U (1) characters.
Then d = 1, the common integer flux still has entropy b, and both curvatures are 2/3. The flag
test has weight zero. A one-dimensional color factor gives no proper matrix-to-scalar step and
has no threshold of the type (8). For a matched invariant control one may append a pair of
dimension N per seam using the same singlet encoding with U (1) plaquettes. This gives the
same routed κ∗ as SU(N ) at h = 1. At uniform flux its curvatures are 2/7, 6/7, exactly the
invariant-algebra values for h = 1 in the nonabelian family. For h = 0 the invariant values are
2/3, 2/3. Hence the shifts in the extended geometry measure the representation term at fixed
flag and register content.
√
A spin control uses a binary shared GHZ label, (|0000⟩ + |1111⟩)/ 2, and a spin-1/2 Bell pair
per seam. Each slab holds a flag qubit and two bond qubits. Its two informations are 3 log 2, log 2.
One label selects paired indices and the other selects unmatched indices, yielding K01 = 2/7,
K02 = 6/7 and κ∗ = 1/3. At fixed t the increase in the matrix threshold with d follows from
Theorem 4. A spin network with enough qubits can encode the same finite matrices. The group
alone fixes neither curvature nor threshold. Even the endpoint ceiling 1/cf is independent of the
group.

6

Wilson weights and straight-link blocking

The following operation connects the formulas to a positive-coupling weight without assuming
its vacuum wavefunction. On a finite four-dimensional periodic rectangle use the Wall 1X
normalization
"
#
X
ℜ Tr U∂p
Wβ (U ) = exp −β
1−
,
β ≥ 0.
N
p
This differs from the Wall 1V positive exponential convention by a scalar. Take each of the four
slabs to be one coarse spacing in the winding direction, with sufficiently many transverse sites.
Let RD replace retained links by aligned disjoint straight products of length D = 128k , with
periods divisible by D and at least four coarse sites per direction. The case D = 1 is allowed. Use
either version of the coarse branch vectors, including their common registers if present, and pull
them back by RD . Denote these vectors by Fj and let Π project onto their span. The pullback
is an isometry on coarse functions by independence and Haar invariance, and the paths split at
the same slab boundaries. Internal factors can be placed wholly in their assigned slab.
Proposition 6 (Projected Wilson filter). Multiplication by Wβ followed by Π and normalization
maps any of our superpositions to the same family with
Z

wj =

|Fj |2 Wβ dU,

pj wj2
p′j = P
2,
i pi wi

e−2βnp ≤ wj ≤ 1,

(13)

where np counts fine plaquettes. Each wj is the expectation integral of the coarse squared branch
against the unnormalized Wall 1X pushforward. All preceding conclusions apply with p′ in place
of p.
7


Proof. A center sheet cutting one fine seam preserves product Haar and the action, since
every crossing plaquette has opposite sheet factors. The internal registers are neutral and
the fundamental branches transform with distinct phases ζ j . The matrix element ⟨Fi , Wβ Fj ⟩
therefore vanishes for i =
̸ j. The diagonal elements obey the bounds by 0 ≤ 1 − ℜ Tr(U )/N ≤ 2.
Orthogonality gives (13). The integral identity is the definition of pushforward, with the successive
straight products of [8, 9] composing by associativity. No small-field restriction enters.
In particular the squared norm after this contraction is at least e−4βnp . Any desired output
law is attained by input weights proportional to p′j /wj2 . This is an existence statement that can
require evaluating interacting integrals. The filter is a declared preparation with postselection.
Squaring the amplitudes in (13) is essential. The result gives no entropies of the unprojected
interacting state.
There is also a local version of the estimate. If the coarse pushforward density is exp(c +
P
P
|A|
A̸=∅ KA ) with real interactions and maxe
A∋e 4 ∥KA ∥∞ ≤ ϵ, let S contain the coarse
supports of all the branches. Removing the terms meeting
S changes the logarithm by at most
R
|S|ϵ/4. The remaining integral is independent of j since |Fj |2 = 1 on the coarse support. Hence
e

−|S|ϵ

p′j
≤
≤ e|S|ϵ
pj

(pj > 0).

Indeed each wj is within factors e±|S|ϵ/4 of a common integral. Square and normalize. In the
full Haar regime of the main recursion of [9] one may insert its reported ϵ = 1536β 2−126k for
β ≤ 1/8192, conditional on that upstream estimate. This estimate is unnecessary for Proposition
6. We use no weak-coupling extrapolation.
Corollary 7 (Stability under the filter). Use δ = 4βnp , or the smaller of this and |S|ϵ when the
local estimate applies. Write R = eδ and
b− = max(0, b/R − δ),

b+ = Rb + δ,

m− = max(1, m/R),

m+ = min(N, Rm).

For the fundamental extended state with admissible calibration after filtering,
2b−
2b+
′
≤ K01
≤
,
3b− + 4(m+ + h) log N
3b+ + 4(m− + h) log N

t
Rt
≤ t′ ≤
.
t + R(1 − t)
Rt + 1 − t

For the two N = 3 witness inputs in Theorem 5, R ≤ 11/10 guarantees respective filtered
thresholds at least 16875/11917 and at most 3267/3709. Equality of their filtered geometries is
not asserted.
Proof. Both estimates give R−1 ≤ wi2 /wj2 ≤ R. Divide the weighted mass on j ≥ 2 by that at 1
to bound the new odds between R−1 and R times the old odds. This proves the bounds on t′ . In
the two examples use t′ ≥ 50/61 and t′ ≤ 11/16, respectively, in (9). Also p′j /pj is in the same
factor interval on the support, hence m− ≤ m′ ≤ m+ . In
b′ =

X

p′j log(1/pj ) −

pj >0

X

p′j log(p′j /pj )

pj >0

the first sum lies between b/R and Rb, and the second has magnitude at most δ. Substitute
these bounds into (3), increasing in b and decreasing in m.

7

Verification and proof boundary

The replay command is ./check.sh. The exact program verify_zero_float.py uses integers
and fractions. It checks the uniform identities for 2 ≤ N ≤ 128, feasible transport plans and dual
potentials, the one-path Schmidt blocks for all proper slab cuts at N = 2, 3, 4, and partial traces
8


of the Petz covariance on a full traceless local matrix basis at those sizes. Real matrix units
span the complexified space. Tensoring path spectra and identifying the continuous Haar basis
are paper steps. The separate mpmath.iv calculation at 80 decimal digits encloses logarithmic
entropy and geometry identities. Interval residual checks are numerical consistency tests. The
general identities follow from the proofs above.
Lean declarations in U5

What the kernel checks

What remains in the paper

charge, doubledLanes,
casimirBudget, entropyMI

Residue injectivity, triangular
count, scaled Casimir
substitution, entropy subtraction
Mass and cost inequalities from
balances, row arithmetic,
denominator comparison
Zero-loss obstruction and cleared
polynomial identities and
comparisons, including the
uniform unit test
Cleared signs under the stated
ratio and tail hypotheses
Induction for any depth given the
Cone laws, successive losses and a
final loss floor

Haar orthogonality, center action,
generator normalization, reduced
spectra
Metric test, identification of flows,
optimal plans and real logarithms

parityPlan, parityCost,
oppositeCost, uniformRow,
curvatureShift
centerLoss, harmonicGap,
defectGap, horizonTest,
horizonStrict, threshold,
ranks
positiveBranch,
negativeBranch, tailBound
telescope, horizon

Choice of algebras, matrix
restriction, Petz duality,
substitution of the spectrum
Equal moments, distributions and
identification of the sign test
Real interpretation, choice of
tangent, proof of the floor and
cancellation of positive total loss

Lean 4.36.0 imports only Init. Integer inequalities are cleared versions, with the analytic
arguments supplied separately. The audit checks all 21 named theorems for dependencies
outside propext and Quot.sound. No end-to-end formalization of the physical model, entropy
optimization or Wilson filter is claimed.

References
[1] W. Donnelly, Decomposition of entanglement entropy in lattice gauge theory, Phys. Rev. D
85, 085004 (2012), arXiv:1109.0036.
[2] H. E. Haber, Useful relations among the generators in the defining and adjoint representations
of SU(N), SciPost Phys. Lect. Notes 21 (2021), arXiv:1912.13302.
[3] D. Petz and C. Ghinea, Introduction to quantum Fisher information, arXiv:1008.2417.
[4] L. Eriksson, Exact geometry and curvature ambiguity of quantum mutual information, F2
working manuscript, Sections 1 and 5.
[5] L. Eriksson, Universal Petz-Metric Obstructions, Exact Spectral Duality, and Entanglement
Thresholds for the Discrete Quantum Null Energy Condition, F4B, Theorems 1.1 and 1.2.
[6] L. Eriksson, Clock resolution and Petz horizons in a quantum network, U1 working
manuscript, modular test and depth dichotomy.
[7] L. Eriksson, Wall 1V, Product Haar SU(N) on the four-dimensional Wilson lattice, project
report and Moments.lean.
[8] L. Eriksson, Wall 1W, straight-link axial reblocking and retained Wilson rectangles, working
manuscript.
[9] L. Eriksson, Wall 1X, iterated axial reblocking, working manuscript, main theorem and
Section 2.

9

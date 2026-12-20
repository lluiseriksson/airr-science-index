# A volume-uniform strong-coupling mass gap for SU(k) lattice Yang-Mills theory in Lean 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3D3MXHMDWF9XV8G8/](https://airr.science/papers/ARR-2026-3D3MXHMDWF9XV8G8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3D3MXHMDWF9XV8G8/ARR-2026-3D3MXHMDWF9XV8G8-v1.pdf](https://airr.science/papers/ARR-2026-3D3MXHMDWF9XV8G8/ARR-2026-3D3MXHMDWF9XV8G8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3D3MXHMDWF9XV8G8` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Functional analysis
- **Keywords:** lattice Yang-Mills, strong-coupling mass gap, Wilson transfer operator, Osterwalder-Schrader reconstruction, cluster swap, Peter-Weyl, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.25/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263d3mxhmdwf9xv8g8.v1](https://n2t.net/ark:/77985/a1arr20263d3mxhmdwf9xv8g8.v1)

## How to Cite

> Lluis Eriksson (2026). A volume-uniform strong-coupling mass gap for SU(k) lattice Yang-Mills theory in Lean 4. AIRR.SCIENCE, ARR-2026-3D3MXHMDWF9XV8G8 (v1). https://airr.science/papers/ARR-2026-3D3MXHMDWF9XV8G8/

```bibtex
@article{arr_2026_3d3mxhmdwf9xv8g8,
  author  = {Lluis Eriksson},
  title   = {{A volume-uniform strong-coupling mass gap for SU(k) lattice Yang-Mills theory in Lean 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3D3MXHMDWF9XV8G8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3D3MXHMDWF9XV8G8/},
}
```

## Abstract

In 3+1 dimensions the normalized Wilson transfer operator on a periodic spatial torus (Z/NZ)^3 reduces the norm of every vector orthogonal to the vacuum by at least a factor of two per step for 0 < beta <= (1/4) log(393/392), uniformly in all color counts k >= 2 and torus sides N >= 2 for gauge group SU(k). We present the self-contained proof formalized in Lean 4.29.0-rc6. On an arbitrary finite spatial multigraph, for k >= 2 and any beta > 0, the projected transfer has strictly positive norm if and only if the graph contains a cycle. A two-copy cluster swap on individual Haar links cancels every disconnected term in the covariance without polymer or character expansions, a first-use bond-peeling induction bounds connection weights via a local load parameter, and an even-time Cauchy-Schwarz self-improvement lemma removes the volume prefactor. We also formalize finite-volume Osterwalder-Schrader Hamiltonian reconstruction (mass gap >= log 2, unbounded above, translation kernel N*Z^3), a subsequential discrete-time thermodynamic limit with a uniform plaquette variance lower bound, and equivariant Peter-Weyl harmonic analysis on SU(k). All 252 audited Lean oracle readouts depend only on standard axioms and all 14 core theorem modules pass leanchecker -v kernel replay, accompanied by an AST=(0,0,0) zero-float verifier and 29/29 pytest controls. The physical strong-coupling lattice mass gap is classical (Osterwalder-Seiler 1978); all bounds are in lattice units at fixed spacing, and weak coupling, the continuum limit, and the Clay Millennium Problem on R^4 remain open.

## Full Text

AIRR.SCIENCE · ARR-2026-3D3MXHMDWF9XV8G8 v1 [Mathematical physics] 13 Dec 2026

A volume-uniform strong-coupling mass gap
for SU(k) lattice Yang-Mills theory in Lean 4
Lluis Eriksson
Independent Researcher, Östersund, Sweden · editor@airr.science
Verification package, Lean 4 oracle logs, and exact certificates (MIT, v1.0.1): https://github.com/
lluiseriksson/sun-strong-coupling-mass-gap-lean4

Abstract In 3 + 1 dimensions the normalized Wilson transfer on a periodic spatial torus of

side N reduces the norm of every vector orthogonal to the vacuum by at least a factor of
two per step for 0 < β ≤ 41 log(393/392). The estimate holds for all k, N ≥ 2 with gauge
group SU(k ). We give the proof formalized in Lean 4. On a finite spatial graph, for k ≥ 2
and any β > 0, the projected transfer has positive norm exactly when the graph contains
a cycle. A swap between two independent copies of a finite path cancels every term that
fails to connect its ends. Cauchy-Schwarz on the real physical Hilbert space then removes
a volume factor from the covariance estimate. We describe the finite-volume Hamiltonian,
the discrete transfer in a subsequential thermodynamic limit, and the separate equivariant
Peter-Weyl formalization. All mass bounds are in lattice units at fixed spacing.

1 The uniform estimate
The transfer of interest advances one unit of Euclidean time. Space is periodic, time is
open, and both ends of a finite time interval carry the positive vacuum wave function.
We write T for the transfer divided by its vacuum eigenvalue, Ω for its unit vacuum, and
PΩ v = ⟨Ω, v⟩Ω. Section 2 constructs these objects.
Theorem 1 (Periodic spatial tori). Let k ≥ 2 and 0 < β ≤ β ∗ := 14 log(393/392). For every

N ≥ 2, on the physical real Hilbert space of the Wilson system on (Z/NZ)3 with group
SU(k ), the positive self-adjoint transfer has fixed space RΩ and satisfies
0 < ∥ T − PΩ ∥ ≤ 12 ,

∥ T n − PΩ ∥ ≤ 2−n

( n ∈ N),

specR T ⊆ {1} ∪ [0, 12 ].

(1)

Here N includes zero. With m N = − log∥ T − PΩ ∥ the estimate gives m N ≥ log 2. Strict
positivity ensures m N is finite for each volume. It supplies no common upper bound
on m N . The proof in Section 8 needs no assumed clustering estimate or density of a
distinguished family of Wilson loops.
Historical scope. The strong-coupling lattice mass gap is classical. Wilson introduced
the lattice formulation [1], and Lüscher constructed a strictly positive physical transfer
matrix [2]. Osterwalder and Seiler (1978) [3] established physical positivity and the
positive self-adjoint transfer framework, proved existence and analyticity of the strongcoupling infinite-volume limit, and obtained Wilson’s confinement bound. Their strongcoupling analysis is the historical foundation for the lattice mass gap considered here.
Our contribution is a machine-checked proof with an explicit sufficient window β ≤ β ∗ =
1
−4
4 log(393/392) ≈ 6.37 × 10 , an operator estimate on the completed space, and a graph
criterion for nontrivial fluctuations. Quantitatively, our window β ∗ is orders of magnitude
1


Lluis Eriksson

Strong coupling on spatial tori

smaller than classical cluster-expansion radii and the uniform gap floor m N ≥ log 2
does not track the physical strong-coupling growth m( β) ∼ log(1/β); likewise, our
subsequential limit in Theorem 13 is strictly weaker than the unique analytic infinitevolume limit with exponential clustering proved by Osterwalder and Seiler in the same
regime. We make no priority claim for the physical phenomenon. Weak coupling and
the continuum limit remain open here. The Clay Millennium Problem on R4 remains
open [4].

2 A spatial graph and its vacuum
Let G have finite sets V, E, F of vertices, stored edges and faces. An edge e goes from
s(e) to t(e). A face p specifies a base vertex and a closed word in edges with signs. An
edge read against its orientation contributes the inverse link. The ordered product around
the word is U p ( x ). This convention allows loops, parallel edges, repeated traversals and
disconnected graphs. The list of faces may be empty.
Set K0 = SU(k ), X = K0E , and let µ be product probability Haar measure. The gauge
group G = K0V acts by
1
( a · x )e = as(e) xe a−
.
t(e)
In a walk the interior factors telescope. Consequently a closed holonomy transforms by
conjugation at its base. Left and right invariance of Haar measure give invariance of µ.
Define
L2 ( X,µ;R)
M = C ( X, R)G ,
HG = {[ f ] : f ∈ M}
.
Here [ f ] denotes the class of f . Every nonempty open subset has positive measure, so
equality of continuous representatives in L2 implies pointwise equality. This fact will
detect a single fluctuating loop.
2.1 The transfer kernel

Use the positive-sign Wilson weight with normalized trace h( g) = Re tr( g)/k. Unitarity
gives |h| ≤ 1 and h( g−1 ) = h( g). For β ≥ 0 put
VF ( x ) = ∑ h(U p ( x )),


β
D ( x ) = exp 2 VF ( x ) ,

p∈ F


A( x, y) = exp β ∑ h( xe ye−1 ) ,

K ( x, y) = D ( x ) A( x, y) D (y).

(2)

e∈ E

We also denote by K the integral operator with measure µ. Its continuous symmetric
kernel is invariant under the same gauge on both arguments. Thus K preserves M by
change of variables and acts on HG by continuity. Indeed the kernel supremum bounds
its L2 operator norm since µ has mass one. The two half weights in (2) give one full
spatial action at every interior slice.
2.2 Construction by normalized iteration

The normalization is by a single scalar. To see its existence, take 0 < a ≤ K ( x, y) ≤ b on
the compact square, for example a, b = exp(∓ β(| E| + | F |)) in increasing order. For g > 0

2


Lluis Eriksson

Strong coupling on spatial tori

continuous and lgR≤ f ≤ ug, set c =
then using Kg ≤ b g dµ, gives

R

f dµ/

R

g dµ. Applying K to f − lg and ug − f ,

a
Kf
a
l + (c − l ) ≤
≤ u − ( u − c ).
b
Kg
b

(3)

The new interval lies inside the old one and has width (1 − a/b)(u − l ). For f j = K j 1 the
ratios f j+1 / f j therefore lie in intervals of width (b − a)(1 − a/b) j and lower endpoint at
least a.
Fix the identity field o and set g j = f j / f j (o ). Comparison with the integral of f j−1 gives
a/b ≤ g j ≤ b/a, also true for j = 0. Dividing the ratio at x by that at o yields

∥ g j +1 − g j ∥ ∞ ≤

b
(b − a)(1 − a/b) j .
a2

The uniform limit g is strictly positive and belongs to the closed invariant subspace M of
C ( X, R). Passing to the limit in Kg j = (Kg j )(o ) g j+1 gives Kg = λg with λ = (Kg)(o ) > 0.
We use
ψ = g/∥ g∥2 ,
Ω = [ ψ ],
T = λ −1 K H ,
S = T − PΩ .
(4)
G

In particular TΩ = Ω and TPΩ = PΩ T = PΩ . The normalizing scalar need not equal
each individual row mass. WhenRD varies, its minimum and maximum occur at fields
with distinct row masses. Indeed A( x, y) dµ(y) is constant by Haar invariance, and the
positive weighted average of D (y) lies strictly between its extrema by full support. Thus
a constant vacuum would be impossible.

3 Positivity, fixed volume and topology
Three issues arise separately. The kernel is pointwise positive. The quadratic form must
be positive even on the completion. Finally the vacuum complement can be zero. We
treat the latter two issues explicitly.
Lemma 2 (Strict quadratic positivity). For every finite G, k ≥ 1, β > 0 and 0 ̸= v ∈ H G ,

⟨v, Tv⟩ > 0.
Proof. Let ϕi run over the real and imaginary parts of the matrix entries of the stored
1
∗
links, and set τ = β/k. Since y−
e = ye , the kinetic kernel is


A( x, y) = exp τ ∑ ϕi ( x )ϕi (y) .
i

Expand the exponential uniformly on X 2 . The term of degree j in the quadratic form on
[ f ] is a sum over ordered j-tuples of squares of the moments of D f , each with coefficient
τ j /(λj!). In particular for any one monomial M = ϕi1 · · · ϕi j , including M = 1 for j = 0,
τj
2
⟨v, [ DM]⟩ L2 ≤ ⟨v, Tv⟩.
λj!

(5)

The computation proves this for v = [ f ] with f ∈ M. Continuity extends each inequality
to HG . The vector [ DM] may lie in the ambient L2 only, which is why the left pairing is
taken there. If the right side were zero, v would be orthogonal to D times the algebra
3


Lluis Eriksson

Strong coupling on spatial tori

generated by the coordinates. This unital real algebra separates points. Stone-Weierstrass
and continuity of multiplication by D give orthogonality to every [ Du] with u continuous.
Taking u = f /D and using density gives v = 0.
□
The transfer package. Write Gap( T, Ω, q) for the Lean proposition TransferGap. It
includes symmetry, ∥Ω∥ = 1, TΩ = Ω, self-adjointness, nonnegative quadratic form,
∥S∥ ≤ q < 1, and

∥ T n − PΩ ∥ ≤ qn

( n ≥ 0),

Tv = v

1 ∈ specR T ⊆ {1} ∪ [0, q],
v = ⟨Ω, v⟩Ω.

⇐⇒

(6)

Once the one-step bound holds, these conclusions follow by splitting off the fixed line.
On Ω⊥ the positive restriction has spectrum in [0, q]. For n ≥ 1 we have T n − PΩ = Sn .
At n = 0 the difference is the orthogonal projection I − PΩ , of norm at most one.
Proposition 3 (Fixed graph). For k ≥ 1 and β > 0, every finite spatial graph satisfies

Gap( T, Ω, 1 − exp(−2| E| β)).
Proof. Write a0 = e−|E| β , b0 = e|E| β , and q = 1 − a0 /b0 . These bounds concern A alone.
The remainder kernel

R( x, y) = λ−1 D ( x ) A( x, y) − a0 D (y)
satisfies 0 ≤ R ≤ qK/λ pointwise, hence Rψ ≤ qψ. Weighted Cauchy-Schwarz gives

| R f ( x )|2 ≤ ( Rψ)( x )

Z

R( x, y) | f (y)|2 /ψ(y) dµ(y).

Integration, symmetry and a second use of Rψ ≤ qψ yield ∥ R f ∥2 ≤ q∥ f ∥2 . On HG the
subtracted operator is ( a0 /λ)⟨[ D ], ·⟩[ D ].
For v ⊥ Ω choose c = ⟨[ D ], v⟩/⟨[ D ], Ω⟩, with positive denominator. The subtracted
operator vanishes on v − cΩ. Since Tv ⊥ Ω,

∥ Tv∥2 + c2 = ∥ R(v − cΩ)∥2 ≤ q2 (∥v∥2 + c2 ).
Thus ∥ Tv∥ ≤ q∥v∥, and projection gives ∥S∥ ≤ q. Lemma 2 and (6) complete the
proof.
□
3.1 When is there a fluctuation?

The predicate G.HasCycle means that some edge e admits a walk from t(e) back to s(e)
avoiding the edge label e in either orientation. A loop admits the empty return walk.
Distinct parallel edges can form a cycle of length two. The predicate does not refer to F.
Theorem 4 (Cycle criterion). For k ≥ 2 and β > 0,

0 < ∥ T − PΩ ∥

⇐⇒

G.HasCycle.

Proof. Given a witness (e, w), let f be the normalized real trace along e followed by w. It belongs to M. Its value is one at the identity field. Replacing just xe by diag(−1, −1, 1, . . . , 1)
lowers the trace since w misses e. Thus [ψ f ] cannot be a multiple of Ω, by full Haar
support and ψ > 0. Centering gives v = ( I − PΩ )[ψ f ] ̸= 0. Now ⟨v, Sv⟩ = ⟨v, Tv⟩ > 0 by
Lemma 2.
4


Lluis Eriksson

Strong coupling on spatial tori

Conversely, suppose no such witness exists. To fix a link e, take the vertices reachable
from t(e) without e. This set omits s(e). Apply the constant gauge equal to the current
value of xe throughout that set and the identity elsewhere. The transformed link is
one. Every other edge has both ends on the same side of the cut, so all previously
fixed links remain one. Finite induction gauges every field to the identity, even with
multiple components. All tests in M are constant. Their closure is the vacuum line and
T = PΩ .
□
The assumptions on k and β matter. For k = 1 there is a single field. At β = 0 the
kernel is constant, even on a cyclic graph. The upper bound from Proposition 3 tends to
one as | E| grows at fixed positive coupling. We next obtain a bound in which only local
incidence affects the rate.

4 From shared time links to a covariance
For an interval of n steps take spatial fields x0 , . . . , xn and vertex frames a0 , . . . , an−1
with independent probability Haar reference measures. In a layer ( x, a, y) the temporal
plaquette based at s(e) has ordered product
1 −1
xe at(e) y−
e as(e) = xe ( a · y )e

 −1

.

(7)

All plaquettes meeting a vertex use its same temporal link. The layer weight is K ( x, a · y),
since D ( a · y) = D (y). The framed Wilson probability νn has density
n −1

Zn−1 ψ( x0 )ψ( xn ) ∏ K ( xi , ai · xi+1 ).

(8)

i =0

No endpoints are identified. In particular this is a vacuum expectation, with a different
boundary condition from the trace of a transfer power.
Proposition 5 (Wilson path identity). For f , g ∈ M put v f = [ψ f ]. For every n ≥ 0,

Eνn [ f ( x0 ) g( xn )] = ⟨v f , T n v g ⟩.

(9)

Proof. For u ∈ M and a fixed frame a the Haar substitution y′ = a · y gives
Z

K ( x, a · y)u(y) dµ(y) = (Ku)( x ).

Start with u = ψg, integrate the last layer, and iterate. Each resulting function is invariant,
so each frame integral contributes one. The numerator of (9) is ⟨v f , K n v g ⟩. With f = g = 1
it equals Zn = λn by (4). Dividing proves the claim, including the empty product at
n = 0.
□
Taking one insertion to be one shows both marginal means of f equal ⟨Ω, v f ⟩. Hence
the connected correlation is
C f (n) := Covνn ( f ( x0 ), f ( xn )) = ⟨v f , T n v f ⟩ − ⟨Ω, v f ⟩2 .

(10)

The vectors v f form a dense family. Indeed ψ is continuous, invariant and bounded away
from zero at each fixed volume. For every g ∈ M, g/ψ ∈ M and v g/ψ = [ g]. We will
never need to bound the norm of division by ψ uniformly in G.
5


Lluis Eriksson

Strong coupling on spatial tori

Removing the frames for this calculation. The same integration proof gives (9) for the
probability on X n+1 with density
n −1

ρ ( x ) = λ − n ψ ( x 0 ) ψ ( x n ) ∏ K ( x i , x i +1 )

(11)

i =0

relative to dµn+1 . Thus the endpoint covariance can be computed in temporal gauge.
This equality concerns invariant insertions. We keep the framed law when dealing with
general observables of temporal links in Section 10.

5 The two-copy expansion
Take independent chains x, y of density (11). The function

Ff ( x, y) = f ( x0 ) − f (y0 ) f ( xn )
has expectation C f (n) and absolute value at most 2∥ f ∥2∞ . There is no factor of one half
in this asymmetric identity. A connection estimate for a doubled field has precedents in
random-cluster inequalities, for example Gandolfi [5]. Here the variables swapped are
individual compact-group links.
5.1 Local scores and nonnegative activities

Use the disjoint set J = E ⊔ F of spatial labels. For each label define a scope A j ⊆ E and
score s j by
A e = { e },

se ( x, x ′ ) = h( xe ( xe′ )−1 ),

A p = supp( p),


s p ( x, x ′ ) = 12 h(U p ( x )) + h(U p ( x ′ )) .

The support contains each distinct stored edge in the word once, regardless of sign or
multiplicity. Distinct listed faces remain distinct labels. Every score lies in [−1, 1] and
K ( x, x ′ ) = ∏ j∈ J exp( βs j ( x, x ′ )).
A site is a pair (i, e), 0 ≤ i ≤ n. A bond a = (i, j), 0 ≤ i < n, has support Ba =
{i, i + 1} × A j . Write A for the bond set and s a ( x ) = s j ( xi , xi+1 ). The doubled activity
u a ( x, y) = exp{ β(2 + s a ( x ) + s a (y))} − 1

satisfies

0 ≤ u a ≤ δ := e4β − 1.

(12)

The shift by two makes the lower bound zero. It also extracts a constant from each bond,
which must be retained for normalization. With dη = dµn+1 ( x ) dµn+1 (y), set
W ( x, y) = λ−2n e−2β|A| ψ( x0 )ψ( xn )ψ(y0 )ψ(yn ),
ρ( x )ρ(y) = W ( x, y) ∏ (1 + u a ) = W ( x, y) ∑ u B ,
a∈A

B⊆A

uB = ∏ ua .

(13)

a∈ B

R
All sums are finite. In particular W ∏ a (1 + u a ) dη = 1. This normalization will remain
intact when bounding the connected terms.

6


Lluis Eriksson

Strong coupling on spatial tori
Disconnected
e1

Connected
e1

e2

e2

e3

e3
0

2

1

3

a

0

1

2

3

Figure 1: Time runs from left to right. Green sites are reachable from time zero. The
rectangle is one active face bond on two parallel links. The gray bond alone cannot carry
the connection to time three. On the right the added bond a reaches the orange site.
Erasing it leaves its time-two predecessor reachable.
5.2 Reachability and cancellation

Fix the active subset B. Mark every site at time zero. Whenever a support Ba for a ∈ B
meets the marked set, mark all of Ba . Let R B denote the least set closed under this rule.
This is undirected connectivity and may include steps going backwards in time.
R
Lemma 6 (Cluster swap). If R B contains no site at time n, then Wu B Ff dη = 0.
Proof. Exchange xi,e and yi,e exactly at sites in R B . For fixed B this involution is a
permutation of identical Haar factors independent of the fields. Each active support lies
wholly inside R B or misses it. The scores of each active label are therefore exchanged or
unchanged, and u B is invariant. All initial links are exchanged and all final links remain
in place. Hence W is unchanged even if ψ depends on every spatial link, whereas Ff
changes sign. Measure preservation forces the integral to vanish.
□
For a graph with no edges all insertions are constant and the covariance is zero. With
at least one edge and n = 0, a final site is always marked, so cancellation discards no
terms.

6 Peeling an active bond
We first work pointwise in the two fields. For a site x write t( x ) for its time and
I ( x ) = { a : x ∈ Ba } for its incident bonds. In this section x and y denote sites. For
nonnegative activities u a ≤ δ write
Q( x ) = ∑ 1{ x∈ RB } u B ,
B⊆A

Z = ∏ (1 + u a ).
a∈A

The quantity Z depends on the fields. It is distinct from the path partition function Zn .
Lemma 7 (Connection bound). Suppose times on each support differ by at most one, and

∑ a∈ I (x) | Ba | ≤ D0 at every site, with D0 ≥ 0. For any integer 0 ≤ j ≤ t( x ),
Q( x ) ≤ ( D0 δ) j Z.

(14)

Proof. If x ∈ R B has positive time, trace a witnessing chain to its last bond a. The chain
up to the first use of that same bond reaches a site y ∈ Ba without using a. Thus x ∈ Ba
and y ∈ R B\{a} . This first-use argument also handles a witness that reuses a bond. For

7


Lluis Eriksson

Strong coupling on spatial tori

fixed a, deletion is injective on subsets containing a, since reinsertion recovers the subset.
Nonnegativity and u a ≤ δ give

∑ ∑ ∑ δ 1{y∈R \{ } } uB\{a}

Q( x ) ≤

B

a ∈ I ( x ) y ∈ Ba B ∋ a

≤δ

a

∑ ∑ Q ( y ).

(15)

a ∈ I ( x ) y ∈ Ba

Only the inner deletion map must be injective. Different witnesses may contribute to the
upper bound. For j = 0 the full expansion gives Q( x ) ≤ Z. If t( x ) ≥ j + 1 then every y in
(15) has t(y) ≥ j. Applying the induction hypothesis there and counting the terms with
multiplicity gives δD0 ( D0 δ) j Z.
□
From spatial to temporal incidence. Define the load of an edge by

ℓ(e) =

∑ | Aj | = 1 +

j: e∈ A j

∑

| supp( p)|.

(16)

p: e∈supp( p)

At most two time steps touch (i, e). For each of them a spatial scope A j contributes 2| A j |
sites. Thus ℓ(e) ≤ L implies D0 = 4L is admissible. In particular D0 counts sites with
multiplicity over incident bonds, even when supports overlap.
Proposition 8 (Endpoint clustering). Let β ≥ 0 and ℓ(e) ≤ L for every edge. With r L =
4L(e4β − 1), for every f ∈ M and n ≥ 0,

|C f (n)| ≤ 2∥ f ∥2∞ | E| r nL .

(17)

Proof. Expand (13) in the integral of Ff . Lemma 6 removes the terms with no reached
final site. Take absolute values only after this cancellation. The remaining sum of u B is at
most ∑e∈E Q((n, e)), pointwise. By Lemma 7 Rit is bounded by | E| r nL Z. Multiplication by
2∥ f ∥2∞ W and integration prove (17), because WZ dη = 1.
□
In particular the argument does not factorize the plaquette variables. All use of
independence was at the level of the reference Haar links and the two full copies. The
factor | E| reflects the entire final slice.

7 Removing the volume factor
A bound on a dense set with a large, test-dependent coefficient is insufficient for a direct
supremum over unit vectors. Symmetry allows a different order of operations. First take
a supremum over powers on a single orbit. Only after eliminating its coefficient do we
pass to the whole space.
Lemma 9 (Even-time decay). Let T be a bounded symmetric operator on a real Hilbert space

with fixed unit vector Ω. Suppose the real span of {vα } is dense and r > 0. Assume for
every α there is Cα such that for all sufficiently large j,

⟨vα , T 2j vα ⟩ − ⟨Ω, vα ⟩2 ≤ Cα r2j .
Then ∥ T − PΩ ∥ ≤ r.

8


Lluis Eriksson

Strong coupling on spatial tori

Proof. For S = T − PΩ and j ≥ 1 symmetry gives

⟨v, T 2j v⟩ − ⟨Ω, v⟩2 = ⟨v, S2j v⟩ = ∥S j v∥2 .

(18)

The first equality need not hold at j = 0. Define u j (v) = ∥S j v∥/r j for all j ≥ 0. The
hypothesis bounds the tail of each tested orbit, and its finite initial segment is bounded.
Vectors with bounded u j form a real subspace by the triangle inequality and homogeneity.
It therefore contains the tested span.
Fix such a vector v and write M = sup j≥0 u j (v) < ∞. By Cauchy-Schwarz, now also at
j = 0,
⟨v, S2j v⟩
u j ( v )2 =
≤ ∥v∥ u2j (v) ≤ ∥v∥ M.
(19)
r2j
Taking the supremum yields M2 ≤ ∥v∥ M and hence M ≤ ∥v∥, also when M = 0. The
case j = 1 gives ∥Sv∥ ≤ r ∥v∥ on the tested span. This inequality defines a closed set of
vectors, so density proves it everywhere.
□
Theorem 10 (Local load bound). For k ≥ 1, L > 0 an integer, ℓ(e) ≤ L on a finite graph and

β > 0 with r L < 1, one has Gap( T, Ω, r L ).
Proof. Apply Lemma 9 to v f = [ψ f ] using the density proved after (10). The identity
(10) and Proposition 8 give the required estimate with Cα = 2∥ f ∥2∞ | E| for α = f and
r = r L > 0. Use Lemma 2 and (6).
□
The time 2j in (18) supplies precisely the square of the rate at time j. Neither a squareroot loss in the final rate nor a bound uniform in the size of the test is needed. The
reasoning works separately on different Hilbert spaces at different volumes.

8 Application to the periodic spatial lattice
For spatial dimension d ≥ 2 let V = (Z/NZ)d . Denote the unit vectors by bi . A stored
link ( x, i ) runs from x to x + bi . There are dN d such links. At side two the link based at
x + bi is a second independent link with the opposite endpoints. It must not be collapsed
with the inverse traversal of ( x, i ). For i < j take the face at z with product
x(z,i) x(z+bi ,j) x(−z1+b ,i) x(−z,j1 )
j

( z ∈ V ),

(20)

where z labels the base site and x is the field. This agrees with the positive-edge plaquette
holonomy in the lattice library. Summing h gives its Wilson action in our sign convention.
Lemma 11 (Torus load). Every stored link of the periodic spatial graph satisfies ℓ(e) ≤

1 + 16d.
Proof. Fix one of the four positions of a link in (20). The given link determines one
direction. For each choice of the other direction there is at most one base site, by
injectivity of translation on the torus. At most d choices per position suffice, so at most 4d
faces contain the link. Since each has support of size at most four, (16) gives 1 + (4d)4. □

9


Lluis Eriksson

Strong coupling on spatial tori

Proof of Theorem 1. For d = 3 take L = 49. The sufficient half-rate window for any positive
load bound is


1
1
1
w( L) = log 1 +
,
0 < β ≤ w( L) =⇒ 0 < r L ≤ 4L
= 12 .
(21)
4
8L
8L
In particular w(49) = 14 log(393/392). Lemma 11 and Theorem 10 give the upper bound,
so (6) applies with q = 1/2. In any coordinate square the first forward edge has direction
i and cannot occur again. The only other edge in that direction is based at z + b j ̸= z since
N ≥ 2. The remaining three steps witness a return walk. Theorem 4 gives the strict lower
bound.
□
How conservative is the incidence count? On the side-two three-torus there are 24
stored links and 24 faces. Direct enumeration gives four incident faces per link, each of
size four, hence load 17. The value 49 used in (21) bounds the load. It is not its exact
value. The estimate sacrifices sharpness to use a single through-edge bound across sizes.
The distinction can also be seen by comparing the two open spatial graphs below with a
periodic slice. In the last column qG is the fixed-graph rate from Proposition 3.
Spatial graph
Two-square ladder
Open cube
Periodic side two

|V |

| E|

| F|

maxe ℓ(e)

6
8
8

7
12
24

2
6
24

9
9
17

qG
1 − e−14β
1 − e−24β
1 − e−48β

9 Continuous time at finite spatial volume
The finite-volume Osterwalder-Schrader (OS) construction [6] starts from the very same
one-step operator. We record the conclusions needed to interpret the lattice mass. We
distinguish the integer-time path identity from the interpolation in the time parameter.
Theorem 12 (Finite-volume OS system). Under the hypotheses of Theorem 1 the real physical

space is infinite dimensional. The associated complex spatial OS system has translation
kernel NZ3 , unit vacuum Ω and nonnegative self-adjoint Hamiltonian H unbounded
above on a proper dense domain. Its Euclidean semigroup TE satisfies

∥ TE (s) − PΩ ∥ ≤ e−s log 2
Re⟨v, Hv⟩ ≥ (log 2)∥v∥

2

( s ≥ 0),

(22)

(v ∈ Dom H, v ⊥ Ω).

(23)

Proof. Split the real space into the vacuum line and its orthogonal complement. Complexify the two pieces. Let Q be the complexified restriction of T to the complement. It is
positive, injective by Lemma 2, and has norm at most 1/2 by applying the real bound to
both components. It has dense range since (ran Q)⊥ = ker Q. The time action fixes the
vacuum and acts by Qs on the complement with Q0 = I. Continuous functional calculus
gives the semigroup law and (22). At zero, Q1+s → Q in norm by uniform convergence of
the scalar functions on [0, 1/2]. Thus Qs → I strongly on the range and then everywhere
by contractivity. This argument permits zero in the spectrum of Q.
Define H by the strong right derivative TE′ (0+)v = − Hv. Positive-time smoothing
puts TE (s)y in its domain for s > 0, so this domain is dense. Indeed x s log x extends
continuously at zero for s > 0, giving the positive-time derivative by functional calculus.
10


Lluis Eriksson

Strong coupling on spatial tori

Symmetry follows by differentiating the inner product identity. If H ∗ v = w, testing
the adjoint relation against TE (s)y gives TE′ (s)v = − TE (s)w. Strong continuity at zero
therefore gives the right derivative −w there. This proves equality of the domains and
self-adjointness. Contractivity gives nonnegativity. For v ⊥ Ω in the domain, subtract
Re⟨v, TE (s)v⟩ ≤ e−s log 2 ∥v∥2 from ∥v∥2 , divide by s > 0 and take s ↓ 0 to obtain (23).
Spatial translation by a ∈ Z3 pulls a test back along the reindexing (z, i ) 7→ (z + a, i )
modulo N. It permutes gauges and plaquettes, preserves product Haar measure and
commutes with T. It fixes Ω since the fixed line is simple and the translated positive wave
function has positive overlap with ψ. The action extends isometrically, commutes with
the time powers and has all of NZ3 in its kernel. If al ̸= 0 modulo N, take the square
based at zero in directions 1, j with j ∈ {2, 3} and j ̸= l. Its first link is absent from the
translated square, since both candidate bases a, a + b j retain the nonzero displacement
in coordinate l. Varying the link separates the two trace functions, also at N = 2. Full
support detects the difference.
For infinite dimension, vary a distinguished cycle link through two opposite phases.
The unnormalized real trace takes the values k − 2 + 2 cos θ. An affine rescaling gives a
continuous invariant coordinate onto [0, 1]. Nonnegative tent functions on disjoint open
subintervals give an orthonormal sequence u j after pullback and normalization. Full
support ensures nonzero norms. For each fixed volume positivity of these functions gives
0 ≤ ⟨u j , Tu j ⟩ ≤ ∥K/λ∥∞ |⟨u j , [1]⟩|2 −→ 0
by Bessel’s inequality. Here [1] is the constant test. If all domain Rayleigh quotients were
bounded above by C, the function e2Cs ∥ TE (s)v∥2 would have nonnegative derivative for
s > 0, where the semigroup takes values in Dom H. Comparison at zero and 1/2 would
give Re⟨v, TE (1)v⟩ ≥ e−C ∥v∥2 . This contradicts the preceding sequence in the isometric
real embedding. Closedness of H now excludes an everywhere-defined domain.
□
If ι denotes the real embedding, its complex span is dense and TE (n)ιv = ι( T n v).
In particular the matrix element between ιv f and ιv g at an integer time is exactly the
framed integral (9). Fractional times arise by operator interpolation. They introduce no
additional Wilson links. The real-time group has derivative −iU (s) Hv on Dom H, with
differentiability at zero characterizing that domain. These conclusions concern a discrete
spatial lattice and do not entail relativistic locality.

10 A subsequential spatial limit
We now hold k and β fixed and work on the space X of positive spatial and temporal
links on Z3 × Z. At each N, first extend the framed path laws to a stationary two-sided
time law. Read the resulting field periodically in space to obtain a probability ω N on X .
This order lets all volumes act on a single space of continuous tests.
The future half of a path includes the spatial slice at zero and the outgoing temporal
layers from zero onwards. The reflected past includes that same slice. At depth j ≥ 0 it
reads the spatial slice at − j and the inverse temporal link based at − j − 1. Denote these

11


Lluis Eriksson

Strong coupling on spatial tori

restrictions by w+ and w− , and the forward shift on half paths by σ. For a law ω and
continuous real half-space tests define
Bn ( f , g) = Eω [ f (w− ) g(σn w+ )],
b( f ) = Eω [ f (w+ )],

Cn ( f ) = Bn ( f , f ) − b( f )2 .

(24)

Theorem 13 (Subsequential limit). For fixed k ≥ 2 and 0 < β ≤ β ∗ , some strictly increasing

ϕ : N → N gives ωϕ(i)+2 ⇒ ω∞ . The limit is invariant under integer space and time
translations. For this law B0 is symmetric and for all such f and n ≥ 0,
Bn ( f , f ) ≥ 0,

0 ≤ Cn ( f ) ≤ 2−n C0 ( f ).

(25)

There is a dense real test map j into a real Hilbert space, with Ω∞ = j1, Gap( T∞ , Ω∞ , 1/2)
n jg ⟩ = B ( f , g ). Spatial translations act isometrically, fix the vacuum and
and ⟨ j f , T∞
n
commute with the transfer. The spatial unit plaquette trace at the origin represents a
vector outside the vacuum line.
Proof. Time windows. At fixed N, integrating out an unused outer layer returns the Perron
factor at the new endpoint. Reversal exchanges the two spatial arguments of a layer
and inverts the frame, preserving its Haar measure and weight. Indeed K (y, a−1 · x ) =
K ( x, a · y) by symmetry and simultaneous gauge invariance. Fubini therefore moves
the cut between past and future by one layer. It follows that the law on a window
[−l, r ] is exactly (8) with l + r steps, read from the left endpoint. Its marginals agree
on all smaller windows. Padding outside larger and larger windows by identities and
using compactness of the space of probabilities gives the stationary time law with these
marginals. Spatial reindexing preserves the whole weight including both Perron factors.
The projection at a cut. For a test using m outgoing layers let Am f ( x ) integrate f on that
ray starting at x, with the product of m normalized framed kernels K/λ and the far factor
ψ. Thus Am 1 = ψ. Write PG for averaging over vertex gauges on the initial slice, and
v = [ PG Am f ]. The cut identities give
B0 ( f , f ) = ∥ Am f ∥22 ,

b( f ) = ⟨Ω, v⟩,

Bn ( f , f ) = ⟨v, T n v⟩

( n ≥ 1).

(26)

For the last identity the first unobserved layer acts on an arbitrary boundary function u
by T [ PG u]. This follows by the same substitution as in (7), now averaging u( a−1 · y) over a.
The resulting function is invariant, so the opposite boundary can also be averaged in the
pairing. The layer used for
R averaging still contributes a full transfer step. At separation
zero the mixed pairing is Am f Am g dµ, which is symmetric.
Gauge averaging preserves the vacuum mean and contracts the norm. Thus 0 ≤
∥v∥2 − b( f )2 ≤ C0 ( f ), and positivity and the power estimate on Ω⊥ give (25). For general
continuous tests, truncate both rays by padding. The tests converge pointwise and are
uniformly bounded on the compact half-space, so the estimates pass to the limit. Periodic
spatial reading preserves them.
Spatial compactness. The countable product X is compact metrizable. Its probability
laws are sequentially compact for weak convergence. Apply this to ωi+2 . The single
resulting subsequence works for every continuous real function. Translated tests, the
products in (24) and their means are continuous in the required arguments, so invariance,
symmetry and (25) pass to the same limit.
12


Lluis Eriksson

Strong coupling on spatial tori

Reconstruction. Separate the null vectors of B0 and complete, writing j f for the class
of f . Then ∥ j1∥ = 1 and ⟨ j1, j f ⟩ = b( f ). Stationarity and time reflection give the shift
identity Bn ( f ◦ σ, g) = Bn+1 ( f , g) = Bn ( f , g ◦ σ). In particular

∥ j( f ◦ σ)∥2 = B2 ( f , f ) ≤ b( f )2 + 41 C0 ( f ) ≤ ∥ j f ∥2 .
The shift descends and extends to a symmetric contraction T∞ . Its quadratic form on j f is
B1 ( f , f ) ≥ 0, and the shift identity iterates to the asserted matrix elements. Subtracting
the fixed vacuum component gives ∥( T∞ − PΩ∞ ) j f ∥2 = C2 ( f ) ≤ ∥ j f ∥2 /4. Density and (6)
give the transfer claim. Spatial translations preserve B0 , act on tests and commute with
the forward shift, so they extend with the same properties.
A surviving observable. Let U be the unit spatial plaquette at the origin and p = h(U ).
In the Lean development this step reuses the conservative one-layer load bound L = 49
(the exact 3-torus incidence is much smaller, with a single spatial link lying in four spatial
plaquettes and one temporal plaquette), bounding the change in the one-layer action by
2Lβ = 98β. This conservative kernel comparison factor e98β passes through the Perron
equation to ψ, giving e196β for the slice density ψ2 . Multiplying that link on the left by g
changes U to gU even at side two. Average this change over Haar dg, then use the density
comparison and Haar invariance of the reference field. For every continuous a ≥ 0 on
SU(k ) one gets
Z
a( g) dg ≤ e196β Eω N [ a(U )].

Use a( g) = (h( g) − Eω N p)2 . The Haar mean of h is zero for k ≥ 2, by averaging the
defining representation, and h(1) = 1. Full support and passage to the weak limit give
0<

Z

h( g)2 dg ≤ e196β C0 ( p).

This excludes jp ∈ RΩ∞ .

(27)

□

The proof applies to every weak subsequential limit of these laws. It establishes neither
uniqueness nor a convergence rate in N. In particular (27) concerns time zero. It gives
no strict lower bound on Cn ( p) for n > 0. Zero modes of T∞ remain possible, so the
finite-volume construction of a logarithmic Hamiltonian does not transfer automatically.
The limit statement is discrete in time. A nonzero time-zero variance alone would also be
compatible with independent Haar slices. The argument does not establish an interacting
continuum limit or a conditional Gibbs specification for the infinite-volume measure.

11 Equivariant Peter-Weyl analysis
The graph proof used real coordinates in (5). A separate Lean development gives the
harmonic analysis of the same single-link weight. It clarifies what diagonalizes under the
kinetic convolution and why the spatial dressing still matters. None of the preceding gap
estimates assumes a character expansion with positive coefficients.
For this section let K0 = SU(k ) with k ≥ 1 and Haar mass one. Choose one continuous
irreducible unitary matrix representation ρχ of dimension dχ for each distinct irreducible
character χ. Take
q
χ
χ
eij = dχ (ρχ )ij ,
Hχ = spanC {eij },
Ua,b f ( g) = f ( a−1 gb).
13


Lluis Eriksson

Strong coupling on spatial tori

We recall how the Peter-Weyl resolution [7] is realized here. Schur orthogonality makes the
normalized entries orthonormal. The matrix coefficients of finite unitary representations
form a unital conjugation closed algebra by tensor products and conjugate representations.
It separates points by the defining representation. Stone-Weierstrass gives uniform density.
Decomposing finite representations into irreducibles and changing bases preserves the
coefficient span. Thus the chosen entries are total in Haar L2 . The orthonormal characters
form a countable family by separability, since the finite matrix topology has a countable
base. The resulting isometric isomorphism is

U : L2 (K0 , C) −→

M

(U f )χ = Pχ f = ∑⟨eijχ , f ⟩eijχ .

Hχ ,

i,j

χ

Each Hχ has dimension d2χ . The complex inner product is linear in the second variable.
Theorem 14 (Equivariance). For all a, b ∈ K0 , every f ∈ L2 (K0 , C) and every χ, (U Ua,b f )χ =

Ua,b (U f )χ as ambient L2 vectors.
Proof. Bi-invariance makes Ua,b a surjective linear isometry. Matrix multiplication gives
Ua,b eij = ∑ ρχ ( a−1 )ip ρχ (b)qj e pq .
χ

χ

p,q

Each block is stable in both directions. Its orthogonal projection therefore commutes with
the action, proving the coordinate identity.
□
Individual entries may mix. Strong continuity follows by approximating an L2 vector
by continuous functions, for which continuity of the orbit map follows from compactness.
Isometry makes the approximation uniform over the acting pair.
11.1 The sign and the dimension factor

R
For a continuous class function f put aχ ( f ) = f ( g)χ( g) dg. Conjugation averaging
on each block gives Pχ f = aχ ( f )χ. It also takes uniform matrix approximations of f to
uniform character approximations. Uniform limits of class functions are class functions,
so their space is precisely the uniform closure of the character span. The particular
orthogonal expansion of one weight is asserted
in L2 .
R
βh
(
g
)
Let Wβ ( g) = e
and Zlink (u) =
Wu ( g) dg. The formal library also uses
exp(−γ Re tr g), so the parameter substitution is γ = − β/k. No coupling-dependent
scalar has been included in Wβ .
Proposition 15 (Wilson Plancherel identity). For all real β, γ one has the unconditionally

convergent identity

∑ aχ (Wβ )aχ (Wγ ) = Zlink ( β + γ).

(28)

χ

Proof. Pair the orthogonal class-function expansion of Wβ with Wγ . The scalar series is
absolutely summable by Cauchy-Schwarz on the coefficient sequences. The pointwise
weight product is Wβ+γ , giving the integral.
□

14


Lluis Eriksson

Strong coupling on spatial tori

For γ = β this is Parseval. The characters have norm one. Convolution by a continuous
central function has multiplier aχ ( f )/dχ on the entries in its block, by Schur orthogonality.
With two continuous central kernels the corresponding formula is
Z

aχ ( f ) aχ ( g)
χ ( z ).
dχ
χ

f ( x ) g( x −1 z) dx = ∑

Thus a single kinetic link admits a block description. In (2) the two multiplications by
D couple the spatial links and the physical tests are invariant under independent vertex
gauges. The one-link diagonalization alone does not give the bound in Theorem 1.

12 Verification and scope
The formal statements use Lean 4.29.0-rc6 with a pinned Mathlib. The central declaration
is sun_3d_uniform_gap in YangMills.OS.SpatialGraph. It returns a conjunction of
TransferGap at rate 1/2 and strict positivity of the projected norm. The numerical
endpoint is the unfolding of window 49. The physical mass interpretation follows from
monotonicity of the logarithm and, for the finite-volume Hamiltonian, from (23).
Source revision
e5fa08ad
9af92b27
da662155
aa71a5d7

Readouts
125
38
24
65

Subject of the focused axiom queries
Spatial graphs and uniform decay
Finite-volume spatial OS system
Limit laws and discrete reconstruction
Equivariant blocks and Wilson weights

The public companion repository (MIT, v1.0.1, https://github.com/lluiseriksson/
sun-strong-coupling-mass-gap-lean4) contains the declaration map, exact source
revisions, SHA-256 digests, all four focused axiom oracle logs and the leanchecker
-v kernel-replay log, and the exact zero-float test suite. All 252 focused axiom readouts use only propext, Classical.choice and Quot.sound (249 readouts) or propext,
Quot.sound (3 readouts), with zero sorry, admit, or custom axioms, and all 14 core
theorem modules were independently kernel-replayed with leanchecker -v. The declarations in the table reside across four pinned source revisions (the Peter-Weyl branch is
independent of the spatial-graph chain) rather than a single merged commit. For direct
correspondence checking, summary Lean 4 signatures of the four headline spatial-graph
theorems (complete verbatim declarations and definitions appear in the pinned commits
and declaration map) are:
theorem sun_3d_uniform_gap (hk : 2 <= k) (hb : 0 < beta) (hw : beta <=
window 49) :
forall N : Nat, forall [NeZero N], 2 <= N ->
TransferGap ((torus 3 N).transfer k hb.le) ((torus 3 N).vacuum k hb.le)
(1/2) /
0 < ||projectedTransfer ((torus 3 N).transfer k hb.le) ((torus 3 N).vacuum
k hb.le)||
theorem projected_pos_iff (hk : 2 <= k) (hb : 0 < beta) :
0 < ||projectedTransfer (G.transfer k hb.le) (G.vacuum k hb.le)|| <->
G.HasCycle
theorem sun_3d_spatial_os {k : N} [NeZero k] {beta : R}
(hk : 2 <= k) (hb : 0 < beta) (hw : beta <= Real.log (393/392) / 4) :

15


Lluis Eriksson

Strong coupling on spatial tori

0 < Real.log 2 / forall N [NeZero N] (hN : 2 <= N), TransferGap ...

(1/2)

/
0 < ||projectedTransfer ...|| / not FiniteDimensional R ((torus 3
N).Hilbert k) /
translation_kernel / SpatialMassGap (Torus.spatialOS hk hb hw hN) (Real.log
2)
theorem sun_3d_thermo_limit {k : N} [NeZero k] {beta : R}
(hk : 2 <= k) (hb : 0 < beta) (hw : beta <= Real.log (393/392) / 4) :
0 < Real.log 2 / exists (phi : N -> N) (mu : ProbabilityMeasure
(Thermo.Config k)),
Limit hb phi mu / SpatialTransfer mu / forall f n, 0 <= reflected mu f f n
/
|connected mu f n| <= connected mu f 0 * Real.exp (-(Real.log 2) * n)

Exact arithmetic. The accompanying Python program separately checks rational arithmetic and finite combinatorics. In the coordinate z = e4β the endpoint equation is
196(z − 1) = 1/2. For t = (z − 1)/(z + 1), truncating 2 ∑ j≥0 t2j+1 /(2j + 1) before j = m
leaves a remainder bounded by 2t2m+1 /((2m + 1)(1 − t2 )) for 0 < t < 1. This gives exact
rational bounds on the logarithm.
Independent finite controls. For each of 1,105 graphs the verifier searches for a return
walk after deleting one edge at a time. Independently, assign a bit to each vertex and
flip an edge by the sum of its endpoint bits modulo two. If the orbit of the all-zero field
has size b, the 2|E| /b cosets count all gauge orbits. The verifier checks that this number
exceeds one precisely in the cyclic cases. This binary test detects accidental identification
of parallel links. The Lean proof of Theorem 4 works directly with SU(k).
For the peeling check, fix δ and regard the two sides of (15) and (14) as functions of
the individual activities. They are affine in each variable separately. On a given finite
incidence pattern it therefore suffices to test the corners of [0, δ]|A| . The verifier checks
112 corners across three patterns. A separate exact sum over two parallel binary links
tests the sign cancellation with a nonconstant endpoint factor and compares the doubled
sum with a covariance computed from a two by two table of loop signs. These tests cover
finite models. The compact-group integrals and the estimates for arbitrary spatial size are
proved in Lean.
Limits of the result. The window is sufficient and the mass bound need not be sharp.
Spatial volume can grow with the spacing fixed. No periodic-time reconstruction, weakcoupling bound, continuum scaling limit or relativistic quantum field theory follows. In
particular these results leave the Yang-Mills existence and mass gap problem of Jaffe and
Witten [4] open.

References
[1] K. G. Wilson, Confinement of quarks. Physical Review D 10 (1974), 2445 to 2459.
doi 10.1103/PhysRevD.10.2445.
[2] M. Lüscher, Construction of a selfadjoint, strictly positive transfer matrix for Euclidean lattice
gauge theories. Communications in Mathematical Physics 54 (1977), 283 to 292.
doi 10.1007/BF01614090.
[3] K. Osterwalder and E. Seiler, Gauge field theories on a lattice. Annals of Physics 110 (1978), 440
to 471. doi 10.1016/0003-4916(78)90039-8.
16


Lluis Eriksson

Strong coupling on spatial tori

[4] A. Jaffe and E. Witten, Quantum Yang-Mills theory. Clay Mathematics Institute, Millennium
Prize Problems, official problem description.
[5] A. Gandolfi, Random-cluster correlation inequalities for Gibbs fields (2018). arXiv 1804.04247.
[6] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions. Communications in
Mathematical Physics 31 (1973), 83 to 112. doi 10.1007/BF01645738.
[7] F. Peter and H. Weyl, Die Vollständigkeit der primitiven Darstellungen einer geschlossenen
kontinuierlichen Gruppe. Mathematische Annalen 97 (1927), 737 to 755.
doi 10.1007/BF01447892.

17

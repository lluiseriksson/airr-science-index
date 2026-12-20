# Site reflections and the parity chessboard estimate on the four-dimensional torus

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1WB4SZRASM92JBWR/](https://airr.science/papers/ARR-2026-1WB4SZRASM92JBWR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1WB4SZRASM92JBWR/ARR-2026-1WB4SZRASM92JBWR-v1.pdf](https://airr.science/papers/ARR-2026-1WB4SZRASM92JBWR/ARR-2026-1WB4SZRASM92JBWR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1WB4SZRASM92JBWR` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics, Probability, Formal Verification
- **Keywords:** chessboard estimate, reflection positivity, Peierls bound, lattice gauge theory, Wilson action, SU(n), four-dimensional torus, renormalization group, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.05/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261wb4szrasm92jbwr.v1](https://n2t.net/ark:/77985/a1arr20261wb4szrasm92jbwr.v1)

## How to Cite

> Lluis Eriksson (2026). Site reflections and the parity chessboard estimate on the four-dimensional torus. AIRR.SCIENCE, ARR-2026-1WB4SZRASM92JBWR (v1). https://airr.science/papers/ARR-2026-1WB4SZRASM92JBWR/

```bibtex
@article{arr_2026_1wb4szrasm92jbwr,
  author  = {Lluis Eriksson},
  title   = {{Site reflections and the parity chessboard estimate on the four-dimensional torus}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1WB4SZRASM92JBWR (v1)},
  url     = {https://airr.science/papers/ARR-2026-1WB4SZRASM92JBWR/},
}
```

## Abstract

We prove a chessboard estimate for large plaquettes under the SU(n) Wilson law on the periodic lattice of side 2L in four dimensions. Reflections through sites give a positive form for weighted half-space events at every real coupling. They spread a plaquette throughout its two spanning directions and preserve parity in both transverse directions. Each resulting event constrains 4L^4 of the 16L^4 plaquettes of its orientation. This fraction suffices to pay the cost of the partition function uniformly in L. Above explicit thresholds the Peierls exponents per specified face and per specified bad block are beta delta^2/(192n) and beta delta^2/(384n). The quarter, and with it a factor four in both exponents, is a limitation of using site reflections alone. Reflections in planes bisecting links are classical at nonnegative coupling and are expected to reach the whole orientation. They are not formalized here, and the stronger estimate enters only as an explicit hypothesis. For one straight blocking step we bound the mean excess of equatorial loop cost over eight times the Wilson cost per coarse site. We give the finite-volume proofs and a concordance with their Lean 4 formalization.

## Full Text

AIRR.SCIENCE · ARR-2026-1WB4SZRASM92JBWR v1 [Mathematical Physics] 13 Dec 2026

LATTICE GAUGE THEORY

LEAN 4

Site reflections and the parity chessboard
estimate on the four-dimensional torus
Volume-independent Peierls bounds for the Wilson law in Lean 4
Lluis Eriksson, Östersund, Sweden, editor@airr.science

Abstract. We prove a chessboard estimate for large plaquettes under the SU(n) Wilson
law on the periodic lattice of side 2L in four dimensions. Reflections through sites give a
positive form for weighted half-space events at every real coupling. They spread a plaquette
throughout its two spanning directions and preserve parity in both transverse directions.
Each resulting event constrains 4L4 of the 16L4 plaquettes of its orientation. This fraction
suffices to pay the cost of the partition function uniformly in L. Above explicit thresholds
the Peierls exponents per specified face and per specified bad block are βδ2 /(192n) and
βδ2 /(384n). The quarter, and with it a factor four in both exponents, is a limitation of
using site reflections alone. Reflections in planes bisecting links are classical at nonnegative
coupling and are expected to reach the whole orientation. They are not formalized here,
and the stronger estimate enters only as an explicit hypothesis. For one straight blocking
step we bound the mean excess of equatorial loop cost over eight times the Wilson cost
per coarse site. We give the finite-volume proofs and a concordance with their Lean 4
formalization.
Why one quarter suffices

A comparison with configurations whose every link is close to the identity gives a lower
bound on the partition function. Its logarithmic cost grows like the volume. A single
prescribed large face, considered in isolation, cannot absorb this cost at fixed coupling. The
useful order of operations is to reflect first, pay for a positive density of large faces, and
then take the root dictated by the reflections.
Write Pπ (S) for the probability that every plaquette of orientation π based in S has
Frobenius radius at least δ. Let Cπ ( x ) fix the two transverse parities of x. The central
estimate is
4
Pπ (S) ≤ ∏ Pπ (Cπ ( x ))1/(2L) .
x ∈S

The root still counts every cell. Replacing its denominator by the size of a parity class
would multiply the decay rate by four. The quarter is what site reflections alone can
reach. We do not present it as the natural or optimal fraction. Section 14 explains which
classical reflections are expected to recover the full orientation and what is missing from
the formalization.
Place in the literature

We use Wilson’s plaquette action [1]. Reflection positivity of the associated lattice measure
is classical. Osterwalder and Seiler [2] proved it at nonnegative coupling for hyperplanes
lying between lattice sites, which bisect the links they cross. Seiler’s monograph [3]
gives a systematic account. Menotti and Pelissetto [4] extended the result to hyperplanes
1


Site reflections and parity

containing sites, for all observables. The passage from reflection positivity to chessboard
estimates and Peierls arguments is due to Fröhlich and Lieb [5] and to Fröhlich, Israel,
Lieb and Simon [6]. Their general theory covers reflections in planes through sites and in
planes between sites.
We therefore claim neither a new positivity principle nor a new chessboard method.
The contribution is a complete finite-volume derivation, checked in Lean, of the estimate
that site reflections alone provide, together with explicit constants that are uniform in L.
The factorization used for site planes needs no sign condition, so that part holds for every
real β. The restriction to a parity class, and the resulting divisors 192n and 384n, record
which reflections have been formalized. They are not a mathematical obstruction. At β ≥ 0,
where all the Peierls statements live, the classical link-bisecting reflections are expected to
give the full-orientation estimate (Full) and the divisors 48n and 96n. Section 14 makes
this precise and keeps (Full) as a hypothesis because we have not formalized that step.
Bałaban’s work on propagators and gauge fixing [7, 8, 9, 10], effective actions [11, 12, 13]
and large fields [14, 15] motivates the blocking question. Our result isolates the finite-lattice
probability estimate and its effect on one coarse observable.
Guide to the results

The reflection inequality is Theorem 11. Theorems 16 and 17 explain the fraction of the
volume reached. Theorems 22, 24 and 33 give the consequences. Section 14 separates the
stronger conditional bounds. The continuum problem remains open.

2


Site reflections and parity

The Wilson law and the two defect tests

1 The Wilson law and the two defect tests
For side M ≥ 1 set T M = (Z/MZ)4 , using representatives 0, . . . , M − 1. Coordinates
are numbered 0, . . . , 3 and ei denotes a unit step. A positive link is a label ( x, i ) even
if some endpoints coincide. Give these 4M4 labels independent Haar probabilities on
G = SU(n), n ≥ 1, with product law νM . A link field U determines the gauge configuration
by assigning the inverse to traversal in reverse. We use this identification throughout.
Each of the six orientations π = (i, j), i < j, has M4 plaquettes. For p = ( x, π ) put
U p = Ui ( x )Uj ( x + ei )Ui ( x + e j )−1 Uj ( x )−1 .
All additions are periodic. A plane here means all plaquettes of one orientation, with all
four coordinates of the base free. Use the Frobenius norm and set
r ( g ) = ∥ g − I ∥F ,

d( g ) = 1 −

r ( g )2
Re tr g
=
,
n
2n

WM ( U ) = ∑ d ( U p ) .
p

The identity follows by expanding ( g − I )∗ ( g − I ) under the trace. Unitary invariance gives
r ( g−1 ) = r ( g), conjugation invariance and r ( gh) ≤ r ( g) + r (h). In particular 0 ≤ d ≤ 2.
Normalized law. With bare parameter − β/n in the formal Wilson measure, the
law µ M,β satisfies, for real β,

Theorem 1

Eµ M,β F =

1
ZM

Z

F (U )e− βWM (U ) dνM (U ),

ZM =

Z

e− βWM dνM .

Proof. The formal Wilson action here sums the real traces, and the bare Boltzmann factor
has a minus sign. Thus at parameter − β/n,
!
4
β
exp
Re tr U p = e6βM exp(− βWM ).
n∑
p
The constant cancels between numerator and partition function. Transfer the product law
4
4
along the link identification. The remaining weight lies between e−12| β| M and e12| β| M , so
0 < ZM < ∞.
□
We only need bounded Borel observables. The formal integral identity uses Lean’s total
integral convention. Positive β suppresses large defects.
Boundary conventions

From now on the fine side is N = 2L, L ≥ 1. Write µ = µ N,β , ν = νN , Z = ZN . For a face
set J and site set S put
D ( J ) = {U : r (U p ) ≥ δ for every p ∈ J },

Pπ (S) = µ( D (S × {π })).

In particular Pπ (∅) = 1. A coarse block y ∈ T L owns a face when its base is 2y + s,
s ∈ {0, 1}4 . It belongs to Bδ (U ) if some owned face has r (U p ) > δ. A face at equality
satisfies the closed face event and does not by itself make its block bad. The distinction
will give an inclusion on page 12.

3


Site reflections and parity

A reflection form for product measures

2 A reflection form for product measures
Let I be finite, λ a probability on a measurable space G, and ν = λ I in this section. An
involution r on I exchanges a set P with a disjoint set rP and fixes the complement C.
Choose measure-preserving je : G → G with je jre = id and je = id on fixed labels. Define

(θX )e = je ( Xre ),

[ F, H ] =

Z

F ( X ) H (θX ) dν( X ).

A plus observable depends only on P ∪ C. The form uses real observables. We assume
they are bounded and measurable.
Theorem 2

Gluing independent fields. For independent Z0 , A, B of law ν, the field

Γ( Z0 , A, B)e =



( Z0 )e


e ∈ C,

e

e ∈ rP

Ae


 j (B )
re

e ∈ P,

has law ν.
Proof. Each output uses a distinct input coordinate, and each transformed coordinate
retains its marginal. Thus on a measurable rectangle the probability is the product of its
marginal probabilities. Rectangles determine the finite product measure.
□
The identity θΓ( Z0 , A, B) = Γ( Z0 , B, A) follows coordinate by coordinate. For plus F
define
Z
F (z) =
f (z, a) dν( a).
f (z, a) = F (Γ(z, a, a)),
Here the bar denotes averaging over the open half. Gluing and Fubini give the useful
identity
Z

[ F, H ] =

F (z) H (z) dν(z)

( F, H plus).

(1)

Indeed, after fixing z, the two factors depend separately on A and B. Boundedness justifies
all three integrals.
Theorem 3

Product reflection positivity. For plus F, [ F, F ] ≥ 0.

Proof. Equation (1) integrates a square, including for signed F.
Theorem 4

□

Reflection Cauchy–Schwarz. For plus F, H,

[ F, H ]2 ≤ [ F, F ] [ H, H ].
Proof. Apply Cauchy–Schwarz in L2 (ν) to the two averages in (1). This also covers a
vanishing diagonal term.
□
The shared coordinates in C are essential. Using independent copies of them on the two
sides would replace an average of products by a product of averages.

4


Site reflections and parity

Two site planes on a periodic lattice

3 Two site planes on a periodic lattice
Fix a direction k and 0 ≤ m < L. On the cycle of length N = 2L the reflection of a site and
of a unit cell with lower endpoint t are respectively
sm (t) = 2m − t,

cm (t) = 2m − 1 − t

(mod N ).

Write Im = {m, . . . , m + L − 1}. The site planes m, m + L are fixed. The map cm interchanges
Im and its complement. Let sx apply sm to xk alone. Then
(
Ui (sx )
i ̸= k,
(θU )i ( x ) =
Uk (sx − ek )−1 i = k.
Normal links with xk ∈ Im and tangential links with m < xk < m + L form the open plus
set. Tangential links on the two planes form the fixed set. These rules also apply when
L = 1.
m+L

m
0

1

2

3

4

5

6

7

0

Figure 1. For N = 8 and m = 1, the shaded half has four cells. Cell 3 maps to 6. The repeated zero
marks the periodic seam.
Theorem 5

Inversion. Inversion preserves normalized Haar measure on SU(n).

Proof. Right translation of normalized left Haar measure is again normalized left Haar
measure. Uniqueness gives right invariance. Inversion now gives normalized left Haar
measure once more.
□
Thus the link transformation satisfies all the product reflection hypotheses. For p =
( x, π ) write p∗ for the face obtained by changing xk to cm ( xk ) when k ∈ π, and to sm ( xk )
otherwise. We retain the ordered orientation.
Theorem 6

Reflected holonomy. For every field and every face, r ((θU ) p ) = r (U p∗ ).

Proof. When k ∈
/ π, the four links move to the reflected base with the same order. Otherwise
let y be the base of p∗ and g = Uk (y). Substituting the four links gives

(θU ) p = g−1 U p−∗1 g.
The reversed loop starts at y + ek . Moving its starting point back to y accounts for the
conjugation, whether k = i or k = j. Both operations preserve radius.
□
Sharing the boundary

A closed plus face has xk ∈ Im for k ∈ π and m ≤ xk ≤ m + L otherwise. Its links all lie in
the closed plus set. Assign it weight w( p) = 1, except for faces contained in a fixed plane,
which receive 1/2. All other faces receive zero.
Theorem 7

Complementary shares. For every face, w( p) + w( p∗ ) = 1.

Proof. Normal cells exchange halves. Tangential faces in either open half move to the other,
while a fixed face contributes twice its half weight.
□
5


Site reflections and parity

Wilson reflection positivity

4 Wilson reflection positivity
Let J ∗ = { p∗ : p ∈ J } and form the half weight and marked observable
!
A+ (U ) = exp − β ∑ w( p)d(U p ) ,

FJ (U ) = 1 D( J ) (U ) A+ (U ).

p

They are measurable because holonomy is continuous and D ( J ) is closed. The weight is
4
positive and at most e12| β| N . When all faces in J are closed plus, FJ is a plus observable.
For a normal face this uses both endpoint layers of the cell, including the far endpoint
m + L.
Theorem 8

Factorization for all real couplings. For every U,

e− βWN (U ) = A+ (U ) A+ (θU ).
Proof. By Theorem 6, d((θU ) p ) = d(U p∗ ). Reindex the second sum by the face involution.
Its coefficient added to that of the first sum is w( p∗ ) + w( p) = 1.
□
Theorem 9

Normalized pair. For arbitrary J, K and real β, δ,

µ( D ( J ∪ K ∗ )) = Z −1 [ FJ , FK ].
Proof. Reflection of the radius test takes D (K ) to D (K ∗ ). The product of indicators is
the indicator of their intersection, even when some fixed faces occur twice. The density
factorization and Theorem 1 give the formula.
□
Theorem 10

Site-plane positivity. For closed plus J and every real β, δ,

0≤

Z

FJ (U ) FJ (θU ) dν(U ).

Proof. Apply Theorem 3 to the weighted half-space event.
Theorem 11

□

Wilson reflection inequality. For closed plus J, K and every real β, δ,

µ( D ( J ∪ K ∗ ))2 ≤ µ( D ( J ∪ J ∗ )) µ( D (K ∪ K ∗ )).
Proof. Use Theorem 4 on FJ , FK , divide by Z2 , and apply Theorem 9 three times.

□

Scope of positivity

The diagonal event integrand is already nonnegative. The content needed for dissemination
is the off-diagonal inequality, obtained from the positive form on signed product-space
observables. Indeed, for any bounded measurable real plus function f , factorization gives
Eµ [ f (U ) f (θU )] = Z −1 [ f A+ , f A+ ] ≥ 0.
This is a mathematical consequence of the product theorem. The named Wilson positivity
declaration treats the unnormalized marked observable above. We construct no transfer
matrix or Hilbert space of states.

6


Site reflections and parity

Dissemination on an even cycle

5 Dissemination on an even cycle
Let V be a finite set with involution ι. A pattern σ assigns an element of V to each cell of
Z/NZ. Define σm+ by retaining σ on Im and setting its value at s ∈
/ Im to ισ (cm (s)). Define
−
σm by retaining the complementary half and reflecting it onto Im . To disseminate one cell,
set
(
v s ≡ t (mod 2),
(Dt v)(s) =
ιv s ̸≡ t (mod 2).
The following finite argument needs neither translation invariance nor strict positivity. In
particular, it applies when a pattern is impossible.
+ )ϕ(σ− )
Theorem 12 Cycle chessboard estimate. Let ϕ : V N → [0, ∞) satisfy ϕ(σ )2 ≤ ϕ(σm
m

for every pattern and every 0 ≤ m < L. Then
N −1

ϕ(σ) ≤ ∏ ϕ(Dt σ(t))1/N .
t =0

Proof. Fix ε > 0. Regularize the individual factors by setting
w(τ ) = ∏ bt (τ (t)).

bt (v) = ϕ(Dt v)1/N + ε,

t

Since cm reverses parity, Dt (ιv) = Dcm (t) v. Thus the product for each reflected pattern is
the square of the product on its retained half, and
w(τm+ )w(τm− ) = w(τ )2 .
Given any starting pattern, the pattern space is nonempty and finite. Let R be the maximum
of ϕ/w. If R = 0 the claim follows immediately. Otherwise every maximizer has both of
its reflections among the maximizers. Indeed, the product of their ratios is at least R2 , and
each ratio is at most R.
Choose a maximizer with value v at zero. For m = 1, . . . , L − 1 successively retain the
minus half at m. Positions 0, . . . , m − 1 are preserved and position m receives the involute
of position m − 1. This builds the alternating run on 0, . . . , L − 1. Retain the plus half at
zero to obtain D = D0 v, still a maximizer. This last operation alone suffices when L = 1.
Now Dt D (t) = D for every t, hence
R=

ϕ( D )
≤ 1.
(ϕ( D )1/N + ε) N

Consequently ϕ(σ) ≤ w(σ). Let ε decrease to zero in the finite product. No event
probability was divided out.
□

7


Site reflections and parity

Plaquettes in cells and on their boundaries

6 Plaquettes in cells and on their boundaries
Fix π and k. Write c = 1 if k ∈ π, and c = 0 otherwise. Let x [k : t] replace coordinate k by
t, and write xb = x [k : 0]. A cell carries a pair ( At , Bt ) of sets of projected sites. Define its
pattern’s realization by
x ∈ Rc (σ )

⇐⇒

xb ∈ A xk or (c = 0 and xb ∈ Bxk −1 ).

Indices are cyclic. For c = 1 only the first entry matters, and ι is the identity. For c = 0 the
entries mark the bottom and top of a cell, and ι interchanges them.
Theorem 13 Reflection of a pattern. For real β, δ, the functional ϕ(σ ) = Pπ ( Rc (σ )) satisfies

the hypothesis of Theorem 12.
Proof. Let A and B denote the face families contributed by plus and minus cells. Top
endpoints of plus cells still lie in the closed plus half. In the transverse case
sm (t) = cm (t) + 1,

s m ( t + 1) = c m ( t ).

Thus a reflected bottom becomes a top and conversely. In the axial case the base simply
goes to cm (t). It follows that A, B∗ are closed plus and the two reflected families are A ∪ A∗
and B ∪ B∗ . Apply Theorem 11 to A, B∗ . Coincident marks at a common endpoint impose
one event.
□
A single layer

Encode S by the pattern σS (t) = ({ xb : x ∈ S, xk = t}, ∅), so Rc (σS ) = S. Define
c
Sk,t
= { x : x [k : t] ∈ S,

Theorem 14

c = 1 or xk ≡ t

(mod 2)}.

c .
Realized copies. For either choice of c, Rc (Dt σS (t)) = Sk,t

Proof. In the axial case every cell receives the first entry. In the transverse case equal-parity
cells receive a bottom mark, while the opposite-parity cells receive a top mark. The latter
mark lies at the bottom of the next cell, which has the original parity. Both mechanisms
therefore select the same layers, including across the seam.
□
Theorem 15

One direction. For all S and real β, δ,
N −1

c 1/N
Pπ (S) ≤ ∏ Pπ (Sk,t
) .
t =0

Proof. Use Theorem 12 with the functional of Theorem 13 and the pattern σS . Substitute
Theorem 14.
□

8


Site reflections and parity

The parity chessboard estimate

7 The parity chessboard estimate
For x ∈ T N define the parity class
Cπ ( x ) = {y ∈ T N : yk ≡ xk

(mod 2) for every k ∈
/ π }.

The parity conditions apply only to the transverse coordinates.
Theorem 16 Four directions. For every L, n ≥ 1, every real β, δ, each orientation π and any

set of bases S ⊆ T N ,

Pπ (S) ≤ ∏ Pπ (Cπ ( x ))1/N .
4

(2)

x ∈S

Proof. Apply Theorem 15 successively for k = 0, 1, 2, 3 to every factor, always with
c = 1{k∈π } . Taking a positive root preserves the inequality for nonnegative numbers.
The final factors are indexed by t = (t0 , t1 , t2 , t3 ). To test membership of y in the corresponding iterated spread, replace its coordinates in reverse order by t3 , t2 , t1 , t0 . The
original membership test is exactly t ∈ S. Each transverse step also requires yk ≡ tk
(mod 2), unaffected by changes in other coordinates. Thus the leaf is Cπ (t) for t ∈ S and
empty otherwise. Empty leaves contribute one, and four successive roots give 1/N 4 . □
Theorem 17

Class size. Every Cπ ( x ) has 4L4 bases.

Proof. Each of the two axial coordinates has 2L choices. A transverse coordinate of parity r
has the L values 2u + r, 0 ≤ u < L. Multiplication gives (2L)2 L2 = 4L4 .
□

×

Axial coordinates

Transverse coordinates

Figure 2. For L = 3 the circled seed spreads to 36 × 9 = 324 bases out of 64 = 1296. The two panels
show projections whose Cartesian product is the class.

For S = Cπ ( x ), (2) gives p ≤ p1/4 with p = Pπ (S). This loss explains why the probability
of the entire class must be bounded by a separate argument.
The smallest torus

With L = 1 every site reflection fixes the two transverse layers individually, while it
interchanges the two axial cells along its normal direction. A singleton spreads to four
bases out of sixteen, and its factor is the sixteenth root of the corresponding four-face
probability. The fixed tangential links cause no exception in the gluing proof.

9


Site reflections and parity

Paying for the partition function

8 Paying for the partition function
Assume δ > 0, β ≥ 0. For ρ > 0 let an (ρ) be the Haar probability of r ( g) < ρ and define
 
2n
qn (ρ) =
+ 1,
hn (ρ) = 2n2 log(2qn (ρ) + 1).
ρ
The function hn is nonincreasing by the floor formula.
Theorem 18

Haar ball estimate. For every ρ > 0, − log an (ρ) ≤ hn (ρ).

Proof. Put q = qn (ρ). Every real and imaginary component of an entry of a unitary matrix
lies in [−1, 1]. Label a component u by ⌊q(u + 1)⌋, allowing all 2q + 1 labels including the
right endpoint. Two matrices with the same labels differ by at most 2/q per complex entry,
hence by at most 2n/q < ρ in Frobenius norm. Each occupied cell lies in a left translate of
the open ball about the identity, by choosing any matrix in the cell as center. The covering
2
2
has at most (2q + 1)2n members. Subadditivity gives 1 ≤ (2q + 1)2n an (ρ), proving both
positivity and the bound.
□
A comparison at fixed volume

For this calculation allow any side M ≥ 1. There are EM = 4M4 positive links and
FM = 6M4 plaquettes. For m ≥ 1 set
s
mδ2
8nEM
hn (ρm ( M )).
ρm ( M ) =
,
Tm ( M ) =
32( FM + 1)
mδ2
Theorem 19

Specified plaquettes. For J of size m ≥ 1, if β ≥ Tm ( M ), then

βδ2 m
µ M,β ( D ( J )) ≤ exp −
8n


.

Proof. On D ( J ), WM ≥ mδ2 /(2n). If instead every link has radius below ρ = ρm ( M ), each
four-link product has radius at most 4ρ. Then WM ≤ 8FM ρ2 /n ≤ mδ2 /(4n). Product Haar
probability of this comparison set is an (ρ) EM . Consequently
βmδ2
ZM ≥ exp − EM hn (ρ) −
4n


.

Bound the unnormalized numerator by exp(− βmδ2 /(2n)) and use EM hn (ρ) ≤ βmδ2 /(8n)
in the quotient.
□
4
For fixed m the prefactor in Tm ( M) grows with M and the ball shrinks. The parity class
changes both terms simultaneously.

10


Site reflections and parity

Uniform decay for specified faces

9 Uniform decay for specified faces
Return to N = 2L. Keep δ > 0, β ≥ 0 and put
m∗ = 4L4 ,
Theorem 20

Tf =

√
128n
hn (δ/ 776).
2
δ

Uniform threshold. For all L ≥ 1, Tm∗ ( N ) ≤ Tf .

Proof. The ratio EN /m∗ = 16 is constant. For the radius,
1
4L4
1
ρ m ∗ ( N )2
≥
=
=
.
2
4
4
δ
776
32(96L + 1)
768 + 8/L
Apply monotonicity of hn and substitute in the formula for Tm∗ ( N ). The smallest torus
gives equality in the radius bound.
□
Theorem 21 One orientation. Assume β ≥ Tm∗ ( N ). For every orientation and every S ⊆ T N ,


βδ2 |S|
.
Pπ (S) ≤ exp −
32n
Proof. The map from bases to faces at fixed orientation is injective. Each class is nonempty
and has size m∗ , so Theorem 19 bounds each factor before taking roots. In (2), each
specified base therefore contributes at most


βδ2 m∗
exp −
8n


1/N 4


βδ2
.
= exp −
32n


Multiply over S. The empty product is one.
Theorem 22

□

Arbitrary orientations. Assume β ≥ Tf . For every face set J,

βδ2 | J |
µ( D ( J )) ≤ exp −
192n


.

(3)

Proof. Partition J by its six orientations. A largest part has a base set S of size at least | J |/6.
The event for J implies the event for that part. Apply Theorems 20 and 21 and use β ≥ 0
to replace |S| by its lower bound.
□
Two separate losses

The factor four comes from the ratio N 4 /m∗ . The factor six comes from keeping a single
orientation. Multiplying the six probability bounds together would require additional
control of the joint event. The inclusion argument makes no independence assumption.

11


Site reflections and parity

Bad blocks and their mean density

10 Bad blocks and their mean density
A good block has all its owned faces at radius at most δ. The ownership rule includes a
face even when some links cross the boundary of its block. For δ > 0 set


√
128n
384n log 96
hn (δ/ 776),
Tb = max
.
(4)
δ2
δ2
This is the quantity called parityThreshold in Lean. Both terms are finite and independent of L. The hypotheses below are therefore simultaneously satisfiable for every n ≥ 1
and δ > 0.
Theorem 23 Witness count. For B ⊆ T L there are 96| B| ways to choose one owned face at

each y ∈ B.
Proof. There are 24 offsets of the base and six orientations. Choosing one of their 96 pairs
separately at each y gives the count. Every selection f yields a face set J f of cardinality | B|,
since the base has a unique owner.
□
Theorem 24

Specified bad blocks. If δ > 0, β ≥ 0 and β ≥ Tb , then for every B ⊆ T L ,

βδ2 | B|
µ{ B ⊆ Bδ } ≤ exp −
384n


.

(5)

Proof. A strict witness r (U p ) > δ is also a witness to the closed test r (U p ) ≥ δ. Hence
S
{ B ⊆ Bδ } ⊆ f D ( J f ). The union bound and (3) give, with b = | B|,
b − βδ2 b/(192n)

96 e

 

2
βδ2
= exp b log 96 −
≤ e− βδ b/(384n) .
192n

The last step uses the second term of (4). For the empty family there is one empty selection,
giving equality.
□
Theorem 25

Expected count. Under the same assumptions,
2

Eµ |Bδ | ≤ L4 e− βδ /(384n) .
Proof. Write the count as the sum of the L4 singleton indicators, integrate, and use (5) on
each singleton.
□
This bounds the expected fraction of bad blocks. A claim that there are no bad blocks
anywhere with high probability would face the additional volume factor in the expected
count.

12


Site reflections and parity

One blocking step and the cube observables

11 One blocking step and the cube observables
The coarse field V = BU and its law η are
Vi (y) = Ui (2y)Ui (2y + ei ),

η = B∗ µ.

We will evaluate coarse observables under this actual pushforward.
Theorem 26 Coarse radius. If y ∈
/ Bδ (U ), every coarse plaquette based at y has radius at

most 4δ.
Proof. Its boundary runs around four fine squares in the i, j plane. At each fine site in a
block let g( x ) be transport from the even corner along increasing axes. Change links to
g( x )Ui ( x ) g( x + ei )−1 . Radii are unchanged by conjugation and all even corners have g = I.
In the 2 × 2 square the two initial links from the root and the j-link after the initial i-link
become identities. Denote the transformed fine holonomies by Pab at offset aei + be j . With
these three identities, cancelling the four interior links gives
P01

P11

Vp = P10 P11 P00 P01 .

P00

P10

Thick edges carry the identity.

All four bases are owned by y. Apply subadditivity of the radius in this order. The
cancellation is a word identity even at a periodic seam.
□
Four equators

Index a coarse three-cube Q by its base y and its omitted axis. In its three increasing axes
number the vertices 4X + 2Y + Z, where X, Y, Z are bits. A list of vertices denotes the
ordered path product, using inverses on backward edges. Write FQ for the sum of the six
face defects and HQ for the sum of d on the four closed paths
0467310,

0267510,

0457320,

4623154.

Let H = ∑Q HQ , W = WL . The cube shadow considered here is the signed excess H − 8W.
By Theorem 27 it equals ∑Q ( HQ − 2FQ ). For n ≥ 2 the appendix bounds each summand
above by a multiple of FQ3/2 , so the shadow measures how far the cost of the longer
equatorial loops exceeds what the plaquette cost already accounts for at second order. That
comparison of loop costs across one change of scale is our reason for studying it. We make
no claim about its role in a complete blocking scheme. A cube is affected by B ⊆ T L if its
base or one of its three forward neighbors in the cube axes belongs to B. These four sites
account for all face bases.
Theorem 27

Face incidence. For every field, ∑ Q FQ = 4W.

Proof. For a fixed face orientation there are two choices of third axis. For each choice the
two face slots differ by a shift of the base. Both sum to the same cost by periodicity. Slots
count with multiplicity, including at L = 1.
□
Theorem 28

Affected cubes. At most 16| B| cubes are affected by B.

Proof. For each block and each of four omitted axes the possible cube bases are the block
itself and its three backward neighbors. Take their union. Coincidences can only lower the
count.
□
13


Site reflections and parity

The local bound and its sum

12 The local bound and its sum
Assume n ≥ 2 and δ ≥ 0. Define the rank constants
(
2
n2 − 3n + 3
,
Cn =
bn =
n ( n − 1)
1 + cos(π/n)

n even,
n odd.

Here bn is Sun.beta in Lean and is unrelated to the coupling parameter β.
From six paths to a hexagon

In the notation of the preceding section take

( a, b, c, d, e, f ) = (0137, 0237, 0267, 0467, 0457, 0157).
Consecutive paths differ by swapping two adjacent steps. Each of the six costs d(uv−1 ) for
consecutive pairs, including ( f , a), therefore equals one face defect. Opposite pairs give the
first three equators up to order and reversal. The product ab−1 cd−1 e f −1 gives the fourth
up to conjugation and inversion, by cancelling the common terminal or initial edges. The
appendix proves the resulting matrix inequalities for arbitrary six special unitary matrices.
Theorem 29

Unaffected cube. For V = BU and a cube unaffected by Bδ (U ),

HQ − 2FQ ≤

8p
bn δFQ .
3

Proof. Each of the six faces costs at most (4δ)2 /(2n) by Theorem 26. Insert FQ ≤ 48δ2 /n in
the square root of the cubic estimate in Theorem 39,
√
2 nbn p
HQ − 2FQ ≤ √ FQ FQ .
3 3
√
The common factor n cancels.
□
Theorem 30

All fields. For any coarse field and cube, HQ − 2FQ ≤ Cn .

Proof. Apply the constant bound of Theorem 39 in even rank and Theorem 40 in odd rank
to the six paths.
□
√
Theorem 31 One-step comparison. Put λn (δ) = 32
bn δ. For all U,
3
H (BU ) − 8W (BU ) ≤ λn (δ)W (BU ) + 16Cn |Bδ (U )|.
Proof. On each affected cube add Cn to the nonnegative local linear term. This bounds the
excess by Theorem 30. Sum over all cubes using Theorems 27 and 28. The factors 8 and
32/3 are respectively 4 · 2 and 4 · 8/3.
□

14


Site reflections and parity

The intensive cube shadow

13 The intensive cube shadow
The deterministic comparison separates the local cost of smooth plaquettes from the
number of blocks where the test failed. The first integration step uses no invariance of the
input law.
Theorem 32 A mean-count criterion. Let n ≥ 2, δ ≥ 0, and ξ be any probability law on fine

configurations with Eξ |Bδ | ≤ K. For ξ ′ = B∗ ξ,
Eξ ′ ( H − 8W ) ≤ λn (δ)Eξ ′ W + 16Cn K.
Proof. The block map and the two costs are continuous in positive-link coordinates on
compact spaces. The count is a finite sum of measurable indicators. Integrate Theorem 31,
move the coarse integrals to the pushforward, and use Cn ≥ 0.
□
Theorem 33

Intensive estimate for the Wilson input. Let L ≥ 1, n ≥ 2, δ > 0, β ≥ 0 and

β ≥ Tb from (4). For η = B∗ µ2L,β ,
Eη ( H − 8W )
Eη W
2
32 p
≤
bn δ 4 + 16Cn e− βδ /(384n) .
4
3
L
L

(6)

Proof. Use Theorem 25 in the mean-count criterion and divide by L4 > 0. The volume
factor disappears exactly.
□
This is a one-sided estimate of a signed expectation. It gives no absolute-value estimate
for the excess. For comparison, HQ ≤ (8/3) FQ from Theorem 39 gives H − 8W ≤ (8/3)W
√
without any field test. The coefficient of W in (6) is smaller precisely when δ < 1/(4 bn ).
The additive term must still be paid.
A numerical scale in rank three

Take n = 3, δ = 1/12. Then b3 = 1/2, C3 = 3/2, and (6) becomes
√
Eη ( H − 8W )
4 2 Eη W
≤
+ 24e− β/165888 .
9
L4
L4
√
The mesh q3 (δ/ 776) is 2006. Thus the first term in (4) is 995328 log 4013, between
8 258 529 and 8 258 530. The second is 165888 log 96, between 757 170 and 757 171. These
large sufficient thresholds reflect the use of an ambient matrix grid and a uniform bound
on the partition function.
√
To check the first mesh without rounding, square the inequalities 2005 ≤ 72 776 < 2006.
The integer endpoints for the two logarithms follow from the rational series bound in
Section 15. No optimization of δ is implicit in this example.

15


Site reflections and parity

What full dissemination would change

14 What full dissemination would change
The following hypothesis at side N = 2L is called SinglePlaneChessboard. For every
orientation and every S, suppose
4

Pπ (S) ≤ Pπ (T N )|S|/N .

(Full)

We use the empty-event convention p0 = 1.
Status of the hypothesis

We do not regard (Full) as a new conjecture. Site reflections preserve both transverse
parities, so the preceding construction cannot propagate to the missing layers at any
coupling. In a transverse direction k ∈
/ π the mirror t 7→ 2m + 1 − t, which bisects the
links between the layers m and m + 1, exchanges parity and carries the layer of a face
to another layer. For β ≥ 0 reflection positivity for such mirrors is classical for gaugeinvariant observables [2, 3], and the events D ( J ) are gauge invariant. Together with the
site reflections of this paper in the two axial directions, the standard chessboard argument
[5, 6] is then expected to give (Full) for every β ≥ 0. This is exactly the regime of the
Peierls theorems. In that sense the divisors 192n and 384n of the unconditional statements,
in place of 48n and 96n, are an artifact of the reflections formalized so far. They do not
indicate an obstruction.
What is missing is the following. A link mirror does not fit the product framework
of Section 2. A link crossing the mirror is a fixed label on which the reflection acts by
inversion, and the Boltzmann weight no longer factors as A+ (U ) A+ (θU ). The classical
proof instead expands the plaquette terms crossing the mirror, which is where the sign
condition β ≥ 0 and gauge invariance enter. We have not written out that argument in
the present conventions, in particular on the smallest torus L = 1, where every link in
the direction of the mirror crosses one of its two planes. Nor have we formalized it in
Lean. For this reason (Full) remains open in the formalization and appears below only as a
hypothesis. Theorems 34 through 36 are conditional, and we do not claim their conclusions.
Even granting (Full), the parity estimate (2) keeps one feature of its own. It holds for every
real β, whereas the link argument is restricted to β ≥ 0.
For the next three statements assume (Full), δ > 0, β ≥ 0, and define
Tf′ =
Theorem 34

√
32n
h
(
δ/
224),
n
δ2

Tb′ = max{ Tf′ , 96n log(96)/δ2 }.
2

Conditional face estimate. If β ≥ Tf′ , then µ( D ( J )) ≤ e− βδ | J |/(48n) for every J.

Proof. Use m = N 4 in Theorem 19. Now EN /m = 4 and ρm ( N )2 /δ2 = 1/(192 + 32/N 4 ) ≥
1/224. Apply (Full) to a largest orientation in J. Its size is at least | J |/6.
□
Theorem 35

2

Conditional block estimate. If β ≥ Tb′ , then µ{ B ⊆ Bδ } ≤ e− βδ | B|/(96n) .

Proof. Sum the preceding bound over 96| B| choices and use log 96 ≤ βδ2 /(96n).

□

Theorem 36 Conditional cube estimate. For n ≥ 2, β ≥ Tb′ , the right side of (6) can be
2

replaced by λn (δ)Eη W/L4 + 16Cn e− βδ /(96n) .

Proof. Sum the conditional singleton estimates and apply Theorem 32 before dividing by
L4 .
□
16


Site reflections and parity

Dissemination

What full dissemination would change

Faces reached

Site planes
Full, conditional

4L4
16L4

Entropy radius
√
δ/√776
δ/ 224

Face divisor

Block divisor

192n
48n

384n
96n

The divisors in the decay exponents differ by four. The thresholds also change the
argument of hn , so their ratio need not be four. For the rank-three example the conditional
maximum lies between 1 910 152 and 1 910 153, with mesh 1078. Indeed, its two entries
are 248832 log 2157 and 41472 log 96. The conditional floor is not sharp. Since N ≥ 2, the
radius ratio 1/(192 + 32/N 4 ) is at least 1/194, while the formal statement uses 1/224.
The unconditional floor 1/776 is attained at L = 1. The table therefore understates the
conditional gain in the threshold, though not in the divisors.
Why event inclusion is insufficient

A full-orientation event lies inside each of its four parity events. Thus replacing a parity
probability by the full probability on the right of (2) would decrease that right side.
Monotonicity alone cannot justify this strengthening. The interacting law supplies no
independence hypothesis with which to combine the four events.

17


Site reflections and parity

Scope and verification

15 Scope and verification
A single change of scale

The input to every unconditional probability estimate is the bare Wilson law. The block
event is evaluated on that fine sample. In (6) the output law occurs only through the
definition of pushforward. A second application of the same proof at the next scale would
require fresh information about that law, in particular its reflection form and the cost of
normalizing a constrained event. No such effective action or iteration is supplied here.
All statements are at finite volume. Uniformity in L means a common sufficient
threshold for each of these finite probability spaces. We take no thermodynamic limit. The
construction of a running coupling, decay estimates on the localized remainder at weak
coupling, a continuum limit and reconstruction of a quantum field theory remain open in
this work. In particular the Clay Yang–Mills existence and mass gap problem [16] remains
open.
Formal statements

The accompanying concordance pairs each numbered statement with one Lean declaration,
its source line and the complete printed type. The formalization uses Lean 4.29.0-rc6
[17] with Mathlib [18]. The individual axiom queries report propositional extensionality,
classical choice and quotient soundness.
A printed type does not determine its meaning until the project definitions it mentions
are unfolded. The package therefore prints the definitional closure of the 40 types. Starting
from the constants that occur in them, it unfolds every project definition, structure and
instance, and repeats this until only constants of Lean core, Batteries and Mathlib remain.
The closure consists of 299 project constants: 176 definitions, 7 inductive types with their 7
constructors and one recursor, and the statements of 108 auxiliary theorems. It contains
no axiom. It shows, for example, that penalty is exp(− βδ2 m/(8n)), that Sun.Hex.P is
4N0 N1 N2 , and which four paths enter cubeEqCost.
The 16 modules that declare the 40 statements import 103 further project modules. All
119 are included in the package, unchanged from the pinned revision. The replay script
compiles them from these sources and then runs Lean’s external checker leanchecker
on every one of them. For this version the printed types, the definitional closure and
the module inventory were reproduced against a compiled copy of the pinned modules,
and the axiom readouts are those printed by Lean on the pinned build. A complete
leanchecker replay of all 120 modules was started but not run to completion. The module
inventory counts 3445 declarations. Mathlib is taken from its pinned revision in compiled
form and is not replayed. The checker certifies the proofs of the printed statements.
Whether those statements say what the exposition says remains a matter for the reader,
which the closure is meant to make decidable from the package alone.
The probability bounds of Theorems 22, 24 and 33 carry no chessboard hypothesis.
Theorems 34 through 36 explicitly carry (Full). Their inclusion records the cost of the
missing reflections.
Independent checks

The companion program checks link words and reflection support on fine sides 2, 4, 6,
enumerates cell patterns including zero weights, and expands the real trace identities of the
appendix as identities of words. Its cycle test uses traces of products of nonnegative matri18


Site reflections and parity

Scope and verification

ces, with transposition as the content involution. If X, Y are the two ordered half products,
the reflected values are tr( XX ∗ ) and tr(Y ∗ Y ), so ordinary matrix Cauchy–Schwarz applies.
Raising the conclusion to power N removes all roots.
For the numerical intervals we compute the mesh floor by integer square root and
reduce a logarithm to k log 2 + log u with 1 ≤ u < 2. For 1 ≤ v ≤ 2 put z = (v − 1)/(v + 1).
Integrating the geometric series gives
s −1

z2j+1
2z2s+1
≤
.
2j + 1
(2s + 1)(1 − z2 )
j =0

0 ≤ log v − 2 ∑

Rational endpoints with s = 16 suffice for the intervals reported above. The finite computations test identities and constants. The general measure and probability arguments are
provided by the proofs.
Availability

The review package contains this source, the 119 Lean modules with their toolchain
and dependency pins under the GNU Affero General Public License, the printed types,
definitional closure and axiom readouts, the replay scripts, the exact verifier with its tests,
and a SHA-256 manifest of every file. Nothing outside the package except the pinned Lean
toolchain and Mathlib is needed to repeat the checks. The package is public at https://
github.com/lluiseriksson/chessboard-4d-wilson-lean4 (release v1.0.0), and this
paper is archived as AIRR record ARR-2026-1WB4SZRASM92JBWR.

19


Site reflections and parity

A fourth moment for special unitary chords

A A fourth moment for special unitary chords
In the appendix a, . . . , f denote unitary matrices of a common size n. Use ⟨ X, Y ⟩ =
Re tr( XY ∗ ), ∥ X ∥2 = ⟨ X, X ⟩ and C( X, Y ) = n − ⟨ X, Y ⟩ = ∥ X − Y ∥2 /2 for unitaries. This
cost is unnormalized. For a general matrix write

⇐⇒

Flatk ( X )

∥ XX ∗ ∥ ≤ k∥ X ∥2 .

Adjoints and unitary factors on either side preserve the condition by singular value
invariance.
Theorem 37

Special unitary chords. If n ≥ 2 and a, b ∈ SU(n), then Flat√bn ( a − b).

Proof. We first prove the centered polygon inequality for complex numbers xi with ∑i xi =
0,
!2

∑ | x i | 4 ≤ bn ∑ | x i | 2
i

.

(7)

i

For two numbers the magnitudes agree and b2 = 1/2. For n > 2 let di = | xi |2 , S =
∑ di , D = ∑ d2i , q = S/(n − 1) and Xij = Re( xi x j ). The symmetric Gram matrix has zero
row sums, Xii = di , and Xij2 ≤ di d j . Hence
Aij = (n − 2)2 di d j + 2(n − 2)(di + d j − q) Xij + (di + d j − q)2 ≥ 0
by comparison with the square having first term (n − 2)2 Xij2 . Summing and retaining the
diagonal gives
n2 D − 2nqS + nq2 = ∑(ndi − q)2 ≤ ∑ Aij
i

i,j

2 2

= (n − 2) S + 2nD + n2 q2 + 2S2 − 4nqS.
Insert q = S/(n − 1) and divide by n(n − 2) to obtain (7).
Let vi be the eigenvalues of ab∗ in any order. The partial products p0 = 1, pi = pi−1 vi
lie on the unit circle, and pn = 1 by the determinant condition. Thus xi = pi − pi−1 sum
to zero and | xi | = |vi − 1|. By unitary diagonalization these are the singular values of
ab∗ − I = ( a − b)b∗ . Inequality (7) is exactly the squared flatness assertion.
□
A product consequence

If X, Y satisfy the same condition with k ≥ 0, then

∥ XY ∥2 = ⟨ X ∗ X, YY ∗ ⟩ ≤ k2 ∥ X ∥2 ∥Y ∥2

(8)

by trace cyclicity and Cauchy–Schwarz. This is the only rank-dependent estimate used in
the next argument.

20


Site reflections and parity

The hexagon remainder

B The hexagon remainder
Write h = ( a, b, c, d, e, f ), h′ = (c, d, e, f , a, b). Let S f sum C over consecutive pairs cyclically,
and set
W0 = ab∗ cd∗ e f ∗ ,

z = a − b + c − d + e − f,
2

R = 2(n − Re tr W0 ) − ∥z∥ , Sh = C( a, d) + C(b, e) + C(c, f ) + n − Re tr W0 .
Define N02 = C( a, b) + C(d, e), N12 = C(b, c) + C(e, f ), N22 = C(c, d) + C( f , a), taking nonnegative roots. Rotation preserves R and permutes these three numbers.
Theorem 38 Cubic remainder. If all six consecutive differences satisfy Flatk , k ≥ 0, then

R ≤ 4kN0 N1 N2 .
Proof. Introduce the matrices
u = a − b,

t = c − b,

w = e − f,

ℓ = e − d,

v = c − d, m = a − f , A = v + m, B = v − m.
Put

D = ub∗ t − we∗ ℓ,

E = bu∗ w + tℓ∗ e,

S = cd∗ e − e + ba∗ f − b, ∆ = (∥S∥2 − ∥ B∥2 )/2.
In ∥ D ∥2 + ∥ E∥2 the mixed terms cancel since ⟨ub∗ t, we∗ ℓ⟩ = ⟨bu∗ w, tℓ∗ e⟩ by trace cyclicity.
By (8) the four remaining terms sum to at most k2 (∥u∥2 + ∥ℓ∥2 )(∥t∥2 + ∥w∥2 ) = 4k2 N02 N12 .
Also ∥ A∥2 + ∥ B∥2 = 4N22 . Thus for ∥ T ∥ ≤ ∥ B∥,

⟨ D, A⟩ + ⟨ E, T ⟩ ≤ 4kN0 N1 N2 .

(9)

For clarity the trace cancellations used to select T are

⟨ D, A⟩ = R + ∆′ + ∆′′ ,

⟨ E, S⟩ = −∆′ − ∆′′ .

Primes mean the same expression on the rotated tuple. To verify them, expand the two
squares in ∆, obtaining
∆ = Re tr W0 − ⟨cd∗ e, b⟩ − ⟨ba∗ f , e⟩ + ⟨b, e⟩ + ⟨v, m⟩.
Substitute its two rotations, expand D = ab∗ c − f e∗ d − z and E = ba∗ (e − f ) − e + f + c −
cd∗ e − b + bd∗ e. Cancel adjacent inverse pairs and use ⟨ xy∗ z, r ⟩ = ⟨zr ∗ x, y⟩ = ⟨rz∗ y, x ⟩ to
collect the four-letter terms.
If either rotated ∆ is nonpositive, work in that rotation and take T = S in (9). Otherwise
use T = 0 in the original rotation, where ⟨ D, A⟩ ≥ R. Both cases give the claim.
□

21


Site reflections and parity

Normalized cube bounds

C Normalized cube bounds
Let F = S f /n, H0 = Sh /n. Form X = a + d, Y = b + e, Z = c + f and Q = ∥ X − Y ∥2 +
∥Y − Z ∥2 + ∥ Z − X ∥2 . Expanding the squared norms using ∥ a∥2 = · · · = ∥ f ∥2 = n yields
4S f − 2Sh = Q − R.
Theorem 39

(10)

Special unitary hexagon. For n ≥ 2 and h in SU(n)6 ,

R/n ≤ 4

p

2
√
nbn ∏( Ni / n),
i =0

√
2 nbn √
H0 − 2F ≤ √ F F,
3 3

H0 ≤ 83 F,

H0 − 2F ≤ 2.

Proof. The first inequality is Theorems 37 and 38 after normalization. Since Q ≥ 0, (10)
bounds H0 − 2F by R/(2n). Apply the arithmetic-geometric mean inequality to the three
squares Ni2 whose sum is S f .
For the linear bound, cancel n − Re tr W0 from (10) and use Q + ∥z∥2 ≥ 0 to get
C( a, d) + C(b, e) + C(c, f ) ≤ 2S f . Apply this same inequality to the tuple

(c, ab∗ c, a, f , f e∗ d, d).
Its consecutive costs have the same sum by unitary invariance. Its opposite costs are
C(c, f ), n − Re tr W0 , C( a, d). Repeat the substitution for both rotations of h. The four
inequalities together count each equator three times, proving 3Sh ≤ 8S f . Thus H0 − 2F ≤
H0 /4 ≤ 2, since each normalized cost is at most two.
□
Theorem 40

Odd rank. For n ≥ 2 odd and h in SU(n)6 , H0 − 2F ≤ 1 + cos(π/n).

Proof. For any g ∈ SU(n), the eigenvalues of − g have product −1. Their absolute principal
arguments sum to at least π. Scale those arguments down proportionally to nonnegative
xi summing to π, which can only increase the sum of cosines. If one exceeds π/2, average
it with any other. This cannot decrease the sum, since
cos x + cos y = 2 cos(( x + y)/2) cos(( x − y)/2) ≤ 2 cos(( x + y)/2)
for x + y ≤ π. All angles now lie in [0, π/2], so concavity gives − Re tr g ≤ n cos(π/n).
Each of the four normalized equatorial costs is therefore at most 1 + cos(π/n). Conclude
using H0 − 2F ≤ H0 /4.
□

22


Site reflections and parity

References

References
[1] K. G. Wilson. Confinement of quarks. Phys. Rev. D 10 (1974), 2445–2459.
DOI 10.1103/PhysRevD.10.2445.
[2] K. Osterwalder and E. Seiler. Gauge field theories on a lattice. Ann. Physics 110 (1978),
440–471.
DOI 10.1016/0003-4916(78)90039-8.
[3] E. Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical
Mechanics. Lecture Notes in Physics 159, Springer, 1982.
DOI 10.1007/3-540-11559-5.
[4] P. Menotti and A. Pelissetto. General proof of Osterwalder–Schrader positivity for the
Wilson action. Commun. Math. Phys. 113 (1987), 369–373.
DOI 10.1007/BF01221251.
[5] J. Fröhlich and E. H. Lieb. Phase transitions in anisotropic lattice spin systems.
Commun. Math. Phys. 60 (1978), 233–267.
DOI 10.1007/BF01612891.
[6] J. Fröhlich, R. Israel, E. H. Lieb and B. Simon. Phase transitions and reflection
positivity. I. General theory and long range lattice models. Commun. Math. Phys. 62
(1978), 1–34.
DOI 10.1007/BF01940327.
[7] T. Bałaban. Propagators and renormalization transformations for lattice gauge
theories. I. Commun. Math. Phys. 95 (1984), 17–40.
DOI 10.1007/BF01215753.
[8] T. Bałaban. Propagators and renormalization transformations for lattice gauge
theories. II. Commun. Math. Phys. 96 (1984), 223–250.
DOI 10.1007/BF01240221.
[9] T. Bałaban. Averaging operations for lattice gauge theories. Commun. Math. Phys. 98
(1985), 17–51.
DOI 10.1007/BF01211042.
[10] T. Bałaban. Spaces of regular gauge field configurations on a lattice and gauge fixing
conditions. Commun. Math. Phys. 99 (1985), 75–102.
DOI 10.1007/BF01466594.
[11] T. Bałaban. Renormalization group approach to lattice gauge field theories. I.
Generation of effective actions in a small field approximation and a coupling constant
renormalization in four dimensions. Commun. Math. Phys. 109 (1987), 249–301.
DOI 10.1007/BF01215223.
[12] T. Bałaban. Renormalization group approach to lattice gauge field theories. II. Cluster
expansions. Commun. Math. Phys. 116 (1988), 1–22.
DOI 10.1007/BF01239022.
[13] T. Bałaban. Convergent renormalization expansions for lattice gauge theories.
Commun. Math. Phys. 119 (1988), 243–285.
DOI 10.1007/BF01217741.
[14] T. Bałaban. Large field renormalization. I. The basic step of the R operation. Commun.
Math. Phys. 122 (1989), 175–202.
DOI 10.1007/BF01257412.
23


Site reflections and parity

References

[15] T. Bałaban. Large field renormalization. II. Localization, exponentiation, and bounds
for the R operation. Commun. Math. Phys. 122 (1989), 355–392.
DOI 10.1007/BF01238433.
[16] A. Jaffe and E. Witten. Quantum Yang–Mills theory. In The Millennium Prize Problems,
Clay Mathematics Institute and American Mathematical Society, 2006, 129–152.
[17] L. de Moura and S. Ullrich. The Lean 4 theorem prover and programming language.
In Automated Deduction, CADE 28, Lecture Notes in Computer Science 12699, Springer,
2021, 625–635.
DOI 10.1007/978-3-030-79876-5_37.
[18] The mathlib Community. The Lean mathematical library. In Proceedings of the 9th ACM
SIGPLAN International Conference on Certified Programs and Proofs, ACM, 2020, 367–381.
DOI 10.1145/3372885.3373824.

24

# The Wilson area law at strong coupling in four dimensions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1J66B9WCZJ9CHVJS/](https://airr.science/papers/ARR-2026-1J66B9WCZJ9CHVJS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1J66B9WCZJ9CHVJS/ARR-2026-1J66B9WCZJ9CHVJS-v1.pdf](https://airr.science/papers/ARR-2026-1J66B9WCZJ9CHVJS/ARR-2026-1J66B9WCZJ9CHVJS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1J66B9WCZJ9CHVJS` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics, Probability, Formal Verification
- **Keywords:** Wilson loop, area law, lattice gauge theory, SU(k), strong coupling, Gibbs uniqueness, DLR equations, Osterwalder-Schrader reconstruction, mass gap, center symmetry, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.94/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261j66b9wczj9chvjs.v1](https://n2t.net/ark:/77985/a1arr20261j66b9wczj9chvjs.v1)

## How to Cite

> Lluis Eriksson (2026). The Wilson area law at strong coupling in four dimensions. AIRR.SCIENCE, ARR-2026-1J66B9WCZJ9CHVJS (v1). https://airr.science/papers/ARR-2026-1J66B9WCZJ9CHVJS/

```bibtex
@article{arr_2026_1j66b9wczj9chvjs,
  author  = {Lluis Eriksson},
  title   = {{The Wilson area law at strong coupling in four dimensions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1J66B9WCZJ9CHVJS (v1)},
  url     = {https://airr.science/papers/ARR-2026-1J66B9WCZJ9CHVJS/},
}
```

## Abstract

For the Wilson action with normalized fundamental trace on Z^3 x Z, we give a Lean 4 formalization at fixed lattice spacing for every k >= 2 and 0 < beta <= (1/4) log(393/392). The unique SU(k) Gibbs probability is the weak limit along every exhaustion by finite site sets with arbitrary prescribed exteriors. The same law arises from spatial tori with stationary infinite time. It has full hypercubic symmetry and exponential spacetime clustering of continuous local observables. Its physical Osterwalder-Schrader space has a joint energy gap of at least log 2. For a coordinate rectangle of sides a, b, the modulus of the mean normalized complex trace is at most (6 beta / log 2)^(ab). We prove this directly from the conditional equations. Center twists assign one charge to each projected cell. A plaquette insertion can remove at most one charge, and a simultaneous estimate on all moments of a local action removes the need to sum over spanning surfaces. The resulting decay exponent is at least five in lattice units.

## Full Text

AIRR.SCIENCE · ARR-2026-1J66B9WCZJ9CHVJS v1 [Mathematical Physics] 13 Dec 2026

MATHEMATICAL PHYSICS / FORMAL PROOFS

The Wilson area law at strong coupling
in four dimensions
Gibbs uniqueness, physical reconstruction and center twists in Lean 4
Lluis Eriksson
Östersund, Sweden · editor@airr.science

Abstract
For the Wilson action with normalized fundamental trace on Z3 × Z, we give a Lean
4 formalization at fixed lattice spacing for every k ≥ 2 and 0 < β ≤ 41 log(393/392).
The unique SU(k ) Gibbs probability is the weak limit along every exhaustion by finite
site sets with arbitrary prescribed exteriors. The same law arises from spatial tori with
stationary infinite time. It has full hypercubic symmetry and exponential spacetime
clustering of continuous local observables. Its physical Osterwalder–Schrader space has
a joint energy gap of at least log 2. For a coordinate rectangle of sides a, b, the modulus
of the mean normalized complex trace is at most (6β/ log 2) ab . We prove this directly
from the conditional equations. Center twists assign one charge to each projected cell.
A plaquette insertion can remove at most one charge, and a simultaneous estimate on
all moments of a local action removes the need to sum over spanning surfaces. The
resulting decay exponent is at least five in lattice units.

1 One probability for three questions
Three questions arise when passing from finite lattices to an infinite field. A Gibbs construction determines conditional probabilities inside finite regions. A transfer construction
distinguishes time and yields a Hilbert space. A Wilson loop tests what happens when two
side lengths grow together. Here the identification of the first two laws lets us answer all
three questions with the same expectation.
For example, consider two loops of perimeter sixteen. A 7 × 1 rectangle and a 4 × 4
square have the respective bounds e−35 and e−80 . The proof counts seven and sixteen cells
even though there are only sixteen letters in each word. The distinction comes from where
the word crosses each of a family of cuts, illustrated in Section 17.
Two estimates drive the proof. A comparison of independent fields controls how much
an exterior can influence an observable. It also gives ordinary covariance decay. A second
estimate removes the six plaquettes through one link and controls the phase of a complex
trace. It counts area even for thin loops.
All lengths use lattice spacing one. The coupling multiplies Re tr(U p )/k with a positive
sign in the exponent. The result concerns pure gauge fields at small positive β. Weak
coupling, the continuum limit and the Clay Yang–Mills existence and mass gap problem
remain open [15].

1


Lluis Eriksson

Main theorem and context

2 Main theorem and context
Let G = SU(k ), Λ = Z3 × Z, and X = G Λ×{1,2,3,4} . An entry wi ( x ) gives transport along
the positive link from x to x + ei . For a coordinate rectangle R = R( x; i, j; a, b), start at x
and take a, b, a, b steps in directions i, j, −i, − j, respectively. Write WR = k−1 tr U∂R for the
trace of the ordered product, using inverse matrices on reversed links. Throughout,
k ∈ N,

k ≥ 2,

0 < β ≤ β ∗ = 14 log(393/392),

q=

6β
,
log 2

σ ( β) = − log q.

Theorem 1 Wilson state and area law. [R10] There is a Borel probability µ on X , unique
among probabilities satisfying the Wilson Dobrushin–Lanford–Ruelle (DLR) equations of
Section 3. The stationary spatially periodic sequence of Section 8 converges weakly to µ.
This law is invariant under translations, permutations of all four axes and their independent
reflections. Simultaneously for all x ∈ Λ, i ̸= j and a, b ∈ N = {0, 1, . . .},

|µ[WR ]| ≤ q ab = exp(−σ( β) ab),

σ( β) ≥ 5.

(1)

For a = b = 1, Re µ[WR ] > 0. The same law and periodic limit admit the physical
reconstruction of Sections 12–15, including the joint energy gap log 2 as a lower bound and
cluster decomposition.
The proof concludes in Section 20. Theorems 10–13 give the additional exhaustion and
correlation statements. The absolute value in (1) is taken after integration. Here σ denotes a
lower bound on the decay rate furnished by an upper envelope. Existence or equality of an
asymptotic string tension would require further arguments.
Scope of the spectral assertion A gap in lattice time units concerns the joint approximate

spectrum defined in Section 15. It yields a uniform time estimate on the vacuum complement. In a purely spatial direction the evolution is unitary, and clustering there is a
statement about matrix elements. No dispersion relation or convergence of finite volume
Hamiltonians is assumed.
Historical setting Wilson introduced the lattice confinement criterion [1]. Osterwalder

and Seiler treated positivity and strong coupling [2]. Seiler’s monograph develops the
constructive theory [3]. The reflection framework originates with Osterwalder and Schrader
[4], and Lüscher constructed a positive transfer matrix for lattice gauge theories [5]. Fröhlich
and Spencer’s massless phase analysis concerns Abelian theories and spin systems [6]. It
illustrates the importance of specifying the group and coupling regime.
The contribution here is a formal proof with explicit constants and one common law.
We make no priority claim for the strong coupling phenomena or optimality claim for the
interval.

2


Lluis Eriksson

The finite specification

3 The finite specification
Sites carry blocks w( x ) = (wi ( x ))4i=1 . The fourth direction is time. The countable
product X is compact metrizable, with its product Borel structure. The norm on continuous
functions is the supremum norm. A support S of a local test is a finite set of sites whose
blocks determine the test. Put
Pij ( x ) = wi ( x )w j ( x + ei )wi ( x + e j )−1 w j ( x )−1 ,

pij ( x ) = k−1 Re tr Pij ( x ).

Since Pji = Pij−1 , the real score does not depend on the order of the two distinct axes. Define
Ux = ∑ pij ( x ),

Dx = { x, x + e1 , . . . , x + e4 },

A z = { x : z ∈ D x }.

i< j

Theorem 2 Local action. [R7] For every field and every site, |Ux | ≤ 6.
Proof. Each diagonal entry of a unitary matrix has modulus at most one. There are six
unordered planes, each contributing at most one in absolute value. The displayed product
also shows that Dx supports Ux .
□
For finite A ⊂ Λ, set H A = ∑ x∈ A Ux . For a finite region B put A( B) = z∈ B Az . This
is a set union. It includes a base just once even when several of its links meet B. Some
summands in H A( B) depend entirely on the exterior. These cancel in the conditional
probabilities. Let w[u] replace the blocks in B by u ∈ ( G4 ) B , keeping all others fixed. Write
du for product probability Haar measure.
S

Theorem 3 Prescribed exterior. [R8] For any continuous real F, the interior expectation
under the prescribed Wilson law is

R
γB F (w) =

F (w[u])e βHA(B) (w[u]) du
,
ZB ( w )

ZB ( w ) =

Z

e βHA(B) (w[u]) du.

(2)

Proof. Tilt product Haar by the Boltzmann factor, normalize and push forward by u 7→ w[u].
Integration against this image is (2). The denominator is at least e−6| β|| A( B)| . Both integrals
are continuous by compactness and joint continuity. For B = ∅ the law is the point mass at
w.
□
Conditional equation Let F Bc be the sigma algebra of exterior blocks, equivalently the

pullback of the Borel sigma algebra by clearing B to identities. A probability ν is DLR if for
all finite B and each continuous real F,
γ B F = Eν [ F | F B c ]

ν-almost surely.

The null set may depend on B, F. This is the specification viewpoint of [7].

3


Lluis Eriksson

A local equation and its converse

4 A local equation and its converse
For b ∈ G4 let bz w multiply the block at z on the left. The identity at z for a probability ν
is
ν[e− βHAz (w) F (bz w)] = ν[e− βHAz (w) F (w)]

(b ∈ G4 , F ∈ C (X , R)).

(3)

The negative sign removes the incident action. A law γB (w, ·) has this property for each
z ∈ B by left Haar invariance, since H A( B) − H Az ignores the block at z.
Theorem 4 Equivalence. [R8] A probability is DLR if and only if it satisfies (3) at every
site.
Proof. Apply the DLR equation to each side at the singleton {z} and integrate to get
(3). Conversely, suppose the identities hold on a finite B. Put H = H A( B) and dη =
e− βH dν/ν[e− βH ]. For each z ∈ B, absorb e− β( H − HAz ) in the test. Thus η is invariant under
left translations of each interior block, first on continuous tests and hence as a measure.
Composing and averaging over product Haar gives
η[ J] =

Z Z

J (w[u]) du dη (w)

for bounded Borel J, using right invariance to replace the translated block. For C ∈ F Bc
take J = 1C e βH F. The inner integral equals 1C (w) ZB (w)γB F (w). Replacing F by γB F gives
the same answer because resampling depends only on the exterior. Undoing the tilt gives
equality of the two ν-integrals on C, as required.
□
Theorem 5 Consistency. [R8] For B ⊆ D finite, sampling D and then B gives γD for every
initial configuration.
Proof. The preceding argument only used the identities on B, which hold under γD (w, ·).
Take C = X . Equality on continuous tests determines probability measures. The kernels
are measurable by continuity on continuous tests and a monotone class argument. They fix
every exterior event pointwise.
□
Theorem 6 Integrable tests. [R8] The conditional equation holds for each Bochner integrable test with values in a real Banach space, in particular for complex tests.
Proof. For each exterior event the restricted measure is preserved by the kernel, by the
proof of Theorem 4 and measure determination. For simple tests, clearing the interior
before resampling gives exterior measurability. Invariance makes kernel averaging an
L1 contraction, so simple approximation gives the identity for Bochner integrable tests.
Null sets have kernel mass zero almost surely by invariance, so changing representatives
preserves the identity. The argument applies also under γD (w, ·) for B ⊆ D.
□

4


Lluis Eriksson

Comparison by exchange of two fields

5 Comparison by exchange of two fields
Write | x |1 = ∑i | xi |, Br = { x : | x |1 ≤ r } and
δ = e24β − 1,

dr ( x ) = ⌊(r − | x |1 )+ /2⌋,

ρ = 25δ.

An interaction Dy has diameter at most two, so its sites have depths differing by at most
one. A site belongs to five such sets.
Theorem 7 Boundary comparison. [R7] Suppose λ, ν satisfy (3) on Br . Let F, G0 be continuous real tests supported on S, T with dr ≥ n on S and dr = 0 on T. Then

|λ[ FG0 ] − ν[ F ]λ[ G0 ]| ≤ 2∥ F ∥∞ ∥ G0 ∥∞ |S| 2−n .

(4)

Proof. We prove the strengthened R8 version with ρn in place of 2−n . Integrate ( F (w) −
F (v)) G0 (w) under λ ⊗ ν. Remove H A in both fields, with A = A([−r, r ]4 ∩ Λ). The
resulting finite measure dη = e− β( HA (w)+ HA (v)) dλ(w)dν(v) allows arbitrary exchanges of
the two blocks at sites of Br . Indeed the extra removed terms ignore any particular such
site once its five bases are removed. Haar averaging as in Theorem 4 gives independent
blocks under the normalized tilted measure.
Restore the two densities with factors
1 + uy = exp(12β + βUy (w) + βUy (v)),

0 ≤ uy ≤ δ.

The product integrates to e12β| A| under η. Expanding gives nonnegative weights indexed by
active sets I ⊆ A. Mark all sites of depth zero and propagate the mark across any active Dy
meeting a marked site. Exchange every unmarked site. These sites lie in Br . Each active
factor sees either a complete exchange or none. Unless a mark reaches S, the integrand
changes sign, so that term integrates to zero.
A connection from S to depth zero needs at least n distinct active interactions along a
shortest path. Starting at a site, each step chooses at most five bases and five next sites.
For any specified n distinct bases, the sum of weights requiring their presence is bounded
pointwise by δn ∏y∈ A (1 + uy ), by expanding the remaining factors. A union bound over
the first n steps costs at most |S|25n . This includes n = 0. Divide by the common mass and
bound the contrast by twice the product of the norms. Finally,
0 < ρ ≤ 25((393/392)6 − 1) ≤ 2/5 < 1/2.
The second inequality follows by clearing integer denominators.

5

□


Lluis Eriksson

Uniqueness and all prescribed exteriors

6 Uniqueness and all prescribed exteriors
The exchange argument uses two independent samples. Its connection estimate is related
to disagreement percolation [8]. Here connectivity refers to an expansion of the Boltzmann
weight. There is no requirement that two group valued links agree with positive probability
under independent sampling.
Theorem 8 Uniqueness from the local equation. [R7] Two probabilities satisfying (3)
everywhere coincide.
Proof. Put RS = maxx∈S | x |1 , with R∅ = 0. Use G0 = 1 on the empty support and
r = RS + 2n in (4). As n → ∞ the means of each local continuous test agree. Such functions
form a unital point separating algebra. Stone–Weierstrass and measure determination give
equality.
□
Theorem 9 Existence and uniqueness. [R8] There exists exactly one DLR probability µ on
X.
Proof. Take increasing cubes with the identity exterior. Compactness of probabilities in the
weak topology gives a convergent subsequence. At fixed z, b, F, both integrands of (3) are
continuous and bounded. The equality holds eventually and hence at the limit. Apply
Theorems 4 and 8. This proof assumes no translation symmetry.
□
Theorem 10 Full weak convergence. [R8] Let Bj ⊂ Λ be finite, with every site belonging
to Bj eventually. For every sequence w j ∈ X ,
γBj (w j , ·) =⇒ µ.
Proof. Every subsequence has a weakly convergent further subsequence. Eventual inclusion
survives both selections, so the preceding proof identifies any such limit with µ. A
subsequence remaining outside an open neighborhood of µ is therefore impossible.
□
Theorem 11 Uniform error. [R8] If BRS +2n ⊆ D and F is a continuous real test on S, then
for every exterior w
|γD F (w) − µ[ F ]| ≤ 2∥ F ∥∞ |S| 2−n .
Proof. The prescribed law satisfies the local equations on D. Repeat Theorem 7’s comparison
at the indicated finite radius.
□
What an exhaustion permits For example, one can add a different isolated site to each

expanding cube, then drop it at the next step. Nestedness, connectivity and convergence of
the exteriors play no role. Merely requiring the union to cover Λ would allow a fixed small
region on infinitely many indices and would invalidate the proof.

6


Lluis Eriksson

Exponential clustering in spacetime

7 Exponential clustering in spacetime
Write (τz w)i ( x ) = wi ( x + z). Translating (3) carries A x to A x+z and the multiplier to
the translated site. Thus the image of µ again solves (3), so Theorem 8 implies translation
invariance. Define the bilinear covariance by
C ( F, G0 ; z) = µ[ F ( G0 ◦ τz )] − µ[ F ]µ[ G0 ].
Use b( F ) = ∥Re F ∥∞ + ∥Im F ∥∞ for complex tests. We may conjugate either test explicitly.
Define
2
ξ = m −1 ,
0<ξ≤
.
m = − 12 log ρ,
log(5/2)
Theorem 12 Coupling dependent rate. [R8] For continuous complex tests supported on
S, T and every z ∈ Λ,

|C ( F, G0 ; z)| ≤ 2b( F )b( G0 )|S| em( RT + RS +1) e−|z|1 /ξ .

(5)

Proof. First take real tests. Set d = |z|1 , r = (d − R T )+ and n = ⌊(d − R T − RS )+ /2⌋. Every
site in T + z has depth zero, while S has depth at least n. Use λ = ν = µ in the strengthened
comparison, with the second test translated. By invariance it has its original mean. Since
d ≤ 2n + R T + RS + 1, the factor ρn = e−2mn gives the claimed exponential. Expand real and
imaginary parts and add the four bounds. This includes negative times and overlapping
supports.
□
Theorem 13 Separate observable constants. [R7] For the periodic limit identified below,
put m0 = (log 2)/2 and cS ( F ) = 2b( F )(|S| + 1)em0 ( RS +1) . Then

|C ( F, G0 ; z)| ≤ cS ( F )cT ( G0 )e−m0 |z|1 .
Proof. Use (4) with the same n and the looser d ≤ 2n + R T + RS + 2. Enlarge 2|S| to
4(|S| + 1)(| T | + 1) and sum over the real components.
□
Uniform approximation The footprint of a finite oriented word is the set of positive link

bases stored in its letters, so both results apply to complex Wilson words. An arbitrary
continuous test is a uniform limit of local ones. The covariance changes by at most twice
the approximation error in one slot times the norm of the other, uniformly in z. This gives
qualitative mixing for continuous tests. The local prefactors need not stay bounded under
approximation.

7


Lluis Eriksson

Stationary spatial tori

8 Stationary spatial tori
We describe the second sequence, which will supply reflection positivity. Work on
(Z/NZ)3 , N ≥ 2. A spatial slice X has one variable per positive spatial edge e. Write s( X )
for the sum of the three spatial face scores per site over the torus. For a vertex field a, set
−1
( a · Y )e = asrc(e) Ye adst
. With p( g) = k−1 Re tr g put
(e)
K ( X, Y ) = exp

β
2 ( s ( X ) + s (Y )) + β

∑ p(Xe Ye−1 )

!
.

e

1
The layer from X to Y with time links a has kernel K ( X, a · Y ). Indeed Xe ( a · Y )−
e travels
around the mixed square. Spatial traces are invariant under vertex gauges.

Normalization On slice L2 with product probability Haar, K is compact and symmetric. Its

entries are strictly positive. Its operator is positive since the mixed exponent is a sum of
products of matching real matrix coordinates with coefficient β/k. The exponential series
gives a sum of positive Gram kernels, multiplied on each side by the same positive slice
factor. Thus its norm λ > 0 is an eigenvalue. Taking absolute values in the maximizing
Rayleigh quotient gives a nonnegative maximizer, and the eigenvalue equation makes it
continuous and strictly positive. Any real eigenvector at λ changing sign would strictly
improve under absolute value, so the eigenline is simple. Its unit positive vector ψ is gauge
and translation invariant by symmetry.
Write Q = K/λ. For any time window [l, r ] ⊂ Z take the density
r −1

ψ ( X l ) ∏ Q ( X h , a h · X h + 1 ) ψ ( Xr )

(6)

h=l

with respect to all slice and frame Haar factors. Integrating out either end shortens the
R
window by Qψ = ψ, symmetry and Haar invariance. For a single slice the mass is ψ2 = 1.
Consistency determines a stationary two-sided process. Equivalently, take a weak limit of
padded windows and use the exact finite marginals. Read spatial indices modulo N to get
the law νN on X .
The cut Conditioning on a middle slice splits the two tails. Reversing the past inverts each

intervening frame since K ( X, a · Y ) = K (Y, a−1 · X ). In particular the two half weights for
spatial faces at the cut sum to the full spatial score. There is no periodic identification in
time.

8


Lluis Eriksson

Identifying the two limits

9 Identifying the two limits
A periodic field reveals each link at infinitely many sites. Thus conditioning on the
whole exterior in the covering lattice would already determine the interior. To compare νN
with µ we first work with changes of variables on the torus.
Theorem 14 Local equation at a periodic limit. [R7] Any subsequential periodic limit with
the stationary window properties above satisfies (3).
Proof. At z = 0, translate the three outgoing spatial variables and the outgoing time variable
by b. In a finite window containing both adjacent layers strictly inside its endpoints, the two
Perron factors stay fixed. Only plaquettes with bases in A0 can change. For sufficiently large
N their distinct spatial bases remain distinct modulo N. By (6) the change of log density
equals the change of βH A0 . Multiplication by the negative exponential in (3) therefore gives
Haar invariance for the change. On the cover this translates every periodic image of the
block. On any fixed finite support it agrees with the single block translation once N is large
enough. Pass to the weak limit for continuous local tests, then use uniform approximation
for all continuous tests. Translation invariance supplies every z.
□
Theorem 15 Actual torus side. [R7] For a continuous real test on S,
N > 2( RS + 2n + 2)

=⇒

|νN [ F ] − µ[ F ]| ≤ 2∥ F ∥∞ |S| 2−n .

Proof. Put r = RS + 2n. Keep the field on the coordinate cube [−(r + 2), r + 2]4 and fill the
rest by identities. The strict inequality makes the spatial embedding injective there. For
z ∈ Br the entire union of the Dy with y ∈ Az lies in the cube. The torus change now acts
on the retained field at z alone. Apply Theorem 7 with G0 = 1 to this truncated law and µ.
The truncation leaves F unchanged.
□
Theorem 16 Full periodic sequence. [R7] The sequence νj+2 converges weakly to the
unique solution of (3). Its continuous real expectations converge, and its limit has a single
choice of nonnegative clustering costs for all local real tests, with exponent m0 > 0.
Proof. By compactness, Theorems 14 and 8 identify every subsequential limit. Alternatively,
Theorem 15 and uniform approximation give convergence directly. Choose one support per
local test in Theorem 13 and cost zero for nonlocal tests. The stationary reflection estimates
proved below pass to this full limit since the integrands are continuous. For the additional
variance field in the formal limit witness, the comparison in Section 16 applied to the
squared centered spatial trace bounds its variance below by e−196β times the Haar variance.
Indeed the Haar mean minimizes the Haar squared error over constants. The Haar mean is
zero since a nontrivial central scalar preserves Haar measure and multiplies the complex
trace by that scalar. This realizes the identity index in the formal limit witness.
□

9


Lluis Eriksson

Hypercubic symmetry on directed links

10 Hypercubic symmetry on directed links
Let b( x ) = d + Mx, M = PD, where d ∈ Λ, P permutes all four axes and D is diagonal
with entries ϵi ∈ {−1, 1}. The pullback reads the transport along the image edge. For
y = b ( x ),
(
w Pi (y),
ϵi = 1,
( b ∗ w )i ( x ) =
(7)
w Pi (y − e Pi )−1 , ϵi = −1.
In particular a reflected time link at t reads the inverse at −t − 1. Omitting the shift would
disconnect consecutive letters.
Theorem 17 Full lattice symmetry. [R9] For every such b, the map b∗ preserves the DLR
probability on the full Borel sigma algebra.
Proof. We already have translations. For a permutation alone, write 2Ux = ∑i ∑ j̸=i pij ( x ).
Permutations reindex the ordered pairs, the five bases of A x and the four components of bx
in (3). Thus the permuted image solves the same equations, and uniqueness applies.
For time reversal, split a field into two halves w− , w+ . The positive half reads spatial
slices at t ≥ 0 and the intervening outgoing time links. The negative half reads spatial slices
at −t and inverse time links at −t − 1, t ≥ 0. They share the slice at zero. By the reversal
identity for (6),
µ[ f (w− ) g(w+ )] = µ[ g(w− ) f (w+ )]
for continuous real half tests. Indeed it holds at finite N first for finite windows, then by
uniform approximation, and finally by weak convergence. The two halves recover the entire
field. Finite sums of products as above form a separating unital algebra, so the equality
determines the reflected Borel law. Conjugate time reversal by axis permutations to reflect
any single axis. Composition gives all signs and translations in (7).
□
Theorem 18 Word means. [R9] For a list l of oriented letters, write Wl for its complex
normalized trace. Then µ[Wbl ] = µ[Wl ].
Proof. A letter stores a positive base, an axis and a sign. When ϵi = −1, replace its base by
y − e Pi and toggle its sign. Otherwise use y and keep the sign. Use axis Pi in both cases. By
(7) the new letter evaluates to the old one on b∗ w, even for a negative input letter. Multiply
in list order and use Theorem 17. Closure of the word is unnecessary.
□
The group of linear parts has 4! 24 = 384 elements. This discrete symmetry includes
changes of time axis and asserts no continuous rotation invariance.
Why the reflection argument is separate Under a permutation the four links at a site remain a

single block. Reflect just the first axis and the image of the first outgoing link is now stored
a site away from the images of the other three. Consequently block resampling does not
simply commute with that reflection. Reversibility at the time cut avoids this issue.

10


Lluis Eriksson

The reflected form and the factor one half

11 The reflected form and the factor one half
For real continuous half tests define
Bn ( f , g) = µ[ f (w− ) g((τne4 w)+ )],

f¯ = µ[ f (w+ )],

Cn ( f ) = Bn ( f , f ) − f¯2 .

We derive the transfer estimate entering the physical theorem. Its constant comes from a
second exchange argument on spatial links of successive slices. The bound (5) alone has a
different rate.
The finite transfer On a spatial torus let Pg average the vertex gauge action. This orthogonal
projection commutes with Q. Integrating a frame in the empty layer gives QPg . On invariant
functions the transfer is Q with unit vacuum ψ. For a continuous invariant slice test h, set
u = hψ and v = u − ⟨ψ, u⟩ψ. Then

0 ≤ ⟨v, Qn v⟩ ≤ 2∥ h∥2∞ | EN | [196(e4β − 1)]n ,

(8)

where EN is the edge set of a slice.
Indeed write the covariance using two paths with kernel Q, with test (h( X0 ) −
h(Y0 ))h( Xn ). Each layer has one score in [−1, 1] per spatial edge and one per spatial
face, the latter averaging the face at its two ends. A doubled score s + s′ yields activity
′
e β(2+s+s ) − 1 ∈ [0, e4β − 1]. Retain both endpoint factors ψ in each path. Mark all links at
time zero and propagate through active supports. If none at time n is reached, exchanging
marked links negates the test while swapping the entire initial slices and leaving the final
slices fixed. The endpoint density and product Haar are unchanged.
Each step changes time by at most one. A fixed edge can occur in at most 4 · 3 spatial
face labels, by specifying one of four positions and the other axis, which fixes the base. This
deliberately loose count remains valid on small tori. Counting possible next edges gives
load at most 1 + 4(4 · 3) = 49. Two adjacent layers and two slices per support multiply this
by four. Counting from the last slice as in Section 5 proves (8).
Removal of the volume factor Since 196(e4β − 1) ≤ 196/392 = 1/2, the spectral measure

of v gives no mass to (1/2, 1]. Any mass on [1/2 + ϵ, 1] would contradict (8) as n grows.
The vectors hψ are total in the invariant subspace by positivity of ψ, continuity and gauge
averaging. Thus on its vacuum complement Q has norm at most 1/2, uniformly in N.

11


Lluis Eriksson

Physical reconstruction

12 Physical reconstruction
For a half test on a finite window, let A f ( X ) be its forward amplitude at the cut,
integrating the future layers in (6) with the final ψ and no initial ψ. Thus A1 = ψ,
| A f | ≤ ∥ f ∥∞ ψ. Reversibility and conditioning give B0N ( f , g) = ⟨ A f , A g ⟩ at finite N. For
n ≥ 1 insert n empty layers, giving ⟨ A f , ( QPg )n A g ⟩. The vacuum coefficient is ⟨ψ, A f ⟩.
Section 11 therefore gives, by approximation and passage to the limit,
0 ≤ Cn ( f ) ≤ 2−n C0 ( f )

Bn ( f , f ) ≥ 0,

( n ≥ 0).

(9)

Indeed, write A f = f¯N ψ + u f with u f ⊥ ψ. The centered form at n ≥ 1 is ⟨ Pg u f , Qn Pg u f ⟩ ≤
2−n ∥u f ∥2 . There is no loss of a step for unrestricted tests because the first projection
commutes with Q and fixes ψ.
Physical tests At the cut let a vertex field change X0 to a · X0 and the outgoing temporal field

b0 to ab0 , fixing the remaining layers. Write P for the real continuous half tests invariant
under every such change. Every test delayed by one step lies in P .
Theorem 19 Physical completion of the unique limit. [R7] The full periodic limit, unique
under (3), has a physical Osterwalder–Schrader (OS) reconstruction. The complex space is
the completion of the B0 quotient on P , and also of the B1 quotient on all half tests. With
unit vacuum Ω, its one step transfer T is positive, self-adjoint and injective,
TΩ = Ω,

PΩ v = ⟨Ω, v⟩Ω.

0 < ∥ T − PΩ ∥ ≤ 21 ,

Spatial translations act faithfully by commuting unitaries. The Hamiltonian and its gap are
described in Section 15.
Proof. Start with the real separated completion for B0 on all tests and write j for its dense
map. Stationarity gives B0 ( f , delay g) = B1 ( f , g) = B0 (delay f , g). Since 0 ≤ B1 ≤ B0 as
quadratic forms, Cauchy–Schwarz gives a positive self-adjoint contraction T0 implementing
delay. It fixes j1. Equation (9) gives the norm bound on its orthogonal complement. Spatial
translations preserve the form and commute with delay. Put K = jP . Delay maps into K,
so T0 kills K ⊥ . It remains to show that T0 is injective on K.

past

−2

−1

site cut

link cut

0

1

2

future

The site cut shares slice zero. The link cut leaves one intervening layer.

12


Lluis Eriksson

Strict positivity at the cut

13 Strict positivity at the cut
Proof of Theorem 19, continued. Injectivity at each finite volume by itself would be insufficient.
We give the uniform estimate that proves it after completion. For u a fixed monomial in real
and imaginary spatial matrix entries at the cut and g a continuous test of the tail (including
the first outgoing time links), for each ϵ > 0 there is a finite Cϵ,u such that

| B0 ( f , ug)|2 ≤ (ϵB0 ( f , f ) + Cϵ,u B1 ( f , f ))∥ g∥2∞

( f ∈ P ).

(10)

One coordinate At finite side write q( h) = ⟨ h, Qh⟩ on the real slice space. For a single

coordinate c, the kernel Q( X, Y )e−sc(X )c(Y ) is positive semidefinite for 0 < s ≤ β/k. One
matching coordinate in the Gram exponent has had its coefficient reduced by s. For s ≤ 1
the exponential differs from 1 − sc( X )c(Y ) by at most s2 , since |c| ≤ 1. The integral error
against h( X )h(Y ) Q( X, Y ) is bounded by s2 q(|h|) ≤ s2 ∥h∥22 . Hence
q(ch) ≤ s∥ h∥22 + s−1 q(h).
Choose s ≤ ϵ/2 for the last coordinate and tolerance sϵ/2 for the preceding product.
Iteration yields q(uh) ≤ ϵ∥ h∥22 + Cϵ,u q(h) independently of side and time window.
A tail test For a physical f , changing the first frame shows A f is invariant, so q( A f ) =

B1N ( f , f ). For ug, substitute Y ′ = a · Y in the first layer. This writes Aug = u Qd with d(Y ′ )
the frame average of the remaining integral at a−1 · Y ′ , including g. The absolute value
of this integral is at most ∥ g∥∞ ψ(Y ′ ), by the Perron equation and gauge invariance. Thus
∥d∥2 ≤ ∥ g∥∞ . By Q2 ≤ Q,
|⟨ A f , uQd⟩|2 ≤ q(uA f )∥ g∥2∞ .
Approximate in time by freezing later layers, preserving boundary invariance. Take the
spatial limit to obtain (10).
Extend the inequality by density in its first slot to v ∈ K. If ⟨v, T0 v⟩ = 0, send ϵ to
zero. Then v is orthogonal to every j(ug). These products span a separating unital algebra,
uniformly dense in the half tests. Hence v = 0.
Order of limits The constant can deteriorate with the monomial degree and with ϵ. This

causes no uniformity problem. Fix both before taking either volume limit, then approximate
v at that fixed tolerance. Only after the one step term vanishes do we let ϵ decrease. Density
is used last.

13


Lluis Eriksson

Two quotients and one evolution

14 Two quotients and one evolution
Conclusion of the proof of Theorem 19. We now have ker T0 = K ⊥ and ran T0 = K. Complexify
K to H and let T extend its restricted transfer. Write Ω = j1 and let V ( a) implement the
spatial shift by a ∈ Z3 . For physical f and arbitrary g, respectively, put
Jf = jf,

Jl g = T 1/2 PK jg.

The two Gram forms are exactly B0 and B1 . Extend these maps to finite complex combinations, with the inner product conjugate linear in the first slot. Quotient by zero norm and
complete. Both isometries are onto since T 1/2 has dense range. Both send the constant one
to Ω.
Every continuous nonnegative local test positive somewhere has positive mean. In (2)
take its support for the region and use full support of Haar and the strictly positive density
for each exterior. The real trace p of a spatial unit square at zero is nonconstant (vary a
single link between I and a nontrivial scalar center element). Thus J p − p̄Ω ̸= 0. Strict
positivity gives ∥ T − PΩ ∥ > 0. A nonzero translation acting identically would fix that
centered vector under all multiples, contradicting Theorem 12 at time zero. This also proves
faithfulness.
□
The discarded sector For a single open spatial link Xe at the cut take f = p0 ( Xe ) − p0 (bXe ),

p0 = k−1 Re tr, with nontrivial central b. Its B0 norm is positive by local support, while
gauge averaging at the source gives zero by Haar invariance. Indeed its amplitude is f ψ,
so B1 ( f , f ) = 0 and T0 j f = 0. No self-adjoint Hamiltonian can exponentiate to T0 on this
whole space. Even a nonzero delayed test can have zero reflected norm.
Changing the cut For a frame b( x ) = d + Mx define
b
Ba,n
( f , g) = µ[ f ((b∗ w)− ) g((b∗ τM(a,n) w)+ )].
b ( f , g ).
Theorem 20 Site reflection. [R9] For f , g ∈ P , ⟨ J f , V ( a) T n Jg⟩ = Ba,n

Proof. Equation (7) gives b∗ τMz = τz b∗ . Apply Theorem 17 and the shift and delay identities
for j.
□
b
Theorem 21 Link reflection. [R9] For all half tests, ⟨ Jl f , V ( a) T n Jl g⟩ = Ba,n
+1 ( f , g ).

Proof. Combine the two commuting half powers into a further T. The projection drops out
since T0 kills K ⊥ . Use the same change of frame.
□

14


Lluis Eriksson

Joint energy and a physical excitation

15 Joint energy and a physical excitation
Write T (t) = T t for t ≥ 0, with T (0) = I, and E( a, t) = V ( a) T (t). The field times are still
integers. Fractional time is an operator on the reconstructed space.
Theorem 22 Euclidean reconstruction. [R9] The unique DLR law and its full periodic limit
admit the preceding frame identities and the following spectral and clustering conclusions.
The self-adjoint H = − log T is nonnegative and unbounded on a dense proper domain. It
kills Ω, and for domain vectors v ⊥ Ω,

∥ E( a, t)v∥ ≤ e−(log 2)t ∥v∥.

Re⟨v, Hv⟩ ≥ (log 2)∥v∥2 ,

The second bound extends to all v ⊥ Ω. In particular the fixed space of T is exactly CΩ.
For the joint approximate spectrum the vacuum point occurs, and

(χ, E ) ∈ JointSpec(V, H ) =⇒ (χ, E ) = (1, 0) or E ≥ log 2.
Here χ is a circle character of Z3 . A single sequence of unit domain vectors must approximate the energy and every translation eigenvalue. The system has the clustering properties
in Theorems 23–25 below. The mixed unit square W in the first spatial and time axes
satisfies µ[|W − c|2 ] > 0 for every c ∈ C.
Proof. By injectivity there is no spectral mass at zero for T. Spectral calculus gives H,
the strongly continuous Euclidean semigroup and the unitary group e−itH . Equivalently,
the latter has derivative −ie−itH Hv on the domain, characterized by differentiability at
zero. All commute with spatial translations, which preserve the domain. The complement
spectrum of T lies in [0, 1/2], giving both bounds. For a joint approximating sequence u j
with E < log 2, project ( H − E )u j → 0 off the vacuum. The gap forces ( I − PΩ )u j → 0,
whence E = 0 and χ( a) = 1 for every a. The constant vacuum sequence realizes this point.
For the spatial square p let v = J p − p̄Ω. Theorem 19 and (9) give the nonzero excitation
0 < ⟨v, T n v⟩ = Cn ( p) ≤ 2−n C0 ( p)

( n ≥ 0).

For n > 0 strictness follows from injectivity of T n/2 . The same values hold in each frame.
This changes the interpretation of the cut and displacement together. It does not conjugate
a spatial unitary into a time contraction. The mixed square assertion follows from local
support by varying a single link. We establish unboundedness next and prove the cluster
assertions separately.

15


Lluis Eriksson

High energies and joint clustering

16 High energies and joint clustering
Unboundedness in Theorem 22. Choose nonnegative continuous class functions h j on G, of
Haar L2 norm one, with disjoint supports. Such functions come from disjoint intervals
of the real trace, whose range contains a nondegenerate interval by varying two diagonal
R
phases oppositely. Haar has full support. Then a j = h j dg → 0 by Bessel’s inequality. Put
f j = h j ( P12 (0)) on the cut. For D = e196β ,

∥ J f j ∥ 2 ≥ D −1 ,

⟨ J f j , T J f j ⟩ ≤ Da j f¯j .

Indeed, changing one distinguished link changes at most six face scores, each by at most
two. Conditional on the remaining links, the density relative to Haar is bounded between
e−12β and e12β , by the singleton formula and Fubini. Haar on the link induces Haar on its
square. Apply the lower bound to h2j , and the upper to h j with the other factor one slice
away. This gives even the displayed looser constants used in the periodic proof. Since
f¯j ≤ ∥ J f j ∥, the transfer Rayleigh quotients approach zero. A finite upper bound H ≤ CI
would give T ≥ e−C I. Self-adjointness now implies a proper domain.
Theorem 23 Local matrix elements. [R9] For physical f , g put F (w) = f (w− ), G0 (w) =
g(w+ ). If these have supports S, T ′ , then ⟨ J f , E( a, n) Jg⟩ − ⟨ J f , Ω⟩⟨Ω, Jg⟩ satisfies (5) with
z = ( a, n) and supports S, T ′ .
Proof. Theorem 20 in the original frame identifies this difference with C ( F, G0 ; z). For p both
supports can be {0, e1 , e2 }, giving the bound 6e3m e−m(|a|1 +n) for the centered excitation. □
Theorem 24 Cluster decomposition. [R9] For every x, y ∈ H, as | a|1 + t → ∞, t ≥ 0,

⟨ x, E( a, t)y⟩ −→ ⟨ x, Ω⟩⟨Ω, y⟩.
Proof. Continuous mixing gives the integer time assertion on generators. Contractivity and
density give all vectors. Write t = n + s, 0 ≤ s < 1. Integer time convergence is uniform
on the compact orbit { T (s)y : 0 ≤ s ≤ 1} by a finite net and contractivity. The vacuum
coefficient is constant on that orbit.
□
Theorem 25 Spatial eigenvectors. [R9] Every eigenvector of V ( a), a ̸= 0, lies on the
vacuum line.
Proof. A nonzero centered component would have a matrix coefficient of constant positive
modulus along multiples of a, contradicting Theorem 24. This completes the cluster
assertions of Theorem 22.
□

16


Lluis Eriksson

Center twists and projected cells

17 Center twists and projected cells
Fix i ̸= j and ω = e2πi/k . Then ωI is central in G, with determinant one and ω ̸= 1. For
any set D of sites, let θ D multiply outgoing i-links based in D by ωI. Let ND (l ) count such
letters of a word l with orientation signs. A backward letter contributes at the base of its
positive link.
Theorem 26 Signed crossings. [R10] For every field and word, Wl (θ D w) = ω ND (l ) Wl (w).
Proof. A forward traversal gains the scalar ω, a reverse traversal gains its inverse. Move
these scalars through the ordered product and take the normalized trace.
□
For a projected cell c = (u, v) ∈ Z2 , use the sheet
Dc = {y : yi = u, y j ≤ v},

πy = (yi , y j ).

Call a complex test F charged on a finite set S of cells if it is continuous, local, bounded by
one in modulus, an eigenfunction of each θ{z} , and F ◦ θ Dc = ωF for every c ∈ S. We allow
the zero test. A single link eigenvalue can depend on the link but is independent of the
field.
Theorem 27 Rectangle charges. [R10] The word WR is charged on the ab cells
SR = {( xi + s, x j + t) : 0 ≤ s < a, 0 ≤ t < b, s, t ∈ Z}.
Proof. Unitarity gives the norm bound. Single link eigenvalues follow from Theorem 26.
For a cell in SR the bottom contains exactly one crossing at xi + s, and the top is above the
cut. The other sides have axis j. Thus the signed count is one.
□
A single sheet in projection

j

c

The marked cell has lower corner ( xi + 2, x j + 1).
Both red links are twisted. Only the lower link belongs to the loop. The sheet extends downwards
and through both omitted coordinates.

x

i

17


Lluis Eriksson

Detecting a charged link

18 Detecting a charged link
The sheets test transformation of observables. We never assume that the Gibbs law is
invariant under a sheet twist. The change of measure used below takes place at just one
link.
Theorem 28 Detection. [R10] If S ̸= ∅ and a test charged on S is nonzero somewhere,
there exist z and α ̸= 1 such that F (θ{z} w) = αF (w) for every w.
Proof. If all single link eigenvalues were one, every finite product of their twists would
preserve F. On a finite support of F, any sheet twist has exactly such a finite realization,
by intersecting its bases with the support. A sheet for c ∈ S therefore gives F = ωF, a
contradiction.
□
Theorem 29 Cost of an insertion. [R10] Let L = k−1 tr Pid (y), d ̸= i. If F is charged on S,
each of FL, FL is charged on S \ {πy}.
Proof. The plaquette crossing count is 1 Dc (y) − 1 Dc (y + ed ). It vanishes identically for d ̸= j.
For d = j it can be nonzero only if yi = u and y j = v, even if the plaquette lies in another
parallel plane. Thus every other sheet eigenvalue is retained. Single link eigenvalues
multiply, conjugating the second when appropriate, and the remaining conditions are
preserved by products.
□
The incident action For the link (z, i ), put

Kz = ∑ ( pid (z) + pid (z − ed )),

Xz = − βKz .

d ̸ =i

There are six terms and |Kz | ≤ 6. These are exactly the terms of H Az involving this link. If
the stored plane order is reversed use pdi = pid . Consequently H Az − Kz is fixed by θ{z} .
Theorem 30 Vanishing tilted mean. [R10] For any continuous complex F with the eigenvalue α ̸= 1 at z as in Theorem 28,
µ[e Xz F ] = 0.
(11)
Proof. Choose the block multiplier in (3) equal to ωI in direction i and the identity elsewhere.
Use e β( HAz −Kz ) F as the test, separating its real and imaginary parts. The weight simplifies to
e− βKz on both sides. The equality is αµ[e Xz F ] = µ[e Xz F ]. Cancel the nonzero scalar α − 1. □
This cancellation divides no upper bound by |1 − ω |. It is the reason this step has no
loss as k grows.

18


Lluis Eriksson

The moment induction

19 The moment induction
One might try to expand the entire interaction and enumerate surfaces. A smaller
induction suffices. We keep every power of the local tilt, allowing the link to change when
passing to the constant term. Write r = log 2, so q = 6β/r. The elementary estimates
log(393/392) ≤ 1/392,

(1/3)2j+1
> 2(1/3 + 1/81) = 56/81
2j + 1
j ≥0

log 2 = 2 ∑

give 0 < q ≤ (3/784)(81/56) < 1/180. In particular | Xz | ≤ r.
Theorem 31 Uniform tilted moments. [R10] For every n ≤ |S|, every F charged on S, every
base z and every integer h ≥ 0,
|µ[ Xzh F ]| ≤ r h qn .
(12)
Proof. Induct on n with all other arguments free. At zero, use | F | ≤ 1 and | Xz | ≤ r. Assume
the estimate at n, and suppose |S| ≥ n + 1.
Positive powers first In Xzh+1 F expand one copy of Xz into the six incident scores. Each

score is ( L + L)/2 for the corresponding normalized word. Theorem 29 gives at least n
remaining cells for each product test. Apply the induction hypothesis to power h at the
same link. The half sum costs one, whence

|µ[ Xzh+1 F ]| ≤ 6β r h qn = r h+1 qn+1 .
Then the constant term If F = 0 the result holds. Otherwise use Theorem 28 to find a link y

with nontrivial eigenvalue. Equation (11) at y gives
∞

∞ ℓ
|µ[ Xyℓ F ]|
r
|µ[ F ]| ≤ ∑
≤ q n +1 ∑
= q n +1 .
ℓ
!
ℓ
!
ℓ=1
ℓ=1

Termwise integration follows from the summable uniform majorant r ℓ /ℓ!. Every positive
power at y was already bounded at level n + 1. The choice er − 1 = 1 leaves the prefactor
unchanged. This proves the induction without a circular estimate.
□
Theorem 32 Power bound. [R10] For every coordinate rectangle, |µ[WR ]| ≤ q ab .
Proof. Use Theorem 27 and (12) at n = ab, h = 0. If a side vanishes the walk retraces itself,
so WR = 1 and the bound is exact. Theorem 18 gives the same inequality in every signed
frame.
□

19


Lluis Eriksson

String tension bound and a nonzero example

20 String tension bound and a nonzero example
Theorem 33 Exponent in lattice units. [R10] The exponent σ( β) = − log(6β/ log 2) is at
least five throughout the window, including β = β ∗ .
Proof. The previous estimates give − log q ≥ log 180. In the exponential series for e, the
tail starting with 1/4! is bounded by 5/96 by a geometric comparison. Thus e < 11/4 and
e5 < (11/4)5 < 180.
□
Theorem 34 Strict unit mean. [R10] For every base and pair of distinct axes, Re µ[W1×1 ] >
0.
Proof. At a fixed link, each of the six incident complex plaquette words has single link
exponent 1 or −1. Both phases differ from one, also when k = 2. Apply Theorem 30, take
real parts and sum. Then
µ[e− βKz Kz ] = 0,

µ[Kz ] = µ[(1 − e− βKz )Kz ] > 0.

The integrand on the right is nonnegative for either sign of Kz . It is continuous, local
and positive at the identity field where Kz = 6, so local support gives strict positivity. By
Theorems 17 and 18 all six real means equal the desired one.
□
Theorem 35 Three colors at the endpoint. [R10] For k = 3, β = β ∗ the same unique
hypercubic limit has |µ[WR ]| ≤ e−5ab . The mixed unit square W has strictly positive real
mean and µ[|W − µ[W ]|2 ] > 0.
Proof. Apply Theorems 32–34 and take c = µ[W ] in Theorem 22. The endpoint is positive
since 393 > 392.
□
Proof of Theorem 1 Use Theorems 9 and 16 for the single law, Theorem 17 for its symmetry

and Theorems 19–25 for its physical system. Theorem 32 and q ab = exp(−σ ( β) ab) give (1)
with Theorem 33. Theorem 34 supplies the strict lower statement.
□
Rectangle
Mixed 1 × 1
Spatial 7 × 1
Spatial 4 × 4
Time reflected 2 × 3

Perimeter

Area

4
16
16
10

1
7
16
6

Bound on |µ[WR ]|
1/180
e−35
e−80
180−6

The bounds apply at every base. We obtain neither a matching large loop lower bound nor
strict positivity for general sizes.

20


Lluis Eriksson

Comparison and formal evidence

21 Comparison and formal evidence
Other routes to decay Chatterjee relates confinement to unbroken center symmetry and

gives a correlation criterion under boundary conditions [9]. Our rectangle proof uses the
center directly on charged tests. It needs the local identity but no correlation criterion. In
particular, a sheet labels crossings even though the law need not be sheet invariant. Shen,
Zhu and Zhu obtain strong coupling results from Langevin dynamics [10]. With rank k,
a convention kβ′ Re tr P gives β = k2 β′ in our notation. Numerical intervals require this
conversion. Cao, Nissim and Sheffield use loop equations for U( N ) [11]. The scalar twists
here belong to the finite center of SU(k ).
What was formalized Lean 4 and Mathlib provide the logic and mathematical library [12, 13].

For wider context on formalization in physics see [14]. The four revisions are successive
commits in one history. Each theorem heading carries its source revision. The cumulative endpoint is sun_3d_area_law in the namespace YangMills.OS.SpatialGraph. The
number three counts spatial axes.
Key

Git prefix

Modules

R7
R8
R9
R10

5a697c5
a0fb0b0
7388977
654580a

165
179
189
198

Theorems in this paper
2, 7, 8, 13–16, 19
3–6, 9–12
17, 18, 20–25
1, 26–35

Correspondence The prose specializes general lemmas to the standing assumptions. The

formal Limit records weak convergence, symmetries, reflection bounds and a quantitative
variance witness. EuclideanOS packages results stated separately here. The argument
for Theorem 7 retains R8’s sharper activity. The discussion of high energies uses a direct
conditional comparison in the identified law. The formal proof first compares the periodic
Perron factors. For the Hamiltonian the text uses spectral calculus notation. The formal
witnesses include the semigroup and strong generator identities. The proof of Theorem 1
combines theorems whose additional consequences, including Theorem 10, can be applied
to its DLR witness.
Data and code availability The accompanying archive contains the full hashes and a statement

concordance in STATEMENT_CONCORDANCE.md. Each directory under lean/ contains the
corresponding entry module, all project imports and dependency pins. The verify/
directory includes printed types, definitions, axiom reports and exact finite checks. External
dependencies include Lean 4.29.0-rc6, a release candidate, and the Mathlib revision in the
manifest. The review corollary WilsonReview.commonLaw in verify/Joint.lean applies
the exhaustion, covariance and power bounds to the R10 witness. The kernel checks formal
declarations. The translation to mathematical prose remains subject to review.

21


Lluis Eriksson

References

References
[1] K. G. Wilson. Confinement of quarks. Physical Review D 10 (1974), 2445–2459. 10.1103/
PhysRevD.10.2445.
[2] K. Osterwalder and E. Seiler. Gauge field theories on a lattice. Annals of Physics 110 (1978),
440–471. 10.1016/0003-4916(78)90039-8.
[3] E. Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical Mechanics.
Lecture Notes in Physics 159. Springer, Berlin, 1982. 10.1007/3-540-11559-5.
[4] K. Osterwalder and R. Schrader. Axioms for Euclidean Green’s functions. Communications in
Mathematical Physics 31 (1973), 83–112. Project Euclid.
[5] M. Lüscher. Construction of a selfadjoint, strictly positive transfer matrix for Euclidean lattice gauge theories. Communications in Mathematical Physics 54 (1977), 283–292. 10.1007/
BF01614090.
[6] J. Fröhlich and T. Spencer. Massless phases and symmetry restoration in abelian gauge
theories and spin systems. Communications in Mathematical Physics 83 (1982), 411–454.
10.1007/BF01213610.
[7] H.-O. Georgii. Gibbs Measures and Phase Transitions, second edition. De Gruyter, Berlin, 2011.
10.1515/9783110250329.
[8] J. van den Berg and C. Maes. Disagreement percolation in the study of Markov fields. Annals
of Probability 22 (1994), 749–763. 10.1214/aop/1176988728.
[9] S. Chatterjee. A probabilistic mechanism for quark confinement. Communications in Mathematical
Physics 385 (2021), 1007–1039. 10.1007/s00220-021-04086-y.
[10] H. Shen, R. Zhu and X. Zhu. A stochastic analysis approach to lattice Yang–Mills at
strong coupling. Communications in Mathematical Physics 400 (2023), 805–851. 10.1007/
s00220-022-04609-1.
[11] S. Cao, R. Nissim and S. Sheffield. Expanded regimes of area law for lattice Yang–Mills theories.
Preprint, 2025. arXiv 2505.16585.
[12] L. de Moura and S. Ullrich. The Lean 4 theorem prover and programming language. In
Automated Deduction, CADE 28, Lecture Notes in Computer Science 12699, Springer, 2021,
625–635. 10.1007/978-3-030-79876-5_37.
[13] The mathlib Community. The Lean mathematical library. In Certified Programs and Proofs, CPP
2020, ACM, 2020. 10.1145/3372885.3373824.
[14] J. Tooby-Smith. HepLean: Digitalising high energy physics. Computer Physics Communications
308 (2025), 109457. 10.1016/j.cpc.2024.109457.
[15] Clay Mathematics Institute. Yang–Mills and the mass gap. Millennium Prize Problems. See the
official problem description by A. Jaffe and E. Witten.

22

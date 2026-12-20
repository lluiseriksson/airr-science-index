# The Converse of Bourgain's Sign-Sequence Theorem for Compact Abelian Groups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4ZYPFCET0B93P83H/](https://airr.science/papers/ARR-2026-4ZYPFCET0B93P83H/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4ZYPFCET0B93P83H/ARR-2026-4ZYPFCET0B93P83H-v1.pdf](https://airr.science/papers/ARR-2026-4ZYPFCET0B93P83H/ARR-2026-4ZYPFCET0B93P83H-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4ZYPFCET0B93P83H` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P028, Sidon sets, Harmonic Analysis, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.20/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264zypfcet0b93p83h.v1](https://n2t.net/ark:/77985/a1arr20264zypfcet0b93p83h.v1)

## How to Cite

> Lluis Eriksson (2026). The Converse of Bourgain's Sign-Sequence Theorem for Compact Abelian Groups. AIRR.SCIENCE, ARR-2026-4ZYPFCET0B93P83H (v1). https://airr.science/papers/ARR-2026-4ZYPFCET0B93P83H/

```bibtex
@article{arr_2026_4zypfcet0b93p83h,
  author  = {Lluis Eriksson},
  title   = {{The Converse of Bourgain's Sign-Sequence Theorem for Compact Abelian Groups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4ZYPFCET0B93P83H (v1)},
  url     = {https://airr.science/papers/ARR-2026-4ZYPFCET0B93P83H/},
}
```

## Abstract

Let be a set of characters of a compact abelian group. We prove that if the signs of their imaginary parts are equivalent to the unit vector basis of ^1, then is Sidon. The argument allows torsion and gives a Sidon constant at most C K^12((2K))^9/2 when the lower sign estimate has constant K. Its main estimate compares the number of open half-circle patterns on a closed subgroup of ^n with its metric entropy at a fixed positive scale, up to an arbitrarily small exponential loss. A zonotope count uses a low determinant sublattice of the integer relations. The same sublattice occurs with the opposite determinant power in a Gaussian mass estimate. The dimension-free scale follows from the slicing theorem of Klartag and Lehec.

## Full Text

AIRR.SCIENCE · ARR-2026-4ZYPFCET0B93P83H v1 [Mathematics] 16 Dec 2026

The converse of Bourgain’s sign-sequence theorem
Orthants, relation lattices and entropy of characters
Lluis Eriksson
16 December 2026
Abstract
Let Λ be a set of characters of a compact abelian group. We prove that if the signs of their
imaginary parts are equivalent to the unit vector basis of ℓ1 , then Λ is Sidon. The argument
allows torsion and gives a Sidon constant at most CK 12 (log(2K))9/2 when the lower sign
estimate has constant K. Its main estimate compares the number of open half-circle patterns
on a closed subgroup of Tn with its metric entropy at a fixed positive scale, up to an arbitrarily
small exponential loss. A zonotope count uses a low determinant sublattice of the integer
relations. The same sublattice occurs with the opposite determinant power in a Gaussian mass
estimate. The dimension-free scale follows from the slicing theorem of Klartag and Lehec.

1

The question and the entropy estimate

Write T = R/Z, e(x) = exp(2πix) and let G be a compact abelian group, written additively.
Characters take values in the complex unit circle. Use sgn 0 = 0.
b and for every finite list of distinct γj ∈ Λ and all real bj ,
Theorem 1.1. Suppose Λ ⊂ G
X

|bj | ≤ K sup
x∈G

j

X

bj sgn Im γj (x) .

(1)

j

Then for all such lists and all complex aj ,
X
j

|aj | ≤ S(K) sup
x∈G

X

aj γj (x) .

(2)

j

For K ≥ 1 one may take S(K) = CK 12 (log(2K))9/2 with C absolute.
Bourgain [1] proved the forward implication under the hypotheses of his paper. The converse
is recorded in Pisier’s review as reported in the problem bank [5], P028. We distinguish that
attribution from a question in the text of the original article. The bank treats the connected
case, in which the dual is torsion-free. We need neither connectedness nor any interpretation of
torsion-freeness in the forward theorem. A hypothesis with essential supremum implies (1) as well.
For a closed subgroup H ⊂ Tn and v ∈ Tn , let Pv (H) count the binary words b for which
H + v meets
(b + (0, 1)n )/2 (mod Zn ).
Give Tn the quotient Euclidean metric dist. Write Mδ (H) for the largest cardinality of a subset
√
of H with pairwise distances at least δ n.
1


Theorem 1.2. There is an absolute B ≥ 1 such that for every s ≥ D ≥ 1 and δ > 0,
h 

Pv (H) ≤ Mδ (H) exp n

2
2 2 2
2 2
1
2 log(1 + 4/D ) + πB D /s + 4πs δ

i

.

(3)

In particular the exponent per coordinate can be made arbitrarily small, uniformly in n, H, v, by
choosing D, then s, then δ.
The scale in this statement matters. Sign patterns may occur arbitrarily close to coordinate
walls. Simply counting cells in a net can lose all information there. Instead we count the projected
cells on the space of relations, and use Gaussian mass to pay for their volume.

1.1

Pisier’s entropy criterion and the P028 bound

For a nonempty finite J ⊂ Λ, m = |J|, write


1/2

1 X
d2,J (x, y) = 
|γ(x) − γ(y)|2 
m γ∈J

,

d∞,J (x, y) = max |γ(x) − γ(y)|.
γ∈J

Pisier’s entropy criterion [8], in the form stated by Bourgain [2, Section 2, Proposition 7], gives
Sidonicity if there is a fixed ρ > 0 such that each J admits a finite E ⊂ G with log |E| > ρm
and d∞,J (x, y) > ρ for distinct x, y ∈ E. Section 4.1 gives log |E| ≥ αm and separation at least
β in d2,J , where α = 1/(16K 2 ) and β = 1/(256BK 3 ). Since d∞,J ≥ d2,J , take ρ = min(α, β)/2.
Thus (5) already implies Theorem 1.1 qualitatively. The same packing verifies the entropy
√
integral criterion. For the unnormalized distance m d2,J in [2, Section 2, Corollary 7], the
√
covering
number N (t) is at least eαm for 0 < t < β m/2, since a ball meets E at most once.
R∞p
√
Hence 0
log N (t) dt ≥ β α m/2. Sections 4.2 and 4.3 give a direct quantitative argument
yielding S(K) ≤ CK 12 (log(2K))9/2 , using Gaussian blocks and a version of Rider’s random Sidon
implication (see [9]).
For connected G, the P028 sheet [5, Section 3] gives n/(2K 2 log(2en)) as a lower bound for
the size of every maximal quasi-independent subset of an n-element list satisfying (1). QuasiQ
independence means that γ ϵγ = 1 with ϵγ ∈ {0, 1, −1} forces all exponents to vanish. Pisier’s
arithmetic characterization [8], in the quantitative form of [4, Theorem 7.2.1], now gives some
such subset of size at least c(K)n in every list, since (1) excludes the trivial character and (2) is
uniform. This supplies the proportion required in the bank’s sign-shattering reduction (K = 1)
and works also for disconnected G.
The step that removes the logarithmic loss is the uniform conversion of patterns to packing
in Theorem 1.2. Once the common determinant cancels, the lastp two terms in (3) satisfy
πB 2 D2 /s2 + 4πs2 δ 2 ≥ 4πBDδ. Using only the earlier
p bound Bn = C log(2n) from [6, Theorem
1.1] in place of B would therefore require δ = OK (1/ log(2n)) to keep that sum small. The slicing
theorem [7, Theorem 1.2] makes B absolute, so the exponential pattern count yields exponential
packing at a fixed scale on every sublist. This scale calculation concerns our proof alone.

2

Counting patterns with integer relations

Define the lattice
L = {m ∈ Zn : m · x = 0 mod 1 for all x ∈ H}.
Lattice determinants are covolumes in the real span, with value one in dimension zero.
2


Lemma 2.1. For every sublattice F ⊂ L of rank r = n − k,
Pv (H) ≤ 2

k

X

k

| det AJ | ≤ 2

|J|=r

n
k

!1/2

det F,

where A has a basis of F as rows and AJ uses columns in J.
Proof. Put Γ = AZn + 2Zr and g = [Zr : Γ]. The image of A modulo two has size 2r /g, so each
nonempty fiber on binary words has size 2k g. For a realized word, with a fixed lift of v, some
u ∈ (0, 1)n satisfies
Ab + Au − 2Av ∈ 2Zr .
Thus Au − 2Av is a point of Γ and determines the fiber. The number of such points is at most
volr (A[0, 1]n )/g.
To prove the count, assume r > 0 (rank zero is immediate). By the zonotope decomposition
theorem [3, Proposition 3.3 and Corollary 3.4], A[0, 1]n is tiled up to boundaries by one translate
P
of AJ [0, 1]r for each nonsingular AJ . In particular its volume is J | det AJ |. The points of Γ in
A(0, 1)n − 2Av lie in the interior since A is surjective. There are finitely many, so a sufficiently
small common translation preserves them inside the translated zonotope. Choose it off the finite
union of boundary constraints so that no tile boundary meets Γ. Each translated tile now contains
one representative of each coset of AJ Zr in Γ, since its half-open version is a fundamental domain.
The index is | det AJ |/g, giving the count on summation.
Multiplication by the fiber size cancels g. Cauchy-Schwarz and the Cauchy-Binet identity
P
2
T
2
J (det AJ ) = det(AA ) = (det F ) give the rest.

3

A Gaussian estimate with the same determinant

For a lattice M put ρs (M ) = x∈M exp(−π|x|2 /s2 ). Call a lattice stable if it has determinant
one and every sublattice has determinant at least one. We follow the Voronoi argument of Regev
and Stephens-Davidowitz [10, Proposition 6.6 and Theorem 6.7]. For the resulting covering radius
bound after slicing, see also [11, Theorem 3.4].
P

Lemma 3.1. In a stable lattice M of dimension m, the cell V of points at least as close to zero
as to any other lattice point satisfies
Z

|x|2 dx ≤ B 2 m,

ρs (M ) ≤ sm exp(πB 2 m/s2 ).

V

Proof. The cell is a centrally symmetric convex body, bounded since one may reduce modulo a
bounded fundamental parallelotope. Its translates tile up to null sets of ties. Its second moment
is the mean squared distance to M over any fundamental domain.
In fixed dimension the stable lattices form a compact set by Mahler’s compactness criterion (see
[10, Proposition 2.5(ii)]). Indeed the shortest vector has length at least one, and the determinant
inequalities are closed in local basis coordinates. In these coordinates the mean is continuous by
integration over the unit cube, since locally only finitely many lattice vectors can be nearest. Fix
a maximizing lattice. Call a sublattice primitive if it is the intersection of the lattice with its real
span. Its basis extends to a lattice basis, so orthogonal projection to the complementary space
gives a quotient lattice with determinant equal to the ratio of determinants.

3


If a proper nonzero primitive sublattice has determinant one, both it and the orthogonal
quotient are stable, as seen by lifting any quotient sublattice together with the kernel. The mean
is at most the sum of their means. Indeed, use first a closest quotient point, lift it, then round the
remainder in the kernel. Integrate over the product of the two fundamental cells, a fundamental
domain by successive reduction. For each quotient coordinate the kernel integration is unchanged
by the resulting fixed shift. Induction applies.
Otherwise the lattice is interior among determinant-one deformations. For each rank only
finitely many primitive sublattices have determinant at most two, since their basis wedges lie in
a discrete exterior power lattice, have norm equal to the determinant and determine the span.
Near the identity all wedge lengths change by factors between 1/2 and 2. Thus for any symmetric
traceless U , both signs of small t are admissible for etU M . Its mean is
Z

min |etU (x − y)|2 dx,

V y∈M

by change of variables, since det etU = 1. For bounded x ∈ V and |t| ≤ 1, comparison with
y = 0 bounds |y| uniformly for every minimizer. The finitely many candidate functions have
uniformly bounded t-derivatives, so their minimum has uniformly bounded difference quotients.
For almost every x the unique minimizer at zero is y = 0, hence it remains soR for |t| sufficiently
small depending on x. Dominated convergence gives the two-sided derivative 2 V xT U x dx, which
vanishes by maximality. Consequently Cov(V ) = σ 2 I, also trivially in dimension one.
By Klartag and Lehec [7, Theorem 1.2], the isotropic constant


LV =

det Cov(V )
volm (V )2

1/(2m)

is bounded by
an absolute B ≥ 1. Here volm (V ) = 1 and the uniform measure has mean zero, so
R
LV = σ and V |x|2 dx = mσ 2 ≤ mB 2 .
Finally, on y + V , Jensen’s inequality for the exponential gives a Gaussian integral at least
exp(−π(|y|2 + B 2 m)/s2 ). Sum and use the full integral sm .
Lemma 3.2. Given s ≥ D ≥ 1, there is a sublattice F ⊂ L of rank n − k such that
ρs (L)
exp(πB 2 nD2 /s2 )
≤
.
(4)
sn
Dk det F
Proof. For L ̸= 0 take the canonical filtration 0 = L0 ⊂ · · · ⊂ Lh = L of [10, Section 2.4,
Proposition 2.5, parts 1 to 3]. Its orthogonal quotients Li /Li−1 are ai Mi with Mi stable of rank
mi and ai = det(Li /Li−1 )1/mi strictly increasing. Take F = Lj for the last aj ≤ D, or F = 0 if
Q
i
none qualifies. Then det F = ai ≤D am
i by successive projection.
The Gaussian sum over any translate in a lattice span is maximal at zero. In fact for a full
lattice M in its span, periodizing the Gaussian gives
ρs (M + x) =

srank M X −πs2 |y|2
e
e(y · x),
det M y∈M ∗

where M ∗ consists of vectors in the span pairing integrally with M . This is Poisson summation
for the Gaussian. All coefficients are nonnegative.
Summing by fibers therefore bounds ρs (L) by the product of the Gaussian sums on the factors.
Replacing ai by min(ai , D) only increases each sum. Apply Lemma 3.1 at scale s/ min(ai , D).
Each missing dimension up to n contributes 1/s ≤ 1/D after normalization. This proves (4),
including L = 0.
4


Proof of Theorem 1.2. Let X, Y be independent with Haar probability on the compact group H.
√
Then Ee(m · (X − Y )) = 1{m∈L} by character orthogonality. Cover H by balls of radius δ n
about a largest separated set. Assign each point to the first covering ball containing it in a fixed
ordering. With probability at least 1/Mδ (H) the assignments agree, by Cauchy-Schwarz. On that
P
event the periodic Gaussian z∈Zn exp(−πs2 |X − Y + z|2 ) is at least exp(−4πs2 δ 2 n). By absolute
convergence and orthogonality the expectation is s−n ρs (L). Thus
exp(−4πs2 δ 2 n)
≤ s−n ρs (L).
Mδ (H)
Use Lemma 2.1 with the very F from Lemma 3.2. The determinant cancels, leaving the factor
(2/D)

k

n
k

!1/2

≤ (1 + 4/D2 )n/2

by retaining one binomial term. This gives (3).

4

From signs to complex coefficients

4.1

Uniform separation on every sublist

Fix a list of length n ≥ 1 and let H be the image of G under its phase map, so e(xj ) = γj (g)
for x ∈ H corresponding to g ∈ G. For each realized ternary sign word choose a witness. For a
common sufficiently small η > 0, shifting every coordinate by η or by −η preserves all nonzero
signs at the witnesses and splits each zero into two opposite signs. Hence each word is the average
of two binary sign words from the shifted sets. Their cardinalities agree by inversion. With
P = Pη1 (H), at most 2P binary words therefore suffice to dominate the supremum in (1) for every
real vector. For independent uniform signs bj the probability of absolute correlation at least n/K
2
with one fixed word is at most 2 exp(−n/(2K 2 )), by the exponential moment bound cosh t ≤ et /2
at t = 1/K. Thus 4P ≥ exp(n/(2K 2 )).
Take K ≥ 1, as is necessary for a nonempty list. Set
D = 8K,

δ = (1024BK 3 )−1 .

s = 64BK 2 ,

The error per coordinate in (3) is at most (1/32 + 2π/64)/K 2 < 1/(4K 2 ). We obtain Mδ (H) ≥
exp(n/(4K 2 ))/4. For n ≥ 8K 2 log 4 this is at least exp(n/(8K 2 )). For the smaller lengths two
√
points suffice for the weaker exponent 1/(16K 2 ), since δ n < 1/4 and n/(16K 2 ) < (log 4)/2 =
log 2. Indeed no character is trivial, and a nonzero circle subgroup has a point of distance at least
1/4 from zero, by taking multiples of any nonzero point. Since |e(x) − e(y)| ≥ 4 distT (x, y), the
following holds on every sublist J of length m ≥ 1, with α = 1/(16K 2 ) and β = 4δ.
∃E ⊂ G finite,

4.2

|E| ≥ max{2, eαm },

d2,J (x, y) ≥ β

(x ̸= y in E).

(5)

A block construction

We first record the Gaussian estimate we use. For centered jointly real Gaussian variables
Y1 , . . . , YN , N ≥ 2, with E(Yi − Yj )2 ≥ h2 for distinct indices,
p

E max Yi ≥ ch log N .
i

5

(6)


2 /2, independent of Y . Interpolate by √uY +
Indeed
compare
to
independent
Z
of
variance
h
i
√
P
1 − uZ in the expectation of λ−1 log i eλxi . Differentiation for 0 < u < 1 and ordinary Gaussian
integration by parts in independent normal coordinates give half the covariance difference paired
P
with the expected Hessian. With pi = eλxi / eλxj this equals


λX
E(pi pj ) E(Yi − Yj )2 − E(Zi − Zj )2 ≥ 0.
4 i,j

Use continuity at the endpoints and let λ → ∞ (error ≤ λ−1 log N ). The standard estimate for
the expected maximum of N ≥ 2 independent standard normals gives (6).
Let wj > 0 be arbitrary weights and gj independent complex Gaussians with independent
standard real and imaginary parts. We claim
E sup Re
x∈G

X

wj gj γj (x) ≥ cK

X

j

wj .

(7)

j

Group the weights by 2−l−1 < wj ≤ 2−l for integers l, omitting empty blocks. We choose some
P
blocks Ji with successive sizes mi growing by at least R ≥ 2, to be fixed below. Set Wi = j∈Ji wj .
The choice can ensure
X

Wi ≥ (5q)−1

X

i

wj ,

q = 1 + ⌈log2 R⌉.

j

Indeed, classify blocks by their cardinality in [2h , 2h+1 ). Within a class retain just the block of
smallest l. The others together have weight at most four times its weight by geometric summation.
Keep a heaviest residue class of h modulo q among the representatives and process it in increasing
h. The size ratio is at least 2q−1 . No monotonicity of the weights across the chosen blocks is
needed.
Fix 0 < ε < 1. At stage i, partition the points from (5) for Ji according to arcs on earlier
coordinates Jh , h < i, of chord diameter at most ε2h−i . At most ⌈2π2i−h /ε⌉ arcs per coordinate
suffice. The logarithm of the number of cells is at most
mi

X

R−l log(8 · 2l /ε).

l≥1

Choose R large enough that this is at most αmi /2 and αR/2 ≥ log 2. Translate a largest cell by
the negative of one of its points. The resulting finite set Ti retains separation on Ji , has at least
exp(αmi /2) points, and |γj (t) − 1| ≤ ε2h−i for all t ∈ Ti , j ∈ Jh .
In particular N = |Ti | ≥ 2 and log N ≥ αmi /2 at every stage. At i = 1 there is no partition,
so (5) gives both assertions directly. For i ≥ 2 the cell bound suffices since mi ≥ R.
Starting at zero, add a point of Ti maximizing the real sum on block Ji at the new location,
breaking ties in a fixed order. Conditional on the past the current block variables are fresh, and
rotation by the past location preserves their law. Increment standard deviations between distinct
√
choices are at least βWi /(2 mi ) by comparability of the weights. By (6) the expected block value
at selection is at least bWi , b > 0 depending only on α, β. Later moves change it in absolute value
P
by at most ε j∈Ji wj |gj |, by telescoping. Choose ε first so that εE|g1 | ≤ b/2, then R as above.
Skipped terms have zero expectation at the final location by independence. This proves (7) with
cK = b/(10q).
√
For explicit dependence, (6) permits b = cβ α = c′ K −4 with an absolute sufficiently small
c′ > 0 (recall that B is absolute). Take ε = b/4. The geometric sum in the cell estimate is bounded
by CR−1 log(8/ε) for R ≥ 2, so R = C ′ K 2 log(2K) suffices for a sufficiently large absolute C ′ .
Thus cK ≥ cK −4 / log(2K).
6


4.3

Removing randomness

Replace gj in (7) by its radial truncation at A, where E(|g1 | − A)+ ≤ cK /2. One may use
p
2
A = C log(2K) for a large absolute C, since P(|g1 | > u) = e−u /2 by polar integration, and the
P
2
integral of this tail from A is at most e−A /2 /A. The loss is at most (cK /2) wj . The expected
supremum for coefficients of independent uniform phases is nondecreasing in each nonnegative
radius, since it is convex and even separately after averaging. Increasing all truncated radii to A
P
and dividing gives an expected lower bound 2b0 wj for uniform phases, with b0 = cK /(4A).
Write aj = wj uj with |uj | = 1, omitting zeros. On the product of unit circles with normalized
Lebesgue measure choose x(z) ∈ G so that, with fj (z) = γj (x(z)),
X

cj = Ez zj fj (z),

wj Re cj ≥ b0

X

wj .

This is possible by maximizing over a finite b0 -net of the compact phase image in maximum
chord distance, with fixed tie order. Fix one lift in G of each net point. The maximizing index
is Borel measurable by finitely many comparisons of continuous scores, so x(z) is measurable.
The coefficients in this maximization are wj zj , which have the required distribution. Each fj has
modulus one.
For 0 < τ ≤ 1/2 take independent unit variables ξl of densities 1 + 2τ Re(ul ξl ) against uniform
measure. Put vl = ωγl (y)ξl , with ω an independent common uniform phase and y ∈ G. Consider
Eω,ξ,z ω

X

aj γj (y)fj (vz)fj (z).

j

Its modulus is bounded by the supremum in (2), by evaluation at x(vz) − x(z) − y. For fixed v
P
the correlation Ez fj (vz)fj (z) has Fourier expansion ν∈Zn |fbj (ν)|2 v ν with coefficient sum one.
P b
Parseval’s identity gives this expansion and ν |fj (ν)|2 = 1, so absolute convergence permits
P
termwise averaging in ω, ξ, y. The ω average selects νl = 1. The ξ averages kill any |νl | > 1 and
give factors of modulus τ on nonzero entries. Except for the positive coordinate vectors, at least
P
three entries must be nonzero. Their total contribution in modulus is at most τ 3 wj .
Average in y with Haar probability on G. For the coordinate vectors only the matching index
P
P
survives since the characters are distinct. Its factor is τ uj , giving a total τ j wj |cj |2 ≥ τ b20 wj
by Cauchy-Schwarz. Taking τ = min(1/2, b0 /2) proves (2) with S(K) = (τ b20 − τ 3 )−1 for this list.
Since b0 ≥ cK −4 (log(2K))−3/2 and b0 ≤ 1, this is at most CK 12 (log(2K))9/2 , as claimed.

7


5

Certificate scope

The argument above is independent of computation. The companion module P028.lean uses only
P
Init in Lean 4.36.0. In the table p denotes a pattern count, mJ the absolute minors, E2 = J m2J ,
and d = D2 is integral. For the transfer row q, u are nonnegative integers. The formal statements
are arithmetic implications. No numerical value of the slicing constant is assumed.
Lean declarations

Statement and required inputs

pairSq, crossSum, minorCS

Cauchy-Schwarz for every finite list of natural numbers, by summing
the two-variable inequality.

fiberCount, patternBound

From the image, index and fiber size identities, the cell and word count
inequalities, and the number of minors, deduce p2 ≤ 4k nk E2 .

Pascal induction for nk 4k dn ≤ (d + 4)n dk .

weightedTerm
transfer
packingCases
costBound
traceBound, traceRank

Under the counting inputs and qE2 dk ≤ u, prove p2 qdn ≤ (d + 4)n u.
This is the squared cancellation after clearing denominators.
The two length regimes imply the uniform exponent, for scaled integer
inputs representing n/K 2 , log 2 and log Mδ .
Pm
R l=1 (a + l)R−l ≤ 2a + 4 after clearing denominators for integers
a ≥ 0, R ≥ 2.
For a rational list in [0, 1] of mean at least 1/4, at least one eighth of
its entries are at least 1/8. These two auxiliary checks are unused in
the proof.

In the transfer row one can take q/u with u > 0 below the square of the left side of (4) divided
by the square of its exponential factor, by (4) and the minor identity. The formalization does
not cover the geometry, determinant identity, Gaussian estimates, published slicing theorem or
harmonic analysis. The Python program checks rational examples of the count and cancellation,
including even-index lattices. It makes no inference from examples to the general result.

8


References
[1] J. Bourgain, l1 Sequences Generated by Sidon Sets, J. London Math. Soc. (2) 29 (1984), no. 2, 283-288.
doi:10.1112/jlms/s2-29.2.283.
[2] J. Bourgain, Subspaces of ℓ∞
N , arithmetical diameter and Sidon sets, in Probability in Banach Spaces
V, Lecture Notes in Math. 1153, Springer, 1985, 96-127. Numbering follows IHES/M/85/11, pp. 13-14.
[3] E. Gover and N. Krikorian, Determinants and the volumes of parallelotopes and zonotopes, Linear
Algebra Appl. 433 (2010), 28-40. doi:10.1016/j.laa.2010.01.031.
[4] C. C. Graham and K. E. Hare, Interpolation and Sidon Sets for Compact Groups, Springer, 2013,
Chapter 7. doi:10.1007/978-1-4614-5392-5.
[5] P. Ivanisvili (curator), Open problems from Jean Bourgain’s papers, P028, Converse of Bourgain’s
sign-sequence theorem for Sidon sets, 6 December 2026, Sections 1-3, repository snapshot cf468b7.
[6] B. Klartag, Logarithmic bounds for isoperimetry and slices of convex sets, Ars Inven. Anal. (2023),
paper 4, arXiv:2303.14938.
[7] B. Klartag and J. Lehec, Affirmative resolution of Bourgain’s slicing problem using Guan’s bound,
Geom. Funct. Anal. 35 (2025), no. 4, 1147-1168. doi:10.1007/s00039-025-00718-w.
[8] G. Pisier, Conditions d’entropie et caractérisations arithmétiques des ensembles de Sidon, in Topics in
Modern Harmonic Analysis, vol. II, Rome, 1983, 911-944.
[9] G. Pisier, On uniformly bounded orthonormal Sidon systems, Math. Res. Lett. 24 (2017), 893-932,
doi:10.4310/MRL.2017.v24.n3.a13.
[10] O. Regev and N. Stephens-Davidowitz, A reverse Minkowski theorem, Ann. of Math. (2) 199 (2024),
1-49, doi:10.4007/annals.2024.199.1.1. Numbering here refers to arXiv:1611.05979v6.
[11] T. Rothvoss, The subspace flatness conjecture, Proceedings of the International Congress of Mathematicians 2026, vol. 6, SIAM, 2026, 388-406. doi:10.1137/25M1795546.

9

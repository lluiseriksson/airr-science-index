# Eventual Stabilization of Boij-Soderberg Decomposition Polytopes for Powers of Equigenerated Ideals: Resolution of Engstrom's Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6V5GBD1ABZ99HV0A/](https://airr.science/papers/ARR-2026-6V5GBD1ABZ99HV0A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6V5GBD1ABZ99HV0A/ARR-2026-6V5GBD1ABZ99HV0A-v1.pdf](https://airr.science/papers/ARR-2026-6V5GBD1ABZ99HV0A/ARR-2026-6V5GBD1ABZ99HV0A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6V5GBD1ABZ99HV0A` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Commutative Algebra, Formal verification
- **Keywords:** commutative algebra, Boij-Soderberg theory, Betti diagrams, powers of ideals, decomposition polytope, Engstrom conjecture, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.65/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266v5gbd1abz99hv0a.v1](https://n2t.net/ark:/77985/a1arr20266v5gbd1abz99hv0a.v1)

## How to Cite

> Lluis Eriksson (2026). Eventual Stabilization of Boij-Soderberg Decomposition Polytopes for Powers of Equigenerated Ideals: Resolution of Engstrom's Conjecture. AIRR.SCIENCE, ARR-2026-6V5GBD1ABZ99HV0A (v1). https://airr.science/papers/ARR-2026-6V5GBD1ABZ99HV0A/

```bibtex
@article{arr_2026_6v5gbd1abz99hv0a,
  author  = {Lluis Eriksson},
  title   = {{Eventual Stabilization of Boij-Soderberg Decomposition Polytopes for Powers of Equigenerated Ideals: Resolution of Engstrom's Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6V5GBD1ABZ99HV0A (v1)},
  url     = {https://airr.science/papers/ARR-2026-6V5GBD1ABZ99HV0A/},
}
```

## Abstract

Let K be any field, S = K[x_1,...,x_n] a standard graded polynomial ring, and I a nonzero homogeneous ideal generated in a single degree r >= 1. For each k >= 1, let P_k be the polytope of all nonnegative Boij-Soderberg pure-diagram decompositions of beta(S/I^k), normalized so that the (0,0) entry of each pure diagram equals 1. Engstrom (arXiv:1312.6981, 2013; proceedings volume 2015) conjectured that when I is an equigenerated monomial ideal, for all sufficiently large k every decomposition uses a fixed finite collection of translated families of pure diagrams and all polytopes P_k share a single combinatorial type with rational vertex trajectories h_v(k) in Q(k)^m. We prove this conjecture affirmatively and unconditionally for every nonzero proper homogeneous ideal I equigenerated in degree r >= 1 over any field K (including non-monomial ideals), using Rees-Koszul-Hilbert support rigidity and polynomiality, a Lagrange divided-difference codimension bound, ordered-field Cramer extraction, and a coordinate-hyperplane face-lattice characterization. We also show every vertex trajectory converges in the standard simplex to a rational limit point as k -> infinity, note a positive diagonal scaling making the pure-diagram matrix constant, and analyze the paths P_5, P_6 (with exact closed forms and three discrepancies against arXiv:1312.6981), and P_7 (exact five-variable elimination explaining seven labeled zero-mask regimes and six abstract combinatorial types over k in {5,...,35} U {50,100,1000,5000}). Verified with exact Fraction/SymPy scripts, 50-digit mpmath cross-check, pytest -W error, and pure-Init Lean 4.36.0 (24 audited declarations, leanchecker --fresh exit 0).

## Full Text

Eventual Stabilization of Boij-Soderberg Decomposition
Polytopes
for Powers of Equigenerated Ideals:
Resolution of Engstrom’s Conjecture
Lluis Eriksson
December 19, 2026

Abstract
Let K be any field, S = K[x1 , . . . , xn ] a standard graded polynomial ring, and I ⊆ S a
nonzero homogeneous ideal generated in a single degree r ≥ 1. For each k ≥ 1, let Pk denote
the polytope of all nonnegative Boij-Soderberg pure-diagram decompositions of the graded
Betti diagram β(S/I k ), normalized so that the (0, 0) entry of each pure diagram equals 1.
Engstrom (arXiv:1312.6981, 2013; proceedings volume 2015) conjectured that when I is an
equigenerated monomial ideal, for all sufficiently large k: (1) every decomposition of β(S/I k )
uses a fixed finite collection of translated families of pure diagrams π1 (k), . . . , πm (k), and
(2) all polytopes Pk share a single combinatorial type, with every vertex moving along a
rational function trajectory hv (k) ∈ Q(k)m . Prior work by Mayes-Tang (arXiv:1509.08544,
2015; published 2019) established stabilization for the greedy chain decomposition and for
prescribed maximal-chain decompositions of β(I k ) (with polynomial weights), leaving open
the full polytope Pk of all nonnegative decompositions of β(S/I k ) and the eventual constancy
of its face lattice.
We prove Engstrom’s conjecture affirmatively and unconditionally for every nonzero
proper homogeneous ideal I ⊆ S equigenerated in degree r ≥ 1 over any field K (including
non-monomial ideals). The proof is an elementary, self-contained combination of: (a) a
Rees-Koszul-Hilbert proof of eventual support rigidity and polynomiality of βi,rk+s (S/I k );
(b) a Lagrange divided-difference proof that every pure diagram with positive weight has
length at least ht(I); (c) an ordered-field Cramer extraction showing that the active basis
set, degeneracy classes, vertex distinctness, and minimal spanning family of pure diagrams
stabilize simultaneously past a finite threshold; and (d) a coordinate-hyperplane face-lattice
characterization showing that the entire face lattice of Pk is constant for all k > k0 . We also
note a positive diagonal scaling that turns the moving pure-diagram matrix into a constant
rational matrix C, and we prove that every vertex trajectory converges in the standard
simplex to a rational point as k → ∞.
As concrete applications, we analyze the edge ideals of the paths P5 , P6 , and P7 via the
Engstrom-Noren Betti formula, using a common exact positive diagonal change of variables
zℓh . For P5 (k ≥ 3) and P6 (k ≥ 4), direct algebraic elimination proves rank, nullity, degeneracy, vertex completeness, and exact thresholds analytically for all powers. For P6 (the
example printed in arXiv:1312.6981), we distinguish the threshold for the abstract triangle
(k ≥ 3, k0 = 2) from the threshold for the eight-diagram active family (k ≥ 4, k0 = 3), compute the limit triangle, and record three typographical discrepancies against the formulas
printed in arXiv:1312.6981. For P7 , an explicit five-variable elimination explains all seven
labeled zero-mask regimes observed over k ∈ {5, . . . , 35} ∪ {50, 100, 1000, 5000} and proves
that they yield six distinct abstract combinatorial types (facet counts 11, 11, 11, 10, 10, 9),
with the transition from k = 30 to k = 31 altering only a redundant labeled coordinate zero
mask (q53 ≥ 0) while preserving the abstract face lattice for all k ≥ 30.
Supporting computational verification consists of: exact rational/symbolic scripts using
Fraction and SymPy (with a syntactic AST check for floating-point hygiene), a 50-digit

1


mpmath numerical cross-check (not a proof of exactness), and a pure-Init Lean 4.36.0 module (24 declarations, axioms within {propext, Classical.choice, Quot.sound}) verifying
eventual sign stabilization of integer polynomials and rational functions, zero-set poset stabilization, the scalar objective-equality step of the perturbation lemma, the positivity forcing
step of the codimension bound, and the all-k polynomial identities for P5 and P6 plus three
arithmetic inequalities at k = 4. The Lean module does not formalize the Rees-KoszulHilbert theorem, full linear-programming convexity over Rm , or the P7 census.

1

Introduction

In Boij-Soderberg theory, initiated by Boij and Soderberg [1, 2] and established in full generality
by Eisenbud and Schreyer [3] (see Fløystad [6] for an overview), the graded Betti diagram
β(M ) of a finitely generated graded module M over S = K[x1 , . . . , xn ] can be expressed as a
nonnegative real linear combination of normalized pure diagrams. Because decompositions are
generally nonunique, the set of all valid weight vectors forms a compact convex polytope, called
the polytope of Betti diagram decompositions by Engstrom [4].
When one replaces a fixed ideal I by its ordinary powers I k , both the number of minimal
generators and the individual Betti numbers typically grow polynomially in k. However, for
a homogeneous ideal I generated in a single degree r ≥ 1, the regularity shifts linearly and
the Betti numbers βi,rk+s (I k ) stabilize to polynomials in k (Kodiyalam [7]). Motivated by the
explicit cellular resolutions of powers of path edge ideals obtained with Noren [5], Engstrom [4]
posed the following stability conjecture (arXiv:1312.6981, December 2013; proceedings volume
2015).
Theorem 1.1 (Main Theorem; Resolution of Engstrom’s Conjecture). Let K be any field,
S = K[x1 , . . . , xn ] the standard graded polynomial ring (deg xℓ = 1), and I ⊆ S a nonzero
homogeneous ideal whose minimal generators all have degree r ≥ 1. For each integer k ≥ 1,
let Pk be the polytope of all Boij-Soderberg pure-diagram decompositions of β(S/I k ), where
each pure diagram πd is normalized by πd (0, 0) = 1 and has strictly increasing degree sequence
d = (0, d1 , . . . , dℓ ) with ℓ ≥ 1.
Then there exists an integer k0 ≥ 1 such that for all k > k0 :
1. Fixed minimal translated pure-diagram family. There exist finitely many translated
families of pure diagrams π1 (k), . . . , πm (k), with degree sequences of the form dj (k) =
(0, rk + sj,1 , . . . , rk + sj,ℓj ) where 0 ≤ sj,1 < · · · < sj,ℓj are independent of k and ht(I) ≤
ℓj ≤ p (here p = pdS (S/I k ) is constant for k > k0 ), such that every Boij-Soderberg
decomposition of β(S/I k ) has the form
k

β(S/I ) =

m
X

w = (w1 , . . . , wm ) ∈ Pk ⊆ Rm
≥0 .

wj πj (k),

j=1

Moreover, each πj (k) appears with strictly positive weight in at least one decomposition of
β(S/I k ) for all k > k0 .
2. Stable combinatorial type and rational vertex trajectories. There exist a finite
index set V and, for each v ∈ V , a vector of univariate rational functions hv (k) ∈ Q(k)m
having no poles at any integer k > k0 , such that:
(a) vert(Pk ) = {hv (k) : v ∈ V } with hu (k) ̸= hv (k) for distinct u, v ∈ V ;
(b) the face lattice of Pk (hence its combinatorial type, matching a fixed polytope PI ) is
independent of k for all k > k0 ; and
(c) every vertex trajectory converges in the standard simplex ∆m−1 as k → ∞ to a
rational point hv (∞) ∈ ∆m−1 ∩ Qm .
2


Relation to prior work and scope of contribution. Mayes-Tang [8] (published 2019)
proved stabilization of the single decomposition produced by the greedy Boij-Soderberg chain
algorithm, and of prescribed maximal-chain decompositions inside a fixed degree window, for the
ideal Betti diagram β(I k ) (yielding polynomial weights). By contrast, Engstrom’s conjecture [4]
concerns the full polytope Pk of all nonnegative pure-diagram decompositions (including nonchain decompositions) of the quotient Betti diagram β(S/I k ), together with eventual constancy
of its face lattice and rationality of its vertex trajectories. Because d0 = 0 stays fixed while
di (k) = rk + si translates linearly for i ≥ 1, the normalized pure-diagram columns depend
rationally on k and the vertices lie in Q(k)m . Conceptually, once eventual support rigidity and
Betti polynomiality are in place, the stabilization of the full polytope follows from elementary
parametric linear algebra over Q(k) (and, as noted in Remark 4.3, a positive diagonal scaling
even reduces the coefficient matrix to a constant rational matrix C). Our contribution is a
complete, self-contained proof of Engstrom’s full polytope statement, analytical elimination
proofs for P5 and P6 (with three discrepancies in arXiv:1312.6981 corrected), and an exact
five-variable analysis of P7 . We do not claim an exhaustive survey of all subsequent papers in
Boij-Soderberg theory beyond [8].
Verification discipline. All results in Sections 2 through 4 are proved purely analytically. In Section 5, the proofs for P5 and P6 are completed analytically for all powers via exact elimination in positive-scaled coordinates zℓh , and the P7 structure is reduced analytically to an explicit five-variable polytope (with facet histograms and transitions across k ∈ {5, . . . , 35} ∪ {50, 100, 1000, 5000} confirmed by exact Fraction arithmetic in
scripts/verify zero float.py). A 50-digit mpmath script (scripts/hp check.py) provides
an independent high-precision numerical cross-check only and does not establish exactness. Appendix A lists all 24 Lean 4.36.0 declarations, their concise encoded statements, and their kernel
axiom footprints.

2

Preliminaries and Pure-Diagram Normalization

Let S = K[x1 , . . . , xn ] with m = (x1 , . . . , xn ) and deg xℓ = 1. For a finitely generated graded Smodule M , the graded Betti numbers are βi,j (M ) = dimK TorSi (M, K)j , and the Betti diagram
β(M ) is the finite array indexed by pairs (i, j) with βi,j (M ) ̸= 0.
Definition 2.1 (Normalized pure diagram). For a strictly increasing sequence of integers d =
(d0 , d1 , . . . , dℓ ) with d0 = 0 < d1 < · · · < dℓ and ℓ ≥ 1, the normalized pure diagram πd has
nonzero entries only at the positions (i, di ) for 0 ≤ i ≤ ℓ, given by
Qℓ
a=1 da
πd (i, di ) = Q
.
(1)
0≤a≤ℓ |da − di |
a̸=i

In particular, πd (0, 0) = 1, and every on-support entry πd (i, di ) is a strictly positive rational
number.
When di (k) = rk + si for 1 ≤ i ≤ ℓ with 0 ≤ s1 < · · · < sℓ and r, k ≥ 1, the differences
|da (k) − di (k)| equal |sa − si | for a, i ≥ 1 and equal rk + si when a = 0 (or rk + sa when i = 0).
Canceling the common factor di (k) = rk + si yields πd(k) (0, 0) = 1 and, for every 1 ≤ i ≤ ℓ,
Q
1≤a≤ℓ (rk + sa )
a̸=i
πd(k) (i, rk + si ) = Q
∈ Q[k].
(2)
1≤a≤ℓ |sa − si |
a̸=i

Thus every positive-column nonzero entry (i ≥ 1) of πd(k) is a polynomial in k of degree precisely
ℓ − 1 with strictly positive rational leading coefficient (while the (0, 0) entry equals 1 and all
off-support entries equal 0).
3


Remark 2.2 (Starting-column convention). As in Engstrom [4] (where the top-left corner (0, 0)
is normalized to 1) and standard Boij-Soderberg theory for cyclic graded modules S/I k , every
pure diagram appearing in a decomposition of β(S/I k ) starts in homological column 0. Since
β0,0 (S/I k ) = 1 and β0,j (S/I k ) = 0 for all j ̸= 0, any pure diagram with positive weight must
satisfy d0 = 0. Allowing pure diagrams that start in positive homological columns (normalized
at their first nonzero entry) breaks the codimension lower bound and simplex boundedness: for
S = K[x, y] and I = (x, y), the Betti entries (1, k + 1, k) at degrees (0, k, k + 1) would admit
the length-1 decomposition (1, k + 1, k) = (1, 1, 0) + k(0, 1, 1), even though ht(I) = 2, and the
second weight diverges as k → ∞.

3

Support Rigidity, Polynomiality, and Codimension Bound

Lemma 3.1 (Eventual support rigidity and polynomiality). Let I ⊆ S = K[x1 , . . . , xn ] be a
nonzero homogeneous ideal generated in a single degree r ≥ 1. Then there exist an integer
k1 ≥ 1, an integer p with ht(I) ≤ p ≤ n, nonempty finite sets Si′ ⊆ Z≥0 for 0 ≤ i ≤ p
(with S0′ = {0} and min(Si′ ) ≥ i − 1 for i ≥ 1), and nonzero polynomials qi,s ∈ Q[k] for
(i, s) ∈ S ′ := {(i, s) : 0 ≤ i ≤ p, s ∈ Si′ } (with q0,0 = 1) such that for all k > k1 :
1. βi,j (S/I k ) > 0 if and only if j = rk + s with (i, s) ∈ S ′ (for i ≥ 1) or (i, j) = (0, 0);
2. βi,rk+s (S/I k ) = qi,s (k) > 0 for every (i, s) ∈ S ′ with i ≥ 1, and β0,0 (S/I k ) = 1;
3. pdS (S/I k ) = p and codim(S/I k ) = ht(I k ) = ht(I).
L
Proof. Let I = (f1 , . . . , fq ) with deg(fα ) = r ≥ 1. Form the Rees algebra R(I) = k≥0 I k tk ⊆
S[t], bigraded by deg(xℓ ) = (1, 0) and deg(fα t) = (r, 1). Since R(I) is a finitely generated
K-algebra, it is Noetherian.
Let K• (x; S) be the Koszul complex on x1 , . . . , xn , a bounded free resolution of K = S/m
over S with generators in bidegree (1, 0). Tensoring over S with R(I) yields a bounded complex
K• (x; R(I)) of finitely generated bigraded R(I)-modules with bidegree-(0, 0) differentials. Since
R(I) is Noetherian, each homology module
M

Ti := Hi K• (x; R(I)) = TorSi (R(I), K) =
TorSi (I k , K)
k≥0

is a finitely generated bigraded R(I)-module (and vanishes for i > n). Because m annihilates
K, it annihilates Ti , so L
Ti is a finitely generated bigraded module over the special fiber ring
F(I) := R(I)/mR(I) = k≥0 I k /mI k .
Regrade by deg′ (a, k) := (a − rk, k). Since I is equigenerated in degree r, the K-algebra
F(I) is generated by the images fα t of shifted bidegree (0, 1), so F(I) is a standard graded
quotient of K[y1 , . . . , yq ] (deg yα = 1) concentrated in first degree s = 0. Consequently, each Ti
splits as a direct sum of graded F(I)-submodules
M
Ti =
Ti,s ,
(Ti,s )k = TorSi (I k , K)rk+s .
s∈Z

Because Ti is finitely generated over F(I), only finitely many Ti,s are nonzero, and each nonzero
Ti,s is a finitely generated graded K[y1 , . . . , yq ]-module. For every k ≥ 1, the ideal I k is generated
in degree rk, so every minimal i-th syzygy of I k has degree at least rk + i; hence Ti,s = 0 for
all s < i.
By the Hilbert-Serre theorem, for each i ∈ {0, . . . , n} and each s with Ti,s ̸= 0, there exist
a polynomial pi,s ∈ Q[k] and a threshold ki,s ∈ N such that βi,rk+s (I k ) = dimK (Ti,s )k = pi,s (k)
for all k > ki,s . (If pi,s ≡ 0, then (Ti,s )k = 0 for all k > ki,s .) For k ≥ 1, the short exact
sequence 0 → I k → S → S/I k → 0 gives β0,0 (S/I k ) = 1, β0,j (S/I k ) = 0 for j ̸= 0, and
4


βi,j (S/I k ) = βi−1,j (I k ) for all i ≥ 1. Moreover, βn+1,j (S/I k ) = 0 by Hilbert’s syzygy theorem
(equivalently, Tn = 0 since I k ̸= (0) in the domain S).
Set S0′ := {0}, and for 1 ≤ i ≤ n let Si′ := {s ∈ Z≥0 : Ti−1,s ̸= 0 and pi−1,s ̸≡ 0} and
qi,s := pi−1,s . Since I ̸= (0) and r ≥ 1, we have I k ̸= (0) and β1,rk (S/I k ) = dimK (I k /mI k ) ≥ 1
for all k ≥ 1, so S1′ ̸= ∅. Set p := max{i : Si′ ̸= ∅} ≥ 1. Since each nonzero polynomial qi,s takes
nonnegative integer values for all k > ki−1,s , its leading coefficient is strictly positive, so there
exists k1 ≥ max({1} ∪ {ki−1,s }) such that for all k > k1 : qi,s (k) > 0 for all (i, s) ∈ S ′ with i ≥ 1,
and βi−1,rk+s (I k ) = 0 whenever pi−1,s ≡ 0. For any k > k1 , a minimal free resolution of S/I k
has no intermediate zero modules between
degrees 0 and p = pdS (S/I k ), so Si′ is
√ homological
√
nonempty for every 0 ≤ i ≤ p. Finally, I k = I implies codim(S/I k ) = ht(I k ) = ht(I), and
by the graded Auslander-Buchsbaum formula, pdS (S/I k ) = n−depth(S/I k ) ≥ n−dim(S/I k ) =
ht(I k ) = ht(I), so ht(I) ≤ p ≤ n.
Lemma 3.2 (Lagrange divided-difference identity and codimension lower bound). Let 0 = d0 <
d1 < · · · < dℓ be integers with ℓ ≥ 1. Adopting the convention 00 = P
1, for each integer u ≥ 0
define the u-th alternating moment of a Betti diagram β by eu (β) := i,j (−1)i j u βi,j . Then:
(
0,
if 0 ≤ u < ℓ,
eu (πd ) =
(3)
Qℓ
ℓ
(−1) a=1 da , if u = ℓ.
Consequently, in any nonnegative decomposition β(S/I k ) =
diagram with wd > 0 has length ℓ(d) ≥ ht(I).

P

d wd πd with wd ≥ 0, every pure

Proof. Because d0 < d1 < · · · < dℓ , for each 0 ≤ i ≤ ℓ there
Q a < i with
Q are exactly i indices
da −di < 0 and ℓ−i indices a > i with da −di > 0. Therefore a̸=i |da −di | = (−1)i a̸=i (da −di ).
Substituting (1) into eu (πd ) cancels the sign (−1)i :
! ℓ
! ℓ
ℓ
ℓ
Y
X
Y
X
dui
dui
ℓ
Q
Q
eu (πd ) =
da
= (−1)
da
.
a̸=i (da − di )
a̸=i (di − da )
a=1

a=1

i=0

i=0

The Lagrange interpolation formula for any polynomial g(x) of degree at most ℓ at the ℓ + 1
distinct nodes d0 , . . . , dℓ reads
g(x) =

ℓ
X

g(di )

i=0

Y x − da
a̸=i

di − da

.

P
Q
Equating the coefficients of xℓ for g(x) = xu yields ℓi=0 dui / a̸=i (di − da ) = 0 for 0 ≤ u < ℓ
and = 1 for u = ℓ, proving (3).
For the codimension lower bound, set c := codim(S/I k ) = P
ht(I). The Hilbert series of
i
k j
S/I k takes the form HS/I k (t) = N (t)/(1 − t)n , where N (t) =
i,j (−1) βi,j (S/I )t ∈ Z[t].
Since dim(S/I k ) = n − c, the factor (1 − t)c divides N (t) in Z[t]. Applying the differential
d u
operator (t dt
) and evaluating at t = 1 gives eu (β(S/I k )) = 0 for all 0 ≤ u < c. (Note
that e0 (β(S/I k )) = 0 also immediately excludes any length-0 diagram if such were permitted.)
Suppose for contradiction that some pure diagram in the decomposition has wd > 0 and length
ℓ0
k
less
P than c, and let ℓ0 < c be the minimum such length. Applying (−1) eℓ0 to β(S/I ) =
d wd πd and using (3) yields
ℓ0

k


0 = (−1) eℓ0 β(S/I ) =

X
ℓ(d)=ℓ0

wd

ℓ0
Y

da > 0,

a=1

since every wd ≥ 0, at least one wd > 0, and every da > 0. This contradiction proves ℓ(d) ≥
c = ht(I).
5


4

Proof of Theorem 1.1

Lemma 4.1 (Eventual sign stabilization of rational functions). For any nonzero univariate
polynomial f ∈ Q[k], there exists kf ∈ N such that for all integers k > kf , f (k) has the same
strict sign as the leading coefficient of f . Consequently, for any finite family F ⊆ Q(k), there
exists kF ∈ N such that for all integers k > kF and all g ∈ F, g has no pole at k, and g(k) is
identically zero (if g = 0 in Q(k)), strictly positive, or strictly negative uniformly for all k > kF .
P
t
Proof. If f is a nonzero constant, take kf = 0. Otherwise, write f (k) = cd k d + d−1
t=0 ct k with
d ≥ 1 and cd ̸= 0.
PClearing denominators by a positive integer, assume ct ∈ Z and |cd | ≥ 1. For
all integers k > d−1
t=0 |ct | (note k ≥ 1),
d−1
X

d−1
X

ct k t ≤

t=0

!
|ct | k d−1 < k d ≤ |cd |k d ,

t=0

so f (k) has the exact sign of cd . For a rational function g = P/Q ∈ F, if g = 0 take kg = kQ ;
otherwise take kg = max(kP , kQ ). Setting kF = maxg∈F kg completes the proof.
Lemma 4.2 (Coordinate-hyperplane characterization of faces). Let P = {w ∈ Rm
≥0 : Aw = b}
be a nonempty bounded polytope in standard form, where A ∈ Rρ×m and b ∈ Rρ , and put
VP = vert(P ). For every subset J ⊆ {1, . . . , m}, define FJ := {w ∈ P : wj = 0 for all j ∈ J}.
Then:
1. Every nonempty FJ is a face of P , and conversely every nonempty face F of P equals FJ
for J(F ) := {j ∈ {1, . . . , m} : vj = 0 for all v ∈ vert(F )}.
2. For every J ⊆ {1, . . . , m}, vert(FJ ) = {v ∈ VP : vj = 0 for all j ∈ J}.
3. The face lattice of P (including the empty face) is isomorphic as a poset ordered by inclusion to

L(P ) := {∅} ∪ {v ∈ VP : ∀j ∈ J, vj = 0} : J ⊆ {1, . . . , m} .
P
Proof. Since P ⊆ Rm
≥0 , the linear functional w 7→
j∈J wj is nonnegative on P . Whenever
FJ ̸= ∅, this functional attains minimum 0 precisely on FJ , so FJ is an exposed face of P .
Because a face of a polytope is the convex hull of its extreme points, vert(FJ ) = VP ∩ FJ =
{v ∈ VP : ∀j ∈ J, vj = 0} (which also holds trivially when FJ = ∅), proving (2).
Conversely, let F = arg minw∈P c⊤ w be any nonempty face of P , and let J := J(F ). Every
v ∈ vert(F ) lies in FJ , so F ⊆ FJ by convexity. For the reverse inclusion, let w∗ be the
barycenter of vert(F ), and let w ∈ FJ be arbitrary. Then w∗ ∈ F , wj∗ = 0 = wj for all j ∈ J,
and wj∗ > 0 for all j ∈
/ J (since for each j ∈
/ J some v ∈ vert(F ) has vj > 0). Choose ε > 0
small enough that wj∗ + ε(wj∗ − wj ) ≥ 0 for all j ∈
/ J, and set u := w∗ + ε(w∗ − w). Then uj = 0
for j ∈ J, uj ≥ 0 for j ∈
/ J, and Au = (1 + ε)Aw∗ − εAw = b, so u ∈ P . Since w∗ minimizes c⊤ x
⊤
on P , we have c u ≥ c⊤ w∗ , which rearranges to c⊤ w ≤ c⊤ w∗ . As w ∈ P , equality holds and
w ∈ F . Thus F = FJ , proving (1). Finally, (3) follows directly from (1) and (2), since every
face is uniquely determined by its vertex set and F1 ⊆ F2 ⇐⇒ vert(F1 ) ⊆ vert(F2 ).
Proof of Theorem 1.1. Let k1 , p, S ′ , qi,s be as in Lemma 3.1, and set c := ht(I) ≥ 1.
Step 1: Finite ambient family of translated pure diagrams. Let D be the set of all
offset sequences s = (s1 , . . . , sℓ ) such that c ≤ ℓ ≤ p, si ∈ Si′ for every 1 ≤ i ≤ ℓ, and
s1 < s2 < · · · < sℓ . Because p and all Si′ are finite, D is finite. Label its elements s(1) , . . . , s(M ) .
(j)
(j)
For each 1 ≤ j ≤ M and each k > k1 , define dj (k) := (0, rk + s1 , . . . , rk + sℓj ), which is
(j)

strictly increasing (since rk ≥ 1 and s1 ≥ 0), and let π
ej (k) := πdj (k) .

6


For every k > k1 , by Lemma 3.1(1) and Lemma 3.2, any pure diagram appearing with strictly
positive weight in a Boij-Soderberg decomposition of β(S/I k ) has d0 = 0, length ℓ ∈ [c, p], and
di ∈ {rk + s : s ∈ Si′ } for all 1 ≤ i ≤ ℓ; hence it equals π
ej (k) for a unique j ∈ {1, . . . , M }. Thus
the polytope of all Boij-Soderberg decompositions of β(S/I k ) is
Pek = {w ∈ RM
≥0 : A(k)w = b(k)},
′

′

where the rows of A(k) ∈ Q[k]|S |×M and b(k) ∈ Q[k]|S | are indexed by (i, s) ∈ S ′ : by (2) and
Lemma 3.1(2), every entry is a polynomial in Q[k], with b(0,0) (k) = 1 and row (0, 0) of A(k)
equal to (1, 1, . . . , 1). Thus Pek lies inside the standard simplex ∆M −1 and is compact for every
k > k1 . By the Boij-Soderberg decomposition theorem [3, 2], Pek is nonempty for every k > k1 .
Step 2: Redundant-row elimination over Q(k). Let ρ := rankQ(k) A(k) ≥ 1. Choose a
subset R ⊆ S ′ of size |R| = ρ such that AR (k) ∈ Q(k)ρ×M has rank ρ over Q(k), and fix a
column subset B0 of size ρ with det AR,B0 (k) ̸≡ 0 in Q(k).
For every remaining row t ∈ S ′ \ R, since row t lies in the Q(k)-row space of AR (k), there
⊤
1×M (where
exists a unique column vector λt (k) ∈ Q(k)ρ such that a⊤
t (k) = λt (k) AR (k) in Q(k)
⊤
a⊤
t (k) denotes row t of A(k)). Consider δt (k) := bt (k) − λt (k) bR (k) ∈ Q(k). For every integer
⊤
e
k > k1 that is not a pole of λt , pick any w ∈ Pk ; then δt (k) = (a⊤
t (k) − λt (k) AR (k))w = 0.
Since δt vanishes at infinitely many integers, δt ≡ 0 in Q(k). Enlarging k1 to k2 past all poles
of λt (t ∈
/ R) and all roots of det AR,B0 (k) via Lemma 4.1, we obtain for every k > k2 :
Pek = {w ∈ RM
≥0 : AR (k)w = bR (k)},

rankR AR (k) = ρ.

Step 3: Cramer vertices, degeneracy, and minimal diagram set. For each column
subset B ⊆ {1, . . . , M } of size |B| = ρ, let dB (k) := det AR,B (k) ∈ Q[k], and let B := {B :
|B| = ρ and dB ̸≡ 0}. For each B ∈ B, Cramer’s rule defines the unique vector x(B) (k) ∈ Q(k)M
(B)
with xj (k) = 0 for j ∈
/ B and AR (k)x(B) (k) = bR (k) in Q(k)ρ .
(B)

Let F ⊆ Q(k) consist of all determinants dB (B ∈ B), all coordinates xj

(B ∈ B, 1 ≤

(B )
(B )
j ≤ M ), and all pairwise coordinate differences xj 1 − xj 2 (B1 , B2 ∈ B, 1 ≤ j ≤ M ). By
Lemma 4.1, there exists k0 ≥ k2 such that for all integers k > k0 , every function in F is pole-free

and has constant strict sign (−1, 0, or +1).
Set

(B)
B+ := B ∈ B : xj (k) ≥ 0 for all 1 ≤ j ≤ M and all k > k0 .
For every k > k0 , a feasible point w ∈ Pek is an extreme point if and only if the columns of
AR (k) indexed by its positive support are linearly independent, i.e., if and only if w = x(B) (k)
for some B ∈ B with x(B) (k) ≥ 0 (equivalently, B ∈ B+ ). Because Pek is nonempty and compact,
B+ ̸= ∅.
Define an equivalence relation on B+ by B1 ∼ B2 iff x(B1 ) = x(B2 ) in Q(k)M . Since every
(B )
(B )
difference xj 1 − xj 2 lies in F, for every k > k0 we have x(B1 ) (k) = x(B2 ) (k) ⇐⇒ B1 ∼ B2 .
Let V be the finite set of distinct rational vectors {x(B) : B ∈ B+ } ⊆ Q(k)M . Then for every
k > k0 , vert(Pek ) = {v(k) : v ∈ V } with u(k) ̸= v(k) whenever u ̸= v.
Let Jact := {j ∈ {1, . . . , M } : ∃v ∈ V, vj ̸≡ 0} = {j1 , . . . , jm }. For every k > k0 : if j ∈
/ Jact ,
e
e
e
then vj (k) = 0 for all v ∈ V and hence wj = 0 for all w ∈ Pk (since Pk = conv vert(Pk )); if
j ∈ Jact , then some v ∈ V satisfies vj (k) > 0. Projecting onto the coordinates in Jact is an affine
isomorphism onto Pk ⊆ Rm
ejt (k) (1 ≤ t ≤ m),
≥0 , defines the minimal translated family πt (k) := π
and yields hv (k) := (vj1 (k), . . . , vjm (k)) ∈ Q(k)m . This establishes Part (1) and Part (2)(a).
Step 4: Constancy of the face lattice. For every J ⊆ {1, . . . , m} and every k > k0 ,
our choice of k0 ensures hv (k)j = 0 ⇐⇒ (hv )j ≡ 0 in Q(k) for all v ∈ V and j ∈ J. Hence
SJ := {v ∈ V : (hv )j ≡ 0 in Q(k) for all j ∈ J} is independent of k. By Lemma 4.2(3), for every
7


k > k0 the face lattice of Pk is isomorphic to the fixed poset {∅}∪{SJ : J ⊆ {1, . . . , m}} ordered
by inclusion. Thus all Pk (k > k0 ) share a single combinatorial type, proving Part (2)(b).
Step 5: Rational limits as P
k → ∞. For every v ∈ V and 1 ≤ t ≤ m, we have hv (k)t ∈ [0, 1]
for all integers k > k0 because m
t=1 hv (k)t = 1 and hv (k)t ≥ 0. Any univariate rational function
g(k) = P (k)/Q(k) ∈ Q(k) bounded as k → ∞ satisfies deg P ≤ deg Q, so g(∞) := limk→∞ g(k)
exists in Q. By closedness of ∆m−1 , we have hv (∞) ∈ ∆m−1 ∩ Qm , proving Part (2)(c).
Remark 4.3 (Constant-matrix
Qℓrescaling). The positive diagonal change of variables zs :=
Ds (k) ws , where Ds (k) :=
a=1 (rk + sa ) > 0, transforms the positive-column rows of
A(k)w = b(k) (after multiplying row (i, s) by rk + Q
s) into a linear system Cz = bb(k) with
z ≥ 0 in which the coefficient matrix C has entries 1/ a̸=i |sa − si | completely independent of k
and bb(k) is a polynomial vector. Since the zeroth alternating-moment identity makes row (0, 0)
redundant and all scalings Ds (k) are strictly positive, the vertex-coordinate zero incidences of
{z ≥ 0 : Cz = bb(k)} coincide with those of Pk . We retain the w-coordinates in the proof of
Theorem 1.1 to obtain the rational trajectories hv (k) ∈ Q(k)m and simplex limits directly, and
we use the scaled coordinates zℓh in Section 5.
Remark 4.4 (Effectivity and limiting polytope). The threshold k0 satisfies k0 ≤
max{1, kBetti , kpole , ksign }, where kBetti is the Betti-validity threshold k1 from Lemma 3.1, kpole
clears all poles of λt and roots of the chosen nonzero minor det AR,B0 , and ksign is the maximum
of the root bounds from Lemma 4.1 over F. In particular, k0 is effective whenever kBetti and the
polynomials qi,s (k) are supplied explicitly. Note also that the general argument allows distinct
rational trajectories hu (k), hv (k) to coalesce as k → ∞ (hu (∞) = hv (∞)), so the limit polytope
conv{hv (∞) : v ∈ V } need not preserve the combinatorial type of PI in general.

5

Worked Examples: Paths P5 , P6 (with Errata), and P7

Let S = K[x1 , . . . , xn ] and I(Pn ) = (x1 x2 , x2 x3 , . . . , xn−1 xn ), whose minimum vertex cover has
size ht(I(Pn )) = ⌊n/2⌋. We adopt the standard convention that ab = 0 unless 0 ≤ b ≤ a with
a ≥ 0. By Engstrom and Noren [5], for all k ≥ 1 and i ≥ 1,


n + 3k − j − 2
n + 4k + 2i − 2j − 4 j − i − k
βi,j S/I(Pn )k =
.
2j − 3i − 3k + 3
2k + 2i − j − 2
k−1
 n−2−2d k−1+d
Setting j = 2k + i − 1 + d rewrites this as n+k−i−1−d
k−1 . For n ∈ {5, 6, 7},
n−2−3d
i−1−d
only d ∈ {0, 1} occur, yielding the exact supports and polynomial entries below. Moreover,
every admissible pure diagram of length ℓ has positive-column offsets {0, . . . , ℓ} \ {h} for some
1 ≤ h ≤ ℓ (shifted by t := 2k). Applying the positive diagonal scaling of Remark 4.3 in the
form
wℓh Y
zℓh :=
(t + a)
ℓ!
0≤a≤ℓ
a̸=h

and multiplying each positive-column Betti row at degree t + s by t + s produces a constantcoefficient system in the variables zℓh ≥ 0 (with row (0, 0) redundant by the zeroth moment
identity).

5.1

The path P5 (n = 5, ht = 2, k ≥ 3)

For k ≥ 3, β(S/I(P5 )k ) is supported on the 7 positions (0, 0), (1,
(2, 2k + 1), (2,
2),
 2k),k+2
 2k +k
k+3
k+1
(3, 2k +2), (3, 2k +3), (4, 2k +3), with polynomial entries 1, 3 , 3 3 , k, 3 3 , k, 3 .
There are m = 6 admissible pure diagrams with offset sequences (0, 1), (0, 2), (0, 1, 2), (0, 1, 3),

8


(0, 2, 3), (0, 1, 2, 3) (corresponding respectively to (ℓ, h) = (2, 2), (2, 1), (3, 3), (3, 2), (3, 1), (4, 4)).
In the zℓh coordinates, direct elimination yields

(2k + 3) k3
k(k − 1)(5k + 8)
z44 =
,
z33 =
,
4
6
k(k + 1)
z22 + z21 =
,
3z31 = 2k(k + 1) − z21 ,
z32 = k(2k + 3) − 2z31 .
2
(The two remaining low-degree rows hold automatically by the alternating moment identities
e0 = e1 = 0.) Thus rank A(k) = 5, the nullity is 1, and for every k ≥ 3 the feasible set is
precisely the interval 0 ≤ z21 ≤ k(k + 1)/2, on which z31 , z32 , z33 , z44 are all strictly positive
(while z44 = 0 at k = 2). Converting the two endpoints z21 = 0 and z21 = k(k + 1)/2 back to
wℓh proves completeness of the two vertices for all k ≥ 3: over D5 (k) = 4(k + 1)(2k + 1)(2k + 3),
u1 (k) =

1 
2(k + 1)2 (2k + 3), 0, (2k + 3)(k − 1)(5k + 8),
D5 (k)

4(k + 1)(2k + 5), 4(k + 1)(2k + 1), (2k + 3)(k − 2)(k − 1) ,

u2 (k) =

1 
0, (k + 1)(2k + 1)(2k + 3), (2k + 3)(k − 1)(5k + 8),
D5 (k)

12(k + 1)(k + 2), 3(k + 1)(2k + 1), (2k + 3)(k − 2)(k − 1) .

All 7 row equations hold identically (Lean: p5 u1 satisfies all7, p5 u2 satisfies all7).
As k → ∞, they converge to ( 41 , 0, 85 , 0, 0, 81 ) and (0, 14 , 58 , 0, 0, 18 ).

5.2

The path P6 (n = 6, ht = 3, k ≥ 4) and Errata in arXiv:1312.6981

This is the illustrative example of Engstrom [4, Section 2]. For k ≥ 4, β(S/I(P6 )k ) is supported
on the 9 positions (0, 0), (1, 2k), (2, 2k + 1), (2, 2k + 2), (3, 2k + 2), (3, 2k + 3), (4, 2k + 3),
(4, 2k + 4), (5, 2k + 4), with entries


1,


 


k+4
k+3
k+2
, 4
, k(k + 2), 6
,
4
4
4


 
k+1
k
2
2k(k + 1), 4
, k ,
.
4
4

Its first three alternating moments e0 , e1 , e2 vanish identically (Lean: p6 moments vanish). The
m = 8 admissible pure diagrams π1 , . . . , π8 correspond to (ℓ, h) in the order
(3, 3), (3, 2), (3, 1), (4, 4), (4, 3), (4, 2), (4, 1), (5, 5),
i.e. offset sequences (0, 1, 2), (0, 1, 3), (0, 2, 3), (0, 1, 2, 3), (0, 1, 2, 4), (0, 1, 3, 4), (0, 2, 3, 4),
(0, 1, 2, 3, 4) (shifted by +2k). Put
 M := 2k(k + 1)(k + 2)/3. Exact elimination in the zℓh
k
coordinates fixes z55 = (2k + 4) 4 /5 and z44 = k(k − 1)(k − 2)(7k + 15)/24, and reduces the
remaining six variables to
z33 + z32 + z31 = M,
z43 =

M − z31
,
2
k(k 2 − 1) z33 + 3z31
z42 =
+
.
6
4

z41 =

k(k − 1)(2k + 5) z33
−
,
3
2

On the simplex z33 , z32 , z31 ≥ 0, z33 + z32 + z31 = M , we have z41 ≥ 0 (vanishing solely at
z31 = M ), z42 > 0, and min z43 = k(k 2 − 7)/3 > 0 for all k ≥ 3 (whereas at k = 2, the bound
z43 ≥ 0 truncates the corner z33 = M , producing a quadrilateral). This proves analytically for
9


all k ≥ 3 that rank A(k) = 6, the nullity is 2, and Pk is precisely a triangle whose three vertices
correspond to z31 = M , z33 = M , and z32 = M .
Converting back to wℓh gives the three exact vertices for all k ≥ 4 (over common denominator
D6 (k) = 4(k + 1)(k + 2)(2k + 1)(2k + 3) in p6 D):

k+2
v1 (k) = 0, 0,
, w4 (k),
2k + 3

(k − 1)(2k + 5)
(k + 1)(4k + 5)
,
, 0, w8 (k) ,
(k + 1)(k + 2)(2k + 1) (k + 2)(2k + 1)(2k + 3)
 k+2
v2 (k) =
, 0, 0, w4 (k),
2k + 1

k2 − 7
k+1
1
,
,
, w8 (k) ,
(k + 1)(k + 2)(2k + 1) (k + 2)(2k + 3) 2k + 3

2(k + 1)(k + 2)
v3 (k) = 0,
, 0, w4 (k),
(2k + 1)(2k + 3)

(k − 1)(2k + 5)
(k − 1)(k + 1)
1
,
,
, w8 (k) ,
(k + 1)(k + 2)(2k + 1) (k + 2)(2k + 1)(2k + 3) 2k + 3
where
w4 (k) =

(k − 2)(k − 1)(7k + 15)
,
4(k + 1)(2k + 1)(2k + 3)

w8 (k) =

(k − 3)(k − 2)(k − 1)
.
4(k + 1)(2k + 1)(2k + 3)

(Here
v1 , v2 , v3 correspond to Engstrom’s labels h1 , h3 , h2 .)
All 9 row equations and
P8
w
=
1
hold
identically
in
Lean
4
(p6
v1
satisfies
all9,
p6 v2 satisfies all9,
j=1 j
p6 v3 satisfies all9, p6 vertices sum one); all nonzero entries are strictly positive for
k ≥ 4 (p6 all coords pos); and the three vertices are pairwise distinct for k ≥ 4
(p6 vertices distinct). The vertex v1 (k) has positive support {3, 4, 5, 6, 8} and is degenerate across the three feasible 6-column bases {1, 3, 4, 5, 6, 8}, {2, 3, 4, 5, 6, 8}, and {3, 4, 5, 6, 7, 8}.
The coordinate-hyperplane vertex masks for k ≥ 4 are w1 = 0 7→ {v1 , v3 }, w2 = 0 7→ {v1 , v2 },
w3 = 0 7→ {v2 , v3 }, and w7 = 0 7→ {v1 }. Thus the exact threshold for the abstract triangle is
k0 = 2 (valid for all k ≥ 3), while the exact threshold for the full eight-diagram active family is
k0 = 3 (valid for all k ≥ 4, since w8 (3) = 0). As k → ∞, the vertices converge to the affinely
independent points

7
1
v1 (∞) = 0, 0, 21 , 16
, 0, 0, 0, 16
,

7
1
1
v2 (∞) = 2 , 0, 0, 16 , 0, 0, 0, 16 ,

7
1
v3 (∞) = 0, 12 , 0, 16
, 0, 0, 0, 16
.
Proposition 5.1 (Three typographical discrepancies in arXiv:1312.6981). Comparing verbatim
against the LATEX source of Engstrom [4, Section 2] (arXiv:1312.6981; any differences in the
2015 proceedings volume were not inspected), the following three printed expressions differ from
the true rational vertex coordinates of P6 :
1. w4 (k) is printed with numerator factor (7k + 5) instead of (7k + 15) (at k = 4: 1/10 versus
43/330).
2. The second coordinate of h2 (k) (our v3 (k)) is printed as 2(k+2)2 /((2k+3)(2k+1)) instead
of 2(k + 1)(k + 2)/((2k + 3)(2k + 1)) (at k = 4: 8/11 versus 20/33).
3. The sixth coordinate of h3 (k) (our v2 (k)) is printed as (k + 1)/((2k + 3)(2k + 1)(k + 2))
instead of (k + 1)/((2k + 3)(k + 2)) (at k = 4: 5/594 versus 5/66).
Lean theorem p6 engstrom errata k4 checks these three arithmetic inequalities at k = 4 (it
does not certify the historical source text).
10


5.3

Multi-regime stabilization in P7 (n = 7, ht = 3)

For all k ≥ 5, β(S/I(P7 )k ) has 11 nonzero positions (whereas k = 4 has 10 positions and
pd = 5), m = 13 admissible pure diagrams ((ℓ, h) with 3 ≤ ℓ ≤ 5, 1 ≤ h ≤ ℓ, plus (6, 6)), matrix
rank ρ = 8, and polytope dimension 5. Normalizing further by qℓh := 3zℓh /(k(k + 1)(k + 2))
and choosing the five free coordinates
a = 2q33 ,

u = 10
3 q54 ,

b = 2q32 ,

x = u + 20
3 q53 ,

y = 20
3 q51 ,

with τ := 30/((k + 1)(k + 2)), J := 52 k − 15
2 + τ , E := 10 − 2τ , W := 10k − 15 + τ , L :=
35
3
5k − 2 + τ + a + 2 b, and R := 2k + 5 + a + b, exact elimination yields the remaining coordinates:
(k − 4)(k − 3)(k − 2)(k − 1)(2k + 5)
,
240(k + 1)(k + 2)
2q31 = 1 − a − b,

3(k − 3)(k − 2)(k − 1)(3k + 8)
,
40(k + 1)(k + 2)
4q44 = 3(J − u),

4q43 = E + 3u − a − x,

4q42 = x + y − L,

4q41 = R − y,

10q52 = W − x − 2y.

q66 =

q55 =

(All 11 Betti equations hold identically in (k, a, b, u, x, y); verified symbolically in
scripts/verify zero float.py.) Thus for every k ≥ 5, Pk is affinely isomorphic to the
5-dimensional polytope
a, b ≥ 0,
u ≤ x ≤ E + 3u − a,

a + b ≤ 1,

0 ≤ u ≤ J,


max(0, L − x) ≤ y ≤ min R, (W − x)/2 .

b
Set H := L − R = 3k − 45
2 + τ + 2 and U := W − 2R = 6k − 25 + τ − 2a − 2b. The exact linear
identity
k − 30 + b
H −J =
2
explains the late transition between k = 30 and k = 31. At k = 30, H − J = b/2 ≥ 0, so
x ≥ H ≥ J ≥ u makes the inequality x ≥ u (i.e. q53 ≥ 0) redundant, though it still attains
equality on the face b = 0, u = J, x = H, y = R. For every k ≥ 31, H − J > 0 makes q53 ≥ 0
strictly redundant everywhere, changing the labeled zero-mask signature without adding or
removing any face of the abstract face lattice! Indeed, checking the other section orderings on
the triangle a, b ≥ 0, a+b ≤ 1 gives L−H = a+b+2k +5 > 0, U −L = (2k −15−6a−7b)/2 > 0,
(E + 3J − a) − U = (3k + 25 + 2a + 4b)/2 > 0, and H − (E − a) > 0 for all k ≥ 30,
confirming that the abstract combinatorial type stabilizes at k = 30 (with 9 facets of sizes
[9, 9, 12, 12, 15, 15, 16, 16, 16]).
Table 1 records the seven labeled zero-mask regimes and six distinct abstract combinatorial
types observed via
 exact Fraction computation in scripts/verify zero float.py (which
13
enumerates all 8 = 1287 eight-column subsets, testing nonsingularity and nonnegativity, over
k ∈ {5, . . . , 35} ∪ {50, 100, 1000, 5000}). Note that every adjacent pair among the first six rows
has a distinct facet-size histogram, whereas k = 30 and k = 31 share the exact same abstract
vertex-facet incidence structure.

A

Verification Scope and Formalization Audit

A.1

Exact vs. numerical computational checks

 Exact rational/symbolic script (scripts/verify zero float.py): Uses exact
fractions.Fraction and SymPy symbolic arithmetic throughout (and also passes a
syntactic AST hygiene gate of (0, 0, 0) float literals, float() calls, and banned floatingpoint imports; exactness rests on the exact data types rather than the AST check alone).

11


Table 1: Labeled zero-mask regimes and facet-size histograms of the 5-dimensional polytope Pk for I(P7 ) computed by scripts/verify zero float.py over the sampled powers
k ∈ {5, . . . , 35} ∪ {50, 100, 1000, 5000}. Every tested power has 13/13 active diagrams and
rank A(k) = 8.
k

| vert(Pk )|

Facets

5
6
8
11
29
30
31

37
36
36
30
28
24
24

11
11
11
10
10
9
9

Sorted facet vertex counts

Regime / abstract type

[9, 12, 14, 14, 15, 16, 16, 18, 24, 24, 24]
[9, 9, 12, 12, 15, 15, 18, 18, 24, 24, 24]
[9, 9, 9, 9, 18, 18, 18, 18, 24, 24, 24]
[9, 9, 9, 15, 15, 15, 18, 20, 20, 20]
[7, 9, 9, 14, 14, 15, 17, 18, 18, 20]
[9, 9, 12, 12, 15, 15, 16, 16, 16]
[9, 9, 12, 12, 15, 15, 16, 16, 16]

Mask 1 / Type 1
Mask 2 / Type 2 (k = 6, 7)
Mask 3 / Type 3 (k = 8, 9, 10)
Mask 4 / Type 4 (11 ≤ k ≤ 28)
Mask 5 / Type 5 (k = 29)
Mask 6 / Type 6 (k = 30)
Mask 7 / Type 6 (31 to 35, 50, 100, 1000, 5000)

Verifies: (i) the Lagrange identity (3) symbolically for 1 ≤ ℓ ≤ 5; (ii) the P5 and P6
Betti formulas, closed-form vertices, degeneracy of v1 across 3 bases, zero-mask posets
(3 ≤ k ≤ 15 and 4 ≤ k ≤ 15), limits, and 3 discrepancies against arXiv:1312.6981; and
(iii) the P7 five-variable elimination identically in (k, a, b, u, x, y) plus the 7 labeled zeromask regimes and 6 distinct facet-size histograms in Table 1 over the sampled powers
k ∈ {5, . . . , 35} ∪ {50, 100, 1000, 5000} (testing all 13
8 = 1287 eight-column subsets per
k).
 High-precision numerical cross-check (scripts/hp check.py): Using mpmath at 50
decimal digits, checks the P6 vertex equations at k ∈ {4, 5, 10, 50, 200, 1000} and the
k = 1012 limit distance. This is a numerical regression cross-check only and does not
prove exactness.
 Unit tests (tests/test engstrom.py): Executed under pytest -W error.

A.2

Pure-Init Lean 4.36.0 audit

The file lean/EngstromStability.lean builds under Lean 4.36.0 with warningAsError =
true, zero Mathlib dependencies, zero sorry, zero custom axioms, zero native decide, and
passes lake env leanchecker --fresh EngstromStability. Table 2 lists the declaration
names and asserted kernel axiom footprints printed by lean/AuditAxioms.lean (full Lean
source and theorem types are provided in the accompanying repository). Scope summary:
 Polynomials and rational functions (evalPoly trimPoly through zero set stabilizes):
formalize univariate polynomials in Z[k] and pairs (num, den) ∈ Z[k]2 with nonzero
trimmed denominator, proving eventual constant sign and eventual constancy of
coordinate-hyperplane zero masks over finite lists of rational vectors.
 Scalar
perturbation
and
positivity
forcing
(dotInt add right
through
codim forces zero weights): formalize integer dot-product linearity, the scalar
objective-equality step given the perturbation inequality, and the implication that a zero
dot product of nonnegative weights with positive coefficients forces all weights to vanish.
They do not formalize full Rm linear-programming convexity.
 Path examples (p6 moments vanish through p5 u2 satisfies all7): verify the cleareddenominator polynomial identities for all k ∈ Z (and positivity/distinctness for k ≥ 4
in P6 ), plus the three arithmetic inequalities at k = 4 in p6 engstrom errata k4 (not
historical source transcription).

The Lean module does not formalize Lemma 3.1 (Rees-Koszul-Hilbert polynomiality), full Rm
extreme-point theory, or the P7 census.
12


Table 2: Declaration names and verbatim kernel axiom output from lean/AuditAxioms.lean
for all 24 audited declarations in lean/EngstromStability.lean (Lean 4.36.0, pure Init).
Declaration

Axioms

EngstromStability.evalPoly trimPoly
EngstromStability.abs evalPoly le pred
EngstromStability.poly eventually pos
EngstromStability.poly eventually neg
EngstromStability.poly eventually const sign
EngstromStability.evalPoly mulPoly
EngstromStability.rat eventually const sign
EngstromStability.rat family threshold
EngstromStability.zero set stabilizes
EngstromStability.dotInt add right
EngstromStability.dotInt scale right
EngstromStability.face coord perturbation
EngstromStability.face coord characterization
EngstromStability.codim forces zero weights
EngstromStability.p6 moments vanish
EngstromStability.p6 vertices sum one
EngstromStability.p6 v1 satisfies all9
EngstromStability.p6 v2 satisfies all9
EngstromStability.p6 v3 satisfies all9
EngstromStability.p6 all coords pos
EngstromStability.p6 vertices distinct
EngstromStability.p6 engstrom errata k4
EngstromStability.p5 u1 satisfies all7
EngstromStability.p5 u2 satisfies all7

[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
does not depend on any axioms
[propext, Classical.choice, Quot.sound]
[propext, Classical.choice, Quot.sound]

References
[1] M. Boij and J. Soderberg, Graded Betti numbers of Cohen-Macaulay modules and the
multiplicity conjecture, J. London Math. Soc. 78 (2008), no. 1, 85 to 106.
[2] M. Boij and J. Soderberg, Betti numbers of graded modules and the multiplicity conjecture
in the non-Cohen-Macaulay case, Algebra Number Theory 6 (2012), no. 3, 437 to 454.
[3] D. Eisenbud and F.-O. Schreyer, Betti numbers of graded modules and cohomology of vector
bundles, J. Amer. Math. Soc. 22 (2009), 859 to 888.
[4] A. Engstrom, Decompositions of Betti diagrams of powers of monomial ideals: A stability
conjecture, Extended abstract for COMETA, Cortona 2013, arXiv:1312.6981 (2013); published in Combinatorial Methods in Topology and Algebra, Springer INdAM Ser., vol. 12,
2015.
[5] A. Engstrom and P. Noren, Cellular resolutions of powers of monomial ideals,
arXiv:1212.2146 (2012).
[6] G. Fløystad, Boij-Soderberg theory: introduction and survey, in Progress in Commutative
Algebra 1, de Gruyter, Berlin, 2012, pp. 1 to 54.
[7] V. Kodiyalam, Homological invariants of powers of an ideal, Proc. Amer. Math. Soc. 118
(1993), no. 3, 757 to 764.
[8] S. Mayes-Tang, Stabilization of Boij-Soderberg decompositions of ideal powers,
arXiv:1509.08544 (2015); J. Pure Appl. Algebra 223 (2019), no. 2, 571 to 579.

13

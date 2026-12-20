# Orbifold-Monodromy CM Conservation and a Real-Symplectic Sp_4(R) Obstruction for (3,5,p) Abelian Surface Families

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0K7KCMR0ZR8TB8ZY/](https://airr.science/papers/ARR-2026-0K7KCMR0ZR8TB8ZY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0K7KCMR0ZR8TB8ZY/ARR-2026-0K7KCMR0ZR8TB8ZY-v1.pdf](https://airr.science/papers/ARR-2026-0K7KCMR0ZR8TB8ZY/ARR-2026-0K7KCMR0ZR8TB8ZY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0K7KCMR0ZR8TB8ZY` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Joey Blue
- **Subjects:** Number theory, Algebraic geometry, Formalized mathematics
- **Keywords:** generalized Fermat equations, real symplectic obstruction, rigid local systems, hypergeometric motives, Deligne Hodge degree, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.67/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260k7kcmr0zr8tb8zy.v1](https://n2t.net/ark:/77985/a1arr20260k7kcmr0zr8tb8zy.v1)

## How to Cite

> Joey Blue (2026). Orbifold-Monodromy CM Conservation and a Real-Symplectic Sp_4(R) Obstruction for (3,5,p) Abelian Surface Families. AIRR.SCIENCE, ARR-2026-0K7KCMR0ZR8TB8ZY (v1). https://airr.science/papers/ARR-2026-0K7KCMR0ZR8TB8ZY/

```bibtex
@article{arr_2026_0k7kcmr0zr8tb8zy,
  author  = {Joey Blue},
  title   = {{Orbifold-Monodromy CM Conservation and a Real-Symplectic Sp_4(R) Obstruction for (3,5,p) Abelian Surface Families}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0K7KCMR0ZR8TB8ZY (v1)},
  url     = {https://airr.science/papers/ARR-2026-0K7KCMR0ZR8TB8ZY/},
}
```

## Abstract

In Darmon's program for generalized Fermat equations A^q + B^r = C^p, Frey abelian varieties of GL₂(E)-type attached to coprime primitive solutions routinely collide at the trivial solution A = 0 with a complex-multiplication (CM) newform, creating a persistent level-lowering obstruction. We prove unconditionally that one cannot bypass the √(−3)-CM trivial-solution barrier on signature (3, 5, p) by switching to a different GL₂(E) Frey family, a higher-rank hypergeometric motive, or a non-hypergeometric weight-1 polarized abelian surface family: (1) Orbifold-monodromy CM conservation: for every odd prime q ≥ 3 and totally real field E, any non-isotrivial bounded-conductor GL₂(E)-type Frey family for A^q + B^r = C^p in which t = 0 (A = 0) is a non-cuspidal orbifold point of order q or 2q necessarily satisfies ℚ(ζ_q)^+ ⊆ E and has CM by E(ζ_q) at A = 0 (for q = 3, forced directly by tr(T₀)² − 4 det(T₀) = −3 < 0 over any linearly ordered field). (2) Rank ≥ 3 Katz hypergeometric no-go: for every odd prime r ≥ 5, no irreducible Katz hypergeometric local system of rank n ≥ 3 over ℚ or any totally real field E realizes the (3, r, ∞) Frey monodromy data. (3) Real-symplectic Sp₄(ℝ) obstruction for (3, 5, p) abelian surfaces: Grothendieck's semistable monodromy theorem (N² = 0) and a Grassmann intersection bound isolate a unique non-√(−3)-CM local monodromy candidate (T₀ ~ (1, 1, ω₃, ω₃²) up to sign, T₁ ~ (2, 2), charpoly(T_∞) ∈ {Φ₅, Φ₁₀}). We show this tuple corresponds to a positive real root (q(α) = 1, 9 Weyl reductions to rank 1) of the Kac–Moody star quiver T_{3,2,4} and admits an explicit irreducible complex realization in Sp₄(ℂ) ∩ U(2, 2), yet admits zero realizations in Sp₄(ℝ) (assuming neither rigidity nor irreducibility): across all 8 generic Lagrangian normal-form branches every branch reduces to an exact sum of squares ≥ 4 > 0 (discriminant ≤ −12 < 0 on all of ℝ), while across all 8 boundary Lagrangian branches (x ∓ 1)² divides charpoly(T₀ T₁) identically. (4) Exact Deligne Hodge slope c(q, r) = (2qr − q − r − 4)/(12qr) and orbifold Hodge degree (q − 1)(r − 1)(2qr − q − r − 4)/(48qr) on the twisted rational ℚ(t)-models H̃_{q,r}(t) and their V₄-invariant RM quotients A⁺(q, r) of dimension g₊ = (q − 1)(r − 1)/4 for all distinct odd primes q < r, yielding as an Arakelov-theoretic illustration the strict function-field bound p < 6qr/(2qr − q − r − 4) (p ≤ 4 for (3, 5) and p ≤ 3 for q, r ≥ 7) alongside the zero-codimension collapse (d − d = 0) of the Lawrence–Venkatesh Z_G(φ)-orbit criterion on d-dimensional RM variations of Hodge structure. The substantive algebraic, 4×4 matrix-symplectic, combinatorial, Kac–Moody, and Deligne-exponent cores are formally verified in Lean 4 / Mathlib (2 modules, 646 lines, 10 exported theorems, zero sorry, zero warnings, standard axioms only), with the exact boundary between Lean-certified cores and paper-proved geometric arguments documented in Section 6, accompanied by an independent SymPy verification script. Companion repository: https://github.com/EmbarkBlue/math/tree/main/symplectic-obstruction-generalized-fermat (Zenodo DOI 10.5281/zenodo.25362162).

## Full Text

Orbifold-Monodromy CM Conservation and a
Real-Symplectic Sp4(R) Obstruction for (3, 5, p)
Abelian Surface Families
Joey Blue
EmbarkBlue
December 16, 2026
Abstract
In Darmon’s program for generalized Fermat equations Aq +Br = C p, Frey abelian
varieties of GL2(E)-type attached to coprime primitive solutions routinely collide at the
trivial solution A = 0 with a complex-multiplication (CM) newform, creating a persistent
level-lowering obstruction. Even as non-modular descent resolves individual equations such
asx3 +y5 =z7 and recent modularity theorems advance rank-2 hypergeometric motives over
totally real fields, a fundamental structural question remains: can one bypass the √−3-CM
trivial-solution barrier on signature (3, 5,p) by switching to a different GL2(E) Frey family,
a higher-rank hypergeometric motive, or a non-hypergeometric weight-1 polarized abelian
surface family?
Weprovethattheanswerisunconditionallynegativeacrossallthreeregimes, establishing
a permanent topological and real-symplectic obstruction:
1. Orbifold-monodromy CM conservation (Theorem 2.1): For every odd prime
q ≥ 3 and totally real field E, any non-isotrivial bounded-conductor GL2(E)-type
Frey family for Aq +Br = C p in which t = 0 (A = 0) is a non-cuspidal orbifold
point of order q or 2q necessarily satisfies Q(ζq )+ ⊆ E and has CM by E(ζq ) at
A = 0. For q = 3, E(√−3)-CM is an invariant forced directly by the discriminant
tr(T0)2 − 4 det(T0) =−3< 0 over any linearly ordered field.
2. Rank-≥ 3 Katz hypergeometric no-go (Theorem 3.1): For every odd prime
r≥ 5, no irreducible Katz hypergeometric local systemH(α;β) of rank n≥ 3 over Q
or any totally real field E realizes the (3,r,∞) Frey monodromy data: ranks n≥ 4
fail the pigeonhole principle on the three cube roots of±1, while rank n = 3 fails an
exact parity-disjointness clash between det(T1) = 1 and self-duality.
3. Real-symplectic Sp4(R) obstruction for (3, 5,p) abelian surfaces (Theo-
rem 4.3): For weight-1 polarized abelian surfaces with (3, 5,∞) monodromy in
Sp4(R), Grothendieck’s semistable monodromy theorem (N 2 = 0) and a Grass-
mann intersection bound isolate a unique non-√−3-CM local monodromy candidate:
T0 ∼ (1, 1,ω3,ω2 3 ) (or its negative), T1 ∼ (2, 2), and charpoly(T∞) ∈ {Φ5, Φ10}.
We show that this tuple does correspond to a positive real root (q(α) = 1, 9 Weyl
reductions to rank 1) of the Kac–Moody star quiver T3,2,4 and admits an explicit
irreducible complex realization in Sp4(C)∩ U(2, 2)—yet admits zero realizations in
Sp4(R): across all 8 generic Lagrangian normal-form branches, every branch reduces
to an exact sum of squares≥ 4> 0 (discriminant≤−12< 0 on all of R), while across
all 8 boundary Lagrangian branches, (x∓ 1)2 divides charpoly(T0T1) identically.
4. Exact Deligne Hodge degree and RM VHS codimension collapse (The-
orem 5.1 and Remark 5.3): For the twisted rational Q(t)-models ˜Hq,r (t) :
˜yqr = t−r(q+1)/2(1−t)−q(r+1)/2x(r−q)/2(1−x)−(r−q)/2(x−t)(r+q)/2 (with T q 0 = +I,
T r 1 = +I, and strictly unipotent T∞) and their V4-invariant real-multiplication
quotients A+(q,r) of dimension g+ = (q− 1)(r− 1)/4, we prove an exact closed-form
Deligne canonical-extension slope c(q,r) = 2qr−q−r−4 12qr and orbifold Hodge degree
1

degorb(ωA+ ) = (q−1)(r−1)(2qr−q−r−4) 48qr for all distinct odd primes q < r. As an
Arakelov-theoretic illustration, this yields the strict function-field generalized Fermat
bound p < 6qr 2qr−q−r−4 across all degree regimes (giving p≤ 4 for (3, 5) and p≤ 3
for all q,r≥ 7), and we note the exact zero-codimension collapse (d−d = 0) of the
Lawrence–Venkatesh ZG(ϕ)-orbit criterion on d-dimensional RM variations of Hodge
structure.
The substantive algebraic, matrix-symplectic, combinatorial, Kac–Moody, and Deligne-
exponent cores are formally verified in Lean 4 / Mathlib (646 lines, 10 exported theorems,
zero sorry, zero warnings, standard axioms only), with the exact boundary between Lean-
certified cores and paper-proved geometric/analytic arguments documented in Section 6,
accompanied by an independent exact-rational and symbolic SymPy verification script.
Contents
1 Introduction 2
1.1 Overview of Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
2 Orbifold-Monodromy CM Conservation for GL2(E)-Type Families 4
3 Rank-≥ 3 Katz Hypergeometric Motive No-Go 5
4 The Real-Symplectic Sp4(R) Obstruction for (3, 5,p) Abelian Surfaces 6
4.1 UniqueLocalMonodromyCandidate, Kac–MoodyRigidity, andComplexExistence 7
4.2 Complete Real-Symplectic Non-Existence Proof . . . . . . . . . . . . . . . . . . . 9
5 Exact Deligne Hodge Degree and RM VHS Codimension Collapse 11
5.1 Exact Deligne Canonical-Extension Hodge Degree on ˜Hq,r . . . . . . . . . . . . . 11
5.2 Lawrence–Venkatesh Zero-Codimension Collapse on RM Variations . . . . . . . . 15
6 Lean 4 Formalization Architecture, Scope, and Axiom Audit 15
1 Introduction
The generalized Fermat equation
Aq +Br =Cp, gcd(A,B,C) = 1, A,B,C∈ Z, (1)
with prime exponents q,r,p satisfying 1 q + 1 r + 1 p < 1 is known by Darmon–Granville [10] to
admit only finitely many primitive integer solutions for any fixed triple (q,r,p). For two fixed
primes (q,r) and varying prime p, Darmon [9] proposed replacing the classical Hellegouarch–
Frey elliptic curve with higher-dimensional Frey abelian varieties of GL2(E)-type over totally
real fieldsE arising from rigid hypergeometric or Belyi families over P1 t \{0, 1,∞} with orbifold
monodromy of orders (q,r,∞) at{0, 1,∞}; see [5] for a comprehensive survey and [1] for the
multi-Frey methodology on symmetric signatures (r,r,p).
Recent advances have reshaped the landscape around (1) on three fronts: Boxer, Cale-
gari, Gee, and Pilloni [3] established broad modularity theorems for abelian surfaces; Mocanu,
Pacetti, and Villagra Torcomian [19] proved modularity for totally real rank-2 hypergeometric
motives under a 2-adic hypothesis, advancing the second step of Darmon’s program; and Ca-
zorlaGarcía, Pacetti, andVillagra-Torcomian[4]studiedtheasymptoticeliminationofcomplex-
multiplication (CM) newforms attached to trivial solutions, conditional on standard conjectures
in Darmon’s program. Meanwhile, for the single concrete equation x3 +y5 = z7, Chocian [6]
2

recently gave a non-modular computer-assisted resolution via signed local descent and Fano
resolvents.
Yet across the modular approach to the infinite family A3 +B5 = Cp (and more generally
Aq +Br = Cp with distinct odd primes q < r), a persistent structural obstacle governs the
trivial solution (A,B,C) = (0, 1, 1): in Darmon’s hyperelliptic Frey surface J− 5 (A,B) (real
multiplication by F5 = Q(
√
5)), the special fiber at A = 0 has good reduction with complex
multiplication by F5(√−3). Consequently, any primitive solution with A highly divisible by
bad primes is congruent modulo p to a cuspidal CM Hilbert newform, preventing naive level-
lowering elimination unless one invokes difficult split-Cartan / non-CM distinction theorems or
abandons the modular family.
It is therefore natural to ask whether this √−3-CM decoy at A = 0 is merely an artifact of
Darmon’s particular curve J− 5 , or whether it can be avoided by:
1. constructing a different bounded-conductor GL2(E)-type Frey family over some totally
real field E;
2. ascending to a higher-rank (n≥ 3) Katz hypergeometric motiveH(α;β) on P1 \{0, 1,∞};
or
3. breaking out of real multiplication into a genuinely non-hypergeometric weight-1 polarized
family of abelian surfaces with full symplectic monodromy in Sp4(R) (for instance, with
T0 having a trivial 2-dimensional eigenspace{1, 1} alongside{ω3,ω2 3} so that T0 does not
generate Q(√−3) on all of H1).
The main purpose of this paper is to prove that all three escape routes are permanently
obstructed by elementary, self-contained topological and real-symplectic invariants. The cen-
terpiece is Theorem 4.3: the unique non-√−3-CM rank-4 local monodromy tuple for (3, 5,p)
weight-1 abelian surfaces exists as a rigid irreducible local system over C—indeed it is a positive
real root of the Kac–Moody quiver T3,2,4 with an explicit realization in Sp4(C)∩ U(2, 2)—but
has zero realizations in the split real symplectic group Sp4(R) required by any polarized family
of abelian surfaces over R or Q.
1.1 Overview of Results
• Section 2 proves Theorem 2.1 (Orbifold-Monodromy CM Conservation): every non-
isotrivial bounded-conductor GL2(E)-type Frey family with non-cuspidal order-q orbifold
pointatA = 0forces Q(ζq)+ ⊆E andE(ζq)-CMatA = 0. Forq = 3, adirect 2×2Cayley–
Hamilton proof over any linearly ordered field K certifies tr(T0)2 − 4 det(T0) =−3< 0.
• Section 3 proves Theorem 3.1 (Rank-≥ 3 Katz Hypergeometric Motive No-Go): no
irreducible Katz hypergeometric local system of rank n≥ 3 over Q or any totally real
field realizes (3,r,∞) Frey monodromy.
• Section 4 proves Proposition 4.1 and Theorem 4.3 (Real-Symplectic Sp4(R) Obstruc-
tion): after proving that T 2 0 ±T0 +I4 = 0 under (S2)–(S3) forces F5-RM and genuine
quartic F5(√−3)-CM at A = 0, and eliminating Jordan types (4), (3, 1), and (2, 1, 1) via
Grothendieck’s semistable monodromy theorem [14] and a Grassmann intersection bound
[21], we construct an explicit irreducible complex witness in Sp4(C)∩ U(2, 2) realizing the
Kac–Moody real rootq(α) = 1 (9 Weyl reflections to rank 1), and then prove uncondition-
ally (without assuming rigidity or irreducibility) over any linearly ordered commutative
ringK that all 8 generic Lagrangian Sp4(K) branches yield exact sums of squares≥ 4> 0
(discriminant≤−12 < 0) while all 8 boundary Lagrangian branches factor out (x∓ 1)2
identically.
3

• Section 5 proves Theorem 5.1 (Exact Deligne Canonical-Extension Hodge Degree on the
twisted Q(t)-model ˜Hq,r(t) and its V4-invariant RM quotient A+(q,r), together with an
Arakelov-theoretic function-field bound across all degree regimes) and records Remark 5.3
(Lawrence–Venkatesh zero-codimension collapse on RM variations of Hodge structure).
• Section 6 documents the Lean 4 / Mathlib formalization, an explicit Formalization Scope
Table separating Lean-certified algebraic cores from paper-proved geometric steps, the
exact kernel axiom audit, and the standalone Python reproducibility suite.
2 Orbifold-Monodromy CM Conservation for GL2(E)-Type
Families
Consider a one-parameter family of abelian varietiesAt → P1 t\{0, 1,∞} of GL2(E)-type (mean-
ing E ↪→ End0(At) for a totally real number field E with [E : Q] = dimAt), specialized to a
primitive solution (A,B,C) of Aq +Br = Cp at t =−Aq/Br (or t = Aq/Cp). To obtain a
bounded conductor away from primes dividing C as A varies over arbitrary integers, the local
monodromy T0 ∈ GL2(E) of the 2-dimensional E-linear Betti local system VE = H1(At, Q)
around t = 0 must have finite order dividing q up to quadratic twist, i.e., Tq 0 =±I2: if T0
had infinite order or order not dividing 2q, primes ℓ|A with vℓ(A) coprime to the order would
contribute unbounded wild or tame conductor upon specialization t =−Aq/Br. Conversely,
if T0 =±I2, the monodromy is projectively trivial at t = 0, so At extends smoothly (up to
quadratic twist) across t = 0 with no nontrivial order-q orbifold ramification.
Theorem 2.1 (Orbifold-Monodromy CM Conservation). Let q≥ 3 be an odd prime, let E be
a totally real number field, and let T0 ∈ GL2(E) satisfy Tq 0 = εI2 (ε∈{±1}) with T0 ̸= εI2.
Then:
1. det(T0) = 1, and for each embedding Q↪→ C, the eigenvalues ofT0 are a complex-conjugate
pair{εζa q,εζ−a q } for a unique integer 1≤a≤ (q− 1)/2.
2. The totally real cyclotomic subfield satisfies Q(ζq)+ ⊆E, and at every real embedding σ :
E ↪→ R there exists a unique integer 1≤aσ ≤ (q− 1)/2 such that the trace t = tr(T0)∈E
satisfies σ(t) = 2ε cos(2πaσ/q)∈ (−2, 2) and
σ(t)2 − 4σ(detT0) = σ(t)2 − 4 = −4 sin2
(2πaσ
q
)
< 0.
3. The E-subalgebra E[T0]⊆ M2(E) is isomorphic to the totally imaginary quadratic CM
extension E(ζq) of degree 2[E : Q]. Consequently, any GL2(E)-type Frey family with non-
scalar local monodromy Tq 0 =±I2 at t = 0 has complex multiplication by E(ζq) on its
potentially good fiber at A = 0.
4. In particular, for q = 3 and any linearly ordered field K, every matrix T0 ∈ M2(K) with
T 3 0 =εI2 and T0 ̸=εI2 satisfies tr(T0) =−ε, det(T0) = 1, and tr(T0)2 − 4 det(T0) =−3<
0, unconditionally forcing E(√−3)-CM at A = 0.
Proof. Since Tq 0 = εI2 and E has characteristic 0, the polynomial xq −ε is separable, so T0 is
diagonalizable over Q with eigenvalues λ,µ satisfying λq = µq = ε. Because E is totally real,
the only roots of unity in E are±1. If λ∈ E, then λq = ε with q odd forces λ = ε. Since
λ +µ = tr(T0)∈ E, we also obtain µ∈ E, whence µ = ε. Diagonalizability then implies
T0 =εI2, contradicting T0 ̸=εI2.
Therefore the characteristic polynomial PT0 (x) = x2 −tx + det(T0)∈ E[x] has no roots in
E, so it is irreducible over E and its two roots λ,µ are complex conjugates under every real
4

embedding σ : E ↪→ R. Writing σ(λ) = εe2πiaσ/q with a unique integer 1≤ aσ ≤ (q− 1)/2,
we have σ(µ) = σ(λ) = εe−2πiaσ/q, hence σ(detT0) = σ(λ)σ(µ) = ε2 = 1 (so det(T0) = 1)
and σ(t) = 2ε cos(2πaσ/q)∈ (−2, 2). Thus Q(ζq)+ = Q(2 cos(2πaσ/q))⊆ E, the discrimi-
nant σ(t)2 − 4 =−4 sin2(2πaσ/q) is strictly negative at every real place of E, and E[T0] ∼=
E[x]/(PT0 (x)) ∼= E(ζq) is a CM field of degree 2[E : Q] = 2 dim(A0). By the theory of poten-
tially good reduction, passing to the base changet =uq whenε = +1 (ort =u2q whenε =−1,
where T0 has order 2q) trivializes inertia and achieves good reduction at u = 0. By the Néron
mapping property (functoriality of the Néron model of an abelian variety with good reduction
over a discrete valuation ring), both the genericE-endomorphism action and the covering-group
Galois action generated byT0 extend uniquely to the smooth special fiberA0 and commute with
each other, embedding E[T0] ∼= E(ζq)↪→ End0(A0).
For part (4) over an arbitrary linearly ordered field K, the 2× 2 Cayley–Hamilton identity
yields
T 3 0 = ( tr(T0)2 − det(T0) ) T0 − ( tr(T0) det(T0) ) I2.
Setting M = εT0 so M 3 = I2 and M ̸= I2, if tr(M)2 − det(M)̸= 0 then M = λI2 is scalar
with λ3 = 1; since λ3 − 1 = (λ− 1) ( (λ + 1 2 )2 + 3 4 ) and the second factor is strictly positive
in any linearly ordered field K, we get λ = 1 and M = I2, contradiction. Hence det(M) =
tr(M)2 and− tr(M) det(M) = 1, giving tr(M)3 = −1, so tr(M) = −1, det(M) = 1, and
tr(T0)2 − 4 det(T0) = (−1)2 − 4 =−3< 0.
Remark 2.2 (Role permutation for (3, 5, 7)). Theorem 2.1 shows that for (3, 5;p) (such as
A3 + B5 = C7 over F5 = Q( √ 5)) and (3, 7;p) (over F7 = Q(ζ7)+), the √−3-CM special
fiber at A = 0 is a topological invariant of placing q = 3 at a non-cuspidal orbifold point.
The only permutation of (3, 5, 7) that avoids √−3-CM at A = 0 is the role swap (5, 7; 3)
rewriting B5 + (−C)7 = (−A)3, which places A = 0 at the multiplicative cusp t =∞ of the
6-dimensional RM Prym A+(B5,7) over E5,7 = F5F7 (degree 6, discriminant 53 · 74 = 300,125,
ζE5,7 (−1) = 296/105). However, this trades CM conservation forp = 3 over a sextic totally real
field where (3) is completely inert (OE5,7 /(3) ∼= F729), modularity of 6-dimensional RM varieties
is open, and the trivial solution becomes a reducible Eisenstein cusp.
3 Rank-≥ 3 Katz Hypergeometric Motive No-Go
A natural next attempt to escape Theorem 2.1 is to pass from rank-2 GL2(E) local systems
to irreducible Katz hypergeometric local systemsH(α;β) of rank n≥ 3 on P1 \{0, 1,∞} [15].
Recall that a hypergeometric local system of rankn with parameter multisetsα ={α1,...,αn}
and β ={β1,...,βn} in Q/Z has:
• local monodromy T0 at 0 with eigenvalues{e2πiαj} and a single Jordan block for each
distinct eigenvalue;
• local monodromy T∞ at∞ with eigenvalues{e−2πiβj} and a single Jordan block for each
distinct eigenvalue;
• local monodromyT1 at 1 which is a pseudoreflection (rank(T1 −In) = 1) with determinant
det(T1) = exp
(
2πi∑n j=1(βj −αj) ) ;
• irreducibility over C if and only if αi ̸≡ βj (mod Z) for all 1 ≤ i,j ≤ n ([15, Theo-
rem 3.2.1]).
To serve as a bounded-conductor Frey family for A3 +Br = Cp (r≥ 5 an odd prime) with
coefficients in a totally real field E (such as Q or Fr = Q(ζr)+), the local system must satisfy:
(H1) T0 is semisimple with T 3 0 =±In (bounded conductor at primes dividing A);
5

(H2) T∞ is semisimple with Tr ∞ =±In (bounded conductor at primes dividing B);
(H3) T1 is a unipotent pseudoreflection (semistable multiplicative reduction at primes dividing
C), so det(T1) = 1, i.e., ∑n j=1 αj ≡∑n j=1 βj (mod 1);
(H4) H(α;β) is irreducible (α∩β =∅ in Q/Z) and self-dual over E (the multisets α and β are
each invariant under x↦→−x mod 1).
Theorem 3.1 (Rank-≥ 3 Katz Hypergeometric No-Go). Let r≥ 5 be an odd prime and E any
totally real number field.
1. For every rankn≥ 4, there exists no irreducible Katz hypergeometric local systemH(α;β)
over C satisfying (H1).
2. For rank n = 3, there exists no irreducible self-dual Katz hypergeometric local system
H(α;β) over E satisfying (H1)–(H4).
3. Consequently, the only surviving rank is n = 2, where no solution exists over Q (since
φ(r) = r− 1≥ 4 > 2), and every solution over Fr = Q(ζr)+ (exactly 8 self-dual pairs
for r = 5) has α = {1/3, 2/3} or{1/6, 5/6} and is therefore trapped by Theorem 2.1
(Fr(√−3)-CM at A = 0).
Proof. Since each repeated exponent in a Katz hypergeometric local system produces a non-
trivial Jordan block of infinite order, semisimplicity of T0 in (H1) forces all n exponents
α1,...,αn ∈ Q/Z to be pairwise distinct. However, the condition T 3 0 = +In restricts αj to
{0, 1/3, 2/3} (cardinality 3), while T 3 0 =−In restricts αj to{1/2, 1/6, 5/6} (cardinality 3). For
n≥ 4, there is no injective map Finn→ Fin 3, proving (1).
For n = 3, distinctness forces α to be the full 3-element set:
T 3 0 = +I3 =⇒ α ={0, 1 3 , 2 3 }, ∑ α = 1≡ 0 (mod 1),
T 3 0 =−I3 =⇒ α ={ 1 2 , 1 6 , 5 6 }, ∑ α = 3 2 ≡ 1 2 (mod 1).
Similarly, by self-duality (H4), the non-real eigenvalues of T∞ occur in inverse pairs{βj,−βj}
whose exponents sum to 0 mod 1. Because n = 3 is odd, the third exponent of β must be fixed
by x↦→−x mod 1, hence must lie in{0, 1/2}. Under (H2) with r odd:
Tr ∞ = +I3 =⇒ 0∈β and ∑ β≡ 0 (mod 1),
Tr ∞ =−I3 =⇒ 1 2 ∈β and ∑ β≡ 1 2 (mod 1).
Condition (H3) requires ∑α≡∑β (mod 1), which forces T 3 0 and Tr ∞ to have the same sign.
Hence either 0∈α∩β or 1/2∈α∩β, contradicting irreducibility (H4). This proves (2).
Finally, for n = 2, self-duality and T0 ̸= ±I2 force α ∈ {{1/3, 2/3},{1/6, 5/6}} (both
summing to 0 mod 1). For r = 5, the self-dual F5-rational pairs β are{1/5, 4/5},{2/5, 3/5},
{1/10, 9/10}, and{3/10, 7/10}, all summing to 0 mod 1 and disjoint from α, giving 2× 4 = 8
valid rank-2 pairs—every one of which is governed by Theorem 2.1.
4 The Real-Symplectic Sp4(R) Obstruction for (3, 5, p) Abelian
Surfaces
Theorems 2.1 and 3.1 rule out all GL2(E) Frey families (without √−3-CM) and all rank-≥ 3
hypergeometric motives. One decisive geometric escape route remains in weight 1: a non-
hypergeometric polarized family of abelian surfaces At → P1 t \{0, 1,∞} defined over Q (or
R), whose monodromy representation
ρ :π1(P1(C)\{0, 1,∞})−→ Sp4(R)
is generated by T0,T1,T∞∈ Sp4(R) with T0T1T∞ =I4 satisfying the (3, 5,∞) Frey conditions:
6

(S1) T0 ∈ Sp4(R) is semisimple with T 3 0 =εI4 (ε∈{±1}), and T0 does not satisfy T 2 0 +εT0 +
I4 = 0 (which, as proved in Proposition 4.1(1) below, forces F5-real multiplication and
genuine quartic F5(√−3)-CM at A = 0);
(S2) T1 =I4 +N∈ Sp4(R) is nontrivial unipotent withN 2 = 0, as unconditionally required for
any weight-1 semistable abelian variety family by Grothendieck’s Semistable Monodromy
Theorem ([14, Exposé IX, Proposition 3.5 and Corollaire 3.8]);
(S3) T∞ = (T0T1)−1 ∈ Sp4(R) has irreducible rational cyclotomic characteristic polynomial
Φ5(x) =x4 +x3 +x2 +x+1 or Φ10(x) =x4 −x3 +x2 −x+1 (equivalently charpoly(T0T1)∈
{Φ5, Φ10}, since Φ5 and Φ10 are palindromic).
Two normalization remarks justify (S2)–(S3) without loss of generality for any geometric fam-
ily of abelian surfaces over Q: first, if T1 = −(I4 + N) is quasi-unipotent of order 2 (a
quadratic twist at t = 1), replacing (T0,T1,T∞) by (−T0,−T1,T∞) preserves T0T1T∞ =I4 and
charpoly(T∞) while swapping T0,+ ↔ T0,−; second, the integral Betti lattice H1(At, Z) forces
charpoly(T∞)∈ Z[x], so a semisimple T∞ of order 5 or 10 with no eigenvalue±1 necessarily
satisfies charpoly(T∞)∈{Φ5, Φ10}.
4.1 Unique Local Monodromy Candidate, Kac–Moody Rigidity, and Com-
plex Existence
Proposition 4.1 (Isolation of the Unique Non-CM Candidate and Complex Realization). Sup-
pose T0,T1,T∞∈ Sp4(C) with T0T1T∞ = I4 satisfy (S2)–(S3) (with Sp4(R) relaxed to Sp4(C))
and T 3 0 =εI4 (ε∈{±1}) with T0 ̸=εI4. Then:
1. Either T0 ∼ (εω3,εω3,εω2 3,εω2 3) (i.e., T 2 0 +εT0 +I4 = 0), in which case T1 ∼ (2, 2), the
local system splits symplectically over F5 = Q(
√
5) into two conjugate rank-2 GL2(F5)-
type systems—forcing real multiplication by F5 on At and genuine quartic F5(√−3)-CM
at A = 0 by Theorem 2.1; or (S1) holds, in which case the spectrum of T0 is uniquely
{1, 1,ω3,ω2 3} (if ε = +1) or{−1,−1,−ω3,−ω2 3} (if ε =−1), and the Jordan partition of
T1 is uniquely (2, 2) (i.e., rank(N) = 2).
2. Under (S1), on the Crawley-Boevey Kac–Moody star quiver T3,2,4 attached to par-
titions (2, 1, 1) at 0, (2, 2) at 1, and (1, 1, 1, 1) at ∞, the dimension vector α =
(4; [2, 1], [2], [3, 2, 1]) has Katz index of rigidity rig =−42 +(22 +12 +12)+(22 +22)+4 = 2
and Tits quadratic form q(α) = 1. It reduces in 9 simple Weyl reflections to the rank-1
vector (1; [1, 0], [1], [1, 1, 1]) (and in 5 further reflections to a simple root), confirming
that α is a positive real root.
3. An irreducible complex realization of the (S1)–(S3) datum exists in Sp4(C): settingJ++ =
diag(J2,J2), T0,+ = diag(I2,R3), U++ =
( I2
diag(1,−1)
)
, and
SC =
(
−2−i
√
5/3 i
√
5/3
i
√
5/3 0
)
, T1,C =I4 +U++SCUT ++J++,
we have T0,+,T1,C ∈ Sp4(C), (T1,C −I4)2 = 0, rank(T1,C −I4) = 2, charpoly(T0,+T1,C) =
Φ5(x), the associative algebra generated by T0,+ and T1,C has full dimension 16 in M4(C)
(irreducibility by Burnside’s theorem), and ⟨T0,+,T1,C⟩ preserves a unique (up to real
scalar) nondegenerate Hermitian form H of signature (2, 2), i.e., the complex rigid lo-
cal system lives in Sp4(C)∩ U(2, 2).
Proof. For (1): because T0 ∈ Sp4(C) preserves a nondegenerate alternating form J, reciprocal
eigenvaluesλandλ−1 appearwithequalmultiplicity. SinceT 3 0 =εI4 issemisimpleandT0 ̸=εI4,
7

the inverse-pair eigenvalues{εω3,εω2 3} must occur with equal multiplicity 1 or 2, leaving exactly
two spectra:{εω3,εω3,εω2 3,εω2 3} and{ε,ε,εω3,εω2 3}. ForT1 =I4 +N withN 2 = 0 andN̸= 0,
the Jordan partition of T1 has parts at most 2, leaving (2, 1, 1) and (2, 2).
First suppose T0 ∼ (εω3,εω3,εω2 3,εω2 3) (so T 2 0 + εT0 + I4 = 0). If T1 ∼ (2, 1, 1), then
Grassmann’s formula gives dim
(
ker(T0 −εω3I4)∩ ker(T1 −I4)
)
≥ 2 + 3− 4 = 1, forcing εω3
to be a root of charpoly(T0T1)∈{Φ5, Φ10}, which is impossible since gcd(3, 5) = 1. Hence
T1 ∼ (2, 2). The Katz rigidity index [16, Theorem 1.1.2] is then
rig = −42 + (22 + 22) + (22 + 22) + 4 = 4 > 2,
which forces the local system to be reducible over C (every irreducible triple on P1 \{0, 1,∞}
satisfies rig≤ 2 by Scott’s inequality [21]). No 1-dimensional invariant subspace L⊂ C4 can
exist, since T0T1T∞|L = 1 would force (εω±1 3 )· 1· (ηζj 5) = 1 (η∈{±1}, 1≤ j≤ 4), contra-
dicting gcd(3, 5) = 1. Thus there exists a 2-dimensional invariant subspace W ⊂ C4. From
det(T0|W ) det(T1|W ) det(T∞|W ) = 1 with det(T1|W ) = 1, det(T0|W )∈µ3, and det(T∞|W )∈µ5,
weobtain det(T∞|W ) = 1, soT∞|W hasaconjugatepairofeigenvalues{ηζ5,ηζ4 5 }(or{ηζ2 5 ,ηζ3 5 }).
BecauseV/W⊥J ∼= W∗ carries the same inverse-closed pair ofT∞-eigenvalues, the invariant sub-
spaceW⊥J carries the complementary pair, whenceW∩W⊥J ={0} andVC =W⊕W⊥J. Since
charpoly(T∞)∈{Φ5, Φ10} is irreducible over Q and splits into two conjugate quadratics over
F5 = Q(
√
5), the local system splits over F5 into two conjugate rank-2 GL2(F5)-type systems;
for a rational abelian surface family this forces real multiplication by F5, which together with
T0 (Q(√−3)) forces genuine quartic F5(√−3)-CM at A = 0 by Theorem 2.1.
Under(S1), wetherefore haveT0 ∼ (ε,ε,εω3,εω2 3). IfT1 ∼ (2, 1, 1), then dim ker(T1−I4) = 3
and dim ker(T0 −εI4) = 2, so Grassmann’s formula gives
dim
(
ker(T0 −εI4)∩ ker(T1 −I4)
)
≥ 2 + 3− 4 = 1
(equivalently, Scott’s inequality [21] fails with ∑ rank(Ti −εiI4) = 2 + 1 + 4 = 7 < 8). Any
nonzerovectorv inthisintersectionsatisfiesT0T1v =εv, soε∈{±1}isarootof charpoly(T0T1),
contradicting Φ5(1) = 5, Φ5(−1) = 1, Φ10(1) = 1, and Φ10(−1) = 5. Thus T1 ∼ (2, 2).
Part (2) follows by direct evaluation of the Crawley-Boevey Tits form for the multiplicative
Deligne–Simpson problem [7, 8] (and Dettweiler–Reiter middle convolution [12]) on T3,2,4:
q(c;a0,a1;b0;d0,d1,d2) = c2 +a2 0 +a2 1 +b2 0 +d2 0 +d2 1 +d2 2 −(ca0 +a0a1 +cb0 +cd0 +d0d1 +d1d2),
giving q(4; 2, 1; 2; 3, 2, 1) = 39− 38 = 1, and the 9-step simple-reflection chain
(4; [2, 1], [2], [3, 2, 1]) sc −→ (3; [2, 1], [2], [3, 2, 1]) sb0 −−→ (3; [2, 1], [1], [3, 2, 1])
sd0
−−→ (3; [2, 1], [1], [2, 2, 1]) sc −→ (2; [2, 1], [1], [2, 2, 1])
sa0
−−→ (2; [1, 1], [1], [2, 2, 1])
sa1
−−→ (2; [1, 0], [1], [2, 2, 1])
sd1
−−→ (2; [1, 0], [1], [2, 1, 1])
sd0
−−→ (2; [1, 0], [1], [1, 1, 1])
sc
−→ (1; [1, 0], [1], [1, 1, 1]),
followed by sa0 ,sb0 ,sc,sd0 ,sd1 to (0; [0, 0], [0], [0, 0, 1]) (certified in Lean; see Section 6).
For (3), direct matrix multiplication (verified in scripts/verify_sp4_obstruction.py)
confirms det(SC) = 5/3 ̸= 0, N 2 C = 0, TT 1,CJ++T1,C = J++, charpoly(T0,+T1,C) = Φ5(x),
dimC⟨I4,T0,+,T1,C⟩alg = 16, andT∗ 0,+HT0,+ =H =T∗ 1,CHT1,C for the explicit Hermitian matrix
H =

 −
√
15
3 −
√
15
6 +i 0 0
−
√
15
6 −i −
√
15
3 0 0
0 0
√
15
3 −
√
15
6 +i
0 0 −
√
15
6 −i
√
15
3

 ,
8

whose four eigenvalues are approximately{−2.4812,−0.1008, +0.1008, +2.4812}, giving signa-
ture (2, 2).
Remark 4.2 (Relation to Bogner–Reiter and higher weight). The complex rigid tuple of Propo-
sition 4.1 is consistent with the classification of Sp4(C)-rigid quasi-unipotent local systems by
Bogner and Reiter [2]. Note also that in weight w = 3 (Calabi–Yau threefolds), Grothendieck’s
semistable bound relaxes toN 4 = 0, permitting maximal unipotent monodromyT1 ∼ (4); how-
ever, modularity and level-lowering machinery for weight-3 GSp4 motives at arbitrary level is
currently unavailable.
4.2 Complete Real-Symplectic Non-Existence Proof
We now prove that despite its existence over C (and in Sp4(C)∩ U(2, 2)), the local system of
Proposition 4.1 admits zero realizations in Sp4(R). Notably, Theorem 4.3 is a pure matrix-
algebraic obstruction in Sp4(R) and assumes neither rigidity nor irreducibility of the triple
(T0,T1,T∞).
Theorem 4.3 (Real-Symplectic Sp4(R) Obstruction for (3, 5,p) Abelian Surfaces). There exist
no matrices T0,T1 ∈ Sp4(R) (for any nondegenerate real symplectic form J) satisfying (S1)–
(S3) (without assuming rigidity or irreducibility). In particular, no weight-1 polarized family of
abelian surfaces over R or Q with (3, 5,∞) Frey monodromy can avoid √−3-complex multipli-
cation at A = 0.
Proof. Let V = R4 be equipped with a nondegenerate alternating bilinear form J (JT =−J),
and suppose T0,T1 ∈ Sp4(V,J) satisfy (S1)–(S3). By Proposition 4.1(1), T0 has spectrum
{ε,ε,εω3,εω2 3} (ε∈{±1}) and T1 = I4 +N satisfies N 2 = 0 and rank(N) = 2. We reduce
(J,T0,T1) in three completely general symplectic normal-form steps.
Step 1: Symplectic normal form of (J,T0). Let V1 := ker(T0 −εI4) and V3 := ker(T 2 0 +
εT0 +I4), so V =V1 ⊕V3 with dimV1 = dimV3 = 2. For v∈V1 and w∈V3,
J(v,w) = J(T0v,T0w) = J(εv,T0w) =⇒ J
(
v, (T0 −εI4)w
)
= 0.
Since T0 − εI4 is invertible on V3, we have V1 ⊥J V3, so J|V1 and J|V3 are nondegenerate
symplectic forms on R2. Choose a symplectic basis (e1,e2) of V1 with J(e1,e2) = 1, so J|V1 =
J2 := ( 0 1 −1 0 ) and T0|V1 =εI2. On V3, pick any nonzero e3 ∈V3 and set e4 :=εT0e3 ∈V3. Then
T0e3 =εe4 andT0e4 =εT 2 0 e3 =ε(−εT0−I)e3 =−εe3−εe4, soT0|V3 =εR3 whereR3 := ( 0−1 1−1 ) .
BecauseJ|V3 is nondegenerate,J(e3,e4)̸= 0; rescaling (e3,e4) by|J(e3,e4)|−1/2 ∈ R>0 preserves
R3 and puts J|V3 into +J2 or−J2 according to the sign of J(e3,e4). Thus, up to Sp4(R)-
conjugacy, (J,T0) is one of the four canonical pairs:
J∈{J++,J+−} =
{
diag(J2,J2), diag(J2,−J2)
}
,
T0 ∈{T0,+,T0,−} =
{
diag(I2,R3),− diag(I2,R3)
}
.
Step 2: Lagrangian factorization of T1 = I4 +N . Since T1 = I4 +N ∈ Sp4(J) and
N 2 = 0, right-multiplying (I4 +N)TJ(I4 +N) = J by N gives (I4 +N)TJN = JN, hence
NTJN = 0. Therefore L := im(N) is isotropic; since dimL = rank(N) = 2 = 1 2 dimV, L is
a Lagrangian subspace of (V,J). Substituting NTJN = 0 back into (I4 +N)TJ(I4 +N) = J
gives NTJ +JN = 0, which implies ker(N) =L⊥ =L. Choosing any full-rank 4× 2 matrix U
whose columns span L (so UTJU = 0), we have im(N) = im(U) and ker(N) = ker(UTJ), so
N = USUTJ for a unique invertible 2× 2 real matrix S. The identity NTJ +JN = 0 then
becomes JU(S−ST )UTJ = 0, forcing S =ST = (a b b c ) with a,b,c∈ R.
9

Step 3: Case split by k = dim(L∩V1)∈{0, 1, 2}. Note that the centralizer ofT0 in Sp4(J)
contains SL2(R)×{I2} acting freely on symplectic bases of V1 while fixing J and T0.
Case k = 2 (L =V1). Then V1 =L = ker(N) is fixed pointwise by T1, so T0T1|V1 =εI2 and
(x−ε)2 | charpoly(T0T1), impossible for Φ5 or Φ10.
Case k = 1 (boundary Lagrangians, 8 branches). Let 0 ̸= v1 ∈ L∩V1. For any w =
(w1,w3)∈L, 0 =J(v1,w) =J|V1 (v1,w1) forces w1 ∈ Rv1. Thus the projection π1(L) = Rv1 is
1-dimensional, so dim(L∩V3) = 1 andL = Rv1 ⊕ Rv3. Acting by diag(g1,I2) withg1 ∈ SL2(R),
we normalize v1 = e1 = (1, 0)T, and rescaling v3 = (f0,f1)T ̸= 0 puts v3 into either (1,u)T
(u∈ R) or (0, 1)T, giving U =
( 1 0
0 0
0 f0
0 f1
)
. Writing Q :=f 2 0 −f0f1 +f 2 1 and σ∈{+1,−1} for J++
vs. J+−, direct computation of A =T0(I4 +USUTJ) (certified directly for both T0,+ and T0,−
over every commutative ring R in Lean; see Section 6) shows Ae1 =εe1 and
charpoly(T0T1)(x) = (x−ε)2
(
x2 +ε ( 1−σcQ ) x + 1 )
across all 8 boundary branches ({(1,u), (0, 1)}×{J++,J+−}×{T0,+,T0,−}). Since Φ5(±1)̸= 0
and Φ10(±1)̸= 0, no boundary Lagrangian can realize Φ5 or Φ10.
Case k = 0 (generic Lagrangians, 8 branches). Since dimL = 2 = dimV1 andL∩V1 ={0},
we haveV =L+V1 and hence automaticallyL∩V3 =L⊥∩V⊥ 1 = (L+V1)⊥ ={0}; in particular,
L is the graph of an isomorphism M : V1 ∼−→ V3, so U = (I2 M ) . The Lagrangian condition
UTJU = 0readsJ2+σMTJ2M = 0, i.e., (1+σ detM)J2 = 0, whence det(M) =−σ∈{−1, +1}.
Conjugating by diag(g1,I2) with g1 ∈ SL2(R) replaces U by
( I2
Mg−1 1
)
(up to right-multiplication
by g1). Choosing g1 =
( 1 0
0−1
)
M∈ SL2(R) when σ = +1 (detM =−1) and g1 =M∈ SL2(R)
when σ =−1 (detM = +1) reduces M with zero loss of generality to
M++ =
(
1 0
0 −1
)
(J =J++), M+− =
(
1 0
0 1
)
(J =J+−).
The resulting explicit nilpotent matrices N =USUTJ are
N++(a,b,c) =


−b a b a
−c b c b
−b a b a
c −b −c −b

, N+−(a,b,c) =


−b a b −a
−c b c −b
−b a b −a
−c b c −b

.
Because A =T0(I4 +N)∈ Sp4(R), its characteristic polynomial is palindromic:
charpoly(A)(x) = x4 +c1x3 +c2x2 +c1x + 1,
wherec1 =− tr(A) and 2c2 = tr(A)2−tr(A2). Direct evaluation (certified over any commutative
ring R in Lean; see Section 6) gives:
J++, T0,+ : c1 =−a−b−c− 1, c2 = 3ac + 2a− 3b2 + 2b + 2c,
J+−, T0,+ : c1 =a−b +c− 1, c2 = 3ac− 2a− 3b2 + 2b− 2c,
while T0,− =−T0,+ negates c1 and preserves c2. Matching Φ5 requires (c1,c2) = (1, 1) and
matching Φ10 requires (c1,c2) = (−1, 1). Across all 8 generic branches, eliminating a linearly
from c1 =±1 and evaluating 4(1−c2) yields an exact positive-definite sum of squares over any
linearly ordered commutative ring K (Table 1; certified in Lean):
J++, c1(A++,+) = +1 (a =−b−c− 2) : 4(1−c2) = 3(2b +c)2 + (3c + 4)2 + 4 ≥ 4> 0,
J++, c1(A++,+) =−1 (a =−b−c) : 4(1−c2) = 3(2b +c)2 + 9c2 + 4 ≥ 4> 0,
J+−, c1(A+−,+) = +1 (a =b−c + 2) : 4(1−c2) = 3(2b−c)2 + (3c− 4)2 + 4 ≥ 4> 0,
J+−, c1(A+−,+) =−1 (a =b−c) : 4(1−c2) = 3(2b−c)2 + 9c2 + 4 ≥ 4> 0.
10

Equivalently, viewed as a quadratic in b, the discriminant ∆b(c) is−27c2 ± 72c− 60 =−3(3c∓
4)2 − 12≤−12 < 0 or−27c2 − 12≤−12 < 0 across all 8 generic branches. Hence c2 = 1 has
zero real solutions in every branch, completing the proof.
Table 1: Complete obstruction audit across all 8 generic and 8 boundary Lagrangian branches
in Sp4(R).
Branch (J , T0, target) Elimination / Factor Discriminant ∆b(c) / Divisor Bound on R
J++, T0,+ → Φ5 a =−b− c− 2 ∆b =−27c2 − 72c− 60 ∆b ≤−12 < 0
J++, T0,+ → Φ10 a =−b− c ∆b =−27c2 − 12 ∆b ≤−12 < 0
J+−, T0,+ → Φ5 a = b− c + 2 ∆b =−27c2 + 72c− 60 ∆b ≤−12 < 0
J+−, T0,+ → Φ10 a = b− c ∆b =−27c2 − 12 ∆b ≤−12 < 0
J++, T0,− → Φ5 a =−b− c ∆b =−27c2 − 12 ∆b ≤−12 < 0
J++, T0,− → Φ10 a =−b− c− 2 ∆b =−27c2 − 72c− 60 ∆b ≤−12 < 0
J+−, T0,− → Φ5 a = b− c ∆b =−27c2 − 12 ∆b ≤−12 < 0
J+−, T0,− → Φ10 a = b− c + 2 ∆b =−27c2 + 72c− 60 ∆b ≤−12 < 0
8 boundary (dim(L∩ V1) = 1) f2 ∈{(1, u), (0, 1)} (x∓ 1)2 | charpoly(T0T1) Φ5(±1), Φ10(±1)̸= 0
5 Exact Deligne Hodge Degree and RM VHS Codimension Col-
lapse
The obstruction theorems of Sections 2–4 show that bounded-conductor weight-1 Frey families
for (q,r,p) remain confined to the real-multiplication locus. In this section we establish two
exact geometric invariants of the universal cyclic Belyi real-multiplication families: (i) the exact
Deligne canonical-extension Hodge degree (and the resulting three-line function-field generalized
Fermat bound), and (ii) the exact zero-codimension collapse of the Lawrence–Venkatesh period-
domain criterion [17] on RM variations of Hodge structure.
5.1 Exact Deligne Canonical-Extension Hodge Degree on ˜Hq,r
For distinct odd primesq <r, setm :=qr,a := (r−q)/2,c := (r +q)/2,α0 :=−r(q +1)/2∈ Z,
and α1 :=−q(r + 1)/2∈ Z. Since gcd(a,m) = gcd(c,m) = 1, the twisted smooth projective
curve family over Q(t) given by
˜Hq,r(t) : ˜yqr = t−r(q+1)/2(1−t)−q(r+1)/2 x(r−q)/2(1−x)−(r−q)/2(x−t)(r+q)/2 (2)
over P1 t \{0, 1,∞} has genus g( ˜Hq,r) = m− 1 and carries the cyclic µm-action [ζ] : (x, ˜y)↦→
(x,ζ ˜y). Crucially, the twist factor tα0 (1−t)α1 achieves two geometric properties over Q(t)
simultaneously:
1. Exact (q,r,∞) local monodromy: For each primitive character k∈ (Z/mZ)×, let e0(k) :=
{ka/m}∈ (0, 1) andet(k) :={kc/m}∈ (0, 1), where{x} =x−⌊x⌋. Because the four local
exponents inx around{0, 1,t,∞} sum toe0 +(1−e0)+et +(1−et) = 2, theχk-eigenspace
H1,0( ˜Hq,r(t))[χk] is 1-dimensional, spanned by the twisted holomorphic 1-form
˜ωk = tδ0(k)(1−t)δ1(k) x−e0 (1−x)−(1−e0)(x−t)−et dx,
where δ0(k) :=−kα0/m = kq+1 2q and δ1(k) :=−kα1/m = kr+1 2r (and at t =∞, in local
coordinate s = 1/t, the shift is δ∞(k) :=−δ0(k)−δ1(k) =−k−kq+r 2qr). On the untwisted
model, the local monodromy exponents onH1[χk] are{0, 1−e0−et}≡{0,−k/q} (mod Z)
att = 0,{0,e0 −et}≡{0,−k/r} (mod Z) att = 1, and{et,et} (Jordan block) att =∞.
Adding the twist shifts (δ0,δ1,δ∞) moves the local exponents to:
11

•
{k(q+1)
2q , k(q−1) 2q } ≡ { ±kq+1 2q } (mod Z) at t = 0 (since q+1 2 ∈ Z, this gives Tq 0 = +I);
•
{k(r+1)
2r , k(r−1) 2r } ≡ { ±kr+1 2r } (mod Z) at t = 1 (since r+1 2 ∈ Z, this gives Tr 1 = +I);
• et +δ∞(k)≡kr+q 2qr −kq+r 2qr −k≡ 0 (mod Z) at t =∞, so T∞ is strictly unipotent.
2. Rational Klein four-group V4-action and RM quotient A+(q,r): The Klein four-group
V4 = ⟨τ1,τ2⟩ ∼= (Z/2Z)2 acting on P1 x via τ1(x) = t(x−1) x−t , τ2(x) = t/x, and τ3(x) =
(τ1 ◦τ2)(x) = x−t x−1 lifts to Q(t)-rational automorphisms of ˜Hq,r(t) normalizing µqr:
• Since ˜yqr · (τ∗ 1 ˜y)qr = (−1)rt2α0+r(1−t)2α1+q = (−t−1(1−t)−1)qr, τ1 lifts over Q(t)
as the involution
τ1(x, ˜y) =
(t(x− 1)
x−t ,− 1 t(1−t)˜y ) .
Crucially, τ1 inverts (anticommutes with) µqr: τ1 ◦ [ζ] = [ζ−1]◦τ1, acting on µq ×µr
as (−1,−1).
• Letting s2 ∈ (Z/qrZ)× be the unique residue with s2 ≡−1 (mod q) and s2 ≡ +1
(mod r), wehaveqr| (c+s2a),qr| (a+s2c),qr| (α0+r−s2α0), andqr| (1−s2)α1, so
τ2(x) =t/x lifts over Q(t) asτ2(x, ˜y) = (t/x, R(x,t)˜ys2 ) for an explicitR∈ Q(t)(x)×,
acting onµq×µr as (−1, +1); andτ3 =τ1 ◦τ2 covers x−t x−1 acting as (+1,−1). Because
m =qr is odd, µm(Q(t)) ={1}, forcing τ 2 2 = id and τ1τ2 =τ2τ1 over Q(t).
Thus V4 acts on µq ×µr via{(±1,±1)}, cutting the φ(qr) = (q− 1)(r− 1)-dimensional
primitive new Jacobian Jnew( ˜Hq,r) by 4 to the V4-invariant abelian variety
A+(q,r) := Jnew( ˜Hq,r)V4 , dimA+(q,r) = g+ = (q− 1)(r− 1) 4 ,
which carries real multiplication by Eq,r = Q(ζqr)V4 = Q(ζq)+ · Q(ζr)+ (for (q,r) = (3, 5),
g+ = 2 recovers Darmon’s genus-2 Frey surface with RM by F5).
In Deligne’s canonical extension [11] of the Hodge line bundle F 1H1( ˜Hq,r)[χk] across
{0, 1,∞}, the local orbifold orders of ˜ωk at t = 0, t = 1, and t = ∞ are ord0(˜ωk) =
min(0, 1−e0 −et) +δ0(k), ord1(˜ωk) = min(0,e0 −et) +δ1(k), and ord∞(˜ωk) = et +δ∞(k),
respectively (satisfying q ord0(˜ωk),r ord1(˜ωk), ord∞(˜ωk)∈ Z). Because the local shifts satisfy
δ0(k) +δ1(k) +δ∞(k) = 0
identically, the sum of the three orbifold orders is unchanged by the twist. Furthermore, on
each V4-orbit{k,−k,s2k,−s2k}⊂ (Z/mZ)×, negation k↦→−k sends (e0,et)↦→ (1−e0, 1−et)
and k↦→ s2k swaps (a,c)≡ (−c,−a) (mod m) and therefore sends (e0,et)↦→ (1−et, 1−e0);
hence all 4 characters in eachV4-orbit share the exact same Deligne orbifold degree min(e0, 1−
e0,et, 1−et), so averaging over the g+ orbits of A+(q,r) agrees identically with averaging over
all φ(m) primitive characters.
Theorem 5.1 (Exact Deligne Hodge Degree and Function-Field Bound). Let q <r be distinct
odd primes and m =qr.
1. Pointwise Deligne order identity: For everye0,et in any linearly ordered commutative
ring K,
min(0, 1−e0 −et) + min(0, e0 −et) +et = min(e0, 1−e0, et, 1−et).
12

2. Closed-form Hodge slope and orbifold degree: Averaging over the g+ = (q− 1)(r−
1)/4 V4-orbits in (Z/mZ)× (equivalently over all φ(m) = (q− 1)(r− 1) primitive char-
acters), the per-dimension Deligne canonical-extension Hodge slope c(q,r) and orbifold
Hodge degree degorb(ωA+(q,r)) =g+ ·c(q,r) are given unconditionally by
c(q,r) = 2qr−q−r− 4 12qr < 1 6, degorb(ωA+(q,r)) = (q− 1)(r− 1)(2qr−q−r− 4) 48qr .
3. Function-field generalized Fermat bound via Arakelov’s inequality: Let
A(z),B(z),C(z) ∈ C[z] be pairwise coprime polynomials, not all constant, satisfying
A(z)q+B(z)r =C(z)p for an integerp≥ 1. Then degC≥ 1 and, across all degree regimes
of (q degA,r degB,p degC), pulling back A+(q,r)→ P1 t along t(z) =A(z)q/C(z)p (pass-
ing to a genus-0 cyclic cover of degree q or r ramified at∞ and one root of C when
z =∞ has additive reduction) and applying the geometric Arakelov inequality [13, 22]
yields the strict bound
p < 1 2c(q,r) = 6qr 2qr−q−r− 4.
In particular, p < 5 (hence p≤ 4) for (3, 5) and for all q≥ 3,r≥ 5, while p < 4 (hence
p≤ 3) for all q,r≥ 7.
Proof. Part (1) is verified directly by case-splitting on the signs of 1−e0 −et ande0 −et (certified
in Lean; see Section 6).
For part (2), let d(x) := min({x}, 1−{x})∈ [0, 1/2] denote the distance to the nearest
integer. Since m = qr is odd, multiplication by 2 is a bijection on (Z/mZ)×. Replacing k by
2k sends
e0(2k) =
{k(r−q)
qr
}
=
{k
q − k r } , et(2k) = {k(r +q) qr } = {k q + k r } .
Writingu ={k/q} andv ={k/r}, by the Chinese Remainder Theorem the pair (k modq,k mod
r) runs bijectively over (Z/qZ)×× (Z/rZ)×. For any real u,v, replacing u↦→ d(u)∈ [0, 1/2]
and v↦→ d(v)∈ [0, 1/2] preserves min(d(u−v),d(u +v)), and for x,y∈ [0, 1/2] we have the
elementary identity
min
(
|x−y|, min(x +y, 1−x−y)
)
= |x−y|.
Grouping{1,...,q− 1} and{1,...,r− 1} into symmetric pairs{i,q−i} and{j,r−j} with
Q := (q− 1)/2 and R := (r− 1)/2 therefore yields
∑
k∈(Z/mZ)×
min
(
d(e0(k)), d(et(k))
)
= 4 qr Q∑ i=1 R∑ j=1 |ri−qj|.
Write|ri−qj| = (ri−qj) + 2 max(0,qj−ri). For each 1≤ j ≤ R, let mj :=⌊qj/r⌋ and
ρj := qj−rmj ∈{1,...,r− 1}. Because q is odd and j≤ (r− 1)/2, we have qj/r < q/2, so
mj ≤ (q− 1)/2 =Q with no upper truncation. Hence
2
mj∑
i=1
(qj−ri) = 2mjqj−rmj(mj + 1) = 1 r ( q2j2 −rqj +ρj(r−ρj) ) ,
where the cross-term jρj cancels identically upon substituting mj = (qj−ρj)/r. Since ρr−j =
r−ρj and gcd(q,r) = 1, the symmetric termρj(r−ρj) runs over half of{t(r−t) : 1≤t≤r−1},
13

giving ∑R j=1 ρj(r−ρj) = 1 2 ∑r−1 t=1 t(r−t) = r3−r 12 . Combining this with the elementary sums ∑R
j=1 j = r2−1 8 , ∑R j=1 j2 = r(r2−1) 24 , and ∑Q i=1 ∑R j=1(ri−qj) = (q−1)(r−1)(r−q) 16 yields
4
Q∑
i=1
R∑
j=1
|ri−qj| = (q− 1)(r− 1)(2qr−q−r− 4) 12 .
Dividing by qr· (q− 1)(r− 1) proves c(q,r) = 2qr−q−r−4 12qr , and multiplying by g+ = (q−1)(r−1) 4
gives degorb(ωA+(q,r)).
For part (3), consider the non-constant morphism t : P1 z → P1 t given by t(z) =A(z)q/C(z)p
(so 1−t(z) =B(z)r/C(z)p) of degree D = max(q degA, r degB, p degC)≥ 1. At every finite
zero of A (resp. B), t (resp. 1−t) vanishes to an order divisible by q (resp. r), trivializing the
finite monodromy Tq 0 = +I (resp. Tr 1 = +I) and yielding good reduction. At every finite zero
of C, t has a pole where T∞ is strictly unipotent, yielding semistable multiplicative reduction
at Sfin := Supp(radC)⊂ A1 z. We analyze z =∞ across all four degree regimes:
• Case degC = 0 (constant C): Then q degA = r degB = D≥ 1, Sfin =∅, and t(∞) =
∞ (unipotent), so the pullback t∗A+(q,r)→ P1 z is globally semistable with bad locus
S ={∞} (|S| = 1). The geometric Arakelov inequality [13, 22] gives 0 < Dg+c(q,r) =
deg(ω)≤ g+ 2 (|S|− 2) =−g+ 2 < 0, contradiction. Hence degC ≥ 1 and 1≤|Sfin| =
deg(radC)≤ degC.
• Case q degA = r degB = p degC: Then D = p degC and t(∞) /∈ {0, 1,∞} (good
reduction), so t∗A+(q,r) is globally semistable with S = Sfin, and Arakelov’s inequality
yields p deg(C)g+c(q,r)≤ g+ 2 (deg(radC)− 2)< g+ 2 degC.
• Case q degA = r degB > p degC: Then D = q degA > p degC and t(∞) =∞ (unipo-
tent), so t∗A+(q,r) is globally semistable with S = Sfin ∪{∞} (|S| = deg(radC) + 1).
Arakelov’s inequality yields p deg(C)g+c(q,r) < Dg+c(q,r) ≤ g+ 2 (deg(radC)− 1) < g+
2 degC.
• Case p degC =r degB >q degA (resp. p degC =q degA>r degB): Then D =p degC
and t(∞) = 0 (resp. t(∞) = 1), so inertia at z =∞ has finite order dividing e = q
(resp. e = r). Picking any point z0 ∈ Sfin (nonempty since degC ≥ 1) and passing to
the genus-0 cyclic cover π : P1 w → P1 z given by z−z0 = we (totally ramified at∞ and
z0) trivializes monodromy at w =∞ and preserves unipotent reduction over Sfin. The
pullback (t◦π)∗A+(q,r)→ P1 w is globally semistable of morphism degree eD =ep degC
with bad locus ˜S = π−1(Sfin) of cardinality| ˜S| = 1 +e(deg(radC)− 1). Applying the
semistable Arakelov inequality on P1 w gives
ep deg(C)g+c(q,r) = deg(ωP1w) ≤ g+ 2 ( | ˜S|− 2 ) = g+ 2 ( e deg(radC)−e− 1 ) ,
and dividing by eg+ yields p deg(C)c(q,r)≤ 1 2 ( deg(radC)− 1− 1 e ) < 1 2 degC.
In every regime, dividing by deg(C)≥ 1 gives the strict inequalityp< 1 2c(q,r) = 6qr 2qr−q−r−4 . The
universal rational ceiling bounds c(q,r)< 1/6, 6qr 2qr−q−r−4 ≤ 5 for q≥ 3,r≥ 5 (hence p< 5, i.e.
p≤ 4), and 6qr 2qr−q−r−4 < 4 for q,r≥ 7 (hence p≤ 3) are certified in Lean (Section 6).
Remark 5.2 (Comparison with Mason–Stothers). The elementary polynomial abc theorem
(Mason–Stothers) applied directly to A(z)q +B(z)r = C(z)p yields the sharper function-field
bound 1 q + 1 r + 1 p > 1, i.e., p < qr qr−q−r (which for (3, 5) gives p < 15/7, hence p≤ 2). Theo-
rem 5.1(3) is therefore presented as a self-contained Arakelov-theoretic illustration of the exact
Deligne Hodge slope c(q,r) rather than a new sharp function-field record.
14

Table 2: Exact Deligne Hodge slopes c(q,r), orbifold Hodge degrees degorb(ωA+ ), and strict
Arakelov function-field generalized Fermat bounds (p < 1/(2c(q,r))) for representative prime
pairs.
(q, r) g+ = dim A+ c(q, r) degorb(ωA+ ) 1/(2c(q, r)) Strict Arakelov bound
(3, 5) 2 1/10 1/5 5 p≤ 4
(3, 7) 3 1/9 1/3 9/2 p≤ 4
(3, 11) 5 4/33 20/33 33/8 p≤ 4
(3, 13) 6 29/234 29/39 117/29 p≤ 4
(5, 7) 6 9/70 27/35 35/9 p≤ 3
(5, 11) 10 3/22 15/11 11/3 p≤ 3
5.2 Lawrence–Venkatesh Zero-Codimension Collapse on RM Variations
In [17], Lawrence and Venkatesh established a p-adic period-mapping method for finiteness of
S-integral points on bases Y carrying a polarized variation of Hodge structure (VHS) with big
algebraic monodromy G, requiring strict positivity of the codimension of a ZG(ϕ)-orbit inside
the compact dual period flag variety HG, where ZG(ϕ) denotes the centralizer of a regular
semisimple crystalline Frobenius ϕ.
Remark 5.3 (RM VHS Zero-Codimension Collapse). Working modulo the scalar center Gm
(of ResE/QGL2 or GSp2g, which acts trivially on the compact dual flag variety HG and cancels
from bothG andZG(ϕ)), ad-dimensional real-multiplication variation of Hodge structure (d =
g+ = (q− 1)(r− 1)/4) has geometric monodromy group GQp ∼= SLd 2, compact dual period flag
variety HG ∼= (P1)d of dimension d, and regular semisimple Frobenius centralizer ZG(ϕ) ∼= Gd m
of dimension d. Consequently, the codimension of a generic ZG(ϕ)-orbit inside HG collapses
identically to
dimHG − dimZG(ϕ) = d−d = 0
for every d ≥ 1. By contrast, for a full symplectic monodromy group G = Sp2g of genus
g≥ 2, the Siegel Lagrangian Grassmannian HSp2g has dimension g(g+1) 2 while the centralizer
ZSp2g(ϕ) ∼= Gg m of a regular semisimple Frobenius ϕ has dimension g, yielding strictly positive
ZG(ϕ)-orbit codimension
dimHSp2g − dimZSp2g(ϕ) = g(g + 1) 2 −g = g(g− 1) 2 ≥ 1 (∀g≥ 2).
Together, Theorem 4.3 and Remark 5.3 expose a sharp structural tension for (3, 5,p): full
Sp4(R) monodromy is needed both to escape the √−3-CM orbifold wall and to unlock positive
Lawrence–VenkateshZG(ϕ)-orbitcodimension( 2·1 2 = 1), yetTheorem4.3provesthatnoweight-
1 polarized Sp4(R) family exists for (3, 5,∞).
6 Lean 4 Formalization Architecture, Scope, and Axiom Audit
The substantive algebraic, matrix-symplectic, combinatorial, Kac–Moody, and Deligne-
exponent cores in Sections 2–5 are formally verified in two standalone Lean 4 files [20, 18]
in the accompanying Lean/ directory, checked against leanprover/lean4:v4.34.1 and up-
stream Mathlib commit d13f23b723b8a846827a245b89c10fc7d3f11612. Every file enables
set_optionautoImplicitfalse, compiles with exit code 0 and 0 warnings under default heart-
beats, contains 0 occurrences of sorry, admit, axiom, native_decide, unsafe, or partial, and
passes #print axioms across all 10 exported theorems using strictly subsets of Lean’s three
standard axioms [propext,Classical.choice,Quot.sound].
15

To maintain strict transparency between machine-checked algebra and paper proofs, Table 3
gives the byte-exact artifact inventory and Table 4 states the exact boundary between the cores
certified by the Lean 4 kernel and the geometric/analytic steps proved on paper.
Table 3: Lean 4 formalization inventory, byte-exact SHA-256 prefixes (full digests in
SHA256SUMS.txt), and kernel axiom audit.
File (Lean/...) Lines Bytes SHA-256 (12) Certified Exported Theorems
SymplecticSp4Obstruction.lean 546 29,385 288fc04fb4df orbifold_cm_conservation_
discriminant, gl2_order_
three_cm_discriminant,
katz_hgm_rank_nogo,
symplectic_4x4_generic_
verification,
sp4_real_symplectic_
obstruction_generic,
sp4_boundary_lagrangian_
verification,
kac_moody_tits_form_and_
weyl_reduction
HodgeDegreeAndVhsCodimension.lean 100 4,931 e66b735ebcba pointwise_deligne_hodge_
identity,
dist_to_int_min_identity,
deligne_hodge_slope_bounds
Total 646 34,316 — 10 theorems, 0 warnings, 0
sorry
Code Availability. All Lean 4 proofs, verification scripts, and SHA-256 checksums are pub-
licly archived at https://github.com/EmbarkBlue/math in directory symplectic-obstruction-
generalized-fermat/.
Reproducibility. The standalone script scripts/verify_sp4_obstruction.py (Python 3.10+
and standard public sympy; 302 lines, 13,344 bytes, SHA-256 prefix db4ba41efb99) independently
reproducesinundertwoseconds: (1)thereal-placeCMdiscriminantsforq∈{3, 5, 7, 11}, (2)the
exhaustive Katz hypergeometric motive enumeration for (3, 5,∞) across ranks n = 2,..., 6,
(3) the Kac–Moody Tits formq(α) = 1, 9-step Weyl reduction, and explicit irreducible complex
witness in Sp4(C)∩ U(2, 2), (4) all 8 generic Lagrangian Sp4(R) branches (∆b(c)≤−12 < 0),
(5) all 8 boundary Lagrangian branches ((x∓ 1)2 | charpoly(T0T1)), and (6) the twisted Q(t)-
model ˜Hq,r(t) local shifts,V4-orbit invariance, exact Deligne Hodge degrees, and strict function-
field bounds across all 28 pairs of distinct odd primes 3≤q <r≤ 23.
References
[1] N. Billerey, I. Chen, L. Dieulefait, and N. Freitas, A multi-Frey approach to Fermat equa-
tions of signature (r,r,p), Transactions of the American Mathematical Society 371 (2019),
no. 12, 8651–8677, DOI: 10.1090/tran/7477.
[2] M. Bogner and S. Reiter, On symplectically rigid local systems of rank four
and Calabi–Yau operators, Journal of Symbolic Computation 48 (2013), 64–100,
DOI: 10.1016/j.jsc.2011.11.007.
[3] G. Boxer, F. Calegari, T. Gee, and V. Pilloni, Modularity theorems for abelian surfaces,
preprint arXiv:2502.20645 (2025).
[4] P.-J. Cazorla García, A. Pacetti, and L. Villagra-Torcomian, Trivial solutions in General-
ized Fermat equations, preprint arXiv:2611.10667 (2026).
16

Table 4: Formalization scope boundary: Lean 4 / Mathlib certified algebraic cores versus
geometric and analytic steps proved on paper.
Section / Result Substantive Cores Certified in Lean 4 Geometric / Analytic Steps Proved on
Paper
Sec. 2 (Thm. 2.1) gl2_order_three_cm_discriminant
(2× 2 Cayley–Hamilton proof of tr(T0) =−ε,
det(T0) = 1, ∆ =−3 over any linearly ordered
field); orbifold_cm_conservation_
discriminant (t2 − 4< 0 for−2<t< 2).
Arbitrary odd-prime cyclotomic
eigenvalue pairing; base change (t =uq
or u2q) and Néron-model functoriality
yielding E(ζq)↪→ End0(A0).
Sec. 3 (Thm. 3.1) katz_hgm_rank_nogo (pigeonhole
obstruction¬∃inj. Finn→ Fin 3 for n≥ 4;
rank-3 parity-disjointness clash on Q).
Katz/Levelt hypergeometric monodromy
classification [15]; rank-2 enumeration
over Fr.
Sec. 4 (Prop. 4.1,
Thm. 4.3)
symplectic_4x4_generic_
verification (4× 4 Sp4 membership,
N 2 = 0, exact Newton traces over any
CommRing); sp4_real_symplectic_
obstruction_generic (all 8 generic
branches sum-of-squares≥ 4 over any linearly
ordered CommRing); sp4_boundary_
lagrangian_verification (all 8
boundary branches for both T0,+ and T0,−
directly certified with (x∓ 1)2 factorizations);
kac_moody_tits_form_and_weyl_
reduction (q(α) = 1 and 14 Weyl
reflections).
Grothendieck semistable bound N 2 = 0
[14]; Grassmann/Scott elimination of
(2, 1, 1) and rig = 4 F5-CM splitting of
T 2 0 ±T0 +I4 = 0; Steps 1–3 symplectic
normal-form reduction to the 8 + 8
branches; explicit Sp4(C)∩ U(2, 2)
witness (also checked symbolically in
Python).
Sec. 5 (Thm. 5.1,
Rem. 5.3)
pointwise_deligne_hodge_identity
and dist_to_int_min_identity (over
any linearly ordered CommRing);
deligne_hodge_slope_bounds
(universal rational bounds 0<c(q,r)< 1/6,
6qr/(2qr−q−r− 4)≤ 5 for q≥ 3,r≥ 5, < 4
for q,r≥ 7, and Table 2 exact values).
Twisted Q(t)-model ˜Hq,r, V4-lifts and
RM quotient A+(q,r); CRT/floor-sum
evaluation of c(q,r); cyclic-cover
Arakelov proof of Thm. 5.1(3);
Lawrence–Venkatesh RM-VHS
dimension remark (Rem. 5.3).
[5] I. Chen and A. Koutsianas, Darmon’s program: A survey, Contemporary Mathematics 849
(2026), 265–302, DOI: 10.1090/conm/849/16920.
[6] P. Chocian, The Primitive Generalized Fermat Equationx3 +y5 =z7: A computer-assisted
proof, preprint arXiv:2609.26996 (2026).
[7] W. Crawley-Boevey, On matrices in prescribed conjugacy classes with no common in-
variant subspace and sum zero, Duke Mathematical Journal 118 (2003), no. 2, 339–352,
DOI: 10.1215/S0012-7094-03-11825-6.
[8] W. Crawley-Boevey and P. Shaw, Multiplicative preprojective algebras, middle convolution
and the Deligne–Simpson problem, Advances in Mathematics 201 (2006), no. 1, 180–208,
DOI: 10.1016/j.aim.2005.02.003.
[9] H. Darmon, Rigid local systems, Hilbert modular forms, and Fermat’s last theorem, Duke
Mathematical Journal 102 (2000), no. 3, 413–449, DOI: 10.1215/S0012-7094-00-10233-5.
[10] H. Darmon and A. Granville, On the equations zm = F (x,y) and Axp + Byq =
Czr, Bulletin of the London Mathematical Society 27 (1995), no. 6, 513–543,
DOI: 10.1112/blms/27.6.513.
[11] P. Deligne, Équations différentielles à points singuliers réguliers, Lecture Notes in Mathe-
matics 163, Springer-Verlag, Berlin, 1970, DOI: 10.1007/BFb0061194.
[12] M. Dettweiler and S. Reiter, An algorithm of Katz and its application to the in-
verse Galois problem, Journal of Symbolic Computation 30 (2000), no. 6, 761–798,
DOI: 10.1006/jsco.2000.0382.
17

[13] G. Faltings, Arakelov’s theorem for abelian varieties, Inventiones Mathematicae 73 (1983),
no. 3, 337–347, DOI: 10.1007/BF01388431.
[14] A. Grothendieck and M. Raynaud, Modèles de Néron et monodromie, Exposé IX in Groupes
de monodromie en géométrie algébrique (SGA 7 I), Lecture Notes in Mathematics 288,
Springer-Verlag, Berlin, 1972, pp. 313–523, DOI: 10.1007/BFb0068694.
[15] N. M. Katz, Exponential Sums and Differential Equations, Annals of Mathematics Studies
124, Princeton University Press, Princeton, NJ, 1990, DOI: 10.1515/9781400882434.
[16] N. M. Katz, Rigid Local Systems, Annals of Mathematics Studies 139, Princeton University
Press, Princeton, NJ, 1996, DOI: 10.1515/9781400882595.
[17] B. Lawrence and A. Venkatesh, Diophantine problems and p-adic period mappings, Inven-
tiones Mathematicae 221 (2020), no. 3, 893–999, DOI: 10.1007/s00222-020-00966-7.
[18] The mathlib Community, The Lean Mathematical Library, Proceedings of the 9th ACM
SIGPLAN International Conference on Certified Programs and Proofs (CPP 2020), 367–
381, DOI: 10.1145/3372885.3373824.
[19] D. Mocanu, A. Pacetti, and L. Villagra Torcomian, On modularity of totally real rank 2
hypergeometric motives and Darmon’s program, preprint arXiv:2612.18507 (2026).
[20] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, Auto-
mated Deduction – CADE 28, Lecture Notes in Computer Science 12699 (2021), 625–635,
DOI: 10.1007/978-3-030-79876-5_37.
[21] L. L. Scott, Matrices and cohomology, Annals of Mathematics 105 (1977), no. 3, 473–492,
DOI: 10.2307/1970920.
[22] E. Viehweg and K. Zuo, A characterization of certain Shimura curves in the moduli
stack of abelian varieties, Journal of Differential Geometry 66 (2004), no. 2, 233–287,
DOI: 10.4310/jdg/1102538611.
18

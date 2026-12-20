# Tetrahedral Echoes on the Fuzzy Sphere

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-32DEQJM8W59JXSQT/](https://airr.science/papers/ARR-2026-32DEQJM8W59JXSQT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-32DEQJM8W59JXSQT/ARR-2026-32DEQJM8W59JXSQT-v2.pdf](https://airr.science/papers/ARR-2026-32DEQJM8W59JXSQT/ARR-2026-32DEQJM8W59JXSQT-v2.pdf)
- **AIRR Identifier:** `ARR-2026-32DEQJM8W59JXSQT` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, fuzzy sphere, SU(2) conjugacy class, tetrahedral spin echo, finite spherical cubature, link reflection positivity, sinc double scaling, Hilbert-Schmidt nuclear cutoff, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.85/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202632deqjm8w59jxsqt.v2](https://n2t.net/ark:/77985/a1arr202632deqjm8w59jxsqt.v2)

## How to Cite

> Lluis Eriksson (2026). Tetrahedral Echoes on the Fuzzy Sphere. AIRR.SCIENCE, ARR-2026-32DEQJM8W59JXSQT (v2). https://airr.science/papers/ARR-2026-32DEQJM8W59JXSQT/

```bibtex
@article{arr_2026_32deqjm8w59jxsqt,
  author  = {Lluis Eriksson},
  title   = {{Tetrahedral Echoes on the Fuzzy Sphere}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-32DEQJM8W59JXSQT (v2)},
  url     = {https://airr.science/papers/ARR-2026-32DEQJM8W59JXSQT/},
}
```

## Abstract

Four balanced spin kicks along the vertices of a regular tetrahedron generate an order-dependent eight-pulse reverse echo on every spin-j matrix algebra End(V_j) (j in (1/2)Z_{>=1}). We prove an exact algebraic identity stronger than the qubit depolarizing calculation: all 24 echo orders belong to a single conjugacy class in SU(2) with fundamental half-trace q(y) = cos(alpha(y)) = 1 - A(y)/2, where A(z) = 512z^4 - 256z^3 + 64z^2 and z(y) = sin^2(sqrt(3)y)/3. Randomizing only the global orientation therefore produces an order-law-independent, unital, CPTP, Hilbert-Schmidt self-adjoint channel T_{j,y} on every fuzzy sphere End(V_j), with exact spectrum lambda_l(y) = U_{2l}(q(y))/(2l+1) (0 <= l <= 2j, multiplicity 2l+1). The Haar orientation average admits exact, positive-weight finite realizations at the representation-theoretic bandlimit L = 4j via classical Gauss-Legendre/trapezoidal spherical cubature: (4j+1)(2j+1) orientations when conditioned on the realized order sigma via an explicit z-torus conjugator k_sigma(y) aligning w_sigma(y) to w_0(y) = exp(-i alpha(y) sigma_z), or (4j+1)^2(2j+1) order-oblivious orientations; explicit j=1/2 counterexamples prove z-torus alignment is essential for the quadratic law. Because A(z) increases strictly on [0,1/3] onto [0,320/81], alpha(y) lies in [0, arccos(-79/81)] < pi, and we classify the complete global link-reflection-positive set for every spin j >= 1/2: on [0,pi] the positivity set is precisely [0, pi/(4j+1)] U [4j*pi/(4j+1), pi] with no interior islands, so the connected component is alpha(y) <= pi/(4j+1) with exact endpoint A(y_j) = 4 sin^2(pi/(2(4j+1))), while the sole disconnected mirror island is reachable iff sin(pi/(2(4j+1))) >= 1/9, i.e., iff j <= 3 (for every j >= 7/2, [0,y_j] exhausts global positivity on [0, pi/(2 sqrt(3))]). At fixed rank -(4y^4)^{-1} log T_{j,y} -> (32/3) Delta_j; under double scaling N = 4j+1, y_N = xi/sqrt(N), u_{N,l} = (2l+1)/N, the full tower converges uniformly to sinc(8 xi^2 u), giving sharp boundary xi_c = sqrt(pi/8), an ultraviolet heat-trace integral, and the N^{-1} boundary layer N lambda_{2j}(y_N) -> 3pi/8 - 2s. Poissonization yields a CPTP semigroup with M-body connected Hilbert-Schmidt nuclear cutoff profile exp(3 e^{-c}) - 1 and explicit Hermitian-generator and finite-frame perturbation margins. Standalone zero-Mathlib Lean 4.36.0 formalization (36 audited declarations, 0 sorry, 0 warnings, 0 custom axioms), AST-audited zero-float SymPy verification, and separated numerical certificates are archived at https://github.com/lluiseriksson/tetrahedral-echoes-fuzzy-sphere-v2 (release v1.0.0).

## Full Text

--- Page 1 ---
Tetrahedral Echoes on the Fuzzy Sphere
Exact finite frames, spin towers, complete link-reflection-positivity classification,
and a connected Hilbert–Schmidt nuclear cutoff
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science | lluiseriksson@gmail.com
6 December 2026
AIRR Record ARR-2026-32DEQJM8W59JXSQT (v2) |
https://airr.science/papers/ARR-2026-32DEQJM8W59JXSQT/
Abstract
Four balanced spin kicks along the vertices of a regular tetrahedron generate an order-
dependent eight-pulse reverse echo on every spin-j matrix algebra End(Vj) (j ∈ 1 2 Z≥1).
We prove an exact algebraic identity stronger than the qubit depolarizing calculation: all
24 echo orders belong to a single conjugacy class in SU(2) with fundamental half-trace
q(y) = cos α(y) = 1 −A(y)/2, where A(z) = 512z4 − 256z3 + 64z2 and z(y) = sin2( √ 3 y)/3.
Randomizing only the global orientation therefore produces an order-law-independent, unital,
CPTP, Hilbert–Schmidt self-adjoint channel Tj,y on every fuzzy sphere End(Vj), with exact
spectrum λℓ(y) = U2ℓ(q(y))/(2ℓ + 1) (0 ≤ℓ≤ 2j, multiplicity 2ℓ + 1).
The Haar orientation average admits exact, positive-weight finite realizations at the
representation-theoretic bandlimit L = 4j via classical Gauss–Legendre/trapezoidal spherical
cubature: (4j + 1)(2j + 1) orientations when the frame is conditioned on the realized order
σ via an explicit z-torus conjugator kσ(y) aligning wσ(y) to w0(y) = exp(−iα(y)σz), or
(4j + 1)2(2j + 1) order-oblivious orientations requiring no knowledge of σ. We prove by
explicit j = 1/2 counterexamples that z-torus alignment is essential for the quadratic frame
law.
Because A(z) increases strictly on [0, 1/3] onto [0, 320/81], the class angle obeys α(y) ∈
[0,αmax] with αmax = arccos(−79/81) <π. We classify the complete global link-reflection-
positive set of Tj,y for every spin j ∈ 1 2 Z≥1: on [0,π] the positivity set of the character
tower is precisely [0,π/(4j + 1)] ∪ [ 4j 4j+1 π,π] with no interior islands. Consequently, the
connected component attached to y = 0 is α(y) ≤π/(4j + 1) with exact endpoint A(yj) =
4 sin2[π/(2(4j + 1))], while the single mirror island is reachable by the tetrahedral pulse
architecture if and only if sin[π/(2(4j + 1))] ≥ 1/9, i.e., if and only if j ≤ 3; for every j ≥ 7/2,
the connected interval [0,yj] exhausts the global positivity set on [0,π/(2
√
3)].
At fixed rank, −(4y4)−1 log Tj,y converges as y → 0 to 32 3 ∆j, the fuzzy-sphere Lapla-
cian. In the double scaling N = 4j + 1, yN = ξ/
√
N, uN,ℓ = (2ℓ + 1)/N, the entire
tower converges uniformly to sinc(8ξ2u), fixing the sharp full-tower positivity bound-
ary ξc =
√
π/8, an ultraviolet heat-trace integral, and the N −1 critical boundary layer
Nλ2j(yN) → 3π 8 − 2s. Poissonization yields a genuine CPTP semigroup with an exact M-
body connected Hilbert–Schmidt nuclear cutoff profile exp(3e−c)−1, accompanied by explicit
Hermitian-generator and finite-frame stability margins. All algebraic claims are machine-
checked by a standalone zero-Mathlib Lean 4.36.0 formalization (36 audited declarations,
0 sorry, 0 warnings, 0 custom axioms), an AST-audited zero-float SymPy suite, and a sepa-
rated numerical verification campaign archived at https://github.com/lluiseriksson/
tetrahedral-echoes-fuzzy-sphere-v2 (release v1.0.0).
1
AIRR.SCIENCE  ·  ARR-2026-32DEQJM8W59JXSQT v2  [Quantum Physics]  6 Dec 2026

--- Page 2 ---
1 Question, answer, and novelty boundary
The fuzzy sphere replaces scalar functions on S2 by the finite-dimensional matrix algebra End(Vj),
with SU(2) acting by conjugation in the spin-j irreducible representation πj [1, 2, 3]. Under
the multiplicity-free Clebsch–Gordan decomposition End(Vj) = ⨁2j ℓ=0 Vℓ, its standard Laplacian
∆j acts diagonally with eigenvalues ℓ(ℓ + 1). Covariant SU(2) quantum channels and their
semiclassical limits are likewise well-established [4, 5].
Here the channel arises from a specific finite-pulse architecture: four equal-norm noncommut-
ing spin kicks along the vertices of a regular tetrahedron, applied in an arbitrary order σ∈S4 and
followed by the physical reverse echo. The ordering distribution µ on S4 is not assumed uniform
(it may be deterministic). Instead, the tetrahedral frame receives a randomized global SU(2)
orientation. We determine: (i) whether global orientation averaging yields an exactly solvable
positive transfer on every fuzzy sphere End(Vj); (ii) how many discrete orientations realize the
Haar average exactly without sampling error; (iii) the exact global link-reflection-positive domain
for every spin j; and (iv) the simultaneous large-spin, small-pulse scaling behavior.
The novelty claim is deliberately scoped. We do not claim originality for the Clebsch–Gordan
decomposition, the Weyl character formula, fuzzy-sphere convergence [1, 2], classical Gauss–
Legendre/trapezoidal spherical cubatures [6, 7], general SU(2)-equivariant channel theory [4, 5],
reflection positivity [8, 9, 10], or abstract tensor-product cutoff theory [11]. The contribution is
the complete architecture-specific chain:
1. exact collapse of all 24 tetrahedral eight-pulse echo words into a single SU(2) conjugacy
class with quartic invariant A(z) = 512z4 − 256z3 + 64z2 (Lemma 2.1), enforcing exact
order-law erasure on every End(Vj) (Theorem 3.1);
2. exact representation-theoretic bandlimit L = 4j yielding explicit finite positive cubatures of
size (4j +1)(2j +1) (order-conditioned with explicit z-torus alignment) and (4j +1)2(2j +1)
(order-oblivious), together with proof that z-torus alignment is strictly necessary for the
quadratic law (Theorem 4.1 and Remark 4.2);
3. exact global link-reflection-positivity classification for all j ∈ 1 2 Z≥1, establishing both the
connected threshold α(y) ≤π/(4j + 1) and the exact spin-3 vs. spin-7/2 cutoff for the sole
disconnected mirror island (Theorems 5.1–5.2);
4. the double-scaled sinc(8ξ2u) tower with sharp boundary ξc = √ π/8, ultraviolet heat-trace
integral, critical boundary layer 3π/8 − 2s, Poissonized CPTP connected Hilbert–Schmidt
nuclear cutoff, and Hermitian-generator stability margins (Sections 6–9).
Relation to preceding tetrahedral-qubit records. Two preceding AIRR records [12,
13] study the qubit (j = 1/2) tetrahedral architecture. Record [12] establishes sharp four-
kick qubit curvature extremality and effective-holonomy depolarizing schedules; record [13]
constructs a general finite-dimensional link-reflection-positive transfer framework and analyzes
the uniformly order-averaged qubit channel and Hausdorff gap certificates. Table 1 summarizes
the division of scope. The present v2 manuscript is completely self-contained, supersedes
v1 of ARR-2026-32DEQJM8W59JXSQT by closing its omitted hypotheses in Theorem 4.1 and
Proposition 9.1, adding the complete global positivity classification (Theorem 5.2), and supplying
standalone Lean 4.36.0 and zero-float SymPy verification.
2 Tetrahedral complete echoes
Throughout this paper, let j ∈ 1 2 Z≥1 = { 1 2 , 1, 3 2 ,...} (the trivial representation j = 0 has
End(V0) ∼= C, T0,y = id, and no ℓ≥ 1 sector) and let y∈ R denote the real pulse amplitude. Let
2

--- Page 3 ---
Table 1: Inherited and new components of the tetrahedral echo line.
Record Earlier tetrahedral result Result established here
ARR-2026-1PT4297HNX9T4RBD
[12]
Sharp qubit curvature ex-
tremality; effective-holonomy
depolarizing schedule
All-24-order single SU(2) conju-
gacy class for every spin j; no
action-optimality claim repeated
ARR-2026-3SDH8JSK73925RXK
[13]
Uniform-order qubit transfer,
link positivity, finite transfer
mass, Hausdorff certificates
Arbitrary order law erased by
global framing; all-spin character
tower and complete global positiv-
ity classification
Present paper (v2)
ARR-2026-32DEQJM8W59JXSQT
Same balanced tetrahedral
four-vertex echo word
Explicitz-torus-alignedO(j2) and
oblivious O(j3) finite frames, spin-
3 mirror-island cutoff, uniform
sinc double scaling, boundary
layer, connected HS nuclear pro-
file, Lean 4 + zero-float suite
Vj ∼= C2j+1 carry the spin-j irreducible representation πj of SU(2) with Hermitian generators
J1,J2,J3 satisfying [Ja,Jb] = iϵabcJc. Fix the four regular tetrahedral vertices
v1 = (1, 1, 1), v2 = (1,−1,−1), v3 = (−1, 1,−1), v4 = (−1,−1, 1), (1)
and define the Hermitian spin-j kick generators
h(j) a = 2 va · J, a∈{1, 2, 3, 4}. (2)
For j = 1/2, 2J = σ = (σx,σy,σz). The vertices are balanced (∑4 a=1 va = 0) and satisfy
va ·va = 3 and va ·vb = −1 for a̸= b.
For any permutation σ = (σ1,σ2,σ3,σ4) ∈ S4, with σ1 acting first, define the four-kick
unitary and eight-pulse reverse echo
Uσ,j(y) = e−iyh(j) σ4 e−iyh(j) σ3 e−iyh(j) σ2 e−iyh(j) σ1 , (3)
Wσ,j(y) = Uσ,j(y) UσR,j(y)∗, σR = (σ4,σ3,σ2,σ1). (4)
Because πj is a group homomorphism, Wσ,j(y) = πj(wσ(y)) for the fundamental element
wσ(y) := Wσ,1/2(y) ∈ SU(2). Define
z(y) := sin2( √ 3 y) 3 ∈ [ 0, 1 3 ] , A(z) := 512z4 − 256z3 + 64z2, (5)
and write A(y) := A(z(y)) by standard abuse of notation.
Lemma 2.1 (Common conjugacy invariant). For every permutation σ∈S4 and every y∈ R,
1
2TrV1/2
(
wσ(y)
)
= q(y) := 1 − A(y) 2 . (6)
Consequently, all 24 echoes {wσ(y) : σ∈S4} belong to a single conjugacy class in SU(2).
Proof. Set c = cos(
√
3 y) and s = sin(
√
3 y)/
√
3, so c2 + 3s2 = 1 and s2 = z(y). Because
(va · σ)2 = 3I, each fundamental kick is e−iyva·σ = cI −is(va · σ). Left multiplication of
aI−ib · σ by cI−is(v· σ) acts on the quaternion coordinates (a, b) ∈ R × R3 via
(a, b) ↦−→
(
ca−sv· b, cb + sav + sv× b
)
. (7)
The proper rotation group of the regular tetrahedron acts faithfully on {v1,v2,v3,v4} as the
alternating group A4 ⊂S4. For any τ ∈A4, let uτ ∈ SU(2) be a spin lift of the corresponding
3

--- Page 4 ---
SO(3) rotation, and define (τσ)r := τ(σr). Then uτ(va · σ)u∗ τ = vτ(a) · σ, whence wτσ(y) =
uτwσ(y)u∗ τ. The fundamental trace is therefore invariant on the two left A4-orbits in S4, namely
the even and odd permutations.
Evaluating the two orbit representatives σeven = (1, 2, 3, 4) and σodd = (2, 1, 3, 4) by eight
applications of (7) yields the identical bivariate polynomial in both parities:
1
2TrV1/2
(
wσ(y)
)
= (c2 −s2) ( c6 + 13c4s2 + 35c2s4 + 79s6) . (8)
Substituting s2 = z and c2 = 1 − 3z gives
(1 − 4z)
[
(1 − 3z)3 + 13(1 − 3z)2z + 35(1 − 3z)z2 + 79z3] = 1 − 32z2 + 128z3 − 256z4 = 1 −A(z) 2 .
(Both our Lean 4 theorem lemma_2_1_all24 and exact SymPy verifier also expand all 24
permutations directly.) Finally, an element of SU(2) has eigenvalues e±iα with α∈ [0,π], and its
conjugacy class is uniquely determined by its trace 2 cos α.
Define the class angle α(y) ∈ [0,π] by
q(y) = cos α(y), α(y) ∈ [0,π]. (9)
Since 1 − cos α = 2 sin2(α/2), we have A(y) = 4 sin2(α(y)/2). Moreover, as we establish in
Section 5, A(y) ≤ 320/81 < 4 for all y ∈ R, so q(y) ∈ [−79/81, 1] and α(y) ∈ [0,αmax] with
αmax := arccos(−79/81) ≈ 2.91891 <π.
3 Haar framing and the exact spin tower
For any probability distribution µ = (µσ)σ∈S4 on S4 and any j ∈ 1 2 Z≥1, y∈ R, define the globally
Haar-framed channel on End(Vj) by
Tµ j,y(X) := ∑
σ∈S4
µσ
∫
SU(2)
Adπj(gwσ(y)g−1)(X) dg, (10)
where dg is normalized Haar measure on SU(2) and AdU(X) := UXU∗.
Theorem 3.1 (Order-law universality and exact spectrum). For every j ∈ 1 2 Z≥1 and y ∈ R,
the channel (10) is independent of the order distribution µ; denote it by Tj,y. It is unital, trace
preserving, completely positive, SU(2)-equivariant, and Hilbert–Schmidt self-adjoint. Under the
multiplicity-free decomposition
End(Vj) =
2j⨁
ℓ=0
Vℓ, (11)
Tj,y acts as a scalar on each irreducible sector Vℓ with eigenvalue
λℓ(y) = χℓ(w0(y)) 2ℓ + 1 = U2ℓ(q(y)) 2ℓ + 1 =



sin((2ℓ + 1)α(y))
(2ℓ + 1) sin α(y) , α(y) ∈ (0,π),
1, α(y) ∈{0,π},
(12)
with multiplicity 2ℓ + 1, where w0(y) := exp(−iα(y)σz) = diag(e−iα(y),eiα(y)) and Un denotes
the Chebyshev polynomial of the second kind.
Proof. By Lemma 2.1, for each σ ∈ S4 there exists kσ(y) ∈ SU(2) such that wσ(y) =
kσ(y)w0(y)kσ(y)−1. Right-invariance of Haar measure yields ∫ SU(2) Adπj(gwσ(y)g−1) dg =∫
SU(2) Adπj(gw0(y)g−1) dg for every σ, removing µ identically. As a convex mixture of unitary
4

--- Page 5 ---
conjugations, Tj,y is unital and CPTP. Left-invariance of Haar measure implies SU(2)-
equivariance. Because w0(y)−1 = σxw0(y)σ−1 x lies in the same SU(2) conjugacy class as w0(y),
the Hilbert–Schmidt adjoint satisfies (Tj,y)∗ = Tj,y.
Because (11) is multiplicity free, Schur’s lemma forces Tj,y|Vℓ = λℓ(y)IVℓ. Taking the trace
on Vℓ yields (2ℓ + 1)λℓ(y) = TrVℓ(Adπj(w0(y))) = χℓ(w0(y)). Since w0(y) = exp(−iα(y)σz)
acts on Vℓ with eigenvalues {e−2imα(y) : m = −ℓ,...,ℓ}, the Weyl character formula gives
χℓ(w0(y)) = ∑ℓ m=−ℓe−2imα(y) = U2ℓ(cos α(y)), which equals sin((2ℓ + 1)α)/ sin α for α∈ (0,π)
and extends continuously to U2ℓ(±1) = 2ℓ + 1 (giving λℓ = 1) at α∈{0,π}.
Notice that once global SU(2) framing is applied, averaging over S4 is completely redundant.
Conversely, averaging only over the 24 orders yields at most tetrahedral symmetry and does not
generally render higher-spin sectors scalar.
4 Exact finite-frame realizations
The Haar integral in (10) can be replaced exactly by a finite positive-weight orientation average,
with no sampling limit. Two constructions arise depending on whether the controller knows the
realized echo order σ (and pulse size y) or must use a single order-oblivious frame list.
Fix j ∈ 1 2 Z≥1 and set
L := 4j, N := L + 1 = 4j + 1, r := 2j + 1. (13)
Define equally spaced azimuths ϕa := 2πa/N and ψb := 2πb/N (a,b ∈{0,...,N − 1}), and
let (xc,ωc)r c=1 be the r-point Gauss–Legendre nodes and weights on [−1, 1], so ωc > 0 and∑r
c=1 ωc = 2. Put βc := arccos xc ∈ (0,π) and choose arbitrary SU(2) lifts of the Euler rotations
gac := Rz(ϕa)Ry(βc), gabc := Rz(ϕa)Ry(βc)Rz(ψb), (14)
where Rz(ϕ) = exp(−iϕ 2 σz) and Ry(β) = exp(−iβ 2 σy).
Theorem 4.1 (Exact finite global frames). Fix j ∈ 1 2 Z≥1 and y∈ R, and let
w0(y) := exp
(
−iα(y)σz
)
= diag
(
e−iα(y),eiα(y)) ∈Tz ⊂ SU(2) (15)
be the canonical z-torus representative of the common echo conjugacy class.
1. Order-conditioned frame (z-torus aligned). For each σ∈S4, choose kσ(y) ∈ SU(2)
such that
wσ(y) = kσ(y) w0(y) kσ(y)−1 (16)
(explicitly, writing wσ(y) = cos αI −i sin α ˆnσ · σ with unit axis ˆnσ = (sin ϑσ cos φσ,
sin ϑσ sin φσ, cos ϑσ) when sin α > 0, one may take kσ(y) = Rz(φσ)Ry(ϑσ); if sin α = 0,
take kσ(y) = I). Putting h(σ) ac := gackσ(y)−1, we have for every X ∈ End(Vj),
Tj,y(X) =
N−1∑
a=0
r∑
c=1
ωc
2N Adπj ( h(σ) ac wσ(y)(h(σ) ac )−1 )(X). (17)
This uses exactly Nr = (4j + 1)(2j + 1) positive-weight orientations.
2. Order-oblivious frame. For every σ ∈S4 and every X ∈ End(Vj)—without requiring
any knowledge of σ or any z-torus conjugator kσ(y)—
Tj,y(X) =
N−1∑
a=0
N−1∑
b=0
r∑
c=1
ωc
2N 2 Adπj ( gabcwσ(y)g−1 abc )(X). (18)
This uses exactly N 2r = (4j + 1)2(2j + 1) positive-weight orientations.
5

--- Page 6 ---
Proof. Let W = End(Vj), let ρj(g) := Adπj(g) on W, and let R0 := ρj(w0(y)). By (11),
R0 ∈⨁2j ℓ=0 End(Vℓ). Under conjugation A↦→ρj(g)Aρj(g)∗, each End(Vℓ) ∼= Vℓ⊗V∗ ℓ decomposes
into integer-spin representations VJ with 0 ≤J ≤ 2ℓ≤ 4j = L. Hence every matrix entry of
g ↦→ ρj(g)R0ρj(g)∗ lies in the span of Wigner matrix elements DJ mn(g) with 0 ≤ J ≤ L and
|m|,|n|≤J.
Part 1. Because h(σ) ac wσ(y)(h(σ) ac )−1 = gacw0(y)g−1 ac by (16), the right side of (17) averages
ρj(gac)R0ρj(gac)∗. Because w0(y) ∈Tz commutes with Rz(ψ), R0 is invariant under the axial
stabilizer ρj(Rz(ψ)), so only n = 0 matrix elements DJ m0(ϕ,β, 0) = e−imϕdJ m0(β) (0 ≤J ≤L,
|m|≤ J) appear. For every nonzero |m|≤ L < N, the N-point trapezoidal sum vanishes
identically: 1 N ∑N−1 a=0 e−imϕa = δm,0. The surviving m = 0 term is dJ 00(β) = PJ(cos β). Because r-
point Gauss–Legendre quadrature integrates all polynomials of degree at most 2r−1 = 4j+1 >L
exactly,
1
2
r∑
c=1
ωcPJ(xc) = 1 2 ∫ 1 −1 PJ(x) dx = δJ,0, 0 ≤J ≤L.
Hence (17) reproduces the Haar integral identically, with positive weights summing to N ·
2/(2N) = 1.
Part 2. For arbitrary wσ(y) without z-torus alignment, the matrix entries of g ↦→
ρj(g)ρj(wσ(y))ρj(g)∗ are linear combinations of DJ mn(ϕ,β,ψ) = e−imϕdJ mn(β)e−inψ (0 ≤J ≤L,
|m|,|n|≤J). Averaging over both ϕa and ψb annihilates all terms with m̸= 0 or n̸= 0, leaving
only dJ 00(β) = PJ(cos β), which the same r-point Gauss–Legendre rule integrates exactly. Finally,
the choice of ± lift in SU(2) is immaterial because −I acts trivially under Adπj.
Remark 4.2 (Necessity of z-torus alignment in (17)). Hypothesis (16) requiring w0(y) ∈ Tz
is strictly necessary for the quadratic frame law (17). Already at j = 1/2 (N = 3, r = 2,
xc = ±1/
√
3, ωc = 1), if one replaces w0 by a non-z-torus element of the same conjugacy class:
1. Taking wx = exp(−iπ 4 σx) (α = π/4, λ1 = 1/3) with kσ = I, the 6-frame average (17) acts
on the Pauli basis (σx,σy,σz) of V1 as

 1/6
√
2/3 0
−
√
2/3 1/6 0
0 0 2/3

̸= 1 3I3,
which is not even self-adjoint, and whose symmetrized part diag(1/6, 1/6, 2/3) still fails to
be isotropic.
2. Taking the actual echo w(1,2,3,4)(y) (whose leading rotation axis approaches ˆy as y→ 0)
with k(1,2,3,4) = I yields the (z,z)-entry 1 − 128y4 + O(y6) on V1, disagreeing with
λ1(y) = 1 − 256 3 y4 + O(y6).
By contrast, the 18-frame order-oblivious rule (18) evaluates to λ1(α)I3 identically for every
conjugacy-class representative.
The product cubatures used in Theorem 4.1 are classical spherical-harmonic rules [6, 7]; we
make no claim of minimal frame cardinality or new spherical designs.
5 Exact link reflection positivity and complete global classifica-
tion
For any Hilbert–Schmidt self-adjoint operator T on End(Vj) and any finite sequence (Xp)P p=0 ⊂
End(Vj) (P ∈ Z≥0), define the site and link reflection forms
S =
P∑
p,q=0
⟨Xp,Tp+qXq⟩HS, L =
P∑
p,q=0
⟨Xp,Tp+q+1Xq⟩HS. (19)
6

--- Page 7 ---
The site form equals
‖‖∑P p=0 TpXp ‖‖2 HS ≥ 0 automatically, while L≥ 0 for all finite data (Xp) if
and only if T ≥ 0 in the operator sense on (End(Vj),⟨·,·⟩HS).
We first record the exact monotonicity and range of the architecture polynomial A(z) from (5).
Its derivative factors as
dA
dz = 128z(16z2 − 6z + 1) = 128z [( 4z− 3 4 )2 + 7 16 ] , (20)
which vanishes at z = 0 and is strictly positive for every z > 0. Furthermore, dz dy =
1√
3 sin(2
√
3 y) > 0 on (0, π 2 √ 3 ). Because z(y) is even and π√ 3 -periodic with reflection symmetry
z( π√ 3 −y) = z(y), every distinct value of (A(y),α(y)) occurs on the fundamental half-period
y ∈ [0,ymax], where ymax := π 2 √ 3 ≈ 0.90690. On [0,ymax], y ↦→ A(y) is a strictly increasing
bijection onto [0,Amax] with
Amax := A
(1
3
)
= 320 81 < 4, qmin := 1 − Amax 2 = −79 81 >−1, (21)
and y↦→α(y) is a strictly increasing bijection onto [0,αmax] with
αmax := arccos
(
−79 81 ) ≈ 2.9189106 <π. (22)
Theorem 5.1 (Maximalconnectedlink-positivewindow). Fix j ∈ 1 2 Z≥1. On the pulse component
attached to y = 0 inside [0,ymax],
Tj,y ≥ 0 ⇐⇒ 0 ≤α(y) ≤ π 4j + 1. (23)
The transfer Tj,y is strictly positive when the upper inequality is strict. Its endpoint yj ∈ (0,ymax)
is the unique solution in [0,ymax] of
A(yj) = 4 sin2
( π
2(4j + 1)
)
. (24)
At y = yj, only the top eigenvalue λ2j(yj) = 0 vanishes; immediately above yj, λ2j(y) < 0.
Proof. For 0 <α< π 4j+1 , every odd multiple (2ℓ + 1)α (0 ≤ℓ≤ 2j) lies in (0,π), so every λℓ(y)
in (12) is strictly positive. At α = π 4j+1 , (4j +1)α = π makes λ2j = 0 while λℓ > 0 for 0 ≤ℓ< 2j.
Immediately above π 4j+1 , sin((4j + 1)α) < 0. Because 4 sin2( π 2(4j+1) ) ≤ 4 sin2(π 6 ) = 1 < 320 81 =
Amax for all j ≥ 1/2, strict monotonicity (20) guarantees a unique solution yj ∈ (0,ymax)
to (24).
We now completely solve the global positivity classification across all spins, resolving the
disconnected-island question left open in v1.
Theorem 5.2 (Complete global link-positivity classification and exact spin-3 cutoff). Fix
j ∈ 1 2 Z≥1.
1. As a function of the class angle α∈ [0,π], the full positivity set Pj := {α∈ [0,π] : λℓ(α) ≥
0 for all 0 ≤ℓ≤ 2j} is exactly the union of two symmetric boundary intervals:
Pj =
[
0, π 4j + 1 ] ∪ [ 4j 4j + 1π,π ] , (25)
with no interior positive islands anywhere in
( π
4j+1 , 4j 4j+1 π ) .
7

--- Page 8 ---
2. Under the tetrahedral pulse map y ∈ [0,ymax] ↦→ α(y) ∈ [0,αmax], the mirror island[ 4j
4j+1 π,αmax
]
is nonempty if and only if
sin
( π
2(4j + 1)
)
≥ 1 9, (26)
which holds if and only if j ∈ { 1 2 , 1, 3 2 , 2, 5 2 , 3} (4j + 1 ≤ 13). In those six cases,
the global link-positive set on [0,ymax] is [0,yj] ∪ [ymir j ,ymax], where ymir j uniquely solves
A(ymir j ) = 4 cos2[π/(2(4j + 1))].
3. For every j ≥ 7 2 (4j + 1 ≥ 15), the mirror island lies strictly beyond αmax, so [0,yj] is the
entire global link-reflection-positive set on [0,ymax].
Proof. Because U2ℓ(−q) = U2ℓ(q) is an even polynomial of q = cos α, we have λℓ(π−α) = λℓ(α)
for every ℓ≥ 0 and α∈ [0,π]. Thus α∈Pj ⇐⇒ π−α∈Pj. By Theorem 5.1, [0, π 4j+1 ] ⊂Pj,
hence [ 4j 4j+1 π,π] ⊂Pj.
Suppose now α∈
( π
4j+1 , π 2 ] . If α∈ (π 3 , π 2 ], then 3α∈ (π, 3π 2 ] gives sin(3α) < 0, so λ1(α) < 0
(and ℓ = 1 ≤ 2j exists because j ≥ 1/2). If instead α ∈
( π
4j+1 , π 3 ] , let ℓ0 ≥ 1 be the smallest
integer such that (2ℓ0 + 1)α > π. Because (4j + 1)α > π, we have ℓ0 ≤ 2j. Minimality of ℓ0
gives (2ℓ0 − 1)α≤π, whence
π < (2ℓ0 + 1)α = (2ℓ0 − 1)α + 2α≤π + 2π 3 = 5π 3 < 2π.
Hence sin((2ℓ0 + 1)α) < 0 and λℓ0 (α) < 0. By the symmetry α↦→π−α, no point of (π 2 , 4j 4j+1 π)
lies in Pj either, proving (25).
Finally, 4j 4j+1 π≤αmax = arccos(−79/81) holdsifandonlyif π 4j+1 ≥π−αmax = arccos(79/81),
i.e., 2 sin2( π 2(4j+1) ) = 1 − cos ( π 4j+1 ) ≥ 1 − 79 81 = 2 81 , which is equivalent to (26). Using 3.1415 <
π < 3.1416 and the elementary bounds x−x3/6 < sin x<x (x> 0), at j = 3 (2(4j + 1) = 26)
we have sin(π/26) > 0.12053 > 1/9 ≈ 0.11111, whereas at j = 7/2 (2(4j + 1) = 30) we have
sin(π/30) <π/30 < 0.10472 < 1/9 (both inequalities are kernel-checked in Lean 4). Monotonicity
of sin(π/(2(4j + 1))) in j completes the proof.
In the strict connected window y∈ (0,yj), define the finite-pulse Osterwalder–Schrader (OS)
transfer Hamiltonian and mass tower
Hj,y := − 1 4y4 log Tj,y, mℓ(y) := − 1 4y4 log λℓ(y), 0 ≤ℓ≤ 2j. (27)
Because sinc(x) = (sin x)/x is strictly decreasing on (0,π], we obtain the strict spectral and
mass ordering
1 = λ0(y) >λ1(y) >···>λ2j(y) > 0, 0 = m0(y) <m1(y) <m2(y) <···<m2j(y) (28)
for all y ∈ (0,yj) (with λ2j(yj) = 0 at the endpoint). In particular, the first nonzero mass
m1(y) is the same function of y for every j ∈ 1 2 Z≥1 whenever y∈ (0,yj). Table 2 records exact
endpoints yj and mirror-island entry points ymir j .
6 Fixed-rank fuzzy-sphere heat flow
Write Lℓ := ℓ(ℓ + 1). Exact small-pulse series expansion of (5) and (12) gives
λℓ(y) = 1 − 128 3 Lℓy4 + 256Lℓy6 + (8192 15 L2 ℓ − 20096 15 Lℓ ) y8 + O(y10), (29)
mℓ(y) = 32 3 Lℓ − 64Lℓy2 + (4096 45 L2 ℓ + 5024 15 Lℓ ) y4 + O(y6). (30)
8

--- Page 9 ---
Table 2: Exact connected link-positive endpoints yj from (24) and mirror-island entry points
ymir j from Theorem 5.2 on [0,ymax] (ymax = π/(2 √ 3) ≈ 0.906899682).
j N = 4j + 1 yj ymir j Mirror island? Rel. err. of (41)
1/2 3 0.455698535295322 0.721700973974776 Yes 4.70 × 10−3
1 5 0.320178428422975 0.803865525614132 Yes 3.55 × 10−3
3/2 7 0.259660967397034 0.839118728713806 Yes 1.48 × 10−3
2 9 0.224049291864104 0.860292529747716 Yes 7.28 × 10−4
5/2 11 0.199948184979076 0.875944766617512 Yes 4.07 × 10−4
3 13 0.182254064678767 0.890665126239150 Yes 2.49 × 10−4
7/2 15 0.168554222428812 — No 1.63 × 10−4
5 21 0.140751807450614 — No 6.01 × 10−5
10 41 0.099304268084316 — No 8.15 × 10−6
20 81 0.070140459670515 — No 1.06 × 10−6
Therefore, for each fixed j ∈ 1 2 Z≥1,
lim
y→0
Hj,y = 32 3 ∆j, ∆j|Vℓ = ℓ(ℓ + 1)IVℓ. (31)
For any t> 0, the limiting spin-j heat trace
Zj(t) := TrEnd(Vj)
(
e−t 32 3 ∆j ) = 2j∑
ℓ=0
(2ℓ + 1)e−(32/3)tℓ(ℓ+1) (32)
converges to the scalar round-sphere heat trace Z∞(t) := ∑∞ ℓ=0(2ℓ + 1)e−(32/3)tℓ(ℓ+1). Setting
b := 32t/3 > 0, K := 2j + 1, and ρ := e−b(2K+1) ∈ (0, 1), we have for every t> 0:
0 ≤Z∞(t) −Zj(t) ≤e−bK(K+1)
(2K + 1
1 −ρ + 2ρ (1 −ρ)2
)
. (33)
Indeed, indexing the tail by ℓ = K + k (k≥ 0) gives ℓ(ℓ + 1) = K(K + 1) + k(2K + 1) + k2 ≥
K(K + 1) + k(2K + 1), and summing ∑∞ k=0(2K + 1 + 2k)ρk yields (33).
7 Double scaling, the sinc phase, and the critical boundary layer
To probe the simultaneous large-spin and small-pulse ultraviolet regime, set
N := 4j + 1, yN := ξ√ N , ξ > 0. (34)
Expanding (5) gives
A(y) = 64y4 − 384y6 + 6976 5 y8 + O(y10), (35)
and because A = 4 sin2(α/2), we obtain α(y) = 8y2 − 24y4 + O(y6), hence
Nα(yN) = 8ξ2 + Oξ(N−1). (36)
Theorem 7.1 (Uniform sinc tower and sharp full-tower phase boundary). Set uN,ℓ := (2ℓ +
1)/N ∈ (0, 1] for 0 ≤ℓ≤ 2j. Uniformly over all 0 ≤ℓ≤ 2j,
λℓ(yN) = sinc(8ξ2uN,ℓ) + Oξ(N−1), sinc(x) := sin x x . (37)
9

--- Page 10 ---
Consequently,
ξc :=
√π
8 (38)
is the sharp boundary for positivity of the entire asymptotic tower: if 0 <ξ <ξc, then λℓ(yN) > 0
for all 0 ≤ℓ≤ 2j and all sufficiently large j; if ξ >ξc, then some rank sector is strictly negative
for all sufficiently large j; at ξ = ξc, λ2j(yN) → 0.
Moreover, for 0 <ξ <ξc, uniformly over 0 ≤ℓ≤ 2j,
mℓ(yN)
N 2 = Φξ(uN,ℓ) + Oξ(N−1), Φξ(u) := −log sinc(8ξ2u) 4ξ4 . (39)
Proof. Rewrite λℓ(yN) = sinc
(
uN,ℓNα(yN)
)
· α(yN) sin α(yN) . Because α(yN) = Oξ(N−1), we have
α(yN)/ sin α(yN) = 1 + Oξ(N−2). Since sinc is globally Lipschitz on R and 0 <uN,ℓ ≤ 1, (36)
yields (37) uniformly in ℓ.
If 0 < ξ < ξc, then 8ξ2 < π, so sinc(8ξ2u) ≥ sinc(8ξ2) > 0 for all u ∈ [0, 1], ensuring
full-tower positivity for large N. If ξ > ξc, put B := 8ξ2 > π and select an interior point
u∗∈ ( π B, min{ 2π B , 1}), where sinc(Bu∗) < 0. Because the grid {uN,ℓ} has mesh 2/N, a rank ℓ
with uN,ℓ arbitrarily close to u∗ is strictly negative for all large N. (Note that λ2j(yN) → sinc(B)
itself alternates sign in successive sinc bands; negativity is asserted for some sector ℓ, not
uniformly for ℓ = 2j.) For 0 <ξ <ξc, λℓ(yN) is uniformly bounded away from zero for large N,
so log is uniformly Lipschitz on its range; dividing by 4y4 N = 4ξ4/N 2 yields (39).
As ξ→ 0, Φξ(u) = 8 3 u2 + O(ξ4u4), matching the fuzzy Laplacian scaling (32/3)ℓ(ℓ + 1)/N 2 ∼
(8/3)u2.
Corollary 7.2 (Ultraviolet heat-trace law). For every 0 <ξ <ξc and every τ > 0,
lim
j→∞
1
N 2 TrEnd(Vj)exp
(
− τ N 2 Hj,ξ/ √ N
)
= 1 2 ∫ 1 0 ue−τΦξ(u) du. (40)
Proof. The left side equals 1 2 ∑2j ℓ=0 2 NuN,ℓe−τmℓ(yN)/N 2 . Uniform convergence (39) on [0, 1]
converts this Riemann sum (with mesh 2/N) into the stated integral.
Series reversion of (24) using (35) gives the asymptotic expansion of the exact connected
endpoint:
yj =
√ π
8N
[
1 + 3π 16N + 401π2 7680N 2 + O(N−3) ] . (41)
The O(N−1) correction resolves the critical boundary layer itself.
Proposition 7.3 (Critical boundary layer). Let ξc =
√
π/8 and define, for any s∈ R,
yN(s) := ξc√ N ( 1 + s N ) . (42)
Then the highest-rank eigenvalue satisfies
lim
N→∞
Nλ2j(yN(s)) = 3π 8 − 2s. (43)
Thus the finite-size sign change occurs at s = 3π/16, matching the leading N−1 shift in (41).
Proof. From α(y) = 8y2 − 24y4 + O(y6) and 8ξ2 c = π, substituting (42) gives
Nα(yN(s)) = 8ξ2 c
(
1 + 2s N ) − 24ξ4 c N + O(N−2) = π + 2π(s− 3π/16) N + O(N−2).
Hence sin(Nα(yN(s))) = − 2π(s−3π/16) N + O(N−2), while N sin α(yN(s)) → π. Since Nλ2j =
N sin(Nα)/(N sin α), taking N →∞ gives (43).
10

--- Page 11 ---
0.0 0.1 0.2 0.3 0.4 0.5
Pulse parameter y
−0.2
0.0
0.2
0.4
0.6
0.8
1.0
Highest-rank eigenvalue λ2j(y)
Connected link-positive endpoints yj
j = 0.5 (N = 3)
j = 1 (N = 5)
j = 2 (N = 9)
j = 5 (N = 21)
0.0 0.2 0.4 0.6 0.8 1.0
Rank fraction u = (2ℓ + 1)/N
0.5
0.6
0.7
0.8
0.9
1.0
Eigenvalue λℓ(yN)
Double scaling at ξ = 0.48 < √ π/8
sinc(8ξ2u) limit
N = 21
N = 41
N = 81
Figure 1: Left: highest-rank eigenvalue λ2j(y) and exact connected endpoints yj (filled circles)
for j ∈{1/2, 1, 2, 5}. Oscillations beyond yj explain why Theorem 5.1 isolates the component
connected to y = 0. Right: uniform convergence of λℓ(yN) to sinc(8ξ2u) at ξ = 0.48 < √ π/8.
8 Poissonized CPTP dynamics and a connected Hilbert–Schmidt
nuclear cutoff
Integer powers Tn j,y are CPTP, whereas fractional spectral powers e−tHj,y need not be CPTP. To
obtain a genuine continuous-time quantum Markov semigroup, fix y∈ R \{0} and define for all
s≥ 0 the Poissonized semigroup
Ps := exp
[ s
4y4 (Tj,y −I)
]
= e−s/(4y4) ∞∑
n=0
(s/(4y4))n
n! Tn j,y. (44)
Being a convergent convex mixture of CPTP maps for every s≥ 0, (Ps)s≥0 is a unital, Hilbert–
Schmidt self-adjoint CPTP semigroup. Its decay rates are
Γℓ(y) := 1 −λℓ(y) 4y4 , 0 ≤ℓ≤ 2j. (45)
Whenever y∈ (0,yj], Eq. (28) implies the strict ordering
0 = Γ0(y) < Γ1(y) < Γ2(y) <···< Γ2j(y), (46)
with Γℓ(y) → 32 3 ℓ(ℓ + 1) as y → 0. (Outside the connected positivity window, Γℓ need not be
strictly increasing in ℓ.)
For M ≥ 1 independent sites, define the connected Hilbert–Schmidt nuclear trace
νM(s) := TrHS
(
P⊗M s ) − 1 =

1 +
2j∑
ℓ=1
(2ℓ + 1)e−sΓℓ(y)


M
− 1. (47)
Theorem 8.1 (Exact connected Hilbert–Schmidt nuclear profile). Fix j ∈ 1 2 Z≥1 and y∈ (0,yj].
For any c∈ R and M >e−c, set sM(c) := (log M + c)/Γ1(y) > 0. Then
lim
M→∞
νM
(
sM(c)
)
= exp
(
3e−c) − 1. (48)
Proof. Because y∈ (0,yj], Eq. (46) gives Γℓ(y)/Γ1(y) > 1 for every 2 ≤ℓ≤ 2j. At s = sM(c),
the ℓ = 1 contribution is 3e− log M−c = 3e−c/M, while for every ℓ≥ 2,
Me−sM(c)Γℓ = e−cΓℓ/Γ1 M 1−Γℓ/Γ1 −→ 0 (M →∞).
Hencethe bracket in (47)equals 1+ 3e−c M +o(M−1), whoseM-th power convergesto exp(3e−c).
11

--- Page 12 ---
−0.5 0.0 0.5 1.0 1.5
Boundary-layer shift s
−2
−1
0
1
2
Scaled top mode N λ2j(yN)
s = 3π 16
Critical boundary layer (Prop. 7.3)
Asymptotic law 3π 8 − 2s
N = 21
N = 81
N = 401
1/2 1 3/2 2 5/2 3 7/2 4 5 6
Spin j
0.0
0.2
0.4
0.6
0.8
1.0
Class angle α/π
j ≤ 3: 1 mirror island j ≥ 7/2: connected only
Global link-positivity set j & cutoff
Connected window [0, π/(4j + 1)]
Mirror island [ 4j 4j + 1π, π]
Reachable mirror (j ≤ 3)
Tetrahedral ceiling αmax /π
Figure 2: Left: convergence of the scaled top eigenvalue Nλ2j(yN(s)) to the critical boundary-
layer law 3π 8 − 2s (Proposition 7.3), crossing zero at s = 3π/16. Right: complete global
link-positivity phase diagram Pj (Theorem 5.2) showing the connected window [0,π/(4j + 1)],
the mirror island [ 4j 4j+1 π,π], and the tetrahedral reach ceiling αmax/π = arccos(−79/81)/π,
which intersects the mirror island if and only if j ≤ 3.
Generic product-channel cutoffs are classical [11]; the architecture-specific content is the
exact rate tower, leading degeneracy 3, and closed profile. We emphasize that (48) is a connected
Hilbert–Schmidt nuclear cutoff, not a trace-distance mixing theorem.
9 Robustness and implementation margins
UnliketotalvariationdistanceagainstHaarmeasure—whichequals 1 foreverydiscreteorientation
set—perturbation bounds adapted directly to the exact finite cubatures of Theorem 4.1 control
realistic weight, alignment, and pulse-generator errors.
Proposition 9.1 (Finite-frame weights, orientations, and Hermitian pulse perturbations). Fix
j ∈ 1 2 Z≥1, y∈ R, and an order σ∈S4. Let (pν,gν) denote either exact finite rule in Theorem 4.1
(for the conditioned rule (17), absorb kσ(y)−1 into gν := h(σ) ac ; for the oblivious rule (18),
gν := gabc), with ideal weights pν ≥ 0, ∑ ν pν = 1. Let (ˆpν, ˆgν) be implemented weights (ˆpν ≥ 0,∑
ν ˆpν = 1) and frames ˆgν ∈ SU(2), and suppose each spin-j kick generator h(j) a (a∈{1, 2, 3, 4})
is perturbed to h(j) a + Ea, where Ea = E∗ a ∈ End(Vj) are Hermitian perturbation matrices.
Define
ην :=
‖‖πj(ˆgν) −πj(gν) ‖‖ ∞, εfr := ∑
ν
|ˆpν −pν| + 4
∑
ν
ˆpνην. (49)
Let ˆWσ,j(y) be the eight-pulse unitary generated by {h(j) a + Ea}, put ˆVν := πj(ˆgν)ˆWσ,j(y)πj(ˆgν)∗,
and define the implemented channel and its explicit adjoint-symmetrized (self-adjoint) counterpart
ˆT (X) := ∑
ν
ˆpνAdˆVν (X), ˆT sym(X) := 1 2 (ˆT + ˆT∗) (X) = 1 2 ∑ ν ˆpν ( AdˆVν (X)+AdˆV ∗ν (X) ) . (50)
Then:
1. If the relative frame rotation g−1 ν ˆgν has physical rotation angle θν ∈ [0,π] along its shortest
SU(2) lift g−1 ν ˆgν = exp(−iθν 2 ˆnν · σ), then ην ≤jθν.
12

--- Page 13 ---
2. Both ˆT and ˆT sym are unital CPTP channels, ˆT sym is Hilbert–Schmidt self-adjoint, and in
induced Hilbert–Schmidt operator norm ∥·∥2→2,
‖‖ˆT sym −Tj,y ‖‖ 2→2 ≤ ‖‖ˆT −Tj,y ‖‖ 2→2 ≤εfr + 4|y| 4∑
a=1
∥Ea∥∞. (51)
In particular, for a uniform generator bound ∥Ea∥∞≤ϵ, the pulse term is at most 16|y|ϵ.
3. For y∈ (0,yj) (the strict connected link-positive window), a sufficient condition for ˆT sym
to remain strictly link reflection positive (hence to admit a well-defined logarithmic OS
Hamiltonian) is
εfr + 4|y|
4∑
a=1
∥Ea∥∞<λ2j(y). (52)
More generally, for any y∈ R, strict positivity of ˆT sym holds whenever the left side of (52)
is strictly less than min0≤ℓ≤2j λℓ(y).
Proof. Write Gν := πj(gν), ˆGν := πj(ˆgν), W := Wσ,j(y), ˆW := ˆWσ,j(y), and Vν := GνWG∗ ν.
Part 1. Because πj(g−1 ν ˆgν) = exp(−iθν ˆnν · J) and ∥ˆnν · J∥∞ = j, integrating d dte−itθν ˆnν·J
over t∈ [0, 1] yields ην = ∥πj(g−1 ν ˆgν) −I∥∞≤jθν.
Part 2. Because each h(j) a and Ea is Hermitian, both e−ith(j) a and e−it(h(j) a +Ea) are unitary
for all t∈ R. By Duhamel’s identity,
e−iy(h(j) a +Ea) −e−iyh(j) a = −i ∫ y
0
e−i(y−t)(h(j) a +Ea)Eae−ith(j) a dt,
and unitarity of the two factors inside the integral gives ∥e−iy(h(j) a +Ea) −e−iyh(j) a ∥∞≤|y|∥Ea∥∞
(and identically for the adjoint pulse e+iy(h(j) a +Ea)). Each kick label a∈{1, 2, 3, 4} occurs twice
in the eight-pulse echo (4), so telescoping over the eight unitary factors yields ∥ˆW −W∥∞≤
2|y|∑4 a=1 ∥Ea∥∞. (Without Hermiticity of Ea, e−it(h(j) a +Ea) need not be unitary and its norm
can grow exponentially.)
Next, telescoping ˆVν −Vν = ( ˆGν −Gν)ˆW ˆG∗ ν + Gν(ˆW −W ) ˆG∗ ν + GνW ( ˆGν −Gν)∗ yields
∥ˆVν −Vν∥∞≤ 2ην + 2|y|
4∑
a=1
∥Ea∥∞.
For any unitaries U,V and any X ∈ End(Vj), ∥UXU∗−VXV∗∥HS = ∥(U−V )XU∗ + VX(U−
V )∗∥HS ≤ 2∥U−V∥∞∥X∥HS, so ∥AdU−AdV∥2→2 ≤ 2∥U−V∥∞. Separating weight and unitary
perturbations via ˆT −Tj,y = ∑ ν(ˆpν −pν)AdVν + ∑ ν ˆpν(AdˆVν − AdVν) and using ∥AdVν∥2→2 = 1 gives
∥ˆT −Tj,y∥2→2 ≤ ∑
ν
|ˆpν −pν| + 4
∑
ν
ˆpνην + 4|y|
4∑
a=1
∥Ea∥∞ = εfr + 4|y|
4∑
a=1
∥Ea∥∞.
Finally, since Tj,y = T∗ j,y and∥A∗∥2→2 = ∥A∥2→2, the triangle inequality gives ∥ˆT sym−Tj,y∥2→2 =
∥ 1 2 ( ˆT −Tj,y) + 1 2 ( ˆT −Tj,y)∗∥2→2 ≤∥ˆT −Tj,y∥2→2, proving (51).
Part 3. For y ∈ (0,yj), Eq. (28) ensures min0≤ℓ≤2j λℓ(y) = λ2j(y) > 0. Because both
ˆT sym and Tj,y are Hilbert–Schmidt self-adjoint, Weyl’s eigenvalue inequality gives λmin( ˆT sym) ≥
λ2j(y) −∥ˆT sym −Tj,y∥2→2 > 0 under (52).
Remark 9.2 (Why the domain restriction y ∈ (0,yj) is essential in (52)). Outside (0,yj),
positivity of λ2j(y) does not guarantee positivity of lower ranks. For example, at j = 1 and
z(y) = 1/4 (A(y) = 2, q(y) = 0, α(y) = π/2), we have λ2 = U4(0)/5 = +1/5 > 0 while
λ1 = U2(0)/3 = −1/3 < 0, so T1,y is not link reflection positive even at zero perturbation.
13

--- Page 14 ---
10 Formalization, reproducibility, and scope boundaries
All code, Lean 4 proofs, tests, numerical data, and vector figure scripts are archived publicly
under the MIT license at:
https://github.com/lluiseriksson/tetrahedral-echoes-fuzzy-sphere-v2 (release
tag v1.0.0).
The verification pipeline separates three independent layers:
1. Standalone zero-Mathlib Lean 4.36.0 formalization: lean/TetrahedralEchoes.
lean, audited via lean/AuditAxioms.lean under -DwarningAsError=true, machine-
checks 36 declarations with 0 sorry, 0 warnings, 0 native_decide, and 0 custom
axioms (depending only on Lean’s standard core axioms propext, Classical.choice,
Quot.sound, or no axioms at all). It proves: a sound bivariate integer polynomial eval-
uator; Lemma 2.1 across all 24 permutations in S4 (lemma_2_1_all24); the identity
q = 1 −A(z)/2; the sum-of-squares positivity and strict monotonicity of A(z) and its
exact range ceiling A(z) ≤ 320/81 on [0, 1/3] (A_strict_mono, A_range_bound); Cheby-
shev parity U2ℓ(−q) = U2ℓ(q) and normalization U2ℓ(±1) = 2ℓ + 1; the exact bandlimit
inequality 2r− 1 > L = 4j; the exact 3 × 3 matrix algebra for the j = 1/2 non-z-torus
counterexample; the rational Taylor bounds proving the spin-3 vs. spin-7/2 mirror-island
cutoff; and the j = 1 outside-window counterexample.
2. AST-audited zero-float exact SymPy verification (src/verify_zero_float.py,
run via pytest -v -W error tests/test_zero_float.py, 6/6 passing): an automated
AST gate verifies zero floating-point literals, zero float/.evalf/N calls, and zero imports
of math/numpy/scipy. In pure rational/algebraic arithmetic it certifies all 24 echoes,
A(z) monotonicity and mirror-island threshold 1/9, exact azimuthal and Gauss–Legendre
quadrature moments through j = 2, exact spin-1/2 matrices for both (17) and (18)
plus both counterexamples in Remark 4.2, exact series (29)–(30) for six ranks, series
reversion (41), and Proposition 7.3.
3. Separated deterministic numerical verification (src/verify_numerical.py, output
in data/numerical_verification.json, and src/generate_figures.py): builds the
full spin-j Liouville superoperators ∑ωπj(U) ⊗πj(U) on End(Vj) and verifies operator-
norm agreement with (12) for both the order-conditioned frame (17) through j = 3 (91
frames, max error 1.72 × 10−15) and the order-oblivious frame (18) through j = 2 (405
frames, max error 1.89 × 10−15), together with Table 2, Proposition 7.3, and Theorem 8.1.
Explicit scope boundaries.
• Link reflection positivity here is finite-dimensional transfer operator positivity on End(Vj),
not an infinite-volume Euclidean quantum field theory or Yang–Mills mass gap.
• The endpoint yj is positive semidefinite (λ2j(yj) = 0); the logarithmic OS Hamiltonian
Hj,y requires strict positivity (y∈ (0,yj)).
• Higher-spin scalarity requires global SU(2) framing (finite exact framing is supplied by
Theorem 4.1); tetrahedral symmetry alone does not suffice.
• The fixed-rank limit (y→ 0, j fixed) and double-scaling limit (N = 4j+1 →∞, y = ξ/
√
N)
do not commute.
• Above ξc =
√
π/8, some rank sector is negative; the top sector itself alternates sign in
successive sinc bands.
14

--- Page 15 ---
• The Poissonized semigroup Ps (s ≥ 0) is CPTP; fractional OS powers e−tHj,y are not
claimed CPTP.
• Theorem 8.1 concerns the connected Hilbert–Schmidt nuclear trace νM(s), not trace-
distance mixing.
11 Conclusion
All 24 complete eight-pulse tetrahedral spin echoes share one exact SU(2) conjugacy class with
quartic invariant A(z) = 512z4 − 256z3 + 64z2 ∈ [0, 320/81]. Global SU(2) framing therefore
erases any ordering law on S4 and solves the channel exactly on every fuzzy sphere End(Vj) via
normalized characters U2ℓ(q)/(2ℓ + 1). Exact positive-weight finite realizations exist at bandlimit
4j with (4j + 1)(2j + 1) frames (requiring z-torus alignment) or (4j + 1)2(2j + 1) order-oblivious
frames.
Beyond fixing the sharp connected link-positive endpoint α(yj) = π/(4j + 1), even parity
of U2ℓ and the tetrahedral reach ceiling αmax = arccos(−79/81) completely classify global
positivity: a single disconnected mirror island exists if and only if j ≤ 3, whereas for all j ≥ 7/2
the connected interval [0,yj] is globally exhaustive. At fixed rank the transfer recovers the fuzzy-
sphere Laplacian; under yN = ξ/√4j + 1 the full tower converges uniformly to sinc(8ξ2u) with
sharp positivity boundary ξc =
√
π/8, an explicit ultraviolet heat trace, and critical boundary-
layer slope 3π/8 − 2s. Poissonization adds a CPTP quantum Markov semigroup with exact
connected Hilbert–Schmidt nuclear profile exp(3e−c) − 1, and Proposition 9.1 supplies explicit
finite-frame and Hermitian-generator stability margins. Open directions include minimizing
exact finite-frame cardinality via spherical t-designs and identifying other balanced polyhedral
pulse architectures with low-degree conjugacy invariants.
AI-assistance disclosure. This manuscript was authored by Lluis Eriksson with AI-assisted
mathematical verification, standalone Lean 4.36.0 formalization, zero-float SymPy scripting,
plotting, and manuscript editing. Every theorem, proof, counterexample, and computational
certificatewascheckedagainstdeterministicmachineoutputs; theauthorretainsfullresponsibility
for all claims and citations.
References
[1] J. Madore. The fuzzy sphere. Classical and Quantum Gravity, 9(1):69–87, 1992.
doi:10.1088/0264-9381/9/1/008.
[2] M. A. Rieffel. Matrix algebras converge to the sphere for quantum Gromov–
Hausdorff distance. Memoirs of the American Mathematical Society, 168(796), 2004.
doi:10.1090/memo/0796, arXiv:math/0108005.
[3] G. Ishiki and T. Matsumoto. Diffeomorphisms on fuzzy sphere. Progress of Theoretical and
Experimental Physics, 2020(1):013B04, 2020. doi:10.1093/ptep/ptz151, arXiv:1904.00308.
[4] M. Al Nuwairan. SU(2)-irreducibly covariant and EPOSIC channels. International Journal
of Mathematics, 25(6):1450048, 2014. doi:10.1142/S0129167X14500487, arXiv:1306.5321.
[5] T. Aschieri, B. Ruba, and J. P. Solovej. SU(2)-equivariant quantum channels: semiclassical
analysis. Communications in Mathematical Physics, 405:207, 2024. doi:10.1007/s00220-024-
05178-1.
[6] J. D. McEwen and Y. Wiaux. A novel sampling theorem on the sphere. IEEE Transactions
on Signal Processing, 59(12):5876–5887, 2011. doi:10.1109/TSP.2011.2166394.
15

--- Page 16 ---
[7] N. Schaeffer. Efficient spherical harmonic transforms aimed at pseudospectral nu-
merical simulations. Geochemistry, Geophysics, Geosystems, 14(3):751–758, 2013.
doi:10.1002/ggge.20071.
[8] K. Osterwalder and R. Schrader. Axioms for Euclidean Green’s functions. Communications
in Mathematical Physics, 31:83–112, 1973. doi:10.1007/BF01645738.
[9] K.Osterwalderand R.Schrader. AxiomsforEuclideanGreen’sfunctions II. Communications
in Mathematical Physics, 42:281–305, 1975. doi:10.1007/BF01608978.
[10] M. Lüscher. Construction of a selfadjoint, strictly positive transfer matrix for Euclidean
lattice gauge theories. Communications in Mathematical Physics, 54:283–292, 1977.
doi:10.1007/BF01614090.
[11] M. J. Kastoryano, D. Reeb, and M. M. Wolf. A cutoff phenomenon for quantum
Markov chains. Journal of Physics A: Mathematical and Theoretical, 45(7):075307, 2012.
doi:10.1088/1751-8113/45/7/075307, arXiv:1111.2123.
[12] L. Eriksson. Sharp costs and exact semigroups from forgotten quantum order.
AIRR Research Record ARR-2026-1PT4297HNX9T4RBD, https://airr.science/papers/
ARR-2026-1PT4297HNX9T4RBD/, 2026.
[13] L. Eriksson. Reflection positivity and exact gap certificates from forgotten quantum order.
AIRR Research Record ARR-2026-3SDH8JSK73925RXK, https://airr.science/papers/
ARR-2026-3SDH8JSK73925RXK/, 2026.
16

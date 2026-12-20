# Sharp Costs and Exact Semigroups from Forgotten Quantum Order

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1PT4297HNX9T4RBD/](https://airr.science/papers/ARR-2026-1PT4297HNX9T4RBD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1PT4297HNX9T4RBD/ARR-2026-1PT4297HNX9T4RBD-v2.pdf](https://airr.science/papers/ARR-2026-1PT4297HNX9T4RBD/ARR-2026-1PT4297HNX9T4RBD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1PT4297HNX9T4RBD` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, Quantum Zeno Dynamics, Inverse Commutator Norm, Qutrit Control, Tetrahedral Depolarization, Echoed Physical Words, Lean 4 Formalization
- **AIRR-RATING-1.4 Screening:** 4.48/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261pt4297hnx9t4rbd.v2](https://n2t.net/ark:/77985/a1arr20261pt4297hnx9t4rbd.v2)

## How to Cite

> Lluis Eriksson (2026). Sharp Costs and Exact Semigroups from Forgotten Quantum Order. AIRR.SCIENCE, ARR-2026-1PT4297HNX9T4RBD (v2). https://airr.science/papers/ARR-2026-1PT4297HNX9T4RBD/

```bibtex
@article{arr_2026_1pt4297hnx9t4rbd,
  author  = {Lluis Eriksson},
  title   = {{Sharp Costs and Exact Semigroups from Forgotten Quantum Order}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1PT4297HNX9T4RBD (v2)},
  url     = {https://airr.science/papers/ARR-2026-1PT4297HNX9T4RBD/},
}
```

## Abstract

A centrally balanced sequence of short Hamiltonian kicks has zero first-order drift within a block-Zeno algebra A = direct-sum_{a=1}^r B(H_a), yet retains an order-dependent second-order commutator holonomy. We close three synthesis, architectural, and implementation gaps in this mechanism, with complete self-contained finite-dimensional proofs accompanied by a standalone Lean 4.36.0 formalization and an AST-audited zero-float symbolic verifier. First, for every traceless Hermitian qutrit target F in M_3(C) with ordered eigenvalues lambda_1 >= lambda_2 >= lambda_3, we solve the inverse Hermitian-commutator problem exactly: kappa(F) = max{lambda_1 - lambda_2, lambda_2 - lambda_3} = ||F||_1/2 + |lambda_2|, giving minimum gauge-invariant balanced three-kick Hilbert-Schmidt action S_{2,min}^2 = 6 sqrt(3)(||F||_1 + 2|lambda_2|) and a middle-eigenvalue multiplier tau(F) in [1, 3/2] attained by explicit weighted shifts and equilateral matrix triangles. Second, among four equal-norm balanced qubit kicks, the forgotten-order curvature gap obeys gap(-Q) <= S^4/108 with equality if and only if the four Bloch vectors form a regular tetrahedron up to O(3); its 24 orders generate {+-4X, +-4Y, +-4Z} four times each, and an explicit inverse-cosine schedule realizes any isotropic unital qubit depolarizing semigroup exactly at every finite step count n >= 1. Third, we derive the diffusion limit directly from complete echoed, pinched physical words at certified diamond-norm rate O(n^{-1/2}) and serial action Theta(n^{3/4}). Under off-block perturbations eta(y h_j + y^{1+beta} v_j) (y >= 0, beta > 0) with fresh polarity, an analytic t-scaling proof establishes an explicit diamond-norm expansion governed by the scalar-quotient action S_full = sum_j dist_infty(h_j, R*1)---supported by a closed-form two-block counterexample showing that the center-quotient action S = sum_j dist_infty(h_j, Z(A)) cannot in general control off-block remainders when non-scalar central terms fail to commute with off-block perturbations---and proves the sharp beta = 1 clock trichotomy with an explicit initial-layer profile of width Theta(n^{-(1-beta)/(1+beta)}).

## Full Text

--- Page 1 ---
Sharp Costs and Exact Semigroups from Forgotten
Quantum Order
Qutrit Extremality, Tetrahedral Depolarization, and Echo–Critical Clock Laws
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
6 December 2026
AIRR Record: ARR-2026-1PT4297HNX9T4RBD (v2) · Code & Lean 4:
sharp-costs-semigroups-forgotten-order-v2 (v1.0.1)
Abstract
A centrally balanced sequence of short Hamiltonian kicks has zero first-order drift within a
block-Zeno algebra A = ⨁r a=1 B(Ha), yet retains an order-dependent second-order commutator
holonomy. We close three synthesis, architectural, and implementation gaps in this mechanism,
with complete self-contained finite-dimensional proofs accompanied by a standalone Lean 4.36.0
formalization and an AST-audited zero-float symbolic verifier.
First, for every traceless Hermitian qutrit target F ∈ M3(C) with ordered eigenvalues
λ1 ≥λ2 ≥λ3, we solve the inverse Hermitian-commutator problem exactly:
κ(F ) := inf
−i[A,B]=F
∥A∥2 ∥B∥2 = max{λ1 −λ2, λ2 −λ3} = ∥F∥1 2 + |λ2|.
Consequently, the minimum gauge-invariant Hilbert–Schmidt action of a balanced three-kick
realization is
S2 2,min = 6 √ 3 ( ∥F∥1 + 2 |λ2| ) .
The middle eigenvalue is therefore an exact, previously missing cost invariant that introduces
a multiplier τ(F ) = 1 + 2 |λ2|/∥F∥1 ∈ [1, 3/2] over the universal trace-norm bound; explicit
weighted shifts and equilateral matrix triangles attain the formula.
Second, among exactly four equal-norm balanced qubit kicks, the forgotten-order curvature
gap obeys the sharp law gap(−Q) ≤S4/108, with equality if and only if the four Bloch vectors
form a regular tetrahedron up to O(3). Its 24 orders generate precisely the six geometric
generators {±4X,±4Y,±4Z}, each four times; hence the finite effective-holonomy twirl is
exactly depolarizing, and an explicit inverse-cosine schedule realizes any isotropic unital
qubit depolarizing semigroup at every finite step count n ≥ 1 with zero ensemble-channel
discretization error.
Third, we derive the diffusion limit directly from complete physical echoed, pinched words
rather than assumed effective holonomies. For any reversal-symmetric order law µ, the
averaged echoed channel obeys Φµ y = E + 4y4QµE + Ry with ∥Ry∥⋄ ≤ (4S)6 |y|6 /720, so
yn(t) = (t/4n)1/4 gives (Φµ yn(t))n → etQµE in diamond norm at explicit rate O(n−1/2) and
serial action Θ(n3/4). Under off-block perturbations η(yhj + y1+βvj) (y ≥ 0, β > 0) with
fresh polarity η∈{−1, +1}, we prove via an analytic scaling parameter t∈ [0, 1] an explicit
diamond-norm expansion governed by the scalar-quotient action Sfull = ∑ j dist∞(hj, R1)—and
exhibit an exact two-block closed-form counterexample proving that the smaller center-quotient
action S = ∑ j dist∞(hj,Z(A)) cannot in general control off-block remainders when non-
scalar central terms fail to commute with off-block perturbations. This yields a sharp clock
trichotomy: irrelevant for β > 1, additive critical dissipation et(Q−L/4)E at β = 1, and Zeno-
projective compression etPQPPE for 0 <β < 1 with an explicit initial-layer profile of width
Θ(n−(1−β)/(1+β)).
1
AIRR.SCIENCE  ·  ARR-2026-1PT4297HNX9T4RBD v2  [Quantum Physics]  6 Dec 2026

--- Page 2 ---
1 Question, Answer, and Scope
Repeated projective measurements can confine quantum evolution to a Zeno algebra rather than
freezing it [1, 2, 3]. In the block-Zeno forgotten-order framework introduced in [4] and developed
alongside [5, 6, 7, 8], a centrally balanced collection of retained kicks
m∑
j=1
hj ∈Z(A) (1)
cancels first-order drift and generates the second-order geometric Hamiltonian
Hσ = −i 2 ∑ 1≤r<s≤m [hσs,hσr], (2)
while uniformly forgetting the kick permutation σ∈Sm generates the frame Laplacian
Q = − 1 24 ∑ 1≤j<k≤m ad2 Cjk, Cjk = i[hj,hk]. (3)
To keep the present manuscript completely self-contained, Proposition 2.1 in Section 2 supplies
short direct proofs of (2)–(3), and Section 3 includes the three-line derivation of the universal
trace-norm bound κ(F ) ≥∥F∥1 /2.
The preceding arbitrary-rank theory [4] left two sharp operational gaps: its Hilbert–Schmidt
lower bound was attained only for sign-paired target spectra, and its forgotten-order semigroup
limit started from assumed effective holonomies e−i
√
t/nHσ rather than complete physical kick-
and-pinching words. The present work resolves both gaps and adds a sharp extremal classification:
1. Exact qutrit inverse-commutator cost and three-kick action (Sections 3–4): away from sign-
paired spectra, trace norm alone underestimates synthesis cost; the exact missing invariant is
the absolute middle eigenvalue |λ2|, producing a multiplicative tax τ(F ) ∈ [1, 3/2] attained
by explicit weighted shifts and equilateral matrix triangles. (Subsequent work [9] generalizes
this exact cost to arbitrary inertia (m, 2).)
2. Global tetrahedral uniqueness and exact finite-step depolarization (Sections 5–6): among four
equal-norm balanced qubit kicks, the regular tetrahedron uniquely maximizes the mixing
gap at S4/108, its 24 orders partition evenly across {±4X,±4Y,±4Z}, and an explicit
inverse-cosine schedule calibrates its effective-holonomy twirl to any isotropic unital qubit
depolarizing semigroup at every finite step count n≥ 1.
3. Complete physical echoed words and the β = 1 off-block clock trichotomy (Sections 7–9):
order/reverse echoes remove the coherent second-order and cubic Magnus branches without
assuming dissipative inverses, producing fourth-order diffusion at certified diamond-norm rate
O(n−1/2) and serial action Θ(n3/4). Adding off-block perturbations η(yhj + y1+βvj) exposes
a sharp β = 1 trichotomy and a subtle structural separation between the center-quotient
action S = ∑ j dist∞(hj,Z(A)) and the scalar-quotient action Sfull = ∑ j dist∞(hj, R1)
(Theorem 8.1 and Proposition 8.2).
Trace-zero matrices are commutators in great generality [10], and commutator norm bounds
and self-commutator characterizations have an extensive operator-theoretic literature [11, 12, 13].
These problems must be distinguished from (7): Weiss [11] minimizes over unrestricted complex
commutator factors for diagonal targets, whereas here both factors are constrained to be Hermitian
(equivalently, one minimizes a single self-commutator factor as in (9)). Commutator product
formulas, randomized product formulas, Magnus parity, Pauli semigroups, and open-system Zeno
limits are likewise established tools [14, 15, 16, 17, 18, 19, 20]. We do not claim priority over those
foundational methods in isolation; our contribution is the exact finite-dimensional theorem chain
linking qutrit commutator extremality, tetrahedral uniqueness and finite calibration, complete
echoed-word convergence, and the off-block β = 1 clock trichotomy.
2

--- Page 3 ---
2 Setup, Resource Conventions, and Self-Contained Preliminaries
LetH = ⨁r a=1 Ha be a finite-dimensional Hilbert space with orthogonal block projections Pa, block-
diagonal algebra A = ⨁r a=1 B(Ha), center Z(A) = span{P1,...,Pr}, and completely positive
trace-preserving (CPTP) pinching channel
E(X) =
r∑
a=1
PaXPa.
Retained kicks are Hermitian operators hj = h∗ j ∈A (j = 1,...,m). Because Z(A) commutes
with every element of A and with E, any shift hj ↦→hj −zj with zj ∈Z(A) leaves Ad(e−iyhj) ⏐⏐ A
unchanged and preserves central balance (1). However, as shown in Section 8, once off-block
perturbations vj with E(vj) = 0 are introduced, only global scalar shifts zj ∈ R1 commute with
vj.
For Hermitian X = X∗ in a d-dimensional block, write ∥X∥2 = (Tr X2)1/2 for the Hilbert–
Schmidt (Frobenius) norm, ∥X∥1 = Tr |X| for the trace norm, and ∥X∥∞ for the operator norm.
We use three distinct, explicitly labeled action functionals tailored to their respective theorems:
S2 =
3∑
j=1
dist2(hj, R1) (three-kick qutrit Hilbert–Schmidt action, Section 4), (4)
S =
m∑
j=1
dist∞(hj,Z(A)) (retained center-quotient operator action, Sections 5 and 7), (5)
Sfull =
m∑
j=1
dist∞(hj, R1) =
m∑
j=1
λmax(hj) −λmin(hj)
2 (scalar-quotient action, Section 8). (6)
Note that 0 ≤S ≤Sfull ≤∑m j=1 ∥hj∥∞, with S = Sfull whenever r = 1 (a single block such as a
qubit hj = vj·σ, where S = Sfull = ∑ j |vj|). All superoperator norms are diamond norms ∥·∥⋄ [20]
unless the Hilbert–Schmidt operator norm ∥·∥2→2 is explicitly indicated. Ideal instantaneous
pinchings E are treated as physical operations assigned zero Hamiltonian action; finite detector
duration and measurement energetics lie outside the model.
Proposition 2.1 (Self-contained derivation of (2) and (3)). Let h1,...,hm ∈A be Hermitian
with central balance B := ∑m j=1 hj ∈Z(A), and let Uσ(y) := e−iyhσm ···e−iyhσ1 for σ∈Sm.
(i) For small y∈ R,
log Uσ(y) = −iyB−iy2Hσ + O(y3), Hσ = −i 2 ∑ 1≤r<s≤m [hσs,hσr] = 1 2 ∑ 1≤r<s≤m Cσrσs,
where Cjk = i[hj,hk] = −Ckj is Hermitian.
(ii) Averaging uniformly over σ∈Sm gives the frame Laplacian
Q := − 1 2m! ∑ σ∈Sm ad2 Hσ = − 1 24 ∑ 1≤j<k≤m ad2 Cjk .
Proof. (i) Repeated application of the Baker–Campbell–Hausdorff (BCH) identity log(eAeB) =
A + B + 1 2 [A,B] + O(∥·∥3) to Uσ(y) = e−iyhσm ···e−iyhσ1 yields
log Uσ(y) = −iy
m∑
r=1
hσr + (−iy)2 2 ∑ 1≤r<s≤m [hσs,hσr] + O(y3) = −iyB−iy2Hσ + O(y3).
Since [hσs,hσr] = iCσrσs, the two expressions for Hσ coincide.
(ii) Write Hσ = 1 2 ∑ j<k sgnσ(j,k) Cjk, where sgnσ(j,k) = +1 if j precedes k in σ and −1
otherwise. Expanding Eσ[ad2 Hσ] over pairs {j <k} and {p<q}:
3

--- Page 4 ---
• If {j,k} = {p,q}, then sgnσ(j,k)2 = 1.
• If {j,k}∩{p,q} = ∅, the relative orders of (j,k) and (p,q) are independent and symmetric,
so Eσ[sgnσ(j,k) sgnσ(p,q)] = 0.
• If {j,k} and {p,q} share a single index a, write the ordered pairs as (a,b) and (a,c) with
b̸= c using antisymmetry Cba = −Cab and sgnσ(b,a) = − sgnσ(a,b). Among the 6 relative
orders of (a,b,c), a precedes both or follows both in 4 orders (product +1) and lies between
b and c in 2 orders (product −1), giving Eσ[sgnσ(a,b) sgnσ(a,c)] = (4 − 2)/6 = 1/3.
Summing over all shared indices a and distinct b,c̸= a yields
Eσ[ad2 Hσ] = 1 4 ∑ j<k ad2 Cjk + 1 12 m∑ a=1 ∑ b,c̸=a
b̸=c
adCab adCac .
By central balance ∑m b=1 hb = B ∈Z(A), every index a satisfies ∑ b̸=aCab = i[ha,B] = 0, hence∑
b̸=a adCab = 0. Completing the square therefore gives
m∑
a=1
∑
b,c̸=a
b̸=c
adCab adCac =
m∑
a=1
(∑
b̸=a
adCab
)2
−
m∑
a=1
∑
b̸=a
ad2 Cab = −2 ∑
j<k
ad2 Cjk .
Substituting back yields Eσ[ad2 Hσ] = ( 1 4 − 2 12 )∑ j<k ad2 Cjk = 1 12 ∑ j<k ad2 Cjk, and multiplying by
− 1 2 establishes (3).
3 The Exact Qutrit Inverse-Commutator Norm
For any traceless Hermitian F = F∗∈Md(C), define its inverse Hermitian-commutator cost
κ(F ) := inf
{
∥A∥2 ∥B∥2 : A = A∗, B = B∗, −i[A,B] = F } . (7)
This quantity is unitarily invariant. Setting C = A + iB gives
CC∗−C∗C = −2i[A,B] = 2F, ∥C∥2 2 = ∥A∥2 2 + ∥B∥2 2 . (8)
Rescaling (A,B) ↦→ (sA,s−1B) (s> 0) preserves F and minimizes ∥A∥2 2 + ∥B∥2 2 at 2 ∥A∥2 ∥B∥2,
yielding the equivalent self-commutator formulation
2κ(F ) = inf
CC∗−C∗C=2F ∥C∥2 2 . (9)
In every dimension d≥ 2, the triangle inequality immediately yields the universal lower bound
2 ∥F∥1 = ∥CC∗−C∗C∥1 ≤∥CC∗∥1 + ∥C∗C∥1 = Tr(CC∗) + Tr(C∗C) = 2 ∥C∥2 2 ,
so κ(F ) ≥∥F∥1 /2. For a qutrit (d = 3), we determine κ(F ) in closed form.
Theorem 3.1 (Exact qutrit commutator cost). Let λ1 ≥λ2 ≥λ3 be the eigenvalues of a traceless
Hermitian qutrit target F ∈M3(C). Then
κ(F ) = max{λ1 −λ2, λ2 −λ3} = ∥F∥1 2 + |λ2|. (10)
Proof. Let C ∈M3(C) satisfy CC∗−C∗C = 2F, and let p1 ≥p2 ≥p3 ≥ 0 be the squared singular
values of C (the common eigenvalues of CC∗ and C∗C). Subtracting p31 from both produces two
positive semidefinite matrices D := CC∗−p31 and E := C∗C−p31 sharing the rank-at-most-two
spectrum (q1,q2, 0), where qj = pj −p3 ≥ 0, and obeying D−E = 2F.
4

--- Page 5 ---
Let µ1 ≥µ2 ≥µ3 be the eigenvalues of 2F = D−E. Since E ≥ 0 and D≥ 0 have eigenvalues
(q1,q2, 0), Weyl’s eigenvalue inequalities for D + (−E) (where −E has eigenvalues (0,−q2,−q1))
give
µ1 ≤q1 + 0 = q1, µ2 ≤q2 + 0 = q2, µ2 ≥ 0 + (−q2) = −q2, µ3 ≥ 0 + (−q1) = −q1.
Therefore both adjacent gaps of 2F satisfy
max{µ1 −µ2, µ2 −µ3}≤q1 + q2 ≤p1 + p2 + p3 = ∥C∥2 2 .
Dividing by 2 and taking the infimum over C via (9) proves κ(F ) ≥ max{λ1 −λ2,λ2 −λ3}.
For attainment, diagonalize F = diag(λ1,λ2,λ3) in an orthonormal basis {|1⟩,|2⟩,|3⟩}.
• If λ2 ≤ 0 (so λ1 ≥ 0 and λ1 −λ2 ≥λ2 −λ3 because λ1 +λ3 = −λ2 ≥ 0 implies λ1 −2λ2 +λ3 =
−3λ2 ≥ 0), set
C =
√
2λ1 |1⟩⟨3| +
√
−2λ2 |3⟩⟨2|. (11)
Direct calculation gives CC∗ = diag(2λ1, 0,−2λ2), C∗C = diag(0,−2λ2, 2λ1), hence (CC∗−
C∗C)/2 = diag(λ1,λ2,−λ1 −λ2) = F, and ∥C∥2 2 = 2(λ1 −λ2).
• If λ2 ≥ 0 (so λ3 ≤ 0 and λ2 −λ3 ≥λ1 −λ2), set
C =
√
2λ2 |2⟩⟨1| +
√
−2λ3 |1⟩⟨3|. (12)
Then CC∗ = diag(−2λ3, 2λ2, 0), C∗C = diag(2λ2, 0,−2λ3), hence (CC∗− C∗C)/2 =
diag(−λ2 −λ3,λ2,λ3) = F, and ∥C∥2 2 = 2(λ2 −λ3).
Finally, tracelessness λ1 + λ2 + λ3 = 0 implies ∥F∥1 /2 = λ1 when λ2 ≤ 0 (giving λ1 −λ2 =
∥F∥1 /2+|λ2|) and ∥F∥1 /2 = −λ3 when λ2 ≥ 0 (giving λ2 −λ3 = ∥F∥1 /2+|λ2|). This establishes
both equalities in (10).
Remark 3.2. The proof of Theorem 3.1 is inherently three-dimensional: subtracting p31 reduces
the problem to a difference of isospectral positive matrices of rank at most two. Generalizing to
higher dimensions requires tracking multiple inertia classes (see [9] for inertia (m, 2)).
4 Sharp Balanced Three-Kick Qutrit Action
Theorem 4.1 (Exact qutrit triangular action). Among all balanced three-kick qutrit loops
(h1,h2,h3) (h1 + h2 + h3 ∈ R1) realizing the geometric Hamiltonian Hgeo := H(1,2,3) = F for a
traceless Hermitian target F ∈M3(C), the gauge-invariant Hilbert–Schmidt action (4) satisfies
inf S2 2 = 12 √ 3 κ(F ) = 6 √ 3 ( ∥F∥1 + 2 |λ2| ) . (13)
The infimum is attained by an equilateral matrix triangle in the real Hilbert space of traceless
Hermitian matrices.
Proof. Subtract scalar parts to obtain traceless Hermitian sides x1,x2,x3 with x1 + x2 + x3 = 0
and S2 = ∥x1∥2 + ∥x2∥2 + ∥x3∥2. Substituting x3 = −x1 −x2 into (2) yields
F = −i 2 ( [x2,x1] + [x3,x1] + [x3,x2] ) = i 2[x1,x2]. (14)
Decompose x2 = cx1 + x⊥ 2 with ⟨x1,x⊥ 2 ⟩HS = 0. Since [x1,cx1] = 0, we have −i[− 1 2 x1,x⊥ 2 ] = F,
so definition (7) yields
κ(F ) ≤ 1 2 ∥x1∥2 ‖‖‖x⊥ 2 ‖‖‖ 2 = ∆,
5

--- Page 6 ---
where ∆ is the Euclidean area of the Hilbert-space triangle with sides (x1,x2,x3). By the sharp
planar triangular isoperimetric inequality, ∆ ≤S2 2/(12 √ 3), with equality only for an equilateral
triangle in its spanning plane. This proves S2 2 ≥ 12 √ 3 κ(F ).
For attainment, take an optimal weighted shift C = A + iB from (11) or (12). Both shifts have
zero diagonal entries in both C and its matrix square C2, so Tr(A) = Tr(B) = 0 (hence x1,x2,x3
are traceless) and Tr(C2) = 0. Expanding Tr((A + iB)2) = (∥A∥2 2 −∥B∥2 2) + 2i⟨A,B⟩HS = 0 gives
∥A∥2 2 = ∥B∥2 2 = 1 2 ∥C∥2 2 = κ(F ), ⟨A,B⟩HS = 0.
Set α :=
√
4/
√
3 and define
x1 = αA, x2 = α
(
−1 2A−
√
3
2 B
)
, x3 = α
(
−1 2A +
√
3
2 B
)
. (15)
Clearly x1 + x2 + x3 = 0, each side has norm ∥xj∥2 = α
√
κ(F ), so S2 2 = 9α2κ(F ) = 12 √ 3 κ(F ),
and
i
2[x1,x2] = −i
√
3
4 α2[A,B] = −i[A,B] = F.
For any nonzero traceless target F ̸= 0, relative to the universal trace-norm lower bound
S2 2,univ = 6 √ 3 ∥F∥1, the exact qutrit cost multiplier is
τ(F ) := ∥F∥1 + 2 |λ2| ∥F∥1 = 1 + 2 |λ2| ∥F∥1 ∈ [ 1, 3 2 ] . (16)
It equals 1 if and only if λ2 = 0 (sign-paired spectrum (a, 0,−a)) and attains 3/2 if and only
if λ1 = λ2 or λ2 = λ3 (spectra (a,a,−2a) or (2a,−a,−a)). For the representative target
F = diag(2,−1,−1), we have ∥F∥1 = 4, |λ2| = 1, κ(F ) = 3, τ(F ) = 3/2, and S2 2,min = 36 √ 3.
Parametrizing traceless qutrit spectra by the dimensionless ratio u = λ2/(λ1 −λ3) ∈ [−1/3, 1/3]
(or equivalently the fixed-spread slice λ1 −λ3 = 3 with λ2 ∈ [−1, 1]), one obtains the closed curve
τ(u) = (1 + 3 |u|)/(1 + |u|) = (3 + 3 |λ2|)/(3 + |λ2|), plotted in Figure 1(a).
5 Global Tetrahedral Uniqueness for Four Equal-Norm Qubit
Kicks
Consider four balanced equal-norm qubit kicks hj = vj ·σ (j = 1, 2, 3, 4), where vj ∈ R3,
|vj| = r > 0, ∑4 j=1 vj = 0, and S = ∑4 j=1 ∥hj∥∞ = 4r. The generator Q in (3) fixes 1 and acts
on traceless Bloch observables w·σ via a real negative semidefinite 3 × 3 matrix −G. Define the
mixing gap gap(−Q) as the smallest eigenvalue of G.
Lemma 5.1 (Cauchy–Binet frame identity). For any four vectors v1,v2,v3,v4 ∈ R3, let M :=∑4
j=1 vjvT j . Then ∑
1≤j<k≤4
(vj ×vk)(vj ×vk)T = cof M. (17)
Proof. Let V ∈ R3×4 have columns v1,v2,v3,v4, so M = VVT. For any indices a,b ∈{1, 2, 3},
let a1 < a2 and b1 < b2 be the complementary row pairs. By the 2 × 2 Cauchy–Binet formula
applied to the rows (a1,a2) and (b1,b2) of V, the (a,b) cofactor of M = VVT equals the sum over
1 ≤ j < k ≤ 4 of the products of the corresponding signed 2 × 2 minors of columns j,k of V,
which are precisely (vj ×vk)a(vj ×vk)b.
Theorem 5.2 (Sharp tetrahedral mixing gap). For four equal-norm balanced qubit kicks with
|vj| = r> 0 and S = 4r,
gap(−Q) ≤ 64r4
27 = S4 108. (18)
Equality holds if and only if v1,v2,v3,v4 are the vertices of a regular tetrahedron centered at the
origin, up to an orthogonal transformation in O(3).
6

--- Page 7 ---
Proof. Since Cjk = i[vj ·σ,vk ·σ] = −2(vj ×vk) ·σ, for any w∈ R3 we have
ad2 Cjk(w·σ) = −16 ( (vj ×vk) × ((vj ×vk) ×w) ) ·σ = 16 ( |vj ×vk|2 w−⟨vj ×vk,w⟩(vj ×vk) ) ·σ.
Inserting this into (3) and applying Lemma 5.1 gives the positive semidefinite Bloch dissipation
matrix
G = −Q
⏐⏐
Bloch = 2 3 [ Tr(cof M) I3 − cof M ] . (19)
Let µ1 ≥µ2 ≥µ3 ≥ 0 be the eigenvalues of M. Then cof M has eigenvalues (µ2µ3,µ1µ3,µ1µ2),
so the eigenvalues of G are 2 3 µ1(µ2 + µ3) ≥ 2 3 µ2(µ1 + µ3) ≥ 2 3 µ3(µ1 + µ2). Hence
gap(G) = 2 3µ3(µ1 + µ2). (20)
Since µ1 + µ2 + µ3 = Tr M = ∑4 j=1 |vj|2 = 4r2, we have 3µ3 ≤ 4r2 and the exact factorization
32r4
9 −µ3(µ1 + µ2) = (4r2 − 3µ3)(8r2 − 3µ3) 9 ≥ 0,
because 4r2 − 3µ3 ≥ 0 and 8r2 − 3µ3 ≥ 4r2 > 0. Multiplying by 2/3 proves (18), with equality if
and only if µ1 = µ2 = µ3 = 4r2/3, i.e., M = (4r2/3)I3.
In the equality case, VVT = (4r2/3)I3 and V 14 = 0 (balance). Hence the 4 × 4 Gram matrix
VTV is a positive semidefinite matrix of rank 3 with nonzero eigenvalue 4r2/3 of multiplicity 3
and kernel span{14}, which uniquely forces
VTV = 4r2
3
(
I4 − 1 4 141T 4 ) .
Thus vj ·vk = −r2/3 for all j ̸= k, which characterizes a regular tetrahedron centered at the origin
up to O(3). Conversely, any regular tetrahedron satisfies M = (4r2/3)I3 and attains (18).
Notice that the orthogonal equality class includes reflections (O(3)); only its SO(3) subgroup
is realized by qubit unitary conjugation, while reflections correspond to unitary conjugation
composed with transposition.
6 Exact Finite-Step Calibration of the Tetrahedral Twirl
Choose the unnormalized regular tetrahedral kicks
h1 = X + Y + Z, h2 = X−Y −Z, h3 = −X + Y −Z, h4 = −X−Y + Z. (21)
Here r =
√
3, S = 4
√
3, and Theorem 5.2 gives gap(−Q) = 64/3.
Proposition 6.1 (Exact S4 geometric-generator orbit). As σ ranges over S4, the geometric
Hamiltonians (2) for (21) take precisely the six values
Hσ ∈{±4X, ±4Y, ±4Z}, (22)
each with multiplicity four.
Proof. Direct substitution of (21) into (2) partitions S4 (writing permutations as four-digit words)
into six classes of size four:
Hσ Permutations σ∈S4 Hσ Permutations σ∈S4
+4X 1324, 2413, 3241, 4132 −4X 1423, 2314, 3142, 4231
+4Y 1432, 2143, 3214, 4321 −4Y 1234, 2341, 3412, 4123
+4Z 1243, 2431, 3124, 4312 −4Z 1342, 2134, 3421, 4213
7

--- Page 8 ---
Order reversal pairs opposite signs in each row; all 24 entries are independently certified in Lean 4
(tetrahedral_S4_orbit_counts) and in the exact symbolic suite.
For u≥ 0, define the effective-holonomy twirl channel
Tu := 1 24 ∑ σ∈S4 Ad ( e−i√uHσ ) . (23)
Theorem 6.2 (Exact finite-step isotropic qubit depolarization). The channel Tu fixes 1 and
scales every Pauli observable P ∈{X,Y,Z} by
η(u) = 1 + 2 cos(8√u) 3 , Tu(ρ) = η(u) ρ + [ 1 −η(u) ] Tr(ρ) 1 2 . (24)
For any decay rate γ ≥ 0, time t≥ 0, and integer step count n≥ 1, define
un(γ,t) := 1 64 arccos2
(
3e−γt/n − 1
2
)
, (25)
where arccos denotes the principal branch in [0,π], giving 0 ≤un <π2/144. Then
Tn un(1) = 1, Tn un(P ) = e−γtP (P ∈{X,Y,Z}). (26)
Proof. Conjugation by e∓4i√uX fixes X and rotates the (Y,Z) plane by angle ±8√u. Averaging
+4X and −4X cancels the sine components, mapping X ↦→ X and (Y,Z) ↦→ cos(8√u)(Y,Z).
Averaging equally over the three axes X,Y,Z by Proposition 6.1 yields (24). Since 0 <e−γt/n ≤ 1,
the argument 1 2 (3e−γt/n − 1) lies in (−1/2, 1], so the principal arccos lies in [0, 2π/3), yielding
0 ≤un <π2/144 and η(un) = e−γt/n. Raising Tun to the n-th power gives (26).
Exactness in Theorem 6.2 applies to the ensemble-averaged effective-holonomy twirl (23), not
to an individual random trajectory or to complete physical kick words. We next analyze the
physical-word implementation directly.
7 Diffusion from Complete Echoed Physical Words
For each retained kick hj ∈A and real pulse scale y∈ R, define the pinched single-kick channel
and ordered word
Tj,y := E◦ Ad(e−iyhj) ◦E, Wσ,y := Tσm,y ◦···◦Tσ1,y. (27)
Let σR = (σm,...,σ1) denote the reversed order and form the physical relative echo
Rσ,y := Wσ,y ◦W∗ σR,y, (28)
where T∗ j,y = E◦ Ad(e+iyhj) ◦E is implemented physically by reversing the sign of hj, so W∗ σR,y =
T∗ σm,y ◦···◦T∗ σ1,y reverses both the order of σR and the signs of the kicks; no inverse of any
dissipative pinching is required. Each macro-step comprises 2m kicks and intervening pinchings.
Let µ be a probability distribution on Sm obeying reversal symmetry
µ(σ) = µ(σR) (∀σ∈Sm), (29)
and define
Φµ y := ∑
σ∈Sm
µ(σ) Rσ,y, Qµ := −1 2 ∑ σ∈Sm µ(σ) ad2 Hσ . (30)
For the uniform distribution µ(σ) = 1/m!, Proposition 2.1(ii) gives Qµ = Q from (3).
8

--- Page 9 ---
Lemma 7.1 (Reversal cancels the linear and cubic echo logarithms). Let h1,...,hm ∈A satisfy
central balance B := ∑m j=1 hj ∈ Z(A), and let Uσ(y) := e−iyhσm ···e−iyhσ1 . Then the Magnus
expansion of log Uσ(y) satisfies
log Uσ(y) = −iyB + y2Ω2,σ + y3Ω3,σ + O(y4),
where Ω2,σ = −iHσ, Ω2,σR = −Ω2,σ, and Ω3,σR = +Ω3,σ. Consequently,
log
(
Uσ(y) UσR(y)∗) = −2iy2Hσ + O(y4). (31)
Proof. Observe that UσR(−y) = e+iyhσ1 ···e+iyhσm = Uσ(y)∗, hence log UσR(−y) = − log Uσ(y).
Comparing coefficients of yk gives Ωk,σR = (−1)k−1Ωk,σ for every k ≥ 1 [16]: odd terms are
invariant under reversal and even terms change sign. Since B ∈Z(A) commutes with every hj
and therefore with every nested commutator Ωk,σ, the operator e−iyB factors out of Uσ(y) and
e+iyB factors out of UσR(y)∗, canceling identically:
Uσ(y)UσR(y)∗ = exp ( y2Ω2,σ + y3Ω3,σ + O(y4) ) exp ( y2Ω2,σ −y3Ω3,σ + O(y4) ) .
In the BCH expansion of the product, the leading commutator between the two exponents is of
order [y2,y2] = O(y4) (in fact [y2Ω2,σ,y2Ω2,σ] = 0, so the first nonvanishing commutator is O(y5)).
Adding the exponents cancels y3Ω3,σ and doubles y2Ω2,σ = −iy2Hσ, proving (31).
Theorem 7.2 (Complete-word forgotten-order diffusion limit). Let S := ∑m j=1 dist∞(hj,Z(A))
as in (5). Under central balance (1) and reversal symmetry (29),
Φµ y = E + 4y4QµE + Ry, ∥Ry∥⋄≤ (4S)6 720 |y|6 (∀y∈ R). (32)
Setting yn(t) := (t/4n)1/4 (t≥ 0, n≥ 1) and gµ := ∥Qµ∥⋄,
‖‖‖(Φµ yn(t))n −etQµE ‖‖‖ ⋄ ≤ 32 45 S6t3/2 √n + g2 µt2 2n egµt/n. (33)
The convergence is uniform for t on compact subsets of [0,∞).
Proof. Replace each hj by a norm-minimizing central shift ˆhj = hj −zj (zj ∈ Z(A),
‖‖‖ˆhj ‖‖‖ ∞ =
dist∞(hj,Z(A))). Since zj ∈Z(A) commutes with A and E, each Tj,y, Rσ,y, and Φµ y is identically
unchanged, and ∑ j ˆhj ∈Z(A) still satisfies central balance.
On A, each retained word is unitary conjugation Wσ,y = Ad(Uσ(y))E, so RσR,y = R∗ σ,y = R−1 σ,y
on A. Reversal symmetry (29) pairs each σ with σR. Writing Rσ,y = eKσ(y)E with Kσ(y) =
−2iy2 adHσ +O(y4) by Lemma 7.1, we obtain
eKσ(y) + e−Kσ(y)
2 E =
(
I + 1 2Kσ(y)2 ) E + O⋄(y6) = ( I− 2y4 ad2 Hσ ) E + O⋄(y6).
Both the cubic and fifth-order terms vanish identically because Kσ(y) has no y3 term and
cosh(Kσ(y)) is even in Kσ(y). Averaging over µ yields the leading terms E + 4y4QµE.
For the remainder, write Rσ,y = ∏2m r=1 ( EeyGrE ) where Gr = ±(−i adˆhj(r) ) satisfies ∥Gr∥⋄ ≤
2
‖‖‖ˆhj(r) ‖‖‖ ∞ . Since ∥E∥⋄ = 1 and ‖‖‖eyGr ‖‖‖ ⋄ = 1 for all y∈ R, differentiating six times with respect to y and applying the multinomial theorem gives
‖‖‖‖‖ d6 dy6 Rσ,y ‖‖‖‖‖ ⋄ ≤ ( 2m∑ r=1 ∥Gr∥⋄ )6 ≤ ( 4 m∑ j=1 ‖‖‖ˆhj ‖‖‖ ∞ )6 = (4S)6.
Taylor’s integral remainder theorem at y = 0 therefore yields ∥Ry∥⋄ ≤ (4S)6 |y|6 /720 (since
6! = 720), proving (32).
9

--- Page 10 ---
Finally, let Ψn := e(t/n)QµE. Both Φµ yn(t) and Ψn are CPTP contractions commuting with E
(as Qµ is a Lindblad generator on A), and Ψn n = etQµE. By telescoping,
‖‖‖(Φµ yn(t))n −etQµE ‖‖‖ ⋄ ≤n ‖‖‖Φµ yn(t) −e(t/n)QµE ‖‖‖ ⋄ ≤n ‖‖‖Ryn(t) ‖‖‖ ⋄ + n ‖‖‖ ( e(t/n)Qµ −I− t nQµ ) E ‖‖‖ ⋄ .
Using yn(t)6 = (t/4n)3/2 = t3/2/(8n3/2) gives
n
‖‖‖Ryn(t) ‖‖‖ ⋄ ≤n· 4096S6 720 · t3/2 8n3/2 = 32 45 S6t3/2 √n ,
while the exponential Taylor remainder gives n
‖‖‖e(t/n)Qµ −I− t nQµ ‖‖‖ ⋄ ≤ g2 µt2 2n egµt/n, proving (33).
No polarity bit is needed in Theorem 7.2: central balance and reversal symmetry alone remove
degrees 1, 2, 3, 5. For the unnormalized tetrahedral kicks (21), Theorem 7.2 gives the complete-
word primitive limit (X,Y,Z) ↦→ e−64t/3(X,Y,Z) at certified rate O(n−1/2) (and (X,Y,Z) ↦→
e−64t/27(X,Y,Z) for the unit-norm rescaling |vj| = 1, plotted in Figure 2(a)).
8 Off-Block Perturbations, Central-Action Lift, and the Critical
Clock
Now perturb each retained kick hj ∈A by a Hermitian off-block term vj = v∗ j satisfying E(vj) = 0.
Fix y≥ 0 and β > 0, and introduce a fresh uniform polarity η∈{−1, +1} per macro-step. Define
the perturbed single-kick channel, ordered word, and physical relative echo explicitly by
T (β,η) j,y := E◦ Ad ( e−iη(yhj+y1+βvj)) ◦E, (34)
W(β,η) σ,y := T (β,η) σm,y ◦···◦T (β,η) σ1,y , R(β,η) σ,y := W(β,η) σ,y ◦ ( W(β,η) σR,y )∗, (35)
where
(
T (β,η) j,y )∗ = E◦Ad ( e+iη(yhj+y1+βvj)) ◦E negates both hj and vj in the adjoint leg (implemented
by inverting the entire physical pulse). Let
ˆΦ(β) y := 1 2m! ∑ σ∈Sm ∑ η∈{−1,+1} R(β,η) σ,y . (36)
Polarity is retained here because the intervening pinchings render W(β,η) σ,y nonunitary on A, so
reversal alone need not cancel odd mixed degrees. Define the positive semidefinite leakage operator
L on A by
L :=
m∑
j=1
E ad2 vj E ⏐⏐ A, ⟨X,LX⟩HS = m∑
j=1
∥[vj,X]∥2 2 ≥ 0. (37)
Crucially, once vj ̸= 0 couples distinct blocks, non-scalar central elements zj ∈ Z(A) \ R1
no longer commute with vj. Accordingly, the remainder bound below is governed by the scalar-
quotient action Sfull = ∑m j=1 dist∞(hj, R1) from (6), rather than the center-quotient action S
from (5).
Theorem 8.1 (Echo-critical expansion via analytic scaling). Assume central balance (1), y≥ 0,
and β > 0. Set Sfull := ∑m j=1 dist∞(hj, R1), V := ∑m j=1 ∥vj∥∞, and z := 4(Sfully + Vy1+β). Then
ˆΦ(β) y = E + 4y4QE−y2+2βLE + R(β) y , (38)
where the remainder obeys the explicit, all-β > 0 diamond-norm bound
‖‖‖R(β) y ‖‖‖ ⋄ ≤ 64S2 fullV 2y4+2β + 128 3 SfullV 3y4+3β + 32 3 V 4y4+4β + z6 720. (39)
10

--- Page 11 ---
Proof. Shift each hj by a global scalar ˜hj := hj −cj1 (cj ∈ R) attaining
‖‖‖˜hj ‖‖‖ ∞ = dist∞(hj, R1).
Because cj1 commutes with all of B(H) (including every vk), replacing hj by ˜hj leaves every
T (β,η) j,y , R(β,η) σ,y , and ˆΦ(β) y identically unchanged, while ∑ j ˜hj ∈Z(A) preserves central balance.
To avoid differentiating the non-smooth power y1+β in y, fix y≥ 0 and β > 0 and introduce
an auxiliary scaling parameter t∈ [0, 1] multiplying every kick Hamiltonian: define
Fσ,η(t) :=
2m∏
r=1
(
Eet(Ar+Br)E ) , F (t) := 1 2m! ∑ σ∈Sm ∑ η∈{−1,+1} Fσ,η(t),
whereeachfactorhasAr = sr(−iηy ad˜hj(r) ) andBr = sr(−iηy1+β advj(r) ) (sr ∈{+1,−1}according
to forward/adjoint leg). Because Fσ,η(t) is a finite product of operator exponentials linear in t,
F (t) is an entire analytic function of t ∈ C for every real β > 0 and y ≥ 0, with F (1) = ˆΦ(β) y .
Expanding F (t) to order 5 at t = 0 gives
ˆΦ(β) y = F (1) =
5∑
k=0
F (k)(0)
k! + 1 5! ∫ 1 0 (1 −t)5F (6)(t) dt.
We evaluate each term:
• k = 0: F (0) = E.
• Odd degrees k ∈{1, 3, 5}: flipping η ↦→−η sends Fσ,η(t) ↦→ Fσ,η(−t), so averaging over
η∈{−1, +1} makes F (t) even in t. Hence F (1)(0) = F (3)(0) = F (5)(0) = 0.
• Key block selection rule: since ˜hj ∈A commutes with every Pa, Ar commutes with E (EAr =
ArE). Since E(vj) = 0, every X ∈A satisfies Pa[vj,X]Pa = PavjPaXPa −PaXPavjPa = 0,
so EBrE = 0. Consequently, any single factor Br placed inside E(Ar + Br)krE with kr = 1
vanishes, and more generally any product containing exactly one factor Br in total vanishes
identically.
• k = 2: split F (2)(0)/2! by bidegree in (A,B). The (2, 0) part vanishes by Theorem 7.2; the
(1, 1) part vanishes by the block selection rule; in the (0, 2) part, two B’s in distinct kicks
are separated by E and vanish, leaving only same-kick pairs ∑2m r=1 1 2 EB2 rE. Since each kick
j appears twice (forward and adjoint) and (srη)2 = 1, this equals −∑m j=1 y2+2βE ad2 vj E =
−y2+2βLE.
• k = 4: split F (4)(0)/4! by the number q∈{0, 1, 2, 3, 4} of B factors. The q = 0 part is purely
retained and equals 4y4QE by Theorem 7.2. The q = 1 part vanishes by the block selection
rule. For q ∈{2, 3, 4}, expanding 1 4! F (4) σ,η (0) by the Leibniz rule and applying ∥E∥⋄ = 1,
∥Ar∥⋄≤ 2y
‖‖‖˜hj(r) ‖‖‖ ∞ , ∥Br∥⋄≤ 2y1+β ‖‖‖vj(r) ‖‖‖ ∞ gives, via the multinomial theorem,
‖‖‖ ( 1 4! F (4)(0) ) q ‖‖‖ ⋄ ≤ 1 4! ( 4 q )( 2m∑ r=1 2y ‖‖‖˜hj(r) ‖‖‖ ∞ )4−q( 2m∑ r=1 2y1+β ‖‖‖vj(r) ‖‖‖ ∞ )q
= 1 24
(
4
q
)
(4Sfully)4−q(4Vy1+β)q.
Evaluating q = 2, 3, 4 yields 6 24 · 256 = 64, 4 24 · 256 = 128 3 , and 1 24 · 256 = 32 3 , giving the first
three terms of (39). (In r ≥ 3 blocks, the q = 3 term cannot be discarded because three
off-block jumps can close a block cycle.)
• k = 6 integral remainder: for every t∈ [0, 1], each factor et(Ar+Br) is a unitary conjugation,
hence
‖‖‖et(Ar+Br) ‖‖‖
⋄
= 1. Differentiating Fσ,η(t) six times with respect to t and using
11

--- Page 12 ---
∥Ar + Br∥⋄≤ 2(y
‖‖‖˜hj(r) ‖‖‖ ∞ + y1+β ‖‖‖vj(r) ‖‖‖ ∞ ) gives
‖‖‖F (6) σ,η (t) ‖‖‖ ⋄ ≤ ( 2m∑ r=1 ∥Ar + Br∥⋄ )6 ≤ ( 4Sfully + 4Vy1+β)6 = z6
uniformly for t∈ [0, 1]. Integrating 1 5! ∫ 1 0 (1 −t)5z6 dt = z6/720 completes (39).
Note that the analytic t-scaling proof also removes an extraneous ez factor from the sixth-order
tail because unitary conjugations have unit diamond norm for all t∈ [0, 1]. The next proposition
shows sharply why Sfull cannot be replaced by the center-quotient action S in Theorem 8.1.
Proposition 8.2 (Necessity of Sfull: exact two-block obstruction). Let H = C ⊕ C with A = C ⊕ C
(diagonal 2 × 2 matrices) and pinching E(X) = diag(X00,X11). For any a ̸= 0, take balanced
central kicks h1 = aσz, h2 = −aσz ∈ Z(A) and off-block perturbations v1 = σx, v2 = 0. Then
S = ∑ j dist∞(hj,Z(A)) = 0, Sfull = 2 |a|, V = 1, Q = 0, and L(diag(p,q)) = 2(p−q)σz. For
every y ≥ 0 and β > 0, writing w = y1+β and Ω = √ a2y2 + w2, the exact echoed channel ˆΦ(β) y
flips |0⟩⟨0|↔|1⟩⟨1| with probability
pecho(y,w) = 2p(1 −p), p := w2 Ω2 sin2 Ω, (40)
and the remainder R(β) y = ˆΦ(β) y − (E−w2LE) satisfies
‖‖‖R(β) y ‖‖‖ ⋄ = 2 ⏐⏐⏐2w2 −pecho(y,w) ⏐⏐⏐ = 4 3a2y4+2β + 16 3 y4+4β + O(y6+2β + y6+4β + y6+6β). (41)
In particular:
(a) Taking h1 = −h2 = diag(1, 0) = 1 2 1 + 1 2 σz (a = 1/2, S = 0, Sfull = 1) gives ‖‖‖R(β) y ‖‖‖ ⋄ =
1
3 y4+2β + O(y4+4β + y6+2β), which exceeds the erroneous S = 0 bound 32 3 y4+4β + (4y1+β)6 720
for all 0 < β < 1 and sufficiently small y > 0 (e.g., at β = 1/4, 1 3 y4.5 > 32 3 y5 for
0 <y < 2−10 = 1/1024 ≈ 9.77 × 10−4).
(b) Taking h1 = −h2 = σz (a = 1, S = 0, Sfull = 2) gives
‖‖‖R(β) y ‖‖‖ ⋄ = 4 3 y4+2β + O(y4+4β + y6+2β),
violating any S = 0 bound for all β > 0 (including β = 2, where 4 3 y8 ≫O(y12)).
By contrast, Theorem 8.1 with Sfull yields 64S2 fullV 2y4+2β = 64y4+2β in (a) and 256y4+2β in (b),
validly bounding both regimes.
Proof. Since h2 = −aσz ∈A and v2 = 0, T (β,η) 2,y = T (β,η)∗ 2,y = E acts as the identity on A. For kick 1,
e−iη(ayσz+wσx) = cos Ω 1−iη sin Ω Ω (ayσz+wσx), soT (β,η) 1,y andT (β,η)∗ 1,y both act onAas the symmetric
two-state flip channel with flip probability p = w2 Ω2 sin2 Ω, independent of η and σ. Composing the
forward and adjoint legs therefore gives a symmetric two-state flip channel with flip probability
pecho = 2p(1 −p). Writing R(β) y = (2w2 −pecho)(E−F) where F(X) = σxE(X)σx, the triangle
inequality gives
‖‖‖R(β) y ‖‖‖ ⋄ ≤ 2 ⏐⏐2w2 −pecho ⏐⏐, attained on |0⟩⟨0|, proving the first equality in (41).
Expanding p = w2 − 1 3 w2(a2y2 + w2) + O(w2Ω4) gives pecho = 2w2 − 2 3 a2y2w2 − 8 3 w4 + O(w2Ω4),
yielding (41).
Now set yn(t) = (t/4n)1/4 (t≥ 0, n≥ 1) and define the effective leakage clock
an(t) := nyn(t)2+2β = 2−(1+β) t(1+β)/2 n(1−β)/2. (42)
Comparing one step ˆΦ(β) yn(t) with the CPTP semigroup step Ψn := e(t/n)Q−(an(t)/n)LE (since Q−αL
is a valid Lindblad generator on A for every α ≥ 0), telescoping over n steps and applying
Theorem 8.1 gives the explicit non-asymptotic estimate
‖‖‖(ˆΦ(β) yn(t))n −etQ−an(t)LE ‖‖‖ ⋄ ≤n ‖‖‖R(β) yn(t) ‖‖‖ ⋄ + n 2 dn(t)2edn(t), (43)
12

--- Page 13 ---
where dn(t) := t n ∥QE∥⋄+ an(t) n ∥LE∥⋄ = O(n−1+n−(1+β)/2). Inspecting every power of n in (43) on
compact t-intervals: ny4+2β n ∝n−β/2, ny4+3β n ∝n−3β/4, ny4+4β n ∝n−β, nz6 n ∝n−1/2 + n−(1+3β)/2,
and ndn(t)2 ∝n−1 + n−β. Taking the slowest decay rate yields
(ˆΦ(β) yn(t))n = etQ−an(t)LE + O⋄ ( n− min{β/2, 1/2}) , (44)
uniformly on compact subsets of [0,∞).
For the singular regime 0 <β < 1, where an(t) →∞, we use a quantitative finite-dimensional
compression estimate.
Lemma 8.3 (Quantitative compression at strong coupling). Let B = B∗≤ 0 and L = L∗≥ 0 act
on a finite-dimensional Hilbert space, let P be the orthogonal projection onto ker L, and assume
L
⏐⏐
(ker L)⊥ ≥λI with λ> 0. Then for all b> 0 and s≥ 0,
‖‖‖es(B−bL) −esPBPP ‖‖‖≤e−bλs + 2 ∥B∥ + s∥B∥2
bλ . (45)
Consequently, es(B−bL) →esPBPP uniformly on every compact interval s∈ [δ,T ] (δ > 0), whereas
convergence at s = 0 is nonuniform whenever P ̸= I.
Proof. Write u(s) = es(B−bL)u(0) in block form u(s) = (x(s),y(s)) ∈PH⊕(I−P )H, and partition
B =
(
B00 B01
B10 B11
)
and L =
(
0 0
0 L1
)
with L1 ≥ λI. Since B ≤ 0, the full evolution u(s) and
diagonal semigroups esB00 and es(B11−bL1) are Hilbert-space contractions, with ‖‖‖es(B11−bL1) ‖‖‖≤
e−bλs. Applying Duhamel’s formula to y′ = (B11 −bL1)y + B10x yields
∥y(s)∥≤e−bλs∥y(0)∥ +
∫ s
0
e−bλ(s−τ) ∥B10∥∥x(τ)∥ dτ ≤e−bλs∥y(0)∥ + ∥B10∥ bλ ∥u(0)∥.
Inserting this into Duhamel’s formula for x′ = B00x + B01y gives
‖‖‖x(s) −esB00 x(0) ‖‖‖≤∥B01∥ ∫ s
0
∥y(τ)∥ dτ ≤∥B01∥ bλ ∥y(0)∥ + s∥B01∥∥B10∥ bλ ∥u(0)∥.
Combining the two components via
‖‖‖u(s) − (esB00 x(0), 0) ‖‖‖ ≤ ‖‖‖x(s) −esB00 x(0) ‖‖‖ + ∥y(s)∥ and
using ∥Bij∥≤∥B∥ proves (45). At s = 0, the left-hand side equals ∥I−P∥, proving nonuniformity
when P ̸= I.
Theorem8.4 (Clocktrichotomyandexplicitinitiallayer). Let P be the Hilbert–Schmidt orthogonal
projection onto
ker L = A∩
m⋂
j=1
{vj}′. (46)
Then the complete perturbed echoed words satisfy, in diamond norm as n→∞,
(ˆΦ(β) yn(t) )n −→



etQE, β > 1, t≥ 0,
et(Q−L/4)E, β = 1, t≥ 0,
etPQPPE, 0 <β < 1, t> 0.
(47)
For β ≥ 1 convergence is uniform on [0,T ]; for 0 <β < 1 convergence is uniform on [δ,T ] for
every δ > 0, but not at t = 0 unless P = I. Moreover, for 0 <β < 1 (with P ̸= I, i.e., L̸= 0) the
initial layer has width Θ(n−(1−β)/(1+β)) and explicit profile
tn(τ) := 4τn−(1−β)/(1+β), (ˆΦ(β) yn(tn(τ)) )n −→e−τ (1+β)/2LE (48)
for every fixed τ ≥ 0.
13

--- Page 14 ---
Proof. For β > 1, an(t) → 0 uniformly on [0,T ], and for β = 1, an(t) = t/4; the first two branches
follow directly from (44).
For 0 < β < 1 and t > 0, write bn(t) := an(t)/t = 2−(1+β)t(β−1)/2n(1−β)/2. Because both Q
and −L are Hilbert–Schmidt self-adjoint and negative semidefinite on A, Lemma 8.3 with B = Q,
L = L, b = bn(t), and s = t applies (with λ> 0 the smallest positive eigenvalue of L, or trivially
P = I if L = 0). Since inft∈[δ,T ] bn(t) = 2−(1+β)T (β−1)/2n(1−β)/2 →∞, we obtain
sup
t∈[δ,T ]
‖‖‖etQ−an(t)L −etPQPP ‖‖‖
2→2
−→ 0.
Equivalence of all norms on the finite-dimensional channel space on A, combined with (44), proves
uniform diamond-norm convergence on [δ,T ].
Finally, for 0 < β < 1 and fixed τ ≥ 0, direct substitution of tn(τ) into yn(t) = (t/4n)1/4
gives yn(tn(τ)) = τ 1/4n−1/(2(1+β)), so an(tn(τ)) = τ (1+β)/2 is constant while tn(τ) ∥Q∥⋄ =
O(n−(1−β)/(1+β)) → 0. Every remainder term in (43) vanishes with an explicit negative ex-
ponent of n:
ny4+2β n = τ 1+β/2 n− 1 1+β, ny4+3β n = τ 1+3β/4 n− 1+β/2 1+β , ny4+4β n = τ 1+βn−1,
ny6 n = τ 3/2 n β−2 1+β, n(y1+β n )6 = τ 3(1+β)/2 n−2, ndn(tn(τ))2 = O(n−1),
where (β− 2)/(1 + β) ∈ (−2,−1/2) < 0 for all 0 <β < 1. Moreover, since both es(Q−(an/tn)L)E
and e−s(an/tn)LE are CPTP contractions on [0,tn(τ)], Duhamel’s formula gives
‖‖‖etn(τ)Q−an(tn(τ))LE−e−τ (1+β)/2LE ‖‖‖
⋄
≤tn(τ) ∥QE∥⋄→ 0,
even when Q and L do not commute. Combining this with (43) yields (48), which smoothly
interpolates from E at τ = 0 to PE as τ →∞.
At the critical clock β = 1, Hilbert–Schmidt self-adjointness and the exact Dirichlet form
−⟨X, (Q−L/4)X⟩HS = 1 24 ∑ j<k ∥[Cjk,X]∥2 2 + 1 4 m∑ j=1 ∥[vj,X]∥2 2 (49)
identify the exact fixed algebra
Fix(Q−L/4) = A∩
⋂
1≤j<k≤m
{Cjk}′∩
m⋂
j=1
{vj}′. (50)
9 The Θ(n3/4) Complete-Word Clock Barrier
The effective holonomy in Theorem 6.2 operates at amplitude scale √un ∼n−1/2. Synthesizing
that holonomy from a balanced physical loop requires the larger kick scale yn ∼n−1/4 because
the geometric holonomy is second order while echoed diffusion is fourth order.
Proposition 9.1 (Serial action of the physical echo). Each macro-step contains two copies of
every retained kick. At yn(t) = (t/4n)1/4, the total retained quotient serial action is
An = 2nyn(t) S =
√
2 St1/4n3/4 (51)
(and An,full =
√
2 Sfull t1/4n3/4 when central offsets are included under off-block coupling). For
S > 0 and t> 0, this grows as Θ(n3/4); when the 2mn kicks are executed sequentially with per-kick
amplitude bounded by Λ and pulse area at least yn(t) dist∞(hj,Z(A)), the total laboratory duration
T satisfies ΛT ≥An =
√
2 St1/4n3/4.
The n3/4 law is not a universal Zeno speed limit: it is the exact resource bill of this complete-
wordarchitecture(second-orderbalancedholonomy, order/reverseecho, fourth-orderaccumulation).
It exceeds the Θ(√n) barrier for a conditioned second-order holonomy, while remaining consistent
with alternative hardware that implements effective Hamiltonians directly.
14

--- Page 15 ---
10 Formal Verification, Zero-Float Certificates, and Numerical
Diagnostics
All algebraic, symbolic, and deterministic numerical claims in this manuscript are verified in the
public MIT-licensed repository sharp-costs-semigroups-forgotten-order-v2 (tag v1.0.1)
across three independent layers:
1. Standalone zero-Mathlib Lean 4.36.0 formalization (lean/ForgottenOrderV2.lean,
audited by lean/AuditAxioms.lean): compiled with lean -DwarningAsError=true with
20 audited declarations, 0 sorry, 0 warnings, 0 native_decide, and 0 custom axioms
(only standard Lean core axioms propext, Classical.choice, Quot.sound, with several
axiom-free theorems). Table 1 summarizes the machine-checked declarations.
2. AST-audited zero-float exact symbolic suite (src/verify_zero_float.py, audited
by tests/test_ast_zero_float.py and tests/test_zero_float.py under pytest -W
error): strictly forbids floating-point literals, float(), evalf, and numerical libraries
(numpy, scipy, math). It verifies in exact SymPy/Fraction arithmetic:
(i) both symbolic qutrit weighted-shift branches (11)–(12) and the equilateral three-kick
loop for F = diag(2,−1,−1) giving κ = 3 and S2 2,min = 36 √ 3;
(ii) the full symbolic 3 × 3 Cauchy–Binet identity (17) for four arbitrary vectors in R3, all
24 permutations of Proposition 6.1, the exact Bloch dissipation matrix G = 64 3 I3, and
the finite-step twirl η(u) = (1 + 2 cos(8√u))/3;
(iii) the complete 8-kick physical echo Taylor expansion through degree 6 for the tetrahedral
kicks (21) without polarity, confirming exact vanishing of degrees 1, 2, 3, 5, exact degree-
4 coefficient −256/3 = 4(−64/3), and exact degree-6 coefficient 512 ≤ (4S)6/720 =
3,145,728/5;
(iv) both two-block central-action counterexamples of Proposition 8.2 (exact leading y4+2β
diamond-norm coefficients 1/3 for diag(1, 0) and 4/3 for σz, strictly dominated by the
revised Theorem 8.1 bounds 64 and 256);
(v) a two-block critical architecture on A = M2(C)⊕M2(C) with retained kicks diag(hj,hj)
from (21) and off-block swap v1 = 4
(
0 I
I 0
)
(v2 = v3 = v4 = 0), whose 8 × 8 matrix of
Q−L/4 has exact spectrum
spec
(
(Q−L/4)
⏐⏐
A
)
=
{
0, −16, −64/3, −112/3
}
with multiplicities (1, 1, 3, 3). (52)
The simple zero eigenvalue certifies a primitive critical semigroup on A.
3. Deterministic numerical diagnostics and vector figures (src/generate_figures.py,
fixed seed 20260810, output in data/numerical_certificates.json): independent of the
analytic proofs and zero-float suite, it tests 256 random traceless qutrit targets (maximum
target residual 8.01 × 10−16, maximum action relative error 1.19 × 10−15), 4,096 random
balanced unit qubit quadrilaterals (maximum sampled gap 2.3526 < 64/27 ≈ 2.3704), exact
finite-step schedules (maximum discrepancy 2.78 × 10−16), complete echoed physical-word
diamond convergence at t = 0.25 for n∈ [4, 256] (fitted tail slope −0.467 approaching −1/2),
the three off-block clock regimes (β ∈{0.5, 1.0, 1.5}), and the Proposition 8.2 violation
curves at β = 1/4 (at y = 10−4, exact remainders 3.87×10−19 for diag(1, 0) and 1.39×10−18
for σz exceed the false S = 0 bound 1.07 × 10−19 by factors of 3.6× and 13.0×).
15

--- Page 16 ---
Table 1: Summary of the 20 zero-Mathlib Lean 4.36.0 declarations compiled with
-DwarningAsError=true (0 sorry, 0 native_decide, 0 custom axioms).
Result Lean 4 declaration(s) in ForgottenOrderV2 Scope verified
Thm. 3.1, Eq. (16) qutrit_gap_eq_trace_plus_mid,
weyl_adjacent_gap_bound, qutrit_tax_bounds,
qutrit_tax_eq_{one,three_halves}_iff
All ordered traceless Q3; exact
[1, 3/2] & equalities
Thms. 3.1–4.1 weighted_shift_{neg,pos}_branch,
equilateral_triangle_identities,
qutrit_example_2_neg1_neg1
Both branches, Tr(C 2) = 0,
F = diag(2, −1, −1) ⇒ 36
√
3
Lem. 5.1, Thm. 5.2 cauchy_binet_2x2, cauchy_binet_four_vectors,
tetrahedral_eigenvalue_bound,
tetrahedral_equality_iff
All 4 vectors in Q3 (3 × 3);
gap ≤ 64r4/27 & isotropy
Prop. 6.1 tetrahedral_S4_orbit_counts,
tetrahedral_frame_properties,
tetrahedral_bloch_gap_exact
All 24 perms (4× each), M =
4I3, G = (64/3)I3
Props. 2.1, 8.2,
Thms. 7.2–8.1, (52)
perm_adjacent_expectation,
echo_and_offblock_constants,
twoblock_counterexample_series,
critical_spectrum_exact
1/3 adjacent mean; 32/45,
64, 128 3 , 32 3 ; counterexamples &
(1, 1, 3, 3) spectrum
11 Scope, Limitations, Revision Notes, and Conclusion
All theorems in this paper are finite-dimensional and assume ideal instantaneous fixed-block
pinchings E with fresh order randomization at every macro-step. Theorem 7.2 requires both
central balance and reversal symmetry; without them a lower-order coherent term survives and
accumulates as √n on the fourth-order clock. In Section 8, off-block perturbations are modeled
as pulse-proportional η(yhj + y1+βvj) (rather than unmodulated static drift), and fresh polarity
η∈{−1, +1} is essential because pinched words are nonunitary. For 0 <β < 1, the true limit is
etPQPPE, not etQPE, unless P commutes with Q. We make no claim regarding infinite-dimensional
unbounded generators, detector energetics, or optimality across arbitrary non-balanced control
architectures.
Summary of v2 revisions. Compared with v1 of ARR-2026-1PT4297HNX9T4RBD, this v2 release
resolves every mathematical and reproducibility gap identified in prior audit: (i) Theorem 8.1
replaces the center-quotient action S with the scalar-quotient action Sfull = ∑ j dist∞(hj, R1),
replaces invalid C6 differentiation in y with an analytic t ∈ [0, 1] scaling proof valid for all
real β > 0 (also tightening the sixth-order tail from ezz6/720 to z6/720), specifies y ≥ 0 and
the perturbed adjoint echo (35) explicitly, and adds Proposition 8.2 characterizing the exact
two-block obstruction; (ii) Proposition 2.1 and Section 3 make the paper fully self-contained;
(iii) typographical and expositional slips in Theorem 6.2, Lemma 7.1, Theorem 7.2, Theorem 8.4,
and Figure 1(a) are corrected; and (iv) a public MIT-licensed repository with 20 Lean 4.36.0
theorems, an AST-audited zero-float SymPy verifier, deterministic numerical diagnostics, and
canonical airr.science references is linked directly.
Within its stated finite-dimensional scope, this manuscript closes three structural problems:
the exact operational cost of the qutrit middle eigenvalue, global tetrahedral uniqueness with
exact finite-step depolarizing calibration, and the complete-word echoed diffusion limit with its
β = 1 off-block trichotomy and Θ(n3/4) clock bill.
AI-Assistance Disclosure
The author used frontier AI coding and mathematical-verification assistants (including OpenAI
Codex and Google Gemini models) for algebraic cross-checks, Lean 4 formalization drafting,
symbolic and numerical code generation, manuscript revision, and layout verification. The author
directed the research programme, adjudicated all mathematical claims and revisions, and remains
16

--- Page 17 ---
−1.00 −0.75 −0.50 −0.25 0.00 0.25 0.50 0.75 1.00
Normalized middle eigenvalue λ2 (slice λ1 − λ3 = 3)
1.0
1.1
1.2
1.3
1.4
1.5
Cost multiplier τ(F) = 1 + 2|λ2|/‖F‖1
(a) Exact qutrit middle-eigenvalue tax (λ1 − λ3 = 3)
Exact τ(F) = 3 + 3|λ2| 3 + |λ2|
256 rescaled random qutrit targets
0.0 0.2 0.4 0.6 0.8 1.0
Empirical quantile
0.0
0.5
1.0
1.5
2.0
2.5
Curvature mixing gap gap(−Q)
(b) Four equal-norm balanced qubit kicks
4,096 balanced unit quadrilaterals
Sharp tetrahedral ceiling 64/27 ≈ 2.3704
Figure 1: Qutrit extremality and tetrahedral gap ceiling. (a) Exact qutrit middle-eigenvalue
tax τ(F ) = 1 + 2 |λ2|/∥F∥1 plotted on the explicitly normalized fixed-spread slice λ1 −λ3 = 3
(λ2 ∈ [−1, 1], equivalently u = λ2/(λ1 −λ3) ∈ [−1/3, 1/3]), together with 256 rescaled deterministic
random traceless qutrit targets verified to 8.0 × 10−16. (b) Empirical quantile distribution of
gap(−Q) across 4,096 balanced equal-norm unit qubit quadrilaterals, bounded strictly by the
sharp tetrahedral ceiling 64/27 of Theorem 5.2.
solely responsible for every theorem, proof, citation, computation, and publication decision. All
formal proofs and deterministic verification scripts are publicly archived for independent audit.
References
[1] B. Misra and E. C. G. Sudarshan. The zeno’s paradox in quantum theory. Journal of
Mathematical Physics, 18(4):756–763, 1977. doi:10.1063/1.523304.
[2] Paolo Facchi and Saverio Pascazio. Quantum zeno dynamics: mathematical and phys-
ical aspects. Journal of Physics A: Mathematical and Theoretical, 41(49):493001, 2008.
doi:10.1088/1751-8113/41/49/493001.
[3] Daniel Burgarth, Paolo Facchi, Vittorio Giovannetti, Hiromichi Nakazato, Saverio Pascazio,
and Kazuya Yuasa. Non-abelian phases from quantum zeno dynamics. Physical Review A,
88(4):042107, 2013. doi:10.1103/PhysRevA.88.042107.
[4] Lluis Eriksson. Matrix isoperimetry and diffusion from forgotten order in block–zeno dy-
namics. AIRR.SCIENCE Record ARR-2026-2JJFS9HNTT87DAGC (v2), 2026. https:
//airr.science/papers/ARR-2026-2JJFS9HNTT87DAGC/.
[5] Lluis Eriksson. Reflection positivity and exact gap certificates from forgotten quantum
order. AIRR.SCIENCE Record ARR-2026-3SDH8JSK73925RXK (v2), 2026. https://airr.
science/papers/ARR-2026-3SDH8JSK73925RXK/.
[6] Lluis Eriksson. Operational curvature of the heisenberg cut: Exact diamond readout, a
discrete stokes law, and sharp action bounds for dissipative zeno holonomy. AIRR.SCIENCE
Record ARR-2026-0FF03PQCTD89KBTM (v2), 2026. https://airr.science/papers/
ARR-2026-0FF03PQCTD89KBTM/.
[7] Lluis Eriksson. Noncommuting block measurements generate quantum diffusion: A three-
obstruction convergence hierarchy, a noncommutative connectivity gap, and exact algebraic
architectures. AIRR.SCIENCE Record ARR-2026-3A3YP2CEH79D4RV0 (v2), 2026. https:
//airr.science/papers/ARR-2026-3A3YP2CEH79D4RV0/.
17

--- Page 18 ---
101 102
Macro-steps n
10−1
2 × 10−2
3 × 10−2
4 × 10−2
6 × 10−2
Diamond distance ‖(Φyn)n − etQ‖ ⋄
(a) Complete echoed words (t = 0.25)
Exact echoed physical word
O(n−1/2) ref (fit slope -0.467)
101 102
Macro-steps n
10−1
2 × 10−2
3 × 10−2
4 × 10−2
6 × 10−2
2 × 10−1
3 × 10−1
4 × 10−1
Operator-norm error on 
(b) Off-block clock trichotomy
β = 0.5 (Zeno-projective etPQPP)
β = 1.0 (critical et(Q − L/4))
β = 1.5 (irrelevant etQ)
10−4 10−3 10−2
Pulse scale y (β = 1/4)
10−19
10−17
10−15
10−13
10−11
10−9
10−7
10−5
Remainder ‖R(1/4) y ‖ ⋄
(c) Necessity of Sfull (Prop. 8.2)
h1 = −h2 = σz (S = 0, Sfull = 2)
4
3y4.5 asymptote
h1 = −h2 = diag(1, 0) (S = 0, Sfull = 1)
1
3y4.5 asymptote
False S = 0 bound 32 3 y5
Figure 2: Complete echoed physical words, off-block clock trichotomy, and necessity of Sfull.
(a) Exact diamond distance
‖‖‖(Φyn)n −etQ ‖‖‖ ⋄ at t = 0.25 for unit-norm tetrahedral kicks showing
the predicted O(n−1/2) decay (tail log-slope −0.467). (b) Operator-norm convergence on A =
M2(C) ⊕M2(C) across all three off-block clock regimes (β ∈{0.5, 1.0, 1.5}). (c) Exact two-
block counterexamples from Proposition 8.2 at β = 1/4: both h1 = −h2 = σz ( 4 3 y4.5) and
h1 = −h2 = diag(1, 0) ( 1 3 y4.5) have S = 0 yet cross decisively above the false S = 0 bound 32 3 y5,
illustrating why Sfull = ∑ j dist∞(hj, R1) is required in Theorem 8.1.
[8] Lluis Eriksson. Tetrahedral echoes on the fuzzy sphere. AIRR.SCIENCE
Record ARR-2026-32DEQJM8W59JXSQT (v2), 2026. https://airr.science/papers/
ARR-2026-32DEQJM8W59JXSQT/.
[9] Lluis Eriksson. The inverse self-commutator cost at inertia (m, 2): A dimension-
free closed formula, block-shift optimizers and a pieri certificate. AIRR.SCIENCE
Record ARR-2026-1K33A7K90T87AREF (v1), 2026. https://airr.science/papers/
ARR-2026-1K33A7K90T87AREF/.
[10] A. A. Albert and B. Muckenhoupt. On matrices of trace zero. Michigan Mathematical
Journal, 4(1):1–3, 1957. doi:10.1307/mmj/1028990168.
[11] Gary Weiss. Commutators of hilbert–schmidt operators ii. Integral Equations and Operator
Theory, 3:574–600, 1980. doi:10.1007/BF01702316.
[12] Albrecht Böttcher and David Wenzel. The frobenius norm and the commutator. Linear
Algebra and its Applications, 429(8–9):1864–1885, 2008. doi:10.1016/j.laa.2008.05.020.
[13] Peng Fan and Che-Kao Fong. Which operators are the self-commutators of compact operators?
Proceedings of the American Mathematical Society, 80(1):58–60, 1980. doi:10.1090/S0002-
9939-1980-0574508-X.
[14] Yu-An Chen, Andrew M. Childs, Mohammad Hafezi, Zhang Jiang, Hwanmun Kim, and Yijia
Xu. Efficient product formulas for commutators and applications to quantum simulation.
Physical Review Research, 4(1):013191, 2022. doi:10.1103/PhysRevResearch.4.013191.
[15] Chi-Fang Chen, Hsin-Yuan Huang, Richard Kueng, and Joel A. Tropp. Con-
centration for random product formulas. PRX Quantum, 2(4):040305, 2021.
doi:10.1103/PRXQuantum.2.040305.
[16] SergioBlanes, FernandoCasas, JoséA.Oteo, andJoséRos. Themagnusexpansionandsomeof
its applications. Physics Reports, 470(5–6):151–238, 2009. doi:10.1016/j.physrep.2008.11.001.
[17] Zbigniew Puchała, Łukasz Rudnicki, and Karol Życzkowski. Pauli semigroups
and unistochastic quantum channels. Physics Letters A, 383(20):2376–2381, 2019.
doi:10.1016/j.physleta.2019.04.057.
18

--- Page 19 ---
[18] Simon Becker, Nilanjana Datta, and Robert Salzmann. Quantum zeno effect in open quantum
systems. Annales Henri Poincaré, 22:3795–3840, 2021. doi:10.1007/s00023-021-01075-8.
[19] I. A. Luchnikov and S. N. Filippov. Quantum evolution in the stroboscopic limit of repeated
measurements. Physical Review A, 95(2):022113, 2017. doi:10.1103/PhysRevA.95.022113.
[20] John Watrous. Semidefinite programs for completely bounded norms. Theory of Computing,
5(11):217–238, 2009. doi:10.4086/toc.2009.v005a011.
19

# Exact Frame-Potential MSE Geometry, Polar-Flow Tightening, Dual Perturbation Pythagoras, and Grassmannian Equi-Isoclinic Erasure Minimax Bounds for Finite and Fusion Frames

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-42N6AAZPF18FF9EB/](https://airr.science/papers/ARR-2026-42N6AAZPF18FF9EB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-42N6AAZPF18FF9EB/ARR-2026-42N6AAZPF18FF9EB-v1.pdf](https://airr.science/papers/ARR-2026-42N6AAZPF18FF9EB/ARR-2026-42N6AAZPF18FF9EB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-42N6AAZPF18FF9EB` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** finite frames, Benedetto-Fickus frame potential, equiangular tight frames, erasure reconstruction, canonical dual perturbation, fusion frames, Grassmannian packing, equi-isoclinic subspaces
- **AIRR-RATING-1.4 Screening:** 3.70/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24652375](https://doi.org/10.5281/zenodo.24652375) · **ARK:** [ark:/77985/a1arr202642n6aazpf18ff9eb.v1](https://n2t.net/ark:/77985/a1arr202642n6aazpf18ff9eb.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Frame-Potential MSE Geometry, Polar-Flow Tightening, Dual Perturbation Pythagoras, and Grassmannian Equi-Isoclinic Erasure Minimax Bounds for Finite and Fusion Frames. AIRR.SCIENCE, ARR-2026-42N6AAZPF18FF9EB (v1). https://airr.science/papers/ARR-2026-42N6AAZPF18FF9EB/ https://doi.org/10.5281/zenodo.24652375

```bibtex
@article{arr_2026_42n6aazpf18ff9eb,
  author  = {Lluis Eriksson},
  title   = {{Exact Frame-Potential MSE Geometry, Polar-Flow Tightening, Dual Perturbation Pythagoras, and Grassmannian Equi-Isoclinic Erasure Minimax Bounds for Finite and Fusion Frames}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-42N6AAZPF18FF9EB (v1)},
  url     = {https://airr.science/papers/ARR-2026-42N6AAZPF18FF9EB/},
  doi     = {10.5281/zenodo.24652375},
}
```

## Abstract

We establish four self-contained, sharp non-asymptotic structural theorems governing frame-potential geometry, gradient-flow tightening, k-erasure reconstruction error, canonical dual stability, and Grassmannian fusion-frame erasure robustness in R^d (d >= 2). First, we prove sharp spectral dispersion bounds and an exact excess-MSE identity bridging the Benedetto-Fickus frame potential to white-noise reconstruction MSE, together with an exact closed-form Bernoulli tightening flow. Second, via the Woodbury-Schur erasure Gram matrix, we derive exact k-erasure MSE penalties and prove the sharp 2-erasure minimax floor 2 d^2 / (m(m - d - 1)), attained iff F is an Equiangular Tight Frame (ETF). Third, we prove an exact row-space orthogonal decomposition for perturbed canonical dual frames yielding Pythagorean Frobenius and operator norm bounds plus exact polar tight-frame approximation distances. Fourth, lifting to equal-weight equal-dimension tight fusion frames in Gr(r, R^d), we derive the exact principal-angle two-node erasure MSE formula and prove the universal Grassmannian minimax floor 2 d^2 / (m(mr - d - r)), attained iff the fusion frame is equi-isoclinic, verified by an explicit 4-plane R^4 witness.

## Full Text

Exact Frame-Potential MSE Geometry, Polar-Flow
Tightening, Dual Perturbation Pythagoras, and
Grassmannian Equi-Isoclinic Erasure Minimax
Bounds for Finite and Fusion Frames
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, sharp non-asymptotic structural theorems governing
frame-potential geometry, gradient-flow tightening, k-erasure reconstruction error, canonical
dual stability, and Grassmannian fusion-frame erasure robustness in Rd (d ≥2). First,
for any sequence of m ≥d unit vectors F ∈Rd×m with frame operator S = FF ⊤and
excess Benedetto–Fickus frame potential E(F) := tr(S2) −m2/d, we prove the sharp spectral
dispersion bound |λk(S) −m/d| ≤
q
d−1
d E(F) (certifying spanning whenever E(F) <
m2
d(d−1),
sharp on hyperplanes), derive the exact excess reconstruction MSE identity MSE(F) −d2
m =
d2
m2 tr(S−1(S −m
d Id)2) with two-sided bounds
d2
m2B E(F) ≤MSE(F) −d2
m ≤
d2
m2AE(F), and
solve the nonlinear tightening gradient flow ˙F = −(S −αId)F in exact closed Bernoulli form
with global Polyak– Lojasiewicz exponential decay. Second, via the Woodbury–Schur erasure
Gram matrix GE = F ⊤
E S−1FE, we derive the exact k-erasure MSE penalty 1
α
Pk
j=1
µj(GE)
1−µj(GE)
for α-tight frames, prove sharp universal lower and coherence-gated upper bounds, and
establish that for all m ≥d + 2 every unit-norm tight frame obeys the sharp 2-erasure
minimax floor max|E|=2(MSE(FEc) −MSE(F)) ≥
2d2
m(m−d−1), attained if and only if F
is an Equiangular Tight Frame (ETF). Third, we prove an exact row-space orthogonal
decomposition for perturbed canonical dual frames eF dual −F dual yielding Pythagorean
Frobenius and operator norm stability bounds without triangle-inequality loss, paired with
the exact polar-factor tight-frame approximation distance. Fourth, lifting to equal-weight
equal-dimension tight fusion frames {Wi}m
i=1 ⊂Gr(r, Rd) (mr ≥d + 2r), we derive the exact
principal-angle two-node erasure MSE formula 2
α
Pr
ℓ=1
α−1+cos2 θℓ
(α−1)2−cos2 θℓand prove the universal
Grassmannian minimax floor max|E|=2(MSE(WEc) −MSE(W)) ≥
2d2
m(mr−d−r), attained if
and only if {Wi} is an equi-isoclinic tight fusion frame—verified explicitly by a closed-form
4-plane witness in R4. All four theorems are verified across 255 randomized and structured
benchmarks with zero violations.
Keywords: finite frames, Benedetto–Fickus frame potential, equiangular tight frames, erasure
reconstruction, canonical dual perturbation, fusion frames, Grassmannian packing, equi-isoclinic
subspaces.
MSC 2020: 42C15, 15A18, 94A12, 52C17, 47A55.
1
Introduction
Redundant linear representations via finite frames F = [f1, . . . , fm] ∈Rd×m (m ≥d ≥2)
and subspace fusion frames {(Wi, vi)}m
i=1 play a central role in resilient signal transmission,
1
AIRR.SCIENCE  ·  ARR-2026-42N6AAZPF18FF9EB v1  [math.FA]  29 Nov 2026


distributed sensor networks, quantum state tomography, and compressive sensing [1, 2, 3, 9].
When a signal x ∈Rd is encoded as y = F ⊤x ∈Rm and reconstructed from additive white
noise y + ξ (E[ξξ⊤] = Im) via the canonical dual frame F dual := S−1F (S := FF ⊤≻0), the
reconstruction mean-squared error is MSE(F) := tr(S−1). By Cauchy–Schwarz, unit-norm
frames (∥fi∥2 = 1, tr(S) = m) minimize MSE(F) uniquely when S = m
d Id—precisely the global
minimizers of the Benedetto–Fickus frame potential FP(F) := tr(S2) [1].
When k measurements or fusion-frame sensor nodes are lost (erased), reconstruction fidelity
depends delicately on the pairwise geometry of the frame vectors or subspaces [3, 4, 2]. Although
Grassmannian packings and equiangular tight frames (ETFs) have long been associated with
worst-case erasure resilience under operator-norm criteria [4, 3, 5, 6], four sharp non-asymptotic
questions have lacked a unified, closed-form treatment:
1. Exact frame-potential-to-MSE bridge and tightening flow (Theorem 2.1): How precisely
does the excess frame potential E(F) = ∥S −m
d Id∥2
F control the spectral condition bounds
(A, B) and the exact excess white-noise MSE MSE(F) −d2
m , and what exact closed-form
trajectory governs the gradient flow toward tight frames?
2. Exact k-erasure MSE penalty and ETF 2-erasure minimax optimality (Theorem 3.1): What
closed-form spectral formula expresses the exact MSE jump MSE(FEc) −MSE(F) after
erasing k vectors, and what sharp universal minimax lower bound governs worst-case
2-erasure MSE over all unit-norm tight frames?
3. Pythagorean canonical dual perturbation and polar tight approximation (Theorem 4.1): Can
perturbations eF dual −F dual of the canonical dual frame be decomposed into two mutually
orthogonal row-space components to eliminate triangle-inequality slack in both Frobenius
and operator norms [8]?
4. Grassmannian equi-isoclinic minimax optimality for fusion-frame node erasures (The-
orem 5.1): For equal-dimension tight fusion frames {Wi}m
i=1 ⊂Gr(r, Rd), how do the
Jordan–Halmos principal angles θ1, . . . , θr determine the exact two-node erasure MSE
penalty, and does the Grassmannian chordal Welch bound [7, 5] yield a universal sharp
minimax floor attained uniquely by equi-isoclinic tight fusion frames?
Notation and Preliminaries
Throughout, d ≥2, m ≥d, and ∥·∥2, ∥·∥op, and ∥·∥F denote the Euclidean vector norm, matrix
spectral (operator) norm, and Frobenius norm, respectively. For a matrix F = [f1, . . . , fm] ∈
Rd×m, its frame operator is S := FF ⊤∈Rd×d with eigenvalues 0 ≤λ1(S) ≤· · · ≤λd(S); F is a
frame if A := λ1(S) > 0, with upper frame bound B := λd(S), canonical dual F dual := S−1F,
range projector PF := F ⊤S−1F (orthogonal projection onto ran(F ⊤)), and white-noise MSE
MSE(F) := tr(S−1) (with the natural convention MSE(F) := +∞whenever S is singular, and
analogously MSE(W) := +∞for any non-spanning fusion-frame operator SW ). A frame is
α-tight if S = αId (α > 0), and a unit-norm tight frame (UNTF) if ∥fi∥2 = 1 for all i ∈[m] and
S = m
d Id.
2
Frame-Potential MSE Geometry and Exact Bernoulli Tight-
ening Flow
For any α > 0 and F ∈Rd×m, define the α-excess frame potential Eα(F) := ∥FF ⊤−αId∥2
F ≥0.
When ∥fi∥2 = 1 for all i ∈[m] and α = m/d, tr(S) = m gives E(F) := Em/d(F) = tr(S2) −m2
d =
FP(F) −m2
d .
2


Theorem 2.1 (Spectral Dispersion, Exact Excess-MSE Identity, and Bernoulli Tightening Flow).
Let d ≥2 and m ≥d.
(a) Sharp spectral dispersion and spanning certificate. For every F = [f1, . . . , fm] ∈
Rd×m with ∥fi∥2 = 1 for all i ∈[m],
m
d −
r
d −1
d
E(F) ≤λ1(S) ≤λd(S) ≤m
d +
r
d −1
d
E(F).
(1)
In particular, E(F) <
m2
d(d−1) guarantees that F spans Rd (S ≻0), and the threshold
m2
d(d−1) is sharp (attained by any unit-norm tight frame supported on a (d −1)-dimensional
hyperplane).
(b) Exact excess-MSE identity and two-sided bounds. If F ∈Rd×m is a unit-norm
frame with frame bounds 0 < A = λ1(S) ≤B = λd(S), then
MSE(F) −d2
m = d2
m2 tr

S−1
S −m
d Id
2
,
(2)
and consequently
d2
m2B E(F) ≤MSE(F) −d2
m ≤
d2
m2A E(F).
(3)
(c) Exact Bernoulli tightening flow and global PL exponential contraction. For any
α > 0 and any initial frame F(0) ∈Rd×m with S(0) = F(0)F(0)⊤≻0 (A0 := λ1(S(0)) >
0), the gradient flow ˙F = −∇F
 1
4Eα(F)

= −(FF ⊤−αId)F exists uniquely for all t ≥0,
keeps S(t) diagonal in the fixed eigenbasis of S(0) with exact closed-form eigenvalues
λk(t) =
α λk(0)
λk(0) + (α −λk(0))e−2αt
(k = 1, . . . , d),
(4)
and satisfies the exact Polyak– Lojasiewicz dissipation law and global exponential contraction
d
dtEα(F(t)) = −4 tr
S(t)(S(t) −αId)2
,
Eα(F(t)) ≤e−4 min{α,A0}t Eα(F(0))
∀t ≥0.
(5)
Proof. (a) Set xk := λk(S)−m
d for k ∈[d], so Pd
k=1 xk = tr(S)−m = 0 and Pd
k=1 x2
k = E(F). For
any fixed index j ∈[d], P
k̸=j xk = −xj, so Cauchy–Schwarz on the remaining d −1 coordinates
gives
E(F) = x2
j +
X
k̸=j
x2
k ≥x2
j +
1
d −1

X
k̸=j
xk


2
=
d
d −1x2
j,
yielding |xj| ≤
q
d−1
d E(F) and hence (1). If E(F) <
m2
d(d−1), then λ1(S) ≥m
d −
q
d−1
d E(F) > 0.
Equality in E(F) =
m2
d(d−1) with λ1(S) = 0 holds whenever S has spectrum ( m
d−1, . . . ,
m
d−1, 0),
achieved by any unit-norm tight frame of m ≥d −1 vectors in Rd−1 × {0} ⊂Rd.
(b) Expanding the trace on the right-hand side of (2) and using tr(S) = m and tr(Id) = d,
d2
m2 tr

S−1

S2 −2m
d S + m2
d2 Id

= d2
m2

m −2m + m2
d2 tr(S−1)

= tr(S−1) −d2
m,
proving (2). Because B−1Id ⪯S−1 ⪯A−1Id and (S −m
d Id)2 ⪰0, taking traces gives (3).
(c) Differentiating S(t) = F(t)F(t)⊤along ˙F = −(S −αId)F gives the autonomous matrix
ODE
˙S = ˙FF ⊤+ F ˙F ⊤= −2(S −αId)S.
3


Writing the spectral decomposition S(0) = U diag(λ1(0), . . . , λd(0))U⊤, the explicit matrix curve
Sex(t) := U diag(λ1(t), . . . , λd(t))U⊤with λk(t) from (4) satisfies the scalar Bernoulli equation
˙λk = −2λk(λk −α) on [0, ∞) (verified directly by differentiating λk(t)−1 = α−1 + (λk(0)−1 −
α−1)e−2αt). By local Lipschitz uniqueness for ˙S = −2(S −αId)S, S(t) = Sex(t) for all t ≥0;
since ∥F(t)∥2
F = tr(S(t)) ≤d max{α, λd(0)} remains uniformly bounded, F(t) cannot blow up
in finite time and exists globally on [0, ∞). Differentiating Eα(F(t)) = tr((S(t) −αId)2) gives
d
dtEα = 2 tr((S −αId) ˙S) = −4 tr(S(S −αId)2). Because each λk(t) in (4) moves monotonically
from λk(0) toward α, we have λk(t) ≥min{α, λk(0)} ≥min{α, A0} for all t ≥0, whence
d
dtEα ≤−4 min{α, A0}Eα; Gr¨onwall’s inequality proves (5).
3
Woodbury k-Erasure MSE Penalty and ETF Minimax Opti-
mality
Given a frame F = [f1, . . . , fm] ∈Rd×m and an erasure index set E ⊂[m] of cardinality |E| = k,
let FE ∈Rd×k and FEc ∈Rd×(m−k) denote the erased and surviving column submatrices, with
surviving frame operator SEc := S−FEF ⊤
E and k×k erasure Gram matrix GE := F ⊤
E S−1FE ⪰0.
Theorem 3.1 (Exact k-Erasure Spectral Penalty and ETF 2-Erasure Minimax Floor). Let
F ∈Rd×m be a frame with frame operator S = FF ⊤≻0 and erasure set E ⊂[m], |E| = k.
(a) Exact Woodbury erasure characterization. The surviving family FEc is a frame
(SEc ≻0) if and only if ∥GE∥op < 1. In this case,
S−1
Ec = S−1+S−1FE(Ik−GE)−1F ⊤
E S−1,
MSE(FEc)−MSE(F) = tr

(Ik −GE)−1F ⊤
E S−2FE

.
(6)
In particular, if F is α-tight (S = αId), then with eigenvalues µ1(GE), . . . , µk(GE) ∈[0, 1),
MSE(FEc) −MSE(F) = 1
α
k
X
j=1
µj(GE)
1 −µj(GE).
(7)
(b) Universal lower bound and coherence-gated upper bound for UNTFs. Suppose F
is a UNTF (m > d, α = m/d) with mutual coherence µ(F) := maxi̸=j |⟨fi, fj⟩|. For any
recoverable k-erasure set E (∥GE∥op < 1),
MSE(FEc) −MSE(F) ≥
kd2
m(m −d),
(8)
with equality if and only if FE is pairwise orthogonal (⟨fi, fj⟩= 0 for all i ̸= j ∈E).
Moreover, if 1 + (k −1)µ(F) < m/d, then every k-erasure set E is recoverable and obeys
max
|E|=k
MSE(FEc) −MSE(F)

≤
kd2
m
m −d(1 + (k −1)µ(F))
.
(9)
(c) Exact 2-erasure penalty and ETF minimax optimality. For any UNTF F ∈Rd×m
with m ≥d + 2 and any pair E = {i, j} (i ̸= j) with cij := |⟨fi, fj⟩|, F{i,j}c is a frame if
and only if cij < m
d −1, with exact MSE penalty
MSE(F{i,j}c) −MSE(F) =
2d2(m −d + dc2
ij)
m
(m −d)2 −d2c2
ij
.
(10)
Consequently, every UNTF with m ≥d + 2 obeys the sharp universal minimax floor
max
|E|=2
MSE(FEc) −MSE(F)

≥
2d2
m(m −d −1),
(11)
4


with equality if and only if F is an Equiangular Tight Frame (|⟨fi, fj⟩| =
q
m−d
d(m−1) for all
i ̸= j).
Proof. (a) Factor SEc = S1/2(Id −MM⊤)S1/2 where M := S−1/2FE ∈Rd×k. Because MM⊤
and M⊤M = GE share the exact same nonzero eigenvalues, SEc ≻0 ⇐⇒∥MM⊤∥op < 1 ⇐⇒
∥GE∥op < 1. When ∥GE∥op < 1, the Woodbury matrix identity directly gives the first formula in
(6); taking traces and using cyclicity tr(S−1FE(Ik −GE)−1F ⊤
E S−1) = tr((Ik −GE)−1F ⊤
E S−2FE)
proves the second. When S = αId, F ⊤
E S−2FE = α−1GE, yielding (7).
(b) For a UNTF (α = m/d), every diagonal entry of GE =
d
mF ⊤
E FE equals d/m, so
1
k
Pk
j=1 µj(GE) = 1
k tr(GE) = d/m. Since ϕ(u) :=
u
1−u is strictly convex on [0, 1) (ϕ′′(u) =
2(1 −u)−3 > 0), Jensen’s inequality gives
d
m
k
X
j=1
µj(GE)
1 −µj(GE) ≥d
m · k ϕ
 d
m

=
kd2
m(m −d),
with equality iff µ1(GE) = · · · = µk(GE) = d/m, i.e., GE = d
mIk, which is pairwise orthogonality
of FE. By Gershgorin’s circle theorem on GE, every eigenvalue satisfies µj(GE) ≤d
m(1 + (k −
1)µ(F)) < 1, whence
d
m
Pk
j=1
µj(GE)
1−µj(GE) ≤
d
m
tr(GE)
1−d
m(1+(k−1)µ(F)) =
kd2
m(m−d(1+(k−1)µ(F))), proving
(9).
(c) For E = {i, j}, GE =
d
m

1
⟨fi, fj⟩
⟨fi, fj⟩
1

has exact eigenvalues µ± =
d
m(1 ± cij), so
∥GE∥op = µ+ < 1 ⇐⇒cij < m
d −1. Substituting µ± into (7) yields
d
m
 
d
m(1 + cij)
1 −d
m(1 + cij) +
d
m(1 −cij)
1 −d
m(1 −cij)
!
= d2
m · (1 + cij)(m −d + dcij) + (1 −cij)(m −d −dcij)
(m −d)2 −d2c2
ij
,
which simplifies directly to (10). Let a := m
d −1 > 0; dividing numerator and denominator
by d2 shows that (10) equals 2d
m
 a(a+1)
a2−c2
ij −1

, which is strictly increasing in c2
ij ∈[0, a2) (and
equals +∞when cij ≥a by our singular-operator convention).
By the Welch bound [7]
(proved in one line from P
i̸=j c2
ij = tr((F ⊤F)2) −m = tr(S2) −m = m(m−d)
d
), there exists
a pair {i, j} with c2
ij ≥c2
W :=
m−d
d(m−1), with equality across all pairs iff F is an ETF. Since
m ≥d + 2 ⇐⇒m(m −d −1) > 0 ⇐⇒c2
W < a2, evaluating (10) at c2
ij = c2
W yields
2d2(m −d)
1 +
1
m−1

m(m −d)
m −d −
d
m−1
 =
2d2m
m
(m −d)(m −1) −d
 =
2d2
m(m −d −1),
proving (11) and its ETF equality characterization.
4
Pythagorean Dual Perturbation and Polar Tight Approxima-
tion
We now quantify the stability of the canonical dual frame F dual = S−1F under additive frame
perturbations eF = F + ∆F and compute the exact Frobenius distance to the manifold of α-tight
frames.
Theorem 4.1 (Orthogonal Dual Perturbation Decomposition and Polar-Factor Tight Approxi-
mation). Let F ∈Rd×m be a frame with frame operator S = FF ⊤⪰AId ≻0, canonical dual
F dual = S−1F, and range projector PF = F ⊤S−1F.
5


(a) Exact row-space orthogonal decomposition and Pythagorean stability. Let ∆F ∈
Rd×m be any perturbation such that eF := F + ∆F is a frame with eS = eF eF ⊤⪰˜AId ≻0
(guaranteed whenever ∥∆F∥op <
√
A, with
p
˜A ≥
√
A −∥∆F∥op), and let eF dual := eS−1 eF
and P eF := eF ⊤eS−1 eF. Then
eF dual −F dual = −eF dual(∆F P eF )⊤F dual + eS−1(∆F)(Im −PF ) =: T1 + T2,
(12)
where T1 and T2 have mutually orthogonal row spaces (T1T ⊤
2 = 0). Consequently,
∥eF dual −F dual∥2
F ≤
1
˜AA
∥∆F P eF ∥2
F + 1
˜A2 ∥∆F(Im −PF )∥2
F ,
(13)
∥eF dual −F dual∥op ≤
s
∥∆F P eF ∥2op
˜AA
+ ∥∆F(Im −PF )∥2op
˜A2
≤
p
A + ˜A
˜A
√
A
∥∆F∥op.
(14)
(b) Exact polar-factor tight-frame approximation. For any α > 0, the unique Frobenius-
closest α-tight frame to F is the polar factor W∗:= √α S−1/2F, with exact squared
distance
min
WW ⊤=αId
∥F −W∥2
F = ∥F −W∗∥2
F =
d
X
k=1
p
λk(S) −√α
2 ≤
Eα(F)
√
A + √α
2 .
(15)
Minimizing (15) over α > 0 uniquely selects α∗:=
 1
d
Pd
k=1
p
λk(S)
2.
Proof. (a) Because F(Im −PF ) = F −FF ⊤S−1F = 0, we have eF(Im −PF ) = (∆F)(Im −PF ).
Left-multiplying eF dual −F dual by eS = eF eF ⊤yields
eS( eF dual−F dual) = eF
Im−eF ⊤S−1F

= eF
Im−PF −(∆F)⊤S−1F

= −eF(∆F)⊤F dual+(∆F)(Im−PF ).
Left-multiplying by eS−1 and noting eF dual = eF dualP eF gives (12). Since F dualPF = F dual and
PF (Im −PF ) = 0, we have T1T ⊤
2 = 0 identically. Hence ∥T1 + T2∥2
F = ∥T1∥2
F + ∥T2∥2
F and
∥T1+T2∥2
op = ∥T1T ⊤
1 +T2T ⊤
2 ∥op ≤∥T1∥2
op+∥T2∥2
op. Using ∥eF dual∥op ≤˜A−1/2, ∥F dual∥op ≤A−1/2,
∥eS−1∥op ≤˜A−1, and ∥XY Z∥F ≤∥X∥op∥Y ∥F ∥Z∥op proves (13) and (14) (with ∥P eF ∥op ≤1,
∥Im −PF ∥op ≤1).
(b) For any W ∈Rd×m with WW ⊤= αId, ∥F −W∥2
F = tr(S) + dα −2 tr(F ⊤W). Let
F = UΣV ⊤be the thin SVD with Σ = diag(
p
λ1(S), . . . ,
p
λd(S)) ≻0 and V ∈Rm×d isometric
(V ⊤V = Id), so W∗= √α UV ⊤.
Choosing V⊥∈Rm×(m−d) so that [V, V⊥] ∈O(m) and
writing W = √α U(MV ⊤+ NV ⊤
⊥) with M := α−1/2U⊤WV ∈Rd×d and N := α−1/2U⊤WV⊥∈
Rd×(m−d), the tightness condition WW ⊤= αId gives MM⊤+ NN⊤= Id. Hence ∥M∥op ≤1,
so Mkk ≤1 for every k ∈[d] with equality for all k if and only if M = Id, which forces
NN⊤= Id −MM⊤= 0 and thus N = 0 and W = W∗. Consequently,
tr(F ⊤W) = √α
d
X
k=1
p
λk(S) Mkk ≤√α
d
X
k=1
p
λk(S),
with unique equality at W = W∗.
Thus ∥F −W∗∥2
F = Pd
k=1(λk(S) + α −2
p
αλk(S)) =
Pd
k=1(
p
λk(S) −√α)2. Multiplying and dividing each summand by (
p
λk(S) + √α)2 ≥(
√
A +
√α)2 gives (15). Differentiating P
k(√λk −t)2 in t = √α > 0 gives the unique minimizer
t∗= 1
d
P
k
√λk.
6


5
Fusion Frames: Exact Principal-Angle Erasure and Grassman-
nian Minimax
Let {(Wi, vi)}m
i=1 be a fusion frame in Rd [2]: m subspaces Wi ⊂Rd of dimensions ri ≥1 with
orthogonal projections Pi = UiU⊤
i
(Ui ∈Rd×ri, U⊤
i Ui = Iri) and positive weights vi > 0 such
that the fusion frame operator SW := Pm
i=1 v2
i Pi ≻0. When a subset E ⊂[m] of sensor nodes
fails (total erased dimension RE := P
i∈E ri), let UE := [Ui]i∈E ∈Rd×RE, Dv := L
i∈E viIri, and
define the block erasure Gram matrix Gfus
E := DvU⊤
E S−1
W UEDv ∈RRE×RE.
Theorem 5.1 (Principal-Angle Two-Node Erasure Penalty and Grassmannian Equi-Isoclinic
Minimax). Let {(Wi, vi)}m
i=1 be a fusion frame in Rd with fusion frame operator SW ≻0 and
MSE(W) := tr(S−1
W ).
(a) Exact block-Schur node-erasure formula. Erasing node subset E ⊂[m] leaves a
spanning fusion frame (SW,Ec := SW −P
i∈E v2
i Pi ≻0) if and only if ∥Gfus
E ∥op < 1.
Whenever SW = αId is α-tight and ∥Gfus
E ∥op < 1,
MSE(WEc) −MSE(W) = 1
α tr

Gfus
E
IRE −Gfus
E
−1
.
(16)
(b) Exact principal-angle two-node formula and Grassmannian minimax theorem.
Suppose vi = 1 and dim(Wi) = r ≥1 for all i ∈[m], SW = αId with α = mr
d , and
mr ≥d + 2r (the necessary dimension condition (m −2)r ≥d for 2-node erasures to
span Rd; in particular mr > d + r). For any distinct pair E = {i, j} whose subspaces
Wi, Wj ∈Gr(r, Rd) have Jordan–Halmos principal angles 0 ≤θ1 ≤· · · ≤θr ≤π/2
(cos θℓ= σℓ(U⊤
i Uj)), W{i,j}c is a fusion frame if and only if cos θ1 < α −1, with exact
MSE penalty
MSE(W{i,j}c) −MSE(W) = 2
α
r
X
ℓ=1
α −1 + cos2 θℓ
(α −1)2 −cos2 θℓ
.
(17)
Moreover, every equal-weight equal-dimension tight fusion frame with mr ≥d + 2r obeys
the sharp universal Grassmannian minimax floor
max
|E|=2
MSE(WEc) −MSE(W)

≥
2d2
m(mr −d −r),
(18)
with equality if and only if {W1, . . . , Wm} is an equi-isoclinic tight fusion frame, i.e.,
PiPjPi =
mr−d
d(m−1)Pi for every i ̸= j (all r principal angles between every distinct pair
coincide with arccos
q
mr−d
d(m−1)).
(c) Explicit equi-isoclinic attainment witness in R4. For d = 4, r = 2, m = 4 (α = 2),
the four 2-planes spanned by U1 =
I2
0

and Uk+2 =
1
√
3
I2
√
2R(2πk/3)

(k ∈{0, 1, 2}, where
R(φ) ∈SO(2) is planar rotation by φ) form an equi-isoclinic tight fusion frame with
cos2 θℓ(Wi, Wj) ≡
1
3 for all i ̸= j and ℓ∈{1, 2}, attaining (18) with exact equality
MSE(W{i,j}c) −MSE(W) = 4 for every pair {i, j}.
Proof. (a) Applying Theorem 3.1(a) to the composite frame F := [v1U1, . . . , vmUm] ∈Rd×P
i ri
(whose frame operator is SW and erased submatrix is UEDv) immediately establishes ∥Gfus
E ∥op < 1
and (16).
(b) For E = {i, j} with vi = vj = 1, SW = αId, let U⊤
i Uj = LΣR⊤be the SVD with
orthogonal L, R ∈O(r) and Σ = diag(cos θ1, . . . , cos θr). Conjugating the 2r × 2r erasure Gram
matrix by diag(L, R) ∈O(2r) yields
diag(L⊤, R⊤) Gfus
{i,j} diag(L, R) = 1
α
Ir
Σ
Σ
Ir

,
7


which decouples into r orthogonal 2 × 2 blocks
1
α

1
cos θℓ
cos θℓ
1

having exact eigenvalues
1±cos θℓ
α
(ℓ= 1, . . . , r). Thus ∥Gfus
{i,j}∥op = 1+cos θ1
α
< 1
⇐⇒
cos θ1 < α −1, and summing
1
α

(1+cos θℓ)/α
1−(1+cos θℓ)/α +
(1−cos θℓ)/α
1−(1−cos θℓ)/α

over ℓ= 1, . . . , r proves (17).
Setting a := α −1 = mr−d
d
> 0, each summand in (17) equals f(cos2 θℓ) where
f(u) := a + u
a2 −u = a(a + 1)
a2 −u −1,
u ∈[0, a2).
Direct differentiation gives f′(u) =
a(a+1)
(a2−u)2 > 0 and f′′(u) =
2a(a+1)
(a2−u)3 > 0, so f is strictly
increasing and strictly convex on [0, a2). Next, we verify the Grassmannian chordal Welch bound
[5] in two lines: because Pm
i=1 Pi = αId and tr(PiPj) = ∥U⊤
i Uj∥2
F = Pr
ℓ=1 cos2 θℓ(Wi, Wj) with
tr(P 2
i ) = r,
X
i̸=j
r
X
ℓ=1
cos2 θℓ(Wi, Wj) = tr(S2
W ) −mr = dα2 −mr = mr(mr −d)
d
.
Dividing by the m(m −1) ordered pairs yields maxi̸=j ¯uij ≥u∗:=
mr−d
d(m−1), where ¯uij :=
1
r
Pr
ℓ=1 cos2 θℓ(Wi, Wj). Note that mr > d+r ⇐⇒m(mr−d−r) > 0 ⇐⇒(mr−d)(m−1)−d >
0 ⇐⇒u∗< a2. Pick a pair {i, j} with ¯uij ≥u∗: if cos θ1 ≥a then the erasure is unrecoverable
(+∞); otherwise cos2 θℓ∈[0, a2) for all ℓ, and by Jensen’s inequality and monotonicity of f,
2
α
r
X
ℓ=1
f(cos2 θℓ) ≥2r
α f(¯uij) ≥2r
α f(u∗).
Evaluating f(u∗) using (mr −d)(m −1) −d = m(mr −d −r) gives
2r
α f(u∗) = 2d
m ·
mr−d
d
1 +
1
m−1

mr−d
d
 mr−d
d
−
1
m−1
 = 2d
m ·
d m
(mr −d)(m −1) −d =
2d2
m(mr −d −r),
proving (18). Because f is strictly convex and strictly increasing, equality across all pairs
holds iff ¯uij = u∗for all i ̸= j and cos2 θ1 = · · · = cos2 θr = u∗within every pair—precisely
U⊤
i UjU⊤
j Ui = u∗Ir, i.e., PiPjPi = u∗Pi for all i ̸= j.
(c) Directly, U⊤
k Uk = I2 for all k ∈{1, 2, 3, 4}. Since I2 + R(2π/3) + R(4π/3) = 0 and
R(±2π/3) + R(∓2π/3) = −I2, summing UkU⊤
k gives diag(2I2, 2I2) = 2I4 (with off-diagonal
blocks
√
2
3
P2
k=0 R(2πk/3) = 0 and its transpose). Furthermore, U⊤
1 Uk+2 =
1
√
3I2, and for
0 ≤a < b ≤2, (U⊤
a+2Ub+2)⊤(U⊤
a+2Ub+2) =
1
9(I2 + 2(R(2π/3) + R(−2π/3)) + 4I2) =
1
3I2,
confirming cos2 θℓ≡1
3 =
8−4
4(4−1) and MSE(W{i,j}c) −MSE(W) =
2·16
4(8−4−2) = 4.
6
Computational Verification and Explicit Benchmarks
All four theorems were verified programmatically via a self-contained Python suite (frame geo.py,
verify all.py, and test frame geo.py; four automated unit tests passing) across 255 deter-
ministic benchmarks using NumPy default rng streams.
 Theorem 2.1 suite (seed 202671, 75 unit-norm frames): Across (d, m) ∈{(3, 7), (4, 10), (6, 14)}
(25 normalized i.i.d. Gaussian frames each), spectral dispersion (1) and two-sided MSE
bounds (3) had 0.0 violation, the exact excess-MSE identity (2) matched to 2.66 × 10−15,
and RK4 integration (∆t = 0.005, 80 steps) matched the exact Bernoulli eigenvalues (4)
to 7.16 × 10−9 with 0.0 PL-envelope violation (Figure 1).
8


Table 1: Quantitative fusion-frame two-node erasure verification on trial 0 of each configuration
(d, r, m) (seed 202674, Theorem 5.1). Trial 0 of Fus d4 r2 m4 is the explicit equi-isoclinic witness
of Theorem 5.1(c), attaining the exact Grassmannian minimax floor
2d2
m(mr−d−r) = 4.0000.
Configuration
d
r
m
Tightness α
Base MSE(W)
Worst 2-node ∆MSE
Grassmann floor (18)
Fus d4 r2 m4
4
2
4
2.00
2.0000
4.0000
4.0000
Fus d4 r2 m5
4
2
5
2.50
1.6000
2.4416
1.6000
Fus d5 r2 m5
5
2
5
2.00
2.5000
32.9656
3.3333
Fus d6 r2 m6
6
2
6
2.00
3.0000
4.4575
3.0000
2
4
6
8
10
12
Excess Benedetto–Fickus frame potential (F) = ‖S −m
d Id‖2
F
0
1
2
3
4
5
Excess canonical-dual MSE
(a) Exact Frame-Potential MSE Sandwich (d = 4, m = 10)
Theorem 2.1(b) two-sided envelope [ d2
m2B, d2
m2A]
Exact excess MSE tr(S−1) −d2/m
0.0
0.2
0.4
0.6
0.8
1.0
1.2
1.4
Flow time t
10−5
10−4
10−3
10−2
10−1
100
101
Excess frame potential α(t)
(b) Exact Frame-Balancing Flow Contraction (Theorem 2.1(c))
Exact Bernoulli flow α(t) = ∑
k
(λk(t) −α)2
PL exponential ceiling α(0) e−4min(α, A0)t (rate 4.58)
Figure 1: (a) Exact excess MSE tr(S−1)−d2/m versus excess frame potential E(F) across 50 ran-
dom unit-norm frames (d = 4, m = 10, fresh seed 202671), strictly trapped by the Theorem 2.1(b)
two-sided envelope. (b) Exact Bernoulli tightening flow Eα(t) (d = 5, m = 12) bounded by the
global Polyak– Lojasiewicz exponential ceiling e−4 min(α,A0)tEα(0) (Theorem 2.1(c)).
 Theorem 3.1 suite (seed 202672, 60 UNTFs): Across (d, m) ∈{(3, 6), (3, 8), (4, 9), (5, 11)}
(15 UNTFs each, including the 3 × 6 icosahedron ETF; random UNTFs are generated
from i.i.d. Gaussian initializations by alternating polar tight-frame projection and column
unit-normalization to E(F) < 10−24), the Woodbury k-erasure formula (7) matched to
1.67 × 10−11, the 2-erasure formula (10) matched to 3.63 × 10−10, all lower/upper/minimax
bounds (8)–(11) had 0.0 violation, and the icosahedron ETF attained (11) (1.5000) to
exact machine precision (0.0 gap; Figure 2(a)).
 Theorem 4.1 suite (seed 202673, 60 perturbed frames): Across (d, m) ∈{(3, 7), (4, 10), (6, 13)}
(20 Gaussian frames and perturbations rescaled to ∥∆F∥op/
√
A ∼Unif(0.05, 0.55) each),
the orthogonal decomposition (12) held to 1.50 × 10−14 with ∥T1T ⊤
2 ∥F ≤7.02 × 10−17,
Pythagorean bounds (13)–(14) and polar bound (15) had 0.0 violation, and the polar
distance identity held to 1.35 × 10−13.
 Theorem 5.1 suite (seed 202674, 60 tight fusion frames): Across (d, r, m) ∈
{(4, 2, 4), (4, 2, 5), (5, 2, 5), (6, 2, 6)} (15 tight fusion frames each, including our explicit 4-
plane witness in R4; random tight fusion frames are generated from Haar-orthonormal d×r
initializations via alternating global polar projection and per-block polar orthonormalization
to ∥SW −αId∥F < 10−13), the principal-angle two-node formula (17) matched to 2.67×10−9,
the Grassmannian minimax bound (18) had 0.0 violation, and the equi-isoclinic witness
attained ∆MSE = 4.0 to 8.88 × 10−16 (Table 1, Figure 2(b)).
9


0.0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
0.8
Maximum pairwise coherence μ(F) = max
i≠j |⟨fi, fj⟩|
1
2
3
4
5
6
7
8
Worst-case 2-erasure MSE penalty
(a) ETF Minimax Optimality for 2-Erasures (Theorem 3.1)
Exact 2-erasure penalty ΔMSE(cij) (Thm 3.1(c))
Random UNTFs (d = 3, m = 6)
Icosahedron ETF (c = 1/√5, ΔMSE = 1.50)
Universal Welch minimax floor 
2d2
m(m −d −1)
0
5
10
15
20
25
Sorted trial index (25 random tight fusion frames)
101
3 × 100
4 × 100
6 × 100
2 × 101
3 × 101
4 × 101
6 × 101
Worst-case 2-node erasure MSE penalty
(b) Grassmannian Equi-Isoclinic Fusion Minimax (Theorem 5.1)
Random tight fusion frames (d = 4, r = 2, m = 4)
Grassmannian floor 
2d2
m(mr −d −r) = 4.0 (Thm 5.1)
Equi-isoclinic witness (cos2 θℓ≡1/3)
Figure 2: (a) Exact 2-erasure MSE penalty (10) versus mutual coherence µ(F) across random
UNTFs (d = 3, m = 6, fresh seed 202672), with the icosahedron ETF uniquely attaining the
universal Welch minimax floor
2d2
m(m−d−1) = 1.5 (Theorem 3.1(c)). (b) Worst-case 2-node erasure
MSE across 25 random tight fusion frames (d = 4, r = 2, m = 4, fresh seed 202674; values
exceeding 45 capped at 45 for display) compared with the Grassmannian minimax floor 4.0
attained by the explicit equi-isoclinic witness (Theorem 5.1(b)–(c)).
7
Discussion and Open Directions
The four theorems above connect Benedetto–Fickus frame potentials, continuous-time Bernoulli
tightening flows, Woodbury–Schur erasure spectra, orthogonal dual-frame perturbations, and
Grassmannian equi-isoclinic subspace packings through elementary, exact spectral identities.
Three natural extensions remain open:
1. Three-node and higher-k Grassmannian erasure minimax bounds: Extending
Theorem 5.1(b) from 2-node erasures to exact k-node (k ≥3) minimax MSE floors requires
triple-subspace spectral invariants beyond pairwise principal angles (such as Bargmann
invariants of triplets of orthogonal projections).
2. Riemannian unit-norm-constrained frame-potential flows: Theorem 2.1(c) solves
the unconstrained gradient flow ˙F = −(S −αId)F in closed Bernoulli form; characterizing
sharp global PL contraction constants when each column is simultaneously constrained to
the unit sphere ∥fi(t)∥2 = 1 (avoiding non-tight saddle points) remains open.
3. Optimal non-canonical dual frames under structured erasures: Combining the
exact Woodbury trace identity (6) with optimization over the affine space of alternate
dual frames could further lower worst-case k-erasure MSE when erasure probabilities are
nonuniform across sensor nodes.
Reproducibility and Data Availability
All analytical verifications, unit tests, and figure generation scripts are openly archived under
the MIT license (version v1.0.1) at:
https://github.com/lluiseriksson/frame-erasure-grassmannian-geometry.
References
[1] J. J. Benedetto and M. Fickus, “Finite normalized tight frames,” Advances in Computational Mathematics,
vol. 18, no. 2–4, pp. 357–385, 2003.
10


[2] P. G. Casazza and G. Kutyniok, “Frames of subspaces,” Contemporary Mathematics, vol. 345, pp. 87–113,
2004.
[3] R. B. Holmes and V. I. Paulsen, “Optimal frames for erasures,” Linear Algebra and Its Applications, vol. 377,
pp. 31–51, 2004.
[4] T. Strohmer and R. W. Heath Jr., “Grassmannian frames with applications to coding and communication,”
Applied and Computational Harmonic Analysis, vol. 14, no. 3, pp. 257–275, 2003.
[5] J. H. Conway, R. H. Hardin, and N. J. A. Sloane, “Packing lines, planes, etc.: packings in Grassmannian
spaces,” Experimental Mathematics, vol. 5, no. 2, pp. 139–159, 1996.
[6] P. W. H. Lemmens and J. J. Seidel, “Equi-isoclinic subspaces of Euclidean spaces,” Indagationes Mathematicae,
vol. 76, no. 2, pp. 98–107, 1973.
[7] L. R. Welch, “Lower bounds on the maximum cross correlation of signals,” IEEE Transactions on Information
Theory, vol. 20, no. 3, pp. 397–399, 1974.
[8] G. W. Stewart, “On the perturbation of pseudo-inverses, projections and linear least squares problems,”
SIAM Review, vol. 19, no. 4, pp. 634–662, 1977.
[9] S. F. D. Waldron, An Introduction to Finite Tight Frames. Birkh¨auser, New York, 2018.
11

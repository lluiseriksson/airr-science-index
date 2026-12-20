# Proper-Delay Spectra Majorize Subspace Rotation: Exact Finsler Resource Laws, Gap-Free Operator Stability, and Mode-Resolved Obstructions for Passive Networks

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-127X6SRKAV9ZSVFM/](https://airr.science/papers/ARR-2026-127X6SRKAV9ZSVFM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-127X6SRKAV9ZSVFM/ARR-2026-127X6SRKAV9ZSVFM-v2.pdf](https://airr.science/papers/ARR-2026-127X6SRKAV9ZSVFM/ARR-2026-127X6SRKAV9ZSVFM-v2.pdf)
- **AIRR Identifier:** `ARR-2026-127X6SRKAV9ZSVFM` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, quantum speed limit, Wigner-Smith time delay, canonical angles, weak majorization, Finsler metric, symmetric gauge, operator stability, passive quantum network, McMillan degree, robust spectral routing, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.88/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026127x6srkav9zsvfm.v2](https://n2t.net/ark:/77985/a1arr2026127x6srkav9zsvfm.v2)

## How to Cite

> Lluis Eriksson (2026). Proper-Delay Spectra Majorize Subspace Rotation: Exact Finsler Resource Laws, Gap-Free Operator Stability, and Mode-Resolved Obstructions for Passive Networks. AIRR.SCIENCE, ARR-2026-127X6SRKAV9ZSVFM (v2). https://airr.science/papers/ARR-2026-127X6SRKAV9ZSVFM/

```bibtex
@article{arr_2026_127x6srkav9zsvfm,
  author  = {Lluis Eriksson},
  title   = {{Proper-Delay Spectra Majorize Subspace Rotation: Exact Finsler Resource Laws, Gap-Free Operator Stability, and Mode-Resolved Obstructions for Passive Networks}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-127X6SRKAV9ZSVFM (v2)},
  url     = {https://airr.science/papers/ARR-2026-127X6SRKAV9ZSVFM/},
}
```

## Abstract

A subspace quantum speed limit usually records only the largest canonical angle, while passive scattering theory usually records either the largest proper delay or the trace of the Wigner-Smith matrix. Both compressions discard how a rank-k routing event is distributed across modes. We establish the complete vector-valued resource law and its quantitative stability theory. Let S: [a,b] -> U(N) (a < b) be absolutely continuous with Hermitian generator Q(t) = -i S(t)^* Sdot(t), and let beta_1 >=... >= beta_k in [0, pi/2] be the canonical angles between a fixed k-subspace X(a) and its transported image X(b), with m = min{k, N-k}. Using an explicit metric-derivative derivation on the Grassmannian together with the Massey-Stojanoff-Zarate spectral-spread block inequality (strengthened with an explicit diagonal-detuning term), we prove the weak-submajorization law 2 beta <_w int_a^b Spr^+(Q(t)) dt on R^m. For every 1 <= k < N (covering both N >= 2k and high-rank N < 2k) and every symmetric gauge Phi on R^m, we solve the variational problem exactly: inf_S int_a^b Phi(Spr^+(Q(t))) dt = 2 Phi(beta), with the identical minimum 2 Phi(beta) for the leading-proper-delay action restricted to positive generators Q >= 0, attained simultaneously for all gauges by a single constant complex coupled-mode generator padded by zeros on the (N-2m)-dimensional complement. An exact three-term nonnegative slack decomposition separates common-mode bottom delay, algebraic coupling inefficiency, and Grassmann path detour. Via the exact unitary conjugacy identity Q E_+ - E_+(2 Sigma_r) = J(Q E_-) valid for every Hermitian Q, we prove an exact classification of positive-generator saturators (showing that saturating a single prefix r for Q >= 0 automatically forces all lower prefixes 1 <= p <= r, in sharp contrast to an explicit 4x4 signed counterexample) and a gap-free Frobenius operator stability bound ||(Q - Q_{cm,r}) W_r||_F^2 = 2 ||Q E_-||_F^2 <= 2 lambda_1(Q)(b_r(Q) + delta_r^-(Q)) that integrates along any passive path to int_a^b ||(Q(t) - Q_{cm,r}(t)) W_r(t)||_F dt <= sqrt(2 A_1^+[S] eps). For heterogeneous pass/stop routing, we prove a Weyl-type directional lower bound beta_l >= max_{i+j <= k+2-l}[pi/2 - a_i - b_j]_+ complementing the Ky Fan triangle inequality, upgrade finite-error tomography with explicit [0,1]-clipping and consistency falsifiers, and derive additive McMillan-degree lower bounds for causal rational inner networks. All core algebraic, order-theoretic, and stability identities are machine-checked in standalone zero-Mathlib Lean 4.36.0 (34 audited theorems, zero sorry, zero custom axioms) and an AST-audited zero-float SymPy verifier, paired with six deterministic seeded matrix audit suites (seed 20261206).

## Full Text

--- Page 1 ---
Proper-Delay Spectra Majorize Subspace Rotation:
Exact Finsler Resource Laws, Gap-Free Operator
Stability,
and Mode-Resolved Obstructions for Passive Networks
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
6 December 2026
Canonical AIRR record: ARR-2026-127X6SRKAV9ZSVFM (v2)
Public MIT verification repository: github.com/lluiseriksson/proper-delay-majorization-finsler-v2 (v1.0.0)
Abstract
A subspace quantum speed limit usually records only the largest canonical angle, while passive scattering
theory usually records either the largest proper delay or the trace of the Wigner–Smith matrix. Both
compressions discard how a rank-k routing event is distributed across modes. We establish the complete
vector-valued resource law and its quantitative stability theory. Let S : [a,b] → U(N) (a<b) be absolutely
continuous with Hermitian generator Q(t) = −iS(t)∗ ˙S(t), and let β1 ≥···≥βk ∈ [0,π/2] be the canonical
angles between a fixed k-subspace X(a) and its transported image X(b), with m = min{k,N −k}. Using
an explicit metric-derivative derivation on the Grassmannian together with the Massey–Stojanoff–Zárate
spectral-spread block inequality (which we strengthen with an explicit diagonal-detuning term), we prove
the weak-submajorization law 2β ≺w
∫ b
a Spr+(Q(t)) dt on Rm. For every 1 ≤k<N (covering both N ≥ 2k and high-rank N < 2k) and every symmetric gauge Φ on Rm, we solve the variational problem exactly:
inf S
∫ b
a Φ(Spr+(Q(t))) dt = 2Φ(β), with the identical minimum 2Φ(β) for the leading-proper-delay action restricted to positive generators Q⪰ 0, attained simultaneously for all gauges by a single constant complex
coupled-mode generator padded by zeros on the (N − 2m)-dimensional complement. An exact three-term
nonnegative slack decomposition separates common-mode bottom delay, algebraic coupling inefficiency,
and Grassmann path detour. Via the exact unitary conjugacy identity QE+ −E+(2Σr ) = J(QE−)
valid for every Hermitian Q, we prove an exact classification of positive-generator saturators (showing
that saturating a single prefix r for Q ⪰ 0 automatically forces all lower prefixes 1 ≤ p ≤ r, in sharp
contrast to an explicit 4 × 4 signed counterexample) and a gap-free Frobenius operator stability bound
∥(Q−Qcm,r )Wr ∥2 F = 2∥QE−∥2 F ≤ 2λ1(Q)(br (Q) + δ− r (Q)) that integrates along any passive path to∫ b
a ∥(Q(t) −Qcm,r (t))Wr (t)∥F dt≤
√
2 A+ 1 [S] ε. For heterogeneous pass/stop routing, we prove a Weyl-type
directional lower bound βℓ ≥ maxi+j≤k+2−ℓ[π/2−ai −bj ]+ that complements the Ky Fan triangle inequality
so that one leaky mode cannot erase clean-mode certificates, upgrade finite-error tomography with explicit
[0, 1]-clipping and consistency falsifiers, and derive additive McMillan-degree lower bounds for causal rational
inner networks. All core algebraic, order-theoretic, and stability identities are machine-checked in standalone
zero-Mathlib Lean 4.36.0 (34 audited theorems, zero sorry, zero custom axioms) and an AST-audited
zero-float SymPy verifier, paired with six deterministic seeded matrix audit suites (seed 20261206).
Keywords: quantum speed limit; Wigner–Smith time delay; canonical angles; weak majorization; Finsler
metric; symmetric gauge; operator stability; passive quantum network; McMillan degree; robust spectral
routing; Lean 4.
1 One routing event, an entire Lorenz curve
Suppose that a passive multiport device or unitary evolution transports a k-dimensional family of inputs
through an N-dimensional output space. A scalar speed limit asks only how far the worst direction moved, or
1
AIRR.SCIENCE  ·  ARR-2026-127X6SRKAV9ZSVFM v2  [Quantum Physics]  6 Dec 2026

--- Page 2 ---
sums all canonical angles and all proper delays into a single trace. Neither summary distinguishes a coherent
rotation of all k directions from one violently delayed direction accompanied by k− 1 nearly stationary ones.
This distinction is operational in multiport photonic filters, frequency-selective reservoirs, and passive quantum
networks.
The complete invariant is vector-valued. Order the canonical angles between the initial k-subspace X(a)
and the transported subspace X(b) as β = (β1,...,βk) with π/2 ≥ β1 ≥···≥ βk ≥ 0, of which at most
m := min{k,N−k} can be nonzero. For a Hermitian N×N generator Q with eigenvalues λ1(Q) ≥···≥λN(Q),
define the positive spectral-spread vector of length ⌊N/2⌋ by
Spr+ j (Q) := λj(Q) −λN−j+1(Q), 1 ≤j ≤⌊N/2⌋. (1)
For vectors x,y∈ Rm ≥0 in nonincreasing order, we write x≺w y for weak submajorization: ∑r j=1 xj ≤∑r j=1 yj
for every prefix 1 ≤ r ≤ m. Throughout this work, we refer to the partial-sum map r ↦→ ∑r j=1 x↓ j of a
nonnegative decreasing vector as its unnormalized top-down Lorenz curve (dual to the standard normalized
bottom-up Lorenz curve of Marshall, Olkin, and Arnold [12]). Our central dynamical law states that for every
absolutely continuous unitary path S : [a,b] → U(N) (a<b) with generator Q(t) = −iS(t)∗ ˙S(t),
2β ≺w
∫ b
a
Spr+(Q(t)) dt (2)
after truncating both vectors to m = min{k,N−k}. Because Spr+ j (Q + cI) = Spr+ j (Q), the entire hierarchy is
invariant under arbitrary time-dependent scalar phase shifts Q(t) ↦→Q(t) + c(t)I.
When S represents a passive monotone scattering path, Q(t) ⪰ 0 almost everywhere and its eigenvalues are
the nonnegative proper delays [20, 18, 14]. Dropping the nonnegative bottom eigenvalues immediately yields
2
r∑
j=1
βj ≤
∫ b
a
r∑
j=1
Spr+ j (Q(t)) dt≤
∫ b
a
r∑
j=1
λj(Q(t)) dt, 1 ≤r≤m. (3)
No collection of fewer than r large proper delays can pay for a collective rotation of the first r canonical
directions.
Attribution and separation of contributions. We explicitly separate established mathematical ingredients
from the new results developed here:
• Unitarily invariant Grassmann metrics dΦ(U,V ) = Φ(Θ(U,V )) are due to Qiu, Zhang, and Li [16]; metric-
space path-length theory for absolutely continuous curves follows Ambrosio, Gigli, and Savaré [5].
• The sharp Hermitian block inequality 2s(B) ≺w Spr+(Q) and its constant-generator subspace consequence
were proved by Massey, Stojanoff, and Zárate [13] using Ky Fan’s eigenvalue inequality [9].
• Maximal-angle subspace speed limits were analyzed by Albeverio and Motovilov [1, 2]; neighboring
bandwidth-constrained and geometric operator speed limits appear in [3, 6, 11, 17].
• The scalar endpoint robust routing speed limits (r = 1 and trace) and the topological Blaschke–Potapov [15,
4] stored-memory identity
∫ 2π
0 tr Q(θ) dθ = 2π degMcM(S) were developed in our companion AIRR works [7,
8].
Relative to those ingredients, the contributions of this paper (and specifically this major v2 revision) are:
1. A self-contained metric-derivative proof of the time-dependent spectral-spread majorization law (2) (Theo-
rem 3.3) and a diagonal-detuning strengthening of the block inequality (Proposition 3.2).
2. An unconditional all-dimension (1 ≤ k < N, removing the N ≥ 2k restriction) exact solution of the
symmetric-gauge variational problem at value 2Φ(β), attained simultaneously across all gauges by one
constant complex coupled-mode generator with explicit (N − 2m)-dimensional zero padding and exact
principal-vector phase alignment (Theorems 4.1 and 5.1).
2

--- Page 3 ---
3. An exact three-term nonnegative slack decomposition (Theorem 6.1), an exact if-and-only-if structural
classification of positive saturators showing an automatic lower-prefix cascade that fails for signed generators
(Theorem 6.4 and Remark 6.5), and a gap-free Frobenius operator stability theorem converting small total
delay surplus into operator distance from the coupled-mode generator family (Theorem 6.6).
4. A Weyl-type directional leakage theorem (Theorem 7.2) that strictly improves upon the Ky Fan triangle
inequality on heterogeneous spectra, combined with fail-closed [0, 1]-clipped finite-error tomography and
multi-arc McMillan-degree lower bounds (Corollary 8.1).
5. Full machine-checked verification of the algebraic, order-theoretic, and stability cores in standalone zero-
Mathlib Lean 4.36.0 (34 audited theorems) and an AST-audited zero-float SymPy verifier, alongside six
deterministic seeded matrix suites.
2 Grassmann geometry, regularity, and generators
Fix integers 1 ≤ k < N and set m := min{k,N −k} ≥ 1. Let a < b with ∆ := b−a > 0, and let
S : [a,b] → U(N) be absolutely continuous (AC) with respect to the operator norm ∥·∥op. Then ˙S(t) exists
for Lebesgue-almost every t∈ [a,b], ˙S ∈L1([a,b], CN×N), and the generator
Q(t) := −iS(t)∗ ˙S(t) (4)
is Hermitian almost everywhere with ˙S(t) = iS(t)Q(t) a.e.
Fix a rank-k orthogonal projection P0 on CN and define the transported k-subspace and its orthogonal
projection
X(t) := ran(S(t)P0) ∈ Gr(k, CN), Π(t) := S(t)P0S(t)∗. (5)
For any two k-subspaces U,V ∈ Gr(k, CN) with orthogonal projections ΠU, ΠV and isometric frames FU,FV ∈
CN×k, the k canonical angles Θ(U,V ) = (θ1,...,θk) ordered as π/2 ≥θ1 ≥···≥θk ≥ 0 satisfy cos θk−j+1 =
sj(F∗ UFV ) and
sin θj = sj
(
(IN − ΠU)ΠV
)
, 1 ≤j ≤k, (6)
where s1(M) ≥ s2(M) ≥··· denote the singular values of M in nonincreasing order. Because rank((IN −
ΠU)ΠV ) ≤ min{k,N−k} = m, we always have θj = 0 for m<j ≤k; we denote the truncated canonical-angle
vector by Θm(U,V ) = (θ1,...,θm) ∈ [0,π/2]m, and set β = (β1,...,βk) := Θ(X(a),X(b)) with truncation
β(m) := (β1,...,βm).
Relative to the orthogonal decomposition CN = ran P0 ⊕ ran(IN −P0), write Q(t) in block form
Q(t) =
(A(t) B(t)∗
B(t) C(t)
)
, B(t) := (IN −P0)Q(t)P0. (7)
Here A(t) = P0Q(t)P0 and C(t) = (IN −P0)Q(t)(IN −P0) generate internal phase rotations inside ran P0
and ran(IN − P0), whereas the off-diagonal (horizontal) block B(t) governs motion on Gr(k, CN). Let
s(B(t)) = (s1(B(t)),...,sm(B(t))) be the top m singular values of B(t), and define the Ky Fan r-velocity
νr(B(t)) :=
r∑
j=1
sj(B(t)), 1 ≤r≤m. (8)
Recall that a symmetric gauge function Φ : Rm → [0,∞) is a norm invariant under coordinate permutations
and sign changes. By [16, Theorem 3.1],
dΦ(U,V ) := Φ
(
Θm(U,V )
)
(9)
is a unitarily invariant metric on Gr(k, CN). Its Ky Fan specializations Φr(x) := ∑r j=1 |x|↓ j (1 ≤r≤m) define
the Ky Fan Grassmann metrics dr(U,V ) := ∑r j=1 θj(U,V ).
3

--- Page 4 ---
Lemma 2.1 (AC transfer and Grassmann path length). Let S : [a,b] → U(N) (a<b) be absolutely continuous
and let Φ be any symmetric gauge on Rm. Then the curve t↦→X(t) = ran(S(t)P0) is absolutely continuous
into the metric space (Gr(k, CN),dΦ), its metric derivative satisfies
|X′|dΦ(t) := lim h→0 dΦ(X(t),X(t + h)) |h| = Φ ( s(B(t)) ) for a.e. t∈ [a,b], (10)
and consequently
Φ(β(m)) = dΦ(X(a),X(b)) ≤
∫ b
a
Φ
(
s(B(t))
)
dt. (11)
In particular, for every Ky Fan index 1 ≤r≤m,
r∑
j=1
βj ≤
∫ b
a
νr(B(t)) dt. (12)
Proof. We first verify absolute continuity of t ↦→ X(t) in (Gr(k, CN),dΦ). Since θ ≤ π 2 sin θ on [0,π/2] and
every symmetric gauge is coordinatewise monotone on Rm ≥0 with Φ(x) ≤ Φ(1,..., 1)∥x∥∞, equation (6) gives,
for any s,t∈ [a,b],
dΦ(X(s),X(t)) ≤ π 2 Φ(1,..., 1) s1 ( (IN − Π(s))Π(t) )
= π 2 Φ(1,..., 1) ∥(IN − Π(s))(Π(t) − Π(s))∥op
≤ π 2 Φ(1,..., 1) ∥Π(t) − Π(s)∥op ≤π Φ(1,..., 1) ∥S(t) −S(s)∥op,
where the last step uses Π(t) − Π(s) = (S(t) −S(s))P0S(t)∗ + S(s)P0(S(t) −S(s))∗ and ∥P0∥op = ∥S∥op = 1.
Since S is absolutely continuous in operator norm, t↦→X(t) is absolutely continuous into (Gr(k, CN),dΦ).
Next, let t∈ (a,b) be any point at which S is differentiable (a full-measure set in [a,b]). Then S(t)∗S(t+h) =
IN + ihQ(t) + o(h) as h→ 0. Unitary invariance of singular values in (6) yields
sin θj
(
X(t),X(t + h)
)
= sj
(
(IN − Π(t))Π(t + h)
)
= sj
(
(IN −P0)S(t)∗S(t + h)P0 )
= sj
(
ihB(t) + o(h)
)
, 1 ≤j ≤m.
By Weyl’s singular-value perturbation inequality, |sj(ihB(t) + o(h)) −|h|sj(B(t))| = o(|h|) for every 1 ≤j ≤m.
Because arcsin(u) = u + O(u3) as u↓ 0, applying arcsin directly (without dividing by sin θj, so zero singular
values sj(B(t)) = 0 require no separate case) gives
θj
(
X(t),X(t + h)
)
= arcsin
(
|h|sj(B(t)) + o(|h|)
)
= |h|sj(B(t)) + o(|h|)
for every 1 ≤j ≤m. By continuity and positive homogeneity of the norm Φ on Rm,
dΦ(X(t),X(t + h))
|h| = Φ
(Θm(X(t),X(t + h))
|h|
)
−−−→
h→0
Φ
(
s(B(t))
)
,
proving (10). By the fundamental theorem for metric-space AC curves [5, Theorem 1.1.2], dΦ(X(a),X(b)) ≤∫b
a |X′|dΦ(t) dt, which is (11). Choosing Φ = Φr gives (12).
3 The Ky Fan speed-limit hierarchy and diagonal detuning
The algebraic bridge from horizontal velocities s(B) to generator eigenvalues is a sharp theorem of Massey,
Stojanoff, and Zárate [13, Theorem 2.7]. We restate it in our notation with its short Ky Fan proof, and then
strengthen it by exposing the diagonal-detuning contribution (aj −cj)2.
4

--- Page 5 ---
Lemma 3.1 (Spectral-spread block inequality [13]). Let Q = Q∗ ∈ CN×N have the block form (7) with
m = min{k,N −k}. Then for every 1 ≤r≤m,
2
r∑
j=1
sj(B) ≤
r∑
j=1
(
λj(Q) −λN−j+1(Q)
)
=
r∑
j=1
Spr+ j (Q). (13)
The factor 2 is optimal.
Proof. Set the Hermitian unitary reflection J := 2P0 −IN. Then
Q−JQJ = 2
( 0 B∗
B 0
)
,
whose m largest eigenvalues are 2s1(B) ≥···≥ 2sm(B). Applying Ky Fan’s eigenvalue sum inequality [9] to
Q + (−JQJ) gives
2
r∑
j=1
sj(B) =
r∑
j=1
λj(Q−JQJ) ≤
r∑
j=1
λj(Q) +
r∑
j=1
λj(−JQJ).
Since J is unitary, λj(−JQJ) = λj(−Q) = −λN−j+1(Q), yielding (13). Equality holds already for Q =( 0 B∗
B 0
)
.
Proposition 3.2 (Diagonal-detuning strengthening). Let B = ∑m j=1 sj(B) vju∗ j be a singular-value decomposi-
tion of B = (IN −P0)QP0, with orthonormal u1,...,um ∈ ran P0 and v1,...,vm ∈ ran(IN −P0). Define the
matched diagonal expectations aj := ⟨uj,Auj⟩∈ R and cj := ⟨vj,Cvj⟩∈ R. Then for every 1 ≤r≤m,
2
r∑
j=1
sj(B) ≤
r∑
j=1
√
4sj(B)2 + (aj −cj)2 ≤
r∑
j=1
Spr+ j (Q). (14)
Proof. For each j ∈{1,...,r}, the 2 × 2 compression of Q to Pj := span{uj,vj} in the orthonormal basis
(uj,vj) is the real symmetric matrix
Qj =
( aj sj(B)
sj(B) cj
)
,
whose eigenvalues are µ± j := 1 2 (aj + cj) ± 1 2 √ 4sj(B)2 + (aj −cj)2 with orthonormal eigenvectors w+ j ,w− j ∈Pj.
Because the r planesP1,...,Pr are mutually orthogonal, {w+ 1 ,...,w+ r }and{w− 1 ,...,w− r }are each orthonormal
sets of size r. By Ky Fan’s variational principle [9],
r∑
j=1
λj(Q) ≥
r∑
j=1
⟨w+ j ,Qw+ j ⟩ =
r∑
j=1
µ+ j ,
r∑
j=1
λN−j+1(Q) ≤
r∑
j=1
⟨w− j ,Qw− j ⟩ =
r∑
j=1
µ− j .
Subtracting the second inequality from the first gives
r∑
j=1
Spr+ j (Q) ≥
r∑
j=1
(µ+ j −µ− j ) =
r∑
j=1
√
4sj(B)2 + (aj −cj)2 ≥ 2
r∑
j=1
sj(B).
Combining Lemma 2.1 and Lemma 3.1 yields our central dynamical hierarchy.
Theorem 3.3 (Time-dependent spectral-spread QSL). Let S : [a,b] → U(N) (a<b) be absolutely continuous
with generator Q(t) = −iS(t)∗ ˙S(t), fixed rank-k projection P0 (1 ≤k<N), m = min{k,N −k}, and endpoint
canonical angles β1 ≥···≥βk. Then for every 1 ≤r≤m,
2
r∑
j=1
βj ≤
∫ b
a
r∑
j=1
(
λj(Q(t)) −λN−j+1(Q(t))
)
dt. (15)
Equivalently, 2β(m) ≺w ∫b a Spr+ (m)(Q(t)) dt, where Spr+ (m)(Q) := (Spr+ 1 (Q),..., Spr+ m(Q)). The entire hierarchy
is invariant under any scalar shift Q(t) ↦→Q(t) + c(t)IN with c∈L1([a,b], R).
5

--- Page 6 ---
Proof. Apply Lemma 3.1 pointwise almost everywhere on [a,b], integrate over [a,b] (justified because λj(Q(·)) ∈
L1([a,b]) since |λj(Q(t))|≤∥Q(t)∥op = ∥ ˙S(t)∥op ∈ L1([a,b])), and combine with (12) in Lemma 2.1. Shift
invariance is immediate from (1) since (Q + cI) shifts all eigenvalues by c without changing B.
Corollary 3.4 (Positive proper-delay hierarchy). Under the hypotheses of Theorem 3.3, suppose Q(t) ⪰ 0
almost everywhere on [a,b]. Then for every 1 ≤r≤m,
2
r∑
j=1
βj ≤
∫ b
a
r∑
j=1
Spr+ j (Q(t)) dt≤
∫ b
a
r∑
j=1
λj(Q(t)) dt. (16)
Moreover, for every 1 ≤r≤k (including r>m when k>N/2),
2
r∑
j=1
βj ≤
∫ b
a
r∑
j=1
λj(Q(t)) dt≤
∫ b
a
tr Q(t) dt. (17)
In particular, at r = 1 we recover the maximal-angle bandwidth limit 2β1 ≤
∫b
a λ1(Q(t)) dt, while r = m
strengthens the trace-action law because only the m leading proper delays pay for the subspace rotation.
Proof. Since Q(t) ⪰ 0 a.e., λN−j+1(Q(t)) ≥ 0 a.e., which yields (16) from (15). For m<r≤k, we have βj = 0
for j > m and λj(Q(t)) ≥ 0 for all j, so ∑r j=1 βj = ∑m j=1 βj ≤ 1 2 ∫b a ∑m j=1 λj(Q) dt ≤ 1 2 ∫b a ∑r j=1 λj(Q) dt ≤
1
2
∫b
a tr Qdt.
Corollary 3.5 (Peak spectral-spread and proper-delay bounds). If I = [a,b] has width ∆ = b−a> 0, then
for every 1 ≤r≤m,
ess supt∈I
r∑
j=1
Spr+ j (Q(t)) ≥ 2 ∆
r∑
j=1
βj. (18)
If Q(t) ⪰ 0 a.e., the same lower bound holds with ∑r j=1 λj(Q(t)) on the left for every 1 ≤r≤k.
4 Exact all-dimension variational principle for every symmetric
gauge
By Ky Fan dominance [9, 12], the prefix hierarchy (15) solves an entire infinite family of Finsler variational
problemssimultaneously, withnorestrictionto N ≥ 2k. Foranysymmetricgauge Φ on Rm (m = min{k,N−k}),
define the spectral-spread and leading-proper-delay action functionals on AC paths S : [a,b] → U(N) (a<b):
Aspr Φ [S] :=
∫ b
a
Φ
(
Spr+ 1 (Q(t)),..., Spr+ m(Q(t)) ) dt, (19)
A+ Φ[S] :=
∫ b
a
Φ
(
λ1(Q(t)),...,λm(Q(t))
)
dt (Q⪰ 0 a.e.). (20)
(When Q⪰ 0, any symmetric gauge ~Φ on Rk also defines ~A+ ~Φ [S] := ∫b a ~Φ(λ1(Q(t)),...,λk(Q(t))) dt, with the
same exact value 2~Φ(β) below.)
Theorem 4.1 (All-dimension universal gauge-optimal action). Fix integers 1 ≤k <N, m = min{k,N −k},
real numbers a<b with ∆ = b−a> 0, and any pair of k-subspaces X,Y ⊂ CN with canonical-angle vector
β = (β1,...,βk) and truncation β(m) = (β1,...,βm). For every symmetric gauge Φ on Rm, among all AC
unitary paths S : [a,b] → U(N) satisfying S(a)X = X and S(b)X = Y,
inf
S
Aspr Φ [S] = 2Φ(β(m)). (21)
Restricting to positive generators Q(t) ⪰ 0 a.e. gives the identical exact minimum:
inf
S: Q⪰0
A+ Φ[S] = 2Φ(β(m)), (22)
6

--- Page 7 ---
and for every symmetric gauge ~Φ on Rk, infS: Q⪰0 ~A+ ~Φ [S] = 2~Φ(β). Moreover, a single constant positive coupled-mode path attains all of these infima simultaneously for every symmetric gauge.
Proof. Lower bound. By Theorem 3.3, 2β(m) ≺w ∫b a Spr+ (m)(Q(t)) dt. By Ky Fan’s dominance principle for
symmetric gauges [12] and the integral triangle inequality for the norm Φ on Rm,
2Φ(β(m)) ≤ Φ
(∫ b
a
Spr+ (m)(Q(t)) dt
)
≤
∫ b
a
Φ
(
Spr+ (m)(Q(t)) ) dt = Aspr Φ [S].
For Q⪰ 0 a.e., Corollary 3.4 yields the weak submajorizations
2β(m) ≺w
∫ b
a
(
λ1(Q),...,λm(Q)
)
dt and 2β ≺w
∫ b
a
(
λ1(Q),...,λk(Q)
)
dt,
giving 2Φ(β(m)) ≤A+ Φ[S] and 2~Φ(β) ≤ ~A+ ~Φ [S] by the same two steps. Simultaneous attainment with exact phase and complement zero-padding. By the CS decomposition of the
pair (X,Y ) in CN, there exist:
• an orthonormal system {u1,...,um} ⊂ X and an orthonormal system {v1,...,vm} ⊂ X⊥ such that
wj := cos(βj) uj + sin(βj) vj (1 ≤j ≤m) are orthonormal in Y;
• an orthonormal basis {z1,...,zN−2m} of the (N − 2m)-dimensional orthogonal complement
Z :=
(
span{u1,...,um, v1,...,vm}
)⊥
.
Specifically, when N ≥ 2k (m = k), Z⊂X⊥∩Y⊥ and Y = span{w1,...,wk}; when N < 2k (m = N−k),
Z = X∩Y (of dimension 2k−N = N−2m), so X = span{u1,...,um}⊕Z and Y = span{w1,...,wm}⊕Z.
Define the constant Hermitian generator Qβ ∈ CN×N by
Qβ :=
m∑
j=1
βj
∆
(
uju∗ j + vjv∗ j + iujv∗ j −ivju∗ j ) ⊕ 0Z. (23)
On each 2-dimensional plane Pj = span{uj,vj} (ordered basis (uj,vj)), Qβ|Pj = βj ∆
( 1 i
−i 1
)
= 2βj ∆ P + j ⪰ 0,
where P + j = 1 2
( 1 i
−i 1
)
is a rank-1 orthogonal projection satisfying (P + j )2 = P + j . Hence Qβ ⪰ 0, and its N
eigenvalues are
2β1
∆ ≥···≥ 2βm ∆ ≥ 0 = ··· = 0/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
N−m zeros
.
Because m = min{k,N −k}≤N/2, we have N −m≥m, so the m smallest eigenvalues of Qβ are all 0. Thus
Spr+ j (Qβ) = λj(Qβ) = 2βj/∆ for all 1 ≤j ≤m, and λj(Qβ) = 0 for all m<j ≤k.
Now define the AC unitary path Sβ(t) := exp(i(t−a)Qβ) for t∈ [a,b], which has Sβ(a) = IN and constant
generator Q(t) = Qβ ⪰ 0. Since Qβ|Pj = 2βj ∆ P + j , direct exponentiation on Pj gives
exp(i(t−a)Qβ)|Pj = I2 +
(
e2i(t−a)βj /∆ − 1 ) P + j
= ei(t−a)βj /∆
(
cos
(t−a
∆ βj
)
− sin
(t−a
∆ βj
)
sin
(t−a
∆ βj
)
cos
(t−a
∆ βj
)
)
.
Applying this to uj = (1, 0)⊤ at t = b yields
Sβ(b)uj = eiβj ( cos(βj) uj + sin(βj) vj ) = eiβj wj ∈Y, 1 ≤j ≤m,
with exact alignment to the real-coefficient principal vector wj up to the scalar phase eiβj . On Z, Qβ|Z = 0 so
Sβ(b)zℓ = zℓ. Therefore Sβ(b)X = Y in both regimes N ≥ 2k and N < 2k. By positive homogeneity of Φ and
~Φ,
Aspr Φ [Sβ] = A+ Φ[Sβ] = ∆ Φ
(2β(m)
∆
)
= 2Φ(β(m)), ~A+ ~Φ [Sβ] = 2~Φ(β),
simultaneously for every symmetric gauge.
7

--- Page 8 ---
Symmetric gauge Φ(x) Exact variational minimum Operational interpretation
∥x∥∞ = x↓ 1 2β1 Maximal-angle / bandwidth speed limit
Φr (x) =
∑r
j=1 x↓ j 2 ∑r j=1 βj Ky Fan r-mode proper-delay budget
∥x∥2 =
(∑m
j=1 x2 j )1/2 2 (∑m j=1 β2 j )1/2 Euclidean / Hilbert–Schmidt budget
∥x∥1 =
∑m
j=1 |xj | 2
∑m
j=1 βj Total angular / trace-delay action
Table 1: Specializations of the universal gauge-optimal value 2Φ(β(m)) in Theorem 4.1, all attained simultane-
ously by the single positive coupled-mode path Sβ(t) = exp(i(t−a)Qβ).
The intermediate Ky Fan prefixes carry strictly more operational information than the two scalar endpoints
r = 1 and r = m. Consider the rank-3 angle profiles
β = (1, 0.8, 0.2), ˜β = (1, 0.5, 0.5). (24)
Both share the identical maximum angle β1 = ˜β1 = 1 (so r = 1 cost = 2) and the identical total angle∑βj = ∑ ˜βj = 2 (so r = 3 cost = 4). Yet their exact r = 2 optimal costs are 2(1 + 0.8) = 3.6 and
2(1 + 0.5) = 3.0—an exact 20% separation invisible to both scalar summaries, and operationally realized by
Theorem 5.1 (see Figure 1(b)).
5 Sharpness and the exact Pareto frontier
Theorem 5.1 (Simultaneous prefix saturation). Fix 1 ≤k<N, m = min{k,N −k}, ∆ > 0, and any ordered
angle vector π/2 ≥β1 ≥···≥βm ≥ 0. The constant positive generator Qβ ⪰ 0 in (23) on CN produces an
AC path Sβ(t) = exp(itQβ) (0 ≤t≤ ∆) with nonzero canonical angles β1,...,βm that achieves exact equality
in (15) and (16) simultaneously for every r = 1,...,m, and in (17) for every r = 1,...,k.
Proof. Take X = span{u1,...,uk} and Y = Sβ(∆)X in Theorem 4.1. By the explicit computation in
Theorem 4.1, the endpoint canonical angles are (β1,...,βm, 0,..., 0), and
∫ ∆
0 Spr+ j (Qβ) dt = ∫ ∆ 0 λj(Qβ) dt =
2βj for every 1 ≤j ≤m (with λj(Qβ) = 0 for j > m). Summing from 1 to r gives equality at every prefix
simultaneously. Adding any c(t)IN produces signed shift-equivalent equality families for (15) with the same
subspace trajectory.
Thus r↦→ 2 ∑r j=1 βj is the exact lower Lorenz frontier for both spectral-spread and positive proper-delay
actions: one physical device attains every prefix simultaneously.
6 Exact slack accounting, classification of saturators, and gap-free
operator stability
Near-optimality admits an exact nonnegative accounting identity and a gap-free quantitative operator-level
stability theorem. For each prefix 1 ≤ r ≤ m, define the instantaneous algebraic coupling slack and the
integrated Grassmann detour slack by
δr(t) :=
r∑
j=1
Spr+ j (Q(t)) − 2νr(B(t)) ≥ 0, gr :=
∫ b
a
νr(B(t)) dt−
r∑
j=1
βj ≥ 0. (25)
For Q(t) ⪰ 0 a.e., also define the instantaneous bottom-delay sum br(Q(t)) := ∑r j=1 λN−j+1(Q(t)) ≥ 0 and
the instantaneous leading-proper-delay surplus
σr(Q(t)) :=
r∑
j=1
λj(Q(t)) − 2νr(B(t)) = br(Q(t)) + δr(t) ≥ 0. (26)
8

--- Page 9 ---
Theorem 6.1 (Exact three-term slack decomposition). For every AC Hermitian flow S : [a,b] → U(N) (a<b)
and every 1 ≤r≤m, ∫ b
a
r∑
j=1
Spr+ j (Q(t)) dt− 2
r∑
j=1
βj =
∫ b
a
δr(t) dt + 2gr. (27)
If Q(t) ⪰ 0 a.e., then the excess leading-proper-delay action decomposes into three nonnegative terms:
∫ b
a
r∑
j=1
λj(Q(t)) dt− 2
r∑
j=1
βj =
∫ b
a
br(Q(t)) dt
/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
common/bottom delay
+
∫ b
a
δr(t) dt
/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
coupling slack
+ 2gr/bracehtipupleft/bracehtipdownright/bracehtipdownleft/bracehtipupright
Grassmann detour
. (28)
Proof. Substitute (25) into the right-hand side of (27); the 2
∫b
a νr(B(t)) dt terms cancel identically. For (28),
rewrite ∑r j=1 λj(Q) = br(Q)+∑r j=1 Spr+ j (Q). Nonnegativity of all three terms follows from Q⪰ 0, Lemma 3.1,
and Lemma 2.1.
Corollary 6.2 (Markov near-rigidity). Assume Q(t) ⪰ 0 a.e. and that the total leading-proper-delay surplus
in (28) is at most ε≥ 0. Then
∫ b
a
br(Q(t)) dt≤ε,
∫ b
a
δr(t) dt≤ε, gr ≤ ε 2. (29)
Moreover, for every threshold τ > 0, each of the sets {t∈ [a,b] : br(Q(t)) >τ} and {t∈ [a,b] : δr(t) >τ} has
Lebesgue measure at most ε/τ.
Proof. Each of the three summands in (28) is nonnegative, hence bounded by their sum ε. The measure bounds
follow from Markov’s inequality.
We now resolve the open operator-rigidity and stability question: what matrix structure does vanishing or
small slack force on the generator Q itself?
Fix any Hermitian Q =
(A B∗
B C
)
∈ CN×N and any prefix 1 ≤r ≤m. Let B = ∑m j=1 sj(B) vju∗ j be an
SVD of B = (IN −P0)QP0, and form the isometries Ur := [u1,...,ur] ∈ CN×r (columns in ran P0), Vr :=
[v1,...,vr] ∈ CN×r (columns in ran(IN −P0)), and Σr := diag(s1(B),...,sr(B)). Notice that BUr = VrΣr
and B∗Vr = UrΣr. Define the 2r-dimensional active coupled subspace Wr := ran Ur ⊕ ran Vr with isometry
Wr := [Ur,Vr] ∈ CN×2r, the symmetric/antisymmetric frames
E± := 1√ 2(Ur ±Vr) ∈ CN×r, P± := E±E∗ ±, (30)
and the ideal coupled-mode generator on Wr matched to the instantaneous velocity B:
Qcm,r := E+(2Σr)E∗ + =
r∑
j=1
2sj(B) e+ j (e+ j )∗. (31)
Observe that P+ and P− are mutually orthogonal rank-r projections (P+P− = 0), and P+ −P− = UrV∗ r +VrU∗ r,
so
tr
(
(P+ −P−)Q
)
= tr(V∗ r BUr) + tr(U∗ rB∗Vr) = 2
r∑
j=1
sj(B) = 2νr(B).
Consequently, the algebraic coupling slack splits into two nonnegative Ky Fan Rayleigh-quotient gaps:
δr(Q) = δ+ r (Q) + δ− r (Q), (32)
where
δ+ r (Q) :=
r∑
j=1
λj(Q) − tr(P+Q) ≥ 0, δ− r (Q) := tr(P−Q) −
r∑
j=1
λN−j+1(Q) ≥ 0. (33)
Moreover, the following exact unitary conjugacy identity holds for every Hermitian matrix Q(without positivity).
9

--- Page 10 ---
Lemma 6.3 (Exact coupled-mode conjugacy identity). For every Hermitian Q∈ CN×N and every 1 ≤r≤m,
with J = 2P0 −IN,
QE+ −E+(2Σr) = J (QE−). (34)
Consequently,
∥(Q−Qcm,r)Wr∥2 F = 2∥QE−∥2 F = ∥AUr −UrΣr∥2 F + ∥CVr −VrΣr∥2 F. (35)
Proof. Compute the ran P0 and ran(IN −P0) components of
√
2
(
QE+ −E+(2Σr)
)
using P0QUr = AUr,
P0QVr = B∗Vr = UrΣr, (IN −P0)QUr = BUr = VrΣr, and (IN −P0)QVr = CVr:
P0
(
Q(Ur + Vr) − 2(Ur + Vr)Σr
)
= AUr + UrΣr − 2UrΣr = AUr −UrΣr,
(IN −P0)
(
Q(Ur + Vr) − 2(Ur + Vr)Σr
)
= VrΣr + CVr − 2VrΣr = CVr −VrΣr.
Meanwhile, the components of
√
2 QE− = Q(Ur −Vr) are
P0Q(Ur −Vr) = AUr −UrΣr, (IN −P0)Q(Ur −Vr) = VrΣr −CVr = −(CVr −VrΣr).
Since J = P0 − (IN −P0) acts as +1 on ran P0 and −1 on ran(IN −P0), equation (34) holds identically.
Finally, [E+,E−] = Wr · 1√ 2
(Ir Ir
Ir −Ir
)
is a right-unitary transformation of Wr, and Qcm,rE+ = E+(2Σr),
Qcm,rE− = 0. Hence
∥(Q−Qcm,r)Wr∥2 F = ∥QE+ −E+(2Σr)∥2 F + ∥QE−∥2 F = ∥J(QE−)∥2 F + ∥QE−∥2 F = 2∥QE−∥2 F,
and Pythagoras on the orthogonal components of
√
2 QE− yields the rightmost expression in (35).
Lemma 6.3 immediately produces both an exact structural classification of all positive saturators and a
gap-free Frobenius stability theorem.
Theorem 6.4 (Exact classification of positive saturators and automatic prefix cascade). Let Q⪰ 0 be positive
semidefinite Hermitian on CN and fix a single prefix 1 ≤r≤m. Then equality ∑r j=1 λj(Q) = 2 ∑r j=1 sj(B)
(equivalently σr(Q) = 0) holds if and only if
(i) the 2r-dimensional subspace Wr = ran Ur ⊕ ran Vr is Q-invariant with restriction Q|Wr = Qcm,r =∑r
j=1 2sj(B) e+ j (e+ j )∗, and
(ii) the complementary block satisfies 0 ⪯Q|W ⊥r ⪯ 2sr(B) IW ⊥r .
In particular, whenever a positive generator Q ⪰ 0 saturates a single prefix r, it automatically satisfies
λj(Q) = 2sj(B) and λN−j+1(Q) = 0 for every 1 ≤j ≤r, and therefore saturates all lower prefixes 1 ≤p≤r
simultaneously.
Proof. (⇒) Suppose σr(Q) = br(Q) + δ+ r (Q) + δ− r (Q) = 0. Since all three terms are nonnegative, br(Q) =
δ+ r (Q) = δ− r (Q) = 0, whence tr(P−Q) = br(Q) + δ− r (Q) = 0. Because Q ⪰ 0, ∥Q1/2E−∥2 F = tr(E∗ −QE−) =
tr(P−Q) = 0, so QE− = 0. By Lemma 6.3, QE+ = E+(2Σr) as well. Thus Q maps both ran E+ and ran E−
into Wr, so Wr is Q-invariant with Q|Wr = Qcm,r, proving (i). Since Q is Hermitian, Q = Qcm,r ⊕Q|W ⊥r , where Qcm,r has eigenvalues 2s1(B),..., 2sr(B) and r zeros, and Q|W ⊥r ⪰ 0. If λ1(Q|W ⊥r ) > 2sr(B), then
replacing 2sr(B) by λ1(Q|W ⊥r ) would yield ∑r j=1 λj(Q) > ∑r j=1 2sj(B), contradicting σr(Q) = 0. Hence Q|W ⊥r ⪯ 2sr(B)IW ⊥r , proving (ii). Consequently, the r largest eigenvalues of Q are precisely 2s1(B),..., 2sr(B)
and the r smallest are all 0, forcing ∑p j=1 λj(Q) = 2 ∑p j=1 sj(B) for all 1 ≤p≤r.
(⇐) Conversely, if (i) and (ii) hold, then Q = Qcm,r ⊕Q|W ⊥r has eigenvalues {2s1(B),..., 2sr(B)} (top r),
the spectrum of Q|W ⊥r ⊂ [0, 2sr(B)], and r zeros from ran E−, so ∑r j=1 λj(Q) = 2 ∑r j=1 sj(B).
Remark 6.5 (Positivity is essential: signed counterexample to the prefix cascade). The automatic lower-prefix
cascade of Theorem 6.4 is strictly a consequence of Wigner–Smith positivity Q⪰ 0 and fails for general signed
Hermitian generators. Indeed, take N = 4, k = 2, and
Q =


1 0 2 0
0 −1 0 2
2 0 1 0
0 2 0 −1

.
10

--- Page 11 ---
Its eigenvalues are (3, 1,−1,−3), giving Spr+(Q) = (6, 2), while B = diag(2, 2) gives 2s(B) = (4, 4). At
prefix r = 2, Spr+ 1 (Q) + Spr+ 2 (Q) = 6 + 2 = 8 = 4 + 4 = 2(s1(B) + s2(B)) is exact, yet at prefix
r = 1, Spr+ 1 (Q) = 6 > 4 = 2s1(B) is strictly slack! This counterexample is formally verified in Lean 4
(signed_prefix_cascade_counterexample) and SymPy.
Theorem 6.6 (Gap-free Frobenius operator stability). Let Q⪰ 0 on CN and fix 1 ≤r≤m.
(a) Pointwise gap-free stability: With Wr = [Ur,Vr] and Qcm,r as in (31),
∥(Q−Qcm,r)Wr∥2 F = 2∥QE−∥2 F ≤ 2λ1(Q) ( br(Q) + δ− r (Q) ) ≤ 2λ1(Q) σr(Q). (36)
In particular, the same bound controls the diagonal block detuning ∥AUr −UrΣr∥2 F + ∥CVr −VrΣr∥2 F.
(b) Path-integrated stability: For any AC passive path S : [a,b] → U(N) (Q(t) ⪰ 0 a.e.) whose total
leading-proper-delay surplus in (28) is at most ε≥ 0,
∫ b
a
∥(Q(t) −Qcm,r(t))Wr(t)∥F dt≤
√
2 A+ 1 [S] ε, (37)
where A+ 1 [S] := ∫b a λ1(Q(t)) dt.
(c) Spectral-gap eigenspace alignment: If Q is any Hermitian matrix (signed or positive) with spectral gaps
γ+ r := λr(Q) −λr+1(Q) ≥ 0 and γ− r := λN−r(Q) −λN−r+1(Q) ≥ 0, and spectral projections Πtop,r, Πbot,r
onto its top-r and bottom-r eigenspaces, then
γ+ r
2 ∥P+ − Πtop,r∥2 F ≤δ+ r (Q), γ− r 2 ∥P−− Πbot,r∥2 F ≤δ− r (Q). (38)
Proof. (a) Since Q⪰ 0, we have Q2 ⪯λ1(Q) Q, hence
∥QE−∥2 F = tr(E∗ −Q2E−) ≤λ1(Q) tr(E∗ −QE−) = λ1(Q) tr(P−Q) = λ1(Q) ( br(Q) + δ− r (Q) ) .
Multiplying by 2 and applying Lemma 6.3 gives (36).
(b) Taking square roots in (36), integrating over [a,b], and applying Cauchy–Schwarz yields
∫ b
a
∥(Q(t) −Qcm,r(t))Wr(t)∥F dt≤
(∫ b
a
2λ1(Q(t)) dt
)1/2 (∫ b
a
(
br(Q(t)) + δ− r (Q(t)) ) dt
)1/2
≤
√
2 A+ 1 [S] ε,
since
∫b
a (br(Q) + δ− r ) dt≤ ∫b a (br(Q) + δr) dt≤ε by Theorem 6.1.
(c) Let Q = ∑N a=1 λa|ψa⟩⟨ψa| be a spectral decomposition of Q. Using ∑r a=1(1 −∥P+ψa∥2) = r −∑r
a=1 ∥P+ψa∥2 = ∑N b=r+1 ∥P+ψb∥2, we have the exact nonnegative expansion
δ+ r (Q) =
r∑
a=1
(λa −λr)(1 −∥P+ψa∥2) +
N∑
b=r+1
(λr −λb)∥P+ψb∥2
≥γ+ r
N∑
b=r+1
∥P+ψb∥2 = γ+ r tr ( P+(IN − Πtop,r) ) .
Because P+ and Πtop,r are both rank-r orthogonal projections, ∥P+ − Πtop,r∥2 F = 2r − 2 tr(P+Πtop,r) =
2 tr(P+(IN − Πtop,r)), giving the first bound in (38). The second follows by applying the same argument to
−Q.
Notice that for 2 × 2 blocks Q =
(a s
s c
)
⪰ 0 with s≥ 0, Theorem 6.6(a) rests on the exact polynomial
identity
(a + c)(a + c− 2s) −
(
(a−s)2 + (c−s)2) = 2(ac−s2) ≥ 0,
which is machine-checked in Lean 4 (stability_psd_exact_identity). Moreover, Theorem 6.6(a) applies
also to any signed Hermitian Q at r = 1 by shifting Q ↦→ Q−λN(Q)IN ⪰ 0, yielding ∥((Q−λN(Q)IN) −
Qcm,1)W1∥2 F ≤ 2 Spr+ 1 (Q) δ− 1 (Q).
11

--- Page 12 ---
7 Robust routing from heterogeneous leakage spectra
Consider an orthogonal output-space splitting CN = A⊕B with dim A≥k and dim B ≥k (hence N ≥ 2k
and m = k). Let RA,RB ∈ CN×N denote the orthogonal projections onto A and B, respectively, so that
RA = R∗ A = R2 A, RB = R∗ B = R2 B, RA + RB = IN, RARB = 0. (39)
Let I = [tp,ts] (tp < ts) be a transition interval with pass-endpoint isometric output frame Xp ∈ CN×k
(X∗ pXp = Ik, ran Xp = X(tp)) and stop-endpoint isometric output frame Xs ∈ CN×k (X∗ sXs = Ik, ran Xs =
X(ts)). Define the ordered leakage singular values
p1 ≥···≥pk, p = s(RBXp), and q1 ≥···≥qk, q = s(RAXs), (40)
and the corresponding ordered leakage angles aj := arcsin(pj) ∈ [0,π/2] and bj := arcsin(qj) ∈ [0,π/2].
We establish two genuinely complementary lower bounds on the canonical angles β1 ≥···≥βk between
ran Xp and ran Xs: the Ky Fan triangle-inequality certificate ΓKF r (exact at r = k) and a new Weyl-type
directional certificate ΓW r (exact at r = 1 and immune to single-mode leakage wipeout).
Proposition 7.1 (Ky Fan directional separation and r = k sharpness). Under (39)–(40) on I = [tp,ts]
(tp <ts) with dim A, dim B ≥k, define for 1 ≤r≤k,
ΓKF r :=

rπ
2 −
r∑
j=1
aj −
r∑
j=1
bj


+
. (41)
Then ∑r j=1 βj ≥ ΓKF r for every 1 ≤r≤k. Consequently, 2ΓKF r ≤ ∫ I ∑r j=1 Spr+ j (Q) dt, and if Q⪰ 0 a.e., also
2ΓKF r ≤ ∫ I ∑r j=1 λj(Q) dt. Moreover, at r = k, the bound ∑k j=1 βj ≥ ΓKF k is sharp for every pair of leakage
spectra satisfying aj + bj ≤π/2 for all 1 ≤j ≤k.
Proof. Because dim A≥k, there exists a k-subspace Up ⊂A whose canonical angles to ran Xp are precisely
(a1,...,ak) (namely, take the polar factor of RAXp, completing any zero singular vectors arbitrarily in
A∩ (ran RAXp)⊥). Similarly, since dim B ≥k, there exists a k-subspace Us ⊂B whose canonical angles to
ran Xs are (b1,...,bk). Because Up ⊂A⊥B ⊃Us, all k canonical angles between Up and Us equal π/2, so
dr(Up,Us) = rπ/2. The triangle inequality for the Ky Fan metric dr yields
r∑
j=1
βj = dr(ran Xp, ran Xs) ≥dr(Up,Us) −dr(ran Xp,Up) −dr(Us, ran Xs) = rπ 2 −
r∑
j=1
aj −
r∑
j=1
bj,
and nonnegativity of ∑r j=1 βj gives ∑r j=1 βj ≥ ΓKF r . Applying Theorem 3.3 and Corollary 3.4 gives the delay
bounds. For sharpness at r = k when aj + bj ≤π/2, pick orthonormal {e1,...,ek}⊂A and {f1,...,fk}⊂B
and set xp,j = cos(aj)ej + sin(aj)fj, xs,j = sin(bj)ej + cos(bj)fj. The k planes span{ej,fj} decouple with
leakages aj,bj and inner products ⟨xp,j,xs,j⟩ = sin(aj + bj) = cos(π 2 −aj −bj), giving canonical angles
{π 2 −aj −bj}k j=1 whose sum equals ΓKF k .
However, ΓKF r has a structural blind spot at small r: if a single mode leaks completely (a1 = π/2) while all
other modes are clean (a2 = ··· = ak = 0, b = 0), then ΓKF 1 = [π/2 −π/2]+ = 0, even though the remaining
k− 1 clean modes undergo an exact π/2 rotation! The next theorem closes this gap via a subspace-intersection
Weyl bound.
Theorem 7.2 (Weyl-type directional separation and hybrid certificate). Under the hypotheses of Proposition 7.1,
for every ℓ∈{1,...,k} and every i,j ∈{1,...,k} with i + j + ℓ≤k + 2,
βℓ ≥
[π
2 −ai −bj
]
+
. (42)
Consequently, setting
βW ℓ := max 1≤i,j≤k
i+j≤k+2−ℓ
[π
2 −ai −bj
]
+
, ΓW r :=
r∑
ℓ=1
βW ℓ , Γmax r := max { ΓKF r , ΓW r } , (43)
12

--- Page 13 ---
we have ∑r j=1 βj ≥ Γmax r and
2Γmax r ≤
∫
I
r∑
j=1
Spr+ j (Q(t)) dt (and ≤
∫
I
r∑
j=1
λj(Q(t)) dt if Q⪰ 0 a.e.) (44)
for every 1 ≤r≤k. At ℓ = 1, β1 ≥βW 1 = max1≤i≤k[π 2 −ai −bk+1−i]+ is sharp whenever ai + bk+1−i ≤π/2
for all 1 ≤i≤k.
Proof. Let M := X∗ pXs ∈ Ck×k, whose singular values are σt(M) = cos(βk−t+1) (1 ≤t≤k) in nonincreasing
order, with SVD M = ∑k t=1 cos(βk−t+1) ϕtψ∗ t. Fix i,j,ℓ∈{1,...,k} with i + j + ℓ≤k + 2.
1. Let Sp ⊂ Ck be the span of the eigenvectors of X∗ pRBXp corresponding to its k−i + 1 smallest eigenvalues
sin2 ai ≥···≥ sin2 ak. Then codim(Sp) = i− 1 and ∥RBXpu∥≤ sin ai for all unit u∈Sp.
2. Let Ss ⊂ Ck be the span of the eigenvectors of X∗ sRAXs corresponding to its k−j + 1 smallest eigenvalues
sin2 bj ≥···≥ sin2 bk. Then codim(Ss) = j − 1 and ∥RAXsv∥≤ sin bj for all unit v ∈ Ss. Define
T := (M∗)−1(Ss) = {u∈ Ck : M∗u∈Ss}; then codim(T ) ≤ codim(Ss) = j− 1.
3. LetEℓ := span{ϕ1,...,ϕk−ℓ+1}⊂ Ck. Then codim(Eℓ) = ℓ−1, andforeveryunitu∈Eℓ, ∥M∗u∥≥ cos(βℓ)
because cos βk−t+1 ≥ cos βℓ for all 1 ≤t≤k−ℓ + 1.
By codimension subadditivity inside Ck,
codim(Sp ∩T ∩Eℓ) ≤ (i− 1) + (j− 1) + (ℓ− 1) = i + j + ℓ− 3 ≤k− 1 <k,
so there exists a unit vector u∈Sp ∩T ∩Eℓ. Put w := M∗u = X∗ sXpu∈Ss. Then ∥w∥≥ cos βℓ. If w = 0,
then cos βℓ = 0, so βℓ = π/2 ≥ [π 2 −ai −bj]+ trivially. If w ̸= 0, let v := w/∥w∥∈ Ss, x := Xpu, and
y := Xsv (all unit vectors). Write α := arcsin ∥RBx∥∈ [0,ai] and γ := arcsin ∥RAy∥∈ [0,bj]. Using (39) and
Cauchy–Schwarz,
cos βℓ ≤∥w∥ = ⟨x,y⟩ = ⟨RAx,RAy⟩ + ⟨RBx,RBy⟩
≤∥RAx∥∥RAy∥ + ∥RBx∥∥RBy∥ = cos α sin γ + sin α cos γ = sin(α + γ).
If ai + bj ≥π/2, then [π 2 −ai −bj]+ = 0 ≤βℓ. Otherwise α + γ ≤ai + bj <π/2, so cos βℓ ≤ sin(ai + bj) =
cos(π 2 −ai −bj), giving βℓ ≥ π 2 −ai −bj. This proves (42), and summing over ℓ = 1,...,r gives (43)–
(44). Sharpness at ℓ = 1 when ai + bk+1−i ≤ π/2 follows from the same decoupled 2-plane construction as
Proposition 7.1 with reversed pairing (ai,bk+1−i), whose canonical angles are {π 2 −ai −bk+1−i}k i=1.
Remark 7.3 (Strict complementarity of ΓW r and ΓKF r ). Neither certificate dominates the other across all
prefixes:
• For k = 3 with a = (π/2, 0, 0) and b = (0, 0, 0), ΓKF = (0,π/2,π) whereas ΓW = (π/2,π,π) (strict gain at
r = 1, 2, exact at all r).
• For k = 2 with a = b = (2/5, 1/10), ΓW 1 = π/2 − 1/2 >π/2 − 4/5 = ΓKF 1 (Weyl wins at r = 1), whereas
ΓKF 2 = π− 1 >π− 13/10 = ΓW 2 (Ky Fan wins at r = 2).
If only uniform operator tolerances p1 ≤ εp and q1 ≤ εs are known, both reduce to Γmax r ≥ rα with
α := [π 2 − arcsin εp − arcsin εs]+, recovering [7] at r = 1,k while supplying every intermediate prefix.
7.1 Fail-closed finite-error tomography
Define the explicit clipping map clip[0,1](u) := min{1, max{0,u}}. Suppose laboratory tomography measures
the N ×k pass-sector signal block ˆGp = RAXp + Ep with ∥Ep∥op ≤ηp (singular values ˆg1 ≥···≥ ˆgk) and
the N ×k stop-sector leakage block ˆGs = RAXs + Es with ∥Es∥op ≤ ηs (singular values ˆh1 ≥···≥ ˆhk).
Because RA and RB are complementary orthogonal projections in (39), (RAXp)∗(RAXp) + (RBXp)∗(RBXp) =
X∗ pRAXp + X∗ pRBXp = Ik, so the true singular values g1 ≥···≥ gk of RAXp and p1 ≥···≥ pk of RBXp
13

--- Page 14 ---
satisfy g2 k−j+1 +p2 j = 1 (1 ≤j ≤k). By Weyl’s singular-value inequality, gk−j+1 ≥ ˆgk−j+1 −ηp and qj ≤ ˆhj +ηs.
Because gk−j+1,qj ∈ [0, 1], the explicitly clipped bounds
pcert j :=
√
1 −
(
clip[0,1](ˆgk−j+1 −ηp)
)2
, qcert j := clip[0,1](ˆhj + ηs), 1 ≤j ≤k, (45)
have nonnegative radicands in [0, 1] unconditionally and satisfy pj ≤ pcert j and qj ≤ qcert j whenever the
assumed error bounds hold. Substituting acert j := arcsin(pcert j ) and bcert j := arcsin(qcert j ) into (41) and (43)
can only decrease ΓKF r , ΓW r , Γmax r , producing a certified lower Lorenz curve r↦→ 2Γmax,cert r directly from noisy
measurements.
Remark 7.4 (Noise-bound consistency falsifier). Because gk−j+1 ≤ 1, any faithful error bound ∥Ep∥op ≤ηp
enforces ˆgk−j+1 −ηp ≤gk−j+1 ≤ 1. Observing ˆgk−j+1 −ηp > 1 therefore falsifies the assumed noise ceiling
ηp (or unitarity of Xp), while the explicit clip[0,1] in (45) keeps the arithmetic fail-closed without complex
radicands.
8 Additivity over frequency arcs and rational McMillan degree
Let I1,...,IL ⊂ T ∼= [0, 2π) be pairwise interior-disjoint closed frequency arcs, each carrying endpoint leakage
data with dim A, dim B ≥k and certified hybrid separation Γmax ℓ,r (1 ≤ℓ≤L, 1 ≤r ≤k). Nonnegativity of
Spr+ j (Q) ≥ 0 yields additivity with no cancellation between separated switching bands:
∫
⋃L
ℓ=1 Iℓ
r∑
j=1
Spr+ j (Q(θ)) dθ≥ 2
L∑
ℓ=1
Γmax ℓ,r , 1 ≤r≤k. (46)
Now suppose S(z) is a causal rational inner N ×N transfer matrix (analytic on the closed unit disk and
unitary on T) of McMillan degree n := degMcM(S). By its Blaschke–Potapov factorization [15, 4], the boundary
Wigner–Smith matrix Q(θ) := −iS(eiθ)∗∂θS(eiθ) satisfies Q(θ) ⪰ 0 everywhere on T and obeys the topological
stored-memory identity [8] ∫ 2π
0
tr Q(θ) dθ = 2π degMcM(S) = 2πn. (47)
Corollary 8.1 (Mode-resolved McMillan-degree obstruction). Let S be a causal rational inner N×N transfer
matrix of McMillan degree n with dim A, dim B ≥k (N ≥ 2k). Suppose L≥ 1 pairwise interior-disjoint closed
arcs I1,...,IL ⊂ T carry hybrid separation certificates Γmax ℓ,r (1 ≤r≤k). Then
n≥
⌈
1
π max 1≤r≤k
L∑
ℓ=1
Γmax ℓ,r
⌉
. (48)
In particular, for M ≥ 1 alternating pass/stop cycles (L = 2M interior-disjoint transition arcs) with uniform
leakage tolerances εp,εs ∈ [0, 1],
n≥
⌈2Mk
π
[π
2 − arcsin εp − arcsin εs
]
+
⌉
, (49)
and at zero leakage error n≥Mk.
Proof. For every 1 ≤r≤k, combine (46) with ∑r j=1 Spr+ j (Q(θ)) ≤∑r j=1 λj(Q(θ)) ≤ tr Q(θ) (since Q(θ) ⪰ 0),
integrate over T ⊃⋃L ℓ=1 Iℓ, and apply (47) to obtain 2 ∑L ℓ=1 Γmax ℓ,r ≤ 2πn. Taking the maximum over r and
using n∈ Z≥0 gives (48). Setting L = 2M, r = k, and Γmax ℓ,k ≥kα yields (49).
When all directions share one uniform tolerance, the scalar integer floor (49) matches the uniform bound
of [7]. The advance here is structural: under heterogeneous leakage, equation (48) automatically selects the
strongest prefix r using the hybrid Weyl–Ky Fan certificate Γmax ℓ,r , while (46) simultaneously constrains how
the internal realization memory must be distributed across the leading proper-delay spectrum on every arc.
14

--- Page 15 ---
9 Physical interpretation and scope
Wigner and Smith introduced scattering time delay via energy/frequency phase derivatives and the lifetime
matrix [20, 18], whose eigenvalues (proper delays) directly quantify modal dwell times in multiport wave
and electromagnetic networks [14]. In passive quantum linear systems, internal bosonic modes realize causal
rational inner scattering matrices, whereas transmission delays and feedback loops generate more general inner
functions [10, 19].
The theorems proved above operate strictly at the unitary scattering layer. If selected ports couple a
quantum system to memoryless reservoirs under a weak-coupling Markovian reduction, the squared transfer
amplitudes enter Kossakowski dissipation rates; a routing Lorenz curve then bounds how rapidly a passive
architecture can redistribute decoherence across orthogonal reservoir sectors. That system–bath reading
depends on the stated weak-coupling model; the mathematical theorems themselves require no Markovian
assumption and do not equate Wigner–Smith delay with decoherence time.
Three contrasts with standard quantum speed limits clarify the role of Theorem 3.3:
1. The evolution parameter may be frequency θ rather than laboratory time, with Wigner–Smith delay Q(θ)
replacing a system Hamiltonian.
2. The charged resource is the entire spectral-spread Lorenz curve rather than a single norm; maximal-angle
bandwidth bounds [1, 3] are the r = 1 prefix, while Hilbert–Schmidt operator-flow bounds [6, 11] aggregate
quadratically.
3. For causal rational passive networks, integrating the trace closes the geometric bound directly into the
integer McMillan-degree obstruction (48).
10 Machine-checked formalization and reproducible adversarial
audit
All principal theorems are proved analytically above; machine verification and seeded numerical audits serve
as independent integrity checks against sign errors, ordering slips, and hidden edge cases. The public MIT
repository lluiseriksson/proper-delay-majorization-finsler-v2 (tag v1.0.0) provides three orthogonal
verification layers:
1. Standalone zero-Mathlib Lean 4.36.0 formalization (lean/ProperDelayMajorization.lean).
Compiles cleanly under lean -DwarningAsError=true with 0 warnings, 0 sorry, 0 native_decide, and
0 custom axioms (audited via lean/AuditAxioms.lean across all 34 theorems, depending strictly on
standard propext, Classical.choice, and Quot.sound). It formally verifies Gaussian-integer algebra,
weak-majorization reflexivity, transitivity, and additivity, shift invariance of Spr+, positivity dominance,
the three-term slack decomposition and near-rigidity bounds, the 2 × 2 diagonal-detuning Pythagorean
identity, the complex coupled-mode generator Qd =
( d id
−id d
)
and projector scaling Q2 d = 2dQd,
the exact conjugacy identity Qe+ − 2se+ = J(Qe−), the exact PSD Frobenius polynomial identity
(a+c)(a+c−2s)−((a−s)2 +(c−s)2) = 2(ac−s2) and zero-surplus rigidity, the 4×4 signed counterexample
to the prefix cascade, the 20% scalar-endpoint separation, the Weyl-over-Ky-Fan heterogeneous separation,
and the multi-arc McMillan-degree integer bound.
2. AST-audited zero-float exact SymPy verifier (src/exact_verify.py). Audited statically by
src/ast_zero_float_audit.py (0 violations; no floating-point literals, no float, numpy, scipy, or math).
It verifies symbolically the exact matrix exponential exp(i∆Qβ) and principal-vector phase alignment across
N = 2k, N > 2k (zero-padded, N = 5,k = 2), and N < 2k (high-rank, N = 3,k = 2); the symbolic 4 × 4
conjugacy identity (34) and factor-2 Frobenius identity (35); all counterexamples and separation witnesses;
and exact symbolic contour integration of degree-1 and degree-2 Blaschke–Potapov trace identities (47).
3. Deterministic seeded numerical audit (src/numerical_audit.py, seed 20261206). Six adversarial
floating-point suites (run via pytest -W error, 6/6 passing, frozen output in data/audit_certificate
.json):
15

--- Page 16 ---
• Suite 1 (6 coupled-mode equality families across N = 2k, N > 2k, and N < 2k): checks canonical angles,
exact principal-vector phases, all Ky Fan prefixes, and ℓ∞,ℓ2,ℓ1 gauges; maximum error 1.78 × 10−15.
• Suite 2 (4,096 random signed Hermitian generators, 7,293 prefix inequalities): verifies Lemma 3.1,
Proposition 3.2 (diagonal detuning, minimum margin −1.33 × 10−15), and the conjugacy identity (34)
(maximum error 4.72 × 10−14); largest observed spread ratio 0.999994.
• Suite 3 (4,096 random and near-optimal perturbed PSD generators, 7,603 prefix inequalities): verifies
Corollary 3.4 (largest ratio 0.999997) and Theorem 6.6(a) across all instances with zero violations
and maximum observed stability ratio 0.99821, confirming near-sharpness of the constant 2λ1(Q)
(Figure 2(a)).
• Suite 4 (768 signed + 768 positive piecewise-constant unitary paths, 3,117 endpoint prefix inequalities
via exact matrix exponentials): verifies Theorem 3.3, Corollary 3.4, the three-term slack identity (28)
(maximum identity error 1.78×10−15), and the integrated stability bound (37) (maximum ratio 0.55027).
• Suite 5 (2,048 heterogeneous noisy tomography instances): verifieszeroviolationsof (45)andTheorem7.2
(maximum certificate minus exact prefix = −0.0784). Notably, ΓW r strictly improves over ΓKF r on
1,677/2,048 (81.9%) instances, while ΓKF r strictly exceeds ΓW r on 826/2,048 (40.3%) instances, confirming
their complementarity (Figure 2(b)).
• Suite 6 (rational inner Blaschke–Potapov networks of degrees n∈{1, 2, 3, 4}): verifies (47) (maximum
degree integral error 8.88 × 10−16) and Corollary 8.1.
1 2 3 4 5
Ky Fan prefix index r
0.5
1.0
1.5
2.0
2.5
3.0
3.5
4.0
4.5Cumulative action
(a) Lorenz frontier and 3-term slack (N = 10, k = 5)
Sharp frontier 2 ∑
j ≤ r
βj
Spread action ∫ ∑
j ≤ r
Spr + j
Leading delay ∫ ∑
j ≤ r
λj
Coupling + detour slack
Bottom-mode delay
1 2 3
Ky Fan prefix index r
2.0
2.5
3.0
3.5
4.0
Sharp cumulative action 2 ∑
j ≤ r
βj
+20% gap at r=2
(3.6 vs. 3.0)
(b) Intermediate separation (equal r = 1, 3)
β = (1, 0.8, 0.2)
̃β = (1, 0.5, 0.5)
Figure 1: (a) Exact lower Lorenz frontier 2 ∑ j≤rβj versus spectral-spread and leading-proper-delay cumulative
actions for a generic passive N = 10,k = 5 path from Suite 4, displaying the nonnegative slack bands of
Theorem 6.1. (b) Operational 20% separation at r = 2 between β = (1, 0.8, 0.2) and ˜β = (1, 0.5, 0.5) despite
identical r = 1 and r = 3 scalar costs.
11 Limitations, falsifiers, and open directions
Limitation 11.1 (No positivity from unitarity alone). A general unitary path has Hermitian Q(t) but
need not satisfy Q(t) ⪰ 0. Theorem 3.3, Proposition 3.2, and the spectral-spread half of Theorem 4.1 hold
without positivity, whereas Corollary 3.4, Theorems 6.4–6.6(a,b), and Corollary 8.1 require Q ⪰ 0 a.e. A
measured negative proper delay is an immediate falsifier for applying the passive-monotone corollaries (not for
Theorem 3.3).
Limitation 11.2 (Lossless unitary boundary model). All results govern a unitary boundary scattering path
S(t) ∈ U(N). Internal absorption, gain, unobserved ports, or calibration drift must be embedded into a larger
16

--- Page 17 ---
10−5 10−4 10−3 10−2 10−1 100
Instantaneous delay surplus σr(Q)
10−10
10−8
10−6
10−4
10−2
100
‖(Q − Qcm, r)Wr‖2 F / (2λ1(Q))
(a) Gap-free operator stability (Thm. 6.6)
Perturbed coupled-mode PSD Q
Theorem 6.6 envelope y = σr(Q)
1 2 3 4
Ky Fan prefix index r
0
1
2
3
4
5
6
7
8Certified lower action 2Γr
(b) Heterogeneous leakage (k = 4, 1 leaky mode)
Ky Fan 2ΓKF r
Weyl 2ΓW r  (Thm. 7.2)
Hybrid 2Γmax r
Figure 2: (a) Log–log verification of the gap-free Frobenius operator stability theorem (Theorem 6.6(a)) across
perturbed coupled-mode PSD generators (N = 4,k = 2); all points stay strictly beneath the exact y = σr(Q)
envelope. (b) Heterogeneous leakage comparison (k = 4, one strongly leaky mode a1 = 1.45): the Weyl
certificate ΓW r (Theorem 7.2) rescues clean-mode delay budgets that the Ky Fan bound ΓKF r misses at r = 1, 2, 3,
while the hybrid certificate Γmax r captures the maximum at every prefix.
unitary dilation or bounded by an explicit tomography error model (Section 7.1). Applying Q = −iS∗ ˙S directly
to a strictly contractive subblock invalidates the Hermitian generator identity.
Limitation 11.3 (Global geodesic stability and rational synthesis). Theorem 6.4 classifies all instantaneous
positive saturators Q(t) and Theorem 6.6(b) bounds the integrated Frobenius distance from the instantaneous
coupled-mode generator Qcm,r(t) in terms of total surplus ε, directly advancing beyond the scalar Markov
bounds of Corollary 6.2. However, turning small Grassmann detour gr ≤ε/2 into a quantitative L∞ trajectory
distance to a single time-independent coupled-mode geodesic, and characterizing which proper-delay Lorenz
curves above the lower frontier are realizable by causal rational inner networks of fixed McMillan degree, remain
open synthesis problems. Likewise, while βW 1 and ΓKF k are proved sharp individually, determining the exact
worst-case minimum of ∑r j=1 βj for arbitrary intermediate 1 <r<k under prescribed heterogeneous leakage
spectra (a,b) remains open.
12 Conclusion
Subspace rotation consumes a spectrum, not a scalar. The complete dynamical law is the weak-submajorization
hierarchy 2β(m) ≺w ∫b a Spr+ (m)(Q(t)) dt, which holds for every dimension 1 ≤k<N, solves the symmetric-gauge
variationalproblemexactlyat 2Φ(β(m)) withoneuniversalconstantpositivecoupled-modeoptimizer, andadmits
an exact three-term nonnegative slack decomposition. Via the exact conjugacy identity QE+ −E+(2Σr) =
J(QE−), positive Wigner–Smith flows enjoy both an exact if-and-only-if classification of saturators with
an automatic lower-prefix cascade (absent for signed generators) and a gap-free Frobenius stability bound
controlling operator distance to the coupled-mode family. Combined with the Weyl–Ky Fan hybrid leakage
certificate, explicitly clipped fail-closed tomography, and Blaschke–Potapov additivity, the theory upgrades
scalar trace memory limits into a mode-resolved, quantitatively stable, and experimentally certifiable resource
framework.
Data and code availability
The canonical manuscript record is archived at https://airr.science/papers/ARR-2026-127X6SRKAV9ZSVF
M/. All LaTeX sources, standalone zero-Mathlib Lean 4.36.0 proofs (lean/ProperDelayMajorization.lean, le
17

--- Page 18 ---
an/AuditAxioms.lean), AST-audited zero-float SymPy verifier (src/exact_verify.py), deterministic seeded
numerical audit (src/numerical_audit.py), frozen certificate (data/audit_certificate.json), vector PDF
figures, and continuous-integration workflow are publicly released under the MIT License (manuscript CC-
BY-4.0, data CC0-1.0) at https://github.com/lluiseriksson/proper-delay-majorization-finsler-v2
(release tag v1.0.0).
References
[1] Sergio Albeverio and Alexander K. Motovilov. Optimal bounds on the speed of subspace evolution. Journal
of Physics A: Mathematical and Theoretical, 55(21):215301, 2022.
[2] Sergio Albeverio and Alexander K. Motovilov. Quantum speed limits for time evolution of a system
subspace. Physics of Particles and Nuclei, 53(2):287–291, 2022.
[3] David Allan, Niklas Hörnedal, and Ole Andersson. Time-optimal quantum transformations with bounded
bandwidth. Quantum, 5:462, 2021.
[4] Daniel Alpay, Palle Jorgensen, and Izchak Lewkowicz. Characterizations of rectangular (para)-unitary
rational functions. Opuscula Mathematica, 36(6):695–716, 2016.
[5] Luigi Ambrosio, Nicola Gigli, and Giuseppe Savaré. Gradient Flows in Metric Spaces and in the Space of
Probability Measures. Birkhäuser, Basel, 2nd edition, 2008.
[6] Nicoletta Carabba, Niklas Hörnedal, and Adolfo del Campo. Quantum speed limits on operator flows and
correlation functions. Quantum, 6:884, 2022.
[7] Lluis Eriksson. Every spectral switch costs memory: Sharp robust Wigner–Smith speed limits for passive
quantum networks. AIRR.SCIENCE record ARR-2026-6352FQW52B9AGB8Z, 2026.
[8] Lluis Eriksson. Lossless calibration is stored memory: A topological McMillan-degree and Wigner–Smith
law for passive quantum networks. AIRR.SCIENCE record ARR-2026-07EH3CZRD89YC8JN, 2026.
[9] Ky Fan. Maximum properties and inequalities for the eigenvalues of completely continuous operators.
Proceedings of the National Academy of Sciences of the United States of America, 37(11):760–766, 1951.
[10] John E. Gough and Guofeng Zhang. On realization theory of quantum linear systems. Automatica,
59:139–151, 2015.
[11] Niklas Hörnedal, Nicoletta Carabba, Kazutaka Takahashi, and Adolfo del Campo. Geometric operator
quantum speed limit, Wegner Hamiltonian flow and operator growth. Quantum, 7:1055, 2023.
[12] Albert W. Marshall, Ingram Olkin, and Barry C. Arnold. Inequalities: Theory of Majorization and Its
Applications. Springer, New York, 2nd edition, 2011.
[13] Pedro Massey, Demetrio Stojanoff, and Sebastián Zárate. The spectral spread of Hermitian matrices.
Linear Algebra and its Applications, 616:19–44, 2021.
[14] Utkarsh R. Patel and Eric Michielssen. Wigner–Smith time-delay matrix for electromagnetics: Theory
and phenomenology. IEEE Transactions on Antennas and Propagation, 69(2):902–917, 2021.
[15] V. P. Potapov. The multiplicative structure of J-contractive matrix functions. Trudy Moskovskogo
Matematicheskogo Obshchestva, 4:125–236, 1955. English translation in AMS Translations, Series 2,
Vol. 15, pp. 131–243, 1960.
[16] Li Qiu, Yanxia Zhang, and Chi-Kwong Li. Unitarily invariant metrics on the Grassmann space. SIAM
Journal on Matrix Analysis and Applications, 27(2):507–531, 2005.
[17] Benjamin Russell and Susan Stepney. The geometry of speed limiting resources in physical models of
computation. International Journal of Foundations of Computer Science, 28(4):321–333, 2017.
18

--- Page 19 ---
[18] Felix T. Smith. Lifetime matrix in collision theory. Physical Review, 118(1):349–356, 1960.
[19] Gil Tabak and Hideo Mabuchi. Trapped modes in linear quantum stochastic networks with delays. EPJ
Quantum Technology, 3:3, 2016.
[20] Eugene P. Wigner. Lower limit for the energy derivative of the scattering phase shift. Physical Review,
98(1):145–147, 1955.
19

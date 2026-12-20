# Residual Derivative Bounds, Triangular Volterra Entropy Telescoping, and Sharp Obstructions for Finite-Volume Log-Sobolev Inequalities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1M72VBGYEF9TX8KW/](https://airr.science/papers/ARR-2026-1M72VBGYEF9TX8KW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1M72VBGYEF9TX8KW/ARR-2026-1M72VBGYEF9TX8KW-v2.pdf](https://airr.science/papers/ARR-2026-1M72VBGYEF9TX8KW/ARR-2026-1M72VBGYEF9TX8KW-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1M72VBGYEF9TX8KW` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, logarithmic Sobolev inequality, Bakry-Emery, Otto-Reznikoff, Holley-Stroock, Volterra entropy telescoping, Wilson lattice gauge theory, polymer expansion, Polyakov loop obstruction, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261m72vbgyef9tx8kw.v2](https://n2t.net/ark:/77985/a1arr20261m72vbgyef9tx8kw.v2)

## How to Cite

> Lluis Eriksson (2026). Residual Derivative Bounds, Triangular Volterra Entropy Telescoping, and Sharp Obstructions for Finite-Volume Log-Sobolev Inequalities. AIRR.SCIENCE, ARR-2026-1M72VBGYEF9TX8KW (v2). https://airr.science/papers/ARR-2026-1M72VBGYEF9TX8KW/

```bibtex
@article{arr_2026_1m72vbgyef9tx8kw,
  author  = {Lluis Eriksson},
  title   = {{Residual Derivative Bounds, Triangular Volterra Entropy Telescoping, and Sharp Obstructions for Finite-Volume Log-Sobolev Inequalities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1M72VBGYEF9TX8KW (v2)},
  url     = {https://airr.science/papers/ARR-2026-1M72VBGYEF9TX8KW/},
}
```

## Abstract

We present a self-contained, mathematically rigorous, and formally verified Version 2 reconstruction of ARR-2026-1M72VBGYEF9TX8KW. Explicitly retracting every unproved continuum and weak-coupling Yang-Mills mass-gap claim from v1 -- together with v1's invalid global extrapolation of small-field analyticity, its mis-scaled d-dimensional renormalization-group (RG) flow, its divergent Step-2 absorption at the top of the perturbative window, and its reliance on unrefereed companion hypotheses -- we establish a standalone theory of finite-volume logarithmic Sobolev inequalities (LSI) under residual-derivative coupling bounds alongside sharp analytic obstructions. Specifically: (i) On an abstract lattice polymer system equipped with an explicit collar containment axiom, bi-invariant Lie-group directional derivatives, domain-restricted small-field analyticity with coordinate-scaling exponent nu in {0,1}, and the sharp convergence threshold kappa > ln C_Delta, we prove a self-contained spanning-tree DFS polymer-counting bound (Theorem 2.3) and a closed-form volume-independent residual derivative bound strictly on the small-field tube Omega_k(delta_k) (Theorem 2.4), coupled with an exact audit of the perturbative one-loop exit window in d in {2,3,4} exposing v1's 2N_c-fold (6x for SU(3)) exponent inflation and Step-2 divergence (Proposition 2.5); (ii) We prove the Bakry-Emery-Gershgorin matrix-Hessian uniform LSI theorem and Holley-Stroock oscillation bound (Theorem 3.1), an exact unit-vector T2/covariance gradient bound sharp on bivariate Gaussians together with closed-form two-block Young tensorization (Lemma 3.2, Theorem 3.3), and the Triangular Volterra Entropy-Telescoping Theorem (Theorem 3.4), showing that a K-scale decomposition with conditional LSI constants rho_k >= rho_min > 0 and effective cross-scale coupling matrix Gamma_tilde_{j,k} = kappa_{k,j}/sqrt(rho_k rho_j) satisfies a scale-uniform LSI with alpha_LSI >= rho_min(1 - theta)^2 whenever the Schur norm satisfies theta < 1, while exhibiting exact quadratic (K^-2) and exponential (gamma^-2K or (1+gamma)^-2(K-1)) windowed degradation at and above theta = 1, plus Neumann-series exponential spatial decay of correlations (Corollary 3.6); (iii) For SU(N_c) Wilson lattice gauge theory in any dimension d >= 2 on any finite open lattice or periodic torus (L >= 3) under the Hilbert-Schmidt metric (Ric_{SU(N_c)} = (N_c/2) I), we prove an unconditional volume-uniform strong-coupling LSI for beta < beta_BE(d,N_c) = N_c^2/(16(d-1)) (Theorem 4.1), alongside confining R^N and S^1 XY residual-coupled Gibbs criteria (Theorem 4.2); and (iv) We prove four sharp obstruction theorems: an unconditional finite-beta Polyakov-loop No-Go theorem for U(1) Wilson gauge theory on periodic tori in d >= 3 (Theorem 5.1), an exact Z_{N_c} center-symmetry Polyakov-loop spectral-gap ceiling alpha_LSI <= L^{2-d}/(N_c Var(f_P)) for SU(N_c) (Theorem 5.2), an exact middle-binomial exponential collapse bound (N+1) 2^{N-1} exp(-beta(N - 1/N)/2) for the odd-N (N = 2m+1) Curie-Weiss model for all beta > 2 ln 2 (Theorem 5.3), and an exact 1D double-well obstruction proving alpha_LSI(mu_lambda) <= 8 exp(-2015/4096 lambda) -> 0 even as local small-field curvature V_lambda'' >= (11/4) lambda -> +infinity (Theorem 5.4). All 50 audited Lean 4.36.0 declarations covering the algebraic, combinatorial, matrix-spectral, and discrete rational cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 warnings, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float exact rational/SymPy suite (8/8 suites, 9/9 pytest -W error) in public MIT repository lluiseriksson/residual-derivative-windowed-lsi-v2 (tag v1.0.1).

## Full Text

AIRR.SCIENCE · ARR-2026-1M72VBGYEF9TX8KW v2 [Mathematical Physics] 9 Dec 2026

Residual Derivative Bounds, Triangular Volterra
Entropy Telescoping, and Sharp Obstructions for
Finite-Volume Log-Sobolev Inequalities
Self-Contained Reconstruction and Formal Verification (Version 2 of
ARR-2026-1M72VBGYEF9TX8KW)
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 9, 2026
Abstract
We present a self-contained, mathematically rigorous, and formally verified Version 2 reconstruction of ARR-2026-1M72VBGYEF9TX8KW. Explicitly retracting every unproved continuum
and weak-coupling Yang–Mills mass-gap claim from v1—together with v1’s invalid global
extrapolation of small-field analyticity, its mis-scaled d-dimensional renormalization-group (RG)
flow, its divergent Step-2 absorption at the top of the perturbative window, and its reliance on
unrefereed companion hypotheses—we establish a standalone theory of finite-volume logarithmic
Sobolev inequalities (LSI) under residual-derivative coupling bounds alongside sharp analytic
obstructions. Specifically: (i) On an abstract lattice polymer system equipped with an explicit
collar containment axiom, bi-invariant Lie-group directional derivatives, domain-restricted
small-field analyticity with coordinate-scaling exponent ν ∈ {0, 1}, and the sharp convergence
threshold κ > ln Cd , we prove a self-contained spanning-tree DFS polymer-counting bound
(Theorem 2.3) and a closed-form volume-independent residual derivative bound strictly on the
small-field tube Ωk (δk ) (Theorem 2.4), coupled with an exact audit of the perturbative one-loop
exit window in d ∈ {2, 3, 4} exposing v1’s 2Nc -fold (6× for SU (3)) exponent inflation and
Step-2 divergence (Proposition 2.5); (ii) We prove the Bakry–Émery–Gershgorin matrix-Hessian
uniform LSI theorem and Holley–Stroock oscillation bound (Theorem 3.1), an exact unit-vector
T2 /covariance gradient bound sharp on bivariate Gaussians together with closed-form two-block
Young tensorization (Theorem 3.3), and our main hierarchical result: the Triangular Volterra
Entropy-Telescoping Theorem (Theorem 3.4), showing that a K-scale decomposition with condie j,k = κk,j /√ρk ρj
tional LSI constants ρk ≥ ρmin > 0 and effective cross-scale coupling matrix Γ
satisfies a scale-uniform LSI with αLSI ≥ ρmin (1 − θ)2 whenever the Schur norm satisfies θ < 1,
while exhibiting exact quadratic (K −2 ) and exponential (γ −2K or (1 + γ)−2(K−1) ) windowed
degradation at and above θ = 1, plus Neumann-series exponential spatial decay of correlations
(Corollary 3.6); (iii) For SU (Nc ) Wilson lattice gauge theory in any dimension d ≥ 2 on any finite open lattice or periodic torus (L ≥ 3) under the Hilbert–Schmidt metric (RicSU (Nc ) = N2c I),
N2

c
we prove an unconditional volume-uniform strong-coupling LSI for β < βBE (d, Nc ) = 16(d−1)
N
1
(Theorem 4.1), alongside confining R and S XY residual-coupled Gibbs criteria (Theorem 4.2); and (iv) We prove four sharp obstruction theorems demonstrating why uniform
residual-derivative smallness cannot be dropped: an unconditional finite-β Polyakov-loop
No-Go theorem for U (1) Wilson gauge theory on periodic tori in d ≥ 3 (Theorem 5.1), an
exact ZNc center-symmetry Polyakov-loop spectral-gap ceiling αLSI ≤ L2−d /(Nc Var(fP ))
for SU (Nc ) refuting v1’s (β, L)-uniform weak-coupling LSI claim (Theorem 5.2), an exact
β
middle-binomial exponential spectral-gap/LSI collapse bound (N + 1)2N −1 e− 2 (N −1/N ) for
the odd-N (N = 2m + 1) Curie–Weiss model for all β > 2 ln 2 (Theorem 5.3), and an exact
2015
1D double-well obstruction proving αLSI (µλ ) ≤ 8e− 4096 λ → 0 even as local small-field curvature Vλ′′ ≥ 11
4 λ → +∞ (Theorem 5.4). All 50 audited Lean 4.36.0 declarations covering
the algebraic, combinatorial, matrix-spectral, and discrete rational cores are machine-checked

1


in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 warnings, 0
native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]; classical Riemannian analytic steps are proved in prose), paired with an AST-audited zero-float
exact rational/SymPy verification suite (8/8 suites, 9/9 pytest -W error) in public MIT
repository https://github.com/lluiseriksson/residual-derivative-windowed-lsi-v2
(tag v1.0.1).

1

Introduction, Retraction Audit of v1, and Scope

1.1

Explicit Retraction of Invalid v1 Claims

The archived first version of this record (ARR-2026-1M72VBGYEF9TX8KW, v1, February 2026, with
an internal July 2026 audit note) attempted to verify a polymer residual-derivative bound for
Balaban’s multiscale renormalization group [3, 4, 5] and assemble it with companion records
[10, 9, 7, 8] into a volume-uniform logarithmic Sobolev inequality (LSI) and mass gap for SU (Nc )
lattice Yang–Mills theory at weak coupling. Independent mathematical audits exposed five fatal
defects that invalidate both the v1 assembly and its preliminary conditional restatement:
1. Invalid global extrapolation of small-field analyticity. Balaban’s analyticity and
exponential-decay estimates hold only on complexified small-field tubes, never globally on
A = SU (Nc )|E(Λ)| or on large-field complements Zk (B). Yet v1 took supU ∈A in its Lemma 3.2
and Theorem 3.5, silently dropped the collar containment hypothesis X ⊂ N (X), conflated leftand right-invariant directional derivatives, omitted the sharp convergence condition κ > ln Cd ,
and left gk -coordinate rescaling of the analyticity radius α̂1 unverified.
2. Mis-scaled d-dimensional RG flow and missing 2Nc factor. Version 1 applied the
4D logarithmic one-loop flow to all d ≥ 3 (and Remark 4.2 even claimed d ≥ 2), ignoring
that Yang–Mills is super-renormalizable in d = 2, 3 (yielding sublinear Lvol ≲ g −1 and linear
Lvol ≲ g −2 windows, never exponential) and non-renormalizable in d ≥ 5. Even in d = 4,
writing β = 2Nc g −2 gives βk = β −4Nc b0 k ln LRG rather than β −2b0 k ln LRG , so v1 understated
the flow slope by 2Nc (6× for SU (3)) and inflated its window exponent six-fold. Moreover,
summing O(gj2 ) higher-loop step errors over k ∼ g0−2 scales accumulates to O(ln β) or O(1),
not O(1/β).
3. Divergence of Step 2 at k ∼ k∗ (β). Replacing (1 + βk )2q with bare (1 + β)2q makes the
(d−1)k
large-field absorption product (1 + β)2q LRG exp(−cp0 (gk )) diverge as β → ∞ at the top of
the window k = k∗ (β) where gk ≈ γ0 is O(1), even under a hypothetical power-law penalty
(H-P0).
4. Polyakov-loop refutation of (β, Lvol )-uniform LSI on periodic tori. On Λ = (Z/LZ)d
(d ≥ 3), spatially averaged Polyakov loops exhibit |∇fP |2 ≤ L2−d /Nc with exact zero mean
by ZNc center symmetry, refuting any (β, L)-uniform positive LSI constant in weak-coupling
deconfined regimes.
5. Non-self-contained reliance on unproved companion hypotheses. Every main assembly
claim in v1 depended on external unrefereed records and three unproved hypotheses—(H-P0),
(H-YGZ), and (H-DOB-blk)—whose known estimates failed by 104.6 to 105559 orders of magnitude.
Retraction statement. All unconditional and conditional continuum/weak-coupling 4D Yang–
Mills mass-gap and uniform-LSI claims of v1 are hereby formally retracted. The 4D continuum
Yang–Mills existence and mass-gap problem [14] remains completely open and is not claimed or
solved in this work.

2


1.2

Conventions and Scope of Version 2

This v2 manuscript is a 100% self-contained mathematical study of finite-volume functional
inequalities under residual-derivative coupling bounds and their sharp failure modes. Throughout,
let (M, g) be a smooth connected complete Riemannian manifold equipped with a smooth probability
measure dµ(x) = Z −1 e−H(x) dvol(x).
Definition 1.1 (Log-Sobolev and Poincaré Inequalities). We say µ satisfies the logarithmic Sobolev
inequality with constant α > 0, written µ ∈ LSI(α), if for every smooth compactly supported (or
bounded Lipschitz) f : M → R,
Entµ (f ) :=
2

Z
M

f ln f dµ −
2

2

Z
M


f dµ ln
2

2
f dµ ≤
α
M

Z

2


Z

|∇f |2 dµ,

M

(1)

with 0 ln 0 := 0. We denote by αLSI (µ) the supremum of all such α. RSimilarly, µ satisfies the
Poincaré (spectral-gap) inequality with constant λ > 0 if Varµ (g) ≤ λ−1 M |∇g|2 dµ, with optimal
constant λ1 (µ).
Standard linearization f = 1 + εg (ε → 0) in (1) yields Entµ (f 2 ) = 2ε2 Varµ (g) + O(ε3 ) and
2ε2 R
2
|∇g|2 dµ, whence αLSI (µ) ≤ λ1 (µ) [11, 2]. Moreover, by the Otto–Villani
α |∇f | dµ = α
theorem [17], µ ∈ LSI(α) implies the quadratic Talagrand transport-entropy inequality T2 (α):
2 R

W2 (ν, µ)2 ≤

2
KL(ν∥µ)
α

for every probability measure ν ≪ µ.

(2)

For finite discrete spin systems on {−1, +1}N with reversible single-spin flip rates 0 ≤ ci (σ) ≤ 1 and
P
P
(i)
2
2
Dirichlet form E(f, f ) = 12 σ µ(σ) N
i=1 ci (σ)(f (σ ) − f (σ)) , the same convention Entµ (f ) ≤
2
1
α E(f, f ) implies Varµ (g) ≤ α E(g, g) and hence αLSI (µ) ≤ λ1 (µ) ≤ E(f, f )/ Varµ (f ) for every
non-constant f .
Table 1 delineates the exact mathematical boundary of Version 2.
Table 1: Scope and Formalization Boundary of ARR-2026-1M72VBGYEF9TX8KW (v2).
Tier

Content and Mathematical Status

Verification

Tier 1 (Proved &
Formalized)

Localized small-field polymer derivative bounds
(Thms. 2.3–2.4); Bakry–Émery–Gershgorin uniform LSI
(Thm. 3.1); exact two-block Young tensorization & Gaussian
sharpness (Thm. 3.3); Triangular Volterra K-scale
Entropy-Telescoping LSI & Neumann correlation decay
(Thm. 3.4, Cor. 3.6); unconditional strong-coupling SU (Nc )
Nc2
Wilson LSI for β < 16(d−1)
and RN /S 1 Gibbs criteria
(Thms. 4.1–4.2); four sharp obstructions (U (1) finite-β
Polyakov No-Go, SU (Nc ) Polyakov ceiling, Curie–Weiss and
1D double-well exponential collapse: Thms. 5.1–5.4).

Self-contained proofs in
text; 50 audited
Lean 4.36.0 theorems;
8/8 zero-float
Python/SymPy suites
(9/9 pytest -W
error).

Tier 2
(Diagnostic
Audit)

Corrected one-loop perturbative RG exit windows in
d ∈ {2, 3, 4}, exact 2Nc -factor inflation accounting vs. v1,
and Step-2 divergence proof at k = k∗ (β) (Prop. 2.5);
point-by-point reconciliation of all v1 audit flags (Section 7).

Lean 4.36.0
(PolymerBounds.lean)
+ exact
SymPy/Fraction
verification (Suite 2).

Tier 3 (Explicitly
Excluded)

4D continuum SU (Nc ) Yang–Mills existence, mass gap, or
weak-coupling (β, L)-uniform LSI; Balaban’s multi-step
inductive small-field construction [3, 4, 5]; unproved
companion hypotheses (H-P0), (H-YGZ), (H-DOB-blk).

Not claimed; v1
claims explicitly
retracted.

3


2

Domain-Restricted Polymer Residual Derivative Bounds and
RG-Window Audit

We reconstruct the surviving localized polymer mechanism of v1 into a completely self-contained
theorem, fixing every technical defect noted in the v1 reviews: explicit bi-invariant Lie-group
derivatives, explicit collar containment, explicit small-field tube restriction Ωk (δk ), explicit gk coordinate scaling exponent ν ∈ {0, 1}, and the sharp convergence threshold κ > ln Cd .

2.1

Bi-Invariant Lie-Group Derivatives and Lattice Polymer Systems

Let G = SU (Nc ) (Nc ≥ 2) with Lie algebra g = su(Nc ) = {X ∈ CNc ×Nc : X ∗ = −X, tr X = 0},
equipped with the Hilbert–Schmidt inner product
⟨X, Y ⟩HS := Re tr(X ∗ Y ) = − tr(XY ),

∥X∥HS =

q

tr(X ∗ X).

(3)

Because tr((U −1 XU )∗ (U −1 Y U )) = tr(X ∗ Y ) for all U ∈ G, the adjoint representation AdU (X) =
U XU −1 is an orthogonal transformation of (g, ⟨·, ·⟩HS ) and induces a bi-invariant Riemannian
metric on G and on the product configuration space A = G|E(Λ)| over a finite lattice Λ.
Lemma 2.1 (Left- vs. Right-Invariant Derivative Equivalence). For a smooth function F : G → R,
d
U ∈ G, and X ∈ g, define the left-invariant derivative (LX F )(U ) := dt
F (U etX ) and rightt=0
d
invariant derivative (RX F )(U ) := dt
F (etX U ). Then
t=0
(RX F )(U ) = (LAdU −1 X F )(U ),

sup

∥X∥HS =1

|(LX F )(U )| =

sup

∥X∥HS =1

|(RX F )(U )| = |∇F (U )|HS .
(4)

Proof. Since etX U = U (U −1 etX U ) = U et AdU −1 X , differentiating at t = 0 gives (RX F )(U ) =
(LAdU −1 X F )(U ). Because AdU −1 is an isometry of (g, ∥ · ∥HS ), taking the supremum over the unit
sphere {X ∈ g : ∥X∥HS = 1} preserves the norm. (This resolves v1’s notational slip in Lemma 3.2
where a left-invariant field v was differentiated via etvb Ub ; hereafter we use the left-invariant
convention Ub 7→ Ub etXb consistently.)
Definition 2.2 (Domain-Restricted Lattice Polymer System). Let Λk be a finite graph of scale-k
blocks with maximum vertex degree ∆ ≥ 2 (for a d-dimensional hypercubic block lattice, ∆ = 2d),
and let Pk denote the collection of finite connected nonempty subsets (polymers) X ⊂ Λk , with
block cardinality |X| ≥ 1. Consider a scale-k residual functional on A = G|E(Λ)| ,
Sk,res (U ) =

X

R(k) (X; U ) +

X∈Pk

X

B (k) (X; U ),

(5)

X∈Pk

together with a nonempty small-field tube Ωk (δk ) ⊂ A and parameters C0 ∈ N, α̂1 > 0, gk ∈ (0, 1],
′ ≥ 0, and κ > 0 obeying:
ν ∈ {0, 1}, CR , CB
(L1) Collar containment and locality: For each polymer X ⊂ Λk , let E(X) ⊂ E(Λ) denote
the set of fine links intersecting blocks of X, and for any link e ∈ E(Λ) let B(e) ⊂ Λk denote
the (at most 2) scale-k blocks touching e and distk (e, X) := minv∈B(e), u∈X distΛk (v, u).
Each R(k) (X; ·) and B (k) (X; ·) depends only on link variables {Ue : e ∈ N (X)}, where the
dependence link set N (X) ⊂ E(Λ) satisfies the fixed-radius collar containment E(X) ⊂
N (X) ⊂ {e ∈ E(Λ) : distk (e, X) ≤ C0 }. Consequently, every link b ∈ E(Λ) satisfies
S
b ∈ N (X) =⇒ X ∩ Bk (b, C0 ) ̸= ∅, where Bk (b, C0 ) := v∈B(b) {u ∈ Λk : distΛk (v, u) ≤ C0 }
has volume-independent cardinality N0 := |Bk (b, C0 )| ≤ 2(2C0 + 1)d (for Λk ⊂ Zd , or
P 0
m−1 ) ≤ 2(1 + ∆C0 ) for general degree-∆ graphs, ∆ ≥ 2).
N0 ≤ 2(1 + C
m=1 ∆(∆ − 1)

4


(L2) Small-field complex analyticity with coordinate scaling: For every U ∈ Ωk (δk ),
every link b ∈ N (X), and every unit Xb ∈ g (∥Xb ∥HS = 1), the single-variable functions
z 7→ R(k) (X; Ub ezXb , U̸=b ) and z 7→ B (k) (X; Ub ezXb , U̸=b ) extend holomorphically to the open
disc |z| < ρk := α̂1 gkν (where ν = 0 corresponds to unrescaled group coordinates and ν = 1 to
Balaban’s gk -rescaled fluctuation coordinates [5]).
(L3) Exponential activity and boundary decay on the disc: For all U ∈ Ωk (δk ), |z| < ρk ,
and X ∈ Pk ,
|R(k) (X; Ub ezXb , U̸=b )| ≤ CR e−κ|X| ,

′
|B (k) (X; Ub ezXb , U̸=b )| ≤ CB
k|X|e−κ|X| .

(L4) Sharp convergence threshold: Setting C∆ := (∆ + 1)2 , the decay rate satisfies
so that r := C∆ e−κ ∈ (0, 1).

κ > ln C∆ = 2 ln(∆ + 1),

(6)

Theorem 2.3 (Self-Contained Spanning-Tree DFS Polymer Counting). Let Λk be a graph of
maximum degree ∆ ≥ 1 and fix a root vertex v0 ∈ Λk . For every integer n ≥ 1, the number an (v0 )
of connected vertex subsets X ⊂ Λk with v0 ∈ X and |X| = n satisfies
an (v0 ) ≤ (∆ + 1)2(n−1) ≤ (2∆)2(n−1) .

(7)

Proof. Fix an arbitrary ordering of the incident edges at every vertex of Λk . For each connected
subset X ∋ v0 with |X| = n, choose a spanning tree TX of the induced subgraph Λk [X] rooted
at v0 . Because TX has n − 1 edges, a canonical depth-first search (DFS) traversal starting and
ending at v0 traverses every edge of TX exactly twice (once forward to a child, once back to its
parent), yielding a closed walk of length 2(n − 1) (dfs_tree_walk_step_count). At each of the
2(n − 1) steps, the traversal either advances along one of at most ∆ ordered edges incident to
the current vertex, or backtracks to the parent (1 choice)—at most ∆ + 1 choices per step. The
resulting length-2(n − 1) word over an alphabet of size ∆ + 1 uniquely reconstructs the walk
and hence its visited vertex set X. Therefore an (v0 ) ≤ (∆ + 1)2(n−1) ≤ (2∆)2(n−1) . (Tighter
∆n
1
Klarner–Eden bounds an (v0 ) ≤ (∆−1)n+1
≤ (e∆)n hold as well [15, 18]; the elementary
n
DFS bound (7) is completely self-contained and is verified against OEIS A001168/A001931 in
polyomino_2d_exact_counts_le_dfs and Suite 1.)
Theorem 2.4 (Domain-Restricted Residual Derivative Bound). Assume the polymer system (5)
satisfies (L1)–(L4) on the small-field tube Ωk (δk ). Then for every link b ∈ E(Λ) and every unit
Xb ∈ g (∥Xb ∥HS = 1),
sup

U ∈Ωk (δk )

|LXb Sk,res (U )| ≤

N0
α̂1 gkν


CR

r
r
′
+ CB
k
,
1−r
(1 − r)2


(8)

where r = C∆ e−κ < 1 and N0 = |Bk (b, C0 )| are strictly independent of the lattice volume |Λ|.
Proof. By (L1), LXb R(k) (X; U ) = 0 and LXb B (k) (X; U ) = 0 unless b ∈ N (X), which forces
X ∩ Bk (b, C0 ) ̸= ∅. Fix U ∈ Ωk (δk ) and any X with b ∈ N (X). By (L2)–(L3), for any ε ∈ (0, 1),
Cauchy’s integral formula on the circle |z| = (1 − ε)ρk gives
|LXb R(k) (X; U )| ≤

CR e−κ|X|
,
(1 − ε)ρk

|LXb B (k) (X; U )| ≤

′ k|X|e−κ|X|
CB
.
(1 − ε)ρk

Letting ε ↓ 0 removes (1 − ε). Summing over the at most N0 anchor blocks v0 ∈ Bk (b, C0 ) and
n−1
partitioning connected polymers X ∋ v0 by size n = |X| ≥ 1 using Theorem 2.3 (an (v0 ) ≤ C∆
≤
n
C∆ since C∆ ≥ 1), we obtain for any finite cutoff N ≥ |Λk |:
N

N0 X
N0
′
|LXb Sk,res (U )| ≤
CR r n + CB
k nrn ≤
ρk n=1
α̂1 gkν

5


r
r
′
CR
+ CB
k
,
1−r
(1 − r)2


n
where the two partial-sum inequalities follow from the exact algebraic identities (1 − r) N
n=1 r =
PN
N
2
n
N
N
+1
r(1 − r ) and (1 − r)
= r(1 − (N + 1)r + N r
) formalized in Lean 4.36.0
n=1 nr
(polymer_R_sum_bound, polymer_B_sum_bound, localized_residual_deriv_bound). Note that
the supremum in (8) holds strictly on Ωk (δk ) and does not extend to the large-field complement
A \ Ωk (δk ).

P

2.2

Exact Audit of the Perturbative One-Loop RG Window (d ∈ {2, 3, 4}) and
Step-2 Divergence

Proposition 2.5 (Corrected Perturbative Exit Windows and Step-2 Divergence). Let β = 2Nc /g 2
denote the standard Wilson coupling for SU (Nc ), fix a small-field threshold γ0 ∈ (0, 1) and block
c
factor LRG ≥ 2, and consider the tree-level (d = 2, 3) and one-loop (d = 4, with b0 = 11N
)
48π 2
perturbative RG running of gk :
(i) Dimension d = 4 (corrected 2Nc factor): From gk−2 = g −2 − 2b0 k ln LRG , multiplying by
2Nc yields the Wilson-coupling flow
(4)

βk := 2Nc gk−2 = β − cflow k,

(4)

cflow = 4Nc b0 ln LRG =

11Nc2
ln LRG ,
12π 2

(9)

which is exactly 2Nc times v1’s printed slope 2b0 ln LRG (d4 _w il so n_ fl ow _c or re ct ed _s
(4)
lo pe , d4 _v 1_ wi nd ow _i nf la ti on _f ac to r ). Hence gk ≤ γ0 holds up to k∗ = ⌊(β −
(4)
2Nc γ0−2 )/cflow ⌋, giving the logarithmic volume ceiling
(4)

ln Lvol ≤ k∗ ln LRG ≤
2


1  −2
24π 2  −2
g − γ0−2 =
g − γ0−2 .
2b0
11Nc

(10)

2

8π
3
2
For SU (3), 24π
33 = 11 ∈ (7.177, 7.178) (at g = 0.05, γ0 = 0.1, where 1 − (g/γ0 ) = 4 , the
2
−2 ∈ (5.383, 5.384) g −2 ), whereas v1’s omitted 2N = 6 factor
corrected exponent bound is 34 · 8π
c
11 g
inflated this coefficient six-fold to 32.30 g −2 (Suite 2). Furthermore, higher-loop O(gj2 ) per-step
P
−2
2
−2
corrections summed over k ∼ g −2 steps accumulate to k−1
j=0 O(gj ) = O(ln(g /γ0 )) = O(ln β)
rather than O(1/β).

(ii) Dimensions d = 3 and d = 2 (polynomial and sublinear windows): In superrenormalizable d = 3, tree-level dimensional scaling gk2 = LkRG g 2 forces Lvol = LkRG ≤ γ02 g −2 =
γ02
in
2Nc β (strictly linear in β, d3_linear_window_bound), refuting v1’s exponential window
p
2 forces L2
2 g −2 , i.e., L
−1 = γ
d = 3. In d = 2, gk2 = L2k
g
≤
γ
≤
γ
g
β/(2N
0
0
c)
vol
0
RG
vol

(d2_sqrt_window_bound). In d ≥ 5, Yang–Mills is perturbatively non-renormalizable.
(4)

(4)

(iii) Step-2 divergence at k = k∗ (β): For all β > 2Nc γ0−2 (so k∗ (β) ≥ 0), replacing (1 + βk )2q
(4)
by bare (1 + β)2q (q ≥ 1) produces at k = k∗ (β) (where gk ∈ [γ0 /LRG , γ0 ] is O(1) and any
fixed-gk suppression factor s = Cblk e−cp0 (γ0 ) > 0 is bounded below independently of β) the
lower bound
(4)
β→∞
(d−1)k (β)
(1 + β)2q LRG ∗
s ≥ (1 + β)2 s −−−→ +∞
(st ep 2_ ba re _b et a_ di ve rg en ce _w it ne ss ), so large-field absorption diverges even under
power-law (H-P0).
Proof. Part (i) follows directly by multiplying gk−2 = g −2 − 2b0 k ln LRG by 2Nc and noting that
P
−2 − 2b j ln L
−1 = Θ(ln(g −2 /γ −2 )) as g ↑ γ . Part (ii) follows
the harmonic-like sum k−1
0
0
RG )
k
0
j=0 (g
(4−d)k

by solving LRG g 2 ≤ γ02 for Lvol = LkRG . Part (iii) follows from (1 + β)2 ≥ β for β ≥ 0, so
(1 + β)2 s ≥ M whenever β ≥ M/s.

6


3

Uniform and Windowed Finite-Volume LSI via Bakry–Émery
and Triangular Volterra Entropy Telescoping

We now establish our positive, completely self-contained functional-inequality theorems on product
Q
QK−1
manifolds M = N
i=1 Mi and hierarchical K-scale spaces M =
k=0 Mk .

3.1

Bakry–Émery–Gershgorin Matrix-Hessian Uniform LSI

Theorem 3.1 (Bakry–Émery–Gershgorin Uniform LSI and Holley–Stroock Perturbation). Let
Q
M= N
i=1 Mi be a product of smooth connected complete Riemannian manifolds, and let dµ(x) =
−1
−H(x)
Z e
dvol(x) with smooth H(x) = H0 (x) + Hres (x).
(i) Matrix-Hessian Gershgorin criterion: Assume that for every x ∈ M and every i ∈
{1, . . . , N }, the single-site curvature-plus-Hessian satisfies RicMi + Hessii H0 (x) ⪰ ρi I, and
the off-diagonal mixed second derivatives satisfy ∥∇i ∇j H0 (x)∥op ≤ κij (i ̸= j, κij = κji ≥ 0,
κii = 0). If there exists α > 0 such that
ρi −

X

κij ≥ α > 0

∀i ∈ {1, . . . , N },

(11)

j̸=i

then RicM + Hess H0 ⪰ αI globally on M , and the measure µ0 ∝ e−H0 dvol satisfies µ0 ∈ LSI(α)
with constant α strictly independent of N .
(ii) Holley–Stroock bounded residual perturbation: If in addition osc(Hres ) := sup Hres −
inf Hres ≤ ω < ∞, then µ ∈ LSI(αe−2ω ).
Proof. For any tangent vector v = (v1 , . . . , vN ) ∈ Tx M with norms wi := ∥vi ∥, the product
structure of M yields
⟨v, (RicM + Hess H0 )v⟩ =
≥

N
X

X

i=1

i̸=j

⟨vi , (RicMi + Hessii H0 )vi ⟩ +

N
X

ρi wi2 −

i=1

X

⟨vi , (∇i ∇j H0 )vj ⟩

κij wi wj .

i̸=j

Using wi wj ≤ 12 (wi2 + wj2 ), symmetry κij = κji , and (11) (formalized without square roots in
Lean 4.36.0 as gershgorin_quad_form_lower and bakry_emery_gershgorin_matrix_lsi),
N
X

ρi wi2 −

i=1

X
i̸=j

κij wi wj ≥

N
X





ρi −

i=1

X
j̸=i

κij  wi2 ≥ α

N
X

wi2 = α∥v∥2 .

i=1

By the Bakry–Émery theorem [1, 2], RicM + Hess H0 ⪰ αI implies µ0 ∈ LSI(α). Part (ii) follows
dµ/dµ0
immediately from the Holley–Stroock perturbation lemma [13]: since e−ω ≤ inf(dµ/dµ
≤ eω (more
0)
−Hres

e
precisely, sup
= eosc(Hres ) ≤ eω , and in fact the sharp Holley–Stroock variational identity
inf e−Hres R
Entµ (f 2 ) = inf c>0 [f 2 ln(f 2 /c) − f 2 + c]dµ gives αLSI (µ) ≥ αe− osc(Hres ) ≥ αe−2ω ; we use the
conservative factor e−2ω matching holley_stroock_monotone and v1’s (H-YGZ) audit).

3.2

Exact Conditional Covariance-Gradient Lemma and Two-Block Tensorization

Lemma 3.2 (Unit-Vector Conditional Covariance-Gradient Bound). Let M1 , M2 be smooth
connected complete Riemannian manifolds with smooth Gibbs probability measure dµ(x1 , x2 ) =
Z −1 e−H(x1 ,x2 ) dvol(x1 )dvol(x2 ). Assume:
7


(a) For every x2 ∈ M2 , the conditional law µ1 (· | x2 ) ∝ e−H(·,x2 ) dvol(x1 ) satisfies LSI(ρ1 ) with
ρ1 > 0;
(b) sup(x1 ,x2 )∈M1 ×M2 ∥∇1 ∇2 H(x1 , x2 )∥op ≤ κ.
q

Then for every smooth f : M1 × M2 → (0, ∞), setting u(x2 ) := Eµ1 (·|x2 ) [f 2 ] (assuming differentiation under the integral sign is justified, e.g., M1 compact or f, ∇f, ∇2 H suitably integrable), we
have pointwise on M2 :
q
κq
(12)
|∇2 u(x2 )| ≤ Eµ1 [|∇2 f |2 ] +
Eµ1 [|∇1 f |2 ].
ρ1
Moreover, the constant κ/ρ1 is sharp: equality holds identically for every normalizable bivariate
Gaussian H(x1 , x2 ) = 12 ρ1 x21 + 12 ρ2 x22 + κx1 x2 (ρ1 , ρ2 > 0, ρ1 ρ2 > κ2 ) on the exponential test
function f (x1 , x2 ) = eax1 /2 (a ̸= 0).
Proof. Fix x2 ∈ M2 and an arbitrary unit tangent vector e ∈ Tx2 M2 . Differentiating u(x2 )2 =
Eµ1 [f 2 ] in the direction e yields
2u⟨∇2 u, e⟩ = 2Eµ1 [f ⟨∇2 f, e⟩] − Covµ1 f 2 , he ,

he (x1 ) := ⟨∇2 H(x1 , x2 ), e⟩.


(13)

q

By Cauchy–Schwarz and |e| = 1, |Eµ1 [f ⟨∇2 f, e⟩]| ≤ u Eµ1 [|∇2 f |2 ]. For the covariance term,
define the tilted probability measure dµ̃1 := (f 2 /u2 )dµ1 , so that KL(µ̃1 ∥µ1 ) = u−2 Entµ1 (f 2 ).
By assumption (b), the scalar function he : M1 → R is globally κ-Lipschitz (|∇1 he (x1 )| ≤
∥∇1 ∇2 H∥op |e| ≤ κ). Applying Kantorovich–Rubinstein duality, W1 ≤ W2 , the Otto–Villani
inequality (2) for µ1 ∈ LSI(ρ1 ), and LSI(ρ1 ) itself [16]:
| Covµ1 (f 2 , he )| = u2

Z

he dµ̃1 −

s
2

≤u κ

Z

he dµ1 ≤ u2 κW1 (µ̃1 , µ1 )

2
2κ q
KL(µ̃1 ∥µ1 ) ≤
u Eµ1 [|∇1 f |2 ].
ρ1
ρ1

Substituting both estimates into (13), dividing by 2u > 0, and taking the supremum over all unit
e ∈ Tx2 M2 yields (12). For sharpness on the bivariate Gaussian, µ1 (· | x2 ) = N (− ρκ1 x2 , ρ−1
1 ), so
aκ
a
κ
u(x2 ) = exp(− 2ρ
) satisfies |∂2 u| = |a|κ
x2 + 4ρ
2ρ1 u = ρ1
1
1
sian_covariance_sharp, Suite 4).
2

q

Eµ1 [|∂1 f |2 ] with ∂2 f ≡ 0 (bivariate_gaus

Theorem 3.3 (Closed-Form Two-Block Tensorization). Under the hypotheses of Lemma 3.2,
assume further that the marginal law µ̄2 on M2 satisfies µ̄2 ∈ LSI(ρ̄2 ) with ρ̄2 > 0. Then for every
η > 0, µ ∈ LSI(α(η)) where
1
= max
α(η)

(

1
(1 + η −1 )κ2 1 + η
+
,
ρ1
ρ̄2
ρ̄2 ρ21

)

.

(14)

In particular,
in the symmetric case ρ1 = ρ̄2 = ρ with θ := κ/ρ ≥ 0, optimizing η∗ (θ) =
√
1 2
2 + 4 yields
θ
+
θ
θ
2
ρ
√
αLSI (µ) ≥
for every θ ≥ 0.
(15)
 >0
1 2
1 + 2 θ + θ θ2 + 4
Proof. By the exact chain rule for relative entropy, Entµ (f 2 ) = Eµ [Entµ1 (f 2 )]+Entµ̄2 (u2 ). Applying
µ1 ∈ LSI(ρ1 ), µ̄2 ∈ LSI(ρ̄2 ), Lemma 3.2, and Young’s inequality (a + b)2 ≤ (1 + η)a2 + (1 + η −1 )b2
(young_ineq, two_block_young_tensorization),
1
(1 + η −1 )κ2
Entµ (f ) ≤ 2
+
ρ1
ρ̄2 ρ21
2

!

Eµ [|∇1 f |2 ] +

2(1 + η)
2
Eµ [|∇2 f |2 ] ≤
Eµ [|∇f |2 ].
ρ̄2
α(η)

Approximating general smooth f by fε = f 2 + ε2 (ε ↓ 0, noting |∇fε | ≤ |∇f |) √
removes positivity.
Setting ρ1 = ρ̄2 = ρ and solving 1 + (1 + η −1 )θ2 = 1 + η yields η∗ (θ) = 12 (θ2 + θ θ2 + 4) and (15)
(Suite 4).
p

8


3.3

The Triangular Volterra Multiscale Entropy-Telescoping Theorem

We now generalize Theorem 3.3 to an arbitrary K-scale hierarchical decomposition, clarifying the
exact mechanism governing multiscale entropy telescoping.
Theorem 3.4 (Triangular Volterra Entropy-Telescoping Theorem). Let M = M0 ×M1 ×· · ·×MK−1
be a product of K ≥ 1 smooth connected complete Riemannian manifolds with smooth Gibbs
probability measure dµ(x) = Z −1 e−H(x) dvol(x). For each scale k ∈ {0, . . . , K − 1}, define the
Q
marginal effective Hamiltonian on M≥k = K−1
j=k Mj by
H (k) (x≥k ) := − ln

Z
M<k

e−H(x<k ,x≥k ) dvol(x<k ),

H (0) := H,

(16)

(k)

and let µk (· | x>k ) denote the conditional law of xk given x>k (density ∝ e−H (xk ,x>k ) ). Assume
that each H (k) is C 2 and that differentiation under the integral sign in x≥k 7→ Eµk [fk2 ] holds for
bounded smooth positive f (automatically satisfied when all Mj are compact, or on Rdj under
standard polynomial-growth confining bounds), and assume:
(1) Every conditional law satisfies µk (· | x>k ) ∈ LSI(ρk ) uniformly in x>k , with ρk ≥ ρmin > 0;
(2) For every 0 ≤ k < j ≤ K − 1, the effective cross-scale mixed Hessian satisfies the uniform
bound supx≥k ∥∇k ∇j H (k) (x≥k )∥op ≤ κk,j .
e ∈ RK×K by Γ
e := κ /√ρ ρj
Define the strictly lower-triangular non-negative coupling matrix Γ
j,k
k,j
k
for j > k and 0 otherwise, with Schur row and column sums

θr := max

0≤j<K

j−1
X

e ,
Γ
j,k

K−1
X

θc := max

0≤k<K

k=0

e ,
Γ
j,k

θ :=

p

θr θc .

j=k+1

(i) Scale-uniform contraction regime (θ < 1): Whenever θ < 1, the measure µ satisfies the
global logarithmic Sobolev inequality with constant strictly independent of the number of scales
K:
αLSI (µ) ≥ ρmin (1 − θ)2 > 0.
(17)
e is strictly lower-triangular, (I −Γ)
e −1 =
(ii) Exact windowed resolvent regimes (θ ≥ 1): Since Γ
PK−1 e m
e −1 ∥−2 .
always exists entrywise non-negatively, yielding αLSI (µ) ≥ ρmin ∥(I − Γ)
m=0 Γ
2→2
Specifically:
j−k 1
e
e −1
• Nearest-scale coupling (Γ
k+1,k = γ, others 0): (I − Γ)j,k = γ
j≥k . For γ < 1, αLSI ≥
2
ρmin (1 − γ) uniformly in K; at criticality γ = 1, αLSI ≥ ρmin /K 2 (polynomial window


γ−1 2
(exponential window decay).
K
γ −1
e = γ for all j > k): (I − Γ)
e −1 = δ + γ(1 + γ)j−k−1 1
• All-to-all constant coupling (Γ
j,k
jk
j>k
j,k
K−1
−2(K−1)
with row/column sums ≤ (1 + γ)
, giving αLSI ≥ ρmin (1 + γ)
.

decay); for γ > 1, αLSI ≥ ρmin


q

q

Proof. Let f > 0 be smooth and set fk (x≥k ) := Eµ [f 2 | x≥k ] (f0 = f , fK = Eµ [f 2 ]). Iterating
the chain rule for relative entropy telescopes Entµ (f 2 ) exactly across the K scales:
Entµ (f 2 ) =

K−1
X

Eµ Entµj (·|x>j ) (fj2 ) ≤ 2


j=0

K−1
X

K−1
X
1
Eµ [|∇j fj |2 ] = 2
ũ2j ,
ρ
j=0 j
j=0

(18)

√
where ũj := ∥∇j fj ∥L2 (µ) / ρj . For each 0 ≤ k < j ≤ K − 1, applying Lemma 3.2 to the conditional
expectation fk+1 =

q

Eµk [fk2 ] with respect to coordinate xj gives pointwise
|∇j fk+1 | ≤

q

Eµk [|∇j fk |2 ] +
9

κk,j q
Eµk [|∇k fk |2 ].
ρk


Taking L2 (µ)-norms, applying Minkowski’s inequality and the tower property Eµ [Eµk [·]] = Eµ [·]
yields
κk,j
∥∇j fk+1 ∥2 ≤ ∥∇j fk ∥2 +
∥∇k fk ∥2 .
ρk
Summing this inequality over k = 0, 1, . . . , j − 1 telescopes ∥∇j fk ∥2 from f0 = f to fj :
∥∇j fj ∥2 ≤ ∥∇j f ∥2 +
Dividing both sides by
Volterra inequality

√

j−1
X

κk,j
∥∇k fk ∥2 .
ρk
k=0

√
ρj and setting g̃j := ∥∇j f ∥2 / ρj yields the exact componentwise discrete
0 ≤ ũj ≤ g̃j +

j−1
X

e ũ = g̃j + (Γũ)
e j.
Γ
j,k k

(19)

k=0

e 2 ≤ θr θc ∥ũ∥2 = θ 2 ∥ũ∥2 . Applying
For part (i), by Schur’s test (schur_test_l2_bound), ∥Γũ∥
2
2
2
Young’s inequality with the optimal parameter η = (1−θ)/θ > 0 (for θ > 0; trivial at θ = 0) cancels
the cross-term completely without taking square roots (volterra_young_contraction_core,
volterra_contraction_l2_bound, volterra_weighted_lsi_uniform):
K−1
X
j=0

ũ2j ≤

K−1
K−1
X
X
X
X
1 K−1
1
1 2 K−1
2
2
2
2
ũj =⇒ (1 − θ)
ũj ≤
g̃j2 ≤
Eµ [|∇f |2 ].
g̃j + · θ
1 − θ j=0
θ
ρ
min
j=0
j=0
j=0

e is strictly lower-triangular and
Combining this with (18) gives (17). For part (ii), because Γ
−1
e
entrywise non-negative, iterating (19) yields ũ ≤ (I − Γ)
g̃ componentwise, whence ∥ũ∥2 ≤
−1
e
∥(I − Γ) ∥2→2 ∥g̃∥2 . In both the nearest-scale and all-to-all regimes, the explicit inverse ene
tries follow by direct multiplication (I − Γ)R
= I (verified symbolically in Suite 5 and in
Lean 4.36.0 via volterra_nearest_scale_subcritical, volterra_critical_linear_growth,
volterra_supercritical_exp_growth, and volterra_all_to_all_growth), and Schur’s test on
R bounds ∥R∥2→2 by the stated row/column sums.

(a) Volterra Entropy-Telescoping Regimes (Thm. 3.4)

(b) Two-Block vs. Gershgorin & Volterra Bounds
1.0

Normalized LSI lower bound α/ρ

Normalized LSI bound αK/ρmin

100
10−1
10−2
10−3
Subcritical nearest (γ = 0.3, uniform)
Subcritical nearest (γ = 0.6, uniform)
Critical nearest (γ = 1, K −2)
Supercritical nearest (γ = 1.25, exp.)
All-to-all (γ = 0.25, (1 + γ)−2(K − 1))

10−4
10−5

1

5

10

15

Number of hierarchical scales K

0.8
0.6
0.4
0.2
0.0

20

Two-block optimal (1 + η * (θ))−1 (Thm. 3.3)
Bakry–Émery Gershgorin max(0, 1 − θ) (Thm. 3.1)
Multi-scale Volterra (1 − θ)2+ (Thm. 3.4)
Contraction threshold θ = 1

0.0

0.5

1.0

1.5

2.0

Dimensionless coupling ratio θ = κ/ρ

2.5

Figure 1: (a) Normalized LSI lower bound αK /ρmin across K hierarchical scales under Theorem 3.4,
contrasting scale-uniform subcritical contraction (γ < 1), critical polynomial window decay (K −2 ),
supercritical nearest-scale exponential decay (γ > 1), and all-to-all constant coupling (1+γ)−2(K−1) .
(b) Exact two-block optimal tensorization bound (15) vs. Bakry–Émery Gershgorin max(0, 1 − θ)
and multi-scale Volterra (1 − θ)2+ .

10


Remark 3.5 (Structural Relation to Multiscale RG). Theorem 3.4 makes completely transparent
why hierarchical entropy telescoping requires control of the integrated effective Hamiltonian H (k) in
(16) rather than only the bare action H: integrating out fine modes x<k induces effective couplings
∇k ∇j H (k) (whose non-local part is precisely the polymer residual Sk,res of Section 2). Whenever
e = κ /√ρ ρj crosses unity, the LSI constant transitions sharply from
the dimensionless ratio Γ
j,k
k,j
k
scale-uniformity to polynomial or exponential collapse across the window (Figure 1a).
Corollary 3.6 (Exponential Entropy Dissipation, Concentration, and Correlation Decay). Let
µ ∈ LSI(α) with α > 0 (e.g., via Theorems 3.1 or 3.4), and let (Pt )t≥0 be the symmetric Langevin
diffusion semigroup generated by L = ∆ − ⟨∇H, ∇·⟩. Then:
(i) Exponential entropy and variance dissipation: For every smooth f > 0 and t ≥ 0,
Entµ (Pt f ) ≤ e−2αt Entµ (f ) and Varµ (Pt g) ≤ e−2αt Varµ (g).
(ii) Herbst sub-Gaussian concentration: Every 1-Lipschitz function F : M → R satisfies
µ(F − Eµ [F ] ≥ r) ≤ exp(−αr2 /2) for all r ≥ 0.
(iii) Neumann-series exponential spatial decay of correlations: On RN under the matrixHessian hypothesis of Theorem 3.1(i) with Hres = 0 and finite-range coupling (κij = 0 whenever
P
the interaction-graph distance d(i, j) > 1), ρi ≥ ρmin > 0, and θ := maxi ρ−1
j̸=i κij < 1, the
i
Helffer–Sjöstrand / Brascamp–Lieb inverse-Hessian bound [12] combined with the Neumann
P
−1
m −1 (where (D −1 K)m = 0 for m < d(i, j)) gives for any
series A−1 = ∞
m=0 (D K) D
ij
single-coordinate observables fi (xi ), gj (xj ) with bounded derivatives:
| Covµ (fi , gj )| ≤ ∥∂i fi ∥∞ ∥∂j gj ∥∞

θd(i,j)
.
ρmin (1 − θ)

(20)

Proof. Parts (i) and (ii) are standard consequences of LSI(α) [2]. For part (iii), by the Helffer–
Sjöstrand covariance identity [12], Covµ (fi , gj ) = Eµ [∂i fi ui ] where u = (u1 , . . . , uN ) solves the
P
Witten-Laplacian system (−L + ∂ℓ2 H)uℓ + r̸=ℓ (∂ℓ ∂r H)ur = ∂ℓ gj (∂ℓ gj = 0 for ℓ =
̸ j). Since
−L is a Markov diffusion generator and ∂ℓ2 H ≥ ρℓ > 0, the elliptic maximum principle yields
P
ρℓ ∥uℓ ∥∞ ≤ ∥∂ℓ gj ∥∞ + r̸=ℓ κℓr ∥ur ∥∞ , i.e., (D − K)∥u∥∞ ≤ ∥∇gj ∥∞ componentwise. Because
P
−1
m −1 is entrywise non-negative, ∥u ∥
−1
A−1 = (D − K)−1 = ∞
i ∞ ≤ (A )ij ∥∂j gj ∥∞ .
m=0 (D K) D
−1
−1
m
Since ∥D K∥∞→∞ ≤ θ < 1 and (D K)ij = 0 for all m < d(i, j), every entry satisfies
d(i,j)

θ
m
(A−1 )ij ≤ ρ−1
m≥d(i,j) θ = ρmin (1−θ) (neumann_series_covariance_decay, verified on exact
min
8-site periodic chain inverses in Suite 3).

P

4

Applications to Compact Lie-Group and Lattice Gibbs Models

4.1

Unconditional Strong-Coupling LSI for SU (Nc ) Wilson Lattice Gauge Theory

Let Λ be either a finite open hypercubic lattice in Zd or a periodic torus (Z/LZ)d with L ≥ 3
(d ≥ 2). The Wilson lattice gauge measure [19] on A = SU (Nc )|E(Λ)| (Nc ≥ 2) at coupling β ≥ 0 is
dµβ,Λ (U ) =

1
Zβ,Λ

exp − HW (U )

 Y

dUe ,

e∈E(Λ)

HW (U ) = −

β X
Re tr(Up ),
Nc p∈P (Λ)

(21)

where dUe is normalized Haar measure on SU (Nc ) and Up = Ue1 Ue2 Ue−1
Ue−1
is the ordered
3
4
holonomy around plaquette p.
Theorem 4.1 (Unconditional Volume-Uniform Strong-Coupling Wilson LSI). Equip SU (Nc )|E(Λ)|
with the product bi-invariant metric induced by ⟨X, Y ⟩HS = Re tr(X ∗ Y ) on su(Nc ) (under which

11


RicSU (Nc ) = N2c I). For every dimension d ≥ 2, every Nc ≥ 2, every finite open lattice or periodic
torus Λ (L ≥ 3), and every coupling
0 ≤ β < βBE (d, Nc ) :=

Nc2
,
16(d − 1)

(22)

the Wilson measure µβ,Λ satisfies the unconditional, volume-uniform logarithmic Sobolev inequality
αLSI (µβ,Λ ) ≥

Nc 8(d − 1)β
> 0.
−
2
Nc

(23)

1
3
9
Explicitly: βBE (4, 2) = 12
, βBE (4, 3) = 16
, βBE (3, 2) = 81 , and βBE (3, 3) = 32
.

Proof. First, on any compact semisimple Lie group with bi-invariant metric, the Ricci tensor
is Ric(X, Y ) = − 14 B(X, Y ) where B(X, Y ) = tr(adX ◦ adY ) is the Killing form. For su(Nc ),
B(X, Y ) = 2Nc tr(XY ) = −2Nc ⟨X, Y ⟩HS , giving RicSU (Nc ) = N2c I (for SU (2), the unit-speed
√
3−1
geodesic exp(t √i2 σ3 ) gives S 3 ( 2) with Ric = (√
= 1 = 22 , verified explicitly via Pauli matrices
2)2
in Suite 6; scaling the metric by 2 rescales Ric to N4c I, su_nc_ricci_metric_scaling).
Next, fix a single plaquette term hp (U ) = − Nβc Re tr(Up ) and unit tangent vectors X, Y ∈ su(Nc )
(∥X∥HS = ∥Y ∥HS = 1). Because L ≥ 3 (or Λ is open), the four edges of p are distinct.
• Diagonal second derivative (same link ea ∈ p): Along the geodesic Uea (t) = Uea etX ,
d2
Re tr(AetX B) = | Re tr(AX 2 B)| = | Re tr((−X)∗ (XBA))|
dt2 t=0
≤ ∥X∥HS ∥XBA∥HS = ∥X∥2HS = 1,
since BA ∈ SU (Nc ) is unitary and preserves ∥ · ∥HS . Thus ∥ Hessea ea hp ∥op ≤ Nβc .
• Off-diagonal mixed second derivative (distinct links ea ̸= eb ∈ p): Differentiating along esX at
ea and etY at eb (with sign ±1 for inverse edges) yields
∂2
Re tr(AesX BetY C) = | Re tr((AXB)(Y C))|
∂s∂t 0,0
≤ ∥AXB∥HS ∥Y C∥HS = ∥X∥HS ∥Y ∥HS = 1,
so ∥∇ea ∇eb hp ∥op ≤ Nβc .
In a d-dimensional hypercubic lattice, each link e belongs to at most 2(d − 1) plaquettes, and each
plaquette contains 1 diagonal occurrence of e and 3 distinct off-diagonal neighbor links. Summing
over all plaquettes containing e:
Nc 2(d − 1)β
RicSU (Nc ) + Hessee HW ⪰
−
I,
2
Nc
X
β
6(d − 1)β
∥∇e ∇e′ HW ∥op ≤ 3 · 2(d − 1)
=
.
Nc
Nc
e′ ̸=e


Applying Theorem 3.1(i) with ρe = N2c − 2(d−1)β
gives ρe −
Nc
2


P

e′ ̸=e κee′

≥ N2c − 8(d−1)β
> 0
Nc

Nc
precisely when β < 16(d−1)
(wilson_plaquette_degree_identity, wilson_bakry_emery_threshold,
wilson_explicit_su2_su3_thresholds).

12


(a) Unconditional Strong-Coupling Wilson LSI (Thm. 4.1)
d = 4, SU(2) (βBE = 1/12)
d = 4, SU(3) (βBE = 3/16)

Guaranteed LSI constant αLSI

1.4

d = 3, SU(2) (βBE = 1/8)

d = 3, SU(3) (βBE = 9/32)

1.2

Holley--Stroock SU(3) (nplaq = 24)

1.0
0.8
0.6
0.4
0.2
0.0
0.00

0.05

0.10

0.15

0.20
Wilson coupling β

0.25

*
Max window exponent log10 Lvol
(log scale)

1.6

0.30

104

(b) Perturbative Exit Window Audit: d = 2, 3, 4 (Prop. 2.5)

103
102
101
100

v1 printed d = 4 (6 × inflated; missing 2Nc)
Corrected d = 4, SU(3) ( 811π (g−2 − γ0−2))
Corrected d = 3 (linear L ≤ γ02g−2)
Corrected d = 2 (sublinear L ≤ γ0g−1)
2

10−1
10−2
100

150

200

250

300

350

400

450

Inverse squared bare coupling g−2 (γ0 = 0.1)

500

Figure 2: (a) Unconditional strong-coupling Bakry–Émery–Gershgorin LSI lower bound (23) for
SU (2) and SU (3) Wilson lattice gauge theory in d = 3, 4, contrasted with the exponentially decaying
Holley–Stroock bound (Nc /2)e−2βnplaq . (b) Perturbative RG exit window audit (Proposition 2.5):
2
corrected d = 4 SU (3) slope 8π
11 vs. v1’s 6×-inflated slope, alongside strictly linear (d = 3) and
square-root (d = 2) windows.

4.2

Confining RN and S 1 XY Residual-Coupled Lattice Gibbs Models

Theorem 4.2 (Volume-Uniform LSI for Confining RN and S 1 Lattice Gibbs Measures).
(i) Confining RN Gibbs measure with residual coupling: On RN , let the Hamiltonian be

P
m2 2
4
H(x) = N
i=1 P
2 xi + λxi + R(x) with m > 0, λ ≥ 0, and smooth residual R satisfying
∂i2 R ≥ −r0 and j̸=i ∥∂i ∂j R∥∞ ≤ κrow . Whenever m2 − r0 − κrow ≥ α > 0, the Gibbs measure
µ ∝ e−H satisfies µ ∈ LSI(α) uniformly in N (with exponential correlation decay (20) for
finite-range R).
(ii) High-temperature S 1 XY model: On (S 1 )N with HXY (θ) = −β {i,j}∈E cos(θi − θj ) on
a graph of maximum degree ∆, note that RicS 1 = 0 so Bakry–Émery alone cannot give
positive curvature directly; however, each single-site conditional density dµi (θi | θ−i ) ∝
P
exp(β j∼i cos(θi − θj ))dθi is a bounded perturbation of uniform Haar measure on S 1 (which
satisfies LSI(1) [2]) with oscillation at most 2β∆, hence µi ∈ LSI(ρ1 ) with ρ1 = e−2β∆ (Holley–
Stroock). Since |∂i ∂j HXY | ≤ β for j ∼ i, Otto–Reznikoff’s criterion [16] (or our Theorem 3.4
on any bipartite/colored block ordering when the effective coupling stays below threshold) yields
a volume-uniform LSI whenever β∆e2β∆ < 1 (e.g., β < (e∆)−1 ).
P

2

Proof. Part (i) follows directly from Theorem 3.1(i) since ∂i2 ( m2 x2i + λx4i ) = m2 + 12λx2i ≥ m2 .
For part (ii), the single-site conditional measure has osc ≤ 2β∆ around the uniform law on S 1
(αLSI (Unif(S 1 )) = 1, sharp by Fourier mode cos θ), so Holley–Stroock gives ρi ≥ e−2β∆ ; applying
Otto–Reznikoff [16] (Theorem 1) with Aii = ρi and Aij = −β1i∼j yields A ⪰ (e−2β∆ − β∆)I,
which is strictly positive whenever β∆e2β∆ < 1 (verified for β < (e∆)−1 since e−1 e2/e = e2/e−1 < 1
as 2 < e).

5

Sharp Obstructions: Why Uniform Residual-Derivative Smallness Cannot Be Dropped

We now prove four rigorous obstruction theorems showing precisely why dropping uniform coupling
smallness—or relying solely on local small-field convexity—causes global LSI collapse, directly
explaining why v1’s weak-coupling claims fail.
13


5.1

Polyakov-Loop Obstructions on Periodic Tori (d ≥ 3)

On the periodic torus Λ = (Z/LZ)d (d ≥ 3, L ≥ 3), denote sites by x = (x1 , x⊥ ) with x1 ∈ Z/LZ
and x⊥ ∈ (Z/LZ)d−1 . For each spatial column x⊥ , define the temporal Polyakov loop holonomy
Q
Wx⊥ (U ) := L−1
j=0 U(x⊥ +je1 ,1) .
Theorem 5.1 (Unconditional Finite-β Polyakov-Loop No-Go for U (1) Wilson Gauge Theory).
Consider U (1) Wilson lattice gauge theory
on Λ = (Z/LZ)d (d ≥ 3, L ≥ 3) with S(θ) =

P
d
d
d
p∈P (Λ) (1 − cos θp ), |E| = dL , |P | = 2 L , and spatially averaged Polyakov loop
fP (θ) :=



1
Ld−1

cos 

X
x⊥

∈(Z/LZ)d−1

L−1
X



θ(x⊥ +je1 ,1)  .

j=0

Then for every β ≥ 4π21|P | :
(i) Eµβ,L [fP ] = 0 identically and |∇fP (θ)|2 ≤ L2−d everywhere on (S 1 )|E| .
(ii) The mean Wilson action obeys the explicit finite-β bound
Eµβ,L [S(θ)] ≤

2 + |E| ln(8π 2 |P |β)
.
β

(24)

2

(iii) Whenever ε(β, L) := (d−1)L
Eµβ,L [S(θ)] < 1 (in particular for all sufficiently large β at any
2
fixed L),
2L2−d
β→∞
L→∞
U (1)
U (1)
−−−→ 2L2−d −−−−→ 0.
(25)
αLSI (µβ,L ) ≤ λ1 (µβ,L ) ≤
1 − ε(β, L)
Proof. (i) The global temporal-slice shift θ(x,1) 7→ θ(x,1) + π for all x with x1 = 0 leaves every
plaquette angle θp invariant while sending fP 7→ −fP , so Eµβ,L [fP ] = 0. Each of the Ld temporal
links appears in exactly one column loop with |∂e fP | ≤ L−(d−1) , giving |∇fP |2 ≤ Ld · L−2(d−1) =
L2−d .
R
(ii) Let F (β) := − ln Z(β) = − ln e−βS(θ) dθ. Since S ≥ 0, F (β/2) ≥ 0, and F ′′ (β) =
− Varµβ (S) ≤ 0 (F is concave). On the cube Bε = {θ : |θe | ≤ ε ∀e} with ε = (8|P |β)−1/2 ≤ π
(valid for β ≥ 8π21|P | ), every plaquette satisfies |θp | ≤ 4ε and 1 − cos θp ≤ 12 θp2 ≤ 8ε2 , so βS(θ) ≤ 1
2
on Bε . Hence Z(β) ≥ e−1 (ε/π)|E| = e−1 (8π 2 |P |β)−|E|/2 , giving F (β) ≤ 1 + |E|
2 ln(8π |P |β). By
concavity,
F (β) − F (β/2)
2F (β)
2 + |E| ln(8π 2 |P |β)
≤
≤
.
Eµβ [S] = F ′ (β) ≤
β/2
β
β

(iii) Let P (θ) := L−(d−1) x⊥ eiΘ(x⊥ ) where Θ(x⊥ ) = L−1
j=0 θ(x⊥ +je1 ,1) . By invariance under
the continuous slice shift θ(0,x⊥ ;1) 7→ θ(0,x⊥ ;1) + ϕ, Varµβ (fP ) = E[(Re P )2 ] = 12 E[|P |2 ]. For any
pair x⊥ , y⊥ , a shortest Manhattan path on (Z/LZ)d−1 has length ≤ (d − 1)⌊L/2⌋ ≤ d−1
2 L, so
d−1 2
Θ(x⊥ )−Θ(y⊥ ) equals a signed sum of M ≤ 2 L plaquette angles αm . Using the exact elementary
inequality
P


2 1 − cos

M
X


αm = ei

P

P
m

αm

−1

2

≤

m=1

M
X
m=1

!2

|eiαm − 1|

≤M

M
X

2(1 − cos αm ),

m=1

2

we obtain 1 − cos(Θ(x⊥ ) − Θ(y⊥ )) ≤ (d−1)L
S(θ). Averaging over all (x⊥ , y⊥ ) yields |P (θ)|2 ≥
2
2

1− (d−1)L
S(θ), hence Varµβ (fP ) ≥ 21 (1−ε(β, L)). Combining with αLSI ≤ λ1 ≤ E[|∇fP |2 ]/ Var(fP )
2
yields (25) (u1_polyakov_nogo_ceiling).

14


Theorem 5.2 (Exact SU (Nc ) Polyakov-Loop Spectral-Gap Ceiling on Periodic Tori). For SU (Nc )
Wilson lattice gauge theory (21) on Λ = (Z/LZ)d (d ≥ 3, L ≥ 3, Nc ≥ 2) equipped with the
Hilbert–Schmidt metric (3), consider the smooth gauge-invariant observable
fP (U ) :=

1

X

Ld−1

x⊥ ∈(Z/LZ)

1
Re tr Wx⊥ (U ).
Nc
d−1

Then for every β ≥ 0:
(i) Eµβ,L [fP ] = 0 identically, via the exact ZNc center-symmetry slice bijection U(0,x⊥ ;1) 7→
e2πi/Nc U(0,x⊥ ;1) .
(ii) Everywhere on SU (Nc )|E(Λ)| , the squared gradient norm satisfies
L2−d
.
Nc

|∇fP (U )|2HS ≤

(26)

(iii) Consequently, for every β ≥ 0 and L ≥ 3 with Varµβ,L (fP ) > 0,
SU (Nc )

αLSI (µβ,L

SU (Nc )

) ≤ λ1 (µβ,L

)≤

L2−d
.
Nc Varµβ,L (fP )

(27)

In particular, along any weak-coupling sequence (βn , Ln ) with Ln → ∞ inside any deconfined
2−d
regime where lim inf n→∞ Varµβn ,Ln (fP ) ≥ c0 > 0, we have αLSI (µβn ,Ln ) ≤ LNnc c0 → 0, refuting v1’s
claim of a (β, L)-uniform positive LSI constant on periodic tori.
Proof. (i) Multiplying every temporal link on the slice x1 = 0 by the central element ωINc
(ω = e2πi/Nc ∈ Z(SU (Nc ))) preserves Haar measure and every plaquette holonomy Up (each
temporal plaquette crosses the slice x1 = 0 either 0 times or twice in opposite orientations),
P
P c −1 m
while multiplying P (U ) := L−(d−1) x⊥ Nc−1 tr Wx⊥ (U ) by ω. Since N
= 0 (Suite 7;
m=0 ω
z2_center_symmetry_zero_mean for Nc = 2), E[P ] = 0 and hence E[fP ] = Re E[P ] = 0.
(ii) Only the Ld temporal links enter fP . For each temporal link e = (x⊥ +je1 , 1), only the single
loop Wx⊥ depends on Ue , with coefficient L−(d−1) Nc−1 . For any unit X ∈ su(Nc ) (∥X∥HS = 1),
writing Wx⊥ = AUe B, Cauchy–Schwarz gives
q
p
d
Re tr(AUe etX B) = | Re tr(X · BAUe )| ≤ ∥X∥HS ∥BAUe ∥HS = 1 · tr(INc ) = Nc ,
dt t=0

so |∇e Re tr Wx⊥ |2HS ≤ Nc . Summing over all Ld temporal links gives
|∇fP (U )|2HS ≤ Ld ·

1


2

Ld−1 Nc

· Nc =

L2−d
Nc

(polyakov_gradient_scaling_identity). Part (iii) follows immediately from αLSI ≤ λ1 ≤
E[|∇fP |2 ]/ Var(fP ) (su_nc_polyakov_spectral_ceiling). Note that we deliberately keep (27)
in its exact variance-explicit form rather than asserting an unproved singular-variety toron integral
limit for non-Abelian SU (Nc ) in d = 3.

5.2

Exponential LSI Collapse in Supercritical Curie–Weiss and Double-Well
Models

Theorem 5.3 (Exact Middle-Binomial Exponential Collapse for the N -Spin Curie–Weiss Model).
On {−1, +1}N with odd N = 2m + 1 (m ≥ 0), consider the mean-field ferromagnetic Gibbs measure
1



β
µβ,N (σ) =
exp 
Zβ,N
2N
15

N
X
i=1

!2 

σi

,

β > 0,


and any reversible single-spin flip dynamics with rates 0 ≤ ci (σ) ≤ 1 (including Metropolis and
Glauber heat-bath dynamics). Then


αLSI (µβ,N ) ≤ λ1 (µβ,N ) ≤ (N + 1) 2N −1 exp −

β
2


N−

1
N


.

(28)

In particular, for every β > 2 ln 2 (witnessed purely rationally at β = 3/2 via e3/4 > 1 + 34 + 12 ( 34 )2 =
65
−β/2 < 64 < 1), both α
LSI (µβ,N ) and λ1 (µβ,N ) collapse exponentially in N .
32 > 2, giving 2e
65
Proof. Because N = 2m + 1 is odd, S(σ) := N
i=1 σi ̸= 0 everywhere, so the odd test function f (σ) := sgn(S(σ)) ∈ {−1, +1} satisfies Eµβ,N [f ] = 0 by spin-flip symmetry σ 7→ −σ
and Varµβ,N (f ) = E[f 2 ] = 1 identically. A single-spin flip changes f (by ±2, contributing
(f (σ (i)) − f (σ))2 = 4) if and only if |S(σ)| = 1 and the flipped spin moves S across 0. There are
2m+1
configurations with S(σ) = +1 (each having m + 1 spins equal to +1 that cross the equator)
m

and symmetrically 2m+1
configurations with S(σ) = −1. Since ci (σ) ≤ 1,
m
P

4(m + 1) 2m+1
eβ/(2N )
1
2m + 1 eβ/(2N )
m
E(f, f ) ≤ · 2
· (m + 1) · 4 =
.
2
Zβ,N
Zβ,N
m
!


2m+1 2m+1
By symmetry 2m+1
= 2m+1
= 22m+1 , we have the exact Stirling-free bound
k=0
k
m
m+1 and

2m+1
≤ 22m (curie_weiss_middle_binomial_bound). Meanwhile, retaining only the two fully
m
polarized ground states σ = ±1 gives Zβ,N ≥ 2eβN/2 . Substituting both estimates and 2(m + 1) =
N + 1 yields (28) (curie_weiss_spectral_gap_ceiling, curie_weiss_supercritical_beta_witness,
Suite 8; exact equality holds at N = 1).


P

Theorem 5.4 (Double-Well Obstruction: Unbounded Local Small-Field Convexity vs. Exponential
LSI Collapse). For λ > 0, consider the 1D symmetric double-well Gibbs measure on R,
dµλ (x) =


1
exp − Vλ (x) dx,
Zλ

Vλ (x) := λ(x2 − 1)2 .

(i) Unbounded local small-field convexity: Inside both small-field windows |x − 1| ≤ 14 and
|x + 1| ≤ 14 , the potential is strictly convex with curvature diverging linearly in λ:
Vλ′′ (x) = 4λ(3x2 − 1) ≥

11
λ>0
4

h 5
3i h3 5i
∀x ∈ − , − ∪ , .
4 4
4 4

(29)

(ii) Global exponential LSI collapse: Nevertheless, the global LSI and spectral-gap constants
collapse exponentially as λ → ∞:
2015
αLSI (µλ ) ≤ λ1 (µλ ) ≤ 8 exp −
λ
4096


∀λ > 0,

(30)

1
where 2015
4096 > 4 (≈ 0.49194).
11
Proof. (i) For |x±1| ≤ 1/4, we have |x| ≥ 3/4, hence x2 ≥ 9/16 and 4λ(3x2 −1) ≥ 4λ( 27
16 −1) = 4 λ
(double_well_local_convexity_positive).
(ii) Define the continuous odd piecewise-linear test function f (x) := max(−1, min(1, 2x))
(which lies in H 1 (µλ ) and is approximated in H 1 (µλ ) by smooth odd functions). By evenness of Vλ , Eµλ [f ] = 0. On (−1/2, 1/2), |f ′ (x)| = 2 and x2 ≤ 1/4 =⇒ (x2 − 1)2 ≥ 9/16
(double_well_barrier_lower), while f ′ (x) = 0 for |x| > 1/2; hence

Z

Zλ
R

|f ′ (x)|2 dµλ =

Z 1/2
−1/2

16

9

4e−Vλ (x) dx ≤ 4e− 16 λ .


81
Conversely, on W := [− 89 , − 87 ] ∪ [ 78 , 98 ] (Lebesgue measure 12 ), |f (x)| = 1 and x2 ∈ [ 49
64 , 64 ], so
289
2
2
|x2 − 1| ≤ 17
64 and (x − 1) ≤ 4096 . Hence

Zλ Varµλ (f ) =

Z

f (x)2 e−Vλ (x) dx ≥

1 289
e−Vλ (x) dx ≥ e− 4096 λ .
2
W

Z

R

9
289
1
Dividing the two bounds and using 16
− 4096
= 2304−289
= 2015
4096
4096 > 4 yields (30) (double_well_barr
ier_gap_exact, double_well_exponential_lsi_collapse, Suite 8).

(a) Curie--Weiss Exponential Collapse (Thm. 5.3)

(b) Double-Well Local Convexity vs. Collapse (Thm. 5.4)
00

Normalized potential Vλ(x)/λ

Spectral-gap / LSI upper bound

101
100
10−1
10−2
β = 3/2 exact Rayleigh (f, f)
β = 3/2 Thm. 5.3 ceiling
β = 2 exact Rayleigh (f, f)
β = 2 Thm. 5.3 ceiling

10−3
10−4

Vλ(x)/λ = (x2 − 1)2
Convex windows (Vλ ≥ 114 λ)
Barrier (Vλ ≥ 169 λ)

1.75

1

5

9

1.50

Odd system size N = 2m + 1

17

21

Gap

1.00

10λ 0

2015
4096

10−2

0.75

10−4

αLSI ceil.

V

inf λ

00

5

10

0.50

λ

15

20

0.25
0.00

13

102

1.25

−1.5

−1.0

−0.5

0.0

Coordinate x

0.5

1.0

1.5

Figure 3: (a) Discrete N -spin Curie–Weiss exact Rayleigh quotient E(f, f ) vs. the Stirling-free
analytic ceiling (28) at β = 3/2 and β = 2. (b) Continuous 1D double-well Vλ (x) = λ(x2 − 1)2 ,
contrasting unbounded local small-field convexity (Vλ′′ ≥ 11
4 λ, green windows) against global
2015
− 4096
λ
exponential LSI collapse αLSI ≤ 8e
(inset).

6

Formal Verification (Lean 4.36.0) and Zero-Float Exact Python
Suite

All algebraic, combinatorial, spectral, matrix, and obstruction cores of Sections 2–5 have been
formally machine-checked in standalone zero-Mathlib Lean 4.36.0 (leanprover/lean4:v4.36.0)
compiled with -DwarningAsError=true, zero sorry, zero warnings, zero native_decide, and
verified by lean/AuditAxioms.lean to depend strictly on standard Lean axioms within [propext,
Classical.choice, Quot.sound] (2 of the 50 theorems use zero axioms). Table 2 provides the
complete cross-reference between manuscript results and Lean 4.36.0 declarations.
Zero-float exact symbolic verification and reproducibility. The public MIT repository
https://github.com/lluiseriksson/residual-derivative-windowed-lsi-v2 (release
v1.0.1) pairs the Lean 4.36.0 formalization with an AST-audited zero-float Python/SymPy suite
(src/ast_zero_float_audit.py enforcing zero float literals, casts, or floating-point libraries
across src/ and tests/; src/exact_verify.py running 8 exact Fraction/SymPy suites; and
tests/test_exact_suite.py passing 9/9 tests under pytest -W error). Every verification
artifact is reproduced from a clean clone via:
lake build && lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python3 src/ast_zero_float_audit.py && python3 src/exact_verify.py
pytest -W error -v
Analytic steps relying on classical Riemannian functional analysis (Bakry–Émery’s theorem, Otto–
Villani’s T2 theorem, Cauchy’s integral formula, and Holley–Stroock’s variational identity) are
proved in full in the manuscript text and interfaced cleanly with the Lean-checked algebraic, matrix,
combinatorial, and rational inequalities.
17


Table 2: Complete Cross-Reference of All 50 Audited Lean 4.36.0 Declarations (ResidualLSI
Namespace).
Lean Module

Paper Ref.

Audited Declarations (50 Total; 0 sorry, 0 Forbidden Axioms)

OrderedFieldCore (11
theorems)

Sec. 2–3

two_mul_le_add_sq, neg_two_mul_le_add_sq, young_ineq,
weighted_cauchy_schwarz_fin, geom_sum_identity,
geom_sum_upper_bound, weighted_geom_sum_identity,
weighted_geom_sum_upper_bound, bernoulli_ineq_field,
schur_test_l2_bound, gershgorin_quad_form_lower.

PolymerBounds (12
theorems)

Thms. 2.3–2.4,
Prop. 2.5

polymer_R_sum_bound, polymer_B_sum_bound,
polymer_convergence_ratio_lt_one,
localized_residual_deriv_bound,
rescaled_cauchy_radius_factor,
d4_wilson_flow_corrected_slope,
d4_v1_window_inflation_factor, d3_linear_window_bound,
d2_sqrt_window_bound,
step2_bare_beta_divergence_witness,
dfs_tree_walk_step_count,
polyomino_2d_exact_counts_le_dfs.

VolterraLSI (12
theorems)

Thms. 3.1–3.4,
Cor. 3.6

bakry_emery_gershgorin_matrix_lsi,
holley_stroock_monotone, two_block_young_tensorization,
bivariate_gaussian_covariance_sharp,
volterra_young_contraction_core,
volterra_contraction_l2_bound,
volterra_weighted_lsi_uniform,
volterra_nearest_scale_subcritical,
volterra_critical_linear_growth,
volterra_supercritical_exp_growth,
volterra_all_to_all_growth,
neumann_series_covariance_decay.

GaugeAndObstructions
(15 theorems)

Thms. 4.1,
5.1–5.4

su_nc_ricci_metric_scaling,
wilson_bakry_emery_threshold,
wilson_plaquette_degree_identity,
wilson_explicit_su2_su3_thresholds,
polyakov_gradient_scaling_identity,
u1_polyakov_nogo_ceiling, z2_center_symmetry_zero_mean,
su_nc_polyakov_spectral_ceiling,
curie_weiss_middle_binomial_bound,
curie_weiss_spectral_gap_ceiling,
curie_weiss_supercritical_beta_witness,
double_well_local_convexity_positive,
double_well_barrier_lower,
double_well_barrier_gap_exact,
double_well_exponential_lsi_collapse.

18


7

Reconciliation of v1 Audit Objections and Limitations

Table 3 summarizes how every material objection and technical flaw identified in the v1 reviews
has been resolved or retracted in Version 2.
Table 3: Point-by-Point Reconciliation of v1 Reviewer Objections and Audit Flags.
v1 Material Objection /
Flaw

Exact v2 Resolution

Global supA extrapolation
of small-field (B2)–(B4)

Retracted. Theorem 2.4 restricts the supremum strictly to the small-field tube Ωk (δk );
Theorem 5.4 proves explicitly why local small-field control cannot prevent global
exponential LSI collapse.

Missing collar containment,
missing κ > ln Cd ,
left/right derivative slip,
unrescaled α̂1

All four fixed in Lemma 2.1, Definition 2.2 (L1)–(L4), and Theorems 2.3–2.4 (explicit
collar E(X) ⊂ N (X), explicit κ > 2 ln(∆ + 1), explicit scaling exponent ν ∈ {0, 1}).

Wrong d ≥ 3 RG flow,
missing 2Nc factor in
d = 4, O(1/β) error slip,
Step-2 divergence at
k ∼ k∗ (β)

All four explicitly audited and corrected in Proposition 2.5 and Lean
PolymerBounds.lean (exact 2Nc = 6× SU (3) inflation proved, linear d = 3 and
square-root d = 2 windows established, Step-2 divergence witnessed).

Polyakov-loop
counterexample to
(β, Lvol )-uniform α∗ on
periodic tori

Elevated into rigorous obstruction Theorems 5.1 (unconditional finite-β U (1) No-Go)
and 5.2 (exact ZNc SU (Nc ) spectral-gap ceiling); v1 weak-coupling uniform LSI
retracted.

Reliance on unproved
(H-P0), (H-YGZ),
(H-DOB-blk), undefined
Ek , and external
unrefereed records

Eliminated.
All v2 theorems are 100% self-contained on explicit product manifolds
Q
M=
Mi and finite lattices, replacing unproved weak-coupling assemblies with
rigorous Bakry–Émery, Otto–Reznikoff, and Volterra theorems (Sections 3–4).

Limitations and open directions. First, our unconditional SU (Nc ) Wilson LSI (Theorem 4.1)
Nc2
covers the strong-coupling regime β < 16(d−1)
; extending uniform functional inequalities beyond
the Dobrushin/Bakry–Émery strong-coupling threshold toward the continuum limit β → ∞ in
d = 4 (on open/gauge-fixed domains avoiding periodic Polyakov zero modes) remains a major
open problem closely tied to the Clay Yang–Mills mass-gap problem [14]. Second, in Theorem 5.2,
proving a completely elementary lower bound on lim inf β→∞ Varµβ,L (fP ) for non-Abelian SU (Nc )
without invoking one-loop perturbative determinants around the singular commuting toron variety
remains an interesting technical question, which is why Theorem 5.2 leaves the variance factor
explicit in (27) while Theorem 5.1 achieves an unconditional finite-β proof for U (1). Third, in
Theorem 3.4, verifying θ < 1 for concrete non-quadratic multiscale effective Hamiltonians H (k)
beyond weak-coupling perturbation regimes (e.g., via Polchinski-equation renormalization [6]) is a
natural direction for future work.

References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de probabilités
de Strasbourg, 19:177–206, 1985.
[2] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion
Operators, volume 348 of Grundlehren der mathematischen Wissenschaften. Springer, 2014.
[3] Tadeusz Balaban. Convergent renormalization expansions for lattice gauge theories. Communications in Mathematical Physics, 119(2):243–285, 1988.
19


[4] Tadeusz Balaban. Large field renormalization. I. The basic step of the R operation. Communications in Mathematical Physics, 122(2):175–202, 1989.
[5] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[6] Roland Bauerschmidt and Thierry Bodineau. A very simple proof of the LSI for high
temperature spin systems. Journal of Functional Analysis, 276(8):2582–2588, 2019.
[7] Lluis Eriksson. DLR-uniform log-Sobolev inequality and mass gap for lattice Yang–Mills at
weak coupling: a conditional and windowed reduction (archived v1 record). AIRR.SCIENCE,
https://airr.science/papers/ARR-2026-0S1R9TEN1580VT82/, 2026.
[8] Lluis Eriksson. From uniform log-Sobolev inequality to mass gap for lattice Yang–Mills at
weak coupling: a conditional and windowed assembly (archived v1 record). AIRR.SCIENCE,
https://airr.science/papers/ARR-2026-2MF2AYPVBX9V5T7Y/, 2026.
[9] Lluis Eriksson. Interface lemmas for the multiscale proof of the lattice Yang–Mills mass gap
(archived v1 record). AIRR.SCIENCE, https://airr.science/papers/ARR-2026-2695DMH
YEK9NEBXD/, 2026.
[10] Lluis Eriksson. Uniform coercivity, pointwise large-field suppression, and conditional closure of the lattice Yang–Mills mass gap at weak coupling in d = 4 (archived v1 record).
AIRR.SCIENCE, https://airr.science/papers/ARR-2026-09869HXY878C7V5J/, 2026.
[11] Leonard Gross. Logarithmic Sobolev inequalities.
97(4):1061–1083, 1975.

American Journal of Mathematics,

[12] Bernard Helffer and Johannes Sjöstrand. On the correlation for Kac-like models in the convex
case. Journal of Statistical Physics, 74(1–2):349–409, 1994.
[13] Richard Holley and Daniel W. Stroock. Logarithmic Sobolev inequalities and stochastic Ising
models. Journal of Statistical Physics, 46(5–6):1159–1194, 1987.
[14] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In The Millennium Prize
Problems, pages 129–152. Clay Mathematics Institute / AMS, 2006.
[15] David A. Klarner. Cell growth problems. Canadian Journal of Mathematics, 19:851–863,
1967.
[16] Felix Otto and Maria G. Reznikoff. A new criterion for the logarithmic Sobolev inequality
and two applications. Journal of Functional Analysis, 245(1):121–157, 2007.
[17] Felix Otto and Cédric Villani. Generalization of an inequality by Talagrand and links with
the logarithmic Sobolev inequality. Journal of Functional Analysis, 173(2):361–400, 2000.
[18] David Ruelle. Statistical Mechanics: Rigorous Results. W. A. Benjamin, 1969.
[19] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

20

# Covariant Heat-Kernel Diamagnetic and k=4 Plaquette-Action Trace Identities, Free 4D Symanzik Bounds, Peierls-Bianchi 5/6-Plaquette Multiplicity, All-Order Penrose-Ueltschi-Kotecky-Preiss Mayer-Ursell Convergence, and Conditional Multi-Scale UV Closure for Lattice SU(N) Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-52B8BX2RDT90RRKG/](https://airr.science/papers/ARR-2026-52B8BX2RDT90RRKG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-52B8BX2RDT90RRKG/ARR-2026-52B8BX2RDT90RRKG-v1.pdf](https://airr.science/papers/ARR-2026-52B8BX2RDT90RRKG/ARR-2026-52B8BX2RDT90RRKG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-52B8BX2RDT90RRKG` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, High energy physics - lattice, Statistical mechanics
- **Keywords:** Yang-Mills theory, lattice gauge theory, constructive renormalization group, covariant heat kernel, diamagnetic inequality, Symanzik heat kernel, non-abelian Bianchi identity, lattice animals, Kotecky-Preiss cluster expansion, Penrose tree-graph identity, Mayer-Ursell series convergence, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202652b8bx2rdt90rrkg.v1](https://n2t.net/ark:/77985/a1arr202652b8bx2rdt90rrkg.v1)

## How to Cite

> Lluis Eriksson (2026). Covariant Heat-Kernel Diamagnetic and k=4 Plaquette-Action Trace Identities, Free 4D Symanzik Bounds, Peierls-Bianchi 5/6-Plaquette Multiplicity, All-Order Penrose-Ueltschi-Kotecky-Preiss Mayer-Ursell Convergence, and Conditional Multi-Scale UV Closure for Lattice SU(N) Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-52B8BX2RDT90RRKG (v1). https://airr.science/papers/ARR-2026-52B8BX2RDT90RRKG/

```bibtex
@article{arr_2026_52b8bx2rdt90rrkg,
  author  = {Lluis Eriksson},
  title   = {{Covariant Heat-Kernel Diamagnetic and k=4 Plaquette-Action Trace Identities, Free 4D Symanzik Bounds, Peierls-Bianchi 5/6-Plaquette Multiplicity, All-Order Penrose-Ueltschi-Kotecky-Preiss Mayer-Ursell Convergence, and Conditional Multi-Scale UV Closure for Lattice SU(N) Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-52B8BX2RDT90RRKG (v1)},
  url     = {https://airr.science/papers/ARR-2026-52B8BX2RDT90RRKG/},
}
```

## Abstract

We establish and machine-verify in Lean 4.36.0 (51 audited headline theorems across 8,795 lines in eight modules, ten Lean files total, zero sorry, zero native_decide, building cleanly under lake build Wall1C --wfail from the standard axioms propext, Classical.choice, and Quot.sound), paired with an AST-enforced exact-rational zero-float verifier (AST=(0,0,0)) and a 21-test high-precision and negative-control suite (pytest -W error), six quantitative ultraviolet, spectral-geometric, combinatorial, and cluster-expansion pillars of Balaban's constructive renormalization group program for four-dimensional lattice SU(N) Yang-Mills theory (advancing Wall 1C directly beyond Wall 1A+1B, ARR-2026-4QEE10FPWA86Q904). First, for arbitrary unitary link fields U on T^4_M, we prove Hilbert-Schmidt-controlled spectral trace-log determinant remainders, exact gauge conjugacy and unitary determinant invariance of Delta_U, perturbation stability ||Delta_U - Delta_I||_op <= 16*delta from ||U - I||_op <= delta alone, the 1D Brillouin-zone total-derivative identity, and two-sided 1D and 4D free-Laplacian Symanzik heat-kernel bounds for all t >= 1: (4*pi*t)^(-2)*(1 + 1/(4*t) - 1/(24*t^2)) <= K_lat^(4)(t) <= (4*pi*t)^(-2)*(1 + 1/(4*t) + 32/t^2). Second, for arbitrary unitary gauge fields U on T^4_M, we prove exact discrete integration-by-parts positivity, the non-abelian Kato/diamagnetic quadratic-form inequality, all-order Feynman-Kac contraction and continuous-time trace dominance Tr_adj(exp(-t*Delta_U)) <= N^2*Tr_scal(exp(-t*Delta_I)), exact k in {0,1,2,3} trace invariance, and the exact local (1/2048) and global (1/512) k=4 covariant-walk plaquette-action trace identity for all M >= 5, N >= 1: N^2*Tr_scal(P_I^4) - Tr_adj(P_U^4) = (1/512)*sum_p (N^2 - |Tr(U_p)|^2) >= 0. Third, for every M >= 3, N >= 1, and any unitarily invariant submultiplicative matrix norm, we combine the exact 3-cube non-abelian Bianchi product F_0...F_5 = I_N with coordinate-box intersection geometry to prove that a deep defect ||U_p - I|| > (1+eps)^5 - 1 forces at least 5 distinct excited plaquettes (Wilson action >= 29*eps^2/(2*g^2)) and in a flat background excites at least 6 distinct plaquettes (sharp via a single flipped SU(N) link, N >= 2). Fourth, via an explicit BFS queue-coding injection, we prove the volume-independent lattice-animal bound |A_n(v_0)| <= choose(Delta*n, n-1) <= e^n * Delta^(n-1) for Delta in {8, 20, 80} on T^4_M. Fifth, we prove the complex Kotecky-Preiss / Dobrushin zero-free polydisc and pinned-polymer ratio theorem, Ueltschi height-h tree majorant, mass-tilted decay, the exact 1967 Penrose BFS tree-graph partition identity and inequality, end-to-end lattice-animal polymer KP bridges for both overlap and 1-step boundary-touching incompatibility, and genuine all-order infinite-series absolute convergence of the pinned Mayer-Ursell cluster expansion sum_{m=0}^infty (1/m!) sum_{f(0)=X_0} |phi^T(f)| prod_{i=1}^m |zeta(f(i))| <= exp(a(X_0)). Sixth, at Balaban exponent delta = 1/4 (eps_k = g_k^(3/4)), we prove simultaneous persistence of eps_k <= 1/40, Z_{S_k}(zeta_k) != 0, volume-uniform |e_k| <= c, stretched-exponential summability, and bare-site multi-scale closure sum_{k=0}^K 16^(-k)|e_k| <= (16/15)*c for u_K >= max(18714, (2*B)^4). Scope boundary: non-perturbative Haar/Faddeev-Popov functional-integral derivation of polymer activities and coupling recursion (Wall 1C-FI), continuum OS-to-Wightman reconstruction (Wall 2), and an infrared mass gap (Wall 3) remain open.

## Full Text

AIRR.SCIENCE · ARR-2026-52B8BX2RDT90RRKG v1 [Mathematical Physics] 15 Dec 2026

Covariant Heat-Kernel Diamagnetic and k = 4
Plaquette-Action Trace Identities, Free 4D Symanzik
Bounds, Peierls-Bianchi 5/6-Plaquette Multiplicity,
All-Order Penrose-Ueltschi-Kotecký-Preiss
Mayer-Ursell Convergence, and Conditional
Multi-Scale UV Closure for Lattice SU(N ) Yang-Mills
Theory
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
https://github.com/lluiseriksson/ym-wall1c-oneloop-bianchi-kp-penrose-uv-lean4

December 15, 2026
Abstract
We establish and machine-verify in Lean 4.36.0 (51 audited headline theorems across 8,795
lines in eight modules, ten Lean files total, zero sorry, zero native_decide, building cleanly under lake build Wall1C –wfail from the standard axioms propext, Classical.choice, and
Quot.sound), paired with an AST-enforced exact-rational zero-float verifier (AST = (0, 0, 0))
and a 21-test high-precision and negative-control suite (pytest -W error), six quantitative
ultraviolet, spectral-geometric, combinatorial, and cluster-expansion pillars of Balaban’s constructive renormalization group program for four-dimensional lattice SU(N ) Yang-Mills theory
(advancing Wall 1C directly beyond Wall 1A+1B, ARR-2026-4QEE10FPWA86Q904). First,
4
for arbitrary unitary link fields U : TM
× {0, 1, 2, 3} → U(N ), we prove Hilbert-SchmidtP
controlled spectral trace-log determinant remainders (θm−1 /((m + 1)(1 − θ)) i λ2i for θ < 1),
exact gauge conjugacy and unitary determinant invariance of ∆U , perturbation stability
∥∆U − ∆I ∥op ≤ 16δ from ∥U − I∥op ≤ δ alone, the 1D Brillouin-zone total-derivative identity
Rπ
(2 cos k/(k̂ 2 + c) − 4 sin2 k/(k̂ 2 + c)2 ) dk = 0, and two-sided 1D and 4D free-Laplacian
−π
Symanzik heat-kernel bounds for all t ≥ 1,


1
1
1
32
(4)
−2
(4πt)−2 1 +
−
≤
K
(t)
≤
(4πt)
1
+
+
.
lat
4t 24t2
4t
t2
4
Second, for arbitrary unitary gauge fields U on TM
, we prove exact discrete integration-byparts positivity Re⟨φ, ∆U φ⟩ ≥ 0, the non-abelian Kato/diamagnetic inequality Re⟨φ, ∆U φ⟩ ≥
⟨|φ|F , ∆scal
|φ|F ⟩, all-order Feynman-Kac contraction and continuous-time trace dominance
I
scal
Tradj (e−t∆U ) ≤ N 2 Trscal (e−t∆I ) (t ≥ 0), exact k ∈ {0, 1, 2, 3} trace invariance (Tradj (PU2 ) =
2
2
N Trscal (PI ) for all M ≥ 5, N ≥ 1), and the exact local and global k = 4 covariant-walk
plaquette-action trace identity (discrete a2 (U )):
1 X 2
2
N 2 PI4 (x, x) − Tradj (PU4 (x, x)) =
N − |Tr(Up )| ,
2048 p∋x
X
1
2
N 2 Trscal (PI4 ) − Tradj (PU4 ) =
N 2 − |Tr(Up )| ≥ 0.
512
4
p∈P(TM )

Third, for every M ≥ 3, N ≥ 1, and any unitarily invariant submultiplicative matrix norm,
we combine the exact 3-cube non-abelian Bianchi product F0 · · · F5 = IN with four-cube

1


coordinate-box intersection geometry to prove that a single deep defect ∥Up − I∥ > (1 + ε)5 − 1
forces at least five distinct plaquettes with ∥Up′ − I∥ > ε, yielding a Wilson action lower
bound of ((1 + ε)5 − 1)2 /(2g 2 ) + 2ε2 /g 2 ≥ 29ε2 /(2g 2 ); in a flat background (ε = 0) every
non-flat unitary configuration excites at least six distinct plaquettes, which is sharp via
a single flipped SU(N ) link (N ≥ 2) exciting literally 6 of 6M 4 plaquettes. Fourth, via
an explicit breadth-first queue-coding
injection, we prove the volume-independent lattice
∆n
animal bound |An (v0 )| ≤ n−1
≤ en ∆n−1 for any bounded-degree graph, instantiated
4
on TM
for nearest-neighbor (∆ = 8), Wall 1A 20-neighbor block (∆ = 20), and Moore
(∆ = 80) stencils. Fifth, we prove the complete complex Kotecký-Preiss / Dobrushin zerofree polydisc and pinned-polymer ratio theorem, Ueltschi height-h tree-majorant convergence,
decay, the exact 1967 Penrose BFS tree-graph partition idenPmass-tilted exponential
|G|
n
tity
(−1)
=
(−1)
|{T : T canonical BFS tree, A(H, T ) = ∅}| and inequality
G⊆H conn.
P
|G|
≤ τ (H), AND two end-to-end structural bridges: (i) explicit construction of the
G (−1)
finite lattice-animal polymer space Slat proving that the scalar threshold implies the full KoteckýPreiss condition, ZSlat (ζ) ̸= 0, and volume-uniform free-energy density |log |ZSlat (ζ)|| ≤ c |V |
for both overlap (X ∩ Y ̸= ∅) and 1-step boundary-touching (neighborhood factor (∆ + 1) |X|)
incompatibility; and (ii) genuine
absolute
convergence of the pinned
Pall-order
Pinfinite-series
Qm
∞
1
T
Mayer-Ursell cluster expansion, m=0 m!
ϕ
(f
)
|ζ(f
(i))| ≤ ea(X0 ) , proved by
f (0)=X0
i=1
wiring the Penrose tree-graph inequality directly into the Ueltschi height-h tree majorant via
the exact exponential formula for rooted labeled trees. Sixth, within the Balaban small-field
3/4
exponent window δ = 1/4 ∈ (0, 1/3) (εk = gk ), we prove simultaneous persistence of the
Wall 1A threshold εk ≤ 1/40, ZSk (ζk ) ̸= 0, volume-uniform single-scale free-energy density
−1
|ek | ≤ c, stretched-exponential polymer summability ≤ 10,321,920 Cent (u−2
), and
K + (cb uK )
PK
−k
bare-site multi-scale closure k=0 16 |ek | ≤ (16/15)c across any tower of finite symmetric
−2
bounded-degree lattices whenever uK = gK
≥ max(18714, (2B)4 ) (18714 = ⌈408/3 ⌉). We
state an explicit scope boundary: non-perturbative Haar/Faddeev-Popov functional-integral
derivation of the single-scale polymer-activity hypothesis and inductive coupling recursion
(Wall 1C-FI), continuum Osterwalder-Schrader to Wightman reconstruction (Wall 2), and a
cutoff-independent infrared mass gap (Wall 3) remain open.

1

Introduction, Relation to Wall 1A+1B, and Scope Honesty
Gate

Establishing ultraviolet (UV) stability for four-dimensional non-abelian lattice gauge theory
via the constructive renormalization group (RG) [1, 4, 5, 6, 7, 8, 2] requires coordinating nonconstant covariant operator and heat-kernel estimates, geometric large-field action penalties,
combinatorial polymer cluster expansions, and multi-scale coupling trajectories without losing
uniformity in the lattice volume L or gauge rank N . In a companion work (Wall 1A+1B,
ARR-2026-4QEE10FPWA86Q904 [17]), we machine-verified four foundational blocks: elementary
3-cell Bianchi norm-defect bounds, volume- and rank-uniform Combes-Thomas exponential decay
4 at small-field threshold ε = 1/40,
for the 24 -blocked gauge-covariant Hodge propagator on T2L
finite-shell continuum asymptotic freedom with b0 (N ) = 11N/(48π 2 ), and Haar log-Jacobian /
exponential-product remainders. That paper explicitly identified the next frontier (Wall 1C): (i)
lattice-to-continuum one-loop and non-constant covariant heat-kernel matching, (ii) non-abelian
large-field Peierls multiplicity and end-to-end lattice-polymer cluster-expansion convergence, and
(iii) conditional multi-scale UV stability closure compatible with εk ≤ 1/40.
The present paper addresses those six deterministic, spectral-geometric, combinatorial, clusterexpansion, and multi-scale pillars in a unified, machine-verified framework spanning 51 audited
Lean 4.36.0 theorems (8,795 lines across eight modules), an AST-enforced exact-rational zero-float
script, and a 21-test high-precision and negative-control suite. Because claims near the Yang-Mills
Millennium Problem demand strict epistemic precision, Table 1 separates what is unconditionally
proved here from what remains conditionally assumed or open.

2


2

One-Loop Operator Control, Lattice Ward Identity, and Free
4D Symanzik Matching

Evaluating one-loop effective actions 12 log det(∆U + m2 ) requires controlling (i) determinant
logarithm expansions uniformly in dimension, (ii) exact lattice gauge invariance and perturbation
stability of the non-constant covariant Laplacian ∆U , (iii) exact lattice Ward cancellation of
1D Brillouin-zone total derivatives, and (iv) explicit lattice-to-continuum free heat-kernel discrepancy bounds across proper time t. All twelve theorems of this section are formalized in
Wall1C/OneLoopMatching.lean, while genuine non-constant, non-abelian covariant heat-kernel
diamagnetic and Schwinger-DeWitt a2 (U ) theorems are established in Section 3.

2.1

Hilbert-Schmidt Spectral Trace-Log Remainders

Theorem 2.1 (Scalar and Hilbert-Schmidt Trace-Log Remainders). Let m ≥ 2 and θ ∈ [0, 1).
(a) (scalar_log_taylor_rem) For every x ∈ R with |x| ≤ θ,
log(1 + x) −

m−1
X

|x|m+1
(−1)k k+1
≤
x
.
k+1
(m + 1)(1 − θ)
k=0

(b) (trace_log_det_rem_general) For any finite index set ι and real eigenvalues λ : ι → R
with |λi | ≤ θ for all i ∈ ι,
X

log(1 + λi ) −

i∈ι

m−1
X

X
θm−1
(−1)k X k+1
≤
λi
λ2i .
k
+
1
(m
+
1)(1
−
θ)
i∈ι
i∈ι
k=0

(c) (trace_log_det_quadratic_rem) In particular, at m = 2,
X
i∈ι

log(1 + λi ) −

X

λi +

i∈ι

X
1X 2
θ
λi ≤
λ2 .
2 i∈ι
3(1 − θ) i∈ι i
k

(−1)
k+1 vanishes at u = 0
Proof idea. For part (a), the remainder R(u) = log(1 + u) − m−1
k=0 k+1 u
and has derivative R′ (u) = (−1)m um /(1 + u) on [−θ, θ], bounded in magnitude by |u|m /(1 − θ).
Comparing R(u) against ± |u|m+1 /((m + 1)(1 − θ)) via monotonicity on [0, θ] and [−θ, 0] yields (a).
Part (b) sums (a) over i ∈ ι and factors |λi |m+1 ≤ θm−1 λ2i , giving a dimension-independent bound
P
proportional to the squared Hilbert-Schmidt norm i λ2i . Part (c) specializes (b) to m = 2.

P

2.2

Gauge Invariance, Perturbation Stability, and 1D Lattice Ward Identity

4 = (Z/M Z)4 , let U : T 4 × {0, 1, 2, 3} → U(N ) be a
On the four-dimensional periodic torus TM
M
4 → M (C) be an adjoint matrix-valued scalar field. The covariant
unitary link field and let φ : TM
N
discrete Laplacian is

(∆U φ)(x) = 8 φ(x) −

3 
X


U (x, µ) φ(x + eµ ) U (x, µ)∗ + U (x − eµ , µ)∗ φ(x − eµ ) U (x − eµ , µ) .

µ=0
4 → U(N ), the link field transforms as U g (x, µ) =
Under a unitary gauge transformation g : TM
g(x)U (x, µ)g(x + eµ )∗ , while the adjoint field transforms as φg (x) = g(x)φ(x)g(x)∗ .

Theorem 2.2 (Gauge Conjugacy, Determinant Invariance, and Perturbation Bound). Let M ≥ 1
and N ≥ 1.
(a) (covLap0_gauge_conjugacy) For every unitary gauge transformation g and unitary link
field U , ∆U g (φg ) = (∆U φ)g .
(b) (covLap0_det_gauge_invariant) For every m2 ∈ C, the linear-operator determinant satisfies det(∆U g + m2 I) = det(∆U + m2 I).
3


(c) (covLap0_perturbation_norm_le) If ∥U (x, µ) − I∥op ≤ δ for all (x, µ) (δ ≥ 0), where
∥A∥op ≤ δ denotes the Frobenius-action operator bound ∥AB∥F ≤ δ ∥B∥F for all B ∈ MN (C),
then the ℓ2 -Frobenius norm of the perturbation obeys
∥(∆U − ∆I )φ∥2ℓ2 ,F ≤ (16δ)2 ∥φ∥2ℓ2 ,F .
Proof idea. Part (a) follows by direct cancellation of g(x ± eµ )∗ g(x ± eµ ) = IN at each of the
eight oriented hops. Part (b) constructs the explicit C-linear equivalence Φg (φ) = φg and applies
∗
similarity invariance det(Φg ◦L◦Φ−1
g ) = det(L). Part (c) derives the adjoint bound ∥V − I∥op ≤ δ
∗
∗
automatically from unitarity (V − I = −V (V − I) and unitary invariance of the Frobenius
norm), then writes V BV ∗ − B = (V − I)BV ∗ + B(V ∗ − I) with Frobenius norm ≤ 2δ ∥B∥F and
sums the eight hops via Cauchy-Schwarz to get (8 · 2δ)2 = (16δ)2 .
Theorem 2.3 (1D Brillouin-Zone Total-Derivative Identity). (lattice_ward_tadpole_bubble_
zero) Let k̂ 2 = 4 sin2 (k/2) = 2(1 − cos k). For every c > 0,
Z π

2 cos k

−π

k̂ 2 + c

−

4 sin2 k

!

(k̂ 2 + c)2

dk = 0.

Proof. The periodic function F (k) = 2 sin k/(k̂ 2 + c) is smooth on [−π, π] with derivative F ′ (k) =
d 2
k̂ = 2 sin k. By the Fundamental Theorem of Calculus,
2 cos k/(k̂ 2 +c)−4 sin2 k/(k̂ 2 +c)2 because dk
the integral equals F (π) − F (−π) = 0. (The full 4D non-constant, non-abelian cancellation of the
O(t) mass-counterterm coefficient Tradj (PU2 ) = N 2 Trscal (PI2 ) is proved directly in Theorem 3.3(a)
below.)

2.3

Explicit Two-Sided 1D and 4D Free-Laplacian Symanzik Heat-Kernel
Matching

Denote the 1D and 4D free lattice and continuum heat kernels at the origin by
(1)
Klat (t) =

1
2π

Z π

2

(1)

e−tq̂ dq,

Kcont (t) = √

−π

1
,
4πt

(4)

4

(1)

Klat (t) = Klat (t) ,

(4)

Kcont (t) =

1
.
(4πt)2

(1)

Although Klat (t) = e−2t I0 (2t), our Lean 4 proofs work directly from the Brillouin-zone integral
without invoking Bessel asymptotics.
Theorem 2.4 (Lattice Dispersion and 1D/4D Free Symanzik Matching).
(a) (lattice_dispersion_bounds_1d, lattice_dispersion_bounds_4d) For all q ∈ [−π, π],
4 2
q ≤ q̂ 2 ≤ q 2
π2

and

q2 −

q4
q4
q6
≤ q̂ 2 ≤ q 2 −
+
,
12
12 360

and the analogous summed inequalities hold on [−π, π]4 .
(b) (heat_kernel_1d_symanzik_upper) For every t > 0,
(1)
(1)
Klat (t) ≤ Kcont (t)

1
35π 9
1+
+
16t 786432 t2

!

,

35π 9
4
≈ 1.3266 < .
786432
3

where

(c) (heat_kernel_1d_symanzik_lower) For every t ≥ 1,


(1)
Kcont (t)

1
1
1+
−
16t 96t2


(1)

≤ Klat (t).

(d) (heat_kernel_4d_symanzik_matching) For every t ≥ 1,
(4)
Kcont (t)

1
1
1+
−
4t 24t2


(4)
(4)
≤ Klat (t) ≤ Kcont (t)

4


1
32
1+
+ 2 .
4t
t


2

2

−tq̂ 2

−tq 2

2

2

Proof idea. For (b), write e−tq̂ = e−tq et(q −q̂ ) and use eu ≤ 1 + u + 12 u2 eu for u = t(q 2 − q̂ 2 ) ≥ 0.
2
2
2
Since 0 ≤ q 2 − q̂ 2 ≤ q 4 /12 and e−tq̂ ≤ e−(4/π )tq on [−π, π], we obtain the pointwise majorant
e

≤e

tq 4
1+
12

!

+

t2 q 8 −(4/π2 )tq2
e
.
288

2k e−αq 2 dq = (2k−1)!! π/α (k = 0, 2, 4) yields
2 k αk
1
105π 9
1
35π 9
t(q 2 −q̂ 2 ) ≥ 1 + t(q 2 − q̂ 2 ) ≥ 1 + tq 4 − tq 6 on
1 + 16t
+ 288·16·512
=
1
+
+
.
For
(c),
e
16t
12
360
t2
786432 t2
p

4
tq 6  −tq 2
1
1
e
− 192t
[−π, π]. Integrating the full-line minorant 1 + tq12 − 360
over R gives π/t 1 + 16t
2 .
R
4
2
The subtracted Gaussian tail 2 π∞ 1 + tq12 e−tq dq is bounded by exact Mills-ratio integration
2
2
by parts by 4e−π t for all t ≥ 1; applying e−π t ≤ 6!/(π 2 t)6 = 720/(π 12 t6 ) and π > 3 yields

Integrating over R via exact Gaussian moments

2

R

Rq

p

4e−π t ≤ π/t/(192t2 ), giving total quadratic error −1/192 − 1/192 = −1/96. For (d), raising
(b) and (c) to the fourth power and bounding the exact degree-8 polynomials on x = 1/t ∈ (0, 1]
using the Mathlib bound π < 3.1416 (Real.pi_lt_d4, giving 35(3.1416)9 /786432 ≈ 1.3266 < 4/3,
also certified in exact Q in Layer 1) yields −1/24 and +32.
p

Remark 2.5 (Free-Laplacian Symanzik Irrelevance). Theorem 2.4(d) isolates the exact leading
(4)
(4)
4D free-Laplacian discretization artifact Klat (t) − Kcont (t) = 64π12 t3 + O(t−4 ). Integrating against
proper time t ∈ [a2 , ρ2 a2 ] (lattice units tlat = t/a2 ≥ 1), the continuum term (4πt)−2 produces the
logarithmic RG shell log ρ, whereas the lattice artifact O(t−3
lat ) integrates to a finite UV-irrelevant
constant shift as ρ → ∞ (compatible with Symanzik’s improvement program [9]; full non-constant
a2 matching on the blocked 24 -averaged Hodge operator remains open in Table 1).

3

Covariant Heat-Kernel Diamagnetic and k = 4 Plaquette-Action
Trace Identities

To move beyond free-Laplacian bounds, we establish six operator, Feynman-Kac, continuoustime heat-kernel, and discrete walk-trace theorems valid for arbitrary unitary link configurations
4 × {0, 1, 2, 3} → U(N ). All six headline theorems of this section are formalized in
U : TM
Wall1C/CovariantHeatKernel.lean.
P
Let ⟨A, B⟩F =
i,j Aij Bij be the Frobenius inner product on MN (C) and Re⟨φ, ψ⟩ =
P
4
scal
Re⟨φ(x),
ψ(x)⟩
4
F . Define the scalar free 4D Laplacian on TM → R by (∆I f )(x) =
x∈T
M

8f (x) −

P3

µ=0 (f (x + eµ ) + f (x − eµ )), and write |φ|F (x) = ∥φ(x)∥F =

p

⟨φ(x), φ(x)⟩F .

Theorem 3.1 (Discrete Positivity and Non-Abelian Kato / Diamagnetic Inequality). Let M ≥ 1,
4 × {0, 1, 2, 3} → U(N ) be any unitary link field, and φ : T 4 → M (C) be any
N ≥ 1, U : TM
N
M
adjoint field.
(a) (covLap0_dirichlet_nonneg) Exact non-constant discrete integration by parts holds:
Re⟨φ, ∆U φ⟩ =

3
X X

∥U (x, µ) φ(x + eµ ) U (x, µ)∗ − φ(x)∥2F ≥ 0.

4 µ=0
x∈TM

(b) (covLap0_diamagnetic_kato) Exact non-abelian Kato / diamagnetic quadratic-form dominance [3, 4] holds:
⟨|φ|F , ∆scal
|φ|F ⟩ ≤ Re⟨φ, ∆U φ⟩.
I
Proof idea. For (a), expand each link difference via unitary invariance ∥U φ(x + eµ )U ∗ ∥2F =
4 . For (b), rewrite the scalar Dirichlet form as
∥φ(x + eµ )∥2F and shift x 7→ x − eµ on TM
P
2
x,µ (|φ|F (x + eµ ) − |φ|F (x)) and apply Frobenius Cauchy-Schwarz Re⟨A, B⟩F ≤ ∥A∥F ∥B∥F
to A = U (x, µ)φ(x + eµ )U (x, µ)∗ and B = φ(x) on every link.

5


Next define the covariant 8-neighbor transition operator PU = I − 18 ∆U , whose k-th power
acts via path-ordered unitary holonomies Ww (U ) ∈ U(N ) along all 8k oriented lattice walks
w : Fin k → {±e0 , ±e1 , ±e2 , ±e3 }:
(PUk φ)(x) = 8−k

X

Ww (U ) φ(xw ) Ww (U )∗ .

w
2
Since the adjoint action Ad(W )(B) = W BW ∗ on MN (C) ∼
= CN has exact trace Tradj (Ad(W )) =
|Tr(W )|2 ∈ [0, N 2 ], the diagonal local and global traces of PUk and the continuous-time heat
P
(8t)k k
semigroup e−t∆U = e−8t ∞
k=0 k! PU are

Tradj (PUk (x, x)) = 8−k

X

|Tr(Ww (U ))|2 ,

Tradj (PUk ) =

w: x→x

Re Trfund (PUk ) = 8−k

X

X

Tradj (PUk (x, x)),

4
x∈TM

X

Tradj (e−t∆U ) = e−8t

Re Tr(Ww (U )),

4 w: x→x
x∈TM

∞
X
(8t)k

k!

k=0

with free scalar counterparts PIk (x, x) = 8−k |{w : x → x}|, Trscal (PIk ) =
P
scal
(8t)k
k
Trscal (e−t∆I ) = e−8t ∞
k=0 k! Trscal (PI ).

Tradj (PUk ),

k
x PI (x, x),

P

and

Theorem 3.2 (Feynman-Kac Contraction and Continuous-Time Diamagnetic Heat-Kernel Domi4 .
nance). Let M ≥ 1, N ≥ 1, and U be any unitary link field on TM
(a) (covWalk_diamagnetic_pointwise_and_trace) For every k ∈ N, every adjoint field φ, and
4 :
every site x ∈ TM
(PUk φ)(x)

F

≤ (PIk |φ|F )(x),

0 ≤ Tradj (PUk ) ≤ N 2 Trscal (PIk ),

Re Trfund (PUk ) ≤ N Trscal (PIk ).

(b) (covHeatKernel_diamagnetic_trace_le) For every proper time t ≥ 0,
scal

Tradj e−t∆U ≤ N 2 Trscal e−t∆I


.

Proof idea. Part (a) combines the triangle inequality in the Frobenius norm with unitary invariance
of Ad(Ww (U )), plus the exact unitary trace inequalities |Tr(W )|2 ≤ N 2 and Re Tr(W ) ≤ N proved
via Cauchy-Schwarz on the diagonal entries of W ∗ W = IN . Part (b) establishes summability
of both series by the uniform bound Trscal (PIk ) ≤ M 4 and applies termwise comparison to the
non-negative Poisson weights e−8t (8t)k /k!.
Theorem 3.3 (Exact k ≤ 3 Covariant-Walk Invariance and k = 4 Plaquette-Action Trace
4 .
Identity). Let M ≥ 5, N ≥ 1, and let U be any unitary link configuration on TM
(a) (covWalk_trace_k0_k1_k2_k3_invariant)
The covariant walk traces at orders k ∈ {0, 1, 2, 3} are strictly independent of the unitary
link field U :
Tradj (PU0 ) = N 2 Trscal (PI0 ),

Tradj (PU1 ) = 0,

Tradj (PU2 ) = N 2 Trscal (PI2 ),

Tradj (PU3 ) = 0.

In particular, the O(t) discrete heat-kernel mass-counterterm (a1 ) cancels identically for
every non-constant unitary background U .
(b) (covWalk_global_k4_schwinger_dewitt_a2) At order k = 4, the exact local deficit at every
4 is governed exclusively by the 24 unoriented plaquettes p ∋ x, and the exact
site x ∈ TM
global deficit equals 1/512 times the adjoint Wilson plaquette action:
N 2 PI4 (x, x) − Tradj PU4 (x, x) =


N 2 Trscal (PI4 ) − Tradj (PU4 ) =

6


1 X 2
N − |Tr(Up )|2 ,
2048 p∋x

1
512

X


4 )
p∈P(TM


N 2 − |Tr(Up )|2 ≥ 0.


4 has zero net integer
Proof idea. Because M ≥ 5, any closed walk of length k ≤ 4 on TM
displacement along every axis (no nontrivial torus winding). Odd lengths k ∈ {1, 3} have odd
total coordinate sum and cannot close; at k = 2, every closed walk is a step followed by its exact
inverse (s, −s), whose holonomy W (x, s)W (x + s, −s) = IN gives |Tr(IN )|2 = N 2 . At k = 4,
out of 84 = 4096 walks from x, the 120 closed backtracking tree-walks collapse to holonomy
IN (zero deficit), while every non-backtracking closed 4-step walk has the unique square form
(s0 , s1 , −s0 , −s1 ) with distinct axes µ0 =
̸ µ1 (48 = 2 × 24 walks, traversing each of the 24 incident
plaquettes clockwise and counterclockwise). By cyclicity and conjugate-invariance of |Tr(·)|2 , both
orientations of a plaquette p contribute the exact adjoint deficit N 2 − |Tr(Up )|2 , giving coefficient
4 counts each plaquette at its 4 distinct corners, giving
2/84 = 1/2048 locally; summing over x ∈ TM
4/2048 = 1/512 globally.

4

4D Non-Abelian Peierls-Bianchi 5/6-Plaquette Multiplicity

In four-dimensional lattice gauge theory, large-field regions cannot consist of isolated defective
plaquettes: the non-abelian Bianchi identity around every elementary 3-cube forces magnetic flux
lines to close, multiplying the Wilson action penalty. All ten theorems of this section are formalized
in Wall1C/PeierlsBianchi.lean for arbitrary torus size M ≥ 3 and gauge rank N ≥ 1.

4.1

Wilson Plaquette Action Identity and Anchor-Block Peierls Bound

4 , its holonomy is U = U (x, µ)U (x + e , ν)U (x +
For a plaquette p = (x; µ, ν) (µ < ν) on TM
p
µ
eν , µ)∗ U (x, ν)∗ .

Theorem 4.1 (Wilson Action Identity and Anchor-Block Peierls).
(a) (wilson_plaquette_eq_half_frob_sq) For any N ≥ 1 and unitary U ∈ U(N ),
Re Tr(IN − U ) =

1
∥U − IN ∥2F .
2

4 (L ≥ 1) partitioned into
(b) (anchor_block_disjoint_peierls) On the doubled 4-torus T2L
24 -blocks B(y) (y ∈ TL4 ), if X ⊆ TL4 is a set of blocks each containing at least one plaquette
py anchored in B(y) with Upy − IN F ≥ ε, then the total Wilson action satisfies

SW (U ) =

4.2

1 X
ε2
Re
Tr(I
−
U
)
≥
|X| .
p
N
g2 p
2g 2

Exact 3-Cube Bianchi Identity and 4D Deep-Defect 5-Plaquette Enhancement

4 , denote the six parallel-transported
On any elementary 3-cube C = (x; a, b, c) (a < b < c) in TM
face holonomies rooted at x by

F0 = Ux;ab ,

F1 = U (x, b) Ux+eb ;ac U (x, b)∗ , F2 = Ux;bc ,

∗
∗
F3 = U (x, c) Ux+e
U (x, c)∗ , F4 = Ux;ac
,
c ;ab

∗
F5 = U (x, a) Ux+e
U (x, a)∗ .
a ;bc

Theorem 4.2 (3-Cube Non-Abelian Bianchi Identity and 5-Small Propagation). Let M, N ≥ 1, let
4 , and let ∥·∥ be any unitarily invariant submultiplicative
U be any unitary link configuration on TM
matrix norm on MN (C) (such as the Frobenius or spectral norm).
(a) (cube3_bianchi_exact) For every 3-cube C, F0 F1 F2 F3 F4 F5 = IN .
(b) (uNorm_prod5_sub_one_le, cube3_five_small_forces_sixth) If five faces pj (j ̸= k) of
C satisfy Upj − IN ≤ ε (ε ≥ 0), then the sixth face obeys ∥Upk − IN ∥ ≤ (1 + ε)5 − 1.
(c) (cube3_five_one_forces_sixth) In particular (ε = 0), if five faces of C equal IN , then
the sixth face equals IN .
7


In four dimensions, each plaquette p = (x; µ, ν) is incident to four distinct 3-cubes C0 , C1 , C2 , C3
obtained by extruding p along ±ρ1 , ±ρ2 , where {ρ1 , ρ2 } = {0, 1, 2, 3} \ {µ, ν}. For M ≥ 3, the
torus coordinates {0, 1, −1} ⊂ Z/M Z are pairwise distinct, which implies our coordinate-box
intersection lemma (incCube_inter_eq_plaq): any plaquette shared by two distinct incident
3-cubes Ci , Cj (i ̸= j) must equal p itself.
Theorem 4.3 (4D Deep-Defect 5-Plaquette Multiplicity and Action Enhancement). Let M ≥ 3,
N ≥ 1, ε ≥ 0, g > 0, and let ∥·∥ be any unitarily invariant submultiplicative norm on MN (C).
(a) (bianchi_4d_deep_defect_forces_five) If a plaquette p satisfies the deep-defect condition
∥Up − IN ∥ > (1 + ε)5 − 1, then there exists a set S of at least 5 distinct plaquettes with p ∈ S
such that ∥Uq − IN ∥ > ε for every q ∈ S.
(b) (bianchi_4d_deep_defect_action_lower) For the Frobenius norm, this forces a fiveplaquette Wilson action contribution of at least
((1 + ε)5 − 1)2 + 4ε2
29ε2
≥
,
2g 2
2g 2
uniformly in M ≥ 3 and N ≥ 1.
Proof idea. For each of the four incident 3-cubes Ci (i ∈ {0, 1, 2, 3}) containing p, Theorem 4.2(b)
implies that Ci cannot have all five faces other than p bounded by ε, so there is a face qi ̸= p of
Ci with ∥Uqi − IN ∥ > ε. By the coordinate-box intersection lemma (M ≥ 3), qi ̸= qj for i ̸= j, so
S = {p, q0 , q1 , q2 , q3 } has cardinality 5. Since (1 + ε)5 − 1 = 5ε + 10ε2 + · · · ≥ 5ε, squaring gives
((1 + ε)5 − 1)2 + 4ε2 ≥ 25ε2 + 4ε2 = 29ε2 .

4.3

Sharp 6-Plaquette Minimum in Flat Background

In a flat background (ε = 0), extending the defect face q0 ̸= p of C0 outward into a fifth 3-cube Cext
whose other five faces are completely disjoint from all faces of C0 , C1 , C2 , C3 (exists_disjoint_
fifth_cube) forces a sixth distinct non-identity plaquette.
Theorem 4.4 (Sharp 6-Plaquette Minimum and Single-Link Witness). Let M ≥ 3.
(a) (bianchi_4d_flat_bg_forces_six) For every N ≥ 1 and every unitary configuration U on
4 , if U ̸= I
TM
p
N for some plaquette p, then there exist at least 6 distinct plaquettes q ∈ S
(p ∈ S) with Uq ̸= IN .
(b) (single_link_defect_exact_six) For every N ≥ 2, the single-link flip configuration setting
U (0, 0) = diag(−1, −1, 1, . . . , 1) ∈ SU(N ) and U (x, µ) = IN otherwise is unitary and excites
4 :
literally 6 plaquettes out of all 6M 4 plaquettes on TM


(0; 0, ν), (−eν ; 0, ν) : ν ∈ {1, 2, 3} .

Proof idea. For (a), the four incident 3-cubes C0 , C1 , C2 , C3 around p = (x; µ, ν) (extruded along
+ρ1 , −ρ1 , +ρ2 , −ρ2 ) yield four pairwise distinct excited faces qi ̸= p by Theorem 4.2(c) and the
coordinate-box intersection lemma (M ≥ 3). Consider q0 ̸= p in C0 (extruded along +ρ1 ): (i) if q0
is the opposite face (x + eρ1 ; µ, ν), extrude q0 along +ρ2 into a fifth 3-cube Cext whose vertices have
ρ1 -coordinate xρ1 + 1 and ρ2 -coordinate in {xρ2 , xρ2 + 1}, so its five faces other than q0 all have
ρ2 -coordinate xρ2 + 1 or span ρ2 at ρ1 -coordinate xρ1 + 1 and hence are disjoint from C0 , C1 , C2 , C3
whenever M ≥ 3 (0, 1, −1 pairwise distinct in Z/M Z); (ii) if q0 is one of the four side faces of C0
(spanning ρ1 and one direction of p, omitting γ ∈ {µ, ν} at coordinate xγ + s with s ∈ {0, 1}),
extrude q0 outward along −γ when s = 0 (placing all five faces other than q0 at base γ-coordinate
xγ − 1) or along +γ when s = 1 (so every face other than q0 either spans γ starting at xγ + 1 or
sits at γ-coordinate xγ + 2); since 0, 1, −1 and 0, 1, 2 are pairwise distinct in Z/M Z for M ≥ 3, all
five faces of Cext other than q0 are disjoint from C0 , C1 , C2 , C3 (exists_disjoint_fifth_cube).
Applying Theorem 4.2(c) to Cext yields a sixth excited plaquette q5 ∈
/ {p, q0 , q1 , q2 , q3 }. Part
4
(b) evaluates every plaquette holonomy on TM explicitly by case split on whether the plaquette
traverses the link (0, 0).
8


5

Volume-Independent BFS Lattice-Animal Entropy Bounds

To beat polymer entropy in the Kotecký-Preiss convergence criterion [10, 4], we require an
explicit upper bound on the number of rooted connected lattice animals of size n that is completely independent of the torus volume M 4 . All five theorems of this section are formalized in
Wall1C/LatticeAnimals.lean.
Let V be any finite vertex set equipped with a bounded-degree neighbor map nbr : V ×Fin ∆ →
Option V (each vertex has at most ∆ outgoing neighbors). A subset X ⊆ V is a rooted connected
animal with root v0 ∈ X if every v ∈ X is reachable from v0 via directed steps inside X.
Theorem 5.1 (BFS Queue-Coding Animal Bound and 4D Stencils).
(a) (animal_count_le_choose) For every finite graph (V, nbr) of out-degree at most ∆, every
root v0 ∈ V , and every size n ≥ 1, the number of rooted connected animals X ⊆ V with
v0 ∈ X and |X| = n satisfies
!
∆n
|An (v0 )| ≤
.
n−1
(b) (choose_le_exp_pow) For every ∆ ≥ 1 and n ≥ 1, without invoking Stirling’s approximation,
∆n
n−1

!

≤ en ∆n−1 .

(c) (torus4d_nn8_animal_bound, torus4d_wall1a20_animal_bound,
4 (M ≥ 1), the number of
torus4d_moore80_animal_bound) On every 4D periodic torus TM
rooted connected animals of size n ≥ 1 is bounded uniformly in M by
|An (v0 )| ≤ en ∆n−1
with ∆ = 8 (nearest neighbors), ∆ = 20 (the exact Wall 1A 20-neighbor block-propagator
stencil [17]), and ∆ = 80 (the 34 − 1 Moore neighborhood).
Proof idea. For (a), we define an explicit deterministic breadth-first encoder bfsEncodeLoop that
pops n vertices sequentially from a FIFO queue initialized at [v0 ], scanning all ∆ neighbor
slots of each popped vertex and emitting true iff the neighbor belongs to X and has not yet
been visited (adding it to the visited set and back of the queue). The loop invariant proves
simultaneously that the emitted bitstring has exact length ∆n, exact Hamming weight n − 1,
and is inverted deterministically by bfsDecodeLoop to recover X uniquely, injecting An (v0 ) into
the (n − 1)-element subsets of Fin(∆n). For (b), when n = 1 we have 1 ≤ e; for n = m + 1 ≥ 2,
m
m
∆(m+1)
≤ (∆(m+1))
= ∆m (1 + 1/m)m mm! ≤ ∆m · e · em = em+1 ∆m uses only (1 + 1/m)m ≤ e
m
m!
and mm /m! ≤ em .

6

Kotecký-Preiss Polydisc, 1967 Penrose Identity, and End-toEnd Lattice-Polymer Cluster Convergence

Given a finite polymer space S with symmetric reflexive incompatibility relation ∼ and complex
activities ζ : S → C, the abstract polymer partition function is
ZS (ζ) =

X

Y

ζ(X),

I⊆S
X∈I
pairwise compat.

with incompatible neighborhood ΓS (X) = {Y ∈ S : X ∼ Y }. The seven abstract theorems of
Subsections 6.1–6.2 are formalized in Wall1C/KoteckyPreiss.lean, the lattice-polymer and fixedorder leaf-pruning bridges of Subsections 6.3–6.4 in Wall1C/ClusterPolymerBridge.lean, and
the all-order infinite Mayer-Ursell convergence theorem (Theorem 6.4(c)) in Wall1C/MayerUrsell
Convergence.lean.
9


6.1

Complex Kotecký-Preiss / Dobrushin Zero-Free Polydisc and Tree Majorants

Theorem 6.1 (Complex Kotecký-Preiss Zero-Free Polydisc, Pinned Ratios, and Free Energy).
Assume a : P → R≥0 satisfies the Kotecký-Preiss condition [12, 13, 15, 16] on S:
X

∀X ∈ S,

|ζ(Y )| ea(Y ) ≤ a(X).

(1)

Y ∈ΓS (X)

(a) (kotecky_preiss_ratio_and_nonzero) Then ZS (ζ) ̸= 0, and for every X ∈ S,
exp − |ζ(X)| ea(X)


ZS\{X} (ζ) ≤ |ZS (ζ)| ≤ exp |ζ(X)| ea(X)


ZS\{X} (ζ) .

(b) (kotecky_preiss_free_energy_bound) Telescoping (a) over S gives
X

|log |ZS (ζ)|| ≤

|ζ(X)| ea(X) .

X∈S

(c) (kp_geometric_animal_sum_le) For degree ∆ ≥ 1, decay parameter η ≥ 0, weight c > 0,
and mass tilt µ ≥ 0, if
η e1+c+µ (1 + c∆) ≤ c,
(2)
then for every truncation N ∈ N,
N
−1
X

ek+1 ∆k ηec+µ


k+1

≤ c.

k=0

(d) (ueltschi_tree_majorant_bound) Under (1), the height-h Ueltschi-Kotecký-Preiss
rooted

P
tree majorant [14] T0 (X) = 1, Th+1 (X) = exp Y ∈ΓS (X) |ζ(Y )| Th (Y ) satisfies Th (X) ≤
ea(X) for every height h ∈ N and every X ∈ S.
(e) (polymer_cluster_exp_decay_weight) For any finite cluster Γ with non-negative weights
P
wi ≥ 0 and polymer sizes sz(i) ∈ N spanning i∈Γ sz(i) ≥ d + 1,
Y

wi ≤ e−µ(d+1)

Y

wi eµ sz(i) .


i∈Γ

i∈Γ

Proof idea. For (a), strong induction on |S| uses the exact polymer recursion ZS = ZS\{X} +
ζ(X)ZS\ΓS (X) together with telescoping ratios over R = ΓS (X) \ {X} ⊂ S \ {X}, which yield
ZS\ΓS (X) ≤ exp(a(X) − |ζ(X)| ea(X) ) ZS\{X} . Applying the triangle inequality and e−t ≤
1 − te−t , 1 + te−t ≤ et for t = |ζ(X)| ea(X) ≥ 0 closes both sides and proves ZS (ζ) ̸= 0. Setting
r = ηe1+c+µ in (c) turns (2) into r∆ < 1 and r/(1 − r∆) ≤ c. Parts (d) and (e) follow by induction
on h and direct exponential reweighting.

6.2

Exact 1967 Penrose BFS Tree-Graph Partition Identity

For any connected spanning edge set E ⊆ H on {0, . . . , n}, following Penrose [11], let dE (v) be
the shortest-path BFS distance from root 0 in E. For each v ̸= 0, define its canonical BFS parent
pE (v) = min{u : {u, v} ∈ E, dE (u) + 1 = dE (v)}, and let bfsTree(E) ⊆ E be the set of all parent
edges {pE (v), v} (v =
̸ 0). For a canonical BFS spanning tree T ⊆ H (bfsTree(T ) = T ), define
its Penrose-allowed edge set A(H, T ) ⊆ H \ T as all edges e = {u, v} ∈ H \ T such that either
dT (u) = dT (v), or dT (u) = dT (v) + 1 with pT (u) < v, or dT (v) = dT (u) + 1 with pT (v) < u.
Theorem 6.2 (Exact 1967 Penrose Tree-Graph Partition Identity and Inequality). For every
n ∈ N and every finite simple graph H on {0, . . . , n}:

10


(a) (penrose_tree_graph_exact)
X

(−1)|G| = (−1)n {T ⊆ H : T spanning tree, bfsTree(T ) = T, A(H, T ) = ∅} .

G⊆H
G spanning conn.

(b) (penrose_tree_graph_inequality) Denoting by τ (H) the total number of spanning trees
of H,
(−1)|G| ≤ τ (H).

X
G⊆H
G spanning conn.

Proof idea. We prove in Lean 4 that bfsTree(G) is an n-edge spanning tree preserving exact BFS
distances (dbfsTree(G) = dG ), that bfsTree is idempotent, and that the exact fiber characterization
(penrose_fiber_iff) holds: bfsTree(G) = T ⇐⇒ T ⊆ G ⊆ T ∪ A(H, T ). Summing (−1)|G|
P
fiberwise over canonical BFS trees T gives (−1)n S⊆A(H,T ) (−1)|S| per fiber, which equals (−1)n
if A(H, T ) = ∅ and vanishes otherwise.

6.3

End-to-End Lattice-Animal Polymer Bridge (Overlap and 1-Step Boundary
Touching)

Rather than leaving (2) as a standalone scalar inequality, we explicitly construct on any finite
symmetric bounded-degree graph (V, nbr) (∆ ≥ 1) the finite polymer space


Slat = allLatticeAnimals(nbr) = X ⊆ V : ∃v0 ∈ X, X is a rooted connected animal at v0 ,
equipped with either overlap incompatibility X ∼0 Y ⇐⇒ X ∩ Y =
̸ ∅ or the stronger 1-step
boundary-touching incompatibility X ∼1 Y ⇐⇒ (N1 (X) ∩ Y =
̸ ∅) ∨ (X ∩ N1 (Y ) ̸= ∅), where
N1 (X) = X ∪ nbr(X) satisfies |N1 (X)| ≤ (∆ + 1) |X| (closedNbhd1_card_le).
Theorem 6.3 (End-to-End Lattice-Polymer Kotecký-Preiss Bridge). Let (V, nbr) be any finite
symmetric bounded-degree graph (∆ ≥ 1), let ζ : P(V ) → C satisfy |ζ(Y )| ≤ η |Y | for all Y ∈ Slat ,
and set the linear weight a(X) = (c + µ) |X| (c > 0, µ ≥ 0, η ≥ 0).
(a) (lattice_polymer_kp_from_animals, overlap incompatibility ∼0 ) Whenever
η e1+c+µ (1 + c∆) ≤ c,
the full Kotecký-Preiss condition (1) holds on (Slat , ∼0 ), ZSlat (ζ) ̸= 0, and the finite-volume
free-energy density obeys the volume-uniform bound |log |ZSlat (ζ)|| ≤ c |V |.
(b) (lattice_polymer_touching_kp_from_animals, 1-step touching incompatibility ∼1 ) Whenever


c
c
1+c+µ
ηe
1+
∆ ≤
,
∆+1
∆+1
the full Kotecký-Preiss condition (1) holds on (Slat , ∼1 ) with the same weight a(X) =
(c + µ) |X|, ZSlat (ζ) ̸= 0, and |log |ZSlat (ζ)|| ≤ c |V |.
Proof idea. By symmetry of nbr, every animal Y ∈ Slat containing a vertex v can be re-rooted
at v. Partitioning {Y ∈ Slat : v ∈ Y } by cardinality k + 1 = |Y | ∈ {1, . . . , |V |} and combining
P
Theorems 5.1(a)–(b) and 6.1(c) proves the pinned-vertex bound Y ∋v (ηec+µ )|Y | ≤ c (pinned_
vertex_animal_sum_le). For ∼0 , every Y ∈ Γ(X) contains some v ∈ X, so summing over v ∈ X
gives ≤ c |X| ≤ a(X). For ∼1 , setting c′ = c/(∆ + 1) and µ′ = µ + (c − c′ ) preserves c′ + µ′ = c + µ
while bounding Γ∼1 (X) over v ∈ N1 (X) by c′ |N1 (X)| ≤ c′ (∆ + 1) |X| = c |X| ≤ a(X). In both
P
P
cases Theorem 6.1(a)–(b) gives Z ̸= 0 and |log |Z|| ≤ v∈V Y ∋v |ζ(Y )| ea(Y ) ≤ c |V |.

11


6.4

Fixed-Order Tree Bounds and All-Order Infinite Mayer-Ursell Series Convergence

For an (m+1)-tuple of polymers f : {0, . . . , m} → S, let H(f ) be the induced incompatibility graph
P
on {0, . . . , m} with edges {i, j} whenever f (i) ∼ f (j), and let ϕT (f ) = G⊆H(f ) span. conn. (−1)|G|
be the exact Mayer-Ursell connected-subgraph sum. For any spanning tree T on {0, . . . , m} rooted
at 0, let cT (u) = |{v ̸= 0 : pT (v) = u}| be the number of BFS children of u in T .
Theorem 6.4 (Fixed-Order Leaf-Pruning Bounds and All-Order Infinite Mayer-Ursell Convergence). Let (S, ∼) be any finite polymer space satisfying the symmetric Kotecký-Preiss condition
(1) with a ≥ 0, and fix any rooted polymer X0 ∈ S.
(a) (penrose_ursell_single_tree_bound) For every fixed m ∈ N and spanning tree T on
{0, . . . , m},
m
Y

X

|ζ(f (i))| ≤ a(X0 )cT (0)

f :{0,...,m}→S i=1
f (0)=X0 , T ⊆H(f )

m
Y


cT (i) !.

i=1

(b) (penrose_ursell_cluster_convergence) For every fixed m ∈ N, wiring Theorem 6.2(b)
into (a) gives the fixed-order spanning-tree bound
X

ϕT (f )

m
Y

a(X0 )cT (0)

T ∈Tm+1

i=1

f :{0,...,m}→S
f (0)=X0

X

|ζ(f (i))| ≤

m
Y


cT (i) !.

i=1

(c) (penrose_ursell_all_order_series_convergence) Wiring Theorem 6.2(b) directly into
the height-h Ueltschi tree majorant (Theorem 6.1(d)) via the exact exponential formula for
height-bounded rooted labeled trees yields genuine all-order infinite-series absolute convergence
of the pinned Mayer-Ursell cluster expansion: for every truncation M ∈ N,
M
X
1

X

m! f :{0,...,m}→S
m=0

ϕT (f )

m
Y

|ζ(f (i))| ≤ ea(X0 ) ,

i=1

f (0)=X0

and consequently the infinite series is summable (Summable) with
∞
X
1

X

m! f :{0,...,m}→S
m=0

ϕT (f )

m
Y

|ζ(f (i))| ≤ ea(X0 ) .

i=1

f (0)=X0

Proof idea. For (a), we prove a generalized peeling invariant by induction on |U \ {0}| over
downward-closed rooted subtrees U ⊆ {0, . . . , m} carrying accumulated exponent vectors deg(u).
At each step, pick a leaf v0 ∈ U \ {0} of maximum BFS distance dT (v0 ) with parent u0 = pT (v0 ).
Splitting the sum into f |U \{v0 } and Y = f (v0 ) ∈ ΓS (f (u0 )) and applying a(Y )d ≤ d! ea(Y ) together
with (1) bounds the leaf sum by (deg(v0 ))! a(f (u0 )), incrementing deg(u0 ) by 1; instantiating
at U = {0, . . . , m}, deg ≡ 0 gives (a), and applying Theorem 6.2(b) termwise gives (b). Notice
that (b) is a fixed-order bound only (applying a(Y )d ≤ d! ea(Y ) per vertex leaves factorials whose
1/m!-weighted sum over m grows like Catalan numbers). To obtain genuine all-order series
convergence in (c), we define for every height h and size n the exact height-≤ h rooted labeled-tree
activity sum W (h, n, X0 ) over parent maps p : Fin n → Option(Fin n) reaching the root none in
at most h steps. Splitting W (h + 1, n, X0 ) fiberwise by the root’s child set C = p−1 (none) of size
k and the ancestor map φ : (Fin n \ C) → C, and applying our exact multinomial fiber-factorial
identity (sum_fun_prod_factorial_mul), cancels n! and sj ! identically to yield
n
X
1

k
Y





W (h + 1, n, X0 )
W (h, sj , Y ) 

=
|ζ(Y )|
.
n!
k!
sj !
k=0
s +···+s =n−k j=1 Y ∈Γ (X )
X

1

k

X
S

12

0


Summing over n = 0, . . . , M and inducting on h proves M
n=0 W (h, n, X0 )/n! ≤ Th (X0 ) (ueltschi_
height_tree_series_le). Since every spanning tree T ∈ Tm+1 (m ≤ M ) injects via T 7→ pT into
height-≤ m ≤ M parent maps (by dT (v) ≤ m and bfsTree(T ) = T ), combining Theorem 6.2(b)
P
PM
a(X0 ) for every
with Theorem 6.1(d) gives M
m=0 W (M, m, X0 )/m! ≤ TM (X0 ) ≤ e
m=0 (termm ) ≤
M ∈ N, whence summability and the infinite-series bound follow immediately.
P

7

Conditional Multi-Scale UV Stability Closure

Integrating the Wall 1A small-field Combes-Thomas propagator (εk ≤ 1/40), the Wall 1B
asymptotically free running inverse coupling uk = gk−2 (uk+1 ≤ uk − cb ), and the Wall 1C
Peierls-Bianchi and lattice-polymer Kotecký-Preiss bounds across K + 1 ultraviolet blocking
scales 0 ≤ k ≤ K requires selecting a small-field cutoff εk = gk1−δ that simultaneously suppresses
nonlinear vertices and drives the Peierls barrier to infinity. The five scalar closure theorems
below are formalized in Wall1C/MultiScaleUVClosure.lean, and their end-to-end lattice-tower
unification (Theorem 7.3) is formalized in Wall1C/ClusterPolymerBridge.lean.
Theorem 7.1 (Balaban Exponent Window δ = 1/4). (balaban_exponent_window_quarter)
For every g > 0, setting ε = g 3/4 (i.e. δ = 1/4 ∈ (0, 1/3)) gives simultaneously:
ε3
= g 1/4 ,
g2

ε4
= g,
g2

ε2
1
= √ .
2g 2
2 g

Thus both the cubic and quartic Yang-Mills small-field vertices vanish as g → 0+ , while the large√
field Peierls barrier diverges as (2 g)−1 → +∞. (By contrast, choosing δ = 1/2, i.e. ε = g 1/2 ,
causes the cubic vertex ε3 /g 2 = g −1/2 to diverge as g → 0+ ; see the negative control in Section 8.)
Theorem 7.2 (Multi-Scale Small-Field + Kotecký-Preiss Persistence and Uniform UV Closure).
Let K, ∆ ∈ N, cb > 0, Cent > 0, c > 0, µ ≥ 0, and let u : N → R represent the scale-indexed
inverse squared coupling uk = gk−2 satisfying the Wall 1B one-loop step bound uk+1 ≤ uk − cb for
all 0 ≤ k < K.
(a) (running_coupling_lower_bound_all_scales) For every scale 0 ≤ k ≤ K, uk ≥ uK +
cb (K − k).
(b) (multiscale_kp_and_smallfield_persistence)

Set B = max 0, log(Cent e1+c+µ (1 + c∆)/c) . Whenever the unit-scale inverse coupling
satisfies
uK ≥ max 18714, (2B)4

exact integer ceiling 18714 = ⌈408/3 ⌉, 187143 > 408 ,


then at every scale 0 ≤ k ≤ K (uniformly in K and lattice volume L), both the Wall 1A
small-field Combes-Thomas threshold and the tilted Kotecký-Preiss scalar criterion hold
simultaneously:
−3/8

εk = uk

≤

1
40

1

1/4

Cent e− 2 uk

and

 1+c+µ

e

(1 + c∆) ≤ c.

(c) (multiscale_polymer_sum_uniform) For every uK > 0, cb > 0, Cent ≥ 0, and arbitrary
UV scale depth K ∈ N, the cumulative dimension-4 large-field polymer renormalization
satisfies the K- and volume-independent bound
K
X


 1
1/4

Cent exp − uk
2
k=0

≤ 10,321,920 Cent

where 10,321,920 = 8! · 28 .

13

1
1
+
cb uK
u2K

!

,


(d) (multiscale_bare_free_energy_geometric) Under 24 = 16 blocking per RG step, if the
single-scale free-energy density obeys |ek | ≤ c at every scale 0 ≤ k ≤ K, then the bare-sitenormalized multi-scale sum obeys the K-uniform bound
K
X

16−k |ek | ≤

k=0

16
c.
15

Proof idea. Part (a) follows by backward induction on j = K − k. For (b), uk ≥ uK ≥ 18714
−3/8
implies u3k ≥ 187143 = 6,553,900,978,344 > 6,553,600,000,000 = 408 , hence uk
≤ 1/40, while
1 1/4
1
4
1/4
uk ≥ (2B) implies 2 uk ≥ B, verifying (2). For (c), setting x = 2 (uK + cb j)
> 0, applying
P
−2 ≤
e−x ≤ 8!/x8 = 10,321,920/(uK + cb j)2 , reindexing j = K − k, and telescoping K
(u
j=0 K + cb j)
u−2
+ (cb uK )−1 gives the exact K-independent constant. Part (d) sums the geometric series
PKK
−k ≤ 16/15.
k=0 16
Theorem 7.3 (End-to-End Multi-Scale Lattice-Polymer UV Closure). (multiscale_lattice_
polymer_closure) Let {(Vk , nbrk )}K
k=0 be an arbitrary tower of non-empty finite symmetric
4 with ∆ ∈ {8, 20, 80}), and let
bounded-degree graphs with common degree bound ∆ ≥ 1 (e.g. TM
k
Sk = allLatticeAnimals(nbrk ) with overlap incompatibility. Under the coupling hypotheses of
1

1/4

|Y |

Theorem 7.2(b), if the scale-k complex polymer activities obey |ζk (Y )| ≤ Cent e− 2 uk
for all
0 ≤ k ≤ K and Y ∈ Sk , then simultaneously:
−3/8
≤ 1/40, ZSk (ζk ) ̸= 0, and the single-scale polymer
(a) at every scale 0 ≤ k ≤ K, εk = uk
free-energy density ek = log |ZSk (ζk )| / |Vk | satisfies |ek | ≤ c uniformly in |Vk |;
P
−k |e | ≤ 16 c,
(b) the bare-site-normalized multi-scale polymer free-energy density satisfies K
k
k=0 16
15
uniformly in both UV scale depth K and lattice volumes |Vk |.

8

Three-Layer Verification Architecture and Negative Controls

Every claim in Sections 2–7 is independently audited across three complementary verification
layers in the public MIT companion repository (v1.0.0):
Layer 1. Exact-Rational Verifier (src/verify_zero_float.py): Enforces AST = (0, 0, 0) by
self-parsing its syntax tree (zero float literals, zero float references, zero floating-point
imports). Using exact Z, Q, and Gaussian-rational Q[i] arithmetic, it certifies: (i)
35(31416/10000)9 /786432 < 4/3 and the exact degree-8 4D Symanzik polynomial enclosures on [0, 1]; (ii) exact SU(3) gauge conjugacy and unitary determinant invariance on
3 × 3 Hermitian blocks; (iii) exact non-constant non-abelian k = 4 Schwinger-DeWitt
a2 (U ) on T54 with non-commuting rational SU(3) links (enumerating all 84 = 4096
4-step walks at x0 : 168 closed walks, 48 nontrivial plaquette loops, 24 incident plaque2
1 P
2
ttes, exact match N 2 PI4 (x0 , x0 ) − Tradj (PU4 (x0 , x0 )) = 2048
p∋x0 (N − |Tr(Up )| ) =
8647047290442304/96418792005120000); (iv) the exact non-abelian 3-cube Bianchi
product F0 · · · F5 = I3 on non-commuting Pythagorean-triple SU(3) link variables, the
exact Wilson identity Re Tr(I − Up ) = 12 ∥Up − I∥2F , exact positive excess coefficients
(0, 0, 0, 100, 200, 250, 210, 120, 45, 10, 1) of ((1 + ε)5 − 1)2 + 4ε2 − 29ε2 , and the exact
6-plaquette single-link witness on T34 (6 of 486 plaquettes excited); (v) exact BFS
queue-coding round-trip injectivity and exhaustive rooted animal counts on T44 (∆ = 8:
A1 = 1 ≤ 1, A2 = 8 ≤ 16, A3 = 84 ≤ 276, A4 = 924 ≤ 4960); (vi) exact rational
Kotecký-Preiss floors for ∆ ∈ {8, 20, 80}, complex non-vanishing ZS (ζ) ̸= 0 inside the
polydisc versus an exact Lee-Yang zero Z = 0 outside, and exhaustive verification of the
1967 Penrose identity on C4 , K4 , K2,3 , K5 , Prism6 (Table 2); and (vii) the exact integer
ceiling 187133 < 408 < 187143 and 8! · 28 = 10,321,920.
Layer 2. High-Precision and Negative-Control Suite (tests/test_wall1c.py, pytest
-W error): All 21 tests pass in 1.52 s, verifying 50-digit mpmath heat-kernel enclosures
14


(1)

(4)

Klat (t) = e−2t I0 (2t) and Klat (t) for t ∈ {1, 2, 3, 5, 10, 25, 100, 1000, 10000}, complex
Kotecký-Preiss pinned-polymer ratios across 12 phase angles on C6 , the Penrose identity
across all 212 = 4,096 subgraphs of the 3-cube Q3 (τ (Q3 ) = 384) and wheel W5
(τ (W5 ) = 45), the Penrose-Ursell tree bound at m = 2, multi-scale uniform closure up
to K = 1000, comment-stripped Lean source scanning across all 10 files, and three
explicit negative controls (breakdown of log(1 + λ) at θ = 1, exact Lee-Yang zero outside
the KP polydisc on K3 at ζ = −1/3, and breakdown of small-field contraction at the
invalid exponent δ = 1/2).
Layer 3. Machine-Checked Lean 4.36.0 Proof (lean/run_lean_checks.sh): Compiles all
8,795 lines across ten Lean files (Wall1C.lean, Audit.lean, and eight Wall1C/*.lean
modules) with lake build Wall1C –wfail, zero warnings, zero sorry, zero admit,
zero axiom, and zero native_decide, auditing all 51 headline theorems via #print
axioms to confirm sole dependence on propext, Classical.choice, and Quot.sound.

9

Conclusion and Open Frontier

Combined with Wall 1A+1B [17], this work establishes a 51-theorem, 8,795-line machine-verified
ultraviolet analytic, covariant heat-kernel, geometric Bianchi, and all-order lattice-polymer clusterexpansion backbone for 4D lattice SU(N ) Yang-Mills renormalization: explicit 4D free Symanzik
heat-kernel bounds, exact non-abelian Kato/diamagnetic heat-kernel dominance and local/global
k = 4 plaquette-action trace identities, sharp 5- and 6-plaquette Peierls-Bianchi multiplicity,
volume-uniform BFS lattice-animal entropy bounds (∆ ∈ {8, 20, 80}), the complete complex
Kotecký-Preiss polydisc and 1967 Penrose tree-graph partition identity wired end-to-end both
to overlap/boundary-touching lattice-polymer spaces and to all-order infinite-series Mayer-Ursell
Q
P
1 P
T
convergence ( ∞
|ζ| ≤ ea(X0 ) ), and conditional multi-scale persistence
m=0 m!
f (0)=X0 ϕ (f )
of εk ≤ 1/40, ZSk ̸= 0, and K-uniform free-energy closure at δ = 1/4. Three major walls remain
open on the path to a continuum 4D Yang-Mills theory with a mass gap: (i) deriving the singlescale polymer-activity bound and inductive running-coupling bound directly from the interacting
non-perturbative Haar/Faddeev-Popov functional integral over large- and small-field regions in
a non-constant background (Wall 1C-FI), (ii) taking the continuum limit a → 0 with SO(4)
restoration and Osterwalder-Schrader to Wightman reconstruction (Wall 2), and (iii) proving a
volume- and cutoff-independent infrared mass gap (Wall 3).

References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
[2] A. Jaffe and E. Witten, Quantum Yang-Mills theory, Millennium Prize Problems, Clay
Mathematics Institute (2000).
[3] D. Brydges, J. Fröhlich, and E. Seiler, On the construction of quantized gauge fields. I.
General results, Ann. Phys. 121 (1979), 227–284.
[4] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical
Mechanics, Lecture Notes in Physics 159, Springer, Berlin (1982).
[5] T. Balaban, Propagators and renormalization transformations for lattice gauge theories. I, II,
Commun. Math. Phys. 95 (1984), 17–40; 96 (1984), 223–250.
[6] T. Balaban, Averaging operations for lattice gauge theories; Spaces of regular gauge field
configurations on a lattice and gauge fixing conditions, Commun. Math. Phys. 98 (1985),
17–51; 99 (1985), 75–102.

15


[7] T. Balaban, Large field renormalization. I. The basic step of the R operation; II. Localization,
exponentiation, and bounds for the R operation, Commun. Math. Phys. 122 (1989), 175–202;
355–392.
[8] J. Dimock, The renormalization group according to Balaban. I. Small fields; II. Large fields,
Rev. Math. Phys. 25 (2013), 1330010; Ann. Henri Poincaré 15 (2014), 2133–2175.
[9] K. Symanzik, Continuum limit and improved action in lattice theories. I, Nucl. Phys. B 226
(1983), 187–204.
[10] D. A. Klarner, Cell growth problems, Canad. J. Math. 19 (1967), 851–863.
[11] O. Penrose, Convergence of fugacity expansions for classical systems, in Statistical Mechanics:
Foundations and Applications, ed. T. A. Bak, Benjamin, New York (1967), pp. 101–109.
[12] R. Kotecký and D. Preiss, Cluster expansion for abstract polymer models, Commun. Math.
Phys. 103 (1986), 491–498.
[13] R. L. Dobrushin, Estimates of semi-invariants for the Ising model at low temperatures, Amer.
Math. Soc. Transl. Ser. 2 177 (1996), 59–81.
[14] D. Ueltschi, Cluster expansions and correlation functions, Moscow Math. J. 4 (2004), 511–522.
[15] R. Fernández and A. Procacci, Cluster expansion for abstract polymer models. New bounds
from an old approach, Commun. Math. Phys. 274 (2007), 123–140.
[16] R. Bissacot, R. Fernández, A. Procacci, and B. Scoppola, An improvement of the cluster
expansion criterion for abstract polymer models, Commun. Math. Phys. 308 (2011), 65–78.
[17] L. Eriksson, Non-Abelian 3-Cell Bianchi Defect Bounds, Volume- and Rank-Uniform CombesThomas Decay for the 4D Gauge-Covariant Block Propagator, UV-Shell Asymptotic Freedom,
and Nonlinear Haar and Exponential-Product Control in 4D Lattice SU(N ) Yang-Mills Theory,
AIRR.SCIENCE record ARR-2026-4QEE10FPWA86Q904 (2026).

16


Table 1: Scope Honesty Gate: exact demarcation between machine-verified Wall 1C theorems
(51/51 audited in Lean 4.36.0) and remaining open walls of the 4D Yang-Mills Millennium program.
Component

Proved in This Work (Lean 4.36.0)

Explicitly Open / Conditional

1-Loop Operator &
Free Symanzik
(Sec. 2)

Hilbert-Schmidt Tr log(I + E)
remainders; exact U(N ) gauge
conjugacy and det(∆U + m2 ) invariance;
∥∆U − ∆I ∥op ≤ 16δ (from
∥U − I∥op ≤ δ alone); 1D Brillouin-zone
total-derivative identity; 1D/4D
free-Laplacian Symanzik heat-kernel
bounds (t ≥ 1).

Full non-constant Schwinger-DeWitt
matching of the 24 -blocked
gauge-covariant Hodge-Dirichlet
propagator and its one-loop
fluctuation determinant
counterterms.

Covariant Heat
Kernel (Sec. 3)

Exact discrete integration-by-parts
positivity of ∆U ; non-abelian
Kato/diamagnetic quadratic-form
inequality; all-k Feynman-Kac
contraction and continuous-time
scal
Tradj (e−t∆U ) ≤ N 2 Trscal (e−t∆I );
exact k ∈ {0, 1, 2, 3} trace invariance;
exact local (1/2048) and global (1/512)
k = 4 plaquette-action trace identity
(M ≥ 5).

All-order k ≥ 5 covariant heat-kernel
asymptotic expansion on the blocked
24 -averaged background gauge field
and exact b0 (N ) extraction from the
full blocked Yang-Mills fluctuation
operator.

Peierls-Bianchi
Multiplicity
(Sec. 4)

Exact Re Tr(I − Up ) = 21 ∥Up − I∥F ;
anchor-block Peierls; exact 3-cube
Bianchi F0 · · · F5 = IN ; 4D deep-defect
≥ 5 plaquettes (SW ≥ 29ε2 /(2g 2 ));
flat-background sharp ≥ 6 plaquettes +
exact 6-plaquette SU(N ) witness.

Non-perturbative integration of
Haar/Faddeev-Popov measures over
large-field regions after axial/Landau
gauge fixing (Wall 1C-FI).

Animals, KP,
Penrose &
All-Order Cluster
Series (Secs. 5–6)

Exact BFS queue-coding

∆n
|An | ≤ n−1
≤ en ∆n−1 (∆ = 8, 20, 80);
complex Kotecký-Preiss zero-free
polydisc and pinned ratios; Ueltschi tree
majorant; mass-tilted decay; exact 1967
Penrose BFS identity/inequality;
end-to-end lattice-animal KP bridge
(overlap and 1-step boundary touching);
fixed-m leaf-pruning bounds and
all-order infinite-series Mayer-Ursell
convergence
P∞
P
Q
1
T
|ζ| ≤
m=0 m!
f (0)=X0 ϕ (f )
ea(X0 ) .

Derivation of the single-scale polymer
activity bound
1 1/4
|ζk (Y )| ≤ (Cent e− 2 uk )|Y | from the
interacting block-spin functional
integral.

Multi-Scale Closure
(Sec. 7)

Balaban δ = 1/4 window;
uk ≥ uK + cb (K − k); simultaneous
εk ≤ 1/40, ZSk (ζk ) ̸= 0, volume-uniform
|ek | ≤ c, K-uniform
stretched-exponential sum
−1
≤ 10,321,920 CentP
(u−2
), and
K + (cb uK )
bare-site closure
16−k |ek | ≤ (16/15)c
across any lattice tower for
uK ≥ max(18714, (2B)4 ).

Self-consistent inductive reproduction
of uk+1 ≤ uk − cb and polymer
bounds across all scales k → ∞
(Wall 1C-FI), continuum OS0–OS4
→ Wightman reconstruction
(Wall 2), and IR mass gap (Wall 3).

2

17


Table 2: Exact-Z exhaustive verification of the 1967 Penrose tree-graph partition identity (Theorem 6.2) across seven test graphs.
Graph H

|V |

|E|

C4
K4
K2,3
W5 (wheel)
K5
Prism6
Q3 (3-cube)

4
4
5
5
5
6
8

4
6
6
8
10
9
12

|G|

|{T : A(H, T ) = ∅}|

τ (H)

−3
−6
+7
+14
+24
−26
−133

3
6
7
14
24
26
133

4
16
12
45
125
75
384

P

G conn. (−1)

18

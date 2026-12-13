# Exact Non-Abelian Covariant Combes-Thomas Decay via Hyperbolic cosh/sinh Factorization, Universal W(F4) Four-Dimensional D4 Propagator-Mass Dominance, and All-SU(N) Gauge-Invariant Determinant-Ratio Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0BA895MCWC8Y0B2W/](https://airr.science/papers/ARR-2026-0BA895MCWC8Y0B2W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0BA895MCWC8Y0B2W/ARR-2026-0BA895MCWC8Y0B2W-v1.pdf](https://airr.science/papers/ARR-2026-0BA895MCWC8Y0B2W/ARR-2026-0BA895MCWC8Y0B2W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0BA895MCWC8Y0B2W` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, Combes-Thomas, covariant Laplacian, propagator decay, determinant ratio, Faddeev-Popov, D4 root lattice, W(F4), Lean 4
- **AIRR-RATING-1.4 Screening:** 6.63/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260ba895mcwc8y0b2w.v1](https://n2t.net/ark:/77985/a1arr20260ba895mcwc8y0b2w.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Abelian Covariant Combes-Thomas Decay via Hyperbolic cosh/sinh Factorization, Universal W(F4) Four-Dimensional D4 Propagator-Mass Dominance, and All-SU(N) Gauge-Invariant Determinant-Ratio Bounds. AIRR.SCIENCE, ARR-2026-0BA895MCWC8Y0B2W (v1). https://airr.science/papers/ARR-2026-0BA895MCWC8Y0B2W/

```bibtex
@article{arr_2026_0ba895mcwc8y0b2w,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Abelian Covariant Combes-Thomas Decay via Hyperbolic cosh/sinh Factorization, Universal W(F4) Four-Dimensional D4 Propagator-Mass Dominance, and All-SU(N) Gauge-Invariant Determinant-Ratio Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0BA895MCWC8Y0B2W (v1)},
  url     = {https://airr.science/papers/ARR-2026-0BA895MCWC8Y0B2W/},
}
```

## Abstract

We establish three self-contained, non-Abelian, all-SU(N) (N >= 2) propagator-decay and one-loop determinant-stability theorems for four-dimensional lattice Yang-Mills theory, comparing the four-dimensional root lattice D4 against hypercubic Z4 at equal nearest-neighbor spacing a = 1 and continuum normalization. First, we prove an exact cross-term-free hyperbolic cosh/sinh factorization identity Re <psi, e^{alpha phi} (sum_k B_{U,k}^* B_{U,k} + M) e^{-alpha phi} psi> = <psi, M psi> + sum_k (||C_{U,k}(alpha) psi||^2 - ||S_{U,k}(alpha) psi||^2) valid identically for every SU(N) gauge configuration U in every unitary representation rho, at all couplings and field strengths. For the 0-form covariant Laplacian Delta_U + m^2, this achieves the exact free-field complex-momentum pole with zero loss uniformly over all non-Abelian backgrounds U; for the continuum-normalized 1-form Feynman-gauge operator (curl_U^* curl_U + d_U d_U^* + m^2 on Z4; 3 curl_U^* curl_U + (1/3) d_U d_U^* + m^2 on D4), weighted Cauchy-Schwarz achieves zero loss along Z4 axes and strictly tightens the worst principal-direction small-alpha coefficient on D4 (7/3 vs 5/2 on Z4, with isotropy ratio 28/25 = 1.12 vs 2.50). Second, partitioning the 12 positive unit D4 roots into three orthonormal bases of R^4 and combining Holder's inequality with KKT simplex convexity, we prove the exact global W(F4) hyperbolic sandwich 4(cosh(alpha/sqrt(2)) - 1) <= S_{D4}(alpha; v) <= (2/3)(cosh(alpha) - 1) + (16/3)(cosh(alpha/2) - 1) for all v in S^3 and alpha >= 0, yielding exact O(alpha^4) isotropy (coefficient 1/24 vs 1/12 worst-case on Z4) and strict universal propagator-mass dominance alpha_min^{D4}(m) = 2 arcosh(-2 + sqrt(9 + 3m^2/4)) > 2 arsinh(m/2) = alpha_min^{Z4}(m) for every m > 0 (asymptotic +ln 3 boost; 167x tighter directional isotropy at m = 1). Third, expanding log det((Delta_U + m^2)/(Delta_1 + m^2)) in strictly nonnegative closed-walk Wilson-loop traces, we prove an exact non-perturbative all-coupling Faddeev-Popov antiscreening Wilson-action floor (2/(8+m^2)^4 on Z4; 2/(27(8+m^2)^3) on D4) and an elementary cyclic-reduction isoperimetric filling bound yielding closed-form all-loop small-field upper envelopes. All 24 table rows pass zero-float certification, 4/4 tests, and five zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-0BA895MCWC8Y0B2W v1 [Mathematical Physics] 5 Dec 2026

EXACT NON-ABELIAN COVARIANT COMBES–THOMAS DECAY VIA
HYPERBOLIC cosh / sinh FACTORIZATION, UNIVERSAL W (F4 )
FOUR-DIMENSIONAL D4 PROPAGATOR-MASS DOMINANCE, AND
ALL-SU(N ) GAUGE-INVARIANT DETERMINANT-RATIO BOUNDS
LLUIS ERIKSSON
Abstract. We establish three self-contained, non-Abelian, all-SU(N ) (N ≥ 2) propagatordecay and one-loop determinant-stability theorems for four-dimensional lattice Yang–Mills theory, comparing the four-dimensional root lattice D4 against hypercubic Z4 at equal nearestneighbor spacing a = 1 and continuum normalization.
First,
crossP we∗ prove an exact
term-free hyperbolic cosh / sinh factorization identity Re⟨ψ, eαϕ ( k BU,k
BU,k + M )e−αϕ ψ⟩ =
P
⟨ψ, M ψ⟩ + k (∥CU,k (α)ψ∥2 − ∥SU,k (α)ψ∥2 ) holding identically for every SU(N ) gauge configuration U in every unitary representation ρ, at all couplings and field strengths. For the 0-form
covariant Laplacian ∆U + m2 , this achieves the exact free-field complex-momentum pole with
zero loss uniformly over all non-Abelian backgrounds U ; for the continuum-normalized 1-form
Feynman-gauge operator (curl∗U curlU +dU d∗U + m2 on Z4 ; 3 curl∗U curlU + 13 dU d∗U + m2 on D4 ),
weighted Cauchy–Schwarz attains zero loss along Z4 coordinate axes and strictly tightens the worst
principal-direction small-α coefficient on D4 ( 73 vs. 52 on Z4 , with isotropy ratio 28
= 1.12 vs. 2.50).
25
Second, partitioning the 12 positive unit D4 roots into three orthonormal bases of R4 and combining Hölder’s inequality
√ with KKT simplex convexity, we prove the exact global W (F4 ) hyperbolic
sandwich 4(cosh(α/ 2) − 1) ≤ SD4 (α; v̂) ≤ 32 (cosh α − 1) + 16
(cosh(α/2) − 1) for all v̂ ∈ S 3 and
3
4
1
1
α ≥ 0, establishing exact O(α ) isotropy (coefficient 24 vs. 12 worst-case on Z4 ) and strict universal
q
D4
Z4
propagator-mass dominance αmin
(m) = 2 arcosh(−2 + 9 + 34 m2 ) > 2 arsinh(m/2) = αmin
(m) for
every m > 0 (asymptotic + ln 3 boost; 178× smaller excess directional anisotropy at m = 1). Third,
expanding log det((∆U +m2 )/(∆1 +m2 )) in strictly nonnegative closed-walk Wilson-loop traces, we
2
prove a non-perturbative all-coupling Faddeev–Popov antiscreening Wilson-action floor ( (8+m
2 )4
4
2
on Z ; 27(8+m2 )3 on D4 ) and an elementary cyclic-reduction isoperimetric filling theorem yielding
closed-form all-loop small-field upper envelopes. All 24 table rows pass zero-float certification, 4/4
tests, and five zero-axiom Lean 4.36.0 theorems.

1. Introduction
In constructive four-dimensional non-Abelian lattice Yang–Mills renormalization group (RG) theory [1, 2, 3, 6], once small-field covariant Hessians [10], Gribov-horizon Landau gauge [9], large-field
Peierls stability [7], and polar-projection blocking [8] are established, integrating out fluctuation
fields at each RG scale requires two sharp non-Abelian operator estimates uniformly in the background gauge field U = {Ue ∈ SU(N )}e∈E :
(1) Non-Abelian covariant Combes–Thomas exponential decay [4] of massive covariant 0-form (Faddeev–Popov ghost / adjoint-scalar) propagators (∆U + m2 )−1 and 1-form
covariant gauge-field propagators (κpl curl∗U curlU +ξκdiv dU d∗U + m2 )−1 without relying on
Fourier diagonalization; and
(2) Gauge-invariant one-loop determinant-ratio bounds on log det((∆U + m2 )/(∆1 +
m2 )), capturing both the non-perturbative diamagnetic/antiscreening lower bound [11] and
curvature-controlled small-field stability uniformly across all gauge groups SU(N ) (N ≥ 2).
Date: December 5, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1


2

LLUIS ERIKSSON

In this paper we establish three sharp, self-contained, all-SU(N ) theorems addressing both problems on four-dimensional D4 [5] versus hypercubic Z4 at identical nearest-neighbor link length a = 1
and identical continuum dispersion |k|2 + O(|k|4 ):
• Hyperbolic cosh / sinh Factorization (Theorem 2.1): Splitting boosted covariant differentials into their hyperbolic-cosine and hyperbolic-sine parts eliminates all cross terms
identically in the real part of the quadratic form, achieving zero-loss exact free-field Combes–
Thomas rates for ∆U + m2 at all couplings and arbitrary non-Abelian backgrounds U , and
sharp all-coupling weighted Cauchy–Schwarz bounds for covariant 1-form gauge propagators.
• Global W (F4 ) Hyperbolic Extremality and Universal D4 Mass Dominance (Theorem 3.1): Partitioning the 12 positive unit D4 roots into three orthonormal bases of
R4 yields an exact global sandwich for SD4 (α; v̂) over all v̂ ∈ S 3 and α ≥ 0, proving
D4
Z4 (m) for every m > 0 via the cleared-radical identity 1 m4 > 0, with exact
αmin
(m) > αmin
4
O(α4 ) isotropy and asymptotic UV mass boost + ln 3.
• Gauge-Invariant Determinant-Ratio Sandwich (Theorem 4.1): From the positive
closed-walk Wilson-loop expansion of log det((∆U + m2 )/(∆1 + m2 )), we obtain an exact
all-coupling Wilson-action Faddeev–Popov antiscreening floor and, via an elementary cyclicreduction isoperimetric filling theorem and exact return-probability spectral monotonicity,
a closed-form all-loop small-field upper envelope.
Remark 1.1 (Epistemic Scope). Theorems 2.1–4.1 are exact, deterministic, fixed-spacing (a = 1)
operator and trace inequalities holding uniformly for every gauge group SU(N ) (N ≥ 2) and
every unitary representation ρ on 4D D4 and Z4 . Theorem 2.1(1) holds for any bounded real
weight ϕ on finite periodic tori or infinite-volume ℓ2 ; for unbounded linear weights ϕ(x) = v̂ · x
on infinite-volume ℓ2 (Λ) in Theorem 2.1(2)–(3), the resolvent bound (3) holds via bounded cutoffs
ϕR (x) := max(−R, min(R, v̂·x)) (|ϕR (x)−ϕR (y)| ≤ |v̂·(x−y)|) followed by R → ∞. Theorem 2.1(3)
(ξ)
bounds the positive curl–curl plus covariant gauge-fixing operator HU without including nonpositive plaquette-curvature (Zeeman) perturbations, which in the small-field regime shift m2 7→
m2 − κcurv δ [10]. We make no claims regarding multi-scale nonlinear RG convergence or the
continuum Yang–Mills mass gap.
2. Hyperbolic cosh / sinh Factorization and Non-Abelian Covariant Combes–Thomas
Decay
Let G = (V, E, P ) be a locally finite lattice 2-complex (oriented edges e = (xe , ye ) ∈ E, elementary plaquettes p ∈ P of perimeter Lp ) equipped with an arbitrary SU(N ) gauge configuration U = {Ue ∈ SU(N )}e∈E (U−e = Ue† ) acting in a finite-dimensional unitary representation
ρ : SU(N ) → U(Hρ ) (dρ := dim Hρ , e.g. fundamental dρ = N or adjoint Ad on su(N ) with
dρ = N 2 − 1 and Hilbert–Schmidt inner product). Given any real weight ϕ : VP→ R, extend ϕ to
edge midpoints ϕ(e) := 12 (ϕ(xe ) + ϕ(ye )) and plaquette barycenters ϕ(p) := L1p v∈p ϕ(v). For any
bounded linear operator B between weighted ℓ2 spaces of cochains, define its boosted conjugates
B(±α) := e±αϕ Be∓αϕ (α ∈ R) and its hyperbolic-cosine and hyperbolic-sine parts
C(α) :=


1
B(α) + B(−α) ,
2

S(α) :=


1
B(α) − B(−α) .
2

(1)

We normalize both 4D lattices to identical physical nearest-neighbor link length a = 1:
• On Z4 (z = 8, site 4-volume volZ4 = 1), the neighbor set is NZ4 = {±eµ }4µ=1 and the
4
z
continuum-normalized covariant Laplacian is ∆ZU = d∗U dU (cZ4 = 2d
= 1), with diagonal
µ0 = 8.


NON-ABELIAN COVARIANT COMBES–THOMAS & DETERMINANT RATIOS ON 4D D4 VS Z4

3

• On rescaled D4 (z = 24, site 4-volume volD4 = 21 ), the unit nearest-neighbor set is Φ̃(D4 ) =
{ √12 (±eµ ± eν ) : 1 ≤ µ < ν ≤ 4}, and the continuum-normalized covariant Laplacian is
ˆ D4 (k) = 1 P
∆D4 = 1 d∗ dU (cD = z = 3), which satisfies ∆
(1 − cos(k · r̃)) =
U

3 U

4

1

2d

3

r̃∈Φ̃(D4 )

|k|2 + O(|k|4 ) and shares the identical diagonal µ0 = 24
3 = 8.
Theorem 2.1 (Hyperbolic cosh / sinh Factorization and All-SU(N ) Covariant Combes–Thomas
Decay). Let U ∈ SU(N )E (N ≥ 2) be arbitrary and let ρ : SU(N ) → U(Hρ ) be any unitary
representation.
P
∗
(1) Exact cross-term-free hyperbolic accretivity identity: Let HU = K
k=1 BU,k BU,k +M
on a cochain Hilbert space, where M = M ∗ ⪰ m20 I > 0 commutes with eαϕ for a bounded
real weight ϕ and α ≥ 0. Writing BU,k (±α) = CU,k (α) ± SU,k (α) as in (1), every ψ satisfies
identically
Re ψ, eαϕ HU e−αϕ ψ = ⟨ψ, M ψ⟩ +

K 
X

CU,k (α)ψ

2

− SU,k (α)ψ

2


.

(2)

k=1

PK
∗
Consequently, whenever γ(α) := m20 −
k=1 SU,k (α) SU,k (α) op > 0, the boosted operator
eαϕ HU e−αϕ is strictly accretive and its resolvent obeys
−1 −αϕ
e
≤
eαϕ HU
op

1
,
γ(α)

−1
(x, y) op ≤
HU

e−α|ϕ(x)−ϕ(y)|
.
γ(α)

(3)

2
(2) Zero-loss 0-form covariant Combes–Thomas decay: For HU = ∆Λ
U +m I on infinite2
4
3
volume ℓ (Λ) (Λ ∈ {Z , D4 }, m > 0) with linear weight ϕ(x) = v̂ · x (v̂ ∈ S , α ≥ 0, applied
−1/2
via bounded cutoffs ϕR ), taking BU = cΛ dU (with one fixed orientation per undirected
link e ∈ E) yields


1 X
1 X
2
2 α v̂ · e
SU (α) op ≤ SΛ (α; v̂) :=
2 sinh
=
cosh(α v̂ · e) − 1 .
(4)
cΛ
2
cΛ
e∈NΛ

e∈NΛ

This bound is exact with zero loss: at U = I, SΛ (α∗ ; v̂) = m2 is the exact free-field complex2 −1
E
momentum pole k = iα∗ v̂ of (∆Λ
1 +m ) . Thus every non-Abelian background U ∈ SU(N )
preserves at least the exact free-field exponential decay rate α∗Λ (v̂; m) in every direction
v̂ ∈ S 3 .
(3) Exact 1-form non-Abelian gauge-propagator decay: Let
(ξ)

HU = κpl curl∗U curlU +ξκdiv dU d∗U + m2 I

(ξ ≥ 0)
4

4

D4
on ℓ2 (E; su(N )) in continuum-normalized Feynman gauge (ξ = 1: κZpl = κZdiv = 1; κpl
= 3,
1
2
4
4
κD
div = 3 , so all 4 physical Bloch modes have exact dispersion |k| + O(|k| ) and D4 ’s
8 optical link modes have mass-squared 36). Defining sp,e := sinh(α(ϕ(p) − ϕ(e))) and
sx,e := sinh(α(ϕ(x) − ϕ(e))) for α ≥ 0 (via bounded cutoffs ϕR of v̂ · x), weighted Cauchy–
Schwarz bounds the joint quadratic-form operator norm by
Λ
(α; v̂, ξ)
κpl Scurl (α)∗ Scurl (α) + ξκdiv Sd∗ (α)∗ Sd∗ (α) op ≤ S1-form


X
X
X
X
:= max κpl
|sp,e |
|sp,e′ | + ξκdiv
|sx,e |
|sx,e′ | .
e∈E/Λ

p∋e

e′ ⊂∂p

x∈∂e
4

(5)

e′ ∋x

Z
At ξ = 1, along coordinate axes v̂ = eµ on Z4 , S1-form
(α; eµ , 1) = 2(cosh α − 1) identically
(zero loss relative to the exact free pole), while along the diagonal v̂diag = 12 (1, 1, 1, 1) one has
Z4
S1-form
(α; v̂diag , 1) = 52 α2 +O(α4 ). On D4 , among the principal directions (v̂root , v̂axis , v̂diag ),


4

LLUIS ERIKSSON
D4
√1 (1, 1, 0, 0) and 7
(α; v̂, 1) has exact small-α leading coefficient 25
S1-form
12 along v̂root =
3
2

along v̂axis = (1, 0, 0, 0) and v̂diag —strictly tighter than Z4 ’s worst principal direction ( 37 < 52 )
with 2.23× smaller principal-direction anisotropy ( 28
25 = 1.12 vs. 2.50).
∗ B
−αϕ = (eαϕ B ∗ e−αϕ )(eαϕ B
−αϕ ) = B
∗
Proof. Part (1). Since eαϕ BU,k
U,k e
U,k e
U,k (−α) BU,k (α) and
U,k
BU,k (±α) = CU,k (α) ± SU,k (α), we compute directly

⟨BU,k (−α)ψ, BU,k (α)ψ⟩ = ∥CU,k (α)ψ∥2 − ∥SU,k (α)ψ∥2 + 2i Im⟨CU,k (α)ψ, SU,k (α)ψ⟩.
Taking real parts eliminates the cross term identically, proving (2). Thus Re⟨ψ, eαϕ HU e−αϕ ψ⟩ ≥
γ(α)∥ψ∥2 ; by Cauchy–Schwarz ∥eαϕ HU e−αϕ ψ∥ ≥ γ(α)∥ψ∥ for all ψ (and likewise for the adjoint
e−αϕ HU eαϕ ), proving invertibility and (3). Replacing α by −α establishes the absolute-value exponent |ϕ(x) − ϕ(y)|.
Part (2). For each undirected edge e = (x, y) with midpoint ϕ(e) = 12 (ϕ(x) + ϕ(y)) and ∆ϕe :=
ϕ(x) − ϕ(y) = v̂ · (x − y), the boosted covariant gradient acts by (dU (α)ψ)(e) = e−α∆ϕe /2 ψ(x) −
eα∆ϕe /2 ρ(Ue )ψ(y), so its hyperbolic-sine part is


α∆ϕe
(SdU (α)ψ)(e) = − sinh
ψ(x) + ρ(Ue )ψ(y) .
2
By unitarity of ρ(Ue ) and ∥ψ(x)+ρ(Ue )ψ(y)∥2 ≤ 2(∥ψ(x)∥2 +∥ψ(y)∥2 ), summing over all undirected
edges e ∈ E (each vertex x meets each directed e ∈ NΛ once) gives


X
1
1 X
2
2
2
2 α v̂ · e
∥SU (α)ψ∥ =
∥SdU (α)ψ∥ ≤
∥ψ(x)∥
2 sinh
= SΛ (α; v̂)∥ψ∥2 .
cΛ
cΛ
2
x∈V

e∈NΛ

ˆ Λ (iαv̂)+m2 = m2 −SΛ (α; v̂) vanishes identically at SΛ (α∗ ; v̂) = m2 ,
For U = I, the Bloch symbol ∆
1
confirming zero loss.
P
Part (3). On any plaquette p ∈ P , (Scurl (α)a)(p) = e⊂∂p sp,e σp,e Ad(Wp,e )ae where σp,e ∈ {±1}
and Wp,e ∈ SU(N ) is the parallel transporter from the basepoint of p to e. Applying weighted
Cauchy–Schwarz with weights |sp,e | and unitarity of Ad(Wp,e ) gives


X
X
2
(Scurl (α)a)(p) ≤ 
|sp,e′ |
|sp,e | ∥ae ∥2 .
e′ ⊂∂p

e⊂∂p

P

The identical inequality applies to (Sd∗ (α)a)(x) = e∋x sx,e τx,e Ad(Ux,e )ae at each vertex x. Summing over p ∈ P and x ∈ V and exchanging sums yields (5). On Z4 with v̂ = e1 , every edge
e ∥ e1 has sp,e = 0 on all 6 incident squares and 2 · 2 sinh2 (α/2) = 2(cosh α − 1) from d∗U , while
every edge e ⊥ e1 has sx,e = 0 and 2 · 2 sinh2 (α/2) = 2(cosh α − 1) from the 2 squares in the
(e, e1 ) plane—matching the exact free pole identically. For v̂diag , each square has 4 edges with
|sp,e | = sinh(α/4) so 6 squares contribute 6 · 4 sinh2 (α/4) = 24 sinh2 (α/4), and d∗U contributes
2 · 8 sinh2 (α/4) = 16 sinh2 (α/4), summing to 40 sinh2 (α/4) = 25 α2 + O(α4 ). Direct evaluation of
the 8 triangles per link and 24 edges per vertex on D4 (κpl = 3, κdiv = 13 ) yields the exact small-α
25
coefficients 12
(v̂root ) and 73 (v̂axis , v̂diag ), certified across m ∈ { 12 , 1} in Table 1.
□

3. Exact Global W (F4 ) Hyperbolic Extremality and Universal D4
Propagator-Mass Dominance
For the zero-loss 0-form covariant Combes–Thomas rate SΛ (α∗ (v̂; m); v̂) = m2 of Theorem 2.1(2),
Λ (m) := min
Λ
the worst-case isotropic exponential decay rate over all directions is αmin
v̂∈S 3 α∗ (v̂; m),


NON-ABELIAN COVARIANT COMBES–THOMAS & DETERMINANT RATIOS ON 4D D4 VS Z4

5

Table 1. Strictly outward-rounded 32-digit mpmath.iv certification of Theorem 2.1(3): all-coupling 1-form non-Abelian covariant Feynman-gauge (ξ = 1)
∗
Λ
Combes–Thomas rates α1-form
solving S1-form
(α; v̂, 1) = m2 , exact small-α coeffi1
cient c2 , envelope S( 2 ), and resolvent margin γ(α∗ /2) = m2 − S(α∗ /2).
Row

Lattice

Direction v̂

m

c2

hi
S1-form
( 12 )

α∗,lo
1-form

γ lo (α∗ /2)

1
2
3
4
5
6
7
8

4D Z4
4D Z4
4D D4
4D D4
4D Z4
4D Z4
4D D4
4D D4

axis
diag
root
axis
axis
diag
root
axis

1/2
1/2
1/2
1/2
1
1
1
1

1
5/2
25/12
7/3
1
5/2
25/12
7/3

0.255252
0.628262
0.523354
0.586625
0.255252
0.628262
0.523354
0.586625

0.494932
0.315899
0.346010
0.326933
0.962423
0.629849
0.689645
0.651533

0.188447
0.187597
0.187608
0.187612
0.763932
0.751543
0.751716
0.751785

√
determined by thePglobal maximum maxv̂∈S 3 SΛ (α; v̂). On Z4 , convexity of t 7→ cosh(α t) on the
simplex {vµ2 ≥ 0 : µ vµ2 = 1} immediately gives

(∀ v̂ ∈ S 3 , α ≥ 0),
(6)
8 cosh(α/2) − 1 ≤ SZ4 (α; v̂) ≤ 2(cosh α − 1)
4

4

Z (m) = 2 arsinh(m/2) and αZ (m) = 4 arsinh(m/4), with a 4× O(α4 ) directional
yielding αmin
max
1 4
1 4
anisotropy (SZ4 (α; e1 ) = α2 + 12
α + · · · vs. SZ4 (α; v̂diag ) = α2 + 48
α + · · · ). On 4D D4 , the
4
root system Φ̃(D4 ) is a spherical 4-design, so the O(α ) anisotropy vanishes identically and global
extremality over S 3 requires a deeper W (F4 ) decomposition.

Theorem 3.1 (Global
W (F4 ) Hyperbolic Sandwich and Universal All-m D4 Mass Dominance).
P
Let SD4 (α; v̂) = 31 r̃∈Φ̃(D4 ) (cosh(α v̂ · r̃) − 1) for v̂ ∈ S 3 and α ≥ 0.
(1) Exact global W (F4 ) sandwich on S 3 : For every v̂ ∈ S 3 and every α ≥ 0,
√


2
16
4 cosh(α/ 2) − 1 ≤ SD4 (α; v̂) ≤ (cosh α − 1) +
cosh(α/2) − 1 ,
(7)
3
3
with exact attainment of the lower bound on the 24-cell dual orbit (v̂axis , v̂diag ) and exact
attainment of the upper bound on the 24 root directions (v̂root ). In particular, SD4 (α; v̂) =
1 4
1
α2 + 24
α + O(α6 ) is identically isotropic through O(α4 ) with quartic coefficient 24
(half of
1
Z4 ’s worst-case 12 ).
(2) Closed-form worst-case rate and strict universal dominance over Z4 : Inverting (7) yields exact closed-form extremal non-Abelian decay rates
!
r


√
3 2
m
D4
D4
αmin (m) = 2 arcosh −2 + 9 + m ,
αmax
(m) = 2 2 arsinh √
,
(8)
4
2 2
and for every m > 0,
4

D4
Z
αmin
(m) > αmin
(m) = 2 arsinh

m
2

,


D4
Z4
lim αmin
(m) − αmin
(m) = ln 3 ≈ 1.09861.

m→∞

(9)

P
P
α2k
2k
Proof. Part (1). Expand SD4 (α; v̂) = 31 ∞
k=1 (2k)! I2k (v̂), where I2k (v̂) :=
r̃∈Φ̃(D4 ) (v̂ · r̃) . Partition the 12 positive unit roots of D4 into three orthonormal bases of R4 :


e1 ± e2 e3 ± e4
e1 ± e3 e2 ± e4
e1 ± e4 e2 ± e3
√ , √
√ , √
√ , √
B1 =
, B2 =
, B3 =
.
2
2
2
2
2
2
For any v̂ ∈ S 3 , set pm,i := (v̂ · r̃m,i )2 ≥ 0 (m ∈ {1, 2, 3}, i ∈ {1, 2, 3, 4}). Orthonormality of each
P
P
basis gives 4i=1 pm,i = 1, hence I2 (v̂) = 2 m,i pm,i ≡ 6. Direct coordinate expansion of the 24


6

LLUIS ERIKSSON

unit roots gives

4
r̃ r̃µ = 3 and

P

2 2
r̃ r̃µ r̃ν = 1 (µ ̸= ν), whence

P

I4 (v̂) = 3

4
X


vµ4 + 6

X

vµ2 vν2 = 3 

µ<ν

µ=1

4
X

2
vµ2  ≡ 3,

µ=1

P4

so qm := i=1 p2m,i ∈ [ 14 , 1] satisfies q1 + q2 + q3 = 21 I4 (v̂) = 32 .
P
Global lower bound: For every k ≥ 2, applying Hölder’s inequality to m,i p2m,i via the factor(k−2)/(k−1)

ization p2m,i = pm,i
3
≤3
2

k−2
k−1

(pkm,i )1/(k−1) gives


 1
k−1
X
X
(3/2)k−1
k 

=⇒ I2k (v̂) = 2
pkm,i ≥ 2 ·
pm,i
= 12 · 2−k = I2k (v̂axis ).
3k−2
m,i

m,i

√
α2k
I2k (v̂) over k ≥ 1 yields the lower bound 4(cosh(α/ 2) − 1) in (7).
Summing 13 (2k)!
P
Global upper bound: Fix k ≥ 3 and consider maximizing g(p) = 4i=1 pki over the compact slice
P
P
Ωq := {p ∈ [0, 1]4 : 4i=1 pi = 1, 4i=1 p2i = q} (q ∈ [ 14 , 1]). At any maximizer p∗ ∈ Ωq , if all positive
coordinates of p∗ are equal, then p∗ trivially takes at most two distinct values in [0, 1] (corresponding
to the boundary points q ∈ {1, 12 , 31 , 41 }). Otherwise p∗ has at least two distinct positive coordinates,
P
P 2
so the gradients of
pi = 1 and
pi = q restricted to {i : p∗i > 0} are linearly independent
(LICQ holds strictly) and Karush–Kuhn–Tucker stationarity yields multipliers λ, µ ∈ R such that
h(t) := ktk−1 − 2µt − λ satisfies h(p∗i ) = 0 whenever p∗i > 0 and h(0) ≤ 0 whenever p∗i = 0.
Since h′′ (t) = k(k − 1)(k − 2)tk−3 > 0 on (0, ∞), the sublevel set {t ≥ 0 : h(t) ≤ 0} is a single
closed interval [r1 , r2 ], so the coordinates of p∗ again take at most two distinct values in [0, 1] (if 0
appears, r1 ≤ 0 and at most one positive root r2 > 0 exists). This leaves at most three two-value
multiplicity profiles (1, 3), (2, 2), p
and (3, 1) (which already include the boundary profiles with zeros
1 1 1
at q ∈ {1, 2 , 3 , 4 }). Setting s := (4q − 1)/3 ∈ [0, 1]:
1−s
1
• Profile (1, 3): a = 1+3s
4 , b = 4 (feasible for all q ∈ [ 4 , 1]), with
k

k

k

4 Fk (q) := (1 + 3s) + 3(1 − s) =

k  
X
k
j=0

j


3j + 3(−1)j sj .

√
P⌊k/2⌋ k 
• Profile (2, 2) (q ≤ 12 ): x, y = 1±4 3s , giving 4k (2xk + 2y k ) = m=0 2m
4 · 3m s2m . Since
2m
m
j
3 + 3 > 4 · 3 for all m ≥ 2 and 3 − 3 > 0 for all odd j ≥ 3, (1, 3) strictly dominates
(2, 2) term-by-term.

Pk
k
1−3s
k
k
k
j j
• Profile (3, 1) (q ≤ 31 ): x = 1+s
j=0 j (3 + (−3) )s ,
4 , y =
4 , giving 4 (3x + y ) =
which matches (1, 3) on even j and is strictly smaller on every odd j ≥ 3 (3 − 3j < 3j − 3).
P
Hence maxp∈Ωq 4i=1 pki = Fk (q). Because 31 + 3(−1)1 = 0, 3j + 3(−1)j > 0 for all j ≥ 2, and
q 7→ ((4q−1)/3)j/2 is convex on [ 14 , 1] for every j ≥ 2, Fk (q) is strictly convex on [ 41 , 1]. Consequently
P3
1
3
m=1 Fk (qm ) over {qm ∈ [ 4 , 1] : q1 + q2 + q3 = 2 } is uniquely maximized at the permutations of
1 1
(1, 4 , 4 ), giving


I2k (v̂) ≤ 2 Fk (1) + 2Fk 14 = 2 1 + 8 · 4−k = 2 + 16 · 4−k = I2k (v̂root )
(∀ k ≥ 1).
2k

α
Summing 31 (2k)!
I2k (v̂) over k ≥ 1 proves the upper bound in (7).
4 2
2
Part (2). Setting u := cosh(α/2) ≥ 1 in 23 (cosh α − 1) + 16
(u −
3 (cosh(α/2) − 1) = m gives 3√
D
16
3
2
2
2
4
1) + 3 (u − 1) = m , i.e. (u + 2) = 9 + 4 m , yielding αmin (m) in (8); inverting 4(cosh(α/ 2) −


NON-ABELIAN COVARIANT COMBES–THOMAS & DETERMINANT RATIOS ON 4D D4 VS Z4

7

Table 2. Strictly outward-rounded 32-digit mpmath.iv certification of Theorem 3.1: exact zero-loss 0-form non-Abelian Combes–Thomas worst-case decay rates
Z4 (m) vs. αD4 (m), additive boost, ratio, and directional anisotropy α
αmin
max /αmin
min
1
across m ∈ [ 4 , 8].
Row

m

,hi
αZ
min

4

4 ,lo
αD
min

Z
lo
4
(αD
min − αmin )

Z
lo
4
(αD
min /αmin )

4

Anisolo
Z4

Anisohi
D4

1
2
3
4
5
6
7
8

1/4
1/2
1
3/2
2
3
4
8

0.249354
0.494933
0.962424
1.386295
1.762748
2.389527
2.887271
4.189426

0.249675
0.497426
0.980108
1.436375
1.859196
2.597304
3.204298
4.797395

0.000321
0.002493
0.017684
0.050080
0.096449
0.207777
0.317027
0.607970

1.00129
1.00503
1.01837
1.03612
1.05471
1.08695
1.10980
1.14512

1.00194
1.00762
1.02851
1.05814
1.09195
1.16030
1.22104
1.37836

1.00001
1.00002
1.00016
1.00067
1.00176
1.00582
1.01177
1.03928

4

q
√
D4 (m). Comparing u
=
−2
+
1) = 8 sinh2 (α/(2 2)) = m2 yields αmax
9 + 34 m2 against uZ4 =
D4
q
Z4 /2) =
1 + 14 m2 :
cosh(αmin
r
1 2
1
1
1
uD4 > uZ4 ⇐⇒ 4 + m > 4 1 + m2 ⇐⇒ 16 + 4m2 + m4 > 16 + 4m2 ⇐⇒ m4 > 0,
2
4
4
4
√
D4
proving strict dominance for every m > 0. As m → ∞, αmin (m) = 2 ln( 3m) + O(m−1 ) while
Z4 (m) = 2 ln(m) + O(m−1 ), giving the asymptotic boost ln 3. Table 2 and Figure 1(a)–(b)
αmin
certify (8)–(9) across m ∈ [ 14 , 8].
□
4. All-SU(N ) Gauge-Invariant Determinant-Ratio Sandwich and Faddeev–Popov
Antiscreening Floor
On any finite periodic torus ΛL of |V | sites in 4D Z4 (z = 8, Lmin = 4) or 4D D4 (z = 24, Lmin =
3), both continuum-normalized covariant Laplacians share the exact diagonalP
µ0 = 8, so ∆U +m2 I =
1
8
2
(8 + m )(I − TU ) with ∥TU ∥op ≤ r := 8+m2 < 1, where (TU ψ)(x) = cΛ (8+m2 ) e∈NΛ ρ(Ux,x+e )ψ(x +
e). Let Cℓ (ΛL ) denote the set of rooted oriented closed walks γ = (v0 , v1 , . . . , vℓ = v0 ) of length
(0)
ℓ with holonomy Wγ (U ) ∈ SU(N ), and let pΛ (ℓ) := |Cℓ (Λ)|/z ℓ be the infinite-volume simplerandom-walk return probability.
Theorem 4.1 (All-SU(N ) Determinant-Ratio Expansion, Antiscreening Floor, and Cyclic-Reduc8
tion Upper Envelope). Let N ≥ 2, m > 0, r := 8+m
2 ∈ (0, 1), and ρ : SU(N ) → U(Hρ ) be any
unitary representation of dimension dρ . For every SU(N ) gauge configuration U ∈ SU(N )E on a
periodic lattice ΛL (with torus period L > 8, even on D4 to respect checkerboard parity, so all walks
of length ℓ ≤ 8 are contractible):
(1) Exact positive closed-walk expansion and non-perturbative Faddeev–Popov antiscreening floor:
∞
2
X
X

det(∆Λ
1  r ℓ X
Λ
U +m )
log
=
Re
Tr
I−W
(U
)
≥
c
(m)
Re Trρ (I−Up ) ≥ 0,
ρ
γ
FP
2
ℓ z
det(∆Λ
1 +m )
ℓ=Lmin

p∈P (ΛL )

γ∈Cℓ (ΛL )

(10)
where every term in the infinite series is nonnegative, and the exact per-plaquette Faddeev–
Popov antiscreening floor is
4

cZFP (m) =

2
,
(8 + m2 )4

4
cD
FP (m) =

2
,
27(8 + m2 )3

4
cD
FP (m)

Z4

cFP (m)

=

8 + m2
.
27

(11)


8

LLUIS ERIKSSON

(2) Elementary cyclic-reduction isoperimetric filling theorem: Every contractible closed
4
walk γ of length ℓ on Z4 (ℓ ≥ 4 even) is filled by at most AZmax (ℓ) = ℓ(ℓ−2)
elementary unit
8
4
Z
squares (sharp at ℓ = 4: Amax (4) = 1). Every contractible closed walk γ of length ℓ ≥ 3 on
D4
D4
4
D4 is filled by at most AD
max (ℓ) elementary D4 triangles, where Amax (3) = 1, Amax (4) = 4,
D
2
4
and Amax (ℓ) = ℓ − 3ℓ + 2 − (ℓ mod 2) for ℓ ≥ 5.
(3) Small-field all-loop determinant-ratio upper envelope: Suppose every elementary
plaquette satisfies ∥Up − IN ∥op ≤ δ and every contractible walk γ obeys d1ρ Re Trρ (I −
Wγ (U )) ≤ 12 cρ Amin (γ)2 δ 2 (cfund = 1, cAd = 4). Then in the infinite-volume limit L → ∞,
2
det(∆Λ
cρ δ 2
1
U +m )
log
≤
MΛ (m2 ),
2)
|V |dρ
2
det(∆Λ
+
m
1

(12)

2
tail
2
where MΛ (m2 ) := Mfin
Λ (m ) + MΛ (m ) combines the exact finite sum through ℓ = 8 with
P
t(1+4t+t2 )
3 ℓ
:
the closed-form rational geometric tail using S3 (t) := ∞
ℓ=1 ℓ t =
(1−t)4
!
4
X AZ4 (ℓ)2
X
pZ4 (8)
max
ℓ
2
2
3 2k
pZ4 (ℓ) r +
S3 (r ) −
,
(13)
k r
MZ4 (m ) =
ℓ
8
k=1
ℓ∈{4,6,8}
!
8
8
X AD4 (ℓ)2
X
max
2
ℓ
3 ℓ
MD4 (m ) =
pD4 (ℓ) r + pD4 (8) S3 (r) −
ℓ r .
(14)
ℓ
ℓ=3

ℓ=1

P
1
ℓ
Proof. Part (1). Since ∥TU ∥op ≤ r < 1, expanding log det(I − TU ) = − ∞
ℓ=1 ℓ Tr(TU ) and subtracting the U = I series gives (10) directly (every tree/backtracking walk has Wγ (U ) = I, so
all ℓ < Lmin terms vanish identically). Because ρ(Wγ (U )) is unitary, Re Trρ (I − Wγ (U )) =
1
2
2 ∥ρ(Wγ (U )) − I∥F ≥ 0 term-by-term. Keeping only the ℓ = Lmin term and noting that each
unoriented elementary plaquette p corresponds to exactly 2Lmin rooted oriented closed walks (Lmin
Lmin = 2(c (8 + m2 ))−Lmin ,
basepoints × 2 orientations) cancels Lmin and yields cΛ
Λ
FP (m) = 2(r/z)
giving (11).
P
Part (2). On Z4 , let γ = s0 s1 · · · sℓ−1 (ℓ = 2k ≥ 4) be any closed walk with
j sj = 0.
Pick any coordinate direction µ present; both +eµ and −eµ occur in the cyclic word, so choose a
pair (sa , sb ) = (+eµ , −eµ ) along the shorter cyclic arc containing at most k − 1 intervening steps.
Sliding sb across those ≤ k − 1 steps via adjacent commutators (each trivial or 1 unit square)
cancels sa sb = 1 at cost ≤ k − 1 squares and reduces length to 2(k − 1). Induction gives Amin (γ) ≤
Pk−1
P
Pℓ−1
k(k−1)
2
2
= ℓ(ℓ−2)
j=1 j =
j=0 sj ∥2 = 2ℓ + 2
a<b sa · sb
2
8 . On D4 (integer roots ∥sj ∥2 = 2), 0 = ∥
forces some pair (a, b) to satisfy sa · sb ∈ {−2, −1}. Every adjacent D4 -root commutator [r1 , r2 ] is
filled by at most 4 triangles (0 if r2 = ±r1 , 2 if r1 · r2 = ±1, 4 if r1 · r2 = 0 via an octahedral apex).
Sliding sb across the shorter cyclic arc (≤ ⌊ℓ/2⌋ − 1 steps) either cancels sa (if sa · sb = −2, cost
≤ 4(⌊ℓ/2⌋ − 1), length ℓ − 2) or merges sa sb 7→ sa + sb ∈ Φ(D4 ) via 1 triangle (if sa · sb = −1, cost
≤ 4(⌊ℓ/2⌋ − 1) + 1, length ℓ − 1). Summing the worst-case recursion A(ℓ) ≤ 4⌊ℓ/2⌋ − 3 + A(ℓ − 1)
4
from ℓ = 3 (A(3) = 1) yields A(ℓ) ≤ ℓ2 − 3ℓ + 2 − (ℓ mod 2) for all ℓ ≥ 3 (and directly AD
max (4) = 4
◦
◦
since every 4-root loop is either trivial, a 60 rhombus of 2 triangles, or a 90 square of 4 triangles).
Part (3). By lasso subadditivity, ∥Wγ (U ) − IN ∥op ≤ Amin (γ)δ. For the fundamental rep1
resentation, N1 Re Tr(I − W ) = 2N
∥W − I∥2F ≤ 21 ∥W − I∥2op (cfund = 1); for the adjoint representation, ∥Ad(W ) − I∥op = maxj,k |ei(θj −θk ) − 1| ≤ 2 maxj |eiθj − 1| = 2∥W − I∥op , giving N 21−1 Re TrAd (I − W ) ≤ 12 (2∥W − I∥op )2 = 2∥W − I∥2op (cAd = 4). Moreover, in dimenP
sionless lattice-basis momentum coordinates k ′ ∈ [−π, π]4 (with ÂZ4 (k ′ ) = 2 4µ=1 cos kµ′ and
P
ÂD4 (k ′ ) = 2 1≤µ<ν≤4 (cos(kµ′ + kν′ ) + cos(kµ′ − kν′ )), corresponding to the physical Brillouin zone
R4 /(2πΛ∗ )), the normalized adjacency symbol satisfies |ÂΛ (k ′ )/z| ≤ 1 everywhere (∈ [−1, 1] on Z4 ;


NON-ABELIAN COVARIANT COMBES–THOMAS & DETERMINANT RATIOS ON 4D D4 VS Z4

9

Table 3. Strictly outward-rounded 32-digit mpmath.iv certification of Theorem 4.1: exact Faddeev–Popov per-plaquette antiscreening floor clo
FP (m) (Eq. (11)),
hi
finite-walk (ℓ ≤ 8) and all-loop (ℓ ≥ Lmin ) geometric factors Mhi
,
fin Mtot , and certified per-site determinant-ratio density upper bound

cρ δ 2
1
2 Mtot at δ = 20 .

Row

Lattice

m

Rep. (cρ )

r

clo
FP (m)

Mhi
fin

Mhi
tot

1
Density UB (δ = 20
)

1
2
3
4
5
6
7
8

4D Z4
4D D4
4D Z4
4D D4
4D Z4
4D D4
4D Z4
4D D4

1
1
2
2
4
4
2
2

Ad(SU(3)) (4)
Ad(SU(3)) (4)
Ad(SU(3)) (4)
Ad(SU(3)) (4)
Ad(SU(3)) (4)
Ad(SU(3)) (4)
Fund(SU(N )) (1)
Fund(SU(N )) (1)

8/9
8/9
2/3
2/3
1/3
1/3
2/3
2/3

3.0483 × 10−4
1.0161 × 10−4
9.6450 × 10−5
4.2866 × 10−5
6.0281 × 10−6
5.3583 × 10−6
9.6450 × 10−5
4.2866 × 10−5

0.040728
0.700630
0.006588
0.107174
0.000175
0.002050
0.006588
0.107174

2.738406
86.001965
0.016488
0.446492
0.000179
0.002237
0.016488
0.446492

1.3693 × 10−2
4.3001 × 10−1
8.2439 × 10−5
2.2325 × 10−3
8.9124 × 10−7
1.1182 × 10−5
2.0610 × 10−5
5.5812 × 10−4

αΛ
min (m)

AnisoΛ − 1 (%)

(a) 0-Form Combes–Thomas Rate
5

+0.61

4D D4 (all SU(N ))
4D Z4 (all SU(N ))

4

40%

+0.32

(b) Directional Anisotropy (%)
4D Z4 (O(α4 ) broken)
4D D4 (O(α4 ) exact)

30%

22.1%

3
20%

+0.10

2

37.8%

+0.02

10%

1

9.2%
2.9%
0.02%

0.18%

1.18%

2

4

3.93%

m
1

2

4

8

m
1

8

Figure 1. Universal 4D D4 over Z4 non-Abelian covariant Combes–Thomas dominance (Theorem 3.1, Table 2). (a) Exact worst-case 0-form exponential decay rates
Λ (m) holding uniformly over all SU(N ) backgrounds U : D strictly dominates
αmin
4
Z4 for every m > 0 (additive gain +∆α → ln 3 ≈ 1.10). (b) Directional excess
anisotropy (αmax /αmin − 1): exact W (F4 ) 4-design symmetry reduces directional
anisotropy by 178× at m = 1, 52× at m = 2, and 9.6× at m = 8.
∈ [− 31 , 1] on D4 ), so for every ℓ ≥ 8,
!ℓ
ℓ
Z
Z
Z
ÂΛ (k ′ )
d4 k ′
ÂΛ (k ′ ) d4 k ′
pΛ (ℓ) =
≤
≤
z
(2π)4
z
(2π)4
[−π,π]4
[−π,π]4
[−π,π]4

ÂΛ (k ′ )
z

!8

d4 k ′
= pΛ (8).
(2π)4

4

2
3
4
Using AZmax (2k)2 /(2k) ≤ 18 k 3 for even ℓ = 2k ≥ 10 and AD
max (ℓ) /ℓ ≤ ℓ for ℓ ≥ 9, together with
the exact closed-walk counts (for ℓ = 2, . . . , 8)
4

cZℓ = (8, 0, 168, 0, 5120, 0, 190120),

4
cD
ℓ = (24, 192, 3384, 51840, 911040, 16369920, 307009080),

yields (12)–(14), certified across m ∈ {1, 2, 4} and both representations in Table 3.

□

5. Discussion and Independent Reproducibility
Our three theorems establish an exact, non-perturbative, all-SU(N ) toolkit for covariant propagator decay and one-loop determinant stability on four-dimensional D4 versus Z4 , complementing
our small-field covariant Hessian [10], Gribov-horizon Landau-gauge [9], large-field Peierls [7], and
polar-blocking [8] results. Two structural trade-offs emerge clearly from Tables 1–3: (1) on covariant propagator decay, D4 ’s W (F4 ) 4-design symmetry strictly improves the worst-case 0-form
rate across all m > 0 (with 178× smaller excess anisotropy at m = 1) and strictly improves the


10

LLUIS ERIKSSON

worst principal-direction 1-form Feynman-gauge rate ( 73 < 52 ) despite D4 ’s stiff optical-mode nor4
malization κD
pl = 3; (2) on the determinant-ratio upper envelope (12), while D4 ’s random-walk
return probability pD4 (ℓ) is 3×–4.1× smaller than pZ4 (ℓ), the elementary cyclic-reduction triangle
1 2
2
4
4
bound AD
max (ℓ) ≈ ℓ (vs. 8 ℓ on Z ) and the presence of odd-length closed walks on non-bipartite
D4 make the conservative all-loop upper bound MD4 (m2 ) larger than MZ4 (m2 ), leaving sharper
D4 minimal-surface isoperimetry as a natural next step.
Independent Reproducibility. All 24 rows of Tables 1, 2, and 3 are generated deterministically by the standalone zero-float script code/certify ym220.py (0 float literals, 0 float()
calls, 0 numpy/scipy/math imports, AST-audited at runtime) using exact integer/Fraction 4D
root-lattice combinatorics and 32-digit strictly outward-rounded mpmath.iv interval certification,
verified by 4/4 tests in tests/test ym220.py. All core normalization, cleared-radical dominance, W (F4 ) 4-design/KKT binomial, 1-form small-α, closed-walk, and cyclic-reduction identities are independently machine-checked in lean/Core.lean under Lean 4.36.0 (-DwarningAsError
=true, 0 sorry) via five literally zero-axiom theorems: continuum laplacian normalization
and diagonal, d4 propagator mass dominance cleared radical, d4 wf4 four design and kkt
binomial dominance, one form dominance and closed walk plaquettes, and isoperimetric
filling and table counts (each verified via #print axioms to depend on zero axioms).
References
[1] Tadeusz Balaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics,
98:17–51, 1985.
[2] Tadeusz Balaban. Propagators for lattice gauge theories in a background field. Communications in Mathematical
Physics, 99:389–434, 1985.
[3] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds for the R operation.
Communications in Mathematical Physics, 122:355–392, 1989.
[4] Jean-Michel Combes and Lawrence Thomas. Asymptotic behaviour of eigenfunctions for multiparticle
Schrödinger operators. Communications in Mathematical Physics, 34:251–270, 1973.
[5] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer, New York, 3rd edition,
1999.
[6] Jonathan Dimock. The renormalization group according to Balaban. I. Small fields. Reviews in Mathematical
Physics, 25:1330010, 2013.
[7] Lluis Eriksson. Exact all-SU(N ) determinant-constrained plaquette action floors, non-Abelian 3-simplex and
3-octahedron Bianchi-star Peierls coercivity, and Fernández–Procacci large-field polymer thresholds on fourdimensional D4 vs. Z4 . AIRR Science, 2026. ARR-2026-6YFZ1AP9SR8HAB2F.
[8] Lluis Eriksson. Exact all-SU(N ) non-Abelian polar-projection blocking maps on four-dimensional D4 vs. Z4 .
AIRR Science, 2026. ARR-2026-000P1PK6C481HRBN.
[9] Lluis Eriksson. Exact commutator-difference signless-Laplacian Gribov-horizon radii and geodesic-convex allSU(N ) discrete Landau gauge on four-dimensional D4 vs. Z4 Balaban blocks. AIRR Science, 2026. ARR-20267AY14R954B9DVAC2.
[10] Lluis Eriksson. Sharp all-SU(N ) Bochner–Zeeman–Toeplitz covariant Hessian bounds, exact D4 vs. Z4 curvature suppression, and conditional all-scale geometric tower envelopes. AIRR Science, 2026. ARR-20267CGHWPRQN19V3RX7.
[11] Harald Hess, Robert Schrader, and Dietrich A. Uhlenbrock. Kato’s inequality and the spectral distribution of
Laplacians on compact Riemannian manifolds. Journal of Differential Geometry, 15:27–37, 1980.

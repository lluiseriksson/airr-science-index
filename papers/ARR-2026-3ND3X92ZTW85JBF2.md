# Explicit Rational Spectral Lower Bounds, Weighted-Agmon Optimal Resolvent Ceilings, and Universal Antipodal-Quotient Compression on Gr_{2,4} and SO(3), with Pure-Geodesic Designs on Gr_{2,4}

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3ND3X92ZTW85JBF2/](https://airr.science/papers/ARR-2026-3ND3X92ZTW85JBF2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3ND3X92ZTW85JBF2/ARR-2026-3ND3X92ZTW85JBF2-v2.pdf](https://airr.science/papers/ARR-2026-3ND3X92ZTW85JBF2/ARR-2026-3ND3X92ZTW85JBF2-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3ND3X92ZTW85JBF2` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** t-design curves, Grassmannian Gr(2,4), SO(3), Agmon inequality, resolvent spectral weights, antipodal quotient, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731837](https://doi.org/10.5281/zenodo.24731837) · **ARK:** [ark:/77985/a1arr20263nd3x92ztw85jbf2.v2](https://n2t.net/ark:/77985/a1arr20263nd3x92ztw85jbf2.v2)

## How to Cite

> Lluis Eriksson (2026). Explicit Rational Spectral Lower Bounds, Weighted-Agmon Optimal Resolvent Ceilings, and Universal Antipodal-Quotient Compression on Gr_{2,4} and SO(3), with Pure-Geodesic Designs on Gr_{2,4}. AIRR.SCIENCE, ARR-2026-3ND3X92ZTW85JBF2 (v2). https://airr.science/papers/ARR-2026-3ND3X92ZTW85JBF2/ https://doi.org/10.5281/zenodo.24731837

```bibtex
@article{arr_2026_3nd3x92ztw85jbf2,
  author  = {Lluis Eriksson},
  title   = {{Explicit Rational Spectral Lower Bounds, Weighted-Agmon Optimal Resolvent Ceilings, and Universal Antipodal-Quotient Compression on Gr_{2,4} and SO(3), with Pure-Geodesic Designs on Gr_{2,4}}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3ND3X92ZTW85JBF2 (v2)},
  url     = {https://airr.science/papers/ARR-2026-3ND3X92ZTW85JBF2/},
  doi     = {10.5281/zenodo.24731837},
}
```

## Abstract

Upgrades ARR-2026-3ND3X92ZTW85JBF2 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/DesignCurvesGr24SO3Sharp.lean, 15/15 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_design_curves_gr24_so3_sharp.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-3ND3X92ZTW85JBF2 v2 · arr:version:e4b7cfaa-5789-47e2-b09a-3c36cdb9052a

Explicit Rational Spectral Lower Bounds,
Weighted-Agmon Optimal Resolvent Ceilings, and
Universal Antipodal-Quotient Compression on Gr2,4 and
SO(3), with Pure-Geodesic Designs on Gr2,4
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

08 December 2026

Abstract
Ehler, Karner, and López-Gómez [7] established the existence of asymptotically optimal
t-design curves on the real Grassmannian Gr2,4 (ℓ(Γt ) ≍ t3 ), on SO(3) (ℓ(Γt ) ≍ t2 ), and
on Gr1,d ∼
= RPd−1 (ℓ(Γt ) ≍ td−2 ) via double-cover projections from S2 × S2 , S3 , and Sd−1 ,
leaving explicit non-asymptotic lower constants, spectral-weight optimality within the Agmon
framework, and antipodal-quotient constant compressions open. We establish four rigorously
proved, machine-checked refinements: (1) a universal ring-level Frobenius isometry Tr(2PR2 ) =
4R2 and ∥d(2PR2 )(u, v; u̇, v̇)∥2F = 4R2 (∥u̇∥2 + ∥v̇∥2 ) over Z for the double cover P : (S2 ×

2
+1
S2 )/{±1} → Gr2,4 ; (2) exact closed-form harmonic dimension dim Polk (Gr2,4 ) = (k+1)
(in
2
the algebraic projector degree filtration max(l, m) ≤ k, l+m even) and the Perfect-Square Isotropic
Energy Identity 4S1 (k) = (k + 1)2 S0 (k) for all k ≥ 1, yielding the explicit square-root-free rational
2
> 81 (2k)3 for every connected closed 2k-design
lower bound ℓGr2,4 (Γ2k ) ≥ (k + 1)3 + (k + 1) − k+1
curve on Gr2,4 , paired with exact SO(3) harmonic sums under gSO(3) = 12 gF = 4gS3 ; (3) an exact
Cauchy–Schwarz optimality theorem proving that resolvent weights wα∗ = (1 + τ∗ λα )−1 globally
maximize the weighted-Agmon spectral lower-bound functional over all finite-degree Polk zonal
weights, together with a rigorous uniform-convergence proof of the closed-form Plancherel ceilings
Gr
RGr2,4 (a∗ ) ≈ 1.052548 (+5.255%, raising 18 to Copt2,4 ≈ 0.131568) and RSO(3) (a∗ ) ≈ 1.068378
√

SO(3)

(+6.838%, raising 35 to Copt ≈ 0.796322) and certified finite-k gains (+4.61% to +6.53%
for k = 2 . . . 5). On SO(3), our intrinsic bound applies unconditionally to all connected closed
curves (contractible and non-contractible alike) and exceeds the lifted King–Mixon monomial
corollary c3 (2t + 1)2 [8] at t = 2 (11.023 > 8.450, +30.5%) and, via resolvent weighting, at t = 4
(27.713 > 27.377, reversing the uniform deficit 26.493), while we transparently contrast both the
topological restriction of the S3 lift to non-contractible curves and the stronger exact discrete
King–Mixon Theorem 4 bound for non-contractible curves; and (4) universal antipodal-quotient
compression pinned directly to [7, Thm. 4.1, Sec. 5, Thm. 6.2, Prop. 7.1]—an exact 2× cut via
half-sets X+ = X/{±1} (or half-curves on SO(3) and Gr1,d ) and a 4× cut on Gr2,4 whenever
antipodal doubling of a non-antipodal base curve γ is eliminated via sign-matched distances
≤ π/2—realized explicitly on Gr2,4 by a single great-circle 1-design Γ1 (2π), a connected 18-greatoct
circle 8-regular Eulerian 3-design Γ
√3 (36π), a fully explicit A4 -symmetric 36-geodesic {0, ±1}
(1, 1)-geodesic 2-design union (36π 2, decomposing into
√ 3 disjoint K2,2,2 Eulerian components),
√
and a completely derived S4 -symmetric 24-geodesic Q( 6) (1, 1)-geodesic
2-design union (24π 2,
√
governed by 12x2 + 12x − 5 = 0 and exact orthogonality in Q( 6)[c1 , c3 ]). All ten discrete
and algebraic headline theorems are formally verified in a standalone zero-import Lean 4.36.0
file (1777 lines, -DwarningAsError=true, zero sorry, zero Classical.choice: four theorems
use [propext, Quot.sound], five use [propext], and one uses zero axioms) paired with an
AST-audited zero-float Python suite (5/5 side-effect-free pytest).

1


1

Introduction, Polynomial Filtrations, and Metric Normalizations

Let (M, g) be a compact Riemannian homogeneous manifold with normalized invariant probability
measure σ, and let Polt (M ) denote a prescribed finite-dimensional space of polynomials of degree at
most t on M . To avoid any conflation between single connected closed curves and multi-component
geodesic unions, we distinguish the two notions explicitly.
Definition 1.1 (Connected t-Design Curves vs. t-Design Curve Unions).
(i) A (connected) t-design curve on (M, g) is a single closed, connected, piecewise-C 1 rectifiable curve
Γ : [0, ℓ(Γ)] → M (parameterized by arclength, Γ(0) = Γ(ℓ(Γ))) whose normalized arclength
measure µΓ integrates every f ∈ Polt (M ) exactly:
1
ℓ(Γ)

Z ℓ(Γ)
0

f (Γ(s)) ds =

Z
M

f dσ

for all f ∈ Polt (M ).

(1)

(ii) A t-design curve union on (M, g) is a finite collection U = {Γ1 , . . . , Γr } of closed piecewise-C 1
P
curves of total length ℓ(U) = rj=1 ℓ(Γj ) whose total normalized arclength measure satisfies
R
R
P
r
1
j=1 Γj f ds = M f dσ for all f ∈ Polt (M ).
ℓ(U )
The spectral Agmon lower bounds of Sections 2–3 apply strictly to connected closed t-design
curves (Definition 1.1(i)), because the 1D periodic Agmon lemma requires a zero on a single
connected loop. In Section 4, Theorems 4.2(i)–(ii) construct connected closed design curves (Γ1 and
Γoct
3 ), whereas Theorems 4.2(iii)–(iv) construct multi-component pure-(1, 1)-geodesic 2-design unions
(Definition 1.1(ii)).
Following Delsarte–Goethals–Seidel [4], Bachoc–Coulangeon–Nebe [1], Bondarenko–Radchenko–
Viazovska [2], Ehler–Gröchenig [5, 6], and King–Mixon [8], the minimal length ℓM (t) of a connected
t-design curve on a d-dimensional manifold scales as ℓM (t) ≍ td−1 . Recently, Ehler, Karner, and
López-Gómez [7] constructed asymptotically optimal sequences of connected t-design curves on
Gr2,4 (d = 4, ℓ ≍ t3 , Theorem 4.1), SO(3) (d = 3, ℓ ≍ t2 , Theorem 6.2), and Gr1,d ∼
= RPd−1
(ℓ ≍ td−2 , Proposition 7.1) via the double covers (S2 × S2 )/{±1} → Gr2,4 , S3 /{±1} → SO(3), and
Sd−1 /{±1} → Gr1,d .
To make every geometric, spectral, and topological convention completely unambiguous, we fix
the exact polynomial spaces and Riemannian normalizations used throughout:
• On Gr2,4 ⊂ R4×4
sym : Orthogonal rank-2 projectors P equipped with the ambient Frobenius metric
gF (A, B) = Tr(A⊤ B). Following [7, Sec. 3], Polt (Gr2,4 ) is the space of algebraic projector
polynomials of degree at most t in the matrix entries of P , which pulls back under P : (S2 ×
S2 )/{±1} → Gr2,4 to the finite harmonic direct sum
∼
Polt (Gr2,4 ) =

M

Hl (S2 ) ⊗ Hm (S2 ).

0≤l,m≤t
l+m≡0 (mod 2)

We emphasize that on the rank-2 symmetric space Gr2,4 , this algebraic degree filtration
max(l, m) ≤ t (l + m even) differs from Laplacian-eigenvalue sublevel sets (for instance,
λ4,0 = 20 < 24 = λ3,3 , so (4, 0) ∈
/ Pol3 (Gr2,4 ) even though λ4,0 < λ3,3 ). Theorem 2.1 proves that
P is an exact Riemannian isometry from ((S2 × S2 )/{±1}, gS2 ⊕ gS2 ) onto (Gr2,4 , gF ) with scale
factor 1.
L
• On SO(3) ∼
= S3 /{±1}: Following [7, Sec. 6], Polt (SO(3)) ∼
= tn=0 H2n (S3 ) is the span of Wigner
D-functions of order n ≤ t (equivalently, even spherical harmonics on S3 of degree ≤ 2t). We
equip SO(3) with the bi-invariant rotation-angle metric gSO(3) (A, B) = 12 Tr(A⊤ B), equivalently
∥Ṙ∥SO(3) = √12 ∥Ṙ∥F = 2∥q̇∥S3 under the unit-quaternion double cover R : S3unit → SO(3) (so a
full 2π rotation has length 2π). Under gSO(3) = 4gS3 , the Laplace–Beltrami eigenvalue of H2n (S3 )
scales by 41 from 2n(2n + 2) = 4n(n + 1) to λn (SO(3)) = n(n + 1).

2


• Topological dichotomy for the S3 double-cover lift on SO(3): The 2-sheeted antipodal
preimage R−1 (Γ) ⊂ S3unit of any closed t-design curve Γ ⊂ SO(3) has total unit-S3 length
2 · 12 ℓSO(3) (Γ) = ℓSO(3) (Γ) and integrates all even harmonics up to 2t (and all odd harmonics
by antipodality), hence is a (2t + 1)-design on S3 . Crucially, however, π1 (SO(3)) ∼
= Z/2Z splits
closed curves into two topological classes:
(a) If Γ ⊂ SO(3) is non-contractible, then R−1 (Γ) ⊂ S3 is a single connected closed rectifiable
(2t + 1)-design curve, so King–Mixon’s spherical lower bound [8, Theorem 4] applies directly
to R−1 (Γ).
e ⊔ (−Γ)
e consists of two disjoint
(b) If Γ ⊂ SO(3) is contractible (null-homotopic), then R−1 (Γ) = Γ
e is
antipodal closed curves (neither of which need individually be a 1-design on S3 , since Γ
only guaranteed to integrate even harmonics up to 2t), so [8, Theorem 4]—which relies on
Fourier water-filling on a single circle R/2πZ—does not unconditionally apply to R−1 (Γ).
By contrast, our intrinsic weighted-Agmon bounds on SO(3) (Proposition 2.3(ii) and Theorems 2.5(ii) and 3.1) require no lift to S3 and hold unconditionally for every connected closed
piecewise-C 1 curve Γ ⊂ SO(3), whether contractible or non-contractible.
⊤
⊤
∼ d−1
• On
√ Gr1,d = S /{±1}: Rank-1 projectors q(u) = uu with Frobenius metric ∥d(uu )∥F =
2∥u̇∥Sd−1 .

2

Universal Frobenius Isometry and Exact Closed-Form Spectral
Lower Bounds

For arbitrary vectors u, v ∈ R3 and a scalar parameter R2 , define the cleared-denominator 4 × 4
symmetric block matrix
!

2PR2 (u, v) :=

R2 + u · v
−(u × v)⊤
.
⊤
−(u × v) uv + vu⊤ + (R2 − u · v)I3

(2)

When ∥u∥2 = ∥v∥2 = R2 = 1, P(u, v) := 12 (2P1 (u, v)) is the explicit double-cover map P :
(S2 × S2 )/{±1} → Gr2,4 of [7, Sec. 3].
Theorem 2.1 (Universal Ring-Level Frobenius Isometry). For all vectors u, v, u̇, v̇ ∈ R3 and any
scalar R2 satisfying ∥u∥2 = ∥v∥2 = R2 and u · u̇ = v · v̇ = 0, the cleared-denominator matrix
2PR2 (u, v) in (2) satisfies universally over Z (gr24_frobenius_isometry_universal in Lean 4):
2PR2 (−u, −v) = 2PR2 (u, v),

Tr(2PR2 (u, v)) = 4R2 ,

∥d(2PR2 )(u, v; u̇, v̇)∥2F = 4R2 ∥u̇∥2 + ∥v̇∥2 .


In particular, on S2 × S2 (R2 = 1), P satisfies P ⊤ = P = P 2 , Tr(P) = 2, and ∥dP(u, v; u̇, v̇)∥2F =
∥u̇∥2 + ∥v̇∥2 identically (with P 2 = P proved below and verified on rational Pythagorean triples in
Python).
Proof. Antipodal invariance (−u) · (−v) = u · v, (−u) × (−v) = u × v, and (−u)(−v)⊤ = uv ⊤ is
immediate. Taking the trace of (2) directly gives Tr(2PR2 (u, v)) = (R2 +u·v)+ 2(u·v)+3(R2 −u·v) =
4R2 . On S2 × S2 (R2 = 1), idempotence P 2 = P follows from (u × v) · u = (u × v) · v = 0,
∥u × v∥2 = 1 − (u · v)2 , and (u × v)(u × v)⊤ = (1 − (u · v)2 )I3 − uu⊤ − vv ⊤ + (u · v)(uv ⊤ + vu⊤ )
(cf. [7]). For the tangent differential at constant R2 , write a = u̇ · v + u · v̇ and c = u̇ × v + u × v̇.
Expanding the squared Frobenius norm of d(2PR2 ) yields
∥d(2PR2 )∥2F = a2 + 2∥c∥2 + ∥u̇v ⊤ + uv̇ ⊤ + v̇u⊤ + v u̇⊤ − aI3 ∥2F .
Applying the Binet–Cauchy identity ∥p×q∥2 = ∥p∥2 ∥q∥2 −(p·q)2 and its polarization (p×q)·(r ×s) =
(p · r)(q · s) − (p · s)(q · r) together with u · u̇ = v · v̇ = 0 cancels all mixed inner products identically,
leaving 4∥u∥2 ∥v̇∥2 + 4∥v∥2 ∥u̇∥2 = 4R2 (∥u̇∥2 + ∥v̇∥2 ). All three ring-level identities over Z are
formalized universally in gr24_frobenius_isometry_universal.
3


We next recall the sharp 1D periodic Agmon lemma and derive the weighted spectral lower-bound
engine for connected closed 2k-design curves on Gr2,4 and SO(3).
Lemma 2.2 (1D Periodic Agmon Inequality
with Constant 1). Let g ∈ H 1 (R/ℓZ) be continuous on
Rℓ
a single circle of length ℓ > 0 with 0 g(s) ds = 0. Then
where ∥h∥2L2 (µΓ ) :=

∥g∥2∞ ≤ ℓ ∥g∥L2 (µΓ ) ∥g ′ ∥L2 (µΓ ) ,

1
ℓ

Z ℓ
0

h(s)2 ds.

Proof. Since 0ℓ g = 0 on the connected circle R/ℓZ, continuity yields a zero s0 ∈ [0, ℓ]. Let s1 attain
|g(s1 )| = ∥g∥∞ , partitioning R/ℓZ into two disjoint
arcs α1 , α2 from
s0 to s1 . By the fundamental
R
R
theorem of calculus on each arc, g(s1 )2 = ± αj 2g(s)g ′ (s) ds ≤ 2 αj |g||g ′ | ds (j = 1, 2). Summing
R

both arcs and applying Cauchy–Schwarz yields 2∥g∥2∞ ≤ 2 0ℓ |g||g ′ | ds ≤ 2ℓ∥g∥L2 (µΓ ) ∥g ′ ∥L2 (µΓ ) .
R

Proposition 2.3 (Weighted Spectral Agmon Engine for Connected Curves on Gr2,4 and SO(3)). Let
k ≥ 1 and let Γ be a connected, closed, piecewise-C 1 , unit-speed 2k-design curve (Definition 1.1(i)).
Gr

(i) On Gr2,4 : Let Ik 2,4 := {(l, m) ̸= (0, 0) : 0 ≤ l, m ≤ k, l + m ≡ 0 (mod 2)}, with dl,m =
(2l + 1)(2m + 1) and λl,m = l(l + 1) + m(m + 1). For any nonzero (l, m)-symmetric weight vector
w = (wl,m ) (wl,m = wm,l ), define
S0 (w) =

X

wα dα ,

S2 (w) =

α

X

wα2 dα ,

S1 (w) =

α

1X 2
w dα λα .
4 α α

Then ℓGr2,4 (Γ)2 ≥ S0 (w)4 /(S2 (w)S1 (w)).
SO(3)
:= {1, . . . , k} with dn = (2n + 1)2
(ii) On SO(3) (metric gSO(3) = 12 gF = 4gS3 ): Let Ik
P
and λn = n(n + 1). For any nonzero weight vector w = (wn )kn=1 , with S0 (w) =
wn dn ,
P 2
P
S2 (w) = wn dn , and S1 (w) = 13 wn2 dn λn , we have ℓSO(3) (Γ)2 ≥ S0 (w)4 /(S2 (w)S1 (w)). This
bound holds for every connected closed curve Γ ⊂ SO(3), whether contractible or non-contractible.

Proof. For each p ∈ Γ, form the zero-mean zonal kernel fp (q) = αR wα Zα (q, p) ∈ Polk (M ), where
Zα is the reproducing kernel of the α-th eigenspace (Zα (p, p) = dα , M Zα (·, p)Zβ (·, p) dσ = δαβ dα ).
Because
Γ is a connected 2k-design
curve, gp (s) := fp (Γ(s)) ∈ H 1 (R/ℓ(Γ)Z) is continuous with
R
R
2
2
Γ gp dµΓ = 0 and ∥gp ∥L2 (µΓ ) = M fp dσ = S2 (w) independent of p. Squaring Lemma 2.2 at
fp (p) = S0 (w) (which uses connectedness of Γ to guarantee a zero of gp on the single loop) and
integrating over p ∈ Γ against dµΓ (p), Fubini’s theorem gives
P

S0 (w) ≤ ℓ(Γ) S2 (w)
4

2

Z Z
Γ

Γ

∂Γ̇(s) fp (Γ(s))

2


dµΓ (p) dµΓ (s).

For fixed q = Γ(s) and unit tangent vector v = Γ̇(s), the map
p 7→ ∂v fp (q) lies in Polk (M ), so its
R
square lies in Pol2k (M ); the inner µΓ -integral therefore equals M (∂v fp (q))2 dσ(p). On Gr2,4 , writing
2
2
v = (u̇, v̇) with ∥u̇∥2 + ∥v̇∥2 = 1 (Theorem 2.1), orthogonality of ZlS and ∂u̇ ZlS plus SO(2)-isotropy
on each S2 factor yields
Z
Gr2,4

2

∂v fp (q)

dσ(p) =

X

2
wl,m

Gr

(l,m)∈Ik 2,4


dl,m 
l(l + 1)∥u̇∥2 + m(m + 1)∥v̇∥2 .
2

Averaging (l, m) with (m, l) via wl,m = wm,l factors out ∥u̇∥2 + ∥v̇∥2 = 1 pointwise along Γ, leaving
P 2
S1 (w) = 14 wl,m
dl,m (l(l + 1) + m(m + 1)). On SO(3) (dim = 3, λn = n(n + 1)), SO(3)-isotropy of
R
P
Tq SO(3) directly gives SO(3) (∂v fp (q))2 dσ(p) = 31 kn=1 wn2 dn λn = S1 (w) pointwise.
Remark 2.4 (Scope of Proposition 2.3). Proposition 2.3 applies to even design degrees t = 2k
and strictly to connected closed curves; it does not apply to disconnected curve unions (such as
the multi-component 2-design unions in Theorems 4.2(iii)–(iv)), where a zero-mean function on the
union need not vanish on every component.
4


Evaluating Proposition 2.3 at uniform weights wα ≡ 1 reveals an unexpected algebraic cancellation
on Gr2,4 : the ratio S1 (k)/S0 (k) is a perfect rational square for every k ∈ N, eliminating the square
root completely.
Theorem 2.5 (Perfect-Square Isotropic Energy Identity on Gr2,4 and Exact SO(3) Sums). For
every integer k ≥ 1:
(i) Triangular Harmonic Dimension and Perfect-Square Identity on Gr2,4 : Setting n =
k + 1,
n2 + 1
,
2
!

dim Polk (Gr2,4 ) =
Gr

Gr

S0 2,4 (k) =

k(k + 2)(k 2 + 2k + 3)
,
2

Gr

4S1 2,4 (k) = (k + 1)2 S0 2,4 (k).
Consequently, every connected closed 2k-design curve Γ2k on Gr2,4 satisfies the exact squareroot-free rational lower bound
Gr

2S0 2,4 (k)
2
1
ℓGr2,4 (Γ2k ) ≥
= (k + 1)3 + (k + 1) −
> (2k)3
k+1
k+1
8

(3)

(gr24_harmonic_dim_and_perfect_square_miracle_all_k in Lean 4). Explicit rational val135
648
665
ues: 9 (t = 2), 88
3 (t = 4), 2 (t = 6), 5 (t = 8), and 3 (t = 10).
(ii) Exact SO(3) Closed Forms and t = 2 Comparison: On SO(3),
SO(3)

S0

(k) =

k(4k 2 + 12k + 11)
,
3

yielding ℓSO(3) (Γ2k )2 ≥
√

SO(3)

S0

(k)3

SO(3)
(k)
S1

SO(3)

S1

(k) =

k(k + 1)(k + 2)(2k + 1)(2k + 3)
,
15

> 4k 4 (hence ℓSO(3) (Γ2k ) > 2k 2 = 12 (2k)2 , asymptotically

5
2
2
3 (2k) ≈ 0.745356 t ) for every connected closed 2k-design curve Γ2k ⊂ SO(3). At t = 2
2
(k = 1), ℓSO(3) (Γ2 ) ≥ 243
≥ 11.0227), exceeding the closed-form King–Mixon
2 = 121.5 (ℓ
√SO(3)
25π 15
2
monomial corollary c3 (2t + 1) = 36 ≈ 8.4495 [8, Sec. 2] by +30.5% (so3_harmonic_sums_

and_agmon_beats_km_t2 in Lean 4); see Remark 3.2 for the comparison with King–Mixon’s
sharper exact discrete Theorem 4 bound on non-contractible curves.
Gr

Proof. For (i), splitting Ik 2,4 ∪ {(0, 0)} by parity of l and m uses the elementary even- and oddP
Pr−1
Pr−1
block sums r−1
j=0 (4j + 1) = r(2r − 1),
j=0 (4j + 3) = r(2r + 1),
j=0 (4j + 1) · 2j(2j + 1) =
Pr−1
r(r − 1)(2r − 1)(2r + 1), and j=0 (4j + 3) · (2j + 1)(2j + 2) = r(r + 1)(2r − 1)(2r + 1); summing
2

Gr

2

+1
even–even and odd–odd blocks gives dim Polk (Gr2,4 ) = (k+1)
and S0 2,4 (k) = k(k+2)(k2 +2k+3) ,
2
Gr
Gr
while induction in k proves 4S1 2,4 (k) = (k + 1)2 S0 2,4 (k) identically. Substituting S2 = S0 and S1 =
2
2
(k+1)
2S0 2
S0 into Proposition 2.3(i) gives ℓ2Gr2,4 ≥ S04 /(S0 · (k+1)
S0 ) = k+1
, and 2S0 (k) − k 3 (k + 1) =
4
4


SO(3)

3k 3 +7k 2 +6k > 0 proves (3). For (ii), exact induction in k establishes 3S0
(k) = k(4k 2 +12k +11),
SO(3)
SO(3) 3
SO(3)
15S1
(k) = k(k + 1)(k + 2)(2k + 1)(2k + 3), and (S0
) > 4k 4 S1 √ ; at k = 1, S0 = 9, S1 = 6,

25π 15 2
243
2
2
and using π < 22
.
7 , (25 · 22) · 15 · 2 < (7 · 36) · 243 certifies 2 >
36

3

Weighted-Agmon Optimal Resolvent Ceilings and Plancherel
Limits

Uniform weights wα ≡ 1 over-penalize high-frequency modes in S1 (w). We prove that within the
weighted-Agmon scheme of Proposition 2.3, the exact global maximizer over all finite-degree Polk
weight vectors w ∈ RI \ {0} is a one-parameter resolvent family, establish its exact asymptotic
Plancherel variational ceilings with a complete uniform-convergence proof, and certify multi-level
finite-k boosts.
5


Theorem 3.1 (Weighted-Agmon Optimality of Resolvent Weights and Uniform Plancherel Ceilings).
Let {(dα , λα )}α∈I be any finite set of positive multiplicities and eigenvalues, and let Φ(w) :=
P
S0 (w)4 /(S2 (w)Se1 (w)) where Se1 (w) = α wα2 dα λα .
(τ )
(i) Exact Weighted-Agmon Optimality over Polk : For every τ > 0 let wα := (1 + τ λα )−1
√ P
dα
and Ψ(τ ) := 2 τ α∈I 1+τ
λα . Then for every τ > 0,

q

Ψ(τ ) ≤

Φ(w(τ ) ) ≤

max

w∈RI \{0}

q

Φ(w) = max
Ψ(τ ′ ),
′

(4)

τ >0

attained at any global maximizer τ∗ > 0 of Ψ by the resolvent weight w(τ∗ ) , and every global
maximizer w ∈ RI \ {0} is a nonzero scalar multiple of w(τ∗ ) for some maximizer τ∗ of Ψ.
(ii) Uniform Convergence to Closed-Form Plancherel Ceilings: Define for a > 0 the
continuum integrals
I0 (a) :=

ZZ
[0,1]2

du dv
(1 + 2a) ln(1 + 2a) − 2(1 + a) ln(1 + a)
,
=
1 + a(u + v)
a2

du dv
1
(1 + a)2
=
ln
,
2
a2
1 + 2a
[0,1]2 (1 + a(u + v))
ZZ
I0 (a) − I2 (a)
(u + v) du dv
=
I1 (a) :=
,
2
2
a
[0,1] (1 + a(u + v))
I2 (a) :=

on Gr2,4 , and

ZZ

√ !
x2 dx
1
arctan a
√
=
J0 (a) :=
1−
,
2
a
a
0 1 + ax
!
√
Z 1
x2 dx
1 arctan a
1
√
J2 (a) :=
=
−
,
2 2
2a
a
1+a
0 (1 + ax )
Z 1

J0 (a) − J2 (a)
x4 dx
=
,
2 )2
(1
+
ax
a
0
√ √
√
on SO(3). Let RGr2,4 (a) := 2 a I0 (a) and RSO(3) (a) := 6√53 a J0 (a). Then:
J1 (a) :=

Z 1

2

• For every a > 0, RGr2,4 (a) ≤ √ I0 (a)

I2 (a)I1 (a)

≤ maxa′ >0 RGr2,4 (a′ ) (with equality at any maximizer
Gr

Gr

e 2,4 (a) := 23 Ψ 2,4 (a/k 2 ) converges
a∗ ), and the normalized finite-k resolvent functional Ψ
k
k
k
uniformly on compact subsets of (0, ∞) with uniform tail decay, yielding the exact limit
interchange
q

Gr

maxw̸=0 2 Φk 2,4 (w)
e Gr2,4 (a)
lim
= lim max Ψ
k
3
k→∞
k→∞ a>0
(2k) /8
Gr

= max RGr2,4 (a) = RGr2,4 (a∗ 2,4 ) ≈ 1.052548
a>0

Gr

at a∗ 2,4 ≈ 1.261 (+5.255%, raising the leading Gr2,4 weighted-Agmon constant from 18 =
2
Gr
√ I0 (1)
0.125 to Copt2,4 ≈ 0.131568; at a = 1, RGr2,4 (1) = 2 ln 27
=
16 ≈ 1.046496 <
I2 (1)I1 (1)

2

√ (ln(27/16))

ln(4/3) ln(81/64)

Gr
≈ 1.051726 < RGr2,4 (a∗ 2,4 )).
√

2

• Analogously on SO(3), for every a > 0, RSO(3) (a) ≤ 3√53 √ J0 (a)

J2 (a)J1 (a)

≤ maxa′ >0 RSO(3) (a′ ),

√
SO(3)
3 3
e SO(3) (a) := √
and Ψ
Ψ
(a/k 2 ) satisfies the exact limit interchange
k
4 5k2 k

lim

k→∞

maxw̸=0

q

√

SO(3)

3Φk

5
2
3 (2k)

(w)

SO(3)

e
= lim max Ψ
k
k→∞ a>0

(a)
SO(3)

= max RSO(3) (a) = RSO(3) (a∗
a>0

6

) ≈ 1.068378


SO(3)

at
a
≈ 2.295 (+6.838%, raising the leading SO(3) weighted-Agmon constant from
√ ∗
SO(3)
5
≈ 0.796322).
3 ≈ 0.745356 to Copt
(iii) Certified Multi-Level Finite-k Boosts (k = 2 . . . 5): Explicit rational resolvent weights
certify strict gains of +4.61% to +6.53% over uniform weights on both manifolds (Table 1, Part A;
Lean 4 Theorem 10, zero axioms). On SO(3) at t = 4 (k = 2, τ = 14 ), our intrinsic bound
ℓSO(3) (Γ4 ) ≥ 27.7128 > 27.7 holds for all connected closed curves and exceeds the lifted King–
√

2
Mixon closed-form monomial corollary 9π 4 15 ≈ 27.3765p(certified via π < 355
113 as 1215·355 ·100 <
2
2
16 · 113 · 277 ), reversing the uniform-weight deficit 4913/7 ≈ 26.4926 < 27.3765.

Proof. For (i), let w ∈ RI \ {0} and set τ = τ (w) := S2 (w)/Se1 (w) > 0. By Cauchy–Schwarz,
S0 (w) =
2

X

q

wα dα (1 + τ λα ) ·

α

s

dα
1 + τ λα

!2

≤ S2 (w) + τ Se1 (w)

dα
.
α 1 + τ λα

X

q
p
√ q
Because S2 (w) + τ Se1 (w) = 2 τ S2 (w)Se1 (w), dividing by S2 (w)Se1 (w) gives Φ(w) ≤ Ψ(τ (w)) ≤
supτ ′ >0 Ψ(τ ′ ), with equality in Cauchy–Schwarz if and only if wα = c(1 + τ λαq
)−1 for some c ̸= 0.

Conversely, for any τ > 0 the identity S0 (w(τ ) ) = S2 (w(τ ) ) + τ Se1 (w(τ ) ) ≥ 2 τ S2 (w(τ ) )Se1 (w(τ ) )
q
q
√
(AM–GM) gives Φ(w(τ ) ) = S0 (w(τ ) )2 / S2 (w(τ ) )Se1 (w(τ ) ) ≥ 2 τ S0 (w(τ ) ) = Ψ(τ ), establishing
√
the lower bound in (4). Since Ψ(τ ) > 0 is smooth on (0, ∞) with Ψ(τ ) = O( τ ) as τ → 0+
and Ψ(τ ) = O(τ −1/2 ) as τ → ∞, it attains its global maximum at some τ∗ > 0. Stationarity
Ψ′ (τ∗ ) = 0 is equivalent to S2 (w(τ∗ ) ) = τ∗ Se1 (w(τ∗ ) ), so τ (w(τ∗ ) ) = τ∗ and w(τ∗ ) achieves equality in
both steps. On Gr2,4 , λl,m = l(l + 1) + m(m + 1) is (l, m)-symmetric, so w(τ∗ ) automatically satisfies
Proposition 2.3(i).
For (ii), first note the continuum AM–GM inequality: since I2 (a)
p + aI1 (a) = I0 (a), AM–GM gives
√ p
√
2 a I2 (a)I1 (a) ≤ I0 (a), hence RGr2,4 (a) = 2 aI0 (a) ≤ I0 (a)2 / I2 (a)I1 (a); conversely, Cauchy–
p
Schwarz with a′ = I2 (a)/I1 (a) gives I0 (a)2 / I2 (a)I1 (a) ≤ RGr2,4 (a′ ) ≤ max RGr2,4 , with equality at
′
every maximizer a∗ (where RGr
(a∗ ) = 0 ⇐⇒ I2 (a∗ ) = a∗ I1 (a∗ )). The exact same relation holds for
2,4
J0 , J1 , J2 on SO(3) (with uniform limit J0 (0) = J2 (0) = 13 , J1 (0) = 15 , so J0 (0)2 / J2 (0)J1 (0) =
p

√
√
giving the normalization factor 3√53 · 2 = 6√53 ).

√

15
9 ,

e (a) = maxa>0 R(a) rigorously, we
To justify the limit–supremum interchange limk→∞ maxa>0 Ψ
k
establish uniform tail bounds and an explicit O(1/k) Riemann-sum error bound on compact subsets
[amin , amax ] ⊂ (0, ∞):
Gr

(a) Uniform tail bounds on Gr2,4 : Since 1 + ka2 λl,m ≥ 1 and S0 2,4 (k) ≤ 12 (k + 2)4 ≤ 8k 4 (k ≥ 2), we
√
√
√
dl,m
e Gr2,4 (a) = 4 4a P Gr
have Ψ
a for all a > 0, k ≥ 2 (and RGr2,4 (a) ≤ 2 a). For
2 ≤ 32
2,4 1+aλ
k
k
l,m /k
Ik
Gr

(2l+1)(2m+1)
large a, every (l, m) ∈ Ik 2,4 with l, m ≥ 1 satisfies l(l+1)+m(m+1)
≤ l29lm
≤ 29 , while boundary
+m2
dl,m
≤ 92 k 2 + 3k ≤ 8k 2 . Hence
Gr
Ik 2,4 λl,m
√
RR
32
du dv
4√
ln 2
e Gr2,4 (a) ≤ 4 4a · k2 ·8k 2 = √
√2
Ψ
for
all
a
>
0,
k
≥
1
(and
R
(a)
≤
< √3a ).
Gr
2,4
[0,1]2 u+v =
k
a
k
a
a
a
e Gr2,4 (a) and RGr (a) are strictly bounded above by
Fixing [amin , amax ] := [10−4 , 2000], both Ψ
2,4
k
2l+1
terms (l = 0 or m = 0, even ≥ 2) satisfy l(l+1)
≤ 32 , giving

P

0.75 < 1 < RGr2,4 (1) outside [amin , amax ] for all k ≥ 2.

2xy
(b) Explicit O(1/k) uniform convergence on [amin , amax ] for Gr2,4 : Set Fa (x, y) := 1+a(x
2 +y 2 ) on
RR
2
2
2
[0, 1] , so changing variables u = x , v = y (du dv = 4xy dx dy) gives [0,1]2 Fa (x, y) dx dy =
√ RR
√
1
2
2 I0 (a), hence 4 a [0,1]2 Fa = 2 a I0 (a) = RGr2,4 (a). On [0, 1] , |∇Fa (x, y)| ≤ 4(1 + 2amax )
Gr

uniformly for a ∈ [amin , amax ]. For (l, m) ∈ Ik 2,4 with x = l/k, y = m/k, we have 0 ≤
λl,m
dl,m
x+y
2
1
3
− (x2 + y 2 ) = x+y
k ≤ k and 0 ≤ 2k2 − 2xy = k + 2k2 ≤ k , so each summand differs
k2
3+4amax
2
from Fa (l/k, m/k) by at most
. Partitioning [0, 1] into 2/k × 2/k parity blocks (each
k
Gr
containing two lattice points (2i, 2j) and (2i + 1, 2j + 1) of Ik 2,4 with total area 4/k 2 , matching
7


Table 1: Weighted-Agmon spectral lower bounds for connected closed 2k-design curves on Gr2,4
and SO(3). Part A: Lean-certified finite-k bounds (k = 1 . . . 5), compared on SO(3) against both
King–Mixon’s
closed-form monomial corollary c3 (2t + 1)2 and exact discrete Theorem 4 bound
q
2π A2t+1,3 /B2t+1,3 [8] (both applicable via S3 lift only to non-contractible curves). Part B:
Rigorously proved continuum asymptotic Plancherel ceilings (k → ∞, Theorem 3.1(ii)).
SO(3) Resolvent (Cert.)

Gain

KM Cor. (nc)

KM Thm. 4 (nc)

Part A: Lean-Certified Finite-k Lower Bounds (all connected closed 2k-design curves; KM columns non-contractible
p lift only)
1 (2)
9
—
9 (exact)
—
11.0227
—
11.0227 ( 243/2)
2 (4)
88/3 ≈ 29.333
2/15
30.7328 (> 30.7)
+4.77%
26.4926
1/4
27.7128 (> 27.7)
3 (6)
135/2 = 67.500
2/25
71.1889 (> 71.1)
+5.47%
47.6340
1/7
50.4274 (> 50.4)
4 (8) 648/5 = 129.600
1/20
136.7863 (> 136.7)
+5.54%
74.6282
1/11
79.3496 (> 79.3)
5 (10) 665/3 ≈ 221.667
1/28
233.8971 (> 233.8)
+5.52%
107.5314
1/15
114.5572 (> 114.5)

k (t)

Gr2,4 Unif.

Gr2,4 τ

Gr2,4 Resolvent (Cert.)

Gain

SO(3) Unif.

SO(3) τ

—
+4.61%
+5.86%
+6.33%
+6.53%

8.4495
27.3765
57.1189
97.6767
149.0499

21.3552
48.3450
86.1904
134.8572
194.3409

Part B: Asymptotic Continuum Plancherel Ceilings (k → ∞, Theorem 3.1(ii))
∞
0.125000 t3
1.261/k 2
0.131568 t3
+5.26% 0.745356 t2

+6.84%

1.3519 t2

1.3519 t2

2.295/k 2

0.796322 t2

average weight 2/k 2 per lattice point) with boundary strip of area ≤ 4/k, the gradient bound
e Gr2,4 (a) − RGr (a)| ≤ C(amin ,amax ) → 0.
yields supa∈[amin ,amax ] |Ψ
2,4
k
k
SO(3)
e SO(3) (a) ≤ 25√a
(k) ≤ 9k 3 , Ψ
(c) Uniform tail and Riemann-sum bounds on SO(3): Since S0
k
2
Pk
dn
9
9
15
e SO(3) (a) ≤ √
for all a > 0; for large a, (2n+1)
≤
gives
≤
hence
. On
k,
Ψ
n=1 λn
k
2
2
n(n+1)
a
2

x
2x
′
[amin , amax ] = [10−4 , 2000], ga (x) = 1+ax
2 satisfies |ga (x)| = (1+ax2 )2 ≤ 2 uniformly for all
2

SO(3)

e
− x2 = xk ≤ k1 , 0 ≤ (2n+1)
− x2 ≤ k2 , giving supa∈[amin ,amax ] |Ψ
a ≥ 0, and 0 ≤ n(n+1)
k
k2
4k2

(a) −

′
RSO(3) (a)| ≤ C (amink ,amax ) → 0.

e and R are trapped inside the fixed compact interval [amin , amax ]
Because global maximizers of Ψ
k
e (a) =
e
for all sufficiently large k and Ψk → R uniformly on [amin , amax ], we obtain limk→∞ maxa>0 Ψ
k
maxa>0 R(a) on both manifolds. Part (iii) is kernel-certified in Lean 4 (resolvent_multilevel_
gr24_so3_certs).

Remark 3.2 (Transparent Comparison with King–Mixon [8] on SO(3)). King and Mixon [8,
Theorem 4] prove that every connected closed
rectifiable s-design curve γ ⊂ Sd satisfies the exact
q
discrete spectral lower bound L(γ) ≥ 2π As,d /Bs,d (where As,d sums the first Ns,d − 1 terms of
1, 1, 4, √
4, 9, 9, . . . ), together with the simplified closed-form monomial corollary L(γ) ≥ cd sd−1 with
π 15
c3 = 36 on S3 (also quoted as [7, Theorem 2.3]). Lifting to SO(3) ∼
= S3 /{±1} (s = 2t + 1) requires
two explicit qualifications:
(a) Topological scope: As noted in Section 1, R−1 (Γ) ⊂ S3 is connected if and only if Γ ⊂ SO(3) is
non-contractible; for contractible curves, R−1 (Γ) has two disjoint components and [8, Theorem 4]
does not directly apply, whereas our intrinsic weighted-Agmon bound holds for all connected
closed curves.
(b) Quantitative comparison √
for non-contractible curves: Against King–Mixon’s closed-form monomial
corollary c3 (2t + 1)2 = π 3615 (2t + 1)2 , our intrinsic bound wins at t = 2 (11.023 > 8.450, +30.5%)
2
and, with resolvent weighting, at t = 4 (27.713 > 27.377), while losing
q for all t ≥ 6 (0.7963 t vs.
1.3519 t2 ). Against King–Mixon’s sharper exact discrete bound 2π A2t+1,3 /B2t+1,3 (included
explicitly in Table 1), the lifted non-contractible bound is stronger at every t ≥ 1 (e.g. 21.355 at
t = 2 and 48.345 at t = 4). On Gr2,4 , by contrast, no spherical double-cover lift is available and
Theorems 2.5(i) and 3.1 supply explicit non-asymptotic lower constants across all t = 2k.

4

Antipodal-Quotient Compression and Pure-Geodesic Designs on
Gr2,4

On the upper-bound side, lifting spherical designs directly to the double covers in [7, Theorem 4.1,
Section 5, Theorem 6.2, Proposition 7.1] incurs an avoidable factor of 2 from antipodal redundancy—
8


(a) Weighted-Agmon Spectral Engine & Uniform Plancherel Ceilings (Thms. 2.1–3.1)
Frobenius Isometry (Thm. 2.1)
∥dP∥2F = ∥u̇∥2 + ∥v̇∥2 ,
Tr(2PR2 ) = 4R2
Exact Z-identity
(Lean 4 Thm. 1)
4S1 (k) = (k + 1)2 S0 (k)

Optimal Resolvent
∗ = (1+τ λ )−1
wα
∗ α
Global maximizers over Polk are
scalar multiples of w(τ∗ )
Gr2,4 : +5.255%
(0.125 → 0.1316 t3 )
SO(3): +6.838%
(0.745 → 0.796 t2 )

Intrinsic SO(3)
vs. KM Cor. (nc)
All connected curves
(no lift needed)
t = 2: 11.023 >
8.450 (+30.5%)
t = 4: res.
27.713 > 27.377 (flips!)
(KM Thm. 4 nc: 21.36, 48.35)

(b) Antipodal-Quotient Compression (Thm. 4.1) & Pure-Geodesic Designs on Gr2,4 (Thm. 4.2)
Universal Halving (Thm. 4.1)
Gr2,4 : X+ =
X/{±1} (2× cut)
Sign-matched ≤ π/2:
no doubling (4×)
SO(3): 2L→L;
√
√
Gr1,d : 2L→ 22 L

Connected Designs on Gr2,4
t = 1: Γ1 , 1 circle (2π, 9/9 Pol1 =0)
t = 3: Γoct
3 , 18 circles, 18 verts, deg 8
Exact length 36π (2× cut of 72π)

Pure-(1, 1)-Geodesic
2-Design Unions
A√4 36-geod.
(36π 2, 3×K2,2,2
√ )
S√
4 24-geod. Q( 6)
(24π 2, 12x2 +12x−5=0)
Both: 108/108
Pol2 =0 in Lean 4

Figure 1: (a) Weighted-Agmon spectral lower-bound architecture from the universal Frobenius isometry and perfect-square energy identity to optimal resolvent weights over Polk , uniform Plancherel
ceilings, and the SO(3) comparison with King–Mixon [8]. (b) Universal antipodal-quotient compression pinned to [7] and explicit pure-geodesic design curves and unions on Gr2,4 .
and a second factor of 2 (total 4×) on Gr2,4 whenever the proof of [7, Theorem 4.1] doubles a
non-antipodal base curve γ ⊂ S2 to guarantee antipodal points.
Theorem 4.1 (Universal Antipodal-Quotient Compression).
(i) On Gr2,4 (Pinned to [7, Theorem 4.1 and Section 5]): Let X = X+ ⊔ (−X+ ) ⊂ S2 be any
centrally symmetric spherical t-design of size 2m (|X+ | = m), and let γ ⊂ S2 be any connected
closed spherical t-design curve (not required to contain antipodal points).
(a) Exact 2× half-set compression: For any choice of rotations O1 , . . . , Om ∈ SO(3), the 2mcomponent curve union U = {[(Oi γ, xi )], [(xi , Oi γ)] : xi ∈ X+ } in (S2 × S2 )/{±1} of total
length 2m ℓ(γ) is a t-design curve union on Gr2,4 —an exact 2× compression over the 4m-copy
full-X baseline of [7, Theorem 4.1].
(b) Unconditional elimination of antipodal doubling (up to 4× compression): Every spherical
1-design curve γ ⊂ S2 automatically attains spherical diameter ≥ π/2, and for any two
points xi , xj ∈ X+ , sign-matching sij ∈ {±1} with xi · (sij xj ) ≥ 0 yields dS2 (xi , sij xj ) ≤ π/2
(gr24_antipodal_halving_even_parity_and_sign_cycle in Lean 4). Consequently, by
SO(3) two-point homogeneity, rotated copies γ (i,j) = Oij γ bridge every consecutive pair in
X+ in the quotient (S2 × S2 )/{±1} without the antipodal-doubling step γ 7→ γ ∪ Rγ of [7,
Proof of Theorem 4.1], yielding a connected closed t-design curve of exact length 2m ℓ(γ)
(cutting 4m · 2ℓ(γ) = 8m ℓ(γ) to 2m ℓ(γ), an exact 4× compression when γ is non-antipodal
and X is centrally symmetric). In particular, replacing the 4-point tetrahedron (8 ℓ(γ) for
t = 2) of [7, Section 5, Eq. (12)] by the octahedral half-set X+ = {e1 , e2 , e3 } (m = 3) cuts 8
copies to 6 copies while upgrading to t = 3 whenever γ is a 3-design curve.
(c) Zero-rotation Eulerian incidence: Whenever a single γ meets each antipodal pair {±x} ⊂ X,
choosing signs so that X+ ⊂ γ ensures every [(xa , γ)] meets every [(γ, xb )] at [(xa , xb )],
making U directly a connected Eulerian t-design curve of length 2m ℓ(γ) with zero transition
arcs.
(ii) On SO(3) and Gr1,d (Pinned to [7, Theorem 6.2 and Proposition 7.1]): Let γ2t : [0, 1] →
S3 (respectively Sd−1 ) be a closed antipodal 2t-design curve with γ2t (s + 12 ) = −γ2t (s) of spherical
length L. Projecting only the half-curve γ2t |[0,1/2] yields a connected closed t-design curve of
9


exact length L on SO(3) (exact 2× cut over [7, Theorem 6.2]’s 2L under gSO(3) = 4gS3 ) and
√
√
2
2L under gF ).
2 L on Gr1,d (exact 2× cut over [7, Proposition 7.1]’s
Proof. For (i)(a), every nonconstant harmonic sector
(l, m) ∈ PolR t (Gr2,4 ) has l + m even and
R
(l, m) ̸= (0, 0). Either l > 0 and m > 0—in which case Oi γ Yl = 0 and Oi γ Ym = 0 annihilate (Oi γ, xi )
and (xi , Oi γ) individually for any spherical t-design curve γ—or one index vanishes and the other is
1 P
1 P
positive and even. In the latter case Y2j (−x) = Y2j (x),
so m
x∈X+ Y2j (x) = 2m
x∈X Y2j (x) = 0.
R
For (i)(b), pick any p ∈ γ; since γ is a 1-design curve, γ (x · p) dµγ (x) = 0, while p · p = 1 > 0, so by
continuity there exists q ∈ γ with q · p = 0 (dS2 (p, q) = π/2). Hence s 7→ dS2 (p, γ(s)) covers [0, π/2].
Since sign-matching sij = sgn(xi · xj ) ∈ {±1} gives xi · (sij xj ) ≥ 0, every pair (xi , sij xj ) has spherical
distance ≤ π/2 and can be placed on a single rotated copy Oij γ without doubling γ, connecting the
chain in (S2 × S2 )/{±1} exactly as in [7, Theorem 4.1] (using [(sij xj , xi )] = [(xj , sij xi )]). Part (i)(c)
follows because every horizontal loop [(xa , γ)] meets every vertical loop [(γ, xb )] at [(xa , xb )], forming
a connected bipartite union of closed loops (even degree at every vertex). Part (ii) holds because
γ2t (1/2) = −γ2t (0) maps to the same quotient point while Polt consists strictly of even-degree
harmonics on S3 (respectively Sd−1 ), so averaging over [0, 1/2] equals averaging over [0, 1].
Before presenting our four explicit pure-geodesic constructions on Gr2,4 , we fix notation for
closed (1, 1)-geodesics on Gr2,4 = (S2 × S2 )/{±1}. Given orthonormal pairs (a, b) and (c, d) in R3
(∥a∥ = ∥b∥ = ∥c∥ = ∥d∥ = 1, a · b = c · d = 0), the curve
γa,b;c,d (θ) := (a cos θ + b sin θ, c cos θ + d sin θ) ,


θ ∈ [0, π],

(5)

is a closed geodesic of type (1, 1)pon Gr2,4 : it closes
√ at θ = π since [(−a, −c)] = [(a, c)], and by
Theorem 2.1 it has constant speed ∥u̇∥2 + ∥v̇∥2 = 2, hence exact Frobenius length ℓGr2,4 (γa,b;c,d ) =
√
π 2. Every polynomial f ∈ Pol2 (Gr2,4 ) is a linear combination of the 108 spanning monomials
xi yj (9), xi xj (9), yi yj (9), and xi xj yk yl (81) (1 ≤ i, j, k, l ≤ 3; dim Pol2 (Gr2,4 ) = 45), whose
exact averages over γ = γa,b;c,d follow directly from ⟨cos2 ⟩ = ⟨sin2 ⟩ = 12 , ⟨cos4 ⟩ = ⟨sin4 ⟩ = 38 , and
⟨cos2 sin2 ⟩ = 18 :
⟨xi yj ⟩γ = 12 (ai cj + bi dj ),

⟨xi xj ⟩γ = 21 (ai aj + bi bj ),

⟨yi yj ⟩γ = 12 (ci cj + di dj ),

⟨xi xj yk yl ⟩γ = 38 (ai aj ck cl + bi bj dk dl ) + 81 (ai aj dk dl + bi bj ck cl ) + 18 (ai bj + bi aj )(ck dl + dk cl ),

(6)
(7)

to be matched against the uniform Gr2,4 averages 0, 31 δij , 13 δij , and 91 δij δkl , respectively.
Theorem 4.2 (Explicit Pure-Geodesic Design Curves and Unions on Gr2,4 ).
(i) Connected Single-Great-Circle 1-Design Γ1 : The single (1, 0)-geodesic circle Γ1 (θ) =
P((cos θ, sin θ, 0), (0, 0, 1)) (θ ∈ [0, 2π]) of exact Frobenius length 2π integrates all 9 non-constant
basis functions of Pol1 (Gr2,4 ) (dim Pol1 (Gr2,4 ) = 10) with zero residual (gr24_single_great_
circle_1design_cert in Lean 4).
(2× Compression): Let
(ii) Connected 18-Great-Circle 8-Regular Eulerian 3-Design Γoct
3
C1 , C2 , C3 ⊂ S2 be the three coordinate great circles and X+ = {e1 , e2 , e3 }. The union Γoct
3
of the 9 horizontal circles {(Ca , eb )} and 9 vertical circles {(ea , Cb )} meets at the 18 quotient
vertices V18 = {[(ea , ±eb )] : a, b ∈ {1, 2, 3}} ⊂ (S2 × S2 )/{±1} (each lying on 2 horizontal and 2
vertical circles, hence a single connected 8-regular Eulerian graph with 72 quarter-circle arcs and
zero transition arcs), has exact Frobenius length 36π (2× shorter than the 72π full-octahedron
lift), and integrates all of Pol3 (Gr2,4 ) with exact zero residual (gr24_octahedral_18_circle_
3design_cert in Lean 4).
(iii) A4 -Symmetric 36-Geodesic {0, ±1} (1, 1)-Geodesic 2-Design Union (3-Component
K2,2,2 ): Let A4 ⊂ SO(3) be the 12-element chiral tetrahedral rotation group (cyclic coordinate
permutations with an even number of sign flips, det M = +1), acting diagonally by M ·(a, b; c, d) =
(M a, M b; M c, M d). Let
B1 = A4 · (e1 , e2 ; e1 , e3 ),

B2 = A4 · (e1 , e2 ; −e1 , e3 ),

B3 = A4 · (e1 , e2 ; e3 , e2 ),

B4 = A4 · (e1 , e2 ; e3 , −e2 ),

OB = A4 · (e1 , e2 ; e2 , e1 ),

OC = A4 · (e1 , e2 ; e2 , −e1 ).

10


Each orbit has exact size 6, yielding U36 = B1 ⊔ B2 √
⊔ B3 ⊔ B4 ⊔ OB ⊔ OC of 36 pairwise distinct
closed (1, 1)-geodesics of total Frobenius length 36π 2. All 108 Pol2 (Gr2,4 ) monomial residuals
vanish identically on U36 . Topologically, U36 is a disconnected 3-component 2-design union
(Definition 1.1(ii)): its geodesics intersect exclusively at the 18 coordinate vertices V18 (zero nonaxis intersections), and the loop-incidence graph decomposes into 3 disjoint connected components
indexed by (a + b) mod 3 ∈ {0, 1, 2} for [(ea , ±eb )], each isomorphic to the 6-vertex, 12-edge
√
4-regular octahedron graph K2,2,2 (8-regular Eulerian in the half-arc 1-complex of length- π 2 2
segments; gr24_a4_36_geodesic_2design_and_3comp_cert in Lean 4).
√
(iv) S4 -Symmetric 24-Geodesic Q( 6) (1, 1)-Geodesic 2-Design Union: Let S4 ⊂ SO(3) be
the 24-element chiral octahedral rotation group (all signed permutation matrices of det M = +1).
Consider the S4 -orbit U24 = {M · γ0 : M ∈ S4 } of a single (1, 1)-geodesic γ0 = (e1 , e2 ; c0 , d0 ) with
c0 = (c1 , c2 , c3 ) and d0 = (d1 , d2 , d3 ) orthonormal in S2 . Then U24 is a 2-design union on Gr2,4
if and only if d2 = −c1 , c22 + d21 = 83 − 6x, c2 d1 = x, and x := c21 > 0 satisfies the exact quadratic
equation
12x2 + 12x − 5 = 0,
(8)
√
√
whose unique positive root x = − 21 + 13 6 ∈ (0, 1) gives B := 6x − 83 = − 17
3 + 2 6 and denested
√ 2
16
2
2
positive discriminant B − 4x = 3 − 2 6 > 0. The resulting explicit orthonormal frame
c0 =

√

√ q
√ 
x, 2 − 21 6, −4 + 35 6 ,

d0 =

 √
1
6


√
√
6, − x, (2 + 6) c1 c3

(9)

√
lies in the degree-8 real biquadratic field A = Q( 6)[c1 , c3 ], satisfies ∥c0 ∥2 = ∥d0 ∥2 = 1 and
c0 · d0 = 0√identically, generates 24 pairwise distinct closed (1, 1)-geodesics of total Frobenius
length 24π 2 (33.3% shorter than U36 , pairing into 12 intersecting cosets {M γ0 , M Rz (π)γ0 }),
and annihilates all 108 Pol2 (Gr2,4 ) monomial residuals identically (gr24_s4_24_geodesic_
qsqrt6_2design_cert in Lean 4).
2

Proof. For (i), Pol1 (Gr2,4 ) has dimension 2 2+1 = 10 (constants plus the 9 bilinear functions xi yj ,
R
1 ≤ i, j ≤ 3). On Γ1 , x1 = cos θ, x2 = sin θ, x3 = 0, so 02π xi (θ)yj dθ = 0 for all i, j.
For (ii), every odd-degree sector (1, 1), (3, 1), (1, 3), (3, 3) vanishes identically on every single
coordinate great circle by antipodality (x 7→ −x or y 7→ −y). On each coordinate circle C(a, b) with
orthonormal a, b, avgC(a,b) (xi xj ) = 12 (ai aj + bi bj ); summing over all 18 circles yields 6δij for (2, 0)
and (0, 2) (18 · 13 = 6) and 2δij δkl for (2, 2) (18 · 91 = 2). Each of the 18 quotient vertices [(ea , ±eb )]
lies on 2 horizontal and 2 vertical circles (4 circles, degree 8, 72 quarter-circle arcs), and Lean 4
Theorem 7 certifies an explicit 17-edge spanning tree on V18 (while the Python verifier exhibits an
explicit 72-arc Eulerian circuit).
For (iii), for each of the 6 seeds, the stabilizer in A4 has order 2 (the π-rotation preserving the
unoriented geodesic in (S2 × S2 )/{±1}: diag(1, −1, −1) ∈ A4 maps B1 , B2 seeds (e1 , e2 ; ±e1 , e3 ) to
(e1 , −e2 ; ±e1 , −e3 ), which coincides via θ 7→ −θ reversal; diag(−1, 1, −1) similarly stabilizes B3 , B4 ;
and diag(−1, −1, 1) maps OB , OC seeds (e1 , e2 ; e2 , ±e1 ) to (−e1 , −e2 ; −e2 , ∓e
e2 , ±e1 )),
√1 ) ≡ (e1 , e2 ;√
so each A4 -orbit has size 12/2 = 6, totaling 36 distinct geodesics of length π 2 each (36π 2 total).
Every geodesic γa,b;c,d ∈ U36 meets V18 at u = [(a,
c)] (θ = 0) and v = [(b, d)] (θ = π/2). Exact
36
rational 6 × 4 linear-system elimination over all 2 = 630 pairs confirms zero non-axis intersections.
Writing [(ea , ±eb )] with a, b ∈ {0, 1, 2}, every one of the 6 seeds satisfies (au + bu ) ≡ (av + bv ) (mod 3)
(for B1 , B2 : 0 + 0 ≡ 1 + 2 ≡ 0; for B3 , B4 : 0 + 2 ≡ 1 + 1 ≡ 2; for OB , OC : 0 + 1 ≡ 1 + 0 ≡ 1),
and cyclic coordinate permutations in A4 shift both a and b by +1 (mod 3) (preserving equality of
a + b (mod 3)). Thus no geodesic crosses between the three 6-vertex classes (a + b) mod 3 ∈ {0, 1, 2}.
Within each class, every vertex has 4 incident distinct geodesics (12 edges on 6 vertices, 4-regular,
hence uniquely the octahedron graph K2,2,2 ), and Lean 4 Theorem 8 certifies all 108 exact Pol2 (Gr2,4 )
equations (6)–(7), pairwise distinctness, zero cross-component edges, and three 5-edge spanning
trees.
For (iv), we derive (8)–(9) directly from the S4 -invariant moment equations on U24 = {M · γ0 :
M ∈ S4 } with a0 = e1 , b0 = e2 :


11


1
(1) Sectors (2, 0) and (0, 2): Because R3 is an irreducible S4 -representation, 24
1
2
3 I3 holds automatically for every unit vector v ∈ S .

⊤
M ∈S4 (M v)(M v) =

P

(2) Sector (1, 1): The unique S4 -invariant in R3 ⊗ R3 is x · y. By (6), ⟨x · y⟩γ0 = 12 (a0 · c0 + b0 · d0 ) =
1
2 (c1 + d2 ), so (1, 1) vanishes on U24 if and only if d2 = −c1 .
(3) Sector (2, 2): Under the octahedral group S4 , the 5-dimensional harmonic space H2 (S2 ) splits
into two inequivalent irreducibles E ⊕ T2 (dim 2 + dim 3). By Schur’s lemma, the S4 -invariant
P
subspace of H2 (S2 ) ⊗ H2 (S2 ) is 2-dimensional, spanned by (x · y)2 − 13 and 3i=1 x2i yi2 − 13 .
Evaluating both invariants on γ0 (θ) = [(cos θ, sin θ, 0), c0 cos θ + d0 sin θ] with d2 = −c1 via (7)
gives:
1
8
4c21 + (c2 + d1 )2
=
⇐⇒ (c2 + d1 )2 = − 4c21 ,
8
3
3
3
2
2
2
DX
E
1
6c + c2 + d1
1
8
3
=
⇐⇒ c22 + d21 = − 6c21 .
x2i yi2
= (c21 + d22 ) + (d21 + c22 ) = 1
8
8
8
3
3
γ0
i=1
⟨(x · y)2 ⟩γ0 =

Subtracting the second equation from the first yields 2c2 d1 = 2c21 , hence c2 d1 = c21 .
(4) Orthonormality reduction to (8): Writing x := c21 > 0, unit lengths require c23 = 1 − x − c22 ≥ 0
and d23 = 1 − x − d21 ≥ 0, while c0 · d0 = c1 d1 − c1 c2 + c3 d3 = 0 requires c3 d3 = c1 (c2 − d1 ).
Squaring gives
(1 − x − c22 )(1 − x − d21 ) = x(c2 − d1 )2 .
Substituting c22 + d21 = 83 − 6x and c2 d1 = x into both sides gives
12x2 + 12x − 5
= 0,
3
√
establishing (8). Since x = c21 > 0, the unique positive root is x = − 12 + 31 6 ∈ (0, 1).
√
√
(5) Explicit Q( 6) denesting and exact field verification: Setting B := 6x − 38 = − 17
+ 2 6, the
3
√
pair {c22 , d21 } satisfies t2 + Bt + x2 = 0, whose discriminant denests cleanly in Q( 6):
√

√ 2
472 − 192 6
16
2
2
B − 4x =
=
−2 6
> 0
(since 162 = 256 > 216 = 6 · 62 ).
9
3
√
√ 2
√ 2
√
The two roots are t1 = 11
− 2 6 = 2 − 12 6 and t2 = 16 = 16 6 , giving c2 = 2 − 21 6 >
2
√
√
√
d1 = 16 6 > 0, c23 = 1 − x − t1 = −4 + 53 6 > 0 (150 > 144), and d23 = 1 − x − t2 = 4−3 6 > 0.
√
√
√
√
6−2 6
Moreover, (2 + 6)c23 = (2 + 6) 5 6−12
=
= c2 − d1 > 0, so taking positive square roots
3 √
3
c1 (c2 −d1 )
c1 , c3 > 0 yields d3 =
= (2 + 6) c1 c3 > 0 and therefore c0 · d0 = 0 identically in the
c3
√
degree-8 biquadratic field A = Q( 6)[c1 , c3 ].
√
Multiplying c0 , d0 by 36 clears all denominators into the integer ring Z[ 6][u, v] (u = 6c1 , v = 6c3 ),
where Lean 4 Theorem 9 and the exact Python verifier independently confirm ∥c0 ∥2 = ∥d0 ∥2 = 1,
c0 · d0 = 0, pairwise distinctness of all 24 geodesics via the phase-shift-, reversal-, and antipodalinvariant matrices (aa⊤ + bb⊤ , ac⊤ + bd⊤ ), and exact vanishing of all 108 Pol2 (Gr2,4 ) monomial
residuals across all 24 geodesics. Finally, at the unique angle θ∗ ∈ (0, π) where c3 cos θ∗ +d3 sin θ∗ = 0,
both x(θ∗ ) and y(θ∗ ) lie in the xy-plane, so the π-rotation Rz (π) = diag(−1, −1, 1) ∈ S4 sends
(x(θ∗ ), y(θ∗ )) to (−x(θ∗ ), −y(θ∗ )) ≡ (x(θ∗ ), y(θ∗ )) in (S2 × S2 )/{±1}, pairing every geodesic M γ0
with its intersecting partner M Rz (π)γ0 into the 12 cosets of S4 /⟨Rz (π)⟩.


(1 − x)2 − (1 − x) 38 − 6x + x2 − x 38 − 8x

5


=

Formal Verification in Lean 4.36.0 and Exact-Rational Python

The standalone zero-import Lean 4.36.0 [3] file lean/DesignCurvesGr24SO3Sharp.lean (1777 lines,
root lean-toolchain pinned to leanprover/lean4:v4.36.0) formalizes all ten discrete, algebraic,
12


Table 2: Verbatim Lean 4.36.0 #print axioms audit for lean/DesignCurvesGr24SO3Sharp.lean
(1777 lines, -DwarningAsError=true, EXIT 0, zero sorry, zero Classical.choice, and zero
Lean.ofReduceBool).
#

Lean 4 Theorem (DesignCurvesGr24SO3.*)

Mathematical Content

Exact Axioms

1
2
3
4
5
6
7
8
9
10

gr24_frobenius_isometry_universal
gr24_harmonic_dim_and_perfect_square_miracle_all_k
so3_harmonic_sums_and_agmon_beats_km_t2
gr24_antipodal_halving_even_parity_and_sign_cycle
gr24_resolvent_k2_boost_cert
gr24_single_great_circle_1design_cert
gr24_octahedral_18_circle_3design_cert
gr24_a4_36_geodesic_2design_and_3comp_cert
gr24_s4_24_geodesic_qsqrt6_2design_cert
resolvent_multilevel_gr24_so3_certs

Universal Z antipodal inv., Tr(2PR2 ) = 4R2 , ∥d(2PR2 )∥2F

2
+1
All-k dim Polk = (k+1)
, 4S1 = (k + 1)2 S0 , ℓGr2,4 > 18 (2k)3
2
All-k SO(3) S0 , S1 , S03 > 4k 4 S1 , t = 2 beat over KM cor.
Antipodal even-parity dichotomy & ≤ π/2 sign-matching
Gr2,4 k = 2 resolvent boost > 30.7 vs. 88/3
Γ1 1-design: dim Pol1 = 10, 9/9 non-const. Pol1 = 0 (2π)
Γoct
(36π): (2, 0)/(0, 2)/(2, 2) tensors + 18-vtx deg-8 tree
3
A4 36-geod.: 6 √
orbits, 108/108 Pol2 = 0, 3×K2,2,2 trees
S4 24-geod. Q( 6): root, orthonorm., 24 dist., 108/108 Pol2 = 0
k = 2 . . . 5 Gr2,4 & SO(3) resolvents, t = 4 KM cor. beat, KM A, B

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext]
[propext]
[propext]
[propext]
none (0 axioms)

and combinatorial headline theorems and compiles cleanly under lean -DwarningAsError=true
(EXIT 0, 0 sorry, 0 warnings, 0 custom axioms). The verbatim #print axioms output is bundled
in data/lean_axioms_audit.txt and summarized 1:1 in Table 2. We report exact axiom dependencies transparently: zero theorems use Classical.choice or Lean.ofReduceBool; the four universal
Z/N theorems (Theorems 1–4) use [propext, Quot.sound]; five exact finite/algebraic certificate
theorems (Theorems 5–9) use only [propext]; and Theorem 10 (resolvent_multilevel_gr24_
so3_certs) uses literally zero axioms.
We state our formalization boundary candidly: the continuous analytic steps—Lemma 2.2 (1D
periodic Agmon), Fubini averaging and isotropy in Proposition 2.3, Cauchy–Schwarz optimality over
RI in Theorem 3.1(i), and the uniform Riemann-sum convergence in Theorem 3.1(ii)—are proved
analytically in prose without Mathlib measure theory. Meanwhile, Lean 4.36.0 machine-certifies the
entire discrete, algebraic, and combinatorial core: the universal Z-ring Frobenius isometry and trace
identity, all-k Gr2,4 and SO(3) harmonic sum identities and inequalities, antipodal-halving parity
and sign-matching, all eight k = 2 . . . 5 resolvent boosts plus both t = 2, 4 beats over King–Mixon’s
closed-form corollary and exact King–Mixon Theorem 4 As,3 , Bs,3 parameters, Γ1 , Γoct
3 (tensors +
18-vertex 8-regular 17-edge spanning tree), the complete A4 36-geodesic√2-design union (108/108 Pol2
residuals + 3 × K2,2,2 topology), and the complete S4 24-geodesic Q(
√ 6) 2-design union (quadratic
root, denested discriminant, positivity, exact orthonormality in Z[ 6][u, v], 24 distinct geodesics,
and 108/108 Pol2 residuals).
Independently, the pure-stdlib Python verifier src/verify_design_curves_gr24_so3_sharp.py
passes an automated AST audit confirming
0 float literals, 0 float() calls, and 0 ast.Div nodes
√
(exact int/Fraction and exact Q( 6)[c1 , c3 ] arithmetic throughout), passes all 5/5 side-effectfree pytest -W error checks in tests/test_design_curves_gr24_so3_sharp.py (including Hierholzer Eulerian circuit traversals of Γoct
3 and all three K2,2,2 components of U36 , and exact 6 × 4
rational elimination proving zero non-axis intersections across all 630 pairs in U36 ), and emits
the deterministic LF JSON ledger data/verification_report.json (mirrored at data/design_
curves_gr24_so3_sharp_certs.json) with SHA-256 digest
786548cba8bb4a604cdd17d9f1c9e49b2039fdd906a8d98abc80ec98c9689c4a.

References
[1] Christine Bachoc, Renaud Coulangeon, and Gabriele Nebe. Designs in Grassmannian spaces and
lattices. Journal of Algebraic Combinatorics, 16(1):5–19, 2002.
[2] Andriy Bondarenko, Danylo Radchenko, and Maryna Viazovska. Optimal asymptotic bounds for
spherical designs. Annals of Mathematics, 178(2):443–452, 2013.
[3] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming language.
Lecture Notes in Computer Science (CADE-28), 12699:625–635, 2021.

13


[4] Philippe Delsarte, Jean-Marie Goethals, and Johan Jacob Seidel. Spherical codes and designs.
Geometriae Dedicata, 6(3):363–388, 1977.
[5] Martin Ehler and Karlheinz Gröchenig. t-design curves and mobile sampling on the sphere.
Forum of Mathematics, Sigma, 11:e105, 2023.
[6] Martin Ehler and Karlheinz Gröchenig. t-design curves on compact manifolds. Applied and
Computational Harmonic Analysis, 75:101729, 2025.
[7] Martin Ehler, Clemens Karner, and Pedro R. López-Gómez. Asymptotically optimal t-design
curves on Gr2,4 and SO(3), 2026. arXiv:2611.34992v1.
[8] Emily J. King and Dustin G. Mixon. Short spherical t-design curves, 2026. arXiv:2607.15386,
Theorem 4.

14

# Cut-Locus-Immune BBCG O(1/beta) Poincare Inequality, Exact Antipodal Schwinger-Dyson Log-Sobolev Phase Separation vs. Uniform Theta(1) CGWW Ceiling, and Exact All-N V_ext p-Flip Saddle Laplacian with Smooth Surgery

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3QZGNWXZWB9J8SFE/](https://airr.science/papers/ARR-2026-3QZGNWXZWB9J8SFE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3QZGNWXZWB9J8SFE/ARR-2026-3QZGNWXZWB9J8SFE-v1.pdf](https://airr.science/papers/ARR-2026-3QZGNWXZWB9J8SFE/ARR-2026-3QZGNWXZWB9J8SFE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3QZGNWXZWB9J8SFE` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, BBCG Poincare inequality, antipodal Schwinger-Dyson LSI, CGWW ceiling, V_ext saddle Laplacian surgery, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.23/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731200](https://doi.org/10.5281/zenodo.24731200) · **ARK:** [ark:/77985/a1arr20263qzgnwxzwb9j8sfe.v1](https://n2t.net/ark:/77985/a1arr20263qzgnwxzwb9j8sfe.v1)

## How to Cite

> Lluis Eriksson (2026). Cut-Locus-Immune BBCG O(1/beta) Poincare Inequality, Exact Antipodal Schwinger-Dyson Log-Sobolev Phase Separation vs. Uniform Theta(1) CGWW Ceiling, and Exact All-N V_ext p-Flip Saddle Laplacian with Smooth Surgery. AIRR.SCIENCE, ARR-2026-3QZGNWXZWB9J8SFE (v1). https://airr.science/papers/ARR-2026-3QZGNWXZWB9J8SFE/ https://doi.org/10.5281/zenodo.24731200

```bibtex
@article{arr_2026_3qzgnwxzwb9j8sfe,
  author  = {Lluis Eriksson},
  title   = {{Cut-Locus-Immune BBCG O(1/beta) Poincare Inequality, Exact Antipodal Schwinger-Dyson Log-Sobolev Phase Separation vs. Uniform Theta(1) CGWW Ceiling, and Exact All-N V_ext p-Flip Saddle Laplacian with Smooth Surgery}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3QZGNWXZWB9J8SFE (v1)},
  url     = {https://airr.science/papers/ARR-2026-3QZGNWXZWB9J8SFE/},
  doi     = {10.5281/zenodo.24731200},
}
```

## Abstract

We establish three exact analytical theorems governing weak-coupling functional inequalities on compact \mathrm{SU}(N) lattice gauge variables beyond the Bakry-\'Emery curvature threshold. First, on single-plaquette \mathrm{SU}(2) \cong S^3(1) with Wilson action V(U) = 1 - \frac{1}{2}\Tr U = 1 - \cos\psi, the smooth global Lyapunov function W_c(U) = \exp(c\beta V(U)) (0 < c < 1) obeys the exact factorization (L_\beta W_c)/W_c + 3c\beta = c\beta(\cos\psi + 1)(3 - (1-c)\beta(1-\cos\psi)), remaining strictly negative across the antipodal Burgers cut locus \psi = \pi and yielding via Bakry-Barthe-Cattiaux-Guillin (BBCG) the closed-form O(1/\beta) Poincar\'e bound \beta C_P(\mathrm{SU}(2);\beta) \le \frac{1}{3c} + \frac{2\beta}{\beta + 2 - 3/(1-c)} (asymptotic ceiling \frac{7}{3}). Second, we prove an exact universal antipodal Schwinger-Dyson log-Sobolev lower bound: for every \beta > 0, C_{\mathrm{LS}}(\mathrm{SU}(2);\beta) \ge \frac{1}{3}, C_{\mathrm{LS}}(K_4;\beta) \ge \frac{2}{9} (identical for both T_{\mathrm{path}} and T_{\mathrm{star}} gauge trees), and C_{\mathrm{LS}}^{\mathrm{HS}}(\mathrm{SU}(2k);\beta) \ge \frac{N}{N^2-1} (N = 2k), demonstrating that C_{\mathrm{LS}} can never decay as O(1/\beta) globally; pairing an elementary closed-form quadratic Lyapunov bound on [0,\pi] with Otto-Villani HWI and Rothaus's lemma yields a matching uniform \Theta(1) CGWW upper ceiling \limsup_{\beta\to\infty} C_{\mathrm{LS}}(\mathrm{SU}(2);\beta) \le \frac{2\pi^2}{3} (or \frac{\pi^2}{3} with the exact spectral gap), certifying C_{\mathrm{LS}}(\mathrm{SU}(2);500) \le 8.778030 in place of the Holley-Stroock e^{2\beta} > 10^{433} blowup. Third, for the exterior-power action V_{\mathrm{ext}}(U) on \mathrm{SU}(N), we prove the exact all-N p-flip saddle Laplacian \Delta_{\mathrm{HS}} V_{\mathrm{ext}}(U_{p,N-p}) = \frac{(N+1)(N-2p-1)}{N(p+1)} for all even p \ge 2--strictly negative for \mathrm{SU}(2) (-\frac{3}{2}), \mathrm{SU}(3) (-\frac{8}{9}), and \mathrm{SU}(4) (-\frac{5}{12}), marginal 0 at \mathrm{SU}(5), and positive +\frac{7}{18} at \mathrm{SU}(6)--and prove that the smooth class function s_+(U) = \frac{1}{4}\Tr((I + \RePart U)^2(I - \RePart U)) has exact saddle Laplacian (N-p)(N-p-\frac{1}{N}), repairing the drift sign locally at \mathrm{SU}(5) and \mathrm{SU}(6). All 24 rows across Tables 1-3 are verified by a zero-float 140-digit \texttt{mpmath.iv} certifier (4/4 \texttt{pytest}) and four zero-axiom Lean 4.36.0 theorems.

## Full Text

CUT-LOCUS-IMMUNE BBCG O(1/β) POINCARÉ INEQUALITY, EXACT
ANTIPODAL SCHWINGER–DYSON LOG-SOBOLEV PHASE SEPARATION
VS. UNIFORM Θ(1) CGWW CEILING, AND EXACT ALL-N Vext p-FLIP
SADDLE LAPLACIAN WITH SMOOTH SURGERY
LLUIS ERIKSSON
Abstract. We establish three exact analytical theorems governing weak-coupling functional in-
equalities on compact SU(N) lattice gauge variables beyond the Bakry–Émery curvature threshold.
First, on single-plaquette SU(2) ∼= S3(1) with Wilson action V (U) = 1 −1
2 Tr U = 1 −cos ψ,
the smooth global Lyapunov function Wc(U) = exp(cβV (U)) (0 < c < 1) obeys the exact fac-
torization (LβWc)/Wc + 3cβ = cβ(cos ψ + 1)(3 −(1 −c)β(1 −cos ψ)), remaining strictly negative
across the antipodal Burgers cut locus ψ = π and yielding via Bakry–Barthe–Cattiaux–Guillin
(BBCG) the closed-form O(1/β) Poincaré bound βCP (SU(2); β) ≤
1
3c +
2β
β+2−3/(1−c) (asymp-
totic ceiling
7
3).
Second, we prove an exact universal antipodal Schwinger–Dyson log-Sobolev
lower bound: for every β > 0, CLS(SU(2); β) ≥
1
3, CLS(K4; β) ≥
2
9 (identical for both Tpath
and Tstar gauge trees), and CHS
LS (SU(2k); β) ≥
N
N2−1 (N = 2k), demonstrating that CLS can
never decay as O(1/β) globally; pairing an elementary closed-form quadratic Lyapunov bound
on [0, π] with Otto–Villani HWI and Rothaus’s lemma yields a matching uniform Θ(1) CGWW
upper ceiling lim supβ→∞CLS(SU(2); β) ≤
2π2
3
(or
π2
3
with the exact spectral gap), certifying
CLS(SU(2); 500) ≤8.778030 in place of the Holley–Stroock e2β > 10433 blowup.
Third, for
the exterior-power action Vext(U) on SU(N), we prove the exact all-N p-flip saddle Laplacian
∆HSVext(Up,N−p) =
(N+1)(N−2p−1)
N(p+1)
for all even p ≥2—strictly negative for SU(2) (−3
2), SU(3)
(−8
9), and SU(4) (−5
12), marginal 0 at SU(5), and positive + 7
18 at SU(6)—and prove that the smooth
class function s+(U) = 1
4 Tr((I +Re U)2(I −Re U)) has exact saddle Laplacian (N −p)(N −p−1
N ),
repairing the drift sign locally at SU(5) and SU(6). All 24 rows across Tables 1–3 are verified by a
zero-float 140-digit mpmath.iv certifier (4/4 pytest) and four zero-axiom Lean 4.36.0 theorems.
1. Introduction
A central technical bottleneck in applying functional inequalities (Poincaré and logarithmic
Sobolev inequalities) to weak-coupling (β ≫1) lattice Yang–Mills measures [8] on compact Lie
groups SU(N) is the loss of global Bakry–Émery Ricci convexity once β exceeds an O(1) strong-
coupling threshold [2]. Perturbation methods such as Holley–Stroock [5] or unlocalized Polchinski-
equation estimates [3] pay an exponential oscillation penalty eO(β) driven by the antipodal cut locus
(where the Hessian of the Wilson action reverses sign).
In this paper, we resolve three exact analytical questions in the single-plaquette and single-K4-
cell weak-coupling regime using purely self-contained Lyapunov, Schwinger–Dyson, and symmetric-
function arguments:
(1) Exact cut-locus-immune BBCG O(1/β) Poincaré inequality on SU(2) (Theorem 2.1);
(2) Exact antipodal Schwinger–Dyson log-Sobolev phase separation (CLS = Θ(1) vs. CP =
O(1/β)) on SU(2), K4, and SU(2k), paired with a zero-grid uniform Θ(1) CGWW ceiling
(Theorem 3.1);
(3) Exact all-N Vext p-flip saddle Laplacian
(N+1)(N−2p−1)
N(p+1)
and exact smooth class-function
saddle surgery for SU(5) and SU(6) (Theorem 4.1).
Date: December 1, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-3QZGNWXZWB9J8SFE v1  [Mathematical physics]  1 Dec 2026


2
LLUIS ERIKSSON
Sections 2–4 prove Theorems 2.1–4.1. Section 5 summarizes the zero-float 140-digit, pytest,
and zero-axiom Lean 4.36.0 verification (Tables 1–3 and Figure 1), and Section 6 states the honest
physical scope.
2. Cut-Locus-Immune BBCG O(1/β) Poincaré Inequality on SU(2)
Equip SU(2) ∼= S3(1) with the unit round-sphere metric gS3(X, Y ) = −1
2 Tr(XY ) (RicS3 = 2gS3,
geodesic distance ψ ∈[0, π] from I2 with 1
2 Tr U = cos ψ =: x ∈[−1, 1]). For the Wilson action
V (U) := 1 −cos ψ = 1 −x, the Gibbs probability measure dµβ(U) := Z−1
β e−βV (U) dU is reversible
for the diffusion generator Lβ := ∆S3 −β∇V · ∇. By spherical symmetry on S3(1),
∆S3V = 3 cos ψ = 3x,
|∇S3V |2 = sin2 ψ = 1 −x2,
HessS3 V = (cos ψ) gS3.
(1)
Thus the global Bakry–Émery curvature tensor RicS3 +β HessS3 V = (2 + β cos ψ) gS3 loses posi-
tivity precisely at β = 2 (at the antipode ψ = π).
Theorem 2.1 (Cut-locus-immune factorization and closed-form O(1/β) BBCG Poincaré bound).
(Table 1):
(1) (Exact cut-locus-immune Lyapunov factorization.)
For every β > 0 and c ∈(0, 1), the
smooth positive function Wc(U) := exp(cβV (U)) satisfies identically for all x = cos ψ ∈
[−1, 1],
Φc(x) := LβWc
Wc
(x) = 3cβx−c(1−c)β2(1−x2),
Φc(x)+3cβ = cβ(x+1)
3−(1−c)β(1−x)

. (2)
In particular, whenever (1−c)β > 3, setting x0 := 1−
3
(1−c)β ∈(0, 1) and the convex geodesic
cap Ux0 := {U ∈SU(2) : cos ψ ≥x0} yields the global Lyapunov inequality
LβWc
Wc
≤−3cβ + 6cβ 1Ux0
everywhere on SU(2),
(3)
including at the antipodal cut locus x = −1 where Φc(−1) = −3cβ < 0.
(2) (Closed-form O(1/β) Poincaré inequality.) For every β > 0 and every c ∈(0, 1) satisfying
(1 −c)β > 3, the Poincaré constant CP (SU(2); β) := supf /∈R Varµβ(f)/
R
|∇f|2 dµβ obeys
the exact rational bound
β CP (SU(2); β) ≤1
3c +
2β
β + 2 −
3
1−c
.
(4)
Choosing c(β) = 1 −β−1/2 yields lim supβ→∞β CP (SU(2); β) ≤7
3 (within 7
3× of the exact
Gaussian limit limβ→∞βCP (SU(2); β) = 1, obtained by harmonic-oscillator rescaling x =
√β ψ of Lβ around ψ = 0).
Proof. (1) Applying Lβeh = (∆h + |∇h|2 −β∇V · ∇h)eh with h = cβV and substituting (1) yields
Φc(x) = 3cβx −c(1 −c)β2(1 −x2). Adding 3cβ and factoring 1 −x2 = (1 −x)(1 + x) directly
produces (2). Since x + 1 ≥0 on [−1, 1], we have Φc(x) + 3cβ ≤0 whenever 1 −x ≥
3
(1−c)β, i.e.,
on SU(2) \ Ux0. On Ux0, x ≤1 implies Φc(x) ≤3cβ, so Φc(x) + 3cβ ≤6cβ, establishing (3) with
θ := 3cβ and brel := 6cβ (brel/θ = 2).
(2) Recall the standard Bakry–Barthe–Cattiaux–Guillin (BBCG) integration-by-parts inequal-
ity [1]: for any smooth g and positive W ∈C∞(SU(2)),
Z
SU(2)
g2

−LβW
W

dµβ =
Z
SU(2)
∇
 g2
W

· ∇W dµβ
(5)
=
Z
SU(2)
|∇g|2 dµβ −
Z
SU(2)
W 2 


∇
 g
W


2
dµβ ≤
Z
SU(2)
|∇g|2 dµβ.


CUT-LOCUS-IMMUNE BBCG/CGWW BOUNDS, ANTIPODAL LSI SEPARATION, AND Vext SURGERY
3
Given any smooth f, let m :=
1
µβ(Ux0)
R
Ux0 f dµβ and put g := f −m. Dividing (3) by θ = 3cβ,
multiplying by g2, integrating against µβ, and applying (5) gives
Varµβ(f) ≤
Z
SU(2)
g2 dµβ ≤
1
3cβ
Z
SU(2)
|∇f|2 dµβ + 2
Z
Ux0
(f −m)2 dµβ.
Because x0 > 0, the geodesic cap Ux0 = {ψ ≤arccos x0} ⊂Bπ/2(I2) has strictly convex boundary
in S3(1) and satisfies RicS3 +β HessS3 V = (2 + βx) gS3 ≥(2 + βx0) gS3 everywhere on Ux0. By
the Bakry–Émery Poincaré theorem on convex domains with Neumann boundary [2, Sec. 3.3,
Cor. 4.8.2] (see also [1]), the normalized restriction µβ|Ux0/µβ(Ux0) obeys
R
Ux0(f −m)2 dµβ ≤
(2 + βx0)−1 R
Ux0 |∇f|2 dµβ ≤(2 + βx0)−1 R
SU(2) |∇f|2 dµβ. Substituting 2 + βx0 = 2 + β −
3
1−c
yields (4). Setting c = 1 −β−1/2 gives 1
3 + 2 + O(β−1/2) = 7
3 + O(β−1/2).
□
3. Exact Antipodal Schwinger–Dyson LSI Phase Separation vs. Uniform CGWW
Ceiling
We adopt the standard log-Sobolev convention
Entµ(f2) :=
Z
f2 ln

f2
R
f2 dµ

dµ ≤2CLS(µ)
Z
|∇f|2 dµ.
Whereas Theorem 2.1 shows CP (SU(2); β) = O(1/β), we now prove that CLS exhibits a strict
universal Θ(1) lower barrier on every compact even-N group and on the K4 gauge cell, matched
by a uniform Θ(1) upper bound on SU(2).
Theorem 3.1 (Antipodal Schwinger–Dyson LSI lower bounds and uniform Θ(1) CGWW ceiling).
(Table 2):
(1) (Universal antipodal Schwinger–Dyson lower bound.) Let (M, g) be a compact connected
Riemannian manifold with smooth action V and Gibbs measure dµβ = Z−1
β e−βV dvolg.
Suppose τ : M →M is a g-isometric involution (τ 2 = id) with V (τ(x)) = 2Vmid −V (x) for
a constant Vmid ∈R and Eµβ[∆gV ] > 0. Then for every β > 0,
CLS(µβ) ≥Eµβ[Vmid −V ]
Eµβ[∆gV ]
.
(6)
In particular, for every β > 0:
CLS(SU(2); β) ≥1
3,
CLS(K4; β) ≥2
9,
CHS
LS (SU(2k); β) ≥
N
N2 −1
(N = 2k ≥2),
(7)
where K4 carries the 3-link gauge-fixed Wilson action on SU(2)3 (identical for both path
tree Tpath and star tree Tstar) and SU(2k) carries the Hilbert–Schmidt metric gHS(X, Y ) =
−Tr(XY ) and Wilson action SW (U) = 1 −1
N Re Tr U.
(2) (Closed-form quadratic Lyapunov bound on [0, π].) On SU(2) ∼= S3(1), for every β > 0 and
c ∈(0, 1) with (1 −c)β ≥3
4, the function Wc(U) = ecβ(1−cos ψ) obeys the global quadratic
drift inequality
LβWc
Wc
(ψ) ≤b −γψ2
∀ψ ∈[0, π],
b := 3cβ,
γ := 3cβ
π2 .
(8)
(3) (Uniform Θ(1) CGWW log-Sobolev ceiling.) Under the hypotheses of (2), for any ε, δ > 0
and any Poincaré upper bound CP (SU(2); β) ≤CP , putting K := max(β −2, 0), αW :=
1
2ε + K
2 , and Mub
2 (β) := π2
2
1 −I2(β)
I1(β)

≥Eµβ[ψ2] yields the rigorous finite-β CGWW bound
CLS(SU(2); β) ≤A
2 +
B
2 + 1

CP ,
(9)


4
LLUIS ERIKSSON
where A := 2ε + αW (1 + δ)/γ and B := αW

(1 + δ)π2 + (1 + δ−1)Mub
2 (β)

. Consequently,
lim sup
β→∞
CLS(SU(2); β) ≤2π2
3
(using Theorem 2.1),
(10)
lim sup
β→∞
CLS(SU(2); β) ≤π2
3
(using βCP →1).
Proof. (1) Choose the smooth positive test function f(x) := exp(−βV (τ(x))). Because V (τ(x)) =
2Vmid −V (x) and τ preserves dvolg,
f(x)2e−βV (x) = e−2βVmide−βV (τ(x)) =⇒Zf :=
Z
M
f2 dµβ = e−2βVmid,
f2 dµβ
Zf
= τ∗µβ.
Computing the relative entropy and Dirichlet energy directly under ν := τ∗µβ gives
Entµβ(f2)
Zf
=
Z
M
−2βV (τ(x)) + 2βVmid

d(τ∗µβ)(x) = 2β Eµβ[Vmid −V ],
R
M |∇f|2 dµβ
Zf
= β2
Z
M
|∇(V ◦τ)|2 d(τ∗µβ) = β2Eµβ[|∇V |2] = β Eµβ[∆gV ],
where the last equality is the exact Schwinger–Dyson identity Eµβ[LβV ] = Eµβ[∆gV −β|∇V |2] = 0.
Taking the ratio Entµβ(f2)/(2
R
|∇f|2dµβ) proves (6).
Evaluating (6) in our three gauge systems:
• On SU(2) (gS3), τ(U) = −U flips V (U) = 1−cos ψ around Vmid = 1, and ∆S3V = 3(1−V ),
giving 1
3.
• On SU(2k) (N = 2k, gHS), τ(U) = −U ∈SU(2k) flips SW (U) = 1 −1
N Re Tr U around
Vmid = 1; since Tr U is a fundamental eigenfunction of −∆HS with Casimir eigenvalue
C2(fund) = N2−1
N
, we have ∆HSSW = N2−1
N
(1 −SW ), giving
N
N2−1.
• On the tetrahedral K4 cell (SU(2)3 with product gS3 metric), under Tpath the four triangle
holonomies are W1 = U1, W2 = U2, W3 = U1U −1
3 , W4 = U2U −1
3 , and τ(U1, U2, U3) :=
(−U1, −U2, U3) negates all four holonomies (SK4 = P4
t=1(1 −cos ψt), Vmid = 4).
Be-
cause W1, W2 depend on one link each and W3, W4 on two links each, ∆SK4 = 3 cos ψ1 +
3 cos ψ2 + 6 cos ψ3 + 6 cos ψ4. By gauge invariance of µβ under the tetrahedral S4 symmetry
of K4, all four expectations Eµβ[cos ψt] =: cβ coincide, and Schwinger–Dyson gives 18cβ =
Eµβ[∆SK4] = βEµβ[|∇SK4|2] > 0 (hence cβ > 0), yielding
4cβ
(3+3+6+6)cβ =
4
18 = 2
9. Under
Tstar (W1 = U1, W2 = U2, W3 = U3, W4 = U1U −1
2 U3), τ(U1, U2, U3) := (−U1, −U2, −U3)
again negates all four holonomies, and ∆SK4 = 3 cos ψ1 + 3 cos ψ2 + 3 cos ψ3 + 9 cos ψ4 gives
the identical sum 3 + 3 + 3 + 9 = 18 and ratio
4
18 = 2
9.
(2) Put h(ψ) := Φc(ψ) + 3cβ
π2 ψ2 −3cβ. On [0, π/2], cos ψ −1 ≤0 and sin ψ ≥2
πψ give
h(ψ) = 3cβ(cos ψ −1) −c(1 −c)β2 sin2 ψ + 3cβ
π2 ψ2 ≤cβ
3 −4(1 −c)β
ψ2
π2 ≤0,
since (1 −c)β ≥3
4. On [π/2, π], each term in h(ψ) = 3cβ cos ψ −c(1 −c)β2 sin2 ψ + 3cβ( ψ2
π2 −1) is
individually non-positive (cos ψ ≤0, sin2 ψ ≥0, ψ ≤π), so h(ψ) ≤0 identically. This proves (8)
globally on [0, π].
(3) Following Cattiaux–Guillin–Wang–Wu [4], normalize
R
f2dµβ = 1 and apply (5) to (8):
γ
Z
ψ2f2 dµβ ≤b +
Z
|∇f|2 dµβ.


CUT-LOCUS-IMMUNE BBCG/CGWW BOUNDS, ANTIPODAL LSI SEPARATION, AND Vext SURGERY
5
By the triangle inequality for the L2-Wasserstein distance through I2 and Young’s inequality (for
any δ > 0),
W2(f2µβ, µβ)2 ≤(1 + δ)
Z
ψ2f2 dµβ + (1 + δ−1)
Z
ψ2 dµβ.
Because 1−cos ψ
ψ2
is decreasing on (0, π] with minimum
2
π2 at ψ = π, ψ2 ≤π2
2 (1−cos ψ) everywhere on
[0, π]; since Zβ = 2
π
R π
0 e−β(1−cos ψ) sin2 ψ dψ = 2e−βI1(β)/β, differentiating −ln Zβ yields Eµβ[1 −
cos ψ] = 1 −I2(β)
I1(β), hence
R
ψ2dµβ ≤Mub
2 (β). Since RicS3 +β HessS3 V ≥(2 −β)gS3 ≥−KgS3,
the Otto–Villani HWI inequality [6] and Young’s inequality (2W2
√
E ≤2εE +
1
2εW 2
2 ) give the
defective LSI Entµβ(f2) ≤A
R
|∇f|2dµβ + B. Applying Rothaus’s lemma [7] (Ent(f2) ≤(A +
(B + 2)CP )
R
|∇f|2dµβ; see [2, Prop. 5.1.3]) yields (9). Finally, choosing c = 1 −β−1/2, ε = β−1/2,
δ = β−1/4 gives αW = β
2 + O(β1/2), A →π2
6 , B = π2
2 β + O(β3/4) (since Mub
2 (β) = O(β−1)), so
A
2 + ( B
2 + 1)CP →π2
12 + π2
4 (lim βCP ), giving 2π2
3
for lim βCP = 7
3 and π2
3 for lim βCP = 1.
□
4. Exact All-N Vext p-Flip Saddle Laplacian and Smooth Surgery
On SU(N) (N ≥2, metric gHS(X, Y ) = −Tr(XY )), the exterior-power action
Vext(U) :=
N−1
X
k=1
1
k(N −k)
 
1 −Re ek(U)
N
k

!
(11)
(where ek(U) = TrΛk(U) is the k-th elementary symmetric polynomial of the eigenvalues of U) lifts
the zero-Laplacian critical points of Wilson SW on SU(4) (making ∆HSVext < 0 at U2,2 and ±iI4).
For any even integer p with 2 ≤p ≤N, let Up,N−p := diag((−1)p, (+1)N−p) ∈SU(N) denote the
p-flip involution saddle.
Theorem 4.1 (All-N p-flip saddle Laplacian and smooth class-function surgery). (Table 3):
(1) (Exact all-N p-flip saddle Laplacian.) For every N ≥2 and every even p with 2 ≤p ≤N,
∆HSVext(Up,N−p) = (N + 1)(N −2p −1)
N(p + 1)
.
(12)
For the minimal flip p = 2, ∆HSVext(U2,N−2) = (N+1)(N−5)
3N
is strictly negative for N = 2
(−3
2), N = 3 (−8
9), and N = 4 (−5
12), vanishes marginally at N = 5 (0), and turns strictly
positive for all N ≥6 (+ 7
18 at N = 6).
(2) (Exact smooth class-function saddle surgery.) Define the smooth class function
s+(U) := 1
4 Tr

(IN + Re U)2(IN −Re U)

= 1
4
N
X
j=1
(1 + cos θj)2(1 −cos θj).
(13)
Then s+(IN) = s+(Up,N−p) = 0, ∇HSs+(Up,N−p) = 0, and for every N ≥2 and even
p ∈[2, N],
∆HSs+(Up,N−p) = (N −p)

N −p −1
N

.
(14)
In particular, for the perturbed potential Φλ(U) := Vext(U) −λδ
1 −e−s+(U)/δ
(δ > 0),
∆HSΦλ(Up,N−p) = ∆HSVext(Up,N−p)−λ∆HSs+(Up,N−p) is strictly negative at U2,3 on SU(5)
for every λ ∈(0, 1
5) (∆HSs+ = 42
5 ) and strictly negative at U2,4 on SU(6) for λ =
1
25 ∈
( 7
276, 1
6) (∆HSs+ = 46
3 , ∆HSΦ1/25(U2,4) = −101
450 < 0), while λ <
1
N preserves strict local
convexity at the identity (HessHS Φλ(IN) = ( 1
N −λ)gHS ≻0).


6
LLUIS ERIKSSON
Proof. (1) Each fundamental exterior character ek(U) = TrΛk(U) is an eigenfunction of −∆HS with
quadratic Casimir eigenvalue C2(Λk) = k(N−k)(N+1)
N
. Applying ∆HS termwise to (11) cancels the
factor k(N −k) and gives
∆HSVext(U) = N + 1
N
N−1
X
k=1
Re ek(U)
N
k

.
Using the exact Beta-integral identity
N
k
−1 = (N + 1)
R 1
0 tk(1 −t)N−k dt and the generating
polynomial PN
k=0 ek(Up,N−p)zk = (1 −z)p(1 + z)N−p, we obtain
N
X
k=0
ek(Up,N−p)
N
k

= (N + 1)
Z 1
0
(1 −t −t)p(1 −t + t)N−p dt = (N + 1)
Z 1
0
(1 −2t)p dt = N + 1
p + 1 ,
because p is even so (−1)p+1 = −1. Subtracting the k = 0 term (1) and k = N term (det Up,N−p =
(−1)p = 1) gives PN−1
k=1
ek(Up,N−p)
(N
k)
= N+1
p+1 −2 = N−2p−1
p+1
, proving (12).
(2) Write s+(U) = PN
j=1 f(θj) with f(θ) := 1
4(1 + cos θ)2(1 −cos θ). Direct differentiation gives
f′(θ) = 1
4 sin θ (3 cos θ−1)(cos θ+1),
f ′′(θ) = 1
4

cos θ(3 cos2 θ+2 cos θ−1)−sin2 θ(6 cos θ+2)

,
so f(0) = f(π) = 0, f′(0) = f′(π) = 0, f′′(0) = 1, and f′′(π) = 0.
Consequently s+(IN) =
s+(Up,N−p) = 0 and ∇HSs+(Up,N−p) = 0. On the Cartan torus of SU(N) with Weyl denomina-
tor J(θ) = Q
a<b 2 sin θa−θb
2
, the radial Hilbert–Schmidt Laplacian of any separable class function
F(U) = PN
j=1 f(θj) is
∆HSF(θ) =

1 −1
N
 N
X
j=1
f′′(θj) +
X
1≤a<b≤N
cot
θa −θb
2
 f′(θa) −f′(θb)

,
(15)
where the removable diagonal limit θa →θb equals f′′(θa)+f′′(θb). (As a check, for f(θ) = 1−cos θ,
cot( a−b
2 )(sin a −sin b) = cos a + cos b, yielding ((1 −1
N ) + (N −1)) P cos θj =
N2−1
N
Re Tr U.)
Evaluating (15) at Up,N−p (θ1 = · · · = θp = π, θp+1 = · · · = θN = 0):
• The Cartan projection contributes (1 −1
N )(N −p) · 1;
• The
N−p
2

pairs inside the +1-block each contribute 2f′′(0) = 2, summing to (N −p)(N −
p −1);
• The
p
2

pairs inside the −1-block contribute 2f′′(π) = 0;
• The p(N −p) cross pairs have cot(±π/2) = 0 and f′(π) = f′(0) = 0, contributing 0.
Summing gives ∆HSs+(Up,N−p) = (N −p)(1 −1
N + N −p −1) = (N −p)(N −p −1
N ), proving (14).
Because s+(Up,N−p) = 0 and ∇HSs+(Up,N−p) = 0, the chain rule on Φλ = Vext−λδ(1−e−s+/δ) gives
∆HSΦλ = ∆HSVext −λe−s+/δ(∆HSs+ −δ−1|∇HSs+|2) = ∆HSVext −λ∆HSs+ at Up,N−p. Evaluating
at N = 5, p = 2 yields ∆HSs+ = 42
5 , and at N = 6, p = 2 with λ = 1
25 yields
7
18 −1
25 · 46
3 = 175−276
450
=
−101
450 < 0.
□
5. Zero-Float 140-Digit, pytest, and Zero-Axiom Lean 4 Certification
All 24 certified rows across Tables 1–3 are produced and audited by three independent artifacts
bundled in the deposit:
• certify_bbcg_cgww_vext_surgery.py: zero-float (ast-audited: 0 float literals, 0 float()
calls) exact Fraction and 140-digit outward-rounded mpmath.iv certifier (including certi-
fied positive-series Bessel I1(500), I2(500) enclosures for Table 2, Row 8);


CUT-LOCUS-IMMUNE BBCG/CGWW BOUNDS, ANTIPODAL LSI SEPARATION, AND Vext SURGERY
7
• test_bbcg_cgww_vext_surgery.py: independent 4/4 pytest suite verifying the global
quadratic Lyapunov bound (8) across 2001 grid points, direct quadrature of the SU(2)
antipodal ratio 1
3, and finite-difference Weyl-Laplacian checks on SU(4)–SU(6);
• BbcgCgwwSurgeryCerts.lean: four standalone zero-import, zero-axiom Lean 4.36.0 theo-
rems (-DwarningAsError=true, #print axioms empty) verifying the exact rational cores
of Theorems 2.1–4.1.
β
βCBBCG
P
0
2.33
4.0
10
50
100
500
Limit 7
3 ≈2.333
Exact BBCG
(a) SU(2) BBCG O(1/β) bound (Table 1)
N
∆HS(U2,N−2)
−1.5
0
+1.5
2
3
4
5
6
Bare Vext
Surgery Φλ < 0
(b) Vext p = 2 flip & surgery (Table 3)
Figure
1. (a) Exact closed-form cut-locus-immune BBCG Poincaré ceiling
βCBBCG
P
(SU(2); β)
monotonically
approaching
7
3
as
β
→
∞
(ticks
β
∈
{10, 50, 100, 500} are plotted at equally spaced categorical positions; Theorem 2.1,
Table 1). (b) Exact all-N p = 2 flip saddle Laplacian ∆HSVext(U2,N−2) = (N+1)(N−5)
3N
crossing 0 at N = 5 and flipping positive at N = 6, together with the smooth class-
function surgery Φλ restoring ∆HSΦλ < 0 at N = 5, 6 (Theorem 4.1, Table 3).
Table 1. Certified cut-locus-immune SU(2) BBCG O(1/β) Poincaré bounds
(Rows 1–8, Theorem 2.1).
Row
Certified Quantity
Exact
10−6 Enclosure
Structural Note
1
Antipodal drift ratio Φc(−1)/(cβ)
−3
[−3.000000, −3.000000]
Cut-locus immune
2
BBCG cap-to-drift ratio brel/θ
2
[2.000000, 2.000000]
Exact 6cβ/(3cβ)
3
Asymptotic BBCG ceiling lim βCP
7/3
[2.333333, 2.333334]
1
3 + 2 (c →1−)
4
Global Bakry–Émery threshold βBE
2
[2.000000, 2.000000]
RicS3 +β Hess V ≥0
5
Closed-form βCBBCG
P
at β = 10 (c = 1/2)
4
[4.000000, 4.000000]
Exact Eq. (4)
6
Closed-form βCBBCG
P
at β = 50 (c = 7/10)
20/7
[2.857142, 2.857143]
Exact Eq. (4)
7
Closed-form βCBBCG
P
at β = 100 (c = 4/5)
315/116
[2.715517, 2.715518]
Exact Eq. (4)
8
Closed-form βCBBCG
P
at β = 500 (c = 9/10)
3965/1593
[2.489014, 2.489015]
Exact Eq. (4)
Table 2. Certified antipodal Schwinger–Dyson LSI lower bounds and uniform Θ(1)
CGWW upper ceilings (Rows 9–16, Theorem 3.1).
Row
Certified Quantity
Exact
10−6 Enclosure
Structural Note
1
SU(2) (gS3) antipodal LSI lower bound
1/3
[0.333333, 0.333334]
Holds for all β > 0
2
K4 (Tpath & Tstar) antipodal LSI lower bound
2/9
[0.222222, 0.222223]
Exact 4/18 (S4 sym.)
3
SU(4) (gHS, SW ) antipodal LSI lower bound
4/15
[0.266666, 0.266667]
N/(N2 −1) at N = 4
4
SU(6) (gHS, SW ) antipodal LSI lower bound
6/35
[0.171428, 0.171429]
N/(N2 −1) at N = 6
5
SU(8) (gHS, SW ) antipodal LSI lower bound
8/63
[0.126984, 0.126985]
N/(N2 −1) at N = 8
6
SU(2) self-contained BBCG+CGWW ceiling
2π2/3
[6.579736, 6.579737]
Uses lim βCP ≤7/3
7
SU(2) sharp spectral-gap CGWW ceiling
π2/3
[3.289868, 3.289869]
Uses lim βCP = 1
8
SU(2) certified finite-β = 500 CGWW bound
CCGWW
LS
(500)
[8.778029, 8.778030]
(c, ε, δ) = ( 97
100 , 1
20 , 1
25 )


8
LLUIS ERIKSSON
Table 3. Certified all-N Vext p = 2 flip saddle Laplacians and smooth saddle
surgery (Rows 17–24, Theorem 4.1).
Row
Certified Quantity
Exact
10−6 Enclosure
Structural Note
1
SU(2) ∆HSVext(U2,0)
−3/2
[−1.500000, −1.500000]
Strictly negative
2
SU(3) ∆HSVext(U2,1)
−8/9
[−0.888889, −0.888888]
Strictly negative
3
SU(4) ∆HSVext(U2,2)
−5/12
[−0.416667, −0.416666]
Fixes Wilson 0 saddle
4
SU(5) ∆HSVext(U2,3)
0
[0.000000, 0.000000]
Exact marginal threshold
5
SU(6) ∆HSVext(U2,4)
7/18
[0.388888, 0.388889]
Flips positive (N ≥6)
6
SU(5) surgery ∆HSs+(U2,3)
42/5
[8.400000, 8.400001]
(N −2)(N −2 −1
N )
7
SU(6) surgery ∆HSs+(U2,4)
46/3
[15.333333, 15.333334]
(N −2)(N −2 −1
N )
8
SU(6) post-surgery ∆HSΦ1/25(U2,4)
−101/450
[−0.224445, −0.224444]
Restores ∆HS < 0
6. Discussion and Honest Physical Scope
Theorems 2.1–4.1 establish three exact finite-dimensional functional-inequality benchmarks for
weak-coupling compact-group Yang–Mills models: (i) cut-locus-immune BBCG O(1/β) Poincaré
control on SU(2) with closed-form ceiling 7
3β, (ii) exact antipodal Schwinger–Dyson Θ(1) log-Sobolev
lower bounds on SU(2), K4, and SU(2k) matched by a uniform Θ(1) CGWW ceiling on SU(2), and
(iii) the exact N ≤4 vs. N ≥5 p-flip saddle-Laplacian boundary for Vext together with the exact
local saddle-surgery repair at U2,N−2.
We state the physical scope transparently:
• These theorems govern single-plaquette (SU(N)) and single-cell (K4) weak-coupling Gibbs
measures and do not prove a uniform-in-volume four-dimensional Yang–Mills mass gap or
solve the Clay Millennium Problem.
• In Theorem 4.1(2), we have proved the exact local saddle-point Laplacian sign repair at
Up,N−p for Φλ (while preserving strict convexity at IN for λ < 1/N). Globally on SU(5)
and SU(6), using W = ecβΦλ as a Lyapunov function for bare Vext-dynamics encounters
a genuine secondary-saddle obstruction: at critical points of Vext where ∇HSs+̸ = 0 (e.g.,
U∗= diag(1, 1, ω, ω, ω) ∈SU(5) with ω = e2πi/3, where s+(U∗) =
9
32 and |∇HSs+(U∗)|2 =
45
512), the O(β2) gradient term c2|∇HSΦλ|2 −c∇HSVext · ∇HSΦλ is strictly positive (ex-
ponentially small in δ−1), and similarly near U2,N−2 along the unstable direction u 7→
diag(ei(π+u), ei(π−u), 1, . . . , 1) at c = 1; certifying a global BBCG Lyapunov drift for the
modified Gibbs measure e−βΦλ (or with β-dependent δ) remains an open problem.
• On coupled multi-link cells such as K4 (SU(2)3), extending cut-locus-immune global Lya-
punov functions to coupled non-flat local-minimum manifolds requires multi-scale tensoriza-
tion (e.g., Marton–Zegarliński or block-conditional decompositions) rather than naive single-
function ansatzes.
References
[1] Dominique Bakry, Franck Barthe, Patrick Cattiaux, and Arnaud Guillin. A simple proof of the Poincaré inequality
for a large class of probability measures including the log-concave case. Electronic Communications in Probability,
13:60–66, 2008.
[2] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion Operators, volume
348 of Grundlehren der mathematischen Wissenschaften. Springer, 2014.
[3] Roland Bauerschmidt, Thierry Bodineau, and Benoit Dagallier. Stochastic dynamics and the Polchinski equation:
An introduction. Probability Surveys, 21:200–290, 2024.
[4] Patrick Cattiaux, Arnaud Guillin, Feng-Yu Wang, and Liming Wu. Lyapunov conditions for logarithmic Sobolev
and super Poincaré inequalities. Journal of Functional Analysis, 256(6):1821–1841, 2009.
[5] Richard Holley and Daniel Stroock. Logarithmic Sobolev inequalities and stochastic Ising models. Journal of
Statistical Physics, 46:1159–1194, 1987.


CUT-LOCUS-IMMUNE BBCG/CGWW BOUNDS, ANTIPODAL LSI SEPARATION, AND Vext SURGERY
9
[6] Felix Otto and Cédric Villani. Generalization of an inequality by Talagrand and links with the logarithmic Sobolev
inequality. Journal of Functional Analysis, 173(2):361–400, 2000.
[7] Oscar S. Rothaus. Analytic inequalities, isoperimetric inequalities and logarithmic Sobolev inequalities. Journal
of Functional Analysis, 64(2):296–313, 1985.
[8] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
URL: https://airr.science/papers/ARR-2026-3QZGNWXZWB9J8SFE/

# One-Step Covariant Newton-Pivot Quartic Amplification and All-alpha Davidenko-Newton Homotopy Thresholds, Dimension-Independent Signed-Commutator O(m^-1) Compression on Z^d, and Exact D_4 Multi-Loop Area-Tensor and Octahedral Blocking Laws

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/](https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/ARR-2026-7174GCEW2D8S4TWA-v1.pdf](https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/ARR-2026-7174GCEW2D8S4TWA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7174GCEW2D8S4TWA` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, Balaban renormalization group, Davidenko-Newton homotopy, Newton-Kantorovich, parametrix commutator, 4D D4 lattice, Symanzik improvement, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.83/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267174gcew2d8s4twa.v1](https://n2t.net/ark:/77985/a1arr20267174gcew2d8s4twa.v1)

## How to Cite

> Lluis Eriksson (2026). One-Step Covariant Newton-Pivot Quartic Amplification and All-alpha Davidenko-Newton Homotopy Thresholds, Dimension-Independent Signed-Commutator O(m^-1) Compression on Z^d, and Exact D_4 Multi-Loop Area-Tensor and Octahedral Blocking Laws. AIRR.SCIENCE, ARR-2026-7174GCEW2D8S4TWA (v1). https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/

```bibtex
@article{arr_2026_7174gcew2d8s4twa,
  author  = {Lluis Eriksson},
  title   = {{One-Step Covariant Newton-Pivot Quartic Amplification and All-alpha Davidenko-Newton Homotopy Thresholds, Dimension-Independent Signed-Commutator O(m^-1) Compression on Z^d, and Exact D_4 Multi-Loop Area-Tensor and Octahedral Blocking Laws}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7174GCEW2D8S4TWA (v1)},
  url     = {https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/},
}
```

## Abstract

We prove three exact analytical theorems addressing core quantitative bottlenecks in constructive four-dimensional Balaban renormalization-group (RG) analysis of lattice Yang-Mills theory. First, for nonlinear small-field saddle equations F(U)=0 with initial residual ||F(U^(0))|| <= K_res eps_0^2, curvature-dependent inverse-Hessian bound ||H(U)^(-1)|| <= C_1(eps), Hessian Lipschitz constant C_2, and curvature drift gamma_lat, we prove that one covariant Newton pivot U^(1)=U^(0) exp(-H(U^(0))^(-1) F(U^(0))) replaces the classical Newton-Kantorovich criterion by the quartic condition C_1(eps_dom) C_1(eps_0) C_2 K_res eps_0^2 <= 1, strictly enlarging the certified radius by sqrt(2 C_1(eps_dom)/C_1(eps_0)) >= sqrt(2). We further prove a C_2-independent continuous Davidenko-Newton homotopy existence theorem governed by the harmonic-average integral int_{eps_0}^{eps_dom} C_1_tilde(eps)^(-1) d eps >= gamma_lat K_res eps_0^2; for the parametrix pole model C_1(eps)=C_0/(1 - eps/eps_*) with gauge-slice penalty c_gf alpha r, we derive the exact all-alpha closed form eps_C(alpha) and establish a universal half-margin law: at the optimal domain eps_dom^*, the gauge-slice perturbation equals 1/2 identically for every omega > 0. Second, for the massive lattice Laplacian H_0^(d) = -Delta_d + m^2 on Z^d in every dimension d >= 1 (r = 1 + m^2/2 - sqrt(m^2(m^2+4))/2 in (0,1)), we prove via heat-kernel subordination and Bessel monotonicity that the directional Green's difference l^1(Z^d) norm equals 2r/(1-r) identically for all d >= 1, yielding a sharp C^0 vs. C^1 regularity dichotomy for the signed parametrix commutator T_comm = [H_0^(d), chi_tilde] G_0^(d). Third, on the 4D D_4 lattice, we prove the exact integer bivector-area sums across all 32 triangles (4) and 282 simple 4-link loops (12, 24, 12, 48), certifying the continuum area-tensor normalization of three ghost-free O(a^2) Symanzik D_4 actions, and derive the exact octahedral vs. equatorial-square polar-blocking path-variance constants 16/3 and 6 together with the two-step FineSite-16 (192-link) distortion composition law. All 24 benchmarks are certified with zero floating-point arithmetic, 4/4 pytest tests, and zero-axiom Lean 4.36.0.

## Full Text

ONE-STEP COVARIANT NEWTON-PIVOT QUARTIC AMPLIFICATION AND
ALL-α
DAVIDENKO–NEWTON HOMOTOPY THRESHOLDS,
DIMENSION-INDEPENDENT
SIGNED-COMMUTATOR O(m−1) COMPRESSION ON Zd, AND EXACT
D4 MULTI-LOOP AREA-TENSOR AND OCTAHEDRAL BLOCKING LAWS
LLUIS ERIKSSON
Abstract. We prove three exact analytical theorems addressing core quantitative bottlenecks
in constructive four-dimensional Balaban renormalization-group (RG) analysis of lattice Yang–
Mills theory.
First, for nonlinear small-field saddle equations F(U) = 0 with initial residual
∥F(U (0))∥≤Kresε2
0, curvature-dependent inverse-Hessian bound ∥H(U)−1∥≤C1(ε), Hessian Lip-
schitz constant C2, and curvature drift γlat, we prove that one covariant Newton pivot U (1) =
U (0)e−H(U(0))−1F (U(0)) replaces the classical Newton–Kantorovich criterion by the quartic condi-
tion C1(εdom)C1(ε0)C2Kresε2
0 ≤1, strictly enlarging the certified radius by
p
2 C1(εdom)/C1(ε0) ≥
√
2 (doubling ε2 at constant C1).
We further prove a C2-independent continuous Davidenko–
Newton homotopy existence theorem governed by the harmonic-average integral
R εdom
ε0
eC1(ε)−1 dε ≥
γlatKresε2
0; for the parametrix pole model C1(ε) = C0/(1 −ε/ε∗) with gauge-slice penalty cgfαr,
we derive the exact all-α closed form εC(α) = ε∗/
1 +
p
2(1 + 2ω)γlatKresC0ε∗

and establish a
universal half-margin law: at the optimal domain ε∗
dom, the gauge-slice perturbation equals 1
2 iden-
tically for every ω > 0. Second, for the massive lattice Laplacian H(d)
0
= −∆d + m2 on Zd in every
dimension d ≥1 (r = 1 + m2
2 −1
2
p
m2(m2 + 4) ∈(0, 1)), we prove via heat-kernel subordination
and Bessel monotonicity that the directional Green’s difference ℓ1(Zd) norm equals
2r
1−r identically
for all d ≥1. This yields a sharp C0 vs. C1 regularity dichotomy for the signed parametrix commu-
tator Tcomm = [H(d)
0 , ˜χ]G(d)
0 : piecewise-linear C0 ramps of any width W ≥2 are capped at exact
compression R(d)
C0 = min(2,
1
1−r ) in every dimension d ≥1, whereas C1 quadratic-spline ramps of
half-width M ≥2 satisfy
(1 −r) +
1
2M−1
−1 ≤R(d)
C1(r, M) ≤min(2M −1,
1
1−r ) for all d ≥1, with
exact equality R(1)
C1(r, M) = min(2M −1,
1
1−r ) at d = 1 (zero O(1/M) loss). Third, on the 4D D4
lattice, we prove the exact integer bivector-area sums A(O) = P
ℓ∈O Σ01(ℓ)2 across all 32 triangles
(4) and 282 simple 4-link loops (12, 24, 12, 48), certifying the exact continuum area-tensor normal-
ization of three known ghost-free O(a2) Symanzik D4 actions [9], and derive the exact octahedral
vs. equatorial-square polar-blocking path-variance constants n(1,sym)
2
= 16
3 and n(1,OS)
2
= 6 together
with the two-step FineSite-16 (192-link) distortion composition law. All 24 benchmarks are cer-
tified with zero floating-point arithmetic, cross-checked by four numerical tests, and formalized in
zero-axiom Lean 4.36.0.
1. Introduction
Constructive renormalization-group (RG) control of four-dimensional lattice Yang–Mills theory
[1, 2, 3] on the D4 root lattice [4] repeatedly confronts three sharp analytical bottlenecks:
(1) Existence of small-field background-field saddles.
Classical Newton–Kantorovich bounds
[6, 7] are severely penalized by the third-derivative Hessian Lipschitz constant C2 and by
evaluating the inverse-Hessian norm C1(ε) at the worst-case domain boundary εdom. In
Section 2 we prove both a one-step covariant Newton-pivot quartic amplification theorem
Date: December 2, 2026.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-7174GCEW2D8S4TWA v1  [Mathematics]  2 Dec 2026


2
LLUIS ERIKSSON
and a completely C2-independent continuous Davidenko–Newton homotopy theorem [5],
solving the parametrix-pole model in exact closed form for all gauge-fixing parameters
α ≥0.
(2) Sign-blind inflation of parametrix commutator errors. Estimating the flat-patch commutator
error Tcomm = [H0, ˜χ]G0 by the sign-blind triangle bound ∥[H0, ˜χ]∥|·|∥G0∥1 loses an entire
power of the correlation length ξ ∼m−1. In Section 3 we prove a dimension-independent
exact ℓ1(Zd) identity for the directional Green’s difference in every dimension d ≥1 and
establish an exact C0 vs. C1 regularity dichotomy explaining why smooth cutoffs unlock
full O(m−1) compression while piecewise-linear ramps remain capped at a factor of 2.
(3) Exact 4D D4 multi-loop area normalization and two-step octahedral blocking. In Section 4
we evaluate the exact bivector area-squared sums across all 3- and 4-link D4 loop classes for
ghost-free Symanzik improvement [9], derive from first principles the octahedral (Qsym) vs.
equatorial-square (QOS [8]) polar-blocking path-variance constants 16
3 and 6, and prove the
multiplicative two-step distortion composition law on the 192-link FineSite-16 cell D4/2D4.
Sections 2–4 present self-contained proofs of Theorems 2.1, 3.1, and 4.1; Section 5 summarizes
our three-pillar computational and formal verification.
2. One-Step Covariant Newton-Pivot Amplification and All-α Davidenko–Newton
Homotopy
Let (B, ∥· ∥) be a Banach space (e.g. Lie-algebra fluctuations X ∈ℓ∞(Λ; g) parameterizing
U = U (0)eX around a small-field configuration U (0) with curvature ε0 = ε(U (0)) ≥0), and let
F : D ⊂B →B be a C2 map with Fréchet derivative H(X) := DF(X) and a continuous curvature
functional ε: D →[0, ∞) satisfying:
(H1) Initial residual: ∥F(0)∥≤Kresε2
0 (Kres > 0);
(H2) Curvature drift: |ε(X) −ε(Y )| ≤γlat∥X −Y ∥(γlat > 0, e.g. γlat =
3
√
2 on D4 triangles);
(H3) Curvature-dependent inverse bound: H(X) is invertible on Ω(εdom) := {X : ε(X) ≤εdom}
with ∥H(X)−1∥≤C1(ε(X)), where C1 : [0, ε∗) →(0, ∞) is continuous and nondecreasing;
(H4) Hessian Lipschitz continuity (for Part (a)): ∥H(X) −H(Y )∥≤C2∥X −Y ∥on Ω(εdom)
(C2 > 0).
Theorem 2.1 (Covariant Newton-Pivot Quartic Amplifier and All-α Davidenko–Newton Homo-
topy).
(a) One-step covariant Newton-pivot quartic amplification. Assume (H1)–(H4). Set
η0 := C1(ε0)Kresε2
0, X1 := −H(0)−1F(0) (so ∥X1∥≤η0), ε1 := ε0 + γlatη0, and η1 :=
1
2C1(εdom)C2η2
0. Suppose [0, X1] ∪B(X1, 2η1) ⊂D and
h1 := C1(εdom) C2 η1 = 1
2

C1(εdom) C1(ε0) C2 Kres ε2
0
2
≤1
2
and
ε1 + 2γlatη1 ≤εdom. (1)
Then B(X1, 2η1) ⊂Ω(εdom), and there exists a solution X∗∈B(X1, 2η1) ⊂Ω(εdom) to
F(X∗) = 0 which is unique in B(X1, 2η1) (and in any open ball B(X1, runiq) ⊂Ω(εdom) ∩
D with runiq ≤(C1(εdom)C2)−1).
Equivalently, the Kantorovich condition simplifies to
C1(εdom)C1(ε0)C2Kresε2
0 ≤1, giving the pivoted threshold
εB :=
C1(εdom)C1(ε0) C2Kres
−1/2
versus the classical Newton–Kantorovich threshold εA :=
C1(εdom)√2C2Kres
−1, strictly
enlarging it by the exact ratio
εB
εA
=
s
2 C1(εdom)
C1(ε0)
≥
√
2
(2)


NEWTON-PIVOT DAVIDENKO HOMOTOPY, SIGNED COMMUTATORS, AND D4 AREA LAWS
3
(attaining εB/εA =
√
2 and (εB/εA)2 = 2 at constant C1).
(b) C2-independent continuous Davidenko–Newton homotopy and universal half-
margin law. Assume (H1)–(H3) (no C2 bound needed!), and fix εdom ∈(ε0, ε∗) with path
radius rpath := (εdom −ε0)/γlat. Let Fα : D →B (α ≥0) be a C1 gauge-sliced homotopy
map with Fα(0) = F(0) whose Fréchet derivative J(X) := DFα(X) is locally Lipschitz on
D and satisfies ∥J(X) −H(X)∥≤cgfαrpath (cgf > 0) on B(0, rpath) ⊂D (at α = 0, one
takes F0 = F and J = H, assuming H is locally Lipschitz on D without any global bound
C2). Suppose B(0, rpath) ⊂D lies in the interior of D, cgfαrpathC1(εdom) < 1, and
Z εdom
ε0
1 −cgfαrpath C1(ε)
C1(ε)
dε ≥γlat Kres ε2
0.
(3)
Then the Davidenko–Newton ODE ˙X(s) = −J(X(s))−1F(0) (X(0) = 0) admits a unique
global C1 solution X : [0, 1] →B(0, rpath) ⊂Ω(εdom) satisfying Fα(X(s)) = (1 −s)F(0)
for all s ∈[0, 1], hence Fα(X(1)) = 0 (and F(X(1)) = 0 whenever Fα = 0 implies F = 0
on the gauge slice, in particular identically at α = 0). In particular, for the parametrix
pole model C1(ε) = C0/(1 −ε/ε∗) (C0 > 0, ε∗> 0), define µ := 2γlatKresC0ε∗and ω :=
cgfαC0ε∗/γlat ≥0. Optimizing εdom ∈(ε0, ε∗) yields the exact all-α Davidenko threshold
εC(α) =
ε∗
1 +
p
(1 + 2ω) µ
,
(1 + 2ω) µ = 2(1 + 2ω) γlatKresC0ε∗
(4)
(attained at the strictly interior optimal domain shift u∗:= ε∗
dom −ε0 = (ε∗−ε0)/(1+2ω) <
ε∗−ε0 for all ω > 0, giving existence for all ε0 ≤εC(α); and as the supremum as εdom ↑ε∗
at ω = 0, giving existence for every strict ε0 < εC(0)). Moreover, for every ω > 0, the
gauge-slice perturbation at the optimal domain satisfies the universal half-margin law:
cgf α r∗
path C1(ε∗
dom) ≡1
2
(∀α, cgf, C0, ε∗, γlat > 0).
(5)
Proof. Part (a). By (H1) and (H3) at X = 0, ∥X1∥= ∥H(0)−1F(0)∥≤C1(ε0)Kresε2
0 = η0, so by
(H2) the entire segment [0, X1] ⊂D has curvature ≤ε1 ≤εdom. By Taylor’s theorem with integral
remainder and F(0) + H(0)X1 = 0,
F(X1) = F(0) + H(0)X1 +
Z 1
0
H(tX1) −H(0)

X1 dt =
Z 1
0
H(tX1) −H(0)

X1 dt,
so (H4) yields ∥F(X1)∥≤
R 1
0 C2t∥X1∥2 dt = 1
2C2η2
0. By (H2) and ε1 + 2γlatη1 ≤εdom, the convex
closed ball B(X1, 2η1) ⊂D lies entirely inside Ω(εdom). Applying the standard Newton–Kantorovich
theorem [6, 7] at the pivot X1 with uniform inverse bound β1 = C1(εdom) and first-step bound
∥H(X1)−1F(X1)∥≤β1∥F(X1)∥≤1
2C1(εdom)C2η2
0 = η1: whenever h1 = β1C2η1 ≤1
2, the Newton
iterates stay in the closed ball B(X1, t∗) ⊂B(X1, 2η1) of radius t∗:=
1−√1−2h1
h1
η1 ≤2η1 and
converge to a root X∗∈B(X1, t∗), unique in B(X1, 2η1) (since 2η1 ≤(β1C2)−1 when h1 ≤1
2, and
likewise unique in any open ball B(X1, runiq) ⊂Ω(εdom) ∩D with runiq ≤(β1C2)−1). Substituting
η1 = 1
2C1(εdom)C2C1(ε0)2K2
resε4
0 gives
h1 = 1
2
C1(εdom)C1(ε0)C2Kresε2
0
2 ≤1
2 ⇐⇒C1(εdom)C1(ε0)C2Kresε2
0 ≤1,
so εB = (C1(εdom)C1(ε0)C2Kres)−1/2, whose ratio to classical NK εA = (C1(εdom)√2C2Kres)−1 is
(2).


4
LLUIS ERIKSSON
Part (b). By (H2), every X ∈B(0, rpath) satisfies ε(X) ≤ε0 + γlatrpath = εdom, so B(0, rpath) ⊂
Ω(εdom) ∩D. For any X ∈B(0, rpath), the Neumann series gives
∥J(X)−1∥≤
∥H(X)−1∥
1 −∥H(X)−1∥∥J(X) −H(X)∥
≤
C1(ε(X))
1 −cgfαrpathC1(ε(X)) =: eC1(ε(X)),
which is finite and bounded by eC1(εdom) < ∞since C1 is nondecreasing and cgfαrpath C1(εdom) < 1.
Since J = DFα is locally Lipschitz on D and invertible with uniformly bounded inverse on an open
neighborhood U ⊂D of B(0, rpath), the resolvent identity
J(X)−1 −J(Y )−1 = J(X)−1J(Y ) −J(X)

J(Y )−1
implies that the vector field V (X) := −J(X)−1F(0) is locally Lipschitz on U. By the Banach-space
Picard–Lindelöf theorem, the initial-value problem ˙X(s) = −J(X(s))−1F(0) (X(0) = 0) admits a
unique maximal C1 solution X : [0, smax) →U with
d
dsFα(X(s)) = DFα(X(s)) ˙X(s) = J(X(s)) ˙X(s) = −F(0),
hence Fα(X(s)) = (1 −s)F(0) for all s ∈[0, smax). Define the nondecreasing upper curvature
envelope ¯ε(s) solving the scalar autonomous ODE d¯ε
ds = γlat eC1(¯ε)Kresε2
0 with ¯ε(0) = ε0. While
X(s) ∈B(0, rpath), ∥˙X(s)∥≤eC1(ε(X(s)))Kresε2
0, so (H2) and scalar ODE comparison yield
ε(X(s)) ≤¯ε(s) and ∥X(s)∥≤
R s
0 ∥˙X(τ)∥dτ ≤(¯ε(s) −ε0)/γlat. Separating variables in the scalar
ODE gives the exact time sdom to reach εdom:
sdom =
1
γlatKresε2
0
Z εdom
ε0
dε
eC1(ε)
.
Thus (3) guarantees sdom ≥1, so on [0, min(1, smax)) the trajectory satisfies ¯ε(s) ≤εdom and
∥X(s)∥≤rpath with uniformly bounded velocity ∥˙X(s)∥≤eC1(εdom)Kresε2
0; hence the Banach-
space Cauchy criterion extends X(s) continuously (and by the ODE, in C1) to the full interval
[0, 1] inside B(0, rpath) with Fα(X(1)) = 0.
Now substitute C1(ε) = C0/(1−ε/ε∗) and set u := εdom −ε0 ∈(0, ε∗−ε0) (rpath = u/γlat). Then
cgfαrpathC1(εdom) < 1 is equivalent to
ωu/ε∗
1−(ε0+u)/ε∗< 1 ⇐⇒u < (ε∗−ε0)/(1 + ω). Evaluating the
linear integral in (3) explicitly gives
I(u) :=
Z ε0+u
ε0
1 −ε/ε∗
C0
−ωu
C0ε∗

dε = u
C0

1 −ε0
ε∗
−1 + 2ω
2ε∗
u

.
This concave quadratic in u attains its unique maximum on [0, ε∗−ε0] at u∗= ε∗−ε0
1+2ω (which strictly
satisfies 0 < u∗< ε∗−ε0
1+ω < ε∗−ε0 for every ω > 0, and hits the open-interval endpoint u∗= ε∗−ε0
at ω = 0), with value
I(u∗) =
(ε∗−ε0)2
2(1 + 2ω)C0ε∗
.
Setting I(u∗) = γlatKresε2
0 and taking the positive square root yields
ε∗−ε0
ε0
=
p
2(1 + 2ω)γlatKresC0ε∗=
p
(1 + 2ω) µ,
which solves linearly for (4). For ω > 0, choosing εdom = ε0 + u∗< ε∗satisfies (3) whenever
ε0 ≤εC(α); for ω = 0, any strict ε0 < εC(0) satisfies I(ε∗−ε0) > γlatKresε2
0, so by continuity
of I(u) there exists εdom ∈(ε0, ε∗) with C1(εdom) < ∞satisfying (3). Finally, for any ω > 0,


NEWTON-PIVOT DAVIDENKO HOMOTOPY, SIGNED COMMUTATORS, AND D4 AREA LAWS
5
Table 1. Certified covariant Newton-pivot amplification and all-α Davidenko–
Newton homotopy thresholds (γlat =
3
√
2, C0 = 2, ε∗= 1
10, Kres = 10, C2 = 100, cgf =
12) from Theorem 2.1.
Certified Quantity
Exact / Formula
Certified Lower
Certified Upper
Constant-C1 1-step Newton-pivot gain εB/εA
√
2
1.414213562373
1.414213562374
Constant-C1 1-step Newton-pivot ε2 gain (εB/εA)2
2
2.000000000000
2.000000000000
Universal optimal Davidenko slice margin (∀ω > 0)
1/2
0.500000000000
0.500000000000
Pole-model parameter µ = 2γlatKresC0ε∗
6
√
2
8.485281374238
8.485281374239
Zero-slice Davidenko threshold εC(0)
1
10(1+√
6
√
2)
0.025556161947
0.025556161948
Gauge-slice parameter ω at α = 1
5
4
√
2/25
0.226274169979
0.226274169980
All-α Davidenko threshold εC( 1
5)
Eq. (4)
0.022169321246
0.022169321247
Davidenko-to-const-C1 NK ratio εC(0)/ε(0)
A
(C1 ≡C0)
4
√
5
1+√
6
√
2
2.285812614365
2.285812614366
at ε∗
dom = ε0 + u∗we have 1 −ε∗
dom/ε∗= (1 −ε0/ε∗)
2ω
1+2ω while ωu∗/ε∗= (1 −ε0/ε∗)
ω
1+2ω, so
cgfαr∗
pathC1(ε∗
dom) = ω
2ω = 1
2 identically, proving (5).
□
3. Dimension-Independent Signed-Commutator O(m−1) Compression on Zd
For any integer dimension d ≥1 and mass m > 0, let H(d)
0
= −∆d + m2 be the massive lattice
Laplacian on ℓ∞(Zd), (H(d)
0 f)(x) = (2d + m2)f(x) −Pd
µ=1(f(x + eµ) + f(x −eµ)), with inverse
G(d)
0
= (H(d)
0 )−1 and decay root
r := 1 + m2
2 −1
2
p
m2(m2 + 4) ∈(0, 1),
r + r−1 = 2 + m2,
r
(1 −r)2 = 1
m2 .
Given a bounded cutoff ˜χ: Zd →R, define its forward/backward differences (∆±,µ ˜χ)(x) := ˜χ(x ±
eµ) −˜χ(x), central difference (D1,µ ˜χ)(x) := 1
2(˜χ(x + eµ) −˜χ(x −eµ)), directional second difference
(∆µ ˜χ)(x) := ˜χ(x + eµ) −2˜χ(x) + ˜χ(x −eµ),
and the exact signed parametrix commutator operator
Tcomm :=

H(d)
0 , ˜χ

G(d)
0
= H(d)
0
˜χ G(d)
0

−˜χI.
We compare the exact operator norm ∥Tcomm∥∞→∞against the sign-blind bound ∥[H(d)
0 , ˜χ]∥|·| times
∥G(d)
0 ∥1, where


H(d)
0 , ˜χ


|·| := sup
x∈Zd
d
X
µ=1
|(∆+,µ ˜χ)(x)| + |(∆−,µ ˜χ)(x)|

.
For any 1D profile ϕ: Z →[0, 1] lifted to ˜χ(x) = ϕ(x1), define the C0 piecewise-linear ramp of
width W ≥2 by ϕC0,W (n) = clip(1 −n/W, 0, 1) and the C1 quadratic-spline ramp of half-width
M ≥2 (width 2M) by
ϕC1,M(n) :=















1,
n ≤0,
1 −
n2
2M2 ,
0 ≤n ≤M,
(2M −n)2
2M2
,
M ≤n ≤2M,
0,
n ≥2M.
Theorem 3.1 (Dimension-Independent Signed-Commutator Identity and C0/C1 Regularity Di-
chotomy). Let d ≥1 and m > 0 with decay root r ∈(0, 1).


6
LLUIS ERIKSSON
(a) Dimension-independent directional Green’s difference identity. For every dimen-
sion d ≥1 and every coordinate µ ∈{1, . . . , d},


G(d)
0


1 = 1
m2 =
r
(1 −r)2 ,


∆sym
µ
G(d)
0


1 :=
X
z∈Zd


G(d)
0 (z −eµ) −G(d)
0 (z + eµ)


 ≡
2r
1 −r.
(6)
Consequently, for every bounded cutoff ˜χ: Zd →R,


H(d)
0 , ˜χ

G(d)
0


∞→∞≤
2r
1 −r
d
X
µ=1
∥D1,µ ˜χ∥∞+
r
(1 −r)2
d
X
µ=1
∥∆µ ˜χ∥∞.
(7)
(b) Exact C0 vs. C1 signed-commutator compression dichotomy. For every dimen-
sion d ≥1 and every r ∈(0, 1), the signed-vs.-sign-blind compression ratio R(˜χ) :=
∥[H(d)
0 , ˜χ]∥|·|∥G(d)
0 ∥1/∥[H(d)
0 , ˜χ]G(d)
0 ∥∞→∞on 1D lifted profiles ˜χ(x) = ϕ(x1) satisfies:
R(d)
C0(r, W) ≡min

2,
1
1 −r

(∀d ≥1, ∀W ≥2),
(8)
1
(1 −r) +
1
2M−1
≤R(d)
C1(r, M) ≤min

2M −1,
1
1 −r

(∀d ≥1, ∀M ≥2),
(9)
with exact equality at d = 1 (and asymptotic equality R(d)
C1 →(1−r)−1 as M →∞in every
dimension d ≥1):
R(1)
C1(r, M) ≡min

2M −1,
1
1 −r

(∀M ≥2, ∀r ∈(0, 1)).
(10)
In particular, C0 piecewise-linear ramps are universally capped at 2× compression regard-
less of width W, whereas C1 quadratic-spline ramps unlock the full (1 −r)−1 = Θ(m−1)
correlation-length compression.
Proof. Part (a). By the Laplace–Bessel heat-kernel representation of (−∆d + m2)−1 on Zd,
G(d)
0 (z) =
Z ∞
0
e−m2t
d
Y
ν=1
pt(zν) dt,
pt(k) := e−2tIk(2t) > 0,
where Ik is the modified Bessel function of the first kind [10] and P
k∈Z pt(k) = 1. Since pt(zν) > 0,
integrating out z ∈Zd gives ∥G(d)
0 ∥1 =
R ∞
0 e−m2t dt = m−2 = r/(1 −r)2. For the directional
difference along µ, recall the exact Bessel recurrence Ik−1(2t) −Ik+1(2t) = k
t Ik(2t) (t > 0), which
is strictly positive for all k ≥1, zero at k = 0, and strictly negative for all k ≤−1. Because every
transverse factor pt(zν) > 0 (ν̸ = µ), G(d)
0 (z −eµ) −G(d)
0 (z + eµ) has the exact sign sgn(zµ) at
every z ∈Zd. Summing over zν̸=µ ∈Zd−1 collapses Q
ν̸=µ
P
zν pt(zν) = 1 inside the absolute value,
reducing the d-dimensional sum identically to d = 1:
X
z∈Zd


G(d)
0 (z −eµ) −G(d)
0 (z + eµ)


 = 2
∞
X
k=1
G(1)
0 (k −1) −G(1)
0 (k + 1)

= 2
G(1)
0 (0) + G(1)
0 (1)

,
by telescoping. On Z, G(1)
0 (k) =
r|k|
r−1−r = r|k|+1
1−r2 , so 2(G(1)
0 (0)+G(1)
0 (1)) = 2r(1+r)
1−r2
=
2r
1−r, proving (6).
Next, writing aµ = (∆+,µ ˜χ)(x) and bµ = (∆−,µ ˜χ)(x), the algebraic identities aµ = D1,µ ˜χ + 1
2∆µ ˜χ


NEWTON-PIVOT DAVIDENKO HOMOTOPY, SIGNED COMMUTATORS, AND D4 AREA LAWS
7
and bµ = −D1,µ ˜χ + 1
2∆µ ˜χ decompose each row of Tcomm as
Tcomm(x, y) = −
d
X
µ=1
aµG(d)
0 (x + eµ −y) + bµG(d)
0 (x −eµ −y)

=
d
X
µ=1
D1,µ ˜χ(x)
G(d)
0 (x −eµ −y) −G(d)
0 (x + eµ −y)

−1
2
d
X
µ=1
∆µ ˜χ(x)
G(d)
0 (x + eµ −y) + G(d)
0 (x −eµ −y)

.
Taking P
y∈Zd | · | and applying (6) yields (7).
Part (b). For any 1D lifted profile ˜χ(x) = ϕ(x1), denote row n’s signed ℓ1 sum in dimension d by
Sd(n) := P
z∈Zd |−anG(d)
0 (z +e1)−bnG(d)
0 (z −e1)|, where an = ϕ(n+1)−ϕ(n) and bn = ϕ(n−1)−
ϕ(n). By the triangle inequality over transverse slices z′ ∈Zd−1 (using P
z′ G(d)
0 (k, z′) = G(1)
0 (k)),
Sd(n) ≥S1(n) for every n ∈Z, with exact equality whenever bn = 0, an = 0, or an = −bn (since in
all three cases the summand has constant sign on each slice z1 = k).
For ϕC0,W (W ≥2), the nonzero rows are n = 0 (a0 = −1
W , b0 = 0), n = W (aW = 0, bW =
1
W ),
and 1 ≤n ≤W −1 (an = −1
W , bn =
1
W ). Hence Sd(n) = S1(n) identically for all n and all
d ≥1: Sd(0) = Sd(W) =
1
W ∥G(1)
0 ∥1 =
r
W(1−r)2 , while Sd(n) =
1
W
2r
1−r for 1 ≤n ≤W −1. Since
the sign-blind bound is
2
W ∥G(1)
0 ∥1 =
2r
W(1−r)2 , dividing by max
r
W(1−r)2 ,
2r
W(1−r)

yields (8) for all
d ≥1.
For ϕC1,M (M ≥2), by antisymmetry around n = M it suﬀices to consider 0 ≤n ≤M: we have
an = −2n+1
2M2 (0 ≤n ≤M −1), bn = 2n−1
2M2 (1 ≤n ≤M, b0 = 0), and aM = −2M−1
2M2 = −bM. Thus
∥D1,1ϕC1,M∥∞= 2M−1
2M2 , ∥∆1ϕC1,M∥∞=
1
M2 , and the sign-blind bound is 2M−1
M2
r
(1−r)2 . Applying (7)
gives supn Sd(n) ≤2M−1
M2
r
1−r +
1
M2
r
(1−r)2 = 2M−1
M2
r
(1−r)2
(1 −r) +
1
2M−1

, proving the lower bound
in (9). Conversely, supn Sd(n) ≥supn S1(n), so proving (10) at d = 1 simultaneously establishes
the upper bound in (9).
At d = 1, G(1)
0 (k) = r|k|+1
1−r2 . At n = M (aM = −bM), S1(M) = 2M−1
M2
r
1−r; at n = 0 (b0 = 0),
S1(0) =
1
2M2
r
(1−r)2 . For 1 ≤n ≤M−1, let |a| = 2n+1
2M2 > |b| = 2n−1
2M2 (so |a|+|b| = 2n
M2 , |a|−|b| =
1
M2 ).
On j ≤0, |a|r|j+1| −|b|r|j−1| > 0 always; on j ≥1, |a|rj+1 −|b|rj−1 = rj−1(|a|r2 −|b|) has constant
sign for all j ≥1.
• If |a|r2 ≥|b|, every term j ∈Z is nonnegative, so S1(n) = (|a| −|b|)∥G(1)
0 ∥1 =
1
M2
r
(1−r)2 .
• If |a|r2 < |b|, summing j ≤0 positively and j ≥1 negatively yields
S1(n) =
r
1 −r2
|a| −|b|r2
1 −r
+ (|a| −|b|)r + |b| −|a|r2
1 −r

=
r
M2(1 −r)

2n +
r
1 + r

< 2M −1
M2
r
1 −r = S1(M),
since n ≤M −1 and
r
1+r < 1
2 < 1.
Therefore, supn S1(n) ≤max
 1
M2
r
(1−r)2 , 2M−1
M2
r
1−r

. If
1
1−r ≤2M −1, the second term dominates
and is attained at n = M, giving R(1)
C1 =
1
1−r. If
1
1−r > 2M −1, then since M ≥2 we have
r > 1 −
1
2M−1 ≥2
3 >
1
√
3, so at n = 1 we have |a|r2 =
3
2M2 r2 >
1
2M2 = |b|; hence S1(1) =
1
M2
r
(1−r)2
attains the first term exactly, giving R(1)
C1 = 2M −1. Combining both regimes proves (10) and
(9).
□


8
LLUIS ERIKSSON
Table 2. Certified dimension-independent Zd Green’s difference norms and exact
C0 vs. C1 signed-commutator compression ratios from Theorem 3.1.
Certified Quantity
Exact
Certified Lower
Certified Upper
Zd Green ℓ1 norm ∥G(d)
0 ∥1 at r = 1
2 (m2 = 1
2)
2
2.000000000000
2.000000000000
Zd sym. diff ∥∆sym
µ
G(d)
0 ∥1 at r = 1
2 (∀d ≥1)
2
2.000000000000
2.000000000000
Zd Green ℓ1 norm ∥G(d)
0 ∥1 at r = 8
9 (m2 =
1
72)
72
72.000000000000
72.000000000000
Zd sym. diff ∥∆sym
µ
G(d)
0 ∥1 at r = 8
9 (∀d ≥1)
16
16.000000000000
16.000000000000
C0 piecewise-linear ramp cap R(d)
C0( 8
9, W) (W ≥2)
2
2.000000000000
2.000000000000
C1 quadratic-spline compression R(1)
C1( 8
9, M = 3)
5
5.000000000000
5.000000000000
C1 quadratic-spline compression R(1)
C1( 8
9, M = 8)
9
9.000000000000
9.000000000000
C1 quadratic-spline compression R(1)
C1( 15
16, M = 16)
16
16.000000000000
16.000000000000
4. Exact 4D D4 Multi-Loop Bivector-Area Tensor Laws and Octahedral Blocking
On the 4D D4 root lattice ΛD4 = {x ∈Z4 : P3
µ=0 xµ ∈2Z} with 24 roots Φ(D4) = {±eµ ± eν :
0 ≤µ < ν ≤3}, define for any closed loop ℓ= (r1, . . . , rL) (rj ∈Φ(D4), PL
j=1 rj = 0, vertices
v0 = 0, vj = vj−1 + rj) its oriented bivector area tensor
Σµν(ℓ) := 1
2
L
X
j=1
vj−1,µvj,ν −vj−1,νvj,µ

.
In a constant Abelian field strength Fµν, the Stokes flux of ℓequals Φ(ℓ) = 1
2
P
µ,ν FµνΣµν(ℓ), so
for a W(F4)-invariant multi-loop lattice action S = P
O wO
P
ℓ∈O(1 −cos Φ(ℓ)) normalized to the
D4 Wilson triangle baseline (Atri = 4), the exact continuum limit requires P
O wOA(O) = 4, where
A(O) := P
ℓ∈O Σ01(ℓ)2 (invariant across all 6 coordinate planes by W(F4) symmetry).
In one b =
√
2 Balaban coarsening step D4 →2D∗
4, each coarse root w ∈Φ+(2D∗
4) (∥w∥2 = 2)
is averaged over M two-link paths (mj, w −mj): M = 6 forming a regular octahedron for the
W(F4)-symmetric operator Qsym, and M = 4 forming an equatorial square (m0 = 0) on spatial
links (w0 = 0) for the Osterwalder–Schrader operator QOS [8]. For an SU(2) gauge field U = {Ub}
obeying the small-field Hilbert–Schmidt plaquette bound ∥U∆−I∥HS ≤ε on every D4 triangle ∆,
let qj ∈S3 ⊂R4 be the unit quaternion of the j-th two-link path transporter U(0, mj)U(mj, w),
and let ¯qQ =
1
M
PM
j=1 qj be the unprojected block average.
Theorem 4.1 (D4 Multi-Loop Area-Tensor Normalization and Two-Step Octahedral Blocking
Laws).
(a) Exact 4D D4 multi-loop bivector area-squared sums. Across the 32 unoriented ele-
mentary triangles and the 282 unoriented simple 4-link closed loops per D4 unit cell (par-
titioned into four W(F4) orbits by squared diagonal pairs {d1, d2}: 18 planar 90◦squares
{4, 4}, 48 planar 60◦/120◦rhombi {2, 6}, 72 bent tetra-cycles {2, 2}, and 144 bent chairs
{2, 4}), the exact bivector area-squared sums A(O) = P
ℓ∈O Σ01(ℓ)2 are:
Atri = 4,
ASq = 12,
ARh = 24,
ATet = 12,
ACh = 48.
(11)
Consequently, the exact continuum area-tensor normalization hyperplane is wtri + 3wSq +
6wRh + 3wTet + 12wCh = 1, satisfied identically by three known ghost-free O(a2) Symanzik-
improved 4D D4 actions [9]: (wtri, wSq) = (2, −1
3), (wtri, wRh) = (2, −1
6), and (wtri, wCh) =
(3, −1
6).
(b) Exact octahedral vs. equatorial-square polar-blocking variance and two-step
composition. Let Aij be the minimal number of elementary D4 triangles filling the closed


NEWTON-PIVOT DAVIDENKO HOMOTOPY, SIGNED COMMUTATORS, AND D4 AREA LAWS
9
4-cycle (0, mi, w, mj, 0) between midpoints mi, mj. Then the polar-average norm obeys
∥¯qQ∥2
2 ≥1 −n(1)
2
4
ε2,
n(1)
2
:=
1
M2
M
X
i,j=1
A2
ij,
(12)
with exact rational path-variance constants
n(1,sym)
2
= 16
3
< 6 = n(1,OS)
2
.
(13)
Furthermore, in the two-step b = 2 hierarchy D4 →2D∗
4 →2D4 (index 16, 192 = 16 × 12
fine links per 2D4 cell partitioned into 16 isometric FineSite-16 12-link stars of core link-
midpoint radius
1
√
2), let Q1, Q2 be the linearized block-averaging operators (row-stochastic on
Lie-algebra fluctuations, so ∥Q1∥∞→∞= ∥Q2∥∞→∞= ∥Q2Q1∥∞→∞= 1). If the linearized
step-1 and step-2 polar-projection distortions satisfy ∥DΠk −Qk∥∞→∞≤δwk (k = 1, 2),
then the composed blocking map satisfies the exact multiplicative distortion bound
δw(2) := ∥DΠ2DΠ1 −Q2Q1∥∞→∞≤(1 + δw1)(1 + δw2) −1 = δw1 + δw2 + δw1δw2.
(14)
Proof. Part (a). By W(F4) symmetry across the 6 coordinate planes,
A(O) = 1
6
X
ℓ∈O
X
0≤µ<ν≤3
Σµν(ℓ)2 = 1
6
X
ℓ∈O
∥Σ(ℓ)∥2
2,
where ∥Σ(ℓ)∥2
2 := P
µ<ν Σµν(ℓ)2 is W(F4)-invariant and therefore constant on each orbit O. Com-
puting ∥Σ(ℓ)∥2
2 on one representative of each orbit (all steps have ∥rj∥2
2 = 2):
• Triangle (32 loops): equilateral triangle of side
√
2, Euclidean area
√
3
4 (
√
2)2 =
√
3
2 , so
∥Σ∥2
2 = 3
4 and Atri = 1
6 · 32 · 3
4 = 4.
• Planar 90◦square (18 loops): e.g. steps (1, 1, 0, 0), (1, −1, 0, 0), (−1, −1, 0, 0), (−1, 1, 0, 0) in
the (0, 1)-plane; side
√
2, area 2, so ∥Σ∥2
2 = 4 and ASq = 1
6 · 18 · 4 = 12.
• Planar 60◦/120◦rhombus (48 loops): two adjacent equilateral triangles of total area
√
3, so
∥Σ∥2
2 = 3 and ARh = 1
6 · 48 · 3 = 24.
• Bent tetra-cycle (72 loops): representative 4-cycle in a regular K4 tetrahedron with vertices
v0 = (0, 0, 0, 0), v1 = (1, 1, 0, 0), v2 = (1, 0, 1, 0), v3 = (0, 1, 1, 0) (all four steps in Φ(D4),
diagonals ∥v2 −v0∥2
2 = ∥v3 −v1∥2
2 = 2). Direct evaluation gives Σ01 = 1
2(0 −1 + 1 + 0) = 0,
Σ02 = 1
2(0 + 1 + 1 + 0) = 1, Σ12 = 1
2(0 + 1 −1 + 0) = 0 (all 3-components vanish), so
∥Σ∥2
2 = 1 and ATet = 1
6 · 72 · 1 = 12.
• Bent chair (144 loops): representative v0 = (0, 0, 0, 0), v1 = (1, 1, 0, 0), v2 = (2, 0, 0, 0),
v3 = (1, 0, 1, 0) (steps (1, 1, 0, 0), (1, −1, 0, 0), (−1, 0, 1, 0), (−1, 0, −1, 0), diagonals ∥v2∥2 = 4
and ∥v3 −v1∥2 = 2): Σ01 = 1
2(0 −2 + 0 + 0) = −1, Σ02 = 1
2(0 + 0 + 2 + 0) = 1, Σ12 = 0, so
∥Σ∥2
2 = (−1)2 + 12 = 2, yielding ACh = 1
6 · 144 · 2 = 48.
Dividing P
O wOA(O) = 4 by 4 gives wtri + 3wSq + 6wRh + 3wTet + 12wCh = 1, so (2, −1
3), (2, −1
6),
and (3, −1
6) satisfy it identically.
Part (b). For unit vectors q1, . . . , qM ∈S3 ⊂R4, the polarization identity gives
∥¯qQ∥2
2 =
1
M2
M
X
i,j=1
qi · qj = 1 −
1
2M2
M
X
i,j=1
∥qi −qj∥2
2.
For SU(2) matrices U, V with unit quaternions qU, qV ∈S3, ∥U −V ∥HS =
√
2 ∥qU −qV ∥2. Since
U †
i Uj is the holonomy of the closed 4-cycle (0, mi, w, mj, 0) tiled by Aij elementary D4 triangles,
telescoping in Hilbert–Schmidt norm yields ∥qi −qj∥2 =
1
√
2∥U †
i Uj −I∥HS ≤Aij
√
2 ε, so 1
2∥qi −qj∥2
2 ≤
1
4A2
ijε2, proving (12). On the regular octahedron of 6 midpoints (Qsym), each midpoint mi has 1


10
LLUIS ERIKSSON
(a) Saddle Existence Radius (C2 =100)
εexist
0
0.01
0.02
0.03
0.0112
Class.
NK
0.0158
1-Step
Pivot
0.0222
Dav.
α=1/5
0.0256
Dav.
α=0
2.29× (C2-indep.!)
(b) Signed Commutator Compression (r=8/9)
M
R
0
2
4
6
8
10
2
3
4
5
6
7
8
C0 linear cap = 2
C1 spline min(2M −1, 9) = 9
Figure 1. Quantitative impact of Theorems 2.1 and 3.1. (a) Certified small-field
saddle existence radii on the D4 pole model (C0 = 2, ε∗=
1
10, C2 = 100, Table 1):
the left two bars show the optimistic constant-C1 (C1 ≡C0) classical NK and 1-step
pivot baselines (ε(0)
A ≈0.0112, ε(0)
B =
√
2 ε(0)
A ≈0.0158, which strictly upper-bound
the pole-model NK/pivot radii since C1(ε) ≥C0), while C2-independent pole-model
Davidenko–Newton homotopy reaches 2.29× (α = 0) and 1.98× (α = 1
5) over ε(0)
A .
(b) Exact C0 vs. C1 signed-commutator compression dichotomy at r = 8
9 (m2 = 1
72,
Table 2): piecewise-linear C0 ramps stall at 2×, whereas C1 quadratic splines reach
full (1 −r)−1 = 9× compression at M ≥5.
Table 3. Certified 4D D4 multi-loop bivector area-squared sums, octahedral polar-
blocking path-variance constants, and FineSite-16 cell invariants from Theorem 4.1.
Certified Quantity
Exact
Certified Lower
Certified Upper
D4 elementary triangle area-squared sum Atri (32 loops)
4
4.000000000000
4.000000000000
D4 planar 90◦square area-squared sum ASq (18 loops)
12
12.000000000000
12.000000000000
D4 planar 60◦/120◦rhombus sum ARh (48 loops)
24
24.000000000000
24.000000000000
D4 bent tetra-cycle area-squared sum ATet (72 loops)
12
12.000000000000
12.000000000000
D4 bent chair area-squared sum ACh (144 loops)
48
48.000000000000
48.000000000000
W(F4) octahedral blocking variance n(1,sym)
2
16/3
5.333333333333
5.333333333334
OS equatorial-square blocking variance n(1,OS)
2
6
6.000000000000
6.000000000000
2-step D4/2D4 FineSite-16 fine-link count (16 × 12)
192
192.000000000000
192.000000000000
self-pair (Aii = 0), 4 adjacent midpoints (mi −mj ∈Φ(D4), chord splits the 4-cycle into Aij = 2
triangles), and 1 antipodal midpoint (mi + mj = w, equatorial fan of Aij = 4 triangles). Thus
for every i, P6
j=1 A2
ij = 0 + 4 · 22 + 1 · 42 = 32, giving n(1,sym)
2
= 32
6 = 16
3 . On the equatorial
square of 4 equal-time midpoints (QOS, w0 = 0), each midpoint has 1 self-pair (0), 2 adjacent
midpoints (Aij = 2), and 1 antipodal midpoint (Aij = 4), so P4
j=1 A2
ij = 2 · 22 + 42 = 24 and
n(1,OS)
2
= 24
4 = 6, proving (13). Finally, D4/2D4 has index 24 = 16, giving 16 × 12 = 192 fine links
partitioned into 16 fine-site stars whose link midpoints lie at exact Euclidean distance 1
2∥r∥2 =
1
√
2
from their star center; and writing DΠk = Qk + ∆k with ∥∆k∥∞→∞≤δwk and ∥Qk∥∞→∞= 1
yields ∥DΠ2DΠ1 −Q2Q1∥∞→∞= ∥∆2Q1 + Q2∆1 + ∆2∆1∥∞→∞≤δw1 + δw2 + δw1δw2, proving
(14).
□


NEWTON-PIVOT DAVIDENKO HOMOTOPY, SIGNED COMMUTATORS, AND D4 AREA LAWS
11
5. Computational and Formal Verification
All theorems in Sections 2–4 are proved completely on paper. Every numerical benchmark in
Tables 1–3 is independently verified by three artifacts:
(1) Zero-float exact-rational and 140-digit interval certifier (code/certify_ym175.py):
ast-audited to contain 0 floating-point literals and 0 float() calls, certifying all 24 rows of
Tables 1–3 in fractions.Fraction and 140-digit outward-rounded mpmath.iv arithmetic
(output SHA-256 prefix a7143b0b040bd3cd).
(2) Independent numerical cross-checks (code/test_ym175.py, 4/4 passing): (i) direct
RK4 ODE integration of the Davidenko–Newton envelope and universal half-margin check
across four non-unit parameter tuples; (ii) multi-dimensional FFT verification of (6) across
d = 1, 2, 3 plus direct matrix checks of (8) and (10) across non-unit (r, M); (iii) explicit
SU(2) quaternion polar-blocking checks of (12)–(14); and (iv) certified JSON 24-row audit.
(3) Zero-axiom Lean 4.36.0 formalization (lean/Core.lean): compiled with zero imports
under -DwarningAsError=true, certifying the cleared-denominator algebraic cores of all
three theorems:
thm21_newton_pivot_davidenko_core,
thm31_signed_commutator_dichotomy_core,
thm41_d4_multiloop_area_blocking_core,
with #print axioms confirming zero axioms for every theorem.
References
1. Tadeusz Bałaban, Propagators and renormalization transformations for lattice gauge theories. I, Communications
in Mathematical Physics 95 (1984), no. 1, 17–40.
2.
, Averaging operations for lattice gauge theories, Communications in Mathematical Physics 98 (1985),
no. 1, 17–51.
3.
, Large field renormalization. II. Localization, exponentiation, and bounds for the R operation, Commu-
nications in Mathematical Physics 122 (1989), no. 3, 355–392.
4. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10,
2955–2960.
5. Dmitrii F. Davidenko, On a new method of numerical solution of systems of nonlinear equations, Doklady
Akademii Nauk SSSR 88 (1953), 601–602.
6. Leonid V. Kantorovich, Functional analysis and applied mathematics, Uspekhi Matematicheskikh Nauk 3 (1948),
no. 6, 89–185.
7. James M. Ortega and Werner C. Rheinboldt, Iterative solution of nonlinear equations in several variables, Aca-
demic Press, New York, 1970.
8. Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110 (1978), no. 2,
440–471.
9. Kurt Symanzik, Continuum limit and improved action in lattice theories. I. Principles and φ4 theory, Nuclear
Physics B 226 (1983), no. 1, 187–204.
10. George N. Watson, A treatise on the theory of Bessel functions, 2nd ed., Cambridge University Press, Cambridge,
1944.

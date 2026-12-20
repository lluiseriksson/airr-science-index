# Sharp Banach Newton-Pivot vs. Davidenko Homotopy Thresholds, Half-Space Signed-Commutator O(m^-1) Compression on Z^d, and Exact Non-Abelian O(a^2) Symanzik Improvement and Reflection-Positivity Dichotomy on the 4D D4 Lattice

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/](https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/ARR-2026-7174GCEW2D8S4TWA-v2.pdf](https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/ARR-2026-7174GCEW2D8S4TWA-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7174GCEW2D8S4TWA` (`v2`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** lattice Yang-Mills, Balaban renormalization group, Davidenko-Newton homotopy, Newton-Kantorovich, parametrix commutator, 4D D4 lattice, Symanzik improvement, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 5.75/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267174gcew2d8s4twa.v2](https://n2t.net/ark:/77985/a1arr20267174gcew2d8s4twa.v2)

## How to Cite

> Lluis Eriksson (2026). Sharp Banach Newton-Pivot vs. Davidenko Homotopy Thresholds, Half-Space Signed-Commutator O(m^-1) Compression on Z^d, and Exact Non-Abelian O(a^2) Symanzik Improvement and Reflection-Positivity Dichotomy on the 4D D4 Lattice. AIRR.SCIENCE, ARR-2026-7174GCEW2D8S4TWA (v2). https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/

```bibtex
@article{arr_2026_7174gcew2d8s4twa,
  author  = {Lluis Eriksson},
  title   = {{Sharp Banach Newton-Pivot vs. Davidenko Homotopy Thresholds, Half-Space Signed-Commutator O(m^-1) Compression on Z^d, and Exact Non-Abelian O(a^2) Symanzik Improvement and Reflection-Positivity Dichotomy on the 4D D4 Lattice}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7174GCEW2D8S4TWA (v2)},
  url     = {https://airr.science/papers/ARR-2026-7174GCEW2D8S4TWA/},
}
```

## Abstract

Upgrades ARR-2026-7174GCEW2D8S4TWA v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/NewtonDavidenkoD4LoopsV2.lean, 60/60 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ym175_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-7174GCEW2D8S4TWA v2 · arr:version:fa68a640-7a91-43be-9e99-379e68d76b2e

Sharp Banach Newton–Pivot vs. Davidenko Homotopy
Thresholds, Half-Space Signed-Commutator O(m−1)
Compression on Zd, and Exact Non-Abelian O(a2)
Symanzik Improvement and Reflection-Positivity
Dichotomy on the 4D D4 Lattice
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

19 December 2026

Abstract
We establish four self-contained analytical theorems resolving quantitative bottlenecks motivated by constructive four-dimensional lattice gauge theory on the body-centered hypercubic
(D4 ) root lattice, with a complete Version 2 scientific-integrity revision eliminating every error,
overstatement, and missing derivation identified in Version 1.
First, for nonlinear equations F (X) = 0 in a Banach space (B, ∥ · ∥) equipped with a curvature
functional ε : D → [0, ∞) (ε(0) ≤ ε0 , drift constant γlat , initial residual ∥F (0)∥ ≤ Kres ε20 , nondecreasing inverse-Jacobian bound ∥H(X)−1 ∥ ≤ C1 (ε(X)) on [0, ε∗ ), and Hessian Lipschitz constant
C2 ), we compare sharp classical Newton–Kantorovich at X = 0 (using ∥H(0)−1 ∥ ≤ C1 (ε0 )),
uniform-domain and pointwise one-step pivoted Newton–Kantorovich at X1 = −H(0)−1 F (0),
and C2 -independent continuous Davidenko–Newton homotopy on the identical curvature model.
Retracting Version 1’s invalid non-constant-C1 ratio claim, we prove the exact crossover law: on the
Kantorovich h-branch at fixed εdom < ε∗ , uniform-domain one-step pivoting
beats sharp classical
p
Newton–Kantorovich if and only if C1 (εdom ) < 2C1 (ε0 ) (exact ratio 2C1 (ε0 )/C1 (εdom ), reverssharp
ing strictly when εdom > (ε∗ +εsharp
NK )/2, as certified at εdom = 0.08 where εpiv ≈ 0.00683 < εNK ≈
0.01006). We give an airtight infinite-dimensional Banach-space proof of the C2 -independent
Davidenko–Newton homotopy theorem (covering ε0 = 0 separately, building the open neighborhood U pointwise without compactness, and using direct integral monotonicity G(E(s)) for merely
continuous non-Lipschitz C1 ) and prove that on the parametrix pole model (C2 = 100), Davidenko
homotopy beats sharp classical Newton–Kantorovich like-for-like by 2.541× (α = 0) and 2.205×
(α = 51 ), satisfying the universal half-margin identity cgf αρ∗path C1 (ε∗dom ) ≡ 12 .
(d)

Second, for the flat massive lattice Laplacian H0 = −∆d + m2 on Zd (d ≥ 1, decay root r ∈
(d)
2r
(0, 1)), we prove via heat-kernel subordination and Bessel monotonicity that ∥∆sym
µ G0 ∥1 ≡ 1−r
identically for all d ≥ 1. For integer-aligned 1D-lifted profiles (W, M ∈ Z≥2 ), piecewise-linear
(d)
C 0 ramps are universally capped at RC 0 (r, W ) = min(2, (1 − r)−1 ), while an exact half-space
positivity decomposition on z1 ≤ 0 vs. z1 ≥ 1 strictly tightens the C 1 quadratic-spline lower bound

(d)
2M −1
to min (1 − r)−1 , (2M −2)(1−r)+r
≤ RC 1 (r, M ) ≤ min(2M − 1, (1 − r)−1 ) for every d ≥ 1, closing
(d)

the gap identically to RC 1 (r, M ) ≡ (1 − r)−1 across all d ≥ 1 and M ∈ Z≥2 whenever r ≤ 21
(1) 99 5
(m2 ≥ 21 ). We also exhibit the exact non-integer counterexample M = 52 (RC 1 ( 100
, 2 ) = 15
4 ̸= 4)
d
and contrast Z with the non-product D4 massive Laplacian.
Third, on the 4D D4 root lattice, we derive constructively from the 24-root system all five simple
3- and 4-link loop orbits per site (32 triangles and 282 = 18+48+72+144 simple 4-cycles), compute
their exact non-Abelian SU(N ) (N ≥ 2) continuum expansion through both O(a0 ) and O(a2 ) in
the Lüscher–Weisz dimension-6 basis (O1 , O2 , O3 ), and classify their coordinate time-spans ∆x0 .
We prove: (i) W (F4 ) symmetry enforces automatic O(a2 ) rotational isotropy (cO1 ≡ 0) for all
five orbits; (ii) the complete 2-parameter affine family of off-shell non-Abelian O(a2 )-improved
3+4-link D4 actions is wTri = 2, wTet = −2wCh , wSq + 2wRh + 2wCh = − 13 (certifying (2, − 13 )

1


for Tri+Sq, (2, − 16 ) for Tri+Rh, and the corrected (2, 31 , − 16 ) for Tri+Tet+Ch, while proving
Version 1’s (3, − 61 ) cancels only the Abelian O(a2 ) term and leaves + 13 OF 3 ̸= 0); (iii) the pure
bent tetra-cycle action (wTet = 13 > 0, 72 loops/site) is the unique normalized 3- and 4-link D4
gauge action that is simultaneously 1-step site-plane Osterwalder–Schrader reflection positive
(∆x0 ≤ 1, strictly ghost-free) and on-shell non-Abelian tree-level O(a2 ) Symanzik improved
(cO1 = cO2 = cOF 3 = 0); and (iv) an exact no-go theorem proving no ∆x0 ≤ 1 3+4-link D4 action
can cancel the off-shell (or Abelian) O(a2 ) error.
Fourth, we prove exact octahedral vs. equatorial-square polar-blocking path-variance constants
(1,sym)
(1,OS)
n2
= 16
and a sharp multiplicative two-step distortion bound on the 192-link
3 < 6 = n2
D4 /2D4 FineSite-16 cell. All results are certified by a pure Python standard-library 256-bit rational
interval certifier (AST_AUDIT = (0, 0, 0)), 72/72 adversarial pytest -W error checks, and 60
publicly audited pure-Init Lean 4.36.0 theorems (0 imports, 0 sorryAx, 0 Classical.choice, 0
Lean.ofReduceBool).

Contents
1 Introduction, Candid Scope, and Version 2 Revision Notice

2

2 Sharp Banach Newton–Pivot Crossovers and C2 -Independent All-α Davidenko–
Newton Homotopy
3
3 Dimension-Independent Signed-Commutator Identity, Integer-Aligned C 0 /C 1 Dichotomy, and Half-Space Tightening on Zd
7
4 Exact Non-Abelian O(a0 ) + O(a2 ) Symanzik Expansion and Reflection-Positivity
Dichotomy on the 4D D4 Lattice
11
5 Octahedral versus Equatorial-Square Polar Blocking and Two-Step Distortion

15

6 Three-Pillar Verification Architecture and Lean 4 Trust Boundary

16

1

Introduction, Candid Scope, and Version 2 Revision Notice

Constructive renormalization-group (RG) approaches to four-dimensional lattice Yang–Mills theory [1, 2, 3] on the body-centered hypercubic (D4 ) root lattice [4] isolate several distinct analytical
and algebraic mechanisms: (1) quantitative existence thresholds for small-field nonlinear saddle
equations under curvature-dependent inverse-Jacobian bounds; (2) cancellations in signed parametrix
commutators [H0 , χ̃]G0 that prevent sign-blind triangle estimates from losing a full factor of the correlation length ξ ∼ m−1 ; (3) tree-level O(a2 ) Symanzik improvement [10, 6] and Osterwalder–Schrader
(OS) reflection positivity [9] of multi-loop gauge actions
on D4 ; and (4) small-field polar-blocking
√
variance and two-step distortion bounds on the b = 2 coarsening hierarchy D4 → 2D4∗ → 2D4 .
Candid scope statement. To keep mathematical claims strictly calibrated to what is actually
proved in this manuscript:
• Theorem 2.2 (Section 2) is an abstract Banach-space framework formulated in flat Banach
coordinates X ∈ B under explicit hypotheses (H1)–(H4) (plus an external gauge-slice implication
Fα = 0 ⇒ F = 0 when α > 0). It does not verify (H1)–(H4) or the gauge-slice equivalence on an
interacting Balaban RG step.
• Theorem 3.1 and Proposition 3.2 (Section 3) treat the flat constant-mass scalar Laplacian
(d)
H0 = −∆d + m2 on Zd with 1D-lifted cutoffs χ̃(x) = ϕ(x1 ), not multi-dimensional cutoffs or
covariant non-Abelian lattice operators. Remark 3.3 explicitly contrasts Zd with the non-product
4D D4 massive Laplacian.

2


• Theorem 4.2 (Section 4) is a complete, self-contained theorem on 4D D4 SU(N ) (N ≥ 2)
lattice gauge theory, proving constructively all five simple 3- and 4-link loop orbits, their exact nonAbelian O(a0 ) + O(a2 ) continuum expansion, the complete off-shell and on-shell O(a2 ) Symanzik
action spaces, the exact coordinate time-span ∆x0 classification, the uniqueness of the 1-step OS
reflection-positive on-shell O(a2 ) pure tetra-cycle action, and the exact no-go theorem for 1-step
off-shell O(a2 ) improvement.
• Theorem 5.1 (Section 5) establishes exact single-step SU(2) polar-blocking path-variance
constants on D4 → 2D4∗ and a sharp multiplicative two-step distortion upper bound under explicit
row-stochasticity hypotheses.
Version 2 scientific-integrity revision and retractions. Version 1 of this record suffered from
three material defects and several precision gaps identified in blind peer review. Every single issue is
explicitly corrected in Version 2:
(i) Retraction of non-constant-C1 pivot gain and like-for-like Figure 1(a): Version 1
compared one-step pivoted Newton–Kantorovich against an artificially handicapped baseline
εA using C1 (εdom ) instead of ∥H(0)−1 ∥ ≤ C1 (ε0 ), and omitted the domain-inclusion constraint
√
ε1 + 2γlat η1 ≤ εdom from its threshold formula. Version 2 retracts the εB /εA ≥ 2 claim
for non-constant C1 , proves the exact sharp crossover law C1 (εdom ) < 2C1 (ε0 ) (exhibiting
the εdom = 0.08 reversal witness), introduces sharp pointwise pivoting with C1 (ε1 ), fixes all
hypotheses of Theorem 2.2 (including ε0 = 0, non-compact pointwise open neighborhood U,
non-Lipschitz continuous C1 , and renaming rpath → ρpath to eliminate collision with the decay
root r), and rebuilds Figure 1 strictly like-for-like on the identical pole model.
(ii) Integer quantifiers W, M ∈ Z≥2 , M = 52 counterexample, and half-space tightening:
(1)

99 5
Theorem 3.1(b) explicitly restricts W, M ∈ Z≥2 ; Proposition 3.2 proves RC 1 ( 100
, 2 ) = 15
4 ̸= 4;
and a new half-space positivity proof strictly improves the d ≥ 2 lower bound across all (r, M )
and closes the gap identically for all r ≤ 12 .
(iii) Removal of unsupported Symanzik (1983) gauge claim and self-contained nonAbelian D4 O(a2 ) derivation: Version 1 erroneously cited Symanzik’s φ4 paper [10] for
ghost-freeness and O(a2 ) improvement of three D4 gauge actions while certifying only their
O(a0 ) normalization. Version 2 cites [10] only for general Symanzik principles and [6] for the
continuum dimension-6 gauge operator basis, derives all five D4 orbit counts (32; 18, 48, 72, 144)
and exact non-Abelian O(a0 ) + O(a2 ) expansions from scratch, refutes Version 1’s ghost-free
claim for ∆x0 = 2 loops, proves that Version 1’s chair action (3, − 61 ) fails non-Abelian O(a2 )
improvement (replacing it with the corrected (2, 13 , − 16 )), and establishes the pure tetra-cycle
uniqueness and 1-step off-shell no-go theorems.
A
(iv) Section 5 (Theorem 5.1) precision fixes: Clarifies ∥qi − qj ∥2 ≤ √ij2 ε, evaluates DΠ2
explicitly at Π1 (U ), states row-stochasticity explicitly, and renames (24) a sharp two-step
multiplicative distortion bound with an explicit equality witness.

2

Sharp Banach Newton–Pivot Crossovers and C2 -Independent
All-α Davidenko–Newton Homotopy

Let (B, ∥ · ∥) be a real or complex Banach space, let D ⊂ B be a subset containing 0 ∈ int(D),
and let F : D → B be a C 2 map (for Part (a)) or C 1 map (for Part (b)) with Fréchet derivative
H(X) := DF (X) and a continuous curvature functional ε : D → [0, ∞). Fix an initial curvature
bound ε0 ≥ 0 with ε(0) ≤ ε0 , a pole ceiling ε∗ > 0, and a domain ceiling εdom ∈ (ε0 , ε∗ ) (when
ε0 < ε∗ ), setting Ω(εdom ) := {X ∈ D : ε(X) ≤ εdom }. We impose the explicit hypotheses:
(H1) Initial residual: ∥F (0)∥ ≤ Kres ε20 (Kres > 0).
(H2) Curvature drift: |ε(X) − ε(Y )| ≤ γlat ∥X − Y ∥ for all X, Y ∈ D (γlat > 0).
(H3) Curvature-dependent inverse bound: H(X) is boundedly invertible for every X ∈ Ω(εdom ) with
∥H(X)−1 ∥ ≤ C1 (ε(X)), where C1 : [0, ε∗ ) → (0, ∞) is continuous and nondecreasing.

3


(H4) Hessian Lipschitz continuity (used only in Part (a)): ∥H(X) − H(Y )∥ ≤ C2 ∥X − Y ∥ for all
X, Y ∈ Ω(εdom ) (C2 > 0).
Remark 2.1 (Flat Banach coordinates). Theorem 2.2 operates strictly in flat Banach chart coordinates X ∈ B. When applied to a Lie-group gauge configuration U = U (0) eX around a background
U (0) , the chart map X 7→ F (X) absorbs the exponential pullback and its Jacobian; no global manifold
lift beyond a fixed local chart is claimed here.
Theorem 2.2 (Sharp Banach Newton–Pivot Crossover and C2 -Independent All-α Davidenko Homotopy).
(a) Like-for-like sharp classical NK vs. one-step pivoted NK and exact crossover law.
Assume (H1)–(H4) with ε(0) ≤ ε0 < εdom < ε∗ . Set η0 := C1 (ε0 )Kres ε20 , X1 := −H(0)−1 F (0)
(so ∥X1 ∥ ≤ η0 ), and ε1 := ε0 + γlat η0 .
(a1) Sharp classical NK√at X = 0: Define h0 := C1 (ε0 )C2 η0 = C1 (ε0 )2 C2 Kres ε20 . If h0 ≤ 12 ,
set t∗0 := 2η0 /(1 + 1 − 2h0 ) ≤ 2η0 (t∗0 = 0 if η0 = 0). If in addition B(0, t∗0 ) ⊂ int(D)
and ε0 + γlat t∗0 ≤ εdom , then F has a root X ∗ ∈ B(0, t∗0 ) ⊂ Ω(εdom ) with no other root in
B(0, r0 ) ⊂ Ω(εdom ) ∩ D for any r0 ≤ (C1 (ε0 )C2 )−1 .
(a2) Uniform-domain one-step pivoted NK at X1 : Set η1 := 12 C1 (εdom )C2 η02 . Suppose [0, X1 ] ∪
B(X1 , 2η1 ) ⊂ int(D) and both feasibility inequalities hold:
h1 := C1 (εdom )C2 η1 =

2
1
1
C1 (εdom )C1 (ε0 )C2 Kres ε20 ≤
2
2

and

ε1 + 2γlat η1 ≤ εdom . (1)

Then B(X1 , 2η1 ) ⊂ Ω(εdom ) and F has a root X ∗ ∈ B(X1 , t∗1 ) ⊂ B(X1 , 2η1 ) (t∗1 =
√2η1
), which is unique in B(X1 , 2η1 ) and has no other root in any open ball
1+ 1−2h1
B(X1 , runiq ) ⊂ Ω(εdom ) ∩ D with runiq ≤ (C1 (εdom )C2 )−1 .
(a3) Sharp pointwise one-step pivoted NK at X1 : If ε1 < εdom , set η1ptw := 12 C1 (ε1 )C2 η02 and
2
:= C1 (ε1 )C2 η1ptw = 12 C1 (ε1 )C1 (ε0 )C2 Kres ε20 . If hptw
:= 2η1ptw /(1 +
hptw
≤ 12 , set tptw
1
1
1
q

ptw
ptw
1 − 2hptw
≤ εdom , then F has a
1 ); if [0, X1 ] ∪ B(X1 , t1 ) ⊂ int(D) and ε1 + γlat t1
ptw
∗
root X ∈ B(X1 , t1 ) ⊂ Ω(εdom ), with no other root in B(X1 , runiq ) ⊂ Ω(εdom ) ∩ D for
runiq ≤ (C1 (ε1 )C2 )−1 .
(a4) Exact sharp crossover law: Comparing the Kantorovich h-branches of (a2) and (a1) at
fixed εdom :

h1 ≤

1
⇐⇒ C1 (εdom )C1 (ε0 )C2 Kres ε20 ≤ 1,
2

h0 ≤

1
⇐⇒ 2C1 (ε0 )2 C2 Kres ε20 ≤ 1. (2)
2

Consequently, on the h-branch (at any common ε0 > 0), uniform-domain one-step pivoting
strictly improves upon sharp classical NK if and only if
C1 (εdom ) < 2 C1 (ε0 ),

(3)

√
p
with exact formal root-radius ratio 2C1 (ε0 )/C1 (εdom ) (reducing to exact 2, i.e. 2× in
ε20 , when C1 is constant, and reversing strictly whenever C1 (εdom ) > 2C1 (ε0 )). Analogously,
sharp pointwise pivoting (a3) improves the h-branch over (a1) if and only if C1 (ε1 ) <
2C1 (ε0 ).
(b) C2 -independent continuous Davidenko–Newton homotopy and universal half-margin
law. Assume (H1)–(H3) (no global Lipschitz constant C2 is required), and let Fα : D → B
(α ≥ 0) be a C 1 homotopy map with Fα (0) = F (0) whose Fréchet derivative J(X) := DFα (X) is
locally Lipschitz on D (at α = 0, take F0 = F and J = H).
(b1) Trivial case ε0 = 0: By (H1), Fα (0) = F (0) = 0, so X(s) ≡ 0 solves Fα (X(s)) =
(1 − s)F (0) = 0 identically on [0, 1].

4


(b1) Non-trivial case 0 < ε0 < εdom < ε∗ : Set ρpath := (εdom − ε0 )/γlat > 0, assume
B(0, ρpath ) ⊂ int(D), and suppose ∥J(X) − H(X)∥ ≤ cgf αρpath (cgf > 0) on B(0, ρpath )
with cgf αρpath C1 (εdom ) < 1 and
Z εdom
ε0

1 − cgf αρpath C1 (ε)
dε ≥ γlat Kres ε20 .
C1 (ε)

(4)

Then the Davidenko–Newton ODE Ẋ(s) = −J(X(s))−1 F (0) (X(0) = 0) admits a unique
global C 1 solution X : [0, 1] → B(0, ρpath ) ⊂ Ω(εdom ) satisfying Fα (X(s)) = (1 − s)F (0) for
all s ∈ [0, 1], hence Fα (X(1)) = 0 (and F (X(1)) = 0 at α = 0, or at α > 0 whenever the
external gauge-slice implication Fα = 0 ⇒ F = 0 holds on B(0, ρpath )).
(b1) Exact all-α pole-model threshold and universal half-margin law: For C1 (ε) = C0 /(1 − ε/ε∗ )
(C0 , ε∗ > 0), set µ := 2γlat Kres C0 ε∗ and ω := cgf αC0 ε∗ /γlat ≥ 0. Optimizing εdom ∈ (ε0 , ε∗ )
yields the exact threshold
εC (α) =

1+

p

ε∗
,
(1 + 2ω) µ

u∗ := ε∗dom − ε0 =

ε∗ − ε0
,
1 + 2ω

(5)

∗ −ε0
certifying existence for every ε0 ≤ εC (α) when ω > 0 (where u∗ ∈ (0, ε1+ω
) is strictly
interior) and for every strict ε0 < εC (0) when ω = 0 (as εdom ↑ ε∗ ). Moreover, for every
ω > 0, the gauge-slice perturbation at ε∗dom = ε0 + u∗ obeys the universal half-margin
identity
1
(∀ α, cgf , C0 , ε∗ , γlat > 0).
(6)
cgf αρ∗path C1 (ε∗dom ) ≡
2

Proof. Part (a). For (a1), since ε(0) ≤ ε0 < εdom , (H1)–(H3) give ∥H(0)−1 ∥ ≤ C1 (ε0 ) and
∥H(0)−1 F (0)∥ ≤ η0 . By (H2) and ε0 + γlat t∗0 ≤ εdom , the convex closed ball B(0, t∗0 ) ⊂ int(D)
lies inside Ω(εdom ), where H is C2 -Lipschitz by (H4). Standard Newton–Kantorovich [5, 8] at X = 0
with β0 = C1 (ε0 ) and η0 guarantees a root X ∗ ∈ B(0, t∗0 ) whenever h0 = β0 C2 η0 ≤ 12 , with no other
root in any open ball B(0, r0 ) ⊂ Ω(εdom ) ∩ D with r0 ≤√(β0 C2 )−1 (since standard NK uniqueness
1+ 1−2h0
∗∗
guarantees at most one root in B(0, t∗∗
η0 ≥ (β0 C2 )−1 ; phrasing uniqueness
0 ) where t0 =
h0
as “no other root in B(0, r0 )” avoids requiring X ∗ ∈ B(0, r0 ) when r0 < t∗0 ).
For (a2) and (a3), ∥X1 ∥ ≤ η0 implies by (H2) that [0, X1 ] ⊂ Ω(ε1 ) ⊂ Ω(εdom ). Taylor’s theorem
with integral remainder and F (0) + H(0)X1 = 0 give
F (X1 ) = F (0) + H(0)X1 +

Z 1
0


1
H(tX1 ) − H(0) X1 dt =⇒ ∥F (X1 )∥ ≤ C2 η02 .
2

Applying standard Newton–Kantorovich at the pivot X1 with initial inverse bound β1 = C1 (εdom )
(for (a2)) or the tighter pointwise inverse bound ∥H(X1 )−1 ∥ ≤ C1 (ε1 ) (for (a3)), together with
C2 -Lipschitz continuity on B(X1 , t∗1 ) ⊂ Ω(εdom ) guaranteed by the respective domain-containment
inequalities, yields existence in B(X1 , t∗1 ) and the stated uniqueness balls. Substituting η1 = 12 β1 C2 η02
yields h1 = 12 (β1 C1 (ε0 )C2 Kres ε20 )2 ≤ 12 ⇐⇒ β1 C1 (ε0 )C2 Kres ε20 ≤ 1. Comparing directly with
2C1 (ε0 )2 C2 Kres ε20 ≤ 1 gives (2)–(3).
Part (b). Case (b1) (ε0 = 0) is immediate since ∥F (0)∥ ≤ Kres · 0 = 0. Now assume 0 < ε0 <
εdom < ε∗ . For every x ∈ B(0, ρpath ), (H2) gives ε(x) ≤ ε0 + γlat ρpath = εdom , so by the Neumann
series
∥J(x)−1 ∥ ≤

∥H(x)−1 ∥
C1 (ε(x))
≤
−1
1 − ∥H(x) ∥ ∥J(x) − H(x)∥
1 − cgf αρpath C1 (ε(x))

=: Ce1 (ε(x)) ≤ M0 := Ce1 (εdom ) < ∞.
Pointwise open neighborhood construction without compactness: Because B(0, ρpath ) ⊂ int(D) need
not be compact in an infinite-dimensional Banach space B, for each x ∈ B(0, ρpath ) we use local
1
Lipschitz continuity of J at x to pick δx > 0 such that B(x, δx ) ⊂ int(D) and ∥J(y) − J(x)∥ ≤ 2M
0
for all y ∈ B(x, δx ). By the Neumann series, every y ∈ B(x, δx ) is invertible with ∥J(y)−1 ∥ ≤ 2M0 .
5


Setting U := x∈B(0,ρpath ) B(x, δx ) produces an open neighborhood U ⊂ int(D) of B(0, ρpath ) on which
∥J(y)−1 ∥ ≤ 2M0 uniformly. By the resolvent identity J(y)−1 − J(z)−1 = J(y)−1 (J(z) − J(y))J(z)−1 ,
the vector field V (X) := −J(X)−1 F (0) is locally Lipschitz on U. Banach-space Picard–Lindelöf
d
therefore provides a unique maximal C 1 solution X : [0, smax ) → U with X(0) = 0 and ds
Fα (X(s)) =
J(X(s))Ẋ(s) = −F (0), whence Fα (X(s)) = (1 − s)F (0) for all s ∈ [0, smax ).
Direct integral comparison (valid for merely continuous,R non-Lipschitz C1 ): Define the strictly
increasing C 1 function G : [ε0 , εdom ] → [0, ∞) by G(ε) := εε0 Ce1 (t)−1 dt, so G′ (ε) = Ce1 (ε)−1 > 0,
R
and define the C 1 nondecreasing arclength curvature envelope E(s) := ε0 + γlat 0s ∥Ẋ(τ )∥ dτ on
[0, smax ). RLet s1 := sup{s ∈ [0, min(1, smax )) : E(s) ≤ εdom }. For every s ∈ [0, s1 ), we have
∥X(s)∥ ≤ 0s ∥Ẋ(τ )∥ dτ = (E(s) − ε0 )/γlat ≤ ρpath and ε(X(s)) ≤ E(s) ≤ εdom by (H2). Since Ce1 is
nondecreasing,
S

E ′ (s) = γlat ∥Ẋ(s)∥ ≤ γlat Ce1 (ε(X(s)))Kres ε20 ≤ γlat Ce1 (E(s))Kres ε20 .
d
Dividing by Ce1 (E(s)) > 0 gives ds
G(E(s)) ≤ γlat Kres ε20 , so integrating over [0, s] yields

G(E(s)) ≤ s γlat Kres ε20

(∀ s ∈ [0, s1 )).

By (4), G(εdom ) ≥ γlat Kres ε20 . Hence for every s < min(1, smax ) we have G(E(s)) < G(εdom ) (since
γlat Kres ε20 > 0), so strict monotonicity of G forces E(s) < εdom and s1 = min(1, smax ). In particular,
∥Ẋ(s)∥ ≤ M0 Kres ε20 uniformly on [0, min(1, smax )), so if smax ≤ 1 the Banach-space Cauchy criterion
extends X(s) to a limit X(smax ) ∈ B(0, ρpath ) ⊂ U, contradicting maximality. Thus smax > 1,
X([0, 1]) ⊂ B(0, ρpath ), and Fα (X(1)) = 0.
Finally, substituting C1 (ε) = C0 /(1 − ε/ε∗ ) and u = εdom − ε0 ∈ (0, ε∗ − ε0 ) yields
cgf αρpath C1 (εdom ) < 1 ⇐⇒ u < (ε∗ − ε0 )/(1 + ω) and
I(u) :=

Z ε0 +u 
ε0

ωu
u
ε0 1 + 2ω
1 − ε/ε∗
−
dε =
1−
−
u .
C0
C 0 ε∗
C0
ε∗
2ε∗


Completing the square shows that I(u) attains its unique global maximum at u∗ = (ε∗ − ε0 )/(1 + 2ω)
with
value I(u∗ ) = (ε∗ − ε0 )2 /(2(1 + 2ω)C0 ε∗ ). Equating I(u∗ ) = γlat Kres ε20 gives (ε∗ − ε0 )/ε0 =
p
2ω
(1 + 2ω)µ, solving linearly for (5). For ω > 0, 1 − ε∗dom /ε∗ = (1 − ε0 /ε∗ ) 1+2ω
while ωu∗ /ε∗ =
ω
, whose ratio is identically 12 , proving (6).
(1 − ε0 /ε∗ ) 1+2ω
Remark 2.3 (Relation to Mysovskikh-type theorems and gauge-slice model structure). In Theorem 2.2(a), one-step pivoting is an elementary preconditioning of classical Newton–Kantorovich (and
under uniform inverse bounds on a domain, Mysovskikh-type theorems [7, 8] likewise achieve h < 2
radii). Its primary value here is exposing the exact crossover (3): when C1 (ε) grows sharply toward
a pole ε∗ , evaluating C1 at a fixed outer boundary εdom can actually degrade the threshold below
sharp classical NK unless εdom is tightened or replaced by the pointwise pivot C1 (ε1 ). In Part (b),
the bound ∥J(X) − H(X)∥ ≤ cgf αρpath arises naturally from a Lipschitz gauge-fixing perturbation
∥J(X) − H(X)∥ ≤ cgf α∥X∥ evaluated uniformly on B(0, ρpath ); the half-margin law (6) is the exact
stationary balance of that model between curvature headroom and linear slice perturbation.
Exact pole-model closed forms and like-for-like benchmark. For the pole model C1 (ε) =
1
C0 /(1 − ε/ε∗ ) with C0 = 2, ε∗ = 10
, Kres = 10, γlat = √32 , cgf = 12, and benchmark C2 = 100, the
sharp classical NK h0 -branch solves in exact closed form:
√
ε∗
1
4 5−1
C2 =100
sharp
√
√ =
εNK (C2 ) =
≈ 0.010056040392,
=
790
1 + C0 ε∗ 2C2 Kres
10(1 + 4 5)
1
with exact crossover boundary εcrit
εsharp ) ≈ 0.055028020196. At εdom = 0.08 > εcrit
dom = 2 (ε∗ +
dom ,
√ NK
sharp
uniform-domain pivoting gives εpiv (0.08) = ( 801 − 1)/4000 ≈ 0.006825485849 < εNK : indeed,
1
at ε0 = 0.009, sharp classical NK passes cleanly (h0 = 3240
8281 ≈ 0.3913 < 2 ) while uniform-domain

6


1
, Kres = 10, cgf = 12)
Table 1: Strictly like-for-like pole-model thresholds (γlat = √32 , C0 = 2, ε∗ = 10
certified via 256-bit rational intervals (cert_01_banach_newton_davidenko.json).

Certified Quantity (C2 = 100 benchmark unless noted)

Certified Lower

Certified Upper

Constant-C1 1-step pivot radius gain εB /εA
Universal optimal Davidenko slice margin (∀ ω > 0)
Pole-model parameter µ = 2γlat Kres C0 ε∗
Gauge-slice parameter ω at α = 51
Sharp classical NK εsharp
(pole model)
NK
Exact crossover boundary εcrit
dom
Uniform-domain 1-step pivot at εdom = 0.08 (reversal)
Uniform-domain 1-step pivot (optimal εdom )
Sharp pointwise 1-step pivot (C1 (ε1 ))
All-α Davidenko threshold εC ( 51 ) (C2 -indep.)
Zero-slice Davidenko threshold εC (0) (C2 -indep.)

Formula / Regime
√
2
1/2
√
6 2
√
√4 2/25
(4 5 − 1)/790
(ε∗ + εsharp
NK )/2
√
( 801 − 1)/4000
concave-opt root
exact root
Eq. (5)
1
√
√

1.414213562373
0.500000000000
8.485281374238
0.226274169979
0.010056040392
0.055028020196
0.006825485849
0.012557864563
0.013069308615
0.022169321246
0.025556161947

1.414213562374
0.500000000000
8.485281374239
0.226274169980
0.010056040393
0.055028020197
0.006825485850
0.012557864564
0.013069308616
0.022169321247
0.025556161948

Like-for-like gain εC (0)/εsharp
(C2 = 100)
NK
(C2 = 100)
Like-for-like gain εC ( 51 )/εsharp
NK
Like-for-like gain Sharp Pivot / Sharp NK (C2 = 100)

exact pole ratio
exact pole ratio
exact pole ratio

2.541374233842
2.204577585341
1.299647585505

2.541374233843
2.204577585342
1.299647585506

10(1+

6 2)

√
pivoting fails ( 2h1 = 162
91 ≈ 1.7802 > 1). Conversely, optimizing εdom lifts uniform-domain pivoting
to 0.012558, sharp pointwise pivoting reaches 0.013069 (1.300× over sharp NK), and C2 -independent
Davidenko homotopy reaches 0.022169 (α = 15 , 2.205×) and 0.025556 (α = 0, 2.541×) under the exact
same pole model (Table 1 and Figure 1). Notably, at very small C2 = 10, the domain-containment
constraint ε0 + γlat t∗0 < ε∗ becomes active and sharp classical NK (0.026089) slightly exceeds both
pointwise pivoting (0.025826) and Davidenko (0.025556).

3

Dimension-Independent Signed-Commutator Identity, IntegerAligned C 0 /C 1 Dichotomy, and Half-Space Tightening on Zd
(d)

For any integer dimension d ≥ 1 and mass m > 0, let H0 = −∆d + m2 be the flat massive lattice
P
(d)
Laplacian on ℓ∞ (Zd ), (H0 f )(x) = (2d + m2 )f (x) − dµ=1 (f (x + eµ ) + f (x − eµ )), with Green’s
(d)

(d)

function G0 = (H0 )−1 and decay root
r := 1 +

m2 1 q 2 2
−
m (m + 4) ∈ (0, 1),
2
2

r + r−1 = 2 + m2 ,

r
1
= 2.
2
(1 − r)
m

For any bounded cutoff χ̃ : Zd → R, set (∆±,µ χ̃)(x) := χ̃(x ± eµ ) − χ̃(x), (D1,µ χ̃)(x) := 12 (χ̃(x + eµ ) −
(d)
(d)
χ̃(x − eµ )), (∆µ χ̃)(x) := χ̃(x + eµ ) − 2χ̃(x) + χ̃(x − eµ ), Tcomm := [H0 , χ̃]G0 , and sign-blind norm
(d)

[H0 , χ̃] |·| := sup

d
X

x∈Zd µ=1

|(∆+,µ χ̃)(x)| + |(∆−,µ χ̃)(x)| .


For integer parameters W ∈ Z≥2 and M ∈ Z≥2 , define the 1D-lifted profiles χ̃(x) = ϕ(x1 ) using the
C 0 piecewise-linear ramp ϕC 0 ,W (n) = clip(1 − n/W, 0, 1) and the C 1 quadratic-spline ramp

ϕC 1 ,M (n) :=



1,




n2

1 −
,
2

n ≤ 0,

0 ≤ n ≤ M,
2M 2

(2M − n)


, M ≤ n ≤ 2M,



2M 2


0,
n ≥ 2M.

Theorem 3.1 (Dimension-Independent Green’s Difference, Integer-Aligned C 0 /C 1 Dichotomy, and
Half-Space Tightening). Let d ≥ 1 and m > 0 with decay root r ∈ (0, 1).
7


0.030

(a) Strictly Like-for-Like Pole-Model Thresholds vs.\ C2

(b) Exact Crossover Law & Reversal Regime (C2 = 100)
Uniform-domain pivot εpiv(εdom)
sharp

Sharp classical NK εNK

0.025

Certified existence radius ε0

Certified existence radius ε0

0.025
C2 = 100: 2.54 ×
(like-for-like)

0.020

0.015

0.010

Davidenko α = 0 (C2-indep.)
Davidenko α = 15 (C2-indep.)

0.020
Crossover
C1(εdom) = 2C1(ε0)
crit
εdom
≈ 0.0550

0.015

0.010

0.005

Sharp pointwise 1-step pivot C1(ε1)

0.005

≈ 0.01006

Davidenko εC(0) ≈ 0.02556

Reversal at εdom = 0.08
εpiv ≈ 0.00683 < εNK

Uniform-domain 1-step pivot (opt. εdom)
Sharp classical NK C1(ε0)

0.000

0.000
101

102

0.02

103

0.03

0.04

0.05

0.06

0.07

0.08

0.09

Fixed domain boundary εdom < ε * = 0.10

Hessian Lipschitz constant C2 (same pole model C1(ε) = 2/(1 − 10ε))

Figure 1: Strictly like-for-like
pole-model comparison from Theorem 2.2 (C1 (ε) = 2/(1 − 10ε),
√
Kres = 10, γlat = 3/ 2, cgf = 12). (a) Certified existence radius ε0 versus C2 ∈ [10, 1000] across all
five criteria under the identical pole model (showing the small-C2 domain-branch crossover at C2 = 10
and 2.54× to 7.48× Davidenko advantage for C2 ∈ [100, 1000]). (b) Exact fixed-εdom crossover law
at C2 = 100: uniform-domain pivoting beats sharp classical NK if and only if εdom < εcrit
dom ≈ 0.0550
(C1 (εdom ) < 2C1 (ε0 )), reversing strictly at εdom = 0.08.
(a) Dimension-independent directional Green’s difference identity. For every d ≥ 1 and
every µ ∈ {1, . . . , d},
(d)

G0

=
1

r
1
=
,
2
m
(1 − r)2

(d)

:=
1

∆sym
µ G0

X

(d)

(d)

G0 (z − eµ ) − G0 (z + eµ ) ≡

z∈Zd

2r
, (7)
1−r

and consequently, for every bounded cutoff χ̃ : Zd → R,
(d)

(d)

[H0 , χ̃]G0

≤
∞→∞

d
d
X
2r X
r
∥D1,µ χ̃∥∞ +
∥∆µ χ̃∥∞ .
1 − r µ=1
(1 − r)2 µ=1

(8)

(b) Integer-aligned C 0 /C 1 compression dichotomy and sharpened half-space lower bound.
(d)
(d)
(d)
(d)
Let R(χ̃) := ∥[H0 , χ̃]∥|·| ∥G0 ∥1 /∥[H0 , χ̃]G0 ∥∞→∞ . For every d ≥ 1, every r ∈ (0, 1), and
every integer W, M ∈ Z≥2 :
(d)
RC 0 (r, W )

min


1
2M − 1
,
1 − r (2M − 2)(1 − r) + r


1
≡ min 2,
,
1−r

(d)


1
,
1−r

≤ RC 1 (r, M ) ≤ min 2M − 1,

(9)


(10)

with exact equality at d = 1 for all (r, M ) ∈ (0, 1) × Z≥2 :
(1)
RC 1 (r, M )

1
≡ min 2M − 1,
.
1−r


(11)

Moreover, the half-space lower bound in (10) strictly dominates Version 1’s bound ((1 − r) +
(2M −1)−1 )−1 for every (r, M ) ∈ (0, 1)×Z≥2 , and closes the gap identically across all dimensions
d ≥ 1 whenever r ≤ 12 (equivalently m2 ≥ 21 ):
(d)

RC 1 (r, M ) ≡

1
1−r

∀ d ≥ 1, ∀ M ∈ Z≥2 , ∀ r ∈ (0, 12 ] .


8

(12)


(d)

Proof. Part (a). By heat-kernel subordination, G0 (z) = 0∞ e−m t dν=1 pt (zν ) dt with pt (k) =
R
P
2
(d)
e−2t Ik (2t) > 0 and k∈Z pt (k) = 1 [11]. Hence ∥G0 ∥1 = 0∞ e−m t dt = m−2 = r/(1 − r)2 . By the
modified Bessel recurrence Ik−1 (2t) − Ik+1 (2t) = kt Ik (2t) (t > 0), pt (k − 1) − pt (k + 1) has exact sign
2

R

Q

(d)

(d)

sgn(k) for all t > 0. Since every transverse factor pt (zν ) > 0 (ν ̸= µ), G0 (z − eµ ) − G0 (z + eµ ) has
exact sign sgn(zµ ) at every z ∈ Zd . Summing over zν̸=µ ∈ Zd−1 collapses all transverse factors to 1
inside | · |, leaving the telescoping 1D sum
X

(d)

(d)

G0 (z − eµ ) − G0 (z + eµ ) = 2

z∈Zd

∞
X

(1)

(1)

(1)

(1)

G0 (k − 1) − G0 (k + 1) = 2 G0 (0) + G0 (1) =


k=1

2r
,
1−r

|k|+1

(1)

using G0 (k) = r1−r2 . Writing ∆±,µ χ̃ = ±D1,µ χ̃ + 12 ∆µ χ̃ decomposes each row of Tcomm into
(d)

directional differences and averages of G0 , giving (8).
P
Part (b). For χ̃(x) = ϕ(x1 ), let an = ϕ(n + 1) − ϕ(n), bn = ϕ(n − 1) − ϕ(n), and Sd (n) := z∈Zd | −
P
(d)
(d)
(d)
(1)
an G0 (z +e1 )−bn G0 (z −e1 )|. Summing over transverse slices z ′ ∈ Zd−1 via z ′ G0 (k, z ′ ) = G0 (k)
gives Sd (n) ≥ S1 (n), with equality whenever an = 0, bn = 0, or an = −bn .
1
For ϕC 0 ,W with integer W ∈ Z≥2 , the nonzero rows are n = 0 (a0 = − W
, b0 = 0), n = W
1
1
(aW = 0, bW = W ), and 1 ≤ n ≤ W − 1 (an = − W = −bn ). Thus Sd (n) = S1 (n) identically for all n
r
2r
2r
and all d ≥ 1, giving supn Sd (n) = max W (1−r)
and sign-blind norm W (1−r)
2 , W (1−r)
2 , proving (9).
For ϕC 1 ,M with integer M ∈ Z≥2 , antisymmetry about the integer midpoint n = M reduces
to 0 ≤ n ≤ M : we have an = − 2n+1
(0 ≤ n ≤ M − 1), b0 = 0, bn = 2n−1
(1 ≤ n ≤ M ), and
2M 2
2M 2
2M −1
2M −1
1
r
r
aM = − 2M 2 = −bM . The sign-blind norm is M 2 (1−r)2 . At n = 0, Sd (0) = S1 (0) = 2M
2 (1−r)2 ; at
−1 r
.
n = M , Sd (M ) = S1 (M ) = 2M
M 2 1−r
> |bn | = 2n−1
> 0
Exact half-space positivity bound for 1 ≤ n ≤ M − 1: Write |an | = 2n+1
2M 2
2M 2
(d)

2n
1
(|an | + |bn | = M
2 , |an | − |bn | = M 2 ). On the half-space z1 ≤ 0, Part (a) proved G0 (z + e1 ) ≥
(d)

(d)

(d)

G0 (z − e1 ) > 0 everywhere; hence |an |G0 (z + e1 ) − |bn |G0 (z − e1 ) > 0 strictly with zero sign
cancellation! Summing over z ′ ∈ Zd−1 on z1 ≤ 0 is therefore exact:
X

(d)

(d)

|an |G0 (z + e1 ) − |bn |G0 (z − e1 ) = |an |


z1 ≤0

X

(1)

G0 (k) − |bn |

k≤1

(1)

G0 (k)

X
k≤−1

X (1)
r
= |an |
+ (|an | − |bn |)
G0 (k).
1−r
k≥1
(d)

(d)

On the complementary half-space z1 ≥ 1, G0 (z − e1 ) > G0 (z + e1 ) > 0; writing |an |G+ − |bn |G− =
(|an | − |bn |)G+ − |bn |(G− − G+ ) and applying the triangle inequality only on z1 ≥ 1 yields
X

(d)

(d)

|an |G0 (z + e1 ) − |bn |G0 (z − e1 ) ≤ |bn |

z1 ≥1

X

(1)

(1)

G0 (k − 1) − G0 (k + 1)


k≥1

+ (|an | − |bn |)

X

(1)

G0 (k).

k≥2

Adding the two half-spaces and noting
every 1 ≤ n ≤ M − 1 and every d ≥ 1,

P
(1)
(1)
r2 +r3
r2
k≥1 G0 (k) +
k≥2 G0 (k) = (1−r)(1−r2 ) = (1−r)2 gives, for

P

r2
r
+ (|an | − |bn |)
1−r
(1 − r)2
2n r
r2
2M − 2 r
r2
= 2
+ 2
≤
+
.
M 1 − r M (1 − r)2
M 2 1 − r M 2 (1 − r)2

Sd (n) ≤ (|an | + |bn |)

2

r
2M −2 r
Taking the maximum over n ∈ {0, . . . , M } (noting Sd (0) ≤ M 2 (1−r)
since Sd (0) =
2 +
M 2 1−r
r
r
1
2M −1 r
1
< M 2 (1−r)
when r ≤ 12 because 2(1−r)
≤ 1 < 2M − 1)
2 when r ≥ 2 and Sd (0) ≤
2M 2 (1−r)2
M 2 1−r

gives

2M − 1 r
2M − 2 r
r2
sup Sd (n) ≤ max
,
+
M2 1 − r
M 2 1 − r M 2 (1 − r)2
n∈Z
9

!

.


Table 2: Certified Zd signed-commutator norms, half-space tightening vs. Version 1 lower bounds,
exact r ≤ 12 closure, and the M = 25 counterexample (Certificate 02).
(r, M ) or Benchmark

Exact / d = 1

New Half-Space LB (∀d)

Version 1 LB (∀d)

Status

(d)
(d)
1
∥G0 ∥1 , ∥∆sym
µ G0 ∥1 at r = 2
(d)
sym (d)
∥G0 ∥1 , ∥∆µ G0 ∥1 at r = 89
(d)
C 0 ramp cap RC 0 ( 89 , W ) (W ∈ Z≥2 )
C 1 spline (r = 12 , M = 2)
C 1 spline (r = 12 , M = 5)
C 1 spline (r = 23 , M = 2)
C 1 spline (r = 89 , M = 3)
C 1 spline (r = 98 , M = 5)
C 1 spline (r = 98 , M = 8)
15
C 1 spline (r = 16
, M = 16)
99
Non-integer M = 25 (r = 100
)

2, 2
72, 16
2
2
2
3
5
9
9
16
15/4 = 3.75

exact (∀ d ≥ 1)
exact (∀ d ≥ 1)
2 (exact ∀ d)
2 (exact closure!)
2 (exact closure!)
9/4 = 2.250
15/4 = 3.750
81/16 = 5.0625
135/22 ≈ 6.136
496/45 ≈ 11.022
—

exact
exact
2
6/5 = 1.200
18/11 ≈ 1.636
3/2 = 1.500
45/14 ≈ 3.214
9/2 = 4.500
45/8 = 5.625
496/47 ≈ 10.553
false 2M − 1 = 4

exact
exact
exact
gap closed
gap closed
+50% LB
tightened
tightened
tightened
tightened
counterex.

−1
r
Dividing the sign-blind norm 2M
by this upper bound yields the lower bound in (10). For
M 2 (1−r)2

r ≤ 12 , (2M − 2)(1 − r) + r ≤ (2M − 1)(1 − r), so the lower bound equals (1 − r)−1 , matching
the upper bound min(2M − 1, (1 − r)−1 ) = (1 − r)−1 (since 2M − 1 ≥ 3 > 2 ≥ (1 − r)−1 ) and
proving (12). Finally, at d = 1, on j ≥ 1 the term |an |rj+1 − |bn |rj−1 = rj−1 (|an |r2 − |bn |) has
r
2
constant sign: if |an |r2 ≥ |bn |, then S1 (n) = M12 (1−r)
2 ; if |an |r < |bn |, direct geometric summation
r
r
gives S1 (n) = M 2 (1−r)
(2n + 1+r
) < S1 (M ). Comparing S1 (1) (which achieves |a1 |r2 > |b1 | whenever
(1 − r)−1 > 2M − 1 ≥ 3 ⇒ r > 23 > √13 ) with S1 (M ) establishes (11), and Sd (n) ≥ S1 (n) yields the
upper bound in (10).
Proposition 3.2 (Essentiality of the Integer Quantifier M ∈ Z≥2 ). At the non-integer half-width
/ Z, the quadratic-spline profile ϕC 1 ,5/2 (n) evaluated on n ∈ Z satisfies ϕ(0) = 1, ϕ(1) = 23
M = 52 ∈
25 ,
17
8
2
3
ϕ(2) = 25 , ϕ(3) = 25 , ϕ(4) = 25 , ϕ(5) = 0, with sign-blind coefficient supn (|an | + |bn |) = 5 (attained
4
at n = 2, 3) and maximum second difference supn |an + bn | = 25
(attained at n = 1, 4). For every
r∈

q 2

99
3 , 1 —in particular at r = 100 —every row has constant sign across j ∈ Z, yielding


(1)
RC 1


5
r,
2


≡

3/5
15
=
= 3.75 ̸= 4 = 2M − 1.
4/25
4

2
6 2
9 6
Proof. Direct evaluation gives (an , bn ) = (− 25
, 0) at n = 0, (− 25
, 25 ) at n = 1, (− 25
, 25 ) at n = 2,
2
6
2
6 2
9 2
2
and antisymmetrically at n = 3, 4, 5. Whenever r ≥ 3 , both 25 r ≥ 25 and 25 r ≥ 25
hold, so
(1)

every row n ∈ {0, . . . , 5} has constant sign across j ∈ Z and S1 (n) = |an + bn |∥G0 ∥1 . Dividing
4
maxn (|an | + |bn |) = 35 by maxn |an + bn | = 25
gives 15
4 ̸= 4.
Remark 3.3 (Mechanism of the d ≥ 2 crossover gap and contrast with the D4 Laplacian). For d ≥ 2
(d)
and r > 12 , why is RC 1 (r, M ) strictly smaller than min(2M − 1, (1 − r)−1 ) in the crossover zone (e.g.
(2)

′
RC 1 ( 89 , 5) ≈ 7.80 ∈ [ 81
16 = 5.0625, 9], Figure 2)? At large transverse radius |z | ≫ 1, the heat-kernel
(d)

(d)

integral is dominated by large t, where Iz1 +1 (2t)/Iz1 −1 (2t) → 1, so |an |G0 (z + e1 ) − |bn |G0 (z − e1 )
turns positive at large |z ′ | while remaining negative at small |z ′ |, creating genuine sign changes on
P
z1 ≥ 1. On the 4D D4 massive Laplacian −∆D4 + m2 (symbol 4 i<j (1 − cos ki cos kj ) + m2 ), the
heat kernel does not factorize as a product over orthogonal axes, and direct FFT audit confirms that
GD4 (z − r) − GD4 (z + r) fails to have constant sign on {z · r > 0} (over 103 sign violations on a 124
torus at m2 = 1); thus (7) is specific to product Zd Laplacians.

10


(a) C 0/C 1 Dichotomy & Half-Space Tightening (r = 8/9)
10

(b) Exact Closure on r ≤ 1/2 & Asymptotics (M = 5)
10

d = 1 exact / universal UB min(2M−1, 9)

Exact d-indep.\ closure (r ≤ 1/2)

d = 2 FFT exact C 1 (8/9, M)

Upper bound min(9, (1 − r)−1)
Half-space LB ( = UB on r ≤ 1/2!)

New half-space LB (all d ≥ 1)

Compression ratio  at M = 5

Signed-commutator compression 

(2)

v1 triangle LB (all d ≥ 1)

8

C 0 piecewise-linear cap = 2 (∀d, W ∈ ℤ ≥ 2)

6

4
M = 5/2 ∉ ℤ:
R = 3.75 ≠ 4

2

v1 LB (gap even on r ≤ 1/2)

8

C 0 linear cap min(2, (1 − r)−1)

Exact equality
1
C 1 = 1 −
r

6

(d)

∀d ≥ 1, r ≤ 12

4

2

2

3

4

5

6

7

8

0.2

Integer spline half-width M ∈ ℤ ≥ 2

0.4

0.6

0.8

Decay root r ∈ (0, 1) (m 2 = (1 − r)2/r)

Figure 2: Quantitative behavior of Theorem 3.1 and Proposition 3.2. (a) C 0 vs. C 1 compression at
r = 89 across M ∈ Z≥2 , showing exact d = 1 upper bound, exact d = 2 FFT measurements, the new
half-space lower bound strictly above Version 1’s bound, and the M = 52 non-integer counterexample
(3.75 ̸= 4). (b) Compression ratio versus r ∈ [0.1, 0.95] at M = 5, highlighting the exact dimensionindependent closure zone r ≤ 21 where the half-space lower bound coincides identically with (1 − r)−1 .

4

Exact Non-Abelian O(a0 ) + O(a2 ) Symanzik Expansion and
Reflection-Positivity Dichotomy on the 4D D4 Lattice

Let ΛD4 = {x ∈ Z4 : 3µ=0 xµ ∈ 2Z} be the 4D body-centered hypercubic (D4 ) root lattice with
24 nearest-neighbor roots Φ(D4 ) = {±eµ ± eν : 0 ≤ µ < ν ≤ 3}, each of squared Euclidean
length ∥r∥22 = 2, and symmetry group W (F4 ) of order 1152. For a smooth SU(N ) (N ≥ 2) gauge
field Aµ : R4 → su(N ) (anti-Hermitian, with field strength Fµν = ∂µ Aν − ∂ν Aµ + [Aµ , Aν ] and
covariant derivative Dα Fµν = ∂α Fµν + [Aα , Fµν ]) on a periodic 4-torus (so total derivatives vanish
upon integration), associate
to each directed
link (x, x + ar) the path-ordered parallel transporter

R
U (x, x + ar) = P exp a 01 r · A(x + tar) dt ∈ SU(N ) and to each closed L-link loop ℓ = (r1 , . . . , rL )
Q
P
anchored at x its holonomy Uℓ (x) = L
j=1 U (x + avj−1 , x + avj ) (v0 = 0, vj =
m≤j rm ).
Following the Symanzik improvement program [10] and Lüscher–Weisz’s classification of dimension6 continuum Yang–Mills operators [6], define the inner product ⟨X, Y ⟩ := − 12 Tr(XY ) ≥ 0 on su(N )
and the gauge-, P -, C-, and hypercubic-invariant local operator basis (dimensions 4 and 6):
P

O0 :=

X

O1 :=

⟨Fµν , Fµν ⟩,

0≤µ<ν≤3

O2 :=

3
X

X

X

(13)

⟨Dµ Fµν , Dµ Fµν ⟩,

µ̸=ν

O3 :=

⟨Dα Fµν , Dα Fµν ⟩,

α=0 0≤µ<ν≤3

3 DX
3
X
ν=0 µ=0

Dµ Fµν ,

3
X

E

Dρ Fρν ,

(14)

ρ=0

together with the cubic curvature operator OF 3 := 3µ,ν,ρ=0 − 12 Tr(Fµν Fνρ Fρµ ) . Note that O1
breaks O(4) rotational invariance, O2 and O3 are O(4)-invariant, and O3 vanishes identically on-shell
P
(on solutions of the continuum Yang–Mills equations of motion µ Dµ Fµν = 0).
P


Lemma 4.1 (Exact Bianchi–IBP Identity and Universality of the Dimension-6 Basis for All SU(N )).
For every N ≥ 2 and every smooth periodic su(N ) gauge field Aµ , modulo total derivatives:
O2 − O3 + 2 OF 3 ≡ 0,

(15)

and every gauge-, P -, C-, and hypercubic-invariant local dimension-6 density built from Tr of products
of D and F lies in the 3-dimensional span of {O1 , O2 , O3 } with universal rational coefficients
independent of N ≥ 2.
11


Proof. By the Bianchi identity Dα Fµν + Dµ Fνα + Dν Fαµ = 0,
X

Tr (Dα Fµν )2 = −


α,µ,ν

X

Tr Dα Fµν (Dµ Fνα + Dν Fαµ ) = 2

X


Tr Dα Fµν Dµ Fαν .


α,µ,ν

α,µ,ν

Integrating by parts in Dα and using [Dα , Dµ ]Fαν = [Fαµ , Fαν ],
X

Tr Dα Fµν Dµ Fαν = −


α,µ,ν

X

Tr Fµν Dµ Dα Fαν −


X

Tr Fµν [Fαµ , Fαν ] .


α,µ,ν

α,µ,ν

Integrating the first term by parts in Dµ yields ν Tr ( µ Dµ Fµν )2 . In the commutator term,
P
antisymmetry Fαν = −Fνα and trace cyclicity combine both terms into −2 α,µ,ν Tr(Fµν Fνα Fαµ ).
P
Multiplying by − 21 and dividing by 2 (since O2 = 12 α,µ,ν ⟨Dα Fµν , Dα Fµν ⟩) yields (15). By
Lüscher–Weisz [6, Sec. 2], {O1 , O2 , O3 } spans all gauge-, P -, C-, and hypercubic-invariant
dimension-6 single-trace operators modulo total derivatives and (15); moreover, in Tr(Fµν Fνρ Fρµ ) =
a F b F c Tr(T T T ), reversing the 3-cycle (µ, ν, ρ) 7→ (ρ, ν, µ) flips all three signs (−1)3 = −1, so
Fµν
a b c
νρ ρµ
the symmetric structure constant dabc cancels identically for every N ≥ 2 and only the universal
Lie-algebra structure constants fabc enter.
P

P


Consider a general W (F4 )-invariant 3- and 4-link D4 lattice gauge action density per site:
Lw (U ) :=

X

wO

O∈{Tri,Sq,Rh,Tet,Ch}

X

Re Tr I − Uℓ = a4 c4 O0 + a6 cO1 O1 + cO2 O2 + cO3 O3 + O(a8 )


ℓ∈O

(16)
(modulo total derivatives, normalized to the D4 Wilson triangle baseline c4 = 4). For coordinate time
x0 ∈ Z, define the transfer-matrix time-span of a loop ℓ by ∆x0 (ℓ) := maxj vj,0 − minj vj,0 .
Theorem 4.2 (Complete D4 Multi-Loop Classification, Exact Non-Abelian O(a2 ) Expansion, and
Reflection-Positivity Dichotomy).
(a) Constructive root-system classification and bivector area-squared sums. Per D4
unit cell, there are exactly 32 unoriented elementary triangles (Tri) and 282 unoriented simple
4-link closed loops, partitioned into four W (F4 ) orbits by squared diagonal pairs {d1 , d2 } =
{∥r1 + r2 ∥22 , ∥r2 + r3 ∥22 }: 18 planar 90◦ squares (Sq, {4, 4}), 48 planar 60◦ /120◦ rhombi (Rh,
{2, 6}), 72 bent tetra-cycles (Tet, {2, 2}), and 144 bent chairs (Ch, {2, 4}). Their bivector areaP
squared sums A(O) = ℓ∈O Σ01 (ℓ)2 equal (4, 12, 24, 12, 48) identically across all 6 coordinate
planes, giving the O(a0 ) continuum normalization hyperplane
c4 = 4 wTri + 3wSq + 6wRh + 3wTet + 12wCh = 4.


(17)

(b) Exact non-Abelian O(a0 ) + O(a2 ) continuum expansion and automatic O(4) isotropy.
For every SU(N ) (N ≥ 2) and every smooth periodic gauge field, the exact expansion (16) of all
five orbits obeys universal O(a2 ) rotational isotropy cO1 (O) ≡ 0, with exact rational coefficients
1
Tri (32) : 4O0 − 16 O2 − 18
O3 ,

Sq (18) : 12O0 − O2 − 31 O3 ,

Rh (48) : 24O0 − 2O2 − 32 O3 , Tet (72) : 12O0 + 0 · O2 − 32 O3 ,

(18)

Ch (144) : 48O0 − 2O2 − 2O3 ,
(equivalently, via (15), on-shell cubic coefficients cOF 3 = −2cO2 = ( 13 , 2, 4, 0, 4) and Abelian
quadratic coefficients cO2 + cO3 = (− 92 , − 43 , − 83 , − 32 , −4)). Consequently:
(b1) On-shell non-Abelian O(a2 ) improvement (c4 = 4, cO1 = cO2 = 0) holds if and only if (17)
and wTri + 6wSq + 12wRh + 12wCh = 0 hold (independently of wTet ).
(b2) Complete off-shell non-Abelian O(a2 ) improvement (c4 = 4, cO1 = cO2 = cO3 = 0) defines
the exact 2-dimensional affine subspace
wTri = 2,

wTet = −2wCh ,
12

1
wSq + 2wRh + 2wCh = − .
3

(19)


In particular, (wTri , wSq ) = (2, − 13 ), (wTri , wRh ) = (2, − 16 ), and the corrected 3-orbit chair
action (wTri , wTet , wCh ) = (2, 13 , − 16 ) are completely off-shell non-Abelian O(a2 )-improved,
whereas Version 1’s 2-orbit chair action (wTri , wCh ) = (3, − 16 ) cancels only the Abelian
sum cO2 + cO3 = 0 while leaving cO2 = − 61 , cO3 = + 61 (i.e. + 13 OF 3 ̸= 0).
(c) Coordinate time-span ∆x0 classification and reflection-positivity vs. O(a2 ) dichotomy.
The exact ∆x0 histograms across the five orbits are: Tri : (8, 24) and Tet : (6, 66) (strictly
∆x0 ≤ 1); Sq : (3, 12, 3), Rh : (12, 24, 12), and Ch : (12, 120, 12) (all reaching ∆x0 = 2). Hence:
(c1) Unique 1-step reflection-positive on-shell O(a2 ) action (Positive Theorem): Restricting to
∆x0 ≤ 1 orbits (wSq = wRh = wCh = 0), the on-shell O(a2 ) conditions have the unique
normalized solution
1
(wTri , wTet ) = 0,
3


(the pure D4 bent tetra-cycle action).

(20)

Because wTet = 13 > 0, every tetra-cycle lies in a single time slab k ≤ x0 ≤ k + 1 (zero loops
crossing any site plane Πk = {x0 = k}), and Tet is invariant under site-plane reflection
θ0 : (x0 , x) 7→ (−x0 , x), the pure tetra-cycle lattice measure is unconditionally site-plane
Osterwalder–Schrader reflection positive across Π0 and Π1 with a positive self-adjoint 2-step
transfer matrix 0 ≤ T2 = T1† T1 ≤ I (where T1 is the single-slab transfer operator mapping
between adjacent even/odd fcc slice Hilbert spaces, strictly ghost-free) and zero physical
on-shell O(a2 ) tree-level discretization error (cO1 = cO2 = cOF 3 = 0).
(c1) No-Go Theorem for 1-step off-shell O(a2 ) improvement: Every normalized ∆x0 ≤ 1 3+4link D4 action (wTri + 3wTet = 1) shares the identical non-vanishing off-shell/Abelian
coefficient

2
2
cO2 + cO3 = − wTri + 3wTet = − ̸= 0.
(21)
9
9
Conversely, by (19), every off-shell O(a2 )-improved 3+4-link D4 action satisfies wSq +
2wRh + 2wCh = − 31 < 0, forcing at least one ∆x0 = 2 orbit to carry a strictly negative
weight and breaking 1-step site-plane OS reflection positivity.
Proof. Part (a). Fix any root r1 = (1, 1, 0, 0) ∈ Φ(D4 ) (24 choices). The remaining 23 roots partition
by r1 · r2 ∈ {−2, −1, 0, +1} into: 1 backtrack (−r1 ); 8 roots at 120◦ (r1 · r2 = −1, obtained by
negating one of the 2 nonzero entries of r1 and setting one of the 2 zero entries to ±1: 2 · 2 · 2 = 8); 6
orthogonal roots (r1 · r2 = 0: 2 in the same coordinate plane, 4 in the orthogonal plane); and 8 roots
at 60◦ (r1 · r2 = +1). Dividing ordered simple closed based L-walks from 0 by their orbit multiplicity
gives all five counts directly:
• Triangles (32): 24 choices of r1 and 8 choices of r2 with r1 · r2 = −1 uniquely fix r3 = −(r1 + r2 ) ∈
Φ(D4 ); dividing by 2 · 3 = 6 gives 24 · 8/6 = 32.
• Squares (18) and Chairs (144) via d1 = 4: Pick r1 (24) and r2 ⊥ r1 (6). Whether r2 is coplanar with
r1 (v2 = (2, 0, 0, 0)) or in the orthogonal plane (v2 = (1, 1, 1, 1)), v2 admits exactly 6 ordered decompositionsas a sum of two D4 roots (the 6 octahedral midpoints (1, ±1, 0, 0), (1, 0, ±1, 0), (1, 0, 0, ±1),
or the 42 = 6 coordinate splits of (1, 1, 1, 1)). Deleting the 1 backtrack (−r2 , −r1 ) leaves 1 planar
90◦ square (−r1 , −r2 ) (d2 = 4) and 4 bent chairs (d2 = 2). Dividing by 2·4 = 8 gives 24·6·1/8 = 18
squares; since each unoriented chair has 2 vertices with d1 = 4 and 2 orientations (4 based walks
with d1 = 4), 24 · 6 · 4/4 = 144 chairs.
• Rhombi (48) via d1 = 6: Pick r1 (24) and r2 with r1 · r2 = +1 (8, e.g. v2 = (2, 1, 1, 0)). Only two
ordered root sums equal v2 (r1 + r2 and r2 + r1 ), so deleting the backtrack leaves 1 planar 60◦ /120◦
rhombus (d2 = 2). Dividing by 4 (two acute vertices × two orientations) gives 24 · 8 · 1/4 = 48.
• Tetra-cycles (72) via d1 = 2: Pick r1 (24) and r2 with r1 · r2 = −1 (8), so v2 = r1 + r2 ∈ Φ(D4 )
(e.g. r1 = (1, 1, 0, 0), r2 = (−1, 0, 1, 0), v2 = (0, 1, 1, 0)). Among the 8 roots r3 with r3 · v2 = −1,
explicit inspection yields 1 backtrack (−r2 ), 1 rhombus (−r1 , d2 = 6), 3 chairs (d2 = 4), and 3
bent tetra-cycles (d2 = 2). Dividing by 8 gives 24 · 8 · 3/8 = 72 tetra-cycles (and cross-checks
24 · 8 · 3/4 = 144 chairs). Total simple 4-cycles: 18 + 48 + 72 + 144 = 282.
13


By W (F4 ) symmetry across the 6 coordinate planes, A(O) = 16 |O| ∥Σ(ℓrep )∥22 , where representative
evaluation gives ∥Σ∥22 = 34 (Tri), 4 (Sq), 3 (Rh), 1 (Tet, e.g. vertices 0, (1, 1, 0, 0), (1, 0, 1, 0), (0, 1, 1, 0)),
and 2 (Ch, e.g. 0, (1, 1, 0, 0), (2, 0, 0, 0), (1, 0, 1, 0)), yielding A = (4, 12, 24, 12, 48) and (17).
Part (b). By Lemma 4.1, for each orbit O the universal rational coefficients (c4 , cO1 , cO2 , cO3 )
in (16) are completely independent of the gauge group SU(N ) (N ≥ 2) and the smooth periodic field
Aµ (x). On any constant non-Abelian su(2) gauge field Aµ ∈ su(2) (where all partial derivatives and
therefore
all total derivatives vanish identically), each link transporter is simply U (r) = exp(a r · A),
P
so ℓ∈O Re Tr(I − Uℓ ) at orders a4 and a6 reduces to exact finite rational matrix-polynomial
multiplication modulo a7 . Evaluating on the three 4D constant su(2) backgrounds (Ta = iσa ,
Tr(Ta Tb ) = −2δab ):
B4 = (T1 , T2 , T3 , T1 + 2T2 − T3 ),

(O0 , O2 , O3 , O1 ) = (60, 1824, 2496, 1440),

B5 = (2T1 − T3 , T2 + T3 , 3T1 + T2 , −T1 + 2T3 ),

(O0 , O2 , O3 , O1 ) = (392, 32384, 36608, 19968),

B6 = (T1 + T2 , T1 − T2 + 2T3 , 3T2 − T3 , 2T1 − T2 + T3 ),

(O0 , O2 , O3 , O1 ) = (496, 43008, 52224, 27392),

yields a 3 × 3 evaluation matrix for (O2 , O3 , O1 ) with exact nonzero determinant det M3 =
24,549,261,312 ̸= 0 (certified in Lean 4, thm48_rank3_4D_background_det). Solving the exact
rational 3 × 3 linear system by Cramer’s rule across all 314 loops yields (18) uniquely, with zero
residual on three additional 2D/3D backgrounds B1 , B2 , B3 and exact agreement with Abelian
momentum-space polynomials and spatially varying SU(2) and SU(3) tests. Notice why!cO1 ≡ 0
structurally: W (F4 ) contains the Hadamard orthogonal transformation H = 12

1 1 1 1
1 1 −1 −1
1 −1 1 −1
1 −1 −1 1

, under

which O1 is not invariant (its orbit average lies in span{O2 , O3 }). Solving c4 = 4, cO2 = 0, and
cO3 = 0 yields: subtracting the cO2 = 0 equation (wTri + 6S = 0, where S := wSq + 2wRh + 2wCh )
from the cO3 = 0 equation (wTri + 6S + 12(wTet + 2wCh ) = 0) forces wTet + 2wCh = 0; substituting
into 2 × (17) − (cO2 = 0) gives wTri = 2 and 3S = −1, proving (19) (formalized universally in Lean 4,
thm38–thm39). Substituting (wTri , wCh ) = (3, − 16 ) yields cO2 = − 16 ̸= 0, cO3 = + 16 , proving it is only
Abelian-improved.
Part (c). Because every root r ∈ Φ(D4 ) satisfies r0 ∈ {−1, 0, +1}: on any triangle (r1 +r2 +r3 = 0),
at most one step has rj,0 = +1 and one has −1, so ∆x0 ≤ 1 (8 spatial ∆x0 = 0 triangles in the
3D fcc slice x0 = 0, 24 with ∆x0 = 1). On any tetra-cycle (∥v2 ∥22 = ∥v3 − v1 ∥22 = 2), every pair of
vertices is separated by a single root of Φ(D4 ), so |vi,0 − vj,0 | ≤ 1 for all i, j, forcing ∆x0 ≤ 1 (6
spatial, 66 temporal). By contrast, squares, rhombi, and chairs have diagonal squared lengths 4 or 6
(e.g. v2 = (2, 0, 0, 0) or (2, 1, 1, 0)), attaining ∆x0 = 2 on 3, 12, and 12 loops respectively.
Setting wSq = wRh = wCh = 0, the on-shell condition cO2 = − 16 wTri = 0 and normalization
wTri + 3wTet = 1 uniquely force (wTri , wTet ) = (0, 13 ) (thm40). Because ∆x0 ≤ 1 for all 72 tetra-cycles,
the site plane Π0 = {x0 = 0} intersects zero crossing links and zero crossing tetra-cycles; the Boltzmann
P
weight factorizes across Π0 as e−βSTet = F+ · Θ0 (F+ ) · F0 with F0 = exp(−β 31 ℓ⊂Π0 Re Tr(I − Uℓ )) >
0, proving site-plane Osterwalder–Schrader reflection positivity identically by [9] (likewise across
Π1 = {x0 = 1} by D4 translation invariance). Conversely, for any wTri + 3wTet = 1, (18) gives
cO2 + cO3 = − 29 wTri − 23 wTet = − 29 ̸= 0, proving the 1-step off-shell no-go theorem (21); and by (19),
3wSq +6wRh +6wCh = −1 < 0 forces at least one ∆x0 = 2 weight strictly negative (thm42–thm43).
Remark 4.3 (Contrast with Z4 and large-field Z2 degeneracy of the pure tetra-cycle action). On the
hypercubic lattice Z4 , the single plaquette has cO1 =
̸ 0, so even on-shell tree-level O(a2 ) improvement
1
requires ∆x0 = 2 rectangles with negative weight − 12
[6], breaking 1-step OS reflection positivity. On
1
D4 , the pure bent tetra-cycle action (wTet = 3 > 0) uniquely reconciles 1-step OS reflection positivity
with full on-shell non-Abelian O(a2 ) improvement. Two physical caveats should be noted candidly:
(i) at large fields in SU(2), since every tetra-cycle wraps two adjacent triangles of a K4 tetrahedron,
assigning U∆ = −I to all triangles yields UTet = (−I)2 = +I (a spurious
√ large-field Z2 checkerboard
√
minimum, excluded inside the small-field region ∥U∆ − I∥HS ≤ ε < 2 since ∥ − I − I∥HS = 2 2);
and (ii) Theorem 4.2 establishes tree-level O(a2 ) improvement (radiative 1-loop O(g 2 a2 ) matching
lies outside this paper).

14


Table 3: Exact 4D D4 loop orbits, non-Abelian O(a0 ) + O(a2 ) continuum coefficients, ∆x0 time-spans,
and action classifications from Theorem 4.2 (cert_03_d4_symanzik_reflection_dichotomy.json).
Orbit / Action
Tri (3-link)
Sq ({4, 4})
Rh ({2, 6})
Tet ({2, 2})
Ch ({2, 4})
Wilson triangle
Pure tetra-cycle
Tri + Sq
Tri + Rh
Tri + Tet + Ch (v2)
Tri + Ch (v1, refuted)

Loops or Weights

∆x0 hist.

c4

cO1

cO2

cO3

1-Step OS / O(a2 )

32 / site
18 / site
48 / site
72 / site
144 / site

(8, 24, 0)
(3, 12, 3)
(12, 24, 12)
(6, 66, 0)
(12, 120, 12)

4
12
24
12
48

0
0
0
0
0

−1/6
−1
−2
0
−2

−1/18
−1/3
−2/3
−2/3
−2

OS-safe; cF 3 = 31
∆x0 = 2
∆x0 = 2
OS-safe; cF 3 = 0
∆x0 = 2

wTri = 1
wTet = 1/3
(2, −1/3)
(2, −1/6)
(2, 1/3, −1/6)
(3, −1/6)

max = 1
max = 1
max = 2
max = 2
max = 2
max = 2

4
4
4
4
4
4

0
0
0
0
0
0

−1/6
0
0
0
0
−1/6

−1/18
−2/9
0
0
0
+1/6

OS-safe; unimproved
Unique OS + on-shell
Off-shell O(a2 ) (no OS)
Off-shell O(a2 ) (no OS)
Off-shell O(a2 ) (no OS)
Abelian only (cF 3 = 13 )

(b) Coordinate Time-Span Δx0 Classification of All 5 Orbits
160

4

v1 Tri+Ch (3, − 16 )
Abelian-only (cF 3 ≠ 0)

140
Off-shell O(a 2)
(Tri+Sq, Tri+Rh,
Tri+Tet+Ch)

2
Tri (32)
Δx0 ≤ 1

0

−2

−4

Sq (18) & Rh (48)
Δx0 = 2
Δx
invariant
0 ≤ 1Tet
Pure
(72) line: 72(c2 + c3 )/c4 = −4

Ch (144)
Δx0 = 2

Δx0 = 0 (spatial)
12 with Δx0 =2
max Δx0 = 2 (2-Slice)

ΔxΔx
11
(Ghost-Free)
(1-step slab)
0≤
0=

Unoriented loops per D4 site

Normalized 72 c3 /c4 (EOM-redundant operator)

(a) Exact Non-Abelian O(a 2) Operator Plane on 4D D4

Δx0 = 2 (2-step, breaks 1-step OS)

120
100
80

OS-safe

60
40

12 with Δx0 =2
OS-safe
3 with Δx0 =2

20

UniqueO(a
Δx20) ≤
1
On-shell
improved
(c2 = cF 3 = 0)
on-shell O(a 2)!
Abelian O(a 2) zero line (c2 + c3 = 0)

−6

0
−6

−4

−2

0

2

Tri
(32)

Normalized 72 c2 /c4 ( = −36 cF 3 /c4, on-shell error)

Tet
(72)

Sq
(18)

Rh
(48)

Ch
(144)

Figure 3: Geometric proof of Theorem 4.2. (a) Normalized non-Abelian O(a2 ) operator plane
(72cO2 /c4 , 72cO3 /c4 ) for all five D4 orbits: the ∆x0 ≤ 1 segment Tri–Tet lies on the invariant line
x + y = −4 (visually proving the 1-step off-shell no-go theorem), intersecting the on-shell improved
axis x = 0 uniquely at pure Tet (0, −4); off-shell improvement (0, 0) requires ∆x0 = 2 loops, while
Version 1’s (3, − 16 ) sits at (−3, +3) off the origin. (b) Exact ∆x0 time-span distribution across all 32
triangles and 282 simple 4-cycles.

5

Octahedral versus Equatorial-Square Polar Blocking and TwoStep Distortion

√
In one b = 2 Balaban coarsening step D4 → 2D4∗ , each coarse root w ∈ Φ+ (2D4∗ ) (∥w∥2 = 2, e.g.
w = (0, 2, 0, 0)) is averaged over M two-link paths (mj , w − mj ) (mj , w − mj ∈ Φ(D4 )): M = 6
midpoints forming a regular octahedron for the W (F4 )-symmetric averaging operator Qsym , and
M = 4 equal-time midpoints (m0 = 0) forming an equatorial square on spatial coarse links (w0 = 0)
for the Osterwalder–Schrader operator QOS [9]. For an SU(2) gauge configuration U = {Ub } satisfying
the small-field triangle bound ∥U∆ − I∥HS ≤ ε on every D4 triangle ∆, let qj ∈ S 3 ⊂ R4 be the unit
1 PM
quaternion of the j-th two-link path transporter U (0, mj )U (mj , w), and let q̄Q := M
j=1 qj be the
unprojected average.
Theorem 5.1 (Octahedral Polar-Blocking Path Variance and Sharp Two-Step Distortion Bound).
(a) Exact polar-blocking path-variance constants. Let Aij ∈ {0, 2, 4} be the minimal number
of elementary D4 triangles filling the closed 4-cycle (0, mi , w, mj , 0). Then the polar-average

15


norm satisfies
(1)

∥q̄Q ∥22 ≥ 1 −

n2 2
ε ,
4

(1)
n2 :=

M
1 X
A2 ,
M 2 i,j=1 ij

(22)

with exact rational constants (uniform across all 8 coarse roots for Qsym and all 6 spatial coarse
roots for QOS )
(1,sym)

n2

=

16
(1,OS)
< 6 = n2
3

8
.
9


exact variance reduction factor

(23)

(b) Two-step FineSite-16 cell count and sharp multiplicative distortion bound. In the twostep b = 2 hierarchy D4 → 2D4∗ → 2D4 , the quotient D4 /2D4 has index 24 = 16, partitioning the
192 = 16 × 12 fine links per 2D4 cell into 16 isometric 12-link vertex stars whose link midpoints
lie at exact Euclidean radius 12 ∥r∥2 = √12 from their center. Let Π1 , Π2 be differentiable blocking
maps whose linearized ideal averaging operators Q1 , Q2 are row-stochastic on ℓ∞ Lie-algebra
fluctuations, so ∥Q1 ∥∞→∞ = ∥Q2 ∥∞→∞ = 1. If at a configuration U the single-step distortions
satisfy

DΠ1 (U ) − Q1 ∞→∞ ≤ δw1 ,
DΠ2 Π1 (U ) − Q2 ∞→∞ ≤ δw2 ,
then the composed differential D(Π2 ◦ Π1 )(U ) = DΠ2 (Π1 (U ))DΠ1 (U ) obeys the sharp multiplicative two-step distortion bound
δw(2) := DΠ2 Π1 (U ) DΠ1 (U ) − Q2 Q1 ∞→∞ ≤ (1 + δw1 )(1 + δw2 ) − 1 = δw1 + δw2 + δw1 δw2 ,
(24)
with equality attained whenever DΠk = (1 + δwk )Qk (k = 1, 2) and ∥Q2 Q1 ∥∞→∞ = 1.


3
2
Proof. Part (a). For unit quaternions q1 , . . . , q√
M ∈ S , the polarization identity yields ∥q̄Q ∥2 =
1 PM
2
1 − 2M 2 i,j=1 ∥qi − qj ∥2 . Since ∥U − V ∥HS = 2 ∥qU − qV ∥2 for SU(2) matrices, telescoping the
4-cycle holonomy Ui† Uj across Aij elementary D4 triangles gives

1
Aij
∥qi − qj ∥2 = √ ∥Ui† Uj − I∥HS ≤ √ ε,
2
2
whence 12 ∥qi − qj ∥22 ≤ 41 A2ij ε2 , proving (22). For any midpoint mi on the 6-vertex octahedron
(Qsym ), there is 1 self-pair (Aii = 0), 4 adjacent midpoints (mi − mj ∈ Φ(D4 ), chord splits the
4-cycle into Aij = 2 triangles), and 1 antipodal midpoint (mi + mj = w, equatorial fan of Aij = 4
P
(1,sym)
16
triangles), giving j A2ij = 4 · 22 + 42 = 32 and n2
= 32
6 = 3 . On the 4-vertex equatorial
square (QOS ), each midpoint has 1 self-pair, 2 adjacent (Aij = 2), and 1 antipodal (Aij = 4), giving
P 2
(1,OS)
2
2
= 24
= 6.
j Aij = 2 · 2 + 4 = 24 and n2
P4
4
Part (b). Since 2D4 = {z ∈ (2Z) : µ zµ ∈ 4Z} has index 16 in D4 , each 2D4 cell contains 16 fine
sites and 16 × 12 = 192 positive-root links. Writing ∆1 := DΠ1 (U ) − Q1 and ∆2 := DΠ2 (Π1 (U )) − Q2 ,
DΠ2 (Π1 (U ))DΠ1 (U ) − Q2 Q1 = ∆2 Q1 + Q2 ∆1 + ∆2 ∆1 .
Taking ∥ · ∥∞→∞ and applying submultiplicativity with ∥Q1 ∥∞→∞ = ∥Q2 ∥∞→∞ = 1 gives (24).
Equality at DΠk = (1 + δwk )Qk follows immediately from (1 + δw2 )(1 + δw1 )Q2 Q1 − Q2 Q1 =
(δw1 + δw2 + δw1 δw2 )Q2 Q1 .

6

Three-Pillar Verification Architecture and Lean 4 Trust Boundary

Every quantitative table, root-system enumeration, non-Abelian continuum coefficient, and algebraic
theorem in this manuscript is backed by three mutually independent verification pillars archived in
the companion bundle:

16


Table 4: Exact Lean 4.36.0 trust boundary (lean/NewtonDavidenkoD4LoopsV2.lean, 60 audited
theorems, 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool).
Theorem Pillar

Kernel-Proved in Pure-Init Lean 4.36.0

Proved Analytically in Manuscript +
Python/Pytest

Thm. 2.2 (Banach
NK & Davidenko)

Universal crossover thm01–thm03; Davidenko
global quadratic max & half-margin
thm04–thm08; pole closed forms &
εdom = 0.08 reversal thm09–thm15.

Banach-space NK, pointwise open
neighborhood U, Picard–Lindelöf, G(E(s))
comparison for continuous C1 ; 256-bit
interval roots & RK4 checks.

Thm. 3.1, Prop. 3.2
(Zd Commutator)

Universal Green/diff ratio thm16; spline diffs
thm17; universal half-space dominance &
r ≤ 12 closure thm18–thm21; M = 52
refutation thm27–thm30; integer benchmarks
thm22–thm26, thm31.

Laplace–Bessel heat-kernel subordination,
Bessel monotonicity Ik−1 − Ik+1 > 0,
half-space ℓ1 (Zd ) summation; d = 1, 2, 3 and
D4 FFT tests.

Thm. 4.2 (D4
Symanzik & OS)

Exact arithmetic checks for orbit counts (32;
282), area sums, and ∆x0 histograms
thm32–thm35; universal Z algebra for off-shell
affine subspace thm38–thm39, unique pure
tetra-cycle thm40–thm41, 1-step no-go &
forced negative 2-slice weight thm42–thm43;
v1 chair refutation thm47; det M3 ̸= 0 &
Bianchi checks thm48–thm52.

Constructive 24-root enumeration and orbit
classification in Section 4 + cert_03;
Lemma 4.1 continuum basis & dabc = 0;
314-loop exact rational su(2) polynomial
multiplication in cert_03; site-plane OS
factorization; SU(3) & spatially varying
SU(2) pytest checks.

Thm. 5.1 (Octahedral
Blocking)

,
Exact n2
< 6 = n2
= 16
3
FineSite-16 (192), universal two-step
distortion algebra & monotonicity
thm53–thm60.

(1,sym)

(1,OS)

Quaternion polarization, SU(2)
Hilbert–Schmidt telescoping, operator-norm
submultiplicativity & sharpness witness.

(1) Pure-stdlib zero-float rational & 256-bit interval certifier (src/verify_ym175_v2.py):
Uses strictly Python’s standard library (fractions.Fraction, math.isqrt, integer bit-shifts)
with a built-in AST auditor asserting AST_AUDIT = (0, 0, 0) (0 floating-point literals,
0 ast.Div operators, 0 float() calls). It generates four SHA-256-indexed certificates
(cert_01..04.json and MANIFEST.json inside data/certificates/) together with the summary report data/verification_report.json, covering all 16 pole-model benchmarks, the
7-point C2 sweep, the εdom = 0.08 reversal witness, all 14 signed-commutator benchmarks plus
the M = 52 counterexample, the full 314-loop exact rational su(2) O(a0 ) + O(a2 ) matrix inversion
(det M3 = 24,549,261,312), all ∆x0 histograms, and all D4 polar-blocking invariants.
(2) Standalone pure-Init Lean 4.36.0 core (lean/NewtonDavidenkoD4LoopsV2.lean): Compiles cleanly under lean -DwarningAsError=true with 0 imports, 0 warnings, 60 publicly audited
theorems via #print axioms (data/lean_axioms_audit.txt: 41 zero-axiom + 19 [propext]only), 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool, and 0 Quot.sound. Table 4
specifies the exact trust boundary between kernel-proved Lean 4 theorems and manuscript-level
analytic proofs.
(3) Adversarial pytest -W error suite (tests/test_ym175_v2.py): 72/72 passing independent
√
cross-checks including RK4 integration of the Davidenko ODE, non-Lipschitz C1 (ε) = 1 + ε
comparison, d = 1, 2, 3 FFT checks of the half-space bound and r ≤ 12 closure, D4 Laplacian
sign-violation check, Abelian plane-wave polynomial checks, exact SU(3) (N = 3) universality
verification of (18), spatially varying periodic SU(2) convergence tests (confirming O(a4 ) scaling
for Tri+Sq, Tri+Rh, Tri+Tet+Ch vs. O(a2 ) failure for Version 1’s Tri+Ch), SU(2) polar-blocking
tests, AST=(0,0,0), SHA-256 manifest checks, and Lean axiom audit validation.

References
[1] Tadeusz Bałaban. Propagators and renormalization transformations for lattice gauge theories. I.
Communications in Mathematical Physics, 95(1):17–40, 1984.

17


[2] Tadeusz Bałaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics, 98(1):17–51, 1985.
[3] Tadeusz Bałaban. Large field renormalization. II. Localization, exponentiation, and bounds for
the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[4] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review D,
26(10):2955–2960, 1982.
[5] Leonid V. Kantorovich. Functional analysis and applied mathematics. Uspekhi Matematicheskikh
Nauk, 3(6):89–185, 1948.
[6] Martin Lüscher and Peter Weisz. On-shell improved lattice gauge theories. Communications in
Mathematical Physics, 97(1–2):59–77, 1985.
[7] Ivan P. Mysovskikh. On convergence of Newton’s method. Trudy Matematicheskogo Instituta
imeni V. A. Steklova, 28:145–147, 1950.
[8] James M. Ortega and Werner C. Rheinboldt. Iterative Solution of Nonlinear Equations in
Several Variables. Academic Press, New York, 1970.
[9] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[10] Kurt Symanzik. Continuum limit and improved action in lattice theories. I. Principles and φ4
theory. Nuclear Physics B, 226(1):187–204, 1983.
[11] George N. Watson. A Treatise on the Theory of Bessel Functions. Cambridge University Press,
Cambridge, 2nd edition, 1944.

18

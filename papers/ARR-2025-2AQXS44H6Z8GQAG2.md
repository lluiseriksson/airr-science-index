# Geometry, Membranes, and Life as a Resource Boundary: Exact Isoperimetric Feasibility Ceilings, Transmembrane Transport-Insulation Trade-Offs, Multi-Compartment Optimality, and Collapse Phase Boundaries

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2025-2AQXS44H6Z8GQAG2/](https://airr.science/papers/ARR-2025-2AQXS44H6Z8GQAG2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2025-2AQXS44H6Z8GQAG2/ARR-2025-2AQXS44H6Z8GQAG2-v2.pdf](https://airr.science/papers/ARR-2025-2AQXS44H6Z8GQAG2/ARR-2025-2AQXS44H6Z8GQAG2-v2.pdf)
- **AIRR Identifier:** `ARR-2025-2AQXS44H6Z8GQAG2` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, isoperimetric inequality, membrane transport, reaction-diffusion, Robin boundary condition, nonequilibrium thermodynamics, Hellinger dissipation floor, Loomis-Whitney inequality, Cayley tree, membrane folding, resource boundary, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.62/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20252aqxs44h6z8gqag2.v2](https://n2t.net/ark:/77985/a1arr20252aqxs44h6z8gqag2.v2)

## How to Cite

> Lluis Eriksson (2026). Geometry, Membranes, and Life as a Resource Boundary: Exact Isoperimetric Feasibility Ceilings, Transmembrane Transport-Insulation Trade-Offs, Multi-Compartment Optimality, and Collapse Phase Boundaries. AIRR.SCIENCE, ARR-2025-2AQXS44H6Z8GQAG2 (v2). https://airr.science/papers/ARR-2025-2AQXS44H6Z8GQAG2/

```bibtex
@article{arr_2025_2aqxs44h6z8gqag2,
  author  = {Lluis Eriksson},
  title   = {{Geometry, Membranes, and Life as a Resource Boundary: Exact Isoperimetric Feasibility Ceilings, Transmembrane Transport-Insulation Trade-Offs, Multi-Compartment Optimality, and Collapse Phase Boundaries}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2025-2AQXS44H6Z8GQAG2 (v2)},
  url     = {https://airr.science/papers/ARR-2025-2AQXS44H6Z8GQAG2/},
}
```

## Abstract

We present a self-contained, mathematically rigorous, and formally verified revision (v2) of ARR-2025-2AQXS44H6Z8GQAG2. Replacing v1's proof-free conceptual synthesis and outsourced quantum-coherence pipeline, we establish an exact continuum and discrete geometric-thermodynamic theory of resource-bounded compartments whose bounding membrane dOmega must simultaneously insulate an interior Omega against passive dissipative leakage and supply transmembrane free-energy or chemical flux to sustain bulk dissipative maintenance demand. Six interlocking results are proved from first principles: (i) Continuum Isoperimetric Ceilings and Coupled Diffusion: exact surface-to-volume ratio floor |dOmega|/|Omega| >= q_bulk/J_net, d-ball radius ceiling R_max^(d) = d J_net/q_bulk, supercritical collapse-time divergence t_col(R) = e_0 R / [q_bulk (R - R_max^(d))], worst-case extremality of the Euclidean ball via isoperimetric shape factor Psi(Omega), hollow d-shell factor-d tightening and exact two-sided shell identities (2/w in d=2 and strict excess (1-eta)^2/[w(1+eta+eta^2)] in d=3), and the exact coupled Robin-Fick radial reaction-diffusion root R_Robin^(d) = (D/P_m)(sqrt(1 + 2 d P_m^2 Delta_c / (D q_bulk)) - 1) < min(R_mem^(d), R_diff^(d)); (ii) Membrane Insulation-Transport Duality: exact diffusive-barrier optimal thickness delta* = sqrt(L_0/c_m), bounded two-sided viable window (delta_-, delta_+), unconditional floor resource horizon kappa_0 >= J_0 - 2 sqrt(L_0 c_m), exponential-screening collar optimum delta*_exp = m^(-1) ln(m L_0 / c_m), and crowded pore-fraction trade-off phi* = a_1/(2 gamma) proving dual impossibility of pure insulators and pure pores; (iii) Thermodynamic Chemical-Compartment Dissipation Floor: Hermite-Hadamard Hellinger floor (x-y) ln(x/y) >= 4 (sqrt(x)-sqrt(y))^2 >= 2 (x-y)^2/(x+y), unconditional transmembrane power floor, algebraic concentration-ratio horizon sqrt(r_max) < 1 + (1/2) sqrt(J_pump/(k_B T P_m c_out)), and strict radius shrinkage with chemical contrast; (iv) Discrete Lattice Isoperimetry vs. Hyperbolic Tree Escape: exact 2D/3D lattice box ratios, Loomis-Whitney edge-isoperimetric floors (|d_E S|^2 >= 16 |S| on Z^2 and |d_E S|^3 >= 216 |S|^2 on Z^3), contrasted against k-regular Cayley trees (|d_E S| = (k-2)n + 2) enabling unbounded-scale feasibility; (v) Multi-Compartment Division, Folding, and Vascularization: exact N^(1/d) dispersed mitotic area gain, packed multicellular cluster suffocation, excluded-volume optimal folding lambda* and choking lambda_choke, and volume-independent active fraction 1 - phi_v* = K_v/(K_v + q_bulk); and (vi) Quantifier-Clean Pipeline, Classical CMI Bridge, and Five Exact Counterexamples (CE1-CE5). All 48 headline declarations are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, 0 warnings, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float exact Fraction/SymPy suite (7/7 suites, 8/8 pytest -W error) in public MIT repository lluiseriksson/geometry-membranes-resource-boundary-v2 (tag v1.0.1). Proved theorems are strictly demarcated from unverified empirical cell-biology and origin-of-life hypotheses.

## Full Text

AIRR.SCIENCE · ARR-2025-2AQXS44H6Z8GQAG2 v2 [Quantum Physics] 10 Dec 2026

Geometry, Membranes, and Life as a Resource
Boundary:
Exact Isoperimetric Feasibility Ceilings, Transmembrane Transport–Insulation Trade-Offs,
Multi-Compartment Optimality, and Collapse Phase Boundaries
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 10, 2026

(Revision v2 of ARR-2025-2AQXS44H6Z8GQAG2)
Abstract

We present a self-contained, mathematically rigorous, and machine-checked revision (v2)
of ARR-2025-2AQXS44H6Z8GQAG2. Replacing v1’s proof-free conceptual synthesis and outsourced quantum-coherence pipeline, we establish an exact continuum and discrete geometricthermodynamic theory of resource-bounded compartments whose bounding membrane ∂Ω
must simultaneously insulate an interior Ω against passive dissipative leakage and supply
transmembrane free-energy or chemical flux to sustain bulk dissipative maintenance demand.
Six interlocking results are proved from first principles: (i) Continuum Isoperimetric
Ceilings and Coupled Diffusion: For any bounded compartment Ω ⊂ Rd (d ≥ 2) with
net boundary flux Jnet > 0 and volumetric demand qbulk > 0, steady-state feasibility holds if
(d)
and only if |∂Ω|/|Ω| ≥ qbulk /Jnet , yielding the exact d-ball radius ceiling Rmax = dJnet /qbulk ,
(d)
supercritical collapse time tcol (R) = e0 R/[qbulk (R − Rmax )], worst-case extremality of the Eu(d)
clidean ball among equal-volume bodies via the isoperimetric shape factor Ψ(Ω) ≥ (rV /Rmax ),
factor-d thin-shell tightening for outer-supplied hollow d-shells alongside exact two-sided shell
identities (2/w in d = 2 and strict excess (1 − η)2 /[w(1 + η + η 2 )] in d = 3), and the exact coup
(d)
2 ∆c/(Dq
pled Robin–Fick radial reaction–diffusion root RRobin = (D/Pm ) 1 + 2dPm
bulk ) −

(d)
(d)
1 < min(Rmem , Rdiff ); (ii) Membrane Insulation–Transport Duality: Resolving v1’s
monotonic-thickness fallacy, we prove by exact completion of the square that a diffusivebarrier membrane with
cm δ achieves its unique global
p net flux Jnet (δ) =⋆J0 − κ0 − L0 /δ −√
maximum at δ ⋆ = L0 /cm with peak Jnet
= J0 − κ0 − 2 L0 cm , bounded two-sided
vi√
able window (δ− , δ+ ), and unconditional resource horizon whenever κ0 ≥ J0 − 2 L0 cm ; we
⋆
prove matching global optima for exponential-screening collars (δexp
= m−1 ln(mL0 /cm ))
⋆
and crowded pore-fraction membranes (ϕ = a1 /(2γ), proving dual impossibility of pure
insulators ϕ = 0 and pure pores ϕ = 1); (iii) Thermodynamic Chemical-Compartment
Dissipation Floor: Combining
Hermite–Hadamard convexity of 1/t with AM–GM, we
√
√
prove (x − y) ln(x/y) ≥ 4( x − y)2 ≥ 2(x − y)2 /(x + y), establishing an unconditional
√
√
transmembrane power floor
pmem ≥ 4kB T Pm ( cin − cout )2 , an algebraic concentration-ratio
p
√
horizon rmax < 1 + 12 Jpump /(kB T Pm cout ), and strict radius shrinkage with chemical contrast; (iv) Discrete Lattice Isoperimetry vs. Hyperbolic Tree Escape: We prove exact
2D/3D lattice box edge-boundary ratios, full Loomis–Whitney discrete edge-isoperimetric floors
(|∂E S|2 ≥ 16|S| on Z2 and |∂E S|3 ≥ 216|S|2 on Z3 ), and contrast finite-size Euclidean collapse
against k-regular Cayley trees (k ≥ 3), where |∂E S| = (k − 2)n + 2 guarantees unbounded-scale
feasibility whenever (k − 2)Jnet ≥ q; (v) Multi-Compartment Division, Folding, and
Vascularization: We prove exact N 1/d area gain for dispersed mitotic division, packed multicellular cluster suffocation Rcl ≤ dJnet /(ηpack qbulk ), exact excluded-volume optimal membrane
⋆
folding λ⋆ = qbulk V /[A0 (Jnet +αδqbulk )] with peak active volume Vact
= Jnet V /(Jnet +αδqbulk )
and membrane choking at λchoke = V /(αδA0 ), and volume-independent active fraction
1 − ϕ⋆v = Kv /(Kv + qbulk ) for vascularized architectures; and (vi) Quantifier-Clean Pipeline,
Classical CMI Bridge, and Five Exact Counterexamples: We upgrade v1’s ceiling/floor (κ↑ /κ↓ ) and CMI recoverability pipeline self-containedly and exhibit five exact

1


rational witnesses refuting isometric scale invariance, monotonic membrane thickening, spherical optimality, ceiling-to-floor conflation, and unbounded folding or unvascularized packing.
All 48 headline declarations are machine-checked in standalone zero-Mathlib Lean 4.36.0
(-DwarningAsError=true, 0 sorry, 0 warnings, 0 native_decide, axioms strictly within
[propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float exact
Fraction/SymPy verification suite (7/7 suites, 8/8 pytest -W error) in public MIT repository lluiseriksson/geometry-membranes-resource-boundary-v2 (tag v1.0.1). Proved
mathematical theorems are strictly demarcated from unverified empirical cell-biology and
origin-of-life hypotheses.

Contents
1 Introduction, Scope, and Resolution of v1 Structural Defects
1.1 Direct Audit and Resolution of v1 Deficiencies . . . . . . . . . . . . . . . . . . .
1.2 Non-Duplication with Companion Papers . . . . . . . . . . . . . . . . . . . . . .

3
3
4

2 Continuum Boundary-vs.-Volume Feasibility Ceilings and Coupled Diffusion

4

3 Membrane Insulation–Transport Duality and Chemical Dissipation Floors
3.1 Thermodynamic Chemical-Compartment Dissipation Floor and Contrast Horizon

8
9

4 Discrete Graph/Lattice Isoperimetry vs. Hyperbolic Tree Escape

11

5 Multi-Compartment Division, Membrane Folding, and Vascularization

12

6 Quantifier-Clean Ceiling/Floor Pipeline, Classical CMI Bridge, and Five Sharp
Counterexamples
14
6.1 Five Exact Counterexamples Refuting Scale-Invariant and Monotonic-Membrane
Claims . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
7 Strict Epistemic Scope, Limitations, and Demarcation

16

8 Formal Verification, Cross-Reference Table, and Reproducibility

17

2


1

Introduction, Scope, and Resolution of v1 Structural Defects

A physical compartment that maintains an internal nonequilibrium state against a dissipative
environment is bounded by an interface—a membrane—whose geometry governs two fundamentally
coupled physical budgets. On the one hand, passive dissipation, chemical degradation, or
nonequilibrium organization maintenance in the interior scales extensively with the compartment
volume |Ω| (and locally with diffusive transport path lengths inside Ω). On the other hand,
free-energy import, nutrient uptake, waste export, and passive cross-interface leakage traverse
the boundary ∂Ω and scale with the interfacial area |∂Ω| and membrane structure δ. While
qualitative “surface-to-volume” heuristics date back at least to Haldane [9], Krogh [11], and
Thiele [17], turning the slogans of geometry, membranes, and life as a resource boundary into
an audit-grade, formally verified mathematical theory requires exact sharp inequalities across
continuum geometry, coupled reaction–diffusion PDEs, transmembrane transport–insulation tradeoffs, nonequilibrium thermodynamics, discrete graph/lattice isoperimetry, and multi-compartment
architecture.

1.1

Direct Audit and Resolution of v1 Deficiencies

Version 1 of ARR-2025-2AQXS44H6Z8GQAG2 was a six-page conceptual synthesis that linked an
operational maintenance-power program across companion papers (ARR-2025-7GXFT1VQV98JNA6Q,
ARR-2025-76C3S3SSMP8HJ8NF, ARR-2025-1Q29S482V08T1VV0, ARR-2025-1D8QJ84MY09CNBJ8,
ARR-2025-528FY1PGWT8QEVWQ, and ARR-2025-03RW5SHK35815BZR [3, 4, 6, 7]) while treating its
own novel technical content as a one-line calculus bound (1 − F ≤ − ln F ) and a proof-free Davies
rate bound. A critical audit of v1 exposes five structural defects that this revision (v2) resolves
directly and completely (summarized in Table 1):
1. Absence of Actual Boundary-vs.-Volume Geometry: v1 spoke of “geometry” and
“membranes” purely through a one-dimensional separation scalar ϵ suppressing cross-interface
leakage, never formulating or proving any surface-to-volume feasibility inequality, isoperimetric
ceiling, diffusive penetration depth, or discrete lattice bound. In v2, Sections 2 and 4
prove sharp continuum d-dimensional and discrete graph/lattice feasibility ceilings from first
principles.
2. Monotonic-Thickness Fallacy (Missing Transport–Insulation Duality): v1 implicitly
treated increasing collar thickness ϵ as monotonically beneficial (driving κ↑ (ϵ) → 0), ignoring
that a physical membrane simultaneously restricts transmembrane supply and incurs thicknessdependent upkeep or translocation cost. Section 3 proves that net boundary flux Jnet (δ) is
strictly unimodal with an exact finite optimal thickness δ ⋆ , a bounded two-sided viable window
(δ− , δ+ ), and an unconditional resource horizon when a leakage floor κ0 exceeds the critical
margin. Counterexample 6.3 refutes monotonic thickening explicitly.
3. Unproved “Biology-Grade E-Track” (Assumption 4.3): v1 left all non-pinching power
lower bounds conditional on an unproved Assumption 4.3. In v2, Section 3.1 replaces
that gap on the classical chemical-compartment track with an unconditional nonequilibrium
√
√
Fickian entropy-production Hellinger floor pmem ≥ 4kB T Pm ( cin − cout )2 and an explicit
concentration-ratio horizon, while clearly demarcating open quantum conditional-expectation
extensions [4].
4. Outsourced Proofs and Floating-Point Verification: v1 outsourced almost every proof to
companion preprints and checked only floating-point samples. Revision v2 proves every derived
result inline from first principles (explicitly citing only textbook Euclidean isoperimetry [14]
and the 3D Loomis–Whitney projection inequality [12] where invoked), machine-checks all 48
algebraic, order-theoretic, geometric, discrete, and counterexample headline declarations in
standalone zero-Mathlib Lean 4.36.0 (0 sorry, 0 warnings), and cross-verifies them with an
AST-audited zero-float exact rational/SymPy suite.
3


Table 1: Audit of v1 structural defects and their exact self-contained resolutions in v2.
Dimension

v1 Limitation / Material
Objection

v2 Self-Contained Resolution

Geometric core

1D separation parameter ϵ only; no
|∂Ω| vs. |Ω| or isoperimetric theorems.

Membrane physics

Treated thicker collar as monotonically
helpful; ignored supply/upkeep
penalty.

Thermodynamic
track

Outsourced ∆-track; left biology-grade
E-track unproved (Assumption 4.3).

Scale-up & folding

Unaddressed; no mitotic, packing,
folding, or vascular optimality results.

Proof & verification

Outsourced proofs; float checks; legacy
archive citations.

Exact d-ball Rmax , collapse time,
isoperimetric Ψ(Ω), hollow d-shells,
coupled Robin–Fick PDE, and
Loomis–Whitney Z2 /Z3 theorems (§2,
§4).
p
Exact diffusive (δ ⋆ = L0 /cm ),
⋆
exponential-collar (δexp
), and
⋆
pore-fraction (ϕ ) duality optima +
bounded window (δ− , δ+ ) (§3).
Self-contained Fickian Hellinger floor
√
√
4kB T Pm ( cin − cout )2 + contrast
horizon rmax (§3.1).
Exact mitotic N 1/d gain, packed
⋆
suffocation, folded active volume Vact
,
⋆
and vascular 1 − ϕv (§5).
100% self-contained proofs; 48
Lean 4.36.0 audited theorems;
zero-float Python/SymPy; canonical
AIRR citations (§8).

(d)

5. Epistemic Conflation with Empirical Cell Biology: v1 framed a speculative membraneembedded spin probe alongside an operational reading of “life” without a strict boundary
between proved theorems and biological hypotheses. Section 7 enforces an explicit three-tier
epistemic boundary: proved mathematical theorems, exact rational/symbolic counterexamples,
and external unproved empirical cell-biology or origin-of-life hypotheses.

1.2

Non-Duplication with Companion Papers

This work is strictly distinct from the companion cognitive-availability paper ARR-2025-4MV7N
KFB2G9KXV82 [5] (which treats finite-state Markov spectral gaps, coupled multi-feature KKT
water-filling, and active-inference belief-encoding maps) and from the quantum Davies/AQFT
coherence series [3, 4, 6, 7]. Here we develop the dedicated geometric and membrane resourceboundary core: continuum and discrete isoperimetry, reaction–diffusion transport, transmembrane
thickness and pore-fraction duality, chemical-compartment dissipation, multi-compartment folding/vascularization, and exact refutations of scale-invariant living-system claims. Throughout,
“life” is used strictly in the operational mathematical sense of a spatially bounded compartment
sustaining a nonzero nonequilibrium internal state under finite boundary flux; no biological
definition of life and no unproved empirical biological claims are made.

2

Continuum Boundary-vs.-Volume Feasibility Ceilings and Coupled Diffusion

Let Ω ⊂ Rd (d ≥ 2) be a bounded Lipschitz domain with d-dimensional Lebesgue volume
V = |Ω| > 0 and (d − 1)-dimensional Hausdorff boundary area A = |∂Ω| > 0. Suppose internal
nonequilibrium organization maintenance consumes volumetric free-energy power density qbulk > 0,
while the bounding membrane ∂Ω sustains a net inward free-energy or resource flux density
Jnet = Jin − Jleak − qsurf (gross transmembrane import minus passive leakage drain and surface
upkeep cost per unit area).

4


Theorem 2.1 (Universal Surface-to-Volume Feasibility Law and d-Ball Ceiling). Let V > 0,
A ≥ 0, and qbulk > 0. Steady-state resource balance requires AJnet ≥ V qbulk .
(a) Zero-Horizon Gate: If Jnet ≤ 0, then AJnet < V qbulk for every boundary area A ≥ 0; no
compartment geometry of any shape or volume is feasible.
(b) Surface-to-Volume Ratio Floor: If Jnet > 0, then AJnet ≥ V qbulk holds if and only if
qbulk
A
=: Λcrit .
≥
V
Jnet

(1)

d of radius R > 0,
(c) Exact d-Ball Radius Ceiling: For a d-dimensional Euclidean ball BR
d
d−1
d/2
V = ωd R and A = dωd R
(where ωd = π /Γ(d/2 + 1) > 0), so feasibility holds if and
only if
d Jnet
(d)
R ≤ Rmax
:=
.
(2)
qbulk
(d)

(d) Supercritical Collapse-Time Divergence: For R > Rmax and initial internal free-energy reserve
E0 = e0 V > 0, the net volumetric deficit rate Dvol (R) := qbulk − Rd Jnet > 0 forces reserve
exhaustion within
e0
e0 R
tcol (R) =
=
,
(3)
(d) 
Dvol (R)
qbulk R − Rmax
(d)

exhibiting an exact (R − Rmax )−1 critical divergence at the collapse phase boundary.
Proof. (a) Since A ≥ 0 and Jnet ≤ 0, AJnet ≤ 0 < V qbulk . (b) Dividing both sides of V qbulk ≤
AJnet by the positive product V Jnet preserves equivalence and yields (1). (c) Substituting
V = ωd Rd−1 R and A = dωd Rd−1 and canceling the positive factor ωd Rd−1 gives Rqbulk ≤
(d)
dJnet , equivalent to (2). (d) When R > Rmax = dJnet /qbulk , multiplying by qbulk /R > 0 gives
dJnet /R < qbulk , so Dvol (R) > 0. Factoring qbulk yields Dvol (R) = qbulk
R (R − dJnet /qbulk ) =
(d)
qbulk
R (R − Rmax ), whose reciprocal multiplied by e0 is (3).

(Lean 4: resource_balance_iff
_sv_floor, zero_horizon_unconditional_infeasibility, ball_feasibility_radius_ceiling,
ball_supercritical_collapse_time.)
Theorem 2.2 (Isoperimetric Extremality of the Ball and Isometric Non-Invariance). Let Ω ⊂ Rd
(d ≥ 2) be a bounded Lipschitz domain with volume V = ωd rVd (volume-equivalent radius rV > 0)
and boundary area A = |∂Ω|. Define the dimensionless Euclidean isoperimetric shape factor
Ψ(Ω) :=

A
A
=
≥ 1,
d−1
1/d (d−1)/d
d ωd rV
d ωd V

(4)

where Ψ(Ω) ≥ 1 holds for every bounded Lipschitz domain (and more generally every set of finite
perimeter) by the Euclidean isoperimetric inequality [14], with equality if and only if Ω is a ball
(up to null sets). Then:
(d)

(a) Shape-Factor Volume Ceiling: Ω is resource-feasible if and only if rV ≤ Ψ(Ω) Rmax , equivalently
(d) d
V ≤ Vmax (Ψ) := ωd Ψ(Ω) Rmax
.
(5)
In particular, sustaining any volume exceeding the ball ceiling Vmax (1) requires isoperimetric
(d)
distortion Ψ(Ω) ≥ rV /Rmax = (V /Vmax (1))1/d > 1.
(b) Worst-Case Extremality of the Ball: Among all compartments of identical volume V , the
Euclidean ball (Ψ = 1) minimizes A/V and is therefore the first geometry to collapse as V
(d)
(d)
increases. Whenever Rmax < rV ≤ Ψ(Ω)Rmax , the ball BrdV strictly collapses (Aball Jnet <
(d)

V qbulk ) while Ω remains feasible (V qbulk ≤ AJnet , strictly so for rV < Ψ(Ω)Rmax ).
5


(c) Isometric Scaling Non-Invariance: For any compartment Ω with A, V, Jnet , qbulk > 0, the
dilated copy sΩ (s > 0) has area As = sd−1 A and volume Vs = sd V , so sΩ is feasible if and
only if
AJnet
.
(6)
s ≤ s⋆ (Ω) :=
V qbulk
Every compartment collapses under isometric magnification for all s > s⋆ (Ω).
Proof. (a) Since V = ωd rVd−1 rV and A = dΨωd rVd−1 , canceling ωd rVd−1 > 0 transforms V qbulk ≤
(d)
AJnet into rV qbulk ≤ dΨJnet , i.e., rV ≤ ΨRmax . Raising both sides to the d-th power and
(d)
(d)
multiplying by ωd yields (5); dividing by Rmax > 0 gives Ψ ≥ rV /Rmax . (b) Directly combines (a)
(d)
(d)
with Theorem 2.1(c): rV > Rmax implies strict failure of BrdV , whereas rV ≤ ΨRmax guarantees
feasibility of Ω. (c) Writing Vs qbulk = sd−1 (sV qbulk ) and As Jnet = sd−1 (AJnet ) and canceling
sd−1 > 0 yields sV qbulk ≤ AJnet ⇐⇒ s ≤ s⋆ (Ω). (Lean 4: isoperimetric_volume_ceiling,
ball_worst_case_extremality, isometric_scaling_non_invariance.)
Theorem 2.3 (Hollow d-Shell Factor-d Tightening and Two-Sided Shell Identities). Consider
d \ B d (d ≥ 2) with outer radius R > 0, aspect ratio
a d-dimensional spherical shell Ωr,R = BR
r
η = r/R ∈ (0, 1), active shell thickness w = (1 − η)R, and volume Vshell = ωd Rd (1 − η d ). Let
Pd−1 k
Sd (η) := k=0
η , so 1 − η d = (1 − η)Sd (η).
(a) Outer-Surface-Only Supply (Factor-d Tightening): If flux enters solely through the outer
boundary Aout = dωd Rd−1 , then feasibility holds if and only if
(d)

w ≤ wmax (η) :=

Rmax
,
Sd (η)

(7)

(d)

(d)

net
which satisfies the sharp two-sided envelope Rmax
= qJbulk
< wmax (η) < Rmax for all η ∈ (0, 1),
d

(d)

converging to a factor-d tighter ceiling Rmax /d as η → 1− (planar slab limit).
(b) Two-Sided Supply (d = 2 Exact Equality and d = 3 Strict Excess): If both inner and outer
boundaries transport flux (Aboth = dωd Rd−1 (1 + η d−1 )), then for all η ∈ [0, 1):
Aboth
2
= ,
Vshell d=2 w

Aboth
2
(1 − η)2
2
= +
>
.
2
Vshell d=3 w w(1 + η + η )
w

(8)

Proof. (a) Factoring Vshell = ωd Rd−1 wSd (η) and canceling ωd Rd−1 > 0 yields wSd (η)qbulk ≤
(d)
dJnet ⇐⇒ w ≤ Rmax /Sd (η). Since η ∈ (0, 1) and d ≥ 2, 1 < 1 + η ≤ Sd (η) < d, so
(d)
(d)
2(1+η)
2
2
Rmax /d < wmax (η) < Rmax . (b) In d = 2, 1 − η 2 = (1 − η)(1 + η), so (1−η
2 )R = (1−η)R = w . In
d = 3, 1−η 3 = (1−η)(1+η +η 2 ), and the algebraic identity 3(1+η 2 )−2(1+η +η 2 ) = 1−2η +η 2 =
(1 − η)2 > 0 yields (8). (Lean 4: hollow_shell_sv_ratio, hollow_shell_two_sided_sv.)
Surface flux alone does not guarantee core viability: once imported across ∂Ω, a resource must
diffuse to the interior against bulk consumption [11, 17]. Coupling transmembrane permeability
Pm > 0 (Robin boundary condition) with interior Fickian diffusivity D > 0 yields an exact
series-resistance ceiling in arbitrary dimension d ≥ 2.
Theorem 2.4 (Exact Radial Fick–Robin Reaction–Diffusion Ceiling). Consider steady-state
d (d ≥ 2) with exterior concentration
radial reaction–diffusion D ∆c = qbulk > 0 on the d-ball BR
cext > cmin ≥ 0, ∆c := cext − cmin > 0,
interior diffusivity D > 0, and Robin membrane boundary

condition D ∂r c(R) = Pm cext − c(R) (Pm > 0), plus regularity ∂r c(0) = 0.
(a) Exact Closed-Form Profile: The unique regular radial solution is
c(r) = cext − qbulk

R
R2 − r 2
+
dPm
2dD
6

!

,

r ∈ [0, R].

(9)


101

Exact witness (Pm = 1, RRobin = 4)

100

(3)
Surface-flux ceiling Rmem = 3PmΔc/q
(3)

Bulk-diffusion ceiling Rdiff = √ 6DΔc/q
(3)

Coupled Robin ceiling RRobin
Feasible compartment regime

10−1
10−2

10−1

100

101

(d)

Normalized max active shell thickness wmax (η)/Rmax

Maximum feasible radius Rmax

(a) Coupled Robin–Fick Series-Resistance Ceiling

Membrane permeability Pm (dimensionless units, D = 1, q = 1, Δc = 4)

(b) Hollow d-Shell Factor-d Tightening (Outer Supply Only)
(2)

1.0

d = 2: wmax /Rmax → 1/2
(3)

d = 3: wmax /Rmax → 1/3

0.9

(4)

d = 4: wmax /Rmax → 1/4

0.8
0.7
0.6
0.5
0.4
0.3
0.2
0.0

0.2

0.4

0.6

0.8

1.0

Inner-to-outer shell aspect ratio η = r/R

(3)

Figure 1: Continuum geometric feasibility ceilings. (a) Coupled Robin–Fick ceiling RRobin
(3)
(3)
(Theorem 2.4) smoothly interpolates between membrane-limited Rmem and diffusion-limited Rdiff
(3)
(3)
regimes while staying strictly below min(Rmem , Rdiff ), verified at exact rational witness (Pm =
(d)
1, RRobin = 4). (b) Hollow d-shell thin-shell tightening wmax (η)/Rmax = 1/Sd (η) (Theorem 2.3),
illustrating the sharp factor-d tightening as η → 1− .
(b) Pure Dirichlet Diffusive Ceiling (Pm → ∞, c(R) = cb > cmin ): Core viability c(0) ≥ cmin
holds if and only if
s
2dD(cb − cmin )
(d)
R ≤ Rdiff :=
.
(10)
qbulk
(c) Exact Coupled Robin Ceiling and Strict Series-Resistance Domination: Core viability c(0) ≥
(d)
cmin under (9) holds if and only if R ≤ RRobin , where
s

(d)

RRobin =

2 ∆c
2dPm



D 
1+
− 1
Pm
Dqbulk
2

(11)
(d)

R
is the unique positive root of qbulk dPRm + 2dD
= ∆c. Moreover, RRobin is strictly dominated


(d)

by both the pure membrane-flux ceiling Rmem := dPm ∆c/qbulk and the pure diffusive ceiling
p
(d)
Rdiff := 2dD∆c/qbulk :
(d)
(d) 
(d)
RRobin < min Rmem
, Rdiff .
(12)
′
(9)
Proof. (a) In d dimensions the radial Laplacian is ∆c = c′′ (r) + d−1
r c (r). Differentiating
qbulk
qbulk
qbulk
qbulk r 
′
′
′′
gives c (r) = dD r (so c (0) = 0) and c (r) = dD , hence D∆c = D dD + d−1
=
q
bulk .
r
dD

qbulk R
′
At r = R, Dc (R) =
= Pm cext − c(R) , verifying the Robin condition. (b) Taking
d
R2
b −cmin )
≥ cmin ⇐⇒ R2 ≤ 2dD(c
Pm → ∞ (c(R) = cb ), c(0) = cb − qbulk
. (c) At r = 0,
2dD
qbulk
qbulk 2
qbulk
c(0) ≥ cmin is the quadratic inequality 2dD R + dPm R ≤ ∆c. Completing the square in R gives

R + PDm

2

2

2

R
R
≤ PD2 + 2dD∆c
qbulk , whose positive root is (11). Because both terms dPm > 0 and 2dD > 0
m

(d)

are strictly positive at R = RRobin , each term is strictly less than their sum ∆c/qbulk , immediately
(d)
(d)
(d)
(d)
proving RRobin < Rmem and (RRobin )2 < (Rdiff )2 . (Lean 4: fick_radial_diffusion_ceiling,
robin_coupled_series_resistance; exact rational witness at d = 3, D = Pm = qbulk = 1, ∆c = 4:
√
(3)
(3)
(3)
RRobin = 4 < 24 = Rdiff < 12 = Rmem .)

7


3

Membrane Insulation–Transport Duality and Chemical Dissipation Floors

We now repair v1’s central physical gap: treating membrane thickness δ as a one-way isolation
dial. In any physical membrane separating an interior compartment from an exterior bath,
increasing thickness δ suppresses passive leakage across the interface, but simultaneously imposes
thickness-proportional membrane upkeep, translocation work, or transport resistance.
Theorem 3.1 (Diffusive-Barrier Membrane Duality, Viable Window, and Floor Horizon). Consider a membrane of thickness δ > 0 with gross supply flux J0 , irreducible leakage floor κ0 ≥ 0, Fickian passive back-leak L0 /δ (L0 = ℓ2 > 0), and thickness-proportional maintenance/translocation
cost cm δ (cm = γ 2 > 0), giving net flux density
Jnet (δ) = J0 − κ0 −

L0
− cm δ.
δ

(13)

Then:
(a) Exact Completion-of-the-Square Identity and Global Optimum: For every δ > 0,
√ 2
√
p

cm δ − L0
Jnet (δ) = J0 − κ0 − 2 L0 cm −
.
(14)
δ
√
⋆
Hence Jnetp(δ) ≤ Jnet
:= J0 − κ0 − 2 L0 cm for all δ > 0, with equality if and only if
δ = δ ⋆ := L0 /cm .
√
(b) Unconditional Resource Horizon: Whenever κ0 ≥ J0 − 2 L0 cm , Jnet (δ) ≤ 0 for all δ > 0;
neither thinning nor thickening the membrane can produce a viable compartment of any
radius.
√
(c) Bounded
Two-Sided
Viable
Thickness
Window:
Whenever
M
:=
J
−
κ
>
2
L0 cm , let
0
0
√
2
∆ := M − 4L0 cm > 0 and δ± := (M ± ∆)/(2cm ). Then Jnet (δ) > 0 if and only if
√
(d)
δ ∈ (δ− , δ+ ), and the optimal d-ball radius ceiling is Rmax (δ ⋆ ) = d(J0 − κ0 − 2 L0 cm )/qbulk .
2
Proof. (a) Expanding (γδ − ℓ)2 /δ = γ 2 δ − 2ℓγ + ℓ2 /δ yields (14) identically. Since (γδ − ℓ)
p /δ ≥ 0
⋆
with equality iff γδ = ℓ, the global maximum is uniquely attained at δ = ℓ/γ = L0 /cm .
⋆
(b) Directly from (a): if M ≤ 2ℓγ, then Jnet (δ) ≤ Jnet
= M − 2ℓγ ≤ 0 for all δ > 0. (c)
Multiplying (13) by δ > 0 gives the quadratic identity δJnet (δ) = cm (δ − δ− )(δ+ − δ), since
δ− + δ+ = M/cm and δ− δ+ = (M 2 − ∆2 )/(4c2m ) = L0 /cm . Because cm > 0, δ > 0, and
δ− < δ+ , the product (δ − δ− )(δ+ − δ) is strictly positive if and only if δ− < δ < δ+ . (Lean 4:
diffusive_membrane_completion_identity, diffusive_membrane_global_optimum, diffusive_me
mbrane_resource_horizon, diffusive_membrane_viable_window.)

To bridge directly to v1’s massive-screening envelope Leak(δ) ∼ L0 e−mδ , we also establish
exact global optimality for an exponential-screening collar and for a crowded transporter/lipid
mosaic membrane.
Theorem 3.2 (Exponential-Screening Collar Optimum and Crowded Pore-Fraction Duality).
(a) Exponential Collar Bridge: Suppose passive leakage decays exponentially with collar thickness
exp
δ ≥ 0 at mass scale m > 0 above a floor κ0 ≥ 0, so Jnet
(δ) = J0 − κ0 − L0 e−mδ − cm δ
(L0 , cm , m > 0). Then for every δ ≥ 0,
exp
Jnet
(δ)

cm
mL0
≤ J0 − κ0 −
1 + ln
.
m
cm


(15)

1
⋆
0
When mL0 ≥ cm , equality in (15) is attained uniquely on [0, ∞) at δexp
= m
ln mL
≥ 0,
cm

cm
with strictly positive irreducible finite-resource overhead m 1 + ln(mL0 /cm ) ≥ cm /m > 0.


8


d exp
When 0 < mL0 < cm , dδ
Jnet (δ) = mL0 e−mδ − cm < 0 for all δ ≥ 0, so the constrained
exp
maximum over δ ≥ 0 is uniquely attained at δ = 0 with exact value Jnet
(0) = J0 − κ0 − L0
(strictly below the unconstrained R-bound (15)).

(b) Crowded Pore-Fraction Membrane: Suppose area fraction ϕ ∈ [0, 1] of the membrane is
occupied by active/facilitated transporters and 1 − ϕ by insulating lipid bilayer, with crowding/integrity interference −γϕ2 (γ > 0), so Jnet (ϕ) = a0 + a1 ϕ − γϕ2 . Then
Jnet (ϕ) = a0 +

a1
a21
−γ ϕ−
4γ
2γ


2

≤ a0 +

a21
.
4γ

(16)

Whenever a0 ≤ 0, a0 + a1 − γ ≤ 0, 0 < a1 < 2γ, and a0 + a21 /(4γ) > 0 (e.g., exact
rational witness a0 = −1, a1 = 4, γ = 3), both a 100% insulating membrane (ϕ = 0,
Jnet (0) = −1 < 0) and a 100% pore-covered membrane (ϕ = 1, Jnet (1) = 0) are infeasible,
while the interior optimum ϕ⋆ = a1 /(2γ) ∈ (0, 1) (ϕ⋆ = 2/3 in the witness) achieves
Jnet (ϕ⋆ ) > 0 (Jnet (2/3) = 1/3).
0
0 −mδ
Proof. (a) Define u := mL
> 0, so ln u = ln mL
− mδ. By the elementary tangent bound
cm e
cm
ln u ≤ u − 1, multiplying u − 1 − ln u ≥ 0 by cm /m > 0 gives


L0 e−mδ −

cm cm mL0
+ cm δ ≥ 0,
−
ln
m
m
cm

1
which rearranges identically to (15), with equality iff u = 1, i.e., δ = m
ln(mL0 /cm ). (b)
2
2
2
Expanding γ(ϕ − a1 /(2γ)) = γϕ − a1 ϕ + a1 /(4γ) yields the completion-of-the-square identity
directly; substituting a0 = −1, a1 = 4, γ = 3 certifies the dual-impossibility witness. (Lean 4:
exponential_collar_optimum_bound, pore_fraction_quadratic_optimum.)

3.1

Thermodynamic Chemical-Compartment Dissipation Floor and Contrast
Horizon

To eliminate v1’s unproved Assumption 4.3 on the classical nonequilibrium transport track, we
connect membrane permeability directly to microscopic entropy production [10, 15, 16]. Consider
a compartment maintaining steady internal solute concentration cin > 0 against an external
bath cout > 0 across a membrane of passive permeability Pm > 0. Passive Fickian back-flux
Jpass = Pm (cin − cout ) down the chemical potential gradient ∆µ = kB T ln(cin /cout ) dissipates free
energy at the areal power rate
cin
pmem (cin , cout ) = Jpass ∆µ = kB T Pm (cin − cout ) ln
.
(17)
cout
Lemma 3.3 (Sharp Logarithmic-Mean Hellinger and Harmonic Floors). For all x, y > 0,
(x − y) ln

√
x
2(x − y)2
√ 2
≥ 4 x− y ≥
,
y
x+y

(18)

with equality in either bound if and only if x = y.
Proof. By symmetry in (x, y), assume x ≥ y > 0 and set u := (x/y)1/2 ≥ 1 (so x/y = u2 ,
ln(x/y) = 2 ln u, and x − y = y(u2 − 1)). Since t 7→ 1/t is strictly convex on (0, ∞), the
Hermite–Hadamard midpoint inequality gives
ln u =

Z u
1

u−1
2(u − 1)
dt
≥
=
.
t
(1 + u)/2
u+1

Multiplying by 2y(u2 − 1) = 2y(u + 1)(u − 1) ≥ 0 yields y(u2 − 1)(2 ln u) ≥ 4y(u − 1)2 , which
is identically (x − y) ln(x/y) ≥ 4(x1/2 − y 1/2 )2 . For the second inequality, writing x − y =
(x1/2 + y 1/2 )(x1/2 − y 1/2 ) and noting (x1/2 + y 1/2 )2 = x + y + 2(xy)1/2 ≤ 2(x + y) by AM–GM
gives 2(x − y)2 ≤ 4(x + y)(x1/2 − y 1/2 )2 ; dividing by x + y > 0 completes (18). (Lean 4: fick_l
og_mean_hellinger_floor, fick_log_mean_rational_floor, hellinger_am_gm_domination.)
9


(a) Diffusive-Barrier Duality & Floor Horizon
⋆
Optimum δ ⋆ = 2, Jnet
=6

6

4

2

0

−2

−4

κ0 = 0 (viable window (δ − , δ + ))
κ0 = 3 (narrowed window)

CE2: δ = 10, Jnet = − 2/5 < 0

κ0 = 6 = J0 − 2√ L0cm (horizon)

−6
2

4

6

8

10

Normalized passive leakage power pmem/(kBTPmcout)

Net boundary flux density Jnet(δ)

8

(b) Chemical Dissipation Floors & Contrast Horizon
Exact (r − 1)ln r
Hellinger floor 4(√ r − 1)2

25

Harmonic floor 2(r − 1)2/(r + 1)
Hellinger ceiling r
<9
Pump budget Jpump/(kBTPmcout) = 16 max

20

15

10

5

0
2

Membrane thickness δ

4

6

8

10

12

Chemical concentration contrast r = cin/cout

Figure 2: Membrane insulation–transport duality and chemical dissipation floors.
(a) Diffusive-barrier net flux Jnet (δ) (Theorem 3.1) at J0 = 10, L0 = 4, cm = 1, displaying unique
optimum δ ⋆ = 2, Counterexample 2 collapse at δ = 10 (Jnet = −2/5 < 0), and the floor horizon
κ0 = 6. (b) Exact Fickian chemical dissipation (r − 1) ln r compared against the Hellinger floor
√
4( r − 1)2 and harmonic floor 2(r − 1)2 /(r + 1) (Lemma 3.3, Theorem 3.4), certifying the algebraic
contrast ceiling rmax < 9 at normalized pump budget 16.
Theorem 3.4 (Chemical-Compartment Power Floor, Contrast Horizon, and Radius Shrinkage).
Let cin , cout , Pm , kB T, Jpump , qbulk > 0 for a conserved solute (no interior chemical sources or
sinks) maintained at steady state across a membrane of passive permeability Pm .
(a) Unconditional Hellinger Power Floor: Sustaining steady-state concentration contrast cin ̸= cout
against passive Fickian leakage requires active transmembrane pump power per unit membrane
area obeying
pmem
maint ≥ pmem (cin , cout ) ≥ 4kB T Pm

√

cin −

√

cout

2

> 0.

(19)

(b) Algebraic Concentration-Ratio Horizon: Given finite areal pump budget Jpump > 0, no
compartment of any size can sustain a concentration contrast r = cin /cout > 1 satisfying
√
4( r − 1)2 ≥ Jpump /(kB T Pm cout ). Every feasible steady contrast therefore obeys the explicit
algebraic ceiling
s
√
Jpump
1
r < 1+
.
(20)
2 kB T Pm cout
(c) Strict Radius Shrinkage with Organization Contrast: With thermodynamically net flux
thermo (c ) := J
thermo
Jnet
in
pump − pmem (cin , cout ), the maximum feasible d-ball radius Rmax (cin ) =
thermo
d Jnet (cin )/qbulk is strictly decreasing in cin on (cout , ∞): holding sharper internal chemical
organization strictly shrinks the maximum sustainable compartment size.
Proof. (a) Immediate from (17) and Lemma 3.3. (b) Setting x = rcout , y = cout , Lemma 3.3
√
√
gives kB T Pm cout (r − 1) ln r ≥ 4kB T Pm cout ( r − 1)2 . Thus if 4( r − 1)2 ≥ Jpump /(kB T Pm cout ),
then Jpump − pmem ≤ 0, triggering the zero-horizon gate of Theorem 2.1(a). Taking square roots
of the strict negation gives (20). (c) For cout < c1 < c2 , both (c2 − cout ) > (c1 − cout ) > 0 and
thermo (c ) <
ln(c2 /cout ) − ln(c1 /cout ) = ln(c2 /c1 ) > 0, so pmem (c2 , cout ) > pmem (c1 , cout ), whence Jnet
2
thermo
thermo
thermo
Jnet (c1 ) and Rmax (c2 ) < Rmax (c1 ). (Lean 4: chemical_compartment_power_floor,
chemical_concentration_ratio_horizon, thermo_ball_radius_monotonicity.)

10


4

Discrete Graph/Lattice Isoperimetry vs. Hyperbolic Tree Escape

Real compartments and synthetic lattice models are often discrete rather than smooth continuum
domains. Let G = (VG , EG ) be a locally finite graph, and let a compartment be a finite nonempty
vertex subset S ⊂ VG with discrete volume |S| and edge boundary ∂E S := {{u, v} ∈ EG : u ∈
S, v ∈
/ S}. Sustaining per-vertex dissipative demand q > 0 via per-boundary-edge net flux Jnet > 0
requires |∂E S| Jnet ≥ |S| q, i.e., edge-expansion ratio h(S) := |∂E S|/|S| ≥ q/Jnet .
Theorem 4.1 (Discrete Lattice Box Ratios, Cube Ceiling, and Loomis–Whitney Isoperimetry).
(a) Exact Box Surface-to-Volume Ratios: For a 2D rectangular box S = {1, . . . , L1 } ×
Q
{1, . . . , L2 } ⊂ Z2 and a 3D box S ′ = 3i=1 {1, . . . , Li } ⊂ Z3 ,
2
|∂E S|
2
+
,
=
|S|
L1 L2

|∂E S ′ |
2
2
2
+
+
.
=
|S ′ |
L1 L2 L3

(21)

For any d-dimensional cube QdL = {1, . . . , L}d ⊂ Zd , feasibility holds if and only if L ≤
⌊2dJnet /q⌋.
(b) Exact Loomis–Whitney Edge-Isoperimetric Floors (d = 2, 3): For every finite nonempty
subset S ⊂ Z2 (convex or non-convex),
|∂E S|2 ≥ 16 |S|

⇐⇒

|∂E S| ≥ 4 |S|1/2 ,

(22)

|∂E S| ≥ 6 |S|2/3 .

(23)

and for every finite nonempty subset S ⊂ Z3 ,
|∂E S|3 ≥ 216 |S|2

⇐⇒

Equality holds on squares Q2L and cubes Q3L , proving that squares/cubes are the minimumboundary (worst-case for resource balance) discrete configurations of their volume, whereas
any finite Euclidean lattice compartment of volume n with near-cubic aspect collapses as
|∂E S|/|S| = Θ(n−1/d ) → 0.
Proof. (a) Counting boundary faces perpendicular to each coordinate axis gives |∂E S| = 2(L1 +L2 )
in d = 2 and |∂E S ′ | = 2(L1 L2 + L2 L3 + L3 L1 ) in d = 3; dividing by |S| = L1 L2 and |S ′ | = L1 L2 L3
gives the stated sums. For QdL , |∂E QdL |/|QdL | = 2d/L ≥ q/Jnet ⇐⇒ L ≤ 2dJnet /q. (b)
Let px = |πx (S)| and py = |πy (S)| be the 1D coordinate projections of S ⊂ Z2 . Every fiber
parallel to an axis with at least one point in S enters and exits S at least once, contributing
at least 2 boundary edges, so |∂E S| ≥ 2(px + py ). Since S ⊆ πx (S) × πy (S), |S| ≤ px py .
By AM–GM, (px + py )2 ≥ 4px py ≥ 4|S|, so |∂E S|2 ≥ 4(px + py )2 ≥ 16|S|. In d = 3, let
pxy , pyz , pzx be the three 2D coordinate-plane projections of S ⊂ Z3 . By the Loomis–Whitney
projection inequality [12, 1], |S|2 ≤ pxy pyz pzx , and the two-endpoint fiber count yields |∂E S| ≥
2(pxy + pyz + pzx ). Combining the three-term AM–HM inequality 9/(a + b + c) ≤ a−1 + b−1 + c−1
(which gives 9abc ≤ (a + b + c)(ab + bc + ca)) with 3(ab + bc + ca) ≤ (a + b + c)2 yields
27abc ≤ (a + b + c)3 for all a, b, c > 0. Setting (a, b, c) = (pxy , pyz , pzx ) and multiplying by
8 = 23 gives |∂E S|3 ≥ 8(pxy + pyz + pzx )3 ≥ 216pxy pyz pzx ≥ 216|S|2 . (Lean 4: am_hm_three_term,
lattice_box_2d_edge_sv, lattice_box_3d_edge_sv, lattice_cube_side_ceiling, loomis_whitney
_2d_discrete_isoperimetry, loomis_whitney_3d_discrete_isoperimetry.)
In striking contrast to the inescapable O(n−1/d ) → 0 Euclidean collapse of Theorem 4.1,
branching/hyperbolic graphs escape the size ceiling completely:
Theorem 4.2 (Hyperbolic / Cayley-Tree Unbounded-Scale Feasibility Separation). Let Tk be an
infinite k-regular tree with k ≥ 3. For every finite connected subtree S ⊂ Tk of size n = |S| ≥ 1:
|∂E S| = (k − 2) n + 2

|∂E S|
2
= (k − 2) +
> k − 2.
|S|
n

=⇒
11

(24)


(b) Equal-Volume (|S| = 1000) Box Landscape

(a) Euclidean Collapse vs. Hyperbolic Tree Escape
Edge surface-to-volume ratio |∂ES|/|S|

Edge surface-to-volume ratio |∂ES|/|S|

101

100

4-regular Cayley tree: 2 + 2/n → 2

ℤ 3 ceiling nmax = 216

3-regular Cayley tree: 1 + 2/n → 1

10−1

ℤ 3 cube (Loomis–Whitney): 6n −1/3 → 0
ℤ 2 square: 4n −1/2 → 0
Critical threshold Λcrit = q/Jnet = 1

100

101

102

Feasibility floor Λcrit = 1

4.0

Loomis–Whitney cube floor 6/10001/3 = 3/5

3.5
3.0
2.5
2.0
Slab 2×20×25
(59/50 > 1, feasible)

1.5
1.0
Cube 10×10×10
(3/5 < 1, collapses)

0.5
103

104

100

Compartment discrete volume |S| = n

101

102

103

Maximum aspect ratio L3/L1 (all boxes have |S| = 1000)

Figure 3: Discrete lattice collapse vs. hyperbolic branching escape. (a) Edge surfaceto-volume ratio |∂E S|/|S| versus discrete volume |S| = n: Euclidean lattices Z2 and Z3 decay
as 4n−1/2 and 6n−1/3 (crossing Λcrit = 1 at nmax = 16 and nmax = 216), whereas k-regular
Cayley trees remain strictly above k − 2 for all n ≥ 1 (Theorem 4.2). (b) All integer-factorization
3D boxes of volume |S| = 1000: the 10 × 10 × 10 cube sits at the Loomis–Whitney minimum
3/5 < 1 (collapses), while elongated slabs such as 2 × 20 × 25 (59/50 > 1) remain strictly feasible
(Counterexample 3).
Consequently, whenever (k − 2) Jnet ≥ q, every connected subtree S ⊂ Tk is strictly feasible for all
n ≥ 1 (|∂E S| Jnet > |S| q): branching hyperbolic geometry admits no finite-size collapse ceiling.
Proof. Any connected n-vertex subtree S contains exactly n − 1 internal edges, each contributing
2 to the sum of internal degrees. Since every vertex in Tk has degree k, the number of edges
leaving S is |∂E S| = kn − 2(n − 1) = (k − 2)n + 2 > (k − 2)n. If (k − 2)Jnet ≥ q, then |∂E S|Jnet =
(k − 2)nJnet + 2Jnet ≥ nq + 2Jnet > nq for all n ≥ 1. (Lean 4: cayley_tree_edge_boundary_exact,
cayley_tree_unbounded_feasibility.)

5

Multi-Compartment Division, Membrane Folding, and Vascularization
(d)

When a single solid compartment approaches its geometric feasibility ceiling Vmax (1), four distinct
architectural strategies arise: (1) dispersed mitotic division, (2) packed multicellular aggregation,
(3) internal membrane folding (invaginations/cristae), and (4) internal vascularization. We prove
exact sharp laws separating all four.
Theorem 5.1 (Mitotic Division Gain vs. Packed Multicellular Suffocation).
(a) Dispersed Mitotic Division (N 1/d Area Amplification): Partitioning a d-ball of radius R and
area A1 = dωd Rd−1 into N ≥ 1 congruent disjoint d-balls of radius r conserving total volume
(N rd = Rd ) amplifies total boundary area Atot = N dωd rd−1 by the exact factor N 1/d :


Atot
A1

d

= N.

(25)

When all N daughter compartments retain independent bath access, total sustainable volume
(d)
scales linearly as N Vmax (1).

12


(b) Packed Cluster Suffocation Obstruction: If identical metabolically active compartments are
instead packed at solid volume fraction ηpack ∈ (0, 1] inside a macroscopic d-ball envelope
d−1
d ) supplied solely across its outer envelope A
of radius Rcl (Vmet = ηpack ωd Rcl
out = dωd Rcl ,
then feasibility holds if and only if
(d)

Rcl ≤ Rcl,max :=

d Jnet
.
ηpack qbulk

(26)

Naive aggregation of individually feasible compartments therefore inevitably suffocates beyond
(d)
macroscopic cluster radius Rcl,max unless an internal transport architecture is introduced.
Proof. (a) Canceling dωd gives Atot /A1 = N rd−1 /Rd−1 . Since N rd = Rd , multiplying by r/R
yields (N rd−1 /Rd−1 ) = R/r, so (Atot /A1 )d = Rd /rd = N . (b) Identical to Theorem 2.1(c) with
effective bulk demand ηpack qbulk > 0. (Lean 4: mitotic_division_area_gain, packed_cluster_s
uffocation_ceiling.)
Theorem 5.2 (Excluded-Volume Optimal Membrane Folding and Membrane Choking). Consider
a compartment of fixed outer volume V > 0 and base boundary area A0 > 0 whose active transport
membrane is folded internally to area A = λA0 (λ ≥ 1). Because physical membranes have nonzero
thickness δ > 0, folding excludes volume αδA = αδλA0 (α > 0, e.g., α = 1 for a double-sheet
fold with clearance), leaving active metabolic volume Vact (λ) := V − αδλA0 . Let Jnet > 0 and
qbulk > 0. Then:
(a) Sustainability Threshold: Boundary supply λA0 Jnet sustains active demand qbulk Vact (λ) for
λ ≥ 1 if and only if
λ ≥ max(1, λ⋆ ),

λ⋆ :=

qbulk V
.
A0 Jnet + αδ qbulk

(27)

(b) Unique Peak Sustainable Active Volume: For every folding factor λ ≥ λ⋆ , the usable active
metabolic volume satisfies
⋆
Vact (λ) ≤ Vact
:=

Jnet V
< V,
Jnet + αδ qbulk

(28)

with equality at λ = λ⋆ . In the flux-limited regime λ⋆ ≥ 1 (equivalently qbulk V ≥ A0 (Jnet +
αδqbulk )), Vact (λ) is uniquely maximized over sustainable foldings λ ≥ 1 at λ = λ⋆ (folding
below λ⋆ causes flux starvation; folding above λ⋆ wastes active interior volume). If λ⋆ < 1, the
⋆
unfolded compartment (λ = 1) already satisfies flux balance with active volume V −αδA0 < Vact
(positive iff V > αδA0 ).
(c) Membrane Choking Ceiling: For every λ ≥ λchoke := V /(αδA0 ), Vact (λ) ≤ 0: over-folding
completely extinguishes usable metabolic volume.
Proof. (a) Expanding qbulk (V − αδλA0 ) ≤ λA0 Jnet and adding αδλA0 qbulk to both sides yields
qbulk V ≤ λA0 (Jnet + αδqbulk ), equivalent to (27). (b) Because Vact (λ) = V − αδA0 λ is strictly
αδqbulk V
Jnet V
decreasing in λ, λ ≥ λ⋆ implies Vact (λ) ≤ Vact (λ⋆ ) = V − Jnet
+αδqbulk = Jnet +αδqbulk . (c)
λ ≥ V /(αδA0 ) holds iff αδλA0 ≥ V , i.e., Vact (λ) ≤ 0. (Lean 4: folded_membrane_optimal_active
_volume.)
Theorem 5.3 (Vascularized Volume-Independent Active-Fraction Law). Suppose a macroscopic
composite body of arbitrary volume V > 0 dedicates volume fraction ϕv ∈ (0, 1) to an internal
transport/vascular network delivering free-energy flux at volumetric transfer capacity Kv > 0 per
unit vascular volume (analogous to Murray-type space-filling vascularization [13, 18]), while the
remaining fraction (1 − ϕv )V sustains bulk demand qbulk > 0. Then steady-state resource balance
Kv ϕv V ≥ qbulk (1 − ϕv )V holds independently of total volume V if and only if
ϕv ≥ ϕ⋆v :=

qbulk
,
Kv + qbulk

1 − ϕv ≤ 1 − ϕ⋆v =
13

Kv
.
Kv + qbulk

(29)


(b) Macroscopic Scale-Up Architecture Separation

Volume / supply-equivalent volume

100
Optimum (λ

⋆

⋆
= 10/7, Vact
= 600/7)

80

Active metabolic volume Vact(λ) = V − αδλA0

60

Supply-sustainable ceiling λA0Jnet/qbulk
Flux-starved zone (λ < λ ⋆ )
Choked (λ ≥ λchoke)

40

20

Choking λchoke = 10

0
2

4

6

8

Max sustainable active metabolic fraction

(a) Folded-Membrane Excluded-Volume Optimum
1.0

0.8

Vascularized bulk (1 − ϕv⋆ = Kv/(Kv + q) = 4/5)
Single 3D Euclidean ball ( ∝ V −1/3 → 0)
Unvascularized packed cluster (ηpack = 1/2)

0.4

0.2

0.0
100

10

Dispersed mitotic cells (open bath, 1.0)

0.6

Membrane folding factor λ = A/A0

101

102

103

104

(3)

Total compartment volume V/Vmax (1)

Figure 4: Membrane folding optimality and macroscopic scale-up architectures.
(a) Folded-membrane active volume Vact (λ) vs. folding factor λ for Witness CE5 (V = 100, A0 =
20, Jnet = 3, qbulk = 1, αδ = 1/2), showing the flux-starved zone (λ < 10/7), unique opti⋆ = 600/7), over-folded waste zone, and complete membrane choking at
mum (λ⋆ = 10/7, Vact
λchoke = 10 (Theorem 5.2). (b) Maximum sustainable active metabolic fraction vs. normalized
(3)
volume V /Vmax (1), separating V −1/3 decay of solid balls and unvascularized packed clusters from
volume-independent scaling of dispersed mitotic cells and vascularized bodies (1 − ϕ⋆v = 4/5,
Theorem 5.3).
Proof. Canceling V > 0 transforms qbulk (1 − ϕv )V ≤ Kv ϕv V into qbulk ≤ (Kv + qbulk )ϕv ⇐⇒
ϕv ≥ qbulk /(Kv + qbulk ) = ϕ⋆v . Then 1 − ϕ⋆v = Kv /(Kv + qbulk ), and ϕv ≥ ϕ⋆v =⇒ 1 − ϕv ≤ 1 − ϕ⋆v .
(Lean 4: hierarchical_vascular_budget_bound.)
Table 2 collects all exact continuum, diffusive, discrete, and multi-compartment feasibility
ceilings proved in Sections 2–5.

6

Quantifier-Clean Ceiling/Floor Pipeline, Classical CMI Bridge,
and Five Sharp Counterexamples

We now integrate v1’s quantifier-clean ceiling/floor architecture (κ↑ vs. κ↓ ) and tripartite
conditional-mutual-information (CMI) recoverability layer into the geometric membrane framework
completely self-containedly.
Theorem 6.1 (Classical Tripartite CMI Recoverability and Quantifier-Clean Pipeline).
(a) Exact Classical Tripartite Markov Recovery and CMI Chain: For a finite probability distribution pABC over interior A, membrane collar B, and exterior C with pB (b) > 0, define
the conditional-reattachment kernel RB→BC (pAB )(a, b, c) := pAB (a, b) pBC (b, c)/pB (b) (the
commuting-algebra Petz recovery map [2, 8]). Then:
(i) pABC is a Markov chain (pABC pB = pAB pBC ) if and only if RB→BC (pAB ) = pABC
identically.
(ii) In general, DKL pABC ∥ RB→BC (pAB ) = I(A : C | B). Defining the root Bhattacharyya


1/2

fidelity F (p, q) := a,b,c p(a, b, c) q(a, b, c)
∈ [0, 1], the Hellinger–KL bound − ln F ≤
1
2 DKL together with 1 − F ≤ − ln F for F ∈ (0, 1] yields, for any static leakage envelope
I(A : C | B) ≤ Leak(δ),
P

1 − F pABC , RB→BC (pAB ) ≤ − ln F ≤


14

1
1
I(A : C | B) ≤ Leak(δ).
2
2

(30)


Table 2: Exact feasibility ceilings across continuum, diffusive, discrete, and multi-compartment
geometries.
Geometry /
Architecture

Exact Feasibility
Criterion

d
Euclidean d-ball BR
Body with shape factor
Ψ≥1
Hollow d-shell (outer
supply)

R ≤ Rmax = dJnet /qbulk
(d)
rV ≤ Ψ Rmax

Dirichlet Fick d-ball

R ≤ Rdiffq
=

Coupled Robin–Fick
d-ball
Zd lattice cube QdL
Arbitrary S ⊂ Z2 , Z3
k-regular Cayley tree
(k ≥ 3)
Folded membrane
(thickness δ)
Vascularized composite
(ϕv )

Large-Scale Asymptotic Behavior

(d)

(d)

Pd−1

(d)

p
2dD∆c/qbulk

2dP 2 ∆c
−1
1 + Dqm
bulk

w ≤ Rmax /

R ≤ PDm

k=0 η

k

(d)

(d)

Collapses at R > Rmax ; tcol ∝ (R − Rmax )−1
Escapes iff distortion Ψ ≥ (V /Vmax (1))1/d
Arbitrary R, but active thickness
(d)
w ≤ Rmax /d
Bulk diffusion bottleneck (∝ ∆c1/2 )
(d)

(d)

Strictly < min(Rmem , Rdiff )

L ≤ ⌊2dJnet /q⌋
|∂E S| ≥ 4|S|1/2 , 6|S|2/3
(k − 2)Jnet ≥ q

Finite collapse ceiling (|∂E |/|S| = 2d/L → 0)
Loomis–Whitney worst-case cubes collapse
Unbounded scale: |∂E S|/|S| = k − 2 + 2/n

⋆
net V
λ ≥ λ⋆ , Vact
= JnetJ+αδq
bulk

Over-folding chokes active volume at λchoke

bulk
ϕv ≥ Kvq+q
,
bulk
Kv
⋆
1 − ϕv = Kv +qbulk

Volume-independent active fraction for all
V

(b) Floor Resource-Horizon Impossibility (Upgrading v1 Theorem 9.1): On a state family Fδ
shielded by a membrane of thickness δ, suppose every ρ ∈ Fδ satisfies the thermodynamic
dissipation floor Pmaint (ρ) ≥ kB T Ċloss (ρ), rate floor Ċloss (ρ) ≥ κ↓ (δ) C(ρ), persistent floor
κ↓ (δ) ≥ κ0 > 0, and organization target C(ρ) ≥ C0 > 0. Then Pmaint (ρ) ≥ kB T κ0 C0
⋆ < k T κ C , no membrane
uniformly in δ. Whenever geometric peak supply obeys AJnet
0 0
B
thickness δ > 0 and no control protocol can sustain Fδ .
(c) Ceiling Cheap-Isolation Achievability: Conversely, if an achievable control protocol obeys
Pctrl (δ) ≤ kB T κ↑ (δ) C0 with upper rate envelope κ↑ (δ) ≤ Env(δ) and δ lies in the viable
membrane window (δ− , δ+ ) satisfying kB T Env(δ) C0 ≤ AJnet (δ), then Pctrl (δ) ≤ AJnet (δ)
and sustained isolation is achievable.
Proof. (a) Dividing pABC pB = pAB pBC by pB > 0 gives RB→BC (pAB ) = pABC . The KL
P
pB
identity a,b,c pABC ln ppABC
= I(A : C | B) is algebraic; by Jensen’s inequality on − ln,
pAB pBC
P
P
− ln F = − ln pABC qABC /pABC ≤ − 12 pABC ln(qABC /pABC ) = 12 DKL (pABC ∥qABC ), and
1 − F ≤ − ln F follows from ln F ≤ F − 1. (b)–(c) Immediate by order monotonicity of positive
multiplication in any ordered field. (Lean 4: fidelity_neg_log_bound, cmi_fidelity_recoverab
ility_chain, classical_markov_cmi_zero_exact_recovery, pipeline_floor_resource_horizon,
pipeline_ceiling_cheap_isolation.)

6.1

Five Exact Counterexamples Refuting Scale-Invariant and MonotonicMembrane Claims

Each of the following five exact rational witnesses is formally verified in Lean 4.36.0 and exact
Fraction/SymPy arithmetic (summarized in Table 3):
Example 6.2 (CE1: Refutation of Isometric Scale Invariance). Take d = 3, Jnet = 2, qbulk = 1,
(3)
so Rmax = 6. At R = 3, volumetric surplus dJnet /R − qbulk = +1 > 0 (strictly feasible). Doubling
scale (s = 2) to R = 6 hits exact criticality (0). Magnifying to R = 9 creates volumetric deficit
−1/3 < 0, forcing finite-time collapse tcol (9) = 3e0 . Thus bounded resource maintenance in Rd is
never scale-invariant. (Lean 4: counterexample_isometric_scale_collapse.)
15


Table 3: Exact rational counterexamples refuting naive scale-invariant living-system and
monotonic-membrane claims.
ID

Refuted Claim

Exact Witness
Parameters

Certified Exact Separation

CE1

Isometric scale
invariance
Thicker membrane
always better
Sphere/cube optimal
for life
κ↑ ⇒ κ↓ / single-mode
decay
Unbounded folding /
packing

d = 3, Jnet = 2, qbulk = 1
(Rmax = 6)
J0 = 10, L0 = 4, cm =
1, κ0 = 0
Z3 , |S| = 1000, Λcrit = 1
1
, γ2 ∈ { 14 , 1}
γ1 (δ) = 1+δ

R = 3: +1 > 0; R = 6: 0; R = 9:
−1/3 < 0
Jnet (2) = 6 > 0 vs.
Jnet (10) = −2/5 < 0
Cube 103 : 3/5 < 1 vs. slab
2×20×25: 59/50 > 1
∀δ > 3, γ1 (δ) < 1/4 < 1

V = 100, A0 = 20, Jnet =
3, αδ = 21

Vact (10/7) = 600/7 vs. Vact (10) = 0;
6 → 3/5

CE2
CE3
CE4
CE5

Example 6.3 (CE2: Refutation of v1’s “Thicker Membrane Is Always Better”). Take a diffusivebarrier membrane with J0 = 10, L0 = 4, cm = 1,√
κ0 = 0. √
By Theorem 3.1, δ ⋆ = 2 achieves
Jnet (2) = 10 − 2 − 2 = 6 > 0 (viable window (5 − 21, 5 + 21) ≈ (0.417, 9.583)). Thickening
to δ = 10 drives Jnet (10) = 10 − 2/5 − 10 = −2/5 < 0, causing unconditional collapse at every
radius R > 0. (Lean 4: counterexample_thicker_membrane_collapse.)
Example 6.4 (CE3: Refutation of Spherical/Cubic Optimality for Resource-Bounded Compartments). At fixed discrete volume |S| = 1000 in Z3 and critical ratio Λcrit = 1, the 10 × 10 × 10
cube achieves the Loomis–Whitney minimum |∂E S|/|S| = 600/1000 = 3/5 < 1 and collapses,
whereas the equal-volume 2 × 20 × 25 slab has |∂E S ′ |/|S ′ | = 1180/1000 = 59/50 > 1 and is strictly
feasible. (Lean 4: counterexample_cube_vs_slab_feasibility.)
Example 6.5 (CE4: Refutation of Ceiling-to-Floor Conflation (κ↑ ̸⇒ κ↓ )). Consider two modes
with rates γ1 (δ) = 1/(1 + δ) and γ2 (δ) = 1/4 (or γ2 = 1). On {1, 1/(1 + δ)}, the ceiling
κ↑ (δ) = 1 stays constant forever yet the floor κ↓ (δ) = 1/(1 + δ) → 0 (refuting inferring a resource
horizon from κ↑ ). Conversely, on {1/(1 + δ), 1/4}, for every δ > 3 we have γ1 (δ) < 1/4 while
max(γ1 , γ2 ) = 1/4 never decays (refuting inferring cheap isolation of all modes from one decaying
mode). (Lean 4: counterexample_ceiling_floor_non_implication.)
Example 6.6 (CE5: Refutation of Unbounded Membrane Folding and Unvascularized Packing).
(a) For a folded compartment with V = 100, A0 = 20, Jnet = 3, qbulk = 1, αδ = 1/2, optimal
⋆ = 600/7, whereas over-folding to λ = 10
folding is λ⋆ = 10/7 with peak active volume Vact
chokes Vact (10) = 0. (b) Packing 1000 individually feasible unit cubes (|∂E |/|S| = 6 ≥ 1)
into a solid 10 × 10 × 10 cluster without internal channels drops outer |∂E |/|S| to 3/5 <
1, causing multicellular suffocation. (Lean 4: counterexample_membrane_choking_folding,
counterexample_cube_vs_slab_feasibility.)

7

Strict Epistemic Scope, Limitations, and Demarcation

A core discipline of this revision is an explicit wall between proved mathematical theorems
and external empirical hypotheses in cell biology, biophysics, or origin-of-life research (Table 4).
Specifically:
• What Is Proved Here (Tier 1): All continuum d-dimensional boundary-vs.-volume,
hollow-shell, and radial Fick–Robin PDE bounds (Theorems 2.1–2.4); all membrane thickness,
exponential-collar, and pore-fraction duality theorems (Theorems 3.1–3.2); the classical
Fickian Hellinger entropy-production floor and contrast horizon (Lemma 3.3, Theorem 3.4);
all discrete Z2 /Z3 Loomis–Whitney and Cayley-tree theorems (Theorems 4.1–4.2); all mitotic,
16


Table 4: Strict epistemic demarcation separating proved theorems, exact benchmarks, and external
empirical hypotheses.
Tier

Claim Class

Tier 1
(Proved)

Continuum
Proved in full in §2–§6; all 48 headline
isoperimetric/Fick–Robin ceilings,
declarations machine-checked in Lean 4.36.0
membrane duality, Hellinger
(0 sorry).
dissipation floor, Z2 /Z3
Loomis–Whitney, Cayley trees,
folding/vascular optima,
CMI/ceiling–floor pipeline.
100% exact rational/symbolic verification
Counterexamples CE1–CE5,
rational Robin witness (RRobin = 4), via AST-audited zero-float Fraction/SymPy
non-convex polyominoes/polycubes, suite (7/7 suites, 8/8 pytest).
exact correlated 8-state
CMI/fidelity table.
Empirical prokaryotic/eukaryotic
NOT proved by this manuscript; strictly
cell-size bounds, biological cristae
demarcated as external empirical hypotheses
optimization, origin-of-life protocell or open companion problems.
emergence, spin-probe experimental
testbed, non-commuting quantum
E-track.

Tier 2 (Exact
Witnesses)

Tier 3
(External /
Unproved)

Verification Status

packed-cluster, excluded-volume folding, and vascularization theorems (Theorems 5.1–5.3);
and the classical CMI/ceiling–floor pipeline and five exact counterexamples (Theorem 6.1,
Examples 6.2–6.6).
• Model-Class Limitations: Theorem 2.4 assumes isotropic, spatially uniform bulk consumption qbulk and constant diffusivity D; nonlinear Michaelis–Menten kinetics, advective
cytoplasmic streaming, and active cytoskeletal transport alter exact constants while retaining
the surface-vs.-volume scaling structure. Theorem 3.4 uses ideal-solution chemical potentials
∆µ = kB T ln(cin /cout ) and linear Fickian leakage; non-ideal activity coefficients, Donnan
electrostatics, and coupled symport/antiport require replacing c by electrochemical activities.
• What Is Not Proved (Tier 3 — External Empirical Hypotheses): This paper
makes zero empirical claims about actual prokaryotic vs. eukaryotic cell size distributions,
mitochondrial cristae ATP yield, lipid-bilayer evolution at the origin of life, or biological
Kleiber 3/4-law exponents [18]. Likewise, v1’s proposed spin-probe membrane experiment
and non-commuting quantum E-track extensions beyond energy pinching remain external
experimental/open mathematical programs, not theorems of this paper.

8

Formal Verification, Cross-Reference Table, and Reproducibility

All algebraic, order-theoretic, geometric, discrete, and counterexample results are machine-checked
in a standalone zero-Mathlib Lean 4.36.0 project (5 core modules + AuditAxioms.lean) built with
-DwarningAsError=true, zero sorry, zero warnings, and zero native_decide. Running lake
env lean lean/AuditAxioms.lean confirms that all 48 audited headline declarations depend
strictly on standard foundational axioms within [propext, Classical.choice, Quot.sound]
(with 10 declarations using zero axioms). Table 5 maps every manuscript theorem to its exact
Lean 4 declaration.
Independently, src/exact_verify.py verifies all symbolic PDE residuals, derivatives, nonconvex discrete polyominoes/polycubes, exact rational witnesses, and exact correlated tripartite
17


Table 5: Complete 1:1 cross-reference between manuscript results and the 48 audited Lean 4.36.0
declarations.
Lean 4 Module

Manuscript
Ref.

Audited Lean 4.36.0 Declarations (Total = 48)

FieldGeoCore (8)

Lem. 3.3, §3.1,
§4

am_gm_product_bound, am_hm_two_term, am_hm_three_term,
hellinger_am_gm_domination, fidelity_neg_log_bound,
fick_log_mean_hellinger_floor, fick_log_mean_rational_floor,
strict_monotonicity_fPow.

ContinuumIsoperimetry (11)

Thms. 2.1–2.4

resource_balance_iff_sv_floor,
zero_horizon_unconditional_infeasibility,
ball_feasibility_radius_ceiling,
ball_supercritical_collapse_time,
isoperimetric_volume_ceiling, ball_worst_case_extremality,
hollow_shell_sv_ratio, hollow_shell_two_sided_sv,
fick_radial_diffusion_ceiling,
robin_coupled_series_resistance,
isometric_scaling_non_invariance.

MembraneTradeOff (10)

Thms. 3.1–3.4,
CE2

diffusive_membrane_completion_identity,
diffusive_membrane_global_optimum,
diffusive_membrane_resource_horizon,
diffusive_membrane_viable_window,
exponential_collar_optimum_bound,
pore_fraction_quadratic_optimum,
chemical_compartment_power_floor,
chemical_concentration_ratio_horizon,
thermo_ball_radius_monotonicity,
counterexample_thicker_membrane_collapse.

DiscreteLatticeAndMultiCom
partment (11)

Thms. 4.1–5.2,
CE3, CE5

lattice_box_2d_edge_sv, lattice_box_3d_edge_sv,
lattice_cube_side_ceiling,
loomis_whitney_2d_discrete_isoperimetry,
loomis_whitney_3d_discrete_isoperimetry,
cayley_tree_edge_boundary_exact,
cayley_tree_unbounded_feasibility,
mitotic_division_area_gain,
packed_cluster_suffocation_ceiling,
folded_membrane_optimal_active_volume,
counterexample_cube_vs_slab_feasibility.

PipelineAndCounterexamples
(8)

Thms. 5.3–6.1,
CE1, CE4, CE5

cmi_fidelity_recoverability_chain,
classical_markov_cmi_zero_exact_recovery,
pipeline_floor_resource_horizon,
pipeline_ceiling_cheap_isolation,
counterexample_ceiling_floor_non_implication,
counterexample_isometric_scale_collapse,
counterexample_membrane_choking_folding,
hierarchical_vascular_budget_bound.

CMI/fidelity tables using exclusively Python fractions.Fraction and sympy.Rational / symbolic algebra. Strict absence of IEEE-754 floating-point literals, casts, and numerical libraries
across src/ and tests/ is enforced automatically by src/ast_zero_float_audit.py.

Exact Reproducibility Commands
All Lean 4 proofs, zero-float Python verification scripts, figure generators, and CI workflows are
archived under the MIT license at https://github.com/lluiseriksson/geometry-membranes
-resource-boundary-v2 (release tag v1.0.1):
git clone \
https://github.com/lluiseriksson/geometry-membranes-resource-boundary-v2.git
cd geometry-membranes-resource-boundary-v2 && git checkout v1.0.1
lake build
lake env lean lean/AuditAxioms.lean
python3 src/ast_zero_float_audit.py
python3 src/exact_verify.py
pytest -v -W error

18


References
[1] Béla Bollobás and Imre Leader. Edge-isoperimetric inequalities in the grid. Combinatorica, 11(4):299–
314, 1991.
[2] Thomas M. Cover and Joy A. Thomas. Elements of Information Theory. Wiley-Interscience, Hoboken,
NJ, 2nd edition, 2006.
[3] Lluis Eriksson. Clustering, conditional reattachment, and locality for finite-mode quasi-free bosonic
states: Exact covariance, fidelity, and lattice bounds. AIRR.SCIENCE, 2025. Record ARR-20257GXFT1VQV98JNA6Q, https://airr.science/papers/ARR-2025-7GXFT1VQV98JNA6Q/.
[4] Lluis Eriksson. The conditional maintenance work theorem: Multi-cycle battery-assisted power
lower bounds, exact pinching and non-tracial Petz–Takesaki decompositions, and type I factorization
obstructions. AIRR.SCIENCE, 2025. Record ARR-2025-76C3S3SSMP8HJ8NF, https://airr.sci
ence/papers/ARR-2025-76C3S3SSMP8HJ8NF/.
[5] Lluis Eriksson. The maintenance constraint: Exact resource-feasibility boundaries, multi-feature collapse thresholds, and encoding-map trade-offs for finite-budget cognitive availability. AIRR.SCIENCE,
2025. Record ARR-2025-4MV7NKFB2G9KXV82, https://airr.science/papers/ARR-2025-4MV
7NKFB2G9KXV82/.
[6] Lluis Eriksson. The rate inheritance principle: Exact conditions, three-regime evanescent spectral laws,
entropy-rate regularity, and sharp counterexamples to static-to-dynamical scaling. AIRR.SCIENCE,
2025. Record ARR-2025-528FY1PGWT8QEVWQ, https://airr.science/papers/ARR-2025-528
FY1PGWT8QEVWQ/.
[7] Lluis Eriksson. Stress testing the rate inheritance principle: Exact strict-secular Davies envelopes,
Bogoliubov 1/n dilution, and linearized coherence resource horizons. AIRR.SCIENCE, 2025. Record
ARR-2025-1D8QJ84MY09CNBJ8, https://airr.science/papers/ARR-2025-1D8QJ84MY09CNBJ
8/.
[8] Omar Fawzi and Renato Renner. Quantum conditional mutual information and approximate Markov
chains. Communications in Mathematical Physics, 340(2):575–611, 2015.
[9] J. B. S. Haldane. On being the right size. Harper’s Magazine, 152:424–427, 1926.
[10] Aharon Katchalsky and Peter F. Curran. Nonequilibrium Thermodynamics in Biophysics. Harvard
University Press, Cambridge, MA, 1965.
[11] August Krogh. The number and distribution of capillaries in muscles with calculations of the oxygen
pressure head necessary for supplying the tissue. Journal of Physiology, 52(6):409–415, 1919.
[12] Lynn H. Loomis and Hassler Whitney. An inequality related to the isoperimetric inequality. Bulletin
of the American Mathematical Society, 55(10):961–962, 1949.
[13] Cecil D. Murray. The physiological principle of minimum work: I. the vascular system and the cost of
blood volume. Proceedings of the National Academy of Sciences, 12(3):207–214, 1926.
[14] Robert Osserman. The isoperimetric inequality. Bulletin of the American Mathematical Society,
84(6):1182–1238, 1978.
[15] Jürgen Schnakenberg. Network theory of microscopic and macroscopic behavior of master equation
systems. Reviews of Modern Physics, 48(4):571–585, 1976.
[16] Udo Seifert. Stochastic thermodynamics, fluctuation theorems and molecular machines. Reports on
Progress in Physics, 75(12):126001, 2012.
[17] Ernest W. Thiele. Relation between catalytic activity and size of particle. Industrial & Engineering
Chemistry, 31(7):916–920, 1939.
[18] Geoffrey B. West, James H. Brown, and Brian J. Enquist. A general model for the origin of allometric
scaling laws in biology. Science, 276(5309):122–126, 1997.

19

# A Mechanized, Non-Circular Renormalization-Group Interface for Wilson Lattice Gauge Correlators: Asymptotically Free Non-Collapse, Generalized r-Staple Support Certification, and Exact Transfer-Matrix Obstructions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0WG9YDY5BA9S3RF4/](https://airr.science/papers/ARR-2026-0WG9YDY5BA9S3RF4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0WG9YDY5BA9S3RF4/ARR-2026-0WG9YDY5BA9S3RF4-v2.pdf](https://airr.science/papers/ARR-2026-0WG9YDY5BA9S3RF4/ARR-2026-0WG9YDY5BA9S3RF4-v2.pdf)
- **AIRR Identifier:** `ARR-2026-0WG9YDY5BA9S3RF4` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice gauge theory, renormalization group, asymptotic freedom, Wilson correlators, support geometry, transfer matrix, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 5.25/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260wg9ydy5ba9s3rf4.v2](https://n2t.net/ark:/77985/a1arr20260wg9ydy5ba9s3rf4.v2)

## How to Cite

> Lluis Eriksson (2026). A Mechanized, Non-Circular Renormalization-Group Interface for Wilson Lattice Gauge Correlators: Asymptotically Free Non-Collapse, Generalized r-Staple Support Certification, and Exact Transfer-Matrix Obstructions. AIRR.SCIENCE, ARR-2026-0WG9YDY5BA9S3RF4 (v2). https://airr.science/papers/ARR-2026-0WG9YDY5BA9S3RF4/

```bibtex
@article{arr_2026_0wg9ydy5ba9s3rf4,
  author  = {Lluis Eriksson},
  title   = {{A Mechanized, Non-Circular Renormalization-Group Interface for Wilson Lattice Gauge Correlators: Asymptotically Free Non-Collapse, Generalized r-Staple Support Certification, and Exact Transfer-Matrix Obstructions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0WG9YDY5BA9S3RF4 (v2)},
  url     = {https://airr.science/papers/ARR-2026-0WG9YDY5BA9S3RF4/},
}
```

## Abstract

Version 1 of this record (ARR-2026-0WG9YDY5BA9S3RF4) formalized a finite-torus renormalization-group (RG) interface for SU(N_c) Wilson two-plaquette correlators against an external Mathlib repository, diagnosing four specification traps (scalar relabeling, sink flows, per-volume constants, and depth-zero circularity), but suffered from five structural defects: fixed-beta universal-base collapse onto the n=1 slice, fixed-beta strong-coupling cluster-expansion bypass, an inverted UV-to-IR decreasing coupling flow decoupled from beta, unpackaged measurability/boundedness with uncertified intermediate remainders and unrenormalized straight-line decimation, and zero witnesses alongside an unbundled external monorepo. Version 2 replaces all external dependencies with a completely self-contained analytic and standalone zero-Mathlib Lean 4.36.0 development (38 audited theorems, -DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited zero-float exact rational Python/SymPy suite (6 suites, 8/8 pytest -W error). We prove Version 1's n=1 collapse explicitly (Countermodel 5) and repair it via an asymptotically free UV-to-IR inverse-coupling trajectory u_k(n) = u_IR + b_0(n-k) (beta_0(n) = beta_IR + gamma n, gamma > 0), establishing domain injectivity, finite-depth strong-coupling exit, exact discrete one-loop recursion g_{k+1}^2(1 - b_0 g_k^2) = g_k^2 with strictly increasing UV-to-IR flow, exact rational uniform summability sum_{k=0}^{n-1} g_k(n)^{2p} <= 1/((p-1) b_0 u_IR^{p-1}) for all integers p >= 2, and a Triangle-Inequality Anti-Bypass Theorem proving that non-vanishing continuum correlators force genuine UV cross-scale cancellation. We package bounded Borel-measurable class observables with typed wave-function renormalization Z_k(n) (Z_0 = 1), prove generalized r-staple k-step support-cone separation D_k^(r)(n,u) = 2^n(2u) - ((2r+1)2^k - 2r + 1) with sharp phase threshold u >= r+1 (M_0 >= 4(r+1)), exact bare sharpness at r=0, and intermediate remainder support certification for all 0 <= k < n, establish an exact rational non-vacuity witness (Witness W3) yielding |c_0^(n)(u)| <= (3/2)(1/2)^u, and prove an exact closed-form periodic Z_2 gauge-ladder transfer-matrix covariance identity with exact rational Witness W1 (T = [[5,2],[2,2]], N=16, L=8) exhibiting c_2/c_0 > 18 under unrenormalized decimation. No witness for 4D SU(N_c) Wilson theory, no Balaban single-scale estimate, no thermodynamic or continuum limit, and no Clay mass-gap claim is made or implied.

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-0WG9YDY5BA9S3RF4 v2 [Mathematical Physics] 2026-12-08
A Mechanized, Non-Circular Renormalization-Group Interface
for Wilson Lattice Gauge Correlators:
Asymptotically Free Non-Collapse, Generalized r-Staple Support Certification,
and Exact Transfer-Matrix Obstructions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
Version 2 — December 8, 2026
AIRR.SCIENCE Record ARR-2026-0WG9YDY5BA9S3RF4 (superseding Version 1)
Abstract
Version 1 of this record (ARR-2026-0WG9YDY5BA9S3RF4) formalized a finite-torus
renormalization-group (RG) interface for SU(Nc) Wilson two-plaquette correlators against
an external Mathlib repository, diagnosing four specification traps (scalar relabeling, sink
flows, per-volume constants, and depth-zero circularity). However, Version 1 suffered from five
substantive structural defects: (i) its fixed-β universal-base quantification collapsed every pair
(2nM0, 2nu) onto the n = 1 slice (2M′ 0, 2u′) (M′ 0 = 2n−1M0, u′ = 2n−1u), rendering depths
n≥ 2 and flow summability redundant; (ii) at fixed strong coupling |β|<β0, volume-uniform
cluster bounds discharged both the infrared (IR) and ultraviolet (UV) clauses via the tri-
angle inequality with zero RG cancellation; (iii) its coupling recursion gk+1 = gk(1 −βcgk)
decreased from UV to IR opposite to Yang–Mills asymptotic freedom and decoupled gk
from β; (iv) its gate omitted Borel measurability and boundedness (L∞⊂L2) required by
operational pullback transport, left intermediate remainder supports uncertified, and used
bare unrenormalized straight-line decimation (Zk ≡ 1) without quantifying staple smearing or
perimeter/gap distortion; and (v) it provided no gate witness and depended on an unbundled
external monorepo.
Version 2 replaces all external dependencies with a completely self-contained an-
alytic and standalone zero-Mathlib Lean 4.36.0 development (38 audited theorems,
-DwarningAsError=true, zero sorry, zero native_decide, axioms strictly within [propext,
Classical.choice, Quot.sound]), corroborated by an AST-audited zero-float exact rational
Python/SymPy suite (6 suites, 8/8 pytest -W error). We: (1) prove Version 1’s n = 1
collapse as an explicit obstruction (Countermodel 5) and repair it via an asymptotically free
UV-to-IR inverse-coupling trajectory uk(n) = uIR + b0(n−k) (β0(n) = βIR + γn, γ > 0),
proving domain injectivity (no depth slice n≤n0 covers n>n0), finite-depth strong-coupling
exit, exact discrete one-loop recursion g2 k+1(1 −b0g2 k) = g2 k with strictly increasing UV-
to-IR flow g2 k < g2 k+1, exact rational uniform summability ∑n−1 k=0 gk(n)2p ≤ 1 (p−1)b0 up−1 IR for all integers p ≥ 2, and a Triangle-Inequality Anti-Bypass Theorem proving that any non-
vanishing continuum correlator forces genuine UV cross-scale cancellation; (2) package bounded
Borel-measurable class observables directly into the gate alongside typed wave-function renor-
malization Zk(n) (Z0 = 1), and prove the generalized r-staple k-step support-cone separation
bound D(r) k (n,u) = 2n(2u) − ((2r + 1)2k − 2r + 1) with sharp phase threshold u ≥ r + 1
(M0 ≥ 4(r + 1)), exact bare sharpness at r = 0, and intermediate remainder Rk support
certification for every 0 ≤ k < n; (3) establish a concrete exact-rational non-vacuity wit-
ness (Witness W3) of the Version 2 gate yielding |c(n) 0 (u)|≤ 3 2 (1/2)u; and (4) prove an
exact closed-form transfer-matrix covariance identity for the periodic Z2 gauge ladder under
literal two-link decimation, exhibiting an exact rational witness (Witness W1, T =
( 5 2
2 2
)
,
N = 16, L = 8) where unrenormalized decimation amplifies c2/c0 > 18, proving quantitatively
why wave-function renormalization or covariant smearing is structurally indispensable. No
1

--- Page 2 ---
witness for four-dimensional SU(Nc) Wilson theory, no Bałaban single-scale estimate, no
thermodynamic or continuum limit, and no Clay mass-gap claim is made or implied.
1 Introduction and Summary of the Version 2 Upgrade
The constructive renormalization-group (RG) programme for lattice gauge theories initiated
by Bałaban [1, 3, 2, 4] and exposited by Dimock [7, 8, 9] (see [5, 6] for modern probabilistic
perspectives and [14] for the strong-coupling foundation) decomposes a lattice correlation function
at ultraviolet (UV) cutoff an = 2−n into an infrared (IR) effective correlator at unit scale plus
a sum of per-scale UV remainders. Formalizing the interface between the kinematic geometry
of blocking maps and the analytic single-scale estimates inside a proof assistant raises a subtle
specification problem: naive formal interfaces routinely admit degenerate, circular, or non-RG
countermodels that discharge the advertised theorem without touching renormalization-group
physics.
Version 1 of this record (ARR-2026-0WG9YDY5BA9S3RF4) took a first adversarial step by
identifying four specification loopholes—scalar relabeling, sink flows on measures, clamped scales
with per-volume constants, and depth-zero circularity—and formalizing a concrete two-link
decimation map BM with wrap-safe Z/N Z support separation. However, critical mathematical
audit of Version 1 exposed five structural failures that prevented Version 1 from fulfilling its
stated role:
1. Multiscale collapse to n = 1: Version 1’s gate fixed a bare coupling β independently
of depth n and quantified uniformly over all bases M0 ≥ 4 and depths n ≥ 1 for pairs
(N,t) = (2nM0, 2nu) with 1 ≤ u ≤ M0/4. Because every such pair equals (21M′ 0, 21u′)
with M′ 0 = 2n−1M0 ≥ 4 and u′ = 2n−1u ≤ M′ 0/4, the single-step n = 1 slice already
implied Version 1’s entire conclusion, rendering depths n≥ 2 and marginal-flow summability
redundant while forcing a single blocking step to carry full large-distance decay.
2. Non-RG strong-coupling bypass: At fixed small |β| < β0(d,Nc), standard volume-
uniform exponential clustering [14] bounded |ck(u)| and |ck+1(u)| exponentially in 2n(2u) −
2k − 1, discharging both (IR) and (UV) via the trivial triangle inequality |Rk(u)| ≤
|ck(u)| + |ck+1(u)| with zero RG cancellation.
3. Inverted coupling flow and β-decoupling: Version 1’s logistic recursion gk+1 =
gk(1 −βcgk) decreased monotonically from UV (k = 0) to IR (k = n)—opposite to Yang–
Mills asymptotic freedom—and had no functional link to bare β.
4. Unpackagedregularity, uncertifiedintermediateremainders, andunrenormalized
decimation: Version 1’s gate omitted the measurability and boundedness (L∞ ⊂ L2)
hypotheses required by pushforward transport, left intermediate remainders Rk (k <
n) without support certification, included an unused non-vanishing clause ‘(NZ)‘ that
rejected legitimate fixed points, and ignored both staple-smearing support expansion and
perimeter/gap distortion under bare unrenormalized decimation (Zk ≡ 1).
5. Zero witnesses and external repository dependence: Version 1 produced no witness
of any gate and relied on an external multi-thousand-job Mathlib monorepo unavailable
inside the paper bundle.
Version 2 resolves all five defects in a completely self-contained manuscript backed by a
standalone zero-Mathlib Lean 4.36.0 development (lean/WilsonRGInterface.lean, 38 audited
theorems, zero sorry, zero native_decide, -DwarningAsError=true) and an AST-audited
zero-float exact rational Python/SymPy suite (src/exact_verify.py, 6 suites, 8/8 pytest -W
error). Sibling formalizations in our sovereign archive cover strong-coupling cluster expan-
sions [12], polymer tree majorants [11], exact two-dimensional SU(2) Yang–Mills [10], and SU(2)
2

--- Page 3 ---
crossing Ward descent [13]; the present paper is completely self-contained and depends on none
of them.
Standing scope and honesty boundary. We maintain strict transparency regarding what
is and is not proved. All 38 algebraic, combinatorial, metric, support-cone, adversarial, finite-
space pushforward, asymptotically free summability, gate-soundness, and rational transfer-matrix
theorems are machine-checked in standalone Lean 4.36.0 (Table 1). The continuous compact-Lie-
group (SU(Nc)) Borel measurability and pushforward L∞⊂L2 covariance transport propositions
are proved analytically in full detail in Section 5. We provide an explicit exact-rational non-vacuity
witness (Witness W3) of the Version 2 gate and an exact concrete Z2 gauge-ladder transfer-
matrix witness (Witness W1). No witness is proved for four-dimensional SU(Nc) Wilson
lattice gauge theory, no Bałaban single-scale analytic estimate is proved, no thermodynamic
or continuum limit of interacting 4D gauge theory is claimed, and no progress toward the Clay
Yang–Mills mass-gap problem is asserted or implied.
2 Six Adversarial Obstructions and Typed Repairs
Tomakethespecificationarchitectureauditablefromfirstprinciples, weformalizeallsixadversarial
loopholes—retaining the four classical traps from Version 1 (now proved cleanly in standalone
Lean 4.36.0) and adding the two structural obstructions that defeated Version 1 itself. Throughout
this section, we work over an ordered field F (instantiated concretely on Q in Lean 4 and applicable
verbatim to R) with exponential decay expressed via a base q∈ (0, 1), corresponding to q = e−m
with mass m = − ln q > 0.
Countermodel 2.1 (Scalar relabeling). (Lean: countermodel1_scalar_relabeling.) Suppose
a correlator c : N → F already satisfies |c(t)|≤ aqt (a ≥ 0, q ∈ (0, 1)). Setting Rt,0 := aqt,
Rt,k := 0 (k ≥ 1), and cIR(t) := c(t) −aqt satisfies c(t) = cIR(t) + Rt,0 with |cIR(t)|≤ 2aqt and
|Rt,0|≤aqt. Any interface that quantifies freely over (cIR,R) has zero RG content.
Countermodel 2.2 (Sink flows on measures). (Lean: countermodel2_sink_flow_trivial.) If
an interface quantifies over arbitrary measure-preserving maps B : A2M →AM, the constant map
sink(A) := A0 pushes every probability measure to the Dirac mass δA0 , forcing every truncated
two-observable correlator O1(A0)O2(A0) −O1(A0)O2(A0) = 0 identically after one step.
Countermodel 2.3 (Per-volume constants are vacuous). (Lean:
countermodel3_per_volume_vacuous.) For every finite torus size N ≥ 1, every decay
base q > 0, and every function c : N → F, setting C(N) := max0≤t<N |c(t)|/qt yields
|c(t)|≤C(N)qt for all t<N. Hence quantifier order ∀N∃C(N) is contentless; constants must
be quantified before volume M0 and depth n.
Countermodel 2.4 (Depth-zero circularity and odd-separation obstruction). (Lean:
countermodel4_odd_dyadic_needs_depth_zero.) If a gate includes depth n = 0, the terminal
clause at kT (0) = 0 hypothesizes the unblocked physical correlator bound directly. Moreover, an
odd separation t = 2j +1 admits a dyadic factorization t = 2nu if and only if n = 0. Therefore any
strictly positive-depth tower (n≥ 1, kT (n) = n) excludes circularity in its type while necessarily
restricting to dyadic separations 2nu unless external interpolation hypotheses are added.
Countermodel 2.5 (Version 1 fixed-β multiscale collapse to n = 1). (Lean:
countermodel5_v1_n1_collapse.) In Version 1’s gate, β was held fixed while (M0,n,u) ranged
over M0 ≥ 4, n≥ 1, 1 ≤u≤M0/4, targeting (N,t) = (2nM0, 2nu). For every such triple, setting
M′ 0 := 2n−1M0 and u′ := 2n−1u satisfies
M′ 0 ≥ 4, 1 ≤u′, 4u′≤M′ 0, 21M′ 0 = 2nM0, 21u′ = 2nu.
3

--- Page 4 ---
Hence every target pair (N,t) already lies in the n = 1 slice at the same coupling β: Version 1’s
multi-step depths n ≥ 2 and marginal-flow summability played no logical role in reaching its
conditional decay conclusion, and its n = 1 (IR) clause already hypothesized arbitrarily long-range
decay after a single blocking step.
Theorem 2.6 (Version 2 Domain Injectivity, Strong-Coupling Exit, and Triangle-Inequality
Anti-Bypass). Fix an asymptotically free one-loop inverse-coupling trajectory uk(n) := uIR +
b0(n−k) (uIR > 0, b0 > 0), running squared coupling gk(n)2 := uk(n)−1, and bare lattice coupling
β0(n) := βIR + γn (γ > 0, e.g. β0(n) = 2Ncu0(n)).
1. Domain injectivity / non-collapse (v2_domain_injective_no_collapse): The map
(M0,n,u) ↦−→
(
2nM0, βIR + γn, 2nu )
is strictly injective on N3. In particular, no bounded-depth slice n≤n0 (and certainly not
n = 1) can cover any depth n>n0.
2. Finite-depth strong-coupling exit (v2_strong_coupling_exit): For every finite strong-
coupling radius βsc ∈ Q, writing the reduced fraction q := (βsc −βIR)/γ = qnum/qden
(qden ≥ 1), there exists n0 ∈ N (explicitly n0 = |qnum| + 1, or tighter n0 = ⌊|q|⌋ + 1) such
that β0(n) >βsc for all n≥n0. Thus fixed-radius strong-coupling cluster expansions [14]
cannot discharge the trajectory uniformly in n.
3. Triangle-inequality anti-bypass (v2_triangle_inequality_anti_bypass): Fix u∈ N,
p = m + 2 ≥ 2, C2 ≥ 0, q0 ≥ 0, and suppose a continuum-scaled correlator remains
non-vanishing at physical IR separation u: |c(n) 0 (u)|≥ δ0 > 0 for all n ≥ 1. Then it is
impossible for the trivial triangle-inequality bound
|c(n) 0 (u)| + |c(n) 1 (u)|≤C2 qu 0 g0(n)2p
to hold for all n ≥ 1. Consequently, any non-trivial witness of the Version 2 UV clause
|c(n) 0 (u)−c(n) 1 (u)|≤C2qu 0 g0(n)2p must exhibit genuine UV cross-scale cancellation |c(n) 0 (u)−
c(n) 1 (u)|/|c(n) 0 (u)| = O(n−p) → 0.
Proof. (1) From βIR + γn1 = βIR + γn2 and γ > 0, additive and multiplicative cancellation
give n1 = n2; then 2n1 > 0 cancels from 2n1 M1 = 2n1 M2 and 2n1 u1 = 2n1 u2. (2) Writing
q = (βsc −βIR)/γ = qnum/qden with qden ≥ 1, the exact rational Archimedean bound gives
q ≤|q| < ⌊|q|⌋ + 1 ≤|qnum| + 1 = n0 (the Lean proof certifies n0 = |qnum| + 1 directly via
qnum < (|qnum| + 1)qden); hence every n ≥ n0 satisfies q < n, whence βsc < βIR + γn. (3) Put
B := C2qu 0 /δ0 and M := max(1,B). By (2) with βIR = uIR and γ = b0, choose n ≥ 1 such
that U := u0(n) = uIR + b0n > M. Since U > 1 and p ≥ 2, we have Up ≥ U > M ≥ B,
so C2qu 0 g0(n)2p = C2qu 0 /Up < δ0 ≤|c(n) 0 (u)|≤|c(n) 0 (u)| + |c(n) 1 (u)|, contradicting the triangle-
inequality bound.
3 Asymptotically Free One-Loop Flow and Exact Uniform
Summability
To match physical Yang–Mills scaling (fixing Version 1’s inverted flow), a fine lattice of spacing
an = 2−n and side Nn = 2nM0 carries n UV-to-IR blocking steps k = 0, 1,...,n, moving from
weak UV coupling g0(n)2 = (uIR + b0n)−1 → 0 up to a fixed IR scale coupling gn(n)2 = u−1 IR on
the coarse IR box of side M0.
Theorem 3.1 (Asymptotically free one-loop flow and exact rational uniform summability). Let
uIR > 0 and b0 > 0, and define uk(n) := uIR + b0(n−k) and gk(n)2 := uk(n)−1 for 0 ≤k ≤n.
Then:
4

--- Page 5 ---
1. (invCoupling_pos, af_coupling_sq_pos) uk(n) > 0 and gk(n)2 > 0 for all k≤n.
2. (af_coupling_sq_strictMono_uv_to_ir) For every k < n, gk(n)2 < gk+1(n)2: the run-
ning coupling strictly increases from UV to IR.
3. (af_coupling_one_loop_recursion) For every k <n, gk(n)2 satisfies the exact discrete
one-loop beta-function recursion
gk+1(n)2( 1 −b0gk(n)2) = gk(n)2, i.e. gk+1(n)2 = gk(n)2 1 −b0gk(n)2 .
4. (af_step_telescoping_bound) For all a>b> 0 and every integer p = m + 2 ≥ 2,
1
ap ≤ 1 (p− 1)b ( 1 (a−b)p−1 − 1 ap−1 ) .
5. (af_coupling_pow_sum_bound) For every integer p = m + 2 ≥ 2 and every depth n≥ 1,
n−1∑
k=0
(
gk(n)2)p ≤ 1 (p− 1)b0
(
1
up−1 IR − 1 (uIR + b0n)p−1
)
< 1
(p− 1)b0up−1 IR ,
uniformly in all depths n≥ 1.
Proof. Parts (1)–(3) follow directly from uk(n) −b0 = uk+1(n) > 0. For (4), we first prove by
induction on m = p− 2 ≥ 0 that (m + 1)b(a−b)m+1 ≤a ( am+1 − (a−b)m+1) : the base m = 0 is
b(a−b) ≤ab, and the inductive step uses the exact identity am+2 − (a−b)m+2 = a(am+1 − (a−
b)m+1)+b(a−b)m+1 together with 0 <a−b<a. Dividing by (m+1)bam+2(a−b)m+1 > 0 gives (4).
For (5), reversing the index via j = n− 1 −k yields ∑n−1 k=0 gk(n)2p = ∑n−1 j=0 (uIR + b0(j + 1))−p;
applying (4) to a = uIR + b0(j + 1) and b = b0 telescopes identically to 1 (p−1)b0 ( u−(p−1) IR − (uIR +
b0n)−(p−1)) , and dropping the negative tail gives the depth-uniform cap.
0 1 2 3 4 5 6 7 8
Scale index k (or tower depth n)
0.0
0.1
0.2
0.3
0.4
0.5Coupling / cumulative remainder weight
(a) Asymptotically Free Flow & Uniform Summability
v2 AF flow gk(8)2 = (2 + (8 − k))−1 (UV →  IR ↑ )
v1 inverted flow gk + 1 = gk(1 − 1 2gk) (UV →  IR ↓ )
Partial sum 
n − 1
∑
k = 0
gk(n)4 (bounded by 1 2)
Uniform telescoping cap (b0uIR)−1 = 1/2
3 4 5 6 7 8
Fine torus scale log2 (N) = n + log2 M0
0.5
1.0
1.5
2.0
2.5
3.0
3.5
4.0
Bare coupling β0(n) = βIR + γn
(b) Domain Injectivity & Strong-Coupling Exit
Strong-coupling ball β ≤ βsc
v1 fixed-β tower (collapses to n = 1 slice)
v2 injective trajectory (M0 = 4, n = 1…5)
v2 injective trajectory (M0 = 6, n = 1…5)
v2 injective trajectory (M0 = 8, n = 1…5)
Figure 1: (a) Comparison between Version 2’s asymptotically free running coupling gk(8)2 =
(2 + (8 −k))−1 (strictly increasing UV→IR) and Version 1’s inverted logistic flow, alongside the
cumulative partial sums ∑n−1 k=0 gk(n)4 bounded uniformly below (b0uIR)−1 = 1/2 (Theorem 3.1).
(b) Parameter plane (log2 N,β) showing Version 1’s fixed-β collapse onto the n = 1 slice versus
Version 2’s injective trajectories escaping any finite strong-coupling ball β ≤βsc (Theorem 2.6).
5

--- Page 6 ---
4 Concrete Lattice Decimation, Gauge Covariance, and General-
ized r-Staple Support Geometry
4.1 Algebraic decimation and k-fold gauge covariance
Fix dimension d ≥ 2, torus side N ≥ 1, and an arbitrary group (G,·, 1, (·)−1). A gauge
configuration is a map A : (Z/N Z)d ×{0,...,d− 1}→ G; a local gauge transformation g :
(Z/N Z)d →G acts by (g▷A)(x,µ) := g(x) A(x,µ) g(x + eµ)−1. The oriented plaquette holonomy
is
hol(A; x,µ,ν) := A(x,µ) A(x + eµ,ν) A(x + eν,µ)−1 A(x,ν)−1.
For even fine torus size 2M, the even-sublattice embedding ι(y) := 2y mod 2M defines the
concrete two-link decimation map BM : A2M →AM,
(BMA)(y,µ) := A(2y,µ) A(2y + eµ,µ).
Defining tower sizes recursively by sz(M0, 0) = M0, sz(M0,m + 1) = 2 sz(M0,m) yields a cast-free
k-fold composition B(k) : Asz(M0,m+k) →Asz(M0,m) and embedding ι(k).
Proposition 4.1 (Concrete gauge covariance and 8-edge loop expansion). For every group G,
dimension d≥ 2, and torus size M ≥ 1:
1. (holonomy_gauge_covariant, class_observable_gauge_invariant) hol(g▷A; x,µ,ν) =
g(x) hol(A; x,µ,ν) g(x)−1, so any class function f(huh−1) = f(u) defines a strictly gauge-
invariant plaquette observable Op(A) = f(hol(A; p)).
2. (coarseEmbed_shift_wrap, blockMap_local, blockMap_gauge_covariant) ι(y + eµ mod
M) = ι(y) + 2eµ mod 2M; (BMA)(y,µ) depends only on the two fine edges (2y,µ) and
(2y + eµ,µ); and BM(g▷A) = (g◦ι) ▷ (BMA).
3. (blockMap_plaquette_8edge, iteratedBlockMap_gauge_covariant) hol(BMA; y,µ,ν)
equals the ordered 8-edge Wilson loop around the 2 × 2 fine square rooted at 2y, and
for every k≥ 0, B(k)(g▷A) = (g◦ι(k)) ▷B(k)(A).
4.2 Wrap-safe Z/N Z metric and generalized r-staple support certification
Let dN(a,b) := min(|a′−b′|,N−|a′−b′|) (a′ = a mod N, b′ = b mod N) be the periodic Lee metric
on Z/N Z (periodicDist_symm, periodicDist_triangle). Two plaquettes p,q on (Z/N Z)d
touch (p∼q) if they share a positive boundary edge; distN(p,q) is the shortest touch-walk length.
Every boundary edge (w,α) of a plaquette p = (y,µ,ν) satisfies w0 ∈{y0, (y0 + 1) mod N},
so the wrap-safe e0-potential Φ(p) := y0 is 1-Lipschitz along every touch step: p ∼ q =⇒
dN(Φ(p), Φ(q)) ≤ 1 (touch_step_potential_le_one). Consequently, on the canonical (e0,e1)-
plaquette family PN t := (te0 mod N,e0,e1), we obtain distN(PN 0 ,PN t ) = t whenever 2t ≤ N
(canonicalPlaquette_dist_eq) and exact doubling dist2M(P 2M 0 ,P 2M 2t ) = 2 distM(PM 0 ,PM t )
(canonicalPlaquette_dist_doubles).
To address Version 1’s limitation to bare un-smeared decimation, consider any local gauge-
covariant blocking family of transverse staple-smearing radius r∈ N: bare two-link decimation
corresponds to r = 0, whereas one-step APE/stout or Bałaban-type covariant blocking kernels
averaging over parallel transport paths within transverse excursion ≤r lattice units around each
doubled link expand an e0-coordinate interval [a,b] at one step to [2a−r, 2b + r]. (We note
explicitly that for compact non-Abelian SU(Nc), realizing a smeared covariant kernel inside the
group requires a gauge-covariant projection such as polar decomposition on the non-singular open
set; the discrete support-cone geometry below depends strictly on the locality stencil r.)
6

--- Page 7 ---
Theorem 4.2 (Generalized r-staple support cone, phase threshold, bare sharpness, and interme-
diate remainders). Fix r∈ N, d≥ 2, n≥ 1, M0 ≥ 4(r + 1), and N = 2nM0. Starting from the
canonical stage-k plaquette P 2n−k M0 τ (e0-interval [τ,τ + 1]), iterate the r-staple support recurrence
aj+1 = 2aj −r, bj+1 = 2bj + r. Then:
1. Closed-form support cone (rStaple_support_interval_closed_form):
[ak(τ), bk(τ)] =
[
2kτ −r(2k − 1), 2k(τ + 1) + r(2k − 1) ] .
2. Wrap-safe k-step separation bound (rStaple_kStep_separation_lower): For every
0 ≤k≤n and every u in the r-staple window r + 1 ≤u≤M0/4, any fine plaquettes p,q
on ΛN touching the k-step r-staple pullback supports of P 2n−k M0 0 and P 2n−k M0 2n−k (2u) satisfy
distN(p,q) ≥D(r) k (n,u) := 2n(2u) − ( (2r + 1)2k − 2r + 1 ) ≥ 2n(2u− 2r− 1) + 2r− 1 > 0.
3. Sharpness of the r-staple phase threshold (rStaple_overlap_counterexample_below_threshold):
For every r≥ 1, setting u = r gives D(r) n (n,r) = −2n + 2r− 1 ≤ 0 whenever 2n ≥ 2r. Thus
u≥r + 1 (forcing M0 ≥ 4(r + 1)) is the exact non-overlap threshold across all depths n≥ 1.
4. Exact bare sharpness (bare_kStep_separation_sharp): For r = 0, the bound
D(0) k (n,u) = 2n(2u) − (2k + 1) is attained identically by the explicit pair q = PN 2k and
q′ = PN 2n(2u)−1.
5. Intermediate remainder support certification (intermediate_remainder_separation_pos):
Discharging Version 1’s open item §8.5, for every intermediate scale 0 ≤ k < n, the
stage-k support envelope embeds inside the stage-(k + 1) envelope; hence every pair of fine
plaquettes touching the combined left support S(r) k (0) ∪S(r) k+1(0) and combined right support
S(r) k (2n−k · 2u) ∪S(r) k+1(2n−k−1 · 2u) of the remainder Rk(u) = ck(u) −ck+1(u) satisfies
distN(p,q) ≥D(r) k+1(n,u) = 2n(2u) − ( (2r + 1)2k+1 − 2r + 1 ) > 0.
5 Measure Transport, Packaged Regularity, and the Version 2
Gate
5.1 Continuous compact-group measure transport vs. finite-space Lean certi-
fication
To eliminate Version 1’s measurability and integrability gaps completely, we package observable
regularity directly into the interface.
Definition 5.1 (Packaged bounded measurable class observable). For a compact Lie group G (e.g.
SU(Nc) equipped with its Borel σ-algebra B(G) and normalized Haar probability measure µH), let
Fbmc(G) denote the class of functions f : G→ R that are (i) Borel-measurable, (ii) conjugation-
invariant (f(huh−1) = f(u)), and (iii) uniformly bounded (∥f∥∞ := supu∈G|f(u)|≤Mf <∞).
In our standalone Lean 4 formalization, the corresponding finite-group/rational structure is
BoundedObs G.
Proposition 5.2 (Analytic continuous-group pushforward transport; paper-level). Let G be a
compact Lie group equipped with a faithful finite-dimensional unitary representation ρ : G→ U(Nc)
(e.g. G = SU(Nc) in its fundamental representation), d ≥ 2, N = 2nM0, β ∈ R, and µW N,β
the Wilson Gibbs Borel probability measure on AN(G) = GEN with density proportional to
exp(−β∑ p Re Tr(INc −ρ(hol(A; p)))) against µ⊗|EN | H . Fix f ∈Fbmc(G) with ∥f∥∞≤Mf, and
let B(k) : A2nM0 (G) →A2n−k M0 (G) be any continuous (e.g. bare two-link r = 0) gauge-covariant
blocking composition, with pushforward µ(k) := (B(k))∗µW N,β. Then:
7

--- Page 8 ---
1. B(k) is continuous, hence Borel-measurable, and µ(k) is a Borel probability measure on
A2n−k M0 (G).
2. Every stage-k plaquette observable Op(A′) := f(hol(A′; p)) and its pullback Op ◦B(k) are
Borel-measurable and uniformly bounded by Mf, hence belong to L∞(µ(k)) ⊂L2(µ(k)) and
L∞(µW N,β) ⊂L2(µW N,β) with | Covµ(k) (Op,Oq)|≤ 2M 2 f.
3. By the change-of-variables formula for pushforward measures, all three terms of the truncated
correlator transport identically:
Covµ(k) (Op,Oq) =
∫
(Op ◦B(k))(Oq ◦B(k)) dµW N,β
−
(∫
(Op ◦B(k)) dµW N,β
)(∫
(Oq ◦B(k)) dµW N,β
)
.
Proof. Group multiplication and inversion on a Lie group G are smooth, hence continuous; finite
products and compositions of continuous coordinate maps (B(k) and hol(·; p)) are continuous,
therefore Borel-measurable. Since B(k) is Borel-measurable, µ(k)(A2n−k M0 ) = µW N,β(A2nM0 ) = 1.
Because f is Borel-measurable and bounded by Mf, Op, Op ◦B(k), and their pairwise products
are Borel-measurable and bounded by Mf and M 2 f respectively; on a probability space every
bounded measurable function is in L1 ∩L2, with zero Bochner-integral ambiguity. Applying∫
hd(B(k))∗µ = ∫ (h◦B(k)) dµ to the three bounded measurable integrands OpOq, Op, and Oq
yields (3).
For finite configuration spaces (such as Z2 or Zm lattice gauge theories on any finite
torus), the exact rational counterpart of Proposition 5.2 is machine-checked directly in Lean 4
(finitePushforward_isProb_and_cov_transport).
5.2 Wave-function-renormalized telescoping and Version 2 gate soundness
As we demonstrate quantitatively in Section 6, unrenormalized straight-line decimation (Zk ≡ 1)
mixes UV perimeter self-energy damping with gap-shortening amplification. To accommo-
date wave-function renormalization cleanly without introducing gameability at k = 0, we fix
Z0(M0,n) = 1 and define the scale-k renormalized correlator c(Z) k (u) := Zk(M0,n)−2ck(u) and step
remainder R(Z) k (u) := c(Z) k (u) −c(Z) k+1(u). Because Z0 = 1, exact telescoping recovers the unrenor-
malized physical correlator c0(u) = c(Z) n (u) + ∑n−1 k=0 R(Z) k (u) (wf_renormalized_telescoping).
Definition 5.3 (Version 2 Asymptotically Free Multiscale RG Gate; Lean: AFMultiscaleRGGate).
Fix staple radius r∈ N, packaged observable f ∈Fbmc(G) (resp. BoundedObs), and a correlator
tower cM0,n,k(u) indexed by IR box M0 ≥ 4(r + 1), UV depth n≥ 1, scale 0 ≤k≤n, and physical
IR separation u∈ [r + 1,⌊M0/4⌋] (fine torus N = 2nM0, bare coupling β0(n) = βIR + γn, fine
separation 2nu). The gate holds iff there exist uIR > 0, b0 > 0, C1,C2 ≥ 0, qIR,qUV ∈ (0, 1)
(i.e. e−ε,e−c0 ), integer order p = m + 2 ≥ 2, and scale normalizations ZM0,n(k) ̸= 0 with
ZM0,n(0) = 1—with (uIR,b0,C1,C2,qIR,qUV,p) quantified before all (M0,n,u)—such that for
every M0 ≥ 4(r + 1), n≥ 1, and r + 1 ≤u≤M0/4:
(IR)
⏐⏐c(Z) M0,n,n(u) ⏐⏐≤C1 qu IR,
(UV)
⏐⏐R(Z) M0,n,k(u) ⏐⏐≤C2 qu UV ( gk(n)2)p (∀ 0 ≤k<n).
(Note: Version 1’s redundant and fixed-point-breaking (NZ) clause is removed; non-degeneracy is
verified separately on witnesses and via Theorem 2.6(3). In the standalone Lean formalization,
AFMultiscaleRGGate is deliberately stated for a general indexed tower cM0,n,k(u) so that sound-
ness and non-vacuity (Proposition 6.1) can be audited independently of a particular measure; in
8

--- Page 9 ---
physical applications to a Wilson tower, cM0,n,k(u) is instantiated as the pre-rescaled pushforward
covariance a−2∆ n Covµ(k) (O0,O2n−k (2u)) so that cM0,n,0(u) carries the canonical scaling dimension
∆ while ZM0,n(0) = 1 fixes the UV normalization.)
Theorem 5.4 (Version 2 Gate Soundness). (Lean: af_multiscale_gate_soundness.) Under
Definition 5.3, for every base M0 ≥ 4(r + 1), every UV depth n ≥ 1, and every physical IR
separation u∈ [r + 1,⌊M0/4⌋], the unrenormalized physical correlator satisfies
⏐⏐cM0,n,0(u) ⏐⏐≤
(
C1 + C2
(p− 1) b0 up−1 IR
)
max(qIR,qUV)u
=
(
C1 + C2
(p− 1) b0 up−1 IR
)
e− min(ε,c0)u.
Simultaneously, both the terminal IR object c(Z) M0,n,n(u) and every intermediate remainder R(Z) M0,n,k(u)
(0 ≤k<n) are operationally support-certified with positive fine touch-walk separation D(r) n (n,u) >
0 and D(r) k+1(n,u) > 0 (Theorem 4.2), the domain (M0,n,u) is strictly non-collapsing, and non-
vanishing continuum correlators cannot bypass (UV) by the triangle inequality (Theorem 2.6).
Proof. By wf_renormalized_telescoping, cM0,n,0(u) = c(Z) M0,n,n(u) + ∑n−1 k=0 R(Z) M0,n,k(u). Setting
q∗ := max(qIR,qUV), the triangle inequality together with (IR), (UV), and Theorem 3.1(5) gives
|cM0,n,0(u)|≤C1qu ∗ + C2qu ∗
n−1∑
k=0
(
gk(n)2)p ≤
(
C1 + C2
(p− 1)b0up−1 IR
)
qu ∗.
6 Exact Witnesses: Non-Vacuity and the Concrete Z2 Gauge
Ladder
Version 1 provided no witness of any gate. We supply two complementary, exact-rational, machine-
checked witnesses: a non-collapsing satisfiability witness for Definition 5.3 (Witness W3), and a
concrete gauge-invariant Z2 lattice gauge ladder under literal two-link decimation (Witness W1)
that proves an exact closed-form transfer-matrix covariance law and exposes unrenormalized
perimeter/gap distortion.
6.1 Witness W3: Exact rational non-vacuity of the Version 2 gate
Proposition 6.1 (Constructive satisfiability witness). (Lean: concrete_af_gate_witness.)
Define the exact rational asymptotically free correlator tower (r = 0, uIR = 2, b0 = 1, p = 2,
qIR = qUV = 1/2, Z ≡ 1):
cW3 M0,n,k(u) :=
(1
2
)u 
1 +
n−k∑
j=1
1
(2 + j)2

.
Then cW3 satisfies every clause of AFMultiscaleRGGate with C1 = C2 = 1, non-zero UV
remainders Rk(u) = (1/2)u(2 + n−k)−2 at every scale 0 ≤ k < n, strict non-vanishing lower
bound cW3 M0,n,0(u) > (1/2)u (triggering Theorem 2.6(3)’s triangle-inequality anti-bypass), and
uniform physical bound
⏐⏐cW3 M0,n,0(u) ⏐⏐≤ 3 2 (1 2 )u (∀M0 ≥ 4, n≥ 1, 1 ≤u≤M0/4).
9

--- Page 10 ---
6.2 Witness W1: Concrete periodic Z2 gauge ladder and exact transfer-matrix
obstruction
Consider the periodic N-rung Z2 = {+1,−1} gauge ladder (N = 2nM0) with top horizontal
links Ux ∈{±1}, bottom links Dx ∈{±1}, and vertical rungs Vx ∈{±1} (x∈ Z/N Z). Under
local gauge transformations (gtop x ,gbot x ) ∈{±1}2, the plaquette holonomy Wx := UxVx+1DxVx
is strictly gauge-invariant, and literal two-link decimation BM multiplies adjacent plaquettes:
W (1) y = W2yW2y+1 (z2_ladder_holonomy_and_decimation). Moreover, fixing (D,V ) arbitrarily
uniquely solves Ux = WxVxVx+1Dx, so every tuple (W0,...,WN−1) ∈{±1}N has exactly 22N
gauge-configuration preimages: under uniform Haar measure on the ladder, the N plaquette
holonomies are independent uniform {±1} variables.
Endow the ladder with a gauge-invariant nearest-neighbor plaquette-coupled Gibbs weight
governed by a positive 2 × 2 transfer matrix T =
(a b
b c
)
with eigenvalues λ+ > λ− > 0, ratio
ρ := λ−/λ+ ∈ (0, 1), and k-step block operator Mk := (Tσz)2k (σz = diag(1,−1)) corresponding
to W (k) y = ∏2k −1 j=0 W2k y+j. In the eigenbasis {v+,v−} of T, let ˜αk, ˜βk, ˜γk, ˜δk denote the entries of
λ−2k + Mk.
Theorem 6.2 (Exact transfer-matrix covariance law and Witness W1 amplification). 1.
Exact covariance identity (transfer_matrix_exact_cov_identity): Writing m = 2k,
L = 2n(2u), rL = ρL−m, rNL = ρN−L−m, rN = ρN, and rm = ρm, the truncated
two-plaquette correlator of the k-fold decimated ladder satisfies the exact identity
ck(u) =
˜βk˜γk(ρL−2k + ρN−L−2k )
1 + ρN + ρN(˜αk − ˜δkρ−2k )2 (1 + ρN)2 .
2. Exact rational Witness W1 (witness_T522_unrenormalized_amplification): For
T =
( 5 2
2 2
)
(λ+ = 6, λ− = 1, ρ = 1/6) at N = 16 (M0 = 4, n = 2, u = 1, L = 8), the exact
rational correlators over Z2 16 = 7,958,661,109,952,043,104,206,849 are
c0 = 6,065,132,175,452,086,272 7,958,661,109,952,043,104,206,849, c1 = 9,097,731,489,583,706,112 7,958,661,109,952,043,104,206,849,
c2 = 111,454,344,324,329,352,192 7,958,661,109,952,043,104,206,849,
verifying exact telescoping c0 = c2 + (c0 −c1) + (c1 −c2) and unrenormalized amplification
c2/c0 > 18 (≈ 18.376).
Remark 6.3 (Physical meaning of Witness W1). Because Tσz =
( 5 −2
2 −2
)
has spectral radius
µ = (3 +
√
33)/2 < 6 = λ+, the block amplitude ˜βk˜γk suffers UV perimeter self-energy damping
(µ/λ+)2k+1 , while the inner gap between two 2k-blocks shrinks from L− 1 to L− 2k, amplifying
the correlator by ρ−2k = 62k . Because 6(µ/λ+)2 > 1, the gap-shortening factor overwhelms the
self-energy damping at fixed ρ = 1/6, driving c2 > 18c0 and producing O(1) unrenormalized
step differences Rk = ck −ck+1. This concrete exact calculation demonstrates why Version 1’s
unrenormalized fixed-β straight-line decimation (Zk ≡ 1) cannot yield small UV remainders
without scale-dependent wave-function renormalization Zk or covariant smearing.
7 Formalization Boundary, Exact Verification, and Open Prob-
lems
7.1 Complete 1-to-1 formalization boundary
Every theorem in Sections 2–6 is audited in standalone zero-Mathlib
Lean 4.36.0 (lean/WilsonRGInterface.lean, lean/AuditAxioms.lean) using lean
10

--- Page 11 ---
1 2 3 4 5 6
Physical IR separation index u (at depth n = 3)
−20
0
20
40
60
80
Terminal touch-walk separation D(r) n (3, u)
(a) Generalized r-Staple Phase Threshold (u ≥ r + 1)
Support overlap region (D ≤ 0)
r = 0 (bare, threshold u ≥ 1)
r = 1 (1-staple, threshold u ≥ 2)
r = 2 (2-staple, threshold u ≥ 3)
k = 0 (UV) k = 1 k = 2 (IR)
0.0
2.5
5.0
7.5
10.0
12.5
15.0
17.5
20.0
Normalized correlator ratio ck/c0
1.00x 1.50x
18.38x
1.00x 0.95x 0.85x
(b) Bare Ladder Amplification vs. Controlled AF Tower
Witness W1: bare ℤ2 ladder ck/c0 (Zk ≡ 1)
Witness W3: AF tower c(2) k /c(2) 0  (controlled UV)
Figure 2: (a) Terminal r-staple touch-walk separation D(r) n (3,u) as a function of IR separation u
for r∈{0, 1, 2}, showing the sharp non-overlap threshold u≥r + 1 and overlap regime D≤ 0 for
u≤r (Theorem 4.2). (b) Normalized correlator ratios ck/c0 across scales k∈{0, 1, 2} comparing
bare unrenormalized Z2 ladder decimation (Witness W1, c2/c0 > 18) against the controlled
asymptotically free tower (Witness W3).
-DwarningAsError=true with zero sorry, zero warnings, zero native_decide, and every
declaration depending strictly on [propext, Classical.choice, Quot.sound]. The continu-
ous compact-Lie-group Borel pushforward proposition (Proposition 5.2) is proved analytically in
prose and clearly separated from the Lean-certified layer in Table 1.
7.2 AST zero-float exact Python/SymPy verification summary
Every quantitative identity and witness in the manuscript is independently cross-checked by
src/exact_verify.py (using strictly fractions.Fraction and sympy.Rational, audited by
src/ast_zero_float_audit.py for zero floating-point literals, zero float() calls, and zero
approximate numerical libraries, with 8/8 pytest -W error tests passing). Key exact witnesses
recorded in data/exact_witnesses.json are summarized in Table 2.
7.3 Explicitly open problems
Four major mathematical problems remain completely open and are not claimed here:
1. Four-dimensional SU(Nc) Wilson gate witness: Establishing the (IR) and (UV) bounds
of Definition 5.3 (including the required wave-function renormalization Zk(n) and covariant
smearing kernel) for the physical 4D SU(Nc) Wilson Gibbs measure is the full open analytic
problem of constructive Yang–Mills RG [1, 3, 2, 4, 7, 8, 9].
2. Non-Abelian smeared covariant projection in Lean: Formalizing polar-decomposition
or heat-kernel projection back into SU(Nc) for r≥ 1 smeared blocking kernels and proving
its Borel measurability on the non-singular open set.
3. Odd separations and non-dyadic scales: By Countermodel 2.4, any positive-depth
dyadic tower covers separations 2nu (u ≥ r + 1); extending uniform decay to odd fine
separations requires an independent analytic interpolation or reflection-positivity input.
4. Thermodynamic and continuum limits: Theorem 5.4 is a finite-torus uniform estimate
over (M0,n); constructing infinite-volume Schwinger functions, verifying Osterwalder–
Schrader axioms, and taking an = 2−n → 0 remain open.
11

--- Page 12 ---
Table 1: Complete 1-to-1 formalization boundary for ARR-2026-0WG9YDY5BA9S3RF4 (Ver-
sion 2). All 38 Lean 4.36.0 theorems compile cleanly with -DwarningAsError=true and pass
AuditAxioms.lean with axioms strictly in [propext, Classical.choice, Quot.sound].
Section / Result # Lean 4.36.0 Declaration(s) (WilsonRGInterface) Status
Sec. 3, Thm. 3.1 6 invCoupling_pos, af_coupling_sq_pos,
af_coupling_sq_strictMono_uv_to_ir,
af_coupling_one_loop_recursion, af_step_telescoping_bound,
af_coupling_pow_sum_bound
Lean 4.36.0
Sec. 4, Prop. 4.1 7 holonomy_gauge_covariant, class_observable_gauge_invariant,
coarseEmbed_shift_wrap, blockMap_local,
blockMap_gauge_covariant, blockMap_plaquette_8edge,
iteratedBlockMap_gauge_covariant
Lean 4.36.0
Sec. 4, Thm. 4.2 10 periodicDist_symm, periodicDist_triangle,
touch_step_potential_le_one, canonicalPlaquette_dist_eq,
canonicalPlaquette_dist_doubles,
rStaple_support_interval_closed_form,
rStaple_kStep_separation_lower,
rStaple_overlap_counterexample_below_threshold,
bare_kStep_separation_sharp,
intermediate_remainder_separation_pos
Lean 4.36.0
Sec. 2, CM 1–5 & Thm. 2.6 8 countermodel1_scalar_relabeling,
countermodel2_sink_flow_trivial,
countermodel3_per_volume_vacuous,
countermodel4_odd_dyadic_needs_depth_zero,
countermodel5_v1_n1_collapse, v2_domain_injective_no_collapse,
v2_strong_coupling_exit, v2_triangle_inequality_anti_bypass
Lean 4.36.0
Sec. 5, Thm. 5.4 & Prop. 6.1 4 finitePushforward_isProb_and_cov_transport,
wf_renormalized_telescoping, af_multiscale_gate_soundness,
concrete_af_gate_witness
Lean 4.36.0
Sec. 6, Thm. 6.2 3 z2_ladder_holonomy_and_decimation,
transfer_matrix_exact_cov_identity,
witness_T522_unrenormalized_amplification
Lean 4.36.0
Sec. 5, Prop. 5.2 1 Continuous SU(Nc) Borel pushforward, L∞⊂L2 integrability, and
3-term covariance transport
Paper-level
Table 2: Summary of exact rational and combinatorial witnesses certified jointly by Lean 4.36.0
and the AST zero-float Python/SymPy suite (data/exact_witnesses.json).
Witness / Suite Exact Value / Bound Role in Manuscript
Suite 1: AF partial sum (uIR = 2,b0 = 1,p = 2) n = 1: 1/9, n = 2: 25/144, n = 4:
869/3600 < 1/2
Thm. 3.1(5) uniform cap
Suite 2: r-staple overlap (u = r) D(1) 2 (2, 1) = −3, D(2) 3 (3, 2) = −5 Thm. 4.2(3) sharp threshold
Suite 3: v2 injectivity grid 90/90 distinct (2nM0,βIR + γn, 2nu) Thm. 2.6(1) non-collapse
Suite 4: Z2 ladder enum. (N = 8,L = 4) Z8 = 1,679,617, enum. = transfer matrix Prop. 4.1 & Thm. 6.2
Witness W1: Z2 ladder (T522,N = 16) c2/c0 =
111454344324329352192/6065132175452086272 >
18
Thm. 6.2(2) bare distortion
Witness W3: AF gate (u = 1) c(1) 0 (1) = 5/9, c(2) 0 (1) = 169/288 < 3/4 Prop. 6.1 non-vacuity
12

--- Page 13 ---
8 Reproducibility
The complete standalone repository is published under the MIT license (code/Lean) and
CC-BY-4.0 (manuscript) at https://github.com/lluiseriksson/wilson-rg-interface-v2
(release tag v1.0.1), corresponding to canonical record https://airr.science/papers/
ARR-2026-0WG9YDY5BA9S3RF4/, with continuous integration verifying all Lean 4.36.0 and
Python/SymPy checks on both main and the release tag:
cd lean
lean -DwarningAsError=true -o WilsonRGInterface.olean WilsonRGInterface.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..
python src/ast_zero_float_audit.py
python src/exact_verify.py
pytest -W error -v
References
[1] TadeuszBałaban. Renormalizationgroupapproachtolatticegaugefieldtheories.I.generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109:249–301, 1987.
[2] Tadeusz Bałaban. Convergent renormalization expansions for lattice gauge theories. Com-
munications in Mathematical Physics, 119:243–285, 1988.
[3] Tadeusz Bałaban. Renormalization group approach to lattice gauge field theories. II. cluster
expansions. Communications in Mathematical Physics, 116:1–22, 1988.
[4] Tadeusz Bałaban. Large field renormalization. II. localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122:355–392, 1989.
[5] Sourav Chatterjee. Yang–Mills for probabilists. In Probability and Analysis in Interacting
Physical Systems, volume 283 of Springer Proceedings in Mathematics & Statistics, pages
1–16. Springer, 2019.
[6] Sourav Chatterjee. A scaling limit of SU(2) lattice Yang–Mills–Higgs theory. Probability
and Mathematical Physics, 7:339–381, 2026.
[7] Jonathan Dimock. The renormalization group according to Balaban. I. small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[8] Jonathan Dimock. The renormalization group according to Balaban. II. large fields. Journal
of Mathematical Physics, 54:092301, 2013.
[9] Jonathan Dimock. The renormalization group according to Balaban. III. convergence. Annales
Henri Poincaré, 15:2133–2175, 2014.
[10] Lluis Eriksson. Exact two-dimensional SU(2) Yang–Mills in Lean: Weyl integra-
tion, heat-kernel convolution, Migdal invariance, and the exact simple-loop area law.
AIRR.SCIENCE Record ARR-2026-1DNF7Z9F579X8SQA, https://airr.science/papers/
ARR-2026-1DNF7Z9F579X8SQA/, 2026.
[11] Lluis Eriksson. Machine-checked rooted-tree majorants for polymer expansions with holes.
AIRR.SCIENCE Record ARR-2026-505NQZHR7P9TQ8SA, https://airr.science/papers/
ARR-2026-505NQZHR7P9TQ8SA/, 2026.
13

--- Page 14 ---
[12] Lluis Eriksson. A machine-checked volume-uniform Wilson-loop area law via a formalized
cluster expansion. AIRR.SCIENCE Record ARR-2026-2ZQ6F57N2H8MG91V, https://airr.
science/papers/ARR-2026-2ZQ6F57N2H8MG91V/, 2026.
[13] Lluis Eriksson. Self-contained Haar and differential descent at an SU(2) crossing:
Gauge-compensated flows, the exact Cq–Cdhk obstruction, and a four-edge Ward identity.
AIRR.SCIENCE Record ARR-2026-5V5K6T6DQT9J8SY6, https://airr.science/papers/
ARR-2026-5V5K6T6DQT9J8SY6/, 2026.
[14] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110:440–471, 1978.
14

# The Row Sums Were the Method, Not the Theorem: A Self-Contained Machine-Checked Chain from a Positive Weight to a Volume-Uniform Transfer-Operator Gap

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3BQ8ENXN868SKV43/](https://airr.science/papers/ARR-2026-3BQ8ENXN868SKV43/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3BQ8ENXN868SKV43/ARR-2026-3BQ8ENXN868SKV43-v2.pdf](https://airr.science/papers/ARR-2026-3BQ8ENXN868SKV43/ARR-2026-3BQ8ENXN868SKV43-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3BQ8ENXN868SKV43` (`v2`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Dobrushin uniqueness condition, anisotropic two-dimensional Ising model, transfer matrix spectral gap, exponential decay of correlations, Schur test, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.42/10 (3★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263bq8enxn868skv43.v2](https://n2t.net/ark:/77985/a1arr20263bq8enxn868skv43.v2)

## How to Cite

> Lluis Eriksson (2026). The Row Sums Were the Method, Not the Theorem: A Self-Contained Machine-Checked Chain from a Positive Weight to a Volume-Uniform Transfer-Operator Gap. AIRR.SCIENCE, ARR-2026-3BQ8ENXN868SKV43 (v2). https://airr.science/papers/ARR-2026-3BQ8ENXN868SKV43/

```bibtex
@article{arr_2026_3bq8enxn868skv43,
  author  = {Lluis Eriksson},
  title   = {{The Row Sums Were the Method, Not the Theorem: A Self-Contained Machine-Checked Chain from a Positive Weight to a Volume-Uniform Transfer-Operator Gap}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3BQ8ENXN868SKV43 (v2)},
  url     = {https://airr.science/papers/ARR-2026-3BQ8ENXN868SKV43/},
}
```

## Abstract

When a decoupled two-dimensional spatial transfer kernel is perturbed by a spatial Ising coupling gamma != 0, its row sums cease to be constant, obstructing Schur's constant-row-sum test for spectral-gap bounds. That obstruction invalidates the method, not the conclusion. We present a completely self-contained mathematical exposition and standalone zero-Mathlib Lean 4.36.0 formalization (33 audited theorems, zero sorry, zero warnings, zero native_decide, zero custom axioms) together with an AST-audited zero-float exact Python/SymPy verification suite covering the full finite-volume chain from a single positive weight to a volume-uniform projected transfer-operator norm bound. The chain establishes the sharp field-uniform one-bond influence envelope tanh|J| via an exact sum-of-squares certificate, a volume-independent finite-range resolvent bound under row-sum bounds alpha < 1 without constancy, Dobrushin's comparison inequality with the attained 1/4 covariance constant and exact inductive system-size cancellation, involution invariance of heat-bath kernels from arbitrary strictly positive weights, and specialization to anisotropic Ising interactions on L x T open-boundary rectangles inside 2 tanh|beta| + 2 tanh|gamma| <= alpha < 1. The operator transport is closed completely in-paper without external black boxes: an elementary dyadic Cauchy-Schwarz log-convexity proof gives the exact quantitative bound ||M_perp||_op <= r (m = -log r explicitly, without spectral positivity M >= 0 or Banach-Steinhaus), which composes with an explicit four-term Perron-boundary tilt identity and currying bijection to yield ||M_{L,perp}||_op <= alpha = exp(-m) uniformly for every extent L >= 1 with m = -log alpha. Spectral-ratio diagnostics up to L = 14 compared against the exact Onsager-Kaufman asymptote r_OK(inf) = min(1, tanh|beta| exp(2|gamma|)) confirm that switching on gamma > 0 does not destroy the uniform spectral gap inside the disordered phase. The underlying Dobrushin and transfer-matrix mathematics is classical; no infinite-volume state, thermodynamic limit, sharp critical curve, or consequence for Yang-Mills theory is claimed.

## Full Text

--- Page 1 ---
The Row Sums Were the Method, Not the Theorem:
A Self-Contained Machine-Checked Chain from a
Positive Weight
to a Volume-Uniform Transfer-Operator Gap
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 6, 2026
Canonical AIRR record: ARR-2026-3BQ8ENXN868SKV43 (v2)
Standalone MIT verification repository:
github.com/lluiseriksson/row-sums-method-not-theorem-v2 (v1.0.1)
Abstract
When a decoupled two-dimensional spatial transfer kernel is perturbed by a spatial
Ising coupling γ ̸= 0, its row sums cease to be constant, obstructing Schur’s constant-
row-sum test for spectral-gap bounds. That obstruction invalidates the method, not the
conclusion. We present a completely self-contained mathematical exposition and standalone
zero-Mathlib Lean 4.36.0 formalization (33 audited theorems, zero sorry, zero warnings,
zero native_decide, zero custom axioms) together with an AST-audited zero-float exact
Python/SymPy verification suite covering the full finite-volume chain from a single positive
weight to a volume-uniform projected transfer-operator norm bound.
The chain comprises: (1) the sharp field-uniform one-bond influence envelope tanh |J|
via an exact sum-of-squares certificate in positive-exponential coordinates; (2) a volume-
independent finite-range resolvent bound ∑ k<N(Ck)ij ≤αd(i,j)/(1 −α) requiring only row-
sum bounds ∑ jCij ≤α< 1 without constancy; (3) Dobrushin’s finite-horizon comparison
estimate with the attained 1 4 covariance constant, proved via signed-mass oscillation
bounds and an exact inductive system-size cancellation (1/m) ∑ k<N Qk m ≤∑ k<N(C⊤)k;
(4) construction of normalized Gibbs probability measures and heat-bath kernels from
arbitrary strictly positive finite weights, proving invariance by an explicit involution;
(5) specialization to anisotropic Ising interactions on L×T open-boundary rectangles,
establishing volume-uniform exponential correlation decay for all observables whenever
2 tanh |β| + 2 tanh |γ|≤α< 1; and (6) a completely self-contained finite-horizon operator
transport closing the bridge without external operator-theory black boxes. In particular, an
elementary dyadic Cauchy–Schwarz log-convexity argument yields the exact quantitative
bound ∥M⊥∥op ≤r (hence ≤e−m with m = − log r explicitly, requiring neither spectral
positivity M ≥ 0 nor Banach–Steinhaus), which composes with an explicit four-term Perron-
boundary tilt identity and currying bijection to yield ∥ML,⊥∥op ≤α = e−m uniformly for
every extent L≥ 1 with m = − log α.
Spectral-ratio diagnostics up to L = 14 compared directly against the exact Onsager–
Kaufman infinite-width asymptote rOK(∞) = min(1, tanh |β|e2|γ|) confirm that switching
on γ > 0 does not destroy the uniform spectral gap inside the disordered phase. The
underlying Dobrushin and transfer-matrix mathematics is classical; no infinite-volume
Gibbs state, thermodynamic limit, sharp critical curve, or consequence for Yang–Mills
theory is claimed.
1
AIRR.SCIENCE  ·  ARR-2026-3BQ8ENXN868SKV43 v2  [Mathematical Physics]  6 Dec 2026

--- Page 2 ---
1 Scope, Claims, and Revision Summary
This work resolves a concrete methodological confusion in finite-volume transfer-matrix analysis
and provides a fully self-contained, independently checkable formalization of the finite-lattice
Dobrushin-to-transfer-gap pipeline.
Claimed (proved in full herein; rational/combinatorial cores machine-checked in
Lean 4.36.0). Theorems 3.1, 3.3, 3.4, 4.3, 5.2, 5.5, 5.7, 5.8, 6.2, 6.3, 6.5, and 6.6, together
with Propositions 2.1–2.2, 3.5, 4.4, 5.3, 5.6, 5.9, and 6.4, and Lemmas 4.1–4.2. Every theorem,
proposition, and lemma is proved in full in this manuscript with all hypotheses stated explicitly.
The algebraic and combinatorial core of the chain (in exact rational arithmetic Rat and
positive-exponential coordinates u = eh,v = e|J|) is formally verified across six standalone
zero-Mathlib Lean 4.36.0 modules audited by AuditAxioms.lean (33 audited theorems, strictly
standard axioms propext, Classical.choice, Quot.sound); real-analytic bridges (N →∞
limits, exp/√·/log, and Rayleigh-quotient Perron existence), together with Proposition 2.1,
Lemma 4.1’s transport split, and Theorem 5.7’s star specialization, are proved in prose and
cross-checked in the AST-audited zero-float Python/SymPy suite.
Claimed (numerical diagnostics). Section 7 reports floating-point spectral ratios r(L) =
|λ1(L)|/|λ0(L)| for L = 2,..., 14 across ten parameter cells, computed by dense symmetric
eigendecomposition (L≤ 8) and exact Kronecker-factored matrix-free Lanczos (L = 9,..., 14,
cross-checked against dense eigendecomposition at L = 8 to < 10−12), directly compared
against the exact Onsager–Kaufman asymptote rOK(∞) and the certified Dobrushin bound
α. These diagnostics are numerical evidence rather than proofs and are nowhere used in any
theorem proof.
Explicitly not claimed. No new mathematical theorem beyond classical Dobrushin unique-
ness [1, 2, 15] and finite-dimensional transfer-matrix algebra is claimed. No infinite-volume
Gibbs state, thermodynamic limit, Dobrushin–Lanford–Ruelle (DLR) uniqueness, or boundary-
condition independence is constructed here (for a separate quasi-local C∗-state construction,
see [5]). The coupling window 2 tanh |β| + 2 tanh |γ| < 1 is sufficient, not sharp, and sits
well inside Onsager’s exact disordered region sinh(2|β|) sinh(2|γ|) < 1. No consequence for
four-dimensional Yang–Mills theory or its mass gap is stated, suggested, or implied.
Summary of improvements in v2. Relative to v1 of ARR-2026-3BQ8ENXN868SKV43, this
revision: (i) supplies complete, self-contained written proofs of every result in Sections 2 and 6,
eliminating all external repository dependencies (including the external TransferGap.lean
Banach–Steinhaus black box); (ii) replaces the existential gap statement in Theorem 6.3
with an elementary dyadic Cauchy–Schwarz proof yielding the exact quantitative bound
∥M⊥∥op ≤r (hence m = − log r directly, closing the quantifier discrepancy with Theorem 6.6);
(iii) eliminates the normalized-versus-unnormalized terminology collision on Gibbs weights,
prints the general-observable bound explicitly in Theorem 5.8, supplies the explicit four-term
covariance expansion and λ> 0 hypothesis in Theorem 6.5, and treats empty versus nonempty
index types explicitly in Theorem 4.3; (iv) replaces floating-point Aitken extrapolation at
L≤ 12 with exact Onsager–Kaufman comparison up to L = 14 and two vector figures; and
(v) packages a standalone, zero-Mathlib Lean 4.36.0 and AST-audited zero-float Python/SymPy
release with complete SHA-256 provenance.
2

--- Page 3 ---
2 Setting: The Transfer Kernel and the Row-Sum Obstruction
Fix an integer spatial extent L ≥ 1 and let the single-slice configuration space be SL :=
{−1, +1}L (cardinality 2L). For real couplings β,γ ∈ R, define the single-site time-bond factor
bβ(s,s′) := eβss′ =
{
e+β if s = s′,
e−β if s̸= s′, (s,s′∈{−1, +1}), (1)
the factorized time-bond transfer kernel
Kβ(σ,τ) :=
L−1∏
j=0
bβ(σj,τj) = exp

β
L−1∑
j=0
σjτj

, (2)
and the open-chain spatial slice weight
wγ(σ) := exp

γ
L−2∑
j=0
σjσj+1

, (3)
with the empty sum interpreted as 0 (so wγ ≡ 1 when L = 1). Both Kβ and wγ are strictly
positive everywhere. Writing Wγ := diag(wγ(σ))σ∈SL, the symmetrized coupled transfer kernel
is the real symmetric, entrywise strictly positive 2L × 2L matrix
TL(σ,τ) :=
√
wγ(σ) Kβ(σ,τ)
√
wγ(τ), TL = W 1/2 γ KβW 1/2 γ . (4)
Let|λ0(L)|≥|λ1(L)|≥···≥|λ2L−1(L)|be the eigenvalue moduli of TL (with Perron eigenvalue
λ0(L) > 0), and define the spectral ratio
r(L) := |λ1(L)| λ0(L) . (5)
Proposition 2.1 (Decoupled spectral ratio). At γ = 0, for every β ∈ R and every extent
L≥ 1,
r(L) = tanh |β|.
In particular, r(L) = tanh β for all β ≥ 0, uniformly in L.
Proof. At γ = 0, W0 = I and TL = Kβ = B⊗L β is the L-fold Kronecker power of the 2 × 2
symmetric matrix
Bβ =
(
eβ e−β
e−β eβ
)
.
The eigenvectors of Bβ are (1, 1)⊤ with eigenvalue eβ + e−β = 2 cosh β > 0 and (1,−1)⊤
with eigenvalue eβ − e−β = 2 sinh β. Consequently, the eigenvalues of Kβ = B⊗L β are
(2 cosh β)L−k(2 sinh β)k for k = 0, 1,...,L (with multiplicity (L k ) ). Since | sinh β|< cosh β, the
largest eigenvalue modulus is λ0(L) = (2 cosh β)L (k = 0) and the second largest is |λ1(L)| =
(2 cosh β)L−1(2 sinh |β|) (k = 1). Dividing gives r(L) = sinh |β|/ cosh β = tanh |β|.
Notice that Kβ has constant row sums equal to (2 cosh β)L, so the constant vector 1 is its
Perron eigenvector and Schur’s test [13] applies directly on 1⊥. The moment γ ̸= 0, row-sum
constancy fails immediately:
3

--- Page 4 ---
Proposition 2.2 (Row-sum non-constancy at γ ̸= 0; algebraic core machine-checked). For
L = 2 and arbitrary β,γ ∈ R, the row sums R(σ) := ∑ τ∈S2 T2(σ,τ) of the symmetrized kernel
T2 = W 1/2 γ KβW 1/2 γ satisfy
R(+, +) −R(+,−) = 4 cosh(2β) sinh(γ). (6)
In particular, R(+, +) ̸= R(+,−) for every γ ̸= 0 and every β ∈ R. Likewise, for the right-
weighted kernel KβWγ, the row-sum difference is 8 sinh2(β) sinh(γ), which is nonzero whenever
β ̸= 0 and γ ̸= 0.
Proof. On S2 = {(+, +), (+,−), (−, +), (−,−)}, wγ(±,±) = eγ and wγ(±,∓) = e−γ. Direct
summation yields
R(+, +) = eγ/2( e2βeγ/2 + e0e−γ/2 + e0e−γ/2 + e−2βeγ/2) = 2 cosh(2β) eγ + 2,
R(+,−) = e−γ/2( e0eγ/2 + e2βe−γ/2 + e−2βe−γ/2 + e0eγ/2) = 2 cosh(2β) e−γ + 2.
Subtracting gives R(+, +) −R(+,−) = 2 cosh(2β)(eγ −e−γ) = 4 cosh(2β) sinh(γ). Since
cosh(2β) ≥ 1 > 0, this vanishes if and only if γ = 0. In positive-exponential coordinates
b = eβ > 0, g = eγ > 0, the identity reads (g−g−1)(b2 + b−2) ̸= 0 for g ̸= 1, which is
machine-checked as coupled_rowSums_not_constant in OneBondEnvelope.lean. For KβWγ,
Rasym(+, +) = 2 cosh(2β)eγ + 2e−γ and Rasym(+,−) = 2eγ + 2 cosh(2β)e−γ, whose difference
is 2(cosh 2β− 1)(eγ −e−γ) = 8 sinh2(β) sinh(γ).
Proposition 2.2 obstructs Schur’s constant-row-sum test on 1⊥: the constant vector is no
longer an eigenvector of TL when γ ̸= 0. It says nothing about whether r(L) stays uniformly
bounded away from 1 as L→∞. The rest of this paper replaces constant-row-sum Schur tests
with Dobrushin’s finite-volume uniqueness chain, which requires only an upper bound α< 1
on row sums of an interdependence matrix—never row-sum constancy.
3 One-Bond Envelope, Interdependence Matrix, and Volume-
Free Resolvent
3.1 The sharp field-uniform one-bond influence envelope
For a two-state Ising spin σi ∈{−1, +1} subject to local field h∈ R, the conditional probability
of σi = +1 is
p+(h) := eh eh + e−h = 1 + tanh h 2 .
Flipping a single neighbour across a bond of strength J ≥ 0 shifts the local field from h to
h− 2J, changing the conditional distribution by total variation distance
tv(h,h− 2J) := |p+(h) −p+(h− 2J)| = tanh h− tanh(h− 2J) 2 .
Theorem3.1 (Sharpfield-uniformone-bondinfluenceenvelope; algebraiccoremachine-checked).
For every h∈ R and every J ≥ 0,
0 ≤ tv(h,h− 2J) ≤ tanh J < 1, (7)
and equality tv(h,h− 2J) = tanh J holds if and only if h = J (when J > 0). Thus tanh J is
the least field-uniform upper bound over h∈ R.
4

--- Page 5 ---
Proof. Set u := eh > 0 and v := eJ ≥ 1. Then p+(h) = u2 u2+1 , p+(h− 2J) = (u/v2)2 (u/v2)2+1 = u2 u2+v4 ,
and tanh J = v2−1 v2+1 . Since v4 ≥ 1, p+(h) ≥ p+(h− 2J), giving nonnegativity. Clearing the
strictly positive common denominator (u2 +1)(u2 +v4)(v2 +1), the difference tanh J−tv(h,h−
2J) has numerator
(v2 − 1)(u2 + 1)(u2 + v4) − ( u2(u2 + v4) −u2(u2 + 1) ) (v2 + 1) = (v2 − 1)(u2 −v2)2 ≥ 0. (8)
This vanishes if and only if v = 1 (J = 0) or u = v (h = J). Finally, 1 − tanh J = 2 v2+1 > 0. In
OneBondEnvelope.lean, this exact sum-of-squares proof is formalized as tvFieldExp_nonneg,
tvFieldExp_le, tvFieldExp_attained, and tanhExp_lt_one.
Remark 3.2 (Envelope majorant versus intrinsic Dobrushin coefficient). Theorem 3.1 takes
the supremum over all h ∈ R. In a concrete finite-lattice model with fixed couplings, the
local fields reachable at site i form a discrete set that need not contain h = Jij; hence the
intrinsic Dobrushin coefficient cij of Section 5 may satisfy cij < tanh |Jij| strictly on multi-bond
graphs, while Proposition 5.6 shows that equality holds on the single-bond system. Either way,
tanh |Jij| is an unconditional entrywise interdependence majorant.
3.2 The envelope matrix and volume-free resolvent bound
Theorem 3.3 (Envelope matrix and local-cover row sums; rational core machine-checked). Let
ι be a finite index set, J : ι×ι→ R a bond function, and d : ι×ι→ N any function. Define
Cij :=
{
tanh |Jij| if i̸= j and d(i,j) ≤ 1,
0 otherwise.
Then Cij ≥ 0, Cii = 0, and Cij = 0 whenever d(i,j) > 1. Moreover, if at every i ∈ ι the
nonzero entries {j : Cij > 0} are covered by a subset whose weights tanh |Jij| sum to at most
α, then ∑ j∈ιCij ≤α for all i∈ι independently of |ι|. In particular, at any site i whose only
nonzero couplings Jij with j ̸= i and d(i,j) ≤ 1 consist of at most two bonds of strength |β|
and at most two bonds of strength |γ|,
∑
j∈ι
Cij ≤ 2 tanh |β| + 2 tanh |γ|,
with equality at an interior site carrying exactly two β-bonds and two γ-bonds (and no other
range-one couplings).
Proof. Entrywise nonnegativity, vanishing diagonal, and range-one support hold by definition.
Summing nonnegative entries over a superset increases the sum, yielding the local-cover
bound without reference to |ι|. Formalized in ResolventBound.lean (envMatrix_nonneg,
envMatrix_diag_zero, envMatrix_support, and rectEnv_rowSum_le).
Theorem 3.4 (Volume-independent resolvent bound without row-sum constancy; finite-N
rational core machine-checked). Let ι be a finite index set, let d : ι×ι→ N satisfy
d(i,i) = 0 and d(i,k) ≤d(i,j) + d(j,k) (∀i,j,k∈ι), (9)
and let C : ι×ι→ R satisfy:
(i) Cij ≥ 0 for all i,j ∈ι;
(ii) Cij = 0 whenever d(i,j) > 1;
(iii) ∑ j∈ιCij ≤α for all i∈ι, with 0 ≤α< 1.
5

--- Page 6 ---
(Note that neither symmetry of d nor constancy of the row sums of C is assumed.) Then for
all i,j ∈ι and every integer N ≥ 0,
N−1∑
k=0
(Ck)ij ≤ αd(i,j) 1 −α, (10)
and hence the convergent Neumann series satisfies ∑∞ k=0(Ck)ij ≤ αd(i,j)/(1 −α), with no
dependence on |ι|.
Proof. We establish three facts by induction on k∈ N:
1. Nonnegativity: (C0)ij = δij ≥ 0, and (Ck+1)ij = ∑ r(Ck)irCrj ≥ 0.
2. Row-sum contraction: ∑ j(C0)ij = 1 = α0, and by exchanging finite sums,
∑
j
(Ck+1)ij = ∑
r
(Ck)ir ∑
j
Crj ≤α
∑
r
(Ck)ir ≤αk+1.
Because every entry is nonnegative, (Ck)ij ≤∑ r(Ck)ir ≤αk.
3. Finite-range support: If k<d(i,j) then (Ck)ij = 0. For k = 0, d(i,j) > 0 implies i̸= j by
d(i,i) = 0, so (C0)ij = 0. For k + 1 <d(i,j) and any r∈ι, either d(r,j) > 1 (so Crj = 0)
or d(r,j) ≤ 1, in which case the triangle inequality gives d(i,r) ≥d(i,j) −d(r,j) >k, so
(Ck)ir = 0 by induction.
Combining these three facts, every term with k < d(i,j) vanishes while every term with
k≥d(i,j) is bounded by αk = αd(i,j)αk−d(i,j), so
N−1∑
k=0
(Ck)ij ≤αd(i,j)
max(0,N−d(i,j))−1∑
m=0
αm ≤ αd(i,j)
1 −α.
Passing N →∞ gives the full series bound. Formalized as resolvent_partialSum_le in
ResolventBound.lean.
Proposition 3.5 (Non-vacuity witness; machine-checked). On the three-point chain ι =
{0, 1, 2} with graph distance d(i,j) = |i−j| and Cij = 1 4 for d(i,j) ≤ 1 (0 otherwise),
hypotheses (i)–(iii) of Theorem 3.4 hold with α = 3 4 < 1, row sums are unequal ( 1 2 , 3 4 , 1 2 ), C ̸= 0,
d(0, 2) = 2, and (10) yields ∑ k<N(Ck)02 ≤ 9 4 for every N. Formalized as chain3_witness.
Corollary 3.6 (Envelope-to-resolvent composition; machine-checked). Under (9), if the
envelope matrix C of Theorem 3.3 satisfies ∑ j Cij ≤α< 1 for all i∈ι, then (10) holds for C
(dobrushin_resolvent_bound).
4 Dobrushin’s Comparison Estimate
Let ι be a finite index set and S a finite nonempty state space, so the configuration space Sι is
finite and nonempty. For f : Sι → R and i∈ι, define the single-coordinate oscillation
δi(f) := max
{
|f(η) −f(η′)| : η,η′∈Sι agree off i } ,
and write ηi→s for the configuration equal to η off i and equal to s∈S at i. A local single-site
kernel is a family {pi(η,·)}i∈ι of probability weights on S such that pi(η,s) does not depend
on ηi; it acts on observables via
(Eif)(η) :=
∑
s∈S
pi(η,s) f(ηi→s).
6

--- Page 7 ---
A nonnegative matrix C : ι×ι→ R dominates the influence of p if, for all i̸= k,
‖‖pi(η,·) −pi(η′,·) ‖‖ TV := 1 2 ∑ s∈S ⏐⏐pi(η,s) −pi(η′,s) ⏐⏐≤Cik whenever η,η′ agree off k. (11)
Orientation convention: the first index i of Cik is the site being conditioned; the second index k
is the site whose spin moved. On an asymmetric 3-site cell with eight distinct rational weights
(src/verify_zero_float.py), this orientation satisfies Lemma 4.1 across all 256 Boolean
observables with 0 violations, whereas the transposed convention Cki fails with 24 violations.
Lemma 4.1 (Single-site oscillation transport). Let p be a local single-site kernel dominated by
C in the sense of (11). Then for every observable f : Sι → R and all i,k∈ι:
δi(Eif) = 0, δk(Eif) ≤δk(f) + Cikδi(f) (k̸= i).
If additionally Cii = 0, the two clauses combine into the single vector inequality δ(Eif) ≤
δ(f) −δi(f)ei + δi(f)C⊤ei, where ei is the i-th standard basis vector.
Proof. Locality implies (Eif)(η) does not depend on ηi, so δi(Eif) = 0. For k ̸= i and
configurations η,η′ agreeing off k, add and subtract ∑ spi(η,s)f((η′)i→s):
(Eif)(η) − (Eif)(η′) = ∑
s∈S
pi(η,s)
(
f(ηi→s) −f((η′)i→s) )
/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
transport term
+
∑
s∈S
(
pi(η,s) −pi(η′,s) ) f((η′)i→s)
/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
kernel-variation term
.
Because k ̸= i, ηi→s and (η′)i→s still agree off k, so |f(ηi→s) −f((η′)i→s)| ≤ δk(f), and
the transport term has modulus at most δk(f). For the kernel-variation term, the signed
weights as := pi(η,s) −pi(η′,s) sum to 0, while the section s↦→f((η′)i→s) lies in an interval
[mi,Mi] with Mi −mi ≤δi(f). Subtracting the midpoint ¯m = (mi + Mi)/2 does not change∑
sasf((η′)i→s) and gives
⏐⏐⏐⏐⏐ ∑ s∈S as ( f((η′)i→s) − ¯m ) ⏐⏐⏐⏐⏐≤ 1 2 (∑ s∈S |as| ) (Mi−mi) = ∥pi(η,·)−pi(η′,·)∥TV (Mi−mi) ≤Cikδi(f).
Summing both bounds and taking the maximum over η,η′ agreeing off k completes the proof.
Thezero-sumsigned-massinequalityisformalizedas signedMass_le in DobrushinComparison.lean.
Lemma 4.2 (Discrete Grüss quarter bound without Cauchy–Schwarz; machine-checked). Let p
be a probability weight on a finite nonempty set X, and let f,g : X → R satisfy m1 ≤f(x) ≤M1
and m2 ≤g(x) ≤M2 for all x∈X. Then
⏐⏐Ep[fg] − Ep[f] Ep[g] ⏐⏐≤ 1 4(M1 −m1)(M2 −m2), (12)
and the constant 1 4 is attained on a fair two-point distribution.
Proof. Let ¯f = Ep[f] ∈ [m1,M1] and ax := p(x)(f(x) − ¯f). Since ∑ xax = 0, the signed-mass
bound gives
| Covp(f,g)| =
⏐⏐⏐⏐⏐ ∑ x axg(x) ⏐⏐⏐⏐⏐≤ 1 2 (∑ x p(x)|f(x) − ¯f| ) (M2 −m2).
SplitthemeanabsolutedeviationintoS+ := ∑ f(x)≥ ¯f p(x)(f(x)− ¯f) andS− := ∑ f(x)< ¯f p(x)( ¯f−
f(x)), and let T := ∑ f(x)≥ ¯f p(x) ∈ [0, 1]. Centering gives S+ = S−, so ∑ xp(x)|f(x)− ¯f| = 2S+.
7

--- Page 8 ---
Moreover, S+ ≤ (M1 − ¯f)T and S−≤ ( ¯f −m1)(1 −T ). Multiplying the first inequality by
( ¯f −m1) ≥ 0 and the second by (M1 − ¯f) ≥ 0 and adding yields
S+(M1 −m1) ≤ (M1 − ¯f)( ¯f −m1) ≤ (M1 −m1)2 4 ,
whence 2S+ ≤ (M1 − m1)/2 (trivially also if M1 = m1). Substituting gives (12). On
X = {0, 1} with p(0) = p(1) = 1 2 and f(x) = g(x) = x, Covp(f,f) = 1 4 while (M1 −
m1)(M2 −m2) = 1. Formalized as discrete_gruss_quarter and gruss_quarter_attained
in DobrushinComparison.lean (cf. [7, 12]).
Theorem 4.3 (Dobrushin’s comparison estimate; machine-checked core). Let ι be a finite
index set, S a finite nonempty state space, and µ a probability measure on Sι that is invariant
under every single-site conditional expectation Ei of a local kernel p (i.e., Eµ[EiF ] = Eµ[F ]
for all F : Sι → R and i∈ι). Let C : ι×ι→ R dominate the influence of p with Cii = 0 and∑
k∈ιCik ≤α< 1 for all i∈ι (0 ≤α< 1). Then for all observables f,g : Sι → R,
| Covµ(f,g)|≤ 1 4 ∑ i,j∈ι δi(f) (∞∑ n=0 (Cn)ij ) δj(g). (13)
If moreover d : ι×ι→ N satisfies (9) and Cik = 0 whenever d(i,k) > 1, then
| Covµ(f,g)|≤ 1 4(1 −α) ∑ i,j∈ι δi(f) αd(i,j) δj(g), (14)
and for single-site observables f depending only on i0 and g depending only on j0,
| Covµ(f,g)|≤ δi0 (f) δj0 (g) 4(1 −α) αd(i0,j0). (15)
Proof. Base case (ι = ∅). When ι = ∅, Sι is a singleton, so every observable is constant,
Covµ(f,g) = 0, and the right-hand side is an empty sum equal to 0; hence (13)–(14) hold
trivially as 0 ≤ 0.
Nonempty case (m := |ι|≥ 1). Define the random-scan operator P := 1 m ∑ i∈ιEi. By
invariance of µ under each Ei, Eµ[PF ] = Eµ[F ] for all F, so Covµ(f,g) telescopes over N ≥ 1
steps as
Covµ(f,g) =
N−1∑
n=0
(
Covµ(Pnf,g) − Covµ(Pn+1f,g) ) + Covµ(PNf,g).
Set hn := Pnf. Each increment equals Eµ[g(hn −Phn)] = 1 m ∑ i∈ι Eµ[g(hn −Eihn)]. Using
invariance under Ei and the fact that Eihn does not depend on coordinate i,
Eµ[g(hn −Eihn)] = Eµ
[
Ei(ghn) − (Eig)(Eihn)
]
= Eµ
[
Covpi(·)(g,hn)
]
.
Applying Lemma 4.2 pointwise on each i-fiber gives |Eµ[g(hn −Eihn)]|≤ 1 4 δi(g)δi(hn), hence
| Covµ(Pnf,g) − Covµ(Pn+1f,g)|≤ 1 4m ∑ i∈ι δi(g) δi(Pnf).
By Lemma 4.1 and averaging over i∈ι, the oscillation vector δ(Ph) satisfies the coordinatewise
inequality δ(Ph) ≤Qmδ(h), where
Qm :=
(
1 − 1 m ) I + 1 mC⊤
is entrywise nonnegative. By induction on n, δ(Pnf) ≤Qn mδ(f) coordinatewise. Two exact
finite-horizon facts follow (both machine-checked in DobrushinComparison.lean):
8

--- Page 9 ---
1. ℓ1-contraction of the remainder (scanMat_l1_contraction): every column sum of Qm
is at most 1 − 1−α m ∈ [0, 1), so ∑ iδi(PNf) ≤ ( 1 − 1−α m )N ∑ iδi(f). Define the global
oscillation osc(F ) := maxη,η′∈Sι |F (η) −F (η′)|. Changing coordinates one site at a
time along any path from η to η′ yields osc(F ) ≤ ∑ i∈ιδi(F ), so Lemma 4.2 gives
| Covµ(PNf,g)|≤ 1 4 osc(g) osc(PNf) ≤ 1 4 osc(g) ∑ iδi(PNf), which vanishes geometri-
cally as N →∞.
2. Exact finite-N cancellation of m (scan_resolvent_cancel_m): let SN := ∑N−1 n=0 Qn m and
RN := ∑N−1 n=0 (C⊤)n. We prove by induction on N that 1 mSN ≤RN entrywise for every
N ≥ 0. For N = 0, 0 ≤ 0. For N +1, using SN+1 = I +QmSN = I +(1− 1 m)SN + 1 mC⊤SN,
RN+1 = I + C⊤RN ≥RN, and the induction hypothesis 1 mSN ≤RN:
1
mSN+1 = 1 mI+ ( 1 − 1 m )( 1 mSN ) + 1 mC⊤ ( 1 mSN ) ≤ 1 mI+ ( 1 − 1 m ) RN+1+ 1 mC⊤RN = RN+1.
Note that without any metric d, row-sum contraction (Step 2 of Theorem 3.4) already gives
0 ≤ (Cn)ij ≤ αn, so the Neumann series ∑∞ n=0(Cn)ij ≤ (1 −α)−1 converges absolutely.
Substituting into the telescoping sum yields, for every N ≥ 1,
| Covµ(f,g)|≤ 1 4 ∑ i,j∈ι δi(g) (N−1∑ n=0 ((C⊤)n)ij ) δj(f) + 1 4 osc(g) ( 1 − 1 −α m )N ∑ i∈ι δi(f).
Since ((C⊤)n)ij = (Cn)ji (resolventSum_transpose), relabeling (i,j) ↔ (j,i) and letting
N →∞ gives (13). Composing with Theorem 3.4 yields (14) and (15).
Proposition 4.4 (Non-vacuity and attainment at 1 4 ; machine-checked). On |ι| = 1, S = {0, 1},
uniform µ, fair kernel p(η,s) = 1 2 , C = 0, α = 0, d≡ 0, every hypothesis of Theorem 4.3 holds
and the indicator observable attains | Covµ(f,f)| = 1 4 against the bound 1 4 .
5 From a Strictly Positive Weight to the Anisotropic Rectangle
Family
To prevent any ambiguity between unnormalized Boltzmann factors and normalized probability
distributions, we reserve w (orW) strictly for unnormalized weights andµstrictly for normalized
probability measures.
Definition 5.1 (Gibbs probability measure, heat-bath kernel, and intrinsic matrix). Let ι be
a finite index set, S a finite nonempty state space, and w : Sι → (0,∞) an arbitrary strictly
positive unnormalized weight on Sι, with partition function Z(w) := ∑ η∈Sι w(η) > 0.
1. Its Gibbs probability measure is µw(η) := w(η)/Z(w).
2. Its heat-bath kernel at site i∈ι is
pw i (η,s) := w(ηi→s)∑
t∈Sw(ηi→t), (Ew i F )(η) := ∑ s∈S pw i (η,s) F (ηi→s).
3. Its intrinsic Dobrushin matrix is
cw ik := max { ∥pw i (η,·) −pw i (η′,·)∥TV : η,η′∈Sι agree off k } .
Theorem 5.2 (Instantiation at an arbitrary strictly positive weight; rational core ma-
chine-checked). For every strictly positive weight w : Sι → (0,∞):
9

--- Page 10 ---
1. µw is a probability measure on Sι, and pw is nonnegative, normalized (∑ s∈Spw i (η,s) = 1),
and local (pw i (ηi→r,s) = pw i (η,s)).
2. µw is invariant under every Ew i : Eµw[Ew i F ] = Eµw[F ] for all F : Sι → R and i∈ι.
3. cw ii = 0 for all i∈ι, and cw dominates the influence of pw.
Consequently, if ∑ k∈ιcw ik ≤ α < 1 for all i ∈ ι, then (13) holds for µw with C = cw. If
moreover d : ι×ι → N satisfies (9) (d(i,i) = 0 and the triangle inequality) and cw ik = 0
whenever d(i,k) > 1, then (14) and (15) hold for µw.
Proof. Locality and normalization follow immediately because ∑ tw(ηi→t) > 0 depends only
on η off i (heatBath_local, heatBath_sum_one in GibbsAndIsing.lean). For invariance
(heatBath_invariance), reindex the finite double sum ∑ (η,s)∈Sι×Sw(η)pw i (η,s)F (ηi→s) by
the involution
τi(η,s) := (ηi→s,ηi), τi ◦τi = id.
Along each i-fiber, the local denominator Zi(η) := ∑ t∈Sw(ηi→t) is unchanged by τi, so
∑
η,s
w(η)w(ηi→s) Zi(η) F (ηi→s) = ∑ η,s w(ηi→s) w(η) Zi(ηi→s)F (η) = ∑ η w(η)F (η) ∑ s∈S pw i (η,s) = ∑ η w(η)F (η).
Dividing by Z(w) yields Eµw[Ew i F ] = Eµw[F ]. Finally, cw ii = 0 follows directly from locality,
and domination holds by definition of the maximum; applying Theorem 4.3 completes the
proof.
Proposition 5.3 (Non-vacuity; machine-checked). For the uniform weight w ≡ 1 on |ι| =
1,|S| = 2, µw recovers Proposition 4.4 with exact attainment at 1 4 .
Definition 5.4 (Ising weight). Let J : ι×ι→ R be symmetric (Jab = Jba) with zero diagonal
(Jaa = 0). For σ∈{−1, +1}ι, the Ising unnormalized weight is
wJ(σ) := exp

1
2
∑
a,b∈ι
Jabσaσb

,
and the local field at site i is hi(σ) := ∑ k∈ιJikσk.
Theorem 5.5 (Ising instantiation; rational core machine-checked). For every symmetric
zero-diagonal coupling J : ι×ι→ R:
1. The heat-bath conditional at site i is pwJ i (σ, +1) = 1+tanh hi(σ) 2 .
2. The intrinsic Dobrushin matrix satisfies cwJ ik ≤ tanh |Jik| for all i,k ∈ ι (and vanishes
wherever Jik = 0).
3. If ∑ k∈ι tanh |Jik|≤α< 1 for all i∈ι, then Theorem 4.3 holds for µwJ with majorant
Cik = tanh |Jik|; if in addition d : ι×ι → N satisfies (9) (d(i,i) = 0 and the triangle
inequality) and Jik = 0 whenever d(i,k) > 1, then (14) and (15) hold for µwJ with the
same α.
Proof. Splitting the quadratic energy 1 2 ∑ a,bJabσaσb into terms with a,b ̸= i, the diagonal
term Jii = 0, and the two equal cross sums (a = i and b = i, using Jia = Jai) gives
wJ(σi→s) = Bi(σ) eshi(σ) with Bi(σ) > 0 independent of s. Thus pwJ i (σ, +1) = Biehi Biehi+Bie−hi =
1+tanh hi
2 (ising_heatBath_sigmoid in GibbsAndIsing.lean). Flipping spin k ̸= i changes
hi by ±2|Jik|: if the shift is downward (hi → hi − 2|Jik|), Theorem 3.1 applies directly;
if the shift is upward (hi → hi + 2|Jik|), setting h′ := hi + 2|Jik| gives |p+(h′) −p+(h′−
2|Jik|)| ≤ tanh |Jik| by Theorem 3.1 again. Hence ∥pwJ i (σ,·) −pwJ i (σ′,·)∥TV ≤ tanh |Jik|
(ising_envelope_domination). Composing with Theorem 5.2 gives part (3).
10

--- Page 11 ---
Proposition 5.6 (One-bond attainment; algebraic core machine-checked). For two sites joined
by one bond β ∈ R, the reachable field h0(+,sβ) = |β| (with sβ := +1 if β ≥ 0 and sβ := −1
if β < 0) attains Theorem 3.1, so cwJ 01 = tanh |β| exactly (oneBond_ising_attained). Since
tanh |β|< 1 for all β ∈ R, the two-site system satisfies Dobrushin’s condition at every coupling
without any smallness restriction.
Theorem 5.7 (Star-cell instantiation). On a five-site star graph with center carrying two bonds
of strength β and two bonds of strength γ, graph distance d⋆, and 2 tanh |β| + 2 tanh |γ|< 1,
Theorem 5.5(3) holds with α = 2 tanh |β| + 2 tanh |γ| and distance d⋆.
Proof. The graph distance d⋆ satisfies (9), and the star coupling J is symmetric, zero-diagonal,
and supported on edges (d⋆ = 1). The envelope row sum at the center is 2 tanh |β|+2 tanh |γ| =
α< 1, while at each leaf it is tanh |β|≤α or tanh |γ|≤α. Applying Theorem 5.5(3) yields
both (14) and (15) on the star cell.
Theorem 5.8 (Volume-uniform decay on the L×T rectangle family; geometric core ma-
chine-checked). Fix couplings β,γ ∈ R and a constant α∈ [0, 1) satisfying
2 tanh |β| + 2 tanh |γ|≤α< 1. (16)
Then for every L≥ 1 and T ≥ 1, letting ΛL,T := {0,...,L−1}×{0,...,T−1} carry horizontal
nearest-neighbour coupling β, vertical nearest-neighbour coupling γ, open boundary conditions,
Manhattan distance d□((a,b), (c,d)) := |a−c| + |b−d|, and normalized Gibbs probability
measure µL,T, we have:
1. General observables (rect_ising_uniform_decay): for all f,g : {−1, +1}ΛL,T → R,
⏐⏐CovµL,T (f,g) ⏐⏐≤ 1 4(1 −α) ∑ p,q∈ΛL,T δp(f) αd□(p,q) δq(g). (17)
2. Single-site observables (rect_ising_uniform_two_point): if f depends only on p0 and
g depends only on q0,
⏐⏐CovµL,T (f,g) ⏐⏐≤ δp0 (f) δq0 (g) 4(1 −α) αd□(p0,q0). (18)
Proof. The Manhattan distance d□ satisfies (9) (rectDist_self, rectDist_tri), and the
rectangle coupling is symmetric, zero-diagonal, and supported on d□(p,q) = 1. At every site p =
(a,b) ∈ ΛL,T, the horizontal neighbour set injects into {a−1,a+1}and the vertical neighbour set
injects into {b− 1,b + 1}, so the envelope row sum is bounded by 2 tanh |β| + 2 tanh |γ|≤α< 1
uniformly across all p∈ ΛL,T and all (L,T ) (rectEnv_rowSum_le). Applying Theorem 5.5(3)
yields (17) and (18), with β,γ,α and the prefactor (4(1 −α))−1 fixed strictly before the
quantifiers over L and T.
Proposition 5.9 (Non-vacuity across all volumes; machine-checked). At β = γ = 0, (16)
holds with α = 0, and (18) forces CovµL,T (f,g) = 0 for all distinct sites p0 ̸= q0 at every (L,T )
(rect_zero_coupling_bound).
6 Self-Contained Transport to a Volume-Uniform Operator
Gap
We now give a completely self-contained proof of the transport from finite-horizon path-measure
decay to a volume-uniform operator norm bound on the projected transfer operator. Unlike
v1, no external operator-theory module, Banach–Steinhaus invocation, or spectral theorem is
required; every step below is proved in full and formalized in TransferTransport.lean.
11

--- Page 12 ---
6.1 Formal operator definitions and the finite band identity
Definition 6.1 (Perron data, normalized kernel, projected operator, and band covariance).
Let X be a finite nonempty set with Hilbert space ℓ2(X) equipped with inner product
⟨u,v⟩ := ∑ x∈X u(x)v(x) and norm ∥u∥2 := √ ⟨u,u⟩.
1. Raw Perron data (T,λ, Ω) consists of a real symmetric matrix T : X×X → R, a strictly
positive eigenvalue λ > 0, and a strictly positive vector Ω : X → (0,∞) satisfying
T Ω = λΩ.
2. Its normalized transfer kernel is the symmetric matrix M := λ−1T, which satisfies
MΩ = Ω.
3. Its unit vacuum vector is ˆΩ := Ω/∥Ω∥2, the orthogonal projection onto ˆΩ⊥ is (P⊥v)(x) :=
v(x) −⟨v, ˆΩ⟩ˆΩ(x), and the projected transfer operator is
M⊥ := P⊥MP⊥ = M −|ˆΩ⟩⟨ˆΩ|, (M⊥)xy = Mxy − Ω(x)Ω(y) ∥Ω∥2 2 . (19)
4. Theoperator connected correlation athorizonn∈ N is connCorr(M, ˆΩ,v,n) := ⟨P⊥v,MnP⊥v⟩.
5. For each n∈ N, the unnormalized band path weight on v : {0,...,n}→X is
Wn(v) := Ω(v0)
(n−1∏
k=0
Mvkvk+1
)
Ω(vn), (20)
withbandpartitionsumZband(n) := ∑ vWn(v), two-endpointsumBn(f,g) := ∑ vWn(v)f(v0)g(vn),
marginal mean Eband[f] :=
∑
x∈Xf(x)Ω(x)2
∥Ω∥2 2 , and band covariance
bandCov(M, Ω,f,g,n) := Bn(f,g) Zband(n) −Eband[f] Eband[g]. (21)
Note that in (19), P⊥MP⊥ = M −|ˆΩ⟩⟨ˆΩ| holds identically because M is symmetric
and M ˆΩ = ˆΩ. Moreover, M⊥ is symmetric, satisfies M⊥Ω = 0, and agrees with M on Ω⊥
(which is M-invariant by symmetry), so Mn ⊥u = Mnu for every u ∈ Ω⊥ and every n ∈ N
(matPow_projOp_on_perp).
Theorem 6.2 (Finite band identity; machine-checked without M ≥ 0). Let X be finite
nonempty, M : X×X → R symmetric, and Ω : X → (0,∞) satisfy MΩ = Ω. Then for every
n∈ N, all f,g : X → R, and every v∈ℓ2(X):
1. Bn(f,g) = ⟨fΩ,Mn(gΩ)⟩ (bandPair_eq_inner);
2. Zband(n) = ∥Ω∥2 2, independent of n (bandZ_eq_normSq);
3. bandCov(M, Ω,f,g,n) = ⟨(f−Eband[f])Ω,Mn(g−Eband[g])Ω⟩ ∥Ω∥2 2 ;
4. Setting fv(x) := v(x)/Ω(x) (well-defined since Ω > 0),
connCorr(M, ˆΩ,v,n) = ∥Ω∥2 2 · bandCov(M, Ω,fv,fv,n) (connCorr_eq_bandCov).
(22)
Nowhere is M assumed to be positive semidefinite; subdominant eigenvalues of M may be
negative.
12

--- Page 13 ---
Proof. Summing over the interior vertices v1,...,vn−1 in (20) produces (Mn)v0vn by matrix
multiplication, giving Bn(f,g) = ∑ x,yf(x)Ω(x)(Mn)xyg(y)Ω(y) = ⟨fΩ,Mn(gΩ)⟩. Taking
f = g ≡ 1 and using MnΩ = Ω yields Zband(n) = ⟨Ω, Ω⟩ = ∥Ω∥2 2. Expanding ⟨(f −
cf)Ω,Mn(g−cg)Ω⟩ with cf = Eband[f] = ⟨fΩ, Ω⟩/∥Ω∥2 2 and using MnΩ = Ω and symmetry of
Mn gives
⟨(f −cf)Ω,Mn(g−cg)Ω⟩ = ⟨fΩ,Mn(gΩ)⟩−cfcg∥Ω∥2 2 = ∥Ω∥2 2 bandCov(M, Ω,f,g,n).
Finally, for fv = v/Ω, fvΩ = v and Eband[fv] = ⟨v, Ω⟩/∥Ω∥2 2, so (fv −Eband[fv])Ω = P⊥v,
yielding (22).
6.2 Self-contained quantitative transport via dyadic Cauchy–Schwarz
Theorem 6.3 (Uniform band decay transports to an exact uniform operator bound; rational
core machine-checked). Let I index a family of finite nonempty sets Xi, symmetric matrices
Mi : Xi ×Xi → R, and strictly positive vectors Ωi : Xi → (0,∞) with MiΩi = Ωi. Suppose
there exists a single rate r∈ [0, 1) such that for every i∈I and every observable f : Xi → R,
there exists a constant Ci,f ≥ 0 (allowed to depend on i and f, but not on n) satisfying
⏐⏐bandCov(Mi, Ωi,f,f,n) ⏐⏐≤Ci,f rn (∀n∈ N). (23)
Then for every i∈I, the projected transfer operator Mi,⊥ = P⊥,iMiP⊥,i on ℓ2(Xi) satisfies
∥Mi,⊥∥op ≤r. (24)
In particular, if 0 <r< 1 then ∥Mi,⊥∥op ≤e−m for every i∈I with the explicit uniform gap
m = − log r> 0; if r = 0 then Mi,⊥ = 0.
Proof. Fix any i ∈I (drop the subscript i) and any v ∈ ℓ2(X). Let u := P⊥v ∈ Ω⊥. Since
M⊥Ω = 0 we have M⊥v = M⊥u, and by orthogonality ∥u∥2 ≤∥v∥2, so it suffices to prove
∥M⊥u∥2 2 ≤r2∥u∥2 2. If u = 0, this is trivial (0 ≤ 0). Assume ∥u∥2 > 0.
For k ∈ N, define ak := ∥Mk ⊥u∥2 2 ≥ 0. Because M⊥ is symmetric, ak = ⟨Mk ⊥u,Mk ⊥u⟩ =
⟨u,M 2k ⊥ u⟩. Applying Cauchy–Schwarz to ⟨u,M 2k ⊥ u⟩ yields the dyadic log-convexity inequality
a2 k = ⟨u,M 2k ⊥ u⟩2 ≤∥u∥2 2 ∥M 2k ⊥ u∥2 2 = a0 a2k (∀k∈ N). (25)
By induction on j ∈ N (sym_normSq_dyadic_iter), (25) implies
a2j 1 ≤a2j−1 0 a2j (∀j ∈ N) : (26)
indeed, j = 0 isa1 ≤a1, andsquaringthej-thstepgivesa2j+1 1 ≤a2j+1−2 0 a2 2j ≤a2j+1−2 0 (a0a2j+1 ) =
a2j+1−1 0 a2j+1 .
On the other hand, since u ∈ Ω⊥, M 2k ⊥ u = M 2ku and P⊥u = u. Setting fu := u/Ω,
Theorem 6.2(4) and (23) at the even horizon 2k give
ak = ⟨u,M 2ku⟩ = ∥Ω∥2 2 bandCov(M, Ω,fu,fu, 2k) ≤∥Ω∥2 2 Cfu (r2)k (∀k∈ N). (27)
If r = 0, taking k = 1 in (27) immediately forces a1 = 0, so ∥M⊥u∥2 = 0. If r> 0, suppose for
contradiction that a1 >r2a0, and set x := a1 r2a0 > 1. Combining (26) with (27) at k = 2j yields
x2j = a2j 1
a2j 0 (r2)2j ≤∥Ω∥2 2 Cfu a0 (∀j ∈ N).
Since x> 1 and 2j ≥j, this bounds xj ≤∥Ω∥2 2Cfu/a0 for all j ∈ N, contradicting Bernoulli’s
inequality xj = (1+(x−1))j ≥ 1+j(x−1) →∞ (not_pow_bounded_of_gt_one). Hence a1 ≤
r2a0, i.e., ∥M⊥v∥2 ≤r∥v∥2 for all v∈ℓ2(X). Formalized as abstract_uniform_gap_exact in
TransferTransport.lean.
13

--- Page 14 ---
Proposition 6.4 (Non-vacuity of Theorem 6.3; machine-checked). For every r∈ (0, 1), the 2×2
symmetric kernel Mr = 1 2 ( 1+r 1−r 1−r 1+r ) with Ω = (1, 1) satisfies MrΩ = Ω, bandCov(Mr, Ω,f,f,n) = (f(0)−f(1)
2
)2rn, and on the fluctuation vector v = (1,−1) we have Mr,⊥v = rv ̸= 0, so
∥Mr,⊥∥op = r attains (24) with a nonzero fluctuation sector (wKernel_fluctuation_ne).
6.3 The Perron-boundary tilt layer
Consider a strictly positive slice weight w : X → (0,∞), a symmetric strictly positive time-bond
kernel K : X×X → (0,∞), and the symmetrized transfer kernel Txy :=
√
w(x) K(x,y)
√
w(y).
Define the unnormalized free strip weight on paths v : {0,...,n}→X by
W free n (v) :=
( n∏
t=0
w(vt)
)(n−1∏
t=0
K(vt,vt+1)
)
> 0, (28)
with partition function Zfree n := ∑ vW free n (v) > 0, normalized free strip probability measure
µfree n (v) := W free n (v)/Zfree n , free two-endpoint path sum PSn(A,B) := ∑ vW free n (v)A(v0)B(vn) =
Zfree n Eµfreen [A0Bn], and free two-endpoint covariance Covfree n (A,B) := Covµfreen (A0,Bn), where
A0(v) := A(v0) and Bn(v) := B(vn).
Theorem 6.5 (Perron-boundary tilt layer; algebraic core machine-checked). Let (T,λ, Ω)
be raw Perron data for T = W 1/2KW 1/2 with strictly positive w > 0, K > 0, λ > 0, and
Ω > 0, and let M = λ−1T. Set the boundary tilt function ψ(x) := Ω(x)/ √ w(x) > 0, with
cψ := minx∈X ψ(x) > 0 and Mψ := maxx∈X ψ(x). Then for every n∈ N and all f,g : X → R:
1. Exact weight identity:
Wn(v) = ψ(v0) W free n (v) ψ(vn) λn . (29)
2. Division-free band covariance identity and exact four-term expansion:
bandCov(M, Ω,f,g,n) · PSn(ψ,ψ)2 = PSn(fψ,gψ) PSn(ψ,ψ) − PSn(fψ,ψ) PSn(ψ,gψ),
(30)
bandCov(M, Ω,f,g,n) · E0[ψ0ψn]2 = Cov0 ( (fψ)0, (gψ)n ) E0[ψ0ψn] + E0[(fψ)0] E0[(gψ)n] Cov0(ψ0,ψn)
− Cov0
(
(fψ)0,ψn
)
E0[ψ0(gψ)n] − E0[(fψ)0] E0[ψn] Cov0
(
ψ0, (gψ)n
)
,
(31)
where E0 := Eµfreen and Cov0 := Covµfreen .
3. Uniform floor bound: c2 ψZfree n ≤ PSn(ψ,ψ) (equivalently E0[ψ0ψn] ≥ c2 ψ) uniformly in
n∈ N.
4. Rate preservation: Writing Mf := maxx|f(x)| and Mg := maxx|g(x)|, if there exist
n-independent constants K1,K2,K3,K4 ≥ 0 and a rate α∈ [0, 1) such that the four free co-
variances on the right-hand side of (31) are bounded in modulus by K1αn,K2αn,K3αn,K4αn,
respectively, then for all n∈ N,
⏐⏐bandCov(M, Ω,f,g,n) ⏐⏐≤ M 2 ψ
c4 ψ
(
K1 + MfMgK2 + MgK3 + MfK4
)
αn. (32)
Proof. For (1), expand Wn(v) = Ω(v0)λ−n(∏n−1 t=0 √ w(vt)K(vt,vt+1) √ w(vt+1) ) Ω(vn). Each
interior slice t ∈{1,...,n− 1} receives two factors of
√
w(vt), reconstructing w(vt), while
endpoints t∈{0,n} receive one factor
√
w(vt)Ω(vt) = w(vt) ψ(vt). Thus the numerator is iden-
tically ψ(v0)W free n (v)ψ(vn) (holding at n = 0 too, since W0(v) = Ω(v0)2 = ψ(v0)w(v0)ψ(v0)).
14

--- Page 15 ---
For (2), summing (29) gives Zband(n) = λ−n PSn(ψ,ψ), Bn(f,g) = λ−n PSn(fψ,gψ),
Bn(f, 1) = λ−n PSn(fψ,ψ), andBn(1,g) = λ−n PSn(ψ,gψ). SinceEband[f] = Bn(f, 1)/Zband(n)
and Eband[g] = Bn(1,g)/Zband(n) (by Theorem 6.2 and MnΩ = Ω), substituting into (21)
cancels λ−n completely and gives (30). Dividing by (Zfree n )2 > 0 replaces PSn(A,B) with
E0[A0Bn] = Cov0(A0,Bn)+E0[A0]E0[Bn]; expanding the difference cancels the quadruple mean
product E0[(fψ)0]E0[(gψ)n]E0[ψ0]E0[ψn] identically, leaving (31)(tilt_four_term_identity).
For (3), ψ(v0)ψ(vn) ≥ c2 ψ pointwise against W free n (v) > 0 (tilt_floor_bound). For
(4), applying the triangle inequality to (31) with |E0[ψ0ψn]|≤ M 2 ψ, |E0[(fψ)0]|≤ MfMψ,
|E0[(gψ)n]|≤ MgMψ, |E0[ψ0(gψ)n]|≤ MgM 2 ψ, |E0[ψn]|≤ Mψ, and dividing by E0[ψ0ψn]2 ≥
c4 ψ > 0 yields (32) (tilt_bandCov_bound).
6.4 Currying identification and the Dobrushin–Ising uniform gap corollary
Theorem 6.6 (Volume-uniform Dobrushin–Ising operator gap; algebraic/combinatorial core
machine-checked). Fix couplings β,γ ∈ R and a constant α∈ (0, 1) satisfying
2 tanh |β| + 2 tanh |γ|≤α< 1. (33)
Then for every spatial extent L≥ 1, the symmetrized coupled transfer kernel TL = W 1/2 γ KβW 1/2 γ
on SL = {−1, +1}L admits strictly positive Perron data (λL, ΩL) (λL > 0, ΩL : SL → (0,∞),
TLΩL = λLΩL), and its normalized projected transfer operator ML,⊥ = P⊥,L(λ−1 L TL)P⊥,L
satisfies ‖‖ML,⊥ ‖‖ op ≤α = e−m with m = − log α> 0, (34)
where m is completely independent of L. Equivalently, λL = λ0(L) is the unique top-modulus
eigenvalue of TL and the spectral ratio satisfies r(L) ≤ α = e−m for every L ≥ 1. (At the
degenerate edge β = γ = 0, taking α = 0 gives ML,⊥ = 0.)
Proof. Fix any L≥ 1. Step 1 (Existence of strictly positive Perron data). Because TL is real
symmetric and entrywise strictly positive, the Rayleigh quotient v↦→⟨v,TLv⟩/∥v∥2 2 attains its
maximum λL on the compact unit sphere of ℓ2(SL) at some unit eigenvector ΩL. For every
v∈ℓ2(SL), positivity of all entries of TL gives
⏐⏐⟨v,TLv⟩ ⏐⏐≤⟨|v|,TL|v|⟩≤λL∥v∥2 2,
so every eigenvalue λ of TL satisfies |λ|≤ λL, i.e., λL = λ0(L) = maxk|λk(L)|. Moreover,
|ΩL| also maximizes the Rayleigh quotient and therefore satisfies TL|ΩL| = λL|ΩL|. Because
every entry of TL is strictly positive and |ΩL| is nonzero nonnegative, (TL|ΩL|)(σ) > 0 for
all σ ∈SL, forcing λL > 0 and |ΩL|(σ) > 0 everywhere. Replacing ΩL by |ΩL| gives strictly
positive Perron data (λL, ΩL) (cf. [14]).
Step 2 (Exact currying bijection and energy pairing). For any horizon n∈ N, the currying
bijection Φ : (SL){0,...,n} ∼−→{−1, +1}Λn+1,L sending a path v = (v0,...,vn) to the rectangle
configuration η(t,j) := (vt)j identifies the unnormalized free strip weight W free n (v) of (28)
identically with the Ising unnormalized weight wJ(Φ(v)) on the (n+1)×L rectangle Λn+1,L with
horizontal (time-axis) coupling β and vertical (space-axis) coupling γ. Indeed, by the ordered
nearest-neighbour pairing identity (adj_pairing_double_sum), the factor 1 2 in Definition 5.4
cancels double counting of undirected edges exactly, leaving ∑n t=0 γ∑L−2 j=0 η(t,j)η(t,j + 1) + ∑n−1
t=0 β∑L−1 j=0 η(t,j)η(t + 1,j). Consequently, µfree n is the pullback of µn+1,L under Φ.
Step 3 (Slice-oscillation feed from Theorem 5.8). Any two slice observables A,B : SL →
R define end-slice path observables ˜A0(v) := A(v0) and ˜Bn(v) := B(vn) on (SL){0,...,n},
corresponding under Φ to rectangle observables ˆA0(η) := A(η(0,·)) and ˆBn(η) := B(η(n,·)) on
{−1, +1}Λn+1,L. Because ˆA0 depends only on slice t = 0 and ˆBn depends only on slice t = n, we
15

--- Page 16 ---
have δ(t,j)( ˆA0) = 0 for t̸= 0 and δ(t,j)( ˆBn) = 0 for t̸= n. Moreover, every site p = (0,j) on slice
0 and q = (n,k) on slice n satisfies d□(p,q) = n + |j−k|≥n (curry_end_slice_dist_ge), so
αd□(p,q) ≤αn. Applying Theorem 5.8(1) (specifically the general-observable bound (17) with
(L,T ) ↦→ (n + 1,L)) yields
⏐⏐Covµfreen ( ˜A0, ˜Bn) ⏐⏐ = ⏐⏐Covµn+1,L( ˆA0, ˆBn) ⏐⏐≤

 1
4(1 −α)


L−1∑
j=0
δj(A)


(L−1∑
k=0
δk(B)
)
αn, (35)
whose bracketed prefactor depends on L, A, and B, but is completely independent of n.
Step 4 (Composition through Theorems 6.5 and 6.3). Feeding (35) into the four free
covariances of Theorem 6.5(4) gives | bandCov(ML, ΩL,f,f,n)|≤CL,f αn for every f : SL → R
and every n∈ N, with the same rate α for every L≥ 1. Applying Theorem 6.3 with r = α
yields ∥ML,⊥∥op ≤α = e−m with m = − log α uniformly in L≥ 1. Because ML = λ−1 L TL is
symmetric with MLΩL = ΩL and ∥ML,⊥∥op ≤ α < 1, every eigenvector of ML orthogonal
to ΩL has eigenvalue modulus at most α < 1; hence λL = λ0(L) is a simple top-modulus
eigenvalue of TL, and the largest eigenvalue modulus of ML,⊥ equals |λ1(L)|/λ0(L) = r(L).
7 SpectralDiagnosticsupto L = 14 vs.ExactOnsager–Kaufman
Asymptotics
This section is purely numerical and diagnostic; no theorem in Sections 2–6 depends on it.
For the two-dimensional anisotropic Ising model on an infinite strip of width L →∞ with
time coupling β and space coupling γ, Onsager [11] and Kaufman [8] established the exact
order–disorder phase boundary sinh(2|β|) sinh(2|γ|) = 1 and the exact disordered-phase mass
gap mOK = 2(β∗−|γ|), where β∗ is the dual coupling satisfying sinh(2|β|) sinh(2β∗) = 1,
equivalently e−2β∗ = tanh |β|. Thus the exact infinite-width transfer-matrix spectral ratio is
rOK(∞) =
{
tanh |β|e2|γ| if sinh(2|β|) sinh(2|γ|) < 1,
1 if sinh(2|β|) sinh(2|γ|) ≥ 1. (36)
We compute r(L) = |λ1(L)|/λ0(L) for TL = W 1/2 γ KβW 1/2 γ across L = 2,..., 14 in
src/compute_benchmarks.py, using dense symmetric eigendecomposition (eigvalsh) for
L≤ 8 and exact O(L· 2L) Kronecker-factored matrix-free Lanczos (eigsh, tolerance 10−13)
for L = 9,..., 14, cross-checked against dense eigvalsh at L = 8 to < 10−12. Table 1 and
Figures 1–2 display the results across ten parameter cells, replacing the overshooting Aitken
extrapolation of v1 with direct comparison against (36) and the certified Dobrushin bound
α = 2 tanh |β| + 2 tanh |γ|.
Three observations follow directly from Table 1:
1. Zero-coupling calibration: Both controls at γ = 0 reproduce tanh β to all six reported
decimals across L = 2,..., 14 (matching Proposition 2.1).
2. Certified window consistency: Both in-window cells (0.1, 0.1) and (0.2, 0.2) obey r(L) <
rOK(∞) <α< 1 at every extent, with the Dobrushin gap m = − log α being conservative
relative to the exact Onsager–Kaufman gap − log rOK(∞) (by factors of 2.29× at (0.1, 0.1)
and 5.17× at (0.2, 0.2)).
3. Refutation of the row-sum misattribution: All six disordered cells with γ > 0 (including
four outside the Dobrushin window) approach rOK(∞) < 1 monotonically from below,
while both ordered cells (sinh 2β sinh 2γ > 1) converge rapidly toward 1. Spectral
degeneracy (r(L) → 1) is a phenomenon of the ordered phase, not of switching on γ > 0
or losing row-sum constancy.
16

--- Page 17 ---
Table 1: Finite-extent spectral ratios r(L) = |λ1(L)|/λ0(L) of TL = W 1/2 γ KβW 1/2 γ (L ≤ 14)
compared against the exact Onsager–Kaufman asymptote rOK(∞) (36) and the certified
Dobrushin upper bound α = 2 tanh |β| + 2 tanh |γ| (Theorem 6.6, active wherever α< 1).
Regime β γ sinh 2β sinh 2γ r(2) r(8) r(12) r(14) rOK(∞) α
Control 0.20 0.00 0.0000 0.197375 0.197375 0.197375 0.197375 0.197375 0.394751
Control 0.40 0.00 0.0000 0.379949 0.379949 0.379949 0.379949 0.379949 0.759898
In-window 0.10 0.10 0.0405 0.109591 0.120030 0.120896 0.121100 0.121735 0.398672
In-window 0.20 0.20 0.1687 0.235960 0.284633 0.289469 0.290648 0.294449 0.789501
Disordered 0.30 0.30 0.4053 0.373263 0.497119 0.512730 0.516763 0.530806 1.165250
Disordered 0.40 0.40 0.7887 0.512172 0.742182 0.781258 0.792742 0.845592 1.519796
Disordered 0.10 0.80 0.4783 0.165124 0.353195 0.401254 0.416586 0.493659 1.527410
Disordered 0.80 0.10 0.4783 0.724620 0.795687 0.803061 0.804902 0.811056 1.527410
Ordered 0.60 0.60 2.2785 0.748917 0.992103 0.999216 0.999753 1.000000 2.148198
Ordered 0.80 0.80 5.6433 0.889283 0.999908 0.999999 1.000000 1.000000 2.656147
8 Related Work and Limitations
Classical mathematical background. The uniqueness criterion, interdependence matrix,
and comparison inequality are due to Dobrushin [1, 2] and presented systematically in Simon
[15, Ch. V]; the quarter covariance bound is classical [7, 12], and Perron–Frobenius theory for
entrywise positive matrices is standard [14]. For the two-dimensional Ising model, Onsager
[11] and Kaufman [8] solved the transfer-matrix spectrum in closed form; along the isotropic
diagonal β = γ, the Dobrushin threshold tanh β = 1 4 (βD ≈ 0.2554) sits substantially below
Onsager’s exact critical coupling βc = 1 2 arsinh(1) ≈ 0.4407. The advantage of the Dobrushin
chain is not sharpness on the planar Ising model, but generality across arbitrary positive
finite-range interactions where no exact spinor solution exists.
Related formalizations and companion AIRR records. Recent proof-assistant de-
velopments in statistical mechanics and field theory include a Lean 4 formalization of the
transverse-field quantum Ising chain via Jordan–Wigner momentum modes by Kol, Ben-Shahar,
Sulimany, and Englund [9], a Lean 4 formalization of free bosonic Euclidean quantum field
theory and the Osterwalder–Schrader axioms by Douglas, Hoback, Mei, and Nissim [3], and a
non-mechanized finite-lattice spectral and reflection-positivity study by Washburn and Simons
[16]; Mathlib [10] provides general matrix and Perron–Frobenius infrastructure. Within the
author’s AIRR.SCIENCE record series, companion finite-lattice transfer-bridge and infinite-
volume extensions appear in [4, 6, 5]. The present v2 formalization is deliberately standalone
and zero-Mathlib: every lemma from finite sums and Cauchy–Schwarz to dyadic operator
contraction and heat-bath involution invariance compiles directly under stock Lean 4.36.0.
Scope boundaries and limitations. All twelve theorems are elementary finite-volume
results. The Lean 4.36.0 development formalizes the algebraic and combinatorial core over
exact rationals Rat in positive-exponential coordinates u = eh,v = e|J|, avoiding real-analysis
dependencies; the analytic bridge from real exponentials ex to positive ordered-field elements
and from finite-N partial sums to infinite series is standard real analysis proved explicitly in
prose in Sections 3–6. Only open-boundary rectangles are treated explicitly (periodic tori and
higher-dimensional hypercubic lattices follow by the same neighbour-injection count with 2d
bonds). Finally, no infinite-volume state, thermodynamic limit, or Yang–Mills consequence is
constructed or claimed.
17

--- Page 18 ---
0.0 0.2 0.4 0.6 0.8
Time-bond coupling β
0.0
0.2
0.4
0.6
0.8
Spatial-bond coupling γ
Certified Dobrushin Window vs. Exact Onsager Disordered Phase
Onsager disordered (sinh 2βsinh 2γ < 1)
Certified Dobrushin window (2tanh|β| + 2tanh|γ| < 1)
Onsager critical curve sinh 2βsinh 2γ = 1
Dobrushin boundary α = 1
Controls (γ = 0)
Disordered (in Dobrushin window)
Disordered (outside Dobrushin window)
Ordered (sinh 2βsinh 2γ > 1)
Figure 1: Coupling plane (β,γ) comparing the certified Dobrushin window 2 tanh |β| +
2 tanh |γ| < 1 (Theorem 6.6, green) against Onsager’s exact disordered phase
sinh(2β) sinh(2γ) < 1 (light blue) and the ten benchmark parameter cells of Table 1.
9 Reproducibility and Machine-Verification Audit
All Lean 4.36.0 modules, AST-audited zero-float Python/SymPy scripts, benchmark generators,
test suites, and LaTeX sources are archived in the standalone MIT repository
https://github.com/lluiseriksson/row-sums-method-not-theorem-v2 (tag v1.0.1)
and bundled in the canonical AIRR record ARR-2026-3BQ8ENXN868SKV43 (v2).
Lean 4.36.0 verification. All six library modules compile cleanly under stock Lean 4.36.0
(leanprover/lean4:v4.36.0, zero Mathlib) with warnings promoted to errors:
cd lean && export LEAN_PATH=.
for m in RatFinSum OneBondEnvelope ResolventBound DobrushinComparison \
GibbsAndIsing TransferTransport; do
lean -DwarningAsError=true -o "$m.olean" "$m.lean"
done
lean -DwarningAsError=true AuditAxioms.lean
All 33 audited theorems in AuditAxioms.lean depend exclusively on Lean’s standard axioms
[propext, Classical.choice, Quot.sound] (with curry_end_slice_dist_ge depending
on [propext] alone): zero sorryAx, zero Lean.ofReduceBool, zero Lean.trustCompiler,
zero custom axioms, and zero compiler warnings.
AST-audited zero-float Python/SymPy verification. Running pytest -W error -v
tests/test_suite.py executes six checks: (1) a strict Python AST audit confirming that
src/verify_zero_float.py contains zero floating-point literals, zero float() calls, and zero
imports of math/numpy/scipy; (2) symbolic verification of Propositions 2.1–2.2; (3) symbolic
verification of Theorem 3.1’s sum-of-squares certificate; (4) exact Fraction verification of
18

--- Page 19 ---
2 3 4 5 6 7 8 9 10 11 12 13 14
Spatial slice extent L
0.0
0.2
0.4
0.6
0.8
1.0
Spectral ratio r(L) = |λ1(L)|/|λ0(L)|
rOK(∞)
Finite-Extent Spectral Ratios (L ≤ 14) vs. Onsager–Kaufman Asymptotes
(0.2, 0.0) control
(0.1, 0.1) in-window
(0.2, 0.2) in-window
(0.3, 0.3) disordered
(0.4, 0.4) disordered
(0.1, 0.8) disordered
(0.6, 0.6) ordered
Figure 2: Finite-extent spectral ratios r(L) for L = 2,..., 14 alongside the exact Onsager–
Kaufman infinite-width asymptotes rOK(∞) (right-margin ticks). Every disordered cell with
γ > 0 remains strictly bounded away from 1, whereas the ordered cell (0.6, 0.6) approaches 1
exponentially in L.
Proposition 3.5, Theorem 4.3’s finite-N m-cancellation on an asymmetric matrix, the asym-
metric 3-site orientation discriminator (0 declared vs. 24 transposed violations across all 256
Boolean observables), and exact heat-bath invariance; (5) exact Fraction/SymPy verification
of Theorem 6.2 on a matrix with negative subdominant eigenvalue (−1/2), Theorem 6.5’s
four-term expansion, and the exact tilt/currying weight identity across all 64 paths of the
L = 2,n = 2 strip; and (6) consistency of Table 1 with Theorem 6.6 and Proposition 2.1.
References
[1] R. L. Dobrushin. The description of a random field by means of conditional probabilities
and conditions of its regularity. Theory of Probability and its Applications, 13(2):197–224,
1968.
[2] R. L. Dobrushin. Prescribing a system of random variables by conditional distributions.
Theory of Probability and its Applications, 15(3):458–486, 1970.
[3] Michael R. Douglas, Sarah Hoback, Anna Mei, and Ron Nissim. Formalization of QFT.
arXiv:2603.15770, 2026.
[4] Lluis Eriksson. Clustering and the transfer-operator gap: A machine-checked dense-family
criterion. AIRR.SCIENCE record ARR-2026-31ED4MTKC18JPSDE, https://airr.
science/papers/ARR-2026-31ED4MTKC18JPSDE/, 2026.
[5] Lluis Eriksson. From dobrushin comparison to a quasi-local c∗-state: A lean-
checked construction for the two-dimensional ising model. AIRR.SCIENCE
record ARR-2026-51CS1EZ4K28W7TB3, https://airr.science/papers/
ARR-2026-51CS1EZ4K28W7TB3/, 2026.
19

--- Page 20 ---
Table 2: Complete SHA-256 cryptographic manifest of all Lean 4.36.0 modules, Python
verification scripts, tests, and benchmark data in release v1.0.1.
File Lines SHA-256 Digest
lean/RatFinSum.lean 565 80c587a55d0dd756f5bea55eb898b672cb7954b3fa9eaaf606c950643af629d6
lean/OneBondEnvelope.lean 248 55dcd00764968c8c5375dc6c91f529f5208a64eb9fc5166e6b0647584c83acf3
lean/ResolventBound.lean 336 20b9220b719b89a4ddd1f883915aeb5744905bd7952b08a630969899002d2db2
lean/DobrushinComparison.lean 513 132b03362db5dd1aca8455ec1399d9dbcae4215aabae2c1866dfdf4c1043becb
lean/GibbsAndIsing.lean 270 3b52c471e5aacb3d1227dda60eec27e8e162b4e7e55660327b539c9d8c00ad8b
lean/TransferTransport.lean 767 4d57f9f3857d1d3698c4964482cc834c5a32616a16298e9b03bac0f7d974ec35
lean/AuditAxioms.lean 46 b5c587d9023948ddb1ca95f14a2c2efc7916a666e54241f7f20617fc98bf70f8
src/verify_zero_float.py 365 7f61ce560b9d1918fe67bfe664f1573dfb8abb4ec4de2364719ca50dc1f5ff94
src/compute_benchmarks.py 253 d034d8d5825a51f16821ee6a62753a05188384da5828373b1f5c1a6c680fb4db
tests/test_suite.py 75 a0ef24f592e664d7e8525eac1d5ffdbd24b76f1bba6bc2280a89998a894d98b1
data/ising_benchmarks.json — 6f117e41b6cb1769e88e2505136f698c72044e06d3a8939088a8e28521217339
[6] Lluis Eriksson. The measure the spectral results were about: a machine-checked transfer
bridge for the spatial Z2 slice. AIRR.SCIENCE record ARR-2026-2TTA0WSQBT89X964,
https://airr.science/papers/ARR-2026-2TTA0WSQBT89X964/, 2026.
[7] G. Grüss. Über das maximum des absoluten betrages von 1 b−a ∫b a f(x)g(x) dx −
1
(b−a)2
∫b
a f(x) dx
∫b
a g(x) dx. Mathematische Zeitschrift, 39:215–226, 1935.
[8] B. Kaufman. Crystal statistics. II. Partition function evaluated by spinor analysis. Physical
Review, 76(8):1232–1243, 1949.
[9] Uri Kol, Maor Ben-Shahar, Kfir Sulimany, and Dirk Englund. A machine-verified proof of
a quantum-optimization conjecture. arXiv:2606.29687, 2026.
[10] The mathlib Community. The Lean mathematical library. In Proceedings of the 9th ACM
SIGPLAN International Conference on Certified Programs and Proofs (CPP 2020), pages
367–381, 2020.
[11] L. Onsager. Crystal statistics. I. A two-dimensional model with an order-disorder transition.
Physical Review, 65(3–4):117–149, 1944.
[12] T. Popoviciu. Sur les équations algébriques ayant toutes leurs racines réelles. Mathematica
(Cluj), 9:129–145, 1935.
[13] I. Schur. Bemerkungen zur theorie der beschränkten bilinearformen mit unendlich vielen
veränderlichen. Journal für die reine und angewandte Mathematik, 140:1–28, 1911.
[14] E. Seneta. Non-negative Matrices and Markov Chains. Springer, New York, revised
printing edition, 2006.
[15] B. Simon. The Statistical Mechanics of Lattice Gases, Volume I. Princeton University
Press, Princeton, NJ, 1993.
[16] Jonathan Washburn and Megan Simons. A finite-lattice model from a reciprocal cost
action: Spectral and reflection-positivity properties. arXiv:2606.07922, 2026.
20

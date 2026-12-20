# Fractional Four-Cycle Bochner-Bregman Decomposition, All-Field Near-Dobrushin Entropic Ricci Curvature, and Critical Collapse of Ising and Curie-Weiss Glauber Dynamics

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0B3B8JXX3B8EZBY2/](https://airr.science/papers/ARR-2026-0B3B8JXX3B8EZBY2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0B3B8JXX3B8EZBY2/ARR-2026-0B3B8JXX3B8EZBY2-v1.pdf](https://airr.science/papers/ARR-2026-0B3B8JXX3B8EZBY2/ARR-2026-0B3B8JXX3B8EZBY2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0B3B8JXX3B8EZBY2` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability Theory, Statistical Mechanics, Mathematical Physics
- **Keywords:** entropic Ricci curvature, Erbar-Maas curvature, Ising model, Curie-Weiss model, Glauber dynamics, modified log-Sobolev inequality, Dobrushin uniqueness, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260b3b8jxx3b8ezby2.v1](https://n2t.net/ark:/77985/a1arr20260b3b8jxx3b8ezby2.v1)

## How to Cite

> Lluis Eriksson (2026). Fractional Four-Cycle Bochner-Bregman Decomposition, All-Field Near-Dobrushin Entropic Ricci Curvature, and Critical Collapse of Ising and Curie-Weiss Glauber Dynamics. AIRR.SCIENCE, ARR-2026-0B3B8JXX3B8EZBY2 (v1). https://airr.science/papers/ARR-2026-0B3B8JXX3B8EZBY2/

```bibtex
@article{arr_2026_0b3b8jxx3b8ezby2,
  author  = {Lluis Eriksson},
  title   = {{Fractional Four-Cycle Bochner-Bregman Decomposition, All-Field Near-Dobrushin Entropic Ricci Curvature, and Critical Collapse of Ising and Curie-Weiss Glauber Dynamics}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0B3B8JXX3B8EZBY2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0B3B8JXX3B8EZBY2/},
}
```

## Abstract

We establish four main results on the discrete entropic Ricci curvature kappa_EM (in the sense of Erbar-Maas and Mielke) of rate-1-per-site heat-bath Glauber dynamics for general finite Ising models with arbitrary heterogeneous signed interactions and arbitrary external magnetic fields h^ext in R^n. First (Theorem 1.1), we prove an exact fractional four-cycle Bochner-Bregman decomposition reducing kappa_EM on any finite graph G=(V,E) with symmetric couplings J=(J_ij) to a single local four-cycle curvature functional Lambda_4cyc(|J_ij|, alpha_ij^{-1}; h_1, h_2) parameterized rationally on the compact square (t_1, t_2) = (tanh h_1, tanh h_2) in [-1, 1]^2, together with an exact four-corner curl identity and exact gauge invariance J_ij <-> -J_ij (so ferromagnetic, antiferromagnetic, and frustrated spin-glass models enjoy identical lower bounds). Second (Theorem 1.2), using completely elementary, computer-free hyperbolic and Bregman-Langevin lemmas, we prove an analytic lower bound on the zero-field plaquette functional yielding strict positivity up to beta = lambda*tau < sqrt(168) - 12 approx 0.96148 in the small-J zero-field slice. Third (Theorem 1.3 and Corollary 1.4), combining exact convex-combination Bregman cancellation, an exact tau-factored 3D curl Schur-complement absorption inequality, exact skew factorizations, a singularity-free (1 - t_k^2) rescaling on [-1, 1]^2, and an AST-audited zero-float, zero-transcendental-in-loop adaptive interval certifier over entire continuous coupling ranges tau in (0, tau_0], all (h_1, h_2) in R^2, all u in R, and all r_hat in (0, +inf), we certify strictly positive kappa_EM > 0 uniformly over all external fields, all coupling signs, and all heterogeneous coupling magnitudes past the D_tanh = 0.50 benchmark of Erbar-Henderson-Menz-Tetali (2017): for every graph of maximum degree Delta <= d and all |J_ij| <= J_0, we certify J_0 = 0.128 on Delta <= 4 (2D Z^2, D_tanh <= 0.5092), J_0 = 0.093 on Delta <= 6 (3D Z^3, D_tanh <= 0.5564), J_0 = 0.074 on Delta <= 8 (4D Z^4, D_tanh <= 0.5909), and J_0 = 0.052 on Delta <= 12 (6D Z^6, D_tanh <= 0.6234); for general heterogeneous graphs with max tanh|J_ij| <= tau_0 we certify up to D_tanh <= 0.715 (tau_0 = 0.0008, +43.0%); and for Curie-Weiss CW_{n,beta} (J_ij = +-beta/n) with arbitrary external fields we prove kappa_EM >= 0.002 > 0 uniformly for all n >= 2 and all beta in [0, 0.640] (2.26x Fathi-Maas 2016, +28.0% over EHMT 2017), improving to beta in [0, 0.700] for all n >= 100 (+40.0%), beta in [0, 0.710] for all n >= 284 (+42.0%), and beta in [0, 0.715] for all n >= 894 (2.52x Fathi-Maas, +43.0%). Fourth (Theorem 1.5), via a single parameter-free uniform-measure test pair (rho, psi) = (pi_beta^{-1}, sum sigma_i) on {-1, +1}^n, we prove analytically for all beta >= 0 that kappa_EM(CW_{n,beta}) <= (1 - beta) + (beta - beta^2/3 + 2*beta^3/3)/n + O_beta(n^{-2}), proving strict supercritical negativity for every beta > 1 and large n and an O(1/n) critical collapse upper bound kappa_EM(CW_{n,1}) <= 4/(3n) + O(n^{-2}) lying at least Omega(sqrt(n)) below the critical spectral gap lambda_1(CW_{n,1}) = Theta(n^{-1/2}). Twenty-four core algebraic, Maclaurin, and rational identities are constructively formalized in an Init-only Lean 4.36.0 kernel (0 sorry, 0 Classical.choice), backed by an AST-audited zero-float certifier and independent 2^n-state Ising test suite.

## Full Text

AIRR.SCIENCE · ARR-2026-0B3B8JXX3B8EZBY2 v1 [Mathematics] 13 Dec 2026

Fractional Four-Cycle Bochner–Bregman
Decomposition,
All-Field Near-Dobrushin Entropic Ricci Curvature,
and Critical Collapse of Ising and Curie–Weiss
Glauber Dynamics
Lluis Eriksson
lluis.eriksson@airr.science

December 11, 2026
Abstract
We establish four main results on the discrete entropic Ricci curvature κEM (in the sense
of Erbar–Maas and Mielke) of rate-1-per-site heat-bath Glauber dynamics for general finite
Ising models with arbitrary heterogeneous signed interactions and arbitrary external magnetic
fields hext ∈ Rn . First (Theorem 1.1), we prove an exact fractional four-cycle Bochner–
Bregman decomposition reducing κEM on any finite graph G = (V, E) with symmetric
−1
couplings J = (Jij ) to a single local four-cycle curvature functional Λ4cyc (|Jij |, αij
; h1 , h2 )
parameterized rationally on the compact square (t1 , t2 ) = (tanh h1 , tanh h2 ) ∈ [−1, 1]2 ,
together with an exact four-corner curl identity and exact gauge invariance Jij ↔ −Jij
(so ferromagnetic, antiferromagnetic, and frustrated spin-glass models enjoy identical lower
bounds). Second (Theorem 1.2), using completely elementary, computer-free hyperbolic
and Bregman–Langevin lemmas, we prove an analytic lower bound on the zero-field plaquette
functional


1
(λτ )2
− Csym (τ ) λτ 2
(τ = tanh J ∈ (0, 14 ]),
Λ4cyc (J, λ; 0, 0) ≥ 1 − λ +
τ−
2
24(1 − τ )
√
identifying the zero-field analytic ceiling β = λτ < 168 − 12 ≈ 0.96148 of the four-cycle
method in the small-J limit (while full-model curvature requires the all-field infimum over
(h1 , h2 ) ∈ R2 ). Third (Theorem 1.3 and Corollary 1.4), combining an exact convexcombination Bregman cancellation, an exact τ -factored 3D curl Schur-complement absorption
inequality, exact skew factorizations, a singularity-free (1 − t2k ) rescaling on [−1, 1]2 , and
an AST-audited zero-float, zero-transcendental-in-loop adaptive interval certifier over entire
continuous coupling ranges τ ∈ (0, τ0 ], all (h1 , h2 ) ∈ R2 , all u ∈ R, and all r̂ ∈ (0, ∞), we
certify strictly positive κEM > 0 uniformly over all external fields, all coupling signs, and all
heterogeneous coupling magnitudes past the Dtanh = 0.50 benchmark of Erbar–Henderson–
Menz–Tetali (2017): for every graph of maximum degree ∆ ≤ d and all |Jij | ≤ J0 , we obtain
J0 = 0.128 on ∆ ≤ 4 (2D Z2 , Dtanh ≤ 0.5092, +1.8% in Dtanh ), J0 = 0.093 on ∆ ≤ 6 (3D
Z3 , Dtanh ≤ 0.5564, +11.3%), J0 = 0.074 on ∆ ≤ 8 (4D Z4 , Dtanh ≤ 0.5909, +18.2%), and
J0 = 0.052 on ∆ ≤ 12 (6D Z6 , Dtanh ≤ 0.6234, +24.7%); for general heterogeneous graphs
with maxij tanh |Jij | ≤ τ0 , we certify up to Dtanh ≤ 0.715 (τ0 = 0.0008, +43.0%); and for
Curie–Weiss CWn,β (Jij = ±β/n) with arbitrary external fields, we prove κEM ≥ 0.002 > 0
uniformly for all n ≥ 2 and all β ∈ [0, 0.640] (2.26× Fathi–Maas 2016, +28.0% over
EHMT 2017), improving to β ∈ [0, 0.700] for all n ≥ 100 (+40.0%), β ∈ [0, 0.710] for all
n ≥ 284 (+42.0%), and β ∈ [0, 0.715] for all n ≥ 894 (2.52× Fathi–Maas, +43.0%). Fourth
P
(Theorem 1.5), via a single parameter-free uniform-measure test pair (ρ, ψ) = (πβ−1 , i σi )
on {−1, +1}n , we prove analytically for all β ≥ 0 that
 
β − 31 β 2 + 32 β 3
1
κEM (CWn,β ) ≤ (1 − β) +
+ Oβ
.
n
n2

1


This proves strict supercritical negativity κEM (CWn,β ) < 0 for every β > 1 and large n, and
4
gives the critical upper bound κEM (CWn,1 ) ≤ 3n
+ O(n−2 ), showing that entropic Ricci
√
curvature drops at least a factor Ω( n) below the critical spectral gap λ1 (CWn,1 ) = Θ(n−1/2 )
regardless of its sign at criticality. Twenty-four core algebraic, Maclaurin, and rational
identities are constructively formalized in an Init-only Lean 4.36.0 kernel (zero sorry, zero
Classical.choice), complementing the zero-float interval certifier and independent 2n -state
Ising test suite.

Contents
1 Introduction and Main Results
1.1 Statement of Main Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3

2 Preliminaries and Fractional Four-Cycle Decomposition
2.1 Discrete Entropic Ricci Curvature of Heat-Bath Glauber Dynamics . . . . . . . .
2.2 Proof of Theorem 1.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

5
5
6

3 Elementary Book Lemmas and Zero-Field Theorem (Proof of Theorem 1.2) 8
3.1 Exact Convex-Combination Bregman Cancellation and Proof of Theorem 1.2 . . 11
4 Universal All-Field Curvature and Gap-Free 3D Curl Reduction (Proof of
Theorem 1.3)
13
4.1 Exact 8-Line 3D Curl Absorption and Singularity-Free Compactification . . . . . 13
4.2 Full-Range (βeff , τ ) Interval Certification and Proof of Theorem 1.3 and Corollary 1.4 15
5 Parameter-Free Uniform-Measure Upper Bound and Critical Collapse (Proof
of Theorem 1.5)
17
6 Exploratory Exact Four-Cycle Phase Boundary and Open Problems

22

7 Machine-Verified Formalization and Reproducibility Audit

24

1

Introduction and Main Results

The entropic Ricci curvature κEM of a finite reversible Markov chain (Ω, π, Q), introduced
independently by Erbar and Maas [4] and Mielke [7], is the optimal constant κ ∈ R such
that the relative entropy Entπ (µ) is κ-geodesically convex along the discrete Benamou–Brenier
W2 -transport metric on P(Ω). By the discrete Bakry–Émery theory of [4], a positive lower
bound κEM > 0 simultaneously implies:
1. the modified log-Sobolev inequality (MLSI) with constant αMLSI ≥ 2κEM ,
2
Entπ (µ),
2. the Talagrand quadratic transportation-entropy inequality W22 (µ, π) ≤ κEM

3. the spectral gap (Poincaré) inequality λ1 ≥ κEM , and
4. exponential entropic contraction Entπ (µt ) ≤ e−2κEM t Entπ (µ0 ) along the semigroup.
For interacting spin systems—most notably the Ising model on a finite graph G = (V, E)
with Hamiltonian
H(σ) = −

n
X
1X
Jij σi σj −
hext
i σi ,
2 i̸=j
i=1

2

σ ∈ {−1, +1}n ,

(1)


and Gibbs measure π(σ) = Z −1 e−H(σ) —establishing sharp lower and upper bounds on κEM
for heat-bath Glauber dynamics has been an active problem since Fathi and Maas [5] and
Erbar, Henderson, Menz, and Tetali [3]. Recall the Dobrushin uniqueness parameter Dtanh :=
P
maxi∈V j̸=i tanh |Jij | < 1 (which equals β < 1 for the Curie–Weiss model CWn,β with Jij =
β/n, and d tanh J < 1 on d-regular graphs). In the published literature:
• Fathi and Maas [5, Theorem 4.3] proved κEM (CWn,β ) > 0 uniformly in n at zero external
field whenever 2βe2β < 1, i.e., β < 12 W0 (1) ≈ 0.2836, via a direct Bochner calculation on
the lumped magnetization chain.
• Erbar, Henderson, Menz, and Tetali [3, Section 5] established a general perturbative
high-temperature Bochner bound yielding κEM ≥ 1 − 2Dtanh > 0 (in our rate-1-per-site
normalization, where independent spins have κEM = 1) uniformly across finite graphs and
external fields whenever Dtanh < 0.50, i.e., β < 0.50 for Curie–Weiss and d tanh J < 0.50
on d-regular graphs (J < 0.1257 on 2D Z2 , J < 0.0835 on 3D Z3 , J < 0.0626 on 4D Z4 ,
and J < 0.0417 on 6D Z6 ).
Two fundamental open questions remained:
(Q1) How far beyond the Dtanh = 0.50 barrier of [3] can strictly positive entropic Ricci curvature
κEM > 0 be proved over continuous coupling ranges uniformly across finite graphs, arbitrary
heterogeneous coupling magnitudes and signs (including antiferromagnetic and frustrated
spin-glass models), and all external magnetic fields hext ∈ Rn ?
(Q2) What is the exact behavior of κEM (CWn,β ) at and beyond the ferromagnetic phase
transition βc = 1? Since the continuous-time rate-1-per-site spectral gap scales as
λ1 (CWn,1 ) = Θ(n−1/2 ) [2] (corresponding to discrete-time relaxation time trel = Θ(n3/2 )),
does κEM (CWn,1 ) track Θ(n−1/2 ) or drop strictly faster?
This paper addresses both questions through four theorems (with the exact sign at criticality
left as Open Problem 6.2). Throughout, we normalize the heat-bath Glauber generator QHB to
rate 1 per site (Definition 2.1), so that an uncoupled system (J ≡ 0) has κEM = 1, λ1 = 1, and
αMLSI = 2; passing to the 1/n-rescaled generator QHB /n rescales κEM , λ1 , αMLSI identically by
1/n while leaving all coupling thresholds and dimensionless ratios invariant.

1.1

Statement of Main Results

Theorem 1.1 (Exact Fractional Four-Cycle Bochner–Bregman Decomposition and Gauge
Invariance). Let G = (V, E) be any finite graph on n vertices with arbitrary symmetric signed
coupling matrix J = (Jij )i,j∈V (Jii = 0) and arbitrary external field hext ∈ Rn . Let (αij )i̸=j be
P
any symmetric nonnegative weights satisfying αij > 0 whenever Jij ̸= 0 and j̸=i αij ≤ 1 for
every i ∈ V . Then the entropic Ricci curvature of rate-1-per-site heat-bath Glauber dynamics
satisfies
κEM Ising(G, J, hext ), QHB


!

≥ min


−1
κrem ,
min
min
Λ4cyc |Jij |, αij
; hi (σ\{i,j} ), hj (σ\{i,j} )
n−2
{i,j}:Jij ̸=0 σ\{i,j} ∈{−1,+1}

, (2)

where κrem = +∞ if j̸=i αij = 1 for all i ∈ V and κrem = 12 otherwise, hk (σ\{i,j} ) :=
P
hext
Jkℓ σℓ is the conditional external field induced by all spins outside {i, j}, and
ℓ∈{i,j}
/
k +
Λ4cyc (J, λ; h1 , h2 ) is the optimal curvature constant of the single-plaquette four-cycle func−1
tional (13) with coupling J > 0 and cross-weight multiplier λ = αij
≥ 1. Moreover:
P

3


(i) Exact Gauge Invariance: Λ4cyc (−J, λ; h1 , h2 ) = Λ4cyc (J, λ; h1 , −h2 ), so every uniformover-(h1 , h2 ) ∈ R2 lower bound on Λ4cyc (J, λ; h1 , h2 ) applies identically to ferromagnetic,
antiferromagnetic, and frustrated spin-glass models.
(ii) Exact Rational (t1 , t2 , τ ) Parameterization and No-c∗ Curl Identity: Setting
tk = tanh hk ∈ (−1, 1) and τ = tanh J ∈ (0, 1), all four corner weights c00 , c10 , c01 , c11
and edge weights wB , wT , wL , wR are explicit rational functions of (t1 , t2 , τ ) satisfying
(wB + wT )∆q2 = (wL + wR )∆q1 and ∆q2 wB = 2τB cB , ∆q2 wT = 2τT cT (and symmetrically
for L, R), and the cross Bochner term admits an exact four-corner curl identity producing
a strictly positive free curl term + λ2 (cB θB + cT θT + cL θL + cR θR )ω 2 .
Theorem 1.2 (Purely Analytical Zero-Field Book Theorem). For every coupling J > 0 with
τ = tanh J ∈ (0, 41 ] and every multiplier λ ≥ 1 satisfying (λ + 1)τ ≤ 1, the zero-field symmetric
four-cycle functional satisfies the completely elementary (computer-free) lower bound
(λτ )2
1
τ−
Λ4cyc (J, λ; 0, 0) ≥ 1 − λ +
− Csym (τ ) λτ 2 ,
2
24(1 − τ )


(3)

where
Csym (τ ) :=

(1 + cE (τ )τ )2
1
3
,
+ 1
+ √
2 8 1 − τ 2 4 2 − τ − cE (τ )τ 2

3
cE (τ ) := √
.
4 1 − τ2

In particular, for small-J zero-field plaquettes
(τ → 0, λτ → β), (3) proves purely analytically
√
that Λ4cyc (J, λ; 0, 0) > 0 for all β < 168 − 12 ≈ 0.96148. (We emphasize that Theorem 1.2
bounds the zero-field slice h1 = h2 = 0 of the plaquette functional, giving the analytic threshold
of this computer-free relaxation; full-model curvature κEM via Theorem 1.1 requires the all-field
infimum over (h1 , h2 ) ∈ R2 , established next.)
Theorem 1.3 (Universal All-Graph, Heterogeneous-Coupling, All-Field Entropic Ricci Curvature). Let G = (V, E) be any finite graph on n vertices with arbitrary symmetric heterogeneous
signed coupling matrix J = (Jij )i,j∈V (Jii = 0, covering ferromagnetic, antiferromagnetic, diluted,
and frustrated spin-glass models) and arbitrary external magnetic field hext ∈ Rn .
(a) Bounded-degree continuous-range theorem: Whenever maxi∈V degG (i) ≤ d
and max{i,j}∈E tanh |Jij | ≤ τ0 for any fixed-λ entry (d, τ0 , κ0 ) in Table 2, we have
κEM (Ising(G, J, hext ), QHB ) ≥ κ0 > 0. In particular, over the entire continuous coupling
range 0 ≤ |Jij | ≤ J0 :
• ∆ ≤ 4 (including 2D Z2 ): all |Jij | ≤ 0.128 (Dtanh ≤ 0.5092, +1.8% in Dtanh vs. [3])
=⇒ κEM ≥ 0.002;
• ∆ ≤ 6 (including 3D Z3 ): all |Jij | ≤ 0.093 (Dtanh ≤ 0.5564, +11.3% in Dtanh )
=⇒ κEM ≥ 0.005;
• ∆ ≤ 8 (including 4D Z4 ): all |Jij | ≤ 0.074 (Dtanh ≤ 0.5909, +18.2% in Dtanh )
=⇒ κEM ≥ 0.002;
• ∆ ≤ 12 (including 6D Z6 ): all |Jij | ≤ 0.052 (Dtanh ≤ 0.6234, +24.7% in Dtanh )
=⇒ κEM ≥ 0.002.
(b) General heterogeneous graph theorem: Whenever Dtanh (J) := maxi∈V j̸=i tanh |Jij |
satisfies Dtanh (J) ≤ β0 and max{i,j}∈E tanh |Jij | ≤ τ0 for any fixed-β0 entry (β0 , τ0 , κ0 ) in
Table 2 (with no degree bound on G), we have
P

κEM Ising(G, J, hext ), QHB


≥ κ0 > 0.

(4)

Specifically, (β0 , τ0 ) = (0.640, 0.0280) gives κEM ≥ 0.002, (0.700, 0.0070) gives κEM ≥ 0.002,
(0.710, 0.0025) gives κEM ≥ 0.001, and (0.715, 0.0008) gives κEM ≥ 0.001 (+43.0% over [3]).
4


Corollary 1.4 (Uniform-in-n All-Field Curie–Weiss Curvature and Functional Inequalities).
For the Curie–Weiss Ising model CWn,β with Jij = ±β/n (i ̸= j) and arbitrary external field
hext ∈ Rn :
(i) Uniformly for ALL n ≥ 2 and ALL β ∈ [0, 0.640] (2.26× [5] and +28.0% over [3]),
κEM (CWn,β , hext ) ≥ 0.002 > 0.
(ii) Asymptotic size regimes: κEM (CWn,β , hext ) ≥ 0.002 for all n ≥ 100, β ∈ [0, 0.700]
(+40.0%); κEM ≥ 0.001 for all n ≥ 284, β ∈ [0, 0.710] (+42.0%); and κEM ≥ 0.001 for all
n ≥ 894, β ∈ [0, 0.715] (2.52× [5] and +43.0% over [3]).
Under any regime of Theorem 1.3 or Corollary 1.4, rate-1-per-site heat-bath Glauber dynamics
immediately satisfies αMLSI ≥ 2κ0 , λ1 ≥ κ0 , and W22 (µ, π) ≤ κ20 Entπ (µ) uniformly over all
hext ∈ Rn and all coupling signs [4].
Theorem 1.5 (Parameter-Free Uniform-Measure Upper Bound and Critical Collapse of
Curie–Weiss). Consider the ferromagnetic Curie–Weiss model CWn,β (Jij = β/n for all
i ̸= j, hext = 0) with rate-1-per-site heat-bath Glauber dynamics. Evaluating the Erbar–Maas
Bochner quotient at the single parameter-free test pair ρ(σ) = πβ (σ)−1 (corresponding to the
P
uniform measure µ ≡ 2−n on {−1, +1}n ) and ψ(σ) = ni=1 σi yields an exact Rayleigh quotient
Rn (β) ≥ κEM (CWn,β ) satisfying, for every β ≥ 0,
β − 13 β 2 + 23 β 3
1
κEM (CWn,β ) ≤ Rn (β) = (1 − β) +
+ Oβ 2 .
n
n


(5)

Consequently:
(i) Sharp Supercritical Negativity: For every β > 1, there exists n0 (β) such that
κEM (CWn,β ) < 0 for all n ≥ n0 (β); indeed lim supn→∞ κEM (CWn,β ) ≤ 1 − β < 0.
√
(ii) Critical Collapse Upper Bound and Ω( n) Separation from λ1 : At the ferromagnetic critical point β = 1,
κEM (CWn,1 ) ≤

4
1
+O 2 .
3n
n


(6)

Compared against the critical spectral gap λ1 (CWn,1 ) = Θ(n−1/2 ) [2] (in rate-1-per-site
time), whether κEM (CWn,1 ) remains positive of order O(n−1 ) or becomes negative, it lies
√
at least a factor Ω( n) below λ1 (CWn,1 ): lim supn→∞ n1/2 κEM (CWn,1 )/λ1 (CWn,1 ) < ∞
and κEM (CWn,1 )/λ1 (CWn,1 ) ≤ O(n−1/2 ).

2

Preliminaries and Fractional Four-Cycle Decomposition

2.1

Discrete Entropic Ricci Curvature of Heat-Bath Glauber Dynamics

Definition 2.1 (Rate-1-Per-Site Heat-Bath Glauber Dynamics and Logarithmic Mean). For the
Ising Gibbs measure π(σ) = Z −1 e−H(σ) on Ω = {−1, +1}n with Hamiltonian (1), let σ (i) denote
the configuration obtained by flipping spin σi 7→ −σi . The rate-1-per-site heat-bath Glauber
generator is
(Lf )(σ) =

n
X

QHB (σ, σ (i) ) f (σ (i) ) − f (σ) ,

QHB (σ, σ (i) ) =


i=1

5

1
,
1 + exp H(σ (i) ) − H(σ)


Table 1: Comparison of rigorous all-external-field, continuous-range positive entropic Ricci
curvature thresholds across Ising geometries against Fathi–Maas (2016) (β < 12 W0 (1) ≈ 0.2836,
zero field) and Erbar–Henderson–Menz–Tetali (2017) (Dtanh < 0.50, all fields). Every entry
in the fourth column holds over the entire continuous range of couplings, all heterogeneous
magnitudes and signs, and all hext ∈ Rn via Theorem 1.3 and Corollary 1.4; percentage gains
are measured strictly in Dtanh (relative to 0.50).
Ising Geometry / Class

Fathi–Maas (2016)

EHMT (2017)

This work (full range)

Dtanh Gain vs. EHMT

—
—
—
—
β < 0.2836
β < 0.2836
β < 0.2836

Dtanh < 0.50 (J < 0.1257)
Dtanh < 0.50 (J < 0.0835)
Dtanh < 0.50 (J < 0.0626)
Dtanh < 0.50 (J < 0.0417)
β < 0.500
β < 0.500
β < 0.500

|Jij | ≤ 0.128 (Dtanh ≤ 0.5092)
|Jij | ≤ 0.093 (Dtanh ≤ 0.5564)
|Jij | ≤ 0.074 (Dtanh ≤ 0.5909)
|Jij | ≤ 0.052 (Dtanh ≤ 0.6234)
β ∈ [0, 0.640] (2.26× FM)
β ∈ [0, 0.700] (2.47× FM)
β ∈ [0, 0.715] (2.52× FM)

+1.8%
+11.3%
+18.2%
+24.7%
+28.0%
+40.0%
+43.0%

∆ ≤ 4 (2D Z2 )

∆ ≤ 6 (3D Z3 )
∆ ≤ 8 (4D Z4 )
∆ ≤ 12 (6D Z6 )
CWn,β , all n ≥ 2
CWn,β , all n ≥ 100
CWn,β , all n ≥ 894

which satisfies detailed balance π(σ)QHB (σ, σ (i) ) = π(σ (i) )QHB (σ (i) , σ). For a, b > 0, the
logarithmic mean θ(a, b) and its partial derivatives are
θ(a, b) :=

Z 1
0

a1−s bs ds =

b−a
ln b − ln a

(a ̸= b),

θ(a, a) = a,

u
and θ1 (a, b) := ∂a θ(a, b), θ2 (a, b) := ∂b θ(a, b). Setting u := 12 ln(b/a) ∈ R and sh(u) := sinh
u
(sh(0) = 1), we have the scale-invariant 1-variable formulas
√
θ(a, b) = ab sh(u),

θ1 (u) := θ1 (e−u , eu ) =

e2u − 1 − 2u
,
4u2

θ2 (u) := θ2 (e−u , eu ) =

2u − 1 + e−2u
,
4u2

(7)

satisfying S(u) := θ1 (u) + θ2 (u) = sh(u)2 , Euler’s identity e−u θ1 (u) + eu θ2 (u) = sh(u), and the
Langevin skew identity
L(u) := coth u −

1
eu θ2 (u) − e−u θ1 (u)
sh′ (u)
=
=
∈ (−1, 1).
u
sh(u)
sh(u)

(8)

Following Erbar and Maas [4, Theorem 4.5], the discrete Dirichlet action A(ρ, ψ) and discrete
Bochner functional B(ρ, ψ) for a positive density ρ : Ω → (0, ∞) and potential ψ : Ω → R are
defined (with the 12 normalization so that an uncoupled single spin has B = A, i.e., κEM = 1) by
A(ρ, ψ) :=

n
2
1 XX
π(σ)QHB (σ, σ (i) ) θ(ρ(σ), ρ(σ (i) )) ∇i ψ(σ) ,
2 σ∈Ω i=1

B(ρ, ψ) := −
+

(9)

1X
π(σ)QHB (σ, σ (i) ) θ(ρ(σ), ρ(σ (i) )) ∇i ψ(σ) ∇i (Lψ)(σ)
2 σ,i


1X
π(σ)QHB (σ, σ (i) ) θ1 (ρ(σ), ρ(σ (i) ))(Lρ)(σ)
4 σ,i


2

+ θ2 (ρ(σ), ρ(σ (i) ))(Lρ)(σ (i) ) ∇i ψ(σ) ,

(10)

where ∇i f (σ) := f (σ (i) ) − f (σ). The entropic Ricci curvature is
κEM (π, QHB ) =

B(ρ, ψ)
.
ρ>0, ψ nonconstant A(ρ, ψ)
inf

6

(11)


2.2

Proof of Theorem 1.1

n
(j)
Proof of Theorem 1.1. Expanding (Lψ)(σ) =
j=1 QHB (σ, σ )∇j ψ(σ) and (Lρ)(σ) =
Pn
(j)
j=1 QHB (σ, σ )∇j ρ(σ) in (10) and separating j = i from j ̸= i gives the exact decomposition

P

B(ρ, ψ) =

n
X
(i)

Bdiag (ρ, ψ) +

i=1

(i,j)
Bcross
(ρ, ψ),

X

A(ρ, ψ) =

n
X

A(i) (ρ, ψ).

i=1

1≤i<j≤n

Step 1: Exact single-site diagonal density. Fix an undirected flip edge {σ− , σ+ } at site
i with (ρ− , ρ+ ) = (a, b), local field h, and jump probability p := QHB (σ− , σ+ ) = 1+e1−2h (so
QHB (σ+ , σ− ) = 1 − p). Then ∇i (Li ψ) = −∇i ψ and, using Euler’s identity aθ1 + bθ2 = θ(a, b),
p θ1 (a, b)(b − a) − (1 − p)θ2 (a, b)(b − a) = (1 − p)a + pb θ1 (a, b) + θ2 (a, b) − θ(a, b)


= mp (a, b)S(u) − θ(a, b),
where mp (a, b) := (1 − p)a + pb is the weighted arithmetic mean. Substituting into (10) yields
the exact diagonal density on each undirected edge (with weight wi = π(σ− )p):
Φp (a, b) :=

1
1
θ(a, b) + mp (a, b) S(u).
2
2

(12)

By Lemma 3.5 (32), every single-site edge satisfies Φp(h) (a, b) ≥ ( 12 + 12 sech h)θ(a, b) ≥ 12 θ(a, b)
(i)

for all a, b > 0 and all h ∈ R. Consequently, Bdiag (ρ, ψ) ≥ 12 A(i) (ρ, ψ) holds unconditionally at
every site i ∈ V .
Step 2: Non-adjacent pairs (Jij = 0) are always nonnegative. Suppose Jij = 0. Fixing
σ\{i,j} , the conditional probabilities of σi , σj factorize on the four-cycle □ = {00, 10, 01, 11},
so all four corner weights are equal: c00 = c10 = c01 = c11 =: c. Letting gB = ψ10 − ψ00 ,
gT = ψ11 − ψ01 , gL = ψ01 − ψ00 , gR = ψ11 − ψ10 with curl ω := gT − gB = gR − gL and
(a, b, c, d) = (ρ00 , ρ10 , ρ01 , ρ11 ), direct expansion yields
 2

c
ch
(i,j)
2
cθ1,B + dθ2,B − θT gB
+ aθ1,T + bθ2,T − θB gT2
Bcross
=
(θ
+
θ
+
θ
+
θ
)ω
+
B
T
L
R
□
2
2
i
2
+ bθ1,L + dθ2,L − θR gL2 + aθ1,R + cθ2,R − θL gR
.


By concavity and 1-homogeneity of θ on R2>0 , cθ1,B + dθ2,B ≥ θ(c, d) = θT (and symmetrically
(i,j)
on all four edges), hence Bcross ≥ 0 pointwise whenever Jij = 0 (recovering [4, Lemma 2.5]).
Step 3: Fractional edge-weight splitting. For each vertex i ∈ V , let αi0 := 1 −

j̸=i αij ≥ 0.
(i)
(i)
For any κ ≤ κrem , Step 1 guarantees αi0 (Bdiag − κA ) ≥ 0 (since either αi0 = 0 for all i or
κ ≤ 12 ). Dropping all Jij = 0 pairs (Step 2) and distributing fraction αij of sites i and j to each

P

interacting pair {i, j} yields

B(ρ, ψ) − κA(ρ, ψ) ≥

X

X h

αij

{i,j}:Jij ̸=0

i

−1 □
□
Bdiag
+ αij
Bcross − κ A□ ,


σ\{i,j}

□ , B□
2
where A□ , Bdiag
cross are evaluated on the four-state cube {(σi , σj ) ∈ {−1, +1} } with conditional coupling Jij and conditional local fields h1 = hi (σ\{i,j} ), h2 = hj (σ\{i,j} ). Defining

Λ4cyc (J, λ; h1 , h2 ) :=

□ (ρ, ψ) + λ B □ (ρ, ψ)
Bdiag
cross
□
4
A (ρ, ψ)
ρ∈R>0 , ψ nonconstant

inf

yields (2).
7

(13)


Step 4: Exact gauge invariance. Flipping spin σ2 7→ −σ2 on the four-cycle maps (J, h1 , h2 ) 7→
(−J, h1 , −h2 ), swaps (00, 10) ↔ (01, 11) (so (a, b) ↔ (c, d) and (c00 , c10 ) ↔ (c01 , c11 )), swaps
edges B ↔ T (with gB ↔ gT ), and reverses the orientation of edges L, R (with gL 7→ −gL ,
□
□
gR 7→ −gR , and θ1,L ↔ θ2,L , θ1,R ↔ θ2,R ). Both A□ and Bdiag
are manifestly invariant; B1,cross
is
invariant by the exact polynomial identity gauge_invariance_B1 (Lean 4.36.0); and every term
□
of B2,cross
in (22) is invariant because B and T swap roles while on L (resp. R) both gL2 = (−gL )2
and c00 θ1,L (b − a) + c01 θ2,L (d − c) map identically to c01 θ2,L (d − c) + c00 θ1,L (b − a). This proves
Λ4cyc (−J, λ; h1 , h2 ) = Λ4cyc (J, λ; h1 , −h2 ), so we assume J > 0 without loss of generality.
Step 5: Exact rational (t1 , t2 , τ ) parameterization and No-c∗ four-corner identity. On
the four-cycle {(s1 , s2 ) ∈ {−1, +1}2 } with H(s1 , s2 ) = −Js1 s2 − h1 s1 − h2 s2 , set t1 = tanh h1 ,
t2 = tanh h2 , τ = tanh J, and Γ := (4Z cosh J cosh h1 cosh h2 )−1 > 0. Using e±hk = cosh hk (1 ±
)(1+t1 )
1
= (1−τ
tk ) and pB = 1+e−2(h
2(1−t1 τ ) (and similarly for pT , pL , pR ), direct algebra yields the
1 −J)
exact rational weights
1−τ
,
(1 − t1 τ )(1 − t2 τ )
1+τ
c01 = Γ
,
(1 + t1 τ )(1 − t2 τ )
2Γ
,
wB =
(1 + t2 )(1 − t1 τ )
2Γ
wL =
,
(1 + t1 )(1 − t2 τ )

1+τ
,
(1 − t1 τ )(1 + t2 τ )
1−τ
c11 = Γ
,
(1 + t1 τ )(1 + t2 τ )
2Γ
wT =
,
(1 − t2 )(1 + t1 τ )
2Γ
wR =
.
(1 − t1 )(1 + t2 τ )

c00 = Γ

c10 = Γ

(14)

(15)

10
11
01
11
Define the edge-averaged corner weights cB := c00 +c
, cT := c01 +c
, cL := c00 +c
, cR := c10 +c
,
2
2
2
2
the jump-probability differences

∆qk :=

τ (1 − t2k )
sinh(2J)
=
cosh(2hk ) + cosh(2J)
1 − t2k τ 2

(k = 1, 2),

and the edge skew parameters
τB :=

τ (1 − t2 )
,
1 − t2 τ 2

τT :=

τ (1 + t2 )
,
1 + t2 τ 2

τL :=

τ (1 − t1 )
,
1 − t1 τ 2

τR :=

τ (1 + t1 )
.
1 + t1 τ 2

(16)

Exact polynomial identities (formalized in Lean 4.36.0 as rational_corner_diff_B,
rational_corner_avg_B, balanced_corner_sum_identity) give
c10 − c00 = wB ∆q2 ,

c01 − c11 = wT ∆q2 ,

c01 − c00 = wL ∆q1 ,

c10 − c11 = wR ∆q1 ,

(17)

whence (wB + wT )∆q2 = (c10 + c01 ) − (c00 + c11 ) = (wL + wR )∆q1 , together with the exact
corner-skew and curl-ratio identities
c00 = (1 − τB )cB ,
∆q2 wB = 2τB cB ,

c10 = (1 + τB )cB ,
∆q2 wT = 2τT cT ,

c01 = (1 + τT )cT ,

c11 = (1 − τT )cT ,

(18)

∆q1 wL = 2τL cL ,

∆q1 wR = 2τR cR .

(19)

2τ
2
Note that 0 ≤ τe ≤ 1+τ
2 = tanh(2J) uniformly on [−1, 1] .
Finally, applying the exact four-corner identities four_corner_B1_decomposition and
□
□
□
four_corner_no_cstar_identity (Lean 4.36.0) to Bcross
= B1,cross
+ B2,cross
yields the exact No-c∗ Bregman–Langevin representation:
□
Bcross
=

1
(CH + CV )ω 2 + B1,off + B2,H + B2,V ,
2

8

(20)


where CH := cB θB + cT θT , CV := cL θL + cR θR ,
1
1
B1,off := − ∆q2 (wB θB gB + wT θT gT )(gL + gR ) − ∆q1 (wL θL gL + wR θR gR )(gB + gT ),
2
2

1
1
2
2
B2,H := XB gB
+ XT gT2 ,
B2,V := XL gL2 + XR gR
,
2
2

(21)
(22)

with exact edge Bregman–Langevin coefficients
XB := (cB − cT )θT + cB θT HτB (uB , uT ) − cB τB θB L(uB ),

(23)

XT := −(cB − cT )θB + cT θB H−τT (uT , uB ) + cT τT θT L(uT ),

(24)

and symmetrically for XL , XR (swapping (B, T ) ↔ (L, R) and t1 ↔ t2 ), where the dimensionless
Bregman–Langevin kernel is
Hτ (u, v) :=

(1 − τ )e−v θ1 (u) + (1 + τ )ev θ2 (u)
− 1.
sh(v)

(25)

Indeed, on edge B we have c00 θ1,B (c − a) + c10 θ2,B (d − b) = cB θT (1 + HτB (uB , uT )) − cB θB (1 +
τB L(uB )), and adding cB (θB −θT )+(cB −cT )θT from four_corner_no_cstar_identity cancels
±cB θB and ±cB θT identically to give (23); identically for XT , XL , XR .

3

Elementary Book Lemmas and Zero-Field Theorem (Proof of
Theorem 1.2)

We establish five self-contained elementary lemmas (Book Lemmas A–E, zero computer assistance)
and prove Theorem 1.2.
Lemma 3.1 (Book Lemma A: Curl-Orthogonal Cauchy–Schwarz). Let 0 ≤ xB ≤ mB , 0 ≤ xT ≤
mT , and mL , mR ≥ 0 satisfy M := mB + mT = mL + mR > 0. Let gB , gT , gL , gR ∈ R satisfy
gT − gB = gR − gL = ω. Then for every b1 > 0,
(xB gB + xT gT )(gL + gR ) ≤


1+

1
b1
2
2
(xB gB
+ xT gT2 ) + (mL gL2 + mR gR
) + (xB + xT )ω 2 .
2b1
2


2 + x g 2 , G := m g + m g ,
Proof. Let S := xB gB + xT gT , XH := xB + xT ≤ M , AH := xB gB
T T
V
L L
R R
2
2
and MV := mL gL + mR gR . Using the identity M (gL + gR ) = 2GV + (mL − mR )ω, we have
mL −mR
V
Sω. By Cauchy–Schwarz, S 2 ≤ XH AH ≤ M AH and G2V ≤ M MV
S(gL + gR ) = 2SG
M +
M
V
(weighted_pythagoras in Lean 4.36.0), so 2SG
≤ AH + MV . Since |mL − mR | ≤ M , AM–
M
√
|mL −mR |
1
GM yields
|Sω| ≤ XH AH |ω| ≤ 2b1 AH + b21 XH ω 2 . Adding the two bounds proves
M
Lemma 3.1 (constructively verified in Lean 4.36.0 as book_lemma_A_half).

Lemma 3.2 (Book Lemmas B and B’: All-Positive Maclaurin Bounds). For every u ∈ R (with
u = 0 by continuity) and all a, b > 0 with m = a+b
2 and θ = θ(a, b):
cosh u − sh(u)
,
3 sh(u)

m(a, b) S(u) − 1
sinh(2u)
u
2
3 L(u) ≤
−
=
,
2u
tanh u
θ(a, b)


tanh u
2L(u)2 ≤ 1 −
1 + |L(u)| ,
u

2
(b − a) ≤ 12 m(a, b) m(a, b) − θ(a, b) .
|L(u)| ≤

|u|
,
3

L(u)2 ≤

9

(26)
(27)
(28)
(29)


Proof. By evenness assume u > 0. Proof of (26)–(27): First, L′ (x) = x12 − sinh12 x ≤ 13 for all
x ∈ R because clearing 3x2 sinh2 x gives
x sinh x − 3 sinh x + 3x =
2

2

2

2


∞
X
22n−3 2n(2n − 1) − 12

(2n)!

n=2

x2n ≥ 0,

with every term nonnegative since 2n(2n − 1) ≥ 12 for n ≥ 2. Integrating over [0, u] yields
u−sh(u)
0 ≤ L(u) ≤ u/3, and since coshsh(u)
= uL(u), multiplying by L(u) gives L(u)2 ≤ u3 L(u) =
cosh u−sh(u)
. For (27), note that m/θ = u/ tanh u and S(u) − 1 = (sinh2 u − u2 )/u2 , so
3 sh(u)

m(S(u) − 1)
sinh2 u − u2
sinh(2u)
u
=
=
−
.
θ
u tanh u
2u
tanh u
Since sinh2 u − u2 = 12 (cosh(2u) − 1) − u2 =

22n−1 2n
≥ 13 u4 and u/ tanh u ≥ 1, we obtain
n=2 (2n)! u

P∞

sinh2 u − u2
u4 /3
u2
u
u2
≥
=
·
≥
≥ 3L(u)2 .
u tanh u
u tanh u
3 tanh u
3
Proof of (28): Setting z := 2u > 0 and clearing z 2 (ez − 1)2 (ez + 1) reduces (28) to e2z −
P
2n −3n+2 n
(3z − 2)ez − (z + 3) = ∞
z > 0 (maclaurin_book_lemma_B_prime in Lean 4.36.0).
n=3
n!
Proof of (29): Dividing by ab reduces (29) to
∞
3
1X
2(k − 1)
u cosh(2u) + 2u − sinh(2u) =
(2u)2k+1 > 0
2
2 k=2 (2k + 1)!

(maclaurin_book_lemma_F_edge in Lean 4.36.0).
Lemma 3.3 (Book Lemma C: Exact Second-Argument Bregman–Langevin Bound). For all
u, v ∈ R and every τ ∈ (−1, 1),
Hτ (u, v) ≥ τ L(v) − cC (τ ) τ 2 ,

cC (τ ) :=

1
.
3(1 − τ 2 )

(30)

Proof. Set ã := (1 − τ )e−v > 0, b̃ := (1 + τ )ev > 0, and δ := atanh τ . By concavity and
1-homogeneity of θ on R2>0 ,
p

(1−τ )e−v θ1 (u)+(1+τ )ev θ2 (u) = θ1 (e−u , eu ) ã+θ2 (e−u , eu ) b̃ ≥ θ(ã, b̃) = 1 − τ 2 sh(v +δ).
√
v
gives
Using 1 − τ 2 sinh(v + δ) = sinh v + τ cosh v and dividing by sh(v) = sinh
v
Hτ (u, v) ≥

v
δ − τ + τ δ L(v)
(1 + τ coth v) − 1 = τ L(v) −
.
v+δ
v+δ

Since L(−δ) = −L(δ) = −( τ1 − 1δ ) = − δ−τ
τ δ , the remainder is an exact difference quotient of L:
δ − τ + τ δ L(v)
L(v) − L(−δ)
τδ
= τδ
≤ τ δ sup L′ (ξ) =
.
v+δ
v − (−δ)
3
ξ∈R
Because τ δ =

τ 2k+2
τ2
k=0 2k+1 ≤ 1−τ 2 for all τ ∈ (−1, 1), this yields (30).

P∞

Lemma 3.4 (Book Lemma E: Exact First-Argument Bregman–Langevin Bound). For all
u, v ∈ R and every τ ∈ [− 12 , 21 ],
Hτ (u, v) ≥ τ L(u) − cE (τ ) τ 2 ,

3
3
cE (τ ) := √
≤
.
2
4(1 − τ 2 )
4 1−τ
10

(31)


Proof. By the symmetry H−τ (u, v) = Hτ (−u, −v) and L(−u) = −L(u), assume τ ∈ (0, 12 ]. Set
a := L(u) ∈ (−1, 1), α := atanh a, δ := atanh τ , and w := v − u ∈ R. Using e−u θ1 (u) = sh(u) 1−a
2
and eu θ2 (u) = sh(u) 1+a
2 , we write
Hτ (u, u + w) + 1 = (1 + τ a)

sh(u) cosh(w + α + δ)
,
sh(u + w) cosh(α + δ)

a+τ
since 1+τ
a = tanh(α + δ). Next, observe that for all x ∈ R,

1
d
L′ (x)
≤ ,
atanh L(x) =
2
dx
1 − L(x)
3
because 1 − L(x)2 = x2 L(x) + L′ (x), so 3L′ (x) ≤ 1 − L(x)2 ⇐⇒ L′ (x) ≤ L(x)
x , which holds via
2n−1

(n−1) 2n
∞ 2
1
′
the all-positive Maclaurin expansion L(x)
x ≥ 0. Integrating
n=2
x −L (x) = x2 sinh2 x
(2n)!
t
from u to u + t gives L(u + t) ≤ tanh( 3 + α) for t ≥ 0 and the reverse for t ≤ 0; integrating
from 0 to w yields

P

ln

sh(u + w)
=
sh(u)

Z w
0

L(u + t) dt ≤

Z w
0

tanh


cosh( w3 + α)
t
+ α dt = 3 ln
3
cosh α


∀w ∈ R.

Exponentiating, setting s := w/3, T := tanh s ∈ (−1, 1), and cancelling (1+τ a) via cosh(3s+α+δ)
cosh(α+δ) =
cosh(3s+α)+τ sinh(3s+α)
yields the exact rational lower bound
cosh α(1+aτ )

Hτ (u, u + 3s) − τ a ≥

i
1 − a2 h
2
2
2
T
=: E(a, T, τ ).
(3
+
aT
)T
+
τ
3
+
3aT
+
(1
+
a
)T
(1 + aT )3

If T ≥ 0, then E(a, T, τ ) ≥ 0 trivially. Assume T = −x with x ∈ (0, 1) and substitute
x
1
y := 1−ax
∈ (0, 1−a
), which clears the denominator identically:
E(a, −x, τ ) = (1 − a2 ) f (y),

f (y) := 3(1 − τ a)y 2 − 3τ y + 2a − τ (1 + a2 ) y 3 .


Case 1: 2a − τ (1 + a2 ) ≥ 0. Dropping the nonnegative y 3 term gives (1 − a2 )f (y) ≥ −(1 −
2
3τ 2
2
2
2
2
√3τ
a2 ) 4(1−τ
a) ≥ − 4 1−τ 2 , using (1 − τ a) − (1 − τ )(1 − a ) = (a − τ ) ≥ 0 =⇒ 1 − τ a ≥
√
1 − τ 2 (1 − a2 ).
)
1
Case 2: c := τ (1 + a2 ) − 2a > 0. At T = −1 (y = 1−a
), E(a, −1, τ ) = 4(1−τ
− (1 + τ a).
(1−a)2
d
Since da
[(1 − a)2 (1 + τ a)] = (1 − a)(−2 + τ − 3τ a) ≤ (1 − a)(4τ − 2) ≤ 0 for all τ ∈ (0, 21 ] and
1
a ∈ [−1, 1], we have (1 − a)2 (1 + τ a) ≤ 4(1 − τ ), so f ( 1−a
) ≥ 0. Since f (0) = 0, f ′ (0) = −3τ < 0,
1
′′
and f (y) = 6(1 − τ a) − 6cy is decreasing, the unique minimum of f on [0, 1−a
] is the smaller
2
root y∗ of cy∗ − 2(1 − τ a)y∗ + τ = 0. Its discriminant is identically independent of a:

(1 − τ a)2 − cτ = (1 − τ a)2 − τ τ (1 + a2 ) − 2a ≡ 1 − τ 2 .


τ√
Hence y∗ = (1−τ a)+
, and using cy∗2 = 2(1 − τ a)y∗ − τ gives
1−τ 2

(1 − a2 )f (y∗ ) = − √

τ2
(1 − a2 )(r + 2)
·
,
(r + 1)2
1 − τ2

1 − τa
r := √
≥ 1 − a2 > 0.
1 − τ2

r+2
3
2
Since 1 − a2 ≤ min(r, 1) and min(r, 1) (r+1)
2 ≤ 4 for every r > 0, we obtain (1 − a )f (y∗ ) ≥
2

, completing the proof.
− 4√3τ
1−τ 2

11


Lemma 3.5 (Book Lemma D: Diagonal Lower Bound and Large-Field m/θ Amplification). Let
p(h) := 1+e1−2h for h ∈ R. Then for all a, b > 0 and all h ∈ R:
1 1
Φp(h) (a, b) ≥
+ sech h θ(a, b),
2 2


mp(h) (a, b)
|h|
sech2 (h).
≥ max 1,
θ(a, b)
2


(32)
(33)

a+b
1
Moreover, at p± = 1±τ
2 (τ = tanh J ∈ (0, 1)) with m = 2 and u = 2 ln(b/a),

Φp± (a, b) ≥

1
1−τ
3(1 − τ )
θ(a, b) +
m(a, b) +
θ(a, b) L(u)2 .
2
2
2

(34)

u
Proof. Set u = 12 ln(b/a) and assume h ≥ 0 by (u, h) 7→ (−u, −h). Since mp(h) /θ = cosh(u+h)
cosh h sinh u
sinh u
sinh u
and Φp(h) /θ = 12 + 12 cosh(u+h)
≥ 1.
cosh h
u , (32) follows immediately from cosh(u + h) ≥ 1 and
u
2
For (33), divide by sech h:

mp(h) /θ
sech h
2

=

u cosh(u + h) cosh h
.
sinh u

2
2
2
cosh u
h
If u ≥ 0, cosh(u+h) ≥ cosh u cosh h gives ≥ usinh
u cosh h ≥ cosh h ≥ max(1, 2 ) (as 2 cosh h ≥
v
1 + cosh(2h) > h). If u = −v < 0 (v > 0), product-to-sum yields 2 sinh v (cosh(2h − v) + cosh v),
v/2
v)
≥ 1; furthermore, if 0 < v ≤ h then 2h − v ≥ h and t 7→ t/ sinh t
which is ≥ v(1+cosh
= tanh(v/2)
2 sinh v
h
h
h
h
v cosh v
v
≥ 2 tanh
is decreasing, so v cosh(2h−v)
2 sinh v
h > 2 , whereas if v ≥ h then 2 sinh v = 2 tanh v ≥ 2 tanh h > 2 .
1−τ
Finally, for (34), mp± (a, b) = m(1±τ tanh u) ≥ (1−τ )m, so Φp± ≥ 21 θ + 1−τ
2 m+ 2 m(S(u)−1),
and applying (27) gives (34).

3.1

Exact Convex-Combination Bregman Cancellation and Proof of Theorem 1.2

The following proposition is the key 3D-curl bridge underlying both Theorem 1.2 and Theorem 1.3:
it eliminates the opposite edge’s skew L(uT ) identically on the branch θB ≥ θT and absorbs the
ω ̸= 0 cross term via an exact Schur complement!
Proposition 3.6 (Exact Convex-Combination Bregman Cancellation and 3D Curl Schur
Bound). Fix any (t1 , t2 ) ∈ [−1, 1]2 , J > 0 with τe ≤ 12 for all e ∈ {B, T, L, R}, and any
curl-splitting fraction αH ∈ (0, 1). On the horizontal pair {B, T }, suppose θB ≥ θT and write
λ0 := θT /θB ∈ [0, 1]. Define
ξB (λ0 , uB ) := λ0 (cB − cT ) − (1 − λ0 )cB τB L(uB ) − λ0 cB cE (τB )τB2 ,

(35)

ξT (λ0 , uB ) := −(cB − cT ) − (1 − λ0 )cT τT L(uB ) − cT (1 − λ0 )cC (τT ) + λ0 cE (τT ) τT .
 2

(36)

If DSchur (λ0 , uB ) := (1 − αH )(cB + λ0 cT ) + ξT (λ0 , uB ) > 0 for all λ0 ∈ [0, 1], then for all
(gB , gT ) ∈ R2 with ω = gT − gB and all uB , uT ∈ R:
ξT (λ0 , uB )2
2
ξB + ξT − max
gB
.
λ0 ∈{0,1} DSchur (λ0 , uB )
!

2
XB gB
+ XT gT2 + (1 − αH )CH ω 2

≥ θB

(37)

Symmetrically, on the branch θT ≥ θB , the identical inequality holds with (B, T ) swapped and
L(uT ) negated (and identically on the vertical pair {L, R} with fraction αV ∈ (0, 1)).
Proof. On edge B, Book Lemma E (31) gives HτB (uB , uT ) ≥ τB L(uB ) − cE (τB )τB2 ; substituting
into (23) yields XB ≥ θB ξB (λ0 , uB ). On edge T , taking the exact convex combination of Book
12


Lemma C (30) (weight 1 − λ0 ) and Book Lemma E (31) (weight λ0 ) applied to H−τT (uT , uB )
yields
H−τT (uT , uB ) ≥ (1 − λ0 ) − τT L(uB ) − cC (τT )τT2 + λ0 − τT L(uT ) − cE (τT )τT2 .


Multiplying by cT θB and substituting into (24), the ±λ0 cT τT θB L(uT ) terms cancel identically
for every λ0 ∈ [0, 1] and every uB , uT ∈ R, leaving XT ≥ θB ξT (λ0 , uB ) with zero dependence on
2 + ξ g 2 + (1 − α )(c + λ c )ω 2 ) and minimizing the
uT ! Substituting gT = gB + ω into θB (ξB gB
0 T
T T
H
B
2.
positive-definite quadratic in ω gives the exact Schur complement θB (ξB + ξT − ξT2 /DSchur )gB
Finally, because both ξT (λ0 , uB ) and DSchur (λ0 , uB ) > 0 are affine in λ0 ∈ [0, 1], the perspective
function (x, y) 7→ x2 /y is jointly convex on R × (0, ∞), so its maximum over λ0 ∈ [0, 1] is attained
at an endpoint λ0 ∈ {0, 1}. This proves (37).
Proof of Theorem 1.2. At zero external field (h1 = h2 = 0, t1 = t2 = 0), (14)–(19) simplify to
1+τ
we = 2Γ, ce = Γ, ∆q1 = ∆q2 = τ , τe = τ , and pB = pL = 1−τ
2 , pT = pR = 2 . Dividing (13) by
2 + θ g2 , A = θ g2 + θ g2 ,
2Γ normalizes we = 1 and ce = 12 on all four edges. Set AH = θB gB
T T
V
L L
R R
2
2
2
2
MH = mB gB + mT gT , MV = mL gL + mR gR , XH = θB + θT , and XV = θL + θR .
Apply Proposition 3.6 with αH = αV = 12 (valid for all τ ∈ (0, 14 ] since cB = cT = 12 ,
|ξT | ≤ 21 (τ + cE (τ )τ 2 ) ≤ 12 (0.25 + 0.049) < 14 = (1 − αH )cB ). On the branch θB ≥ θT , (35)–(36)
give
ξB +ξT = −(1−λ0 )τ L(uB )−


1
λ0 cE (τ )+(1−λ0 )cC (τ )+λ0 cE (τ ) τ 2 ≥ −τ |L(uB )|−cE (τ )τ 2 ,
2
1

ξ2

(τ +c τ 2 )2

2

E
Eτ)
T
≤ 1 4− 1 (τ +c
τ 2 . Multiplying by λ2
and the Schur penalty is bounded by DSchur
= 2( (1+c
1
τ 2)
−τ −c τ 2 )
4

2

E

2

E

(from (22)), combining with the diagonal bound (34) from Lemma 3.5 on edge B, and completing
the square in |L(uB )| gives
3(1 − τ )
λτ
(λτ )2
L(uB )2 −
|L(uB )| ≥ −
,
2
2
24(1 − τ )
leaving a total Bregman+Schur penalty of at most


(λτ )2
(1+cE τ )2
1
2
24(1−τ ) + ( 2 cE (τ ) + 4( 1 −τ −cE τ 2 ) )λτ AH
2

(and symmetrically on θT ≥ θB and on {L, R}).
Next, absorb the off-diagonal term B1,off using the remaining free curl λ8 (XH + XV )ω 2
(α = 12 ). At h1 = h2 = 0, ∆q1 = ∆q2 = τ , cB = cT = cL = cR = w2B , and wB θB ≤ wB mB (so
xe := we θe ≤ me := we mpe with M = MH = MV ); applying Book Lemma A (Lemma 3.1) with
1
to both terms of (21) gives
b1 = 2τ
λ|B1,off | ≤

i
λτ h
1
(1 + τ )(AH + AV ) + (MH + MV ) + (XH + XV )ω 2 ,
2
4τ

where the curl term λ8 (XH + XV )ω 2 cancels identically! Hence
λ
λτ
λτ
(XH + XV )ω 2 + λB1,off ≥ − (MH + MV ) −
(1 + τ )(AH + AV ).
8
2
2
Finally, summing the remaining diagonal contribution 12 (AH + AV ) + 1−τ
2 (MH + MV ) with the
B1,off and Bregman+Schur bounds, and using MH ≥ AH , MV ≥ AV (valid since 1−τ2−λτ ≥ 0
when (λ + 1)τ ≤ 1), yields
□
□
Bdiag
+ λBcross
1 1 − τ − λτ λτ λτ 2
(λτ )2
cE (τ )
(1 + cE τ )2
≥
+
−
−
−
−
+
λτ 2 ,
1
A□
2
2
2
2
24(1 − τ )
2
4( 2 − τ − cE τ 2 )

!

which simplifies identically to (3). For τ → 0 with λτ → β, the right-hand side converges to
√
2
1 − β − β24 , whose unique positive root is 168 − 12 ≈ 0.96148.
13


4

Universal All-Field Curvature and Gap-Free 3D Curl Reduction (Proof of Theorem 1.3)

To prove Theorem 1.3 uniformly over the entire unbounded plane (h1 , h2 ) ∈ R2 without gridsampling gaps or singularities at |hk | → ∞, we combine Proposition 3.6 with an exact eight-line
3D curl absorption inequality and an algebraic (1 − t2k ) compactification onto [0, 1] × [−1, 1].

4.1

Exact 8-Line 3D Curl Absorption and Singularity-Free Compactification

Fix (t1 , t2 ) ∈ [0, 1] × [−1, 1] (covering all [−1, 1]2 by exact global spin-flip symmetry (t1 , t2 ) ↔
(−t1 , −t2 )) and curl-splitting fractions αH , αV ∈ (0, 1). Suppose that for chosen rational
parameters gH , gV ∈ (0, 12 ] and target κ ≥ 0, every edge e ∈ {B, T, L, R} satisfies the 1-variable
lower bound
ΦpB (u) − gH mpB (u)
− remBreg
− schurB (u)
B
θ(u)


λ
− max 0,
≥ aH , (38)
(cB − cT ) + (cB τB + cT τT )L(u)
2wB
for all u ∈ R, with the analogous bounds ≥ aH on edge T (sign flipped on L) and ≥ aV on edges
L, R, where
remBreg
:=
B

2

ξT (λ0 , u)/cB
λcB
schurB (u) :=
max
.
2wB λ0 ∈{0,1} DSchur (λ0 , u)/cB


λ
cB cE (τB )τB2 + cT cE (τT )τT2 ,
2wB

Here remBreg
upper-bounds the Proposition 3.6 Bregman remainder 2wλB cB cE (τB )τB2 + cT [(1 −
B

1
4
3
λ0 )cC (τT ) + λ0 cE (τT )]τT2 uniformly for all λ0 ∈ [0, 1] because cC (τ ) = 3(1−τ
2) ≤ 9 < 4 ≤
2τ0
1
√3
= cE (τ ) for all |τ | ≤ 21 (and every regime in Table 2 has τe ≤ 1+τ
2 < 0.26 < 2 ). Note
4 1−τ 2
0
2
τ (1+t2 )(t1 −t2 τ ) cB τB +cT τT
(1+t2 )(1−t1 t2 τ ) cB
2 )(1−t2 τ )
T
that every coefficient cBw−c
= (1+t
= τ(1+t
= (1+t
,
2 2 ,
2 2 , w
wB
2(1−t22 τ 2 )
B
B
1 τ )(1−t2 τ )
1 τ )(1−t2 τ )
(1+t2 )(1−t1 τ )(1+t2 τ 2 )
cT
and wB = 2(1+t τ )(1−t2 τ 2 ) is a smooth, bounded rational function on the entire closed square
1
2
[−1, 1]2 with zero singularities!

Proposition 4.1 (Exact 3D Curl Absorption and Opposite-Monotonicity Criterion). Assume
mpe (u)
mpe (u)
aH > κ, aV > κ, and let cmH := mine∈{B,T } inf u∈R θ(u)
, cmV := mine∈{L,R} inf u∈R θ(u)
. Set
D̃1 := (aH − κ) + gH cmH > 0, D̃2 := (aV − κ) + gV cmV > 0, and
ηH := 1 −
Define sk :=

λ∆q2 max(τB , τT )
,
4αH D̃1

ηV := 1 −

λ∆q1 max(τL , τR )
.
4αV D̃2

(39)

q

1 − t2k , tkc := 1−tτ2 τ 2 (k = 1, 2), the exact rescaled vertex ratios
k

res
rHV
:=


1 − |t2 |τ
1 + |t1 |τ

2

rVresH :=

,


1 − |t1 |τ
1 + |t2 |τ

2

(40)

,

max(0,|h1 |−J)
1−τ
2
and the factored m/θ constants ceff
) (1+|t
and ceff
2
H := max cmH /s1 , max(1,
V :=
2
1 |τ )
2


1−τ
2 |−J)
max cmV /s22 , max(1, max(0,|h
) (1+|t
2 . If ηH > 0, ηV > 0, and for every r̂ ∈ (0, ∞),
2
2 |τ )
2


√
f1 (r̂) + f2 (r̂) ≤ 2 ηH ηV ,

14

(41)


where
f1 (r̂) := r
f2 (r̂) := r

λs2 t2c
h

D̃1 aVs−κ
2 r̂ + gV max
2

res eff
ceff
V r̂, rV H cH

λs1 t1c
h

D̃2 aHs2−κ
+ gH max
r̂
1


ceff
res eff
H
r̂ , rHV cV

(strictly decreasing in r̂),

i

(strictly increasing in r̂),

i

(42)

(43)

then Λ4cyc (J, λ; h1 , h2 ) ≥ κ.
□ +λB □
Proof. After applying Proposition 3.6 and (38) on all four edges, what remains of Bdiag
cross −
□
κA is at least
λ
Q = WH + WV + (αH CH + αV CV )ω 2 + λB1,off ,
2
where Pe := (aH − κ)we θe + gH we mpe for e ∈ {B, T } (and with aV , gV for e ∈ {L, R}),
2 + P g 2 , W := P g 2 + P g 2 , P := P + P , and P := P + P .
WH := PB gB
T T
V
L L
R R
H
B
T
V
L
R
2

2

1. Cauchy–Schwarz on weighted edge sums: Setting SH := (wBPθBB ) + (wTPθTT ) and SV :=
√
2
(wL θL )2
+ (wRPθRR ) , Cauchy–Schwarz yields |wB θB gB + wT θT gT | ≤ SH WH and |wL θL gL +
PL
√
wR θR gR | ≤ SV WV .
R gR
2. P -orthogonal gradient-sum identity: Defining ŷ := PL gLP+P
, we have WV = PV ŷ 2 +
V
PL PR 2
PL −PR
2
PV ω ≥ PV ŷ (weighted_pythagoras) and the exact identity gL + gR = 2ŷ +
PV ω.
PL −PR
Since | PV | ≤ 1, it follows that

2 p
|gL + gR | ≤ √
WV + |ω|,
PV

and symmetrically

|gB + gT | ≤ √

2 p
WH + |ω|.
PH

3. Exact free-curl absorption: Substituting Steps 1–2 into (21) gives
s

λ|B1,off | ≤ λ ∆q2

SH
+ ∆q1
PV

s

SV
PH

!
p

WH WV
+

p
p
λ
λ
∆q2 SH WH |ω| + ∆q1 SV WV |ω|.
2
2
λ∆q 2 S

Absorbing the two |ω| terms into λ2 (αH CH + αV CV )ω 2 via AM–GM costs 8αH2CHH WH +
λ∆q12 SV
8αV CV WV . Using the exact curl-ratio identity (19) (∆q2 wB = 2τB cB , ∆q2 wT = 2τT cT )

and Pe ≥ D̃1 we θe (e ∈ {B, T }), we compute

wB θ B
wT θ T
λ∆q2 max(τB , τT )
2τB cB θB
+ 2τT cT θT
≤
,
PB
PT
4αH D̃1
√
√
and symmetrically for V , leaving ηH WH + ηV WV ≥ 2 ηH ηV WH WV !
λ∆q22 SH
λ∆q2
=
8αH CH
8αH CH


θ := w θ + w θ ,
4. Exact (1 − t2k ) rescaling and algebraic cancellation of s1 , s2 : Set MH
B B
T T
MVθ := wL θL + wR θR , MH := wB mpB + wT mpT , and MV := wL mpL + wR mpR . Expanding
MH = wB (1−pB )a+wB pB b+wT (1−pT )c+wT pT d and MV = wL (1−pL )a+wR (1−pR )b+
)(1−t1 )
(1−τ )(1+t1 )
wL pL c + wR pR d using (15) and 1 − pB = (1+τ
2(1−t1 τ ) , pB = 2(1−t1 τ ) (and analogously for
T, L, R), the exact vertex-wise ratios of s22 MH = (1 − t22 )MH to s21 MV = (1 − t21 )MV are

s22 wB (1 − pB )
1 − t2 τ 2
=
,
2
1 − t1 τ
s1 wL (1 − pL )


s22 wT (1 − pT )
1 − t2 τ 2
=
,
1 + t1 τ
s21 wL pL


s22 wB pB
1 + t2 τ 2
=
,
2
1 − t1 τ
s1 wR (1 − pR )


s22 wT pT
1 + t2 τ 2
=
.
1 + t1 τ
s21 wR pR


15


2

2 

1−|t2 |τ
1+|t2 |τ
Since a, b, c, d > 0 and all four ratios lie in 1+|t
, their weighted average
, 1−|t
1 |τ
1 |τ
satisfies
"
 
 #
1 + |t2 |τ 2
s22 MH
1 − |t2 |τ 2
,
,
∈
1 + |t1 |τ
1 − |t1 |τ
s21 MV


res s2 M
2
res 2
2
hence s22 MH ≥ rHV
1 V and s1 MV ≥ rV H s2 MH identically on [−1, 1] ! Moreover,
1−τ 2
2
eff
2
eff
Lemma 3.5 (33) gives 4pe (1 − pe ) = (1±tk τ )2 sk , so cmH ≥ cH s1 and cmV ≥ cV s22 pointwise.

θ ∈ (0, ∞), using S
θ
Setting r̂ := MVθ /MH
≤ MVθ /D̃2 , ∆q2 = s22 t2c ,
H ≤ MH /D̃1 , SV p
p
∆q1 =ps21 t1c , and cancelling s1 in p
∆q2 SH /PV and s2 in ∆q1 SV /PH identically yields
λ∆q2 SH /PV ≤ f1 (r̂) and λ∆q1 SV /PH ≤ f2 (r̂). Thus (41) implies Q ≥ 0.

4.2

Full-Range (βeff , τ ) Interval Certification and Proof of Theorem 1.3 and
Corollary 1.4

To certify entire continuous coupling ranges τ ∈ (0, τ0 ] down to τ → 0+ (covering arbitrary heterogeneous couplings and all system sizes n ≥ N0 simultaneously without assuming monotonicity
in J), we parameterize Proposition 4.1 by (βeff , τ ) := (λτ, τ ) and apply two exact algebraic
factorizations (both constructively verified in Lean 4.36.0):
1. τ -factored Schur identity (eliminating the 1/τ singularity as τ → 0+ ): Writing
1−t2
1+t2
τe = τ τ̃e with τ̃B = 1−t
2 , τ̃T = 1+t τ 2 (and symmetrically for L, R), the corner ratio
2τ
2
excess factors an exact power of τ (schur_delta_TB_identity):
cT
− 1 = τ δT B (t1 , t2 , τ ),
cB

δT B (t1 , t2 , τ ) :=

2(t2 τ − t1 )
(1 + t1 τ )(1 − t2 τ 2 )

(44)

(and symmetrically for cB /cT , cR /cL , cL /cR ). Consequently ξT (λ0 , u)/cB = τ ξ˜T (λ0 , u)
2
τ 2 ξ̃T
with ξ˜T = O(1) uniformly down to τ = 0, and the Schur penalty scales as λcB
=
2wB DSchur /cB
2
ξ̃T
Breg
cB
1
=
2 βeff τ wB DSchur /cB = O(βeff τ ), remaining completely regular at τ = 0! Likewise, remB

cB
cT
1
2
2
2 βeff τ wB cE (τB )τ̃B + wB cE (τT )τ̃T = O(βeff τ ).

2. Exact skew factorizations (eliminating interval wrapping at |tk | = 1): Setting uH := t1 − t2 τ and b12 := 1 − t1 t2 τ , the identities (skew_diff_minus_identity,
skew_diff_plus_identity)
b12 − uH = (1 − t1 )(1 + t2 τ ) ≥ 0,

b12 + uH = (1 + t1 )(1 − t2 τ ) ≥ 0

(45)

imply kH,1 ≥ kH,0 everywhere on [0, 1] × [−1, 1] × [0, 1) and rewrite the skew penalty in
three algebraically identical forms:
k0 + k1 L(u) = −(k1 − k0 ) + k1 1 + L(u) = (k1 + k0 ) − k1 1 − L(u) .


(46)

Taking the minimum of the interval upper bounds of all three forms eliminates all wrapping
near t1 = 1 (u → −∞, L → −1) and t1 = −1 (u → +∞, L → +1) across arbitrary
τ -intervals [τlo , τhi ].
Proof of Theorem 1.3. We verify the hypotheses of Theorem 1.1 by enclosing Proposition 4.1 over (t1 , t2 , τ ) ∈ [0, 1] × [−1, 1] × (0, τ0 ] in our AST-audited zero-float certifier
src/certify_ising_4cycle.py. Every step is auditable directly from the following explicit
enclosure rules:

16


• Fractional weight assignment (zero monotonicity assumption needed): In part (a)
P
(maxi degG (i) ≤ d, maxij tanh |Jij | ≤ τ0 ), set αij := d−1 for every {i, j} ∈ E, so j̸=i αij ≤
1, λij = d is constant, and (βeff , τ ) = (dτ, τ ) with τ ∈ (0, τ0 ]. In part (b) (Dtanh (J) ≤ β0 ,
tanh |Jij |
maxij tanh |Jij | ≤ τ0 ), set αij :=
for every {i, j} ∈ E with Jij ̸= 0. Then
β0
Dtanh (J)
1 P
≤ 1, and on every edge {i, j} the product λij τij =
j̸=i αij = β0
j̸=i tanh |Jij | ≤
β0
−1
αij tanh |Jij | ≡ β0 is identically constant regardless of coupling heterogeneity, while
τij ∈ (0, τ0 ]. In both cases, κ0 ≤ 0.005 < 21 = κrem .

P

• Explicit (t1 , t2 , τ ) box enclosures: Partition (0, τ0 ] into K subintervals [τm , τm+1 ]
(τ0′ = 0 < τ1 < · · · < τK = τ0 ) and run an adaptive quadtree on [0, 1] × [−1, 1]. On each
)(1+t1 )
box [t1,lo , t1,hi ] × [t2,lo , t2,hi ] × [τlo , τhi ]: (i) pB (t1 , τ ) = (1−τ
2(1−t1 τ ) satisfies ∂t1 pB > 0 and
)(1+t1 )
∂τ pB ≤ 0, giving exact endpoints [pB (t1,lo , τhi ), pB (t1,hi , τlo )], and pT (t1 , τ ) = (1+τ
2(1+t1 τ )
satisfies ∂t1 pT > 0, ∂τ pT ≥ 0, giving [pT (t1,lo , τlo ), pT (t1,hi , τhi )] (and identically for pL , pR );
(ii) all rational edge ratios, δT B , k0 , k1 , k1 − k0 , k1 + k0 , and remBreg are enclosed by
eff
standard interval arithmetic (iv_mul, iv_div_pos) using (44)–(45); (iii) ceff
H , cV use J ≤
Jhi := atanhub (τhi ) and |h1 | ≥ atanhlb (t1,lo ).

• All u ∈ R including complete |u| ≥ 8 tails of (38): On [−8, 8], 64 subintervals
[uk , uk+1 ] of width 14 (never straddling 0) yield exact monotone endpoint enclosures of
sh(u), S(u), e±u , L(u), and hence of every term of (38). On the negative tail u ≤ −8: since
−u +peu
mp (u)
(1−p)e|u|
S(u) ≥ S(8), L(u) ∈ [−1, −L(8)], and θ(u)
= (1−p)e
sinh(|u|)/|u| ≥ e|u| /(2|u|) = 2|u|(1 − p) ≥
16(1 − phi ), the complete edge functional (38) is lower-bounded by
1
+
2


1
S(8) − γ · 16(1 − phi ) − remBreg
− schur [−1, −L(8)] − pen [−1, −L(8)] ,
hi
2


where schur(I) maximizes over λ0 ∈ {0, 1} and L ∈ I, and pen(I) takes the minimum of the
mp (u)
three forms (46) over L ∈ I. Symmetrically, on u ≥ +8, θ(u)
≥ 16plo and L(u) ∈ [L(8), 1],
bounding every term of (38) explicitly.
• All r̂ ∈ (0, ∞): By opposite monotonicity of f1 (decreasing) and f2 (increasing),
supr̂∈[ra ,rb ] (f1 (r̂) + f2 (r̂)) ≤ f1 (ra ) + f2 (rb ) on every cell of a finite geometric partition of
[0, ∞] (including boundary boxes |tk | = 1 via the s1 , s2 cancellation in (42)–(43)).
• Zero black-box transcendentals and rounding control: An AST test (test_theorem3_
zero_transcendentals_in_box_loop) verifies that the Theorem 1.3 box certifier makes
zero calls to exp, ln, or tanh. The 65 grid nodes uk = k/4 are bracketed once at startup
using a 120-term exact Fraction Taylor polynomial for exp(±uk ), exp(±2uk ) with explicit
Lagrange remainder < 5 · 107 · 16121 /121! < 10−55 ; atanhlb (t) is a 60-term partial sum
P 2m+1
of the all-positive Maclaurin series
t
/(2m + 1); and atanhub (τ ) adds the exact
√
geometric tail τ 81 /(81(1 − τ 2 )). Every operation inside the box loop is +, −, ×, ÷, ·
in 50-digit Decimal arithmetic (correctly rounded to ≤ 0.5 × 10−49 relative error per
operation; with < 500 operations per box on operands bounded in [10−10 , 106 ], cumulative
rounding error is < 10−40 ), and every inequality is verified with an explicit conservative
guard margin Dguard = 10−30 —ten orders of magnitude above the worst-case rounding
budget.
All 12 full-range regimes in Table 2 terminate with 100% certified leaf boxes (44,187 boxes total),
yielding canonical certificate hash
CERT_SHA256 = 868b71a8b898c54e40ed187c90e3a87b885fda5b4304bf1958ae99ca90d89a73.

Applying Theorem 1.1 completes the proof.
17


Proof of Corollary 1.4. For CWn,β (Jij = ±β/n, degree d = n−1), Dtanh = (n−1) tanh(β/n) <
β and τ = tanh(β/n). Part (i) (all n ≥ 2, β ∈ [0, 0.640]):
• n ∈ {2, 3, 4}: Dtanh ≤ 3 tanh(0.640/4) = 3 tanh(0.16) < 0.476 < 0.50, so [3] gives
κEM ≥ 1 − 2Dtanh > 0.048 > 0.002;
• n = 5, 7, 9: ∆ = n − 1 ∈ {4, 6, 8} and |Jij | ≤ 0.640/n ∈ {0.128, 0.0914, 0.0711}, covered by
Theorem 1.3(a) (∆ ≤ 4, 6, 8);
• n = 6, 8: ∆ ∈ {5, 7} and τ ≤ tanh(0.640/n) < 0.1063, 0.0799, covered by the two fixed-λ
bridge entries in Table 2;
• n ∈ {10, 11, 12}: Dtanh ≤ 11 tanh(0.640/12) < 0.587 and τ ≤ tanh(0.064) < 0.0640,
covered by Table 2;
• n ∈ {13, . . . , 22}: Dtanh ≤ 21 tanh(0.640/22) < 0.612 and τ ≤ tanh(0.640/13) < 0.0493,
covered by Table 2;
• n ≥ 23: Dtanh < 0.640 and τ ≤ tanh(0.640/23) < 0.0280, covered by Theorem 1.3(b)
(β0 , τ0 ) = (0.640, 0.0280).
Part (ii): For n ≥ 100 and β ≤ 0.700, τ ≤ tanh(0.007) < 0.0070; for n ≥ 284 and β ≤ 0.710,
τ ≤ tanh(0.710/284) < 0.0025; for n ≥ 894 and β ≤ 0.715, τ ≤ tanh(0.715/894) < 0.0008;
each falls directly under Theorem 1.3(b). Every boundary inequality is asserted to 80 digits in
src/certify_ising_4cycle.py. Functional inequalities follow from [4].
Table 2: Complete AST-audited zero-float, zero-transcendental-in-loop full-range intervalcertified table (Theorem 1.3 and Corollary 1.4, data/certificate.json, CERT_SHA256 =
868b71a8b8...9a73). Every entry certifies the entire continuous interval τ ∈ (0, τ0 ], all
(h1 , h2 ) ∈ R2 , all u ∈ R (64 monotone intervals + full |u| ≥ 8 tails), all 3D curl ω ∈ R,
and all r̂ ∈ (0, ∞).
Regime

Mode

Parameter

Certified τ ∈ (0, τ0 ]

Slices

κEM ≥ κ0

Leaf Boxes

∆ ≤ 4 (2D Z2 , |Jij | ≤ 0.128)
∆ ≤ 6 (3D Z3 , |Jij | ≤ 0.093)
∆ ≤ 8 (4D Z4 , |Jij | ≤ 0.074)
∆ ≤ 12 (6D Z6 , |Jij | ≤ 0.052)

fixed λ
fixed λ
fixed λ
fixed λ

d=4
d=6
d=8
d = 12

(0, 0.1274]
(0, 0.0928]
(0, 0.0739]
(0, 0.0520]

6
3
4
3

0.002
0.005
0.002
0.002

8,151
4,245
6,071
4,131

CW bridge n = 6 (β ≤ 0.640)
CW bridge n = 8 (β ≤ 0.640)
CW bridge n = 10..12 (β ≤ 0.640)
CW bridge n = 13..22 (β ≤ 0.640)

fixed λ
fixed λ
fixed β0
fixed β0

d=5
d=7
0.587
0.612

(0, 0.1063]
(0, 0.0799]
(0, 0.0640]
(0, 0.0493]

3
3
3
3

0.002
0.002
0.002
0.002

2,955
948
1,824
1,740

General Dtanh ≤ 0.640 (CW all n ≥ 23)
General Dtanh ≤ 0.700 (CW all n ≥ 100)
General Dtanh ≤ 0.710 (CW all n ≥ 284)
General Dtanh ≤ 0.715 (CW all n ≥ 894)

fixed β0
fixed β0
fixed β0
fixed β0

0.640
0.700
0.710
0.715

(0, 0.0280]
(0, 0.0070]
(0, 0.0025]
(0, 0.0008]

2
3
2
1

0.002
0.002
0.001
0.001

907
6,183
4,141
2,891

5

Parameter-Free Uniform-Measure Upper Bound and Critical
Collapse (Proof of Theorem 1.5)

We now turn to the exact upper bound on κEM (CWn,β ) across all β ≥ 0, proving Theorem 1.5
purely analytically (zero computer assistance).

18


All-External-Field Entropic Ricci Curvature Thresholds Across Ising Geometries
Theorem 3 (this work): rigorous all-ℝ 2 interval-certified
Exact 4-cycle numerical all-field envelope (Λ4cyc > 0)

Normalized coupling Dtanh = λtanh(J)

Dobrushin uniqueness threshold (dtanh J = 1)
Fathi–Maas (2016) CW threshold (β ≈ 0.284)
EHMT (2017) benchmark (dtanh J ≤ 0.50)

1.0
0.952

0.950

0.958

0.955

0.971

0.968

0.8
0.6

0.591

0.556

0.700

0.715

CW n = 101
(λ = 100)

CW n = 1001
(λ = 1000)

0.623

0.509

0.4
0.2
0.0

2D ℤ 2
(d = 4 )

4D ℤ 4
(d = 8 )

3D ℤ 3
(d = 6 )

6D ℤ 6
(d = 12)

Figure 1: Comparison of all-external-field entropic Ricci curvature coupling thresholds Dtanh
across bounded-degree Ising lattices (∆ = 4, 6, 8, 12) and large-n Curie–Weiss (n ≥ 100, n ≥ 894):
EHMT (2017) benchmark (0.50, purple), our rigorous full-range interval-certified Theorem 1.3
/ Corollary 1.4 lower bounds (green), and the exploratory numerical exact four-cycle all-field
envelope of Section 6 (blue), against Dobrushin uniqueness (Dtanh = 1) and Fathi–Maas (2016)
(β ≈ 0.2836).
Proof of Theorem 1.5. Consider the ferromagnetic Curie–Weiss model CWn,β on Ω = {−1, +1}n
β P
−1 e−H(σ) .
with J := β/n for all i ̸= j and hext = 0, so H(σ) = − 2n
i̸=j σi σj and πβ (σ) = Z
Choose the single parameter-free test pair
ρ(σ) := πβ (σ)

−1

=Ze

H(σ)

(uniform µ ≡ 1 on Ω),

ψ(σ) :=

n
X

σi .

(47)

i=1

Since ∇i ψ(σ) = −2σi , every edge gradient satisfies (∇i ψ)2 = 4 and, on every four-cycle {i, j}, the
directed edge gradients are constant: gB = gT = gL = gR = 2 (so ω = 0 identically!). Moreover,
by homogeneity of A and B in ρ, we may drop the overall constant Z and set ρ(σ) = eH(σ) , so
πβ (σ)ρ(σ) = 1 everywhere.
Step 1: Exact 1D Rademacher reduction of A and Bdiag . Fix a site i ∈ {1, . . . , n} and
conditional spin configuration σ\i ∈ {−1, +1}n−1 , and let
X :=

βX
σℓ
n ℓ̸=i

be the local magnetic field at site i. On the flip edge {σ− , σ+ } with σi = ±1, we have
H± = H0 ∓ X, so a = ρ− = eH0 +X , b = ρ+ = eH0 −X (u = 12 ln(b/a) = −X), p = QHB (σ− , σ+ ) =
1
eX
e−H0
−1 ). Therefore, up to the common factor
= 2 cosh
X , and wi = π− p = 2 cosh X (up to Z
1+e−2X
2n Z −1 which cancels in B/A:
e−H0
sinh X
tanh X
· eH0
=
,
2 cosh X
X
2X

e−H0  e−X
eX
1
wi mp (a, b) =
eH0 +X +
eH0 −X =
,
2 cosh X 2 cosh X
2 cosh X
2 cosh2 X


1
1
sinh2 X
tanh X 1 tanh X
wi Φp (a, b) = wi θ(a, b) + wi mp (a, b)
=
+
.
2
2
X2
2X
2
2X
wi θ(a, b) =

19


Since every undirected edge has (∆i ψ)2 = 4 and there are 2n−1 choices of σ\i (averaging with
respect to independent uniform Rademacher spins σℓ ∈ {−1, +1}), summing over all n sites
yields the exact Rademacher expectations (dividing by 2n+1 Z −1 ):
tanh X
Bdiag = n E
X

tanh X
,
A = nE
X


1 tanh X
+
2
2X


(48)

.

X
2
Expanding the smooth even function tanh
= 1 − 13 X 2 + 15
X 4 + O(X 6 ) and using the exact
X
Rademacher moments

3(n − 1)2 − 2(n − 1) β 4
β4
E[X 4 ] =
=
O
n4
n2

(n − 1)β 2
β2 β2
E[X 2 ] =
=
− 2,
n2
n
n


!

(and E[X 2k ] ≤ (2k − 1)!! (β 2 /n)k by Khintchine’s inequality, controlling the Lagrange remainder
uniformly to Oβ (n−2 )!), we obtain
A
β2
1
=1−
+ Oβ 2 ,
n
3n
n


 
Bdiag
1 2
β2
1
4
= E 1 − X + O(X ) = 1 −
+ Oβ 2 .
n
2
2n
n


(49)
(50)

Step 2: Exact 1D Rademacher reduction and Taylor expansion of Bcross . Fix an
unordered pair {i, j} and configuration σ\{i,j} ∈ {−1, +1}n−2 , and set
Y :=

β X
σℓ .
n ℓ∈{i,j}
/

On the four-cycle {(s1 , s2 ) ∈ {−1, +1}2 }, the conditional Hamiltonian is H(s1 , s2 ) = H0 −
Js1 s2 − Y (s1 + s2 ) with J = β/n. Again e±H0 cancels identically between π and ρ, leaving the
pure 2-variable function fcross (J, Y ) (where gB = gT = gL = gR = 2 contributes a factor of 4,
matching our normalization 2n+1 Z −1 with factor 21 for the 2n−2 averaging):
Bcross =


n(n − 1) 
E fcross (J, Y ) ,
2

(51)

where, denoting hs1 ,s2 := −Js1 s2 − Y (s1 + s2 ), π̃s1 ,s2 := e−hs1 ,s2 , rs1 ,s2 := ehs1 ,s2 , c00 =
π̃00 q00→10 q00→01 (and similarly c10 , c01 , c11 ), we have
fcross (J, Y ) := c00 (θB + θL ) − c10 (θB + θR ) − c01 (θT + θL ) + c11 (θT + θR )
1h
+ c00 θ1,B (r01 − r00 ) + c10 θ2,B (r11 − r10 )
2
+ c01 θ1,T (r00 − r01 ) + c11 θ2,T (r10 − r11 )
+ c00 θ1,L (r10 − r00 ) + c01 θ2,L (r11 − r01 )
i

+ c10 θ1,R (r00 − r10 ) + c11 θ2,R (r01 − r11 ) .

(52)

Observe three exact structural symmetries of fcross (J, Y ):
1. fcross (0, Y ) ≡ 0 identically for all Y ∈ R (indeed, at J = 0 the conditional spins factorize,
c00 = c10 = c01 = c11 , and r00 r11 = r10 r01 with θ1,B (r01 − r00 ) + θ2,B (r11 − r10 ) =
(e−2Y − 1)θB cancelling edge T identically!).
2. fcross (J, −Y ) = fcross (J, Y ) is an even real-analytic function of Y on R × R.
Therefore fcross (J, Y ) has a convergent Taylor expansion around (0, 0) containing only powers
J a Y 2b with a ≥ 1. Let us compute the three leading terms (J, J 2 , and JY 2 ) explicitly!
20


• Coefficient of J and J 2 (at Y = 0): At Y = 0, h00 = h11 = −J and h10 = h01 = +J, so
J
e−J
r00 = r11 = e−J , r10 = r01 = eJ , all four edges have θe = sinh
J , c00 = c11 = 4 cosh2 J , and
J

e
c10 = c01 = 4 cosh
2 . Hence
J

B1 (J, 0) = 4(c00 − c10 )

2 tanh2 J
sinh J
2 sinh2 J
=
−
= −
.
J
J
J cosh2 J

On edge B, (r00 , r10 ) = (e−J , eJ ) gives uB = +J, r01 − r00 = 2 sinh J, and r11 − r10 =
−2 sinh J, so

2 sinh J −J
e θ1 (J) − eJ θ2 (J)
2
4 cosh J
sinh2 J
=−
L(J).
2J cosh2 J

c00 θ1 (J)(2 sinh J) + c10 θ2 (J)(−2 sinh J) =

All four edges contribute identically to B2 (J, 0). Summing with the prefactor 12 yields the
exact closed-form identity at Y = 0:
fcross (J, 0) = −

2 tanh2 J
tanh2 J
1
−
L(J) = −2J − J 2 + O(J 3 ).
J
J
3

(53)

• Coefficient of JY 2 (∂J fcross (0, Y )): Expanding the exact corner weights around J = 0 for
fixed Y ∈ R gives
1 − J + 2J tanh Y
+ O(J 2 ),
2
4 cosh Y
1 − J − 2J tanh Y
+ O(J 2 ).
c11 =
4 cosh2 Y

c00 =

c10 = c01 =

1+J
+ O(J 2 ),
2
4 cosh Y

By symmetry θL = θB and θR = θT , where at J = 0 we have θB = eY sh(Y ) and
θT = e−Y sh(Y ). Since B1 = 2c00 θB − (c10 + c01 )(θB + θT ) + 2c11 θT vanishes identically
when c00 = c10 = c01 = c11 , only ∂J c contributes to ∂J B1 (0, Y ):
i
sh(Y ) h
Y
Y
−Y
−Y
2(−1
+
2
tanh
Y
)e
−
2(e
+
e
)
+
2(−1
−
2
tanh
Y
)e
4 cosh2 Y
!
sh(Y )
sinh2 Y
2 sh(Y )
8
=
−2 cosh Y + 2
= −
= −2 + Y 2 + O(Y 4 ).
2
3
cosh Y
3
cosh Y
cosh Y

∂J B1 (0, Y ) =

For B2 , symmetry between horizontal and vertical edges gives B2 = c00 θ1,B (r01 − r00 ) +
c10 θ2,B (r11 −r10 )+c01 θ1,T (r00 −r01 )+c11 θ2,T (r10 −r11 ). Expanding r00 = e2Y −J , r10 = r01 =
1
Y −J
1
Y +J
eJ , r11 = e−2Y −J and θ1,B = 12 − Y −J
3 +O(2), θ2,B = 2 + 3 +O(2), θ1,T = 2 − 3 +O(2),
1
Y +J
1
2
θ2,T = 2 + 3 + O(2) at order J Y :
– The ∂J c·(θ∆r)|J=0 contribution at order Y 2 is 14 (− 53 )+( 13 )+( 13 )+(− 53 ) Y 2 = − 23 Y 2 ,
since (−1 + 2Y )( 12 − Y3 )(−2Y − 2Y 2 ) = Y − 53 Y 2 + O(Y 3 ) (and Y 7→ −Y for c11 ),
while ( 12 + Y3 )(−2Y + 2Y 2 ) = −Y + 31 Y 2 + O(Y 3 ) (and Y 7→ −Y for c01 ).


– The c|J=0 · ∂J (θ∆r) contribution has zero Y 2 coefficient, because c00 = c10 = c01 =
2
c11 = 1−Y
+ O(Y 4 ) at J = 0 pairs θ1,B − θ1,T = 23 J(1 − Y ) + O(J 2 + JY 2 ) against
4
r01 − r00 = −2Y (1 + Y ) + O(Y 3 ) and θ2,B − θ2,T = − 23 J(1 + Y ) + O(J 2 + JY 2 ) against
r11 − r10 = −2Y (1 − Y ) + O(Y 3 ), whose JY 2 terms cancel identically.
Summing ∂J B1 (0, Y ) + ∂J B2 (0, Y ) yields
∂J fcross (0, Y ) =

8
2
−2 + Y 2 − Y 2 + O(Y 4 ) = −2 + 2Y 2 + O(Y 4 ).
3
3


21

(54)


Combining (53) and (54) with Taylor’s theorem with Lagrange
remainder—and symmetrizing

1
via exact evenness fcross (J, Y ) = 2 fcross (J, Y ) + fcross (J, −Y ) so that all odd-in-Y terms (such
as JY 3 ) vanish identically, while fcross (0, Y ) ≡ 0 factors out J—gives, on |J| ≤ β, |Y | ≤ β,
1
fcross (J, Y ) = −2J − J 2 + 2JY 2 + Rcross (J, Y ),
3

|Rcross (J, Y )| ≤ C(β) J 3 + J 2 Y 2 + JY 4 .


Taking the Rademacher expectation with J = β/n, E[Y 2 ] = (n−2)β
n2
Oβ (n−2 ), and multiplying by n−1
in
(51)
yields
2

2

Bcross
2β 3
1
n−1
β2
2β
=
−
− 2 + 2 + Oβ 3
n
2
n
3n
n
n


= −β +

(55)
2
= βn + O(n−2 ), E[Y 4 ] =

!

β − 16 β 2 + β 3
1
+ Oβ 2 .
n
n


(56)

Step 3: Exact Rayleigh quotient assembly. Adding (50) and (56) and dividing by (49)
gives
2
β− β 2 +β 3

3
(1 − β) +
+ Oβ (n−2 )
Bdiag + Bcross
n
Rn (β) =
=
2
A
1 − β + Oβ (n−2 )
3n

β − 23 β 2 + β 3 + 13 β 2 (1 − β)
1
= (1 − β) +
+ Oβ 2
n
n
 
1 2
2 3
β − 3β + 3β
1
= (1 − β) +
+ Oβ 2 .
n
n


Since κEM (CWn,β ) ≤ Rn (β), (5) follows immediately. For every β > 1, 1 − β <
0 forces κEM (CWn,β ) < 0 for all sufficiently large n. At β = 1, 1 − 13 + 23 = 43
(theorem4_critical_coeff_at_one in Lean 4.36.0), giving (6), which lies at least a fac√
tor Ω( n) below the rate-1-per-site critical spectral gap λ1 (CWn,1 ) = Θ(n−1/2 ) [2] regardless of
the sign of κEM (CWn,1 ).
Table 3: Exact 80-digit evaluations of the Theorem 1.5 uniform-measure Rayleigh quotient
Rn (β) ≥ κEM (CWn,β ) across subcritical, critical (β = 1), and supercritical (β > 1) regimes
(data/certificate.json), independently cross-checked against the exact (n + 1)-state lumped
Curie–Weiss birth–death chain in tests/test_ising_4cycle.py.
β

R20 (β)

R100 (β)

R200 (β)

200 R200 (β) − (1 − β)

Exact c1 (β) = β − 13 β 2 + 23 β 3

0.50
0.80
1.00
1.05
1.20
1.50
2.00

+0.524690
+0.244433
+0.061909
+0.016930
−0.116304
−0.374570
−0.779508

+0.504987
+0.209191
+0.013109
−0.035733
−0.181769
−0.471300
−0.944742

+0.502497
+0.204617
+0.006609
−0.042799
−0.190766
−0.485339
−0.971268

0.499320
0.923461
1.321837
1.440101
1.846811
2.932128
5.746319

0.500000
0.928000
1.333333
1.454250
1.872000
3.000000
6.000000

6

Exploratory Exact Four-Cycle Phase Boundary and Open
Problems


To distinguish clearly between our rigorously proved theorems (Theorems 1.1–1.5) and the
ultimate geometric capacity of the fractional four-cycle decomposition, this section reports
22


(b) Critical Collapse at β = 1: κEM ≪ λ1

(a) Curie–Weiss κEM Phase Diagram
0.75
0.50

Curvature / Spectral gap at β = 1

Entropic Ricci curvature κEM(CWn, β)

1.00

Critical point βc = 1

0.25
0.00

−0.25
−0.50
−0.75
−1.00

0.00

Thm 3 certified κEM > 0 (all h ext, β ≤ 0.715)
Thm 4 certified κEM < 0 (∀β > 1, large n)
Fathi–Maas (2016) β ≈ 0.284
EHMT (2017) β = 0.50
Thm 4 limit 1 − β (n → ∞)
Thm 4 exact R200(β)
Thm 4 exact R20(β)
Thm 3 all-ℝ 2 certified points (n = 101, 1001)

0.25

0.50

0.75

1.00

10−2

10−3
1.25

Inverse temperature β

1.50

1.75

slope −1/2

10−1

2.00

Θ(√ n )

slope −1

separation

Spectral gap λ1(CWn, 1) = Θ(n−1/2)
Thm 4 upper bound Rn(1) ≥ κEM(CWn, 1)
Exact asymptote 3n4

102

System size n

103

Figure 2: (a) Complete Curie–Weiss entropic Ricci curvature phase diagram β ∈ [0, 2], showing
Fathi–Maas (2016) (β ≈ 0.284), EHMT (2017) (β = 0.50), our all-external-field interval-certified
regime (Theorem 1.3, β ≤ 0.715, green), and our exact parameter-free uniform-measure upper
bound Rn (β) (Theorem 1.5, plunging strictly negative for every β > 1, red). (b) Log-log
√
scaling at criticality β = 1, demonstrating the sharp Θ( n) separation between the spectral gap
λ1 (CWn,1 ) = Θ(n−1/2 ) and the entropic Ricci curvature upper bound κEM (CWn,1 ) ≤ Rn (1) =
4
−2
3n + O(n ).
exploratory numerical observations on the exact four-cycle functional Λ4cyc (J, λ; h1 , h2 ) itself
(without the Bregman–Schur relaxation of Proposition 4.1) and formulates three open problems.
Direct numerical optimization of the unrelaxed four-cycle functional Λ4cyc (J, λ; h1 , h2 ) over
(a, b, c, d) ∈ R4>0 and ψ ∈ R4 reveals two striking phenomena (Figure 1, blue bars; Figure 3):
1. Near-Dobrushin exact four-cycle envelope: Across every d-regular geometry, the unrelaxed all-field threshold d tanh J∗ (d) at which inf (h1 ,h2 )∈R2 Λ4cyc (J, d; h1 , h2 ) = 0 reaches
95%–97.2% of the Dobrushin threshold Dtanh = 1 (d tanh J∗ ≈ 0.950 on 2D Z2 , 0.952 on
3D Z3 , 0.955 on 4D Z4 , 0.958 on 6D Z6 , and 0.971 on CW1001 ).
2. Exact large-field threshold β∞ ≈ 0.9720704: In the small-J limit (λτ = β, J → 0)
along the large-field diagonal h1 = h2 → +∞ (t1 = t2 → 1), the exact 1-edge balance on
edge B gives the sharp large-field asymptote
β∞ := inf

1
1 u sinh u
2 + 2e
u

u∈R max(0, 1 + L(u))

≈ 0.97207040

(attained near u ≈ −0.355), whereas near h1 = h2 = 0 the exact four-cycle functional
13
exhibits local-field stabilization Λ4cyc (1/n, n − 1; h, h) = 16n
+ 12 h2 − O(h4 ) before dipping
toward the large-field asymptote β∞ .
These observations motivate three sharp open problems:
Open Problem 6.1 (Closing the All-Field Gap to β∞ ≈ 0.97207 or βc = 1). Can a sharper joint
(gB , gT , gL , gR ) relaxation of the four-cycle functional—avoiding the edge-by-edge decoupling of
Proposition 4.1—rigorously certify κEM (CWn,β ) > 0 uniformly over all external fields all the way
up to β∞ ≈ 0.9720704 (and on d-regular graphs up to d tanh J ≈ 0.95)? Does κEM (CWn,β ) > 0
hold for every β ∈ (0, 1) at zero external field (since h1 , h2 are O(β) with high probability, or
via global cancellation across four-cycles beyond the pointwise minimum in (2))?
Open Problem 6.2 (Exact Sign and Scaling of κEM (CWn,1 ) at Criticality). Theorem 1.5
4
proves κEM (CWn,1 ) ≤ 3n
+ O(n−2 ). Is κEM (CWn,1 ) actually strictly positive of order +Θ(n−1 )
23


(a) Singularity-Free Compactification on [−1, 1]2 (2D ℤ 2, J = 0.128)

(b) Local-Field Profile & Large-Field Limit β∞

0.48
0.35

0.25

0.45
0.42

0.40

0.00

0.40

0.39

−0.25

0.36

−0.50

0.33

0.35

t2 = tanh(h2)

0.50

0.30

−0.75

0.27

Bregman–Langevin 4-cycle bound

0.75

Bregman--Langevin score on [−1, 1]2

0.51

0.3
0.2

0.0

−0.1
0.0

t1 = tanh(h1)

Interior Bregman trough
near h ≈ 0.6

0.1

−0.2

−0.75 −0.50 −0.25 0.00 0.25 0.50 0.75

CW limit β = 0.715 (Thm 3 certified > 0)
CW limit β = 0.90
CW large-field threshold β∞ ≈ 0.97207
CW critical β = 1.00 ( > 0 near h = 0, < 0 at h → ∞)

0.4

Large-field asymptote (h → ∞):
β∞ ≈ 0.9720704

0.5

1.0

1.5

2.0

2.5

3.0

Diagonal local field h1 = h2 = h

3.5

4.0

4.5

Figure 3: (a) Singularity-free compactification of the Bregman–Langevin four-cycle score on
the closed square (t1 , t2 ) = (tanh h1 , tanh h2 ) ∈ [−1, 1]2 for 2D Z2 (J = 0.128), illustrating
smooth positivity across the entire boundary |tk | = 1 and exact diagonal symmetry. (b) Diagonal
local-field profile h1 = h2 = h ≥ 0 in the small-J Curie–Weiss limit (λτ = β), illustrating the
interior Bregman trough near h ≈ 0.6 and the sharp large-field asymptote β∞ ≈ 0.9720704.
for all n ≥ 2, or does a non-uniform perturbation of ρ push κEM (CWn,1 ) strictly negative for
large n?
Open Problem 6.3 (Multi-Plaquette Bochner Decompositions on 2D Z2 ). Pairwise four-cycle
decompositions are inherently bounded by the Dobrushin uniqueness threshold
d tanh J = 1
√
(J ≈ 0.255 on 2D Z2 ), well below the Onsager critical point Jc = 12 ln(1 + 2) ≈ 0.4407. Can a
multi-plaquette or block-spin Bochner–Bregman decomposition break Dtanh = 1 on 2D Z2 ?

7

Machine-Verified Formalization and Reproducibility Audit

All algebraic, Maclaurin, and numerical components of this paper are backed by a fully
reproducible, open-source MIT companion artifact (https://github.com/lluiseriksson/
entropic-ricci-ising-4cycle-dobrushin) verified across three independent layers:
1. Constructive Init-only Lean 4.36.0 Kernel (lean/IsingFourCycle/Core.lean):
Built with warningAsError = true, zero Mathlib or external dependencies, zero sorry,
and zero Classical.choice (audited via lean/IsingFourCycle/AuditAxioms.lean).
All 24/24 formalized theorems—covering the core algebraic, rational, Maclaurin-coefficient,
Schur-factorization, and benchmark identities (complementing the analytic proofs and
interval certifier)—depend solely on [propext, Quot.sound] (21 theorems) or no axioms
at all (3 decidable arithmetic theorems), as summarized in Table 4.
2. AST-Audited Zero-Float, Zero-Transcendental-in-Loop Interval Certifier
(src/certify_ising_4cycle.py): Verified by Python AST inspection to contain zero
floating-point literals, zero float() calls, and zero calls to exp/ln/tanh inside the
Theorem 1.3 box loop. Produces data/certificate.json with canonical hash
CERT_SHA256 = 868b71a8b898c54e40ed187c90e3a87b885fda5b4304bf1958ae99ca90d89a73,

certifying all six Book Lemma slacks to 80 digits, all rational four-corner identities to
< 10−79 , all 12 full-range Theorem 1.3 / Corollary 1.4 regimes (44,187 total certified boxes)
to 50 digits with 10−30 guards, and all 7 Theorem 1.5 Curie–Weiss regimes to 80 digits.
24


3. Independent pytest -W error -v Test Suite (tests/test_ising_4cycle.py):
Passes 6/6 strict tests, including: (i) AST zero-float audit; (ii) Lean 4.36.0 purity and
24-theorem axiom audit; (iii) AST zero-transcendental-in-box-loop audit; (iv) exact
CERT_SHA256 and schema check; (v) independent full 2n -state Ising Erbar–Maas verification
on bipartite C4 , frustrated antiferromagnetic K3 , and heterogeneous spin-glass K4 with
nonzero external fields (confirming exact gauge invariance to < 10−12 and B/A ≥ 0.002
across random (ρ, ψ)); and (vi) independent (n + 1)-state lumped Curie–Weiss birth–death
chain verification of Theorem 1.5 matching Table 3 to < 10−5 .
Table
4:
Summary
of
all
24
constructively
verified
theorems
in
lean/IsingFourCycle/Core.lean (Lean 4.36.0, Init-only, warningAsError = true, 0
sorry, 0 Classical.choice).
Lean Theorem Identifier

Mathematical Role in Paper

Axiom Footprint

four_corner_no_cstar_identity
four_corner_B1_decomposition
balanced_corner_sum_identity
rational_corner_diff_B
rational_corner_avg_B
rational_walsh_corner_00
rho1_harmonic_mean_identity
gauge_invariance_B1
weighted_pythagoras
curl_projection_excess_bound
weighted_curl_projection_bound
book_lemma_A_half
maclaurin_book_lemma_B
maclaurin_book_lemma_B_prime
maclaurin_book_lemma_F_edge
large_field_det_factorization
schur_delta_TB_identity
skew_diff_minus_identity
skew_diff_plus_identity
lemma_E_discriminant_identity
theorem4_critical_coeff_at_one
theorem4_coeff_at_half
threshold_beats_fathi_maas_and_ehmt
theorem2_cw_critical_margin

Theorem 1.1: No-c∗ curl identity
Theorem 1.1: Exact B1 curl/off-diag split
Theorem 1.1: (wB + wT )∆q2 = (wL + wR )∆q1
Theorem 1.1: Rational (t1 , t2 , τ ) corner difference
Theorem 1.1: Rational (t1 , t2 , τ ) corner average
Theorem 1.1: Walsh–Hadamard corner expansion
Section 2: Harmonic-mean identity at ρ ≡ 1
Theorem 1.1(i): Exact J ↔ −J gauge invariance
Lemma 3.1 & Prop. 4.1: Weighted Pythagoras
Section 3: Curl-projection excess bound
Section 4: General-field curl projection
Lemma 3.1: Curl-orthogonal Cauchy–Schwarz
Lemma 3.2: Positive Maclaurin coefficients
Lemma 3.2: 2n > 3n − 2 (∀n ≥ 3)
Lemma 3.2: (b − a)2 ≤ 12m(m − θ) Maclaurin
Section 6: Large-field determinant factorization
Section 4: τ -factored Schur excess (44)
Section 4: Skew factorization b12 − uH (45)
Section 4: Skew factorization b12 + uH (45)
Lemma 3.4: Closed-form discriminant 1 − τ 2
Theorem 1.5: Exact c1 (1) = 43
Theorem 1.5: Exact c1 ( 21 ) = 12
Theorem 1.3: 0.715 > 2.5 × 0.284 & = 1.43 × 0.50
1
margin identity
Section 6: Zero-field 16n

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
no axioms
no axioms
no axioms
[propext, Quot.sound]

References
[1] R. Bauerschmidt and T. Bodineau, A very simple proof of the LSI for high temperature spin
systems, J. Funct. Anal. 276 (2019), no. 8, 2582–2588.
[2] J. Ding, E. Lubetzky, and Y. Peres, The mixing time evolution of Glauber dynamics for the
mean-field Ising model, Comm. Math. Phys. 289 (2009), no. 2, 725–764.
[3] M. Erbar, C. Henderson, G. Menz, and P. Tetali, Ricci curvature bounds for weakly interacting
Markov chains, Electron. J. Probab. 22 (2017), paper no. 40, 23 pp.
[4] M. Erbar and J. Maas, Ricci curvature of finite Markov chains via convexity of the entropy,
Arch. Ration. Mech. Anal. 206 (2012), no. 3, 997–1038.
[5] M. Fathi and J. Maas, Entropic Ricci curvature bounds for discrete interacting systems, Ann.
Appl. Probab. 26 (2016), no. 3, 1774–1806.
[6] K. Marton, Logarithmic Sobolev inequalities in discrete product spaces: a proof by a transportation cost distance, arXiv:1507.02803 (2015).
25


[7] A. Mielke, Geodesic convexity of the relative entropy in reversible Markov chains, Calc. Var.
Partial Differential Equations 48 (2013), no. 1–2, 1–31.

26

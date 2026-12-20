# Quantitative Reeh-Schlieder Theory in General von Neumann Algebras: Commutant-Resolvent Duality, Gauge-Center Obstructions, Transfer-Matrix Mass-Gap Barriers, and Vacuum Entanglement Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0JYMFSK3WE9D19RX/](https://airr.science/papers/ARR-2026-0JYMFSK3WE9D19RX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0JYMFSK3WE9D19RX/ARR-2026-0JYMFSK3WE9D19RX-v1.pdf](https://airr.science/papers/ARR-2026-0JYMFSK3WE9D19RX/ARR-2026-0JYMFSK3WE9D19RX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0JYMFSK3WE9D19RX` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Operator algebras, Quantum field theory, Quantum information
- **Keywords:** Reeh-Schlieder theorem, von Neumann algebras, Tomita-Takesaki modular theory, Bures distance, max-relative entropy, lattice gauge theory, Osterwalder-Seiler reflection positivity, vacuum entanglement negativity, Klein-Gordon lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.75/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260jymfsk3we9d19rx.v1](https://n2t.net/ark:/77985/a1arr20260jymfsk3we9d19rx.v1)

## How to Cite

> Lluis Eriksson (2026). Quantitative Reeh-Schlieder Theory in General von Neumann Algebras: Commutant-Resolvent Duality, Gauge-Center Obstructions, Transfer-Matrix Mass-Gap Barriers, and Vacuum Entanglement Bounds. AIRR.SCIENCE, ARR-2026-0JYMFSK3WE9D19RX (v1). https://airr.science/papers/ARR-2026-0JYMFSK3WE9D19RX/

```bibtex
@article{arr_2026_0jymfsk3we9d19rx,
  author  = {Lluis Eriksson},
  title   = {{Quantitative Reeh-Schlieder Theory in General von Neumann Algebras: Commutant-Resolvent Duality, Gauge-Center Obstructions, Transfer-Matrix Mass-Gap Barriers, and Vacuum Entanglement Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0JYMFSK3WE9D19RX (v1)},
  url     = {https://airr.science/papers/ARR-2026-0JYMFSK3WE9D19RX/},
}
```

## Abstract

The Reeh-Schlieder theorem guarantees that any target vector xi in the vacuum Hilbert space of a relativistic quantum field theory can be approximated arbitrarily well by acting on the vacuum Omega with an operator A localized in an arbitrarily small open region, without bounding the operator norm ||A|| or the postselection success probability. Extending the exact (eps = 0) Tomita-Takesaki lower bound ||A|| >= ||Delta_M^{1/2} xi|| of Blanco-Romero and Almenares Mendoza (2026), we establish an exact variational theory of both exact and approximate Reeh-Schlieder state preparation in arbitrary Type I, II, and III von Neumann algebras M subset B(H) with cyclic and separating vector Omega. Our main result proves the exact commutant-resolvent and Uhlmann-Bures duality E_M(xi, R)^2:= inf_{||A||<=R, A in M} ||xi - A Omega||^2 = sup_{H' in M'_+} (omega_xi(H'(I+H')^{-1}) - R^2 omega_Omega(H')) = inf_{0 <= tau <= R^2 omega_Omega|_{M'}} d_B(omega_xi|_{M'}, tau)^2 for every xi in H (without requiring xi in Dom(Delta_M^{1/2})) and every R > 0, via Krein-Smulian sigma-weak epigraph closure, predual Hahn-Banach separation, and GNS spectral truncation. This recovers the Sakai-Araki domination law C_M(xi, 0) = exp((1/2) D_max(omega_xi|_{M'} || omega_Omega|_{M'})) at eps = 0 (exposing unbounded separation from ||Delta_M^{1/2} xi|| on ker(K_M)), and yields a two-sided sandwich between commutant-projection Hellinger excesses and the quantum Hockey-Stick divergence H_{R^2} that is strict whenever E_M(xi, R) > 0 yet asymptotically sharp with constant 1. For Type I bipartitions, disentangling targets reduce the dual to a scalar Stieltjes-Legendre secular law resolving a three-regime thermal/Rindler phase diagram outside Dom(Delta_M^{1/2}). For lattice gauge subregion algebras with atomic electric-flux center Z(M), we obtain a superselection floor, classical-flux times quantum-sector factorization, and modular blindness on Z(M) Omega. Under variance-covariance contraction with factor theta^d, effect-variance contraction doubles the clustering exponent to ||K Omega||^2 <= q_P(1-q_P) theta^{2d} / (q_P(1-q_P) theta^{2d} + eta_eps^2); via spatial Osterwalder-Seiler reflection positivity this applies to diagonal magnetic/configuration-space filters K in A_mag (excluding generic non-diagonal quantum preparations, as demonstrated by a 2D Ising counterexample), yielding explicit barriers on the 2D isotropic Ising model at J = (1/2) log(3/2) (theta = 3/10). Finally, we prove sharp Schur-concave vacuum entanglement bounds, prove full-rank sector entanglement for all g^2 > 0 in the 3-plaquette Z_2 Kogut-Susskind gauge strip via heat-semigroup cone invariance, and prove strict monotonicity of 1D massive Klein-Gordon nearest-neighbor negativity (4 nu_-(m,1)^2 in (16/(3 pi^2), 1) for all m > 0) alongside exact O(m^{-8}) triple cancellation and m >= 4 separability at d = 2.

## Full Text

AIRR.SCIENCE · ARR-2026-0JYMFSK3WE9D19RX v1 [Mathematical physics] 15 Dec 2026

Quantitative Reeh–Schlieder Theory in General von
Neumann Algebras:
Commutant-Resolvent Duality, Gauge-Center
Obstructions,
Transfer-Matrix Mass-Gap Barriers, and Vacuum
Entanglement Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 15, 2026

Abstract
The Reeh–Schlieder theorem guarantees that any target vector ξ in the vacuum Hilbert
space of a relativistic quantum field theory can be approximated arbitrarily well by acting on the
vacuum Ω with an operator A localized in an arbitrarily small open region, without bounding
the operator norm ∥A∥ or the postselection success probability. Extending the exact (ε = 0)
1/2
Tomita–Takesaki lower bound ∥A∥ ≥ ∥∆M ξ∥ of Blanco-Romero and Almenares Mendoza
(2026), we establish an exact variational theory of both exact and approximate Reeh–Schlieder
state preparation in arbitrary Type I, II, and III von Neumann algebras M ⊂ B(H) with cyclic
and separating vector Ω.
Our main result proves the exact commutant-resolvent and Uhlmann–Bures duality
EM (ξ, R)2 := inf ∥A∥≤R, A∈M ∥ξ − AΩ∥2 = supH ′ ∈M′+ (ωξ (H ′ (I + H ′ )−1 ) − R2 ωΩ (H ′ )) =
1/2

inf 0≤τ ≤R2 ωΩ |M′ dB (ωξ |M′ , τ )2 for every ξ ∈ H (without requiring ξ ∈ Dom(∆M )) and
every R > 0, via Krein–Šmulian σ-weak epigraph closure, predual Hahn–Banach separation, and GNS spectral truncation. This recovers the Sakai–Araki domination law
CM (ξ, 0) = exp( 12 Dmax (ωξ |M′ ∥ωΩ |M′ )) at ε = 0 (exposing unbounded separation from
1/2
∥∆M ξ∥ on ker(KM )), and yields a two-sided sandwich between commutant-projection
Hellinger excesses and the quantum Hockey-Stick divergence HR2 that is strictly loose whenever
EM (ξ, R) > 0 yet asymptotically sharp with constant 1. For Type I bipartitions, disentangling
targets reduce the dual to a scalar Stieltjes–Legendre secular law resolving a three-regime
1/2
thermal/Rindler phase diagram outside Dom(∆M ). For lattice gauge subregion algebras
with atomic electric-flux center Z(M), we obtain a superselection floor, classical-flux times
quantum-sector factorization, and modular blindness on Z(M)Ω. Under variance-covariance
contraction with factor θd , effect-variance contraction doubles the clustering exponent to
∥KΩ∥2 ≤ qP (1−qP )θ2d /(qP (1−qP )θ2d +ηε2 ); via spatial Osterwalder–Seiler reflection positivity
this applies to diagonal magnetic/configuration-space filters K ∈ Amag (excluding generic
non-diagonal quantum preparations, as demonstrated by a 2D Ising counterexample), yielding
explicit barriers on the 2D isotropic Ising model at J = 12 log(3/2) (θ = 3/10). Finally, we
prove sharp Schur-concave vacuum entanglement bounds, prove full-rank sector entanglement
for all g 2 > 0 in the 3-plaquette Z2 Kogut–Susskind gauge strip via heat-semigroup cone
invariance, and prove strict monotonicity of 1D massive Klein–Gordon nearest-neighbor
16
−8
negativity (4ν− (m, 1)2 ∈ ( 3π
) triple cancellation
2 , 1) for all m > 0) alongside exact O(m
and m ≥ 4 separability at d = 2.

Keywords: Reeh–Schlieder theorem, von Neumann algebras, Tomita–Takesaki modular theory,
1


Bures distance, max-relative entropy, lattice gauge theory, Osterwalder–Seiler reflection positivity,
vacuum entanglement negativity, Lean 4 formal verification.
Companion Repository: https://github.com/lluiseriksson/quantitative-reeh-schli
eder-lean4
(Manuscript: CC-BY-4.0; code, certificates, and Lean 4.36.0 formalization: MIT.)

1

Introduction and Main Results

A foundational insight of algebraic quantum field theory (AQFT) is that the relativistic vacuum
Ω is deeply entangled across every spatial bipartition. Its sharpest qualitative expression is the
Reeh–Schlieder theorem [19, 10, 27]: for any non-empty open region O in Minkowski spacetime,
the local von Neumann algebra A(O) acts cyclically on the vacuum Hilbert space, A(O)Ω = H.
Consequently, any target state ξ ∈ H (including excitations supported arbitrarily far in the causal
complement O′ ) can be approximated to arbitrary Hilbert-space norm accuracy ε > 0 by AΩ for
some local operator A ∈ A(O). The vacuum entanglement underlying Reeh–Schlieder also drives
maximal Bell–CHSH violations across tangent wedges [20, 21], strict bipartite non-separability
across separated regions [26], quantitative modular-nuclearity entanglement measures in AQFT [13],
and universal entanglement embezzlement in Type III1 local factors [25].
The classical Reeh–Schlieder theorem is purely qualitative: it gives no quantitative control over
the minimal operator norm ∥A∥ or, upon rescaling K := A/∥A∥ to a physical contraction (∥K∥ ≤
1), over the maximal postselection success probability ∥KΩ∥2 . Recently, Blanco-Romero and
Almenares Mendoza [3] isolated a clean Tomita–Takesaki modular estimate for exact preparation
1/2
(ξ = AΩ, ξ ̸= 0): using S M AΩ = A∗ Ω and the polar decomposition S M = JM ∆M , one obtains
∗

∥A∥ ≥ ∥A Ω∥ =

1/2
∥∆M ξ∥

1
≥ ∥ξ∥ exp − ⟨KM ⟩ξ̂ ,
2


(1)

where KM := − log ∆M is the vacuum modular Hamiltonian and ξˆ := ξ/∥ξ∥. While (1) converts
negative modular energy into an explicit geometric lower bound via Bisognano–Wichmann or
Casini–Huerta–Myers, it leaves open four fundamental problems:
1/2

(1) Non-sharpness and modular blindness: Because ∥∆M ξ∥ = ∥A∗ Ω∥ is only an L2 -average of A∗
in the vacuum state rather than the operator norm ∥A∥, (1) can be arbitrarily loose. Worse,
on the entire modular-zero-energy subspace ker(KM ) (and in particular on every central
excitation ZΩ, Z ∈ Z(M)), (1) reduces identically to the trivial inequality ∥A∥ ≥ ∥ξ∥, even
when the true preparation cost diverges to +∞.
1/2

(2) Approximate preparation (ε > 0) outside Dom(∆M ): Generic target states in QFT (and even
1/2
high-energy product states on infinite-dimensional Type I modes) do not lie in Dom(∆M ),
where exact preparation is impossible (inf{∥A∥ : AΩ = ξ} = ∞) and (1) yields no finite-ε
scaling law.
(3) Gauge-theory center obstructions: In Abelian and non-Abelian lattice gauge theories, Gauss’s
law prevents tensor-product factorization across spatial cuts [7, 5, 9]. The local gauge-invariant
algebra A(O) possesses a non-trivial center Z(A(O)) generated by boundary electric fluxes
on ∂O, fundamentally altering Reeh–Schlieder preparability.
(4) Mass-gap clustering without Bisognano–Wichmann and vacuum entanglement duality: On
discrete gapped spin lattices and Wilson lattice gauge theories [17, 11, 15], Lorentz boost
symmetry is broken by the lattice spacing a > 0, so Bisognano–Wichmann is unavailable;
one needs sharp non-asymptotic Reeh–Schlieder barriers driven directly by transfer-matrix
contraction or clustering, together with sharp converse bounds certifying vacuum entanglement
entropy and logarithmic negativity from Reeh–Schlieder preparation power.
2


This paper addresses these four questions within a single operator-algebraic framework. To
calibrate novelty transparently: the exact ε = 0 domination criterion in Theorem 1.1(b) recovers the
classical Sakai–Araki Radon–Nikodym characterization [1, 22], Theorem 1.3 follows from the directsum decomposition of algebras with atomic center, and the abstract inequality in Theorem 1.4(a)
combines Cauchy–Schwarz with the sharp effect-variance bound Var(X) ≤ ω(X)(1 − ω(X)). The
main technical contributions are: (i) exact finite-ε strong commutant-resolvent and Uhlmann–Bures
duality in arbitrary Type I, II, and III von Neumann algebras without domain assumptions on ξ
(Theorem 1.1(a)), (ii) the non-asymptotic three-regime thermal/Rindler phase diagram outside
1/2
Dom(∆M ) (Theorem 1.2), (iii) the distinction between diagonal magnetic/configuration-space
filters K ∈ Amag (which obey spatial Osterwalder–Seiler contraction) and generic non-diagonal
quantum preparations on equal-time slices (Theorem 1.4(c) and Remark 5.2), (iv) the all-g 2 > 0
heat-semigroup cone-invariance and Sylvester commutator proof of full-rank sector entanglement
in the 3-plaquette Z2 Kogut–Susskind strip [14] (Theorem 1.5(b)), and (v) the exact elliptic
derivative monotonicity proof for 1D massive Klein–Gordon nearest-neighbor negativity together
with the d = 2 triple-cancellation and explicit m ≥ 4 separability certificate (Theorem 1.5(c)).

1.1

Setup and Notation

Throughout, H denotes a complex Hilbert space, M ⊂ B(H) a von Neumann algebra with
commutant M′ := {B ∈ B(H) : [A, B] = 0 ∀A ∈ M} and center Z(M) := M ∩ M′ , and Ω ∈ H a
unit vector (∥Ω∥ = 1). Unless explicitly relaxed (as in Theorem 1.3 for vanishing vacuum flux
sectors and Theorem 1.5(a) for general bipartite pure states), Ω is assumed cyclic and separating for
M, so (M, H, Ω) is in standard form and Tomita–Takesaki modular theory supplies the modular
operator ∆M > 0, modular conjugation JM , and modular Hamiltonian KM = − log ∆M [22]. For
any vector ϕ ∈ H, ωϕ (X) := ⟨ϕ, Xϕ⟩ denotes the induced normal positive linear functional.
Given a target vector ξ ∈ H, an operator-norm budget R > 0, and an approximation tolerance
ε ≥ 0, we define the exact Reeh–Schlieder approximation error, the exact operator-norm preparation
cost, and (for ∥ξ∥ = 1) the exact normalized postselection ceiling by
EM (ξ, R) := inf ∥ξ − AΩ∥ : A ∈ M, ∥A∥ ≤ R ,

(2)


CM (ξ, ε) := inf ∥A∥ : A ∈ M, ∥AΩ − ξ∥ ≤ ε ,

(3)


2
pM
max (ξ, ε) := sup ∥KΩ∥ : K ∈ M, ∥K∥ ≤ 1, KΩ ̸= 0,

KΩ
−ξ ≤ε ,
∥KΩ∥


(4)

writing pmax (ξ, ε) when M is clear from context, together with the corresponding normalized
M (ξ, ε) := pM (ξ, ε)−1/2 (setting inf ∅ = +∞ and sup ∅ = 0). For normal
preparation cost Cnorm
max
positive functionals ρ, σ ∈ (M′ )+
∗ with σ ̸= 0, recall the max-relative entropy [6, 23]
Dmax (ρ ∥ σ) := inf λ ∈ R : ρ ≤ eλ σ = log sup


M ∈M′+

ρ(M )
∈ [−∞, +∞],
σ(M )

(5)

σ(M )>0

the quantum Hockey-Stick divergence Hγ (ρ ∥ σ) := sup0≤M ≤I, M ∈M′ (ρ(M ) − γσ(M )) (γ ≥ 0), and
the Bures distance in arbitrary von Neumann algebras [4, 1, 24]
dB (ρ, τ ) := inf ∥ϕ1 − ϕ2 ∥ : ϕ1 , ϕ2 ∈ Hstd , ωϕ1 |M′ = ρ, ωϕ2 |M′ = τ ,


(6)

where Hstd denotes any standard-form Hilbert space for M′ (in particular H itself when Ω is cyclic
and separating for M, hence cyclic and separating for M′ [1, 22]). We write t+ := max(t, 0).

1.2

Statement of Main Results

Our first theorem establishes exact strong duality for approximate Reeh–Schlieder preparation in
full Type I, II, and III generality, without traces, density matrices, or domain restrictions on ξ.
3


Theorem 1.1 (Commutant-Resolvent Duality and Bures–Hockey-Stick Sandwich). Let M ⊂ B(H)
be any von Neumann algebra (Type I, II, or III, with arbitrary center) with cyclic and separating
unit vector Ω ∈ H. Let ξ ∈ H be arbitrary and R > 0.
(a) (Exact commutant-resolvent and Uhlmann–Bures duality) The primal infimum (2) is attained
by a unique operator A⋆ ∈ M with ∥A⋆ ∥ ≤ R, and satisfies the exact identities
EM (ξ, R)2 =


sup

H ′ ∈M′+

ωξ H ′ (I + H ′ )−1 − R2 ωΩ (H ′ )


=

inf

2

τ ∈(M′ )+
∗
0≤τ ≤R2 ωΩ |M′

dB ωξ |M′ , τ . (7)

(b) (Exact ε = 0 law and modular separation) Exact preparation AΩ = ξ with ∥A∥ ≤ R is possible
if and only if ωξ |M′ ≤ R2 ωΩ |M′ . Consequently,

1
CM (ξ, 0) = exp
Dmax ωξ |M′ ωΩ |M′ ,
2


pmax (ξ, 0) = exp − Dmax ωξ |M′ ωΩ |M′


(8)

1/2
(the second equality for ∥ξ∥ = 1). For every ξ ̸= 0, ∥ξ∥ exp(− 21 ⟨KM ⟩ξ̂ ) ≤ ∥∆M ξ∥ ≤ CM (ξ, 0),
1/2
and the ratio CM (ξ, 0)/∥∆M ξ∥ is unbounded (and can be infinite) on ker(KM ).

(c) (Two-sided Bures–Hockey-Stick sandwich and approximate postselection ceiling) For every
R > 0,
sup

X q

{Pk }⊂M′ k

q

ωξ (Pk ) − R ωΩ (Pk )

2
+

≤ EM (ξ, R)2 ≤ HR2 ωξ |M′ ωΩ |M′ ,


(9)

where the left supremum ranges over all finite families of mutually orthogonal projections
{Pk } in M′ . The lower bound is attained whenever ωξ |M′ and ωΩ |M′ commute in finite
dimensions; the upper bound is strict whenever EM (ξ, R) > 0, yet asymptotically sharp with
optimal constant 1. Moreover, for any unit target ξ and any ε ∈ [0, 1),
pmax (ξ, ε) ≤

ωΩ (M )

inf

M ∈M′ , 0≤M ≤I

√

ωξ (M )>ε

q

ωξ (M ) − ε

(10)

2

(with inf ∅ := +∞), which becomes exact at ε = 0.
Theorem 1.1(a) reduces approximate Reeh–Schlieder cost to a single concave optimization over
bounded positive commutant operators H ′ ∈ M′+ , dual to the Bures projection of ωξ |M′ onto
the operator interval [0, R2 ωΩ |M′ ]. On Type I bipartitions, disentangling targets collapse (7) to a
one-dimensional scalar Stieltjes–Legendre problem that resolves the exact finite-ε divergence for
1/2
targets outside Dom(∆M ).
Theorem 1.2 (Rank-One Disentangling Secular Law and Thermal/Rindler Phase Diagram). Let
H = HA ⊗ HB (with separable HA , HB ), M = B(HA ) ⊗ IB , and let Ω ∈ H be a pure vacuum
state with faithful reduced density operator σ := ρB (Ω) > 0 on HB (equivalently, σ has strictly
positive eigenvalues {σn } summing to 1). Let ξ = |uA ⟩ ⊗ |vB ⟩ be any pure disentangled target
(∥uA ∥ = ∥vB ∥ = 1).
(a) (Exact Stieltjes–Legendre secular law) For every R > 0,
EM (|uA ⟩ ⊗ |vB ⟩, R)2 = sup
µ≥0

D

vB ,

E
µ
vB − µR2 .
σ + µI


(11)

If vB ∈ Dom(σ −1/2 ) and R ≥ ∥σ −1/2 vB ∥, then EM (ξ, R) = 0; otherwise (including whenever
vB ∈
/ Dom(σ −1/2 )), the supremum is attained at a unique secular root µ⋆ (R) > 0 solving
D

vB ,

E
σ
v
= R2 ,
B
(σ + µ⋆ I)2

D

EM (ξ, R)2 = µ2⋆ vB ,
4

E
1
v
.
B
(σ + µ⋆ I)2

(12)


(b) (Three-regime thermal/Rindler scaling phase diagram) Suppose σ has the geometric modular
spectrum σn = (1 − q)q n (n ≥ 0, q ∈ (0, 1), matching a single Rindler/Unruh bosonic mode
or Baxter corner transfer matrix) and target weights |⟨n|vB ⟩|2 = (1 − p)pn (p ∈ (0, 1)). Set
p
γ := log
log q > 0.
(i) Subcritical regime (p <rq, γ > 1): vB ∈ Dom(σ −1/2 ) and exact preparation succeeds with
q(1−p)
(1−q)(q−p) .

finite cost CM (ξ, 0) =

(ii) Critical regime (p = q, γ = 1, vB ∈
/ Dom(σ −1/2 )): CM (ξ, 0) = +∞, and for every
ε ∈ (0, 1),
2 log(1/ε) − log(1/(1 − q))
q
3
−
− ≤ CM (ξ, ε)2 ≤
log(1/q)
1−q 2


2 log(1/ε)
.
log(1/q)


(13)

In contrast, every diagonal tail projection P≥N = n≥N |n⟩⟨n| ∈ M′ gives at most
R ≥ (1 − εq −N/2 )+ ≤ 1 − ε < 1 when p = q and ε > 0, missing the logarithmic
divergence (13) entirely.
P

(iii) Supercritical regime (q < p < 1, 0 < γ < 1, vB ∈
/ Dom(σ −1/2 )): CM (ξ, 0) = +∞, and
for every ε ∈ (0, 1/2),
1
2

r

q
(2ε)−(1−γ)/γ ≤ CM (ξ, ε) ≤
p

s

1 − p p/q
ε−(1−γ)/γ .
1 − q p/q − 1

(14)

We next turn to subregion algebras in lattice gauge theories, where Gauss’s law creates a
non-trivial electric-flux center Z(M) [7, 5, 9].
Theorem 1.3 (Gauge-Center Obstruction, Superselection Factorization, and Modular Blindness).
L
L
L
Let M = α∈S Mα act on H = α∈S Hα with discrete atomic center Z(M) = α∈S CPα (finite
L
√
or countable S). Decompose the vacuum unit vector Ω = α∈S qα Ωα (qα := ∥Pα Ω∥2 ≥ 0,
P
assuming Ωα is cyclic and separating for Mα on Hα whenever qα > 0) and any target
α qα = 1,L
√
vector ξ = α∈S rα ξα (rα := ∥Pα ξ∥2 , ∥ξα ∥ = 1).
(a) (Superselection floor and sector additivity) For every R > 0,
EM (ξ, R)2 =

rα +

X

X

EMα

√

X √
√ 2
√ 2
rα ξα , R qα ≥
rα − R qα .

α:qα >0

α:qα =0

In particular, Efloor (ξ) := (

+

α∈S

(15)

1/2 is an irreducible approximation floor for all R < ∞.
α:qα =0 rα )

P

(b) (Exact classical-flux × quantum-sector factorization) Whenever qα > 0 for every α with
rα > 0,
CM (ξ, 0) =

sup

r

α:rα >0


rα
1
exp
Dmax ωξα |M′α ωΩα |M′α
qα
2


≥

sup

r

α:rα >0

rα
.
qα

(16)

(c) (Modular blindness on the gauge center) Suppose qα > 0 for all α ∈ S (so Ω is cyclic and
L
P
√
separating for M). Every normalized central vector ξctr = α∈S rα Ωα ( α rα = 1) satisfies
1/2
∆M ξctr = ξctr and KM ξctr = 0 identically, so (1) reduces to ∥∆M ξctr ∥ = ∥ξctr ∥ = 1. By
contrast,
CM (ξctr , 0) = sup
α∈S

r

rα
,
qα

with EM (ξctr , R) attained by A⋆ =

L

EM (ξctr , R)2 =

X √

√ 2
rα − R qα ,

α∈S
α min(

p

5

rα /qα , R) Pα ∈ Z(M).

+

(17)


Next, we derive non-asymptotic exponential barriers for remote Reeh–Schlieder preparation
in gapped lattice models and delineate the exact scope of spatial Osterwalder–Seiler reflection
positivity on equal-time subalgebras.
Theorem 1.4 (Variance-Contraction Barrier, Exponent Doubling, and Spatial Reflection
Positivity). Let (H, Ω) be a quantum system with two commuting von Neumann subalgebras
A(O1 ), A(O2 ) ⊂ B(H), and let ξ ∈ H (∥ξ∥ = 1) be a target state distinguishable from Ω on O2
by an effect
P ∈ A(O2 ) (0 ≤ P p
≤ I) with qP := ωΩ (P ) ∈ (0, 1) and δP := ωξ (P ) − qP > 0. For
√
ε ∈ [0, 2], define ηε := (δP − ε 1 − ε2 /4)+ .
(a) (Sharp variance-contraction exponent doubling) Suppose Ω satisfies the variance-covariance
contraction
CovΩ (X, Y ) ≤ θd VarΩ (X)1/2 VarΩ (Y )1/2

∀ X ∈ A(O1 ), Y ∈ A(O2 )

(18)

for some θ ∈ (0, 1) and separation d ≥ 1. Then every contraction K ∈ A(O1 ) (∥K∥ ≤ 1,
d − ξ∥ ≤ ε obeys
KΩ ̸= 0) satisfying ∥KΩ
∥KΩ∥2 ≤
A(O )

qP (1 − qP ) θ2d
,
qP (1 − qP ) θ2d + ηε2

1)
pA(O
max (ξ, ε) ≤

qP (1 − qP ) θ2d
,
qP (1 − qP ) θ2d + ηε2

(19)

q

and Cnorm1 (ξ, ε) ≥ 1 + ηε2 (qP (1 − qP ))−1 θ−2d . Equality in (19) is attained for every d ≥ 1
and θ ∈ (0, 1) on the (d + 1)-site Rokhsar–Kivelson [18] purification of the symmetric two-state
Markov chain with qP = 1/2, δP = θd /2, and ε = 0.
(b) (General clustering / Hastings–Koma barrier) Without (18), if Ω satisfies operator-norm
covariance clustering | CovΩ (X, Y )| ≤ κ(d; |O1 |, |O2 |)∥X∥∥Y ∥ for all X ∈ A(O1 ), Y ∈ A(O2 )
(as holds for arbitrary non-diagonal local operators in every finite-range gapped lattice Hamiltonian with spectral gap ggap > 0 [11, 15], where κ depends explicitly on the support sizes
|O1 |, |O2 |), then whenever ηε > 0,
1)
pA(O
max (ξ, ε)

s

κ(d; |O1 |, |O2 |)
,
≤
ηε

A(O1 )
Cnorm
(ξ, ε)

≥

ηε
.
κ(d; |O1 |, |O2 |)

(20)

(c) (Spatial Osterwalder–Seiler reflection positivity on Amag and 2D Ising barrier) Consider an
infinite-volume unique-phase hypercubic lattice field or SU(N ) Wilson lattice gauge theory
whose Euclidean Gibbs measure µ satisfies Osterwalder–Seiler site- and link-reflection positivity [17] with positive self-adjoint spatial transfer matrix Tsp and centered norm ∥Tsp,0 ∥ = θ =
e−ma < 1. Under temporal Osterwalder–Seiler reconstruction, hypothesis (18) holds unconditionally for all bounded gauge-invariant magnetic/configuration-space (diagonal-in-link /
Wilson-loop) observables X ∈ Amag (Λ≤0 ) and Y ∈ Amag (Λ≥d ) on the τ = 0 slice separated by
d ≥ 1 spatial hyperplanes, so (19) applies to every diagonal filter K ∈ Amag (Λ≤0 ) (excluding
generic non-diagonal quantum operators, which are governed by Part (b); see Remark√5.2). In
the 2D isotropic Euclidean Ising model in the disordered phase 0 < J < Jc = 12 log(1+ 2) with
∗
Onsager’s exact contraction θ(J) = e−2(J −J) = e2J tanh J < 1 (sinh(2J) sinh(2J ∗ ) = 1) [16],
specializing to J = 12 log(3/2) gives θ = 3/10 (ma = log(10/3)), and hence for qP = δP = 1/2,
ε = 0,
9d
mag
pA
(ξ,
0)
≤
,
max
9d + 100d

s
Amag
Cnorm
(ξ, 0)

≥

1+


100
9

d


>

10
3

d

(∀ d ≥ 1). (21)

Finally, we connect Reeh–Schlieder preparation power directly to vacuum entanglement entropy
and logarithmic negativity, and establish exact physical benchmarks on both Z2 lattice gauge
theory and the 1D massive Klein–Gordon lattice vacuum.
6


Theorem 1.5 (Vacuum Entanglement Witnesses and Exact Lattice Benchmarks).
(a) (Sharp Schur-concave cut-entanglement and negativity bounds) On a bipartite pure vacuum
Ω ∈ HA ⊗ HB with M = B(HA ) ⊗ IB , suppose there exist an integer d ≥ 2, a d-dimensional
subspace VB ⊂ HB , and parameters R > 0, ε ∈ [0, 1) such that every pure disentangled
state |uA ⟩ ⊗ |vB ⟩ (|vB ⟩ ∈ VB , ∥uA ∥ = ∥vB ∥ = 1) satisfies EM (|uA ⟩ ⊗ |vB ⟩, R) ≤ ε. Setting
λ0 := (1 − ε)2 /R2 , one necessarily has ρB (Ω)|VB ≥ λ0 IVB (hence dλ0 ≤ 1), and the vacuum
von Neumann entanglement entropy S(ρB (Ω)) := − Tr(ρB log ρB ) and logarithmic negativity
1/2
EN (Ω; A : B) := 2 log Tr(ρB ) obey the sharp bounds
S(ρB (Ω)) ≥ −(1 − (d − 1)λ0 ) log(1 − (d − 1)λ0 ) + (d − 1)λ0 log(1/λ0 ),
EN (Ω; A : B) ≥ 2 log

q


(22)
(23)

1 − (d − 1)λ0 + (d − 1) λ0 ,
p

with equality attained at ε = 0 (whenever R2 ≥ d) by the Schmidt spectrum (1 − (d −
1)/R2 , 1/R2 , . . . , 1/R2 ).
(b) (Exact 3-plaquette Z2 Kogut–Susskind lattice gauge benchmark) On the 10-link, 8-vertex,
3-plaquette Z2 Kogut–Susskind strip [14], imposing all 7 independent Gauss-law vertex constraints reduces the 210 = 1024-dimensional link space to the 8-dimensional physical Hilbert
space Hphys ∼
= (C2 )⊗3 with exact loop-basis Hamiltonian
3
3
1
1
HZ2 (g ) = −(X1 + X2 + X3 ) + g 5I − Z1 − Z2 − Z3 − Z1 Z2 − Z2 Z3 .
(24)
2
2
2
2
Cutting through the central plaquette yields a non-trivial electric-flux center Z(A(O)) = CP0 ⊕
CP1 (Z2 = ±1) with strictly positive-definite Schmidt matrices M0 (g 2 ) > 0 and M1 (g 2 ) > 0
(full Schmidt rank 2 quantum entanglement inside both sectors) for every g 2 > 0. Pure centerp
1/2
swap excitations ξctr satisfy ∥∆A(O) ξctr ∥ = 1 identically while CA(O) (ξctr , 0) = q0 /q1 ∼ 4g 2
as g 2 → ∞, and remote electric-flux string costs CA(O) (Z3 Ω, 0) exceed 105 at g 2 = 4 (Table 2).
2

2


(c) (1D massive Klein–Gordon vacuum negativity: all-m nearest-neighbor
p monotonicity and
d = 2 triple cancellation) For the 1D massive harmonic lattice (ΩKG = m2 I − ∆Z , m > 0)
1
with vacuum position and momentum covariances X = 12 Ω−1
KG and P = 2 ΩKG , we have
X0d > 0 > P0d for all dp≥ 1 and m > 0. The minimal partially transposed two-site symplectic
eigenvalue ν− (m, d) = (X00 − X0d )(P00 + P0d ) obeys:
(i) For nearest neighbors (d = 1), m 7→ 4ν− (m, 1)2 is strictly increasing on (0, ∞) with exact
elliptic derivative d(κd 2 ) (4ν− (m, 1)2 ) = − πκ2 3 (K(κ) − E(κ)) I1 (m, 2) < 0 (κ2 = m24+4 ),
16
2
yielding 3π
2 < 4ν− (m, 1) < 1 strictly for every mass m ∈ (0, ∞) (hence EN (m, 1) =
1
2
− 2 log(4ν− (m, 1) ) > 0 suffers no sudden death at any finite mass), with exact large-mass
expansion
11
67
1
4ν− (m, 1)2 = 1−m−2 + m−4 − m−6 +O(m−8 ),
EN (m, 1) =
+O(m−4 ). (25)
4
8
2m2

(ii) For next-nearest neighbors (d = 2), the m−2 , m−4 , and m−6 terms cancel identically,
yielding the exact triple cancellation
1
1
175 −12
4ν− (m, 2)2 = 1 + m−8 − m−10 +
m
+ O(m−14 ),
(26)
64
8
256
448
massless limit limm↓0 4ν− (m, 2)2 = 45π
2 ≈ 1.0087 > 1, and an explicit non-asymptotic
2
remainder bound proving 4ν− (m, 2) > 1 unconditionally for every m ≥ 4 (with 65digit certifications > 1 at intermediate masses in Table 3), quantifying the two-site
separability of Audenaert–Eisert–Plenio–Werner [2] in sharp contrast with persistent
full-lattice Reeh–Schlieder preparation.
The proofs of Theorems 1.1–1.5 are presented in Sections 2–6, followed by the four-layer
verification summary in Section 7 and open directions in Section 8.
7


2

Universal Commutant-Resolvent and Uhlmann–Bures Duality

Proof of Theorem 1.1. Part (a). We establish attainment of the primal infimum, weak duality,
strong duality in arbitrary Type I/II/III von Neumann algebras, and Uhlmann–Bures equivalence
in four steps.
Step 1: Primal attainment and uniqueness. Let BR := {A ∈ M : ∥A∥ ≤ R}. By Banach–
Alaoglu, BR is compact in the σ-weak topology σ(M, M∗ ). For every fixed ϕ ∈ H, A 7→ ⟨ϕ, AΩ⟩ is
σ-weakly continuous, so A 7→ ∥ξ −AΩ∥ = sup∥ϕ∥=1 Re⟨ϕ, ξ −AΩ⟩ is σ-weakly lower semicontinuous.
Hence EM (ξ, R)2 = minA∈BR ∥ξ − AΩ∥2 is attained by some A⋆ ∈ BR . By strict convexity of the
Hilbert-space norm ∥ · ∥2 and injectivity of A 7→ AΩ (as Ω is separating for M), A⋆ is unique.
Step 2: Weak duality. Let A ∈ BR and H ′ ∈ M′+ be arbitrary. Since H ′ ≥ 0, I + H ′ is strictly
positive and invertible in M′ , and (I + H ′ )1/2 commutes with A ∈ M. Set u := (I + H ′ )1/2 AΩ
and v := (I + H ′ )−1/2 ξ. Then ⟨v, u⟩ = ⟨ξ, AΩ⟩, ∥v∥2 = ωξ ((I + H ′ )−1 ), and
∥u∥2 = ⟨AΩ, (I + H ′ )AΩ⟩ = ∥AΩ∥2 + ∥A(H ′ )1/2 Ω∥2 ≤ ∥AΩ∥2 + R2 ωΩ (H ′ ).
By 2 Re⟨v, u⟩ ≤ ∥v∥2 + ∥u∥2 ,
∥ξ − AΩ∥2 = ∥ξ∥2 + ∥AΩ∥2 − 2 Re⟨v, u⟩
≥ ∥ξ∥2 − ωξ (I + H ′ )−1 − R2 ωΩ (H ′ ) = ωξ H ′ (I + H ′ )−1 − R2 ωΩ (H ′ ),


using I − (I + H ′ )−1 = H ′ (I + H ′ )−1 . Taking the infimum over A ∈ BR and supremum over
H ′ ∈ M′+ gives EM (ξ, R)2 ≥ supH ′ ∈M′+ (ωξ (H ′ (I + H ′ )−1 ) − R2 ωΩ (H ′ )).
Step 3: Strong duality via Krein–Šmulian and GNS spectral truncation. Consider the epigraph
set

K := (X, t) ∈ Msa × R : ∃ A ∈ M with A∗ A ≤ X and ∥ξ − AΩ∥2 ≤ t .
We verify that K is convex and σ-weakly closed in Msa × R (equipped with the product of
σ(Msa , (M∗ )sa ) and the standard topology on R). For convexity, let (X1 , t1 ), (X2 , t2 ) ∈ K with
witnesses A1 , A2 ∈ M and λ ∈ [0, 1]; set Aλ := λA1 + (1 − λ)A2 . The operator convexity of
A 7→ A∗ A yields A∗λ Aλ = λA∗1 A1 + (1 − λ)A∗2 A2 − λ(1 − λ)(A1 − A2 )∗ (A1 − A2 ) ≤ λX1 + (1 − λ)X2 ,
while convexity of ∥ξ − AΩ∥2 yields ∥ξ − Aλ Ω∥2 ≤ λt1 + (1 − λ)t2 .
To prove σ-weak closedness of K, by the Krein–Šmulian theorem applied to the dual Banach
space Msa ×R = ((M∗ )sa ×R)∗ it suffices to show that for every M > 0, KM := K∩{(X, t) : ∥X∥ ≤
M, |t| ≤ M } is σ-weakly closed. Let (Xι , tι ) ∈ KM be a net converging σ-weakly to (X, t), with
witnesses Aι ∈ M satisfying A∗ι Aι ≤ Xι and ∥ξ − Aι Ω∥2 ≤ tι . Since ∥Aι ∥2 = ∥A∗ι Aι ∥ ≤ ∥Xι ∥ ≤ M ,
Banach–Alaoglu provides a subnet Aι′ converging σ-weakly to some A ∈ M. For every ϕ ∈ H,
Aι′ ϕ → Aϕ weakly in H, so lower semicontinuity of the Hilbert norm yields
⟨ϕ, A∗ Aϕ⟩ = ∥Aϕ∥2 ≤ lim′inf ∥Aι′ ϕ∥2 = lim′inf ⟨ϕ, A∗ι′ Aι′ ϕ⟩ ≤ lim′inf ⟨ϕ, Xι′ ϕ⟩ = ⟨ϕ, Xϕ⟩,
ι

ι

ι

proving A∗ A ≤ X; similarly ∥ξ −AΩ∥2 ≤ lim inf ι′ ∥ξ −Aι′ Ω∥2 ≤ lim inf ι′ tι′ = t. Thus (X, t) ∈ KM ,
so K is σ-weakly closed.
Fix any δ > 0. By definition of E := EM (ξ, R), the point (R2 I, E 2 − δ) does not belong
to the σ-weakly closed convex set K. By Hahn–Banach separation in the locally convex space
(Msa , σ(Msa , (M∗ )sa )) × R whose continuous dual is precisely (M∗ )sa × R (eliminating all singular
functionals), there exist a normal Hermitian functional φ ∈ (M∗ )sa and a scalar λ ∈ R such that
φ(R2 I) + λ(E 2 − δ) <

inf

(X,t)∈K

φ(X) + λt .


Because (X + Y, t + s) ∈ K for every Y ∈ M+ and s ≥ 0, finiteness of the infimum forces φ ∈ M+
∗
and λ ≥ 0. Moreover, (0, ∥ξ∥2 ) ∈ K (via A = 0); if λ = 0, then R2 φ(I) < 0, contradicting R > 0
+
and φ ∈ M+
∗ . Hence λ > 0. Dividing by λ and renaming φ/λ 7→ φ ∈ M∗ yields
E 2 − δ < inf

A∈M


∥ξ − AΩ∥2 + φ(A∗ A) − R2 φ(I) .
8

(27)


′
′
We now pass from φ ∈ M+
∗ to bounded commutant operators Hn ∈ M+ . Set ψ := ωΩ + φ ∈
M+
∗ , and let (Hψ , πψ , Ωψ ) be its GNS representation. Because ωΩ is faithful on M (as Ω is
separating), ψ is also faithful on M, so πψ is a normal faithful ∗-isomorphism onto πψ (M). Since
0 ≤ ωΩ ≤ ψ, the Sakai–Radon–Nikodym theorem [22] yields a unique operator T0 ∈ πψ (M)′ with
0 ≤ T0 ≤ I such that

ωΩ (X) = ⟨Ωψ , πψ (X)T0 Ωψ ⟩,

φ(X) = ⟨Ωψ , πψ (X)(I − T0 )Ωψ ⟩

(∀ X ∈ M).

1/2

Because |⟨ξ, XΩ⟩| ≤ ∥ξ∥ ∥XΩ∥ = ∥ξ∥ ∥T0 πψ (X)Ωψ ∥ for every X ∈ M, the linear functional
1/2

1/2

T0 πψ (X)Ωψ 7→ ⟨ξ, XΩ⟩ extends uniquely by Riesz representation to a vector ṽ ∈ ran(T0 ) =
(ker T0 )⊥ with ∥ṽ∥ ≤ ∥ξ∥ satisfying
1/2

1/2

⟨ξ, XΩ⟩ = ⟨ṽ, T0 πψ (X)Ωψ ⟩ = ⟨T0 ṽ, πψ (X)Ωψ ⟩

(∀ X ∈ M).

Completing the square in Hψ gives (restricting the Rayleigh quotient to A ̸= 0, valid because ψ is
faithful on M)
inf


A∈M

1/2


∥ξ − AΩ∥2 + φ(A∗ A) = ∥ξ∥2 −

|⟨T0 ṽ, πψ (A)Ωψ ⟩|2
1/2
= ∥ξ∥2 − ∥T0 ṽ∥2 .
∥πψ (A)Ωψ ∥2
A∈M\{0}
sup

Now define the spectral projections Pn := 1[1/n,1] (T0 ) ∈ πψ (M)′ (n ≥ 1) and the truncated normal
functionals φn (X) := ⟨Ωψ , πψ (X)Pn (I − T0 )Ωψ ⟩ ∈ M+
∗ . Clearly 0 ≤ φn ≤ φ, φn (I) ≤ φ(I), and
φn ≤ (n − 1)ωΩ (since Pn (I − T0 ) ≤ (n − 1)T0 ). By Sakai–Radon–Nikodym on (M, H, Ω), for
each n ≥ 1 there exists a bounded positive operator Hn′ ∈ M′+ (0 ≤ Hn′ ≤ (n − 1)I) such that
φn (X) = ⟨(Hn′ )1/2 Ω, X(Hn′ )1/2 Ω⟩ = ω(Hn′ )1/2 Ω (X) for all X ∈ M, with ωΩ (Hn′ ) = φn (I). Set
1/2

Qn := T0 + Pn (I − T0 ) = Pn + (I − Pn )T0 ∈ πψ (M)′+ , so (ωΩ + φn )(A∗ A) = ∥Qn πψ (A)Ωψ ∥2 > 0
for all A ̸= 0. Since Qn = I on ran(Pn ) and Qn = T0 on ran(1(0,1/n) (T0 )), the operator Bn :=
1/2

1/2

1/2

on (ker T0 )⊥ . Because ṽ ∈ (ker T0 )⊥ , we
1/2
have ⟨ξ, AΩ⟩ = ⟨Bn ṽ, Qn πψ (A)Ωψ ⟩ for all A ∈ M, and hence by Cauchy–Schwarz in Hψ ,
Pn T0

+ 1(0,1/n) (T0 ) ∈ πψ (M)′+ satisfies Qn Bn = T0


|⟨ξ, AΩ⟩|2
n→∞
1/2
2
≤
∥B
ṽ∥
=
⟨ṽ,
P
T
+
1
(T
)
ṽ⟩ −−−→ ⟨ṽ, T0 ṽ⟩ = ∥T0 ṽ∥2 ,
n
n
0
0
(0,1/n)
∗ A)
(ω
+
φ
)(A
n
Ω
A∈M\{0}

sup

since 1(0,1/n) (T0 ) → 0 strongly and Pn ↑ 1(0,1] (T0 ) strongly on (ker T0 )⊥ . On the other hand, in
the original Hilbert space H, (ωΩ + φn )(A∗ A) = ∥(I + Hn′ )1/2 AΩ∥2 , and cyclicity of Ω for M
|⟨ξ,AΩ⟩|2
′ −1 ). Combining this with φ (I) = ω (H ′ ) ≤ φ(I)
yields supA∈M\{0} ∥(I+H
n
Ω
′ 1/2 AΩ∥2 = ωξ ((I + Hn )
n
n)
and (27) gives


1/2

lim inf ωξ Hn′ (I + Hn′ )−1 − R2 ωΩ (Hn′ ) ≥ ∥ξ∥2 − ∥T0 ṽ∥2 − R2 φ(I) > E 2 − δ.


n→∞

Sending δ ↓ 0 proves the first equality in (7).
Step 4: Exact Uhlmann–Bures equivalence. Because Ω is cyclic and separating for M, it is
also cyclic and separating for M′ , so H is a standard-form Hilbert space Hstd for M′ in which
′
every normal positive functional τ ∈ (M′ )+
∗ admits a vector purification η ∈ H [1, 22]. For any
′
+
1/2
∗
A ∈ BR , η := AΩ induces τ := ωη |M′ ∈ (M )∗ satisfying τ (b) = ⟨b Ω, A Ab1/2 Ω⟩ ≤ R2 ωΩ (b) for
all b ∈ M′+ , so 0 ≤ τ ≤ R2 ωΩ |M′ and dB (ωξ |M′ , τ ) ≤ ∥ξ − AΩ∥ by (6). Conversely, let τ ∈ (M′ )+
∗
satisfy 0 ≤ τ ≤ R2 ωΩ |M′ , and let η ′ ∈ H be any vector purification of τ on M′ . By Sakai–Radon–
Nikodym on M′ , there exists a unique T ∈ M+ with 0 ≤ T ≤ RI such that ωT Ω |M′ = τ . For every
b ∈ M′ , ∥bη ′ ∥2 = τ (b∗ b) = ∥bT Ω∥2 , so the map bT Ω 7→ bη ′ extends uniquely to a partial isometry
V ∈ (M′ )′ = M (vanishing on (M′ T Ω)⊥ ) with ∥V ∥ ≤ 1 and V T Ω = η ′ . Setting A := V T ∈ M
gives ∥A∥ ≤ ∥V ∥∥T ∥ ≤ R and ∥ξ −AΩ∥ = ∥ξ −η ′ ∥. Taking the infimum over all vector purifications
η ′ ∈ H of τ yields inf ∥A∥≤R, ωAΩ |M′ =τ ∥ξ − AΩ∥ = inf ωη′ |M′ =τ ∥ξ − η ′ ∥. Notice that keeping ϕ1 = ξ
9


fixed equals the joint infimum dB (ωξ |M′ , τ ) in (6) even when ξ is not cyclic for M′ : by Araki’s
standard-form characterization [1] and the Russo–Dye theorem, for any fixed purification η0 of τ ,
supωη′ |M′ =τ Re⟨ξ, η ′ ⟩ = sup∥W ∥≤1, W ∈M Re⟨ξ, W η0 ⟩ = supU ∈U (M) Re⟨ξ, U η0 ⟩ depends only on the
functionals ωξ |M′ and τ (independently of the choice of purification ϕ1 of ωξ |M′ , which is also
manifest from Step 3). Taking the infimum over 0 ≤ τ ≤ R2 ωΩ |M′ completes (7).
Part (b). If ωξ |M′ ≤ R2 ωΩ |M′ , taking τ = ωξ |M′ in (7) gives EM (ξ, R) = 0, so the
unique minimizer A⋆ ∈ BR satisfies A⋆ Ω = ξ; conversely, if AΩ = ξ with ∥A∥ ≤ R, then
ωξ (b) = ⟨b1/2 Ω, A∗ Ab1/2 Ω⟩ ≤ R2 ωΩ (b) for all b ∈ M′+ . Taking the infimum over R proves the
√
first equality in (8). For ∥ξ∥ = 1, a contraction K ∈ M (∥K∥ ≤ 1) satisfies KΩ = p ξ
(p = ∥KΩ∥2 > 0) if and only if A := p−1/2 K ∈ M satisfies AΩ = ξ and ∥A∥ ≤ p−1/2 , yielding
pmax (ξ, 0) = CM (ξ, 0)−2 .
1/2
1/2
For the modular hierarchy, if AΩ = ξ then ∥∆M ξ∥ = ∥JM ∆M AΩ∥ = ∥A∗ Ω∥ ≤ ∥A∗ ∥ = ∥A∥,
1/2
and Jensen’s inequality on x 7→ e−x gives ∥∆M ξ∥ ≥ ∥ξ∥ exp(− 12 ⟨KM ⟩ξ̂ ) [3]. To exhibit unbounded
2
(and infinite) separation on ker(KM ), consider on C2 ⊗ C
M2 (C) ⊗ I2 the vacuum
√ with M = √
√
√
Ω = 1 − q |00⟩ + q |11⟩ (0 < q < 1/2) and target ξ = 1 − r |00⟩ + r |11⟩ (r = 1/2). Since
∆M = diag(1 − q, q) ⊗ diag((1 − q)−1 , q −1 ) fixes both |00⟩ and |11⟩, we have ξ ∈ ker(KM ) and
p
1/2
∥∆M ξ∥ = 1, whereas CM (ξ, 0) = 1/(2q) → +∞ as q ↓ 0 (and on ℓ2 (N) ⊗ ℓ2 (N) with Ω =
P √
P √
1/2
n σn |nn⟩ and ξ =
n rn |nn⟩ where supn rn /σn = ∞, we have ξ ∈ ker(KM ), ∥∆M ξ∥ = 1,
yet CM (ξ, 0) = +∞).
′
Part (c). For the lower bound in (9), let {Pk }N
orthogonal projections
k=1 ⊂ M be mutually
PN
P
αk
′
′
′
and set H := k=1 αk Pk ∈ M+ with αk ≥ 0. Then H (I + H ′ )−1 = N
k=1 1+αk Pk , so (7) yields
EM (ξ, R)2 ≥

N
X

sup


k=1 αk ≥0

αk
ωξ (Pk ) − αk R2 ωΩ (Pk )
1 + αk


=

N q
X

q

ωξ (Pk ) − R ωΩ (Pk )

k=1

2
+

,

α
using the elementary identity supα≥0 ( 1+α
a2 − αb2 ) = (a − b)2+ for all a, b ≥ 0 (for a ≤ b,
α
α
2
2
2
2
αb ≤ α(a − b ) ≤ 0 with equality at α = 0; for a > b, (a − b)2 − ( 1+α
a2 − αb2 ) =
1+α a − √
a
− 1 + α b)2 ≥ 0, with equality at α = (a − b)/b when b > 0 and as α → ∞ when b = 0).
( √1+α
For the upper bound in (9), every H ′ ∈ M′+ satisfies 0 ≤ M := H ′ (I + H ′ )−1 ≤ I and M ≤ H ′
(as (I + H ′ )−1 ≤ I), whence

ωξ H ′ (I + H ′ )−1 − R2 ωΩ (H ′ ) ≤ ωξ (M ) − R2 ωΩ (M ) ≤ HR2 ωξ |M′ ωΩ |M′ .


Taking the supremum over H ′ ∈ M′+ yields (9). The lower bound is attained whenever ωξ |M′ and
ωΩ |M′ commute in finite dimensions (taking {Pk } to be their joint eigenprojections).
For the upper bound, suppose E := EM (ξ, R) > 0, and suppose for contradiction that
E 2 = HR2 (ωξ |M′ ∥ωΩ |M′ ). By Part (a), choose a maximizing sequence Hn′ ∈ M′+ with J(Hn′ ) :=
ωξ (Mn ) − R2 ωΩ (Hn′ ) → E 2 , where Mn := Hn′ (I + Hn′ )−1 ∈ M′ satisfies 0 ≤ Mn ≤ I. Since
t2 /(1+t) ≥ t2 /(1+t)2 for all t ≥ 0, functional calculus gives Hn′ −Mn = (Hn′ )2 (I +Hn′ )−1 ≥ Mn2 ≥ 0.
Because ωξ (Mn ) − R2 ωΩ (Mn ) ≤ HR2 = E 2 ,
n→∞

0 ≤ R2 ∥Mn Ω∥2 = R2 ωΩ (Mn2 ) ≤ R2 ωΩ (Hn′ − Mn ) ≤ HR2 − J(Hn′ ) −−−→ 0.
As R > 0, ∥Mn Ω∥ → 0. For every A ∈ M, ∥Mn AΩ∥ = ∥AMn Ω∥ ≤ ∥A∥∥Mn Ω∥ → 0; since Ω is
cyclic for M and ∥Mn ∥ ≤ 1, it follows that Mn → 0 strongly on H. Thus ωξ (Mn ) = ⟨ξ, Mn ξ⟩ → 0,
forcing E 2 = limn→∞ J(Hn′ ) ≤ limn→∞ ωξ (Mn ) = 0, contradicting E > 0. Hence EM (ξ, R)2 <
HR2 strictly whenever EM (ξ, R) > 0 in arbitrary Type I, II, or III von√Neumann algebras.
√
2 ⊗ C2 with Ω =
Nevertheless, the constant 1 is asymptotically sharp: on C√
1 − δ |00⟩ + δ |11⟩
δ
(δ ∈ (0, R−2 )) and ξ = |11⟩, we have EM (ξ, R)2 = (1 − R δ)2 and HR2 = 1 − R2 δ, whence
√
EM (ξ, R)2
1 − R δ δ↓0
√ −−→ 1,
 =
HR2 ωξ |M′ ωΩδ |M′
1+R δ
10


2 = H
2
and exact non-trivial equality EM
R2 = ∥ξ∥ occurs when cyclicity of Ω is dropped (as in
Theorem 1.3(a) on qα = 0 sectors).
Finally, to prove (10), let K ∈ M (∥K∥ ≤ 1) satisfy p := ∥KΩ∥2 > 0 and ∥η̂ − ξ∥ ≤ ε, where
η̂ := p−1/2 KΩ. For any M ∈ M′ with 0 ≤ M ≤ I, the operator M 1/2 is a contraction commuting
with K, so

∥KM 1/2 Ω∥
ωξ (M ) − ε ≤ ∥M 1/2 ξ∥ − ∥M 1/2 (ξ − η̂)∥ ≤ ∥M 1/2 η̂∥ =
≤
√
p

s

q

q

ωΩ (M )
.
p

q

Whenever ωξ (M ) > ε, squaring and rearranging yields p ≤ ωΩ (M )/( ωξ (M ) − ε)2 ; taking the
infimum over 0 ≤ M ≤ I in M′ proves (10).

3

Rank-One Disentangling Secular Law and Thermal/Rindler
Phase Diagram

Proof of Theorem 1.2. Part (a). Let {|n⟩B } be an orthonormal eigenbasis of σ = ρB (Ω) > 0 with
P √
eigenvalues σn > 0, and let |Ω⟩ = n σn |en ⟩A ⊗ |n⟩B be the Schmidt decomposition (note that
ρA (Ω) need not be faithful; only σ > 0 on HB is needed). Letting JB denote complex conjugation
in the eigenbasis {|n⟩B } and V : HB → HA the isometry V |n⟩B = |en ⟩A , identify HA ⊗ HB
with Hilbert–Schmidt operators HS(HB , HA ) via |xA ⟩ ⊗ |yB ⟩ 7→ |xA ⟩⟨JB yB |. Then |Ω⟩ ↔ V σ 1/2 ,
(A ⊗ IB )|Ω⟩ ↔ AV σ 1/2 , and |uA ⟩ ⊗ |vB ⟩ ↔ |uA ⟩⟨JB vB |. Since σ is real-diagonal in {|n⟩B } (so
JB σJB = σ), setting ṽB := JB vB yields
EM (|uA ⟩ ⊗ |vB ⟩, R)2 = min

∥A∥≤R

2

AV σ 1/2 − |uA ⟩⟨ṽB | F .

Let Pu := |uA ⟩⟨uA |. For any A ∈ B(HA ) with ∥A∥ ≤ R, setting w := V ∗ A∗ uA ∈ HB gives ∥w∥ ≤
∥A∥ ≤ R, and the rank-one operator Aw := |uA ⟩⟨V w| satisfies ∥Aw ∥ = ∥w∥ ≤ R and Aw V =
Pu AV , whence ∥Aw V σ 1/2 − |uA ⟩⟨ṽB |∥2F = ∥Pu AV σ 1/2 − |uA ⟩⟨ṽB |∥2F ≤ ∥AV σ 1/2 − |uA ⟩⟨ṽB |∥2F
(note that when V is not unitary, other minimizers may differ on ker V ∗ without changing the
infimum). Because JB is anti-unitary and commutes with σ, we obtain
EM (|uA ⟩ ⊗ |vB ⟩, R)2 = min ∥σ 1/2 w − ṽB ∥2 = min ∥σ 1/2 w − vB ∥2 .
∥w∥≤R

∥w∥≤R

(28)

If vB ∈ Dom(σ −1/2 ) and R ≥ ∥σ −1/2 vB ∥, then w = σ −1/2 vB gives EM = 0, while for all µ ≥ 0,
µ
µ
⟨vB , σ+µI
vB ⟩ − µR2 ≤ µ(∥σ −1/2 vB ∥2 − R2 ) ≤ 0 (since σ+µI
≤ µσ −1 ), matching (11) at µ = 0.
Assume otherwise that either vB ∈
/ Dom(σ −1/2 ) or 0 < R < ∥σ −1/2 vB ∥. For any µ ≥ 0 and
any w with ∥w∥ ≤ R, completing the square in w yields
∥σ 1/2 w − vB ∥2 ≥ ∥σ 1/2 w − vB ∥2 + µ(∥w∥2 − R2 )
= (σ + µI)1/2 w − (σ + µI)−1/2 σ 1/2 vB

2

D

+ vB ,

E
µ
vB − µR2 ,
σ + µI

2 ≥ g(µ) := ⟨v , µ v ⟩ − µR2 for
where we used I − σ(σ + µI)−1 = µ(σ + µI)−1 . Hence EM
B σ+µI B
−1
1/2
all µ ≥ 0, with equality attained at w(µ) := (σ + µI) σ vB whenever ∥w(µ)∥2 = R2 . Define
F (µ) := ∥w(µ)∥2 = ⟨vB , σ(σ + µI)−2 vB ⟩ on (0, ∞). By dominated and monotone convergence
in the eigenbasis of σ, F is continuous and strictly decreasing on (0, ∞) with limµ→∞ F (µ) = 0
and limµ↓0 F (µ) = ∥σ −1/2 vB ∥2 > R2 (possibly +∞). Thus there exists a unique root µ⋆ (R) > 0
with F (µ⋆ ) = R2 . Evaluating at w(µ⋆ ) gives ∥σ 1/2 w(µ⋆ ) − vB ∥2 = µ2⋆ ⟨vB , (σ + µ⋆ I)−2 vB ⟩ = g(µ⋆ ),
proving (11) and (12).
Part (b). Let σn = (1 − q)q n and |cn |2 = (1 − p)pn (n ≥ 0).

11


(i) Subcritical (p < q). Directly, ∥σ −1/2 vB ∥2 =

(1−p)pn
q(1−p)
1−p
1
n=0 (1−q)q n = 1−q 1−p/q = (1−q)(q−p) < ∞.

P∞

By Part (a), EM (ξ, R) = 0 if and only if R ≥ ∥σ −1/2 vB ∥ (without needing ρA (Ω) faithful), giving
CM (ξ, 0) = ∥σ −1/2 vB ∥.
P
(ii) Critical (p = q). Here ∥σ −1/2 vB ∥2 = ∞
n=0 1 = +∞, so CM (ξ, 0) = +∞. For the upper
P∞
bound in (13), write vB = n=0 cn |n⟩B , choose N := ⌈2 log(1/ε)/ log(1/q)⌉, and define the rankP −1 cn
√ ⟨en |A in the Schmidt basis {|en ⟩A } of Part (a). Then
one cutoff operator AN := |uA ⟩ N
n=0
σn
−1
∞
2
n
N
2
2
∥AN ∥2 = N
n=N (1 − q)q = q ≤ ε , yielding CM (ξ, ε) ≤ N .
n=0 1 = N and ∥AN Ω − ξ∥ =
For the matching lower bound in (13), fix any R > 0 with EM (ξ, R) ≤ ε and test µ = (1 − q)q M
(M ∈ N) in (11):
!
∞
X
qn
2
2
2
M
ε ≥ EM (ξ, R) ≥ (1 − q)q
−R .
qn + qM
n=0

P

P

n

q
1
M −n ; at n = M , the summand is 1/2; and all terms
For 0 ≤ n ≤ M − 1, qn +q
M = 1+q M −n ≥ 1 − q
n ≥ M + 1 are positive. Hence
∞
X

M
X
qn
1
q
1
≥
M
−
qj + > M −
+ .
n
M
q +q
2
1−q 2
n=0
j=1
q
q
q
Selecting M := ⌈R2 + 1−q
+ 12 ⌉ ensures M − 1−q
+ 12 − R2 ≥ 1 while M < R2 + 1−q
+ 32 , whence

ε2 ≥ (1 − q) q M > (1 − q) q

q
+ 32
R2 + 1−q

.

Taking logarithms and solving for R2 proves the lower bound in (13). By contrast, every diagonal
P
tail projection P≥N := n≥N |n⟩⟨n| ∈ M′ satisfies ωξ (P≥N ) = q N = ωΩ (P≥N ) when p = q, so the
single-projection bound in (9) gives only R ≥ (q N/2 − ε)+ /q N/2 ≤ 1 for every N ≥ 0, failing to
detect the logarithmic divergence (13).
(iii) Supercritical (q < p < 1). Here p/q > 1, so CM (ξ, 0) = +∞. For the upper bound in (14),
take the cutoff operator AN with N := ⌈2 log(1/ε)/ log(1/p)⌉. Then ∥AN Ω − ξ∥2 = pN ≤ ε2 ,
while N < 1 + 2 log(1/ε)/ log(1/p) implies (p/q)N < (p/q)(p/q)2 log(1/ε)/ log(1/p) = (p/q) ε−2(1−γ)/γ
log(p/q)
= 1−γ
(using log(1/p)
γ ), giving
CM (ξ, ε)2 ≤ ∥AN ∥2 =

1 − p (p/q)N − 1
1 − p p/q
<
ε−2(1−γ)/γ .
1 − q p/q − 1
1 − q p/q − 1

′
For the lower bound in (14), consider the diagonal projection P≥N := IA ⊗ ∞
n=N |n⟩⟨n|B ∈ M ,
N
N
which satisfies ωξ (P≥N ) = p and ωΩ (P≥N ) = q . For any A ∈ M with ∥A∥ ≤ R, commutation
[A, P≥N ] = 0 and the triangle inequality give ∥P≥N ξ∥ − ∥P≥N (ξ − AΩ)∥ ≤ ∥AP≥N Ω∥ ≤ R∥P≥N Ω∥,
so EM (ξ, R) ≤ ε implies R ≥ (pN/2 − ε)+ /q N/2 for every integer N ≥ 0 (independently of
2)
N ≥ 4ε2 (so
whether ρA (Ω) is faithful). For any ε ∈ (0, 1/2), set N := ⌊ log(4ε
log p ⌋ ≥ 0. Then p

P

2

)
pN/2 − ε ≥ 12 pN/2 ) and N > log(4ε
log p − 1, yielding

1
R ≥
2

 N/2
p

q

>

1
2

r

q
(2ε)−(1−γ)/γ ,
p

which completes the proof.

4

Gauge-Center Obstructions and Universal Modular Blindness

Proof of Theorem 1.3. Part (a). Every operator A ∈ M = α∈S Mα decomposes uniquely as
L
A = α∈S Aα with Aα ∈ Mα and ∥A∥ = supα∈S ∥Aα ∥. Because the sector subspaces Hα = Pα H
are mutually orthogonal and invariant under M,
X √
X
X √
√
√
∥ξ − AΩ∥2 =
∥ rα ξα − qα Aα Ωα ∥2 =
rα +
∥ rα ξα − qα Aα Ωα ∥2 .
L

α:qα =0

α∈S

12

α:qα >0


Table 1: 65-digit interval-certified thermal/Rindler disentangling costs CM (|uA ⟩ ⊗ |vB ⟩, ε) (Theorem 1.2, Layer 2) for σn = (1 − q)q n (q = 1/2) and |cn |2 = (1 − p)pn , compared against exact
non-asymptotic bounds (13)–(14).
Regime

(p, q)

ε

Secular root µ⋆

Exact CM (ξ, ε)

Subcritical
Subcritical
Subcritical

(1/4, 1/2)
(1/4, 1/2)
(1/4, 1/2)

10−1
10−2
10−3

3.2692 × 10−2
2.1987 × 10−3
1.7806 × 10−4

1.500959
1.702806
1.728582

Analytic [LB, UB]
√
C0 = √3 ≈ 1.732051
C0 = √3 ≈ 1.732051
C0 = 3 ≈ 1.732051

Critical
Critical
Critical
Critical

(1/2, 1/2)
(1/2, 1/2)
(1/2, 1/2)
(1/2, 1/2)

10−1
10−2
10−3
10−4

6.9987 × 10−3
6.9321 × 10−5
6.9315 × 10−7
6.9315 × 10−9

2.289933
3.445856
4.303213
5.016124

[1.7731, 2.6458]
[3.1285, 3.7417]
[4.0536, 4.4721]
[4.8037, 5.1962]

Supercritical
Supercritical
Supercritical

(3/4, 1/2)
(3/4, 1/2)
(3/4, 1/2)

10−1
10−2
10−3

1.8739 × 10−5
2.8438 × 10−10
4.3158 × 10−15

19.432743
499.491776
12821.831085

[3.9452, 31.4388]
[101.27, 807.03]
[2599.6, 20716.1]

The constraint ∥A∥ ≤ R decouples completely into ∥Aα ∥ ≤ R independently for each α ∈ S.
√
√
Taking the infimum over each Aα yields the exact equality in (15) (using ∥ rα ξα −Aα ( qα Ωα )∥ =
√
√
√
√
∥ rα ξα − ( qα Aα )Ωα ∥ with ∥ qα Aα ∥ ≤ R qα ). Moreover, for every α with qα > 0 and every
√
√
√
√
Aα with ∥Aα ∥ ≤ R, the reverse triangle inequality gives ∥ rα ξα − qα Aα Ωα ∥ ≥ ( rα − R qα )+ ,
P
establishing the lower bound in (15) and the unbeatable floor Efloor (ξ) = ( qα =0 rα )1/2 .
√
√
Part (b). By Part (a), EM (ξ, R) = 0 if and only if EMα ( rα ξα , R qα ) = 0 for every α with
√
√
rα > 0. Applying Theorem 1.1(b) to each sector (Mα , Hα , Ω
α ) gives that EMα ( rα ξα , R qα ) = 0
p
holds if and only if rα ωξα |M′α ≤ R2 qα ωΩα |M′α , i.e., R ≥ rα /qα exp( 12 Dmax (ωξα |M′α ∥ωΩα |M′α )).
Taking the supremum over α yields (16), and since Dmax (ωξαp
|M′α ∥ωΩα |M′α ) ≥ 0 for normalized
states (testing M = IHα ), the classical-flux lower bound supα rα /qα follows.
Part (c). Assume qα > 0 for all α ∈ S. Each central projection Pα = Pα∗ ∈ Z(M) = M ∩ M′
satisfies SM (Pα AΩ) = A∗ Pα∗ Ω = Pα A∗ Ω = Pα SM (AΩ) for every A ∈ M, so Pα commutes with
∗ ⊆ S ∗ P , hence
the closure S M . Since Pα is bounded and self-adjoint, taking adjoints gives Pα SM
M α
∗ S
Pα commutes strongly with ∆M = SM
M (and also satisfies JM Pα JM = Pα ). Since ∆M Ω = Ω,
we obtain
∆M (Pα Ω) = Pα (∆M Ω) = Pα Ω,
√
and dividing by qα > 0 gives ∆M Ωα = Ωα for every α ∈ S. By linearity and closedness of
L √
∆M , every central target ξctr = α rα Ωα satisfies ∆M ξctr = ξctr and KM ξctr = 0, whence
1/2
∥∆M ξctr ∥ = ∥ξctr ∥p= 1 and ⟨KM ⟩ξctr = 0. Finally, substituting ξα = Ωαpinto (16) gives
L
CM (ξctr , 0) = supα rα /qα , while choosing the central operator A⋆ = α min( rα /qα , R) Pα ∈
P √
√
Z(M) satisfies ∥A⋆ ∥ ≤ R and attains the lower bound α ( rα − R qα )2+ in (15) identically.

5

Sharp Osterwalder–Seiler Transfer-Matrix Barrier

We first isolate the sharp pure-state trace-distance estimate relating Hilbert-space approximation
error to expectation shifts of bounded effects.
Lemma
√ 5.1 (Pure-State Effect Perturbation Bound). For any unit vectors η̂, ξ ∈ H with ∥η̂ −ξ∥ ≤
ε ∈ [0, 2] and any operator 0 ≤ P ≤ I,
s

⟨η̂, P η̂⟩ − ⟨ξ, P ξ⟩ ≤ ε 1 −

ε2
.
4

(29)

Proof. Since 0 ≤ P ≤ I, the variational
characterization of trace distance yields |⟨η̂, P η̂⟩ −
p
⟨ξ, P ξ⟩| ≤ 12 ∥|η̂⟩⟨η̂| − |ξ⟩⟨ξ|∥1 = 1 − |⟨η̂, ξ⟩|2 . Now 2 − 2 Re⟨η̂, ξ⟩ = ∥η̂ − ξ∥2 ≤ ε2 ≤ 2 implies
13


|⟨η̂, ξ⟩| ≥ Re⟨η̂, ξ⟩ ≥ 1 − ε2 /2 ≥ 0. Squaring gives 1 − |⟨η̂, ξ⟩|2 ≤ 1 − (1 − ε2 /2)2 = ε2 (1 − ε2 /4),
proving (29).
Proof of Theorem 1.4. Part (a). Let K ∈ A(O1 ) be any contraction (∥K∥ ≤ 1) with p :=
∥KΩ∥2 > 0 and ∥η̂ − ξ∥ ≤ ε, where η̂ := p−1/2 KΩ. Since P ∈ A(O2 ) commutes with K ∈ A(O1 ),
we have
1
⟨Ω, K ∗ KP Ω⟩ − qP
p

1
1
=
⟨Ω, (K ∗ K)P Ω⟩ − ⟨Ω, K ∗ KΩ⟩⟨Ω, P Ω⟩ = CovΩ (K ∗ K, P ).
p
p

⟨η̂, P η̂⟩ − qP =

By Lemma 5.1, ⟨η̂, P η̂⟩ − qP ≥ δP − ε 1 − ε2 /4, so whenever ηε > 0 we obtain CovΩ (K ∗ K, P ) ≥
p ηε > 0.
Now observe the sharp operator-variance bounds for effects 0 ≤ X ≤ I: since X 2 ≤ X,
VarΩ (X) = ωΩ (X 2 ) − ωΩ (X)2 ≤ ωΩ (X)(1 − ωΩ (X)). Applying this to X := K ∗ K ∈ A(O1 ) (which
satisfies 0 ≤ K ∗ K ≤ I and ωΩ (K ∗ K) = p) and to Y := P ∈ A(O2 ) (with ωΩ (P ) = qP ) gives
p

VarΩ (K ∗ K) ≤ p(1 − p),

VarΩ (P ) ≤ qP (1 − qP ).

Substituting these into (18) yields
q

q

p ηε ≤ CovΩ (K ∗ K, P ) ≤ θd p(1 − p) qP (1 − qP ).
Squaring and dividing by p > 0 gives (1 − p)qP (1 − qP )θ2d ≥ p ηε2 , which rearranges identically to
p qP (1 − qP )θ2d + ηε2


≤ qP (1 − qP )θ2d ,
A(O )

proving both inequalities in (19) (which also hold trivially when ηε = 0, giving pmax 1 ≤ 1 and
A(O )
Cnorm1 ≥ 1).
To prove exact sharpness for every d ≥ 1 and θ ∈ (0, 1), consider the (d + 1)-qubit Rokhsar–
Kivelson [18] purification of the classical
1D

 ferromagnetic Ising Markov chain with 2 × 2 doubly
1 1+θ 1−θ
stochastic transfer matrix W = 2 1−θ 1+θ (eigenvalues 1 and θ):
|Ω⟩ :=

v
u d−1
u1 Y
t
W

X
s0 ,...,sd ∈{0,1}

2 k=0

2 ⊗(d+1)
.
sk ,sk+1 |s0 , s1 , . . . , sd ⟩ ∈ (C )

Let A(O1 ) and A(O2 ) be the diagonal algebras on site 0 and site d, respectively. For any diagonal
X ∈ A(O1 ) and Y ∈ A(O2 ), CovΩ (X, Y ) is the classical covariance across d steps of the reversible
Markov kernel W , whose centered transition operator W0 has norm θ, so (18) holds with exact
constant θd . Take P := |0⟩⟨0|d ∈ A(O2 ) (qP = 1/2) and K := |0⟩⟨0|0 ∈ A(O1 ) (∥K∥ = 1), and set
d (ε = 0). Then p = ∥KΩ∥2 = 1/2 and ω (P ) = (W d )00 = (1 + θ d )/2, so δP = θ d /2.
target ξ := KΩ
ξ
Substituting qP = 1/2 and η0 = θd /2 into (19) yields
(1/4) θ2d
1
= = p,
2d
d
2
(1/4) θ + (θ /2)
2
attaining exact equality for every d ≥ 1 and every θ ∈ (0, 1).
Part (b). Under operator-norm covariance clustering | CovΩ (X, Y )| ≤ κ(d; |O1 |, |O2 |)∥X∥∥Y ∥,
applying the bound directly to X = K ∗ K (∥K ∗ K∥ ≤ 1) and Y = P (∥P ∥ ≤ 1) yields p ηε ≤
CovΩ (K ∗ K, P ) ≤ κ(d; |O1 |, |O2 |), giving (20).
Part (c). Consider an infinite-volume, unique-phase hypercubic Euclidean lattice field or
SU(N ) Wilson lattice gauge theory with translation- and reflection-invariant Euclidean Gibbs
measure µ. By temporal Osterwalder–Seiler reconstruction [17], the vacuum expectation ⟨Ω, XY Ω⟩
14


of bounded gauge-invariant diagonal configuration-space observables X ∈ Amag (Λ≤0 ) and Y ∈
Amag (Λ≥d ) on the time-zero slice τ = 0 equals the Euclidean expectation Eµ [f g], where f, g ∈
L∞ (µ) are bounded gauge-invariant measurable functions of the τ = 0 spatial spin or link variables
supported in the half-spaces x1 ≤ 0 and x1 ≥ d, respectively (in the Wilson gauge case, functions
of closed spatial Wilson loops lying in x1 ≤ 0 or x1 ≥ d).
Now apply Osterwalder–Seiler spatial reflection positivity along the x1 -axis [17, Theorem 2.2]:
site reflection Θsite across the hyperplane x1 = 0 fixes all links/spins inside x1 = 0 and maps
x1 < 0 to x1 > 0, so every lattice plaquette lies wholly in x1 ≤ 0 or wholly in x1 ≥ 0, yielding
the spatial Osterwalder–Seiler Hilbert space HOS with inner product ⟨[F ], [G]⟩OS := Eµ [Θsite F G].
†
Link reflection across x1 = 1/2 (which reverses link orientations via Ue 7→ Uθe
) implies positivity of
∗
the spatial transfer matrix Tsp = Tsp ≥ 0 [17], whose restriction Tsp,0 to the vacuum complement
−ma < 1.
[1]⊥
OS satisfies ∥Tsp,0 ∥ = θ = e
Set f0 := f − Eµ [f ], g0 := g − Eµ [g], and let S1 denote unit lattice translation along +x1 . Both
Θsite f0 and g̃0 := S1−d g0 are gauge-invariant, supported in x1 ≥ 0, and orthogonal to [1]OS in HOS .
d :
The equal-time spatial covariance factors through Tsp,0
d
[g̃0 ] OS .
CovΩ (X, Y ) = Eµ f0 g0 = Eµ Θsite (Θsite f0 ) S1d g̃0 = [Θsite f0 ], Tsp,0


Applying Cauchy–Schwarz in HOS gives | CovΩ (X, Y )| ≤ θd ∥[Θsite f0 ]∥OS ∥[g̃0 ]∥OS . Applying
Cauchy–Schwarz in L2 (µ) together with Θsite - and S1 -invariance of µ yields
∥[Θsite f0 ]∥2OS = Eµ f0 (Θsite f0 ) ≤ ∥f0 ∥L2 (µ) ∥Θsite f0 ∥L2 (µ) = ∥f0 ∥2L2 (µ) = VarΩ (X),


and identically ∥[g̃0 ]∥2OS ≤ ∥g0 ∥2L2 (µ) = VarΩ (Y ). Hence (18) holds unconditionally for all X ∈
Amag (Λ≤0 ), Y ∈ Amag (Λ≥d ), and d ≥ 1, so Part (a) yields (19) for every diagonal filter K ∈
Amag (Λ≤0 ).
√
For the 2D isotropic Euclidean Ising model in the disordered phase 0 < J < Jc = 12 log(1 + 2),
Onsager’s exact transfer-matrix diagonalization [16] yields the unique-phase spectral gap m(J) =
∗
∗
∗
2(J
e−2J = tanh J), so setting u := e2J ∈ (1, 1 +
√ − J) where sinh(2J) sinh(2J ) = 1 (equivalently
∗
2) gives the exact contraction factor θ(J) = e−2(J −J) = e2J tanh J = u(u − 1)/(u + 1) ∈ (0, 1).
3
At u = 3/2 (J = 12 log(3/2) ≈ 0.202733 < Jc ≈ 0.440687), θ = 32 · 1/2
5/2 = 10 identically, and
substituting θ = 3/10, qP = δP = 1/2, and ε = 0 into (19) gives qP (1 − qP )θ2d = 14 (9/100)d and
η02 = 14 , proving (21).
Remark 5.2 (Necessity of restricting Theorem 1.4(c) to Amag ). For non-diagonal quantum operators
acting on the equal-time Hilbert space Hτ =0 (such as electric-field or spin-flip projections outside
Amag ), neither (18) nor (19) holds at d = 1: on the canonical Osterwalder–Seiler reflectionP
1/2
1/2
positive isotropic 2D Ising transfer matrix T = V1 V2 V1 , where V1 = exp(J ∗ i Xi ) and
P
V2 = exp(J i Zi Zi+1 ) (sinh(2J) sinh(2J ∗ ) = 1) on an L = 8 periodic ring at J = 0.05 (exact
θ8 = ∥T0 ∥ = 0.055213), the disjoint single-site X-basis
projections K = |−⟩⟨−|0 ∈ A({0})
p
and P = |−⟩⟨−|1 ∈ A({1}) satisfy | CovΩ (K ∗ K, P )|/ Var(K ∗ K) Var(P ) = 0.498736 = 9.03 θ8
d (ε = 0), the actual
(owing to O(J) nearest-neighbor pair fluctuations in Ω). For target ξ = KΩ
postselection probability p = 1.255 × 10−5 exceeds the right-hand side of (19) (1.538 × 10−7 ) by a
factor of 81.6× (verified in Layer 2, test_theorem4_ising2d_magnetic_vs_quantum_necessity;
1/2
1/2
the site-cut transfer matrix V2 V1 V2 exhibits an analogous 81.7× violation). Generic nondiagonal local operators in A(Λ≤0 ) are therefore governed by the Hastings–Koma barrier of Part (b)
rather than Part (c).

6

Vacuum Entanglement Witnesses and Exact Lattice Benchmarks

Proof of Theorem 1.5. Part (a). Let |vB ⟩ ∈ VB be any unit vector, and let P := IA ⊗ |vB ⟩⟨vB | ∈
M′ . Given EM (|uA ⟩ ⊗ |vB ⟩, R) ≤ ε, for every δ > 0 there exists Aδ ∈ M with ∥Aδ ∥ ≤ R and
15


∥Aδ Ω − ξ∥ ≤ ε + δ (ξ = |uA ⟩ ⊗ |vB ⟩). The triangle inequality and commutation [Aδ , P ] = 0 give
directly (requiring neither cyclicity nor faithfulness of ρA (Ω) or ρB (Ω))
1 − ε − δ = ∥P ξ∥ − (ε + δ) ≤ ∥P ξ∥ − ∥P (ξ − Aδ Ω)∥
q

≤ ∥P Aδ Ω∥ = ∥Aδ P Ω∥ ≤ R∥P Ω∥ = R ⟨vB , ρB (Ω)vB ⟩.
Sending δ ↓ 0 gives
⟨vB , ρB (Ω)vB ⟩ ≥

(1 − ε)2
= λ0
R2

(∀ |vB ⟩ ∈ VB , ∥vB ∥ = 1).

Thus ρB (Ω)|VB ≥ λ0 IVB . By the Courant–Fischer min-max theorem, the d largest eigenvalues
P
λ1 ≥ λ2 ≥ · · · ≥ λd of ρB (Ω) satisfy λd ≥ λ0 (in particular dλ0 ≤ dj=1 λj ≤ 1).
Let p⋆ := (1 − (d − 1)λ0 , λ0 , . . . , λ0 , 0, 0, . . . ) (with d − 1 copies of λ0 ). We verify that p⋆
majorizes the full eigenvalue sequence λ = (λ1 , λ2 , . . . ) of ρB (Ω):
• For k = 1: since λ2 , . . . , λd ≥ λ0 , λ1 ≤ 1 −
• For 2 ≤ k ≤ d:
• For k > d:

j=1 λj ≤ 1 −

Pk

j=1 λj ≤ 1 =

Pk

⋆
j=2 λj ≤ 1 − (d − 1)λ0 = p1 .

Pd

j=k+1 λj ≤ 1 − (d − k)λ0 =

Pd

⋆
j=1 pj .

Pk

⋆
j=1 pj .

Pk

√
Both f (x) = −x log x (with 0 log 0 := 0) and f (x) = x are concave, non-negative, and subadditive
P
on [0, 1] with f (0) = 0. For any N ≥ d large enough that the tail sN := j>N λj satisfies sN ≤ λd ,
the finite probability vector λ(N ) := (λ1 , . . . , λN , sN ) is still majorized by (p⋆1 , . . . , p⋆d , 0, . . . , 0)
(since λ1 , . . . , λd remain its d largest entries). Finite-dimensional Karamata’s inequality and
PN
Pd
P
⋆
subadditivity yield ∞
j=1 f (λj ) + f (sN ) ≥
j=1 f (pj ), establishing (22) and (23).
j=1 f (λj ) ≥
At ε = 0 with R2 ≥ d, the spectrum p⋆ with λ0 = R−2 satisfies ρB (Ω) ≥ R−2 Id on its d-dimensional
1/2 ≤ R, attaining
support, so every pure target |uA ⟩ ⊗ |vB ⟩ in VB has CM (ξ, 0) = ⟨vB , ρ−1
B vB ⟩
equality in both bounds.
Part (b). Label the 8 vertices of the 3-plaquette strip by top row 0, 1, 2, 3 and bottom row
4, 5, 6, 7, with 10 links: three top horizontal (e0 , e1 , e2 ), three bottom horizontal (e3 , e4 , e5 ), and
four vertical (e6 , e7 , e8 , e9 ). Each link carries a Z2 electric-field qubit |se ⟩ ∈ {|0⟩, |1⟩} with electric
energy g 2 se = g 2 (1 − Ze )/2, and the three plaquette magnetic operators Bp1 = Xe0 Xe7 Xe3 Xe6 ,
Bp2 = Xe1 Xe8 Xe4 Xe7 , Bp3 = Xe2 Xe9 Xe5 Xe8 flip the four links around each plaquette. At every
Q
Q
Q
vertex v, Gauss’s law enforces e∋v Ze = +1, i.e., even electric-bit parity. Since 7v=0 e∋v Ze = I
(every link meets two vertices), exactly 7 constraints are independent, leaving dim Hphys =
210−7 = 8 physical basis states parameterized bijectively by the three plaquette electric-loop bits
(e1 , e2 , e3 ) ∈ {0, 1}3 via souter(pk ) = ek (3 links on p1 , 2 links on p2 , 3 links on p3 ), se7 = e1 ⊕ e2 ,
and se8 = e2 ⊕ e3 . Summing 1−Z2link across all 10 links yields
HE = 3

1 − Z1
1 − Z2
1 − Z3 1 − Z1 Z2 1 − Z2 Z3
3
3
1
1
+2
+3
+
+
= 5I− Z1 −Z2 − Z3 − Z1 Z2 − Z2 Z3 ,
2
2
2
2
2
2
2
2
2

while Bpk acts as Xk , proving (24) (independently verified against direct projection of the 1024dimensional link Hamiltonian in Layer 2).
Cutting the strip vertically through the top and bottom links of plaquette p2 puts Z2 in
the electric-flux center Z(A(O)) = CP0 ⊕ CP1 , where Pα projects onto e2 = α ∈ {0, 1}, and
L
L
decomposes Hphys = 1α=0 C2p1 ⊗ C2p3 with A(O) = 1α=0 M2 (C)p1 ⊗ Ip3 . By Perron–Frobenius
(since −HZ2 (g 2 ) has non-negative off-diagonal entries and is irreducible), the ground state Ω(g 2 )
is unique with strictly positive entries in the loop basis.
We now prove analytically that Ω(g 2 ) carries strictly positive-definite Schmidt matrices
M0 (g 2 ) > 0 and M1 (g 2 ) > 0 (full Schmidt rank 2 in both sectors, so Ωα (g 2 ) is cyclic and separating
for Mα ) for every g 2 > 0. Identifying C2p1 ⊗ C2p3 ∼
= M2 (C) via |e1 , e3 ⟩ 7→ |e1 ⟩⟨e3 |, the electric
16


energies in sectors e2 = 0 and e2 = 1 are EE (e1 , 0, e3 ) = 4e1 + 4e3 and EE (e1 , 1, e3 ) = 4 + 2e1 + 2e3 ,
so HZ2 (g 2 ) acts on pairs (A0 , A1 ) ∈ M2 (C) ⊕ M2 (C) by


HZ2 (g 2 )(A0 , A1 ) = h0 A0 + A0 h0 − A1 , h̃1 A1 + A1 h̃1 − A0 ,
!

h0 :=

!

0 −1
,
−1 4g 2

h̃1 :=

2g 2 −1
.
−1 4g 2

Split −HZ2 (g 2 ) = Ldiag + Lswap , where etLdiag (A0 , A1 ) = (e−th0 A0 e−th0 , e−th̃1 A1 e−th̃1 ) and
etLswap (A0 , A1 ) = (cosh(t)A0 + sinh(t)A1 , sinh(t)A0 + cosh(t)A1 ). Both semigroups preserve
the closed positive-semidefinite cone K+ := M2 (C)+ ⊕ M2 (C)+ for all t ≥ 0; by the Lie–Trotter
2
product formula, e−tHZ2 (g ) (K+ ) ⊆ K+ . Because the unique ground state Ω(g 2 ) = (M0 , M1 ) (with
eigenvalue λ0 ) has strictly positive entries, ⟨(I2 , I2 ), (M0 , M1 )⟩HS = Tr(M0 ) + Tr(M1 ) > 0, whence
2
etλ0 e−tHZ2 (g ) (I2 , I2 ) → (Tr M0 + Tr M1 )(M0 , M1 ) as t → ∞, proving M0 ≥ 0 and M1 ≥ 0 for
every g 2 > 0.
Suppose for contradiction that det M0 = 0. Since M0 ≥ 0 is nonzero, M0 = |u⟩⟨u| for some
nonzero u ∈ R2 . Substituting into the first Sylvester eigenvalue equation gives M1 = |v⟩⟨u| + |u⟩⟨v|
with |v⟩ := (h0 − λ20 I)|u⟩, whose determinant is det M1 = −(u0 v1 − u1 v0 )2 (machine-checked
in GaugeCenter.lean). Because M1 ≥ 0 requires det M1 ≥ 0, we must have u0 v1 = u1 v0 , so
|v⟩ = c|u⟩ (c > 0 since M1 =
̸ 0): thus |u⟩ is an eigenvector of h0 and M1 = 2c|u⟩⟨u|. Substituting
both into the second eigenvalue equation (h̃1 − λ20 I)M1 + M1 (h̃1 − λ20 I) = M0 forces |u⟩ to also be
an eigenvector of h̃1 , whence [h0 , h̃1 ]|u⟩ = 0. This is impossible for every g 2 > 0, since
!

[h0 , h̃1 ] =

0
2g 2
,
2
−2g
0

det[h0 , h̃1 ] = 4g 4 > 0

(formalized over arbitrary rational g 2 > 0 in z2_commutator_no_common_eigenvector). By
symmetry (0 ↔ 1), det M1 = 0 is equally impossible; therefore M0 (g 2 ) > 0 and M1 (g 2 ) > 0 strictly
for every g 2 > 0.
At strong coupling g 2 → ∞, the unperturbed vacuum is |0, 0, 0⟩ (EE = 0), while |0, 1, 0⟩
has electric energy 4g 2 and couples to |0, 0, 0⟩ via −X2 , so first-order perturbation theory gives
p
1/2
⟨0, 1, 0|Ω⟩ ∼ (4g 2 )−1 , q1 (g 2 ) ∼ (4g 2 )−2 , and CA(O) (ξctr , 0) = q0 /q1 ∼ 4g 2 , whereas ∥∆A(O) ξctr ∥ =
1 by Theorem 1.3(c). The high-precision values across g 2 ∈ {1/4, 1/2, 1, 2, 4} (certified by 65digit mpmath.iv interval-arithmetic Bauer–Fike gap and Davis–Kahan eigenvector enclosures
∥Ω̃ − Ω∥2 < 2.0 × 10−65 in Layer 2) are listed in Table 2 (where Z3 is the remote electric-flux
string operator on plaquette p3 and X2 = Bp2 is the central magnetic plaquette operator).
Part (c). On Z with discrete
Laplacian (−∆Z ψ)x = 2ψx − ψx−1 − ψx+1 , the dispersion is
q
√
2
2
u(k) := m + 2 − 2 cos k = m + 4 sin2 (k/2) (k ∈ [−π, π]), giving
1
X0d =
2π

Z π
0

cos(dk)
dk,
u(k)

1
P0d =
2π

Z π
0

cos(dk) u(k) dk

(d ≥ 0).

For every s > 0, (m2 + s − ∆Z )−1 has strictly positive matrix elements (as a Neumann series in the
non-negative shift operator on Z). Using the operator-monotone Stieltjes integral representations
Ω−1
KG =

1
π

Z ∞
0

s−1/2 (m2 + s − ∆Z )−1 ds,

ΩKG =

1
π

Z ∞
0

s−1/2 I − s(m2 + s − ∆Z )−1 ds,


we immediately obtain X0d > 0 and P0d < 0 for every d ≥ 1 and m > 0. Under partial transposition
(2) =
on
site (pd 7→ −pd ), the two-site
 the second


position and
 momentum covariance matrices are X
P00 |P0d |
X00 X0d
P00 −P0d
and (P (2) )Γ = −P
= |P0d
, which commute with common eigenbasis
X0d X00
| P00
0d P00
√
p
⊤
(1, ±1) / 2. Hence the smaller symplectic eigenvalue is ν− (m, d) = (X00 − X0d )(P00 + P0d ),
and
4ν− (m, d)2 = I1 (m, d) I2 (m, d),
(30)
17


where I1 (m, d) := π1 0π 1−cos(dk)
dk and I2 (m, d) := π1 0π (1 + cos(dk)) u(k) dk.
u(k)
(i) Proof that 4ν− (m, 1)2 < 1 for every m > 0. Substituting θ := k/2 ∈ [0, π/2] (so dk = 2 dθ,
1 − cos k = 2 sin2 θ, 1 + cos k = 2 cos2 θ) gives
R

I1 (m, 1) =

4
π

Z π/2

R

√

0

sin2 θ
m2 + 4 sin2 θ

I2 (m, 1) =

dθ,

4
π

Z π/2
0

p

cos2 θ m2 + 4 sin2 θ dθ.

√
Set λ := m2 + 2. Symmetrizing θ ↔ π2 − θ on [0, π/4], write s := sin2 θ, c := cos2 θ = 1 − s,
√
√
R π/4
u1 := m2 + 4s, and u2 := m2 + 4c, so that λI1 (m, 1) + λ−1 I2 (m, 1) = π4 0 F (θ) dθ, where


F (θ) := λ

s
c
+
u1 u2


+


1
(λ2 + u1 u2 )(su2 + cu1 )
.
cu1 + su2 =
λ
λu1 u2
2

1)
2
> 0 and w := y 2 − u1 u2 = (u2 −u
Introduce y := u1 +u
. For θ ∈ [0, π/4), we have 0 < u1 < u2 ,
2
4

u2 +u2

hence w > 0 and u1 u2 = y 2 − w > 0. Furthermore, λ2 = 1 2 2 = 2y 2 − u1 u2 = y 2 + w, so
λ2 + u1 u2 = 2y 2 . Since u22 − u21 = 4(c − s) = 4 cos(2θ) ∈ (0, 4] while u22 − u21 = (u2 + u1 )(u2 − u1 ) =
√
√
4y w, we obtain c − s = y w ≤ 1, hence y 2 w ≤ 1. Notice also that y 2 > 1 strictly (if y 2 ≤√ 1,
then w < y 2 ≤ 1 would give λ2 = y 2 + w < 2, contradicting λ2 = m2 + 2 > 2). Using s = 1−y2 w
√

and c = 1+y2 w gives
su2 + cu1 = y −

c−s
(u2 − u1 ) = y − yw = y(1 − w),
2

F (θ) =

2y 3 (1 − w)
.
λ(y 2 − w)

Thus F (θ) < 2 is equivalent to (y 2 + w)(y 2 − w)2 − y 6 (1 − w)2 > 0. Exact algebraic factorization
(machine-checked over Z[y, w] in KleinGordonNegativity.lean) yields
(y 2 + w)(y 2 − w)2 − y 6 (1 − w)2 = w P (y, w),

P (y, w) := 2y 6 − y 4 − y 6 w − y 2 w + w2 ,

together with the exact boundary sum-of-squares and derivative-free difference identities
y 4 P (y, w) = 2y 10 − 2y 8 − y 4 + 1 + (1 − y 2 w) y 8 + y 4 − y 2 w − 1


= (y 2 − 1)2 2y 6 + 2y 4 + 2y 2 + 1 + (1 − y 2 w) y 8 + y 4 − y 2 w − 1 .


Because y 2 > 1 and 0 < y 2 w ≤ 1, the first summand is strictly positive and both factors in the
second summand are non-negative (y 8 + y 4 − y 2 w − 1 ≥ y 8 + y 4 − 2 > 0). Hence F (θ) < 2 strictly
R π/4
on [0, π/4), so λI1 (m, 1) + λ−1 I2 (m, 1) = π4 0 F (θ) dθ < π4 · 2 · π4 = 2. By AM–GM,
4ν− (m, 1) = I1 (m, 1) I2 (m, 1) ≤
2

λI1 (m, 1) + λ−1 I2 (m, 1)
2

!2

<1

(∀ m > 0).

16
To prove strict monotonicity in m and the strict all-m lower bound 4ν− (m, 1)2 > 3π
2 , set
4
π
2
2
x := κ := m2 +4 ∈ (0, 1) (κ > 0) and substitute ϕ := 2 − θ, so that u(θ) = κ ∆(ϕ) with

R π/2

R π/2

∆(ϕ) := 1 − κ2 sin2 ϕ. Writing K(κ) = 0 ∆−1 dϕ and E(κ) = 0 ∆ dϕ for the complete
elliptic integrals of the first and second kind, standard reduction identities yield
p

I1 (m, 1) =


2 
E − (1 − x)K ,
πκ

I2 (m, 1) =


8 
(2x
−
1)E
+
(1
−
x)K
,
3πκ3

and likewise at d = 2 (using 1 − cos(2k) = 8 sin2 ϕ cos2 ϕ and 1+ cos(2k) = 2(1− 4 sin2 ϕ +4 sin4 ϕ)),

8κ 
(2
−
x)E
−
2(1
−
x)K
,
3πx2


8
2
2
I2 (m, 2) =
(7x
+
8x
−
8)E
+
(4x
−
12x
+
8)K
.
15πκx2

I1 (m, 2) =

18


Differentiating P1 (x) := x12 U (x)V (x), where U (x) := E−(1−x)K and V (x) := (2x−1)E+(1−x)K,
U
and E ′ (x) = E−K
via K ′ (x) = 2x(1−x)
2x gives directly
U ′ (x) = E ′ + K − (1 − x)K ′ =

K
,
2

3
V ′ (x) = 2E + (2x − 1)E ′ − K + (1 − x)K ′ = (2E − K).
2

Substituting U ′ = 12 K and V ′ = 32 (2E − K) into x3 P1′ (x) = x(U ′ V + U V ′ ) − 2U V yields
x3 P1′ (x) =

i


xh
K (2x − 1)E + (1 − x)K + 3 E − (1 − x)K (2E − K)
2


− 2 E − (1 − x)K (2x − 1)E + (1 − x)K


= −(K − E) (2 − x)E − 2(1 − x)K .
Multiplying by 3π16
2 x3 gives the exact factorization


d
16
2
4ν− (m, 1)2 = − 2 3 K − E (2 − x)E − 2(1 − x)K = − 3 K(κ) − E(κ) I1 (m, 2) < 0
dx
3π x
πκ
R π/2

2

2

ϕ
for every x ∈ (0, 1), because K(κ) − E(κ) = 0 κ sin
dϕ > 0 and I1 (m, 2) = π1 0π 1−cos(2k)
dk >
∆
u(k)
4
2
0. Since x = m2 +4 is strictly decreasing in m, m 7→ 4ν− (m, 1) is strictly increasing on (0, ∞).
8
16
At m ↓ 0, u(k) → 2 sin(k/2) gives I1 (0+ , 1) = π2 and I2 (0+ , 1) = 3π
(product 3π
2 ≈ 0.540380),
16
2
2
while m → ∞ gives 4ν− (m, 1) → 1; hence 3π2 < 4ν− (m, 1) < 1 strictly for every m ∈ (0, ∞)
(note that the preceding SOS/AM–GM proof provides an independent elementary derivation of
8
4ν− (m, 1)2 < 1 requiring no elliptic calculus). Similarly at d = 2 and m ↓ 0, I1 (0+ , 2) = 3π
and
56
448
+
2
I2 (0 , 2) = 15π , giving limm↓0 4ν− (m, 2) = 45π2 ≈ 1.008709 > 1.
(ii) Exact triple cancellation and explicit m ≥ 4 separability proof at d = 2. Setting ζ :=m−2 ∈
P
±1/2 n
(0, 1/4), the uniformly convergent binomial expansions (1+ζ(2−2 cos k))±1/2 = ∞
n=0
n ζ (2−

R
2n
1 π
n
n
d
2 cos k) together with π 0 (2 − 2 cos k) cos(dk) dk = (−1) n+d yield (25) and the exact d = 2
triple cancellation (26) of the ζ, ζ 2 , ζ 3 terms (certified in verify_zero_float.py).
To establish 4ν− (m, 2)2 > 1 with an explicit non-asymptotic remainder bound, expand the
P
n
exact elliptic formulas above in x = m24+4 ∈ (0, 1) using K(κ) = π2 ∞
n=0 an x and E(κ) =
(2n−1)!! 2
an
π P∞
n
n=0 1−2n x (an := ( (2n)!! ) > 0).
2

R

Direct term-by-term combination gives 4ν− (m, 2)2 =

16A2 (x)B2 (x), where
A2 (x) =

∞
X

αj xj ,

αj := aj

2j + 1
> 0,
4(j + 1)(j + 2)

∞
1 X
−
|βj |xj ,
2 j=1

|βj | := aj

j2 + j + 1
> 0.
(j + 1)(j + 2)(2j − 1)

j=0

B2 (x) =

2

+3j+3)
For every j ≥ 1, the ratio |βj+1 |/|βj | = (2j−1)(2j+1)(j
< 1, since the denominator exceeds
4(j+1)(j+3)(j 2 +j+1)
3
2
the numerator by 8j + 21j + 31j + 15 > 0 (verified in kg_d2_beta_strictly_decreasing).
P
Consequently, truncating at N = 7 yields A2 (x) > A2,7 (x) := 7j=0 αj xj > 0 and B2 (x) >
x8
x8
x
1
B2,7 (x) − |β8 | 1−x
for all x ∈ (0, 1). Moreover, on (0, 1/5], B2,7 (x) − |β8 | 1−x
≥ 12 − 18 1−x
≥ 12 − 32
=
15
1
32 > 0 (since |βj | ≤ |β1 | = 8 for all j ≥ 1), so multiplying the two strictly positive lower bounds
x4
gives 16A2 (x)B2 (x) − 1 > 1−x
q7 (x), where

(1 − x) 16A2,7 (x)B2,7 (x) − 1 − 16|β8 |A2,7 (x)x8
q7 (x) :=
x4
is an exact degree-11 rational polynomial whose 12 coefficients are all strictly positive (verified in
15626227 4
1
exact Q in verify_zero_float.py) except the single x4 term − 1073741824
x , while q7 (0) = 16384
.
4
1
Hence for every m ≥ 4 (so 0 < x = m2 +4 ≤ 5 ),


q7 (x) ≥

1
15626227 4
1
15626227
25333773
−
x ≥
−
=
> 0,
16384 1073741824
16384 1073741824 · 625
671088640000
19


Table 2: High-precision 3-plaquette Z2 Kogut–Susskind lattice gauge benchmark (Theorem 1.5(b),
10 links, dim Hphys = 8; 65-digit mpmath.iv interval-arithmetic Bauer–Fike gap and Davis–Kahan
eigenvector bounds ∥Ω̃ − Ω∥2 < 2.0 × 10−65 ). On pure electric-flux
center swaps ξctr , the modular
p
bound (1) of [3] is identically 1, whereas CA(O) (ξctr , 0) = q0 /q1 ∼ 4g 2 ; X2 = Bp2 is the central
magnetic plaquette operator and Z3 is the remote electric-flux string operator.
Gap ggap

g2

q1 (g 2 )

1/4 1.979185
1/2 2.379398
1
3.994791
2
7.919306
4 15.943786

C(ξctr , 0)

0.338870 1.396777
0.184845 2.099987
0.059962 3.959465
0.015556 7.955047
0.003904 15.973615

BRAM [3] C(X2 Ω, 0) C(Z3 Ω, 0) BRAM (Z3 Ω)
1.000000
1.000000
1.000000
1.000000
1.000000

85.2612
77.2127
139.855
425.174
1576.48

1690.36
1180.29
2697.13
14267.4
102101.0

1506.09
1079.09
2616.09
14156.1
101901.5

Table 3: Certified magnetic-subalgebra (Amag ) Reeh–Schlieder barriers in the exact Onsager 2D
isotropic Euclidean Ising model at J = 12 log(3/2) (exact contraction θ = 3/10, ma = log(10/3),
qP = δP = 1/2, ε = 0, Theorem 1.4(c), top) and 1D massive Klein–Gordon two-site vacuum
negativity vs. d = 2 separability (Theorem 1.5(c), bottom).
2D Isotropic Euclidean Ising Model on Amag (J = 12 log(3/2), exact θ = 3/10, ε = 0)
A

A

Separation d

mag
UB
Exact pmax

A

mag
UB
Decimal pmax

mag
Lower Bound
Cnorm

1
2
3
5
10

9/109
81/10081
729/1000729
95 /(95 + 1005 )
910 /(910 + 10010 )

8.2569 × 10−2
8.0349 × 10−3
7.2847 × 10−4
5.9049 × 10−6
3.4868 × 10−11

3.480102
11.156020
37.050535
411.523849
169350.878087

1D Massive Klein–Gordon Lattice Vacuum (65-dps Elliptic/Quadrature Certs)
Mass m

4ν− (m, 1)2 (< 1)

Negativity EN (m, 1)

4ν− (m, 2)2 (> 1, sep.)

0+ (limit)
1/10
1/2
1
2
5

16/(3π 2 ) ≈ 0.540380
0.545591
0.610847
0.711200
0.848826
0.963925

0.307742
0.302943
0.246455
0.170401
0.081950
0.018371

448/(45π 2 ) ≈ 1.008709
1.007294
1.001926
1.000320
1.000013
1.000000030

proving 4ν− (m, 2)2 > 1 unconditionally for every m ≥ 4.

7

Four-Layer Computational and Formal Verification

All algebraic identities, exact rational certificates, high-precision tables, and finite-dimensional
operator tests in this work are independently verified across four layers in the companion MIT
repository https://github.com/lluiseriksson/quantitative-reeh-schlieder-lean4:
Layer 1: Exact Rational/Integer Verification (verify/verify_zero_float.py): pure Q/Z arithmetic statically audited to contain zero floating-point literals, zero float/complex casts,
and zero floating-point library imports (explicitly guarded against -O). It verifies noncommuting 2 × 2 commutant-resolvent duality (with a strictly positive rational dual
witness) and Hockey-Stick domination via exact rational LDL⊤ positivity, Pythagorean
exact KKT saddle equality, asymptotic Hockey-Stick sharpness ratios, unbounded
ker(KM ) modular separation witnesses, exact rational thermal/Rindler bounds, gaugecenter superselection floor, Sylvester commutator invertibility det[h0 , h̃1 ] = 4g 4 > 0,
20


Rokhsar–Kivelson sharpness across (d, θ), all exact Onsager 2D Ising θ = 3/10 magnetic
barriers, exact 1D Klein–Gordon Q[ζ] expansions up to ζ 6 (certifying the d = 2 triple
cancellation +1/(64m8 ) and d = 1 sum-of-squares positivity), and all 12 exact rational
coefficients of the degree-11 polynomial q7 (x) certifying 4ν− (m, 2)2 > 1 for all m ≥ 4.
Layer 2: High-Precision Certificates and Operator Tests (verify/hp_certify.py, tests/
test_reeh_schlieder.py): 65-digit mpmath.iv interval enclosures (with rigorous
infinite-series tail bounds and interval-arithmetic Bauer–Fike gap and Davis–Kahan
eigenvector bounds ∥Ω̃ − Ω∥2 < 2.0 × 10−65 ) reproducing Tables 1–3, paired with
30 pytest -W error tests checking strong commutant-resolvent duality (d = 2, 3, 4),
Uhlmann–Bures equivalence, Hockey-Stick sandwiches on 30 random state pairs, rank-1
Stieltjes–Legendre secular roots, the direct 210 = 1024-dimensional 10-link Z2 Gausslaw reduction to dim Hphys = 8, PSD-cone Sylvester full-rank entanglement across
g 2 ∈ [0.05, 10], exact Rokhsar–Kivelson sharpness across 12 (d, θ) pairs, the L = 8
2D Ising magnetic satisfaction versus quantum X-basis counterexample (Remark 5.2),
Schur-concave entanglement/negativity bounds, and 1D Klein–Gordon elliptic derivative
monotonicity and N = 7 separability.
Layer 3: Auxiliary Algebraic Identities in Lean 4.36.0 (lean/): standalone pure-Init Lean 4.36.0
library with no Mathlib, compiled with -DwarningAsError=true, without sorry,
native_decide, or Classical.choice. All 20 declared lemmas and algebraic theorems across four modules (ResolventDuality, GaugeCenter, TransferBarrier,
KleinGordonNegativity) are audited by check_axioms.py via AuditAxioms.lean
with axioms strictly within {propext, Quot.sound}. To state the formalization scope
accurately, this layer checks auxiliary finite-dimensional and rational-cleared algebraic
steps: weak duality, Hockey-Stick scalar optimality, rank-1 completing-the-square, the
10-link electric-energy identity, the rational-entry algebraic case of the 2 × 2 commutator
obstruction (whereas the general complex-vector contradiction det[h0 , h̃1 ] = 4g 4 > 0 is
proved analytically in Section 6), cleared OS barrier rearrangement, Onsager disorderedphase contraction θ ∈ (0, 1), rational-cleared d = 1 Klein–Gordon SOS positivity
(kg_pointwise_strict_pos_rational), universal d = 2 decrease |βk+1 | < |βk |, and
(4)
the final scalar margin q7 (0) > |q7 |x4 for rational x ∈ (0, 1/5] (the 12 coefficients of
q7 are computed in Layer 1). All infinite-dimensional von Neumann algebra, Krein–
Šmulian, GNS spectral truncation, heat-semigroup, and elliptic-integral arguments are
proved analytically in Sections 2–6.
Layer 4: Reproducible Manuscript and Continuous Integration: self-contained LaTeX manuscript
paired with GitHub Actions continuous integration executing Layers 1–3 on every
commit (running Python without -O).

8

Discussion and Open Directions

Theorems 1.1–1.5 turn the qualitative Reeh–Schlieder theorem into an exact variational and
geometric framework spanning Type I/II/III von Neumann algebras, lattice gauge theories with
electric-flux centers, and reflection-positive gapped vacua. Three open problems naturally follow:
(1) Direct Type III1 continuum evaluation of (7): Evaluating the commutant-resolvent supremum
supH ′ ∈A(O′ )+ (ωξ (H ′ (I + H ′ )−1 ) − R2 ωΩ (H ′ )) for localized coherent or few-particle excitations
in free massive continuum QFT (using Tomita–Takesaki modular nuclearity and half-sided
modular inclusions [12, 8]) would yield sharp finite-ε continuum preparation constants beyond
Bisognano–Wichmann wedges.
(2) Non-Abelian SU(2) and SU(3) multi-plaquette center scaling: Extending the exact Z2 benchmark of Table 2 to multi-plaquette Kogut–Susskind SU(2) and SU(3) ladders (where electric21


flux center sectors carry (2j + 1)-dimensional edge-mode multiplicities [7, 9]) will quantify
the interplay between classical Casimir weights qj (g 2 ) and distillable non-Abelian sector
entanglement across the strong-to-weak coupling crossover.
(3) Quantitative Reeh–Schlieder for separated mixed states and distillable vacuum entanglement:
While Theorem 1.5(a) bounds cut entanglement across O|O′ sharply and Theorem 1.4 bounds
remote single-effect preparation across separated regions O1 , O2 , formulating a sharp dual
variational criterion connecting conjugate-pair Reeh–Schlieder costs between O1 and O2 to
the mixed-state logarithmic negativity EN (ρO1 O2 ) in interacting 4D lattice gauge theories
remains an open problem.

Disclosure
This research was directed, formulated, and audited by Lluis Eriksson, with algebraic exploration,
Lean 4 formalization, and manuscript drafting assisted by Google Antigravity AI tools. All
mathematical proofs, exact rational and high-precision certificates, and Lean 4.36.0 verifications
are publicly reproducible via the companion MIT repository.

References
[1] H. Araki, Bures distance function and a generalization of Sakai’s non-commutative Radon–
Nikodym theorem, Publ. Res. Inst. Math. Sci. 8, 335–362 (1972).
[2] K. Audenaert, J. Eisert, M. B. Plenio, and R. F. Werner, Entanglement properties of the
harmonic chain, Phys. Rev. A 66, 042327 (2002).
[3] J. Blanco-Romero and F. Almenares Mendoza, Modular lower bounds on Reeh–Schlieder state
preparation, arXiv:2605.18640 (2026).
[4] D. Bures, An extension of Kakutani’s theorem on infinite product measures to the tensor
product of semifinite w∗ -algebras, Trans. Amer. Math. Soc. 135, 199–212 (1969).
[5] H. Casini, M. Huerta, and J. A. Rosabal, Remarks on entanglement entropy for gauge fields,
Phys. Rev. D 89, 085012 (2014).
[6] N. Datta, Min- and max-relative entropies and a new entanglement monotone, IEEE Trans.
Inf. Theory 55, 2816–2826 (2009).
[7] W. Donnelly, Decomposition of entanglement entropy in lattice gauge theory, Phys. Rev. D
85, 085004 (2012).
[8] T. Faulkner, Proof of the QNEC, without assumptions and under a weight, arXiv:2611.11920
(2026).
[9] S. Ghosh, R. M. Soni, and S. P. Trivedi, On the entanglement entropy for gauge theories, J.
High Energy Phys. 09 (2015) 069.
[10] R. Haag, Local Quantum Physics: Fields, Particles, Algebras, 2nd ed., Springer, Berlin, 1996.
[11] M. B. Hastings and T. Koma, Spectral gap and exponential decay of correlations, Commun.
Math. Phys. 265, 781–804 (2006).
[12] S. Hollands and R. Longo, A new proof of the QNEC, Commun. Math. Phys. (2025),
arXiv:2503.04651.

22


[13] S. Hollands and K. Sanders, Entanglement measures and their properties in quantum field
theory, SpringerBriefs in Mathematical Physics 34, Springer, Cham, 2018.
[14] J. Kogut and L. Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys.
Rev. D 11, 395–408 (1975).
[15] B. Nachtergaele and R. Sims, Lieb–Robinson bounds and the exponential clustering theorem,
Commun. Math. Phys. 265, 119–130 (2006).
[16] L. Onsager, Crystal statistics. I. A two-dimensional model with an order-disorder transition,
Phys. Rev. 65, 117–149 (1944).
[17] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Phys. 110, 440–471
(1978).
[18] D. S. Rokhsar and S. A. Kivelson, Superconductivity and the quantum hard-core dimer gas,
Phys. Rev. Lett. 61, 2376–2379 (1988).
[19] H. Reeh and S. Schlieder, Bemerkungen zur Unitäräquivalenz von Lorentzinvarianten Feldern,
Nuovo Cimento 22, 1051–1068 (1961).
[20] S. J. Summers and R. Werner, The vacuum violates Bell’s inequalities, Phys. Lett. A 110,
257–259 (1985).
[21] S. J. Summers and R. Werner, Bell’s inequalities and quantum field theory. I. General setting,
J. Math. Phys. 28, 2440–2447 (1987).
[22] M. Takesaki, Theory of Operator Algebras I–II, Springer, Berlin, 2002–2003.
[23] M. Tomamichel, Quantum Information Processing with Finite Resources: Mathematical
Foundations, SpringerBriefs in Mathematical Physics 5, Springer, 2016.
[24] A. Uhlmann, The “transition probability” in the state space of a ∗-algebra, Rep. Math. Phys.
9, 273–279 (1976).
[25] L. van Luijk, A. Stottmeister, R. F. Werner, and H. Wilming, Embezzlement of entanglement,
quantum fields, and the classification of von Neumann algebras, arXiv:2401.07299 (2024).
[26] R. Verch and R. F. Werner, Distillability and positivity of partial transposes in general
quantum field systems, Rev. Math. Phys. 17, 545–576 (2005).
[27] E. Witten, APS Medal for Exceptional Achievement in Research: Invited article on entanglement properties of quantum field theory, Rev. Mod. Phys. 90, 045003 (2018).

23

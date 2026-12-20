# Self-Contained Perron Theory for Strictly Positive Kernels, Symmetrized Reversible Vacua, and Equivariant Spectral Enclosures for Coupled Z_2 Lattice Gauge Slices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2YDE42KFDY8Y3AA0/](https://airr.science/papers/ARR-2026-2YDE42KFDY8Y3AA0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2YDE42KFDY8Y3AA0/ARR-2026-2YDE42KFDY8Y3AA0-v2.pdf](https://airr.science/papers/ARR-2026-2YDE42KFDY8Y3AA0/ARR-2026-2YDE42KFDY8Y3AA0-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2YDE42KFDY8Y3AA0` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Perron theorem, strictly positive kernels, lattice gauge theory, Doob h-transform, Collatz-Wielandt bounds, Dirichlet form, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 3.58/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262yde42kfdy8y3aa0.v2](https://n2t.net/ark:/77985/a1arr20262yde42kfdy8y3aa0.v2)

## How to Cite

> Lluis Eriksson (2026). Self-Contained Perron Theory for Strictly Positive Kernels, Symmetrized Reversible Vacua, and Equivariant Spectral Enclosures for Coupled Z_2 Lattice Gauge Slices. AIRR.SCIENCE, ARR-2026-2YDE42KFDY8Y3AA0 (v2). https://airr.science/papers/ARR-2026-2YDE42KFDY8Y3AA0/

```bibtex
@article{arr_2026_2yde42kfdy8y3aa0,
  author  = {Lluis Eriksson},
  title   = {{Self-Contained Perron Theory for Strictly Positive Kernels, Symmetrized Reversible Vacua, and Equivariant Spectral Enclosures for Coupled Z_2 Lattice Gauge Slices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2YDE42KFDY8Y3AA0 (v2)},
  url     = {https://airr.science/papers/ARR-2026-2YDE42KFDY8Y3AA0/},
}
```

## Abstract

Version 1 of this record (ARR-2026-2YDE42KFDY8Y3AA0) formalized a Brouwer-free compactness existence proof and real geometric simplicity for strictly positive finite kernels, but left uniqueness up to scale, spectral-radius dominance, and all definitions of the coupled Z_2 lattice slice kernel dependent on unverified external companion preprints, omitted algebraic simplicity, and printed no formal signatures. Version 2 transforms the manuscript into a completely self-contained mathematical and machine-checked development with zero external proof imports. For any strictly positive n x n real kernel A (n >= 1), we prove from first principles: (i) Brouwer-free existence of an entrywise strictly positive eigenvector v >> 0 with lambda > 0 via compactness on {(r,x) in [0,R] x Delta_n: rx <= Ax}; (ii) Collatz-Wielandt enclosures with strictness off the Perron ray; (iii) direct uniqueness up to positive scale; (iv) strict complex spectral dominance |eta| < lambda for every eta in C \ {lambda} and complex geometric simplicity; and (v) left-right Perron biorthogonality (u^T v > 0), algebraic simplicity (ker_C(A - lambda I)^2 = ker_C(A - lambda I)), rank-1 spectral projection, and strict entrywise monotonicity. Applied to source-weighted Z_2 transfer kernels K_w(sigma,tau) = w(sigma) K_{L,beta}(sigma,tau) on Omega_L = {+1,-1}^L (L >= 1), we establish exact Walsh-Hadamard positive definiteness for beta > 0, exact similarity symmetrization S_w = D_w^{1/2} K_{L,beta} D_w^{1/2}, exact left-right duality u(sigma) = v(sigma)/w(sigma), weighted self-adjointness in L^2(Omega_L, w^{-1}), and exact detailed balance of the Doob h-transformed Markov chain under pi_w(sigma) proportional to v(sigma)^2/w(sigma). We further prove an ordered-field Dirichlet-form identity yielding a Frobenius-Rayleigh lower bound strictly beating w_min Z_beta^L, exact first- and second-order Hellmann-Feynman susceptibility-spectral-gap identities for exponential couplings w_gamma(sigma) = exp(gamma H(sigma)), and an equivariant orbit-reduction theorem yielding complete closed-form diagonalizations of the periodic coupled ring at L=2 and L=3 plus 4-orbit reduction at L=4. Thirty-five theorems covering the ordered-field, finite-sum, symmetrization, equivariant, variational, and 4x4/8x8 witness core are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited zero-float exact rational Python/SymPy suite (7 suites, 8/8 pytest -W error). No uniform-in-L spectral gap, thermodynamic limit, SU(N) gauge theory, or continuum mass gap is claimed.

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-2YDE42KFDY8Y3AA0 v2 [Mathematical Physics] 2026-12-08
Self-Contained Perron Theory for Strictly Positive
Kernels,
Symmetrized Reversible Vacua, and Equivariant
Spectral Enclosures
for Coupled Z2 Lattice Gauge Slices
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
Version 2 — December 8, 2026
AIRR.SCIENCE Record ARR-2026-2YDE42KFDY8Y3AA0 (superseding Version 1)
Abstract
Version 1 of this record (ARR-2026-2YDE42KFDY8Y3AA0) formalized a Brouwer-free com-
pactness existence proof and real geometric simplicity for strictly positive finite kernels, but left
uniqueness up to scale, spectral-radius dominance, and all definitions of the coupled Z2 lattice
slice kernel dependent on unverified external companion preprints, omitted algebraic simplicity,
and printed no formal signatures. Version 2 transforms the manuscript into a completely
self-contained mathematical and machine-checked development with zero external proof imports.
For any strictly positive n×n real kernel A (n≥ 1), we prove from first principles: (i) Brouwer-
free existence of an entrywise strictly positive eigenvector v≫ 0 with λ> 0 via compactness
on {(r,x) ∈ [0,R] × ∆n : rx≤Ax}; (ii) Collatz–Wielandt enclosures with strictness off the
Perron ray; (iii) direct uniqueness up to positive scale; (iv) strict complex spectral dominance
|η| < λ for every η ∈ C \{λ} and complex geometric simplicity; and (v) left–right Perron
biorthogonality (u⊤v > 0), algebraic simplicity (kerC(A−λI)2 = kerC(A−λI)), rank-1 spectral
projection, and strict entrywise monotonicity. Applied to source-weighted Z2 transfer kernels
Kw(σ,τ) = w(σ)KL,β(σ,τ) on ΩL = {+1,−1}L (L≥ 1), we establish exact Walsh–Hadamard
positive definiteness for β > 0, exact similarity symmetrization Sw = D1/2 w KL,βD1/2 w , exact left–
right duality u(σ) = v(σ)/w(σ), weighted self-adjointness in L2(ΩL,w−1), and exact detailed
balance of the Doob h-transformed Markov chain under πw(σ) ∝v(σ)2/w(σ). We further prove
an ordered-field Dirichlet-form identity yielding a Frobenius–Rayleigh lower bound strictly
beating wminZL β, exact first- and second-order Hellmann–Feynman susceptibility–spectral-gap
identities for exponential couplings wγ(σ) = eγH(σ), and an equivariant orbit-reduction theorem
yielding complete closed-form diagonalizations of the periodic coupled ring at L = 2 and L = 3
plus 4-orbit reduction at L = 4. Thirty-five theorems covering the ordered-field, finite-sum,
symmetrization, equivariant, variational, and 4 × 4/8 × 8 witness core are machine-checked in
standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within
[propext,Classical.choice,Quot.sound]), corroborated by an AST-audited zero-float exact
rational Python/SymPy suite (7 suites, 8/8 pytest-Werror). No uniform-in-L spectral gap,
thermodynamic limit, SU(N) gauge theory, or continuum mass gap is claimed.
Canonical Record: https://airr.science/papers/ARR-2026-2YDE42KFDY8Y3AA0/
Repository (MIT): https://github.com/lluiseriksson/perron-coupled-slice-vacuum-v
2 (tag v1.0.0)
1

--- Page 2 ---
1 Introduction
1.1 Context and Version 2 Resolution of Version 1 Weaknesses
Two companion studies in the Z2 lattice transfer-operator sequence demonstrated that introducing
a spatial intra-slice coupling w(σ) on an L-site slice breaks the row-sum constancy of the decoupled
transfer kernel KL,β, causing the uniform vector 1 to cease being a vacuum eigenvector [6], and
that the Hilbert projective metric cannot detect source-only or two-sided diagonal weights and
suffers exponential volume degeneration [3]. Version 1 of the present record discharged the Perron
existence dependency for strictly positive finite kernels via a clean Brouwer-free compactness
argument, and restored the normalized vacuum equation TwΩ = Ω at every finite L.
However, critical inspection of Version 1 identified five concrete scientific and archival short-
comings:
1. Non-self-contained Perron core: Theorem 3.2 (uniqueness up to scale) and the spectral-radius
domination claim imported an unstated domination theorem from companion preprint [3],
even though uniqueness up to scale and strict complex spectral dominance follow directly
from elementary comparison lemmas.
2. Omitted algebraic simplicity and Hilbert-space structure: Version 1 proved only real geometric
simplicity, left algebraic simplicity (ker(A−λI)2 = ker(A−λI)) unproved, and did not exploit
the exact similarity symmetrization Sw = D1/2 w KL,βD1/2 w that links Kw to reflection-positive
self-adjoint transfer operators and reversible Markov chains [8, 4].
3. Missing model definitions and domain quantifiers: Section 5 of Version 1 omitted explicit
mathematical definitions of ΩL, KL,β, and the ring weight, left L = 0, 1 edge cases unspecified,
and left λ unquantified in the normalized-vacuum theorem.
4. Notational ambiguity and unprinted formal signatures: Version 1 wrote v > 0 (ambiguous
against Pi-order notation) and printed no Lean theorem signatures or formalization-boundary
table.
5. Limited quantitative and finite-L analytic depth: Version 1 gave no quantitative enclosures on
λ(Kw), no variational or susceptibility identities, and no closed-form coupled-ring benchmarks
beyond L = 2 [3].
Version 2 resolves all five issues completely and self-containedly. Every mathematical definition,
domain hypothesis, and proof is given in full inside this paper, with explicit entrywise positivity
notation v≫ 0 (∀i, vi > 0). Beyond discharging all external dependencies, Version 2 establishes:
• a complete self-contained Perron package including strict complex spectral dominance (|η|<λ
for η ̸= λ), algebraic simplicity, rank-1 biorthogonal projection, and strict monotonicity
(Section 2);
• exact Walsh–Hadamard positive definiteness of KL,β for β > 0, similarity symmetrization
Sw, exact left–right Perron duality u(σ) = v(σ)/w(σ), L2(ΩL,w−1) self-adjointness, and
exact detailed balance of the Doob h-transformed vacuum chain under πw(σ) ∝v(σ)2/w(σ)
(Section 3);
• an ordered-field Dirichlet-form identity yielding a Frobenius–Rayleigh lower bound strictly tight-
ening the row-sum Collatz–Wielandt interval, exact first- and second-order Hellmann–Feynman
susceptibility–spectral-gap identities for wγ(σ) = eγH(σ), and a self-contained Birkhoff–Hopf
finite-L gap bound (Section 4);
• an equivariant orbit-reduction theorem yielding complete closed-form diagonalizations of the
periodic Z2 coupled ring for all (β,γ) at both L = 2 (4×4) and L = 3 (8×8), 4-orbit reduction
at L = 4 (16 × 16), and exact rational Pythagorean witnesses (Section 5);
2

--- Page 3 ---
• a standalone zero-Mathlib Lean 4.36.0 formalization of 35 audited theorems with printed
signatures and an explicit formalization-boundary table, corroborated by an AST-audited
zero-float Python/SymPy suite (Section 6).
1.2 Explicit Scope Boundaries and Attribution
Remark 1.1 (Classical foundations vs. Version 2 contributions). Finite-dimensional Perron theory
for strictly positive matrices is classical (Perron [9], Seneta [10]), as are the Birkhoff–Hopf projective
contraction theorem [1, 7], Doob h-transforms, and reflection positivity for finite-volume Ising-
type lattice models [8]. The concrete contributions of this manuscript are: (a) a self-contained,
zero-external-import proof architecture uniting Brouwer-free compactness existence, strict complex
dominance, algebraic simplicity, and ordered-field Dirichlet-form Rayleigh bounds; (b) the exact
coupling-susceptibility fluctuation–dissipation identity ∂2 γ log λ1(γ) = ∑ k≥2 λ1+λk λ1−λk ⟨ψk,Hψ1⟩2 and its spectral-gap inversion for source-weighted symmetric kernels; (c) complete closed-form S3 × Z2
block diagonalization and exact rational witnesses at L = 2, 3 plus 4-orbit compression at L = 4;
and (d) the standalone zero-Mathlib Lean 4.36.0 formalization and zero-float rational verification
artifact.
Remark 1.2 (What is deliberately not claimed). No spectral gap uniform in the spatial extent L is
proved or claimed here; indeed, the finite-L Birkhoff–Hopf bound λ2/λ1 ≤ tanh(|β|L) degenerates
exponentially as L→∞ (cf. [3, 5]). Nothing in this paper addresses the thermodynamic limit
L →∞, non-abelian SU(N) lattice gauge theories, continuum limits, or the four-dimensional
Yang–Mills mass gap problem.
2 Self-Contained Perron Theory for Strictly Positive Kernels
Throughout this section, let n≥ 1 be an integer, write [n] := {1,...,n}, and let A = (Aij)n i,j=1 ∈
Rn×n be entrywise strictly positive, written A≫ 0 (meaning Aij > 0 for all i,j ∈ [n]). For vectors
x,y∈ Rn, we write x≥ 0 if xi ≥ 0 for all i, x≫ 0 if xi > 0 for all i, and x≤y if y−x≥ 0. The
standard probability simplex is ∆n := {x∈ Rn : x≥ 0, ∑n i=1 xi = 1}.
2.1 Positivity Lemmas and Brouwer-Free Compactness Existence
Lemma 2.1 (Strict positivity under A, vanishing-entry annihilation, and positive eigenvalue).
Let A∈ Rn×n satisfy A≫ 0 (n≥ 1).
(i) If x≥ 0 and x̸= 0, then Ax≫ 0.
(ii) If z≥ 0, Az = λz for some λ∈ R, and zi0 = 0 for some i0 ∈ [n], then z = 0.
(iii) If v≫ 0 and Av = λv, then λ> 0.
Proof. (i) Pick j0 with xj0 > 0. For every i∈ [n], (Ax)i = ∑n j=1 Aijxj ≥Aij0 xj0 > 0. (ii) If z̸= 0,
then (i) gives 0 < (Az)i0 = λzi0 = 0, a contradiction. (iii) Since v ≫ 0 and n ≥ 1, (i) gives
λv1 = (Av)1 > 0, whence λ = (Av)1/v1 > 0.
Lemma 2.2 (Simplex sum bound and strict subgraph improvement). Let A≫ 0 (n≥ 1) and set
M := maxi,j Aij > 0 and R := nM.
(i) If x∈ ∆n and r∈ R satisfy rx≤Ax, then r≤R.
(ii) If x∈ ∆n and r∈ R satisfy rx≤Ax with strict inequality rxi0 < (Ax)i0 at some i0 ∈ [n], then
y := (Ax)/∑n i=1(Ax)i ∈ ∆n satisfies y ≫ 0 and there exists ε> 0 such that (r + ε)y ≤Ay
and r + ε≤R.
3

--- Page 4 ---
Proof. (i) Summing rxi ≤ (Ax)i over i∈ [n] yields
r = r
n∑
i=1
xi ≤
n∑
i=1
n∑
j=1
Aijxj ≤
n∑
i=1
M
n∑
j=1
xj = nM = R.
(ii) Since x ∈ ∆n, x ≥ 0 and x ̸= 0, so Ax ≫ 0 by Lemma 2.1(i), hence S := ∑n i=1(Ax)i > 0
and y = (Ax)/S ∈ ∆n satisfies y ≫ 0. Set z := Ax−rx≥ 0; by hypothesis zi0 > 0, so Az ≫ 0
by Lemma 2.1(i), meaning A(Ax) −r(Ax) ≫ 0. Dividing by S > 0 yields (Ay)i >ryi for every
i∈ [n]. Defining
ε := min
1≤i≤n
(Ay)i −ryi
yi
> 0,
we obtain (r + ε)yi ≤ (Ay)i for all i∈ [n], and part (i) yields r + ε≤R.
Theorem 2.3 (Brouwer-free existence of a strictly positive Perron eigenpair). For every n≥ 1
and every A∈ Rn×n with A≫ 0, there exist v∈ ∆n and λ> 0 such that v≫ 0 and Av = λv.
Proof. Set M := maxi,j Aij, R := nM, and define
K := {(r,x) ∈ [0,R] × ∆n : rx≤Ax}⊂ R × Rn.
Because (0,e1) ∈K (where e1 is the first standard basis vector), K is nonempty. Since [0,R]×∆n is
compact in Rn+1 and each map (r,x) ↦→ (Ax)i−rxi is continuous, K is a nonempty compact subset
of Rn+1. Therefore the continuous coordinate projection (r,x) ↦→r attains a global maximum on
K at some (λ,v) ∈K.
If λvi < (Av)i held for some i∈ [n], then Lemma 2.2(ii) would produce y∈ ∆n and ε> 0 with
(λ + ε,y) ∈K, contradicting the maximality of λ. Hence Av = λv. Since v∈ ∆n is nonzero and
nonnegative, Lemma 2.1(i) gives λvi = (Av)i > 0 for every i∈ [n]. Picking j0 with vj0 > 0 forces
λ> 0, and then vi = (Av)i/λ> 0 for all i∈ [n], i.e. v≫ 0 a posteriori.
2.2 Collatz–Wielandt Enclosures, Uniqueness, Strict Complex Dominance, and
Algebraic Simplicity
Theorem 2.4 (Collatz–Wielandt enclosure and strictness). Let A≫ 0 (n≥ 1) with Perron pair
(v,λ) (v≫ 0, Av = λv). For every vector x≫ 0:
min
1≤i≤n
(Ax)i
xi
≤ λ ≤ max
1≤i≤n
(Ax)i
xi
. (1)
Moreover, equality holds in the lower bound (equivalently, in the upper bound) if and only if
Ax = λx. In particular, if mx≤Ax with strict inequality at some coordinate, then m<λ.
Proof. Let m := mini(Ax)i/xi, so mx ≤ Ax. Choose i1 ∈ [n] maximizing xi/vi, and set C :=
xi1 /vi1 > 0. Then x≤Cv with xi1 = Cvi1 , so
mxi1 ≤ (Ax)i1 ≤ (A(Cv))i1 = λCvi1 = λxi1 .
Dividing by xi1 > 0 gives m≤λ. If mxi0 < (Ax)i0 for some i0, then either x = Cv (in which case
mxi0 < (Ax)i0 = λxi0 , so m<λ) or else xj0 <Cvj0 for some j0, in which case Ai1j0 > 0 yields the
strict inequality (Ax)i1 <λxi1 , again forcing m<λ. The upper bound and its strictness follow
symmetrically by minimizing xi/vi.
Theorem 2.5 (Self-contained uniqueness up to positive scale). Let A≫ 0 (n≥ 1). If v,w≫ 0
satisfy Av = λv and Aw = µw, then λ = µ and there exists c> 0 such that w = cv.
Proof. Applying Theorem 2.4 to x = w gives µ = mini(Aw)i/wi ≤ λ ≤ maxi(Aw)i/wi = µ, so
λ = µ. Setting c := mini(wi/vi) > 0, attained at i0, the vector z := w−cv satisfies z≥ 0, zi0 = 0,
and Az = λz. Lemma 2.1(ii) forces z = 0, i.e. w = cv.
4

--- Page 5 ---
Theorem 2.6 (Strict complex spectral dominance and complex geometric simplicity). Let A≫ 0
(n≥ 1) with Perron pair (v,λ) (v ≫ 0, Av = λv). Let η ∈ C and z ∈ Cn \{0} satisfy Az = ηz.
Then:
(i) |η|≤λ;
(ii) if |η| = λ, then η = λ and z = αv for some α∈ C \{0}.
Consequently, every eigenvalue η∈ C \{λ} satisfies |η|<λ strictly, and kerC(A−λI) = Cv.
Proof. Define u∈ Rn ≥0 \{0} by ui := |zi|. For every i∈ [n], the triangle inequality and Aij > 0
give
|η|ui = |(ηz)i| =
⏐⏐⏐⏐⏐⏐ n∑ j=1 Aijzj ⏐⏐⏐⏐⏐⏐ ≤ n∑ j=1 Aij|zj| = (Au)i. (2)
Choose i1 ∈ [n] maximizing ui/vi and set M := ui1 /vi1 > 0. Then u≤Mv with ui1 = Mvi1 , so
|η|ui1 ≤ (Au)i1 ≤ (A(Mv))i1 = λMvi1 = λui1 . (3)
Dividing by ui1 > 0 establishes (i): |η|≤λ.
Now assume |η| = λ. Then both inequalities in (3) must be equalities:
(a) (A(Mv−u))i1 = 0 with Ai1j > 0 and Mvj −uj ≥ 0 forces uj = Mvj > 0 for all j ∈ [n]. In
particular, zj ̸= 0 for every j ∈ [n].
(b) Equality in (2) at i = i1 reads |∑n j=1 Ai1jzj| = ∑n j=1 Ai1j|zj|. Writing Ai1jzj = rjeiθj with
rj = Ai1j|zj|> 0, squaring both sides yields ∑ j,krjrk(1 − cos(θj −θk)) = 0. Since rjrk > 0
and 1 − cos(θj −θk) ≥ 0, every pair satisfies cos(θj −θk) = 1, so all zj share a common phase
eiθ: zj = eiθ|zj| = eiθMvj for all j ∈ [n].
Setting α := Meiθ ∈ C \{0} gives z = αv, and substituting into Az = ηz yields λαv = ηαv, hence
η = λ.
Theorem 2.7 (Left Perron eigenvector, algebraic simplicity, rank-1 projection, and strict mono-
tonicity). Let A≫ 0 (n≥ 1) with right Perron pair (v,λ).
(i) Left Perron pair: Applying Theorem 2.3 to A⊤≫ 0 yields a unique (up to positive scale)
left eigenvector u≫ 0 satisfying A⊤u = λu with the same eigenvalue λ and strictly positive
pairing u⊤v = ∑n i=1 uivi > 0.
(ii) Algebraic simplicity: kerC(A−λI)2 = kerC(A−λI) = Cv; equivalently, λ is a simple root
of det(ηI−A) and admits no Jordan block of size ≥ 2.
(iii) Rank-1 biorthogonal projection: The matrix P := (u⊤v)−1vu⊤ satisfies P 2 = P, AP =
PA = λP, and Pv = v.
(iv) Strict monotonicity: If A1,A2 ∈ Rn×n satisfy 0 ≪A1 ≤A2 entrywise with A1 ̸= A2, then
λ(A1) <λ(A2) strictly.
Proof. (i) Theorem 2.3 applied to A⊤ ≫ 0 yields u ≫ 0 and µ > 0 with A⊤u = µu. Then
u⊤v = ∑ iuivi > 0, and λ(u⊤v) = u⊤(Av) = (A⊤u)⊤v = µ(u⊤v), forcing µ = λ. (ii) Suppose
w∈ Cn satisfies (A−λI)2w = 0. Then y := (A−λI)w∈ kerC(A−λI) = Cv by Theorem 2.6(ii),
so y = cv for some c∈ C. Taking the inner product with u gives
c (u⊤v) = u⊤y = u⊤(A−λI)w = ((A⊤−λI)u)⊤w = 0.
Since u⊤v > 0, we conclude c = 0, hence (A−λI)w = 0. (iii) Direct computation: (P 2)ik =
(u⊤v)−2vi(∑ j ujvj)uk = Pik, (AP )ik = (u⊤v)−1(Av)iuk = λPik, (PA)ik = (u⊤v)−1vi(A⊤u)k =
λPik, and (Pv)i = vi. (iv) Let u1 ≫ 0 be the left Perron vector of A1 and v2 ≫ 0 the right Perron
vector of A2. Because A2 −A1 ≥ 0 has at least one strictly positive entry (i0,j0), we have
(λ(A2) −λ(A1)) (u⊤ 1 v2) = u⊤ 1 (A2 −A1)v2 ≥ (u1)i0 ((A2)i0j0 − (A1)i0j0 )(v2)j0 > 0.
Dividing by u⊤ 1 v2 > 0 gives λ(A1) <λ(A2).
5

--- Page 6 ---
3 Source-Weighted Z2 Lattice Slices: Symmetrization and Doob
Reversibility
We now make every definition of the coupled Z2 slice model completely explicit, resolving Version 1’s
unstated hypotheses and domain ambiguities.
Definition 3.1 (Decoupled and source-weighted Z2 slice transfer kernels). Fix a spatial extent
L ∈ N with L ≥ 1 and a temporal coupling β ∈ R. Let ΩL := {+1,−1}L be the configuration
space of cardinality N := 2L ≥ 2, and set t := eβ > 0 and Zβ := eβ + e−β = 2 cosh β = t + t−1 > 0.
(i) The decoupled time-bond transfer kernel KL,β : ΩL × ΩL → (0,∞) is
KL,β(σ,τ) :=
L∏
j=1
eβσjτj = t
∑L
j=1 σjτj = tL−2dH(σ,τ),
where dH(σ,τ) := |{j ∈ [L] : σj ̸= τj}| is the Hamming distance.
(ii) Given any strictly positive source weight w : ΩL → (0,∞), the source-weighted transfer kernel
is
Kw(σ,τ) := w(σ) KL,β(σ,τ), i.e. Kw = DwKL,β, Dw := diag(w).
(iii) For L≥ 2 and spatial coupling γ ∈ R, the periodic coupled-ring weight is
wring L,γ (σ) := exp ( γHring(σ) ) , Hring(σ) := L∑
j=1
σjσj+1 (σL+1 := σ1).
(At L = 2, Hring(σ) = 2σ1σ2; the single-bond convention Hbond(σ) = σ1σ2 of [6, 3] is obtained
simply by replacing γ with γ/2.)
Proposition 3.2 (Walsh–Hadamard diagonalization and strict positive definiteness). For
every L ≥ 1 and β ∈ R, KL,β is symmetric, strictly positive, and has constant row
sum ∑ τ∈ΩL KL,β(σ,τ) = ZL β. Its orthonormal Walsh–Hadamard character eigenbasis
χS(σ) := 2−L/2 ∏ j∈Sσj (S ⊆ [L]) satisfies
(KL,βχS)(σ) = µS(β) χS(σ), µS(β) := (2 cosh β)L−|S|(2 sinh β)|S| = ZL β (tanh β)|S|. (4)
In particular, for every β > 0, all 2L eigenvalues µS(β) are strictly positive, so KL,β is strictly
positive definite.
Proof. Since KL,β(σ,τ) = ∏L j=1 eβσjτj is the L-fold tensor product of the 2 × 2 matrix K1,β =(
eβ e−β
e−β eβ
)
, which has orthonormal eigenvectors 1√ 2 (1, 1)⊤ (eigenvalue 2 cosh β) and 1√ 2 (1,−1)⊤
(eigenvalue 2 sinh β), taking the L-fold tensor product immediately yields (4), symmetry, strict
positivity, constant row sum µ∅(β) = ZL β, and strict positive definiteness for β > 0.
Theorem 3.3 (Coupled-slice vacuum restoration at every finite extent L≥ 1). For every L≥ 1,
every β ∈ R, and every strictly positive source weight w : ΩL → (0,∞) (in particular, w = wring L,γ
for all L≥ 2 and γ ∈ R):
(i) Kw is a strictly positive 2L × 2L kernel admitting a unique (up to positive scale) Perron
eigenvector v≫ 0 with strictly positive Perron eigenvalue λ = λ(Kw) > 0, algebraic multiplicity
1, and strict complex spectral dominance |η|<λ for all η∈ C \{λ}.
(ii) Defining the normalized transfer kernel Tw := λ(Kw)−1Kw and normalized Perron vacuum
Ω := v/∑ σ∈ΩL v(σ) ∈ ∆2L, we have Ω ≫ 0, ∑ σ Ω(σ) = 1, and TwΩ = Ω.
Proof. Since |ΩL| = 2L ≥ 2, w(σ) > 0, and KL,β(σ,τ) > 0, we have Kw ≫ 0, so Theorems 2.3–2.7
apply directly, establishing (i). For (ii), λ(Kw) > 0 and ∑ σv(σ) > 0 give Ω ≫ 0, ∑ σ Ω(σ) = 1,
and TwΩ = λ−1(∑ σv(σ))−1Kwv = Ω.
6

--- Page 7 ---
Theorem 3.4 (Similarity symmetrization, exact left–right duality, and Doob detailed balance).
Let L≥ 1, β ∈ R, and w : ΩL → (0,∞) be arbitrary, with Perron pair (v,λ) of Kw = DwKL,β.
(i) Exact similarity symmetrization: Setting Sw := D1/2 w KL,βD1/2 w = D−1/2 w KwD1/2 w , the
matrix Sw is real symmetric and strictly positive, with identical spectrum to Kw and Perron
eigenvector ψ1 := D−1/2 w v/∥D−1/2 w v∥2 ≫ 0. When β > 0, Sw is strictly positive definite, so
every eigenvalue of Kw is strictly real and strictly positive:
0 <λ2L ≤···≤λ2 <λ1 = λ(Kw).
(ii) Exact left–right Perron duality: The vector u(σ) := v(σ)/w(σ) ≫ 0 is an exact left
Perron eigenvector of Kw: (u⊤Kw)(τ) = λu(τ) for all τ ∈ ΩL.
(iii) Weighted Hilbert-space self-adjointness: With respect to the inner product ⟨f,g⟩w−1 :=∑
σ∈ΩL w(σ)−1f(σ)g(σ) on L2(ΩL,w−1), Kw is self-adjoint (⟨Kwf,g⟩w−1 = ⟨f,Kwg⟩w−1 ),
and strictly positive definite whenever β > 0.
(iv) Reversible Doob h-transformed Markov chain: The Doob transition kernel
Pw(σ,τ) := Kw(σ,τ) v(τ) λv(σ) > 0
is strictly positive and row-stochastic (∑ τ Pw(σ,τ) = 1), and the probability measure
πw(σ) := v(σ)2/w(σ)∑
σ′∈ΩL v(σ′)2/w(σ′) = ψ1(σ)2 (5)
satisfies exact detailed balance πw(σ)Pw(σ,τ) = πw(τ)Pw(τ,σ) and stationarity ∑ σπw(σ)Pw(σ,τ) =
πw(τ).
Proof. (i) Symmetry of KL,β gives S⊤ w = Sw, and D−1/2 w KwD1/2 w = D1/2 w KL,βD1/2 w = Sw exhibits
similarity, hence identical spectrum and Sw(D−1/2 w v) = λ(D−1/2 w v). For β > 0, Proposition 3.2
gives ⟨ϕ,Swϕ⟩ = ⟨D1/2 w ϕ,KL,βD1/2 w ϕ⟩> 0 for every ϕ̸= 0, proving strict positive definiteness and
hence 0 <λk <λ1 for all k≥ 2 (combining with Theorem 2.6). (ii) Using KL,β(σ,τ) = KL,β(τ,σ):
(u⊤Kw)(τ) = ∑
σ
v(σ)
w(σ) w(σ)KL,β(σ,τ) =
∑
σ
KL,β(τ,σ)v(σ) = (Kwv)(τ) w(τ) = λv(τ) w(τ) = λu(τ).
(iii) ⟨Kwf,g⟩w−1 = ∑ σ,τ KL,β(σ,τ)f(τ)g(σ) = ∑ σ,τ f(σ)KL,β(σ,τ)g(τ) = ⟨f,Kwg⟩w−1 . (iv) Row
stochasticity follows from ∑ τ Kw(σ,τ)v(τ) = λv(σ). Letting m(σ) := v(σ)2/w(σ) > 0,
m(σ)Pw(σ,τ) = v(σ)2 w(σ) · w(σ)KL,β(σ,τ)v(τ) λv(σ) = λ−1KL,β(σ,τ)v(σ)v(τ),
which is symmetric in (σ,τ). Dividing by ∑ σ′m(σ′) gives detailed balance for πw, and summing
over σ yields stationarity.
4 Dirichlet-Form Enclosures, Susceptibility–Gap Identities, and
Hopf Bounds
4.1 Ordered-Field Dirichlet Form and Frobenius–Rayleigh Enclosure
Theorem 4.1 (Dirichlet-form identity and Frobenius–Rayleigh lower bound). (i) Let S ∈
Rn×n be symmetric with S ≫ 0 and Perron pair (ψ,λ) (ψ≫ 0, Sψ = λψ). For every ϕ∈ Rn,
λ∥ϕ∥2 2 −⟨ϕ,Sϕ⟩ = 1 2 n∑ i,j=1 Sijψiψj ( ϕi ψi − ϕj ψj )2 ≥ 0, (6)
with equality if and only if ϕ is a scalar multiple of ψ.
7

--- Page 8 ---
(ii) Consequently, for every L≥ 1, β ∈ R, and w : ΩL → (0,∞), the Perron eigenvalue λ(Kw)
satisfies the explicit two-sided enclosure
wminZL β ≤ λFR(Kw) :=
∑
σ,τ∈ΩL w(σ)w(τ)KL,β(σ,τ) ∑
σ∈ΩL w(σ) ≤ λ(Kw) ≤ wmaxZL β, (7)
where wmin := minσw(σ) and wmax := maxσw(σ). Whenever w is non-constant, both
wminZL β <λFR(Kw) and λ(Kw) <wmaxZL β hold strictly.
Proof. (i) Expanding the square in the right-hand side of (6) and using Sij = Sji and (Sψ)i = λψi
yields
1
2
∑
i,j
Sij
(
ψj
ψi
ϕ2 i + ψi ψj ϕ2 j − 2ϕiϕj
)
=
∑
i
(Sψ)i
ψi
ϕ2 i − ∑
i,j
ϕiSijϕj = λ∥ϕ∥2 2 −⟨ϕ,Sϕ⟩.
Since Sijψiψj > 0 for all (i,j), the sum is nonnegative and vanishes iff ϕi/ψi = ϕj/ψj for all i,j.
(ii) The outer bounds wminZL β ≤ λ(Kw) ≤ wmaxZL β follow from Theorem 2.4 applied to x = 1,
with strictness whenever w is non-constant. Applying (i) to S = Sw and ϕ(σ) =
√
w(σ) gives
λFR(Kw) = ⟨√w,Sw √w⟩/∥√w∥2 2 ≤λ(Kw). Finally, because ∑ τ KL,β(σ,τ) = ZL β and KL,β ≫ 0,
∑
σ,τ
w(σ)w(τ)KL,β(σ,τ) −wminZL β ∑
σ
w(σ) =
∑
σ,τ
w(σ)(w(τ) −wmin)KL,β(σ,τ) ≥ 0,
strictly positive whenever w is non-constant.
4.2 Exact Hellmann–Feynman Fluctuation–Dissipation and Susceptibility–Gap
Inversion
Theorem 4.2 (Exact coupling derivatives and susceptibility–spectral-gap inversion). Fix L≥ 1,
β > 0, and any observable H : ΩL → R. For γ ∈ R, set wγ(σ) := eγH(σ), S(γ) := D1/2 wγ KL,βD1/2 wγ ,
and let {(λk(γ),ψk(γ))}2L k=1 be an orthonormal eigenbasis of S(γ) with λ1(γ) > λ2(γ) ≥···≥
λ2L(γ) > 0. Let πγ(σ) := ψ1(γ)(σ)2 be the reversible Doob measure (5). Then γ ↦→ λ1(γ) is
real-analytic and satisfies:
∂ log λ1(γ)
∂γ = Eπγ[H], (8)
χγ := ∂2 log λ1(γ) ∂γ2 = 2L ∑ k=2 λ1 + λk λ1 −λk ⟨ψk,Hψ1⟩2
= Varπγ(H) + 2
2L ∑
k=2
λk
λ1 −λk
⟨ψk,Hψ1⟩2. (9)
Consequently, whenever H is non-constant, γ ↦→ log λ1(γ) is strictly convex with χγ > Varπγ(H) >
0. Moreover, letting λsym 2 := max{λk : k≥ 2, ⟨ψk,Hψ1⟩̸= 0}≤λ2 be the largest excited eigenvalue
coupled to Hψ1, we have the sharp spectral-ratio lower bound
χγ − Varπγ(H)
χγ + Varπγ(H) ≤ λsym 2 λ1 ≤ λ2 λ1 , (10)
with equality in the first inequality if and only if all excited modes ψk (k≥ 2) with ⟨ψk,Hψ1⟩̸= 0
share the single eigenvalue λsym 2 .
Proof. Because λ1(γ) is an algebraically simple eigenvalue (Theorem 2.7(ii)) of the real-analytic
symmetric family S(γ), both λ1(γ) and the normalized positive eigenvector ψ1(γ) are real-analytic
8

--- Page 9 ---
in γ. Writing H also for the diagonal matrix diag(H(σ)), differentiating S(γ) = D1/2 wγ KL,βD1/2 wγ
twice gives
S′(γ) = 1 2 (HS + SH), S′′(γ) = 1 2 (HS′ + S′H) = 1 4 (H2S + 2HSH + SH2).
By first- and second-order Rayleigh–Schrödinger perturbation theory for the simple eigenvalue λ1:
λ′ 1 = ⟨ψ1,S′ψ1⟩ = λ1⟨ψ1,Hψ1⟩ = λ1Eπγ[H],
proving (8), and
λ′′ 1 = ⟨ψ1,S′′ψ1⟩ + 2
2L ∑
k=2
⟨ψk,S′ψ1⟩2
λ1 −λk
.
Expanding Hψ1 = ∑2L k=1⟨ψk,Hψ1⟩ψk gives
⟨ψ1,S′′ψ1⟩ = 1 2λ1 2L ∑ k=1 ⟨ψk,Hψ1⟩2 + 1 2 2L ∑ k=1 λk⟨ψk,Hψ1⟩2
= λ1(Eπγ[H])2 + 1 2 2L ∑ k=2 (λ1 + λk)⟨ψk,Hψ1⟩2,
while for every k ≥ 2, ⟨ψk,S′ψ1⟩ = 1 2 (λ1 + λk)⟨ψk,Hψ1⟩. Substituting both into χγ = λ′′ 1/λ1 −
(λ′ 1/λ1)2 yields
χγ =
2L ∑
k=2
λ1 + λk
2λ1
(
1 + λ1 + λk
λ1 −λk
)
⟨ψk,Hψ1⟩2
=
2L ∑
k=2
λ1 + λk
λ1 −λk
⟨ψk,Hψ1⟩2.
Using λ1+λk λ1−λk = 1 + 2λk λ1−λk and ∑2L k=2⟨ψk,Hψ1⟩2 = ∥Hψ1∥2 2 −⟨ψ1,Hψ1⟩2 = Varπγ(H) yields (9). Since λk > 0 for β > 0 (Theorem 3.4(i)) and x↦→ (λ1 + x)/(λ1 −x) is strictly increasing on (0,λ1),
bounding each term by (λ1 + λsym 2 )/(λ1 −λsym 2 ) gives χγ ≤ λ1+λsym 2 λ1−λsym 2 Varπγ(H), which algebraically
inverts to (10).
4.3 Self-Contained Birkhoff–Hopf Contraction and Volume Degeneration
Proposition 4.3 (Two-sided cross-ratio blindness and finite-L Hopf bound). For any A ≫ 0
(n≥ 2) and any u,v≫ 0, the projective cross-ratio
RA(i,i′; j,j′) := AijAi′j′
Aij′Ai′j
satisfies RDuADv = RA identically. For Kw = DwKL,β (L≥ 1, β ∈ R, w≫ 0):
max
σ,σ′,τ,τ′∈ΩL
RKw(σ,σ′; τ,τ′) = e4|β|L,
attained at σ = τ = (+1,..., +1) and σ′ = τ′ = (−1,...,−1). By the Birkhoff–Hopf contraction
theorem [1, 7], every subdominant eigenvalue η̸= λ(Kw) satisfies
|η|
λ(Kw) ≤ tanh
(log max RKw
4
)
= tanh(|β|L) < 1, (11)
while 1 − tanh(|β|L) = 2 e2|β|L+1 < 2e−2|β|L degenerates exponentially with L.
Proof. Two-sided cancellation RDuADv = RA is immediate because uiui′vjvj′ appears in both
numerator and denominator. For KL,β, log RKL,β(σ,σ′; τ,τ′) = β∑L k=1(σk −σ′ k)(τk −τ′ k); each
summand lies in {−4, 0, +4}, so the maximum is 4|β|L, attained at (+1,−1; +1,−1) (swapping
τ,τ′ if β < 0). Birkhoff–Hopf [1, 7] then gives (11).
9

--- Page 10 ---
5 Equivariant Orbit Reduction and Exact L = 2, 3, 4 Ring Bench-
marks
Theorem 5.1 (Equivariant Perron invariance and quotient orbit compression). Let A∈ Rn×n
satisfy A≫ 0 (n≥ 1) with Perron pair (v,λ).
(i) Symmetry invariance: If a permutation π of [n] preserves A (Aπ(i),π(j) = Aij for all i,j),
then vπ(i) = vi for all i∈ [n].
(ii) Quotient orbit lift: Suppose a group G acts on [n] preserving A, with orbit map orb :
[n] → [m] onto the m distinct G-orbits O1,...,Om. Then the compressed m×m orbit kernel
¯Aab := ∑ j∈Ob Aia,j (independent of the representative ia ∈Oa) is strictly positive, its Perron
eigenvalue equals λ(A), and lifting its Perron eigenvector ¯v≫ 0 via vi := ¯vorb(i) produces the
unique Perron eigenvector of A.
Proof. (i) Defining wi := vπ(i) > 0, reindexing the finite sum gives (Aw)i = ∑ j Aijvπ(j) =∑
j Aπ(i),π(j)vπ(j) = (Av)π(i) = λwi. By Theorem 2.5, w = cv for some c > 0. Summing over
i gives ∑ ivi = ∑ iwi = c∑ ivi, whence c = 1 and vπ(i) = vi. (ii) Orbit-independence of
¯Aab follows from G-invariance of A. For any eigenpair (¯v,µ) of ¯A, lifting vi := ¯vorb(i) yields
(Av)i = ∑m b=1(∑ j∈Ob Aij)¯vb = ∑m b=1 ¯Aorb(i),b¯vb = µvi. Taking (¯v,µ) to be the Perron pair of ¯A≫ 0
gives v≫ 0, so Theorem 2.5 identifies µ = λ(A) and v as the Perron eigenvector of A.
For the periodic coupled ring Kwring L,γ (L≥ 2), the dihedral-flip symmetry group GL := DL× Z2
(rotations, reflections, and global spin flip σ↦→−σ) preserves both KL,β and Hring, compressing
the 2L-dimensional Perron problem to the bracelet quotient |ΩL/GL| (sizes 2, 2, 4, 4, 8 for L =
2, 3, 4, 5, 6). In particular, at BOTH L = 2 and L = 3 the entire 2L×2L transfer matrix diagonalizes
completely in closed form.
Theorem 5.2 (Complete closed-form L = 2 and L = 3 coupled-ring spectra). Let β ∈ R and
t := eβ > 0.
(i) L = 2 (4 × 4): For arbitrary weights w+ > 0 on O+ = {(+, +), (−,−)} and w− > 0 on
O− = {(+,−), (−, +)}, the characteristic polynomial of Kw factors exactly as
det(λI−Kw) = det(λI−A2)
(
λ−w+(t2 −t−2) )( λ−w−(t2 −t−2) ) ,
where the spin-flip-even 2 × 2 orbit block is
A2 =
(
w+(t2 + t−2) 2w+
2w− w−(t2 + t−2)
)
.
Its larger root is λ1(Kw). For β > 0 and w+ ≥ w−, the true subdominant eigenvalue is
λ2 = max
(
w+(t2 −t−2), λeven − ) , while λsym 2 = λeven − satisfies Theorem 4.2 with exact equality
in (10).
(ii) L = 3 (8 × 8): Under S3 × Z2, Ω3 splits into the ferromagnetic orbit O3 =
{(+, +, +), (−,−,−)} (|O3| = 2, Hring = +3, weight w3 > 0) and the frustrated orbit
O1 (|O1| = 6, Hring = −1, weight w1 > 0). The 8 × 8 characteristic polynomial factors
completely into two 2 × 2 blocks and two multiplicity-2 linear factors:
det(λI−Kw) = det(λI−A3) det(λI−B3)
(
λ−λodd std )2 ( λ−λeven std )2,
where
A3 =
(
w3(t3 + t−3) 3w3(t + t−1)
w1(t + t−1) w1(t3 + 2t + 2t−1 + t−3)
)
,
B3 =
(
w3(t3 −t−3) 3w3(t−t−1)
w1(t−t−1) w1(t3 − 2t + 2t−1 −t−3)
)
,
10

--- Page 11 ---
Table 1: Exact zero-float rational witnesses across L = 2, 3, 4 (t = eβ). Every entry is verified
exactly over Q (and Q[√·] for odd-sector L = 3, 4 roots) by src/exact_verify.py; W1 and W3 are
also machine-checked in Lean 4.36.0.
Witness (L,t,w) Collatz [wminZL,wmaxZL] λFR Exact λ1 True λ2/λ1 Hopf tanh(βL)
W1 (2, 2, (7, 3)) [ 75 4 , 175 4 ] 661 20 = 33.05 135 4 = 33.75 7 9 ≈ 0.778 15 17 ≈ 0.882
W2 (2, 3, ( 7 6 , 6 7 )) [ 200 21 , 350 27 ] 183329 16065 ≈ 11.41 35 3 ≈ 11.67 8 9 ≈ 0.889 40 41 ≈ 0.976
W3 (3, 2, (3, 1)) [ 125 8 , 375 8 ] 105 4 = 26.25 225 8 = 28.125 114+3
√
769
225 ≈ 0.876 63 65 ≈ 0.969
W4 (4, 2, (4, 2, 1)) [ 625 16 , 625 4 ] 23657 272 ≈ 86.97 ∈ ( 9029 100 , 903 10 ) ≈ 0.823 255 257 ≈ 0.992
λodd std = w1(t−t−1)(t + t−1)2 = 8w1 sinh β cosh2 β, and λeven std = w1(t−t−1)2(t + t−1) =
8w1 sinh2 β cosh β. The Perron vacuum is the larger root of A3, the spin-flip-odd magnetization
sector B3 carries the true subdominant mode λ2 for ferromagnetic coupling w3 > w1 and
β > 0, and the even excited mode λeven 2 of A3 achieves exact equality in (10).
Proof. At L = 2, the spin-flip-even basis {e+ +,e+ −} with e+ ± = 1√ 2 ∑ σ∈O± 1σ yields A2 by Theo-
rem 5.1(ii), while the spin-flip-odd vectors 1++ − 1−− and 1+−− 1−+ are exact eigenvectors with
eigenvalues w±(t2 −t−2) since K2,β(++, +−) = K2,β(++,−+) = 1.
At L = 3, the S3-invariant even subspace span{1O3 , 1O1 } yields A3 directly by orbit lumping:
from (+, +, +), Hamming distances to O3 are {0, 3} (t3 + t−3) and to O1 are three at dH = 1
and three at dH = 2 (3(t + t−1)); from (+, +,−), distances to O3 are {1, 2} (t + t−1) and to O1
are {0, 1, 1, 2, 2, 3} (t3 + 2t + 2t−1 + t−3). Similarly, the S3-invariant odd subspace spanned by
1+++ − 1−−− and ∑∑ σ=1 1σ −∑∑ σ=−1 1σ yields B3. Finally, the 4-dimensional orthogonal
complement (the odd and even 2D standard S3-irreps, spanned by {σ1 − σ2, σ2 − σ3} and
{σ1σ3 − σ2σ3, σ1σ2 − σ2σ3}) vanishes identically on O3 = {(+, +, +), (−,−,−)}; hence Dw
acts on this 4D subspace as the scalar w1, and Proposition 3.2 immediately yields eigenvalues
w1µ1(β) = λodd std and w1µ2(β) = λeven std , each of multiplicity 2. Because Hring is S3 × Z2-invariant,
Hringψ1 lies strictly inside the 2D subspace of A3, so equality holds in (10) with λsym 2 = λeven 2 .
Exact L = 4 (16 × 16 → 4 × 4) orbit compression. At L = 4, D4 × Z2 partitions Ω4 into four
orbits: O0 = {+ + ++,−−−−} (size 2, Hring = +4), O1 (8 states with |∑σj| = 2, Hring = 0), O2
(4 adjacent-pair states + + −− etc., Hring = 0), and O3 = {+ − +−,− + −+} (size 2, Hring = −4).
The exact 4 × 4 decoupled orbit matrix is
M0(t) =


t4 + t−4 4(t2 + t−2) 4 2
t2 + t−2 t4 + 6 + t−4 2(t2 + t−2) t2 + t−2
2 4(t2 + t−2) t4 + 2 + t−4 2
2 4(t2 + t−2) 4 t4 + t−4

,
and by Theorem 5.1(ii), λ1(Kwring 4,γ ) is the Perron root of diag(e4γ, 1, 1,e−4γ)M0(t).
Exact rational witnesses and Pythagorean L = 3 lock. Table 1 collects four zero-float exact
witnesses across L = 2, 3, 4. Witness W3 (L = 3, t = 2, w3 = 3, w1 = 1, corresponding to the
periodic ring at γ = 1 4 ln 3 up to overall positive scale 31/4) produces the exact 3–4–5 Pythagorean
discriminant 902 + 1202 = 1502 in 8A3 = ( 195 180 20 105 ), giving exact rational Perron eigenpair λ1 = 225 8 ,
v|O3 = 6, v|O1 = 1, left Perron u|O3 = 2, u|O1 = 1, exact reversible measure πw(O3) = 4 5 ,
πw(O1) = 1 5 , Eπw[Hring] = 11 5 , Varπw(Hring) = 64 25 , and susceptibility χγ = 128 25 = 2 Varπw(Hring),
whose inversion (χγ −V )/(χγ + V ) = 1 3 recovers λeven 2 /λ1 = (75/8)/(225/8) = 1 3 exactly. Figures 1
and 2 illustrate the continuous coupling behavior of the enclosures, susceptibility enhancement,
and spectral gap vs. Hopf bound.
11

--- Page 12 ---
0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8
Spatial ring coupling γ
0.0
0.2
0.4
0.6
0.8
1.0
Normalized eigenvalue λ/(wmax Z3 β )
(a) L = 3 Perron Enclosures (β = ln 2)
Collatz--Wielandt [wmin Z3 β , wmax Z3 β ]
Frobenius--Rayleigh lower bound
Exact Perron λ1(Kwring)
Witness W3 (γ = 1 4ln 3)
0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8
Spatial ring coupling γ
0
2
4
6
8
10Susceptibility / Variance
W3: χγ = 128 25 = 2 Var
(b) Exact Fluctuation--Dissipation Enhancement (L = 3)
χγ = ∂2 γlog λ1(γ)
Varπw(Hring)
Autocorrelation enhancement 2λeven 2
λ1 − λeven 2 Var
Figure 1: Exact L = 3 periodic coupled-ring benchmarks at β = ln 2 (t = 2). (a) Normalized
Perron eigenvalue λ1/(wmaxZ3 β) inside the Collatz–Wielandt interval [wminZ3 β,wmaxZ3 β] alongside
the strictly sharper Frobenius–Rayleigh lower bound λFR (Theorem 4.1). (b) Exact coupling
susceptibility χγ = ∂2 γ log λ1(γ) versus Doob-vacuum variance Varπw(Hring) (Theorem 4.2), high-
lighting Witness W3 where χγ = 128 25 = 2 Varπw(Hring).
6 Formal Verification, Formalization Boundary, and Reproducibil-
ity
6.1 Standalone Zero-Mathlib Lean 4.36.0 Formalization and Printed Signatures
The file lean/PerronSliceVacuum.lean formalizes 35 audited theorems in standalone zero-Mathlib
Lean 4.36.0 [2] using only Init.Grind.Ring and Init.Grind.Ordered, compiled with -DwarningAsError
=true (0 sorry, 0 warnings, 0 native_decide). Running lean/AuditAxioms.lean confirms every single
declaration depends strictly on the three standard axioms [propext,Classical.choice,Quot.sound].
To ensure exact formal hypotheses are auditable directly from this manuscript (addressing
a core reproducibility critique of Version 1), we display representative theorem signatures over
an arbitrary ordered field F ([FieldF], [LEF], [LTF], [Std.IsLinearOrderF], [Std.LawfulOrderLTF],
[OrderedRingF]):
theorem non_eigenvec_strict_improvement {n : Nat} (hn : 0 < n)
{A : Fin n → Fin n → F} {x : Fin n → F} {r : F}
(hA : ∀ i j, 0 < A i j) (hx : ∀ j, 0 ≤ x j) (hsum1 : fsum x = 1)
(hsub : ∀ i, r * x i ≤ matVec A x i)
(hstrict : ∃ i0, r * x i0 < matVec A x i0) :
∃ (y : Fin n → F) (eps : F), (∀ i, 0 < y i) ∧ fsum y = 1 ∧
0 < eps ∧ ∀ i, (r + eps) * y i ≤ matVec A y i
theorem perron_algebraic_simplicity_jordan_exclusion {n : Nat} (hn : 0 < n)
{A : Fin n → Fin n → F} {u v w : Fin n → F} {lam : F}
(hA : ∀ i j, 0 < A i j) (hu : ∀ i, 0 < u i) (hv : ∀ i, 0 < v i)
(hu_eig : ∀ j, matVec (transp A) u j = lam * u j)
(hv_eig : ∀ i, matVec A v i = lam * v i)
(hgen : ∀ i, matVec A (fun j => matVec A w j - lam * w j) i =
lam * (matVec A w i - lam * w i)) : ∀ i, matVec A w i = lam * w i
theorem dirichlet_form_rayleigh_bound {n : Nat}
{S : Fin n → Fin n → F} {psi phi : Fin n → F} {lam : F}
(hS : ∀ i j, 0 < S i j) (hsym : ∀ i j, S i j = S j i)
(hpsi : ∀ i, 0 < psi i) (heig : ∀ i, matVec S psi i = lam * psi i) :
dot phi (matVec S phi) ≤ lam * dot phi phi
12

--- Page 13 ---
0.2 0.4 0.6 0.8 1.0
Temporal coupling β
0.0
0.2
0.4
0.6
0.8
1.0
Spectral ratio λk/λ1
(a) L = 2 Coupled Ring (γ = 1 4ln 3)
Hopf bound tanh(2β)
True odd-sector λ2/λ1
Decoupled tanh(β) (γ = 0)
Even-sector λeven 2 /λ1
0.2 0.4 0.6 0.8 1.0
Temporal coupling β
0.0
0.2
0.4
0.6
0.8
1.0
Spectral ratio λk/λ1
(b) L = 3 Coupled Ring (γ = 1 4ln 3)
Hopf bound tanh(3β)
True odd-sector λ2/λ1
Decoupled tanh(β) (γ = 0)
Even-sector λeven 2 /λ1
Witness W3 (β = ln 2)
Figure 2: Exact spectral ratios versus the Birkhoff–Hopf contraction bound tanh(βL) (Proposi-
tion 4.3) at fixed spatial coupling γ = 1 4 ln 3 for (a) L = 2 and (b) L = 3. The true subdominant
eigenvalue λ2 lies in the spin-flip-odd magnetization sector (BL), strictly above both the decoupled
rate tanh β and the spin-flip-even excited mode λeven 2 probed by Hring, while remaining strictly
below tanh(βL).
6.2 Explicit Formalization Boundary
Because standalone zero-Mathlib Lean 4.36.0 operates over an abstract ordered field F without
real-analysis completeness, complex-number trigonometry, or analytic differentiation libraries,
Table 2 explicitly delineates what is machine-checked in Lean 4.36.0 versus verified by exact
rational/symbolic Python/SymPy or proved analytically in prose.
6.3 AST Zero-Float Exact Verification and Artifact Inventory
The accompanying MIT-licensed repository (https://github.com/lluiseriksson/perron-cou
pled-slice-vacuum-v2, tag v1.0.0) executes the full pipeline in GitHub Actions CI:
1. lean-DwarningAsError=true-oPerronSliceVacuum.oleanPerronSliceVacuum.lean followed by LEAN
_PATH=.lean-DwarningAsError=trueAuditAxioms.lean confirming 35 audited theorems with zero
forbidden axioms.
2. pythonsrc/ast_zero_float_audit.py confirming 0 floating-point literals, numeric conversions, or
float libraries across src/exact_verify.py and tests/test_perron_slice_vacuum.py.
3. pythonsrc/exact_verify.py and pytest-Werror-v confirming all 7 exact rational/symbolic suites
(8/8 tests passing) and emitting data/exact_witnesses.json.
References
[1] GarrettBirkhoff. Extensionsof jentzsch’s theorem. Transactions of the American Mathematical
Society, 85(1):219–227, 1957.
[2] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
[3] Lluis Eriksson. Blind to the coupling: A second machine-checked obstruction at spatial extent.
AIRR.SCIENCE Record ARR-2026-6M8PMVHTMH8YZ9ND, 2026.
13

--- Page 14 ---
Table 2: Transparent formalization boundary separating the standalone zero-Mathlib Lean 4.36.0
core (35 audited theorems), exact zero-float Python/SymPy checks (7 suites, 8/8 pytest-Werror),
and prose real/complex analysis.
Mathematical
Component
Machine-Checked in Lean 4.36.0 Prose / Exact SymPy Layer
Perron existence
(Thm. 2.3)
Sum bound simplex_constraint_sum_bound,
strict step
non_eigenvec_strict_improvement, a
posteriori positivity
a_posteriori_positivity
Compactness attainment of max r
on K⊂ [0,R] × ∆n in Rn+1
(Heine–Borel)
Collatz–Wielandt,
uniqueness, simplicity,
monotonicity
(Thms. 2.4–2.7)
collatz_wielandt_enclosure,
collatz_wielandt_lower_strict,
perron_uniqueness_up_to_scale,
perron_real_geometric_simplicity,
perron_real_strict_dominance,
left_right_eigenvalue_eq, perron_algebra
ic_simplicity_jordan_exclusion,
perron_rank1_projection_properties,
perron_strict_monotonicity
Complex phase-alignment proof
for non-real η∈ C \ R (Thm. 2.6)
Symmetrization,
left–right duality, Doob
chain, self-adjointness
(Thms. 3.3–3.4)
source_weighted_similarity,
left_perron_duality_exact,
doob_markov_row_stochastic,
doob_detailed_balance_exact,
weighted_inner_product_self_adjoint,
normalized_vacuum_equation_restored
Walsh–Hadamard spectral
positivity at arbitrary L≥ 1
(Prop. 3.2); verified for L≤ 4 (30
modes) in Suite 7
Variational, susceptibility,
Hopf bounds
(Thms. 4.1–4.2,
Prop. 4.3)
row_sum_collatz_enclosure_Kw,
dirichlet_form_rayleigh_bound,
frobenius_rayleigh_lower_bound,
susceptibility_resolvent_identity,
susceptibility_spectral_gap_inversion,
cross_ratio_two_sided_blindness,
hopf_cross_ratio_extremal_L2_L3
Analytic Rayleigh–Schrödinger
differentiation in γ (Thm. 4.2);
exact symbolic zero-residual check
at L = 2, 3 in Suite 4; general-L
Birkhoff–Hopf contraction [1, 7]
Equivariance &
L = 2, 3, 4 benchmarks
(Thms. 5.1–5.2, Table 1)
equivariant_perron_invariance,
equivariant_orbit_compression_lift,
z2_L2_decoupled_and_coupled_breakdown,
z2_L2_exact_rational_witness,
z2_L3_decoupled_row_sum,
z2_L3_ring_exact_perron_witness_8x8,
z2_L3_standard_irrep_exact_eigenvalues
Full symbolic charpoly
factorizations (L = 2, 3), 4-orbit
L = 4 lumpability & exact quartic
root bracketing (Suites 1–3)
[4] Lluis Eriksson. The measure the spectral results were about: A machine-checked transfer
bridge for the spatial Z2 slice. AIRR.SCIENCE Record ARR-2026-2TTA0WSQBT89X964,
2026.
[5] Lluis Eriksson. Strict but not uniform: A machine-checked spectral gap at every finite extent
of the coupled slice. AIRR.SCIENCE Record ARR-2026-1A608PTGTC9XX9JZ, 2026.
[6] LluisEriksson. Wheretheelementaryreconstructionstops: Spatialcouplingbreakstheuniform
vacuum, machine-checked. AIRR.SCIENCE Record ARR-2026-4X084GVAYF87PB3F, 2026.
[7] Eberhard Hopf. An inequality for positive linear integral operators. Journal of Mathematics
and Mechanics, 12(5):683–692, 1963.
[8] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[9] Oskar Perron. Zur theorie der matrices. Mathematische Annalen, 64(2):248–263, 1907.
[10] Eugene Seneta. Non-negative Matrices and Markov Chains. Springer, 2nd edition, 2006.
14

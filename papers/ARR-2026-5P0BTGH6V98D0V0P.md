# Convexity, Rigidity, Exact Spectra, and Weak-* Continuity of Petz Monotone Contraction Coefficients

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5P0BTGH6V98D0V0P/](https://airr.science/papers/ARR-2026-5P0BTGH6V98D0V0P/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5P0BTGH6V98D0V0P/ARR-2026-5P0BTGH6V98D0V0P-v1.pdf](https://airr.science/papers/ARR-2026-5P0BTGH6V98D0V0P/ARR-2026-5P0BTGH6V98D0V0P-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5P0BTGH6V98D0V0P` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Mathematical physics, Operator algebras, Functional analysis
- **Keywords:** Petz monotone metrics, contraction coefficients, Choquet simplex, Hiai-Ruskai Conjecture 6.3, parallel sum, amplitude damping, Wigner-Yanase metric, weak-* continuity, quantum Doeblin minorization, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.64/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265p0btgh6v98d0v0p.v1](https://n2t.net/ark:/77985/a1arr20265p0btgh6v98d0v0p.v1)

## How to Cite

> Lluis Eriksson (2026). Convexity, Rigidity, Exact Spectra, and Weak-* Continuity of Petz Monotone Contraction Coefficients. AIRR.SCIENCE, ARR-2026-5P0BTGH6V98D0V0P (v1). https://airr.science/papers/ARR-2026-5P0BTGH6V98D0V0P/

```bibtex
@article{arr_2026_5p0btgh6v98d0v0p,
  author  = {Lluis Eriksson},
  title   = {{Convexity, Rigidity, Exact Spectra, and Weak-* Continuity of Petz Monotone Contraction Coefficients}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5P0BTGH6V98D0V0P (v1)},
  url     = {https://airr.science/papers/ARR-2026-5P0BTGH6V98D0V0P/},
}
```

## Abstract

We analyze the functional kappa -> eta_kappa^Riem(Phi) on the Petz simplex K = cl conv{kappa_s: s in [0,1]} of symmetric normalized monotone metric kernels. First (Theorem 3.1), we prove an exact parallel-sum master identity for binary Petz chi^2-information F_{kappa_s; sigma_0, sigma_1}(p) in every dimension d >= 2, yielding pointwise strict concavity F_kappa''(p) < 0 on (0,1) for every kappa in K and distinct faithful outputs. Second (Theorem 4.1 & Corollary 4.2), building on Hiai-Ruskai (2016, Prop. 5.5), we show kappa -> eta_kappa^Riem(Phi) is convex on K for projective CQ channels, harmonically convex for non-constant QC channels, and affine with unique maximizer p* = 1/2 for unitary/antiunitary Z_2-symmetric binary CQ channels in all d >= 2; specializing to Phi_{alpha,tau} yields eta_kappa^Riem(Phi_{alpha,tau}) = (alpha^2/(1+tau)) kappa((1-tau)/(1+tau)) for all kappa in K (confirming Hiai-Ruskai Conjecture 6.3) with a complete uniqueness criterion on alpha^2 + tau^2 <= 1. Third (Theorem 5.1), we prove qubit max-min proportionality and endpoint locking p*(0) = p*(1), characterize generic d=2 non-endpoint strict convexity gaps on conv{kappa_0, kappa_s} via a x b != 0 and |a| != |b| (with exact rational witness at s = 1/5), and construct an exact rational d=3 endpoint-breaking witness (p*(1) < 8/15 < p*(0)) extending by direct sum to all d >= 4. Fourth (Theorem 6.2), for qubit amplitude damping A_gamma we prove a simultaneous +z-axis reduction for all kappa in K, derive the exact extreme-point spectrum eta_{kappa_s}^Riem(A_gamma) = 1 - 2 gamma / (gamma + sqrt(gamma^2 + (1-gamma)(1+s)^2/s)), exact values eta_min = 1-gamma, eta_{x^-1/2} = sqrt(1-gamma), eta_WY(A_{1/2}) = 9/16 (uniquely at r* = 3/5), regular-variation lower bound (1-gamma)^{1-beta}, and the boundary-atom law mu_kappa({0}) > 0 => eta_kappa^Riem(A_gamma) = 1, proving strict failure of convexity and weak-* upper discontinuity at every kappa with eta_kappa^Riem(A_gamma) < 1. Fifth (Theorem 7.1), we prove weak-* continuity on K for every faithful-range channel Phi(D_n) subset D_d^+, Doeblin/Choi uniform contraction <= 1 - d lambda_min(J(Phi)), and quantitative boundary degeneration bounds for generalized amplitude damping A_{gamma,nu}. Four-layer verified (AST=(0,0,0), 85-dps mpmath.iv, 39/39 pytest -W error, and 27 pure-Init Lean 4.36.0 theorems strictly in {propext, Quot.sound}) at https://github.com/lluiseriksson/petz-choquet-contraction-hiai-ruskai-lean4 (v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-5P0BTGH6V98D0V0P v1 [Quantum Information] 16 Dec 2026

Convexity, Rigidity, Exact Spectra, and Weak-∗
Continuity
of Petz Monotone Contraction Coefficients
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
We investigate how the Petz monotone Riemannian contraction coefficient κ 7→ ηκRiem (Φ)
varies across the compact simplex K = conv{κs : s ∈ [0, 1]} of symmetric metric kernels.
Five main results are established. First (Theorem 3.1), for any faithful states σ0 , σ1 ∈
Dd+ (d ≥ 2), the binary classical-quantum (CQ) χ2κ -information Fκs (p) = p(1 − p)⟨σ0 −
σ1 , σ0 − σ1 ⟩pσ0 +(1−p)σ1 ,κs admits a superoperator parallel-sum representation whose operator
convexity forces pointwise strict concavity Fκ′′ (p) < 0 on (0, 1) whenever σ0 ̸= σ1 . Second
(Theorem 4.1 and Corollary 4.2), building on the variational pinching identities of Hiai
and Ruskai (2016), κ 7→ ηκRiem (Φ) is convex on K for projective CQ channels, harmonically
convex for non-constant quantum-classical (QC) channels, and affine on K for Z2 -symmetric
binary CQ channels in every d ≥ 2 (with unique maximizer p∗ = 1/2 for faithful distinct
outputs); specializing to Φα,τ confirms Conjecture 6.3 of Hiai and Ruskai (2016) and
establishes a sharp uniqueness criterion across α2 + τ 2 ≤ 1. Third (Theorem 5.1), in
d = 2 an exact cross-product invariance forces Fκ1 (p) = (1 − |a × b|2 /|a − b|2 )Fκ0 (p) and
locks the endpoint maximizers p∗ (0) = p∗ (1), whereas every non-commuting qubit pair
of unequal purities exhibits a strict convexity gap along conv{κ0 , κs } (s ∈ (0, 1)), and an
explicit rational qutrit witness (embedded into all d ≥ 4) demonstrates strict convexity
gaps on the endpoint chord conv{κ0 , κ1 } in every d ≥ 3. Fourth (Theorem 6.2), for qubit
amplitude damping Aγ , a two-case Cauchy–Schwarz and Chebyshev covariance argument
reduces ηκRiem (Aγ ) to the +z-axis simultaneously for all κ ∈ K,√giving the exact algebraic
Riem
extreme-point spectrum, ηWY
(A1/2 ) = 9/16, ηxRiem
1 − γ, and the boundary−1/2 (Aγ ) =
atom law µκ ({0}) > 0 =⇒ ηκRiem (Aγ ) = 1, which implies strict failure of convexity
on K and failure of weak-∗ upper semicontinuity at every κ with ηκRiem (Aγ ) < 1. Fifth
(Theorem 7.1), uniform faithfulness of the range Φ(Dn ) ⊂ Dd+ is sufficient for weak-∗
continuity of κ 7→ ηκRiem (Φ) on K in all dimensions n, d ≥ 2, and full-rank Choi channels
satisfy supκ∈K ηκRiem (Φ) ≤ 1 − d λmin (J(Φ)) < 1, yielding explicit quantitative boundary
asymptotics for generalized amplitude damping Aγ,ν as min{ν, 1−ν} → 0+ . Finite polynomial
identities over Z/Q, exact rational witnesses, and 85-digit interval bounds are machinechecked in Python and pure-Init Lean 4.36.0 (27 finite algebraic theorems, zero sorry, zero
Classical.choice); all analytic and operator-theoretic steps are proved in the text.

1

Introduction and Main Results

Monotone Riemannian metrics on the open manifold Dd+ of faithful d × d density matrices were
classified by Petz [10] via operator-monotone functions and linked to strong data processing
inequalities by Lesniewski and Ruskai [8] and Hiai and Ruskai [5]. Each symmetric normalized
Petz metric gκ is indexed by a kernel κ in the compact convex simplex K = conv{κs : s ∈ [0, 1]},

1


whose extreme points
1+s
κs (x) :=
2


1
1
+
x + s 1 + sx


,

s ∈ [0, 1], x > 0,

(1)

interpolate between the minimal (Bures/SLD) kernel κmin = κ1 and the maximal (RLD)
kernel κmax = κ0 . For any quantum channel (completely positive, trace-preserving map)
Φ : Mn (C) → Md (C) (n ≥ 2), the Riemannian contraction coefficient
ηκRiem (Φ) :=

⟨Φ(X), Φ(X)⟩Φ(ρ), κ
⟨X, X⟩ρ, κ
+
ρ∈Dn
, X∈M sa \{0}
sup

(2)

n

Tr(X)=0

controls infinitesimal contraction of quantum f -divergences, χ2κ -divergences, channel partial
orders, and reverse data processing inequalities [8, 11, 5, 6, 2, 3]. Whenever Φ(ρ) is rank-deficient
on some ρ ∈ Dn+ , note that −Cρ ≤ X ≤ Cρ implies −CΦ(ρ) ≤ Φ(X) ≤ CΦ(ρ) by positivity
of Φ, so supp(Φ(X)) ⊆ supp(Φ(ρ)) automatically and the numerator in (2) is evaluated on
supp(Φ(ρ)) (equivalently via limζ→0+ ⟨Φ(X), Φ(X)⟩Φ(ρ)+ζ1d ,κ ), matching [5].
While Hiai and Ruskai [5, Proposition 5.5] established monotonicity of κ 7→ ηκRiem (Φ) with
respect to the pointwise order on K for CQ and QC channels, the broader functional-analytic
behavior of κ 7→ ηκRiem (Φ) across K (convexity versus failure of convexity, affineness, strict
convexity gaps, and weak-∗ continuity) has remained largely unexplored. In particular, for the
non-unital binary CQ qubit channel Φα,τ : M2 (C) → M2 (C) defined by

Φα,τ w0 I + w1 σx + w2 σy + w3 σz := w0 I + αw1 σx + τ w0 σz
(α ≥ 0, α2 + τ 2 ≤ 1), (3)
Riem , η Riem , η Riem , and every extreme-point value
Hiai and Ruskai [5, Theorem 6.2] computed ηmax
min
WY
1−s 2 2
Riem
2
Riem ,
ηκs (Φα,τ ) = α /(1−( 1+s ) τ ) (Eq. (46)), while obtaining only midpoint lower bounds for ηWY
d
Riem (Eqs. (45c)–(45e)) and conjecturing that equality holds [5, Conjecture 6.3,
ηxRiem
,
and
η
−1/2
BKM
p. 19].
This paper develops a systematic analysis of κ 7→ ηκRiem (Φ) on K, revealing a fundamental
contrast between CQ/QC channels (where ηκRiem is convex in κ, and harmonically convex for
QC) and non-unital channels such as qubit amplitude damping Aγ (where convexity and weak-∗
upper semicontinuity both fail). Our five main results are:

(1) Parallel-sum representation and pointwise strict concavity (Theorem 3.1). For
any faithful states σ0 , σ1 ∈ Dd+ (d ≥ 2), the binary CQ objective Fκ; σ0 ,σ1 (p) := p(1 −
p)⟨σ0 − σ1 , σ0 − σ1 ⟩pσ0 +(1−p)σ1 ,κ coincides with the binary χ2κ -information pχ2κ (σ0 ∥ρp ) +
(1 − p)χ2κ (σ1 ∥ρp ) of [11]. While classical harmonic-mean concavity is elementary and joint
convexity of (σ, ρ) 7→ χ2κ (σ∥ρ) is well known [11, 5], joint convexity does not directly imply
concavity of p 7→ Fκ (p). At each extreme kernel κs , we represent Fκs (p) as an Anderson–
Duffin–Kubo–Ando parallel sum [1, 7] of the positive superoperators As (σj ) = Lσj + sRσj ,
′′
and deduce pointwise strict concavity Fκ;
σ0 ,σ1 (p) < 0 at every p ∈ (0, 1) and every κ ∈ K
whenever σ0 ̸= σ1 .
(2) Convexity, harmonic convexity, all-d Z2 affineness, and boundary uniqueness
for Φα,τ (Theorem 4.1 and Corollary 4.2). Starting from the CQ and QC variational
pinching formulas of [5, Proof of Proposition 5.5], we show that κ 7→ ηκRiem (Φ) is convex on
K for all projective CQ channels and harmonically convex (κ 7→ ηκRiem (M)−1 concave) for
all non-constant QC channels. For any Z2 -symmetric binary CQ channel (U σ0 U ∗ = σ1 and
U σ1 U ∗ = σ0 , U unitary or antiunitary) in arbitrary dimension d ≥ 2, Theorem 3.1 forces
exact affineness on K with unique maximizer p∗ = 1/2 for faithful σ0 ̸= σ1 . Specializing to

α2
Φα,τ yields ηκRiem (Φα,τ ) = 1+τ
κ 1−τ
1+τ for all κ ∈ K (confirming Hiai–Ruskai Conjecture 6.3,
which as Remark 4.3 notes also follows in two lines from CQ convexity plus [5, Eq. (46)]),
together with a complete if-and-only-if uniqueness criterion across α2 + τ 2 ≤ 1.
2


(3) Qubit endpoint locking and strict convexity gaps in d = 2 and all d ≥ 3 (Theorem 5.1). In d = 2, p-invariance of (pa + (1 − p)b) × (a − b) = −(a × b) forces
Fκ1 (p) = (1−|a×b|2 /|a−b|2 )Fκ0 (p) on (0, 1), locking the endpoint maximizers p∗ (0) = p∗ (1)
and forcing affineness along conv{κ0 , κ1 }. By contrast, an exact closed formula for Fκ′ s (p∗ (0))
proves that p∗ (s) ̸= p∗ (0) for every s ∈ (0, 1) if and only if a × b ̸= 0 and |a| =
̸ |b|, producing
strict convexity gaps along every non-endpoint chord conv{κ0 , κs } (illustrated by an exact
rational witness at s = 1/5). Moreover, an explicit block-diagonal qutrit witness (extended
to every d ≥ 4 by direct-sum embedding) proves that d = 3 is the smallest dimension
in which endpoint locking fails (p∗ (1) < 8/15 < p∗ (0)), giving a strict convexity gap on
conv{κ0 , κ1 } in every d ≥ 3.
(4) Full-simplex spectrum, failure of convexity, and weak-∗ discontinuity for qubit
amplitude damping Aγ (Theorem 6.2). For qubit amplitude damping Aγ (γ ∈ (0, 1)),
a Chebyshev covariance lemma and a two-case Cauchy–Schwarz argument reduce ηκRiem (Aγ )
to the +z-axis simultaneously for every κ ∈ K. This gives the exact algebraic extreme-point
√
Riem (A
spectrum ηκRiem
(Aγ ) (s ∈ (0, 1]), exact evaluations ηxRiem
1 − γ and ηWY
1/2 ) =
−1/2 (Aγ ) =
s
1−β
∗
9/16 (uniquely at r = 3/5), a regular-variation lower bound (1 − γ)
, and the boundaryatom law µκ ({0}) > 0 =⇒ ηκRiem (Aγ ) = 1. The latter produces strict failure of convexity
Riem
ηθκ
(Aγ ) = 1 > θ + (1 − θ)(1 − γ) and failure of weak-∗ upper semicontinuity at
0 +(1−θ)κ1
every κ ∈ K with ηκRiem (Aγ ) < 1.
(5) Weak-∗ continuity and quantitative boundary asymptotics for uniformly faithful
channels (Theorem 7.1). In all dimensions n, d ≥ 2, uniform faithfulness of the range
Φ(Dn ) ⊂ Dd+ is sufficient for weak-∗ continuity of κ 7→ ηκRiem (Φ) on K (Aγ shows this
hypothesis cannot simply be dropped). Pairing this with a self-contained Petz-metric proof
of the quantum Doeblin minorization bound supκ∈K ηκRiem (Φ) ≤ 1 − d λmin (J(Φ)) < 1 for
full-rank Choi channels yields explicit quantitative degeneration bounds for generalized
amplitude damping Aγ,ν as δ := min{ν, 1 − ν} → 0+ :
s
δ
2γ 2
1 − 2γ
+ O(δ) ≤ ηκRiem
δ + O(δ 2 ).
(Aγ,ν ) ≤ sup ηκRiem (Aγ,ν ) ≤ 1 −
0
1−γ
2
−
γ
κ∈K
Attribution boundaries. To make all priority claims directly verifiable from the manuscript,
Appendix A reproduces verbatim the cited statements from [5, 2, 3]. Specifically: (i) the
CQ and QC variational formulas (15) and (19) were proved in [5, Proof of Proposition 5.5],
and [5, Theorem 6.2, Eq. (46), Remark 6.5] already established ηκRiem
(Φα,τ ) and pure-boundary
s
equality in (45d); (ii) Belzig, Gao, Smith, and Wu [2, Lemma 4.1] (cited as [3, Lemma 1])
Riem (Ψ) (via its two-channel form), and Han and Li [3, Theorem 2]
proved η RelEnt (Ψ) = ηBKM
Riem (A ) for the single BKM metric (while η Riem (A ) = 1 − γ
derived the 1D formula for ηBKM
γ
γ
min
Riem
and ηmax (Aγ ) = 1 follow from standard Bloch/RLD bounds [5, 6]); (iii) the replacer/Choi
minorization bound (42)–(43) in Theorem 7.1(b) is a Petz-metric instance of quantum Doeblin
minorization [6].
Companion repository. All Python scripts, 85-digit interval certificates, automated test
suites, and pure-Init Lean 4.36.0 finite algebraic proofs are archived under the MIT license at
https://github.com/lluiseriksson/petz-choquet-contraction-hiai-ruskai-lean4
(release v1.0.0).
Section 8 details the exact scope of each verification layer.

3


2

Preliminaries and the Petz Simplex K

Let Md (C) be the algebra of d × d complex matrices with Hilbert–Schmidt inner product
⟨A, B⟩HS := Tr(A∗ B), let Mdsa be its real subspace of Hermitian matrices, let Dd := {ρ ∈ Mdsa :
ρ ≥ 0, Tr(ρ) = 1}, and let Dd+ := {ρ ∈ Dd : ρ > 0}. For any strictly positive definite matrix
T ∈ Md (C) (T > 0), LT (X) := T X and RT (X) := XT are commuting strictly positive definite
superoperators on (Md (C), ⟨·, ·⟩HS ). We write σx , σy , σz for the Pauli matrices, reserving σ0 , σ1
exclusively for quantum states.
Definition 2.1 (Petz monotone metrics and the simplex K). Following [10, 8, 4, 5], let K be
the set of continuous functions κ : (0, ∞) → (0, ∞) such that f := 1/κ is operator monotone on
(0, ∞), f (1) = 1, and f (x) = xf (x−1 ) (equivalently κ(1) = 1 and κ(x) = x−1 κ(x−1 )). Since f is
positive andP
non-decreasing, every κ ∈ K is non-increasing on (0, ∞). For any positive definite
matrix T = di=1 λi |i⟩⟨i| > 0 (not necessarily of unit trace) and X, Y ∈ Md (C), the Petz metric
gT,κ is defined by (−1)-homogeneity:
−1
⟨X, Y ⟩T,κ := Tr X ∗ JT,κ
(Y )


=

d
X

cκ (λi , λj ) Xij Yij ,

i,j=1
1/2

 
1
x
cκ (x, y) := κ
,
y
y

(4)

1/2

−1
where JT,κ := RT f (LT RT−1 )RT satisfies JT,κ (1) = T and JT,κ
(T ) = 1. By the Petz–Löwner
integral representation [8, Theorem 2.1] (see also [5, Section II.A, Eq. (10)]), every κ ∈ K admits
a unique Borel probability measure µκ ∈ P([0, 1]) such that


Z 1
1+s
1
1
κ(x) =
κs (x) dµκ (s),
κs (x) =
+
,
(5)
2
x + s 1 + sx
0

and µ 7→ κµ is an affine homeomorphism from the weak-∗ compact metrizable space P([0, 1])
onto K (with uniform convergence on compact subsets of (0, ∞)).
The six standard Petz kernels in [5] satisfy κmin ≤ κWY ≤ κBKM ≤ κx−1/2 ≤ κWYd ≤ κmax
pointwise on (0, ∞) and have explicit representing measures on [0, 1]:
2
= κ1 (x),
1+x
4
√
κWY (x) =
,
(1 + x)2
ln x
κBKM (x) =
,
x−1
1
κx−1/2 (x) = √ ,
x
√
(1 + x)2
κWYd (x) =
= 12 κ0 (x) + 12 κx−1/2 (x),
4x


1
1
κmax (x) =
1+
= κ0 (x),
2
x
κmin (x) =

dµmin (s) = δ1 (ds),
√
16 s
dµWY (s) =
ds,
π(1 + s)3
2
dµBKM (s) =
ds,
(1 + s)2
2
dµx−1/2 (s) = √
ds,
π s(1 + s)

(6)

dµWYd (s) = 21 δ0 (ds) + 12 dµx−1/2 (s),
dµmax (s) = δ0 (ds).

In particular, κWYd = 21 κ0 + 12 κx−1/2 carries a Dirac atom µWYd ({0}) = 1/2 at s = 0.
Lemma 2.2 (Bloch-ball representation of gρ,κ in d = 2). Let ρ = 12 (I + w · ⃗σ ) ∈ D2+ with w ∈ R3 ,
r := |w| ∈ [0, 1), and let X = 12 (y · ⃗σ ) ∈ M2sa be traceless (y ∈ R3 ), where ⃗σ = (σx , σy , σz ). Define


1
1−r
hκ (r) :=
κ
,
r ∈ [0, 1).
(7)
1+r
1+r

4


R1
Then hκ is linear in κ (so hκ (r) = 0 hκs (r) dµκ (s)), hκs (r) = (1 − u2 r2 )−1 where u :=
(1 − s)/(1 + s) ∈ [0, 1], and


Z 1
1 − u2
ϕκ (r)
1
2
2
2
2
|y| +
(w · y) dµκ (s) = hκ (r) |y| +
(w · y) , (8)
⟨X, X⟩ρ,κ =
2 2
1 − r2
1 − r2
0 1−u r
R 1 1−u2
where ϕκ (r) := hκ (r)−1 0 1−u
2 r 2 dµκ (s) ∈ [0, 1] is real-analytic on [0, 1) with no singularity at
r = 0 (including κ = κ0 , where u = 1 gives ϕκ0 (r) ≡ 0).
Proof. Linearity of hκ in κ is immediate from (7). By unitary
ρ,κ , rotate axes
 invariance of g

y3
y1 − iy2
1−r
so that w = (0, 0, r)T . Then ρ = diag 1+r
and X = 12
. Substituting
2 , 2
y1 + iy2
−y3
−1
1−r
λ1 = 1+r
2 , λ2 = 2 , cκ (λi , λi ) = λi , and cκ (λ1 , λ2 ) = cκ (λ2 , λ1 ) = 2hκ (r) into (4) yields
⟨X, X⟩ρ,κ =

y32
+ hκ (r)(y12 + y22 ).
1 − r2

(1+s)(1−ur)
1−s
For x = 1−r
and 1 + sx = (1+s)(1+ur)
give hκs (r) = (1 − u2 r2 )−1 .
1+r and u = 1+s , x + s =
1+r
1+r
2

2

(1−u )r
1
1
2
2 2
2
2
2
2
Since 1−r
2 − 1−u2 r 2 = (1−r 2 )(1−u2 r 2 ) and r y3 = (w · y) , rewriting y1 + y2 = |y| − y3 and
integrating against dµκ (s) gives (8). Power-series expansion in r2 on (−1, 1) shows that hκ (r)
and hκ (r)ϕκ (r) are real-analytic with hκ (r) ≥ 1, so ϕκ is real-analytic on [0, 1).

3

Parallel-Sum Representation and Strict Concavity

For any pair σ0 , σ1 ∈ Dd such that ρp := pσ0 + (1 − p)σ1 ∈ Dd+ for all p ∈ (0, 1), define the binary
CQ variational function on (0, 1) by
Fκ; σ0 ,σ1 (p) := p(1 − p) ⟨σ0 − σ1 , σ0 − σ1 ⟩ρp , κ .

(9)

Using σ0 − ρp = (1 − p)(σ0 − σ1 ) and σ1 − ρp = −p(σ0 − σ1 ), this equals the binary quantum
χ2κ -information of [11]:
Fκ; σ0 ,σ1 (p) = p χ2κ (σ0 ∥ρp ) + (1 − p) χ2κ (σ1 ∥ρp ),

χ2κ (σ∥ρ) := ⟨σ − ρ, σ − ρ⟩ρ,κ .
(10)
P
q0 (x)q1 (x)
In the classical case (commuting σ0 , σ1 ), (10) reduces to 1 − x (1−p)q
, whose concavity
1 (x)+pq0 (x)
is elementary. In the noncommutative setting, while joint convexity of (σ, ρ) 7→ χ2κ (σ∥ρ) is
standard [11, 5], writing χ2κ (σ∥ρ) = ⟨σ, σ⟩ρ,κ − 1 shows that Fκ (p) = p⟨σ0 , σ0 ⟩ρp ,κ + (1 −
p)⟨σ1 , σ1 ⟩ρp ,κ − 1 is a weighted sum of convex functions multiplied by p and 1 − p, so joint
convexity alone does not directly imply concavity in p. Our first theorem resolves this in
every dimension d ≥ 2 via the Anderson–Duffin–Kubo–Ando parallel sum [1, 7] of the positive
superoperators As (σj ) := Lσj + sRσj (which need not commute for distinct σ0 , σ1 ).
Theorem 3.1 (Parallel-Sum Identity and Pointwise Strict Concavity). Let d ≥ 2 and let σ0 , σ1 ∈
Dd+ be faithful states. For each s ∈ [0, 1], define the strictly positive definite superoperators
As (σ) := Lσ + sRσ on (Md (C), ⟨·, ·⟩HS ). Then:
(a) Parallel-sum identity. For every p ∈ (0, 1) and every s ∈ [0, 1],
−1 E
1 D 
Fκs ; σ0 ,σ1 (p) = 1 −
1, (1 − p)As (σ0 )−1 + pAs (σ1 )−1
(1)
.
1+s
HS

(11)

(b) Exact second derivative and pointwise strict concavity. Setting Hs (p) := (1 −
p)As (σ0 )−1 + pAs (σ1 )−1 > 0 and ∆s := As (σ1 )−1 − As (σ0 )−1 , we have for every p ∈ (0, 1)
and every κ ∈ K:
Z 1
E
2 D
′′
Fκ; σ0 ,σ1 (p) = −
∆s Hs (p)−1 (1), Hs (p)−1 ∆s Hs (p)−1 (1)
dµκ (s) ≤ 0. (12)
HS
0 1+s
5


′′
Moreover, if σ0 ̸= σ1 , then Fκ;
σ0 ,σ1 (p) < 0 pointwise at every p ∈ (0, 1) and for every κ ∈ K.
Extending continuously by Fκ; σ0 ,σ1 (0) = Fκ; σ0 ,σ1 (1) = 0, the function p 7→ Fκ; σ0 ,σ1 (p) is
strictly concave on [0, 1] and admits a unique global maximizer p∗ (κ) ∈ (0, 1).

(c) Boundary-state extension. If σ0 , σ1 ∈ Dd are arbitrary (possibly rank-deficient) states
satisfying ρp = pσ0 + (1 − p)σ1 ∈ Dd+ for all p ∈ (0, 1), then p 7→ Fκ; σ0 ,σ1 (p) remains concave
on (0, 1) for every κ ∈ K.
Proof. (a) Let T > 0 in Md (C) have eigenbasis {|i⟩}di=1 with eigenvalues λi > 0. For any
Hermitian X ∈ Mdsa , |Xij |2 = |Xji |2 , so (1) and (4) give
⟨X, X⟩T,κs =


d
X
1+s
i,j=1

2

= (1 + s)

d
X
i,j=1

1
1
+
λi + sλj
sλi + λj


|Xij |2

|Xij |2
= (1 + s) ⟨X, As (T )−1 (X)⟩HS .
λi + sλj

(13)

For any two strictly positive definite operators P, Q > 0 on a finite-dimensional Hilbert space
and any scalar p ∈ (0, 1), let P : Q := (P −1 + Q−1 )−1 = P (P + Q)−1 Q = Q(P + Q)−1 P denote
their parallel sum [1, 7]. Since P (P + Q)−1 P = P − (P : Q) and Q(P + Q)−1 Q = Q − (P : Q),
expanding gives the operator identity


(1 − p)P − pQ (P + Q)−1 (1 − p)P − pQ
= (1 − p)2 (P − P : Q) − 2p(1 − p)(P : Q) + p2 (Q − P : Q)
= (1 − p)2 P + p2 Q − (P −1 + Q−1 )−1 .

(14)

Apply (14) on (Md (C), ⟨·, ·⟩HS ) with P := pAs (σ0 ) > 0 and Q := (1 − p)As (σ1 ) > 0. Then
P + Q = As (ρp ), and As (σ)(1) = (Lσ + sRσ )(1) = (1 + s)σ gives

(1 − p)P − pQ (1) = p(1 − p)(1 + s)(σ0 − σ1 ).
Taking the inner product of (14) against 1 on both sides, the left-hand side equals p(1 − p)(1 +
s)Fκs ; σ0 ,σ1 (p) by (13). On the right-hand side, ⟨1, As (σj )(1)⟩HS = (1 + s) Tr(σj ) = 1 + s yields
⟨1, ((1 − p)2 P + p2 Q)(1)⟩HS = (1 − p)2 p(1 + s) + p2 (1 − p)(1 + s) = p(1 − p)(1 + s),
while (P −1 + Q−1 )−1 = p(1 − p)Hs (p)−1 . Dividing by p(1 − p)(1 + s) > 0 proves (11).
(b) Concavity of p 7→ Fκs (p) reflects classical operator convexity of matrix inversion T 7→
T −1 [4] composed with the affine path p 7→ Hs (p). Explicitly, differentiating Hs (p)−1 twice gives
d
Hs (p)−1 = −Hs (p)−1 ∆s Hs (p)−1 ,
dp

d2
Hs (p)−1 = 2Hs (p)−1 ∆s Hs (p)−1 ∆s Hs (p)−1 .
dp2

Because ∆s and Hs (p)−1 are self-adjoint on (Md (C), ⟨·, ·⟩HS ), differentiating (11) yields the
integrand of (12). Let λ∗ := min{λmin (σ0 ), λmin (σ1 )} > 0. Since every eigenvalue λi (σj )+sλk (σj )
of As (σj ) satisfies λ∗ ≤ λi (σj ) + sλk (σj ) ≤ 2 uniformly in s ∈ [0, 1], we have 12 I ≤ Hs (p) ≤ λ−1
∗ I
′ (p)|
and ∥∆s ∥op ≤ λ−1
uniformly
over
(s,
p)
∈
[0,
1]
×
(0,
1),
giving
uniform
bounds
on
both
|F
∗
κs
and |Fκ′′s (p)|. Dominated convergence therefore justifies differentiating twice under the integral
R1
sign in Fκ (p) = 0 Fκs (p) dµκ (s) and proves (12).
For strictness, suppose Fκ′′s ; σ0 ,σ1 (p) = 0 for some s ∈ [0, 1] and p ∈ (0, 1). Because Hs (p)−1 >
0, this forces ∆s Z = 0, where Z := Hs (p)−1 (1), i.e., As (σ0 )−1 (Z) = As (σ1 )−1 (Z). Substituting
into 1 = Hs (p)(Z) = (1 − p)As (σ0 )−1 (Z) + pAs (σ1 )−1 (Z) gives As (σ0 )−1 (Z) = As (σ1 )−1 (Z) = 1,
and applying As (σ0 ) and As (σ1 ) yields (1 + s)σ0 = Z = (1 + s)σ1 , hence σ0 = σ1 . Therefore,
6


′′
whenever σ0 ̸= σ1 , the integrand of (12) is strictly negative for every s ∈ [0, 1], so Fκ;
σ0 ,σ1 (p) < 0
+
−
at every p ∈ (0, 1) and for every κ ∈ K. As p → 0 or p → 1 , ρp stays inside Dd+ , so
Fκ; σ0 ,σ1 (p) → 0; strict positivity on (0, 1) and strict concavity ensure a unique global maximizer
p∗ (κ) ∈ (0, 1).
(ζ)
(ζ)
(c) For ζ ∈ (0, 1), set σj := (1 − ζ)σj + ζ 1d ∈ Dd+ . At every fixed p ∈ (0, 1), ρp → ρp ∈ Dd+
as ζ → 0+ , so Fκ; σ(ζ) ,σ(ζ) (p) → Fκ; σ0 ,σ1 (p) pointwise on (0, 1), preserving concavity.
0

1

Remark 3.2. In d = 2 at s = 0, the cleared-denominator form of (14) and the harmonic-mean
inverse identity


(det Y ) adj(X) + (det X) adj(Y ) X adj(X + Y )Y = det(X) det(Y ) det(X + Y ) I2
are proved over Z in Lean 4.36.0 (mat2 parallel sum trace identity and mat2 parallel
sum harmonic inv).

4

Convexity on K, All-Dimension Z2 Affineness, and Boundary
Uniqueness

Theorem 4.1 (CQ Convexity, QC Harmonic Convexity, and All-d Z2 Affineness). Let K be the
Petz simplex with representing measures µκ ∈ P([0, 1]).
(a) Convexity for projective CQ
let Φ : Mn (C) → Md (C) be a
Pmchannels. Let m ≥ 2 and
m is a projective measurement
projective
CQ
channel
Φ(ρ)
=
ρ)
ω
,
where
{P
}
Tr(P
i
i
i i=1
i=1
P
P
( i Pi = 1n , Pi Pj = δijP
Pi , Pi ̸= 0) and ω1 , . . . , ωm ∈ Dd satisfy i pi ωi ∈ Dd+ for all
m
p ∈ ∆+
m := {p ∈ (0, 1) :
i pi = 1}. Then for every κ ∈ K,
Pm
Pm
Pm
i=1 xi ωi ,
i=1 xi ωi
Riem
i=1 pi ωi , κ
P
ηκ (Φ) =
sup
(15)
m
2 /p
x
+
i
i=1 i
p∈∆m , x∈Rm \{0}
Pm

i=1 xi =0

(see [5, Proof of Proposition 5.5]). Consequently, κ 7→ ηκRiem (Φ) is convex on K and satisfies
the barycentric inequality
Z 1
Riem
ηκ (Φ) ≤
ηκRiem
(Φ) dµκ (s)
∀κ ∈ K.
(16)
s
0

In particular, for a binary projective CQ channel Φσ0 ,σ1 (m = 2, indexing outputs as σ0 , σ1 ),
ηκRiem (Φσ0 ,σ1 ) = supp∈(0,1) Fκ; σ0 ,σ1 (p).
(b) Harmonic convexity for non-constant QC channels.
PmLet M : Md (C) → Mm (C)
(m
≥
2)
be
any
non-constant
QC
channel
(POVM)
M(ρ)
=
i=1 Tr(Ei ρ) |i⟩⟨i| with Ei ≥ 0,
P
Riem (M) > 0 for every κ ∈ K, the map κ 7→ η Riem (M)−1 is concave
E
=
1
.
Then
η
d
κ
κ
i i
on K, and
Z 1
1
1
≥
dµκ (s)
∀κ ∈ K.
(17)
Riem
Riem
ηκ (M)
0 ηκs (M)
R1
In particular, κ 7→ ηκRiem (M) is convex on K and obeys ηκRiem (M) ≤ 0 ηκRiem
(M) dµκ (s).
s
(c) All-dimension Z2 -symmetric rigidity and affineness. Let d ≥ 2 and let Φσ0 ,σ1 be a
binary projective CQ channel with outputs σ0 , σ1 ∈ Dd satisfying ρp = pσ0 + (1 − p)σ1 ∈ Dd+
for all p ∈ (0, 1). Suppose there exists a unitary or antiunitary operator U on Cd such that
U σ0 U ∗ = σ1 and U σ1 U ∗ = σ0 . Then κ 7→ ηκRiem (Φσ0 ,σ1 ) is affine on K:
Z 1
 1
Riem
1
ηκ (Φσ0 ,σ1 ) = Fκ; σ0 ,σ1 2 = σ0 −σ1 , σ0 −σ1 σ0 +σ1 , κ =
ηκRiem
(Φσ0 ,σ1 ) dµκ (s). (18)
s
4
2
0
7


If moreover σ0 , σ1 ∈ Dd+ are faithful and distinct, then p∗ = 1/2 is the unique global
maximizer of Fκ; σ0 ,σ1 on (0, 1) for every κ ∈ K.
Pm Tr(Pi ρ)
Proof. (a) Following [5, Proof of Proposition 5.5], let P̃(ρ) :=
i=1 Tr(Pi ) Pi be the tracepreserving conditional expectation onto span{Pi }. Then Φ = Φ ◦ P̃. For ρ ∈ Dn+ and
traceless X ∈ Mnsa , if P̃(X) = 0 then Φ(X) = 0; otherwise, monotonicity of gκ under
P̃ gives ⟨P̃(X), P̃(X)⟩P̃(ρ),κ ≤ ⟨X, X⟩ρ,κ , while on span{Pi } we have ⟨P̃(X), P̃(X)⟩P̃(ρ),κ =
Pm 2
i=1 xi /pi > 0 where pi := Tr(Pi ρ) > 0 and xi := Tr(Pi X), independently of κ. Equality holds
on span{Pi }, proving (15). Because each ratio inside (15) is affine and weak-∗ continuous in
κ ∈ K, their pointwise supremum κ 7→ ηκRiem (Φ) is convex and weak-∗ lower semicontinuous
on K. Hence s 7→ ηκRiem
(Φ) is Borel measurable on [0, 1], and passing the supremum inside
s
R1
P
̸ 0 yields i x2i /pi = x21 /(p(1 − p)) and
0 (· · · ) dµκ (s) gives (16). For m = 2, x2 = −x1 =
ηκRiem (Φσ0 ,σ1 ) = supp∈(0,1) Fκ; σ0 ,σ1 (p).
(b) For a non-constant QC channel M, there exist ρ ∈ Dd+ and traceless X ∈ Mdsa with
M(X) ̸= 0. Because ρ > 0 and
PEi ≥ 0, Tr(Ei ρ) = 02 ⇐⇒ Ei = 0 =⇒ Tr(Ei X) = 0, so
the Fisher–Rao output metric i:Tr(Ei ρ)>0 (Tr(Ei X)) / Tr(Ei ρ) is strictly positive whenever
M(X) ̸= 0, whence ηκRiem (M) > 0. By [5, Proof of Proposition 5.5],
1
ηκRiem (M)

=

inf

ρ∈Dd+ , X∈Mdsa
Tr(X)=0, M(X)̸=0

⟨X, X⟩ρ,κ
.
2
i:Tr(Ei ρ)>0 (Tr(Ei X)) / Tr(Ei ρ)

P

(19)

Each quotient inside (19) is affine and weak-∗ continuous in κ, so the infimum κ 7→ ηκRiem (M)−1 is
concave and weak-∗ upper semicontinuous (hence Borel measurable on extreme points s ∈ [0, 1]),
yielding (17). Applying Jensen’s inequality to the convex map t 7→ t−1 on (0, ∞) gives arithmetic
convexity.
(c) Unitary conjugation preserves every Petz metric. If U is antiunitary, write U = V K
where V is unitary and K is entrywise complex conjugation in a fixed orthonormal basis. For
Hermitian X ∈ Mdsa , KXK = X = X T . Diagonalizing ρ = W ΛW ∗ gives ρT = W ΛW T and
(W T X T W )ij = (W ∗ XW )ji . Since cκ (λj , λi ) = cκ (λi , λj ) by κ(x) = x−1 κ(x−1 ), we obtain
⟨X T , X T ⟩ρT ,κ = ⟨X, X⟩ρ,κ and hence ⟨U XU ∗ , U XU ∗ ⟩U ρU ∗ ,κ = ⟨X, X⟩ρ,κ . Because U ρp U ∗ =
ρ1−p and U (σ0 − σ1 )U ∗ = −(σ0 − σ1 ), we get Fκ; σ0 ,σ1 (1 − p) = Fκ; σ0 ,σ1 (p) on (0, 1). By
Theorem 3.1(c), Fκ; σ0 ,σ1 is concave on (0, 1), so
Fκ; σ0 ,σ1 (p) =


1
Fκ; σ0 ,σ1 (p) + Fκ; σ0 ,σ1 (1 − p) ≤ Fκ; σ0 ,σ1 12
2

∀p ∈ (0, 1).

Combined with part (a), this proves (18). If σ0 , σ1 ∈ Dd+ are faithful and distinct, Theorem 3.1(b)
ensures strict concavity and uniqueness of p∗ = 1/2.
Corollary 4.2 (Qubit Φα,τ : Hiai–Ruskai Conjecture 6.3 and Boundary Uniqueness). Let Φα,τ
be the qubit CQ channel (3) with α ≥ 0, τ ∈ [−1, 1], and α2 + τ 2 ≤ 1. If τ = ±1 (so α = 0),
Φ0,±1 is constant and ηκRiem (Φ0,±1 ) = 0. For all τ ∈ (−1, 1) and every κ ∈ K,


α2
1−τ
Riem
ηκ (Φα,τ ) =
κ
= α2 hκ (|τ |).
(20)
1+τ
1+τ
In particular, equality holds in Eqs. (45c)–(45e) of [5, Theorem 6.2]:
√

α2 1 + 1 − τ 2
α2
Riem
Riem
√
ηWYd (Φα,τ ) =
,
η
(Φ
)
=
,
α,τ
−1/2
x
2(1 − τ 2 )
1 − τ2
α2 1 + τ
Riem
ηBKM
(Φα,τ ) =
ln
2τ
1−τ

(21)

1
(with 2τ
ln 1+τ
1−τ := 1 at τ = 0). Moreover, when α > 0, uniqueness of the midpoint maximizer
∗
p = 1/2 obeys the exact characterization:

8


Table 1: Exact values and 85-digit certified BKM enclosures for ηκRiem (Φα,τ ) from Corollary 4.2.
Rational entries are checked in Layer 1 (Q/Z) and Lean 4.36.0; intervals are certified to width
≤ 2 × 10−81 in certificates/petz choquet certificates.json.
(α, τ )
(3/5, 4/5)
(1/2, 3/5)
(5/13, 12/13)

Riem
ηmin

Riem
ηWY

Riem
ηBKM
(12-digit certified)

ηxRiem
−1/2

Riem
ηWY
d

Riem
ηmax

9/25 = 0.36
1/4 = 0.25
25/169

9/20 = 0.45
5/18 ≈ 0.277778
25/117

0.494375529901
0.288811325233
0.257922742377

3/5 = 0.60
5/16 = 0.3125
5/13

4/5 = 0.80
45/128 = 0.3515625
9/13

1
25/64 = 0.390625
1

 if α2 + τ 2 < 1, then p∗ = 1/2 is unique for every κ ∈ K;
 if α2 + τ 2 = 1 and τ ̸= 0, then p∗ = 1/2 is unique if and only if µκ ((0, 1)) > 0; otherwise
κ = θκ0 + (1 − θ)κ1 for some θ ∈ [0, 1] and Fκ (p) ≡ θ + (1 − θ)α2 is constant on (0, 1);
 if α = 1 and τ = 0, then Fκ (p) ≡ 1 on (0, 1) for every κ ∈ K.

Proof. If α = 0, Φ0,τ (ρ) = 12 (I + τ σz ) is constant and ηκRiem (Φ0,τ ) = 0. Assume α > 0 (hence
τ ∈ (−1, 1)). Writing |±⟩ for the eigenbasis of σx , (3) acts as the projective CQ channel
Φα,τ (ρ) = Tr(|+⟩⟨+|ρ) σ0 + Tr(|−⟩⟨−|ρ) σ1 ,

σ0 = 12 (I + ασx + τ σz ), σ1 = 21 (I − ασx + τ σz ),

so Φα,τ = Φα,τ ◦ P̃ for the σx -pinching P̃. The unitary involution U = σz swaps σ0 and σ1 , and
for every p ∈ (0, 1), ρp = 12 (I + (2p − 1)ασx + τ σz ) has Bloch radius squared (2p − 1)2 α2 + τ 2 <
α2 + τ 2 ≤ 1, hence ρp ∈ D2+ . Applying Theorem 4.1(c) and Lemma 2.2 at ρ1/2 = 12 (I + τ σz )
and σ0 − σ1 = 12 ((2α, 0, 0) · ⃗σ ) yields (20) and (21).
For uniqueness: if α2 + τ 2 < 1, both σ0 , σ1 ∈ D2+ are faithful and distinct, so p∗ = 1/2
is unique for every κ ∈ K by Theorem 4.1(c). If α2 + τ 2 = 1, set t := (2p − 1)2 ∈ [0, 1), so
4p(1 − p) = 1 − t, α2 = 1 − τ 2 , and 1 − |wp |2 = (1 − t)α2 . Lemma 2.2 gives, for each extreme
1−s
kernel κs (u = 1+s
∈ [0, 1]),


p(1 − p) · 4α2
(1 − u2 )(2p − 1)2 α2
α2 (1 − tu2 )
Fκs (p) =
1
+
=
,
1 − u2 |wp |2
(1 − t)α2
(1 − u2 τ 2 ) − tu2 α2
d
α2 u2 (1 − u2 )τ 2
Fκs (p) = −
2 ≤ 0.
dt
(1 − u2 τ 2 ) − tu2 α2
If τ = 0, Fκs (p) ≡ 1 for all s ∈ [0, 1]. If τ ̸= 0, Fκ0 (p) ≡ 1 and Fκ1 (p) ≡ α2 are constant on
d
(0, 1), whereas dt
Fκs (p) < 0 strictly for every s ∈ (0, 1). Integrating against dµκ (s) completes
the uniqueness classification.
Remark 4.3 (Two-line derivation of (20)). The scalar identity (20) itself follows in two lines
from (16) and Hiai and Ruskai’s existing extreme-point formula [5, Eq. (46)] ηκRiem
(Φα,τ ) =
s
2
2
2
α /(1 − u τ ) = Fκs (1/2):
Fκ (1/2) ≤ ηκRiem (Φα,τ ) ≤

Z 1
0

ηκRiem
(Φα,τ ) dµκ (s) =
s

Z 1
Fκs (1/2) dµκ (s) = Fκ (1/2).
0

Hiai and Ruskai deduced only monotonicity in κ from (15) [5, Proposition 5.5] and did not note
convexity in κ. The substantive content of Sections 3–4 beyond this two-line observation is the
all-dimension (d ≥ 2) strict concavity and Z2 affineness (Theorems 3.1 and 4.1(c)) together with
the boundary uniqueness classification of Corollary 4.2.
Table 1 records exact rational evaluations and 85-digit certified BKM enclosures for (20) at
three Pythagorean parameter pairs (α, τ ).

9


5

Qubit Endpoint Locking and Strict Convexity Gaps in d = 2
and d ≥ 3

We now show that Z2 symmetry is essential for affineness in Theorem 4.1(c), and uncover a
geometric obstruction specific to d = 2.
Theorem 5.1 (Qubit Max–Min Proportionality and Strict Convexity Gaps). Let Φσ0 ,σ1 be a
binary projective CQ channel with faithful outputs σ0 , σ1 ∈ Dd+ (σ0 ̸= σ1 ), and let p∗ (s) ∈ (0, 1)
denote the unique maximizer of Fκs ; σ0 ,σ1 from Theorem 3.1(b).
(a) Exact d = 2 max–min proportionality and endpoint locking. Let
p d = 2 and write
σ0 = 12 (I + a · ⃗σ ), σ1 = 12 (I + b · ⃗σ ) with |a|, |b| < 1, a ̸= b. Set ca := 1 − |a|2 > 0 and
p
cb := 1 − |b|2 > 0. Then for every p ∈ (0, 1),


|a × b|2
(22)
Fκ1 ; σ0 ,σ1 (p) = 1 −
Fκ0 ; σ0 ,σ1 (p).
|a − b|2
Consequently, the endpoint maximizers are always locked identically in d = 2:
p∗ (0) = p∗ (1) =

cb
,
ca + cb

(23)

with exact closed-form contraction coefficients
Riem
ηmax
(Φσ0 ,σ1 ) =

|a − b|2
,
|a − b|2 + (ca + cb )2

Riem
ηmin
(Φσ0 ,σ1 ) =

|a − b|2 − |a × b|2
.
|a − b|2 + (ca + cb )2

(24)

In particular, κ 7→ ηκRiem (Φσ0 ,σ1 ) is always affine along the endpoint chord conv{κ0 , κ1 } in
d = 2.
(b) Complete characterization of non-endpoint convexity gaps in d = 2 and rational
1−s
witness. For any faithful qubit pair as in part (a) and any s ∈ (0, 1) (u = 1+s
∈ (0, 1)),

Fκs ; σ0 ,σ1 (p) = Fκ0 ; σ0 ,σ1 (p) 1 −

(1 − u2 )|a × b|2
|a − b|2 (1 − u2 |wp |2 )


,

(25)

and hence p∗ (s) ̸= p∗ (0) if and only if a × b ̸= 0 and |a| ̸= |b|, in which case every nonendpoint chord conv{κ0 , κs } exhibits a strict convexity gap. Concretely, for a = (0, 0, 4/5)
Riem = 25/74, and
and b = (3/5, 0, 0), we have ca = 3/5, cb = 4/5, p∗ (0) = p∗ (1) = 4/7, ηmax
Riem
ηmin = 13/50, while at s = 1/5 (u = 2/3),
 
987840
4
′
Fκ1/5 ; σ0 ,σ1
=−
< 0,
(26)
7
93644329
forcing p∗ (1/5) < 4/7 = p∗ (0) and giving the strict convexity gap along the non-endpoint
chord κ̄d=2 := 12 κ0 + 21 κ1/5 ∈ K:
1
1
∆d=2 := ηκRiem
(Φσ0 ,σ1 ) + ηκRiem
(Φσ0 ,σ1 ) − ηκ̄Riem
(Φσ0 ,σ1 ) > 0,
0
d=2
2
2 1/5

(27)

with 85-digit certified value ∆d=2 ∈ [9.1903818360 × 10−6 , 9.1903818361 × 10−6 ].
(c) Smallest dimension in which endpoint locking fails (d = 3) and extension to all
d ≥ 4. For the block-diagonal faithful qutrit states


  
1 1 2
1
9/20 7/20
σ0 = diag ,
,
,
σ1 =
⊕
,
(28)
7/20
9/20
2 10 5
10
10


evaluating the exact derivatives at pmid := 8/15 yields
 
 
8
4402425
8
4190012355
′
′
=+
=−
Fκ0 ; σ0 ,σ1
> 0,
Fκ1 ; σ0 ,σ1
< 0.
15
208975936
15
286088056384

(29)

By Theorem 3.1(b), this certifies p∗ (1) < 8/15 < p∗ (0) and a strict convexity gap on the
endpoint chord κ̄d=3 := 21 κ0 + 21 κ1 :
1
1
(Φσ0 ,σ1 ) > 0,
(Φσ0 ,σ1 ) + ηκRiem
(Φσ0 ,σ1 ) − ηκ̄Riem
∆d=3 := ηκRiem
0
d=3
2
2 1

(30)

with 85-digit certified value ∆d=3 ∈ [9.0898091663 × 10−5 , 9.0898091664 × 10−5 ]. Moreover,
q
for any d ≥ 4 and q ∈ (0, 1), the direct-sum embedding σ̃j := (1 − q)σj ⊕ d−3
1d−3 ∈ Dd+
satisfies Fκ; σ̃0 ,σ̃1 (p) = (1 − q)Fκ; σ0 ,σ1 (p) identically for all κ ∈ K, preserving p∗ (1) < 8/15 <
p∗ (0) and yielding a strict endpoint convexity gap (1 − q)∆d=3 > 0 in every dimension
d ≥ 3.
Proof. (a) Put wp := pa + (1 − p)b and y := a − b, so ρp = 12 (I + wp · ⃗σ ) and σ0 − σ1 = 12 (y · ⃗σ ).
By Lemma 2.2, Fκ0 (p) = p(1 − p)|a − b|2 /(1 − |wp |2 ) and, for every s ∈ [0, 1] (u = 1−s
1+s ),
p(1 − p)
Fκs (p) =
1 − u2 |wp |2


1 − u2
2
2
|a − b| +
(wp · (a − b)) .
1 − |wp |2

By the 3D Lagrange identity |wp × (a − b)|2 + (wp · (a − b))2 = |wp |2 |a − b|2 (vec3 lagrange
identity) and the p-invariance identity wp × (a − b) = −(a × b) (cross p invariance), we
obtain
|a − b|2 (1 − |wp |2 ) + (1 − u2 )(wp · (a − b))2 = |a − b|2 (1 − u2 |wp |2 ) − (1 − u2 )|a × b|2 ,
which simultaneously yields (25) for all s ∈ [0, 1] and (22) at s = 1 (u = 0).
Using 1 − |wp |2 = pc2a + (1 − p)c2b + p(1 − p)|a − b|2 (bloch norm convex decomp), we obtain
Fκ0 (p) =

|a − b|2
c2

2

ca
|a − b|2 + 1−p
+ pb
2

.

c2

ca
By Cauchy–Schwarz (cauchy schwarz endpoint opt), 1−p
+ pb ≥ (ca +cb )2 with unique equality
at p∗ (0) = cb /(ca +cb ). By (22), p∗ (1) = p∗ (0), proving (23) and (24) (with |a×b| = |a×(a−b)| ≤
|a| |a − b| < |a − b| since |a| < 1).
(b) Differentiating (25) at p = p∗ (0), where Fκ′ 0 (p∗ (0)) = 0, gives


Fκ′ s p∗ (0) = −Fκ0 p∗ (0)

u2 (1 − u2 )|a × b|2
2
|a − b|2 1 − u2 |wp∗ (0) |2


d
|wp |2
.
dp
p=p∗ (0)

From 1 − |wp |2 = pc2a + (1 − p)c2b + p(1 − p)|a − b|2 and 1 − 2p∗ (0) = (ca − cb )/(ca + cb ), we have

d
cb − ca 
|wp |2
=
(ca + cb )2 + |a − b|2 .
dp
ca + cb
p=p∗ (0)
Thus for s ∈ (0, 1), Fκ′ s (p∗ (0)) = 0 ⇐⇒ a × b = 0 or ca = cb (i.e., |a| = |b|). By strict concavity
(Theorem 3.1(b)), p∗ (s) ̸= p∗ (0) whenever a × b ̸= 0 and |a| ̸= |b|, forcing a strict convexity gap
along conv{κ0 , κs } (as evaluating at the maximizer of any convex combination gives at least
one strict inequality). For a = (0, 0, 4/5) and b = (3/5, 0, 0), |a − b|2 = 1, |a × b|2 = 144/625,
Riem = 25/74, η Riem = 13/50, and (26) at
ca = 3/5, and cb = 4/5, giving p∗ (0) = p∗ (1) = 4/7, ηmax
min
s = 1/5 (d2 pythagorean witness exact).
11


Table 2: Certified 85-digit enclosures (12 significant figures; full 85-digit endpoints in
certificates/petz choquet certificates.json, all widths ≤ 2 × 10−81 ) for Theorem 5.1(b)–
(c).
Witness
d = 2 (s1 = 0, s2 = 1/5)
d = 3 (s1 = 0, s2 = 1)

p∗ (s1 )

p∗ (s2 )

p∗ (κ̄)

Strict convexity gap ∆

4/7 ≈ 0.571428571429
0.544575214443

0.564862198215
0.523876875114

0.568355768557
0.535211217001

9.19038183601 × 10−6
9.08980916634 × 10−5

(2)

(c) Write (28) as σj = σj ⊕ (bj ), ρ(p) = ρ(2) (p) ⊕ (b(p)), and D = D(2) ⊕ (3/10), where
b0 = 2/5, b1 = 1/10, and b(p) = (1 + 3p)/10. The scalar block contributes p(1 − p)(3/10)2 /b(p)
(2)
identically to both Fκ0 and Fκ1 . On the 2 × 2 block, Fκ0 (p) = p(1 − p) Tr(D(2) ρ(2) (p)−1 D(2) )
(2)
and Fκ1 (p) = p(1 − p) Tr(D(2) X(p)), where X(p) solves the Lyapunov equation ρ(2) (p)X(p) +
d
X(p)ρ(2) (p) = 2D(2) . Differentiating via dp
(ρ(2) )−1 = −(ρ(2) )−1 D(2) (ρ(2) )−1 and ρ(2) X ′ +
X ′ ρ(2) = −(D(2) X + XD(2) ) (giving Tr(D(2)X ′ ) = −Tr(XD(2) X)) produces exact rational
143 49
derivatives. At pmid = 8/15, 300ρ(2) (8/15) =
has determinant 8896 and
49 79


15
4377 −9415
X(8/15) =
164576 −9415 −8743
(verified in Lean 4; see Table 4), yielding (29). Strict concavity (Theorem 3.1(b)) gives p∗ (1) <
q
8/15 < p∗ (0), hence ∆d=3 > 0. Finally, for the d ≥ 4 direct sum σ̃j = (1 − q)σj ⊕ d−3
1d−3 ,
q
we have σ̃0 − σ̃1 = (1 − q)(σ0 − σ1 ) ⊕ 0 and ρ̃p = (1 − q)ρp ⊕ d−3
1d−3 ; by block additivity and
(−1)-homogeneity of cκ (x, y) in (4),
Fκ; σ̃0 ,σ̃1 (p) = (1 − q)2 (1 − q)−1 Fκ; σ0 ,σ1 (p) = (1 − q)Fκ; σ0 ,σ1 (p).
Table 2 lists the 85-digit certified maximizers and strict convexity gaps for the d = 2 and
d = 3 witnesses.

6

Full-Simplex Spectrum and Failure of Convexity for Qubit
Amplitude Damping

Consider the qubit
channel

γ : M2 (C) → M2 (C) (γ ∈ (0, 1)) with Kraus
 amplitude-damping
 √ A
1
0
0
γ
√
operators K0 =
and K1 =
. In Bloch coordinates ρ = 12 (I + w · ⃗σ ) and
0
1−γ
0 0
X = 12 (y · ⃗σ ),
p
p

w′ = M w + t,
y ′ = M y,
M := diag 1 − γ, 1 − γ, 1 − γ ,
t := (0, 0, γ)T . (31)
Note that Aγ (D2+ ) ⊂ D2+ , while the pure ground state |0⟩⟨0| (w = (0, 0, 1)T ) is a fixed point on
∂D2 .
Lemma 6.1 (Monotonicity of hκ , hκ ϕκ , and ϕκ ). For every κ ∈ K, r 7→ hκ (r) and r 7→
hκ (r)ϕκ (r) are non-decreasing on [0, 1), whereas r 7→ ϕκ (r) is non-increasing on [0, 1).
2 2 −1 and r 7→ (1 − u2 )(1 − u2 r 2 )−1 are nonProof. Because u = 1−s
1+s ∈ [0, 1], both r 7→ (1 − u r )
decreasing on [0, 1) for every s ∈ [0, 1], yielding monotonicity of hκ and hκ ϕκ upon integrating
against dµκ (s). For ϕκ , define the probability measure dνκ,r (s) := hκ (r)−1 (1 − u2 r2 )−1 dµκ (s)
on [0, 1]. Differentiating under the integral sign on any compact [0, r0 ] ⊂ [0, 1) yields


u2
′
2
ϕκ (r) = 2r Covνκ,r 1 − u ,
≤0
1 − u2 r2

12


by Chebyshev’s association inequality, since u 7→ 1 − u2 is decreasing and u 7→ u2 /(1 − u2 r2 ) is
increasing on [0, 1].
Theorem 6.2 (Full-Simplex Reduction, Exact Spectrum, and Failure of Convexity for Aγ ). Let
γ ∈ (0, 1) and let Aγ be the qubit amplitude-damping channel (31).
(a) Simultaneous +z-axis reduction for all κ ∈ K. For every κ ∈ K,


hκ γ + (1 − γ)r
1
1−r
Riem
,
ηκ (Aγ ) = sup (1 − γ)
,
hκ (r) =
κ
hκ (r)
1+r
1+r
r∈[0,1)

(32)

approached along the +z-axis ρr = 12 (I + rσz ) with transverse tangent X = 21 σy .
(b) Exact algebraic extreme-point spectrum. For every s ∈ (0, 1],
ηκRiem
(Aγ ) = 1 −
s

2γ
q
.
(1−γ)(1+s)2
2
γ+ γ +
s

(33)

γαs
For s ∈ (0, 1), the supremum (32) is uniquely attained at r∗ (s, γ) = 1−(1−γ)α
∈ (0, 1) where
s
Riem
αs := ηκs (Aγ ); at s = 1, the objective is identically 1−γ on [0, 1); at s = 0, ηκRiem
(Aγ ) = 1
0
is approached only as r → 1− .

(c) Exact evaluations for standard kernels. For every γ ∈ (0, 1),
p
Riem
Riem
Riem
1 − γ,
ηWY
ηmin
(Aγ ) = 1 − γ,
ηxRiem
d (Aγ ) = ηmax (Aγ ) = 1
−1/2 (Aγ ) =

(34)

Riem
Riem
−
(with ηxRiem
−1/2 , ηWY d , and ηmax approached only as r → 1 ), and for the Wigner–Yanase
metric at γ = 1/2,
9
Riem
ηWY
(A1/2 ) = ,
(35)
16
attained uniquely at r∗ = 3/5.

(d) Regular-variation lower bound, failure of convexity, and weak-∗ discontinuity. Suppose κ ∈ K is regularly varying at 0+ of index −β ∈ [−1, 0], meaning that
limx→0+ κ(µx)/κ(x) = µ−β holds for every fixed µ > 0. Then ηκRiem (Aγ ) ≥ (1 − γ)1−β ;
equality holds precisely when the supremum in (32) is approached as r → 1− (e.g. for κx−1/2 ,
κWYd , and κ0 ), whereas the bound is strict for κWY , κBKM , and κs (s ∈ (0, 1)). Moreover,
every κ ∈ K satisfies limx→0+ x κ(x) = 12 µκ ({0}), so any boundary atom µκ ({0}) > 0 forces
ηκRiem (Aγ ) = 1

∀γ ∈ (0, 1).

(36)

In particular, for every θ, γ ∈ (0, 1), κ̃θ := θκ0 + (1 − θ)κ1 exhibits strict failure of convexity
on K:
Riem
ηθκ
(Aγ ) = 1 > θ + (1 − θ)(1 − γ) = θ ηκRiem
(Aγ ) + (1 − θ) ηκRiem
(Aγ ).
0
1
0 +(1−θ)κ1

(37)

Furthermore, while κ 7→ ηκRiem (Aγ ) is weak-∗ lower semicontinuous on K, it fails weak∗ upper semicontinuity at every κ ∈ K satisfying ηκRiem (Aγ ) < 1: the sequence κ(n) :=
1
1
Riem
n κ0 + (1 − n )κ converges weak-∗ to κ as n → ∞, yet ηκ(n) (Aγ ) ≡ 1, yielding a jump of
magnitude 1 − ηκRiem (Aγ ) (equal to γ at κ = κ1 ).
Proof. (a) Evaluating ρr = 12 (I + rσz ) (r ∈ [0, 1)) and X = 12 σy in Lemma 2.2 gives
⟨Aγ (X), Aγ (X)⟩Aγ (ρr ),κ
hκ (γ + (1 − γ)r)
= (1 − γ)
,
⟨X, X⟩ρr ,κ
hκ (r)
13


proving the lower bound in (32).
For the upper bound, let ρ = 12 (I + w · ⃗σ ) ∈ D2+ with r := |w| < 1 and X = 12 (y · ⃗σ )
(y ̸= 0). By covariance of Aγ under z-axis rotations, assume w = (w1 , 0, w3 )T (w1 ≥ 0), so
√
′
w′ = ( 1 − γ w1 , 0, γ + (1 − γ)w3 )T and r′ := |w′ |. Put rmax
:= γ + (1 − γ)r ∈ (γ, 1). Direct
expansion yields three exact identities (proved in Lean 4 as ad purity identity, ad z axis
radius dominance, and ad tangent decomposition):


1 − (r′ )2 = (1 − γ) (1 − r2 ) + γ(1 − w3 )2 > 0,
(38)
′
(rmax
)2 − (r′ )2 = γ(1 − γ)(r − w3 )(2 − r − w3 ) ≥ 0,


M T w′ · y = (1 − γ) (w · y) + γ(1 − w3 )y3 .

(39)
(40)

′
By (39), r′ ≤ rmax
< 1, and w2 = w2′ = 0 orthogonally decouples both gρ,κ and gAγ (ρ),κ into the
y2 -component and the (y1 , y3 )-block.
′
On the y2 -component, the Rayleigh quotient is (1 − γ)hκ (r′ )/hκ (r) ≤ (1 − γ)hκ (rmax
)/hκ (r)
T
2
by (39) and Lemma 6.1. On the (y1 , y3 )-block (y = (y1 , 0, y3 ) ), note 1 − r > 0 and 1 − w3 ≥ 1 −
r > 0. Setting A := 1−r2 > 0, B := γ(1−w3 )2 > 0, L1 := (w ·y)/(1−r2 ), and L2 := y3 /(1−w3 ),
the 2-term Cauchy–Schwarz identity (A + B)(AL21 + BL22 ) − (AL1 + BL2 )2 = AB(L1 − L2 )2 ≥ 0
(cauchy schwarz two term identity) combines with (38) and (40) to give

2


(w · y) + γ(1 − w3 )y3
(w′ · M y)2
(w · y)2
2
=
(1
−
γ)
≤
(1
−
γ)
+
γy
(41)
3 .
1 − (r′ )2
(1 − r2 ) + γ(1 − w3 )2
1 − r2

We conclude by splitting into two exhaustive cases:
 Case 1 (r′ ≥ r). By Lemma 6.1, ϕκ (r′ ) ≤ ϕκ (r) ≤ 1. Substituting (41) into Lemma 2.2 yields


′
2
′
2
2 2
′ (w · M y)
⟨Aγ (X), Aγ (X)⟩Aγ (ρ),κ = hκ (r ) (1 − γ)y1 + (1 − γ) y3 + ϕκ (r )
1 − (r′ )2


 2 ϕκ (r′ )
′
2
′
2
≤ hκ (r )(1 − γ) y1 + 1 − γ + γϕκ (r ) y3 +
(w · y)
1 − r2


ϕκ (r)
hκ (r′ )
′
2
2
2
≤ hκ (r )(1 − γ) y1 + y3 +
(w
·
y)
=
(1
−
γ)
⟨X, X⟩ρ,κ
1 − r2
hκ (r)
′
hκ (rmax
)
≤ (1 − γ)
⟨X, X⟩ρ,κ .
hκ (r)
 Case 2 (r′ < r). By Lemma 6.1, both hκ (r′ ) ≤ hκ (r) and hκ (r′ )ϕκ (r′ ) ≤ hκ (r)ϕκ (r).
′
Substituting (41) into Lemma 2.2 and using 1 − γ + γϕκ (r) ≤ 1 and hκ (r) ≤ hκ (rmax
) (since
′
r < rmax ) yields


(w′ · M y)2
⟨Aγ (X), Aγ (X)⟩Aγ (ρ),κ = hκ (r′ ) (1 − γ)y12 + (1 − γ)2 y32 + hκ (r′ )ϕκ (r′ )
1 − (r′ )2


 2
ϕκ (r)
2
2
≤ hκ (r)(1 − γ) y1 + 1 − γ + γϕκ (r) y3 +
(w · y)
1 − r2
′
hκ (rmax
)
≤ (1 − γ)⟨X, X⟩ρ,κ ≤ (1 − γ)
⟨X, X⟩ρ,κ .
hκ (r)
Because the bound holds identically on both orthogonal blocks, (32) follows.
2 2 −1
(b) For κ = κs (u = 1−s
1+s ), hκs (r) = (1 − u r ) . At s = 1 (u = 0), the objective is identically
1 − γ. At s = 0 (u = 1), (1 − γ)(1 − r2 )/(1 − (γ + (1 − γ)r)2 ) = (1 + r)/(1 + γ + (1 − γ)r) ↗ 1 as
r → 1− . For s ∈ (0, 1) (u ∈ (0, 1)) and α ∈ (0, 1), (1 − γ)(1 − u2 r2 )/(1 − u2 (γ + (1 − γ)r)2 ) ≤ α
is equivalent to Qα (r) := Ar2 + Br + C ≥ 0 on [0, 1), where

A = u2 (1 − γ) 1 − (1 − γ)α > 0,
B = −2γ(1 − γ)u2 α < 0,
C = α(1 − u2 γ 2 ) − (1 − γ).
14


Its vertex rv (α) = −B/(2A) = γα/(1−(1−γ)α) satisfies 0 < rv (α) < 1 because 1−(1−γ)α−γα =
1 − α > 0. Thus Qα ≥ 0 on [0, 1) if and only if B 2 − 4AC ≤ 0. By the discriminant identity
(ad extreme discriminant),
h
i

B 2 − 4AC = 4u2 (1 − γ) (1 − γ)α2 − 2(1 − γ) + γ 2 (1 − u2 ) α + (1 − γ) .
The bracketed quadratic has root product 1 and root sum 2 + γ 2 (1 − u2 )/(1 − γ) > 2, hence
has a unique root αs ∈ (0, 1). Substituting 1 −p
u2 = 4s/(1 + s)2 (extreme param u to s) and
2
K := (1 − γ)(1 + s) /s gives αs = 1 − 2γ/(γ + γ 2 + K), proving (33) with unique maximizer
r∗ (s, γ) = rv (αs ) ∈ (0, 1).
Riem (A ) = 1 − γ is s = 1 in part (b), and η Riem (A ) = η Riem (A ) =
(c) The value ηmin
γ
γ
γ
max
WYd
1 follows from part (d) because µWYd ({0}) = 1/2 > 0. Moreover, since hWYd = 12 hκ0 +
1
′
2 hx−1/2 , the objective (1 − γ)hWYd (r )/hWYd (r) is the mediant of the two positive ratios
(1 − γ)hκ0 (r′ )/hκ0 (r) < 1 and (1 − γ)hx−1/2 (r′ )/hx−1/2 (r) < 1 on [0, 1), so it stays strictly below
1 on [0, 1) and approaches 1 only as r → 1− . For κx−1/2 (x) = x−1/2 , hx−1/2 (r) = (1 − r2 )−1/2 , so
(ad xhalf factor identity, ad xhalf deriv pos):


hx−1/2 (γ + (1 − γ)r) 2
1+r
(1 − γ)
= (1 − γ)
,
hx−1/2 (r)
1 + γ + (1 − γ)r
√
which is strictly increasing on [0, 1) with limit 1 − γ as r → 1− , proving ηxRiem
1 − γ.
−1/2 (Aγ ) =
√
√
For κWY (x) = 4/(1 + x)2 at γ = 1/2, hWY (r) = 2/(1 + 1 − r2 ), so (32) maximizes
√
1 + 1 − r2
p
RWY (r) =
.
2 + (1 − r)(3 + r)
At√r = 3/5, RWY (3/5)
p = (9/5)/(16/5) = 9/16. Conversely, RWY (r) ≤ 9/16
p is equivalent to
2
16 1 − r ≤ 2 + 9 (1 − r)(3 + r), and squaring both sides reduces to 36 (1 − r)(3 + r) ≥
L(r) := −175r2 + 162r + 9. Where L(r) < 0 this is automatic; where L(r) ≥ 0, squaring yields
the exact factorization (ad wy half poly identity, ad wy half nonneg):

1296(1 − r)(3 + r) − L(r)2 = (5r − 3)2 7L(r) + (360 − 336r) ≥ 0,
Riem (A
strictly positive on [0, 1) \ {3/5} since 360 − 336r > 24 > 0. Thus ηWY
1/2 ) = 9/16 uniquely
∗
at r = 3/5.
ξ
′
(d) Write ξ := 1 − r → 0+ , x(r) := 1−r
1+r = 2−ξ , and r := γ + (1 − γ)r = 1 − (1 − γ)ξ. Then
2−ξ
x(r′ ) = µ(ξ) x(r) where µ(ξ) := (1 − γ) 2−(1−γ)ξ
↗ 1 − γ strictly from below as ξ → 0+ . Fix any
δ ∈ (0, 1 − γ). For all sufficiently small ξ > 0, (1 − γ − δ)x(r) < x(r′ ) < (1 − γ)x(r). Because
every κ ∈ K is non-increasing on (0, ∞),


κ (1 − γ)x(r)
κ (1 − γ − δ)x(r)
κ(x(r′ ))
≤
≤
.
κ(x(r))
κ(x(r))
κ(x(r))

Taking lim inf and lim sup as r → 1− using regular variation at the fixed multipliers 1 − γ
and 1 − γ − δ gives (1 − γ)−β ≤ lim inf r→1− κ(x(r′ ))/κ(x(r)) ≤ lim supr→1− κ(x(r′ ))/κ(x(r)) ≤
(1−γ−δ)−β ; letting δ → 0+ yields limr→1− κ(x(r′ ))/κ(x(r)) = (1−γ)−β . Since (1+r)/(1+r′ ) → 1,
it follows that
hκ (r′ )
ηκRiem (Aγ ) ≥ lim (1 − γ)
= (1 − γ)1−β .
hκ (r)
r→1−

x
x
Next, for every x ∈ (0, 1] and s ∈ [0, 1], we have 0 ≤ x κs (x) = 1+s
+
2
x+s
1+sx ≤ 1 + s ≤ 2
and limx→0+ x κs (x) = 12 1{0} (s). By dominated convergence, limx→0+ x κ(x) = 12 µκ ({0}) for
every κ ∈ K. Whenever µκ ({0}) > 0, κ is regularly varying at 0+ of index −1, so ηκRiem (Aγ ) ≥
15


Table 3: Petz contraction spectrum ηκRiem (Aγ ) from Theorem 6.2 (12-digit excerpts from 85-digit
certificates in certificates/petz choquet certificates.json, all widths
≤ 2×10−81
√
√). Exact
closed-form radicals for κ1/2 , κ1/5 , κ1/10 from (33): at γ = 1/5, (46 − 91)/45, (73 − 145)/72,
√
√
√
√
(122 − 9√ 3)/121; at γ = 1/2,
√ (11 − 2 10)/9,
√ (41 − 385)/36, (131 − 6 70)/121; at γ = 4/5,
(109 − 8 154)/45, (17 − 4 13)/9, (185 − 24 34)/121.
γ
1/5
1/2
4/5

Riem
ηmin

ηκRiem
1/2

Riem
ηWY

ηκRiem
1/5

Riem
ηBKM

ηκRiem
1/10

4/5 = 0.80
1/2 = 0.50
1/5 = 0.20

0.810235733018
0.519493853296
0.216058018491

0.831190165273
9/16 = 0.5625
0.260039527081

0.846644519739
0.593849531379
0.286421655349

0.846950360270
0.596500342974
0.299071618660

0.879434237454
0.667771887669
0.372373177882

ηxRiem
−1/2
√
2/√5 ≈ 0.894427191000
1/√2 ≈ 0.707106781187
1/ 5 ≈ 0.447213595500

Riem
ηWY
d

Riem
ηmax

1
1
1

1
1
1

(1 − γ)0 = 1, proving (36). Applying (36) to κ̃θ = θκ0 + (1 − θ)κ1 gives (37) (whose rational gap
1 − (θ + (1 − θ)(1 − γ)) = (1 − θ)γ > 0 is checked as ad chord gap pos). Finally, κ 7→ ηκRiem (Aγ )
is weak-∗ lower semicontinuous as a pointwise supremum of continuous ratios on D2+ , yet for any
w∗

κ ∈ K with ηκRiem (Aγ ) < 1, κ(n) = n1 κ0 + (1 − n1 )κ −−→ κ satisfies µκ(n) ({0}) ≥ n1 > 0 and hence
Riem (A ).
ηκRiem
γ
(n) (Aγ ) ≡ 1, establishing failure of weak-∗ upper semicontinuity with jump 1 − ηκ
Table 3 lists exact algebraic radicals and 85-digit certified contraction values for Aγ across
γ ∈ {1/5, 1/2, 4/5} and nine Petz kernels. Although the six kernels in (6) are pointwise ordered
from κmin to κmax , the extreme kernels κs (s ∈ (0, 1)) are not pointwise comparable with κWY
or κBKM ; Table 3 orders columns by their values on Aγ .

7

Weak-∗ Continuity and Uniform Contraction for Uniformly
Faithful Channels

Theorem 6.2(d) shows that weak-∗ upper semicontinuity of κ 7→ ηκRiem (Φ) can fail on a channel
whose output meets the boundary ∂Dd . We now prove in arbitrary finite dimensions that uniform
faithfulness of the range Φ(Dn ) ⊂ Dd+ is sufficient for weak-∗ continuity on all of K (so Aγ shows
this hypothesis cannot be dropped), and give quantitative boundary asymptotics for generalized
amplitude damping.
Theorem 7.1 (Weak-∗ Continuity, Doeblin Minorization, and Generalized Amplitude Damping).
Let n, d ≥ 2 and let Φ : Mn (C) → Md (C) be a quantum channel.
(a) Weak-∗ continuity on K. If Φ has uniformly faithful range Φ(Dn ) ⊂ Dd+ , then the
functional κ 7→ ηκRiem (Φ) is continuous on the entire compact simplex K in the weak-∗
topology.
(b) Uniform contraction for replacer-mixed and full-rank Choi channels. If Φ =
(1 − q)Ψ + qRω for some q ∈ (0, 1], some quantum channel Ψ : Mn (C) → Md (C), and some
faithful state ω ∈ Dd+ (where Rω (ρ) := Tr(ρ)ω), then for every κ ∈ K,
(42)
ηκRiem (Φ) ≤ (1 − q) ηκRiem (Ψ) ≤ 1 − q < 1.
P
In particular, whenever the unnormalized Choi matrix J(Φ) := ni,j=1 |i⟩⟨j| ⊗ Φ(|i⟩⟨j|) ∈
Mnd (C) is strictly positive definite, Φ(ρ) ≥ λmin (J(Φ))1d > 0 for all ρ ∈ Dn (so part (a)
applies) and setting q := d λmin (J(Φ)) ∈ (0, 1] gives
sup ηκRiem (Φ) ≤ 1 − d λmin (J(Φ)) < 1.

(43)

κ∈K

(c) Quantitative boundary behavior for generalized qubit amplitude damping. For
γ ∈ (0, 1) and ν ∈ [0, 1], let Aγ,ν := νAγ + (1 − ν)σx Aγ (σx (·)σx )σx be the generalized qubit
amplitude-damping channel (with Aγ,1 = Aγ ). For every ν ∈ (0, 1), its Choi matrix J(Aγ,ν )
16


is strictly positive definite with 2 × 2 block determinant ν(1 − ν)γ 2 > 0, so κ 7→ ηκRiem (Aγ,ν )
is weak-∗ continuous on K and uniformly strictly contractive. Writing δ := min{ν, 1 − ν} ∈
(0, 1/2], we have the explicit boundary asymptotics as δ → 0+ :
s
δ
1 − 2γ
+ O(δ) ≤ ηκRiem
(Aγ,ν ) ≤ sup ηκRiem (Aγ,ν )
0
1−γ
κ∈K
(44)

2γ 2
≤ 1 − 2λmin J(Aγ,ν ) = 1 −
δ + O(δ 2 ).
2−γ
At the zero-temperature endpoints ν ∈ {0, 1}, weak-∗ upper semicontinuity fails at every
κ ∈ K with ηκRiem (Aγ ) < 1 and every atom µκ ({0}) > 0 forces ηκRiem (Aγ ) = 1.
Proof. (a) Weak-∗ lower semicontinuity holds because, for each fixed (ρ, X) with X ̸= 0, both
κ 7→ ⟨Φ(X), Φ(X)⟩Φ(ρ),κ and κ 7→ ⟨X, X⟩ρ,κ > 0 are weak-∗ continuous on K, so their pointwise
supremum over (ρ, X) is weak-∗ lower semicontinuous. Since K ∼
= P([0, 1]) is weak-∗ metrizable,
w∗

topological upper semicontinuity is equivalent to sequential upper semicontinuity. Let κk −−→ κ
in K, and pass to a subsequence (still denoted κk ) attaining L := lim supk→∞ ηκRiem
(Φ). Choose
k
ρk ∈ Dn+ and traceless Xk ∈ Mnsa with ∥Xk ∥HS = 1 such that
⟨Φ(Xk ), Φ(Xk )⟩Φ(ρk ),κk
1
≥ ηκRiem
(Φ) − .
k
⟨Xk , Xk ⟩ρk ,κk
k
(k)

(k)

Diagonalize ρk = Uk diag(λ1 , . . . , λn )Uk∗ with Uk ∈ U (n). By compactness, pass to a further
(k)
subsequence such that ρk → ρ∞ ∈ Dn , Uk → U∞ ∈ U (n), λi → λi ≥ 0, and Xk → X∞
∗ X U .
(Tr(X∞ ) = 0, ∥X∞ ∥HS = 1), so X̃k := Uk∗ Xk Uk → X̃∞ := U∞
∞ ∞
+
Because Dn is compact and Φ(Dn ) ⊂ Dd , δ0 := inf ρ∈Dn λmin (Φ(ρ)) > 0. The function
(σ, Y, s) 7→ (1+s)⟨Y, As (σ)−1 (Y )⟩HS is jointly continuous on the compact set {σ ∈ Dd : λmin (σ) ≥
δ0 } × {∥Y ∥HS ≤ ∥Φ∥2→2 } × [0, 1] (independently of eigenvalue multiplicities). Setting fk (s) :=
(1 + s)⟨Φ(Xk ), As (Φ(ρk ))−1 (Φ(Xk ))⟩HS and f∞ (s) := (1 + s)⟨Φ(X∞ ), As (Φ(ρ∞ ))−1 (Φ(X∞ ))⟩HS ,
joint continuity gives ∥fk − f∞ ∥∞ → 0 uniformly on [0, 1], so
Z 1

Z 1
fk dµκk −

0

Z 1
f∞ dµκ ≤ ∥fk − f∞ ∥∞ +

0

f∞ d(µκk − µκ ) → 0,
0

yielding limk→∞ ⟨Φ(Xk ), Φ(Xk )⟩Φ(ρk ),κk = ⟨Φ(X∞ ), Φ(X∞ )⟩Φ(ρ∞ ),κ < ∞.
For the denominators, let S := {(i, j) : (X̃∞ )ij ̸= 0} (non-empty since ∥X∞ ∥HS = 1). Since
every summand in (4) is non-negative,
X
(k) (k) 
lim inf ⟨Xk , Xk ⟩ρk ,κk ≥
lim inf cκk λi , λj |(X̃k )ij |2 .
k→∞

k→∞

(i,j)∈S

For each (i, j) ∈ S:
(k)

(k)

(k)

 if λi = λj = 0, then cκk (λi , λj ) ≥ 2/(λi

(k)

+ λj ) → +∞, forcing L = 0 ≤ ηκRiem (Φ);

 if λi > 0 and λj > 0, uniform convergence of κk → κ on compact subsets of (0, ∞) gives
(k) (k)
cκk (λi , λj ) → cκ (λi , λj );
 if λi = 0 < λj (or symmetrically λj = 0 < λi , using cκk (x, y) = cκk (y, x)), then xk :=
(k)
(k)
λi /λj → 0+ . For any fixed t > 0, eventually xk ≤ t, so monotonicity of κk gives κk (xk ) ≥
(k)

(k)

κk (t) → κ(t). Taking lim inf k→∞ and letting t → 0+ yields lim inf k→∞ cκk (λi , λj ) ≥
−1
+
λ−1
j κ(0 ) ∈ [2λj , +∞].
17


If κ(0+ ) = +∞ and any (i, j) ∈ S has λi = 0 < λj (or vice versa), the denominator diverges
and L = 0 ≤ ηκRiem (Φ). Otherwise, every (i, j) ∈ S has a finite limit cext
κ (λi , λj ) > 0. Consider
(ζ)
1n
+
the faithful perturbation ρ∞ := (1 − ζ)ρ∞ + ζ n ∈ Dn (ζ ∈ (0, 1)), which shares the eigenbasis
(ζ)

∗ X U ) = (X̃ ) vanishes
U∞ of ρ∞ with eigenvalues λi = (1 − ζ)λi + ζ/n. Because (U∞
∞ ∞ ij
∞ ij
outside S,
X
2
lim ⟨X∞ , X∞ ⟩ρ(ζ) ,κ =
cext
κ (λi , λj ) |(X̃∞ )ij | > 0,
ζ→0+

∞

(i,j)∈S

while ⟨Φ(X∞ ), Φ(X∞ )⟩Φ(ρ(ζ) ),κ → ⟨Φ(X∞ ), Φ(X∞ )⟩Φ(ρ∞ ),κ . Therefore,
∞

⟨Φ(X∞ ), Φ(X∞ )⟩Φ(ρ(ζ) ),κ
⟨Φ(X∞ ), Φ(X∞ )⟩Φ(ρ∞ ),κ
∞
≤ ηκRiem (Φ),
L≤ P
= lim
+
ext
2
⟨X
,
X
⟩
ζ→0
(ζ)
∞
∞ ρ ,κ
(i,j)∈S cκ (λi , λj )|(X̃∞ )ij |
∞
proving weak-∗ continuity on K.
(b) Suppose Φ = (1 − q)Ψ + qRω with q ∈ (0, 1] and ω ∈ Dd+ . If q = 1, ηκRiem (Φ) = 0.
For q ∈ (0, 1), let ρ ∈ Dn+ and traceless X ∈ Mnsa . Then Φ(X) = (1 − q)Ψ(X) and Φ(ρ) =
q
(1 − q)Ψ(ρ) + qω. Since ω ≥ λmin (ω)1d > 0, for every 0 < ζ ≤ 1−q
λmin (ω) and every s ∈ [0, 1]
we have As (Φ(ρ)) ≥ (1 − q)As (Ψ(ρ) + ζ1d ) > 0. Inverting and applying (13) (using the
(−1)-homogeneous extension (4) to positive definite matrices) yields
⟨Φ(X), Φ(X)⟩Φ(ρ),κs = (1 − q)2 (1 + s)⟨Ψ(X), As (Φ(ρ))−1 (Ψ(X))⟩HS
≤ (1 − q)⟨Ψ(X), Ψ(X)⟩Ψ(ρ)+ζ1d ,κs .
Write P for the support projection of Ψ(ρ). Since supp(Ψ(X)) ⊆ supp(Ψ(ρ)) (Section 1),
Ψ(X) = P Ψ(X)P has nonzero entries only on the positive-eigenvalue block of Ψ(ρ), so each
summand cκs (λi (Ψ(ρ))+ζ, λj (Ψ(ρ))+ζ)|(Ψ(X))ij |2 converges as ζ → 0+ to the support-restricted
Petz metric ⟨Ψ(X), Ψ(X)⟩Ψ(ρ),κs . Integrating against dµκ (s) and taking the supremum over
(ρ, X) yields (42) (with ηκRiem (Ψ) ≤ 1 by data processing for (1 − θ)Ψ + θR1d /d as θ → 0+ ). If
J(Φ) > 0, then Tr(J(Φ)) = n gives λmin (J(Φ)) ≤ 1/d, so q := d λmin (J(Φ)) ∈ (0, 1]. Because
J(R1d /d ) = d1 1nd , J(Φ) − qJ(R1d /d ) ≥ 0, so Ψ := (1 − q)−1 (Φ − qR1d /d ) (when q < 1) is CPTP,
Φ(ρ) ≥ dq 1d = λmin (J(Φ))1d > 0 for all ρ ∈ Dn , and (43) follows from (42) (recovering the
quantum Doeblin bound [6] uniformly across K).
(c) In the basis {|00⟩, |01⟩, |10⟩, |11⟩}, J(Aγ,ν ) is block-diagonal with scalar eigenvalues
(1 − ν)γ, νγ on {|01⟩, |10⟩} and 2 × 2 block


√
1 − (1 − ν)γ
1−γ
√
Jblock =
1−γ
1 − νγ
on {|00⟩, |11⟩}, having trace 2 − γ > 0 and determinant ν(1 − ν)γ 2 (gad choi block det in
Lean 4). Hence J(Aγ,ν ) > 0 for ν ∈ (0, 1), so parts (a)–(b) yield weak-∗ continuity and uniform
strict contraction. With δ = min{ν, 1 − ν}, the smaller eigenvalue of Jblock is
2δ(1 − δ)γ 2
γ2
p
=
δ + O(δ 2 ) < γδ
2−γ
(2 − γ) + (2 − γ)2 − 4δ(1 − δ)γ 2
for small δ > 0 (since γ/(2 − γ) < 1), giving the upper bound in (44) via (43). For the lower
bound, by σx -symmetry assume ν = 1 − δ and evaluate Aγ,1−δ at κ = κ0 , ρr = 12 (I + rσz ), and
X = 12 σy . The output Bloch radius is r′ = (1 − γ)r + γ(1 − 2δ) = 1 − (1 − γ)ξ − 2γδ where
p
ξ := 1 − r ∈ (0, 1). Setting ξ := 2 δ/(1 − γ) (valid for δ < (1 − γ)/4) in Lemma 2.2 yields
s
2
1
−
r
1
−
ξ/2
δ

 = 1 − 2γ
ηκRiem
(Aγ,1−δ ) ≥ (1 − γ)
=
+ O(δ),
0
′
2
1 − (r )
1−γ
1 + 2γδ
1 − 1−γ ξ − γδ
(1−γ)ξ

2

proving (44). The zero-temperature endpoints ν ∈ {0, 1} follow from Theorem 6.2(d).
18


8

Computational and Formal Verification

To separate machine-checked algebraic components from analytic proofs transparently, the
companion repository (v1.0.0) executes three automated verification layers in GitHub Actions
CI (verify-python and verify-lean):
Layer 1. Zero-float exact Q/Z verification. Scripts src/ast audit.py and src/verify
zero float.py pass AST auditing with zero float literals, zero true divisions, and
zero forbidden imports, and run under python -O. They check 60 exact d = 2, 3
superoperator parallel-sum cases (Theorem 3.1), all three Pythagorean rows of
Table 1, exact rational derivatives (26) and (29) (Theorem 5.1), and 257 exact
rational amplitude-damping checks (Theorem 6.2).
Layer 2. 85-dps interval certification and test suite. Scripts src/hp certify.py and
tests/test suite.py generate certificates/petz choquet certificates.json
using 85-digit directed rounding (mpmath.iv, widths ≤ 2 × 10−81 ) and execute 39
tests under pytest -W error, including d = 2..5 parallel-sum checks, finite-difference
second-derivative verification, random d = 2..4 Z2 -symmetric CQ and random
3-outcome POVM QC tests, d = 4, 5 direct-sum embeddings, adversarial sampling
over the 5-dimensional parameter space (w, y) ∈ B1 (0) × S 2 for Aγ , and
Choi-positivity uniform contraction tests for Aγ,ν .
Layer 3. Pure-Init Lean 4.36.0 finite algebraic formalization. The package under
lean/PetzChoquet/ and lean/AuditAxioms.lean builds with lake build --wfail
and audits every theorem via #print axioms. All 27 theorems depend strictly on
{propext, Quot.sound} (20 theorems) or on no axioms at all (7 theorems), with zero
sorryAx, zero Classical.choice, and zero native decide, using a structurally
recursive sparse polynomial normalizer (PetzChoquet.PolyRing) checked by kernel
definitional equality (rfl). Because the Lean statements are formalized over Z/Q
√
polynomial rings, instantiating real-number values (such as 1 − γ) is a standard
unformalized transfer step.
Table 4 delineates the boundary between the finite polynomial/rational identities verified in
Lean 4.36.0 and the real-analytic and Hilbert-space arguments proved in Sections 2–7.

9

Discussion and Open Problems

The central structural contrast established by Theorems 3.1–7.1 is the divergence between
convexity and failure of convexity of κ 7→ ηκRiem (Φ) on K:
(1) Projective CQ and QC channels (convexity in κ): κ 7→ ηκRiem (Φ) is always convex on K
for projective CQ channels (Theorem 4.1(a)) and harmonically convex for non-constant
QC channels (Theorem 4.1(b)). For binary projective CQ channels, Z2 symmetry forces
affineness in every d ≥ 2 (Theorem 4.1(c)), and d = 2 enforces affineness along the endpoint
chord conv{κ0 , κ1 } (Theorem 5.1(a)); however, strict convexity gaps arise on non-endpoint
chords conv{κ0 , κs } in d = 2 whenever a × b ̸= 0 and |a| =
̸ |b| (Theorem 5.1(b)), and on the
endpoint chord conv{κ0 , κ1 } in every d ≥ 3 (Theorem 5.1(c)).
(2) Qubit amplitude damping Aγ (failure of convexity and discontinuity): in contrast to CQ
and QC channels, κ 7→ ηκRiem (Aγ ) fails convexity strictly on K because any boundary atom
µκ ({0}) > 0 forces ηκRiem (Aγ ) = 1, which also breaks weak-∗ upper semicontinuity at every
κ ∈ K with ηκRiem (Aγ ) < 1 (Theorem 6.2(d)).

19


Table 4: Boundary between finite algebraic theorems over Z/Q checked in pure-Init Lean 4.36.0
(27 theorems, zero sorry, zero Classical.choice) and analytic proofs in the text.
Result

Machine-checked in Lean 4.36.0 / Layer 1–2

Proved analytically in manuscript

Theorem 3.1 (Parallelsum & strict concavity)

PolyRing.eq of norm sub eq nil; mat2 mul
adj, mat2 parallel sum trace identity,
mat2 parallel sum harmonic inv; 60 exact
d = 2, 3 Q-cases; d = 2..5 tests.

General d ≥ 2 Hilbert–Schmidt
operator identity (14), uniform
spectral bound and dominated
convergence in (12), strictness via
As (σ)(1) = (1 + s)σ, boundary ζ → 0+
limit.

Theorem 4.1 &
Cor. 4.2 (CQ/QC
convexity & Φα,τ )

hr63 pythagorean 3 5 4 5 ordering, hr63
pythagorean 1 2 3 5 ordering; 85-dps Table 1; random CQ/QC tests.

Convexity and harmonic convexity from [5, Prop. 5.5], all-d unitary/antiunitary Z2 symmetry,
boundary uniqueness if-and-onlyif proof.

Theorem 5.1 (d = 2
locking & d ≥ 2
convexity gaps)

cross p invariance, vec3 lagrange
identity, bloch norm convex decomp,
cauchy schwarz endpoint opt; witnesses
d2 pythagorean witness exact, d3 block
L300 det and inv, d3 block lyapunov
exact, d3 witness dFk0 positive, d3
witness dFk1 negative; 85-dps Table 2;
d = 4, 5 tests.

Generic d = 2 non-endpoint gap
characterization (25), deduction of
p∗ (1/5) < 4/7, p∗ (1) < 8/15 <
p∗ (0), and ∆d=2 , ∆d=3 > 0 from
strict concavity; d ≥ 4 direct-sum
embedding.

Theorem 6.2 (Amplitude damping Aγ
spectrum)

10 theorems in AmplitudeDampingCore
(ad purity identity, ad z axis radius
dominance, ad tangent decomposition,
cauchy schwarz two term identity, ad
extreme discriminant, extreme param u
to s, ad wy half poly identity, ad wy
half nonneg, ad xhalf factor identity,
ad xhalf deriv pos) + rational chord gap
ad chord gap pos; 85-dps Table 3.

Chebyshev covariance monotonicity
(Lemma 6.1), two-case +z-axis reduction, real-number instantiation,
monotonicity sandwich for regular
variation, dominated convergence
limx→0+ xκ(x) = 12 µκ ({0}), weak-∗
discontinuity.

Theorem 7.1 (Weak-∗
continuity & GAD)

gad choi block det; Choi-positivity and
uniform contraction pytest checks on Aγ,ν .

All-n, d weak-∗ upper semicontinuity
proof on Φ(Dn ) ⊂ Dd+ , Doeblin replacer bound (42)–(43), quantitative
GAD asymptotics (44).

(3) Sufficient condition for weak-∗ continuity: uniform faithfulness of the range Φ(Dn ) ⊂ Dd+
guarantees weak-∗ continuity of κ 7→ ηκRiem (Φ) on all of K in arbitrary dimensions n, d ≥ 2,
while full-rank Choi positivity adds a uniform contraction bound < 1 (Theorem 7.1).
Three open problems remain:
 Problem 1 (Affineness characterization
for m-outcome CQ channels). For a
Pm
projective CQ channel Φ(ρ) = i=1 Tr(Pi ρ)ωi (m ≥ 3) with faithful outputs, characterize
precisely when κ 7→ ηκRiem (Φ) is affine on K, and determine whether every affine binary
CQ channel in d ≥ 3 arises from a unitary/antiunitary symmetry or a commuting-block
decomposition.
 Problem 2 (Necessary and sufficient conditions for weak-∗ continuity and uniform
contraction). By the contrapositive of Theorem 7.1(a), failure of weak-∗ upper semicontinuity requires Φ(Dn ) ∩ ∂Dd ̸= ∅, whereas the pure-boundary CQ channel Φα,τ (α2 + τ 2 = 1,
τ ∈ (−1, 1)) shows that Φ(Dn ) ⊂ Dd+ is not necessary (since α2 hκ (|τ |) is weak-∗ continuous
on K). Characterize the exact boundary and tangent-alignment condition governing weak-∗
discontinuity on K. Separately, while Φ(Dn ) ⊂ Dd+ (with δ0 := inf ρ∈Dn λmin (Φ(ρ)) ∈ (0, 1/d])
implies a positive trace-preserving minorization Φ = (1 − δ0 d)Ψ + δ0 d R1d /d and hence
η RelEnt (Φ) ≤ 1 − δ0 d < 1 via monotonicity of relative entropy under positive trace-preserving

20


maps [9], does Φ(Dn ) ⊂ Dd+ alone (without J(Φ) > 0) imply supκ∈K ηκRiem (Φ) < 1 across
non-BKM Petz kernels (in particular κ0 )?
 Problem 3 (Exact spectrum of generalized and higher-dimensional amplitude
damping). Does the two-case Cauchy–Schwarz and Chebyshev covariance reduction of
Theorem 6.2(a) extend to generalized qubit amplitude damping Aγ,ν for ν ∈ (0, 1), or to
d-level amplitude-damping channels across all κ ∈ K?

A

Verbatim Statements of Cited Prior Results

For self-contained verification of the attribution boundaries stated in Section 1, we reproduce
verbatim the key statements from [5, 2, 3] referenced in this paper.
 Hiai and Ruskai [5, Proposition 5.5, p. 15]: “Let κ1 , κ2 ∈ K and assume that κ1 (x) ≤
κ2 (x) for all x > 0. Then ηκRiem
(Φ) ≥ ηκRiem
(Φ) for every QC channel Φ, and ηκRiem
(Φ) ≤
1
2
1
Riem
ηκ2 (Φ) for every CQ channel Φ.” (Their proof establishes the variational formulas (15)
and (19), without discussing convexity in κ.)
 Hiai and Ruskai [5, Theorem 6.2, Eq. (46), Conjecture 6.3, and Remark 6.5,
p. 19]: For Φα,τ (w0 I + w · ⃗σ ) = w0 I + αw1 σx + τ w0 σz (α ≥ 0, α2 + τ 2 ≤ 1), Theorem 6.2
Riem , η Riem , η Riem , lower bounds (45c)–(45e) for η Riem , η Riem ,
establishes equalities for ηmax
min
WY
x−1/2
WYd
Riem , and Eq. (46): “Moreover, for the extreme points κ of K given in (10), η Riem (Φ) =
ηBKM
s
κs
2 τ 2 ], 0 ≤ s ≤ 1.” Conjecture 6.3 states: “Equality holds in (45c) through (45e)
α2 /[1 − ( 1−s
)
1+s
Tr (Φ)
above.” Remark 6.5 notes: “In particular, when α2 + τ 2 = 1, the bound ηxRiem
−1/2 (Φ) ≤ η
(Theorem 4.4) implies that equality holds in (45d).”
 Belzig, Gao, Smith, and Wu [2, Lemma 4.1] (as stated in Han and Li [3, Lemma 1]):
“Let Φ ∈ T (X , Y) and Ψ ∈ T (X , Z) be quantum channels and let c ≥ 0. The following two
statements are equivalent: (1) For all density operators ρ and σ with ρ ≪ σ, D(Ψ(ρ)∥Ψ(σ)) ≤
c D(Φ(ρ)∥Φ(σ)). (2) For all density operators σ and all traceless Hermitian operators X with
supp(X) ⊆ supp(σ), gΨ(σ) (Ψ(X)) ≤ c gΦ(σ) (Φ(X)).” (Here gσ denotes the BKM metric.)
 Han and Li [3, Theorem 2, p. 14]: “For p ∈ (0, 1), the contraction coefficient of
Ap with respect to the quantum relative entropy is given by η(Ap ) = supr∈[0,1) (1 −
arctanh(p+(1−p)r)
r
p) arctanh(r)
.” (Section 3.2 of [3] treats exclusively the BKM/relative-entropy
p+(1−p)r
contraction coefficient and relative contraction/expansion between two amplitude-damping
channels.)

References
[1] W. N. Anderson Jr. and R. J. Duffin, Series and parallel addition of matrices,
J. Math. Anal. Appl. 26 (1969), 576–594.
[2] P. Belzig, L. Gao, G. Smith, and P. Wu, Reverse-type data processing inequality,
Commun. Math. Phys. 406 (2025), no. 12, Art. no. 295.
[3] J. Han and Y. Li, Convergence analysis of the quantum Blahut–Arimoto algorithm and the
contraction coefficient of qubit amplitude-damping channels, arXiv:2610.29373 [quant-ph]
(2026).
[4] F. Hiai and D. Petz, Introduction to Matrix Analysis and Applications, Universitext,
Springer, Cham, 2014.

21


[5] F. Hiai and M. B. Ruskai, Contraction coefficients for noisy quantum channels,
J. Math. Phys. 57 (2016), 015211; arXiv:1508.03551 [quant-ph].
[6] C. Hirche, C. Rouzé, and D. Stilck França, On contraction coefficients, partial orders and
approximation of capacities for quantum channels, Quantum 6 (2022), 862;
arXiv:2011.05949 [quant-ph].
[7] F. Kubo and T. Ando, Means of positive linear operators, Math. Ann. 246 (1980), 205–224.
[8] A. Lesniewski and M. B. Ruskai, Monotone Riemannian metrics and relative entropy on
noncommutative probability spaces, J. Math. Phys. 40 (1999), 5702–5724.
[9] A. Müller-Hermes and D. Reeb, Monotonicity of the quantum relative entropy under
positive maps, Ann. Henri Poincaré 18 (2017), 1777–1788.
[10] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244 (1996), 81–96.
[11] K. Temme, M. J. Kastoryano, M. B. Ruskai, M. M. Wolf, and F. Verstraete, The
χ2 -divergence and mixing times of quantum Markov processes, J. Math. Phys. 51 (2010),
122201.

22

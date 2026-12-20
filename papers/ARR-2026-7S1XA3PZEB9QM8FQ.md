# Congruence Rigidity and the Fusion Bound: Exact Orbit Suprema, Attainment Classification, and Mixed-Regime Gaps for Positive Transfer Kernels

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/](https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/ARR-2026-7S1XA3PZEB9QM8FQ-v2.pdf](https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/ARR-2026-7S1XA3PZEB9QM8FQ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7S1XA3PZEB9QM8FQ` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** transfer kernels, diagonal congruence, Hilbert projective diameter, Birkhoff-Hopf contraction, spectral gap, Ising model, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.27/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267s1xa3pzeb9qm8fq.v2](https://n2t.net/ark:/77985/a1arr20267s1xa3pzeb9qm8fq.v2)

## How to Cite

> Lluis Eriksson (2026). Congruence Rigidity and the Fusion Bound: Exact Orbit Suprema, Attainment Classification, and Mixed-Regime Gaps for Positive Transfer Kernels. AIRR.SCIENCE, ARR-2026-7S1XA3PZEB9QM8FQ (v2). https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/

```bibtex
@article{arr_2026_7s1xa3pzeb9qm8fq,
  author  = {Lluis Eriksson},
  title   = {{Congruence Rigidity and the Fusion Bound: Exact Orbit Suprema, Attainment Classification, and Mixed-Regime Gaps for Positive Transfer Kernels}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7S1XA3PZEB9QM8FQ (v2)},
  url     = {https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/},
}
```

## Abstract

A positive site weight acts on a symmetric transfer kernel M in R^{n x n}_{>0} (n >= 2) by positive-diagonal congruence M -> D M D (D = diag(d_1,...,d_n) with d_i > 0), rather than by similarity. While similarity preserves the entire spectrum, congruence preserves quadratic-form definiteness (Sylvester's law of inertia) and Hilbert's projective diameter Delta(M), yet moves the subdominant spectral ratio r(T):= max{|lambda|: lambda in sigma(T), lambda != rho(T)} / rho(T) across its orbit. We give a self-contained analysis of both the rigid and fragile spectral data of positive-diagonal congruence orbits: (1) a logarithm-free algebraic proof of the finite-dimensional Hopf-Dobrushin-Birkhoff bound r(T) <= tau_1(P) <= (1 - sqrt(phi(T)))/(1 + sqrt(phi(T))) = tanh(Delta(T)/4) exposing the exact quadratic slack (1 - phi)t^2; (2) limit-free exact orbit suprema in both pure normalized regimes M~_ij:= M_ij / sqrt(M_ii M_jj) <= 1 (giving (1 - mu)/(1 + mu) for all mu in (0, 1], covering all positive semidefinite kernels) and M~_ij >= 1 (giving (alpha_max - 1)/(alpha_max + 1) in an indefinite anti-correlated regime); (3) an explicit 3x3 mixed-regime matrix M_mix proving via a rank-2 plus rank-1 PSD decomposition and Weyl monotonicity that max_{p != q} r((M_mix)_{p,q}) = 1/3 < sup_{D>0} r(D M_mix D) = (4 - sqrt(3))/(4 + sqrt(3)) < (2*sqrt(2) - 1)/(2*sqrt(2) + 1) = tanh(Delta(M_mix)/4), attained in the interior at D = diag(sqrt(2/3), 1, sqrt(2/3)); (4) an exact if-and-only-if classification of attainment in non-trivial pure regimes (rank-2 two-block (1, kappa) structure plus block balance), implying strict non-attainment for every kernel of rank >= 3 including K_beta^{(L)} for L >= 2, beta > 0; and (5) specialization to the L-site Ising kernel proving the antipodal fusion obstruction tanh(beta L) -> 1, a no-go corollary for congruence-invariant L-uniform gap bounds, and exact open-chain (e^{-2 gamma}) and periodic-ring (e^{-4 gamma}) domain-wall deficit asymptotics with closed-form constants C_open(beta, L) and C_per(beta, L) = (L/2) C_open(beta, L). Core algebraic, finite-sum, and unconditional Hopf-Dobrushin spectral building blocks are machine-checked over arbitrary linearly ordered fields in standalone zero-Mathlib Lean 4.36.0 (0 sorry, 0 custom axioms), paired with an AST-audited zero-float SymPy test suite at https://github.com/lluiseriksson/congruence-rigidity-fusion-bound-v2 (tag v1.0.1).

## Full Text

--- Page 1 ---
Congruence Rigidity and the Fusion Bound:
Exact Orbit Suprema, Attainment Classification, and
Mixed-Regime Gaps for Positive Transfer Kernels
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
6 December 2026
Abstract
A positive site weight acts on a symmetric transfer kernel M ∈ Rn×n >0 (n ≥ 2) by
positive-diagonal congruence M ↦→DMD (D = diag(d1,...,dn) with di > 0), rather than
by similarity. While similarity preserves the entire spectrum, congruence preserves quadratic-
form definiteness (Sylvester’s law of inertia) and Hilbert’s projective diameter ∆(M), yet
moves the subdominant spectral ratio r(T ) := max{|λ| : λ∈σ(T ), λ̸= ρ(T )}/ρ(T ) across
its orbit. We give a self-contained, unified analysis of both the rigid and fragile spectral
data of positive-diagonal congruence orbits, resolving the attainment, generality, and
physical-asymptotic questions left open by earlier treatments:
1. Self-contained Hopf–Dobrushin–Birkhoff bound: Via Perron similarity to a
row-stochastic matrix P and the elementary identity (1 −S)2 −ϕ(1 + S)2 ≥ (1 −ϕ)t2,
we prove r(T ) ≤τ1(P ) ≤ (1 −
√
ϕ(T ))/(1 +
√
ϕ(T )) = tanh(∆(T )/4) directly without
logarithms or black-box cone-contraction imports.
2. Exact orbit suprema in both pure regimes: Writing ~Mij := Mij/ √ MiiMjj,
we prove without spectral-continuity limits that supD>0 r(DMD) = (1 −µ)/(1 + µ)
whenever ~Mij ≤ 1 for all i,j with µ := mini̸=j ~Mij ∈ (0, 1] (covering every positive
semidefinite entrywise-positive kernel), and supD>0 r(DMD) = (αmax − 1)/(αmax + 1)
whenever ~Mij ≥ 1 for all i,j with αmax := maxi̸=j ~Mij ≥ 1 (an indefinite anti-correlated
regime).
3. Mixed-regime strict gap and failure of pair optimality: Once ~Mij crosses 1, both
pair optimality and Birkhoff saturation can fail simultaneously. For Mmix =
(
1 2 1/2
2 1 2
1/2 2 1
)
,
we prove via an exact rank-2 plus rank-1 positive-semidefinite decomposition and Weyl
monotonicity that maxp̸=qr((Mmix){p,q}) = 1/3 < supD>0 r(DMmixD) = (4−
√
3)/(4+√
3) < (2
√
2 − 1)/(2
√
2 + 1) = tanh(∆(Mmix)/4), with the supremum attained in the
interior at D = diag(
√
2/3, 1,
√
2/3).
4. Exact attainment classification: In either pure regime with extremal off-diagonal
κ̸= 1, r(DMD) = |1 −κ|/(1 + κ) is attained at D > 0 if and only if ~M is a rank-2
two-block (1,κ)-matrix on a bipartition A⊔B and D is block-balanced (∑ i∈Ad2 iMii =∑
j∈Bd2 jMjj). Consequently, every kernel of rank at least 3—including the L-site Ising
kernel K (L) β for L ≥ 2 and β > 0—sits strictly below its orbit supremum at every
D> 0.
5. Ising fusion obstruction and exact domain-wall asymptotics: For K (L) β (β >
0), concentrating on the antipodal pair yields supD>0 r(DK (L) β D) = tanh(βL) → 1,
proving that no L-uniform spectral-gap bound can be derived from congruence-invariant
data alone. Under physical nearest-neighbour ferromagnetic weights wγ, we prove
via Z2-sector Schur complements the exact deficit law tanh(βL) −r(DγK (L) β Dγ) =
Cbc(β,L) e−2mbcγ + O(e−4mbcγ) with mopen = 1 (single domain wall), mper = 2 (two
domain walls, L≥ 3), and an explicit strictly positive factored constant Cbc(β,L).
1
AIRR.SCIENCE  ·  ARR-2026-7S1XA3PZEB9QM8FQ v2  [Mathematical Physics]  6 Dec 2026

--- Page 2 ---
Allcorealgebraic, finite-sum, andunconditionalHopf–Dobrushinspectralbuildingblocksare
machine-checked over arbitrary linearly ordered fields in standalone zero-Mathlib Lean 4.36.0
(zero sorry, zero custom axioms), paired with an AST-audited zero-float SymPy test suite
at https://github.com/lluiseriksson/congruence-rigidity-fusion-bound-v2 (tag
v1.0.1; record https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/).
Keywords: transfer kernels; diagonal congruence; Hilbert projective diameter; Birkhoff–Hopf
contraction; spectral gap; Ising model; formal verification in Lean 4.
1 Introduction
Let M ∈ Rn×n >0 (n ≥ 2) be a real symmetric matrix with strictly positive entries, and let
D = diag(d1,...,dn) be an invertible diagonal matrix with di > 0 for every i ∈{1,...,n}.
The transformation
M ↦−→DMD (1)
is a positive-diagonal congruence. It arises naturally whenever a statistical-mechanical transfer
kernelK(σ,τ) is weighted by a strictly positive site measure w(σ) > 0: the unsymmetric transfer
matrix WK with W = diag(w) is similar to the symmetric matrix W 1/2KW 1/2 = DKD with
D = diag(√w), and therefore has the same spectrum.
Congruence is fundamentally weaker than similarity. A similarity M ↦→SMS−1 preserves
the characteristic polynomial and all spectral invariants, whereas congruence preserves the
quadratic form only up to a non-isometric change of variables. This raises a sharp structural
question that directly governs volume-uniform spectral-gap estimates for weighted transfer
operators:
Which spectral and geometric invariants of an entrywise-positive symmetric kernel
survive positive-diagonal congruence, exactly how far can the subdominant spectral
ratio move along the orbit {DMD : D > 0 diagonal}, and when is its supremum
attained?
The spectral quantity. Throughout, every matrix T = DMD is real symmetric and
entrywise strictly positive. By the Perron–Frobenius theorem [10, §8.2], its spectral radius
ρ(T ) > 0 is a simple eigenvalue possessing a strictly positive eigenvector Ω ∈ Rn >0, and every
other eigenvalue λ∈σ(T ) \{ρ(T )} is real and satisfies |λ|<ρ(T ). We track the subdominant
spectral ratio
r(T ) := max
{
|λ| : λ∈σ(T ), λ̸= ρ(T )
}
ρ(T ) ∈ [0, 1). (2)
Because we explicitly allow indefinite positive matrices M (where the largest subdominant
modulus can come from the most negative eigenvalue λmin(T ) < 0), taking the maximum
modulus over σ(T ) \{ρ(T )} is essential; ordering eigenvalues algebraically does not agree with
(2) once negative eigenvalues occur.
Remark 1.1 (Notation relative to Eveson–Nussbaum). Our r(T ) coincides with the spectral
clearance q(L) of Eveson and Nussbaum [8, eq. (5)], whereas their r(L) denotes the spectral
radius ρ(T ). Likewise, in Bauer, Deutsch, and Stoer [1], our r(T ) is written |λ(A)|/π(A).
Scope and relation to companion work. This manuscript does not prove or disprove a
volume-uniform spectral gap for any specific coupled lattice spin model or lattice gauge theory,
and no claim is made for gauge theories in any dimension. Rather, in the context of companion
machine-checked studies of Z2 lattice transfer slices [4, 7, 6, 5], it isolates the exact structural
wall separating congruence-invariant arguments from weight-sensitive contraction arguments:
any proof of an L-uniform spectral gap (such as Dobrushin or Schur–Harnack contraction
2

--- Page 3 ---
inside a physical coupling window [6, 5]) must exploit properties of the site weight D that
positive-diagonal congruence can vary.
Summary of main results and organization. Section 2 records the rigid half of positive-
diagonal congruence: quadratic-form definiteness (Theorem 2.2) and cross-ratio / Hilbert
projective diameter invariance (Lemma 2.3). Section 3 gives a completely self-contained,
logarithm-free proof of the finite-dimensional Hopf–Dobrushin–Birkhoff spectral bound (The-
orem 3.2), removing the black-box import of earlier drafts and exposing the exact equality
slack (1 −ϕ)t2. Section 4 evaluates supD>0 r(DMD) exactly in both pure regimes of the
diagonal-normalized kernel ~Mij = Mij/ √ MiiMjj: the sub-diagonal regime ~Mij ≤ 1 (Theo-
rem 4.3, valid for all positive semidefinite kernels and all µ∈ (0, 1]) and the anti-correlated
super-diagonal regime ~Mij ≥ 1 (Theorem 4.4), both proved without spectral-continuity limits.
Theorem 4.5 then exhibits an explicit 3 × 3 mixed-regime matrix Mmix proving that once
~Mij crosses 1, pair optimality and Birkhoff saturation fail simultaneously. Section 5 proves
the exact if-and-only-if classification of attainment and maximizing weights in both pure
regimes (Theorem 5.1), yielding strict non-attainment whenever rank(M) ≥ 3 (Corollary 5.2).
Section 6 specializes to the L-site Ising kernel K(L) β , proving the antipodal fusion identity (Theo-
rem 6.2), the rigorous no-go corollary for congruence-invariant bounds (Theorem 6.3 and Corol-
lary 6.4), exchangeable cluster monotonicity (Proposition 6.5), and the exact open-chain and
periodic-ring domain-wall deficit asymptotics under physical ferromagnetic weights wγ (Theo-
rem 6.7). Section 7 summarizes the standalone Lean 4.36.0 formalization and zero-float symbolic
test suite (https://github.com/lluiseriksson/congruence-rigidity-fusion-bound-v2,
tag v1.0.1; archivalrecord https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/),
and Section 8 discusses prior literature and open problems.
2 The Rigid Half: Definiteness and Projective Geometry
For any matrix M ∈ Rn×n and vector x∈ Rn, write qM(x) := ∑n i,j=1 xiMijxj for the associated
quadratic form.
Lemma 2.1 (Change of variable). For every M ∈ Rn×n, every diagonal D = diag(d1,...,dn),
and every x∈ Rn,
qDMD(x) = qM(Dx), (Dx)i := dixi. (3)
Proof. Since (DMD)ij = diMijdj, substituting and reassociating yields ∑ i,j xi(diMijdj)xj =∑
i,j(dixi)Mij(djxj) = qM(Dx).
Theorem 2.2 (Definiteness rigidity). Let D = diag(d1,...,dn) satisfy di ̸= 0 for every
i ∈{1,...,n}. Then DMD is positive definite if and only if M is positive definite, and
negative definite if and only if M is negative definite.
Proof. Since di ̸= 0 for all i, the map x↦→Dx is a bijection on Rn\{0} with inverse y↦→D−1y.
By Lemma 2.1, {qDMD(x) : x̸= 0} = {qM(y) : y̸= 0}, so strict positivity (respectively, strict
negativity) on Rn \{0} is preserved in both directions.
Theorem 2.2 is the definite case of Sylvester’s law of inertia [17, 10], isolated here because its
proof uses only the quadratic form with no diagonalization or eigenvalue counting. Invertibility
of D is essential: setting k diagonal entries to zero drops the rank by at least k and destroys
definiteness.
The second rigid invariant is projective rather than quadratic. For any entrywise-positive
matrix T ∈ Rn×n >0 , define the minimum cross-ratio and Hilbert projective diameter [2, 16] by
ϕ(T ) := min
1≤i,j,k,l≤n
TikTjl
TjkTil
∈ (0, 1], ∆(T ) := max
1≤i,j,k,l≤n
log TikTjl
TjkTil
= log
( 1
ϕ(T )
)
≥ 0. (4)
3

--- Page 4 ---
Because swapping i ↔ j inverts each cross-ratio, maxi,j,k,l Tik Tjl Tjk Til = ϕ(T )−1 identically, and
ϕ(T ) ≤ 1 by taking i = j.
Lemma 2.3 (Projective invariance under positive-diagonal congruence). For every M ∈ Rn×n >0 ,
every positive diagonal D = diag(d1,...,dn) (di > 0), and all i,j,k,l∈{1,...,n},
(DMD)ik(DMD)jl
(DMD)jk(DMD)il
= MikMjl
MjkMil
. (5)
In particular, ϕ(DMD) = ϕ(M) and ∆(DMD) = ∆(M).
Proof. Expanding (DMD)ab = dadbMab, both numerator and denominator acquire the common
nonzero factor didjdkdl, which cancels identically.
3 Self-Contained Proof of the Hopf–Dobrushin–Birkhoff Bound
In finite dimensions, the classical spectral bound r(T ) ≤ tanh(∆(T )/4) [2, 9, 1, 3, 8, 16] admits
a short, completely self-contained algebraic proof via Dobrushin’s ergodicity coefficient on the
Perron-similar stochastic matrix. Beyond removing any external black-box import, the proof
isolates an explicit quadratic slack (1 −ϕ)t2 that yields the complete attainment classification
of Section 5.
Lemma 3.1 (Master Hopf–Dobrushin inequality). Let A,B,ϕ ∈ R satisfy 0 ≤B ≤A≤ 1,
0 <ϕ≤ 1, and
B(1 −A) ≥ϕA(1 −B). (6)
Set S := A−B ∈ [0, 1] and t := A + B− 1 ∈ [−1, 1]. Then
(1 −S)2 −ϕ(1 + S)2 = (1 −ϕ)t2 + 4 ( B(1 −A) −ϕA(1 −B) ) ≥ (1 −ϕ)t2 ≥ 0. (7)
Consequently,
S ≤ 1 −√ϕ 1 + √ϕ. (8)
Moreover, if ϕ< 1, equality holds in (8) if and only if A + B = 1 (i.e., t = 0) and B(1 −A) =
ϕA(1 −B).
Proof. Because A = (1 + S + t)/2 and B = (1 −S + t)/2, direct expansion gives the exact
identities
4A(1 −B) = (1 + S + t)(1 + S−t) = (1 + S)2 −t2,
4B(1 −A) = (1 −S + t)(1 −S−t) = (1 −S)2 −t2.
Subtracting ϕ times the first identity from the second yields (7) immediately. Since 0 <ϕ≤ 1,
both terms on the right-hand side of (7) are nonnegative, so (1 −S)2 ≥ϕ(1 + S)2. Because
1 −S ≥ 0 and √ϕ(1 + S) > 0, taking square roots gives 1 −S ≥√ϕ(1 + S), which rearranges
to (8). When ϕ< 1, equality in (8) holds if and only if the left-hand side of (7) vanishes, which
forces (1 −ϕ)t2 = 0 (hence t = 0) and B(1 −A) = ϕA(1 −B).
Theorem 3.2 (Self-contained Hopf–Dobrushin–Birkhoff spectral bound). Let T ∈ Rn×n >0 (n≥
2) be an entrywise-positive matrix (not necessarily symmetric) with Perron root ρ = ρ(T ) > 0
and strictly positive right Perron eigenvector Ω ∈ Rn >0 (T Ω = ρΩ). Define the row-stochastic
matrix Pij := TijΩj/(ρΩi) and its Dobrushin ergodicity coefficient
τ1(P ) := max 1≤i,j≤n
1
2
n∑
k=1
|Pik −Pjk|. (9)
4

--- Page 5 ---
Then
r(T ) ≤τ1(P ) ≤ 1 −
√
ϕ(T )
1 +
√
ϕ(T ) = tanh
(∆(T )
4
)
. (10)
Proof. First, P = ρ−1 diag(Ω)−1T diag(Ω) is similar to ρ−1T, so σ(P ) = ρ−1σ(T ), r(T ) =
max{|ζ| : ζ ∈σ(P ), ζ ̸= 1}, and Pij > 0 with ∑n k=1 Pik = 1 for every i. Moreover, ϕ(P ) = ϕ(T )
because (PikPjl)/(PjkPil) = (TikTjl)/(TjkTil) identically.
Second, to prove τ1(P ) ≤ (1 −√ϕ)/(1 + √ϕ) where ϕ := ϕ(T ), fix any rows i,j ∈{1,...,n}
and partition {1,...,n} = K+ ⊔K− by K+ := {k : Pik ≥Pjk} and K− := {k : Pik <Pjk}. Set
A :=
∑
k∈K+
Pik, B :=
∑
k∈K+
Pjk.
Then ∑ l∈K−Pil = 1 −A, ∑ l∈K−Pjl = 1 −B, 0 ≤B ≤A≤ 1, and
Sij := 1 2 n∑ k=1 |Pik −Pjk| = ∑ k∈K+ (Pik −Pjk) = ∑ l∈K− (Pjl −Pil) = A−B. (11)
For every k∈K+ and l∈K−, the definition of ϕ = ϕ(P ) gives PjkPil ≥ϕPikPjl. Summing
over all (k,l) ∈ K+ ×K− yields B(1 −A) ≥ ϕA(1 −B). Applying Lemma 3.1 gives Sij ≤
(1 −√ϕ)/(1 + √ϕ) for all i,j, and taking the maximum over i,j gives the middle inequality in
(10).
Third, to prove r(T ) ≤τ1(P ), let Pv = ζv with ζ ∈σ(P ) \{1} and v ∈ Cn \{0}. Since
P 1 = 1 and ζ ̸= 1, v is non-constant, so its diameter δ(v) := maxi,j |vi −vj| is strictly
positive (when T is symmetric, ζ ∈ R and v may be chosen in Rn \{0}, so δ(v) = osc(v) :=
maxivi − minivi). Choose i,j attaining δ(v). If Sij = 0, then rows i and j coincide, so
ζ(vi −vj) = (Pv)i − (Pv)j = 0, giving ζ = 0 ≤τ1(P ). If Sij > 0, define probability weights
pk := (Pik −Pjk)/Sij on K+ and ql := (Pjl −Pil)/Sij on K−. Then
|ζ|δ(v) = |(Pv)i−(Pv)j| = Sij
⏐⏐⏐ ∑
k∈K+
pkvk−
∑
l∈K−
qlvl
⏐⏐⏐ = Sij ⏐⏐⏐ ∑
k∈K+,l∈K−
pkql(vk−vl)
⏐⏐⏐≤Sij δ(v),
(12)
and dividing by δ(v) > 0 yields |ζ|≤Sij ≤τ1(P ). Finally, with u := ϕ−1/4 = e∆(T )/4,
tanh
(∆(T )
4
)
= u−u−1
u + u−1 = u2 − 1 u2 + 1 = ϕ−1/2 − 1 ϕ−1/2 + 1 = 1 − √ ϕ(T ) 1 + √ ϕ(T ),
completing the proof of (10).
Remark 3.3 (Sharpness of Theorem 3.2 at every diameter). For any δ > 0, setting µ =
e−δ/2 ∈ (0, 1) and M = ( 1 µ µ 1 ) gives ϕ(M) = µ2, ∆(M) = δ, and eigenvalues 1 ±µ, so
r(M) = (1 −µ)/(1 + µ) = tanh(δ/4) at D = I. Thus no bound depending on ∆(T ) alone can
improve (10) uniformly across positive-diagonal orbits. Along the orbit D = diag(1,d), however,
∆(DMD) ≡δ remains constant while r(DMD) drops strictly below tanh(δ/4) whenever d̸= 1
(Figure 2(b)). This explains why sharper bounds such as Bauer–Deutsch–Stoer [1] must depend
on the Perron eigenvector Ω, which congruence moves.
4 ExactOrbitSupremainPureRegimesandtheMixed-Regime
Gap
Given any symmetric M ∈ Rn×n >0 (n≥ 2), the diagonal matrix D0 := diag(M−1/2 11 ,...,M−1/2 nn )
is strictly positive, so the diagonal-normalized kernel
~M := D0MD0, ~Mij = Mij√ MiiMjj > 0, ~Mii = 1, (13)
5

--- Page 6 ---
generates the exact same positive-diagonal congruence orbit: {DMD : D> 0 diag} = {D~MD :
D> 0 diag}. In particular, no unit-diagonal hypothesis is needed on M itself.
To build lower bounds that remain strictly inside the positive-diagonal orbit (without
invoking spectral continuity or passing to the singular boundary dk = 0), we use an explicit
finite-ε concentration diagonal.
Proposition 4.1 (Orbit-preserving two-site concentration). Fix distinct indices p ̸= q in
{1,...,n} and ε ∈ (0, 1], and let Dε := diag(d1,...,dn) with dp = dq = 1 and dk = ε for
k /∈{p,q}. Then Dε is strictly positive, and for every matrix A∈ Rn×n,
(DεADε)pp = App, (DεADε)qq = Aqq, (DεADε)pq = Apq, (DεADε)qp = Aqp, (14)
while |(DεADε)ij| ≤ ε|Aij| whenever i /∈ {p,q} or j /∈ {p,q}, and |(DεADε)ij| = ε2|Aij|
whenever i,j /∈{p,q}.
Proof. Immediate from (DεADε)ij = didjAij, dp = dq = 1, and dk = ε∈ (0, 1] off {p,q}.
4.1 Sub-diagonal regime (~Mij ≤ 1, including all positive semidefinite kernels)
Every positive semidefinite matrix M ∈ Rn×n >0 satisfies M 2 ij ≤MiiMjj by the 2 × 2 principal-
minor inequality, hence ~Mij ≤ 1 automatically; the class ~Mij ≤ 1 is strictly larger and includes
indefinite correlation matrices as well.
Lemma 4.2 (Diameter in the sub-diagonal regime). Let M ∈ Rn×n >0 (n≥ 2) be symmetric with
~Mij ≤ 1 for all i,j, and let µ := mini̸=j ~Mij ∈ (0, 1]. Then ϕ(M) = µ2 and ∆(M) = 2 log(1/µ).
Proof. By Lemma 2.3, ϕ(M) = ϕ( ~M). For all i,j,k,l, ~Mik, ~Mjl ≥ µ and ~Mjk, ~Mil ≤ 1, so
( ~Mik~Mjl)/( ~Mjk~Mil) ≥µ2. Choosing i = l = p and j = k = q on a pair {p,q} attaining ~Mpq = µ
gives ( ~Mpq~Mqp)/( ~Mqq~Mpp) = µ2. (Attainment of µ = mini̸=j ~Mij is necessary: M = Jn satisfies
~Mij ≥ 1 2 yet has ϕ(Jn) = 1, ∆(Jn) = 0.)
Theorem 4.3 (Exact orbit supremum in the sub-diagonal regime). Let M ∈ Rn×n >0 (n≥ 2) be
symmetric with ~Mij ≤ 1 for all i,j, and set µ := mini̸=j ~Mij ∈ (0, 1]. Then
sup
D>0 diag
r(DMD) = 1 −µ 1 + µ. (15)
Proof. Upper bound. For any positive diagonal D, Lemmas 2.3 and 4.2 give ϕ(DMD) =
ϕ(M) = µ2, so Theorem 3.2 yields r(DMD) ≤ (1 −µ)/(1 + µ).
Lower bound (limit-free). Passing to ~M = D0MD0 leaves the orbit unchanged. Fix p̸= q
with ~Mpq = µ, let Dε be as in Proposition 4.1 for ε∈ (0, 1], and put Tε := Dε~MDε. Then Tε
is symmetric, entrywise positive, and its {p,q}-block is
( 1 µ
µ 1
)
. Let ρε = λ1(Tε) and Ω ∈ Rn >0
be its Perron eigenpair. By the variational characterization of the second largest eigenvalue
λ2(Tε) of a real symmetric matrix [10, §4.2],
λ2(Tε) = max
{⟨x,Tεx⟩
∥x∥2 : x⊥ Ω, x̸= 0
}
.
Choose the two-supported fluctuation witness x := Ωqep − Ωpeq. Because Ω > 0, we have
∥x∥2 = Ω2 q + Ω2 p > 0, and ⟨Ω,x⟩ = ΩpΩq − ΩqΩp = 0 identically. Evaluating the quadratic form
on the preserved {p,q}-block yields the exact identity
⟨x,Tεx⟩ = Ω2 q + Ω2 p − 2µ ΩpΩq = (1 −µ)(Ω2 q + Ω2 p) + µ(Ωp − Ωq)2 ≥ (1 −µ)∥x∥2. (16)
6

--- Page 7 ---
Hence λ2(Tε) ≥ 1 −µ≥ 0 for every µ∈ (0, 1] (including the boundary µ = 1, where 1 −µ = 0
and |λ2(Tε)|≥ 0), so the subdominant modulus is at least 1 −µ.
For the denominator, every row sum of Tε is bounded above by 1 + µ + nε: rows p
and q each contribute 1 + µ from {p,q} and at most ε from each of the remaining n− 2
entries (total ≤ 1 + µ + (n− 2)ε≤ 1 + µ + nε), while rows outside {p,q} contribute at most
2ε + (n− 2)ε2 ≤ nε < 1 + µ + nε. Evaluating (TεΩ)i∗ = ρεΩi∗ at i∗ ∈ arg maxi Ωi gives
ρε ≤ maxi
∑
j(Tε)ij ≤ 1 + µ + nε. Consequently,
r(Tε) ≥ 1 −µ 1 + µ + nε for every ε∈ (0, 1]. (17)
For any t < (1 −µ)/(1 + µ), the right-hand side of (17) exceeds t at ε = 1 whenever t ≤ 0
(note that if µ = 1, then t < 0 = (1 −µ)/(1 + µ + n)), and at any ε∈ (0, min{1, ((1 −µ) −
t(1 + µ))/(2tn)}] whenever t> 0. Because DεD0 is strictly positive, the orbit supremum is at
least (1 −µ)/(1 + µ).
4.2 Super-diagonal regime (~Mij ≥ 1, anti-correlated indefinite kernels)
When every off-diagonal normalized entry satisfies ~Mij ≥ 1 with αmax := maxi̸=j ~Mij > 1,
the matrix M is necessarily indefinite (its 2 × 2 principal minor on an attaining pair has
determinant 1 −α2 max < 0), and the extremal subdominant eigenvalue is negative. Remarkably,
the Birkhoff bound is again exact on the orbit and admits a limit-free finite-ε proof.
Theorem 4.4 (Exact orbit supremum in the super-diagonal regime). Let M ∈ Rn×n >0 (n≥ 2)
be symmetric with ~Mij ≥ 1 for all i,j, and set α := maxi̸=j ~Mij ≥ 1. Then ϕ(M) = α−2,
∆(M) = 2 log α, and
sup
D>0 diag
r(DMD) = α− 1 α + 1. (18)
Proof. If α = 1, then ~M = Jn has rank 1, so r(DMD) = 0 = (α− 1)/(α + 1) for all D > 0.
Assume α> 1.
Upper bound. Since 1 ≤ ~Mab ≤αforalla,b, everycross-ratiosatisfies ( ~Mik~Mjl)/( ~Mjk~Mil) ≥
1/α2, with equality at i = k = p, j = l = q for a pair {p,q} attaining ~Mpq = α. Thus
ϕ(DMD) = ϕ( ~M) = α−2 by Lemma 2.3, and Theorem 3.2 gives r(DMD) ≤ (1 −α−1)/(1 +
α−1) = (α− 1)/(α + 1).
Lower bound (limit-free). Fix p̸= q with ~Mpq = α, set Tε := Dε~MDε for 0 <ε≤ 1 nα (note 1
nα < 1 2 < 1), and let (ρε, Ω) be its Perron eigenpair (Ω > 0). Testing ep + eq in the Rayleigh
quotient gives
ρε ≥⟨ep + eq,Tε(ep + eq)⟩ ∥ep + eq∥2 = 1 + 2α + 1 2 = 1 + α,
while the maximum row sum gives ρε ≤ 1 + α + (n− 2)αε ≤ 1 + α + nαε. If n = 2, then
Tε = ( 1 α α 1 ) already has eigenvalues 1 ±α and r(Tε) = (α− 1)/(α + 1). For n ≥ 3, set
Mout := maxk/∈{p,q} Ωk and let k∗ /∈{p,q} attain Mout.
(
1 + α−ε2(n− 2)α ) Mout ≤εα(Ωp + Ωq),
obtained from the k∗-th eigenvector equation
(1+α)Mout ≤ρεΩk∗ = ε( ~Mk∗pΩp+ ~Mk∗qΩq)+ε2 ∑
j/∈{p,q}
~Mk∗jΩj ≤εα(Ωp+Ωq)+ε2(n−2)αMout.
Since ε≤ 1 nα implies ε2(n− 2)α≤ n−2 n2α < 1, we have 1 + α−ε2(n− 2)α>α, and dividing by
α> 0 yields
Mout ≤ε(Ωp + Ωq). (19)
7

--- Page 8 ---
Now subtract the q-th eigenvector equation from the p-th eigenvector equation of TεΩ = ρεΩ.
Because (Tε)pp = (Tε)qq = 1 and (Tε)pq = (Tε)qp = α, we obtain the exact Perron-row difference
identity
(ρε − 1 + α)(Ωp − Ωq) = ε
∑
k/∈{p,q}
( ~Mpk − ~Mqk)Ωk. (20)
Because ρε − 1 + α≥ 2α and |~Mpk − ~Mqk|≤α− 1 <α, combining (19) and (20) yields
2α|Ωp − Ωq|≤ε(n− 2)αMout ≤ε2(n− 2)α(Ωp + Ωq) =⇒ |Ωp − Ωq|≤ n− 2 2 ε2(Ωp + Ωq).
Squaring and applying (Ωp + Ωq)2 ≤ 2(Ω2 p + Ω2 q) gives (Ωp − Ωq)2 ≤ 1 2 (n− 2)2ε4(Ω2 p + Ω2 q).
Evaluating the same fluctuation witness x = Ωqep− Ωpeq ⊥ Ω using the algebraic expansion of
(16) with µ replaced by α gives
λmin(Tε) ≤⟨x,Tεx⟩ ∥x∥2 = (1 −α) + α(Ωp − Ωq)2 Ω2p + Ω2q ≤ (1 −α) + α(n− 2)2 2 ε4.
Hence −λmin(Tε) ≥ (α− 1) − 1 2 α(n− 2)2ε4, and dividing by ρε ≤ 1 + α + nαε gives, for every
0 <ε≤ 1 nα,
r(Tε) ≥|λmin(Tε)| ρε ≥ (α− 1) − 1 2 α(n− 2)2ε4 1 + α + nαε . (21)
As ε ↓ 0 the right-hand side approaches (α− 1)/(α + 1) monotonically from below for ε
sufficiently small (an explicit rational ε ∈ (0, 1 nα] beats any t < (α− 1)/(α + 1)), proving
(18).
4.3 The mixed regime: simultaneous failure of pair optimality and Birkhoff
saturation
Theorems 4.3 and 4.4 evaluate supD>0 r(DMD) whenever ~Mij lies wholly on one side of
1: in both pure regimes, supD>0 r(DMD) equals both the best 2 × 2 principal-minor ratio
maxp̸=qr( ~M{p,q}) and the Birkhoff bound tanh(∆(M)/4). It is natural to ask whether this
coincidence persists for arbitrary symmetric M ∈ Rn×n >0 . The answer is no: once ~Mij takes
values both below and above 1, a three-index cross-ratio can strictly dominate all 2×2 principal
minors, breaking both equalities at once.
Theorem 4.5 (Mixed-regime strict gap and interior maximizer). Consider the symmetric
entrywise-positive 3 × 3 matrix
Mmix :=

 1 2 1/2 2 1 2
1/2 2 1

. (22)
Then:
(i) Every 2 × 2 principal submatrix of Mmix has subdominant ratio 1/3.
(ii) Its minimum cross-ratio is ϕ(Mmix) = 1/8, giving the Birkhoff bound tanh(∆(Mmix)/4) =
(2
√
2 − 1)/(2
√
2 + 1) = (9 − 4
√
2)/7 ≈ 0.477592.
(iii) The exact positive-diagonal congruence supremum is
sup
D>0 diag
r(DMmixD) = 4 −
√
3
4 +
√
3 = 19 − 8
√
3
13 ≈ 0.395661, (23)
attained in the interior of the orbit at D = diag(
√
2/3, 1,
√
2/3) (and its positive scalar
multiples).
8

--- Page 9 ---
In particular,
max
p̸=q
r
(
(Mmix){p,q}
)
= 1 3 < sup D>0 diag r(DMmixD) = 4 −
√
3
4 +
√
3 < 2
√
2 − 1
2
√
2 + 1 = tanh
(∆(Mmix)
4
)
.
(24)
Proof. Part (i) is immediate: the three 2 × 2 principal minors are ( 1 2 2 1 ) (twice) and ( 1 1/2 1/2 1 ) ,
each of ratio |1 − 2|/(1 + 2) = (1 − 1/2)/(1 + 1/2) = 1/3. For part (ii), checking all 34 =
81 quadruples shows that the minimum cross-ratio is attained at (i,j,k,l) = (1, 2, 3, 2):
(M13M22)/(M23M12) = ( 1 2 · 1)/(2 · 2) = 1/8, whence (1 − √ 1/8)/(1 + √ 1/8) = (2 √ 2 −
1)/(2
√
2 + 1).
For part (iii), by scale invariance r(cT ) = r(T ) we may normalize D = diag(a, 1,b) with
a,b> 0, and put T (a,b) := DMmixD and s := a2 + b2 > 0. Decompose T (a,b) identically as
T (a,b) =


3
4 a2 2a 3 4 ab
2a 1 2b
3
4 ab 2b 3 4 b2


/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
S(a,b)
+ 1 4

 a 0
−b

 ( a 0 −b )
/bracehtipupleft /bracehtipdownright/bracehtipdownleft /bracehtipupright
P (a,b)⪰0
. (25)
Here P (a,b) is rank-1 positive semidefinite with eigenvalues {s/4, 0, 0}. Meanwhile, in the
orthonormal basis u = (a, 0,b)⊤/√s, e2 = (0, 1, 0)⊤, v = (b, 0,−a)⊤/√s, the matrix S(a,b)
satisfies S(a,b)v = 0 and acts on span{u,e2} as the 2 × 2 block
BS(s) :=
( 3
4 s 2√s
2√s 1
)
, tr(BS) = 3 4 s + 1, det(BS) = − 13 4 s< 0.
Hence the eigenvalues of S(a,b) in descending order are λ+(s) > 0 = λ2(S) >λ−(s), where
λ±(s) = 1 2

3
4s + 1 ±
√(3
4s + 1
)2
+ 13s

.
Order the eigenvalues of T (a,b) as λ1(T ) > λ2(T ) ≥ λ3(T ). Since P (a,b) ⪰ 0 with
∥P (a,b)∥op = s/4, Weyl’s monotonicity inequalities [10, §4.3] give
λ1(T ) ≥λ+(s) > 3 4s, 0 = λ2(S) ≤λ2(T ) ≤λ2(S) + s 4 = s 4, λ3(T ) ≥λ−(s).
(Note that det T (a,b) = − 13 4 a2b2 < 0 and λ1(T ) >λ2(T ) ≥ 0 imply λ3(T ) < 0.) Therefore:
|λ2(T )|
λ1(T ) ≤ s/4 3s/4 = 1 3 < 4 −
√
3
4 +
√
3, (26)
|λ3(T )|
λ1(T ) = −λ3(T ) λ1(T ) ≤−λ−(s) λ+(s) =
√
1 + 13s ( 3 4 s+1)2 − 1 √
1 + 13s ( 3 4 s+1)2 + 1 . (27)
By the identity ( 3 4 s + 1)2 − 3s = ( 3 4 s− 1)2 ≥ 0, we have s ( 3 4 s+1)2 ≤ 1 3 for all s > 0, whence
1 + 13s ( 3 4 s+1)2 ≤ 1 + 13 3 = 16 3 and
r(T (a,b)) = max
(|λ2(T )|
λ1(T ) , |λ3(T )| λ1(T ) ) ≤ 4/ √ 3 − 1 4/ √ 3 + 1 = 4 − √ 3 4 + √ 3.
At a = b =
√
2/3 we have s = 4/3, and w =
√
2/3(1, 0,−1)⊤ ∈ ker S(a,b), so S and P
commute and share an eigenbasis; the exact eigenvalues of T (
√
2/3,
√
2/3) are 1 + 4/
√
3,
9

--- Page 10 ---
0.5 1.0 1.5 2.0
a = d1=d2
0.25
0.50
0.75
1.00
1.25
1.50
1.75
2.00b = d3=d2
(
q
2=3 ;
q
2=3 )
r = 0:3957
(a) Interior maximizer on Mmix (white: r = 1=3)
10−1 100 101
Symmetric weight t = d1=d2 = d3=d2
0.1
0.2
0.3
0.4
0.5Spectral ratio r
(b) Three-way strict separation (Theorem 4.5)
r(DtMmixDt) (exact)
Weyl bound ¡¸ ¡ (S)=¸ + (S)
Birkhoff tanh(¢=4) = 0:4776
Exact sup r = (4 ¡
p
3 )=(4 +
p
3 ) ¼ 0:3957
Pairwise max = 1=3 ¼ 0:33330.20
0.23
0.26
0.29
0.32
0.35
0.38
r(DMmixD)
Figure 1: Mixed-regime breakdown of both pair optimality and Birkhoff saturation for Mmix
(Theorem 4.5). (a) Contour map of r(DMmixD) for D = diag(a, 1,b); the dashed white curve
marks the pairwise maximum 1/3, strictly exceeded throughout a large interior region peaking
at (a,b) = (
√
2/3,
√
2/3). (b) Symmetric slice a = b = t (so s = a2 + b2 = 2t2), showing
exact tangency of the Weyl upper bound −λ−(S)/λ+(S) at t =
√
2/3 and the strict gap below
tanh(∆(Mmix)/4) ≈ 0.4776.
1/3, and 1 − 4/
√
3, attaining r = (4 −
√
3)/(4 +
√
3). Finally, the strict inequalities in (24)
follow from the exact rational bounds 1 3 < 39 100 < 4−
√
3
4+
√
3 < 2 5 < 47 100 < 2
√
2−1
2
√
2+1 (since 3 < ( 244 139 )2,
( 12 7 )2 < 3, and ( 147 53 )2 < 8).
Figure 1 illustrates the contour landscape of r(DMmixD) and the exact three-way separation
(24).
5 Exact Classification of Attainment and Maximizers
In both pure regimes (Theorems 4.3 and 4.4), we can now classify all matrices M and all
positive diagonal weights D> 0 that attain the orbit supremum for arbitrary n≥ 2.
Theorem 5.1 (Exact classification of attainment and maximizers). Let M ∈ Rn×n >0 (n≥ 2) be
symmetric, and suppose ~M lies in a non-trivial pure regime: either
• (sub-diagonal) ~Mij ≤ 1 for all i,j with κ := mini̸=j ~Mij ∈ (0, 1), or
• (super-diagonal) ~Mij ≥ 1 for all i,j with κ := maxi̸=j ~Mij ∈ (1,∞).
Then a strictly positive diagonal matrix D = diag(d1,...,dn) attains the orbit supremum
r(DMD) = |1 −κ| 1 + κ (28)
if and only if both of the following conditions hold:
(i) (Rank-2 two-block structure) There exists a partition {1,...,n} = A⊔B into two
nonempty subsets A,B such that
~Mij =
{
1 if (i,j) ∈ (A×A) ∪ (B×B),
κ if (i,j) ∈ (A×B) ∪ (B×A); (29)
(ii) (Block balance) The diagonal weights satisfy
∑
i∈A
d2 iMii = ∑
j∈B
d2 jMjj. (30)
10

--- Page 11 ---
Proof. Replacing di by ˜di := di √Mii > 0 replaces DMD by ~D~M ~D with ˜d2 i = d2 iMii, so without
loss of generality M = ~M (Mii = 1) and T = DMD. Put µ := min(κ,κ−1) ∈ (0, 1), so that
ϕ(M) = µ2 < 1 and |1 −κ|/(1 + κ) = (1 −µ)/(1 + µ) > 0.
Sufficiency. Suppose (i) and (ii) hold, and set WA := ∑ i∈Ad2 i and WB := ∑ j∈Bd2 j.
Define unit vectors uA,uB ∈ Rn supported on A and B by (uA)i = di/√WA (i ∈ A) and
(uB)j = dj/√WB (j ∈ B). Then T = DMD maps span{uA,uB}⊥ to 0 and acts on the
orthonormal basis {uA,uB} as the 2 × 2 matrix
H :=
(
WA κ√WAWB
κ√WAWB WB
)
.
Under block balance WA = WB =: W, the eigenvalues of H are W (1 + κ) and W (1 −κ) (while
all other eigenvalues of T are 0), giving r(T ) = |1 −κ|/(1 + κ).
Necessity. Suppose r(T ) = (1 −µ)/(1 + µ) at some D > 0. Let (ρ, Ω) be the Perron
eigenpair of T (Ω > 0), let Pab = TabΩb/(ρΩa) be its Perron-similar stochastic matrix, and let
Tu = λu with u∈ Rn \{0}, u⊥ Ω, and |λ|/ρ = (1 −µ)/(1 + µ). Put va := ua/Ωa ∈ R; then
Pv = (λ/ρ)v, and osc(v) = vmax −vmin > 0. Choose i∈ arg max v and j ∈ arg min v. Because
every inequality in the chain (12) and Lemma 3.1 must hold with equality:
(a) Sij = (1 −µ)/(1 + µ) > 0, so both K+ = {k : Pik ≥Pjk} and K− = {l : Pil <Pjl} are
nonempty.
(b) By Lemma 3.1 (since ϕ = µ2 < 1), we have A + B = 1 (so 1 −A = B and 1 −B = A)
and B(1 −A) = µ2A(1 −B).
(c) Because B(1 −A) −µ2A(1 −B) = ∑ k∈K+ ∑ l∈K−(PjkPil −µ2PikPjl) = 0 with every
summand nonnegative, we have (MjkMil)/(MikMjl) = (PjkPil)/(PikPjl) = µ2 for every
k∈K+ and l∈K−.
Now treat the two pure regimes in parallel:
• Sub-diagonal (κ = µ < 1, all Mab ∈ [µ, 1]): Equality MjkMil/(MikMjl) = µ2 forces
Mik = Mjl = 1 and Mjk = Mil = µ for all k ∈K+,l ∈K−. Put γ := (diΩj)/(djΩi) > 0.
Then for every k∈K+ and l∈K−,
Pik
Pjk
= Mik
Mjk
γ = γ µ, Pjl Pil = Mjl Mil γ−1 = 1 µγ.
Summing over k ∈ K+ gives A = (γ/µ)B, while summing over l ∈ K− gives 1 −B =
(1/(µγ))(1 −A). Substituting 1 −A = B and 1 −B = A yields B = µγ−1A = µγA. Since
A> 0 and µ> 0, this forces γ2 = 1, hence γ = 1. Therefore Pik/Pjk = µ−1 > 1 strictly for
every k∈K+, and Pjl/Pil = µ−1 > 1 strictly for every l∈K−. Thus every weight pk > 0
on K+ and ql > 0 on K− in (12) is strictly positive! Equality in (12) therefore forces vk−vl
to have the same maximal value ±(vmax −vmin) for every (k,l) ∈K+ ×K−. Since i∈K+
(as Mii = 1 and Mil = µ < 1 for l ∈ K−) has vi = vmax and j ∈ K− has vj = vmin, we
conclude vk = vmax for every k∈K+ and vl = vmin for every l∈K−. Repeating step (c)
for every pair (i′,j′) ∈K+ ×K− proves Mi′k = 1, Mj′l = 1, and Mi′l = µ for all i′,k∈K+
and j′,l∈K−. This establishes (29) with A = K+ and B = K−.
• Super-diagonal (κ = µ−1 > 1, all Mab ∈ [1,κ]): Equality MjkMil/(MikMjl) = κ−2
forces Mjk = Mil = 1 and Mik = Mjl = κ for all k ∈ K+,l ∈ K−. With the same
γ := (diΩj)/(djΩi) > 0, we obtain Pik/Pjk = κγ on K+ and Pjl/Pil = κγ−1 on K−, so
A + B = 1 again forces γ = 1 and strict positivity Pik > Pjk (k ∈ K+) and Pjl > Pil
(l ∈K−). Here Mii = 1 implies i∈K− and Mjj = 1 implies j ∈K+, so equality in (12)
forces vl = vmax on all of K− and vk = vmin on all of K+ (corresponding to the negative
eigenvalue λ/ρ = −(1 −µ)/(1 + µ)). Repeating step (c) for every (i′,j′) ∈ K−×K+
establishes (29) with A = K− and B = K+.
Finally, with (29) established, T has the exact 2 × 2 nonzero spectrum of H above, whose
eigenvalues are 1 2 (WA + WB ± √ (WA + WB)2 − 4(1 −κ2)WAWB). A direct calculation shows
11

--- Page 12 ---
that |1 −κ|/(1 + κ) is attained if and only if (WA + WB)2 = 4WAWB, i.e., (WA −WB)2 = 0,
proving (30).
Corollary 5.2 (Strict non-attainment for non-degenerate kernels). Under the hypotheses
of Theorem 5.1, if rank(M) ≥ 3 (in particular, if M is positive definite with n ≥ 3, or if
M = K(L) β with L≥ 2 and β > 0), then
r(DMD) < |1 −κ| 1 + κ strictly for every positive diagonal D> 0. (31)
Proof. Any matrix satisfying (29) has at most two distinct rows and therefore has rank at
most 2.
Note that Theorem 5.1 also shows that attainment does occur for n ≥ 3 on degenerate
rank-2 matrices (e.g., M =
( 1 1 µ
1 1 µ
µ µ 1
)
at D = diag(1/
√
2, 1/
√
2, 1)), while explaining rigorously
why every full-rank kernel of size n ≥ 3 approaches its supremum only asymptotically as
weights concentrate onto an extremal pair.
6 The Ising Fusion Bound, No-Go Wall, and Exact Domain-
Wall Asymptotics
We now specialize to the transfer kernel of L≥ 1 decoupled Ising bonds at coupling β ∈ R.
For σ,τ ∈{0, 1}L, let s(σj,τj) := +1 if σj = τj and −1 otherwise, and define
K(L) β (σ,τ) := exp

β
L∑
j=1
s(σj,τj)

. (32)
Write σ+ := (0,..., 0) and σ− := (1,..., 1) for the two antipodal ferromagnetic configurations,
and let B(a) :=
(
ea e−a
e−a ea
)
be the single-bond transfer matrix at coupling a∈ R.
Lemma 6.1 (Single Ising bond). For every a∈ R, B(a) has eigenvectors (1, 1)⊤ and (1,−1)⊤
with eigenvalues 2 cosh a and 2 sinh a. Its subdominant spectral ratio is r(B(a)) = | tanh a|; in
particular, r(B(a)) = tanh a for a≥ 0.
Proof. Direct multiplication gives B(a)(1, 1)⊤ = (ea + e−a)(1, 1)⊤ and B(a)(1,−1)⊤ = (ea −
e−a)(1,−1)⊤. Since 2 cosh a > |2 sinh a| ≥ 0, the Perron root is 2 cosh a and r(B(a)) =
|2 sinh a|/(2 cosh a) = | tanh a|.
Theorem 6.2 (Antipodal fusion identity). For every β ∈ R and every L≥ 1, the 2×2 principal
submatrix of K(L) β on the antipodal pair {σ+,σ−} equals a single Ising bond of coupling βL:

K(L) β (σ+,σ+) K(L) β (σ+,σ−)
K(L) β (σ−,σ+) K(L) β (σ−,σ−)

 = B(βL). (33)
Consequently, for β ≥ 0, this principal block has subdominant ratio tanh(βL) (and | tanh(βL)|
for β < 0).
Proof. The configuration σ+ agrees with itself at all L sites, so ∑L j=1 s((σ+)j, (σ+)j) = +L
and K(L) β (σ+,σ+) = eβL; identically K(L) β (σ−,σ−) = eβL. Conversely, σ+ and σ− disagree
at all L sites, giving ∑L j=1 s((σ+)j, (σ−)j) = −L and K(L) β (σ+,σ−) = K(L) β (σ−,σ+) = e−βL.
Comparing with B(βL) and applying Lemma 6.1 yields the claim.
12

--- Page 13 ---
Normalizing K(L) β to unit diagonal gives ~K(L) β (σ,τ) = e−βLK(L) β (σ,τ) = e−2βh(σ,τ), where
h(σ,τ) ∈{0,...,L} is the Hamming distance. For β > 0, we have ~K(L) β = ~K(1) ⊗L β ≻ 0 (hence
~K(L) β (σ,τ) ≤ 1 and rank K(L) β = 2L), with unique minimum off-diagonal entry µ = e−2βL
attained on antipodal pairs (in particular {σ+,σ−}). Theorems 4.3 and Corollary 5.2 therefore
give the exact orbit supremum and strict non-attainment simultaneously:
Theorem 6.3 (Fusion bound and obstruction to volume-uniformity). For every β > 0 and
every L≥ 1,
sup
D>0 diag
r
(
DK(L) β D ) = 1 −e−2βL 1 + e−2βL = tanh(βL), (34)
with r(DK(L) β D) < tanh(βL) strictly for every D > 0 whenever L≥ 2. Moreover, for every
β > 0 and every ρ < 1, there exist an explicit L ≥ 1 and a strictly positive concentration
diagonal Dε (Proposition 4.1 on {σ+,σ−}) such that
r
(
DεK(L) β Dε ) ≥ 1 −e−2βL 1 + e−2βL + 2Lε >ρ. (35)
Proof. Equation (34) and strict non-attainment for L≥ 2 follow directly from Theorem 4.3
and Corollary 5.2 applied to ~K(L) β . Since tanh(βL) = 1 − 2/(e2βL + 1) → 1 as L→∞ for fixed
β > 0, choose L with tanh(βL) >ρ; then (17) with n = 2L and µ = e−2βL produces an explicit
ε∈ (0, 1] satisfying (35).
Corollary 6.4 (No-go wall for congruence-invariant gap bounds). Fix β > 0. Let Φ be any
real-valued functional on symmetric positive matrices that is invariant under positive-diagonal
congruence (Φ(DMD) = Φ(M) for all D> 0 diagonal). If Φ satisfies an L-independent upper
bound Φ(K(L) β ) ≤ρ< 1 for all L≥ 1, then Φ cannot satisfy r(T ) ≤ Φ(T ) across all L≥ 1 and
all T in the positive-diagonal orbit of K(L) β . Equivalently, any proof of an L-uniform bound
r(DLK(L) β DL) ≤ρ< 1 along a restricted physical family of site weights {DL}L≥1 must depend
on a congruence-variant property of DL.
Proof. By Theorem 6.3, for any ρ< 1 there exist L≥ 1 and Dε > 0 with r(DεK(L) β Dε) >ρ≥
Φ(K(L) β ) = Φ(DεK(L) β Dε).
Figure 2 displays both the fusion wall tanh(βL) → 1 and the invariance of ∆(DMD) versus
the variation of r(DMD) along a 2 × 2 congruence orbit.
To see intuitively why concentration onto a pair maximizes r in the sub-diagonal regime,
consider uniform concentration onto an exchangeable cluster of m ≥ 2 equally correlated
configurations:
Proposition 6.5 (Exchangeable cluster monotonicity). For 0 < µ < 1 and m ≥ 2, the
exchangeable matrix Em := µJm + (1 −µ)Im has eigenvalues 1 + (m− 1)µ (simple, on 1) and
1 −µ (multiplicity m− 1, on 1⊥). Its subdominant ratio is
r(Em) = 1 −µ 1 + (m− 1)µ, (36)
which is strictly decreasing in m ≥ 2 and attains its maximum (1 −µ)/(1 + µ) uniquely at
m = 2.
Proof. Direct check: Em1 = (1 + (m− 1)µ)1, and for ∑m i=1 xi = 0 we have (Emx)i =
µ∑ j xj + (1 −µ)xi = (1 −µ)xi. These eigenspaces have dimensions 1 and m− 1, exhausting
Rm. Since 1 −µ> 0 and 1 + (m− 1)µ is strictly increasing in m, r(Em) is strictly decreasing
in m.
13

--- Page 14 ---
1 2 3 4 5 6 7 8 9 10
Number of Ising sites L
0.0
0.2
0.4
0.6
0.8
1.0Subdominant spectral ratio r
dashed: unfused tanh(¯)
(a) Antipodal fusion destroys L-uniformity
sup
D>0
r = tanh(¯L), ¯ = 0:15
sup
D>0
r = tanh(¯L), ¯ = 0:3
sup
D>0
r = tanh(¯L), ¯ = 0:5
10−1 100 101
Diagonal weight ratio d = d2=d1
0.0
0.2
0.4
0.6
0.8Spectral ratio r(DMD)
balanced d = 1
(b) Constant ¢(DMD), varying r(DMD) (Thm. 5.1)
¹ = 0:1 (bound 0.818)
¹ = 0:3 (bound 0.538)
¹ = 0:5 (bound 0.333)
Figure 2: (a) Antipodal fusion on the L-site Ising kernel (Theorem 6.3): while the unfused
kernel has L-independent ratio tanh(β) (dashed), positive-diagonal weights push r(DK(L) β D)
arbitrarily close to tanh(βL) → 1 (solid). (b) Positive-diagonal orbit D = diag(1,d) on
( 1 µ
µ 1
)
:
∆(DMD) is constant across all d> 0, whereas r(DMD) peaks at the unique balanced point
d = 1 (Theorem 5.1).
Remark 6.6 (Why naive rank-1 Weyl splitting fails). Writing ~M = µJn + (1 −µ)N with
Nii = 1 and Nij ∈ [0, 1] decomposes T = D~MD = µdd⊤ + (1 − µ)DND into a rank-
1 positive-semidefinite term plus an entrywise-nonnegative term. For positive definite ~M,
writing λ1(T ) > λ2(T ) ≥··· > 0, the inequality r(T ) ≤ (1 −µ)/(1 + µ) is equivalent to
λ1(T ) −λ2(T ) ≥µ(λ1(T ) + λ2(T )). Bounding λ2(T ) ≤ (1 −µ)ρ(DND) by Weyl’s inequality
and lower-bounding λ1(T ) by testing the Perron vector u of DND reduces the sufficient
condition to ∑ i̸=j(1 + µ− 2 ~Mij)vivj ≥ (1 −µ) ∑ iv2 i, where vi := diui > 0. Whenever every
off-diagonal entry satisfies ~Mij > (1 + µ)/2 on the dominant support of v (for example, Em
with m≥ 3 and an isolated perturbation or ~Mij ∈ ( 1+µ 2 , 1) outside a single pair), the left-hand
side becomes negative while the right-hand side is positive, so the naive Perron-vector test fails
even though Theorem 4.3 holds. Projective geometry (Theorem 3.2) bypasses this misalignment
between the Perron vectors of T and DND.
6.1 Exact domain-wall deficit law under physical ferromagnetic weights
Finally, we determine the exact rate at which a physical nearest-neighbour ferromagnetic site
weight wγ(σ) = exp
(
γ∑ e∈Ebc se(σ) ) drives r(DγK(L) β Dγ) to the fusion bound tanh(βL) as
the transverse ferromagnetic coupling γ →∞. Here Eopen = {(j,j + 1) : 1 ≤ j ≤ L− 1}
on the open chain (L ≥ 2) and Eper = Eopen ∪{(L, 1)} on the periodic ring (L ≥ 3), and
Dγ = diag(
√
wγ(σ)).
Theorem 6.7 (Exact domain-wall deficit asymptotics). Fix β > 0 and set µ := e−2βL ∈ (0, 1).
For the nearest-neighbour ferromagnetic weight Dγ = diag(√wγ) on the L-site Ising kernel
K(L) β :
(i) (Open chain, L≥ 2) As γ →∞,
tanh(βL) −r
(
DγK(L) β Dγ ) = Copen(β,L) e−2γ + O(e−4γ), (37)
14

--- Page 15 ---
where the leading coefficient is strictly positive and given in exact closed form by
Copen(β,L) := 4µ (1 + µ)2(1 −µ2) L−1∑ k=1 ( 1 −e−4βk)( 1 −e−4β(L−k)) (38)
= 4µ (1 + µ)2(1 −µ2)
[
(L− 1)(1 + µ2) − 2 e−4β −µ2
1 −e−4β
]
> 0. (39)
(ii) (Periodic ring, L ≥ 3) Topological conservation of parity forbids single domain walls,
doubling the decay exponent: as γ →∞,
tanh(βL)−r
(
DγK(L) β Dγ ) = Cper(β,L) e−4γ+O(e−8γ), Cper(β,L) := L 2 Copen(β,L) > 0.
(40)
Proof. Rescaling Dγ by the ground-state weight exp(− 1 2 γ|Ebc|) and K(L) β by e−βL leaves r(Tγ)
unchanged and gives Tγ = ~Dγ~K(L) β ~Dγ, where ( ~Dγ)σσ = e−γW (σ) and W (σ) ∈ N is the number
of domain walls (disagreeing nearest-neighbour bonds) of σ. Thus W (σ) = 0 if and only if
σ ∈{σ+,σ−}. Because ~K(L) β ≻ 0, Theorem 2.2 implies Tγ ≻ 0, so all eigenvalues of Tγ are
strictly positive.
Both ~K(L) β and ~Dγ commute with global spin flip σ ↦→ ¯σ (¯σj = 1 −σj), which has no
fixed points on {0, 1}L. Decomposing R2L = H+ ⊕H− into even (f(¯σ) = f(σ)) and odd
(f(¯σ) = −f(σ)) subspaces block-diagonalizes Tγ = H+(ϵ) ⊕H−(ϵ) into two 2L−1 × 2L−1
positive-definite symmetric matrices. Set ϵ := e−γ for the open chain (minimal excited states
have W = 1) and ϵ := e−2γ for the periodic ring (since W (σ) is always even on a cycle, minimal
excited states have W = 2, and all higher excited states have W ≥ 4, carrying weight ≤ϵ2).
Choose the orthonormal basis of H± starting with e± := 1√ 2 (eσ+ ±eσ−), followed by the
minimal-wall spin-flip pairs u± m := 1√ 2 (eτm ±e¯τm ), and finally all higher-wall pairs (which carry
weight O(ϵ2)). In this basis,
H±(ϵ) =
(
a± ϵv±(ϵ)⊤
ϵv±(ϵ) ϵ2B±(ϵ)
)
, a+ := 1 + µ, a− := 1 −µ> 0, (41)
where the first-layer coupling vector v±(ϵ) = v(0) ± + O(ϵ) has leading entries supported on the
minimal-wall states: for each minimal-wall pair {τ, ¯τ} with h(σ+,τ) = k and h(σ−,τ) = L−k,
putting ak := e−2β(L−k) and bk := e−2βk gives
(v(0) + ){τ,¯τ} = ak + bk, (v(0) − ){τ,¯τ} = ±(ak −bk),
and every entry of the (2L−1 − 1) × (2L−1 − 1) matrix B±(ϵ) is bounded in magnitude by 2, so
its operator norm satisfies ∥B±(ϵ)∥op ≤ 2(2L−1 − 1) < 2L uniformly for ϵ∈ (0, 1].
By the Rayleigh quotient on e±, the top eigenvalue satisfies λ1(H±(ϵ)) ≥a±. By Cauchy
interlacing[10, §4.3], everyothereigenvalueofH±(ϵ) isboundedabovebyλmax(ϵ2B±(ϵ)) ≤ 2Lϵ2.
Consequently, for all ϵ with 2Lϵ2 < 1 2 (1−µ) (which implies λ±−ϵ2∥B±(ϵ)∥op ≥a±− 1 2 (1−µ) ≥
a±/2 > 0):
(a) ρ(Tγ) = λ1(H+(ϵ)) and the subdominant eigenvalue of Tγ is precisely λ1(H−(ϵ)) ≥
1 −µ> 2Lϵ2;
(b) λ± := λ1(H±(ϵ)) strictly exceeds the spectrum of ϵ2B±(ϵ), so the exact block Schur
complement determinant identity yields
λ± = a± + ϵ2 v±(ϵ)⊤( λ±I−ϵ2B±(ϵ) )−1v±(ϵ). (42)
15

--- Page 16 ---
Using the uniform resolvent bound ∥(λ±I−ϵ2B±)−1 −λ−1 ± I∥op ≤ ϵ2∥B±∥ λ±(λ±−ϵ2∥B±∥) ≤ 2·2Lϵ2 a2 ± =
O(ϵ2), together with λ±−a± = O(ϵ2) (hence λ−1 ± = a−1 ± − (λ±−a±)/(a±λ±) = a−1 ± + O(ϵ2))
and ∥v±(ϵ)∥2 = ∥v(0) ± ∥2 + O(ϵ2) (higher-wall components enter v±(ϵ) at O(ϵ) and hence enter
∥v±(ϵ)∥2 at O(ϵ2)), (42) yields
λ± = a± + ∥v(0) ± ∥2 a± ϵ2 + O(ϵ4).
Forming the ratio λ−/λ+ gives
λ−
λ+
− 1 −µ 1 + µ = ϵ2 (1 + µ)2 [1 + µ 1 −µ∥v(0) − ∥2 − 1 −µ 1 + µ∥v(0) + ∥2 ] + O(ϵ4).
Because akbk = e−2β(L−k)e−2βk = e−2βL = µ for every k∈{1,...,L− 1}, each minimal-wall
pair {τ, ¯τ} contributes the exact algebraic identity
1 + µ
1 −µ(ak −bk)2 − 1 −µ 1 + µ(ak + bk)2 = (1 + µ)2(a2 k + b2 k − 2µ) − (1 −µ)2(a2 k + b2 k + 2µ) 1 −µ2
= − 4µ 1 −µ2 (1 + µ2 −a2 k −b2 k)
= − 4µ 1 −µ2 (1 −a2 k)(1 −b2 k) < 0, (43)
using a2 kb2 k = µ2. For the open chain, the 2(L− 1) single-wall configurations are (0k1L−k) and
(1k0L−k) for k = 1,...,L− 1, forming exactly one spin-flip pair for each k ∈{1,...,L− 1};
summing (43) yields (37)–(39) (where the geometric sum evaluates ∑L−1 k=1 e−4βk = (e−4β −
µ2)/(1 −e−4β)). For the periodic ring (L≥ 3), every 2-domain-wall configuration consists of a
contiguous cyclic arc of k∈{1,...,L− 1} ones and L−k zeros; there are L cyclic shifts for
each k, and spin flip maps k-arcs bijectively onto (L−k)-arcs. Summing over all L(L− 1)/2
spin-flip pairs multiplies the symmetric sum ∑L−1 k=1 (1 −e−4βk)(1 −e−4β(L−k)) by L/2, proving
(40).
Figure 3 confirms both the open-chain e−2γ law and the periodic-ring e−4γ law against
exact diagonalization for L∈{2, 3, 4, 5}; at γ = 6 (open) and γ = 4 (periodic), the numerical
deficit divided by the predicted leading term agrees with 1 to better than 2 × 10−5.
7 Machine Verification in Standalone Lean 4.36.0 and Exact
Symbolic Checks
All core algebraic, finite-sum, and unconditional Hopf–Dobrushin spectral theorems in this paper
havebeenmachine-checkedinstandalonezero-MathlibLean4.36.0(CongruenceRigidity.lean
and AuditAxioms.lean in lean/) and cross-checked by an AST-audited zero-float SymPy test
suite (verify_zero_float.py and test_verification.py), archived under the MIT license
at
https://github.com/lluiseriksson/congruence-rigidity-fusion-bound-v2 (release
v1.0.1).
Unlike conditional formalizations that leave the Birkhoff contraction inequality or Perron
row-sum bounds as unproved hypotheses, our Lean 4.36.0 development works over an arbi-
trary linearly ordered field K (via Lean 4.36.0 core Field and OrderedRing, constructively
inhabited by Rat) and proves both hopf_eigenpair_bound and perron_upper_of_rowSum
unconditionally from first principles.
16

--- Page 17 ---
2 3 4 5 6
Ferromagnetic weight coupling °
10−6
10−5
10−4
10−3
10−2
Deficit tanh(¯L) ¡ r(D°K (L) ¯ D°)
(a) Open chain: single wall Copene ¡2° (¯ = 0:4)
L = 2 (Copen = 0:371)
L = 3 (Copen = 0:471)
L = 4 (Copen = 0:377)
L = 5 (Copen = 0:247)
1.0 1.5 2.0 2.5 3.0 3.5 4.0
Ferromagnetic weight coupling °
10−7
10−6
10−5
10−4
10−3
10−2
Deficit tanh(¯L) ¡ r(D°K (L) ¯ D°)
(b) Periodic ring: two walls Cpere ¡4° (¯ = 0:4)
L = 3 (Cper = 0:706)
L = 4 (Cper = 0:755)
L = 5 (Cper = 0:618)
Figure 3: Exact domain-wall deficit asymptotics (Theorem 6.7) at β = 0.4. Solid lines show
the exact closed-form leading laws Copen(β,L)e−2γ (open chain, panel (a)) and Cper(β,L)e−4γ
(periodic ring, panel (b)); markers show exact eigenvalues of DγK(L) β Dγ.
Scope of formalization. Table 1 maps every paper theorem to its machine-checked
Lean 4.36.0 counterpart. The module compiles cleanly under lean -DwarningAsError=true
with zero errors, zero warnings, zero sorry, zero native_decide, and zero custom axioms;
AuditAxioms.lean verifies that all 30 declarations depend exclusively on Lean 4 standard
kernel axioms (29 on [propext, Classical.choice, Quot.sound] and antipodal_ising_
exponents on [propext, Quot.sound]). What remains at the paper level (not duplicated
inside the zero-Mathlib kernel) are the classical finite-dimensional existence theorems over R:
Perron–Frobenius existence of (ρ, Ω) for positive matrices, the real symmetric spectral theorem
/ Weyl monotonicity / Cauchy interlacing, and the transcendental identity tanh( 1 4 log(1/ϕ)) =
(1 −√ϕ)/(1 + √ϕ) (the latter being verified symbolically in python/verify_zero_float.py).
The Python verifier is AST-audited by tests/test_verification.py to contain zero floating-
point literals, zero float() casts, and zero NumPy/SciPy imports, and passes pytest -W
error cleanly.
8 Relation to Prior Work and Open Problems
Classical foundations. Theorem 2.2 is the definite case of Sylvester’s law of inertia [17,
10]. Ostrowski’s quantitative inertia law [14, 15] yields, for positive diagonal D, the bound
r(DMD) ≤ κ(D2) r(M) with κ(D2) = maxid2 i/ minid2 i, which diverges precisely in the
concentrating regime of interest; Theorems 4.3 and 4.4 replace this diverging estimate by exact
finite suprema independent of κ(D2). The classical Birkhoff–Hopf contraction theorem [2, 9, 3,
8, 16] and its eigenvector-sharpened variants [1] establish the upper bound of Theorem 3.2; our
contribution is the self-contained algebraic Dobrushin proof via Lemma 3.1 together with the
matching limit-free orbit lower bounds (Theorems 4.3 and 4.4), the mixed-regime strict-gap
counterexample (Theorem 4.5), and the exact attainment classification (Theorem 5.1). In
the matrix-scaling literature [18, 11], diagonal scalings D1AD2 are chosen to achieve doubly
stochastic or equilibrated normal forms rather than to extremize r(DMD) over a congruence
orbit. Finally, for the Ising strip DγK(L) β Dγ with nearest-neighbour ferromagnetic weights, the
transfer spectrum is classically solvable via Onsager–Kaufman spinor analysis [13, 12], where
tanh(βL) is the zero-temperature transverse limit; Theorems 6.3 and 6.7 connect that limit
to the exact congruence-orbit supremum, the no-go obstruction for congruence-invariant gap
bounds (Corollary 6.4), and the exact open-versus-periodic domain-wall deficit constants.
17

--- Page 18 ---
Paper result Lean 4.36.0 theorem(s) Verified scope
Lemma 2.1 quadForm_congr Arbitrary field K, n∈ N
Theorem 2.2 posDef_congr_iff, negDef_congr_iff Ordered field K, di ̸= 0
Lemma 2.3 crossRatio_congr Arbitrary field K, di,Mab ̸= 0
Lemma 3.1 hopf_algebraic_master,
hopf_dobrushin_bound_mu
Unconditional, ϕ = µ2
Theorem 3.2 stochastic_oscillation_contraction,
hopf_eigenpair_bound
Unconditional eigenpair bound (no
hBirkhoff)
Proposition 4.1 concentrate_block_eq,
concentrate_off_le
Full 2 × 2 block + off-block decay
Theorem 4.3 perron_upper_of_rowSum,
fluctuation_witness_quad_identity,
subdiag_explicit_eps
Valid for all µ∈ (0, 1]
Theorem 4.4 superdiag_perron_diff_identity Exact finite-ε row-difference identity
Theorem 4.5 mixed_counterexample_psd_decomp,
mixed_amgm_bound,
mixed_strict_separation_rational
Exact S + P identity + rational separation
Theorem 5.1 hopf_dobrushin_equality_forces_balance,
attainment_gamma_eq_one
Exact rigidity t = 0 and γ = 1
Theorem 6.2 antipodal_ising_exponents All L∈ N, ±L exponents
Proposition 6.5 exchangeable_const_eigen,
exchangeable_fluct_eigen,
exchangeable_ratio_strict_anti
Exact spectrum + strict monotonicity
Theorem 6.7 domain_wall_factorization Exact (1 −a2)(1 −b2) factorization
Table 1: Correspondence between paper results and machine-checked Lean 4.36.0 theorems
in lean/CongruenceRigidity.lean. All 30 audited declarations in lean/AuditAxioms.lean
compile under lean -DwarningAsError=true with zero sorry, zero native_decide, and zero
custom axioms.
Open problems. Three concrete mathematical questions remain open:
1. Exact supremum in the general mixed regime: Theorem 4.5 shows that when mini̸=j ~Mij <
1 < maxi̸=j ~Mij, the orbit supremum supD>0 r(DMD) can lie strictly between the pairwise
maximum and the Birkhoff bound tanh(∆(M)/4). Characterizing supD>0 r(DMD) in
closed or variational form for arbitrary symmetric M ∈ Rn×n >0 remains open.
2. Non-diagonal positive congruences: For general congruences M ↦→PMP⊤ with P entrywise
nonnegative and invertible (not necessarily diagonal), cross-ratios are no longer invariant
and ∆(PMP⊤) can strictly decrease; determining the exact orbit supremum over general
cone-preserving congruences is open.
3. Infinite-dimensional positive kernels: Extending the attainment classification (Theorem 5.1)
and the pure-regime orbit suprema to compact positive integral operators on L2(Ω,ν)
under positive multiplication weights f ↦→√wK√w is open.
Data and Code Availability
The standalone Lean 4.36.0 formalization, axiom-audit script, AST-audited zero-float SymPy
verifier, pytest suite, and figure scripts are publicly archived under the MIT license at https://
github.com/lluiseriksson/congruence-rigidity-fusion-bound-v2 (tag v1.0.1). The
canonical archival record is https://airr.science/papers/ARR-2026-7S1XA3PZEB9QM8FQ/.
References
[1] F. L. Bauer, E. Deutsch, and J. Stoer. Abschätzungen für die Eigenwerte positiver linearer
Operatoren. Linear Algebra and its Applications, 2:275–301, 1969.
18

--- Page 19 ---
[2] G. Birkhoff. Extensions of Jentzsch’s theorem. Transactions of the American Mathematical
Society, 85:219–227, 1957.
[3] P. J. Bushell. On the projective contraction ratio for positive linear mappings. Journal of
the London Mathematical Society, 6:256–258, 1973.
[4] L. Eriksson. Blind to the coupling: a second machine-checked obstruction at spatial extent.
AIRR Record ARR-2026-6M8PMVHTMH8YZ9ND, 2026.
[5] L. Eriksson. Exact boundary-dressed transfer bridges, parity-dependent denominator
obstructions, and constructive Schur–Harnack contraction for the spatial Z2 lattice slice.
AIRR Record ARR-2026-2TTA0WSQBT89X964, 2026.
[6] L. Eriksson. The reconstructed theory has one mass: a machine-checked volume-uniform
spectral gap with exact identification against the Gibbs sums. AIRR Record ARR-2026-
1PEAQQ7JWA8X19W4, 2026.
[7] L. Eriksson. The vacuum was never absent: A machine-checked Perron theorem for strictly
positive kernels, and the coupled-slice vacuum at every spatial extent. AIRR Record
ARR-2026-2YDE42KFDY8Y3AA0, 2026.
[8] S. P. Eveson and R. D. Nussbaum. Applications of the Birkhoff–Hopf theorem to the
spectral theory of positive linear operators. Mathematical Proceedings of the Cambridge
Philosophical Society, 117(3):491–512, 1995.
[9] E. Hopf. An inequality for positive linear integral operators. Journal of Mathematics and
Mechanics, 12(5):683–692, 1963.
[10] R. A. Horn and C. R. Johnson. Matrix Analysis. Cambridge University Press, Cambridge,
2nd edition, 2013.
[11] M. Idel. A review of matrix scaling and Sinkhorn’s normal form for matrices and positive
maps. arXiv:1609.06349, 2016.
[12] B. Kaufman. Crystal statistics. II. Partition function evaluated by spinor analysis. Physical
Review, 76:1232–1243, 1949.
[13] L. Onsager. Crystal statistics. I. A two-dimensional model with an order-disorder transition.
Physical Review, 65:117–149, 1944.
[14] A. M. Ostrowski. A quantitative formulation of Sylvester’s law of inertia. Proceedings of
the National Academy of Sciences of the United States of America, 45(5):740–744, 1959.
[15] A. M. Ostrowski. A quantitative formulation of Sylvester’s law of inertia, II. Proceedings
of the National Academy of Sciences of the United States of America, 46(6):859–862, 1960.
[16] E. Seneta. Non-negative Matrices and Markov Chains. Springer, New York, revised 2nd
edition, 2006.
[17] J. J. Sylvester. A demonstration of the theorem that every homogeneous quadratic
polynomial is reducible by real orthogonal substitutions to the form of a sum of positive
and negative squares. Philosophical Magazine, 4:138–142, 1852.
[18] A. van der Sluis. Condition numbers and equilibration of matrices. Numerische Mathematik,
14:14–23, 1969.
19

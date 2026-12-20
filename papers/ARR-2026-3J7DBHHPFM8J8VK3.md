# Exact Snowflaking Phase Transitions, Euler-Schoenberg Sphere Embeddability, and Ptolemaic Geometry of Quantum State Spaces

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3J7DBHHPFM8J8VK3/](https://airr.science/papers/ARR-2026-3J7DBHHPFM8J8VK3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3J7DBHHPFM8J8VK3/ARR-2026-3J7DBHHPFM8J8VK3-v1.pdf](https://airr.science/papers/ARR-2026-3J7DBHHPFM8J8VK3/ARR-2026-3J7DBHHPFM8J8VK3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3J7DBHHPFM8J8VK3` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics, math.MG, Functional Analysis
- **Keywords:** Bures-Wasserstein metric, Schoenberg snowflaking exponent, negative type kernels, Ptolemaic constant, quantum information geometry, trace distance, purified distance, Jacobi polynomials, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263j7dbhhpfm8j8vk3.v1](https://n2t.net/ark:/77985/a1arr20263j7dbhhpfm8j8vk3.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Snowflaking Phase Transitions, Euler-Schoenberg Sphere Embeddability, and Ptolemaic Geometry of Quantum State Spaces. AIRR.SCIENCE, ARR-2026-3J7DBHHPFM8J8VK3 (v1). https://airr.science/papers/ARR-2026-3J7DBHHPFM8J8VK3/

```bibtex
@article{arr_2026_3j7dbhhpfm8j8vk3,
  author  = {Lluis Eriksson},
  title   = {{Exact Snowflaking Phase Transitions, Euler-Schoenberg Sphere Embeddability, and Ptolemaic Geometry of Quantum State Spaces}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3J7DBHHPFM8J8VK3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3J7DBHHPFM8J8VK3/},
}
```

## Abstract

We determine the exact Schoenberg snowflaking exponents and sharp Ptolemaic constants for the Bures-Wasserstein metric d_BW, the trace distance d_1, and the sine-fidelity (purified) distance d_sin across finite-dimensional quantum state spaces D_d(F) and all compact rank-one projective manifolds FP^{d-1} (F in {R, C, H, O}). (1) Using the Euler power series of sin(alpha arccos t), we prove sin(alpha theta) is of negative type on every Hilbert sphere S^H for all alpha in (0, 1], establishing p_*(D_2(F), d_BW) = p_*(S^n, 2 sin(theta/4)) = 1 for F in {R, C, H} and 1 <= n <= infty, with closed-form negative S^3 Chebyshev-Gegenbauer modes. (2) We prove the unified snowflaking phase transition law p_*(FP^{d-1}, d_BW) = max(0, 1 - beta(d-2)/2) (beta = dim_R F in {1, 2, 4, 8}) via a single Rodrigues-Jacobi self-adjoint operator proof L_{alpha,gamma}^M quantifying competition between the diagonal singularity and the orthogonality cusp: p_*(CP^{d-1}, d_BW) = p_*(D_d(C), d_BW) = 0 for all d >= 3, p_*(OP^2, d_BW) = 0, p_*(RP^{d-1}, d_BW) = 0 for all d >= 4, while RP^2 attains the unique fractional critical exponent p_*(RP^2, d_BW) = 1/2 (certified for all k >= 1 via triple-cancellation double IBP, exact cubic induction with +420 step, and a degree-8 Cauchy-Schwarz polynomial). (3) We prove the complete trace-distance Ptolemaic ladder Pi(D_d(C), d_1) = Pi(Delta_{d-1}, d_1) in {1, 4/3, 2} (d = 2, 3, >= 4) via sharp Frobenius distortion [3/2, 2] on traceless 3x3 Hermitian matrices, alongside a strict quantum-classical parallelogram separation Pi_sym(Delta_2, d_1) = 5/4 < 4/3 = Pi_sym(D_3(R), d_1). (4) We prove a triangle-inequality-free Pure Sine-Ptolemy Lemma certifying Pi(FP^{d-1}, d_BW) = Pi(D_2(F), d_BW) = Pi(S^n, 2 sin(theta/4)) = 1 + 1/sqrt(2) and the same sharp ceiling for all orthogonal-support pairs in D_d(C). (5) We prove an ancilla tangent-cone rescaling embedding (D_{d-1}, d_BW) into (D_d, d_sin), forcing a discontinuous jump Pi(D_d, d_sin) >= 1 + 1/sqrt(2) (d >= 3) and total snowflaking collapse p_*(D_d(C), d_sin) = 0 (d >= 4). All finite algebraic, polynomial, and integer-power cores are independently certified by 38/38 zero-import Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0 native_decide), 14/14 AST-pure exact-Q JSON certificates, and 29/29 adversarial pytest -W error tests.

## Full Text

AIRR.SCIENCE · ARR-2026-3J7DBHHPFM8J8VK3 v1 [quant-ph] 13 Dec 2026

Exact Snowflaking Phase Transitions,
Euler–Schoenberg Sphere Embeddability, and
Ptolemaic Geometry of Quantum State Spaces
Lluís Eriksson
Independent Researcher, Eriksson Frontier Lab

December 9, 2026
Abstract
We determine the exact Schoenberg snowflaking exponents and sharp Ptolemaic constants
for the Bures–Wasserstein metric dBW , the trace distance d1 , and the sine-fidelity (purified)
distance dsin across finite-dimensional quantum state spaces Dd (F) and all compact rank-one
projective manifolds FP d−1 (F ∈ {R, C, H, O}). All proofs are completely self-contained.
1. Universal Euler–Schoenberg Sphere Embeddability & Mixed Bloch Balls. Using the Euler
power series of sin(α arccos t), we prove that sin(αθ) is of negative type on the unit sphere
H
S
p of any Hilbert space for all α ∈ (0, 1] (giving a metric Hilbertian embedding of
sin(αθ) for α ∈ (0, 1) and a semimetric embedding at α = 1). Via the purification
β+1
isometry D2 (F) ,→ S+
(β = dimR F ∈ {1, 2, 4}, justified for H by Sp(2) reduction to
D2 (R)) and an independent closed-form S 3 Chebyshev–Gegenbauer expansion, we prove
p∗ (D2 (F), dBW ) = p∗ (S n , 2 sin(θ/4)) = 1 for all 1 ≤ n ≤ ∞.
2. Unified Snowflaking Phase Transition on Rank-One Projective Spaces. We establish the
exact universal law


β(d − 2)
d−1
p∗ (FP
, dBW ) = max 0, 1 −
,
β = dimR F ∈ {1, 2, 4, 8},
2
for all d ≥ 2 (d = 2, 3 for O). The universal upper bound follows from a single unified Rodrigues–Jacobi self-adjoint operator proof LM
α,γ quantifying the competition be√
tween the diagonal singularity (1 − x)p/2 (−k −(α+2+p) ) and the orthogonality cusp x
d−1
(+(−1)k k −(γ+3)
, dBW ) = p∗ (Dd (C), dBW ) = 0 for all d ≥ 3
√). In particular, p∗2 (CP
(refuting Θ(1/ d) scaling), p∗ (OP , dBW ) = 0, p∗ (RP d−1 , dBW ) = 0 for all d ≥ 4, while
RP 2 attains the unique fractional critical exponent p∗ (RP 2 , dBW ) = 12 (proved for all k ≥ 1
via triple-cancellation double integration by parts, a Ramanujan +420 cubic induction,
and a degree-8 Cauchy–Schwarz polynomial certificate).
3. Trace-Distance Ptolemaic Rigidity & Parallelogram Separation. We prove the complete tracedistance Ptolemaic ladder Π(Dd (C), d1 ) = Π(∆d−1 , d1 ) ∈ {1, 43 , 2} for d = 2, 3, ≥ 4: quantum coherence cannot raise Π(D3 , d1 ) above 43 , via d1 (ρ, σ) = ∥ρ − σ∥op on M3sa,0 (C) and
sharp Frobenius distortion 32 ∥X∥2op ≤ ∥X∥2F ≤ 2∥X∥2op . On affine parallelograms (Πsym ),
however, coherence produces a strict separation Πsym (∆2 , d1 ) = 54 < 43 = Πsym (D3 (R), d1 ).
4. Pure Sine-Ptolemy Inequality & Exact Bures–Wasserstein Ptolemaic Constants. We prove
a triangle-inequality-free
algebraic
inequality showing that g(x)g(y) ≤ g(a)g(b) + g(c)g(e)
p
√
(g(t) = t 1 − t2 /4) on [0, 2] implies xy ≤ (1 + √12 )(ab + ce). This immediately yields
Π(FP d−1 , dBW ) = Π(D2 (F), dBW ) = Π(S n , 2 sin(θ/4)) = 1 + √12 for all d ≥ 2 and 1 ≤ n ≤
∞, together with the same sharp ceiling for all orthogonal-support pairs in Dd (C).
p
5. Ancilla Tangent-Cone Collapse of dsin . While dsin (ρ, σ) =
1 − F (ρ, σ)2 is strictly
d−1
Euclidean (p∗ = 2, Π = 1) on CP
, ∆d−1 , and D2 (C), the rescaled ancilla limit
t−1/2 dsin ((1 − t)|0⟩⟨0| ⊕ tρ, (1 − t)|0⟩⟨0| ⊕ tσ) → dBW (ρ, σ) embeds (Dd−1 , dBW ) into the
tangent cone of (Dd , dsin ), causing a discontinuous jump Π(Dd , dsin ) ≥ 1 + √12 (d ≥ 3) and
total snowflaking collapse p∗ (Dd (C), dsin ) = 0 (d ≥ 4).

1


All finite algebraic, polynomial, and integer-power cores are independently certified by 38/38
zero-import Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0 native_decide),
14/14 AST-pure exact-Q JSON certificates, and 29/29 adversarial pytest -W error checks.

1

Introduction and Summary of Main Results

Determining when canonical metrics on quantum state spaces admit isometric embeddings into
Hilbert space—and quantifying their failure when they do not—is a classic problem connecting
Schoenberg’s theory of negative-type kernels [9, 10, 6], Blumenthal–Schoenberg Ptolemaic geometry [11], quantum optimal transport [4, 13, 2], and quantum information geometry [8, 7, 3, 1, 14].
Beyond its intrinsic geometric interest, whether a fractional power dp of a quantum metric is of
negative type governs the positive definiteness of Gaussian-type quantum kernels exp(−γ d(ρ, σ)p )
on density matrices, while the Ptolemaic constant measures the sharp four-point obstruction to
Hilbertian structure.
Let Dd (F) denote the convex set of trace-one positive semidefinite d × d matrices over F ∈
{R, C, H} (β := dimR F ∈ {1, 2, 4}), ∆d−1 ⊂ Dd (F) the classical probability simplex of diagonal
states, and FP d−1 the compact rank-one projective manifold of pure states (including the octonionic
∼ S 8 and Cayley plane OP 2 for β = 8, d ∈ {2, 3}). We study three fundamental
projective line OP 1 =
metrics on Dd (F):
1
d1 (ρ, σ) := ∥ρ − σ∥1 ,
2
q

dBW (ρ, σ) :=
dsin (ρ, σ) :=

(1)

2 − 2 F (ρ, σ),

F (ρ, σ) := tr (ρ1/2 σρ1/2 )1/2 ,


q

1 − F (ρ, σ)2 ,

(2)
(3)

namely the trace distance d1 , the Bures–Wasserstein (or Bures) metric dBW [4, 13, 2], and the
sine-fidelity (or purified) distance dsin [8, 7]. Throughout, dBW and dsin satisfy the exact functional
relation
s
√
dBW (ρ, σ)2
dsin (ρ, σ) = dBW (ρ, σ) 1 −
,
dBW (ρ, σ) ∈ [0, 2].
(4)
4
We investigate two sharp quantitative invariants of a metric space (X, d):
1. Schoenberg snowflaking exponent p∗ (X, d): A symmetric kernel K : X × X → [0, ∞)
P
vanishing on the diagonal is of negative type if ni,j=1 ci cj K(xi , xj ) ≤ 0 for all finite subsets
P
{xi } ⊂ X and c ∈ Rn with i ci = 0. By Schoenberg’s theorem [9], dp is of negative type on
X if and only if (X, dp/2 ) embeds isometrically into a Hilbert space, and if dp is of negative
type then so is dq for every 0 < q < p. This defines the critical snowflaking exponent
p∗ (X, d) := sup p ≥ 0 : dp is of negative type on X ∈ [0, 2].


2. Ptolemaic constant Π(X, d) and parallelogram constant Πsym (X, d): By Schoenberg’s
characterization of inner-product spaces [11], a normed space is Hilbertian if and only if it
satisfies Ptolemy’s inequality Π(X, d) = 1, where
Π(X, d) :=

d(x1 , x2 ) d(x3 , x4 )
∈ [1, 2].
d(x
,
x
)
d(x
1 3
2 , x4 ) + d(x1 , x4 ) d(x2 , x3 )
x1 ,x2 ,x3 ,x4 ∈X
sup

(5)

den>0

On any convex state space X ⊂ Dd (F), we also define the symmetric parallelogram Ptolemaic
constant Πsym (X, d) by restricting (5) to affine parallelograms x1 + x2 = x3 + x4 (equivalently x1,2 = ρ0 ± A, x3,4 = ρ0 ± B). For a normed space (V, ∥ · ∥), Πsym (V, ∥ · ∥) =
4∥A∥∥B∥
supA,B̸=0 ∥A+B∥
2 +∥A−B∥2 ≤ Π(V, ∥ · ∥) is a sharp inverse-parallelogram measure of nonHilbertianity.
2


Space & Metric

Previous Knowledge

This Paper (Exact)

Result

(D2 (F), dBW )
(S n , 2 sin(θ/4))
(CP d−1 , dBW ), (Dd (C), dBW )
(RP 2 , dBW )
(RP d−1 , dBW ) (d ≥ 4)
(HP d−1 , dBW ), (OP 2 , dBW )

known on pure S 1 , S 2
p∗ = 1 (n = 1, 2)
√
p∗ ≤ 2/ d [5]
unknown
unknown
unknown

p∗ = 1 (F ∈ {R, C, H})
p∗ = 1 (∀ 1 ≤ n ≤ ∞)
p∗ = 0 (∀ d ≥ 3)
p∗ = 12 (attained!)
p∗ = 0 (∀ d ≥ 4)
p∗ = 1 (d = 2), 0 (d ≥ 3)

Thm. 2.1
Thm. 2.1
Thm. 3.1(1)
Thm. 3.1(2)
Thm. 3.1(3)
Thm. 3.1(4)

(∆2 , d1 )
(D3 (C), d1 )
(FP d−1 , dBW ), (D2 (F), dBW )

Π ∈ [1 + √12 , 2]

Π = 34 , Πsym = 54
Π = 34 , Πsym = 43 > 45
Π = 1 + √12 (∀ d ≥ 2)

Thm. 4.1
Thm. 4.1
Thm. 5.1

(S n , 2 sin(θ/4))

Π ∈ [ 43 , 2]
Π ∈ [ 43 , 2]
Π ∈ [1 + √12 , 2]

Π = 1 + √12 (∀ 1 ≤ n ≤ ∞)

Thm. 5.1

(D2 (C), dsin ), (CP d−1 , dsin )
(D3 (C), dsin )

Euclidean (p∗ = 2, Π = 1)
unknown

Thm. 6.1
Thm. 6.1

(Dd (C), dsin ) (d ≥ 4)

unknown

Euclidean (p∗ = 2, Π = 1)
Π ≥ 1 + √12 , p∗ ≤ 1
Π ≥ 1 + √12 , p∗ = 0

Thm. 6.1

Table 1: Summary of exact Schoenberg snowflaking exponents p∗ and Ptolemaic constants Π, Πsym
established in Theorems 2.1–6.1.
Despite extensive work on the Riemannian, Fisher–Rao, and optimal-transport geometry of
Dd (F) [2, 1] and on Hilbertian embeddings of quantum divergences [3, 14, 5], the exact snowflaking
thresholds p∗ and sharp Ptolemaic constants Π, Πsym of the three foundational quantum metrics
(dBW , d1 , dsin ) have remained largely unknown beyond low-dimensional pure-state cases. For
instance, while classical Schoenberg theory gives p∗ (S 1 , dBW ) = 1 and d1 is Euclidean on the
qubit Bloch ball D2 (C), it has been unknown (i) whether d1BW remains of negative type on
mixed qubit states D2 (F) and arbitrary Hilbert spheres S n , (ii) how p∗ (FP d−1 , dBW ) behaves
for d ≥ 3 across the division algebras R, C, H, O (in particular, whether p∗ (CP d−1 , dBW ) decays
smoothly with d or collapses identically to 0), (iii) what the sharp Ptolemaic constants of d1
and dBW are on qutrits and general projective manifolds, and (iv) whether the purified distance
dsin —which is strictly Euclidean on pure states CP d−1 , classical simplices ∆d−1 , and mixed
qubits D2 (C)—retains Hilbertian embeddability on mixed states in d ≥ 3. In this paper we give
completely self-contained answers to all four questions across R, C, H, O, uncovering both a sharp
dimensional phase transition for dBW and a discontinuous ancilla tangent-cone collapse for dsin .
Table 1 summarizes the exact invariants proved in Theorems 2.1–6.1.

2

Universal Euler–Schoenberg Sphere Embeddability and Mixed
Bloch Balls

We first establish the negative-type property of sin(αθ) on arbitrary Hilbert spheres and deduce
the exact snowflaking exponent of dBW on all mixed 2 × 2 state balls D2 (F).
Theorem 2.1 (Universal Euler–Schoenberg Sphere Theorem & Mixed Bloch Ball Exactness).
(1) (Universal S ∞ Negative Type of sin(αθ).) Let S H be the unit sphere of an arbitrary (finiteor infinite-dimensional) real Hilbert space H, with geodesic distance θ(x, y) := arccos⟨x, y⟩ ∈
[0, π]. For every α p
∈ (0, 1], the kernel Kα (x, y) := sin(αθ(x, y)) is of negative type on S H .
H
Consequently, (S , sin(αθ)) embeds isometrically into a Hilbert space as a metric space for
every α ∈ (0, 1), and as a semimetric space at α = 1 (where antipodal points have sin π = 0).
(2) (Exact Mixed Bloch Ball Exponent.) For F ∈ {R, C, H} (β = dimR F ∈ {1, 2, 4}) and every

3


1 ≤ n ≤ ∞,
p∗ (D2 (R), dBW ) = p∗ (D2 (C), dBW ) = p∗ (D2 (H), dBW ) = p∗ (S n , 2 sin(θ/4)) = 1.
(3) (Closed-Form S 3 Chebyshev–Gegenbauer Modes.) On S 3 ⊃ D2 (C), the zonal spherical
expansion of d1BW (θ) = 2 sin(θ/4) in Chebyshev polynomials of the second kind Uℓ (cos θ) =
sin((ℓ+1)θ)
has strictly negative coefficients for every ℓ ≥ 1:
sin θ
(S 3 )

aℓ

:=

2
π

Z π
0

1
=−
2π

θ
Uℓ (cos θ) sin2 θ dθ
4
!
√ !
2
1
1
1 − (−1)ℓ
< 0.
1 −
1
2
ℓ2 − 16
(ℓ + 2)2 − 16

2 sin

 

(6)

Proof. Proof of (1). Write t := ⟨x, y⟩ = cos θ ∈ [−1, 1], so θ = π2 − arcsin t with arcsin t ∈ [− π2 , π2 ].
Expanding by the angle-difference identity,
απ
απ
sin(αθ) = sin
cos(α arcsin t) − cos
sin(α arcsin t).
2
2


(7)

On (−1, 1), the smooth functions y+ (t) := cos(α arcsin t) (even) and y− (t) := sin(α arcsin t) (odd)
′ (0) = 0 and y (0) = 0, y ′ (0) = α.
both satisfy (1 − t2 )y ′′ (t) − ty ′ (t) + α2 y(t) = 0 with y+ (0) = 1, y+
−
−
P∞
n
Substituting y(t) = n=0 γn t yields the exact recurrence (n + 2)(n + 1)γn+2 = (n2 − α2 )γn
(∀ n ≥ 0), hence for all |t| < 1:
cos(α arcsin t) = 1 −

2
2
j=1 ((2j) − α ) 2m

Qm−1

∞ α2
X
m=1
∞
X

sin(α arcsin t) = αt +

t

(2m)!
α

(8)

,

2
2
j=1 ((2j − 1) − α ) 2m+1

Qm

t

(2m + 1)!

m=1

(9)

.

απ
2
2
For α ∈ (0, 1], we have sin( απ
2 ) > 0, cos( 2 ) ≥ 0, (2j) − α > 0 for every j ≥ 1 (Lean 4
Theorems 1, 3), and (2j − 1)2 − α2 ≥ 0 for every j ≥ 1 with strict inequality for α < 1 (Lean 4
Theorems 2, 4, C01). Substituting (8)–(9) into (7) produces

sin(α arccos t) = sin


απ
2


−

∞
X

ck (α) tk ,

ck (α) ≥ 0

(∀ k ≥ 1).

(10)

k=1

For fixed parity and every k ≥ 2 with ck (α) > 0, the exact two-step ratio satisfies
ck+2 (α)
k 2 − α2
k2
=
<
<
ck (α)
(k + 1)(k + 2)
(k + 1)(k + 2)


k
k+2

3/2

,

2

k
k 3/2
since squaring (k+1)(k+2)
< ( k+2
)
reduces to k(k + 2) < (k + 1)2 , i.e. k 2 + 2k < k 2 + 2k + 1,

which holds identically for all k ≥ 1. Telescoping gives ck (α) ≤ C(α) k −3/2 for all k ≥ 1, so
P∞
k=1 ck (α) < ∞. Hence (10) converges uniformly on [−1, 1] and agrees with the continuous
left-hand side at t = ±1 by Abel’s theorem. For any finite {x1 , . . . , xN } ⊂ S H and w ∈ RN with
PN
⊗k ⊗k
k
i=1 wi = 0, the constant term vanishes and each Gram matrix ⟨xi , xj ⟩ = ⟨xi , xj ⟩H⊗k is
positive semidefinite [10]:
N
X
i,j=1

wi wj sin(αθ(xi , xj )) = −

∞
X
k=1

ck (α)

N
X
i=1

wi x⊗k
i

2
H⊗k

≤ 0.

Thus Kα is of negative type on S H . For α ∈ (0, 1), sin(αθ) > 0 whenever θ ∈ (0, π], so sin(αθ)
is a bona fide metric (the triangle inequality follows from Schoenberg’s Hilbertian embedding); at
α = 1, sin(π) = 0 identifies antipodal pairs, yielding a semimetric isometric embedding.
p

4


Proof of (2). Every state ρu ∈ D2 (F) (F ∈ {R, C, H}) takes the Bloch-ball form
1 1 + u0
u⊥
,
ρu =
u⊥
1 − u0
2
!

u = (u0 , u⊥ ) ∈ B β+1 ⊂ R ⊕ F ∼
= Rβ+1 ,

with real trace tr(ρu ) = 1 and positive semidefiniteness equivalent to ∥u∥2 = u20 + |u⊥ |2 ≤
1. For F = H, Uhlmann fidelity is defined canonically via the faithful ∗-algebra embedding
z1 z2
χ : M2 (H) ,→ M4 (C) replacing each quaternion entry q = z1 + z2 j (z1 , z2 ∈ C) by ( −z̄
):
2 z̄1
χ(ρu ) ∈ M4 (C) is Hermitian positive semidefinite with doubled real spectrum { 1±∥u∥
and
}
2
χ(U ρU ∗ ) = χ(U )χ(ρ)χ(U )∗ for every U ∈ Sp(2), so
FH (ρu , ρv ) :=


1/2 
1
trC χ(ρu )1/2 χ(ρv )χ(ρu )1/2
2

is manifestly Sp(2)-invariant and agrees identically with F (ρu , ρv ) whenever ρu , ρv ∈ D2 (R) ⊂
D2 (H) (since χ(ρ) = ρ ⊗ I2 for real matrices). Now observe that U(2, F) acts on the traceless Hermitian space VF ∼
= Rβ+1 (with inner product 12 Re tr(XY ) = ⟨x, y⟩) by orthogonal transformations:
for F = H, conjugation by Sp(2) maps the unit sphere S 4 ⊂ R5 transitively (since any ρu is diago1−∥u∥
nalizable by U1 ∈ Sp(2) to diag( 1+∥u∥
2 ,
2 ), sending u 7→ ∥u∥e0 ), and the diagonal stabilizer
Sp(1) × Sp(1) sends the off-diagonal quaternion v⊥ 7→ q1 v⊥ q̄2 , which rotates v⊥ onto the positive
real axis |v⊥ | ∈ R≥0 (explicitly choosing q1 = v̄⊥ /|v⊥ |, q2 = 1 when v⊥ ̸= 0). The same two-step
diagonalization works for F = R, C. Hence, for any pair ρu , ρv ∈ D2 (F), there exists U ∈ U(2, F)
such that U ρu U ∗ , U ρv U ∗ ∈ D2 (R) with unchanged norms ∥u∥, ∥v∥ and inner
√ product ⟨u, v⟩. By
unitary invariance of fidelity and the 2 × 2 real formula F 2 = tr(ρσ) + 2 det ρ det σ [13, 1], we
obtain uniformly for all F ∈ {R, C, H}:
r

F (ρu , ρv ) =


s

=

q

tr (U ρu U ∗ )(U ρv U ∗ ) + 2 det(U ρu U ∗ ) det(U ρv U ∗ )
1 + ⟨u, v⟩ +

p

1 − ∥u∥2 1 − ∥v∥2
=
2
p

s

1 + ⟨ũ, ṽ⟩
,
2

where Φ(ρu ) := ũ := (u, 1 − ∥u∥2 ) maps D2 (F) bijectively onto the closed upper hemisphere
β+1
S+
⊂ S β+1 . Setting θ := arccos⟨ũ, ṽ⟩ ∈ [0, π] gives F (ρu , ρv ) = cos(θ/2) and
p

dBW (ρu , ρv ) =

q

2 − 2 cos(θ/2) = 2 sin

θ
.
4

 

(11)

Applying part (1) with α = 14 shows that d1BW is of negative type on S n for all 1 ≤ n ≤ ∞ and
β+1
hence on D2 (F) ∼
= S+ , so p∗ (D2 (F), dBW ) ≥ 1 and p∗ (S n , 2 sin(θ/4)) ≥ 1. Conversely, every
S n (n ≥ 1) and every D2 (F) contains an isometric copy of the great circle RP 1 ∼
= S 1 , on which
1
p∗ (RP , dBW ) ≤ 1 is proved independently in Theorem 3.1 below (Proposition 3.2). Thus equality
holds throughout.
Proof of (3). For ℓ ≥ 1, sin θ sin((ℓ + 1)θ) = 12 [cos(ℓθ) − cos((ℓ + 2)θ)]. For any integer k ≥ 1,


√

√



1 − (−1)k 22
θ
1 1 − (−1)k 22

I(k) :=
sin
−
cos(kθ) dθ = 
4
2
k + 14
k − 14
0
√ !
1
1
k 2
=−
1 − (−1)
1 .
2
4
2
k − 16
Z π

 

√

Since (−1)ℓ+2 = (−1)ℓ , subtracting I(ℓ + 2) from I(ℓ) yields (6). Because 1 − 22 > 0 (2 > 1,
1024(ℓ+1)
1
Lean 4 Theorem 8) and ℓ2 −1/16
− (ℓ+2)21−1/16 = (16ℓ2 −1)(16(ℓ+2)
2 −1) > 0 for all ℓ ≥ 1 (Lean 4
(S 3 )

Theorems 5–7, C02), every mode aℓ

is strictly negative.

5


Figure 1: (a) Complete exact snowflaking phase diagram p∗ (FP d−1 , dBW ) = max(0, 1 − β(d−2)
)
2
across real (β = 1), complex (β = √
2), and quaternionic (β = 4) projective spaces (Theorem 3.1),
compared against the previous 2/ d MUB upper bound [5]. (b) First violating Jacobi degree
k∗ (p) on CP 2 (ck∗ (3, p) > 0), escaping exponentially as p → 0+ due to the competition between
the x → 1− diagonal singularity (−k −(3+p) ) and the x → 0+ orthogonality cusp (+(−1)k k −3 ).

3

Unified Snowflaking Phase Transition on FP d−1

Every compact rank-one projective symmetric space FP d−1 (F ∈ {R, C, H} with d ≥ 2, or
F = O with d ∈ {2, 3}; β = dimR F ∈ {1, 2, 4, 8}) is two-point homogeneous with squared-overlap
coordinate x = |⟨ψ|ϕ⟩|2 ∈ [0, 1] (equivalently x = cos2 (ϑ) where ϑ ∈ [0, π2 ] is the projective geodesic
distance). By the Bochner–Schoenberg–Gangolli theorem [10, 6], the zonal spherical functions are
(α,γ)
the Jacobi polynomials Pk
(2x − 1) with parameters
α :=

β(d − 1)
1
−1≥− ,
2
2

(α,γ)

γ :=

β
1
− 1 ∈ − , 0, 1, 3 ,
2
2


normalized by Pk
(1) = k+α
> 0, orthogonal on [0, 1] against wα,γ (x) dx := (1 − x)α xγ dx. A
k
continuous zonal kernel f (x) with f (1) = 0 is of negative type on FP d−1 if and only if
ck (FP

d−1


; f ) :=

Z 1
0

For dBW (|ψ⟩, |ϕ⟩)p = 2p/2 (1 −
√
ck (FP d−1 ; (1 − x)p/2 ).

(α,γ)

f (x) Pk
√

(2x − 1) (1 − x)α xγ dx ≤ 0

(∀ k ≥ 1).

(12)
(α,γ)

x)p/2 , we drop the positive factor 2p/2 and write ck

(p) :=

Theorem 3.1 (Exact Unified Snowflaking Phase Transition on FP d−1 ). For every compact
rank-one projective space FP d−1 (β = dimR F ∈ {1, 2, 4, 8}, with d ≥ 2 for R, C, H and d ∈ {2, 3}
for O), the exact Schoenberg snowflaking exponent of dBW is


p∗ (FP d−1 , dBW ) = max 0, 1 −

β(d − 2)
.
2


(13)

Explicitly:
(1) (Instantaneous Complex Collapse.) One has p∗ (CP 1 , dBW ) = 1, whereas p∗ (CP d−1 , dBW ) =
p∗ (Dd (C), dBW ) = 0 for every d ≥ 3: no positive power dpBW (p > 0) is of negative type on
CP 2 .
(2) (Unique Real Fractional Critical Exponent.) On the real projective plane RP 2 (d = 3, β = 1),
1
p∗ (RP 2 , dBW ) = ,
2
6


and the critical exponent p = 21 is attained (ck (RP 2 , 21 ) < 0 for all k ≥ 1).
(3) (Real Collapse for d ≥ 4.) p∗ (RP 1 , dBW ) = 1 and p∗ (RP d−1 , dBW ) = p∗ (Dd (R), dBW ) = 0 for
every d ≥ 4.
(4) (Quaternionic and Octonionic Collapse.) p∗ (HP 1 , dBW ) = p∗ (OP 1 , dBW ) = 1, whereas
p∗ (HP d−1 , dBW ) = p∗ (Dd (H), dBW ) = 0 for every d ≥ 3 and p∗ (OP 2 , dBW ) = 0.

3.1

Unified General-(α, γ) Upper Bound via Jacobi Operator Regularization

We first prove the universal upper bound in (13) simultaneously for all (α, γ) (covering all FP d−1 ,
including RP 1 , CP d−1 , HP d−1 , and OP 2 in one stroke).
Proposition 3.2 (Unified Endpoint-Competition Upper Bound). Let α ≥ − 12 and γ ∈ {− 12 , 0, 1, 3}
with α ≥ γ. For every p = 2s ∈ (0, 2) satisfying
p > 1 − (α − γ) = 1 −

β(d − 2)
,
2

(14)

one has as k → ∞ along even integers k = 2m:
(α,γ)

ck

(2s) =


s Γ( 23 )Γ(γ + 23 ) −(γ+3)
1 + o(1) > 0.
k
π


Consequently, p∗ (FP d−1 , dBW ) ≤ max 0, 1 − β(d−2)
2


(15)

for all F ∈ {R, C, H, O} and all d ≥ 2.

1
Proof. Let M := ⌊ γ+5/2
2 ⌋ + 1 (explicitly, M = 2 for γ ∈ {− 2 , 0, 1} and M = 3 for γ = 3). Because
α − γ + 2s > 1 by (14), the integer 2M lies strictly inside the open interval (γ + 52 , 2s + α + 5):
indeed, 2M > γ + 52 by definition and 2M ≤ γ + 92 < γ +5 < (α+2s−1)+5 = 2s+α+4 < 2s+α+5.
√
s
Near x = 1, writing y = 1 − x gives (1 − 1 − y)s = 2−s y s + 2s+2
y s+1 + O(y s+2 ). Near x = 0,
√ s
the binomial expansion of (1 − x) splits into an analytic function of x plus half-integer powers
P∞
r−1/2 with d (s) = −s. Define the regularized remainder
1
r=1 dr (s)x

Rs (x) := (1 −

√

x)s − 2−s (1 − x)s −

s

2

(1 − x)s+1 −
s+2

(α,γ)

We compute the k-th Jacobi integral against Pk

M
X

dr (s) xr−1/2 .

(16)

r=1

(2x − 1)(1 − x)α xγ dx for each term of (16):
(α,γ)

1. Diagonal singularity terms (1−x)σ (σ ∈ {s, s+1}). By Rodrigues’ formula (1−x)α xγ Pk

(2x−

k
dk
k+α xk+γ ] and k-fold integration by parts (all boundary terms vanish
1) = (−1)
k! dxk [(1 − x)

since σ, α + 1, γ + 1 > 0),
(1)

Ik (α, γ; σ) :=

Z 1
0

(α,γ)

(1 − x)σ Pk

(2x − 1)(1 − x)α xγ dx

(−1)k Γ(σ + 1) Γ(σ + α + 1)Γ(k + γ + 1)
k! Γ(σ + 1 − k) Γ(σ + k + α + γ + 2)
Γ(σ + 1)Γ(σ + α + 1) sin(πσ) Γ(k + γ + 1)Γ(k − σ)
=−
.
π
k! Γ(k + σ + α + γ + 2)

=

Γ(k−σ)
By Stirling’s ratio, Γ(k+γ+1)
= k γ (1 + O(k −1 )) and Γ(k+σ+α+γ+2)
= k −(α+γ+2+2σ) (1 + O(k −1 ));
k!
(1)

(1)

the γ exponents cancel identically, leaving Ik (α, γ; s) = −Θ(k −(α+2+2s) ) and Ik (α, γ; s+1) =
O(k −(α+4+2s) ). Under (14), α + 2 + 2s > γ + 3, so both terms are o(k −(γ+3) ).

7


2. Orthogonality cusp terms xr−1/2 (1 ≤ r ≤ M ). By Rodrigues’ formula and k-fold integration
by parts for ν = r − 12 ,
(ν)

Ik (α, γ) :=

Z 1
0

(α,γ)

xν Pk

(2x − 1)(1 − x)α xγ dx

1 Γ(ν + 1) Γ(k + α + 1)Γ(ν + γ + 1)
=
.
k! Γ(ν + 1 − k) Γ(k + α + γ + ν + 2)
At r = 1 (ν = 12 ), Euler’s reflection identity Γ( 32 − k)Γ(k − 12 ) = (−1)k−1 π and d1 (s) = −s give
3
3
1
(1/2)
k s Γ( 2 )Γ(γ + 2 ) Γ(k + α + 1)Γ(k − 2 )
d1 (s) Ik (α, γ) = (−1)
π
k! Γ(k + α + γ + 52 )
3
3
−1 
k s Γ( 2 )Γ(γ + 2 ) −(γ+3)

= (−1)

π

1 + O(k

k

) ,

where the α exponents cancel identically! For every r ≥ 2, the same Stirling ratio yields
(r−1/2)
Ik
(α, γ) = O(k −(γ+2r+1) ) = O(k −(γ+5) ) = o(k −(γ+3) ).
3. Regularized remainder Rs (x). Consider the self-adjoint Jacobi differential operator
Lα,γ [f ](x) := (1 − x)−α x−γ

i
dh
(1 − x)α+1 xγ+1 f ′ (x) ,
dx

(α,γ)

whose eigenfunctions are Pk
(2x − 1) with eigenvalue −λk := −k(k + α + γ + 1) [12, Ch. IV].
(α,γ)
2
For any f ∈ C (0, 1) and P (x) := Pk
(2x − 1), Green’s identity reads
Z 1
0

i1−

h

Lα,γ [f ] P − f Lα,γ [P ] wα,γ (x) dx = (1 − x)α+1 xγ+1 f ′ (x)P (x) − f (x)P ′ (x)


0+

.

Set fj := Ljα,γ [Rs ] for 0 ≤ j ≤ M . Since P (x) and P ′ (x) are polynomials (hence O(1) on
[0, 1]), we check both boundary terms and L2 -integrability at each endpoint (noting α ≥ − 21
and γ ≥ − 12 , so α + 1 ≥ 12 > 0 and γ + 1 ≥ 12 > 0 in all cases, including RP 1 where α = − 12 ):
• Near x = 1: Rs (x) = g0 (x) + O((1 − x)s+2 ) with g0 smooth at x = 1, and each application
of Lα,γ preserves smoothness of gj while lowering the singular exponent by 1, giving
fj (x) = gj (x) + O((1 − x)s+2−j ) and fj′ (x) = gj′ (x) + O((1 − x)s+1−j ). Because 2M <
2s + α + 5, for every 0 ≤ j ≤ M − 1 we have α + s + 2 − j ≥ α + s + 3 − M >
1
α+1
α+1 f ′ (x)P (x) = O((1 − x)α+1 + (1 − x)α+s+2−j ) and
j
2 ≥ 4 > 0. Thus both (1 − x)
α+1
′
α+1
(1 − x)
fj (x)P (x) = O((1 − x)
+ (1 − x)α+s+3−j ) vanish as x → 1− . At j = M , the
smooth part gM lies in L2 ([1/2, 1], wα,γ ) because (1 − x)α ∈ L1 ([1/2, 1]) (α ≥ − 21 > −1),
and the singular part satisfies |(1 − x)s+2−M |2 (1 − x)α = (1 − x)2(s+2−M )+α ∈ L1 ([1/2, 1])
because 2(s + 2 − M ) + α > −1.
√
• Near x = 0: Writing u = x, Rs (u2 ) = h0 (u2 ) + O(u2M +1 ) with h0 analytic near
0, and Lα,γ [un ] = n(n+2γ+1)
un−2 + O(un ). Hence fj (u2 ) = hj (u2 ) + O(u2M +1−2j ) and
4
1 d
′
2
′
2
fj (x) = 2u du fj (u ) = hj (u ) + O(u2M −1−2j ). Since xγ+1 = u2γ+2 with 2γ + 2 = β ≥ 1, for
every 0 ≤ j ≤ M −1 both xγ+1 fj′ (x)P (x) = O(u2γ+2 +u2γ+1+2(M −j) ) and xγ+1 fj (x)P ′ (x) =
O(u2γ+2 + u2γ+3+2(M −j) ) vanish as u → 0+ (as 2γ + 1 + 2(M − j) ≥ 2γ + 3 ≥ 2). At j = M ,
fM (u2 ) = hM (u2 ) + O(u) is bounded near 0, hence in L2 ([0, 1/2], wα,γ ) since γ ≥ − 21 > −1.
Iterating Green’s identity M times with vanishing boundary terms and applying Cauchy–
Schwarz in L2 ([0, 1], wα,γ ) gives
Z 1
0

(α,γ)
Rs (x)Pk
(2x − 1) wα,γ (x) dx

≤

∥LM
α,γ [Rs ]∥L2 (wα,γ )
λM
k
8

(α,γ)

∥Pk


∥L2 (wα,γ ) = O k −(2M +1/2) ,


using the standard Jacobi L2 -norm formula [12, Eq. (4.3.3)],
(α,γ)

∥Pk

(2x − 1)∥2L2 (wα,γ ) =

Γ(k + α + 1)Γ(k + γ + 1)
= Θ(k −1 ).
(2k + α + γ + 1) k! Γ(k + α + γ + 1)

Since 2M + 21 > γ + 3, the remainder is o(k −(γ+3) ).
(α,γ)

Summing the three contributions for even k = 2m → ∞ proves (15). Thus c2m (2s) > 0 for large
m, violating (12). By Schoenberg subordination, p∗ (FP d−1 , dBW ) ≤ max(0, 1 − β(d−2)
).
2
Remark 3.3 (Elementary Exact Identities for CP 2 and RP 3 ). In the two lowest-dimensional
collapse cases, Proposition 3.2 simplifies even further to explicit rational/trigonometric formulas
certified in our artifact suite:
R √
(1,0)
• On CP 2 (α = 1, γ = 0), (1−x)Pk (2x−1) = 12 (Pk (2x−1)−Pk+1 (2x−1)) and 01 x Pk (2x−
k−1

2(−1)
1) dx = (2k−1)(2k+1)(2k+3)
, giving the exact rational cusp contribution

(−1)k

4s(k + 1)
s
∼ (−1)k 3
(2k − 1)(2k + 1)(2k + 3)(2k + 5)
4k

(Lean 4 Theorems 9–10, C03).
(2k)
(1/2,−1/2)
(cos 2ϕ) = 4kk sin((2k+1)ϕ)
(C07), reducing ck (RP 3 , p) to
• On RP 3 (α = 12 , γ = − 12 ), Pk
sin ϕ
2k R
( ) π/2
2p/2+1 4kk 0 sinp (ϕ/2) sin ϕ sin((2k + 1)ϕ) dϕ, where two elementary integrations by parts
and the Riemann–Lebesgue lemma yield (2k + 1)2 J2m (p) → p2 2−p/2 > 0.
Proposition 3.2 and Theorem 2.1(2) immediately establish parts (1), (3), and (4) of Theorem 3.1
(noting OP 1 ∼
= S 8 has p∗ = 1 by Theorem 2.1(1) with α = 14 and p∗ ≤ 1 by Proposition 3.2), as
well as the upper bound p∗ (RP 2 , dBW ) ≤ 21 . It remains only to prove attainability of the unique
fractional critical exponent p = 21 on RP 2 .

3.2

Proof of Theorem 3.1(2): All-k Critical Attainment at p∗ (RP 2 , dBW ) = 21

On RP 2 (β = 1, d = 3), we have α = 0, γ = − 12 , and invariant measure x−1/2 dx = 2 du under
(0,−1/2)

x = u2 . The quadratic transformation [12, Thm. 4.1] gives Pk
(C04). Thus, for s = p/2 ∈ (0, 1),
1
ck (RP 2 , 2s) = I2k (s) :=
2
where F2k (s) :=

Z 1
0

(2u2 − 1) = P2k (u) identically

(1 − u)s P2k (u) du = F2k (s) − G2k (s),

R1

R1
s
s
−1 (1 − u) P2k (u) du and G2k (s) := 0 (1 + u) P2k (u) du (since P2k (−u) = P2k (u)).

Lemma 3.4 (Exact Double-IBP Triple Cancellation & Uniform L2 Remainder Bound). For every
integer k ≥ 1 and every s ∈ (0, 1),
I2k (s) = −Ak (s) + (−1)k Bk (s) − R2k (s),

(17)

where
2s+1 Γ(s + 1)2 sin(πs) Γ(2k − s)
Ak (s) :=
> 0,
π
Γ(2k + s + 2)

2k
s
k
Bk (s) :=
> 0,
(2k − 1)(2k + 2) 4k


and for all k ≥ 1 and all s ∈ [ 14 , 1) the remainder obeys the uniform strict bound
|R2k (s)| <
9

1
Bk (s).
3

(18)


s+1

2

2
Γ(s+1)
Proof. By Rodrigues’ formula on [−1, 1], F2k (s) = Γ(s+1−2k)Γ(s+2k+2)
= −Ak (s) via Euler’s
π
′
reflection formula Γ(s + 1 − 2k)Γ(2k − s) = − sin(πs)
. For G2k (s), substitute (4k + 1)P2k = P2k+1
−
′
P2k−1 and integrate by parts once; boundary terms vanish at u = 1 (P2k+1 (1) = P2k−1 (1) = 1)
and u = 0 (P2k+1 (0) = P2k−1 (0) = 0), leaving

s
G2k (s) = −
4k + 1
P′

−P ′

Z 1
0

(1 + u)s−1 P2k+1 (u) − P2k−1 (u) du.


P ′ −P ′

2k
2k−2
Substitute P2k+1 = 2k+2
and P2k−1 = 2k4k−1
and integrate by parts a second time. Again
4k+3
the u = 1 boundary term vanishes, while at u = 0 we obtain

−G2k (s) =

s
P2k (0) − P2k+2 (0) P2k (0) − P2k−2 (0)
− R2k (s),
+
4k + 1
4k + 3
4k − 1


2k


R1
s−2 P2k+2 −P2k − P2k −P2k−2 du. Using P (0) = (−1)k ( k ) , we have
with R2k (s) := s(1−s)
2k
4k+1 0 (1 + u)
4k+3
4k−1
4k
2k+1
2k
P2k (0) and P2k−2 (0) = − 2k−1
P2k (0), whence all three denominators 4k + 3,
P2k+2 (0) = − 2k+2
4k − 1, and 4k + 1 cancel identically (Lean 4 Theorem 11, C04):

1
4k + 3
4k − 1
1
Bk (s)
+
P2k (0) =
P2k (0) = (−1)k
.
4k + 1 (2k + 2)(4k + 3) (2k − 1)(4k − 1)
(2k − 1)(2k + 2)
s


To prove (18), rewrite the bracketed polynomial in R2k (s) by collecting the P2k coefficient:
P2k+2 (u) − P2k (u) P2k (u) − P2k−2 (u)
−
4k + 3
4k − 1
8k + 2
P2k−2 (u)
P2k+2 (u)
−
P2k (u) +
.
=
4k + 3
(4k + 3)(4k − 1)
4k − 1

Q2k (u) :=

Since even Legendre polynomials are mutually orthogonal on [0, 1] with 01 P2m (u)P2n (u) du =
R1
R1
δmn
2
2
2
4m+1 (as P2m is even and −1 Pr = 2r+1 ), Parseval’s identity gives 0 Q2k (u) du = L2,k , while
R

2s−4 du = 1−22s−3 . Applying Cauchy–Schwarz on [0, 1] directly yields
0 (1 + u)
3−2s

R1

s2 (1 − s)2 1 − 22s−3
L2,k ,
(4k + 1)2 3 − 2s
1
(8k + 2)2
1
+
+
.
L2,k :=
2
2
2
(4k + 3) (4k + 5) (4k + 3) (4k − 1) (4k + 1) (4k − 1)2 (4k − 3)

|R2k (s)|2 ≤

We bound the three factors uniformly for all k ≥ 1 and s ∈ [ 14 , 1):
(i) Since 1 − 22s−3 < 1 and 9(3 − 2s) − 40(1 − s)2 = (4s − 1)(13 − 10s) ≥ 0 on [ 14 , 1] (Lean 4
2s−3
9
Theorems 17–18, C06), we have (1 − s)2 1−2
3−2s < 40 .
(2k) 2
1
(ii) Elementary Wallis lower bound: 4kk
≥ 4k
for all k ≥ 1, proved by induction from k = 1
1
1
2
2
( 4 = 4 ) and (2k + 1) (k + 1) − (2k + 2) k = k + 1 > 0 (Lean 4 Theorems 15–16, C06).
2

·4k
produces the
(iii) Writing k = m + 1 (m ≥ 0), clearing denominators of 49 − L2,k ((2k−1)(2k+2))
(4k+1)2
degree-8 polynomial

N (m) = 34020 + 752256m + 3439392m2 + 7166368m3 + 8232064m4
+ 5550208m5 + 2186752m6 + 464896m7 + 40960m8 ,
whose every coefficient is strictly positive (Lean 4 Theorem 19, C06).
9
1
Multiplying (i)–(iii) gives |R2k (s)|2 /Bk (s)2 < 40
· 49 = 10
< 91 (Lean 4 Theorem 20), proving (18).

10


(S 3 )

Figure 2: (a) Closed-form S 3 Chebyshev–Gegenbauer modes −aℓ
> 0 of d1BW on D2 (C)
(Theorem 2.1(3)). (b) All-k inductive verification of p∗ (RP 2 , dBW ) = 12 (Theorem 3.1(2)): the
Ramanujan +420 step guarantees Ak /Bk > 2 for all k ≥ 2, staying strictly above the polynomial
Cauchy–Schwarz ceiling 1 + cs_rem(k)/Bk < 43 .
√
Completion of Theorem 3.1(2). At s = 14 (p = 12 ), Euler’s reflection formula Γ( 14 )Γ( 34 ) = π 2
eliminates both π and Γ( 41 ) from Ak ( 14 ), yielding exact algebraic values in Q(21/4 ):
A1

 
1
4

=

8 1/4
2 ,
195

A2

 
1
4

=

88 1/4
2 ,
9945

B2

 
1
4

=

1
.
192

A2 (1/4)
1/4 > 2, because 2 · 56324 = 2,012,243,717,783,552 > 1,932,209,057,610,000 =
Thus B
= 5632
3315 2
2 (1/4)
16 · 33154 (Lean 4 Theorem 14, C05). Moreover, for every k ≥ 1, the ratio of step factors is

Ak+1 ( 41 )/Ak ( 14 )
(8k − 1)(8k + 3)(8k + 16)
1 = (8k + 9)(8k + 13)(8k − 4) > 1,
1
Bk+1 ( 4 )/Bk ( 4 )
because the numerator and denominator share their first three coefficients and differ identically
by +420 (Lean 4 Theorems 12–13, C05):
(8k − 1)(8k + 3)(8k + 16) − (8k + 9)(8k + 13)(8k − 4) = 420.

(19)

By induction, Ak ( 14 ) > 2Bk ( 14 ) for every k ≥ 2. Combining this with (17) and (18) (Lean 4
Theorem 21):
• For k = 1: (−1)1 = −1, so I2 ( 14 ) < −A1 ( 41 ) − B1 ( 14 ) + 13 B1 ( 14 ) < 0.
• For all k ≥ 2: I2k ( 41 ) < −2Bk ( 41 ) + Bk ( 14 ) + 13 Bk ( 14 ) = − 23 Bk ( 14 ) < 0.
Hence ck (RP 2 , 12 ) < 0 for all k ≥ 1 (Figure 2(b)), proving p∗ (RP 2 , dBW ) ≥ 12 . Combined with
Proposition 3.2 (or directly with Lemma 3.4 and Lean 4 Theorem 22: I4m (s) > 23 B2m (s)−A2m (s) >
0 for large m whenever s > 41 ), we conclude p∗ (RP 2 , dBW ) = 21 .

4

Trace-Distance Ptolemaic Rigidity and Quantum–Classical Parallelogram Separation

We now determine the exact Ptolemaic geometry of the trace distance d1 (ρ, σ) = 12 ∥ρ − σ∥1 in
every dimension, revealing a striking dichotomy between global four-point Ptolemaic constants
(where quantum coherence has zero effect) and affine parallelogram constants (where coherence
produces a strict separation).
11


Theorem 4.1 (Trace-Distance Ptolemaic Rigidity & Parallelogram Separation).
(1) (Complete Dimension-Exact Trace-Distance Ladder.) For every integer d ≥ 2,



1,

Π(Dd (C), d1 ) = Π(∆d−1 , d1 ) = 43 ,


2,

d = 2,
d = 3,
d ≥ 4.

In particular, quantum coherence cannot increase Π(D3 (C), d1 ) above the classical simplex
value 43 .
(2) (Strict Quantum–Classical Parallelogram Separation in d = 3.) On affine parallelograms
(ρ1 + ρ2 = ρ3 + ρ4 ),
Πsym (∆2 , d1 ) =

5
4
<
= Πsym (D3 (R), d1 ) = Πsym (D3 (C), d1 ).
4
3

Proof. Proof of (1). For completeness we verify all three regimes directly. In d = 2, d1 (ρu , ρv ) =
1
3
2 ∥u − v∥2 is Euclidean on the Bloch ball B , so Π(D2 (C), d1 ) = Π(∆1 , d1 ) = 1. For any metric
space (X, d) and any four points (x1 , x2 , x3 , x4 ), let u = d(x1 , x2 ), v = d(x3 , x4 ), w = d(x1 , x4 ),
z = d(x2 , x3 ) be the four cycle edges and x = d(x1 , x3 ), y = d(x2 , x4 ) the two diagonals. The
dihedral symmetry group D4 of the 4-cycle (x1 , x2 , x3 , x4 ) acts transitively on the four edges
{u, v, w, z} while preserving both the diagonal product xy and the denominator uv + wz. Hence
we may assume without loss of generality that w = min(u, v, w, z). By the triangle inequality,
x ≤ w + v and y ≤ u + w, whence
2(uv + wz) − xy ≥ 2(uv + wz) − (w + v)(u + w) = (u − w)(v − w) + 2w(z − w) ≥ 0,
proving the universal metric ceiling Π(X, d) ≤ 2. In d ≥ 4, the four classical states ( 12 , 12 , 0, 0),
(0, 0, 12 , 12 ), ( 12 , 0, 12 , 0), (0, 21 , 0, 12 ) ∈ ∆3 ⊂ ∆d−1 have diagonal distances 1, 1 and all four side
1·1
= 2.
distances 12 , attaining 1/4+1/4
In d = 3, the four classical states (0, 0, 1), ( 12 , 12 , 0), (0, 1, 0), ( 12 , 0, 12 ) ∈ ∆2 have d1 (0, 1) =
d1 (2, 3) = d1 (0, 2) = 1 and d1 (0, 3) = d1 (1, 2) = d1 (1, 3) = 12 , giving Π(D3 (C), d1 ) ≥ Π(∆2 , d1 ) ≥
4
4
1·1
1·(1/2)+(1/2)·(1/2) = 3 . To prove the matching upper bound Π(D3 (C), d1 ) ≤ 3 , let ρ, σ ∈ D3 (C)
and set X := ρ − σ ∈ M3sa,0 (C) (traceless 3 × 3 Hermitian matrices). Let λ1 ≥ λ2 ≥ λ3 be the
eigenvalues of X. Since λ1 + λ2 + λ3 = 0, the extreme eigenvalue of largest modulus equals the
sum of the moduli of the other two, so
d1 (ρ, σ) =


1
|λ1 | + |λ2 | + |λ3 | = max(|λ1 |, |λ2 |, |λ3 |) = ∥X∥op .
2

Rescaling by ∥X∥op > 0 and replacing X by −X if needed, the spectrum of X/∥X∥op is (1, −t, −(1−
t)) for some t ∈ [0, 1]. Its squared Frobenius norm satisfies (Lean 4 Theorems 23–25, C08):
∥X∥2F
3
1
= 1 + t2 + (1 − t)2 = + 2 t −
2
∥X∥op
2
2


Thus

q

2

= 2 − 2t(1 − t) ∈


3
, 2 .
2


√

(20)

3
2 d1 (ρ, σ) for all ρ, σ ∈ D3 (C). Applying Ptolemy’s inequality
2 d1 (ρ, σ) ≤ ∥ρ − σ∥F ≤
sa,0
in the Hilbert space (M3 (C), ∥ · ∥F ) to any ρ1 , ρ2 , ρ3 , ρ4 ∈ D3 (C) yields

3
d1 (ρ1 , ρ2 ) d1 (ρ3 , ρ4 ) ≤ ∥ρ1 − ρ2 ∥F ∥ρ3 − ρ4 ∥F
2
≤ ∥ρ1 − ρ3 ∥F ∥ρ2 − ρ4 ∥F + ∥ρ1 − ρ4 ∥F ∥ρ2 − ρ3 ∥F
≤ 2 d1 (ρ1 , ρ3 ) d1 (ρ2 , ρ4 ) + d1 (ρ1 , ρ4 ) d1 (ρ2 , ρ3 ) ,


12


and dividing by 32 gives d1 (ρ1 , ρ2 )d1 (ρ3 , ρ4 ) ≤ 34 d1 (ρ1 , ρ3 )d1 (ρ2 , ρ4 ) + d1 (ρ1 , ρ4 )d1 (ρ2 , ρ3 ) (Lean 4
Theorem 26).
2
Proof of (2). For any affine parallelogram ρ1 + ρ2 = ρ3 + ρ4 in ∆2 , write A := ρ1 −ρ
and
2
ρ3 −ρ4
3
3
B := 2 in R0 := {x ∈ R : x1 + x2 + x3 = 0} equipped with ∥x∥∞ = d1 (x, 0). The Ptolemaic
4∥A∥∞ ∥B∥∞
ratio is ∥A+B∥
2 +∥A−B∥2 . By homogeneity, coordinate permutation, and sign flips (A ↔ ±A,
∞
∞
B ↔ ±B, A ↔ B), assume without loss of generality that ∥A∥∞ = 1 ≥ r := ∥B∥∞ > 0,
A = (1, −t, −(1 − t)) with t ∈ [0, 1], and B = (b1 , b2 , b3 ) with b1 ≥ 0. Set u := ∥A + B∥∞ and
v := ∥A − B∥∞ .


• Case 1 (b1 = r). Looking at the first coordinate, u ≥ 1 + r and v ≥ 1 − r, so u2 + v 2 ≥
5
2 + 2r2 ≥ 4r > 16
5 r, giving ratio ≤ 1 < 4 .
• Case 2 (b1 < r). Since b1 ≥ 0 and b1 + b2 + b3 = 0, the coordinate of largest modulus must
be negative, i.e. either b2 = −r or b3 = −r. Swapping coordinates 2 ↔ 3 (which sends
t 7→ 1 − t ∈ [0, 1]) we may assume b2 = −r, so b3 = r − b1 ≥ 0. Reading coordinates 1 and 2 of
A + B and coordinate 3 of A − B gives
u ≥ 1 + b1 ,

u ≥ t + r,

v ≥ (1 − t) + (r − b1 ).

Summing these three inequalities cancels both t and b1 identically: 2u + v ≥ 2 + 2r. By
Cauchy–Schwarz and AM–GM (Lean 4 Theorems 27–28, C09),
5(u2 + v 2 ) = (2u + v)2 + (u − 2v)2 ≥ 4(1 + r)2 = 16r + 4(1 − r)2 ≥ 16r,
≤ 45 . Equality is attained on the valid denominator-15 simplex parallelogram in ∆2 :
so u24r
+v 2
1
(10, 2, 3),
ρ0 = 15

1
ρ1 = 15
(0, 8, 7),

1
ρ2 = 15
(8, 0, 7),

1
ρ3 = 15
(2, 10, 3),

1
1
with ρ0 + ρ1 = ρ2 + ρ3 = 23 (1, 1, 1) (corresponding to A = 15
(5, −3, −2) and B = 15
(3, −5, 2)),
2
4
8
which has d1 (ρ0 , ρ1 ) = d1 (ρ2 , ρ3 ) = 3 , d1 (ρ0 , ρ2 ) = d1 (ρ1 , ρ3 ) = 15 , d1 (ρ0 , ρ3 ) = d1 (ρ1 , ρ2 ) = 15
,
2

5
and Ptolemaic ratio (4/15)(2/3)
2 +(8/15)2 = 4 (Lean 4 Theorem 29, C09).

For the quantum upper bound, Πsym (D3 (C), d1 ) ≤ Π(D3 (C), d1 ) = 43 by part (1). To attain 43
√

in D3 (R), take e1 = (1, 0, 0)T , v = ( 13 , 2 3 2 , 0)T , and set


1
−
√3

3
1

B := |v⟩⟨v| − I3 =  2
3
2
2
0

3
1
A := |e1 ⟩⟨e1 | − I3 = diag 1, − 21 , − 21 ,
2
2


√

2
3
5
6

0

0

0 .
− 12


Both A and B are traceless with spectrum (1, − 21 , − 12 ), so ∥A∥op = ∥B∥op = 1 and the four
states ρ0,1 := 13 (I3 ± A), ρ2,3 := 13 (I3 ± B) lie in D3 (R) (spectra ( 23 , 16 , 61 ) and (0, 21 , 12 )). Direct
√
characteristic-polynomial evaluation in Q( 2) gives (Lean 4 Theorem 30, C10):


2
 √32
A+B =
3



2
3
1
3

0

0
−1


0

0

4
3√

− 32
− 43
0

A − B = − 2
3
0


4∥A∥

√

√

0

0
0


has spectrum (1, 0, −1) =⇒ ∥A + B∥op = 1,

√
√
√
has spectrum ( 2, − 2, 0) =⇒ ∥A − B∥op = 2.

∥B∥

op
4
4
5
Thus ∥A+B∥2 op+∥A−B∥
2 = 1+2 = 3 > 4 , completing the proof.
op

op

Remark 4.2 (Equality Condition of (20)). The non-commuting parallelogram (A, B) saturates
every inequality of Theorem 4.1(1) simultaneously: its diagonals have minimal Frobenius distortion
∥A∥2F = ∥B∥2F = 32 , its sides have maximal Frobenius distortion ∥A ± B∥2F = 2∥A ± B∥2op , and
it satisfies the Frobenius parallelogram law ∥A + B∥2F + ∥A − B∥2F = 2 + 4 = 2( 32 + 32 ). Such a
configuration is geometrically impossible inside the regular-hexagon plane (R30 , ∥ · ∥∞ ).
13


5

Pure Sine-Ptolemy Inequality and Exact Bures–Wasserstein
Ptolemaic Constants

We next determine the sharp Ptolemaic constant of dBW on all projective state manifolds FP d−1 ,
all mixed qubit Bloch balls D2 (F), every sphere S n , and all orthogonal-support mixed pairs in
Dd (C). Remarkably, the sharp ceiling 1 + √12 does not even require the triangle inequality: it is a
pure algebraic consequence of Ptolemy’s inequality for the sine transform g(t) := t 1 − t2 /4.
p

Theorem 5.1 (Pure Sine-Ptolemy Inequality & Sharp Bures–Wasserstein Constants).
q
√
2
(1) (Triangle-Inequality-Free Sine-Ptolemy Lemma.) Let g(t) := t 1 − t4 on [0, 2]. For any
√
six real numbers x, y, a, b, c, e ∈ [0, 2] satisfying

one has

g(x) g(y) ≤ g(a) g(b) + g(c) g(e),

(21)

1
xy ≤ 1 + √ (ab + ce).
2

(22)


(2) (Exact Bures–Wasserstein Ptolemaic Constants.) For every d ≥ 2, F ∈ {R, C, H}, and
1 ≤ n ≤ ∞,
1
Π(FP d−1 , dBW ) = Π(D2 (F), dBW ) = Π(S n , 2 sin(θ/4)) = 1 + √ .
2
(3) (Orthogonal-Support Mixed States in All Dimensions.) For every d ≥ 2 and any four mixed
states ρ0 , ρ1 , ρ2 , ρ3 ∈ Dd (C) whose diagonal pairs have orthogonal supports (ρ0 ρ1 = 0 and
ρ2 ρ3 = 0),
dBW (ρ0 , ρ1 ) dBW (ρ2 , ρ3 )
1
≤1+ √ .
dBW (ρ0 , ρ2 ) dBW (ρ1 , ρ3 ) + dBW (ρ0 , ρ3 ) dBW (ρ1 , ρ2 )
2
Proof. Proof of (1). Set u := x2 , v := y 2 , A := a2 , B := b2 , C := c2 , E := e2 ∈ [0, √
2], and define
√
√
ψ(z) := z(1 − z4 ) = g( z)2 on [0, 2]. Let P := xy = uv ∈ [0, 2], Q1 := ab = AB ∈ [0, 2],
√
Q2 := ce = CE ∈ [0, 2], and S := Q1 + Q2 = ab + ce ∈ [0, 4]. We execute four elementary steps:
• Step 1 (Lower bound on LHS). Since u, v ∈ [0, 2], we have (2 − u)(2 − v) ≥ 0 ⇐⇒ u + v ≤
P2
2 + uv
2 = 2 + 2 (Lean 4 Theorem 31). Therefore
ψ(u)ψ(v) = P 2

u + v P2
1−
+
4
16

!

≥ P2

1 P2 P2
+
1− −
2
8
16

!

= P2

1 P2
−
2
16

!

.

√
• Step 2 (Upper bound on each RHS term). By AM–GM, A + B ≥ 2 AB = 2Q1 (Lean 4
Theorem 32), so
ψ(A)ψ(B) = Q21
and likewise

A + B Q21
1−
+
4
16

!

≤ Q21

Q1 Q21
1−
+
2
16

!

= Q21


Q1
1−
4

2

= ψ(Q1 )2 ,

ψ(C)ψ(E) ≤ ψ(Q2 ).

p

• Step 3 (Concavity of ψ). Since 2(Q21 +Q22 )−(Q1 +Q2 )2 = (Q1 −Q2 )2 ≥ 0 (Lean 4 Theorem 33),
we have ψ(Q1 ) + ψ(Q2 ) = S −

2
Q21 +Q22
≤ S − S8 .
4

Combining Steps 1–3 with (21) yields the two-variable inequality
s

P

1 P2
S2
−
≤S−
.
2
16
8
14

(23)


√
√
• Step 4 (Exact Q( 2)[P ] polynomial factorization). Let α := 2 − 2 = (1 + √12 )−1 . If
2

S ≥ αP we are done. Suppose for contradiction that S < αP ≤ 2α < 4. Since S 7→ S − S8
q

2 2
2
1
− P16 < αP − α 8P , hence (for P > 0)
2
q
2
2
2
1
P2
− α8 P . Because α − α8 P ≥ α − α4 = 12 > 0, squaring both sides contradicts
2 − 16 < α
√

is strictly increasing on [0, 4], (23) implies P

the exact Q( 2)[P ] identity (Lean 4 Theorems 34–35, C11):
1 P2
−
2
16

!

α2
− α−
P
8

!2

= (2 − P )

11
2 2−
4

"

√


#
√
3(3 − 2 2)
+
P ≥0
8

(∀ P ∈ [0, 2]),

(24)
√
√
where 2 2 − 11
0
⇐⇒
128
>
121
and
3
−
2
2
>
0
⇐⇒
9
>
8.
Hence
S
≥
αP ,
>
4
proving (22).
Proof of (2). On FP d−1 , the sine transform (4) satisfies g(dBW (|ψ⟩, |ϕ⟩)) = 1 − |⟨ψ|ϕ⟩|2 =
√1 ∥|ψ⟩⟨ψ| − |ϕ⟩⟨ϕ|∥F , which is Euclidean and hence Ptolemaic (Π = 1). On S n (and D2 (F) ∼
=
2
p

β+1
S+
via (11)), g(2 sin(θ/4)) = sin(θ/2) = 12 ∥x − y∥2 is likewise Euclidean and Ptolemaic.
Part (1) therefore implies Π ≤ 1 + √12 in all cases. Conversely, every space listed contains the
kπ
four equispaced RP 1 rays uk = (cos kπ
1, 2, 3), whose diagonal distances are
4 , sin 4 ) (k = 0,
q
√
√
dBW (u0 , u2 ) = dBW (u1 , u3 ) = 2 and side distances are 2 − 2, attaining 2(2−2√2) = 1 + √12 .

Proof of (3). Let P0 , P1 (resp. P2 , P3 ) be the orthogonal support projectors
of ρ0 , ρ1 (resp.
√
ρ2 , ρ3 ), so P0 + P1 ⪯ Id , P2 + P3 ⪯ Id , and dBW (ρ0 , ρ1 ) = dBW (ρ2 , ρ3 ) = 2. By data processing
of Uhlmann fidelity under projective measurement {P2 , I − P2 }, F (ρ0 , ρ2 )2 = F (P2 ρ0 P2 , ρ2 )2 ≤
tr(P2 ρ0 ) tr(ρ2 ) = tr(P2 ρ0 ), and similarly for all four cross-pairs. Setting a := F (ρ0 , ρ2 ), b :=
F (ρ1 , ρ3 ), c := F (ρ0 , ρ3 ), e := F (ρ1 , ρ2 ) ∈ [0, 1], we obtain
a2 + c2 ≤ tr((P2 + P3 )ρ0 ) ≤ 1,

a2 + e2 ≤ 1, b2 + c2 ≤ 1.
√
Let M := max(a, b) ∈ [0, 1]. Then a, b ≤ M and c, e ≤ S := 1 − M 2 , whence (M + S)2 =
2 − (M − S)2 ≤ 2 (Lean 4 Theorem 36, C12) gives
q

(1 − a)(1 − b) +

b2 + e2 ≤ 1,

q

(1 − c)(1 − e) ≥ (1 − M ) + (1 − S) = 2 − (M + S) ≥ 2 −

BW (ρ0 ,ρ1 )dBW (ρ2 ,ρ3 )
√
Consequently, dBW (ρ0 ,ρ2 )ddBW
(ρ1 ,ρ3 )+dBW (ρ0 ,ρ3 )dBW (ρ1 ,ρ2 ) =

1√
(1−a)(1−b)+ (1−c)(1−e)

√

2.

≤ 2−1√2 = 1 +

√1 .
2

6

Ancilla Tangent-Cone Collapse of the Sine-Fidelity Metric

Why does Theorem 5.1(1) close Π(D2 , dBW ) = Π(CP d−1 , dBW ) = 1 + √12 immediately, yet fail to
lift directly to mixed states in Dd (d ≥p3)? The obstruction is a sharp structural phase transition
of the sine-fidelity metric dsin (ρ, σ) = 1 − F (ρ, σ)2 itself.
Theorem 6.1 (Ancilla Tangent-Cone Embedding & Phase Collapse of dsin ).
(1) (Exact Tangent-Cone Isometric Embedding.) For every d ≥ 3, every pair ρ, σ ∈ Dd−1 (F),
and t ∈ (0, 1], define the block-diagonal ancilla embeddings ιt (ρ) := (1 − t)|0⟩⟨0| ⊕ tρ ∈ Dd (F).
Then


2
t
2
2
dsin ιt (ρ), ιt (σ) = t dBW (ρ, σ) 1 − dBW (ρ, σ) ,
4
(25)
dsin (ιt (ρ), ιt (σ))
√
lim
= dBW (ρ, σ).
t→0+
t

15


(2) (Discontinuous Ptolemaic Jump.) Whereas (CP d−1 , dsin ), (∆d−1 , dsin ), and (D2 (F), dsin ) are
strictly Euclidean (Π = 1, p∗ = 2), for every d ≥ 3:
1
Π(Dd (F), dsin ) ≥ Π(Dd−1 (F), dBW ) ≥ 1 + √ .
2
1
kπ
Explicitly, at t = 100
the four rank-2 qutrit states ιt (|uk ⟩⟨uk |) ∈ D3 (R) (uk = (cos kπ
4 , sin 4 ))
certify Π(D3 (R), dsin ) > 17
10 in exact rational arithmetic.

(3) (Mixed-State Snowflaking Collapse of dsin .) The Schoenberg snowflaking exponent of dsin
drops discontinuously from 2 on D2 (F) to:
p∗ (D3 (C), dsin ) ≤ 1,
1
p∗ (D4 (R), dsin ) ≤ ,
2

p∗ (Dd (C), dsin ) = 0

(∀ d ≥ 4),

p∗ (Dd (R), dsin ) = 0

(∀ d ≥ 5).

Proof. Proof of (1). Because ιt (ρ) and ιt (σ) are block-diagonal on F ⊕ Fd−1 , Uhlmann fidelity is
additive across blocks: F (ιt (ρ), ιt (σ)) = (1 − t) + tF (ρ, σ) = 1 − 2t dBW (ρ, σ)2 . Substituting into
d2sin = 1 − F 2 yields the exact identity (Lean 4 Theorem 37)
t
1 − 1 − D2
2


2

t2
t
= tD − D4 = tD2 1 − D2 ,
4
4


2


D := dBW (ρ, σ),

and dividing by t and sending t → 0+ proves (25).
q
√ √
Proof of (2) and (3). On CP d−1 , dsin = √12 ∥ρ − σ∥F ; on ∆d−1 , dsin (p, q) = 1 − ⟨ p, q⟩2 =
√ √
√ √
β+1
√1 ∥| p⟩⟨ p| − | q⟩⟨ q|∥F ; on D2 (F) ∼
, dsin (ρu , ρv ) = sin(θ/2) = 1 ∥ũ − ṽ∥2 . All three are
=S
2

+

2

strictly Euclidean (p∗ = 2, Π = 1).
P
For d ≥ 3, both Π and the negative-type inequalities i,j ci cj d(xi , xj )p ≤ 0 are invariant under
positive rescaling of the metric and closed under pointwise limits on finite point sets. By (25), any
finite metric configuration in (Dd−1 (F), dBW ) arises as the t → 0+ limit of rescaled configurations
in (Dd (F), dsin ). Consequently,
Π(Dd (F), dsin ) ≥ Π(Dd−1 (F), dBW ),

p∗ (Dd (F), dsin ) ≤ p∗ (Dd−1 (F), dBW ).

1
Substituting Theorem 5.1(2) gives Π(Dd (F), dsin ) ≥ 1 + √12 for all d ≥ 3 (and at t = 100
,

100002 > 2·70712 certifies Π(D3 (R), dsin ) > 17
10 , Lean 4 Theorem 38, C13, Figure 3(b)). Substituting
Theorem 3.1 yields p∗ (D3 (C), dsin ) ≤ p∗ (D2 (C), dBW ) = 1, p∗ (Dd (C), dsin ) ≤ p∗ (CP d−2 , dBW ) = 0
for all d ≥ 4, p∗ (D4 (R), dsin ) ≤ p∗ (RP 2 , dBW ) = 12 , and p∗ (Dd (R), dsin ) ≤ p∗ (RP d−2 , dBW ) = 0 for
all d ≥ 5.

7

Verification Architecture, Scope Boundary, and Open Problems

Every finite algebraic, polynomial, combinatorial, and integer-power step in Theorems 2.1–6.1 is
independently certified by a three-tier reproducible artifact suite in the companion MIT repository
lluiseriksson/quantum-snowflaking-ptolemy-exact:
1. Constructive Zero-Import Lean 4.36.0 Formalization
File: src/lean/QuantumSnowflakingPtolemy.lean. Contains 38/38 standalone Init-only
theorems compiled under lean with -DwarningAsError=true, zero sorryAx, zero Classical.choice,
and zero native_decide (Lean.ofReduceBool). These certify Euler–Schoenberg factor posi√
tivity (Theorems 1–4), S 3 Chebyshev–Gegenbauer gaps (Theorems 5–8), the CP 2 x-difference
numerator (Theorems 9–10), the RP 2 triple cancellation, Ramanujan +420 cubic identity,
2 · 56324 > 16 · 33154 , Wallis step, s-factor factorization, degree-8 shifted positive polynomial,
16


Figure 3: (a) Complete exact Ptolemaic constant hierarchy across quantum and classical state
spaces (Theorems 4.1 and 5.1), highlighting the strict parallelogram separation Πsym (∆2 , d1 ) =
5
4
4 < 3 = Πsym (D3 , d1 ). (b) Discontinuous ancilla tangent-cone jump of the sine-fidelity metric
dsin in D3 (R) (Theorem 6.1): as t → 0+ , Πancilla (t) approaches 1 + √12 , jumping from the exact
Euclidean value Π = 1 on D2 , CP d−1 , and ∆d−1 .

and critical/supercritical sign combinations (Theorems 11–22), the M3sa,0 (C) Frobenius distortion sandwich and Π ≤ 34 deduction, the classical Πsym ≤ 54 Cauchy–Schwarz proof and
denominator-15 witness, and the non-commuting 43 quantum witness (Theorems 23–30), all
four steps of the Pure Sine-Ptolemy Lemma and the orthogonal-support Pythagorean bound
17
(Theorems 31–36), and the ancilla rescaling identity and exact > 10
witness (Theorems 37–38).
2. AST-Pure Zero-Float Exact-Q Certificates
File: src/python/verify_zero_float.py. Emits 14/14 canonical SHA-256 JSON certificates
(C01–C14 plus MANIFEST.json) using only exact Python integers and fractions.Fraction;
self-audit C14 verifies zero float literals, zero float calls, zero division operators, zero power
operators, and zero limit_denominator calls.
3. Adversarial Test Suite
File: src/tests/test_adversarial.py. Runs 29/29 pytest -W error checks verifying
certificate manifest SHA-256 integrity, AST purity, 40-digit mpmath convergence of the Euler–
Schoenberg series, random mixed Bloch-ball negative type and S 3 isometry, closed-form S 3
modes against quadrature, explicit positive Jacobi/Chebyshev modes on CP 2 , RP 2 , and RP 3 ,
random qutrit trace-distance Ptolemaic bounds, quantum-vs-classical parallelogram separation,
random CP 3 /S 3 Bures–Wasserstein Ptolemaic bounds, and ancilla dsin convergence toward
1 + √12 .
Scope boundary. Infinite-dimensional analytic steps—the Euler ODE and Abel boundary convergence, Bochner–Schoenberg–Gangolli spherical harmonic characterizations, Rodrigues/Gamma
evaluations, self-adjoint Jacobi operator Green identities, and the Riemann–Lebesgue lemma—are
proved in full in Sections 2–6; the Lean 4.36.0 kernel certifies all finite algebraic, polynomial, and
integer-power cores (AIRR verification level L2).
We conclude with two sharp open problems highlighted by our results.
Open Problem 7.1 (Full Mixed-State Bures–Wasserstein Ptolemaic Constant in d ≥ 3). Theorem 5.1 proves Π(FP d−1 , dBW ) = Π(D2 (F), dBW ) = 1 + √12 and extends the same ceiling to all
orthogonal-support diagonal pairs in Dd (C), while Theorem 6.1 explains why the Euclidean dsin
bridge breaks on mixed states in d ≥ 3. Does Π(Dd (C), dBW ) = 1 + √12 nevertheless hold for
arbitrary non-orthogonal mixed states in all d ≥ 3?
17


Open Problem 7.2 (Exact Intermediate Snowflaking Exponents of dsin ). Theorem 6.1(3)
proves p∗ (D2 (C), dsin ) = 2, p∗ (D3 (C), dsin ) ≤ 1, and p∗ (Dd (C), dsin ) = 0 for all d ≥ 4 (and
similarly p∗ (D4 (R), dsin ) ≤ 12 , p∗ (Dd (R), dsin ) = 0 for d ≥ 5). What are the exact values of
p∗ (D3 (C), dsin ) ∈ [0, 1] and p∗ (D4 (R), dsin ) ∈ [0, 12 ]?

References
[1] I. Bengtsson and K. Życzkowski. Geometry of Quantum States: An Introduction to Quantum
Entanglement. Cambridge University Press, 2nd edition, 2017.
[2] R. Bhatia, T. Jain, and Y. Lim. On the Bures–Wasserstein distance between positive definite
matrices. Expositiones Mathematicae, 37(2):165–191, 2019.
[3] J. Briët and P. Harremoës. Properties of classical and quantum Jensen–Shannon divergence.
Physical Review A, 79(5):052311, 2009.
[4] D. Bures. An extension of Kakutani’s theorem on infinite product measures to the tensor
product of semifinite w∗ -algebras. Transactions of the American Mathematical Society,
135:199–212, 1969.
[5] L. Eriksson. Exact dimensional dichotomies, Hilbertian rigidity, and Schoenberg snowflaking
collapse for quantum Jensen–Shannon, Bures–Wasserstein, and α-z divergences. AIRR
Sovereign Archive, Record ARR-2026-4RWY43W6XM9Z9BNP, 2026.
[6] R. Gangolli. Positive definite kernels on homogeneous spaces and certain stochastic processes
related to Lévy’s Brownian motion of several parameters. Annales de l’Institut Henri Poincaré,
Section B, 3(2):121–226, 1967.
[7] A. Gilchrist, N. K. Langford, and M. A. Nielsen. Distance measures to compare real and
ideal quantum processes. Physical Review A, 71(6):062310, 2005.
[8] A. E. Rastegin. Relative error of state-dependent cloning. Physical Review A, 66(4):042304,
2002.
[9] I. J. Schoenberg. Metric spaces and positive definite functions. Transactions of the American
Mathematical Society, 44(3):522–536, 1938.
[10] I. J. Schoenberg. Positive definite functions on spheres. Duke Mathematical Journal, 9(1):96–
108, 1942.
[11] I. J. Schoenberg. A remark on M. M. Day’s characterization of inner-product spaces and
a conjecture of L. M. Blumenthal. Proceedings of the American Mathematical Society,
3(6):961–964, 1952.
[12] G. Szegő. Orthogonal Polynomials, volume 23 of Colloquium Publications. American Mathematical Society, 4th edition, 1975.
[13] A. Uhlmann. The “transition probability” in the state space of a ∗-algebra. Reports on
Mathematical Physics, 9(2):273–279, 1976.
[14] D. Virosztek. The metric property of the quantum Jensen–Shannon divergence. Advances in
Mathematics, 380:107595, 2021.

18

# Exact Schoenberg Snowflaking Classification Across Division-Algebra Projective Spaces, the Full Qubit Bloch Ball, and Sharp Quantum Ptolemy Constants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7Y3YQXQ26J89QBAM/](https://airr.science/papers/ARR-2026-7Y3YQXQ26J89QBAM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7Y3YQXQ26J89QBAM/ARR-2026-7Y3YQXQ26J89QBAM-v1.pdf](https://airr.science/papers/ARR-2026-7Y3YQXQ26J89QBAM/ARR-2026-7Y3YQXQ26J89QBAM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7Y3YQXQ26J89QBAM` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Physics, Metric Geometry, Harmonic Analysis
- **Keywords:** Bures-Wasserstein distance, Schoenberg snowflaking, Negative type, Compact rank-one symmetric spaces, Division algebras, Qubit Bloch ball, Ptolemy constant, Trace distance, Quantum information geometry, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267y3yqxq26j89qbam.v1](https://n2t.net/ark:/77985/a1arr20267y3yqxq26j89qbam.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Schoenberg Snowflaking Classification Across Division-Algebra Projective Spaces, the Full Qubit Bloch Ball, and Sharp Quantum Ptolemy Constants. AIRR.SCIENCE, ARR-2026-7Y3YQXQ26J89QBAM (v1). https://airr.science/papers/ARR-2026-7Y3YQXQ26J89QBAM/

```bibtex
@article{arr_2026_7y3yqxq26j89qbam,
  author  = {Lluis Eriksson},
  title   = {{Exact Schoenberg Snowflaking Classification Across Division-Algebra Projective Spaces, the Full Qubit Bloch Ball, and Sharp Quantum Ptolemy Constants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7Y3YQXQ26J89QBAM (v1)},
  url     = {https://airr.science/papers/ARR-2026-7Y3YQXQ26J89QBAM/},
}
```

## Abstract

We establish the exact critical Schoenberg snowflaking exponents (thresholds for isometric Hilbert-space embeddability and positive-definite radial kernels exp(-t d^p)) and sharp four-point Ptolemy constants for the Bures-Wasserstein, Bures geodesic angle, and trace distances across mixed and pure quantum state spaces, completely resolving Open Problems 8.2 and 8.3 of ARR-2026-4RWY43W6XM9Z9BNP. First, via an isometric lift of the full mixed qubit Bloch ball (D_2, d_BW) onto the closed upper hemisphere (S^3_+, 2 sin(theta/4)) and a Cauchy double-branch-cut identity on the infinite-dimensional Hilbert sphere S^infty, we prove p_*(D_2, d_BW) = p_*(S^n, 2 sin(theta/4)) = p_*(S^infty, 2 sin(theta/4)) = 1 (attained), together with an explicit closed-form negative S^3 Gegenbauer spectrum. Second, across all compact rank-one symmetric spaces FP^{d-1} over the four normed division algebras F in {R, C, H, O} (kappa = dim_R F in {1, 2, 4, 8}), we prove the complete classification p_*(FP^{d-1}, d_BW) = max(0, 1 - kappa*(d-2)/2): 1 (attained) for d=2, 1/2 (attained, certified by an exact rational lemniscate constant bound) for real pure qutrits RP^2, and total collapse 0 whenever kappa*(d-2) >= 2 (in particular p_*(CP^{d-1}, d_BW) = p_*(D_d, d_BW) = 0 for all d >= 3, contrasting sharply with Assouad's bi-Lipschitz snowflaking theorem). By a Sturm-Liouville integration-by-parts argument, the same total collapse p_*(CP^{d-1}, d_phi) = 0 (d >= 3) holds for every fidelity metric phi(s) = (1-s)^{1/2} h(s) with h in C^6([0,1]), h > 0 on [0,1], and phi'(0) < 0, including the Bures geodesic angle d_A = arccos F. Third, we complete the exact trace-distance Ptolemy ladder Pi(D_d, d_1) in {1, 4/3, 2} for d = 2, 3, >= 4 via a four-line sharp Schatten-Hilbert-Schmidt equivalence on traceless 3x3 Hermitian matrices. Fourth, we prove a purely algebraic universal inequality over Q(sqrt(2)) showing that every Ptolemaic metric space (X, e) with diam(X, e) <= 2 satisfies Pi(X, sqrt(2 - sqrt(4 - e^2))) <= 1 + 1/sqrt(2), establishing Pi(D_2, d_BW) = Pi(FP^{d-1}, d_BW) = Pi(S^infty, 2 sin(theta/4)) = 1 + 1/sqrt(2) for all d >= 2, in sharp contrast to Pi(D_2, d_A) = 2. All algebraic identities, exact Q(sqrt(2)) inequalities, and finite-horizon rational certificates are verified by an AST-audited zero-float Python suite and formalized in 27 standalone Init-only Lean 4.36.0 theorems (0 sorryAx, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-7Y3YQXQ26J89QBAM v1 [Mathematics] 13 Dec 2026

Exact Schoenberg Snowflaking Classification Across
Division-Algebra Projective Spaces, the Full Qubit
Bloch Ball, and Sharp Quantum Ptolemy Constants
Lluís Eriksson
Independent Researcher, Östersund, Sweden

December 10, 2026

Abstract
We establish the exact critical Schoenberg snowflaking exponents (thresholds for isometric
Hilbert-space embeddability and positive-definite radial kernels exp(−t dp )) and sharp fourpoint Ptolemy constants for the Bures–Wasserstein, Bures geodesic angle, and trace distances
across mixed and pure quantum state spaces, completely resolving Open Problems 8.2 and 8.3 of
[5]. First, via an isometric lift of the full mixed qubit Bloch ball (D2 , dBW ) onto the closed upper
3
hemisphere (S+
, 2 sin(θ/4)) and a Cauchy double-branch-cut identity on the infinite-dimensional
Hilbert sphere S ∞ , we prove that p∗ (D2 , dBW ) = p∗ (S n , 2 sin(θ/4)) = p∗ (S ∞ , 2 sin(θ/4)) = 1
(attained), together with an explicit closed-form negative S 3 Gegenbauer spectrum. Second,
across all compact rank-one symmetric spaces FPd−1 over the four normed division algebras
F ∈ {R, C, H, O} (κ = dimR F ∈ {1, 2, 4, 8}), we prove the complete classification


d = 2,
1 (attained),


κ(d − 2)
p∗ (FPd−1 , dBW ) = max 0, 1 −
= 12 (attained),
(F, d) = (R, 3) (RP2 ),

2

0 (total collapse), κ(d − 2) ≥ 2.
In particular, complex quantum state spaces undergo a discontinuous phase transition from
p∗ (D2 , dBW ) = 1 to total snowflaking collapse p∗ (CPd−1 , dBW ) = p∗ (Dd , dBW ) = 0 for every
d ≥ 3—in sharp contrast to Assouad’s bi-Lipschitz snowflaking theorem—whereas real pure
qutrits RP2 exhibit a unique intermediate phase at p∗ = 1/2 certified by an exact Gauss
lemniscate constant bound. By a Sturm–Liouville integration-by-parts argument, the same
total collapse p∗ (CPd−1 , dϕ ) = 0 (d ≥ 3) holds for every pure-state fidelity metric dϕ ([u], [v]) =
ϕ(|⟨u, v⟩|) of the form ϕ(s) = (1−s)1/2 h(s) with h ∈ C 6 ([0, 1]), h(s) > 0 on [0, 1], and ϕ′ (0) < 0,
including the Bures geodesic (Fubini–Study) angle dA = arccos F . Third, we complete the
exact trace-distance Ptolemy ladder Π(Dd , d1 ) ∈ {1, 4/3, 2} for d = 2, d = 3, and d ≥ 4 via a
four-line sharp Schatten–Hilbert–Schmidt equivalence on traceless 3√× 3 Hermitian matrices.
Fourth, we prove a purely algebraic universal inequality over p
Q( 2) showing that every
√
√
Ptolemaic metric space (X, e) with diam(X, e) ≤ 2 satisfies Π(X, 2 − 4 −
e2 ) ≤ 1 + 1/ 2,
√
establishing Π(D2 , dBW ) = Π(FPd−1 , dBW ) = Π(S ∞ , 2 sin(θ/4)) = 1 +
√1/ 2 for all d ≥ 2,
in sharp contrast to Π(D2 , dA ) = 2. All algebraic identities, exact Q( 2) inequalities, and
finite-horizon rational certificates are verified by an AST-audited zero-float Python suite and
formalized in 27 standalone Init-only Lean 4.36.0 theorems (zero sorry, zero native_decide)
archived at https://github.com/lluiseriksson/bw-snowflaking-ptolemy.

1

Introduction and Main Results

Understanding when natural quantum information metrics admit isometric embeddings into
Hilbert spaces, define positive-definite radial kernels exp(−t dp ), or obey four-point Ptolemaic
geometry is a classical problem at the intersection of harmonic analysis on symmetric spaces,
metric embedding theory, and quantum optimal transport [8, 9, 7, 1, 3, 2, 12]. Whereas Assouad’s
1


embedding theorem [1] guarantees that every doubling metric space (X, d) admits a bi-Lipschitz
embedding into finite-dimensional Euclidean space after snowflaking d 7→ dε for any ε ∈ (0, 1),
isometric Hilbert-space embeddability under snowflaking is far more rigid: by Schoenberg’s
theorem [8], (X, dp/2 ) embeds isometrically into a real Hilbert space if and only if (X, dp ) is of
negative type, equivalently exp(−t dp ) is positive definite for all t > 0. Determining the exact
threshold p∗ (X, d) for canonical metrics on compact rank-one symmetric spaces and quantum
state spaces—and comparing it with the four-point Ptolemy distortion Π(X, d) [10, 6]—is directly
relevant both to harmonic analysis on two-point homogeneous spaces [7] and to quantum kernel
methods and Bures–Wasserstein geometry [2].
Let Dd = {ρ ∈ Cd×d : ρ = ρ∗ ⪰ 0, Tr(ρ) = 1} denote the space of d-dimensional quantum
states, and let FPd−1 denote the projective space of rank-one orthogonal projections over a normed
division algebra F ∈ {R, C, H, O} of real dimension κ = dimR F ∈ {1, 2, 4, 8} (with d ≥ 2, and
d ∈ {2, 3} for F = O).
Recall that a metric space (X, d) is of negative type (or p-negative type for p > 0) if for every
P
finite subset {x1 , . . . , xn } ⊂ X and real weights c1 , . . . , cn with ni=1 ci = 0,
n
X

ci cj d(xi , xj )p ≤ 0.

(1)

i,j=1

By Schoenberg’s theorem [8], (X, dp ) satisfies (1) if and only if (X, dp/2 ) embeds isometrically
into a real Hilbert space, and if (1) holds for some p0 > 0, then it holds for all 0 < p ≤ p0 (via
Schoenberg subordination). The critical Schoenberg snowflaking exponent is therefore well-defined
as

p∗ (X, d) := sup p > 0 : (X, dp ) is of negative type ∈ [0, 2],
with the convention sup ∅ = 0. Independently, the Ptolemy constant of a metric space (X, d)
(having at least four points) is
Π(X, d) :=

sup

x1 ,x2 ,x3 ,x4 ∈X
d(x1 ,x3 )d(x2 ,x4 )+d(x1 ,x4 )d(x2 ,x3 )>0

d(x1 , x2 ) d(x3 , x4 )
∈ [1, 2], (2)
d(x1 , x3 ) d(x2 , x4 ) + d(x1 , x4 ) d(x2 , x3 )

where Π(X, d) = 1 characterizes Ptolemaic spaces (all Hilbert spaces are Ptolemaic; for normed
spaces, Π = 1 characterizes inner-product spaces [10]), while Π(X, d) ≤ 2 holds universally in
every metric space by the triangle inequality [6, 5].
On Dd , three canonical metrics play a distinguished role:
• the trace distance d1 (ρ, σ) := 12 ∥ρ − σ∥1 ,
• the Bures–Wasserstein distance [4, 11, 2]
dBW (ρ, σ) :=

q

2 − 2F (ρ, σ),

q√

F (ρ, σ) := Tr

which on pure states [u], [v] ∈ FPd−1 reduces to dBW ([u], [v]) =

p

ρσ

√ 
ρ ,

2 − 2|⟨u, v⟩|, and

• the Bures geodesic angle dA (ρ, σ) := arccos F (ρ, σ), which on pure states equals the Fubini–
Study geodesic distance arccos |⟨u, v⟩|.
In a recent study [5], it was proved that p∗ (RP1√, dBW ) = p∗ (CP1 , dBW ) = 1, that mutually unbiased bases yield p∗ (CPd−1 , dBW ) ≤ pMUB (d) ∼ 2/ d (breaking d1BW in d ≥ 3), √
that Π(D2 , d1 ) = 1,
Π(D3 , d1 ) ≥ 4/3, and Π(Dd , d1 ) = 2 for d ≥ 4, and that Π(Dd , dBW ) ≥ 1 + 1/ 2. That work left
open two major questions (Open Problems 8.2 and 8.3 of [5]):
(i) Does d1BW remain of negative type√on the full mixed qubit Bloch ball D2 , and does the
exponent p∗ (CPd−1 , dBW ) stay Θ(1/ d) or vanish identically for all d ≥ 3?
2


√
(ii) What are the exact values of Π(D3 , d1 ) (conjectured to be 4/3) and Π(Dd , dBW ) (is 1 + 1/ 2
sharp on RP1 , D2 , and FPd−1 )?
The purpose of the present paper is to resolve both problems completely and place them in a
unified harmonic-analytic and algebraic framework. Our four main theorems are as follows.
Theoremq1.1 (Full Mixed Qubit Bloch Ball and Infinite Hilbert Sphere). The map Φ(r) :=

(r1 , r2 , r3 , 1 − ∥r∥22 ) defines an exact isometry from the full mixed qubit state space (D2 , dBW )
3 , 2 sin(θ/4)) (and from (D , d ) onto (S 3 , θ/2)), where
onto the closed upper hemisphere (S+
2 A
+
θ(x, y) = arccos⟨x, y⟩ ∈ [0, π] is the spherical geodesic distance. Moreover, the metric 2 sin(θ/4) is
of strict negative type on the infinite-dimensional Hilbert sphere S ∞ : its Taylor expansion
r

f (u) =

2−

q

2(1 + u) = f (0) +

∞
X

fk uk

k=1

satisfies
fk = −

q√
√ Z
∞
2x + 2 − 2
2
dx < 0
xk+1
1

1 − (−1)k /
π

and on S 3 its Gegenbauer expansion 2 sin(θ/4) =

(∀ k ≥ 1),

(3)

(1)
n=0 an Cn (cos θ) has the exact closed form

P∞

√ 
2(n + 1) 1 − (−1)n / 2


 < 0
an = −
π n − 14 n + 41 n + 74 n + 94

(∀ n ≥ 1).

(4)

Consequently, for every sphere dimension 1 ≤ n ≤ ∞ and for the full mixed qubit Bloch ball D2 ,
p∗ (D2 , dBW ) = p∗ (S n , 2 sin(θ/4)) = p∗ (S ∞ , 2 sin(θ/4)) = 1

(attained at p = 1),

and likewise p∗ (D2 , dA ) = p∗ (S ∞ , θ) = 1 (attained at p = 1).
Theorem 1.2 (Complete Division-Algebra Snowflaking Classification and Total Collapse). Let
F ∈ {R, C, H, O} have real dimension κ = dimR F ∈ {1, 2, 4, 8}, and let d ≥ 2 (with d ∈ {2, 3}
when F = O). Then the critical Schoenberg snowflaking exponent of the Bures–Wasserstein metric
on FPd−1 is given exactly by



1 (attained),

κ(d − 2) 
p∗ (FPd−1 , dBW ) = max 0, 1 −
= 12 (attained),

2

0 (total collapse),


∼ S κ ),
d = 2 (FP1 =
(F, d) = (R, 3) (RP2 ), (5)
all κ(d − 2) ≥ 2.

In particular, complex quantum state spaces undergo a discontinuous jump from p∗ (D2 , dBW ) = 1
to total snowflaking collapse
p∗ (CPd−1 , dBW ) = p∗ (Dd , dBW ) = 0

(∀ d ≥ 3) :

no snowflaking dεBW (ε > 0) embeds isometrically into any Hilbert space once d ≥ 3. Furthermore,
the same total collapse p∗ (CPd−1 , dϕ ) = 0 (∀ d ≥ 3) holds for every pure-state fidelity metric
dϕ ([u], [v]) = ϕ(|⟨u, v⟩|) of the form ϕ(s) = (1 − s)1/2 h(s) with h ∈ C 6 ([0, 1]), h(s) > 0 on [0, 1],
and ϕ′ (0) < 0—in particular, for the Bures geodesic (Fubini–Study) angle dA = arccos F .
Remark 1.3 (Mechanism of the Phase Transition). The formula 1 − κ(d−2)
reflects a sharp
2
competition between the two endpoints of the overlap variable t = |⟨u, v⟩|2 ∈ [0, 1] in the Jacobi
harmonic expansion on FPd−1 (parameters α = κ(d−1)
− 1, β = κ2 − 1). The diagonal singularity
2
√ p/2
(1 − t) ∼ 2−p/2 (1 − t)p/2 at t = 1 produces
a negative contribution −Θ(k −(α+p+2) ), whereas
p√
the non-analytic square-root corner − 2 t at orthogonality (t = 0) produces an alternating
contribution +(−1)k Θ(k −(β+3) ) that is strictly positive for even k = 2m. The negative term
3


Figure 1: (a) Complete division-algebra classification p∗ (FPd−1 , dBW ) = max(0, 1 − κ(d − 2)/2)
showing the Bloch-ball regime p∗ = 1, the unique intermediate real-qutrit phase RP2 (p∗ = 1/2,
attained), and total collapse p∗ = 0 for CPd−1 (d ≥ 3), RPd−1 (d ≥ 4), HPd−1 (d ≥ 3), and OP2 .
(α,β)
(b) Rescaled even Jacobi coefficients k β+3 Fk
(p/2) illustrating the exact k −(β+3) vs. k −(α+p+2)
sign-crossing mechanism.
dominates as k → ∞ if and only if α + p + 2 ≤ β + 3, i.e. p ≤ 1 + β − α = 1 − κ(d−2)
. Remarkably,
2
2
at the unique intermediate critical point (RP , p = 1/2), the asymptotic ratio of the even tail to
R
2
√
≈ 2.622058
the t = 0 term equals 2−1/4 ϖ ≈ 2.2049 > 1, where ϖ = 2 01 (1 − x4 )−1/2 dx = Γ(1/4)
2 2π
is the lemniscate constant!
Theorem 1.4 (Complete Exact Trace-Distance Ptolemy Ladder). For every quantum dimension
d ≥ 2, the Ptolemy constant of (Dd , d1 ) is given exactly by

Π(Dd , d1 ) =




1,

4
,
3


2,

d = 2,
d = 3,
d ≥ 4.

Theorem 1.5 (Sharp Universal Bures–Wasserstein PtolemyqConstant). Let (X, e) be any Ptole-

maic metric space with diam(X, e) ≤ 2, and set d(x, y) :=
quadruple x1 , x2 , x3 , x4 ∈ X,
d(x1 , x2 ) d(x3 , x4 ) ≤


2−

p

4 − e(x, y)2 . Then for every


1 
1+ √
d(x1 , x3 ) d(x2 , x4 ) + d(x1 , x4 ) d(x2 , x3 ) .
2

(6)

Consequently, for all d ≥ 2 and all F ∈ {R, C, H, O} (with d ∈ {2, 3} for O),
1
Π(D2 , dBW ) = Π(FPd−1 , dBW ) = Π(S ∞ , 2 sin(θ/4)) = 1 + √ ,
2
in sharp contrast to the Bures geodesic angle, which saturates the universal metric ceiling already
on RP1 :
Π(RP1 , dA ) = Π(D2 , dA ) = Π(FPd−1 , dA ) = 2.
Table 1 summarizes the complete classification across metrics and spaces, together with Figure 1
and Figure 2.

4


Table 1: Summary of exact critical Schoenberg snowflaking exponents p∗ and Ptolemy constants
Π established in Theorems 1.1–1.5.
Space (X, d)

Critical exponent p∗ (X, d)

Ptolemy constant Π(X, d)

Source

(D2 , d1 )
(D3 , d1 )
(Dd≥4 , d1 )

2 (Euclidean ball)
—
—

[5]
Thm. 1.4
[5], Thm. 1.4

3
∼ (S+
(D2 , dBW ) =
, 2 sin θ4 )
n
θ
(S , 2 sin 4 ), 1 ≤ n ≤ ∞
(FP1 , dBW ), F ∈ {R, C, H, O}
(RP2 , dBW ) (real pure qutrits)
(CPd−1 , dBW ), d ≥ 3
(RPd−1 , dBW ), d ≥ 4
(HPd−1 , dBW ), d ≥ 3; (OP2 , dBW )

1 (attained)
1 (attained)
1 (attained)
1/2 (attained)
0 (total collapse)
0 (total collapse)
0 (total collapse)

1
4/3 (exact)
2 (exact)
√
1 + 1/√2 (exact)
1 + 1/√2 (exact)
1 + 1/√2 (exact)
1 + 1/√2 (exact)
1 + 1/√2 (exact)
1 + 1/√2 (exact)
1 + 1/ 2 (exact)

Thms. 1.1, 1.5
Thms. 1.1, 1.5
Thms. 1.2, 1.5
Thms. 1.2, 1.5
Thms. 1.2, 1.5
Thms. 1.2, 1.5
Thms. 1.2, 1.5

(D2 , dA ) (Bures geodesic angle)
(CPd−1 , dA ), d ≥ 3

1 (attained)
0 (total collapse)

2 (exact)
2 (exact)

Thms. 1.1, 1.5
Thms. 1.2, 1.5

2

Proof of Theorem 1.1: Full Mixed Qubit Bloch Ball and S ∞

2.1

Exact Isometric Lift D2 −
→ S+3

∼

Every qubit density matrix ρr ∈ D2 is uniquely parameterized by a Bloch vector r = (r1 , r2 , r3 ) ∈
B 3 = {x ∈ R3 : ∥x∥2 ≤ 1} via ρr = 12 (I + r · σ), where σ = (σ1 , σ2 , σ3 ) are the Pauli matrices. For
any 2 × 2 positive semidefinite matrix M with eigenvalues µ1 , µ2 ≥ 0,
√
√ 2
√
√
Tr M = ( µ1 + µ2 )2 = Tr(M ) + 2 det M .
√
√
Applying this identity to M = ρr ρs ρr , where Tr(M ) = Tr(ρr ρs ) = 1+r·s
and det(M ) =
2
1
det(ρr ) det(ρs ) = 16
(1 − ∥r∥22 )(1 − ∥s∥22 ), we obtain the exact closed-form qubit fidelity
F (ρr , ρs ) =

v
q
u
u 1 + r · s + (1 − ∥r∥2 )(1 − ∥s∥2 )
t
2
2

2

.

3 := {x ∈ S 3 ⊂ R4 : x ≥ 0} by
Define the hemisphere lifting map Φ : B 3 → S+
4

Φ(r) := r1 , r2 , r3 ,

q

1 − ∥r∥22 .


q

Then ∥Φ(r)∥2 = 1 and ⟨Φ(r), Φ(s)⟩ = r·s+ (1 − ∥r∥22 )(1 − ∥s∥22 ) = cos θ, where θ = θ(Φ(r), Φ(s))
lies in [0, π] and denotes the spherical geodesic distance on S 3 . Consequently,
s

F (ρr , ρs ) =

1 + cos θ
θ
= cos ,
2
2

s

dBW (ρr , ρs ) =

2 − 2 cos

θ
θ
= 2 sin ,
2
4

θ
dA (ρr , ρs ) = .
2

3 , 2 sin(θ/4)) and (D , d ) is isometric to (S 3 , θ/2).
Thus (D2 , dBW ) is isometric to (S+
2 A
+

2.2

First Proof of Negative Type on D2 : Closed-Form S 3 Gegenbauer Spectrum

On the 3-sphere S 3 , the zonal spherical harmonics are the Chebyshev polynomials of the second
(1)
kind Cn (cos θ) = sin((n + 1)θ)/ sin θ, which are orthonormal with respect to π2 sin2 θ dθ on [0, π].
By Schoenberg’s theorem on spheres [9], a continuous zonal kernel K(θ) on S 3 is of negative type
if and only if its Gegenbauer coefficients
2
an =
π

Z π
0

K(θ) sin((n + 1)θ) sin θ dθ
5


satisfy an ≤ 0 for all n ≥ 1.
For K(θ) = 2 sin(θ/4), the product-to-sum identities 2 sin(θ/4) sin θ = cos( 34 θ) − cos( 54 θ) and
2 cos(A) sin(B) = sin(B + A) + sin(B − A) give
2 sin


 
 
 
 i
1h 
θ
sin θ sin((n + 1)θ) = sin n + 74 θ + sin n + 14 θ − sin n + 94 θ − sin n − 14 θ .
4
2

Integrating over [0, π] using
an =

Rπ

0 sin(αθ) dθ =

1−cos(απ)
yields
α


i
1h
I n + 74 + I n + 41 − I n + 49 − I n − 14 ,
π

I(α) :=

1 − cos(απ)
.
α

Crucially, for every integer n ≥ 1, all four arguments α ∈ {n − 14 , n + 14 , n + 74 , n + 94 } satisfy
√
√
cos(απ) = (−1)n / 2. Indeed, cos((n± 41 )π) = (−1)n cos(π/4) = (−1)n / 2, and cos((n+2± 14 )π) =
√
√
(−1)n / 2. Factoring out the strictly positive amplitude sn := 1 − (−1)n / 2 > 0 gives
sn
an =
π

"

1
1
1 −
n+ 4
n − 14

!

+

1
1
7 −
n+ 4
n + 94

!#

sn
1
1
=
−
7
1
9
2π (n + 4 )(n + 4 ) (n − 4 )(n + 41 )
√ 
2(n + 1) 1 − (−1)n / 2


 < 0,
=−
π n − 41 n + 14 n + 74 n + 94
"

#

where we used the exact identity (n + 74 )(n + 94 ) − (n − 14 )(n + 14 ) = 4(n + 1) (formalized in
Lean 4 as s3_gegenbauer_numerator_identity). Thus an < 0 for every n ≥ 1, establishing that
(S 3 , 2 sin(θ/4))—and hence (D2 , dBW )—is of strict negative type.

2.3

Second Proof: Cauchy Double-Branch-Cut Theorem on S ∞

By Schoenberg’s characterization on the infinite-dimensional Hilbert sphere S ∞ [9], a continuous
function K(θ) = f (cos θ) is of negative type on S ∞ (and hence on S n for every 1 ≤ n ≤ ∞) if and
P
k
only if f (u) = ∞
k=0 fk u on [−1, 1] satisfies fk ≤ 0 for all k ≥ 1. For K(θ) = 2 sin(θ/4) we have
r

f (z) :=

2−

q

2(1 + z),

p
√
taking principal square roots (Re w > 0 on C \ (−∞, 0]). p
The inner root 2(1 + z) has its
sole branch cut on (−∞, −1]; outside (−∞, −1], we have 2 − 2(1 + z) ∈ (−∞, 0] if and only if
z ∈ [1, +∞). Hence f is holomorphic on the doubly cut plane Ω := C \ ((−∞, −1] ∪ [1, +∞)),
continuous up to both branch cuts, and satisfies |f (z)| = O(|z|1/4
) as |z| → ∞.
1 H
−(k+1) dz (0 < r < 1)
For any integer k ≥ 1, Cauchy’s integral formula fk = 2πi
|z|=r f (z)z
may be deformed outward onto the two branch cuts: the large circle integral vanishes as R → ∞
since |f (z)/z k+1 | = O(R−k−3/4 ) with k + 34 ≥ 74 > 1, and the small circles around z = ±1 vanish
by continuity of f . Accounting for the positive orientation around 0 (running from 1 to +∞ along
the upper edge x + i0+ and back along x − i0+ , and symmetrically from −∞ to −1 along −x + i0+
and back along −x − i0+ ), we obtain fk = Iright (k) + Ileft (k), where:
p
√
+
+
+
1. Right
q√ cut [1, +∞). For x > 1, 2 − 2(1 + x + i0 ) = −( 2x + 2 − 2) − i0 , so f (x ± i0 ) =
∓i
2x + 2 − 2. Therefore

1
Iright (k) =
2πi

Z ∞
1

f (x + i0+ ) − f (x − i0+ )
1
dx = −
k+1
x
π

6

Z ∞
1

q√

2x + 2 − 2
xk+1

dx.


3
Figure 2: (a) Exact strictly negative
√ harmonic spectra |an | on S ⊃ D2 and Taylor spectra |fk | on
∞
S , displaying the exact 1 ± 1/ 2 odd/even parity splitting. (b) Complete comparison of exact
quantum Ptolemy constants across trace distance d1 , Bures–Wasserstein dBW , and Bures geodesic
angle dA .
+
+
+
2. Left
p cut (−∞, −1]. For x > 1, 1 +p(−x + i0 ) = −(x − 1) + i0 , so 2(1 − x + i0 ) =
+i
p 2(x − 1). Hence
√ w(x) := 2 − i 2(x − 1) lies in the fourth quadrant with |w(x)| =
4 + 2(x − 1) = 2x + 2 (Lean theorem sinfty_branch_cut_modulus_identity). By the
half-angle formula for the principal square root,

p

s

Im f (−x + i0+ ) = −

1
|w(x)| − Re w(x)
= −√
2
2

q√

2x + 2 − 2,

and Im f (−x − i0+ ) = − Im f (−x + i0+ ), while the real parts cancel in the jump. Substituting
z = −x (dz = −dx, reversing the orientation along x ∈ [1, ∞)) yields
q
Z ∞
Z ∞ √2x + 2 − 2
+
+
k
1
f (−x + i0 ) − f (−x − i0 )
(−1)
Ileft (k) =
dx = √
dx.
k+1
2πi 1
(−x)
xk+1
π 2 1
Summing the two cuts yields the exact formula (3):
q√
√ Z
2x + 2 − 2
1 − (−1)k / 2 ∞
fk = −
dx < 0
(∀ k ≥ 1).
π
xk+1
1
Notice
√ the pointwise algebraic miracle: at every x > 1, the left-cut discontinuity equals exactly
1/ 2 times the right-cut discontinuity, guaranteeing strict negativity for every k ≥ 1. Thus
(S ∞ , 2 sin(θ/4)) is of strict negative type, so p∗ (D2 , dBW ) ≥ p∗ (S ∞ , 2 sin(θ/4)) ≥ 1. Since
RP1 ⊂ CP1 ⊂ D2 already fails negative type for every p > 1 (proved in [5] and independently
by Theorem 1.2 below), we conclude p∗ (D2 , dBW ) = p∗ (S n , 2 sin(θ/4)) = p∗ (S ∞ , 2 sin(θ/4)) = 1
P
(2m)!
2m+1
(attained). Finally, for dA , the standard Maclaurin series arccos(u) = π2 − ∞
m=0 4m (m!)2 (2m+1) u
has all coefficients ≤ 0 for k ≥ 1, giving p∗ (D2 , dA ) = p∗ (S ∞ , θ) = 1 (attained; failure for p > 1
3 by the standard Lévy–Schoenberg theorem).
holds on S 1 ⊂ S+
□

3

Proof of Theorem 1.2: Division-Algebra Classification and
Total Collapse

3.1

Gangolli–Jacobi Criterion and Exact Rodrigues–Beta Expansion

Let M = FPd−1 be a compact rank-one symmetric space with F ∈ {R, C, H, O}, κ = dimR F ∈
{1, 2, 4, 8}, and d ≥ 2 (d ≤ 3 for F = O). The invariant overlap t = |⟨u, v⟩|2 ∈ [0, 1] has normalized
7


(α,β)

α β
invariant measure c−1
α,β (1 − t) t dt and zonal spherical polynomials Pk
Jacobi parameters

κ(d − 1)
− 1,
2

α =

β =

(α,β)

(2t − 1)/Pk

1
α≥β≥− .
2

κ
− 1,
2

(1) with

(7)

Note that 1 + β − α = 1 − κ(d−2)
. By Gangolli’s theorem on compact two-point homogeneous
2
spaces [7], a continuous zonal kernel K(t) on FPd−1 is of negative type if and only if
ck (K) :=

Z 1
0

(α,β)

K(t) Pk

(2t − 1) (1 − t)α tβ dt ≤ 0

(∀ k ≥ 1).

√
√
For K(t) = dBW ([u], [v])p = (2 − 2 t)p/2 = 2λ (1 − t)λ with λ := p/2 ∈ (0, 1), write
(α,β)
Fk
(λ)

:=

Z 1
0

(1 −

√

(α,β)

t)λ Pk

(2t − 1) (1 − t)α tβ dt = 2−λ ck (dpBW ).

Lemma 3.1 (Exact Rodrigues–Beta Decomposition). For all α ≥ β ≥ − 12 , λ ∈ (0, 1), and every
integer k ≥ 1,
(α,β)

Fk

(λ) =

k−1
X

Tr (k) + Stail (k),

(8)

r=0

where for any real s > −1,
Jk (s) :=

Z 1

t
0

s

(α,β)
Pk
(2t − 1) (1 − t)α tβ dt

=

s
k

!

Γ(s + β + 1) Γ(k + α + 1)
,
Γ(k + s + α + β + 2)

(9)

λ
the finite low-odd sum has terms Tr (k) := (−1)2r+1 2r+1
Jk (r + 12 ) (0 ≤ r ≤ k − 1), and the tail
sum is
!
∞
m
X
m λ
< 0,
Stail (k) :=
(−1)
Jk
2
m
m=2k


in which every single term is strictly negative.
√

P
m λ tm/2 converges absolutely
Proof. Since λ > 0, the binomial series (1 − t)λ = ∞
m=0 (−1)
m
Γ(m−λ)
λ
−1−λ )). Multiplying by the integrable weight
and uniformly on [0, 1] (as m
= |Γ(−λ)|
m! = O(m
(α,β)

(α,β)

m λ J (m/2)
Pk
(2t − 1)(1 − t)α tβ and integrating term by term gives Fk
(λ) = ∞
m=1 (−1)
m k
(the m = 0 term vanishes by orthogonality to P0 ≡ 1).
To evaluate Jk (s) for s = m/2 ≥ 21 , apply Rodrigues’ formula on [0, 1]:
(α,β)

Pk

P


(−1)k dk  k+β
t
(1 − t)k+α .
k! dtk

(2t − 1) (1 − t)α tβ =

Integrating by parts k times, the j-th boundary term (0 ≤ j ≤ k − 1) behaves as O(ts−j ·
tk+β−(k−1−j) ) = O(ts+β+1 ) as t → 0+ (note that j cancels identically, and s + β + 1 ≥ 12 − 21 + 1 =
1 > 0) and as O((1 − t)α+1+j ) as t → 1− (with α + 1 + j ≥ 12 > 0). Hence all boundary terms
vanish identically, leaving
1
Jk (s) =
k!

Z 1
0

dk s k+β
(t ) t
(1 − t)k+α dt =
dtk

s
k

!Z

1

0

!

ts+β (1 − t)k+α dt =

s
B(s + β + 1, k + α + 1),
k

which is (9). For even m = 2j with 1 ≤ j ≤ k − 1, kj = 0, so all even terms with m < 2k vanish
Γ(m−λ)
λ
identically, yielding (8). Finally, for 0 < λ < 1 and every m ≥ 1, (−1)m m
= − |Γ(−λ)|
m! < 0,


while for m ≥ 2k we have m/2 ≥ k and hence
negative.
8

m/2
> 0, so every term in Stail (k) is strictly
k


3.2

Universal Elementary Bounds on the Low-Odd Remainder and Tail

For 0 ≤ r ≤ k − 1, the leading term T0 (k) has sign (−1)k (strictly positive for even k = 2m,
strictly negative for odd k) and magnitude
|T0 (k)| = λ
We bound both

λ Γ(β + 32 ) −(β+3)
Γ(k − 21 ) Γ(β + 32 ) Γ(k + α + 1)
√
√
∼
k
2 π k!
2 π
Γ(k + α + β + 25 )

(k → ∞).

(10)

r=1 |Tr (k)| and |Stail (k)| in closed form without contour integration.

Pk−1

Lemma 3.2 (Universal Low-Odd Remainder Bound). For all α ≥ β ≥ − 12 , λ ∈ (0, 1), and every
k ≥ 4,


k−1
X Tr (k)
β + 23
2
1
+
.
(11)
≤
T0 (k)
k + α + β + 52 2k − 3 2k−2
r=1
Proof. For each 1 ≤ r ≤ k − 1, write |Tr (k)/T0 (k)| = Ar (λ) Br (k) Cr (k), where
Ar (λ) =
Br (k) =
and Cr (k) =

(1 − λ)(2 − λ) · · · (2r − λ)
1
<
,
(2r + 1)!
2r + 1
r+1/2
k
1/2
k

=

2r + 1 Γ(r + 12 ) Γ(k − r − 12 )
√
,
π
Γ(k − 12 )

j+β+1/2
j=1 k+j+α+β+3/2 . Notice that (2r + 1) cancels in the product, leaving

Qr

Ar (λ) Br (k) < g(r) :=

Γ(r + 12 ) Γ(k − r − 12 )
.
√
π Γ(k − 21 )

r+1/2
k−2
Since g(r + 1)/g(r) = k−r−3/2
is ≤ 1 for r ≤ k−2
2 and ≥ 1 for r ≥ 2 , the discrete function
g(r) attains its maximum on {1, . . . , k − 2} at the endpoints r = 1 and r = k − 2, where
1
g(1) = g(k − 2) = 2k−3
; at r = k − 1 we have g(k − 1) = 1. Meanwhile, since α ≥ β and
j+β+1/2
j ≤ k − 1, every factor of Cr (k) satisfies k+j+α+β+3/2
< 12 (verified in Lean 4; see Table 2),
β+3/2
so Cr (k) ≤ C1 (k) · 2−(r−1) for every 1 ≤ r ≤ k − 1, where C1 (k) = k+α+β+5/2
. Summing over

r = 1, . . . , k − 2 (using

Pk−2 −(r−1)
< 2) and adding r = k − 1 gives (11).
r=1 2

Lemma 3.3 (Closed-Form Tail Domination). Define the exact closed-form Beta integral
Ek (α, β, λ) := −

Z 1
0

(α,β)

(1 − t)λ Pk

(2t − 1)(1 − t)α tβ dt =

Then for all α ≥ β ≥ − 12 , λ ∈ (0, 1), and every k ≥ 1,
∞
X
j=k

λ
2j

!

Jk (j) < |Stail (k)| ≤

Proof. Integrating (1 − t)λ =

P∞

j λ j
j=0 (−1) j t


3+

Γ(k − λ) Γ(k + β + 1) Γ(α + λ + 1)
.
|Γ(−λ)| k! Γ(k + α + β + λ + 2)
(12)

2α + 1 
Ek (α, β, λ).
3

(13)

term by term yields the exact sum identity

P∞

λ
λ
j=k | j |Jk (j) = Ek (α, β, λ), while applying Rodrigues’ formula to (1 − t) directly (with k-fold

integration by parts) yields the closed form (12). The lower bound in (13) holds immediately by
keeping only the even indices m = 2j (j ≥ k) in |Stail (k)|. For the upper bound, split m ≥ 2k
λ
into even m = 2j and odd m = 2j + 1 (j ≥ k). Since | m
| is strictly decreasing in m ≥ 1, we


λ
λ
λ
λ
have | 2j | < | j | and | 2j+1 | ≤ | j+1 |. Furthermore, for every j ≥ k ≥ 1, j+1/2
< j+1
and
k
k
by monotonicity of the Beta function,
B j + β + 32 , k + α + 1 ≤ B(j + β + 1, k + α + 1) =


9

j+k+α+β+2
B(j + β + 2, k + α + 1).
j+β+1


k+α+1
2α+1
Since j ≥ k ≥ 1 and β ≥ − 12 , we have j+k+α+β+2
= 1 + k+α+1
j+β+1
j+β+1 ≤ 1 + k+1/2 ≤ 2 + 3 . Hence
Jk (j + 21 ) ≤ (2 + 2α+1
3 )Jk (j + 1), and summing over j ≥ k gives

|Stail (k)| ≤

∞
X

!

λ
j

j=k

3.3

∞
2α + 1  X
Jk (j)+ 2+
3
j=k

λ
j+1


!

Jk (j +1) ≤


3+

2α + 1 
Ek (α, β, λ).
3

)
Proof of the Upper Bound p∗ (FPd−1 , dBW ) ≤ max(0, 1 − κ(d−2)
2

Suppose 0 < p < 2 satisfies p > 1 + β − α = 1 − κ(d−2)
, and set λ = p/2 ∈ (0, 1). By Stirling’s
2
formula applied to (10) and (12),
|T0 (k)| = Θα,β,λ k −(β+3) ,

Ek (α, β, λ) = Θα,β,λ k −(α+p+2) .


Because (α + p + 2) − (β + 3) = p − (1 + β − α) > 0, Lemma 3.3 gives |Stail (k)|/|T0 (k)| =
P
−2
O(k −(p−(1+β−α)) ) → 0, while Lemma 3.2 gives k−1
r=1 |Tr (k)|/|T0 (k)| = O(k ) → 0. Consequently,
for all sufficiently large even k = 2m, where T0 (2m) > 0, we obtain
(α,β)
F2m (λ)

≥ T0 (2m) 1 −

2m−1
X
r=1

Tr (2m)
|Stail (2m)|
−
T0 (2m)
T0 (2m)

!

> 0,

violating Gangolli’s criterion. Thus (FPd−1 , dpBW ) fails negative type for every p ∈ (max(0, 1 −
κ(d−2)
), 2). By Schoenberg’s subordination property (if dpBW is of negative type for some p ≥ 2,
2
then so is dqBW for all 0 < q < 2), it also fails for every p ≥ 2. Therefore


p∗ (FPd−1 , dBW ) ≤ max 0, 1 −

κ(d − 2) 
.
2

In particular, whenever κ(d − 2) ≥ 2 (covering CPd−1 for all d ≥ 3, RPd−1 for all d ≥ 4, HPd−1
for all d ≥ 3, and OP2 ), we obtain total collapse p∗ (FPd−1 , dBW ) = 0. Since CPd−1 ⊂ Dd , we
immediately have p∗ (Dd , dBW ) = 0 for all d ≥ 3.

3.4

Exact Attainment for d = 2 (FP1 ∼
= S κ ) and the Unique Intermediate Phase
2
RP (p∗ = 1/2)

For d = 2, the projective line FP1 (F ∈ {R, C, H, O}) is isometric to the unit sphere S κ with
|⟨u, v⟩| = cos(θ/2), so dBW ([u], [v]) = 2 sin(θ/4). Theorem 1.1 therefore immediately proves that
(FP1 , d1BW ) is of strict negative type, establishing p∗ (FP1 , dBW ) = 1 (attained).
(0,−1/2) 1
It remains to prove the striking attainment p∗ (RP2 , dBW ) = 12 : that Fk
( 4 ) < 0 for every
(0,−1/2)

integer k ≥ 1. On RP2 , we have α = 0, β = − 21 , λ = 14 , and Pk
(2s2 − 1) = P2k (s) (the even
Legendre polynomial of degree 2k). Substituting t = s2 and u = 1 − s yields
(0,−1/2) 1 
4

Fk

= 2

Z 1
0

u1/4 P2k (1 − u) du ∈ Q.

1. Base cases 1 ≤ k ≤ 6. Direct exact rational integration gives
28
,
195
217309
F4 = −
,
94853200
F1 = −

113
,
9945
252005551
F5 = −
,
70001661600
F2 = −

11587
,
961350
2321852221
F6 = −
,
2663652969600

F3 = −

so Fk < 0 for all k ∈ {1, . . . , 6} (kernel-verified in Lean 4; see Table 2).

10


2. All odd k ≥ 7. Both T0 (k) < 0 and Stail (k) < 0, while Lemma 3.2 gives
k−1
X

1
Tr (k)
≤
T0 (k)
k+2
r=1


2
1
+ k−2
2k − 3 2


≤

41
< 1,
1152

so Fk < 0.
3. All even k ≥ 6 via Gauss’s Lemniscate Constant. Define R(j) :=
A direct algebraic calculation gives
R(j + 1)
(2j − λ)(2j + 1 − λ)
λ + λ2
=
= 1+
> 1
R(j)
2(2j + 1)(j − λ)
2(2j + 1)(j − λ)

λ
λ
2j / j

for j ≥ 1.

(∀ j ≥ 1, λ ∈ (0, 1)),

formalized as binom_doubling_ratio_identity. At λ = 1/4, we compute explicitly
R(2) =

1/4
4
1/4
2

=

(3/4)(7/4)(11/4)/24
77
=
.
(3/4)/2
192

By strict monotonicity of R(j), every j ≥ k ≥ 2 satisfies 1/4
≥ (77/192) 1/4
, and
2j
j
Lemma 3.3 yields

77
Ek 0, − 12 , 14 .
|Stail (k)| >
192
Now compute the exact ratio ρ(k) := Ek (0, − 12 , 14 )/|T0 (k)|. Using Γ(k + 12 )/Γ(k − 12 ) = k − 21 ,
1
1
Γ(k − 14 )/Γ(k + 74 ) = (k−1/4)(k+3/4)
, Γ(k + 1)/Γ(k + 2) = k+1
, and Euler’s reflection identity
√
2
Γ(5/4)
√ ), we obtain the exact rational-times-lemniscate formula
Γ( 14 )Γ( 34 ) = π 2 (so |Γ(−1/4)|
= Γ(1/4)
16π 2


ρ(k) = ϖ ·

(k + 1)(k − 12 )
,
(k − 41 )(k + 34 )

ϖ :=


1
Γ( 14 )2
dx
√
√
= 2
≈ 2.622058,
2 2π
1 − x4
0

Z

where
ϖ is the standard lemniscate constant (with half-lemniscate constant L0 := ϖ/2 =
R1
(1
−
x4 )−1/2 dx ≈ 1.311029). Remarkably, the one-step ratio experiences complete cubic
0
cancellation (Lean theorem rp2_rho_cubic_cancellation):
ρ(k + 1)
(k + 2)(2k + 1)(4k − 1)
5
=
= 1+
> 1
ρ(k)
(k + 1)(2k − 1)(4k + 7)
(k + 1)(2k − 1)(4k + 7)

(∀ k ≥ 1).

Hence for every k ≥ 6, ρ(k) ≥ ρ(6) = ϖ · 616
0 = ϖ/2 strictly from below in
621 . To bound LP
 −m 4m
3
3
3
4
−1/2
pure Q, split [0, 1] = [0, 4 ] ∪ [ 4 , 1]: on [0, 4 ], (1 − x )
≥ 8m=0 2m
x (integrating
m 4
to ≈ 0.777588); on [ 34 , 1] with u = 1 − x ∈ [0, 14 ], we have (4 − 5u) − (4 − 6u + 4u2 −
u3 ) = u(1 − 4u + u2 ) ≥ 0 (Lean theorem lemniscate_right_tail_dominance), so (1 −
P
−m ( 5 u)m , whose integral over [0, 1 ] is purely rational since
x4 )−1/2 ≥ 12 u−1/2 4m=0 2m
m 4
4
4
R 1/4 m−1/2
1
u
du = (2m+1)4
m (integrating to ≈ 0.530530). Their exact sum is
0

L0,lb =

31926204396726196335537817353367
327
≈ 1.3081177 >
= 1.308,
24406217570416998899179428249600
250

giving ϖ = 2L0 > 2L0,lb > 327/125 = 2.616. Direct exact arithmetic (verified in Lean 4; see
Table 2) confirms
|Stail (k)|
77 327 616
1938783
>
·
·
=
≈ 1.04068
T0 (k)
192 125 621
1863000
>

k−1
X Tr (k)
1193
41
= 1+
≥ 1+
1152
1152
T0 (k)
r=1

(∀ k ≥ 6).

(0,−1/2) 1
( 4 ) < 0 for every k ≥ 1, proving p∗ (RP2 , dBW ) = 21 (attained).

Hence Fk

11


3.5

Universal Fidelity-Singularity Collapse via Sturm–Liouville Integration by
Parts

We now prove the final assertion of Theorem 1.2 for general pure-state fidelity metrics dϕ ([u], [v]) =
ϕ(|⟨u, v⟩|) on CPd−1 (d ≥ 3, so α = d − 2 ≥ 1 and β = 0) of the form ϕ(s) = (1 − s)1/2 h(s) with
h ∈ C 6 ([0, 1]), h(s) > 0 on [0, 1], and ϕ′ (0) < 0. Fix any p ∈ (0, 2) and set ψ(s) := ϕ(s)p =
(1 − s)p/2 H(s), where H(s) := h(s)p ∈ C 6 ([0, 1]) satisfies H(s) > 0 on [0, 1]. Then ψ ∈ C 6 ([0, 1)),
ψ(0) = h(0)p > 0, and ψ ′ (0) = −c1 < 0 with c1 := −pϕ(0)p−1 ϕ′ (0) > 0. By Taylor’s theorem with
integral remainder at s = 1,
H(s) = c2 + c′2 (1 − s) + (1 − s)2 G(s),

G(s) :=

Z 1
0

(1 − τ ) H ′′ 1 − τ (1 − s) dτ ∈ C 4 ([0, 1]),


where c2 := H(1) > 0 and c′2 := −H ′ (1). Consequently, the difference ψ(s) − c2 (1 − s)p/2 − c′2 (1 −
dr
p/2+2 G(s)] = O((1 − s)p/2+2−r )
s)p/2+1 = (1 − s)p/2+2 G(s) has exact derivative bounds ds
r [(1 − s)
as s → 1− for every 0 ≤ r ≤ 4.
(α,0)
Set wα (t) := (1 − t)α and recall that Pk (2t − 1) is an eigenfunction of the symmetric
Sturm–Liouville operator
Lα u(t) := −(1 − t)−α
(α,0)

with ∥Pk

i
dh
t(1 − t)α+1 u′ (t) ,
dt

(α,0)

L α Pk

(α,0)

(2t − 1) = k(k + α + 1) Pk

(2t − 1),

∥L2 (wα ) = (2k + α + 1)−1/2 . Subtract the exact leading singularities at both endpoints:
4
X
√
√
√
R(t) := ψ( t) − c2 (1 − t)p/2 − c′2 (1 − t)p/2+1 −
γj tj/2 ,
j=0

√
where γ0 , . . . , γ4 ∈ R are chosen so that the Maclaurin polynomial of R(s2 ) in s = t vanishes
through order s4 . In particular, equating the s1 -coefficients at s = 0 yields the exact identity
γ1 = ψ ′ (0) + c2
Because s =
5 at s = 0:

√

t is C ∞ on (0, 1],

p

p

p
p
+ c′2
+ 1 = −c1 + c2 + c′2
+1 .
2
2
2
2

(14)

j/2 ∈ C ∞ ([ 1 , 1]), and R(s2 ) ∈ C 6 ([0, 1)) vanishes to order
j=0 γj t
2

P4

• Near t = 0: R(t) = O(t5/2 ), R(r) (t) = O(t5/2−r ) for r ≤ 4, hence Lα R(t) = O(t3/2 ), (Lα R)′ (t) =
O(t1/2 ), and L2α R(t) = O(t1/2 ) ∈ L2 ((0, 1), wα ).
√
√
√
P
• Near t = 1: since R(t) = (1 − t)p/2+2 G( t) − 4j=0 γj tj/2 with G ∈ C 4 ([0, 1]) and 1 − t =
√
(1 − t)/(1 + t), every derivative R(r) (t) (0 ≤ r ≤ 4) is O(1) + O((1 − t)p/2+2−r ). Since L2α has
coefficients scaling like (1 − t)r on the r-th derivative near t = 1 (for r = 2, 3, 4 with leading
term t2 (1 − t)2 u(4) ), we obtain L2α R(t) = O(1) + O((1 − t)p/2 ) ∈ L2 ((0, 1), wα ), while both
boundary fluxes t(1 − t)α+1 R′ (t) and t(1 − t)α+1 (Lα R)′ (t) vanish at t → 0+ and t → 1− (as
α ≥ 1).
Applying self-adjointness of Lα twice and Cauchy–Schwarz immediately gives
(α,0)

⟨L2α R, Pk ⟩L2 (wα )
k 2 (k + α + 1)2
0
∥L2α R∥L2 (wα )

√
≤ 2
= O k −9/2 .
2
k (k + α + 1) 2k + α + 1
√
√
√
P
Now rewrite ψ( t) = R(t) + c2 (1 − t)p/2 + c′2 (1 − t)p/2+1 + 4j=0 γj tj/2 and sum the exact
Jacobi coefficients of each term for even k = 2m ≥ 4:
Z 1

(α,0)

R(t) Pk

(2t − 1) wα (t) dt =

12


1. R(t) contributes O(m−9/2 ).

√
2. By Lemmas 3.1–3.3, c2 (1 − t)p/2 contributes −c2 p2 J2m ( 12 ) (from r = 0), plus O(m−5 ) (from
1 ≤ r ≤ 2m − 1), plus O(m−(d+p) ) (from the tail mbin ≥ 4m).
√

P
n p/2+1 tn/2 (whose binomial coefficients
3. Similarly, expanding (1 − t)p/2+1 = ∞
n=0 (−1)
n

satisfy | p/2+1
| = O(n−2−p/2 ), so term-by-term Rodrigues integration applies verbatim),
n
√
p/2+1
′
c2 (1− t)
contributes −c′2 ( p2 +1)J2m ( 12 ) (from r = 0), plus O(m−5 ) (from 1 ≤ r ≤ 2m−1),
plus O(m−(d+p+2) ) (from the tail n ≥ 4m).
4. In 4j=0 γj tj/2 , the polynomials γ0 , γ2 t, γ4 t2 integrate to 0 by orthogonality (k ≥ 4), γ3 t3/2
√
contributes O(m−5 ) by (9), and γ1 t contributes γ1 J2m ( 12 ).
P

Summing the three J2m ( 12 ) coefficients via (14) cancels c2 p2 and c′2 ( p2 + 1) identically, leaving
precisely
c2m (dpϕ ) =


p


p
γ1 −c2 −c′2 +1 J2m 12 +O m− min(d+p, 9/2) = −c1 J2m 12 +O m− min(3+p, 9/2) .
2
2

Γ(2m−1/2)Γ(3/2)Γ(2m+α+1)
√
= 14 (2m)−3 (1 + O(m−1 )) > 0 and c1 > 0, we
2 π (2m)! Γ(2m+α+5/2)
p
have c2m (dϕ ) = + c41 (2m)−3 + o(m−3 ) > 0 for all sufficiently large m. By Gangolli’s criterion and Schoenberg subordination, p∗ (CPd−1 , dϕ ) = 0 for every d ≥ 3. For√the Bures
√ arcsin( (1−s)/2)
1/2

Since −J2m ( 12 ) =

√
geodesic angle ϕ(s) = arccos s, we have ϕ(s) = (1 − s) h(s) with h(s) = 2
=
(1−s)/2
√ P∞
1−s n
∞ ) and strictly positive on [0, 1] with
2 n=0 4n (n!)(2n)!
2 (2n+1) ( 2 ) , which is real-analytic (hence C
√
h(1) = 2 and ϕ′ (0) = −1 < 0. Hence p∗ (CPd−1 , dA ) = 0 for every d ≥ 3. (On RP2 , where α = 0,
d 1/2
β = − 12 , and w(t) = t−1/2 , the analogous operator L0,−1/2 u := −t1/2 dt
[t (1 − t)u′ ] satisfies
L20,−1/2 R ∈ L2 ((0, 1), w) since R(t) = O(t5/2 ) near t = 0 and O((1 − t)p/2+2 ) near t = 1, giving
remainder O(k −9/2 ) ≪ k −5/2 and hence p∗ (RP2 , dA ) ≤ 1/2.)

4

□

Proof of Theorem 1.4: Exact Trace-Distance Ptolemy Ladder

Since Π(D2 , d1 ) = 1 and Π(Dd , d1 ) = 2 for all d ≥ 4 were established in [5], it suffices to prove
Π(D3 , d1 ) = 43 .
Let H30 := {A ∈ C3×3 : A = A∗ , Tr(A) = 0} denote the 8-dimensional real vector space of
traceless 3 × 3 Hermitian matrices. For any A ∈ H30 , let λ1 ≥ λ2 ≥ λ3 be its real eigenvalues, so
λ1 + λ2 + λ3 = 0, and let M := ∥A∥op = max(λ1 , −λ3 ) ≥ 0.
1. Identity ∥A∥1 = 2∥A∥op . If λ2 ≤ 0, then λ1 = −(λ2 + λ3 ) ≥ −λ3 , so M = λ1 and
∥A∥1 = λ1 − λ2 − λ3 = 2λ1 = 2M . If λ2 ≥ 0, then −λ3 = λ1 + λ2 ≥ λ1 , so M = −λ3 and
∥A∥1 = λ1 + λ2 − λ3 = −2λ3 = 2M (Lean theorem traceless_3x3_l1_eq_two_op).
q

2. Sharp Hilbert–Schmidt Equivalence. Let ∥A∥2 := Tr(A2 ) = λ21 + λ22 + λ23 . We claim
that
3 2
M ≤ ∥A∥22 ≤ 2 M 2
(∀ A ∈ H30 ).
(15)
2
Indeed, if M = λ1 (so λ2 ≤ 0 and λ3 = −(λ1 + λ2 ) ≤ 0), direct algebraic identities give
p

2∥A∥22 − 3M 2 = (2λ2 + λ1 )2 ≥ 0,

4M 2 − 2∥A∥22 = 4(−λ2 )(−λ3 ) ≥ 0,

and the case M = −λ3 (λ2 ≥ 0, λ1 ≥ 0) is symmetric (verified in Lean 4; see Table 2).
3. Upper bound Π(D3 , d1 ) ≤ 4/3. Since d1 (ρ, σ) = 12 ∥ρ − σ∥1 = ∥ρ − σ∥op for all ρ, σ ∈ D3 ,
(15) reads
r
1
2
√ ∥ρ − σ∥2 ≤ d1 (ρ, σ) ≤
∥ρ − σ∥2 .
3
2
13


For any four states ρ1 , ρ2 , ρ3 , ρ4 ∈ D3 , applying the Euclidean Ptolemy inequality for the
Hilbert–Schmidt norm ∥ · ∥2 yields
2
∥ρ1 − ρ2 ∥2 ∥ρ3 − ρ4 ∥2
3

2
≤
∥ρ1 − ρ3 ∥2 ∥ρ2 − ρ4 ∥2 + ∥ρ1 − ρ4 ∥2 ∥ρ2 − ρ3 ∥2
3

4
d1 (ρ1 , ρ3 ) d1 (ρ2 , ρ4 ) + d1 (ρ1 , ρ4 ) d1 (ρ2 , ρ3 ) ,
≤
3

d1 (ρ1 , ρ2 ) d1 (ρ3 , ρ4 ) ≤

formalized in squared integer form as trace_ptolemy_d3_upper_sq.
4. Sharpness Π(D3 , d1 ) ≥ 4/3. Take the four commuting (classical) qutrit states ρi = diag(pi ) ∈
D3 with


p0 = 12 , 0, 12 , p1 = 14 , 21 , 14 , p2 = 12 , 12 , 0 , p3 = 14 , 14 , 12 .
Their pairwise trace distances are d1 (ρ0 , ρ1 ) = d1 (ρ2 , ρ3 ) = d1 (ρ0 , ρ2 ) = 12 and d1 (ρ1 , ρ3 ) =
(1/2)(1/2)
d1 (ρ0 , ρ3 ) = d1 (ρ1 , ρ2 ) = 14 , giving exact Ptolemy ratio (1/2)(1/4)+(1/4)(1/4)
= 43 (Lean theorem
in Table 2).
□

5

Proof of Theorem 1.5: Sharp Universal Bures–Wasserstein
Ptolemy Constant

5.1

Purely Algebraic Proof of the Universal Bound (6)

Let
e) be any Ptolemaic metric space with diam(X, e) ≤ 2, and set d(x, y) := g(e(x, y)) :=
q (X,
√
p
2 − 4 − e(x, y)2 ∈ [0, 2]. Note the exact inverse relation
p

e = d 4 − d2

(d ∈ [0,

√

2]).

Fix any four points x1 , x2 , x3 , x4 ∈ X, and abbreviate
√xa = d(x1 , x2 ), xb = d(x3 , x4 ), xc = d(x1 , x3 ),
xd = d(x2 , x4 ), xe = d(x1 , x4 ), xf = d(x2 , x3 ) ∈ [0, 2]. Set R := xa xb ∈ [0, 2],√P := xc xd ∈√[0, 2],
Q := xe xf ∈ [0, 2], and S := P +Q ≥ 0. We must prove S ≥ αR, where α := 2− 2 = (1+1/ 2)−1 .
If R = 0 the claim is trivial, so assume R ∈ (0, 2].
The Ptolemaic inequality e(x1 , x2 )e(x3 , x4 ) ≤ e(x1 , x3 )e(x2 , x4 ) + e(x1 , x4 )e(x2 , x3 ) rewrites as
q

R (4 − x2a )(4 − x2b ) ≤ P

q

q

(4 − x2c )(4 − x2d ) + Q (4 − x2e )(4 − x2f ).

(16)

We bound the left-hand side from below and the right-hand side from above using three elementary identities (formalized in Lean 4 as bw_ptolemy_lhs_lower, bw_ptolemy_rhs_upper, and
bw_ptolemy_jensen_concavity):
1. LHS lower bound: Since x2a , x2b ≤ 2, we have 2(2 − x2a )(2 − x2b ) ≥ 0, which rearranges
identically to
(4 − x2a )(4 − x2b ) = 8 − R2 + 2(2 − x2a )(2 − x2b ) ≥ 8 − R2 .
2. RHS perfect-square upper bound: Since 4(xc − xd )2 ≥ 0,
(4 − x2c )(4 − x2d ) = (4 − P )2 − 4(xc − xd )2 ≤ (4 − P )2 ,
so

q

(4 − x2c )(4 − x2d ) ≤ 4 − P , and identically

q

(4 − x2e )(4 − x2f ) ≤ 4 − Q.

3. Jensen concavity: Since (P − Q)2 ≥ 0,
P (4 − P ) + Q(4 − Q) = 4S −
14

S 2 (P − Q)2
S2
−
≤ 4S −
.
2
2
2


Combining (16) with Steps 1–3 yields the two-variable inequality
p

R 8 − R2 ≤ 4S −

S2
.
2

(17)

√
Suppose for contradiction that S < αR. Since R ≤ 2, we have S < 2α = 4 − 2 2 < 4. Because
s 7→ 4s − s2 /2 is strictly increasing on [0, 4], (17) implies
p

R 8 − R2 < 4αR −

α2 2
R .
2

√
Dividing by R > 0 gives 8 − R2 < 4α − 12 α2 R (noting 4α − 21 α2 R ≥ 4α − α2 = 2 > 0, since
√
√
α2 = 6 − 4 2 and 12 α2 = 3 − 2 2). Squaring both sides yields Q(R) < 0, where


Q(R) := (8 − R2 ) − 4α −

α 2 2
R .
2

√
However, Q(R) factors exactly over Q( 2) (verified in Lean 4; see Table 2) as:
h
i
√
√
Q(R) = (2 − R) 4(8 2 − 11) + 6(3 − 2 2)R .

(18)

√
√
Both coefficients are strictly positive (8 2 − 11 > 0 since 128 > 121, and 3 − 2 2 > 0 since 9 > 8),
so Q(R) ≥ 0 for every R ∈ [0, 2], a contradiction! Hence S ≥ αR, proving (6).

5.2

Exact Corollaries for D2 , FPd−1 , S ∞ , and Bures Angle Contrast

3 ∼ D ), the Euclidean chordal dis• Full mixed qubits D2 and S ∞ : On S ∞ (and hence on S+
= 2
q
√
tance e(x, y) = ∥x − y∥2 = 2 sin(θ/2) ∈ [0, 2] is Ptolemaic with diam ≤ 2, and 2 − 4 − e2 =
p
2 − 2 cos(θ/2) = 2 sin(θ/4) = dBW .

• All pure-state projective spaces FPd−1 (d ≥ 2): For any unit vectors
u, v ∈ Fd , the
p
∗
∗
rank-one projections Pu = uu and Pv = vv satisfy ∥Pu − Pv ∥2 = 2 − 2|⟨u, v⟩|2 in the
real Euclidean Hilbert–Schmidt space of Hermitian d × d matrices over F (for OP2 , in the
27-dimensional
algebra J3 (O) with trace inner product Tr(X ◦ Y )). Setting
√ Euclidean Albert p
e([u], [v]) := 2∥Pu − Pv ∥2 = 2 1 − |⟨u, v⟩|2 ∈ [0, 2] gives a Hilbertian (hence Ptolemaic)
metric of diameter 2 satisfying
r

2−

q

4 − e([u], [v])2 =

q

2 − 2|⟨u, v⟩| = dBW ([u], [v]).

1, 2, 3) in
• Sharpness on RP1 : Taking four real unit vectors at angles ϕk = kπ/4 (k = 0, q
√
√
1
d−1
RP ⊂ FP
⊂ D2 gives dBW (0, 2) = dBW (1, 3) = 2 and adjacent distances 2 − 2,
achieving exact Ptolemy ratio 2(2−2√2) = 1 + √12 (verified in Lean 4; see Table 2).
• Contrast with Bures geodesic angle dA : On the very same four RP1 points, dA (0, 2) =
(π/2)2
dA (1, 3) = π2 and adjacent distances are π4 , yielding exact Ptolemy ratio 2(π/4)
2 = 2, saturating
the universal metric ceiling Π ≤ 2.
□

6

Formal Verification and Reproducibility

√
Every algebraic identity, exact Q( 2) sign verification, and finite-horizon rational certificate
in this paper has been independently verified across two zero-float layers (publicly archived
under the MIT license at https://github.com/lluiseriksson/bw-snowflaking-ptolemy, with
continuous integration executing both suites automatically on every commit):
15


Table 2: Lean 4.36.0 formalization map (lean/BWSnowflakingPtolemy.lean, 27 theorems,
-DwarningAsError=true, 0 sorryAx, 0 ofReduceBool).
Paper Result
3

Thm. 1.1 (S Gegenbauer)
Thm. 1.1 (S ∞ Cauchy cut)
Thm. 1.2 (Monotonicity)
Thm. 1.2 (RP2 p = 1/2)

Thm. 1.4 (Π(D3 , d1 ) = 4/3)
√
Thm. 1.5 (Π = 1 + 1/ 2)

Lean 4.36.0 Theorems (BWSnowflakingPtolemy.*)
s3_gegenbauer_numerator_identity, s3_gegenbauer_factors_pos,
s3_parity_amplitude_pos
sinfty_branch_cut_modulus_identity, sinfty_qsqrt2_scale_identity,
sinfty_first_16_taylor_coeffs_neg
binom_doubling_ratio_identity, binom_doubling_ratio_strict_pos,
rp2_rho_cubic_cancellation, remainder_factor_lt_half
lemniscate_right_tail_dominance, rp2_F1_exact, rp2_F2_exact,
rp2_F1_to_F6_all_strictly_neg, rp2_lemniscate_k6_certificate,
rp2_lemniscate_clean_327_250
traceless_3x3_l1_eq_two_op, traceless_3x3_hs_lower_bound,
traceless_3x3_hs_upper_bound, trace_ptolemy_d3_upper_sq,
trace_ptolemy_d3_extremizer_4_3
bw_ptolemy_lhs_lower, bw_ptolemy_rhs_upper,
bw_ptolemy_jensen_concavity,
bw_ptolemy_quadratic_factorization_exact,
bw_ptolemy_linear_factor_coeffs_pos,
bw_ptolemy_rp1_extremizer_and_angle_contrast

1. AST-audited zero-float Python verifier (src/verify_zero_float.py and test suite
in tests/): uses strictly Python int and fractions.Fraction (verified by an AST audit
forbidding float literals
S 3 Gegenbauer identities
√ and∞floating-point libraries), checking all
(n ≤ 200), exact Q( 2) S Taylor negativity (k ≤ 40), RP2 exact rational coefficients
F1 , . . . , F12 < 0, the exact rational lemniscate bound ϖ > 2L0,lb > 327/125 at k = 6, the
remainder bounds across all six spaces (RP2 , RP3 , CP2 , CP3 , HP2 , OP2 ), and both Ptolemy
theorems, together with 40-digit mpmath cross-checks (7/7 tests pass with pytest -v -W
error).
2. Standalone Init-only Lean 4.36.0 formalization (lean/BWSnowflakingPtolemy.lean
and lean/AuditAxioms.lean): 27 kernel-checked theorems compiling cleanly under lean
-DwarningAsError=true with zero sorryAx, zero Lean.ofReduceBool (native_decide), and
standard axioms only. Note√explicitly the formalization boundary: Lean 4.36.0 verifies all
algebraic identities, exact Q( 2) sign checks, spectral inequalities, and finite-horizon rational
certificates (Table 2), while classical real/complex analysis (Schoenberg’s and Gangolli’s
criteria, Cauchy contour deformation, and Sturm–Liouville integration by parts) is proved
analytically in Sections 2–5.

7

Open Problems

Our resolution of Open Problems 8.2 and 8.3 of [5] naturally highlights three concrete remaining
questions:
1. Mixed higher-dimensional Bures–Wasserstein
Ptolemy constant. Theorem
√
√ 1.5 proves
Π(D2 , dBW ) = Π(FPd−1 , dBW ) = 1+1/ 2 for all d ≥ 2. Does Π(Dd , dBW ) = 1+1/ 2 continue
to hold on the full mixed state space Dd for d ≥ 3? Extensive numerical
optimization over mixed
√
qutrit and orthogonal-pair ququart states never exceeded 1 + 1/ 2, suggesting an affirmative
√
√
answer, but for d ≥ 3 the Uhlmann quotient metric dBW (ρ, σ) = minU ∈U (d) ∥ ρ − σU ∥2 no
longer factors through a single Euclidean metric g(e).
√
2. Four-point negative type of JSD on Dd (d ≥ 3). Open Problem 8.1 of [5] remains
open: our adversarial optimization over > 2,000 pure, mixed, and near-singular 4-qutrit

16


configurations found λmax (P DJSD P ) ≤ 5 × 10−16 , supporting the conjecture that n = 5 (K2,3 )
is strictly minimal.
3. Attainment of p∗ (RP2 , dA ) = 1/2. While Theorem 1.2 proves p∗ (RP2 , dA ) ≤ 1/2 and our
1/2
1/2
numerical checks confirm ck (dA ) < 0 for all tested k ≥ 1 on RP2 , certifying ck (dA ) < 0 for
1/2
all k ≥ 1 (analogous to our Gauss lemniscate proof for dBW ) remains an appealing analytic
problem.

References
[1] P. Assouad, Plongements lipschitziens dans Rn , Bulletin de la Société Mathématique de
France 111 (1983), 429–448.
[2] R. Bhatia, T. Jain, and Y. Lim, On the Bures–Wasserstein distance between positive definite
matrices, Expositiones Mathematicae 37 (2019), no. 2, 165–191.
[3] J. Briët and P. Harremoës, Properties of classical and quantum Jensen–Shannon divergence,
Physical Review A 79 (2009), 052311.
[4] D. Bures, An extension of Kakutani’s theorem on infinite product measures to the tensor
product of semifinite w∗ -algebras, Transactions of the American Mathematical Society 135
(1969), 199–212.
[5] L. Eriksson, Exact dimensional dichotomies, Hilbertian rigidity, and Schoenberg snowflaking collapse for quantum Jensen–Shannon, Bures–Wasserstein, and α-z divergences,
AIRR.SCIENCE record ARR-2026-4RWY43W6XM9Z9BNP (2026), https://airr.science/
papers/ARR-2026-4RWY43W6XM9Z9BNP/.
[6] T. Foertsch, A. Lytchak, and V. Schroeder, Nonpositive curvature and the Ptolemy inequality,
International Mathematics Research Notices 2007 (2007), rnm100.
[7] R. Gangolli, Positive definite kernels on homogeneous spaces and certain stochastic processes
related to Lévy’s Brownian motion of several parameters, Annales de l’Institut Henri Poincaré,
Section B 3 (1967), no. 2, 121–226.
[8] I. J. Schoenberg, Metric spaces and positive definite functions, Transactions of the American
Mathematical Society 44 (1938), no. 3, 522–536.
[9] I. J. Schoenberg, Positive definite functions on spheres, Duke Mathematical Journal 9 (1942),
no. 1, 96–108.
[10] I. J. Schoenberg, A remark on M. M. Day’s characterization of inner-product spaces and a
conjecture of L. M. Blumenthal, Proceedings of the American Mathematical Society 3 (1952),
no. 6, 961–964.
[11] A. Uhlmann, The “transition probability” in the state space of a ∗-algebra, Reports on
Mathematical Physics 9 (1976), no. 2, 273–279.
[12] D. Virosztek, The metric property of the quantum Jensen–Shannon divergence, Advances in
Mathematics 380 (2021), 107595.

17

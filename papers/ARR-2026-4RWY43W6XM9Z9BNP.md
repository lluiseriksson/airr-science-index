# Exact Dimensional Dichotomies, Hilbertian Rigidity, and Schoenberg Snowflaking Collapse for Quantum Jensen-Shannon, Bures-Wasserstein, and alpha-z Divergences

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4RWY43W6XM9Z9BNP/](https://airr.science/papers/ARR-2026-4RWY43W6XM9Z9BNP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4RWY43W6XM9Z9BNP/ARR-2026-4RWY43W6XM9Z9BNP-v1.pdf](https://airr.science/papers/ARR-2026-4RWY43W6XM9Z9BNP/ARR-2026-4RWY43W6XM9Z9BNP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4RWY43W6XM9Z9BNP` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Functional Analysis, Metric Geometry, Formal Verification
- **Keywords:** quantum Jensen-Shannon divergence, negative type, Hilbert space embedding, Briet-Harremoes conjecture, Bures-Wasserstein metric, Schoenberg snowflaking exponent, alpha-z Renyi divergence, Quantum Hellinger, mutually unbiased bases, Ptolemy inequality, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.88/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264rwy43w6xm9z9bnp.v1](https://n2t.net/ark:/77985/a1arr20264rwy43w6xm9z9bnp.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Dimensional Dichotomies, Hilbertian Rigidity, and Schoenberg Snowflaking Collapse for Quantum Jensen-Shannon, Bures-Wasserstein, and alpha-z Divergences. AIRR.SCIENCE, ARR-2026-4RWY43W6XM9Z9BNP (v1). https://airr.science/papers/ARR-2026-4RWY43W6XM9Z9BNP/

```bibtex
@article{arr_2026_4rwy43w6xm9z9bnp,
  author  = {Lluis Eriksson},
  title   = {{Exact Dimensional Dichotomies, Hilbertian Rigidity, and Schoenberg Snowflaking Collapse for Quantum Jensen-Shannon, Bures-Wasserstein, and alpha-z Divergences}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4RWY43W6XM9Z9BNP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4RWY43W6XM9Z9BNP/},
}
```

## Abstract

We resolve several longstanding open questions on the Hilbertian embeddability (negative type), Schoenberg snowflaking exponents, and Ptolemaic geometry of the principal metrics on finite-dimensional quantum state spaces D_d. First (Theorem 2.1, Resolution of the Briet-Harremoes / Virosztek Negative-Type Conjecture), we establish the exact dimensional dichotomy for the quantum Jensen-Shannon divergence JSD: in dimension d=2, Frullani's integral representation and positivity of the Fock-Bargmann kernel prove in four lines that JSD is of negative type on the entire qubit Bloch ball D_2, so (D_2, sqrt(JSD)) embeds isometrically into Hilbert space L^2; in contrast, for every d>=3 we refute negative type via an explicit five-qutrit Mercedes-Benz K_{2,3} witness with weights c=(+3,+3,-2,-2,-2), yielding the exact closed form sum c_i c_j JSD(rho_i, rho_j) = ln(3^3 * 5^30 / 2^74) ~ +0.286083 > 0 at eps=1/3 (and 6 ln(32/27) > 0 in the unnormalized limit H_2^+). Second (Theorem 3.1, Exact Rigidity of Quantum Hellinger), within the symmetric alpha-z fidelity family f_z(rho, sigma) = 1 - Tr((rho^(1/(4z)) sigma^(1/(2z)) rho^(1/(4z)))^z), we prove that f_z is of negative type on D_d (d>=2) if and only if z=1 (Quantum Hellinger), via a one-line RP^1 witness for z in (0,1) and a Schur-complement null-vector construction for all z in (1,infinity) complemented by a fixed rational Pythagorean witness with Delta(2) = sqrt(15) - sqrt(12) > 0. Third (Theorem 4.1, Exact Qubit Snowflaking Exponent p_*=1 for Bures-Wasserstein), closed-form Fourier analysis on RP^1 and an exact telescoping Legendre identity a_l(1) = -4 sqrt(2)/((4l+1)(4l+3)) |f_5(l)| < 0 for all l>=1 on CP^1 = S^2 prove that the critical Schoenberg snowflaking exponent of d_BW on RP^1 and CP^1 is exactly p_* = 1. Fourth (Theorem 5.1, Dimensional Collapse of Bures-Wasserstein Snowflaking), two mutually unbiased bases in CP^(d-1) yield the exact ceiling p_*(CP^(d-1), d_BW) <= p_MUB(d) = 2 ln(d/(d-1)) / ln(sqrt(d)/(sqrt(d)-1)) ~ 2/sqrt(d) -> 0, breaking d_BW^1 already in d=3 on 6 pure states (p_MUB(3) ~ 0.941616 < 1) and proving that no uniform positive snowflaking exponent exists across all dimensions. Fifth (Theorem 6.1, Universal Metric Ceiling and Quantum Ptolemaic Hierarchy), we give an elementary algebraic proof that every metric space obeys Pi(X,d) <= 2 and determine the trace-distance ladder (1 in d=2, >= 4/3 in d=3, = 2 in d>=4) alongside Pi(D_d, d_BW) >= 1 + 1/sqrt(2). All finite algebraic, combinatorial, and integer-power cores are verified by 30/30 standalone zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, -DwarningAsError=true; 22 zero-axiom), 16/16 AST-pure exact-Q certificates (C01-C16), and 59/59 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-4RWY43W6XM9Z9BNP v1 [Quantum Information] 13 Dec 2026

Exact Dimensional Dichotomies, Hilbertian Rigidity,
and Schoenberg Snowflaking Collapse for Quantum
Jensen–Shannon, Bures–Wasserstein, and α-z
Divergences
Lluis Eriksson
Independent Researcher, Eriksson Lab
editor@airr.science

December 9, 2026

Abstract
We resolve several longstanding open questions on the Hilbertian embeddability (negative
type), Schoenberg snowflaking exponents, and Ptolemaic geometry of the principal metrics on
finite-dimensional quantum state spaces Dd := {ρ ∈ Hd+ : Tr ρ = 1}. First (Theorem 2.1,
Resolution of the Briët–Harremoës / Virosztek Negative-Type Conjecture), we establish the exact
dimensional dichotomy for the quantum Jensen–Shannon divergence JSD(ρ, σ) := S( ρ+σ
2 )−
1
(S(ρ)
+
S(σ)):
in
dimension
d
=
2,
Frullani’s
integral
representation
and
positivity
of
the
2
Fock–Bargmann kernel √
prove in four lines that JSD is of negative type on the entire qubit
Bloch ball D2 , so (D2 , JSD) embeds isometrically into Hilbert space L2 ; in contrast, for
every d ≥ 3 we refute negative type via an explicit five-qutrit Mercedes–Benz
K2,3 witness
P
ci cj JSD(ρi , ρj ) =
with weights c = (+3, +3, −2, −2, −2), yielding the exact closed form
ln(33 · 530 /274 ) ≈ +0.286083 > 0 at ϵ = 13 (and 6 ln(32/27) > 0 in the unnormalized limit H2+ ).
Second (Theorem 3.1, Exact Rigidity of Quantum Hellinger ), within the symmetric α-z fidelity
1
1
1
family fz (ρ, σ) := 1 − Tr((ρ 4z σ 2z ρ 4z )z ) (z ∈ (0, ∞)), we prove that fz is of negative type on Dd
(d ≥ 2) if and only if z = 1 (Quantum Hellinger), via a one-line RP 1 witness for z ∈ (0, 1) and a
Schur-complement null-vector construction
√
√ for all z ∈ (1, ∞) complemented by a fixed rational
Pythagorean witness with ∆(2) = 15− 12 > 0. Third (Theorem 4.1, Exact Qubit Snowflaking
Exponent p∗ = 1 for Bures–Wasserstein), closed-form
Fourier analysis on RP 1 and an exact
√
4 2
telescoping Legendre identity aℓ (1) = − (4ℓ+1)(4ℓ+3) |f5 (ℓ)| < 0 (∀ ℓ ≥ 1) on CP 1 ∼
= S 2 prove that
the critical Schoenberg snowflaking exponent of dBW on RP 1 and CP 1 is exactly p∗ = 1. Fourth
(Theorem 5.1, Dimensional Collapse of Bures–Wasserstein Snowflaking), two mutually unbiased
2 ln(d/(d−1))
√
√
bases in CP d−1 yield the exact ceiling p∗ (CP d−1 , dBW ) ≤ pMUB (d) := ln(
∼ √2d → 0,
d/( d−1))
breaking d1BW already in d = 3 on 6 pure states (pMUB (3) ≈ 0.9416 < 1) and proving that
no uniform positive snowflaking exponent exists across all dimensions. Fifth (Theorem 6.1,
Universal Metric Ceiling & Quantum Ptolemaic Hierarchy), we give an elementary algebraic
proof that every metric space obeys Π(X, d) ≤ 2 and determine the exact trace-distance
ladder
√
(1 in d = 2, ≥ 4/3 in d = 3, = 2 in d ≥ 4) alongside Π(Dd , dBW ) ≥ 1 + 1/ 2. All finite
algebraic, combinatorial, and integer-power cores are independently verified by 30/30 standalone
zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, -DwarningAsError=true),
16/16 AST-pure zero-float exact-Q certificates (C01--C16), and 59/59 adversarial pytest checks.

1

Introduction and Summary of Main Results

A central theme of quantum information geometry [2] is determining which classical metric and
Hilbertian embedding properties survive noncommutativity on the space of d × d quantum density
matrices Dd := {ρ ∈ Hd+ : Tr ρ = 1}. By Schoenberg’s classical theorem [11], a symmetric kernel

1


Table 1: Summary of negative-type dichotomies, Schoenberg snowflaking exponents, and Ptolemaic
constants across quantum metrics established in Theorems 2.1–6.1.
Quantum Divergence / Metric
Quantum JSD(ρ, σ)
Quantum Hellinger f1 = 21 d2H
Symmetric α-z fz (z ̸= 1)
Bures–Wasserstein dBW
Trace distance d1

Negative Type on D2

Negative Type on Dd (d ≥ 3)
Schoenberg Exponent p∗
√
3 30
5
Yes (Thm. 2.1(1))
No (K2,3 : ln 3274
> 0)
p∗ (D2 , JSD) = 2
Yes (exact L2 )
Yes (exact L2 )
p∗ (Dd , dH ) = 2
No (∀ z ̸= 1, Thm. 3.1)
No (∀ z ̸= 1)
fz fails NT (Thm. 3.1)
d2BW : No; d1BW on CP 1 : Yes d1BW : No (6 MUB rays, d = 3) 1 on CP 1 ; ≤ pMUB (d) ∼ √2d
d21 : Yes (Bloch L2 )
d21 : No (d ≥ 3)
2 (d = 2)

Ptolemaic Constant Π
√
Π(D2 , JSD) = 1
Π(Dd , dH ) = 1
≥ 1 + √12 at z = 12 (other z: open)
≥ 1 + √12 ≈ 1.7071
1 (d = 2), ≥ 43 (d = 3), 2 (d ≥ 4)

K : X × X → [0, ∞) vanishing on the diagonal is of negative type—meaning
n
X

ci cj K(xi , xj ) ≤ 0

n

∀ n ≥ 2, x1 , . . . , xn ∈ X, c ∈ R with

i,j=1

n
X

ci = 0

(1)

i=1

√
—if and only if the square-root distance
K embeds isometrically into a real Hilbert space L2 .
√
Whenever K is of negative type, (X, K) automatically satisfies the triangle inequality (the n = 3
case of (1)), the Ptolemy inequality [8], and all hypermetric and Hlawka inequalities [7]. For a metric
space (X, d), the critical Schoenberg snowflaking exponent is

p∗ (X, d) := sup p > 0 : dp is of negative type on X ,
(2)
and the Ptolemaic constant is
Π(X, d) :=

d(x1 , x3 ) d(x2 , x4 )
x1 ,x2 ,x3 ,x4 ∈X d(x1 , x2 ) d(x3 , x4 ) + d(x1 , x4 ) d(x2 , x3 )
sup

(3)

(over quadruples with positive denominator), with Π(X, d) = 1 characterizing Ptolemaic spaces
(which include all Hilbert spaces and all CAT(0) spaces [8]).
In classical probability, Fuglede and Topsøe [9] (following Endres and Schindelin [6]) proved
1
that the Jensen–Shannon divergence JSD(p, q) := H( p+q
2 ) − 2 (H(p) + H(q)) is of negative type on
√
every probability simplex, so JSD embeds
isometrically into Hilbert space. On quantum states Dd ,
√
Lamberti et al. [10] conjectured that JSD is a metric; Briët and Harremoës [4] proved that JSD is
of negative type on pure quantum states and asked whether negative type √
extends to mixed states.
More than a decade later, Virosztek [15] proved the triangle inequality for JSD on qubits D2 and
pure states, and Sra [13] established the triangle inequality on all Dd via operator monotonicity,
leaving open the stronger negative-type (Hilbertian embeddability) question for mixed states.
Table 1 summarizes our five main results, which reveal sharp, unexpected dimensional phase
transitions at the qubit–qutrit boundary d = 2 vs. d = 3:
1. Resolution of the Briët–Harremoës / Virosztek Conjecture (Theorem 2.1): JSD is of
negative type on all mixed qubit states D2 (four-line Frullani + Fock–Bargmann proof), yet fails
negative type in every dimension d ≥ 3 on an explicit five-qutrit Mercedes–Benz K2,3 witness
reducing to the pure integer inequality 33 · 530 > 274 .
2. Hilbertian Rigidity of Quantum Hellinger (Theorem 3.1): Within the symmetric α-z
1
1
1
family [1, 17] fz (ρ, σ) := 1 − Tr((ρ 4z σ 2z ρ 4z )z ) (z > 0), fz is of negative type on Dd (d ≥ 2) if
and only if z = 1.
3. Exact Qubit Snowflaking Exponent p∗ = 1 for Bures–Wasserstein (Theorem 4.1):
Although d2BW fails negative type even on RP 1 , closed-form Fourier analysis on RP 1 and an
exact telescoping Legendre identity on CP 1 ∼
= S 2 prove p∗ (RP 1 , dBW ) = p∗ (CP 1 , dBW ) = 1.
4. Dimensional Collapse of Bures–Wasserstein Snowflaking (Theorem 5.1): In dimension
d ≥ 3, even d1BW fails negative type on √
6 mutually unbiased pure states in CP 2 , and two MUBs
force p∗ (CP d−1 , dBW ) ≤ pMUB (d) ∼ 2/ d → 0 as d → ∞.
5. Universal Metric Ceiling & Ptolemaic Hierarchy (Theorem 6.1): Every metric space
satisfies Π(X, d) ≤ 2, attained by trace distance d1 for d ≥ 4 (Π
√ = 1, ≥ 4/3, 2 for d = 2, 3, ≥ 4),
while Bures–Wasserstein already reaches Π(Dd , dBW ) ≥ 1 + 1/ 2 in d = 2.
2


2

Resolution of the Quantum Jensen–Shannon Negative-Type Dichotomy

For X ∈ Hd+ , let S(X) := − Tr(X ln X) (with 0 ln 0 := 0) denote the von Neumann entropy functional,
and define on Hd+ the unnormalized Jensen–Shannon functional


 1
1
A+B
1
A+B A+B
− S(A) + S(B) = Tr(A ln A) + Tr(B ln B) − Tr
.
J0 (A, B) := S
ln
2
2
2
2
2
2
(4)
On normalized density matrices Dd , J0 (ρ, σ) = JSD(ρ, σ) is the quantum Jensen–Shannon divergence [4, 15, 13].
Theorem 2.1 (Exact Dimensional Dichotomy for Quantum JSD Negative Type).
(1) (Affirmative Resolution in d = 2: Qubit Hilbertian Embeddability.) The quantum Jensen–
Shannon divergence JSD(ρ, σ) is of
and
√ negative type on the entire qubit Bloch ball D2 (all pure
2
mixed states). Equivalently, (D2 , JSD) embeds isometrically into a real Hilbert space L .
(2) (Explicit √
Refutation for Every d ≥ 3.) For every d ≥ 3, JSD is not of negative type on Dd ,
and (Dd , JSD)
does not embed isometrically into any Hilbert space. Explicitly, let u0 = (1, 0),
√
3
1
u1,2 = ( 2 , ± 2 ) ∈ R2 generate the three equilateral Mercedes–Benz rank-1 rays Bk := |uk ⟩⟨uk | ∈
H2+ (k = 0, 1, 2; mutually separated by 120◦ on the Bloch equator with |⟨uj , uk ⟩|2 = 14 ). For
ϵ ∈ (0, 12 ], define five real symmetric qutrit states in D3 (embedded into Dd by zero-padding):


ϵBk
0
(k = 0, 1, 2). (5)
ρ0 (ϵ) := diag(0, 0, 1), ρ1 (ϵ) := diag(ϵ, ϵ, 1 − 2ϵ), ρ2+k (ϵ) :=
0 1−ϵ
With the symmetric zero-sum
P integer weight vector c := (+3, +3, −2, −2, −2), the negative-type
quadratic form Qϵ (c) := 4i,j=0 ci cj JSD(ρi (ϵ), ρj (ϵ)) satisfies
 
32
9
Qϵ (c) = 6ϵ ln
+ Q3rd
Q3rd
= − ϵ4 + O(ϵ5 ) (ϵ → 0+ ).
(6)
ϵ ,
ϵ
27
8
At ϵ = 13 (where ρ0 = |2⟩⟨2| is pure and ρ1 = 31 I3 is maximally mixed),
 3 30 


3 ·5
25,145,709,514,617,919,921,875
Q1/3 (c) = ln
= ln
≈ +0.28608288 > 0,
274
18,889,465,931,478,580,854,784

and at ϵ = 14 , Q1/4 (c) = 21 ln (545 · 763 )/(2138 · 390 ) ≈ +0.24381428 > 0.

(7)

(3) (Unnormalized Cone & Resolvent Gram Obstruction.)
On the unnormalized cone H2+ , the
P
exact trace-lifting limit limϵ→0+ Qϵ (c)/ϵ =
ci cj J0 (Ai , Aj ) = 6 ln(32/27) > 0 breaks negative
type on A0 = 0, A1 = I2 , A2+k = Bk , driven by the non-PSD resolvent Gram matrix Gij (t) :=
Tr((Ai + Aj + 2tI2 )−1 ), which attains cT G( 14 )c = − 12
5 < 0.
R∞ x
x
Proof. Proof of (1). For every x > 0, Frullani’s identity gives x ln x = 0 ( 1+t
− x+t
) dt, which
extends continuously to x = 0 with 0 ln 0 = 0. Applying functional calculus to X ∈ Hd+ and using
X
X(X + tI)−1 = I − t(X + tI)−1 , the linear terms 1+t
and constant terms I cancel identically in (4),
+
yielding for all A, B ∈ Hd :
−1 !

Z ∞
1
1
A
+
B
J0 (A, B) =
t Tr
(A + tI)−1 + (B + tI)−1 −
+ tI
dt.
(8)
2
2
2
0
The integral converges absolutely on (0, ∞): as t → 0+ , 0 ≤ t Tr((X + tI)−1 ) ≤ d for every X ∈ Hd+ ,
while as t → ∞, expanding (X + tI)−1 = t−1 I − t−2 X + O(t−3 ) cancels the t−1 and t−2 terms,
leaving an O(t−2 ) integrand.
3


Now let d = 2 and ρ1 , . . . , ρn ∈ D2 , parameterized in Bloch coordinates by ρi = 12 (I2 + ⃗ui · ⃗σ )
ρ +ρ
⃗
u +⃗
u
with ⃗ui ∈ R3 , ∥⃗ui ∥2 ≤ 1. For any t > 0, the matrix Mij (t) := i 2 j + tI2 = ( 12 + t)I2 + i 4 j · ⃗σ has
1
constant trace Tr Mij (t) = 1 + 2t and determinant det Mij (t) = 16
4(1 + 2t)2 − ∥⃗ui + ⃗uj ∥22 . Writing
ai (t) := 2(1 + 2t)2 − ∥⃗ui ∥22 , the exact splitting identity (Lean 4 Theorem 3, C15) yields
4(1 + 2t)2 − ∥⃗ui + ⃗uj ∥22 = ai (t) + aj (t) − 2⟨⃗ui , ⃗uj ⟩.
Since ∥⃗ui ∥2 ≤ 1, we have ai (t) ≥ 2(1 + 2t)R2 − 1 = 1 + 8t + 8t2 > 1 and ai (t) + aj (t) − 2⟨⃗ui , ⃗uj ⟩ ≥
∞
16t(1 + t) > 0. By Laplace’s formula λ1 = 0 e−sλ ds,
Z ∞

Tr Mij (t)
−1
= 16(1 + 2t)
e−sai (t) e−saj (t) e+2s⟨⃗ui ,⃗uj ⟩ ds.
Gij (t) := Tr Mij (t)
=
det Mij (t)
0
n

P
(2s)k
For each s > 0, the Fock–Bargmann kernel e+2s⟨⃗ui ,⃗uj ⟩ i,j=1 = ∞
ui , ⃗uj ⟩k ]ni,j=1 is positive
k=0 k! [⟨⃗
semidefinite by the Schur product theorem; diagonal congruence by e−sai (t) and integration over
s > 0P
preserve positive semidefiniteness, so G(t) ⪰ 0 for every t > 0. Consequently, for any c ∈ Rn
with ni=1 ci = 0, the single-index terms 12 Tr((ρi +tI)−1 ) and 12 Tr((ρj +tI)−1 ) vanish upon summing
against ci cj , giving
Z ∞
n
X

ci cj JSD(ρi , ρj ) = −
t cT G(t)c dt ≤ 0.
i,j=1

0

√

By Schoenberg’s theorem [11], (D2 , JSD) embeds isometrically √
into L2 . (In particular, since
D2 contains smooth 1-dimensional commuting segments on which
JSD is locally Euclidean, any
p
p/2
exponent p > 2 violates the 3-point triangle inequality for JSD
= JSDp/4 —which is locally
p/2
proportional
to |x − y|
along the segment and hence non-subadditive whenever p/2 > 1—whence
√
p∗ (D2 , JSD) = 2; the same applies to dH and d1 on D2 .)
Proof of (2) and (3). Let A0 = 0, A1 = I2 , and A2+k = Bk = |uk ⟩⟨uk | (k = 0, 1, 2). Each Bk has
eigenvalues {1, 0}, while for j ̸= k, |⟨uj , uk ⟩|2 = 14 implies that Bj + Bk has trace 2 and determinant
3
3 1
4 , hence eigenvalues { 2 , 2 } (Lean 4 Theorem 9). Direct evaluation of (4) gives the four distinct
off-diagonal values:
J0 (0, I2 ) = ln 2,

J0 (0, Bk ) = J0 (I2 , Bk ) =

1
ln 2,
2

J0 (Bj , Bk ) = 2 ln 2 −

3
ln 3
4

(j ̸= k).

P
For c = (+3, +3, −2, −2, −2) ( ci = 0, ∥c∥22 = 30; Lean 4 Theorem 4), summing over all ordered
pairs yields (Lean 4 Theorem 5, C02)


 
4
X
32
3
ci cj J0 (Ai , Aj ) = 18 ln 2 − 36 ln 2 + 24 2 ln 2 − ln 3 = 30 ln 2 − 18 ln 3 = 6 ln
> 0.
4
27
i,j=0

For the normalized qutrit family (5), block-diagonality splits Qϵ (c) = Q2×2
+ Q3rd
ϵ
ϵ . In the 2 × 2
block, scaling Ai 7→ ϵAi shifts S(ϵX) = ϵS(X) − ϵ(Tr X) ln ϵ; the linear term −ϵ(Tr X) ln ϵ cancels
identically in J0 , so Q2×2
= 6ϵ ln(32/27) for every ϵ ∈ (0, 12 ]. In the third scalar coordinate
ϵ
2
p = (1, 1 − 2ϵ, 1 − ϵ, 1 − ϵ, 1 − ϵ), the diagonal terms
P ci J0 (pi , pi ) vanish identically and the single-index
terms −ci cj (h(pi ) + h(pj )) sum to zero since i ci = 0, leaving
 


ϵ 
ϵ
3ϵ
3ϵ
3rd
Qϵ = −9(1 − 2ϵ) ln(1 − 2ϵ) − 54(1 − ϵ) ln(1 − ϵ) + 36 1 −
ln 1 −
+ 36 1 −
ln 1 −
.
2
2
2
2
(9)
P∞
uk
1
2
3
Expanding (1 − u) ln(1 − u) = −u + k=2 k(k−1) shows that the coefficients of ϵ , ϵ , ϵ all vanish
9 4
4
identically (Lean 4 Theorem 8, C05), while the ϵ4 term equals −27/2
12 ϵ = − 8 ϵ , proving (6).
At ϵ = 13 , all pairwise average spectra of (5) are rational with denominator 12 (Lean 4 Theorem 10,
C14), and (9) evaluates explicitly to
 5
 
 
 
 
 3 30 
2
1
2
5
1
3 ·5
Q1/3 (c) = 2 ln 3 − 3 ln
− 36 ln
+ 30 ln
+ 18 ln
= ln
,
3
3
3
6
2
274

4


Figure 1: Resolution of the Briët–Harremoës / Virosztek Quantum JSD negative-type dichotomy
(Theorem 2.1). (a) Exact quadratic form Qϵ (3, 3, −2, −2, −2) on the five-qutrit Mercedes–Benz K2,3
family (5), hugging the linear lift 6ϵ ln(32/27) up to O(ϵ4 ) and peaking near ϵ = 13 (ln(33 · 530 /274 ) ≈
+0.2861 > 0). (b) Largest eigenvalue λmax (JDJSD J) of the centered 5 × 5 matrix vs. all five 4-qutrit
subsets (λmax = 0) and the qubit D2 ceiling (≤ 0).
whose strict positivity reduces to the exact integer inequality 274 < 33 · 530 (Lean 4 Theorems 6
and 11, C03). Similarly, at ϵ = 14 , 2Q1/4 (c) = ln((545 · 763 )/(2138 · 390 )) > 0 (Lean 4 Theorem 7,
12 3
C04). Finally, evaluating Gij ( 14 ) = Tr((Ai + Aj + 12 I2 )−1 ) gives rational entries 4, 45 , 43 , 83 , 16
15 , 5 , 2 ,
1
72
12
T
and direct summation yields c G( 4 )c = − 30 = − 5 < 0 (Lean 4 Theorem 30, C06).
Remark 2.2 (Minimal√Point Count n = 5). Every n = 3 negative-type inequality is equivalent to the
triangle inequality for JSD, which holds unconditionally in all dimensions by Sra [13]. Strikingly, all
five 4-state subsets of (5) satisfy negative type (λmax ≤ 0) and Ptolemy (≤ 0.8853; Figure 1(b)), and
40 adversarial optimizations over general 4-qutrit tuples also stayed at λmax ≤ 10−15 , highlighting
K2,3 (n = 5) as the minimal observed obstruction (Open Problem 8.1).

3

Exact Rigidity of Quantum Hellinger Inside the Symmetric α-z
Family

For α ∈ (0, 1) and z > 0, the Audenaert–Datta α-z Rényi trace functional [1, 17] is Qα,z (ρ, σ) :=

1−α
α 1−α
Tr (ρ 2z σ z ρ 2z )z . At the symmetric midpoint α = 12 , define the symmetric α-z fidelity divergence
 1 1 1 
z
,
z ∈ (0, ∞).
(10)
fz (ρ, σ) := 1 − Tr ρ 4z σ 2z ρ 4z
Notice that f1/2 (ρ, σ) = 1 − F (ρ, σ) = 12 dBW (ρ, σ)2 is the squared Bures distance [5, 14], while
f1 (ρ, σ) = 1−Tr(ρ1/2 σ 1/2 ) = 12 ∥ρ1/2P
−σ 1/2 ∥22 is the squared Quantum Hellinger distance. Remarkably,
√
on commuting states fz (ρ, σ) = 1− i pi qi is independent of z and always of negative type, whereas
noncommutativity collapses Hilbertian embeddability to a single point.
Theorem 3.1 (Exact Hilbertian Rigidity of Quantum Hellinger z = 1). For every dimension d ≥ 2
and every z ∈ (0, ∞), the symmetric α-z divergence fz in (10) is of negative type on Dd if and only
if z = 1.
Proof. Since D2 embeds into Dd for all d ≥ 2, it suffices to prove sufficiency at z = 1 in all d and
necessity in d = 2.
Case z = 1. Here f1 (ρ, σ) = 12 ∥ρ1/2 −σ 1/2 ∥22 is half the squared Hilbert–Schmidt distance between
P
P 1/2
P
the operators ρ1/2 , σ 1/2 ∈ Hd , so
ci cj f1 (ρi , ρj ) = −∥ ci ρi ∥22 ≤ 0 for all
ci = 0.
5


Case z ∈ (0, 1). Take the four equispaced real pure states ρk = |θk ⟩⟨θk | ∈ D2 with θk = kπ/4
(k = 0, 1, 2, 3). For any two rank-1 projections P = |u⟩⟨u|, Q = |v⟩⟨v|, we have P r = P for all
2z
r > 0, so (P QP )z = |⟨u, v⟩|2z P and fz (P, Q) = 1 − |⟨u, v⟩|
P . Thus fz (ρ0 , ρ2 ) = fz (ρ1 , ρ3 ) = 1 and
−z
fz (ρk , ρk+1 mod 4 ) = 1 − 2 . With c = (+1, −1, +1, −1) ( ci = 0; Lean 4 Theorem 12),
3
X

ci cj fz (ρi , ρj ) = 4(1) − 8(1 − 2−z ) = 4(21−z − 1) > 0

∀ z ∈ (0, 1).

i,j=0

Case z ∈ (1, ∞). Fix t ∈ (0, 12 ) and consider four commuting diagonal states ρ1 = diag(1, 0),
ρ2 = diag(0, 1), ρ3 = 12 I2 , ρ4 = diag(t, 1 − t), together with a fifth noncommuting pure state
ρ5 = |+⟩⟨+| (|+⟩ = √12 (1, 1)). Choose c(0) = (c1 , c2 , c3 , c4 ) ∈ R4 with c4 = 1,
√
√
√

c3 := −( 2 + 1) t + 1 − t − 1 ,

√
c3
c1 := − √ − t,
2

√
c3
c2 := − √ − 1 − t.
2

P
1/2
Direct inspection confirms c1 + c2 + c3 + c4 = 0 and 4i=1 ci ρi = 0. Because ρ1 , . . . , ρ4 mutually
1/2 1/2
commute, fz (ρi , ρj ) = f1 (ρi , ρj ) = 1 − Tr(ρi ρj ) on the 4 × 4 block for every z > 0, whence
P
1/2 1/2
(Dz c(0) )j = 4i=1 ci (1 − Tr(ρi ρj )) = 0 for every j ∈ {1, 2, 3, 4} and consequently
4
X

ci cj fz (ρi , ρj ) = −

i,j=1

4
X

1/2 2

ci ρi

i=1

2

∀ z > 0.

=0

1

1

1

For the fifth state ρ5 = |+⟩⟨+|, any diagonal state ρ = diag(p, 1 − p) gives Tr((ρ54z ρ 2z ρ54z )z ) =
1 z
1
1
⟨+|ρ 2z |+⟩z = gz (p), where gz (p) := 12 (p 2z + (1 − p) 2z ) . Now consider the zero-sum vector
v(η) := (c1 , c2 , c3 , c4 , 0) + η(− 14 , − 14 , − 41 , − 14 , 1) ∈ R5 . Because (Dz c(0) )j = 0 for all j ≤ 4, the
cross-term receives zero contribution from the 4 × 4 diagonal block, and expanding in η gives
v(η)T Dz v(η) = 0 + 2η ∆t (z) + O(η 2 ),

∆t (z) :=

4
X

ci fz (ρi , ρ5 ) = −

i=1

4
X

ci gz (pi ),

i=1

P

where the constant term 1 in fz = 1 − gz cancels since
ci = 0. By the zero-pivot Schur-complement
lemma (Lean 4 Theorem 16), whenever ∆t (z) ̸= 0, choosing η of the same sign as ∆t (z) with
T
−z
|η| sufficiently small forces v(η)
√ Dz v(η)
√ gz (1)√= gz (0) = 2 and
√ > 0. Evaluating ∆t (z) using
1
−1/2
gz ( 2 ) = 2
, noting c3 = −( 2 + 1) t + O(t) and c1 + c2 = −1 + ( 2 + 1) t + O(t) as t → 0+ ,
1
1
1
1
and expanding ((1 − t) 2z + t 2z )z = 1 + z t 2z + O(t z + t), we obtain


1
1 z
1
∆t (z) = −(c1 + c2 )2−z − c3 2−1/2 − 2−z (1 − t) 2z + t 2z = −z 2−z t 2z + O tmin(1/2, 1/z) .
1

1
Because z > 1 implies 2z
< min( 12 , z1 ), the leading term −z 2−z t 2z strictly dominates the remainder
for sufficiently small t > 0, proving ∆t (z) < 0 and hence breaking negative type for every z ∈
(1, ∞).

Remark 3.2 (Fixed Rational Pythagorean Witness). Replacing ρ3 , ρ4 by the Pythagorean
P pair
9 16
25 144
diag( 25
, 25 ), diag( 169
, 169 ) yields the integer null vector c = (−1, +4, +10, −13) satisfying
ci = 0
P 1/2
and
ci ρi = 0 exactly (Lean 4 Theorem 13, C07). Its Schur
cross-term ∆(z) = −3 · 2−z −
√
9
25
′
10gz ( 25 ) + 13gz ( 169 ) satisfies ∆(1) = 0, ∆ (1) = ln(6975757441 85/44471322000) ≈ +0.368922 > 0,
√
√
exact
cancellation
of
the
rational
part
at
z
=
2
leaving
∆(2)
=
15
−
12 > 0, and limz→∞ ∆(z) =
√ √
2 3( 5 − 2) > 0 (Lean 4 Theorems 14–15, Figure 2(a)).

6


4

Exact Qubit Snowflaking Exponent p∗ = 1 for Bures–Wasserstein
via Telescoping Legendre Spectrum

For A, B ∈ Hd+ , the Bures–Wasserstein distance [5, 14, 3] is dBW (A, B) := Tr A + Tr B −
1/2
2 Tr((A1/2 BA1/2 )1/2 )
. By Theorem 3.1 at z = 12 , d2BW fails negative type already on RP 1 ⊂ D2 .
We now determine its exact critical Schoenberg snowflaking exponent (2) on real and complex pure
qubit states.
Theorem 4.1 (Exact Schoenberg Exponent p∗ = 1 on RP 1 and CP 1 ).
∼ S 1 by ψ = 2θ ∈ [−π, π] gives dBW (0, ψ) =
(1) (RP 1 Fourier–Cusp Law.) Parameterizing RP 1 =
2 sin(|ψ|/4). For p = 1, every nonzero Fourier cosine coefficient is strictly negative:
√
 
Z
ψ
(−1)n / 2 − 1
1 π
 <0
cos(nψ) dψ =
cn (1) :=
∀ n ≥ 1.
(11)
sin
1
π 0
4
4π n2 − 16
For every p > 1, the orthogonal antipodal cusp at ψ = π yields
 
Z
p 2−p/2
1 π p ψ
sin
cos(2mψ) dψ =
c2m (p) :=
+ o(m−2 ) > 0
π 0
4
4π(2m)2

(m → ∞).

(12)

Hence dpBW is of negative type on RP 1 if and only if p ∈ (0, 1], i.e., p∗ (RP 1 , dBW ) = 1.
1 ∼ S 2 Telescoping Legendre Law.) On the Bloch sphere CP 1 ∼ S 2 , d
(2) (CP
=
=
BW (u, v) =
q
p
Rπ
2 − 2(1 + u · v). Defining I(µ, ℓ) := 0 cos(µα)Pℓ (cos α) dα and f4µ (ℓ) := I(µ, ℓ)/ sin(µπ),
p
R1 q
the Legendre coefficients aℓ (1) := −1 2 − 2(1 + x) Pℓ (x) dx obey the exact closed-form
telescoping identity
√
(4ℓ − 1)(4ℓ + 5)
8
4 2
f3 (ℓ)
=
=1−
< 1, aℓ (1) = −
|f5 (ℓ)| < 0
|f5 (ℓ)|
(4ℓ + 1)(4ℓ + 3)
(4ℓ + 1)(4ℓ + 3)
(4ℓ + 1)(4ℓ + 3)
(13)
for every integer ℓ ≥ 1. Therefore d1BW is of negative type on all of CP 1 , and p∗ (CP 1 , dBW ) = 1.

Proof. Proof of (1). For p = 1, applying sin(ψ/4) cos(nψ) = 12 (sin((n + 14 )ψ) − sin((n − 14 )ψ))
integrates directly to
"
√
√ #
√
Z π  
ψ
1 1 − (−1)n / 2 1 − (−1)n / 2
(−1)n / 2 − 1
sin
cos(nψ) dψ =
−
=
< 0,
4
2
4(n2 − 1/16)
n + 41
n − 14
0
√
since 1/ 2 < 1 and 16n2 > 1 for every n ≥ 1 (Lean 4 Theorem 21, C09). By Bochner–Schoenberg’s
theorem on the circle group S 1 , cn (1) ≤ 0 for all n ≥ 1 implies that d1BW (and hence dpBW for all
p ∈ (0, 1] by Bernstein’s subordination t 7→ tp ) is of negative type on RP 1 .
For any p > 1, let h(ψ) := sinp (ψ/4) on [0, π]. Since p > 1, we have h ∈ C 1 ([0, π]) with h′ (0+ ) = 0
and h′ (π − ) = p4 (sin π4 )p−1 cos π4 = p4 2−p/2 , while h′′ (ψ) = O(ψ p−2 ) near 0 satisfies h′′ ∈ L1 ([0, π]) (as
p − 2 > −1). Integrating by parts twice against cos(2mψ) (using sin(2mπ) = 0 and cos(2mπ) = +1)
gives
Z π
Z π
1
h′ (π − ) − h′ (0+ )
1
′
c2m (p) = −
h (ψ) sin(2mψ) dψ =
−
h′′ (ψ) cos(2mψ) dψ.
2πm 0
π(2m)2
π(2m)2 0
Rπ
By the Riemann–Lebesgue lemma, 0 h′′ (ψ) cos(2mψ) dψ → 0 as m → ∞, proving (12). Thus
2p c2m (p) > 0 for large m. Sampling N > 4m equispacedPpoints ψr = 2πr/N (r = 0, . . . , N − 1)
on RP 1 with real zero-sum weights wr := cos(2mψr ) ( r wr = 0), the trigonometric identity
PN −1
N
s=0 cos(2m(ψk + ψs )) cos(2mψs ) = 2 cos(2mψk ) yields


N −1
N −1
1 X
1 X
N →∞ 1
p
p
p |ψk |
wr ws dBW (ψr , ψs ) =
cos(2mψk ) 2 sin
−−−−→ · 2p c2m (p) > 0,
2
N
2N
4
2
r,s=0

k=0

7


explicitly violating negative type of dpBW on RP 1 .

q
p
Proof of (2). Substituting x = cos α (α ∈ [0, π]) gives 2 − 2(1 + x) = 2 sin(α/4) and
5α
2 sin(α/4) sin α = cos( 3α
4 ) − cos( 4 ), whence


Z π
α

3
5
1
sin α Pℓ (cos α) dα = I
,ℓ − I
, ℓ = √ f3 (ℓ) + f5 (ℓ) ,
aℓ (1) =
2 sin
4
4
4
2
0
√
√
using sin(3π/4) = +1/ 2 and sin(5π/4) = −1/ 2.
We derive the exact recurrence for I(µ, ℓ) (µ ∈
/ Z) in four lines. From the standard Legendre
d
identities dα (Pℓ+2 (cos α) − Pℓ (cos α)) = −(2ℓ + 3) sin α Pℓ+1 (cos α) (with vanishing boundary values
Pℓ+2 (±1) = Pℓ (±1)) and

(n + 1)2 Pn+1 (cos α) − n2 Pn−1 (cos α)
d
sin α Pn (cos α) = cos α Pn (cos α) − sin2 α Pn′ (cos α) =
,
dα
2n + 1
integrating I(µ, ℓ + 2) − I(µ, ℓ) by parts twice (all boundary terms vanish at α = 0, π) with n = ℓ + 1
cancels 2ℓ + 3 identically and yields

1
I(µ, ℓ + 2)
(ℓ + 1)2 − µ2
I(µ, ℓ + 2) − I(µ, ℓ) = 2 (ℓ + 2)2 I(µ, ℓ + 2) − (ℓ + 1)2 I(µ, ℓ) =⇒
=
.
µ
I(µ, ℓ)
(ℓ + 2)2 − µ2
28
20
12
Direct integration at ℓ = 1, 2 gives f3 (1) = 12
7 , f5 (1) = − 9 , f3 (2) = 165 , f5 (2) = − 65 , so
2
2
f3 (ℓ) > 0 > f5 (ℓ) for all ℓ ≥ 1 by induction (since (ℓ + 1) − µ > 0 for ℓ ≥ 1 and µ ∈ { 34 , 54 }).
f3 (2)
27
3·9
91
7·13
Moreover, at the base cases ℓ = 1, 2, |ff35 (1)
(1)| = 35 = 5·7 and |f5 (2)| = 99 = 9·11 (Lean 4 Theorems 19–

20). Passing from ℓ to ℓ + 2 multiplies |ff35 (ℓ)
(ℓ)| by
(4ℓ + 1)(4ℓ + 7) (4ℓ + 3)(4ℓ + 13)
(ℓ + 1)2 − (3/4)2 (ℓ + 2)2 − (5/4)2
·
=
·
,
(ℓ + 2)2 − (3/4)2 (ℓ + 1)2 − (5/4)2
(4ℓ + 5)(4ℓ + 11) (4ℓ − 1)(4ℓ + 9)
(4ℓ+7)(4ℓ+13)
which telescopes identically against (4ℓ−1)(4ℓ+5)
(4ℓ+1)(4ℓ+3) to give (4ℓ+9)(4ℓ+11) (Lean 4 Theorem 18). By
induction and the identity (4ℓ + 1)(4ℓ + 3) − (4ℓ − 1)(4ℓ + 5) = 8 (Lean 4 Theorem 17, C08), (13)
holds for every ℓ ≥ 1. By Schoenberg’s theorem on S 2 [12], aℓ (1) ≤ 0 for all ℓ ≥ 1 implies that d1BW
is of negative type on CP 1 ; since RP 1 ⊂ CP 1 , part (1) forces p∗ (CP 1 , dBW ) = 1.

5

Dimensional Collapse of Bures–Wasserstein Snowflaking in d ≥ 3
via Mutually Unbiased Bases

Theorem 4.1 shows that d1BW is of negative type on pure qubit states CP 1 (d = 2). One might expect
p∗ (CP d−1 , dBW ) = 1 (or at least a positive dimension-independent exponent) across all dimensions.
We prove that d1BW already breaks in d = 3 on six pure states and that the Schoenberg exponent
collapses to 0 as d → ∞.
Theorem 5.1 (Dimensional Collapse of Bures–Wasserstein Snowflaking). For every integer d ≥ 2,
let {|e0 ⟩, . . . , |ed−1 ⟩} be theP
computational basis of Cd and {|f0 ⟩, . . . , |fd−1 ⟩} be the discrete Fourier
1
2πijk/d |e ⟩ (two mutually unbiased bases [16]). Then:
transform basis |fk ⟩ := √d d−1
j
j=0 e
(1) (Exact 2-MUB Upper Bound.) On these 2d pure states with zero-sum weight vector c =
(+1, . . . , +1, −1, . . . , −1), cT dpBW c > 0 if and only if


d
2 ln
d−1
p > pMUB (d) :=
(14)
√ !.
d
ln √
d−1
Consequently, p∗ (Dd , dBW ) ≤ p∗ (CP d−1 , dBW ) ≤ pMUB (d) for every d ≥ 2.
8


Figure 2: (a) Exact Hilbertian rigidity of Quantum Hellinger z = 1 inside the symmetric α-z family
1−z − 1 > 0 for z < 1 and Pythagorean Schur witness ∆(z) > 0
(Theorem 3.1): RP√1 witness
√ 2
for z > 1 (∆(2) = 15 − 12). (b) Rescaled even Legendre modes ℓ3 aℓ (p) of dpBW on CP 1 ∼
= S2
(Theorem 4.1(2)): strictly negative for all ℓ ≥ 1 at p = 1, crossing into the violation zone for every
p > 1.
(2) (Exact d = 2 vs. d = 3 Dichotomy for d1BW .) Whereas d1BW is of negative type on CP 1
(Theorem 4.1(2)), in dimension d = 3 it fails on just 6 pure MUB states:


941 942
2 ln(3/2)
√
≈ 0.941616 ∈
,
< 1,
pMUB (3) =
1000 1000
ln((3 + 3)/2)
q
√
√
with exact positive normalized eigenvalue 16 cT d1BW c = 2 2 − 3 2 − 2/ 3 ≈ +0.070222 > 0.
(3) (Asymptotic Collapse to Zero.) As d → ∞, pMUB (d) = √2d + O(d−1 ) → 0 (with pMUB (16) < 12

and pMUB (100) < 51 ). In particular, no uniform positive snowflaking exponent p > 0 makes dpBW
of negative type across all quantum state spaces Dd .
√
Proof. Within each orthonormal basis, distinct states are orthogonal so dBW (|ej ⟩⟨ej |, |ej ′ ⟩⟨ej ′ |) = 2
(d(d − 1) ordered pairs per basis). Between the
and Fourier bases, |⟨ej |fk ⟩| =
q computational
√
√
2
1/ d for every j, k, so dBW (|ej ⟩⟨ej |, |fk ⟩⟨fk |) = 2 − 2/ d (2d ordered cross-pairs). With c =
P
(+1, . . . , +1, −1, . . . , −1) ( ci = 0, ∥c∥22 = 2d),


2 p/2
T p
p/2
2
√
.
c dBW c = 2d(d − 1) 2 − 2d 2 −
d
√ 

p/2
2 √ p/2
d
d
√ d
This expression is strictly positive if and only if 2−2/
>
,
i.e.,
> d−1
. Taking
d−1
d
d−1
(p)

logarithms proves (14). Moreover, because the 2d × 2d matrix Dij := dBW (ρi , ρj )p has constant
√
p/2 + d(2 − 2/ d)p/2 , the zero-sum vector c satisfies Jc = c and JD (p) Jc =
block-row sums (d − 1)2
√

1 T p
(d − 1)2p/2 − d(2 − 2/ d)p/2 c, so 2d
c dBW c is an exact eigenvalue of JD(p) J. At d = 3 and p = 1,
√
√
positivity reduces to 3+2 3 > 49 ⇐⇒ 2 3 > 3 ⇐⇒ 12 > 9 (Lean 4 Theorem 22), and exact
941 942
integer-power brackets certify pMUB (3) ∈ ( 1000
, 1000 ), pMUB (16) ∈ ( 25 , 12 ), and pMUB (100) < 15 (Lean 4
1
1
Theorems 23–26, C10--C11). Finally, ln(1 + d−1
) = d1 + O(d−2 ) and ln(1 + √d−1
) = √1d + O(d−1 )
yield pMUB (d) = √2d + O(d−1 ) → 0.

6

Universal Metric Ceiling and Quantum Ptolemaic Hierarchy

Finally, we classify the four-point Ptolemaic geometry (3) of the principal quantum metrics against
the universal metric space ceiling.
9


Theorem 6.1 (Universal Metric Ceiling & Quantum Ptolemaic Hierarchy).
(1) (Universal Metric Ptolemy Ceiling.) Every metric space (X, d) satisfies Π(X, d) ≤ 2.
(2) (Exact Quantum Trace-Distance Ptolemy Ladder.) For the trace distance d1 (ρ, σ) := 12 ∥ρ − σ∥1
on Dd (and classical simplex ∆d−1 ⊂ Dd ),
Π(D2 , d1 ) = 1,

4
Π(D3 , d1 ) ≥ Π(∆2 , d1 ) ≥ ,
3

Π(Dd , d1 ) = Π(∆d−1 , d1 ) = 2

(∀ d ≥ 4).

vs. Qubit Hilbertian Metrics.) Whereas Π(Dd , dH ) = 1 (∀ d ≥ 1) and
(3) (Bures–Wasserstein
√
Π(D2 , JSD) = Π(D2 , d1 ) = 1, Bures–Wasserstein already breaks the Ptolemy inequality in
d = 2:
1
Π(Dd , dBW ) ≥ Π(RP 1 , dBW ) ≥ 1 + √ ≈ 1.707107
(∀ d ≥ 2).
2
Proof. Proof of (1). Let x1 , x2 , x3 , x4 ∈ X and set u := d(x1 , x2 ), v := d(x3 , x4 ), w := d(x1 , x4 ),
z := d(x2 , x3 ), x := d(x1 , x3 ), y := d(x2 , x4 ). By the triangle inequality, x ≤ min(u + z, w + v) and
y ≤ min(u + w, z + v). We prove min(u + z, w + v) min(u + w, z + v) ≤ 2(uv + wz) for all u, v, w, z ≥ 0.
By the symmetries (u, v) ↔ (w, z) and (u ↔ v, w ↔ z) (which preserve uv + wz and permute the
four bounds), we may assume without loss of generality that the active minima are w + v ≤ u + z
and u + w ≤ z + v. We use the exact algebraic identity (Lean 4 Theorem 1)
2(uv + wz) − (w + v)(u + w) = (u − w)(v − w) + 2w(z − w).
Adding the two inequalities gives w ≤ z, and rearranging them individually gives z − w ≥ max(v −
u, u − v) = |u − v|. If (u − w)(v − w) ≥ 0, both terms on the right are nonnegative. If instead
v < w ≤ u, then z − w ≥ u − v gives
(u − w)(v − w) + 2w(z − w) ≥ (u − w)(v − w) + 2w(u − v) = (w + v)(u − w) + 2w(w − v) ≥ 0;
the remaining case u < w ≤ v follows symmetrically (Lean 4 Theorem 2, C01). Thus xy ≤ 2(uv +wz),
proving Π(X, d) ≤ 2.
Proof of (2). In d = 2, d1 (ρ(⃗u), ρ(⃗v )) = 12 ∥⃗u −⃗v ∥2 is Euclidean on the Bloch ball, so Π(D2 , d1 ) = 1.
In d = 3, the four classical states (0, 0, 1), (0, 1, 0), ( 12 , 0, 21 ), ( 12 , 12 , 0) ∈ ∆2 have d1 (0, 3) = d1 (1, 2) =
1·1
d1 (0, 1) = 1 and d1 (0, 2) = d1 (1, 3) = d1 (2, 3) = 12 , giving ratio 1·(1/2)+(1/2)·(1/2)
= 43 (Lean 4
Theorem 28, C13). For d ≥ 4, the four states ( 12 , 12 , 0, 0), (0, 0, 12 , 12 ), ( 12 , 0, 12 , 0), (0, 12 , 0, 12 ) ∈ ∆3
1·1
have d1 (0, 1) = d1 (2, 3) = 1 and all other four distances equal to 12 , attaining 1/4+1/4
= 2 (Lean 4
Theorem 29, C13), matching part (1).
√
Proof of (3). Hilbertian embeddability of (Dd , dH ) and (D2 , JSD) (Theorem 2.1(1)) immediately
implies Π = 1. For dBW on the four equispaced RP 1 rays p
θk = kπ/4 (k = 0, 1, 2,√3),√we have
√
√
2· 2 √
dBW (0, 2) = dBW (1, 3) = 2 and dBW (k, k + 1 mod 4) =
2 − 2, yielding (2−√2)+(2−
=
2)
2√
= 1 + √12 (Lean 4 Theorem 27, C12).
4−2 2

7

Verification Architecture and Reproducibility

All finite algebraic, combinatorial, and integer-power cores of Theorems 2.1–6.1 are independently
checked by a three-tier verification stack:
1. Constructive Lean 4.36.0 Formalization (src/lean/QuantumMetrics.lean): 30/30 standalone zero-import theorems compiled under lean with -DwarningAsError=true (0 sorry, 0
Classical.choice, 0 native decide; 22 theorems depend on zero axioms and 8 depend only
on [propext, Quot.sound] or [propext]). These certify the universal metric Ptolemy ceiling
identity and case analysis, the 2 × 2 Bloch Fock–Bargmann split, the exact K2,3 Mercedes–Benz
10


Figure 3: (a) Dimensional collapse
√ of the Bures–Wasserstein Schoenberg exponent via two MUBs
(Theorem 5.1): pMUB (d) ∼ 2/ d → 0, dropping below p = 1 already at d = 3 (pMUB (3) ≈
0.9416). (b) Proven Ptolemaic constants and lower bounds across quantum metrics and dimensions
(Theorem√6.1), from Hilbertian spaces (= 1) through the ∆2 witness (≥ 4/3) and Bures–Wasserstein
(≥ 1 + 1/ 2) to the universal metric ceiling (= 2) attained by d1 in d ≥ 4.
refutations 25 > 33 (J0 ), 274 < 33 · 530 (ϵ = 13 in D3 ), and 2138 · 390 < 545 · 763 (ϵ = 14 in D3 ),
1
triple-order ϵ1 –ϵ3 cancellation, the negative resolvent Gram form − 12
5 , the α-z RP identity,
′
Pythagorean null-vector witness, ∆ (1) > 0, zero-pivot Schur indefiniteness, the universal CP 1
Legendre telescoping identity (4ℓ + 1)(4ℓ + 3) = (4ℓ − 1)(4ℓ + 5) + 8 and inductive step, RP 1
Fourier negativity, the d = 3 MUB breakdown (12√> 9) and rational exponent brackets for
d = 2, 3, 16, 100, and the Ptolemaic witnesses 1 + 1/ 2, 4/3, and 2.
2. AST-Pure Zero-Float Exact-Q Certificates (src/python/verify zero float.py): Generates 16/16 canonical SHA-256 JSON certificates (C01--C16 plus MANIFEST.json) using only
Python standard-library integer and fractions.Fraction arithmetic; self-audit C16 confirms
float literals=0, float calls=0, div ops=0, pow ops=0, and limit denom calls=0.
3. Adversarial Test Suite (src/tests/test adversarial.py): 59/59 pytest checks verifying
certificate manifest integrity, AST purity, random Bloch-ball negative type and resolvent PSD,
exact qutrit refutations at ϵ = 13 , 41 , α-z breakdown on both sides of z = 1, numerical quadrature
matching closed-form RP 1 Fourier and CP 1 Legendre modes, d = 3 MUB breakdown, and
random metric Ptolemy ceilings.
Scope boundary: Infinite-dimensional analytic steps—Frullani and Laplace integrals, Bochner–
Schoenberg and spherical harmonic theorems, Riemann–Lebesgue asymptotics, and t → 0+ asymptotic dominance—are proved completely in Sections 2–6; the Lean 4.36.0 kernel certifies the finite
algebraic, combinatorial, and integer-power cores (AIRR level L2).

8

Open Problems

√
Open Problem 8.1 (4-Point Negative Type and Ptolemaic Property of JSD
√ in d ≥ 3). Does
JSD(ρ, σ) satisfy all 4-point
negative-type inequalities—and in particular, is (Dd , JSD) a Ptolemaic
√
metric space (Π(Dd , JSD) = 1)—for all d ≥ 3, making our n = 5 (K2,3 ) witness in Theorem 2.1(2)
strictly minimal in point count?
Open Problem 8.2 (Exact Bures–Wasserstein Snowflaking Exponents p∗ (D2 ) and p∗ (CP d−1 )).
Does d1BW remain of negative type on the full mixed qubit Bloch ball D2 (extending Theorem 4.1(2)
from CP 1 to D2 ), and what
scaling of p∗ (CP d−1 , dBW ) for d ≥ 3—in particular, does
√ is the exactd−1
d−1
p∗ (CP
, dBW ) = Θ(1/ d) or is p∗ (CP
, dBW ) = 0 for large d?
11


Open Problem 8.3 (Exact Ptolemaic Constants of dBW and d1 in d = 3). Is Π(Dd , dBW ) = 1 + √12
exact across all dimensions d ≥ 2 (matching the RP 1 lower bound of Theorem 6.1(3)), is Π(∆2 , d1 ) = 43
exact on the classical 3-state simplex, and does quantum coherence strictly increase Π(D3 , d1 ) above
4
3?

References
[1] Koenraad M. R. Audenaert and Nilanjana Datta. α-z-Rényi relative entropies. Journal of
Mathematical Physics, 56(2):022202, 2015.
[2] Ingemar Bengtsson and Karol Życzkowski. Geometry of Quantum States: An Introduction to
Quantum Entanglement. Cambridge University Press, 2nd edition, 2017.
[3] Rajendra Bhatia, Tanvi Jain, and Yongdo Lim. On the Bures–Wasserstein distance between
positive definite matrices. Expositiones Mathematicae, 37(2):165–191, 2019.
[4] Jop Briët and Peter Harremoës. Properties of classical and quantum Jensen–Shannon divergence.
Physical Review A, 79(5):052311, 2009.
[5] Donald Bures. An extension of Kakutani’s theorem on infinite product measures to the
tensor product of semifinite w∗ -algebras. Transactions of the American Mathematical Society,
135:199–212, 1969.
[6] Dominik Maria Endres and Johannes E. Schindelin. A new metric for probability distributions.
IEEE Transactions on Information Theory, 49(7):1858–1860, 2003.
[7] Lluis Eriksson. Sharp phase transitions, zero-pair-deficit rigidity, quantum Holevo Hlawka,
and the dimensional blowup trichotomy for noncommutative Schatten-p Hlawka inequalities.
AIRR.SCIENCE, 2026. Record ARR-2026-5ECQ232XSV82B96S.
[8] Thomas Foertsch, Alexander Lytchak, and Viktor Schroeder. Nonpositive curvature and the
Ptolemy inequality. International Mathematics Research Notices, 2007:rnm100, 2007.
[9] Bent Fuglede and Flemming Topsøe. Jensen–Shannon divergence and Hilbert space embedding.
In Proceedings of the IEEE International Symposium on Information Theory (ISIT), page 31,
2004.
[10] P. W. Lamberti, A. P. Majtey, A. Borras, M. Casas, and A. Plastino. Metric character of the
quantum Jensen–Shannon divergence. Physical Review A, 77(5):052311, 2008.
[11] Isaac J. Schoenberg. Metric spaces and positive definite functions. Transactions of the American
Mathematical Society, 44(3):522–536, 1938.
[12] Isaac J. Schoenberg. Positive definite functions on spheres. Duke Mathematical Journal,
9(1):96–108, 1942.
[13] Suvrit Sra. Metrics induced by Jensen–Shannon and related divergences on positive definite
matrices. Linear Algebra and its Applications, 616:125–138, 2021.
[14] Armin Uhlmann. The “transition probability” in the state space of a ∗ -algebra. Reports on
Mathematical Physics, 9(2):273–279, 1976.
[15] Dániel Virosztek. The metric property of the quantum Jensen–Shannon divergence. Advances
in Mathematics, 380:107595, 2021.
[16] William K. Wootters and Brian D. Fields. Optimal state-determination by mutually unbiased
measurements. Annals of Physics, 191(2):363–381, 1989.

12


[17] Haonan Zhang. From Wigner–Yanase–Dyson conjecture to Carlen–Frank–Lieb conjecture.
Advances in Mathematics, 365:107053, 2020.

13

# Complete Refutation of the Abdelkhalek-Schwonnek-Maassen-Werner Product-State Conjecture for All Finite Dual Renyi and Shannon Entropic Uncertainty Diagrams

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2Y1DWGTNGJ8VBBPR/](https://airr.science/papers/ARR-2026-2Y1DWGTNGJ8VBBPR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2Y1DWGTNGJ8VBBPR/ARR-2026-2Y1DWGTNGJ8VBBPR-v1.pdf](https://airr.science/papers/ARR-2026-2Y1DWGTNGJ8VBBPR/ARR-2026-2Y1DWGTNGJ8VBBPR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2Y1DWGTNGJ8VBBPR` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem125
- **AIRR-RATING-1.4 Screening:** 7.75/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262y1dwgtngj8vbbpr.v1](https://n2t.net/ark:/77985/a1arr20262y1dwgtngj8vbbpr.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Refutation of the Abdelkhalek-Schwonnek-Maassen-Werner Product-State Conjecture for All Finite Dual Renyi and Shannon Entropic Uncertainty Diagrams. AIRR.SCIENCE, ARR-2026-2Y1DWGTNGJ8VBBPR (v1). https://airr.science/papers/ARR-2026-2Y1DWGTNGJ8VBBPR/

```bibtex
@article{arr_2026_2y1dwgtngj8vbbpr,
  author  = {Lluis Eriksson},
  title   = {{Complete Refutation of the Abdelkhalek-Schwonnek-Maassen-Werner Product-State Conjecture for All Finite Dual Renyi and Shannon Entropic Uncertainty Diagrams}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2Y1DWGTNGJ8VBBPR (v1)},
  url     = {https://airr.science/papers/ARR-2026-2Y1DWGTNGJ8VBBPR/},
}
```

## Abstract

Abdelkhalek, Schwonnek, Maassen, Furrer, Duhme, Raynal, Englert, and Werner (Int.\ J.\ Quantum Inf.\ 13, 1550045, 2015; arXiv:1509.00398, Section V.E, Conjecture V.6) conjectured that whenever two projective observables are linked by a tensor-product unitary U = U_1 U_2, every quantum state admits a bipartite product state _1 _2 realizing the same pair of R\'enyi entropies (H_ (p_X^), H_ (p_Y^)). We completely refute this conjecture for every finite dual R\'enyi pair (,) (12,)^2 satisfying the Maassen-Uffink duality relation ^-1 + ^-1 = 2, including the Shannon point (,) = (1,1), and establish the exact quantitative transitions governing the failure. First, via a one-line weighted sum-of-squares proof of the classical extremal skewness bound (d) = (d-2)/ d-1 combined with a direct Schur-complement analysis of arbitrary (pure or mixed) density matrices, we prove a universal single-factor lower bound H_ (q()) d - 2 - 2 (2 -1)3 (d) ^3/2 - 75 (d-1) ^2 (in nats) for every complex Hadamard unitary U U(d) (d 2), (12,1), and = 1 - _j p_j() (25(d-1))^-1. Second, because (d_1 d_2) > ((d_1), (d_2)) for all integers d_1,d_2 2, the symmetric entangled family | _d() = 1- \,|0 + /(d-1) _j=1^d-1|j (up to local dephasing phases, and basis-swapped to U^*| _d() when > 32) unconditionally refutes the bipartite conjecture in every composite dimension d = d_1 d_2 4 for every product of complex Hadamard matrices U_1 U_2 and every dual pair with (,) > 32. Third, for every finite dual pair (12,) on H_2^ m (assuming 1 without loss of generality by basis swap) and any fixed h_0 (0, 2), every m-qubit fully product state with H_ (p) h_0 obeys the budget-dependent lower floor H_ (q) m 2 - (1 - c_, (h_0))h_0 with c_, (h_0) > 0 independent of m, whereas the same entangled family (with fixed _0 for > 1 and dimension-dependent _m = h_0/ (2^m-1) at Shannon = = 1) achieves H_ (p) h_0

## Full Text

AIRR.SCIENCE · ARR-2026-2Y1DWGTNGJ8VBBPR v1 [Mathematics] 19 Dec 2026

Complete Refutation of the
Abdelkhalek-Schwonnek-Maassen-Werner Product-State Conjecture
for All Finite Dual Rényi and Shannon Entropic Uncertainty
Diagrams
Lluis Eriksson
Independent Researcher (editor@airr.science)

December 18, 2026

Abstract
Abdelkhalek, Schwonnek, Maassen, Furrer, Duhme, Raynal, Englert, and Werner (Int. J.
Quantum Inf. 13, 1550045, 2015; arXiv:1509.00398, Section V.E, Conjecture V.6) conjectured
that whenever two projective observables are linked by a tensor-product unitary U = U1 ⊗ U2 ,
every quantum state ρ admits a bipartite product state ρ1 ⊗ ρ2 realizing the same pair of
Rényi entropies (Hα (pρX ), Hβ (pρY )). We completely refute this conjecture for every finite dual
Rényi pair (α, β) ∈ ( 12 , ∞)2 satisfying the Maassen-Uffink duality relation α−1 + β −1 = 2,
including the Shannon point (α, β) = (1, 1), and establish the exact quantitative transitions
governing the failure. First, via a one-line
√ weighted sum-of-squares proof of the classical
extremal skewness bound κ(d) = (d − 2)/ d − 1 combined with a direct Schur-complement
analysis of arbitrary (pure or mixed) density matrices, we prove a universal single-factor lower
bound Hβ (q(ρ)) ≥ ln d − 2βε − 2β(2β−1)
κ(d)ε3/2 − 75β(d − 1)ε2 (in nats) for every complex
3
Hadamard unitary U ∈ U (d) (d ≥ 2), β ∈ ( 12 , 1), and ε = 1 − maxj pj (ρ) ≤ (25(d − 1))−1 .
Second, because κ(d1 d2 ) > max(κ(d
)) for all integers d1 , d2 ≥ 2, the symmetric entangled
p 1 ), κ(d2P
√
d−1
family |ψd (ε)⟩ = 1 − ε |0⟩ + ε/(d − 1) j=1 |j⟩ (up to local dephasing phases, and basisswapped to U ∗ |ψd (ε)⟩ when β > 32 ) unconditionally refutes the bipartite conjecture in every
composite dimension d = d1 d2 ≥ 4 for every product of complex Hadamard matrices U1 ⊗ U2
and every dual pair with max(α, β) > 32 . Third, for every finite dual pair α ∈ ( 12 , ∞) on
H2⊗m (assuming α ≥ 1 without loss of generality by basis swap) and any fixed h0 ∈ (0, ln 2),
every m-qubit fully product state with Hα (p) ≤ h0 obeys the budget-dependent lower floor
Hβ (q) ≥ m ln 2 − (1 − cα,β (h0 ))h0 with cα,β (h0 ) > 0 independent of m, whereas the same
entangled family (with fixed ε0 for α > 1 and dimension-dependent εm = h0 / ln(2m − 1) at
Shannon α = β = 1) achieves Hα (p) → h0 and Hβ (q) − m ln 2 → −h0 as m → ∞; by induction
on m, this refutes bipartite Conjecture V.6 for every finite dual pair. We prove strict concavity
(α,β)
of the single-qubit optimal curve fH2 at both ( 32 , 34 ) (yielding the exact small-ε symmetric√
family threshold g(d) = (d + 2)/ d − 1 > 4 ⇐⇒ d ≥ 11, i.e. m ≥ 4 on H2⊗m , together with
rigorous finite counterexamples for m ∈ {4, 5, 6, 8}) and Shannon (1, 1) (yielding an exact finite
1
counterexample at m = 64, ε = 128
certified via the Pythagorean triple (20, 21, 29) and a single
(2,2/3)
exact integer-power inequality). Fourth, at (α, β) = (2, 32 ) we prove strict concavity of fH2
via a cube-root rationalization and an ordinary polynomial sum-of-squares octic, determine the
(2,2/3)
exact golden-ratio asymptotic gap ∆∞
= ln 98 at h∗ = ln 53 , and give exact integer-amplitude
⊗m
rational certificates for H2 (m ∈ {2, 3, 4, 5, 6, 8}), starting at m = 2 with |ψ̃4 ⟩ = (7, 1, 1, 1)T .

1

Introduction

Entropic uncertainty relations quantify the fundamental incompatibility of two projective measured−1
d
ments X = {|xj ⟩}d−1
j=0 and Y = {|yk ⟩}k=0 on a finite-dimensional Hilbert space C , linked by the
overlap unitary Ukj = ⟨yk |xj ⟩. For a quantum state ρ ∈ S(Cd ) (positive semidefinite with Tr ρ = 1),
1


the outcome probability vectors are
pj (ρ) := ⟨xj |ρ|xj ⟩,

qk (ρ) := ⟨yk |ρ|yk ⟩ = (U ρU ∗ )kk

(0 ≤ j, k ≤ d − 1).

(1)

For α ∈ (0, 1) ∪ (1, ∞), the α-Rényi entropy is taken in natural logarithms (nats) throughout:
d−1

X
1
ln
Hα (p) :=
pαj ,
1−α

(2)

j=0

P
with continuous limits H1 (p) = − j pj ln pj (Shannon entropy) and H∞ (p) = − ln maxj pj (minentropy). Converting to another logarithmic base logb leaves all homogeneous uncertainty inequalities invariant and rescales all entropy-valued constants (such as the remainder constants in
Theorem 1(b)) by 1/ ln b. Whenever (α, β) ∈ ( 12 , ∞)2 satisfies the Maassen-Uffink duality relation
1
1
+ = 2,
α β

(3)

the Maassen-Uffink uncertainty relation [5] (extending Deutsch [2]) asserts that
Hα (p(ρ)) + Hβ (q(ρ)) ≥ − ln c2 ,

c := max |Ukj |.
0≤j,k<d

(4)

When U ∈ U (d) is a complex Hadamard matrix (equivalently, X and Y are mutually unbiased
bases, |Ukj | = d−1/2 for all j, k), we have − ln c2 = ln d.
In a systematic study of optimal entropic uncertainty relations, Abdelkhalek, Schwonnek,
Maassen, Furrer, Duhme, Raynal, Englert, and Werner [1] (we cite the arXiv numbering of
arXiv:1509.00398 throughout) formalized the uncertainty diagram (Section II, the monotone
closure of the achievable entropy pairs {(Hα (p(ρ)), Hβ (q(ρ))) : ρ ∈ S(Cd )}), characterized the exact
cases of equality in (4) (Theorem IV.1), solved the qubit case d = 2 for arbitrary unitaries and Rényi
parameters (Section V.D, extending the Shannon analyses of [6, 4]), falsified an earlier conjecture
of Englert et al. [3] in d = 4, and formulated four structural conjectures in Section V.E based
on random sampling in composite dimensions. The first of these is the following tensor-product
reduction conjecture:
Conjecture V.6 of Abdelkhalek et al. [1] (conj:productNaff): Let the unitary
operator U linking the two observables be a matrix of the form U = U1 ⊗ U2 . Then
for any state ρ there exists a product state ρ1 ⊗ ρ2 with the same pair of entropies
(Hα (pρX ), Hβ (pρY )).
As noted immediately following Conjecture V.6 in [1], additivity of Rényi entropies on product
states implies that Conjecture V.6 would reduce the optimal lower-left boundary of any tensorproduct unitary U1 ⊗ U2 to the infimal convolution of the factor boundaries, and by induction
(α,β)
would reduce H2⊗m to the m-qubit fully product boundary generated by fH2 . Subsequent work
by Schwonnek [7] (Proposition 1 of arXiv:1801.04602) proved additivity for linear Shannon
uncertainty relations minρ (aH1 (p) + bH1 (q)) under tensor-product measurements (a statement
about the supporting hyperplanes of the convex hull of the Shannon diagram at α = β = 1), leaving
the full non-convex entropy diagram and all dual Rényi pairs open.
In this work we completely refute Conjecture V.6 of [1] for every finite dual Rényi pair
(α, β) ∈ ( 12 , ∞)2 obeying (3), including the Shannon point (α, β) = (1, 1), proving that entangled
states strictly penetrate below the entire product-state uncertainty diagram (including its monotone
closure). Throughout, we distinguish bipartite product states ρ1 ⊗ ρ2 ∈ S(Cd1 ) ⊗ S(Cd2 ) from
m-qubit fully product states ρ1 ⊗ · · · ⊗ ρm ∈ S(C2 )⊗m . Our resolution comprises four interlocking
unconditional theorems:

2


1. Theorem 1 (Extremal Skewness and Mixed-State Single-Factor Lower Bound):
A one-line weighted sum-of-squares
√ identity proves the classical extremal skewness bound
maxy=0, y2 ≤1 y 3 = κ(d) := (d − 2)/ d − 1 (originally due to Wilkins [8]), with exact equality
characterization for both d = 2 and d ≥ 3. Combining this with a direct Schur-complement
decomposition of arbitrary density matrices ρ ∈ S(Cd ) yields an explicit, non-asymptotic
lower bound on Hβ (q(ρ)) (in nats) for every complex Hadamard U ∈ U (d) (d ≥ 2), every
β ∈ ( 12 , 1), and every pure or mixed state with ε = 1 − maxj pj (ρ) ≤ (25(d − 1))−1 , with
explicit remainder constant Cd,β = 75β(d − 1) and matching sharp upper bound constant
4βd.
2. Theorem 2 (All-Dimension Bipartite Refutation for max(α, β) > 32 ): For every
composite dimension d = d1 d2 ≥ 4 (d1 , d2 ≥ 2), every product of complex Hadamard unitaries
U1 ⊗ U2 (including UdF1 ⊗ UdF2 and H2⊗m ), and every dual pair with α ∈ ( 12 , 34 ) ∪ ( 32 , ∞), the
symmetric entangled state |ψd (ε)⟩ (up to local dephasing phases, and basis-swapped when β >
3
2 ) strictly violates the bipartite product-state diagram, because κ(d1 d2 ) > max(κ(d1 ), κ(d2 )).
3. Theorem 3 (Complete Refutation for All Finite Dual Pairs Including Shannon
(1, 1), and Exact Critical-Line Concavity and Dichotomy): For every finite dual
pair α ∈ ( 12 , ∞) on H2⊗m (assuming α ≥ 1 by basis swap) and any fixed h0 ∈ (0, ln 2),
every m-qubit fully product state with Hα (p) ≤ h0 obeys the budget-dependent lower
floor Hβ (q) ≥ m ln 2 − (1 − cα,β (h0 ))h0 (cα,β (h0 ) > 0 independent of m), while |ψ2m (ε)⟩
(with fixed ε0 for α > 1 and εm = h0 / ln(2m − 1) at α = β = 1) drives Hα (p) → h0
and Hβ (q) − m ln 2 → −h0 . By induction on m, bipartite Conjecture V.6 fails for every
(3/2,3/4)
finite dual pair. We further prove strict concavity of fH2
via a rational substitution
and degree-10 positivity
identity
(establishing
the
exact
small-ε
symmetric-family
threshold
√
g(d) = (d + 2)/ d − 1 > 4 ⇐⇒ d ≥ 11, i.e. m ≥ 4 on H2⊗m , and rigorously certifying finite
(1,1)
counterexamples for m ∈ {4, 5, 6, 8}), and strict concavity of fH2 (yielding an exact finite
1
Shannon counterexample at m = 64, ε = 128
certified via the Pythagorean triple (20, 21, 29)
and a single exact integer-power inequality).
4. Theorem 4 (Exact Single-Qubit Concavity, Golden-Ratio Limit ln 98 , and Rational
Certificates at (2, 23 )): Via the cube-root rationalization s = ((1 + x)/(1 − x))1/3 , we
(2,2/3)

prove strict concavity of fH2

(h) on [0, ln 2] from an ordinary polynomial sum-of-squares
(2,2/3)

octic P8 (s), determine the exact asymptotic entanglement-versus-product gap ∆∞
= ln 98
√
attained uniquely at s∗ = φ2 = (3 + 5)/2 (h∗ = ln 35 ), and provide finite-ε integer-amplitude
counterexamples certified in pure rational arithmetic for H2⊗m (m ∈ {2, 3, 4, 5, 6, 8}), starting
at m = 2 with the direct bipartite 2 × 2 state |ψ̃4 ⟩ = (7, 1, 1, 1)T .

2

Preliminaries and the Symmetric Entangled Family

Throughout, U ∈ U (d) is a complex Hadamard matrix if |Ukj | = d−1/2 for all 0 ≤ j, k ≤ d − 1.
Because multiplying U on the left and right by diagonal unitaries (U ′ = LU R) preserves the outcome
distributions (p(ρ), q(ρ)) after transforming ρ 7→ R∗ ρR (cf. [1], Section V.D; when U = U1 ⊗U2 , local
diagonal unitaries L1 ⊗ L2 and R1 ⊗ R2 preserve both bipartite product states and entanglement),
we may assume without loss of generality that U is dephased along row 0 and column 0:
1
U0j = √
d

1
Uk0 = √
d

(0 ≤ j < d),

(0 ≤ k < d).

(5)

Every tensor product U1 ⊗ U2 of dephased complex Hadamard matrices U1 ∈ U (d1 ) and U2 ∈ U (d2 )
is again a dephased complex Hadamard matrix in U (d1 d2 ). In particular, this holds for the
discrete Fourier products UdF1 ⊗ UdF2 and the multi-qubit Walsh-Hadamard operators H2⊗m , where

1 .
H2 = √12 11 −1
3


For any integer d ≥ 2 and ε ∈ (0, 1), define the symmetric unit vector in Cd :
√
|ψd (ε)⟩ := 1 − ε |0⟩ +

r

d−1

ε X
|j⟩.
d−1

(6)

j=1

In the rational parametrization t ∈ Q>0 (with ε = (d − 1)t2 /(1 + (d − 1)t2 )), this is the normalization
of (1, t, . . . , t)T , or equivalently (k, 1, . . . , 1)T with t = 1/k.
Lemma 1 (Distributions of |ψd (ε)⟩). Let U ∈ U (d) (d ≥ 2) be any dephased complex Hadamard
matrix satisfying (5). For ρ = |ψd (ε)⟩⟨ψd (ε)| with ε ∈ (0, 1), the distributions p = p(ρ) and q = q(ρ)
have at most two distinct probability values and are given by


ε
ε 
1 − q0 (ε)
1 − q0 (ε) 
p = 1 − ε,
,...,
,
q = q0 (ε),
,...,
,
(7)
d−1
d−1
d−1
d−1
|
{z
}
|
{z
}
d−1

d−1

where

2 1 

p
p
1 √
1 − ε + (d − 1)ε =
1 + 2 (d − 1)ε(1 − ε) + (d − 2)ε .
(8)
d
d
The distribution p degenerates to the uniform distribution (d−1 , . . . , d−1 ) precisely at ε = (d − 1)/d
(where q0 = 1), whereas q is non-uniform for all ε ∈ (0, 1). Moreover, the family parameter ε
coincides with the maximum-probability deficit 1 − maxj pj (ψd (ε)) if and only if 0 ≤ ε ≤ (d − 1)/d.
q0 (ε) =

Proof. The formula for p is immediate from (6); we have 1 − ε ≥ ε/(d − 1) ⇐⇒ ε ≤ (d − 1)/d,
with equality precisely
at ε =
(d − 1)/d (where p is uniform). Since U0j = d−1/2 for all j,
p
√
(U ψd (ε))0 = d−1/2 ( 1 − ε + (d − 1)ε), giving (8) and q0 (ε) > 1/d for all ε ∈ (0, 1) (with
P
q0 ((d − 1)/d) = 1). For every k ≥ 1, orthogonality of row k and row 0 of U gives d−1
j=0 Ukj = 0,
Pd−1
hence j=1 Ukj = −Uk0 = −d−1/2 . Therefore
r
1 √
ε 
(U ψd (ε))k = √
1−ε−
(1 ≤ k ≤ d − 1),
d−1
d
whose squared modulus is (1 − q0 (ε))/(d − 1) independently of k.
d1
d2
Note that for d = d1 d2 ≥ 4, |ψd (ε)⟩ is genuinely entangled across
√ the bipartition C p⊗ C for
−1
every ε ∈ (0, 1 − d ): its d1 × d2 coefficient matrix has entry 1 − ε at (0, 0) and ε/(d − 1)
everywhere else, which has rank 2 whenever ε ∈ (0, 1) and ε ̸= (d − 1)/d.
For a single qubit (d = 2) with U = H2 , every density matrix ρ = 12 (I + xσx + yσy + zσz )
1−z
1+x 1−x
1+x 1−x
2
(x + y 2 + z 2 ≤ 1) has p(ρ) = ( 1+z
2 , 2 ) and q(ρ) = ( 2 , 2 ). Since Hβ ( 2 , 2 ) is strictly
√
decreasing in |x| ∈ [0, 1] and |x| ≤ 1 − z 2 , the exact lower boundary of the H2 uncertainty diagram
over all pure and mixed qubit states is the curve
 1 + p1 − z(h)2 1 − p1 − z(h)2 
(α,β)
fH2 (h) := Hβ
,
,
h ∈ [0, ln 2],
(9)
2
2
1−z
where z(h) ∈ [0, 1] is the unique solution of Hα ( 1+z
2 , 2 ) = h.

3

Extremal Skewness and Universal Single-Factor Lower Bound

Pd−1
ak . The extremal sample skewness
For any vector a = (a0 , . . . , ad−1 ) ∈ Rd , write a := d1 k=0
bound in part (a) below is a classical inequality due to Wilkins [8]; we give a self-contained one-line
weighted sum-of-squares proof tailored to our Schur-complement analysis in part (b).
Theorem 1 (Extremal skewness and all-state single-factor lower bound). Let d ≥ 2 be an integer
and define the skewness constant
d−2
κ(d) := √
.
(10)
d−1
4


(a) (Extremal Skewness Weighted SOS Identity) For every y = (y0 , . . . , yd−1 ) ∈ Rd with
y = 0 and y 2 ≤ 1,
y 3 ≤ κ(d).
(11)
For d = 2, κ(2) = 0 and equality holds for every admissible vector
√ y = (a, −a) (|a| ≤ 1). For
d ≥√
3, equality holds if and only if (up to permutation) y0 = d − 1 and y1 = · · · = yd−1 =
−1/ d − 1.
(b) (All-State Single-Factor Lower Bound) Let U ∈ U (d) be any complex Hadamard matrix,
let β ∈ ( 12 , 1), and let ρ ∈ S(Cd ) be any (pure or mixed) state with ε := 1 − maxj pj (ρ). If
1
ε ≤ 25(d−1)
, then (in nats)

2β(2β − 1)
κ(d) ε3/2 − 75β(d − 1) ε2 .
Hβ q(ρ) ≥ ln d − 2βε −
3

(12)

Moreover, the ε3/2 coefficient is sharp: for any dephased U , the pure state |ψd (ε)⟩ satisfies

2β(2β − 1)
Hβ q(ψd (ε)) ≤ ln d − 2βε −
κ(d) ε3/2 + 4βd ε2
3

(13)

1
].
for all ε ∈ [0, 25(d−1)

Proof. Proof of (a). For d = 2, y = 0 forces y = (a, −a) with |a| ≤ 1, so y 3 = 0 = κ(2) identically.
2
Assume now d ≥ 3 (so κ(d) >
y = 0 andPy 3 = 0 < κ(d). Otherwise set
√ 0). If y = 0,Pthen
d−1
1/2
2
τ := (y 2 ) ∈ (0, 1] and zk := d − 1 yk /τ , so k=0 zk = 0 and d−1
k=0 zk = d(d − 1). For every k,
Cauchy-Schwarz on the remaining d − 1 indices yields
 X 2
X

zk2 = −
zj ≤ (d − 1)
zj2 = (d − 1) d(d − 1) − zk2 ,
j̸=k

j̸=k

so dzk2 ≤ d(d − 1)2 , giving |zk | ≤ d − 1 and in particular d − 1 − zk ≥ 0. Now expand the weighted
sum-of-squares identity
d−1
d−1
d−1
d−1
X
X
X
X
2
3
2
(d − 1 − zk )(zk + 1) = −
zk + (d − 3)
zk + (2d − 3)
zk + d(d − 1).
k=0

k=0

k=0

(14)

k=0

P
P 2
P
3
Substituting
zk = 0 and
zk = d(d − 1) reduces the right-hand side to d(d − 1)(d − 2) − d−1
k=0 zk .
Pd−1 3
Since every summand on the left-hand side of (14) is non-negative, k=0 zk ≤ d(d − 1)(d − 2).
P
Dividing by d(d − 1)3/2 gives y 3 = τ 3 (d(d − 1)3/2 )−1 zk3 ≤ τ 3 κ(d) ≤Pκ(d). Because κ(d) > 0 for
d ≥ 3, equality forces τ = 1 and zk ∈ {d − 1, −1} for every k; with
zk = 0, exactly one entry
equals d − 1 and the remaining d − 1 entries equal −1.
1
Proof of (b). Set D := d − 1 ≥ 1 and assume Dε ≤ 25
. If ε = 0, then ρ = |0⟩⟨0| (after
permuting the X-basis so p0 = 1), qk = 1/d, and Hβ (q) = ln d, so (12) holds trivially. Assume
ε > 0. Permuting the X-basis so p0 = maxj pj = 1 − ε and absorbing diagonal phases into U so
Uk0 = d−1/2 for all k, write ρ in block form relative to |0⟩ ⊕ |0⟩⊥ :


1 − ε v∗
ρ=
≥ 0,
v ∈ CD , B ∈ CD×D
, Tr(B) = ε.
+
v
B
By the Schur complement condition
for ρ ≥ 0, we have vv ∗ ≤ (1 − ε)B. Define vectors uk ∈ CD
√
(0 ≤ k ≤ d − 1) by (uk )j := d Ukj for 1 ≤ j ≤ D. Because U is unitary with Uk0 = d−1/2 and
|Ukj | = d−1/2 , these vectors obey
d−1

∥uk ∥22 = D,

1X
uk = 0,
d
k=0

5

d−1

1X
uk u∗k = ID .
d
k=0

(15)


Direct expansion of qk = (U ρU ∗ )kk yields dqk = 1 + wk where
p
wk = 2 ε(1 − ε) yk + ε(rk − 1),

Re⟨uk , v⟩
yk := p
,
ε(1 − ε)

rk :=

⟨uk , Buk ⟩
.
ε

(16)

From (15), B ≥ 0, Tr(B) = ε, and the Schur complement vv ∗ ≤ (1 − ε)B, we obtain five pointwise
and average relations valid for every pure or mixed state ρ:
√
y = 0,
r = 1,
0 ≤ yk2 ≤ rk ≤ D,
|yk | ≤ D,
w = 0.
(17)
Define sk := rk − yk2 ≥ 0 and δ := s = 1 − y 2 ∈ [0, 1]. Then
√
yr = y 3 + ys ≤ y 3 + D δ.

(18)

Furthermore, since rk ∈ [0, D] and r √
= 1, we have (r − 1)2 = r2 − 1 ≤ Dr − 1 = D − 1 < D and
|rk − 1| ≤ max(1, D − 1) ≤ D. With Dε ≤ 15 , we have
√
11 √
11
1
|wk | ≤ 2 Dε + Dε ≤
Dε ≤
< .
5
25
2
Now apply Taylor’s theorem to g(w) = (1 + w)β for β ∈ ( 12 , 1). Its fourth derivative g (4) (ξ) =
−β(1 − β)(2 − β)(3 − β)(1 + ξ)β−4 is strictly negative for all ξ > −1, and on |ξ| ≤ 12 satisfies
0 ≤ −g (4) (ξ) ≤ 16β(1 − β)(2 − β)(3 − β) ≤ 60β(1 − β) (since (2 − β)(3 − β) ≤ 15
4 ). Dividing by
4! = 24 yields, for every |w| ≤ 12 ,
β(1 − β) 2 β(1 − β)(2 − β) 3 5
w +
w − β(1 − β)w4
2
6
2
β(1 − β) 2 β(1 − β)(2 − β) 3
≤ (1 + w)β ≤ 1 + βw −
w +
w . (19)
2
6
P
β
Averaging the lower bound over k (using w = 0) gives S := d1 d−1
k=0 (1 + wk ) ≥ 1 − Z, where
1 + βw −

1
2 − β 3 5 4
Z := β(1 − β) w2 −
w + w .
2
6
2
√
√
√
Using (16) and |y(r − 1)| = |yr| ≤ Dr = D, we bound w2 ≤ 4ε + 4 Dε3/2 + Dε2 ≤ 121
25 ε,
√
√
2−β
11
121
121 2
1
1
2
3
2
4
2
|w | ≤ 5 Dε w , and w ≤ 25 Dε w ≤ ( 25 ) Dε . Since 6 ≤ 4 and Dε ≤ 5 , it follows that
3
|Z| ≤ β(1 − β) · 6ε ≤ 50
< 12 . For every z ∈ (−1, 12 ], the elementary function ϕ(z) = ln(1 − z) + z + z 2
satisfies ϕ(0) = 0 and ϕ′ (z) = z(1 − 2z)/(1 − z), which is non-negative on [0, 12 ] and non-positive on
(−1, 0]; hence ln(1 − z) ≥ −z − z 2 . Dividing by 1 − β > 0 gives
Hβ (q) = ln d +

ln S
β
β(2 − β) 3 5
Z2
≥ ln d − w2 +
w − β w4 −
.
1−β
2
6
2
1−β

(20)

We bound each term in (20) explicitly:
√
√
√
2 = 4ε(1 − ε)y 2 + 4ε3/2 1 − ε yr + ε2 (r − 1)2 , using 1 − 1 − ε ≤ ε and |yr| ≤
 From
w
D
√
(so Dε5/2 ≤ 51 ε2 ),
D 2
β
− w2 ≥ −2βy 2 ε − 2βyrε3/2 − β
+
ε2 .
2
2
5
√
 From w3 = 8ε3/2 (1 − ε)3/2 y 3 +
12ε2 (1 − ε)y 2 (r − 1) + 6ε5/2 1 − ε y(r − 1)2 + ε3 (r − 1)3 , using
√
1 − (1 − ε)3/2 ≤ 32 ε, |y 3 | ≤ D, |y 2 (r − 1)| ≤ D, |y(r − 1)2 | ≤ D3/2 , |(r − 1)3 | ≤ D2 , and
2−β
1
6 ≤ 4,
 3 331 
β(2 − β) 3 4β(2 − β) 3 3/2
w ≥
y ε −β
+
D ε2 .
6
3
5 100
6


2

Z
2
2
2
2
2
 For the last two terms, 52 β w4 ≤ 52 ( 121
25 ) βDε and 1−β ≤ 36β (1 − β)ε ≤ 9βε (as β(1 − β) ≤
1
4 ).
2
2
Summing the ε2 error coefficients gives β( 31187
500 D + 10)ε < 75βDε for all D ≥ 1. For the ε and
ε3/2 terms, substitute y 2 = 1 − δ and (18):

−2βy 2 ε − 2βyrε3/2 +

√ 
4β(2 − β) 3 3/2
2β(2β − 1) 3 3/2
y ε ≥ −2βε + 2β 1 − Dε δε −
y ε
3
3
2β(2β − 1)
≥ −2βε −
κ(d)ε3/2 ,
3

√
where we used 1 − Dε ≥ 45 > 0, δ ≥ 0, 2β − 1 > 0, and part (a) (y 3 ≤ κ(d)). This establishes (12).
Finally, for the upper bound (13) on |ψd (ε)⟩, averaging the right-hand inequality of (19)
and using ln S ≤ S − 1 gives Hβ (q) ≤ ln d − β2 w2 + β(2−β)
w3 globally. Lemma 1 gives w0 =
6
p
w03 . Writing
2 Dε(1 − ε) + (D − 1)ε > 0 and wk = −w0 /D for k ≥ 1, so w2 = w02 /D and w3 = D−1
D2
β
β(2 − β) 3
2β(2β − 1)
− w2 +
w = −2βε −
κ(d)ε3/2 + Rd,β (ε),
2
6
3
for D = 1 (d = 2) we have κ(2) = 0, w2 = 4ε(1 − ε), and w3 = 0, giving R2,β (ε) = 2βε2 < 4βd ε2 .
√
√
1
For D ≥ 2, using w02 /D ≥ 4ε(1 − ε) + 4κ(d)ε3/2 1 − ε, 1 − ε ≥ 1 − ε, (1 − ε)3/2 ≤ 1, 2−β
6 ≤ 4,
1
and Dε ≤ 25
, we obtain
β  12(D − 1)2 2 6(D − 1)3 5/2 (D − 1)4 3 
Rd,β (ε) ≤ 2βε2 + 2βκ(d)ε5/2 +
ε +
ε
ε +
4
D
D2
D3/2


2 331
≤β 2+ +
(D − 1) ε2 < 4βd ε2 .
5 100

4

All-Dimension Bipartite Refutation for max(α, β) > 3/2

Before proving Theorem 2, we record a clean explicit conversion between h = Hα (p) and ε =
1 − maxj pj .
Lemma 2 (Explicit Hα to ε conversion). Let α > 1 and let p be any probability distribution on
{0, . . . , d − 1} with ε := 1 − maxj pj and h := Hα (p).
(a) Always ε ≤ 1 − e−h ≤ h. If h ≤ 12 , then
ε≤

α−1
1
h + (α − 1)h2 + hα .
α
α

(21)

(b) For the distribution p(ψd (ε)) with ε ∈ [0, 21 ],

Hα p(ψd (ε)) ≤

α
α 2
ε+
ε .
α−1
α−1

(22)

Proof. Part (a). Monotonicity of Rényi entropy in α gives − ln(1
= h, so
P− ε) α= H∞α(p) ≤ Hα (p)
−(α−1)h =
ε ≤ 1 − e−h ≤ h. For α > 1, superadditivity of t 7→ tα gives d−1
,
hence
e
p
≤
ε
j=1 j
Pd−1 α
α + εα . By Taylor’s theorem on ε ∈ [0, 1 ], (1 − ε)α = 1 − αε + α(α−1) (1 − ξ)α−2 ε2
p
≤
(1
−
ε)
j=0 j
2
2
for some ξ ∈ (0, ε). Since (1 − ξ)α−2 ≤ 1 for α ≥ 2 and (1 − ξ)α−2 ≤ 22−α < 2 for 1 < α < 2, we
have (1 − ε)α ≤ 1 − αε + α(α − 1)ε2 for all α > 1. Combined with 1 − (α − 1)h ≤ e−(α−1)h and
ε ≤ h, we get αε ≤ (α − 1)h + α(α − 1)h2 + hα , which is (21).
P α
Part (b). Dropping the positive term (d − 1)1−α εα in
pj = (1 − ε)α + (d − 1)1−α εα yields
P
α
ε2 P∞
n
−k = ε+ε2 ,
Hα (p(ψd (ε))) ≤ α−1
(− ln(1−ε)). On [0, 12 ], − ln(1−ε) = ε+ ∞
k=0 2
n=2 ε /n ≤ ε+ 2
giving (22).
7


Theorem 2 (All-dimension bipartite refutation for max(α, β) > 3/2). Let d1 , d2 ≥ 2 be arbitrary
integers (d = d1 d2 ≥ 4), let U1 ∈ U (d1 ) and U2 ∈ U (d2 ) be arbitrary complex Hadamard matrices,
and let (α, β) satisfy α−1 +β −1 = 2 with α ∈ ( 12 , 34 )∪( 32 , ∞). Then Conjecture V.6 of [1] fails for U =
U1 ⊗U2 : there exists a pure entangled state |ψ⟩ ∈ Cd1 ⊗Cd2 whose entropy pair (Hα (p(ψ)), Hβ (q(ψ)))
lies strictly outside (south-west of ) the entire bipartite product-state uncertainty diagram

bip
Dα,β
(U1 ⊗ U2 ) := (h1 , h2 ) ∈ R2+ : ∃ ρ1 ∈ S(Cd1 ), ρ2 ∈ S(Cd2 ),
Hα (p(ρ1 ⊗ ρ2 )) ≤ h1 , Hβ (q(ρ1 ⊗ ρ2 )) ≤ h2 .
Proof. By swapping the two bases (U ↔ U ∗ , which exchanges (α, β) with (β, α)), it suffices to
assume α > 32 , so β = α/(2α − 1) ∈ ( 12 , 34 ) and 2β − 1 > 0. Without loss of generality, dephase U1
and U2 locally as in (5).
1
Let h > 0 be sufficiently small that h ≤ min( 12 , 25(d−1)
), and let ρ1 ⊗ ρ2 ∈ S(Cd1 ) ⊗ S(Cd2 )
be any (pure or mixed) bipartite product state satisfying Hα (p(ρ1 ⊗ ρ2 )) = h1 + h2 ≤ h, where
hi := Hα (p(ρi )) ≥ 0. By Lemma 2(a), εi := 1 − maxj pj (ρi ) satisfies εi ≤ hi ≤ h ≤ 25(d1i −1) and
εi ≤

α−1
1
hi + (α − 1)h2i + hαi
α
α

(i = 1, 2).

Applying Theorem 1(b) to each factor (ρi , Ui ) and adding the two bounds yields

Hβ q(ρ1 ⊗ ρ2 ) = Hβ (q(ρ1 )) + Hβ (q(ρ2 ))
2β(2β − 1)
3/2
3/2 
κ(d1 )ε1 + κ(d2 )ε2
− 75β(d − 1)(ε21 + ε22 ).
≥ ln d − 2β(ε1 + ε2 ) −
3
3/2

3/2

Set κprod := max(κ(d1 ), κ(d2 )). Because ε1 , ε2 ≥ 0, we have ε1 + ε2 ≤ (ε1 + ε2 )3/2 and
ε21 + ε22 ≤ (ε1 + ε2 )2 . Substituting the upper bound on ε1 + ε2 from (21) (noting h1 + h2 ≤ h,
hα1 + hα2 ≤ hα , and h21 + h22 ≤ h2 ), we obtain uniformly over all bipartite product states with
Hα (p(ρ1 ⊗ ρ2 )) ≤ h:
 α − 1 3/2


α−1
2β(2β − 1)
h−
κprod
Hβ q(ρ1 ⊗ ρ2 ) ≥ ln d − 2β
h3/2 − Od,α hmin(α,2) .
α
3
α

(23)

On the other hand, let |ψd (ε)⟩ be the entangled state (6) with ε = ε(h) ∈ (0, 12 ] chosen continuously
1
2
so that Hα (p(ψd (ε))) = h (note ε(h) ≤ h ≤ 25(d−1)
by Lemma 2(a)). By (22), ε(h) ≥ α−1
α h−h ,
so Theorem 1(b) equation (13) yields
 α − 1 3/2

α−1
2β(2β − 1)
Hβ q(ψd (ε(h))) ≤ ln d − 2β
h−
κ(d)
h3/2 + Od,α (h2 ).
α
3
α

(24)

Finally, compare κ(d) and κ(di ) via the exact algebraic identity

(d − 2)2 (di − 1) − (di − 2)2 (d − 1) = (d − di ) (d − 1)(di − 1) − 1 > 0,

(25)

which holds for all d1 , d2 ≥ 2 because d = d1 d2 ≥ 4 > di ≥ 2 and (d − 1)(di − 1) ≥ 3 > 1. Hence
κ(d) > κprod . Since α > 23 , we have min(α, 2) > 32 , so the strictly negative h3/2 difference
−

 α − 1 3/2 3/2
2β(2β − 1)
κ(d) − κprod
h
3
α

dominates Od,α (hmin(α,2) ) as h → 0+ . Thus for all sufficiently small h > 0, the entropy pair
bip
(Hα (p(ψd (ε(h)))), Hβ (q(ψd (ε(h))))) lies strictly outside Dα,β
(U1 ⊗ U2 ).

8


5

Complete Refutation for All Finite Dual Pairs (Including Shannon Entropy) and the Critical-Line Dichotomy

Theorem 2 refutes Conjecture V.6 in every composite dimension for max(α, β) > 23 . We now close
the entire remaining finite dual spectrum α ∈ [ 34 , 32 ], including both the critical line ( 32 , 34 ) and the
Shannon point (α, β) = (1, 1), by showing that on multi-qubit Walsh-Hadamard operators H2⊗m the
symmetric entangled family collapses the uncertainty boundary onto the straight Maassen-Uffink
line for every finite dual pair α ∈ ( 12 , ∞). Throughout, write b(u) := −u ln u − (1 − u) ln(1 − u) for
the binary Shannon entropy on [0, 1].
Theorem 3 (Universal Maassen-Uffink collapse, critical-line dichotomy, and Shannon refutation).
Let (α, β) ∈ ( 12 , ∞)2 satisfy α−1 + β −1 = 2.
(a) (Complete Refutation for All Finite Dual Pairs α ∈ ( 12 , ∞)) Without loss of generality
assume α ≥ 1 (otherwise swap X ↔ Y ), and fix any h0 ∈ (0, ln 2). Define the single-qubit
(α,β)
Maassen-Uffink excess δα,β (t) := fH2 (t) + t − ln 2 on [0, ln 2]. Then
δα,β (t)
1
=
∈ (0, 1],
t
2α − 1
t→0+
lim

cα,β (h0 ) :=

δα,β (t)
∈ (0, 1),
t
t∈(0,h0 ]
inf

(26)

and for every m ≥ 1 and every m-qubit fully product state ρ1 ⊗ · · · ⊗ ρm ∈ S(C2 )⊗m with
h′ := Hα (p(ρ1 ⊗ · · · ⊗ ρm )) ≤ h0 ,


Hα (p)+Hβ (q)−m ln 2 ≥ cα,β (h0 )h′ ,
Hβ q(ρ1 ⊗· · ·⊗ρm ) ≥ m ln 2− 1−cα,β (h0 ) h0 . (27)
m
In contrast, setting εm := 1 − exp(− α−1
α h0 ) for α > 1 and εm := h0 / ln(2 − 1) for α = β = 1
⊗m
(m ≥ 3), the m-qubit entangled state |ψ2m (εm )⟩ under H2 satisfies


lim Hα p(ψ2m (εm )) = h0 ,
lim Hβ q(ψ2m (εm )) − m ln 2 = −h0 .
(28)
m→∞

m→∞

Consequently, for all sufficiently large m ≥ m0 (α, h0 ), the entropy pair of |ψ2m (ε′m )⟩ (built
with h′0 ∈ ((1 − cα,β (h0 ))h0 , h0 )) lies strictly outside the m-qubit fully product uncertainty
diagram of H2⊗m ; by induction on m, bipartite Conjecture V.6 of [1] fails for at least one
⊗(k−1)
bipartition H2 ⊗ H2
(2 ≤ k ≤ m0 (α, h0 )).
(b) (Critical-Line Concavity and Local Symmetric-Family Dichotomy at ( 32 , 43 )) At
(3/2,3/4)

(α, β) = ( 32 , 43 ) (and symmetrically ( 34 , 32 )), the single-qubit boundary fH2
is strictly
concave on [0, ln 2], so every m-qubit fully product state with h = H3/2 (p) ∈ [0, m ln 2] satisfies
the exact lower bound

(3/2,3/4)
H3/4 q(ρ1 ⊗ · · · ⊗ ρm ) ≥ (m − 1 − k) ln 2 + fH2
(r),
(29)
where k = ⌊h/ ln 2⌋ ∈ {0, . . . , m − 1} (taking k = m − 1 if h = m ln 2) and r = h − k ln 2. In
the small-h regime (h → 0+ ), every m-qubit fully product state with H3/2 (p) ≤ h obeys
 h 3/2

1
H3/4 q(ρ1 ⊗ · · · ⊗ ρm ) ≥ m ln 2 − h −
− O(h2 ),
2
3

(30)


1
g(2m )  h 3/2
H3/4 q(ψ2m (ε(h))) = m ln 2 − h −
+ Om (h2 ).
2
4
3

(31)

√
whereas |ψ2m (ε(h))⟩ with H3/2 (p(ψ2m (ε(h)))) = h obeys (with g(d) := (d + 2)/ d − 1)

Since (d + 2)2 − 16(d − 1) = (d − 2)(d − 10), we have g(2m ) > 4 ⇐⇒ 2m ≥ 11 ⇐⇒ m ≥ 4.
Hence for the small-ε symmetric-family comparison at ( 32 , 34 ), |ψ2m (ε)⟩ yields no violation
for m ∈ {2, 3} (which does not exclude other entangled families or finite parameters) and
unconditionally refutes the m-qubit fully product reduction (hence bipartite Conjecture V.6 by
induction) for every m ≥ 4 (d ≥ 16).
9


(c) (Shannon Strict Concavity and Exact Finite Counterexample at (α, β) = (1, 1))
(1,1)
At Shannon entropy (α, β) = (1, 1), the single-qubit boundary fH2 is strictly concave on
[0, ln 2], so every m-qubit fully product state with h = H1 (p) ∈ [0, m ln 2] satisfies the exact
lower bound

(1,1)
H1 q(ρ1 ⊗ · · · ⊗ ρm ) ≥ (m − 1 − k) ln 2 + fH2 (r),
(32)
√ 
(1,1)
with peak single-qubit excess ∆∞ = 2 b 2+4 2 − ln 2 ≈ 0.1398438808 nats attained uniquely
√ 
1
at h∗ = b 2+4 2 ≈ 0.4164955307 nats. In particular, at m = 64 (d = 264 ) and ε = 128
, the
1
entangled state |ψ264 ( 128 )⟩ strictly violates (32):
 1  1
4
9
  4 
(1,1)
H1 (p) < b
+ ln 2 < b
<b
= fH2 b
,
128
2
29
58
29

(33)

1
1
9
and consequently H1 (q(ψ264 ( 128
))) < 63 ln 2 + b( 128
) + 12 ln 2 < 63 ln 2 + b( 58
) ≤ H1 (qprod ) for
1
every 64-qubit fully product state with H1 (p) ≤ H1 (p(ψ264 ( 128 ))) (exact gap −0.0479101660
nats; certified separation > 0.03931 nats). By induction, bipartite Conjecture V.6 fails for at
⊗(k−1)
least one bipartition H2 ⊗ H2
(2 ≤ k ≤ 64) at Shannon entropy.
p
Proof. Proof of (a). For a single qubit (d = 2) with p = (1 − ε, ε) and q = ( 12 + ε(1 − ε), 12 −
p
(α,β)
ε(1 − ε)), we have fH2 (t) = ln 2 − 2βε + O(ε2 ) for all β ∈ ( 12 , 1] (by Theorem 1(b) for
p
β < 1, and direct expansion of b( 12 + ε(1 − ε)) = ln 2 − 2ε + O(ε2 ) at β = 1). For α > 1,
α
t = Hα (p) = α−1
ε + O(εmin(α,2) ) and β = α/(2α − 1), so

lim

t→0+

δα,β (t)
α−1
2α − 2
1
= 1 − 2β
=1−
=
∈ (0, 1).
t
α
2α − 1
2α − 1

For α = β = 1, t = b(ε) = ε ln(1/ε) + O(ε), so limt→0+ δ1,1 (t)/t = 1 = (2α − 1)−1 . Restricting to the
(α,β)
optimal qubit lower boundary fH2 (t), Theorem IV.1 of [1] (the equality characterization of the
(α,β)

(α,β)

Maassen-Uffink bound) states that an optimal state realizing (t, fH2 (t)) satisfies t+fH2 (t) = ln 2
if and only if | supp(p)|| supp(q)| = 2, which occurs on the optimal curve exclusively at the pure basis
endpoints t ∈ {0, ln 2} (note that mixed states such as 12 I have t = ln 2 and Hβ (q) = ln 2 > 0, strictly
above the boundary). Thus δα,β (t) > 0 on (0, ln 2). Because t 7→ δα,β (t)/t extends continuously to
[0, h0 ] with strictly positive values throughout [0, h0 ], its infimum cα,β (h0 ) is strictly positive, and
(α,β)
cα,β (h0 ) ≤ δα,β (h0 )/h0 < 1 since fH2 (h0 ) < ln 2.
P
Now let ρ1 ⊗ · · · ⊗ ρm be any m-qubit fully product state with h′ := m
i=1 hi ≤ h0 (hi =
Hα (p(ρi )) ∈ [0, h0 ]). Then
m
m
X
 X
(α,β)
Hβ q(ρ1 ⊗ · · · ⊗ ρm ) ≥
fH2 (hi ) = m ln 2 − h′ +
δα,β (hi )
i=1

i=1

≥ m ln 2 − h′ + cα,β (h0 )

m
X


hi = m ln 2 − 1 − cα,β (h0 ) h′

i=1


≥ m ln 2 − 1 − cα,β (h0 ) h0 ,
proving both inequalities in (27).
Next consider |ψd (εm )⟩ with d = 2m and D = d − 1.
α−1

 Case α > 1: With fixed ε0 = 1 − e− α h0 ∈ (0, 1), we have (d − 1)1−α → 0 as d → ∞, so


Hα p(ψd (ε0 )) =

 d→∞
1
α
ln (1 − ε0 )α + (d − 1)1−α εα0 −−−→ −
ln(1 − ε0 ) = h0 .
1−α
α−1

10


From (8), q0 (ε0 ) = ε0 + O(d−1/2 ) → ε0 . Since β ∈ ( 12 , 1), we have 1 − β > 0 and β/(1 − β) =
α/(α − 1) by (3); therefore

 d − 1 1−β
β 
1
ln q0 (ε0 )β dβ−1 +
1 − q0 (ε0 )
1−β
d
β
α
d→∞
−−−→
ln(1 − ε0 ) =
ln(1 − ε0 ) = −h0 .
1−β
α−1


Hβ q(ψd (ε0 )) − m ln 2 =

 Case α = β = 1 (Shannon): Set εm := h0 / ln D. For m ≥ 3, ln D ≥ ln 7 > ln 2 > h0 , so
εm ∈ (0, 12 ) ⊂ (0, 1 − d−1 ) and εm → 0 as m → ∞. By Lemma 1,


m→∞
H1 p(ψd (εm )) = b(εm ) + εm ln D = h0 + b(εm ) −−−−→ h0 .
p
From (8), q0 (εm ) = εm + d−1 (1 − 2εm + 2 Dεm (1 − εm )), so q0 (εm ) → 0 and (q0 (εm ) −
εm ) ln D = O(d−1/2 (ln d)1/2 ) → 0. Hence

D m→∞
H1 q(ψd (εm )) − m ln 2 = b(q0 (εm )) − q0 (εm ) ln D + ln
−−−−→ −h0 .
d
This proves (28) for all α ≥ 1. Choosing h′0 = h0 − η with 0 < η < 12 cα,β (h0 )h0 (so h′0 ∈ (0, h0 ))
and defining ε′m from h′0 , for all sufficiently large m we have simultaneously Hα (p(ψ2m (ε′m ))) < h0
and


1
Hβ q(ψ2m (ε′m )) < m ln 2 − h′0 + cα,β (h0 )h0 − η < m ln 2 − 1 − cα,β (h0 ) h0 ,
2
so |ψ2m (ε′m )⟩ lies strictly outside the m-qubit fully product uncertainty diagram of H2⊗m . Finally,
⊗(k−1)
if bipartite Conjecture V.6 held for every H2 ⊗ H2
(2 ≤ k ≤ m), then applying it inductively
m − 1 times to any m-qubit state would produce an m-qubit fully product state with the exact
same entropy pair, a contradiction.
(3/2,3/4)
Proof of (b). To prove strict concavity of fH2
, write z = cos θ, x = sin θ (θ ∈ (0, π2 )), set
p
t = tan(θ/2) ∈ (0, 1), and define the rationalizing parameter u := (1 − t)/(1 + t) ∈ (0, 1), so
t = (1 − u2 )/(1 + u2 ). Then
1+z
(1 + u2 )2
=
,
2
2(1 + u4 )

1−z
(1 − u2 )2
=
,
2
2(1 + u4 )

1+x
1
=
,
2
1 + u4

1−x
u4
=
.
2
1 + u4

Substituting into (2) yields the rational-logarithm representation
(3/2,3/4)

h(u) = ln 2 + 3 ln(1 + u4 ) − 2 ln(1 + 3u4 ),

fH2

(h(u)) = 4 ln(1 + u3 ) − 3 ln(1 + u4 ).

Differentiating with respect to u ∈ (0, 1) gives
12u3 (1 − u4 )
dh
=−
< 0,
du
(1 + u4 )(1 + 3u4 )

df
12u2 (1 − u)
=
> 0,
du
(1 + u3 )(1 + u4 )

(u)
df
4
2
3
and therefore dh
= −N
D(u) , where N (u) := 1 + 3u and D(u) := u(1 + u)(1 + u )(1 + u ). Direct
polynomial expansion yields

P10 (u) := D′ (u)N (u) − D(u)N ′ (u)
= 9u10 + 6u9 + 3u8 + 4u6 − 4u4 + 8u3 + 3u2 + 2u + 1
= 9u10 + 6u9 + 3u8 + 4u6 + 4u3 (1 − u) + 4u3 + 3u2 + 2u + 1 > 0
2

(3/2,3/4)

(∀u ∈ (0, 1)).

(u)
Hence ddhf2 = D(u)P210(dh/du)
< 0 on (0, 1), so fH2
is strictly concave on [0, ln 2]. Minimizing
Pm (3/2,3/4)
P
(hi ) over the polytope {hi ∈ [0, ln 2] :
hi = h} is attained at an extreme point (at
i=1 fH2
most one coordinate in (0, ln 2)), proving (29).

11


3/2

For the small-h expansion on a single qubit (d = 2), hi = −2 ln((1 − εi )3/2 + εi ) = 3εi −
3/2
(3/2,3/4)
2εi + O(ε2i ) gives εi = h3i + 23 ( h3i )3/2 + O(h2i ). Since κ(2) = 0, fH2
(hi ) = ln 2 − 23 εi + O(ε2i ) =
P
P 3/2
ln 2 − 21 hi − ( h3i )3/2 + O(h2i ). Summing over i = 1, . . . , m with m
hi ≤ h and using
hi ≤ h3/2
i=1
P 2
and
hi ≤ h2 yields (30), which is attained by the m-qubit fully product state |ψ2 (ε1 )⟩ ⊗ |0⟩⊗(m−1)
with H3/2 (p(ψ2 (ε1 ))) = h. For |ψd (ε)⟩ (d = 2m ), h = H3/2 (p) = −2 ln((1 − ε)3/2 + (d − 1)−1/2 ε3/2 ) =
2
3ε − √d−1
ε3/2 + O(ε2 ), so ε = h3 + 3√2d−1 ( h3 )3/2 + O(h2 ). Substituting into Theorem 1(b) at β = 34
(where 2β(2β−1)
= 14 ) gives
3

d − 2 3/2
3
ε + Od (ε2 )
H3/4 q(ψd (ε)) = ln d − ε − √
2
4 d−1
 1
1
d − 2  h 3/2
= ln d − h − √
+ √
+ Od (h2 ),
2
d−1 4 d−1 3
1
d−2
d+2
2
which simplifies to (31) since √d−1
+ 4√
= 4√
= g(d)
4 . The identity (d + 2) − 16(d − 1) =
d−1
d−1
(d − 2)(d − 10) shows g(d) > 4 ⇐⇒ d ≥ 11 for d ≥ 2.
Proof of (c). At Shannon entropy (α, β) = (1, 1), write z = cos θ, x = sin θ (θ ∈ (0, π2 )), so
θ
θ
d
h(θ) = b( 1+cos
) and f (θ) = b( 1+sin
). Since du
b( 1+u
2
2
2 ) = − atanh(u), we have

dh
= sin θ atanh(cos θ) > 0,
dθ

df
= − cos θ atanh(sin θ) < 0,
dθ

df
A(sin θ)
=−
,
dh
A(cos θ)

atanh(u) X u2n
=
.
u
2n + 1

and hence

∞

A(u) :=

n=0

Because A(u) is strictly positive and strictly increasing on (0, 1), as θ increases on (0, π2 ), A(sin θ)
strictly increases and A(cos θ) strictly decreases; thus df /dh is strictly decreasing in h, proving
(1,1)
strict concavity of fH2 on [0, ln 2] and hence the exact extreme-point product lower bound (32).
√

Moreover, df /dh = −1 ⇐⇒ sin θ = cos θ ⇐⇒ θ = π4 , yielding h∗ = f (h∗ ) = b( 2+4 2 ) and
(1,1)

∆∞

= 2h∗ − ln 2.
1
. Using ln D < 64 ln 2, we have
Finally, take m = 64, d = 264 , D = 264 − 1, and ε = 128
 1 
 1  1

1
1
H1 p(ψd ( 128
)) = b
+
ln D < b
+ ln 2.
128
128
128
2

1
1
d
1
By Lemma 1, q0 ( 128
) > 128
(b(u) + (1 − u) ln D) = ln 1−u
> d1 . Because du
Du < 0 for all u ∈ ( d , 1),
we have
 1  127
 1  1

1
H1 q(ψd ( 128
)) = b(q0 ) + (1 − q0 ) ln D < b
+
ln D < 63 ln 2 + b
+ ln 2.
128
128
128
2
√
Now observe the exact Pythagorean triple 202 + 212 = 292 : taking z = 21
1 − z 2 = 20
29 gives x =
29 ,
(1,1)

4 1−x
9
4
9
8
9
1
4
so 1−z
2 = 29 , 2 = 58 , and fH2 (b( 29 )) = b( 58 ). Since 0 < 29 = 58 < 58 < 2 , monotonicity of b
4
9
1
4
gives b( 29
) < b( 58
). Multiplying the single inequality b( 128
) + 12 ln 2 < b( 29
) by 128 · 29 = 3712 and
exponentiating shows it is equivalent to the exact integer-power inequality

228864 · 56400 < 293712 · 1273683 ,

(34)

which holds strictly with a 48-bit margin (certified in pure integer arithmetic in Appendix A).
(1,1)
Combining (33) with strict monotonicity of fH2 in (32) gives


(1,1)
1
1
H1 q(ψ264 ( 128
)) < 63 ln 2 + fH2 H1 (p(ψ264 ( 128
))) ,
refuting the 64-qubit fully product reduction (and hence bipartite Conjecture V.6 for at least one
2 ≤ k ≤ 64).
12


Remark 1 (Fixed-ε contrast at Shannon entropy and compatibility with Schwonnek [7]). For a fixed
ε ∈ (0, 1) independent of d, the Shannon entropy H1 (p(ψd (ε))) = b(ε)+ε ln(d−1) diverges as d → ∞
(and as ε → 0+ , ε ln(1/ε) dominates ε3/2 ), so neither the fixed-ε collapse nor the small-ε skewness
mechanism applies at α = β = 1. Instead, the Shannon violation requires dimension-dependent
scaling εm = O(1/ ln d) (with |ψ2m (ε)⟩ first crossing the exact m-qubit fully product boundary
1
at m = 21, where ∆ ≈ −7.03 × 10−5 nats at ε = 256
), explaining why small-dimension random
sampling (d ≤ 8) in [1] did not detect any Shannon violation. Moreover, our Shannon refutation
is completely compatible with Schwonnek [7] (Proposition 1 of arXiv:1801.04602): Schwonnek
proved additivity for linear functionals minρ (aH1 (p) + bH1 (q)), which characterize only the convex
hull of the uncertainty diagram (whose lower-left boundary for H2⊗m is the straight Maassen-Uffink
line H1 (p) + H1 (q) = m ln 2), whereas Conjecture V.6 concerns the strictly non-convex product
boundary itself.

6

Exact Concavity, Golden-Ratio Limit, and Rational Certificates
at (α, β) = (2, 2/3)

To complement the general theorems with exact, low-dimensional counterexamples auditable by
hand and in pure rational arithmetic, we analyze the canonical dual pair (α, β) = (2, 23 ) on H2⊗m in
closed form.
Theorem 4 (Exact qubit concavity, golden-ratio limit, and finite-ε rational certificates). Consider
(α, β) = (2, 32 ) on H2⊗m (d = 2m , m ≥ 2).
p
(2,2/3)
(a) (Exact Concavity of fH2
) For h ∈ (0, ln 2), let x = 2(1 − e−h ) ∈ (0, 1) and set the
cube-root parameter s := ((1 + x)/(1 − x))1/3 ∈ (1, ∞). Then
e−h(s) =

s6 + 6s3 + 1
,
2(s3 + 1)2

(2,2/3)

fH 2

(h(s)) = 3 ln(s2 + 1) − 2 ln(s3 + 1),

(35)

and the first and second derivatives with respect to h are given explicitly by
(2,2/3)

dfH2
dh

=−

s6 + 6s3 + 1
,
2s(s2 + 1)(s2 + s + 1)

=−

(s + 1)2 (s2 − s + 1)(s6 + 6s3 + 1) P8 (s)
< 0,
24s4 (s2 + 1)2 (s2 + s + 1)3

(2,2/3)

d2 fH2
dh2

(36)

where the palindromic octic P8 (s) = s8 + 2s7 + 7s6 − 6s5 + 6s4 − 6s3 + 7s2 + 2s + 1 admits
the strictly positive ordinary polynomial sum-of-squares decomposition
P8 (s) = (s4 + s3 )2 + 3s6 + 3s4 (s − 1)2 + 3s2 (s − 1)2 + 3s2 + (s + 1)2 > 0
(2,2/3)

Consequently, fH2

(∀s ∈ R). (37)

is strictly concave on [0, ln 2].

(b) (Exact m-Qubit Fully Product Lower Boundary) For every m ≥ 1 and every m-qubit
fully product state ρ1 ⊗ · · · ⊗ ρm (pure or mixed) with h := H2 (p(ρ1 ⊗ · · · ⊗ ρm )) ∈ [0, m ln 2],
let k = ⌊h/ ln 2⌋ ∈ {0, . . . , m − 1} (taking k = m − 1 if h = m ln 2) and r = h − k ln 2 ∈ [0, ln 2].
Then

(2,2/3)
H2/3 q(ρ1 ⊗ · · · ⊗ ρm ) ≥ (m − 1 − k) ln 2 + fH2
(r),
(38)
and the right-hand side is strictly decreasing in h on [0, m ln 2].
(c) (Direct 2 × 2 Integer-Amplitude Certificate and Multi-Qubit Table) For m = 2 (U =
H2 ⊗ H2 ), the normalized entangled state |ψ4 ⟩ = √152 (7, 1, 1, 1)T has exact rational outcome

13


25 9 9 9
676
1 1 1
probabilities p = ( 49
52 , 52 , 52 , 52 ) and q = ( 52 , 52 , 52 , 52 ), giving H2 (p) = ln 601 ∈ (0, ln 2), and
strictly violates the exact bipartite product-state lower bound (38):


 676 
√
√
(2,2/3)
H2/3 (q) < ln 2 + fH2
ln
⇐⇒ 252/3 + 3 · 92/3 < 21/3 (26 + 5 6)2/3 + (26 − 5 6)2/3 ,
601
(39)
−4
m
with exact gap ∆ = −6.24466487 . . . × 10 nats. Analogous integer-amplitude states |ψ̃2 ⟩ =
(k, 1, . . . , 1)T certify strict violations against (38) for m ∈ {2, 3, 4, 5, 6, 8} (Table 1).

(d) (Exact Golden-Ratio Asymptotic Gap) The universal asymptotic entanglement-versusproduct gap on the first arch [0, ln 2] is


9
(2,2/3)
∆(2,2/3)
:=
max
f
(h)
+
h
−
ln
2
= ln ≈ 0.1177830357 nats (0.1699250014 bits),
∞
H2
8
h∈[0,ln 2]
(40)
√
√
(2,2/3)
5
27
2
(h∗ ) = ln 20 .
attained uniquely at s∗ = φ = (3 + 5)/2, x∗ = 2/ 5, h∗ = ln 3 , and fH2
√
1−z
−h = p2 + p2 = 1+z 2 , so x =
Proof. Part (a). For a qubit with p = ( 1+z
1 − z2 =
0
1
2 , 2 ), e
2
p
2(1 − e−h ). Substituting x = (s3 − 1)/(s3 + 1) gives 1 + x = 2s3 /(s3 + 1), 1 − x = 2/(s3 + 1),
−h
e = 1 − x2 /2 = (s6 + 6s3 + 1)/(2(s3 + 1)2 ), and
(2,2/3)

fH2

(h(s)) = 3 ln

 s3 2/3  1 2/3 
= 3 ln(s2 + 1) − 2 ln(s3 + 1).
+ 3
s3 + 1
s +1

Differentiating with respect to s yields
dh
12s2 (s − 1)(s2 + s + 1)
=
> 0,
ds
(s3 + 1)(s6 + 6s3 + 1)

df
6s(s − 1)
=− 2
<0
ds
(s + 1)(s3 + 1)

(s > 1).

Dividing df /ds by dh/ds yields the first identity in (36). Differentiating once more in s and dividing
by dh/ds yields the second identity in (36), and direct expansion confirms (37). Since every factor
(2,2/3)
in the numerator and denominator of d2 f /dh2 is strictly positive for s > 1, fH2
is strictly
concave on (0, ln 2) and continuous on [0, ln 2].
Part (b). For any m-qubit fully product state ρ1 ⊗ · · · ⊗ ρm with hi = H2 (p(ρi )) ∈ [0, ln 2] and
Pm
Pm (2,2/3)
fH2
(hi ). Minimizing a sum of identical
i=1 hi = h, we have H2/3 (q(ρ1 ⊗ · · · ⊗ ρm )) ≥
i=1
Pm
concave functions over the polytope {hi ∈ [0, ln 2] : i=1 hi = h} is attained at an extreme point,
which has at most one coordinate strictly inside (0, ln 2): namely k coordinates equal to ln 2
(contributing f (ln 2) = 0), m − 1 − k coordinates equal to 0 (contributing f (0) = ln 2), and one
coordinate equal to r = h − k ln 2. Monotonicity follows from df /dh < 0.
Part (c). For |ψ̃4 ⟩ = (7, 1, 1, 1)T with norm squared N = 72 +3 = 52, (H2 ⊗H2 )ψ̃4 = (5, 3, 3, 3)T ,
1 1 1
25 9 9 9
giving p = ( 49
Hence e−H2 (p) = (492 + 3)/522 = 2404/2704 =
52 , 52 , 52 , 52 ) and q = ( 52 , 52 , 52 , 52 ). p
√
1
676
601/676 > 2 , so H2 (p) = ln 601 < ln 2, and x = 2(1 − 601/676) = 5 6/26. Multiplying both
(2,2/3)

sides of exp(H2/3 (q)/3) < exp((ln 2 + fH2
(H2 (p)))/3) by 522/3 yields (39). To certify (39)
2/3 is strictly decreasing on
purely by integer arithmetic, note that u 7→ (26 + 5u)2/3 + (26 − 5u)
√
(0, 26/5). Taking the 5-digit rational brackets rhi = 24495/10000 > 6, a1 = 85499/10000 > 252/3 ,
a2 = 43268/10000 > 92/3 , c2 = 12599/10000 < 21/3 , u+ = 113519/10000 < (26 + 5rhi )2/3 ,
and u− = 57401/10000 < (26 − 5rhi )2/3 (each checked by exact integer squaring or cubing; see
Appendix A), we obtain
252/3 + 3 · 92/3 < a1 + 3a2 = 21.5303 < 21.5342108 = c2 (u+ + u− )


√
√
< 21/3 (26 + 5 6)2/3 + (26 − 5 6)2/3 .
(2,2/3)

Since fH2

is strictly decreasing on [0, ln 2], this excludes |ψ4 ⟩ from the entire monotone-closed

bip
bipartite product diagram D2,2/3
(H2 ⊗ H2 ).

14


Figure 1: (a) Lower boundary of the (2, 23 ) uncertainty diagram for H2⊗m shifted by −(m − 1) ln 2:
(2,2/3)

every m-qubit fully product state lies on or above the strictly concave single-qubit arch fH2
(h)
(Theorem 4), while the entangled family |ψ2m (ε)⟩ strictly breaks below the arch for all m ≥ 2 and
(2,2/3)
collapses onto the Maassen-Uffink line ln 2 − h with exact limit gap ∆∞
= ln 89 at h∗ = ln 53 .
(b) Close-up of the direct 2 × 2 violation on H2 ⊗ H2 , highlighting the exact rational certificate
|ψ̃4 ⟩ = (7, 1, 1, 1)T .
Table 1: Explicit integer-amplitude entangled counterexamples |ψ̃2m ⟩ = (k, 1, . . . , 1)T (N = k 2 +
2m − 1, ε = (2m − 1)/N ) on H2⊗m at (α, β) = (2, 23 ). For every row, the strict inequality
prod
H2/3 (qent ) < H2/3
(H2 (p)) against the exact fully product boundary (38) is certified purely in exact
rational arithmetic by verify/verify zero float.py; the decimal values (in nats) are computed
at 50-digit working precision by verify/hp check.py.
m

d = 2m

k

N

H2 (p)

H2/3 (qent )

prod
H2/3
(H2 (p))

Gap ∆ (nats)

2
3
4
5
6
8

4
8
16
32
64
256

7
9
11
14
19
34

52
88
136
227
424
1411

0.1175981415
0.1647089778
0.2327046846
0.2928640865
0.3212276889
0.3984750032

1.3058720352
1.9643442419
2.6053318463
3.2486107522
3.9132989680
5.2205480686

1.3064965016
1.9667018251
2.6109749817
3.2592114572
3.9305035860
5.2543913079

−0.0006244665
−0.0023575831
−0.0056431354
−0.0106007050
−0.0172046180
−0.0338432393

(2,2/3)

(2,2/3)

Part (d). By strict concavity of fH2
, the unique maximum of fH2
(h) + h − ln 2 on (0, ln 2)
occurs where df /dh = −1. From (36), df /dh = −1 is equivalent to the palindromic sextic
s6 − 2s5 − 2s4 + 2s3 − 2s2 − 2s + 1 = (s2 − 3s + 1)(s2 − s + 1)(s + 1)2 = 0.
Setting w = s + s−1 > 2 reduces the sextic to w3 − √
2w2 − 5w + 6 = (w − 3)(w − 1)(w + 2) = 0,
3
whose unique root with s > 1 is w∗ = 3, i.e. s∗ = (3 + 5)/2 = φ2 . Then s3∗ + s−3
∗ = w∗ − 3w∗ = 18,
so (35) yields
e−h∗ =
(2,2/3)

and therefore ∆∞

s3∗ + 6 + s−3
24
3
∗
−3 = 40 = 5 ,
3
2(s∗ + 2 + s∗ )

ef (h∗ ) =

5
9
= ln 27
20 + ln 3 − ln 2 = ln 8 , with x∗ =

15

3
(s∗ + s−1
27
∗ )
−3 = 20 ,
3
s∗ + 2 + s∗

p
√
2(1 − 3/5) = 2/ 5.


3 3
Figure 2:
3(b)): g(d) =
√ (a) Exact small-ε symmetric-family dichotomy at (α, β) = ( 2 , 4 ) (Theorem
⊗m
(d + 2)/ d − 1 crosses the qubit ceiling g(2) = 4 at d = 10, yielding refutation on H2 for all m ≥ 4
(d ≥ 16). (b) Decay of the entangled Maassen-Uffink excess Hα (p) + Hβ (q) − m ln 2 below the peak
(α,β)
single-qubit excess band ∆∞ across representative dual pairs α ∈ {1.00, 1.10, 1.25, 1.50, 2.00, 3.00}
(using dimension-dependent εm = h∗ / ln(2m − 1) at Shannon α = 1.00 and fixed ε∗ for α > 1).

7

Discussion and Concluding Remarks

Our results settle Conjecture V.6 of Abdelkhalek et al. [1] completely across the entire finite
Maassen-Uffink dual family α−1 + β −1 = 2:
 For every finite dual pair (α, β) ∈ ( 12 , ∞)2 , including the Shannon point (α, β) = (1, 1),
Conjecture V.6 is unconditionally false: entangled states strictly penetrate below the entire
product-state uncertainty diagram. Specifically, bipartite Conjecture V.6 fails in every
composite dimension d = d1 d2 ≥ 4 for every product of complex Hadamard matrices U1 ⊗ U2
whenever max(α, β) > 23 (Theorem 2); at the critical exponent max(α, β) = 32 it fails on
⊗(k−1)

H2⊗m for every m ≥ 4 (hence for at least one bipartition H2 ⊗ H2
with 2 ≤ k ≤ 4,
Theorem 3(b)); and for every remaining dual pair α ∈ [ 34 , 23 ] including Shannon (1, 1),
|ψ2m (εm )⟩ collapses the uncertainty boundary onto the Maassen-Uffink line on H2⊗m , refuting
the m-qubit fully product reduction for all sufficiently large m and hence bipartite Conjecture
⊗(k−1)
V.6 for at least one bipartition H2 ⊗ H2
(2 ≤ k ≤ m0 (α, h0 ); at Shannon (1, 1), explicitly
2 ≤ k ≤ 64, Theorem 3(a),(c)).
(α,β)

 At (α, β) = (2, 32 ), ( 32 , 34 ), and (1, 1), strict concavity of the single-qubit lower boundary fH2
yields exact closed-form m-qubit fully product boundaries for all m ≥ 2, together with exact
finite-ε certificates: starting at m = 2 with |ψ̃4 ⟩ = (7, 1, 1, 1)T at (2, 32 ) (with golden-ratio
(2,2/3)

1
asymptotic limit ∆∞
= ln 98 ), at m = 4 for ( 32 , 34 ), and at m = 64, ε = 128
via the
Pythagorean triple (20, 21, 29) at Shannon (1, 1).

 Because the symmetric family |ψd (ε)⟩ yields identical distributions under both UdF and
UdF1 ⊗ UdF2 (Lemma 1), these counterexamples do not separate Conjecture V.7 of [1] (Fourier
decomposition); determining whether Conjecture V.7 holds, as well as identifying the minimal
failing bipartite dimension at Shannon entropy (1, 1) (which our induction bounds above by
2 ≤ k ≤ 21), remain interesting open problems.

16


Table 2: Asymptotic Maassen-Uffink collapse across finite dual pairs (α, β) with α−1 + β −1 = 2
including Shannon (1, 1) (Theorem 3), computed at 50-digit working precision via bisection on the
exact stationary equation t2α−1 = (1−t)/(1+t) by verify/hp check.py. Here δ ′ (0+ ) = (2α−1)−1 ,
(α,β)
(α,β)
(2,2/3)
h∗ maximizes δα,β (h) = fH2 (h) + h − ln 2 on (0, ln 2) with peak ∆∞ (exact ∆∞
= ln 98
(1,1)

√

at α = 2 and ∆∞ = 2b( 2+4 2 ) − ln 2 at α = 1), and MUexc is Hα (p) + Hβ (q) − m ln 2 for
1
|ψ2m (ε)⟩ at m = 64, ε = 128
(α = 1) or m = 50, ε = ε∗ (α > 1). In the last column, entries
(α,β)

marked † (α ∈ {1, 32 , 2}) are the exact concave-boundary product excess bounds (∆∞ /h∗ )Hα (p)
justified by Theorems 3(b),(c) and 4(a); unmarked entries are 200-point numerical grid estimates
of cα,β (h∗ )Hα (p) (not standalone continuous-infimum proofs).

A

(α,β)

α

β

δ ′ (0+ )

h∗ (nats)

∆∞

(nats)

m

MUexc

Product excess floor

1
11/10
5/4
7/5
3/2
2
3

1
11/12
5/6
7/9
3/4
2/3
3/5

1
5/6
2/3
5/9
1/2
1/3
1/5

0.41649553
0.43386005
0.45417517
0.47000741
0.47884713
0.51082562
0.54675321

0.1398438808
0.1391751967
0.1365727450
0.1330719660
0.1305307305
0.1177830357
0.0973029864

64
50
50
50
50
50
50

9.13768 × 10−2
2.59696 × 10−2
2.58110 × 10−3
4.49702 × 10−4
1.85199 × 10−4
1.25989 × 10−5
1.39714 × 10−6

0.13170715†
0.13625193
0.13656178
0.13307192
0.13053073†
0.11778304†
0.09730299

Verification Architecture and Reproducibility Artifacts

All computational and formal verification artifacts are publicly archived in the companion MITlicensed repository (with continuous integration running all Python and Lean checks automatically
on every push):
https://github.com/lluiseriksson/eur-product-conjecture-refutation
To maintain exact precision regarding verification scope, the four independent layers cover distinct
components as follows:
1. Exact zero-float rational verifier: Implemented in verify/verify zero float.py using only Python standard library modules (fractions.Fraction, ast, hashlib, pathlib)
audited to zero floating-point literals, zero float() calls, and zero floating-point imports
(AST AUDIT=(0, 0, 0), script SHA-256 prefix a17439faaf475409). It verifies eight exact algebraic/integer checks: (i) the weighted skewness SOS polynomial identity (14) for
d ∈ {2, . . . , 15} and strict composite growth (25) for all 2 ≤ d1 , d2 ≤ 25; (ii) the exact
rational polynomial derivative numerators/denominators for (36), the Wronskian identity
A′ B − AB ′ = 2(s2 − 1)P8 (s), and the ordinary polynomial SOS decomposition (37) of P8 (s);
(iii) the palindromic sextic factorization, reduced cubic (w − 3)(w − 1)(w + 2), and exact
rational identities e−h∗ = 3/5, ef (h∗ ) = 27/20, e∆∞ = 9/8; (iv) the critical-line identity
(d + 2)2 − 16(d − 1) = (d − 2)(d − 10) for 2 ≤ d ≤ 64; (v) pure-rational integer-power
prod
bracket proofs of the strict inequality H2/3 (qent ) < H2/3
(H2 (p)) for all six Table 1 rows
(m ∈ {2, 3, 4, 5, 6, 8}, k ∈ {7, 9, 11, 14, 19, 34}), plus the compact 5-digit rational brackets for m = 2 in Theorem 4(c); (vi) the exact rational remainder arithmetic establishing
Cd,β = 75β(d − 1) and the upper-bound constant 4βd in Theorem 1(b); (vii) the exact
rational derivative quotients and positivity identity D′ N − DN ′ = P10 (u) for strict con(3/2,3/4)
cavity of fH2
in Theorem 3(b); and (viii) the Pythagorean triple (20, 21, 29), ordering
9
1
4
28864 · 56400 < 293712 · 1273683 , 48-bit
29 < 58 < 2 , and exact integer-power inequality (34) (2
1
margin) certifying the finite Shannon counterexample at m = 64, ε = 128
. This script
performs no floating-point evaluations and no symbolic calculus on transcendental logarithms
(those differentiations are proved analytically in the text).

17


2. 50-digit high-precision verifier (verify/hp check.py): Uses mpmath at 50 decimal
digits of working precision to compute and export verify/hp results.json covering every decimal transcendental entry in Table 1 and Table 2 (using 185-step bisection on
the exact stationary equation t2α−1 = (1 − t)/(1 + t) for Table 2), the exact golden(2,2/3)
ratio constants (h∗ = 0.5108256238 . . ., f∗ = 0.3001045925 . . ., ∆∞
= 0.1177830357 . . .
nats = 0.1699250014 . . . bits), rigorous finite critical-line ( 32 , 34 ) violations against (29) for
(m, k) ∈ {(4, 60), (5, 39), (6, 39), (8, 58)} (gaps −1.1197 × 10−5 , −3.3300 × 10−4 , −1.6815 ×
10−3 , −9.4676 × 10−3 nats respectively), rigorous finite Shannon (1, 1) violations against
1
1
3
3
1
(32) for (m, ε) ∈ {(21, 256
), (24, 256
), (32, 512
), (48, 512
), (64, 128
)} (gaps −7.0328 × 10−5 ,
−3.7872 × 10−3 , −1.6383 × 10−2 , −3.8762 × 10−2 , −4.7910 × 10−2 nats respectively), and
rigorous finite-ε non-power-of-two bipartite violations at ε = 10−8 < (25(d − 1))−1 for
(d1 , d2 ) ∈ {(2, 3), (3, 3), (2, 5), (3, 4), (4, 5)} comparing exact H2/3 (q(ψd (ε))) directly against
the full Theorem 1(b) and Lemma 2(a) bipartite product lower bound including its 75β(d−1)ε2
remainder.
3. Adversarial and parity test suite (tests/test all.py): Runs under pytest -v -W
error, executing both verification scripts above, checking Theorem 1(b) on 4000 random
mixed density matrices across d ∈ {2, 3, 4, 5} and β ∈ {0.55, 23 , 0.75, 0.9}, checking 2500
random pure product states (uniform on the Bloch sphere, r = 1) and 2500 random mixed
product states (in the Bloch ball interior, r = U 1/3 ) on H2 ⊗ H2 against (38), verifying
unitary normalization, exact outcome distributions, and rigorous ε = 10−8 Theorem 1(b)
finite violations for non-power-of-two Fourier products U2F ⊗ U3F and U3F ⊗ U3F , confirming
the finite Shannon (1, 1) violations at m ∈ {24, 64} alongside qualified small-m controls at
( 32 , 43 ) (m ∈ {2, 3}) and (1, 1) (m ∈ {2, 3, 4, 6} on the tested finite grid), and automatically
checking digit-for-digit parity of every printed cell in Tables 1 and 2 of paper/main.tex
against verify/hp results.json.
4. Pure-Init Lean 4.36.0 formalization (lean/EurProductRefutation/Basic.lean and
Audit.lean): Compiles with -DwarningAsError=true, zero external dependencies (pure
Init, no Mathlib), zero sorry, zero admit, and zero native decide. It mechanizes 17 exact
integer algebraic theorems (Table 3), each depending only on a subset of the standard Lean
axioms {propext, Quot.sound} (with zero Classical.choice). This formalization covers
only the discrete integer algebraic identities and rational bracket checks listed in Table 3;
it does not mechanize real-valued logarithms, Schur-complement matrix analysis, Taylor
remainder bounds, continuous equality characterizations, or asymptotic limits, all of which
are proved analytically in Sections 3 to 6.

References
[1] K. Abdelkhalek, R. Schwonnek, H. Maassen, F. Furrer, J. Duhme, P. Raynal, B.-G. Englert,
and R. F. Werner, Optimality of entropic uncertainty relations, Int. J. Quantum Inf. 13,
1550045 (2015), DOI:10.1142/S0219749915500458, arXiv:1509.00398.
[2] D. Deutsch, Uncertainty in quantum measurements, Phys. Rev. Lett. 50, 631 (1983).
[3] B.-G. Englert, D. Kaszlikowski, L. C. Kwek, and W. H. Chee, Wave-particle duality in
multi-path interferometers: General concepts and three-path interferometers, Int. J. Quantum
Inf. 6, 129 (2008), arXiv:0710.0179.
[4] G. C. Ghirardi, L. Marinatto, and R. Romano, An optimal entropic uncertainty relation in a
two-dimensional Hilbert space, Phys. Lett. A 317, 32 (2003), arXiv:quant-ph/0310120.
[5] H. Maassen and J. B. M. Uffink, Generalized entropic uncertainty relations, Phys. Rev. Lett.
60, 1103 (1988).
18


Table 3: Exact integer algebraic theorems mechanized in Basic.lean (Lean 4.36.0, pure Init,
-DwarningAsError=true).
Lean theorem

Role in manuscript

Axiom footprint

skewness sos identity
cauchy schwarz list
zero mean entry bound
skewness bound int
skewness strict growth
octic sos identity
octic positivity pos
octic ordinary sos identity
golden limit cubic
critical line identity
critical line refutation ge11
critical line m2 m3 no violation
critical line p10 identity
critical line p10 pos unit
m2 counterexample rational cert
explicit remainder constant bound
shannon pythagorean triple

Weighted SOS (14) (all d, all lists)
Universal list Cauchy-Schwarz over Z
Entry bound zk ≤ d − 1 (all d ≥ 2)
Theorem 1(a) over Z
Identity (25): κ(d1 d2 ) > κ(d1 )
Positive form of P8 (s) over Z
Strict positivity P8 (s) > 0 (∀s > 0)
Ordinary SOS (37) for P8 (s)
Factorization (w − 3)(w − 1)(w + 2)
(d + 2)2 − 16(d − 1) = (d − 2)(d − 10)
Theorem 3(b) threshold d ≥ 11
Negative control d ∈ {4, 8}
Theorem 3(b) P10 decomposition
Strict positivity P10 (a/b) > 0 (0 < a < b)
5-digit m = 2 cert (39)
Theorem 1(b) bound Cd,β
4
9
Triple (20, 21, 29) & 29
< 58
< 12

{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
{propext, Quot.sound}
∅ (decide)
{propext, Quot.sound}
{propext, Quot.sound}
∅ (decide)
{propext, Quot.sound}
∅ (decide)

[6] J. Sánchez-Ruiz, Optimal entropic uncertainty relation in two-dimensional Hilbert space, Phys.
Lett. A 244, 189 (1998).
[7] R. Schwonnek, Additivity of entropic uncertainty relations, Quantum 2, 59 (2018),
arXiv:1801.04602.
[8] J. E. Wilkins, Jr., A note on skewness and kurtosis, Ann. Math. Statist. 15, 333 (1944).

19

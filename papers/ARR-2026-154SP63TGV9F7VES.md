# Exact Depolarizing Channel Output Majorization and Three-Qubit Spin Alignment

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-154SP63TGV9F7VES/](https://airr.science/papers/ARR-2026-154SP63TGV9F7VES/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-154SP63TGV9F7VES/ARR-2026-154SP63TGV9F7VES-v1.pdf](https://airr.science/papers/ARR-2026-154SP63TGV9F7VES/ARR-2026-154SP63TGV9F7VES-v1.pdf)
- **AIRR Identifier:** `ARR-2026-154SP63TGV9F7VES` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics, Mathematical Physics, Quantum Information
- **Keywords:** depolarizing channel, antidepolarizing channel, output majorization, spin alignment conjecture, Ky Fan norms, catalytic majorization, Renyi entropy, negativity monogamy, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.77/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026154sp63tgv9f7ves.v1](https://n2t.net/ark:/77985/a1arr2026154sp63tgv9f7ves.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Depolarizing Channel Output Majorization and Three-Qubit Spin Alignment. AIRR.SCIENCE, ARR-2026-154SP63TGV9F7VES (v1). https://airr.science/papers/ARR-2026-154SP63TGV9F7VES/

```bibtex
@article{arr_2026_154sp63tgv9f7ves,
  author  = {Lluis Eriksson},
  title   = {{Exact Depolarizing Channel Output Majorization and Three-Qubit Spin Alignment}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-154SP63TGV9F7VES (v1)},
  url     = {https://airr.science/papers/ARR-2026-154SP63TGV9F7VES/},
}
```

## Abstract

We establish five interlocking results connecting the exact output majorization conjecture for quantum depolarizing channels to the strong and compatible-marginal spin alignment conjectures. First, building on the two-copy Schmidt-block analysis of Fannes, Haegeman, Mosonyi, and Vanpeteghem (quant-ph/0410195) and the all-n purity rigidity of Harrow and Montanaro (J. ACM 60, 2013), we make explicit exact two-copy output majorization D_{p,d}^{otimes 2}(rho) <=_maj D_{p,d}^{otimes 2}(|00><00|) for every local dimension d >= 2 across the entire completely positive range 0 <= p <= p_max(d) = d^2/(d^2 - 1), including the negative-weight antidepolarizing regime 1 < p <= p_max(d), refined with the stronger operator lower bound M_Y >= diag(lambda) and explicit quantitative extreme-eigenvalue gaps (2p(1-p)/d)(1 - lambda_1) for p in (0, 1) and (p(p-1)/d)(1 - lambda_1) for p in (1, p_max(d)]. Second, specializing the all-n transpose-reduction channel duality of Song, Wang, Tomamichel, and Fang (arXiv:2609.37240v2, Eq. (114)) to qubits (d = 2) gives D_{p,2}^{otimes n}(rho) = D_{2-p,2}^{otimes n}(tilde{rho}) (tilde{rho} = sigma_y^{otimes n} rho^T sigma_y^{otimes n}), extending the three-qubit depolarizing output majorization of Song and Chen (J. Math. Phys. 67, 112202, 2026) across the entire completely positive range 0 <= p <= 4/3 with a direct top-eigenvalue rigidity proof and eliminating the O(1/sqrt(n)) approximate-majorization defect in the one-shot classical converse at n = 2 (all d) and n = 3 (d = 2). Third, complementing the contemporaneous Zenodo preprint of Zhang and Wang (10.5281/zenodo.22168801, October 2026) on unrestricted three-qubit compatible spin alignment, we prove an all-n, all-dimension (d >= 2) one-body spin alignment theorem for arbitrary flat-tail qudit states Q, together with a short affine-cone proof for structured arbitrary-Q three-qubit compatible measures. Fourth, we construct an exact Z_3-cyclic family of three-qubit counterexamples to the unconstrained strong spin alignment conjecture with completely closed-form spectra: a single fixed integer state refutes the conjecture simultaneously for every non-pure state Q in every dimension d >= 2 and every n >= 3; a second integer state yields an explicit orthogonal integer eigenbasis and exact rational spectrum with Ky Fan violation K_3 - 5/6 = 1/51; and an exact Q(sqrt(2)) witness attains K_3 = (2 + sqrt(2))/4, exceeding the aligned threshold by (3*sqrt(2) - 4)/12 approx 0.020220 (19.0 times larger than Song and Chen and 3.74 times larger than Alhejji and Kelson-Packer), while exact 16-rank catalytic majorization with (2/3, 1/3) proves that every continuous Renyi entropy S_alpha (alpha in (0, infinity]) remains strictly larger than the aligned value. Fifth, we prove an exact equivalence between two-body unconstrained K_2 alignment and four-qubit linear negativity monogamy at a maximally mixed focus qubit, combine the contemporaneous spectral sharing theorem of Tripodo (Hexagon:2612.01540v1) with a simplex-box Loewner bound to prove full eight-subset, arbitrary-weight unconstrained three-qubit K_2 alignment (establishing unconditionally that k = 3 is the exact sharp first Ky Fan violation rank), and clarify the structural barrier to multi-copy reduction-map positivity in dimensions d >= 3. All exact rational and quadratic-field algebraic certificates are independently verified in zero-float Python (AST=(0,0,0,0)), 16 adversarial pytest suites, and 43 pure-Init Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-154SP63TGV9F7VES v1 [Quantum Physics] 17 Dec 2026

Exact Depolarizing Channel Output Majorization and
Three-Qubit Spin Alignment
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 17, 2026

Abstract
We establish five interlocking results connecting the exact output majorization conjecture
for quantum depolarizing channels to the strong and compatible-marginal spin alignment
conjectures. First, building on the two-copy Schmidt-block analysis of Fannes, Haegeman,
Mosonyi, and Vanpeteghem (quant-ph/0410195) and the all-n purity rigidity of Harrow
and Montanaro (J. ACM 60, 2013), we make explicit exact two-copy output majorization
⊗2
⊗2
Dp,d
(ρ) ⪯ Dp,d
(|00⟩⟨00|) for every local dimension d ≥ 2 across the entire completely positive range 0 ≤ p ≤ pmax (d) = d2 /(d2 − 1), including the negative-weight antidepolarizing
regime 1 < p ≤ pmax (d), and refine it with the stronger operator lower bound MY ≥ diag(λ)
(1 − λ1 ) for every enand an explicit quantitative output minimum-eigenvalue gap p(p−1)
d
tangled pure state. Second, specializing the all-n transpose-reduction channel duality of
Song, Wang, Tomamichel, and Fang (arXiv:2609.37240v2, Eq. (114)) to qubits (d = 2)
⊗n
⊗n
gives Dp,2
(ρ) = D2−p,2
(e
ρ) (e
ρ = σy⊗n ρT σy⊗n ), extending the three-qubit depolarizing output
majorization of Song and Chen (J. Math. Phys. 67, 112202, 2026) across the entire completely positive
range 0 ≤ p ≤ 4/3 with a direct top-eigenvalue rigidity proof and eliminating
√
the O(1/ n) approximate-majorization defect in the one-shot classical converse at n = 2
(all d) and n = 3 (d = 2). Third, complementing the contemporaneous Zenodo preprint
of Zhang and Wang (10.5281/zenodo.22168801, October 2026) on unrestricted three-qubit
compatible spin alignment, we prove an all-n, all-dimension (d ≥ 2) one-body spin alignment theorem for arbitrary flat-tail qudit states Q, together with a short affine-cone proof
for structured arbitrary-Q three-qubit compatible measures. Fourth, we construct an exact
Z3 -cyclic family of three-qubit counterexamples to the unconstrained strong spin alignment
conjecture with completely closed-form spectra: a single fixed integer state refutes the conjecture simultaneously for every non-pure state Q in every dimension d ≥ 2 and every
n ≥ 3; a second integer state yields an explicit orthogonal integer eigenbasis√ and exact
rational spectrum with
√ Ky Fan violation K3 − 5/6 = 1/51; and an
√ exact Q( 2) witness
attains K3 = (2 + 2)/4, exceeding the aligned threshold by (3 2 − 4)/12 ≈ 0.020220
(19.0 times larger than Song and Chen and 3.74 times larger than Alhejji and KelsonPacker), while catalytic majorization with (2/3, 1/3) proves that every continuous Rényi
entropy Sα (α ∈ (0, ∞]) remains strictly larger than the aligned value. Fifth, we prove
an exact equivalence between two-body unconstrained K2 alignment and four-qubit linear
negativity monogamy at a maximally mixed focus qubit, and we combine the contemporaneous spectral sharing theorem of Tripodo (Hexagon:2612.01540v1) with a simplex-box
Loewner bound to prove full eight-subset, arbitrary-weight unconstrained three-qubit K2
alignment, establishing unconditionally that k = 3 is the exact sharp first Ky Fan violation
rank for the full unconstrained three-qubit problem. Core algebraic inequalities, exact finite
eigenbases, and catalytic majorization certificates are verified across a zero-float rational
script, an adversarial test suite, and a 43-theorem pure-Init Lean 4.36.0 library at https:
//github.com/lluiseriksson/depolarizing-majorization-spin-alignment-lean4
(tag v1.0.0).

1


1

Introduction

Spectral majorization inequalities for tensor powers of quantum channels and convex mixtures of
tensor-product operators play a central role in quantum Shannon theory. Because majorization
λ(X) ⪯ λ(Y ) simultaneously implies f (X) ≥ f (Y ) for every unitarily invariant Schur-concave
functional f (including the von Neumann entropy and all Rényi entropies Sα for α ∈ (0, ∞])
and the reverse inequality g(X) ≤ g(Y ) for every unitarily invariant Schur-convex functional g
(including all Schatten q-norms ∥ · ∥q for q ≥ 1), exact output majorization governs not only
leading-order additivity of minimum output entropy [12] but also one-shot hypothesis-testing
converses and higher-order coding rates [18].
Two closely intertwined research programs have developed around this theme:
1. Spin alignment and separable Ky Fan inequalities. Motivated by the additivity
of coherent information for platypus channels [13, 14], Leditzky, Leung, Siddhu, Smith,
and Smolin formulated the spin alignment conjecture for the von Neumann entropy (and
proved a companion Rényi-2 variation in [14, Section 6.5]), asserting that replacing arbitrary
P
c
subset states ρI in a mixture I⊆[n] µI ρI ⊗ Q⊗I by aligned rank-one projections |q1 ⟩⟨q1 |⊗I
onto a maximal eigenvector |q1 ⟩ of Q minimizes the output entropy. Alhejji and Knill [3]
strengthened this to the strong spin alignment conjecture in the majorization order and
proved several structured cases, while Alhejji [1] and Alhejji and Kelson-Packer [2] resolved
the two-summand separable Ky Fan majorization problem via linear programming. In 2026,
Song and Chen [16] disproved the unconstrained strong spin alignment conjecture at n = 3,
d = 2, Q = I2 /2 via an explicit numerical counterexample with Ky Fan excess K3 − 5/6 ≈
1.067 × 10−3 , and Alhejji and Kelson-Packer [2, Example 4.1] (acknowledging [16]) gave a
separate product-state counterexample attaining normalized excess ≈ 5.405 × 10−3 . Song
and Chen proposed the compatible-marginal spin alignment conjecture (restricting ρI =
TrI c (ρ) to marginals of a global state ρ), proved the three-qubit two-body case for Q =
I2 /2 [16, Proposition 3], noted the three-qubit depolarizing majorization consequence in
the published journal article [17], and posed arbitrary-Q and general-measure extensions.
Subsequently, Zhang and Wang [22] announced a resolution of the unrestricted arbitraryweight eight-subset three-qubit compatible-marginal conjecture, while Tripodo [19] proved
a sharp spectral sharing law yielding the weighted two-body unconstrained K2 bound.
2. Exact output majorization of quantum depolarizing channels. The d-dimensional
depolarizing channel Dp,d (ρ) = (1 − p)ρ + pId /d is completely positive on 0 ≤ p ≤ pmax (d) =
d2 /(d2 − 1) (including the antidepolarizing regime 1 < p ≤ pmax (d)). King [12, Theorem
3] established multiplicativity of maximal Schatten q-norms (q ≥ 1) across the full CP
interval, Fujiwara and Hashizume [8] proved exact two-copy output majorization for 0 ≤
p ≤ 1, Fannes, Haegeman, Mosonyi, and Vanpeteghem [7, Section 3] introduced the twocopy Schmidt-block analysis for the spectrally equivalent transpose-depolarizing channel
across 1 − p ≥ −2/(d2 − 2) (encompassing the entire negative CP range), and Harrow and
Montanaro [9, Section 6, Lemma 17 and Theorem 18] established the all-n output purity
expansion, qualitative pure-product rigidity, and quantitative purity stability. Song, Wang,
Tomamichel, and Fang [18] conjectured exact output majorization
⊗n
⊗n
Dp,d
(ρ) ⪯ Dp,d
(|0n ⟩⟨0n |)

∀ ρ ∈ S((Cd )⊗n ), 0 ≤ p ≤ pmax (d),

(1)

√
and proved an approximate version with spectral defect δmaj ≤ κd,p / n via log-determinant
ordering, while leaving higher-n exact cases and explicit eigenvalue-level quantitative bounds
open.

2


1.1

Summary of contributions

This paper advances both programs through five results, positioned precisely against the 2024–
2026 literature in Table 1:
• Theorem 1 (Explicit all-dimension n = 2 majorization and quantitative eigenvalue gap). Making explicit the full two-copy output majorization consequence of the
Schmidt-block method of Fannes, Haegeman, Mosonyi, and Vanpeteghem [7, Section 3]
across the entire CP range 0 ≤ p ≤ pmax (d) = d2 /(d2 − 1), we refine the negative-weight
block Y (ρ) = (ρA ⊗ I + I ⊗ ρB ) − αρ (α = d(p − 1)/p ∈ (0, 1/d]) with the strong Loewner
lower bound MY ≥ diag(λ1 , . . . , λd ) ≥ 0. By Weyl eigenvalue monotonicity, this yields the
quantitative Schmidt-block bound λ1 (MY ) ≤ (2 − α) − (1 − λ1 ) and an explicit output
⊗2
⊗2
minimum-eigenvalue gap λmin (Dp,d
(|ψ⟩⟨ψ|)) − λmin (Dp,d
(|00⟩⟨00|)) ≥ p(p−1)
(1 − λ1 ) for evd
ery entangled pure state (complementing the all-n purity stability of Harrow and Montanaro
[9]).
• Theorem 2 and Corollary 1 (Full-CP-range n = 3 qubit majorization and zerodefect converse). Specializing the all-n transpose-reduction channel identity of [18,
⊗n
⊗n
Eq. (114)] to d = 2 yields the qubit spin-flip duality Dp,2
(ρ) = D2−p,2
(ρe) (ρe = σy⊗n ρT σy⊗n ),
equating p ∈ (1, 4/3] with 2 − p ∈ [2/3, 1) for all n ≥ 1. Combined with compatible
three-qubit spin alignment [16, 17], this extends exact three-qubit depolarizing output
majorization across the entire completely positive range 0 ≤ p ≤ 4/3, provides a direct topeigenvalue saturation proof of pure-product rigidity (complementing [9, Lemma 17]), and
√
eliminates the O(1/ n) defect in the one-shot classical converse [18, Lemma 10, Eq. (69)]
at n = 2 (all d ≥ 2) and n = 3 (d = 2).
• Theorem 3 (All-n flat-tail qudit one-body alignment and structured arbitrary-Q
three-qubit alignment). We prove (a) all-n, all-dimension (d ≥ 2) symmetric one-body
alignment for every flat-tail qudit state Q = diag(q0 , q1 , . . . , q1 ) via a blockwise induction
built on [1, Theorem 1.3] and [2, Theorem 1.1]; and, complementing the contemporaneous
unrestricted three-qubit Zenodo preprint of Zhang and Wang [22], a short independent affinecone proof (Q = (2q − 1)|0⟩⟨0| + (1 − q)I2 ) for (b) arbitrary-weight three-qubit one-body
mixtures, (c) arbitrary-weight three-qubit two-body compatible mixtures, and (d) full eightsubset three-qubit co-monotone measures satisfying (µB + µC )q ≥ µA (1 − q) (encompassing
all permutation-invariant measures).
• Theorem 4 (Exact Z3 -cyclic counterexample family to unconstrained strong spin
alignment and catalytic Rényi proof). Exploiting Z3 -cyclic block diagonalization into a
rank-at-most-2 trivial irrep and a doubly degenerate 2×2 nontrivial irrep (whose determinant
factors as q(1 − q)(ac − 3b2 )2 ), we obtain closed-form spectra for all (a, b, c) and q ∈ [1/2, 1).
In particular: (a) a single fixed integer state |ψ(6,2,1) ⟩ = √145 (6|00⟩ + 2|01⟩ − 2|10⟩ + |11⟩)
satisfies rad(q) − R(q)2 = 12(1 − q)(45 − 44q) > 0 for every q ∈ [1/2, 1) and lifts to refute
unconstrained strong spin alignment for every n ≥ 3, every d ≥ 2, and every non-pure state
Q; (b) |ψ(5,2,1) ⟩ = √134 (5|00⟩ + 2|01⟩ − 2|10⟩ + |11⟩) yields an explicit orthogonal integer
eigenbasis and an
√ exact rational spectrum with gap K3 − 5/6 = 1/51 ≈ 0.019608; and
(c) the exact Q( 2) witness |ψ⋆ ⟩ = cos2 ( π8 )|00⟩ + sin( π8 ) cos( π8 )(|01⟩ − |10⟩) + sin2 ( π8 )|11⟩
√
√
achieves K3 = (2+ 2)/4, exceeding 5/6 by (3 2−4)/12 ≈ 0.020220 (19.0 times larger than
[16] and 3.74 times larger than [2, Example 4.1]). Furthermore, catalytic majorization with
(2/3, 1/3) rigorously proves Sα (H⋆ (1/2)) > Sα (Haligned (1/2)) for every continuous Rényi
order α ∈ (0, ∞].
• Proposition 5 (Full eight-subset unconstrained K2 alignment, negativity duality,
and higher-dimensional obstruction). We prove that two-body unconstrained K2 alignP
ment is logically equivalent to four-qubit linear negativity monogamy 3i=1 N (ρXi D ) ≤ 1/2
3


Table 1: Comparison of our results with prior and contemporaneous 2024–2026 work.
Problem

Prior / contemporaneous state

This work

Depolarizing
majorization (n = 2,
all d ≥ 2)

0 ≤ p ≤ 1 [8]; negative-t
Schmidt block in [7, Sec. 3];
all-n purity rigidity [9]

Explicit full-CP majorization
2
0 ≤ p ≤ d2d−1 + stronger MY ≥ diag(λ)
and quantitative min-eigenvalue gap
p(p−1)
(1 − λ1 ) (Thm. 1)
d

Depolarizing
majorization (n = 3,
d = 2)

0 ≤ p ≤ 1 reported in [17];
all-n duality [18, Eq. (114)];
purity rigidity [9]

Full-CP synthesis 0 ≤ p ≤ 43 + direct
top-eigenvalue rigidity proof +
zero-defect one-shot converse (Thm. 2,
Cor. 1)

Compatible spin
alignment

Two-body Q = I2 /2 [16,
Prop. 3]; full 8-subset 3-qubit
arbitrary weights announced
in [22]

All-n, all-d ≥ 2 flat-tail qudit 1-body
alignment + short independent
affine-cone proof for structured 3-qubit
Q ≥ 0 cases (Thm. 3)

Unconstrained strong
spin alignment (K2 &
K3 )

Numerical Q = I2 /2 K3 excess
+0.00107 [16], +0.00541 [2];
two-body K2 in [19, Cor. 5]

Full 8-subset arbitrary-weight K2 proof
(Prop. 5) + closed-form Z3 -cyclic K3
family: universal (6, 2, 1) for all
non-pure√Q, d ≥ 2, n ≥ 3; rational gap
1/51; Q( 2) witness +0.020220 +
catalytic Rényi proof (Thm. 4)

over pure states with maximally mixed focus qubit ρD = I2 /2. Combining the contemporaneous sharp spectral sharing theorem of Tripodo [19, Theorem 1] with a simplex-box
allocation and the Loewner bound Q ⊗ Q ≤ q(1 − q)I4 + q(2q − 1)|00⟩⟨00|, we prove full
eight-subset, arbitrary-weight unconstrained three-qubit K2 alignment K2 (Hµ,Q ({ρI })) ≤
K2 (Tµ,Q ) (extending Tripodo’s two-body [19, Corollary 5] to all eight subsets), thereby
establishing unconditionally that k = 3 is the exact sharp first Ky Fan rank where unconstrained three-qubit strong spin alignment fails. We also connect the n-fold reduction map
⊗n T
R⊗n
d (ρ) = Ad (ρ ) ≥ 0 [11, 21, 6] to an explicit three-qutrit GHZ obstruction for trace-only
Weyl truncation.

2

Preliminaries and Notation

For a finite-dimensional Hilbert space H ∼
= CD , we write A ≥ B (resp. A > B) for the Loewner
partial order (A − B positive semidefinite, resp. positive definite), keeping ⪯ strictly for spectral
majorization. Let S(H) denote the set of density operators (ρ ≥ 0, Tr ρ = 1). For a Hermitian
operator X on CD , let λ(X) = (λ1 (X), . . . , λD (X)) be its eigenvalues sorted in non-increasing
order λ1 (X) ≥ · · · ≥ λD (X), and denote its m-th Ky Fan sum by
Km (X) :=

m
X
j=1

λj (X) =

max

Π2 =Π=Π†
Tr Π=m

Tr(ΠX),

m ∈ {1, . . . , D}.

For two Hermitian operators X, Y on CD , we say Y majorizes X, written X ⪯ Y (or λ(X) ⪯
λ(Y )), if Km (X) ≤ Km (Y ) for all 1 ≤ m ≤ D − 1 and Tr X = Tr Y . We use four standard
properties of majorization [5, 4]:
(i) Ky Fan subadditivity and convexity: Km (X + Y ) ≤ Km (X) + Km (Y ), with equality whenever X and Y are simultaneously diagonalizable in an orthonormal basis that orders both
spectra non-increasingly.
4


(ii) Affine sign reversal: If X, Y have equal trace and a ∈ R, b > 0, then aI −bX ⪯ aI −bY ⇐⇒
X ⪯ Y , since λk (aI − bX) = a − bλD+1−k (X) and complementary partial sums determine
each other at equal trace.
(iii) Birkhoff–von Neumann and Hardy–Littlewood–Pólya: For real vectors x, y ∈ RD , x ⪯ y
holds if and only if x lies in the convex hull of coordinate permutations of y; if u = u↓ and
v = v ↓ are non-increasing, then u + Pσ v ⪯ u + v for every permutation σ.
(iv) Direct-sum monotonicity: If u(j) ⪯ v (j) for each j = 1, . . . , r, then

(j) ⪯ Lr
(j)
j=1 u
j=1 v .

Lr

For d ≥ 2 and p ∈ R, define the trace-preserving linear map Dp,d (M ) := (1 − p)M +
Pd
p
+
+
√1
p(Tr M )Id /d. Its Choi operator is (1 − p)|Φ+
i=1 |ii⟩, which is
d ⟩⟨Φd | + d2 Id2 , where |Φd ⟩ = d
2
2
completely positive precisely for 0 ≤ p ≤ pmax (d) := d /(d − 1). The subrange p ∈ (1, pmax (d)]
is the antidepolarizing (negative-weight) regime.
For an n-partite system (Cd )⊗n , a state Q ∈ S(Cd ) with a maximal eigenvector |q1 ⟩, and
a probability distribution µ on 2[n] , the unconstrained alignment operator for arbitrary states
P
c
(ρI )I⊆[n] (ρI ∈ S((Cd )⊗I )) is Hµ,Q ({ρI }) := I⊆[n] µI ρI ⊗ Q⊗I , with aligned target Tµ,Q :=
P
⊗I ⊗ Q⊗I c . When ρ = Tr c (ρ) are marginals of a single global state ρ ∈
I
I
I⊆[n] µI |q1 ⟩⟨q1 |
S((Cd )⊗n ), we write Hµ,Q (ρ) for the compatible-marginal alignment operator. For any pure
three-qubit state |ψ⟩ABC with single-qubit minimal eigenvalues rA , rB , rC ∈ [0, 1/2], Higuchi,
Sudbery, and Szulc [10] established the exact polygon inequalities
rA ≤ rB + rC ,

3

rB ≤ rC + rA ,

rC ≤ rA + rB .

(2)

Exact All-Dimension Two-Copy Depolarizing and Antidepolarizing Output Majorization

We first make explicit the full two-copy output majorization consequence of the Schmidt-block
method of Fannes, Haegeman, Mosonyi, and Vanpeteghem [7, Section 3] across every local
dimension d ≥ 2 and every completely positive channel parameter 0 ≤ p ≤ pmax (d) (their
transpose-depolarizing channel Λt (M ) = tM T +(1−t)(Tr M )Id /d at t = 1−p satisfies Λ⊗2
1−p (ρ) =
⊗2
Dp,d
(ρ)T , preserving the spectrum identically), and we refine it with the strong Loewner bound
MY ≥ diag(λ) and an explicit quantitative output minimum-eigenvalue gap for entangled pure
states.
Theorem 1 (All-dimension n = 2 exact majorization and quantitative eigenvalue gap). Let
d ≥ 2 and 0 ≤ p ≤ pmax (d) = d2 /(d2 − 1). For every bipartite state ρ ∈ S(Cd ⊗ Cd ),
⊗2
⊗2
Dp,d
(ρ) ⪯ Dp,d
(|00⟩⟨00|).

(3)

Moreover, for every pure state |ψ⟩ with maximal squared Schmidt coefficient λ1 ∈ [1/d, 1]:
⊗2
⊗2
(i) if p ∈ (0, 1), then λmax (Dp,d
(|00⟩⟨00|)) − λmax (Dp,d
(|ψ⟩⟨ψ|)) ≥ 2p(1−p)
(1 − λ1 );
d
⊗2
⊗2
(ii) if p ∈ (1, pmax (d)], then λmin (Dp,d
(|ψ⟩⟨ψ|)) − λmin (Dp,d
(|00⟩⟨00|)) ≥ p(p−1)
(1 − λ1 ).
d
⊗2
⊗2
In particular, for every p ∈ (0, 1)∪(1, pmax (d)], the spectra of Dp,d (ρ) and Dp,d (|00⟩⟨00|) coincide
if and only if ρ = |α⟩⟨α| ⊗ |β⟩⟨β| is a pure product state (recovering the two-copy case of [9,
Lemma 17] directly at the extreme eigenvalue).

Proof. The endpoints p = 0 (D0,d = id, where ρ ⪯ |00⟩⟨00|) and p = 1 (D1,d (ρ) = Id /d is
constant) are immediate. We treat p ∈ (0, 1) and p ∈ (1, pmax (d)] separately; both proofs are
completely self-contained.

5


Case 1: Depolarizing regime p ∈ (0, 1). Expanding the tensor product of linear maps
Dp,d (M ) = (1 − p)M + dp (Tr M )Id yields
⊗2
Dp,d
(ρ) =

p2
p(1 − p)
Id2 +
Z(ρ),
2
d
d

Z(ρ) := (ρA ⊗ I + I ⊗ ρB ) + γρ,

where γ := d(1 − p)/p > 0. Since p(1 − p)/d > 0, (3) is equivalent to Z(ρ) ⪯ Z0 := Z(|00⟩⟨00|).
By convexity of Ky Fan sums,
it suffices to verify Z(|ψ⟩⟨ψ|) ⪯ Z0 for a pure state with Schmidt
Pd √
P
decomposition |ψ⟩ = i=1 λi |i, i⟩ (λ1 ≥ · · · ≥ λd ≥ 0, di=1 λi = 1). In the Schmidt basis
{|i, j⟩}di,j=1 , Z(|ψ⟩⟨ψ|) splits orthogonally into the d × d diagonal-index block span{|i, i⟩} and
d(d − 1) one-dimensional off-diagonal blocks |i, j⟩ (i ̸= j):
√ √
M
Z(|ψ⟩⟨ψ|) ∼
(λi + λj ),
MZ := diag(2λ1 , . . . , 2λd ) + γ| λ⟩⟨ λ|,
= MZ ⊕
i̸=j

√
√
√
where | λ⟩ := ( λ1 , . . . , λd )T is a unit vector. The target Z0 has eigenvalues (2 + γ)[×1] ,
2
1[×2(d−1)] , and 0[×(d−1) ] , so Km (Z0 ) = m + 1 + γ for 1 ≤ m ≤ 2d − 1 and Km (Z0 ) = 2d + γ =
Tr Z(|ψ⟩⟨ψ|) for m ≥ 2d.
Since MZ ≥ 0 with Tr MZ = 2 + γ, any sum of r ≥ 1 eigenvalues of MZ is at most 2 + γ.
Every off-diagonal eigenvalue satisfies λi + λj ≤ 1. Thus any Ky Fan sum Km (Z(|ψ⟩⟨ψ|))
picking r eigenvalues from MZ and m − r off-diagonal eigenvalues (0 ≤ r ≤ m) obeys: for r = 0,
Km ≤ m < m + 1 + γ; for r ≥ 1, Km ≤ (2 + γ) + (m − r) ≤ m + 1 + γ; and for m ≥ 2d,
Km ≤ Tr Z(|ψ⟩⟨ψ|) = 2d + γ = Km (Z0 ). This proves (3) for all p ∈ (0, 1) (originally established
in [8]).
For the quantitative gap (i) when p ∈ (0, 1), since MZ ≥ diag(2λ1 , . . . , 2λd ), Weyl eigenvalue
monotonicity gives λj (MZ ) ≥ 2λj for every j = 2, . . . , d. Hence
λ1 (MZ ) = Tr MZ −

d
X

λj (MZ ) ≤ (2 + γ) − 2

d
X

λj = (2 + γ) − 2(1 − λ1 ).

j=2

j=2

Moreover, every off-diagonal entry satisfies λi + λj ≤ λ1 + λ2 ≤ (2 + γ) − 2(1 − λ1 ), since
λ1 + λ2 + 2(1 − λ1 ) = 2 + (λ2 − λ1 ) ≤ 2 < 2 + γ. Hence λ1 (Z0 ) − λ1 (Z(|ψ⟩⟨ψ|)) ≥ 2(1 − λ1 ), and
P
multiplying by p(1−p)
yields (i). For a general mixed state ρ = k wk |ψk ⟩⟨ψk | (wk > 0), equality
d
λ1 (Z(ρ)) = 2 + γ forces both λ1 (Z(|ψk ⟩⟨ψk |)) = 2 + γ for every k (so each |ψk ⟩ = |αk ⟩ ⊗ |βk ⟩ is a
pure product state) and a common unit maximizer |v⟩ achieving ⟨v|Z(|αk βk ⟩⟨αk βk |)|v⟩ = 2 + γ
for all k. Because 2 + γ > 1, the unique (2 + γ)-eigenvector of Z(|αk βk ⟩⟨αk βk |) is |αk βk ⟩ up to
phase, forcing ρ = |v⟩⟨v| to be a pure product state.
Case 2: Antidepolarizing regime p ∈ (1, pmax (d)]. Set t := p − 1 ∈ (0, 1/(d2 − 1)], b :=
p/d > 0, and α := t/b = d(p − 1)/p. The CP upper bound p ≤ d2 /(d2 − 1) is equivalent to
(d2 − 1)p ≤ d2 , i.e., d2 (p − 1) ≤ p, which is exactly
0<α≤

1
1
≤ .
d
2

(4)

⊗2
Writing the linear map Dp,d (M ) = b(Tr M )Id − tM and expanding the tensor product Dp,d
(ρ)
gives
⊗2
Dp,d
(ρ) = b2 Id2 − bt Y (ρ),
Y (ρ) := (ρA ⊗ I + I ⊗ ρB ) − αρ.

Since bt > 0 and Tr Y (ρ) = 2d − α is state-independent, affine sign reversal (Preliminaries (ii))
implies that (3) is equivalent to Y (ρ) ⪯ Y0 := Y (|00⟩⟨00|). By convexity of Ky Fan sums
√ in the
P
affine map ρ 7→ Y (ρ), it suffices to verify Y (|ψ⟩⟨ψ|) ⪯ Y0 for every pure state |ψ⟩ = di=1 λi |i, i⟩
P
(λ1 ≥ · · · ≥ λd ≥ 0, λi = 1).
In the Schmidt basis, Y (|ψ⟩⟨ψ|) decomposes orthogonally as
√ √
M
Y (|ψ⟩⟨ψ|) ∼
(λi + λj ),
MY := diag(2λ1 , . . . , 2λd ) − α| λ⟩⟨ λ|.
= MY ⊕
i̸=j

6


2

The target Y0 has eigenvalues (2 − α)[×1] , 1[×2(d−1)] , and 0[×(d−1) ] . Since 2 − α > 1 by (4), its
Ky Fan sums are Km (Y0 ) = m + 1 − α for 1 ≤ m ≤ 2d − 1 and Km (Y0 ) = 2d − α = Tr Y (|ψ⟩⟨ψ|)
for m ≥ 2d.
Step 2a (Strong Loewner lower bound MY ≥ diag(λ1 , . . . , λd ) ≥ 0). For any vector
√
Pd √
2
v = (v1 , . . . , vd )T ∈ Cd , applying Cauchy–Schwarz to wi = λi vi gives
≤
i=1 λi vi
Pd
2
d i=1 λi |vi | . Using αd ≤ 1 from (4),
⟨v|MY |v⟩ = 2

d
X

λi |vi |2 − α

i=1

d p
X

2

λ i vi

≥ (2 − αd)

d
X
i=1

i=1

λi |vi |2 ≥

d
X

λi |vi |2 .

(5)

i=1

Hence MY ≥ diag(λ1 , . . . , λd ) ≥ 0, so Y (|ψ⟩⟨ψ|) ≥ 0 and Tr MY = 2 − α.
Step 2b (Quantitative eigenvalue-tail gap λ1 (Y (|ψ⟩⟨ψ|)) ≤ (2 − α) − (1 − λ1 )). Because
MY ≥ diag(λ1 , . . . , λd ), Weyl eigenvalue monotonicity gives λj (MY ) ≥ λj for every j = 2, . . . , d.
Therefore
λ1 (MY ) = Tr MY −

d
X

λj (MY ) ≤ (2 − α) −

j=2

d
X

λj = (2 − α) − (1 − λ1 ).

(6)

j=2

Moreover, every off-diagonal eigenvalue satisfies λi + λj ≤ 1 ≤ (2 − α) − (1 − λ1 ) because
1 − λ1 ≤ 1 − d1 and α ≤ d1 imply (1 − λ1 ) + α ≤ 1. Thus λ1 (Y (|ψ⟩⟨ψ|)) ≤ (2 − α) − (1 − λ1 ),
and multiplying by bt = p(p−1)
yields the output minimum-eigenvalue gap (ii) directly.
d
Step 2c (All Ky Fan sums Km (Y (|ψ⟩⟨ψ|)) ≤ Km (Y0 ) and rigidity). Any selection of r
eigenvalues from MY ≥ 0 and m − r off-diagonal eigenvalues λi + λj ≤ 1 (0 ≤ r ≤ m) obeys:
for r = 0, Km ≤ m < m + 1 − α; for r = 1, Km ≤ λ1 (MY ) + (m − 1) ≤ m + 1 − α by
(6); for r ≥ 2, Km ≤ Tr MY + (m − r) ≤ (2 − α) + (m − 2) < m + 1 − α; and for m ≥ 2d,
Km ≤ Tr Y (|ψ⟩⟨ψ|) = 2d − α = Km (Y0 ). (Equivalently, as noted in the context of [7], the
off-diagonal vector (λi + λj )i̸=j is affine and permutation-covariant in λ, hence majorized by
the product-state off-diagonal vector, so direct-sum monotonicity also closes (3).)
P
Rigidity follows identically to Case 1: for any mixed state ρ = k wk |ψk ⟩⟨ψk | (wk > 0),
spectral equality implies λ1 (Y (ρ)) = 2 − α, which by (6) forces every |ψk ⟩ = |αk βk ⟩ to be a
pure product state and all |αk βk ⟩ to share the unique (2 − α)-eigenvector of Y (|αk βk ⟩⟨αk βk |)
(unique since 2 − α > 1), so ρ is a pure product state.
Remark 1 (Relation to Fannes–Haegeman–Mosonyi–Vanpeteghem [7] and Harrow–Montanaro
−1/2
[9]). On the support of a Schmidt spectrum of rank r ≤ d, congruence by diag(λi
) maps
MY to 2Ir − αJr (where Jr is the all-ones matrix), whose exact positivity threshold is α ≤
2/r (matching the threshold t ≥ −2/(d2 − 2) of [7, Section 3]). The physical CP threshold
α ≤ 1/d therefore provides at least a factor-of-2 positivity margin (exact factor 2 at full rank
r = d), yielding the stronger bound MY ≥ diag(λ) in (5) and the explicit eigenvalue-tail gap
(6). For non-CP parameters α ∈ (1/d, 2/r] and any entangled pure state (r ≥ 2), 2Ir −
αJr ≥ 0 has rank at least 2 whenever (r, α) ̸= (2, 1), so positivity and Tr MY = 2 − α still
enforce λ1 (MY ) < 2 − α; for α ≤ 1/2 and x := 1 − λ1 ∈ (0, α/2), the same strict bound
can
√ also√ be deduced via the matrix determinant lemma applied to (2 − α)I − MY = D +
α| λ⟩⟨ λ| using the secular factorization (2 − α)(2 − α − 2x) − α(α − 2x) = 4(1 − α)(1 −
x) > 0 (formalized in SpinAlignment/Antidepolarizing.lean). Regarding rigidity, Harrow
and Montanaro [9, Section 6, Lemma 17 and Theorem 18] previously established the all-n
P
⊗n
depolarizing output purity expansion Tr(Dp,d
(ρ)2 ) = I⊆[n] (1 − p)2|I| [p(2 − p)/d]n−|I| Tr(ρ2I ) (at
δ = 1 − p), which yields qualitative pure-product rigidity across both positive and negative CP
parameters together with purity stability; Theorem 1(i)–(ii) complements their purity stability
with explicit extreme-eigenvalue gaps for pure inputs.

7


4

Full-CP-Range Three-Qubit Depolarizing Output Majorization and Zero-Defect Converse

For qubits (d = 2), the all-n transpose-reduction channel transformation of Song, Wang,
Tomamichel, and Fang [18, Eq. (114)] (which maps parameter p to d − (d − 1)p) specializes
to p 7→ 2 − p via the unitary spin flip σy . Combining this duality with three-qubit compatible
spin alignment [16, 17] extends exact three-qubit depolarizing majorization across the entire
completely positive range 0 ≤ p ≤ 4/3, establishes strict pure-product-state rigidity, and removes the approximate-majorization defect in the one-shot classical converse.
Theorem 2 (Qubit spin-flip duality, full-CP n = 3 majorization, and product rigidity). Let
σy = 0i −i
0 .
(a) (All-n qubit spin-flip duality; specialization of [18, Eq. (114)]) For every n ≥ 1,
every p ∈ R (with Dp,2 extended as a trace-preserving linear map when p ∈
/ [0, 4/3]), and
every n-qubit state ρ ∈ S((C2 )⊗n ), the spin-flipped state ρe := (σy⊗n )ρT (σy⊗n ) ∈ S((C2 )⊗n )
satisfies
⊗n
⊗n
Dp,2
(ρ) = D2−p,2
(ρe).
(7)
On the bidirectional completely positive window p ∈ [2/3, 4/3], both maps in (7) are completely positive; in particular, for every n ≥ 1, the exact output majorization conjecture (1)
holds for qubits at p ∈ (1, 4/3] if and only if it holds at 2 − p ∈ [2/3, 1).
(b) (Full-CP n = 3 qubit majorization and strict rigidity) For every p ∈ [0, 4/3] and
every three-qubit state ρ ∈ S((C2 )⊗3 ),
⊗3
⊗3
Dp,2
(ρ) ⪯ Dp,2
(|000⟩⟨000|).

(8)

⊗3
⊗3
Moreover, for every p ∈ (0, 1) ∪ (1, 4/3], Dp,2
(ρ) and Dp,2
(|000⟩⟨000|) share the same spectrum if and only if ρ is a pure product state.

Proof. Part (a). For any 2 × 2 matrix M , direct computation gives σy M T σy = (Tr M )I2 − M .
f := σy M T σy , we have Tr M
f = Tr M and M = (Tr M
f)I2 − M
f, so
Setting M

f)I2 − M
f + p (Tr M
f)I2 = (p − 1)M
f + 2 − p (Tr M
f)I2 = D2−p,2 (M
f).
Dp,2 (M ) = (1 − p) (Tr M
2
2

Since σy⊗n is unitary and global transposition preserves positivity and trace, ρe = σy⊗n ρT σy⊗n ∈
n ⟩⟨0n | = |1n ⟩⟨1n | is locally unitarily
S((C2 )⊗n ). Taking the n-fold tensor power gives (7). Since |0^

equivalent to |0n ⟩⟨0n |, majorization at p ∈ (1, 4/3] is logically equivalent to majorization at
2 − p ∈ [2/3, 1).
Part (b). By Part (a), it suffices to prove (8) and rigidity for p ∈ [0, 1], with p ∈ {0, 1}
⊗3
trivial. For p ∈ (0, 1), expanding Dp,2
(ρ) into four Hamming-weight layers gives
⊗3
Dp,2
(ρ) = (1 − p)3 ρ +

p(1 − p)2
p2 (1 − p)
p3
X2 (ρ) +
X1 (ρ) + I8 ,
2
4
8

(9)

where X2 (ρ) := ρAB ⊗IC +ρAC ⊗IB +IA ⊗ρBC and X1 (ρ) := ρA ⊗IBC +IA ⊗ρB ⊗IC +IAB ⊗ρC .
Since (9) is the permutation-invariant compatible-marginal operator Hµ,I2 /2 (ρ) with µI = (1 −
p)|I| p3−|I| > 0, Theorem 3(d) below (which relies only on Song and Chen [16, Proposition 3]
and commutes pairwise in X1 , with no circular dependency on Theorem 2) gives (8) (see also
[17] for the 0 ≤ p ≤ 1 case).
⊗3
⊗3
For product-state rigidity at p ∈ (0, 1), suppose Dp,2
(ρ) and Dp,2
(|000⟩⟨000|) share the same
spectrum; in particular, their largest eigenvalues coincide:


⊗3
⊗3
λ1 Dp,2
(ρ) = λ1 Dp,2
(|000⟩⟨000|) = 1 −


8

p 3
,
2


achieved on a unit vector |ϕ⟩ ∈ C8 . Since all four layer weights in (9) are strictly positive and
⟨ϕ|ρ|ϕ⟩ ≤ 1, ⟨ϕ|X2 (ρ)|ϕ⟩ ≤ 3, ⟨ϕ|X1 (ρ)|ϕ⟩ ≤ 3, ⟨ϕ|I8 |ϕ⟩ = 1, matching (1 − p)3 + 32 p(1 − p)2 +
1 3
3 2
3
4 p (1 − p) + 8 p = (1 − p/2) forces simultaneous saturation of every layer on |ϕ⟩. In particular,
⟨ϕ|ρ|ϕ⟩ = 1 implies ρ = |ϕ⟩⟨ϕ| is pure, and ⟨ϕ|X1 (ρ)|ϕ⟩ = 3 forces Tr(ρ2A ) = Tr(ρ2B ) = Tr(ρ2C ) =
1, so every single-qubit marginal is pure. Hence ρ = |α⟩⟨α| ⊗ |β⟩⟨β| ⊗ |γ⟩⟨γ| is a pure product
state. For p ∈ (1, 4/3], ρ is a pure product state if and only if ρe = σy⊗3 ρT σy⊗3 is a pure product
state.
As an immediate operational consequence, Theorems 1 and 2 remove the approximate√
majorization defect δn = O(1/ n) from the one-shot classical capacity converse of Song, Wang,
Tomamichel, and Fang [18, Lemma 10, Eq. (69)].
Corollary 1 (Zero-defect one-shot converse at n = 2 (all d) and n = 3 (d = 2)). Let either (n =
2, d ≥ 2, 0 ≤ p ≤ d2 /(d2 − 1)) or (n = 3, d = 2, 0 ≤ p ≤ 4/3), and set ωn := Dp,d (|0⟩⟨0|)⊗n .
For every average error probability ε ∈ [0, 1), every unassisted M -message classical code (with
⊗n
uniformly distributed messages) over Dp,d
achieving average error at most ε satisfies
M≤

1
,
β1−ε (ωn ∥ Idn /dn )

where β1−ε (σ∥τ ) := min{Tr(T τ ) : 0 ≤ T ≤ I, Tr(T σ) ≥ 1 − ε} is the asymmetric binary
hypothesis-testing error, with exact zero majorization defect δ = 0.
Proof. Apply [18, Lemma 10, Eq. (69)] (translating success probability 1−ε to error probability
⊗n
ε) with δ = maxρ δmaj (Dp,d
(ρ), ωn ) = 0, guaranteed by Theorems 1 and 2.

5

Compatible-Marginal Spin Alignment for Arbitrary Q ≥ 0
and All-n One-Body Alignment

We now address the open problem of [16, Section 4]: proving an all-n, all-dimension (d ≥ 2)
one-body alignment theorem for flat-tail qudit states together with a short affine-cone proof for
structured arbitrary-Q three-qubit compatible measures (complementing the contemporaneous
Zenodo preprint of Zhang and Wang [22]).
For an arbitrary qubit state Q ∈ S(C2 ), by local unitary invariance we take Q = diag(q, 1−q)
with q ∈ [1/2, 1] and maximal eigenvector |q1 ⟩ = |0⟩, obeying the exact affine cone decomposition
Q = (2q − 1)|0⟩⟨0| + (1 − q)I2 ,

2q − 1 ≥ 0,

1 − q ≥ 0.

(10)

More generally, a d-dimensional state Q is flat-tail if λ(Q) = (q0 , q1 , . . . , q1 ) with q0 ≥ q1 ≥ 0
and q0 + (d − 1)q1 = 1 (covering every qubit state d = 2 and every depolarized pure state
Dp,d (|0⟩⟨0|) for 0 ≤ p ≤ 1).
Lemma 1 (Blockwise alignment monotonicity). Let d ≥ 2, M ≥ 1, u ∈ Rd≥0 with d−1
i=0 ui = 1,
d
M
c = (c0 , . . . , cd−1 ) ∈ R≥0 with c0 ≥ c1 ≥ · · · ≥ cd−1 , and v, x, y ∈ R≥0 such that v = v ↓ , y = y ↓ ,
and x ⪯ y. Letting e0 = (1, 0, . . . , 0) ∈ Rd , we have
P

u ⊗ v + c ⊗ x ⪯ e0 ⊗ v + c ⊗ y.

(11)

Proof. Step 1 (u → e0 ). Writing u = d−1
k=0 uk ek , convexity of majorization reduces u⊗v+c⊗x ⪯
e0 ⊗v+c⊗x to showing ek ⊗v+c⊗x ⪯ e0 ⊗v+c⊗x for each k ∈ {1, . . . , d−1}. These two vectors
agree identically on all blocks i ∈
/ {0, k}. On blocks 0 and k, at each coordinate j ∈ {1, . . . , M },
the pair (c0 xj , vj +ck xj ) has the same sum as (vj +c0 xj , ck xj ), and since c0 ≥ ck and vj , xj ≥ 0,
both c0 xj ≤ vj + c0 xj and vj + ck xj ≤ vj + c0 xj . Thus (c0 xj , vj + ck xj ) ⪯ (vj + c0 xj , ck xj ) for
P

9


every j. Direct-sum monotonicity gives ek ⊗ v + c ⊗ x ⪯ e0 ⊗ v + c ⊗ x, and convexity completes
Step 1.
P
Step 2 (x → y). By Birkhoff–von Neumann, x = σ rσ Pσ y is a convex combination of
permutations of y. By convexity of majorization, it suffices to show e0 ⊗ v + c ⊗ (Pσ y) ⪯
e0 ⊗ v + c ⊗ y for every σ ∈ SM . On every block i ≥ 1, ci Pσ y is a permutation of ci y (identical
multiset). On block i = 0, since v and c0 y are both non-increasing, Hardy–Littlewood–Pólya
gives v + c0 Pσ y ⪯ v + c0 y. Direct-sum monotonicity yields (11).
Theorem 3 (Arbitrary-Q compatible-marginal spin alignment and all-n one-body alignment).
Let Q ∈ S(Cd ) have maximal eigenvector |0⟩.
(a) (All-n symmetric one-body alignment for flat-tail qudit Q) For every n ≥ 1, every
d ≥ 2, every flat-tail state Q = diag(q0 , q1 , . . . , q1 ) on Cd (including every qubit state d = 2),
and any (not necessarily compatible) single-party states ρ1 , . . . , ρn ∈ S(Cd ),
n
X

ρj ⊗ Q⊗[n]\{j} ⪯

j=1

n
X

|0⟩⟨0|j ⊗ Q⊗[n]\{j} .

j=1

(b) (Arbitrary-weight three-qubit one-body alignment) For d = 2, any qubit state Q =
diag(q, 1 − q) (q ∈ [1/2, 1]), any non-negative weights w1 , w2 , w3 ≥ 0, and any states
ρA , ρB , ρC ∈ S(C2 ),
w1 ρA ⊗ QB ⊗ QC + w2 QA ⊗ ρB ⊗ QC + w3 QA ⊗ QB ⊗ ρC
⪯ w1 |0⟩⟨0|A ⊗ QB ⊗ QC + w2 QA ⊗ |0⟩⟨0|B ⊗ QC + w3 QA ⊗ QB ⊗ |0⟩⟨0|C .
(c) (Arbitrary-weight three-qubit two-body compatible alignment for arbitrary Q)
For d = 2, any qubit state Q = diag(q, 1 − q) (q ∈ [1/2, 1]), any non-negative weights
a, b, c ≥ 0, and any global three-qubit state ρABC ∈ S((C2 )⊗3 ),
aρAB ⊗ QC + bρAC ⊗ QB + cQA ⊗ ρBC
⪯ a|00⟩⟨00|AB ⊗ QC + b|00⟩⟨00|AC ⊗ QB + cQA ⊗ |00⟩⟨00|BC .
(d) (Full eight-subset three-qubit compatible alignment for co-monotone and symmetric measures) Let d = 2, Q = diag(q, 1 − q) with q ∈ [1/2, 1], and let µ be any
probability measure on 2{A,B,C} which (after relabeling the three qubits if necessary) satisfies
µA ≥ µB ≥ µC ≥ 0,

µAB ≥ µAC ≥ µBC ≥ 0,

(µB + µC )q ≥ µA (1 − q).

(12)

In particular, (12) holds automatically for every permutation-invariant measure (µI = µ|I| )
and every co-monotone measure with µA ≤ µB +µC . Then for every global three-qubit state
ρABC ∈ S((C2 )⊗3 ),
c

µI ρI ⊗ Q⊗I ⪯

X
I⊆{A,B,C}

X

c

µI |0⟩⟨0|⊗I ⊗ Q⊗I .

I⊆{A,B,C}

Proof. Part (a). We induct on n ≥ 1 (n = 1 is ρ1 ⪯ |0⟩⟨0|). Assume λ(X (n−1) ) ⪯ λ(T (n−1) )
P
P
for X (n−1) := nj=2 ρj ⊗ Q⊗{2,...,n}\{j} and T (n−1) := nj=2 |0⟩⟨0|j ⊗ Q⊗{2,...,n}\{j} . Splitting
off system 1 gives X (n) = ρ1 ⊗ Q⊗(n−1) + Q ⊗ X (n−1) . Applying the bipartite two-summand
separable Ky Fan theorem of Alhejji [1, Theorem 1.3] (see also [2, Theorem 1.1]) and then
Lemma 1 with u = λ(ρ1 ), c = λ(Q), v = λ(Q⊗(n−1) ), x = λ(X (n−1) ), y = λ(T (n−1) ) yields
λ X (n) ⪯ λ(ρ1 ) ⊗ λ Q⊗(n−1) + λ(Q) ⊗ λ X (n−1) ⪯ e0 ⊗ λ Q⊗(n−1) + λ(Q) ⊗ λ T (n−1) .


10


Because Q = diag(q0 , q1 , . . . , q1 ) is flat-tail, on any computational basis state |z⟩ (z ∈ {0, . . . , d−
1}n−1 ) with Hamming weight w(z) := |{j : zj ̸= 0}|,
n−1−w(z) w(z)
q1 ,

Q⊗(n−1) z,z = q0


n−2−w(z) w(z)
q1

T (n−1) z,z = (n − 1 − w(z)) q0


(taking the second value as 0 for w(z) = n−1). Both are non-increasing in w(z), so Q⊗(n−1) and
T (n−1) share an identical non-increasing basis ordering, and the right-hand side is a coordinate
permutation of λ(T (n) ).
Part (b). For n = 2 with arbitrary w2 , w3 ≥ 0, applying [1, Theorem 1.3] and Lemma 1 to
(2)
(2)
w2 ρB ⊗ QC + QB ⊗ (w3 ρC ) yields λ(Xw2 ,w3 ) ⪯ λ(Tw2 ,w3 ), since w2 QC and w3 |0⟩⟨0|C are both
ordered as (|0⟩, |1⟩). For n = 3, applying [1, Theorem 1.3] and Lemma 1 to w1 ρA ⊗ Q⊗2 + QA ⊗
(2)
(3)
(2)
Xw2 ,w3 gives λ(Xw ) ⪯ e0 ⊗ λ(w1 Q⊗2 ) + λ(Q) ⊗ λ(Tw2 ,w3 ). On (|00⟩, |01⟩, |10⟩, |11⟩), w1 Q⊗2 has
(2)
diagonal w1 (q 2 , q(1 − q), q(1 − q), (1 − q)2 ) while Tw2 ,w3 has ((w2 + w3 )q, w2 (1 − q), w3 (1 − q), 0).
Since q ≥ 1 − q and Q⊗2 ties on |01⟩ and |10⟩, ordering (|01⟩, |10⟩) according to max(w2 , w3 )
simultaneously sorts both operators non-increasingly, closing the proof.
Part (c). Assume a ≥ b ≥ c ≥ 0. Using (10), write H2 (Q) = (2q − 1)A + (1 − q)B, where
A := aρAB ⊗|0⟩⟨0|C +bρAC ⊗|0⟩⟨0|B +c|0⟩⟨0|A ⊗ρBC ,

B := aρAB ⊗IC +bρAC ⊗IB +cIA ⊗ρBC .

Let TA := (a+b+c)|000⟩⟨000| and TB := a|00⟩⟨00|AB ⊗IC +b|00⟩⟨00|AC ⊗IB +cIA ⊗|00⟩⟨00|BC .
First, A ≥ 0 with Tr A = a + b + c, whereas TA is rank one with eigenvalue a + b + c, so A ⪯ TA .
Second, B ⪯ TB follows from Song and Chen [16, Proposition 3] (extended by homogeneity
from a+b+c = 1 to arbitrary a, b, c ≥ 0). For convenience we recall its short proof (relying on [3,
Corollary IV.10] and [10]): writing B = (a − b)(ρAB ⊗ IC ) + (b − c)(ρAB ⊗ IC + ρAC ⊗ IB ) + cX3
with X3 := ρAB ⊗ IC + ρAC ⊗ IB + IA ⊗ ρBC , the first two pieces are majorized by their
aligned targets via ρAB ⪯ |00⟩⟨00| and [3, Corollary IV.10] (and convexity from pure to mixed
marginals). For X3 , by convexity of Ky Fan sums it suffices to take a pure global state ρ = |ψ⟩⟨ψ|
with local minimal eigenvalues rA , rB , rC ∈ [0, 1/2] obeying the polygon inequalities (2). The
spin-flip identity ρe := σy⊗3 ρT σy⊗3 = (Tr(·)I2 − id)⊗3 (ρ) ≥ 0 gives X3 = D + (ρ + ρe), where
D := ρA ⊗IBC +IA ⊗ρB ⊗IC +IAB ⊗ρC −I8 is diagonal with minimal entry h8 = rA +rB +rC −1.
Setting δ := max(1 − (rA + rB + rC ), 0), Weyl monotonicity gives λi (X3 ) ≥ hi (i ≤ 7) and
λ8 (X3 ) ≥ max(h8 , 0) = h8 + δ. Moreover, by (2) and ri ≤ 1/2, every diagonal entry of D except
2−(rA +rB +rC ) is at most 1, while 2−(rA +rB +rC ) ≤ 1+δ; hence Kr (D) ≤ r+δ for r ∈ {1, 2, 3}.
With Tr D = 4 and Tr X3 = 6, this yields Kr (X3 ) ≤ 6 − (4 − Kr (D) + δ) ≤ r + 2 = Kr (TX3 )
(r = 1, 2, 3) and Kr (X3 ) ≤ 6 = Kr (TX3 ) (r ≥ 4), proving B ⪯ TB .
Finally, ordering the computational basis as
B = (|000⟩, |001⟩, |010⟩, |100⟩, |011⟩, |101⟩, |110⟩, |111⟩),
the targets TA = diag(a + b + c, 0, 0, 0, 0, 0, 0, 0) and TB = diag(a + b + c, a, b, c, 0, 0, 0, 0) are
both non-increasing along B. Since 2q − 1 ≥ 0 and 1 − q ≥ 0, Ky Fan subadditivity gives
Km H2 (Q) ≤ (2q − 1)Km (A) + (1 − q)Km (B)


≤ (2q − 1)Km (TA ) + (1 − q)Km (TB )
= Km (2q − 1)TA + (1 − q)TB = Km (T2,Q )


for every m ∈ {1, . . . , 8}.
Part (d). Decompose Hµ,Q (ρ) = L0 + L1 + L2 + L3 into 0-, 1-, 2-, and 3-body layers with
aligned targets T0 , T1 , T2 , T3 . We have L0 = T0 , L3 ⪯ T3 , L1 ⪯ T1 by Part (b), and L2 ⪯ T2 by
Part (c). Along B with q̄ := 1 − q ∈ [0, q],
T0 : µ∅ q 3 , q 2 q̄, q 2 q̄, q 2 q̄, q q̄ 2 , q q̄ 2 , q q̄ 2 , q̄ 3 ,


T1 : (µA + µB + µC )q 2 , (µA + µB )q q̄, (µA + µC )q q̄, (µB + µC )q q̄, µA q̄ 2 , µB q̄ 2 , µC q̄ 2 , 0 ,


T2 : (µAB + µAC + µBC )q, µAB q̄, µAC q̄, µBC q̄, 0, 0, 0, 0 ,


T3 : µABC , 0, 0, 0, 0, 0, 0, 0 .


11


Under (12), all four targets are simultaneously non-increasing along B (with the critical weight1/weight-2 transition (µB + µC )q q̄ ≥ µA q̄ 2 guaranteed precisely by (µB + µC )q ≥ µA q̄). Ky Fan
P
subadditivity yields Km (Hµ,Q (ρ)) ≤ 3k=0 Km (Tk ) = Km (Tµ,Q ) for all m ∈ {1, . . . , 8}.

6

Exact Z3 -Cyclic Counterexamples to Unconstrained Strong
Spin Alignment

We now construct an exact Z3 -cyclic family of counterexamples to the unconstrained strong spin
alignment conjecture [3]. For three qubits with Q = diag(q, 1 − q) (q ∈ [1/2, 1)) and uniform
two-body weights, consider
H(q) :=


1
|ψAB ⟩⟨ψAB | ⊗ QC + |ψAC ⟩⟨ψAC | ⊗ QB + QA ⊗ |ψBC ⟩⟨ψBC | ,
3

(13)

1−q 1−q
whose aligned target has sorted eigenvalues (q, 1−q
3 , 3 , 3 , 0, 0, 0, 0) and K3 (Haligned (q)) =
2
(2 + q)/3. For real (a, b, c) ̸= (0, 0, 0) with N := a + 2b2 + c2 > 0, define


1
|ψa,b,c ⟩ := √ a|00⟩ + b|01⟩ − b|10⟩ + c|11⟩ ,
N

sw
|ψa,b,c
⟩ := SWAP|ψa,b,c ⟩,

(14)

sw ⟩ on AC (cyclically on (A, B), (B, C), (C, A)).
and place |ψa,b,c ⟩ on AB and BC, and |ψa,b,c

Lemma 2 (Exact Z3 -cyclic block diagonalization). For any (a, b, c) ∈ R3 \ {0} with N =
a2 + 2b2 + c2 and any q ∈ [1/2, 1], the operator 3N Ha,b,c (q) commutes with the cyclic shift
C|ijk⟩ = |jki⟩ and splits orthogonally into:
(i) A 4 × 4 trivial-irrep block M0 of rank at most 2, with exact eigenvalues
µ1 = q(3a2 + c2 ),

µ4 = (1 − q)(a2 + 3c2 ),

0,

0;

(ii) Two unitarily equivalent 2 × 2 nontrivial-irrep blocks Mω (ω = e±2πi/3 ), each with exact
trace and determinant
trω = (1 − q)a2 + qc2 + 3b2 ,

det = q(1 − q)(ac − 3b2 )2 ,
ω

√ 
and doubly degenerate eigenvalues µ± = 21 trω ± rad , where rad := tr2ω −4 detω .
Setting R(q) := (2 + q)N − (µ1 + trω ) = (1 − q)a2 + (1 + 2q)b2 + (2 − q)c2 ≥ 0 (strictly positive
on [1/2, 1)), the exact algebraic identity


rad −R(q)2 = 4(q − 1) a2 b2 (q − 1) + a2 c2 − 6ab2 cq + (8q − 2)b4 + b2 c2 (q + 1) + c4


(15)

holds identically. Whenever rad −R(q)2 > 0, we have K3 (Ha,b,c (q)) > K3 (Haligned (q)).
Proof. In the Z3 -Fourier basis of C8 , the trivial irrep (ω = 1) spanned by |000⟩, √13 (|001⟩ +

|010⟩ + |100⟩), √13 (|011⟩ + |110⟩ + |101⟩), |111⟩ decouples into two 2 × 2 subblocks of rank at
most 1:
!
√ !


√ 
a
3a √
q
(1 − q) √
3a c ,
a
3c ,
c
3c
yielding eigenvalues q(3a2 + c2 ), (1 − q)(a2 + 3c2 ), 0, 0. On the ω = e±2πi/3 irreps spanned
by √13 (|001⟩ + ω|010⟩ + ω 2 |100⟩) and √13 (|011⟩ + ω|110⟩ + ω 2 |101⟩), using ω + ω 2 = −1 and
|1 − ω|2 = 3, the two blocks are complex conjugates (hence unitarily equivalent) with diagonal
entries (1 − q)a2 + 3b2 q and qc2 + 3b2 (1 − q) and squared off-diagonal modulus 3b2 (a(1 − q) +
cq)2 . Direct algebra simplifies the determinant to detω = q(1 − q)(ac − 3b2 )2 . Since µ1 and
µ+ (multiplicity 2) correspond
to three pairwise orthogonal eigenvectors, K3 (3N Ha,b,c (q)) ≥
√
µ1 + 2µ+ = µ1 + trω + rad. Because R(q) ≥ 0 for all q ∈ [1/2, 1], rad −R(q)2 > 0 implies
√
rad > R(q), hence µ1 + 2µ+ > (2 + q)N . Expanding tr2ω −4 detω −R(q)2 gives (15).
12


√
Theorem 4 (Universal refutation, exact rational spectrum, Q( 2) witness, and catalytic Rényi
proof).
(a) (Universal single-state integer refutation for all n ≥ 3, d ≥ 2, and all nonpure Q) Taking (a, b, c) = (6, 2, 1) (N = 45), the single fixed integer state |ψ(6,2,1) ⟩ =
√1 (6|00⟩ + 2|01⟩ − 2|10⟩ + |11⟩) satisfies, for every q ∈ [1/2, 1),
45
R(q) = 42 − 29q > 0,

rad(q) − R(q)2 = 12(1 − q)(45 − 44q) > 0,

so K3 (H(6,2,1) (q)) > K3 (Haligned (q)) strictly for every q ∈ [1/2, 1). Embedding |ψ(6,2,1) ⟩
into the top-two eigenspace of any non-pure state Q ∈ S(Cd ) (d ≥ 2) and tensoring with
|0⟩⊗(n−3) refutes the unconstrained strong spin alignment conjecture for every n ≥ 3, every
d ≥ 2, and every non-pure state Q.
(b) (Exact rational-spectrum counterexample at q = 1/2) Taking (a, b, c) = (5, 2, 1)
(N = 34) at Q = I2 /2, the integer matrix M := 204 H(5,2,1) (1/2) admits the explicit
pairwise orthogonal integer eigenbasis of Table 2, yielding the exact rational spectrum
λ H(5,2,1) (1/2) =


19 49 49 7
1
1
,
,
,
,
,
, 0, 0 ,
51 204 204 51 204 204


1
29
and exact rational violation K3 − 65 = 51
≈ 0.019608 (18.4
with exact Ky Fan sum K3 = 34
times larger than [16]).
√
(c) (Exact Q( 2) witness at q = 1/2 and catalytic Rényi proof) Taking

|ψ⋆ ⟩ := cos2
√

i.e., a = 2+4 2 , b =
λ H⋆ (1/2) =


π
π
π
|00⟩ + sin
cos
8
8
8

 

 

 

|01⟩ − |10⟩ + sin2


π
|11⟩,
8

 

√

√
2
2− 2
(N = 1), the operator H⋆ (1/2) has exact spectrum
4 , c=
4

!
√
√
√
√
√
√
3+ 2 3+2 2 3+2 2 3− 2 3−2 2 3−2 2
,
,
,
,
,
, 0, 0 ,
12
24
24
12
24
24
√

√

2−4
attaining K3 (H⋆ (1/2)) = 2+4 2 ≈ 0.853553 > 65 , with exact gap 3 12
≈ 0.020220 (19.0
times larger than [16] and 3.74 times larger than [2, Example 4.1]). Moreover, tensoring
with the two-level catalyst c = (2/3, 1/3) restores strict majorization (meaning majorization
between spectrally inequivalent distributions, with strict inequality across ranks 1 ≤ m ≤ 11
and equality at ranks 12 ≤ m ≤ 16):

λ H⋆ (1/2) ⊗


2 1

,

3 3

≺strict λ Haligned (1/2) ⊗


2 1

, ,
3 3

(16)

and consequently Sα (H⋆ (1/2)) > Sα (Haligned (1/2)) strictly for every continuous Rényi order
α ∈ (0, ∞].
Proof. Part (a). Substituting (a, b, c) = (6, 2, 1) into Lemma 2 gives N = 45, R(q) = 42 − 29q >
0, detω = 36q(1 − q), and rad(q) − R(q)2 = 12(1 − q)(45 − 44q) > 0 for all q ∈ [1/2, 1). For
lifting to any d ≥ 2 and any non-pure state Q = diag(q1 , q2 , . . . , qd ) (q1 ≥ q2 ≥ · · · ≥ qd ≥ 0,
q1 < 1, hence q2 > 0), set s := q1 +q2 > 0 and q := q1 /s ∈ [1/2, 1). Embedding |ψ(6,2,1) ⟩ into the
four-dimensional tensor-product subspace span{|0⟩, |1⟩}⊗2 spanned by two leading eigenvectors
of Q leaves span{|0⟩, |1⟩}⊗3 invariant with restriction sH(6,2,1) (q), while K3 (Haligned (Q)) =
q1 + 32 q2 = s(q + 2(1−q)
3 ); hence K3 (H(Q)) ≥ sK3 (H(6,2,1) (q)) > K3 (Haligned (Q)). For any n ≥ 3,
supporting µ uniformly on [n] \ {1}, [n] \ {2}, [n] \ {3} and tensoring with |0⟩⊗(n−3) yields
H (n) = H (3) ⊗ |0⟩⟨0|⊗(n−3) and preserves all nonzero eigenvalues identically.
13


Table 2: Complete orthogonal integer eigenbasis of M = 204 H(5,2,1) (1/2) (Theorem 4(b)), certified directly on the 8×8 matrix in Lean 4.36.0 (SpinAlignment/CyclicCounterexample.lean).
λk (M )

λk (H)

Explicit integer eigenvector ek ∈ Z8

76
49
49
28
1
1
0
0

19/51
49/204
49/204
7/51
1/204
1/204
0
0

(15, 0, 0, 1, 0, 1, 1, 0)
(0, −2, 1, −1, 1, 1, 0, 0)
(0, 0, 3, −1, −3, −1, 2, 0)
(0, 5, 5, 0, 5, 0, 0, 3)
(0, 2, −1, −3, −1, 3, 0, 0)
(0, 0, −1, −1, 1, −1, 2, 0)
(−1, 0, 0, 5, 0, 5, 5, 0)
(0, −1, −1, 0, −1, 0, 0, 5)

∥ek ∥2
228
8
24
84
24
8
76
28

Table 3: Comparison of three-qubit two-body unconstrained counterexamples at Q = I2 /2
(aligned target K3 = 5/6 ≈ 0.833333, von Neumann entropy S(Haligned ) = 1.792481 bits).
Construction

Form

K3 (H)

K3 − 5/6

S(H) (bits)

Song and Chen [16]
Num.
0.834400
+0.001067
Alhejji and Kelson-Packer [2, Ex. 4.1] (prod.) Num.
0.838739
+0.005405
This work: |ψ(6,2,1) ⟩ (universal q < 1)
Closed 0.851141
+0.017808
This work: |ψ(5,2,1) ⟩√(rational spec.)
Q
29/34
1/51
≈ +0.019608
√
√
√
This work: |ψ⋆ ⟩ (Q( 2) witness)
Q( 2) (2 + 2)/4 (3 2 − 4)/12 ≈ +0.020220

2.064486
1.880837
1.937030
1.987670
2.010231

Part (b). Substituting (a, b, c) = (5, 2, 1) and q = 1/2 into Lemma 2 gives µ1 = 38, µ4 = 14,
trω = 25, detω = 49/4, and rad = 576 = 242 . Multiplying 3 · 34 · H(5,2,1) (1/2) by 2 produces the
integer matrix M = 204 H(5,2,1) (1/2) with eigenvalues (76, 49, 49, 28, 1, 1, 0, 0) and the explicit
orthogonal integer eigenbasis in Table 2 (independently verified by direct matrix multiplication
in Lean 4.36.0). Dividing by
204 yields
K3 = 174/204
= 29/34 = 5/6 + 1/51.
√
√
√
√
2+ 2
2
2− 2
Part (c). With a = 4 , b = 4 , c = 4 and q = 1/2, we have N = 1, a2 = 3+28 2 ,
√

√

√

c2 = 3−28 2 , b2 = 18 , and ac − 3b2 = − 41 . Lemma 2 gives µ1 = 3+4 2 , µ4 = 3−4 2 , trω = 34 ,
√

1
detω = 64
, rad = 12 , and µ± = 3±28 2 . Dividing by 3 yields the stated spectrum (equivalently
√
√
certified directly on the 8 × 8 matrix 96 H⋆ (1/2) over Z[ 2] in Lean 4.36.0), with K3 = 2+4 2
√

2−4
> 0 since 18 > 16.
and gap 3 12
For catalytic majorization (16), scale both 16-entry product spectra by 72:

72 λ(Haligned ) ⊗
72 λ(H⋆ ) ⊗


2 1 ↓
= (24, 12, 8, 8, 8, 4, 4, 4, 0, 0, 0, 0, 0, 0, 0, 0),
3, 3
√
√
√
√
√
√

2 1 ↓
= (12 + 4 2, 6 + 4 2, 6 + 4 2, 6 + 2 2, 12 − 4 2, 3 + 2 2,
3, 3

√
√
√
√
√
√
3 + 2 2, 6 − 2 2, 6 − 4 2, 6 − 4 2, 3 − 2 2, 3 − 2 2, 0, 0, 0, 0).

The first eleven cumulative differences 72 Km (Haligned ⊗ c) − Km (H⋆ ⊗ c) are


√
√
√
√
√
√
12 − 4 2, 18 − 8 2, 20 − 12 2, 22 − 14 2, 18 − 10 2, 19 − 12 2,
√
√
√
√
√
20 − 14 2, 18 − 12 2, 12 − 8 2, 6 − 4 2, 3 − 2 2,
√
all strictly positive in Z[ 2] (smallest ratio 202 = 400 > 392 = 2 · 142 ), while ranks m =
12, . . . , 16 vanish identically. Since Rényi entropies Sα (α ∈ (0, ∞)) are additive under tensor
products and strictly Schur-concave on non-equivalent distributions, (16) implies Sα (H
(1/2)) >
√⋆
3+ 2
Sα (Haligned (1/2)) for all α ∈ (0, ∞), while α = ∞ follows from λ1 (H⋆ ) = 12 < 12 =
λ1 (Haligned ).

14


Remark 2. Unconstrained numerical search over triples√of two-qubit pure states at q = 1/2
consistently terminates at K3 (H) ≈ 0.85355339 = (2 + 2)/4, suggesting that |ψ⋆ ⟩ may be a
global maximizer of K3 (H) at q = 1/2, though proving global optimality over all unconstrained
triples remains open.

7

Full Eight-Subset Unconstrained K2 Alignment and HigherDimensional Obstructions

We now prove that two-body unconstrained K2 alignment is equivalent to four-qubit linear negativity monogamy at ρD = I2 /2, and we combine Tripodo’s sharp spectral sharing theorem [19]
with a simplex-box Loewner argument to prove full eight-subset, arbitrary-weight unconstrained
three-qubit K2 alignment, establishing unconditionally that k = 3 is the exact sharp first Ky
Fan violation rank for the full unconstrained three-qubit problem. We also record the d ≥ 3
obstruction for trace-only reduction-map Weyl truncation.
Proposition 5 (Full eight-subset unconstrained K2 alignment, negativity duality, and reduction-map positivity).
(a) (Two-body K2 negativity-monogamy duality and full eight-subset unconstrained
K2 alignment) The uniform two-body bound
K2 |ψ1 ⟩⟨ψ1 |AB ⊗IC +|ψ2 ⟩⟨ψ2 |AC ⊗IB +IA ⊗|ψ3 ⟩⟨ψ3 |BC ≤ 4

∀ unit |ψ1 ⟩, |ψ2 ⟩, |ψ3 ⟩ ∈ C4
(17)
is logically equivalent to the four-qubit linear negativity monogamy inequality


N (ρAD ) + N (ρBD ) + N (ρCD ) ≤

1
2

(18)

for every pure four-qubit state |ΨABCD ⟩ ∈ (C2 )⊗4 whose focus marginal is maximally mixed
TX
(ρD = I2 /2), where N (σXD ) := 21 (∥σXD
∥1 − 1) is the bipartite negativity. Furthermore,
combining the sharp spectral sharing law of Tripodo [19, Theorem 1] with a simplex-box
Loewner bound yields full eight-subset, arbitrary-weight unconstrained three-qubit K2 alignment: for every probability distribution µ on 2{A,B,C} , every qubit state Q = diag(q, 1 − q)
(q ∈ [1/2, 1]), and every independent tuple of subset states (ρI )I⊆{A,B,C} ,
K2 Hµ,Q ({ρI }) ≤ K2 (Tµ,Q ).

(19)


In particular, since the elementary first Ky Fan bound K1 (Hµ,Q ({ρI })) ≤
I µI ∥ρI ⊗
P
c
c
Q⊗I ∥∞ ≤ I µI q |I | = ⟨000|Tµ,Q |000⟩ = K1 (Tµ,Q ) also holds universally, k = 3 is unconditionally the exact sharp first Ky Fan rank at which the full eight-subset unconstrained
three-qubit strong spin alignment conjecture fails.
P

(b) (Universal all-n, all-d reduction-map positivity [11, 21, 6]) For every d ≥ 2 and
n ≥ 1, let Rd (M ) := (Tr M )Id − M be the reduction map [11] and Ad (M ) := (Tr M )Id −
M T the antisymmetric Werner–Holevo map [21]. Then Ad is completely positive with
unnormalized Choi operator Id2 −SWAPd = 2Pasym ≥ 0, and for every state ρ ∈ S((Cd )⊗n ),
⊗n T
R⊗n
d (ρ) = Ad (ρ ) =

X

(−1)|I| ρI ⊗ II c ≥ 0,

n
Tr R⊗n
d (ρ) = (d − 1) .


(20)

I⊆[n]

Proof. Part (a), equivalence (17) ⇐⇒ (18). By the variational characterization of K2 , (17)
holds if and only if every rank-2 orthogonal projector Π on (C2 )⊗3 satisfies λmax (TrC Π) +
λmax (TrB Π) + λmax (TrA Π) ≤ 4. Setting ρABC := 12 Π and purifying with a qubit D to a pure
state |ΨABCD ⟩ with ρD = I2 /2, Schmidt duality gives spec(ρAB ) = spec(ρCD ) (and cyclically),
15


so (17) is equivalent to λmax (ρAD ) + λmax (ρBD ) + λmax (ρCD ) ≤ 2 over all pure four-qubit
states with ρD = I2 /2. For any two-qubit state σXD with σD = I2 /2, applying σy M T σy =
(Tr M )I2 − M to X yields
1
TX
(σy ⊗ ID ) σXD
(σy ⊗ ID ) = IX ⊗ σD − σXD = IXD − σXD .
2

(21)

TX
Thus the eigenvalues of σXD
are 12 − λj (σXD ) (j = 1, 2, 3, 4); at most one λj can exceed 1/2,
P
giving the exact identity N (σXD ) = (λmax (σXD ) − 12 )+ . Comparing 3i=1 λmax (ρXi D ) ≤ 2
P
with 3i=1 N (ρXi D ) ≤ 1/2: if all three λmax ≥ 1/2, both inequalities coincide identically; if
exactly one satisfies λmax (ρCD ) < 1/2, then [3, Corollary IV.10] already gives λmax (ρAD ) +
λmax (ρBD ) ≤ 3/2, so both inequalities hold automatically; if at least two are < 1/2, then
P
P
λmax ≤ 1 immediately implies both λmax < 2 and N ≤ 1/2. Hence (17) ⇐⇒ (18).
Part (a), full eight-subset proof of (19). Write Q = diag(q, r) with r := 1 − q ∈ [0, q], and
index the three qubits by i ∈ {1, 2, 3} with complements ic := {1, 2, 3} \ {i}. Let Π be an
arbitrary rank-2 orthogonal projector on (C2 )⊗3 , and define

pi := λmax (Tri Π) − 1 + ∈ [0, 1],

si := λmax (Tric Π) − 1 ∈ [0, 1]


(i = 1, 2, 3).

(Note Tr(Tric Π) = 2 on C2 forces λmax (Tric Π) ∈ [1, 2], so si ∈ [0, 1].) These six numbers satisfy
three universal bounds:
P
(i) 3i=1 pi ≤ 1: purifying ρ123 = 21 Π to |Ψ123D ⟩ with ρD = I2 /2 gives pi = (2λmax (ρiD ) − 1)+ ,
P
so 3i=1 pi ≤ 1 holds by Tripodo [19, Theorem 1].
(ii) pi + si ≤ 1 for each i ∈ {1, 2, 3}: if λmax (Tri Π) ≤ 1 then pi = 0 and si ≤ 1; otherwise
for any unit |ψic ⟩ ∈ C4 and |ϕi ⟩ ∈ C2 , the operators |ψic ⟩⟨ψic | ⊗ Ii and Iic ⊗ |ϕi ⟩⟨ϕi | act
on disjoint subsystems and commute, with sum spectrum (2, 1, 1, 1, 1, 0, 0, 0) and K2 = 3,
giving λmax (Tri Π) + λmax (Tric Π) ≤ 3, i.e., pi + si ≤ 1.
P
(iii) 3i=1 si ≤ 2: for any unit vectors |ϕ1 ⟩, |ϕ2 ⟩, |ϕ3 ⟩ ∈ C2 , the three single-qubit projectors
|ϕ1 ⟩⟨ϕ1 | ⊗ I23 , I1 ⊗ |ϕ2 ⟩⟨ϕ2 | ⊗ I3 , and I12 ⊗ |ϕ3 ⟩⟨ϕ3 | commute pairwise; their sum has
P
P
spectrum (3, 2, 2, 2, 1, 1, 1, 0) and K2 = 5, giving 3i=1 λmax (Tric Π) ≤ 5, i.e., 3i=1 si ≤ 2.
P
P
P
Because pi ≤ 1 − si for each i, 3i=1 pi ≤ 1, and 3i=1 (1 − si ) = 3 − 3i=1 si ≥ 1, the box
Q3
3
i=1 [pi , 1 − si ] intersects the probability simplex ∆3 := {z ∈ R≥0 : z1 + z2 + z3 = 1}: pick any
z = (z1 , z2 , z3 ) ∈ ∆3 with pi ≤ zi ≤ 1 − si for i = 1, 2, 3.
Now bound each of the eight terms of Tr(Π Hµ,Q ({ρI })) in terms of z:
• Tr(Π ρ123 ) ≤ Tr ρ123 = 1, and Tr(Π Q⊗3 ) ≤ K2 (Q⊗3 ) = q 3 + q 2 r.
• For each two-body term ρic ⊗ Qi , using Qi = (q − r)|0⟩⟨0|i + rIi gives
Tr Π(ρic ⊗ Qi ) ≤ (q − r) · 1 + rλmax (Tri Π) ≤ (q − r) + r(1 + pi ) = q + rpi ≤ q + rzi .


c

• For each one-body term ρi ⊗ Q⊗i , observe the exact Loewner upper bound Q ⊗ Q =
diag(q 2 , qr, qr, r2 ) ≤ diag(q 2 , qr, qr, qr) = q(q − r)|00⟩⟨00| + qrI4 (since r2 ≤ qr). Consequently,
c

Tr Π(ρi ⊗ Q⊗i ) ≤ q(q − r) · 1 + qrλmax (Tric Π) = q 2 + qrsi ≤ q 2 + qr(1 − zi ).


Summing all eight weighted bounds yields an affine function of z ∈ ∆3 :
Tr Π Hµ,Q ({ρI }) ≤ µ∅ (q 3 + q 2 r) + µ123 +


3
X
i=1

µi q 2 + qr(1 − zi ) +


3
X

µic (q + rzi ).

i=1

An affine function on ∆3 attains its maximum at one of the three vertices z = ek (k ∈ {1, 2, 3}).
Letting |u1 ⟩ = |100⟩, |u2 ⟩ = |010⟩, |u3 ⟩ = |001⟩ denote the three weight-1 computational basis

16


states, direct evaluation at vertex z = ek shows that every single term equals ⟨000|(|0⟩⟨0|⊗I ⊗
c
c
Q⊗I )|000⟩ + ⟨uk |(|0⟩⟨0|⊗I ⊗ Q⊗I )|uk ⟩. Therefore,
Tr Π Hµ,Q ({ρI }) ≤ max


k∈{1,2,3}


⟨000|Tµ,Q |000⟩ + ⟨uk |Tµ,Q |uk ⟩ ≤ K2 (Tµ,Q ),

since |000⟩ ⊥ |uk ⟩. Taking the maximum over all rank-2 projectors Π proves (19).
P
Part (b). The unnormalized Choi matrix of Ad is di,j=1 |i⟩⟨j| ⊗ (δij Id − |j⟩⟨i|) = Id2 −
T
T
SWAPd = 2Pasym ≥ 0, so A⊗n
d is completely positive. Since ρ ≥ 0 and Rd (M ) = Ad (M ), we
obtain (20) (recovering the universal-state-inversion positivity of [6, Eq. (5)]).
Remark 3 (Sharp saturators, necessity of ρD = I2 /2, and the d ≥ 3 GHZ obstruction). Two
structural features highlight the tightness of Proposition 5:
(i) Letting |W3 ⟩ = √13 (|001⟩ + |010⟩ + |100⟩), the rank-2 orthogonal projector ΠV =

1
|000⟩⟨000| + |W
√ 3 ⟩⟨W3 | (whose
√ normalized state 2 ΠV purifies to the pure four-qubit
state |Ψt ⟩ = t|000⟩|1⟩ + 1 − t|W3 ⟩|0⟩ at t = 1/2, with ρD = I2 /2) saturates (17)
and (18) symmetrically with λmax (TrX ΠV ) = 4/3 and N (ρXi D ) = 1/6 (unlike the
standard Werner 1 → 3 symmetric cloner [20], whose Choi state is mixed of rank 3).
Moreover, the focus
√ t in |Ψt ⟩ gives
p constraint ρD = I2 /2 is strictly necessary: varying
P3
i=1 N (ρ
√Xi D ) = (1 − t)(1 + 2t) − (1 − t), which peaks at t = (1 + 3)/4 with value
3/(2 + 2 3) ≈ 0.549038 > 1/2 [19, Theorem 8] (whereas quadratic negativity monogamy
holds for all pure tripartite states [15]).
3
(ii) In (20), Tr(R⊗3
d (ρ)) = (d − 1) equals 1 uniquely at d = 2, making the trace-only Weyl
⊗3
truncation of X3 = D + (ρ + R⊗3
d (ρ)) sharp for qubits (Tr(ρ + R2 (ρ)) = 2). At d = 3,
⊗3
1
Tr(R3 (ρ)) = 8, and on |GHZ3 ⟩ = √3 (|000⟩ + |111⟩ + |222⟩) we have D = 0, so trace-only
Weyl truncation yields only the trivial bound Kr (X3 ) ≤ 9 (versus K1 (T3 ) = 3). Extending
compatible two-body alignment to d ≥ 3 thus requires a sharper mechanism than trace-only
truncation of R⊗3
d .

8

Verification Inventory and Open Problems

To ensure complete transparency between machine-checked and analytic claims, Table 4 catalogs
our three open-source verification layers archived at https://github.com/lluiseriksson/d
epolarizing-majorization-spin-alignment-lean4 (tag v1.0.0, MIT license):
1. Zero-float exact script (scripts/verify_zero_float.py):
Uses strictly int, fracti
√
ons.Fraction, and exact Q( 2) arithmetic, guarded by a syntactic AST check AST=(0,
0, 0, 0) and unconditional RuntimeError checks (active even under python -O). Includes
a 4-case LDLT regression suite rejecting indefinite and singular-strict test matrices, and
mechanical multiset and monotonicity verification of both 16-entry catalytic spectra.
2. Adversarial numerical suite (tests/test_adversarial.py): Passes pytest -q -W
error (16 parametrized suites with rtol=0 absolute checks across complex Haar and mixed
states, explicit d = 3 and n = 4 lifting, 200 full eight-subset unconstrained K2 trials, and
the saturating family |Ψt ⟩).
3. Pure-Init Lean 4.36.0 library (lean/SpinAlignment/): Builds cleanly under lake
build –wfail with zero external dependencies, zero sorry, zero Classical.choice, and
zero native_decide; AuditAxioms.lean inspects all 43 public theorems and CI verifies that
only propext and Quot.sound appear. All analytic operator-theory inferences (Schmidt
decomposition, Weyl monotonicity, finite-dimensional spectral theorem, and cited external
results) live in Sections 3–7 rather than inside pure-Init Lean.
Open problems. Three crisp questions remain open: (1) resolving exact output majorization
(1) for n = 3 qutrits (d = 3) and n = 4 qubits (d = 2); (2) extending compatible-marginal spin
17


Table 4: Claim-by-claim verification inventory separating universal Lean 4 theorems, exact
finite certificates, sampled numerical tests, and analytic proofs.
Result

Pure-Init Lean 4.36.0 (43
theorems)

Exact
√ Python (Fraction
/ Q( 2))

Analytic / pytest

Theorem 1 (n = 2,
all d)

Universal list Cauchy–Schwarz,
d-dim MY ≥ diag(λ) core, CP iff,
tail-gap arithmetic, secular
factorization, Ky Fan
combinatorics (18 thms)

Sound LDLT PSD/PD
check on 60 rational
Schmidt cases (d = 2..6)
+ 4 regression tests

Schmidt
decomposition, Weyl
monotonicity,
rigidity (Sec. 3) +
750 pure/mixed
trials

Theorem 2, Cor. 1
(n = 3, d = 2)

Universal 1-qubit spin-flip
coefficient identity, exact n = 3
4-layer binomial identity (2 thms)

Exact 1-qubit basis
duality and 4-layer
target checks

Global transpose
positivity, rigidity,
[18, Lemma 10]
(Sec. 4) + 320 trials
+ 16 duality checks

Lemma 1,
Theorem 3
(compatible)

Universal 2-element
rearrangement, universal
polygon-polytope K1,2,3 (D)
bounds, 8-coord co-monotone
ordering (5 thms)

175 rational polygon grid
points + 12 co-monotone
ordering configs

[1, Thm. 1.3], [16,
Prop. 3],
Birkhoff–vN, HLP
(Sec. 5) + 190 trials

Lemma 2,
Theorem 4 (cyclic)

Exact 8 × 8 eigenbases of
204H(5,2,1) (Z) and 96H⋆
√
(Z[ 2]), universal (6, 2, 1)
refutation ∀q ∈ [1/2, 1) ∩ Q, both
tensor-product matches +
16-rank catalytic check (17 thms)

Exact 9-point charpolys
over Q √
(6 values of q)
and Q( 2), exact
eigenbasis,
multiset-checked 16-rank
catalytic check

Z3 -Fourier blocks,
d ≥ 2 and n ≥ 3
lifting,
Schur-concavity
(Sec. 6) +
d = 3, n = 4 lift tests

Proposition 5 (K2 &
R⊗n
d )

Universal 3-simplex affine vertex
maximum lemma (1 thm)

Exact Pasym (d = 2, 3, 4),
27 × 27 R⊗3
3 (GHZ3 )
PSD, 2-qubit PT identity

Variational K2
duality, Loewner
simplex bound, Choi
positivity (Sec. 7) +
200 full 8-subset K2
+ 100 Haar + |Ψt ⟩
tests

alignment beyond three qubits (to n ≥ 4 qubits or n = 3, d ≥ 3 qudits, where Proposition 5(b)
identifies the GHZ obstruction for trace-only R⊗3
and (3) determining whether
d truncation);
√
2+ 2
|ψ⋆ ⟩ in Theorem 4(c) attains the exact global supremum 4 of K3 (H) over all unconstrained
three-qubit two-body triples at Q = I2 /2.

References
[1] M. A. Alhejji, Refining Ky Fan’s majorization relation with linear programming, Ann.
Henri Poincaré 27, 909–932 (2026), arXiv:2410.18254.
[2] M. A. Alhejji and C. Kelson-Packer, A majorization relation for a sum of two tensor
products of positive semidefinite operators, arXiv:2607.07913 (2026).
[3] M. A. Alhejji and E. Knill, Towards a resolution of the spin alignment problem, Commun.
Math. Phys. 405, 119 (2024), arXiv:2307.06894.
[4] T. Ando, Majorization, doubly stochastic matrices, and comparison of eigenvalues, Linear
Algebra Appl. 118, 163–248 (1989).
[5] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, Vol. 169, Springer, New York
(1997).
18


[6] C. Eltschka, F. Huber, O. Gühne, and J. Siewert, Exponentially many entanglement and
correlation constraints for multipartite quantum states, Phys. Rev. A 98, 052317 (2018),
arXiv:1807.09165.
[7] M. Fannes, B. Haegeman, M. Mosonyi, and D. Vanpeteghem, Additivity of minimal entropy
output for a class of covariant channels, arXiv:quant-ph/0410195 (2004).
[8] A. Fujiwara and T. Hashizume, Additivity of the capacity of depolarizing channels, Phys.
Lett. A 299, 469–475 (2002).
[9] A. W. Harrow and A. Montanaro, Testing product states, quantum Merlin–Arthur games
and tensor optimisation, J. ACM 60, Art. 3 (2013), arXiv:1001.0017.
[10] A. Higuchi, A. Sudbery, and J. Szulc, One-qubit reduced states of a pure many-qubit state:
polygon inequalities, Phys. Rev. Lett. 90, 107902 (2003).
[11] M. Horodecki and P. Horodecki, Reduction criterion of separability and limits for a class
of distillation protocols, Phys. Rev. A 59, 4206–4216 (1999).
[12] C. King, The capacity of the quantum depolarizing channel, IEEE Trans. Inf. Theory 49,
221–229 (2003).
[13] F. Leditzky, D. Leung, V. Siddhu, G. Smith, and J. A. Smolin, Generic nonadditivity of
quantum capacity in simple channels, Phys. Rev. Lett. 130, 200801 (2023).
[14] F. Leditzky, D. Leung, V. Siddhu, G. Smith, and J. A. Smolin, The platypus of the quantum
channel zoo, IEEE Trans. Inf. Theory 69, 3825–3849 (2023).
[15] L. Lyu, Quantum negativity is monogamous, arXiv:2611.40361 (2026).
[16] Z. Song and L. Chen, A counterexample to the strong spin alignment conjecture,
arXiv:2603.25410 (2026).
[17] Z. Song and L. Chen, A counterexample to the strong spin alignment conjecture, J. Math.
Phys. 67, 112202 (2026).
[18] Z. Song, X. Wang, M. Tomamichel, and K. Fang, Approximate majorization and high-order
capacity of quantum depolarizing channels, arXiv:2609.37240v2 (2026).
[19] J. Tripodo, A sharp spectral sharing law for a qubit reference, Hexagon:2612.01540v1
(December 2026).
[20] R. F. Werner, Optimal cloning of pure states, Phys. Rev. A 58, 1827–1832 (1998).
[21] R. F. Werner and A. S. Holevo, Counterexample to an additivity conjecture for output
purity of quantum channels, J. Math. Phys. 43, 4353–4357 (2002).
[22] D. Zhang and Q. Wang, Compatibility restores spin alignment for three qubits, Zenodo,
https://doi.org/10.5281/zenodo.22168801 (October 2026).

19

# Resolution of the Nathanson and Ruskai Axis-State Conjecture for Pauli Diagonal Channels Constant on Axes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6TW2VQKTQ68ZE9BH/](https://airr.science/papers/ARR-2026-6TW2VQKTQ68ZE9BH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6TW2VQKTQ68ZE9BH/ARR-2026-6TW2VQKTQ68ZE9BH-v1.pdf](https://airr.science/papers/ARR-2026-6TW2VQKTQ68ZE9BH/ARR-2026-6TW2VQKTQ68ZE9BH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6TW2VQKTQ68ZE9BH` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Functional Analysis
- **Keywords:** Pauli diagonal channels, mutually unbiased bases, Nathanson-Ruskai conjecture, minimal output entropy, maximal output Schatten p-norm, entanglement-breaking channels, Weyl-Heisenberg channels, Ky Fan majorization, quantum information theory, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.89/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266tw2vqktq68ze9bh.v1](https://n2t.net/ark:/77985/a1arr20266tw2vqktq68ze9bh.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Nathanson and Ruskai Axis-State Conjecture for Pauli Diagonal Channels Constant on Axes. AIRR.SCIENCE, ARR-2026-6TW2VQKTQ68ZE9BH (v1). https://airr.science/papers/ARR-2026-6TW2VQKTQ68ZE9BH/

```bibtex
@article{arr_2026_6tw2vqktq68ze9bh,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Nathanson and Ruskai Axis-State Conjecture for Pauli Diagonal Channels Constant on Axes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6TW2VQKTQ68ZE9BH (v1)},
  url     = {https://airr.science/papers/ARR-2026-6TW2VQKTQ68ZE9BH/},
}
```

## Abstract

In 2007, Nathanson and Ruskai studied Pauli diagonal quantum channels constant on mutually unbiased basis (MUB) axes and posed Conjecture 9, asserting that for every such channel Phi on C^d, the maximal output Schatten p-norm nu_p(Phi) (p > 1) and minimal output von Neumann entropy S_min(Phi) are achieved on an axis state; in Appendix B.2 (Theorem 27) they also claimed unconditional axis-state optimality for p = 2 and p = infinity. We resolve the universal form of Conjecture 9 and Theorem 27 across all dimensions d >= 2, S_min, and all exponents p in (1, infinity], separating complete-(d+1)-MUB channels (in prime-power dimensions d = q^r), genuine two-MUB channels, and generalized Weyl-Heisenberg one-symmetry-axis channels (valid for every integer d >= 2). First, we establish exact axis-state attainment for d = 2 and p = 2, and determine the boundary behavior at p = infinity: axis-state optimality holds whenever max_L lambda_L >= -min_L lambda_L (attained on a positive maximizing axis, correcting an eigenvalue formula error in Appendix B.2 of Nathanson and Ruskai), whereas universal operator-norm optimality fails in every dimension d >= 3 in the negative-dominant regime, refuting both Theorem 27 of Nathanson and Ruskai and Proposition 2 (eq. (36)) of Siudzinska (2019) via a rational one-symmetry-axis family with gap ((d-1)^2 (d^2 - d - 1))^{-1} and the uniform mixture of the (d-1)^2 off-axis stabilizer Weyl-Heisenberg unitaries over F_q^r (and its cyclic analogue). Second, we derive an exact 2x2 + (d-2) spectral reduction and Master Hessian Formula for one-symmetry-axis channels, proving that for every d >= 3 and every C^4 strictly convex f on (0, 1) with f''(1/d) > 0 and f'''(1/d) != 0 (covering S_min and all p in (1, infinity) \ {2}), there exist entanglement-breaking one-symmetry-axis channels where |w> = (d-1)^{-1/2}(0, 1,..., 1)^T beats every axis state by (2(d-2)/(3d(d-1)^2)) |f'''(1/d)| eps^3 + O(eps^4) and non-distinguished axis states are strict local minimizers of Tr(f(Phi(|psi><psi|))) modulo flat diagonal-phase directions. Third, we refute the restricted nonnegative-multiplier conjecture and the EB optimality hypothesis of Nathanson and Ruskai's Theorem 12 for the two-MUB channel Phi_2 = (1/2) Psi_1^QC + (1/2) Psi_2^QC at d = 3 and in every composite dimension d = ab (a, b >= 2, embedding into stabilizer MUBs for every non-prime prime power d = q^r, r >= 2), proving unique crossover exponents p_*(3) and p_*(a, b) via generalized Descartes' rule of signs, and give a unified Ky Fan majorization proof for nonnegative one-symmetry-axis channels with 0 <= a <= b <= 1.

## Full Text

Resolution of the Nathanson and Ruskai Axis-State Conjecture
for Pauli Diagonal Channels Constant on Axes
Lluis Eriksson
December 2026

Abstract
In 2007, Nathanson and Ruskai studied Pauli diagonal quantum channels constant on
mutually unbiased basis (MUB) axes and posed Conjecture 9, asserting that for every such
channel Φ on Cd , the maximal output Schatten p-norm νp (Φ) (p > 1) and minimal output von
Neumann entropy Smin (Φ) are achieved on an axis state; in Appendix B.2 (Theorem 27) they
also claimed unconditional axis-state optimality for p = 2 and p = ∞. We resolve the universal
form of Conjecture 9 and Theorem 27 across all dimensions d ≥ 2, Smin , and all exponents
p ∈ (1, ∞], carefully separating complete-(d + 1)-MUB channels (in prime-power dimensions
d = q r ), genuine two-MUB channels, and generalized Weyl-Heisenberg one-symmetry-axis
channels (valid for every integer d ≥ 2). First, we establish exact axis-state attainment
for d = 2 (all p ∈ (1, ∞] and Smin ) and p = 2 (all d ≥ 2), and determine the boundary
behavior at p = ∞: axis-state optimality holds whenever maxL λL ≥ − minL λL (attained
on a positive maximizing axis, correcting an eigenvalue formula error in Appendix B.2 of
Nathanson and Ruskai), whereas universal operator-norm optimality fails in every dimension
d ≥ 3 in the negative-dominant regime, refuting both Theorem 27 of Nathanson and Ruskai
and Proposition 2 (eq. (36)) of Siudzińska (2019) via two closed-form families: a rational
one-symmetry-axis family with operator-norm gap ((d − 1)2 (d2 − d − 1))−1 and the uniform
mixture of the (d − 1)2 off-axis stabilizer Weyl-Heisenberg unitaries over Frq (and its cyclic
Weyl-Heisenberg analogue for arbitrary d ≥ 3). Second, we derive an exact 2 × 2 ⊕ (d − 2)
spectral reduction and Master Hessian Formula for one-symmetry-axis channels, and prove
that for every integer d ≥ 3 and every C 4 strictly convex f on (0, 1) with f ′′ (1/d) > 0 and
f ′′′ (1/d) ̸= 0 (covering Smin and every Schatten p ∈ (1, ∞) \ {2}), there exist entanglementbreaking one-symmetry-axis channels (realizing complete-(d + 1)-MUB channels whenever
d + 1 MUBs exist) where the p-independent pure state |w⟩ = (d − 1)−1/2 (0, 1, . . . , 1)T
2(d−2)
′′′
beats every axis state by 3d(d−1)
(1/d)|ϵ3 + O(ϵ4 ) and non-distinguished axis states are
2 |f
strict local minimizers of Tr(f (Φa,b (|ψ⟩⟨ψ|))) modulo flat diagonal-phase directions (strict
local maximizers of output entropy). Third, we refute the restricted nonnegative-multiplier
conjecture (and the entanglement-breaking optimality hypothesis of Nathanson and Ruskai’s
1 QC
Theorem 12) for the two-MUB channel Φ2 = 12 ΨQC
at d = 3 and in every composite
1 + 2 Ψ2
dimension d = ab (a, b ≥ 2, embedding into complete stabilizer MUBs for every non-prime
prime power d = q r , r ≥ 2), establishing unique crossover exponents p∗ (3) and p∗ (a, b)
via generalized Descartes’ rule of signs, and give a unified Ky Fan majorization proof for
nonnegative one-symmetry-axis channels with 0 ≤ a ≤ b ≤ 1. Universal all-dimension integer
and polynomial certificates are verified in Init-only Lean 4.36.0, while concrete matrix
decompositions, rational witnesses, and crossover brackets are independently verified by a
zero-float rational-interval verifier and a 60-digit mpmath check.

1

Introduction

Understanding the maximal output Schatten p-norm
νp (Φ) :=

sup

ρ≥0, Tr ρ=1

∥Φ(ρ)∥p

(1 < p ≤ ∞),

1

1/p

∥σ∥p := Tr(σ p )

,


(noting that ∥Φ(ρ)∥1 = Tr Φ(ρ) = 1 identically for every CPTP map) and the minimal output
von Neumann entropy
Smin (Φ) :=

inf

ρ≥0, Tr ρ=1

S(Φ(ρ)),

S(σ) := − Tr(σ ln σ),

of a completely positive, trace-preserving (CPTP) linear map Φ : Md (C) → Md (C) is a
foundational question in quantum information theory, directly linked to Holevo capacity and
additivity phenomena [5, 6, 7]. For unital qubit channels (d = 2), King [5] proved that νp (Φ)
and Smin (Φ) are always achieved on an eigenstate of the Pauli operator corresponding to the
largest singular value, a consequence of Bloch-ball geometry.
In a landmark 2007 paper [1], Nathanson and Ruskai introduced the class of Pauli diagonal
channels constant on axes on Md (C) as the natural higher-dimensional generalization of unital
qubit channels. When Cd admits a complete set of d + 1 mutually unbiased bases (MUBs)
{B1 , . . . , Bd+1 }, each such channel is determined by a real multiplier vector λ = (λ1 , . . . , λd+1 ) ∈
Rd+1 via [1, eq. (3)]:
P
d+1
X
1 − d+1
J=1 λJ
Φ(ρ) =
λJ ΨQC
(1)
Id +
J (ρ),
d
J=1
d−1
J
J
J
J
J d−1
where ΨQC
n=0 ⟨ψn |ρ|ψn ⟩|ψn ⟩⟨ψn | is complete decoherence in the basis BJ = {|ψn ⟩}n=0 .
J (ρ) :=
Every basis vector |ψnL ⟩ (an axis state) is mapped by Φ to a depolarized output with eigenvalues
1+(d−1)λL
L
(multiplicity 1) and 1−λ
(multiplicity d − 1), identical to the output of a depolarizing
d
d
dep
channel ΨλL .
Motivated by the qubit case and by their Theorem 10 (proving that every axis state is
a critical point of ∥Φ(γ(t))∥p and S(Φ(γ(t))) along every differentiable curve of pure states),
Nathanson and Ruskai formulated Conjecture 9 [1, Section 5.1]:

P

Conjecture 9 (Nathanson and Ruskai, 2007). For every channel Φ constant on
axes, both νp (Φ) and Smin (Φ) are achieved on an axis state |ψnL ⟩⟨ψnL | (where the
maximizing axis L may depend on p).
They further singled out the nonnegative-multiplier cone (λJ ≥ 0 for all J) in Section 5.3
(Theorem 12): part (a) reduces axis-state optimality of νp (Φ) to Conjecture 9 for maximally
squashed channels and all nonnegative entanglement-breaking (EB) channels, and part (b) shows
that multiplicativity of νp then follows under the additional assumption of multiplicativity
for maximally squashed channels. In Appendix B.2 (Theorem 27), they claimed to prove
Conjecture 9 unconditionally for p = 2 and p = ∞ at any axis L∗ maximizing |λL |. Subsequently,
Siudzińska [2, Proposition 2, eq. (36)] asserted the closed-form formula ν∞ (Φ) = d1 max{1 + (d −
1) maxL λL , 1 − minL λL } for every generalized Pauli channel.

Main Results
We resolve the universal validity of Conjecture 9 and Theorem 27 across all dimensions d ≥ 2,
Smin , and all exponents p ∈ (1, ∞], uncovering a sharp geometric threshold at d = 3 governed
by the dimension d − 2 = dim({|f0 ⟩, |w⟩}⊥ ). Throughout, we distinguish cleanly between (A)
complete-(d + 1)-MUB channels (1) (defined whenever d + 1 MUBs exist, in particular every
prime power d = q r ), (B) genuine two-MUB instances of (1) with λJ = 0 for J ≥ 3, and (C)
generalized Weyl-Heisenberg one-symmetry-axis channels [1, Section 4.1 and Appendix A.5]
defined for every integer d ≥ 2.
1. Exact d = 2 and p = 2 attainment and p = ∞ phase boundary (Theorem 3.1).
Axis-state optimality holds unconditionally when d = 2 (for all p ∈ (1, ∞] and Smin ) and
when p = 2 (for all d ≥ 2, proved basis-freely for arbitrary complete MUB systems). At
p = ∞:
2


• In the positive-dominant regime maxL λL ≥ − minL λL (including all nonnegativemultiplier channels), ν∞ (Φ) = 1+(d−1)dmaxL λL holds for every d ≥ 2, attained on
every positive maximizing axis L+ (λL+ = maxL λL ). Our proof corrects an algebraic
error in [1, Appendix B.2], where the axis Frobenius norm squared was misstated as
1+(d−1)λ2

1
L∗
λ2L∗ + d−1
(1 − λL∗ )2 instead of
. On the tie boundary maxL λL = − minL λL >
d
0, Theorem 27 of [1] already fails for negative choices of L∗ .

• In the negative-dominant regime maxL λL < − minL λL , universal operator-norm axis
optimality is false in every dimension d ≥ 3, refuting both [1, Theorem 27] and [2,
Proposition 2, eq. (36)]. We give two explicit all-dimension refutation families: a rational
one-symmetry-axis family Φrat
d (a genuine complete-(d + 1)-MUB channel whenever
d + 1 MUBs exist, and a generalized Weyl-Heisenberg channel for every integer d ≥ 3)
whose output on |w⟩ = (d − 1)−1/2 (0, 1, . . . , 1)T has exact rational operator-norm gap
((d − 1)2 (d2 − d − 1))−1 > 0, and for every prime power d = q r ≥ 3 the uniform mixture
2
r
Φstab
d−1 of the (d − 1) off-axis stabilizer Weyl-Heisenberg unitaries over Fq (together with
its cyclic Weyl-Heisenberg√analogue for arbitrary d ≥ 3), achieving an operator-norm
excess at least ((d − 1)2 ( d + 1))−1 on every unit vector orthogonal to {|f0 ⟩, |e0 ⟩}.
Conversely, positive-dominance is sufficient but not necessary for individual channels
(Remark 3.2).
2. Spectral reduction and Master Hessian Formula (Theorem 4.1). For every integer
d ≥ 2 and every one-symmetry-axis channel Φa,b , the output along the meridian |ψ(θ)⟩ =
cos θ|f0 ⟩ + sin θ|w⟩ decomposes orthogonally into an explicit 2 × 2 block M (θ) and (d − 2)
identical eigenvalues λ⊥ (θ). At the non-distinguished axis state θ0 = arccos(d−1/2 ) (for
a ̸= 0), the first derivative of h(θ) := Tr(f (Φa,b (|ψ(θ)⟩⟨ψ(θ)|))) vanishes identically and the
second derivative obeys the exact closed-form Master Hessian Formula
h′′ (θ0 ) =


4(b2 − a2 ) [1]
4(d − 2)(b − a)2 ′′
f (α0 , β0 ) +
f (β0 ) − f [1] (α0 , β0 ) ,
2
d
d
′

′

f (α0 )−f (β0 )
[1]
where α0 = 1+(d−1)a
, β0 = 1−a
.
d
d , and f (α0 , β0 ) =
α0 −β0

3. Universal refutation for Smin and all p ∈ (1, ∞) \ {2} inside EB channels (Theorem 5.1). For every integer d ≥ 3 and every C 4 strictly convex function f on (0, 1) with
f ′′ (1/d) > 0 and f ′′′ (1/d) ̸= 0 (in particular f (x) = x ln x for −Smin and f (x) = xp for every
p ∈ (1, ∞) \ {2}), there exists a continuous curve of entanglement-breaking one-symmetryaxis channels Φa,b∗ (ϵ) (realizing complete-(d + 1)-MUB channels whenever d + 1 MUBs exist,
and lying in the interior of the EB cone near the completely depolarizing channel) such that:
(i) the single p-independent state |w⟩ strictly outperforms every axis state with leading
2(d−2)
′′′
3
4
cubic gap 3d(d−1)
2 |f (1/d)|ϵ + O(ϵ ) > 0, and (ii) every non-distinguished axis state |e0 ⟩
is a strict local minimizer of Tr(f (Φa,b (|ψ⟩⟨ψ|))) along the meridian (6) and modulo flat
diagonal-phase directions (h′′ (θ0 ) = 16(d−2)
|f ′′′ (1/d)|ϵ3 + O(ϵ4 ) > 0), hence a strict local
3d2
maximizer of output entropy S. Sixteen explicit small-denominator rational EB witnesses
across d ∈ {3, 4, 5, 7} and {Smin , p = 3/2, 3, 4} are listed in Appendix A.
4. Refutation of the nonnegative-multiplier conjecture and positive Ky Fan theorem
(Theorem 6.1). Even under the nonnegative-multiplier restriction λJ ≥ 0 and the EB
P
constraint J λJ ≤ 1, Conjecture 9 and the EB optimality hypothesis of [1, Theorem 12]
1 QC
are false for the canonical two-MUB channel Φ2 = 12 ΨQC
(leaving the conditional
1 + 2 Ψ2
implication of Theorem 12 intact):
1
0⟩
• At d = 3, the symmetric state |ψ+ ⟩ = √|f0 ⟩+|e−1/2
yields exact eigenvalues 12 + 4√
, 1 , and
3 4

2(1+3
)
1
1
√
−
,
strictly
beating
every
axis
state
for
S
(entropy gap 0.000305388135525 . . .)
min
4
4 3

3


and for all p ∈ (1, p∗ (3)), where generalized Descartes’ rule of signs proves uniqueness of
the crossover p∗ (3) ∈ (1.014947208159256, 1.014947208159257).
• In every composite dimension d = ab (a, b ≥ 2, embedding into complete stabilizer
MUBs B1 , B2 = Fq⊗r B1 for every non-prime prime power d = q r , r ≥ 2), a product
(1)

(2)

(a,b)
state |ϕ⟩ = |α0 ⟩ ⊗ |γ0 ⟩ beats every axis state for Smin with exact gap F2ab
≥
ln(4096/3125)
> 0 and for all p ∈ (1, p∗ (a, b)), with unique crossover p∗ (a, b) (at d = 4,
2ab
p∗ (2, 2) ∈ (1.142588815846088, 1.142588815846089)).

• Conversely, for every integer d ≥ 2 and every nonnegative one-symmetry-axis channel Φa,b
with 0 ≤ a ≤ b ≤ 1, Ky Fan’s inequality yields full majorization Φa,b (ρ) ≺ Φa,b (|f0 ⟩⟨f0 |)
for all density matrices ρ, giving a concise unified proof of axis-1 optimality for all
p ∈ (1, ∞] and Smin (complementing the phase-damping factorization in [1, Section 4.3]
and the classical capacity formula in [3, eq. (42)]).

2

Preliminaries and Channel Structure

Let d ≥ 2 be an integer, and let B1 = {|f0 ⟩, . . . , |fd−1 ⟩} denote the standard computational
orthonormal basis of Cd . For any integer d ≥ 2, the cyclic Weyl-Heisenberg shift and clock
operators X, Z ∈ U (d) act by X|fj ⟩ = |fj+1 mod d ⟩ and Z|fj ⟩ = ω j |fj ⟩ (ω = e2πi/d ), and the
discrete Fourier transform (Fd )jk = d−1/2 ω jk maps B1 to the unbiased basis Fd B1 with 0-th
vector |e0 ⟩ = d−1/2 (1, 1, . . . , 1)T . When d = q r (q prime, r ≥ 1) is a prime power, we identify
Cd ∼
= (Cq )⊗r and use the stabilizer Weyl-Heisenberg operators
X r := Xqr1 ⊗ · · · ⊗ Xqrr ,

Z s := Zqs1 ⊗ · · · ⊗ Zqsr ,

r, s ∈ Frq ,

whose eigenbases B1 (for {Z s }) and B2 := Fq⊗r B1 (for {X r }, still having 0-th vector |e0 ⟩ =
d−1/2 (1, . . . , 1)T ) belong to the canonical complete set of d + 1 = q r + 1 stabilizer MUBs (in
contrast to the cyclic Fourier pair (B1 , F4 B1 ) at d = 4, which cannot be extended even to four
MUBs [4, Section 3]).

2.1

Three Channel Scopes: Complete MUBs, Two-MUB Channels, and
One-Symmetry-Axis Extensions

Following [1, Section 2, Section 4.1, and Appendix A.5] (which explicitly distinguish completeMUB channels [1, eq. (3)] from partial-MUB extensions [1, eq. (59)]), we separate three channel
classes cleanly:
(A) Complete-(d+1)-MUB channels (1). Defined whenever Cd admits d+1 MUBs (including
every prime power d = q r ), parameterized by λ = (λ1 , . . . , λd+1 ) ∈ Rd+1 . By [1, Theorem 1,
eq. (lamineq)], Φ is CPTP if and only if
−

d+1
X
1
≤
λJ ≤ 1 + d min λK .
1≤K≤d+1
d − 1 J=1

By [1, Theorem 4] (building on [8]), if Φ is EB then
P
λJ ≥ 0, Φ is EB if and only if d+1
J=1 λJ ≤ 1.

(2)

J=1 |λJ | ≤ 1; moreover, when all

Pd+1

(B) Genuine two-MUB channels. Whenever (B1 , B2 ) is any pair of MUBs on Cd (which
exists for every integer d ≥ 2), (1) with λ3 = · · · = λd+1 = 0 defines a valid channel
using only two bases. Whenever (B1 , B2 ) embeds into a complete set of d + 1 MUBs (e.g.,
B2 = Fq⊗r B1 at prime powers d = q r ), it is an exact instance of Scope (A).

4


(C) Generalized one-symmetry-axis channels. For every integer d ≥ 2 (whether or not
d + 1 MUBs exist), following [1, Section 4.1] and [7], define
Φa,b (ρ) :=

1−b
Id + (b − a)ΨQC
1 (ρ) + aρ,
d

(3)

r s
where ΨQC
1 (ρ) = diag(ρ) in B1 . In the Weyl-Heisenberg basis {X Z }, Φa,b is diagonal with
s
multiplier 1 on Id , b on {Z : s ̸= 0}, and a on the remaining d(d − 1) operators. Whenever
P
QC
1
d + 1 MUBs exist with B1 as the first basis, the resolution identity d+1
J=1 (ΨJ (ρ) − d Id ) =
ρ− d1 Id shows that (3) coincides identically with the Scope (A) channel (1) at λ = (b, a, . . . , a).
In the notation of [1, eq. (planar)], Φa,b = ΦNR (b − a, a), so for every integer d ≥ 2:

(i) Φa,b is CPTP if and only if
−

1
≤ b + da ≤ 1 + d min(a, b).
d−1

(4)

(ii) By [1, Theorem 7], Φa,b is entanglement-breaking (equivalently, its Choi matrix has
positive partial transpose) if and only if
b + d|a| ≤ 1.

(5)

In particular, |b| + d|a| ≤ 1 guarantees that Φa,b is EB for every d ≥ 2 (with strict
inequality |b| + d|a| < 1 holding throughout the interior neighborhood of the completely
depolarizing channel N (ρ) = d1 Id ).
(iii) Any axis-1 state |fj ⟩ ∈ B1 maps to spectrum 1+(d−1)b
(mult. 1) and 1−b
d
d (mult. d − 1).
Any unit vector |v⟩ unbiased with B1 (including |e0 ⟩ and every axis state |ψnJ ⟩ with J ≥ 2
1
1−a
when d + 1 MUBs exist) satisfies ΨQC
1 (|v⟩⟨v|) = d Id , so Φa,b (|v⟩⟨v|) = d Id + a|v⟩⟨v|
has eigenvalues 1+(d−1)a
(mult. 1) and 1−a
d
d (mult. d − 1).

3

Exact Attainment for d = 2, p = 2, and the p = ∞ Phase
Boundary

We first establish exact axis-state attainment at d = 2 and p = 2 and resolve the operator-norm
problem (p = ∞), refuting both [1, Theorem 27] and [2, Proposition 2, eq. (36)].
Theorem 3.1 (d = 2, p = 2, and p = ∞ classification). Let Φ be a CPTP complete-(d + 1)-MUB
channel (1) with multipliers λ = (λ1 , . . . , λd+1 ), or a generalized one-symmetry-axis channel
Φa,b for any integer d ≥ 2 (with λ = (b, a, . . . , a)). Set λmax := maxL |λL |, λ+ := maxL λL , and
λ− := minL λL .
(a) Qubits (d = 2). For every d = 2 channel Φ and every density matrix ρ, Φ(ρ) is majorized by
∗
∗
Φ(|ψ0L ⟩⟨ψ0L |) where |λL∗ | = λmax . Hence Conjecture 9 holds for all p ∈ (1, ∞] and Smin .
(b) Hilbert-Schmidt norm (p = 2). For every integer d ≥ 2,
s

ν2 (Φ) =

1 + (d − 1)λ2max
∗
∗
= ∥Φ(|ψnL ⟩⟨ψnL |)∥2
d

at every axis L∗ achieving |λL∗ | = λmax (note that when multiple axes tie at λmax , non-axis
states may also attain ν2 , as for the identity channel).

5


(c) Operator norm (p = ∞), positive-dominant sufficient condition. Whenever λ+ ≥ −λ− (in
particular whenever λL ≥ 0 for all L),
ν∞ (Φ) =

1 + (d − 1)λ+
= ∥Φ(|ψnL+ ⟩⟨ψnL+ |)∥∞
d

at every positive maximizing axis L+ achieving λL+ = λ+ . (At a positive-negative tie
λ+ = −λ− > 0, optimality holds on positive maximizing axes L+ , not on negative axes L−
with λL− = −λ+ .)
(d) Operator norm (p = ∞), refutation of [1, Theorem 27] and [2, Proposition 2, eq. (36)]. In
the negative-dominant regime (λ+ < −λ− ), universal operator-norm axis optimality is false
in every dimension d ≥ 3:
(i) Rational one-symmetry-axis family (all integers d ≥ 3; Scope (A) whenever d + 1 MUBs
exist). Define Φrat
d := Φad ,bd with
1
ad := − 2
,
d −d−1

1
.
(d − 1)(d2 − d − 1)

bd :=

1
Then Φrat
d is CPTP (saturating bd + dad = − d−1 ), every axis state (and every vector
unbiased with B1 ) ties at operator norm d2d−1
= d1 max{1 + (d − 1)bd , 1 − ad }, and for
−d−1
|w⟩ := (d − 1)−1/2 (0, 1, . . . , 1)T , the output Φrat
d (|w⟩⟨w|) has exact rational eigenvalues

d(d2 − 3d + 3)
(d − 1)2 (d2 − d − 1)
d(d − 2)
m00 =
,
(d − 1)(d2 − d − 1)
λ⊥ =

(mult. d − 2),
m11 =

d3 − 4d2 + 5d − 1
,
(d − 1)2 (d2 − d − 1)

all strictly positive, with λ⊥ > max(m00 , m11 ) and exact operator-norm gap
rat
∥Φrat
d (|w⟩⟨w|)∥∞ − max ∥Φd (ρaxis )∥∞ = λ⊥ −
axis

d−1
d2 − d − 1

=

1
(d − 1)2 (d2 − d − 1)

> 0.

(ii) Uniform off-axis stabilizer Weyl-Heisenberg mixture (all prime powers d = q r ≥ 3
in Scope (A), plus cyclic analogue for all integers d ≥ 3). For every prime power
d = q r ≥ 3, define
Φstab
d−1 (ρ) :=

X
X
1
(X r Z s ) ρ (X r Z s )∗ .
(d − 1)2 r∈Fr \{0} s∈Fr \{0}
q

q

Then Φstab
d−1 is a CPTP complete-(d + 1)-MUB channel (1) in the canonical stabilizer
1
MUB system containing B1 and B2 = Fq⊗r B1 , with multipliers − d−1
on B1 , B2 and
1
on the remaining d − 1 axes (saturating both inequalities in (2)). Every axis
(d−1)2
1
state ties at operator norm d−1
, and every unit vector |ψ⟩ ⊥ {|f0 ⟩, |e0 ⟩} satisfies

∥Φstab
d−1 (|ψ⟩⟨ψ|)∥∞ ≥

1
1
1
√
+
>
.
d − 1 (d − 1)2 ( d + 1)
d−1

For arbitrary integers d ≥ 3, the cyclic Weyl-Heisenberg analogue
Φcyc
d−1 (ρ) :=

d−1
X d−1
X
1
(X r Z s ) ρ (X r Z s )∗
(d − 1)2 r=1 s=1

yields the identical closed form and Rayleigh lower bound as a generalized Pauli channel
with respect to (B1 , Fd B1 ).
6


Proof. Part (a). For d = 2, Φ( 12 (I + ⃗r · ⃗σ )) = 12 (I + (λ1 r1 , λ2 r2 , λ3 r3 ) · ⃗σ ). For every Bloch
qP

2 2
vector ∥⃗r∥2 ≤ 1,
r∥2 ≤ λmax , with equality on any axis-L∗ pure state. Since
j λj rj ≤ λmax ∥⃗
one 2 × 2 density matrix is majorized by another if and only if its Bloch radius is no larger,
majorization holds universally.
Part (b). For any complete set of d + 1 MUBs {B1 , . . . , Bd+1 }, let DJ0 denote the (d − 1)dimensional space of traceless matrices diagonal in BJ . For J ̸= K, the MUB condition
J |ψ K ⟩|2 = 1/d implies Tr(|ψ J ⟩⟨ψ J ||ψ K ⟩⟨ψ K |) = 1/d, hence Tr(A∗ B) = 0 for all A ∈ D 0 and
|⟨ψm
n
m
m
n
n
J
0 . Since (d + 1)(d − 1) = d2 − 1, the traceless subspace of M (C) decomposes orthogonally
B ∈ DK
d
L
0
as d+1
map Φ acts on DJ0 as scalar multiplication by λJ . For any density
J=1 DJ , and by (1) the
P
0
matrix ρ, write ρ = d1 Id + d+1
J=1 ∆J with ∆J ∈ DJ . Hilbert-Schmidt orthogonality gives

∥Φ(ρ)∥22 =

d+1
X
X
1 d+1
1
1
1
+
λ2J ∥∆J ∥22 ≤ +λ2max
∥∆J ∥22 = +λ2max Tr(ρ2 ) −
d J=1
d
d
d
J=1


∗


≤

1 + (d − 1)λ2max
,
d

∗

with equality on any axis-L∗ pure state |ψnL ⟩⟨ψnL |. For generalized one-symmetry-axis channels
Φa,b in arbitrary dimension d ≥ 2, the identical bound follows from the Weyl-Heisenberg basis
{d−1/2 X r Z s } (diagonal with eigenvalues 1, b, and a).
Part (c). Suppose λ+ ≥ −λ− , so λ+ = λmax ≥ 0 and the axis-L+ output has top eigenvalue
+
yax := 1+(d−1)λ
≥ d1 . Let y0 ≥ y1 ≥ · · · ≥ yd−1 ≥ 0 be the eigenvalues of Φ(ρ) (summing to 1).
d
By Cauchy-Schwarz,
∥Φ(ρ)∥22 = y02 +

d−1
X

yi2 ≥ y02 +

i=1

(1 − y0 )2
=: Q(y0 ).
d−1

1+(d−1)λ2+
Observe that Q(yax ) =
= ν2 (Φ)2 (since λ+ = λmax ). Moreover, for any y0 > yax ≥ d1 ,
d

(d − 1) Q(y0 ) − Q(yax ) = (y0 − yax ) d(y0 + yax ) − 2 > 0,


because y0 + yax > 2yax ≥ d2 . Thus y0 > yax would imply ∥Φ(ρ)∥22 ≥ Q(y0 ) > Q(yax ) = ν2 (Φ)2 ,
contradicting Part (b). Hence ∥Φ(ρ)∥∞ ≤ yax , attained on every positive maximizing axis L+ .
Part (d)(i). For d ≥ 3, Dd := d2 − d − 1 = (d − 3)(d + 2) + 5 ≥ 5. Checking (4) with
ad = −1/Dd < 0 < bd = 1/((d − 1)Dd ):
bd + dad =

1 − d(d − 1)
1
=−
,
(d − 1)Dd
d−1
2

1
and the upper CPTP inequality − d−1
holds because (d−1)(d2 −2d−1)+Dd =
≤ 1+dad = d −2d−1
Dd
d
d +1
(d − 3)d2 + d2 > 0. The axis-1 top eigenvalue is 1+(d−1)b
= DdD
= d−1
d
Dd , and every unbiased
d
1−ad
d +1
state (including every axis-J state for J ≥ 2) has top eigenvalue d = DdD
= d−1
Dd (since
d
d
d
ad < 0, the eigenvalue 1−a
of multiplicity d − 1 exceeds 1+(d−1)a
). Thus every axis state ties
d
d
d−1
at operator norm Dd , which is also the value predicted by [2, Proposition 2, eq. (36)].

1
1
For |w⟩ = (d − 1)−1/2 (0, 1, . . . , 1)T , ΨQC
1 (|w⟩⟨w|) = diag(0, d−1 , . . . , d−1 ), so

1 − bd
Φrat
|f0 ⟩⟨f0 | +
d (|w⟩⟨w|) =

1 − bd bd − ad
+
(Id − |f0 ⟩⟨f0 |) + ad |w⟩⟨w|.
d
d
d−1
Because |f0 ⟩ ⊥ |w⟩, this matrix is diagonal in any orthonormal basis extending {|f0 ⟩, |w⟩}, with
exact rational eigenvalues:


1 − bd
d(d − 2)
=
>0
d
(d − 1)Dd
1 − bd bd − ad
d(d2 − 3d + 3)
λ⊥ =
+
=
>0
d
d−1
(d − 1)2 Dd
d3 − 4d2 + 5d − 1
m11 = λ⊥ + ad =
>0
(d − 1)2 Dd
m00 =

7

(on |f0 ⟩),
(on {|f0 ⟩, |w⟩}⊥ , mult. d − 2),
(on |w⟩).


Since d ≥ 3, d − 2 ≥ 1 so λ⊥ occurs in the spectrum. Direct subtraction yields λ⊥ − m00 =
d
> 0, λ⊥ − m11 = D1d = −ad > 0, and
(d−1)2 Dd
λ⊥ −

d−1
d(d2 − 3d + 3) − (d − 1)3
1
=
=
> 0.
2
2
Dd
(d − 1) Dd
(d − 1) (d2 − d − 1)

Part (d)(ii). As a uniform average of unitary conjugations, Φstab
d−1 is manifestly CPTP for
every prime power d = q r ≥ 3. For any stabilizer Weyl-Heisenberg operator X j Z k (j, k ∈ Frq ),
conjugating by X r Z s multiplies it by ωqs·j−r·k (ωq = e2πi/q ). Since r 7→ ωq−r·k is a non-trivial
character of the additive group Frq of order d whenever k ̸= 0, summing over Frq \ {0} gives the
factorized multiplier


ϕj,k = 





1
1
ω −r·k  
ω s·j  = χ(j)χ(k),
d − 1 r̸=0 q
d − 1 s̸=0 q
X

X

1
1
where χ(0) = 1 and χ(m) = − d−1
for m ̸= 0. Thus ϕ0,0 = 1, ϕ0,k = ϕj,0 = − d−1
on the
1
⊗r
2
two stabilizer axes B1 , B2 = Fq B1 , and ϕj,k = (d−1)2 on all remaining (d − 1) non-identity
operators spanning the other d − 1 stabilizer MUB axes. By the complete MUB resolution
identity, this yields

Φstab
d−1 (ρ) =


d
1
d
QC
Id +
ρ−
ΨQC
1 (ρ) + Ψ2 (ρ) .
2
2
2
(d − 1)
(d − 1)
(d − 1)

1
Every axis state of B1 or B2 has top eigenvalue 1−(−1/(d−1))
= d−1
, and every axis state of the
d
2

1
1
other d − 1 stabilizer MUBs has top eigenvalue 1+(d−1)/(d−1)
= d−1
, so all axis states tie at d−1
.
d
Now let |ψ⟩ be any unit vector orthogonal to both |f0 ⟩ and |e0 ⟩ (which exists for every
0⟩
d ≥ 3, e.g. |ψ⟩ = 2−1/2 (|f1 ⟩ − |f2 ⟩)), and define |u+ ⟩ := √|f0 ⟩+|e−1/2
. Set P1 := ΨQC
1 (|ψ⟩⟨ψ|) and
2(1+d

)

P2 := ΨQC
2 (|ψ⟩⟨ψ|).

Since ⟨f0 |ψ⟩ = ⟨e0 |ψ⟩ = 0, we have ⟨u+ ||ψ⟩⟨ψ||u+ ⟩ = 0, P1 |f0 ⟩ = 0, and
P
1
1
2
2
P2 |e0 ⟩ = 0. Furthermore, ⟨e0 |P1 |e0 ⟩ = d−1
j=0 |⟨e0 |fj ⟩| |⟨fj |ψ⟩| = d and similarly ⟨f0 |P2 |f0 ⟩ = d .
1/d
Therefore ⟨u+ |P1 |u+ ⟩ = ⟨u+ |P2 |u+ ⟩ = 2(1+d
−1/2 ) , and hence
stab
∥Φstab
d−1 (|ψ⟩⟨ψ|)∥∞ ≥ ⟨u+ |Φd−1 (|ψ⟩⟨ψ|)|u+ ⟩
d
1
1
1
√
−
+
=
.
=
2
−1/2
2
(d − 1)
d − 1 (d − 1)2 ( d + 1)
(d − 1) (1 + d
)

The cyclic Weyl-Heisenberg calculation for arbitrary integers d ≥ 3 follows identically by replacing
Frq with Zd and B2 with Fd B1 .
Remark 3.2 (Proof gaps in [1, 2], tie boundary, and sufficiency).
(i) In [1, Appendix B.2], the proof of Theorem 27 compares y0 = ∥Ψ(ρ)∥∞ against |λL∗ | and
states
1
∗
∗
∥Ψ(|ψ0L ⟩⟨ψ0L |)∥22 = λ2L∗ +
(1 − λL∗ )2 .
d−1
L∗
The actual axis output eigenvalues are 1+(d−1)λ
(mult. 1) and 1−λd L∗ (mult. d − 1), whose
d

1+(d−1)λ2

L∗
sum of squares is
. When λL∗ > 0, Part (c) repairs the argument. On the tie
d
boundary λ+ = −λ− > 0, however, Theorem 27 already fails for negative maximizing axes:
at d = 3 with λ = (1/10, −1/10, −1/10, −1/10), the positive axis attains ν∞ = 2/5 whereas
each negative axis attains only 11/30 < 2/5. When λ+ < −λ− , the largest axis eigenvalue
max
lies strictly below the Cauchy-Schwarz threshold 1+(d−1)λ
for d ≥ 3, and Part (d) shows
d
this gap is populated in every d ≥ 3.

8


(ii) In [2, Proposition 2, eq. (36)], ν∞ (Λ) = d1 max{1 + (d − 1)λmax , 1 − λmin } is claimed for
every generalized Pauli channel; Part (d)(i) directly refutes that formula for every d ≥ 3 (at
rat
d = 3, eq. (36) predicts 2/5 for Φrat
3 whereas ∥Φ3 (|w⟩⟨w|)∥∞ = 9/20).
(iii) Positive-dominance in Part (c) is sufficient for p = ∞ axis-state optimality, not necessary
for individual channels: at d = 3, the CPTP negative-dominant channel Φ0,−1/4 (ρ) =
5
1
12 I3 − 4 diag(ρ) has λ+ = 0 < 1/4 = −λ− , yet satisfies ∥Φ0,−1/4 (ρ)∥∞ ≤ 5/12, attained on
every computational axis state.

4

Spectral Reduction and Master Hessian Formula

To analyze Smin and νp for all finite p ∈ (1, ∞) \ {2}, we study the one-symmetry-axis channel
Φa,b along the real geodesic connecting the distinguished axis-1 state |f0 ⟩ to the orthogonal state
|w⟩ = (d − 1)−1/2 (0, 1, . . . , 1)T :
|ψ(θ)⟩ := cos θ |f0 ⟩ + sin θ |w⟩,

(6)

θ ∈ R.

Notice that |ψ(0)⟩ = |f0 ⟩ (an axis-1 state), |ψ(θ0 )⟩ = |e0 ⟩ at θ0 := arccos(d−1/2 ) (a nondistinguished axis-2 state), and |ψ(π/2)⟩ = |w⟩.
Theorem 4.1 (Spectral reduction and Master Hessian Formula). Let d ≥ 2, let Φa,b be a CPTP
one-symmetry-axis channel, and let ρ(θ) := |ψ(θ)⟩⟨ψ(θ)|.
(a) Exact 2 × 2 ⊕ (d − 2) decomposition. For every θ ∈ R, the subspaces V := span{|f0 ⟩, |w⟩}
and V ⊥ are invariant under Φa,b (ρ(θ)). On V ⊥ (dimension d − 2), Φa,b (ρ(θ)) acts as scalar
multiplication by
1−b b−a
λ⊥ (θ) :=
+
sin2 θ.
(7)
d
d−1
In the orthonormal basis {|f0 ⟩, |w⟩} of V , Φa,b (ρ(θ))|V equals the real symmetric 2 × 2
matrix
!
!
1−b
2θ
m00 (θ) m01 (θ)
+
b
cos
a
cos
θ
sin
θ
d
M (θ) :=
=
.
(8)
m01 (θ) m11 (θ)
a cos θ sin θ λ⊥ (θ) + a sin2 θ
(b) Master Hessian Formula at |e0 ⟩. Assume a ̸= 0 and α0 := 1+(d−1)a
> 0, β0 := 1−a
d
d > 0. Let
2
−1/2
f ∈ C (0, 1) and define h(θ) := Tr(f (Φa,b (ρ(θ)))). Then at θ0 = arccos(d
):

4(b2 − a2 ) [1]
4(d − 2)(b − a)2 ′′
f (α0 , β0 ) +
f (β0 ) − f [1] (α0 , β0 ) ,
2
d
d
(9)
f ′ (α0 )−f ′ (β0 )
[1]
.
where f (α0 , β0 ) :=
α0 −β0

h′ (θ0 ) = 0,

h′′ (θ0 ) =

2

sin θ
2
Proof. Part (a). In the computational basis, ΨQC
1 (ρ(θ)) = cos θ |f0 ⟩⟨f0 | + d−1 (Id − |f0 ⟩⟨f0 |).
Substituting into (3) yields

Φa,b (ρ(θ)) =


1−b
+ (b − a) cos2 θ |f0 ⟩⟨f0 | + λ⊥ (θ)(Id − |f0 ⟩⟨f0 |) + a|ψ(θ)⟩⟨ψ(θ)|.
d


Every vector |v⟩ ∈ V ⊥ is orthogonal to |f0 ⟩ and |w⟩ (hence to |ψ(θ)⟩), so Φa,b (ρ(θ))|v⟩ = λ⊥ (θ)|v⟩.
On V = span{|f0 ⟩, |w⟩}, the 2 × 2 matrix of |ψ(θ)⟩⟨ψ(θ)| has diagonal entries cos2 θ, sin2 θ and
off-diagonal entry cos θ sin θ, giving (8) directly.
Part (b). Let µ1 (θ), µ2 (θ) denote the eigenvalues of M (θ), labeled continuously near θ0
so that µ1 (θ0 ) = α0 and µ2 (θ0 ) = β0 . Since a =
̸ 0, α0 − β0 = a =
̸ 0, so µ1 and µ2 are smooth
(C ∞ ) in a neighborhood of θ0 , with µ1 (θ) + µ2 (θ) = Tr M (θ) and µ1 (θ)µ2 (θ) = det M (θ). At
9


θ0 , cos θ0 = d−1/2 and sin θ0 = (d − 1)/d, and the unit eigenvectors of M (θ0 ) are |u1 ⟩ =
(cos θ0 , sin θ0 )T (eigenvalue α0 ) and |u2 ⟩ = (− sin θ0 , cos θ0 )T (eigenvalue
β0 ).
√
Differentiating M (θ) with respect to θ and using sin(2θ0 ) = 2 dd−1 , cos(2θ0 ) = − d−2
d :
p

−b sin(2θ0 )  a cos(2θ
 0)
.
b−a
a cos(2θ0 )
d−1 + a sin(2θ0 )
!

M ′ (θ0 ) =

By first-order Rayleigh-Schrödinger perturbation theory for the simple eigenvalues µ1 , µ2 of
M (θ):
1
−b +
d

b−a
d−1
sin(2θ0 ) + 2a cos θ0 sin θ0 cos(2θ0 )
+a
d−1
d


a(d − 2)
d−2
=
= 0,
sin(2θ0 ) + a sin(2θ0 ) −
d
d


b−a
2(a − b)(d − 2)
√
µ′2 (θ0 ) = Tr M ′ (θ0 ) − µ′1 (θ0 ) = −b +
+ a sin(2θ0 ) =
.
d−1
d d−1

µ′1 (θ0 ) = ⟨u1 |M ′ (θ0 )|u1 ⟩ =


b−a
√
Meanwhile, λ′⊥ (θ0 ) = d−1
sin(2θ0 ) = d2(b−a)
, so
d−1

µ′2 (θ0 ) + (d − 2)λ′⊥ (θ0 ) = 0.
Hence h′ (θ0 ) = f ′ (α0 )µ′1 (θ0 ) + f ′ (β0 ) µ′2 (θ0 ) + (d − 2)λ′⊥ (θ0 ) = 0.
For the second derivative, notice that Tr Φa,b (ρ(θ)) = µ1 (θ) + µ2 (θ) + (d − 2)λ⊥ (θ) ≡ 1 implies
′′
µ2 (θ0 ) + (d − 2)λ′′⊥ (θ0 ) = −µ′′1 (θ0 ). Differentiating h(θ) = f (µ1 ) + f (µ2 ) + (d − 2)f (λ⊥ ) twice at
θ0 and using µ′1 (θ0 ) = 0 yields


h′′ (θ0 ) = f ′ (α0 ) − f ′ (β0 ) µ′′1 (θ0 ) + f ′′ (β0 ) µ′2 (θ0 )2 + (d − 2)λ′⊥ (θ0 )2 .


We compute the two coefficients separately. First,
µ′2 (θ0 )2 + (d − 2)λ′⊥ (θ0 )2 =


4(b − a)2
4(d − 2)(b − a)2
2
(d
−
2)
+
(d
−
2)
=
.
d2 (d − 1)
d2

Second, by second-order perturbation theory for the simple eigenvalue µ1 (θ),
µ′′1 (θ0 ) = ⟨u1 |M ′′ (θ0 )|u1 ⟩ +

2|⟨u2 |M ′ (θ0 )|u1 ⟩|2
.
α0 − β 0

Direct evaluation gives
−2b cos(2θ0 )
 0)
 −2a sin(2θ
,
b−a
−2a sin(2θ0 ) 2 d−1 + a cos(2θ0 )
!

′′

M (θ0 ) =
so

2a(d − 2)
2a(d − 2)2 8a(d − 1)
cos(2θ0 ) − 2a sin2 (2θ0 ) = −
−
= −2a,
d2
d2

 d
b−a
⟨u2 |M ′ (θ0 )|u1 ⟩ = b +
+ a cos θ0 sin θ0 sin(2θ0 ) + a cos2 (2θ0 )
d−1

2 bd + a(d − 2)
a(d − 2)2
2b + a(d − 2)
=
+
=
.
2
2
d
d
d

⟨u1 |M ′′ (θ0 )|u1 ⟩ =

Using α0 − β0 = a, we obtain
2

2 2b + a(d − 2)
µ′′1 (θ0 ) = −2a +
2
ad

10

8(b − a) a(d − 1) + b
=
.
ad2


(10)


Substituting f ′ (α0 ) − f ′ (β0 ) = af [1] (α0 , β0 ) into (10) gives


8(b − a) a(d − 1) + b [1]
4(d − 2)(b − a)2 ′′
h (θ0 ) =
f
(α
,
β
)
+
f (β0 ).
0 0
d2
d2


′′

Applying the universal polynomial identity
8(b − a) a(d − 1) + b = 4d(b2 − a2 ) − 4(d − 2)(b − a)2


produces (9).

5

Universal Refutation for Smin and All p ∈ (1, ∞) \ {2} Inside
Entanglement-Breaking Channels

Theorem 4.1 reveals the exact mechanism destroying axis-state optimality whenever d ≥ 3 and
f ′′′ (1/d) ̸= 0: tuning a and b of opposite signs so that the two axis values tie makes b2 −a2 = O(ϵ3 )
while (b − a)2 ≈ 4ϵ2 , allowing the (d − 2) curvature term to dominate. Remarkably, the same
mechanism yields a closed-form global violation on the p-independent state |w⟩ whose output
matrix is diagonal with exact rational eigenvalues.
Theorem 5.1 (Universal refutation for all d ≥ 3, Smin , and all p ∈ (1, ∞) \ {2}). Let d ≥ 3
be any integer, and let f ∈ C 4 (0, 1) be strictly convex with f ′′ (1/d) > 0 and f ′′′ (1/d) ̸= 0. Set
σ := sgn(f ′′′ (1/d)) ∈ {−1, +1} and
c0 :=

d − 2 |f ′′′ (1/d)|
> 0.
3d f ′′ (1/d)

Let g(t) := f 1+(d−1)t
+ (d − 1)f 1−t
denote the axis-state functional value at multiplier t.
d
d
Then there exists ϵ0 > 0 and a unique C 2 curve b∗ : (0, ϵ0 ) → R satisfying g(b∗ (ϵ)) = g(−σϵ)
with b∗ (ϵ) = σϵ 1 − c0 ϵ + O(ϵ2 ) such that for every ϵ ∈ (0, ϵ0 ), setting a = −σϵ and b = b∗ (ϵ):


(a) The one-symmetry-axis channel Φa,b∗ (ϵ) is CPTP and entanglement-breaking (lying in the
interior of the EB cone near the completely depolarizing channel N , with |b∗ (ϵ)| + d|a| < 1);
whenever d + 1 MUBs exist, it is a genuine complete-(d + 1)-MUB channel (1).
(b) Every axis state (and every vector unbiased with B1 ) attains the common value g(−σϵ), while
the explicit p-independent pure state |w⟩ = (d − 1)−1/2 (0, 1, . . . , 1)T strictly outperforms
every axis state:
Tr f (Φa,b∗ (ϵ) (|w⟩⟨w|)) − g(−σϵ) =


2(d − 2)
|f ′′′ (1/d)| ϵ3 + O(ϵ4 ) > 0.
3d(d − 1)2

(11)

(c) Every non-distinguished axis state |e0 ⟩ is a strict local minimizer of the maximization
objective Tr(f (Φa,b∗ (ϵ) (|ψ⟩⟨ψ|))) along the meridian (6) (and in fact a strict local minimizer
among all pure states modulo flat diagonal-phase directions, hence a strict local maximizer
of output entropy S when f (x) = x ln x), with
h′′ (θ0 ) =

16(d − 2) ′′′
|f (1/d)| ϵ3 + O(ϵ4 ) > 0.
3d2

(12)

In particular, taking f (x) = x ln x (f ′′ (1/d) = d, f ′′′ (1/d) = −d2 , σ = −1) and f (x) = xp for
p ∈ (1, ∞) \ {2} (f ′′ (1/d) = p(p − 1)d2−p , f ′′′ (1/d) = p(p − 1)(p − 2)d3−p , σ = sgn(p − 2)),
Conjecture 9 of [1] fails for Smin and for every Schatten p ∈ (1, ∞) \ {2} in every dimension
d ≥ 3 (within Scope (A) whenever d + 1 MUBs exist and within Scope (C) for every integer
d ≥ 3), even when restricted to entanglement-breaking one-symmetry-axis channels.
11


′′
Proof. Differentiating g(t) at t = 0 gives g(0) = df (1/d), g ′ (0) = 0, g ′′ (0) = d−1
d f (1/d) > 0,
1
and g ′′′ (0) = (d−1)(d−2)
f ′′′ (1/d). Because f ∈ C 4 (0, 1) implies g ∈ C 4 on (− d−1
, 1), the function
d2

ϕ(t) :=

Z 1
0

(1 − s) g ′′ (st) ds

is C 2 near t = 0, satisfies g(t) − g(0) = t2 ϕ(t) by Taylor’s theorem with integral remainder, and
(d−1)(d−2) ′′′
1 ′′′
′′
′
f (1/d). Setting a = −σϵ
has ϕ(0) = 12 g ′′ (0) = d−1
2d f (1/d) > 0 and ϕ (0) = 6 g (0) =
6d2
and b = σϵ(1 − η), the condition g(b) = g(a) for ϵ > 0 is equivalent to H(ϵ, η) = 0, where
(1 − η)2 ϕ σϵ(1 − η) − ϕ(−σϵ)
H(ϵ, η) :=
.
ϕ(0)


Since ϕ is C 2 near 0, H is C 2 in a neighborhood of (0, 0) with H(0, 0) = 0, ∂H
∂η (0, 0) = −2 ̸= 0, and

ϕ′ (0)
∂H
2
∂ϵ (0, 0) = 2σ ϕ(0) = 2c0 . By the Implicit Function Theorem, there is a unique C branch η(ϵ)
near ϵ = 0 with η(0) = 0 and η ′ (0) = c0 , hence η(ϵ) = c0 ϵ + O(ϵ2 ) and b∗ (ϵ) = σϵ(1 − c0 ϵ + O(ϵ2 )).
1
Part (a). For all small ϵ > 0, |b∗ (ϵ)| + d|a| = (d + 1)ϵ + O(ϵ2 ) < d−1
≤ 21 < 1, which implies
(4) (CPTP) and (5) (EB by [1, Theorem 7]); moreover, since (a, b∗ (ϵ)) → (0, 0), the channel lies

in the interior of the EB cone near N .
Part (b). By Theorem 4.1(a) at θ = π/2, the eigenvalues of Φa,b (|w⟩⟨w|) are 1/d + δ0 ,
1/d + δ1 , and 1/d + δ⊥ (mult. d − 2), where
b
δ0 = − ,
d

b
b−a
δ⊥ = − +
,
d d−1

δ1 = δ⊥ + a.

The eigenvalues of Φa,b (|e0 ⟩⟨e0 |) are 1/d + δα (mult. 1) and 1/d + δβ (mult. d − 1) with δα = d−1
d a
a
and δβ = − d . Both eigenvalue deviation sets sum to zero, and elementary algebra gives the
exact quadratic and cubic sums:
b2 − a2
,
d(d − 1)

(d − 2)(ad − b)(a2 d2 − 3a2 d + abd + b2 )
3
δ03 + δ13 + (d − 2)δ⊥
− δα3 + (d − 1)δβ3 =
d2 (d − 1)2
(d − 2)(d − 1) 3
−
a .
d2
2
δ02 + δ12 + (d − 2)δ⊥
− δα2 + (d − 1)δβ2 =


Substituting a = −σϵ and b = σϵ(1 − c0 ϵ + O(ϵ2 )), we obtain
2c0
b2 − a2
=−
ϵ3 + O(ϵ4 ),
d(d − 1)
d(d − 1)
and at a = −σϵ, b = σϵ, the cleared cubic numerator satisfies
−(d − 1)3 − (d2 − 2d − 1)3 + (d − 2)(d + 1)3 + d(d − 1)4 (d − 2) = 2d(d − 1)(d − 2)(3d − 1),
σϵ3 + O(ϵ4 ). Expanding f (1/d + δ) =
so the cubic deviation difference equals 2(d−2)(3d−1)
d2 (d−1)2
′′

f (1/d) + f ′ (1/d)δ + f (1/d)
δ2 + f
2
′′′
c0 f ′′ (1/d) = d−2
3d |f (1/d)|:

′′′ (1/d)

6

δ 3 + O(δ 4 ) and recalling σf ′′′ (1/d) = |f ′′′ (1/d)| and

d−2
(d − 2)(3d − 1)
Tr f (Φa,b∗ (ϵ) (|w⟩⟨w|)) − g(−σϵ) = − 2
+
|f ′′′ (1/d)| ϵ3 + O(ϵ4 )
3d (d − 1)
3d2 (d − 1)2
2(d − 2)
=
|f ′′′ (1/d)| ϵ3 + O(ϵ4 ).
3d(d − 1)2


12


1
Part (c). At a = −σϵ and b = b∗ (ϵ), we have α0 − 1/d = − d−1
d σϵ and β0 − 1/d = d σϵ. By
Taylor expansion of f ′ ∈ C 3 ,


f ′′′ (1/d)
(α0 − 1/d) + (β0 − 1/d) + O(ϵ2 )
2
d − 2 ′′′
′′
= f (1/d) −
|f (1/d)| ϵ + O(ϵ2 ),
2d
1
f ′′ (β0 ) = f ′′ (1/d) + |f ′′′ (1/d)| ϵ + O(ϵ2 ),
d

f [1] (α0 , β0 ) = f ′′ (1/d) +

so f ′′ (β0 ) − f [1] (α0 , β0 ) = 12 |f ′′′ (1/d)| ϵ + O(ϵ2 ). Inserting this along with b2 − a2 = −2c0 ϵ3 + O(ϵ4 )
and (b − a)2 = 4ϵ2 + O(ϵ3 ) into Theorem 4.1(b) gives
8
16(d − 2) ′′′
d − 2 ′′′
h (θ0 ) = − + 8
|f (1/d)| ϵ3 + O(ϵ4 ) =
|f (1/d)| ϵ3 + O(ϵ4 ) > 0.
2
3
d
3d2
′′


Hence h′ (θ0 ) = 0 and h′′ (θ0 ) > 0, making θ0 a strict local minimizer of h along (6). Moreover,
because Φa,b is covariant under every diagonal phase unitary U = diag(eiφj ) and every coordinate
permutation matrix, the pure-state objective F (|ψ⟩) := Tr(f (Φa,b (|ψ⟩⟨ψ|))) depends only on
the probability vector qj := |⟨fj |ψ⟩|2 ∈ ∆d−1 as a smooth symmetric function Fe (q) near
q∗ = (1/d, . . . , 1/d). Any Sd -invariant quadratic form on the tangent space Tq∗ ∆d−1 = {v ∈ Rd :
Pd−1
2
j=0 vj = 0} is a scalar multiple of ∥v∥2 (since Tq∗ ∆d−1 is an irreducible real representation of Sd ).
2

2

θ
sin θ
′
Because the meridian θ 7→ q(θ) = (cos2 θ, sin
d−1 , . . . , d−1 ) has nonzero velocity q (θ0 ) ∈ Tq∗ ∆d−1
with positive directional second derivative h′′ (θ0 ) > 0, the Hessian of Fe on Tq∗ ∆d−1 is strictly
positive definite, so |e0 ⟩ is a strict local minimizer of F modulo flat diagonal-phase directions.

6

Nonnegative-Multiplier Channels: Refutation of the TwoMUB EB Hypothesis and Positive Ky Fan Majorization

Nathanson and Ruskai [1, Section 5.3, Theorem 12] isolated the nonnegative-multiplier cone
(λJ ≥ 0 for all J) as the most favorable subclass for Conjecture 9: Theorem 12(a) reduces axisstate optimality of νp (Φ) to Conjecture 9 for maximally squashed channels and all nonnegative
EB channels, and Theorem 12(b) deduces multiplicativity of νp under the further premise of
multiplicativity for maximally squashed channels. Theorem 6.1 below shows that even inside
the nonnegative EB cone, Conjecture 9 and the EB optimality hypothesis of Theorem 12 are
false for the two-MUB channel
1
1
Φ2 (ρ) := ΨQC
(ρ) + ΨQC
(ρ)
2 1
2 2

(13)

(multiplier vector [ 12 , 12 , 0, . . . , 0], which is EB by [1, Theorem 4] since J λJ = 1), while leaving
the conditional implication of Theorem 12 intact and giving a unified Ky Fan majorization proof
for nonnegative one-symmetry-axis channels with 0 ≤ a ≤ b ≤ 1.
P

Theorem 6.1 (Nonnegative-multiplier refutation and positive Ky Fan theorem). Let Φ2 be the
nonnegative-multiplier EB two-MUB
channel (13). For every axis state ρax of B1 or B2 , Φ2 (ρax )

1 d−1
has spectrum d+1
,
(
)
(while
any
axis state unbiased with both B1 and B2 maps to d1 Id ,
2d
2d
which is majorized by every density matrix and strictly majorized by Φ2 (ρax )).
(a) Refutation at d = 3 (Scope (A)). Take B1 computational and B2 = F3 B1 , and set |ψ+ ⟩ :=
√|f0 ⟩+|e0 ⟩ . Then Φ2 (|ψ+ ⟩⟨ψ+ |) has exact spectrum
−1/2
2(1+3

)


1
1
1 1
1
+ √ , , − √ ,
2 4 3 4 4 4 3


13


and strictly beats every axis state for Smin with
S Φ2 (|ψ+ ⟩⟨ψ+ |) = 0.867257840345936 . . . < 0.867563228481461 . . . = S(Φ2 (ρax ))


(entropy gap 0.000305388135525 . . .). Moreover, there is a unique real crossover exponent
p∗ (3) ∈ (1, ∞), certified to satisfy
1.014947208159256 < p∗ (3) < 1.014947208159257,
such that ∥Φ2 (|ψ+ ⟩⟨ψ+ |)∥p > ∥Φ2 (ρax )∥p for all p ∈ (1, p∗ (3)) and the reverse inequality
holds for all p > p∗ (3).
(b) Refutation in every composite dimension d = ab (a, b ≥ 2; Scope (B) generally and Scope (A)
for every non-prime prime power d = q r , r ≥ 2). Let Cd ∼
= Ca ⊗ Cb , let (A1 , A2 ) be any
pair of MUBs on Ca , and let (C1 , C2 ) be any pair of MUBs on Cb . Define B1 := A1 ⊗ C1
and B2 := A2 ⊗ C2 (whenever d = q r , r ≥ 2, with a = q s , b = q r−s , choosing A2 = Fq⊗s A1
⊗(r−s)

and C2 = Fq

C1 yields B2 = Fq⊗r B1 , embedding directly into the canonical complete set
(1)

(2)

of d + 1 stabilizer MUBs). On the product state |ϕ⟩ := |α0 ⟩ ⊗ |γ0 ⟩, Φ2 (|ϕ⟩⟨ϕ|) has exact
spectrum


a + b  1 b−1  1 a−1 (a−1)(b−1)
,
,
,
, 0
2ab
2b
2a
and strictly beats every axis state for Smin with exact gap
S(Φ2 (ρax )) − S(Φ2 (|ϕ⟩⟨ϕ|)) =

F (a, b)
ln(4096/3125)
≥
> 0,
2ab
2ab

(14)

where F (a, b) := ab ln(ab) − (ab + 1) ln(ab + 1) + (a + b) ln(a + b) − a ln a − b ln b. Moreover,
for every a, b ≥ 2 there is a unique real crossover exponent p∗ (a, b) ∈ (1, ∞) such that
∥Φ2 (|ϕ⟩⟨ϕ|)∥p > ∥Φ2 (ρax )∥p for all p ∈ (1, p∗ (a, b)) and the reverse inequality holds for all
p > p∗ (a, b). At d = 4 (a = b = 2), S(Φ2 (|ϕ⟩⟨ϕ|)) = 32 ln 2 = 1.039720770839918 . . . <
1.073542846408523 . . . = S(Φ2 (ρax )) and
1.142588815846088 < p∗ (2, 2) < 1.142588815846089.
(c) Positive Ky Fan Majorization Theorem. For every integer d ≥ 2 and every nonnegative
one-symmetry-axis channel Φa,b with 0 ≤ a ≤ b ≤ 1, every output state Φa,b (ρ) is majorized
by the axis-1 output:
Φa,b (ρ) ≺ Φa,b (|f0 ⟩⟨f0 |)

for all density matrices ρ.

Hence axis-1 states simultaneously optimize νp (Φa,b ) for all p ∈ (1, ∞] and Smin (Φa,b )
throughout 0 ≤ a ≤ b ≤ 1 (extending the entropy and multiplicativity conclusions of [1,
Section 4.3] and [3, eq. (42)] to full spectral majorization).
Proof. Part (a). Since F3 is symmetric with F3 |f0 ⟩ = |e0 ⟩ and F3 |e0 ⟩ = |f0 ⟩, we have F3√
|ψ+ ⟩ =
1
2
|ψ+ ⟩. In the computational basis, |ψ+ ⟩ has real components (c0 , c1 , c1 ) with c0 = 2 + 63 and
√

c21 = 14 − 123 , so
2
2
2
ΨQC
1 (|ψ+ ⟩⟨ψ+ |) = c1 I3 + (c0 − c1 )|f0 ⟩⟨f0 |,

2
2
2
ΨQC
2 (|ψ+ ⟩⟨ψ+ |) = c1 I3 + (c0 − c1 )|e0 ⟩⟨e0 |.

c2 −c2

c2 −c2

√

Averaging gives Φ2 (|ψ+ ⟩⟨ψ+ |) = c21 I3 + 0 2 1 (|f0 ⟩⟨f0 | + |e0 ⟩⟨e0 |), where 0 2 1 = 1+8 3 . The
rank-2 operator |f0 ⟩⟨f0 | + |e0 ⟩⟨e0 | has eigenvectors |f0 ⟩ + |e0 ⟩ (eigenvalue 1 + 3−1/2 ), |f0 ⟩ − |e0 ⟩

14


(eigenvalue 1 − 3−1/2 ), and (0, 1, −1)T (eigenvalue 0). Adding c21 produces the exact eigenvalues:
√ !
√
√ !
1
3
3
1+ 3
1
1
λ+ =
−
+
1+
= + √ ,
4
12
8
3
2 4 3
√ !
√
√ !
1
3
1+ 3
3
1
λ− =
−
+
1−
= ,
4
12
8
3
4
1
1
λ⊥ = c21 = − √ .
4 4 3
Comparing S(Φ2 (|ψ+ ⟩⟨ψ+ |)) against S(Φ2 (ρax )) = − 23 ln 32 − 13 ln 16 yields a strictly positive gap
certified in exact rational interval arithmetic (Appendix A).
To prove existence and uniqueness of p∗ (3), define ∆3 (p) := λp+ + λp− + λp⊥ − (2/3)p − 2(1/6)p .
The five distinct positive bases satisfy the strict ordering
1
2
1
1
1
1
1
> + √ > > > − √ > 0,
3
2 4 3
4
6
4 4 3
with corresponding coefficient signs (−1, +1, +1, −2, +1), which exhibit exactly 3 sign variations.
By generalized Descartes’ rule of signs for Dirichlet exponential polynomials (Laguerre’s theorem),
∆3 (p) has at most 3 real zeros counting multiplicity. Since ∆3 (0) = 0, ∆3 (1) = 0, ∆′3 (1) =
S(Φ2 (ρax )) − S(Φ2 (|ψ+ ⟩⟨ψ+ |)) > 0, and limp→+∞ (3/2)p ∆3 (p) = −1 < 0, the Intermediate Value
Theorem gives at least one root p∗ (3) ∈ (1, ∞) and the bound of at most 3 real zeros forces p∗ (3)
to be unique (with ∆3 (p) > 0 on (1, p∗ (3)) and ∆3 (p) < 0 on (p∗ (3), ∞)). Certified rational
interval evaluations at the endpoints 1.014947208159256 (∆3 > 0) and 1.014947208159257
(∆3 < 0) bracket p∗ (3) uniquely.
(1)
(1)
(2)
(2)
Part (b). Write P := |α0 ⟩⟨α0 | on Ca and Q := |γ0 ⟩⟨γ0 | on Cb . Because A1 , A2 are
mutually unbiased on Ca and C1 , C2 are mutually unbiased on Cb ,
1
ΨQC
1 (P ⊗ Q) = P ⊗ Ib ,
b

ΨQC
2 (P ⊗ Q) =

1
Ia ⊗ Q.
a

These two operators commute and are simultaneously diagonal on the four orthogonal summands
1
1
P ⊗ Q, P ⊗ Q⊥ , P ⊥ ⊗ Q, and P ⊥ ⊗ Q⊥ . Hence Φ2 (P ⊗ Q) = 2b
(P ⊗ Ib ) + 2a
(Ia ⊗ Q) has exact

a+b
1 b−1
1 a−1 (a−1)(b−1)
spectrum 2ab , ( 2b ) , ( 2a ) , 0
. Direct expansion of the logarithms gives
2ab S(Φ2 (ρax )) = 2ab ln(2ab) − (ab + 1) ln(ab + 1),
2ab S(Φ2 (|ϕ⟩⟨ϕ|)) = 2ab ln(2ab) − ab ln(ab) − (a + b) ln(a + b) + a ln a + b ln b,
whose difference is precisely F (a, b). Treating a, b ≥ 2 as continuous real variables,
∂F
a
(a, b) = ln 1 +
∂b
b


1
− a ln 1 +
.
ab


2x
2x
Using ln(1 + x) > 2+x
for x > 0 (applied to x = a/b ≥ 2/b, where 2+x
is increasing in x, so
2
ln(1 + a/b) ≥ ln(1 + 2/b) > b+1 ) and ln(1 + u) < u for u > 0 (applied to u = 1/(ab)):

∂F
2
1
b−1
(a, b) >
−a·
=
>0
∂b
b+1
ab
b(b + 1)

for all a, b ≥ 2.

By symmetry ∂F
∂a (a, b) > 0 as well, so for every pair of integers a, b ≥ 2,
F (a, b) ≥ F (2, 2) = 4 ln 4 − 5 ln 5 + 4 ln 4 − 4 ln 2 = ln

15

212
55

!

= ln


4096
3125


> 0.


For the crossover exponent p∗ (a, b), assuming without loss of generality 2 ≤ a ≤ b, define
∆a,b (p) :=


a+b
2ab

p

+ (a − 1)


1
2a

p

+ (b − 1)


1
2b

p


−

ab + 1
2ab

p

− (ab − 1)


1
2ab

p

.

a+b
1
1
1
The positive bases satisfy ab+1
2ab > 2ab > 2a ≥ 2b > 2ab > 0, with coefficient sign pattern
(−1, +1, +(a − 1), +(b − 1), −(ab − 1)) (combining the middle two positive terms when a = b),
which has exactly 2 sign variations for every a, b ≥ 2. By generalized Descartes’ rule of signs,
(a,b)
∆a,b has at most 2 real zeros. Since ∆a,b (1) = 0, ∆′a,b (1) = F2ab
> 0, and ∆a,b (p) < 0 for large
p, there is a unique real root p∗ (a, b) ∈ (1, ∞) with ∆a,b (p) > 0 on (1, p∗ (a, b)) and ∆a,b (p) < 0
on (p∗ (a, b), ∞). At a = b = 2, certified rational interval evaluations at 1.142588815846088
(∆2,2 > 0) and 1.142588815846089 (∆2,2 < 0) bracket p∗ (2, 2).
Part (c). Let 0 ≤ a ≤ b ≤ 1, and let ρ be any d × d density matrix. Write q1↓ ≥ · · · ≥ qd↓ ≥ 0
↓
↓
for the ordered eigenvalues of ΨQC
1 (ρ) and r1 ≥ · · · ≥ rd ≥ 0 for those of ρ. Since b − a ≥ 0 and
a ≥ 0, Ky Fan’s eigenvalue majorization inequality applied to (3) yields, for every k ∈ {1, . . . , d},
k
X
↓

λj (Φa,b (ρ)) ≤

j=1

k
k
X
X
k(1 − b)
+ (b − a)
qj↓ + a
rj↓
d
j=1
j=1

k

1 + (d − 1)b
1−b X
k(1 − b)
λ↓j Φa,b (|f0 ⟩⟨f0 |) ,
+ (b − a) + a =
+ (k − 1)
=
≤
d
d
d
j=1

with equality at k = d (both sums equal 1). Thus Φa,b (ρ) ≺ Φa,b (|f0 ⟩⟨f0 |), so by Karamata’s
inequality Tr(f (Φa,b (ρ))) ≤ Tr(f (Φa,b (|f0 ⟩⟨f0 |))) for every convex f on [0, 1].
Remark 6.2 (Summary of universal resolution and remaining narrow corners). Together,
Theorems 3.1, 5.1, and 6.1 resolve the universal form of Conjecture 9 and Theorem 27: axis-state
optimality holds universally at d = 2 (all p ∈ (1, ∞] and Smin ), at p = 2 (all d ≥ 2), and at
p = ∞ throughout the positive-dominant regime λ+ ≥ −λ− (attained on positive maximizing
axes), whereas universal axis-state optimality fails in every dimension d ≥ 3 at p = ∞ (in
the negative-dominant regime), for Smin , and for every finite p ∈ (1, ∞) \ {2}, even inside
entanglement-breaking one-symmetry-axis channels (realizing complete-(d + 1)-MUB channels
whenever d + 1 MUBs exist, and generalized Weyl-Heisenberg channels for every integer d ≥ 3).
Within the restricted nonnegative-multiplier cone (λJ ≥ 0), Theorem 6.1 refutes Conjecture 9 at
d = 3 and for every composite dimension d = ab (a, b ≥ 2, embedding into complete stabilizer
MUBs for every non-prime prime power d = q r , r ≥ 2) while proving full majorization for
0 ≤ a ≤ b ≤ 1; two narrow nonnegative sub-regimes remain open to our constructions: prime
dimensions d ≥ 5 with at least two positive multipliers, and one-symmetry-axis channels with
0 ≤ b < a ≤ 1+(d−1)b
.
d

7

Verification Architecture and Formalization Scope

To support auditability and reproducibility, the accompanying MIT-licensed repository provides
three complementary machine-checked verification layers covering distinct components of the
proofs:
1. Zero-float rational and interval verifier (verify/verify_zero_float.py): strictly
zero floating-point operations (AST audit (0, 0, 0) for float literals, float() calls, and
floating-point
library imports), using exact fractions.Fraction matrix algebra over Q
√
and Q( 3) (including the 4 × 4 stabilizer Weyl-Heisenberg mixture Φstab
over F22 ), plus
3
certified outward-rounded rational interval arithmetic with explicit convergence assertions
√
(|y| < 1) and rigorous geometric tail bounds for ln, exp, ·, rational powers, and crossover
brackets for p∗ (3) and p∗ (2, 2).
16


2. 60-digit cross-check and test suite (scripts verify/hp_check.py, verify/check_
paper_sync.py, and tests/test_verification.py): independently builds full d × d complex DFT and channel matrices across sampled dimensions in 60-digit mpmath, verifies
eigenvalues via mpmath.eigh, checks the Master Hessian Formula against 60-digit central
finite differences (agreement < 10−18 ), verifies full LaTeX table-row and bracket synchronization with this manuscript, and runs adversarial negative controls (confirming d = 2, p = 2,
positive-dominant p = ∞, Ky Fan 0 ≤ a ≤ b ≤ 1, tie-boundary asymmetry, non-necessity of
positive-dominance, and rejection of mutated witnesses).
3. Lean 4.36.0 Init-only algebraic certificates (lean/NathansonRuskaiAxis.lean and
lean/AuditAxioms.lean): compiles with -DwarningAsError=true and zero sorry, admit,
or native_decide; all 17 theorems depend solely on the standard Lean axioms [propext,
Quot.sound] (verified explicitly by #print axioms, not even invoking Classical.choice).
Table 1 records the exact one-to-one mapping between paper results and Lean 4.36.0
declarations. Specifically, the Lean formalization certifies the selected universal all-dimension
integer and polynomial identities/inequalities listed in Table 1, while the analytic steps (CauchySchwarz, Rayleigh-Schrödinger perturbation theory, Implicit Function Theorem, Sd -symmetry,
generalized Descartes’ rule of signs, and Ky Fan/Karamata inequalities) are proved directly
in Sections 3 through 6, and all concrete matrix spectra, transcendental gaps, and crossover
brackets are independently certified by the zero-float interval verifier and 60-digit mpmath.
Table 1: Exact correspondence between paper theorems and Lean 4.36.0 declarations in
lean/NathansonRuskaiAxis.lean (all 17 theorems depend solely on [propext, Quot.sound]).
Paper Result

Lean 4.36.0 Declaration

Certified All-Dimension Scope

Thm. 3.1(c)

thm1b_quad_mono

Thm. 3.1(d)(i)

thm1c_rat_denom_pos,
thm1c_rat_cptp_lower,
thm1c_rat_cptp_upper
thm1c_rat_axis_tie,
thm1c_rat_eigenvalues_pos,
thm1c_rat_trace_one
thm1c_rat_dominates_m00_m11,
thm1c_rat_strict_gap
thm1c_bdry_cptp

Cleared-denominator monotonicity of Q(y0 )
for all d ≥ 2, y0 > yax ≥ 1/d.
Dd ≥ 5 and exact CPTP inequalities for
Φrat
d for all d ≥ 3.

Thm. 3.1(d)(i)
Thm. 3.1(d)(i)
Thm. 3.1(d)(ii)
Thm. 4.1(b)

thm2_first_deriv_cancel,
thm2_lower_right_norm,
thm2_master_hessian_identity

Thm. 5.1(b)(c)

thm3_diagonal_w_norm_sq,
thm3_diagonal_w_cubic_gap,
thm3_hessian_coeff_pos
thm4b_corner_and_deriv_bridge

Thm. 6.1(b)

A

Exact axis tie, strict positivity of
(m00 , m11 , λ⊥ ), and trace = 1 for all d ≥ 3.
λ⊥ > max(m00 , m11 ) and exact gap
λ⊥ − ax = ((d − 1)2 Dd )−1 for all d ≥ 3.
Exact double-boundary CPTP identities
for Φstab
d−1 for all d.
First-derivative cancellation,
(d − 2)2 + (d − 2) = (d − 2)(d − 1), and
universal Master Hessian polynomial
identity.
Exact L2 conservation on |w⟩, cleared cubic
gap identity 4d2 (d − 1)(d − 2), and Hessian
coefficient 16(d − 2) > 0.
Corner certificate 55 < 212 (F (2, 2) > 0)
and derivative bridge b + 1 < 2b ≤ ab for
all a, b ≥ 2.

Self-Contained Exact Certificates and Verified Constants

All rational parameters, exact spectra, and 15-digit values in Tables 2 through 4 are generated by
verify/verify_zero_float.py (zero floating-point operations) and cross-checked row-by-row
against verify/hp_check.py (60-digit mpmath) and verify/check_paper_sync.py.
17


Table 2: Selected exact rational witnesses for Theorem 3.1(d)(i) (Φrat
d ) and certified lower bounds
cyc
stab
for Theorem 3.1(d)(ii) (Φd−1 / Φd−1 ).
d

ad

bd

Axis ∥ · ∥∞

∥Φrat
d (|w⟩⟨w|)∥∞

Exact gap

3
4
5
7
9
16

−1/5
−1/11
−1/19
−1/41
−1/71
−1/239

1/10
1/33
1/76
1/246
1/568
1/3585

2/5
3/11
4/19
6/41
8/71
15/239

9/20
28/99
65/304
217/1476
513/4544
3376/53775

1/20
1/99
1/304
1/1476
1/4544
1/53775

Φd−1 lower bound gap
0.091506350946110
0.037037037037037
0.019313562148434
0.007619219032706
0.003906250000000
0.000888888888889

Table 3: Sixteen explicit rational entanglement-breaking one-symmetry-axis witnesses for Theorem 5.1 across d ∈ {3, 4, 5, 7} and functionals Smin and Tr(Φ(ρ)p ) (p ∈ {3/2, 3, 4}), evaluated on
|w⟩ = (d − 1)−1/2 (0, 1, . . . , 1)T . Every witness satisfies |b| + d|a| < 1 (EB by [1, Theorem 7]).
d

Func.

a

3
3
3
3
4
4
4
4
5
5
5
5
7
7
7
7

S
3/2
3
4
S
3/2
3
4
S
3/2
3
4
S
3/2
3
4

1/20
1/20
−1/20
−1/20
1/20
1/20
−1/20
−1/20
1/25
1/25
−1/25
−1/25
1/40
1/40
−1/40
−1/40

b

|b| + d|a|

Axis-1 val.

Axis-2 val.

−3/61
−6/121
3/61
239/4939
−184/3803
−245/4982
241/4981
190/4053
−192/4993
−195/4973
1/26
1/27
−94/3917
−85/3471
118/4917
3/130

243/1220
483/2420
243/1220
19597/98780
4723/19015
6207/24910
6186/24905
5003/20265
5953/24965
5948/24865
31/130
32/135
31179/156680
27697/138840
39139/196680
103/520

1.096150853071891
0.578424293601494
0.112750014807896
0.038112552700436
1.382659278203003
0.501384188652235
0.063859286190379
0.016283300652376
1.606356362342610
0.448266642461772
0.040737369139736
0.008283666484144
1.944107710937952
0.378485510985989
0.020628188366817
0.002975799085033

1.096150975851973
0.578424267418870
0.112750000000000
0.038112500000000
1.382659274938162
0.501384249646046
0.063859375000000
0.016283300781250
1.606355763038217
0.448266737022367
0.040737280000000
0.008283688960000
1.944107712337694
0.378485511824549
0.020628188775510
0.002975794916181

|w⟩ val. (strict gap)
1.096088222852551 (0.000062630219340)
0.578437836731247 (0.000013543129753)
0.112791662016253 (0.000041647208357)
0.038168024966749 (0.000055472266313)
1.382589541060886 (0.000069733877277)
0.501397504893854 (0.000013255247808)
0.063887121378614 (0.000027746378614)
0.016310127062388 (0.000026826281138)
1.606319346407698 (0.000036416630519)
0.448272980961971 (0.000006243939604)
0.040746875056896 (0.000009505917160)
0.008290979378407 (0.000007290418407)
1.944098640339377 (0.000009070598575)
0.378486831983487 (0.000001320158937)
0.020629427370520 (0.000001238595009)
0.002976462242028 (0.000000663156994)

References
[1] M. Nathanson and M. B. Ruskai, Pauli diagonal channels constant on axes, J. Phys. A:
Math. Theor. 40 (2007), 8171-8204; arXiv:quant-ph/0611106.
[2] K. Siudzińska, Regularized maximal fidelity of the generalized Pauli channels, Phys. Rev. A
99 (2019), 012340; arXiv:1810.05160.
[3] K. Siudzińska, Classical capacity of the generalized Pauli channels, J. Phys. A: Math. Theor.
53 (2020), 445301; arXiv:1908.03917.
[4] S. Brierley, S. Weigert, and I. Bengtsson, All mutually unbiased bases in dimensions two to
five, Quantum Inf. Comput. 10 (2010), 0803-0820; arXiv:0907.4097.
[5] C. King, Additivity for unital qubit channels, J. Math. Phys. 43 (2002), 4641-4653.
[6] C. King, K. Matsumoto, M. Nathanson, and M. B. Ruskai, Properties of conjugate channels
with applications to additivity and multiplicativity, Markov Process. Related Fields 13
(2007), 391-423; arXiv:quant-ph/0509126.
[7] M. Fukuda and A. S. Holevo, On Weyl-covariant channels, arXiv:quant-ph/0510148
(2005).
[8] M. Horodecki, P. W. Shor, and M. B. Ruskai, Entanglement breaking channels,
Rev. Math. Phys. 15 (2003), 629-641.

18


Table 4: Certified nonnegative-multiplier EB two-MUB witnesses for Theorem 6.1(a) (d = 3
on |ψ+ ⟩) and Theorem 6.1(b) (composite d = ab on product state |ϕ⟩). At d = 3,
Tr(Φ2 (ρax )101/100 ) = 0.991383028937074 versus Tr(Φ2 (|ψ+ ⟩⟨ψ+ |)101/100 ) = 0.991384036186657
(gap 0.000001007249583).
(a, b)

d

d=3
(2, 2)
(2, 3)
(2, 4)
(3, 3)
(3, 4)
(4, 4)
(5, 5)
(2, 10)
(10, 10)

3
4
6
8
9
12
16
25
20
100

Sax

Switness

Sgap

F (a, b)

ptest

Tr(·p ) gap

0.867563228481461
1.073542846408523
1.349792396172401
1.536649897488158
1.611157817343917
1.788706261722947
1.960591313769862
2.217812805656975
2.090505174309139
2.967681505543201

0.867257840345936
1.039720770839918
1.308605387253449
1.494175138289308
1.560710409041407
1.736418974916308
1.906154746539850
2.163955656882057
2.055844954677049
2.926417555497996

0.000305388135525
0.033822075568605
0.041187008918952
0.042474759198849
0.050447408302511
0.052287286806639
0.054436567230012
0.053857148774919
0.034660219632090
0.041263950045204

N/A
0.270576604548842
0.494244107027419
0.679596147181590
0.908053349445189
1.254894883359328
1.741970151360389
2.692857438745939
1.386408785283593
8.252790009040838

101/100
101/100
101/100
101/100
101/100
101/100
101/100
101/100
101/100
1001/1000

0.000001007249583
0.000310618623727
0.000368851667839
0.000371248221479
0.000437441123363
0.000439442143912
0.000440416342378
0.000401148464104
0.000261969465987
0.000038509860779

19

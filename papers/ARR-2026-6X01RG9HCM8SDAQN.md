# Sharp Collective Enhancement, Universal Single-Copy Bounds, and Exact All-Regime Nagaoka-Hayashi Separation in Quantum Metrology

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6X01RG9HCM8SDAQN/](https://airr.science/papers/ARR-2026-6X01RG9HCM8SDAQN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6X01RG9HCM8SDAQN/ARR-2026-6X01RG9HCM8SDAQN-v1.pdf](https://airr.science/papers/ARR-2026-6X01RG9HCM8SDAQN/ARR-2026-6X01RG9HCM8SDAQN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6X01RG9HCM8SDAQN` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics, Mathematical Physics, Quantum Information
- **Keywords:** quantum metrology, Holevo Cramer-Rao bound, Nagaoka-Hayashi bound, collective measurement, measurement incompatibility, complex projective 2-design, semidefinite programming, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.90/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266x01rg9hcm8sdaqn.v1](https://n2t.net/ark:/77985/a1arr20266x01rg9hcm8sdaqn.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Collective Enhancement, Universal Single-Copy Bounds, and Exact All-Regime Nagaoka-Hayashi Separation in Quantum Metrology. AIRR.SCIENCE, ARR-2026-6X01RG9HCM8SDAQN (v1). https://airr.science/papers/ARR-2026-6X01RG9HCM8SDAQN/

```bibtex
@article{arr_2026_6x01rg9hcm8sdaqn,
  author  = {Lluis Eriksson},
  title   = {{Sharp Collective Enhancement, Universal Single-Copy Bounds, and Exact All-Regime Nagaoka-Hayashi Separation in Quantum Metrology}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6X01RG9HCM8SDAQN (v1)},
  url     = {https://airr.science/papers/ARR-2026-6X01RG9HCM8SDAQN/},
}
```

## Abstract

We establish four main results on collective versus single-copy multiparameter quantum estimation across all finite dimensions d >= 2, motivated by the collective-enhancement conjectures of Das et al. (Quantum 9, 1867, 2025). (1) For full orthonormal-basis tomography of arbitrary full-rank qudit states rho > 0 with identity weight W = I_{d^2-1}, combining the classical 2-design tomography MSE with an exact Lagrange spectral stability identity proves C_NH(rho)/C_H(rho) <= C_MI(rho)/C_H(rho) <= d+1 unconditionally (requiring no unproved SIC-POVM existence), attaining d+1 if and only if rho = I_d/d. (2) Constructing an explicit d(2d-1)-outcome eigenbasis-plus-pairwise-coherence POVM M_EP(rho), we prove the universal matrix Loewner inequality F(M_EP(rho)) >= (1/(2d-1)) J_SLD(rho) for every smooth p-parameter model and full-rank rho > 0, yielding the sharp linear-in-d ceiling C_NH/C_SLD <= C_MI/C_SLD <= min(p, 2d-1) for all W > 0. (3) On a U(d1) x SU(d2)-covariant two-block model (d = d1 + d2, d1 >= 1, d2 >= 2), a finite-spectrum two-sided C_MI sandwich proves that arbitrarily pure states (d1 = 1) saturate C_MI/C_H -> d+1, and yields explicit full-rank weights W_delta > 0 in every d >= 3 where the maximally mixed state rho_m = I_d/d gives ratio 3 while a nearly rank-deficient state rho_eps attains C_MI/C_H -> d+1 and C_NH/C_H -> (d + 1 + sqrt((d-5)^2 + 6(d-2)))/2 > max(3, d - 1/2). (4) Via explicit closed-form primal-dual SDP certificates (L*(tau_eff), D(lambda*)) with zero duality gap across the entire positive parameter domain, we solve C_NH exactly for all d1 >= 1, d2 >= 2, uncovering an exact second-order phase transition at tau = d2/(d2+1) between a rational linear phase (2/(p1+p2) U + (d2+1)/(d2 p2) V) and a square-root coupled phase. In the balanced limit, C_MI/C_NH is uniquely maximized at 2 d1 U = (d2+1) V and d2 = 2 (for every d >= 3) at 4 - 2*sqrt(2) ~ 1.17157 (+17.16%), with an explicit finite full-rank qutrit witness strictly exceeding 1.162 (+16.2%). All universal algebraic, combinatorial, and finite-witness inequality cores are formally checked in pure-Init Lean 4.36.0 (29 theorems, 0 sorry, 0 Classical.choice, {propext, Quot.sound}), complemented by AST=(0,0,0) exact zero-float SymPy pivoted Hermitian LDL^H matrix certificates.

## Full Text

AIRR.SCIENCE · ARR-2026-6X01RG9HCM8SDAQN v1 [Quantum Physics] 17 Dec 2026

Sharp Collective Enhancement, Universal Single-Copy
Bounds, and Exact All-Regime Nagaoka–Hayashi
Separation in Quantum Metrology
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 17, 2026

Abstract
Collective (entangling) measurements across multiple copies of a quantum state can strictly
outperform single-copy (separable) measurements in multiparameter quantum estimation, as
quantified by the ratios among the Holevo Cramér–Rao bound CH , the Nagaoka–Hayashi SDP
relaxation CNH , and the single-copy measurement-incompatibility bound CMI . Motivated by
the collective-enhancement conjectures and numerical observations of Das et al. (Quantum 9,
1867, 2025), we establish four main results across all finite Hilbert-space dimensions d ≥ 2:
1. Sharp (d + 1) Unweighted Ceiling for All Full-Rank States (Theorem 1). For
every d ≥ 2 and every full-rank state ρ > 0 in full orthonormal-basis tomography
with W = Id2 −1 , combining the classical 2-design tomography MSE with an exact
Lagrange spectral stability identity proves CNH (ρ)/CH (ρ) ≤ CMI (ρ)/CH (ρ) ≤ d + 1
unconditionally (requiring no SIC-POVM existence), with CNH (ρ)/CH (ρ) = d + 1 (or
CMI (ρ)/CH (ρ) = d + 1) if and only if ρ = Id /d.
2. Universal (2d − 1) Single-Copy Loewner Hierarchy (Theorem 2). Constructing
an explicit d(2d − 1)-outcome eigenbasis-plus-pairwise-coherence POVM MEP (ρ), we
1
prove F (MEP (ρ)) ⪰ 2d−1
JSLD (ρ) for every smooth p-parameter model and full-rank
ρ > 0. This yields CNH /CSLD ≤ CMI /CSLD ≤ min(p, 2d − 1) for all W ≻ 0, improving
the quadratic-in-d ceiling p ≤ d2 − 1 to a sharp linear-in-d ceiling 2d − 1 for every d ≥ 2.
3. Two-Block Saturation and Θ(d) Refutation of Weighted ρm -Dominance (Theorem 3). On a U (d1 ) × SU (d2 )-covariant two-block model (d = d1 + d2 , d1 ≥ 1,
d2 ≥ 2), a finite-spectrum two-sided CMI sandwich proves that arbitrarily pure states
(d1 = 1) saturate CMI /CH → d + 1, and yields explicit full-rank weights Wδ ≻ 0 in every
d ≥ 3 where ρm = Id /d attains ratio 3√while a nearly rank-deficient state ρϵ attains
CMI /CH → d + 1 and CNH /CH →

d+1+

(d−5)2 +6(d−2)
> max(3, d − 21 ).
2

4. Exact All-Regime CNH Phase Transition and Analytic CMI > CNH Separation
(Theorem 4). Via explicit closed-form primal–dual SDP certificates (L∗ (τeff ), D(λ∗ ))
with zero duality gap across the entire positive parameter quadrant (p1 , p2 , U, V > 0),
we solve CNH exactly for all d1 ≥ 1, d2 ≥ 2, uncovering an exact second-order phase
transition at τ = d2 /(d2 + 1) between a rational linear phase and a square-root coupled
phase. In the balanced limit, CMI /CNH
√ is uniquely maximized at 2d1 U = (d2 + 1)V
and d2 = 2 (for every d ≥ 3) at 4 − 2 2 ≈ 1.17157 (+17.16%), with an explicit finite
full-rank qutrit witness strictly exceeding 1.162 (+16.2%).
The universal all-d algebraic, combinatorial, and finite-witness inequality cores are formally
verified in pure-Init Lean 4.36.0 (29 theorems, zero sorry, zero Classical.choice), complemented by exact zero-float SymPy pivoted Hermitian LDL† matrix certificates; the
operator-theoretic steps (Haar twirling, Schur complements, and SDP duality) are proved
analytically in full detail.

1


1

Introduction

Quantum metrology characterizes the fundamental precision limits for estimating a parameter
vector θ = (θ1 , . . . , θp ) ∈ Rp encoded in a smooth family of d-dimensional density matrices
ρθ [9, 8, 4]. Whereas single-parameter estimation admits an optimal projective measurement
saturating the symmetric logarithmic derivative (SLD) quantum Cramér–Rao bound CSLD on
a single copy of ρθ , simultaneous estimation of multiple non-commuting parameters suffers
from fundamental measurement incompatibility [5, 12, 1]. Consequently, collective (entangling)
measurements performed jointly on n copies ρ⊗n
θ can strictly outperform every separable (singlecopy) measurement strategy.
For any positive-definite weight matrix W ≻ 0, this gap is organized by a four-level hierarchy
of scalar precision bounds:
CSLD (ρ, W ) ≤ CH (ρ, W ) ≤ CNH (ρ, W ) ≤ CMI (ρ, W ).

(1)

Here CH (ρ, W ) is the Holevo Cramér–Rao bound [9], which is asymptotically achievable by
collective measurements on ρ⊗n
via local asymptotic
normality [10, 17, 19]. On the singleθ

−1
copy side, CMI (ρ, W ) = inf M Tr W F (M )
is the exact minimum weighted mean-squared
error achievable by single-copy POVMs (allowing classical randomization over POVMs), while
CNH (ρ, W ) is the Nagaoka–Hayashi semidefinite programming (SDP) relaxation of single-copy
estimation [11, 6, 2]. A central open program in multiparameter quantum metrology is to
determine the sharp dimension-dependent ceilings on the collective enhancement ratios CNH /CH ,
CMI /CH , and CMI /CSLD , as well as the exact tightness of the Nagaoka–Hayashi relaxation
CNH ≤ CMI [7, 3, 18].

1.1

Context and Prior Open Problems

In a systematic study of collective enhancement without entangling measurements, Das, Conlon, Suzuki, Yung, Lam, and Assad [3] established several dimension-dependent bounds and
formulated sharp conjectures for qudit estimation:
• For orthonormal-basis (ONB) state tomography of a d-dimensional qudit (ρθ = Id /d +
Pd2 −1
j=1 θj Ej , W = Id2 −1 ), Das et al. [3, Sec. 1 and Sec. 5] observed numerically that the
collective enhancement ratio at fixed purity decreases with purity and is at most d + 1,
proved a d + 1 ceiling for subsets of Gell-Mann parameters at the maximally mixed state
ρm = Id /d, noted loose d + 2 upper bounds in related settings, and conjectured that for
any n-parameter qudit model the collective enhancement is bounded by min(n, d + 1) and
maximized by ONB tomography of ρm .
• For general p-parameter models and arbitrary positive-definite weight matrices W ≻ 0,
randomizing over the p separate SLD eigenbasis measurements gives the folklore parametercount bound CMI (ρ, W )/CSLD (ρ, W ) ≤ p (cf. [5, 12]), which grows quadratically as d2 − 1 in
full tomography. Whether a universal linear-in-d analytical ceiling holds across all smooth
models, full-rank states, and arbitrary weights W ≻ 0 remained open.
• For arbitrary positive-definite weights W ≻ 0 ([3, Appendix]), Das et al. tested weighted
enhancement numerically at ρm and random states, leaving open whether ρm -dominance
and purity monotonicity persist under general weights in dimensions d ≥ 3.
• Finally, while Hayashi and Ouyang [7] established the existence of models with CMI > CNH
and Yamagata and Ikeura [18] recently certified numerical relative gaps exceeding 14% and
11% above CNH in eight-parameter qutrit models via a matrix sum-of-squares hierarchy
(Q-StARC), no exact all-dimension analytical formula for CNH with matching primal–dual
SDP certificates producing an exact closed-form separation CMI /CNH across all d ≥ 3 was
previously known.
2


Problem

Prior Status

Result in This Paper

Full ONB tomography
(W = Id2 −1 , ρ > 0, all
d ≥ 2)

Numerical ≤ d + 1 ceiling and
ρm -maximality conjectured; loose
d + 2 bounds [3]

Universal single-copy
vs. SLD bound (all
p, ρ > 0, W ≻ 0)
Weighted
ρm -dominance
(W ≻ 0, d ≥ 3)
Strict CMI > CNH gap
(all d ≥ 3)

Separate-SLD bound
CMI /CSLD ≤ p (quadratic d2 − 1
in d) [5, 12]
Conjectured ρm -maximality and
purity decrease in unweighted
tests [3]
Existence [7]; certified numerical
qutrit gaps > 14%, 11% [18]

Theorem 1: Exact spectral stability
proves CMI /CH ≤ d + 1
unconditionally (2-designs); equals
d + 1 iff ρ = Id /d
Theorem 2: Explicit POVM MEP
1
proves F ⪰ 2d−1
JSLD , sharp linear
ceiling min(p, 2d − 1)
Theorem 3: Refuted for all d ≥ 3:
ρm gives 3 vs. ρϵ attaining d + 1
(CMI ) and Θ(d) (CNH )
Theorem 4: Exact all-regime
two-phase
CNH formula; analytic gap
√
4 − 2 2 ≈ +17.16% (> +16.2% finite
qutrit)

Table 1: Summary of the four main theorems proved in this paper relative to prior literature.

1.2

Statement of Main Results

Throughout this paper, H ∼
= Cd (d ≥ 2) is a finite-dimensional Hilbert space, Herm(Cd ) denotes
the real vector space of Hermitian d × d matrices, Herm0 (Cd ) = {H ∈ Herm(Cd ) : Tr(H) = 0} is
the (d2 − 1)-dimensional traceless subspace with inner product ⟨A, B⟩HS = Tr(AB), and Sym(Rp )
denotes the space of real symmetric p × p matrices. A state ρ ∈ Herm(Cd ) is full-rank (written
ρ > 0) if all its eigenvalues are strictly positive and Tr(ρ) = 1.
Theorem 1 (Sharp Unweighted Collective-Enhancement Ceiling for All Full-Rank States). Let
2 −1
d ≥ 2, let {Ej }dj=1
be any Hilbert–Schmidt orthonormal basis of Herm0 (Cd ), and consider the
P 2

−1
full state-tomography model ρθ = Id /d + dj=1
θj Ej with identity weight W = Id2 −1 . For every
P
full-rank state ρ > 0 with eigenvalues p1 , . . . , pd > 0 ( da=1 pa = 1):

(a) The SLD and Holevo bounds admit the exact closed forms
CSLD (ρ) = d −

d
X

CH (ρ) = d −

p2a ,

a=1

d
X

p2a +

a=1

X

(2)

|pa − pb |.

1≤a<b≤d

(b) Every finite complex projective 2-design POVM (which exists unconditionally in every
dimension d ≥ 2) with its canonical linear estimator yields the uniform upper bound
(cf. [15, 20])
CNH (ρ) ≤ CMI (ρ) ≤ d2 + d − 1 −

d
X

(3)

p2a .

a=1

(c) The following exact spectral stability identity holds identically:


(d + 1)CH (ρ) − d2 + d − 1 −

d
X

p2a


=

a=1

Consequently,

X

|pa − pb | d + 1 − |pa − pb | ≥ 0.


(4)

1≤a<b≤d

CNH (ρ)
CMI (ρ)
≤
≤ d + 1.
CH (ρ)
CH (ρ)

(5)

Moreover, CNH (ρ)/CH (ρ) = d + 1 (equivalently, CMI (ρ)/CH (ρ) = d + 1) if and only if
ρ = Id /d, where CNH (Id /d) = CMI (Id /d) = (d + 1)CH (Id /d) = (d + 1)(d2 − 1)/d.
3


Note that in (5), the characterization of ρ = Id /d refers specifically to saturating the d + 1
ceiling; for d = 2, the first inequality CNH (ρ) ≤ CMI (ρ) is an equality for every full-rank qubit
state [11, 6].
Our second main result removes both the full-tomography restriction and the identity-weight
restriction, proving a universal linear-in-d Loewner bound across all smooth models, full-rank
states, and positive-definite weights.
Theorem 2 (Universal (2d − 1) Single-Copy Loewner Hierarchy). Let d ≥ 2, let ρθ be any
smooth p-parameter family of d-dimensional states (1 ≤ p ≤ d2 − 1) with non-singular SLD
P
quantum Fisher information matrix JSLD (ρ) ≻ 0 at a full-rank state ρ = da=1 pa |a⟩⟨a| > 0.
(a) The d(2d − 1)-outcome Eigenbasis-Plus-Pairwise-Coherence POVM MEP (ρ), defined with
1
uniform weight 2d−1
on the eigenbasis {|a⟩⟨a|}da=1 and on the 2 d2 two-level coherence
P
MEP (ρ) = Id and the
bases {|±ab ⟩⟨±ab |} and {| ± iab ⟩⟨±iab |} (1 ≤ a < b ≤ d), satisfies
universal matrix Loewner inequality
F MEP (ρ) ⪰


1
JSLD (ρ).
2d − 1

(6)

(b) For every positive-definite weight matrix W ≻ 0,
CMI (ρ, W )
CNH (ρ, W )
≤
≤ min(p, 2d − 1),
CSLD (ρ, W )
CSLD (ρ, W )

(7)

and hence also CNH (ρ, W )/CH (ρ, W ) ≤ CMI (ρ, W )/CH (ρ, W ) ≤ min(p, 2d − 1).
(c) The constant 2d − 1 in (7) is sharp in every dimension d ≥ 2: for d = 2 it is attained
identically at ρ = I2 /2, and for every d ≥ 3 there exist full-rank states and weights attaining
CMI (ρ, W )/CSLD (ρ, W ) → 2d − 1.
To analyze the sharpness of 2d − 1 and d + 1, the breakdown of weighted ρm -dominance, and
the exact Nagaoka–Hayashi separation, we introduce a single unified U (d1 ) × SU (d2 )-covariant
two-block model. Fix any integer partition d = d1 + d2 with d1 ≥ 1 and d2 ≥ 2, decompose
Cd = V1 ⊕ V2 with orthogonal projections P1 , P2 (rank P1 = d1 , rank P2 = d2 ), and consider the
two-level spectrum state
ρ(p1 , p2 ) = p1 P1 + p2 P2 ,

p1 , p2 > 0,

d1 p1 + d2 p2 = 1.

(8)

Let pA = 2d1 d2 , pB = d22 − 1, p = pA + pB , and let {Ej }pj=1 = EA ∪ EB be the orthonormal
traceless Hermitian basis where:
• EA = {Xab , Yab }a∈V1 , b∈V2 consists of the 2d1 d2 inter-block coherence generators Xab =
√1 (|a⟩⟨b| + |b⟩⟨a|) and Yab = √1 (−i|a⟩⟨b| + i|b⟩⟨a|);
2
2
• EB is any orthonormal basis of Herm0 (V2 ) ∼
= su(d2 ) (embedded in Herm0 (Cd ) via P2 ).
Given SLD-rescaled block weights U, V > 0, define the diagonal weight matrix WU,V = wA IpA ⊕
wB IpB with
U
V
wA =
,
wB =
,
(9)
d1 d2 (p1 + p2 )
p2 (d22 − 1)
normalized so that CSLD (ρ(p1 , p2 ), WU,V ) = U + V .
Theorem 3 (Two-Block Sandwich and Refutation of Weighted ρm -Dominance). For the two-block
model (ρ(p1 , p2 ), WU,V ) with any d1 ≥ 1, d2 ≥ 2, and p1 , p2 , U, V > 0:

4


(a) The SLD and Holevo bounds are given exactly by
CSLD (ρ(p1 , p2 ), WU,V ) = U + V,

CH (ρ(p1 , p2 ), WU,V ) =

2 max(p1 , p2 )
U + V.
p1 + p2

(10)

(b) The exact single-copy bound CMI satisfies the finite-spectrum two-sided sandwich
p
√
2
q
p

2
2d1 U + (d2 + 1)V
2d2 p2
≤ CMI ρ(p1 , p2 ), WU,V ≤
2d1 U + (d2 + 1)V +
U.
1 + p2 /p1
p1 + p2
(11)
p
√
In particular, as p2 → 0+ (with p1 = (1−d2 p2 )/d1 → 1/d1 ), CMI → ( 2d1 U + (d2 + 1)V )2 ,
which gives:
(i) maxU,V >0 limp2 →0+ CMI /CSLD = 2d1 + d2 + 1, attaining 2d − 1 when d1 = d − 2, d2 = 2;
(ii) maxU,V >0 limp2 →0+ CMI /CH = d1 + d2 + 1 = d + 1 for every partition d1 + d2 = d
(including arbitrarily pure states d1 = 1, where Tr(ρ2 ) → 1).
(c) All-Dimension Refutation of Weighted ρm -Dominance. For every d ≥ 3, set d1 = d − 2, d2 =
2, and extend WU,V to the full (d2 − 1)-parameter tomography weight Wδ = WU,V ⊕ δId2 ≻ 0
1
(δ > 0). Fix U, V > 0 and take any joint limit p2 = ϵ → 0+ and δ → 0+ (which automatically
implies δ/wB = 3ϵδ/V → 0+ ). Then at the maximally mixed state ρm = Id /d,
lim

ϵ,δ→0+

CNH (ρm , Wδ )
CMI (ρm , Wδ )
= lim
= 3,
CH (ρm , Wδ )
ϵ,δ→0+ CH (ρm , Wδ )

(12)

whereas at ρϵ = ρ(p1 , ϵ) (with the exact same full-rank weight matrix Wδ ), both limits exist
and satisfy
max

lim

U,V >0 ϵ,δ→0+

CMI (ρϵ , Wδ )
= d + 1,
CH (ρϵ , Wδ )

d+1+
CNH (ρϵ , Wδ )
=
max lim
U,V >0 ϵ,δ→0+ CH (ρϵ , Wδ )


(d − 5)2 + 6(d − 2)
> max 3, d − 12 .
2

p

(13)

Our fourth main theorem solves the Nagaoka–Hayashi SDP on the two-block family in exact
closed form across the entire positive parameter quadrant (p1 , p2 , U, V > 0) for all dimensions
2
d1 ≥ 1, d2 ≥ 2, revealing an exact second-order phase transition at τ = d2d+1
and yielding a
closed-form analytic separation CMI > CNH .
Theorem 4 (Exact All-Regime Nagaoka–Hayashi Phase Transition and Analytic CMI > CNH
Separation). For every d1 ≥ 1, d2 ≥ 2, and p1 , p2 , U, V > 0 with d1 p1 + d2 p2 = 1, define the
coupling scale and dimensionless regime parameter
s

Ccross :=

p1
d2 − 1
(2d1 )(d2 + 1) U V ,
p1 + p2 d2

wB p1 d1 (d22 − 1)
τ :=
=
Ccross

s

d1 d2 p1 (p1 + p2 )V
.
2p22 (d22 − 1)U
(14)

(a) Exact All-Regime Two-Phase Formula. Across the entire positive quadrant (p1 , p2 , U, V > 0),
the Nagaoka–Hayashi bound is given exactly by

CNH ρ(p1 , p2 ), WU,V


=


2(d1 p1 + p2 )


U + (d2 + 1)V + 2Ccross ,

 p +p
1






2

2
d2 + 1
U+
V,
p1 + p2
d2 p2

τ≥

d2
,
d2 + 1

d2
0<τ ≤
,
d2 + 1

(15)

certified everywhere by an explicit closed-form primal–dual optimal pair L∗ (τeff ), D(λ∗ )
with zero duality gap.


5


τ . For every sub-threshold point
(b) Exact Second-Order Phase Transition. Let r := d2d+1
2
d2
0 < τ < d2 +1 (i.e. 0 < r < 1), the rational linear branch strictly exceeds the square-root
branch by the exact identity
(1 − r)2
> 0.
r
(16)
2
In particular, CNH is C 1 -smooth across τ = d2d+1
with a discontinuous second derivative,
2
is the exact sharp phase boundary.
establishing that τ = d2d+1


CNH ρ(p1 , p2 ), WU,V −


2(d1 p1 + p2 )
U + (d2 + 1)V + 2Ccross
p1 + p2


= Ccross

(c) Strict Analytic CMI > CNH Separation in Every Dimension d ≥ 3. For every d1 ≥ 1, d2 ≥
2, the asymptotic separation limp2 →0+ CMI (ρ(p1 , p2 ), WU,V )/CNH (ρ(p1 , p2 ), WU,V ) over all
U, V > 0 is uniquely maximized at the balanced ratio 2d1 U = (d2 + 1)V , attaining
CMI ρ(p1 , p2 ), WU,V
2
p
 =
max lim
= 2d2 1 −
U,V >0 p2 →0+ CNH ρ(p1 , p2 ), WU,V
1 + (d2 − 1)/d2


s

d2 − 1
d2

!

> 1.

(17)
This separation is strictly decreasing in d2 ≥ 2 and attains its maximum at d2 = 2 (possible
in every dimension d ≥ 3) at the exact algebraic constant
√
4 − 2 2 ∈ (1.17157, 1.17158)
(+17.16% above CNH ).
(18)
1
Moreover, for the explicit finite full-rank qutrit state d1 = 1, d2 = 2, p1 = 49
50 , p2 = 100 with
4
784 √
1162
2
U = 3, V = 2, we have τ = 2156 > 9 and strictly CMI /CNH ≥ 33(12+84/ 99) > 1000 = 1.162.

2

Preliminaries and Multiparameter Metrology Bounds

Let θ 7→ ρθ be a smooth p-parameter family of density matrices on Cd around a point θ0
where ρ := ρθ0 > 0, and write Ej := ∂θj ρθ |θ=θ0 ∈ Herm0 (Cd ) (j = 1, . . . , p), assumed linearly
independent. For any Hermitian operator H ∈ Herm(Cd ), the anticommutator superoperator
Lρ (H) := 12 (ρH + Hρ) is strictly positive-definite on Herm(Cd ) whenever ρ > 0; in an eigenbasis

P
2
ρ = da=1 pa |a⟩⟨a|, its inverse acts entrywise by L−1
ρ (E) ab = pa +pb Eab .

2.1

SLD, Holevo, Nagaoka–Hayashi, and Single-Copy Bounds

Definition 5 (Precision Bounds). Fix a real symmetric positive-definite weight matrix W ∈
Sym(Rp ), W ≻ 0.
1. SLD bound: The symmetric logarithmic derivative operators are Lj := L−1
ρ (Ej ), the
L L +L L

SLD quantum Fisher information matrix is (JSLD )jk := Tr(ρ j k 2 k j ) = Tr(Ej Lk ), and
−1
CSLD (ρ, W ) := Tr(W JSLD
).
2. Holevo bound: A p-tuple X = (X1 , . . . , Xp ) ∈ Herm(Cd )p is locally unbiased at ρ if
Tr(ρXj ) = 0 and Tr(Ek Xj ) = δjk for all j, k. Defining the Hermitian p × p matrix
Z(X)jk := Tr(ρXj Xk ), the Holevo Cramér–Rao bound is
CH (ρ, W ) :=
=
where ∥A∥1 = Tr

√

min

n

min


X loc. unb.

X loc. unb.
V ∈Sym(Rp )

Tr W Re Z(X) + W 1/2 Im Z(X)W 1/2 1


o

(19)

Tr(W V ) V ⪰ Z(X) ,
T

Z−Z
A† A is the trace norm, Re Z = Z+Z
2 , and Im Z =
2i

6

T

[9, 1].


3. Single-copy measurement-incompatibility bound: For any discrete POVM M =
P
{Mm } ( m Mm = Id , Mm ⪰ 0) with outcome probabilities qm (θ) = Tr(ρθ Mm ), its classical
P
Tr(Ej Mm ) Tr(Ek Mm )
Fisher information matrix has entries F (M )jk = m:qm >0
. The exact
qm
single-copy bound is
CMI (ρ, W ) := inf Tr W F (M )−1 : M is a single-copy POVM with F (M ) ≻ 0 .


(20)

Equivalently, CMI (ρ, W ) is the infimum of j,k Wjk m θ̂j (m)θ̂k (m) Tr(ρMm ) over all singleP
copy POVMs M and locally unbiased estimators θ̂(m) ∈ Rp satisfying m θ̂j (m) Tr(ρMm ) =
P
0 and m θ̂j (m) Tr(Ek Mm ) = δjk .
P

P

4. Nagaoka–Hayashi SDP bound: Given any single-copy POVM M and locally unbiased
P
P
estimator θ̂, setting Xj := m θ̂j (m)Mm and L := m (θ̂(m)θ̂(m)T )⊗Mm ∈ Herm(Cp ⊗Cd )
yields a matrix satisfying LT1 = L (transpose on the first factor Cp , i.e. Ljk = Lkj ) and,
†
by operator Cauchy–Schwarz, L ⪰ Xcol Xcol
, where Xcol = [X1 ; . . . ; Xp ] ∈ Cpd×d . Relaxing
L to all Hermitian matrices satisfying these two constraints defines the Nagaoka–Hayashi
bound [6, 2]:
n

o

†
X loc. unb., LT1 = L, L ⪰ Xcol Xcol
.

CNH (ρ, W ) := min Tr (W ⊗ ρ)L


X,L

(21)

When X = (X1 , . . . , Xp ) is fixed, rescaling L := (W 1/2 ⊗ ρ1/2 )L(W 1/2 ⊗ ρ1/2 ) preserves
T1 -symmetry (because W 1/2 is real symmetric) and transforms the inner SDP in (21) into the
canonical form
CNH (ρ, W ; X) =

n

min

L∈Herm(Cpd )

o

Tr(L) LT1 = L, L ⪰ Q ,

(22)

where Q := Y Y † and Y := (W 1/2 ⊗ ρ1/2 )Xcol has j-th d × d block Yj = l (W 1/2 )jl ρ1/2 Xl . Since
L = (1 + ∥Q∥op )Ipd is strictly feasible, Slater’s condition holds, and strong Lagrangian duality
yields the exact dual SDP
P

CNH (ρ, W ; X) =

max

D∈Herm(Cpd )

n

o

Tr(DQ) D ⪰ 0, 21 (D + DT1 ) = Ipd .

(23)

Indeed,
for any primal-feasible
L and dual-feasible D, Tr(L)−Tr(DQ) = Tr D(L−Q) +Tr (Ipd −


D)L = Tr D(L − Q) ≥ 0, because Ipd − D is T1 -skew-symmetric while L is T1 -symmetric.


2.2

Complex Projective 2-Designs and an Index-Swap Tensor Lemma

d
A finite collection of unit vectors {|um ⟩}N
m=1 ⊂ C is a complex projective 2-design if
N
1 X
2
Id ⊗ Id + Fd
Π(2)
,
|um ⟩⟨um |⊗2 =
sym =
N m=1
d(d + 1)
d(d + 1)
(2)

(24)

where Πsym is the orthogonal projector onto the symmetric subspace of Cd ⊗ Cd and Fd is the
swap operator. By Seymour and Zaslavsky [16] (and explicit constructions in [13, 14]), finite
complex projective 2-designs exist unconditionally in every dimension d ≥ 2, with no dependence
on Zauner’s unproved SIC-POVM conjecture. Tracing out the second factor in (24) gives the
P
d
d
1-design completeness relation N
m=1 N |um ⟩⟨um | = Id , so Mm := N |um ⟩⟨um | is always a valid
rank-1 POVM.
We next prove an elementary index-swap operator norm bound that powers the dual SDP
positivity proofs in Theorems 1, 3(c), and 4.
7


2

−1
Lemma 6 (Index-Swap Operator Norm Bound). Let {Ek }m
be any Hilbert–Schmidt ork=1
m
2
thonormal basis of Herm0 (C ) (m ≥ 2), and form the (m − 1)m × m stacked matrix Ecol =
2
† T1
[E1 ; . . . ; Em2 −1 ]. Then the T1 -transposed Gram matrix (Ecol Ecol
) ∈ Herm(Cm −1 ⊗Cm ), whose
(j, k) block is Ek Ej , satisfies
† T1
−I(m2 −1)m ⪯ (Ecol Ecol
) ⪯ I(m2 −1)m .

(25)

Moreover, on the m-dimensional range of Ecol , we have
m2 − 1
1
† T1
Ecol ,
(Ecol Ecol
) Ecol = − Ecol .
(26)
m
m
√
2 −1
by E0 := Im / m to an orthonormal basis of all m × m complex
Proof. Extend {Ek }m
k=1
2 −1
m2 −1 ⊗ Cm , and define
matrices under ⟨A, B⟩ = Tr(A† B). Fix any vector |Ψ⟩ = (|vk ⟩)m
k=1 ∈ C
the 3-index tensor
†
(Ecol Ecol
)Ecol =

Tb,c,e :=

2 −1
mX

(vk )b (Ek )c,e

(b, c, e ∈ {1, . . . , m}).

k=1
2

−1
m×m , Parseval’s identity applied for each fixed b gives
Since {Ek }m
k=1 is orthonormal in C
m
X

2

|Tb,c,e | =
2

b,c,e=1

m mX
−1
X

|(vk )b | =
2

b=1 k=1

Using Hermiticity (Ej )c,e = (Ej )∗e,c , we have

2 −1
mX

∥vk ∥2 = ∥Ψ∥2 .

k=1

Pm2 −1

† T1
⟨Ψ|(Ecol Ecol
) |Ψ⟩

2 −1
mX

=

m
X

(vj )∗b (Ej )c,e =

Pm2 −1
j=1

(vj )∗b (Ek )b,c (Ej )c,e (vk )e =

j,k=1 b,c,e=1

(vj )b (Ej )e,c

∗

∗ .
= Tb,e,c
† T1
Expanding the quadratic form of (Ecol Ecol ) directly in matrix coordinates therefore gives
j=1

m
X

∗
Tb,e,c
Te,b,c .

b,c,e=1

Because the index swap (b, e, c) 7→ (e, b, c) is a bijection on {1, . . . , m}3 , Cauchy–Schwarz
immediately implies
† T1
⟨Ψ|(Ecol Ecol
) |Ψ⟩ ≤

m
X

|Tb,e,c | |Te,b,c | ≤

b,c,e=1

m
X

|Tb,c,e |2 = ∥Ψ∥2 ,

b,c,e=1

which proves (25). For (26), the completeness of {E0 , . . . , Em2 −1 } yields
Tr(M )Im , so
2 −1
mX

Ek M Ek = Tr(M )Im −

k=1
2

1
M
m

Pm2 −1
k=0

Ek M Ek =

∀M ∈ Cm×m .

†
−1 2
m −1
Taking M = Im yields m
k=1 Ek =
m Im , so the j-th block of (Ecol Ecol )Ecol equals
P
2
Ej ( k Ek2 ) = mm−1 Ej . Taking M = Ej (since Tr(Ej ) = 0) gives that the j-th block of
P
† T1
1
(Ecol Ecol
) Ecol is k Ek Ej Ek = − m
Ej .

P

3

2

Proof of Theorem 1: Sharp (d + 1) Unweighted Ceiling

Proof of Theorem 1. Any two Hilbert–Schmidt orthonormal bases {Ej } and {Ej′ } of Herm0 (Cd )
P
are related by a real orthogonal transformation Ej′ = l Olj El (O ∈ O(d2 − 1)), under which
P
JSLD 7→ OT JSLD O, F (M ) 7→ OT F (M )O, Z(X) 7→ OT Z(X)O (with Xj′ = l Olj Xl ), and
8


L 7→ (OT ⊗ Id )L(O ⊗ Id ). Because W = Id2 −1 commutes with every O ∈ O(d2 − 1), all four
bounds CSLD , CH , CNH , and CMI are independent of the choice of orthonormal basis {Ej }.
P
We may therefore work in the eigenbasis of ρ = diag(p1 , . . . , pd ) (pa > 0, da=1 pa = 1) and
take the canonical Gell-Mann orthonormal basis: the 2 d2 off-diagonal coherence operators
Xab = √12 (|a⟩⟨b| + |b⟩⟨a|) and Yab = √12 (−i|a⟩⟨b| + i|b⟩⟨a|) (1 ≤ a < b ≤ d), together with d − 1
diagonal traceless orthonormal matrices {Dr }d−1
r=1 .
Part (a): Exact CSLD (ρ) and CH (ρ). On the full Hermitian space Herm(Cd ) = Herm0 (Cd ) ⊕
RId , consider the positive-definite inner product ⟨A, B⟩L := Tr(ALρ (B)) and its inverse operator
−1 restricted to Herm (Cd ) in the
L−1
0
ρ . The SLD Fisher matrix JSLD is the matrix of Lρ
orthonormal basis {Ej }. By the block-matrix inverse
(Schur
complement)
formula
applied to
√
−1
the positive operator Lρ on Herm0 (Cd ) ⊕ R(Id / d), the inverse JSLD
has entries
Tr(Ej ρ) Tr(Ek ρ)
Tr(ρ)


Ej Ek + Ek Ej
− Tr(ρEj ) Tr(ρEk ).
= Tr ρ
2

−1
(JSLD
)jk = Tr Ej Lρ (Ek ) −


Summing the diagonal entries over j = 1, . . . , d2 − 1 using

Pd2 −1
j=1

2

Ej2 = d d−1 Id and the identity

Pd2 −1

1
2
2
2
j=1 (Tr(ρEj )) = Tr(ρ ) − d (Tr ρ) yields

CSLD (ρ) =

−1
Tr(JSLD
)

1
d2 − 1
− Tr(ρ2 ) −
=
d
d


= d − Tr(ρ2 ) = d −

d
X

p2a .

a=1

d2 −1

For the Holevo bound CH (ρ), because {Ej }j=1 spans all of Herm0 (Cd ), the local unbiasedness
conditions Tr(Ek Xj ) = δjk and Tr(ρXj ) = 0 uniquely determine the Hermitian operators
Xj = Ej − Tr(ρEj )Id

(j = 1, . . . , d2 − 1).

There are therefore no free optimization variables in (19). The real part gives
Tr(Re Z(X)) =

2 −1
dX

Tr(ρXj2 )

=

j=1

For the imaginary part, (Im Z(X))jk =
diag(p1 , . . . , pd ) is diagonal:

2 −1
dX


Tr(ρEj2 ) − (Tr(ρEj ))2


= d−

d
X

p2a .

a=1

j=1
1
2i Tr(ρ[Xj , Xk ])

=

1
2i Tr(ρ[Ej , Ek ]).

Because ρ =

• Every diagonal generator Dr commutes with ρ, so Tr(ρ[Dr , Ek ]) = Tr([ρ, Dr ]Ek ) = 0 for all
k.
b
• For any 1 ≤ a < b ≤ d, [Xab , Yab ] = i(|a⟩⟨a| − |b⟩⟨b|), so (Im Z)Xab ,Yab = pa −p
2 .

• For any two off-diagonal generators Ej , Ek supported on distinct unordered pairs {a, b} =
̸
{a′ , b′ }, the commutator [Ej , Ek ] has identically zero diagonal, so Tr(ρ[Ej , Ek ]) = 0.
Hence Im Z(X) is block-diagonal,
consisting of a (d − 1) × (d − 1) zero block and d2 isolated
!
pa −pb
0
b|
2
2 × 2 blocks
. Each 2 × 2 block has singular values |pa −p
(with multiplicity
pa −pb
2
− 2
0
2) and trace norm |pa − pb |. Summing over all pairs 1 ≤ a < b ≤ d yields (2).


d
Part (b): Unconditional 2-Design Upper Bound. Let {|um ⟩}N
m=1 ⊂ C be any finite
d
complex projective 2-design, with rank-1 POVM Mm = N |um ⟩⟨um |. Define the affine estimator
θ̂j (m) := (d + 1)⟨um |Ej |um ⟩ [15, 20]. By (24),
N
X
m=1

θ̂j (m)Mm =

N
d(d + 1) X
⟨um |Ej |um ⟩|um ⟩⟨um |
N
m=1

= Tr1 (Id ⊗ Id + Fd )(Ej ⊗ Id ) = Tr(Ej )Id + Ej = Ej .


9


Hence Eρ [θ̂j ] = Tr(ρEj ) = θj globally for every state ρ (so θ̂j (m) − θj is locally unbiased at ρ).
Moreover, for every unit vector |u⟩ ∈ Cd , Parseval’s identity in Herm(Cd ) gives
2 −1
dX

⟨u|Ej |u⟩2 = Tr (|u⟩⟨u|)2 −


j=1

2
1
1
Tr |u⟩⟨u| = 1 − ,
d
d

independent of |u⟩. Consequently, the total variance of θ̂ at ρ evaluates identically to
2 −1
dX

Varρ (θ̂j ) =

N
X

Tr(ρMm )

2 −1
dX

m=1

j=1

2

j=1

1
d


= (d + 1)2 1 −
=

(d + 1) ⟨um |Ej |um ⟩ −
2


2 −1
dX

θj2

j=1


− Tr(ρ2 ) −

1
d


d
X
(d + 1)2 (d − 1) + 1
− Tr(ρ2 ) = d2 + d − 1 −
p2a .
d
a=1

By the classical Cramér–Rao inequality for the POVM M and (1), CNH (ρ) ≤ CMI (ρ) ≤
P
Pd
2
2
j Varρ (θ̂j ) = d + d − 1 −
a=1 pa , establishing (3).
Part (c): Spectral Stability Identity and Unique Saturation at ρ = Id /d. Subtracting (3)
from (d + 1)CH (ρ) in (2) gives


(d + 1)CH (ρ) − d2 + d − 1 −

d
X

p2a


= 1−d

a=1

By Lagrange’s identity, since
d

d
X

p2a + (d + 1)

a=1

X

|pa − pb |.

1≤a<b≤d

a=1 pa = 1,

Pd

p2a − 1 = d

a=1

d
X

d
X

p2a −

d
X

a=1

pa

2

=

a=1

X

(pa − pb )2 .

1≤a<b≤d

Substituting this yields (4):


(d + 1)CH (ρ) − d2 + d − 1 −

d
X

p2a


=

a=1

X

|pa − pb | d + 1 − |pa − pb | .


1≤a<b≤d

Because pa ∈ (0, 1), every pair satisfies 0 ≤ |pa − pb | < 1 < d + 1, so each summand is
nonnegative and vanishes if and only if pa = pb . Thus CNH (ρ)/CH (ρ) ≤ CMI (ρ)/CH (ρ) ≤ d + 1,
with CMI (ρ)/CH (ρ) < d + 1 (and hence also CNH (ρ)/CH (ρ) < d + 1) strictly whenever ρ ̸= Id /d.
Finally, at ρm = Id /d, the locally unbiased operators are uniquely Xj = Ej , CH (Id /d) =
†
† T1
†
2
(d − 1)/d, and Q = d1 Ecol Ecol
. Setting D := I(d2 −1)d + Ecol Ecol
− (Ecol Ecol
) , we have
† T1
1
T
1
⪰ 0 and
2 (D + D ) = I(d2 −1)d , and D ⪰ 0 immediately by Lemma 6 since I − (Ecol Ecol )
†
Ecol Ecol ⪰ 0. Using (26), the dual objective (23) evaluates to

1
1
d2 − 1 1 
†
†
Tr Ecol
DEcol =
1+
+
Tr(Ecol
Ecol )
d
d
d
d
d2 − 1
= (d + 1)
= (d + 1)CH (Id /d).
d
Hence (d + 1)CH (Id /d) ≤ CNH (Id /d) ≤ CMI (Id /d) ≤ (d + 1)CH (Id /d), completing the proof.

Tr(DQ) =

Remark 7 (Rank-Deficient Boundary States). Theorem 1 is stated for full-rank states ρ > 0
P
because at rank-deficient boundary states the affine parametrization ρθ = Id /d + j θj Ej
exits the positive-semidefinite cone along directions supported on ker(ρ) and the standard
SLD/Holevo local estimation theory requires support-restricted modifications. Nevertheless,
along any sequence of full-rank states ρ(n) → ρbdry approaching a boundary state (in particular
a pure state, where p = (1, 0, . . . , 0)), the right-hand side of (4) converges to (d − 1)d > 0 and
2 +d−2
the ratio of the 2-design MSE to CH converges to d2(d−1)
= d+2
2 < d + 1.
10


4

Proof of Theorem 2: Universal (2d − 1) Loewner Hierarchy

Proof of Theorem 2. Let ρ =

a=1 pa |a⟩⟨a| (pa > 0) be a spectral decomposition of ρ.

Pd

Part (a): Completeness and Universal Loewner Inequality. Define the d(2d − 1) rank-1
positive operators of MEP (ρ) as follows:
1
• d eigenbasis outcomes Ma := 2d−1
|a⟩⟨a| (1 ≤ a ≤ d);

• for each pair 1 ≤ a < b ≤ d, four two-level coherence outcomes
(X)

Mab,± :=

1
|±ab ⟩⟨±ab |,
2d − 1

(Y )

Mab,± :=

1
| ± iab ⟩⟨±iab |,
2d − 1

where |±ab ⟩ = √12 (|a⟩ ± |b⟩) and | ± iab ⟩ = √12 (|a⟩ ± i|b⟩).
For every pair a < b, we have |+ab ⟩⟨+ab | + |−ab ⟩⟨−ab | = |a⟩⟨a| + |b⟩⟨b| and |+ iab ⟩⟨+iab | + | −
iab ⟩⟨−iab | = |a⟩⟨a| + |b⟩⟨b|. Summing over all d diagonal outcomes and all d2 pairs, each |a⟩⟨a|
appears once in the eigenbasis and twice in each of the d − 1 pairs containing a, so
X

MEP (ρ) =

d
1 + 2(d − 1) X
|a⟩⟨a| = Id .
2d − 1
a=1

The total number of outcomes is d + 4 d2 = d + 2d(d − 1) = d(2d − 1).
P
To prove the Loewner matrix inequality (6), let c ∈ Rp be arbitrary and set H := pj=1 cj Ej ∈
Herm0 (Cd ). Write the entries of H in the eigenbasis of ρ as Haa ∈ R and Hab = rab − isab
(rab , sab ∈ R, 1 ≤ a < b ≤ d). The SLD quadratic form evaluates exactly to


cT JSLD (ρ)c = Tr HL−1
ρ (H) =


d
X
H2

aa

a=1

pa

+

2 + s2 )
4(rab
ab
.
p
+
p
a
b
1≤a<b≤d

(27)

X

On the other hand, compute the classical Fisher quadratic form cT F (MEP (ρ))c =

P

m

(Tr(HMm ))2
Tr(ρMm ) :

pa
Haa
1. The d eigenbasis outcomes have Tr(ρMa ) = 2d−1
and Tr(HMa ) = 2d−1
, contributing
2
Haa
1 Pd
a=1 pa .
2d−1

(X)

(X)

pa +pb
2. For each pair a < b, the X-coherence outcomes Mab,± have Tr(ρMab,± ) = 2(2d−1)
and
(X)

Haa +Hbb
1
Tr(HMab,± ) = 2d−1
± rab . Using the elementary identity (u + v)2 + (u − v)2 =
2
2u2 + 2v 2 ≥ 2v 2 , their combined contribution is

1
2d − 1


2
Haa +Hbb
+ rab +
2

2
Haa +Hbb
− rab
2

(pa + pb )/2

1
=
2d − 1
≥

(Y )

2
(Haa + Hbb )2
4rab
+
pa + pb
pa + pb

!

2
1
4rab
.
2d − 1 pa + pb
(Y )

pa +pb
Haa +Hbb
1
3. Identically, Tr(HMab,± ) = 2d−1
± sab with Tr(ρMab,± ) = 2(2d−1)
, contributing at
2


4s2

1
ab
least 2d−1
pa +pb .

Summing all three nonnegative contributions and comparing with (27) gives
cT F MEP (ρ) c ≥


1
cT JSLD (ρ)c
2d − 1

which is (6).
11

∀c ∈ Rp ,


1
Part (b): Universal Ratio Ceiling min(p, 2d − 1). Since F (MEP (ρ)) ⪰ 2d−1
JSLD (ρ) ≻ 0
and matrix inversion is operator-antitone on positive-definite matrices, F (MEP (ρ))−1 ⪯ (2d −
1)JSLD (ρ)−1 . Multiplying by W ≻ 0 and taking the trace gives

CMI (ρ, W ) ≤ Tr W F (MEP (ρ))−1


≤ (2d − 1) Tr W JSLD (ρ)−1


= (2d − 1)CSLD (ρ, W ).

To verify the complementary separate-SLD bound CMI (ρ, W ) ≤ p CSLD (ρ, W ) cleanly for
f := J −1/2 W J −1/2 ≻ 0 and choose a real
arbitrary W ≻ 0 and non-diagonal JSLD , set W
SLD
SLD
f = O diag(λ1 , . . . , λp )O T with λj > 0 and Pp λj =
orthogonal matrix O ∈ O(p) diagonalizing W
j=1
1/2

f ) = CSLD (ρ, W ). Changing coordinates to θ̃ = O T J
Tr(W
SLD θ transforms the SLD operators to
eL
e +L
e L
e
L

e j satisfying Tr(ρ j k k j ) = δjk and Tr(Ẽk L
e j ) = δjk . For
orthonormal Hermitian operators L
2
(j)

(j)

(j)

ej =
each j ∈ {1, . . . , p}, let P (j) = {Πr } be the spectral projective measurement of L
r ξr Π r .
(j)
Form
√ the randomized single-copy POVM Mrand = {qj Πr }j,r with mixing probabilities qj :=
P ˆ
δ
(j)
(j)
j
e ,
P λ√
θ̃ (j, r)q Π = L
> 0. Define the decoupled estimator θ̃ˆ (j, r) := jk ξ . Then
p
l=1

P

k

λl

qj

r

j,r k

j

r

k

e k ) = δkl (exact local unbiasedness). Its variance for
e k ) = 0 and Tr(Ẽl L
which satisfies Tr(ρL
(k) 
P
2
(k)
e 2 ) = 1 , so the weighted MSE of (M
Tr(ρΠ ) = 1 Tr(ρL
parameter θ̃ is
q ξr
, θ̃ˆ) is
k

r k

r

qk

p
X
λk
k=1

qk

=

k

qk

p p
X

λk

2

≤ p

k=1

p
X

rand

qk

λk = p CSLD (ρ, W ),

k=1

by Cauchy–Schwarz. Combining both bounds with (1) yields (7).
Part (c): Sharpness. For d = 2, 2d − 1 = 3 = d + 1, attained identically at ρ = I2 /2 in full
qubit tomography by Theorem 1. For every d ≥ 3, Theorem 3(b)(i) below with d1 = d − 2,
d2 = 2 proves limp2 →0+ CMI /CSLD = 2(d − 2) + 3 = 2d − 1.

5

Proof of Theorem 3: Two-Block Sandwich and Refutation of
Weighted ρm -Dominance

We first prove the U (d1 ) × SU (d2 ) symmetry reduction of the two-block model (ρ(p1 , p2 ), WU,V ),
which applies to both the Holevo bound CH and the Nagaoka–Hayashi bound CNH .
Lemma 8 (U (d1 ) × SU (d2 ) Schur Twirl). For the two-block model (ρ(p1 , p2 ), WU,V ) with d1 ≥ 1,
d2 ≥ 2, and p1 , p2 , U, V > 0, both CH (ρ, WU,V ) in (19) and CNH (ρ, WU,V ) in (21) admit a
minimizer at the canonical locally unbiased operators Xj∗ = Ej (j = 1, . . . , p).
Proof. Let G := U (d1 ) × SU (d2 ) act unitarily on Cd = V1 ⊕ V2 via g = u1 ⊕ u2 . Clearly gρg † = ρ.
Conjugation H 7→ gHg † preserves both subspaces VA := spanR (EA ) and VB := spanR (EB ),
inducing a real orthogonal representation g 7→ O(g) = OA (g) ⊕ OB (g) ∈ O(pA ) × O(pB ) defined
by
gEj g † =

p
X

Olj (g)El ,

l=1

which commutes with WU,V = wA IpA ⊕ wB IpB .
Given any feasible pair (X, L) for (21) and any g ∈ G, define
(g)

Xj

:=

p
X

Olj (g) g † Xl g,

L(g) := O(g)T ⊗ g † L O(g) ⊗ g .


l=1

Check every feasibility condition:
12


(g)

• Tr(ρXj ) =
(g)

†
l Olj (g) Tr(gρg Xl ) = 0;

P

• Tr(Ek Xj ) = l Olj (g) Tr(gEk g † Xl ) =

O(g)T O(g) jk = δjk ;
P

l,m Olj (g)Omk (g) Tr(Em Xl ) =

P

(g)

l Olj (g)Olk (g) =

P

(g)

(g)

• because O(g) is real orthogonal, (L(g) )T1 = L(g) , L(g) ⪰ Xcol (Xcol )† (since Xcol = (O(g)T ⊗
g † )Xcol g), and Tr[(WU,V ⊗ ρ)L(g) ] = Tr[(O(g)WU,V O(g)T ⊗ gρg † )L] = Tr[(WU,V ⊗ ρ)L].
Averaging over the normalized Haar
! measure dg on the compact group G, the Schur complement
(g)
L(g)
Xcol
characterization
⪰ 0 is preserved under convex averaging, yielding a G(g)
(Xcol )† Id
(g)

equivariant feasible pair (X̄, L̄) with the same objective value and X̄j = G Xj dg.
We show X̄j = Ej for all j = 1, . . . , p. Decompose Herm(Cd ) = VA ⊕ VB ⊕ V⊥ , where
V⊥ = Herm(V1 ) ⊕ RP2 . Consider first the subgroup U (1) = {eiϕ P1 ⊕ P2 : ϕ ∈ [0, 2π)} ⊂ G:
it acts trivially on VB ⊕ V⊥ , while rotating each pair (Xab , Yab ) by angle ϕ (having zero fixed
vectors in VA ). By U (1)-equivariance, X̄j ∈ VA for all j ∈ A and X̄k ∈ VB ⊕ V⊥ for all k ∈ B.
Next, under {Id1 ⊕ u2 : u2 ∈ SU (d2 )} ⊂ G, the space VB ∼
= su(d2 ) is an irreducible non-trivial
real representation (since d2 ≥ 2), whereas V⊥ is trivial; hence X̄k has zero component in V⊥ for
all k ∈ B. Since Tr(El X̄j ) = δjl and {El } is an orthonormal basis of VA ⊕ VB , it follows that
X̄j = Ej for all j = 1, . . . , p.
For the Holevo bound CH (ρ, WU,V ), we use the exact convex SDP formulation in (19) over pairs
2
(X, V ) with V ∈ Sym(Rp ) and V ⪰ Z(X). Writing Z(X) = Φ(X)† Φ(X) where Φ(X) ∈ Cd ×p
has j-th column vec(Xj ρ1/2 ) (so (Φ(X)† Φ(X))jk = Tr(ρ1/2 Xj Xk ρ1/2 ) = Tr(ρXj Xk ) = Z(X)
! jk ),
V
Φ(X)†
⪰ 0,
the constraint V ⪰ Z(X) is equivalent to the linear matrix inequality
Φ(X)
Id2
R

which is jointly convex in (X, V ). Under g ∈ G, setting V (g) := O(g)T V O(g) ∈ Sym(Rp ) satisfies
Z(X (g) ) = O(g)T Z(X)O(g) ⪯ V (g) and Tr(WU,V V (g) ) = Tr(WU,V V ). Haar averaging over
G yields a feasible pair (X̄, V̄ ) with X̄j = Ej and the same objective value. Finally, since
WU,V ⊗ ρ ≻ 0 and WU,V ≻ 0, the feasible sublevel sets of (19) and (21) are compact and
nonempty, so both infima are attained at Xj∗ = Ej .
Proof of Theorem 3. Part (a): Exact CSLD and CH . For ρ = p1 P1 + p2 P2 , we have L−1
ρ (Ej ) =
2
1
2
−1
p1 +p2 Ej for j ∈ A and Lρ (Ek ) = p2 Ek for k ∈ B. Hence JSLD = JA IpA ⊕JB IpB with JA = p1 +p2
and JB = p12 . Substituting (9) gives
CSLD (ρ, WU,V ) =

2d1 d2 U
p1 + p2
(d2 − 1)V
pA wA pB wB
+
=
·
+ 2 2
· p2 = U + V.
JA
JB
d1 d2 (p1 + p2 )
2
p2 (d2 − 1)

By Lemma 8, CH is evaluated at Xj = Ej . Its real part equals Tr(WU,V Re Z) = CSLD = U + V .
For Im Z, every Ek ∈ EB commutes with ρ, so the B rows and columns vanish, while EA
2
decomposes into d1 d2 isolated 2 × 2 blocks (Xab , Yab ) each with off-diagonal entry ± p1 −p
and
2
2|
trace norm |p1 − p2 |. Thus ∥WU,V Im Z WU,V ∥1 = d1 d2 wA |p1 − p2 | = |pp11 −p
+p2 U , and adding U + V
gives


|p1 − p2 |
2 max(p1 , p2 )
CH (ρ, WU,V ) = 1 +
U +V =
U + V.
p1 + p2
p1 + p2

1/2

1/2

Part (b): Exact Finite-Spectrum Two-Sided Sandwich for CMI . We prove the lower and
upper bounds in (11) separately.
Lower bound. Let M = {Mm } be any single-copy POVM with F (M ) ≻ 0. Decomposing
each Mm into its rank-1 spectral components can only increase F (M ) in the Loewner order
(by convexity of (x, y) 7→ xxT /y), so we may assume without loss of generality that Mm =
P
cm |um ⟩⟨um | with cm > 0, ∥um ∥ = 1, and m cm |um ⟩⟨um | = Id . Set r1,m := ∥P1 um ∥2 and
13


r2,m := ∥P2 um ∥2 , so r1,m + r2,m = 1, qm := Tr(ρMm ) = cm (p1 r1,m + p2 r2,m ), and m cm r2,m =
P
Tr(P2 m Mm ) = d2 .
!
FeAA FeAB
−1/2
−1/2
e
Define the SLD-normalized Fisher matrix F := JSLD F (M )JSLD = e
. For each
FBA FeBB
outcome m:
P

• On Block A, j∈A (Tr(Ej Mm ))2 = c2m a∈V1 ,b∈V2 2(Re(u∗m,a um,b ))2 + 2(Im(u∗m,a um,b ))2 =
1 +p2
2c2m r1,m r2,m . Multiplying by JA−1 /qm = 2cm (p1 rp1,m
+p2 r2,m ) gives
P


P

Tr(FeAA ) =

X (p1 + p2 )cm r1,m r2,m

p1 r1,m + p2 r2,m

m

.
r2

2 − 2,m =
• On Block B, Parseval’s identity in Herm(V2 ) gives k∈B (⟨P2 um |Ek |P2 um ⟩)2 = r2,m
d2
p2
−1
d2 −1 2
r
.
Multiplying
by
J
/q
=
gives
m
2,m
B
d2
cm (p1 r1,m +p2 r2,m )

P

Tr(FeBB ) =

2
p2 cm r2,m
d2 − 1 X
.
d2 m p1 r1,m + p2 r2,m

Combining both traces yields the exact finite-spectrum trade-off identity
1
1
1 X
(p1 + p2 )r1,m + p2 r2,m
Tr(FeAA ) +
Tr(FeBB ) =
cm r2,m
d2
d2 − 1
d2 m
p1 r1,m + p2 r2,m


X
p2
p2 1
cm r2,m = 1 + ,
≤ 1+
p1 d2 m
p1

(28)

where we used the elementary algebraic identity
p1 (p1 + p2 )r1 + p2 r2 + p22 r2 = (p1 + p2 )(p1 r1 + p2 r2 )


(r1 , r2 ≥ 0).

−1 e
Now, since Fe ≻ 0, Schur complement positivity implies (Fe −1 )AA = (FeAA − FeAB FeBB
FBA )−1 ⪰
−1
−1
and (Fe −1 )BB ⪰ FeBB
. By Cauchy–Schwarz on the positive eigenvalues of FeAA (pA = 2d1 d2 )
FeAA
−1
−1
2
and FeBB (pB = d2 −1), we obtain Tr(FeAA
) ≥ p2A / Tr(FeAA ) and Tr(FeBB
) ≥ p2B / Tr(FeBB ). Setting
x := d12 Tr(FeAA ) > 0 and y := d21−1 Tr(FeBB ) > 0 (so x + y ≤ 1 + p2 /p1 ), we get


U
V
Tr (Fe −1 )AA + 2
Tr (Fe −1 )BB
2d1 d2
d2 − 1
p
√
2
2d1 U + (d2 + 1)V
2d1 U
(d2 + 1)V
≥
+
≥
x
y
x+y
p
√
2
2d1 U + (d2 + 1)V
≥
,
1 + p2 /p1

Tr WU,V F (M )−1 =


where the second inequality is the two-term Cauchy–Schwarz (Titu–Engel) inequality. Taking
the infimum over M establishes the lower bound in (11).
d1
Upper bound (explicit achievability POVM Mw ). Fix any w ∈ (0, 1), and set r1 := d1 +d
,
2w
d2 w
d1 +d2 w
r2 := d1 +d2 w (r1 + r2 = 1), and cA := 4d1 d2 . Construct a finite-outcome POVM Mw =
M (1) ∪ M (2) as follows:
• M (1) consists of 4d1 d2 rank-1 elements cA |ua,b,s,± ⟩⟨ua,b,s,± | (a ∈ V1 , b ∈ V2 , s ∈ {0, 1},
√
√
± ∈ {+, −}) with |ua,b,s,± ⟩ := r1 |a⟩ ± is r2 |b⟩. Summing over s, ± cancels all cross-terms
P
and gives a,b,s,± cA |ua,b,s,± ⟩⟨ua,b,s,± | = 4cA (d2 r1 P1 + d1 r2 P2 ) = P1 + wP2 .
14


• M (2) consists of (1 − w) dN2 |vm ⟩⟨vm | (m = 1, . . . , N ), where {|vm ⟩}N
m=1 ⊂ V2 is any finite
complex projective 2-design on V2 , summing to (1 − w)P2 .
Mw = P1 + wP2 + (1 − w)P2 = Id . For every (a, b, s), the outcomes ± have equal
Thus
probability q (1) = cA (p1 r√
1 + p2 r2 ), identical expectations ⟨ua,b,s,± |Ek |ua,b,s,± ⟩ for all k ∈ B, and
opposite expectations ± 2r1 r2 for the matching generator (Xab if s = 0, Yab if s = 1) and 0 for
all other j ∈ A. Hence the cross-block Fisher matrix F (Mw )AB = 0 vanishes identically, while:
P

(1)

r1 r2
• F (Mw )AA = FAA = p14cr1A+p
IpA =
2 r2

w
d w Ip ;
d1 (p1 +p2 d2 ) A
1

(1)
(2)
(2)
1−w
• F (Mw )BB = FBB + FBB ⪰ FBB = p2 (d
IpB by (24) on V2 .
2 +1)

Therefore,
2d1 U p1 + p2 d21
(d2 + 1)V
≤
+
·
w
p1 + p2
1−w
p1 2d1 U
(d2 + 1)V
2d2 p2
U.
=
+
+
p1 + p2 w
1−w
p1 + p2
d w

CMI (ρ, WU,V ) ≤ Tr WU,V F (Mw )

Choosing w∗ := √

√

2d
√1 U
2d1 U + (d2 +1)V

−1 

1
∈ (0, 1) and bounding p1p+p
< 1 yields the upper bound in (11).
2

Items (i) and (ii) follow directly from Cauchy–Schwarz:
√
max

U,V >0

max

U,V >0

√

2d1 U + (d2 + 1)V
U +V

2

2d1 U + (d2 + 1)V
2U + V

2

p

p

= 2d1 + d2 + 1,
=

2d1
+ (d2 + 1) = d + 1.
2

Part (c): Full-Rank Refutation of Weighted ρm -Dominance for Every d ≥ 3. Fix
d ≥ 3, set d1 = d − 2 ≥ 1, d2 = 2, and extend EA ∪ EB to a full orthonormal basis of Herm0 (Cd )
by adjoining anqorthonormal basis EC of Herm0 (V1 ) (d21 − 1 elements) and the single diagonal

operator E0 := 2dd1 d11 P1 − 12 P2 , giving p⊥ = d21 additional parameters. For any fixed U, V > 0,
ϵ ∈ (0, 14 ), p1 = 1−2ϵ
d1 , and δ > 0, consider the full-rank weight matrix Wδ := WU,V ⊕ δId21 ≻ 0,
U
V
.
where wA = 2d1 (p1 +ϵ) and wB = 3ϵ
Exact limit at ρm = Id /d. At ρm = Id /d, every Ej commutes
with ρm , so CH (ρm , Wδ ) =

3wB
1
2
CSLD (ρm , Wδ ) = d (4d1 wA + 3wB + d1 δ) = d 1 + O(ϵ + ϵδ) . For the upper bound on
CMI (ρm , Wδ ), fix any η ∈ (0, 1) and form the mixed single-copy POVM Mη that with probability
1 − η performs the 7-outcome qubit-Pauli POVM MPauli := { 13 |±s ⟩⟨±s |}s∈{x,y,z} ∪ {P1 } on
V2 ⊕V1 (aligned with the chosen orthonormal basis EB of Herm0 (V2 ) via SU (2) conjugation, since
SU (2)/{±I} ∼
= SO(3)) and with probability η performs a full d-dimensional complex projective
1
2-design M2d . For MPauli , every outcome |±s ⟩ has probability 3d
, ⟨±s |Ek |±s ⟩ = ± √12 for the


q

d1
matching k ∈ B (zero for other k ′ ∈ B, j ∈ A, and c ∈ C), and ⟨±s |E0 |±s ⟩ = − 2d
(independent
d
of ±); hence F (MPauli ) has zero cross terms between B and E0 , and F (MPauli ) ⪰ 3 I3 ⊕ 0. Since


η
d
F (M2d ) = d+1
Id2 −1 , we have F (Mη ) ⪰ 1−η
3 d I3 ⊕ d+1 d Id2 −4 , giving

CMI (ρm , Wδ ) ≤ min

η∈(0,1)

1 9wB
1 (d + 1)(4d1 wA + d21 δ)
+
1−η d
η
d

r
2
s
2 δ)
9w
(d
+
1)(4d
w
+
d
1
B
A
1 
=
+
.

d

d

15

!


Dividing by CH (ρm , Wδ ) ≥ 3wdB and noting wA /wB = O(ϵ) and δ/wB = 3ϵδ/V → 0 yields
lim supϵ,δ→0+ CMI (ρm , Wδ )/CH (ρm , Wδ ) ≤ 3. For the matching lower bound on CNH (ρm , Wδ ),
recall that in full (d2 − 1)-parameter tomography at ρm = Id /d, the locally unbiased operators
are uniquely Xj = Ej (no optimization over X), so (23) applies directly on the full space
1/2
1/2
1/2
1/2
†
with Q = (Wδ ⊗ ρm )Ecol Ecol
(Wδ ⊗ ρm ). Taking the block-diagonal dual matrix D :=
†
† T1
(I3d + EB EB
− (EB EB
) ) ⊕ I(d2 −4)d (with B placed first), we have 12 (D + DT1 ) = I(d2 −1)d and
D ⪰ 0 directly by Lemma 6 (m = 2). Since the complement
block of Q is positive semidefinite,

CNH (ρm , Wδ ) ≥ Tr(DQ) ≥ Tr(DB QBB ) = wdB 1 + 32 + 12 · 3 = 9wdB . Dividing by CH (ρm , Wδ ) =
3wB
d (1 + O(ϵ + ϵδ)) proves lim inf ϵ,δ→0+ CNH (ρm , Wδ )/CH (ρm , Wδ ) ≥ 3, establishing (12).
Exact limits at ρϵ = p1 P1 + ϵP2 . On full tomography, the uniquely determined locally
unbiased operators Xj = Ej − Tr(ρϵ Ej )Id satisfy Tr(ρϵ Xj Xk ) = 0 whenever j, k belong to
distinct blocks among {A, B, C, {0}} (by U (d1 ) × SU (2) equivariance), and every operator in
EC ∪ {E0 } commutes with ρϵ . Hence CH (ρϵ , Wδ ) decomposes additively:
CH (ρϵ , WU,V ) ≤ CH (ρϵ , Wδ ) = CH (ρϵ , WU,V ) + δ p1 (d21 − 1) + Varρϵ (E0 )


≤ CH (ρϵ , WU,V ) + δd2 .
We next√sandwich both CMI (ρϵ , Wδ ) and CNH (ρϵ , Wδ ) between their two-block submodel values
and O( δ) perturbations:
• Lower bounds (submodel restriction): For any full-tomography POVM M with F (M ) ≻ 0,
Schur complement positivity implies (F (M )−1 )AB,AB ⪰ (F (M )AB,AB )−1 , whence
Tr Wδ F (M )−1


≥ Tr WU,V (F (M )AB,AB )−1


≥ CMI (ρϵ , WU,V ),

proving CMI (ρϵ , Wδ ) ≥ CMI (ρϵ , WU,V ). Similarly, for any full-tomography feasible pair (X, L)
in (21), restricting to the (A ∪ B) principal submatrix (XAB , LAB,AB ) yields a feasible pair
†
for the (A ∪ B) submodel; since (Wδ − WU,V ⊕ 0) ⊗ ρϵ ⪰ 0 and L ⪰ Xcol Xcol
⪰ 0, we
obtain Tr[(Wδ ⊗ ρϵ )L] ≥ Tr[(WU,V ⊗ ρϵ )LAB,AB ] ≥ CNH (ρϵ , WU,V ), proving CNH (ρϵ , Wδ ) ≥
CNH (ρϵ , WU,V ).
• Upper bounds (decoupled 2-design completion): Let M2d be any full d-dimensional complex
projective 2-design POVM with centered canonical estimator θ̃c2d (m) := (d+1)⟨um |Ec |um ⟩−
P
2d = E − Tr(ρ E )I and total variance C (ρ ) ≤
Tr(ρϵ Ec ), which satisfies m θ̃c2d (m)Mm
c
ϵ c d
⊥ ϵ
d2 + d − 1 on EC ∪ {E0 } uniformly in ϵ by Theorem 1(b). For CMI , take the explicit
POVM Mw∗ = M (1) ∪ M (2) from Part (b) (d2 = 2) with its explicit linear estimators:
δ δ δ
3
θ̂Xab (a′ , b′ , s, ±) := ± 2caa′ √bb2r′ s,0
(and s = 1 for Yab ) on M (1) , and θ̂k (m) := 1−w
∗ ⟨vm |Ek |vm ⟩
r
A

1 2

on the V2 2-design M (2) . Direct summation yields m θ̂j (m)Mw∗ ,m = Ej identically for
every j ∈ A∪B (hence zero cross-sensitivity to EC ∪{E0 } and zero mean at ρϵ ), with weighted
√ 2
√
variance at most BMI (ϵ) :=
2d1 U + 3V + p14ϵ+ϵ U . Mixing Mγ := (1 − γ)Mw∗ ∪ γM2d
P

(γ ∈ (0, 1)) with decoupled estimators θ̂j /(1 − γ) on Mw∗ (j ∈ A ∪ B) and θ̃c2d /γ on M2d
P
(c ∈ C ∪ {0}) yields exact local unbiasedness m θ̂jfull (m)Mγ,m = Ej − Tr(ρϵ Ej )Id across
all d2 − 1 parameters; optimizing over γ ∈ (0, 1) gives
q

CMI (ρϵ , Wδ ) ≤

BMI (ϵ) +

q

2

δ(d2 + d − 1) .

Identically, for CNH , let L∗AB attain CNH (ρϵ , WU,V ) at XAB = EAB , and let L⊥ be the
2d ) for X = (E − Tr(ρ E )I )
feasible matrix induced by (M2d , θ̃⊥
c
ϵ c d c∈C∪{0} , so Tr[(Ip⊥ ⊗
⊥
2
ρϵ )L⊥ ] ≤ d + d − 1. For any γ > 0, the block-diagonal T1 -symmetric matrix Lfull :=
†
†
†
(1 + γ)L∗AB ⊕ (1 + γ −1 )L⊥ satisfies Lfull ⪰ [XAB ; X⊥ ][XAB
, X⊥
] because (1 + γ)XAB XAB
⊕
√
√ †
†
†
†
†
−1
−1/2
−1/2
(1 + γ )X⊥ X⊥ − [XAB ; X⊥ ][XAB , X⊥ ] = [ γXAB ; −γ
X⊥ ][ γXAB , −γ
X⊥ ] ⪰ 0.
Optimizing over γ > 0 gives
CNH (ρϵ , Wδ ) ≤

q

CNH (ρϵ , WU,V ) +
16

q

2

δ(d2 + d − 1) .


Because δd2 → 0 and δ(d2 + d − 1) → 0 uniformly in ϵ as δ → 0+ , the joint limits limϵ,δ→0+
exist and coincide with the submodel limits limϵ→0+ :
p

• By Part (b)(ii), maxU,V >0 limϵ,δ→0+ CMI (ρϵ , Wδ )/CH (ρϵ , Wδ ) = d + 1 > 3.
• By Theorem 4(a) below (since τ = Θ(1/ϵ) → ∞ ≥ 2/3), setting t := 2U/V > 0,
(d − 2)t + 3 + 6(d − 2)t
CNH (ρϵ , Wδ )
=
,
lim
t+1
ϵ,δ→0+ CH (ρϵ , Wδ )
√
which is the Rayleigh quotient (in ( t, 1)T ) of the 2 × 2 real symmetric matrix
p

Md :=

p d−2

p

3(d − 2)/2

!

3(d − 2)/2
.
3

Its unique maximum over t > 0 is its largest eigenvalue
λmax (d) =

d+1+

(d − 5)2 + 6(d − 2)
.
2

p

Since (d−5)2 +6(d−2) > (5−d)2 for all d ≥ 3 and (d−5)2 +6(d−2) = (d−2)2 +9 > (d−2)2 ,
we obtain λmax (d) > max(3, d − 12 ) for every d ≥ 3.
This proves (13) and completes the proof of Theorem 3.

6

Proof of Theorem 4: Exact All-Regime Nagaoka–Hayashi
Phase Transition and Separation

By Lemma 8, the Nagaoka–Hayashi bound CNH (ρ(p1 , p2 ), WU,V ) equals the value of the fixed-X
√
primal–dual SDP (22)–(23) with Xj = Ej , i.e. Q = Y Y † where Yj = wj ρ1/2 Ej . We construct a
unified one-parameter family of dual certificates D(λ) (λ ∈ [0, 1]) and a unified closed-form primal
certificate L∗ (τeff ) achieving zero duality gap across the entire positive quadrant (p1 , p2 , U, V > 0).

6.1

Step 1: One-Parameter Family of Dual Certificates D(λ)

Define the two stacked pd × d matrices G = [G1 ; . . . ; Gp ] and H = [H1 ; . . . ; Hp ] by
(√
(√
2 P1 Ej j ∈ A,
2 P2 Ej j ∈ A,
Gj :=
Hj :=
Ej
j ∈ B,
0
j ∈ B.

(29)

Explicitly, on each inter-block pair (Xab , Yab ) (a ∈ V1 , b ∈ V2 ),
GXab = |a⟩⟨b|,

GYab = −i|a⟩⟨b|,

HXab = |b⟩⟨a|,

HYab = i|b⟩⟨a|.

(30)

!

0 −i
Let ΩA ∈ Herm(Cp ) be the block-diagonal Hermitian matrix equal to
on each (Xab , Yab )
i 0
√
pair in A and 0 on B. For any λ ∈ [0, 1], set c := 1 − λ ∈ [0, 1] and define the positivesemidefinite Gram matrix
!

MG (λ) :=

!


cGA  †
GA  †
cGA G†B + λ
GA 0 =
GB
0

GA G†A c GA G†B
c GB G†A GB G†B

!

⪰ 0,

(31)

where GA := [Gj ]j∈A and GB := [Gk ]k∈B . Construct the one-parameter dual family
D(λ) := (Ip + ΩA ) ⊗ P1 + Ip + (1 − 2λ)ΩA ⊗ P2


+ MG (λ) − MG (λ)T1


+ λ HH † − (HH † )T1 .


At λ = 0, the matrix D(0) = (Ip + ΩA ) ⊗ Id + GG† − (GG† )T1 is parameter-free.
17

(32)


Proposition 9 (All-Regime Dual Feasibility and Exact Dual Objective). For all d1 ≥ 1, d2 ≥ 2,
p1 , p2 , U, V > 0 (d1 p1 + d2 p2 = 1), and every λ ∈ [0, 1]:
(i) 12 (D(λ) + D(λ)T1 ) = Ipd ;
(ii) D(λ) ⪰ 0;
(iii) Setting r := d2d+1
τ , the dual objective evaluates identically to
2
Tr D(λ)Q =


2(d1 p1 + p2 )
U + (d2 + 1)V + 2Ccross
p1 + p2


√
λ
+ Ccross
+2 1−λ−2 .
r

(33)

2
In particular, choosing λ∗ := 0 for τ ≥ d2d+1
(r ≥ 1) and λ∗ := 1 − r2 ∈ (0, 1) for
2
0 < τ < d2d+1
(0 < r < 1) yields

Tr D(λ∗ )Q =



2(d1 p1 + p2 )


U + (d2 + 1)V + 2Ccross ,

 p +p
1






τ≥

2

2
d2 + 1
U+
V,
p1 + p2
d2 p2

d2
,
d2 + 1

d2
0<τ <
,
d2 + 1

(34)

2

2
and for 0 < τ < d2d+1
, Tr(D(λ∗ )Q) − Tr(D(0)Q) = Ccross (1−r)
> 0.
r

Proof. (i) Since ΩTA = −ΩA and (A − AT1 )T1 = −(A − AT1 ), the T1 -symmetric part of D(λ) is
Ip ⊗ (P1 + P2 ) = Ipd .
(ii) Since MG (λ) ⪰ 0 and λHH † ⪰ 0, it suffices to prove the operator inequality
(Ip + ΩA ) ⊗ P1 + (1 − λ)(Ip + ΩA ) + λ(Ip − ΩA ) ⊗ P2


(35)

⪰ MG (λ)T1 + λ(HH † )T1 .

Fix any vector |Ψ⟩ = (|ψj ⟩)pj=1 ∈ Cp ⊗ Cd . On each pair (Xab , Yab ) in A, pass to the orthonormal
circular basis
|ψXab ⟩ − i|ψYab ⟩
|ψXab ⟩ + i|ψYab ⟩
√
√
|ϕab ⟩ :=
,
|χab ⟩ :=
.
2
2
!

1 −i
Because I2 + Ω2 =
has eigenvalue 2 on |ϕab ⟩ and 0 on |χab ⟩, whereas I2 − Ω2 has
i 1
eigenvalue 0 on |ϕab ⟩ and 2 on |χab ⟩, the left-hand side of (35) evaluated on |Ψ⟩ equals
2

X

∥P1 ϕab ∥2 + 2(1 − λ)

a,b

X

∥P2 ϕab ∥2 + 2λ

a,b

+

X

X

∥P2 χab ∥2

a,b

(36)

∥P1 ψk ∥ + ∥P2 ψk ∥ .
2

2

k∈B

√
On the right-hand side, (30) gives GXab |ψXab ⟩ + GYab |ψYab ⟩ = √ 2|a⟩⟨b||ϕab ⟩ (so MG (λ)T1 depends
exclusively on ϕ and ψB ), while HXab |ψXab ⟩ + HYab |ψYab ⟩ = 2|b⟩⟨a||χab ⟩ (so (HH † )T1 depends
exclusively on χ). Bounding the four pieces separately:
1. MG (λ)T1 AA piece: Defining the d1 × d1 matrix (Rb )a,a′ := ⟨a|ϕa′ b ⟩ for each b ∈ V2 ,
2

X

X

a,a′ ∈V1 b,b′ ∈V2

⟨ϕab |a′ ⟩⟨b′ |b⟩⟨a|ϕa′ b′ ⟩ = 2

X

X

b∈V2 a,a′ ∈V1

(Rb )∗a′ ,a (Rb )a,a′ = 2

X

Tr(Rb† RbT ).

b∈V2

By Cauchy–Schwarz for the Hilbert–Schmidt inner product, | Tr(Rb† RbT )| ≤ ∥Rb ∥F ∥RbT ∥F =
P
P
P
2
2
2
a,a′ |⟨a|ϕa′ b ⟩| =
a′ ∥P1 ϕa′ b ∥ , so the AA piece is at most 2
a,b ∥P1 ϕab ∥ .
18


2. MG (λ)T1 AB + BA piece: With c =

√
P
1 − λ and Sa := b∈V2 |b⟩⟨P2 ϕab | ∈ Cd2 ×d2 ,



2c Re

X X



q
X X
√ X
⟨a|ψk ⟩  2
⟨a|ψk ⟩ 2(1 − λ) Tr(Ek Sa ).
⟨P2 ϕab |Ek |b⟩ = 2 Re

a∈V1 k∈B

a∈V1 k∈B

b∈V2

Since {Ek }k∈B is orthonormal in Cd2 ×d2 , Bessel’s inequality gives k∈Bp| Tr(Ek Sa )|2 ≤
P
Tr(Sa† Sa ) = b∈V2 ∥P2 ϕab ∥2 . Applying Cauchy–Schwarz and AM–GM (2 2(1 − λ) xy ≤
2(1 − λ)x2 + y 2 ) for each a ∈ V1 bounds this piece by
P

2(1 − λ)

∥P2 ϕab ∥2 +

X
a∈V1 ,b∈V2

X

∥P1 ψk ∥2 .

k∈B

3. MG (λ)T1 BB piece: By Lemma 6 applied on V2 (m = d2 ) to {P2 ψk }k∈B ,
X

⟨P2 ψj |Ek Ej |P2 ψk ⟩ ≤

j,k∈B

X

∥P2 ψk ∥2 .

k∈B

4. λ(HH † )T1 piece: Defining the d2 × d2 matrix (Ka )b,b′ := ⟨b|χab′ ⟩ for each a ∈ V1 ,
λ⟨Ψ|(HH † )T1 |Ψ⟩ = 2λ

X

X

⟨χab |b′ ⟩⟨b|χab′ ⟩

a∈V1 b,b′ ∈V2

= 2λ

X

Tr(Ka† KaT ) ≤ 2λ

a∈V1

X

∥P2 χab ∥2 .

a∈V1 ,b∈V2

Summing all four upper bounds matches (36) identically, proving (35) and hence D(λ) ⪰ 0.
(iii) First evaluate Tr(D(0)Q) = Tr(D(0)AA QAA ) + Tr(D(0)BB QBB ) + 2 Re Tr(D(0)AB QBA ):
• AA contribution at λ = 0: Recall Qjk = wA ρ1/2 Ej Ek ρ1/2 (j, k ∈ A). First, Tr(QAA ) =
2
pA wA p1 +p
= U . Second, on each pair (Xab , Yab ), QYab ,Xab = − 2i wA (p
|a⟩⟨a| − p2 |b⟩⟨b|), so
2
1
Tr (ΩA ⊗ Id )QAA = d1 d2 · 2 Re Tr (−iId )(− 2i wA (p1 |a⟩⟨a| − p2 |b⟩⟨b|)) = d1 d2 wA (p2 − p1 ) =
√
P
P
p2 −p1
2P1 Ej and j∈A G†j Gj = a,b 2|b⟩⟨b| = 2d1 P2 ,
p1 +p2 U . Third, since Gj =
Tr(GA G†A QAA ) =

wA p 1  X † 2 
wA p 1
2d1 p1
Gj Gj
=
Tr
· 4d21 d2 =
U.
2
2
p
1 + p2
j∈A

Fourth, by (30), GXab G†X ′ ′ = GYab G†Y ′ ′ = δbb′ |a⟩⟨a′ | whereas GXab G†Y ′ ′ = −GYab G†X ′ ′ =
a b

a b

a b

a b

iδbb′ |a⟩⟨a′ |; summing (XX, XY, Y X, Y Y ) in Tr(Gk G†j · Gk G†j ) gives δbb′ Tr((|a⟩⟨a′ |)2 )(1 +
i2 + (−i)2 + 1) = 0, so Tr((GA G†A )T1 QAA ) = 0. Adding the three nonzero AA terms gives
1 +p2 )
Tr(D(0)AA QAA ) = 2(dp11p+p
U.
2
†
• BB contribution: Since QBB = wB p2 EB EB
and GB = EB , Lemma 6 gives

d22 − 1
1
†
+
Tr(EB
EB )
d2
d2
= (d2 + 1)wB p2 (d22 − 1) = (d2 + 1)V.


Tr(D(0)BB QBB ) = wB p2 1 +

√
• AB + BA contribution at λ = 0: For j ∈ A and k ∈ B, D(0)jk = 2(P1 Ej Ek − Ek Ej P1 )
√
while Qkj = wA wB p1 p2 Ek Ej P1 , so Tr(Ek Ej P1 · Ek Ej P1 ) = 0 and
2 Re Tr(D(0)AB QBA ) = 2 2wA wB p1 p2
p

= 2 2wA wB p1 p2
p

19

Tr(P1 Ej Ek2 Ej )

X
j∈A,k∈B
d22 − 1

d2

· d1 d2 = 2Ccross .


Now compute the λ-dependent increment Tr (D(λ) − D(0))Q :
√
√
• The AB + BA block is scaled by c = 1 − λ, contributing 2( 1 − λ − 1)Ccross .


• The −2λ(ΩA ⊗ P2 ) term acts on QAA,2 where (QAA,2 )Yab ,Xab = 2i wA p2 |b⟩⟨b|, contributing
2
U.
−2λ · d1 d2 · 2 Re Tr((−i)( 2i )wA p2 |b⟩⟨b|) = −2λd1 d2 wA p2 = −2λ p1p+p
2
• Since j∈A Hj† Hj = a,b 2|a⟩⟨a| = 2d2 P1 , the λHH † term yields λ wA2p2 Tr((2d2 P1 )2 ) =
2
2λd2 p1p+p
U , while Tr((HH † )T1 QAA,2 ) = 0 by the same (1 + i2 + (−i)2 + 1) = 0 cancellation.
2
P

P

2(d2 −1)

2
2
2
2 Ccross
U = d2d+1
U = d2d+1
Noting that 2(d2 − 1) p1p+p
· d22 p1p+p
= Ccross
these
τ
r , summing
2
2
√
λ∗
∗
2
increments yields (33). Finally, for 0 < r < 1, substituting λ = 1 − r gives r + 2 1 − λ∗ − 2 =

(1−r)2
1−r2
2
U and Ccross r = d1 (dd22+1) pp12 V
> 0; expanding Ccross /r = 2(d2 − 1) p1p+p
r + 2r − 2 =
r
2
and using d1 p1 + d2 p2 = 1 cancels 2Ccross and produces (34).

6.2

Step 2: Unified Closed-Form Primal Certificate L∗ (τeff ) Across Both
Phases

Decompose the ambient space Cp ⊗ Cd into two orthogonal sectors:
S1 := (CpA ⊗ V1 ) ⊕ (CpB ⊗ V2 ),

S2 := (CpA ⊗ V2 ) ⊕ (CpB ⊗ V1 ).

√
√
√
Writing Yj = wA p1 P1 Ej + wA p2 P2 Ej for j ∈ A and Yk = wB p2 Ek for k ∈ B, observe
that P2 Ej maps V1 → V2 while both P1 Ej and Ek vanish on V1 . Hence Q = Y Y † is strictly
block-diagonal across S1 ⊕ S2 :
!

!

Q = QS1 ⊕ QS2 ,

QS1 =

QAA,1 QAB
,
Q†AB QBB,2

QS2 =

QAA,2 0
,
0
0

(37)

where QAA,1 := (IpA ⊗ P1 )QAA (IpA ⊗ P1 ), QAA,2 := (IpA ⊗ P2 )QAA (IpA ⊗ P2 ), and QBB,2 :=
(IpB ⊗ P2 )QBB (IpB ⊗ P2 ). Crucially, QAB maps CpB ⊗ V2 → CpA ⊗ V1 (purely inside S1 ), whereas
its partial transpose (QT1 )AB maps CpB ⊗ V1 → CpA ⊗ V2 (purely inside S2 ).
For any τeff > 0, define cB1 (τeff ) := wτBeffp1 > 0 and construct the T1 -symmetric primal matrix
L∗ (τeff ) = L∗S1 ⊕ L∗S2 (τeff ) blockwise by

d1 
1
QAA,1 + QTAA,1
+ wA p1 (IpA ⊗ P1 ) ,
d1 + 1

d2 + 1 
1
QBB,2 + QTBB,2
+ wB p2 (IpB ⊗ P2 ) ,
L∗BB,2 :=
d2 + 2
∗
LBB,1 (τeff ) := cB1 (τeff )(IpB ⊗ P1 ),


τeff
∗
1
LAA,2 (τeff ) := 1 −
QAA,2 + QTAA,2
+ τeff wA p2 (IpA ⊗ P2 ),
d2
L∗AB := QAB + (QT1 )AB ,
L∗BA := (L∗AB )† .

L∗AA,1 :=

(38)
(39)
(40)
(41)
(42)

Proposition 10 (All-Regime Primal Feasibility and Zero Duality Gap). For all d1 ≥ 1, d2 ≥ 2,
p1 , p2 , U, V > 0 (d1 p1 + d2 p2 = 1), and any τeff > 0:
(i) L∗ (τeff )T1 = L∗ (τeff );
2
(ii) L∗ (τeff ) ⪰ Q if and only if τeff ≥ d2d+1
;
2
(iii) Setting τeff := max τ, d2d+1
gives L∗ (τeff ) ⪰ Q and Tr L∗ (τeff ) = Tr D(λ∗ )Q across the
entire positive quadrant (p1 , p2 , U, V > 0).


20


Proof. (i) Every diagonal block (38)–(41) is manifestly T1 -symmetric, and for (j, k) ∈ A × B,
(L∗ )kj = (L∗jk )† = (Qjk + Qkj )† = Qkj + Qjk = L∗jk because Q is Hermitian; hence L∗ (τeff )T1 =
L∗ (τeff ).
(ii) Because L∗ (τeff ) − Q = (L∗S1 − QS1 ) ⊕ (L∗S2 (τeff ) − QS2 ), we analyze the two sectors independently.
Sector 1. By (42), the off-diagonal block of L∗S1 − QS1 is QAB − QAB = 0, so L∗S1 − QS1 =
∗
(LAA,1 − QAA,1 ) ⊕ (L∗BB,2 − QBB,2 ).
• For L∗AA,1 − QAA,1 : write QAA,1 = wA2p1 GA G†A . In the circular basis (ϕ, χ) on A, GA G†A acts

exclusively on χ with nonzero eigenvalue 2d1 (since G†A GA = 2d1 P2 ), whereas (GA G†A )T1
acts exclusively on ϕ with entries 2δbb′ |a′ ⟩⟨a| (twice the swap operator on V1 ⊗ V1 , whose
1
eigenvalues are +2 for d1 = 1 and {−2, +2} for d1 ≥ 2). Thus QAA,1 and QTAA,1
have
1
orthogonal supports, and in units of wA p1 , QAA,1 has eigenvalues {0, d1 } on χ while QTAA,1

1
has eigenvalues contained in {−1, +1} on ϕ. Evaluating L∗AA,1 − QAA,1 = d1d+1
− 1 QAA,1 +
T1
d1
d1
d1 +1 QAA,1 + d1 +1 wA p1 (IpA ⊗ P1 ) on each eigenspace gives: on χ (where QAA,1 = d1 ,
1
1
1
QTAA,1
= 0): − d11+1 d1 + d1d+1
= 0; on χ (where QAA,1 = 0): d1d+1
> 0; on ϕ (where
T1
d1
∗
QAA,1 = 0, QAA,1 ∈ {−1, +1}): d1 +1 (1 ± 1) ≥ 0. Hence LAA,1 − QAA,1 ⪰ 0 unconditionally
for all d1 ≥ 1.

†
†
† T1
• For L∗BB,2 − QBB,2 : recall QBB,2 = wB p2 EB EB
. By Lemma 6, EB EB
and (EB EB
)
d22 −1
1
d2 and − d2 , respectively),
†
† T1
and on ran(EB )⊥ we have EB EB
= 0 and (EB EB
) ⪰ −I. Evaluating L∗BB,2 − QBB,2 in
 d22 −1

−(d22 −1)+(d2 +1)(d2 −1)
d2 +1
1
units of wB p2 : on ran(EB ): dd22 +1
= 0;
+2 − 1 d2 + d2 +2 − d2 + 1 =
d2 (d2 +2)
† T1 
d2 +1
⊥
∗
on ran(EB ) : d2 +2 I + (EB EB )
⪰ 0. Hence LBB,2 − QBB,2 ⪰ 0 unconditionally for all

commute (both preserve ran(EB ), where they act as scalars

d2 ≥ 2.

Sector 2. On S2 = (CpA ⊗ V2 ) ⊕ (CpB ⊗ V1 ), since cB1 (τeff ) = wτBeffp1 > 0, Schur complement
positivity implies L∗S2 (τeff ) − QS2 ⪰ 0 if and only if
L∗AA,2 (τeff ) ⪰ QAA,2 + SA2 (τeff ),

SA2 (τeff ) :=

1
(QT1 )AB (QT1 )†AB .
cB1 (τeff )

(43)

√
For j, j ′ ∈ A, recall (QT1 )jk = wA wB p1 p2 Ek Ej P1 (k ∈ B). Applying the SU (d2 ) completeness
P
identity k∈B Ek M Ek = Tr(P2 M )P2 − d12 P2 M P2 to M = Ej P1 Ej ′ gives
SA2 (τeff ) j,j ′ =


wA wB p1 p2 X
Ek Ej P1 Ej ′ Ek
cB1 (τeff ) k∈B
h

= τeff wA p2 Tr(P2 Ej P1 Ej ′ )P2 −

i
1
P2 Ej P1 Ej ′ P2 .
d2

Observe that wA p2 P2 Ej P1 Ej ′ P2 = (QAA,2 )j,j ′ and Tr(P2 Ej P1 Ej ′ ) = 12 (IpA + ΩA )j,j ′ . Therefore
QAA,2 + SA2 (τeff ) =

τeff
1−
d2


QAA,2 +


τeff
wA p2 (IpA + ΩA ) ⊗ P2 .
2

Subtracting this from (41), the QAA,2 term cancels identically:
L∗AA,2 (τeff ) − QAA,2 + SA2 (τeff ) =


1−

τeff
d2


1
QTAA,2
+


τeff
wA p2 (IpA − ΩA ) ⊗ P2 .
2

(44)

In the circular basis (ϕ, χ) on A, because P2 Xab = √12 |b⟩⟨a| and P2 Yab = √i2 |b⟩⟨a|, QAA,2 acts
1
exclusively on ϕ while QTAA,2
acts exclusively on χ, where 12 (IpA − ΩA ) = I. Moreover, on χ,

21


1
(QTAA,2
)(a,b),(a′ ,b′ ) = wA p2 δaa′ |b′ ⟩⟨b| is wA p2 times the swap operator on V2 ⊗ V2 , whose exact
spectrum (since d2 ≥ 2) is {−wA p2 , +wA p2 }. Hence the eigenvalues of (44) on ϕ are 0, and on
χ (in units of wA p2 ) are


τeff + 1 −

τeff
d2


=1+

d2 − 1
τeff > 0,
d2


τeff − 1 −

τeff
d2


=

d2 + 1
τeff − 1.
d2

2
Consequently, L∗ (τeff ) ⪰ Q if and only if τeff ≥ d2d+1
.

(iii) Computing the four diagonal traces directly gives

d1
2d1 p1
U,
2d1 d2 + 2d21 d2 wA p1 =
d1 + 1
p1 + p2
d2 + 1
Tr(L∗BB,2 ) =
(2 + d2 )(d22 − 1)wB p2 = (d2 + 1)V,
d2 + 2

τ
wB p1 d1 (d22 − 1)
=
Ccross ,
Tr L∗BB,1 (τeff ) =
τeff
τ

 eff

τeff
2p2
τeff
Tr L∗AA,2 (τeff ) = 1 −
+ τeff d2 (2d1 d2 wA p2 ) =
U+
Ccross .
d2
p1 + p2
τ

Tr(L∗AA,1 ) =

2
2
Now substitute τeff = max τ, d2d+1
≥ d2d+1
:


2(d1 p1 +p2 )
τ
∗
2
• If τ ≥ d2d+1
, then τeff = τ , so τeff
Ccross + τeff
τ Ccross = 2Ccross and Tr(L (τ )) =
p1 +p2 U +
(d2 + 1)V + 2Ccross = Tr(D(0)Q).
1
2
2
• If 0 < τ < d2d+1
, then τeff = d2d+1
, so Tr(L∗BB,1 ) = d2d+1
wB p1 d1 (d22 − 1) = d1 (dd22+1)p
V and
p2
2

d2

2 p2
2
Tr(L∗AA,2 ) = 1− d21+1 + d2 +1
(2d1 d2 wA p2 ) = d2 (2d1 d2 wA p2 ) = p2d
U . Using d1 p1 +d2 p2 =
1 +p2
1, summing all four traces gives


d1 p1
2(d1 p1 + d2 p2 )
U + (d2 + 1) 1 +
V
p1 + p2
d2 p2

2
d2 + 1
=
U+
V = Tr D(λ∗ )Q .
p1 + p2
d2 p2


2
Tr L∗ ( d2d+1
) =


Combining Propositions 9 and 10 with weak/strong duality (22)–(23) completes the proofs of
Theorem 4(a) and (b).

6.3

Step 3: Exact Analytic CMI > CNH Separation (Proof of Part (c))

As p2 → 0+ , τ = Θ(1/p
Proof of Theorem 4(c). Fix d1 ≥ 1, d2 ≥ 2, and any U, V > 0.
q 2) →
q
d2
2d1 U
∞ ≥ d2 +1 , so by Theorem 3(b) and Theorem 4(a), setting t := (d2 +1)V > 0 and σ := d2d−1
∈
2
[ √12 , 1),

CMI ρ(p1 , p2 ), WU,V
(t + 1)2
2(1 − σ)
 = 2
lim
= 1+
.
t + 2σt + 1
t + t−1 + 2σ
p2 →0+ CNH ρ(p1 , p2 ), WU,V


Because 1 − σ > 0 and t + t−1 ≥ 2 with equality if and only if t = 1 (i.e. 2d1 U = (d2 + 1)V ),
this ratio is uniquely maximized over all U, V > 0 at t = 1, attaining
2
2
p
=
= 2d2 1 −
1+σ
1 + (d2 − 1)/d2

s

d2 − 1
d2

!

> 1,

which proves (17). Since d2 7→ d2d−1
= 1 − d12 is strictly increasing for d2 ≥ 2, the ratio is
2
strictly maximized at d2 = 2 (possible in every dimension d ≥ 3 by choosing d1 = d − 2 ≥ 1),
22


√
2√
giving 1+1/
=
4
−
2
2. The exact integer inequalities (400000 − 117158)2 < 8 · 1000002 <
2
(400000 − 117157)2 certify (18).
1
Finally, for the explicit finite full-rank qutrit witness d1 = 1, d2 = 2, p1 = 49
50 , p2 = 100
(p1 +2p2 = 1), U = 3, V = 2, we compute τ 2 = 1·2·(49/50)·(99/100)·2
= 2156 > 94 , so the square-root
2·(1/10000)·3·3
branch of (15) applies exactly and yields
CNH = 6 + 6 + 2

r

98 1
84
· · 2 · 3 · 3 · 2 = 12 + √ .
99 2
99
√

√

2

6+ 6)
24
Meanwhile, the lower bound in (11) gives CMI ≥ ( 1+1/98
= 99/98
= 784
CMI /CNH >
33 . To certify
√
1162
99:
1000 = 1.162 in exact integer arithmetic, we clear positive denominators 33 and

1000 · 784 − 1162 · 12 · 33 = 323848 > 0,
and

1162 · 84 · 33 = 3221064,

3238482 · 99 = 10,382,875,183,296 > 10,375,253,292,096 = 32210642 .

(Similarly, for the coarser threshold 116
100 , 100 · 784 − 116 · 12 · 33 = 32464 > 0, 116 · 84 · 33 = 321552,
and 324642 · 99 = 104,337,218,304 > 103,395,688,704 = 3215522 .) This rigorously proves
CMI /CNH > 1.162.

7

Formal Verification and Exact Zero-Float Certification

To maximize auditability and eliminate algebraic or arithmetic slips, we accompany the analytic
proofs above with two independent machine-checked artifacts in the public companion repository
(https://github.com/lluiseriksson/sharp-collective-quantum-enhancement-lean4,
release tag v1.0.0):
1. Pure-Init Lean 4.36.0 Formalization (lean/QuantumMetrology/). We formalize 29
theorems across five modules using zero external dependencies (no Mathlib), zero sorry, zero
Classical.choice, and zero native_decide; every theorem depends strictly on {propext,
Quot.sound} as verified by lake build –wfail and AuditAxioms.lean. Table 2 maps
each Lean 4 theorem group to the exact manuscript statements it certifies.
2. Exact Zero-Float SymPy Matrix Certification (scripts/verify_zero_float.py).
A self-auditing Python/SymPy script certified to AST=(0,0,0) (zero floating-point literals,
zero float()/evalf calls, zero numerical libraries) independently certifies in exact rational
and algebraic arithmetic via pivoted exact Hermitian LDL† factorization:
• direct matrix inversion of JSLD , exact Z(X), spectral stability gaps across 8 rational
qudit spectra (d = 2, . . . , 5), and exact dual SDP positivity of D at Id /d (d = 2, 3);
1
• exact completeness and Hermitian PSD of F (MEP (ρ)) − 2d−1
JSLD (ρ) for d = 2, 3, 4;

• exact completeness and block-diagonal Fisher matrix of the 14-outcome achievability
POVM Mw (using the 3-MUB 2-design on V2 = C2 ) and exact full-rank weighted
refutations for d = 3, 4, 5;
• exact primal–dual SDP feasibility (L∗ − Q ⪰ 0, D ⪰ 0, zero duality gap) across
both phases: four above-threshold / boundary cases for (d1 , d2 ) ∈ {(1, 2), (2, 2), (1, 3)}
(including exact boundary τ = 2/3 with CNH = 30) and two sub-threshold cases:
(d1 , d2 ) = (1, 2), p1 = 3/5, p2 = 1/5, U = 25, V = 1 (τ = 2/5 < 2/3, λ∗ = 16/25,
Tr(D(0)Q) = 68 < 70 = CNH , strict excess +2) and (d1 , d2 ) = (1, 3), p1 = 7/10,
p2 = 1/10, U = 42, V = 1 (τ = 1/2 < 3/4, λ∗ = 5/9, Tr(D(0)Q) = 116 < 355/3 = CNH ,
strict excess +7/3);
23


Lean 4.36.0 Theorem(s)

Manuscript Ref.

Formally Certified Mathematical Content

lagrange_identity, theorem1_
spectral_stability_identity,
theorem1_conjecture1_sharp

Thm. 1, (4)–(5)

theorem2_povm_completeness_
weight, theorem2_povm_
outcome_count, theorem2_
loewner_coherence_ge,
theorem2_beats_full_param_
count, theorem2_sharpness_
two_block
cauchy_schwarz_two_block,
theorem3_tradeoff_core_le,
theorem3_cs_two_term,
theorem3_refutation_MI_all_d,
theorem3_refutation_NH_all_d,
theorem3_NH_linear_growth_
identity
theorem4_primal_AA1_trace,
theorem4_primal_BB2_trace,
theorem4_dual_BB_casimir_
trace, theorem4_sharp_phase_
boundary, theorem4_
subthreshold_excess_pos,
theorem4_subthreshold_AA2_
trace
theorem4_balanced_ratio_
optimal, theorem4_d2_
optimality_and_strict_gap,
theorem4_asymptotic_
separation_brackets,
theorem4_finite_qutrit_
separation_gt_1162, theorem4_
finite_qutrit_116_exact_
digits, theorem4_finite_
qutrit_witness_in_regime

Thm. 2, (6)–(7)

General finite-list Lagrange identity, all-d
spectral stability nonnegativity, and
uniform-spectrum iff characterization (with
non-vacuous witnesses)
MEP completeness 1 + 2(d − 1) = 2d − 1,
outcome count d(2d − 1), pointwise coherence
Loewner inequality, 2d − 1 < d2 − 1 (d ≥ 3), and
2(d − 2) + 3 = 2d − 1

Thm. 3, (28), (13)

Cleared-denominator two-block Cauchy–Schwarz,
finite-ϵ trade-off core identity, and all-d ≥ 3
refutations d + 1 > 3 and
λmax (d) > max(3, d − 21 )

Thm. 4(a)–(b),
Props. 9–10

All-d1 , d2 Sector 1/2 primal–dual trace identities,
exact phase-boundary iff τ ≥ d2 /(d2 + 1), strict
sub-threshold excess, and frozen-τeff trace
identity

Thm. 4(c),
(17)–(18)

Optimality of balanced 2d1 U =√(d2 + 1)V and
d2 = 2, exact brackets on 4 − 2 2,
τ 2 = 2156 > 4/9, and exact integer certificates
for CMI /CNH > 1.162 and > 1.16

Table 2: Exact correspondence between the 29 pure-Init Lean 4.36.0 theorems and the results
in this paper.
• exact integer identities for both the > 1.162 and > 1.16 finite qutrit separation certificates.
We delineate the verification scope explicitly: the finite-dimensional operator-theoretic steps
(Haar twirling in Lemma 8, Schur complements, and SDP strong duality) are proved analytically
in Sections 2–6 and independently verified at concrete dimensions in exact matrix arithmetic
by the zero-float SymPy suite, whereas the Lean 4 library formally certifies the universal all-d
algebraic, combinatorial, and finite-witness inequality cores summarized in Table 2.

8

Discussion and Open Directions

Our results reveal a sharp structural dichotomy between unweighted and weighted collective
enhancement in quantum metrology. In full unweighted tomography (W = Id2 −1 ), Theorem 1
shows that the maximally mixed state ρm = Id /d is the unique full-rank maximizer attaining
the sharp collective enhancement d + 1. Once non-uniform positive-definite weights W ≻ 0
are permitted, however, ρm -dominance breaks down dramatically in every dimension d ≥ 3
(Theorem 3(c)), with nearly rank-deficient states outperforming ρm by a factor growing linearly
24


and unboundedly in d while still saturating CMI /CH → d + 1 even for arbitrarily pure states. At
the same time, Theorem 2 proves that single-copy estimation can never lag behind even the SLD
bound by more than a factor of 2d − 1 regardless of state, model, or weight matrix, and that
this universal constant 2d − 1 is sharp. Moreover, Theorem 4 solves the Nagaoka–Hayashi SDP
completely across both phases of the two-block family, establishing an exact second-order
phase
√
transition at τ = d2 /(d2 + 1) and a universal analytic separation CMI /CNH → 4 − 2 2 ≈ 1.17157
in every dimension d ≥ 3.
Two natural open questions arise directly from this work:
1. Weighted Holevo Ceiling (d + 1 vs. 2d − 1). Theorem 2 proves CMI (ρ, W )/CH (ρ, W ) ≤
2d − 1 for all W ≻ 0, while both full unweighted tomography (Theorem 1) and every
two-block partition in the p2 → 0+ limit (Theorem 3(b)(ii)) attain at most CMI /CH ≤ d + 1.
Does CMI (ρ, W )/CH (ρ, W ) ≤ d + 1 hold universally for all models, full-rank states ρ > 0,
and weights W ≻ 0, or does there exist a multi-block weighted model strictly exceeding
d + 1?
√
2. Maximum Possible CMI /CNH Ratio. Theorem 4(c) establishes sup
C
/C
≥
4−2
2≈
MI
NH
√
1.17157 in every dimension d ≥ 3. Determining whether 4 − 2 2 can be surpassed by
non-block-covariant models or larger d (or whether CMI /CNH admits a universal dimensionindependent upper bound) remains an open problem of direct relevance to quantum sensor
networks.

Acknowledgments
This work was prepared with AI-assisted symbolic computation, Lean 4 formalization, and
manuscript drafting tools under the author’s direction; all mathematical proofs, exact zero-float
SymPy certificates, and Lean 4.36.0 machine-checked proofs were independently audited and
verified.

References
[1] F. Albarelli, M. Barbieri, M. G. Genoni, and I. Gianani, “A perspective on multiparameter
quantum metrology: From theoretical tools to applications in quantum imaging,” Phys.
Lett. A 384, 126311 (2020).
[2] L. O. Conlon, J. Suzuki, P. K. Lam, and S. M. Assad, “Efficient computation of the
Nagaoka–Hayashi bound for multiparameter estimation with separable measurements,” npj
Quantum Inf. 7, 110 (2021).
[3] A. Das, L. O. Conlon, J. Suzuki, S. K. Yung, P. K. Lam, and S. M. Assad, “Holevo
Cramér–Rao bound: How close can we get without entangling measurements?” Quantum
9, 1867 (2025), arXiv:2405.09622.
[4] R. Demkowicz-Dobrzański, W. Górecki, and M. Guţă, “Multi-parameter estimation beyond
quantum Fisher information,” J. Phys. A: Math. Theor. 53, 363001 (2020).
[5] R. D. Gill and S. Massar, “State estimation for large ensembles,” Phys. Rev. A 61, 042312
(2000).
[6] M. Hayashi, “A linear programming approach to attainable Cramér–Rao type bounds,”
in Asymptotic Theory of Quantum Statistical Inference: Selected Papers, ed. M. Hayashi
(World Scientific, Singapore, 2005), pp. 150–161.

25


[7] M. Hayashi and Y. Ouyang, “Tight Cramér–Rao type bounds for multiparameter quantum
metrology through conic programming,” Quantum 7, 1094 (2023).
[8] C. W. Helstrom, Quantum Detection and Estimation Theory (Academic Press, New York,
1976).
[9] A. S. Holevo, Probabilistic and Statistical Aspects of Quantum Theory (North-Holland,
Amsterdam, 1982).
[10] J. Kahn and M. Guţă, “Local asymptotic normality for finite dimensional quantum systems,”
Commun. Math. Phys. 289, 597–652 (2009).
[11] H. Nagaoka, “A new approach to Cramér–Rao bounds for quantum state estimation,” IEICE
Technical Report IT89-42 (1989); reprinted in Asymptotic Theory of Quantum Statistical
Inference, ed. M. Hayashi (World Scientific, 2005), pp. 100–112.
[12] S. Ragy, M. Jarzyna, and R. Demkowicz-Dobrzański, “Compatibility in multiparameter
quantum metrology,” Phys. Rev. A 94, 052108 (2016).
[13] J. M. Renes, R. Blume-Kohout, A. J. Scott, and C. M. Caves, “Symmetric informationally
complete quantum measurements,” J. Math. Phys. 45, 2171–2180 (2004).
[14] A. Roy and A. J. Scott, “Unitary designs and codes,” Des. Codes Cryptogr. 53, 13–31
(2009).
[15] A. J. Scott, “Tight informationally complete quantum measurements,” J. Phys. A: Math.
Gen. 39, 13507–13530 (2006).
[16] P. D. Seymour and T. Zaslavsky, “Averaging sets: A generalization of mean values and
spherical designs,” Adv. Math. 52, 213–240 (1984).
[17] K. Yamagata, A. Fujiwara, and R. D. Gill, “Quantum local asymptotic normality based on
a new quantum likelihood ratio,” Ann. Stat. 41, 2197–2217 (2013).
[18] K. Yamagata and W. Ikeura, “Efficient numerical measurement design and certified risk
bounds for multiparameter quantum estimation,” arXiv:2611.19814 (2026).
[19] Y. Yang, G. Chiribella, and M. Hayashi, “Attaining the ultimate precision limit in quantum
state estimation,” Commun. Math. Phys. 368, 223–293 (2019).
[20] H. Zhu and B.-G. Englert, “Quantum state tomography with fully symmetric measurements
and product measurements,” Phys. Rev. A 84, 022327 (2011).

26

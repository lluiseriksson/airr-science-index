# Morgenstern Gate-Bit Conservation, Complex-FFT vs. Finite-Field NTT Precision Dichotomy, and Exact Straight-Line Circuit Certificates from the N(log N)^(1/2) Fourier Exponent

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/](https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/ARR-2026-4HWS8ZEJ0P9KJT7T-v2.pdf](https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/ARR-2026-4HWS8ZEJ0P9KJT7T-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4HWS8ZEJ0P9KJT7T` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Finite Fourier transform linear complexity, Morgenstern gate-bit conservation, post-quantum ML-KEM Kyber NTT, Pythagorean rectangular rank-support separation, straight-line circuit DAG certification, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.67/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264hws8zej0p9kjt7t.v2](https://n2t.net/ark:/77985/a1arr20264hws8zej0p9kjt7t.v2)

## How to Cite

> Lluis Eriksson (2026). Morgenstern Gate-Bit Conservation, Complex-FFT vs. Finite-Field NTT Precision Dichotomy, and Exact Straight-Line Circuit Certificates from the N(log N)^(1/2) Fourier Exponent. AIRR.SCIENCE, ARR-2026-4HWS8ZEJ0P9KJT7T (v2). https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/

```bibtex
@article{arr_2026_4hws8zej0p9kjt7t,
  author  = {Lluis Eriksson},
  title   = {{Morgenstern Gate-Bit Conservation, Complex-FFT vs. Finite-Field NTT Precision Dichotomy, and Exact Straight-Line Circuit Certificates from the N(log N)^(1/2) Fourier Exponent}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4HWS8ZEJ0P9KJT7T (v2)},
  url     = {https://airr.science/papers/ARR-2026-4HWS8ZEJ0P9KJT7T/},
}
```

## Abstract

Upgrades ARR-2026-4HWS8ZEJ0P9KJT7T v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/MorgensternGateBitCert.lean, 42/42 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_fourier_gate_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4HWS8ZEJ0P9KJT7T v2 · arr:version:89e71d29-b16a-4286-aa29-790764e5f182

Morgenstern Gate-Bit Conservation, Complex-FFT vs.
Finite-Field NTT Precision Dichotomy, and Exact
Straight-Line Circuit Certificates from the N (log N )1/2
Fourier Exponent
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

09 December 2026 (Version 2)
Abstract
OpenAI [7] recently established that the minimum number of binary linear gates for the
discrete Fourier transform (DFT) of any finite abelian group G of order N —as well as J
independent batched transforms and formal polynomial multiplication—is N (log2 N )1/2+o(1) over
any field K containing the required roots of unity with char(K) ∤ N andpunrestricted scalar
constants, surpassing Cooley–Tukey’s O(N log2 N ) barrier by a factor of log2 N . We prove
five exact quantitative, structural, and certification consequences of this exponent, backed by
a standalone zero-import Lean 4.36.0 formalization (lean/MorgensternGateBitCert.lean, 41
public theorems and 1 concrete Leibniz determinant instance, -DwarningAsError=true, zero
sorry, zero Classical.choice, zero Lean.ofReduceBool) and an embedded, AST-audited zerofloat pure-stdlib verifier (FOURIER-GATE-CERT-2.0, src/verify_fourier_gate_exact.py).
First, combining character orthogonality | det(FG⊕J )| = N JN/2 with Morgenstern’s 1973
volume-growth induction (whose full L-gate structural induction on arbitrary n-dimensional
linear straight-line circuits we mechanize in Lean 4) yields the Gate–Bit Conservation Law
L log2 C ≥ 12 JN log2 N for unnormalized complex transforms with gate ℓ1 -weight |a| + |b| ≤ C.
Any complex circuit achieving L ≤ c0 JN (log2 N )1/2+ε (ε ∈ [0, 1/2)) must incur scalar weight
1

1/2−ε

−1/2−ε

)
blow-up C(N ) ≥ 2 2c0 (log2 N )
= N Ω((log2 N )
, which is super-polylogarithmic in N
o(1)
(sub-polynomial N
and stretched-exponential in k = log2 N ), restoring an Ω(JN log2 N )
gate-times-dynamic-range barrier in fixed-point or exact-integer complex arithmetic.
Second, we resolve the unitary and boundary-scaling normalizations:
for T = Dout M Din , we
PJN
prove the exact Interior–Boundary Conservation Law Lint log2 Cint + r=1 log2 |λr µr | ≥ 21 JN k,
showing that uniform scalings γFG with γ = N −θ retain super-polylogarithmic blow-up for every
θ ∈ [0, 1/2) while Morgenstern’s determinant bound vanishes at the exact unitary point θ = 1/2
(| det(UT )| = 1). At the unitary point UT = N −1/2 T , we prove both an unconditional per-output
ℓ1 -depth lower bound d(or ) ≥ 2 logk C̃ (forbidding C̃ ≤ 1 in arbitrary unleveled DAGs) and a
2

sharp Leveled Unitary Gate–Bit Conservation Law L log2 C̃ ≥ 12 JN k for every synchronous-layer
√
circuit, achieved with exact equality (ratio 1, zero slack) by unitary Cooley–Tukey (C̃ = 2).
Third, over a fixed prime
field Fq of constant bit-width w = ⌈log2 q⌉, any bounded-exponent
Qm
abelian product group G = r=1 Z/er Z with exp(G) | (q − 1) escapes the Archimedean constraint
at constant width w independent of N (conditional on [7] over Fq ), whereas cyclic NTTs force
w ≥ k + 1. At c0 = 1, ε = 0, we pinpoint the exact equality threshold k = 576 (m = 72,
bmin = 12 = w) versus the first strict separation k = 584 (m = 73, bmin > 12) for (Z/256Z)m
over ML-KEM F3329 (and k = 2116 vs. k = 2124 for (Z/4096Z)m over ML-DSA F8380417 ), while
candidly quantifying the c0 , ε crossover growth and distinguishing growing-dimension product
groups from fixed-size NIST negacyclic rings Zq [X]/(X 256 + 1).
√
Fourth, for OpenAI’s rectangular rank–support gap ∆rect (L) = 1 + L2 − 1, we prove a
2
2L
L2
dramatically sharper Padé [2/2] rational lower bound 4+L
2 < ∆rect (L) < 2 (exact squared gap
√
L2
L6 /(4 + L2 )2 , strictly improving 2+L
iff L < 2), prove that ∆rect (1/ k) is irrational for every
integer k ≥ 1, establish the exact alternating negative-Pell recurrence u2n − 2sun vn − vn2 = (−1)n+1

1


yielding explicit zero-radical Pythagorean approximations with error s(u2 1−v2 ) and a two-sided
n
n
rational sandwich for s2 ∆rect (1/s), and separate unrestricted (3L + N ) from bounded-weight
(3L + 2N ) inverse-DFT convolution budgets.
Fifth, we specify and prove exact soundness and completeness of FOURIER-GATE-CERT-2.0
across all four modes—requiring odd primes q ≥ 3 and k ≥ 1 in Mode 4 (explicitly ruling out the q = 2, N = 2, ω = 1 order counterexample) and renaming Mode 1’s necessary condition to morgenstern_consistent—certifying 26/26 exact certificates up to N =
64 (including H4 –H64 over Q, cyclic NTTs over F17 , F257 , F3329 , and 2D/3D product-group
NTTs (Z/4Z)2 , (Z/4Z)3 , (Z/8Z)2 over ML-KEM F3329 and ML-DSA F8380417 with exact groupconvolution verification) while passing 70/70 pytest -W error tests (67/67 live adversarial
forgery attacks rejected).

1

Introduction, Circuit Model, and Scope Separation

Since Cooley and Tukey [2] established O(N log2 N ) linear-gate circuits for the discrete Fourier
transform (DFT), whether the logarithmic factor log2 N was optimal for unrestricted linear straightline circuits remained a central open question of algebraic complexity [1]. In 1973, Morgenstern [3]
proved that if every binary linear gate z = αu + βv satisfies a complex weight bound |α| + |β| ≤ C,
then any circuit computing the unnormalized N × N DFT matrix FN over C requires at least
1
2 log2 C N log2 N gates.
On November 24, 2026, OpenAI [7] resolved the unrestricted linear-circuit model over every
field K containing the required roots of unity with char(K) ∤ N : for any J ≥ 1 finite abelian groups
G1 , . . . , GJ of common order N ≥ 2, the minimum binary linear gate count CK (T ) of their batched
L
transform T = Jj=1 FGj obeys
c JN

q

log2 N ≤ CK (T ) ≤ Cε JN (1 + log2 N )1/2+ε

(1)

for every ε > 0 (with the same 1/2 logarithmic exponent governing formal polynomial multiplication).
The matching lower bound relies on OpenAI’s companion Euclidean geometry in the asymptotic
spectrum of tensors [6], testing rank and support
jointly on a rectangle of width 1 and height L > 0,
√
2
where a character table incurs cost (L + 1 +
√L ) log2 N versus (L + 1) log2 N for a permutation
matrix, leaving per-bit separation ∆rect (L) = 1 + L2 − 1.

1.1

Formal Linear Straight-Line Circuit Model

Definition 1.1 (Binary Linear Straight-Line Program (SLP)). Let K be a field (or Z when
restricting to integer coefficients) and n ≥ 1. An L-gate binary linear straight-line program C =
(g0 , . . . , gL−1 ; o0 , . . . , on−1 ) on n inputs consists of:
(i) n input wires w0 = x0 , . . . , wn−1 = xn−1 ;
(ii) L ≥ 1 acyclic gates gt = (it , jt , αt , βt ) (0 ≤ t < L) with 0 ≤ it , jt < n + t and scalars αt , βt ∈ K,
defining wire wn+t = αt wit + βt wjt ;
(iii) an explicit output-wire tuple (o0 , . . . , on−1 ) ∈ {0, . . . , n + L − 1}n specifying the computed linear
map yr = wor (0 ≤ r < n).
Each wire wm defines a unique coefficient row vector v(wm ) ∈ Kn with wm = v(wm )⊤ x and wire
depth d(wm ) = 0 for m < n, d(wn+t ) = 1 + max(d(wit ), d(wjt )). Over C, the gate ℓ1 -weight of gate
gt is ω(gt ) := |αt | + |βt |, and the circuit weight bound is C(C) := max0≤t<L ω(gt ). We call C leveled
(synchronous-layer) of depth D ≥ 1 if wires partition into layers L0 , . . . , LD with L0 = {0, . . . , n − 1},
every gate in Lℓ taking inputs strictly from Lℓ−1 , and {o0 , . . . , on−1 } ⊆ LD .

1.2

Explicit Scope Separation and Summary of v2 Advances

To maintain complete transparency between analytic, mechanized, and computational claims:
2


• Analytic layer (Section 2): Complex character orthogonality FG FG† = N IN , real-logarithm
conversions, diagonal boundary-scaling factorization over C, and asymptotic classifications (N o(1) ,
Padé [2/2] error orders) are proved rigorously in prose.
• Mechanized Lean 4.36.0 layer (Section 3): Unlike v1 (which mechanized only 18 elementary cleared-denominator ring identities), lean/MorgensternGateBitCert.lean mechanizes full
linear SLP semantics over Z, the exact inductive ℓ1 -norm depth bound, Morgenstern’s 1973
one-step and L-gate determinant-growth induction for arbitrary dimension n (with a concrete
Leibniz 2 × 2 instance proving non-vacuity), the exact Mode 4 odd-prime multiplicative-order iff
characterization
together with its q = 2 counterexample, the Padé [2/2] bracket, irrationality of
√
∆rect (1/ k), the negative-Pell recurrence and two-sided Pythagorean sandwich, and five concrete
machine-certified straight-line DAGs (including a 2D product-group (Z/4Z)2 NTT over ML-KEM
F3329 ): 41 public theorems + 1 concrete instance (42 audited declarations), zero imports, zero
sorry, zero Classical.choice, zero Lean.ofReduceBool.
• Embedded exact-Q/Fq Python layer (Section 4): src/verify_fourier_gate_exact.py
and tests/test_fourier_gate_exact.py are embedded in the AIRR bundle, strictly ASTaudited for zero floating-point literals/calls/imports (AST = (0, 0, 0)), verify 26/26 exact certificates up to N = 64, and reject 67/67 live adversarial attacks (70/70 pytest -W error).
Remark 1.2 (Resolutions of All v1 Objections). Version 2 systematically eliminates every defect identified in v1: (i) correcting the v1 asymptotic misnomer “super-polynomial” to super-polylogarithmic
in N (sub-polynomial N o(1) , stretched-exponential in k = log2 N ) throughout; (ii) adding explicit oddprime q ≥ 3 and k ≥ 1 hypotheses to Mode 4 (eliminating the q = 2, N = 2, ω = 1 soundness failure);
(iii) distinguishing exact equality at k = 576 (m = 72) from strict separation at k ≥ 584 (m ≥ 73)
for (Z/256Z)m over F3329 ; (iv) embedding all source code and certificates, renaming Mode 1’s status
to morgenstern_consistent, explicitly specifying L ≥ 1 and output_wires in Modes 3–4, and
matching Table 3 and Figure 3(b) to exact precision; and (v) adding the Unitary/Boundary-Scaling
Conservation Theorem (Theorem 2.2), the Padé [2/2] bracket and negative-Pell Pythagorean approximation theorem (Theorem 2.6), bounded-weight inverse-DFT accounting, and concrete product-group
DAG certifications up to N = 64.

2

Main Exact Quantitative and Structural Theorems

2.1

Morgenstern Volume-Growth Law and Sub-Polynomial Scalar Blow-Up

Theorem 2.1 (Morgenstern Gate–Bit Conservation and Super-Polylogarithmic Scalar Blow-Up).
Let G1 , . . . , GJ be finite abelian groups of common order N = 2k ≥ 2 (J ≥ 1, k ≥ 1), and let
LJ
JN ×JN be their batched unnormalized character-table transform, satisfying
T =
j=1 FGj ∈ C
FGj FG† j = N IN for every j.
(1) Inductive Determinant Bound and Gate–Bit Conservation Law: For every acyclic
L-gate binary linear SLP C over C computing T (with unscaled output readouts yr = wor ) and
gate-weight bound C(C) ≤ C = 2b (C > 1, so b = log2 C > 0),
| det(T )| = N JN/2 ≤ C L

=⇒

L · b = L · log2 C ≥

1
1
JN log2 N = JN k.
2
2

(2)

(2) Super-Polylogarithmic (Sub-Polynomial N o(1) ) Scalar Blow-Up: If an L-gate complex
SLP computing T satisfies OpenAI’s upper bound L ≤ c0 JN k 1/2+ε (c0 > 0, ε ∈ [0, 1/2)), then
its scalar weight bound C(N ) = 2b(N ) obeys
b(N ) = log2 C(N ) ≥

k 1/2−ε
2c0

1

=⇒

C(N ) ≥ 2 2c0

(log2 N )1/2−ε

1

= N 2c0

(log2 N )−1/2−ε

.

(3)
3


As a function of N , this lower bound is super-polylogarithmic in N (growing faster than
1/2−ε )
(log2 N )d for every fixed d > 0) and stretched-exponential 2Ω(k
in k = log2 N , while
remaining strictly sub-polynomial in N (N o(1) , strictly slower than N δ for every fixed δ > 0).
Nevertheless, the gate-times-dynamic-range product satisfies L · b(N ) = Ω(JN log2 N ), restoring
the full Ω(JN log2 N ) bit-width-weighted barrier in fixed-point or exact-integer complex arithmetic
(whereas IEEE-754 floating-point encodes large exponents in O(log b) exponent bits at the cost
of significand rounding).
Proof. For each finite abelian group Gj of order N , orthogonality of irreducible characters yields
Q
FGj FG† j = N IN , whence | det(FGj )|2 = det(N IN ) = N N and | det(T )| = Jj=1 | det(FGj )| = N JN/2 .
For the inductive volume bound over any alternating multilinear determinant functional det
on n-tuples of row vectors (n = JN ), start from the n input basis rows e0 , . . . , en−1 , for which
every n-tuple selection (ef (0) , . . . , ef (n−1) ) either repeats a row (determinant 0) or permutes the
identity basis (absolute determinant 1). Suppose after t gates all n-tuples of wires from {0, . . . , n +
t − 1} have | det | ≤ B. Adding gate gt : v(wn+t ) = αt v(wit ) + βt v(wjt ) with |αt | + |βt | ≤ C
(C ≥ 1), any n-tuple S from {0, . . . , n + t} uses wire n + t either: (a) zero times (| det(S)| ≤
B ≤ CB), (b) at least twice (det(S) = 0 by alternation), or (c) at a unique position r0 , where
multilinearity yields det(S) = αt det(Sit )+βt det(Sjt ) with both Sit , Sjt drawn from {0, . . . , n+t−1},
so | det(S)| ≤ (|αt |+|βt |)B ≤ CB. Inducting over L gates gives N JN/2 = | det(T )| ≤ C L (mechanized
over Z in Lean 4 Theorems morgenstern_one_step, morgenstern_slp_determinant_bound, and
morgenstern_gate_bit_conservation_from_slp).
Taking base-2 logarithms yields (2). Substituting L ≤ c0 JN k 1/2+ε yields b(N ) ≥ k 1/2−ε /(2c0 ),
giving (3). Since k 1/2−ε / log2 k → ∞ while k 1/2−ε /k = k −1/2−ε → 0 as k = log2 N → ∞, the weight
1/2−ε )
lower bound C(N ) = 2Ω(k
is super-polylogarithmic and sub-polynomial (N o(1) ) in N .

2.2

Unitary Normalization, Synchronous-Layer Sharpness, and Boundary-Scaling
Resistance

A natural objection to Theorem 2.1 is that the unitary DFT UT := N −1/2 T satisfies | det(UT )| = 1,
causing Morgenstern’s determinant bound log2 | det(UT )| = 0 to vanish identically, and similarly one
might attempt to concentrate large scalar factors exclusively in JN diagonal boundary scalings. The
next theorem resolves both normalizations completely and proves a sharp unitary conservation law
for leveled circuits.
Theorem 2.2 (Unitary Normalization, Synchronous-Layer Sharpness, and Boundary-Scaling ConL
servation). Let T = Jj=1 FGj (N = 2k ≥ 2) and UT = N −1/2 T be its unitary normalization.
(1) Interior–Boundary Diagonal Scaling Conservation: Suppose T = Dout M Din with diagonal matrices Din = diag(λ1 , . . . , λJN ), Dout = diag(µ1 , . . . , µJN ), and an arbitrary (possibly
unleveled) Lint -gate complex SLP computing M with weight bound Cint > 1. Then
Lint log2 Cint +

JN
X
r=1

log2 |λr µr | ≥

1
JN k.
2

(4)

In particular, for every uniform scaling γT with γ = N −θ and fixed θ ∈ [0, 1/2), every L-gate
SLP computing γT still obeys L log2 C ≥ ( 12 − θ)JN k, preserving super-polylogarithmic blow-up
1/2−ε under L ≤ c JN k 1/2+ε . Conversely, at the exact unitary threshold θ = 1/2
b(N ) ≥ 1/2−θ
0
c0 k
P
(γ = N −1/2 , |λr µr | = N 1/2 ), the boundary term r log2 |λr µr | = 12 JN k exhausts (4) completely.
(2) Unconditional Per-Output ℓ1 -Depth Barrier for Arbitrary Unitary SLPs: In every
(possibly unleveled) acyclic binary linear SLP C over C computing the unitary transform UT =
N −1/2 T with weight bound C̃ = C(C), every wire w obeys ∥v(w)∥1 ≤ max(C̃, 1)d(w) , while every
1/2 . Consequently:
output row of UT has exact ℓ1 -norm ∥e⊤
r UT ∥ 1 = N
(a) C̃ ≤ 1 is strictly impossible for any N ≥ 2 regardless of gate count L;
4


(b) for every C̃ > 1, every output wire or (0 ≤ r < JN ) must satisfy
d(or ) ≥

log2 N
k
=
.
2 log2 C̃
2 log2 C̃

(5)

(3) Exact Sharp Leveled Unitary Gate–Bit Conservation Law: If C is any leveled L-gate
binary linear SLP of depth D ≥ 1 computing UT = N −1/2 T over C with weight bound C̃ > 1,
P
then every layer ℓ ∈ {1, . . . , D} has width Wℓ ≥ rank(UT ) = JN , hence L = D
ℓ=1 Wℓ ≥ JN D,
and combining with (5) yields
L · log2 C̃ ≥ (JN D) · log2 C̃ ≥

1
1
JN log2 N = JN k.
2
2

(6)

Unlike Morgenstern’s unnormalized bound (2) (where radix-2 Cooley–Tukey has C = 2 and ratio
2), the leveled unitary bound (6) is sharp with zero slack:
Cooley–Tukey (D = k,
√ unitary radix-2
1
1
r
√
L = JN k, butterfly gates z± = 2 (u ± ω v) with C̃ = 2, log2 C̃ = 2 ) achieves exact equality
L log2 C̃ = 21 JN k.

Lint
Proof. (1) From det(T ) = det(Dout ) det(M ) det(Din ) and | det(M )| ≤ Cint
(Theorem 2.1(1)), we
Lint QJN
JN/2
−1 = N θ
have N
= | det(T )| ≤ Cint
|λ
µ
|;
taking
log
gives
(4).
Setting
λ
r = 1, µr = γ
2
r=1 r r
1
gives L log2 C ≥ ( 2 − θ)JN k (Lean 4 gamma_scaled_morgenstern_blowup).
(2) We prove ∥v(w)∥1 ≤ C̃ d(w) by induction on gate index (mechanized over Z in Lean 4
slp_l1_le_pow_depth). At depth 0, ∥v(xr )∥1 = ∥er ∥1 = 1 = C̃ 0 . For gate w = αu + βz with
m = max(d(u), d(z)) and C̃ ≥ 1, the triangle inequality gives

∥v(w)∥1 ≤ |α|∥v(u)∥1 + |β|∥v(z)∥1 ≤ (|α| + |β|)C̃ m ≤ C̃ m+1 = C̃ d(w) .
(If C̃ < 1, replacing C̃ by 1 gives ∥v(w)∥1 ≤ 1.) Because every character χ(g) of a finite abelian
L
group satisfies |χ(g)| = 1, every row of UT = N −1/2 Jj=1 FGj has N nonzero entries of modulus
−1/2 = N 1/2 . Thus N 1/2 ≤ C̃ d(or ) , which is impossible for C̃ ≤ 1
N −1/2 , hence ∥e⊤
r UT ∥1 = N · N
when N ≥ 2 (Lean 4 weight_le_one_impossible_for_l1_ge_two) and yields (5) for C̃ > 1.
(3) In any leveled circuit of depth D, the outputs at layer D are linear functions solely of the
Wℓ wires in layer ℓ, so UT : CJN → CJN factors through CWℓ . Since UT is unitary, rank(UT ) =
P
JN ≤ Wℓ for every ℓ ∈ {1, . . . , D}, so L = D
ℓ=1 Wℓ ≥ JN D. Every output lies at layer D, so (5)
gives D log2 C̃ ≥ 12 k. Multiplying yields (6) (Lean 4 unitary_leveled_gate_bit_conservation).
√
r
√ |=
Unitary Cooley–Tukey has D = k, L = JN k, and C̃ = | √12 | + | ±ω
2, saturating (6) identically.
2
Remark 2.3 (Leveled vs. Unleveled Unitary Circuits). Theorem 2.2(3) requires the synchronouslayer (leveled) property (no skip-edges bypassing layers without pass-through accounting). For
arbitrary unleveled circuits computing unitary UT , Morgenstern’s determinant bound vanishes at
| det(UT )| = 1; however, Theorem 2.2(2) still forces every output wire to have depth d(or ) ≥ 2 logk C̃ ,
2

so any unleveled sub-logarithmic circuit (L = o(JN k)) with bounded weights C̃ = O(1) must
have depth D = Ω(k) and average new gates per depth level L/D = o(JN ) (massive irregular
skip-connections).

2.3

Complex-FFT vs. Bounded-Exponent Product-Group NTT Precision Dichotomy

Theorem 2.4 (Bounded-Exponent Product-Group NTT Dichotomy and Exact Thresholds). Fix an
odd prime field Fq (q ≥ 3) of constant bit-width w = ⌈log2 q⌉.
(1) Constant-Width Escape for Bounded-Exponent Product Groups: Let G = m
r=1 Z/er Z
Q
be any finite abelian product group of order N = 2k = m
whose
exponent
exp(G)
=
e
r
r=1
maxr er divides q − 1 (note gcd(N, q) = 1 since q is odd). Then Fq contains all exp(G)-th
Q

5


Table 1: Sensitivity of the complex-vs.-NTT crossover keq = (2c0 w)2/(1−2ε) to the leading constant
c0 and exponent slack ε for ML-KEM (q = 3329, w = 12) and ML-DSA (q = 8380417, w = 23).
Strict separation bmin (k) > w requires k > keq . Entries for ε = 0 are exact integers 4c20 w2 ; entries for
ε > 0 report exact ceilings ⌈keq ⌉ (minimal integer k > keq ; real values 1167.18, 2821.81 and 4954.70,
14351.41).
Modulus (w bits)
ML-KEM F3329 (w = 12)
ML-DSA F8380417 (w = 23)

c0 =1, ε=0

c0 =2, ε=0

576
2,116

2,304
8,464

c0 =4, ε=0 c0 =8, ε=0
9,216
33,856

36,864
135,424

c0 =1, ε=0.05 c0 =1, ε=0.10
1,168
4,955

2,822
14,352

roots of unity, so FG is well-defined over Fq with every scalar in {0, . . . , q − 1} fitting in w
bits independent of N (and m). Conditional on OpenAI’s bound (1) over Fq , FG admits
CFq (FG ) ≤ Cε N (1 + log2 N )1/2+ε gates at constant scalar width w, escaping the Archimedean
blow-up (3).
(2) Exact Complex-vs.-NTT Crossover Thresholds: Comparing the complex scalar dynamic1/2−ε
range floor bmin (k) = k 2c0 against fixed prime width w, strict separation bmin (k) > w holds iff
k > keq := (2c0 w)2/(1−2ε) (at ε = 0, k > 4c20 w2 ). In particular, at c0 = 1, ε = 0:
• For ML-KEM/Kyber [5] q = 3329 (q−1 = 28 ·13, w = 12 bits) and G = (Z/256Z)m (k = 8m):
k = 576 (m = 72) is the exact equality threshold (bmin = 12 = w),√while strict separation
bmin > w holds for all k > 576, beginning at m = 73, k = 584 (bmin = 584/2 ≈ 12.083 > 12),
with the first square multiple of 8 at m = 98, k = 784 = 282 (bmin = 14 > 12).
• For ML-DSA/Dilithium [4] q = 8380417 (q − 1 = 213 · 1023, w = 23 bits) and G =
(Z/4096Z)m (k = 12m): exact equality occurs at k = 2116 = 462 (bmin = 23 = w),
m = 176
√ gives k = 2112 < 2116, and strict separation begins at m = 177, k = 2124
(bmin = 2124/2 ≈ 23.043 > 23).
(3) Cyclic NTT Width Barrier and Kronecker Product-Group Budget: Conversely, for
a cyclic group G = Z/2k Z, requiring 2k | (q − 1) forces q ≥ 2k + 1 > 2k and hence w =
1/2−ε
⌈log2 q⌉ ≥ k + 1 > k (Lean 4 cyclic_ntt_modulus_width_barrier), which exceeds k 2c0
for all k > (2c0 )−2/(1+2ε) . For explicit tensor-product circuits on G = (Z/eZ)m , recursive
Kronecker factorization uses exactly Lm = mem−1 L(Z/eZ) gates (Lean 4 kronecker_product_
gate_budget).
Proof. Since q ≥ 3 is prime, F×
q is cyclic of order q−1, so exp(G) | (q−1) ensures Fq contains primitive
er -th roots of unity ωr for every factor Z/er Z, and N = 2k is invertible in Fq . The threshold condition
k1/2−ε
2/(1−2ε) specializes at ε = 0 to k > 4c2 w 2 , yielding exact equalities 4 ·
0
2c0 > w ⇐⇒ k > (2c0 w)
2
2
12 = 576 and 4·23 = 2116 and minimal strict product-group instances 8·73 = 584 and 12·177 = 2124
(kernel-verified with zero axioms in Lean 4 kyber_threshold_576_eq_and_584_strict, dilithium_
threshold_2116_eq_and_2124_strict, and post_quantum_ntt_root_parameters). For cyclic
Z/2k Z, 2k | (q − 1) with q > 1 implies q − 1 ≥ 2k , so 2w ≥ q ≥ 2k + 1 > 2k , hence w ≥ k + 1. Finally,
the Kronecker recursion L1 = Le , Lm+1 = eLm + em Le solves by induction to Lm = mem−1 Le .
Remark 2.5 (Asymptotic Scale and Post-Quantum Cryptographic Scope). Table 1 demonstrates
candidly that for realistic constants c0 ≥ 4 or nonzero ε > 0, the crossover order N = 2k is
astronomically large (keq = 36,864 at c0 = 8, ε = 0 for F3329 ). Moreover, standardized NIST MLKEM [5] and ML-DSA [4] operate on fixed-dimension negacyclic polynomial rings Zq [X]/(X 256 + 1)
rather than growing-dimension product groups (Z/256Z)m or (Z/4096Z)m . Theorem 2.4 is therefore
a structural and asymptotic precision dichotomy distinguishing Archimedean complex arithmetic from
non-Archimedean bounded-exponent finite-field transforms, not an immediate drop-in replacement
for fixed-n = 256 cryptographic NTT implementations.
6


Padé [2/2] Rectangular Bracket, Irrationality, Negative-Pell Sandwich, and
Bounded-Weight Convolution

2.4

Theorem 2.6 (Pythagorean Rectangular Separation,
Sandwich, and
√ Padé Bracket, Negative-Pell
√
2
2
Bounded-Weight Convolution). Let ∆rect (L) := (L + 1 + L ) − (L + 1) = 1 + L − 1 be OpenAI’s
per-bit rectangular rank–support gap [7] at aspect ratio L > 0.
(1) Unconditional Padé [2/2] Rational Bracket: For every L > 0,
p
2L2
L2
2−1 <
<
1
+
L
,
4 + L2
2


2

2L
with exact squared remainder 1 + L2 − 1 + 4+L
2


2

(7)

6

L
= (4+L
2 )2 > 0 (Lean 4 rect_pade_lower_
2

2

L
2L
bound_exact and rect_upper_bound_cleared). Moreover, 2+L
< 4+L
2 holds if and only if
0 < L < 2 (Lean 4 pade_beats_v1_bracket_iff), improving the v1 relative error from Θ(L)

√
√
2k
to Θ(L4 ) as L → 0+ . At OpenAI’s critical height Lk = 1/ k, k∆rect (1/ k) ∈ 4k+1
, 12 =


1
1
1
2 − 8k+2 , 2


.

(2) Irrationality and Negative-Pell Pythagorean Approximation: For every integer √
k ≥ 1,
k(k
+
1)
is
never
a
perfect
square
(Lean
4
no_square_k_times_k_plus_one),
so
∆
(1/
k) =
rect
p
2
(k + 1)/k − 1 is irrational for every integer k ≥ 1 (even when k = s is a perfect square).
Every integer pair u > v > 0 yields a zero-radical rational point L(u, v) = u22uv
∈ Q>0 with
−v 2
2

∆rect (L(u, v)) = u22v−v2 ∈ Q>0 . For every s ≥ 1 (k = s2 ), the continued-fraction convergents
√
(un , vn ) of s + s2 + 1 = [2s; 2s] defined by (u0 , v0 ) = (2s, 1) and (un+1 , vn+1 ) = (2sun + vn , un )
satisfy the exact alternating negative-Pell identity (Lean 4 pell_negative_identity)
u2n − 2sun vn − vn2 = (−1)n+1 ,

L(un , vn ) −

1
(−1)n
=
,
s
s(u2n − vn2 )

(8)

yielding an explicit zero-radical Pythagorean approximation sequence converging exponentially to
1/s (within the dense Pythagorean locus {L(u, v)} ⊂ R>0 ) and the explicit two-sided rational
Pythagorean sandwich (at n = 1 and n = 0, Lean 4 pell_pythagorean_sandwich_cleared):
2s2
8s4
2
<
s
∆
(1/s)
<
rect
16s4 + 4s2 + 1
4s2 − 1

(∀s ≥ 1).

(9)

(3) Exact Finite-N Crossovers and Bounded-Weight Inverse-DFT / Convolution Accounting: Comparing c0 N k 1/2+ε against Cooley–Tukey N k, strict gate savings occur iff
2/(1−2ε)
k > c0
(e.g. k > 64, N > 264 at c0 = 8, ε = 0). For bilinear group convolution
(a, x) 7→ a ∗G x = FG−1 (diag(FG a)(FG x)):
• Unrestricted scalar model: Scaling output gates by 1/N preserves gate count (L(FG−1 ) =
L(FG )), giving 3L(FG ) linear gates plus N bilinear multiplications (3L(FG ) + N ≤ 4L(FG )
when L(FG ) ≥ N ).
• Bounded-weight complex model (|αg | + |βg | ≤ C): Because FG−1 = N1 FG† = N1 FG in the
symmetric character basis (so conjugating gate scalars yields LC (FG† ) = LC (FG ) without
increasing |αg | + |βg |), folding 1/N into an output gate reduces its weight by 1/N < 1;
however, if an output wire of FG† has out-degree > 0 (reused internally in the DAG),
directly scaling that gate corrupts downstream wires. Preserving weight bound ≤ C safely
therefore costs at most N unary output-scaling gates (yr = N1 wor , weight 1/N < C), giving
LC (FG−1 ) ≤ LC (FG )+N and total bilinear convolution cost at most 3LC (FG )+2N ≤ 5LC (FG )
(tightening to 3LC (FG ) + N ≤ 4LC (FG ) whenever all output wires of FG† have fan-out 0,
and analogously over Fq with N −1 mod q; Lean 4 bounded_weight_convolution_budgets).
For fixed kernel a, cost reduces to 2LC (FG ) + 2N (or 2LC (FG ) + N at zero output fan-out).
7


2

2

2

4q +3p
2L
Proof. (1) Writing L = p/q > 0, 1 + 4+L
2 = 4q 2 +p2 ; clearing denominators after squaring gives
(q 2 + p2 )(4q 2 + p2 )2 − q 2 (4q 2 + 3p2 )2 = p6 > 0, proving the lower bound in (7). Similarly (1 + L2 /2)2 −
L2
2L2
(1 + L2 ) = L4 /4 > 0 proves the upper bound. Comparing denominators gives 2+L
⇐⇒
< 4+L
2
4 + L2 < 4 + 2L ⇐⇒ L < 2.
(2) For any integer k ≥ 1, k 2 < k(k + 1) < (k + 1)2√, so k(k + 1) lies strictly between consecutive
k(k+1)

squares and cannot be a square; hence (k + 1)/k =
∈
/ Q. For the negative-Pell recurrence,
k
2
2
at n = 0: (2s) − 2s(2s)(1) − 1 = −1. Inductively, (2su + v)2 − 2s(2su + v)u − u2 = −(u2 −
2suv − v 2 ) = −(−1)n+1 = (−1)n+2 . Dividing 2sun vn − (u2n − vn2 ) = (−1)n by s(u2n − vn2 ) > 0
gives (8). Since L 7→ ∆rect (L) is strictly increasing on (0, ∞) and L(u1 , v1 ) < 1/s < L(u0 , v0 )
2
2
n
by (8), evaluating ∆rect (L(un , vn )) = u22v−v
2 at (u0 , v0 ) = (2s, 1) and (u1 , v1 ) = (4s + 1, 2s) (where
n
n
u21 − v12 = 16s4 + 4s2 + 1) yields (9) directly.
(3) Immediate from c0 k 1/2+ε < k ⇐⇒ c0 < k 1/2−ε and the fan-out accounting above.
p

2.5

Complete Formal Specification and Soundness of FOURIER-GATE-CERT-2.0

Theorem 2.7 (Soundness and Completeness of FOURIER-GATE-CERT-2.0). Let verify_fourier_
certificate_exact (src/verify_fourier_gate_exact.py) be the embedded pure-stdlib verifier
operating exclusively over Python arbitrary-precision int and fractions.Fraction (recursively
rejecting all JSON floating-point numbers, decimal/scientific strings, and booleans in numeric slots).
A JSON payload with schema == "FOURIER-GATE-CERT-2.0" is accepted if and only if it satisfies
the exact algebraic predicate of one of four mutually exclusive modes:
(1) morgenstern_conservation: strict integers 1 ≤ k ≤ 104 , 1 ≤ J ≤ 109 , N = 2k (literal integer
or exact string "2ˆk"), L ≥ 1 (with L ≤ 1030 N when k ≤ 128), exact rational b ∈ Q>0 , optional
γlog2 ∈ Q (default 0) with k/2 + γlog2 > 0 (or explicit leveled_unitary_depth D ≥ 1 with
JN (k/2+γ

)

log2
k
γlog2 = −k/2), exact bmin =
(or JN
L
2L in leveled unitary mode), and exact status
"morgenstern_consistent" iff b ≥ bmin (plus L ≥ JN D and 2Db ≥ k in leveled unitary mode)
and "morgenstern_violated" otherwise. Status "feasible" is strictly rejected because (2)
is a necessary condition, not sufficient for circuit existence. When optional ntt_comparison
(q, w, c0 , strict_separation) is supplied, q ∈ [3, 1012 ] is an odd prime, w = ⌈log2 q⌉, c0 ≥ 1, and
strict_separation ⇐⇒ (k > 4c20 w2 ).

(2) pythagorean_rect_separation: strict integers 0 < v < u ≤ 1012 and 1 ≤ k ≤ 109 , matching
2
2
2
recomputed L = u22uv
, h = uu2 +v
, ∆rect = u22v−v2 , total_gap = k∆rect , 1+L2 = h2 , both brackets
−v 2
−v 2
L2
L2
2L2
L2
2+L < ∆rect < 2 and 4+L2 < ∆rect < 2 , and (when pell_target_s = s ≥ 1 is supplied)
2 −2suv−v 2 )
u2 − 2suv − v 2 ∈ {−1, +1} with exact error L − 1s = −(us(u
.
2 −v 2 )

(3) exact_hadamard_circuit_q: strict integer 1 ≤ k ≤ 6 (N = 2k ≤ 64), non-empty gate
list of length 1 ≤ L ≤ 4096, explicit output_wires (o0 , . . . , oN −1 ) ∈ {0, . . . , N + L − 1}N ,
acyclic gates 0 ≤ in1 , in2 < N + idx with exact rational weights ag , bg ∈ Q, maximum weight
C = maxg (|ag | + |bg |) > 1 matching claimed_C, exact N -basis evaluation yielding Mrc =
(−1)popcount(r & c) and M ⊤ M = N IN , exact Morgenstern check C 2L ≥ N N , and exact per-output
ℓ1 -depth check C d(or ) ≥ N for all r.
(4) exact_ntt_circuit_fq: odd prime 3 ≤ q ≤ 1012 (verified by deterministic Miller–Rabin
exact up to 3.317 × 1024 , strictly rejecting q = 2 and all composites), group_type either
"cyclic" or "product", power-of-two factors [e1 , . . . , em ] with et = 2kt ≥ 2 (kt ≥ 1) and
Q
et /2
et
N = m
≡ q−1
t=1 et ∈ [2, 64], roots [ω1 , . . . , ωm ] with 1 ≤ ωt < q, ωt ≡ 1 (mod q), and ωt
(mod q) (necessary and sufficient for ordF×
(ω
)
=
e
for
all
odd
primes
q
≥
3
and
k
≥
1),
nont
t
t
q
empty acyclic gate list (1 ≤ L ≤ 4096) with canonical residues 0 ≤ ag , bg < q, explicit output_
Q
r t ct
wires in {0, . . . , N + L − 1}N , exact N -basis evaluation over Fq matching Mr,c ≡ m
t=1 ωt
(mod q), and (when convolution_check (a, x, y) is supplied) length-N canonical lists satisfying
FG−1 (diag(FG a)(FG x)) ≡ a ∗G x ≡ y (mod q).
8


Proof. Because every numeric field is parsed strictly as int or exact Fraction (with recursive
rejection of floats and booleans), zero rounding error occurs. Modes 1–3 recompute every claimed
value, matrix entry, orthogonality product, Morgenstern power, and depth bound directly from the
inputs and reject any mismatch.
For Mode 4’s multiplicative-order test, let q ≥ 3 be an odd prime, k ≥ 1, e = 2k , and 1 ≤ ω < q
k
k−1
(mechanized in full generality in Lean 4 mode4_order_iff). (⇒) Suppose ω 2 ≡ 1 and ω 2
≡ q−1
(mod q). If ω d ≡ 1 (mod q) for some 1 ≤ d < 2k , then by Euclidean descent ω g ≡ 1 (mod q)
k−1
where g = gcd(d, 2k ) < 2k . Every proper divisor of 2k divides 2k−1 , whence ω 2
≡ 1 (mod q),
forcing 1 ≡ q − 1 (mod q) and q | 2, contradicting q ≥ 3. (⇐) Conversely, if ordF×
(ω)
= 2k , then
q
k−1

x = ω2
mod q satisfies x2 ≡ 1 (mod q), so q | (x − 1)(x + 1). By Euclid’s lemma for prime q,
either q | (x − 1) (giving x = 1, contradicting minimality of 2k ) or q | (x + 1) (giving x = q − 1).
Note that the odd-prime hypothesis q ≥ 3 is strictly indispensable: at q = 2, k = 1, N = 2, ω = 1, 2 is
prime and 12 ≡ 1, 11 ≡ 1 = q − 1 (mod 2), yet ordF× (1) = 1 ̸= 2 and gcd(N, q) = 2 ̸= 1 (formalized
2
in Lean 4 mode4_q2_counterexample and tested as an explicit adversarial attack).
Finally, in Mode 4, 0 ≤ in1 , in2 < N + idx ensures acyclicity, canonical residues prevent
modular aliasing, deterministic Miller–Rabin with bases {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37} is
mathematically exact for all q < 3.317 × 1024 (well above 1012 ), and exact evaluation on all N
×N uniquely.
standard basis vectors determines the linear map M ∈ FN
q

3

Standalone Zero-Import Lean 4.36.0 Formalization

The standalone file lean/MorgensternGateBitCert.lean (pinned to leanprover/lean4:v4.36.0)
compiles with zero import statements under lean -DwarningAsError=true with zero errors and
zero warnings. Verbatim #print axioms output across all 41 public theorems plus the concrete
2 × 2 Leibniz determinant instance det2_leibniz (42 audited declarations, archived in data/lean_
axioms_audit.txt) confirms:
• Zero forbidden axioms: 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool (zero
native_decide), 0 Lean.trustCompiler, 0 custom axioms.
• Axiom breakdown across all 42 declarations: 3 zero-axiom theorems, 8 theorems depending
only on [propext], and 31 declarations depending only on [propext, Quot.sound].

4

Exact Certificate Suite, Benchmarks, and Red-Teaming

All 26 exact certificates in data/certs/ are generated and verified by the embedded pure-stdlib verifier src/verify_fourier_gate_exact.py, producing the deterministic report data/verification_
report.json (SHA-256 32120ef8057daaf28e3e7be40751ac977b971badacfd23f59bb78bc53ab8dfc4), audited
with AST = (0, 0, 0) on both src/ and tests/. Table 3 lists all 26 verified instances alongside
median read-only timings (rounded consistently from integer-microsecond runs on OVH Limburgo,
matching Figure 3(b) 1:1).

4.1

Live Adversarial Red-Team Suite (67/67 Rejected)

The side-effect-free test suite tests/test_fourier_gate_exact.py passes 70/70 checks under
pytest -W error on OVH Limburgo, verifying: (1) strict AST = (0, 0, 0) zero-float hygiene on
both source and tests; (2) full re-verification and SHA-256 match of all 26 archived certificates and
data/verification_report.json; and (3) 67/67 live adversarial red-team attacks rejected cleanly
with CertificateError, including:
• Mode 4 odd-prime & root forgeries: exact q = 2, N = 2, ω = 1 counterexample attack, composites
q = 15 and Carmichael number q = 561, non-primitive roots (ω = 1, order-2, order-4 claiming
9


Table 2: Architecture of the standalone zero-import Lean 4.36.0 module (MorgensternGateBit
Cert.lean): 42 audited declarations compiled with -DwarningAsError=true, zero sorry, zero
Classical.choice, and zero Lean.ofReduceBool.
Section

Headline Lean 4 Identifiers

Formalized Mathematical Content

Axioms

1. Linear SLP &
ℓ1 -Depth

slp_eval_eq_dot_row, slp_
l1_le_pow_depth, weight_le_
one_impossible_for_l1_ge_
two, unitary_leveled_gate_
bit_conservation

Row-vector semantics of arbitrary SLPZ; inductive
∥v(w)∥1 ≤ C d(w) ; impossibility of C ≤ 1; sharp
leveled unitary law 2Lb ≥ JN k.

[p] / [p, Q]

2. Morgenstern
1973 Induction

det_swap, det_id_selection_
le_one, morgenstern_one_
step, morgenstern_slp_
determinant_bound,
morgenstern_gate_bit_
conservation_from_slp,
det2_leibniz

Full L-gate structural induction on arbitrary n-dim
SLPZ over any MultilinearDet n (constructive
pigeonhole + swap sorting); concrete Leibniz 2 × 2
instance; | det(H2 )| = 2, | det(H4 )| = 16.

[p, Q]

3. Blow-Up &
NTT Thresholds

boundary_scaling_
conservation, gamma_scaled_
morgenstern_blowup, kyber_
threshold_576_eq_and_584_
strict, dilithium_
threshold_2116_eq_and_
2124_strict, cyclic_ntt_
modulus_width_barrier

Diagonal boundary split; γ-scaled law (θ < 1/2);
none / [p] / [p, Q]
exact Kyber k = 576 eq. vs. k = 584 strict;
Dilithium k = 2116 vs. k = 2124; cyclic w ≥ k + 1;
exact Kyber/Dilithium roots.

4. Mode 4 Order

prime_dvd_mul, mode4_order_
iff, mode4_q2_
counterexample

Constructive Euclid’s lemma; full iff order theorem
for all odd primes q ≥ 3, k ≥ 1; exact
q = 2, N = 2, ω = 1 counterexample.

[p, Q]

5. Padé, Pell &
Budgets

rect_pade_lower_bound_
exact, pade_beats_v1_
bracket_iff, no_square_k_
times_k_plus_one, pell_
negative_identity, pell_
pythagorean_sandwich_
cleared, kronecker_product_
gate_budget

Padé [2/2] exact gap p6 ;√beats v1 iff L < 2;
irrationality of ∆rect (1/ k); alternating
negative-Pell recurrence & two-sided rational
sandwich; convolution & Kronecker budgets.

[p, Q]

6. Certified
DAGs in Lean

hadamard4_slp_certified,
hadamard8_slp_certified,
ntt_F17_N4_slp_certified,
ntt_Kyber3329_N8_slp_
certified, ntt_Kyber3329_
Z4xZ4_slp_certified

Kernel-checked acyclic DAGs (H4 , H8 over Z; F17
N = 4, ML-KEM F3329 N = 8, and 2D
product-group (Z/4Z)2 over F3329 , 64 gates).

[p] / [p, Q]

order 8), conflicting cyclic omega/omegas mismatch, non-canonical residues (−1 and ≥ q),
tampered 1D cyclic and 2D product-group convolutions, malformed non-list convolution fields;
• Mode 1 boundary & semantics forgeries: rejection of legacy "feasible" status, false strictseparation claim at the k = 576 equality point, false non-strict claim at k = 584, q = 2 in
ntt_comparison, huge-k DoS (k = 10001), float and boolean-as-integer smuggling;
• Modes 2–3 structural forgeries: non-Pell pairs claiming negative-Pell certification, tampered
Padé/Pythagorean fractions, k = 0, L = 0 empty gate lists, missing/out-of-bounds/permuted
output_wires, cyclic/future wire references, and tampered Hadamard gate weights.

5

Limitations, Formalization Boundary, and Outlook

We state four explicit scope boundaries:
(1) Prose-vs.-Lean formalization boundary: Lean 4 (lean/MorgensternGateBitCert.lean)
mechanizes exact linear SLP semantics over Z and Fq , ℓ1 -norm depth growth, Morgenstern’s
full L-gate determinant induction over any MultilinearDet n, the exact Mode 4 odd-prime
order iff theorem, Padé/Pell rational bounds, and 5 concrete DAGs. Complex-number analytic
bridges (character orthogonality FG FG† = N IN over C, real log2 , and diagonal det(Dout M Din )
over C) are proved rigorously in prose in Section 2 without Mathlib.
10


Table 3: Complete 26-certificate suite verified by FOURIER-GATE-CERT-2.0 across Modes 1–4 (up
to N = 64, including 2D and 3D bounded-exponent product-group NTTs over ML-KEM F3329
and ML-DSA F8380417 ). Timings are read-only medians from –benchmark in exact agreement with
Figure 3(b).
Certificate File (data/certs/)

Mode Exact Algebraic / Circuit Specification

Gates L Time (ms)

morg_consistent_H16.cert.json
morg_violated_sublog_c2.cert.json
morg_violated_batched_J8_k64.cert.json
morg_kyber_eq_k576.cert.json
morg_kyber_strict_k584.cert.json
morg_unitary_leveled_H64.cert.json

1
1
1
1
1
1

J=1, k=4, b=1, bmin =1/2 (consistent)
64
J=1, k=16, L=4N, b=1 < bmin =2 (violated)
262,144
J=8, k=64, L=8JN, b=3 < bmin =4 (violated)
64·264
Kyber F3329 (w=12, c0 =1): k=576, bmin =12 (eq.)
24·2576
Kyber F3329 (w=12, c0 =1): k=584, bmin >12 (strict) 24·2584
Leveled unitary U64 (D=6, b=1/2, ratio = 1)
384

0.040
0.017
0.018
0.040
0.037
0.025

rect_pyth_u3_v1_k16.cert.json
rect_pyth_u5_v1_k64.cert.json
rect_pyth_u9_v1_k64.cert.json
rect_pell_s4_n0_k16.cert.json
rect_pell_s4_n1_k16.cert.json

2
2
2
2
2

(u, v)=(3, 1), L=3/4, ∆=1/4, Padé & v1 brackets
(u, v)=(5, 1), L=5/12, ∆=1/12, gap = 16/3
(u, v)=(9, 1), L=9/40, ∆=1/40, gap = 8/5
Pell s=4, n=0: (8, 1), L−1/4=+1/252
Pell s=4, n=1: (65, 8), L−1/4=−1/16644

—
—
—
—
—

0.037
0.046
0.038
0.059
0.063

hadamard_H4_exact.cert.json
hadamard_H8_exact.cert.json
hadamard_H16_exact.cert.json
hadamard_H32_exact.cert.json
hadamard_H64_exact.cert.json

3
3
3
3
3

H4 / Q: C=2, M ⊤ M =4I4 , ratio = 2
H8 / Q: C=2, M ⊤ M =8I8 , ratio = 2
H16 / Q: C=2, M ⊤ M =16I16 , ratio = 2
H32 / Q: C=2, M ⊤ M =32I32 , ratio = 2
H64 / Q: C=2, M ⊤ M =64I64 , ratio = 2

8
24
64
160
384

0.432
4.578
19.39
167.0
1083.3

ntt_F17_N4.cert.json
ntt_F17_N8.cert.json
ntt_F257_N16.cert.json
ntt_Kyber3329_N8.cert.json
ntt_Kyber3329_N16.cert.json
ntt_Kyber3329_N64.cert.json
ntt_Kyber3329_Z4xZ4.cert.json
ntt_Kyber3329_Z4xZ4xZ4.cert.json
ntt_Kyber3329_Z8xZ8.cert.json
ntt_Dilithium8380417_Z8xZ8.cert.json

4
4
4
4
4
4
4
4
4
4

Cyclic F17 , Z/4Z, ω=4 + conv.
Cyclic F17 , Z/8Z, ω=9 + conv.
Cyclic F257 , Z/16Z, ω=2 + conv.
Cyclic Kyber F3329 , Z/8Z, ω=2580 + conv.
Cyclic Kyber F3329 , Z/16Z, ω=2642 + conv.
Cyclic Kyber F3329 , Z/64Z, ω=296 + conv.
2D (Z/4Z)2 (N =16, exp =4), F3329 + conv.
3D (Z/4Z)3 (N =64, exp =4), F3329 + conv.
2D (Z/8Z)2 (N =64, exp =8), F3329 + conv.
2D (Z/8Z)2 (N =64, exp =8), F8380417 + conv.

8
24
64
24
64
384
64
384
384
384

0.094
0.250
0.878
0.339
1.109
28.33
1.211
28.82
24.15
35.19

(2) Asymptotic scale of sub-logarithmic circuits: Our certified Mode 3–4 DAGs verify
canonical N log2 N Walsh–Hadamard, cyclic NTT, and 2D/3D product-group NTT circuits up
to N = 64 (384 gates) via exact full N -basis evaluation; they do not yet instantiate an explicit
2/(1−2ε)
sub-logarithmic prime-tensor-power circuit from [7], whose crossover occurs only at k > c0
(Figure 3(a)). Extending certification to larger N will require randomized Freivalds verification
paired with sparse DAG evaluation.
(3) Unleveled unitary circuits: Theorem 2.2(3) establishes exact Gate–Bit Conservation for
leveled unitary circuits; determining whether an unleveled circuit with bounded weights C̃ = O(1)
and irregular skip-connections can compute the unitary DFT UT = N −1/2 T in o(JN log2 N )
gates remains a compelling open problem.
(4) Cryptographic applicability: As detailed in Remark 2.5, Theorem 2.4 is conditional on [7]
over Fq and separates growing-dimension bounded-exponent product groups (Z/eZ)m from
complex FFTs; fixed-size NIST ML-KEM/ML-DSA rings Zq [X]/(X 256 + 1) do not fall into the
large-m asymptotic crossover regime.

References
[1] Peter Bürgisser, Michael Clausen, and M. Amin Shokrollahi. Algebraic Complexity Theory,
volume 315 of Grundlehren der mathematischen Wissenschaften. Springer, 1997.
[2] James W. Cooley and John W. Tukey. An algorithm for the machine calculation of complex
Fourier series. Mathematics of Computation, 19(90):297–301, 1965.
[3] Jacques Morgenstern. Note on a lower bound of the linear complexity of the fast Fourier
transform. Journal of the ACM, 20(2):305–306, 1973.
11


(b) Complex bmin = log2 Cmin (Cmin = N o(1)) vs. Fixed-w NTTs

(a) Morgenstern C = 2 Forbidden Zone vs. Sub-Logarithmic Gates
Complex scalar bit-width floor bmin (bits)

Normalized linear gates L/(JN)

30
103

102

Cooley-Tukey L/(JN) = k
Morgenstern C = 2 floor: k/2
Forbidden zone over ℂ (C ≤ 2)
OpenAI c0 = 1, ε = 0: k 1/2
OpenAI c0 = 4, ε = 0.05: 4k 0.55

101

0

500

1000

1500

Log-order k = log2 N

2000

2500

bmin = 12 k 1/2 (c0 = 1, ε = 0)
bmin = 12 k 0.45 (c0 = 1, ε = 0.05)
bmin = 14 k 1/2 (c0 = 2, ε = 0)
ML-KEM 3329 (w = 12 bits)
ML-DSA 8380417 (w = 23 bits)

25

Eq. k = 2116
Strict k ≥ 2124

20
15
10
5
0

Eq. k = 576
Strict k ≥ 584

0

500

1000

1500

2000

Log-order k = log2 N (product groups (ℤ/eℤ)m)

2500

Figure 1: Morgenstern Gate–Bit Conservation Law and Precision Dichotomy. (a) Sub-logarithmic
c0 k 1/2+ε gate counts penetrate the complex C ≤ 2 forbidden zone (L/(JN ) < k/2). (b) Complex
1/2−ε
scalar bit-width floor bmin = log2 Cmin = k 2c0 (so scalar magnitude Cmin = 2bmin is superpolylogarithmic in N and sub-polynomial N o(1) ) compared with constant-width bounded-exponent
product-group NTTs over ML-KEM F3329 (w = 12, exact equality k = 576, strict separation k ≥ 584)
and ML-DSA F8380417 (w = 23, equality k = 2116, strict k ≥ 2124).
[4] National Institute of Standards and Technology. Module-lattice-based digital signature standard
(ML-DSA). Federal Information Processing Standards Publication FIPS 204, U.S. Department
of Commerce, NIST, 2024.
[5] National Institute of Standards and Technology. Module-lattice-based key-encapsulation mechanism standard (ML-KEM). Federal Information Processing Standards Publication FIPS 203,
U.S. Department of Commerce, NIST, 2024.
[6] OpenAI. Euclidean geometry in the asymptotic spectrum of tensors. OpenAI Math Release
Preprint (openai/math, November 24, 2026), 2026.
[7] OpenAI. The logarithmic exponent of finite Fourier transforms. OpenAI Math Release Preprint
(openai/math, November 24, 2026), 2026.

12


(b) Relative Accuracy: Pade [2/2] and Pell Convergents

(a) Exact Rational Brackets and Pythagorean Locus
2.00

Upper bound L /2

Relative error |approx − Δrect|/Δrect

Exact Δrect(L) = √ 1 + L 2 − 1

1.75

Per-bit separation Δrect(L)

100

2

Pade [2/2] lower: 2L 2/(4 + L 2)
v1 lower: L 2/(2 + L)

1.50

Pythagorean (u, 1) exact points

1.25
1.00
0.75
0.50

10−2

10−4

10−6

10−8

v1 lower rel. error Θ(L)
Upper bound rel. error Θ(L 2)
Pade [2/2] lower rel. error Θ(L 4)

10−10

0.25

Pell n = 0 (u = 2s, v = 1) error
Pell n = 1 (u = 4s 2 + 1, v = 2s) error

0.00
0.00

0.25

0.50

0.75

1.00

1.25

1.50

1.75

10−2

2.00

Rectangle aspect ratio L > 0

10−1

100

Aspect ratio L (log scale)

Figure 2: Exact Rectangular Rank–Support Geometry. (a) Zero-radical Pythagorean evaluations
2
2L2
L2
∆rect (L) = u22v−v2 tightly bracketed between the Padé [2/2] lower bound 4+L
2 and 2 (strictly tighter
2

L
than v1’s 2+L
on (0, 2)). (b) Log-log relative error demonstrating Θ(L4 ) Padé [2/2] accuracy vs.
Θ(L) for v1, alongside the alternating negative-Pell Pythagorean convergents n = 0 and n = 1
targeting L = 1/s.

(a) Exact Finite-N Gate Crossover c k
0

1/2 + ε

<

(b) Certified Straight-Line DAG Timings (N ≤ 64)

k

ε = 0: k * = c

2
0

H / ℚ (384g)
H / ℚ (160g)
Dilithium (ℤ/8) (384g)
Kyber (ℤ/4) (384g)
Kyber N = 64 (384g)
Kyber (ℤ/8) (384g)
H / ℚ (64g)
H / ℚ (24g)
Kyber (ℤ/4) (64g)
Kyber N = 16 (64g)

N = 16 (64g)
H / ℚ (8g)
Kyber N = 8 (24g)
 N = 8 (24g)
 N = 4 (8g)

ε = 0.10: k * = c

− 2ε)
2/(1

0

167.0 ms

32

2.5
0

35.19 ms
28.82 ms
28.33 ms
24.15 ms
19.39 ms

2

102

3

2

*

Crossover log-order k = c

1083.3 ms

64

ε = 0.05: k * = c020/9

16

4.578 ms

8

2

101
c = 8, ε = 0 ⇒ k = 64
(N > 2 )
0

257

*

64

4

17

100

17

1

2

3

4

5

6

Leading constant c

7

8

9

10

1.211 ms
1.109 ms
0.878 ms
0.432 ms
0.339 ms
0.250 ms
0.094 ms

10−1

0

100

101

102

103

Exact zero-float verification time (ms, log scale)

Figure 3: Finite-N Gate Crossovers and Exact Zero-Float DAG Certification. (a) Exact crossover
2/(1−2ε)
log-order k∗ = c0
where c0 k 1/2+ε < k (k∗ = 64 at c0 = 8, ε = 0). (b) Median zero-float
verification times (exact match to Table 3) across 15 certified straight-line DAGs up to N = 64,
including 2D and 3D bounded-exponent product-group NTTs over ML-KEM F3329 and ML-DSA
F8380417 .

13

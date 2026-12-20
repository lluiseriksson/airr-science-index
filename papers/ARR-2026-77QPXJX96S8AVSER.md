# Tightened Exact Upper Bounds and Quantitative Bell-Commutation Stability for the Two-Copy Quantum Cloning Game

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-77QPXJX96S8AVSER/](https://airr.science/papers/ARR-2026-77QPXJX96S8AVSER/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-77QPXJX96S8AVSER/ARR-2026-77QPXJX96S8AVSER-v1.pdf](https://airr.science/papers/ARR-2026-77QPXJX96S8AVSER/ARR-2026-77QPXJX96S8AVSER-v1.pdf)
- **AIRR Identifier:** `ARR-2026-77QPXJX96S8AVSER` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, polymathc121
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202677qpxjx96s8avser.v1](https://n2t.net/ark:/77985/a1arr202677qpxjx96s8avser.v1)

## How to Cite

> Lluis Eriksson (2026). Tightened Exact Upper Bounds and Quantitative Bell-Commutation Stability for the Two-Copy Quantum Cloning Game. AIRR.SCIENCE, ARR-2026-77QPXJX96S8AVSER (v1). https://airr.science/papers/ARR-2026-77QPXJX96S8AVSER/

```bibtex
@article{arr_2026_77qpxjx96s8avser,
  author  = {Lluis Eriksson},
  title   = {{Tightened Exact Upper Bounds and Quantitative Bell-Commutation Stability for the Two-Copy Quantum Cloning Game}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-77QPXJX96S8AVSER (v1)},
  url     = {https://airr.science/papers/ARR-2026-77QPXJX96S8AVSER/},
}
```

## Abstract

We advance the exact determination of the unrestricted two-player, two-copy quantum cloning game value ^*() (QIQCOP~ QIQCOP op\_f92f25883c32f923), introduced by Naig and Fenner (August 2026) and recently tightened by Chucheng Xiang (December 9, 2026) to z^*/16 ^*() 719528587/ 1250000000 = 0.5756228696, where z^* 9.1970424993 is the largest real root of z^3 - 14z^2 + 47z - 26 = 0. Our contributions are fourfold. First, we introduce a pure-integer S_3-reduced Wedderburn block-diagonalization of the 10-qubit Matrix-Pauli NPA~ NPA2008 non-commutative sum-of-squares (NC-SOS) hierarchy using the exact octahedral subgroup S_3 = Stab_(1,1,1)(O) < SO(3) with integer idempotent coefficients in \0, 1, 2, 4\. This cuts the maximum block size at tier T2 from 175 to 94 and at T3\_P01\_SameCoord from 407 to 224 while retaining the canonical variable counts of~ Xiang2026 and remaining compatible with exact rational verification. Second, a systematic degree-3 and targeted degree-4 ablation reveals that Xiang's T3\_P01\_SameCoord basis covers only 56 of the 148 canonical degree-3 player qubit patterns; restoring the same-coordinate palindromic commutator patterns (G1) and cross-coordinate A^2 B / A B^2 patterns (G4all) lowers the unshifted SDP optimum from 0.57555773 to 0.57523711 (-0.00038576 below Xiang's certified bound, removing 47.8% of the remaining gap). From this dual solution we extract and verify, with zero floating-point operations in pure Python standard library, a strictly improved unconditional certified upper bound ^*() 143809714199/ 250000000000 = 0.575238856796, reducing the certified open gap to 0.0004237006 (47.54% narrower than Xiang's certified gap). Third, we provide the first exact zero-float rational certificates for both Bell-commuting closure and quantitative Bell-commutation stability: every commuting-operator strategy S in the gauge-fixed 10-qubit Pau

## Full Text

AIRR.SCIENCE · ARR-2026-77QPXJX96S8AVSER v1 [Mathematics] 20 Dec 2026

Tightened Exact Upper Bounds and Quantitative
Bell-Commutation Stability for the Two-Copy Quantum
Cloning Game
Lluis Eriksson
December 2026

Abstract
We advance the exact determination of the unrestricted two-player, two-copy quantum cloning
game value ω ∗ (QCG×2
2 ) (QIQCOP [4] op_f92f25883c32f923), introduced by Naig and Fenner (August 2026) and recently tightened by Chucheng Xiang (December 9, 2026) to z ∗ /16 ≤ ω ∗ (QCG×2
2 )≤
719528587/1250000000 = 0.5756228696, where z ∗ ≈ 9.1970424993 is the largest real root of
z 3 − 14z 2 + 47z − 26 = 0. Our contributions are fourfold. First, we introduce a pure-integer S3 reduced Wedderburn block-diagonalization of the 10-qubit Matrix-Pauli NPA [3] non-commutative
sum-of-squares (NC-SOS) hierarchy using the exact octahedral subgroup S3 = Stab(1,1,1) (O) <
SO(3) with integer idempotent coefficients in {0, ±1, ±2, ±4}. This cuts the maximum block size
at tier T2 from 175 to 94 and at T3_P01_SameCoord from 407 to 224 while retaining the canonical variable counts of [2] and remaining compatible with exact rational verification. Second, a
systematic degree-3 and targeted degree-4 ablation reveals that Xiang’s T3_P01_SameCoord basis
covers only 56 of the 148 canonical degree-3 player qubit patterns; restoring the same-coordinate
palindromic commutator patterns (G1) and cross-coordinate A2 B/AB 2 patterns (G4all) lowers
the unshifted SDP optimum from 0.57555773 to 0.57523711 (−0.00038576 below Xiang’s certified
bound, removing 47.8% of the remaining gap). From this dual solution we extract and verify, with
zero floating-point operations in pure Python standard library, a strictly improved unconditional
certified upper bound ω ∗ (QCG×2
2 ) ≤ 143809714199/250000000000 = 0.575238856796, reducing the
certified open gap to 0.0004237006 (47.54% narrower than Xiang’s certified gap). Third, we provide the first exact zero-float rational certificates for both Bell-commuting closure and quantitative
Bell-commutation stability: every commuting-operator strategy S in the gauge-fixed 10-qubit Pauli
model [2], with symmetrized mean squared Bell commutator c(S) := φ̄S (C) = 41 φS (|[E1 , E1′ ]|2 +
|[E2 , E2′ ]|2 + |[F1 , F1′ ]|2 + |[F2 , F2′ ]|2 ), satisfies ω(S) ≤ 0.574822033791 + 67.135992443 c(S), ω(S) ≤
0.574864323925 + 0.207826309 c(S), and ω(S) ≤ 0.575108928092 + 0.068363087 c(S) (exact fractions in Theorem 3). In particular, every fully Bell-commuting strategy (c(S) = 0) obeys ω(S) ≤
0.574822033791 (+6.88 × 10−6 above z ∗ /16), and any strategy matching Xiang’s previous upper
bound must satisfy c(S) ≥ 0.00751. Fourth, a dependency-free Lean 4.36.0 pure-Init library formally verifies the S3 Wedderburn idempotent algebra, integer sign-change brackets and the shifted
quadratic derivative identity for z ≥ 9 of z 3 − 14z 2 + 47z − 26, exact rational bound comparisons,
and scalar integer building-block identities (while matrix-level Gershgorin summation, operator
unitarity, and certificate expansion remain analytic and pure-Python verified).

1

Introduction and Attribution

The two-player, two-copy quantum cloning game QCG×2
asks a referee to prepare two copies of
2
a maximally entangled qubit pair, keep reference qubits R1 , R2 , and distribute the partner qubits
between cooperating players Alice and Bob. On a uniformly random challenge x = (x1 , x2 ) ∈ {0, 1}2 ,
each player applies an arbitrary unitary operation (with an unrestricted finite- or infinite-dimensional
shared ancilla in the commuting-operator model) to route the requested
√ systems to the referee, who
accepts if both copies pass Bell projections onto |Φ+ ⟩ = (|00⟩ + |11⟩)/ 2.

1


Prior work and exact attribution. Naig and Fenner [1] formulated QCG×2
2 and established the
initial analytic enclosure
√
√
5 + 17
11 + 65
×2
∗
≈ 0.57019410 ≤ ω (QCG2 ) ≤
≈ 0.59569555
(1)
16
32
(width 0.02550145). Subsequently, Chucheng Xiang [2] achieved two major breakthroughs:
1. An explicit dA = dB = 2 real orthogonal half-integer gate Uexact achieving the algebraic lower
bound
z∗
ω ∗ (QCG×2
)
≥
= 0.57481515620563046789 . . . ,
(2)
2
16
where z ∗ is the largest real root of the irreducible monic cubic p(z) = z 3 − 14z 2 + 47z − 26. Xiang
also proved analytically that Uexact satisfies emergent Bell-projector commutation [E1 , E1′ ] =
[E2 , E2′ ] = [F1 , F1′ ] = [F2 , F2′ ] = 0.
2. A 10-qubit Matrix-Pauli NPA [3] NC-SOS hierarchy reduced by the 16-element group D4 ×
Z2 (28 blocks), yielding exact zero-float rational upper bounds at T2 (≈ 0.5761137369) and
T3_P01_SameCoord (≤ 719528587/1250000000 = 0.5756228696, unshifted 0.5755577296, gap
0.0008077134).
All credit for the problem formulation, the d = 2 strategy Uexact , the cubic p(z), the emergent Bellcommutation observation, and the T2/T3_P01_SameCoord baseline certificates belongs strictly to Naig
and Fenner [1] and Xiang [2]. Our work strictly improves the certified unconditional upper bound,
introduces a sharper pure-integer S3 -reduced block diagonalization, certifies Bell-commuting closure
and quantitative Bell-commutation stability with zero-float exact proofs, and supplies a pure-Init
Lean 4.36.0 formalization of the underlying algebraic and soundness theorems. Throughout, our
upper bounds work inside the gauge-fixed 10-qubit Pauli ∗-algebra model formulated in [2]; we do
not re-derive that reduction from the game definition inside the repository. The unrestricted gap
between z ∗ /16 and our new certified upper bound remains open; we do not claim complete resolution
of ω ∗ (QCG×2
2 ).

2

The 10-Qubit Pauli Algebra and Pure-Integer S3 Reduction

Following [2], gauge-fixing U 00 = I and V 11 = I embeds every commuting-operator strategy for
QCG×2
2 into the unital ∗-algebra U generated by ten Hermitian involutions
(R1 , a1 , a′1 , b1 , b′1 , R2 , a2 , a′2 , b2 , b′2 ),
where each qubit carries a single-qubit Pauli triple (X, Y, Z) and the only non-commuting pairs are
{a1 , a2 } × {a′1 , a′2 } ∪ {(a′1 , a′2 )} and the symmetric Bob pairs {b1 , b2 } × {b′1 , b′2 } ∪ {(b′1 , b′2 )}. Writing
Φ(R, Q) = 14 (I + XR XQ − YR YQ + ZR ZQ ), the game operator is
G=


1
Φ(R1 , a1 )Φ(R2 , a2 ) + Φ(R1 , a′1 )Φ(R2 , b′2 ) + Φ(R1 , b′1 )Φ(R2 , a′2 ) + Φ(R1 , b1 )Φ(R2 , b2 ) ,
4

(3)

a sum of 61 Hermitian Pauli words with identity coefficient 1/16. Let G0 := (O0 × O1 ) ⋊ V4 of order
242 · 4 = 2,304, where Oc ∼
= S4 acts by proper octahedral rotations on coordinate c ∈ {0, 1} (with sign
twist η = (1, 1, −1, 1) on player qubits) and V4 = {id, σcopy , σAB , σcopy σAB } acts via the semidirect
(wreath) swap σcopy : O0 ↔ O1 while σAB commutes with O0 × O1 . Let τconj be the conjugate-linear
∗-automorphism induced by entrywise complex conjugation (Y 7→ −Y , X 7→ X, Z 7→ Z). Because
τconj does not commute with Oc on arbitrary words (for example, under r : (X, Y, Z) 7→ (Y, Z, X),
τconj (r(XR )) = −YR ̸= +YR = r(τconj (XR ))), but normalizes O0 and O1 (conjugating each signed
permutation matrix by diag(1, −1, 1)) and commutes with V4 , the full symmetry group is the semidirect
product G = G0 ⋊ {id, τconj } of order 4,608 (on the charge-(0, 0) subalgebra, where #Xc ≡ #Yc ≡ #Zc
(mod 2) so #Yc mod 2 is preserved by Oc , τconj commutes with G0 ). Since τconj is a conjugate-linear
∗-automorphism (τconj (cw) = c̄(−1)#Y (w) w), the map φτ (a) := φ(τconj (a)) is a genuine complex-linear
2


Table 1: Comparison of D4 × Z2 (28 blocks [2]) versus our pure-integer S3 -reduced (32 blocks) Wedderburn decomposition at identical player bases.
Tier

|WAB |

Vars Max (D4 × Z2 ) Max (S3 ) D4 × Z2 [2]

L2
T2
T3_P01_SameCoord

367
436
799 1,242
1,879 7,499

95
175
407

58
94
224

S3 SCS

0.57748819 0.57748819
0.57610172 0.57610172
0.57555773
n/r

state (φτ (x† x) = φ(τconj (x)† τconj (x)) ≥ 0). Since τconj normalizes G0 (τconj G0 τconj = G0 ), every state
P
φ on U symmetrizes to the genuine G-invariant state φ̄(a) := |G10 | g∈G0 21 (φ(g(a)) + φτ (g(a))), which
agrees with φ on the G-invariant operator G (exact invariance RG (G) = G is verified by our test
suite, where RG denotes sequential Reynolds averaging over G0 followed by a 7→ 12 (a + τconj (a))).
In the real-phased basis b(w) = i#Y (w) mod 2 w, every τconj -invariant moment φ̄(b(w)) is real, and
φ̄(RG (x)) = Re φ̄(x) for all x ∈ U (hence φ̄(x) = φ̄(RG (x)) for every Hermitian x ∈ U).

2.1

Exact Wedderburn Idempotents of S3 = Stab(1,1,1) (O)

The 16-element D4 × Z2 reduction of [2] leaves coordinate-level S3 permutations of (X, Y, Z) unexploited in the charge-(0, 0) and charge-(1, 0) sectors. Let S3 ⊂ O ⊂ SO(3) be the six-element subgroup
stabilizing the diagonal (1, 1, 1) up to sign:
e : (X, Y, Z) 7→ (X, Y, Z),

s12 : (X, Y, Z) 7→ (−Y, −X, −Z),

r : (X, Y, Z) 7→ (Y, Z, X),

s13 : (X, Y, Z) 7→ (−Z, −Y, −X),

r2 : (X, Y, Z) 7→ (Z, X, Y ),

s23 : (X, Y, Z) 7→ (−X, −Z, −Y ).

Every element has determinant +1. In the integral group ring Z[S3 ] we define four scaled projections
(dividing by 6 yields exact self-adjoint rank-1 idempotents):
Pet = e + s12 + s13 + s23 + r + r2 ,

Pes = e − s12 − s13 − s23 + r + r2 ,

Pe2+ = 2e + 2s12 − s13 − s23 − r − r2 ,

Pe2− = 2e − 2s12 + s13 + s23 − r − r2 .

Lemma 1 (Pure-Integer S3 Wedderburn Decomposition). In Z[S3 ]:
1. Pet + Pes + Pe2+ + Pe2− = 6e (completeness);
2. Peα∗ = Peα and Peα2 = 6Peα for all α ∈ {t, s, 2+, 2−} (self-adjoint idempotency);
3. Peα Peβ = 0 for all α ̸= β (mutual orthogonality);
4. Pe2D := Pe2+ + Pe2− is central in Z[S3 ], and W := s13 −s23 satisfies W ∗ = W and W Pe2+ W = 3Pe2−
(isomorphism of the two rank-1 blocks inside the 2D irrep).
All four assertions are machine-checked without any external library in S3Idempotents.lean.
(0)
(1)
Applying S3 × S3 × ⟨σAB ⟩ (order 72, integer coefficients in {0, ±1, ±2, ±4}) to charge sector (0, 0),
(0)
(1)
⟨s23 ⟩ × S3 × ⟨σAB ⟩ (order 24, integer coefficients in {0, ±1, ±2}) to charge sector (1, 0), and retaining
the 10 g16 /g8 blocks on charge sector (1, 1) yields a 32-block reduction (after omitting symmetric
duplicates in (0, 0)) that retains the canonical variable counts of [2]. For sector (1, 1), the element
2 = diag(1, −1, −1) acts as +1 on every word of charge (1, 1) since #Y + #Z is even on each
OX
charge-1 coordinate; our standalone verifier checks both the quotient idempotency relation and the
exact charge of every basis representative in every block.
Table 1 compares canonical variable counts, maximum block sizes, and solver optima against the
values quoted from [2] (entry n/r was not re-solved under S3 ). Maximum block size drops by a factor of
1.64 to 1.86, reducing m3 by 4.39× (L2), 6.45× (T2), and 6.00× (T3_P01_SameCoord). The offline SDP
scripts that proposed dual matrices and produced Tables 1 and 2 are solver diagnostics not bundled
in the verification repository; Theorems 2 and 3 depend solely on the four archived certificates and
verify_zero_float.py.
3


Table 2: Systematic ablation beyond T3_P01_SameCoord [2] in the S3 -reduced 32-block Matrix-Pauli
NC-SOS hierarchy. Here c denotes the symmetrized mean squared Bell commutator φ̄(C) at the SDP
optimum.

3

Tier

|WAB |

L2 (baseline)
T2 (baseline)
T3_P01_SameCoord [2]
T3 + G4_bell
T3 + G1
T3 + G1 + G2
T3 + G1 + C4
T3 + G1 + G4_bell
T3 + G1 + G3
T3 + G1 + G3 + G4_bell
T3 + G1 + G4all

367
799
1,879
2,095
2,095
2,419
2,743
2,311
2,959
3,175
3,175

Vars

Max blk

436
58
1,242
94
7,499 407 (224)
8,925
250
9,651
262
13,196
289
18,175
332
10,940
280
17,528
354
18,554
380
16,418
380

SDP val vs. Xiang cert
0.57748819
0.57610172
0.57555773
0.57549889
0.57548814
0.57546723
0.57546463
0.57541512
0.57533747
0.57527745
0.57523711

+0.001865
+0.000479
−0.000065
−0.000124
−0.000135
−0.000156
−0.000158
−0.000208
−0.000285
−0.000345
−0.000386

c
0.046812
0.042674
n/a
0.039020
0.039273
0.039785
0.039161
0.039936
0.040017
0.038716
0.038758

Degree-3/4 Ablation and New Certified Upper Bound

In the 8-qubit player algebra {a1 , a′1 , b1 , b′1 , a2 , a′2 , b2 , b′2 }, there are exactly 367 canonical reduced
words of degree at most 2 (all present in L2) and 148 canonical degree-3 qubit patterns. Inspecting T3_P01_SameCoord [2] (|WAB | = 1,879) reveals that 92 of the 148 degree-3 patterns are omitted.
We partition all 92 missing patterns into four disjoint, V4 -closed families:
• G1 (8 patterns, 216 words): same-coordinate single-player palindromic triples a1 a′1 a1 , a′1 a1 a′1 ,
a2 a′2 a2 , a′2 a2 a′2 and their Bob counterparts.
• G2 (12 patterns, 324 words): cross-coordinate single-player repeated-qubit triples such as a1 a′2 a1 ,
a′1 a2 a′1 , a′1 a′2 a′1 and symmetries.
• G3 (32 patterns, 864 words): cross-coordinate single-player distinct-qubit triples A3 , B 3 (e.g.
a1 a′1 a2 , a1 a′1 a′2 ).
• G4 (40 patterns, 1,080 words): cross-coordinate mixed triples A2 B, AB 2 . We further isolate
the 8-pattern (216-word) Bell-pair subfamily G4_bell containing {a1 , a′1 }, {a2 , a′2 }, {b1 , b′1 }, or
{b2 , b′2 }.
We also test C4, the V4 -closure of the degree-4 commutator patterns (a1 , a′1 , b1 , b′1 ), (a1 , a′1 , a2 , a′2 ), and
(a1 , a′1 , b2 , b′2 ) (648 words). Table 2 reports the full ablation using our S3 -reduced direct-SCS solver.
Two structural findings emerge. First, targeted degree-4 words (C4, +648 words, −0.000024 over
T3+G1) are far less effective per variable than missing degree-3 cross-coordinate words (G4all, +1,080
words, −0.000251 over T3+G1; G3, +864 words, −0.000151 over T3+G1). Second, every single tested
degree-3 expansion reduces the optimum substantially while keeping c ≈ 0.039 to 0.040, indicating that
higher-level positivity suppresses the non-physical correlations at roughly constant non-commutativity
magnitude.
Theorem 2 (New Certified Unconditional Upper Bound). Over all finite- and infinite-dimensional
commuting-operator quantum strategies (and hence over all unrestricted finite-dimensional tensorproduct strategies),
z∗
143809714199
= 0.5748151562 . . . ≤ ω ∗ (QCG×2
= 0.575238856796,
2 ) ≤
16
250000000000

(4)

strictly improving Xiang’s certified bound 719528587/1250000000 = 0.5756228696 by 0.000384012804
(closing 47.54% of the remaining open gap).
−1 e
Proof. We certify strict positive definiteness of all 32 rational Gram matrices Zb = Zden
Zb of our
T3+G1+G4all dual solution via exact integer Gershgorin-Cholesky decomposition: given an integer

4


e b and denominator db , we verify in exact integer arithmetic that E sc :=
upper-triangular factor R
b
eT R
e b satisfies (E sc )ii > P |(E sc )ij | for every row i. Setting Eb := Z −1 d−2 E sc =
d2b Zeb − Zden R
j̸
=
i
b
b
b
b
den b
eT R
e b , Gershgorin’s circle theorem (equivalently, summing the scalar identity in Lemma 4(1)
Zb − d−2
R
b
b
eT e
Next, exact
over all pairs i < j) implies Eb ≻ 0 and thus Zb = d−2
b Rb Rb + Eb ≻ 0 unconditionally.
P
e
group-algebra verification confirms that each block’s pure-integer operator Pb = g∈Hb cb,g g satisfies
2 for
Peb∗ = Peb and Peb2 = Kb Peb with Kb > 0 (on the exact charge-(1, 1) invariant subspace modulo OX
the 10 c11 blocks, and on the full algebra for all c00 and c10 blocks). Therefore, defining

S :=

mb
32 X
X

(Zb )ij

b=1 i,j=1

X

cb,g b(ub,i )† g b(ub,j ) ,


g∈Hb

every G-invariant state φ̄ satisfies φ̄(RG (S)) = b Kb−1 i,j (Zb )ij φ̄ (Peb b(ub,i ))† (Peb b(ub,j )) ≥ 0 in every ∗-representation of U. Exact integer Pauli expansion and sequential Reynolds averaging over G (order 4,608) produce RG (S)+G = λ0 1+E, where λ0 = 5752364768141/1013 and E contains only nonidentity charge-(0, 0) words. Exact verification confirms Hermiticity Ew† = Ew on every residual word
w. By Hermitian unitary-word SOS absorption (since every Pauli word w satisfies w† w = 1), Rℓ1 1 −
P
E ⪰ 0 for Rℓ1 := w̸=1 (|Re Ew | + |Im Ew |) = 2974977/1250000000000. Hence for every strategy
S with G-symmetrized state φ̄, ω(S) = φ̄(G) ≤ λ0 + Rℓ1 ≤ 143809714199/250000000000. Every
arithmetic step is executed with zero floating-point operations by scripts/verify_zero_float.py
(AST audit (0, 0, 0), identical under python3 and python3 -O).
P

4

P


Exact Zero-Float Bell-Commuting Closure and Stability

Let C := [E1 , E1′ ]† [E1 , E1′ ] ⪰ 0, where E1 = Φ(R1 , a1 ) and E1′ = Φ(R1 , a′1 ). In exact 10-qubit Pauli
expansion, C has denominator 256, identity coefficient 9/128, and 223 nonzero words; C is not itself
G-invariant, and its Reynolds average RG (C) = 41 |[E1 , E1′ ]|2 + |[E2 , E2′ ]|2 + |[F1 , F1′ ]|2 + |[F2 , F2′ ]|2 has
889 nonzero words (41 orbits under G0 , or 40 excluding the identity; 25 orbits, or 24 non-identity, when
each word is also identified with its adjoint). Writing c(S) := φ̄S (C) = φS (RG (C)) ≥ 0, every fully
Bell-commuting strategy satisfying [E1 , E1′ ] = [E2 , E2′ ] = [F1 , F1′ ] = [F2 , F2′ ] = 0 obeys c(S) = 0 (and
more generally c(S) = 0 holds whenever all four commutators annihilate the state vector in the GNS
representation, which is weaker than operator-level equality, so Theorem 3 covers all such strategies).
As proved in [2], this class contains challenge-independent strategies, Naig and Fenner’s strategy, and
Xiang’s d = 2 optimum Uexact (for which [E1 , E1′ ] = 0 is re-verified over Q in verify_zero_float.py).
Theorem 3 (Zero-Float Bell-Commutation Closure and Quantitative Stability). For every finite- or
infinite-dimensional commuting-operator strategy S for QCG×2
2 , writing c(S) := φ̄S (C) ≥ 0, all three
exact rational inequalities hold simultaneously:
574822033791
67135992443
+
c(S),
1000000000000
1000000000
22994572957
207826309
ω(S) ≤
+
c(S),
40000000000 1000000000
68363087
143777232023
ω(S) ≤
+
c(S).
250000000000 1000000000

ω(S) ≤

(5)
(6)
(7)

In particular:
1. Bell-commuting closure: If c(S) = 0, then ω(S) ≤ 0.574822033791 (+6.88 × 10−6 above z ∗ /16).
The uncertified T2 optimum at c = 0 is 0.574815167672 (+1.15 × 10−8 above z ∗ /16).
2. Quantitative non-commutativity floor: Any strategy achieving ω(S) ≥ 0.575072151 must have
c(S) ≥ 0.001; any strategy matching Xiang’s previous certified bound 0.5756228696 must have
c(S) ≥ 0.00751.
Proof. Each inequality (5) to (7) is certified at tier T2 (32 S3 -reduced blocks, max block 94) by an
exact dual certificate with multiplier µ ≥ 0 proving the exact operator identity RG (S)+G −µRG (C) =
5


Table 3: Standalone zero-float certified artifacts verified by scripts/verify_zero_float.py (stdlib
only, AST (0, 0, 0), identical under standard and optimized Python; wall-clock timings are singlethreaded Python 3.12 runs and vary with host load).
Certificate

Tier

µ

λ0

Rℓ1 Certified bound

cert_T2_BellComm.json.gz
T2 67.135992 0.574815644815 6.39 × 10−6 0.574822033791 (43.9 s)
cert_T2_stab_5e4.json.gz
T2 0.207826 0.574862466582 1.86 × 10−6 0.574864323925 (29.6 s)
cert_T2_stab_5e3.json.gz
T2 0.068363 0.575107545142 1.38 × 10−6 0.575108928092 (39.9 s)
cert_T3_G1G4all.json.gz T3+G1+G4all
0 0.575236476814 2.38 × 10−6 0.575238856796 (502 s)

λ0 1 + E with strictly PD Gram matrices Zb , exact Hermiticity of E, and Rℓ1 1 − E ⪰ 0. Applying any
G-invariant state φ̄ and invoking Lemma 4 gives ω(S) ≤ (λ0 + Rℓ1 ) + µ c(S). Verification details are
summarized in Table 3.

5

Formal Verification in Pure-Init Lean 4.36.0

To machine-check the finite group algebra, cubic root isolation, and exact rational comparisons independently of Python, we built a dependency-free Lean 4.36.0 library (lean/, zero Mathlib, zero
sorry, zero Classical.choice, and zero native_decide). It comprises four modules:
• QCG2/S3Idempotents.lean: proves the group axioms, determinant +1 SO(3) action homomorphism, and all four parts of Lemma 1 in Z[S3 ].
• QCG2/CubicRoot.lean: proves integer sign-change inequalities at the endpoints of (0, 1), (4, 5),
and (9, 10) (from which real-root separation follows by the meta-level intermediate value theorem), the shifted quadratic identity p′ (9+a/b) = (3a2 +26ab+38b2 )/b2 and its strict positivity for
all integers a ≥ 0, b > 0 (giving uniqueness and monotonicity for z ≥ 9), non-vanishing of p(r) on
all eight candidates r ∈ {±1, ±2, ±13, ±26} (irreducibility over Q follows by the meta-level rational root theorem), sign-change endpoints for z ∗ ∈ (9197042499290087/1015 , 9197042499290088/
1015 ), and strict rational separations from [1, 2].
• QCG2/GershgorinSOS.lean: proves the scalar integer building-block identities summarized in
Lemma 4 below (it does not formalize matrices, sums, quadratic forms, or operator algebras).
• QCG2/Bounds.lean: certifies exact rational inequalities comparing Theorem 2 against z ∗ /16,
[1], and [2] (both certified and unshifted SDP, plus the > 47% gap reduction), and comparing
Theorem 3 against z ∗ /16 (within +7 × 10−6 ), the threshold 0.575072151 at c = 0.001, and the
floor c > 0.00751 at Xiang’s certified bound (it does not compare Theorem 3 against [1]).
Lemma 4 (Scalar Integer Identities Verified in Lean 4.36.0). For all integer arguments below:
1. Scalar Gershgorin identity: 2exi xj = |e|(xi + sgn(e)xj )2 − |e|x2i − |e|x2j , each term |e|(xi +
sgn(e)xj )2 ≥ 0, and mξ 2 + ρ > 0 whenever m > 0, ξ ̸= 0, and ρ ≥ 0.
2. Scalar absorption inequality: assuming as hypotheses that 2v2 + 2 sgn(a)r ≥ 0 and 2v2 +
2 sgn(−b)s ≥ 0, we have (|a| + |b|)v2 + (ar − bs) ≥ 0.
3. Arithmetic bound corollary: assuming ϕRG (S) + ϕG − µϕC = λ0 + ϕE with ϕRG (S) ≥ 0 and
Rℓ1 − ϕE ≥ 0, we obtain ϕG ≤ (λ0 + Rℓ1 ) + µϕC (with corollaries for ϕC = 0 and µ = 0).
Honest scope calibration. Substantively, Lean 4.36.0 verifies the finite Z[S3 ] idempotent algebra,
cubic sign-change brackets and the shifted derivative identity for z ≥ 9, and exact rational bound
comparisons (audited via AuditAxioms.lean to use only propext and Quot.sound, and fresh-checked
with leanchecker). GershgorinSOS.lean verifies only the scalar integer identities in Lemma 4;
P
the matrix-level Gershgorin quadratic-form summation (Eii > j̸=i |Eij | ⇒ E ≻ 0), Hilbert-space
6


operator unitarity for residual absorption, and the gauge-fixed 10-qubit Pauli model reduction of [2] are
established analytically rather than inside Lean. The large-scale 10-qubit Pauli expansion, sequential
Reynolds averaging (whose surviving-word count is printed as avg_words by verify_zero_float.py),
Hermiticity, and exact integer Gershgorin-Cholesky checks are verified by verify_zero_float.py
(AST (0, 0, 0), identical with -O), cross-checked numerically by verify_numerical.py and pytest.
Finally, closing the remaining unconditional gap between z ∗ /16 and Theorem 2 remains open.

6

Conclusion and Open Problem

By combining a lossless pure-integer S3 Wedderburn reduction of the 10-qubit Matrix-Pauli NCSOS hierarchy with a targeted degree-3/4 ablation, we strictly improve the certified unconditional
upper bound on ω ∗ (QCG×2
2 ) from 719528587/1250000000 = 0.5756228696 [2] down to 0.575238856796,
while reducing the Bell-commuting value unconditionally to within +6.88 × 10−6 of z ∗ /16 via exact
zero-float certification and providing a piecewise-linear stability envelope in the symmetrized mean
squared Bell commutator c(S). Because T2 already forces any strategy above 0.57562287 to maintain
c(S) ≥ 0.00751, whereas every tested degree-3 expansion lowers the SDP upper bound toward z ∗ /16,
proving that an optimal unrestricted strategy may be taken fully Bell-commuting would immediately
narrow QIQCOP [4] op_f92f25883c32f923 to within +6.88 × 10−6 of z ∗ /16 by Theorem 3(1) (and
to within +1.15 × 10−8 at the uncertified T2 SDP level).

References
[1] E. C. Naig and S. A. Fenner, Quantum cloning games with multiple copies, arXiv:2608.00930
[quant-ph], August 2026.
[2] C. Xiang, Tight Zero-Float Rational Bounds and Emergent Bell Commutation for the Unrestricted
Two-Copy Quantum Cloning Game, Zenodo, doi:10.5281/zenodo.25004547, December 2026.
[3] M. Navascués, S. Pironio, and A. Acín, A convergent hierarchy of semidefinite programs characterizing the set of quantum correlations, New Journal of Physics 10 (2008), 073013.
[4] QIQCOP Zoo, Exact two-copy value of the unrestricted two-player quantum cloning game, Problem
op_f92f25883c32f923, https://qiqc-op.com/problem/op_f92f25883c32f923/.

7

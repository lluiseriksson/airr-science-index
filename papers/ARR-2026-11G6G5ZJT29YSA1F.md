# An Exact One-Ancilla Cubic Lower Bound, Temperley-Lieb Sum-of-Squares Upper Bounds, and the Asymptotic Cap-Matrix Barrier in the Two-Player Quantum Cloning Game

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-11G6G5ZJT29YSA1F/](https://airr.science/papers/ARR-2026-11G6G5ZJT29YSA1F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-11G6G5ZJT29YSA1F/ARR-2026-11G6G5ZJT29YSA1F-v1.pdf](https://airr.science/papers/ARR-2026-11G6G5ZJT29YSA1F/ARR-2026-11G6G5ZJT29YSA1F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-11G6G5ZJT29YSA1F` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, polymathc111v2
- **AIRR-RATING-1.4 Screening:** 7.00/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202611g6g5zjt29ysa1f.v1](https://n2t.net/ark:/77985/a1arr202611g6g5zjt29ysa1f.v1)

## How to Cite

> Lluis Eriksson (2026). An Exact One-Ancilla Cubic Lower Bound, Temperley-Lieb Sum-of-Squares Upper Bounds, and the Asymptotic Cap-Matrix Barrier in the Two-Player Quantum Cloning Game. AIRR.SCIENCE, ARR-2026-11G6G5ZJT29YSA1F (v1). https://airr.science/papers/ARR-2026-11G6G5ZJT29YSA1F/

```bibtex
@article{arr_2026_11g6g5zjt29ysa1f,
  author  = {Lluis Eriksson},
  title   = {{An Exact One-Ancilla Cubic Lower Bound, Temperley-Lieb Sum-of-Squares Upper Bounds, and the Asymptotic Cap-Matrix Barrier in the Two-Player Quantum Cloning Game}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-11G6G5ZJT29YSA1F (v1)},
  url     = {https://airr.science/papers/ARR-2026-11G6G5ZJT29YSA1F/},
}
```

## Abstract

We study the two-copy and n-copy parallel repetition values ^*(_2^ n) of the unrestricted two-player quantum cloning game introduced by Colisson Palais, Escol\`a-Farr\`as, and Speelman (TQC 2025) and analyzed by Naig and Fenner (arXiv:2608.00930, 2026), who established (5+ 17)/16 ^*(_2^ 2) (11+ 65)/32 and left the exact two-copy value open (QIQCOP op\_f92f25883c32f923). We prove four unconditional results that shrink the open two-copy interval by more than 78.3% and identify the exact exponential rate of directional cap-matrix upper bounds for all n, and we report numerical evidence for an ancilla-memory effect at n=2: enumerate[leftmargin=2em,itemsep=2pt] Exact 1-Qubit-Ancilla 4-Cycle Strategy and Cubic Lower Bound (Theorem~ thm:cubic-lb): Using a single ancilla qubit per player (d_E=2) and an explicit 3-qubit 4-cycle permutation gate U^01 = V^10, the acceptance operator K = 16 H restricts exactly to a 5-orbit invariant subspace of 22 computational basis states on which K acts as an explicit 5 5 integer matrix with characteristic polynomial y^2(y^3 - 14y^2 + 47y - 26). Its largest root y_ (9.197042, 9.197043) yields \[ ^*(_2^ 2) \; \; y_ 16 \; \; 0.5748151562 \;>\; 5+ 1716 \; \; 0.5701941016, \] and strictly improves the exponential lower bound for every n 2: ^*(_2^ 2k) (y_ /16)^k (0.75816565)^2k. Non-certified numerical alternating optimization at d_E = 1, 2, 3 saturates at 0.5741273 (d_E=1) and y_ /16 (d_E=2, 3); this is numerical evidence (Conjecture~ conj:ancilla), not a proof, that one ancilla qubit is strictly necessary at n=2. 8-Projector Temperley-Lieb Relations and Exact Rational SOS Upper Bound for Finite-Dimensional Strategies (Theorem~ thm:sos-ub): For every finite-dimensional quantum strategy (Eq.~ eq:value), the eight single-qubit Bell projectors \a_1, a_2, b_1, b_2, c_1, c_2, d_1, d_2\ satisfy exact commutation and Temperley-Lieb relations e f e =

## Full Text

AIRR.SCIENCE · ARR-2026-11G6G5ZJT29YSA1F v1 [Mathematics] 19 Dec 2026

An Exact One-Ancilla Cubic Lower Bound, Temperley-Lieb
Sum-of-Squares Upper Bounds, and the Asymptotic Cap-Matrix
Barrier in the Two-Player Quantum Cloning Game
Lluis Eriksson
editor@airr.science

December 18, 2026

Abstract
We study the two-copy and n-copy parallel repetition values ω ∗ (QCG×n
2 ) of the unrestricted
two-player quantum cloning game introduced by Colisson Palais, Escolà-Farràs, and Speelman
(TQC
√ 2025) and analyzed by Naig√and Fenner (arXiv:2608.00930, 2026), who established
(5 + 17)/16 ≤ ω ∗ (QCG×2
2 ) ≤ (11 + 65)/32 and left the exact two-copy value open (QIQCOP
op_f92f25883c32f923). We prove four unconditional results that shrink the open two-copy
interval by more than 78.3% and identify the exact exponential rate of directional cap-matrix
upper bounds for all n, and we report numerical evidence for an ancilla-memory effect at
n = 2:
1. Exact 1-Qubit-Ancilla 4-Cycle Strategy and Cubic Lower Bound (Theorem 2.1):
Using a single ancilla qubit per player (dE = 2) and an explicit 3-qubit 4-cycle permutation
gate U 01 = V 10 , the acceptance operator K = 16H restricts exactly to a 5-orbit invariant
subspace of 22 computational basis states on which K acts as an explicit 5 × 5 integer
matrix with characteristic polynomial y 2 (y 3 − 14y 2 + 47y − 26). Its largest root ymax ∈
(9.197042, 9.197043) yields
√
ymax
5 + 17
×2
∗
ω (QCG2 ) ≥
≈ 0.5748151562 >
≈ 0.5701941016,
16
16
and strictly improves the exponential lower bound for every n ≥ 2: ω ∗ (QCG×2k
) ≥
2
(ymax /16)k ≈ (0.75816565)2k . Non-certified numerical alternating optimization at dE =
1, 2, 3 saturates at 0.5741273 (dE = 1) and ymax /16 (dE = 2, 3); this is numerical evidence
(Conjecture 2.3), not a proof, that one ancilla qubit is strictly necessary at n = 2.
2. 8-Projector Temperley-Lieb Relations and Exact Rational SOS Upper Bound
for Finite-Dimensional Strategies (Theorem 3.2): For every finite-dimensional quantum strategy (Eq. (1)), the eight single-qubit Bell projectors {a1 , a2 , b1 , b2 , c1 , c2 , d1 , d2 }
satisfy exact commutation and Temperley-Lieb relations ef e = 14 e. Via a G4 -blockdiagonalized exact rational LDLT decomposition over Q on the 55-monomial Level-2 basis
(four blocks of sizes 16, 13, 12, 14, all pivots strictly positive), we prove unconditionally
√
11607
11 + 65
×2
∗
ω (QCG2 ) ≤
= 0.58035 <
≈ 0.59569555,
20000
32
eliminating more than 78.3% of the open interval of Naig and Fenner (with numerical
Level-2.5 ADMM reaching 0.578775).
3. Exact Exponential-Rate Barrier of the Directional Cap Matrix Nn (Theorem 4.1): For every n ≥ 1, the directional cap matrix (Nn )x,y = 2− max(tA (x,y),tB (x,y)) of
Naig and Fenner satisfies
cos2n (π/8) + sin2n (π/8)
√
≤ 2−n ∥Nn ∥ < cos2n (π/8)
2 2n + 1

1

(n ≥ 2),


1
proving limn→∞ (2−n ∥Nn ∥)1/n = cos2 (π/8) = 12 + 2√
. Thus directional cap ma2
trices improve on Colisson Palais et al. by at most a polynomial factor (the ratio
2−n ∥Nn ∥/ cos2n (π/8) is at least c n−1/2 , i.e. Ω(n−1/2 ); we do not claim a matching
upper bound) and cannot improve the exponential rate.

4. Algebraic Single-Copy Monogamy SOS and Sharp Negative Red Controls
(Theorem 5.1): We give an exact two-square Temperley-Lieb SOS proof of ω ∗ (QCG2 ) ≤
3/4 and verify sharp negative controls (Naig-Fenner dE = 1 gate, Fredkin controlled-SWAP
attaining only 9/16, and Level-1 NPA triviality).
All algebraic identities, exact rational LDLT certificates, and matrix checks are verified by a
three-layer companion repository: a zero-float verifier over Z and Q (AST=(0,0,0)), an independent dense-matrix pytest suite (19/19 passing), and a pure-Init Lean 4.36.0 development
(31/31 audited theorems strictly within {propext, Quot.sound}). The Lean layer certifies
only scalar integer/natural-number arithmetic facts used in the proofs (polynomial identities,
sign checks, monotonicity, the central-binomial induction); the operator-level Temperley-Lieb
relations and the SOS certificate are checked by the exact rational verifier, not in Lean.

1

Introduction and Problem Statement

In the two-player quantum cloning game QCG2 introduced by Colisson Palais, Escolà-Farràs, and
Speelman [1] in the context of quantum position verification, a referee holds a qubit R and shares
an arbitrary finite-dimensional quantum state ρRAB with two noncommunicating players, Alice
and Bob. The referee samples a uniform bit x ∈ {0, 1}, announces x to both players, and applies
the Bell test |Φ+ ⟩⟨Φ+ |RQx , where Q0 = A and Q1 = B, after Alice and Bob apply local response
channels. For a single copy (n = 1), the optimal winning probability is ω ∗ (QCG2 ) = 3/4 [1,
Theorem 6], achieved without ancillas and with challenge-independent responses.
In n-fold parallel repetition QCG×n
2 , the referee holds n qubits R = R1 · · · Rn , samples a
uniform challenge x ∈ {0, 1}n , announces the full string x to both players, and tests
Πx =

n
O

Q0,j = Aj ,

|Φ+ ⟩⟨Φ+ |Rj Qxj ,j ⊗ Irest ,

Q1,j = Bj ,

j=1
x
x
after Alice and Bob apply challenge-dependent local unitaries UAE
and VBE
on their output qubits
A
B
x
x ,
and arbitrary finite-dimensional private ancilla registers EA , EB . Setting Sx = IR ⊗ UAE
⊗ VBE
A
B
the unrestricted game value is

ω ∗ (QCG×n
2 ) =

X
1
Sx† Πx Sx ∥.
∥
n
2
x
x
{U ,V }
x∈{0,1}n

(1)

sup

2n
Colisson Palais et al. [1, Theorem 8] established (3/4)n ≤ ω ∗ (QCG×n
2 ) ≤ cos (π/8) for every n ≥ 1.
Recently, Naig and Fenner [2] showed that strong parallel√repetition fails at n = 2 by exhibiting
an explicit no-ancilla (dE = 1) strategy achieving (5 + 17)/16 ≈ 0.5701941 > 9/16, proved
that challenge-independent strategies are capped at (3/4)n for
√ all n, and introduced a directional
block-Gram cap matrix Nn yielding ω ∗ (QCG×2
)
≤
(11
+
65)/32 ≈ 0.59569555 < cos4 (π/8).
2
×2
∗
Determining the exact two-copy value ω (QCG2 ) was left open [2, Section 6] and cataloged as
QIQCOP problem op_f92f25883c32f923.

Result / Method
CES (2025) [1]
Naig-Fenner [2]
This work (Certified)
L2.5 ADMM (informal)

Lower Bound

Upper Bound
4

cos √
(π/8) ≈ 0.728553
(11 + 65)/32 ≈ 0.595696
11607/20000 = 0.580350
≈ 0.578775

9/16
√ = 0.562500
(5 + 17)/16 ≈ 0.570194
ymax /16 ≈ 0.574815
ymax /16 ≈ 0.574815

Width

Gap Left

0.166053
0.025501
0.005535
≈ 0.003960

100%
100%
21.7%
≈ 15.5%

Table 1: Progression of unconditional two-copy bounds on ω ∗ (QCG×2
2 ).

2


2

Exact 1-Qubit-Ancilla 4-Cycle Strategy and Cubic Lower Bound

By absorbing U 00 and V 11 into the initial state ρ, we may assume without loss of generality that
U 00 = IAEA and V 11 = IBEB . Notice also that U 11 does not enter Π11 and V 00 does not enter Π00 ,
so a two-copy strategy is completely specified by four local unitaries U 01 , U 10 on A1 A2 EA and
V 01 , V 10 on B1 B2 EB .
Theorem 2.1 (Exact 4-Cycle Ancilla Strategy and Cubic Lower Bound). Take one ancilla qubit
per player (dim EA = dim EB = 2). On three qubits ordered (q1 , q2 , e) with computational basis
|a1 a2 e⟩ (a1 , a2 , e ∈ {0, 1}), define the 3-qubit permutation unitary U 01 as the single 4-cycle on the
even-parity subspace {a2 = e}:
U 01 :

|000⟩ 7→ |100⟩ 7→ |011⟩ 7→ |111⟩ 7→ |000⟩,

and the identity on the four odd-parity states {|001⟩, |010⟩, |101⟩, |110⟩}. Set U 10 = SW12 U 01 SW12 ,
V 01 = U 10 , and V 10 = U 01 , with U 00 = V 11 = I8 . Then:
1. The integer acceptance operator K = 16H = 4(P00 + P01 + P10 + P11 ) ∈ Z256×256 leaves
invariant a 5-dimensional subspace spanned by five disjoint {0, 1}-indicator vectors v1 , . . . , v5
supported on exactly 22 computational basis states (of orbit sizes 2, 8, 4, 4, 4).
2. On span{v1 , . . . , v5 }, the operator K satisfies KV = V C5 with exact integer matrix
4
2


C5 = 1

1
0


8
4
2
2
0

2
1
3
0
2

2
1
0
1
0

0
0


2 ,

0
2


det(yI5 − C5 ) = y 2 y 3 − 14y 2 + 47y − 26 .


(2)

3. Let ymax be the unique root of p(y) = y 3 − 14y 2 + 47y − 26 in (9, 10). Then 9.197042 < ymax <
9.197043, and unconditionally
√
ymax
9197042
5 + 17
9
×2
∗
ω (QCG2 ) ≥
>
= 0.574815125 >
>
.
(3)
16
16000000
16
16
4. For every integer k ≥ 1, tensoring k independent copies of this strategy yields strict exponential
improvement over Naig and Fenner [2]:
√ !k

k
 2k
y
5
+
17
3
max
×2k
∗
ω (QCG2 ) ≥
>
>
,
16
16
4
×(2k+1)
ω (QCG2
)
∗

3
≥
4


ymax
16

k

.

Proof. Since U 01 and U 10 are bijections on {0, 1}3 , all four local operators are unitary permutation
matrices, and K = 4(P00 + P01 + P10 + P11 ) is a real symmetric 256 × 256 integer matrix with
entries in {0, 1, 2, 3, 4} (verified in Certificate C01). Starting from the basis state |00001001⟩ (index
9 in big-endian order R1 R2 A1 A2 EA B1 B2 EB ), the connected component under K has size 22 and
partitions into five exact orbits O1 , . . . , O5 of sizes 2, 8, 4, 4, 4. Direct integer matrix multiplication
verifies KV = V C5 with zero residual.
To compute det(yI5 − C5 ) explicitly, note that Row 1 of C5 equals twice Row 2. Setting
u1 = 2v1 + v2 , u2 = v3 , u3 = v4 , u4 = v5 yields the 4 × 4 quotient matrix
8
4

M4 = 
4
0


1
3
0
2

1
0
1
0

0
2

,
0
2


M4 (1, −4, −4, 4)T = 0.

3


Cofactor expansion along Row 4 of yI4 − M4 gives
det(yI4 − M4 ) = (−2) · 2 (y − 8)(y − 1) − 4


+ (y − 2) (y − 8)(y − 3)(y − 1) − 4(y − 1) − 4(y − 3)


= y(y 3 − 14y 2 + 47y − 26),
and hence det(yI5 − C5 ) √
= y 2 p(y).
To prove ymax > 5 + 17 algebraically without floating-point arithmetic, observe that for any
rationals 9 ≤ x < y, the exact factorization


p(y) − p(x) = (y − x) (x − 9)2 + (x − 9)(y − 9) + (y − 9)2 + 13(x − 9 + y − 9) + 38


> 0

shows p is strictly increasing on [9, ∞), as checked √
(as a scalar polynomial identity) in Lean 4.
Moreover, p(9) = −8 < 0, p(10) = 44 > 0, and in Z[ 17],
√
√
√
√
√
p(5 + 17) = (380 + 92 17) − 14(42 + 10 17) + 47(5 + 17) − 26 = 1 − 17 < 0.
√
√
√
Since 5 + 17 >√9 and p(ymax ) = 0 > 1 − 17 = p(5 + 17), strict monotonicity on [9, ∞)
gives ymax > 5 + 17. Evaluating 1018 p(9197042/106 ) < 0 and 1018 p(9197043/106 ) > 0 isolates
ymax ∈ (9.197042, 9.197043). Finally, tensoring k independent copies of the 2-copy strategy (and
one copy of the 3/4-optimal single-copy strategy for odd n) gives the all-k exponential lower
bounds.
Remark 2.2 (Numerical Evidence for an Ancilla-Memory Effect at n = 2). Independent alternating
polar-decomposition optimization over all local unitaries (a non-certified local search) yields a
numerical maximum of 0.574127264550 at dE = 1 (no ancilla), 0.574815156206 = ymax /16 at
dE = 2 (one ancilla qubit per player), and 0.574815156191 at dE = 3 (no further gain). These
values are numerical evidence only: we do not prove any upper bound on the dE = 1 value below
ymax /16, so no unconditional ancilla separation is claimed. We record the evidence as a conjecture.
Conjecture 2.3 (Ancilla-Memory Separation at n = 2). The optimal two-copy value over noancilla (dE = 1) strategies is strictly smaller than ymax /16; numerically it equals 0.5741272645 . . ..
In contrast, at n = 1 the value ω ∗ (QCG2 ) = 3/4 requires no ancilla.

3

8-Projector Temperley-Lieb Relations and Exact Rational SOS
Upper Bound

To obtain an unconditional, dimension-independent upper bound on ω ∗ (QCG×2
2 ) over arbitrary
finite-dimensional quantum strategies of the form (1) (with ancillas of any finite dimension), we
exploit the joint algebraic structure of all eight single-qubit Bell projectors simultaneously.
For any strategy (U 01 , U 10 , V 01 , V 10 ) with U 00 = V 11 = I, define eight orthogonal projections
on H = R ⊗ A ⊗ EA ⊗ B ⊗ EB :
a1 = |Φ+ ⟩⟨Φ+ |R1 A1 ,

a2 = |Φ+ ⟩⟨Φ+ |R2 A2 ,

b1 = |Φ+ ⟩⟨Φ+ |R1 B1 ,

b2 = |Φ+ ⟩⟨Φ+ |R2 B2 ,

c1 = (U 01 )† a1 U 01 ,

c2 = (U 10 )† a2 U 10 ,

d1 = (V 10 )† b1 V 10 ,

d2 = (V 01 )† b2 V 01 .

Then the four two-copy acceptance projectors factor as commuting products:
P00 = a1 a2 ,

P01 = c1 d2 ,

P10 = d1 c2 ,

P11 = b1 b2 .

Lemma 3.1 (Exact 8-Projector Temperley-Lieb Relations). For every finite-dimensional strategy
(of arbitrary ancilla dimensions dE ), the eight projections G = {a1 , a2 , b1 , b2 , c1 , c2 , d1 , d2 } satisfy
the exact relations RTL :
4


1. Idempotence and self-adjointness: g 2 = g = g † for all g ∈ G.
2. Commutation (10 unordered pairs): [a1 , a2 ] = [b1 , b2 ] = 0, [e1 , f2 ] = 0 for all e1 ∈ {a1 , c1 },
f2 ∈ {b2 , d2 }, and [e2 , f1 ] = 0 for all e2 ∈ {a2 , c2 }, f1 ∈ {b1 , d1 }.
3. Single-qubit Temperley-Lieb monogamy (16 ordered pairs):
1
e,
4

ef e =

1
f
4

f ef =

for every (e, f ) ∈ ({a1 , c1 } × {b1 , d1 }) ∪ ({a2 , c2 } × {b2 , d2 }).
Proof. Commutation holds because operators in each listed pair act on disjoint tensor factors
(R1 A vs. R2 B, R2 A vs. R1 B, or R1 A1 vs. R2 A2 and R1 B1 vs. R2 B2 ). For any pair (e, f ) on R1
with e on R1 A and f on R1 B, conjugating by local unitaries on A and B reduces ef e to the
standard single-qubit Bell-projector identity
|Φ+ ⟩⟨Φ+ |R1 A1 ⊗ IB1 |Φ+ ⟩⟨Φ+ |R1 B1 ⊗ IA1 |Φ+ ⟩⟨Φ+ |R1 A1 ⊗ IB1


=


1
|Φ+ ⟩⟨Φ+ |R1 A1 ⊗ IB1 ,
4

because ⟨Φ+ |R1 A1 |Φ+ ⟩R1 B1 = 12 IB1 →A1 has squared norm 1/4. The identical argument holds on
R2 .
The relations RTL are invariant under the 4-element Klein group G4 = ⟨σ12 , σAB ⟩ generated
by swapping coordinates 1 ↔ 2 and swapping players A ↔ B. Following the noncommutative
moment hierarchy of Navascués, Pironio, and Acín [3], let B2 be the G4 -closed Level-2 monomial
basis consisting of the identity I, all 8 generators, and all 46 distinct canonically ordered degree-2
products (|B2 | = 55). Under RTL and G4 -symmetrization, the 55 × 55 moment matrix Mu,v =
Re⟨ψ, u† vψ⟩ depends on 211 independent symmetry orbits of words plus the constant term I.
Theorem 3.2 (Unconditional Exact Rational Level-2 SOS Upper Bound). There exists an explicit
G4 -invariant symmetric rational matrix ZQ ∈ Q55×55 (constructed from the committed 55 × 55
integer seed certificates/L2_seed_int.json by exact rational affine projection) such that:
1. Under the exact orthogonal G4 -irrep decomposition Q55 = V+,+ ⊕ V+,− ⊕ V−,+ ⊕ V−,− of
dimensions (16, 13, 12, 14), ZQ is strictly block-diagonal and every block admits an exact
rational LDLT factorization over Q with all 55 diagonal pivots strictly positive. Thus ZQ ≻ 0.
2. Modulo the exact C*-relations RTL , the algebraic sum-of-squares identity
11607
1
1 X X
I − (a1 a2 + c1 d2 + d1 c2 + b1 b2 ) =
(ZQ )u,v σ(u)† σ(v) ⪰ 0
20000
4
4 σ∈G u,v∈B
4

(4)

2

holds with zero rational residual on all 211 word orbits.
3. Consequently, for every finite-dimensional quantum strategy of QCG×2
2 (Eq. (1), arbitrary
finite ancilla dimensions),
√
11607
11 + 65
×2
∗
ω (QCG2 ) ≤
= 0.58035 <
≈ 0.59569555.
(5)
20000
32
Combined with Theorem 2.1, the two-copy value is pinned to [0.574815125, 0.58035], eliminating
more than 78.3% of the open interval of Naig and Fenner [2].
Proof. Let ψ be any unit state in any representation of RTL , and let Mu,v = Re⟨ψ, u† vψ⟩ be
its 55 × 55 real symmetric moment matrix. Since M ⪰ 0 and ZQ ≻ 0, we have Tr(ZQ M ) ≥ 0.
Because ZQ is G4 -invariant, Tr(ZQ M ) = Tr(ZQ M ) where M is the G4 -symmetrized moment
P
matrix. Expanding M = F0 + 211
k=1 yk Fk in the disjoint-support word-orbit matrices Fk , the exact
5


rational dual feasibility conditions ⟨Fk , ZQ ⟩ = −ck (k = 1, . . . , 211) and ⟨F0 , ZQ ⟩ = 11607/20000
(verified in Certificate C03 with zero residual) yield
211
X

11607 1
− ⟨ψ, (P00 + P01 + P10 + P11 )ψ⟩.
20000 4
k=1
√
Strict improvement over Naig and Fenner’s cap bound (11 + 65)/32 reduces to the integer
inequality
0 ≤ Tr(ZQ M ) = ⟨F0 , ZQ ⟩ −

ck yk =

(32 · 11607 − 11 · 20000)2 = 1514242 = 22929227776 < 26000000000 = 65 · 200002 ,
which is verified unconditionally in Lean 4.
Remark 3.3 (Scope: Finite-Dimensional Strategies). Theorem 3.2 is stated and proved only for
finite-dimensional strategies as in Eq. (1), where Lemma 3.1 uses tensor-factor locality. The SOS
identity (4) itself holds in any representation of RTL , but we do not define a commuting-operator
formulation of QCG×2
2 here. Extending the bound to such a model would require axiomatizing
Alice’s and Bob’s output qubits as mutually commuting families of 2 × 2 matrix units and proving
that RTL holds there; we leave this open.
Remark 3.4 (Higher-Level Numerical Convergence). Extending B2 by the degree-3 products
{Px g : x ∈ {0, 1}2 , g ∈ G} yields a 79-monomial Level-2.5 basis whose floating-point ADMM dual
objective drops further to 0.578775 (cutting 84.5% of the Naig-Fenner gap). We state Theorem 3.2
strictly at the 100% zero-float rational certified Level-2 value 11607/20000.

4

Exact Asymptotic Barrier of the Directional Cap Matrix Nn

Naig and Fenner [2, Proposition 5.2] introduced the directional cap matrix
(Nn )x,y = 2− max(tA (x,y), tB (x,y)) ,
tA (x, y) = |{j : xj = 0, yj = 1}|,

tB (x, y) = |{j : xj = 1, yj = 0}|,

and proved that 2−n ∥Nn ∥ < cos2n (π/8) for every n ≥ 2, but left open whether Nn improves
1
the exponential rate cos2 (π/8) = 12 + 2√
. We resolve this question negatively with an exact
2
non-asymptotic sandwich. The sandwich shows the ratio 2−n ∥Nn ∥/ cos2n (π/8) is Ω(n−1/2 ), so
any improvement is at most polynomial; we do not prove a matching O(n−1/2 ) upper bound.
Theorem 4.1 (Asymptotic Cap-Matrix Barrier). For every integer n ≥ 1,
⌊n/2⌋

cos2n (π/8) + sin2n (π/8)
1 X
√
≤ n
2 k=0
2 2n + 1

n
2k

2k −3k
2
≤ 2−n ∥Nn ∥ ≤ cos2n (π/8),
k

!

!

(6)

with strict upper inequality for all n ≥ 2. In particular,
1/n

lim 2−n ∥Nn ∥

n→∞

= cos2 (π/8) =

1
1
+ √ ≈ 0.85355339.
2 2 2

n

Proof. Let u = 2−n/2 1 ∈ R2 be the uniform unit vector. By the Rayleigh quotient,
2−n ∥Nn ∥ ≥ 2−n uT Nn u = 2−2n

2− max(tA (x,y),tB (x,y)) .

X
x,y∈{0,1}n

n
Grouping pairs (x, y) by a = tA (x, y) and b = tB (x, y), there are a,b,n−a−b
2n−a−b pairs with given
(a, b). Retaining only the balanced diagonal a = b = k (0 ≤ k ≤ ⌊n/2⌋) gives


⌊n/2⌋

−n

2

1 X
∥Nn ∥ ≥ n
2 k=0
6

n
2k

!

2k −3k
2 .
k
!


2

For every integer k ≥ 0, we claim the sharp central-binomial lower bound (4k + 1) 2k
≥ 16k .
k

2k+2
Indeed, equality holds at k = 0, and the induction step k → k + 1 via (k + 1) k+1 = 2(2k + 1) 2k
k
reduces to the exact polynomial inequality
4(4k + 5)(2k + 1)2 − 16(k + 1)2 (4k + 1) = 4 > 0
(checked in Lean 4 as the scalar
statement
central_binom_sharp_sq). Since 4k + 1 ≤ 2n + 1
√

k / 2n + 1, and therefore
whenever 2k ≤ n, we have 2k
≥
4
k
⌊n/2⌋

1 X
2n k=0

n
2k

!

⌊n/2⌋

X
2k −3k
1
2
≥ n√
k
2 2n + 1 k=0
!

!

n −k
2
=
2k


1
1 n
√
+
2 + 2 2


1
1 n
√
2 − 2 2

√
2 2n + 1

.

Taking n-th roots and combining with 2−n ∥Nn ∥ ≤ cos2n (π/8) [2] yields limn→∞ (2−n ∥Nn ∥)1/n =
cos2 (π/8).

5

Single-Copy SOS, Negative Controls, and Scope Boundary

Theorem 5.1 (Single-Copy Two-Square SOS and Sharp Negative Controls).
1. Exact Single-Copy Two-Square SOS: For any two projections e, f obeying ef e = 14 e and
f ef = 14 f , the operator X = e + f satisfies X(X − 21 )(X − 32 ) = 0 (a special case of the
two-projection structure theory of Halmos [4]), and the exact polynomial identity (for x = 2X,
checked in Lean 4 as the scalar polynomial identity tl_single_copy_sos_identity)
2
3
I−X =
2
3


3
I−X
2

2

+

2
4 3
X I−X
3
2


(mod X X −

1 
3
X− )
2
2

gives a direct two-square SOS proof of ω ∗ (QCG2 ) ≤ 3/4.
2. Negative Red√Control RC1 (Naig-Fenner
dE = 1 gate): The 64 × 64 integer operator KNF
√
attains (5 + 17)/16 (zero Z[ 17] residual in Certificate C04) and is strictly beaten by
Theorem 2.1.
3. Negative Red Control RC2 (Fredkin controlled-SWAP): Replacing our 4-cycle gate by a
standard 3-qubit Fredkin gate yields ω = 9/16 (zero gain over challenge-independent strategies,
verified in Certificate C04 and pytest).
4. Negative Red Control RC3 (Level-1 NPA barrier): The 13-monomial basis {I, g, Px } yields
only the trivial upper bound 1, demonstrating that degree-2 words are strictly required to
activate the Temperley-Lieb monogamy constraints ef e = 14 e.
Honest Scope Boundary. Our theorems unconditionally tighten the two-copy cloning game
value to 0.574815125 < ymax /16 ≤ ω ∗ (QCG×2
2 ) ≤ 11607/20000 = 0.58035, strictly improving both
endpoints of Naig and Fenner [2], establishing a strict all-n exponential lower-bound improvement,
and proving the exact cos2 (π/8) exponential-rate barrier of the directional cap matrix Nn . Three
natural questions remain open: (i) closing the remaining 0.005535 gap at n = 2 (where numerical
saturation at dE = 2, 3 suggests ω ∗ (QCG×2
2 ) = ymax /16 may be exact), (ii) determining whether
higher-order Temperley-Lieb SOS hierarchies yield a strict exponential upper-bound improvement
below cos2 (π/8) as n → ∞, and (iii) proving Conjecture 2.3 via a certified dE = 1 upper bound
below ymax /16.

7


6

Three-Layer Verification Architecture

The results in this paper are backed by a self-contained three-layer companion repository:
• Layer 1 (Zero-Float Exact Rational Engine): scripts/verify_zero_float.py passes
an automated AST audit with AST=(0,0,0) (zero float literals, zero float() calls, zero
floating-point imports) and emits six SHA-256-hashed JSON certificates (C01.json through
C06.json) plus MANIFEST.json.
• Layer 2 (Independent Matrix-Level pytest Suite): tests/test_suite.py runs 19/19
independent dense-matrix and adversarial checks (including random local unitaries for dE ∈
{1, 2}, empirical moment-matrix SOS slack checks, negative controls, and cap-matrix norms
for n = 1, . . . , 8) with pytest -v -W error.
• Layer 3 (Pure-Init Lean 4.36.0 Scalar Arithmetic Certificates): The Lean sources
(main file and axiom audit) in lean/ compile cleanly from a clean state with lake build
and warnings treated as errors ( zero Mathlib, zero sorry, zero native_decide, zero
Classical.choice), auditing 31/31 theorems strictly within {propext, Quot.sound}. Scope:
these theorems are scalar integer/Nat statements (e.g. the cubic p and its monotonicity
factorization, the bracket of ymax , the hand-expanded cofactor polynomial of M4 , the centralbinomial induction, and the 1514242 comparison). Nothing operator-level (the Temperley-Lieb
relations, the matrix C5 itself, or the SOS certificate) is formalized in Lean.

References
[1] L. Colisson Palais, L. Escolà-Farràs, and F. Speelman, A quantum cloning game with
applications to quantum position verification, in TQC 2025, LIPIcs 350, 2:1-2:17 (2025),
doi:10.4230/LIPIcs.TQC.2025.2.
[2] E. C. Naig and S. A. Fenner, Parallel repetition in the two-player quantum cloning game,
arXiv:2608.00930v1 (2026), arXiv:2608.00930.
[3] M. Navascués, S. Pironio, and A. Acín, A convergent hierarchy of semidefinite programs
characterizing the set of quantum correlations, New J. Phys. 10, 073013 (2008).
[4] P. R. Halmos, Two subspaces, Trans. Amer. Math. Soc. 144, 381-389 (1969).

8

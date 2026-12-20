# Exact Global Supremum of the Four-Matrix Zhang-Zhao Operator-Norm Inequality in All Dimensions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0JEZEW1E9Q914RDM/](https://airr.science/papers/ARR-2026-0JEZEW1E9Q914RDM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0JEZEW1E9Q914RDM/ARR-2026-0JEZEW1E9Q914RDM-v1.pdf](https://airr.science/papers/ARR-2026-0JEZEW1E9Q914RDM/ARR-2026-0JEZEW1E9Q914RDM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0JEZEW1E9Q914RDM` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc86
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260jezew1e9q914rdm.v1](https://n2t.net/ark:/77985/a1arr20260jezew1e9q914rdm.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Global Supremum of the Four-Matrix Zhang-Zhao Operator-Norm Inequality in All Dimensions. AIRR.SCIENCE, ARR-2026-0JEZEW1E9Q914RDM (v1). https://airr.science/papers/ARR-2026-0JEZEW1E9Q914RDM/

```bibtex
@article{arr_2026_0jezew1e9q914rdm,
  author  = {Lluis Eriksson},
  title   = {{Exact Global Supremum of the Four-Matrix Zhang-Zhao Operator-Norm Inequality in All Dimensions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0JEZEW1E9Q914RDM (v1)},
  url     = {https://airr.science/papers/ARR-2026-0JEZEW1E9Q914RDM/},
}
```

## Abstract

In 2018, T.~Zhang proposed the four-matrix operator-norm inequality \|A(BC+CB)D + D(BC+CB)A\|_ 164\|A+B+C+D\|_ ^4 for positive semidefinite matrices A, B, C, D as a sufficient route toward the (4,4) Recht-R\'e noncommutative arithmetic-geometric mean conjecture. Recently, J.~Zhao (arXiv:2612.13728) refuted the constant 1/64 using a 2 2 rank-one quadruple attaining (1+ 2)/64, proved (1+ 2)/64 optimal within a four-ray family, and asked whether (1+ 2)/64 remains valid beyond that family. We settle this question completely by determining the exact global supremum over all dimensions d 1 and all nonzero complex positive semidefinite quadruples: align* K_* &:= _d 1\; _A,B,C,D _d()_+ \0\ \|A(BC+CB)D + D(BC+CB)A\|_ \|A+B+C+D\|_ ^4 \\ &:= x_*4\! (x_*^2(1-x_*) + 427) = 3.53581212 64, align* where x_* (4/5, 5/6) is the unique positive root of 108x^3 - 81x^2 - 4 = 0. This exceeds Zhao's constant by a factor of 1.46458 and Zhang's commuting constant 1/64 by 3.53581. The proof uses an exact symmetric decomposition M = 14 (P(R^2-K^2)P + J(K^2-R^2)J) with P = A+D, R = B+C, J = A-D, K = B-C: a self-contained Loewner tangent-line argument yields -M K_* I_d, while the positive eigenvalue satisfies M 911728I_d < K_* I_d via the Bhatia-Kittaneh inequality 4\|PR\|_ \|(P+R)^2\|_. Exact attainment holds already in _3()_+ (and in the strictly positive definite interior _d()_++ in the supremum for every d 3), accompanied by a pure-rational witness in _3()_+ whose operator M is strictly diagonal with -64M_11 > 3534/1000. In dimension d = 2, an explicit rank-one family attains K_2 = 2.60516933 /64 (governed by the cubic 64x^3 - 80x^2 + 17x + 3 = 0), already exceeding Zhao's bound by +7.91%. Finally, we prove strict spectral asymmetry of M across all dimensions: _ (M) = -K_* whereas _ (M) [1/27, 91/1728] (with an exact d = 3 witness attaining +1/27). The parent symmetrized (4,4) Recht-

## Full Text

AIRR.SCIENCE · ARR-2026-0JEZEW1E9Q914RDM v1 [Mathematics] 20 Dec 2026

Exact Global Supremum of the Four-Matrix Zhang-Zhao
Operator-Norm Inequality in All Dimensions
Lluis Eriksson
Independent Researcher, Ostersund, Sweden
editor@airr.science

December 19, 2026

Abstract
In 2018, T. Zhang proposed the four-matrix operator-norm inequality ∥A(BC + CB)D +
1
∥A + B + C + D∥4op for positive semidefinite matrices A, B, C, D as a
D(BC + CB)A∥op ≤ 64
sufficient route toward the (4, 4) Recht-Ré noncommutative arithmetic-geometric mean conjecture. Recently, J. Zhao (arXiv:2612.13728)
refuted
√ the constant 1/64 using a 2 × 2 rank-one
√
quadruple attaining√(1 + 2)/64, proved (1 + 2)/64 optimal within a four-ray family, and
asked whether (1 + 2)/64 remains valid beyond that family. We settle this question completely
by determining the exact global supremum over all dimensions d ≥ 1 and all nonzero complex
positive semidefinite quadruples:
K∗ := sup

sup

d≥1 A,B,C,D∈Md (C)+ \{0}

∥A(BC + CB)D + D(BC + CB)A∥op
∥A + B + C + D∥4op


x∗ 2
4
3.53581212 . . .
=
x∗ (1 − x∗ ) +
=
,
4
27
64
where x∗ ∈ (4/5, 5/6) is the unique positive root of 108x3 − 81x2 − 4 = 0. This exceeds Zhao’s
constant by a factor of 1.46458 . . . and Zhang’s commuting constant 1/64 by 3.53581 . . ..
 The
proof uses an exact symmetric decomposition M = 41 P (R2 − K 2 )P + J(K 2 − R2 )J with
P = A + D, R = B + C, J = A − D, K = B − C: a self-contained Loewner tangent-line
91
argument yields −M ≤ K∗ Id , while the positive eigenvalue satisfies M ≤ 1728
Id < K∗ Id via
2
the Bhatia-Kittaneh inequality 4∥P R∥op ≤ ∥(P + R) ∥op . Exact attainment holds already
in M3 (R)+ (and in the strictly positive definite interior Md (R)++ in the supremum for every
d ≥ 3), accompanied by a pure-rational witness in M3 (Q)+ whose operator M is strictly diagonal
with −64M11 > 3534/1000. In dimension d = 2, an explicit rank-one family attains K2 =
2.60516933 . . . /64 (governed by the cubic 64x3 − 80x2 + 17x + 3 = 0), already exceeding Zhao’s
bound by +7.91%. Finally, we prove strict spectral asymmetry of M across all dimensions:
inf λmin (M ) = −K∗ whereas sup λmax (M ) ∈ [1/27, 91/1728] (with an exact d = 3 witness
attaining +1/27). The parent symmetrized (4, 4) Recht-Ré inequality is strictly satisfied at our
K∗ extremizer (∥W4,4 ∥op < 1/256).

1

Introduction

Let Md (C)+ denote the cone of d × d complex Hermitian positive semidefinite (PSD) matrices,
Md (C)++ its strictly positive definite (PD) interior, and ∥ · ∥op the spectral (operator) norm. For
any quadruple (A, B, C, D) ∈ Md (C)4+ , define the Hermitian operator
M (A, B, C, D) := A(BC + CB)D + D(BC + CB)A,

S(A, B, C, D) := A + B + C + D, (1)

and the homogeneous ratio
R(A, B, C, D) :=

∥M (A, B, C, D)∥op
∥S(A, B, C, D)∥4op
1

(S(A, B, C, D) ̸= 0).

(2)


In 2018, T. Zhang [3] proposed the inequality R(A, B, C, D) ≤ 1/64 as a sufficient blockwise estimate
toward the m = n = 4 case of the Recht-Ré noncommutative arithmetic-geometric mean conjecture
[2], which
Q4 asks for the upper bound on the fully symmetrized product W4,4 4(A, B, C, D) =
1 P
k=1 Aπ(k) (writing (A1 , A2 , A3 , A4 ) = (A, B, C, D)) normalized by ∥S∥op /256. When
π∈S4
24
A, B, C, D commute, M = 4ABCD and the arithmetic-geometric mean inequality gives R ≤ 1/64,
with equality at A = B = C = D = 14 I.
In December 2026, J. Zhao [4] disproved Zhang’s conjecture by exhibiting the 2 × 2 rank-one
quadruple
1
1
1
1
(3)
AZ = |0⟩⟨0|, BZ = |1⟩⟨1|, CZ = |−⟩⟨−|, DZ = |+⟩⟨+|
2
2
2
2
(where |±⟩ = √12 (|0⟩ ± |1⟩)), which satisfies S(AZ , BZ , CZ , DZ ) = I2 and 64 M (AZ , BZ , CZ , DZ ) =
√
√

−2 −1
−1 0 , giving R(AZ , BZ , CZ , DZ ) = (1 + 2)/64 ≈ 2.41421356/64. Zhao proved that (1 + 2)/64
is optimal within the natural four-ray family generated by {|0⟩, |1⟩, |+⟩, |−⟩}, showed that a PD
perturbation persists in M2 (R)++ , and explicitly asked:
√
Is the coefficient (1 + 2)/64 valid beyond the four-ray family?
We answer this question negatively already in dimension d = 2, and go further by computing the
exact global supremum of R over all dimensions d ≥ 1 and all nonzero complex PSD quadruples.

1.1

Main results

For each integer d ≥ 1, set
K∗ (d) :=

sup

R(A, B, C, D),

A,B,C,D∈Md (C)+ \{0}

K∗ := sup K∗ (d).
d≥1

Theorem 1 (Exact global supremum in all dimensions). Let x∗ ∈ (4/5, 5/6) be the unique positive
root of the cubic polynomial
P (x) := 108x3 − 81x2 − 4 = 0
(4)
(so x∗ = 0.806886743713 . . .). Then


x∗ 2
4
3.535812121845 . . .
K∗ =
x∗ (1 − x∗ ) +
=
= 0.055247064404 . . . .
4
27
64

(5)

More precisely:
(a) Universal upper bound. For every d ≥ 1 and every quadruple (A, B, C, D) ∈ Md (C)4+ with
A + B + C + D ≤ Id ,
−K∗ Id ≤ M (A, B, C, D) ≤

91
Id < K∗ Id .
1728

(6)

In particular, K∗ (d) ≤ K∗ for every d ≥ 1.
(b) Exact attainment for d ≥ 3. Setting y∗ = 1/3, r1 = 1 − x∗ , r2 = 2/3, q∗ =
√
s∗ = r1 , the real symmetric quadruple




x ∗ q∗ 0
x∗ −q∗ 0
1
1
A∗ =  q∗ y∗ 0 , D∗ = −q∗ y∗ 0 ,
2
2
0 0 0
0
0 0




r1 0 s∗
r1
0 −s∗
1
1
r2
0 
B∗ =  0 r2 0  , C∗ =  0
2
2
s∗ 0 1
−s∗ 0
1

√

x∗ y∗ , and

(7)

satisfies A∗ , B∗ , C∗ , D∗ ∈ M3 (R)+ (rank A∗ = rank
 D∗ = 1, rank B∗ = rank C∗ = 2), A∗ +
B∗ + C∗ + D∗ = I3 , and λmin M (A∗ , B∗ , C∗ , D∗ ) = −K∗ . Padding by 14 Id−3 (for each of
the four matrices) gives exact attainment in Md (R)+ for every d ≥ 3, and adding δId (with
δ → 0+ ) shows supMd (C)4++ R = K∗ for every d ≥ 3.
2


(c) Pure-rational witness in M3 (Q)+ . Choosing s = 11/25 and q = 10/19 (so r1 = s2 = 121/625,
x = 1 − s2 = 504/625, y = q 2 /x = 15625/45486, r2 = 1 − y = 29861/45486) in (7) produces
rational PSD matrices with A + B + C + D = I3 and strictly diagonal M (A, B, C, D) satisfying
−64 M11 = 3.534483269 . . . >

√
3534
> 1.463 (1 + 2),
1000

achieving more than 99.96% of K∗ and exceeding Zhao’s constant by more than 46.3% (exact
ratio 1.46403 . . .). Shifting all four matrices by δI3 with δ = 1/10000 yields a strictly positive
definite rational quadruple in M3 (Q)++ with 64 R > 352/100.
Theorem 2 (Dimension separation and d = 2 improvement over Zhao). (a) For d = 1 (and for
all commuting quadruples in any dimension), K∗ (1) = 1/64, attained at A = B = C = D =
1/4.
(b) For d = 2, let x2 ∈ (0.8944, 0.8945) be the unique root in (0.8, 0.95) of
Q(x) := 64x3 − 80x2 + 17x + 3 = 0,
and let y2 ∈ (0, 1/2) satisfy x22 − 2x2 y2 + 3y22 − 2y2 = 0 (y2 = 0.26802843 . . .). The explicit
rank-one family in M2 (R)+ with A + D = diag(x, y), B + C = diag(1
− x, 1 − y), and

1
A + B + C + D = I2 satisfies R = 4 x(x − y) x(1 − x) + y(1 − y) for 0 ≤ y ≤ x ≤ 1,
yielding
√
 2.605169335 . . .
1
2605
1+ 2
K∗ (2) ≥ K2 := x2 (x2 − y2 ) x2 (1 − x2 ) + y2 (1 − y2 ) =
>
>
,
4
64
64000
64
strictly exceeding Zhao’s four-ray optimum by +7.91% already in M2 (R)+ .
(c) For every d ≥ 3, K∗ (d) = K∗ = 3.53581212 . . . /64.
Theorem 3 (Spectral asymmetry of M (A, B, C, D)). Define the extreme signed spectral constants


K− := − inf inf λmin M (A, B, C, D) ,
K+ := sup sup λmax M (A, B, C, D) .
d≥1 S≤Id

d≥1 S≤Id

Then K− = K∗ = 3.53581212 . . . /64 exactly, while
1
64/27
91
91/27
1
<
=
≤ K+ ≤
=
.
64
27
64
1728
64

(8)

In particular, K− − K+ > 25/10000, so the extreme eigenvalues of M are strictly asymmetric across
all dimensions. The lower bound K+ ≥ 1/27 is attained exactly in M3 (R)+ with A + B + C + D = I3
and M = diag(1/27, −2/81, 0).
Remark 4 (Relation to Recht-Ré, cited inequality, and open questions). The upper bound on +M
in (6) invokes the Bhatia-Kittaneh matrix arithmetic-geometric mean inequality 4∥P R∥op ≤ ∥(P +
R)2 ∥op for PSD matrices P, R [1]; the lower bound −M ≤ K∗ Id (which gives the exact supremum
K∗ ) is completely self-contained from first principles. Note that Theorem 1 completely resolves the
four-matrix Zhang-Zhao operator-norm problem, whereas the parent (4, 4) Recht-Ré conjecture [2]
concerns the fully symmetrized product W4,4 ; Layer 2 verifies directly that all three eigenvalues of
W4,4 (A∗ , B∗ , C∗ , D∗ ) lie in (−0.00362, −0.00076), so ∥W4,4 ∥op < 1/256 = 0.00390625 holds strictly
(consistent with Recht-Ré). Two secondary refinements remain open: (i) proving analytically that
K∗ (2) = K2 (numerical optimization supports equality, strictly below K∗ ), and (ii) determining
the exact value of K+ ∈ [1/27, 91/1728] (exploratory optimization in d = 4 suggests values near
64λmax (M ) ≈ 2.536 > 64/27; no script in this repository reproduces that exploratory search).

3


Figure 1:  Left: contour plot of the exact 3 × 3 extremizer surface 64 F (x, y) = 16 x x2 (1 − x) +
y(1 − y)2 on [0, 1]2 , showing the unique global peak 64 K∗ ≈ 3.53581 at (x∗ , 1/3). Right: global
upper bound polynomial
16 g(x) from Theorem 1(a) versus the attained slice 64 F (x, 1/3), Zhao’s
√
four-ray bound 1 + 2 ≈ 2.414, and Zhang’s commuting bound 1.

2

Proof of Theorem 1

2.1

Auxiliary Loewner lemmas

Lemma 5 (Contraction square bound). Let X, Y ∈ Md (C) be Hermitian with 0 ≤ X ≤ Id and
−X ≤ Y ≤ X. Then 0 ≤ Y 2 ≤ X.
Proof. Because −X ≤ Y ≤ X, we have ker(X) ⊆ ker(Y ), so Y leaves supp(X) invariant. Let X −1/2
be the Moore-Penrose pseudoinverse of X 1/2 (zero on ker(X)) and define the Hermitian operator
W := X −1/2 Y X −1/2 . Then −Id ≤ W ≤ Id (so W 2 ≤ Id ) and Y = X 1/2 W X 1/2 . Since 0 ≤ X ≤ Id ,
we have ∥X∥op ≤ 1 and hence
0 ≤ Y 2 = X 1/2 W XW X 1/2 ≤ ∥X∥op X 1/2 W 2 X 1/2 ≤ X 1/2 Id X 1/2 = X.
Lemma 6 (Isospectral 4/27 bounds). Let P, R ∈ Md (C)+ satisfy P + R ≤ Id . Then
∥P 1/2 R2 P 1/2 ∥op ≤

4
27

∥P 1/2 R(Id − R)P 1/2 ∥op ≤

and

4
.
27

(9)

4
Consequently, for any Hermitian J satisfying −P ≤ J ≤ P , both JR2 J ≤ 27
P and JR(Id − R)J ≤
4
P
hold
in
the
Loewner
order.
27

Proof. Note that 0 ≤ P ≤ Id − R and 0 ≤ R ≤ Id . For any T ∈ Md (C), the Hermitian operators
T ∗ T and T T ∗ have identical nonzero eigenvalues and hence identical operator norms. Applying this
to T = RP 1/2 gives
∥P 1/2 R2 P 1/2 ∥op = ∥RP R∥op ≤ ∥R(Id − R)R∥op =

max

λ2 (1 − λ) ≤ max r2 (1 − r) =

λ∈spec(R)

r∈[0,1]

4
,
27

using the identity 4−27r2 (1−r) = (3r−2)2 (3r+1) ≥ 0 on [0, 1]. Similarly, setting H := R(Id −R) ≥
0 and applying isospectrality to T = H 1/2 P 1/2 yields
∥P 1/2 R(Id − R)P 1/2 ∥op = ∥H 1/2 P H 1/2 ∥op ≤ ∥H 1/2 (Id − R)H 1/2 ∥op =

max
λ∈spec(R)

λ(1 − λ)2 ≤

4
,
27

since 4 − 27r(1 − r)2 = (3r − 1)2 (4 − 3r) ≥ 0 on [0, 1] (algebraic identity checked over Z in Lean 4
as thm1 max 4 27 identity int). Finally, writing J = P 1/2 V P 1/2 with Hermitian V satisfying
4
Id , so
V 2 ≤ Id as in Lemma 5, for either Q ∈ {R2 , R(Id − R)} we have P 1/2 QP 1/2 ≤ 27
JQJ = P 1/2 V (P 1/2 QP 1/2 )V P 1/2 ≤
4

4 1/2 2 1/2
4
P V P
≤
P.
27
27


2.2

Proof of part (a): universal upper bound

By homogeneity of R, we may rescale so that A + B + C + D ≤ Id . Define
P := A + D,

J := A − D,

R := B + C,

K := B − C.

Then P, R ∈ Md (C)+ , P + R ≤ Id , −P ≤ J ≤ P , and −R ≤ K ≤ R. Direct expansion (integer ring
analogues checked in Lean 4 as thm1 bc cb identity int and thm1 m identity int) yields
BC + CB =

(R + K)(R − K) + (R − K)(R + K)
1
= (R2 − K 2 ),
4
2

and setting S2 := 12 (R2 − K 2 ),
(P + J)S2 (P − J) + (P − J)S2 (P + J)
4

1
1
= (P S2 P − JS2 J) = P (R2 − K 2 )P + J(K 2 − R2 )J .
2
4

M=

(10)

By Lemma 5 applied to (R, K), we have 0 ≤ K 2 ≤ R, and therefore
−R2 ≤ K 2 − R2 ≤ R − R2 = R(Id − R).

(11)

Lower bound −M ≤ K∗ Id (completely self-contained). Applying (11) to −M = 14 P (K 2 −
R2 )P + J(R2 − K 2 )J yields
−M ≤


1
P R(Id − R)P + JR2 J .
4

4
By Lemma 6, JR2 J ≤ 27
P . For the first term, consider the cubic Pc (x) = 108x3 − 81x2 − 4. Since
Pc (4/5) = −0.544 < 0 < Pc (5/6) = 2.25 and Pc′ (x) = 162x(2x − 1) > 0 on (1/2, ∞) (with Pc (x) < 0
on [0, 1/2] because x2 (4x − 3) ≤ 0 on [0, 3/4]), Pc has a unique positive root x∗ ∈ (4/5, 5/6) (exact
bracket 8068/10000 < x∗ < 8069/10000 certified in Lean 4 as thm1 cubic bracket int).
Set µ := 1 − x∗ ∈ (1/6, 1/5). For every r ∈ R, the exact algebraic identity

µ2 + (1 − 2µ)r − r(1 − r) = (r − µ)2 ≥ 0
(Lean 4 integer analogues: thm1 tangent line identity int, thm1 tangent line nonneg int)
gives R(Id − R) ≤ µ2 Id + (1 − 2µ)R. Because 1 − 2µ = 2x∗ − 1 > 0 and R ≤ Id − P , we obtain
R(Id − R) ≤ µ2 Id + (1 − 2µ)(Id − P ) = (1 − µ)2 Id − (1 − 2µ)P = x2∗ Id − (2x∗ − 1)P.
4
Conjugating by the Hermitian matrix P and adding JR2 J ≤ 27
P yields

−M ≤

1
g(P ),
4

g(x) := −(2x∗ − 1)x3 + x2∗ x2 +

4
x.
27

4
Differentiating gives g ′ (x) = −3(2x∗ − 1)x2 + 2x2∗ x + 27
. At x = x∗ ,

27 g ′ (x∗ ) = 27 −3(2x∗ − 1)x2∗ + 2x3∗ + 4 = −(108x3∗ − 81x2∗ − 4) = 0

(polynomial identity checked in Lean 4 as thm1 g prime cubic identity int). Since g ′ is a
quadratic polynomial with strictly negative leading coefficient −3(2x∗ −1) < 0 and g ′ (0) = 4/27 > 0,
we have g ′ (x) > 0 on [0, x∗ ) and g ′ (x) < 0 on (x∗ , 1]. Therefore g attains its unique global maximum
on [0, 1] at x = x∗ , with value
g(x∗ ) = −(2x∗ − 1)x3∗ + x4∗ +

4
4
x∗ = x3∗ (1 − x∗ ) + x∗ = 4K∗ .
27
27

By the spectral theorem on 0 ≤ P ≤ Id , it follows that −M ≤ 14 g(P ) ≤ K∗ Id .
5


91
Upper bound M ≤ 1728
Id < K∗ Id .

M ≤

Applying (11) to (10) gives

1
P R2 P + JR(Id − R)J .
4

4
4
P ≤ 27
Id . For the first term,
By Lemma 6 and P ≤ Id , the second term satisfies JR(Id − R)J ≤ 27
2
the Bhatia-Kittaneh inequality 4∥P R∥op ≤ ∥(P + R) ∥op for positive semidefinite matrices [1] gives
∥P R∥op ≤ 41 ∥P + R∥2op ≤ 14 , and hence

P R2 P = (RP )∗ (RP ) ≤ ∥RP ∥2op Id = ∥P R∥2op Id ≤

1
Id .
16

Combining both bounds yields


1 1
91
4
M ≤
Id =
+
Id < K∗ Id ,
4 16 27
1728
since 91/1728 < 3534/64000 < K∗ . In Lean 4, the strict rational bound 91/1728 < 3534/64000 is
checked as thm1 pos bound lt witness int, and the lower bracket 64K∗ > 35358/10000 is checked
as thm1 k64 lower bracket int. This establishes (6) and hence ∥M ∥op ≤ K∗ .

2.3

Proof of parts (b) and (c): exact attainment and rational witness

√
√
For any x ∈ (0, 1) and y ∈ (0, 1), set r1 = 1−x, r2 = 1−y, q = xy, s = r1 , and define (A, B, C, D)
by (7). Each of A, D is a rank-one PSD matrix (diagonal entries x/2, y/2, 0 and determinant 0 in
the upper 2 × 2 block).
Each of B, C is block-diagonal with positive (2, 2)-entry r2 /2 and rank-one

s
(1, 3)-block 21 ±1
(s, ±1), hence PSD of rank 2. Directly summing gives P = A + D = diag(x, y, 0),
R = B + C = diag(r1 , r2 , 1), and P + R = I3 . Moreover,




0 0 s
0 q 0
K = B − C = 0 0 0 .
J = A − D =  q 0 0 ,
s 0 0
0 0 0
Hence K 2 = diag(r1 , 0, r1 ) and


R2 − K 2 = diag r12 − r1 , r22 , 1 − r1 = diag −x(1 − x), (1 − y)2 , x .
√
Since J swaps coordinates
1 and 2 (scaled by q = xy), we obtain J(K 2 − R2 )J = diag −xy(1 −

y)2 , x2 y(1 − x), 0 and P (R2 − K 2 )P = diag −x3 (1 − x), y 2 (1 − y)2 , 0 . Substituting into (10)
gives the strictly diagonal matrix
 x
 y 2
 
M (A, B, C, D) = diag − x2 (1 − x) + y(1 − y)2 ,
x (1 − x) + y(1 − y)2 , 0 .
(12)
4
4
Evaluating at (x, y) = (x∗ , 1/3) gives y(1 − y)2 = 4/27 and λ1 (M ) = −K∗ exactly. By part (a),
M ≤ K∗ I3 , so ∥M ∥op = K∗ exactly. Padding each of the four matrices by 14 Id−3 preserves A +
B + C + D = Id , positivity, and λmin (M ) = −K∗ for every d ≥ 3 (the padded block contributes
4(1/4)4 = 1/64 < K∗ ). Replacing each matrix X by X + δId (δ > 0) yields strictly PD matrices
with Sδ = (1 + 4δ)Id and R → K∗− as δ → 0+ by continuity.
For part (c), choosing s = 11/25 and q = 10/19 guarantees r1 = s2 = 121/625, x = 1 − s2 =
504/625, y = q 2 /x = 15625/45486 ∈ (0, 1), and r2 = 1 − y = 29861/45486 ∈ (0, 1), so all entries
of A, B, C, D lie in Q and satisfy A + B + C + D = I3 . Layer 1 verifies all seven principal minors
of each matrix in exact rational arithmetic, checks M is diagonal with −64M11 > 3534/1000 (also
kernel-checked over Z in Lean 4 as thm1 rational witness gt 3534 int), and certifies the strictly
PD shift at δ = 1/10000 satisfies 64R ≥ −64Mδ,11 /(1 + 4δ)4 > 352/100.

6


Figure 2: Left: dimension bounds and exact global supremum (d ≥ 3) for 64 ∥M ∥op /∥S∥4op , com√
paring Zhang’s commuting bound (d = 1), Zhao’s four-ray optimum (d = 2, 1 + 2 ≈ 2.414), our
d = 2 rank-one witness (≈ 2.605), our pure-rational M3 (Q)+ witness (≈ 3.534), and K∗ (d ≥ 3,
≈ 3.536). Right: strict spectral asymmetry of M (A, B, C, D) across all d ≥ 1 (Theorem 3); commuting M = 4ABCD ≥ 0 lies in [0, 1], while the interval [64/27, 91/27] remains open for 64K+ .

3

Proofs of Theorems 2 and 3

3.1

Proof of Theorem 2

(a) For d = 1 (or whenever A, B, C, D ≥ 0 commute), M = 4ABCD and S = A + B + C + D.
Applying the scalar AM-GM inequality twice ((a + b)2 − 4ab = (a − b)2 ≥ 0, checked in Lean 4 as
thm2 d1 amgm pair int) yields 16abcd ≤ (a + b)2 (c + d)2 and 16(a + b)2 (c + d)2 ≤ (a + b + c + d)4 , so
1
256abcd ≤ (a+b+c+d)4 and hence 4abcd ≤ 64
(a+b+c+d)4 , with equality at A = B = C = D = 41 I.
(b) In M2 (R)+ , let 0 < y < x < 1 and set t = (x + y)/2, s = 1 − t = (2 − x − y)/2,
√ 
√ 
√

1
x
1
x
1
1−x
√
,
u= √
√ , w± = √
√ , v=√
x+y
y
x+y − y
2s ± 1 − y
T , C = s w w T . Each matrix is rank-one PSD, P =
and A = t uuT , D = t vv T , B = s w+ w+
− −
A + D = diag(x, y), R = B + C = diag(1
−
x,
1
−
y),
and A + B + C + D = I2 . Furthermore,
p
√
J = A − D = xy σx and K = B − C = (1 − x)(1 − y) σx , so K 2 = (1 − x)(1 − y)I2 and


R2 − K 2 = diag (1 − x)(y − x), (1 − y)(x − y) = (x − y) diag −(1 − x), 1 − y .

Substituting into (10) gives the diagonal matrix


x−y
M=
diag −x x(1 − x) + y(1 − y) , y x(1 − x) + y(1 − y) .
4
Since
eigenvalue is M11 , so R = F2 (x, y) := 41 x(x − y) x(1 − x) + y(1 −
 0 < y < x < 1, the dominant
2
y) . Setting ∂y F2 = 0 yields x − 2xy + 3y 2 − 2y = 0, and eliminating y against ∂x F2 = 0 yields
the cubic Q(x) = 64x3 − 80x2 + 17x + 3 = 0 (resultant verified symbolically via sympy.resultant
in Layer 2). The root x2 ∈ (0.8944, 0.8945) (certified in Lean 4 as thm2 d2 cubic bracket int)
with y2 = 0.26802843 . . . yields 64K2 = 2.605169335 . . .. Evaluating
the rational pair (x, y) =
√
(8944/10000, 2680/10000) gives 64F2 (x, y) > 2605/1000 > 1 + 2 (since 16052 = 2576025 >
2000000; Lean 4 thm2 d2 gt zhao int), strictly exceeding Zhao’s bound by +7.91% in dimension
d = 2.
(c) Immediate from Theorem 1(a)-(b).

7


Figure 3: Left: 50-digit convergence of the strictly positive definite shifted extremizer (A∗ +δI3 , B∗ +
δI3 , C∗ + δI3 , D∗ + δI3 ) toward the exact global supremum 64 K∗ ≈ 3.53581 as δ → 0+ (reproduced
by scripts/compute pd curve.py, stored in certs/pd curve.json). Right:√exact d = 2 rank-one
envelope maxy∈(0,x) 64 F2 (x, y) strictly exceeding Zhao’s four-ray bound 1 + 2 by +7.91%.

3.2

Proof of Theorem 3

The exact equality K− = K∗ and the upper bound K+ ≤ 91/1728 follow directly from Theorem 1(a)(b). For the lower bound K+ ≥ 1/27, take the d = 3 quadruple




0 1 0
0 0 0
p
p
P = diag(1, 2/3, 0), R = diag(0, 1/3, 1), J = 2/3 1 0 0 , K = 1/3 0 0 1 ,
0 0 0
0 1 0
with A = (P + J)/2, Dp= (P − J)/2, B = (R + K)/2,pC = (R − K)/2. All four matrices are
rank-1 PSD (1 · 2/3 = ( 2/3)2 for A, D and 1/3 · 1 = ( 1/3)2 for B, C; verified in Layer 2) and
satisfy A + B + C + D = P + R = I3 . Moreover, K 2 = diag(0, 1/3, 1/3), so S2 = 12 (R2 − K 2 ) =
diag(0, −1/9, 1/3). Hence P S2 P = diag(0, −4/81, 0) and −JS2 J = diag(2/27, 0, 0), giving


1
1
2
M = (P S2 P − JS2 J) = diag
, − , 0 .
2
27
81
Thus λmax (M ) = 1/27 exactly, proving (8). Finally, K− − K+ ≥ 3534/64000 − 91/1728 > 25/10000
(checked in Lean 4 as thm3 asymmetry gap int).

4

Verification Layers and Honest Scope Calibration

All computational claims are separated into four independent verification layers with explicit calibration between exact rational arithmetic, arbitrary-precision checks, pure-Init Lean 4 integer certificates, and analytic prose proofs (Table 1).

References
[1] R. Bhatia and F. Kittaneh, Notes on matrix arithmetic-geometric mean inequalities, Linear
Algebra Appl. 308 (2000), no. 1-3, 203-211.
[2] B. Recht and C. Ré, Toward a noncommutative arithmetic-geometric mean inequality: conjectures, case-studies, and consequences, Proc. 25th Annual Conf. on Learning Theory (COLT),
PMLR 23 (2012), 11.1-11.24.

8


Table 1: Exact calibration of the four verification layers.
Layer

Tooling / Artifact

Exact Verified Scope

Layer 1
(Exact)

scripts/verify zero float.py
(AST=(0,0,0), std, -O)

Layer 2
(Tests)

tests/test all.py (pytest -v
-W error, 80-digit mpmath)

Layer 3
(Lean 4)

lean/KM86ZhangZhao.lean
(pure-Init Lean 4.36.0,
warning-as-error, fresh kernel
replay)

Prose Proofs

Sections 2 and 3

Exact Fraction certs: cubic root brackets
for x∗ and x2 to 10−24 ; 64K∗
concave-tangent bracket; pure-rational
M3 (Q)+ witness (7 minors, S = I3 , diagonal
M checking both M11 and M22 ,
−64M11 > 3.534); PD shift (δ = 10−4 ,
64R > 3.52); scalar formula checks for d = 2
(> 2.605) and d = 3 positive
witness (1/27);

−2 −1
Zhao’s 64M = −1
0 .
Layer 1 replay and negative AST checks on
all 9 branches; exact K∗ extremizer
(M11 , M22 , M33 ) and Recht-Ré W4,4
eigenvalue interval (−0.00362, −0.00076); all
intermediate Loewner steps of Theorem 1(a)
on 32 random complex PSD quadruples
(d = 2..5) plus near-extremal d = 3
perturbations; symbolic sympy.resultant
check for Q(x); matrix checks for d = 2,
Zhao, and rank-1 d = 3 positive witnesses;
reproducibility of certs/pd curve.json;
forbidden-token scan incl. main.tex and
Lean files.
17 pure-Init Nat/Int arithmetic theorems
(no Mathlib, matrices, operator norms, or
reals; axioms ⊆ {propext, Quot.sound}, 0
sorry, 0 Classical.choice, 0 native decide):
commuting ring analogues for BC + CB, M ,
tangent line, g ′ , 4 − 27y(1 − y)2 ; cubic
brackets for x∗ , x2 ; exact
cleared-denominator (6254 · 454863 ) witness
> 3534/1000; 64K∗ > 35358/10000;
91/1728 < 3534/64000;
ratio > 1.463; d = 2
√
> 2.605 > 1 + 2; asymmetry gap
> 25/10000.
Full all-dimension proofs of Theorems 1, 2,
and 3 and Lemmas 5 and 6 (invoking [1]
91
only for +M ≤ 1728
Id ).

[3] T. Zhang, A note on the matrix arithmetic-geometric mean inequality, Electron. J. Linear Algebra 34 (2018), 283-287.
[4] J. Zhao, A rank-one counterexample to a four-matrix operator-norm conjecture, preprint
arXiv:2612.13728 (2026).

9


Table 2: Summary of exact benchmark constants for 64 ∥M (A, B, C, D)∥op /∥S(A, B, C, D)∥4op .
Result / Regime

Dimension

Value (64×)

Zhang (2018) commuting [3] d = 1 (all d comm.)
√1.00000000
Zhao (2026) four-ray [4]
d = 2 (rank-1)
1 + 2 ≈ 2.41421356
Theorem 2(b) rank-1
d = 2 (rank-1)
2.60516934
Theorem 1(c) M3 (Q)+
d = 3 (Q-exact)
3.53448327
Theorem 1(b) exact K∗
all d ≥ 3
3.53581212
Theorem 3 +M witness
d = 3 (rank-1)
64/27 ≈ 2.37037037
Theorem 3 +M bound
all d ≥ 1
91/27 ≈ 3.37037037

10

Ratio to Zhao

Status

0.41421×
1.00000×
1.07910×
1.46403×
1.46458×
0.98184×
1.39605×

Exact max
Exact 4-ray max
Proved lower bound
Proved rational witness
Exact global supremum
Proved λmax lower bound
Proved λmax upper bound

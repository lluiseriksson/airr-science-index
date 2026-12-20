# Boundary Hermite-Biehler Positivity, Even-Index lambda_1 >= 4m Obstructions, Repeated-Eigenvalue and Rank-<=2 Dominance for d_(2,2), and Exact All-n Equicorrelated Hook-to-Permanent Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-04C7MDBTPZ86VV0F/](https://airr.science/papers/ARR-2026-04C7MDBTPZ86VV0F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-04C7MDBTPZ86VV0F/ARR-2026-04C7MDBTPZ86VV0F-v2.pdf](https://airr.science/papers/ARR-2026-04C7MDBTPZ86VV0F/ARR-2026-04C7MDBTPZ86VV0F-v2.pdf)
- **AIRR Identifier:** `ARR-2026-04C7MDBTPZ86VV0F` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Immanants, Hermite-Biehler polynomials, Symmetric group characters, Grassmannian Plucker relation, Hook immanants, Permanent asymptotics, Laplace method, Hermitian positive semidefinite matrices
- **AIRR-RATING-1.4 Screening:** 5.43/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202604c7mdbtpz86vv0f.v2](https://n2t.net/ark:/77985/a1arr202604c7mdbtpz86vv0f.v2)

## How to Cite

> Lluis Eriksson (2026). Boundary Hermite-Biehler Positivity, Even-Index lambda_1 >= 4m Obstructions, Repeated-Eigenvalue and Rank-<=2 Dominance for d_(2,2), and Exact All-n Equicorrelated Hook-to-Permanent Bounds. AIRR.SCIENCE, ARR-2026-04C7MDBTPZ86VV0F (v2). https://airr.science/papers/ARR-2026-04C7MDBTPZ86VV0F/

```bibtex
@article{arr_2026_04c7mdbtpz86vv0f,
  author  = {Lluis Eriksson},
  title   = {{Boundary Hermite-Biehler Positivity, Even-Index lambda_1 >= 4m Obstructions, Repeated-Eigenvalue and Rank-<=2 Dominance for d_(2,2), and Exact All-n Equicorrelated Hook-to-Permanent Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-04C7MDBTPZ86VV0F (v2)},
  url     = {https://airr.science/papers/ARR-2026-04C7MDBTPZ86VV0F/},
}
```

## Abstract

Upgrades ARR-2026-04C7MDBTPZ86VV0F v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/OV97HermiteBiehlerPluckerAsymptotics.lean, 36/36 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ov97.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-04C7MDBTPZ86VV0F v2 · arr:version:19686067-4be4-40b2-98f8-e9c9d1bcbeb1 · 8 Dec 2026

Boundary Hermite–Biehler Positivity, Even-Index
λ1 ≥ 4m Obstructions, Repeated-Eigenvalue and
Rank-≤ 2 Dominance for d(2,2), and Exact All-n
Equicorrelated Hook-to-Permanent Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 8, 2026
Abstract
We establish three interlocking structural theorems governing the relative Hermite–Biehler

 Pn−1 (λ)
polynomials Im dλ (In + itY ) det(In − itY ) = k=1 Ck (Y ) t2k+1 and equicorrelated hookimmanant ratios on the cone H+
n of n × n complex Hermitian positive semidefinite matrices.
First (Theorem 2.1), we prove unconditional positivity at both boundary indices k = 1 and
k = n − 1 for every partition λ ⊢ n: the bottom coefficient admits the exact S3 -multiplicity
trace decomposition


(λ)
C1 (Y ) = m(2,1) (λ) tr (Y + D)(Y − D)2 + 2 m(3) (λ) tr D(Y − D)2 ≥ 0
(D := diag(Y )), strictly positive for every non-diagonal Y ∈ H+
̸ (1n ); the top
n and λ =
coefficient obeys the exact Schur-branching identity
(λ)

Cn−1 (Y ) =

n
X


(i) 
det Y [{i}c ] dλ Y0
≥ 0

i=1

for all Y ∈ H++
(extending by continuity to H+
n
n ); and for the second hook Φ2 = d(2,1n−2 ) ,
(Φ2 )
every coefficient Ck (Y ) (1 ≤ k ≤ n − 1) admits an exact manifestly nonnegative spectral
expansion.
Second (Theorem 3.2), we determine the exact threshold for rank-1 even-index obstructions:
for every m ≥ 1, n ≥ 4m, and λ ⊢ n,

(λ)
C2m J4m ⊕ 0n−4m = −(4m)(4m)! m(4m) (λ),
which is strictly negative if and only if λ1 ≥ 4m; in particular, at m = 1 every partition with
λ1 ≥ 4 fails all-k relative Hermite–Biehler positivity (while the λ1 ≤ 3 regime remains open for
n ≥ 5). At n = 4 for λ = (2, 2) (λ1 = 2), we prove the exact complex minor-square splitting
d(2,2) (I4 + itY ) = Φ2 (I4 + itY ) − det(I4 + itY ) + t4 K4 (Y ), observe that K4 (Y + cI4 ) = K4 (Y )
is shift-invariant, and establish a pairwise Lagrange–AM–GM sum-of-squares lemma proving
(Φ )

C2 2 (Y ) ≥ 2 tr(Y ) K4 (Y ),

equivalently

(2,2)

C2

(Φ )

(Y ) ≥ 12 C2 2 (Y ) ≥ 0,

for every Y ∈ H+
4 possessing any repeated eigenvalue (spectrum (α, β, c, c) in any order,
α, β, c ≥ 0), covering in one unified proof all rank-≤ 2 matrices with arbitrary eigenvalues
(α, β) and all full-rank matrices on the spectral discriminant hypersurface, with an explicit
nonnegative excess term showing that equality with K4 (Y ) > 0 forces rank(Y ) = 2 (equivalently c = 0 after taking 0 as the repeated eigenvalue) and is attained across the two-parameter
family Y = α2 J2 ⊕ β2 J2 .
Third (Theorem 4.2), giving a self-contained exterior-power proof of the hook character
generating function on Yn := In − n1 Jn , we derive the exact closed form Φ̄k (Yn )/Φ̄2 (Yn ) =

1


R∞
(k−1)Ik−2 (n) = n(k−1) 0 e−nu (1−u)k−2 du, prove by two-step monotone rational induction
the unconditional all-n ≥ 3 two-sided permanent sandwich
3
2n(n − 1)
per(Yn )
n 1
n 1
− −
=
≤
≤
−
2
8 8(4n − 3)
4n − 3
2
8
Φ̄2 (Yn )
(exact at n = 3 on the left and exact if and only if n = 4 on the right), and establish the full
1
Laplace asymptotic expansion per(Yn )/Φ̄2 (Yn ) = n2 − 18 − 32n
+ O(n−2 ) with explicit uniform
remainder constants on [0, n/2].
All exact Q[i] matrix, spectral, and rational identities are verified by a pure-stdlib zero-float
Python suite (AST=(0,0,0), 3/3 read-only pytest checks, SHA256_16=6014c788a8fa826d),
accompanied by 36 standalone zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.
choice, 0 warnings) formalizing finite S3 /S4 character orthogonality, symbolic 3 × 3 and 4 × 4
Z[i]-Hermitian immanant identities, the pairwise SOS and repeated-eigenvalue dominance
theorems, and the unconditional all-n ≥ 3 two-sided rational permanent sandwich.

1

Introduction and Preliminaries

For an irreducible character χλ of the symmetric group Sn indexed by a partition λ = (λ1 ≥ λ2 ≥
· · · ≥ λℓ ) ⊢ n, the immanant of an n × n complex matrix M = (Mij ) (Littlewood [7]) is
dλ (M ) :=

χλ (σ)

X
σ∈Sn

n
Y

Mi,σ(i) ,

i=1

with normalized counterpart d¯λ (M ) := dλ (M )/χλ (id). By Schur’s classical theorem [11] (see also
+
++
Horn–Johnson [5]), dλ (Y ) ≥ χλ (id) det(Y ) ≥ 0 for every Y ∈ H+
n , where Hn (resp. Hn ) denotes
the cone of n × n complex Hermitian positive semidefinite (resp. positive definite) matrices.
Specializing to hook partitions (k, 1n−k ) (1 ≤ k ≤ n) yields the hook immanants Φk := d(k,1n−k )

and normalized hook immanants Φ̄k := Φk / n−1
k−1 , interpolating between Φ1 = det and Φn = per.
A rich classical literature investigates dominance inequalities among immanants and permanents on H+
n , including Marcus’s permanent analogue of Hadamard’s inequality [9], Lieb’s
permanent-dominance theorem [6], Heyfron’s immanant dominance inequalities [3, 4], Stembridge’s immanant positivity results [13], and Pate’s partition node-diagram inequalities [10]. On
the stability side, Borcea and Brändén [1] developed the multivariate theory of linear operators
preserving Hurwitz and real stability, raising natural questions about the phase behavior of
immanant characteristic polynomials dλ (In + zY ) relative to det(In + zY ) along the imaginary
axis z = it (t ∈ R).
For any Y ∈ H+
n and λ ⊢ n, define the relative Hermite–Biehler polynomial
Hλ (t; Y ) := Im dλ (In + itY ) det(In − itY ) =


n−1
X

(λ)

Ck (Y ) t2k+1 .

(1)

k=1

Only odd powers t2k+1 with 1 ≤ k ≤ n − 1 appear in (1). Indeed, because Y is Hermitian,
M = In + itY satisfies M = (In − itY )T ; since χλ (σ −1 ) = χλ (σ) ∈ R,
dλ (In + itY ) = dλ (In − itY )T


= dλ (In − itY ),

so dλ (In + itY ) det(In − itY ) maps to its complex conjugate under t 7→ −t, making its imaginary
part an odd real polynomial of degree at most 2n − 1. Expanding in z = it gives
dλ (In + zY ) =

n
X

a(λ)
r (Y ) =

r
a(λ)
r (Y ) z ,

r=0

X
S⊆[n]
|S|=r

2

dResSn χ Y [S] ,


Sr

λ

(2)


(λ)

where Y [S] denotes the principal submatrix on index set S and ar (Y ) ∈ R for all r. To verify (2),
Q
P
Q
expand ni=1 (δi,σ(i) + zYi,σ(i) ) = S⊇supp(σ) z |S| i∈S Yi,σ(i) with supp(σ) := {i ∈ [n] : σ(i) ̸= i},
and interchange sums over σ ∈ Sn and S ⊆ [n]: for fixed S of size r, the permutations supported
in S form a subgroup isomorphic to Sr , on which χλ restricts to ResSSnr χλ . In particular,
(λ)

(λ)

a0 (Y ) = χλ (id) and a1 (Y ) = χλ (id) tr(Y ) = χλ (id)e1 (Y ), where er (Y ) := |S|=r det(Y [S])
are the elementary symmetric polynomials in the eigenvalues of Y . Hence the coefficient of t1 in
(λ)
(λ)
Hλ (t; Y ) is a1 − a0 e1 = 0, confirming that (1) begins at t3 (k = 1).
Whenever Hλ (t; Y ) ≥ 0 for all t ≥ 0, we obtain the phase dominance arg dλ (In + itY ) ≥
arg det(In +itY ) on the positive imaginary axis (at points where dλ (In +itY ) ̸= 0). Coefficientwise
(λ)
positivity Ck (Y ) ≥ 0 (1 ≤ k ≤ n − 1) is a strong algebraic certificate of this phase inequality.
(λ)
This paper establishes a self-contained structural picture of Ck (Y ) across partitions and indices,
together with exact all-n bounds for hook immanant ratios on the singular equicorrelated projection
Yn := In − n1 Jn :
P

1. Boundary positivity and Φ2 spectral formula (Section 2, Theorem 2.1): We prove
(λ)
(λ)
that both boundary coefficients C1 (Y ) and Cn−1 (Y ) are nonnegative on H+
n for every
partition λ ⊢ n (via an exact S3 -multiplicity trace identity at k = 1 and a Schur-branching
(Φ )
identity at k = n − 1), and that Ck 2 (Y ) admits an exact manifestly nonnegative spectral
expansion for all 1 ≤ k ≤ n − 1.
2. Even-index obstructions and repeated-eigenvalue d(2,2) dominance (Section 3,
(λ)

Theorem 3.2): We prove that C2m (J4m ⊕ 0n−4m ) = −(4m)(4m)! m(4m) (λ) < 0 whenever
λ1 ≥ 4m, ruling out all-k positivity for every partition with λ1 ≥ 4. Conversely, at
n = 4 for λ = (2, 2) (λ1 = 2), we derive the shift-invariant complex minor-square splitting
d(2,2) (I4 + itY ) = Φ2 (I4 + itY ) − det(I4 + itY ) + t4 K4 (Y ) and prove via a pairwise Lagrange–
(Φ )

(2,2)

AM–GM sum-of-squares lemma that C2 (Y ) ≥ 21 C2 2 (Y ) ≥ 0 for every Y ∈ H+
4 with any
repeated eigenvalue—encompassing all rank-≤ 2 matrices with arbitrary eigenvalues (α, β)
as well as all full-rank matrices on the spectral discriminant hypersurface—with an explicit
nonnegative excess term.
3. Equicorrelated hook ratios and unconditional all-n permanent sandwich (Section 4,
Theorem 4.2): Using a rigorous exterior-power derivation of the hook character generating
function, we compute Φ̄k (Yn )/Φ̄2 (Yn ) = (k − 1)Ik−2 (n) for Yn = In − n1 Jn , prove by two-step
monotone rational induction the unconditional all-n ≥ 3 bounds 2n(n−1)
4n−3 ≤ per(Yn )/Φ̄2 (Yn ) ≤
n
1
2 − 8 (with equality on the right if and only if n = 4), and prove the Laplace expansion
n
1
1
−2
2 − 8 − 32n + O(n ) with explicit uniform remainder constants.

2

Boundary Hermite–Biehler Positivity and Exact Spectral Φ2
Expansion

For n ≥ 3 and λ ⊢ n, let m(3) (λ) := ⟨ResSSn3 χλ , 1S3 ⟩ and m(2,1) (λ) := ⟨ResSSn3 χλ , χ(2,1) ⟩ be the
nonnegative integer multiplicities of the trivial and standard S3 -characters in ResSSn3 χλ . For
(i)
Y ∈ H++
and i ∈ [n], write B (i) := Y [{i}c ] ∈ H++
n
n−1 , let si := det(Y )/ det(B ) > 0 be the Schur
(i)

complement of B (i) in Y , and set Y0
agreeing with Y outside entry (i, i)).

:= Y − si Eii ∈ H+
n (a singular rank-(n − 1) PSD matrix

Theorem 2.1 (Boundary Hermite–Biehler Positivity and Spectral Φ2 Formula). Let Y ∈ H+
n
with diagonal part D := diag(Y ).
(a) Bottom coefficient (k = 1, all n ≥ 3, all λ ⊢ n):
(λ)

C1 (Y ) = m(2,1) (λ) tr (Y + D)(Y − D)2 + 2 m(3) (λ) tr D(Y − D)2


3


≥ 0.

(3)


(λ)

n
Moreover, C1 (Y ) > 0 for every non-diagonal Y ∈ H+
n and every partition λ ̸= (1 ).

(b) Top coefficient (k = n − 1, all n ≥ 2, all λ ⊢ n): For every Y ∈ H++
n ,
(λ)

Cn−1 (Y ) =

n
X

(i) 

det B (i) dλ Y0


≥ 0,

(4)

i=1
(λ)

and by continuity Cn−1 (Y ) ≥ 0 for all Y ∈ H+
n . In particular, for n = 3, every S3 -immanant
(λ)

(λ)

(det, Φ2 , per) satisfies C1 (Y ) ≥ 0 and C2 (Y ) ≥ 0 on H+
3.
(c) All-k spectral formula for Φ2 (n ≥ 2, 1 ≤ k ≤ n − 1): Writing a spectral decomposition
P
Y = U diag(λ1 , . . . , λn )U ∗ with unitary U = (uiα ) and Q1 (α, γ) := ni=1 |uiα |2 |uiγ |2 ≥ 0,
(Φ )

Ck 2 (Y ) =

Q1 (α, γ) (λα − λγ )2 (λα + λγ ) ek−1 {λ2β : β ̸= α, γ} ≥ 0.

X


(5)

1≤α<γ≤n

Proof. Part (a). Expanding dλ (In + itY ) = a0 + ia1 t − a2 t2 − ia3 t3 + O(t4 ) and det(In − itY ) =
1 − ie1 t − e2 t2 + ie3 t3 + O(t4 ), the coefficient of it3 in the product is
(λ)

C1 (Y ) = a0 e3 − a1 e2 + a2 e1 − a3 .

(6)

(λ)

By (2), ar (Y ) for r ∈ {0, 1, 2, 3} is a linear functional of ResSSnr χλ = ResSS3r (ResSSn3 χλ ). De(det)

composing ResSSn3 χλ = m(3) (λ)1S3 + m(2,1) (λ)χ(2,1) + m(13 ) (λ)εS3 and noting that C1 (Y ) = 0
identically removes the εS3 component, so it suffices to evaluate (6) for ψ = χ(2,1) and ψ = 1S3 .
For ψ = χ(2,1) , whose values on S3 conjugacy classes [e, (12), (123)] are [2, 0, −1], (2) gives
P
P
a0 = 2, a1 = 2e1 , a2 = 2 i<j Yii Yjj = 2e2 + 2 i<j |Yij |2 , and
a3 =

2Yii Yjj Ykk − Yij Yjk Yki − Yik Ykj Yji ,

X


i<j<k

while e3 =
into (6),

P

2
2
2
i<j<k Yii Yjj Ykk −Yii |Yjk | −Yjj |Yik | −Ykk |Yij | +Yij Yjk Yki +Yik Ykj Yji . Substituting


n
X

(a2 − 2e2 )e1 + (2e3 − a3 ) = 2

Ykk

X
i<j

k=1

+3

X


|Yij |2 − 2

Yii |Yjk |2 + Yjj |Yik |2 + Ykk |Yij |2

X


i<j<k

Yij Yjk Yki + Yik Ykj Yji .


i<j<k

Every triple with k ∈
/ {i, j} cancels identically between the first two sums, leaving
2

(Yii + Yjj )|Yij |2 +

X

X

i<j

i,j,k distinct

Yij Yjk Yki = 2 tr D(Y − D)2 + tr (Y − D)3


= tr (Y + D)(Y − D)2 ,


since ((Y − D)2 )ii = j̸=i |Yij |2 and 2D + (Y − D) = Y + D.
P
For ψ = 1S3 , with values [1, 1, 1], we have a0 = 1, a1 = e1 , a2 = e2 + 2 i<j |Yij |2 , and
P

a3 =

X

Yii Yjj Ykk + Yii |Yjk |2 + Yjj |Yik |2 + Ykk |Yij |2 + Yij Yjk Yki + Yik Ykj Yji .


i<j<k

All 3-cycles cancel in e3 − a3 , and the same triple cancellation in (a2 − e2 )e1 + (e3 − a3 ) yields
P
2 i<j (Yii + Yjj )|Yij |2 = 2 tr(D(Y − D)2 ). Combining the two components proves the identity
in (3).
4


For nonnegativity, Y ⪰ 0, D ⪰ 0, and O2 := (Y −D)2 ⪰ 0 imply tr(DO2 ) = tr(D1/2 O2 D1/2 ) ≥
0 and tr(Y O2 ) = tr(Y 1/2 O2 Y 1/2 ) ≥ 0. If Y ∈ H+
then Yij ̸= 0 for some
n is non-diagonal,
P
i =
̸ j, whence Yii Yjj ≥ |Yij |2 > 0 forces Yii > 0, while (O2 )ii = k̸=i |Yik |2 ≥ |Yij |2 > 0;
thus tr(DO2 ) ≥ Yii (O2 )ii > 0 and tr((Y + D)O2 ) ≥ tr(DO2 ) > 0. Finally, if λ ̸= (1n ), then
m(2,1) (λ) + 2m(3) (λ) > 0: otherwise ResSSn3 χλ = χλ (id)εS3 gives χλ ((12)) = −χλ (id), forcing the
unitary involution ρλ ((12)) to equal −I; because transpositions form a single conjugacy class
generating Sn , this implies ρλ (σ) = sgn(σ)I for all σ ∈ Sn and hence λ = (1n ), a contradiction.
Part (b). Expanding dλ (In + itY ) det(In − itY ) at top degree 2n − 1 via (2), the coefficient of
t2n−1 is
(λ)

(λ)

n−1
2n−1
(it)n a(λ)
en−1 + (it)n−1 an−1 (−it)n en = i2n−1 (−1)n−1 a(λ)
.
n (−it)
n en−1 − an−1 en t


Because i2n−1 (−1)n−1 = i(−1)n−1 (−1)n−1 = i, we obtain for every Y ∈ H++
n :
(λ)

Cn−1 (Y ) = dλ (Y )

n
X

det B (i) − det(Y )


i=1

=

n
X

det B (i)

n
X

dResSn

Sn−1

i=1


dλ (Y ) − si dResSn

Sn−1 χλ

i=1

B (i)

(i)

B (i)

χλ


,
(i)

where si = det(Y )/ det(B (i) ) > 0. Since Y = Y0 + si Eii differs from Y0
linearity of dλ in entry (i, i) yields
dλ (Y ) − si dResSn

Sn−1

because permutations fixing i contribute si

B (i)

χλ


σ(i)=i χλ (σ)

P

(i) 

= dλ Y0


solely in entry (i, i),

,

j̸=i Yj,σ(j) = si dResSn

Q

Sn−1 χλ

(B (i) ) while

permutations moving i do not involve entry (i, i). Since B (i) ≻ 0 and the Schur complement of
(i)
(i)
(i)
B (i) in Y0 is 0, Y0 ∈ H+
n , so Schur’s theorem [11] gives dλ (Y0 ) ≥ 0, proving (4). Continuity
(λ)
(λ)
+
of the polynomial Cn−1 and density of H++
in H+
n
n extend Cn−1 (Y ) ≥ 0 to all Y ∈ Hn . At n = 3,
(λ)

(λ)

the only indices in (1) are k = 1 and k = 2 = n − 1, so parts (a) and (b) imply C1 , C2
all λ ⊢ 3.

≥ 0 for

Part (c). Since χ(2,1n−2 ) = εSn ⊗ χ(n−1,1) and χ(n−1,1) (σ) = fix(σ) − 1, we have χ(2,1n−2 ) (σ) =
(fix(σ) − 1) sgn(σ). Any n × n matrix M therefore obeys the cofactor identity Φ2 (M ) =
Pn
c
i=1 Mii det(M [{i} ]) − det(M ). Set M := In + itY (t ∈ R), which diagonalizes as M =
U diag(1 + itλ1 , . . . , 1 + itλn )U ∗ . Every factor 1 + itλα is nonzero, so M is invertible with
Q
det(M [{i}c ]) = det(M )(M −1 )ii . Since det(In + itY ) det(In − itY ) = nβ=1 (1 + t2 λ2β ) is real,
multiplying by det(In − itY ) gives
Φ2 (In + itY ) det(In − itY ) =

n
Y

(1 + t2 λ2β )

β=1

Substituting Mii =

n
X


Mii (M −1 )ii − 1 .

i=1

2
−1 ) = P |u |2 (1 + itλ )−1 gives
ii
iγ
γ
α |uiα | (1 + itλα ) and (M
γ

P

n
X

n
X

1 + itλγ
1 + itλα
Mii (M −1 )ii =
Q1 (α, α) +
Q1 (α, γ)
+
1 + itλγ
1 + itλα
α=1
i=1
1≤α<γ≤n
X

The diagonal contribution

P

α Q1 (α, α) − 1 is real, while for each pair α < γ,

1 + itλα
1 + itλγ
+
1 + itλγ
1 + itλα

!

1
1
= t(λα − λγ )
−
1 + t2 λ2γ
1 + t2 λ2α

Im

5

!

=

!

.

t3 (λα − λγ )2 (λα + λγ )
.
(1 + t2 λ2α )(1 + t2 λ2γ )


Multiplying by

2 2
β=1 (1 + t λβ ) cancels the denominator and yields

Qn

HΦ2 (t; Y ) = t3

Q1 (α, γ) (λα − λγ )2 (λα + λγ )

X
1≤α<γ≤n

Y

(1 + t2 λ2β ).

β̸=α,γ

Extracting the coefficient of t2k+1 gives (5), where every summand is nonnegative since Q1 (α, γ) ≥
0 and λα ≥ 0.
Remark 2.2 (Scope of Boundary Positivity). Theorem 2.1(a,b) settles the two boundary indices
k = 1 and k = n − 1 across the full symmetric group Sn . For interior indices 2 ≤ k ≤ n − 2
(n ≥ 4), positivity does not hold universally across partitions: Theorem 3.2(a) below shows that
interior even-index coefficients fail for every partition with λ1 ≥ 4, whereas Theorem 2.1(c) shows
that Φ2 enjoys positivity at all 1 ≤ k ≤ n − 1.

3

Even-Index λ1 ≥ 4m Obstructions and Repeated-Eigenvalue
Dominance for d(2,2)

For r ≤ n, denote by m(r) (λ) := ⟨ResSSnr χλ , 1Sr ⟩ ∈ Z≥0 the multiplicity of the trivial Sr -character
in ResSSnr χλ . For Y ∈ H+
4 , define the complex off-diagonal minor-square invariant


2

2

K4 (Y ) := 2 det Y [{1, 2}, {3, 4}] + det Y [{1, 3}, {2, 4}] + det Y [{1, 4}, {2, 3}]

2


≥ 0. (7)

Notice immediately that each 2 × 2 submatrix appearing in (7) has disjoint row and column index
sets and therefore contains zero diagonal entries of Y ; consequently, K4 is invariant under every
diagonal shift:
K4 (Y + D0 ) = K4 (Y )

for every diagonal matrix D0 ∈ C4×4 .

(8)

We first isolate the key pairwise sum-of-squares lemma on C4 that drives our unified dominance
theorem for d(2,2) .
Lemma 3.1 (Pairwise Lagrange–AM–GM Sum-of-Squares Lemma). Let u, v ∈ C4 be orthonormal
(∥u∥2 = ∥v∥2 = 1, ⟨u, v⟩ = 0), let P := uu∗ + vv ∗ with diagonal entries pi := |ui |2 + |vi |2 ∈ [0, 1],
and let wij := ui vj − uj vi (1 ≤ i < j ≤ 4) be the Plücker coordinates of im(P ) ∈ Gr(2, C4 ).
Then for every complementary partition {i, j} ⊔ {k, l} = {1, 2, 3, 4}, setting S := |ui |2 + |uj |2 ,
T := |vi |2 + |vj |2 , r := |ui vi + uj vj |2 , a := |wij |2 , and b := |wkl |2 :
(i) a = ST − r, b = (1 − S)(1 − T ) − r, and the exact sum-of-squares identity holds:
2

2

(1−S)a+Sb −(4ab)2 = (1−S)a−Sb +4ab S(1−S)(1−2T )2 +16abr(a+b+r) ≥ 0, (9)
whence (1 − S)a + Sb ≥ 4ab.
(ii) Summing over the three complementary partitions yields the vector-level dominance bounds
4
X

|ui |2 (1 − pi ) ≥ 2K4 (P )

and

i=1

4
X

|vi |2 (1 − pi ) ≥ 2K4 (P ).

i=1

Proof. (i) By the two-dimensional complex Lagrange identity,
a = |ui vj − uj vi |2 = (|ui |2 + |uj |2 )(|vi |2 + |vj |2 ) − |ui vi + uj vj |2 = ST − r.

6

(10)


Because ⟨u, v⟩ = 0, we have uk vk +ul vl = −(ui vi +uj vj ), so |uk vk +ul vl |2 = r, while |uk |2 +|ul |2 =
1 − S and |vk |2 + |vl |2 = 1 − T ; thus b = (1 − S)(1 − T ) − r. Using (a + r)(b + r) = S(1 − S)T (1 − T )
and 1 − 4T (1 − T ) = (1 − 2T )2 :
2

(1 − S)a + Sb

2

+ 4ab S(1 − S) − 4ab

2

+ 4ab S(1 − S) 1 − 4T (1 − T )

− (4ab)2 = (1 − S)a − Sb
= (1 − S)a − Sb


+ 16ab (a + r)(b + r) − ab


2

= (1 − S)a − Sb

+ 4ab S(1 − S)(1 − 2T )2 + 16abr(a + b + r) ≥ 0.

Since (1 − S)a + Sb ≥ 0 and 4ab ≥ 0, taking square roots gives (1 − S)a + Sb ≥ 4ab.
(ii) By Cauchy–Binet on P = V V ∗ (V = [u, v]), det P [A, B] = wA wB for all 2-subsets
P
A, B ⊆ [4]. Hence 1≤j<k≤4 |wjk |2 = e2 (P ) = 1, K4 (P ) = 2(|w12 w34 |2 + |w13 w24 |2 + |w14 w23 |2 ),
P
P
and using P 2 = P (so j̸=i |Pij |2 = pi − p2i ) and j̸=i pj = 2 − pi ,
X

|wij |2 =

X

j̸=i

det P [{i, j}] =


j̸=i

X

pi pj − |Pij |2


= pi (2 − pi ) − (pi − p2i ) = pi .

j̸=i

Consequently, 1 − pi = j<k; j,k̸=i |wjk |2 for every i ∈ [4]. Multiplying by |ui |2 , summing over
i = 1, . . . , 4, and grouping by complementary partitions {i, j} ⊔ {k, l} = [4] gives
P

4
X

|ui |2 (1 − pi ) =

i=1

X


(1 − Sij )|wij |2 + Sij |wkl |2


{i,j}⊔{k,l}=[4]

≥ 4 |w12 w34 |2 + |w13 w24 |2 + |w14 w23 |2


= 2K4 (P )

by part (i). Swapping u and v yields the second inequality in (10).
Theorem 3.2 (Even-Index Obstructions and Repeated-Eigenvalue d(2,2) Dominance). The
following hold on the Hermitian positive semidefinite cone:
(a) Exact rank-1 even-index obstruction threshold (λ1 ≥ 4m): For all m ≥ 1, n ≥ 4m,
and λ ⊢ n,

(λ)
(11)
C2m J4m ⊕ 0n−4m = −(4m)(4m)! m(4m) (λ),
where Jr is the r × r all-ones matrix. Moreover, m(4m) (λ) ≥ 1 if and only if λ1 ≥ 4m; hence
(λ)

C2m (J4m ⊕ 0n−4m ) < 0 if and only if λ1 ≥ 4m (and equals 0 otherwise). In particular, at
m = 1, every partition with λ1 ≥ 4 (including per and every hook Φr with r ≥ 4) satisfies
(λ)
C2 (J4 ⊕ 0n−4 ) = −96 m(4) (λ) < 0.
(b) Exact n = 4 complex minor-square splitting for d(2,2) : For every Y ∈ H+
4 and t ∈ R,
d(2,2) (I4 + itY ) = Φ2 (I4 + itY ) − det(I4 + itY ) + t4 K4 (Y ),

(12)

and consequently the three Hermite–Biehler coefficients of d(2,2) are
(2,2)

(Y ) = C1 2 (Y ) ≥ 0,

(2,2)

(Y ) = C2 2 (Y ) − tr(Y )K4 (Y ).

C1
C2

(Φ )

(2,2)

C3

(Φ )

(Y ) = C3 2 (Y ) + e3 (Y )K4 (Y ) ≥ 0,

(Φ )

(13)

(c) Unified repeated-eigenvalue and arbitrary rank-≤ 2 dominance for d(2,2) : Let
Y ∈ H+
4 have at least one repeated eigenvalue, i.e., spectrum (α, β, c, c) in any order with
α, β, c ≥ 0, corresponding orthonormal eigenvectors u, v, ξ, η, and P := uu∗ + vv ∗ . Then
(Φ )

C2 2 (Y ) − 2 tr(Y )K4 (Y ) ≥ 2c2 Q1 (1, 2)(α − β)2 (α + β)
+ 4cK4 (P ) β(α − c)2 (α + c) + α(β − c)2 (β + c) ≥ 0,


7


(14)


and in particular
(2,2)

C2

(Φ )

(Y ) ≥ 12 C2 2 (Y ) ≥ 0.

(15)

Setting c = 0 establishes (15) for every rank-≤ 2 matrix Y ∈ H+
4 with arbitrary eigenvalues
(α, β). Equality in (15) with K4 (Y ) > 0 requires rank(Y ) = 2 (equivalently c = 0 after
taking 0 as the repeated eigenvalue), and is attained across the entire two-parameter family
Y = α2 J2 ⊕ β2 J2 (α, β > 0).
Proof. Part (a). Set r := 4m and Y := Jr ⊕ 0n−r ∈ H+
n , so In + itY = (Ir + itJr ) ⊕ In−r .
Because the lower-right block In−r is diagonal, any permutation moving an index in {r + 1, . . . , n}
contributes 0 to dλ (In + itY ), whence
dλ (In + itY ) = dResSn χ (Ir + itJr ) =
Sr

with top coefficient br = dResSn χ (Jr ) =
Sr

r
X

λ

(it)j bj ,

j=0

Sn
σ∈Sr (ResSr χλ )(σ) = r! m(r) (λ). Because Jr has rank

P

λ

1 and single nonzero eigenvalue r, det(In − itY ) = det(Ir − itJr ) = 1 − irt. In the product, the
coefficient of t4m+1 comes solely from (it)4m b4m · (−i · 4mt) = −i(4m)(4m)! m(4m) (λ)t4m+1 (since
i4m = +1). Taking imaginary parts gives (11). By iterated application of the Young branching
rule (Fulton–Harris [2], Macdonald [8]), ResSSnr χλ contains 1Sr = χ(r) if and only if the Young
diagram of λ can be reduced to the single row (r) by removing n − r boxes one by one, which
holds if and only if (r) ⊆ λ, i.e., λ1 ≥ 4m.
Part (b). Define the S4 class function ψ := χ(2,2) − χ(2,1,1) + χ(14 ) . On the five conjugacy
classes [e, (12), (12)(34), (123), (1234)],
ψ = [2, 0, 2, −1, 0] − [3, −1, −1, 0, 1] + [1, −1, 1, 1, −1] = [0, 0, 4, 0, −2].
Since ψ(σ) = 0 on every permutation with a fixed point, every surviving term in dψ (I4 + itY ) =
P
Q4
4
σ∈S4 ψ(σ) r=1 (δr,σ(r) + itYr,σ(r) ) is a derangement, yielding dψ (I4 + itY ) = (it) dψ (Y ) =
4
t dψ (Y ). Expanding each minor square in (7) using Yji = Yij ,
| det Y [{1, 2}, {3, 4}]|2 = |Y13 |2 |Y24 |2 + |Y14 |2 |Y23 |2 − Y13 Y24 Y41 Y32 − Y14 Y23 Y31 Y42 ,
and summing over the three complementary partitions produces each of the three doubletransposition products twice (weight 2 · 2 = 4) and each of the six 4-cycle products once with a
minus sign (weight −2), proving dψ (Y ) = K4 (Y ) and (12). Multiplying (12) by det(I4 − itY ) =
1 − ie1 t − e2 t2 + ie3 t3 + e4 t4 and taking imaginary parts gives (13).
Part (c). Write Y = αuu∗ +βvv ∗ +c(ξξ ∗ +ηη ∗ ), so Y −cI4 = (α−c)uu∗ +(β −c)vv ∗ has rank at
most 2. By the diagonal-shift invariance (8) and Cauchy–Binet on Y −cI4 = V diag(α−c, β −c)V ∗
(V = [u, v]), for every pair of disjoint 2-subsets A, B ⊆ [4],
det Y [A, B] = det(Y − cI4 )[A, B] = (α − c)(β − c) wA wB ,
and therefore

K4 (Y ) = (α − c)2 (β − c)2 K4 (P ).

(16)

On the other hand, evaluating Theorem 2.1(c) at n = 4, k = 2 for spectrum (α, β, c, c): the
pair (3, 4) vanishes because c − c = 0; the pair (1, 2) contributes 2c2 Q1 (1, 2)(α − β)2 (α + β) ≥ 0;
and since |ui |2 + |vi |2 + |ξi |2 + |ηi |2 = 1 implies |ξi |2 + |ηi |2 = 1 − pi , the pairs (1, 3), (1, 4) and
(2, 3), (2, 4) combine to give the exact identity
(Φ )

C2 2 (Y ) = (α − c)2 (α + c)(β 2 + c2 )

4
X

|ui |2 (1 − pi ) + (β − c)2 (β + c)(α2 + c2 )

i=1

i=1

+ 2c Q1 (1, 2)(α − β) (α + β).
2

4
X

2

8

|vi |2 (1 − pi )


Applying Lemma 3.1(ii) ( i |ui |2 (1−pi ) ≥ 2K4 (P ) and i |vi |2 (1−pi ) ≥ 2K4 (P )) and substituting
the identities β 2 + c2 = (β − c)2 + 2βc and α2 + c2 = (α − c)2 + 2αc yields
(Φ )

P

P

h


i

C2 2 (Y ) ≥ 2K4 (P ) (α − c)2 (α + c) (β − c)2 + 2βc + (β − c)2 (β + c) (α − c)2 + 2αc
+ 2c2 Q1 (1, 2)(α − β)2 (α + β)
= 2(α + β + 2c)(α − c)2 (β − c)2 K4 (P ) + 2c2 Q1 (1, 2)(α − β)2 (α + β)
+ 4cK4 (P ) β(α − c)2 (α + c) + α(β − c)2 (β + c) .


Since tr(Y ) = α + β + 2c, (16) identifies the first term as 2 tr(Y )K4 (Y ), proving (14). Together
(2,2)
(Φ )
(Φ )
with (13), C2 (Y ) = C2 2 (Y ) − tr(Y )K4 (Y ) ≥ 12 C2 2 (Y ) ≥ 0.
(Φ )

For equality, suppose C2 2 (Y ) = 2 tr(Y )K4 (Y ) with K4 (Y ) > 0; then K4 (P ) > 0, α ̸=
c, and β ̸= c. If c > 0, then at least one of α, β is strictly positive (if α = β = 0, then
Y = c(ξξ ∗ + ηη ∗ ) has rank 2, which is the c′ = 0 case after swapping (u, v) ↔ (ξ, η)); hence
β(α − c)2 (α + c) + α(β − c)2 (β + c) > 0, making the right-hand side of (14) strictly positive, a
contradiction. Thus equality with K4 (Y ) > 0 holds only at rank 2. Finally, for Y = α2 J2 ⊕ β2 J2
(α, β > 0), taking u = √12 (1, 1, 0, 0)T and v = √12 (0, 0, 1, 1)T gives pi = 12 for all i, K4 (P ) = 14 ,
(Φ )

K4 (Y ) = 14 α2 β 2 , and C2 2 (Y ) = 12 α2 β 2 (α + β) = 2 tr(Y )K4 (Y ).
Remark 3.3 (Parity Selectivity and Plücker Connection). (i) Replacing r = 4m by r = 4m+2
in Theorem 3.2(a) flips the phase factor to (−i)i4m+2 = +i, giving
(λ)

C2m+1 J4m+2 ⊕ 0n−4m−2


= +(4m + 2)(4m + 2)! m(4m+2) (λ) ≥ 0,

strictly positive if and only if λ1 ≥ 4m + 2 (and 0 otherwise). Thus rank-1 all-ones blocks
obstruct even indices k = 2m selectively while reinforcing odd indices k = 2m + 1. Moreover,
for any m ≥ 2, λ1 ≥ 4m implies λ1 ≥ 4 (so m = 1 captures the full obstructed family
{λ : λ1 ≥ 4} for all-k positivity, while m ≥ 2 shows that the obstruction persists at arbitrarily
high even indices k = 2m).
(ii) Summing the two vector bounds in (10) recovers the Grassmannian projection bound
P
(Φ )
C2 2 (P ) = 4i=1 pi (1 − pi ) ≥ 4K4 (P ), which also follows directly from the Plücker relation
w12 w34 − w13 w24 + w14 w23 = 0 on Gr(2, C4 ) via the triangle quadratic 2xy + 2xz + 2yz −
x2 − y 2 − z 2 = x(y + z − x) + y(x + z − y) + z(x + y − z) ≥ 0 (formalized alongside Lemma 3.1
in our Lean 4 module).
(iii) Theorem 3.2(c) covers every rank-≤ 2 matrix in H+
4 , every rank-3 orthogonal projection
(where α = 0, β = c = 1 gives K4 = 0), and the entire codimension-1 repeated-eigenvalue
hypersurface of H+
4 . Exact Q[i] evaluation on distinct-eigenvalue rank-4 matrices (Section 5)
(Φ2 )
also confirms C2 (Y ) > 2 tr(Y )K4 (Y ); whether (15) holds across all of H+
4 with four distinct
eigenvalues remains Open Problem 6.1.

4

Equicorrelated Hook-Immanant Ratios and Unconditional Alln Permanent Bounds

We now study the singular rank-(n − 1) equicorrelated orthogonal projection Yn := In − n1 Jn ∈
H+
n (n ≥ 3), computing every normalized hook immanant Φ̄k (Yn ) in closed form, proving an
unconditional all-n ≥ 3 two-sided rational sandwich for the permanent-to-Φ̄2 ratio, and establishing
its full Laplace asymptotic expansion with explicit uniform remainder constants.

9


Lemma 4.1 (Exterior-Power Hook Character Generating Function). For every integer n ≥ 1
and every permutation σ ∈ Sn with cycle lengths L ∈ cyc(σ),
(1 + x)

n
X

xk−1 χ(k,1n−k ) (σ) =

k=1

xL + (−1)L+1

Y


(17)

L∈cyc(σ)

as an identity in the polynomial ring Z[x].
Proof. Let V = Cn be the permutation representation of Sn with standard basis e1 , . . . , en , where
P
Pσ ej = eσ(j) . Decompose V = C1 ⊕ W , where 1 := nj=1 ej spans the trivial representation and
P
W := {v ∈ Cn : nj=1 vj = 0} is the (n − 1)-dimensional standard representation S (n−1,1) . By
a standard theorem in symmetric-group representation theory (Fulton–Harris [2], Exercise 4.6;
V
Macdonald [8], Chapter I), for every 0 ≤ j ≤ n − 1 the exterior power j W is irreducible and
V
j
isomorphic to the hook Specht module S (n−j,1 ) , so tr j Pσ |W = χ(n−j,1j ) (σ).
P
Vj
E j
For any linear endomorphism A on a finite-dimensional space E, dim
A) = det(IE +
j=0 u tr(
uA). Applying this to Pσ on V = C1 ⊕ W gives
det(In + uPσ ) = (1 + u) det(IW + uPσ |W ) = (1 + u)

n−1
X

uj χ(n−j,1j ) (σ).

j=0

In the cycle basis of σ, Pσ is a direct sum of L × L cyclic shift matrices CL (L ∈ cyc(σ)), each
satisfying det(IL + uCL ) = 1 − (−u)L = 1 + (−1)L+1 uL . Therefore
(1 + u)

n−1
X

uj χ(n−j,1j ) (σ) =

j=0

1 + (−1)L+1 uL .

Y


L∈cyc(σ)

Substituting u = x−1 , multiplying both sides by xn =
{1, . . . , n} yields (17).

Q

L∈cyc(σ) x

L , and re-indexing k := n − j ∈

Theorem 4.2 (Equicorrelated Hook Ratios, Unconditional All-n Sandwich, and Laplace Asymptotics). For every integer n ≥ 3, let Yn := In − n1 Jn ∈ H+
n.
(a) Exact closed form and Laplace–Gamma integral (2 ≤ k ≤ n): We have det(Yn ) = 0,
Φ̄2 (Yn ) = n1 , and for every 2 ≤ k ≤ n,
k−2
∞
X
Φ̄k (Yn )
(k − 1)!
=
(−1)r
= n(k − 1)
e−nu (1 − u)k−2 du.
r
(k
−
2
−
r)!
n
Φ̄2 (Yn )
0
r=0

Z

(18)

Setting Im (n) := n 0∞ e−nu (1 − u)m du (0 ≤ m ≤ n − 2), we have Φ̄k (Yn )/Φ̄2 (Yn ) =
(k − 1)Ik−2 (n) and the recurrences
R

I0 (n) = 1,

Im (n) = 1 −

m
Im−1 (n),
n

Im (n) = 1 −

m m(m − 1)
+
Im−2 (n).
n
n2

(19)

(b) Unconditional all-n ≥ 3 two-sided rational envelopes and permanent sandwich:
For all n ≥ 3 and 0 ≤ m ≤ n − 2 (with the upper bound valid for n ≥ 4),
n(n + m − 2)
n(3n + 3m − 2)
≤ Im (n) ≤
.
(n + m)(n + m − 2) + m
(n + m)(3n + 3m − 2) + 3m

(20)

In particular, at k = n (m = n − 2), for every integer n ≥ 3:
n 1
3
2n(n − 1)
per(Yn )
n 1
− −
=
≤
≤
− ,
2 8 8(4n − 3)
4n − 3
2 8
Φ̄2 (Yn )

(21)

with equality on the left at n = 3 ( 43 = 43 ), equality on the right if and only if n = 4
4
1
( 15
8 = 2 − 8 ), and strict inequality on the right for every n ̸= 4.
10


(c) Rigorous Laplace asymptotic expansion: As n → ∞,
∞
n 1
per(Yn )
1
e−nu (1 − u)n−2 du =
= n(n − 1)
− −
+ O(n−2 ).
2
8
32n
Φ̄2 (Yn )
0

Z

(22)

296 155
56652
At n = 3, 4, 5, 6, 7, the exact rational values are 34 , 15
8 , 125 , 54 , and 16807 .

Proof. Part (a). On Yn = In − n1 Jn , each fixed point (L = 1) contributes entry 1 − n1 and
character factor x + 1 from Lemma 4.1, while each cycle of length L ≥ 2 contributes entry product
(− n1 )L and factor xL + (−1)L+1 . Define cycle weights w1 := (1 − n1 )(x + 1) = (x + 1) − nx − n1
and wL := (− n1 )L (xL + (−1)L+1 ) = (− nx )L − ( n1 )L for L ≥ 2. By the exponential formula for
permutation cycle indices (Stanley [12], Chapter 5),
(1 + x)

n
X

x

k−1

k=1

∞
X

zL
Φk (Yn ) = n! [z ] exp
wL
L
L=1
n

For |z| < n/ max(1, |x|), summing the logarithmic series gives
xz
z
n ) + ln(1 − n ), whence
n
X

x

k=1

k−1

!

.

zL
L=1 wL L = (x + 1)z − ln(1 +

P∞

n!
1 − z/n
Φk (Yn ) =
[z n ] e(x+1)z
.
1+x
1 + xz/n


1−z/n
n−1 , while in the second term
Writing 1+xz/n
= 1 − (1+x)z/n
1+xz/n , the first term contributes (x + 1)
(1 + x) cancels and gives



−

∞
X
xz j
(x+1)z

n! n−1 
[z
] e
n

−

j=0

n


 = −

n−1
X

(n − 1)!
x
−
(n
−
1
−
j)!
n
j=0


j

(x + 1)n−1−j .

The j = 0 term is −(x + 1)n−1 , cancelling the first term identically and leaving
n
X

xk−1 Φk (Yn ) =

n−1
X

(−1)j−1

j=1

k=1

(n − 1)!
xj (x + 1)n−1−j .
(n − 1 − j)! nj

Extracting [x0 ] confirms det(Yn ) = 0. For 2 ≤ k ≤ n, extracting [xk−1 ] yields
Φk (Yn ) =

k−1
X

(−1)

j=1

j−1

(n − 1)!
n−1−j
j
(n − 1 − j)! n k − 1 − j

!

X
n − 1 k−1
(k − 1)!
.
(−1)j−1
k − 1 j=1
(k − 1 − j)! nj
!

=

(k−1)!
n−1
1 Pk−2
r
r=0 (−1) (k−2−r)! nr , with
k−1 and re-indexing r = j − 1 gives Φ̄k (Yn ) = n
R
Φ̄2 (Yn ) = n1 . Substituting r! = nr+1 0∞ e−nu ur du yields the integral in (18). Integration by parts
on Im (n) gives Im (n) = 1 − m
n Im−1 (n), and iterating once gives the two-step monotone recurrence

Dividing by

in (19).

Part (b). Define the rational lower and upper envelopes
L(m, n) :=

n(n + m − 2)
,
(n + m)(n + m − 2) + m

U (m, n) :=

n(3n + 3m − 2)
,
(n + m)(3n + 3m − 2) + 3m

m(m−1)
and the monotone two-step operator (T2 f )(m) := 1 − m
f (m − 2) (m ≥ 2).
n +
n2

• Lower envelope (n ≥ 3, 0 ≤ m ≤ n − 2): Base cases hold with exact equality: L(0, n) = 1 =
I0 (n) and L(1, n) = n(n−1)
= 1 − n1 = I1 (n). Direct polynomial factorization of the two-step
n2
defect yields
(T2 L)(m) − L(m, n) =

2m(m − 1)(n − m)
> 0
n DL (m, n) DL (m − 2, n)
11

(2 ≤ m ≤ n − 1),


where DL (m, n) := (n + m)(n + m − 2) + m > 0. By strong induction on m using (19) and
monotonicity of T2 , Im (n) ≥ L(m, n) for all 0 ≤ m ≤ n − 2. At m = n − 2, DL (n − 2, n) =
2n
n
1
3
(n − 2)(4n − 3), so L(n − 2, n) = 4n−3
and (n − 1)In−2 (n) ≥ 2n(n−1)
4n−3 = 2 − 8 − 8(4n−3) , exact
at n = 3.
• Upper envelope (n ≥ 4, 0 ≤ m ≤ n − 2): At the base cases, U (0, n) = 1 = I0 (n) and
4
U (1, n) − I1 (n) = n(3n2 +4n+4)
> 0. For 2 ≤ m ≤ n − 2, setting k := n − m − 2 ≥ 0 gives the
exact two-step defect factorization
2m 6k 2 + 3k(m − 2) + 23k + 10
U (m, n) − (T2 U )(m) =
n DU (m, n) DU (m − 2, n)


> 0,

where DU (m, n) := (n+m)(3n+3m−2)+3m > 0. By strong induction on m, Im (n) ≤ U (m, n)
for all n ≥ 4 and 0 ≤ m ≤ n − 2. Evaluating at m = n − 2:
4n − 1
n − 10
− U (n − 2, n) =
> 0
8(n − 1)
8(n − 1)(12n2 − 25n + 10)

for all n ≥ 11.

Thus (n − 1)In−2 (n) < n2 − 18 strictly for every n ≥ 11. Direct exact rational evaluation
4
1
of (19) for 3 ≤ n ≤ 10 verifies equality at n = 4 ( 15
8 = 2 − 8 ) and strict inequality for
n ∈ {3, 5, 6, 7, 8, 9, 10}.
Part (c). Setting t = nu splits In−2 (n) =
[0, n/2], [n/2, n], and [n, ∞).

R ∞ −t
n−2 dt = J (n) + J (n) + J (n) over
1
2
3
0 e (1 − t/n)

• On [n, ∞), substituting t = n(1 + v) (v ≥ 0) yields |J3 (n)| = ne−n 0∞ e−nv v n−2 dv =
(n−2)! −n
e < e−n .
nn−2
R

• On [n/2, n], 0 ≤ 1 − t/n ≤ 1/2 and e−t ≤ e−n/2 yield 0 ≤ J2 (n) ≤ n2 e−n/2 2−(n−2) = O(e−n/2 ).
• On [0, n/2], set u := t/n ∈ [0, 1/2] and write e−t (1 − u)n−2 = e−2t exp(ψn (t)), where
P
j
ψn (t) := (n − 2) ln(1 − u) + nu. Using − ln(1 − u) = ∞
j=1 u /j, define the positive tails
P∞ j
P∞ j
R2 (u) := j=2 u /j and R4 (u) := j=4 u /j. On u ∈ [0, 1/2], geometric-series comparison
gives
u2
≤ u2 ,
2(1 − u)
3
0 ≤ − ln(1 − u) = u + R2 (u) ≤ u.
2
0 ≤ R2 (u) ≤

0 ≤ R4 (u) ≤

u4
u4
≤
,
4(1 − u)
2

Hence ψn (t) = −2 ln(1 − u) − nR2 (u) obeys the explicit uniform bound on [0, n/2]:
|ψn (t)| ≤ 2| ln(1 − u)| + nR2 (u) ≤ 3u + nu2 =

3t + t2
3(1 + t)2
≤
.
n
n

(23)

Expanding ψn (t) = p1n(t) + p2n(t)
+ En (t) with p1 (t) := 2t − 12 t2 , p2 (t) := t2 − 13 t3 , and
2
3

3

4

4

(1+t)
2t
2t
t
En (t) := 3n
, |p1 (t)| ≤ 2(1 + t)2 , and
3 − (n − 2)R4 (u), we have |En (t)| ≤ 3n3 + 2n3 ≤
n3
4

2

|p2 (t)| ≤ (1 + t)3 . For all n ≥ 3, |ψn (t) − p1 (t)/n| ≤ 2(1+t)
and |ψn (t) + p1 (t)/n| ≤ 5(1+t)
,
n
n2
whence
1
p1 (t)2
5(1 + t)6
ψn (t)2 −
≤
.
2
n2
n3
Furthermore, 1 − u ≤ e−u implies exp(ψn (t)) = et (1 − t/n)n (1 − t/n)−2 ≤ (1/2)−2 = 4
uniformly on [0, n/2]. By Taylor’s theorem with integral remainder, |ew − 1 − w − 12 w2 | ≤

12


6
1 max(0,w)
|w|3 ≤ 23 |w|3 ; applying (23) gives 23 |ψn (t)|3 ≤ 18(1+t)
. Combining all three error
6e
n3
terms (1 + 5 + 18 = 24) and noting p2 (t) + 12 p1 (t)2 = 3t2 − 43 t3 + 18 t4 ,

ψn (t)

e

2t − 12 t2 3t2 − 43 t3 + 81 t4
− 1+
+
n
n2

!

≤

24(1 + t)6
n3

uniformly for all n ≥ 3 and t ∈ [0, n/2]. Multiplying by e−2t , integrating
over [0, n/2]
R∞
4
−n
6
(extending the upper
limit to ∞ adds only O(n e ) error, while 0 (1 + t) e−2t dt < ∞),
R ∞ −2t r
and evaluating 0 e t dt = r!/2r+1 yields
Z ∞
0

1
e−2t dt = ,
2

Z ∞
0


1 
3
e−2t 2t − t2 dt = ,
2
8

Z ∞
0


4
11
1 
e−2t 3t2 − t3 + t4 dt = .
3
8
32

3
11
−3 ). Multiplying by n − 1 proves (22)
Combining J1 , J2 , J3 gives In−2 (n) = 12 + 8n
+ 32n
2 + O(n
3
1
1
11
3
1
since 8 − 2 = − 8 and 32 − 8 = − 32 .

Remark 4.3 (Contextual Upper Bound on Global Hook-Excess Constants). Since det(Yn ) = 0
and Φ̄2 (Yn ) = n1 > 0, Theorem 4.2 provides an explicit upper bound on the global infimum constant
Φ̄k (Y )−det(Y )
ck (n) := inf Y ∈H+
: namely ck (n) ≤ (k − 1)Ik−2 (n) for all 2 ≤ k ≤ n, and
n , Φ̄2 (Y )>det(Y ) Φ̄ (Y )−det(Y )
2

in particular cn (n) ≤ n2 − 18 for all n ≥ 3 (while Heyfron’s classical hook-ordering theorem [3]
provides external context that Φ̄k (Y ) ≥ Φ̄k−1 (Y ) ≥ det(Y ) on H+
n , none of the proofs above rely
on it).

5

Formal Lean 4.36.0 Verification and Exact Q[i] Corroboration

Two independent machine-checkable artifact layers accompany this manuscript:
1. Substantive standalone zero-import Lean 4.36.0 formalization
(lean/OV97HermiteBiehlerPluckerAsymptotics.lean): Compiled cleanly under lean
-DwarningAsError=true with zero imports, zero set_option, zero sorryAx, and zero
Classical.choice (data/lean_axioms_audit.txt, 36/36 audited theorems). Beyond
scalar arithmetic, the Lean development formalizes:
• Gaussian integers GInt, exact finite S3 (6 elements) and S4 (24 elements, verified
complete and pairwise distinct in allS4_valid_and_complete), and full S4 character
orthogonality across all 15 irreducible pairs (s4_character_orthogonality).
• Symbolic matrix proofs over GInt: Theorem 2.1(a) for all 3 × 3 Hermitian matrices
(c1_s3_trace_matrix_identity), Theorem 2.1(b) Schur-branching diagonal linearity
for all 4 × 4 matrices and arbitrary S4 class functions (schur_diag_linearity_4x4),
diagonal-shift invariance of K4 (k4_mat_diag_shift_invariant), and Theorem 3.2(b)’s
d(2,2) (Y ) − Φ2 (Y ) + det(Y ) = K4 (Y ) for all 4 × 4 Hermitian matrices
(immanant_s4_k4_matrix_identity).
• Complex 2D Lagrange identity (GInt.lagrange_2d_complex), homogeneous degree-8
SOS pairwise dominance (pairwise_lagrange_sos_identity,
pairwise_lagrange_amgm_bound), the unified repeated-eigenvalue dominance theorem
with explicit excess (repeated_eigenvalue_c2_dominance), arbitrary rank-≤ 2
corollary (rank2_arbitrary_eigenvalues_dominance), Plücker projection dominance,
and λ1 ≥ 4m obstruction strict negativity (obstruction_val_neg).
• Unconditional all-n ≥ 3 inductive proof of the two-sided rational permanent
sandwich (21) (equicorr_all_n_lower_envelope, equicorr_perm_lower_all_n,
equicorr_all_n_upper_envelope, equicorr_perm_upper_all_n) and strict upper
inequality for all n ̸= 4 (equicorr_perm_strict_upper_ne4).
13


2. Pure-stdlib zero-float Q[i] Python suite and side-effect-free pytest
(src/verify_ov97.py, tests/test_ov97.py): Passes a live AST audit (AST=(0,0,0):
zero float/complex literals, zero float()/complex() calls, zero external numeric imports),
writes strict LF artifacts (newline=’\n’), and passes 3/3 read-only pytest -W error
checks asserting byte-exact LF parity against data/ov97_results.json
(SHA256_16=6014c788a8fa826d) and data/lean_axioms_audit.txt.

Table 1: Exact Q[i] outputs in data/ov97_results.json (SHA256_16=6014c788a8fa826d).
Result

Instance

Exact Value

Verification Check

Thm 2.1(a)
Thm 2.1(b)
Thm 3.2(a)
Thm 3.2(a)
Thm 3.2(c)
Thm 3.2(c)

Complex Y4 , λ = (3, 1)
Complex Y4 , λ = (2, 2)
J4 ⊕ 01 , (4, 1) vs. (3, 2)
J8 (m = 2) vs. J6 (odd)
7
J ⊕ 23 J2 (rank 2, α ̸= β)
2 2
Spectra (9, 5, 2, 2), (9, 1, 4, 4),
(2, 1, 7, 7)
Yn , n = 3, 4, 5, 6, 7 (k = n)

C1 = 3922
C3 = 2803072
−96 vs. 0
−322560 vs. +4320
(2,2)
C2
= 2205
2
All ≥ 2 tr K4 + excess

1 · 2102 + 2 · 1 · 910 = 3922
P
(i)
det(B (i) )d(2,2) (Y0 )
i
−96 m(4) (λ)
−8 · 8! vs. +6 · 6!
(2,2)
(Φ )
Equality 2C2
= C2 2
Excess > 0 on all 3 rank-4 cases

4 15 296 155 56652
, ,
,
,
3 8 125 54 16807

All-n sandwich (21) (n ≤ 40 &
Lean)

Thm 4.2(a–c)

Remark 5.1 (Scope Boundary of Lean 4 Formalization). The 36 audited Lean 4.36.0 theorems
formalize the finite-group representation theory of S3 /S4 , the symbolic 3 × 3 and 4 × 4 Z[i]Hermitian immanant identities, the complex Lagrange and pairwise SOS dominance chain, the
(2,2)
repeated-eigenvalue C2
dominance inequality, the obstruction sign theorem, and the complete
all-n ≥ 3 two-sided rational permanent sandwich (21). The continuous matrix-analytic and
real-analytic steps (unitary spectral diagonalization over C, Schur positivity on H+
n , the exteriorV
(n−j,1j ) , and the Laplace integral expansion in Theorem 4.2(c))
power isomorphism j W ∼
S
=
are established by the proofs in Sections 2–4 and corroborated on exact Q[i] instances in
src/verify_ov97.py.

6

Open Problems

Open Problem 6.1 (Distinct-eigenvalue full-cone dominance for d(2,2) ). Theorem 3.2(c) proves
(2,2)

C2

(Φ )

(Y ) ≥ 21 C2 2 (Y ) ≥ 0 for every Y ∈ H+
4 with any repeated eigenvalue (including all rank-≤ 2
(Φ )

matrices). Does C2 2 (Y ) ≥ 2 tr(Y )K4 (Y ) hold on the remaining open stratum of H++
with four
4
strictly distinct eigenvalues λ1 > λ2 > λ3 > λ4 > 0?
Open Problem 6.2 (Characterization of the λ1 ≤ 3 Hermite–Biehler regime). Theorem 3.2(a)
(λ)
proves that every partition with λ1 ≥ 4 has C2 (J4 ⊕ 0n−4 ) < 0. Conversely, for n ≥ 5, does
every partition λ ⊢ n with λ1 ≤ 3 (such as two-column partitions (2j , 1n−2j ) and the third hook
(λ)
(3, 1n−3 )) satisfy Ck (Y ) ≥ 0 for all 1 ≤ k ≤ n − 1 and all Y ∈ H+
n , or do higher-rank obstructions
arise?
Open Problem 6.3 (Global extremality of Yn = In − n1 Jn for higher hooks k ≥ 4). Theorem 4.2
determines Φ̄k (Yn )/Φ̄2 (Yn ) = (k − 1)Ik−2 (n) in closed form and establishes the unconditional
two-sided permanent sandwich (21). For 4 ≤ k ≤ n, does the equicorrelated ratio (k − 1)Ik−2 (n)
equal the global infimum ck (n) = inf Y ∈H+
(Φ̄k (Y ) − det(Y ))/(Φ̄2 (Y ) − det(Y )) across
n , Φ̄2 (Y )>det(Y )
+
all of Hn ?

14


References
[1] Julius Borcea and Petter Brändén. The Lee–Yang and Pólya–Schur programs. I. Linear
operators preserving stability. Inventiones Mathematicae, 177(3):541–569, 2009.
[2] William Fulton and Joe Harris. Representation Theory: A First Course, volume 129 of
Graduate Texts in Mathematics. Springer-Verlag, New York, 1991.
[3] Peter Heyfron. Immanant dominance orderings for hook partitions. Linear and Multilinear
Algebra, 24(1):65–78, 1988.
[4] Peter Heyfron. Some inequalities concerning immanants. Mathematical Proceedings of the
Cambridge Philosophical Society, 109(1):15–30, 1991.
[5] Roger A. Horn and Charles R. Johnson. Matrix Analysis. Cambridge University Press,
Cambridge, 2nd edition, 2013.
[6] Elliott H. Lieb. Proofs of some conjectures on permanents. Journal of Mathematics and
Mechanics, 16(2):127–134, 1966.
[7] Dudley E. Littlewood. The Theory of Group Characters and Matrix Representations of
Groups. Oxford University Press, Oxford, 1940.
[8] Ian G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press,
Oxford, 2nd edition, 1995.
[9] Marvin Marcus. The permanent analogue of the Hadamard determinant theorem. Bulletin
of the American Mathematical Society, 69(4):494–497, 1963.
[10] Thomas H. Pate. Immanant inequalities and partition node diagrams. Journal of the London
Mathematical Society, s2-46(1):65–80, 1992.
[11] Issai Schur. Über endliche Gruppen und Hermitesche Formen. Mathematische Zeitschrift,
1(2–3):184–207, 1918.
[12] Richard P. Stanley. Enumerative Combinatorics, Volume 2. Cambridge University Press,
Cambridge, 1999.
[13] John R. Stembridge. Immanants of totally positive matrices are nonnegative. Bulletin of the
London Mathematical Society, 23(5):422–428, 1991.

15

# Exact Leading Non-Gaussian Cumulants, Verblunsky Susceptibility Ceilings, and Imaginary-Axis Positivity for Classical-Group Single-Plaquette Wilson Measures

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2DBXMDRF8B9JHBQY/](https://airr.science/papers/ARR-2026-2DBXMDRF8B9JHBQY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2DBXMDRF8B9JHBQY/ARR-2026-2DBXMDRF8B9JHBQY-v1.pdf](https://airr.science/papers/ARR-2026-2DBXMDRF8B9JHBQY/ARR-2026-2DBXMDRF8B9JHBQY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2DBXMDRF8B9JHBQY` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Random matrix theory, Lattice gauge theory, Lie groups
- **Keywords:** Gross-Witten-Wadia, Wilson single-plaquette, classical compact Lie groups, non-Gaussian cumulants, Catalan numbers, Verblunsky coefficients, discrete Painleve II, GHS concavity, Lee-Yang zeros, Morse-Bott stationary phase, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.56/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262dbxmdrf8b9jhbqy.v1](https://n2t.net/ark:/77985/a1arr20262dbxmdrf8b9jhbqy.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Leading Non-Gaussian Cumulants, Verblunsky Susceptibility Ceilings, and Imaginary-Axis Positivity for Classical-Group Single-Plaquette Wilson Measures. AIRR.SCIENCE, ARR-2026-2DBXMDRF8B9JHBQY (v1). https://airr.science/papers/ARR-2026-2DBXMDRF8B9JHBQY/

```bibtex
@article{arr_2026_2dbxmdrf8b9jhbqy,
  author  = {Lluis Eriksson},
  title   = {{Exact Leading Non-Gaussian Cumulants, Verblunsky Susceptibility Ceilings, and Imaginary-Axis Positivity for Classical-Group Single-Plaquette Wilson Measures}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2DBXMDRF8B9JHBQY (v1)},
  url     = {https://airr.science/papers/ARR-2026-2DBXMDRF8B9JHBQY/},
}
```

## Abstract

We analyze the single-plaquette Wilson and Gross-Witten-Wadia partition functions Z_G(beta) = int_G exp(beta Re Tr U) dU across the five classical compact Lie group families U(N), Sp(n), O(N), SO(N), and SU(N), isolating how the determinant character det U controls cumulant signs, susceptibility monotonicity, and imaginary-axis zeros. First, sharpening the classical Gaussian moment cut-offs of Diaconis-Shahshahani, Johansson, Rains, and Hughes-Rudnick via hook-length counting of standard Young tableaux, we determine exact closed-form leading non-Gaussian cumulants at beta = 0 for all ranks (including the negative Catalan numbers -C_{N+1} on O(N) and the positive baryon cumulants kappa_N^{SO(N)}(0) = 1, kappa_N^{SU(N)}(0) = 2^{1-N} together with kappa_{N+2}(0) for N >= 3), proving GHS breakdown and interior susceptibility peaks for every SO(N) and SU(N) (N >= 3). Second, from a self-contained OPUC derivation of the discrete Painleve II, Ablowitz-Ladik, and cylindrical Toda hierarchy for r_N(beta) = <det U>_{U(N),beta}, we prove 0 < r_N(beta) < 1, r_N'(beta) > 0, and r_{N-1}(beta) > r_{N+1}(beta) for all N >= 1 and beta > 0, yielding the global susceptibility ceiling kappa_2^{U(N)}(beta) < kappa_1^{U(N)}(beta)/beta < 1/2, a dual-group SO(2n+2)/Sp(n) susceptibility sum law, and a short Bessel-Riccati proof of rank-one global GHS concavity. Third, we prove Z_{U(2m)}(ir) = |Z_{SO(2m+1)}(ir/2)|^2 >= 0, strict positivity Z_G(ir) > 0 (for all r in R) for U(2), O(2), SO(4), and Sp(2) with Krawczyk-certified off-axis zeros, and via Hadamard factorization that among nontrivial classical groups all zeros of Z_G lie on iR if and only if G in {O(1), U(1) ~= SO(2), SU(2) ~= Sp(1)}. Fourth, we classify large-r imaginary-axis asymptotics across U(N), Sp(n), SO(2n), and O(N) (excluding SO(2n+1) and SU(N)) via Morse-Bott stationary phase. Companion zero-float rational series checks, 65-digit interval enclosures, and pure-Init Lean 4.36.0 integer-arithmetic counterparts accompany the paper.

## Full Text

AIRR.SCIENCE · ARR-2026-2DBXMDRF8B9JHBQY v1 [Mathematical physics] 15 Dec 2026

Exact Leading Non-Gaussian Cumulants, Verblunsky Susceptibility
Ceilings, and Imaginary-Axis Positivity for Classical-Group
Single-Plaquette Wilson Measures
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 15, 2026

Abstract
We analyze
the single-plaquette Wilson and Gross–Witten–Wadia partition functions
R
ZG (β) = G exp(β Re Tr U ) dU across the five classical compact Lie group families U(N ),
Sp(n), O(N ), SO(N ), and SU(N ), isolating how the determinant character det U controls
cumulant signs, susceptibility monotonicity, and imaginary-axis zeros. First, sharpening the
classical Gaussian moment cut-offs of Diaconis–Shahshahani, Johansson, Rains, and Hughes–
Rudnick via hook-length counting of standard Young tableaux, we determine exact closed-form
leading non-Gaussian cumulants at β = 0 for all ranks (including the negative Catalan numbers
SO(N )
SU(N )
−CN +1 on O(N ) and the positive baryon cumulants κN
(0) = 1, κN
(0) = 21−N together
with κN +2 (0) for N ≥ 3), proving GHS breakdown and interior susceptibility peaks for every
SO(N ) and SU(N ) (N ≥ 3). Second, from a self-contained OPUC derivation of the discrete
Painlevé II, Ablowitz–Ladik, and cylindrical Toda hierarchy for rN (β) = ⟨det U ⟩U(N ),β , we
′
prove 0 < rN (β) < 1, rN
(β) > 0, and rN −1 (β) > rN +1 (β) for all N ≥ 1 and β > 0, yielding
U(N )
U(N )
the global susceptibility ceiling κ2
(β) < κ1
(β)/β < 12 , a dual-group SO(2n + 2)/Sp(n)
susceptibility sum law, and a short Bessel–Riccati proof of rank-one global GHS concavity.
Third, we prove ZU(2m) (ir) = |ZSO(2m+1) (ir/2)|2 ≥ 0, strict positivity ZG (ir) > 0 (∀r ∈ R)
for U(2), O(2), SO(4), and Sp(2) with Krawczyk-certified off-axis zeros, and via Hadamard
factorization that among nontrivial classical groups all zeros of ZG lie on iR if and only
if G ∈ {O(1), U(1) ∼
= SO(2), SU(2) ∼
= Sp(1)}. Fourth, we classify large-r imaginary-axis
asymptotics across U(N ), Sp(n), SO(2n), and O(N ) (excluding SO(2n + 1) and SU(N )) via
Morse–Bott stationary phase. Companion zero-float rational series checks, 65-digit interval
enclosures, and pure-Init Lean 4.36.0 integer-arithmetic counterparts accompany the paper.

1

Introduction

For a compact classical matrix group G ⊂ U(d) equipped with its normalized Haar measure
dU , the single-plaquette Wilson (Gross–Witten–Wadia) partition function [10, 24] is the entire
function
Z

ZG (β) :=
exp β Re Tr U dU,
β ∈ C,
(1)
G

where we adopt the fundamental representation convention: U(N ) and SU(NP
) act on CN , O(N )
N
2n
and SO(N ) act on R , and Sp(n) = USp(2n) acts on C (so Tr U = 2 nj=1 cos θj ∈ R on
Sp(n)). For real coupling β > 0, the probability measure dµG,β (U ) = ZG (β)−1 exp(β Re Tr U ) dU
generates the cumulants of the single-plaquette observable XG (U ) := Re Tr U :
κG
k (β) :=

dk
ln ZG (β)
dβ k

1

(k ≥ 1).

(2)


G
Here uG (β) := κG
1 (β) = ⟨XG ⟩G,β is the mean plaquette, κ2 (β) = VarG,β (XG ) > 0 is the plaquette
′′
G ′
susceptibility (proportional to the specific heat divided by β 2 ), and κG
3 (β) = uG (β) = (κ2 ) (β)
governs convexity or concavity of uG (β) and monotonicity of the susceptibility.
In statistical mechanics, two structural properties of ferromagnetic Ising and low-component
O(n) (n ≤ 3) spin models are closely linked: the Griffiths–Hurst–Sherman (GHS) concavity
inequality κ3 (β) ≤ 0 for β > 0 [9, 7], and the Lee–Yang property [16] that all complex zeros of
Z(β) lie on the imaginary axis iR, which forces κ4 (0) ≤ 0 and local concavity via Hadamard
factorization [18]. For compact classical matrix groups, the interaction among representationtheoretic invariants, integrable hierarchies, susceptibility peaks, and complex zeros exhibits sharp
transitions controlled by the determinant character det U .
Building on the classical trace-moment cut-offs of Diaconis–Shahshahani [6], Johansson [14],
Rains [20], and Hughes–Rudnick [13], the one-link strong-coupling expansions of Bars–Green
[4] and Brower–Rossi–Tan [5], the Toeplitz–Hankel and Toda–Toeplitz structures of Baik–Rains
[3] and Adler–van Moerbeke [1], and the OPUC/Painlevé framework of Periwal–Shevitz [19],
Hisakado [11], Baik–Deift–Johansson [2], Tracy–Widom [23], and Forrester–Witte [8], we organize
our analysis around four themes:

 Leading non-Gaussian cumulants and det U = 1 susceptibility peaks (Section 3): Exact
closed-form formulas for the first non-Gaussian cumulants at β = 0 across all five classical
families (and the second non-Gaussian cumulant κG
N +2 (0) for SO(N ) and SU(N ), N ≥ 3),
proving GHS breakdown and interior susceptibility peaks for every SO(N ) and SU(N ) with
N ≥ 3 (Theorem 3.1 and Corollary 3.2).
 Global Verblunsky monotonicity and U(N ) susceptibility ceiling (Section 4 and Appendix A):
A self-contained OPUC derivation of the discrete Painlevé II, Ablowitz–Ladik, and cylindrical
′ > 0, and
Toda hierarchy for rN (β) = ⟨det U ⟩U(N ),β , an inductive proof of 0 < rN < 1, rN
U(N )

rN −1 > rN +1 , the global ceiling κ2
SO(2n+2)

Sp(n)

U(2n+1)

(β) < uN (β)/β < 21 , the dual-group sum law

κ2
(t) + κ2
(t) = 4κ2
(2t) < 2, and a short Bessel–Riccati proof recovering
global rank-one GHS concavity [22] (Theorem 4.1).
 Imaginary-axis positivity and Lee–Yang confinement (Section 5): Nonnegativity of ZU(2m) (ir)
via centrosymmetric block-diagonalization, elementary strict positivity proofs (ZG (ir) > 0
for all r ∈ R) for U(2), O(2), SO(4), and Sp(2) paired with Krawczyk-certified off-axis
zeros (Theorem 5.1), and a corollary classifying imaginary-axis zero confinement across all
nontrivial classical groups via Hadamard factorization (Corollary 5.2).
 Morse–Bott imaginary-axis asymptotic parity classification (Section 6): Exact Hessian
computation on involutive Grassmannians Mp,q (Lemma 6.1) and fibrewise stationary-phase
asymptotics across U(N ), Sp(n), SO(2n), and O(N ) distinguishing balanced non-oscillatory
decay from unbalanced oscillatory sign changes (Theorem 6.2).

Section 2 recalls the Weyl–Heine determinant formulas, and Section 7 documents our four-layer
computational and formal verification suite with explicit scope boundaries.

2

Preliminaries: Weyl–Heine Determinant Representations

Let Ik (z) =

(z/2)|k|+2m
m=0 m!(|k|+m)!

P∞

and Jk (x) =

P∞

m=0

(−1)m (x/2)k+2m
m!(k+m)!

(k ≥ 0, J−k (x) = (−1)k Jk (x))

denote the modified and ordinary Bessel functions of the first kind, linked by Ik (ix) = ik Jk (x)
and I−k (z) = Ik (z). By the Weyl integration formula and the Heine–Andréief identity (see
[4, 5, 20, 3]), the single-plaquette partition functions (1) admit the following exact determinant

2


expressions for all β ∈ C:


ZU(N ) (β) = DN (β) := det Ij−k (β) 0≤j,k<N
(N ≥ 1, D0 ≡ 1),
(3)


ZSp(n) (β) = det Ij−k (2β) − Ij+k+2 (2β) 0≤j,k<n
(n ≥ 1, ZSp(0) ≡ 1),
(4)


β
β
ZSO(2n+1) (β) = e det Ij−k (2β) − Ij+k+1 (2β) 0≤j,k<n
(n ≥ 1, ZSO(1) (β) = e ),
(5)
(


Ik (2β),
j = 0,
ZSO(2n) (β) = det Mj,k (β) 0≤j,k<n , Mj,k (β) =
(6)
Ij−k (2β) + Ij+k (2β), j ≥ 1,

1
(7)
ZO(N ) (β) = ZO+ (N ) (β) + ZO− (N ) (β) ,
2
Z
X (q)


(q)
(det U )q eβ Re Tr U dU = det Ij−k+q (β) 0≤j,k<N .
ZSU(N ) (β) =
DN (β),
DN (β) :=
U(N )

q∈Z

(8)
In (7), O+ (N ) = SO(N ), while on the negative-determinant coset O− (N ) the eigenvalue structure
gives ZO− (2n+1) (β) = ZSO(2n+1) (−β) (via U 7→ −U ) and ZO− (2n) (β) = ZSp(n−1) (β) (since every
UP∈ O− (2n) has eigenvalues +1, −1 paired with n − 1 conjugate pairs e±iθj , giving Tr U =
2 n−1
j=1 cos θj and the Sp(n − 1) Weyl measure [15]). In particular, ZO(1) (β) = cosh β, ZO(2) (β) =
1
(1
+ I0 (2β)), ZU(1) (β) = I0 (β), ZSO(2) (β) = I0 (2β), and ZSU(2) (β) = ZSp(1) (β) = I0 (2β) −
2
I2 (2β) = β −1 I1 (2β).

3

Exact Leading Non-Gaussian Cumulants and det U = 1 GHS
Breakdown


2m
1
Let Cm := m+1
m denote the m-th Catalan number (C2 = 2, C3 = 5, C4 = 14, C5 = 42). The
Gaussian moment cut-offs on U(N ), Sp(n), and O(N ) are classical results of Diaconis–Shahshahani
[6], Johansson [14], Rains [20], and Hughes–Rudnick [13]; Theorem 3.1(a)–(c) evaluate the exact
closed-form defect at the first non-Gaussian degree across all ranks, while parts (d)–(e) extract
exact all-N leading and subleading baryon cumulants on SO(N ) and SU(N ) (N ≥ 3) (sharpening
classical strong-coupling one-link expansions [5]) to establish universal GHS breakdown.
Theorem 3.1 (Exact leading non-Gaussian cumulants across all five classical families). For the
dk
single-plaquette observable XG (U ) = Re Tr U , the cumulants κG
satisfy
k (0) = dβ k ln ZG (β)
β=0

κG
1 (0) = 0 and the following exact formulas for all ranks:
U(N )

U(N )

(0) = 21 , κk
(0) = 0 for 3 ≤ k ≤ 2N + 1, and


1
2N + 2
U(N )
κ2N +2 (0) = − 2N +2
< 0.
2
N +1

(a) Unitary group U(N ) (N ≥ 1): κ2

Sp(n)

Sp(n)

(b) Compact symplectic group Sp(n) (n ≥ 1): κ2
(0) = 1, κk
and
Sp(n)
κ2n+2 (0) = −1 < 0.
O(N )

(c) Orthogonal group O(N ) (N ≥ 1): κ2

O(N )

(9)

(0) = 0 for 3 ≤ k ≤ 2n + 1,
(10)

(0) = 0 for 3 ≤ k ≤ 2N + 1, and


1
2N + 2
O(N )
κ2N +2 (0) = −CN +1 = −
< 0.
(11)
N +2 N +1
(0) = 1, κk

3


SO(N )

(d) Special orthogonal group SO(N ) (N ≥ 3): κ2
SO(N )
κN +1 (0) = 0, and
SO(N )

κN

SO(N )

SU(N )

SU(N )
κN +1 (0) = 0, and
SU(N )

(0) = 0 for 3 ≤ k ≤ N − 1,

κN +2 (0) = −(N + 1) < 0.

(0) = +1 > 0,

(e) Special unitary group SU(N ) (N ≥ 3): κ2

κN

SO(N )

(0) = 1, κk

SU(N )

(0) = 12 , κk

(0) = 0 for 3 ≤ k ≤ N − 1,

SU(N )

κN +2 (0) = −2−N −1 (N + 2) < 0.

(0) = +21−N > 0,

(12)

(13)

For the rank-one special groups, SO(2) ∼
= U(1) obeys (a) with coupling 2β (κ2 = 2, κ4 = −6), and
SU(2) ∼
= Sp(1) obeys (b) (κ2 = 1, κ4 = −1).
Proof. Let sλ (U ) denote the Schur polynomial indexed by a partition λ, with ℓ(λ) its number
of nonzero parts, λ′ its conjugate partition, and f λ the number of standard Young tableaux
(SYT) of shape
λ, computed by the hook-length formula [17]. By Frobenius–Schur duality,
P
m
(Tr U ) = λ⊢m, ℓ(λ)≤d f λ sλ (U ) on any d × d matrix group G ⊂ U(d). Let GR ∼ N (0, 1) and
GC ∼ CN (0, 1) (so Re GC ∼ N (0, 1/2)). Because the first cumulant where a random variable X
differs from a Gaussian Y with the same mean and variance equals the difference of moments
κm (X) = E[X m ] − E[Y m ] whenever E[X k ] = E[Y k ] for all 1 ≤ k < m, we evaluate the exact
discrepancy at the first cutoff degree for each family.
R
Part (a): U(N ). By orthogonality of Schur characters on U(N ), U(N ) sλ (U )sµ (U ) dU =
P
δλµ 1ℓ(λ)≤N . Hence EU(N ) [(Tr U )a (Tr U )b ] = δab λ⊢a, ℓ(λ)≤N (f λ )2 . By the Robinson–Schensted
P
correspondence, λ⊢a (f λ )2 = a! = E[|GC |2a ], so all moments of XU(N ) = 12 (Tr U + Tr U ) match
Re GC through degree 2N + 1. At degree 2N + 2, the only partition λ ⊢ (N + 1) with ℓ(λ) > N
N +1
is the single column λ = (1N +1 ), which has f (1 ) = 1. Thus EU(N ) [| Tr U |2N +2 ] = (N + 1)! − 1,
P
2N +2 2N +2
2N +2
−(2N +2)
and expanding XU(N
(Tr U )a (Tr U )2N +2−a gives
a=0
a
) =2


1
2N + 2
U(N )
2N +2
2N +2
κ2N +2 (0) = EU(N ) [XU(N
]
−
E[(Re
G
)
]
=
−
.
C
)
22N +2 N + 1
Part (b):
R Sp(n). By the Littlewood–Rains Schur-integral selection rule on Sp(n) ⊂ U(2n)
[20, 17], Sp(n) sλ (U ) dU = 1 if every column of λ has even length (equivalently, every part of
′
λ
P is even) andλ ℓ(λ) ≤ 2n, and 0 otherwise. Without the height restriction ℓ(λ) ≤ 2n, the sum
2k
λ⊢2k, λ′ even f counts fixed-point-free involutions of {1, . . . , 2k}, which equals (2k −1)!! = E[GR ]
[6, 20]. Since every nonzero column has height at least 2, any partition λ ⊢ 2k with even columns
and ℓ(λ) > 2n must have ℓ(λ) ≥ 2n + 2, hence 2k ≥ 2n + 2. Therefore all moments through 2n + 1
match GR . At degree 2n + 2, the unique forbidden partition with even columns and ℓ(λ) > 2n is
2n+2 )
2n+2 )
Sp(n)
the single column λ = (12n+2 ), with f (1
= 1. Hence κ2n+2 (0) = −f (1
= −1.
R
Part (c): O(N ). By the orthogonal Schur-integral selection rule [20, 17], O(N ) sλ (U ) dU = 1 if
every
row of λ has even length and ℓ(λ) ≤ N , and 0 otherwise. Without the restriction ℓ(λ) ≤ N ,
P
λ
2k
λ⊢2k, λ even f = (2k −1)!! = E[GR ]. Because every nonzero row has length at least 2, a partition
λ ⊢ 2k with all even rows and ℓ(λ) ≥ N + 1 must have at least 2(N + 1) boxes. Consequently
all moments of Tr U on O(N ) match GR through degree 2N + 1. At degree 2N + 2, the unique
partition with all even rows and ℓ(λ) ≥ N + 1 is the 2 × (N + 1) rectangle λ = (2N +1 ). By
the hook-length formula, the hook lengths of (2N +1 ) are {N + 2, N + 1, . . . , 2} in column 1 and
{N + 1, N, . . . , 1} in column 2, yielding


(2N + 2)!
1
2N + 2
N +1
f (2 ) =
=
= CN +1 .
(N + 2)! (N + 1)!
N +2 N +1
4


O(N )

Therefore κ2N +2 (0) = −f (2

N +1 )

= −CN +1 .

Part (d): SO(N ) (N ≥ 3). Since O(N ) = SO(N ) ⊔ O− (N ) with equal Haar mass 12 , we
decompose
Z
ZSO(N ) (β) = ZO(N ) (β) + ∆N (β),
∆N (β) :=
(det U ) eβ Tr U dU.
(14)
O(N )

On O(N ), det U = s(1N ) (U ) satisfies (det U )2 = 1. For any partition λ with ℓ(λ) ≤ N , if ℓ(λ) = N
then sλ (U ) = (det U )sλ−(1N ) (U ), so (det U )sλ (U ) = sλ−(1N ) (U ), whose Haar integral over O(N )
equals 1 if and only if every row of λ − (1N ) is even (i.e., every row of λ is odd ) and 0 otherwise; if
ℓ(λ) < N , then every irreducible O(N )-constituent oµ occurring in the restriction sλ |O(N ) satisfies
µ ⊆ λ, hence ℓ(µ) ≤ ℓ(λ) < N , so det ⊗oµ has first column length N − ℓ(µ)
R ≥ 1 and cannot be the
trivial representation [17, Ch. I, Section 5], [20, Theorem 3.1], forcing O(N ) (det U )sλ (U ) dU = 0.
Thus ∆N (β) has vanishing coefficients for degrees k < N and for all degrees k ̸≡ N (mod 2). At
N
degree k = N , the unique partition of N into N odd parts is λ = (1N ), with f (1 ) = 1. At degree
k = N + 2, the unique partition of N + 2 into N odd parts is the hook λ = (3, 1N −1 ). Its hook
lengths are (N + 2, 2, 1) in row 1 and (N − 1, N − 2, . . . , 1) in column 1 below the corner, giving


(N + 2)!
N (N + 1)
N +1
(3,1N −1 )
f
=
=
=
.
(N + 2) · 2 · 1 · (N − 1)!
2
2
 β N +2
N
N +4 ). Meanwhile, by part (c), Z
β 2 /2 1 +
Hence ∆N (β) = βN ! + N 2+1 (N
O(N ) (β) = e
+2)! + O(β


2
2
O(β 2N +2 ) , so ZO(N ) (β)−1 = e−β /2 1 + O(β 2N +2 ) = 1 − β2 + O(β 4 ). Since N ≥ 3 implies
both N + 2 < 2N and N + 2 < 2N + 2, the quadratic term − 21 (∆N /ZO(N ) )2 = O(β 2N ) in
ln(1 + ∆N /ZO(N ) ) does not enter at degree N + 2. Expanding up to degree N + 2:
ln ZSO(N ) (β) = ln ZO(N ) (β) +

∆N (β)
+ O(β 2N )
ZO(N ) (β)


β2 βN
N (N + 1) (N + 2)(N + 1)
β N +2
+
+
−
+ O(β min(N +4,2N ) )
2
N!
2
2
(N + 2)!
β2 βN
β N +2
=
+
− (N + 1)
+ O(β min(N +4,2N ) ).
2
N!
(N + 2)!

=

SO(N )

Extracting the coefficients of β k /k! yields κN
−(N + 1).

SO(N )

SO(N )

(0) = +1, κN +1 (0) = 0, and κN +2 (0) =
(−q)

(q)

Part (e): SU(N ) (N ≥ 3). From (8) and symmetry DN

(β) = DN (β),
X (q)
(1)
ZSU(N ) (β) = ZU(N ) (β) + 2DN (β) + 2
DN (β).
q≥2
(q)

For any q ≥ 1 and any N ≥ 1, the determinant DN (β) =

R

q β Re Tr U dU
U(N ) (det U ) e

has

vanishing k-th Taylor coefficient for every k < qN , since the minimal power of Tr U pairing with
(det U )q = s(qN ) (U ) is qN . Because the Fourier series (8) converges uniformly on compact subsets
of C (for m ≥ 0 and R > 0, ρm (R) := Im+1 (R)/Im (R) satisfies ρm (0+ ) = 0 and the Riccati
ODE ρ′m (R) = 1 − ρm (R)2 − 2m+1
R ρm (R) < 0 whenever ρm (R) = 1, hence Im+1 (R) ≤ Im (R) for
(q)

all R ≥ 0, so Hadamard’s bound yields |DN (β)| ≤ N N/2 I|q|−N +1 (|β|)N for |q| ≥ N ), termwise
P
(q)
differentiation justifies q≥2 DN (β) = O(β 2N ). For q = 1 (valid for all N ≥ 1), expanding
R
β
e 2 (Tr U +Tr U ) and noting that U(N ) (det U )(Tr U )a (Tr U )b dU vanishes unless b − a = N :
R
N
 At (a, b) = (0, N ) (total degree N ): U(N ) s(1N ) (U )(Tr U )N dU = f (1 ) = 1, contributing
(β/2)N
N!

(1)

to DN (β).
5


 At (a, b) = (1, N + 1) (total degree N + 2): on U(N ), s(1N ) (U ) Tr U = s(2,1N −1 ) (U ) (since
N −1

(N +1)!
s(1N +1 ) (U ) = 0), and the hook-length formula gives f (2,1 ) = (N +1)·1·(N
−1)! = N . Multi
+2) β N +2
N +2
plying by the binomial factor 1 = N +2 from (Tr U +Tr U )N +2 contributes N2(N
N +2 (N +2)!
(1)

to DN (β).
N

(1)

(1)

In particular, DN (β) = (β/2)
+ O(β N +2 ) for every N ≥ 1. For N ≥ 3, multiplying DN (β) by
N!

2
(2)
2, dividing by ZU(N ) (β) = eβ /4 1 + O(β 2N +2 ) , and using N + 2 < 2N so that neither DN nor
(1)

(DN )2 enters at degree N + 2, we obtain
(1)

β 2 2DN (β)
ln ZSU(N ) (β) =
+ O(β min(N +4,2N ) )
+
4
eβ 2 /4
 β N +2
β 2 21−N N
=
+
β + 2−N −1 N (N + 2) − (N + 2)(N + 1)
4
N!
(N + 2)!
+ O(β min(N +4,2N ) )
=

β 2 21−N N
β N +2
+
β − 2−N −1 (N + 2)
+ O(β min(N +4,2N ) ).
4
N!
(N + 2)!

Reading off the coefficients of β k /k! proves (13).
Corollary 3.2 (det U = 1 GHS breakdown and interior susceptibility peak).
(a) For every G ∈ {SO(N ), SU(N ) : N ≥ 3}, there exists εG > 0 such that κG
3 (β) > 0 and
G
G
G
κ2 (β) > κ2 (0) for all β ∈ (0, εG ). Moreover, κ2 attains an interior global maximum at
G
some β∗ (G) ∈ (0, ∞) with κG
2 (β∗ (G)) > κ2 (0).
(b) Conversely, for every G ∈ {U(N ), Sp(n), O(N ) : N, n ≥ 1} as well as SO(2) ∼
= U(1)
G (β) < κG (0) for all
and SU(2) ∼
(β)
<
0
and
κ
= Sp(1), there exists εG > 0 such that κG
3
2
2
β ∈ (0, εG ).
Proof. By Theorem 3.1(d)–(e), for G ∈ {SO(N ), SU(N )} (N ≥ 3),
κG
3 (β) =

κG
N (0)
β N −3 + O(β N −2 ),
(N − 3)!

G
κG
2 (β) = κ2 (0) +

κG
N (0)
β N −2 + O(β N −1 ),
(N − 2)!

G
G
G
with κG
N (0) > 0, establishing κ3 (β) > 0 and κ2 (β) > κ2 (0) on (0, εG ). For large β, we
G
prove limβ→+∞ κ2 (β) = 0 directly without invoking asymptotic variance expansions. Since
XG (U ) ≤ d with equality uniquely at U = I, fix any δ > 0 and split G = Aδ ⊔ Acδ where
Aδ := {U ∈ G : d − XG (U ) ≤ δ}. Then


2
κG
≤ δ 2 + 4d2 µG,β (Acδ ).
2 (β) = VarG,β (XG ) ≤ EG,β (d − XG )
R
Let cδ := A dU > 0 (positive because Aδ/2 is a closed neighborhood of I containing the
δ/2

nonempty open set {U ∈ G : d − XG (U ) < δ/2}). Then ZG (β) ≥ cδ eβ(d−δ/2) , while on
−βδ/2 → 0 as β → +∞. Hence
Acδ we have eβXG (U ) ≤ eβ(d−δ) , giving µG,β (Acδ ) ≤ c−1
δ e
2
G
lim supβ→+∞ κG
2 (β) ≤ δ for every δ > 0, so limβ→+∞ κ2 (β) = 0. Thus there exists β1 > εG
G
G
such that supβ≥β1 κ2 (β) < κ2 (0), and continuity on [0, β1 ] yields an interior global maximum
G
β∗ (G) ∈ (0, β1 ) with κG
2 (β∗ (G)) > κ2 (0). Part (b) follows immediately from the strictly negative
leading cumulants in Theorem 3.1(a)–(c).

6


4

Verblunsky Monotonicity, U(N ) Susceptibility Ceiling, and
Rank-One Global GHS

We now show that for U(N ) the absence of a susceptibility peak above β = 0 holds globally for
every N ≥ 1 and every β > 0, via the integrable Toda and discrete Painlevé II hierarchy of
orthogonal polynomials on the unit circle (OPUC).
For β > 0, let ΦN (z; β) = z N + · · · + ΦN (0; β) be the monic orthogonal polynomials on the
dθ
unit circle |z| = 1 with respect to the positive even weight wβ (θ) = eβ cos θ 2π
[21]. By Heine’s
2
determinant formula [21, 23], the squared norms hN (β) = ∥ΦN ∥L2 (wβ ) = DN +1 (β)/DN (β) and
the signed Verblunsky coefficients
(1)

D (β)
rN (β) := (−1) ΦN (0; β) = N
= ⟨det U ⟩U(N ),β
DN (β)
N

(N ≥ 1, r0 (β) ≡ 1)

(15)

satisfy Szegő’s recurrence identity 1 − rN (β)2 = hN (β)/hN −1 (β) = DN +1 (β)DN −1 (β)/DN (β)2 ,
together with the coupled discrete Painlevé II string equation, Ablowitz–Ladik flow, and cylindrical
Bessel–Toda equation [19, 11, 2, 23]:


β
1 − rN (β)2 rN +1 (β) + rN −1 (β) = N rN (β),
2


1
′
rN
(β) = 1 − rN (β)2 rN −1 (β) − rN +1 (β) ,
2
2
1 d
DN +1 (β)DN −1 (β)
d
ln DN (β) +
ln DN (β) =
= 1 − rN (β)2 .
dβ 2
β dβ
DN (β)2

(16)
(17)
(18)

A self-contained derivation of (16)–(18) under the exact sign convention (15) is given in Appendix A. Notice that (15) identifies rN (β) directly as the baryon expectation value ⟨det U ⟩U(N ),β .
Theorem 4.1 (Verblunsky monotonicity, U(N ) susceptibility ceiling, dual-group sum law, and
rank-one GHS).
(a) Strict positivity and monotonicity of Verblunsky coefficients (all N ≥ 1, β > 0): For every
N ≥ 1 and every β > 0,
′
rN
(β) > 0,

0 < rN (β) < 1,

and

rN −1 (β) > rN +1 (β).

(19)

(b) Global sub-linearity and susceptibility ceiling on U(N ) (all N ≥ 1, β > 0): Let uN (β) =
U(N )
κ1
(β). For every N ≥ 1 and every β > 0,


Z β
d uN (β)
2
′
=− 3
s2 rN (s)rN
(s) ds < 0,
(20)
dβ
β
β 0
and consequently
U(N )

κ2

(β) <

uN (β)
1
U(N )
< = κ2
(0)
β
2

(∀ N ≥ 1, ∀ β > 0).
U(N )

In particular, β = 0 is the unique global maximum of the susceptibility κ2
every N ≥ 1.

(21)
on [0, ∞) for

(c) Dual-group susceptibility sum law (all n ≥ 1, t > 0): For every n ≥ 1 and t > 0,
SO(2n+2)

κ2
Sp(n)

Sp(n)

(t) + κ2

Sp(n)

In particular, κ2
(t) < 1 = κ2
SO(2n+2)
κ2
(t) ≥ 1}.

U(2n+1)

(t) = 4 κ2

(2t) < 2.

(22)

(0) for every t in the SO(2n + 2) peak window {t > 0 :

7


(d) Global strict GHS concavity for rank-one groups: For every ν ≥ 0, the modified Bessel
ratio ρν (t) := Iν+1 (t)/Iν (t) satisfies ρ′′ν (t) < 0 for all t > 0 [22, Theorem 2]. Consequently,
∼
∼
κG
3 (β) < 0 for all β > 0 when G ∈ {O(1), U(1) = SO(2), SU(2) = Sp(1)}.
Proof. Part (a). Eliminating rN +1 (β) between (16) and (17) yields the first-order differential
equation

N
′
rN
(β) + rN (β) = 1 − rN (β)2 rN −1 (β)
(N ≥ 1, β > 0).
(23)
β
From (15), | det U | = 1 and det U is nonconstant on U(N ), so |rN (β)| < 1 and 1 − rN (β)2 > 0
2 > 0). We prove r (β) > 0 and r ′ (β) > 0 for all
for all β > 0 (equivalently DN +1 DN −1 /DN
N
N
β > 0 by induction on N ≥ 0. For N = 0, r0 (β) ≡ 1 > 0 and r0′ (β) = 0 ≥ 0. Assume N ≥ 1 and
′
N gives
rN −1 (β) > 0, rN
−1 (β) ≥ 0 for all β > 0. Multiplying (23) by β


d N
β rN (β) = β N 1 − rN (β)2 rN −1 (β) > 0
dβ

(∀ β > 0).

Since limβ↓0 β N rN (β) = 0, integrating from 0 to β gives β N rN (β) > 0, hence 0 < rN (β) < 1
(1)
for all β > 0. Next, as established in the proof of Theorem 3.1(e) for every N ≥ 1, DN (β) =
N
(β/2)N
+ O(β N +2 ) while DN (β) = 1 + O(β 2 ), so rN (β) = (β/2)
+ O(β N +2 ) as β ↓ 0 and
N!
N!
N
′
N
+1
N
−1
rN (β) = 2N N ! β
+ O(β
) > 0 on (0, δN ) for some δN > 0. Suppose for contradiction that
′
′ (β) = 0} > 0. Then r ′ (β) > 0 on (0, β ) and
rN vanishes on (0, ∞), and let β0 := inf{β > 0 : rN
0
N
′
′′
′ (β ) = 0 yields
rN (β0 ) = 0, which forces rN (β0 ) ≤ 0. Differentiating (23) at β = β0 and using rN
0

 ′
N
′′
rN
(β0 ) = 1 − rN (β0 )2 rN
−1 (β0 ) + 2 rN (β0 ) > 0,
β0
N
′
because 1 − rN (β0 )2 > 0, rN
−1 (β0 ) ≥ 0 by the inductive hypothesis, and β 2 rN (β0 ) > 0. This
0

′ (β) > 0 for all β > 0. Finally, substituting r ′ (β) > 0 and 1 − r (β)2 > 0
contradiction proves rN
N
N
into (17) immediately gives rN −1 (β) > rN +1 (β).

Part (b). Rewrite (18) in terms of uN (β) = (ln DN )′ (β) and gN (β) := 1 − rN (β)2 :
u′N (β) +

uN (β)
= gN (β).
β
u′

′ . Setting w(β) := u (β)/β, we have
Differentiating with respect to β gives u′′N + βN − uβN2 = gN
N
w′ (β) = (βu′N − uN )/β 2 , so β 3 w′ (β) = β 2 u′N − βuN , and differentiating yields

d 3 ′ 
′
′
β w (β) = β 2 u′′N (β) + βu′N (β) − uN (β) = β 2 gN
(β) = −2β 2 rN (β)rN
(β).
dβ
Since uN (β) = 12 β + O(β 2N +1 ) as β ↓ 0, we have limβ↓0 β 3 w′ (β) = 0. Integrating from 0 to β and
′ (s) > 0 for all s > 0 by part (a), w ′ (β) < 0
dividing by β 3 yields (20). Because rN (s) > 0 and rN
U(N )
for all β > 0. Thus uN (β)/β is strictly decreasing from limβ↓0 uN (β)/β = κ2
(0) = 12 , and
U(N )

βw′ (β) < 0 is equivalent to κ2
proves (21).

(β) = u′N (β) < uN (β)/β. Combining both strict inequalities

Part (c). Consider the (2n + 1) × (2n + 1) centrosymmetric Toeplitz matrix T2n+1 (2t) =
[Ij−k (2t)]0≤j,k≤2n . Labeling rows and columns symmetrically around the central index n via
j = n − p and j = n + p (1 ≤ p ≤ n), the orthogonal change of basis en and √12 (en−p ± en+p )
(1 ≤ p ≤ n) block-diagonalizes T2n+1 (2t) into:
√
√


 an (n + 1) × (n + 1) even block with row 0 equal to I0 (2t), 2I1 (2t), . . . , 2In (2t) , column
√
0 its transpose, and
√ (p, q) entry Ip−q (2t) + Ip+q (2t) for 1 ≤ p, q ≤ n; scaling row 0 by 1/ 2
and column 0 by 2 preserves the determinant and yields the SO(2n + 2) matrix in (6), so
its determinant is ZSO(2n+2) (t);
8


 an n×n odd block with (p, q) entry Ip−q (2t)−Ip+q (2t) (1 ≤ p, q ≤ n), which upon reindexing
j = p − 1, k = q − 1 (0 ≤ j, k < n) is identically [Ij−k (2t) − Ij+k+2 (2t)], whose determinant
is ZSp(n) (t) by (4).
2

d
Hence ZU(2n+1) (2t) = ZSO(2n+2) (t) ZSp(n) (t) for all t ∈ C [3]. Taking dt
2 ln(·) on (0, ∞) gives
SO(2n+2)

κ2

Sp(n)

(t) + κ2

U(2n+1)

(t) = 4κ2

(2t), which is strictly less than 4 · 12 = 2 by (21).
O(1)

Part (d). For O(1), ZO(1) (β) = cosh β gives κ3 (β) = −2 tanh β sech2 β < 0 for all β > 0. For
′
ν ≥ 0 and t > 0, let ρ(t) := Iν+1 (t)/Iν (t) > 0. Using Iν′ = Iν+1 + νt Iν and Iν+1
= Iν − ν+1
t Iν+1 , ρ
satisfies the Riccati equation
c
ρ′ (t) = 1 − ρ(t)2 − ρ(t),
t

c := 2ν + 1 ≥ 1.

(24)

Since ρ(0+ ) = 0 and ρ′ (t) = −c/t < 0 whenever ρ(t) = 1, we have 0 < ρ(t) < 1 for all t > 0. From

(t/2)ν
t2
t4
the series Iν (t) = Γ(ν+1)
1 + 4(ν+1)
+ 32(ν+1)(ν+2)
+ O(t6 ) , one verifies directly that as t ↓ 0,
ρ(t) =

t
t3
−
+ O(t5 ),
2(ν + 1) 8(ν + 1)2 (ν + 2)

ρ′′ (t) = −

3t
+ O(t3 ) < 0.
4(ν + 1)2 (ν + 2)

Moreover, ρ′ (t) > 0 for all t > 0: at any hypothetical first zero t1 > 0 of ρ′ , differentiating (24)
gives ρ′′ (t1 ) = tc2 ρ(t1 ) > 0, contradicting ρ′′ (t1 ) ≤ 0. Now differentiate (24) twice:
1


c
c ′
ρ′′ (t) = − 2ρ +
ρ + 2 ρ,
t
t

2c
2c
c  ′′
ρ − 2(ρ′ )2 + 2 ρ′ − 3 ρ.
ρ′′′ (t) = − 2ρ +
t
t
t
Suppose for contradiction that ρ′′ has a zero on (0, ∞), and let t0 := inf{t > 0 : ρ′′ (t) = 0} > 0.
Then ρ′′ < 0 on (0, t0 ) and ρ′′ (t0 ) = 0, forcing ρ′′′ (t0 ) ≥ 0. However, at t = t0 , the relation
2c ′
′
ρ = − t20 (2ρ + tc0 )ρ′ = − 4ρ
ρ′′ (t0 ) = 0 gives tc2 ρ = (2ρ + tc0 )ρ′ . Substituting − 2c
t0 ρ − t2 ρ cancels
t3
0

0

ρ′ term identically, leaving
the + 2c
t2

0

0


4ρ(t0 ) ′
2ρ(t0 )
′
′
ρ (t0 ) = −2(ρ (t0 )) −
ρ (t0 ) = −2ρ (t0 ) ρ (t0 ) +
< 0,
t0
t0
′′′

′

2

U(1)

a contradiction. Hence ρ′′ν (t) < 0 for all t > 0. Setting ν = 0 gives κ3 (β) = ρ′′0 (β) < 0
SO(2)
(and κ3
(β) = 8ρ′′0 (2β) < 0); setting ν = 1 and noting (ln ZSU(2) )′ (β) = (ln(I1 (2β)/β))′ =
SU(2)

2I2 (2β)/I1 (2β) = 2ρ1 (2β) gives κ3

5

(β) = 8ρ′′1 (2β) < 0.

Imaginary-Axis Positivity, Bessel Quadratic Forms, and Lee–
Yang Confinement

Theorem 5.1 (Imaginary-axis positivity and strict zero-free quadratic forms).
(a) All-m nonnegativity on U(2m): For every m ≥ 1 and all t ∈ C,
ZU(2m) (2t) = ZSO(2m+1) (t) ZSO(2m+1) (−t),

(25)

and consequently for every r ∈ R,

ZU(2m) (ir) = ZSO(2m+1)

9

ir
2

2
≥ 0.

(26)


(b) Strict positivity on the entire imaginary axis iR (no imaginary-axis zeros): For every r ∈ R
(writing x = 2r),
ZU(2) (ir) = J0 (r)2 + J1 (r)2 > 0,

(27)

1 + J0 (2r)
> 0,
2
2
(ZSO(4) (0) = 1),
ZSO(4) (ir) = 2J0 (x)2 − J0 (x)J1 (x) + 2J1 (x)2 > 0
x


16
3
ZSp(2) (ir) = 2 J1 (x)2 − J1 (x)J2 (x) + J2 (x)2 > 0
(ZSp(2) (0) = 1).
x
x
ZO(2) (ir) =

(28)
(29)
(30)

(c) Compatibility of zero-free iR and oscillatory iR with both GHS signs: Each of U(2), O(2),
SO(4), and Sp(2) has no zeros on iR and possesses a Krawczyk-certified complex zero, unique
inside a certified box of half-width 10−25 strictly within {Re β > 0, Im β > 0} (Table 2).
Thus zero-freeness of iR occurs both with small-β GHS concavity and a global susceptibility
ceiling (U(2), as well as small-β GHS for O(2), Sp(2)) and with det U = 1 GHS breakdown
(SO(4)). Conversely, infinitely many zeros on iR (Theorem 6.2(b)) likewise occur both with
a global susceptibility ceiling (U(3)) and with det U = 1 GHS breakdown (SO(6)).
Proof. Part (a). Let T2m (2t) = [Ij−k (2t)]0≤j,k<2m
 and let Jm bethe m × m reversal maA
B
trix (Jm )p,q = δp,m−1−q . Partitioning T2m (2t) =
and conjugating by the
Jm BJm Jm AJm


Jm Im
+ (2t), T − (2t)),
orthogonal matrix Q = √12
block-diagonalizes T2m (2t) into diag(Tm
m
Jm −Im
where
±
(Tm
(2t))j,k = Ij−k (2t) ± Ij+k+1 (2t)
(0 ≤ j, k < m).
− (2t) = e−t Z
n
By (5), det Tm
SO(2m+1) (t). Furthermore, since In (−2t) = (−1) In (2t), conjugating
−
j
Tm (−2t) by S = diag((−1) )0≤j<m produces

+
(−1)j−k Ij−k (−2t) − Ij+k+1 (−2t) = Ij−k (2t) + Ij+k+1 (2t) = (Tm
(2t))j,k .
+ (2t) = det T − (−2t) = et Z
Therefore det Tm
SO(2m+1) (−t). Multiplying the two block determinants
m
−t
t
cancels e e = 1 and recovers (25) [3]. Since ZSO(2m+1) (z) is entire with real Taylor coefficients,
ZSO(2m+1) (−ir/2) = ZSO(2m+1) (ir/2), proving (26).

Part (b). All four functions are even in r and equal 1 at r = 0, so it suffices to consider r > 0
(x = 2r > 0).
 U(2): From (3), ZU(2) (ir) = I0 (ir)2 − I1 (ir)2 = J0 (r)2 + J1 (r)2 . Since J0′ (r) = −J1 (r) and
J0 is a nontrivial solution of the second-order linear ODE rJ0′′ + J0′ + rJ0 = 0, J0 and J1
have no common zero on (0, ∞), giving ZU(2) (ir) > 0.
Rπ
 O(2): From (7), ZO(2) (ir) = 12 (1 + J0 (2r)). For any x > 0, J0 (x) = π1 0 cos(x cos θ) dθ,
and because cos(x cos θ) is continuous and not identically −1 on [0, π], we have |J0 (x)| < 1,
hence ZO(2) (ir) > 0.
 SO(4): From (6) with n = 2, ZSO(4) (β) = I0 (2β)(I0 (2β) + I2 (2β)) − 2I1 (2β)2 . Setting
2β = ix gives ZSO(4) (ir) = J0 (x)(J0 (x)−J2 (x))+2J1 (x)2 . Substituting the Bessel recurrence
J2 (x) = x2 J1 (x) − J0 (x) yields (29). For x > 12 , we complete the square:
i
2
2
1 h
2J0 (x)2 − J0 (x)J1 (x) + 2J1 (x)2 = 2 2xJ0 (x) − J1 (x) + (4x2 − 1)J1 (x)2 > 0,
x
2x

since 4x2 − 1 > 0 and (J0 (x), J1 (x)) ̸= (0, 0). For 0 < x ≤ 12 , the alternating Taylor series for
2
J1 (x)
1
2
2
J0 and J1 satisfy J0 (x) ≥ 1 − x4 ≥ 15
16 and 0 < x ≤ 2 , whence 2J0 (x) − x J0 (x)J1 (x) +
2J1 (x)2 ≥ 2J0 (x) J0 (x) − 21 > 0.
10


 Sp(2): From (4) with n = 2 and 2β = ix, using Ik (ix) = ik Jk (x),


2
ZSp(2) (ir) = J0 (x) + J2 (x) J0 (x) − J4 (x) + J1 (x) + J3 (x) .
2
4
By the Bessel recurrence Jν−1 (x)+Jν+1 (x) = 2ν
x Jν (x), we have J0 +J2 = x J1 , J1 +J3 = x J2 ,
and J0 − J4 = (J0 + J2 ) − (J2 + J4 ) = x2 J1 − x6 J3 . Substituting J3 = x4 J2 − J1 yields


 16
3
4 2
2
2
2
ZSp(2) (ir) = 2 J1 − 3J1 J3 + 4J2 = 2 J1 (x) − J1 (x)J2 (x) + J2 (x) ,
x
x
x

proving the identity in (30). For x > 23 , completing the square gives
J1 (x)2 −

i
2
3
1 h
J1 (x)J2 (x) + J2 (x)2 = 2 2xJ1 (x) − 3J2 (x) + (4x2 − 9)J2 (x)2 > 0,
x
4x

since 4x2 − 9 > 0 and (J1 (x), J2 (x)) ̸= (0, 0) (as J1′ (x) = x1 J1 (x) − J2 (x) and J1 solves
Bessel’s second-order ODE). For 0 < x ≤ 32 , expand
∞

J1 (x) −

X
3
J2 (x) =
(−1)k ak (x),
x
k=0

ak (x) :=

(x/2)2k+1 2k + 1
·
> 0.
k!(k + 1)! 2(k + 2)

For every k ≥ 0 and every x ∈ (0, 3/2], the ratio of consecutive terms satisfies
x2 (2k + 3)
9(2k + 3)
ak+1 (x)
=
≤
< 1,
ak (x)
4(k + 1)(k + 3)(2k + 1)
16(k + 1)(k + 3)(2k + 1)
because 16(k + 1)(k + 3)(2k + 1) ≥ 48(2k + 1) > 9(2k + 3) for all k ≥ 0. By the Leibniz
alternating-series criterion,
J1 (x) −

3
x x3
x(4 − x2 )
J2 (x) ≥ a0 (x) − a1 (x) = −
=
>0
x
8 32
32


x ∈ (0, 3/2] .

2

x
x
2 3
2
Likewise,
2 (1− 8 ) > 0 on (0, 3/2], so J1 (x) − x J1 (x)J2 (x)+J2 (x) = J1 (x) J1 (x)−
 J1 (x) ≥
3
2
x J2 (x) + J2 (x) > 0.

Part (c). The existence of complex zeros outside iR for U(2), O(2), SO(4), and Sp(2) follows
abstractly from Corollary 5.2 below; quantitative localization and uniqueness of a lowest firstquadrant zero within a box of half-width 10−25 strictly inside {Re β > 0, Im β > 0} is certified
via the 2D complex Krawczyk interval operator in Section 7 (Table 2). Combining part (b) with
Theorems 3.1, 4.1, and 6.2 establishes the stated four-way compatibility between imaginary-axis
zero-freeness or oscillation and susceptibility behavior.
By contrast, full Lee–Yang confinement (all complex zeros lying on iR) is far more restrictive
and follows immediately by combining Theorem 3.1 with Hadamard factorization [18].
Corollary 5.2 (Lee–Yang imaginary-axis confinement for nontrivial classical groups). Let G be
any nontrivial classical compact group in the five families: U(N ), O(N ) (N ≥ 1), Sp(n) (n ≥ 1),
or SO(N ), SU(N ) (N ≥ 2). (The trivial groups SO(1) = SU(1) = {1} have zero-free partition
function Z(β) = eβ .) Then all complex zeros of ZG (β) lie on the imaginary axis iR if and only
if G is one of the rank-one groups O(1), U(1) ∼
= SO(2), or SU(2) ∼
= Sp(1). In particular, full
G
Lee–Yang confinement always implies κ4 (0) < 0 (and hence local GHS concavity on (0, ε)), so it
is strictly incompatible with det U = 1 GHS breakdown.

11


Proof. For the rank-one groups, ZO(1) (β) = cosh β has zeros iπ
2 (2k + 1) ∈ iR, while ZU(1) (β) =
I0 (β) = J0 (iβ), ZSO(2) (β) = I0 (2β), and ZSU(2) (β) = β −1 I1 (2β) have all zeros purely imaginary
because the Bessel functions Jν (z) (ν > −1) have exclusively real zeros.
Conversely, suppose all zeros of ZG (β) lie on iR for a nontrivial group G in the list. Since
| Re Tr U | ≤ d on G ⊂ U(d), |ZG (β)| ≤ ed|β| , so ZG is an entire function of exponential type (order
′ (0) = 0. Any zero iy ∈ iR (y > 0)
at most 1) with real Taylor coefficients, ZG (0) = 1, and ZG
k
k
occurs together with its conjugate −iyk with equal multiplicity. By Hadamard’s factorization
theorem,



2
Y
X
β
yk > 0,
ZG (β) = ecβ
1+ 2
yk−2 < ∞ ,
yk
k≥1

k≥1

′ (0) = 0 forces c = 0 (hence Z is even). Taking logarithms near β = 0 gives
where ZG
G





2
X
X
X 
1
β
yk−2  β 2 − 
yk−4  β 4 + O(β 6 ),
ln ZG (β) =
ln 1 + 2 = 
2
yk
k≥1

k≥1

k≥1

P
P
−2
−4
G
G
G
so κG
2 (0) = 2
k≥1 yk , κ3 (0) = 0, and κ4 (0) = −12
k≥1 yk . Since G is nontrivial, κ2 (0) =
G
G
2
VarG,0 (XG ) > 0, so the zero set is nonempty and κG
4 (0) < 0 (hence κ3 (β) = κ4 (0)β + O(β ) < 0
G
for small β > 0). By Theorem 3.1, every higher-rank group violates κG
3 (0) = 0 and κ4 (0) < 0:
G
G
SO(3) and SU(3) have κ3 (0) > 0, SO(4) and SU(4) have κ4 (0) > 0, and every U(N ≥ 2),
Sp(n ≥ 2), O(N ≥ 2), SO(N ≥ 5), and SU(N ≥ 5) has κG
4 (0) = 0. Hence no higher-rank classical
group has all zeros confined to iR.

6

Morse–Bott Imaginary-Axis Asymptotic Parity Classification

We now explain Rthe parity dichotomy observed across higher ranks by analyzing the oscillatory integral ZG (ir) = G eirfG (U ) dU (r → +∞, fG (U ) := Re Tr U ) via parameter-dependent (fibrewise)
Morse–Bott stationary phase [12, Theorem 7.7.6].
Lemma 6.1 (Critical manifolds and exact Hessian of fG ). Let G ∈ {U(N ), Sp(n), O(N ), SO(2n)}
with Lie algebra g consisting of skew-Hermitian matrices of the corresponding real, complex, or
quaternionic type.
(a) A matrix U ∈ G is a critical point of fG if and only if U ∗ = U , i.e., U 2 = I. Thus the
critical set of fG is the finite disjoint union of involutive Grassmannians
Mp,q = {U ∈ G : U 2 = I, mult(+1) = p, mult(−1) = q},
where for Sp(n) = USp(2n) the integers (p, q) with p + q = n denote quaternionic eigenvalue
multiplicities (corresponding to complex multiplicities 2p, 2q in C2n ).
(b) At U = diag(Ip , −Iq ) ∈ Mp,q (noting that for G = SO(2n) with p, q ≥ 1, every involution
in Mp,q is conjugate to diag(Ip , −Iq ) inside SO(2n) itself, since negating one eigenvector
reverses
matrix’s determinant), write any X ∈ g in (p, q) block form
 the conjugating

A
B
X=
with A ∈ gp , D ∈ gq . Then
−B ∗ D
HessU (fG )(X, X) =

d2
Re Tr(U esX ) = − Tr(A∗ A) + Tr(D∗ D).
ds2 s=0

(31)

In particular, ker HessU (fG ) = {A = 0, D = 0} = TU Mp,q , so every Mp,q is a nondegenerate
Morse–Bott critical submanifold of normal codimension d⊥ (p, q) = dim gp + dim gq and
normal Hessian signature σ(p, q) = n+ − n− = dim gq − dim gp .
12


d
Proof. For X ∈ g, ds
Re Tr(U esX ) = Re Tr(U X) = 12 Tr((U − U ∗ )X) (using X ∗ = −X).
s=0
∗
Since U − U ∈ g for all four groups (for U(N ), O(N ), SO(2n) skew-Hermiticity is immediate,
and for U ∈ Sp(n) satisfying U T JU = J we have U ∗ = U −1 , so (U − U ∗ )T J + J(U − U ∗ ) =
U T J − U −T J + JU − JU −1 = JU −1 − JU + JU − JU −1 = 0), Re Tr(U X) = 0 for all X ∈ g
holds if and only if U = U ∗ , i.e., U 2 = I. At U = diag(Ip , −Iq ), expanding U esX = U (I +
2
sX + s2 X 2 + O(s3 )) gives HessU (fG )(X, X) = Re Tr(U X 2 ). Computing the diagonal blocks


A2 − BB ∗
AB + BD
2
of X =
and using A2 = −A∗ A, D2 = −D∗ D, the off-diagonal
−B ∗ A − DB ∗ −B ∗ B + D2
− Tr(B ∗ B) and + Tr(B ∗ B) terms cancel identically:

Re Tr(U X 2 ) = Re Tr(A2 − BB ∗ ) − Re Tr(−B ∗ B + D2 ) = − Tr(A∗ A) + Tr(D∗ D),
proving (31). Since the tangent space to the conjugacy orbit Mp,q at U consists precisely of
commutators [X, U ] (A = D = 0), ker HessU (fG ) = TU Mp,q , with negative eigenspace gp and
positive eigenspace gq .
Theorem 6.2 (Morse–Bott imaginary-axis asymptotic parity classification). As r → +∞, the
leading asymptotic behavior of ZG (ir) across G ∈ {U(N ), Sp(n), SO(2n), O(N )} splits into two
complementary classes:
(a) Balanced (non-oscillatory positive) class: G ∈ {U(2m), Sp(2m), SO(4m), O(2m) : m ≥ 1}.
Each group contains a unique minimal-codimension critical manifold Mbal with p = q
(Tr U = 0) and zero Hessian signature σ = 0. Consequently, there exists a strictly positive
constant CG > 0 such that


CG r−d⊥ (G)/2 1 + O(r−1 ) ,
G ∈ {U(2m), Sp(2m), SO(4m)},
ZG (ir) =
(32)

CG r−d⊥ (G)/2 1 + O(r−1/2 ) , G = O(2m),
where the O(r−1/2 ) relative remainder for O(2m) arises from the opposite-determinant coset
(and is generically sharp, contributing an oscillating O(r−1/2 ) correction as illustrated by
O(2) below), and the exact half-codimension decay exponents d⊥ (G)/2 are:
d⊥ (U(2m))
= m2 ,
2
d⊥ (SO(4m))
= 2m2 − m,
2

d⊥ (Sp(2m))
= 2m2 + m,
2
 
d⊥ (O(2m))
m
=
.
2
2

In the degenerate case O(2) (m = 1), d⊥ = 0 because Tr U ≡ 0 on the entire coset O− (2),
giving ZO(2) (ir) = 12 + 12 J0 (2r) = 12 (1 + O(r−1/2 )). In particular, every group in the balanced
class has at most finitely many zeros on iR.
(b) Unbalanced (oscillatory) class: G ∈ {U(2m+1), Sp(2m+1), SO(4m+2), O(2m+1) : m ≥ 0}.
Every group in this class contains −I, so ZG (ir) is real-valued for all r ∈ R. No balanced
involution exists in G (for SO(4m + 2), det diag(I2m+1 , −I2m+1 ) = (−1)2m+1 = −1 ∈
/
SO(4m + 2)). The minimal-codimension critical set consists of a conjugate pair M+ ⊔ M−
with Tr U = ±cG (cG = 1 for U(2m+1), O(2m+1); cG = 2 for Sp(2m+1), SO(4m+2)), equal
codimension d⊥ (G), and opposite signatures ±σG , where σG := σ(M+ ) = dim gq − dim gp ≤
0 (p > q on M+ ). Consequently,


π 
ZG (ir) = 2CG r−d⊥ (G)/2 cos cG r + σG + O r−d⊥ (G)/2−1
(r → +∞)
(33)
4
with CG > 0 (and in the degenerate case O(1) with d⊥ = 0, ZO(1) (ir) = cos r exactly with
zero remainder). Thus ZG (ir) changes sign infinitely often and possesses infinitely many
zeros on iR.
13


Proof. Equip G with its bi-invariant Riemannian metric induced by the Frobenius inner product
⟨X, Y ⟩ = Re Tr(X ∗ Y ) on g, so that normalized Haar measure satisfies dU = vol(G)−1 dvolG . By
compactness of G and smoothness of each conjugacy orbit Mp,q , the Riemannian exponential
map from the normal bundle N Mp,q provides a G-equivariant tubular neighborhood Up,q ∼
=
{(U, v) ∈ N Mp,q : ∥v∥ < δ} of uniform radius δ > 0 (disjoint across distinct (p, q)), on which
dvolG = J(U, v) dv dvolMp,q with J(U, 0) = 1. Introducing a smooth partition of unity adapted
to {Up,q } and the critical-point-free complement (which contributes O(r−∞ ) by nonstationary
integration by parts), we apply the parameter-dependent stationary-phase theorem [12, Theorems
7.7.5–7.7.6] uniformly along the normal fibers v ∈ NU Mp,q (where Hess⊥ (fG ) is nondegenerate
with constant determinant and signature σ(p, q) by Lemma 6.1 and G-invariance, yielding an
asymptotic expansion in integer powers of r−1 along each fiber) and integrate over the compact
base Mp,q . Each component Mp,q contributes
vol(Mp,q )
Ip,q (r) =
vol(G)


2π
r

d⊥ (p,q)/2


π
| det Hess⊥ (fG )|−1/2 eir Tr(Up,q )+i 4 σ(p,q) 1 + O(r−1 ) .

Thus the leading asymptotic is governed by the components minimizing d⊥ (p, q) = dim gp +dim gq ,
and the relative remainder is O(r− min(1,∆d⊥ /2) ), where ∆d⊥ is the codimension gap to the nextsmallest critical strata. Because dim gp is strictly convex in p (dim u(p) = p2 , dim sp(p) = p(2p+1),
dim o(p) = 12 p(p − 1)), we compute both the minimal codimensions and the exact subleading gaps
∆d⊥ :
 On U(N ) (p + q = N ): d⊥ = p2 + q 2 . For N = 2m, the unique minimum is (m, m) with
d⊥ = 2m2 , Tr = 0, σ = 0, and next strata (m ± 1, m ∓ 1) have ∆d⊥ = 2 and Tr U = ±2
(contributing an oscillatory O(r−1 ) relative correction alongside the internal O(r−1 ) term).
For N = 2m + 1, the minimal pair (m + 1, m) and (m, m + 1) has Tr = ±1, while the next
strata (m + 2, m − 1) and (m − 1, m + 2) have ∆d⊥ = 4 (relative error O(r−1 )).
 On Sp(n) (p + q = n quaternionic eigenvalues, Tr U = 2(p − q)): d⊥ = p(2p + 1) + q(2q + 1).
For n = 2m, unique minimum (m, m) with d⊥ = 4m2 + 2m, Tr = 0, σ = 0, and next strata
(m ± 1, m ∓ 1) have ∆d⊥ = 4 and Tr U = ±4 (an oscillatory O(r−2 ) subleading stratum,
leaving the internal O(r−1 ) relative error from Mm,m ). For n = 2m + 1, minimal pair
(m + 1, m), (m, m + 1) has Tr = ±2, and next strata (m + 2, m − 1), (m − 1, m + 2) have
∆d⊥ = 8 (relative error O(r−1 )).
 On SO(2n) (p + q = 2n, q even since det diag(Ip , −Iq ) = (−1)q = +1): d⊥ = p(p−1)+q(q−1)
.
2
For 2n = 4m, unique minimum (2m, 2m) with d⊥ = 4m2 − 2m, Tr = 0, σ = 0, and next
even-parity strata (2m ± 2, 2m ∓ 2) have ∆d⊥ = 4 (relative error O(r−1 )). For 2n = 4m + 2,
q = 2m + 1 is forbidden, so the minimal pair (2m + 2, 2m), (2m, 2m + 2) has Tr = ±2, and
for m ≥ 1 the next even-parity strata (2m + 4, 2m − 2), (2m − 2, 2m + 4) have ∆d⊥ = 8
(relative error O(r−1 ); m = 0 is SO(2) with no further strata).
 On O(N ) (p + q = N , q unrestricted):
d⊥ = p(p−1)+q(q−1)
. For N = 2m, unique minimum
2

(m, m) with d⊥ = m(m − 1) = 2 m
,
Tr
=
0,
σ
=
0;
this
balanced Grassmannian lies in
2
O+ (2m) = SO(2m) when m is even and in O− (2m) when m is odd, while the oppositedeterminant strata (m ± 1, m ∓ 1) have d⊥ = m(m − 1) + 1 (∆d⊥ = 1), yielding the O(r−1/2 )
relative remainder bound in (32). For N = 2m + 1, minimal pair (m + 1, m), (m, m + 1)
has Tr = ±1, and next strata (m + 2, m − 1), (m − 1, m + 2) have ∆d⊥ = 2 (relative error
O(r−1 )).
π

In case (a), both phases
eir·0 and ei 4 ·0 equal +1, yielding (32) with CG > 0. In case (b), −I ∈ G
R
ensures ZG (ir) = G cos(r Re Tr U ) dU ∈ R, and adding the complex-conjugate contributions of
M+ and M− with ∆d⊥ ≥ 2 yields (33), whose cosine factor changes sign infinitely many times
as r → +∞ (hence infinitely many real zeros by the intermediate value theorem).
14


Remark 6.3 (Leading constants and SU(N
q)). For the low-rank balanced groups of Theorem 5.1(b),

2
νπ
π
−3/2 ) directly into (27)–(30)
πx cos(x − 2 − 4 ) + O(x
yields the leading constants CU(2) = π2 , CO(2) = 12 , CSO(4) = π2 , CSp(2) = π4 , and via (7),
CO(4) = 12 CSO(4) = π1 and CO(6) = 12 CSp(2) = π2 . Because O(2m) carries an oscillating O(r−1/2 )

inserting Hankel’s asymptotic Jν (x) =

subleading correction from its opposite-determinant coset (Theorem 6.2(a)), finite-r diagnostics
such as r3 ZO(6) (ir) at r = 100, 200 oscillate around 2/π ≈ 0.6366 with amplitude O(r−1/2 ) (and
similarly ZO(2) (ir) = 12 + 12 J0 (2r) oscillates around 1/2). On SU(N ), −I ∈ SU(N ) only when N
is even, and the trace-zero condition Tr X = 0 on su(N ) enlarges the critical set of Re Tr U to
{U ∈ SU(N ) : U − U ∗ ∈ iR · I}. For N = 4k, the balanced matrices Uθ = diag(eiθ I2k , −e−iθ I2k )
satisfy Uθ − Uθ∗ = (2i sin θ)I4k and Re Tr Uθ = 0, forming a smooth open stratum (θ ̸≡ ±π/2
(mod π)) of dimension 8k 2 + 1 and codimension 8k 2 − 2 (d⊥ /2 = 3 for SU(4)); however, the
transverse Hessian degenerates at the scalar points U±π/2 = ±iI4k , so extracting full SU(4k)
asymptotics and confirming dominance over all other critical strata requires a separate degeneratephase analysis.

7

Four-Layer Verification Architecture and Quantitative Tables

All analytical proofs reside in Sections 3–6 and Appendix A. To independently audit the finite-rank
power series, high-precision enclosures, and integer-arithmetic counterparts of selected discrete
proof steps, our public MIT repository implements four verification layers with explicit scope
boundaries (raising explicit RuntimeError exceptions rather than bare assert statements so
checks remain active under python -O):
1. Layer 1: Zero-float exact Q/Z series certification (src/verify zero float.py).
Enforces strict AST=(0,0,0) (zero float literals, zero float() calls, zero floating-point
imports). Evaluates exact truncated determinants and logarithms in Q[β]/(β D+1 ) directly
from (3)–(8), verifying Theorem 3.1 for U(1–4), Sp(1–3), O(1–4) (negative Catalan numbers
−2, −5, −14, −42), SO(3–6), and SU(3–6) (plus exact series agreement SU(2) = Sp(1)
through degree 8), all six Baik–Rains factorizations through degree 10, the cylindrical
Bessel–Toda equation (18), Szegő’s identity, the discrete Painlevé II equation (16) and
(1)
Ablowitz–Ladik flow (17) directly from rN = DN /DN for N = 1–3, the Riccati equations
(24), and all four Bessel quadratic forms (27)–(30) through degree 12 (plus a dimensionarithmetic consistency check of the Morse–Bott exponents in Theorem 6.2).
2. Layer 2: 65-digit outward-rounded interval enclosures and separated diagnostics
(src/hp certify.py). Separates Section A (mpmath.iv at 65 decimal digits using selfcontained Taylor Bessel enclosures with geometric tail intervals, Hadamard/geometric
Fourier-tail bounds with ratio ρ < 0.1 for SU(N ), and exact analytic row-multilinear
determinant derivatives, zero finite differences) from Section B (pointwise mpmath.mp
diagnostics for peak coordinates β∗ (G) and large-r Morse–Bott scaling). Section A provides
rigorous interval proofs of two finite statements: (i) interior susceptibility excess κG
2 (βwit ) >
κG
(0)
at
decimal
witness
couplings
enclosed
via
iv.mpf
for
SO(3–6)
and
SU(3–5)
(Table 1),
2
and (ii) existence and uniqueness of an off-axis complex zero inside a box of half-width 10−25
strictly within {Re β > 0, Im β > 0} for U(2), O(2), SO(4), and Sp(2) via the 2D complex
Krawczyk operator on rectangular complex intervals (valid because rectangular hulls of f ′ (B)
are convex; Table 2). Section A also performs non-circular finite-grid interval consistency
checks of Theorem 4.1(a)–(c) at 16 sample points (N = 1–4, β ∈ {0.5, 1.5, 3, 6}, computing
(1)
′ directly without invoking (23) or
rN = DN /DN and its analytic quotient derivative rN
square roots, together with an interval residual-containment consistency check |res| < 10−45
of Szegő’s identity) and at 2 sample points (n = 1, 2) for the dual-group sum law.

15


1.4
1.2
1.0
0.8
0.6
0.4
0.2
0.0

(b) Monotonicity rN(β) > 0 across βc = N

(c) Imaginary-axis parity positivity vs. oscillation

0

1.0

U(2)
Sp(2)
O(3)

Scaled partition function rd ⟂ /2ZG(ir)

SO(3)
SO(4)
SU(3)
SU(4)

Verblunsky coefficient rN(β)

Normalized susceptibility κ2G(β)/κ2G(0)

(a) det U = 1 susceptibility peak dichotomy

0.8
0.6
0.4
r1 (β ) (N = 1 )

0.2

r2 (β ) (N = 2 )
r3 (β ) (N = 3 )

0

1

2

3

Coupling β

4

5

0.0

r4 (β ) (N = 4 )

0

1

2

3

4

Coupling β

5

6

7

1.5
1.0
0.5
0.0
rZSO(4)(ir)
rZU(2)(ir)

r 1/2ZU(1)(ir) (osc.)

−1.0
8

→ 4/π
→ 2/π
→ 2/π

r 3ZSp(2)(ir)

−0.5

1 r 7/2 Z
SO(6) (ir)
4

2

4

6

8

10

Imaginary coupling r (β = ir)

12

(osc.)

14

Figure
1: Overview of the classical-group dichotomies under the normalization ZG (β) =
R
G
exp(β
Re Tr U ) dU . (a) Normalized susceptibility κG
2 (β)/κ2 (0): SO(3, 4) and SU(3, 4) rise
G
above 1 to baryon-induced peaks (Corollary 3.2(a)), whereas U(2) stays strictly below 1 globally
(Theorem 4.1(b)) and Sp(2), O(3) are proved strictly below 1 near β = 0 (Corollary 3.2(b)) and stay
strictly below 1 numerically across [0, 10]. (b) U(N ) Verblunsky coefficients rN (β) = ⟨det U ⟩U(N ),β
(N = 1–4), strictly increasing across the finite-N Gross–Witten–Wadia crossover βc = N (Theorem 4.1(a)). (c) Scaled imaginary-axis partition functions rd⊥ /2 ZG (ir) contrasting strictly positive
non-oscillatory balanced groups (Sp(2), SO(4), U(2)) against sign-changing unbalanced groups
(U(1), SO(6)) (Theorems 5.1–6.2).
3. Layer 3: Automated regression suite (tests/test suite.py). Runs under pytest
-W error (8 tests passing), enforcing AST=(0,0,0), bit-exact regeneration of both JSON
certificate artifacts, and independent imaginary-axis positivity grid checks.
4. Layer 4: Pure-Init Lean 4.36.0 integer-arithmetic counterparts. The library
in lean/ compiles with warningAsError enabled and no Mathlib dependency. All 34
public declarations (including auxiliary lemmas) are audited by AuditAxioms.lean and
check axioms.py; they depend solely on propext and Quot.sound, with no sorryAx,
Classical.choice, or native decide. As summarized in Table 3, the Lean suite formalizes
integer and natural-number counterparts of discrete algebraic and combinatorial steps

supporting Sections 3–6: Pascal absorption and Catalan divisibility (n + 1)Cn = 2n
n ,
the SO(N )/SU(N ) degree-(N + 2) numerator cancellations and N + 2 < 2N , cleareddenominator polynomial SOS decompositions for SO(4) and Sp(2) (which hold over R as
polynomial identities, whereas the Lean positivity and Riccati-cancellation corollaries carry
integer hypotheses and are formally stated over Z), the universal Sp(2) alternating-series
ratio inequality, centrosymmetric Toeplitz factorizations for m = 1, 2, and the Lie-algebra
codimension and subleading-gap arithmetic for Theorem 6.2. All representation-theoretic,
real-analytic, and asymptotic steps (Schur selection rules, hook-length evaluations, generalm block-diagonalization, ODE uniqueness, Hessian geometry, and stationary phase) are
proved mathematically in Sections 3–6 and Appendix A rather than in Lean.

A

Self-Contained OPUC Derivation of the Verblunsky–Toda
Equations

R 2π
dθ
For β > 0, let ⟨f, g⟩ := 0 f (eiθ )g(eiθ ) eβ cos θ 2π
and let ΦN (z) = z N + · · · + ΦN (0) be the
monic orthogonal polynomials with reversed polynomials Φ∗N (z) := z N ΦN (z −1 ) (real coefficients
because eβ cos θ is even). Expanding Heine’s determinant formula [21] at z = 0 gives ΦN (0) =
(1)
(−1)N DN (β)/DN (β) = (−1)N rN (β) for all N ≥ 1 (with r0 ≡ 1). Thus the standard Verblunsky
coefficients αN −1 = −ΦN (0) satisfy αN −1 = (−1)N −1 rN , and Szegő’s forward and reverse
16


Table 1: Exact leading non-Gaussian cumulants (Theorem 3.1) and certified susceptibility excess
at nearby rational witness couplings βwit (12-digit truncations of width-< 10−23 outward-rounded
G
G
enclosures, shown both as raw κG
2 (βwit ) and normalized excess ratio κ2 (βwit )/κ2 (0)) compared
with pointwise mpmath.mp peak diagnostics for SO(3–6) and SU(3–5). (For SU(5), the rational
witness βwit = 3.08 lies slightly right of the diagnosed peak β∗ ≈ 2.9994.)
Group κG
2 (0) (κN , κN +2 ) βwit
SO(3)
SO(4)
SO(5)
SO(6)
SU(3)
SU(4)
SU(5)

(+1, −4)
(+1, −5)
(+1, −6)
(+1, −7)
5
(+ 41 , − 16
)
1
3
(+ 8 , − 16
)
1
7
(+ 16
, − 64
)

1
1
1
1
1/2
1/2
1/2

0.67
1.18
1.68
2.08
1.15
2.08
3.08

κG
2 (βwit )
κG
2 (0)

Cert. IV κG
2 (βwit )

Cert. IV

1.429119878000 . . .
1.307391063262 . . .
1.246833345089 . . .
1.208434215238 . . .
0.690559825907 . . .
0.625343777673 . . .
0.593815642925 . . .

1.429119878000 . . .
1.307391063262 . . .
1.246833345089 . . .
1.208434215238 . . .
1.381119651814 . . .
1.250687555347 . . .
1.187631285850 . . .

Diag. β∗ (G) Diag.
0.653173
1.156200
1.651265
2.144226
1.159700
2.080804
2.999403

κG
2 (β∗ )
κG
2 (0)

1.429488
1.307784
1.247211
1.209765
1.381154
1.250688
1.188330

Table 2: 2D Krawczyk-certified off-axis complex zeros (unique in boxes of half-width 10−25 inside
{Re β > 0, Im β > 0}; 12-digit truncations) and leading constants for balanced zero-free groups
(Theorems 5.1–6.2).
Group

Sign on iR

Certified off-axis zero β0

d⊥ /2

Exact CG

Diag. rd⊥ /2 ZG (ir) (r = 200)

U(2)
O(2)
SO(4)
Sp(2)

> 0 ∀r ∈ R
> 0 ∀r ∈ R
> 0 ∀r ∈ R
> 0 ∀r ∈ R

1.279602540299 + 2.980382414790 i
0.786560730670 + 1.870815038683 i
1.215866882732 + 1.695837728209 i
1.096881072393 + 2.474394450079 i

1
0
1
3

2/π ≈ 0.636620
1/2 = 0.500000
2/π ≈ 0.636620
4/π ≈ 1.273240

0.637459
0.480587
0.636618
1.273236

recurrences [21, Theorem 1.5.2] read
ΦN +1 (z) = zΦN (z) + (−1)N +1 rN +1 Φ∗N (z),

Φ∗N (z) = Φ∗N −1 (z) + (−1)N rN zΦN −1 (z), (34)

2 (h := ⟨Φ , Φ ⟩ = D
with norm ratio hN /hN −1 = 1 − rN
N
N
N
N +1 /DN ).
∗
N
From (34), ⟨ΦN , ΦN ⟩ = (−1) rN hN (since Φ∗N = 1 + · · · + (−1)N rN z N and ΦN ⊥ z k for
k < N ). Also zΦN = ΦN +1 + (−1)N rN +1 Φ∗N implies immediately:

⟨zΦN , Φ∗N ⟩ = (−1)N rN +1 hN ,

(35)

⟨zΦN , ΦN ⟩ = (−1)N rN +1 ⟨Φ∗N , ΦN ⟩ = rN rN +1 hN .

(36)

2 )Φ∗
N
Eliminating zΦN −1 between the two equations of (34) gives Φ∗N = (1 − rN
N −1 + (−1) rN ΦN .
Pairing z −1 ΦN = ΦN −1 + (−1)N rN z −1 Φ∗N −1 with Φ∗N and substituting the inner product
⟨z −1 Φ∗N −1 , Φ∗N −1 ⟩ = ⟨ΦN −1 , zΦN −1 ⟩ = rN −1 rN hN −1 together with (36) yields

2
2
2
⟨z −1 ΦN , Φ∗N ⟩ = (1 − rN
) (−1)N −1 rN −1 hN −1 + (−1)N rN
rN −1 hN −1 + (−1)N rN
rN +1 hN
2
2
= (−1)N −1 (1 − rN
)rN −1 hN + (−1)N rN
rN +1 hN .

(37)

 dθ
R 2π d
Discrete Painlevé II (16). Integrating 0 = 0 dθ
ΦN (eiθ )Φ∗N (e−iθ )eβ cos θ 2π
by parts, using
iβ
d
iθ
′
−1
dθ f (e ) = izf (z) and −β sin θ = 2 (z − z ), gives
⟨zΦ′N , Φ∗N ⟩ − ⟨ΦN , z(Φ∗N )′ ⟩ +


β
⟨zΦN , Φ∗N ⟩ − ⟨z −1 ΦN , Φ∗N ⟩ = 0.
2

Here ⟨zΦ′N , Φ∗N ⟩ = 0 (since zΦ′N has degree N with zero constant term and Φ∗N ⊥ z 1 , . . . , z N ),
while ⟨ΦN , z(Φ∗N )′ ⟩ = N (−1)N rN hN (since z(Φ∗N )′ = N (−1)N rN z N + deg ≤ N − 1). Subtracting
2 )(r
N
(37) from (35) gives (−1)N (1 − rN
N +1 + rN −1 )hN . Dividing by (−1) hN ̸= 0 yields (16).
Ablowitz–Ladik (17). Differentiating hN = ⟨ΦN , ΦN ⟩ with respect to β (using ∂β ΦN ⊥ ΦN
and ∂β wβ = 12 (z + z −1 )wβ ) gives h′N = ⟨zΦN , ΦN ⟩ = rN rN +1 hN by (36). Differentiating
17


Table 3: Summary of the 34 pure-Init Lean 4.36.0 declarations (audited axiom-clean under
{propext, Quot.sound}, zero Classical.choice).
Module

Key Declarations (Count)

Discrete Identity Formalized

CumulantCombinatorics

binom absorption,
catalan mul eq binom,
catalan succ pos,
so second cumulant cancellation,
su second cumulant cancellation,
baryon degree separation (11)

Pascal absorption,
 Catalan divisibility
(n + 1)Cn = 2n
, CN +1 > 0, integer
n
numerator cancellations for
SO(N )/SU(N )
κN +2
, and N + 2 < 2N (N ≥ 3).

BesselQuadraticSOS

so4 quadratic sos,
so4 quadratic pos,
sp2 quadratic sos,
sp2 quadratic pos,
sp2 alternating ratio lt one,
bessel riccati cancellation,
bessel riccati third deriv neg,
verblunsky second deriv pos (11)

Cleared-denominator polynomial SOS
identities (with integer-typed positivity
lemmas over Z), universal Leibniz ratio
bound ∀k, Bessel–Riccati
third-derivative algebraic cancellation
′′
over Z, and integer sign of rN
(β0 ).

ParityAndMorseBott

centrosymmetric det2,
Centrosymmetric Toeplitz factorizations
centrosymmetric det4,
for m = 1, 2 in Z[a0 , . . . , a3 ], Lie-algebra
dimension arithmetic and subleading
codim UN balanced,
codim Spn balanced,
codimension gaps (2, 4, 4, 1), and
(−1)n = 1 ⇐⇒ 2 | n.
codim SO4m balanced,
codim O2m balanced,
codim UN subleading gap,
codim Spn subleading gap,
codim SO4m subleading gap,
codim O2m subleading gap,
balanced involution det parity (12)

′ h
⟨ΦN , Φ∗N ⟩ = (−1)N rN hN with respect to β and noting ⟨∂β ΦN , Φ∗N ⟩ = ⟨ΦN , ∂β Φ∗N ⟩ = (−1)N rN
N
yields

1
′
2
′
(−1)N (rN
+ rN
rN +1 )hN = 2(−1)N rN
hN + ⟨zΦN , Φ∗N ⟩ + ⟨z −1 ΦN , Φ∗N ⟩ .
2
′ gives (17).
Adding (35) and (37), dividing by (−1)N hN , and solving for rN
Q −1
′
Cylindrical Bessel–Toda (18). Since DN = N
k=0 hk and (ln hk ) = rk rk+1 , we have uN (β) =
P
N −1
′
(ln DN ) =
k=0 rk rk+1 . For k = 0, r0 ≡ 1 together with (16) and (17) at N = 1 gives
1
′
(r0 r1 ) + β r0 r1 = r1′ + β1 r1 = 1 − r12 = r02 − r12 . For k ≥ 1, using (16) at indices k + 1 and k to
k
1
1
2
2
rewrite β1 rk rk+1 = k+1
β rk rk+1 − β rk rk+1 = 2 (1 − rk+1 )(rk+2 + rk )rk − 2 (1 − rk )(rk+1 + rk−1 )rk+1
2 )(r − r
and adding (rk rk+1 )′ = 12 (1 − rk2 )(rk−1 − rk+1 )rk+1 + 12 (1 − rk+1
k
k+2 )rk from (17), the cross
terms cancel identically:

(rk rk+1 )′ +

1
2
2
2
rk rk+1 = (1 − rk+1
)rk2 − (1 − rk2 )rk+1
= rk2 − rk+1
.
β

2 = 1 − r (β)2 , proving (18).
Summing k = 0, . . . , N − 1 telescopes to u′N (β) + β1 uN (β) = r02 − rN
N

Data and Code Availability
All verification scripts, JSON certificate artifacts, the pure-Init Lean 4.36.0 formalization,
and the LaTeX source are openly available under the MIT license at https://github.com/
lluiseriksson/classical-group-cumulants-positivity.

18


References
[1] M. Adler and P. van Moerbeke. Integrals over classical groups, random permutations, Toda
and Toeplitz lattices. Communications on Pure and Applied Mathematics, 54(2):153–205,
2001.
[2] Jinho Baik, Percy Deift, and Kurt Johansson. On the distribution of the length of the longest
increasing subsequence of random permutations. Journal of the American Mathematical
Society, 12(4):1119–1178, 1999.
[3] Jinho Baik and Eric M. Rains. Algebraic aspects of increasing subsequences. Duke Mathematical Journal, 109(1):1–65, 2001.
[4] Itzhak Bars and Frederic Green. Complete integration of U(n) lattice gauge theory in a
large-n limit. Physical Review D, 20(12):3311–3330, 1979.
[5] Richard Brower, Paolo Rossi, and Chung-I Tan. The external field problem for QCD. Nuclear
Physics B, 190(4):699–718, 1981.
[6] Persi Diaconis and Mehrdad Shahshahani. On the eigenvalues of random matrices. Journal
of Applied Probability, 31(A):49–62, 1994.
[7] François Dunlop and Charles M. Newman. Multicomponent field theories and classical
rotators. Communications in Mathematical Physics, 44(3):223–235, 1975.
[8] P. J. Forrester and N. S. Witte. Discrete Painlevé equations and random matrix averages.
Nonlinearity, 16(6):1919–1944, 2003.
[9] Robert B. Griffiths, C. A. Hurst, and S. Sherman. Concavity of magnetization of an Ising
ferromagnet in a positive external field. Journal of Mathematical Physics, 11(3):790–795,
1970.
[10] David J. Gross and Edward Witten. Possible third-order phase transition in the large-n
lattice gauge theory. Physical Review D, 21(2):446–453, 1980.
[11] Masato Hisakado. Unitary matrix models and Painlevé III. Modern Physics Letters A,
11(38):3001–3010, 1996.
[12] Lars Hörmander. The Analysis of Linear Partial Differential Operators I. Springer-Verlag,
Berlin, 1983.
[13] C. P. Hughes and Zeév Rudnick. Mock-Gaussian behaviour for linear statistics of classical
compact groups. Journal of Physics A: Mathematical and General, 36(12):2919–2932, 2003.
[14] Kurt Johansson. On random matrices from the classical compact groups. Annals of
Mathematics, 145(3):519–545, 1997.
[15] Nicholas M. Katz and Peter Sarnak. Random Matrices, Frobenius Eigenvalues, and Monodromy, volume 45 of AMS Colloquium Publications. American Mathematical Society,
Providence, RI, 1999.
[16] T. D. Lee and C. N. Yang. Statistical theory of equations of state and phase transitions. II.
Lattice gas and Ising model. Physical Review, 87(3):410–419, 1952.
[17] I. G. Macdonald. Symmetric Functions and Hall Polynomials. Oxford University Press,
Oxford, 2nd edition, 1995.

19


[18] Charles M. Newman. Inequalities for Ising models and field theories which obey the Lee–Yang
theorem. Communications in Mathematical Physics, 41(1):1–9, 1975.
[19] Vipul Periwal and Danny Shevitz. Unitary-matrix models as exactly solvable string theories.
Physical Review Letters, 64(12):1326–1329, 1990.
[20] E. M. Rains. Increasing subsequences and the classical groups. The Electronic Journal of
Combinatorics, 5:R12, 1998.
[21] Barry Simon. Orthogonal Polynomials on the Unit Circle. Part 1: Classical Theory, volume 54
of AMS Colloquium Publications. American Mathematical Society, Providence, RI, 2005.
[22] Henry C. Simpson and Scott J. Spector. Some monotonicity results for ratios of modified
Bessel functions. Quarterly of Applied Mathematics, 42(1):95–98, 1984.
[23] Craig A. Tracy and Harold Widom. Random unitary matrices, permutations and Painlevé.
Communications in Mathematical Physics, 207(3):665–685, 1999.
[24] Spenta R. Wadia. n = ∞ phase transition in a class of exactly soluble model lattice gauge
theories. Physics Letters B, 93(4):403–410, 1980.

20

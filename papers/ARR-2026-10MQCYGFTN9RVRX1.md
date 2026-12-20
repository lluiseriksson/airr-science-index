# Quadratic Mixed-Unitary Rank Separation for Quantum Channels: Half-MUB Fourier Rigidity, Exact Attainment of r^2 - s + 1, and Exact Resolution M(3) = 5

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-10MQCYGFTN9RVRX1/](https://airr.science/papers/ARR-2026-10MQCYGFTN9RVRX1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-10MQCYGFTN9RVRX1/ARR-2026-10MQCYGFTN9RVRX1-v1.pdf](https://airr.science/papers/ARR-2026-10MQCYGFTN9RVRX1/ARR-2026-10MQCYGFTN9RVRX1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-10MQCYGFTN9RVRX1` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc73
- **AIRR-RATING-1.4 Screening:** 7.80/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202610mqcygftn9rvrx1.v1](https://n2t.net/ark:/77985/a1arr202610mqcygftn9rvrx1.v1)

## How to Cite

> Lluis Eriksson (2026). Quadratic Mixed-Unitary Rank Separation for Quantum Channels: Half-MUB Fourier Rigidity, Exact Attainment of r^2 - s + 1, and Exact Resolution M(3) = 5. AIRR.SCIENCE, ARR-2026-10MQCYGFTN9RVRX1 (v1). https://airr.science/papers/ARR-2026-10MQCYGFTN9RVRX1/

```bibtex
@article{arr_2026_10mqcygftn9rvrx1,
  author  = {Lluis Eriksson},
  title   = {{Quadratic Mixed-Unitary Rank Separation for Quantum Channels: Half-MUB Fourier Rigidity, Exact Attainment of r^2 - s + 1, and Exact Resolution M(3) = 5}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-10MQCYGFTN9RVRX1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-10MQCYGFTN9RVRX1/},
}
```

## Abstract

A quantum channel: M_n() M_n() is mixed-unitary if it admits a convex decomposition (X) = _j=1^N p_j U_j X U_j^* into unitary conjugations. Its mixed-unitary rank () is the minimum number N of unitaries required, while its Choi rank r = (J()) is the minimum number of arbitrary Kraus operators. Buscemi (2006) proved the quadratic upper bound () r^2, and Girard, Leung, Levick, Li, Paulsen, Poon, and Watrous (Comm. Math. Phys. 394, 2022) sharpened this to () r^2 - s + 1 r^2 - r + 1, where s = (_) is the dimension of the associated operator system, while exhibiting the first separations () > r with linear scaling () = 2r - 2 (ratio strictly below 2) and establishing the rank-3 bracket 4 6. We break the linear barrier, establish quadratic scaling of the mixed-unitary rank against the Choi rank, and completely resolve the Choi-rank-3 problem for all mixed-unitary quantum channels. First, using the extreme-difference cancellation mechanism on /n for every odd integer n 3, we state a Unique-Difference Fourier Rigidity Lemma: any unimodular vector v ^n whose discrete Fourier transform is supported inside a cyclic interval of length at most (n+1)/2 must be a pure character (| (v)| = 1), and show that the unique-difference mechanism itself breaks at (n+3)/2 (where every nonzero difference has multiplicity at least 3, with rigidity failing at n = 5). Second, for every odd prime p 3, we prove Half-MUB Unbiased-Vector Rigidity: the projective unimodular vectors in the column space of the dropped-row matrix A_p ^((p^2+1)/2) p built from (p+1)/2 Weyl-Heisenberg mutually unbiased bases (MUBs) are exclusively the p(p+1)/2 vectors of the complementary (p+1)/2 MUBs. Third, assigning explicit strictly ordered integer weights (with closed-form denominator W_p = p(p^2+3)/4) to those complementary MUBs yields an explicit correlation matrix C_p M_(p^2+1)/2((_p, p)) (with entries

## Full Text

AIRR.SCIENCE · ARR-2026-10MQCYGFTN9RVRX1 v1 [Mathematics] 20 Dec 2026

Quadratic Mixed-Unitary Rank Separation for
Quantum Channels: Half-MUB Fourier Rigidity,
Exact Attainment of r2 − s + 1, and Exact Resolution
M (3) = 5
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 18, 2026

Abstract
A quantum channel Φ : Mn (C) → Mn (C) is mixed-unitary if it admits a convex decomPN
position Φ(X) = j=1 pj Uj XUj∗ into unitary conjugations. Its mixed-unitary rank rMU (Φ)
is the minimum number N of unitaries required, while its Choi rank r = rank(J(Φ)) is
the minimum number of arbitrary Kraus operators. Buscemi (2006) proved the quadratic
upper bound rMU (Φ) ≤ r2 , and Girard, Leung, Levick, Li, Paulsen, Poon, and Watrous
(Comm. Math. Phys. 394, 2022) sharpened this to rMU (Φ) ≤ r2 − s + 1 ≤ r2 − r + 1, where
s = dim(SΦ ) is the dimension of the associated operator system, while exhibiting the first
separations rMU (Φ) > r with linear scaling rMU (Φ) = 2r − 2 (ratio strictly below 2) and
establishing the rank-3 bracket 4 ≤ max rMU ≤ 6.
We break the linear barrier, establish quadratic scaling of the mixed-unitary rank against
the Choi rank, and completely resolve the Choi-rank-3 problem for all mixed-unitary quantum
channels. First, using the extreme-difference cancellation mechanism on Z/nZ for every
odd integer n ≥ 3, we state a Unique-Difference Fourier Rigidity Lemma: any unimodular
vector v ∈ Tn whose discrete Fourier transform is supported inside a cyclic interval of
length at most (n + 1)/2 must be a pure character (| supp(b
v )| = 1), and show that the
unique-difference mechanism itself breaks at (n + 3)/2 (where every nonzero difference has
multiplicity at least 3, with rigidity failing at n = 5). Second, for every odd prime p ≥ 3, we
prove Half-MUB Unbiased-Vector Rigidity: the projective unimodular vectors in the column
ep ∈ C((p2 +1)/2)×p built from (p + 1)/2 Weyl-Heisenberg
space of the dropped-row matrix A
mutually unbiased bases (MUBs) are exclusively the p(p + 1)/2 vectors of the complementary
(p + 1)/2 MUBs. Third, assigning explicit strictly ordered integer weights (with closed-form
denominator Wp = p(p2 + 3)/4) to those complementary MUBs yields an explicit correlation
ep ∈ M(p2 +1)/2 (Q(ωp , √p)) (with entries in Q(ωp ) after Gauss-sum diagonal unitary
matrix C
congruence) whose Schur channel ΦCe satisfies
p

n=

p2 + 1
,
2

r = p,

s=

p2 + 1
,
2

ep ) =
rMU (ΦCe ) = rT (C
p

p2 + 1
= r2 − s + 1.
2

This proves quadratic separation maxrank(J(Φ))=r rMU (Φ) ≥ 12 r2 − O(r1.525 ) for all integers
r ≥ 3 (and strictly exceeding r2 /8 for every r ≥ 3), bracketing the asymptotic quadratic
constant in 12 ≤ lim inf r→∞ M (r)/r2 ≤ lim supr→∞ M (r)/r2 ≤ 1, and attaining the operatorsystem ceiling r2 − s + 1 with exact equality for every odd prime p ≥ 3. Fourth, at r = 4,
an explicit two-qubit Pauli MUB construction over the Gaussian rationals Q(i) attains
n = 10, r = 4, s = 10, and rMU (ΦCe ) = 7 = r2 − s + 1, beating the prior r = 4 record
4
of 6. Fifth, we resolve Girard et al.’s Choi-rank-3 bracket 4 ≤ M (3) ≤ 6 unconditionally
for all mixed-unitary quantum channels (Schur and non-Schur) in every finite dimension
n ≥ 2: we prove a standalone Three-Quadric Projective Connectedness Lemma showing that

1


the common zero locus Z(A, B, C) = {[v] ∈ CP2 : v ∗ Av = v ∗ Bv = v ∗ Cv = 0} of any three
3 × 3 Hermitian matrices has at most 3 connected components, and combine it with a selfcontained Kraus-to-operator-system reduction, a three-line Toeplitz-Hausdorff zero-diagonal
proof (s ≤ 3), and the Fenchel-Bunt theorem in R5 (s = 4) to prove the exact universal ceiling
e3 . All finite algebraic certificates are verified
M (3) = MSchur (3) = 5, attained at n = 5 by C
in zero-float cyclotomic and Gaussian-rational arithmetic (AST = (0, 0, 0)), and the finite
combinatorial, integer block-shift LP, two-qubit, p = 3 Eisenstein-integer, and three-quadric
polynomial-identity cores are mechanized in 31 pure-Init Lean 4.36.0 theorems with zero
sorry and zero Classical.choice (while the complex-analytic inverse DFT, topological
connectedness, Toeplitz-Hausdorff, and Fenchel-Bunt steps are proved in full in the text).

1

Introduction and Main Results

A completely positive trace-preserving map (quantum channel) Φ : Mn (C) → Mn (C) is called
mixed-unitary (or random-unitary) if it can be implemented by applying a random unitary gate
drawn from a finite ensemble,
Φ(X) =

N
X

pj Uj XUj∗ ,

Uj ∈ U (n),

j=1

pj > 0,

N
X

pj = 1.

(1)

j=1

Mixed-unitary channels arise throughout quantum error correction, quantum cryptography,
environment-assisted error mitigation, and operator-algebraic refinements of the quantum
Birkhoff theorem [6, 14, 8]. Two natural complexity invariants govern any mixed-unitary channel
Φ: its Choi rank r = rank(J(Φ)), equal to the minimum number of general Kraus operators
P
A1 , . . . , Ar ∈ Mn (C) representing Φ(X) = ra=1 Aa XA∗a , and its mixed-unitary rank rMU (Φ),
defined as the smallest integer N for which a decomposition (1) exists.
Clearly r ≤ rMU (Φ). Buscemi [6] established the general quadratic upper bound rMU (Φ) ≤ r2
(see also [14]). In a landmark study, Girard, Leung, Levick, Li, Paulsen, Poon, and Watrous [8]
tightened Buscemi’s bound in terms of the complex dimension s = dimC (SΦ ) of the operator
system SΦ = span{A∗a Ab : 1 ≤ a, b ≤ r} ⊆ Mn (C), proving in their Theorem 3 and Corollary 4
that
r ≤ rMU (Φ) ≤ r2 − s + 1 ≤ r2 − r + 1.
(2)
In their Theorem 5 they further proved that every channel Φ : Mn (C) → Mn (C) with dimC (SΦ ) ≤
3 is mixed-unitary with rMU (Φ) = r; combining Theorem 5 (r = 3, s ≤ 3 =⇒ N = r = 3) with
Theorem 3 (s ≥ 4 =⇒ N ≤ 9 − 4 + 1 = 6) yielded their Corollary 7, proving rMU (Φ) ≤ 6
for every mixed-unitary channel of Choi rank r = 3. On the lower-bound side, Girard et al.
observed that prior to their work no examples with rMU (Φ) > r were known, and exhibited
the first strict separations: using their direct-sum Theorem 8 and MUB Example 17 (with
the d = 2 case presented explicitly as Example 16), they constructed channels of Choi rank
r = d + 1 having mixed-unitary rank N = 2d = 2r − 2 whenever d + 1 mutually unbiased
bases exist in Cd (in particular for every prime power d = q, yielding r = 3 =⇒ N = 4,
r = 4 =⇒ N = 6, and ratio N/r < 2 throughout). Subsequent post-2022 literature on
mixed-unitary channels has investigated regions of mixed unitarity for semigroups of unital
channels [3], semidefinite-programming hierarchies for detecting non-mixed-unitary quantum
dynamics, and sample complexity for learning unknown mixed-unitary channels; however, no
prior work improved Girard et al.’s linear 2r − 2 lower bound or narrowed their Choi-rank-3
bracket 4 ≤ M (3) ≤ 6.
This left two fundamental structural questions open across the literature:
(i) Linear-versus-quadratic scaling and sharpness of r2 − s + 1: All known lower bounds
remained strictly linear (N ≤ 2r − 2 < 2r), leaving open whether rMU (Φ) can grow
superlinearly or quadratically (Θ(r2 )) in the Choi rank r, and whether the operator-system
ceiling N = r2 − s + 1 in (2) is attained with equality for arbitrarily large r.
2


(ii) Small-rank ceilings: For Choi rank r = 3, the bracket 4 ≤ M (3) ≤ 6 remained open for
both Schur and general mixed-unitary channels; for r = 4, the best known lower bound was
6 against the upper bound r2 − r + 1 = 13.
In this paper we resolve the Choi-rank-3 problem unconditionally (M (3) = 5 for all mixedunitary channels) and establish quadratic lower bounds of order 12 r2 − O(r1.525 ) with exact
attainment of r2 − s + 1 for every odd prime p ≥ 3 and at r = 4. Our lower-bound proofs
build an exact bridge between Schur channels, toroidal correlation matrices, discrete Fourier
unique-difference rigidity, and unbiased-vector rigidity for subsets of Weyl-Heisenberg mutually
unbiased bases (complementing classical biunimodular-vector theory [4, 9] and the unextendible
MUB literature [13]), while our general Choi-rank-3 ceiling combines a projective three-quadric
connectedness theorem in CP2 with the Fenchel-Bunt theorem in R5 . Recall that for a correlation
matrix C ∈ Mn (C) (positive semidefinite with Cii = 1 for all i), the Schur channel ΦC (X) = C ◦X
(entrywise Hadamard product) is mixed-unitary if and only if C is toroidal, meaning
C=

N
X

pj uj u∗j ,

uj ∈ T = {z ∈ C : |zi | = 1 ∀i},
n

n

pj > 0,

j=1

N
X

pj = 1,

(3)

j=1

and in that case rMU (ΦC ) equals the toroidal rank rT (C) (the minimal N in (3)), while r =
rank(C) and s = dimC (SΦC ) = rank(C ◦ C) [8, Proposition 12 and Corollary 14].
Our five main theorems and corollary are stated as follows.
Theorem 1 (Unique-Difference Fourier Rigidity and Combinatorial Method Limit). Let n ≥
3 be an odd integer, ωn = e2πi/n , and let v ∈ Tn have discrete Fourier transform vb(ξ) =
P
−ξu
u∈Z/nZ ωn vu .
(a) (Rigidity up to (n + 1)/2). If supp(vb) = {ξ ∈ Z/nZ : vb(ξ) ̸= 0} is contained in a cyclic
interval of length at most (n + 1)/2, then | supp(vb)| = 1; equivalently, vu = αωnξ∗ u for a
unique ξ∗ ∈ Z/nZ and α ∈ T.
(b) (Method limit of the unique-difference mechanism at (n + 3)/2). Conversely, no subset
T ⊆ Z/nZ of cardinality |T | ≥ (n + 3)/2 possesses a unique nonzero difference: for every
d ∈ (Z/nZ) \ {0}, the multiplicity |T ∩ (T + d)| of representations ξ − η ≡ d (mod n) with
ξ, η ∈ T is at least 3. Thus any argument relying solely on a unique nonzero difference
inside a full support set T of cardinality at least (n + 3)/2 cannot apply. (At n = 5, Fourier
rigidity itself also fails at length (5 + 3)/2 = 4, as witnessed by the zero-sum non-character
unimodular vector v = (1, −1, 1, ω3 , ω32 ) with vb(0) = 0.)
Theorem 2 (All-Prime Half-MUB Unbiased-Vector Rigidity). Let p ≥ 3 be an odd prime, set
k = (p − 1)/2 and n = (p2 + 1)/2, and let B∞ , B0 , . . . , Bp−1 denote the p + 1 standard WeylHeisenberg MUBs in Cp . Let Aep ∈ Cn×p be the matrix whose rows are the p scaled standard basis
√
√
bras p ⟨j| (j ∈ Fp ) together with the k(p − 1) scaled bras p ⟨uc,a | (0 ≤ c ≤ k − 1, 0 ≤ a ≤ p − 2,
dropping one redundant row per Fourier basis). Then the set of all projective unimodular vectors
in the column space of Aep ,
T (Aep )/U (1) := {[x] ∈ P(Cp ) : |(Aep x)i | = 1 for all 1 ≤ i ≤ n},
coincides exactly with the disjoint union of the remaining m = (p + 1)/2 Weyl-Heisenberg MUBs:
T (Aep )/U (1) =

p−1
G

T (Aep )/U (1) =

Bc ,

c=k

3

p(p + 1)
.
2


Theorem 3 (Quadratic Mixed-Unitary Rank Separation and Exact Attainment of r2 − s + 1).
For every odd prime p ≥ 3, let k = (p−1)/2, m = (p+1)/2, n = (p2 +1)/2, and Wp = p(p2 +3)/4.
Define the strictly positive definite operator Xp ∈ Herm+ (Cp ) by


p−1



p−1 p−1

X X
1 X
Xp :=
(a + 1) |uk,a ⟩⟨uk,a | +
a |uc,a ⟩⟨uc,a | ,
Wp a=0
c=k+1 a=1

√
and set Cep := Aep Xp Ae∗p ∈ Mn (Q(ωp , p)), which is diagonally unitarily congruent to a correlation
matrix in Mn (Q(ωp )) via the quadratic Gauss sum Gp of Remark 1. Then Cep is a toroidal
correlation matrix whose Schur channel ΦCe : Mn (C) → Mn (C) satisfies
p

n=

p2 + 1
2

,

r = rank(Cep ) = p,

s = dimC (SΦ ) =
Cp

e

p2 + 1
,
2

and

p2 + 1
= r2 − s + 1 = n.
p
2
Corollary 1 (All-Integer Quadratic Scaling). Let M (r) be the maximum mixed-unitary rank
over all mixed-unitary channels of Choi rank r, and let MSchur (r) be the maximum toroidal rank
over all toroidal correlation matrices of rank r. Then for every integer r ≥ 3,
rMU (ΦCe ) = rT (Cep ) =

p(r)2 + 1
M (r) ≥ MSchur (r) ≥ max
, 7 · 1r=4
2
(

)

>

r2
,
8

where p(r) is the largest odd prime not exceeding r. Asymptotically,
1 2
r − O(r1.525 ) ≤ MSchur (r) ≤ M (r) ≤ r2 − r + 1
2

(r → ∞).

Theorem 4 (Exact Two-Qubit Gaussian-Rational Construction at r = 4). Using the five standard
two-qubit Pauli MUBs B0 , . . . , B4 ⊂ C4 (scaled into Z[i]4 ), let Ae4 ∈ M10×4 (Z[i]) consist of B0
together with three rows each from B1 and B2 . Then T (Ae4 )/U (1) = B3 ⊔ B4 (exactly 8 projective
vectors), and weighting B3 by (1, 2, 3, 4)/16 and B4 by (0, 1, 2, 3)/16 produces an explicit toroidal
correlation matrix Ce4 ∈ M10 (Q(i)) with purely rational Hadamard square Ce4 ◦ Ce4 ∈ M10 (Q)
satisfying
n = 10,

r = 4,

s = 10,

rMU (ΦCe ) = rT (Ce4 ) = 7 = r2 − s + 1.
4

Theorem 5 (Exact Resolution of the Choi-Rank-3 Mixed-Unitary Rank Problem). Every mixedunitary quantum channel Φ : Mn (C) → Mn (C) (in any finite dimension n ≥ 2) of Choi rank 3
satisfies rMU (Φ) ≤ 5. Combined with the explicit witness ΦCe of Theorem 3 at p = 3 (n = 5),
3
this tightens Girard et al.’s Choi-rank-3 bracket 4 ≤ M (3) ≤ 6 [8, Corollary 7, Example 16, and
Example 17] to the exact sharp value across all finite-dimensional quantum channels:
M (3) = MSchur (3) = 5.
Table 1 summarizes the quantitative separation across small and large Choi ranks compared
against Girard et al. [8].

2

Preliminaries: Schur Channels, Toroidal Atoms, and WeylHeisenberg MUBs

We first record the exact linear-algebraic correspondence translating toroidal decompositions of
a rank-r correlation matrix C ∈ Mn (C) into conic decompositions of a positive definite operator
X ∈ Herm+ (Cr ).
4


Table 1: Comparison of mixed-unitary rank lower and upper bounds by Choi rank r. Column
“Girard LB” records Girard et al. [8, Examples 16 and 17] (N = 2q where q = r − 1 is a prime
power; when r − 1 is not a prime power, marked with ∗, it records 2qmax (r − 1) obtained by
direct-sum padding from the largest prime power qmax ≤ r − 1). Column “Prior UB” records
r2 − r + 1 from [8, Corollary 4], tightened to 6 at r = 3 by [8, Corollary 7]. Our constructions
exceed every prior bound for all r ≥ 3 and attain r2 − s + 1 with equality for every odd prime p
and at r = 4.
Rank r Dim n Op. s
3
4
5
7
11
23
50
100

5
10
13
25
61
265
1108
4708

Girard LB This work LB r2 − s + 1

5
4 (q = 2)
10
6 (q = 3)
13
8 (q = 4)
25
10∗ (q = 5)
61
18∗ (q = 9)
265 38∗ (q = 19)
1108
98 (q = 49)
4708 194∗ (q = 97)

5 (exact M (3))
7 (Q(i))
13
25
61
265
1105 (p = 47)
4705 (p = 97)

Prior UB

5 6 (Cor. 7)
7
13
13
21
25
43
61
111
265
507
1393
2451
5293
9901

Lemma 1 (Factorized Toroidal-Rank Reduction). Let A ∈ Cn×r have full column rank r
with rows a∗1 , . . . , a∗n (so (Ax)i = ⟨ai |x⟩), and let X ∈ Herm+ (Cr ) be strictly positive definite
(rank(X) = r). Set C := AXA∗ ∈ Mn (C).
(a) rank(C) = r, and C is a correlation matrix if and only if Tr(ai a∗i X) = 1 for all 1 ≤ i ≤ n.
(b) The operator-system dimension of ΦC satisfies
s = dimC (SΦC ) = rank(C ◦ C) = dimC span{ai a∗i : 1 ≤ i ≤ n}.
(c) Define T (A) := {x ∈ Cr : |⟨ai |x⟩| = 1 for all 1 ≤ i ≤ n}. Then C admits a toroidal
decomposition (3) of length N if and only if X admits a convex decomposition
X=

N
X

pj xj x∗j ,

xj ∈ T (A),

N
X

pj > 0,

j=1

pj = 1.

(4)

j=1

Proof. (a) Since X > 0 is invertible and A has full column rank r, rank(AXA∗ ) = r, and
Cii = a∗i Xai = Tr(ai a∗i X).
(b) By [8, Corollary 14], s = rank(C ◦ C). For every 1 ≤ i, j ≤ n,
(C ◦ C)ij = |a∗i Xaj |2 = Tr (ai a∗i )X(aj a∗j )X = ⟨X 1/2 ai a∗i X 1/2 , X 1/2 aj a∗j X 1/2 ⟩HS .


Hence C ◦C is the Gram matrix of the n operators {X 1/2 ai a∗i X 1/2 }ni=1 under the Hilbert-Schmidt
inner product. Because X 1/2 is invertible, congruence Y 7→ X 1/2 Y X 1/2 is a linear automorphism
of Mr (C), so rank(C ◦ C) = dimC span{ai a∗i : 1 ≤ i ≤ n}.
P
∗
(c) If (4) holds, setting uj := Axj ∈ Tn immediately yields C = N
j=1 pj uj uj . Conversely,
PN
if C = j=1 pj uj u∗j with uj ∈ Tn and pj > 0, then every uj lies in col(C) = col(A) (because
X > 0). Since A has full column rank, each uj has a unique preimage xj ∈ Cr with Axj = uj ,
P
∗
∗
forcing |⟨ai |xj ⟩| = |(uj )i | = 1 for all i, so xj ∈ T (A). Then A(X − N
j=1 pj xj xj )A = 0, and
P
∗
left-cancellation of A (with right-cancellation of A∗ ) yields X = N
j=1 pj xj xj .
Lemma 2 (Direct-Sum Closure and Monotonicity of Toroidal Rank). If C1 ∈ Mn1 (C) and
C2 ∈ Mn2 (C) are toroidal correlation matrices, then their block-diagonal direct sum C1 ⊕ C2 ∈
Mn1 +n2 (C) is also a toroidal correlation matrix, with rank(C1 ⊕ C2 ) = rank(C1 ) + rank(C2 ) and
rT (C1 ⊕ C2 ) ≥ max rT (C1 ), rT (C2 ) .


5


∗
n1
1
Proof. Write C1 = N
a=1 pa ua ua (ua ∈ T ) and C2 =
sign-doubled ensemble

P

N

N

2
1 X
1X
pa qb
2 a=1 b=1

ua
vb

!

ua
vb

!∗

ua
+
−vb

!

PN2

∗
b=1 qb vb vb (vb

ua
−vb

∈ Tn2 ). Then the

!∗ !

= C1 ⊕ C2

cancels all off-diagonal cross terms ±ua vb∗ identically and uses unimodular vectors in Tn1 +n2 ,
proving C1 ⊕C2 is toroidal. Conversely, restricting any N -term toroidal decomposition C1 ⊕C2 =
PN
∗
n1 +n2 ) to its first n coordinates (resp. last n coordinates) produces an
1
2
j=1 λj wj wj (wj ∈ T
N -term toroidal decomposition of C1 (resp. C2 ), giving N ≥ max(rT (C1 ), rT (C2 )).
Next, for any odd prime p ≥ 3 and ωp = e2πi/p , recall the p + 1 Weyl-Heisenberg mutually
unbiased bases in Cp [12, 15, 2]:
B∞ := {|j⟩ : j ∈ Fp },







1 X cj 2 +aj
Bc := |uc,a ⟩ := √
ωp
|j⟩ : a ∈ Fp


p j∈F

(c ∈ Fp ).

(5)

p

Each Bc is an orthonormal basis of Cp , and for any distinct b, c ∈ {∞} ∪ Fp and any |u⟩ ∈ Bb ,
(c−b)j 2 +(a′ −a)j

|v⟩ ∈ Bc , one has |⟨u|v⟩|2 = 1/p (for b, c ∈ Fp with b ̸= c, ⟨ub,a |uc,a′ ⟩ = p−1 j∈Fp ωp
is a nondegenerate quadratic Gauss sum of exact modulus p−1/2 ). Moreover, the traceless
subspaces
P

Vc := spanR


1
|u⟩⟨u| − Ip : |u⟩ ∈ Bc
p


⊂ Herm0 (Cp )

(c ∈ {∞} ∪ Fp )

(6)

each have real dimension p − 1 and are pairwise Hilbert-Schmidt orthogonal, since for b ̸= c,
|u⟩ ∈ Bb , and |v⟩ ∈ Bc ,


Tr

1 
1 
1 1 1
|u⟩⟨u| − Ip |v⟩⟨v| − Ip
= |⟨u|v⟩|2 − − + = 0.
p
p
p p p

Hence Herm(Cp ) = RIp ⊕
1)(p − 1) = p2 .


L

c∈{∞}∪Fp Vc is an orthogonal decomposition of dimension 1 + (p +
2

Remark 1 (Exact Cyclotomic Representation Without Square Roots). Let Gp := t∈Fp ωpt ∈
Z[ωp ] be the quadratic Gauss sum, which satisfies |Gp |2 = Gp Gp = p. Multiplying the first p
√
√
rows of Aep by the unit phase Gp / p ∈ T replaces p ⟨j| by Gp ⟨j| ∈ Z[ωp ]p without changing
|⟨ai |x⟩| or the toroidal rank (diagonal unitary congruence C 7→ DCD∗ preserves rT (C), rank(C),
√
and C ◦ C). Because the remaining rows p ⟨uc,a | already lie in Z[ωp ]p , every entry of the
resulting correlation matrix Cep lies strictly inside the cyclotomic field Q(ωp ), enabling 100%
exact zero-float certification.
P

3

Unique-Difference Fourier Rigidity and Half-MUB Unbiased
Vectors

We now prove Theorems 1 and 2.
Proof of Theorem 1. (a) Write n = 2k + 1 with k ≥ 1. Suppose supp(vb) ⊆ {c0 , c0 + 1, . . . , c0 +
m − 1} (mod n) with m ≤ k + 1. Replacing vu by veu := ωn−c0 u vu ∈ Tn shifts supp(vbe) =
supp(vb) − c0 ⊆ {0, 1, . . . , m − 1} without changing | supp(vb)|. Thus we may assume without loss
of generality that Λ := supp(vb) ⊆ {0, 1, . . . , k}.
P
Since v ∈ Tn , Parseval’s identity gives ξ∈Λ |vb(ξ)|2 = n2 > 0, so Λ is nonempty. Let
a := min Λ and b := max Λ as integers in {0, 1, . . . , k}, and suppose for contradiction that a < b.
6


Set d := b − a, so 1 ≤ d ≤ k. By Fourier inversion, vu = n1 ξ∈Λ vb(ξ)ωnξu for all u ∈ Z/nZ. Since
|vu |2 = 1 for every u ∈ Z/nZ and d ̸≡ 0 (mod n), taking the DFT of |vu |2 at frequency d yields
P

0=

ωn−du |vu |2 =

X
u∈Z/nZ

=

1
n

X
1 X
b
b
v
(ξ)
v
(η)
ωn(ξ−η−d)u
n2 ξ,η∈Λ
u∈Z/nZ

vb(ξ)vb(η).

X

(7)

ξ,η∈Λ
ξ−η≡d (mod n)

Now consider any pair (ξ, η) ∈ Λ × Λ satisfying ξ − η ≡ d (mod n). Since a ≤ ξ, η ≤ b, the integer
difference ξ − η satisfies −d ≤ ξ − η ≤ d. If η ≤ ξ, then 0 ≤ ξ − η ≤ d < n, so ξ − η ≡ d (mod n)
forces ξ − η = d = b − a, which together with a ≤ ξ, η ≤ b forces ξ = b and η = a. If ξ < η,
then 1 ≤ η − ξ ≤ d ≤ k, so n − d ≤ ξ + n − η ≤ n − 1; because 2d ≤ 2k = n − 1 < n, we have
n − d > d, so ξ + n − η ̸= d and hence ξ − η ̸≡ d (mod n). Thus (ξ, η) = (b, a) is the unique pair in
Λ × Λ with ξ − η ≡ d (mod n). Equation (7) therefore collapses to n1 vb(b)vb(a) = 0, contradicting
a, b ∈ Λ = supp(vb). Hence a = b, so Λ = {ξ∗ } has cardinality 1 and vu = (vb(ξ∗ )/n) ωnξ∗ u .
(b) Let T ⊆ Z/nZ satisfy |T | ≥ (n + 3)/2, i.e., 2|T | ≥ n + 3. For any d ∈ (Z/nZ) \ {0}, the
cyclic shift x 7→ x + d (mod n) is a bijection of Z/nZ, so |T + d| = |T |. By inclusion-exclusion,
|T ∩ (T + d)| = |T | + |T + d| − |T ∪ (T + d)| ≥ 2|T | − n ≥ 3.
Every element ξ ∈ T ∩ (T + d) yields a distinct pair (ξ, ξ − d) ∈ T × T with ξ − (ξ − d) ≡ d
(mod n), so no nonzero difference is unique.
Proof of Theorem 2. Let p = 2k + 1 ≥ 3 be an odd prime, and recall that the rows of Aep are
√
√
a∞,j = p |j⟩ (j ∈ Fp ) and ac,a = p |uc,a ⟩ (0 ≤ c ≤ k − 1, 0 ≤ a ≤ p − 2).
First, observe that every vector x ∈ T (Aep ) is automatically unbiased to the dropped rows
ac,p−1 (0 ≤ c ≤ k − 1). Indeed, since B∞ and Bc are orthonormal bases of Cp , we have
P
P
∗
∗
j∈Fp a∞,j a∞,j = pIp =
a∈Fp ac,a ac,a , so
|⟨ac,p−1 |x⟩| =

X

2

2

|⟨a∞,j |x⟩| −

p−2
X

|⟨ac,a |x⟩|2 = p − (p − 1) = 1.

a=0

j∈Fp

Hence T (Aep ) coincides with the set of vectors x ∈ Cp unbiased to all k +1 bases B∞ , B0 , . . . , Bk−1 .
Clearly every |uc,a ⟩ with c ∈ {k, . . . , p − 1} and a ∈ Fp lies in T (Aep ) by mutual unbiasedness
√
of the Weyl-Heisenberg MUBs. Conversely, let x ∈ T (Aep ) and set yj := p xj for j ∈ Fp .
Unbiasedness to B∞ gives |yj | = |⟨a∞,j |x⟩| = 1 for all j ∈ Fp , so y ∈ Tp . Unbiasedness to Bc for
each c ∈ {0, 1, . . . , k − 1} gives
2

X

−cj 2 −aj

ωp

yj

=p

for all a ∈ Fp .

j∈Fp

Multiplying by ωpa and summing over a ∈ Fp (inverse DFT at shift t = 1) gives
2

0=

X
a∈Fp

=p

X

ωpa

X

2
ωp−cj −aj yj

j∈Fp

=

X

2

ωp

yℓ+1 yℓ = pωp−c

ℓ∈Fp

X

ωpa(1−j+ℓ)

a∈Fp

j,ℓ∈Fp

−c((ℓ+1)2 −ℓ2 )

2

ωp−c(j −ℓ ) yj yℓ
X

ωp−2cℓ yℓ+1 yℓ .

ℓ∈Fp

Since p = 2k + 1 is odd, multiplication by 2 is a bijection on Fp with inverse 2−1 ≡ k + 1 (mod p).
Define v ∈ Tp by vu := y(k+1)u+1 y(k+1)u for u ∈ Fp . Substituting u = 2ℓ (mod p), its DFT
satisfies
vb(c) =

X
u∈Fp

ωp−cu vu =

X

ωp−2cℓ yℓ+1 yℓ = 0

ℓ∈Fp

7

for all c ∈ {0, 1, . . . , k − 1}.


Therefore supp(vb) ⊆ {k, k + 1, . . . , p − 1}, a cyclic interval of length p − k = k + 1 = (p + 1)/2.
By Theorem 1(a), there exist a unique c∗ ∈ {k, . . . , p − 1} and α ∈ T such that vu = αωpc∗ u for
all u ∈ Fp , whence
for all ℓ ∈ Fp .
yℓ+1 yℓ = v2ℓ = α ωp2c∗ ℓ
Taking the product over all ℓ ∈ {0, 1, . . . , p − 1} yields
1=

p−1
Y

(yℓ+1 yℓ ) = αp ωpc∗ p(p−1) = αp ,

ℓ=0

because p divides p(p − 1). Hence α = ωpb for a unique b ∈ Fp . Telescoping yℓ+1 = ωpb+2c∗ ℓ yℓ
from ℓ = 0 to j − 1 gives
yj = y0

j−1
Y

2

ωpb+2c∗ ℓ = y0 ωpbj+c∗ j(j−1) = y0 ωpc∗ j +(b−c∗ )j

(j ∈ Fp ).

ℓ=0

Setting a∗ := b−c∗ ∈ Fp , we conclude that x = p−1/2 y = y0 |uc∗ ,a∗ ⟩ with |y0 | = 1, so [x] ∈ Bc∗ .

4

Quadratic Mixed-Unitary Rank Separation and Attainment
of r2 − s + 1

We now prove Theorem 3 and Corollary 1. We first isolate the purely combinatorial block-shift
support-cardinality engine that powers both Theorem 3 and Theorem 4.
Lemma 3 (Universal Block-Shift Support Rigidity). Let m ≥ 1 and p ≥ 2 be integers. Define
base weights w0,a := a + 1 (0 ≤ a ≤ p − 1) and wc,a := a (1 ≤ c ≤ m − 1, 0 ≤ a ≤ p − 1). For
P
every real shift vector γ = (γ0 , . . . , γm−1 ) ∈ Rm satisfying m−1
c=0 γc = 0 and wc,a + γc ≥ 0 for all
0 ≤ c ≤ m − 1 and 0 ≤ a ≤ p − 1, the support size satisfies
{(c, a) ∈ {0, . . . , m − 1} × {0, . . . , p − 1} : wc,a + γc > 0} ≥ m(p − 1) + 1.
Proof. For every tail index c ∈ {1, . . . , m − 1}, the a = 0 constraint gives γc = wc,0 + γc ≥ 0.
Consequently, every entry a ∈ {1, . . . , p − 1} in block c satisfies wc,a + γc = a + γc ≥ 1 > 0, while
wc,0 + γc = γc > 0 if and only if γc > 0. Thus block c ≥ 1 contributes exactly (p − 1) + 1γc >0
positive entries.
For the head index c = 0, the a = 0 constraint gives 1 + γ0 ≥ 0, so γ0 ≥ −1, and every entry
a ∈ {1, . . . , p − 1} satisfies w0,a + γ0 = (a + 1) + γ0 ≥ 1 > 0, while w0,0 + γ0 = 1 + γ0 > 0 if and
only if γ0 > −1. Thus block c = 0 contributes exactly p − 1γ0 =−1 positive entries.
Summing over all m blocks yields
{(c, a) : wc,a + γc > 0} = m(p − 1) + 1 − 1γ0 =−1 +

m−1
X

1γc >0 .

c=1

If γ0 > −1, the indicator 1γ0 =−1 vanishes and the count is at least m(p − 1) + 1. If γ0 = −1, then
Pm−1
c = −γ0 = 1 > 0; since each γc ≥ 0, at least one c∗ ∈ {1, . . . , m − 1} satisfies γc∗ > 0,
c=1 γ
P
giving m−1
c=1 1γc >0 ≥ 1 = 1γ0 =−1 and again yielding support at least m(p − 1) + 1.
Proof of Theorem 3. Let p = 2k + 1 ≥ 3 be an odd prime, m = k + 1 = (p + 1)/2, and
n = (p2 + 1)/2. The sum of the unnormalized integer weights in Xp is
p−1
X

(a + 1) + (m − 1)

a=0

p−1
X
a=1

a=

p(p + 1) p − 1 p(p − 1)
p(p2 + 3)
+
·
=
= Wp .
2
2
2
4
8


Hence the normalized weights wc−k,a /Wp (in the notation of Lemma 3) form a probability
distribution with exactly p + (m − 1)(p − 1) = m(p − 1) + 1 = (p2 + 1)/2 strictly positive entries.
P
Because p−1
a=0 |uk,a ⟩⟨uk,a | = Ip and the c = k weights satisfy (a + 1)/Wp ≥ 1/Wp , we have
p−1

1
1 X
|uk,a ⟩⟨uk,a | =
Ip > 0,
Xp ≥
Wp a=0
Wp
√
so Xp is strictly positive definite (rank(Xp ) = p). Since the first p rows of Aep form p Ip , Aep
√
has full column rank p. Moreover, every row ai of Aep (scaled by p from B∞ , B0 , . . . , Bk−1 ) is
mutually unbiased to every active atom |uc,a ⟩ (c ≥ k), so |⟨ai |uc,a ⟩|2 = p · (1/p) = 1, and hence
(Cep )ii = Tr(ai a∗i Xp ) =

p−1
X p−1
X

wc−k,a
1 X
|⟨ai |uc,a ⟩|2 =
wc−k,a = 1.
Wp
Wp c,a
c=k a=0

By Lemma 1(a), rank(Cep ) = p, and Cep is a toroidal correlation matrix with rT (Cep ) ≤ (p2 + 1)/2.
Next we compute s = rank(Cep ◦ Cep ). By Lemma 1(b), s equals the dimension of the span
of the n rank-1 operators {ai a∗i } corresponding to the rows of Aep . The p rows of B∞ span
RIp ⊕ V∞ (dimension p), and for each c ∈ {0, . . . , k − 1}, the p − 1 rows {ac,a a∗c,a }p−2
a=0 project onto
a basis of the (p − 1)-dimensional traceless subspace Vc (since the only linear relation among all
p projectors of Bc is their sum Ip ). Because RIp , V∞ , V0 , . . . , Vk−1 are pairwise Hilbert-Schmidt
orthogonal, all n = p + k(p − 1) = (p2 + 1)/2 Hermitian rank-1 matrices {ai a∗i } are R-linearly
P
independent, hence also C-linearly independent (if (ui + ivi )Hi = 0 with Hi = Hi∗ , taking
P
P
Hermitian and anti-Hermitian parts gives ui Hi = vi Hi = 0), proving s = (p2 + 1)/2. Notice
that Girard et al.’s upper bound (2) evaluates to r2 − s + 1 = p2 − (p2 + 1)/2 + 1 = (p2 + 1)/2.
P
∗
Finally, we prove the matching lower bound rT (Cep ) ≥ (p2 + 1)/2. Let Cep = N
j=1 µj uj uj be
any toroidal decomposition (uj ∈ Tn , µj > 0). By Lemma 1(c) and Theorem 2, each uj = Aep xj
satisfies xj x∗j = |uc,a ⟩⟨uc,a | for some c ∈ {k, . . . , p − 1} and a ∈ Fp . Collecting equal projective
atoms yields a decomposition
Xp =

p−1
X p−1
X

λc,a |uc,a ⟩⟨uc,a |,

λc,a ≥ 0,

|{(c, a) : λc,a > 0}| ≤ N.

c=k a=0

Set δc,a := Wp λc,a − wc−k,a ∈ R, so that
p−1
X p−1
X

δc,a |uc,a ⟩⟨uc,a | = 0.

c=k a=0

Projecting onto the mutually orthogonal summands RIp ⊕ p−1
c=k Vc shows that for every c ∈
{k, . . . , p − 1},


p−1
X
1
δc,a |uc,a ⟩⟨uc,a | − Ip = 0,
p
a=0
L

which forces δc,a = γc−k to be independent of a ∈ Fp ; taking the trace gives
Wp λc,a = wc−k,a + γc−k ≥ 0 for all (c, a), Lemma 3 yields
N ≥ |{(c, a) : λc,a > 0}| ≥ m(p − 1) + 1 =
Thus rMU (ΦCe ) = rT (Cep ) = (p2 + 1)/2 = r2 − s + 1 = n.
p

9

p2 + 1
.
2

Pm−1
t=0

γt = 0. Since


Remark 2 (Explicit 5 × 5 Eisenstein-Integer Witness Ce3 ). At p = 3 (W3 = 9, ω = e2πi/3 , Gauss
sum G3 = 1 + 2ω with |G3 |2 = 3), the scaled matrix 9Ce3 ∈ M5 (Z[ω]) and its exact integer
Hadamard square 27(Ce3 ◦ Ce3 ) ∈ M5 (Z) take the completely explicit forms
9
1−ω
2+ω
−4 − 8ω −3 − 6ω

2+ω
9
−2 + 2ω −1 − 5ω
6




e
9
−4 − 5ω
−6  ,
9C3 =  1 − ω −4 − 2ω



4 + 8ω 4 + 5ω
1 + 5ω
9
3
3 + 6ω
6
−6
3
9




27 1 1 16 9
 1 27 4
7 12




27(Ce3 ◦ Ce3 ) =  1 4 27 7 12 .


16 7
7 27 3 
9 12 12 3 27




Direct cofactor evaluation gives det 27(Ce3 ◦ Ce3 ) = 3,351,537 ̸= 0, certifying s = 5 in pure
integer arithmetic.


Proof of Corollary 1. For r = 3, Theorem 3 gives MSchur (3) ≥ 5 > 9/8. For r = 4, Theorem 4
(proved in Section 5) gives MSchur (4) ≥ 7 > 16/8 = 2. For any integer r ≥ 5, let p = p(r)
be the largest odd prime with p ≤ r, and consider C := Cep ⊕ Ir−p (with C = Cep when
P
∗
t
r = p). Since It = 1t t−1
a=0 fa fa (using columns fa ∈ T of the t × t DFT) is toroidal of rank t,
Lemma 2 shows that C is a toroidal correlation matrix of rank p + (r − p) = r and toroidal rank
rT (C) ≥ rT (Cep ) = (p2 + 1)/2. By Bertrand’s postulate, for every r ≥ 5 there is an odd prime p
with ⌊r/2⌋ < p ≤ r, so p ≥ (r + 1)/2 and (p2 + 1)/2 > r2 /8. Finally, by the prime-gap theorem
of Baker, Harman, and Pintz [1], p(r) = r − O(r0.525 ), giving (p(r)2 + 1)/2 = 12 r2 − O(r1.525 ).

5

Exact Two-Qubit Gaussian-Rational Construction at r = 4

For r = 4, Theorem 3 does not directly apply because 4 is not an odd prime; padding Ce3 ⊕ I1
would only give N ≥ 5, below Girard et al.’s r = 4 record N = 6. We now prove Theorem 4,
obtaining N = 7 = r2 − s + 1 directly over the Gaussian rationals Q(i).
Proof of Theorem 4. Consider the five standard two-qubit Pauli MUBs in C4 , scaled by 2 into
Z[i]4 so that every vector has squared norm 4:
B0 :

2e0 , 2e1 , 2e2 , 2e3 ,

B1 :

(1, 1, 1, 1), (1, −1, 1, −1), (1, 1, −1, −1), (1, −1, −1, 1),

B2 :

(1, i, i, −1), (1, −i, i, 1), (1, i, −i, 1), (1, −i, −i, −1),

B3 :

(1, σ, iτ, −iστ )

(σ, τ ∈ {1, −1}),

B4 :

(1, iσ, τ, −iστ )

(σ, τ ∈ {1, −1}).

One checks directly that each Bb is orthogonal with squared norm 4 and |⟨u|v⟩|2 = 4 for all
u ∈ Bb , v ∈ Bb′ with b ̸= b′ . Form Ae4 ∈ M10×4 (Z[i]) from the 4 rows of B0 plus the first 3
rows of B1 and the first 3 rows of B2 (dropping the 4th row of each), so every row ai of Ae4
P
has ∥ai ∥2 = 4. As in Theorem 2, the identity u∈Bb uu∗ = 4I4 ensures that any x ∈ T (Ae4 )
(satisfying |⟨ai |x⟩| = 1 for all 10 rows of Ae4 , hence ∥x∥ = 1) automatically satisfies |⟨u|x⟩| = 1
for all 12 vectors of B0 ∪ B1 ∪ B2 .
Set y := 2x; scaling by a global phase so that y0 = 1 (using B0 , which forces |xj | = 1/2
and thus |yj | = 1), each projective element [x] ∈ T (Ae4 )/U (1) is uniquely represented by
y = (1, a, b, c) ∈ T4 satisfying |⟨u|y⟩|2 = 4 for all u ∈ B1 ∪ B2 . We classify all such y ∈ T4
10


algebraically. Expanding |1 ± a ± b ± c|2 = 4 across the four rows of B1 and applying the inverse
4 × 4 Walsh-Hadamard transform yields the three real autocorrelation equations
Re(a + bc̄) = 0,

Re(b + ac̄) = 0,

Re(c + ab̄) = 0.

Since |a| = |b| = |c| = 1, we have ā = a−1 , b̄ = b−1 , c̄ = c−1 . Multiplying a+a−1 +bc−1 +b−1 c = 0
by abc factors the first equation identically as
(ab + c)(ac + b) = a2 bc + bc + ab2 + ac2 = 0,

(8)

and the remaining two equations factor symmetrically as (ab+c)(bc+a) = 0 and (ac+b)(bc+a) = 0.
Three pairwise products P Q = P R = QR = 0 vanish simultaneously if and only if at least two
of {P, Q, R} vanish:
• P = Q = 0 (c = −ab and b = −ac): b = a2 b =⇒ a ∈ {±1} and c = −ab.
• P = R = 0 (c = −ab and a = −bc): b ∈ {±1} and c = −ab.
• Q = R = 0 (b = −ac and a = −bc): c ∈ {±1} and b = −ac.
Now impose unbiasedness to B2 . Observe that the rows of B2 are obtained from the rows of B1
(2)
(1)
by multiplying entries (0, 1, 2, 3) by (1, i, i, −1), so ⟨uj |y⟩ = ⟨uj |y ′ ⟩ where y ′ := (1, a′ , b′ , c′ ) =
(1, −ia, −ib, −c) ∈ T4 . Thus (a′ , b′ , c′ ) must ALSO belong to one of the three branches above!
We inspect each branch of (a, b, c):
/ {±1}, so either b′ = −ib ∈ {±1} or
Case 1: a ∈ {±1} and c = −ab. Then a′ = −ia ∈ {±i} ∈
c′ = −c ∈ {±1}. If b′ ∈ {±1}, then b = iτ (τ ∈ {±1}) and c = −ab = −iaτ ; indeed
a′ b′ +c′ = (−ia)(−ib)−c = −ab−c = 0 and b′ c′ +a′ = (−ib)(ab)−ia = −ia(b2 +1) = 0,
yielding the 4 vectors of B3 . If instead c′ = −c ∈ {±1}, then c ∈ {±1} and b = −ac ∈
{±1}, which gives a′ c′ + b′ = iac − ib = −2ib ̸= 0, ruling out this subcase.
/ {±1}, so either a′ = −ia ∈ {±1} or
Case 2: b ∈ {±1} and c = −ab. Then b′ = −ib ∈ {±i} ∈
c′ = −c ∈ {±1}. If a′ ∈ {±1}, then a = iσ (σ ∈ {±1}) and c = −ab = −iσb; indeed
a′ b′ +c′ = (−ia)(−ib)−c = −ab−c = 0 and a′ c′ +b′ = (−ia)(ab)−ib = −ib(a2 +1) = 0,
yielding the 4 vectors of B4 . If instead c′ = −c ∈ {±1}, then c ∈ {±1} and a = −bc ∈
{±1}, which gives b′ c′ + a′ = ibc − ia = −2ia ̸= 0, ruling out this subcase.
Case 3: c ∈ {±1} and b = −ac. Then c′ = −c ∈ {±1}; checking the two remaining equations
gives a′ c′ + b′ = i(ac − b) = 2iac ̸= 0 and b′ c′ + a′ = i(bc − a) = −2ia ̸= 0, so
neither (a′ c′ + b′ ) nor (b′ c′ + a′ ) vanishes, leaving at most one vanishing factor among
{P ′ , Q′ , R′ } and hence zero solutions.
Therefore T (Ae4 )/U (1) = B3 ⊔ B4 has cardinality exactly 8.
(b)
(b) (b)
Finally, letting Pa := 14 va (va )∗ denote the normalized rank-1 projectors of Bb (since
(b)

1
∥va ∥2 = 4), weighting B3 by (1, 2, 3, 4)/16 and B4 by (0, 1, 2, 3)/16 defines X4 ≥ 16
I4 > 0
(b)

and Ce4 := Ae4 X4 Ae∗4 ∈ M10 (Q(i)). Because every row ai of Ae4 satisfies |⟨ai |va ⟩|2 = 4 for all
P
b ∈ {3, 4}, each diagonal entry equals Tr(ai a∗i X4 ) = 14 · 4 · w/16 = 1. By mutual orthogonality
of RI4 , V0 , V1 , V2 in Herm(C4 ), the 10 = 4 + 3 + 3 rows of Ae4 generate linearly independent
rank-1 operators, so s = 10 (and r2 − s + 1 = 16 − 10 + 1 = 7). By mutual orthogonality of V3
and V4 and Lemma 3 with m = 2, p = 4, every toroidal decomposition of Ce4 requires at least
2(4 − 1) + 1 = 7 atoms. Hence rMU (ΦCe ) = rT (Ce4 ) = 7 = r2 − s + 1.
4

Remark 3 (Necessity of B2 ). Without B2 , the Walsh-Hadamard branches above contain the
continuous one-parameter family y(θ) = (1, 1, eiθ , −eiθ ) (θ ∈ [0, 2π)) of vectors unbiased to
B0 ∪ B1 , including the rational Pythagorean vector (1, 1, (3 + 4i)/5, −(3 + 4i)/5), whose squared
overlaps with B2 equal (32/5, 8/5, 8/5, 32/5) ̸= (4, 4, 4, 4).
11


6

Exact Resolution of the Choi-Rank-3 Problem: M (3) = 5

We now prove Theorem 5, resolving Girard et al.’s Choi-rank-3 bracket 4 ≤ M (3) ≤ 6 unconditionally for all mixed-unitary quantum channels (Schur and non-Schur) in every finite dimension
n ≥ 2 (noting that Choi rank r = 3 requires n2 ≥ 3). The geometric engine is a standalone
connectedness bound for the common zero locus of three Hermitian quadratic forms on CP2 .
Lemma 4 (Three-Quadric Projective Connectedness). For every triple of 3 × 3 Hermitian
matrices (A, B, C) ∈ Herm(C3 )3 , the compact projective zero locus
n

o

Z(A, B, C) := [v] ∈ CP2 : v ∗ Av = v ∗ Bv = v ∗ Cv = 0
has at most 3 connected components.

Proof. Replacing (A, B, C) by any invertible real linear combination preserves Z(A, B, C), and
replacing (A, B, C) by (M ∗ AM, M ∗ BM, M ∗ CM ) for any M ∈ GL(3, C) induces the homeomorphism [v] 7→ [M −1 v] on CP2 .
Step 1 (Cubic pencil reduction). Consider p(λ, µ) := det(λA + µB), a real homogeneous
polynomial of degree 3. If det(B) = 0, take (λ0 , µ0 ) = (0, 1); otherwise t 7→ det(A + tB) is a real
cubic polynomial and therefore has a real root t0 ∈ R, giving (λ0 , µ0 ) = (1, t0 ) ̸= (0, 0). Passing
to an invertible real linear combination of (A, B), we may assume without loss of generality that
det(A) = 0, so rank(A) ≤ 2.
Step 2 (Semidefinite A). Suppose A is positive semidefinite or negative semidefinite. Then
v ∗ Av = 0 if and only if Av = 0, so Z(A, B, C) ⊆ P(ker A). If dim ker(A) = 0 or 1, then Z(A, B, C)
∼ CP1 ∼
contains at most one point (≤ 1 component). If dim ker(A) = 2, then P(ker A) =
= S 2 via
the Bloch-sphere homeomorphism [z1 : z2 ] 7→ (2 Re(z̄1 z2 ), 2 Im(z̄1 z2 ), |z1 |2 − |z2 |2 )/(|z1 |2 + |z2 |2 ).
In Bloch coordinates, the restrictions of v ∗ Bv = 0 and v ∗ Cv = 0 to ker(A) are affine linear
equations on S 2 ⊂ R3 ; the intersection of S 2 with an affine subspace of R3 is empty, one point,
two points, a circle, or all of S 2 , hence has at most 2 connected components. If dim ker(A) = 3
(i.e. A = 0), apply Step 1 to (B, C) to obtain (B ′ , C ′ , 0) with det(B ′ ) = 0; if B ′ =
̸ 0, re-enter
′
′
′
Steps 2 and 3 with (B , C , 0) in place of (A, B, C). If B = 0 as well, then Z(0, 0, C ′ ) = {[v] ∈
CP2 : v ∗ C ′ v = 0} is either empty, a single point, a projective line CP1 , the cone {|z1 | = |z2 |}
over a circle (connected via P∞ ), {|z1 |2 + |z2 |2 = |z3 |2 } ∼
= S 3 , or (when C ′ = 0) all of CP2 , hence
has at most 1 connected component.
Step 3 (Indefinite rank-2 A). Otherwise rank(A) = 2 and A has signature (1, 1, 0) (eigenvalues
λ+ > 0, −λ− < 0, 0). Diagonalizing A by a unitary matrix and applying the positive diagonal
−1/2 −1/2
congruence diag(λ+ , λ− , 1) ∈ GL(3, C) reduces to
A = diag(1, −1, 0).
Its projective zero set {[v] ∈ CP2 : |v1 |2 = |v2 |2 } decomposes into the single point P∞ := [0 : 0 : 1]
together with the chart {[1 : eiθ : w] : θ ∈ T, w ∈ C}.
Step 4 (Eliminating |w|2 from one equation). Replacing (B, C) by an invertible real linear
combination, we may assume B33 = 0. For v(θ, w) := (1, eiθ , w)T , the remaining two equations
read
v(θ, w)∗ Bv(θ, w) = 2 Re w β(θ) + qB (θ) = 0,


v(θ, w)∗ Cv(θ, w) = c33 |w|2 + 2 Re w γ(θ) + qC (θ) = 0,


where c33 := C33 ∈ R, β(θ) := B31 + B32 eiθ , γ(θ) := C31 + C32 eiθ , qB (θ) := B11 + B22 +
2 Re(B12 eiθ ), and qC (θ) := C11 + C22 + 2 Re(C12 eiθ ). We analyze the three exhaustive subcases.
Subcase 4a: c33 = 0. Here P∞ ∈ Z(A, B, C), and for each θ ∈ T the two equations form a
2 × 2 real linear system in w ∈ C ∼
= R2 with determinant
d(θ) := 4 Im β(θ) γ(θ) .


12


Since β(θ)γ(θ) = (B31 C31 + B32 C32 ) + B31 C32 eiθ + B32 C31 e−iθ , d(θ) is a real trigonometric
polynomial of degree at most 1. At any θ∗ ∈ T with d(θ∗ ) = 0, the 2 × 2 real linear system has
parallel normals, so its solution set in C is empty, an affine line {w0 + tu : t ∈ R} (u ̸= 0), or all
of C; every such line satisfies
lim [1 : eiθ∗ : w0 + tu] = lim [1/t : eiθ∗ /t : w0 /t + u] = [0 : 0 : u] = P∞ ∈ Z,

t→±∞

t→±∞

so every nonempty fiber over {d = 0} lies in the same connected component of Z as P∞ . If
d(θ) ≡ 0, then every point of Z lies in that single component (1 component). If d(θ) ̸≡ 0, then
z d(z) has degree at most 2 in z = eiθ , so d(θ) has at most 2 roots on T. Thus T \ {d = 0} consists
of at most 2 open arcs (or all of T), on each of which Cramer’s rule yields a single continuous
map θ 7→ [1 : eiθ : w(θ)] ∈ Z (connected). Together with the single component containing P∞ , Z
has at most 2 + 1 = 3 connected components.
Subcase 4b: c33 ̸= 0 and β(θ) ≡ 0. Since c33 ̸= 0, P∞ ∈
/ Z, and the B-equation reduces to
qB (θ) = 0. If qB (θ) ̸≡ 0, then qB (θ) has degree at most 1 and hence at most 2 roots on T; over
each root, the C-equation cuts out a circle, a point, or the empty set (connected), giving at most
2 connected components. If qB (θ) ≡ 0, then Z = {[1 : eiθ : w] : |w + γ(θ)/c33 |2 = R(θ)2 } where
R(θ)2 := (|γ(θ)|2 − c33 qC (θ))/c233 has trigonometric degree at most 1; hence {θ ∈ T : R(θ)2 ≥ 0}
is empty, a single closed arc, or all of T, and its circle-bundle preimage is connected (≤ 1
component).
Subcase 4c: c33 ̸= 0 and β(θ) ̸≡ 0. Again P∞ ∈
/ Z, so the projection π : Z → T, [1 :
eiθ : w] 7→ θ, is well-defined and continuous. For every θ ∈ T with β(θ) ̸= 0, write w =
t β(θ)/|β(θ)| + η iβ(θ)/|β(θ)| with t, η ∈ R. The B-equation fixes t = −qB (θ)/(2|β(θ)|), and
substituting into the C-equation yields a quadratic equation in η ∈ R whose discriminant, scaled
by |β(θ)|2 , equals (by the Lagrange norm identity |β|2 |γ|2 = Re(βγ)2 + Im(βγ)2 )
2
∆(θ) := 4 Im(βγ)2 − c233 qB
+ 4c33 qB Re(βγ) − 4c33 |β|2 qC

2

= 4|β(θ)|2 |γ(θ)|2 − c33 qC (θ) − 2 Re(β(θ)γ(θ)) − c33 qB (θ) .


(9)

Hence for every θ ∈ T with β(θ) ̸= 0, the fiber π −1 (θ) is nonempty if and only if ∆(θ) ≥ 0, in
which case it consists of the two points
qB (θ)
−2 Im(β(θ)γ(θ)) ±
w (θ) = −
β(θ) +
2|β(θ)|2
2c33 |β(θ)|2
±

∆(θ)

p

iβ(θ),

varying continuously with θ and coinciding precisely when ∆(θ) = 0. Because |β(θ)|2 , |γ(θ)|2 −
c33 qC (θ), Re(β(θ)γ(θ)), and qB (θ) each have trigonometric degree at most 1, ∆(θ) is a real
trigonometric polynomial of degree at most 2, so P (z) := z 2 ∆(θ) (z = eiθ ) is a polynomial in
C[z] of degree at most 4.
Moreover, since β(θ) = B31 + B32 eiθ ̸≡ 0, β(θ) has at most one root θ∗ ∈ T. If β(θ∗ ) = 0
and qB (θ∗ ) ̸= 0, then π −1 (θ∗ ) = ∅ and ∆(θ∗ ) = −(c33 qB (θ∗ ))2 < 0, so θ∗ lies strictly outside
J := {θ ∈ T : ∆(θ) ≥ 0}. We therefore separate two final cases:
• No root of β lies in J: If ∆(θ) ≡ 0, then w+ = w− gives one continuous loop on T
(1 component). If ∆(θ) ̸≡ 0 and J = T, then Z is the union of the graphs of the two
continuous maps w± : T → Z, giving at most 2 connected components. If ∆(θ) ̸≡ 0
and J ⊊ T is nonempty, then every connected component Ik of J is either a closed arc
[ak , bk ] whose endpoints are two distinct roots of P (z) on T or an isolated point {ak } where
∆(ak ) = ∆′ (ak ) = 0 (a root of P (z) of multiplicity at least 2). Since deg P ≤ 4, J has at
most 2 components Ik ; on each Ik , the continuous branches w± coincide at the endpoints, so
π −1 (Ik ) is connected, giving at most 2 connected components in total.

13


• One root θ∗ ∈ T satisfies β(θ∗ ) = 0 and qB (θ∗ ) = 0: At θ∗ , the B-equation vanishes identically,
so π −1 (θ∗ ) is the circle, point, or empty set defined by the C-equation (at most 1 connected
set). Setting z∗ = eiθ∗ , (z − z∗ ) divides β(z), zβ(z), and zqB (z) in C[z], so by (9), (z − z∗ )2
divides P (z) in C[z] (double root of multiplicity at least 2). If ∆(θ) ≡ 0, then w+ = w− on
the single open interval T \ {θ∗ } plus π −1 (θ∗ ) gives at most 2 components. If ∆(θ) ̸≡ 0, the
quotient P (z)/(z − z∗ )2 has degree at most 2, so ∆(θ) has at most 2 roots (counted with
multiplicity) on T \ {θ∗ }:
(i) If ∆ ≥ 0 on all of T, then T \ {θ∗ } is one open interval carrying the two connected graphs
w± , plus π −1 (θ∗ ), giving at most 2 + 1 = 3 components.
(ii) If ∆ ≤ 0 on all of T, then J \ {θ∗ } contains at most one isolated double root (a single
point in Z), giving at most 1 + 1 = 2 components.
(iii) If ∆ changes sign at θ∗ , then θ∗ is a root of P (z) of odd multiplicity 3 (since multiplicity
is at least 2 and deg P ≤ 4), leaving exactly one other sign-changing root a ∈ T \ {θ∗ }.
Then ∆ > 0 on a single half-open arc [a, θ∗ ) (or (θ∗ , a]), on which w+ and w− meet at a
to form 1 connected set, plus π −1 (θ∗ ), giving at most 1 + 1 = 2 components.
(iv) Otherwise ∆ does not change sign at θ∗ and has exactly two sign-changing roots
a, b ∈ T \ {θ∗ }. Either ∆ > 0 on the closed arc [a, b] not containing θ∗ (giving connected
π −1 ([a, b]) plus π −1 (θ∗ ), at most 2 components), or ∆ > 0 on the two half-open arcs
[a, θ∗ ) and (θ∗ , b] (on each of which w+ and w− meet at a or b, forming one connected
set each, plus π −1 (θ∗ ), giving at most 1 + 1 + 1 = 3 components).
In every case, Z(A, B, C) has at most 3 connected components.
Proof of Theorem 5. Let Φ : Mn (C) → Mn (C) (n ≥ 2) be any mixed-unitary quantum channel
of Choi rank r = 3, with operator-system dimension s := dimC (SΦ ). If s ≥ 5, Carathéodory’s
theorem in the (9 − s)-dimensional real affine subspace L constructed below (cf. [8, Theorem 3])
immediately gives rMU (Φ) ≤ 9 − s + 1 ≤ 5. We handle all remaining cases (s ≤ 4) uniformly via
the exact Kraus-span reduction.
PN
P
∗
Let Φ(ρ) =
pj = 1) be any mixed-unitary dej=1 pj Uj ρUj (Uj ∈ U (n), pj > 0,
composition, and choose a basis {K1 , K2 , K3 } ⊂ Mn (C) of the 3-dimensional Kraus span
P
P
∗
KΦ := spanC {U1 , . . . , UN }. Write Uj = 3a=1 (cj )a Ka (cj ∈ C3 ) and set X := N
j=1 pj cj cj ∈
Herm+ (C3 ); since span{c1 , . . . , cN } = C3 , X is strictly positive definite (rank(X) = 3). For
P
any Y ∈ M3 (C), the map Ψch (Y )(ρ) := 3a,b=1 Ya,b Ka ρKb∗ is injective (since {vec(Ka )}3a=1
are linearly independent) and satisfies Ψch (X) = Φ and Ψch (cc∗ )(ρ) = U (c)ρU (c)∗ where
P
U (c) := 3a=1 ca Ka . Consequently, Φ admits an M -term mixed-unitary decomposition if and
P
P
∗
only if X = M
qj = 1) with each U (dj ) unitary.
j=1 qj dj dj (qj > 0,
Define the Hermiticity-preserving linear map T : M3 (C) → SΦ ⊆ Mn (C) by T (Y ) :=
P3
∗
∗
∗
a,b=1 Yb,a Ka Kb , so that T (cc ) = U (c) U (c) and T (M3 (C)) = SΦ has complex dimension s
3
(hence Herm(SΦ ) = T (Herm(C )) has real dimension s). In finite dimension n, U (c) is unitary
if and only if T (cc∗ ) = In . Choose a real basis {B1 , B2 , . . . , Bs } of Herm(SΦ ) with B1 = In and
ℓ)
Tr(Bℓ ) = 0 for 2 ≤ ℓ ≤ s (subtracting Tr(B
n In from each Bℓ , ℓ ≥ 2). For each ℓ ∈ {1, . . . , s},
define Hℓ ∈ Herm(C3 ) by (Hℓ )a,b := n1 Tr(Bℓ Ka∗ Kb ), so that
Tr(Hℓ Y ) =

1
Tr(Bℓ T (Y ))
n

∀Y ∈ Herm(C3 ),

and in particular c∗ Hℓ c = n1 Tr(Bℓ U (c)∗ U (c)). Because T (Herm(C3 )) = Herm(SΦ ) and {Bℓ }sℓ=1
is a basis of Herm(SΦ ), the matrices H1 , . . . , Hs are R-linearly independent in Herm(C3 ), and
T (Y ) = In ⇐⇒ Tr(H1 Y ) = 1 and

Tr(Hℓ Y ) = 0 (2 ≤ ℓ ≤ s).

Moreover, for every nonzero c ∈ C3 , c∗ H1 c = n1 ∥U (c)∥2HS > 0 (since {Ka } is linearly independent),
1/2

1/2

e :=
so H1 > 0 is strictly positive definite. Applying the congruence Ye := H1 Y H1 , X

14


1/2

1/2

H1 XH1
becomes

−1/2

e ℓ := H
> 0, and H
1

−1/2

Hℓ H1

∈ Herm(C3 ) (2 ≤ ℓ ≤ s), the affine constraint space

n

o

e ℓ Ye ) = 0 for 2 ≤ ℓ ≤ s ∼
L := Ye ∈ Herm(C3 ) : Tr(Ye ) = 1, Tr(H
= R9−s ,

and the set of unitary atoms is
n

o

e ℓ v = 0 for 2 ≤ ℓ ≤ s ⊂ L,
K := vv ∗ : v ∈ C3 , ∥v∥ = 1, v ∗ H
e ∈ conv(K) (since Φ is mixed-unitary).
with X
Case s ≤ 3 (self-contained proof; cf. [8, Theorem 5]). There are at most two tracelesse Hermitian constraints H
e 2, H
e 3 (taking H
e 3 = 0 if s = 2 and H
e2 = H
e 3 = 0 if s =
against-X
1/2
1/2
e
e
e
e
∈ M3 (C), whose trace is
1). Form the single complex matrix M := X (H2 + iH3 )X
e
e
e
e
Tr(M ) = Tr(H2 X) + i Tr(H3 X) = 0. By the Toeplitz-Hausdorff convexity of the numerical
range W (M ) := {u∗ M u : ∥u∥ = 1} [11, Section 1.3], 0 = 13 Tr(M ) ∈ conv(σ(M )) ⊆ W (M ), so
∼ 2
there exists a unit vector u1 ∈ C3 with u∗1 M u1 = 0. Restricting M to u⊥
1 = C produces a 2 × 2
traceless matrix M2 , whose numerical range again contains 0 = 12 Tr(M2 ), yielding a unit vector
u2 ⊥ u1 with u∗2 M u2 = 0; completing {u1 , u2 } to an orthonormal basis {u1 , u2 , u3 } of C3 forces
e 1/2 uj ̸= 0, qj := ∥yj ∥2 > 0, and vj := q −1/2 yj
u∗3 M u3 = Tr(M ) − 0 − 0 = 0. Setting yj := X
j
e 2 vj + i v ∗ H
e 3 vj = q −1 u∗ M uj = 0 (hence vj v ∗ ∈ K), P3 qj = Tr(X)
e = 1,
gives ∥vj ∥ = 1, vj∗ H
j=1
j
j
j
j
P
e 1/2 (P uj u∗ )X
e 1/2 = X,
e proving rMU (Φ) = 3 ≤ 5.
and 3j=1 qj vj vj∗ = X
j
e 2, H
e 3, H
e 4 ) ⊂ CP2 under
Case s = 4. Here L ∼
= R5 and K is the continuous image of Z(H
∗
2
e 2, H
e 3, H
e 4 ) is compact with at most 3 connected
the map [v] 7→ vv /∥v∥ . By Lemma 4, Z(H
components (a strict margin below the threshold 5 needed in R5 ), so its continuous image
K⊂L∼
= R5 is a compact subset of R5 having at most 3 ≤ 5 connected components. By the
Fenchel-Bunt theorem [7, 5, 10] (a compact subset of RD with at most D connected components
e ∈ conv(K) is a convex combination of at most D = 5
has Carathéodory number at most D), X
elements of K, proving rMU (Φ) ≤ 5.
Combining all cases (s ≤ 3, s = 4, s ≥ 5) yields M (3) ≤ 5. Sharpness M (3) = MSchur (3) = 5
follows immediately from Theorem 3 at p = 3 (ΦCe in dimension n = 5).
3

7

Multi-Layer Formal Verification, Honest Scope, and Open
Problems

To guarantee zero algebraic slips and full auditability, all computational claims and core algebraic
arguments have been verified across three independent layers (in addition to the self-contained
proofs above):
Layer 1: Zero-float exact cyclotomic and Gaussian-rational verification (scripts/
verify_zero_float.py): pure Python Fraction/int arithmetic implementing
Q(ωp ) (p ∈ {3, 5, 7}) and Q(i) (q = 4) with automated AST self-audit AST = (0, 0, 0)
(zero float literals, zero float calls, zero numerical imports). Certifies exact MUB
overlaps, exact unit diagonal, exact Hermiticity, exact ranks r = p and
s = (p2 + 1)/2 via exact Gaussian elimination over Q(ωp ) and Q(i), unique-difference
combinatorics through n = 15, block-LP extreme vertices, all-integer bounds for
3 ≤ r ≤ 100 (including prime-power-padded Girard comparisons 2qmax (r − 1)), exact
three-quadric discriminant and double-root identities, and three exact negative
controls (equal-weight collapse, two-row drop s = 5 → 4, and two-qubit Pythagorean
continuum without B2 ).
Layer 2: Adversarial independent test suite (tests/test_adversarial.py): 8/8 tests
passing under pytest -v -W error, including independent floating-point spectral
15


verification through p = 11 (n = 61, r = 11, s = 61, N = 61), randomized multi-start
BFGS rigidity searches for p ∈ {3, 5} and q = 4,
exhaustive linear-programming


infeasibility checks over all 64 = 15 (p = 3), 86 = 28 (q = 4), and 15
12 = 455 (p = 5)
proper subsets of size N − 1, general three-quadric CP2 discriminant degree (≤ 2,
FFT residuals < 10−12 ), root/interval counts (≤ 2), and non-Schur s ≤ 3
zero-diagonal decompositions, explicit direct-sum sign-doubling reconstructions, and
four red controls.
Layer 3: Pure-Init Lean 4.36.0 formalization (lean/MixedUnitaryRank): 31/31 public
theorems compiled with lake build --wfail, independently re-checked by
leanchecker --fresh, with zero sorryAx, zero Classical.choice, and zero
native_decide:
• UniqueDifference.lean (8 universal theorems): unique_max_diff_mod,
two_inv_odd, mul_two_inj_odd, triangular_divisible_odd,
count_inclusion_exclusion, pigeonhole_overlap_ge_three,
cyclic_shift_preserves_count, and pigeonhole_shift_overlap_ge_three.
• BlockSupportRigidity.lean (10 universal theorems): full inductive proof of
block_support_lower_bound (≥ m(p − 1) + 1 for all m ≥ 1, p ≥ 2 over
zero-sum integer shifts Zm , which extends to Qm by clearing denominators while
Lemma 3 proves the full Rm statement directly in the text), plus
half_mub_exact_attainment and two_qubit_exact_attainment.
• TwoQubitQ4Algebra.lean (3 theorems): universal Gaussian-integer polynomial
identity walsh_poly_factorization, exhaustive 64-point grid equivalence
unit_grid_exhaustive_8, and b3_b4_orthonormal_and_mub.
• ExactCertP3.lean (6 theorems): exact Z[ω3 ] certification of G3 , unimodularity
of all 25 entries of the 5 atoms, exact unit diagonal and Hermiticity of 27Ce3 ,
exact divisibility by 27, and exact cofactor determinant
det(27(Ce3 ◦ Ce3 )) = 3,351,537 ̸= 0.
• ThreeQuadricDiscriminant.lean (4 universal theorems):
lagrange_norm_identity, three_quadric_discriminant_identity,
double_root_discriminant_factor, and rank3_universal_ceiling_cases.
Honest Scope and Open Problems. Our Lean 4.36.0 mechanization covers the universal
combinatorial, integer block-shift LP, two-qubit algebraic, p = 3 Eisenstein-integer, and threequadric discriminant cores; the real-shift extension in Lemma 3, the complex-analytic inverse
DFT in Theorem 2, the topological branch connectedness in Lemma 4, and the Toeplitz-Hausdorff
and Fenchel-Bunt invocations in Theorem 5 are proved in full detail in the text above rather
than mechanized in Lean. Our results resolve Girard et al.’s Choi-rank-3 problem unconditionally
(M (3) = 5) and establish quadratic mixed-unitary rank growth, leaving two crisp open problems
for future work:
(1) Optimal leading quadratic constant: Corollary 1 establishes 12 ≤ lim inf r→∞ M (r)/r2 ≤
lim supr→∞ M (r)/r2 ≤ 1. Numerical probes at p ∈ {5, 7, 11} indicate that even three WeylHeisenberg MUBs (B∞ , B0 , B1 ) have no non-MUB unbiased vectors when combining all
nonzero shifts t ∈ F×
p rather than only t = 1; if true for all odd primes p, this would yield
N = p2 − 3p + 3 = r2 − s + 1 and establish limr→∞ M (r)/r2 = 1.
(2) Minimal matrix dimension at (r, N ) = (3, 5) and exact M (4): Theorem 3 realizes
(r, N ) = (3, 5) at matrix dimension n = 5, while Girard et al.’s Example 16 realizes
(r, N ) = (3, 4) at n = 4; determining whether every 4 × 4 rank-3 mixed-unitary channel has
mixed-unitary rank at most 4 (making n = 5 strictly minimal for N = 5), and narrowing
the rank-4 bracket 7 ≤ M (4) ≤ 13, remain open.
16


AI-Assistance Disclosure. This work was conducted and verified by Lluis Eriksson using
Google Antigravity as an interactive mathematical research, exact-computation, and Lean 4
formalization assistant. All mathematical proofs, exact certificates, and Lean 4 kernel checks are
self-contained and independently reproducible.

References
[1] R. C. Baker, G. Harman, and J. Pintz, The difference between consecutive primes, II, Proc.
London Math. Soc. (3) 83 (2001), 532-562.
[2] S. Bandyopadhyay, P. O. Boykin, V. Roychowdhury, and F. Vatan, A new proof for the
existence of mutually unbiased bases, Algorithmica 34 (2002), 512-528.
[3] B. V. R. Bhat and R. Devendra, On regions of mixed unitarity for semigroups of unital
quantum channels, arXiv:2512.23598 (2025).
[4] G. Björck, Functions of modulus 1 on Zn whose Fourier transforms have constant modulus,
and “cyclic n-roots”, in: Recent Advances in Fourier Analysis and Its Applications, NATO
ASI Ser. C 315, Kluwer, 1990, pp. 131-140.
[5] L. N. H. Bunt, Bijdrage tot de theorie der convexe puntverzamelingen, Ph.D. thesis, University of Groningen, 1934.
[6] F. Buscemi, On the minimum number of unitaries needed to describe a random-unitary
channel, Phys. Lett. A 360 (2006), 256-258.
[7] W. Fenchel, Über Krümmung und Windung geschlossener Raumkurven, Math. Ann. 101
(1929), 238-252.
[8] M. Girard, D. Leung, J. Levick, C.-K. Li, V. Paulsen, Y. T. Poon, and J. Watrous, On the
mixed-unitary rank of quantum channels, Comm. Math. Phys. 394 (2022), 919-951.
[9] U. Haagerup, Orthogonal maximal abelian ∗-subalgebras of the n × n matrices and cyclic
n-roots, in: Operator Algebras and Quantum Field Theory (Rome, 1996), International
Press, 1997, pp. 296-322.
[10] O. Hanner and H. Rådström, A generalization of a theorem of Fenchel, Proc. Amer. Math.
Soc. 2 (1951), 589-593.
[11] R. A. Horn and C. R. Johnson, Topics in Matrix Analysis, Cambridge University Press,
1991.
[12] I. D. Ivonović, Geometrical description of quantal state determination, J. Phys. A: Math.
Gen. 14 (1981), 3241-3245.
[13] P. Mandayam, S. Bandyopadhyay, M. Grassl, and W. K. Wootters, Unextendible mutually
unbiased bases from Pauli classes, Quantum Inf. Comput. 14 (2014), 823-844.
[14] J. Watrous, The Theory of Quantum Information, Cambridge University Press, 2018.
[15] W. K. Wootters and B. D. Fields, Optimal state-determination by mutually unbiased
measurements, Ann. Phys. 191 (1989), 363-381.

17

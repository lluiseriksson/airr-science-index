# Universal Heilmann-Lieb Matching Factorization, Orthogonal-Unitary Euler-Rolle Interlacing, and Complete Resolution of Finite Free Commutator Real-Rootedness up to Dimension Six

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PE27FMFNK991A0V/](https://airr.science/papers/ARR-2026-5PE27FMFNK991A0V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PE27FMFNK991A0V/ARR-2026-5PE27FMFNK991A0V-v1.pdf](https://airr.science/papers/ARR-2026-5PE27FMFNK991A0V/ARR-2026-5PE27FMFNK991A0V-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PE27FMFNK991A0V` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Combinatorics
- **Keywords:** finite free probability, finite free commutator, Heilmann-Lieb matching polynomial, Selberg integral, Euler-Rolle interlacing, Jacobi polynomials, Clausen hypergeometric identity, Timofte half-degree principle, Putinar Positivstellensatz, real-rooted polynomials, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.13/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265pe27fmfnk991a0v.v1](https://n2t.net/ark:/77985/a1arr20265pe27fmfnk991a0v.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Heilmann-Lieb Matching Factorization, Orthogonal-Unitary Euler-Rolle Interlacing, and Complete Resolution of Finite Free Commutator Real-Rootedness up to Dimension Six. AIRR.SCIENCE, ARR-2026-5PE27FMFNK991A0V (v1). https://airr.science/papers/ARR-2026-5PE27FMFNK991A0V/

```bibtex
@article{arr_2026_5pe27fmfnk991a0v,
  author  = {Lluis Eriksson},
  title   = {{Universal Heilmann-Lieb Matching Factorization, Orthogonal-Unitary Euler-Rolle Interlacing, and Complete Resolution of Finite Free Commutator Real-Rootedness up to Dimension Six}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PE27FMFNK991A0V (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PE27FMFNK991A0V/},
}
```

## Abstract

We resolve Open Conjecture 5.3 of Campbell, Morales, and Perales (SIGMA 21, 2025) on the real-rootedness of the finite free commutator p_A boxminus_d p_B(x) = E_{U~U(d)}[det(x I_d - i[A, UBU*])] for all Hermitian matrices A, B in H_d(C) up to dimension d = 6, and establish an exact structural framework valid in all dimensions d >= 2. First, without invoking Weingarten calculus, we prove by an elementary leading-degree descent and multilinear translation-rigidity argument that the space V_{2j,d} of degree-2j symmetric, translation-invariant, rank-(j-1)-vanishing polynomials of coordinate degree at most 2 is one-dimensional for all j >= 1 and d >= 2j, spanned by the Heilmann-Lieb j-matching polynomial M_j(a) = sum_{|E|=j} prod_{{u,v} in E} (a_u - a_v)^2. Consequently, for every S_d-bi-invariant, complex-conjugation-invariant probability measure mu on U(d), the expected commutator characteristic polynomial factorizes universally as sum_{j=0}^{floor(d/2)} (-1)^j kappa_{d,j}^{(mu)} M_j(A) M_j(B) x^{d-2j} for all real diagonal matrices A, B, and hence for all Hermitian A, B in H_d(C) under unitarily bi-invariant mu (Haar U(d)) and all real symmetric A, B in Sym_d(R) under orthogonally bi-invariant mu (Haar O(d)). Evaluating at rank-j projections via Halmos's two-projections decomposition and Selberg's integral yields in closed form kappa_{d,j}^{U(d)} = j!/((d)_{2j}(d+1)_j) and kappa_{d,j}^{O(d)} = j!/((d)_{2j}(d+2)_j), together with the exact finite free symmetrization formula (p_A boxplus_d p_{-A})(x) = sum (-1)^j M_j(A) x^{d-2j}/(d)_j and exact derangement cycle-type collapse A_lambda(a) = c_lambda M_m(a) with explicit integer formula c_lambda = (-1)^{m+s}|C_{lambda/2}|. Second, introducing the continuous deformation parameter nu >= 0 (nu = 1 unitary, nu = 2 orthogonal), we prove an exact Euler-Rolle differential shift q_{A,B}^{(nu+1)}(y) = (d+nu+1)^{-1}(y d/dy + d - m + nu + 1) q_{A,B}^{(nu)}(y), unconditionally proving that unitary real-rootedness entails orthogonal real-rootedness with strict root interlacing for all d >= 2, and propagating real-rootedness to all nu in Z_{>=1} U [m-1, infinity) via Jacobi multipliers. At the critical boundary nu = 0, Clausen's hypergeometric square identity gives q_{P_m,P_m}^{(0)}(y) = (-1)^m binom(2m,m)^{-2} P_m(sqrt(1-4y))^2 for every m >= 1; an exact harmonic/Beta-integral formula proves strict nonvanishing of d/dnu q_{P_m,P_m}^{(nu)}(y_r)|_{nu=0} at every double root y_r in (0, 1/4) (and absence of all real roots on nu in (-1, 0) for every even m >= 2). Third, combining a compact p_4-maximizer e_4-affinity reduction (Timofte's half-degree principle), a two-branch Lagrange and double-root-splitting elimination of 5- and 6-level spectra, an exact bijection for the (3,1,1,1) stratum, and a two-cone Putinar integer-Gram decomposition for (2,2,1,1) (printed in full in Appendix A), we certify sharp polynomial lower and upper envelopes on the d = 6 matching moment region and close the nu = 0 cubic discriminant unconditionally for all spectra, thereby proving real-rootedness for all d <= 6 and all nu in {0} U Z_{>=1} U [m-1, infinity). All core algebraic identities, Sylvester-Schur positive-definite Gram matrices, and envelope inequalities are machine-verified over Z in zero-import constructive Lean 4.36.0 (45/45 theorems, zero sorry, zero Classical.choice, -DwarningAsError=true) and independently cross-checked by 17 AST-pure exact-Q SHA-256 certificates (C01-C17) and 72 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-5PE27FMFNK991A0V v1 [Mathematics] 9 Dec 2026

Universal Heilmann–Lieb Matching Factorization,
Orthogonal–Unitary Euler–Rolle Interlacing, and
Complete Resolution of Finite Free Commutator
Real-Rootedness up to Dimension Six
Lluis Eriksson
Independent Research Laboratory (airr.science)
editor@airr.science

December 2026

Abstract
We resolve Open Conjecture 5.3 of Campbell, Morales, and Perales (SIGMA 21, 2025) on the
real-rootedness of the finite free commutator pA ⊟d pB (x) = EU ∼U (d) [det(xId −i[A, U BU ∗ ])] for
all Hermitian matrices A, B ∈ Hd (C) up to dimension d = 6, and establish an exact structural
framework valid in all dimensions d ≥ 2. First, without invoking Weingarten calculus, we
prove by an elementary leading-degree descent and multilinear translation-rigidity argument
that the space V2j,d of degree-2j symmetric, translation-invariant, rank-(j − 1)-vanishing
polynomials of coordinate degree at most 2 is one-dimensionalPfor all Q
j ≥ 1 and d ≥ 2j,
spanned by the Heilmann–Lieb j-matching polynomial Mj (a) = |E|=j {u,v}∈E (au − av )2 .
Consequently, for every Sd -bi-invariant, complex-conjugation-invariant probability measure
µ on U (d), the expected commutator characteristic polynomial factorizes universally as
P⌊d/2⌋
d−2j
j (µ)
for all real diagonal matrices A, B, and hence for all
j=0 (−1) κd,j Mj (A)Mj (B)x
Hermitian A, B ∈ Hd (C) under unitarily bi-invariant µ (in particular Haar U (d)) and for
all real symmetric A, B ∈ Symd (R) under orthogonally bi-invariant µ (in particular Haar
O(d)). Evaluating at rank-j projections via Halmos’s two-projections decomposition and
U (d)
O(d)
Selberg’s integral yields in closed form κd,j = j!/((d)↓2j (d + 1)↓j ) for Haar U (d) and κd,j =
j!/((d)↓2j (d + 2)↓j ) for Haar O(d), together with the exact finite free symmetrization formula
P⌊d/2⌋
(pA ⊞d p−A )(x) = j=0 (−1)j Mj (A)xd−2j /(d)↓j and exact derangement cycle-type collapse
Aλ (a) = cλ Mm (a) with explicit integer formula cλ = (−1)m+s |Cλ/2 |. Second, introducing the
continuous deformation parameter ν ≥ 0 (ν = 1 unitary, ν = 2 orthogonal), we prove an
(ν+1)
(ν)
d
exact Euler–Rolle differential shift qA,B (y) = (d + ν + 1)−1 (y dy
+ d − m + ν + 1)qA,B (y),
which unconditionally implies that unitary real-rootedness entails orthogonal real-rootedness
with strict root interlacing for all d ≥ 2, and propagates real-rootedness to all ν ∈ Z≥1 ∪
[m − 1, ∞) via Jacobi multipliers. At the critical boundary ν = 0, Clausen’s hypergeometric
−2
√
(0)
square identity gives qPm ,Pm (y) = (−1)m 2m
Pm ( 1 − 4y)2 for every m ≥ 1; an exact
m
(ν)

harmonic/Beta-integral formula proves strict nonvanishing of ∂ν qPm ,Pm (yr )|ν=0 at every
double root yr ∈ (0, 1/4) (and absence of all real roots on ν ∈ (−1, 0) for every even m ≥ 2),
rigorously establishing real splitting for small ν > 0 and complex conjugate emergence for
ν < 0. Third, combining a compact p4 -maximizer e4 -affinity reduction (Timofte’s half-degree
principle), a two-branch Lagrange and double-root-splitting elimination of 5- and 6-level
spectra, an exact bijection for the (3, 1, 1, 1) stratum, and a two-cone Putinar integer-Gram
decomposition for (2, 2, 1, 1) (printed in full in Appendix A), we certify sharp polynomial
lower and upper envelopes on the d = 6 matching moment region and close the ν = 0
cubic discriminant unconditionally for all spectra, thereby proving real-rootedness for all
d ≤ 6 and all ν ∈ {0} ∪ Z≥1 ∪ [m − 1, ∞). All core algebraic identities, Sylvester–Schur
positive-definite Gram matrices, and envelope inequalities are machine-verified over Z in
zero-import constructive Lean 4.36.0 (45/45 theorems, zero sorry, zero Classical.choice,

1


-DwarningAsError=true) and independently cross-checked by 17 exact-Q SHA-256 certificates
and 72 adversarial tests.

1

Introduction and Main Results

Finite free probability, initiated by Marcus, Spielman, and Srivastava [10] and developed systematically by Marcus [9] and Arizmendi–Perales [1], replaces asymptotic free convolutions of
random matrices by exact expected characteristic polynomials of finite-dimensional randomly
rotated matrices. Given two d × d Hermitian matrices A, B ∈ Hd (C) with characteristic polynomials pA (x) = det(xId − A) and pB (x) = det(xId − B), the finite free additive convolution
pA ⊞d pB (x) = EU ∼U (d) [det(xId − (A + U BU ∗ ))] preserves real-rootedness for every d ≥ 1 [10].
A natural non-commutative counterpart is the finite free commutator, introduced by Campbell [3] via unitary Weingarten calculus and studied further by Campbell, Morales, and Perales [4]:
h

i

(pA ⊟d pB )(x) := EU ∼U (d) det xId − i[A, U BU ∗ ] ,

[A, X] := AX − XA,

(1)

where U is drawn from normalized Haar measure on the unitary group U (d). Since i[A, U BU ∗ ] is
Hermitian and complex conjugation U 7→ Ū preserves Haar measure while mapping i[A, U BU ∗ ]
to −i[A, Ū B Ū ∗ ], the polynomial (1) is always monic of degree d and has the parity of d:
(1)

(pA ⊟d pB )(x) = xd−2m qA,B (x2 ),

m := ⌊d/2⌋,

(2)

(1)

where qA,B (y) is a monic polynomial of degree m in y = x2 . Thus (pA ⊟d pB )(x) is real-rooted if
(1)

and only if all m roots of qA,B (y) lie in [0, ∞). In [4, Conjecture 5.3], Campbell, Morales, and
Perales conjectured that pA ⊟d pB is real-rooted for all real-rooted monic polynomials pA , pB of
degree d (equivalently, all A, B ∈ Hd (C)). Previously, real-rootedness was verified only for special
hypergeometric and projection families [3, 4]; even for d = 4, 5, 6 with general asymmetric spectra,
no proof was known, nor was the relationship between Haar U (d) and Haar O(d) commutators
understood.
In this paper we develop a self-contained structural theory of finite free commutators across
all dimensions d ≥ 2 and resolve Conjecture 5.3 unconditionally for all arbitrary spectra up to
d = 6, for both Haar U (d) and Haar O(d) as well as a one-parameter continuous family indexed
by ν ≥ 0.

1.1

Statement of Main Theorems

Throughout, for a = (a1 , . . . , ad ) ∈ Cd and j ∈ {0, 1, . . . , ⌊d/2⌋}, define the Heilmann–Lieb
j-matching invariant (the j-th monomer–dimer matching coefficient of Kd with squared edge
weights (au − av )2 , cf. [8])
Mj (a) :=

X

Y

(au − av )2 ,

M0 (a) := 1,

(3)

{u,v}∈E
E⊂( )
|E|=j, E matching
[d]
2

where the sum runs over all matchings of size j in the complete graph Kd (so |E| = j pairwise
disjoint unordered edges). For A ∈ Hd (C) with eigenvalues a1 , . . . , ad , we write Mj (A) :=
Q
↓
Mj (a1 , . . . , ad ). We also use falling factorials (z)↓k := k−1
r=0 (z − r) with (z)0 := 1.
Definition 1.1 (Matching invariant space). For j ≥ 1 and d ≥ 2j, let V2j,d ⊂ C[a1 , . . . , ad ]Sd
denote the complex vector space of symmetric polynomials F (a1 , . . . , ad ) that are:
(i) homogeneous of total degree 2j;
(ii) translation-invariant: F (a1 + c, . . . , ad + c) = F (a1 , . . . , ad ) for all c ∈ C;
(iii) rank-(j − 1)-vanishing: F (a1 , . . . , aj−1 , 0, . . . , 0) ≡ 0;
2


(iv) of coordinate degree at most 2: degak (F ) ≤ 2 for every k ∈ {1, . . . , d}.
Theorem 1.2 (All-d, all-j uniqueness of the Heilmann–Lieb matching invariant). For every
integer j ≥ 1 and every d ≥ 2j,
dimC V2j,d = 1,

V2j,d = C · Mj (a1 , . . . , ad ).

Theorem 1.2 requires no Weingarten calculus, symmetric-function character tables, or immanant identities: its proof (Section 2) is an elementary induction on j via leading-a2d descent and
multilinear translation rigidity. Its immediate structural payoff is complete universality across
invariant ensembles.
Theorem 1.3 (Universal matching factorization, Selberg constants, symmetrization, and cycle
collapse). Let d ≥ 2 and m = ⌊d/2⌋.
(a) Universal factorization. For every probability measure µ on U (d) that is left- and
right-Sd -invariant (under permutation matrices) and invariant under complex conjugation
(µ)
(µ)
U 7→ Ū , there exist universal constants κd,j ∈ R (0 ≤ j ≤ m, with κd,0 = 1) such that for
all real diagonal matrices A = diag(a1 , . . . , ad ) and B = diag(b1 , . . . , bd ),
h

i

EU ∼µ det xId − i[A, U BU ∗ ]

=

m
X

(µ)

(−1)j κd,j Mj (A)Mj (B) xd−2j .

(4)

j=0

In particular, (4) holds for all Hermitian matrices A, B ∈ Hd (C) whenever µ is unitarily
bi-invariant (such as Haar U (d)), and for all real symmetric matrices A, B ∈ Symd (R)
whenever µ is orthogonally bi-invariant (such as Haar O(d)).
(b) Exact Haar U (d) and Haar O(d) Selberg constants. For normalized Haar measure
on U (d) (all A, B ∈ Hd (C)) and on O(d) (all A, B ∈ Symd (R)),
U (d)

κd,j

=

j!
(d)↓2j (d + 1)↓j

,

O(d)

κd,j

=

j!

(0 ≤ j ≤ m).

(d)↓2j (d + 2)↓j

(5)

(c) Exact finite free symmetrization. For all A ∈ Hd (C), the finite free additive symmetrization (pA ⊞d p−A )(x) = EU ∼U (d) [det(xId − (A − U AU ∗ ))] satisfies
Symd (pA )(x) := (pA ⊞d p−A )(x) =

m
X

(−1)j

j=0

Mj (A)
(d)↓j

xd−2j ,

(6)

and is real-rooted for every A ∈ Hd (C).
(d) Exact cycle-type collapse. For every m ≥ 1 and every derangement cycle partition λ ⊢ 2m
P
Q
(no part equal to 1), the signed weighted cycle sum Aλ (a) := π∈Cλ sgn(π) 2m
r=1 (ar − aπ(r) )
over the conjugacy class Cλ ⊂ S2m satisfies Aλ (a) = cλ Mm (a) with
(

cλ =

0,
(−1)m+s |Cλ/2 | ∈ Z,

if λ contains an odd part,
if λ = (2ℓ1 , . . . , 2ℓs ) with λ/2 := (ℓ1 , . . . , ℓs ) ⊢ m,

(7)

where |Cλ/2 | is the size of the conjugacy class of cycle type λ/2 in Sm .
Prompted by (5), define for every real parameter ν > −(d − m + 1) and A, B ∈ Hd (C) the
reduced commutator polynomial
(ν)

qA,B (y) :=

m
X

(−1)j

j=0

j! Mj (A)Mj (B)
(d)↓2j (d + ν)↓j

y m−j ,

m = ⌊d/2⌋,

(8)

so that ν = 1 recovers Haar U (d), ν = 2 recovers Haar O(d), and ν = 0 is the critical deformation
boundary.
3


Theorem 1.4 (Euler–Rolle interlacing ladder and Clausen–Legendre phase boundary). Let d ≥ 2,
m = ⌊d/2⌋, and A, B ∈ Hd (C).
(a) Exact Euler–Rolle differential shift. For every ν > −(d − m + 1),
(ν+1)
qA,B (y)

d
1
(ν)
y
=
+ d − m + ν + 1 qA,B (y)
d+ν+1
dy

y −(d−m+ν) d  d−m+ν+1 (ν)
=
y
qA,B (y) .
d + ν + 1 dy


(ν)

(9)

(ν+1)

Consequently, whenever qA,B (y) has all m roots in [0, ∞), so does qA,B (y), and their positive
(ν)

roots interlace (strictly whenever qA,B has m simple positive roots). In particular, for every
d ≥ 2 and every pair of spectra (a, b) ∈ Rd × Rd (realized by A, B ∈ Hd (C) for Haar U (d)
and A, B ∈ Symd (R) for Haar O(d)), unitary real-rootedness (ν = 1) unconditionally implies
(O)
(U )
(O)
(U )
orthogonal real-rootedness (ν = 2) with interlacing 0 ≤ y1 ≤ y1 ≤ · · · ≤ ym ≤ ym .
(ν )

0
(b) Continuous Jacobi propagation. If qA,B
(y) has all roots in [0, ∞) for some ν0 ≥ 0, then

(ν)

qA,B (y) has all roots in [0, ∞) for every ν ∈ {ν0 + k : k ∈ Z≥0 } ∪ [ν0 + m − 1, ∞).
(c) Clausen–Legendre critical boundary at ν = 0. For every m ≥ 1, d = 2m, and balanced
rank-m projections Pm = diag(1m , 0m ),
(0)

qPm ,Pm (y) =

(−1)m 
2m2

Pm

p

1 − 4y

 2

(10)

,

m
(0)

where Pm denotes the degree-m Legendre polynomial. Thus at ν = 0, qPm ,Pm has ⌊m/2⌋
exact double roots yr ∈ (0, 1/4) (plus the simple root y = 1/4 when m is odd). For every
m ≥ 2, each double root satisfies the exact nonvanishing derivative identity
(−1)m

1 tm
∂ (ν)
(0)
qPm ,Pm (yr )
= −
(−1)m qPm ,Pm (tyr ) dt < 0,
∂ν
1
−
t
0
ν=0

Z

(11)

so there exists ϵm > 0 such that every double root yr splits into two strictly separated positive
real roots for ν ∈ (0, ϵm ) (with global real-rootedness on Z≥1 ∪ [m − 1, ∞) by (b)) and into
a non-real complex conjugate pair for ν ∈ (−ϵm , 0). Moreover, for every even m ≥ 2 and
(ν)
every ν ∈ (−1, 0), qPm ,Pm (y) > 0 for all y ∈ R (zero real roots).
Our main resolution theorem closes Conjecture 5.3 of [4] unconditionally up to d = 6 right
down to the critical boundary ν = 0.
Theorem 1.5 (Complete resolution of Conjecture 5.3 for d ≤ 6 and all ν ∈ {0}∪Z≥1 ∪[m−1, ∞)).
For every d ∈ {2, 3, 4, 5, 6}, every pair of Hermitian matrices A, B ∈ Hd (C), and every ν ∈
(ν)
{0} ∪ Z≥1 ∪ [⌊d/2⌋ − 1, ∞), the reduced commutator polynomial qA,B (y) has all ⌊d/2⌋ roots
in [0, ∞); hence (pA ⊟d pB )(x) is real-rooted for all A, B ∈ Hd (C) under Haar U (d), and the
orthogonal commutator EO∼O(d) [det(xId − i[A, OBOT ])] is real-rooted for all real symmetric
A, B ∈ Symd (R) under Haar O(d). More sharply, letting a2 = Tr(Ã2 ) and b2 = Tr(B̃ 2 ) for the
traceless parts Ã = A − TrdA Id , B̃ = B − TrdB Id :
(ν)

(a) Dimension d = 4: For all ν ≥ 0, the quadratic discriminant ∆2 (qA,B ) satisfies the sharp
universal lower bound
16ν
(ν) 
∆2 qA,B ≥
a2 b2 ,
(12)
36(4 + ν)2 (3 + ν) 2 2
1 2 2
2 2 2
with equality attained at A = B = P2 ( 225
a2 b2 for U (4), 405
a2 b2 for O(4), and 0 at ν = 0).

4


(b) Dimension d = 5: The quadratic discriminant is strictly positive even at the critical
boundary ν = 0:
(0) 

∆2 qA,B

≥

1 2 2
a b ,
216 2 2

(1) 

∆2 qA,B

≥

25 2 2
a b ,
5184 2 2

(13)

both sharp at balanced 2-vs-3 projections P2 = diag(3, 3, −2, −2, −2).
(c) Dimension d = 6: Defining the normalized matching ratios u2 (A) := M2 (A)/M1 (A)2 and
u3 (A) := M3 (A)/M1 (A)3 for non-scalar A ∈ H6 (C), every spectrum lies in the certified
polynomial envelope E6 :
3
32
u2 (A) −
135
16


≤ u3 (A) ≤
+


1
u2 (A)2 1 + 3u2 (A) ,
10

2
0 ≤ u2 (A) ≤ ,
9

(14)

with both bounds tight at the extremal projections P1 , P2 , P3 . Moreover, for all (u2 , u3 ) and
(v2 , v3 ) in E6 , the rescaled ν = 0 cubic z 3 − z 2 + 6u2 v2 z − 405u3 v3 has three nonnegative
real roots, propagating to all ν ∈ Z≥1 ∪ [2, ∞) by Theorem 1.4.
Remark 1.6 (Symplectic boundary β = 4). Although ν = 2/β equals 1 for U (d) (β = 2)
and 2 for O(d) (β = 1), the compact symplectic group Sp(m) (β = 4) does not correspond to
ν = 1/2 for general spectra. For quaternionic Hermitian matrices A, B ∈ Hm (H) (realized as
2m×2m complex matrices commuting with JK, where J 2 = −I and K is complex conjugation), the
commutator i[A, SBS ∗ ] satisfies Ji[A, SBS ∗ ]J −1 = −i[A, SBS ∗ ] rather than +i[A, SBS ∗ ]. While
two quaternionic projections still exhibit Kramers doubling on i[Pj , SPj S ∗ ], general asymmetric
spectra break Kramers degeneracy into m distinct ±λ pairs outside the ν-family (8).

2

Uniqueness of the Heilmann–Lieb Matching Invariant (Proof
of Theorem 1.2)

Proof of Theorem 1.2. We first verify that Mj ∈ V2j,d for all j ≥ 1 and d ≥ 2j. Homogeneity of
degree 2j, Sd -symmetry, and translation invariance are immediate from (3) since every edge factor
(au − av )2 depends only on differences. For condition (iii), if aj = aj+1 = · · · = ad = 0, then at
most j − 1 coordinates are nonzero; in any j-matching E of Kd , the j edges are vertex-disjoint, so
by the pigeonhole principle at least one edge {u, v} ∈ E has both endpoints in {j, . . . , d}, forcing
(au − av )2 = 0 and hence Mj (a1 , . . . , aj−1 , 0, . . . , 0) = 0. For condition (iv), any fixed vertex
k ∈ [d] belongs to at most one edge of any matching E, so degak (Mj ) ≤ 2. Moreover, Mj ̸≡ 0
since evaluating at a = (1j , 0d−j ) gives Mj (1j , 0d−j ) = (d − j)↓j ≥ j! > 0. Thus dim V2j,d ≥ 1.
We now prove dim V2j,d ≤ 1 by induction on j ≥ 1.
Base case j = 1 (d ≥ 2). Every homogeneous degree-2 symmetric polynomial in a1 , . . . , ad
P
has the form F (a) = αp2 (a)+βp1 (a)2 , where pk (a) := di=1 aki . Translation invariance F (a+c1) =
F (a) requires the coefficient of cp1 (a) to vanish:
0 =

d
F (a + c1)
= (2α + 2dβ)p1 (a),
dc
c=0

so α = −dβ and F (a) = −β(dp2 (a) − p1 (a)2 ) = −βM1 (a). Hence dim V2,d = 1.
Inductive step (j ≥ 2, d ≥ 2j). Assume dim V2(j−1),d′ = 1 for all d′ ≥ 2(j − 1), and let
F ∈ V2j,d . Since degad (F ) ≤ 2, expand F in powers of ad :
F (a1 , . . . , ad−1 , ad ) = a2d G(a1 , . . . , ad−1 ) + ad H(a1 , . . . , ad−1 ) + K(a1 , . . . , ad−1 ).

(15)

We verify that G ∈ V2(j−1),d−1 (noting d − 1 ≥ 2j − 1 > 2(j − 1)):
• G is symmetric in a1 , . . . , ad−1 , homogeneous of degree 2j − 2, and satisfies degak (G) ≤
degak (F ) ≤ 2 for every k ≤ d − 1.
5


• Translation invariance: For any c ∈ C, expanding F (a1 + c, . . . , ad−1 + c, ad + c) =
F (a1 , . . . , ad−1 , ad ) in powers of ad and extracting the coefficient of a2d yields G(a1 +
c, . . . , ad−1 + c) = G(a1 , . . . , ad−1 ) identically, since ad (ad + c) contributes at most degree 1
in ad from H and degree 0 from K.
• Rank-(j − 2) vanishing: Setting aj−1 = · · · = ad−1 = 0 leaves at most j − 1 nonzero
coordinates (a1 , . . . , aj−2 , ad ) in F . By condition (iii) and Sd -symmetry, the restriction
F (a1 , . . . , aj−2 , 0, . . . , 0, ad ) vanishes identically as a polynomial in ad . Extracting [a2d ] gives
G(a1 , . . . , aj−2 , 0, . . . , 0) ≡ 0.
By the induction hypothesis, G(a1 , . . . , ad−1 ) = αMj−1 (a1 , . . . , ad−1 ) for some α ∈ C.
On the other hand, in Mj (a1 , . . . , ad ), a matching E contributes to [a2d ]Mj if and only if d
is matched to some vertex u ∈ {1, . . . , d − 1}, while the remaining j − 1 edges form a (j − 1)matching E ′ on {1, . . . , d − 1} \ {u}. Equivalently, every (j − 1)-matching E ′ on {1, . . . , d − 1}
leaves (d − 1) − 2(j − 1) = d − 2j + 1 ≥ 1 unmatched vertices u to pair with d, each contributing
+a2d from (ad − au )2 . Therefore
[a2d ] Mj (a1 , . . . , ad ) = (d − 2j + 1) Mj−1 (a1 , . . . , ad−1 ).

(16)

Since d − 2j + 1 ≥ 1, the difference
Fe (a) := F (a) −

α
Mj (a) ∈ V2j,d
d − 2j + 1

satisfies [a2d ]Fe ≡ 0, i.e. degad (Fe ) ≤ 1. By Sd -symmetry, degak (Fe ) ≤ 1 for every k ∈ {1, . . . , d}, so
Fe is a homogeneous, symmetric, multilinear polynomial of degree 2j. The only such polynomials
P
are scalar multiples of the elementary symmetric polynomial e2j (a) = 1≤i1 <···<i2j ≤d ai1 · · · ai2j , so
Fe = γe2j for some γ ∈ C. Differentiating the translation-invariance identity γe2j (a+c1) = γe2j (a)
at c = 0 gives
0 = γ(d − 2j + 1) e2j−1 (a).
Because d ≥ 2j ≥ 2, both d − 2j + 1 ≥ 1 and e2j−1 (a) ̸≡ 0, forcing γ = 0. Thus Fe ≡ 0, so
α
F = d−2j+1
Mj , completing the induction.
Remark 2.1 (Concrete low-degree power-sum formulas). For traceless a ∈ Cd (p1 (a) = 0),
P
P
Theorem 1.2 together with the inclusion-exclusion identity 2M2 (a) = M1 (a)2 − di=1 ( k̸=i (ai −
P
ak )2 )2 + i<k (ai − ak )4 yields for all d ≥ 4:
M1 (a) = dp2 ,

2M2 (a) = (d2 − 3d + 3)p22 − d(d − 1)p4 ,

(17)

and for d = 6 (traceless a ∈ C6 ),
3M3 (a) = 18p32 − 96p2 p4 − 38p23 + 120p6 .

(18)

All identities (17) (d = 4, 5, 6) and (18) (for symmetric spectra, and over all traceless spectra in
exact-Q certificate C03) are verified in Lean 4 (thm01–thm05) and Python.

3

Universal Factorization, Selberg Constants, Symmetrization,
and Cycle Collapse (Proof of Theorem 1.3)

Proof of Theorem 1.3. (a) Universal factorization. Let A = diag(a1 , . . . , ad ) and B =
diag(b1 , . . . , bd ) be real diagonal matrices, and define Φµ (a, b; x) := EU ∼µ [det(xId − i[A, U BU ∗ ])].
Since U 7→ Ū preserves µ and i[A, U BU ∗ ] = −i[A, Ū B Ū ∗ ] for real diagonal A, B, we have
Φµ (a, b; −x) = (−1)d Φµ (a, b; x), so all coefficients of xd−(2j+1) vanish identically. Notice also that
if µ is unitarily bi-invariant, diagonalizing A = VA DA VA∗ and B = VB DB VB∗ with VA , VB ∈ U (d)
reduces any A, B ∈ Hd (C) to the diagonal case via U 7→ VA∗ U VB ; similarly, if µ is orthogonally
6


bi-invariant, diagonalizing A, B ∈ Symd (R) by orthogonal matrices VA , VB ∈ O(d) reduces to
the diagonal case via U 7→ VAT U VB . (Without U (d)- or O(d)-bi-invariance, non-diagonal A, B
need not reduce
to their eigenvalues; e.g. for Haar O(2), A = diag(1, −1) and complex Hermitian

0
i
B = −i 0 ∈
/ Sym2 (R) satisfy OBOT = (det O)B for all O ∈ O(2), giving x2 − 4 rather than
2
x − 2.)
For each j ∈ {1, . . . , m}, let Fj (a; b) := (−1)j [xd−2j ]Φµ (a, b; x). Fix b ∈ Rd . We check that
a 7→ Fj (a; b) lies in V2j,d :
(i) Sd -symmetry in a follows from left-Sd -invariance of µ; homogeneity of degree 2j follows
from scaling A 7→ λA, x 7→ λx.
(ii) Translation invariance follows from [A + cId , U BU ∗ ] = [A, U BU ∗ ].
(iii) Rank-(j − 1) vanishing: if rank(A) ≤ j − 1, then for every U ∈ U (d),
rank i[A, U BU ∗ ] = rank A(U BU ∗ ) − (U BU ∗ )A ≤ 2 rank(A) ≤ 2j − 2 < 2j,


so every 2j × 2j principal minor of i[A, U BU ∗ ] vanishes pointwise, hence [xd−2j ] det(xId −
i[A, U BU ∗ ]) = 0.
(iv) Coordinate degree ≤ 2: writing X = U BU ∗ and M = i[A, X], we have Mpq = i(ap − aq )Xpq ,
so Mkk = 0 and the variable ak appears only in row k and column k of xId − M (and linearly
in each). By multilinearity of the determinant in rows and columns, degak det(xId − M ) ≤ 2
pointwise for every U ∈ U (d), hence degak Fj (·; b) ≤ 2.
By Theorem 1.2, Fj (a; b) = ψj (b) Mj (a) for some polynomial ψj (b). Now observe that det(xId −
i[A, U BU ∗ ]) = det(xId − i[U ∗ AU, B]). Writing Y = U ∗ AU , the matrix N = i[Y, B] has entries
Npq = iYpq (bq −bp ), so Nkk = 0 and bk again appears linearly only in row k and column k of xId −N .
Together with right-Sd -invariance of µ, translation invariance in B, and rank(i[Y, B]) ≤ 2 rank(B),
(µ)
this proves ψj ∈ V2j,d . Applying Theorem 1.2 a second time yields ψj (b) = κd,j Mj (b), proving (4).
(b) Exact Selberg constants for Haar U (d) and Haar O(d). Fix 1 ≤ j ≤ m and
evaluate (4) at A = B = Pj := diag(1j , 0d−j ). A j-matching of Kd contributes 1 to Mj (Pj ) if
and only if each of its j edges pairs one of the j unit coordinates with one of the d − j zero
coordinates, and 0 otherwise; hence
!

Mj (Pj ) =

d−j
j! = (d − j)↓j .
j

(19)

∗
On the left-hand side of (4), by Halmos’s two-projections CS decomposition,
Pj and

√ U Pj U

simultaneously block-diagonalize into j two-dimensional blocks ( 10 00 ) and

√

tr

tr (1−tr )

tr (1−tr )

1−tr

(plus a (d − 2j)-dimensional zero block), where t1 , . . . , tj ∈ [0, 1] are the eigenvalues of the
∗
∗
j×
p j Jacobi block W = Pj U Pj U Pj . On the r-th 2 × 2 block, i[Pj , U Pj U ] has eigenvalues
± tr (1 − tr ), so
det xId − i[Pj , U Pj U ∗ ] = xd−2j


j
Y

x2 − tr (1 − tr ) ,


r=1

and extracting (−1)j [xd−2j ] yields

(µ)

κd,j Mj (Pj )2 = EU ∼µ 

j
Y



tr (1 − tr ) .

(20)

r=1

For Haar U (d) (β = 2) and Haar O(d) (β = 1), the joint probability density of (t1 , . . . , tj ) on
[0, 1]j is the classical Jacobi β-ensemble [7]
j

ρd,j,β (t1 , . . . , tj ) =

Y
Y
1
|tr − ts |2λ
tα−1
(1 − tr )γ−1 ,
r
Sj (α, γ, λ) 1≤r<s≤j
r=1

7


with λ = β/2, α = β/2, and γ = β2 (d − 2j + 1), where Selberg’s integral [12] evaluates to
Sj (α, γ, λ) =

j−1
Y

Γ(α + rλ) Γ(γ + rλ) Γ(1 + (r + 1)λ)
.
Γ(α + γ + (j + r − 1)λ) Γ(1 + λ)
r=0

Hence the expectation (20) equals the Gamma-function ratio
j−1

Y
Sj (α + 1, γ + 1, λ)
(α + rλ)(γ + rλ)

.
=
Sj (α, γ, λ)
α
+
γ
+
(j
+
r
−
1)λ α + γ + 1 + (j + r − 1)λ
r=0

• For Haar U (d) (λ = 1, α = 1, γ = d − 2j + 1):
j! (d − j)↓j
(1 + r)(d − 2j + 1 + r)
=
.
(d − j + 1 + r)(d − j + 2 + r)
(d)↓j (d + 1)↓j
r=0
j−1
Y

• For Haar O(d) (λ = 1/2, α = 1/2, γ = (d − 2j + 1)/2):
j−1
Y

1+r d−2j+1+r
2 ·
2
d−j+1+r d−j+3+r
·
r=0
2
2

=

j! (d − j)↓j
(d)↓j (d + 2)↓j

.

Dividing by Mj (Pj )2 = ((d − j)↓j )2 and using (d)↓j (d − j)↓j = (d)↓2j gives (5).
(c) Exact finite free symmetrization. Because U 7→ U ∗ preserves Haar measure on U (d)
and U ∗ (A − U AU ∗ )U = −(A − U ∗ AU ), the expected characteristic polynomial Symd (pA )(x)
satisfies Symd (pA )(−x) = (−1)d Symd (pA )(x), so all odd-codimension coefficients [xd−(2j+1) ]
vanish identically. Let Gj (A) := (−1)j [xd−2j ]EU ∼U (d) [det(xId −(A−U AU ∗ ))]. By U (d)-invariance,
Gj is symmetric and homogeneous of degree 2j; translation invariance holds since (A + cI) − U (A +
cI)U ∗ = A − U AU ∗ ; if rank(A) ≤ j − 1 then rank(A − U AU ∗ ) ≤ 2j − 2 < 2j, so Gj vanishes; and
for diagonal A = diag(a1 , . . . , ad ), the variable ak enters A − U AU ∗ via the rank-≤ 2 perturbation
ak (ek e∗k − uk u∗k ), where uk is the k-th column of U , so degak det(xId − (A − U AU ∗ )) ≤ 2 pointwise.
Thus Gj ∈ V2j,d , so Gj√
(A) = γd,j Mj (A) by Theorem 1.2. Evaluating at A = Pj , the CS eigenvalues
of Pj − U Pj U ∗ are ± 1 − tr (r = 1, . . . , j), so


γd,j Mj (Pj ) = EU ∼U (d) 

j
Y



(1 − tr ) =

r=1

↓

Y d − 2j + 1 + r
(d − j)j
Sj (1, d − 2j + 2, 1)
,
=
=
Sj (1, d − 2j + 1, 1)
d−j+1+r
(d)↓j
r=0
j−1

giving γd,j = 1/(d)↓j and proving (6). Real-rootedness of Symd (pA ) = pA ⊞d p−A follows directly
from [10, Theorem 1.3].
(d) Exact cycle-type collapse. For any derangement cycle partition λ ⊢ 2m, Aλ (a) is
clearly S2m -symmetric, homogeneous of degree 2m, and translation-invariant. Each variable ak
appears in exactly two factors (ak − aπ(k) ) and (aπ−1 (k) − ak ) of any π ∈ Cλ , so degak (Aλ ) ≤ 2. If
am = · · · = a2m = 0 (m + 1 zero coordinates), then for any π ∈ S2m the image π({m, . . . , 2m}) has
size m+1 in {1, . . . , 2m} and hence intersects {m, . . . , 2m}, yielding an index r with ar = aπ(r) = 0
and killing the product. Thus Aλ ∈ V2m,2m , so Aλ (a) = cλ Mm (a) by Theorem 1.2. Evaluating at
Pm = (1m , 0m ) with index partition I+ := {1, . . . , m} and I− := {m + 1, . . . , 2m}, a derangement
Q
π ∈ Cλ has a nonzero product r (ar − aπ(r) ) ̸= 0 iff π(I+ ) = I− and π(I− ) = I+ , so each cycle
of π alternates strictly between I+ and I− . In particular, if λ contains any odd part, no such π
exists and cλ = 0. Now suppose λ = (2ℓ1 , . . . , 2ℓs ) is all-even with λ/2 := (ℓ1 , . . . , ℓs ) ⊢ m. Every
∼
alternating π ∈ Cλ is uniquely determined by the bijection σ := π|I+ : I+ −
→ I− (m! choices)
together with the squared permutation τ := π 2 |I+ ∈ S(I+ ) ∼
= Sm , since π|I− = τ ◦ σ −1 . Each
2ℓ-cycle (u1 , v1 , . . . , uℓ , vℓ ) of π (ui ∈ I+ , vi ∈ I− ) corresponds bijectively to the ℓ-cycle (u1 , . . . , uℓ )
of τ , so π ∈ Cλ iff τ ∈ Cλ/2 ⊂ Sm . Hence there are exactly m! |Cλ/2 | alternating permutations in Cλ .
Q
m
m
m
Each has sign sgn(π) = (−1)2m−s = (−1)s and product 2m
r=1 (ar − aπ(r) ) = 1 (−1) = (−1) .
Dividing by Mm (Pm ) = m! yields cλ = (−1)m+s |Cλ/2 | ∈ Z, proving (7).
8


Remark 3.1 (Direct Weingarten cross-check and explicit S8 cycle collapse). As an independent
verification of Theorem 1.3(b) at d = 6, we evaluated the full exact-Q S6 Weingarten sum [6]
over all 265 derangements of S6 on the 4-dimensional basis {p32 , p2 p4 , p23 , p6 } (certificate C03): the
1
T
v3 v3T with v3 = (6, −32, − 38
4 × 4 coefficient matrix equals 25200
3 , 40) and identically zero residual
matrix. For Theorem 1.3(d), certificate C05 and Figure 3(b) record the exact cycle-collapse
integers cλ for S4 , S6 , S8 : in S8 , c(2,2,2,2) = +1, c(3,3,2) = 0, c(4,2,2) = −6, c(4,4) = +3, c(5,3) = 0,
c(6,2) = +8, and c(8) = −6.

4

Euler–Rolle Interlacing Ladder and Clausen–Legendre Boundary (Proof of Theorem 1.4)

Proof of Theorem 1.4. (a) Exact Euler–Rolle shift and interlacing. For every integer j ≥ 0
and real ν, the falling-factorial identity
(d + ν + 1) (d + ν)↓j = (d + ν + 1)↓j (d + ν + 1 − j)

(21)

holds identically (proved constructively for all d, ν ∈ Z and
j ∈ N in Lean thm14). Applying the

1
d
differential operator Dd,ν := d+ν+1 y dy + d − m + ν + 1 to each monomial y m−j gives
Dd,ν (y

m−j

(d + ν)↓j
(m − j) + (d − m + ν + 1) m−j
d + ν + 1 − j m−j
) =
y
=
y
=
y m−j ,
d+ν+1
d+ν+1
(d + ν + 1)↓j

which term-by-term yields (9).
(ν)
Now assume α := d−m+ν +1 > 0 and suppose qA,B (y) has all m roots 0 ≤ r1 ≤ r2 ≤ · · · ≤ rm
(ν)

in [0, ∞). Consider the function g(y) := y α qA,B (y) on [0, ∞). Let r1 = · · · = rs = 0 <
rs+1 ≤ · · · ≤ rm (0 ≤ s ≤ m). Then g has a root at 0 of order α + s > 0, so g(0) = 0 and
(ν+1)
qA,B (y) = (d + ν + 1)−1 y 1−α g ′ (y) has a root of multiplicity s at 0. Between 0 and the smallest
positive root rs+1 , since g(0) = 0 = g(rs+1 ) and g is smooth on (0, rs+1 ), Rolle’s theorem produces
(ν+1)
a root of g ′ (hence of qA,B ) in (0, rs+1 ). Similarly, between any two consecutive distinct positive
(ν+1)

roots ri < ri+1 , Rolle’s theorem produces a root of qA,B

in (ri , ri+1 ), while any root r of
(ν)
(ν+1)
multiplicity µr ≥ 2 of qA,B remains a root of multiplicity µr − 1 of qA,B . Counting multiplicities
(ν+1)
gives s + (m − s) = m roots of qA,B in [0, ∞), interlacing r1 ≤ · · · ≤ rm (and strictly interlacing
(ν+1)
(ν+1)
(ν+1)
0 < y1
< r1 < y2
< · · · < ym
< rm whenever 0 < r1 < · · · < rm are simple). Setting

ν = 1 proves that unitary real-rootedness implies orthogonal real-rootedness with root interlacing
for every d ≥ 2 and every A, B ∈ Hd (C).
P
(ν0 )
j
m−j
(b) Continuous Jacobi propagation. For δ ≥ 0, passing from qA,B
(y) = m
j=0 (−1) cj y
0
j
m−j multiplies the j-th coefficient by σ = (d + ν )↓ /(d + ν + δ)↓ .
to qA,B
(y) = m
j
0 j
0
j=0 (−1) σj cj y
j
P
m
m−j has all
Recall the Schur–Szegő–Maló composition theorem [13, 2]: if f (y) = m
α
y
j
j=0 j
P
m
j has all m roots in (−∞, 0),
m roots in [0, ∞) and the multiplier symbol S(z) := m
σ
z
j
j=0 j
P
m
m−j has all m roots in [0, ∞). For our multiplier
then the composed polynomial m
σ
α
y
j j
j=0 j

(ν +δ)

P

σj = (d + ν0 )↓j /(d + ν0 + δ)↓j , the symbol is
Sd,ν0 ,δ (z) :=

!
m
X
m
j=0

j

(d + ν0 )↓j

z j = 2 F1 − m, −(d + ν0 ); −(d + ν0 + δ); −z .


(d + ν0 + δ)↓j

Set A0 := d + ν0 and B0 := d + ν0 + δ. Using the standard hypergeometric representation of
Jacobi polynomials [13, (4.21.2)] together with reversal of terminating 2 F1 , we have the exact
identity (cross-checked in certificate C17)
Sd,ν0 ,δ (z) =

m!
(B0 )↓m

z

m

(A0 −m, δ−m)
Pm

9

2
1+
.
z


(22)


1
x+1
1
Indeed, substituting α = A0 − m, β = δ − m, x−1
2 = z , and 2 = 1 + z into the standard Jacobi
expansion
!
!


m
X
m+α m+β
x − 1 m−r x + 1 r
(α,β)
Pm (x) =
r
m−r
2
2
r=0

recovers 2 F1 (−m, −A0 ; −B0 ; −z) = Sd,ν0 ,δ (z) term-by-term. For every real δ > m−1, both Jacobi
(α,β)
parameters satisfy α = d+ν0 −m ≥ m > −1 and β = δ −m > −1, so Pm (x) has m simple roots
2
x1 , . . . , xm ∈ (−1, 1) [13, Theorem 3.3.1]. Because x = 1 + z2 ∈ (−1, 1) ⇐⇒ z = x−1
∈ (−∞, −1),
all m roots of Sd,ν0 ,δ (z) are strictly negative reals. Applying the Schur–Szegő–Maló composition

(ν0 )
(ν0 +δ)
theorem to f (y) = qA,B
(y) (with αj = (−1)j cj / m
j ) shows that qA,B (y) has all m roots in
[0, ∞) for every δ > m − 1, and by Hurwitz’s theorem also at the endpoint δ = m − 1. Combining
with part (a) for δ ∈ Z≥0 establishes (b).
(c) Clausen–Legendre critical boundary at ν = 0. Let d = 2m and A = B = Pm =
diag(1m , 0m ). For each 0 ≤ j ≤ m, a j-matching on K2m contributes 1 to Mj (Pm ) iff it matches
j of the m ones to j of the m zeros, giving
!2

Mj (Pm ) =

m
j

j! =

(m!)2
.
j! ((m − j)!)2

Setting k = m − j in (8) at ν = 0 and multiplying by
(m!)4 cancel identically:
!2

2m
m

(0)

[y k ] qPm ,Pm (y) = (−1)m−k

2
2m2
= ((2m)!)
, the factors ((2m)!)2 and
m
(m!)4

1
(m − k)! (2k)! (m + k)!
m (−m)k (m + 1)k ( 2 )k k
=
(−1)
4 ,
((m − k)!)2 (k!)4
(1)k (1)k k!

where we used (−m)k = (−1)k m!/(m − k)!, (m + 1)k = (m + k)!/m!, and ( 12 )k 4k = (2k)!/k!.
Hence
!
!2
2m
−m, m + 1, 12
(0)
m
; 4y .
qPm ,Pm (y) = (−1) 3 F2
1, 1
m
m+1
By Clausen’s 1828 hypergeometric square identity [5] with parameters a = − m
2 and b = 2
(which satisfy 2a = −m, 2b = m + 1, a + b = 12 , a + b + 12 = 1, and 2a + 2b = 1),

3 F2

−m, m + 1, 21
; 4y
1, 1

!

=

2 F1

m+1
−m
2,
2 ; 4y
1

!!2

=


Pm

p

1 − 4y

 2

,

where the final equality is the classical quadratic transformation of the Legendre polynomial
(valid as a formal power series and on |4y| < 1 for both even and odd m, since the square removes
√
the 1 − 4y branch cut for odd m). This proves (10).
Since the roots of Pm (x) are simple and symmetric in (−1, 1) (with x = 0 a root iff m is odd),
2
(0)
r
the roots of qPm ,Pm (y) are yr = 1−x
∈ (0, 1/4), each of exact multiplicity 2, plus the simple root
4
y = 1/4 when m is odd.
P
(0)
m−j (for any d ≥ 2 and A, B) so
To prove (11) rigorously for all m ≥ 2, write qA,B (y) = m
j=0 cj y
(ν)

that qA,B (y) =

Pm

j=0 cj

(d)↓j
(d+ν)↓j

(ν)

y m−j . Differentiating term-by-term at ν = 0 gives ∂ν qA,B (y)|ν=0 =
(0)

n
1
m−j , where H :=
− m
n
j=0 cj (Hd − Hd−j )y
s=1 s . At any root yr of qA,B , subtracting (Hd −
Pm
Hd−m ) j=0 cj yrm−j = 0 and rewriting the harmonic difference via the finite geometric series

P

P

Hd−j − Hd−m =

m−j−1
X
s=0

1
=
d−m+1+s

10

Z 1 d−m
t
(1 − tm−j )
0

1−t

dt


yields the exact polynomial-integral identity (again using
m−1
X
∂ (ν)
=
cj yrm−j
qA,B (yr )
∂ν
ν=0
j=0

Z 1 d−m
t
(1 − tm−j )

1−t

0

m−j = 0)
j=0 cj yr

Pm

dt = −

Z 1 d−m
t
0

1−t

(0)

qA,B (tyr ) dt.

Specializing to d = 2m, A = B = Pm , and any double root yr ∈ (0, 1/4), for every t ∈ (0, 1) we
(0)
have tyr ∈ (0, 1/4), so (−1)m qPm ,Pm (tyr ) ≥ 0 everywhere and strictly positive except at finitely
(0)

many points. Since qPm ,Pm (tyr ) vanishes to second order at t = 1, the integrand is continuous on
[0, 1] and strictly positive almost everywhere, establishing (11) unconditionally (verified in exact Q
1
11
1
in C17, e.g. − 432
at m = 2, y1 = 16 and + 120000
at m = 3, y1 = 10
). Meanwhile, differentiating (10)
2

′ (x ) ̸= 0) yields
r
twice at yr = 1−x
(where Pm (xr ) = 0 and Pm
r
4
(0)

′′

(−1)m qPm ,Pm (yr ) =
(ν)

′ (x )2
8 Pm
r
2m2 2
m xr

> 0.

(0)

Hence the ratio c2r := −2 ∂ν qPm ,Pm (yr )|ν=0 /(qPm ,Pm )′′ (yr ) is strictly positive. By Weierstrass
preparation / the implicit function theorem applied to the smooth local equation 12 q ′′ (yr )(δy)2 +
∂ν q(yr ) ν + O(|δy|3 + |ν||δy| + ν 2 ) = 0, there exists ϵm > 0 such that each double root yr splits
√
into two distinct positive
p real roots yr ± cr ν + O(ν) for ν ∈ (0, ϵm ) and into a non-real complex
conjugate pair yr ± icr |ν| + O(|ν|) for ν ∈ (−ϵm , 0) (while the simple root y = 1/4 for odd m
persists as a simple real root near 1/4).
Finally, for every ν = −α ∈ (−1, 0) (α ∈ (0, 1)) and every d ≥ 2, the Beta-integral identity
Γ(d + 1)
Γ(d + 1 − α)Γ(α)

Z 1
0

td−j−α (1 − t)α−1 dt =

(d)↓j
Γ(d + 1) Γ(d − j + 1 − α)
=
Γ(d + 1 − α) Γ(d − j + 1)
(d − α)↓j

yields the global integral representation
(−α)

qA,B (y) =

Γ(d + 1)
Γ(d + 1 − α)Γ(α)

Z 1
0

(0)

td−m−α (1 − t)α−1 qA,B (ty) dt.

(23)

√
When m ≥ 2 is even, Pm (x) is an even polynomial, so Pm ( 1 − 4u) is a real polynomial in u
√
−2
(0)
Pm ( 1 − 4u)2 ≥ 0 for all u ∈ R (with only finitely many zeros).
and hence qPm ,Pm (u) = 2m
m
(ν)

(ν)

Substituting into (23) gives qPm ,Pm (y) > 0 for all y ∈ R and all ν ∈ (−1, 0), so qPm ,Pm has no real
roots anywhere on R.
Remark 4.1 (Breakdown of the universal shift symbol on ν ∈ (0, 1) for m ≥ 3). While
Theorem 1.4(b) guarantees universal preservation of real-rootedness for all ν ∈ Z≥1 ∪ [m − 1, ∞),
the shift symbol Sd,0,δ (z) does not remain real-rooted for non-integer δ ∈ (0, 1) when m ≥ 3: for
d = 6, m = 3, δ = 1/2, we have 1287 S6,0,1/2 (z) = 3(320z 3 + 1080z 2 + 1188z + 429), where the
cubic factor 320z 3 + 1080z 2 + 1188z + 429 takes strictly positive values (≈ +0.70 and +6.80) at
both of its real critical points, leaving a complex conjugate pair of roots. Thus the continuous
boundary ν ≥ m − 1 in Theorem 1.4(b) is structurally necessary for Szegő–Jacobi multiplier
arguments.

5

Complete Resolution of Conjecture 5.3 up to Dimension Six
(Proof of Theorem 1.5)
(ν)

(ν)

For d = 2, 3, we have m = ⌊d/2⌋ = 1, so qA,B (y) = y − κd,1 M1 (A)M1 (B) is linear with a single
root in [0, ∞) trivially. Without loss of generality, by translation invariance of Mj , we assume
henceforth that A and B are traceless (p1 (A) = p1 (B) = 0) and non-scalar (p2 (A) > 0, p2 (B) > 0).
P
P
We write ak := pk (A) = di=1 αik and bk := pk (B) = di=1 βik .
11


yk

Real part of squared roots Re( )

0.30

(a) Clausen–Legendre Root Collision at ν = 0 ( = 8,
d

(b) Strict Euler–Rolle Interlacing ν = 0 → (6) → (6) → 3

4)

P

U

Complex-root phase (ν < 0)
Clausen boundary ν = 0
Haar (8) (ν = 1)
Haar (8) (ν = 2)

0.25

O

ν=3

U
O

0.20

ν = 2 (O(6))

0.15
ν = 1 (U(6))

Double roots of 4 (√ 1 − 4 )2

0.10

P

y

0.05
0.00

ν = 0 (Crit.)

−0.5

0.0

0.5

1.0

1.5

2.0

Continuous deformation parameter ν = 2/β

2.5

3.0

100

101

Squared commutator roots

102

yk

(log scale; asymmetric = 6 pair)
d

(ν)

Figure 1: (a) Real parts of the four squared roots of qP4 ,P4 (y) (d = 8) across ν ∈ [−0.8, 3.0]:
at the Clausen–Legendre
boundary ν = 0, the roots collide pairwise at the exact Legendre
√
double roots (10 ± 30)/70, splitting into complex conjugate pairs for ν < 0 and separating
monotonically through Haar U (8) (ν = 1) and O(8) (ν = 2). (b) Strict Euler–Rolle interlacing
(log scale) across ν ∈ {0, 1, 2, 3} for the asymmetric d = 6 pair A = diag(4, 2, 1, 0, −1, −6),
(O)
(U )
(O)
(U )
(O)
(U )
B = diag(5, 1, 1, −1, −2, −4), exhibiting 0 < y1 < y1 < y2 < y2 < y3 < y3 (exact
interval certification C16).

5.1

Dimension d = 4: Sharp Universal Discriminant for All ν ≥ 0

By (17) and (8) at d = 4, m = 2, we have M1 (A) = 4a2 , 2M2 (A) = 7a22 − 12a4 , and
(ν)

qA,B (y) = y 2 −

4a2 b2
(7a22 − 12a4 )(7b22 − 12b4 )
y+
.
3(4 + ν)
48(4 + ν)(3 + ν)

By Cauchy–Schwarz (certified as 1≤i<j≤4 (αi2 − αj2 )2 = 4a4 − a22 ≥ 0 in Lean thm21), 4a4 ≥ a22 ,
whence 0 ≤ 7a22 − 12a4 ≤ 4a22 (nonnegativity holds since 2M2 (A) ≥ 0), and likewise 0 ≤
7b22 − 12b4 ≤ 4b22 . Multiplying these two bounds gives (7a22 − 12a4 )(7b22 − 12b4 ) ≤ 16a22 b22 .
(ν)
Therefore the discriminant ∆2 (qA,B ) = c21 − 4c2 satisfies (Lean thm22):
P

(ν) 

36(4 + ν)2 (3 + ν) ∆2 qA,B

= 64(3 + ν)a22 b22 − 3(4 + ν)(7a22 − 12a4 )(7b22 − 12b4 )
≥ 64(3 + ν) − 48(4 + ν) a22 b22 = 16ν a22 b22 .


Since both coefficients c1 > 0 and c2 ≥ 0 are nonnegative, ∆2 ≥ 0 guarantees two roots in [0, ∞) for
all ν ≥ 0. Equality in 4a4 = a22 holds iff all αi2 are equal, i.e. A = B ∝ P2 − 12 I4 = diag(1, 1, −1, −1),
proving (12).

5.2

Dimension d = 5: Strictly Positive Discriminant Floor Even at ν = 0

At d = 5, m = 2, (17) gives M1 (A) = 5a2 and 2M2 (A) = 13a22 − 20a4 . We first prove the sharp
moment inequality
30 p4 (a) − 7 p2 (a)2 ≥ 0

∀ a ∈ R5 with p1 (a) = 0.

(24)

Proof of (24). By homogeneity and compactness of {a ∈ R5 : p1 (a) = 0, p2 (a) = 1}, p4 (a)
attains a global minimum at some a∗ ∈ R5 . Suppose a∗ has k ≥ 4 distinct coordinates, say
x1 < x2 < x3 < x4 among its entries (leaving the fifth entry x5 fixed). Recall the four-variable
Newton identity (Lean thm27)
x41 + x42 + x43 + x44 = e41 − 4e21 e2 + 2e22 + 4e1 e3 − 4e4 ,
12

(25)


where er are the elementary symmetric polynomials in (x1 , x2 , x3 , x4 ). Fixing x5 and holding
e1 , e2 , e3 constant preserves p1 (a), p2 (a), p3 (a), while the feasible set of e4 for which t4 − e1 t3 +
max ] containing e∗ = x x x x
e2 t2 − e3 t + e4 has four real roots is a closed interval [emin
1 2 3 4
4 , e4
4
in its open interior (since x1 < x2 < x3 < x4 are strictly distinct; cf. Timofte’s half-degree
principle [14, 11]). Because (25) is strictly linear in e4 with slope −4 ̸= 0, perturbing e4 slightly
upward strictly decreases p4 , immediately contradicting the global minimality of a∗ without any
iteration. Hence every global minimizer a∗ has at most 3 distinct coordinates, reducing (24) to the
two 3-level traceless partitions (3, 1, 1) and (2, 2, 1) (with 2-level partitions as limits). Normalizing
one repeated coordinate to 1 and letting t ∈ R be the second level, exact polynomial factorizations
(Lean thm23–thm24) give:
(3, 1, 1), a = (1, 1, 1, t, −3 − t) :

30p4 − 7p22 = 8(2t + 3)2 (t2 + 3t + 21) ≥ 0,

(2, 2, 1), a = (1, 1, t, t, −2 − 2t) :

30p4 − 7p22 = 8(2t + 3)2 (3t + 2)2 ≥ 0,

with zeros at the balanced 2-vs-3 projection t = −3/2 or t = −2/3, i.e. a ∝ (3, 3, −2, −2, −2).
(0)

2
From (24) we get 0 ≤ 13a22 − 20a4 ≤ 25
3 a2 (and likewise for B). For ν = 0, qA,B (y) =
1
y 2 − 41 a2 b2 y + 4800
(13a22 − 20a4 )(13b22 − 20b4 ), whose discriminant satisfies (Lean thm26):
(0) 

∆2 qA,B

1
1 2 2
a2 b2 −
(13a22 − 20a4 )(13b22 − 20b4 )
16
1200


1
625
1 2 2
≥
−
a22 b22 =
a b .
16 10800
216 2 2
=

(1)

25 2 2
Similarly, for Haar U (5) (ν = 1), ∆2 (qA,B ) ≥ 5184
a2 b2 (Lean thm25), and real-rootedness
propagates to all ν ∈ {0} ∪ Z≥1 ∪ [1, ∞) by Theorem 1.4.

5.3

Dimension d = 6: Certified Polynomial Envelope E6

For any traceless non-scalar a ∈ R6 , we have M1 (a) = 6p2 , 2M2 (a) = 21p22 − 30p4 , and 3M3 (a) =
18p32 − 96p2 p4 − 38p23 + 120p6 . Define the normalized matching ratios
u2 (a) :=

M2 (a)
7p22 − 10p4
=
,
M1 (a)2
24p22

u3 (a) :=

M3 (a)
18p32 − 96p2 p4 − 38p23 + 120p6
=
.
M1 (a)3
648p32

By Cauchy–Schwarz on R6 , 6p4 ≥ p22 , so u2 (a) ≤ 7−10/6
= 29 , with equality iff all αi2 are equal, i.e.
24
a ∝ (1, 1, 1, −1, −1, −1) (P3 ). We establish the lower and upper envelope bounds in (14) in two
steps.
Lemma 5.1 (Lower envelope ΦL ≥ 0 at d = 6). For every traceless a ∈ R6 ,
ΦL (a) := 60p6 − 19p23 − 16p2 p4 + p32 ≥ 0,

(26)

32
3
which is algebraically equivalent to u3 (a) ≥ 135
u2 (a) − 16
. Since u3 (a) ≥ 0 trivially, this proves
the left inequality in (14).


32
3
Proof. Direct expansion verifies 648p32 u3 − 135
(u2 − 16
) = 2ΦL (a). Let K := arg min{ΦL (a) : a ∈
6
R , p1 (a) = 0, p2 (a) = 1}. Since ΦL is continuous on the compact unit sphere {p1 = 0, p2 = 1},
K is nonempty and compact; hence the continuous function p4 (a) attains a global maximum on
K at some a∗ ∈ K. We claim that a∗ has at most 3 distinct coordinates (a direct self-contained
realization of Timofte’s half-degree principle [14, 11] for degree-6 symmetric forms). Suppose
for contradiction that a∗ has k ≥ 4 distinct coordinates, and select four strictly distinct entries
x1 < x2 < x3 < x4 among the six coordinates of a∗ while fixing the remaining two entries x5 , x6 .


13


3
3 (A)/M1 (A)
M
u

A

Normalized cubic matching ratio 3 ( ) =

0.012

Exact Feasible Matching Region 6 and Certified Polynomial Envelope 6
Certified envelope 6 (Φ ≥ 0, Φ ≥ 0)
Sampled 6 = {( 2 ( ), 3 ( ))}
L

u

A

u

U

A

MSS Sym6 real-rootedness ceiling
Upper envelope 3 = 101 22 (1 + 3 2 ) (Φ = 0)
32 ( − 3 ) (Φ = 0)
Lower envelope 3 = 135
2 16 +

0.010

u

u

0.008

u

u

P

U

u

2 2
3 ( 9 , 243 )

L

0.006
0.004
0.002
P

1 (0, 0)

P

3
2 ( 16 , 0)

0.000
0.00

0.05

0.10

0.15

Normalized quadratic matching ratio 2 ( ) =
u

A

0.20

2
2 ( )/ 1 ( )

M

A

M

A

Figure 2: Exact feasible matching region R6 = {(u2 (A), u3 (A)) : A ∈ H6 (C)} sampled across
random and extremal spectra, bounded tightly by the certified polynomial envelope E6 (ΦL ≥ 0
3
2
in green, ΦU ≥ 0 in red) with vertices at P1 (0, 0), P2 ( 16
, 0), and P3 ( 29 , 243
). The dashed curve
shows the weaker ceiling implied by real-rootedness of Sym6 (pA ) alone.
In addition to (25), the four-variable Newton identity for p6 (proved via Vieta recurrence in Lean
thm28) states:
x61 + x62 + x63 + x64 = e61 − 6e41 e2 + 9e21 e22 − 2e32 + 6e31 e3 − 12e1 e2 e3 + 3e23 − 6(e21 − e2 ) e4 . (27)
Holding x5 , x6 and (e1 , e2 , e3 ) fixed keeps p1 (a), p2 (a), p3 (a) invariant while varying e4 over
max ] where t4 − e t3 + e t2 − e t + e has four real roots. Since
the closed interval [emin
1
2
3
4
4 , e4
max ).
x1 < x2 < x3 < x4 are strictly distinct, e∗4 := x1 x2 x3 x4 lies in the open interior (emin
4 , e4
min
max
By (25) and (27), ΦL (a(e4 )) is affine in e4 on [e4 , e4 ]. Because ΦL attains its global minimum
max ].
at the interior point e∗4 , its linear slope in e4 must vanish, so a(e4 ) ∈ K for every e4 ∈ [emin
4 , e4
∗
However, by (25), p4 (a(e4 )) = const − 4e4 has strictly negative slope −4, so taking e4 ∈ [emin
4 , e4 )
∗
yields a point a(e4 ) ∈ K with p4 (a(e4 )) > p4 (a ), contradicting the maximality of p4 on K.
Thus a∗ has at most 3 distinct coordinates, reducing min ΦL to the three 3-level traceless
partitions (4, 1, 1), (3, 2, 1), and (2, 2, 2) (with 2-level partitions as limits). Normalizing one level
to 1 and parameterizing the second level by t ∈ R, exact sum-of-squares factorizations (Lean
thm29–thm31) give:
(4, 1, 1), a = (1, 1, 1, 1, t, −4 − t) :

ΦL = 64(t + 2)2 (t + 2)2 + 6 (t + 2)2 + 36 ≥ 0,

(3, 2, 1), a = (1, 1, 1, t, t, −3 − 2t) :

ΦL = 36(t + 1)2 (t + 2)2 (49t2 + 122t + 129) ≥ 0,

(2, 2, 2), a = (1, 1, t, t, −1 − t, −1 − t) :


ΦL = 12(t − 1)2 (t + 2)2 (2t + 1)2 ≥ 0,

since 49(49t2 + 122t + 129) = (49t + 61)2 + 2600 > 0.
Lemma 5.2 (Upper envelope ΦU ≥ 0 at d = 6). For every traceless a ∈ R6 ,
ΦU (a) := 15(7p22 − 10p4 )2 (3p22 − 2p4 ) − 640 p32 M3 (a) ≥ 0,
1
which is algebraically equivalent to u3 (a) ≤ 10
u2 (a)2 (1 + 3u2 (a)).

14

(28)


1 2
Proof. Direct substitution verifies 138240 p62 10
u2 (1 + 3u2 ) − u3 = ΦU (a). Normalize to the
6
compact sphere {a ∈ R : p1 (a) = 0, p2 (a) = 1}.
Step 1: Two-branch elimination of k = 5 and k = 6 distinct coordinates. By (18),
3M3 (a) = 18p32 − 96p2 p4 − 38p23 + 120p6 . Therefore, on any fixed moment slice S(c3 , c4 ) := {a ∈
R6 : p1 = 0, p2 = 1, p3 = c3 , p4 = c4 }, every term of ΦU (a) is constant except −640 · 40 p6 (a).
Thus any global minimizer a∗ of ΦU on {p1 = 0, p2 = 1} must maximize p6 on its moment slice
S(p3 (a∗ ), p4 (a∗ )).
Suppose for contradiction that a∗ has k ∈ {5, 6} distinct values x1 < · · · < xk with multiplicities
P
m1 , . . . , mk ≥ 1 ( kr=1 mr = 6). Consider the restricted submanifold keeping equal coordinates
P
equal, parameterized by x = (x1 , . . . , xk ) ∈ Rk subject to pj (x) := kr=1 mr xjr = cj (j = 1, 2, 3, 4).
Because x1 < · · · < xk are distinct and k ≥ 5, the 4 × k Jacobian matrix (jmr xj−1
r ) has full
rank 4. By the Lagrange multiplier theorem, there exist λ0 , λ1 , λ2 , λ3 ∈ R such that the monic
quintic polynomial
P (x) := x5 − (λ3 x3 + λ2 x2 + λ1 x + λ0 )


λ

vanishes at every xr (1 ≤ r ≤ k), since ∂x∂ r 61 p6 − 4j=1 j−1
j pj = mr P (xr ) = 0. Since deg P = 5,
immediately k ≤ 5, ruling out k = 6.
Q
Now suppose k = 5. Then P (x) = 5r=1 (x − xr ) has five simple roots, so P ′ (xr ) ̸= 0 for every
P
r ∈ {1, . . . , 5}, and since mr = 6, there is a unique repeated index r0 ∈ {1, . . . , 5} with mr0 = 2
and mr = 1 for all r ̸= r0 . We rule out both possible signs of P ′ (xr0 ):
• Case 1: P ′ (xr0 ) > 0. Split the double coordinate (xr0 , xr0 ) 7→ (xr0 + ε, xr0 − ε) while shifting
the four distinct singletons by xr (ε) = xr + ur ε2 + O(ε4 ) (r ̸= r0 ). Matching ∆pj = 0
P
(j = 1, 2, 3, 4) to order ε2 gives the 4 × 4 linear system r̸=r0 xrj−1 ur = −(j − 1)xj−2
r0 ,
whose Vandermonde matrix is nonsingular since {xr : r =
̸ r0 } are four distinct reals. By
the implicit function theorem, there is a smooth curve a(ε) ∈ S(c3 , c4 ) with a(0) = a∗ .
P
λ
Evaluating the Lagrangian L(a) := 16 p6 (a) − 4j=1 j−1
j pj (a) along a(ε) (where p1 , . . . , p4
are constant and P (xr ) = 0 for all r) yields
P


1
p6 (a(ε)) − p6 (a∗ ) =
6

Z xr +ε
0

xr0

P (t) dt +

′


Z xr −ε
0

xr0

P (t) dt +

X

P (xr ) ur ε2 + O(ε4 )

r̸=r0

= P (xr0 ) ε + O(ε ) > 0,
2

4

contradicting maximality of p6 at a∗ .
• Case 2: P ′ (xr0 ) < 0. Keep the double coordinate glued together and move along the
tangent vector vr := mr P1′ (xr ) (r = 1, . . . , 5). By the Euler–Lagrange interpolation identities
xj−1
r
r=1 P ′ (xr ) = 0 (j = 1, 2, 3, 4), v lies in the tangent space of S(c3 , c4 ) ∩ {mr0 = 2}, and the

P5

second variation of the Lagrangian L along a smooth curve tangent to v equals
v T (∇2 L)v =
=

5
X

mr P ′ (xr ) vr2 =

r=1
5
X

1

P ′ (xr )
r=1
|

{z

=0

−

5
X

1
mr P ′ (xr )
r=1

1
2P ′ (xr0 )

= −

1
2P ′ (x

r0 )

> 0,

}

again contradicting local maximality of p6 at a∗ .
Hence every global minimizer of ΦU has at most 4 distinct coordinates.
Step 2: Certification of all k ≤ 3 strata. Up to scaling, the 3-level traceless partitions
are (4, 1, 1), (3, 2, 1), and (2, 2, 2) (all 2-level partitions are their limits). Writing 3ΦU in cleared

15


integer form, exact identities (Lean thm32–thm34) yield:
(4, 1, 1) :

3ΦU = 23040(t − 1)4 (t + 5)4 (t2 + 4t + 7)2 + 36 ≥ 0,

(3, 2, 1) :

3ΦU = 622080(t − 1)4 (t + 1)2 s321 (t),

(2, 2, 2) :

3ΦU = 7680(t2 + t + 1)3 s222 (t),


2s321 (t) = m3 (t)T Gs321 m3 (t) ≥ 0,
2s222 (t) = m3 (t)T Gs222 m3 (t) ≥ 0,

where mk (t) = (1, t, . . . , tk )T , s321 (t) = 11t6 + 52t5 + 109t4 + 104t3 + 45t2 + 12t + 27, s222 (t) =
703t6 + 2109t5 + 7674t4 + 11833t3 + 7674t2 + 2109t + 703, and Gs321 , Gs222 ∈ Z4×4 are strictly
positive-definite integer Gram matrices printed with their exact Sylvester leading principal minors
in Appendix A (C12, Lean thm33–thm34).
Step 3: Exact bijection and Gram certification of partition (3, 1, 1, 1). Normalize
P
the triple value to 1 (if it equals 0, scaling reduces to (0, 0, 0, y1 , y2 , y3 ) with yi = 0, a limit of
(3, 1, 1, 1) as y → ∞), and shift the remaining three values by a = (1, 1, 1, y1 − 1, y2 − 1, y3 − 1)
with y1 + y2 + y3 = 0. Setting q := −e2 (y) = −(y1 y2 + y1 y3 + y2 y3 ) ≥ 0 and w := e3 (y) = y1 y2 y3 ,
the condition that y1 , y2 , y3 are real is the cubic discriminant inequality 4q 3 ≥ 27w2 . Direct
polynomial expansion gives 3ΦU (a) = 23040 Q3111 (q, w), where
Q3111 (q, w) := q 6 + 2q 5 + 17q 4 w + 152q 4 − 4q 3 w2 + 316q 3 w + 1400q 3
+ 279q 2 w2 + 2556q 2 w + 4032q 2 + 1782qw2 + 8640qw + 3456q
+ 675w3 + 4752w2 + 12096w.
The semialgebraic domain {(q, w) ∈ R2 : q ≥ 0, 4q 3 ≥ 27w2 } is parameterized surjectively by
(q, w) = (3u2 + d, 2u3 ),

u ∈ R, d ≥ 0,

(29)

since given (q, w) with 4q 3 ≥ 27w2 , setting u := (w/2)1/3 ∈ R gives d := q − 3u2 ≥ 0 ⇐⇒ q 3 ≥
2
27u6 = 27
4 w . Substituting (29) yields the exact expansion in powers of d ≥ 0:
Q3111 (3u2 + d, 2u3 ) =

6
X

ck (u) dk ,

k=0

where c6 (u) = 1, c5 (u) = 2(9u2 + 1) > 0, and
c0 (u) = 27u2 (u + 2)4 p0 (u),

c1 (u) = 54(u + 2)2 (u2 + 1) p1 (u),

c2 (u) = 9 p2 (u),

c3 (u) = 4 p3 (u),

c4 (u) = p4 (u),

with 2pk (u) = mdk (u)T Gpk mdk (u) ≥ 0 for five strictly positive-definite integer Gram matrices
Gp0 , Gp1 , Gp3 ∈ Z4×4 , Gp2 ∈ Z5×5 , and Gp4 ∈ Z3×3 , all printed together with the explicit
polynomials p0 , . . . , p4 and their exact Sylvester minors in Appendix A (bridge identity and
Gram PD certified in C13; polynomial identities and Gram PD in Lean thm36–thm41). Thus
Q3111 (q, w) ≥ 0 on the entire real-cubic domain.
Step 4: Two-cone Putinar integer-Gram certification of partition (2, 2, 1, 1). Let
a = (x, x, y, y, z1 , z2 ) be traceless (2x + 2y + z1 + z2 = 0).
• If x + y = 0, scaling gives a = (1, 1, −1, −1, s, −s) with S = s2 ≥ 0, for which
3ΦU (a) = 7680(S − 1)2 (S 2 + 4S + 19)(3S 2 + 32S + 37) ≥ 0

(thm35).

• If x + y ̸= 0, scale so that x+y
2 = 1, writing a = (1 + r, 1 + r, 1 − r, 1 − r, −2 + s, −2 − s) with
R := r2 ≥ 0 and S := s2 ≥ 0. Direct expansion gives 3ΦU (a) = 7680 Q2211 (R, S), where
Q2211 (R, S) is the explicit 28-term degree-6 bivariate integer polynomial printed in full in
Appendix A (bridge identity certified on a 13 × 13 grid in C14). Partition the nonnegative
quadrant {R ≥ 0, S ≥ 0} into two exhaustive cones:
16


(i) Cone A (R ≥ S ≥ 0): Setting R = S + d (d ≥ 0), all 26 monomial coefficients of
Q2211 (S + d, S) in (S, d) are strictly positive integers (printed in full in Appendix A;
Lean thm42), so Q2211 (S + d, S) ≥ 0.
(ii) Cone B (S ≥ R ≥ 0): Setting S = R + d with d = t + 9 ≥ 0 (t ≥ −9), we certify the
exact 4-block integer Putinar identity
2 Q2211 (R, R+t+9) = v1T GB1 v1 +2R v2T GB2 v2 +2(t+9) v3T GB3 v3 +2R(t+9) v4T GB4 v4 ,
(30)
where v1 = (t2 , t3 , R, Rt, Rt2 , R2 , R2 t)T , v2 = (t, t2 , R, Rt, R2 )T , v3 = (t2 , R, Rt, R2 )T ,
v4 = (t, t2 , R, Rt)T , and GB1 ∈ Z7×7 , GB2 ∈ Z5×5 , GB3 , GB4 ∈ Z4×4 are strictly
positive-definite integer Gram matrices printed with their exact Sylvester leading
principal minors in Appendix A (C14 and Lean thm43).
Since every partition of 6 into k ≤ 4 parts is accounted for, ΦU (a) ≥ 0 holds for all traceless
a ∈ R6 .

5.4

Exact Cubic Discriminant Closure at ν = 0 and Completion of Theorem 1.5
(0)

(0)

1
1
At d = 6, m = 3, ν = 0, the Selberg denominators in (8) are κ6,1 = 180
, κ6,2 = 5400
, and
(0)

1
κ6,3 = 14400
. Normalizing M1 (A) = M1 (B) = 1 and rescaling y = z/180 gives
(0)

1803 qA,B (z/180) = z 3 − z 2 + P z − Q,

P := 6 u2 (A)u2 (B),

Q := 405 u3 (A)u3 (B). (31)

√
Since u2 (A), u2 (B) ∈ [0, 2/9], we have P ∈ [0, 8/27] ⊂ [0, 1/3). Hence t := 1 − 3P ∈ [1/3, 1],
2
1±t
3
2
with P = 1−t
3 . The cubic f (z) = z − z + P z − Q has positive critical points z± = 3 , and
therefore has three real roots in [0, ∞) if and only if Qmin (P ) ≤ Q ≤ Qmax (P ), where
(1 − t)2 (1 + 2t)
Qmax (P ) =
,
27

(1 + t)2 (1 − 2t)
Qmin (P ) = max 0,
.
27
!

We now bound Q from above and below using (u2 , u3 ), (v2 , v3 ) ∈ E6 (where uj = uj (A), vj =
uj (B)). First, on the rectangle [0, 2/9]2 with fixed product u2 v2 = P/6, the sum u2 + v2 is
maximized at the boundary max(u2 , v2 ) = 2/9, yielding the sharp inequality
u2 + v2 ≤

2 P/6
2 3P
+
= +
.
9
2/9
9
4

(32)

Upper closure (Q ≤ Qhi (P ) ≤ Qmax (P )). By Lemma 5.2 and (32),
405
(u2 v2 )2 (1 + 3u2 )(1 + 3v2 )
100

9P 2
3 2
=
1 + 3(u2 + v2 ) + 9u2 v2 ≤
P (4 + 9P ) =: Qhi (P ).
80
64

Q = 405u3 v3 ≤

2

Substituting P = 1−t
3 gives the exact algebraic identity (Lean thm44):
(1 − t)2 64(1 + 2t) − 9(1 + t)2 (7 − 3t2 )
Qmax (P ) − Qhi (P ) =
1728
(1 − t)2 (3t − 1)2 (3t2 + 8t + 1)
≥ 0
=
1728


(33)

for all t ∈ [1/3, 1].
Lower closure (Q ≥ Qlo (P ) ≥ Qmin (P )). If P ≤ 1/4 (t ∈ [1/2, 1]), then Qmin (P ) = 0 ≤ Q
immediately since u3 , v3 ≥ 0. If P ∈ (1/4, 8/27] (t ∈ [1/3, 1/2)), then u2 v2 = P/6 > 1/24 together

17


P

Q

P

P

P

a

8 20
3 × P3 ( 27 , 729 )

M

Q

P

a

Q

Q

P

A

P

P

c

u
A

Q

10

Q

Exact universal integer ratio λ = λ ( )/ 4 ( )

0.020

min (P) ≤ Qlo ≤ Qhi ≤ Qmax (P)

Q

Real-rooted cubic region Δ3 ( , ) ≥ 0
Certified 6 × 6 corridor [ lo , hi ]
max ( ) and min ( )
3 2
hi ( ) = 64 (4 + 9 )
4
lo ( ) = 27 (4 − 1) +
Q

0.025

u
Q

(a) Exact Cubic Closure
P

B

Rescaled cubic invariant = 405 3 ( ) 3 ( )

0.030

0.015
0.010
0.005
P

0.000
0.00

0.05

0.10

1
2 × P3 ( 4 , 0)

0.15

0.20

0.25

Rescaled quadratic invariant = 6 2 ( ) 2 ( ) (ν = 0)
P

u

A

u

0.30

B

(b) Universal 8 Derangement Cycle-Type Collapse ( = 8)
S

d

+8

8
6
4
2

+3
+1

0

0

0

−2
−4
−6
−8

-6
,2)
(2,2,2

)
(3,3,2

)
(4,2,2

-6
(4,4)

(5,3)

(6,2)

(8)

Figure 3: (a) Exact d = 6 cubic discriminant closure at ν = 0: the certified E6 × E6 corridor
[Qlo (P ), Qhi (P )] (pink) sits strictly inside the real-rooted cubic region [Qmin (P ), Qmax (P )] (light
blue) for all P ∈ [0, 8/27], touching only at the extremal projection pairs P2 × P3 and P3 × P3 .
(b) Exact universal cycle-type collapse constants cλ = Aλ (a)/M4 (a) across all 7 derangement
classes of S8 (Theorem 1.3(d), certificate C05).
with u2 , v2 ≤ 2/9 forces both u2 > 3/16 and v2 > 3/16. By Lemma 5.1 and (32),
32 2
3
3
Q = 405u3 v3 ≥ 405
u2 −
v2 −
135
16
16


1024 P
3
9
4
=
− (u2 + v2 ) +
(4P − 1) =: Qlo (P ).
≥
45
6
16
256
27


 


2

Substituting P = 1−t
3 gives the exact algebraic identity (Lean thm45):
4 4(1 − t2 ) − 3 − 3(1 + t)2 (1 − 2t)
(1 − t)(1 − 2t)(3t + 1)
Qlo (P ) − Qmin (P ) =
=
≥ 0 (34)
81
81


for all t ∈ [1/3, 1/2].
Thus Qmin (P ) ≤ Qlo (P ) ≤ Q ≤ Qhi (P ) ≤ Qmax (P ) holds for every pair A, B ∈ H6 (C)
(0)
(illustrated in Figure 3(a)), proving that qA,B (y) has three nonnegative real roots. Applying
Theorem 1.4(a)–(b) immediately yields real-rootedness for Haar U (6) (ν = 1), Haar O(6) (ν = 2),
and all ν ∈ {0} ∪ Z≥1 ∪ [2, ∞), completing the proof of Theorem 1.5.

6

Formal Verification Architecture, Certificates, and Open Frontier

To eliminate algebraic or transcription errors in the high-degree polynomial factorizations and
positive-definite Gram matrices underlying Sections 2–5, all computational steps are certified
across three independent layers in the accompanying open-source repository.1
Layer 1: Zero-import constructive Lean 4.36.0 formalization. Built strictly over Lean 4
Init (without Mathlib) under -DwarningAsError=true, our standalone module lean/
HeilmannLiebCommutators.lean provides a constructive Bareiss-divided integer Schurcomplement positive-definiteness prover (isIntPD_sound) and a constructive sparse
multivariate integer ring normalizer (mpoly_eq_sound, gram_expr_nonneg). All 45
1

Public MIT repository: https://github.com/lluiseriksson/heilmann-lieb-finite-free-commutators.

18


Table 1:
Summary of the 17 exact-Q SHA-256 verification certificates
(certificates_exact_q.json, AST_VIOLATIONS=0) and related Lean 4.36.0 algebraic theorems.
Cert. ID Scope Verified over Exact Q
C01
C02
C03
C04
C05
C06
C07
C08
C09
C10
C11
C12
C13
C14
C15
C16
C17

dimQ V2j,d = 1 (j = 2 . . . 5, d = 2j, 2j + 1)
Leading-a2d descent [a2d ]Mj = (d − 2j + 1)Mj−1
Full 265-derangement S6 Weingarten residual R6 = 0
Exact S4 Weingarten U (4), U (5), U (6) match
Exact S4 , S6 , S8 derangement cycle-type collapse
U (d)
O(d)
Exact Selberg κd,j , κd,j (d = 2 . . . 12)
Exact Symd (pA ) matching formula (d = 4 . . . 8)
All-ν Euler–Rolle shift (d = 4 . . . 10, 5 values of ν)
Clausen–Legendre identity at ν = 0 (m = 2 . . . 6)
Sharp d = 4, 5 discriminant floors (U, O, ν = 0)
Exact d = 6 lower envelope ΦL on (4, 1, 1), (3, 2, 1), (2, 2, 2)
Exact d = 6 upper envelope ΦU Gram PD (Gs321 , Gs222 )
Exact (3, 1, 1, 1) bridge + bijection + 5 PD Gram matrices
Exact (2, 2, 1, 1) bridge + Cone A + Cone B 4-block PD Gram
Exact cubic closure + Sturm check on 12 d = 6 pairs
Exact rational interval certification of O(6)/U (6) interlacing
Exact Beta-integral ∂ν q|0 , Jacobi shift, cycle bijection

Related Lean 4 Thms

SHA-256 Prefix

thm01–08 (d ≤ 6 ids/rank)
thm09–10 (d = 4, 5)
thm05,12 (sym. M3 , κ)
thm02–04,12
thm11 (S4 )
thm12–13 (d = 4, 5, 6)
—
thm14–15
thm16–20
thm21–26
thm27–31
thm32–34
thm36–41 (Gram/bij.)
thm35,42–43 (Cones A/B)
thm44–45 (closure)
thm15 (shift)
—

50d2f2f254fb
6ce2509018d5
f3a591c484b0
ed286f09e4b5
65d97e4f0803
742ba64d1db9
17828cd981a3
0eedf3c99a59
50fb0df33b79
0efd5362559d
de184bd2aa68
9f51a8529f25
d9d3e6d9ef71
a1ef8dbe48e7
860a9eed3083
f34758ce4932
9ecfe566db7e

theorems (thm01–thm45) certify the core algebraic identities and integer Gram positivedefiniteness over Z (lifting directly to R via formal polynomial identity and Sylvester’s
criterion over R, while the analytic Lagrange, implicit-function, and Timofte reductions
are proved in Sections 4–5): low-dimension matching power-sum identities (d = 4, 5, 6;
thm05 on symmetric spectra), rank vanishing, leading-degree descent, and S4 cycle
collapse (thm01–thm11); d = 4, 5, 6 Selberg denominators, all-ν Euler–Rolle fallingfactorial shifts, and Clausen–Legendre factorizations for m = 2, . . . , 6 (thm12–thm20);
d = 4, 5 sharp discriminant floors and (3, 1, 1)/(2, 2, 1) SOS (thm21–thm26); 4-variable
e4 -affinity of p4 and p6 (thm27–thm28); d = 6 lower and upper envelopes across all 3-level
strata, the (3, 1, 1, 1) bijection with all five Gram matrices Gp0 . . . Gp4 , the (2, 2, 1, 1)
symmetric SOS, Cone A (26 positive monomials), and Cone B (4-block Putinar integer
Gram matrices GB1 . . . GB4 ) (thm29–thm43); and the exact cubic upper and lower closure identities (33)–(34) (thm44–thm45). Running AuditAxioms.lean confirms 45/45
theorems with zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool
(every theorem depends at most on [propext, Quot.sound]).
Layer 2: AST-pure zero-float exact-Q verification (verify_zero_float.py). An automated AST guard forbids floating-point literals or math imports (AST_VIOLATIONS=0)
and regenerates 17 exact rational SHA-256 certificates (C01–C17, summarized in
Table 1), including exact kernel dimensions dimQ V2j,d = 1 for j = 2, . . . , 5, full 265derangement S6 Weingarten residual vanishing, exact S4 , S6 , S8 cycle collapse and
bijection, exact Selberg ratios for U (d) and O(d) (d = 2, . . . , 12), exact 13 × 13 bridge
identities and Sylvester minors for all 11 integer Gram matrices, exact Sturm-sequence +
rational interval verification of d = 6 real-rootedness and O(6)/U (6) strict root interlacing, and exact verification of the Jacobi shift symbol (22) and harmonic/Beta-integral
derivative (11).
Layer 3: Adversarial test suite (tests/test_adversarial.py). 72 independent tests stresstest boundary spectra, near-degenerate eigenvalues, Haar U (d)/O(d) Monte Carlo
cross-checks, negative-ν root collisions, and failure of the non-integer δ = 1/2 multiplier
at d = 6.

6.1

Open Problems and Structural Frontier

Several compelling questions remain open beyond the scope of the present work:
19


1. Dimensions d ≥ 7 (general spectra). Theorems 1.2–1.4 hold in all dimensions d ≥ 2,
and at d = 7 (m = 3) the reduced commutator polynomial is still cubic, so an analogous
two-dimensional matching envelope E7 ⊂ R2 suffices to resolve d = 7 at ν = 0. For
(0)
(1)
d ≥ 8 (m ≥ 4), proving real-rootedness of qA,B (y) (or directly of qA,B (y)) for all spectra requires either a higher-dimensional characterization of the matching moment cone
Rd = {(M2 /M12 , . . . , Mm /M1m )} or an interlacing-family / real-stability construction acting
directly on the matching polynomial Mj (A)Mj (B).
2. Critical ν-threshold for d ≥ 7. Theorem 1.4(c) proves that ν = 0 is the exact sharp
real-rootedness threshold across all even dimensions d = 2m (tight at Pm × Pm ), whereas
(0)
1 2 2
a2 b2 > 0 remains
Theorem 1.5(b) shows that for odd dimension d = 5, ∆2 (qA,B ) ≥ 216
strictly positive at ν = 0. Determining the exact negative threshold ν∗ (2m + 1) < 0 in odd
dimensions is open.
3. Non-integer ν ∈ (0, 1) for m ≥ 3. While the universal Szegő–Jacobi shift symbol fails
(ν)
real-rootedness on (0, 1) for m ≥ 3, numerical evidence suggests that qA,B (y) itself remains
real-rooted for all ν ≥ 0 and all A, B ∈ Hd (C), which would follow from a direct differential
or hyperbolic-polynomial proof rather than Hadamard multiplication.

A

Explicit Certificate Polynomials and Integer Gram Matrices
for d = 6

To render the proof of Lemma 5.2 completely self-contained without reliance on external files, we
record here all explicit polynomials, all 11 symmetric positive-definite integer Gram matrices,
and their exact Sylvester leading principal minors ∆1 , . . . , ∆n > 0.

A.1

Three-level strata (3, 2, 1) and (2, 2, 2)

In Step 2 of Lemma 5.2, 2s321 (t) = m3 (t)T Gs321 m3 (t) and 2s222 (t) = m3 (t)T Gs222 m3 (t) hold
identically with
54
12 −22 −8
 12 134 112 24 


Gs321 = 
,
−22 112 170 52 
−8 24
52 22




1406 2109
346 −708
 2109 14656 12541 346 


Gs222 = 
,
 346 12541 14656 2109 
−708 346
2109 1406




whose exact leading principal minors are strictly positive:
• Gs321 : (54, 7092, 404272, 1649376);
• Gs222 : (1406, 16158455, 32235431846, 17658919170621).

A.2

Partition (3, 1, 1, 1): coefficient polynomials and five Gram matrices

In Step 3 of Lemma 5.2, the five coefficient polynomials in Q3111 (3u2 + d, 2u3 ) =
are
p0 (u) = 11u6 + 14u5 + 14u4 + 32u3 + 32u2 + 8u + 24,
p1 (u) = 19u6 − 8u5 + 76u4 − 24u3 + 108u2 − 16u + 16,

p2 (u) = 119u8 + 204u7 + 184u6 + 632u5 + 912u4 + 568u3 + 1400u2 + 448,
p3 (u) = 131u6 + 102u5 + 45u4 + 158u3 + 456u2 + 350,
p4 (u) = 135u4 + 34u3 + 30u2 + 152,

20

k
k=0 ck (u)d

P6


and satisfy 2pk (u) = mdk (u)T Gpk mdk (u) identically with
48 8
2 10
 8 60 22 −8


Gp0 = 
,
 2 22 44 14 
10 −8 14 22




896
0
−92
 0
2984 490


Gp2 = −92 490 1520

 78
140
330
12
302 −126


32 −16
2
0
−16 212 −24 0 


Gp1 = 
,
 2
−24 152 −8
0
0
−8 38




78
12
140 302 


330 −126 ,

620 204 
204 238


700
0
48
98

 0
816
60
−142


Gp3 = 
,
 48
60
374 102 
98 −142 102 262




304
0 −82


224 34  .
Gp4 =  0
−82 34 270




Their exact leading principal minors are strictly positive:
• Gp0 : (48, 2816, 101136, 1024624);
• Gp1 : (32, 6528, 974512, 36613664);
• Gp2 : (896, 2673664, 3823583104, 2054216610320, 184756222885280);
• Gp3 : (700, 571200, 209228736, 40392820768);
• Gp4 : (304, 68096, 16528320).

A.3

Partition (2, 2, 1, 1): Q2211 (R, S), Cone A, and Cone B Putinar Gram matrices

In Step 4 of Lemma 5.2, 3ΦU (1 + r, 1 + r, 1 − r, 1 − r, −2 + s, −2 − s) = 7680 Q2211 (r2 , s2 ) with
Q2211 (R, S) = 703R6 − 650R5 S + 26478R5 − 587R4 S 2 + 31806R4 S + 191673R4
+ 356R3 S 3 + 11052R3 S 2 + 200556R3 S + 517860R3 + 137R2 S 4
− 5796R2 S 3 + 30510R2 S 2 + 243756R2 S + 605313R2 + 38RS 5
− 1242RS 4 + 11772RS 3 − 12852RS 2 − 254178RS + 651726R
+ 3S 6 − 90S 5 + 945S 4 − 4860S 3 + 32805S 2 − 275562S + 885735.
On Cone A (R = S + d, S ≥ 0, d ≥ 0), direct expansion yields 26 strictly positive monomials:
Q2211 (S + d, S) = 62208S 5 + 1728S 4 d2 + 279936S 4 d + 435456S 4 + 5568S 3 d3
+ 482976S 3 d2 + 1441152S 3 d + 743904S 3 + 6708S 2 d4 + 403056S 2 d3
+ 1782216S 2 d2 + 2028240S 2 d + 383940S 2 + 3568Sd5 + 164196Sd4
+ 967248Sd3 + 1797336Sd2 + 956448Sd + 376164S + 703d6
+ 26478d5 + 191673d4 + 517860d3 + 605313d2 + 651726d + 885735.
On Cone B (S = R + t + 9, R ≥ 0, t + 9 ≥ 0), the 4-block Putinar identity (30) holds with
−18688 −3152
−140
−5730 −289
−70
−550
−46
−146
−28 
2699100 −74960 −37466 705542 34932

−74960 108958
8502
−564 11544
,
−37466
8502
1548
−21692 175 

−146 705542
−564 −21692 1163128 24854
−28
34932
11544
175
24854
3456

 450
37
37
6

−18688 −70

GB1 = 
 −3152 −550
 −140 −46

−5730
−289



21


2056 −147 −6534 −4025
8508
 −147
148
−43
704
−5 




38956
1017 −48709 ,
GB2 = −6534 −43


−4025 704
1017
17661 −1946 
8508
−5 −48709 −1946 62208




552
143
−10007 −158
 143
102
−2100 −187


GB4 = 
,
−10007 −2100 237464 4121 
−158
−187
4121
1169

35
−552
83
−172
−552 66050 −3172 19907 


GB3 = 
,
 83
−3172
479
−2333
−172 19907 −2333 41246









whose exact Sylvester leading principal minors are strictly positive:
• GB1 : (450, 1331, 1591652876, 87706145290888, 34107034850958248,
17664031774873266248976, 4968249869673978716449096);
• GB2 : (2056, 282679, 4607051664, 9674385592052, 9293925426665941);
• GB3 : (35, 2007046, 444857848, 11931197862862);
• GB4 : (552, 35855, 1875870922, 1291508759254).

References
[1] O. Arizmendi and D. Perales, Cumulants for finite free convolution, J. Combin. Theory Ser.
A 155 (2018), 244–266.
[2] J. Borcea and P. Brändén, The Lee–Yang and Pólya–Schur programs. I. Linear operators
preserving stability, Invent. Math. 177 (2009), 541–569.
[3] J. Campbell, Commutators in finite free probability, I, arXiv:2209.00523 (2022).
[4] J. Campbell, R. Morales, and D. Perales, Even hypergeometric polynomials and finite free
commutators, SIGMA 21 (2025), 108, arXiv:2502.00254.
[5] T. Clausen, Ueber die Fälle, wenn die Reihe von der Form y = 1 + α1 · βγ x + . . . ein Quadrat
′

′

′

von der Form z = 1 + α1 · βγ ′ · δε′ x + . . . hat, J. Reine Angew. Math. 3 (1828), 89–91.
[6] B. Collins, Moments and cumulants of polynomial random variables on unitary groups,
the Itzykson–Zuber integral, and free probability, Int. Math. Res. Not. 2003 (2003), no. 17,
953–982.
[7] P. J. Forrester and S. O. Warnaar, The importance of the Selberg integral, Bull. Amer. Math.
Soc. (N.S.) 45 (2008), 489–534.
[8] O. J. Heilmann and E. H. Lieb, Theory of monomer-dimer systems, Comm. Math. Phys. 25
(1972), 190–232.
[9] A. W. Marcus, Polynomial convolutions and (finite) free probability, arXiv:2108.07054 (2021).
[10] A. W. Marcus, D. A. Spielman, and N. Srivastava, Finite free convolutions of polynomials,
Probab. Theory Relat. Fields 182 (2022), 807–848.
[11] C. Riener, On the degree and half-degree principle for symmetric polynomials, J. Pure Appl.
Algebra 216 (2012), 850–856.
[12] A. Selberg, Remarks on a multiple integral, Norsk Mat. Tidsskr. 26 (1944), 71–78.
[13] G. Szegő, Orthogonal Polynomials, 4th ed., AMS Colloquium Publications, vol. 23, American
Mathematical Society, Providence, RI, 1975.
22


[14] V. Timofte, On the positivity of symmetric polynomial functions. Part I: General results, J.
Math. Anal. Appl. 284 (2003), 174–190.

23

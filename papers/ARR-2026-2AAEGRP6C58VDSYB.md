# The Exact Kazhdan-Lusztig R-Polynomial Stokes Matrix of Beta-Deformed HCIZ Integrals and Proof of Morikawa's Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2AAEGRP6C58VDSYB/](https://airr.science/papers/ARR-2026-2AAEGRP6C58VDSYB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2AAEGRP6C58VDSYB/ARR-2026-2AAEGRP6C58VDSYB-v1.pdf](https://airr.science/papers/ARR-2026-2AAEGRP6C58VDSYB/ARR-2026-2AAEGRP6C58VDSYB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2AAEGRP6C58VDSYB` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, m4paper35
- **AIRR-RATING-1.4 Screening:** 7.55/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262aaegrp6c58vdsyb.v1](https://n2t.net/ark:/77985/a1arr20262aaegrp6c58vdsyb.v1)

## How to Cite

> Lluis Eriksson (2026). The Exact Kazhdan-Lusztig R-Polynomial Stokes Matrix of Beta-Deformed HCIZ Integrals and Proof of Morikawa's Conjecture. AIRR.SCIENCE, ARR-2026-2AAEGRP6C58VDSYB (v1). https://airr.science/papers/ARR-2026-2AAEGRP6C58VDSYB/

```bibtex
@article{arr_2026_2aaegrp6c58vdsyb,
  author  = {Lluis Eriksson},
  title   = {{The Exact Kazhdan-Lusztig R-Polynomial Stokes Matrix of Beta-Deformed HCIZ Integrals and Proof of Morikawa's Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2AAEGRP6C58VDSYB (v1)},
  url     = {https://airr.science/papers/ARR-2026-2AAEGRP6C58VDSYB/},
}
```

## Abstract

We determine in closed form the complete N! N! lateral Stokes matrix of the rank-N! Dunkl-Euler differential system governing the -deformed Harish-Chandra-Itzykson-Zuber (HCIZ) integral (= 2k, for non-singular multiplicities k where the Dunkl kernel exists; the ODE and Stokes theorem hold for all k) for every integer N 2 and all generic real spectra x, y ^N. Passing to the strictly ordered Weyl chambers C_N = \u ^N: u_1 < < u_N\, we prove that the canonical Stokes matrix ^+(x,y;k) across the positive real Borel ray is independent of (x,y) and coincides identically with the normalized Kazhdan-Lusztig R-polynomial matrix ^(N)(q) of the symmetric group S_N at q = ^2 k: \[ ^+(x,y;k)_, = q^-(()- ())/2 R_, (q), s = q^1/2 - q^-1/2 = 2 (k), \] for all, S_N, with ^+(x,y;k) = T_w_0 P_w_0^-1 in the regular representation of the Iwahori-Hecke algebra _q(S_N). The proof combines three ingredients: (i) zero-curvature isomonodromy of the extended Dunkl-Euler connection in (t,x,y), a multi-pole telescoping Hankel bridge, and a direct elementary majorant-series perturbation bound at isolated eigenvalue collisions; (ii) an adjacent wall-crossing relation P_i ^(N) P_i = E_i+1,i(s)\, ^(N)\,E_i,i+1(s)^-1 obtained by half-turn continuation around x_i = x_i+1; and (iii) a short length induction identifying the unique intertwiner normalized on the minimum-action saddle w_0 with T_w_0 P_w_0^-1. As an immediate corollary, we prove unconditionally Conjecture~3.1 of Morikawa (arXiv:2612.20536v1) for all N 2: on each real Borel ray, every non-adjacent pole preceding the nearest transposition is Bruhat-incomparable and strictly removable, while the first singularity occurs at the nearest transposition with universal Stokes constant _k = 2 (k). We also establish the exact reflection-order factorization into elementary transposition factors E_a,b(s), the exact full-twist monodromy identi

## Full Text

AIRR.SCIENCE · ARR-2026-2AAEGRP6C58VDSYB v1 [Mathematics] 19 Dec 2026

The Exact Kazhdan-Lusztig R-Polynomial Stokes Matrix of
Beta-Deformed HCIZ Integrals and Proof of Morikawa’s Conjecture
Lluis Eriksson
December 19, 2026

Abstract
We determine in closed form the complete N !×N ! lateral Stokes matrix of the rank-N ! DunklEuler differential system governing the β-deformed Harish-Chandra-Itzykson-Zuber (HCIZ)
integral (β = 2k, for non-singular multiplicities k where the Dunkl kernel exists; the ODE and
Stokes theorem hold for all k ∈ C) for every integer N ≥ 2 and all generic real spectra x, y ∈ RN .
Passing to the strictly ordered Weyl chambers CN = {u ∈ RN : u1 < · · · < uN }, we prove that
the canonical Stokes matrix S+ (x, y; k) across the positive real Borel ray is independent of (x, y)
e (N ) (q) of
and coincides identically with the normalized Kazhdan-Lusztig R-polynomial matrix R
the symmetric group SN at q = e2πik :
S+ (x, y; k)ρ,σ = q −(ℓ(ρ)−ℓ(σ))/2 Rσ,ρ (q) ∈ Z[s],

s = q 1/2 − q −1/2 = 2i sin(πk),

for all σ, ρ ∈ SN , with S+ (x, y; k) = Tew0 Pw−1
in the regular representation of the Iwahori-Hecke
0
algebra Hq (SN ). The proof combines three ingredients: (i) zero-curvature isomonodromy of the
extended Dunkl-Euler connection in (t, x, y), a multi-pole telescoping Hankel bridge, and a direct
elementary majorant-series perturbation bound at isolated eigenvalue collisions; (ii) an adjacent
wall-crossing relation Pi S(N ) Pi = Ei+1,i (s) S(N ) Ei,i+1 (s)−1 obtained by half-turn continuation
around xi = xi+1 ; and (iii) a short length induction identifying the unique intertwiner normalized
on the minimum-action saddle w0 with Tew0 Pw−1
.
0
As an immediate corollary, we prove unconditionally Conjecture 3.1 of Morikawa
(arXiv:2612.20536v1) for all N ≥ 2: on each real Borel ray, every non-adjacent pole preceding
the nearest transposition is Bruhat-incomparable and strictly removable, while the first
singularity occurs at the nearest transposition with universal Stokes constant Sk = 2i sin(πk).
We also establish the exact reflection-order factorization into elementary transposition factors
e (N ) R
e (N )T = Te2 (sharing the characteristic
Ea,b (s), the exact full-twist monodromy identity R
w0
2πikT
polynomial of e
, and conjugate to it for generic k) with Chebyshev content-sum traces,
e (N ) |k=p = (−1)p 2πi Tlower , and
the purely transpositional first-order Cheshire cat variation ∂k R
exact rational-coupling cancellations including golden-ratio zeros of the S4 longest-element entry
at k ∈ {1/10, 3/10, 7/10, 9/10}. All finite algebraic identities, exact certificates, and numerical
predictions are backed by a four-layer verification suite comprising a zero-float exact Z[s] verifier,
a pure-Init Lean 4.36.0 formalization (53 audited theorems: integer-valued universal algebraic
lemmas, full S2 and S3 matrix verifications, and standalone Z[s] side-identities for certified
S3 , S4 , S5 entries; general-N Theorem 1.1(i) and the analytic proofs are not formalized in
Lean; no Mathlib, no axioms beyond propext and Quot.sound), numerical ODE continuations
in double precision together with 50- to 60-digit mpmath algebraic checks, and deterministic
manuscript hygiene checks.

1

Introduction

The Harish-Chandra-Itzykson-Zuber (HCIZ) integral over the unitary group [18, 19] is famously oneloop exact: its saddle-point expansion around each permutation saddle terminates as a consequence
of Duistermaat-Heckman localization. By contrast, its orthogonal (β = 1) and general β-deformed
counterparts exhibit genuinely divergent, resurgent semiclassical expansions. In a recent preprint,
Morikawa [23] formulated the β-deformed HCIZ integral (β = 2k) in terms of the type-A Dunkl
1


kernel Kk (x, y) [14, 15, 24, 25, 26], showed that the N !-component vector Yσ (t) = tkM Kk (tx, σy)
(with M = N (N − 1)/2) obeys a rank-N ! linear differential system
dY
k
= S(x, y) + T Y,
dt
t


S(x, y) = diag(Sσ )σ∈SN ,

Sσ =

N
X

xi yσ(i) ,

(1.1)

i=1

where T is the adjacency matrix of the Cayley graph of SN generated by the set T of all M
transpositions, and derived the corresponding Fuchsian Okubo system for the Borel transforms
b (σ) (ζ) of its formal solutions at t = ∞.
H
On the basis of an exact hypergeometric evaluation for N = 2, a scalar projection formula for
N = 3, and exact rational large-order numerical experiments for N = 3, 4, Morikawa [23] posed
two central problems:
(1) Nearest-singularity conjecture ([23, Conjecture 3.1]). Verbatim: “Let T be the set of
the M transpositions, let k > 0 be non-integer, and let x and y be real and generic. On each
b (σ) is at A(σ)
real ray from the origin, the first singularity of H
στ with τ ∈ T of the smallest
modulus on this ray, and Sστ σ = Sk = 2i sin πk; the poles of Eq. (3.1) before it are removable
(σ)
for this column. If the ray contains no Aστ , the column has no singularity on it.” (A
concluding footnote in [23] notes a proposed proof of Conjecture 3.1 not yet verified by the
author or included in the preprint.)
(2) Full lateral Stokes dictionary ([23, Section 5]). For singularities reached by lateral
continuation γ± along the real axis, non-adjacent saddles contribute with coefficients that
are polynomials in s = 2i sin(πk) = q 1/2 − q −1/2 (q = e2πik ), such as (s, s, s2 , s2 , s + s3 ) for
N = 3 and x = (0, 2, 3), y = (0, 3, 4). Identify the exact combinatorial and Hecke-algebraic
dictionary governing the full N ! × N ! Stokes matrix for all N ≥ 2.
The main result of this paper resolves both problems for all N ≥ 2, all k ∈ C, and all generic
real spectra x, y ∈ RN (in particular covering the entire domain k > 0, k ∈
/ Z of Conjecture 3.1).

1.1

Main results

Let SN act on {1, . . . , N } on the left, with length function ℓ(σ) = |{(a, b) : 1 ≤ a < b ≤ N, σ(a) >
σ(b)}|, longest element w0 (a) = N + 1 − a, simple transpositions si = (i, i + 1) (1 ≤ i ≤ N − 1), and
strong Bruhat order ≤. Let Ru,v (q) ∈ Z[q] denote the classical Kazhdan-Lusztig R-polynomials [21],
defined by Ru,u (q) = 1, Ru,v (q) = 0 for u ̸≤ v, and for any right descent vsi < v,
(

Ru,v (q) =

Rusi ,vsi (q)
qRusi ,vsi (q) + (q − 1)Ru,vsi (q)

if usi < u,
if usi > u.

(1.2)

Set q = e2πik , q 1/2 = eπik , and s = q 1/2 − q −1/2 = 2i sin(πk), and define the normalized Kazhdane (N ) (q) ∈ End(C[SN ]) by
Lusztig R-matrix R
e (N ) (q)ρ,σ := q −(ℓ(ρ)−ℓ(σ))/2 Rσ,ρ (q).
R

(1.3)

For each pair 1 ≤ a < b ≤ N and parameter s ∈ C, define the elementary unipotent operator
Ea,b (s) ∈ End(C[SN ]) and permutation operator Pw ∈ End(C[SN ]) by
Ea,b (s) eσ := eσ + s 1σ(a)<σ(b) eστab ,

Pw eσ := eσw−1 ,

(1.4)

where τab = (a, b) is the transposition exchanging positions a and b. Write Pi := Psi , Ei (s) :=
Ei,i+1 (s), and CN := {u ∈ RN : u1 < u2 < · · · < uN }.
Theorem 1.1 (Exact Stokes matrix and reflection-order factorization). Let N ≥ 2 and k ∈ C, with
q = e2πik and s = q 1/2 − q −1/2 = 2i sin(πk).
2


(i) Iwahori-Hecke realization and factorizations. The operators Tei := Ei (s)Pi (1 ≤ i ≤
N − 1) satisfy the normalized Iwahori-Hecke relations Tei2 − sTei − I = 0, Tei Tej = Tej Tei for
|i − j| ≥ 2, and Tei Tei+1 Tei = Tei+1 Tei Tei+1 . Moreover, the operator Tew0 Pw−1
admits the two
0
reflection-order factorizations
e (N ) (q) = Tew P −1 = EN −1,N (s) · · · E1,N (s) · · · E2,3 (s)E1,3 (s) E1,2 (s)
R
0 w0


= E1,2 (s) E1,3 (s)E2,3 (s) · · · E1,N (s) · · · EN −1,N (s) ,


(1.5)


and its (ρ, σ)-entry equals the normalized Kazhdan-Lusztig R-polynomial (1.3), which is an
element of Z[s] of parity ℓ(ρ) − ℓ(σ) (mod 2) and degree at most ℓ(ρ) − ℓ(σ).
(ii) Exact Stokes matrix on CN × CN . For all generic (x, y) ∈ CN × CN (meaning all N !
b
actions Sσ (x, y) are distinct), the canonical Stokes matrix S+ (x, y; k) := Yb0−1
− Y0+ of (1.1)
e (N ) (q)
across the positive real Borel ray arg ζ = 0 is independent of (x, y) and equals R
identically:
S+ (x, y; k)ρ,σ = q −(ℓ(ρ)−ℓ(σ))/2 Rσ,ρ (q)
for all σ, ρ ∈ SN .
(1.6)
In particular, along the upper lateral continuation path γ+ on R+ , the Stokes constant of the
+
e (N ) (q)ρ,σ ; along the lower
b (σ) at A(σ)
Borel transform H
ρ = Sσ − Sρ > 0 equals Sρ,σ (k) = R
e (N ) (q)ρ,σ . On the negative real ray R− , the
continuation γ− on R+ , it equals (−1)ℓ(ρ)−ℓ(σ)−1 R
−
e (N ) (q)T = q −(ℓ(σ)−ℓ(ρ))/2 Rρ,σ (q), and the
lower lateral continuation γ− yields Sρ,σ (k) = R
ρ,σ
e (N ) (q)T .
upper continuation γ+ yields (−1)ℓ(σ)−ℓ(ρ)−1 R
ρ,σ
e (N ) (q) satisfies Pw R
e (N ) (q)Pw =
(iii) Symmetry, inversion, and monodromy. The matrix R
0
0
(N
)
T
(N
)
(N
)
−1
e
e
e
R (q) , R (q)R (q ) = I, and the full-twist monodromy identity
e (N ) (q) R
e (N ) (q)T = Te2 ,
R
w0

(1.7)

which shares the exact characteristic polynomial of e2πikT (and is conjugate to it for all generic
k ∈ C), with eigenvalues q c(λ) = e2πikc(λ) of multiplicity (f λ )2 for each partition λ ⊢ N , where
P
c(λ) = (r,c)∈λ (c − r) is the content sum and f λ is the number of standard Young tableaux
of shape λ.
Corollary 1.2 (Unconditional proof of Morikawa’s Conjecture 3.1). Let N ≥ 2, let k ∈ C \ Z
be non-integer (in particular any non-integer k > 0), and let x, y ∈ RN be real and generic (with
distinct coordinates and distinct actions Sσ ). For every σ ∈ SN and on each real ray R± from the
origin in the Borel plane:
(σ)

(σ)

(i) Every pole Aρ of the Okubo system preceding the nearest transposition pole Aστ (τ ∈ T ) on
that ray is strictly removable (cρσ (k) = 0).
(σ)

b (σ) (ζ) on
(ii) If the ray contains at least one transposition pole Aστ , the first singularity of H
(σ)
that ray lies at the transposition τ ∈ T minimizing |Aστ | on that ray, with universal Stokes
constant Sστ,σ (k) = Sk = 2i sin(πk), independent of N , x, y, and σ.
b (σ) (ζ) extends holomorphically along the entire
(iii) If the ray contains no transposition pole, H
ray without singularities.
(σ)

Consequently, whenever the minimum modulus minτ ∈T |Aστ | is attained uniquely across R+ ∪ R− ,
the leading large-order asymptotic expansion [23, Eq. (3.4)] holds for all N ≥ 2, all non-integer
k ∈ C, and all generic real spectra x, y ∈ RN (if a transposition pole on R+ ties in modulus with
one on R− , the leading coefficient is the sum of the two contributions).
Corollary 1.3 (Cheshire cat filtration and rational-coupling zeros). Let p ∈ Z and write k = p + ϵ.
Since s = 2i sin(πk) = (−1)p 2πi ϵ + O(ϵ3 ):
3


e (N ) (1) = I, so every lateral Stokes constant vanishes identically.
(i) At ϵ = 0 (s = 0), R

(ii) Expanding (1.5) in powers of s, the coefficient of s0 is I, the coefficient of s1 is Tlower with
(Tlower )ρ,σ = 1σ<ρ, σ−1 ρ∈T , and every non-adjacent off-diagonal entry (σ =
̸ ρ, σ −1 ρ ∈
/ T ) is
2
divisible by s . Consequently,
e (N ) (e2πik )
∂k R
= (−1)p 2πi Tlower ,
k=p

recovering the purely transpositional first-order variation underlying the Cheshire cat identity [23, Theorem 4.1].
(iii) Explicit exact zeros of lateral Stokes constants occur at rational multiplicities k ∈
/ Z: in S3 ,
(3)
2
e
Rw0 ,id = s(s + 1) vanishes at k ∈ {1/6, 5/6} + Z; in S4 (0-indexed notation), the longest
(4)

2
2
e
transposition R
(0,3),id = s(s + 1) has a double zero at k ∈ {1/6, 5/6} + Z, the two length-5
four-cycles s3 (s2 + 2) vanish at k ∈ {1/4, 3/4} + Z, all five length-4 entries s2 (s2 + 1) vanish
e (4) = s2 (s4 + 3s2 + 1) vanishes at the
at k ∈ {1/6, 5/6} + Z, and the longest-element entry R
w0 ,id
golden-ratio points k ∈ {1/10, 3/10, 7/10, 9/10} + Z.

1.2

Relation to prior work and organization

This work builds directly on four established literatures. First, the Iwahori-Hecke algebra monodromy of the rational Dunkl/KZ connection around the root hyperplanes xi = xj is classical, going
back to Cherednik [6, 7], Broué, Malle, and Rouquier [5], and the KZ functor of Ginzburg, Guay,
Opdam, and Rouquier [17]; the reflection-order realization of Kazhdan-Lusztig R-polynomials and
their algebraic symmetries in Theorem 1.1(i) and (iii) are classical results of Kazhdan-Lusztig [21],
Deodhar [12], Dyer [16], and Björner-Brenti [3, Ch. 5]; the full-twist central character q c(λ) on Specht
modules comes from the representation theory of type-A Hecke algebras (Dipper and James [13]);
eR
e T ∼ e2πikT reflects the Drinfeld-Kohno/KZ monodromy correand the monodromy conjugacy R
spondence [6, 5, 27] (we include concise proofs and explicit trace polynomials for completeness).
Second, Borel-Laplace summability and isomonodromic invariance of Stokes multipliers for irregular
rank-1 systems are due to Balser, Jurkat, and Lutz [2], Jimbo, Miwa, and Ueno [20], and Balser [1],
and the constancy of Stokes matrices across coalescing eigenvalues with vanishing residue entries
is established under explicit admissibility hypotheses by Cotti, Dubrovin, and Guzzetti [8] (our
Proposition 5.1 gives a self-contained elementary proof tailored to our disjoint non-transposition
walls). Third, the adjacent wall-crossing relation in Proposition 5.2 is an explicit instance of
Dubrovin’s braid-group action on Stokes matrices [9] (and quantum-Weyl-group braid actions [4]),
while asymptotic analysis of the Dunkl kernel has been studied by de Jeu [10] and Rösler and
de Jeu [11]. Fourth, monodromy of the regular-singular Casimir connection has been linked to
quantum Weyl groups by Toledano Laredo [27] and Millson and Toledano Laredo [22], while Stokes
matrices of irregular rank-1 connections with diagonal irregular term and Casimir/gln residue have
been related to quantum-group R-matrices and Lusztig braids by Boalch [4] and Xu [28].
Within this established framework, the genuinely new contribution of the present paper is the
exact analytic and combinatorial identification of the full N ! × N ! lateral Stokes matrix of the
β-deformed HCIZ (type-A Dunkl-Euler) differential system with the normalized Kazhdan-Lusztig
e (N ) (q) in the regular representation of Hq (SN ), together with
R-polynomial matrix Tew0 Pw−1
=R
0
the unconditional resolution of Morikawa’s Conjecture 3.1 [23], the explicit multi-pole lateral
Borel-singularity dictionary (including the γ− -on-R+ parity law, proved directly as a holomorphic
identity in k, and the companion γ+ -on-R− law), and the explicit Cheshire-cat and rational-coupling
cancellation formulas for S3 , S4 , S5 .
Section 2 recalls and proves algebraically Theorem 1.1(i), Theorem 1.1(iii), and Bruhat-action
monotonicity. Section 3 establishes flatness of the extended Dunkl-Euler connection, formal
invariance, isomonodromy (invoking the standard Borel-Laplace theory of [1]), the branch-cut jump
formula, and the multi-pole telescoping Stokes bridge. Section 4 proves the elementary isolated-pair
4


scaling limit lemma (Lemma 4.1) for both Tρσ = 0 and Tρσ = 1, and its extension to pairwise
disjoint colliding pairs. Section 5 combines wall-by-wall constancy on CN × CN (for all N ≥ 2,
including simultaneous disjoint walls for N ≥ 5), adjacent wall-crossing, and intertwining uniqueness
to complete the proof of Theorem 1.1(ii) and Corollaries 1.2 and 1.3. Section 6 presents exact
tables for S3 , S4 , and S5 , explicit rational-coupling cancellations, and high-precision cross-checks.
Appendix A documents the four verification layers, including the exact scope of the pure-Init
Lean 4.36.0 formalization.

Iwahori-Hecke Algebra, Factorizations, and Bruhat Monotonicity

2

Throughout, we work in the group algebra C[SN ] with standard basis {eσ : σ ∈ SN }. All polynomial
identities in Theorem 1.1(i) and the symmetry and inversion relations in Theorem 1.1(iii) hold over
the ring Z[s] for an indeterminate s; the Specht-module eigenvalue determination in Theorem 1.1(iii)
works over C at generic q = e2πik and extends to all k ∈ C by continuity. We adopt the convention
that permutations σ ∈ SN are written in one-line notation (σ(1), . . . , σ(N )) (and 0-indexed
(σ(0), . . . , σ(N − 1)) in Table 2 and the accompanying scripts and Lean files).

2.1

Bruhat-action monotonicity

Lemma 2.1 (Action difference and Bruhat monotonicity). Let x, y ∈ CN be strictly increasing
(x1 < · · · < xN and y1 < · · · < yN ). For any σ ∈ SN and any 1 ≤ a < b ≤ N ,
Sσ (x, y) − Sστab (x, y) = (xb − xa ) yσ(b) − yσ(a) .


(2.1)

Consequently:
(i) For every transposition τab (a < b), Sστab (x, y) < Sσ (x, y) if and only if σ(a) < σ(b), if and
only if σ < στab in the strong Bruhat order. In particular, Sσ (x, y) ̸= Sστab (x, y) everywhere
on CN × CN .
(ii) If σ < ρ in the strong Bruhat order, then Sσ (x, y) > Sρ (x, y) for all (x, y) ∈ CN × CN . In
particular, no Bruhat-comparable pair can collide in CN × CN .
(iii) If σ < ρ and ℓ(ρ) − ℓ(σ) ≥ 2, then there exists µ ∈ SN with σ < µ < ρ and hence
0 < Sσ (x, y) − Sµ (x, y) < Sσ (x, y) − Sρ (x, y).
Proof. Since στab agrees with σ outside {a, b} and exchanges the values at a and b,
Sσ − Sστab = xa yσ(a) + xb yσ(b) − xa yσ(b) − xb yσ(a) = (xb − xa )(yσ(b) − yσ(a) ).
Because xb − xa > 0 and y is strictly increasing, the sign of (2.1) equals the sign of σ(b) − σ(a).
Recall that in SN , σ < στab in the strong Bruhat order if and only if σ(a) < σ(b) (for a < b),
proving (i). Part (ii) follows by induction along any Bruhat chain σ = σ0 < σ1 < · · · < σr = ρ
with σj+1 = σj τaj bj (aj < bj ). Part (iii) follows immediately from the chain property of the strong
Bruhat order and (ii).

2.2

Iwahori-Hecke relations and conjugation symmetry

Recall Ea,b (s)eσ = eσ + s 1σ(a)<σ(b) eστab and Pw eσ = eσw−1 .
Lemma 2.2 (Elementary relations). For all w ∈ SN , all distinct a, b ∈ {1, . . . , N }, and all
1 ≤ i, j ≤ N − 1:
(i) Pw1 Pw2 = Pw1 w2 and Pw Ea,b (s)Pw−1 = Ew(a),w(b) (s), where Ec,d (s)eσ := eσ + s 1σ(c)<σ(d) eστcd
for any ordered pair (c, d).
5


(ii) Ea,b (s) Ea,b (−s) = I, so Ea,b (s)−1 = Ea,b (−s).
(iii) Setting Tei := Ei (s)Pi , we have
if σ(i) < σ(i + 1),
if σ(i) > σ(i + 1).

(

eσsi
eσsi + s eσ

Tei eσ =

(2.2)

In particular, Tei2 − sTei − I = 0, Tei−1 = Tei − sI = Pi Ei (−s), Tei Tej = Tej Tei for |i − j| ≥ 2, and
Tei Tei+1 Tei = Tei+1 Tei Tei+1 for 1 ≤ i ≤ N − 2.
(iv) Pw0 Pi Ei (s) Pw0 = TeN −i for every 1 ≤ i ≤ N − 1.


Proof. (i) We have Pw1 Pw2 eσ = Pw1 eσw−1 = eσw−1 w−1 = eσ(w1 w2 )−1 = Pw1 w2 eσ . For conjugation,
2

2

1

Pw Ea,b (s)Pw−1 eσ = Pw Ea,b (s)eσw = Pw eσw + s 1σ(w(a))<σ(w(b)) eσwτab


= eσ + s 1σ(w(a))<σ(w(b)) eστw(a),w(b) .
(ii) If σ(a) > σ(b), both factors fix eσ . If σ(a) < σ(b), then (στab )(a) > (στab )(b), so Ea,b (s) fixes
eστab and hence Ea,b (s)Ea,b (−s)eσ = Ea,b (s)(eσ − seστab ) = eσ .
(iii) Formula (2.2) follows immediately from Pi eσ = eσsi and the definition of Ei (s). If
σ(i) < σ(i + 1), then Tei2 eσ = Tei eσsi = eσ + seσsi = (sTei + I)eσ ; if σ(i) > σ(i + 1), then
Tei2 eσ = Tei (eσsi + seσ ) = eσ + s(eσsi + seσ ) = (sTei + I)eσ . Hence Tei−1 = Tei − sI = Pi Ei (−s) by (ii).
Commutation for |i − j| ≥ 2 is immediate since {i, i + 1} and {j, j + 1} are disjoint. For the braid
relation, Tei and Tei+1 preserve the set of values at {i, i + 1, i + 2}. Writing eabc for the basis element
with values (a, b, c) at (i, i + 1, i + 2) and reducing by order-preserving relabeling to {1, 2, 3}, direct
evaluation on all six permutations gives:
Tei Tei+1 Tei e123 = e321 = Tei+1 Tei Tei+1 e123 ,
Tei Tei+1 Tei e132 = e312 + s e321 = Tei+1 Tei Tei+1 e132 ,
Tei Tei+1 Tei e213 = e231 + s e321 = Tei+1 Tei Tei+1 e213 ,
Tei Tei+1 Tei e231 = e132 + s e231 + s e312 + s2 e321 = Tei+1 Tei Tei+1 e231 ,
Tei Tei+1 Tei e312 = e213 + s e231 + s e312 + s2 e321 = Tei+1 Tei Tei+1 e312 ,
Tei Tei+1 Tei e321 = e123 + s e132 + s e213 + s2 e231 + s2 e312 + (s + s3 )e321 = Tei+1 Tei Tei+1 e321 .
Thus the braid relation holds identically on Z[s][SN ].
(iv) Since w0 (a) = N + 1 − a, we have w0 (i) = N + 1 − i and w0 (i + 1) = N − i. By (i),
Pw0 Pi Ei (s)Pw0 = PN −i EN +1−i,N −i (s)
= PN −i PN −i EN −i,N +1−i (s)PN −i = EN −i (s)PN −i = TeN −i .


2.3

Proof of Theorem 1.1(i) and (iii)

Proof of Theorem 1.1(i). Because the operators Tei satisfy the braid relations (Lemma 2.2(iii)),
Tew := Tei1 · · · Teir is well defined independently of the reduced expression w = si1 · · · sir . Define
R(N ) := Tew0 Pw−1
. Note that Pw−1
= Pw0 since w02 = id.
0
0
Factorizations (1.5). We prove both factorizations by induction on N ≥ 2. For N = 2,
(N )
Tew0 Pw0 = Te1 P1 = E1,2 (s)P12 = E1,2 (s). For N ≥ 3, consider the reduced word w0
=
(N −1)
(N −1)
w0
(sN −1 sN −2 · · · s1 ), where w0
reverses {1, . . . , N − 1} and fixes N . Setting um :=
(N −1)
(N −1)
w0
sN −1 · · · sN −m+1 for 1 ≤ m ≤ N − 1, we have um (N − m) = w0
(N − m) = m and
(N −1)
um (N −m+1) = w0
(N ) = N . Pushing all permutation operators to the right using Lemma 2.2(i)
gives
Tew(N ) = R(N −1) Pw(N −1) EN −1,N PN −1 · · · E1,2 P1 = R(N −1) E1,N (s)E2,N (s) · · · EN −1,N (s) Pw(N ) ,


0


0

0

6


which by induction yields the second factorization in (1.5). For the first, use the reduced word
(N )
(N −1)
(N −1)
b0
b0
w0 = (sN −1 sN −2 · · · s1 )w
, where w
reverses {2, . . . , N } and fixes 1. Setting vm :=
sN −1 · · · sN −m+1 (1 ≤ m ≤ N − 1) gives vm (N − m) = N − m and vm (N − m + 1) = N , while
cN := sN −1 · · · s1 satisfies cN (j) = j − 1 for 2 ≤ j ≤ N . Pushing permutations to the right yields
b (N −1) P (N −1) = EN −1,N (s) · · · E1,N (s) R(N −1) P (N ) ,
Tew(N ) = EN −1,N (s) · · · E1,N (s) PcN R
w
b
w
0

0

0

giving the first factorization in (1.5).
Intertwining and Kazhdan-Lusztig recurrence. In the braid group (and hence in Hq (SN )),
e
e
Ti Tw0 = Tew0 TeN −i for every 1 ≤ i ≤ N − 1 (since si w0 = w0 sN −i and both sides are reduced
products of length M + 1). Multiplying on the right by Pw0 and applying Lemma 2.2(iv) yields the
exact intertwining identity
R(N ) Pi Ei (s) = Ei (s)Pi R(N ) = Tei R(N )


(1 ≤ i ≤ N − 1).

(2.3)

(N )

Write ru,v := Rv,u ∈ Z[s]. From (1.5), every factor Ea,b (s) fixes eσ or adds s eστab with σ < στab ;
hence ru,u = 1, ru,v = 0 unless u ≤ v in Bruhat order, and every nonzero ru,v has degree at most
ℓ(v) − ℓ(u) and parity ℓ(v) − ℓ(u) (mod 2).
Now let v ∈ SN and pick any right descent vsi < v (so v(i) > v(i + 1)). Read off the (v, u)-entry
of (2.3): since v(i) > v(i + 1), formula (2.2) implies (Tei R(N ) )v,u = ru,vsi + s ru,v . On the left-hand
side, compute Pi Ei (s)eu :
• If usi > u (so u(i) < u(i + 1)), then Pi Ei (s)eu = Pi (eu + seusi ) = eusi + seu , so
(R(N ) Pi Ei (s))v,u = rusi ,v + s ru,v . Equating both sides cancels s ru,v and gives rusi ,v = ru,vsi .
• If usi < u (so u(i) > u(i + 1)), then Pi Ei (s)eu = Pi eu = eusi , so (R(N ) Pi Ei (s))v,u = rusi ,v .
Equating both sides gives rusi ,v = ru,vsi + s ru,v .
Exchanging u ↔ usi in these two equations (and substituting the first relation rusi ,v = ru,vsi into
the second, since (usi )si = u) gives, for all vsi < v:
(

ru,v =

rusi ,vsi
rusi ,vsi + s ru,vsi

if usi < u,
if usi > u.

(2.4)

Multiplying (2.4) by q (ℓ(v)−ℓ(u))/2 and using sq 1/2 = q − 1 reproduces (1.2) identically (in the second
case, ℓ(vsi ) − ℓ(usi ) = ℓ(v) − ℓ(u) − 2 and ℓ(vsi ) − ℓ(u) = ℓ(v) − ℓ(u) − 1). By induction on ℓ(v)
with base ru,u = 1 and ru,v = 0 for u ̸≤ v, we conclude ru,v = q −(ℓ(v)−ℓ(u))/2 Ru,v (q) identically.
Proof of Theorem 1.1(iii). By the classical Kazhdan-Lusztig symmetries [3, Ch. 5] (cf. [21]), namely
Rw0 v,w0 u (q) = Rvw0 ,uw0 (q) = Ru,v (q) and Ru−1 ,v−1 (q) = Ru,v (q), using Pw eσ = eσw−1 and ℓ(σw0 ) =
M − ℓ(σ),
e (N ) (q)Pw
e (N ) (q)ρw ,σw = q −(ℓ(ρw0 )−ℓ(σw0 ))/2 Rσw ,ρw (q)
Pw0 R
0 ρ,σ = R
0
0
0
0


e (N ) (q)σ,ρ .
= q −(ℓ(σ)−ℓ(ρ))/2 Rρ,σ (q) = R
e (N ) (q)R
e (N ) (q)T = (Tew Pw )(Pw Tew Pw Pw ) = Te2 . (Note that R
e (N ) (q)w ρ,w σ =
Hence R
w0
0
0
0
0
0
0
0
0
e (N ) (q)σ,ρ also holds by the left symmetry Rw v,w u (q) = Ru,v (q).)
R
0
0
P
For the inversion identity, evaluate the classical identity u≤w≤v (−1)ℓ(w)−ℓ(u) Ru,w (q)Rw,v (q) =
e u,w (q) ∈ Z[s] has parity ℓ(w)−ℓ(u)
δu,v [3, Ch. 5] (cf. [21]) after multiplying by q −(ℓ(v)−ℓ(u))/2 : since R
−1
e u,w (q −1 ) = (−1)ℓ(w)−ℓ(u) R
e u,w (q), giving
(mod 2), sending k 7→ −k maps q 7→ q and s 7→ −s, so R
(N
)
−1
(N
)
(N
)
(N
)
−1
e
e
e
e
R (q )R (q) = I and hence R (q)R (q ) = I.
Finally, consider the eigenvalues of Tew2 0 . For generic q, the algebra Hq (SN ) is semisimple and
its irreducible modules are the Specht modules Sqλ (λ ⊢ N ) of dimension f λ , each occurring with
multiplicity f λ in the regular representation. Because Tew2 0 is the image of the full twist in the

7


center of the braid group BN , it lies in the center of Hq (SN ) and acts on each Sqλ as a scalar ωλ (q),
continuous in k ∈ C with ωλ (1) = 1. On each Sqλ , the eigenvalues of Tei are q 1/2 (with multiplicity
m+ (λ)) and −q −1/2 (with multiplicity m− (λ)), so detSqλ (Tei )2 = q m+ (λ)−m− (λ) = q TrSλ (si ) (since
(−1)2 = 1). Multiplying over the M = N2 factors of a reduced word for w0 yields


λ

ωλ (q)f = det(Tew20 ) = det(Tei )2
Sqλ

M

λ

= q M TrSλ (si ) = q TrSλ (T ) = q f c(λ) ,

Sqλ

because all transpositions are conjugate in SN and hence TrS λ (T ) = M TrS λ (si ) = f λ c(λ). Taking
the continuous f λ -th root pinned to 1 at k = 0 yields ωλ (q) = q c(λ) = e2πikc(λ) for all λ ⊢ N and
all generic k ∈ C. Since both det(λI − Tew2 0 ) and det(λI − e2πikT ) are entire functions of k ∈ C and
agree on the dense set of generic k (where Hq (SN ) is semisimple and q c(λ) are distinct), they agree
identically for all k ∈ C, with eigenvalues q c(λ) of multiplicity (f λ )2 ; for all generic k ∈ C, both
matrices are diagonalizable and hence conjugate.

3

Extended Dunkl-Euler Connection and Stokes Matrices

Let ∆(x) := 1≤a<b≤N (xa − xb ) be the Vandermonde polynomial, and define the gauge-transformed
vector of non-symmetric type-A Dunkl kernels
Q

Yeσ (t; x, y) := ∆(x)k tkM Kk (tx, σy),

(3.1)

σ ∈ SN ,

where Kk (x, y) is the unique solution of Di Kk (x, y) = yi Kk (x, y), Kk (0, y) = 1 analytic in x [14, 15,
P
1−s
24]. Here Di = ∂xi + k j̸=i xi −xijj , and sij acts on x by exchanging xi and xj . Since Kk (wx, wy) =
Kk (x, y), we have sij Kk (tx, σy) = Kk (tx, στij y).
Introduce the diagonal matrices Y (i) := diag(yσ(i) )σ∈SN , the off-diagonal Casimir-Dunkl matrices
Ci (x) :=

P
Pτij
1≤a<b≤N Pτab . Let
j̸=i xi −xj , and the Cayley-graph adjacency matrix T :=

P

ΩN := (x, y) ∈ CN × CN : xa ̸= xb , ya ̸= yb for a ̸= b, and Sσ (x, y) ̸= Sρ (x, y) for σ ̸= ρ .


Proposition 3.1 (Flatness and formal invariance). Define the differential operators on C∗ × ΩN
acting on End(C[SN ])-valued functions by
k
∇t := ∂t − S(x, y) + T ,
t


∇xi := ∂xi − t Y (i) + k Ci (x)


(1 ≤ i ≤ N ).

(3.2)

(i) For non-singular multiplicities k ∈
/ {−m/j : 2 ≤ j ≤ N, m ∈ Z>0 , j ∤ m} where the Dunkl
kernel Kk exists, the vector Ye (t; x, y) of (3.1) satisfies ∇t Ye = 0 and ∇xi Ye = 0 for all
1 ≤ i ≤ N . (Parts (ii)-(iv) hold identically for all k ∈ C.)
(ii) The connection is flat: [∇t , ∇xi ] = 0 and [∇xi , ∇xj ] = 0 for all 1 ≤ i, j ≤ N .
(iii) For every (x, y) ∈ ΩN , the unique formal fundamental matrix solution Yb (t; x, y) =
P
−n solving ∇ Y
b = 0 also satisfies
P (t; x, y) etS(x,y) with P (t; x, y) = I + ∞
t
n=1 Hn (x, y)t
∇xi Yb = 0 identically for all 1 ≤ i ≤ N .
(iv) By x ↔ y symmetry, the analogous operators ∇yj := ∂yj −(tX (j) +k Cej (y)) (1 ≤ j ≤ N ), where
X (j) := diag(xσ−1 (j) )σ∈SN and Cej (y) :=

Qτjm
m̸=j yj −ym

P

with Qτjm eσ := eτjm σ , also commute

with ∇t and ∇xi and annihilate Yb .
Proof. (i) Using ∂xi log ∆(x) =

P
1
1
j̸=i xi −xj , the scalar diagonal terms ±k
j̸=i xi −xj cancel idenP
tically in ∂xi (∆(x)k Kk (tx, σy)), leaving ∇xi Ye = 0. The Euler combination N
i=1 xi Di = x · ∂x +

k

P

a<b (1 − sab ) yields ∇t Y = 0 as in [23, Eq. (2.3)].

P

e

8


(ii) Write At = S + kt T and Ai = tY (i) + kCi . For [∇t , ∇xi ] = ∂xi At − ∂t Ai + [At , Ai ]: since
∂xi S = Y (i) = ∂t Ai , the derivative terms cancel. In [At , Ai ], [S, Y (i) ] = 0 (both diagonal), and
[T, Ci ] = 0 because T lies in the center of C[SN ] while Ci ∈ C[SN ]. The remaining term is
k([S, Ci ] + [T, Y (i) ]). Both matrices vanish off transposition pairs (σ, στab ), and on (σ, στab ):
(i)

(i)

• if i ∈
/ {a, b}, then (Ci )σ,στab = 0 and Yστab ,στab = Yσ,σ , so both vanish;
• if {a, b} = {i, j}, then (Sσ − Sστij )/(xi − xj ) = yσ(i) − yσ(j) , which cancels (yστij (i) − yσ(i) ) =
yσ(j) − yσ(i) .
Hence [∇t , ∇xi ] = 0.
For [∇xi , ∇xj ] = ∂xj Ai − ∂xi Aj + [Ai , Aj ] (i ̸= j): the O(t2 ) term is [Y (i) , Y (j) ] = 0. The O(t1 )
term is k([Y (i) , Cj ] − [Y (j) , Ci ]), whose (σ, στab )-entry vanishes unless {a, b} = {i, j}, in which case
it equals
!
yσ(i) − yσ(j) yσ(j) − yσ(i)
k
−
= 0.
xj − xi
xi − xj
Pτ

Pτ

ij
The O(t0 ) derivative term is k (xi −xijj )2 − (xj −x
= 0. Finally, [Ci , Cj ] vanishes by the infinitesimal
2
i)
braid (Arnold) identity: for each distinct a ∈
/ {i, j}, using τia τja = τij τia = τja τij and the partial
fraction identity


1
1
1
−
−
= 0,
(xi − xa )(xj − xa ) (xi − xj )(xj − xa ) (xi − xa )(xi − xj )
the coefficients of each 3-cycle τia τja and its inverse cancel identically, while disjoint pairs commute.
(iii) Since [∇t , ∇xi ] = 0 and ∇t Yb = 0, the matrix W
:= Yb −1 (∇xi Yb ) = e−tS Qi (t)etS satisfies
i
−1
(i)
∂t Wi = 0, where Qi (t) := P
∂xi P + t[P, Y ] − kCi P is a formal series in t−1 starting at O(t0 )
(since [I, Y (i) ] = 0). For ρ ̸= σ, the factor et(Sσ −Sρ ) with Sσ =
̸ Sρ forces Qi,ρσ (t) ≡ 0, while for
ρ = σ, ∂t Qi,σσ (t) = 0 implies Qi,σσ (t) = Qi,σσ (∞) = −k(Ci )σσ = 0. Hence Wi ≡ 0, i.e., ∇xi Yb = 0.
(iv) The symmetry Kk (x, y) = Kk (y, x) shows that ∆(y)k tkM Kk (tx, σy) (not Ye , which carries
only ∆(x)k ) is annihilated by ∇yj , and the exact same calculation as (ii)-(iii) gives [∇t , ∇yj ] =
[∇yj , ∇ym ] = 0 and ∇yj Yb = 0. For the mixed commutator [∇xi , ∇yj ]: the O(t2 ) term [Y (i) , X (j) ] = 0
(i)

(j)

(both diagonal); the O(t1 ) term cancels because ∂yj Yσσ = δj,σ(i) = δi,σ−1 (j) = ∂xi Xσσ , while for
y −yj
ρ = τjm σ with σ(i) = j and σ(a) = m (a ̸= i), the entry of [Y (i) , Cej ] equals ym
= −1 and
j −ym
−xi
that of [X (j) , Ci ] equals xxai −x
= −1, so their difference vanishes identically (and symmetrically
a
when σ(i) = m and σ(a) = j, both equal +1; all other off-diagonal entries vanish); and at O(t0 ),
∂yj Ci = ∂xi Cej = 0 and [Ci , Cej ] = 0 because right multiplication (Pτia ) and left multiplication
(Qτjm ) commute in End(C[SN ]). (Verified exactly over Q for N = 2, 3, 4 in Layer 1.)

3.1

Borel-Laplace sums, Stokes factors, and isomonodromy
(σ)

(σ)

For (x, y) ∈ ΩN and σ ∈ SN , set A(σ) := diag(Aρ )ρ∈SN with Aρ := Sσ − Sρ . The Borel transform
n
b (σ) (ζ) = P∞ h(σ)
H
n=0 n ζ /n! of the σ-column of P (t; x, y) solves the Fuchsian Okubo system [23,
Eq. (3.1)]:
b (σ)
 dH
b (σ) (ζ),
b (σ) (0) = eσ .
A(σ) − ζ
= kT H
H
(3.3)
dζ
Call a direction θ ∈ R regular at (x, y) if Sσ − Sρ ∈
/ eiθ R>0 for all σ ̸= ρ, and singular otherwise.
Along any regular ray ζ = reiθ (r ≥ 0), the point ζ = ∞ is a regular singularity of (3.3) with fixed
b (σ) and its (x, y)-derivatives have at most polynomial
exponents (the eigenvalues of −kT ), so H
growth as r → ∞, uniformly on compact subsets of the open domain
Uθ := (x, y) ∈ ΩN : θ is regular at (x, y) .


9


Therefore the Borel-Laplace sum
"
(σ)
Ybθ (t; x, y) := etSσ

eσ +

Z eiθ ∞
0

−tζ dH

dζ e

b (σ)

dζ

#

(ζ; x, y)

(3.4)

converges absolutely on the open half-plane Re(teiθ ) > 0 and defines the canonical fundamental
matrix solution Ybθ (t; x, y) of ∇t Ye = 0 with Gevrey-1 asymptotic expansion Yb (t; x, y) as t → ∞.
Because Uθ is open and the set of singular rays is finite, there exists η > 0 such that every
θ′ ∈ (θ − η, θ + η) is also regular at (x, y) and Ybθ′ = Ybθ on their overlapping half-planes (by Cauchy’s
′
theorem, as no finite pole lies between eiθ R>0 and eiθ R>0 ). Consequently, Ybθ carries the Gevrey-1
asymptotic expansion Yb on the widened open sector Σθ,η := {t ∈ C∗ : | arg t + θ| < π2 + η} of
opening π + 2η > π, which uniquely determines Ybθ by Watson’s lemma (see [1]).
Definition 3.2 (Sector Stokes matrices). For (x, y) ∈ Uθ1 ∩ Uθ2 with θ1 < θ2 , define the sector
Stokes matrix
S(x, y; θ1 , θ2 ) := Ybθ1 (t; x, y)−1 Ybθ2 (t; x, y),
(3.5)
evaluated on the nonempty intersection Re(teiθ1 ) > 0 ∩ Re(teiθ2 ) > 0 when θ2 − θ1 < π, and
extended to arbitrary θ1 < θ2 by the cocycle rule
S(x, y; θ1 , θ2 ) = S(x, y; θ1 , θm ) S(x, y; θm , θ2 )

(θ1 < θm < θ2 , (x, y) ∈ Uθm ).

(3.6)

For generic real (x, y) ∈ RN × RN , the only singular rays are θ ≡ 0, π (mod 2π), and we define the
positive-ray Stokes matrix by
S+ (x, y; k) := S(x, y; −δ, +δ)
for any sufficiently small δ ∈ (0, π).
Because ∇t Ybθ1 = ∇t Ybθ2 = 0 and ∇xi Ybθ = ∇yj Ybθ = 0, the matrix S(x, y; θ1 , θ2 ) is independent
of t and satisfies ∂xi S = ∂yj S = 0 identically (cf. [2, 20]).
Lemma 3.3 (Isomonodromy). For any fixed θ1 < θ2 , the sector Stokes matrix S(x, y; θ1 , θ2 ) is
locally constant on every connected component of Uθ1 ∩ Uθ2 .
Proof. It suffices to prove local constancy when 0 < θ2 −θ1 < π; the general case follows immediately
from the cocycle rule (3.6). Fix a compact subset K ⊂ Uθ1 ∩ Uθ2 . For each θ ∈ {θ1 , θ2 }, every
(σ)
finite pole Aρ (x, y) = Sσ (x, y) − Sρ (x, y) (ρ ̸= σ) of the Fuchsian Okubo system (3.3) stays
uniformly bounded away from the ray eiθ R≥0 for all (x, y) ∈ K, while ζ = ∞ is a regular
singularity whose indicial exponents (the eigenvalues of −kT ) are independent of (x, y). By standard
parameter-dependent Borel-Laplace summability for rank-1 irregular linear systems (Balser [1];
b (σ) (ζ; x, y) and its first partial derivatives in (x, y) satisfy uniform
see also [2, 20]), the sum H
polynomial growth bounds along ζ = reiθ as r → ∞ over (x, y) ∈ K (indeed, fix r0 > 0 strictly
(σ)
b (σ) and ∂x H
b (σ) are uniformly
below min(x,y)∈K,ρ̸=σ |Aρ |: on the compact disk r ≤ r0 both H
i
(σ)

bounded, while for r ≥ r0 the distance from ζ = reiθ to every finite pole including Aσ = 0 is
uniformly bounded below by cK (1 + r) for some cK > 0, so differentiating (3.3) gives a linear ODE
b (σ) ∥), to which Gronwall’s
b (σ) with coefficient norm O((1 + r)−1 ) and forcing O((1 + r)−1 ∥H
for ∂xi H
inequality on [r0 , ∞) yields uniform polynomial growth).
Consequently, differentiation under the integral sign in (3.4) is valid on Re(teiθ ) > 0, showing
that Ybθ (t; x, y) is holomorphic in (x, y) ∈ Uθ and that the matrix Zi := ∇xi Ybθ admits the formal
asymptotic expansion ∇xi Yb = 0 (Proposition 3.1(iii)) as t → ∞ in Re(teiθ ) > 0. Moreover, shrinking
K if necessary, choose η > 0 such that every θ′ ∈ [θ −η, θ +η] is regular throughout K; since Ybθ′ = Ybθ
on their overlapping half-planes, Zi admits the identically zero Gevrey-1 asymptotic expansion on
the widened open sector Σθ,η = {t ∈ C∗ : | arg t + θ| < π2 + η} of opening π + 2η > π. By flatness
[∇t , ∇xi ] = 0 (Proposition 3.1(ii)), Zi solves the homogeneous ODE ∇t Zi = 0, so writing Zi = Ybθ C
for a constant matrix C, every entry Cµν et(Sµ −Sν ) would have to decay super-exponentially on all
10


closed subsectors of Σθ,η of opening strictly greater than π. Since for any nonzero Sµ − Sν ∈ C∗
the half-plane Re(t(Sµ − Sν )) > 0 intersects Σθ,η (as π + 2η > π), this forces C = 0, i.e., ∇xi Ybθ = 0
identically. By x ↔ y symmetry and Proposition 3.1(iv), ∇yj Ybθ = 0 identically as well.
Therefore, on the nonempty overlap Re(teiθ1 ) > 0 ∩ Re(teiθ2 ) > 0,
∂xi S = ∂xi Ybθ−1
Ybθ2 = −Ybθ−1
(∂xi Ybθ1 )Ybθ−1
Ybθ2 + Ybθ−1
(∂xi Ybθ2 )
1
1
1
1


= −Ybθ−1
(tY (i) + kCi )Ybθ2 + Ybθ−1
(tY (i) + kCi )Ybθ2 = 0,
1
1
and identically ∂yj S = 0 and ∂t S = 0. Hence S(x, y; θ1 , θ2 ) is locally constant on every connected
component of Uθ1 ∩ Uθ2 .
Lemma 3.4 (Branch-cut jump and Stokes constant normalization). Let θ0 be an isolated singular
(σ)
b (σ) , and suppose the local expansion
ray at (x, y) containing a single pole Aρ = r0 eiθ0 (r0 > 0) of H
(σ)
along the straight segment [0, Aρ ] is
b (σ) (ζ) = (holomorphic) + cρσ (k) H
b (ρ) (ζ − A(σ) ) log(ζ − A(σ) ),
H
ρ
ρ

b (σ) )ρ
cρσ (k) = −k (T H
(σ) .
ζ=A
ρ

Then the jump between the upper continuation γ+ (θ0+ ) and lower continuation γ− (θ0− ) satisfies
(σ)

(σ)

(ρ)

0

0

0

Ybθ+ (t) − Ybθ− (t) = Sρσ (k) Ybθ− (t),

Sρσ (k) = −2πi cρσ (k).

(3.7)

In particular, S(x, y; θ0− , θ0+ )ρ,σ = Sρσ (k).
(σ)

(σ)

Proof. With the branch cut of log(ζ − Aρ ) taken along Aρ + eiθ0 R≥0 , the continuation from
(σ)
(σ)
ζ = 0 along γ+ (to the left of the ray, passing clockwise around Aρ so that arg(ζ − Aρ ) decreases
from θ0 + π to θ0 ) has argument smaller by 2π than the continuation along γ− (to the right of the
(σ)
(σ)
ray, passing counter-clockwise around Aρ so that arg(ζ − Aρ ) increases from θ0 + π to θ0 + 2π).
(σ)
Hence on the cut Aρ + eiθ0 R>0 ,
(σ)

(σ)

0

0

b + (ζ) − H
b − (ζ) = −2πi cρσ (k) H
b (ρ) (ζ − A(σ) ).
H
ρ
θ
θ

In the Laplace integral (3.4), deforming the difference

R eiθ0+ ∞

R iθ0− ∞

− 0e

onto a keyhole contour
0
(σ)
(σ)
e
iθ
−tA
around Aρ + e 0 R≥0 picks up the small-circle residue −2πi cρσ (k) eρ e ρ from cρσ (k) ρ(σ)
ζ−Aρ
R iθ0
(σ)
(σ)
b (ρ)
plus the discontinuity integral Ae (σ)∞ dζ e−tζ (−2πi cρσ ) dH
dζ (ζ − Aρ ). Shifting u = ζ − Aρ and
ρ
(σ)
using Sσ − Aρ = Sρ yields (3.7).
Lemma 3.5 (Multi-pole telescoping Stokes bridge). Let (x, y) ∈ RN × RN be generic (all Sµ real
and distinct), fix σ ∈ SN , and list all poles of (3.3) on the positive real ray R+ in strictly increasing
order:
0 < w1 < w2 < · · · < wr ,
wj := A(σ)
ρj = Sσ − Sρj > 0.
b (σ) at wj reached along the upper lateral path
Let c+
ρj ,σ (k) denote the logarithmic coefficient of H
γ+ (passing clockwise above w1 , . . . , wj−1 ), and let c−
ρj ,σ (k) denote the logarithmic coefficient at
wj reached along the lower lateral path γ− (passing counter-clockwise below w1 , . . . , wj−1 ). Define
R+ ,−
+
−
the lateral Stokes constants S+
ρj ,σ (k) := −2πi cρj ,σ (k) and Sρj ,σ (k) := −2πi cρj ,σ (k) (and 0 for
ρ∈
/ {ρ1 , . . . , ρr }). Then, for all k ∈ C,
(σ)

(σ)

Yb0+ − Yb0− =

r
X

(ρ )

b j
S+
ρj ,σ (k) Y0− ,

(σ)

(σ)

Yb0− − Yb0+ = −

j=1

r
X
j=1

In matrix form, S+ (x, y; k) = I + S+ (k) and (S+ (x, y; k))−1 = I − SR+ ,− (k).
11

(ρ )

+ ,−
b j
SR
ρj ,σ (k) Y0+ .

(3.8)


e j be the piecewise-smooth contour from 0 to +∞ that passes
Proof. For each 0 ≤ j ≤ r, let Γ
clockwise above w1 , . . . , wj and counter-clockwise below wj+1 , . . . , wr (avoiding all poles by small
e 0 = γ − and Γ
e r = γ + , so
semicircles of fixed radius smaller than 13 minℓ (wℓ+1 − wℓ )). Then Γ
0
0
(σ)

denoting by Ybe

Γj

e j gives the telescoping identity
the Laplace integral (3.4) along Γ
(σ)

(σ)

Yb0+ − Yb0− =

r
X
j=1

(σ)

Ybe

Γj

(σ) 

− Ybe

Γj−1

.

e j and Γ
e j−1 coincide on the prefix passing above w1 , . . . , wj−1
For each j ∈ {1, . . . , r}, the contours Γ
e
e j−1 passes counter-clockwise
up to wj , and differ only in that Γj passes clockwise above wj while Γ
b (σ) at
below wj , with both then continuing below wj+1 , . . . , wr to +∞. The local germ of H
wj reached by this common upper prefix has logarithmic coefficient c+
ρj ,σ (k) multiplying the
b (ρj ) (ζ − wj ). Moreover, every positive real pole of H
b (ρj ) lies
canonical holomorphic solution H
at Sρj − Sµ = (Sσ − Sµ ) − wj > 0, hence at wm − wj for some m > j. Thus, continuing the
b (ρj ) (ζ − wj ) below wj+1 , . . . , wr reproduces exactly the lower-ray
cut discontinuity −2πi c+
ρj ,σ (k) H
(ρ )

Laplace integral Yb0−j (t) after the shift u = ζ − wj (as in Lemma 3.4). Summing over j = 1, . . . , r
gives the first identity in (3.8).
e ′ passing below w1 , . . . , wj and above
For the second identity, define the dual contour Γ
j
e ′ = γ + and Γ
e ′ = γ − . The same telescoping argument now reaches wj
wj+1 , . . . , wr , so Γ
0
0
r
0
along the lower prefix γ− (giving logarithmic coefficient c−
ρj ,σ (k)), wraps in the opposite orienR ,−

+
tation (giving +2πi c−
ρj ,σ (k) = −Sρj ,σ (k)), and continues the tail above wj+1 , . . . , wr to pro-

(ρ )

(ρ)

(ρ)

+ and
b
duce Yb0+j (t). Linear independence of {Yb0− } and {Yb0+ } yields S+ = Yb0−1
− Y0+ = I + S
−1
(S+ )−1 = Yb0+ Yb0− = I − SR+ ,− .
(σ)

On a single pole at N = 2 with Aστ = α, the Okubo system yields the hypergeometric
b σ(σ) (ζ) = 2 F1 (k, −k; 1; ζ/α) [23, Proposition 3.2]. Since Re(c − a − b) = 1 > 0 for all
component H
k ∈ C, Gauss’s summation theorem gives
c(0)
στ,σ (k) = −k 2 F1 (k, −k; 1; 1) = −
(0)

k Γ(1)Γ(1)
sin(πk)
=−
,
Γ(1 − k)Γ(1 + k)
π

(3.9)

(0)

and hence Sστ,σ (k) = −2πi cστ,σ (k) = 2i sin(πk) = s.

4

Isolated-Pair Scaling Limit of the Okubo System

The following elementary lemma evaluates the Stokes factor of any isolated colliding pair of
eigenvalues using only explicit Taylor and Frobenius majorant bounds, with no external singularperturbation theorem.
Lemma 4.1 (Isolated-pair collision limit). Fix N ≥ 2, k ∈ C, σ ̸= ρ ∈ SN , and α ∈ C \ {0}. Let
A(ε) = diag(Aµ (ε))µ∈SN be a family defined for ε ∈ (0, ε0 ] such that
Aσ (ε) = 0,

Aρ (ε) = εα,

|Aµ (ε)| ≥ d0 > 0

for all µ ∈
/ {σ, ρ},

for a fixed constant d0 > 0 independent of ε. Assume ε0 < d0 /(4|α|). Then the logarithmic
b (σ) (ζ; ε) at ζ = εα along the straight segment [0, εα] satisfies
coefficient cρσ (ε; k) of H
cρσ (ε; k) = −Tρσ

sin(πk)
+ O(ε)
π

In particular, limε→0+ Sρσ (ε; k) = Tρσ s = Tρσ 2i sin(πk).
12

as ε → 0+ .

(4.1)


b (σ) (εu; ε), which satisfies
Proof. Rescale ζ = εu and define h(u; ε) := H
e
A(ε)
− u h′ (u; ε) = k T h(u; ε),

h(0; ε) = eσ ,


(4.2)

where Aeσ = 0, Aeρ = α, and |Aeµ (ε)| = |Aµ (ε)|/ε ≥ d0 /ε > 4|α| for all µ ∈ O := SN \ P , with
P := {σ, ρ}.
P
n
Step 1: Uniform limit on the disk |u| ≤ 34 |α|. Expand h(u; ε) = ∞
n=0 hn (ε)u around u = 0.
Comparing coefficients of un−1 (for µ ̸= σ) and un (for µ = σ, where Aeσ = 0) in (4.2) gives
h0 (ε) = eσ and, for n ≥ 1,
(n − 1)hn−1,µ (ε) + k(T hn−1 (ε))µ

hn,µ (ε) =

k
hn,σ (ε) = − (T hn (ε))σ .
n

(µ ̸= σ),

n Aeµ (ε)

(4.3)

Set K0 := |k|M (noting ∥T ∥∞ = M = N2 ) and Bn (ε) := maxµ̸=σ |hn,µ (ε)|. Because Tσσ = 0, the
K0
second relation in (4.3) gives |hn,σ (ε)| ≤ Kn0 Bn (ε), so maxν |hn−1,ν (ε)| ≤ max(1, n−1
)Bn−1 (ε) for
e
n ≥ 2. Substituting into the first relation and using |Aµ (ε)| ≥ |α| yields B1 (ε) ≤ |k|/|α| and


n − 1 + K0
K0
Bn (ε) ≤
Bn−1 (ε)
max 1,
n |α|
n−1


(n ≥ 2).

Since nj=2 1 + K0j−1 ≤ C1 nK0 and max(1, K0 /(n − 1)) = 1 for n > K0 + 1, there exists a constant
C2 independent of ε ∈ (0, ε0 ] such that


Q

∥hn (ε)∥∞ ≤ C2 |α|−n (n + 1)K0

for all n ≥ 0, ε ∈ (0, ε0 ].

(4.4)

For µ ∈ O, the denominator satisfies |Aeµ (ε)| ≥ d0 /ε, so (4.3) and (4.4) immediately yield
|hn,µ (ε)| ≤

ε n + K0
C2 |α|−(n−1) nK0 ≤ C3 ε |α|−n (n + 1)K0 +1
·
d0
n

for C3 := C2 |α|(1 + K0 )/d0 . Now let h(0) (u) =
(0)
2 × 2 system on P (with hO ≡ 0):
d h(0)
−u
0
σ
0 α − u du h(0)
ρ
!

!

(µ ∈ O, n ≥ 1),

(4.5)

(0) n
n=0 hn u be the exact solution of the decoupled

P∞

0 Tσρ
=k
Tρσ 0

!

(0)

!

hσ
(0) ,
hρ

h(0) (0) = eσ .

(0)

Setting ηn := ∥hn,P (ε) − hn,P ∥∞ , we have η0 = 0. For n ≥ 1, subtracting the P -block of (4.3)
(0)

for hn from that for hn (ε) leaves the exact linear recursion driven solely by hn−1,O (ε) (for the
ρ-component, with denominator nα) and hn,O (ε) (for the σ-component, with no Ae denominator):
|ηn,ρ | ≤

(n − 1 + K0 ) ηn−1 + K0 ∥hn−1,O (ε)∥∞
,
n|α|

|ηn,σ | ≤


K0
|ηn,ρ | + ∥hn,O (ε)∥∞ ,
n

(0)

where ηn,µ := hn,µ (ε) − hn,µ . Writing Qn := ηn |α|n /(n + 1)K0 +2 and inserting (4.5) gives Qn ≤

C3′ ε
2
1 − n+1
Qn−1 + n+1
(with C3′ := 2K0 |α|C3 ) for all n ≥ n0 (K0 ) := ⌈2(K0 + 2)2 ⌉ (since for
1
n ≥ n0 (K0 ) we have max(1, K0 /n) = 1 and, using 1 − n+1

K0 +2

2

0 +2)
0 +2
≤ 1 − Kn+1
+ (K
, we get
2(n+1)2


n−1+K0
n K0 +2
2
≤ 1 − n+1
). Taking C4 larger than both 12 C3′ and maxn<n0 (K0 ) Qn /ε closes the
n
n+1

C3′
2
induction Qn ≤ C4 ε for all n ≥ 0 (as 1 − n+1
C4 + n+1
≤ C4 ), yielding
−n
∥hn (ε) − h(0)
(n + 1)K0 +2
n ∥∞ ≤ C4 ε |α|

for all n ≥ 0.

(4.6)

Summing at the midpoint u0 := α/2 (where |u0 |/|α| = 1/2 < 1) gives ∥h(u0 ; ε) − h(0) (u0 )∥∞ = O(ε).
e
e
eρ = 0, B
eσ = −α,
Step 2: Frobenius fundamental matrix at u = α. Set B(ε)
:= A(ε)
− α (so B
e
and |Bµ (ε)| ≥ d0 /ε − |α| ≥ 3d0 /(4ε) > 3|α| for µ ∈ O) and shift w = u − α. Because Tρρ = 0, the
local Frobenius basis Φ(u; ε) of (4.2) around w = 0 consists of:
13


• column ρ: the unique holomorphic solution h(ρ) (w; ε) =

P∞

n=0 rn (ε)w

n with r = e ;
0
ρ

• each column ν ̸= ρ: the solution W (ν) (w; ε) = F (ν) (w; ε) + cν h(ρ) (w; ε) log w, where
P
(ν)
(ν)
n
F (ν) (w; ε) = ∞
n=0 fn (ε)w satisfies f0 = eν and the inhomogeneous ODE
e
B(ε)
− w (F (ν) )′ (w) − kT F (ν) (w) = −cν


e
B(ε)
− w (ρ)
h (w; ε).
w

At w = 0, the ρ-component of the left-hand side is −k(T eν )ρ = −kTρν , while the ρ-component
eρ = 0); this n = 0 solvability condition uniquely
of the right-hand side is +cν r0,ρ = cν (since B
forces cν := −kTρν .
(ν)

e
For n ≥ 1, the wn−1 coefficient on the right-hand side equals gn := cν −B(ε)r
n (ε) + rn−1 (ε) ,
whose µ-component for µ ∈ O equals


(ν)
gn,µ
= cν −


(n − 1)rn−1,µ + k(T rn−1 )µ
cν
+ rn−1,µ =
rn−1,µ − k(T rn−1 )µ ,
n
n


eµ (ε) in the numerator cancels the denominator B
eµ (ε) of rn,µ . By the Step 1
because the factor B
eµ | ≥ 3|α| for µ ∈ O), ∥rn−1 (ε)∥∞ ≤ C2 |α|−(n−1) nK0 , so
majorant (4.4) applied to rn (ε) (using |B
(ν)
∥gn ∥∞ ≤ C5 |α|−(n−1) nK0 uniformly in ε ∈ (0, ε0 ]. Comparing wn−1 coefficients (for µ ̸= ρ) and
wn coefficients (for µ = ρ, where the right-hand side coefficient is +cν rn,ρ ) in the inhomogeneous
ODE gives
(ν)

(ν)
fn,µ
(ε) =

(ν)

(ν)

(n − 1)fn−1,µ + k(T fn−1 )µ + gn,µ
eµ (ε)
nB

(ν)

(µ ̸= ρ),

(ν)
fn,ρ
(ε) = −

k(T fn )ρ + cν rn,ρ
.
n

Applying the exact same inductive majorant as in Step 1 (with exponent K0 + 1 to absorb the
(ν)
(ν)
uniform forcing terms ∥gn ∥∞ and |cν rn,ρ |) yields ∥fn (ε)∥∞ ≤ C6 |α|−n (n + 1)K0 +1 uniformly in ε,
(ν)
eµ (ε)| ≥ 3d0 /(4ε) yields |fn,µ
and dividing by |B
(ε)| ≤ C7 ε|α|−n (n + 1)K0 +2 for all µ ∈ O and n ≥ 1.
(ρ,0)
(σ,0)
Moreover, subtracting the decoupled 2 × 2 recursion on P (with hO ≡ 0 and FO
≡ 0) yields
(0)
the exact same ηn /Qn contraction as in Step 1 for both rn,P (ε) − rn,P (forced only by rn−1,O (ε)
(σ)

(σ,0)

and rn,O (ε), both O(ε) by Step 1 applied to rn ) and fn,P (ε) − fn,P

(forced only by the O(ε)

(σ)
(σ)
(0)
(σ)
terms fn−1,O , fn,O , and cσ (rn,ρ − rn,ρ ), noting gn,P has ρ-component 0 for n ≥ 1 and σ-component
(0)
(0)
cσ (αrn,σ + rn−1,σ ) = cσ (αrn,σ + rn−1,σ ) + O(ε|α|−n nK0 +2 )). Hence, using exponent K0 + 4 in the
(0)
(σ)
(σ,0)
Qn majorant, ∥rn (ε) − rn ∥∞ and ∥fn (ε) − fn ∥∞ are both bounded by C8 ε|α|−n (n + 1)K0 +4

for all n ≥ 0. Evaluating at w0 = u0 − α = −α/2 gives:
(ρ,0)

(a) h(ρ) (w0 ; ε) = h(ρ,0) (w0 ) + O(ε), with hO

≡ 0;
(σ,0)

(b) for ν = σ, F (σ) (w0 ; ε) = F (σ,0) (w0 ) + O(ε), with FO

≡ 0;

(ν)

eµ (ε) = Ω(ε−1 ) suppresses all non(c) for ν ∈ O, FO (w0 ; ε) = eν + O(ε) (since dividing by B
(ν)
constant terms in O), while FP (w0 ; ε) = O(1).

Thus, in the block decomposition SN = P ⊔ O, the Frobenius matrix at u0 = α/2 has the form
Φ(u0 ; ε) =

!

(0)

ΦP P (u0 ) + O(ε)
O(1)
.
O(ε)
IO + O(ε)

(0)

(4.7)

Here ΦP P (u) is the fundamental matrix of the trace-zero 2 × 2 system on P normalized at w = 0
(0)
(0)
by det ΦP P (u) = 1; by Abel’s identity, det ΦP P (u0 ) = 1, so the block upper-triangular limit matrix
in (4.7) is invertible.
14


Step 3: Extraction of cρσ (ε; k). Write h(u0 ; ε) = Φ(u0 ; ε)β(ε), where β(ε) = (βP (ε), βO (ε))T .
By definition of the Frobenius basis, the logarithmic coefficient of h(u; ε) at u = α is cρσ (ε; k) =
P
P
(0)
T
ν̸=ρ cν βν (ε) = −kTρσ βσ (ε) +
ν∈O cν βν (ε). Inverting (4.7) on h(u0 ; ε) = (hP (u0 ), 0) + O(ε)
yields
(0)
(0)
βO (ε) = O(ε),
βP (ε) = ΦP P (u0 )−1 hP (u0 ) + O(ε).
(0)

If Tρσ = 0, this gives cρσ (ε; k) = O(ε). If Tρσ = 1, then hP solves the N = 2 system, whose exact
(0)
(0)
connection coefficient is given by (3.9): −k(ΦP P (u0 )−1 hP (u0 ))σ = − sin(πk)
. Thus cρσ (ε; k) =
π
sin(πk)
−Tρσ π + O(ε).
Remark 4.2 (Extension to pairwise disjoint tight pairs). The proof of Lemma 4.1 only uses the
b (σ) and assumes Aσ (ε) = 0, Aρ (ε) = εα, and |Aµ (ε)| ≥ d0 > 0 for all µ ∈
column H
/ {σ, ρ}.
Therefore, if a family A(ε) produces any finite collection of pairwise vertex-disjoint colliding pairs
{(σr , ρr )}m
/ {σr , ρr } (in
r=1 with Sσr − Sρr = εαr (αr ̸= 0) and |Sσr − Sµ | ≥ d0 > 0 whenever µ ∈
particular, when the pair midpoints are pairwise distinct and separated from all other eigenvalues
by at least d0 ), then Lemma 4.1 applies independently to every column σr simultaneously, yielding
cρr ,σr (ε; k) = −Tρr ,σr sin(πk)
+ O(ε). In particular:
π
(a) For the adjacent boundary wall xi = xi+1 , SN partitions into N !/2 disjoint tight pairs
{σ, σsi } with ασ = (yσ(i+1) − yσ(i) )eiϕ ̸= 0. Along the isolated pair ray θ = ϕ (where all ασ
with σ(i) < σ(i + 1) point in the same direction eiϕ ), the elementary factors commute and
Lemma 3.3 yields
S x(ϕ), y; ϕ − δ1 , ϕ + δ1 = Ei (s) + O(ε) = Ei (s)


(4.8)

identically for all sufficiently small ε > 0.
(b) For any finite collection of pairwise vertex-disjoint non-transposition pairs {(σr , ρr )}m
r=1
(Tρr ,σr = 0) whose differences Sσr − Sρr = εeiϕ share the same ray θ = ϕ while remaining
uniformly separated from all other eigenvalues, the isolated-ray sector Stokes factor is a
commuting product of elementary unipotent matrices I+O(ε)Eσr ,ρr , hence equals I+O(ε) = I
identically by Lemma 3.3.

5

Complete Proof of Theorem 1.1(ii) and Corollaries

We now assemble Lemmas 2.1, 3.3, 3.4, and 4.1 to prove Theorem 1.1(ii) in three short steps.

5.1

Step 1: Constancy of S+ (x, y; k) on CN × CN

Proposition 5.1 (Chamber constancy). For every N ≥ 2 and every k ∈ C, there exists a single
matrix S(N ) (k) ∈ End(C[SN ]) such that S+ (x, y; k) = S(N ) (k) for all generic (x, y) ∈ CN × CN .
Proof. Inside the convex open cone CN ×CN , the discriminant locus D = σ̸=ρ {Sσ (x, y) = Sρ (x, y)}
is a finite union of real algebraic hypersurfaces. Write fσ,ρ (x, y) := Sσ (x, y) − Sρ (x, y) = x⊤ Dσ,ρ y,
where Dσ,ρ := Pσ − Pρ is the difference of the permutation matrices (entries in {−1, 0, 1}, row sums
and column sums 0). By Lemma 2.1(i), no transposition hypersurface fσ,στ = 0 meets CN × CN .
We first classify all coincidences on a generic point of any non-transposition hypersurface
H = {fσ,ρ = 0} ∩ (CN × CN ) (σ −1 ρ ∈
/ T ):
S

(i) Irreducibility. Every non-transposition difference satisfies rank(Dσ,ρ ) ≥ 2: if rank(Dσ,ρ ) ≤ 1,
⊤
then all nonzero rows (each of the form e⊤
σ(j) − eρ(j) with one +1 and one −1) must be
⊤
proportional to a single vector e⊤
p − eq , so every index j with σ(j) ̸= ρ(j) maps into {p, q}; by
bijectivity, exactly two indices move, forcing σ −1 ρ ∈ T . Consequently, fσ,ρ (x, y) is irreducible
over C[x, y] (a factorization L(x)M (y) would force Dσ,ρ to have rank 1; a factor depending
only on x or only on y is impossible by homogeneity of bidegree (1, 1)).
15


(ii) Simultaneous collisions are identical, non-transpositional, and vertex-disjoint. Suppose another
pair (σ ′ , ρ′ ) with σ ′ ̸= ρ′ satisfies fσ′ ,ρ′ = 0 identically on H. By irreducibility and bidegree
(1, 1), fσ′ ,ρ′ = c fσ,ρ for some c ∈ C× , so Dσ′ ,ρ′ = c Dσ,ρ . Since all nonzero entries of both
matrices lie in {−1, +1}, we must have c ∈ {+1, −1}. Reordering (σ ′ , ρ′ ) so that c = +1, we
obtain Dσ′ ,ρ′ = Dσ,ρ identically (hence fσ′ ,ρ′ = fσ,ρ identically and σ ′−1 ρ′ ∈
/ T , so Tσ′ ,ρ′ = 0).
Moreover, the pairs {σ, ρ} and {σ ′ , ρ′ } are vertex-disjoint unless they coincide: if σ ′ = σ,
then Pρ′ = Pρ so ρ′ = ρ; if σ ′ = ρ, then 2Pρ = Pσ + Pρ′ , which is impossible for distinct
permutations because entries of Pσ + Pρ′ lie in {0, 1, 2} and equal 2 only where σ and ρ′ agree.
(For N ≥ 5, distinct disjoint pairs can indeed satisfy Dσ′ ,ρ′ = Dσ,ρ identically: e.g., in S5
there are 200 such shared walls out of 3,279 incomparable walls, all verified in Layer 1.)
̸ {σs , ρs } satisfying Dσr ,ρr = Dσs ,ρs =
(iii) Distinct values. For any two distinct pairs {σr , ρr } =
Dσ,ρ , the difference fσr ,σs cannot be a scalar multiple of fσ,ρ : otherwise Dσr ,σs = ±Dσ,ρ , giving
either Pσs = Pρr (contradicting disjointness) or 2Pσr = Pσs + Pρr (impossible). Likewise, no
S
singleton µ ∈
/ r {σr , ρr } satisfies fµ,σr = ±fσ,ρ .
Let Dbad ⊂ D be the finite union of all intersections of H with any hypersurface {fµ,ν = 0}
not containing H. By (i)-(iii), Dbad has real codimension at least 2, so (CN × CN ) \ Dbad is
path-connected, and any smooth path between two points of (CN × CN ) \ D can be perturbed
smoothly inside (CN × CN ) \ Dbad to cross the smooth hypersurfaces of D \ Dbad transversally
at finitely many points. By Lemma 3.3, S+ (x, y; k) is constant on each connected component
of (CN × CN ) \ D. It therefore suffices to show that S+ (x, y; k) does not jump across any point
(x∗ , y ∗ ) ∈ D \ Dbad .
At such a point, the colliding pairs form a finite collection {(σr , ρr )}m
r=1 of pairwise vertexdisjoint non-transposition pairs (Tρr ,σr = 0 for all r) satisfying fσr ,ρr = fσ,ρ identically, whose
common values ur := Sσr (x∗ , y ∗ ) = Sρr (x∗ , y ∗ ) are pairwise distinct and distinct from all remaining
singleton eigenvalues; let 2d0 > 0 be the minimum gap between distinct values in {Sµ (x∗ , y ∗ )}.
Because ∂yj fσ,ρ (x∗ , y ∗ ) = x∗σ−1 (j) − x∗ρ−1 (j) is not identically zero, choose v ∈ R2N with dfσ,ρ (v) = 1,
and define (x(ε, ϕ), y(ε, ϕ)) := (x∗ , y ∗ ) + εeiϕ v (ϕ ∈ [0, π]) with an O(ε2 ) reparametrization so that
fσ,ρ (x(ε, ϕ), y(ε, ϕ)) = εeiϕ identically. Since fσr ,ρr = fσ,ρ identically for every r, all m colliding
pairs satisfy Sσr − Sρr = εeiϕ simultaneously, while every non-paired difference Sµ − Sν stays within
O(ε) of a nonzero real number of modulus ≥ 2d0 .
Fix a small angle δ0 ∈ (0, π/4), and take ε > 0 small enough that all non-paired rays arg(Sµ −Sν )
lie in (−δ0 /2, δ0 /2) ∪ (π − δ0 /2, π + δ0 /2) for all ϕ ∈ [0, π]. Write (x− , y− ) := (x(ε, 0), y(ε, 0)) and
(x+ , y+ ) := (x(ε, π), y(ε, π)). Then:
(a) For ϕ ∈ [0, δ0 ], no singular ray crosses −δ0 /2 or 32 δ0 . By Lemma 3.3 and the cocycle rule (3.6),
S+ (x− , y− ; k) = S x(ε, δ0 ), y(ε, δ0 ); − δ20 , 3δ20


= S x(ε, δ0 ), y(ε, δ0 ); − δ20 , δ20 · S x(ε, δ0 ), y(ε, δ0 ); δ20 , 3δ20 .


In the second factor, the only singular ray in (δ0 /2, 3δ0 /2) is θ = δ0 , carrying precisely the
(σ )
pairwise vertex-disjoint poles Aρr r = εeiδ0 (1 ≤ r ≤ m), all with Tρr ,σr = 0. By Remark 4.2(b)
and Lemma 3.3, this factor equals I identically.
(b) For ϕ ∈ [π − δ0 , π], symmetrically, the only singular ray in (−3δ0 /2, −δ0 /2) is θ = −δ0 ,
(ρ )
carrying the reversed disjoint poles Aσrr = εe−iδ0 with Tσr ,ρr = 0. Its Stokes factor equals I
identically, so

S+ (x+ , y+ ; k) = S x(ε, π − δ0 ), y(ε, π − δ0 ); − δ20 , δ20 .
(c) For ϕ ∈ [δ0 , π − δ0 ], the pair rays arg(Sσr − Sρr ) = ϕ and arg(Sρr − Sσr ) = ϕ − π stay strictly
outside [−δ0 /2, δ0 /2], and all non-paired rays stay strictly inside (−δ0 /2, δ0 /2) ∪ (π − δ0 /2, π +
δ0 /2). By Lemma 3.3, S(x(ε, ϕ), y(ε, ϕ); −δ0 /2, δ0 /2) is constant on [δ0 , π − δ0 ].
Combining (a), (b), and (c) yields S+ (x− , y− ; k) = S+ (x+ , y+ ; k).
16


5.2

Step 2: Adjacent wall-crossing intertwining law

Proposition 5.2 (Adjacent wall-crossing). For every 1 ≤ i ≤ N − 1, the constant matrix S(N ) (k)
of Proposition 5.1 satisfies
Pi S(N ) (k) Pi = Ei+1,i (s) S(N ) (k) Ei (s)−1 ,
equivalently

(5.1)

S(N ) (k) Pi Ei (s) = Ei (s)Pi S(N ) (k).


Proof. Fix 1 ≤ i ≤ N − 1. Choose a point (x∗ , y ∗ ) ∈ CN × CN on the boundary wall x∗i = x∗i+1
∗ strict) such that
(with all other inequalities x∗1 < · · · < x∗i = x∗i+1 < · · · < x∗N and y1∗ < · · · < yN
the N !/2 pair midpoints
S̄{σ,σsi } :=

X

∗
∗
∗
x∗j yσ(j)
+ x∗i yσ(i)
+ yσ(i+1)


j ∈{i,i+1}
/

are pairwise distinct. Such points exist because for any two distinct unordered pairs {σ, σsi } =
̸
{ρ, ρsi }, the linear form y 7→ S̄{σ,σsi } − S̄{ρ,ρsi } is nonzero (the distinct values x∗j for j ∈
/ {i, i + 1}
distinguish σ(j) from ρ(j), and the repeated value x∗i distinguishes the unordered pair {σ(i), σ(i+1)}
from {ρ(i), ρ(i + 1)}). Let 2d0 > 0 be the minimum gap between distinct pair midpoints.
For ε > 0 sufficiently small and ϕ ∈ [0, π], define x(ε, ϕ) by keeping xj (ε, ϕ) = x∗j for j ∈
/ {i, i+1}
and setting
ε
ε
xi (ε, ϕ) := x∗i − eiϕ ,
xi+1 (ε, ϕ) := x∗i + eiϕ .
2
2
Then x(ε, 0) ∈ CN , x(ε, π) = si x(ε, 0) ∈ si (CN ), and for every pair {σ, σsi } with σ(i) < σ(i + 1),
∗
∗
− yσ(i)
,
Sσ (x(ε, ϕ), y ∗ ) − Sσsi (x(ε, ϕ), y ∗ ) = εeiϕ yσ(i+1)


so its argument equals ϕ exactly (and the reverse difference has argument ϕ − π). Every non-paired
difference Sµ − Sν (ν ̸= µsi ) stays within O(ε) of a nonzero real number of modulus ≥ 2d0 .
Fix δ0 ∈ (0, π/4) and take ε > 0 small enough that all non-paired rays lie in (−δ0 /2, δ0 /2) ∪
(π − δ0 /2, π + δ0 /2) for all ϕ ∈ [0, π]. Define M(ϕ) := S(x(ε, ϕ), y ∗ ; −δ0 /2, δ0 /2).
• For ϕ ∈ [0, δ0 ], Lemma 3.3, Proposition 5.1, and the cocycle rule (3.6) give
S(N ) (k) = S+ (x(ε, 0), y ∗ ; k) = S x(ε, δ0 ), y ∗ ; − δ20 , 3δ20 = M(δ0 ) S x(ε, δ0 ), y ∗ ; δ20 , 3δ20 .


By Remark 4.2(a), the second factor equals Ei (s) identically for all sufficiently small ε > 0.
Thus M(δ0 ) = S(N ) (k) Ei (s)−1 .
• For ϕ ∈ [π − δ0 , π], symmetrically,
S+ (si x(ε, 0), y ∗ ; k) = S x(ε, π − δ0 ), y ∗ ; − 3δ20 , δ20 = S x(ε, π − δ0 ), y ∗ ; − 3δ20 , − δ20 M(π − δ0 ).


At ϕ = π − δ0 , the only singular ray in (−3δ0 /2, −δ0 /2) is θ = −δ0 , which carries the reversed
∗
∗ ) for σ(i) < σ(i + 1). By Remark 4.2(a), this
pair differences Sσsi − Sσ = εe−iδ0 (yσ(i+1)
− yσ(i)
factor equals Ei+1,i (s) = Pi Ei (s)Pi identically.
• On ϕ ∈ [δ0 , π − δ0 ], neither ϕ nor ϕ − π lies in [−δ0 /2, δ0 /2], so Lemma 3.3 gives M(π − δ0 ) =
M(δ0 ).
Finally, swapping xi and xi+1 leaves T invariant and permutes Sσ (si x, y ∗ ) = Sσsi (x, y ∗ ), so the
ODE (1.1) is conjugated by Pi and therefore S+ (si x(ε, 0), y ∗ ; k) = Pi S(N ) (k)Pi . Combining
these identities gives Pi S(N ) (k)Pi = Ei+1,i (s) S(N ) (k) Ei (s)−1 . Substituting Ei+1,i (s) = Pi Ei (s)Pi ,
multiplying on the left by Pi , and multiplying on the right by Ei (s) yields S(N ) (k) (Pi Ei (s)) =
(Ei (s)Pi ) S(N ) (k).

17


5.3

Step 3: Intertwining uniqueness and proofs of the main theorems

Proof of Theorem 1.1(ii). Set X := S(N ) (k) Pw0 ∈ End(C[SN ]).
Lemma 2.2(iv), for every 1 ≤ i ≤ N − 1,

By Proposition 5.2 and

X TeN −i = S(N ) (k) Pw0 Pw0 Pi Ei (s)Pw0 = S(N ) (k) Pi Ei (s) Pw0 = Tei S(N ) (k)Pw0 = Tei X.


We claim that Xeu = Tew0 eu for all u ∈ SN , proved by induction on ℓ(u):
• Base case ℓ(u) = 0 (u = id). By Lemma 2.1(ii), w0 is the unique global minimum of Sσ (x, y)
b (w0 ) (ζ) has no poles on the positive real
on CN × CN : Sw0 < Sρ for every ρ ̸= w0 . Thus H
(w
)
(w
)
0
0
ray R+ , so Yb0+ = Yb0− and hence Xeid = S(N ) (k)ew0 = ew0 . On the other hand, applying
any reduced word Tew0 = Tei1 · · · TeiM to eid strictly increases the length by 1 at every step, so
by (2.2), Tew0 eid = ew0 = Xeid .
• Inductive step. If ℓ(u) ≥ 1, choose 1 ≤ j ≤ N − 1 such that u′ := usj satisfies ℓ(u′ ) = ℓ(u) − 1.
Then u′ (j) < u′ (j + 1), so Tej eu′ = eu by (2.2). Using the intertwining relation with i = N − j,
the induction hypothesis, and TeN −j Tew0 = Tew0 Tej , we obtain
Xeu = X Tej eu′ = TeN −j Xeu′ = TeN −j Tew0 eu′ = Tew0 Tej eu′ = Tew0 eu .
e (N ) (q) by
Therefore X = Tew0 , and multiplying on the right by Pw0 gives S(N ) (k) = Tew0 Pw−1
=R
0
Theorem 1.1(i).
Finally, relate S+ (x, y; k) to the lateral Stokes constants of [23] for all k ∈ C. By Lemma 3.5,
+
S (x, y; k) = I + S+ (k) and (S+ (x, y; k))−1 = I − SR+ ,− (k). Therefore, along the upper lateral
e (N ) (q)ρ,σ for all ρ =
continuation γ+ on R+ , S+
̸ σ with Sρ < Sσ . Along the lower lateral
ρ,σ (k) = R
+
−1
e (N ) (q −1 ), so for all ρ ̸= σ with Sρ < Sσ ,
continuation γ− on R+ , Theorem 1.1(iii) gives (S ) = R
+ ,−
e (N ) (q −1 )ρ,σ = −(−1)ℓ(ρ)−ℓ(σ) R
e (N ) (q)ρ,σ = (−1)ℓ(ρ)−ℓ(σ)−1 R
e (N ) (q)ρ,σ ,
SR
ρ,σ (k) = −R

e (N ) (q)ρ,σ ∈ Z[s] (since k 7→ −k maps q 7→ q −1 and s 7→ −s). This derivation is
by the parity of R
directly holomorphic in k and holds for all k ∈ C. For the negative real ray R− (θ0 = π in Lemma 3.4),
substituting x 7→ −x replaces Sσ 7→ −Sσ (sending R− to R+ ), conjugates the basis by Pw0 , and
maps γ− on R− (the ray θ = π + δ, i.e., passing below R− ) to γ+ on R+ (θ = +δ) after ζ 7→ −ζ.
e (N ) (q)Pw = R
e (N ) (q)T , so S− (k) = R
e (N ) (q)T = q −(ℓ(σ)−ℓ(ρ))/2 Rρ,σ (q).
By Theorem 1.1(iii), Pw0 R
ρ,σ
ρ,σ
0
Similarly, applying the γ− -on-R+ parity law under x 7→ −x maps γ+ on R− (θ = π − δ) to γ− on
R− ,+
e (N ) (q)T for all k ∈ C.
R+ , giving Sρ,σ
(k) = (−1)ℓ(σ)−ℓ(ρ)−1 R
ρ,σ

Proof of Corollary 1.2. Given arbitrary generic real x, y ∈ RN , choose w1 , w2 ∈ SN such that
x′ = w1 x ∈ CN and y ′ = w2 y ∈ CN (under the left action (wu)i := uw−1 (i) ). Since Sσ (x, y) =
Sw2 σw−1 (x′ , y ′ ) and the transposition adjacency matrix T is bi-invariant under SN , relabeling
1

permutations by σ 7→ w2 σw1−1 reduces the Okubo system to (x′ , y ′ ) ∈ CN × CN .
(σ)
(σ)
Consider the positive real ray R+ for a fixed σ ∈ SN , and list all poles 0 < Aρ1 < Aρ2 < · · · <
(σ)
e (N ) (q)ρ ,σ = q −(ℓ(ρ1 )−ℓ(σ))/2 Rσ,ρ (q).
Aρr on R+ . By Theorem 1.1(ii), the Stokes constant at ρ1 is R
1
1
b (σ) (ζ) is holomorphic
If σ ̸< ρ1 in the strong Bruhat order, then Rσ,ρ1 (q) = 0, so cρ1 ,σ (k) = 0 and H
(σ)
at ζ = Aρ1 (making γ+ and γ− coincide past ρ1 ). Proceeding by induction, let m ≥ 1 be the
b (σ) continues
smallest index such that σ < ρm ; every pole ρ1 , . . . , ρm−1 is strictly removable and H
(σ)
holomorphically along the real segment [0, Aρm ).
If no such m exists, then in particular no transposition στ lies on R+ (by Lemma 2.1(i),
b (σ) has no singularities on R+ . Otherwise, we must have
Sστ < Sσ ⇐⇒ σ < στ ), and H
ℓ(ρm ) = ℓ(σ) + 1: if ℓ(ρm ) − ℓ(σ) ≥ 2, then Lemma 2.1(iii) produces µ with σ < µ < ρm and
(σ)
(σ)
0 < Aµ < Aρm , contradicting minimality of m. Thus ρm = στ for a unique transposition τ ∈ T ,
and by Lemma 2.1(i) it is the nearest transposition pole on R+ . Its exact Stokes constant is
Sστ,σ (k) = q −1/2 Rσ,στ (q) = q −1/2 (q − 1) = q 1/2 − q −1/2 = 2i sin(πk),
18


which is nonzero for all k ∈ C \ Z and independent of N , x, y, and σ. The negative real ray R−
e (N ) (q)T ).
follows identically by replacing x 7→ −x (or from R
Finally, for the large-order expansion [23, Eq. (3.4)], suppose the minimum modulus A∗ :=
(σ)
minτ ∈T |Aστ | is attained at a unique transposition τ∗ ∈ T (say on R+ ; the case R− is identical). Let
Anext > A∗ be the modulus of the next pole on R+ (removable or non-removable; +∞ if none exists),
and let B > A∗ be the modulus of the nearest transposition pole on R− (+∞ if none exists). By
Corollary 1.2(i) applied to R− , every pole on R− of modulus strictly smaller than B is holomorphic,
b (σ) has no singularities in the slit disk {|ζ| < min(Anext , B)} \ [A∗ , min(Anext , B)). Choose
so H
δ > 0 strictly smaller than min(Anext , B) − A∗ (and smaller than the distance from 0 to the nearest
1 H b (σ)
b (στ∗ ) ). Deforming the Cauchy circle around ζ = 0 for h(σ)
pole of H
(ζ)ζ −n−1 dζ
n /n! = 2πi H
to the circle |ζ| = A∗ + δ indented by a truncated Hankel loop around the segment [A∗ , A∗ + δ]
b (στ∗ ) (ζ − A∗ ) exactly, with H
b (στ∗ ) (u) holomorphic on |u| ≤ δ and
(on which the jump equals Sk H
(στ
)
b
∗
satisfying H
(u) = eστ∗ + O(u)) yields
(σ)

hn
Sk
=
n!
2πi
as n → ∞, since

Z A∗ +δ b (στ∗ )

H

A∗

(ζ − A∗ )

ζ n+1

dζ + O (A∗ + δ)−n =


Sk
eστ∗
+ O(n−2 )
n
2πi A∗
n


R A∗ +δ −n−1
R
dζ = (nAn∗ )−1 − n−1 (A∗ + δ)−n and AA∗∗ +δ (ζ − A∗ )ζ −n−1 dζ =
ζ
A∗

(σ)
S (n−1)!
−1

k
eστ∗ + O(n ) , matching [23, Eq. (3.4)];
O(n−2 A∗−n ). Multiplying by n! gives hn = 2πi
An
∗
when R+ and R− attain the same minimum modulus, Cauchy’s deformation sums both truncated
Hankel loops.

Proof of Corollary 1.3. Part (i) follows from s = 0 at k = p ∈ Z and (1.5). For part (ii), write
e (N ) =
Ea,b (s) = I + sea,b where (ea,b )ρ,σ = 1σ(a)<σ(b), ρ=στab . Expanding (1.5) in s yields R
P
2
2
r
I + s a<b ea,b + s (· · · ) = I + s Tlower + O(s ), where every term of order s (r ≥ 2) is a product of r
distinct transposition factors eaj bj . In particular, every non-adjacent off-diagonal entry is divisible by
e (N ) |s=0 = Tlower by ∂k s|k=p = (−1)p 2πi yields ∂k R
e (N ) |k=p = (−1)p 2πi Tlower .
s2 , and multiplying ∂s R
(3)
e
e (4) are computed deterFor part (iii), all explicit Z[s] polynomials and factorizations of R
and R
ministically from the exact matrix products by the zero-float verifier (src/verify_zero_float.py);
the S3 identities are additionally kernel-checked from the constructed 6 × 6 matrices in Lean 4.36.0
(SymmetricS3.lean), while StokesS4.lean checks standalone Z[s] factorization and trace arithmetic identities on the certified polynomial coefficients.

6

Explicit Polynomial Dictionaries and Numerical Verification

6.1

Exact S3 lateral Stokes matrix and recovery of Morikawa’s formula

For N = 3, ordering S3 as (0, 1, 2), (0, 2, 1), (1, 0, 2), (1, 2, 0), (2, 0, 1), (2, 1, 0) (in 0-indexed notation,
where Ea,b (s) acts on indices 0 ≤ a < b ≤ 2), the exact normalized Kazhdan-Lusztig R-matrix
e (3) (q) = E1,2 (s)E0,2 (s)E0,1 (s) = E0,1 (s)E0,2 (s)E1,2 (s) over Z[s] is
R
1
0 0
 s
1 0

 s
0 1
e (3) (q) = 
R
 2
 s
s s
 2
 s
s s
3
s + s s2 s2


0
0
0
1
0
s

0
0
0
0
1
s

0
0

0

.
0

0
1


(6.1)

The first column (s, s, s2 , s2 , s3 + s) reproduces Morikawa’s exact hypergeometric formula [23,
Eq. (3.5)] for x = (0, 2, 3), y = (0, 3, 4), σ = id. Note also that the 1-indexed (5, 4)- and (4, 5)-entries
between the Bruhat-incomparable 3-cycles (1, 2, 0) and (2, 0, 1) vanish identically, explaining why no
Stokes jump occurs when y3 crosses 9/2 where S(1,2,0) = S(2,0,1) . The exact Chebyshev content-sum
e (N ) R
e (N )T ) ∈ Z[s] for N = 2, 3, 4 are given in Table 1.
traces Tr(R
19


λ 2 c(λ) ∈ Z[s] (q + q −1 =
e (N ) R
e (N )T ) =
Table 1: Exact Chebyshev content-sum traces Tr(R
λ⊢N (f ) q
2
s + 2), verified exactly over Z[s] for N = 2, 3, 4 (the N = 5 content-sum trace is checked numerically
at k = 0.31 in Layer 3).

P

6.2

N

Exact trace polynomial in Z[s]

2
3
4

s2 + 2
s6 + 6s4 + 9s2 + 6
s12 + 12s10 + 54s8 + 112s6 + 114s4 + 72s2 + 24

Complete S4 identity-column dictionary and S5 longest element

e (4) (q) over Z[s], certified by the
Table 2 lists all 23 off-diagonal entries of the σ = id column of R
1
exact zero-float verifier. Notice that the linear term s appears exclusively on the 6 transpositions
(cycle type [2]), in accordance with Corollary 1.3(ii), and that the exact cancellation locus separates
sharply by cycle type and Bruhat length.
e (4) (q)ρ,id ∈ Z[s] (0-indexed notation), grouped by Bruhat
Table 2: All 23 off-diagonal entries R
length ℓ(ρ), with cycle type and exact factorizations.
ρ

ℓ(ρ)

Cycle type

Exact polynomial in Z[s]

Factored form / notable zeros

[0, 1, 3, 2]
[0, 2, 1, 3]
[1, 0, 2, 3]

1
1
1

[2]
[2]
[2]

s
s
s

s
s
s

[0, 2, 3, 1]
[0, 3, 1, 2]
[1, 0, 3, 2]
[1, 2, 0, 3]
[2, 0, 1, 3]

2
2
2
2
2

[3]
[3]
[2, 2]
[3]
[3]

s2
s2
s2
s2
s2

s2
s2
s2
s2
s2

[0, 3, 2, 1]
[2, 1, 0, 3]
[1, 2, 3, 0]
[1, 3, 0, 2]
[2, 0, 3, 1]
[3, 0, 1, 2]

3
3
3
3
3
3

[2]
[2]
[4]
[4]
[4]
[4]

s3 + s
s3 + s
s3
s3
s3
s3

s(s2 + 1); k ∈ {1/6, 5/6}
s(s2 + 1); k ∈ {1/6, 5/6}
s3
s3
s3
s3

[1, 3, 2, 0]
[2, 1, 3, 0]
[2, 3, 0, 1]
[3, 0, 2, 1]
[3, 1, 0, 2]

4
4
4
4
4

[3]
[3]
[2, 2]
[3]
[3]

s4 + s2
s4 + s2
s4 + s2
s4 + s2
s4 + s2

s2 (s2 + 1); k ∈ {1/6, 5/6}
s2 (s2 + 1); k ∈ {1/6, 5/6}
s2 (s2 + 1); k ∈ {1/6, 5/6}
s2 (s2 + 1); k ∈ {1/6, 5/6}
s2 (s2 + 1); k ∈ {1/6, 5/6}

[2, 3, 1, 0]
[3, 2, 0, 1]
[3, 1, 2, 0]

5
5
5

[4]
[4]
[2]

s5 + 2s3
s5 + 2s3
s5 + 2s3 + s

s3 (s2 + 2); k ∈ {1/4, 3/4}
s3 (s2 + 2); k ∈ {1/4, 3/4}
s(s2 + 1)2 ; double zero at k ∈ {1/6, 5/6}

[3, 2, 1, 0]

6

[2, 2]

s6 + 3s4 + s2

s2 (s4 + 3s2 + 1); k ∈ {1/10, 3/10, 7/10, 9/10}

e (4) (q)w ,id = s2 (s4 + 3s2 + 1) follow from substituting t = −s2 =
The golden-ratio zeros of R
0
√
√
2
2
4 sin (πk): the roots of t − 3t + 1 = 0 are t = 3±2 5 = ϕ±2 , where ϕ = 1+2 5 . Thus 2 sin(πk) = ϕ
gives k ∈ {3/10, 7/10} + Z, and 2 sin(πk) = ϕ−1 gives k ∈ {1/10, 9/10} + Z. For N = 5, the
longest-element entry is
e (5) (q)w ,id = s10 + 6s8 + 10s6 + 5s4 + s2 = s2 (s4 + 3s2 + 1)2 − s2 (s2 + 1) ,
R
0


which does not vanish at k ∈ {1/6, 5/6} (evaluating to −1 at s2 = −1).
20


6.3

Direct numerical verification of the Borel-Okubo system

Independently of the exact algebraic proofs, our test suite (tests/test_suite.py) integrates the
Okubo ODE (3.3) in IEEE double precision (complex128) along lateral contours via adaptive
(σ)
Taylor continuation coupled to exact local Frobenius basis extraction at each target pole ζ = Aρ
(reliable for modest |k| as tested below; larger |k| incurs double-precision conditioning loss and
benefits from multiprecision arithmetic), verifying:
• 50-digit mpmath agreement of −k 2 F1 (k, −k; 1; 1) = − sin(πk)/π and s = q 1/2 − q −1/2 =
q −1/2 (q − 1) at k ∈ {1/2, 1/3, 1/4, 7/10, 3/2, 0.31 + 0.17i};
• agreement to < 10−12 on all 15 strictly positive-ray entries (Sρ < Sσ ) of S3 at k ∈
{1/2, 0.31, 0.7, 1.31, 0.31 + 0.17i} along γ+ on R+ , all 15 strictly positive-ray entries with
e (3) (q)ρ,σ along γ− on R+ at k ∈ {0.31, 0.31+0.17i}, all 15 strictly negative-ray
(−1)ℓ(ρ)−ℓ(σ)−1 R
e (3) (q)T along γ− on R− , and all 15 strictly negative-ray entries with
entries (Sρ > Sσ ) with R
ℓ(σ)−ℓ(ρ)−1
(3)
T
e (q)
R
(−1)
ρ,σ along γ+ on R− (the 6 diagonal entries are 1 and the 15 opposite-sign
entries are 0 by Lemma 3.5);
• exactness (< 10−13 ) on the Dunkl locus for T = 1 and verified linear O(ε) convergence rates
(both error ratios asserted within (4.5, 5.5) under a 5× shrink of ε) for both non-Dunkl T = 1
and non-Dunkl T = 0 isolated-pair perturbations in Lemma 4.1;
• agreement to < 10−11 on four random generic points in C4 × C4 at complex k = 0.31 + 0.17i
across representative columns of lengths 0, 1, 2, 3;
• exact vanishing (< 10−13 ) at Morikawa’s N = 3 nearest 3-cycle pole and at a sample N = 4
Bruhat-incomparable double-transposition pole ((2, 1, 0, 3) → (1, 2, 3, 0)) at k = 0.37 + 0.21i;
e (N ) (q)R
e (N ) (q)T and e2πikT for N = 2, 3, 4, and
• eigenvalue agreement (< 10−11 ) between R
−10
trace agreement (< 10 ) with the S5 partition content-sum formula q 10 + 16q 5 + 25q 2 +
36 + 25q −2 + 16q −5 + q −10 ;

• 45-digit mpmath verification of all rational-coupling zeros in Table 2.

A

Verification Architecture and Lean 4 Scope

All results are supported by four independent verification layers bundled in this repository:
Layer 1. Exact zero-float integer/polynomial verifier (src/verify_zero_float.py). Audited
via AST inspection as AST = (0, 0, 0) (zero float/complex literals, zero float()/complex()
calls, zero assert statements; only standard-library exact modules imported). Runs identically
under standard Python and python3 -O, reproducing certs/certificates.json (15,119
bytes, SHA-256 prefix c23dbadef0abd91b) byte for byte. Checks: exact rational zerocurvature identities for both x- and y-connections and their mixed commutators [∇xi , ∇yj ] = 0
(at a representative rational point in ΩN for each N = 2, 3, 4; the closed-form equality
∂xi Cj = ∂xj Ci is verified symbolically in Proposition 3.1(ii)); exact Z[s] Hecke relations,
e w = R
e T, R
eR
e T = Te2 ,
reflection-order factorizations, intertwining, wall-crossing, Pw0 RP
w0
0
e
e
R(s)
R(−s)
= I, entry-by-entry Kazhdan-Lusztig R-polynomial equality, and Chebyshev
traces for N = 2, 3, 4 (2!2 + 3!2 + 4!2 = 616 entries); Bruhat-action monotonicity (at a
representative integer point in CN × CN for each N = 2, 3, 4, 5); exact non-transposition wall
geometry (rank ≥ 2 over Q, vertex-disjointness of all shared walls, distinct midpoints) for all
87 incomparable walls of S4 and all 3,279 incomparable walls of S5 (including the 200 shared
disjoint walls); and 10 representative columns (1,200 entries) of S5 over Z[s].

21


Layer 2. Pure-Init Lean 4.36.0 formalization (lean/HCIZStokes/). Zero Mathlib dependencies,
autoImplicit = false, warningAsError = true, compiled with warnings promoted to
errors via the wfail flag of lake build, audited by AuditAxioms.lean (all 53/53 theorems
strictly within {propext, Quot.sound}: 15 use both, 34 use propext only, and 4 use no
axioms; zero sorry, zero Classical.choice, zero Lean.ofReduceBool), and independently
replayed in fresh mode by leanchecker on HCIZStokes. Exact scope: HeckeAlgebra.lean
(20 theorems) formalizes the integer-valued universal algebraic lemmas (14 theorems: exact
action-swap difference, Bruhat-step and transitive-closure strict monotonicity over Int/Nat,
transposition non-collision, Bruhat-chain separation, cleared-denominator zero-curvature and
formal O(t0 ) identities, scalar 3-term numerator identity (a−b)+(b−c)+(c−a) = 0, conditional
abstract intertwining uniqueness induction, and w0 index-reversal lemmas) plus the complete
kernel-checked 2 × 2 S2 matrix identities (6 theorems, where the N = 2 wall-crossing relation
reduces to X = XEE −1 ). SymmetricS3.lean (17 theorems) constructs the full 6 × 6 S3
matrices over Z[s] and kernel-checks all 36 entries against the Kazhdan-Lusztig R-polynomials,
Hecke relations, factorizations, wall-crossing, symmetry, inversion, monodromy, Chebyshev
trace, Cheshire-cat linear term, and Morikawa’s column. StokesS4.lean (16 theorems)
checks standalone Z[s] factorization, substitution, and Chebyshev-recurrence arithmetic
side-identities for the certified S3 , S4 , S5 polynomial coefficients (it does not construct the
24 × 24 or 120 × 120 matrices in Lean). General-N Theorem 1.1(i) and all analytic arguments
(Proposition 3.1 differential calculus, Lemma 3.3 citing [1], Lemmas 3.4 and 3.5 contour
deformations, and Lemma 4.1 majorant-series perturbation) are proved in the paper text and
cross-checked numerically in Layer 3, not formalized in Lean.
Layer 3. Independent numerical test suite (tests/test_suite.py). Executed with pytest
-v -W error -p no:cacheprovider (9/9 passed), combining 50- to 60-digit mpmath checks
of the closed-form Gauss identity and exact polynomial zeros with IEEE double-precision
(complex128) adaptive Taylor-Frobenius continuation of the Okubo ODE (including nonDunkl T = 0 and T = 1 linear O(ε) rate checks and all four lateral continuation laws along
R+ and R− ).
Layer 4. Deterministic manuscript and integrity audit. A4 PDF compiled with zero LaTeX
warnings and zero overfull/underfull boxes (inline thebibliography), byte-identical across
repeated builds, free of em/en/double dashes and internal metadata leaks, with full SHA-256
manifest in SHA256SUMS.

References
[1] W. Balser, Formal Power Series and Linear Systems of Meromorphic Ordinary Differential
Equations, Universitext, Springer-Verlag, New York, 2000.
[2] W. Balser, W. B. Jurkat, and D. A. Lutz, Birkhoff invariants and Stokes’ multipliers for
meromorphic linear differential equations, J. Math. Anal. Appl. 71 (1979), 48-94.
[3] A. Björner and F. Brenti, Combinatorics of Coxeter Groups, Graduate Texts in Math., vol. 231,
Springer, New York, 2005.
[4] P. Boalch, G-bundles, isomonodromy, and quantum Weyl groups, Int. Math. Res. Not. 2002
(2002), no. 22, 1129-1166.
[5] M. Broué, G. Malle, and R. Rouquier, Complex reflection groups, braid groups, Hecke algebras,
J. Reine Angew. Math. 500 (1998), 127-190.
[6] I. Cherednik, Monodromy representations for generalized Knizhnik-Zamolodchikov equations
and Hecke algebras, Publ. Res. Inst. Math. Sci. 27 (1991), no. 5, 711-726.
22


[7] I. Cherednik, Double Affine Hecke Algebras, London Math. Soc. Lecture Note Ser., vol. 319,
Cambridge Univ. Press, 2005.
[8] G. Cotti, B. Dubrovin, and D. Guzzetti, Isomonodromy deformations at an irregular singularity
with coalescing eigenvalues, Duke Math. J. 168 (2019), no. 6, 967-1108.
[9] B. Dubrovin, Geometry of 2D topological field theories, in Integrable Systems and Quantum
Groups, Lecture Notes in Math., vol. 1620, Springer, Berlin, 1996, pp. 120-348.
[10] M. F. E. de Jeu, The Dunkl transform, Invent. Math. 113 (1993), no. 1, 147-162.
[11] M. Rösler and M. F. E. de Jeu, Asymptotic analysis for the Dunkl kernel, J. Approx. Theory
119 (2002), no. 1, 110-126.
[12] V. V. Deodhar, On some geometric aspects of Bruhat orderings. I. A finer decomposition of
Bruhat cells, Invent. Math. 79 (1985), no. 3, 499-511.
[13] R. Dipper and G. James, Representations of Hecke algebras of general linear groups, Proc.
London Math. Soc. (3) 52 (1986), no. 1, 20-52.
[14] C. F. Dunkl, Differential-difference operators associated to reflection groups, Trans. Am. Math.
Soc. 311 (1989), no. 1, 167-183.
[15] C. F. Dunkl, Integral kernels with reflection group invariance, Can. J. Math. 43 (1991),
1213-1227.
[16] M. J. Dyer, Hecke algebras and shellings of Bruhat intervals, Compos. Math. 89 (1993), no. 1,
91-115.
[17] V. Ginzburg, N. Guay, E. Opdam, and R. Rouquier, On the category O for rational Cherednik
algebras, Invent. Math. 154 (2003), no. 3, 617-651.
[18] Harish-Chandra, Differential operators on a semisimple Lie algebra, Am. J. Math. 79 (1957),
no. 1, 87-120.
[19] C. Itzykson and J.-B. Zuber, The planar approximation. II, J. Math. Phys. 21 (1980), 411-421.
[20] M. Jimbo, T. Miwa, and K. Ueno, Monodromy preserving deformation of linear ordinary
differential equations with rational coefficients. I, Physica D 2 (1981), 306-352.
[21] D. Kazhdan and G. Lusztig, Representations of Coxeter groups and Hecke algebras, Invent.
Math. 53 (1979), 165-184.
[22] J. J. Millson and V. Toledano Laredo, Casimir operators and monodromy representations of
generalised braid groups, Transform. Groups 10 (2005), 217-254.
[23] O. Morikawa, Resurgence of Itzykson-Zuber integrals beyond the unitary group: Stokes constants
from Dunkl kernels, arXiv:2612.20536v1 (2026).
[24] E. M. Opdam, Dunkl operators, Bessel functions and the discriminant of a finite Coxeter
group, Compos. Math. 85 (1993), no. 3, 333-373.
[25] M. Rösler, Positivity of Dunkl’s intertwining operator, Duke Math. J. 98 (1999), 445-463.
[26] M. Rösler, Dunkl operators: theory and applications, Lect. Notes Math. 1817 (2003), 93-135.
[27] V. Toledano Laredo, A Kohno-Drinfeld theorem for quantum Weyl groups, Duke Math. J. 112
(2002), no. 3, 421-451.
[28] X. Xu, Stokes phenomenon and Yang-Baxter equations, Commun. Math. Phys. 377 (2020),
no. 1, 149-159.
23

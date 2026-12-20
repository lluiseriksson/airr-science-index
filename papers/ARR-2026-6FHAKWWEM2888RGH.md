# Newton Polygons, Exact p-Adic Trace Towers, and Multiplicities of Real and Complex Seidel Matrices

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6FHAKWWEM2888RGH/](https://airr.science/papers/ARR-2026-6FHAKWWEM2888RGH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6FHAKWWEM2888RGH/ARR-2026-6FHAKWWEM2888RGH-v1.pdf](https://airr.science/papers/ARR-2026-6FHAKWWEM2888RGH/ARR-2026-6FHAKWWEM2888RGH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6FHAKWWEM2888RGH` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer and information sciences
- **Keywords:** Seidel matrix, Newton polygon, p-adic trace congruence, equiangular lines, complex Seidel matrix, Eisenstein integers, Gaussian integers, Arnold-Zarelua congruence, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266fhakwwem2888rgh.v1](https://n2t.net/ark:/77985/a1arr20266fhakwwem2888rgh.v1)

## How to Cite

> Lluis Eriksson (2026). Newton Polygons, Exact p-Adic Trace Towers, and Multiplicities of Real and Complex Seidel Matrices. AIRR.SCIENCE, ARR-2026-6FHAKWWEM2888RGH (v1). https://airr.science/papers/ARR-2026-6FHAKWWEM2888RGH/

```bibtex
@article{arr_2026_6fhakwwem2888rgh,
  author  = {Lluis Eriksson},
  title   = {{Newton Polygons, Exact p-Adic Trace Towers, and Multiplicities of Real and Complex Seidel Matrices}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6FHAKWWEM2888RGH (v1)},
  url     = {https://airr.science/papers/ARR-2026-6FHAKWWEM2888RGH/},
}
```

## Abstract

Let A in C^{N x N} be a Hermitian shifted Seidel matrix with diagonal +1 and off-diagonal entries in a finite group of roots of unity mu_q, encoding real (mu_2 = {+-1}) or complex (mu_4 = {+-1, +-i}, mu_p = <zeta_p>) equiangular line systems via G = mu I_N - A >= 0. Using the exact Sherman-Morrison-Woodbury factorization det(I_N - zA) = det(I_N + pi z B)(1 - z 1^T(I_N + pi z B)^{-1} 1) over Z[zeta_q], we establish a unified p-adic arithmetic theory governing characteristic polynomials, eigenvalue multiplicities, and power-sum moments Tr(A^k) - N^k of real and complex Seidel matrices. First (Theorem 2.3), we establish a sharp dichotomy between mod-pi symmetry (mu_2, mu_4) and mod-pi antisymmetry (mu_p, odd prime p >= 3): a palindromic walk-reversal involution gives uniform Newton slope 1 (mu_2) and 1/2 (mu_4) for even N and a unique 2-adic unit root lambda_0 (with lambda_0 = N + 4*delta, delta == |E| mod 2 in the real case) for odd N, whereas antisymmetry for odd p >= 3 breaks pi-divisibility at walk length 2, yielding v_{pi_+}(e_j(A)) >= ceil((j-1)/2) for all N, j >= 1; when p | N, every root has v_{pi_+}(lambda) >= 1/3 and total valuation defect below 1/2 is at most 1/2 (sharp via x^3 - 3x^2 + 3). Second (Theorem 3.1), these Newton polygons refine N_alpha(d) <= d + 1 down to multiplicity ell = 1, proving N_{1/(mu-1)}(d) <= d for all d >= 1 when u_2^{(1)}(Q_mu) >= 2 (e.g. mu = 2 + sqrt(2)) and proving N_{1/(2k)}(d) <= d for all d != 2k mod 4 (75% of dimensions) via det((2k+1)I_N - A) == 2 mod 4 when N == 2k + 3 mod 4. Third (Theorem 4.1), we determine the exact universal divisor of Tr(A^k) - N^k over all real shifted Seidel matrices for every k >= 3: g_odd(k) = 2^{2+v_2(k)} Lambda_odd(k) and g_even(k) = 2^{k + 2*1_{k=2^a}} Lambda_odd(k), with all-k sharpness via A_{3,K_2}, M_t = P_{2t+1} disjoint union P_{2t-1} (N = 4t) plus A_{4,K_3}, and C_m disjoint union C_L, together with two infinite switching-invariant locked-parity laws. Fourth (Theorem 5.1), we prove complex p-adic trace towers over Z[omega] (v_3 >= 1 + v_3(k) for 3 nmid N, sharp for all k >= 3 via x^3 - 4x^2 + 6; v_3 >= floor(k/3) + 1 for 3 | N, sharp for 3 <= k <= 60) and Z[i] (even N: v_2 >= floor(k/2) + 1 + 1_{k=2^a}; odd N: crossover at k = 4). Finally (Theorem 6.2), applying our 2-adic Newton lattice to quartic (r = 4) remainders kills the unique mod-24 survivor f(x) = (x-3)^2(x^2+2x-9) for alpha = 1/sqrt(5) at d = 6, N_0 = 8, proving N_{1/sqrt(5)}(6) <= 7 and N_{alpha(D_7,1)}(14) <= 18. Verified by 36 choice-free Mathlib-free Lean 4.36.0 theorems and an AST-audited zero-float verifier (14,670 exact assertions, 6/6 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-6FHAKWWEM2888RGH v1 [Mathematics] 13 Dec 2026

Newton Polygons, Exact p-Adic Trace Towers, and
Multiplicities
of Real and Complex Seidel Matrices
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026

Abstract
Let A ∈ CN ×N be a Hermitian shifted Seidel matrix with diagonal +1 and off-diagonal
entries in a finite group of roots of unity µq , encoding real (µ2 = {±1}) or complex (µ4 =
{±1, ±i}, µp = ⟨ζp ⟩) equiangular line systems via G = µIN − A ⪰ 0. Using the exact Sherman–
Morrison–Woodbury factorization det(IN − zA) = det(IN + πzB) 1 − z 1T (IN + πzB)−1 1
over the cyclotomic ring Z[ζq ], we establish a unified p-adic arithmetic theory governing the
characteristic polynomials, eigenvalue multiplicities, and power-sum moments Tr(Ak ) − N k of
real and complex Seidel matrices.
First (Theorem 2.3), we reveal a sharp dichotomy between mod-π symmetry (µ2 , µ4 ) and
mod-π antisymmetry (µp , p ≥ 3 odd prime). For µ2 (π = 2) and µ4 (π = 1 − i), a palindromic
walk-reversal involution proves π | 1T B r 1 for all r ≥ 1, yielding exact lower Newton polygons
with uniform slope 1 (µ2 ) and 1/2 (µ4 ) for even N , and a unique 2-adic unit root λ0 (λ0 ≡ N
(mod 4) in the real case) plus N − 1 non-units for odd N . In contrast, for every odd prime
p ≥ 3 (π = 1 − ζp , π+ = ππ̄ ∈ Z[ζp ]+ ), antisymmetry B T ≡ −B (mod π) breaks π-divisibility
at walk length r = 2, yielding vπ+ (ej (A)) ≥ ⌈(j − 1)/2⌉ for all N and j ≥ 1; when p | N , every
root
P satisfies 1vπ+ (λ) ≥ 1/3 1and the total valuation defect below 1/2 obeys the sharp bound
vπ (λ)<1/2 ( 2 − vπ+ (λ)) ≤ 2 (so at most three roots can attain the minimum slope 1/3, sharp
+

for Eisenstein matrices via x3 − 3x2 + 3, while all remaining roots have slope strictly > 1/3).
Second (Theorem 3.1), these Newton polygons strictly refine the elementary codimension-1
bound Nα (d) ≤ d + 1 (from ker(µI − A) ∩ 1⊥ ) down to multiplicity ℓ = 1: if a totally
real
√
algebraic integer µ > 2 has u2 (Qµ ) ≥ 2 roots in Q2 of valuation < 1 (e.g. µ = 2 + 2, which
passes the classical mod-2 test), then N1/(µ−1) (d) ≤ d for every d ≥ 1; if u2 (Qµ ) = 1, then
N1/(µ−1) (d) ≤ d for all odd d and all even d with λ0 ̸≡ d + 1 (mod 4). In particular, for every
even reciprocal angle α = 1/(2k), det((2k + 1)IN − A) is odd for even N and ≡ 2 (mod 4) for
N ≡ 2k + 3 (mod 4), proving N1/(2k) (d) ≤ d for all d ̸≡ 2k (mod 4) (75% of all dimensions).
Analogous Cd rigidity bounds follow for µ4 and µ3 .
Third (Theorem 4.1), we determine the exact universal divisor godd (k) and geven (k) of
Tr(Ak ) − N k over all real shifted Seidel matrices for every k ≥ 3:
godd (k) = 22+v2 (k) Λodd (k),

geven (k) = 2k+2·1k∈{2a :a≥2} Λodd (k),

where Λodd (k) = p if k ∈ {pa , 2pa } for an odd prime p (a ≥ 1) and 1 otherwise. Sharpness is
proved for all k ≥ 3 by three explicit closed-form witness families: A3,K2 , the disjoint path pair
Mt = P2t+1 ⊔ P2t−1 (N = 4t) with A4,K3 , and the 2-regular cycle pair Cm ⊔ CL . Moreover, we
k

k

)−N
prove two infinite switching-invariant locked-parity laws: Tr(A
≡ |E(GM )| (mod 2) for all
22+v2 (k)
2a

2a

4

4

e4
≡ Tr(A64)−N = N2 e83 − 16
(mod 2) for all even N and all
odd N and all k ≥ 3, and Tr(A22a)−N
+2
a ≥ 2.
Fourth (Theorem 5.1), we establish the corresponding p-adic trace towers over Z[ω] and Z[i]:
v3 ≥ 1 + v3 (k) (3 ∤ N , sharp for all k ≥ 3 via x3 − 4x2 + 6) and v3 ≥ ⌊k/3⌋ + 1 (3 | N , sharp for
3 ≤ k ≤ 60) for Eisenstein matrices; and an exact crossover between lifting-the-exponent on λ0
and Newton slope 1/2 at k = 4 for odd-N Gaussian matrices. Finally (Theorem 6.2), combining

1


a self-contained second-moment framework with our 2-adic Newton lattice eliminates quartic
(r = 4) remainder candidates surviving both Cauchy–Schwarz and Rayleigh bounds—including
√
the unique mod-24 survivor f (x) = (x − 3)2 (x2 + 2x − 9) for the icosahedral angle α = 1/ 5 at
d = 6, N0 = 8, proving N1/√5 (6) ≤ 7 and Nα(D7 ,1) (14) ≤ 18. All core algebraic reductions are
mechanized in 36 choice-free, Mathlib-free Lean 4.36.0 theorems and certified by an AST-audited
zero-float verifier.

1

Introduction

A set of N equiangular lines in Rd (or Cd ) with common inner-product modulus α ∈ (0, 1) is
represented by unit vectors u1 , . . . , uN satisfying |⟨ui , uj ⟩| = α for all i ̸= j. Writing µ := 1+1/α > 2,
the rescaled Gram matrix takes the form
G = µIN − A ⪰ 0,

rank(G) ≤ d,

(1)

where A = IN + S is a Hermitian shifted Seidel matrix with diagonal entries Aii = 1 and offdiagonal entries |Aij | = 1 [14, 11, 13]. In the real case, A ∈ {−1, +1}N ×N is symmetric and writes
as A = JN − 2M , where M ∈ {0, 1}N ×N is the adjacency matrix of a simple graph GM = (V, E). In
the complex case, finite-phase configurations with off-diagonal entries in µ4 = {±1, ±i} (Gaussian
Seidel matrices) or µp = ⟨ζp ⟩ (p ≥ 3 prime, notably Eisenstein µ3 = {1, ω, ω 2 }) play a central role
in complex equiangular tight frames and complex Seidel theory [3, 7].
Whenever N > d, the positive-semidefinite rank constraint (1) forces µ = λmax (A) to be an
eigenvalue of A of multiplicity ℓ ≥ N −d ≥ 1. For real matrices, a classical theorem of Neumann [11]
states that if N > 2d, then 1/α must be an odd integer (equivalently µ ∈ 2Z). More generally,
because A = JN − 2M acts as −2M on the codimension-1 subspace 1⊥ , any eigenvalue µ of A
with multiplicity ℓ ≥ 2 admits a nonzero eigenvector in ker(µIN − A) ∩ 1⊥ , forcing −µ/2 to be
an eigenvalue of the integer matrix M and hence µ/2 ∈ Z (an algebraic integer); equivalently
µ−2
λ = 1−α
2α = 2 ∈ Z [4, 2, 10]. While Jiang, Tidor, Yao, Zhang, and Zhao [10] determined the
asymptotic limit of Nα (d) as d → ∞ in terms of the spectral radius order of λ, finite-dimensional
bounds on N (d) and Nα (d)Pdepend critically on p-adic congruences for the characteristic polynomial
j
N −j , as demonstrated by Greaves, Koolen, Munemasa,
χA (x) = det(xIN − A) = N
j=0 (−1) ej (A)x
and Szöllősi [5], Greaves and Yatsyna [9], Greaves, Syatriadi, and Yatsyna [8], and Greaves and
Phan [6].
Three structural questions motivate the present paper:
1. Exact p-adic Newton polygons across µ2 , µ4 , and µp : What are the exact lower envelopes
of vp (ej (A)) for real, Gaussian, and odd-prime cyclotomic Seidel matrices, and how does the
structure of B mod π control whether all roots have uniform slope or split into distinct Newton
segments?
2. Multiplicity rigidity at ℓ = 1: The elementary ker(µIN −A)∩1⊥ argument yields no restriction
when ℓ = 1 (giving only Nα (d) ≤ d + 1 when µ/2 ∈
/ Z). Can exact p-adic Newton polygons
rule out even ℓ = 1 for broad classes of algebraic and rational angles, unconditionally for all
d ≥ 1?
3. Complete p-adic trace towers: For all k ≥ 3 and both parities of N , what is the exact greatest
common divisor gcdA (Tr(Ak ) − N k ) over all real (and complex Gaussian/Eisenstein) shifted
Seidel matrices, what governs the survival versus breakdown of odd prime factors p | k and
power-of-2 spikes, and how do these arithmetic constraints eliminate candidate spectra in
finite dimensions?
We resolve Questions 1 and 2 in Theorems 2.3 and 3.1, completely determine the real trace tower
(both universal divisibility and all-k sharpness) in Theorem 4.1, and establish universal complex
p-adic trace towers (with all-k sharpness for 3 ∤ N Eisenstein matrices and finite-k sharpness verification for the remaining complex regimes, leaving all-k complex sharpness as Open Problem 1) in
2


Theorem 5.1. Theorem 6.2 applies the 2-adic Newton lattice to eliminate quartic (r = 4) remainder
spectra. All proofs are self-contained and rely solely on standard algebraic number theory, linear
algebra, and published matrix congruences [1, 15, 12].
Formal and Computational Verification. To accompany the analytical proofs, all code and
formal proofs are publicly available at https://github.com/lluiseriksson/seidel-newto
n-polygons-trace-towers under the MIT license: (i) a standalone, Mathlib-free Lean 4.36.0 library SeidelNewton (36 theorems across four modules, compiled with -DwarningAsError=true, 0
sorryAx, 0 Lean.ofReduceBool, and 36/36 strictly choice-free without Classical.choice) formalizing the walk-parity induction, path-span translation identities, Newton-polygon slope and defect
bounds, 2-adic mod-4 rigidity and 75% dimension exclusion, Newton-identity trace bridges, LTE
and Gaussian crossover threshold lemmas, all Book-proof witness identities, and the exact quarticdiscriminant exclusions (Lean does not formalize R-valued spectral theory or p-adic analysis in Qp ,
which are proved analytically below); (ii) an AST-audited, stdlib-only zero-float Python verifier
scripts/verify seidel newton.py (14,670 exact assertions, 0 float literals, 0 float() calls, 0
ast.Div operators, backed by 6/6 adversarial pytest tests).

2

Sherman–Morrison Factorizations and Unified p-Adic Newton
Polygons

Let q ∈ {2, 4}∪{p : p ≥ 3 prime}, let ζq = e2πi/q , and let Oq = Z[ζq ] be the corresponding cyclotomic
ring of integers with unique prime ideal (π) above the rational prime pq (p2 = p4 = 2, pp = p),
generated by π = 1 − ζq (so π = 2 for q = 2, π = 1 − i for q = 4, and π = 1 − ζp for odd prime
×N with A = 1. Since every
p). Let SN (µq ) denote the set of N × N Hermitian matrices A ∈ µN
ii
q
u ∈ µq satisfies u ≡ 1 (mod π), every A ∈ SN (µq ) admits a unique representation
A = JN − πB,

B ∈ OqN ×N ,

Bii = 0.

(2)

Moreover, since A is Hermitian with |Aij | = 1, its characteristic polynomial χA (x) = det(xIN −A) =
PN
j
N −j has coefficients in the totally real subring O + = O ∩R (in particular O + = Z
q
q
q
j=0 (−1) ej (A)x
for q ∈ {2, 3, 4}), with e1 (A) = Tr(A) = N and
e2 (A) =

Tr(A)2 − Tr(A2 )
N2 − N2
=
= 0.
2
2

(3)

For odd prime p, let π+ := (1 − ζp )(1 − ζp−1 ) = −ζp−1 π 2 ∈ Op+ be the unique prime generator of Op+
above p (so vπ (x) = 2vπ+ (x) for all x ∈ Op+ , and for p = 3, O3+ = Z with π+ = 3).
Lemma 2.1 (Sherman–Morrison–Woodbury Generating Identity). For every
∈
P A = j JN − πB
j satSN (µq ), the reciprocal characteristic polynomial RA (z) := det(IN − zA) = N
(−1)
e
(A)z
j
j=0
isfies the exact formal power series identity in Oq [[z]]:
∞


X
(−π)r Wr z r+1 ,
RA (z) = det(IN + πzB) 1 − N z −

(4)

r=1

where Wr := 1T B r 1 ∈ Oq (r ≥ 0, W0 = N ).
Proof. Since IN − zA = (IN + πzB) − z11T and IN + πzB is invertible in MN (Oq [[z]]) with inverse
P
∞
r r
r=0 (−πz) B , the matrix determinant lemma gives

det(IN − zA) = det(IN + πzB) 1 − z 1T (IN + πzB)−1 1 ,
P
r r r
and expanding (IN + πzB)−1 = ∞
r=0 (−π) B z yields (4).
×N
Lemma 2.2 (Universal Walk-Parity Involution over Characteristic 2). Let M ∈ FN
be any
2
T
r
symmetric matrix with zero diagonal (Mii = 0). Then Wr := 1 M 1 = 0 in F2 for every r ≥ 1.

3


Proof. Lift M to the {0, 1}-adjacency matrix of a simple loopless graph GM , so Wr = 1T M r 1 ∈ Z
counts ordered walks (v0 , v1 , . . . , vr ) of length r in GM . Walk reversal (v0 , . . . , vr ) 7→ (vr , . . . , v0 ) is
an involution on the set of r-walks. Its fixed points are palindromic walks (vr−j = vj for all j):
 If r = 2s + 1 is odd, a palindromic walk would satisfy vs = vs+1 , impossible since Mvv = 0.
Hence there are no fixed points and Wr ≡ 0 (mod 2).
 If r = 2s (s ≥ 1) is even, a palindromic walk (v0 , . . . , vs , vs−1 , . . . , v0 ) is uniquely determined
by its first half (v0 , . . . , vs ), an arbitrary s-walk. Hence W2s ≡ Ws (mod 2).

By strong induction on r (Lean 4: walk parity universal), Wr ≡ 0 (mod 2) for every r ≥ 1.
Theorem 2.3 (Unified p-Adic Newton Polygons for Real, Gaussian, and Cyclotomic Seidel
Matrices). Let A = JN − πB ∈ SN (µq ) (N ≥ 1) with characteristic polynomial χA (x) =
PN
j
N −j .
j=0 (−1) ej (A)x
1. Real Seidel matrices (µ2 = {±1} ⊂ Z, π = 2, B = M symmetric):
(a) If N is even, then 2j | ej (A) for all 1 ≤ j ≤ N ; equivalently PA (u) := 2−N χA (2u) ∈ Z[u]
is monic, and every root λ of χA in Q2 satisfies v2 (λ) ≥ 1.
(b) If N is odd, then 2j−1 | ej (A) for all 1 ≤ j ≤ N with e1 (A) = N odd. Over Q2 , χA (x)
factors as (x − λ0 )Q(x) with a unique 2-adic unit root λ0 ∈ Z2 satisfying
λ0 = N + 4δ

(δ ∈ Z2 , δ ≡ |E(GM )| (mod 2)),

(5)

while all N − 1 roots of Q(x) in Q2 satisfy v2 (λ) ≥ 1.
2. Gaussian complex Seidel matrices (µ4 = {±1, ±i} ⊂ Z[i], π = 1 − i): The reduced
matrix B mod π over Z[i]/(π) ∼
= F2 is symmetric with zero diagonal, whence π | Wr for all
r ≥ 1. Consequently:
(a) If N is even, then v2 (ej (A)) ≥ ⌈j/2⌉ for all 1 ≤ j ≤ N , and every root λ of χA in Q2
satisfies v2 (λ) ≥ 1/2.
(b) If N is odd, then v2 (ej (A)) ≥ ⌈(j − 1)/2⌉ for all 1 ≤ j ≤ N ; χA (x) has a unique 2-adic
unit root λ0 ∈ Z2 (λ0 ≡ N (mod 2)), and the remaining N − 1 roots satisfy v2 (λ) ≥ 1/2.
3. Odd-prime cyclotomic Seidel matrices (µp ⊂ Z[ζp ], p ≥ 3 prime, π = 1 − ζp ): The
reduced matrix B mod π over Z[ζp ]/(π) ∼
= Fp is antisymmetric (B T ≡ −B (mod π)), so
W1 ≡ 0 (mod π) whereas W2 ̸≡ 0 (mod π) in general. Consequently, for every N ≥ 1 and
1 ≤ j ≤ N,


j−1
2
j−1 
vπ+ (ej (A)) ≥
i.e. vp (ej (A)) ≥
.
(6)
2
p−1
2
In particular, for Eisenstein matrices (p = 3, O3+ = Z, π+ = 3), v3 (ej (A)) ≥ ⌈(j − 1)/2⌉ for
all j ≥ 1, and:
(a) If p ∤ N , χA (x) has a unique π+ -adic unit root λ0 and N − 1 roots with vπ+ (λ) ≥ 1/2
1
(vp (λ) ≥ p−1
).
2
(b) If p | N , then every root λ of χA satisfies vπ+ (λ) ≥ 1/3 (vp (λ) ≥ 3(p−1)
), and the total
valuation defect below 1/2 obeys the sharp bound


X
1
1
− vπ+ (λ) ≤ .
(7)
2
2
λ: vπ+ (λ)<1/2

In particular, at most three roots (in fact 0 or 3) can attain the exact minimum slope
vπ+ (λ) = 1/3, while every other root satisfies vπ+ (λ) > 1/3 (segments of intermediate
slope such as 2/5 of length 5 also satisfy (7) with equality 5( 12 − 25 ) = 21 ). For p = 3, the
minimum slope 1/3 is attained sharply by the 3 × 3 single-ω-edge Eisenstein matrix with
χA (x) = x3 − 3x2 + 3.
4


Proof. We apply Lemma 2.1 in each of the three cases.
Proof of (1). Here π = 2 and B = M is symmetric with zero diagonal. By Lemma 2.2, 2 | Wr for
every r ≥ 1, so (−2)r Wr z r+1 = (−1)r (Wr /2)(2z)r+1 has integer coefficients as a series in u := 2z.
c (u) := P∞ (−1)r (Wr /2)ur+1 ∈ u2 Z[[u]]. Then det(IN +2zM ) = det(IN +uM ) ∈ 1+uZ[u],
Write W
r=1
and (4) becomes

c (u) .
RA (z) = det(IN + uM ) 1 − N z − W
(8)
If N = 2m is even, then N z = mu, so RA (z) ∈ Z[[2z]] ∩ Z[z] = Z[2z]; comparing coefficients of z j
yields 2j | ej (A) for all 1 ≤ j ≤ N . Thus the lower Newton polygon of χA (x) lies on or above the
line of slope 1, so every root in Q2 satisfies v2 (λ) ≥ 1 [12, Ch. II, Prop. 6.3].
c (2z). The second term
If N is odd, (8) gives RA (z) = det(IN + 2zM )(1 − N z) − det(IN + 2zM )W
j
j
j
lies in Z[[2z]] (so its z -coefficient is divisible by 2 ), while the z -coefficient of det(IN +2zM )(1−N z)
is divisible by 2j−1 for all j ≥ 1, with z 1 -coefficient −N odd. Thus the 2-adic Newton polygon of
χA (x) has vertices (0, 0) and (1, 0) (slope 0, length 1), while all points (j, v2 (ej )) for j ≥ 2 lie
on or above y = j − 1 (slope ≥ 1, length N − 1). By the Newton polygon theorem over Q2 ,
χA (x) = (x − λ0 )Q(x) in Z2 [x] with v2 (λ0 ) = 0 and v2 (λ) ≥ 1 for allPN − 1 roots λ of Q. To
establish (5), expand Tr(A3 ) = Tr((JN − 2M )3 ) = N 3 − 12N
+P
12 i d2i − 48T , where di are
P |E|
1
3
2
vertex degrees and T = 6 Tr(M ) is the triangle count; since i di ≡ i di = 2|E| ≡ 0 (mod 2), we
P −1 3
have Tr(A3 ) − N 3 ≡ −12N |E| ≡ 4|E| (mod 8). On the other hand, writing q3 := N
i=1 λi ∈ 8Z2
3
3
3
3
(as each λi ∈ 2Z2 ), we get λ0 − N = (Tr(A ) − N ) − q3 ≡ 4|E| (mod 8). Since λ0 and N are
odd, λ20 + λ0 N + N 2 ≡ 1 + 1 + 1 = 3 ≡ 1 (mod 2) is a unit in Z2 , so dividing yields λ0 − N ≡ 4|E|
(mod 8), proving (5).
Proof of (2). For q = 4 (π = 1 − i, Z[i]/(π) ∼
= F2 ), the off-diagonal entries of B = (JN − A)/π
take values in {0, 1, 1 + i, i} according as Aij ∈ {1, i, −1, −i}. Since Aji = Aij and π̄ = 1 + i = iπ,
we have Bji = (1 − Aij )/π = (π̄/π) (1 − Aij )/π = i Bij . Because i ≡ 1 (mod π) and complex
conjugation acts trivially on Z[i]/(π) = F2 , it follows that Bji ≡ Bij (mod π). Hence B mod π ∈
×N
is symmetric with zero diagonal, so Lemma 2.2 implies π | Wr for every r ≥ 1. Therefore
FN
2
(−π)r Wr z r+1 ∈ π r+1 Z[i]z r+1 . If N is even, then N ∈ 2Z ⊂ π 2 Z[i] ⊂ πZ[i], so (4) implies RA (z) ∈
Z[i][πz], i.e. ej (A) ∈ Z ∩ π j Z[i] = 2⌈j/2⌉ Z (Lean 4: gaussian even newton bound), giving uniform
slope ≥ 1/2. If N is odd, the same decomposition as in (1)(b) gives ej (A) ∈ Z∩π j−1 Z[i] = 2⌈(j−1)/2⌉ Z
with e1 (A) = N odd, yielding one 2-adic unit λ0 ≡ N (mod 2) and N − 1 roots of valuation ≥ 1/2.
Proof of (3). For an odd prime p ≥ 3 (π = 1 − ζp , Op /(π) ∼
= Fp ), every Aij = ζpa satisfies
a
a−1
Bij = (1 − ζp )/π = 1 + ζp + · · · + ζp ≡ a (mod π). Since Aji = Aij = ζp−a , we obtain Bji ≡ −a ≡
×N is antisymmetric. Thus W = 1T B1 ≡ 0 (mod π),
−Bij (mod π): the matrix B mod π ∈ FN
1
p
2
so the r = 1 term (−π)W1 z in (4) lies in π 2 Op z 2 (consistent with e2 (A) = 0). However,
for
P P
r
r+1
r
r+1
T
2
r ≥ 2, (−π) Wr z
is guaranteed only to lie in π Op z
(indeed, W2 = 1 B 1 ≡ − i ( j Bij )2
(mod π) is generically nonzero mod p). Thus for every N ≥ 1 (even when p | N ), (4) yields ej (A) ∈
Op+ ∩π j−1 Op . Because vπ (x) = 2vπ+ (x) is even for every x ∈ Op+ , we obtain vπ+ (ej (A)) ≥ ⌈(j −1)/2⌉
for all j ≥ 1, proving (6).
If p ∤ N , then vπ+ (e1 ) = 0, giving the segment (0, 0)–(1, 0) of slope 0 and vπ+ (ej ) ≥ ⌈(j − 1)/2⌉ ≥
(j − 1)/2 (slope ≥ 1/2 on the remaining N − 1 roots). If p | N , then vπ+ (e1 ) = vπ+ (N ) ≥
(p − 1)/2 ≥ 1, e2 (A) = 0 (vπ+ (e2 ) = ∞), and vπ+ (ej ) ≥ ⌈(j − 1)/2⌉ for all j ≥ 3. Checking
vπ+ (ej )/j: for j = 1 we have ≥ 1 > 1/3; for j = 2, ∞; for j = 3, ≥ 1/3; and for j ≥ 4,
⌈(j − 1)/2⌉/j ≥ (j − 1)/(2j) ≥ 3/8 > 1/3. Thus every segment of the lower Newton polygon of
χA has slope ≥ 1/3, so vπ+ (λ) ≥ 1/3 for every root λ. Now let L ≥ 0 be the total number of
roots of χA with vπ+ (λ) < P
1/2. By the Newton polygon theorem, (L, Y ) is a vertex of the lower
Newton polygon with Y = vπ (λ)<1/2 vπ+ (λ) = vπ+ (eL (A)). If L = 0, (7) is trivial; if L ≥ 1, then
+
Y ≥ ⌈(L − 1)/2⌉ = ⌊L/2⌋ (trivially for L = 1 since Y ≥ 1, impossible for L = 2 since e2 = 0, and
by (6) for L ≥ 3), whence L ≤ 2Y + 1 (Lean 4: cyclotomic newton defect le half) and therefore


X
1
L
1
− vπ+ (λ) =
−Y ≤ ,
2
2
2
λ: vπ+ (λ)<1/2

5


proving (7). In particular, each root of exact valuation 1/3 contributes 21 − 13 = 16 to the left-hand
side of (7), so the number k of roots with vπ+ (λ) = 1/3 satisfies k/6 ≤ 1/2, i.e. k ≤ 3 (Lean 4:
cyclotomic slope one third at most three); since the endpoint (k, k/3) of a slope-1/3 segment
is an integer lattice point, k ∈ {0, 3}. For p = 3, the 3 × 3 Eisenstein matrix A with A12 = ω,
A21 = ω 2 , and all other entries 1 has det(xI3 − A) = x3 − 3x2 + 3, attaining slope 1/3 on all three
roots.
Remark 2.4 (Relation to Greaves–Yatsyna [9] and Greaves–Phan [6]). For real Seidel matrices
S = A − IN , Greaves and Yatsyna [9] and Greaves and Phan [6] analyzed the congruence classes of
e−2
e−2
χS (x) (mod 2e ) (establishing sharp counts 2( 2 ) for even N and 2( 2 )+1 for odd N ), from which
the real coefficient divisibilities 2j | ej (A) (N even) and 2j−1 | ej (A) (N odd) of Theorem 2.3(1) can
also be extracted. Our contribution in Theorem 2.3 is fourfold: (i) a ten-line generating-function
proof via Sherman–Morrison and the walk-reversal involution that unifies real (µ2 ), Gaussian (µ4 ),
and odd-prime cyclotomic (µp ) Seidel matrices; (ii) the mod-π symmetry/antisymmetry dichotomy
and the exact Newton-defect law (7) for odd primes p; (iii) the odd-N refinement λ0 = N + 4δ
(δ ≡ |E| (mod 2)) governing ℓ = 1 determinant rigidity (Theorem 3.1(2)); and (iv) the exact all-k
trace towers and infinite locked-parity laws in Theorems 4.1–5.1.

3

p-Adic Multiplicity Rigidity for Real and Complex Equiangular
Lines

As recalled in Section 1, the elementary linear-algebraic observation dim(ker(µIN − A) ∩ 1⊥ ) ≥ ℓ − 1
shows that whenever µ/2 ∈
/ Z, any real shifted Seidel matrix has multiplicity ℓ ≤ 1 at µ, giving
N1/(µ−1) (d) ≤ d + 1 for all d ≥ 1. Theorem 2.3 strictly strengthens this bound down to ℓ = 1 across
all dimensions.
For a monic irreducible polynomial Q(x) = xm + a1 xm−1 + · · · + am ∈ Z[x] and a rational prime
p with threshold slope τ > 0, define the sub-threshold root count

)
u(τ
p (Q) := # β ∈ Qp : Q(β) = 0, vp (β) < τ ,
(1)

which is read directly from the p-adic Newton polygon of Q (in particular, u2 (Q) = 0 ⇐⇒ 2j |
(1)
aj ∀j, and u2 (Q) = 1 ⇐⇒ 2 ∤ a1 and 2j−1 | aj ∀j ≥ 2).
Theorem 3.1 (p-Adic Multiplicity Rigidity at ℓ = 1 for Real and Complex Equiangular Lines).
Let µ > 2 be a totally real algebraic integer with minimal polynomial Qµ (x) ∈ Z[x] of degree m ≥ 1,
and set α = 1/(µ − 1).
1. Real equiangular lines (Rd , A ∈ SN (µ2 )):
(1)

(a) If u2 (Qµ ) ≥ 2, then µ is not an eigenvalue of any real shifted Seidel matrix of any order
N ≥ 1; consequently,
Nα (d) ≤ d
∀ d ≥ 1.
√
In particular, for µ = 2 + 2 (Qµ (x) = x2 − 4x + 2, which satisfies the classical mod-2
(1)
criterion Qµ (x) ≡ x2 (mod 2) yet has u2 (Qµ ) = 2 with both roots of 2-adic valuation
1/2), we have N1/(1+√2) (d) ≤ d for every d ≥ 1.
(1)

(b) If u2 (Qµ ) = 1, then Qµ has a unique 2-adic unit root λ∗ ∈ Z2 . No even-N real shifted
Seidel matrix has µ as an eigenvalue, and any odd-N realization with N > d has multiplicity ℓ = 1 (N = d + 1) and must satisfy N ≡ λ∗ (mod 4) in Z2 . Hence
Nα (d) ≤ d

whenever d + 1 ̸≡ λ∗

in particular for every odd d and half of all even d.

6

(mod 4),


2. 75% universal dimension exclusion for α = 1/(2k): For every integer k ≥ 1 (µ = 2k +1,
α = 1/(2k)) and every A ∈ SN (µ2 ),
(

1 (mod 2) if N is even,
det (2k + 1)IN − A ≡
2 (mod 4) if N ≡ 2k + 3 (mod 4).
Hence N1/(2k) (d) ≤ d for every dimension d ̸≡ 2k (mod 4) (e.g. N1/2 (d) ≤ d for all d ≡ 0, 1, 3
(mod 4), whereas N1/2 (2) = 3 at d = 2 ≡ 2 (mod 4)).
µ

3. Complex Gaussian (µ4 ) and Eisenstein (µ3 ) equiangular lines in Cd : Let Nα q (d)
denote the maximum number of complex equiangular lines in Cd at angle α realizable by a
matrix in SN (µq ).
(1/2)

(1/2)

(a) Over µ4 : if u2 (Qµ ) ≥ 2, then Nαµ4 (d) ≤ d for all d ≥ 1; if u2 (Qµ ) = 1, then
Nαµ4 (d) ≤ d for every odd d.
P
1
(b) Over µ3 : define the 3-adic Newton defect δ3 (Qµ ) :=
If
β: v3 (β)<1/2 ( 2 − v3 (β)).
(1/2)

u3 (Qµ ) ≥ 2 and either δ3 (Qµ ) > 1/2 or Qµ has a root with v3 (β) < 1/3, then
(1/2)
Nαµ3 (d) ≤ d for all d ≥ 1. If u3 (Qµ ) ≥ 2 and δ3 (Qµ ) ∈ (1/4, 1/2], then no 3 ∤ N
µ3
realization exists (so Nα (d) ≤ d whenever d ̸≡ 2 (mod 3), and any N > d with 3 | N
has multiplicity ℓ = 1).
Proof. Suppose N > d lines at angle α = 1/(µ − 1) are realized by A ∈ SN (µq ) (q ∈ {2, 3, 4}). Then
χA (x) ∈ Z[x] is divisible by Qµ (x)ℓ where ℓ = N − d ≥ 1. Hence the number of roots of χA in Qpq
(τ )

of valuation < τ is at least ℓ upq (Qµ ).
For (1), take q = 2, τ = 1. By Theorem 2.3(1), χA has 0 roots of v2 < 1 when N is even,
(1)
and exactly 1 root (λ0 ≡ N (mod 4)) of v2 < 1 when N is odd. Thus ℓ u2 (Qµ ) ≤ 0 (N even)
(1)
(1)
and ≤ 1 (N odd). If u2 (Qµ ) ≥ 2, no ℓ ≥ 1 is possible, proving (1)(a). If u2 (Qµ ) = 1, then
N must be odd, ℓ = 1 (so N = d + 1), and the unique root λ∗ ∈ Z2 of Qµ with v2 (λ∗ ) < 1
must equal λ0 ∈ Z2 , forcing λ∗ = λ0 ≡ N = d + 1 (mod 4) (Lean 4: real 2adic rigidity mod4,
sqrt2 plus 2 passes mod2 fails newton2).
(1)
For (2), let µ = 2k + 1 (Qµ (x) = x − (2k + 1), u2 (Qµ ) = 1, λ∗ = 2k + 1). Over Q2 ,
QN
det(µIN − A) = i=1 (µ − λi ). When N is even, every λi satisfies v2 (λi ) ≥ 1, so µ − λi is a unit
in Z2 and det(µIN − A) is an odd integer. When N is odd, µ − λi is a 2-adic unit for all i ≥ 1,
while λ0 ≡ N (mod 4) by (5); hence if N ≡ 2k + 3 (mod 4), then µ − λ0 ≡ (2k + 1) − (2k + 3) ≡ 2
(mod 4) has exact 2-adic valuation 1, forcing v2 (det(µIN − A)) = 1, i.e. det(µIN − A) ≡ 2 (mod 4)
(Lean 4: alpha even inv 75pct exclusion).
For (3), apply the root-counting argument to Theorem 2.3(2) (τ = 1/2, at most 0 roots for even
N and 1 for odd N ), and for µ3 apply Theorem 2.3(3): when 3 ∤ N , at most 1 root has v3 < 1/2
(1/2)
(ruling out u3 (Qµ ) ≥ 2); when 3 | N , additivity of the valuation defect across factors of χA yields
ℓ δ3 (Qµ ) ≤ 1/2 by (7), ruling out ℓ ≥ 1 if δ3 (Qµ ) > 1/2 and forcing ℓ = 1 if δ3 (Qµ ) ∈ (1/4, 1/2].
Remark 3.2 (Exhaustive Verification and Sharpness at N = 5, 7). Our zero-float verifier checks all
210 = 1,024 real shifted Seidel matrices of order N = 5 (5 ≡ 1 (mod 4)): every single one satisfies
v2 (det(3I5 − A)) = 1 (zero singular matrices) and det(A2 − 4A + 2I5 ) ̸= 0, whereas for N = 7 (7 ≡ 3
(mod 4)), the 2-regular cycle M = C7 yields det(3I7 − A) = 0. Similarly, all 64 matrices of order
N = 4 have odd det(3I4 − A).

4

Complete Exact Determination of the Real Seidel Trace Tower

For each k ≥ 1, define the universal odd-order and even-order trace-difference greatest common
divisors over all real shifted Seidel matrices:

godd (k) := gcd Tr(Ak ) − N k : N ≥ 1 odd, A ∈ SN (µ2 ) ,
7


geven (k) := gcd Tr(Ak ) − N k : N ≥ 2 even, A ∈ SN (µ2 ) .
Since Tr(A) = N and Tr(A2 ) = N 2 identically, godd (k) = geven (k) = 0 for k ∈ {1, 2}. For k ≥ 3,
define the modified odd von Mangoldt exponential
(
p if k = pa or k = 2pa for an odd prime p and a ≥ 1,
Λodd (k) :=
(9)
1 otherwise.
We recall the classical Euler–Fermat matrix congruence (Arnold [1], Zarelua [15]): for every integer
matrix X ∈ MN (Z) (or equivalently, for the power sums sk (P ) of any monic polynomial P ∈ Z[x],
realized via its companion matrix), every prime p, and all integers a ≥ 1, m ≥ 1,
a

Tr(X p m ) ≡ Tr(X p

a−1 m

)

(mod pa ).

(10)

Theorem 4.1 (Complete Exact Real Seidel Trace Tower and Infinite Locked-Parity Laws). For
every integer k ≥ 3:
1. Exact universal divisors (sharp for all k ≥ 3):
godd (k) = 22+v2 (k) Λodd (k),

geven (k) = 2k+2·1k∈{2a :a≥2} Λodd (k).

(11)

2. Infinite odd-N switching-invariant locked-parity law: For every odd N ≥ 1, every
A = JN − 2M ∈ SN (µ2 ), and every k ≥ 3,
Tr(Ak ) − N k
≡ |E(GM )| (mod 2),
22+v2 (k)

(12)

and the bit |E(GM )| mod 2 is invariant under Seidel switching A 7→ DAD (D = diag(±1)).
3. Infinite even-N power-of-2 locked-parity law and exact Newton bridge: For every
even N = 2m ≥ 2, every A = JN − 2M ∈ SN (µ2 ), and every a ≥ 2, writing ẽj := ej (A)/2j ∈
P
P
2
Z, S2deg := N
{u,v}∈E du dv ,
i=1 di , and W :=
a

a

Tr(A2 ) − N 2
22a +2

Tr(A4 ) − N 4
= mẽ3 − ẽ4
64
 
|E|
S2deg
2
+
−W
≡ −m |E| + (m + 1)
2
2
≡

(13)
(mod 2).

Proof. We establish all universal divisibilities and locked-parity laws first, and then prove exact
sharpness for all k ≥ 3 using three explicit closed-form graph families.
Part I: Universal Divisibility and Locked-Parity Laws.
(a) Odd-prime factor Λodd (k) (both parities of N ). Suppose k = pa m with p an odd prime,
a ≥ 1, and m ∈ {1, 2}. Iterating (10) on A and on the 1 × 1 matrix (N ) gives Tr(Ak ) − N k ≡
Tr(Am ) − N m = 0 (mod p) because Tr(A1 ) = N and Tr(A2 ) = N 2 . Thus Λodd (k) | (Tr(Ak ) − N k )
unconditionally.
(b) Odd-N 2-adic law and infinite locked parity (12). Let N be odd and A = JN −2M ∈ SN (µ2 ).
Switching at a vertex of degree d replaces |E| by |E|+(N −1−2d) ≡ |E| (mod 2) since N −1 is even
(Lean 4: odd n edge parity switching invariant). By Theorem 2.3(1)(b), χA (x) = (x−λ0 )Q(x)
in Z2 [x] with λ0 = N + 4δ, P
δ ∈ Z2 , δ ≡ |E| (mod 2), and all N − 1 roots λ1 , . . . , λN −1 of Q lying
in 2Z2 . Expand λk0 − N k = kr=1 kr N k−r (4δ)r in Z2 . The r = 1 term is 4kN k−1 δ, which satisfies
4kN k−1 δ ≡ 22+v2 (k) |E| (mod 23+v2 (k) ) because N is odd and k/2v2 (k) is odd. For every r ≥ 2, using
r kr = k k−1
r−1 ,
  


k r
k−1
v2
4
= v2 (k) + v2
+ 2r − v2 (r) ≥ v2 (k) + 3,
r
r−1
8


since 2r − v2 (r) ≥ 3 for all r ≥ 2 (Lean 4: lte z2 higher terms strict). Hence
λk0 − N k ≡ 22+v2 (k) |E| (mod 23+v2 (k) )
∀ k ≥ 1.
(14)
P −1 k
For the remainder qk := N
i=1 λi ∈ Z2 , each λi ∈ 2Z2 implies v2 (qk ) ≥ k. Whenever k = 3 or k ≥ 5,
we have k ≥ 3 + v2 (k) (Lean 4: odd n remainder vanishes threshold), so qk ≡ 0 (mod 23+v2 (k) ),
and adding (14) proves (12) for k = 3 and all k ≥ 5. For the lone remaining exponent k = 4,
Newton’s identities for χA (with e1 = N , e2 = 0, e3 = 4a, e4 = 8b by Theorem 2.3(1)(b)) give
Tr(A3 ) − N 3 = 3e3 = 12a (so a ≡ |E| (mod 2)) and
Tr(A4 ) − N 4 = 4N e3 − 4e4 = 16(N a − 2b) ≡ 16a ≡ 16|E| (mod 32)
(Lean 4: newton seidel s3 s4, odd n newton locks s3 s4), completing (12) for all k ≥ 3.
(c) Even-N 2-adic law and power-of-2 locked parity (13). Let N = 2m be even. By Theorem 2.3(1)(a), PA (u) = 2−N χA (2u) ∈ Z[u] is monic with ẽ1 = m and ẽ2 = 0, so ck := (Tr(Ak ) −
N k )/2k = sk (PA )−mk ∈ Z for every k ≥ 1, giving 2k | (Tr(Ak )−N k ). At k = 4, Newton’s identities
on PA (u) give the exact identity
s4 (PA ) − m4 = 4mẽ3 − 4ẽ4 =⇒ Tr(A4 ) − N 4 = 64(mẽ3 − ẽ4 )
(Lean 4: even n quartic exact div64), proving 64 | (Tr(A4 )−N 4 ) and the middle equality of (13).
For every a ≥ 3, applying (10) to the companion matrix of PA gives s2a (PA ) ≡ s2a−1 (PA ) (mod 2a ),
a
a−1
a−1
while m2 ≡ m2
(mod 2a ) holds for every integer m (for odd m, v2 (m2
− 1) = a + 1 > a; for
a−1
2
a−1
a
even m, v2 (m
)≥2
≥ a by Lean 4: witt pow2 ge exp). Since 2 ≥ 8 for all a ≥ 3, induction
a
a
a
gives c2a ≡ c4 (mod 8), hence 4 | c2a (so 22 +2 | (Tr(A2 ) − N 2 )) and c2a /4 ≡ c4 /4 (mod 2) for all
a ≥ 2. Finally, expanding Tr((JN − 2M )4 ) directly yields
Tr(A4 ) − N 4 = −16N 2 |E| + 16N S2deg + 32|E|2 − 64W + 16 Tr(M 4 ).
P
P
P
(M 2 )ij 
2 )2 = S deg +2
2
, noting that 2 i<j (M 2 )ij =
ij
2
i<j (M )ij +4
i<j
2

P
2
S2deg − 2|E| and that i<j (M2 )ij = 2 #{C4 ⊆ GM } is always even (since every 4-cycle has two
pairs of opposite vertices), we obtain 16 Tr(M 4 ) + 32|E|2 ≡ 32S2deg + 32|E|(|E| − 1) (mod 128).
Writing Tr(M 4 ) =

P

i,j (M

Dividing by 64 with N = 2m proves the final congruence in (13).
Part II: Exact Sharpness for All k ≥ 3 via Three Closed-Form Witness Families.
(1) Odd-N
2-adic

 sharpness for all k ≥ 3 via A3,K2 . Take N = 3 and M = K2 (one edge). Then
A3,K2 =

1 −1 1
−1 1 1
1 1 1

has exact eigenvalues {2, 2, −1}, so

Tr(Ak3,K2 ) − 3k = 2k+1 + (−1)k − 3k

∀ k ≥ 3.

For odd k ≥ 3, 3k + 1 ≡ 4 (mod 8) while 2k+1 ≡ 0 (mod 16), so v2 = 2 = 2 + v2 (k) (Lean 4:
real odd witness all odd k). For even k ≥ 4, lifting-the-exponent gives v2 (3k − 1) = v2 (32 − 1) +
v2 (k) − 1 = 2 + v2 (k) < k + 1 (since k ≥ 4 =⇒ k + 1 > 2 + v2 (k)), so v2 (2k+1 + 1 − 3k ) = 2 + v2 (k)
for every k ≥ 3.
(2) Even-N 2-adic sharpness for all k ≥ 3 via A4,K3 and Mt = P2t+1 ⊔ P2t−1 . For k = 2a
(a ≥ 2), take N = 4 and M = K3 (m = 2, PA (u) = u4 − 2u3 + 2u − 1, so ẽ3 = −2, ẽ4 = −1).
By (13), c4 /4 = mẽ3 − ẽ4 = −3 is odd (Lean 4: real even pow2 witness a4 k3), whence c2a /4 is
a
a
odd and v2 (Tr(A24,K3 ) − 42 ) = 2a + 2 for every a ≥ 2.
For any k ≥ 3 not a power of 2, write k = 2b r with b ≥ 0 and r = 2t+1 ≥ 3 odd (t ≥ 1). Consider
the disjoint union of two paths Mt := P2t+1 ⊔ P2t−1 on N = 4t vertices (m = 2t even). Let N (s, w)
denote the number of walks
of length s on Z whose visited vertices have span max vi − min vi = w
P
and minimum 0; then sw=0 N (s, w) = 2s and N (s, s) = 2 (the two monotone walks). Translating
Pmin(s,L−1)
each span-w walk inside PL gives Ws (PL ) = w=0
(L − w)N (s, w). Setting L = 2t − 1 (so
L + 2 = 2t + 1):
9


 For 1 ≤ s ≤ 2t − 1 = L: every term with w ≤ L has difference (L + 2 − w) − (L − w) = 2
(and
L has coefficient 2 in PL+2 and 0 in PL ), so Ws (P2t+1 ) − Ws (P2t−1 ) =
Ps at s = L, w =s+1
≡ 0 (mod 4) (Lean 4: path span diff subcritical).
2 w=0 N (s, w) = 2
 At s = 2t = L + 1: the w = L + 1 term contributes 1 · N (2t, 2t) = 2 while all w ≤ L
contribute 2, so W2t (P2t+1 ) − W2t (P2t−1 ) = 2(22t − 2) + 2 = 22t+1 − 2 ≡ 2 (mod 4) (Lean 4:
path span diff critical mod4).

Since both Ws (P2t+1 ) and Ws (P2t−1 ) are even by Lemma 2.2, their sum Ws (Mt ) = Ws (P2t+1 ) +
Ws (P2t−1 ) is congruent to their difference modulo 4 (Lean 4: even sum equiv diff mod4). TherecMt (u) ≡ u2t+1 + O(u2t+2 ) = ur + O(ur+1 ) (mod 2). Taking −u d log of (8) with
fore, in F2 [[u]], W
du
m = 2t ≡ 0 (mod 2) yields
∞
X
j=1

j

cj (AMt )u ≡

∞
X
j=1

Tr(Mtj )uj +

c ′ (u)
uW
Mt
≡ rur + O(ur+1 ) ≡ ur + O(ur+1 )
c
1 + WMt (u)

(mod 2),

because Tr(Mtj ) = 0 for every odd j (Mt is bipartite) and r is odd. Thus cr (AMt ) ≡ 1 (mod 2).
b
Finally, by the Frobenius endomorphism on F2 , c2b r (AMt ) = s2b r (PAMt ) − m2 r ≡ (sr (PAMt ) −
b

mr )2 ≡ cr (AMt ) ≡ 1 (mod 2), proving v2 (Tr(AkMt ) − (4t)k ) = k for every non-power-of-2 exponent
k = 2b r ≥ 3.
(3) Odd-prime sharpness for all k ≥ 3 and both parities of N via Cm ⊔ CL . Let p be an odd
prime and write k = pa m with a ≥ 0 and p ∤ m.
 Case m ≥ 3 (proving p ∤ godd (k) and p ∤ geven (k)): Since p is odd, we may choose L > m
of either parity such that N := m + L ≡ 0 (mod p), achieving both odd and even N . Let
M = Cm ⊔ CL , a 2-regular graph on N vertices. Because 1 is an eigenvector of A = JN − 2M
with eigenvalue N − 4 and A|1⊥ = −2M |1⊥ , we have

Tr(Am ) − N m = (N − 4)m − (−4)m + (−2)m Tr(M m ) − N m ≡ (−2)m Tr(M m )

(mod p).

Since L > m, no closed m-walk in CL wraps around
the cycle: if m isodd, Tr(CLm ) = 0 and

m
m
m
m) = m m
m
Tr(Cm ) = 2m; if m is even, Tr(CL ) = L m/2 and Tr(Cm
m/2 + 2m, so Tr(M ) =

m
+ 2m ≡ 2m (mod p) in both cases (Lean 4: cycle union mod p cancellation).
N m/2
By (10), Tr(Ak ) − N k ≡ Tr(Am ) − N m ≡ (−2)m · 2m ̸≡ 0 (mod p).
 Case m ∈ {1, 2}, a ≥ 1 (proving p2 ∤ godd (k) and p2 ∤ geven (k)): Set q0 := mp ∈ {p, 2p}
and choose L > q0 of either parity with N := q0 + L ≡ 0 (mod p2 ). On M = Cq0 ⊔ CL ,
q0 −1 N ≡ 0 (mod p2 ) and N q0 ≡ 0 (mod p2 ),
p2 | N implies (N − 4)q0 − (−4)q0 ≡ q0 (−4)

2
while Tr(M q0 ) = 2q0 (if q0 = p) or N 2p
p + 2q0 ≡ 2q0 (mod p ) (if q0 = 2p). By (10),
Tr(Ak ) − N k ≡ Tr(Aq0 ) − N q0 ≡ (−2)q0 · 2mp ̸≡ 0 (mod p2 ).

This completes the proof of Theorem 4.1.

5

Complex Seidel Trace Towers over Z[ω] and Z[i]

Theorem 2.3(2)–(3) immediately generates exact p-adic trace towers for Hermitian complex Seidel
matrices over Z[ω] (µ3 ) and Z[i] (µ4 ), exhibiting two phenomena absent from the real case: a slope1/3 floor law ⌊k/3⌋ + 1 for 3 | N Eisenstein matrices, and a sharp crossover at k = 4 for odd-N
Gaussian matrices.
Theorem 5.1 (Complex Seidel Trace Towers over Z[ω] and Z[i]). For every integer k ≥ 3:
1. Eisenstein Seidel matrices (µ3 = {1, ω, ω 2 } ⊂ Z[ω]):

10


(a) If 3 ∤ N , then v3 (Tr(Ak ) − N k ) ≥ 1 + v3 (k) for every A ∈ SN (µ3 ), and equality holds for
every k ≥ 3 on the single 4 × 4 single-ω-edge matrix with χA (x) = x(x3 − 4x2 + 6).
(b) If 3 | N , then v3 (Tr(Ak ) − N k ) ≥ ⌊k/3⌋ + 1 for every A ∈ SN (µ3 ). (Sharpness is attained
for all 3 ≤ k ≤ 60 by the pair consisting of the 3 × 3 single-ω-edge matrix χA (x) =
x3 −3x2 +3 and the 6×6 two-disjoint-ω-edges matrix χA (x) = x(x5 −6x4 +24x2 −9x−18).)
2. Gaussian Seidel matrices (µ4 = {±1, ±i} ⊂ Z[i]):
(a) If N is even, then for every A ∈ SN (µ4 ),

k


 +2
2
v2 (Tr(Ak ) − N k ) ≥  
k


+1

2
(b) If N is odd, then for every A ∈ SN (µ4 ),


1
k
k
v2 (Tr(A ) − N ) ≥ 3


2 + v2 (k)

if k = 2a (a ≥ 2),
(15)
otherwise.

if k ≥ 3 is odd,
if k = 4,
if k ≥ 6 is even,

(16)

where the unique dip at k = 4 (3 < 2 + v2 (4) = 4) arises from the exact crossover between
lifting-the-exponent on λ0 and the slope-1/2 Newton bound ⌊k/2⌋ + 1. Equality holds on
the 3 × 3 single-i-edge matrix χA (x) = (x − 1)(x2 − 2x − 2) for all odd k ≥ 3, k = 4, and
all k ≡ 2 (mod 4).
Proof. Proof of (1)(a). Let 3 ∤ N . By Theorem 2.3(3)(a), χA (x) = (x − λ0 )Q(x) in Z3 [x] with
λ0 ∈ Z
3 a 3-adic unit and all N − 1 roots λi of Q satisfying v3 (λi ) ≥ 1/2. Since e1 (A) = N and
P
N −1
λi ∈ Z3 has v3 (q1 ) ≥ 1/2 (hence v3 (q1 ) ≥ 1), we have λ0 = N − q1 ≡ N (mod 3).
q1 = i=1
By lifting-the-exponent in Z3 (p = P
3 odd), v3 (λk0 − N k ) ≥ v3 (λ0 − N ) + v3 (k) ≥ 1 + v3 (k) for
N −1 k
λi ∈ Z3 , each λi has v3 (λi ) ≥ 1/2, so v3 (qk ) ≥ ⌈k/2⌉;
all k ≥ 1. For the remainder qk = i=1
moreover, for k = 3 (v3 (q3 ) ≥ 2) and k ≥ 4, one has ⌈k/2⌉ ≥ 1 + v3 (k) (for k = 3, 4, 5, 6, 9:
2 ≥ 2, 2 ≥ 1, 3 ≥ 1, 3 ≥ 2, 5 ≥ 3, and for k ≥ 10, k/2 > 1+log3 k). Hence v3 (Tr(Ak )−N k ) ≥ 1+v3 (k)
for all k ≥ 3.
For exact sharpness across all k ≥ 3, consider the 4 × 4 Eisenstein matrix with A12 = ω,
A21 = ω 2 , and all other entries 1, whose characteristic polynomial is x f (x) with f (x) =
x3 − 4x2 + 6. Since f (4) = 6 ≡ 0 (mod 3) with 9 ∤ 6 and f ′ (4) = 16 ≡ 1 (mod 3) (Lean 4:
eisenstein n4 hensel witness), Hensel’s lemma gives a unique root λ0 ∈ Z3 with λ0 ≡ 7
(mod 9), so v3 (λ0 − 4) = 1 exactly. By LTE in Z3 , v3 (λk0 − 4k ) = 1 + v3 (k) for every
k ≥ 1. Meanwhile, the quadratic cofactor g(x) = f (x)/(x − λ0 ) = x2 − t1 x + t2 ∈ Z3 [x] has
t1 = 4 − λ0 ∈ 3Z3 and t2 = λ0 (λ0 − 4) ∈ 3Z3 . From q1 = t1 ∈ 3Z3 , q2 = t21 − 2t2 ∈ 3Z3 ,
q3 = t31 − 3t1 t2 ∈ 27Z3 , and the recurrence qk = t1 qk−1 − t2 qk−2 , induction on k ≥ 3 immediately
gives v3 (qk ) ≥ ⌊(k + 1)/2⌋ + 1 (k = 3: v3 (q3 ) ≥ 3; k = 4: v3 (q4 ) ≥ min(1 + 3, 1 + 1) = 2; and for
k ≥ 5, min(1 + ⌊k/2⌋ + 1, 1 + ⌊(k − 1)/2⌋ + 1) ≥ ⌊(k + 1)/2⌋ + 1). Since ⌊(k + 1)/2⌋ + 1 > 1 + v3 (k)
for every k ≥ 3 (direct check for 3 ≤ k ≤ 9, and k/2 > log3 k for k ≥ 10), the λ0 term strictly
dominates and v3 (Tr(Ak ) − 4k ) = 1 + v3 (k) for every k ≥ 3.
Proof of (1)(b). Let 3 | N . By Theorem 2.3(3)(b), every root λi of χA satisfies v3 (λi ) ≥ 1/3,
so Tr(Ak ) ∈ Z satisfies v3 (Tr(Ak )) ≥ ⌈k/3⌉, and v3 (N k ) ≥ k ≥ ⌊k/3⌋ + 1 for all k ≥ 3. Since
⌈k/3⌉ = ⌊k/3⌋ + 1 whenever 3 ∤ k, it remains only to treat k = 3m (m ≥ 1), where we must show
v3 (Tr(A3m )) ≥ m + 1. Factor χA (x) = F3 (x)H(x) in Z3 [x], where F3 carries precisely the roots
of χA of exact 3-adic valuation 1/3, and H carries all remaining roots (each satisfying the strict
inequality v3 (λ) > 1/3). By Theorem 2.3(3)(b), the defect bound (7) forces deg(F3 ) ∈ {0, 3}. For
H, every root λ has v3 (λ3m ) = 3m v3 (λ) > m, so the power sum s3m (H) ∈ Z3 has 3-adic valuation
strictly greater than m and hence (being an element of Z3 ) satisfies v3 (s3m (H)) ≥ m + 1 for every
11


m ≥ 1. If deg(F3 ) = 0, we are done. Otherwise deg(F3 ) = 3, and its slope-1/3 Newton segment
implies e1 (F3 ), e2 (F3 ), e3 (F3 ) ∈ 3Z3 . Write e3 (F3 ) = 3c (c ∈ Z3 ); then each root αi of F3 satisfies
αi3 = e1 (F3 )αi2 − e2 (F3 )αi + 3c = 3(c + ηi ) with v3 (ηi ) ≥ 1/3. Consequently,
s3m (F3 ) =

3
X

m

m

3 (c + ηi )

m

= 3


m  
3
X
m m−r X r 
3c +
c
ηi .
r
m

r=1

i=1

i=1

P
Each symmetric sum 3i=1 ηir lies in Z3 and has 3-adic valuation ≥ r/3 > 0, hence is divisible by
3 in Z3 . Therefore 3m+1 | s3m (F3 ), proving v3 (Tr(Ak ) − N k ) ≥ ⌊k/3⌋ + 1 for every k ≥ 3 (Lean 4:
eisenstein trace floor bound).
Proof of (2)(a). Let N = 2m be even and A ∈ SN (µ4 ). By Theorem 2.3(2)(a), v2 (λi ) ≥ 1/2 for
all roots λi of χA , so v2 (Tr(Ak )) ≥ ⌈k/2⌉ (and v2 (N k ) ≥ k ≥ ⌊k/2⌋ + 1 for k ≥ 3). When k is odd,
⌈k/2⌉ = ⌊k/2⌋ + 1, giving (15) immediately.
When k = 2r is even (r ≥ 2), consider the polynomial χA2 (y) defined by χA2 (x2 ) = χA (x)χA (−x)
(since N is even). Its elementary symmetric coefficients satisfy the exact identity
et (A2 ) = et (A)2 + 2

t
X
(−1)j et−j (A) et+j (A)

(1 ≤ t ≤ N ),

j=1

with es (A) = 0 for s > N . Since v2 (es (A)) ≥ ⌈s/2⌉ by Theorem 2.3(2)(a), we have v2 (et (A2 )) ≥ t
for all t, so Q(w) := 2−N χA2 (2w) ∈ Z[w] is monic with Tr(A2r ) = 2r sr (Q). Moreover, whenever
t = 2u + 1 is odd :
 v2 (et (A)2 ) ≥ 2⌈t/2⌉ = 2(u + 1) = t + 1;
 for every 1 ≤ j ≤ t, t − j and t + j have the same parity, so ⌈(t − j)/2⌉ + ⌈(t + j)/2⌉ ≥ t, and
the leading factor of 2 gives v2 (2et−j (A)et+j (A)) ≥ t + 1.

Thus et (Q) = et (A2 )/2t ≡ 0 (mod 2) for every odd index t. Consequently Q(w) ≡ R(w2 ) (mod 2) is
a polynomial in w2 over F2 , so over F2 its roots occur in repeated pairs, forcing sr (Q) ≡ 0 (mod 2)
for every r ≥ 1. Hence 2r+1 | Tr(A2r ), proving v2 (Tr(Ak ) − N k ) ≥ ⌊k/2⌋ + 1 for all even k ≥ 4.
Finally, at k = 4, Newton’s identities on χA with e1 = N = 2m, e2 = 0, 4 | e3 , 4 | e4
(Theorem 2.3(2)(a)) give Tr(A4 ) − N 4 = 4N e3 − 4e4 = 8me3 − 4e4 ≡ 0 (mod 16), i.e. 4 |
(s2 (Q) − (2m2 )2 ). For every a ≥ 3, applying (10) to the monic integer polynomial Q(w) ∈ Z[w]
a−1
gives s2a−1 (Q) ≡ s2a−2 (Q) (mod 2a−1 ) (with 2a−1 ≥ 4), while (2m2 )2
≡ (2m2 )2 ≡ 0 (mod 4).
a−1
a−1
By induction, s2a−1 (Q) − (2m2 )2
≡ s2 (Q) − (2m2 )2 ≡ 0 (mod 4); multiplying by 22
yields
a
a
v2 (Tr(A2 ) − N 2 ) ≥ 2a−1 + 2 = k/2 + 2 for every a ≥ 2.
Proof of (2)(b). Let N be odd and A ∈ SN (µ4 ). By Theorem 2.3(2)(b), χA (x) = (x − λ0 )Q(x) in
Z2 [x]P
with λ0 ≡ N (mod 2) and all N − 1 roots λ1 , . . . , λN −1 of Q satisfying v2 (λi ) ≥ 1/2, whence
−1 k
qk = N
i=1 λi ∈ Z2 satisfies v2 (qk ) ≥ ⌈k/2⌉ for every k ≥ 1.
 If k ≥ 3 is odd: v2 (λk0 − N k ) ≥ v2 (λ0 − N ) ≥ 1 and v2 (qk ) ≥ ⌈k/2⌉ ≥ 2, giving v2 ≥ 1.
 If k = 4: Newton’s identities on χA with e1 = N , e2 = 0, 2 | e3 , 4 | e4 (Theorem 2.3(2)(b))
give Tr(A4 ) − N 4 = 4N e3 − 4e4 ≡ 0 (mod 8), giving v2 ≥ 3.
 If k ≥ 6 is even: since λ0 and N are both odd, one of λ0 −N and λ0 +N is divisible by 4 and the
other by 2, so v2 (λ20 − N 2 ) ≥ 3, whence LTE gives v2 (λk0 − N k ) = v2 (λ20 − N 2 ) + v2 (k) − 1 ≥ 2 +
v2 (k). For every even k ≥ 6 with k ̸= 8, we already have v2 (qk ) ≥ k/2 ≥ 2+v2 (k) (direct check
at k = 6, 10, 12, 14, 16, and k/2 ≥ 2 + log2 k for k ≥ 16; Lean 4: gaussian odd crossover
checks the sharper bound k/2+1 ≥
2 (k) for all even k ≥ 6). At the sole remaining exponent
Q 2+v
−1
k = 8, define PQ (w) := 2−(N −1) N
(2w
− λ2i ) ∈ Z2 [w] (monic since v2 (λ2i ) ≥ 1). Because
i=1
λ0 and N are both odd, q2 = Tr(A2 ) − λ20 = N 2 − λ20 ≡ 0 (mod 8), so s1 (PQ ) = q2 /2 ≡ 0
(mod 4) is even; by Frobenius modulo 2 on Z2 [w], s4 (PQ ) ≡ s1 (PQ )4 ≡ 0 (mod 2), whence
q8 = 16s4 (PQ ) ≡ 0 (mod 32), i.e. v2 (q8 ) ≥ 5 = 2 + v2 (8).

12


2
Finally, the 3 × 3 single-i-edge matrix has χA (x) = x3 − 3x2√+ 2 = (x
√ − 1)(x − 2xk − 2) k(Lean 4:
gaussian n3
factorization),
whose roots {1, 1 + 3, 1 − 3} give Tr(A ) − 3 = (1 −
√ witness
√ k
k
k
3 ) + (1 + 3) + (1 − 3) with exact valuations 1 (k odd), 3 (k = 4), and 3 = 2 + v2 (k) (k ≡ 2
(mod 4)).

6

Self-Contained Quartic (r = 4) and 2-Adic Lattice Obstructions
for Real Equiangular Lines

We now apply Theorems 2.3 and 4.1 to derive finite-dimensional upper bounds on Nα (d) that strictly
improve both the Cauchy–Schwarz and Rayleigh second-moment bounds as well as the mod-12 /
mod-24 cubic-trace filters. To keep the paper completely self-contained, we first record the three
elementary spectral tools we use.
Proposition 6.1 (Self-Contained Second-Moment and Monotonicity Tools). Let µ > 2 be a totally
real algebraicPinteger of degree m = [Q(µ) : Q] ≥ 1 with minimal polynomial Qµ ∈ Z[x] and power
sums Tj := σ σ(µ)j ∈ Z (j ≥ 1). Suppose A ∈ SN (µ2 ) realizes N > d equiangular lines in Rd
at angle α = 1/(µ − 1), so µ is an eigenvalue of A of exact multiplicity ℓ ≥ N − d ≥ 1. Set
r := N − mℓ ≥ 0, S1 := N − ℓT1 , and S2 := N 2 − ℓT2 . Then:
1. Forbidden-Gap Monotonicity: If no realization at angle α exists with N0 lines in Rd , then
Nα (d) ≤ N0 − 1.
2. Galois Cauchy–Schwarz: Fµ (N, ℓ) := rS2 − S12 ≥ 0 (and if r = 0, S1 = S2 = 0).
3. Galois–Rayleigh upper-moment bound: If r ≥ 2, then
Eµ (N, ℓ) := r(r − 1)µ2 − 2(r − 1)S1 µ + S12 − S2 ≥ 0.
4. 2-Adic Newton lattice on the remainder polynomial: Whenever Qµ (x) ∈ 2m Z[x/2],
the monic integer remainder polynomial f (x) := χA (x)/Qµ (x)ℓ = xr − e1 xr−1 + e2 xr−2 − · · · +
(−1)r er ∈ Z[x] satisfies e1 = S1 , e2 = (S12 − S2 )/2, and
(
2j | ej
∀ 1 ≤ j ≤ r if N is even,
(17)
j−1
2
| ej ∀ 1 ≤ j ≤ r if N is odd.
Proof. (1) Deleting any single line from a system of N > N0 equiangular lines in Rd at angle α
yields N − 1 lines at the same angle; iterating down to N0 yields
Since Qℓµ | χA ,
P a contradiction.
P (2)
2
the r remaining real eigenvalues λ1 , . . . , λr ≤ µ of A have
λi = S1 and
λi = S2 ; Cauchy–
P
2 ≤ rS . (3) Set y := µ − λ ≥ 0 (i = 1, . . . , r). Then
Schwarz
gives
S
y
=
rµ − S1 ≥ 0 and
2
i
i P
i
1
P 2
P 2
P 2 P
2
2
2
yi = rµ −2S1 µ+S2 . Because yi ≥ 0, we have yi ≤ ( yi ) , i.e. ( yi ) − yi = Eµ (N, ℓ) ≥ 0.
(4) Since Qµ ∈ 2m Z[x/2], all mℓ roots of Qℓµ in Q2 satisfy v2 (β) ≥ 1. By Theorem 2.3(1), all r roots
of f = χA /Qℓµ satisfy v2 (λ) ≥ 1 when N is even, and at most one root of f has v2 (λ) = 0 (with
the other r − 1 satisfying v2 ≥ 1) when N is odd. Expressing ej as the j-th elementary symmetric
polynomial in the roots of f yields (17).
When r = 4, f (x) = x4 − e1 x3 + e2 x2 − e3 x + e4 ∈ Z[x] has two unknown integers (e3 , e4 ) once
(e1 , e2 ) = (S1 , (S12 − S2 )/2) are fixed. Setting b = −e1 , c = e2 , d = −e3 , e = e4 , a monic real
quartic has four real roots (counting multiplicity) all ≤ µ only if: (i) f ′ (x) = 4x3 + 3bx2 + 2cx + d
has three real roots ≤ µ, forcing disc(f ′ ) = −432e23 + (432e1 e2 − 108e31 )e3 + (36e21 e22 − 128e32 ) ≥ 0
and f ′ (µ) ≥ 0; (ii) the quartic discriminant satisfies ∆4 (b, c, d, e) ≥ 0 together with the standard
real-root signs P = 8c − 3b2 ≤ 0 and D = 64e − 16c2 + 16b2 c − 16bd − 3b4 ≤ 0; (iii) f (µ) ≥ 0; and
(iv) (e3 , e4 ) lies in the 2-adic Newton lattice (17) (8 | e3 , 16 | e4 for even N ; 4 | e3 , 8 | e4 for odd N )
and satisfies the exact trace tower of Theorem 4.1. Notice that (17) thins the (e3 , e4 ) lattice by a
factor of 128× for even N (and 32× for odd N ).
13


Theorem 6.2 (Beyond-Rayleigh and Beyond-Mod-24 Quartic (r = 4) Equiangular Line Bounds).
Combining Proposition 6.1, exact quartic real-rootedness, the 2-adic Newton lattice (17), and Theorem 4.1 yields the following unconditional finite-dimensional exclusions, each strictly passing both
Fµ > 0 and Eµ > 0:
√
√
1. Icosahedral angle α = 1/ 5 (D5 , µ = 1 + 5, Q5 (y) = y 2 − 2y − 4) at d = 6: At
d = 6, N0 = 8 (ℓ = 2, r = 4, S1 = 4, S2 = 40, e1 = 4, e2 = −12), both Fµ = 144 > 0 and
Eµ > 0 pass strictly, and higher
multiplicities ℓ′ ∈ {3, 4} fail. Exactly three integer quartics
√
have four real roots ≤ 1 + 5: (e3 , e4 ) ∈ {(−73, −84), (−72, −81), (−71, −78)}. The unique
candidate surviving Tr(A3 ) ≡ 83 (mod 12)—and even (mod 24)!—is (e3 , e4 ) = (−72, −81),
corresponding to
f (x) = x4 − 4x3 − 12x2 + 72x − 81 = (x − 3)2 (x2 + 2x − 9)
√
√
√
(roots {3, 3, −1 + 10, −1 − 10} ⊂ (−∞, 1 + 5]). However, e4 = −81 ̸≡ 0 (mod 16)
violates (17) (equivalently Tr(A4 )−84 = −3,388 ≡ 4 ̸≡ 0 (mod 64), violating Theorem 4.1(1)),
proving
N1/√5 (6) ≤ 7.
2. Cubic Chebyshev angle D7 (α = 1/(csc(π/14) − 1), Q7 (y) = y 3 − 4y 2 − 4y + 8) at
d = 14: At d = 14, N0 = 19 (ℓ = 5, r = 4, S1 = −1, S2 = 241, e1 = −1, e2 = −120), both
Fµ = 963 > 0 and Eµ > 0 pass strictly and ℓ′ = 6 fails. There is a unique real-rooted integer
quartic (e3 , e4 ) = (−658, −1032) (∆4 = 7,088), which violates both 4 | e3 (−658 ≡ 2 (mod 4))
and Tr(A3 ) ≡ 193 (mod 12) (−8,754 ≡ 6 (mod 12)), proving Nα(D7 ,1) (14) ≤ 18.
Proof. We give the full details for D5 at d = 6, N0 = 8 (T1 = 2, T2 = 12, T3 = 32, T4 = 112); the D7
case (d = 14, N0 = 19) is certified identically by our zero-float rational verifier and Lean 4. For N0 =
8, ℓ′ = 4 gives r′ = 0 and S2 = 64 − 48 = 16 ̸= 0, impossible; ℓ′ =√3 gives r′ =
√ 2, S1 = 2,
√ S2 = 28,
2 −2x−12 evaluates at µ = 1+ 5 to (6+2 5)−(2+2 5)−12 =
e1 = 2, e2 = −12, whose quadratic
x
√
√
−8 < 0 (so its largest root 1 + 13 > 1 + 5), impossible (Lean 4: d5 d6 n8 cs and higher ell).
Thus any realization at N0 = 8 has exact multiplicity ℓ = 2 and r = 4, with e1 = 4, e2 = −12. The
derivative discriminant disc(f ′ ) = −432e23 − 27,648e3 + 304,128 is strictly negative for all e3 ≤ −75
(Lean 4: d5 d6 n8 deriv disc lower), while f ′ (µ) ≥ 0 forces e3 ≤ 4µ3 − 12µ2 − 24µ < −67,
confining e3 ∈ [−74, −68]. For each e3 ∈ [−74, −68], the exact rational box e4 ∈ [⌈−(µ4 − 4µ3 −
12µ2 − e3 µ)⌉, ⌊(6144 + 64e3 )/64⌋] contains only three pairs with ∆4 ≥ 0: (−73, −84) (∆4 =
229), (−72, −81) (∆4 = 0), and (−71, −78) (∆4 = 2,597). The first and third fail both 8 | e3
and Tr(A3 ) ≡ 83 (mod 12) (Lean 4: d5 d6 n8 other two cands killed); the second factors as
(x−3)2 (x2 +2x−9) and passes Tr(A3 )−83 = −456 ≡ 0 (mod 24), yet fails both 16 | e4 (−81 is odd)
and 64 | (Tr(A4 ) − 84 ) (−3,388 ≡ 4 (mod 64), Lean 4: d5 d6 n8 unique mod24 survivor killed).
By Proposition 6.1(1), N1/√5 (6) ≤ 7.
For D7 at d = 14, N0 = 19 (Q7 (y) = y 3 −4y 2 −4y +8, T1 = 4, T2 = 24, T3 = 88, µ7 = csc(π/14) ∈
(4.49395, 4.49396)), higher multiplicity ℓ′ = 6 gives r′ = 1, S1 = 19−24 = −5, and S2 = 361−144 =
217 ̸= (−5)2 , impossible. Thus ℓ = 5, r = 4, e1 = S1 = −1, S2 = 241, and e2 = (1 − 241)/2 = −120.
The derivative discriminant disc(f ′ ) = −432e23 + 51,948e3 + 221,702,400 ≥ 0 forces e3 ≥ −659, while
f ′ (µ7 ) = 4µ37 + 3µ27 − 240µ7 − e3 ≥ 0 forces e3 ≤ −655. Scanning the five integers e3 ∈ [−659, −655]
over the exact box e4 ∈ [⌈−(µ47 +µ37 −120µ27 −e3 µ7 )⌉, ⌊(16·1202 +16·120−16e3 +3)/64⌋] leaves a single
pair with ∆4 ≥ 0, namely (e3 , e4 ) = (−658, −1032) (∆4 = 7,088). Since −658 ≡ 2 ̸≡ 0 (mod 4), this
candidate violates (17) (and also Tr(A3 ) − 193 = 5 · 88 + ((−1)3 − 3(−1)(−120) + 3(−658)) − 193 =
−8,754 ≡ 6 ̸≡ 0 (mod 12); Lean 4: d7 d14 n19 quartic kill), proving Nα(D7 ,1) (14) ≤ 18.

7

Summary of Arithmetic Laws, Verification, and Open Problems

Table 1 summarizes the unified p-adic Newton polygons and trace towers across µ2 , µ4 , and µp , and
Figure 1 visualizes the three main themes of the paper: (a) the exact Newton polygons highlighting
14


Table 1: Unified p-adic Newton polygons and exact trace-tower laws across real (µ2 ), Gaussian (µ4 ),
Eisenstein (µ3 ), and general odd-prime cyclotomic (µp ) Hermitian shifted Seidel matrices.
Family

Ring / Prime π

B mod π

Newton Polygon (pq | N )

Newton Polygon (pq ∤ N )

Trace Valuation vpq (Tr(Ak ) − N k ) (k ≥ 3)

Real µ2
Gaussian µ4
Eisenstein µ3
Cyclotomic µp

Z, π = 2
Z[i], π = 1 − i
Z[ω], π = 1 − ω
Z[ζp ], π = 1 − ζp

Symm. (F2 )
Symm. (F2 )
Antisymm. (F3 )
Antisymm. (Fp )

All N roots: v2 ≥ 1
All N roots: v2 ≥ 1/2
v3 ≥ 1/3, defect ≤ 1/2
vπ+ ≥ 1/3, defect ≤ 1/2

1 unit (≡ N mod 4); N −1: v2 ≥ 1
1 unit; N −1: v2 ≥ 1/2
1 unit; N −1: v3 ≥ 1/2
1 unit; N −1: vπ+ ≥ 1/2

Even: k + 2 · 1k=2a ; Odd: 2 + v2 (k) (exact ∀k)
Even: ≥ ⌊k/2⌋+1+1k=2a ; Odd: ≥ 1 / 3 (k=4) / 2+v2 (k)
3 | N : ≥ ⌊k/3⌋+1; 3 ∤ N : = 1 + v3 (k) (exact ∀k)
vπ+ (ej (A)) ≥ ⌈(j − 1)/2⌉ (∀N, j)

25

4
3
2
1

0

1

2

3

4

5

Coefficient index j in χA(x) = ∑(−1)jejxN − j

−77

a

20
15

−78

Witt 2 spikes
(+2 locked parity)
a

10
5

Antisymmetry break (3, 1):
min slope 1/3, defect ≤ 1/2

0

Real (N even): k + 2 ⋅ 1k = 2
Gaussian (N even): ⌊k/2⌋ + 1 (+1 at 2a)
Eisenstein (3 ∣ N): ⌊k/3⌋ + 1 (v3)
Real (N odd): 2 + v2(k)
Gaussian (N odd): crossover at k = 4

Quartic constant term e4

Exact p-adic valuation vp

Lower valuation envelope vp(ej)

5

(c) D5 (α = 1/√ 5 ), d = 6, N0 = 8 (r = 4 Kill)

(b) Exact p-Adic Trace Towers vp(gcd(Tr(A k) − N k))

(a) Exact p-Adic Newton Polygons (N = 6)
Real μ2 (N even): slope 1
Real μ2 (N odd): 0 then 1
Gaussian μ4 (N even): slope 1/2
Eisenstein μ3 (3 ∣ N): 1/3 then 1/2

6

−79

− − 81): passes mod 24!
Killed by e ≡ 15 (mod 16)
& Tr(A ) − 8 ≡ 4 (mod 64)
( 72,

4

4
4

−80
−81
−82

Real-rooted quartics ≤ 1 + √ 5
Newton 8 ∣ e3 (e3 = −72)
Newton 16 ∣ e4 (e4 = −80)
Nearest (8ℤ × 16ℤ) point (outside!)
Integer cands killed by mod 12
Unique mod-24 survivor (−72, − 81)

−83
−84

6

0

2.5

5.0

7.5

10.0

12.5

15.0

17.5

Moment exponent k

20.0

22.5

−85

−73.5

−73.0

−72.5

−72.0

Cubic coefficient e3

−71.5

−71.0

Figure 1: Visual summary of Theorems 2.3–6.2. (a) Lower p-adic Newton polygons at N = 6 for real
µ2 , Gaussian µ4 , and Eisenstein µ3 shifted Seidel matrices, highlighting the mod-3 antisymmetry
break at (3, 1) creating the slope-1/3 segment. (b) Exact trace-tower valuations vp (gcd(Tr(Ak ) −
N k )) (k = 3, . . . , 24), displaying the real even-N Witt 2a spikes (+2 locked parity) and the Gaussian
odd-N crossover dip
√ at k = 4. (c) Beyond-mod-24 quartic (r = 4) obstruction on the icosahedral
angle D5 (α = 1/ 5, d = 6, N0 = 8): the unique mod-24 survivor (−72, −81) misses the 2-adic
Newton lattice 8Z × 16Z, proving N1/√5 (6) ≤ 7.
the antisymmetry-driven slope-1/3 break in Eisenstein matrices, (b) the exact p-adic trace-tower
valuations for k = 3, . . . , 24 highlighting the Witt 2a spikes and the Gaussian k = 4 crossover, and
(c) the (e3 , e4 ) quartic-lattice kill of the unique mod-24 survivor (−72, −81) for D5 at d = 6, N0 = 8.
Our companion stdlib verifier scripts/verify seidel newton.py passes its own AST audit (0
float literals, 0 float() calls, 0 ast.Div operators) with 14,670 exact integer/rational assertions
across all 1,024 real 5 × 5 and 64 real 4 × 4 matrices, Newton polygons over Z, Z[i], Z[ω], Z[ζ5 ], all
real and complex trace towers and Book witnesses, and both quartic obstructions of Theorem 6.2,
backed by 6/6 adversarial pytest tests and 36/36 choice-free Lean 4.36.0 theorems.
Open Problems.
1. All-k analytical sharpness for 3 | N Eisenstein and even-N Gaussian trace towers:
Theorem 5.1 proves the universal lower bounds v3 ≥ ⌊k/3⌋ + 1 (3 | N Eisenstein) and v2 ≥
⌊k/2⌋ + 1 + 1k=2a (2 | N Gaussian) for all k ≥ 3, and verifies exact equality up to k = 60 and
k = 16 respectively. Can one prove analytical all-k sharpness for these two complex families
by constructing a complex analogue of the disjoint path family Mt = P2t+1 ⊔ P2t−1 ?
2. Higher-order Greaves–Yatsyna congruence classes over Z[i] and Z[ω]: Greaves and
Yatsyna [9] and Greaves and Phan [6] counted the exact number of congruence classes of real
e−2
e−2
Seidel characteristic polynomials modulo 2e (2( 2 ) for even N , 2( 2 )+1 for odd N ). What
is the analogous exact count of congruence classes of χA (x) (mod 2e ) over SN (µ4 ) and χA (x)
(mod 3e ) over SN (µ3 )?
3. Composite root-of-unity phases µ6 and µ2p : When q = 6, Z[ζ6 ] = Z[ω] has unramified
prime 2 and ramified prime 3, mixing both real µ2 and Eisenstein µ3 phases. Determining
the joint (2, 3)-adic Newton constraints for SN (µ6 ) would directly inform complex equiangular
line bounds in Cd at sixth-root phases [7].
15


References
[1] V. I. Arnold. Matrix Euler congruences. Izvestiya: Mathematics, 70(6):1101–1112, 2006.
[2] Igor Balla, Felix Dräxler, Peter Keevash, and Benny Sudakov. Equiangular lines and spherical codes in
Euclidean space. Inventiones Mathematicae, 211(1):179–212, 2018.
[3] Bernhard G. Bodmann and Helen J. Elwood. Complex equiangular Parseval frames and Seidel matrices
containing pth roots of unity. Proceedings of the American Mathematical Society, 138(12):4387–4404,
2010.
[4] Boris Bukh. Bounds on equiangular lines and on related spherical codes. SIAM Journal on Discrete
Mathematics, 30(1):549–554, 2016.
[5] Gary Greaves, Jacobus H. Koolen, Akihiro Munemasa, and Ferenc Szöllősi. Equiangular lines in Euclidean spaces. Journal of Combinatorial Theory, Series A, 138:208–235, 2016.
[6] Gary R. W. Greaves and Huu An Phan. The characteristic polynomial of a Seidel matrix modulo powers
of 2. European Journal of Combinatorics, 120:103959, 2024.
[7] Gary R. W. Greaves, Sho Suda, and Kazuki Wajima. Complex equiangular lines and Seidel matrices.
Journal of Algebraic Combinatorics, 55:557–578, 2022.
[8] Gary R. W. Greaves, Jeven Syatriadi, and Pavlo Yatsyna. Equiangular lines in low dimensional Euclidean
spaces. Combinatorica, 41(6):839–872, 2021.
[9] Gary R. W. Greaves and Pavlo Yatsyna. On equiangular lines in 17 dimensions and the characteristic
polynomial of a Seidel matrix. Mathematics of Computation, 88(320):3041–3061, 2019.
[10] Zilin Jiang, Jonathan Tidor, Yuan Yao, Shengtong Zhang, and Yufei Zhao. Equiangular lines with a
fixed angle. Annals of Mathematics, 194(3):729–743, 2021.
[11] P. W. H. Lemmens and J. J. Seidel. Equiangular lines. Journal of Algebra, 24(3):494–512, 1973.
[12] Jürgen Neukirch. Algebraic Number Theory. Springer-Verlag, Berlin, 1999.
[13] J. J. Seidel. A survey of two-graphs. Colloquio Internazionale sulle Teorie Combinatorie (Rome, 1973),
Atti dei Convegni Lincei, 17:481–511, 1976.
[14] J. H. van Lint and J. J. Seidel. Equilateral point sets in elliptic geometry. Indagationes Mathematicae,
28:335–348, 1966.
[15] A. V. Zarelua. On congruences for the traces of powers of some matrices. Proceedings of the Steklov
Institute of Mathematics, 263:78–98, 2008.

16

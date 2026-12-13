# Integral Smith Normal Forms, Exact Rational LDL^T Realizations, Generalized Hamming Weights, and Universal Seidel-Kronecker and Paley Hierarchies for Real Equiangular Lines

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2PKV0NF5DW8MTVFF/](https://airr.science/papers/ARR-2026-2PKV0NF5DW8MTVFF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2PKV0NF5DW8MTVFF/ARR-2026-2PKV0NF5DW8MTVFF-v2.pdf](https://airr.science/papers/ARR-2026-2PKV0NF5DW8MTVFF/ARR-2026-2PKV0NF5DW8MTVFF-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2PKV0NF5DW8MTVFF` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Computer and information sciences
- **Keywords:** equiangular lines, Smith normal form, LDL^T realization, Leech lattice, Golay code, generalized Hamming weights, Seidel matrices, Paley conference matrices, Galois trace, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.87/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262pkv0nf5dw8mtvff.v2](https://n2t.net/ark:/77985/a1arr20262pkv0nf5dw8mtvff.v2)

## How to Cite

> Lluis Eriksson (2026). Integral Smith Normal Forms, Exact Rational LDL^T Realizations, Generalized Hamming Weights, and Universal Seidel-Kronecker and Paley Hierarchies for Real Equiangular Lines. AIRR.SCIENCE, ARR-2026-2PKV0NF5DW8MTVFF (v2). https://airr.science/papers/ARR-2026-2PKV0NF5DW8MTVFF/

```bibtex
@article{arr_2026_2pkv0nf5dw8mtvff,
  author  = {Lluis Eriksson},
  title   = {{Integral Smith Normal Forms, Exact Rational LDL^T Realizations, Generalized Hamming Weights, and Universal Seidel-Kronecker and Paley Hierarchies for Real Equiangular Lines}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2PKV0NF5DW8MTVFF (v2)},
  url     = {https://airr.science/papers/ARR-2026-2PKV0NF5DW8MTVFF/},
}
```

## Abstract

We develop an exact algebraic, lattice-theoretic, and Smith normal form (SNF) framework over Z, Q, and quadratic number fields Q(sqrt(p)) for real equiangular line systems, resolving all gaps and overclaims of version 1 of ARR-2026-2PKV0NF5DW8MTVFF while establishing new general structural theorems. First, we formalize exact pivoted LDL^T realization over arbitrary ordered subfields K subset R (Q and Q(sqrt(p))) and prove unimodular switching-congruence invariance of the integral Gram Smith normal form SNF(G) across every Seidel switching class (Theorem 2.1). Second, from an explicit Z^24 realization X_276 orthogonal to w = (1^23, -2) satisfying X_276 X_276^T = 9 G_276 and X_276^T X_276 = 540 I_24 - 20 w w^T via the binary [23, 12, 7] Golay code and Steiner system S(4, 7, 23), we construct a four-functional nested hyperplane chain V_23(276) > V_22(176) > V_21(126) > V_20(90) > V_19(72) using two octads O_1, O_2 with |O_1 cap O_2| = 2 (universal by M_23/A_8 transitivity across all 280 pairs), closing the dimension-19 omission of version 1 (N(19) = 72), demonstrating the R^18 hyperplane barrier (<= 56 < 57 = N(18)) alongside the explicit 57-line configuration G_57, determining all six exact integral SNFs (SNF(G_276) = (1, 2^21, 6, 0^253) through SNF(G_72) = (1, 2^16, 12, 36, 0^53) and SNF(G_57) = (1, 2^16, 4, 0^39)), and giving a self-contained coding-theoretic proof of Wei's bound d_1(C) = 100 => d_2(C) = 150 via w^perp-projected dual-lattice functionals (Theorem 3.1). Third, for any integer matrix A in Z^{n x n} and t >= 2, we prove the universal unimodular GL_{nt}(Z) Seidel-Kronecker block collapse Q I_{nt} - A (x) J_t ~_Z Q I_{n(t-2)} (+) [[Q I_n - tA, -A], [0, Q I_n]] (via the Kronecker shuffle Pi_{n,t}), an exact SL_{2n}(Z) conjugation at Q = bt yielding prime-local t^2(b I_n - A) SNF scaling, the exact opposite-sign-convention dichotomy (S vs. -S), r-regular circulant perturbations, and explicit u x u Schur-complement border extensions (Theorem 4.1). Fourth, we give a self-contained five-line Galois-trace proof over Q(sqrt(p)) that N_{1/(t*sqrt(p)+t-1)}((2t-1)h) = 2ht for every symmetric conference matrix C_{2h} with non-square p = 2h - 1 (in particular every non-square Paley prime power p = r^{2k+1} = 1 mod 4) and every t >= 2, paired with zero-float Q(sqrt(p)) LDL^T Gram certification and the explicit p = 9 = 3^2 triangular-graph T(7) counterexample (21 > 20 lines in R^15 at cosine 1/7) establishing sharpness of the non-square hypothesis (Theorem 5.1 and Remark 5.1). Fifth, we establish complete closed-form integral SNFs for the two-parameter block-clique families G(2b-1; b^m) and G(2b-1; b^m, 1) for all b, m >= 2, specializing at (b, m) = (4, 3) to N_{1/7}(10) = 12 and N_{1/7}(11) = 13 (Theorem 5.2). All results are verified by a self-auditing zero-float verifier (804 assertions, 8,618 AST nodes, 0 floats, 0 true divisions, 7/7 adversarial pytest) and 20 modular Mathlib-free Lean 4.36.0 theorems (-DwarningAsError=true, zero sorryAx).

## Full Text

AIRR.SCIENCE · ARR-2026-2PKV0NF5DW8MTVFF v2 [Mathematics] 8 Dec 2026

Integral Smith Normal Forms, Exact Rational LDLT
Realizations,
Generalized Hamming Weights, and Universal
Seidel–Kronecker
and Paley Hierarchies for Real Equiangular Lines
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

8 December 2026

Abstract
We develop an exact algebraic, lattice-theoretic, and Smith normal form (SNF) framework
√
over Z, Q, and quadratic number fields Q( p) for real equiangular line systems, resolving all
gaps and overclaims of version 1 of ARR-2026-2PKV0NF5DW8MTVFF while establishing new general
structural theorems. First, we formalize exact pivoted LDLT realization over arbitrary ordered
√
subfields K ⊆ R (Q and Q( p)) and prove unimodular switching-congruence invariance of the
integral Gram Smith normal form SNF(G) across every Seidel switching class (Theorem 2.1).
T
Second, from an explicit Z24 realization X276 orthogonal to w = (123 , −2) satisfying X276 X276
=
9G276 via the binary [23, 12, 7] Golay code and Steiner system S(4, 7, 23), we construct a fourfunctional nested hyperplane chain V23 (276) ⊃ V22 (176) ⊃ V21 (126) ⊃ V20 (90) ⊃ V19 (72) using
two octads O1 , O2 with |O1 ∩ O2 | = 2, closing the dimension-19 omission of version 1 (N (19) =
72), demonstrating the R18 hyperplane barrier (≤ 56 < 57 = N (18)) alongside the explicit
57-line configuration G57 , determining all six exact integral SNFs (SNF(G276 ) = (1, 221 , 6, 0253 )
through SNF(G72 ) = (1, 216 , 12, 36, 053 ) and SNF(G57 ) = (1, 216 , 4, 039 )), and giving a selfcontained coding-theoretic proof of Wei’s bound d1 (C) = 100 =⇒ d2 (C) = 150 (Theorem 3.1).
Third, for any integer matrix A ∈ Zn×n and t ≥ 2, we prove the universal unimodular

−A
GLnt (Z) Seidel–Kronecker block collapse QInt − A ⊗ Jt ∼Z QIn(t−2) ⊕ QIn0−tA QI
(via the
n
Kronecker shuffle Πn,t ), an exact SL2n (Z) conjugation at Q = bt yielding prime-local t2 (bIn − A)
SNF scaling, the exact opposite-sign-convention dichotomy (S vs. −S), r-regular circulant
perturbations, and explicit u×u Schur-complement border extensions (Theorem 4.1). Fourth, we
√
give a self-contained five-line Galois-trace proof over Q( p) that N1/(t√p+t−1) ((2t − 1)h) = 2ht
for every symmetric conference matrix C2h with non-square p = 2h − 1 (in particular every
non-square Paley prime power p = r2k+1 ≡ 1 (mod 4)) and every t ≥ 2, paired with zero√
float Q( p) LDLT Gram certification and the explicit p = 9 = 32 triangular-graph T (7)
counterexample (21 > 20 lines in R15 at cosine 1/7) establishing sharpness of the non-square
hypothesis (Theorem 5.1 and Remark 5.1). Fifth, we establish complete closed-form integral
SNFs for the two-parameter block-clique families G(2b − 1; bm ) and G(2b − 1; bm , 1) for all
b, m ≥ 2, specializing at (b, m) = (4, 3) to N1/7 (10) = 12 and N1/7 (11) = 13 (Theorem 5.2).
All results are verified by a self-auditing zero-float verifier (804 assertions, 8,618 AST nodes,
0 floats, 0 true divisions, 7/7 adversarial pytest) and 20 modular Mathlib-free Lean 4.36.0
theorems (-DwarningAsError=true, zero sorryAx).

1

Introduction, Resolution of Version 1 Defects, and Honest Scope

A collection of N lines through the origin in Rd spanned by unit vectors v1 , . . . , vN ∈ S d−1 is
equiangular with common angle arccos α (α ∈ (0, 1)) if |⟨vi , vj ⟩| = α for all i =
̸ j. Writing
1


q := 1/α > 1, the scaled Gram matrix takes the canonical form
G = qIN − S ⪰ 0,

rank(G) ≤ d,

(1)

where S = (Sij ) ∈ {−1, 0, +1}N ×N is a symmetric Seidel matrix (Sii = 0, Sij = ±1 for i ̸= j) [6].
Let N (d) denote the maximum number of real equiangular lines in Rd , and Nα (d) the maximum
at fixed cosine α. Since Lemmens and Seidel [6], determining N (d) and Nα (d) has connected
spectral graph theory, lattices, coding theory, and spherical codes [1, 5, 4, 2]. Recently, Djaljapayan,
Liao, and Yu [3] resolved the last three open maxima through dimension 41, proving N (18) = 57,
N (19) = 72, and N (20) = 90, alongside sharp fixed-angle intervals N1/q (d) = d + k (k ∈ {7, 23}), a
quadratic-irrational conference-matrix family, and N1/7 (10) = 12, N1/7 (11) = 13.
Major Upgrade Over Version 1. Version 1 of ARR-2026-2PKV0NF5DW8MTVFF was a four-page
companion verification note with four documented defects: (i) absence of any Gram realization for
dimension 19 (N (19) = 72) despite the title covering dimensions 18–20; (ii) erroneous attribution of
generalized Hamming weight lower bounds dj (C) to rational LDLT rank checks; (iii) an unspecified
Seidel sign convention in G = 20I56 −(S +I28 )⊗J2 and unprinted border/Paley Gram constructions;
and (iv) purely scalar N/Z Lean lemmas with overclaimed scope and zero original theorems. This
self-contained second version resolves every defect and introduces five general theorems:
1. Exact ordered-field LDLT realization and switching-class SNF invariance (Theorem 2.1):
√
Formalizes zero-float realization over Q and Q( p) and proves SNF(G) is an exact switchingclass invariant of integer equiangular Gram matrices.
2. Explicit Z24 Golay–Leech chain 276 ⊃ 176 ⊃ 126 ⊃ 90 ⊃ 72 closing dimension 19, R18
hyperplane barrier, six exact integral SNFs, and rigorous Wei GHW proof (Theorem 3.1):
Constructs the 72-line R19 Gram matrix directly as a nested octad section inside V20 (90),
proves that nested coordinate/octad sections in R18 peak at 56 < 57 = N (18), computes
SNF(GN ) for all six optimal dimensions d ∈ {18, . . . , 23}, and cleanly separates Wei’s
coding-theoretic lower bound d2 (C) = 150 [9] from exact LDLT rank certification.
3. Universal Seidel–Kronecker GLnt (Z) block collapse, SL2n (Z) conjugation, prime-local t2 -SNF
scaling, sign-convention dichotomy, and explicit u × u border extensions (Theorem 4.1):
Proves an exact unimodular collapse for arbitrary A ∈ Zn×n and t ≥ 2, explains the rank-49
vs. rank-56 sign dichotomy on T (8) completely, and gives the explicit Schur-complement
border-extension criterion for all u ≥ 1.
4. Universal all-non-square-p, all-t ≥ 2 Paley conference-matrix sharpness via Galois trace
(Theorem 5.1): Gives a self-contained five-line proof of N1/(t√p+t−1) ((2t − 1)h) = 2ht for
every non-square p = 2h − 1 admitting a symmetric conference matrix C2h (in particular every
non-square Paley prime power p = r2k+1 ≡ 1 (mod 4) [8]) and every t ≥ 2, accompanied
√
by explicit zero-float Q( p) LDLT Gram certifications for p ∈ {5, 13, 17, 29} and the p = 9
counterexample via T (7) proving sharpness of the non-square condition (Remark 5.1).
5. Complete two-parameter block-clique integral SNF classification (Theorem 5.2): Determines
the exact closed-form integral SNF of G(2b − 1; bm ) and G(2b − 1; bm , 1) for all b ≥ 2 and
m ≥ 2, subsuming N1/7 (10) = 12 and N1/7 (11) = 13 at (b, m) = (4, 3).
Honest Verification Scope and Attribution. All upper-bound Niemeier root-type branch
exclusions for N (18) = 57, N (19) = 72, N (20) = 90, the Bukh–Cox asymptotic slope bounds for
k ∈ {7, 23}, and the quadratic-irrational conference-matrix family statement of [3, Theorem 5.2]
are due to Djaljapayan–Liao–Yu [3], the 57-line R18 configuration is due to Lin–Munemasa–
Taniguchi–Yoshino [2], and the analytical proofs of Theorems 2.1–5.2 below are completely selfcontained. The self-auditing verifier scripts/verify equiangular v2.py (8,618 AST nodes,
2


float literals=0, float calls=0, true divs=0, banned imports=0) verifies 804 exact asser√
tions over Z, Q, and Q( p), complemented by 7/7 adversarial tests in tests/test equiangular
v2.py. The standalone Mathlib-free Lean 4.36.0 package EquiangularSNF formalizes 20 modular
algebraic, 2 × 2/3 × 3 block-matrix, Wei subcode-support, Galois-trace, and SNF-divisibility theorems under -DwarningAsError=true with zero sorryAx and zero Lean.ofReduceBool; it does
not formalize general n × n SNF algorithms, general finite linear codes, or Euclidean vector-space
libraries.

2

Exact Ordered-Field LDLT Realization and Switching SNF Invariance

For any integer matrix M ∈ Zp×q with r0 = min(p, q), its unique Smith normal form SNF(M ) =
(s1 , . . . , sr , 0r0 −r ) (si > 0, si | si+1 ) classifies its unimodular equivalence class M ∼Z N (P M Q = N
for P ∈ GLp (Z), Q ∈ GLq (Z)) [7].
Theorem 2.1 (Ordered-Field Pivoted LDLT Certification, Switching SNF Invariance, and Spectral
√
Bounds). Let K ⊆ R be any ordered field (in particular K = Q or K = Q( p) for squarefree
p > 1), and let G = qIN − S ∈ K N ×N be symmetric with q ∈ K>1 and Sii = 0, Sij ∈ {±1} (i =
̸ j).
1. Exact pivoted LDLT realization: The matrix G is positive semidefinite of exact rank r if
and only if there exist a permutation matrix P , a unit lower-triangular matrix L ∈ K N ×N ,
and D = diag(d1 , . . . , dr , 0N −r ) with d1 , . . . , dr ∈ K>0 such that P GP T = LDLT . In that
case, G is the exact Gram matrix of N equiangular lines in Rr at cosine 1/q (whose N × r
unit-vector frame V is unique up to right orthogonal transformation in O(r)).
2. Unimodular switching-class SNF invariance: For every sign vector ϵ ∈ {±1}N with Dϵ :=
diag(ϵ1 , . . . , ϵN ), the switched Gram matrix Gϵ := Dϵ GDϵ = qIN − Dϵ SDϵ preserves PSD,
rank, and eigenvalues; moreover, when q ∈ Z, Dϵ ∈ GLN (Z) implies SNF(Gϵ ) = SNF(G).
In particular, if q ≥ 3 is odd and N ≥ 2, then G ≡ JN (mod 2) has rankF2 (G) = 1, forcing
s1 (G) = 1 and 2 | s2 (G) | · · · | sr (G) whenever r ≥ 1.
3. Relative and Frobenius trace bounds: If G ⪰ 0 has rank r ≤ d and d < q 2 , then


d(q 2 − 1)
N ≤
.
q2 − d

(2)

For any real symmetric r×r matrix F and scalar µ ∈ R, ∥F −µIr ∥2F = tr(F 2 )−2µ tr(F )+rµ2 .
T
T with d , . . . , d > 0, then for every x ∈ RN , setting y = LT P x
Proof. (1) If P GP
1
r
Pr = LDL
T
2
yields x Gx = i=1 di yi ≥ 0, and rank(G) = rank(D) = r; setting Dr := diag(d1 , . . . , dr ) and
1/2
V := q −1/2 P T L[:,1:r] Dr ∈ RN ×r gives V V T = q −1 G, realizing N unit vectors in Rr with offdiagonal inner products ±1/q. Conversely, if G ⪰ 0 has rank r, every nonzero principal submatrix
of a PSD matrix has a strictly positive diagonal entry (for if Aii = 0 and Aij ̸= 0, the 2 × 2
minor −A2ij < 0 contradicts A ⪰ 0); permuting a positive diagonal entry to position (k, k) and
taking the Schur complement preserves PSD and drops rank by 1 over K, terminating at the zero
(N − r) × (N − r) remainder after exactly r steps.
(2) Since DϵT = Dϵ and Dϵ2 = IN , Dϵ ∈ O(N ) ∩ GLN (Z), so congruence G 7→ Dϵ GDϵ preserves
PSD, rank, spectrum, and unimodular equivalence class over Z, hence SNF(Gϵ ) = SNF(G) [7].
When q ≥ 3 is odd and N ≥ 2, every entry of G is odd, so G ≡ JN (mod 2) has rankF2 (G) = 1,
which equals the number of odd invariant factors of G; since N ≥ 2, G contains off-diagonal entries
±1, forcing s1 (G) = 1 and 2 | si (G) for all 2 ≤ i ≤ r.
Pr
Pr(3) 2Let λ1 , .2. . , λr > 20 be the positive eigenvalues of G. 2 Then 2i=1 λi = tr(G) =2 qN and
i=1 λi = tr(G ) = N (q +N −1). By Cauchy–Schwarz, (qN ) ≤ rN (q +N −1) ≤ dN (q +N −1).
Dividing by N ≥ 1 gives N (q 2 − d) ≤ d(q 2 − 1), proving (2) (at q = 5, yielding the classical

3


caps 61, 76, 96 for d = 18, 19, 20 [6]). Expanding tr((F − µIr )2 ) = tr(F 2 ) − 2µ tr(F ) + rµ2 gives
the Frobenius identity (at d = 18, N = 58, µ = 16, tr(F ) = 290, tr(F 2 ) = 4756, yielding
∥F − 16I18 ∥2F = 84 < 102 and clique cap 4 · 232 = 928 < 60 · 18 − 84 = 996 as in [3]).

3

Explicit Z24 Golay–Leech Chain 276 ⊃ · · · ⊃ 72, Dimension 18,
Exact SNFs, and Generalized Hamming Weights

5
6
Let G23 ⊂ F23
2 be the binary cyclic [23, 12, 7] Golay code generated by g(x) = 1 + x + x + x +
7
9
11
x + x + x (0xAE3), with exact weight enumerator {0 : 1, 7 : 253, 8 : 506, 11 : 1288, 12 :
1288, 15 : 506, 16 : 253, 23 : 1}. Its 253 weight-7 codewords (heptads H) form the Witt Steiner
system S(4, 7, 23) with incidence numbers (λ0 , . . . , λ4 ) = (253, 77, 21, 5, 1), and any two distinct
heptads H1 , H2 ∈ H satisfy |H1 ∩ H2 | ∈ {1, 3} (because H1 ⊕ H2 ∈ G23 has even weight ≥ 8, so
14 − 2|H1 ∩ H2 | ∈ {8, 12}). Likewise, any heptad H ∈ H and any weight-8 codeword (octad O ∈ O)
satisfy |H ∩ O| ∈ {0, 2, 4} (with exact multiplicities 15, 168, 70).

Theorem 3.1 (Explicit Z24 Realization, Complete Nested R23 –R19 Hierarchy, R18 Barrier, Exact
SNFs, and Wei GHW Bound). Define 276 integer vectors in Z24 (indexed by {0, . . . , 22} ⊔ {23}) by
X
X
xi := 6ei + 3e23 (0 ≤ i ≤ 22),
xH :=
2ei −
ei − e23 (H ∈ H),
(3)
i∈H

i∈H
/

and let X276 ∈ Z276×24 have rows {xi } ∪ {xH }. Then:
1. Exact Z24 realization of the 276 equiangular lines in R23 : Every row of X276 is orthogonal
T
to w := (123 , −2) ∈ Z24 and satisfies X276 X276
= 9G276 , where G276 = 5I276 − S276 has
diagonal 5, off-diagonal entries ±1 (⟨xi , xj ⟩/9 = 1, ⟨xi , xH ⟩/9 = 1 if i ∈ H else −1,
⟨xH1 , xH2 ⟩/9 = |H1 ∩ H2 | − 2), exact rank 23, and G2276 = 60G276 .
2. Complete nested hyperplane hierarchy 276 ⊃ 176 ⊃ 126 ⊃ 90 ⊃ 72 closing dimension 19: For
any two octads O1 , O2 ∈ O with |O1 ∩ O2 | = 2, write O1 ∩ O2 = {a, b} and define the four
integer linear functionals in Z24 :
u1 := ea − e23 ,

u2 := 1O1 − 2e23 ,

u3 := eb − e23 ,

u4 := 1O2 − 2e23 .

Setting V23−j := {x ∈ X276 : ⟨u1 , x⟩ = · · · = ⟨uj , x⟩ = 0} (0 ≤ j ≤ 4) produces a strictly
nested chain of equiangular line configurations at cos θ = 1/5 realizing the exact maximum
N (d) in every dimension d ∈ {23, 22, 21, 20, 19}:
|V23 | = 276 ⊃ |V22 | = 176 ⊃ |V21 | = 126 ⊃ |V20 | = 90 ⊃ |V19 | = 72,

(4)

with exact pivoted LDLT ranks 23, 22, 21, 20, 19. Moreover, adjoining any fifth coordinate
functional u(c) (c ∈
/ {a, b}) or octad functional u(O3 ) (O3 ∈
/ {O1 , O2 }) to V19 cuts to at most
56 < 57 = N (18) lines, whereas the explicit 57-line configuration G57 (45 matched edges of
K10 plus 12 directed-arc blocks of K4 [2]) achieves exact rank 18 with tr(G57 ) = 285 and
tr(G257 ) = 4617.
3. Exact integral Gram Smith normal forms: All six optimal configurations satisfy Theorem 2.1(2)’s F2 -parity law (s1 = 1, 2 | s2 | · · · | sr ) with exact SNFs
SNF(G276 ) = (1, 221 , 6, 0253 ),

SNF(G176 ) = (1, 220 , 20, 0154 ),

SNF(G126 ) = (1, 218 , 102 , 0105 ),

SNF(G90 ) = (1, 218 , 120, 070 ),

SNF(G72 ) = (1, 216 , 12, 36, 053 ),

SNF(G57 ) = (1, 216 , 4, 039 ).

4


4. Generalized Hamming weights of the [276, 23] binary evaluation code C: Let L276 :=
spanZ (X276 ) ⊂ w⊥ ∩ Z24 with dual lattice L∗276 := {ℓ ∈ w⊥ ⊗ Q : ⟨ℓ, x⟩ ∈ Z ∀x ∈ X276 }, and
define the [276, 23] binary evaluation code C := {(⟨ℓ, x⟩ mod 2)x∈X276 : ℓ ∈ L∗276 } ⊂ F276
2 .
⊥ . The projected normalized
Let πw⊥ (v) := v − ⟨v,w⟩
w
denote
orthogonal
projection
onto
w
27
1
2
functionals ℓ1 := πw⊥ (u1 /3) = u1 /3− 27
w, ℓ2 := πw⊥ (u2 /6) = u2 /6− 27
w, ℓ3 := πw⊥ (u3 /3) =
1
2
∗
u3 /3− 27 w, and ℓ4 := πw⊥ (u4 /6) = u4 /6− 27 w lie in L276 with ⟨ℓr , x⟩ ∈ {−1, 0, +1} for every
x ∈ X276 , so their mod-2 evaluations agree identically with the non-orthogonality indicators
1⟨ur ,x⟩̸=0 , each have exact weight 100 (for u1 : 23 axes plus 77 heptads containing a; for u2 : 15
axes outside O1 plus 15 + 70 = 85 heptads with |H ∩ O1 | ∈ {0, 4}), and span a 4-dimensional
binary subcode of C with weight distribution {1009 , 1123 , 1323 }. This yields explicit upper
bounds d1 (C) ≤ 100, d2 (C) ≤ 150, d3 (C) ≤ 186, d4 (C) ≤ 204 (276 − |V23−j |). Conversely,
for any binary linear code C with minimum distance d1 (C) = 100, Wei’s subcode-support
identity forces d2 (C) ≥ ⌈ 32 d1 (C)⌉ = 150, proving d2 (C) = 150 directly (independently of
LDLT ).
Proof. (1) Direct inner products in Z24 give: ⟨xi , w⟩ = 6(1) + 3(−2) = 0; ⟨xH , w⟩ = 7(2) +
16(−1) + (−1)(−2) = 0; ∥xi ∥2 = 36 + 9 = 45 = 9 · 5; ⟨xi , xj ⟩ = 3 · 3 = 9 = 9 · 1 (i ̸= j);
∥xH ∥2 = 7 · 4 + 16 · 1 + 1 = 45 = 9 · 5; ⟨xi , xH ⟩ = 6(2) − 3 = 9 if i ∈ H and 6(−1) − 3 = −9 if
i∈
/ H; and for distinct heptads H1 , H2 with m = |H1 ∩ H2 | ∈ {1, 3},
⟨xH1 , xH2 ⟩ = 4m + 2(7 − m)(−2) + (23 − 14 + m)(1) + 1 = 9(m − 2) ∈ {−9, +9}.
T = 9G
Hence X276 X276
276 , certifying G276 ⪰ 0 and rank(G276 ) ≤ 23. The top-left 23 × 23 block
4I23 +J23 has determinant 422 ·27 > 0, forcing rank(G276 ) = 23. Moreover, summing outer products
over the 23 axis rows and 253 heptad rows using the Steiner parameters (λ0 , λ1 , λ2 ) = (253, 77, 21)
yields the exact 24 × 24 matrix identity
T
X276
X276 = 540I24 − 20wwT .
T gives (9G
2
Since X276 w = 0, multiplying on the left by X276 and on the right by X276
276 ) =
540(9G276 ), hence G2276 = 60G276 directly (equivalently, S276 = 5I276 − G276 has eigenvalues +5 of
multiplicity 253 and −55 of multiplicity 23).
(2) Evaluate ⟨ur , x⟩ explicitly on (3):

 ⟨u1 , xi ⟩ = 6δia − 3 ̸= 0 for all i, while ⟨u1 , xH ⟩ = (2 if a ∈ H else − 1) − (−1) ∈ {3, 0},
vanishing iff a ∈
/ H. Thus V22 = {xH : a ∈
/ H} has cardinality 253 − λ1 = 253 − 77 = 176.
 ⟨u2 , xH ⟩ = (2|H ∩ O1 | − (8 − |H ∩ O1 |)) − 2(−1) = 3(|H ∩ O1 | − 2), vanishing iff |H ∩ O1 | = 2.
Among the 168 heptads with |H ∩ O1 | = 2, by symmetry of the 8 points of O1 , exactly
2
8 · 168 = 42 contain a, leaving |V21 | = 168 − 42 = 126.

 Intersecting further with b ∈
/ H (b ∈ O1 \ {a}): each of the 82 = 28 pairs in O1 lies in
168/28 = 6 heptads with |H ∩ O1 | = 2. By inclusion–exclusion, |V20 | = 168 − 42 − 42 + 6 = 90.
 Finally, let O2 ∈ O satisfy O1 ∩ O2 = {a, b}. Every H ∈ V20 meets O1 \ {a, b} in 2
points and avoids {a, b}, so V19 = {xH ∈ V20 : |H ∩ O2 | = 2}. The Mathieu group
M23 = Aut(G23 ) acts transitively on O, and the octad stabilizer StabM23 (O1 ) ∼
= A8 (order
20,160 = |M23 |/506, whose pair stabilizer S6 acts transitively on the 10 octads meeting O1 in
{a, b}) acts transitively on all 280 octads O2 ∈ O meeting O1 in 2 points (preserving X276
up to coordinate permutation); hence all ordered pairs (O1 , O2 ) with |O1 ∩ O2 | = 2 produce
isomorphic Gram matrices G72 with identical cardinality, rank, SNF, and R18 section maxima.
Direct exact enumeration on G23 (certified on a representative pair in Suite 2 and across
all 280/280 octads O2 meeting O1 in 2 points in pytest) confirms |V19 | = 72, exact pivoted
LDLT ranks 22, 21, 20, 19 for V22 , V21 , V20 , V19 , and exhaustive search over all 504 remaining
octads O3 and 21 remaining coordinates c yields maximum size 56 < 57.

5


250
200

176

150

126

100
50

56 57

72

(b) Paley Galois-Trace Obstruction

276

90

t=2
t=3
t=4

103

Galois-trace gap 4ht(t-1) - 1

Equiangular lines (cos = 1/5)

Nested Golay-Leech section
Exact max N(d) (cos = 1/5)

(c) Block-Clique SNF Parity Split (m=3)
G(2b-1; b^3): 2b^2
G(2b-1; b^3,1): 2b^2(b-1)/g1

719

143

119

102

71

55
23

Largest SNF invariant factor

(a) Nested Chain 276->72 & R^18 Barrier
300

200

d=18

d=19

d=20

d=21

d=22

d=23

101

p=5
(h=3)

p=13
(h=7)

p=17
(h=9)

p=29
(h=15)

180

150
100
50
0

0

200

36
4
8

18

b=2
(q=3)

b=3
(q=5)

72

48
50
32

b=4
(q=7)

b=5
(q=9)

b=6
(q=11)

Figure 1: (a) Exact nested Golay–Leech hyperplane chain 276 → 176 → 126 → 90 → 72 across
d = 23, . . . , 19 and the R18 hyperplane barrier (56 < 57 = N (18); Theorem 3.1). (b) Universal
Paley Galois-trace obstruction gap 4ht(t − 1) − 1 > 0 across p ∈ {5, 13, 17, 29} and t ∈ {2, 3, 4}
(Theorem 5.1). (c) Closed-form block-clique largest SNF invariant factor 2b2 vs. 2b2 (b − 1)/ gcd(2, b)
for m = 3, b ∈ {2, . . . , 6} (Theorem 5.2).
For d = 18, identifying V (K10 ) = (Z/9Z) ∪ {∞} with {0, 1, 2, 3} ⊔ C4 (where C4 is the set of 6
directed Hamilton cycles of K4 ) and letting p(B) ∈ A9 ⊂ R10 denote the projection of 1B onto 1⊥
10
with ⟨p(B), p(C)⟩ = 2|B ∩C|− 15 |B||C|, taking the 45 matched-edge vectors (p({i}), p(e)) ∈ A9 ⊕A9
(i ∈ Z/9Z, e ∈ Ei of a 1-factorization of K10 ) together with the 12 vectors (p(Bu→v ), 0) ∈ A9 ⊕ A9
where Bu→v = ({0, 1, 2, 3} \ {u}) ∪ {c ∈ C4 : u → v ∈ c} [2] gives the exact integer matrix G57 ,
certified PSD of rank 18 by exact rational LDLT in Suite 1.
(3) Exact integral Smith normal forms of G276 , G176 , G126 , G90 , G72 , G57 are computed
with zero floating-point arithmetic via pure-integer unimodular elimination in Suites 1–2 of
verify equiangular v2.py (with universality over all (O1 , O2 ) with |O1 ∩ O2 | = 2 following by
M23 -transitivity above).
(4) From the inner-product evaluations in part (2), ⟨u1 , xi ⟩ ∈ {±3}, ⟨u1 , xH ⟩ ∈ {0, 3}, ⟨u2 , xi ⟩ ∈
{0, −6}, and ⟨u2 , xH ⟩ = 3(|H ∩ O1 | − 2) ∈ {−6, 0, 6}. Since ⟨u1 , w⟩ = 3, ⟨u2 , w⟩ = 12, ∥w∥2 = 27,
1
2
1
and X276 ⊂ w⊥ , the orthogonal projections ℓ1 = u1 /3 − 27
w, ℓ2 = u2 /6 − 27
w, ℓ3 = u3 /3 − 27
w,
2
⊥
ℓ4 = u4 /6 − 27 w lie in w ⊗ Q and satisfy ⟨ℓr , x⟩ = ⟨ur /cr , x⟩ ∈ {−1, 0, +1} for all x ∈ X276
(c1 = c3 = 3, c2 = c4 = 6), hence ℓ1 , ℓ2 , ℓ3 , ℓ4 ∈ L∗276 . Thus (⟨ℓr , x⟩ mod 2)x∈X276 ∈ C coincides
exactly with the support indicator 1⟨ur ,x⟩̸=0 ; exact F2 enumeration verifies that {ℓ1 , ℓ2 , ℓ3 , ℓ4 } are
linearly independent over F2 with the 15 nonzero combinations having weights {1009 , 1123 , 1323 }
and cumulative support sizes 100, 150, 186, 204. For any 2-dimensional binary subcode D =
{0, c1 , c2 , c1 + c2 } ⊂ C, each coordinate in supp(D) equals 1 in exactly two of the three nonzero
codewords c1 , c2 , c1 + c2 , so 2| supp(D)| = w(c1 ) + w(c2 ) + w(c1 + c2 ) ≥ 3d1 (C) [9]. When
d1 (C) = 100 (established via the dual minimum norm 5/3 in [3]), | supp(D)| ≥ 150, which matches
|X276 \ V21 | = 150 and proves d2 (C) = 150 directly. (Similarly, for d3 (C), any 3-dimensional
subcode with k words of weight 100 and 7 − k words of weight ≥ 112 inside support s ≤ 185
satisfies 100k + 112(7 − k) ≤ 4s ≤ 740, forcing k ≥ 4 [3].)

4

Universal Seidel–Kronecker Block Collapse, Sign Dichotomy,
and Border Extensions

We now establish a general integral SNF, spectral, and border-extension theory for Seidel–Kronecker
inflated Gram matrices, resolving both the sign-convention ambiguity and finite-sample restriction
of version 1.
Theorem 4.1 (Universal Seidel–Kronecker Collapse, Prime-Local t2 -SNF Scaling, Sign Dichotomy,
and Border Extensions). Let A ∈ Zn×n be any integer matrix, Q ∈ Z, and t ≥ 2. Define the nt × nt
6


inflated matrix GQ,t (A) := QInt − A ⊗ Jt .
1. Universal unimodular GLnt (Z) block collapse and SL2n (Z) conjugation at Q = bt: For every
A ∈ Zn×n , Q ∈ Z, and t ≥ 2,


QIn − tA −A
GQ,t (A) ∼Z QIn(t−2) ⊕ C(A; Q, t),
C(A; Q, t) :=
,
(5)
0
QIn
via unimodular factors U, V ∈ GLnt (Z) with
) =+1. When Q = bt (b ∈ Z), the
 det(U ) det(V
In 0
SL2n (Z) unimodular factors P = tIInn I0n and Q′ = −tI
satisfy
n In


′

P C(A; bt, t) Q =


btIn
−A
.
0 t(bIn − A)

(6)

Consequently, for every prime p such that A ∈ GLn (Z(p) ),
C(A; bt, t) ∼Z(p) In ⊕ bt2 (bIn − A).

(7)

2. Spectrum and sign-convention dichotomy: Let n ≥ 2 and let S ∈ {−1, 0, +1}n×n be a
symmetric Seidel matrix with largest eigenvalue λmax > 0 of multiplicity k and smallest
eigenvalue λmin , and set A = S + In , b = λmax + 1, Q = bt (q = bt − 1 > 1). Then
Gbt,t (S + In ) ⪰ 0 has exact rank nt − k, realizing nt equiangular lines in Rnt−k at cosine
1/(bt − 1) (with the integral SNF collapse of part (1) applying whenever Q = bt ∈ Z, in
particular whenever λmax ∈ Z). Conversely, under the opposite sign convention S ′ = −S,
the matrix Gbt,t (−S + In ) has minimum eigenvalue t(λmax + λmin ) on Rn ⊗ 1t ; whenever
λmax + λmin > 0, Gbt,t (−S + In ) is strictly positive definite of full rank nt (zero rank drop).
3. Circulant r-regular perturbations and explicit Schur-complement border extensions:
(a) Let Ar ∈ {0, 1}t×t be the adjacency matrix of any r-regular symmetric circulant graph
on t vertices (0 ≤ r < t), and set Q := bt − 2r (q = Q − 1). If Q > 2r (automatic
whenever b ≥ 5 since Q − 2r = bt − 4r > (b − 4)t ≥ t > 0), then
GQ,t,r (S, Ar ) := QInt − (S + In ) ⊗ Jt + 2In ⊗ Ar
has diagonal q, off-diagonal entries ±1, is PSD, and has exact rank nt − k.
(b) Suppose t is even and let ζ ∈ {±1}t satisfy ζ T 1t = 0, setting z := 1n ⊗ ζ ∈ {±1}nt .
Adjoining u ≥ 1 border lines to GQ,t (S + In ) (r = 0, Q = q + 1 = bt) via cross-block z1Tu
and u × u corner Gext = (q − 1)Iu + Ju (off-diagonal +1) or (q + 1)Iu − Ju (off-diagonal
−1) yields a PSD (nt + u) × (nt + u) equiangular Gram matrix of exact rank nt − k + u
whenever, respectively,
u(nt − q − 1) < (q − 1)(q + 1)

or

u(nt + q + 1) < (q + 1)2 .

(8)

−1
Proof. (1) Let Pt ∈ SLt (Z) satisfy Pt e1 = 1t and Pt e
j = ej (2
 ≤ j ≤ t), so Pt subtracts row 1 from

rows 2, . . . , t. Then Pt−1 It Pt = It and Pt−1 Jt Pt =

t 1T
t−1
0 0t−1

. Let Πn,t ∈ O(nt) ∩ GLnt (Z) denote

the Kronecker commutation (perfect-shuffle) permutation matrix satisfying Πn,t (A ⊗ B)ΠTn,t =
B ⊗ A. Conjugating GQ,t (A) by (In ⊗ Pt )ΠTn,t ∈ GLnt (Z) (which preserves determinant since
det(Πn,t ) det(ΠTn,t ) = 1) gives
Πn,t (In ⊗ Pt )

−1

GQ,t (A)(In ⊗ Pt )ΠTn,t

=

QInt − (Pt−1 Jt Pt ) ⊗ A


=


QIn − tA −1Tt−1 ⊗ A
.
0
QIn(t−1)

For t ≥ 3, subtracting block-column 2 from block-columns 3, . . . , t clears all −A blocks in columns
3, . . . , t while creating −QIn entries in block-row 2, columns 3, . . . , t; adding block-rows 3, . . . , t
7


to block-row 2 then eliminates every −QIn without affecting block-row 1, isolating QIn(t−2) and
proving (5). For Q = bt, direct block multiplication yields


In 0
t(bIn − A) −A
In
0
In 0
btIn
−A
=
tIn In
0
btIn
−tIn In
tIn In
−bt2 In btIn


btIn
−A
=
,
0 t(bIn − A)


In
0
yields
t(bIn −A)A−1 In
2
−1
and clearing btIn via the unit pivot −A yields In ⊕ bt (bIn − A)A ∼Z(p)

proving (6). If A ∈ GLn (Z(p) ), left-multiplying (6) by


btIn
−A
,
bt2 (bIn −A)A−1 0
2
In ⊕ bt (bIn − A),

proving (7).
(2) Since Jt has eigenvalues t (on R1t ) and 0 (on 1⊥
t , mult. t − 1), spec(GQ,t (S + In )) =
n(t−1)
{Q
} ∪ {Q − t(λ + 1) : λ ∈ spec(S)}. Setting Q = t(λmax + 1) gives 0 with multiplicity k
and strictly positive remaining eigenvalues, hence PSD of rank nt − k. Replacing S by −S yields
n
eigenvalues Q − t(1 − λ) = t(λmax + λ) ≥ t(λmax
 + λmin ) > 0 on R ⊗ 1t , forcing full rank nt. (In
8
particular, for the triangular graph T (8) on 2 = 28 pairs with convention Sij = +1 if |ei ∩ ej | = 1
and −1 if disjoint, spec(S) = {97 , (−3)21 }, so q = 19, t = 2 gives rank 56 − 7 = 49, whereas −S
gives eigenvalues {2028 , 1221 , 367 } and full rank 56, resolving version 1’s sign-convention error.)
(3a) Because Ar 1t = r1t , on Rn ⊗ 1t the matrix GQ,t,r (S, Ar ) acts as (Q + 2r)In − t(S + In ) =
t(λmax In − S) ⪰ 0 of rank n − k; on Rn ⊗ 1⊥
), whose smallest
t it acts as In ⊗ (QIt−1 + 2Ar |1⊥
t
eigenvalue satisfies Q + 2θmin (Ar ) ≥ Q − 2r > 0. Since Ar has zero diagonal and entries {0, 1},
GQ,t,r has diagonal Q − 1 = q and off-diagonal entries ±1.
T
(3b) Because ζ T 1t = 0, z = 1n ⊗ ζ lies in Rn ⊗ 1⊥
t , so GQ,t (S + In )z = Qz with
 z z = nt.

Hence the u × u generalized Schur complement of GQ,t (S + In ) in the bordered matrix
is
zT z
nt
Su = Gext −
Ju = Gext −
Ju .
Q
q+1

GQ,t z1T
u
1u z T Gext

nt
For Gext = (q − 1)Iu + Ju , Su has eigenvalues q − 1 > 0 (mult. u − 1) and (q − 1) + u(1 − q+1
),
which is strictly positive iff u(nt − q − 1) < (q − 1)(q + 1). For Gext = (q + 1)Iu − Ju , the eigenvalues
nt
are q + 1 > 0 and (q + 1) − u(1 + q+1
) > 0 ⇐⇒ u(nt + q + 1) < (q + 1)2 . In either case, Su ≻ 0
increases rank by exactly u, yielding nt + u lines in Rnt−k+u .

Remark 4.1 (Explicit q = 19 Extensions and Bukh–Cox Sharp Intervals). At T (8) (n = 28, b = 10,
k = 7, t = 2, q = 19, nt = 56), criterion (8) holds for u ∈ {1, . . . , 9} (off-diagonal +1) and
u ∈ {1, . . . , 5} (off-diagonal −1), giving explicit 57-line (R50 ) and 58-line (R51 ) Gram realizations
matching the Bukh–Cox sharp interval [d− , d+ ] = [49, 51] (N1/19 (d) = d + 7). Combined with
√
√
the exact integer squared-radical floor ⌊Lk Q⌋ (L7 = 72/(7 10 + 2), L23 = 600/(23 26 + 2))
from [1, 3], Suite 3 certifies exact rational LDLT Gram realizations at q = 19 (u ∈ {0, 1, 2, 3}),
exact integer interval-endpoint inequalities d− ≤ d+ at q ∈ {19, 111, 321, 5601} with zero floats,
and the exact block-collapse SNFs of T (6) across t ∈ {2, 3, 4, 5} (illustrating prime-local t2 -scaling
at t = 5 alongside the p = 3 invariant-factor merge at t = 3).

5

Universal All-p Paley Galois-Trace Sharpness and Block-Clique
SNF Classification

We next establish two completely self-contained infinite families: a quadratic-irrational conferencematrix family whose exact optimality holds for all t ≥ 2 via a five-line Galois-trace proof over
√
Q( p), and a two-parameter rational block-clique family with complete closed-form integral SNFs.
Theorem 5.1 (Universal Conference-Matrix Equiangular Sharpness for All t ≥ 2). Let h ≥ 1 be any
integer such that p := 2h − 1 is not a perfect square and there exists a symmetric conference matrix
8


T = C , diag(C ) = 0, and C 2 = pI
C2h ∈ {−1, 0, +1}2h×2h satisfying C2h
2h
2h
2h (in particular, every
2h
non-square Paley prime power p = r2k+1 ≡ 1 (mod 4), including every prime p ≡ 1 (mod 4) [8]).
1
Then for every integer t ≥ 2, setting αp,t := t√p+t−1
and d := (2t − 1)h,


Nαp,t (2t − 1)h = 2ht.

(9)

√
2 = pI
Proof. Lower bound (≥ 2ht): Since C2h
2h and tr(C2h ) = 0, C2h has eigenvalues + p and
√
√
√
− p, each of multiplicity h. Consider the 2ht × 2ht Gram matrix over Z[ p] ⊂ Q( p):

√
Gp,t := t p + t I2ht − (C2h + I2h ) ⊗ Jt .
√
−1
Its diagonal entries equal t p+t−1 = αp,t
and its off-diagonal entries lie in {−1, +1}. On R2h ⊗1⊥
t ,
√
√
√
2h
Gp,t acts as (t p+t)I2h(t−1) ≻ 0; on R ⊗1t , it acts as (t p+t)I2h −t(C2h +I2h ) = t( pI2h −C2h ),
√
which has eigenvalues 0 (mult. h) and 2t p > 0 (mult. h). Hence Gp,t ⪰ 0 has exact rank
2ht − h = (2t − 1)h, realizing 2ht equiangular lines in R(2t−1)h at cosine αp,t .
Matching upper bound (≤ 2ht via Galois trace): Suppose for contradiction that N := 2ht + 1
√
equiangular lines exist in R(2t−1)h at cosine αp,t , with Gram matrix G = (t p + t − 1)IN − S ⪰ 0
of rank ≤ (2t − 1)h. Set M := S + IN ∈ {−1, +1}N ×N , so tr(M 2 ) = N 2 = (2ht + 1)2 and
√
√
G = (t p + t)IN − M . Because nullity(G) ≥ N − (2t − 1)h = h + 1, the real number λ := t + t p
is an eigenvalue of the integer matrix M with multiplicity k ≥ h + 1. Since p is not a perfect
√
square, the characteristic polynomial of M lies in Z[x], so the Galois conjugate λ̄ := t − t p ̸= λ is
also an eigenvalue of M with the exact same multiplicity k ≥ h + 1. Summing their squares yields

(2ht + 1)2 = tr(M 2 ) ≥ k λ2 + λ̄2 ≥ (h + 1) · 2t2 (1 + p) = (h + 1)(4ht2 ).
However, for all h ≥ 1 and t ≥ 2,
(h + 1)(4ht2 ) − (2ht + 1)2 = 4ht(t − 1) − 1 ≥ 8 − 1 = 7 > 0,
a contradiction. This proves (9).
Remark 5.1 (Sharpness of the Non-Square Hypothesis and Attribution). The quadratic-irrational
conference-matrix family was introduced in [3, Theorem 5.2]; Theorem 5.1 isolates a five-line
√
Galois-trace proof over Q( p) that applies uniformly to all non-square p = 2h − 1 and all t ≥ 2.
The non-square hypothesis is genuinely necessary: at the smallest square Paley prime power
p = 9 = 32 ≡ 1 (mod 4) (h
√ = 5, t = 2, d = 15, α9,2 = 1/7), a symmetric Paley conference matrix
C10 exists, yet λ = 2 + 2 9 = 8 ∈ Z has no distinct Galois conjugate, and the triangular graph
T (7) (Sij = +1 if |ei ∩ ej | = 1, −1 if disjoint) yields 21 > 20 = 2ht equiangular lines in R15 at
cosine 1/7 (certified PSD of exact rank 15 by exact rational LDLT in pytest).
1
Theorem 5.2 (Universal Two-Parameter Block-Clique Cosine- 2b−1
SNF Classification). For any
integers b ≥ 2 and m ≥ 2, set q := 2b − 1 and define the two symmetric equiangular Gram matrices

G(q; bm ) := 2bImb − 2 diag(Jb , . . . , Jb ) + Jmb ∈ Zmb×mb ,
G(q; bm , 1) := 2bImb+1 − 2 diag(Jb , . . . , Jb , J1 ) + Jmb+1 ∈ Z(mb+1)×(mb+1) .
Then both matrices have diagonal q and off-diagonal entries ±1, are positive semidefinite of exact
ranks m(b − 1) + 1 and m(b − 1) + 2 (realizing mb lines in Rm(b−1)+1 and mb + 1 lines in Rm(b−1)+2
at cosine 1/(2b − 1)), and satisfy the exact closed-form integral Smith normal forms:

1. For m = 2, SNF(G(2b − 1; b, b)) = 1, (2b)2b−2 , 0 ; for all m ≥ 3 and b ≥ 2, with
g := gcd(m − 2, b),


2b2 m−1 
SNF G(2b − 1; bm ) = 1, 2m−2 , 2g, (2b)m(b−2) ,
, 0
.
g
9

(10)


2. For all m ≥ 2 and b ≥ 2, with g1 := gcd(m − 1, b),


2b2 (b − 1) m−1 
SNF G(2b − 1; bm , 1) = 1, 2m−1 , 2g1 , (2b)m(b−2) ,
, 0
.
g1

(11)

3. In particular, specializing (b, m) = (4, 3) (q = 7) yields 12 lines in R10 (SNF =
(1, 22 , 86 , 32, 02 )) and 13 lines in R11 (SNF = (1, 22 , 4, 86 , 48, 02 )), matching the relative bound (2) (⌊48 · 10/39⌋ = 12, ⌊48 · 11/38⌋ = 13) and proving N1/7 (10) = 12 and
N1/7 (11) = 13.
Lm
⊥
Proof. PSD and rank: On the orthogonal complement
k=1 1b (dimension m(b − 1)), both
matrices act as 2bIm(b−1) ≻ 0. On the m-dimensional block-constant subspace of G(q; bm ), the
matrix acts as 2bIm − 2bIm + bJm = bJm , which has eigenvalues mb > 0 (mult. 1) and 0 (mult.
m − 1), proving G(q; bm ) ⪰ 0 of rank m(b − 1) + 1. For G(q; bm , 1), on the (m + 1)-dimensional
block

bJm 1m
constant plus singleton subspace (weighted by diag(bIm , 1)), the quotient matrix is b1T 2b−1 ,
m
whose restriction to the 2-dimensional span of (1m , 0) and (0, 1) has trace mb + 2b − 1 > 0 and
determinant mb(2b − 1) − mb = 2mb(b − 1) > 0, while its kernel on (1⊥
m , 0) has dimension m − 1;
m
hence G(q; b , 1) ⪰ 0 of exact rank m(b − 1) + 2.
Exact unimodular SNF reduction for (1): Inside each b × b block k ∈ {1, . . . , m}, subtract row 1
from rows 2, . . . , b and column 1 from columns 2, . . . , b. All off-block entries vanish outside the
(1, 1) corner of each block, while the k-th diagonal block becomes


2b − 1
−2b1Tb−1
.
−2b1b−1 2b(Ib−1 + Jb−1 )


−2b(b−1)
For b = 2, this matrix is already the 2 × 2 diagonal block 2b−1
with empty (2b)Im(b−2)
2
−2b
2b
factor. For b ≥ 3, inside each block subtract row 2 from rows 3, . . . , b, add columns 3, . . . , b to
column 2, then add rows 3, . . . , b to row 1 and subtract rows 3, . . . , b from row 2. This decouples
(k) (k)
(2b)Ib−2 in every block (yielding (2b)Im(b−2) globally) and leaves on rows {r1 , r2 } and columns


(k) (k)
(k) (ℓ)
−2b(b−1)
{c1 , c2 } the same diagonal 2 × 2 block 2b−1
coupled by +1 on (r1 , c1 ) (k =
̸ ℓ).
−2b
2b2
(k)

Adding b times c1

(k)

to c2

inside each block produces the exact 2m × 2m matrix


(2b − 2)Im + Jm bJm
M2m =
.
−2bIm
0m

Subtracting column 1 of block-column 2 from columns 2, . . . , m of block-column 2 isolates
0m−1 and


m +Jm b1m
leaves a single right-hand column b1m . Adding block-row 2 to block-row 1 gives −2I
−2bIm
0m .
Using the unit pivot (1, 1) = −1 (adding row 1 to rows 2, . . . , m, subtracting 2b times row 1 from
row m + 1, and clearing row 1 by column operations) isolates I1 and leaves


2(Jm−1 − Im−1 ) 2b1m−1
 −2b1Tm−1
−2b2  .
−2bIm−1
0m−1


0
2b
2
−2b
−2b
When m = 2, J1 − I1 = 0, leaving
∼Z diag(2b, 2b), which combines with I1 ⊕
−2b

0

to give (1, (2b)2b−2 , 0).

(2b)I2(b−2) ⊕ 01
When m ≥ 3, subtracting row 1 from rows 2, . . . , m − 1
and adding columns 2, . . . , m − 1 to column 1 inside the top-left (m − 1) × (m − 1) block reduces
2(Jm−1 − Im−1 ) to 2(m − 2) in (1, 1) and −2Im−2 on rows/columns 2, . . . , m − 1; because every
entry in columns 2, . . . , m − 1 of the lower rows is divisible by 2, −2Im−2 decouples 2Im−2 cleanly
and leaves the 3 × 2 core




2(m − 2)
2b
2(m − 2)
2b
−2b(m − 1) −2b2  ∼Z 
0
−2b2  ,
−2b
0
−2b
0
10


whose entry gcd is gcd(2(m−2), 2b) = 2g and whose 2×2 minor gcd is gcd(−4(m−2)b2 , 4b2 , −4b3 ) =
4b2 . Thus its exact SNF is (2g, 2b2 /g), establishing (10) (noting 1 | 2 | 2g | 2b | 2b2 /g).
Exact unimodular SNF reduction for (2): Applying the identical within-block decoupling to the
m size-b blocks of G(q; bm , 1) isolates (2b)Im(b−2) ⊕ 0m−1 and leaves the (2m + 1) × (m + 2) matrix


(2b − 2)Im + Jm b1m
1m

−2bIm
0m
0m  .
T
1m
b
2b − 1
Adding block-row 2 to block-row 1, then subtracting column m + 2 from columns 1, . . . , m and b
times column m + 2 from column m + 1 transforms this to


−2Im
0m
1m
 −2bIm
0m
0m  .
T
−(2b − 2)1m −2b(b − 1) 2b − 1
Using the unit pivot (1, m + 2) = 1 (subtracting row 1 from rows 2, . . . , m, subtracting (2b − 1)
times row 1 from row 2m + 1, and clearing row 1 by column operations) isolates I1 . On rows
2, . . . , m, the entries are (21m−1 , −2Im−1 , 0); using −2Im−1 to clear columns 2, . . . , m in rows
m + 2, . . . , 2m (subtracting b times row j) and in row 2m + 1 (subtracting (b − 1) times rows
2, . . . , m, shifting entry (2m + 1, 1) to 2b − 2(m − 1)(b − 1) = 2(m − 1) − 2b(m − 2)) decouples 2Im−1
and leaves on columns {1, m+1} the duplicate rows (−2b, 0) plus (2(m−1)−2b(m−2), −2b(b−1)).
Subtracting (m − 2) times (−2b, 0) from the last row yields the exact 2 × 2 core


−2b
0
,
2(m − 1) −2b(b − 1)
whose entry gcd is gcd(2b, 2(m − 1), 2b(b − 1)) = 2g1 and whose determinant magnitude is 4b2 (b − 1).
Hence its SNF is (2g1 , 2b2 (b − 1)/g1 ), establishing (11) (with 2 | 2g1 | 2b | 2b2 (b − 1)/g1 ). Part (3)
follows immediately from (2), (10), and (11) at (b, m) = (4, 3).

6

Zero-Float Certificates, Lean 4.36.0 Formalization, and Open
Directions

√
The pure-integer / exact-Q / exact-Q( p) verifier scripts/verify equiangular v2.py audits
its own AST (8,618 nodes, 0 float literals, 0 float calls, 0 true divisions, 0 banned imports)
and passes 804 exact assertions across five theorem suites (recorded in data/verification
report.json), supplemented by 7/7 adversarial tests in tests/test equiangular v2.py (testing
switching-congruence SNF invariance on G72 , all 280/280 octads O2 with |O1 ∩ O2 | = 2 yielding 72
T X
T
lines, X276
276 = 540I24 − 20ww , the 4-dimensional dual-lattice
√ binary subcode of C, the p = 9
triangular-graph T (7) counterexample, Paley p = 29 exact Q( 29) LDLT for 60 lines in R45 , and
Theorem 5.2 at (m, b) = (6, 7)). Table 1 summarizes representative certified instances.
The standalone Mathlib-free Lean 4.36.0 package lean/EquiangularSNF/ formalizes 20 modular theorems under -DwarningAsError=true, audited in data/lean axioms audit.txt (zero
sorryAx, zero Lean.ofReduceBool, zero warnings; 5 zero-axiom kernels, 7 strictly constructive in
[propext, Quot.sound], 8 in [propext, Classical.choice, Quot.sound]; Table 2).
Open Directions.

Three concrete questions remain open beyond the results proved here:

1. Exact d4 (C) = 204 proof for the [276, 23, 100] code: Theorem 3.1(2) establishes the upper
bound d4 (C) ≤ 204 (276 − 72 = 204); an elementary self-contained coding-theoretic proof
of the matching lower bound d4 (C) ≥ 204 (without appealing to the full N (19) = 72
classification) remains open.
11


Table 1: Selected zero-float certified equiangular line systems from data/verification
report.json illustrating Theorems 2.1–5.2.
System / Operator Instance
Golay–Leech V23 (X276 , Thm. 3.1)
Golay–Leech V22 (a ∈
/ H, Thm. 3.1)
Golay–Leech V21 (|H ∩ O1 | = 2, Thm. 3.1)
Golay–Leech V20 (a, b ∈
/ H, Thm. 3.1)
Golay–Leech V19 (O1 ∩ O2 = {a, b}, Thm. 3.1)
LMTY K10 + K4 (G57 , Thm. 3.1)
T (6) core C(A15 ; 30, 5) (Thm. 4.1)
T (8) q = 19, u = 0, 1, 2 (Thm. 4.1)
Paley p ∈ {5, 13, 17, 29}, t = 2 (Thm. 5.1)
Paley p ∈ {5, 13, 17}, t = 3 (Thm. 5.1)
Block-clique G(7; 43 ) (Thm. 5.2)
Block-clique G(7; 43 , 1) (Thm. 5.2)

d

N

Field

Verified SNF(G) / Metric

23
22
21
20
19
18
70
49–51
9, 21, 27, 45
15, 35, 45
10
11

276
176
126
90
72
57
75
56–58
12, 28, 36, 60
18, 42, 54
12
13

Z
Z
Z
Z
Z
Z
Z
Q
√
Q( p)
√
Q( p)
Z
Z

(1, 221 , 6, 0253 )
(1, 220 , 20, 0154 )
(1, 218 , 102 , 0105 )
(1, 218 , 120, 070 )
(1, 216 , 12, 36, 053 )
(1, 216 , 4, 039 )
core: (1, 29 , 65 , 1505 , 300, 6004 )
PSD ranks 49, 50, 51 (vs. 56 for −S)
Gaps 23, 55, 71, 119 > 0
Gaps 71, 167, 215 > 0
(1, 22 , 86 , 32, 02 )
(1, 22 , 4, 86 , 48, 02 )

Table 2: Summary of the 20 standalone Lean 4.36.0 theorems in lean/EquiangularSNF/
(-DwarningAsError=true, zero Mathlib, zero sorryAx).
Lean Module

Count

LDLTAndSwitching.lean

5

GolayLeechGHW.lean

5

SeidelKroneckerSNF.lean

5

PaleyAndBlockClique.lean

5

Formalized Content
Cleared-denominator 2 × 2 pivoted LDLT quadraticform identity; 2 × 2 switching-congruence invariance
of det/trace/diagonal; general Cauchy–Schwarz relative
bound algebra; Frobenius shift identity; dim-18 cliquedegree cap.
Exact Z24 orthogonality and inner-product identities for
X276 ⊥ (123 , −2); nested chain counts 276 → 176 →
126 → 90 → 72; general Wei 2-dim subcode-support
bound d2 ≥ ⌈3d1 /2⌉; weight-100 five-lift Diophantine
equation; d3 (C) k ≥ 4 and average-square inequalities.
Exact SL2 (Z) conjugation for C(A; bt, t); exact SL3 (Z)
block collapse of QI3 − aJ3 ; opposite sign-convention
positivity; circulant perturbation positivity; Schurcomplement border-extension criterion.
√
Galois-conjugate squared-sum identity in Z[ p]; universal
Paley Galois-trace contradiction (2ht + 1)2 < (h + 1)(4ht2 )
for all h ≥ 1, t ≥ 2; block-clique 2 × 2 core SNF determinants and divisibility chains for G(2b − 1; bm ) and
G(2b − 1; bm , 1); cosine-1/7 relative caps.

2. Global p-bad primes in Seidel–Kronecker SNFs: Theorem 4.1(1) settles SNFZ(p) (C(A; bt, t))
completely whenever A ∈ GLn (Z(p) ); characterizing the exact p-adic interaction when
p | gcd(t, detnz (A)) (such as t = 3 on T (6), where the invariant factor 18 of A15 merges with
Q = 18) for arbitrary strongly regular graphs remains open.
3. Non-square composite conference matrices in Theorem 5.1: Theorem 5.1 applies to every
symmetric conference matrix C2h with non-square p = 2h − 1 (including p = 45 if a symmetric
C46 exists, and all non-square prime powers p = r2k+1 ≡ 1 (mod 4), whereas square prime
powers such as p = 9 fail by Remark 5.1); classifying higher-degree cyclotomic Galois-trace
obstructions for circulant Seidel seeds of degree ≥ 3 over Q is a natural next step.

References
[1] Boris Bukh and Christopher Cox. Nearly orthogonal vectors and small antipodal spherical
codes. Israel Journal of Mathematics, 238:359–388, 2020.

12


[2] Yen chi Roger Lin, Akihiro Munemasa, Tetsuji Taniguchi, and Kiyoto Yoshino. Sets of
equiangular lines in dimension 18 constructed from A9 ⊕ A9 ⊕ A1 . Linear Algebra and its
Applications, 724:257–279, 2025.
[3] Valjakas Djaljapayan, Zhen-Qi Liao, and Wei-Hsuan Yu. Real equiangular lines in dimensions
18–20 and sharp fixed-angle bounds. arXiv:2611.34855v1, November 2026.
[4] Gary R. W. Greaves and Jeven Syatriadi. Real equiangular lines in dimension 18 and the
Jacobi identity for complementary subgraphs. Journal of Combinatorial Theory, Series A,
201:105812, 2024.
[5] Zilin Jiang, Jonathan Tidor, Yuan Yao, Shengtong Zhang, and Yufei Zhao. Equiangular lines
with a fixed angle. Annals of Mathematics, 194(3):729–743, 2021.
[6] P. W. H. Lemmens and J. J. Seidel. Equiangular lines. Journal of Algebra, 24(3):494–512, 1973.
[7] Morris Newman. Integral Matrices, volume 45 of Pure and Applied Mathematics. Academic
Press, New York, 1972.
[8] Raymond E. A. C. Paley. On orthogonal matrices. Journal of Mathematics and Physics,
12:311–320, 1933.
[9] Victor K. Wei. Generalized Hamming weights for linear codes. IEEE Transactions on Information Theory, 37(5):1412–1418, 1991.

13

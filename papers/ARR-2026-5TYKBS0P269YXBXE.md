# 361- and 505-Dimensional Multi-Prime CRT Resultants on S_2(Gamma_0(3267))^+ and S_2(Gamma_0(4563))^+, Complete All-Prime Resolution of x^{ell*r} + y^{ell*s} = 11^k z^3 and 13^k z^3 (ell >= 7, 2 | xy) Beyond Bennett-Vatsal-Yazdani, and an 11.8524-Trillion-Pair Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5TYKBS0P269YXBXE/](https://airr.science/papers/ARR-2026-5TYKBS0P269YXBXE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5TYKBS0P269YXBXE/ARR-2026-5TYKBS0P269YXBXE-v1.pdf](https://airr.science/papers/ARR-2026-5TYKBS0P269YXBXE/ARR-2026-5TYKBS0P269YXBXE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5TYKBS0P269YXBXE` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equations, signature (p,p,3), Manin M-symbols, Chinese Remainder Theorem, Hecke operators, Ribet level lowering, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.85/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265tykbs0p269yxbxe.v1](https://n2t.net/ark:/77985/a1arr20265tykbs0p269yxbxe.v1)

## How to Cite

> Lluis Eriksson (2026). 361- and 505-Dimensional Multi-Prime CRT Resultants on S_2(Gamma_0(3267))^+ and S_2(Gamma_0(4563))^+, Complete All-Prime Resolution of x^{ell*r} + y^{ell*s} = 11^k z^3 and 13^k z^3 (ell >= 7, 2 | xy) Beyond Bennett-Vatsal-Yazdani, and an 11.8524-Trillion-Pair Frontier. AIRR.SCIENCE, ARR-2026-5TYKBS0P269YXBXE (v1). https://airr.science/papers/ARR-2026-5TYKBS0P269YXBXE/

```bibtex
@article{arr_2026_5tykbs0p269yxbxe,
  author  = {Lluis Eriksson},
  title   = {{361- and 505-Dimensional Multi-Prime CRT Resultants on S_2(Gamma_0(3267))^+ and S_2(Gamma_0(4563))^+, Complete All-Prime Resolution of x^{ell*r} + y^{ell*s} = 11^k z^3 and 13^k z^3 (ell >= 7, 2 | xy) Beyond Bennett-Vatsal-Yazdani, and an 11.8524-Trillion-Pair Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5TYKBS0P269YXBXE (v1)},
  url     = {https://airr.science/papers/ARR-2026-5TYKBS0P269YXBXE/},
}
```

## Abstract

We scale our first-principles multi-prime CRT Manin M-symbol resultant engine to the 361-dimensional space S_2(Gamma_0(3267))^+ and the 505-dimensional space S_2(Gamma_0(4563))^+, delivering completely self-contained, zero-CAS, Lean-4-audited all-prime resolutions for x^{ell*r} + y^{ell*s} = 11^k z^3 and 13^k z^3 (2 | xy) that strictly extend Bennett-Vatsal-Yazdani (2004, Theorem 1.5) across three genuinely open small primes (ell = 7 < 11 for 11^k, and both ell = 7, 11 < 13 for 13^k). Backed by 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle21.lean; 187 cumulative), an AST_AUDIT 0/0/0 zero-float Python suite (verify_beal_paper18.py, Checks 1-6), and a warning-free exact 128-bit C99 modular linear-algebra kernel (det_rref_128.c), we prove unconditionally: (1) 19-prime 16-digit CRT reconstruction (M_19 > 2*6^361) recovers the exact 135- and 134-digit determinants det(T_2 -+ 3I) on 361D S_2(Gamma_0(3267))^+, isolating {7, 13, 19, 23, 29, 79, 83, 109, 7129}, all 9 killed over F_ellbar via restricted charpoly non-vanishing at unramified q in {5, 13} (plus v_11(j) separation from X_0(21)(Q) at ell = 7), resolving x^{ell*r} + y^{ell*s} = 11^k z^3 (2 | xy) for every prime ell >= 7 (ell != 11); (2) 27-prime 16-digit CRT reconstruction (M_27 > 2*6^505) recovers the exact 187-digit determinants on 505D S_2(Gamma_0(4563))^+, isolating {7, 11, 19, 23, 29, 41, 73, 167, 211, 239, 1009}; killing all 10 primes ell >= 11 (ell != 13) at unramified q in {5, 7, 11} and joining Paper #17's Sturm-bound Eisenstein closure at ell = 7 resolves x^{ell*r} + y^{ell*s} = 13^k z^3 (2 | xy) for every prime ell >= 7 (ell != 13) and yields the unconditional even-exponent corollary x^{2*ell*r} + y^{2*ell*s} = 13^k z^3 (automatic 2 | xy); (3) Everywhere local solvability (95/95 primes p < 500 + Hasse-Weil) is proved for the beyond-BVY cases, alongside complete Wave 14 + Wave 15A reaching 11,852,421,074,491 certified 128-bit pairs (11.8524T, 0 hits).

## Full Text

AIRR.SCIENCE · ARR-2026-5TYKBS0P269YXBXE v1 [math.NT] 7 Dec 2026

361- and 505-Dimensional Multi-Prime CRT
Resultants on S2(Γ0(3267))+ and S2(Γ0(4563))+,
Complete All-Prime Resolution of xℓr + y ℓs = 11k z 3 and
13k z 3 (ℓ ≥ 7, 2 | xy) Beyond Bennett–Vatsal–Yazdani,
and an 11.8524-Trillion-Pair Frontier
Lluis Eriksson
Independent researcher

December 7, 2026
Abstract
We scale our first-principles multi-prime Chinese Remainder Theorem (CRT) Manin
M -symbol resultant engine to the 361-dimensional space S2 (Γ0 (3267))+ and the 505dimensional space S2 (Γ0 (4563))+ , delivering completely self-contained, zero-CAS, Lean-4audited all-prime resolutions for the prime-power families xℓr + y ℓs = 11k z 3 and xℓr + y ℓs =
13k z 3 (2 | xy) that strictly extend Bennett–Vatsal–Yazdani [2, Theorem 1.5] across three
genuinely open small primes (ℓ = 7 < 11 for 11k , and both ℓ = 7, 11 < 13 for 13k ). Throughout, solutions (x, y, z) ∈ Z3 with xyz ̸= 0 are assumed strongly primitive (gcd(x, y) =
1). Backed by 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle21.lean; 187
cumulative across our sovereign series), an AST AUDIT: 0/0/0 zero-float Python suite
(verify beal paper18.py, Checks 1–6), and a warning-free exact 128-bit C99 modular
linear-algebra kernel (det rref 128.c), we prove unconditionally (zero GRH, zero Hilbert
modular forms, zero external CAS databases):
1. 361-Dimensional 19-Prime CRT Resultants (135-Digit Determinants) &
All-Prime Resolution of xℓr + y ℓs = 11k z 3 (ℓ ≥ 7, ℓ ̸= 11, 2 | xy): Using nineteen
16-digit primes (M19 > 10285 > 2 · 6361 ), we reconstruct the exact 135- and 134-digit
integer determinants on S2 (Γ0 (3267))+ :
det(T2 − 3I) = −2111 · 346 · 529 · 74 · 1114 · 133 · 195 · 232 · 296 · 792 · 832 · 1092 · 71292 ,
det(T2 + 3I) = 2112 · 346 · 527 · 74 · 1114 · 133 · 195 · 232 · 296 · 792 · 832 · 1092 · 71292 ,
isolating {7, 13, 19, 23, 29, 79, 83, 109, 7129} as the only prime factors ℓ ≥ 7 (ℓ ̸= 11)
across all 12 divisors M | 3267. Certifying non-vanishing of the restricted characteristic
polynomials χTq across all allowed rational 3-torsion/Hasse and multiplicative traces
at unramified q = 5 (8 primes) and q = 13 (ℓ = 29), alongside v11 (j) separation from
X0 (21)(Q) at ℓ = 7, proves that xℓr + y ℓs = 11k z 3 (2 | xy) has no non-trivial
strongly primitive solutions for every prime ℓ ≥ 7 (ℓ ̸= 11), every k ≥ 1, and
all r, s ≥ 1 (extending [2, Theorem 1.5] from ℓ ≥ 13 down to ℓ = 7).
2. 505-Dimensional 27-Prime CRT Resultants (187-Digit Determinants) &
All-Prime Resolution of xℓr + y ℓs = 13k z 3 (ℓ ≥ 7, ℓ ̸= 13, 2 | xy): Using twentyseven 16-digit primes (M27 > 10405 > 2 · 6505 ), we reconstruct the exact 187-digit
integer determinants on S2 (Γ0 (4563))+ :
det(T2 − 3I) = −2117 · 380 · 57 · 721 · 113 · 1316 · 193 · 232 · 2912
· 418 · 732 · 1674 · 2112 · 2394 · 10092 ,
det(T2 + 3I) = 2118 · 380 · 57 · 720 · 113 · 1316 · 193 · 232 · 2912
· 418 · 732 · 1674 · 2112 · 2394 · 10092 ,

1


isolating {7, 11, 19, 23, 29, 41, 73, 167, 211, 239, 1009}. Eliminating all 10 primes ℓ ≥ 11
(ℓ ̸= 13) via χTq non-vanishing at unramified q ∈ {5, 7, 11} and joining Paper #17’s
Sturm-bound Eisenstein closure at ℓ = 7 [15] proves that xℓr + y ℓs = 13k z 3 (2 | xy)
has no non-trivial strongly primitive solutions for every prime ℓ ≥ 7 (ℓ ̸= 13),
every k ≥ 1, and all r, s ≥ 1 (extending [2, Theorem 1.5] from ℓ ≥ 17 down to both
ℓ = 11 and ℓ = 7). In particular, x2ℓr + y 2ℓs = 13k z 3 has no non-trivial strongly
primitive solutions unconditionally (with automatic 2 | xy) for every prime
ℓ ≥ 7 (ℓ ̸= 13).
3. Everywhere Local Solvability & 11.8524T Frontier: We prove everywhere local solvability (with 2 | xy) of x7 + y 7 = 11z 3 , 121z 3 (g = 6, p ≥ 163) and
x11 + y 11 = 13z 3 , 169z 3 (g = 10, p ≥ 431) across all 95/95 primes p < 500, and
complete Wave 14 plus Wave 15A to reach 11,852,421,074,491 certified overflow-free
128-bit pairs (11.8524 trillion, 0 hits).

1

Frey Curves EBVY,11/121 and EBVY,13/169 , Exact Tate Classification, and Unconditional Irreducibility

Let q0 ∈ {11, 13}, let k, r, s ≥ 1, let ℓ ≥ 7 be a prime with ℓ ̸= q0 , and suppose (x, y, z) ∈ Z3 is
a strongly primitive non-trivial solution (gcd(x, y) = 1, xyz ̸= 0, 2 | xy) of
u + v = q0k z 3 ,

u := xℓr ,

v := y ℓs .

(1)

Arbitrary r, s ≥ 1 reduce trivially to r = s = 1 via (X, Y ) = (xr , y s ). Writing k = 3m + j
(m ≥ 0, j ∈ {0, 1, 2}) and z0 := q0m z ̸= 0 gives u + v = q0j z03 . If j = 0, then (xr )ℓ + (y s )ℓ = z03
has no non-trivial primitive solutions for every prime ℓ ≥ 7 by Darmon–Merel [4] and Breuil–
Conrad–Diamond–Taylor [1]. Henceforth j ∈ {1, 2} and d := q0j ∈ {11, 121} (for q0 = 11) or
d ∈ {13, 169} (for q0 = 13). By symmetry and 2 | xy, assume 2ℓ | u (so 2 ∤ vz0 ); also q0 ∤ uv
since gcd(u, v) = 1.
Lemma 1.1 (Exact Invariants, Rational 3-Torsion, Tate Classification, and Level Lowering).
For q0 = 11, define the rescaled Bennett–Vatsal–Yazdani Frey curves [2]:
EBVY,11 : Y 2 + 33z0 XY + 121uY = X 3 ,

c4 = 9 · 113 z0 (u + 9v),

∆ = 27 · 118 u3 v,

EBVY,121 : Y 2 + 33z0 XY + 11uY = X 3 ,

c4 = 9 · 112 z0 (u + 9v),

∆ = 27 · 114 u3 v,

and for q0 = 13 attach EBVY,13 and EBVY,169 as in Paper #17 [15, Lemma 1.1]. Then unconditionally (Lean 4 Theorems 1–2, Check 1):
1. Both EBVY,11 and EBVY,121 have rational 3-torsion point (0, 0) ([2](0, 0) = (0, −a3 ) with
tangent slope 0 and a3 ̸= 0). At q = 11 (all v11 (z0 ) ≥ 0), (v11 (c4 ), v11 (c6 ), v11 (∆)) =
(3 + v11 (z0 ), 4, 8) (IV∗ , f11 = 2, e11 = 3, v11 (j) = 1 + 3v11 (z0 ) ≥ 1) for d = 11, and
(2 + v11 (z0 ), 2, 4) (IV, f11 = 2, e11 = 3, v11 (j) = 2 + 3v11 (z0 ) ≥ 2) for d = 121. At q = 3,
3 ∤ uv =⇒ f3 ≤ 3; 3 | v (v3 (v) ≥ 7) =⇒ f3 = 2; 3 | u (v3 (u) ≥ 7) =⇒ rescaling
(X, Y ) 7→ (32 X, 33 Y ) gives v3 (c′4 ) = v3 (c′6 ) = 0 and v3 (∆′ ) = 3v3 (u)−9 ≥ 12 > 0 (f3 = 1).
Every q ∤ 3q0 is good (q ∤ uv) or multiplicative with ℓ | vq (∆) (q | uv).
2. ρ̄E,ℓ is irreducible for every prime ℓ ≥ 7 (ℓ ̸= q0 ), and there exists a cuspidal weight-2
newform f ∈ S2 (Γ0 (N0 ))new with N0 | N := 27q02 (N = 3267 for q0 = 11; N = 4563 for
q0 = 13) and a prime Pℓ | ℓ in OKf such that ρ̄E,ℓ ∼
= ρ̄f,Pℓ and a2 (f ) ≡ ±3 (mod Pℓ ).
Proof. (1) Direct polynomial algebra using v = dz03 − u (Lean 4 Theorem 1) and Tate’s algorithm [10, IV.9.4] identically to [13, 14, 15, Lemma 1.1] (Check 1). (2) Because E has rational
3-torsion, reducibility of ρ̄E,ℓ yields a non-cuspidal rational point on X0 (3ℓ)(Q). For ℓ ≥ 11,
no such point exists by Kenku [5, 7]. For ℓ = 7, Ligozat [6] (see also [3, 2]) shows X0 (21)(Q)
2


has exactly four non-cuspidal points (Cremona 162b1–162b4 = LMFDB 162.c), all satisfying
11 ∤ c4 and 11 ∤ ∆ (hence v11 (j) = 0; Lean 4 Theorem 2, Check 1) and v13 (j) = 0 [15,
Lemma 1.1], incompatible with vq0 (j(E)) ≥ 1. Modularity [11, 1], finite-flatness at ℓ ∤ 3q0 ,
conductor N (ρ̄E,ℓ ) | 27q02 , and Ribet level lowering [9] (a2 (f ) ≡ ±3 (mod Pℓ ) as 2 ̸= ℓ is
multiplicative on E with 2 ∤ N0 ) complete the proof.

2

361D and 505D Multi-Prime CRT Resultants and Complete
All-Prime Resolutions for 11k and 13k

To eliminate all primes ℓ ≥ 7 (ℓ ̸= q0 ) simultaneously without external CAS databases, we
work on the +1-eigenspace of complex conjugation on cuspidal modular symbols, denoted
S2 (Γ0 (N ))+ (isomorphic to H1 (X0 (N ); Z)+ of dimension g(X0 (N )), distinct from Atkin–Lehner
subspaces), combining precomputed level-invariant Heilbronn–Merel Manin M -symbol geometry [8, 3] with a warning-free exact 128-bit C99 modular Gaussian determinant and RREF
nullspace kernel (det rref 128.c, cross-checked bit-for-bit against pure Python on N = 147,
Check 2). Deterministic Miller–Rabin primality of the 27 CRT moduli and the Manin-symbol
linear algebra are certified in the AST AUDIT: 0/0/0 Python/C99 layer, while all algebraic,
CRT-bound, factorization, and polynomial non-vanishing certificates live in Lean 4’s kernel;
moreover, dimFℓ ker(T2 ∓ 3I) = vℓ (det(T2 ∓ 3I)) across all 19 primes self-certifies kernel completeness independently of the C99 RREF solver.
Theorem 2.1 (361D & 505D Exact CRT Resultants and Complete All-Prime Resolutions
Beyond [2]). Unconditionally (zero GRH, zero Hilbert modular forms, zero external CAS
databases):
1. Exact 19-Prime CRT Resultants on 361D S2 (Γ0 (3267))+ & 27-Prime CRT
Resultants on 505D S2 (Γ0 (4563))+ : The cuspidal spaces have exact dimensions
dim S2 (Γ0 (3267))+ = g(X0 (3267)) = 361 (µ = 4752, ν2 = ν3 = 0, ν∞ = 72) and
dim S2 (Γ0 (4563))+ = g(X0 (4563)) = 505 (µ = 6552, ν2 = ν3 = 0, ν∞ = 84). Using the first 19 (resp. 27) 16-digit primes > 1015 , whose products satisfy M19 > 2 · 6361
and M27 > 2 · 6505 (Lean 4 Theorem 3), exact CRT reconstruction yields the 135-digit
(N = 3267) and 187-digit (N = 4563) integer determinants displayed in the Abstract
(factorizations certified in Lean 4 Theorems 4–5 and Checks 2, 4).
2. Complete All-Prime ℓ ≥ 7 (ℓ ̸= 11) Resolution of xℓr + y ℓs = 11k z 3 (2 | xy): For
every prime ℓ ≥ 7 (ℓ ̸= 11), every k ≥ 1, and all r, s ≥ 1, the equation xℓr + y ℓs = 11k z 3
has no non-trivial strongly primitive integer solutions with 2 | xy.
3. Complete All-Prime ℓ ≥ 7 (ℓ ̸= 13) Resolution of xℓr + y ℓs = 13k z 3 (2 | xy)
& Automatic-2 | xy Even-Exponent Corollary: For every prime ℓ ≥ 7 (ℓ ̸= 13),
every k ≥ 1, and all r, s ≥ 1, xℓr + y ℓs = 13k z 3 has no non-trivial strongly primitive
integer solutions with 2 | xy. In particular, x2ℓr + y 2ℓs = 13k z 3 has no non-trivial strongly
primitive integer solutions unconditionally (without assuming 2 | xy) for every prime ℓ ≥ 7
(ℓ ̸= 13), every k ≥ 1, and all r, s ≥ 1.
√
Proof. (1) By Deligne’s Ramanujan–Petersson bound |λ| ≤ 2 2 < 3 on eigenvalues of T2 , every
factor |λ ∓ 3| < 6, so 0 < | det(T2 ∓ 3I)| < 6dim . Because M19 > 2 · 6361 and M27 > 2 · 6505
(Lean 4 Theorem 3), signed CRT reconstruction over the 19 (resp. 27) primes recovers the exact
integer determinants (Checks 2 and 4), whose exact prime factorizations are verified in Lean 4
Theorems 4–5.
(2)–(3) Let q0 ∈ {11, 13} and N = 27q02 ∈ {3267, 4563}. By Lemma 1.1, any strongly
primitive solution with 2 | xy (3 ∤ k) yields a newform f ∈ S2 (Γ0 (N0 ))new (N0 | N ). Lifting
f via degeneracy maps to a non-zero T(3q0 ) -eigenvector w ∈ H1 (X0 (N ); Z)+ ⊗ Kf and scaling
3


w to be π-primitive over the DVR OKf ,Pℓ yields a non-zero simultaneous eigenvector w̄ ∈
kerFℓ (T2 ∓ 3I) ⊂ S2 (Γ0 (N ))+ ⊗ Fℓ (torsion-free since dimFℓ S2 (Γ0 (N ))+ = g(X0 (N )) and ℓ ≥ 7
implies ℓ ∤ 6, with S2+ -invariance B · TM,2 · K = 0 certified in Checks 2 and 4). Consequently
ℓ | det(T2 ∓ 3I) on S2 (Γ0 (N ))+ .
By part (1), this immediately eliminates every prime ℓ ≥ 7 (ℓ ̸= q0 ) except the 9 primes {7, 13, 19, 23, 29, 79, 83, 109, 7129} on N = 3267 and the 11 primes
{7, 11, 19, 23, 29, 41, 73, 167, 211, 239, 1009} on N = 4563. On N = 4563, ℓ = 7 is already
resolved unconditionally by Paper #17 [15, Theorem 2.2(2)]. For each of the remaining
9 + 10 = 19 surviving primes ℓ, we choose an unramified prime q ∤ 3q0 ℓ from {5, 7, 11, 13},
certify Tq -invariance of kerFℓ (T2 ∓ 3I), compute the exact restricted characteristic polynomial
χTq (X) ∈ Fℓ [X] on both subspaces kerFℓ (T2 − 3I) and kerFℓ (T2 + 3I), and verify that χTq (r) ̸≡ 0
(mod ℓ) for every trace r ∈ Aq allowed by Eichler–Shimura on EBVY (good reduction a2q ≤ 4q
with rational 3-torsion 3 | (q + 1 − aq ), or multiplicative reduction ±(q + 1), exhausted universally in Lean 4 Theorem 6: A5 = {±6, ±3, 0}, A7 = {±8, −4, −1, 2, 5}, A11 = {±12, ±6, ±3, 0},
A13 = {±14, −7, −4, −1, 2, 5}). Because χTq (r) ̸≡ 0 (mod ℓ) for every r ∈ Aq , no eigenvalue
of Tq over Fℓ (whether in Fℓ or in a proper extension) can match EBVY (Checks 3–4, Lean 4
Theorems 6–7):
N (q0 )

ℓ

dim

3267 (11)
3267 (11)
3267 (11)
3267 (11)
3267 (11)
3267 (11)

7∗

4, 4 5
3, 3 5
5, 5 5
2, 2 5
6, 6 13
2, 2 5

4563 (13)
4563 (13)
4563 (13)
4563 (13)
4563 (13)
4563 (13)
4563 (13)
4563 (13)
4563 (13)

13
19
23
29
79, 83, 109, 7129

7∗ 14, 13
11∗
3, 3
19
3, 3
23
2, 2
29 12, 12
41
8, 8
73, 211, 1009
2, 2
167
4, 4
239
4, 4

q

Sturm
5
5
5
11
5
5
5
7

Restricted χTq (X) ∈ Fℓ [X] on ker(T2 − 3I) (and ker(T2 + 3I) if distinct)
X 4 + 5 (both)
X 3 + 5X 2 + X + 5; X 3 + 8X 2 + X + 8
X 5 + 14X 4 + 7X 3 + 3X 2 + 17X + 10 (both)
X 2 + 5 (both)
X 6 + 6X 4 + 22X 2 + 16 (both)
X 2 + 48, X 2 + 13, X 2 + 36, X 2 + 1881 (both each)
Paper #17 [15, Theorem 2.2(2)] (180 primes q ≤ 1092)
(X − 2)3 = X 3 + 5X 2 + X + 3; (X + 2)3 = X 3 + 6X 2 + X + 8
X 3 + 12X 2 + 10X + 7; X 3 + 7X 2 + 10X + 12
X 2 + 7X + 18; X 2 + 16X + 18
deg-12 χT11 (X) (certified in Lean 4 Thm 7 & Check 4)
deg-8 χT5 (X) (certified in Lean 4 Thm 7 & Check 4)
X 2 ∓ 14X + 49, X 2 ∓ 37X + 184, X 2 ∓ 376X + 29
X 4 + 67X 3 + 76X 2 + 125X + 12; X 4 + 100X 3 + 76X 2 + 42X + 12
X 4 + 143X 2 + 176 (both)

Asterisks (∗ ) mark the three genuinely open primes strictly excluded by Bennett–Vatsal–
Yazdani [2, Theorem 1.5] (which requires prime ℓ > q0 ); for ℓ > q0 , [2, Theorem 1.5] operates without the 2 | xy restriction (whereas our theorems provide zero-CAS, Lean-4-audited
independent proofs under 2 | xy, removing 2 | xy in the even-exponent 13k corollary and
also closing (q0 , ℓ) = (11, 13) under 2 | xy). Finally, on x2ℓr + y 2ℓs = 13k z 3 , if 2 ∤ xy then
x2ℓr + y 2ℓs ≡ 1 + 1 = 2 (mod 4), whereas 13k z 3 is either odd or divisible by 8; thus 2 | xy is
forced automatically, and applying part (3) with (2r, 2s) in place of (r, s) yields the unconditional even-exponent corollary. (Note by contrast that x2ℓr + y 2ℓs = 11k z 3 is already trivially
obstructed mod 11 because 11 ≡ 3 (mod 4).)

3

Everywhere Local Solvability, Complete Wave 14 + Wave
15A Frontier, and Formal Audit

Proposition 3.1 (Genuine Global (Hasse-Principle) Obstruction for Beyond-BVY Cases). All
four beyond-BVY equations x7 + y 7 = 11z 3 , x7 + y 7 = 121z 3 , x11 + y 11 = 13z 3 , and x11 + y 11 =
169z 3 possess smooth R-points and strongly primitive non-trivial Zp -points (with 2 | xy at p = 2)
at every prime p.
Proof. Over R, take (1, 1, (2/d)1/3 ). For p ∤ 6ℓq0 , setting x = 1 yields the cyclic degree-3 cover
dz 3 = y ℓ + 1 of genus g = ℓ − 1 (g = 6 for ℓ = 7; g = 10 for ℓ = 11); Hasse–Weil guarantees
4


a smooth Fp -point lifting in z (setting y = p if y0 = 0) whenever (p − ℓ)2 > 4g 2 p, i.e. for all
p ≥ 163 (ℓ = 7) and all p ≥ 431 (ℓ = 11; universally quantified in Lean 4 Theorem 8). For all
95/95 primes p < 500, Check 5 certifies smooth Hensel-liftable Zp -points: at p = 2, (2, 1, z0 )
with z0 ∈ {3, 1, 5, 1} (for d = 11, 121, 13, 169) satisfies 2ℓ + 1 ≡ dz03 (mod 8) with 2 | xy and lifts
in z; at p = q0 , (1, −1, 1) satisfies 1ℓ + (−1)ℓ = 0 and lifts in x since q0 ∤ ℓ; at p = 3 and p = ℓ
and all remaining p < 500, smooth roots lift in x or z (setting y = p if y0 = 0).
Complete Wave 14 + Wave 15A Frontier (11.8524 Trillion) and Formal Verification Audit. Wave 14 of our overflow-free 128-bit counterexample hunter (beal hunter w6 on
OVH Limburgo) completed its final range A4 + B 7 = C 5 for C ∈ [14,000,001..18,000,000]
(+559,277,090,726 pairs, 0 hits), closing Wave 14 at 11,850,960,265,793. Immediately
launching Wave 15, its first two ranges (Wave 15A) completed A3 + B 5 = C 19 for
C ∈ [1..105] (+1,072,360,709 pairs, 74.3% of 2128 ) and A3 + B 5 = C 23 for C ∈ [1..46]
(+388,447,989 pairs, 51.5% of 2128 ) with 0 hits, advancing our cumulative overflow-free
128-bit frontier to 11,852,421,074,491 certified pairs (11.8524 trillion, 0 counterexamples) (Lean 4 Theorem 8, Check 6), while Wave 15B sweeps (3, 5, 7) toward 15+ trillion. All 8 standalone Lean 4.36.0 theorems in BealCycle21.lean compile with 0 warnings under -DwarningAsError=true and 0 sorry (187 cumulative across Papers #1–#18;
audited in lean cycle21 axioms.txt), verify beal paper18.py passes AST AUDIT: 0/0/0
across Checks 1–6, and det rref 128.c compiles cleanly under -Wall -Wextra -Werror.
Open Problems for the Cluster.
1. Scaling the 128-Bit CRT Engine to q0 = 17 (N = 7803, dim = 865) and q0 = 19
(N = 9747, dim = 1081): Extend det rref 128.c with OpenMP parallel Gaussian
elimination across 45–60 16-digit primes to resolve xℓr + y ℓs = 17k z 3 and 19k z 3 (2 | xy)
beyond [2, Theorem 1.5] (including ℓ = 7, 11, 13).
2. All-Exponent n ≥ 2 Closure for x14r + y 14s = 17k z n : Since 17 ∈ Q19 already resolves
all primes p ≥ 5, p ̸= 7 via Paper #14 [12] and 17 ≡ 1 (mod 8) allows n = 2 locally,
combine n = 3 (Problem 1) with Darmon–Merel / Hilbert modular forms at n = 2
(x14r + y 14s = 17z 2 ).
3. The Diagonal Prime ℓ = q0 on xq0 r + y q0 s = q0k z 3 (q0 ∈ {7, 11, 13}): Because ℓ = q0
ramifies wildly on EBVY,q0 /q02 and forces q0 | (xr + y s ) (reducing to q0 | (x + y) after setting
r = s = 1), combine q0 -adic cyclotomic descent with Kraus–Oesterlé / Billerey–Chen–
Dieulefait–Freitas multi-Frey methods to close the remaining diagonal exponents.

References
[1] C. Breuil, B. Conrad, F. Diamond, and R. Taylor, On the modularity of elliptic curves over
Q: wild 3-adic exercises, J. Amer. Math. Soc. 14 (2001), no. 4, 843–939.
[2] M. A. Bennett, V. Vatsal, and S. Yazdani, Ternary Diophantine equations of signature
(p, p, 3), Compos. Math. 140 (2004), no. 6, 1399–1416.
[3] J. E. Cremona, Algorithms for Modular Elliptic Curves, 2nd ed., Cambridge Univ. Press,
Cambridge (1997).
[4] H. Darmon and L. Merel, Winding quotients and some variants of Fermat’s Last Theorem,
J. Reine Angew. Math. 490 (1997), 81–100.

5


[5] M. A. Kenku, On the number of Q-isomorphism classes of elliptic curves in each Q-isogeny
class, J. Number Theory 15 (1982), no. 2, 199–202.
[6] G. Ligozat, Courbes modulaires de genre 1, Bull. Soc. Math. France Mém. 43 (1975), 5–80.
[7] B. Mazur, Rational isogenies of prime degree, Invent. Math. 44 (1978), 129–162.
[8] L. Merel, Universal Fourier expansions of modular forms, On Artin’s Conjecture for Odd
2-Dimensional Representations, Lecture Notes in Math. 1585, Springer (1994), 59–94.
[9] K. A. Ribet, On modular representations of Gal(Q/Q) arising from modular forms, Invent.
Math. 100 (1990), 431–476.
[10] J. H. Silverman, Advanced Topics in the Arithmetic of Elliptic Curves, Graduate Texts in
Math. 151, Springer-Verlag, New York (1994).
[11] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Ann. of Math. (2) 141
(1995), no. 3, 443–551.
[12] L. Eriksson, Universal Q(ζ7 )+ Cubic Splitting, Complete All-Prime p ∤ H7 Elimination
on Signature (7, 7, p), Good-Reduction GQp Closure of x14r + y 14s = dz p for All p ≥ 5,
Unified All-Signature Second Case p ∤ z, and a 6.8924-Trillion-Pair Frontier, AIRR
ARR-2026-5SD9EDKGVQ9C492S (2026).
[13] L. Eriksson, Exact 7-Prime CRT Resultants of T2 ∓ 3I on S2 (Γ0 (675))+ , All-Prime ℓ ≥ 7
Resolution of x2ℓr + y 2ℓs = 5k z 3 , Complete 4-Parameter All-Exponent Resolution of x14r +
y 14s = 5k z n , and a 9.2157-Trillion-Pair Frontier, AIRR ARR-2026-0VG76Z7HN590GTFN
(2026).
[14] L. Eriksson, 145-Dimensional 8-Prime CRT Resultants on S2 (Γ0 (1323))+ , Complete AllPrime Resolution of xℓr + y ℓs = 7k z 3 (ℓ ≥ 11) and xℓr + y ℓs = 3k z 3 (ℓ ≥ 5) with 2 | xy,
and a 9.2425-Trillion-Pair Frontier, AIRR ARR-2026-7H51110RDQ844TMA (2026).
[15] L. Eriksson, 505-Dimensional Sturm-Bound Eisenstein Reducibility on S2 (Γ0 (4563))+ ⊗F7 ,
Resolution of x7r + y 7s = 13k z 3 (2 | xy) Beyond Bennett–Vatsal–Yazdani, Complete 4Parameter All-Exponent Resolution of x14r + y 14s = 13k z n , and an 11.2917-Trillion-Pair
Frontier, AIRR ARR-2026-1W1XE3KRCY8648PY (2026).

6

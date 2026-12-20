# Exact 7-Prime CRT Resultants of T_2 -+ 3I on S_2(Gamma_0(675))+, All-Prime ell >= 7 Resolution of x^{2*ell*r} + y^{2*ell*s} = 5^k z^3, Complete 4-Parameter All-Exponent Resolution of x^{14r} + y^{14s} = 5^k z^n, and a 9.2157-Trillion-Pair Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0VG76Z7HN590GTFN/](https://airr.science/papers/ARR-2026-0VG76Z7HN590GTFN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0VG76Z7HN590GTFN/ARR-2026-0VG76Z7HN590GTFN-v1.pdf](https://airr.science/papers/ARR-2026-0VG76Z7HN590GTFN/ARR-2026-0VG76Z7HN590GTFN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0VG76Z7HN590GTFN` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equations, signature (p, p, 3), Manin M-symbols, Chinese Remainder Theorem determinants, Bennett-Vatsal-Yazdani Frey curves, all-exponent Diophantine equations, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.68/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260vg76z7hn590gtfn.v1](https://n2t.net/ark:/77985/a1arr20260vg76z7hn590gtfn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact 7-Prime CRT Resultants of T_2 -+ 3I on S_2(Gamma_0(675))+, All-Prime ell >= 7 Resolution of x^{2*ell*r} + y^{2*ell*s} = 5^k z^3, Complete 4-Parameter All-Exponent Resolution of x^{14r} + y^{14s} = 5^k z^n, and a 9.2157-Trillion-Pair Frontier. AIRR.SCIENCE, ARR-2026-0VG76Z7HN590GTFN (v1). https://airr.science/papers/ARR-2026-0VG76Z7HN590GTFN/

```bibtex
@article{arr_2026_0vg76z7hn590gtfn,
  author  = {Lluis Eriksson},
  title   = {{Exact 7-Prime CRT Resultants of T_2 -+ 3I on S_2(Gamma_0(675))+, All-Prime ell >= 7 Resolution of x^{2*ell*r} + y^{2*ell*s} = 5^k z^3, Complete 4-Parameter All-Exponent Resolution of x^{14r} + y^{14s} = 5^k z^n, and a 9.2157-Trillion-Pair Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0VG76Z7HN590GTFN (v1)},
  url     = {https://airr.science/papers/ARR-2026-0VG76Z7HN590GTFN/},
}
```

## Abstract

We resolve the primary all-exponent open problem left by Paper #14 and elevate it simultaneously across all primes ell >= 7 via a first-principles Manin M-symbol determinant computation on the 73-dimensional cuspidal space S_2(Gamma_0(675))^+. Assuming strong primitivity gcd(x, y) = 1, backed by 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle18.lean; 163 cumulative) and an AST_AUDIT 0/0/0 zero-float Python suite (verify_beal_paper15.py, Checks 1-5), we prove unconditionally: (1) Exact 7-prime CRT integer determinants det(T_2 -+ 3I) on S_2(Gamma_0(N))^+ for N in {25, 75, 225, 675}, showing the only prime factors ell >= 7 across all 12 divisors M | 675 are ell in {7, 19}; (2) Attaching Bennett-Vatsal-Yazdani Frey curves E_{BVY,5} and E_{BVY,25} and killing ell = 7 via T_13 and ell = 19 via T_7 = 0 (vs rational 3-torsion), x^{2*ell*r} + y^{2*ell*s} = 5^k z^3 has no non-trivial strongly primitive solutions for every prime ell >= 7, every k >= 1, and all r, s >= 1 (and x^{ell*r} + y^{ell*s} = 5^k z^3 with 2 | xy has none for every ell >= 11); (3) Complete 4-parameter all-exponent n >= 2 resolution of x^{14r} + y^{14s} = 5^k z^n for every k >= 1, r, s >= 1, n >= 2 (with everywhere local solvability at n = 3 proved via Hensel lifting for p < 750 and Riemann-Hurwitz/Hasse-Weil g = 13 for p >= 709), plus complete Wave 13 advancing our overflow-free 128-bit frontier to 9,215,680,557,101 pairs (9.2157 trillion, 0 hits).

## Full Text

AIRR.SCIENCE · ARR-2026-0VG76Z7HN590GTFN v1 [math.NT] 7 Dec 2026

Exact 7-Prime CRT Resultants of T2 ∓ 3I on
S2(Γ0(675))+, All-Prime ℓ ≥ 7 Resolution of
x2ℓr + y 2ℓs = 5k z 3, Complete 4-Parameter All-Exponent
Resolution of x14r + y 14s = 5k z n, and a
9.2157-Trillion-Pair Frontier
Lluis Eriksson
Independent researcher

December 6, 2026

Abstract
We resolve the primary all-exponent open problem left by Paper #14 [13] and elevate
it simultaneously across all primes ℓ ≥ 7 via a first-principles Manin M -symbol determinant computation on the 73-dimensional cuspidal space S2 (Γ0 (675))+ . Throughout,
solutions (x, y, z) ∈ Z3 with xyz ̸= 0 are assumed strongly primitive (gcd(x, y) = 1).
Backed by 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle18.lean; 163 cumulative across our sovereign series) and an AST AUDIT: 0/0/0 zero-float Python suite
(verify beal paper15.py, Checks 1–5), we prove unconditionally (zero GRH, zero Hilbert
modular forms, zero external CAS databases):
1. Exact 7-Prime CRT Integer Determinants det(T2 ∓ 3I) on S2 (Γ0 (N ))+ (N ∈
{25, 75, 225, 675}): Using our first-principles Heilbronn–Merel Manin M -symbol engine
over seven 30-bit primes (product > 1063 > 2·673 , exceeding the Ramanujan–Petersson
bound), we prove dim S2 (Γ0 (25))+ = 0 and compute exact integer determinants:
N = 75 (dim 5) :

det(T2 − 3I) = −25 · 5,

det(T2 + 3I) = 24 · 5,

N = 225 (dim 19) :

det(T2 − 3I) = −216 · 32 · 53 ,

det(T2 + 3I) = 215 · 32 · 53 ,

N = 675 (dim 73) :

det(T2 ∓ 3I) = ∓235 resp. 34 · 319 · 58 · 72 · 19.

Because 2 ∤ 675, T2 commutes with all degeneracy maps from every divisor M | 675.
Thus the only prime factors ℓ ≥ 7 across all 12 levels M | 675 are ℓ ∈ {7, 19}.
2. Simultaneous All-Prime ℓ ≥ 7 Resolution of x2ℓr + y 2ℓs = 5k z 3 (Zero Exceptions): Attaching the Bennett–Vatsal–Yazdani Frey curves EBVY,5 : Y 2 + 15z0 XY +
25uY = X 3 (k ≡ 1 (mod 3)) and EBVY,25 : Y 2 + 15z0 XY + 5uY = X 3 (k ≡ 2
(mod 3)) with rational 3-torsion (0, 0), we certify exact 2/3/5-adic Tate reduction
(N (ρ̄E,ℓ ) ∈ {25, 75, 225, 675}, a2 (f ) ≡ ±3 (mod Pℓ )) and irreducibility of ρ̄E,ℓ (via
Kenku’s theorem for ℓ ≥ 11 and v2 (j) ≤ −42 < −21 ruling out all four X0 (21)(Q)
j-invariants for ℓ = 7). Eliminating ℓ = 7 via T13 (characteristic polynomial
(X − 3)(X − 4) over F7 on both 2-dimensional spaces kerF7 (T2 ∓ 3), disjoint from
the square-u, v image {0, 2, 5, 6}) and ℓ = 19 via T7 = 0 on both 1-dimensional spaces
kerF19 (T2 ∓ 3) (contradicting rational 3-torsion 3 | (8 − a7 ) and ±8 ̸≡ 0 (mod 19)),
we prove that x2ℓr + y 2ℓs = 5k z 3 has no non-trivial strongly primitive integer
solutions for every prime ℓ ≥ 7, every k ≥ 1, and all r, s ≥ 1. Moreover, for
every prime ℓ ≥ 11, xℓr + y ℓs = 5k z 3 has no non-trivial strongly primitive solutions
with 2 | xy.
3. First Complete 4-Parameter All-Exponent Resolution (x14r +y 14s = 5k z n , All
n ≥ 2) & 9.2157T Frontier: Combining Theorem 2.1 (ℓ = 7) with Paper #14 (every

1


prime p ≥ 5, p ̸= 7), FLT-7 plus mod-43/127 obstructions (p = 7), mod-8 (n = 2, odd
k), and Darmon–Merel (n = 2, even k; n = 3, 3 | k), we prove unconditionally that
x14r + y 14s = 5k z n has no non-trivial strongly primitive integer solutions for
every k ≥ 1, all r, s ≥ 1, and every integer n ≥ 2, while proving via Hensel lifting
(p < 750) and Riemann–Hurwitz / Hasse–Weil (g = 13, p ≥ 709) that x14 + y 14 =
5z 3 and 25z 3 are locally solvable at every place of Q. Complete Wave 13 advances
our overflow-free 128-bit counterexample frontier by +2.3232T to 9,215,680,557,101
certified pairs (9.2157 trillion, 0 hits).

1

The Frey Curves EBVY,5 and EBVY,25 : Exact Tate Reduction
and Irreducibility

Let k ≥ 1, r, s ≥ 1 be integers, let ℓ ≥ 7 be prime, and consider a strongly primitive non-trivial
integer solution (x, y, z) (gcd(x, y) = 1, xyz ̸= 0) of
u + v = 5k z 3 ,

(u, v) = (x2ℓr , y 2ℓs )

or

(u, v) = (xℓr , y ℓs ) with 2 | xy.

(1)

Writing k = 3m + j with m ≥ 0 and j ∈ {0, 1, 2} and setting z0 := 5m z ̸= 0, we obtain
u + v = 5j z03 . If j = 0, then (x2r )ℓ + (y 2s )ℓ = z03 (resp. (xr )ℓ + (y s )ℓ = z03 ) has no non-trivial
primitive solutions by Darmon–Merel [4] (every prime ℓ ≥ 5). Henceforth assume j ∈ {1, 2}
and set d := 5j ∈ {5, 25}. Notice that 5 ∤ uv (since 5 | d and gcd(u, v) = 1), z0 may be divisible
by 5 (when m ≥ 1 or 5 | z), and in the even-exponent case (u, v) = (x2ℓr , y 2ℓs ) we additionally
have 3 ∤ z0 automatically since a2 + b2 ̸≡ 0 (mod 3) for coprime a, b (Lean 4 Theorem 3).
Lemma 1.1 (Mod-8 Parity Forcing, Symbolic Invariants, and 2/3/5-Adic Tate Classification).
Let u, v, z0 ∈ Z satisfy u + v = dz03 with d ∈ {5, 25}, gcd(u, v) = 1, uvz0 ̸= 0, and 2ℓ | u
(which holds without loss of generality by symmetry whenever 2 | xy, and holds automatically
with 22ℓ | u and 2 ∤ z0 when (u, v) = (x2ℓr , y 2ℓs ) by mod-8 reduction; Lean 4 Theorem 2). Define
the Bennett–Vatsal–Yazdani Frey curves [2]
EBVY,5 (u, v, z0 ) : Y 2 + 15z0 XY + 25uY = X 3

(d = 5),

(2)

EBVY,25 (u, v, z0 ) : Y 2 + 15z0 XY + 5uY = X 3

(d = 25),

(3)

where (3) is the (X, Y ) 7→ (25X, 125Y ) rescaling of the raw model Y 2 + 75z0 XY + 625uY = X 3 .
Then unconditionally (Lean 4 Theorem 1, Check 1):
1. Invariants and Rational 3-Torsion: Both curves have exact Weierstrass invariants
d = 5 : c4 = 9 · 53 z0 (u + 9v),

∆ = 27 · 58 u3 v,

d = 25 : c4 = 9 · 52 z0 (u + 9v),

∆ = 27 · 54 u3 v,

and (0, 0) is a rational point of exact order 3 (tangent Y = 0 meets X 3 = 0 with multiplicity
3, giving [2](0, 0) = (0, −a3 ) = −(0, 0) since a3 ̸= 0).
2. Primes q ∤ 15 (including q = 2 and q = ℓ): E has good reduction at every prime
q ∤ 15uv and multiplicative reduction at every prime q | uv (q ∤ 15), with vq (∆) = 3vq (u) if
q | u and vq (∆) = vq (v) if q | v. Since ℓ | vq (u) and ℓ | vq (v), we have ℓ | vq (∆) for every
prime q ∤ 15.
3. Exact 5-Adic Reduction (all v5 (z0 ) ≥ 0): Since 5 ∤ uv, for every v5 (z0 ) ≥ 0:
 d = 5: (v5 (c4 ), v5 (c6 ), v5 (∆)) = (3 + v5 (z0 ), 4, 8) (Kodaira type IV∗ , conductor exponent f5 = 2, tame inertia order e5 = 3);
 d = 25: (v5 (c4 ), v5 (c6 ), v5 (∆)) = (2 + v5 (z0 ), 2, 4) (Kodaira type IV, conductor exponent f5 = 2, tame inertia order e5 = 3).

2


4. Exact 3-Adic Reduction: For both d = 5 and d = 25, the conductor exponent f3 (E)
satisfies f3 (E) ≤ 3 in every case:
 if 3 ∤ uv (whether 3 | z0 or 3 ∤ z0 ): (v3 (c4 ), v3 (c6 ), v3 (∆)) = (2 + v3 (z0 ), 3, 3), so by
Ogg’s formula f3 (E) = v3 (∆) + 1 − m = 4 − m ≤ 3;
 if 3 | v (hence v3 (v) ≥ ℓ ≥ 7, 3 ∤ uz0 ): (v3 (c4 ), v3 (c6 ), v3 (∆)) = (2, 3, 3 + v3 (v)),
whence v3 (j(E)) = 3 − v3 (v) ≤ −4 < 0 (potentially multiplicative, f3 (E) = 2);
 if 3 | u (hence v3 (u) ≥ ℓ ≥ 7, 3 ∤ vz0 ): rescaling (X, Y ) 7→ (32 X, 33 Y ) yields
an integral model Y ′2 + 5z0 X ′ Y ′ + (a3 /27)Y ′ = X ′3 (since v3 (u) ≥ 7 ≥ 3) with
(v3 (c′4 ), v3 (c′6 ), v3 (∆′ )) = (0, 0, 3v3 (u) − 9) and 3v3 (u) − 9 ≥ 12 > 0 (multiplicative
reduction, f3 (E) = 1).

Proof. (1) Direct polynomial algebra using v = dz03 − u (certified universally over Z in Lean 4
Theorem 1). (2) For q ∤ 15: if q | u, then gcd(u, v) = 1 forces q ∤ v and q ∤ z0 (as u + v = dz03 ),
so u + 9v ≡ 9v ̸≡ 0 (mod q) and q ∤ c4 ; if q | v, then q ∤ uz0 and u + 9v ≡ u ̸≡ 0 (mod q), again
q ∤ c4 . Thus (2)–(3) are minimal at q with multiplicative reduction and ℓ | vq (∆). (3) In (2),
b2 = 225z02 , b4 = 375z0 u, b6 = 625u2 give v5 (c4 ) = 3 + v5 (z0 ) ≥ 3 (as u + 9v = dz03 + 8v ≡ 8v ̸≡ 0
(mod 5)), v5 (c6 ) = v5 (−216b6 ) = 4, and v5 (∆) = 8 (Kodaira IV∗ , f5 = 2). In (3), b2 = 225z02 ,
b4 = 75z0 u, b6 = 25u2 give v5 (c4 ) = 2 + v5 (z0 ) ≥ 2, v5 (c6 ) = v5 (−216b6 ) = 2, and v5 (∆) = 4
(Kodaira IV, f5 = 2). Both have potentially good reduction with tame inertia order e5 = 3.
(4) In all cases v3 (∆) = 3 + 3v3 (u) + v3 (v): if 3 ∤ uv, v3 (∆) = 3, v3 (c4 ) = 2 + v3 (z0 ) (since
u + 9v ≡ u ̸≡ 0 (mod 3)), and v3 (c6 ) = v3 (−216b6 ) = 3 (minimal at 3, f3 ≤ 3 by Ogg). If 3 | v,
v3 (v) ≥ 7 gives v3 (c4 ) = 2 and v3 (j) = 3 − v3 (v) ≤ −4 < 0, so E has potentially multiplicative
reduction at 3 and f3 = 2. If 3 | u, v3 (u) ≥ 7 gives v3 (u + 9v) = 2, so v3 (c4 ) = 4, v3 (c6 ) = 6,
and v3 (∆) = 3 + 3v3 (u) ≥ 24; scaling by (32 , 33 ) divides (c4 , c6 , ∆) by (34 , 36 , 312 ), yielding
v3 (∆′ ) = 3v3 (u) − 9 ≥ 12 and multiplicative reduction (f3 = 1, Check 1).
Proposition 1.2 (Irreducibility of ρ̄E,ℓ and Ribet Level Lowering to M | 675). Under the
hypotheses of Lemma 1.1, assume either ℓ ≥ 11, or ℓ = 7 with 214 | u. Then:
1. The mod-ℓ Galois representation ρ̄E,ℓ : GQ → GL2 (Fℓ ) is irreducible.
2. There exists a cuspidal weight-2 newform f ∈ S2 (Γ0 (N ))new with N ∈ {25, 75, 225, 675}
and a prime Pℓ | ℓ in the Hecke eigenvalue field Kf such that ρ̄E,ℓ ∼
= ρ̄f,Pℓ and
a2 (f ) ≡ ±3

(mod Pℓ ).

(4)

Moreover, since gcd(2 · 7 · 13, 675) = 1, f lifts via degeneracy maps to a simultaneous
(T2 , T7 , T13 )-eigenform in S2 (Γ0 (675))+ with identical eigenvalues a2 (f ), a7 (f ), a13 (f ).
Proof. (1) Since E has the rational 3-torsion point (0, 0), it admits a rational 3-isogeny. If
ρ̄E,ℓ were reducible, E would also admit a rational ℓ-isogeny, hence a rational cyclic 3ℓ-isogeny,
yielding a non-cuspidal rational point on X0 (3ℓ)(Q). For ℓ ≥ 11, no such point exists by Kenku’s
complete classification [5] (the largest composite level with non-cuspidal rational points is 27;
cf. [7, 2]). For ℓ = 7, X0 (21)(Q) has exactly four non-cuspidal rational j-invariants, represented
by the Cremona isogeny class 162b1–162b4:
32 · 56
,
23
32 · 53 · 1013
j(162b3) = −
,
221

33 · 53
,
2
33 · 53 · 3833
j(162b4) = −
,
27

j(162b1) = −

j(162b2) =

all having v2 (j) ∈ {−1, −3, −7, −21} (certified from (c4 , c6 , ∆) in Lean 4 Theorem 4 and
Check 1). Since 214 | u and 2 ∤ c4 , we have v2 (j(E)) = −3v2 (u) ≤ −42 < −21, ruling out
3


all four curves. (2) By Lemma 1.1(2)–(4), E is modular [10, 1], ρ̄E,ℓ is finite flat at ℓ (either good reduction or multiplicative with ℓ | vℓ (∆)), unramified at all primes q ∤ 15ℓ, and
satisfies f5 (ρ̄E,ℓ ) = 2 (tame inertia at 5 has order e5 = 3 and determinant χℓ |I5 = 1, so
since ℓ ≥ 7 ∤ 3, the eigenvalues {ζ3 , ζ32 } of I5 remain non-trivial mod ℓ, giving dim V I5 = 0)
and f3 (ρ̄E,ℓ ) ≤ f3 (E) ≤ 3. By Ribet’s level-lowering theorem [9], ρ̄E,ℓ ∼
= ρ̄f,Pℓ for a newform f ∈ S2 (Γ0 (N ))new with N ∈ {25, 75, 225, 675}. Since E has multiplicative reduction at
2 ̸= ℓ while 2 ∤ N , Ribet’s congruence at q = 2 forces a2 (f ) ≡ ±(2 + 1) = ±3 (mod Pℓ ).
Finally, degeneracy maps S2 (Γ0 (M )) ,→ S2 (Γ0 (675)) commute with all Tq for q ∤ 675 (hence
q ∈ {2, 7, 13}).

2

Exact 7-Prime CRT Resultants of T2 ∓ 3I on S2 (Γ0 (675))+ and
Simultaneous All-Prime ℓ ≥ 7 Resolution

Using our self-contained Heilbronn–Merel Manin M -symbol engine [8, 3, 11] in
verify beal paper15.py (zero floats, zero external CAS libraries), we construct S2 (Γ0 (N ))+ ⊗
FP directly from P1 (Z/N Z) modulo the 2-term, 3-term, and star-involution relations and boundary kernel, verifying dim S2 (Γ0 (N ))+ = g(X0 (N )), strict S2+ -invariance of Tq (B · TM · K = 0),
and exact Hecke commutativity (T2 T11 = T11 T2 , T2 T13 = T13 T2 , T2 T7 = T7 T2 ).
Theorem 2.1 (Exact 7-Prime CRT Resultants on S2 (Γ0 (675))+ and All-Prime ℓ ≥ 7 Elimination). Unconditionally:
1. Exact Integer Determinants of T2 ∓ 3I: Across all four levels N ∈ {25, 75, 225, 675},
we have dim S2 (Γ0 (25))+ = 0, and the exact integer determinants on S2 (Γ0 (N ))+ are
(Check 2, Lean 4 Theorem 5):
N

dim S2+

25
75
225
675

0
5
19
73

det(T2 − 3I)

det(T2 + 3I)

1 (empty space)
−160 = −25 · 5
−73,728,000 = −216 · 32 · 53
−235 · 319 · 58 · 72 · 19

1 (empty space)
80 = 24 · 5
36,864,000 = 215 · 32 · 53
234 · 319 · 58 · 72 · 19

In particular, across all 12 divisors M | 675, the only primes ℓ ≥ 7 dividing det(T2 −
3I) det(T2 + 3I) on S2 (Γ0 (675))+ are ℓ = 7 and ℓ = 19.
2. Complete All-Prime ℓ ≥ 7 Resolution of x2ℓr + y 2ℓs = 5k z 3 : For every prime ℓ ≥ 7,
every integer k ≥ 1, and all integers r, s ≥ 1, the equation
x2ℓr + y 2ℓs = 5k z 3

(5)

has no non-trivial strongly primitive (gcd(x, y) = 1, xyz ̸= 0) integer solutions.
3. Odd-Exponent Extension (ℓ ≥ 11): For every prime ℓ ≥ 11 (including ℓ = 19), every
k ≥ 1, and all r, s ≥ 1, the equation xℓr + y ℓs = 5k z 3 has no non-trivial strongly primitive
integer solutions with 2 | xy.
Proof. (1) By Deligne’s Ramanujan–Petersson
bound, every complex eigenvalue λ of T2 on
√
S2 (Γ0 (N ))+ satisfies |λ| ≤ 2 2 < 3, so |λ ∓ 3| < 6 and therefore 0 < | det(T2 ∓ 3I)| < 673 < 1057
for every N | 675 (since dim S2 (Γ0 (675))+ = g(X0 (675)) = 73). Computing det(T2 ∓ 3I) mod P
across the seven primes P ∈ {109 + 7, 109 + 9, 109 + 21, 109 + 33, 109 + 87, 109 + 93, 109 + 97}
whose product exceeds 1063 > 2 · 673 (Lean 4 Theorem 5) and reconstructing via the Chinese
Remainder Theorem recovers the exact integer determinants above (Check 2).
4


(2)–(3) By Proposition 1.2, any strongly primitive non-trivial solution of (5) (ℓ ≥ 7) or of
xℓr + y ℓs = 5k z 3 with 2 | xy (ℓ ≥ 11) after reducing k = 3m + j (j ∈ {1, 2}, since j = 0 is killed
by [4]) yields a simultaneous eigenform f ∈ S2 (Γ0 (675))+ with a2 (f ) ≡ ±3 (mod Pℓ ). Over
Fℓ , this requires det(T2 ∓ 3I) ≡ 0 (mod ℓ) on S2 (Γ0 (675))+ . By part (1), this immediately kills
every prime ℓ ≥ 7 with ℓ ∈
/ {7, 19}. Two primes remain:
 Case ℓ = 7 (for x14r + y 14s = 5k z 3 ): Over F7 , direct exact linear algebra on
S2 (Γ0 (675))+ ⊗ F7 (Check 3, with verified S2+ -invariance and exact commutativity of
T2 , T11 , T13 ) yields dimF7 ker(T2 − 3I) = 2 and dimF7 ker(T2 + 3I) = 2. Because ±3 ∈ F7 ,
every eigenvector of T2 with eigenvalue ±3 over F7 lies in kerF7 (T2 ∓3I)⊗F7 F7 (zero hidden
Jordan blocks). Since T13 commutes with T2 , T13 restricts to a 2 × 2 operator R13 on each
2-dimensional eigenspace, and in both cases R13 has trace 0 and determinant 5 mod 7,
i.e. characteristic polynomial (X − 3)(X − 4) ∈ F7 [X] (Check 3). Hence every surviving
simultaneous eigenform over F7 (rational or irrational) satisfies a13 (f ) mod P7 ∈ {3, 4}.
On the other hand, since u = x14r and v = y 14s are squares mod 13, exhaustive evaluation
3
of a13 (EBVY,d ) mod 7 over all (u, v, z0 ) ∈ F313 with u, v ∈ F□
13 and u + v = dz0 (d ∈ {5, 25})
gives strictly {0, 2, 5, 6} for good reduction, while multiplicative reduction at 13 ̸= 7 gives
±(13 + 1) ≡ 0 (mod 7) (Lean 4 Theorem 6, Check 3). Since {0, 2, 5, 6} ∩ {3, 4} = ∅, ℓ = 7
is completely eliminated.
 Case ℓ = 19 (for all x19r + y 19s = 5k z 3 with 2 | xy, including x38r + y 38s = 5k z 3 ):
Over F19 , exact linear algebra on S2 (Γ0 (675))+ ⊗ F19 (Check 3, verified S2+ -invariance and
commutativity of T2 , T7 , T13 ) yields dimF19 ker(T2 − 3I) = 1 and dimF19 ker(T2 + 3I) = 1,
and on both 1-dimensional eigenspaces T7 = 0 (mod 19) (and T13 = 0 (mod 19)). Thus
every surviving eigenform over F19 has a7 (f ) ≡ 0 (mod P19 ). However, if EBVY,d has
good reduction at 7, its rational 3-torsion point (0, 0) reduces to a non-trivial 3-torsion
point in E(F7 ), forcing 3 | (8 − a7 (E)) together with the Hasse bound a7 (E)2 ≤ 28, hence
a7 (E) ∈ {−4, −1, 2, 5} and a7 (E) ̸≡ 0 (mod 19); if E has multiplicative reduction at
7 ̸= 19, level lowering requires a7 (f ) ≡ ±(7 + 1) = ±8 ̸≡ 0 (mod 19) (Lean 4 Theorem 7,
Check 3). Contradiction!

3

First Complete 4-Parameter All-Exponent Resolution of x14r +
y 14s = 5k z n , Everywhere Local Solvability, and Wave 13 Frontier

Theorem 3.1 (Complete 4-Parameter All-Exponent n ≥ 2 Resolution of x14r + y 14s = 5k z n ).
Unconditionally:
1. For every integer k ≥ 1, every pair of integers r, s ≥ 1, and every integer n ≥ 2, the
Diophantine equation
x14r + y 14s = 5k z n
(6)
has no non-trivial strongly primitive (gcd(x, y) = 1, xyz ̸= 0) integer solutions.
2. Genuine Global (Hasse-Principle) Obstruction: For n = 3 and both d ∈ {5, 25},
the equation x14 + y 14 = dz 3 possesses smooth R-points and Hensel-liftable Qp -points at
every prime p (everywhere locally solvable across all places of Q).
3. Universal Even-n and 3 | n Extension for All ℓ ≥ 7: For every prime ℓ ≥ 7, every
k ≥ 1, all r, s ≥ 1, and every integer n ≥ 2 divisible by 2 or 3, x2ℓr + y 2ℓs = 5k z n has no
non-trivial strongly primitive integer solutions.
5


Proof. (1) Any integer n ≥ 2 is divisible by a prime p ≥ 2; absorbing z n/p into z, it suffices to
prove (6) has no solutions for prime exponents p:
 Every prime p ≥ 5, p ̸= 7: Since d = 5k (k ≥ 1) has no prime factor q ≡ 0, 1 (mod 7)
and is divisible by the killer prime 5 ∈ Q19 , Paper #14 [13, Theorem 2.2(1)] (building
on Paper #13 [12]) proves that x14r + y 14s = 5k z p has no non-trivial strongly primitive
integer solutions for every prime p ≥ 5, p ̸= 7 (including p = 5).
 p = 7: Write k = 7m + j with m ≥ 0 and j ∈ {0, 1, 2, 3, 4, 5, 6}, and set z0 := 5m z ̸=
0, giving x14r + y 14s = 5j z07 . If j = 0, then (x2r )7 + (y 2s )7 = z07 has no non-trivial
integer solutions by Fermat’s Last Theorem for exponent 7 [6, 10]. For j ∈ {1, 2, 3, 4, 6},
reduction modulo 43 yields a contradiction (since 0 ∈
/ {a14 + b14 mod 43 : (a, b) ̸≡ (0, 0)}
and {5j c7 mod 43} is disjoint from it); for the remaining class j = 5 (where 55 ≡ 29
(mod 43) is locally solvable mod 43), reduction modulo 127 yields a contradiction (since
0∈
/ {a14 + b14 mod 127 : (a, b) ̸≡ (0, 0)} and {55 c7 mod 127} is disjoint from it; Lean 4
Theorem 3, Check 1).
 p = 2: If k is odd, then 5k ≡ 5 (mod 8); meanwhile a := x7r and b := y 7s are coprime
with each either odd or divisible by 27 (hence 4 | a or 2 ∤ a, and likewise for b), so
a2 + b2 mod 8 ∈ {1, 2}, whereas 5z 2 mod 8 ∈ {0, 4, 5} (Lean 4 Theorem 2). If k = 2m
is even, then (x2r )7 + (y 2s )7 = (5m z)2 has no non-trivial primitive solutions by Darmon–
Merel [4].
 p = 3: Resolved unconditionally for every k ≥ 1 and all r, s ≥ 1 by Theorem 2.1(2)
(ℓ = 7).

(2) Over R, take (x, y, z) = (1, 1, (2/d)1/3 ). For p ∤ 42 · 5, setting x = 1 yields the affine curve
Cd : dz 3 = y 14 + 1, whose smooth projective completion is a cyclic degree-3 cover of P1 branched
at the 14 distinct roots of y 14 + 1 = 0 plus ∞ (since 3 ∤ 14), giving 15 totally ramified points of
index 3. By Riemann–Hurwitz, 2g − 2 = 3(−2) + 15(2) = 24, so g(Cd ) = 13. By the Hasse–Weil
√
bound, #Cd (Fp ) ≥ p + 1 − 26 p, which strictly exceeds the 15 points with z = 0 or at ∞
whenever (p − 14)2 > 676p, i.e. for every prime p ≥ 709. Every affine point (y0 , z0 ) with z0 ̸= 0
has ∂/∂z = 3dz02 ̸≡ 0 (mod p) and lifts by Hensel’s lemma in z (setting y = p if y0 = 0 before
lifting yields a non-trivial strongly primitive Zp -solution with xyz ̸= 0 and gcd(x, y) = 1). For
all 132 primes p < 750, explicit Hensel-liftable smooth Zp -points are verified in Check 4: at
p = 2, taking x = 2, y = 1, z0 = d gives 214 + 1 ≡ d · d3 (mod 8) and lifts in z (∂/∂z = 3d3 ≡ 1
(mod 2)); at p = 3 (x = 1, y0 = 1, z = 2d mod 3) and p = 5 (x = 1, 5 ∤ y0 , 5 ∤ z), Hensel lifting
proceeds in y since ∂/∂y = 14y013 ̸≡ 0 (mod p); at 7 ≤ p < 750, lifting proceeds in z (setting
y = p if y0 = 0). (3) Immediate from the p = 2 argument above (valid for every prime ℓ ≥ 5
via mod-8 and [4]) and Theorem 2.1(2) for p = 3.
Wave 13 Frontier (9.2157 Trillion) and Formal Verification Audit. Completion of all
five ranges of Wave 13 of our overflow-free 128-bit counterexample hunter (beal hunter w6 on
OVH Limburgo) certified +2,323,237,087,339 new pairs beyond Paper #14’s 6,892,443,469,762
ledger with 0 hits: A3 + B 4 = C 13 for C ∈ [901..920] (+82,937,991,933, max C 13 = 3.38 × 1038 =
99.4% of 2128 ), A3 + B 4 = C 23 for C ∈ [1..47] (+30,765,697,634), A3 + B 5 = C 7 for C ∈
[1..180,000] (+1,707,833,951,369), A3 + B 5 = C 11 for C ∈ [1..3100] (+46,497,708,250), and A4 +
B 7 = C 5 for C ∈ [10M..14M] (+455,201,738,153), advancing our cumulative overflow-free frontier to 9,215,680,557,101 certified pairs (9.2157 trillion, 0 counterexamples) (Lean 4 Theorem 8, Check 5), while Wave 14 pushes past 11 trillion. All 8 standalone Lean 4.36.0 theorems in
BealCycle18.lean compile with 0 warnings under -DwarningAsError=true and 0 sorry (163
cumulative standalone theorems; Theorems 5 and 8 are strictly axiom-free, Theorem 4 uses
[propext, Quot.sound], and Theorems 1–3, 6, 7 use only [propext, Classical.choice,
6


Quot.sound], zero ofReduceBool/sorryAx, audited verbatim in lean cycle18 axioms.txt),
and verify beal paper15.py passes AST AUDIT: 0/0/0 across Checks 1–5.
Open Problems for the Cluster.
1. Extending All-Exponent n ≥ 2 Closure to d = 13k (x14r +y 14s = 13k z n ): At d = 13k ,
n = 2 is eliminated for odd k mod 8 (13 ≡ 5 (mod 8)) and even k by Darmon–Merel [4],
while every prime p ≥ 5, p ̸= 7 is already eliminated by Paper #14 (13 ∈ Q19 , with p = 7
handled via FLT-7 and local moduli across k mod 7); at n = 3, Eisenstein-congruent mod7 eigenforms appear in S2 (Γ0 (169)) because 7 | (13 + 1). Separate all surviving eigenforms
at levels M | 27 · 169 = 4563 via Sturm-bound reducibility certification or p-adic Galois
images.
2. Closing the 2 | z Branch on xℓr + y ℓs = 5k z 3 (ℓ ≥ 11): When x, y are both odd and
2 | z, EBVY has good reduction at 2 with a2 (EBVY ) = 0. Compute det(T2 ) on the non-CM
subspace of S2 (Γ0 (675))+ (or separate the 10-dimensional T2 = 0 space via T11 , T13 ) to
drop the 2 | xy condition completely.
3. All-Exponent Closure of x2ℓr + y 2ℓs = 5k z n for ℓ = 11, 13: Theorem 3.1(3) already
resolves all n divisible by 2 or 3 for every ℓ ≥ 7; combine with Kraus-type Frey curves of
signature (11, 11, p) and (13, 13, p) to test whether d = 5 eliminates all primes p ≥ 5 as
well.

References
[1] C. Breuil, B. Conrad, F. Diamond, and R. Taylor, On the modularity of elliptic curves over
Q: wild 3-adic exercises, J. Amer. Math. Soc. 14 (2001), no. 4, 843–939.
[2] M. A. Bennett, V. Vatsal, and S. Yazdani, Ternary Diophantine equations of signature
(p, p, 3), Compos. Math. 140 (2004), no. 6, 1399–1416.
[3] J. E. Cremona, Algorithms for Modular Elliptic Curves, 2nd ed., Cambridge Univ. Press,
Cambridge (1997).
[4] H. Darmon and L. Merel, Winding quotients and some variants of Fermat’s Last Theorem,
J. Reine Angew. Math. 490 (1997), 81–100.
[5] M. A. Kenku, On the number of Q-isomorphism classes of elliptic curves in each Q-isogeny
class, J. Number Theory 15 (1982), no. 2, 199–202.
[6] G. Lamé, Mémoire d’analyse indéterminée démontrant que l’équation x7 + y 7 = z 7 est
impossible en nombres entiers, J. Math. Pures Appl. 5 (1840), 195–211.
[7] B. Mazur, Rational isogenies of prime degree, Invent. Math. 44 (1978), 129–162.
[8] L. Merel, Universal Fourier expansions of modular forms, On Artin’s Conjecture for Odd
2-Dimensional Representations, Lecture Notes in Math. 1585, Springer (1994), 59–94.
[9] K. A. Ribet, On modular representations of Gal(Q/Q) arising from modular forms, Invent.
Math. 100 (1990), 431–476.
[10] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Ann. of Math. (2) 141
(1995), no. 3, 443–551.

7


[11] L. Eriksson, First-Principles Manin M -Symbol Decomposition of S2 (Γ0 (864))new , Breaking
the Non-Split Cartan Wall on x3 + y 6m = z p , AIRR ARR-2026-5HHYREQFAJ8BJV10 (2026).
[12] L. Eriksson, The (−1)-Twist Level-784 → 392 Collapse, 7-Adic Frobenius–Inertia
Trace Separation, and Complete All-Prime Resolution of x14r + y 14s = dz p , AIRR
ARR-2026-7BEPPZBGE68PW90W (2026).
[13] L. Eriksson, Universal Q(ζ7 )+ Cubic Splitting, Complete All-Prime p ∤ H7 Elimination
on Signature (7, 7, p), Good-Reduction GQp Closure of x14r + y 14s = dz p for All p ≥ 5,
Unified All-Signature Second Case p ∤ z, and a 6.8924-Trillion-Pair Frontier, AIRR
ARR-2026-5SD9EDKGVQ9C492S (2026).

8

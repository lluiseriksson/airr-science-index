# The (-1)-Twist Level-784 -> 392 Collapse, 7-Adic Frobenius-Inertia Trace Separation, Exact 7 | z <=> 2 | z Dichotomy on x^{7r} +- y^{7s} = 2z^p, and Complete All-Prime Resolution of the Infinite Two-Parameter Family x^{14r} + y^{14s} = dz^p

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7BEPPZBGE68PW90W/](https://airr.science/papers/ARR-2026-7BEPPZBGE68PW90W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7BEPPZBGE68PW90W/ARR-2026-7BEPPZBGE68PW90W-v1.pdf](https://airr.science/papers/ARR-2026-7BEPPZBGE68PW90W/ARR-2026-7BEPPZBGE68PW90W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7BEPPZBGE68PW90W` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equation, signature (7, 7, p), Kraus Frey curve, quadratic twist conductor collapse, 7-adic Frobenius trace separation, infinite Diophantine families, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.92/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267beppzbge68pw90w.v1](https://n2t.net/ark:/77985/a1arr20267beppzbge68pw90w.v1)

## How to Cite

> Lluis Eriksson (2026). The (-1)-Twist Level-784 -> 392 Collapse, 7-Adic Frobenius-Inertia Trace Separation, Exact 7 | z <=> 2 | z Dichotomy on x^{7r} +- y^{7s} = 2z^p, and Complete All-Prime Resolution of the Infinite Two-Parameter Family x^{14r} + y^{14s} = dz^p. AIRR.SCIENCE, ARR-2026-7BEPPZBGE68PW90W (v1). https://airr.science/papers/ARR-2026-7BEPPZBGE68PW90W/

```bibtex
@article{arr_2026_7beppzbge68pw90w,
  author  = {Lluis Eriksson},
  title   = {{The (-1)-Twist Level-784 -> 392 Collapse, 7-Adic Frobenius-Inertia Trace Separation, Exact 7 | z <=> 2 | z Dichotomy on x^{7r} +- y^{7s} = 2z^p, and Complete All-Prime Resolution of the Infinite Two-Parameter Family x^{14r} + y^{14s} = dz^p}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7BEPPZBGE68PW90W (v1)},
  url     = {https://airr.science/papers/ARR-2026-7BEPPZBGE68PW90W/},
}
```

## Abstract

We exploit a structural property unique to Kraus's degree-7 rational Frey elliptic curve E_{77}(a, b): its discriminant Delta(E_{77}(a, b)) = 2^4 * 7^2 * H_7(a, b)^2 is independent of a + b, so for any coefficient d >= 1 with no prime factor q == 1 (mod 7), gcd(d, H_7(a, b)) | 7 automatically and the Serre level stays locked in {196, 392} over Q (zero Hilbert modular forms). Backed by 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle16.lean; 147 cumulative) and an AST_AUDIT: 0/0/0 Python suite (verify_beal_paper13.py, Checks 1-5), we prove unconditionally (zero GRH): (1) Universal (-1)-twist Level-784 -> 392 collapse for 2 || (a + b) via the single universal shift (1, 1, 1) across all 32/32 classes mod 16 (and 392f1), with untwisted E_{77} failing Tate Step 3 (0/32) and v_2(j) = 8 ruling out all 11 Mazur rational j-invariants; (2) Self-contained 7-adic Frobenius-Inertia trace separation over K_7 = Q_7(7^{1/6}): Tr(Frob_{K_7}) = -4 for E_{77}^{(-1)} and 392f1 vs +4 for 392b1 (diff = 8 = 2^3), killing 392b1 for EVERY odd prime p >= 3, p != 7, plus zero surviving newforms when 2 || (a + b) and 7 | (a + b); (3) Exact dichotomy 7 | z <=> 2 | z and forced 165 | (x^r -+ y^s) (p >= 13) on x^{7r} +- y^{7s} = 2z^p, plus complete 2 nmid z annihilation on x^{7r} +- y^{7s} = 2d_0 z^p when gcd(d_0, 3*5*7*11) > 1; (4) Complete all-prime resolution of the infinite two-parameter family x^{14r} + y^{14s} = dz^p across 19 simultaneous killer primes Q_19 <= 500 (26 primes Q_26 for v_2(d) != 1), with zero-exception all-prime p >= 5 resolution (including p = 5 and p = 7 via mod 43) for x^{14r} + y^{14s} = 65z^p.

## Full Text

AIRR.SCIENCE · ARR-2026-7BEPPZBGE68PW90W v1 [math.NT] 6 Dec 2026

The (−1)-Twist Level-784 → 392 Collapse, 7-Adic
Frobenius–Inertia Trace Separation, Exact
7 | z ⇐⇒ 2 | z Dichotomy on x7r ± y 7s = 2z p, and
Complete All-Prime Resolution of the Infinite
Two-Parameter Family x14r + y 14s = dz p
Lluis Eriksson
Independent researcher

December 6, 2026

Abstract
Continuing our sovereign local-Galois attack on generalized Fermat–Beal equations [8,
9], we exploit a structural miracle unique to Kraus’s degree-7 rational Frey elliptic curve
E77 (a, b): its discriminant ∆(E77 (a, b)) = 24 · 72 · H7 (a, b)2 is completely independent of
the linear factor a + b. Consequently, for any coefficient d ≥ 1 having no prime factor
q ≡ 1 (mod 7), we have gcd(d, H7 (a, b)) | 7 automatically, so the conductor of E77 (a, b)
away from 2 and 7 is completely invariant under d. Throughout, elliptic curve labels follow
Cremona notation (e.g. 392f1 = LMFDB 392.a1, 392b1 = LMFDB 392.e1), and solutions
are called non-trivial when xyz ̸= 0. Backed by 8 standalone sorry-free Lean 4.36.0 theorems
(BealCycle16.lean; 147 cumulative across our sovereign series) and an AST AUDIT: 0/0/0
zero-float Python suite (verify beal paper13.py, Checks 1–5), we prove unconditionally
(zero GRH, zero Hilbert modular forms):
1. Universal (−1)-Twist Level-784 → 392 Collapse & Self-Contained Irreducibility: Whenever 2 ∥ (a + b), untwisted E77 (a, b) fails Tate’s Step 3 across all 32/32
coprime classes mod 16 (hence has Kodaira Type II, f2 = 4, level 784), whereas its
(−1)
quadratic twist E77 (a, b) collapses uniformly to minimal Kodaira Type III (f2 = 3,
wild e2 = 24, level 392) via the single universal shift (r, s, t) = (1, 1, 1) across all 32/32
(−1)
classes (and identically on 392f1). Moreover, v2 (j(E77 )) = 8 rules out all 11 Mazur
rational j-invariants instantaneously.
2. 7-Adic Frobenius–Inertia Trace Separation Killing 392b1 & Complete 2 ∥
(a + b), 7 | (a + b) Annihilation: Over the totally ramified degree-6 field K7 =
(−1)
Q7 (71/6 ) (residue field F7 ), both E77 (a, b) (7 ∤ a+b) and 392f1 acquire good reduction
with special fiber Y 2 = X 3 + 1/F7 and Tr(FrobK7 ) = −4, whereas 392b1 acquires
good reduction over the exact same field K7 with special fiber Y 2 = X 3 + 6/F7 and
Tr(FrobK7 ) = +4. Their difference +4−(−4) = 8 = 23 kills 392b1 for every odd prime
p ≥ 3, p ̸= 7, leaving 392f1 uniquely. When 2 ∥ (a + b) and 7 | (a + b), zero newforms
survive for every prime p ≥ 5, p ̸= 7.
3. Exact 7 | z ⇐⇒ 2 | z Dichotomy & Forced 165 | (xr ∓ y s ) on x7r ± y 7s = 2z p :
For every prime p ≥ 5, p ̸= 7, non-trivial primitive solutions of x7r ± y 7s = 2z p satisfy
7 | z ⇐⇒ 2 | z; when 2 ∤ z, ρ̄E (−1) ,p ∼
= ρ̄392f1,p forces 3 | (xr ∓ y s ) (p ≥ 5, p ̸= 7),
77

15 | (xr ∓ y s ) (p ≥ 11), and 165 | (xr ∓ y s ) (p ≥ 13). On x7r ± y 7s = 2d0 z p with
gcd(d0 , 3 · 5 · 7 · 11) > 1, the entire 2 ∤ z branch is annihilated, forcing 2 | z and
7 | (xr ± y s ) (hence 7 | z whenever v7 (d0 ) ≤ 1).
4. Complete All-Prime Resolution of the Infinite Two-Parameter Family x14r +
y 14s = dz p : For any integer d = 2k d0 ≥ 5 (k ≥ 0, d0 odd) having no prime factor
q ≡ 0, 1 (mod 7) and divisible by some q ∈ Q19 (19 primes ≤ 500, or 26 primes Q26

1


when k ̸= 1), x14r + y 14s = dz p has no non-trivial primitive integer solutions for
every prime p ≥ 5, p ∈
/ {7, q} (with k ∈ {0, 1} carrying the genuinely global modular
content, while k ≥ 2 is obstructed mod 4). Whenever d has two distinct prime factors
in Q19 , every prime p ≥ 5, p ̸= 7 is resolved with zero exceptions; combining with
a local mod-43 obstruction for p = 7 (30/42 non-zero classes mod 43, including d ∈
{5, 10, 13, 17, 26, 34, 65}), x14r + y 14s = 65z p has no non-trivial primitive solutions for
every single prime p ≥ 5.

1

Introduction: The d-Invariance Miracle of Kraus’s Curve E77

Classical resolutions of twisted generalized Fermat equations xr + y r = dz p for r ∈ {5, 13} (such
as Billerey–Chen–Dieulefait–Freitas [2] and Billerey–Chen–Dembélé–Dieulefait–Freitas [3] for
x5 + y 5 = 3z p and x13 + y 13 = 3z p ) require heavy Hilbert modular form computations over
totally real subfields of Q(ζr ) because the linear factor x + y divides the discriminant of the
standard Darmon–Frey curve, causing d to enter the Serre level directly. For degree r = 7,
however, Kraus’s rational Frey elliptic curve [6]
E77 (a, b) : Y 2 = X 3 − (a − b)2 X 2 + a4 (a, b)X + a6 (a, b),

(1)

with a4 (a, b) = −2a4 + a3 b − 5a2 b2 + ab3 − 2b4 and a6 (a, b) = a6 − 6a5 b + 8a4 b2 − 13a3 b3 + 8a2 b4 −
6ab5 + b6 , satisfies [9]
c4 (E77 (a, b)) = 24 · 7 · F4 (a, b),

∆(E77 (a, b)) = 24 · 72 · H7 (a, b)2 ,

where H7 (a, b) = (a7 + b7 )/(a + b) and F4 (a, b) = a4 − a3 b + 3a2 b2 − ab3 + b4 . Crucially, a + b
does not divide ∆(E77 (a, b)). If a7 + b7 = dcp (gcd(a, b) = 1) and d has no prime factor q ≡ 1
(mod 7), then for every odd prime q | d (q ̸= 7), the cyclotomic polynomial Φ7 (t) factors into
irreducibles of degree ord7 (q) ∈ {2, 3, 6} over Fq and therefore has no roots in Fq (so H7 (a, b) has
no roots in P1 (Fq )); moreover H7 (a, b) is always odd for coprime (a, b). Hence gcd(d, H7 (a, b)) | 7
automatically. Even if 7 | d, Lifting-the-Exponent gives v7 (H7 (a, b)) = 1 whenever 7 | (a + b),
so H7 (a, b) = wp (if 7 ∤ a + b) or 7wp (if 7 | a + b) with 7 ∤ w in every case! Thus the Serre level
of E77 (a, b) (or its (−1)-twist) stays permanently locked inside {196, 392} over Q.
Lemma 1.1 (Universal d-Invariant Transfer of the Level-196/392 Classification). Let d ≥ 1 be
any integer having no prime factor q ≡ 1 (mod 7), let p ≥ 5, p ̸= 7 be any prime (explicitly
including p = 5), and let (a, b, c) be any non-trivial primitive integer solution of a7 + b7 = dcp
with 2 ∦ (a + b). Then:
1. ρ̄E77 (a,b),p is irreducible and arises from 196a1 if 7 ∤ (a + b) (forcing 4 | ab) and from 392c1
if 7 | (a + b) (forcing 4 ∤ ab, i.e. 2 ∥ ab or 4 | (a + b)).
2. In particular, 7 | (a + b) ⇐⇒ 4 ∤ ab holds for every prime p ≥ 5, p ̸= 7, and whenever
7 | (a + b), 5 · 13 · 17 · 59 = 65,195 | (a + b) for all p ≥ 17, p ∈
/ {17, 59} (hence 456,365 | dc
whenever 7 | c or 7 | d).
Proof. Because d has no prime factor q ≡ 1 (mod 7), we have gcd(d, H7 (a, b)) | 7, so H7 (a, b) =
wp (7 ∤ a+b) or 7wp (7 | a+b, 7 ∤ w). Since v2 (j(E77 (a, b))) = 8, irreducibility for all p ≥ 5, p ̸= 7
follows purely from E77 (a, b) (Theorem 2.1(3) below and [4, Lemma 4.3]), independent of d.
Modularity [1] and Ribet level-lowering [7] yield a weight-2 newform of level 196 or 392. The
elimination of all three dimension-2 non-rational orbits at q = 3 (trace norms ∈ {±1, ±7}) [4,
Lemma 4.6] and of all six competing rational curves via q ∈ {3, 11, 13, 23} and I7 [9, Theorem 2.2]
uses only primes q ̸≡ 0, 1 (mod 7) where E77 (a, b) has good reduction regardless of d, hence
applies verbatim at p = 5 as well as all p ≥ 11 without invoking a7 + b7 = c5 . Coupling
e7 ∈ {6, 3} with e2 ∈ {3, 24} yields (1), and the P1 (Fq ) trace sweeps at q ∈ {5, 13, 17, 59} [9,
Theorem 3.1(2)] yield (2).
2


2

Universal (−1)-Twist Level-784 → 392 Collapse and 7-Adic
Trace Separation

On twisted equations a7 + b7 = dcp with 2 ∥ d, the fourth 2-adic regime 2 ∥ (a + b) (with a, b
odd) arises whenever 2 ∤ c. Write rad′ (H7 ) for the product of all distinct primes q ∈
/ {2, 7}
dividing H7 (a, b).
Theorem 2.1 (Universal (−1)-Twist Level-784 → 392 Collapse and Irreducibility). Let (a, b)
(−1)
be any pair of coprime integers with 2 ∥ (a + b), and let E77 (a, b) : Y 2 = X 3 + (a − b)2 X 2 +
a4 (a, b)X − a6 (a, b) be the (−1)-quadratic twist of E77 (a, b). Then:
(−1)

(−1)

(−1)

1. Over Z[a, b], c4 (E77 ) = c4 (E77 ), c6 (E77 ) = −c6 (E77 ), and ∆(E77 ) = ∆(E77 ) (Lean 4
(−1)
Theorem 8). In particular, v2 (c4 ) = v2 (∆) = 4, v2 (c6 ) = 5, and v2 (j(E77 )) = 8.
2. Across all 32 coprime classes (a, b) mod 16 with 2 ∥ (a + b), untwisted E77 (a, b) fails
Tate’s Step 3 across all Weierstrass shifts (0/32 classes admit a shift with 2 | a′1 , a′3 , a′4
and 4 | a′6 ), hence has minimal Kodaira Type II (f2 = 4, conductor 24 · 72 · rad′ (H7 )).
(−1)
By contrast, E77 (a, b) attains minimal Kodaira Type III (f2 = 3, wild e2 = 24) via
the single universal shift (r, s, t) = (1, 1, 1) across all 32/32 classes (and identically on
392f1 : Y 2 = X 3 − 7X + 7; Lean 4 Theorem 1, Check 1).
3. For every prime p ≥ 5, p ̸= 7, ρ̄E (−1) (a,b),p is irreducible. If moreover a7 + b7 = dcp where
77

d has no prime factor q ≡ 1 (mod 7), then ρ̄E (−1) (a,b),p arises from a weight-2 newform of
77
level 196 or 392.
Proof. (1)–(2) Direct polynomial identities (Lean 4 Theorem 8) and exhaustive mod-16 verification of Tate’s Step 3 failure on untwisted E77 vs. Step 4 Kodaira Type III (2 | a′1 , a′2 , a′3 , a′4 ,
(−1)
4 | a′6 , v2 (b′8 ) = 2) under (1, 1, 1) on E77 and 392f1 (Lean 4 Theorem 1, Check 1). Since
v2 (∆) = 4 and m = 2, Ogg’s formula gives f2 = 4 + 1 − 2 = 3 (Swan conductor δ2 = 1, forcing
Φ∼
= SL2 (F3 ) and e2 = 24 [9, Theorem 2.2(1)]). (3) Twisting by −1 preserves irreducibility and
j-invariants. For p = 11 and p ≥ 17, Mazur’s classification of X0 (p)(Q) leaves 11 non-cuspidal
rational j-invariants, every one of which satisfies v2 (j) ̸= 8 (Lean 4 Theorem 2, Check 1);
for p ∈ {5, 13}, v2 (j) = 8 contradicts the explicit X0 (5) and X0 (13) j-maps [4, Lemma 4.3].
Since gcd(d, H7 (a, b)) | 7, modularity [1] and Ribet level-lowering [7] yield Serre level dividing
23 · 72 = 392 (and divisible by 4 · 49 = 196).
Theorem 2.2 (Self-Contained 7-Adic Frobenius–Inertia Trace Separation Killing 392b1 and
Complete 2 ∥ (a + b), 7 | (a + b) Annihilation). Let (a, b, c) be a non-trivial primitive integer
solution of a7 + b7 = dcp (p ≥ 5, p ̸= 7 prime) where d has no prime factor q ≡ 1 (mod 7) and
2 ∥ (a + b).
1. Case 7 ∤ (a + b) (Unique Survivor 392f1): Every such solution satisfies ρ̄E (−1) (a,b),p ∼
=
77

ρ̄392f1,p . In particular, the competing curve 392b1 (which also has e2 = 24 and e7 = 6) is
eliminated for every odd prime p ≥ 3, p ̸= 7 by comparing Tr(FrobK7 ) over K7 = Q7 (71/6 ).
2. Case 7 | (a + b) (Zero Survivors): No such solution exists for any prime p ≥ 5, p ̸= 7.
(−1)

(−1)

Proof. At q = 3 (3 ̸≡ 1 (mod 7)), E77 (a, b) always has good reduction with a3 (E77 (a, b)) ∈
{−3, +1} (Lean 4 Theorem 4, Check 2). By [4, Lemma√4.6],√the three non-rational Galois
orbits
of newforms
√
√ at levels 196 and 392 have a3 (f ) ∈ {± 2, ± 8}; for t ∈ {−3, 1}, Norm(t ±
2), Norm(t ± 8) ∈ {±1, ±7}, eliminating all non-rational newforms for every p ≥ 5, p ̸= 7.
(−1)
Since e2 (E77 ) = 24 whereas 196a1, 196b1 have Kodaira Type IV (f2 = 2, e2 = 3), both level196 rational curves are eliminated by 2-adic inertia (p ≥ 5). Among the six level-392 rational
3


curves, 392a1 (a3 = 0) and 392d1 (a3 = −2) both satisfy (v7 (c4 ), v7 (c6 ), v7 (∆)) = (2, 3, 7), hence
v7 (j) = −1 < 0 (potentially multiplicative Kodaira Type I∗1 at 7, incompatible with potentially
(−1)
good E77 via I7 ), while 392c1 (a3 = −1, e7 = 3) and 392e1 (a3 = 3, e7 = 3)—as well as 392a1
and 392d1—all have non-zero 3-smooth differences |a3 (E0 ) − t| for every t ∈ {−3, 1} (Lean 4
Theorem 4, Check 2), eliminating all four for every p ≥ 5!
(2) When 7 | (a + b), we have F4 (a, 7k − a) ≡ 7a4 (mod 49) and v7 (H7 (a, b)) = 1 (even if
49 | (a + b)), and exhaustive mod-49 verification confirms v7 (c4 ) = 2, v7 (c6 ) = 2, v7 (∆) = 4,
hence e7 = 3 (Lean 4 Theorem 4). Since the only remaining curves 392b1 and 392f1 both
have potentially good reduction at 7 with e7 = 6 ̸= 3, 7-adic inertia eliminates both for every
p ≥ 5, p ̸= 7, leaving zero surviving newforms.
(1) When 7 ∤ (a + b), only 392b1 and 392f1 survive q = 3 and e2 , e7 . Let K7 := Q7 (π)
(−1)
where π 6 = 7 (totally ramified of degree 6, residue field F7 ). Because c6 (E77 (a, b)) ∈ 7Z[a, b]
with (c6 /7) ≡ 4(a + b)6 (mod 7), the residue (c6 /7) mod 7 depends only on (a, b) mod 7;
exhaustive verification over all 42 pairs (a, b) mod 7 with 7 ∤ (a + b) confirms universally
(−1)
(v7 (c4 ), v7 (c6 ), v7 (∆), (c6 /7) mod 7) = (1, 1, 2, 4) for E77 (a, b), identical to 392f1 (Lean 4 Theorem 3, Check 2). In the short Weierstrass model y 2 = x3 − 27c4 x − 54c6 , scaling (x, y) =
(π 2 X, π 3 Y ) gives vπ (c′4 ) = 2 > 0, vπ (∆′ ) = 0, and special fiber
Y 2 = X 3 − 54(c6 /7) ≡ X 3 + 2 · 4 ≡ X 3 + 1

(mod π)

over F7 ,

which has 12 F7 -points and Frobenius trace Tr(FrobK7 ) = 8 − 12 = −4. For 392b1
([0, 1, 0, −800, −8359]), we have (v7 (c4 ), v7 (c6 ), v7 (∆), (c6 /75 ) mod 7) = (4, 5, 10, 3); scaling
(x, y) = (π 10 X, π 15 Y ) over the exact same field K7 gives vπ (c′4 ) = 4 > 0, vπ (∆′ ) = 0, and
special fiber
Y 2 = X 3 − 54(c6 /75 ) ≡ X 3 + 2 · 3 ≡ X 3 + 6

(mod π)

over F7 ,

which has 4 F7 -points and Frobenius trace Tr(FrobK7 ) = 8 − 4 = +4 (Lean 4 Theorem 3). Any
GQ7 -isomorphism ρ̄E (−1) ,p ∼
= ρ̄392b1,p restricts to an isomorphism of unramified GK7 -modules,
77

forcing +4 ≡ −4 (mod p), i.e. p | 8 = 23 , impossible for every odd prime p ≥ 3, p ̸= 7. Hence
ρ̄E (−1) (a,b),p ∼
= ρ̄392f1,p uniquely.
77

3

Exact 7 | z ⇐⇒ 2 | z on x7r ± y 7s = 2z p and Complete Resolution of x14r + y 14s = dz p

Theorem 3.1 (Exact 7 | z ⇐⇒ 2 | z Dichotomy and Forced 165 | (xr ∓y s ) on x7r ±y 7s = 2z p ).
Let p ≥ 5, p ̸= 7 be any prime, r, s ≥ 1 any integers, and (x, y, z) any non-trivial primitive
integer solution of x7r ± y 7s = 2z p (write a = xr , b = ±y s , so a7 + b7 = 2z p ; note that the trivial
(−1)
solution (1, 1, 1) gives E77 (1, 1) = 392f1). Unconditionally:
1. Exact Dichotomy: 7 | z ⇐⇒ 2 | z for every prime p ≥ 5, p ̸= 7.
2. Odd-z Branch (2 ∤ z ⇐⇒ 7 ∤ z): ρ̄E (−1) (a,b),p ∼
= ρ̄392f1,p , forcing 3 | (a − b) for all
77

p ≥ 5, p ̸= 7, 15 | (a − b) for all p ≥ 11, and 165 | (a − b) for all p ≥ 13 (Lean 4 Theorem 5,
Check 3).
3. Even-z Branch (2 | z ⇐⇒ 7 | z): ρ̄E77 (a,b),p ∼
= ρ̄392c1,p , forcing 2 · 7 · 5 · 13 · 17 · 59 =
912,730 | z for all p ≥ 17, p ∈
/ {17, 59} (Lemma 1.1).
4. Complete 2 ∤ z Annihilation on x7r ± y 7s = 2d0 z p : Let d0 be any odd integer having no
prime factor q ≡ 1 (mod 7) such that d0 is divisible by at least one prime q ∈ {3, 5, 7, 11}
with q ̸= p (in particular, with zero p ̸= 7 exclusions whenever 3 | d0 , 7 | d0 , or 55 | d0 ).
Then every non-trivial primitive solution of x7r ± y 7s = 2d0 z p (p ≥ 5, p ̸= 7) satisfies
2 | z, 7 | (xr ± y s ) (hence 7 | z whenever v7 (d0 ) ≤ 1), and ρ̄E77 ,p ∼
= ρ̄392c1,p .
4


Proof. Since a7 + b7 = 2z p is even and gcd(a, b) = 1, both a, b are odd, so H7 (a, b) is odd and
v2 (a+b) = 1+p v2 (z). If 2 ∤ z, then 2 ∥ (a+b), so Theorem 2.2 forces 7 ∤ (a+b) (hence 7 ∤ z) and
ρ̄E (−1) (a,b),p ∼
= ρ̄392f1,p . Exhaustive P1 (Fq ) trace sweeps at q ∈ {3, 5, 11} show that aq (392f1) =
77

(−3, 1, −1) matches [1 : 1] uniquely with non-zero 3-smooth trace differences elsewhere (Lean 4
Theorem 5, Check 3), forcing a ≡ b (mod q) for all p ≥ 5, p ∈
/ {7, q}. If 2 | z, then 4 | (a + b),
so Lemma 1.1 gives ρ̄E77 ,p ∼
/ {17, 59}). Finally, on
= ρ̄392c1,p , 7 | z, and 456,365 | z (p ≥ 17, p ∈
x7r ± y 7s = 2d0 z p with 2 ∤ z, 7 | d0 forces 7 | (a + b) and is eliminated by Theorem 2.2(2), while
q | d0 for q ∈ {3, 5, 11} (q ̸= p) forces a ≡ −b (mod q) simultaneously with a ≡ +b (mod q)
from 392f1, contradicting gcd(a, b) = 1; thus 2 | z (4 | (a + b)), and Lemma 1.1 forces 7 | (a + b)
(hence v7 (d0 z p ) = v7 (a + b) + 1 ≥ 2, giving 7 | z whenever v7 (d0 ) ≤ 1).
Theorem 3.2 (Complete All-Prime Resolution of the Infinite Family x14r +y 14s = dz p ). Define
the 19-prime set (all q ≤ 500 with q ≡ 1 (mod 4), q ̸≡ 0, 1 (mod 7), and both |aq (392c1) −
aq (196a1)| and |aq (392c1) − aq (392f1)| non-zero and 3-smooth):
Q19 := {5, 13, 17, 37, 41, 53, 61, 97, 109, 137, 193, 233, 277, 293, 317, 353, 373, 401, 461},
and let Q26 := Q19 ∪ {73, 101, 241, 257, 269, 397, 433}. Let d = 2k d0 ≥ 5 (k ≥ 0, d0 odd) be any
integer having no prime factor q ≡ 0, 1 (mod 7), and let r, s ≥ 1 be any integers.
1. Single Killer Prime: If d is divisible by some q ∈ Q19 (or q ∈ Q26 when k ̸= 1),
then x14r + y 14s = dz p has no non-trivial primitive integer solutions for every prime
p ≥ 5, p ∈
/ {7, q} (first 9 primes of Q19 up to 109 certified in Lean 4 Theorem 6; all 19 of
Q19 and all 26 of Q26 in Check 4).
2. Two Killer Primes (Zero p ̸= 7 Exceptions): If d is divisible by two distinct primes
q1 , q2 ∈ Q19 (or Q26 when k ̸= 1), then x14r + y 14s = dz p has no non-trivial primitive
integer solutions for every prime p ≥ 5, p ̸= 7.
3. Zero-Exception All-Prime p ≥ 5 Resolution via Mod 43: For 30/42 non-zero
residue classes of d mod 43—including d ∈ {5, 10, 13, 17, 26, 34, 65}—the exponent p = 7
is additionally eliminated by a local obstruction modulo 43 (Lean 4 Theorem 7, Check 4).
In particular, for every single prime p ≥ 5 (zero exceptions, including p = 5 and p = 7)
and all r, s ≥ 1, the equation x14r + y 14s = 65z p has no non-trivial primitive integer
solutions.
Proof. Set a = x2r , b = y 2s , so a7 + b7 = dz p with gcd(a, b) = 1 and gcd(d, H7 (a, b)) = 1.
Since a7 + b7 = (x7r )2 + (y 7s )2 is a sum of two coprime squares and 7 ≡ 3 (mod 4), we
automatically have 7 ∤ (a+b). Moreover, for every prime q | d (q ≡ 1 (mod 4), q ̸≡ 0, 1 (mod 7)),
gcd(q, H7 (a, b)) = 1 forces q | (a + b), so b ≡ −a (mod q). By homogeneity (E77 (λa, λb) ∼
=Fq
(−1)
×
E77 (a, b) for all λ ∈ Fq ) and (−1/q) = +1, both E77 (a, b) and E77 (a, b) have good reduction
at q with Frobenius trace identically equal to aq (E77 (1, −1)) = aq (392c1).
Now split by the 2-adic valuation of ab:
 Case 2 | xy: Then 4 | x2r y 2s = ab (already impossible when k ≥ 1 since x14r + y 14s is odd
while dz p is even). By Lemma 1.1(1), ρ̄E77 (a,b),p ∼
= ρ̄196a1,p uniquely for all p ≥ 5, p ̸= 7.
For any q ∈ Q26 (q ̸= p), |aq (392c1) − aq (196a1)| is non-zero and 3-smooth (first 9 primes
of Q19 in Lean 4 Theorem 6; all 26 in Check 4), impossible for p ≥ 5.
 Case 2 ∤ xy: Then a+b = x2r +y 2s ≡ 2 (mod 4), so 2 ∥ (a+b) (which is already impossible
unless k = 1 and 2 ∤ z; in particular k ≥ 2 is obstructed mod 4). By Theorem 2.2(1),
ρ̄E (−1) (a,b),p ∼
= ρ̄392f1,p uniquely for all p ≥ 5, p ̸= 7. For any q ∈ Q19 (q ̸= p), |aq (392c1) −
77

aq (392f1)| is non-zero and 3-smooth (first 9 in Lean 4 Theorem 6; all 19 in Check 4),
impossible for p ≥ 5. (Note that when k = 1, Case 2 | xy is impossible mod 2, so any
prime killing 392f1 alone already suffices.)
5


Parts (2) and (3) follow by intersecting {7, q1 } ∩ {7, q2 } = {7} and checking (x14 + y 14 ) mod 43 ∩
d (F43 )7 = ∅ (Lean 4 Theorem 7, Check 4). Note that while k ≥ 2 (4 | d), even r, s (e.g. x28 +
y 28 ≡ 0 (mod 5)), and p = 7 (mod 43) carry elementary local obstructions, for k ∈ {0, 1}, odd
r, s (e.g. r = s = 1), and all odd q | d satisfying q ≡ 1 (mod 4) (e.g. d ∈ {5, 10, 13, 17, 26, 34, 65}),
there is no local obstruction at ∞, 2, or any q | d (and direct check shows none for ℓ < 1000 at
p ∈ {5, 11, 13, 17, 19}); the modular elimination for p ≥ 5, p ̸= 7 is genuinely global.
Corollary 3.3 (Odd-Exponent Branch-I Annihilation on x7r ± y 7s = dz p ). Let d ≥ 5 be any
odd integer having no prime factor q ≡ 0, 1 (mod 7) and divisible by at least one prime q in the
15-prime set
Qodd
15 := {5, 11, 13, 17, 31, 37, 41, 47, 53, 59, 61, 67, 73, 83, 97}.
Then for every prime p ≥ 5, p ∈
/ {7, q} and all r, s ≥ 1, every non-trivial primitive integer
solution (x, y, z) of x7r ± y 7s = dz p satisfies 7 | z, 4 ∤ xr y s , ρ̄E77 ,p ∼
= ρ̄392c1,p , and 456,365 | dz
(for p ≥ 17, p ∈
/ {17, 59}).
Proof. Set a = xr , b = ±y s , so a7 + b7 = dz p . Since d is odd and H7 (a, b) is odd, 2 ∥ (a + b)
is impossible (v2 (a + b) = p v2 (z) ∈
/ {1}). If Branch I (196a1, i.e. 4 | ab ⇐⇒ 7 ∤ (a + b)
by Lemma 1.1(1)) occurred, then q | d (q ∈ Qodd
15 , q ̸= p) forces q | (a + b), so homogene×
∼
ity E77 (λa, λb) =Fq E77 (a, b) for all λ ∈ Fq (including q ≡ 3 (mod 4)) gives aq (E77 (a, b)) =
aq (E77 (1, −1)) = aq (392c1). Since |aq (392c1) − aq (196a1)| is non-zero and 3-smooth for every
q ∈ Qodd
/ {7, q}, forcing
15 (Lean 4 Theorem 8, Check 5), Branch I is eliminated for all p ≥ 5, p ∈
Branch II (392c1, 7 | (a+b) hence 7 | z since 7 ∤ d, 4 ∤ ab, and 456,365 | dz by Lemma 1.1(2)).

4

Formal Verification Audit and Open Problems

All 8 standalone Lean 4.36.0 theorems in BealCycle16.lean compile with 0 warnings under -DwarningAsError=true and 0 sorry (147 cumulative standalone theorems across Papers #1–#13; Theorem 7 is strictly axiom-free, Theorems 1–6 and 8 depend only on [propext,
Classical.choice, Quot.sound], with zero ofReduceBool or sorryAx, verified verbatim in
lean cycle16 axioms.txt), and verify beal paper13.py passes AST AUDIT: 0/0/0 across
Checks 1–5.
Open Problems for the Cluster.
1. Complete All-Exponent n ≥ 2 Resolution of x14r +y 14s = 65z n : Close the remaining
two small prime exponents p = 2 and p = 3 on x14r + y 14s = 65z p (every prime p ≥ 5 is
already eliminated unconditionally by Theorem 3.2(3)).
2. Good-Reduction q = p Closure and Second Case p ∤ H7 : Remove the p ̸= q caveat
in Theorem 3.2(1) via good-reduction GQp congruence at q = p and prove p ∤ H7 (xr , ±y s )
unconditionally across all primes p ≥ 5, p ̸= 7.
3. Higher-Degree d-Invariant Frey Curves: Determine whether Kraus-type rational or
totally-real Frey curves for signature (11, 11, p) or (13, 13, p) admit a factor-independent
discriminant analogue of Theorem 3.2.

References
[1] C. Breuil, B. Conrad, F. Diamond, and R. Taylor, On the modularity of elliptic curves over
Q: wild 3-adic exercises, J. Amer. Math. Soc. 14 (2001), no. 4, 843–939.

6


[2] N. Billerey, I. Chen, L. Dieulefait, and N. Freitas, A multi-Frey approach to Fermat equations of signature (r, r, p), Trans. Amer. Math. Soc. 371 (2019), no. 12, 8651–8677.
[3] N. Billerey, I. Chen, L. Dembélé, L. Dieulefait, and N. Freitas, Some extensions of the
modular method and Fermat equations of signature (13, 13, n), Publ. Mat. 67 (2023), 715–
741.
[4] S. R. Dahmen and S. Siksek, Perfect powers expressible as sums of two fifth or seventh
powers, Acta Arith. 164 (2014), no. 1, 65–100.
[5] N. Freitas and A. Kraus, On the symplectic type of isomorphisms of the p-torsion of elliptic
curves, Mem. Amer. Math. Soc. 277 (2022), no. 1361.
[6] A. Kraus, On the equation xp + y q = z r : a survey, Ramanujan J. 3 (1999), no. 3, 315–333.
[7] K. A. Ribet, On modular representations of Gal(Q/Q) arising from modular forms, Invent.
Math. 100 (1990), no. 2, 431–476.
[8] L. Eriksson, The (−1)-Twist Level-100 Collapse and 5-Adic Frobenius–Inertia
Separation for Generalized Fermat–Beal Equations of Signature (5, 5, p), AIRR
ARR-2026-1ENGPE2Q0X94SV37 (2026).
[9] L. Eriksson, The 2-Adic × 7-Adic Double-Inertia Equivalence (7 | z ⇐⇒ 4 ∤ xr y s )
and Universal First Case Modulo 5 (5 | xyz) for Generalized Fermat–Beal Equations of
Signature (7, 7, p), AIRR ARR-2026-25MT8280ND8EHSGQ (2026).

7

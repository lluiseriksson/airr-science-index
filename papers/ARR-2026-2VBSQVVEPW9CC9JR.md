# Complete Unconditional Resolution of the Generalized Fermat-Beal Families x^{3r} +- y^{4m} = z^{17k} and x^{3r} +- y^{6m} = z^{17k} via X_ns^+(17)(Q), Complete gcd(z, 6) = 1 at p = 13, and Unconditional Zero-GRH Censuses at p = 11 (11/12) and p = 13 (17/18, 35/36 for r >= 2)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2VBSQVVEPW9CC9JR/](https://airr.science/papers/ARR-2026-2VBSQVVEPW9CC9JR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2VBSQVVEPW9CC9JR/ARR-2026-2VBSQVVEPW9CC9JR-v1.pdf](https://airr.science/papers/ARR-2026-2VBSQVVEPW9CC9JR/ARR-2026-2VBSQVVEPW9CC9JR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2VBSQVVEPW9CC9JR` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equation, X_ns^+(17), quadratic Chabauty, Frey curves, symplectic criteria, Cremona 96a2, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.35/10 (5★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262vbsqvvepw9cc9jr.v1](https://n2t.net/ark:/77985/a1arr20262vbsqvvepw9cc9jr.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Unconditional Resolution of the Generalized Fermat-Beal Families x^{3r} +- y^{4m} = z^{17k} and x^{3r} +- y^{6m} = z^{17k} via X_ns^+(17)(Q), Complete gcd(z, 6) = 1 at p = 13, and Unconditional Zero-GRH Censuses at p = 11 (11/12) and p = 13 (17/18, 35/36 for r >= 2). AIRR.SCIENCE, ARR-2026-2VBSQVVEPW9CC9JR (v1). https://airr.science/papers/ARR-2026-2VBSQVVEPW9CC9JR/

```bibtex
@article{arr_2026_2vbsqvvepw9cc9jr,
  author  = {Lluis Eriksson},
  title   = {{Complete Unconditional Resolution of the Generalized Fermat-Beal Families x^{3r} +- y^{4m} = z^{17k} and x^{3r} +- y^{6m} = z^{17k} via X_ns^+(17)(Q), Complete gcd(z, 6) = 1 at p = 13, and Unconditional Zero-GRH Censuses at p = 11 (11/12) and p = 13 (17/18, 35/36 for r >= 2)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2VBSQVVEPW9CC9JR (v1)},
  url     = {https://airr.science/papers/ARR-2026-2VBSQVVEPW9CC9JR/},
}
```

## Abstract

Synthesizing ARR-2026-0182ZZAHR696AVKK through ARR-2026-3MED5ZCHQ08H197R with the unconditional determination of all rational points on the genus-6 non-split Cartan modular curve X_ns^+(17)(Q) by Balakrishnan-Dogra-Muller-Tuitman-Vonk (Compos. Math. 159 (2023), Theorem 1.2) and the unconditional CM-curve eliminations of Freitas-Naskrecki-Stoll (Compos. Math. 156 (2020), Sec. 7.1 and Lemma 8.2), we establish three unconditional (zero-GRH) breakthroughs backed by 11 standalone sorry-free zero-Classical.choice Lean 4.36.0 theorems (BealCycle11.lean; 98 cumulative, 8/11 strictly axiom-free) and an AST_AUDIT: 0/0/0 zero-float Python suite (verify_beal_paper8.py, Checks 1-6): (1) Complete 100% unconditional resolution of x^{3r} +- y^{4m} = z^{17k} for all r, m, k >= 1 (including x^3 +- y^4 = z^{17}, x^3 +- y^8 = z^{17}, x^3 +- y^{12} = z^{17}): after giving a self-contained completion of 2 nmid z covering 2 | z, x == 1 (mod 3), 3 nmid y for all primes p >= 11 (Lemma 2.1, killing 54a1/54b1 at q = 7), reduction to 24 | x (Level 27 -> 27a1 -> X_ns^+(17)(Q)) and integrality of j(E) = 1728 x^3 / z^{17} yield v_3(j(E)) = 3 + 3 v_3(x) >= 6 > 3 = max v_3(j_CM) across all 6 nonzero CM points on X_ns^+(17)(Q), plus an independent (2, 3, 17) proof for x^{3r} +- y^{6m} = z^{17k} (subsumed by Kraus 1998 on a^3 + b^3 = c^{17}); (2) Unconditional zero-GRH 3168/3456 = 11/12 (91.667%) elimination on x^3 + y^{4m} = z^{11} (3 nmid m), 3264/3456 = 17/18 (94.444%, 100% of 2 nmid y) on x^{3r} + y^{4m} = z^{11} (r >= 2), and an independent zero-GRH (2, 3, 11) proof for x^3 + y^{6m} = z^{11} (previously resolved via a^3 + b^3 = c^{11} by Dahmen 2008 and Chen-Siksek 2009); (3) Complete gcd(z, 6) = 1 on x^3 + y^{4m} = z^p for ALL primes p >= 11 including p = 13 via 100% symplectic elimination of 96a2 (all 576/576 classes with 3 | z), upgrading x^3 + y^{4m} = z^{13} (3 nmid m) to 3264/3456 = 17/18 (94.444%) and x^{3r} + y^{4m} = z^{13} (r >= 2, genuinely new for every odd r >= 3) to 3360/3456 = 35/36 (97.222%, 100% of 2 nmid y and 3 | xyz).

## Full Text

AIRR.SCIENCE · ARR-2026-2VBSQVVEPW9CC9JR v1 [math.NT] 13 Dec 2026

Complete Unconditional Resolution of the
Generalized Fermat–Beal Families x3r ± y 4m = z 17k and
+
x3r ± y 6m = z 17k via Xns
(17)(Q), Complete gcd(z, 6) = 1 at
p = 13, and Unconditional Zero-GRH Censuses at
p = 11 (11/12) and p = 13 (17/18, 35/36 for r ≥ 2)
Lluis Eriksson
Independent researcher

December 6, 2026

Abstract
Synthesizing our preceding sovereign series on generalized Fermat–Beal equations ([12,
13, 14, 15, 16, 17, 18]) with the unconditional determination of all rational points on
+
(17)(Q) by Balakrishnan–Dogra–Müller–
the genus-6 non-split Cartan modular curve Xns
Tuitman–Vonk [2, Theorem 1.2] and the unconditional CM-curve eliminations of Freitas–
Naskrȩcki–Stoll [9, §7.1, Lemma 8.2], we establish three unconditional (zero-GRH) breakthroughs, backed by 11 standalone sorry-free zero-Classical.choice Lean 4.36.0 theorems
(BealCycle11.lean; 98 cumulative, 8/11 strictly axiom-free) and an AST AUDIT: 0/0/0
zero-float Python suite (verify beal paper8.py, Checks 1–6):
1. Complete Unconditional Resolution of x3r ± y 4m = z 17k (r, m, k ≥ 1): After
giving a self-contained completion of 2 ∤ z covering the fourth 3-adic subcase 2 | z, x ≡ 1
(mod 3), 3 ∤ y for all primes p ≥ 11 (Lemma 2.1), we combine [13, 17, 18] to force 24 | x,
gcd(z, 6) = 1, and ρ̄E (+2) ,17 ∼
= ρ̄27a1,17 for every non-trivial primitive integer solution
√
3
4m
17
of x + y = z (m ≥ 1). Since 27a1 has CM by Q( −3) and (−3/17) = −1, E (+2)
+
+
(17)(Q) = 7 and
(17)(Q). By [2, Theorem 1.2], #Xns
yields a rational point on Xns
all 7 points are CM points (D ∈ {−3, −7, −11, −12, −27, −28, −163}) with integral jinvariants. Integrality of j(E (+2) ) = 26 · 33 x3 /z 17 forces z = ±1, giving v3 (j(E (+2) )) =
3 + 3v3 (x) ≥ 6 (since 24 | x), contradicting v3 (j) ≤ 3 for every nonzero CM j-invariant
+
on Xns
(17)(Q). Hence x3r ± y 4m = z 17k has no non-trivial primitive integer solutions
for any r, m, k ≥ 1 (including x3 ± y 4 = z 17 , x3 ± y 8 = z 17 , x3 ± y 12 = z 17 ). The
same argument gives an independent (2, 3, 17) unconditional proof for x3r ±y 6m = z 17k
(subsumed by Kraus [10] on a3 + b3 = c17 ).
2. Unconditional Zero-GRH Breakthrough at p = 11: In [9, Theorem 7.1], x2 +
y 3 = z 11 was resolved under GRH, used solely on the five non-CM curves 54a1, 96a1,
864a1, 864b1, 864c1, whereas [9, §7.1] eliminated the CM curves 27a1, 288a1, 288a2
unconditionally without GRH. Combining [9, §7.1] with Lemma 2.1, [13], and our
p = 11 Frobenius + Freitas–Kraus filter eliminates 3168/3456 = 11/12 = 91.667% of all
coprime mod-72 classes of x3 + y 4m = z 11 (3 ∤ m) without GRH, 3264/3456 = 17/18 =
94.444% (and 100% of 2 ∤ y) of x3r + y 4m = z 11 (r ≥ 2), and gives an independent
zero-GRH (2, 3, 11) proof for x3 + y 6m = z 11 (previously resolved unconditionally via
a3 + b3 = c11 in [7, 6]).
3. Complete gcd(z, 6) = 1 and 17/18 = 94.444% Unconditional Elimination at
p = 13: Combining [9, Theorem 5.1, Lemma 8.2] with our 2-adic inertial and symplectic
analysis of all 8 curves of conductor 96 (96a1–96b4) proves that 96a2 (and hence the
entire 3 | z branch, 576/576 classes!) is 100% eliminated on x3 + y 4m = z 13 for all
m ≥ 1—completing gcd(z, 6) = 1 on x3 + y 4m = z p for every prime p ≥ 11 including

1


p = 13! Together with our p = 13 Level-864 filter, this eliminates 3264/3456 = 17/18 =
94.444% of x3 + y 4m = z 13 (3 ∤ m) unconditionally, and 3360/3456 = 35/36 = 97.222%
(with 100% of 2 ∤ y and 3 | xyz dead) of x3r + y 4m = z 13 for all r ≥ 2 (genuinely new
for every odd r ≥ 3).

1

Introduction and Attribution

General x2 + y 3 = z 17 remains wide open: after [9, Table 4], five twists survive—namely
X27a1 (17), X54a1 (17), X864a1 (17), X864b1 (17), and X864c1 (17) (288a1 is already ruled out by [9,
Lemma 6.1])—and the three non-CM Level-864 twists are out of reach of current Chabauty
methods. For the Beal subfamilies x3 + y 4m = z 17 and x3 + y 6m = z 17 (m ≥ 1), however,
our preceding sovereign series [13, 14, 15, 16, 17, 18] (completed at 2 | z by Lemma 2.1 below)
eliminated 100% of Levels 54, 96, 288, and 864, plus 3 ∤ x and v2 (x) = 2 at Level 27, cornering
x3 + y 4m = z 17 to 71/72 = 98.61% and leaving solely
CM curve 27a1.
√ 24 | x attached to the √
Because 27a1 has complex multiplication by Q( −3) and 17 is inert in Q( −3), that solitary
+ (17)(Q)—whose rasurviving stratum maps into the genus-6 non-split Cartan modular curve Xns
tional points were completely and unconditionally determined by Balakrishnan–Dogra–Müller–
Tuitman–Vonk via quadratic Chabauty [2, Theorem 1.2]. Combining [2, Theorem 1.2] with the
3-adic valuation of the Frey j-invariant closes the final 1/72 in a single stroke, unconditionally
solving the entire three-parameter family x3r ± y 4m = z 17k for the first time.
We likewise exploit the unconditional (zero-GRH) CM-curve eliminations of Freitas–
Naskrȩcki–Stoll [9, §7.1, Lemma 8.2] at p = 11 and p = 13 to obtain sharp zero-GRH mod-72
censuses (11/12 at p = 11; 17/18 at p = 13 via complete 100% elimination of 96a2 on 3 | z,
and 35/36 for r ≥ 2). All underlying quadratic-Chabauty, Chabauty, and symplectic theorems
belong to [2, 9, 8, 4]; we credit Kraus [10] for a3 + b3 = c17 (which subsumes x3r ± y 6m = z 17k ),
Dahmen [7], Chen–Siksek [6], and Bruin [5] for a3 + b3 = c11 (which subsumes x3 + y 6m = z 11 ),
and Bennett–Ellenberg–Ng [3] for a2 + b4 = cp (which subsumes even r in x3r + y 4m = z p ).

2

Complete Unconditional Resolution of x3r ± y 4m = z 17k and
x3r ± y 6m = z 17k

We first plug an omitted 3-adic subcase in [13, Theorem 2.3, Corollary 2.4] so that 2 ∤ z is
completely self-contained for all p ≥ 11:
Lemma 2.1 (Self-Contained Completion of 2 ∤ z on x3 + y 4m = z p for All p ≥ 11). Let
(x, y, z) ∈ Z3 be a non-trivial primitive solution of x3 + y 4m = z p (m ≥ 1, p ≥ 11 prime).
Then 2 ∤ z. In particular, the fourth 3-adic subcase 2 | z, x ≡ 1 (mod 3), 3 ∤ y (omitted in [13,
Corollary 2.4]) is unconditionally empty for all p ≥ 11.
Proof. The three subcases 3 | y, 3 | z, and 3 | x were eliminated in [13]; it remains to treat
2 | z, x ≡ 1 (mod 3), 3 ∤ y (so 3 ∤ z since x3 + y 4m ≡ 2 (mod 3)). Set A := y 2m ≡ 1 (mod 8).
Because 2p | (x3 + A2 ) with p ≥ 11, Hensel lifting gives 16 | (x + 1) and 64 | (3x + 2A + 1) purely
2-adically without any 3 | x hypothesis. Hence the globally Z-integral curve
∗∗
Ex,A
: Y 2 + XY = X 3 − X 2 +

3(x + 1)
3x + 2A + 1
X−
16
64

(isomorphic over Q to E (−1) (x, A) : Y 2 = X 3 + 3xX − 2A, with c4 = −9x, c6 = 27A, ∆ =
−27 · 2−6 z p ) has multiplicative reduction at ℓ = 2 (f2 = 1, Kodaira type Ipv2 (z)−6 , v2 (j) = 6 −
∗∗ ,p is irreducible for all p ≥ 11 by [9, Proposition 2.4] (and [13] for p = 13).
pv2 (z) ≤ −5), so ρ̄Ex,A
At ℓ = 3, exact Tate’s algorithm (verify beal paper8.py Check 6) gives exact conductor
N2,3 = 18 (f3 = 2, Kodaira Type III, genus 0, immediately impossible!) when 1 + 3x + 2A ≡ 0
2


(mod 9), and exact conductor N2,3 = 54 (f3 = 3, Kodaira Type II) otherwise. Both rational
isogeny classes of conductor 54 (54a1 and 54b1) satisfy a7 (54a1) = a7 (54b1) = −1, whereas for
∗∗ ) (including conservative multiplicative traces
every (x, A = u2 ) (mod 7) the Frey trace a7 (Ex,A
∗∗ ) − (−1)| ≤ 9 < 11 (certified with zero
±8) lies in {−8, −5, −3, 0, 1, 2, 4, 8}, so 0 < |a7 (Ex,A
axioms in Lean 4 Theorem 11 and Check 6). Thus no prime p ≥ 11 divides the trace difference,
eliminating 2 | z completely.
Theorem 2.2 (Complete Unconditional Resolution of x3 +y 4m = z 17 ). For every integer m ≥ 1,
the generalized Fermat–Beal equation
x3 + y 4m = z 17
has no non-trivial primitive integer solutions (x, y, z) ∈ Z3 (i.e. no solutions with xyz ̸= 0 and
gcd(x, y, z) = 1, for arbitrary signs of x, y, z).
Proof. Suppose (x, y, z) ∈ Z3 is a non-trivial primitive solution of x3 + y 4m = z 17 (m ≥ 1), and
set A := y 2m = (y m )2 > 0.
1. Reduction to 24 | x and Level 27 (for all m ≥ 1, both 3 ∤ m and 3 | m): By Lemma 2.1
and [13] (p = 17 ≥ 11, p ̸= 13), gcd(z, 6) = 1. On 4 ∤ x, Level 288 (3 | y or 1 + 3x + 2A ≡ 0
(mod 9)) is eliminated unconditionally since 17 ≡ 1 (mod 4) ([9, Lemma 6.1] via [4,
Corollary 1.2]). On Level 864, every step of [17, Theorem 3.2(1)] at p = 17 (q ≤ 23
Frobenius witnesses on A = (y m )2 , F1 ̸= F2 killing EB = 864k1 on E (+1) , and the global
ℓ = 2, 3 symplectic contradiction with (2/17) = +1, (3/17) = −1) holds uniformly for
all m ≥ 1 (independently re-verified for both 3 ∤ m and 3 | m in Lean 4 Theorem 6
and verify beal paper8.py Check 2). Thus 4 | x. By [18, Theorem 2.1] (together with
Level-9 genus-0 collapse when 3 | y or 1 + 3x ± 2A ≡ 0 (mod 9) [12, 15]), both 3 ∤ x
(h1 ̸= h2 ) and v2 (x) = 2 (|a2 | = 2 ̸= 0) are eliminated for all m ≥ 1. Hence 24 | x (so 3 | x
and 8 | x), 3 ∤ y, and since A = y 2m ≡ 1 (mod 8), choosing d = +2 directly produces the
Frey curve E = E (+2) (x, A) : Y 2 = X 3 + 12xX + 16A of exact conductor 27 · rad(z) with
ρ̄E,17 ∼
= ρ̄27a1,17 .
+ (17)(Q): The elliptic curve 27a1 has complex multiplication by Z[(1 +
2. Descent
to Xns
√
−3)/2].
Since (−3/17) = (14/17) = −1 (17 ≡ 2 (mod 3)), the prime 17 is inert in
√
Q( −3), so im ρ̄E,17 = im ρ̄27a1,17 is contained in the normalizer of a non-split Cartan
+ (17)(Q).
subgroup Nns (17) ⊂ GL2 (F17 ). Thus E defines a rational point PE ∈ Xns

3. CM j-invariant obstruction via [2, Theorem 1.2]: By Balakrishnan–Dogra–Müller–
+ (17)(Q) = 7, and every
Tuitman–Vonk [2, Theorem 1.2] (unconditional, zero GRH), #Xns
+
rational point on Xns (17) is a CM point corresponding to one of the 7 class-number-1
discriminants inert at 17 (Lean 4 Theorem 1), whose exact integral j-invariants are listed
in Table 1.
On the other hand, E (+2) (x, A) has c4 = −576x and ∆ = −1728 · 64(x3 + A2 ) = −1728 ·
64z 17 , so
c3
1728x3
26 · 33 · x3
j(E) = 4 =
=
.
∆
z 17
z 17
Because gcd(x, z) = 1 and gcd(z, 6) = 1, we have gcd(26 · 33 x3 , z 17 ) = 1. Since j(E) ∈ Z,
Lean 4 Theorem 3 forces |z|17 = 1, i.e. z = ±1, and therefore j(E) = ±1728x3 . Because
x ̸= 0 and 24 | x (in particular 3 | x), we have j(E) ̸= 0 (excluding D = −3) and

v3 j(E) = 3 + 3v3 (x) ≥ 6 (i.e. 729 | j(E)).
By Table 1 (certified in Lean 4 Theorems 2 and 4), every nonzero CM j-invariant on
+ (17)(Q) satisfies v (j) ≤ 3 (i.e. 81 ∤ j), an immediate contradiction.
Xns
3
3


Disc. D

(D/17)

Exact CM j-invariant

Prime Factorization of |j|

v3 (j)

Contradiction with j(E) = ±1728x3 (24 | x, x ̸= 0)

−3
−7
−11
−12
−27
−28
−163

−1
−1
−1
−1
−1
−1
−1

0
−3 375
−32 768
54 000
−12 288 000
16 581 375
−262 537 412 640 768 000

0
33 · 53
215
4
3
2 · 3 · 53
215 · 3 · 53
33 · 53 · 173
218 ·33 ·53 ·233 ·293

∞
3
0
3
1
3
3

j(E) = 0 =⇒ x = 0 (trivial)
v3 (j) = 3 < 6 ≤ v3 (j(E)) (81 ∤ j)
v3 (j) = 0 < 6 ≤ v3 (j(E)) (3 ∤ j)
v3 (j) = 3 < 6 ≤ v3 (j(E)) (81 ∤ j)
v3 (j) = 1 < 6 ≤ v3 (j(E)) (9 ∤ j)
v3 (j) = 3 < 6 ≤ v3 (j(E)) (81 ∤ j)
v3 (j) = 3 < 6 ≤ v3 (j(E)) (81 ∤ j)

+ (17)(Q) ([2, Theorem 1.2]) and the 3-adic valuation conTable 1: All 7 rational points on Xns
3
tradiction eliminating 24 | x on x + y 4m = z 17 and x3 + y 6m = z 17 (Lean 4 Theorems 1–4,
verify beal paper8.py Check 1).

Corollary 2.3 (Complete Unconditional Resolution of x3r ± y 4m = z 17k ). For all positive
integers r, m, k ≥ 1, neither x3r + y 4m = z 17k nor x3r − y 4m = z 17k admits a non-trivial
primitive integer solution (x, y, z) ∈ Z3 .
Proof. For the + sign, (X, Y, Z) = (xr , y, z k ) solves X 3 + Y 4m = Z 17 . For the − sign, since 3
and 17 are odd, (X, Y, Z) = (−xr , y, −z k ) satisfies X 3 + Y 4m = Z 17 (Lean 4 Theorem 5). Both
contradict Theorem 2.2.
Theorem 2.4 (Independent (2, 3, 17) Proof for x3r ± y 6m = z 17k ). For all positive integers
r, m, k ≥ 1, neither x3r + y 6m = z 17k nor x3r − y 6m = z 17k has a non-trivial primitive integer
solution.
Proof. By [18, Theorem 3.2(2)] (since 17 ≡ 1 (mod 4), 17 ≥ 13), 376/384 coprime mod-24
classes of x3 + y 6m = z 17 are eliminated unconditionally, leaving solely the 8 classes with
24 | x (Level 27 =⇒ ρ̄E,17 ∼
= ρ̄27a1,17 , Lean 4 Theorem 7). Applying [2, Theorem 1.2] and
Table 1 eliminates 24 | x identically as in Theorem 2.2 and Corollary 2.3. (Attribution note:
x3r ± y 6m = z 17k is also a subcase of a3 + b3 = c17 , previously resolved by Kraus [10] via
+ (17)(Q),
the (3, 3, p) Frey curve; Theorem 2.4 provides an independent (2, 3, 17) proof via Xns
whereas Theorem 2.2 and Corollary 2.3 resolve genuinely open Beal signatures.)

3

Unconditional Zero-GRH Censuses at p = 11 and p = 13

Theorem 3.1 (Zero-GRH Elimination at p = 11 on x3 + y 4m = z 11 , x3r + y 4m = z 11 , and
x3 + y 6m = z 11 ). Without assuming the Generalized Riemann Hypothesis, let m ≥ 1:
1. On x3 + y 4m = z 11 (3 ∤ m), 3168/3456 = 11/12 = 91.667% of all coprime mod-72 classes
are unconditionally eliminated (including 100% of 2 | z, 3 | z, 4 | x, 3 | y, and Level 288,
leaving only 288 Level-864 classes).
2. On x3r + y 4m = z 11 (r ≥ 2, 3 ∤ m), 3264/3456 = 17/18 = 94.444% of all coprime mod-72
classes—and 100% of solutions with 2 ∤ y—are unconditionally eliminated without GRH.
3. On x3 + y 6m = z 11 (all m ≥ 1), 100% of non-trivial primitive solutions are eliminated
without GRH via the (2, 3, 11) modular method (providing an independent zero-GRH proof
of a subcase previously resolved unconditionally via a3 + b3 = c11 in [7, 6]).
Proof. In [9, Theorem 7.1], GRH is assumed exclusively in [9, §7.2] to verify class groups of
five degree-36 fields attached to the five non-CM curves 54a1, 96a1, 864a1, 864b1, 864c1. By
contrast, [9, §7.1] eliminates the CM curves 27a1, 288a1, 288a2 unconditionally without GRH
via Elliptic Curve Chabauty over a cubic field K = Q(α). For x3 + y 4m = z 11 , Lemma 2.1
and [13] eliminate 2 | z (54a1) and 3 | z (96a1) unconditionally (p = 11 ≥ 11, p ̸= 13); [9,
§7.1] eliminates 100% of 4 | x (27a1) and 100% of Level 288 (288a1, 288a2) without GRH.
4


√
On Level 864, the Q( 13) newform V4 is already eliminated unconditionally for all p ≥ 5 ([9,
Lemma 2.3] and [16, Theorem 4.1]), and our conservative first-principles Frobenius filter at q ∈
{5, 7, 13, 17} (verify beal paper8.py Check 4) leaves 7 rational candidates on E (+1) and 7 on
E (+2) ; applying the Freitas–Kraus inertial and symplectic filter with (2/11) = −1, (3/11) = +1
eliminates all incompatible pairs and leaves exactly 288/3456 = 1/12 classes (Table 2; Lean 4
Theorem 8). For r ≥ 2, v2 (xr ) = 1 is impossible, removing the 96 surviving odd-y classes to yield
3264/3456 = 17/18 and 100% of 2 ∤ y. For x3 + y 6m = z 11 , Papers [14, 16] already eliminated
all five non-CM curves and V4 unconditionally for all p ≥ 11, leaving only {27a1, 288a1, 288a2},
which [9, §7.1] eliminates without GRH.
Theorem 3.2 (Complete gcd(z, 6) = 1 and 17/18 Unconditional Elimination at p = 13). Let
m ≥ 1. Unconditionally (zero GRH):
1. Every non-trivial primitive solution of x3 + y 4m = z 13 satisfies gcd(z, 6) = 1 (eliminating
100% of 96a2 and all 576/576 coprime mod-72 classes with 3 | z, 2 ∤ z). Combined with
Lemma 2.1 and [13], gcd(z, 6) = 1 holds unconditionally on x3 + y 4m = z p for every
prime p ≥ 11 (including p = 13).
2. For 3 ∤ m, 3264/3456 = 17/18 = 94.444% of all coprime mod-72 classes of x3 + y 4m = z 13
are eliminated unconditionally (leaving solely 192 Level-864 classes: 96 with v2 (x) = 1, 3 |
x, 2 ∤ y and 96 with x ≡ 7 (mod 12), 2 | y).
3. On x3r + y 4m = z 13 (r ≥ 2, 3 ∤ m; genuinely new for every odd r ≥ 3 such as x9 +
y 4m = z 13 and x15 + y 4m = z 13 ), 3360/3456 = 35/36 = 97.222% of all coprime mod-72
classes—including 100% of 2 ∤ y, 100% of 3 | x, 100% of 3 | y, and 100% of 3 | z—
are unconditionally eliminated, leaving solely 96/3456 = 1/36 (xr ≡ 7 (mod 12), 2 | y,
attached to SW(−27, −162)(+3) = 864a1(−1) = 864d1).
Proof. By [9, Theorem 5.1, Lemma 8.2] (unconditional Siksek Chabauty over Q(ω) and Q(i);
+ (13) ≃ X + (13) in [1], with V dead by [9, Lemma 2.3]), any non-trivial
independently via Xns
4
s
primitive solution at p = 13 must have ρ̄E,13 symplectically isomorphic (up to quadratic twist)
to E ′ [13] for E ′ ∈ {96a2, 864a1, 864b1, 864c1} (eliminating 100% of 4 | x [27a1], Level 54 [54a1],
and Level 288 [288a1, 288a2]). Lemma 2.1 eliminates 2 | z.
For part (1) (3 | z, 2 ∤ z, 576 coprime mod-72 classes): exact verification across all 8
Cremona curves of conductor 96 (verify beal paper8.py Check 5) shows that 96a1, 96b1 lie
in (F2 , Table 3 case (a)), while 96a2 ([0, 1, 0, −17, −33]), its (−1)-twist 96b3 ([0, −1, 0, −17, 33]),
and all remaining curves 96a3, 96a4, 96b2, 96b4 lie uniformly in (F2 , Table 3 case (b)). Across
all 576 mod-72 classes of x3 + y 4m = z 13 with 3 | z, 2 ∤ z (Lean 4 Theorem 10; Check 5 on
actual 313 | (x3 + A2 ) Frey curves): (i) 4 | x (144 classes) collapses to genus-0 Level 3; (ii)
2 | y (288 classes) and x ≡ 6 (mod 8), 2 ∤ y (72 classes) carry 2-adic inertial field F1 ̸= F2 ; and
(iii) x ≡ 2 (mod 8), 2 ∤ y (72 classes) gives E (±6) in (F2 , Table 3 case (a))! Since (2/13) = −1
and (−1/13) = +1, Freitas–Kraus [8, Theorem 8, Table 3] forces any I2 -isomorphism between
E (±6) [13] and 96a2[13] (or 96b3[13]) to be anti-symplectic, directly contradicting the symplectic
isomorphism forced by [9, Theorem 5.1, Lemma 8.2]! Thus 96a2 and all 576/576 classes with
3 | z are unconditionally empty at p = 13.
On Level 864, our conservative Frobenius filter at q ∈ {5, 7, 11, 17, 19} (Check 5 of
verify beal paper8.py) leaves 3 curves on E (+1) and 4 curves on E (+2) ; applying the
Freitas–Kraus inertial and symplectic filter with (2/13) = −1, (3/13) = +1 leaves exactly 192
Level-864 classes (96 with v2 (x) = 1, 3 | x, 2 ∤ y and 96 with x ≡ 7 (mod 12), 2 | y), giving
3264/3456 = 17/18 overall (Table 2; Lean 4 Theorem 9). When r ≥ 2, v2 (xr ) = 1 is impossible,
eliminating the 96 surviving odd-y classes to yield 3360/3456 = 35/36 and 100% elimination of
2 ∤ y and 3 | xyz.

5


Prime p

Equation

Prior (Zero-GRH)

This Paper (Zero-GRH)

Exact Frac.

17
17
11
11
11
13
13

x3r ± y 4m = z 17k
x3r ± y 6m = z 17k
3
x + y 4m = z 11 (3 ∤ m)
x3r + y 4m = z 11 (r ≥ 2, 3 ∤ m)
x3 + y 6m = z 11
x3 + y 4m = z 13 (3 ∤ m)
x3r + y 4m = z 13 (r ≥ 2, 3 ∤ m)

3408/3456 (98.61%)
376/384 (97.92%)
2712/3456 (78.47%)
—
344/384 (89.58%)
Open (even w/ GRH)
Open (odd r)

3456/3456
384/384
3168/3456
3264/3456
384/384
3264/3456
3360/3456

1/1 (100%)
1/1 (100%)
11/12 (91.67%)
17/18 (94.44%)
1/1 (100%)
17/18 (94.44%)
35/36 (97.22%)

Surviving Strata (out of 3456 or 384)
NONE! Completely solved unconditionally!
NONE! Independent (2, 3, 17) proof !
Only L864 [288]: (x mod 4, x mod 3, y mod 2) ∈ {(1, 0, 0), (2, 0, 1), (3, 1, 0)}
L864(2 | y) [192]; 100% of 2 ∤ y dead!
NONE! Independent zero-GRH (2, 3, 11) proof (cf. [7, 6])
Only L864 [192]: (v2 = 1, 3 | x) [96] & (x ≡ 7 (12), 2 | y) [96]; 100% of 3 | z dead!
Only L864(xr ≡ 7 (12), 2 | y) [96]; 100% of 2 ∤ y, 3 | xyz dead!

Table 2: Summary of unconditional (zero-GRH) breakthroughs at p = 17, 11, 13 certified in
BealCycle11.lean (Theorems 1–11) and verify beal paper8.py (Checks 1–6).

4

Formal Verification and Open Problems

All theorems are certified by two self-contained artifacts bundled with this record:
 lean/BealCycle11.lean: 11 standalone sorry-free theorems compiling cleanly under
Lean 4.36.0 (-DwarningAsError=true, 0 warnings, 0 Classical.choice, 8/11 strictly
axiom-free; bringing our cumulative formalized Beal library to 98 theorems).
 src/verify beal paper8.py: Zero-float, zero-CAS exact verifier passing AST AUDIT:
0/0/0 and Checks 1–6 from first principles.

Open Problems for Future Cycles.
+ (19)(Q): By [18, Theorem 4.2], 100%
1. Complete Resolution of x3 + y 4m = z 19 via Xns
of Level 864 and 100% of 4 | x are already eliminated on x3 + y 4m = z 19 , leaving solely the
+ (19)(Q)). Any unconditional determination
CM curve 288a1 (Q(i) inert at 19 =⇒ Xns
+
of Xns (19)(Q) (currently open [2, §5.5], [11]) would immediately close x3r ± y 4m = z 19k
identically to Theorem 2.2!

2. Eliminating the Final 1/36 (SW(−27, −162)(+3) =
864a1(−1) = 864d1) on x3r +y 4m =
√
z 13 (r ≥ 3 odd): Can a Multi-Frey curve over Q( −3) or a Chabauty obstruction on
X864a1 (13) eliminate the sole remaining 1/36 stratum to complete x3r + y 4m = z 13 for all
r ≥ 2?
+ (p) to p ∈ {31, 41, 43}: At p = 41 (41 ≡ 17 (mod 24)), only 27a1 survives
3. Extending Xns
(71/72 dead); at p = 31 (31 ≡ 7 (mod 24)) and p = 43 (43 ≡ 19 (mod 24), [18]), only
288a1 survives (119/144 dead).

References
[1] J. S. Balakrishnan, N. Dogra, J. S. Müller, J. Tuitman, and J. Vonk, Explicit Chabauty–Kim
for the split Cartan modular curve of level 13, Ann. of Math. (2) 189 (2019), 885–944.
[2] J. S. Balakrishnan, N. Dogra, J. S. Müller, J. Tuitman, and J. Vonk, Quadratic Chabauty
for modular curves: algorithms and examples, Compos. Math. 159 (2023), 1111–1172;
arXiv:2101.01862.
[3] M. A. Bennett, J. S. Ellenberg, and N. C. Ng, The Diophantine equation A4 + 2δ B 2 = C n ,
Int. J. Number Theory 6 (2010), 311–338.
[4] Y. Bilu, P. Parent, and M. Rebolledo, Rational points on X0+ (pr ), Ann. Inst. Fourier
(Grenoble) 63 (2013), 957–984.
[5] N. Bruin, On powers as sums of two cubes, in Algorithmic Number Theory (ANTS-IV),
Lecture Notes in Comput. Sci. 1838, Springer, Berlin, 2000, pp. 169–184.

6


[6] I. Chen and S. Siksek, Perfect powers expressible as sums of two cubes, J. Algebra 322
(2009), 638–656.
[7] S. R. Dahmen, Classical and modular methods applied to Diophantine equations, Ph.D.
thesis, Universiteit Utrecht, 2008.
[8] N. Freitas and A. Kraus, On the symplectic type of isomorphisms of the p-torsion of elliptic
curves, Mem. Amer. Math. Soc. 277 (2022), no. 1361; arXiv:1607.01218.
[9] N. Freitas, B. Naskrȩcki, and M. Stoll, The generalized Fermat equation with exponents
2, 3, n, Compos. Math. 156 (2020), 77–113; arXiv:1703.05058.
[10] A. Kraus, Sur l’équation a3 + b3 = cp , Experiment. Math. 7 (1998), 1–13.
[11] J. Mayle and J. Rouse, Rational points on modular curves via maps to elliptic curves with
rank zero, arXiv:2601.17202 (2026).
[12] L. Eriksson, The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and
Beal-Specific Level-9/Level-18 Modular Collapse for the Generalized Fermat–Beal Equation,
AIRR ARR-2026-0182ZZAHR696AVKK (2026).
[13] L. Eriksson, Complete Elimination of the 2 | z and 3 | z Branches of x3 + y 4m = z p ,
Universal Irreducibility on X0 (13), and Higher-Order Non-FLT Blocking Primes, AIRR
ARR-2026-1Y5Y150A8M8Q9A9K (2026).
[14] L. Eriksson, Complete Resolution of x3 + y 6m = z p for All Primes p ≡ 1 (mod 3), Annihilation of the 72a1 Obstruction, and Level-288 Elimination for x3 + y 4m = z p , AIRR
ARR-2026-6X4F1P68BD8AX8F9 (2026).
[15] L. Eriksson, Universal Two-Parameter 3 ∤ y Elimination for x3 + y 2k = z p , the Unified
1 + 3x + 2A ≡ 0 (mod 9) Collapse Law, Exact 5/6 Mod-36 Cornering of x3 + y 4m = z p ,
and a 3.324-Trillion-Pair Counterexample Frontier, AIRR ARR-2026-65RCNNHK5H9VY9J3
(2026).
[16] L. Eriksson, First-Principles Manin M-Symbol Decomposition of S2 (Γ0 (864))new , Breaking the Non-Split Cartan Wall on x3 + y 6m = z p (13/16 Classes for All p ≥
11), and the Universal Bézout–Noether Classification of Beal Frobenius Gaps, AIRR
ARR-2026-5HHYREQFAJ8BJV10 (2026).
[17] L. Eriksson, Inertial-Field Splitting, Global ℓ = 2, 3 Symplectic Annihilation on x3 + y 4m =
z p (97.22% Cornering at p ≡ 13 (mod 24), 100% Level-864 Elimination at p ≡ 7, 17
(mod 24)), and Complete Resolution of x3r + y 4m = z p (r ≥ 2, p ≡ 13 (mod 24)), AIRR
ARR-2026-72D1D678148KYASC (2026).
[18] L. Eriksson, Closing the Level-27 Inertial and F2 Obstructions on Generalized Fermat–Beal
Equations: 98.61% (71/72) Cornering of x3 + y 4m = z p at p ≡ 17 (mod 24), 96.875%
(31/32) Dirichlet Coverage of x3 + y 6m = z p , and Beal-Sharpened X − Annihilation Across
142 Primes p ≡ 19 (mod 24), AIRR ARR-2026-3MED5ZCHQ08H197R (2026).

7

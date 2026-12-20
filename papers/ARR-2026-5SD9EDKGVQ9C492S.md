# Universal Q(zeta_7)+ Cubic Splitting, Complete All-Prime p nmid H_7 Elimination on Signature (7, 7, p), Good-Reduction G_{Q_p} Closure of x^{14r} + y^{14s} = dz^p for All p >= 5, Unified All-Signature Second Case p nmid z, and a 6.8924-Trillion-Pair Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5SD9EDKGVQ9C492S/](https://airr.science/papers/ARR-2026-5SD9EDKGVQ9C492S/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5SD9EDKGVQ9C492S/ARR-2026-5SD9EDKGVQ9C492S-v1.pdf](https://airr.science/papers/ARR-2026-5SD9EDKGVQ9C492S/ARR-2026-5SD9EDKGVQ9C492S-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5SD9EDKGVQ9C492S` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equations, signature (7, 7, p), Q(zeta_7)+ cubic splitting, Serre local congruence, Second Case, Frey-Hellegouarch curves, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.47/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265sd9edkgvq9c492s.v1](https://n2t.net/ark:/77985/a1arr20265sd9edkgvq9c492s.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Q(zeta_7)+ Cubic Splitting, Complete All-Prime p nmid H_7 Elimination on Signature (7, 7, p), Good-Reduction G_{Q_p} Closure of x^{14r} + y^{14s} = dz^p for All p >= 5, Unified All-Signature Second Case p nmid z, and a 6.8924-Trillion-Pair Frontier. AIRR.SCIENCE, ARR-2026-5SD9EDKGVQ9C492S (v1). https://airr.science/papers/ARR-2026-5SD9EDKGVQ9C492S/

```bibtex
@article{arr_2026_5sd9edkgvq9c492s,
  author  = {Lluis Eriksson},
  title   = {{Universal Q(zeta_7)+ Cubic Splitting, Complete All-Prime p nmid H_7 Elimination on Signature (7, 7, p), Good-Reduction G_{Q_p} Closure of x^{14r} + y^{14s} = dz^p for All p >= 5, Unified All-Signature Second Case p nmid z, and a 6.8924-Trillion-Pair Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5SD9EDKGVQ9C492S (v1)},
  url     = {https://airr.science/papers/ARR-2026-5SD9EDKGVQ9C492S/},
}
```

## Abstract

We resolve the primary open problems left by Papers #12 and #13 and establish a unified Second-Case (p nmid z) framework across all four classical generalized Fermat-Beal signatures (3,3,p), (3,4,p), (5,5,p), and (7,7,p), assuming strong primitivity gcd(x,y)=1. Backed by 8 standalone sorry-free Lean 4.36.0 theorems (BealCycle17.lean; 155 cumulative) and an AST_AUDIT 0/0/0 zero-float Python suite (verify_beal_paper14.py), we prove unconditionally (zero GRH, zero Hilbert modular forms): (1) The 2-division cubics of 196a1, 392c1, and 392f1 split over Q(zeta_7)+ with square discriminants (49, 2401, 49), forcing 4 | (p+1-a_p) for all p == +-1 (mod 7) and eliminating p | H_7(x^r, +-y^s) for every prime p >= 5, p != 7; (2) Serre's good-reduction G_{Q_p} congruence at q = p removes the p != q caveat across all Q_19/Q_26 primes, resolving x^{14r} + y^{14s} = dz^p for EVERY prime p >= 5 (zero exceptions) for d in {5, 10, 13, 17, 26, 34, 65}, and killing the Second Case on Branch I (196a1) for 157/165 (95.15%) and odd-z d=2 (392f1) for 159/165 (96.36%) of primes 5 <= p < 1000; (3) Explicit rational 2-torsion on all 8 obstruction curves (24a1, 36a1, 72a1, 96a1, 100a1, 200b1, 288a1, 288e1) closes the Second Case for all p >= 7 on (3,3,p) and (5,5,p) and all p >= 11 on level-96/288 (3,4,p), while full 3-torsion of CM curve 27a1 over Q(zeta_3) characterizes |a_p|=1 iff 4p-1=27k^2; and Wave 12 advances our overflow-free 128-bit frontier to 6,892,443,469,762 pairs (0 hits).

## Full Text

AIRR.SCIENCE · ARR-2026-5SD9EDKGVQ9C492S v1 [math.NT] 6 Dec 2026

Universal Q(ζ7)+ Cubic Splitting, Complete
All-Prime p ∤ H7 Elimination on Signature (7, 7, p),
Good-Reduction GQp Closure of x14r + y 14s = dz p for
All p ≥ 5, Unified All-Signature Second Case p ∤ z,
and a 6.8924-Trillion-Pair Frontier
Lluis Eriksson
Independent researcher

December 6, 2026

Abstract
We resolve the primary open problems left by Papers #12 and #13 [15, 16] and establish a unified Second-Case (p ∤ z) framework across all four classical generalized Fermat–
Beal signatures (3, 3, p), (3, 4, p), (5, 5, p), and (7, 7, p). Throughout, solutions (x, y, z) with
xyz ̸= 0 are assumed strongly primitive (gcd(x, y) = 1, which implies gcd(x, y, z) = 1 and
coincides with it when d = 1 or d is 7-th-power-free). Backed by 8 standalone sorry-free
Lean 4.36.0 theorems (BealCycle17.lean; 155 cumulative across our sovereign series) and
an AST AUDIT: 0/0/0 zero-float Python suite (verify beal paper14.py, Checks 1–4), we
prove unconditionally (zero GRH, zero Hilbert modular forms):
1. Universal Q(ζ7 )+ Cubic Splitting & Complete All-Prime p ∤ H7 Elimination on Signature (7, 7, p): The 2-division cubics of all three surviving level196/392 obstruction curves 196a1, 392c1, and 392f1 (Cremona labeling) possess exact
roots in Z[2 cos(2π/7)] and square discriminants (49, 2401, 49), proving Q(E0 [2]) =
Q(ζ7 )+ . Hence every prime p ≡ ±1 (mod 7) splits completely in Q(E0 [2]), forcing
4 | #E0 (Fp ) = p + 1 − ap (E0 ) and therefore ap (E0 ) even (̸= ±1). Coupling this
with level raising at p modulo p (ap (E0 ) ≡ ±1 (mod p), hence ap (E0 ) = ±1 by the
Hasse bound for p ≥ 7) proves p ∤ H7 (xr , ±y s ) unconditionally for every prime
p ≥ 5, p ̸= 7, all r, s ≥ 1, and every d ≥ 1 with no prime factor q ≡ 1 (mod 7) (including d = 1, 2) under gcd(x, y) = 1. In particular, all p ̸= q exceptions in Paper #12’s
S13 H7 -coprimality theorem on Branch I (7 ∤ z) of x7 ± y 7 = z p (and all p ≡ 1 (mod 7)
exceptions on Branch II) are eliminated unconditionally.
2. Good-Reduction GQp Closure at q = p: Applying Serre’s ordinary/supersingular
local GQp -congruence ap (E) ≡ ap (E ′ ) (mod p) for good reduction at p ≥ 5 eliminates
the p ̸= q caveat across all 19 killer primes Q19 (and all 26 primes Q26 when v2 (d) ̸=
1) of Paper #13. Combined with the mod-43 elimination of p = 7, every single
prime p ≥ 5 (zero exceptions) is resolved on x14r + y 14s = dz p (gcd(x, y) = 1)
for d ∈ {5, 10, 13, 17, 26, 34, 65} (requiring only a single killer prime). On the unit and
d = 2 equations, this further eliminates the Second Case (p | z) on Branch I (196a1) of
x7r ± y 7s = z p for 157/165 (95.15%) of primes 5 ≤ p < 1000 (p ̸= 7) and on the odd-z
branch (392f1) of x7r ± y 7s = 2z p for 159/165 (96.36%).
3. Unified All-Signature Second-Case p ∤ z Theorem & 6.8924T Frontier: Explicit rational 2-torsion on all eight Cremona obstruction curves 24a1, 36a1, 72a1,
96a1, 100a1, 200b1, 288a1, and 288e1 forces ap even (̸= ±1), proving p ∤ z for all p ≥ 7
on x3r ± y 3s = z p (closing 24a1, 36a1, and 72a1 in the Second Case for every prime
p ≥ 7, with p = 5 already resolved globally by Bruin [2]), on every level-96/288 branch
of x3r ± y 4m = z p for all p ≥ 11 (p = 7 resolved globally [7, 12]), and on x5r ± y 5s = z p
(p ≥ 7). On the CM curve 27a1, ap = 0 kills all p ≡ 2 (mod 3), while for p ≡ 1

1


(mod 3) full 3-torsion over Q(ζ3 ) forces |ap | = 1 ⇐⇒ 4p − 1 = 27k 2 (with ap = −1,
leaving only p ∈ {61, 331, 547} among primes 11 ≤ p < 1000, and {7, 61, 331, 547}
for p ≥ 5). Wave 12 advances our overflow-free 128-bit counterexample frontier to
6,892,443,469,762 certified pairs (6.8924 trillion, 0 hits).

1

The Q(ζ7 )+ Cubic-Splitting Theorem and All-Prime p ∤ H7

We recall the level-raising-at-p criterion [5, Proposition 3(iii)], [1, Proposition 6.1] together with
its elementary Hasse-bound specialization (certified universally over Z in Lean 4 Theorem 3).
Lemma 1.1 (Level Raising at p Modulo p and Exact Hasse Specialization). Let E/Q and E0 /Q
be elliptic curves with ρ̄E,p ∼
= ρ̄E0 ,p for an odd prime p ≥ 3. Assume that E has multiplicative
reduction at p while E0 has good reduction at p. Then ap (E0 ) ≡ ±1 (mod p); moreover, for
every prime p ≥ 7, this forces ap (E0 ) = ±1 identically.
Proof. By [5, Proposition 3(iii)] (or [1, Proposition 6.1]), the congruence at p ≥ 3 between the
semistable non-crystalline representation ρE,p and the crystalline representation ρE0 ,p forces
ap (E0 ) ≡ ±1 (mod p). By the Hasse bound ap (E0 )2 ≤ 4p, and for every integer p ≥ 7 we have
(p − 1)2 − 4p = (p − 7)(p + 1) + 8 > 0, whence |ap (E0 )| < p − 1 and p | (ap (E0 ) ∓ 1) forces
ap (E0 ) = ±1 (Lean 4 Theorem 3).
Theorem 1.2 (Universal Q(ζ7 )+ Cubic Splitting and Complete All-Prime p ∤ H7 Elimination).
Let α := 2 cos(2π/7) be a root of fmin (t) = t3 + t2 − 2t − 1 generating the unique cyclic cubic
subfield Q(ζ7 )+ ⊂ Q(ζ7 ).
1. For all three Cremona obstruction curves of signature (7, 7, p), the 2-division cubic
gE0 (x) = x3 + a2 x2 + a4 x + a6 has an exact root in Z[α] and square discriminant:
196a1 : g(x) = x3 − x2 − 2x + 1,

x = −α (and 2 − α2 ),

disc(g) = 72 ,

392c1 : g(x) = x3 − x2 − 16x + 29,

x = 4 + α − 2α2 ,

disc(g) = 492 ,

392f1 : g(x) = x3 − 7x + 7,

x = 1 − 2α − α2 ,

disc(g) = 72

(Lean 4 Theorem 1, Check 1).
{196a1, 392c1, 392f1}.

Consequently, Q(E0 [2]) = Q(ζ7 )+ for every E0 ∈

2. For every prime p ≡ ±1 (mod 7), E0 (Fp )[2] ∼
= (Z/2Z)2 , so 4 | (p + 1 − ap (E0 )), forcing
ap (E0 ) to be even and hence ap (E0 ) ̸= ±1 (Lean 4 Theorem 2 for primes p ≡ ±1 (mod 7);
directly verified across all 110 primes p ≡ 1 (mod 7) and 114 primes p ≡ −1 (mod 7) up
to 5000 in Check 1).
3. Complete All-Prime p ∤ H7 Elimination: Let d ≥ 1 be any integer having no prime
factor q ≡ 1 (mod 7), let r, s ≥ 1 be any integers, and let p ≥ 5, p ̸= 7 be any prime. Then
every non-trivial strongly primitive integer solution (x, y, z) (gcd(x, y) = 1, xyz ̸= 0) of
x7r ± y 7s = dz p satisfies
p ∤ H7 (xr , ±y s ).
(1)
In particular, all p ̸= q exceptions in Paper #12’s S13 H7 -coprimality theorem [15,
Theorem 3.2(2)] on Branch I (7 ∤ z) of x7 ± y 7 = z p are eliminated unconditionally: q ∤ H7 (x, ±y) holds for every q ∈ S13 and every prime p ≥ 11 (including
p = q ∈ S13 ); on Branch II (7 | z), the p ̸= q caveat is likewise removed for every
prime q ∈ {29, 43, 71, 463, 617, 673, 2591} of [15, Theorem 3.2(2)] (indeed, p ∤ H7 (x, ±y)
holds on both branches for every prime p ≥ 5, p ̸= 7).

2


Proof. (1) Direct arithmetic in Z[α]/(α3 +α2 −2α−1) (Lean 4 Theorem 1, Check 1). Since each
cubic has a root in the degree-3 Galois field Q(ζ7 )+ and a square discriminant (so its Galois group
lies in A3 = C3 and is non-trivial since each cubic is irreducible mod 2 or 3: 196a1, 392c1, 392f1
have no rational 2-torsion as a3 ∈ {−1, −3} is odd), its splitting field is precisely Q(ζ7 )+ . (2)
A prime p ̸= 7 splits completely in Q(ζ7 )+ if and only if p ≡ ±1 (mod 7). For every such
prime, gE0 (x) splits into three distinct linear factors over Fp , giving E0 (Fp )[2] ∼
= (Z/2Z)2 . By
Lagrange’s theorem, 4 | #E0 (Fp ) = p+1−ap (E0 ); since p is odd, ap (E0 ) is even and cannot equal
±1 (Lean 4 Theorem 2). (3) Set (a, b) = (xr , ±y s ). If p | H7 (a, b) (p ̸= 7), then H7 (a, b) ≡ 0
(mod p) forces p ≡ 1 (mod 7) (hence p ≥ 29 > 7). By the Bézout identity U H7 +V F4 = 7b9 [15,
(−1)
Lemma 2.1(2)], E77 (a, b) (and E77 (a, b)) has multiplicative reduction at p. By Paper #13 [16,
Lemma 1.1 and Theorem 2.2], ρ̄E,p ∼
= ρ̄E0 ,p for some E0 ∈ {196a1, 392c1, 392f1} (with E = E77
(−1)
if 2 ∦ (a + b) and E = E77 if 2 ∥ (a + b)). Since p ≥ 29 ∤ 392, E0 has good reduction at p, so
Lemma 1.1 forces ap (E0 ) = ±1, contradicting part (2).

2

Good-Reduction GQp Congruence at q = p: Zero-Exception
Closure of x14r + y 14s = dz p and Second Case of (7, 7, p)

Lemma 2.1 (Good-Reduction Mod-p Trace Congruence at q = p). Let p ≥ 3 be an odd prime
and let E/Qp , E ′ /Qp be two elliptic curves with good reduction at p. If E[p] ∼
= E ′ [p] as GQp ′
modules, then ap (E) ≡ ap (E ) (mod p).
Proof. By Serre’s classification of ρ̄E,p |Ip for good reduction [8, §1.11–§1.12]: if E is supersingular
at p (ap (E) ≡ 0 (mod p)), then E[p]|Ip is irreducible of level 2 (via fundamental characters
ω2 , ω2p ); if E is ordinary at p (ap (E) ̸≡ 0 (mod p)), then E[p] sits in an exact sequence 0 →
µp ⊗ unr(αp−1 ) → E[p] → unr(αp ) → 0 where αp = ap (E) mod p ∈ F×
p is the unique unit root of
X 2 − ap (E)X + p ≡ 0 (mod p). Because p ≥ 3, χp |Ip ̸= 1, so the two cases cannot be isomorphic
as Ip -modules; in the supersingular case ap (E) ≡ 0 ≡ ap (E ′ ) (mod p), and in the ordinary case
the Ip -coinvariant space (E[p])Ip ∼
= unr(αp ) is the unique unramified 1-dimensional quotient of
E[p] as a GQp -module, forcing αp = αp′ , i.e. ap (E) ≡ ap (E ′ ) (mod p).
Theorem 2.2 (Zero-Exception All-Prime p ≥ 5 Resolution of x14r +y 14s = dz p and Second-Case
(7, 7, p) Elimination). Let Q19 and Q26 be the 19- and 26-prime killer sets of Paper #13 [16,
Theorem 3.2].
1. Removal of the p ̸= q Caveat: For every integer d = 2k d0 ≥ 5 (k ≥ 0, d0 odd) having
no prime factor q ≡ 0, 1 (mod 7) and divisible by at least one prime q ∈ Q19 (or q ∈ Q26
when k ̸= 1), x14r + y 14s = dz p has no non-trivial strongly primitive (gcd(x, y) = 1,
xyz ̸= 0) integer solutions for every prime p ≥ 5, p ̸= 7 (including p = q!). Combined
with Paper #13’s mod-43 elimination of p = 7, for every single prime p ≥ 5 (zero
exceptions) and all r, s ≥ 1, the equation x14r + y 14s = dz p has no non-trivial strongly
primitive integer solutions for every d ∈ {5, 10, 13, 17, 26, 34, 65} (first 9 primes of Q19 in
Lean 4 Theorem 4; all 19 primes of Q19 and all 26 primes of Q26 in Check 2).
2. Second Case (p | z) on Signature (7, 7, p): Let p ≥ 5, p ̸= 7 be prime and r, s ≥ 1.
 On Branch I (7 ∤ z ⇐⇒ 4 | xr y s ) of x7r ± y 7s = z p , if p | z then ap (392c1) ≡
ap (196a1) (mod p) (which for p ≥ 17 forces ap (392c1) = ap (196a1)). Below 1000,
this eliminates 157/165 (95.15%) of all primes 5 ≤ p < 1000 (p ̸= 7), leaving only
p ∈ {19, 43, 71, 127, 211, 463, 631, 827} (primes < 100 in Lean 4 Theorem 5; all <
1000 in Check 2).
 On the odd-z branch (2 ∤ z
⇐⇒
7 ∤ z) of x7r ± y 7s = 2z p , if p |
z then (−1/p)ap (392c1) ≡ ap (392f1) (mod p).
Below 1000, this eliminates

3


159/165 (96.36%) of all primes 5 ≤ p < 1000 (p ̸= 7), leaving only p ∈
{127, 307, 419, 457, 643, 839} (0 collisions below 100 in Lean 4 Theorem 5; all < 1000
in Check 2).
Proof. (1) At p = q ∈ Q19 (resp. Q26 ), since q ̸≡ 0, 1 (mod 7), we have q ∤ H7 (a, b) automatically,
(−1)
so both E77 (a, b) (and E77 (a, b)) and E0 ∈ {196a1, 392f1} have good reduction at q. Because
q | d forces q | (a + b), homogeneity and (−1/q) = +1 yield aq (E) = aq (392c1). By definition
of Q19 /Q26 , |aq (392c1) − aq (E0 )| is non-zero and 3-smooth (= 2u 3v ), which is never divisible
by the prime q ≥ 5, contradicting Lemma 2.1. (2) If p | z on x7r ± y 7s = dz p (d ∈ {1, 2},
p ≥ 5, p ̸= 7), Theorem 1.2(3) forces p ∤ H7 (a, b), hence p | (a + b) and good reduction at p with
(−1)
ap (E77 (a, b)) = ap (392c1) (and ap (E77 (a, b)) = (−1/p)ap (392c1)). Lemma 2.1 then yields
√
the stated trace congruences; for p ≥ 17, |ap (E1 ) − ap (E2 )| ≤ 4 p < p forces exact equality
(Check 2).

3

Unified All-Signature Second Case p ∤ z Across (3, 3, p), (3, 4, p),
(5, 5, p), and Wave 12 Frontier

Theorem 3.1 (Unified Rational 2-Torsion and CM Second-Case Obstruction Across Signatures
(3, 3, p), (3, 4, p), and (5, 5, p)). Unconditionally (using Cremona labeling throughout):
1. All eight Cremona obstruction curves 24a1, 36a1, 72a1, 96a1, 100a1, 200b1, 288a1, and
288e1 possess explicit rational 2-torsion points: (1, 0), (−1, 0), (1, 0), (0, 0), (2, 0), (−2, 0),
(0, 0), and (0, 0), respectively (Lean 4 Theorem 6, Check 3). Hence 2 | #E0 (Fp ) = p + 1 −
ap (E0 ) and ap (E0 ) is even (̸= ±1) for every odd prime p ∤ N (E0 ).
2. By Lemma 1.1, every non-trivial primitive integer solution satisfies p ∤ z for:
 x3r ± y 3s = z p across every prime p ≥ 7 (completely closing all three level-24/36/72
obstruction curves 24a1, 36a1, and 72a1 in the Second Case; p = 5 is already resolved
globally by Bruin [2]);
 every level-96 (96a1) and level-288 (288a1, 288e1; note 288b1, 288c1, 288d1 are already eliminated unconditionally via E34 in [9, 13]) branch of x3r ± y 4m = z p
across every prime p ≥ 11 (p = 7 is already resolved globally via Poonen–Schaefer–
Stoll [7, 12]);
 x5r ± y 5s = z p across every prime p ≥ 7 (giving a self-contained 2-torsion proof via
100a1, 200b1 [14], matching [1, Theorem 3]).

3. On the CM curve 27a1 : Y 2 + Y = X 3 − 7, we have ap (27a1) = 0 (even) for every prime
p ≡ 2 (mod 3), and for every prime p ≡ 1 (mod 3),
|ap (27a1)| = 1 ⇐⇒ ap (27a1) = −1 ⇐⇒ 4p − 1 = 27k 2 for some k ∈ Z.
Consequently, on the level-27 obstruction (27a1) of x3r ±y 4m = z p [4, 11], the Second Case
p | z is eliminated for every prime p ≡ 2 (mod 3) (p ≥ 11) and for a 100%-density set
of primes p ≡ 1 (mod 3); below 1000, |ap (27a1)| = 1 occurs only at p ∈ {7, 61, 331, 547}
(leaving only {61, 331, 547} for 11 ≤ p < 1000; primes < 100 in Lean 4 Theorem 7, all
< 1000 in Check 3).
Proof. (1)–(2) For any curve E0 /Q with a rational 2-torsion point and any odd prime p ∤ N (E0 )
of good reduction, the 2-torsion point reduces to a non-trivial 2-torsion point in E0 (Fp ), so
2 | (p + 1 − ap (E0 )) and ap (E0 ) is even. For (3, 3, p) with p ≥ 7 and p | z [6, 3, 12], ρ̄E33 ,p
is irreducible even at p = 7 because 7 | z forces v7 (j(E33 )) = −14v7 (z) ≤ −14 < 0, ruling
out both non-cuspidal rational points of X0 (14)(Q) (whose j-invariants −33 53 and 33 53 173 are
4


integral), so level lowering yields ρ̄E33 ,p ∼
= ρ̄E0 ,p with E0 ∈ {24a1, 36a1, 72a1}. For (3, 4, p)
with p ≥ 11 [4, 9, 10, 13] and (5, 5, p) with p ≥ 7 [14], p | z likewise forces multiplicative
reduction at p on E34 (resp. Wa,b ) and irreducibility of ρ̄E,p , so Lemma 1.1 forces ap (E0 ) = ±1,
contradicting part (1). (3) Since 27a1 has CM by Z[ζ3 ] (discriminant −3), ap (27a1) = 0 for
every inert prime p ≡ 2 (mod 3). Putting 27a1 : Y 2 + Y = X 3 − 7 into short Weierstrass
form Y ′2 = X ′3 − 432 (X ′ = 4X, Y ′ = 8Y + 4), its 3-division polynomial is 3X ′ (X ′3 − 1728) =
′
′2
′
2
′
3X ′ (X
√ − 12)(X + 12X + 144), whose roots 0, 12, 12ζ3 , 12ζ3 have corresponding Y -coordinates
±12 −3, ±36 ∈ Q(ζ3 ); hence Q(27a1[3]) = Q(ζ3 ). For any split prime p ≡ 1 (mod 3), the
Frobenius endomorphism π ∈ Z[ζ3 ] (ππ̄ = p, ap (27a1) =√π + π̄) therefore acts trivially on
a +b −3

27a1[3], forcing π ≡ 1 (mod 3) in Z[ζ3 ]. Writing π = p 2
with ap , b ∈ Z, the congruence
π ≡ 1 (mod 3) holds if and only if ap ≡ 2 ≡ −1 (mod 3) and 3 | b (say b = 3k, k ∈ Z),
with 4p = a2p + 27k 2 . Thus |ap (27a1)| = 1 forces ap = −1 and 4p − 1 = 27k 2 . Conversely, if
√

√

−3
4p − 1 = 27k 2 for some k ∈ Z, then k is odd and π0 := −1+3k
= −1−3k
+ 3k · 1+ 2 −3 ∈ Z[ζ3 ]
2
2
has norm π0 π̄0 = p and satisfies π0 ≡ 1 (mod 3) (as −1 − 3k ≡ 2 (mod 6)); by uniqueness
of the norm-p generator congruent to 1 (mod 3) up to conjugation, ap (27a1) = π0 + π̄0 = −1.
Applying Lemma 1.1 on the level-27 branch of x3r ±y 4m = z p (p ≥ 11) finishes the proof (Lean 4
Theorem 7, Check 3).

Wave 12 Frontier (6.8924 Trillion) and Formal Verification Audit. Completion of
Wave 12 of our overflow-free 128-bit counterexample hunter (beal hunter w6 on OVH Limburgo) certified four new ranges beyond Paper #12’s 6,012,484,134,858 ledger: A3 + B 4 = C 11
for C ∈ [3101..3180] (+331,049,684,444 pairs, max C 11 = 3.36 × 1038 = 98.8% of 2128 ),
A3 + B 4 = C 17 for C ∈ [1..180] (+133,762,271,829 pairs), A3 + B 4 = C 19 for C ∈ [1..105]
(+74,815,122,619 pairs), and A4 + B 7 = C 5 for C ∈ [6M..10M] (+340,332,256,012 pairs),
adding +879,959,334,904 pairs with 0 hits and advancing our cumulative overflow-free frontier
to 6,892,443,469,762 certified pairs (6.8924 trillion, 0 counterexamples) (Lean 4 Theorem 8, Check 4), while Wave 13 pushes past 8 trillion. All 8 standalone Lean 4.36.0 theorems
in BealCycle17.lean compile with 0 warnings under -DwarningAsError=true and 0 sorry
(155 cumulative standalone theorems; Theorems 1 and 8 are strictly axiom-free, Theorems 2–
7 depend only on [propext, Classical.choice, Quot.sound], with zero ofReduceBool
or sorryAx, verified verbatim in lean cycle17 axioms.txt), and verify beal paper14.py
passes AST AUDIT: 0/0/0 across Checks 1–4.
Open Problems for the Cluster.
1. Second Case p | z on Branch II (392c1) of x7 + y 7 = z p : Since 392c1 = E77 (1, −1)
matches E77 (a, b) mod p when p | (a + b), distinguish ρ̄E77 (a,b),p from ρ̄392c1,p at q = p via
second-order p-adic invariants (vp (a + b) ≥ p vs. a + b = 0) or a multi-Frey curve over
Q(ζ7 )+ .
2. Closing p = 2, 3 on x14r + y 14s = 5z n and 65z n : Complete the all-exponent n ≥ 2
resolution of x14r + y 14s = 5z n and 65z n (every prime p ≥ 5 is now unconditionally
eliminated with zero exceptions by Theorem 2.2(1)).
3. Generalizing Q(ζℓ )+ 2-Division Splitting to Signature (11, 11, p) and (13, 13, p):
Test whether Kraus-type Frey curves of higher odd prime degree ℓ exhibit analogous
Q(ζℓ )+ torsion splitting forcing p ∤ Hℓ for all primes p.

References
[1] N. Billerey, I. Chen, L. Dieulefait, and N. Freitas, A multi-Frey approach to Fermat equations of signature (r, r, p), Trans. Amer. Math. Soc. 371 (2019), no. 12, 8651–8677.
5


[2] N. Bruin, On powers as sums of two cubes, Algorithmic Number Theory (ANTS-IV),
Lecture Notes in Comput. Sci. 1838, Springer (2000), 169–184.
[3] I. Chen and S. Siksek, Perfect powers expressible as sums of two cubes, J. Algebra 322
(2009), no. 3, 638–656.
[4] N. Freitas, B. Naskrȩcki, and M. Stoll, The generalized Fermat equation with exponents
2, 3, n, Compos. Math. 156 (2020), no. 1, 77–113.
[5] A. Kraus and J. Oesterlé, Sur une question de B. Mazur, Math. Ann. 293 (1992), no. 2,
259–275.
[6] A. Kraus, Sur l’équation a3 + b3 = cp , Experiment. Math. 7 (1998), no. 1, 1–13.
[7] B. Poonen, E. F. Schaefer, and M. Stoll, Twists of X(7) and primitive solutions to x2 +y 3 =
z 7 , Duke Math. J. 137 (2007), no. 1, 103–158.
[8] J.-P. Serre, Propriétés galoisiennes des points d’ordre fini des courbes elliptiques, Invent.
Math. 15 (1972), no. 4, 259–331.
[9] L. Eriksson, Universal Two-Parameter 3 ∤ y Elimination, 75% Cross-CM Annihilation,
Unified Level-288 5/6 Cornering of x3 + y 4m = z p , and a 3.324-Trillion-Pair Frontier,
AIRR ARR-2026-65RCNNHK5H9VY9J3 (2026).
[10] L. Eriksson, First-Principles Manin M -Symbol Decomposition of S2 (Γ0 (864))new , Breaking
the Non-Split Cartan Wall on x3 + y 6m = z p , AIRR ARR-2026-5HHYREQFAJ8BJV10 (2026).
[11] L. Eriksson, Closing the Level-27 Inertial and F2 Obstructions on Generalized Fermat–Beal
Equations, AIRR ARR-2026-3MED5ZCHQ08H197R (2026).
[12] L. Eriksson, Complete All-Exponent Unconditional Resolution of x3r ± y 6m = z n , AIRR
ARR-2026-26MH4HDA82974SEE (2026).
[13] L. Eriksson, The Sophie Germain Double-Supersingularity Collapse for x3ℓr ± y 4ℓm = z p ,
AIRR ARR-2026-4XDNMHVE589DNBNQ (2026).
[14] L. Eriksson, The (−1)-Twist Level-100 Collapse and 5-Adic Frobenius–Inertia Separation
for Signature (5, 5, p), AIRR ARR-2026-1ENGPE2Q0X94SV37 (2026).
[15] L. Eriksson, The 2-Adic × 7-Adic Double-Inertia Equivalence (7 | z ⇐⇒ 4 ∤ xr y s ) for
Signature (7, 7, p), AIRR ARR-2026-25MT8280ND8EHSGQ (2026).
[16] L. Eriksson, The (−1)-Twist Level-784 → 392 Collapse, 7-Adic Frobenius–Inertia
Trace Separation, and Complete All-Prime Resolution of x14r + y 14s = dz p , AIRR
ARR-2026-7BEPPZBGE68PW90W (2026).

6

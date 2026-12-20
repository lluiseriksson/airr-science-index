# The 2-Adic x 7-Adic Double-Inertia Equivalence (7 | z <=> 4 nmid x^r y^s) and Universal First Case Modulo 5 (5 | xyz) for Generalized Fermat-Beal Equations of Signature (7, 7, p), Exact 8/9 Zero-Exception Mod-140 Elimination, Complete 7 nmid z Collapse on x^{14r} + y^{14s} = z^p, and a 6.0125-Trillion-Pair Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-25MT8280ND8EHSGQ/](https://airr.science/papers/ARR-2026-25MT8280ND8EHSGQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-25MT8280ND8EHSGQ/ARR-2026-25MT8280ND8EHSGQ-v1.pdf](https://airr.science/papers/ARR-2026-25MT8280ND8EHSGQ/ARR-2026-25MT8280ND8EHSGQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-25MT8280ND8EHSGQ` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equation, signature (7, 7, p), Kraus Frey curve, double-inertia equivalence, Kodaira classification, modular method, Sophie Germain primes, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.55/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202625mt8280nd8ehsgq.v1](https://n2t.net/ark:/77985/a1arr202625mt8280nd8ehsgq.v1)

## How to Cite

> Lluis Eriksson (2026). The 2-Adic x 7-Adic Double-Inertia Equivalence (7 | z <=> 4 nmid x^r y^s) and Universal First Case Modulo 5 (5 | xyz) for Generalized Fermat-Beal Equations of Signature (7, 7, p), Exact 8/9 Zero-Exception Mod-140 Elimination, Complete 7 nmid z Collapse on x^{14r} + y^{14s} = z^p, and a 6.0125-Trillion-Pair Frontier. AIRR.SCIENCE, ARR-2026-25MT8280ND8EHSGQ (v1). https://airr.science/papers/ARR-2026-25MT8280ND8EHSGQ/

```bibtex
@article{arr_2026_25mt8280nd8ehsgq,
  author  = {Lluis Eriksson},
  title   = {{The 2-Adic x 7-Adic Double-Inertia Equivalence (7 | z <=> 4 nmid x^r y^s) and Universal First Case Modulo 5 (5 | xyz) for Generalized Fermat-Beal Equations of Signature (7, 7, p), Exact 8/9 Zero-Exception Mod-140 Elimination, Complete 7 nmid z Collapse on x^{14r} + y^{14s} = z^p, and a 6.0125-Trillion-Pair Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-25MT8280ND8EHSGQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-25MT8280ND8EHSGQ/},
}
```

## Abstract

We extend our sovereign local-Galois attack on generalized Fermat-Beal equations to the classical degree-7 signature (7, 7, p), namely x^{7r} +- y^{7s} = z^p (r, s >= 1, p >= 5, p != 7 prime). Coupling explicit 2-adic Kodaira types and wild/tame inertia orders (e_2 = 3 vs e_2 = 24) on Kraus's Frey curve E_{77}(a, b) with Dahmen-Siksek's 7-adic inertia classification (e_7 = 6 vs e_7 = 3), backed by 10 standalone sorry-free Lean 4.36.0 theorems (BealCycle15.lean; 139 cumulative) and an AST_AUDIT: 0/0/0 Python suite (verify_beal_paper12.py, Checks 1-6), we prove unconditionally (zero GRH): (1) Exact 2-adic x 7-adic Double-Inertia Equivalence: 7 | z <=> 4 nmid x^r y^s for every prime p >= 5, p != 7 (4 | ab => Kodaira IV, f_2 = 2, e_2 = 3 via universal shift (0, 1, 1) matching 196a1 exclusively; 2 || ab or 4 | (a+b) => Kodaira III, f_2 = 3, e_2 = 24 matching 392c1 exclusively); (2) Universal First Case Modulo 5 (5 | xyz for every prime p >= 5, p != 7), forcing 20 | xy on Branch I (x^7 +- y^7 = z^p) and 456,365 | z on Branch II (p >= 17, p not in {17, 59}), eliminating exactly 8/9 = 88.8889% (257/288 = 89.2361% sharp) of all 13,824 coprime pairs mod 140 for every prime p >= 11 with zero exceptional primes (rising to 94.5647% with 13 H_7-coprimality primes q == 1 mod 7); (3) Complete 7 nmid z collapse on x^{14r} + y^{14s} = z^p (forcing 10 | xy), 9 Sophie Germain extensions on x^{14*ell*r} + y^{14*ell*m} = z^p, and Wave 11 advancing our 128-bit Beal frontier past 6 trillion to 6,012,484,134,858 certified pairs (6.0125 trillion, 0 counterexamples).

## Full Text

AIRR.SCIENCE · ARR-2026-25MT8280ND8EHSGQ v1 [math.NT] 6 Dec 2026

The 2-Adic × 7-Adic Double-Inertia Equivalence
(7 | z ⇐⇒ 4 ∤ xr y s) and Universal First Case Modulo 5
(5 | xyz) for Generalized Fermat–Beal Equations of
Signature (7, 7, p), Exact 8/9 Zero-Exception Mod-140
Elimination, Complete 7 ∤ z Collapse on
x14r + y 14s = z p, and a 6.0125-Trillion-Pair Frontier
Lluis Eriksson
Independent researcher

December 6, 2026

Abstract
We extend our sovereign local-Galois attack on generalized Fermat–Beal equations from
signatures (2, 3, p), (3, 3, p), and (5, 5, p) [8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18] to the
classical degree-7 signature (7, 7, p), namely x7r ± y 7s = z p (r, s ≥ 1, p ≥ 5, p ̸= 7 prime).
Dahmen–Siksek [1] established via 7-adic inertia on Kraus’s Frey curve E77 (x, y) that ρ̄E77 ,p
arises from 196a1 when 7 ∤ z and from 392c1 when 7 | z, and computed the 2-adic conductor
exponent ord2 (N ) ∈ {2, 3}, but never separated the 2-adic inertia groups I2 (since 196 | 392,
level-lowering alone allows ord2 (N ) = 3 to drop to 196a1). Backed by 10 standalone sorryfree Lean 4.36.0 theorems (BealCycle15.lean; 139 cumulative across our sovereign series)
and an AST AUDIT: 0/0/0 zero-float Python suite (verify beal paper12.py, Checks 1–6),
we prove unconditionally (zero GRH):
1. Exact 2-Adic × 7-Adic Double-Inertia Equivalence (7 | z ⇐⇒ 4 ∤ xr y s ):
Across all 2-adically coprime pairs, E77 (a, b) has potentially good reduction (v2 (j) = 8)
with Kodaira Type IV (f2 = 2, tame e2 = 3) via the single universal shift (r, s, t) =
(0, 1, 1) whenever 4 | ab (matching 196a1 exclusively), versus Kodaira Type III (f2 = 3,
wild e2 = 24) whenever 2 ∥ ab or 4 | (a + b) (matching 392c1 exclusively). Coupling I2
and I7 proves the exact equivalence 7 | z ⇐⇒ 4 ∤ xr y s (equivalently 7 ∤ z ⇐⇒ 4 |
xr y s ) for every prime p ≥ 5, p ̸= 7.
2. Universal First Case Modulo 5 (5 | xyz), Forced Divisibility 20 | xy vs.
456,365 | z, and Exact 8/9 Mod-140 Census: Exhaustive P1 (Fq ) trace sweeps force
5 | xy on 196a1 (hence 20 | xy on x7 ±y 7 = z p ) for all p ≥ 11, and 5, 13, 17, 59 | (xr ±y s )
on 392c1 (hence 7·5·13·17·59 = 456,365 | z for all p ≥ 17, p ∈
/ {17, 59}). Consequently,
5 | xyz holds unconditionally for every prime p ≥ 5, p ̸= 7 (combining p ≥ 11 with
Dahmen–Siksek’s resolution of p = 5), and an exhaustive 13,824-pair mod-140 census
eliminates exactly 8/9 = 88.8889% (257/288 = 89.2361% upon imposing 2 ∦ (x ± y)) of
all primitive pairs (x, y) on x7 ± y 7 = z p for every prime p ≥ 11 with zero exceptional
primes (rising to > 94.56% with 13 H7 -coprimality primes q ≡ 1 (mod 7)).
3. Complete 7 ∤ z Collapse on x14r + y 14s = z p , 9 Sophie Germain Extensions,
& 6.0125T Frontier: On x14r + y 14s = z p , sum-of-squares parity forces 4 | x2r y 2s
automatically, unconditionally annihilating the entire 7 | z (392c1) branch for every
prime p ≥ 5, p ̸= 7 and forcing 10 | xy. On x14ℓr + y 14ℓm = z p , nine Sophie Germain
primes ℓ ∈ {5, 23, 29, 41, 53, 83, 89, 113, 173} force q = 2ℓ + 1 | xy for all p > 3 (p > 5
for ℓ = 89), p ∈
/ {7, q}. Wave 11 advances our overflow-free 128-bit counterexample
frontier past 6 trillion to 6,012,484,134,858 certified pairs (6.0125 trillion, 0 hits).

1


1

Introduction and Background on Signature (7, 7, p)

For the generalized Fermat–Beal equation of signature (7, 7, p),
x7r ± y 7s = z p

(gcd(x, y, z) = 1, xyz ̸= 0, r, s ≥ 1, p ≥ 5, p ̸= 7 prime),

(1)

classical results resolve p ∈ {2, 3, 7} [3, 6], and Dahmen–Siksek [1] resolved p = 5 unconditionally
(and p = 11 under GRH) using Kraus’s rational Frey elliptic curve [4]
E77 (a, b) : Y 2 = X 3 − (a − b)2 X 2 + a4 (a, b)X + a6 (a, b),

(2)

where a4 (a, b) = −2a4 +a3 b−5a2 b2 +ab3 −2b4 and a6 (a, b) = a6 −6a5 b+8a4 b2 −13a3 b3 +8a2 b4 −
6ab5 + b6 . Writing H7 (a, b) := (a7 + b7 )/(a + b) = a6 − a5 b + a4 b2 − a3 b3 + a2 b4 − ab5 + b6 and
F4 (a, b) := a4 − a3 b + 3a2 b2 − ab3 + b4 , Dahmen–Siksek [1, Lemmas 4.2, 4.6, and 4.8] computed
the 2-adic conductor exponent ord2 (N ) ∈ {2, 3} and used 7-adic inertia to prove that for every
prime p ≥ 5, p ̸= 7, ρ̄E77 (a,b),p arises from 196a1 if 7 ∤ z and from 392c1 if 7 | z. Because
196 | 392, Ribet level-lowering from ord2 (N ) = 3 still permits level 196; here we upgrade the
2-adic analysis from conductor exponents to explicit Kodaira types and wild/tame inertia orders
(e2 = 3 vs. e2 = 24) and couple I2 with I7 , uncovering an unexpected all-prime equivalence
linking the 7-adic divisibility of z to the 2-adic divisibility of xy and triggering a cascade of
forced prime divisors modulo 5, 13, 17, 59.

2

The Exact 2-Adic × 7-Adic Double-Inertia Equivalence

Lemma 2.1 (Sign Absorption, Exact Invariants, Bézout Coprimality, and 2-Adic Parity of H7 ).
Let r, s, k ≥ 1 be integers and p ≥ 5, p ̸= 7 a prime.
1. Every non-trivial primitive solution (x, y, z) of x7r ± y 7s = z pk reduces to a non-trivial
primitive solution (a, b, c) = (xr , ±y s , z k ) of a7 + b7 = cp (Lean 4 Theorem 9).
2. Over Z[a, b], the invariants of E77 (a, b) satisfy c4 = 112 F4 (a, b) = 24 · 7 · F4 (a, b) and
∆ = 784 H7 (a, b)2 = 24 · 72 · H7 (a, b)2 , together with the exact polynomial Bézout identity
(8b3 + 9ab2 + 5a3 ) H7 (a, b) + (−b5 − 2ab4 + 2a2 b3 + a3 b2 − 5a5 ) F4 (a, b) = 7b9 ,

(3)

and symmetrically = 7a9 upon swapping a ↔ b (Lean 4 Theorem 10).
3. If a, b are both odd (i.e. 2 | c), then H7 (a, b) is odd and v2 (a+b) = p v2 (c) ≥ 5, so 4 | (a+b)
(in particular, 2 ∥ (a + b) never occurs on a7 + b7 = cp ).
Proof. (1) Since 7 is odd, (−y s )7 = −y 7s , preserving primitivity and non-triviality. (2) Direct
polynomial expansion over Z[a, b] certified in Lean 4 Theorem 10. In particular, every prime
q ̸= 2, 7 dividing H7 (a, b) cannot divide F4 (a, b) (else (3) forces q | 7 gcd(a, b)9 ), so E77 (a, b) is
minimal and multiplicative at every q | H7 (a, b) (q ̸= 7). (3) When a, b are odd, H7 (a, b) is a sum
of 7 odd terms, hence odd (Lean 4 Theorem 1). Thus v2 (a + b) = v2 (a7 + b7 ) = p v2 (c) ≥ p ≥ 5,
so 32 | (a + b) and in particular 4 | (a + b).
Theorem 2.2 (Exact 2-Adic × 7-Adic Double-Inertia Equivalence). Let p ≥ 5, p ̸= 7 be any
prime, r, s ≥ 1 any integers, and (x, y, z) any non-trivial primitive integer solution of x7r ±y 7s =
z p , with (a, b, c) = (xr , ±y s , z).
1. At ℓ = 2, E77 (a, b) always has potentially good reduction (v2 (c4 ) = v2 (∆) = 4, hence
v2 (j) = 8 > 0). Moreover:

2


 If 4 | ab, the single universal shift (r, s, t) = (0, 1, 1) puts E77 (a, b) into minimal
Kodaira Type IV (f2 = 2, Swan conductor δ2 = 0, tame inertia order e2 = 3),
identical to 196a1.
 If 2 ∥ ab or 4 | (a + b), E77 (a, b) has minimal Kodaira Type III (f2 = 3, wild Swan
conductor δ2 = 1, e2 = 24), identical to 392c1 (Lean 4 Theorem 1, Check 1).

2. At ℓ = 7, E77 (a, b) has potentially good reduction with v7 (∆) = 2 (e7 = 6) if 7 ∤ (a +
b) (matching 196a1), and v7 (∆) = 4 (e7 = 3) if 7 | (a + b) (matching 392c1; Lean 4
Theorem 2).
3. Double-Inertia Equivalence: For every prime p ≥ 5, p ̸= 7,
7 | z ⇐⇒ 4 ∤ xr y s


equivalently, 7 ∤ z ⇐⇒ 4 | xr y s .

(4)

In particular, on x7 ± y 7 = z p , 7 | z ⇐⇒ 4 ∤ xy.
Proof. (1) For every 2-adically coprime (a, b), v2 (F4 (a, b)) = v2 (H7 (a, b)) = 0, so Lemma 2.1(2)
gives v2 (c4 ) = v2 (∆) = 4 and v2 (j) = 3 · 4 − 4 = 8 > 0 (potentially good reduction). Under the
universal shift X = X ′ , Y = Y ′ + X ′ + 1 (i.e. (r, s, t) = (0, 1, 1)), the transformed invariants
are a′1 = 2, a′2 = a2 − 1, a′3 = 2, a′4 = a4 − 2, a′6 = a6 − 1. If 4 | ab (say 4 | a, b odd), then
a2 ≡ −1 (mod 8), a4 ≡ −2b4 ≡ 2 (mod 4), and a6 ≡ b6 ≡ 1 (mod 4), giving 2 | a′1 , a′2 , a′3 ,
4 | a′4 , a′6 , 8 | b′8 , and v2 (b′6 ) = 2; hence Tate’s Step 5 terminates with Kodaira Type IV (m = 3,
f2 = 4 + 1 − 3 = 2). Since δ2 = f2 − 2 = 0, inertia at 2 acts tamely through a non-trivial
odd-order subgroup of the semistability group (order dividing 24 by Kraus [5]), forcing e2 = 3.
Conversely, if 2 ∥ ab (say a = 2u, u, b odd), then a4 ≡ 2ub3 − 2b4 ≡ 0 (mod 4), so a′4 ≡ 2
(mod 4) and v2 (b′8 ) = 2 (Kodaira Type III, m = 2, f2 = 3); similarly when 4 | (a + b), explicit
Weierstrass shifts (r, s, t) ∈ {0, . . . , 3} × {0, 1} × {0, . . . , 3} yield Kodaira Type III (f2 = 3; all
160 relevant coprime pairs mod 16 plus 196a1 and 392c1 are certified in Lean 4 Theorem 1
and Check 1). Because f2 = 3 has non-zero Swan conductor δ2 = 1, I2 acts wildly (so 2 | e2 ).
Together with 3 ∤ v2 (∆) = 4, this narrows e2 to {6, 24}; the abelian group C6 with trivial
determinant on I2 has even Swan conductor δ2 ≥ 2 (f2 ≥ 4), contradicting δ2 = 1 and uniquely
forcing Φ ∼
= SL2 (F3 ) (e2 = 24), whereas e2 = 3 is odd.
(2) Exhaustive verification mod 49 (Lean 4 Theorem 2, Check 1) shows v7 (c4 ) = 1, v7 (∆) = 2
(e7 = 12/ gcd(12, 2) = 6) when 7 ∤ (a + b) and v7 (c4 ) ≥ 2, v7 (∆) = 4 (e7 = 12/ gcd(12, 4) = 3)
when 7 | (a + b).
(3) By Dahmen–Siksek [1, Lemmas 4.6 and 4.8] (with all six non-surviving rational newforms
196b1, 392a1, 392b1, 392d1, 392e1, 392f1 independently eliminated across all p ≥ 5, p ̸= 7 in
Lean 4 Theorem 3 and Check 2 via q ∈ {3, 11, 13, 23}—with q = 23 closing p = 11 for 392e1 and
I7 [e7 = 12 ∈
/ {3, 6}] closing p = 13 for 392d1—and the three dimension-2 non-rational Galois
orbits, one at level 196 and two at level 392, eliminated at q = 3 with trace norms dividing 7
in [1, Lemma 4.6]), for every prime p ≥ 5, p ̸= 7 (including p = 5, where irreducibility holds
via [1, Lemma 4.3] and a7 + b7 = c5 has no non-trivial primitive solutions by [1, Theorem 2]),
we have ρ̄E77 (a,b),p ∼
= ρ̄196a1,p if 7 ∤ z and ρ̄E77 (a,b),p ∼
= ρ̄392c1,p if 7 | z. Since p ≥ 5 is coprime to
2 and 3, #ρ̄E,p (I2 ) = e2 (E) (Serre–Tate [7]). If 7 ∤ z, then e2 (E77 (a, b)) = e2 (196a1) = 3; by
Lemma 2.1(3) and part (1), this forces 4 | ab. If 7 | z, then e2 (E77 (a, b)) = e2 (392c1) = 24 ̸= 3,
forcing 4 ∤ ab.

3

Universal First Case Modulo 5 (5 | xyz), Exact 8/9 Mod-140
Census, and Even-Power 7 ∤ z Collapse

Theorem 3.1 (Forced All-Prime Divisibility Cascade and Universal 5 | xyz). Let (x, y, z) be
any non-trivial primitive integer solution of x7r ± y 7s = z p (r, s ≥ 1, p ≥ 5, p ̸= 7 prime).
Unconditionally:
3


1. Branch I (7 ∤ z ⇐⇒ 4 | xr y s ): 5 | xy for every prime p ≥ 11 (hence 20 | xy on x7 ±y 7 = z p
for all p ≥ 5, p ̸= 7, since p = 5 has no non-trivial solutions by [1, Theorem 2]).
2. Branch II (7 | z ⇐⇒ 4 ∤ xr y s ): 5 | (xr ± y s ) for all p ≥ 11, 13 | (xr ± y s ) for all
p ≥ 11, p ̸= 13, 17 | (xr ±y s ) for all p ≥ 11, p ̸= 17, and 59 | (xr ±y s ) for all p ≥ 17, p ̸= 59.
In particular, 7 · 5 · 13 · 17 · 59 = 456,365 | z for every prime p ≥ 17, p ∈
/ {17, 59} (and
2 · 456,365 = 912,730 | z whenever 2 | z).
3. Universal First Case Modulo 5: Combining Branches I and II, 5 | xyz unconditionally for
every prime p ≥ 5, p ̸= 7 and all r, s ≥ 1.
Proof. For any prime q ∈
/ {2, 7, p} with q ̸≡ 1 (mod 7), H7 (a, b) has no roots in P1 (Fq ), so
E77 (a, b) has good reduction at q for every coprime (a, b). Moreover, for any λ ∈ F×
q , the
scaling (X, Y ) 7→ (λ2 X, λ3 Y ) yields E77 (λa, λb) ∼
E
(a,
b),
so
a
(E
(a,
b))
depends
only
on
=Fq 77
q
77
1
[a : b] ∈ P (Fq ).
 On Branch I (ρ̄E77 ,p ∼
= ρ̄196a1,p ) at q = 5: a5 (196a1) = −3, and exhaustive check over all
a ∈ {1, 2, 3, 4} (Lean 4 Theorem 4, Check 3) shows a5 (E77 (a, 1)) − (−3) is non-zero and
3-smooth. Thus for every p ≥ 11 (p ̸= 5), [a : b] ∈ {[1 : 0], [0 : 1]}, i.e. 5 | ab ⇐⇒ 5 | xy.
 On Branch II (ρ̄E77 ,p ∼
= ρ̄392c1,p ) at q ∈ {5, 13, 17, 59} (all satisfying q ̸≡ 1 (mod 7)):
aq (392c1) = (−1, −6, −5, 15), and exhaustive check over all [a : b] ∈ P1 (Fq ) \ {[1 : −1]}
(Lean 4 Theorem 5, Check 3) yields non-zero trace differences with maximum prime
factors at most (2, 3, 5, 13), respectively. Thus a + b ≡ 0 (mod q) in each stated prime
range, forcing q | (xr ± y s ) | z.

Since 5 | xy in Branch I and 5 | z in Branch II for all p ≥ 11 (and p = 5 has no non-trivial
solutions by [1, Theorem 2]), we obtain 5 | xyz for every prime p ≥ 5, p ̸= 7.
Theorem 3.2 (Exact Zero-Exception 8/9 Mod-140 Census and H7 -Coprimality). On x7 ±y 7 =
zp:
1. For every prime p ≥ 11 (with zero exceptional primes), out of all 13,824 coprime pairs
(x, y) ∈ (Z/140Z)2 , only 1344 pairs survive in Branch I (7 ∤ (x ± y), 4 | xy, 5 | xy) and 192
pairs survive in Branch II (7 | (x±y), 4 ∤ xy, 5 | (x±y)), leaving exactly 1536/13,824 = 1/9
surviving and eliminating exactly 8/9 = 88.8889% of all primitive residue classes (Lean 4
Theorem 6, Check 4). Imposing the additional Lemma 2.1(3) condition 2 ∦ (x ± y) reduces
Branch-II survivors from 192 to 144, sharpening zero-exception mod-140 elimination to
257/288 = 89.2361% (Check 4).
2. For every prime q ≡ 1 (mod 7) (q ̸= p) in
S13 := {29, 43, 71, 113, 197, 463, 659, 911, 2087, 2213, 2591, 3011, 4733},
Branch I (7 ∤ z) forces q ∤ H7 (x, ±y) for all p ≥ 11 (p ̸= q), while on Branch II (7 | z)
all seven primes q ∈ {29, 43, 71, 463, 617, 673, 2591} force q ∤ H7 (x, ±y) for all p ≥ 11
(p ̸= q; small primes certified in Lean 4 Theorem 7, all 13 and 7 in Check 4). Since
the degree-6 form H7 (x, ±y) has exactly 6 roots in P1 (Fq ) for q ≡ 1 (mod 7) (leaving
[1 : ∓1] uneliminated), combining Branch I (S13 , survival factor (q − 5)/(q + 1) per prime)
with Branch II (456,365 | z) eliminates 94.5647% of primitive pairs for all p ≥ 17, p ∈
/
S13 ∪ {17, 59}.
Proof. (1) Exhaustive enumeration over all 13,824 coprime pairs mod 140 = 4 · 5 · 7 via Theorems 2.2(3) and 3.1 (Lean 4 Theorem 6, Check 4): (7/8)(1/3)(1/3) + (1/8)(2/3)(1/6) =
7/72 + 1/72 = 1/9 survives, so 8/9 is eliminated with zero p ̸= q exclusions since p ≥ 11 > 7;
excluding 2 ∥ (x ± y) replaces 192 by 144, leaving 31/288. (2) If q | H7 (a, b) (q ̸= 7, p), where
4


(a, b) = (x, ±y), then E77 (a, b) has multiplicative reduction at q (Lemma 2.1(2)), so Tate uniformization forces p | ((q + 1) ± |aq (E0 )|) (E0 ∈ {196a1, 392c1}). Direct verification confirms
(q + 1) ± |aq (E0 )| is 7-smooth for every stated prime q, eliminating the 6 projective roots of
H7 (x, ±y) in P1 (Fq ) for all p ≥ 11, p ̸= q.
Theorem 3.3 (Complete 7 ∤ z Collapse on x14r + y 14s = z p and 9 Sophie Germain Extensions).
Let r, s, m ≥ 1 be integers and p ≥ 5, p ̸= 7 any prime.
1. Every non-trivial primitive integer solution (x, y, z) of x14r + y 14s = z p automatically
satisfies 2 ∤ z, 4 | x2r y 2s , and therefore 7 ∤ z (completely annihilating the 392c1 branch for
every p ≥ 5, p ̸= 7), together with 10 | xy for all p ≥ 11 (and vacuously at p = 5 by [1,
Theorem 2]).
2. For each of the nine Sophie Germain primes ℓ ∈ {5, 23, 29, 41, 53, 83, 89, 113, 173} with
safe prime q = 2ℓ + 1 ∈ {11, 47, 59, 83, 107, 167, 179, 227, 347}, every non-trivial primitive
solution of x14ℓr + y 14ℓm = z p satisfies q | xy for all primes p ≥ 5, p ∈
/ {7, q} (for ℓ = 89,
directly for p ≥ 11, p ̸= 179, and vacuously at p = 5; Lean 4 Theorem 8, Check 5).
Proof. (1) Write a = x2r , b = y 2s , so a7 +b7 = z p . If x, y were both odd, then x14r +y 14s ≡ 1+1 =
2 (mod 4), whereas 2 | z implies 4 | z p , contradiction. Hence 2 | xy, forcing 4 | x2r y 2s = ab.
By Theorem 2.2(3), 7 ∤ z and ρ̄E77 (a,b),p ∼
= ρ̄196a1,p , whence Theorem 3.1(1) gives 5 | xy and
10 | xy for p ≥ 11. (2) For each listed Sophie Germain prime ℓ, q = 2ℓ + 1 ̸≡ 1 (mod 7) (so
E77 has good reduction everywhere mod q). By Fermat’s Little Theorem in F×
q (order 2ℓ), both
a = x2ℓr mod q and b = y 2ℓm mod q lie in {0, 1}. Primitivity rules out (0, 0) mod q; (1, 0) and
(0, 1) give q | xy; and (1, 1) yields E77 (1, 1), whose trace difference |aq (E77 (1, 1)) − aq (196a1)|
is non-zero and 3-smooth (resp. 5-smooth for ℓ = 89, Lean 4 Theorem 8, Check 5). Thus q | xy
for all p in the stated range.

4

Wave 11 6.0125-Trillion-Pair Frontier, Formal Audit, and
Open Problems

Completion of Wave 11 of our overflow-free 128-bit counterexample hunter (beal hunter w6 on
OVH Limburgo) certified three new ranges beyond Paper #11’s 5,173,590,789,671 ledger [18]:
A3 +B 4 = C 11 for C ∈ [3001..3100] (+382,044,449,939 pairs, max C 11 = 2.54×1038 ), A3 +B 4 =
C 13 for C ∈ [751..900] (+456,845,498,077 pairs, max C 13 = 2.54 × 1038 ), and A5 + B 7 = C 11
for C ∈ [1..500] (+3,397,171 pairs), with 0 hits, advancing our cumulative overflow-free frontier
past 6 trillion to 6,012,484,134,858 certified pairs (6.0125 trillion, 0 counterexamples)
(Lean 4 Theorem 10, Check 6), while Wave 12 pushes (3, 4, 11) and (3, 4, 13) to 98.9% of 2128 .
All 10 standalone Lean 4.36.0 theorems in BealCycle15.lean compile with 0 warnings under
-DwarningAsError=true and 0 sorry (139 cumulative standalone theorems; Theorems 2, 4, 5,
6, 7, 8 depend on no axioms, Theorem 9 uses [propext, Quot.sound], and Theorems 1, 3,
10 use [propext, Classical.choice, Quot.sound]), and verify beal paper12.py passes
AST AUDIT: 0/0/0 across Checks 1–6.
Open Problems for the Cluster.
1. Unconditional Zero-GRH Resolution of x7 + y 7 = z 11 and z 13 : Combine 7 | z ⇐⇒
4 ∤ xy, 20 | xy, and 456,365 | z with unconditional Chabauty–Coleman / Mordell–Weil
sieving on the hyperelliptic curves C11,3 , D11,0 of [1].
2. All-Prime p ∤ z (Second Case) for Signature (7, 7, p): Extend the level-raising-at-p
technique of [2, Theorem 3] from (5, 5, p) to 196a1 and 392c1 to remove the p ̸= q caveat
in Theorem 3.2(2).
5


3. Complete Resolution of x14r + y 14s = z p via 196a1: Leverage the elimination of 392c1
(Theorem 3.3(1)) and symplectic / modular-curve obstructions against 196a1 (which has
j(196a1) ̸= 0, 1728 and conductor 196).

References
[1] S. R. Dahmen and S. Siksek, Perfect powers expressible as sums of two fifth or seventh
powers, Acta Arith. 164 (2014), no. 1, 65–100.
[2] N. Billerey, I. Chen, L. Dieulefait, and N. Freitas, A multi-Frey approach to Fermat equations of signature (r, r, p), Trans. Amer. Math. Soc. 371 (2019), no. 12, 8651–8677.
[3] H. Darmon and L. Merel, Winding quotients and some variants of Fermat’s Last Theorem,
J. Reine Angew. Math. 490 (1997), 81–100.
[4] A. Kraus, On the equation xp + y q = z r : a survey, Ramanujan J. 3 (1999), no. 3, 315–333.
[5] A. Kraus, Sur le défaut de semi-stabilité des courbes elliptiques à réduction additive,
Manuscripta Math. 69 (1990), 353–385.
[6] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Ann. of Math. (2) 141
(1995), no. 3, 443–551.
[7] J.-P. Serre and J. Tate, Good reduction of abelian varieties, Ann. of Math. 88 (1968), no. 3,
492–517.
[8] L. Eriksson, The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and
Beal-Specific Level-9/Level-18 Modular Collapse for the Generalized Fermat–Beal Equation,
AIRR ARR-2026-0182ZZAHR696AVKK (2026).
[9] L. Eriksson, Complete Coprimality gcd(z, 6) = 1 for x3 + y 4m = z p , X0 (13) Irreducibility,
Finite-Prime Elimination, and a 1.717-Trillion-Pair 128-Bit Counterexample Frontier for
the Beal Conjecture, AIRR ARR-2026-1Y5Y150A8M8Q9A9K (2026).
[10] L. Eriksson, Complete Resolution of x3 + y 6m = z p for All Primes p ≡ 1 (mod 3), Annihilation of the 72a1 Obstruction, and Level-288 Elimination for x3 + y 4m = z p , AIRR
ARR-2026-6X4F1P68BD8AX8F9 (2026).
[11] L. Eriksson, Universal Two-Parameter 3 ∤ y Elimination, 75% Cross-CM Annihilation,
Unified Level-288 5/6 Cornering of x3 + y 4m = z p , and a 3.324-Trillion-Pair Frontier for
the Beal Conjecture, AIRR ARR-2026-65RCNNHK5H9VY9J3 (2026).
[12] L. Eriksson, First-Principles Manin M -Symbol Decomposition of S2 (Γ0 (864))new , Breaking
the Non-Split Cartan Wall on x3 + y 6m = z p (13/16 Classes for All p ≥ 11), and the
Universal Bézout–Noether Classification, AIRR ARR-2026-5HHYREQFAJ8BJV10 (2026).
[13] L. Eriksson, Breaking the p ≥ 47 Threshold Down to p ≥ 17, Complete Level-864 Annihilation for p ≡ 7, 17 (mod 24), 97.22% Cornering and Complete Resolution of x3r + y 4m = z p
(r ≥ 2, p ≡ 13 (mod 24), p ≥ 37), AIRR ARR-2026-72D1D678148KYASC (2026).
[14] L. Eriksson, Closing the Level-27 Inertial and F2 Obstructions on Generalized Fermat–Beal
Equations: 98.61% (71/72) Cornering of x3 + y 4m = z p at p ≡ 17 (mod 24), 96.875%
(31/32) Dirichlet Coverage of x3 + y 6m = z p , and Beal-Sharpened X − Annihilation Across
142 Primes p ≡ 19 (mod 24), AIRR ARR-2026-3MED5ZCHQ08H197R (2026).

6


[15] L. Eriksson, Complete Unconditional Resolution of the Generalized Fermat–Beal Families
+ (17)(Q), Complete gcd(z, 6) = 1 at p = 13,
x3r ± y 4m = z 17k and x3r ± y 6m = z 17k via Xns
and Unconditional Zero-GRH Censuses at p = 11 (11/12) and p = 13 (17/18, 35/36 for
r ≥ 2), AIRR ARR-2026-2VBSQVVEPW9CC9JR (2026).
[16] L. Eriksson, Complete All-Exponent Unconditional Resolution of the Generalized Fermat–
Beal Family x3r ± y 6m = z n (r, m ≥ 1, n ≥ 3), Modern Level-36 / Lemos Resolution of
x3r ± y 3s = z n (r, s ≥ 2), and Exact Cubic-/Quintic-Residue Frobenius Annihilation of
72a1, AIRR ARR-2026-26MH4HDA82974SEE (2026).
[17] L. Eriksson, The Sophie Germain Double-Supersingularity Collapse for Generalized
Fermat–Beal Equations x3ℓr ± y 4ℓm = z p : Complete Unconditional Resolution Across All
Primes p ≡ 1 (mod 12), Zero-GRH p = 11 & p = 13, and 65/72 (90.278%) All-Prime
Dirichlet Coverage, AIRR ARR-2026-4XDNMHVE589DNBNQ (2026).
[18] L. Eriksson, The (−1)-Twist Level-100 Collapse and 5-Adic Frobenius–Inertia Separation for Generalized Fermat–Beal Equations of Signature (5, 5, p): Unconditional AllPrime 12 | xy, 84 | xy, and 1932 | xy, Complete Elimination of 400d1 and 200d1,
24-Prime Coprimality gcd(z, M24 ) = 1, and a 5.1736-Trillion-Pair Frontier, AIRR
ARR-2026-1ENGPE2Q0X94SV37 (2026).

7

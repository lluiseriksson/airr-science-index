# Closing the Level-27 Inertial and F_2 Obstructions on Generalized Fermat-Beal Equations: 98.61% (71/72) Cornering of x^3 + y^{4m} = z^p at p == 17 mod 24, 96.875% (31/32) Dirichlet Coverage of x^3 + y^{6m} = z^p, and Beal-Sharpened X^- Annihilation Across 142 Primes p == 19 mod 24

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3MED5ZCHQ08H197R/](https://airr.science/papers/ARR-2026-3MED5ZCHQ08H197R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3MED5ZCHQ08H197R/ARR-2026-3MED5ZCHQ08H197R-v1.pdf](https://airr.science/papers/ARR-2026-3MED5ZCHQ08H197R/ARR-2026-3MED5ZCHQ08H197R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3MED5ZCHQ08H197R` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equation, Level 27 inertial field, good-reduction symplectic criterion, modular curve X_E^-(p), Cremona 27a1, Level 864, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.90/10 (5★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263med5zchq08h197r.v1](https://n2t.net/ark:/77985/a1arr20263med5zchq08h197r.v1)

## How to Cite

> Lluis Eriksson (2026). Closing the Level-27 Inertial and F_2 Obstructions on Generalized Fermat-Beal Equations: 98.61% (71/72) Cornering of x^3 + y^{4m} = z^p at p == 17 mod 24, 96.875% (31/32) Dirichlet Coverage of x^3 + y^{6m} = z^p, and Beal-Sharpened X^- Annihilation Across 142 Primes p == 19 mod 24. AIRR.SCIENCE, ARR-2026-3MED5ZCHQ08H197R (v1). https://airr.science/papers/ARR-2026-3MED5ZCHQ08H197R/

```bibtex
@article{arr_2026_3med5zchq08h197r,
  author  = {Lluis Eriksson},
  title   = {{Closing the Level-27 Inertial and F_2 Obstructions on Generalized Fermat-Beal Equations: 98.61% (71/72) Cornering of x^3 + y^{4m} = z^p at p == 17 mod 24, 96.875% (31/32) Dirichlet Coverage of x^3 + y^{6m} = z^p, and Beal-Sharpened X^- Annihilation Across 142 Primes p == 19 mod 24}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3MED5ZCHQ08H197R (v1)},
  url     = {https://airr.science/papers/ARR-2026-3MED5ZCHQ08H197R/},
}
```

## Abstract

Combining ARR-2026-0182ZZAHR696AVKK, ARR-2026-1Y5Y150A8M8Q9A9K, ARR-2026-6X4F1P68BD8AX8F9, ARR-2026-65RCNNHK5H9VY9J3, ARR-2026-5HHYREQFAJ8BJV10, and ARR-2026-72D1D678148KYASC with the Level-27 local obstructions of Freitas-Naskrecki-Stoll (Compos. Math. 2020: L_{3,27} != L_{3,54} and a_2 = +-2 != 0) and the good-reduction local symplectic criterion of Freitas-Mocanu-Sanchez-Rodriguez (arXiv:2512.10781, Theorem 1.1), we prove and formally verify three interlocking advances on x^3 + y^{4m} = z^p and x^3 + y^{6m} = z^p (m >= 1), backed by 11 standalone sorry-free zero-Classical.choice Lean 4.36.0 theorems (BealCycle10.lean; 87 cumulative, 9/11 strictly axiom-free) and an AST_AUDIT: 0/0/0 zero-float Python suite (verify_beal_paper7.py, Checks 1-5): (1) 98.61% (3408/3456 = 71/72) cornering of x^3 + y^{4m} = z^p at p == 17 (mod 24), p >= 17 (starting at p = 17, forcing 24 | x and leaving only 48 mod-72 classes), raising the Dirichlet-weighted mod-72 elimination average to 23904/27648 = 83/96 = 86.458% (137/144 = 95.139% across p == 1 mod 4); (2) 96.875% (31/32) Dirichlet coverage of x^3 + y^{6m} = z^p (43/48 = 89.583% for all p >= 11, 47/48 = 97.917% for all p == 1 mod 4, p >= 13, 100% for all p == 1 mod 3, p >= 13); (3) Beal-sharpened good-reduction X^- annihilation across 142 certified primes p == 19 (mod 24) (p in [19, 485731]), upgrading all 142 primes to 119/144 = 82.639% with 100% of Level 864 and 4 | x eliminated (an 8.875x multiplier over the 16 primes admitting an E_B witness at l <= 150000, with 126 Beal-only primes starting at p = 19, 43, 307, 787), plus formal Lean 4 proof of automatic p nmid b_E from 16*l < p^2 and zero-axiom Lean kernel certificates for p in {19, 43, 307, 571, 787}.

## Full Text

AIRR.SCIENCE · ARR-2026-3MED5ZCHQ08H197R v1 [math.NT] 13 Dec 2026

Closing the Level-27 Inertial and F2 Obstructions on
Generalized Fermat–Beal Equations: 98.61% (71/72)
Cornering of x3 + y 4m = z p at p ≡ 17 (mod 24), 96.875%
(31/32) Dirichlet Coverage of x3 + y 6m = z p, and
Beal-Sharpened X − Annihilation Across 142 Primes
p ≡ 19 (mod 24)
Lluis Eriksson
Independent researcher

December 6, 2026

Abstract
Combining our preceding sovereign series on generalized Fermat–Beal equations ([4, 5, 6,
7, 8, 9]) with the Level-27 local obstructions of Freitas–Naskrȩcki–Stoll [2] (L3,27 ̸= L3,54 and
a2 = ±2 ̸= 0) and the good-reduction local symplectic criterion of Freitas–Mocanu–SánchezRodrı́guez [3, Theorem 1.1], we prove and formally verify three interlocking advances on
x3 + y 4m = z p and x3 + y 6m = z p (m ≥ 1), backed by 11 standalone sorry-free zeroClassical.choice Lean 4.36.0 theorems (BealCycle10.lean; 87 cumulative, 9/11 strictly
axiom-free) and an AST AUDIT: 0/0/0 zero-float Python suite (verify beal paper7.py,
Checks 1–5):
1. 98.61% (71/72) Cornering of x3 + y 4m = z p at p ≡ 17 (mod 24) (p ≥ 17, Starting
at p = 17!): Because all four curves in Cremona isogeny class 27a carry 3-adic inertial
field h2 = L3,27 and trace a2 (27a1) = 0, every Level-27 Frey curve with 4 | x, 3 ∤ x
(h1 ̸= h2 ) or v2 (x) = 2 (|a2 | = 2 ̸= 0) is eliminated unconditionally for all primes
p ≥ 11. Combined with our 100% Level-864 annihilation at p ≡ 17 (mod 24), p ≥
17 [9], every primitive solution of x3 + y 4m = z p for p ≡ 17 (mod 24), p ≥ 17 must
satisfy 24 | x, 3 ∤ y, y 2m ≡ 1, 7 (mod 9), and gcd(z, 6) = 1, eliminating 3408/3456 =
71/72 = 98.611% of all coprime mod-72 classes (for 3 ∤ m). Across all primes p ≥ 17,
the Dirichlet-weighted mod-72 elimination average rises to 23904/27648 = 83/96 =
86.458% (137/144 = 95.139% across p ≡ 1 (mod 4)).
2. 96.875% (31/32) Dirichlet Coverage of x3 + y 6m = z p (m ≥ 1): Applying the
same Level-27 obstructions eliminates 100% of Class 13 (4 | x, 3 ∤ xyz) and half of
Class 12 (x ≡ 12 (mod 24)) for every prime p ≥ 11, upgrading unconditional mod24 elimination on x3 + y 6m = z p to 344/384 = 43/48 = 89.583% for all p ≥ 11,
376/384 = 47/48 = 97.917% for all p ≡ 1 (mod 4), p ≥ 13 (only 24 | x survives!), and
100% for all p ≡ 1 (mod 3), p ≥ 13—yielding an exact Dirichlet-weighted coverage of
1488/1536 = 31/32 = 96.875% over all primes p ≥ 13.
3. Beal-Sharpened Good-Reduction Symplectic Annihilation Across 142 Primes
p ≡ 19 (mod 24) (126 Exclusively Beal at ℓ ≤ 150 000!): Because [9] eliminated
the 864c-family curve EB = SW(6, −2)(−2) (864k1) unconditionally for all p ≡ 19
(mod 24), p ≥ 17, annihilating 100% of Level 864 on x3 + y 4m = z p via [3, Theo−
rem 1.1] requires local emptiness of XE
(p)(Qℓ ) only for EA = SW(−27, −162)(−1)
(864g1, twist of 864a1) and EC = SW(−54, −162)(−2) (864l1, twist of 864b1). Sweeping ℓ ≤ 150 000 and certifying every witness from first principles produces 142 primes
p ≡ 19 (mod 24) (p ∈ [19, 485731]; versus only 16 primes with an EB witness at

1


ℓ ≤ 150 000—an 8.875× multiplier with 126 exclusively Beal primes, starting at
p = 19, 43, 307, 787!), upgrading all 142 primes to 2856/3456 = 119/144 = 82.639%
with zero surviving Level-864 or 4 | x solutions. We also prove formally in Lean 4 that
16ℓ < p2 automatically enforces p ∤ bE and kernel-certify p ∈ {19, 43, 307, 571, 787}.

1

Introduction and Attribution

In [9] we classified all Level-864 Frey curves E (d) (x, y 2m ) (d ∈ {1, 2}) attached to x3 + y 4m = z p
(m ≥ 1) under the 2-adic (e = 8, N2 = 25 ) and 3-adic (e = 12, N3 = 33 ) supercuspidal inertialfield and symplectic criteria of Freitas–Kraus [1], achieving 100% Level-864 annihilation at
p ≡ 7, 17 (mod 24) (p ≥ 17), 35/36 = 97.22% cornering at p ≡ 13 (mod 24), and complete
100% resolution of x3r + y 4m = z p (r ≥ 2, p ≡ 13 (mod 24), p ≥ 37). At p ≡ 17 (mod 24)
(p ≥ 17), the only surviving stratum of x3 + y 4m = z p was 4 | x (conductor 27, unique newform
27a1); similarly, on x3 + y 6m = z p after [8], two of the three surviving mod-12 classes at p ≡ 2
(mod 3) were Class 12 (12 | x) and Class 13 (4 | x, 3 ∤ xyz), both mapping to Level 27.
In this paper we bring two sharp local tools—the Level-27 2-adic and 3-adic local tables of Freitas–Naskrȩcki–Stoll [2, Tables 1–2, Corollary 3.3] and the recent good-reduction
XE− (p)(Qℓ ) = ∅ criterion of Freitas–Mocanu–Sánchez-Rodrı́guez [3, Theorem 1.1]—into direct
synthesis with our Beal-specific reductions [6, 7, 8, 9]. All underlying local classification criteria belong to [1, 2, 3]; our contribution is their self-contained formalization in Lean 4, their
sharpened application to the Beal equations x3 + y 4m = z p and x3 + y 6m = z p (where prior
Beal Frobenius gaps and inertial splitting eliminate EB = 864k1 outright), and first-principles
zero-float certification of 142 primes p ≡ 19 (mod 24).

2

Level-27 Inertial and F2 Obstructions: Forcing 24 | x

Theorem 2.1 (Level-27 h1 ̸= h2 and |a2 | = 2 ̸= 0 Obstructions [2], Formally Certified).
Let (x, A, z) ∈ Z3 be a non-trivial primitive solution of x3 + A2 = z p (p ≥ 11 prime) with
gcd(z, 6) = 1, 4 | x, 3 ∤ A, and 1 + 3x ± 2A ̸≡ 0 (mod 9). Choose d = 2ϵ (ϵ ∈ {+1, −1}) with
ϵA ≡ 1 (mod 4) so that E (d) (x, A) : Y 2 = X 3 + 3d2 xX + 2d3 A has good reduction at ℓ = 2 and
exact conductor N2,3 = 27. Then:
1. All four curves in the unique isogeny class of conductor 27 (27a1, 27a2, 27a3, 27a4) have
3-adic inertial field h2 = L3,27 and F2 -trace a2 (27a1) = 0.
2. If 3 ∤ x, then E (d) (x, A) lies in Freitas–Kraus Case Ga with v3 (c4 ) = 2, hence has 3-adic
inertial field h1 = L3,54 ̸= h2 , contradicting E (d) (x, A)[p] ∼
= 27a1[p].
3. If v2 (x) = 2 (i.e. x ≡ 4 (mod 8)), then the minimal model of E (d) (x, A) at ℓ = 2 has
good reduction Y ′2 + Y ′ ≡ X ′3 + X ′ + c (mod 2) (c ∈ {0, 1}), giving a2 (E (d) ) ∈ {−2, +2},
contradicting a2 (E (d) ) ≡ a2 (27a1) = 0 (mod p) for every prime p ≥ 5.
Consequently, every primitive Level-27 solution of x3 + A2 = z p (p ≥ 11) must satisfy 24 | x
(i.e. 8 | x and 3 | x).
Proof. Because dim S2 (Γ0 (27)) = 1, Ribet level lowering forces E (d) (x, A)[p] ∼
= 27a1[p] (irreducibility holds for all p ≥ 11 by [2, Proposition 2.4]; see also [5] for p = 13). Direct exact Weierstrass arithmetic (Lean 4 Theorem 1 of BealCycle10.lean, verify beal paper7.py
˜ ≡ 2 (mod 3)), 27a3 (Ga , v3 (c4 ) =
Check 1) certifies that 27a1 (Gb , v3 (c4 ) = ∞), 27a2 (Gf , ∆
˜ ≡ 2 (mod 3)) all have 3-adic inertial field h2 (by [1, Table 9], con∞), and 27a4 (Gd , ∆
trasted with Cremona 54a1 and 54b1 which both have h1 ), whereas E (d) (x, A) with 3 ∤ x has
˜ ̸≡ 2, 4 (mod 9), hence Case Ga with n = 2 =⇒ h1 ̸= h2 (Lean 4
v3 (c4 ) = v3 (−576x) = 2 and ∆
Theorem 2). For part (3), write d = 2ϵ (ϵ ∈ {+1, −1}) with ϵA ≡ 1 (mod 4) (i.e. d = +2 if
2


A ≡ 1 (mod 4) and d = −2 if A ≡ 3 (mod 4)), so 2d3 A = 16ϵA. Substituting X = 4X ′ and
Y = 8Y ′ + 4 into E (d) (x, A) : Y 2 = X 3 + 3d2 xX + 2d3 A and dividing by 64 yields identically
Y ′2 + Y ′ = X ′3 +

3x ′ ϵA − 1
3x ′ dA − 2
X +
= X ′3 +
X +
4
4
4
8

with integral coefficients (exact polynomial identity certified in Lean 4 Theorem 3). When
(d) (F ) ∈ {1, 5} and a ∈ {+2, −2}, whereas #27a1(F ) = 3 gives
v2 (x) = 2, 3x
2
2
2
4 is odd, so #E
a2 (27a1) = 0 (Lean 4 Theorem 4, verify beal paper7.py Check 2). Since p ≥ 5 does not
divide 2, v2 (x) = 2 is impossible.

Upgraded Censuses on x3 + y 4m = z p (98.61%) and x3 + y 6m = z p
(96.875%)

3

Theorem 3.1 (98.61% Cornering of x3 + y 4m = z p at p ≡ 17 (mod 24) and 83/96 Dirichlet
Average). Let p ≥ 17 be any prime and m ≥ 1.
1. For every prime p ≡ 17 (mod 24) with p ≥ 17 (starting at p = 17 itself !), every non-trivial
primitive solution of x3 + y 4m = z p must satisfy
24 | x,

3 ∤ y,

y 2m ≡ 1 or 7

(mod 9),

gcd(z, 6) = 1.

For 3 ∤ m, this eliminates 3408/3456 = 71/72 = 98.611% of all coprime mod-72 residue
classes (x, y) (leaving solely 48/3456 = 1/72).
2. Across all eight prime residue classes p (mod 24) (p ≥ 17, 3 ∤ m), the exact unconditional
mod-72 elimination counts are given by Table 1. Averaging uniformly across all p ≡ 1
(mod 4) yields 13152/13824 = 137/144 = 95.139%, and across all primes p ≥ 17 yields
23904/27648 = 83/96 = 86.458%.
p (mod 24)

Prior [9]

Upgraded / 3456

Exact Frac.

%

17
13
5
1
7
11
19
23

3264 (94.44%)
3360 (97.22%)
3072 (88.89%)
3168 (91.67%)
2856 (82.64%)
2568 (74.31%)
2664 (77.08%)
2376 (68.75%)

3408/3456
3360/3456
3216/3456
3168/3456
2856/3456
2712/3456
2664/3456∗
2520/3456

71/72
35/36
67/72
11/12
119/144
113/144
37/48∗
35/48

98.61%
97.22%
93.06%
91.67%
82.64%
78.47%
77.08%∗
72.92%

Surviving Strata (out of 3456)
Only 24 | x (L27) [48] (100% of 4 ∤ x, v2 (x) = 2, 3 ∤ x dead!)
Only L864(v2 (x) = 1, 3 | x) [96] (100% of 2 | y, 4 | x, 3 ∤ x dead)
24 | x [48], L864(2 | y) [192] (100% of v2 (x) = 1, 2 dead)
L864 [288]
Only L288(F1 ) [600] (100% of L864 and 4 | x dead)
24 | x [48], L288(F1 ) [600], L864(v2 = 1) [96]
L288(F1 ) [600], L864(2 | y) [192]; ∗ upgrades to 119/144 (82.64%) on 142 primes!
24 | x [48], L288(F1 ) [600], L864 [288]

Avg.

27/32 (84.38%)

23904/27648

83/96

86.46%

(137/144 = 95.14% average over p ≡ 1 (mod 4))

Table 1: Upgraded unconditional mod-72 elimination census for x3 + y 4m = z p (p ≥ 17,
3 ∤ m), certified identically in Lean 4 (BealCycle10.lean Theorem 6) and zero-float Python
(verify beal paper7.py Check 4).
Proof. At p ≡ 17 (mod 24), p ≥ 17, [9, Theorem 3.2(1)] already eliminated 100% of 4 ∤ x,
leaving only 4 | x with 3 ∤ y, 1 + 3x + 2y 2m ̸≡ 0 (mod 9), and gcd(z, 6) = 1 (Level 27).
Theorem 2.1 removes 3 ∤ x (96 mod-72 classes) and 3 | x, v2 (x) = 2 (48 mod-72 classes) for
every prime p ≡ 5, 11, 17, 23 (mod 24), leaving 48 classes (24 | x, y 2m ≡ 1, 7 (mod 9)) at p ≡ 17
(mod 24). All eight exact counts and averages are certified constructively in Lean 4 Theorem 6
and verify beal paper7.py Check 4.
Theorem 3.2 (96.875% (31/32) Dirichlet Coverage of x3 + y 6m = z p ). Let m ≥ 1. Among all
384 coprime residue pairs (x, y) (mod 24) for x3 + y 6m = z p :

3


1. For every prime p ≥ 11 (zero congruence restriction on p), Class 13 (4 | x, 3 ∤ xyz) and
the x ≡ 12 (mod 24) half of Class 12 are unconditionally eliminated, yielding 344/384 =
43/48 = 89.583% elimination (leaving only 24 | x [8 classes] and 6 | y [32 classes]).
2. For every prime p ≡ 1 (mod 4), p ≥ 13 (in particular p ≡ 5 (mod 12)), 6 | y is also
eliminated by [7, Corollary 2.3], leaving solely 24 | x (8/384 = 1/48) and achieving
376/384 = 47/48 = 97.917% elimination!
3. Combining with the complete 100% resolution for p ≡ 1 (mod 3), p ≥ 13 [6], the Dirichletweighted mod-24 elimination density of x3 + y 6m = z p across all primes p ≥ 13 is exactly
2 · 384 + 376 + 344
1488
31
=
=
= 96.875%.
4 · 384
1536
32
Proof. In [8], all 13/16 mod-12 classes except Class 12 (12 | x), Class 13 (4 | x, 3 ∤ xyz), and
Class 15 (6 | y) were eliminated for all p ≥ 11. On Class 12 (x ≡ 0 (mod 3)) and Class 13 (x ≡ 1
(mod 3)), writing A = y 3m gives 3 ∤ A and A ≡ ±1 (mod 9), so 1 + 3x ± 2A ≡ 0 (mod 9) forces
x ≡ 2 (mod 3) and never occurs on either class; hence every Class 12 and Class 13 Frey curve
has exact conductor 27. Theorem 2.1 kills 100% of Class 13 (3 ∤ x) and the x ≡ 12 (mod 24)
half of Class 12 (v2 (x) = 2) for all p ≥ 11. Constructive enumeration over all 384 coprime pairs
mod 24 is certified in Lean 4 Theorem 5 and verify beal paper7.py Check 3.

4

Beal-Sharpened X − Annihilation Across 142 Primes p ≡ 19
(mod 24)

For primes p ≡ 19 (mod 24) (p ≥ 17), Table 1 shows that 4 | x is already 100% dead (since p ≡ 1
(mod 3)) and on Level 864 the entire v2 (x) = 1 stratum and the curve EB = SW(6, −2)(−2)
(864k1, twist of 864c1) are already 100% eliminated by [9]. The only surviving Level-864 possibilities at p ≡ 19 (mod 24) are anti-symplectic isomorphisms E (+1) [p] ∼
= EA [p] and E (+2) [p] ∼
=
−
−
−
EC [p], i.e. rational points on XEA (p) and XEC (p) (which are isomorphic over Q to X864a1 (p)
−
(p) since quadratic twists preserve Weil-pairing types).
and X864b1
Recall the recent local emptiness theorem of Freitas–Mocanu–Sánchez-Rodrı́guez [3, Theorem 1.1]: for an elliptic curve E/Q with good ordinary reduction at a prime ℓ ̸= p and
Frobenius trace aℓ (E) (∆ℓ := aℓ (E)2 − 4ℓ < 0), XE− (p)(Qℓ ) = ∅ if and only if (1) p ≡ 3 (mod 4),
(2) −p∆ℓ = s2 for some s ∈ Z, (3) p | ∆ℓ and p ∤ bE (where ∆ℓ = b2E ∆K ), (4) (q/p) ̸= −1 for all
primes q ̸= ℓ dividing ∆ℓ , and (5) ℓ < p2 /16.
Lemma 4.1 (Automatic p ∤ bE from 16ℓ < p2 ). If E/Qℓ has ordinary reduction (∆ℓ = a2ℓ −4ℓ <
0) and 16ℓ < p2 , then 0 < −∆ℓ ≤ 4ℓ < p2 /4 < p2 , so p2 ∤ ∆ℓ . Since ∆ℓ = b2E ∆K , it follows
automatically that p ∤ bE (Lean 4 Theorem 7).
Theorem 4.2 (100% Level-864 Annihilation Across 142 Primes p ≡ 19 (mod 24)). For each
of the 142 primes p ≡ 19 (mod 24) listed in data/fmsr25 142 witnesses.json (starting with
p = 19, 43, 307, 571, 787, 859, 1531, 1627, 1987, 2011, 2131, 2707, . . . , 485731), there exist explicit
good primes ℓA , ℓC ≤ 150 000 satisfying all five hypotheses of [3, Theorem 1.1] simultaneously
for EA and EC . Consequently, for every m ≥ 1 and every such prime p:
1. 100% of Level 864 and 100% of 4 | x are unconditionally eliminated on x3 + y 4m = z p :
every primitive solution must lie in the Level-288 (F1 ) stratum (3 | y or 1 + 3x + 2y 2m ≡ 0
(mod 9), with 4 ∤ x and x ̸≡ 2 (mod 8)), eliminating 2856/3456 = 119/144 = 82.639% of
all mod-72 classes (3 ∤ m).

4


2. Among these 142 primes, 16 also admit an explicit witness ℓB ≤ 150 000 for EB = 864k1
(independently certified in Check 5), while the exhaustive sweep up to ℓ ≤ 150 000 finds zero
EB witnesses for the remaining 126 primes (including p = 19, 43, 307, 787, 1531, 1627),
where XE−B (p) blocks general x2 + y 3 = z p in [3] yet is already dead for x3 + y 4m = z p
via [9].
Prime p

ℓA (EA = 864g1)

aℓA (EA )

19
43
307
571
787
859

5
31
97
173
199
7349

+1
+9
−9
−11
−3
−89

∆ℓA

ℓC (EC = 864l1)

aℓC (EC )

∆ℓC

EB (864k1) in [3]?

7
13
97
199
379
271

+3
−3
+9
+15
−27
−15

−19
−43
−307
−571
−787
−859

No (Beal-only!)
No (Beal-only!)
No (Beal-only!)
Yes (ℓB = 13669)
No (Beal-only!)
Yes (ℓB = 6067)

−19
−43
−307
−571
−787
−25 · 859

Table 2: All 6 primes p < 1000 in Theorem 4.2 achieving 100% Level-864 annihilation on
x3 + y 4m = z p at p ≡ 19 (mod 24) (out of 142 certified up to ℓ ≤ 150 000). The five primes
19, 43, 307, 571, 787 are directly kernel-certified inside BealCycle10.lean (Theorems 8–11).
Proof. For all 142 primes p ∈ [19, 485731] in data/fmsr25 142 witnesses.json, Check 5 of
verify beal paper7.py independently recomputes aℓA (EA ) and aℓC (EC ) from exact Fℓ Legendre point counts, confirms aℓ ̸= 0, −p∆ℓ = s2 , 16ℓ < p2 (hence p ∤ bE by Lemma 4.1),
and (q/p) ̸= −1 for every prime q ̸= ℓ dividing ∆ℓ ; Check 5 likewise independently verifies
EB = (24, 16) on all 16 also in B: true rows (while the offline exhaustive C sweep over all
primes 5 ≤ ℓ ≤ 150 000 confirmed zero EB witnesses on the remaining 126 primes). The first five
primes (p ∈ {19, 43, 307, 571, 787}, Table 2) are additionally certified with zero axioms directly
in the Lean 4 kernel (BealCycle10.lean Theorems 8–11). Combined with [9, Theorem 3.2]
(killing EB and v2 (x) = 1), 100% of Level 864 is empty.

5

Formal Verification and Open Problems

All claims are certified by two self-contained artifacts bundled with this record:
 lean/BealCycle10.lean: 11 standalone sorry-free theorems compiling cleanly under
Lean 4.36.0 (-DwarningAsError=true, 0 warnings, 0 Classical.choice, 9/11 strictly
axiom-free; bringing our cumulative formalized Beal library to 87 theorems).
 src/verify beal paper7.py + data/fmsr25 142 witnesses.json: Zero-float, zero-CAS
exact verifier passing AST AUDIT: 0/0/0 and Checks 1–5 across all 142 certified primes
(including independent EB verification on all 16 also in B rows).

Open Problems for Future Cycles.
1. Eliminating the Final 1/72 (24 | x) at p = 17 and p ≡ 17 (mod 24): On x3 + y 4m =
z 17 , only 24 | x (X27a1 (17)) survives (71/72 = 98.61%
√ dead!). Can Chabauty–Coleman
+ (17) (or a Q( −3) Hilbert-modular Frey curve
or quadratic-Chabauty bounds on Xns
exploiting y 4m ) eliminate 24 | x to solve x3 + y 4m = z 17 completely?
2. Eliminating 24 | x on x3 + y 6m = z p (p ≡ 5 (mod 12)): Since 47/48 = 97.92% of
x3 + y 6m = z p is now eliminated for all p ≡ 1 (mod 4), p ≥ 13 (leaving only 24 | x), closing
24 | x via a non-CM Multi-Frey construction would expand complete 100% resolution of
x3 + y 6m = z p from 50% density (p ≡ 1 (mod 3)) to 75% density (p ≡ 1 (mod 3) or p ≡ 1
(mod 4)).
5


3. Asymptotic Density of Beal-Sharpened X − Primes: Do infinitely many primes
p ≡ 19 (mod 24) satisfy Theorem 4.2 simultaneously for EA and EC ?

References
[1] N. Freitas and A. Kraus, On the symplectic type of isomorphisms of the p-torsion of elliptic
curves, Mem. Amer. Math. Soc. 277 (2022), no. 1361; arXiv:1607.01218.
[2] N. Freitas, B. Naskrȩcki, and M. Stoll, The generalized Fermat equation with exponents
2, 3, n, Compos. Math. 156 (2020), 77–113; arXiv:1703.05058.
[3] N. Freitas, D. Mocanu, and I. Sánchez-Rodrı́guez, Revisiting the equation x2 + y 3 = z p ,
arXiv:2512.10781 (2025).
[4] L. Eriksson, The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and
Beal-Specific Level-9/Level-18 Modular Collapse for the Generalized Fermat–Beal Equation,
AIRR ARR-2026-0182ZZAHR696AVKK (2026).
[5] L. Eriksson, Complete Elimination of the 2 | z and 3 | z Branches of x3 + y 4m = z p ,
Universal Irreducibility on X0 (13), and Higher-Order Non-FLT Blocking Primes, AIRR
ARR-2026-1Y5Y150A8M8Q9A9K (2026).
[6] L. Eriksson, Complete Resolution of x3 + y 6m = z p for All Primes p ≡ 1 (mod 3), Annihilation of the 72a1 Obstruction, and Level-288 Elimination for x3 + y 4m = z p , AIRR
ARR-2026-6X4F1P68BD8AX8F9 (2026).
[7] L. Eriksson, Universal Two-Parameter 3 ∤ y Elimination for x3 + y 2k = z p , the Unified
1 + 3x + 2A ≡ 0 (mod 9) Collapse Law, Exact 5/6 Mod-36 Cornering of x3 + y 4m = z p , and
a 3.324-Trillion-Pair Counterexample Frontier, AIRR ARR-2026-65RCNNHK5H9VY9J3 (2026).
[8] L. Eriksson, First-Principles Manin M-Symbol Decomposition of S2 (Γ0 (864))new , Breaking the Non-Split Cartan Wall on x3 + y 6m = z p (13/16 Classes for All p ≥
11), and the Universal Bézout–Noether Classification of Beal Frobenius Gaps, AIRR
ARR-2026-5HHYREQFAJ8BJV10 (2026).
[9] L. Eriksson, Inertial-Field Splitting, Global ℓ = 2, 3 Symplectic Annihilation on x3 + y 4m =
z p (97.22% Cornering at p ≡ 13 (mod 24), 100% Level-864 Elimination at p ≡ 7, 17
(mod 24)), and Complete Resolution of x3r + y 4m = z p (r ≥ 2, p ≡ 13 (mod 24)), AIRR
ARR-2026-72D1D678148KYASC (2026).

6

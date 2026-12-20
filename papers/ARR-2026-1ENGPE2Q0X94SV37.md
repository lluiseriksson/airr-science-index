# The (-1)-Twist Level-100 Collapse and 5-Adic Frobenius-Inertia Separation for Generalized Fermat-Beal Equations of Signature (5, 5, p): Unconditional All-Prime 12 | xy, 84 | xy, and 1932 | xy, Complete Elimination of 400d1 and 200d1, 24-Prime Coprimality gcd(z, M_24) = 1, and a 5.1736-Trillion-Pair Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1ENGPE2Q0X94SV37/](https://airr.science/papers/ARR-2026-1ENGPE2Q0X94SV37/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1ENGPE2Q0X94SV37/ARR-2026-1ENGPE2Q0X94SV37-v1.pdf](https://airr.science/papers/ARR-2026-1ENGPE2Q0X94SV37/ARR-2026-1ENGPE2Q0X94SV37-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1ENGPE2Q0X94SV37` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equation, signature (5, 5, p), Darmon-Billerey Frey curve, quadratic twist conductor collapse, 5-adic Frobenius-inertia separation, Cremona 200b1, Cremona 400d1, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.50/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261engpe2q0x94sv37.v1](https://n2t.net/ark:/77985/a1arr20261engpe2q0x94sv37.v1)

## How to Cite

> Lluis Eriksson (2026). The (-1)-Twist Level-100 Collapse and 5-Adic Frobenius-Inertia Separation for Generalized Fermat-Beal Equations of Signature (5, 5, p): Unconditional All-Prime 12 | xy, 84 | xy, and 1932 | xy, Complete Elimination of 400d1 and 200d1, 24-Prime Coprimality gcd(z, M_24) = 1, and a 5.1736-Trillion-Pair Frontier. AIRR.SCIENCE, ARR-2026-1ENGPE2Q0X94SV37 (v1). https://airr.science/papers/ARR-2026-1ENGPE2Q0X94SV37/

```bibtex
@article{arr_2026_1engpe2q0x94sv37,
  author  = {Lluis Eriksson},
  title   = {{The (-1)-Twist Level-100 Collapse and 5-Adic Frobenius-Inertia Separation for Generalized Fermat-Beal Equations of Signature (5, 5, p): Unconditional All-Prime 12 | xy, 84 | xy, and 1932 | xy, Complete Elimination of 400d1 and 200d1, 24-Prime Coprimality gcd(z, M_24) = 1, and a 5.1736-Trillion-Pair Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1ENGPE2Q0X94SV37 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1ENGPE2Q0X94SV37/},
}
```

## Abstract

We uncover two elementary local Galois mechanisms resolving longstanding obstructions in the classical modular approach over Q to generalized Fermat-Beal equations x^{5r} +- y^{5s} = z^p (r, s >= 1, p >= 7 prime). In prior work by Billerey (2007), Dahmen-Siksek (2014), and BCDF (2019), Darmon's Frey curve W_{a,b}: y^2 = x^3 - 5(a^2+b^2)x^2 + 5*phi_5(a,b)x leaves two surviving newforms 200b1 and 400d1 for general p >= 7, and Dahmen-Siksek could eliminate 400d1 only for 7 <= p < 100. Backed by 11 standalone sorry-free Lean 4.36.0 theorems (BealCycle14.lean; 129 cumulative) and an AST_AUDIT 0/0/0 zero-float Python suite (verify_beal_paper11.py, Checks 1-6), we prove unconditionally (zero GRH, zero Hilbert modular forms): (1) Whenever v_2(ab) = 1 and 5 nmid (a+b), twisting W_{a,b} by -1 to W_{a,b}^{(-1)} collapses the 2-adic conductor 4x from f_2 = 4 to f_2 = 2 (Kodaira Type IV, e_2 = 3, v_2(c_4) >= 6, v_2(j) >= 14), lowering to M | 100 (only 20a1, 50a1, 50b1, 100a1, all killed by I_2/I_5 inertia for all p >= 7), proving 4 | x^r y^s (4 | xy on x^5 +- y^5 = z^p), eliminating 400d1 for ALL primes p >= 7, and cutting the v_2(ab) = 1 level of x^5 + y^5 = d z^p from 400d to 100d; (2) Across all 12 divisors M | 200, 8/10 newforms die by I_5 inertia, while 200d1 = 200b1^{(+5)} is eliminated for EVERY odd prime p >= 3 (p != 5) by 5-adic Frobenius-Inertia trace separation over K = Q_5(5^{1/4}) (Tr([-i] o Frob_5) = +4 vs Tr([+i] o Frob_5) = -4 on Y^2 = X^3 + X / F_5, diff = 8 = 2^3), leaving 200b1 uniquely self-contained over Q; (3) Exhaustive P^1(F_q) sweeps on 200b1 force 12 | xy (all p >= 7), 84 | xy (all p >= 11, and all p >= 7 via CDS2014), and 1932 | xy (all p >= 17, p != 23) on x^5 +- y^5 = z^p (plus 11 | xy on x^{25r}+-y^{25m}=z^p and 59 | xy on x^{145r}+-y^{145m}=z^p), alongside 24-prime coprimality gcd(z, M_24) = 1 for every p >= 7 (eliminating 94.41% of primitive pairs on x^5 +- y^5 = z^p, rising to 98.93% with 84 | xy), and Wave 10b advances our overflow-free 128-bit frontier past 5 trillion to 5,173,590,789,671 certified pairs (5.1736T, 0 hits).

## Full Text

AIRR.SCIENCE · ARR-2026-1ENGPE2Q0X94SV37 v1 [math.NT] 13 Dec 2026

The (−1)-Twist Level-100 Collapse and 5-Adic
Frobenius–Inertia Separation for Generalized
Fermat–Beal Equations of Signature (5, 5, p):
Unconditional All-Prime 12 | xy, 84 | xy, and 1932 | xy,
Complete Elimination of 400d1 and 200d1, 24-Prime
Coprimality gcd(z, M24) = 1, and a 5.1736-Trillion-Pair
Frontier
Lluis Eriksson
Independent researcher

December 6, 2026

Abstract
We uncover two elementary local Galois mechanisms that resolve longstanding obstructions in the classical modular approach over Q to generalized Fermat–Beal equations x5r ±
y 5s = z p (r, s ≥ 1, p ≥ 7 prime). In prior work by Billerey [1], Dahmen–Siksek [3],
and Billerey–Chen–Dieulefait–Freitas [4], Darmon’s Frey curve Wa,b : y 2 = x3 − 5(a2 +
b2 )x2 + 5ϕ5 (a, b)x leaves two surviving newforms 200b1 and 400d1 for general p ≥ 7, and
Dahmen–Siksek could eliminate 400d1 only for the finite set 7 ≤ p < 100 using Kraus’s
sieve and exponential sieving. We prove unconditionally (zero GRH, zero Hilbert modular forms, zero external CAS), backed by 11 standalone sorry-free Lean 4.36.0 theorems
(BealCycle14.lean; 129 cumulative across our sovereign series) and an AST AUDIT: 0/0/0
zero-float Python suite (verify beal paper11.py, Checks 1–6):
1. Universal (−1)-Twist Level-100 Collapse, All-Prime 4 | xy, and Elimination
(−1)
of 400d1: Whenever v2 (ab) = 1 and 5 ∤ (a + b), twisting Wa,b by −1 to Wa,b : y 2 =
3
2
2 2
x +5(a +b )x +5ϕ5 (a, b)x collapses the 2-adic conductor by a factor of 4 from f2 = 4
(Kodaira II, e2 = 6) to f2 = 2 (Kodaira Type IV, e2 = 3, v2 (c4 ) ≥ 6, v2 (j) ≥ 14)
via an explicit universal Weierstrass shift, lowering to M | 100 (only four newforms
20a1, 50a1, 50b1, 100a1, all killed by I2 /I5 inertia for every p ≥ 7). Consequently, every
non-trivial primitive solution of x5r ± y 5s = z p (p ≥ 7) satisfies 4 | xr y s (in particular
4 | xy on x5 ± y 5 = z p ) and 400d1 is eliminated for all primes p ≥ 7. For any odd
squarefree d with 5 ∤ d, the same twist cuts the v2 (ab) = 1 level of x5 + y 5 = dz p by
4× from 400d to 100d.
2. 5-Adic Frobenius–Inertia Separation Killing 200d1 for Every Odd Prime p ≥
3: Across all 12 divisors M | 200, 8 of the 10 newforms die by I5 inertia (e5 = 4), leaving
only 200b1 and its (+5)-twist 200d1 (which share identical I2 - and I5 -representations
and match Wa,b ’s traces at every good prime q < 150). Over K = Q5 (51/4 ), every
Wa,b (5 ∤ a + b) and 200d1 reduce to the identical curve Y 2 = X 3 + X/F5 , yet on the
canonical element τ = (σ, Frob5 ) ∈ Gal(K un /Q5 ) they act as [−i] ◦ Frob5 (trace +4)
versus [+i] ◦ Frob5 (trace −4), separating them by 8 = 23 for every odd prime p ≥ 3
(p ̸= 5) and giving a completely self-contained proof that ρ̄Wa,b ,p ∼
= ρ̄200b1,p uniquely
for all p ≥ 7.
3. Forced All-Prime Divisibility 12 | xy, 84 | xy, 1932 | xy, 24-Prime Coprimality,
& 5.1736T Frontier: Exhaustive P1 (Fq ) comparison against 200b1 forces 12 | xy for
all p ≥ 7, 84 | xy for all p ≥ 11 (and all p ≥ 7 via [3]), and 1932 | xy for all

1


p ≥ 17, p ̸= 23 on x5 ± y 5 = z p (plus 11 | xy on x25r ± y 25m = z p and 59 | xy on
x145r ± y 145m = z p ), alongside 24-prime coprimality gcd(z, M24 ) = 1 for every p ≥ 7
(eliminating 94.41% of primitive pairs on x5 ± y 5 = z p , rising to 98.93% with 84 | xy).
Completion of Wave 10b advances our overflow-free 128-bit counterexample frontier
past 5 trillion to 5,173,590,789,671 certified pairs (5.1736 trillion, 0 hits).

1

Introduction and the Historical Sign Blind Spot

While our sovereign Beal series [13, 14, 15, 16, 17, 18, 19, 20, 21, 22] systematically dismantled
generalized Fermat–Beal families of signatures (2, 3, p) and (3, 3, p) (including complete allexponent resolution of x3r ± y 6m = z n [21] and 25%-density resolution of x3ℓr ± y 4ℓm = z pk [22]),
the classical signature (5, 5, p),
x5r ± y 5s = z p

(gcd(x, y, z) = 1, xyz ̸= 0, r, s ≥ 1, p ≥ 7 prime),

(1)

remains open for almost all prime exponents p: Dahmen–Siksek [3] resolved p ∈ {7, 19} unconditionally (and p ∈ {11, 13} under GRH), while Billerey [1], Dahmen–Siksek [3], and Billerey–
Chen–Dieulefait–Freitas [4] established 2 ∤ z, 5 ∤ z, and p ∤ z for all primes p.
A remarkable historical blind spot persisted in the rational modular method for (1).
′
: y2 =
Kraus [5] originally wrote the Frey curve with a positive x2 -coefficient, Ea,b
3
2
2
2
4
3
2
2
3
4
x + 5(a + b )x + 5ϕ5 (a, b)x (where ϕ5 (a, b) := a − a b + a b − ab + b ). Subsequent
treatments [1, 2, 3, 4] switched to its (−1)-twist
Wa,b : y 2 = x3 − 5(a2 + b2 )x2 + 5ϕ5 (a, b)x
so that the trivial solution (1, 0) yields 200b1 (conductor 200, f2 = 3) rather than 400d1
(conductor 400, f2 = 4). In doing so, they inadvertently pushed the entire v2 (ab) = 1 branch up
from conductor valuation f2 = 2 (Level 100) to f2 = 4 (Level 400), where it collided with the
spurious specialization W1,1 ∼
= 400d2 (which has v2 (a + b) = 1, not v2 (ab) = 1). Consequently,
Dahmen–Siksek [3, Lemma 5.4] left 400d surviving for all general p ≥ 7 and eliminated it only
(−1)
for the finite range 7 ≤ p < 100. Keeping the (−1)-twist Wa,b on v2 (ab) = 1 collapses the
level fourfold to M | 100 and destroys 400d and v2 (ab) = 1 for every prime p ≥ 7 in five lines.

2

The Universal (−1)-Twist Level-100 Collapse and All-Prime
4 | xy

Lemma 2.1 (Sign Absorption and Explicit Bézout Coprimality of c4 ). Let r, s, k ≥ 1 be integers
and p ≥ 7 a prime.
1. Every non-trivial primitive solution (x, y, z) of x5r ± y 5s = z pk reduces to a non-trivial
primitive solution (a, b, c) = (xr , ±y s , z k ) of a5 + b5 = cp (Lean 4 Theorem 9a).
2. For all integers a, b ∈ Z, writing P (a, b) := a5 + b5 and Q(a, b) := 2a4 + 3a3 b + 7a2 b2 +
3ab3 + 2b4 , we have the exact polynomial Bézout identity
(31b3 + 3ab2 + 8a2 b − 4a3 ) P (a, b) + (−3b4 + 3ab3 + 2a2 b2 − 7a3 b + 2a4 ) Q(a, b) = 25b8 , (2)
and symmetrically = 25a8 upon swapping a ↔ b (Lean 4 Theorem 10).
(−1)

3. For every coprime (a, b) with a5 + b5 = cp and 5 ∤ (a + b), both Wa,b and Wa,b have
invariants c4 = 24 · 5 · Q(a, b) = 80 Q(a, b) and ∆ = 24 · 53 · (a + b)4 ϕ5 (a, b)2 (Lean 4
Theorem 10), are minimal and multiplicative at every prime q | c (q ̸= 2, 5), and satisfy
p | vq (∆min ).
2


Proof. (1) Since 5 is odd, (−y s )5 = −y 5s , preserving primitivity and non-triviality. (2) Direct
integer ring expansion of (2) (machine-checked over Z[a, b] in Lean 4 Theorem 10). (3) Direct
polynomial expansion yields c4 = b22 − 24b4 = 400(a2 + b2 )2 − 240ϕ5 (a, b) = 80 Q(a, b) and
∆ = 2000(a + b)4 ϕ5 (a, b)2 (certified over Z[a, b] in Lean 4 Theorem 10). Because 5 ∤ (a + b),
we have gcd(a + b, ϕ5 (a, b)) = 1, hence a + b = cp1 and ϕ5 (a, b) = cp2 with c = c1 c2 , giving
∆ = 24 · 53 · (c21 c2 )2p . Any prime q ̸= 2, 5 dividing c divides P (a, b); if q | c4 = 24 · 5 · Q(a, b),
then q | Q(a, b), so (2) and its symmetric counterpart force q | 25b8 and q | 25a8 , contradicting
gcd(a, b) = 1 and q ̸= 5. Thus q ∤ c4 , so the model is minimal and multiplicative at q with
vq (∆min ) = 2p vq (c21 c2 ) ≡ 0 (mod p).
Theorem 2.2 (Universal (−1)-Twist Conductor Collapse at v2 (ab) = 1). Let a, b ∈ Z be
coprime with v2 (ab) = 1 (i.e. ab ≡ 2 (mod 4)) and 5 ∤ (a + b), and let
(−1)

Wa,b

: y 2 = x3 + 5(a2 + b2 )x2 + 5ϕ5 (a, b)x.

Then:
1. At ℓ = 2, A := 5(a2 + b2 ) ≡ 1 (mod 8) and B := 5ϕ5 (a, b) ≡ 3 or 7 (mod 8). Setting
r := −1 if B ≡ 7 (mod 8) and r := +1 if B ≡ 3 (mod 8), the integral Weierstrass shift
(−1)
(x, y) 7→ (x+r, y +1) puts Wa,b into a minimal model at 2 with Kodaira Type IV (m = 3,
split when B ≡ 7 (mod 8) and non-split when B ≡ 3 (mod 8)), v2 (∆min ) = 4, v2 (c4 ) ≥ 6
(−1)
(hence v2 (j) ≥ 14), exact conductor valuation f2 (Wa,b ) = 2, and tame semistability
(−1)

defect e2 (Wa,b ) = 3 (Lean 4 Theorem 1).
(−1)

2. At ℓ = 5, both Wa,b and Wa,b are minimal with Kodaira Type III (m = 2), v5 (∆min ) = 3,
v5 (c4 ) = 1 (hence v5 (j) = 0), exact conductor valuation f5 = 2, tame semistability defect
e5 = 4, and ϕ5 (a, b) ≡ 1 (mod 5) identically (Lean 4 Theorem 2).
Proof. (1) By symmetry assume a = 2u (u odd) and b odd. Then a2 ≡ 4 (mod 8) and b2 ≡ 1
(mod 8), so A = 5(a2 + b2 ) ≡ 25 ≡ 1 (mod 8). Likewise ϕ5 (a, b) = a4 − a3 b + a2 b2 − ab3 + b4 ≡
0 − 0 + 4 ± 2 + 1 ≡ 3 or 7 (mod 8), so B = 5ϕ5 (a, b) ≡ 7 or 3 (mod 8). Under x = X + r,
y = Y + 1, the transformed coefficients are
a′1 = 0,

a′2 = A + 3r,

a′3 = 2,

a′4 = B + 2rA + 3r2 ,

a′6 = rB + r2 A + r3 − 1.

If B ≡ 7 (mod 8) and r = −1, then a′2 ≡ 6 (mod 8), a′4 ≡ 7 − 2 + 3 ≡ 0 (mod 8), and
a′6 ≡ −7 + 1 − 1 − 1 ≡ 0 (mod 8). If B ≡ 3 (mod 8) and r = +1, then a′2 ≡ 4 (mod 8),
a′4 ≡ 3 + 2 + 3 ≡ 0 (mod 8), and a′6 ≡ 3 + 1 + 1 − 1 ≡ 4 (mod 8). In both cases, 2 | a′1 , a′2 , a′3 ,
8 | a′4 , 4 | a′6 , b′8 = 4a′2 a′6 + a′2 (a′3 )2 − (a′4 )2 ≡ 0 (mod 8), and b′6 = (a′3 )2 + 4a′6 ≡ 4 (mod 8), so
the Tate Step-5 quadratic T 2 + (a′3 /2)T − (a′6 /4) ≡ T 2 + T − (a′6 /4) (mod 2) has discriminant
1 ̸≡ 0 (mod 2) (distinct roots over F2 ). Hence Tate’s algorithm terminates at Step 5 with
Kodaira Type IV (m = 3). Since 2 ∤ (a + b) and 2 ∤ ϕ5 (a, b), we have v2 (∆) = 4 < 12, so
the model is minimal at 2 with f2 = v2 (∆min ) + 1 − m = 4 + 1 − 3 = 2. Moreover, Q(a, b) =
2a4 +3a3 b+7a2 b2 +3ab3 +2b4 ≡ 3(2u)b3 +2b4 ≡ 2+2 ≡ 0 (mod 4), so v2 (c4 ) = 4+v2 (Q(a, b)) ≥ 6
(−1)
and v2 (j) = 3v2 (c4 ) − v2 (∆) ≥ 14 > 0. In particular, Wa,b has potentially good reduction at
2; since f2 = 2 and reduction is additive, the Swan conductor vanishes (δ2 = f2 − 2 = 0), so I2
acts tamely through a non-trivial odd-order subgroup of the semistability group (order dividing
24 by Kraus [6]), forcing e2 = 3 (verified exhaustively over all 256 2-adically coprime classes
mod 32 in Lean 4 Theorem 1 and Check 1).
(2) Since 5 ∤ (a + b), ϕ5 (a, b) = (a5 + b5 )/(a + b) ≡ (a + b)4 ≡ 1 (mod 5). Thus 5 | a2 , 5 ∥ a4 ,
a1 = a3 = a6 = 0, v5 (b8 ) = v5 (−a24 ) = 2, v5 (∆) = 3 < 12 (as ∆ = 2000(a + b)4 ϕ5 (a, b)2 ), and
v5 (c4 ) = 1, so Tate’s Step 4 gives Kodaira Type III (m = 2, f5 = 3 + 1 − 2 = 2, v5 (j) = 0) and
tame semistability defect e5 = 12/ gcd(12, 3) = 4 (Lean 4 Theorem 2 and Check 1).
3


Corollary 2.3 (One-Line 2-Adic Irreducibility and Universal 4-Fold Level Reduction).
1. For every coprime (a, b) with 2 ∤ (a + b) and every prime p ≥ 7, ρ̄Wa,b ,p and ρ̄W (−1) ,p are
a,b

irreducible.
2. For every odd squarefree integer d ≥ 1 with 5 ∤ d, and any primitive solution (x, y, z) to
(−1)
x5 + y 5 = dz p (p ≥ 7) with (a, b) = (x, y), v2 (ab) = 1, and 5 ∤ z, the (−1)-twist Wa,b
lowers to level M | 100d (a fourfold reduction from 400d, e.g. M | 300 instead of 1200 for
d = 3 in [4]).
Proof. (1) Both curves possess the rational 2-torsion point (0, 0) and share the same j-invariant:
for v2 (ab) = 1, Theorem 2.2(1) gives v2 (j) ≥ 14 > 0, while for 4 | ab, Q(a, b) ≡ 2b4 ≡ 2 (mod 4)
gives v2 (c4 ) = 5 and v2 (j) = 11 > 0. Reducibility for an odd prime p yields a non-cuspidal
point on X0 (2p)(Q), which by Mazur [7] and Kenku [8] is impossible for p ≥ 11 and occurs at
p = 7 only for j ∈ {−33 53 , 33 53 173 }, both of which are odd (v2 = 0 ̸= v2 (j); Lean 4 Theorem 3).
(2) Immediate from Theorem 2.2 and Ribet level lowering at all odd primes q ∤ 10d dividing z
(noting that if p | d, then p remains in the level 100d, whereas if p ∤ d and p | z, then p | vp (∆min )
ensures finite flatness at p).
Theorem 2.4 (Unconditional All-Prime 4 | xr y s and Elimination of 400d1). Let p ≥ 7 be any
prime and r, s ≥ 1 any positive integers. Every non-trivial primitive integer solution (x, y, z) of
x5r ± y 5s = z p satisfies:
1. 4 | xr y s (in particular, 4 | xy on x5 ± y 5 = z p ), and
2. ρ̄Wa,b ,p lowers strictly to a newform of level M | 200; in particular, Level 400 and 400d1
are eliminated unconditionally for every prime p ≥ 7.
Proof. Reduce to a5 + b5 = cp via Lemma 2.1(1). By [1, Théorème 1.1], [3, Proposition 3.3],
and [4, Theorem 4], we have 5 ∤ c and 2 ∤ c, hence 2 | ab. Suppose for contradiction that
v2 (ab) = 1. By Corollary 2.3(1), ρ̄W (−1) ,p is irreducible; by Wiles [9] and Breuil–Conrad–
a,b

Diamond–Taylor [10] it is modular; and by Lemma 2.1(3) and Theorem 2.2, Ribet’s levellowering theorem [11] (noting that if p | c, then p ̸= 2, 5 and p | vp (∆min ), so ρ̄W (−1) ,p is finite
a,b
flat at p) gives ρ̄ (−1) ∼
= ρ̄f,p for a weight-2 newform f ∈ S new (M ) with M | 22 · 52 = 100.
2

Wa,b ,p

By the exact modular-curve genus formula (Lean 4 Theorem 4, Check 2), g(X0 (M )) = 0
for M ∈ {1, 2, 4, 5, 10, 25}, while dim S2new (20) = 1, dim S2new (50) = 2, and dim S2new (100) =
7 − 2 · 1 − 2 · 2 = 1. Thus there are zero non-rational newforms at any divisor of 100, and the
only four candidates are the rational elliptic curves 20a1, 50a1, 50b1, and 100a1 (Table 1). Since
p ≥ 7 is coprime to 2, 3, 5, Theorem 2.2 gives #ρ̄W (−1) ,p (I2 ) = e2 = 3 and #ρ̄W (−1) ,p (I5 ) = e5 = 4
a,b

a,b

(Serre–Tate [12], Kraus [6]). However (Lean 4 Theorem 5):
 20a1 (v5 (j) = −2, multiplicative I2 at 5) has #ρ̄(I5 ) = p ≥ 7 ̸= 4;
 100a1 (v5 (j) = −1, potentially multiplicative I∗1 at 5) has #ρ̄(I5 ) = 2p ≥ 14 ̸= 4;
 50a1 (v2 (j) = −1, e5 = 3) and 50b1 (v2 (j) = −5, e5 = 6) fail at both I2 (#ρ̄(I2 ) = p ̸= 3)
and I5 (e5 ∈ {3, 6} =
̸ 4).

All four candidates yield an immediate contradiction for every p ≥ 7. Hence v2 (ab) ≥ 2
(i.e. 4 | ab), which by [4, Lemma 3.1] gives f2 (Wa,b ) = 3, lowering ρ̄Wa,b ,p strictly to level
M | 23 · 52 = 200.

4


Remark 2.5 (Unified 3-Line I5 Proof for x5 + y 5 = 2α z p (α ≥ 2, 5 ∤ z)). Because 5 ∤ (a + b)
implies v5 (j(Wa,b )) = 0 ̸= 3 = v5 (−33 53 ) = v5 (33 53 173 ) (Lean 4 Theorem 3), irreducibility for
all p ≥ 7 holds even when 2 | (a+b). Since dim S2new (M ) = 0 for all M | 25 (closing α = 2, where
f2 = 0) and both 50a1 and 50b1 fail e5 = 4 (Table 1, closing α ≥ 3, where f2 = 1), the exact
same I5 -inertia obstruction recovers Billerey’s [1] elimination of x5 + y 5 = 2α z p (α ≥ 2, 5 ∤ z,
hence 2 ∤ z on d = 1, 2) for all p ≥ 7 purely over Q without Hilbert modular forms.

3

Self-Contained GQ5 Elimination of 200d1, Forced Divisibility
12 | xy, 84 | xy, 1932 | xy, and 24-Prime Coprimality

Cremona

Minimal model [a1 , a2 , a3 , a4 , a6 ]

v2 (c4 , ∆, j)

v5 (c4 , ∆, j)

e5

a3

a7

Unconditional elimination (all p ≥ 7)

20a1
40a1
50a1
50b1
100a1
200a1
200c1
200e1
200d1
200b1

[0, 1, 0, 4, 4]
[0, 0, 0, −7, −6]
[1, 0, 1, −1, −2]
[1, 1, 1, −3, 1]
[0, −1, 0, −33, 62]
[0, 0, 0, 125, −1250]
[0, 0, 0, −50, 125]
[0, 0, 0, 5, −10]
[0, −1, 0, −83, −88]
[0, 1, 0, −3, −2]

(4, 8, +4)
(4, 8, +4)
(0, 1, −1)
(0, 5, −5)
(6, 4, +14)
(4, 11, +1)
(5, 4, +11)
(4, 11, +1)
(5, 4, +11)
(5, 4, +11)

(0, 2, −2)
(0, 2, −2)
(2, 4, +2)
(1, 2, +1)
(2, 7, −1)
(3, 8, +1)
(2, 7, −1)
(1, 2, +1)
(3, 9, 0)
(1, 3, 0)

mult (I2 )
mult (I2 )
3
6
pot. mult (I∗1 )
3
pot. mult (I∗1 )
6
4 (III∗ )
4 (III)

−2
0
+1
−1
+2
−3
0
+3
+2
−2

+2
−4
+2
−2
−2
+2
+4
−2
+2
−2

Dead: #I5 = p ̸= 4
Dead: #I5 = p ̸= 4
Dead: #I2 = p ̸= 3 & e5 = 3 ̸= 4
Dead: #I2 = p ̸= 3 & e5 = 6 ̸= 4
Dead: #I5 = 2p ̸= 4
Dead: e5 = 3 ̸= 4
Dead: #I5 = 2p ̸= 4
Dead: e5 = 6 ̸= 4
Dead (Thm 3.1): Tr(τ ) = −4 ̸= +4
UNIQUE SURVIVOR (W1,0 ∼
= 200b1)

Table 1: All 10 newforms across all 12 divisors M | 200 (all rational by Lean 4 Theorem 4;
valuations and exact (a3 , a7 ) traces certified in Lean 4 Theorem 5 and Check 2).
Theorem 3.1 (5-Adic Frobenius–Inertia Separation Killing 200d1 and Unique Survival of
200b1). For every coprime pair (a, b) with 5 ∤ (a + b) and every odd prime p ≥ 3 (p ̸= 5),
ρ̄Wa,b ,p |GQ5 ∼
̸ ρ̄200d1,p |GQ5 .
=
Consequently, for every prime p ≥ 7, every non-trivial primitive solution (a, b, c) of a5 +b5 = cp
satisfies 4 | ab and ρ̄Wa,b ,p ∼
= ρ̄200b1,p uniquely (completely self-contained over Q).
Proof. By Theorem 2.4, 4 | ab and ρ̄Wa,b ,p ∼
= ρ̄f,p for one of the 10 rational newforms across M |
new
200 (Lean 4 Theorem 4: dim S2 (40) = 1, dim S2new (200) = 5). By Table 1 (Lean 4 Theorem 5),
8 of the 10 newforms fail I5 inertia (e5 = 4), leaving only 200b1 ∼
= W1,0 (matching invariants
(+5)
∼
(c4 , c6 , ∆) = (160, 800, 2000)) and its (+5)-twist 200d1 = W1,0 : y 2 = x3 − 25x2 + 125x
(matching invariants (4000, 100000, 31250000)).
Note that 200d1 has the same I2 - and I5 -representations as Wa,b and matches the Frobenius
trace set of Wa,b at every good prime q < 150. To separate them on GQ5 , let K := Q5 (π)
with π 4 = 5. Since 5 ≡ 1 (mod 4), Q5 contains a primitive fourth root of unity i ∈ Z×
5
with i ≡ 2 (mod 5), so K/Q5 is totally ramified cyclic of degree 4 and K ∩ Qun
=
Q
.
Both
5
5
Wa,b (5 ∤ a + b) and 200d1 acquire good reduction over K, so by the Néron–Ogg–Shafarevich
criterion [12] the inertia subgroup IK acts trivially on both p-torsion modules (p ̸= 5), and both
representations factor through Gal(K un /Q5 ) ∼
= Gal(K/Q5 ) × Gal(Qun
5 /Q5 ). Fix the canonical
un
element τ = (σ, Frob5 ) ∈ Gal(K /Q5 ) satisfying τ (π) = iπ and τ |Qun
= Frob5 .
5
 For every Wa,b with 5 ∤ (a + b), substituting x = π 2 X, y = π 3 Y yields Y 2 = X 3 − π 2 (a2 +
e 5 : Y 2 = X3 + X
b2 )X 2 + ϕ5 (a, b)X, which reduces modulo π to the fixed good curve E/F
−2
−3
since ϕ5 (a, b) ≡ 1 (mod 5) (Theorem 2.2(2)). On (X, Y ) = (π x, π y), the action of τ
satisfies


π −2 τ (x), π −3 τ (y) = i2 τ (X), i3 τ (Y ) = −τ (X), −i τ (Y ) ,
5
5
e (as −i ≡ 3 (mod 5)).
inducing [−i] ◦ Frob5 : (X, Y ) 7→ (−X , 3Y ) on E[p]

5


(+5)

 For 200d1 ∼
= W1,0

: y 2 = x3 − 25x2 + 125x, substituting x = π 6 X, y = π 9 Y yields
e 5 : Y 2 = X 3 + X.
Y 2 = X 3 − π 2 X 2 + X, reducing modulo π to the exact same curve E/F
−6
−9
On (X, Y ) = (π x, π y), τ acts as


π −6 τ (x), π −9 τ (y) = i6 τ (X), i9 τ (Y ) = −τ (X), +i τ (Y ) ,

5
5
e
inducing [+i] ◦ Frob5 : (X, Y ) 7→ (−X , 2Y ) on E[p].

e 5 , since Frob∗5 ω = 0 on the invariant differential ω, we have
For ϕ = [±i] ◦ Frob5 on E/F
∗
(ϕ − 1) ω = −ω ̸= 0, so ϕ − 1 is separable and Tr(ϕ) = deg(ϕ) + 1 − #Fix(ϕ) = 6 − #Fix(ϕ).
e 5 ) satisfies X 5 = −X (so X ∈ F25 ) and Y 5 = ±2Y (so
Every fixed point of [±i] ◦ Frob5 in E(F
16
Y = 1, hence Y ∈ F625 ). Exact exhaustive enumeration over F625 = F5 [t]/(t4 + 4t2 + t + 2)
(with primitivity of t4 +4t2 +t+2 certified alongside the counts in zero-axiom Lean 4 Theorem 6
and Check 3) gives #Fix([−i] ◦ Frob5 ) = 2 and #Fix([+i] ◦ Frob5 ) = 10, whence


Tr ρ̄Wa,b ,p (τ ) ≡ 5 + 1 − 2 = +4 (mod p),
Tr ρ̄200d1,p (τ ) ≡ 5 + 1 − 10 = −4 (mod p).
Thus ρ̄Wa,b ,p |GQ5 ∼
= ρ̄200d1,p |GQ5 forces p | (4 − (−4)) = 8, impossible for every odd prime p ≥ 3
(p ̸= 5). Therefore ρ̄Wa,b ,p ∼
= ρ̄200b1,p uniquely for every prime p ≥ 7.
Theorem 3.2 (Forced All-Prime Divisibility Cascade and Sophie Germain Extensions). Let
(x, y, z) be any non-trivial primitive integer solution of x5r ± y 5s = z p (r, s ≥ 1, p ≥ 7 prime).
Unconditionally:
1. 3 | xy for every prime p ≥ 7 (hence 12 | xy on x5 ± y 5 = z p for all p ≥ 7);
2. 7 | xy for every prime p ≥ 11 (hence 84 | xy on x5 ± y 5 = z p for all p ≥ 7, since p = 7
has no non-trivial solutions by [3, Theorem 1]);
3. 23 | xy for every prime p ≥ 17, p ̸= 23 (hence 1932 | xy on x5 ± y 5 = z p for all
p ≥ 17, p ̸= 23);
4. Sophie Germain extensions: on x25r ± y 25m = z p , 11 | xy for all p ≥ 7, p ̸= 11 (forcing
462 | xy for all p ≥ 13 and 10,626 | xy for all p ≥ 17, p ̸= 23, alongside 25 · 3 · 7 · 11 =
7392 | x5r y 5m ); on x145r ± y 145m = z p , 59 | xy for all p ≥ 7, p ̸= 59.
∼ ρ̄200b1,p with (a, b) = (xr , ±y s ). For any prime q ∈
Proof. By Theorem 3.1, ρ̄Wa,b ,p =
/ {2, 5, p}
×
2
3
∼
and any λ ∈ Fq , the scaling (x, y) 7→ (λ x, λ y) gives Wλa,λb =Fq Wa,b , so aq (Wa,b ) depends only
on the projective class [a : b] ∈ P1 (Fq ). Comparing traces at q over all [a : b] ∈ P1 (Fq ) forces
either q | (a5 + b5 ) with p | ((q + 1) ± |aq (200b1)|), or q ∤ (a5 + b5 ) with p | (aq (Wa,b ) − aq (200b1)).
Exhaustive axiom-free checks over P1 (Fq ) (Lean 4 Theorem 7, Check 4) prove that for q = 3
(a3 (200b1) = −2), q = 7 (a7 (200b1) = −2), and q = 23 (a23 (200b1) = +2), every point
[a : b] ∈
/ {[1 : 0], [0 : 1]} yields a non-zero trace or multiplicative difference whose largest
prime factor is at most 5 (for q = 3, 7) and at most 13 (for q = 23). Thus q | ab ⇐⇒
q | xy in each stated range. For (4), at q = 11 (resp. q = 59), Euler’s criterion restricts
(x5r , ±y 5m ) mod q (resp. (x29r , ±y 29m ) mod q) to ({0, ±1}2 ) \ {(0, 0)}; (1, −1) is killed by 5smoothness of (q + 1) ± |aq (200b1)|, while (1, 1) gives aq (W1,1 ) = −aq (200b1), separating from
200b1 by 2|aq (200b1)| ∈ {8, 24} (5-smooth, Lean 4 Theorem 9b). Combining 2 | xy (2 ∤ z) with
3 | xy, 7 | xy, 11 | xy (and 23 | xy) gives 462 | xy and 10,626 | xy.
Theorem 3.3 (Unconditional 24-Prime Coprimality gcd(z, M24 ) = 1 and Local Obstruction
Density). For every prime p ≥ 7 and every non-trivial primitive solution (x, y, z) of x5r ± y 5s =
z p (r, s ≥ 1), gcd(z, M24 ) = 1, where
M24 := 2 · 3 · 5 · 7 · 11 · 13 · 17 · 19 · 31 · 59 · 71 · 79
· 101 · 131 · 151 · 191 · 271 · 379 · 467 · 911 · 991 · 1151 · 2351 · 3919,
6


and for all p ≥ 11, z is additionally coprime to all 12 7-smooth primes
q ∈ {29, 47, 89, 239, 311, 389, 479, 487, 599, 3359, 4591, 4751}.
On x5 ± y 5 = z p , combining 4 | xy with gcd(z, M24 ) = 1 eliminates 94.4105% of all primitive
residue pairs (x, y) simultaneously for every prime p ≥ 7, rising to 98.9353% for all p ≥ 11
upon incorporating 3 | xy and 7 | xy.
Proof. By [4, Theorem 3], p ∤ z unconditionally for every prime p. Hence any prime q | z
(q ̸= 2, 5) automatically satisfies q ̸= p, so Theorem 3.1 and Tate uniformization force p |
((q + 1) ± |aq (200b1)|). Exact certification of all 22 odd primes q ≤ 5000 (q ̸= 5) for which
(q + 1) ± |aq (200b1)| is 5-smooth (first 10 certified axiom-free in Lean 4 Theorem 8; all 22
plus the 12 7-smooth primes in Check 5) eliminates q | z for every p ≥ 7 (resp. p ≥ 11). On
x5 ± y 5 = z p , 4 | xy leaves 1/3 of coprime pairs mod 4, 5 ∤ z leaves 5/6 mod 5, and each q | M24
(q ≥ 3) leaves (q + 1 − rq )/(q + 1) of P1 (Fq ) (with rq = 5 if q ≡ 1 (mod 5) and rq = 1 otherwise;
12 of the 22 primes satisfy q ≡ 1 (mod 5)), giving exact surviving density 5.5895% (94.4105%
eliminated) and 1.0647% (98.9353% eliminated) when replacing (3/4)(7/8) with (2/4)(2/8) via
3 | xy and 7 | xy (Check 5).

4

Wave 10b 5.1736-Trillion-Pair Frontier, Formal Audit, and
Open Problems

Completion of Wave 10b of our overflow-free 128-bit counterexample hunter (beal hunter w6
on OVH Limburgo) certified four new chunks beyond Paper #10’s 4,262,557,898,704
ledger [22]: A3 + B 4 = C 11 for C ∈ [2901..3000] (+348,588,427,689 pairs, max C 11 =
1.77 × 1038 ), A3 + B 5 = C 13 for C ∈ [1..600] (+2,794,755,544 pairs), A3 + B 4 = C 13 for
C ∈ [1..750] (+390,706,904,654 pairs, max C 13 = 2.38 × 1037 ), and A4 + B 7 = C 5 for
C ∈ [3,000,001..6,000,000] (+168,942,803,080 pairs), with 0 hits, advancing our cumulative
overflow-free frontier past 5 trillion to 5,173,590,789,671 certified pairs (5.1736 trillion,
0 counterexamples) (Lean 4 Theorem 10, Check 6), while Wave 11 is actively extending (3, 4, 11), (3, 4, 13), (5, 7, 11), and (4, 5, 7). All 11 standalone Lean 4.36.0 theorems in
BealCycle14.lean compile with 0 warnings under -DwarningAsError=true and 0 sorry (129
cumulative standalone theorems), and verify beal paper11.py passes AST AUDIT: 0/0/0
across Checks 1–6.
Open Problems for the Cluster.
1. Unconditional Zero-GRH Resolution of x5 + y 5 = z 11 and z 13 : Combine 84 | xy,
gcd(z, M24 ) = 1, and the elimination of 400d1 and 200d1 with unconditional Chabauty–
Coleman / Mordell–Weil sieving on the hyperelliptic curves C11,0 , C13,0 of [3].
2. Complete Classification of x5 + y 5 = dz p via Level-100d Collapse: Apply Corollary 2.3(2) (400d → 100d) together with (e2 , e5 ) = (3, 4) inertia and
5-adic Frobenius–Inertia separation to resolve x5 + y 5 = dz p for odd squarefree
d ∈ {13, 17, 19, 23, 29, 37, 41, 43}.
3. Multi-Frey Symplectic–Hilbert
Attack on 200b1: Investigate whether combining
√
1932 | xy with the Q( 5) Frey curve Ea,b of [4] yields new all-prime congruence or
±
symplectic obstructions on X200b1
(p).

7


References
[1] N. Billerey, Équations de Fermat de type (5, 5, p), Bull. Austral. Math. Soc. 76 (2007),
no. 2, 161–194.
[2] N. Billerey and L. V. Dieulefait, Solving Fermat-type equations x5 +y 5 = dz p , Math. Comp.
79 (2010), no. 269, 535–544.
[3] S. R. Dahmen and S. Siksek, Perfect powers expressible as sums of two fifth or seventh
powers, Acta Arith. 164 (2014), no. 1, 65–100.
[4] N. Billerey, I. Chen, L. Dieulefait, and N. Freitas, A multi-Frey approach to Fermat equations of signature (r, r, p), Trans. Amer. Math. Soc. 371 (2019), no. 12, 8651–8677.
[5] A. Kraus, On the equation xp + y q = z r : a survey, Ramanujan J. 3 (1999), no. 3, 315–333.
[6] A. Kraus, Sur le défaut de semi-stabilité des courbes elliptiques à réduction additive,
Manuscripta Math. 69 (1990), 353–385.
[7] B. Mazur, Rational isogenies of prime degree, Invent. Math. 44 (1978), no. 2, 129–162.
[8] M. A. Kenku, On the modular curves X0 (125), X1 (25) and X1 (49), J. London Math. Soc.
(2) 23 (1981), 415–427; and On the number of Q-isomorphism classes of elliptic curves in
each Q-isogeny class, J. Number Theory 15 (1982), 199–202.
[9] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Ann. of Math. (2) 141
(1995), no. 3, 443–551.
[10] C. Breuil, B. Conrad, F. Diamond, and R. Taylor, On the modularity of elliptic curves over
Q: wild 3-adic exercises, J. Amer. Math. Soc. 14 (2001), no. 4, 843–939.
[11] K. A. Ribet, On modular representations of Gal(Q/Q) arising from modular forms, Invent.
Math. 100 (1990), 431–476.
[12] J.-P. Serre and J. Tate, Good reduction of abelian varieties, Ann. of Math. 88 (1968), no. 3,
492–517.
[13] L. Eriksson, The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and
Beal-Specific Level-9/Level-18 Modular Collapse for the Generalized Fermat–Beal Equation,
AIRR ARR-2026-0182ZZAHR696AVKK (2026).
[14] L. Eriksson, Complete Coprimality gcd(z, 6) = 1 for x3 + y 4m = z p , X0 (13) Irreducibility,
Finite-Prime Elimination, and a 1.717-Trillion-Pair 128-Bit Counterexample Frontier for
the Beal Conjecture, AIRR ARR-2026-1Y5Y150A8M8Q9A9K (2026).
[15] L. Eriksson, Complete Resolution of x3 + y 6m = z p for All Primes p ≡ 1 (mod 3), Annihilation of the 72a1 Obstruction, and Level-288 Elimination for x3 + y 4m = z p , AIRR
ARR-2026-6X4F1P68BD8AX8F9 (2026).
[16] L. Eriksson, Universal Two-Parameter 3 ∤ y Elimination, 75% Cross-CM Annihilation,
Unified Level-288 5/6 Cornering of x3 + y 4m = z p , and a 3.324-Trillion-Pair Frontier for
the Beal Conjecture, AIRR ARR-2026-65RCNNHK5H9VY9J3 (2026).
[17] L. Eriksson, First-Principles Manin M -Symbol Decomposition of S2 (Γ0 (864))new , Breaking
the Non-Split Cartan Wall on x3 + y 6m = z p (13/16 Classes for All p ≥ 11), and the
Universal Bézout–Noether Classification, AIRR ARR-2026-5HHYREQFAJ8BJV10 (2026).

8


[18] L. Eriksson, Breaking the p ≥ 47 Threshold Down to p ≥ 17, Complete Level-864 Annihilation for p ≡ 7, 17 (mod 24), 97.22% Cornering and Complete Resolution of x3r + y 4m = z p
(r ≥ 2, p ≡ 13 (mod 24), p ≥ 37), AIRR ARR-2026-72D1D678148KYASC (2026).
[19] L. Eriksson, Closing the Level-27 Inertial and F2 Obstructions on Generalized Fermat–Beal
Equations: 98.61% (71/72) Cornering of x3 + y 4m = z p at p ≡ 17 (mod 24), 96.875%
(31/32) Dirichlet Coverage of x3 + y 6m = z p , and Beal-Sharpened X − Annihilation Across
142 Primes p ≡ 19 (mod 24), AIRR ARR-2026-3MED5ZCHQ08H197R (2026).
[20] L. Eriksson, Complete Unconditional Resolution of the Generalized Fermat–Beal Families
+ (17)(Q), Complete gcd(z, 6) = 1 at p = 13,
x3r ± y 4m = z 17k and x3r ± y 6m = z 17k via Xns
and Unconditional Zero-GRH Censuses at p = 11 (11/12) and p = 13 (17/18, 35/36 for
r ≥ 2), AIRR ARR-2026-2VBSQVVEPW9CC9JR (2026).
[21] L. Eriksson, Complete All-Exponent Unconditional Resolution of the Generalized Fermat–
Beal Family x3r ± y 6m = z n (r, m ≥ 1, n ≥ 3), Modern Level-36 / Lemos Resolution of
x3r ± y 3s = z n (r, s ≥ 2), and Exact Cubic-/Quintic-Residue Frobenius Annihilation of
72a1, AIRR ARR-2026-26MH4HDA82974SEE (2026).
[22] L. Eriksson, The Sophie Germain Double-Supersingularity Collapse for Generalized
Fermat–Beal Equations x3ℓr ± y 4ℓm = z p : Complete Unconditional Resolution Across All
Primes p ≡ 1 (mod 12), Zero-GRH p = 11 & p = 13, and 65/72 (90.278%) All-Prime
Dirichlet Coverage, AIRR ARR-2026-4XDNMHVE589DNBNQ (2026).

9

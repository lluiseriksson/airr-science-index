# Universal Two-Parameter 3 nmid y Elimination for x^3 + y^{2k} = z^p, the Unified 1 + 3x + 2A == 0 (mod 9) Collapse Law, Exact 5/6 Mod-36 Cornering of x^3 + y^{4m} = z^p, and a 3.324-Trillion-Pair Counterexample Frontier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-65RCNNHK5H9VY9J3/](https://airr.science/papers/ARR-2026-65RCNNHK5H9VY9J3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-65RCNNHK5H9VY9J3/ARR-2026-65RCNNHK5H9VY9J3-v1.pdf](https://airr.science/papers/ARR-2026-65RCNNHK5H9VY9J3/ARR-2026-65RCNNHK5H9VY9J3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-65RCNNHK5H9VY9J3` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Algebraic Geometry
- **Keywords:** Beal conjecture, generalized Fermat equation, Frey elliptic curves, Level 288, Level 864, Tate algorithm, split Cartan modular curves, Lean 4 formalization, 128-bit counterexample search
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202665rcnnhk5h9vy9j3.v1](https://n2t.net/ark:/77985/a1arr202665rcnnhk5h9vy9j3.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Two-Parameter 3 nmid y Elimination for x^3 + y^{2k} = z^p, the Unified 1 + 3x + 2A == 0 (mod 9) Collapse Law, Exact 5/6 Mod-36 Cornering of x^3 + y^{4m} = z^p, and a 3.324-Trillion-Pair Counterexample Frontier. AIRR.SCIENCE, ARR-2026-65RCNNHK5H9VY9J3 (v1). https://airr.science/papers/ARR-2026-65RCNNHK5H9VY9J3/

```bibtex
@article{arr_2026_65rcnnhk5h9vy9j3,
  author  = {Lluis Eriksson},
  title   = {{Universal Two-Parameter 3 nmid y Elimination for x^3 + y^{2k} = z^p, the Unified 1 + 3x + 2A == 0 (mod 9) Collapse Law, Exact 5/6 Mod-36 Cornering of x^3 + y^{4m} = z^p, and a 3.324-Trillion-Pair Counterexample Frontier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-65RCNNHK5H9VY9J3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-65RCNNHK5H9VY9J3/},
}
```

## Abstract

Building on ARR-2026-0182ZZAHR696AVKK, ARR-2026-1Y5Y150A8M8Q9A9K, and ARR-2026-6X4F1P68BD8AX8F9, we prove three structural modular-elimination theorems for generalized Fermat-Beal equations, backed by 10 standalone sorry-free zero-Classical.choice Lean 4.36.0 theorems (BealCycle7.lean; 53 cumulatively, 6/10 axiom-free), an AST-0/0/0 zero-float Python verifier (verify_beal_paper4.py, Checks 1-5), and a 3.324-trillion-pair overflow-free 128-bit frontier: (1) Universal Two-Parameter 3 nmid y Theorem: for every integer k >= 2 and every prime p == 1 (mod 4), p >= 13, x^3 + y^{2k} = z^p has no nonzero coprime integer solutions with 3 | y (via algebraic Tate Type III at q=3 for 9 | A locking exact Level 288, v_3(j(96a1^(+-3))) = -2 killing both non-CM forms for all p >= 5, |Phi_3| = 2 != 4 killing 32a1^(+3), and BDMTV/BPR killing the two CM-by-Q(i) forms), yielding a 75%-density Cross-CM-Field (Q(sqrt(-3)) x Q(i)) elimination of 6 | y on x^3 + y^{6m} = z^p for all p == 1, 5, 7 (mod 12), p >= 13; (2) Unified 1 + 3x + 2A == 0 (mod 9) algebraic shift law (X -> X + d) dropping both [3|x, u^2==4 mod 9] and [3 nmid xuz, u^2==7 mod 9] into exact Level 288, eliminating exactly 720 of 864 coprime residue classes mod 36 (5/6 = 83.33%) of x^3 + y^{4m} = z^p for all primes p == 1 (mod 12), p >= 37 and cornering all surviving solutions into the 144/864 = 1/6 Level-864 residual set; and (3) Level-864 rational newform census (12 distinct elliptic curves in dim 16), eliminating 10/12 via Beal quadratic-residue Frobenius gaps and identifying the exact three surviving rational curves as the Frey curves of the non-Beal identities 2^3+1^4=3^2, (-18)^3+9^4=3^6, and (-9)^3+9^4=18^3, plus Wave 8 certifying 3,324,456,266,976 cumulative pairs with 0 hits.

## Full Text

AIRR.SCIENCE · ARR-2026-65RCNNHK5H9VY9J3 v1 [math.NT] 13 Dec 2026

Universal Two-Parameter 3 ∤ y Elimination for
x3 + y 2k = z p, the Unified 1 + 3x + 2A ≡ 0 (mod 9) Collapse
Law, Exact 5/6 Mod-36 Cornering of x3 + y 4m = z p, and a
3.324-Trillion-Pair Counterexample Frontier
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
Building on ARR-2026-0182ZZAHR696AVKK, ARR-2026-1Y5Y150A8M8Q9A9K, and ARR-2026-6X4F1P68BD8AX8F9,
we prove three structural modular-elimination theorems for two-parameter and higher-power generalized Fermat–Beal equations, backed by 10 new standalone, sorry-free, zero-Classical.choice
Lean 4.36.0 theorems (lean/BealCycle7.lean; 53 theorems cumulatively, 6/10 strictly axiomfree), an AST-audited zero-float Python suite (src/verify_beal_paper4.py, AST_AUDIT:
0/0/0), and a 3.324-trillion-pair overflow-free 128-bit counterexample frontier.
1. Universal Two-Parameter 3 ∤ y Theorem for x3 + y 2k = z p (k ≥ 2, All p ≡ 1
(mod 4), p ≥ 13) and 75%-Density Cross-CM-Field Elimination of 6 | y on x3 + y 6m =
z p (Theorem 2.2, Corollary 2.3). We prove algebraically via Tate’s algorithm at q =
3 (tate_3adic_type_III_from_9divA) that whenever k ≥ 2 and 3 | y, the automatic Beal
divisibilities 9 | y k and (2 | y ⇒ 4 | y k ) force the Frey curves E (+1) , E (+2) in the remaining
v2 (x) = 1 and 2 | y branches to lock exact Serre level N = 288 with Kodaira Type III at 3
(v3 (j) = 3 ≥ 0). Pairing our v3 (j(96a1(±3) )) = −2 < 0 inertia obstruction (annihilating both
non-CM Level-288 newforms for all p ≥ 5), |Φ3 | = 2 ̸= 4 (killing 32a1(+3) ), and BDMTV/BPR
split-Cartan theorems on the two CM-by-Q(i) forms proves that x3 + y 2k = z p has no nonzero
coprime integer solutions with 3 | y for every integer k√≥ 2 and every prime p ≡ 1 (mod 4), p ≥ 13.
Crossing this Q(i) Level-288 elimination with our Q( −3) 36a1 elimination from [6] proves that
6 | y on x3 + y 6m = z p (m ≥ 1) has no nonzero coprime solutions for all primes p ≡ 1, 5, 7
(mod 12), p ≥ 13 (75% density of all primes!).
2. The Unified 1+3x+2A ≡ 0 (mod 9) Shift Law and Exact 5/6 (720/864) Mod-36 Cornering of x3 +y 4m = z p (Theorems 3.1–3.2). Translating E (d) : Y 2 = X 3 +3d2 xX +2d3 A (d ∈
{1, 2}) by X 7→ X + d (tate_shift_d_identities, tate_3adic_type_III_from_mod9_shift)
proves algebraically that E (d) drops from f3 = 3 (Level 864) to exact Kodaira Type III (f3 = 2,
Level 288) whenever x ̸≡ 2 (mod 3) and 1 + 3x + 2A ≡ 0 (mod 9)—unifying both [3 | x, u2 ≡ 4
(mod 9)] and [3 ∤ xuz, u2 ≡ 7 (mod 9)] into exact Level 288. Combined with [5, 6], for every
prime p ≡ 1 (mod 12), p ≥ 37 (density 1/4 of all primes), exactly 720 of all 864 coprime
residue classes modulo 36 (5/6 = 83.33%) of x3 + y 4m = z p are unconditionally eliminated (beal_34p_mod36_cornering_720_of_864), cornering all surviving solutions into the
single 144/864 = 1/6 Level-864 residual set.
3. Level-864 Rational Newform Census, 10/12 Beal Annihilation, and Non-Beal
Identity Classification (Theorem 4.1) + 3.324-Trillion-Pair Frontier (Section 5).
Within S2 (Γ0 (864))new (dim = 16), we certify 12 distinct non-CM rational elliptic-curve newforms
(j ∈ {1536, −13824, −216}), prove via Lean- and Python-verified Beal quadratic-residue Frobenius
gaps that 10/12 are eliminated on E (+2) (q ≤ 19, all p ≥ 29) and 10/12 on E (+1) (q ≤ 17, all
p ≥ 29)—with q = 37 further eliminating SW(6,-2)(−2) on E (+1) for all p ≥ 47—so that the
only surviving rational curves on each twist are literally the Frey curves of the three classical
non-Beal identities 23 + 14 = 32 , (−18)3 + 94 = 36 (on E (+2) ), and (−9)3 + 94 = 183 (on E (+1) )
(level864_three_nonbeal_identities). Finally, Wave 8 sweeps 1.133 trillion new overflow-free
128-bit pairs—completing all three sign permutations of (3, 4, 11) and pushing A3 + B 4 = C 11

1


to C ≤ 2600 (3.67 × 1037 )—raising our cumulative certified total to 3,324,456,266,976 pairs
(3.324 trillion) with zero counterexamples.

1

Introduction

In [4, 5, 6], we progressively dismantled the infinite generalized Fermat–Beal families x3 + y 4m = z p
and x3 + y 6m = z p by combining Beal-specific power-residue Frobenius trace gaps, universal X0 (13)
irreducibility, Carayol exact level locking, and split-Cartan rational-point theorems [2, 1]. In
particular, [6] showed that the two non-CM newforms 96a1(±3) in S2 (Γ0 (288))new carry v3 (j) =
−2 < 0 (Kodaira Type I∗2 ), colliding with v3 (j(E)) = 3 ≥ 0 (Type III) for every prime p ≥ 5 without
invoking any Frobenius trace restriction on A.
In this paper, we unlock the full structural consequences of that 3-adic inertia obstruction:
1. Arbitrary higher even exponents x3 +y 2k = z p (k ≥ 2): Because the Level-288 annihilation
of 96a1(±3) and 32a1(+3) depends only on Kodaira Type III at q = 3, and because Beal’s
threshold k ≥ 2 automatically guarantees 9 | y k (when 3 | y) and 4 | y k (when 2 | y), every
3 | y solution to x3 + y 2k = z p collapses cleanly to Levels 9, 18, or 288 and is eliminated
unconditionally for√all k ≥ 2 and all primes p ≡ 1 (mod 4), p ≥ 13. Crossing this Q(i) CM
barrier with our Q( −3) 36a1 barrier on x3 + y 6m = z p eliminates 75% of all primes (p ≡ 1, 5, 7
(mod 12), p ≥ 13) on 6 | y!
2. Exact 5/6 (83.33%) mod-36 cornering of x3 + y 4m = z p : We discover a single algebraic
3-adic Weierstrass shift law (X 7→ X +d, 1+3x+2A ≡ 0 (mod 9)) that drops both [3 | x, u2 ≡ 4
(mod 9)] and [3 ∤ xuz, u2 ≡ 7 (mod 9)] from Level 864 directly into exact Level 288, raising
the fraction of eliminated coprime residue classes modulo 36 for p ≡ 1 (mod 12), p ≥ 37 to
exact 720/864 = 5/6 (83.33%).
3. Mapping the Level-864 endgame: Inside the unique 1/6 Level-864 residual set, we catalog
12 rational elliptic-curve newforms in S2 (Γ0 (864))new (dim = 16), annihilate 10/12 via Beal
quadratic-residue gaps, and prove that the exact three survivors are the Frey curves of the
three classical non-Beal identities 23 + 14 = 32 , (−18)3 + 94 = 36 , and (−9)3 + 94 = 183 .

2

Universal Two-Parameter 3 ∤ y Theorem for x3 + y 2k = z p and 75%
Cross-CM-Field Kill of 6 | y

Throughout this section, let k ≥ 2 be any integer, p ≥ 13 be prime, and (x, y, z) ∈ (Z \ {0})3 be a
coprime integer solution to
x3 + y 2k = z p ,
gcd(x, y) = 1.
(1)
Set A := y k ∈ Z \ {0}, so that x3 + A2 = z p with gcd(x, A) = 1, and attach the twisted Frey curve
E (d) : Y 2 = X 3 + 3d2 x X + 2d3 A,

∆(E (d) ) = −26 · 33 d6 z p ,

j(E (d) ) =

26 · 33 x3
.
zp

(2)

Notice that replacing A by −A leaves x3 + A2 = z p invariant (and simply swaps E (d) with its
quadratic twist E (−d) ). Crucially, |z| ≥ 2 holds unconditionally for every k ≥ 2:
• If z = +1, then A2 − (−x)3 = 1. By Euler’s theorem on Y 2 − X 3 = 1 (and Mihăilescu [9]), the
only nonzero integer solutions are (−x, A) = (2, ±3); since A = y k with k ≥ 2 cannot equal ±3
(a prime cannot be a k-th power for k ≥ 2), no solution with x, y ̸= 0 exists.
• If z = −1, then A2 + 1 = (−x)3 , which has no integer solutions with A =
̸ 0 by Lebesgue’s
classical theorem [7] (its unique integer solution is (−x, A) = (1, 0)).

2


Lemma 2.1 (Exact 3-Adic Tate Type III for 9 | A; Lean: tate_3adic_type_III_from_9divA).
Let x, A, d ∈ Z satisfy 3 ∤ d, 3 ∤ x, and 9 | A. Then the curve E (d) : Y 2 = X 3 + 3d2 xX + 2d3 A has
exact 3-adic Kodaira Type III, conductor exponent f3 (E (d) ) = 2, minimal discriminant valuation
v3 (∆min ) = 3, and v3 (j(E (d) )) = 3 ≥ 0 (potentially good reduction at 3 with inertia order |Φ3 (E (d) )| =
4).
Proof. Here a1 = a2 = a3 = 0, a4 = 3d2 x, and a6 = 2d3 A. Since 3 ∤ d, 3 ∤ x, and 9 | A, we
have 3 ∥ a4 , 9 | a6 , and b8 = −a24 = −9d4 x2 , whence 9 ∥ b8 (27 ∤ b8 ; kernel-checked in Lean 4:
tate_3adic_type_III_from_9divA). Furthermore 3 ∤ (x3 + A2 ), so ∆(E (d) ) = −26 · 33 d6 (x3 + A2 )
satisfies v3 (∆(E (d) )) = 3 (already minimal at 3). Applying Tate’s algorithm [10] at q = 3: since
3 | (a3 , a4 , a6 ), 9 | a6 rules out Type II, and 27 ∤ b8 terminates at exact Kodaira Type III (m3 = 2).
By Ogg’s formula, f3 = v3 (∆min )+1−m3 = 3+1−2 = 2, hence the wild conductor exponent vanishes
(δ3 = f3 − 2 = 0, tame inertia at 3). Therefore v3 (j(E (d) )) = 3 ≥ 0 and e = denom(v3 (∆min )/12) =
denom(3/12) = 4 gives |Φ3 (E (d) )| = 4.

Theorem 2.2 (Universal Two-Parameter 3 ∤ y Theorem for x3 +y 2k = z p ; Lean: tate_3adic_type_III_from_9div
level288_96a1_v3_j_eq_neg2). Let k ≥ 2 be any integer and let p ≡ 1 (mod 4) be any prime with
p ≥ 13 (asymptotic density 1/2 of all primes). Then the generalized Fermat–Beal equation
x3 + y 2k = z p
has no nonzero coprime integer solutions (x, y, z) ∈ (Z \ {0})3 with 3 | y.
Proof. Set A := y k . Since k ≥ 2 and 3 | y, we have 9 | A (hence 3 ∤ xz), and whenever 2 | y we
automatically have 4 | A. Partitioning modulo 4 gives four exhaustive 2-adic branches:
• 2 | z and 4 | x: Eliminated unconditionally for every prime p ≥ 11 (including p = 13) by
[5, Theorem 3.2]: choosing the sign of A ∈ {±y k } so that A ≡ 1 (mod 4) when y is odd,
Lemma 2.1 gives f3 = 2 (avoiding the Level-27 27a1 obstruction present when 9 ∤ A), while
A−1
E (−1) (2 | z, f2 = 1) and E (+2) (4 | x, f2 = 0, minimal model Y 2 + Y = X 3 + 3x
4 X + 4 ) lock
empty cusp spaces of Levels 18 and 9.
• v2 (x) = 1 (with y odd) and 2 | y (so 6 | y and 4 | A): Take E := E (+2) if v2 (x) = 1 or (2 | y
and x ≡ 3 (mod 4)), and E := E (+1) if 2 | y and x ≡ 1 (mod 4). By Lemma 2.1, E has exact
3-adic Type III (f3 = 2, v3 (∆min ) = 3, v3 (j) = 3, |Φ3 (E)| = 4). At q = 2, because v2 (2d3 A) ≥ 3
across all three subcases (as 4 | A whenever 2 | y), exact Tate’s algorithm establishes f2 (E) = 5
with Kodaira Types III∗ (v2 (x) = 1), III (2 | y, x ≡ 1 (mod 4)), and I∗3 (2 | y, x ≡ 3
(mod 4))—verified across 450 curves spanning k ∈ {2, 3, 4, 5, 6, 7} and v2 (A) arbitrarily large
in verify_beal_paper4.py (Check 2). In all three subcases, v2 (j(E)) = 6 + 3v2 (x) ≥ 6 ≥ 0,
so E has potentially good reduction at 2 (|Φ2 (E)| | 24).
As established above, |z| ≥ 2 and gcd(z, 6) = 1, so some prime q ≥ 5 divides z, giving
vq (j(E)) = −pvq (z) < 0 (j(E) ∈
/ Z). Hence ρ̄E,p is irreducible over Fp for all p ≥ 13: at p = 13
by [5, Theorem 3.1]; at p = 17 because v2 (j(E)) ≥ 6 ∈
/ {−17, −1} rules out both rational points
of X0 (17)(Q); and for p ≥ 19 because all non-cuspidal points of X0 (p)(Q) have j ∈ Z [8]. Since
p ≥ 13 divides neither |Φ2 (E)| nor |Φ3 (E)|, Carayol’s theorem [3] rigidly locks the exact Serre level
at N (ρ̄E,p ) = 25 · 32 = 288.
By Shimura’s genus formula (Check 1), dim S2 (Γ0 (288))new = 5, spanned by five distinct rational
elliptic-curve newforms:
1. 96a1(+3) (Y 2 = X 3 + 3X 2 − 18X) and 96a1(−3) (Y 2 = X 3 − 3X 2 − 18X): both satisfy
c4 = 1008 (v3 = 2) and ∆ = 419904 (v3 = 8), giving v3 (j) = 3(2) − 8 = −2 < 0 (kernel-checked
in Lean 4: level288_96a1_v3_j_eq_neg2,
Type I∗2 , potentially multiplicative at 3). Over
√
unr
unr
K
= Q3 ( ±3), vK (qT ) = 4, so p ∤ 4 forces p | |ρ̄96a1(±3) ,p (I3 )| for every p ≥ 5, contradicting
|ρ̄E,p (I3 )| = 4.

3


2. 32a1(+3) (Y 2 = X 3 − 9X): has Kodaira Type I∗0 at 3 (|Φ3 | = 2), contradicting |Φ3 (E)| = 4 for
all p ≥ 5.
3. Y 2 = X 3 − 12X and Y 2 = X 3 + 27X: both have complex multiplication by Z[i] ⊂ Q(i).
Because p ≡ 1 (mod 4), p splits in Q(i), forcing E to yield a non-cuspidal rational point on
Xs+ (p)(Q). By Balakrishnan–Dogra–Müller–Tuitman–Vonk [1, Theorem 1.1] (p = 13) and
Bilu–Parent–Rebolledo [2, Corollary 1.2] (p ≥ 17), every such point has j ∈ Z, contradicting
j(E) ∈
/ Z!
Corollary 2.3 (75%-Density Cross-CM-Field Elimination of 6 | y on x3 + y 6m = z p ; Lean:
cross_cm_density_3_of_4_mod12). For every integer m ≥ 1 and every prime p ≥ 13 satisfying
p ̸≡ 11 (mod 12) (i.e. p ≡ 1, 5, 7 (mod 12), asymptotic density 3/4 = 75% of all primes!), the
equation x3 + y 6m = z p has no nonzero coprime integer solutions with 6 | y.
Proof. Every prime p ≥ 13 with p ̸≡ 11 (mod 12) satisfies either p ≡ 1 (mod 3) or p ≡ 1 (mod 4)
(cross_cm_density_3_of_4_mod12). If p ≡ 1 (mod 3), no nonzero coprime solution exists by [6,
√
(±1)
Theorem 2.3] (via Kraus’s E1
collapsing to 36a1, CM by Q( −3)). If p ≡ 1 (mod 4), no nonzero
coprime solution with 6 | y (in particular 3 | y) exists by Theorem 2.2 applied with k = 3m ≥ 3 (via
E (+1) , E (+2) collapsing to Level 288, CM by Q(i)).

3

The Unified 1 + 3x + 2A ≡ 0 (mod 9) Collapse Law and Exact 5/6
Mod-36 Cornering of x3 + y 4m = z p

We now show that the exact same Level-288 Type-III mechanism captures two additional 3-adic
families where 3 ∤ y, governed by a single linear congruence modulo 9.
Theorem 3.1 (Unified 1+3x+2A ≡ 0 (mod 9) 3-Adic Collapse Law; Lean: unified_mod9_shift_law,
tate_shift_d_identities, tate_3adic_type_III_from_mod9_shift). Let x, A, d ∈ Z satisfy
3 ∤ d, x ̸≡ 2 (mod 3) (i.e. 3 ∤ (1 + x)), and
1+3x+2A ≡ 0

(mod 9)

(mod 9)).
(3)
3
2
(d)
2
3
2
3
Then 3 ∤ (x + A ), and the Frey curve E : Y = X + 3d xX + 2d A has exact 3-adic Kodaira
Type III, conductor exponent f3 (E (d) ) = 2, minimal discriminant valuation v3 (∆min ) = 3, and
v3 (j(E (d) )) ≥ 3 (|Φ3 (E (d) )| = 4).
⇐⇒

(3 | x ∧ A ≡ 4

(mod 9)) ∨ (x ≡ 1

(mod 3) ∧ A ≡ 7

Proof. The equivalence (3) is kernel-checked in unified_mod9_shift_law. Both branches satisfy
x3 + A2 ≡ 0 + 16 ≡ 1 (mod 3) or 1 + 49 ≡ 2 (mod 3), so 3 ∤ (x3 + A2 ) and v3 (∆(E (d) )) = 3. Applying
the Z-integral translation X 7→ X + d (tate_shift_d_identities) transforms E (d) into
Y 2 = X 3 + a′2 X 2 + a′4 X + a′6 ,

a′2 = 3d,

a′4 = 3d2 (1 + x),

a′6 = d3 (1 + 3x + 2A).

By tate_3adic_type_III_from_mod9_shift, the hypotheses 3 ∤ d, 3 ∤ (1 + x), and 9 | (1 + 3x + 2A)
force 3 | a′2 , 3 ∥ a′4 , 9 | a′6 , and 9 ∥ b′8 = 4a′2 a′6 − (a′4 )2 (27 ∤ b′8 ). Thus Tate’s algorithm [10] at q = 3
again rules out Type II and terminates at exact Kodaira Type III (m3 = 2), giving f3 = 3 + 1 − 2 = 2
(δ3 = 0, tame inertia), v3 (∆min ) = 3, v3 (j) = 3 + 3v3 (x) ≥ 3, and |Φ3 (E (d) )| = 4.
Theorem 3.2 (Exact 5/6 = 83.33% Mod-36 Cornering of x3 + y 4m = z p for All p ≡ 1
(mod 12), p ≥ 37; Lean: beal_34p_mod36_cornering_720_of_864). Let m ≥ 1 be any integer and
let p ≡ 1 (mod 12) be any prime with p ≥ 37 (i.e. p ∈ {37, 61, 73, 97, 109, 157, . . . }, asymptotic
density 1/4 of all primes). Set u := y m . Among all 864 coprime residue classes (x, u) ∈ (Z/36Z)2
(with gcd(x, u, 6) = 1), exactly 720 classes (5/6 = 83.33%) admit no nonzero coprime integer
solutions to x3 + y 4m = z p . Every possible nonzero coprime solution must lie in the unique 144-class
(1/6 = 16.67%) Level-864 residual set:
(v2 (x) = 1 ∨ 2 | u) ∧

h

3 | x ∧ u2 ≡ 1, 7

(mod 9) ∨ x ≡ 1


4

(mod 3) ∧ u2 ≡ 1, 4

i

(mod 9) .


Proof. We partition all 864 coprime residue classes (x, u) mod 36 (Table 1; exact disjoint counts
verified in beal_34p_mod36_cornering_720_of_864 and Check 3):
1. 2 | z (288 classes): Eliminated unconditionally for all p ≥ 11 by [5, Theorem 2.3].
2. 3 | z with 2 ∤ z (144 classes): Eliminated unconditionally for all p ≥ 11, p ̸= 13 (hence all
p ≥ 37) by [5, Theorems 2.1–2.2].
3. 4 | x with 3 ∤ z (108 classes): Eliminated for all p ≡ 1 (mod 3), p ≥ 13 by [6, Theorem 3.2].
4. 3 | u with v2 (x) = 1 or 2 | u (108 classes): Eliminated for all p ≡ 1 (mod 4), p ≥ 13 by
Theorem 2.2 (with k = 2m ≥ 2).
5. (v2 (x) = 1 or 2 | u) with (3 | x, u2 ≡ 4 (mod 9)) or (x ≡ 1 (mod 3), u2 ≡ 7 (mod 9)) (72
classes): Take E := E (+2) (v2 (x) = 1 or 2 | u, x ≡ 3 (mod 4)) or E := E (+1) (2 | u, x ≡ 1
(mod 4)), with A = u2 . Since 2 | u ⇒ 4 | u2 , the 2-adic conductor is again f2 (E) = 5
(Types III∗ , III, or I∗3 , v2 (j) ≥ 6, verified across 142 curves spanning v2 (u) ∈ {1, . . . , 5} in
Check 3). By Theorem 3.1, the 3-adic reduction is exact Type III (f3 = 2, v3 (j) ≥ 3, |Φ3 | = 4).
Since |z| ≥ 2 (as A = u2 ̸= ±3 rules out (−x, A) = (2, ±3) in Euler/Mihăilescu, and Lebesgue
rules out z = −1) and p ≥ 37, ρ̄E,p is irreducible and Carayol rigidly locks exact Serre level
N = 288. All five Level-288 newforms are eliminated for p ≡ 1 (mod 4), p ≥ 13 identically to
Theorem 2.2!
Summing the disjoint eliminated strata yields 288 + 144 + 108 + 108 + 72 = 720 of 864 classes
(5/6 = 83.33%), leaving exactly 144 residual classes (1/6), every one of which has f2 = 5 and f3 = 3
(Type II at 3, Level 864).

Table 1: Complete mod-36 elimination ledger for x3 + y 4m = z p (u := y m , 864 coprime classes total)
at primes p ≡ 1 (mod 12), p ≥ 37. Exactly 720/864 = 5/6 (83.33%) are unconditionally eliminated.
Stratum (disjoint)

Frey Level N

Classes

Share

Primes Eliminated

Source

2|z
3 | z, 2 ∤ z
4 | x, 3 ∤ z
3 | u, (v2 (x) = 1 or 2 | u)
1 + 3x + 2u2 ≡ 0 (mod 9)

6, 18, 54
3, 96
9, 27 (27a1)
288 (Type III)
288 (Type III)

288
144
108
108
72

33.33%
16.67%
12.50%
12.50%
8.33%

All p ≥ 11
All p ≥ 11, p ̸= 13
All p ≡ 1 (mod 3), p ≥ 13
All p ≡ 1 (mod 4), p ≥ 13
All p ≡ 1 (mod 4), p ≥ 13

[5, Thm 2.3]
[5, Thms 2.1–2.2]
[6, Thm 3.2]
Theorem 2.2
Theorems 3.1–3.2

Total Eliminated
Residual Set

—
864 (Type II)

720
144

83.33%
16.67%

All p ≡ 1 (mod 12), p ≥ 37
10/12 rational forms killed

Exact 5/6!
Theorem 4.1

4

Level-864 Rational Newform Census and the Three Non-Beal
Identity Obstructions

By Shimura’s genus formula (Check 1), dim S2 (Γ0 (864))new = 16. Attacking the 1/6 Level-864
residual set of Theorem 3.2 reveals an extraordinary structural phenomenon.

Theorem 4.1 (Level-864 Rational Newform Census and Non-Beal Identity Classification; Lean:
level864_three_nonbeal_identities, level864_beal_q5_q7_gaps_E2, level864_beal_q11_q17_q19_gaps_E
Within S2 (Γ0 (864))new (dim = 16), the 12 short Weierstrass curves in Table 2 define 12 pairwise
distinct non-CM rational elliptic-curve newforms (j ∈ {1536, −13824, −216}, certified in Check 4; by
standard Cremona/LMFDB tables, the remaining 4-dimensional complement is irrational). Under
Beal’s specialization A = u2 (x3 + u4 = z p ):
1. On E (+2) (covering v2 (x) = 1 and 2 | u, x ≡ 3 (mod 4)), Beal-specific quadratic-residue
Frobenius gaps at q ∈ {5, 7, 11, 17, 19} eliminate 10 of the 12 rational newforms for all primes
p ≥ 29 (verified in Lean 4 and Check 4), leaving only SW(6,-2)(−2) and SW(-54,-162)(−2) .
5


2. On E (+1) (covering 2 | u, x ≡ 1 (mod 4)), Beal quadratic-residue Frobenius gaps at q ∈
{5, 7, 11, 13, 17} eliminate 10 of the 12 rational newforms for all primes p ≥ 29 (verified
in Check 4), and q = 37 (a37 = −5 omitted, bad primes {2, 3, 5, 7, 11, 13, 17, 43}) further
eliminates SW(6,-2)(−2) for all primes p ≥ 47 (and p ∈ {19, 23, 29, 31, 41}), leaving only
SW(-27,-162)(−1) .
3. The exact three surviving rational newforms (two on E (+2) and one on E (+1) ) are literally
the Frey curves of the three classical non-Beal identities (level864_three_nonbeal_identities):
23 + 14 = 32 ←→ E (+2) (2, 1) : Y 2 = X 3 + 24X + 16 = SW(6,-2)(−2) ,
(−18)3 + 94 = 36 ←→ E (+2) (−18, 9) : Y 2 = X 3 − 216X + 1296 = SW(-54,-162)(−2) ,
(−9)3 + 94 = 183 ←→ E (+1) (−9, 9) : Y 2 = X 3 − 27X + 162 = SW(-27,-162)(−1) .
Proof. Exact Tate’s algorithm, j-invariant evaluation (j ∈ {1536, −13824, −216}, disjoint from the
13 rational CM j-invariants), and Frobenius traces aq for q ∈ {5, 7, 11, 13, 17, 19} (Check 4) verify
that all 12 short Weierstrass curves in Table 2 are non-CM with exact conductor 864 = 25 · 33
and 12 pairwise distinct Hecke eigenform signatures. For E (+2) : Y 2 = X 3 + 12xX + 16u2 ,
Theorems level864_beal_q5_q7_gaps_E2 and level864_beal_q11_q17_q19_gaps_E2 prove in
Lean 4 that a5 ̸= +1, a7 ∈
/ {−3, +1}, a11 ̸= +6, a17 ̸= +6, and a19 ̸= +6 across all (x, u) ∈ F2q with
√
q ∤ (x3 + u4 ). By the Hasse–Weil
bound, for q ≤ 19 we have |aq (E) − aq (f )| ≤ ⌊4 19⌋ = 17 < 29 and
√
|q + 1 ± aq (f )| ≤ ⌊20 + 2 19⌋ = 28 < 29 (and Check 4 explicitly asserts that every good-reduction
difference |aq (E) − aq (f )| and multiplicative quantity |q + 1 ± aq (f )| has all prime factors < 29),
eliminating 10/12 curves on E (+2) for all p ≥ 29 by Eichler–Shimura. On E (+1) , Check 4 verifies
√ the
analogous Frobenius gaps using only q ∈ {5, 7, 11, 13, 17} (where |q + 1 ± aq (f )| ≤ ⌊18 + 2 17⌋ =
26 < 29 and every good/multiplicative difference has all prime factors < 29), eliminating 10/12
curves for all p ≥ 29; furthermore, at q = 37 (a37 (SW(6,-2)(−2) ) = −5 ∈
/ {a37 (E (+1) )}), all goodreduction and multiplicative differences are {2, 3, 5, 7, 11, 13, 17, 43}-smooth (Check 4), eliminating
SW(6,-2)(−2) on E (+1) for all p ≥ 47 (and p ∈ {19, 23, 29, 31, 41}). Finally, direct substitution
(level864_three_nonbeal_identities) identifies the two survivors on E (+2) with E (+2) (2, 1) and
E (+2) (−18, 9), and the sole survivor on E (+1) with E (+1) (−9, 9), structurally explaining why no
single-curve Frobenius trace test modulo any prime q ≥ 5 can eliminate those respective twist-specific
identity curves.
Table 2: The 12 distinct non-CM rational elliptic-curve newforms in S2 (Γ0 (864))new (dim = 16) and
their Beal quadratic-residue elimination status on E (+2) (q ≤ 19, p ≥ 29) and E (+1) (q ≤ 17, p ≥ 29;
plus q = 37, p ≥ 47).
(a4 , a6 )

Curve
(+2)

SW(-54,-162)
SW(6,-2)(+2)
SW(-27,-162)(−3)
SW(-27,-162)(+3)
SW(-27,-162)(+1)
SW(-54,-162)(−6)
SW(6,-2)(+6)
SW(6,-2)(−6)
SW(-54,-162)(+6)
SW(-27,-162)(−1)
SW(-54,-162)(−2)
SW(6,-2)(−2)

5

(−216, −1296)
(24, −16)
(−243, 4374)
(−243, −4374)
(−27, −162)
(−1944, 34992)
(216, −432)
(216, 432)
(−1944, −34992)
(−27, 162)
(−216, 1296)
(24, 16)

(k2 , k3 )
∗

∗

(III , IV )
(III∗ , IV)
(I∗0 , II)
(I∗0 , II)
(I∗0 , IV∗ )
(III∗ , II)
(III∗ , II∗ )
(III∗ , II∗ )
(III∗ , II)
(I∗0 , IV∗ )
(III∗ , IV∗ )
(III∗ , IV)

(a5 , a7 , a11 , a17 , a19 )

Status on E (+2)

Status on E (+1)

(−2, −3, 6, 2, 3)
(−2, 1, −2, −6, −5)
(−1, −3, 3, 4, −6)
(−1, 3, −3, 4, 6)
(1, −3, −3, −4, −6)
(2, −3, −6, −2, 3)
(2, −1, −2, 6, 5)
(2, 1, 2, 6, −5)
(2, 3, 6, −2, −3)
(1, 3, 3, −4, 6)
(−2, 3, −6, 2, −3)
(−2, −1, 2, −6, 5)

Killed (q = 7, 11)
Killed (q = 7)
Killed (q = 7)
Killed (q = 19)
Killed (q = 5, 7)
Killed (q = 7, 19)
Killed (q = 17)
Killed (q = 7, 17)
Killed (q = 11)
Killed (q = 5, 19)
Identity (−18)3 + 94 = 36
Identity 23 + 14 = 32

Killed (q = 7, 13)
Killed (q = 7)
Killed (q = 5, 7)
Killed (q = 5)
Killed (q = 7)
Killed (q = 7, 11)
Killed (q = 17)
Killed (q = 7, 17)
Killed (q = 13)
Identity (−9)3 + 94 = 183
Killed (q = 11, 13)
Killed (q = 37, p ≥ 47)

Wave 8 Overflow-Free 128-Bit Frontier (3.324 Trillion Pairs)

Wave 8 of our overflow-free subtraction-only 128-bit multithreaded C campaign (beal_hunter_w6.c
on OVH Limburgo) completed five major sweeps totaling 1,132,761,371,939 new certified pairs
6


(Table 3; every count verified via pure-integer Newton floor sums in verify_beal_paper4.py,
Check 5). Notably, Wave 8 completes all three sign permutations of the flagship open Beal signature
(3, 4, 11) and extends A3 +B 4 = C 11 to C ≤ 2600 (C 11 = 3.67×1037 ), raising our cumulative certified
total across Waves 1–8 to 3,324,456,266,976 pairs (3.324 trillion) with zero counterexamples.
Table 3: New overflow-free 128-bit Beal sweeps in Wave 8a–8b (OVH Limburgo, strictly Oeout < 2128 ,
P
exact lattice pair counts ⌊Oeout /ein ⌋ certified in src/verify_beal_paper4.py, Check 5; noncoprime pairs filtered inside the C search loop). Combined with Waves 1–7 (2,191,694,895,037 pairs
in [4, 5, 6]), Waves 1–8 certify 3,324,456,266,976 pairs (3.324 trillion) with 0 counterexamples.
Equation

Signature

Exhaustive range

Max term

Pairs checked

Hits

A3 + C 11 = B 4
A5 + C 13 = B 3
B 4 + C 11 = A3
A3 + C 13 = B 5
A3 + B 4 = C 11

(3, 4, 11) perm. 2
(3, 5, 13) perm. 2
(3, 4, 11) perm. 3
(3, 5, 13) perm. 3
(3, 4, 11) perm. 1

B ∈ [1, 2 × 108 ]
B ∈ [1, 2 × 107 ]
A ∈ [1, 2 × 108 ]
B ∈ [1, 2 × 107 ]
C ∈ [2101, 2600]

1.60 × 1033
8.00 × 1021
8.00 × 1024
3.20 × 1036
3.67 × 1037

152,969,206,194
776,580,289
28,754,529,300
9,275,157,675
940,985,898,481

0
0
0
0
0

Wave 8 new
Cumulative (Waves 1–8)

—
—

—
—

3.67 × 1037
3.38 × 1038

1,132,761,371,939
3,324,456,266,976

0
0

6

Machine-Checked Verification Artifacts and Open Problems

• Lean 4.36.0 (lean/BealCycle7.lean, -DwarningAsError=true, zero external dependencies, 0 sorry, 0 warnings, 10/10 theorems zero Classical.choice, 6/10
strictly axiom-free; 53 theorems cumulatively): formally proves the unified mod-9 law
(unified_mod9_shift_law), the exact X 7→ X +d identity (tate_shift_d_identities), algebraic Tate Step-5 Type III divisibilities for BOTH 9 | A (tate_3adic_type_III_from_9divA)
and 1 + 3x + 2A ≡ 0 (mod 9) (tate_3adic_type_III_from_mod9_shift), v3 (j(96a1(±3) )) =
−2 (level288_96a1_v3_j_eq_neg2), the exact 720/864 = 5/6 mod-36 cornering count
(beal_34p_mod36_cornering_720_of_864), the 3/4 cross-CM density (cross_cm_density_3_of_4_mod12),
the three non-Beal Level-864 identities (level864_three_nonbeal_identities), and
the q ∈ {5, 7, 11, 17, 19} Beal Frobenius gaps killing 10/12 rational Level-864 curves
(level864_beal_q5_q7_gaps_E2, level864_beal_q11_q17_q19_gaps_E2).
• Zero-Float Python Verifier (src/verify_beal_paper4.py, AST_AUDIT: 0/0/0): selfcontained Checks 1–5 certify Shimura dimensions for all divisors of 864, all 5 Level-288
newforms, 450 curves across k ∈ {2, . . . , 7} + 80 cross-CM dual pairs, 142 mod-9 Level-288
curves + exact 720/864 count, all 12 rational Level-864 curves (10/12 eliminated on E (+2) and
E (+1) ), and exact Wave 8 floor sums (3,324,456,266,976 cumulative pairs).
Open Problem 6.1 (Eliminating the Three Non-Beal Identity Curves and 4-Dimensional Irrational
Subspace at Level 864). Theorem 3.2 reduces x3 + y 4m = z p (p ≡ 1 (mod 12), p ≥ 37) to the
144/864 = 1/6 Level-864 residual set, where Theorem 4.1 leaves only three rational non-Beal identity
curves (23 + 14 = 32 , (−18)3 + 94 = 36 , (−9)3 + 94 = 183 ) plus a 4-dimensional irrational Hecke
subspace. Can symplectic
√
√criteria at q = 2, 3 (Kraus–Oesterlé / Freitas–Kraus) or multi-Frey
Q-curves over Q( −1), Q( −3) distinguish x3 + y 4m = z p from these three identity curves?
+ (11) via Triangular Modular Curves).
Open Problem 6.2 (Breaking the Non-Split Cartan Wall Xns
+ (p) (for 36a1 in Classes 12–16,
On x3 + y 6m = z p , p = 11 is the smallest surviving prime on Xns
+ (11) (such as
and 6 | y at p ≡ 11 (mod 12)). Can explicit Jacobian / Cartan-isogeny data on Xns
Tiwari’s [80]-isogeny on triangular modular curves) yield a Chabauty or local-global obstruction for
x3 + y 6m = z 11 ?

Open Problem 6.3 (Extending 3 ∤ y to x3 + y 2k = z p for p ≡ 3 (mod 4) and Hilbert Frey Curves
for (4, 5, p)). Theorem 2.2 eliminates 3 | y for all k ≥ 2 and all p ≡ 1 (mod 4), p ≥ 13. Can p ≡ 3
7


(mod 4) be attacked via quadratic-field
√ Q-curves, and can Beal-specific power-residue gaps be ported
to Hilbert modular forms over Q( 5) for the open Beal signature (4, 5, p)?

References
[1] J. S. Balakrishnan, N. Dogra, J. S. Müller, J. Tuitman, and J. Vonk, Explicit Chabauty–Kim
for the split Cartan modular curve of level 13, Ann. of Math. 189 (2019), 885–944.
[2] Y. Bilu, P. Parent, and M. Rebolledo, Rational points on X0+ (pr ), Ann. Inst. Fourier 63 (2013),
957–984.
[3] H. Carayol, Sur les représentations galoisiennes modulo ℓ attachées aux formes modulaires,
Duke Math. J. 59 (1989), 785–801.
[4] L. Eriksson, The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and BealSpecific Level-9/Level-18 Modular Collapse for the Generalized Fermat–Beal Equation, AIRR
Archive ARR-2026-0182ZZAHR696AVKK (2026), https://airr.science/papers/ARR-2026-0
182ZZAHR696AVKK/.
[5] L. Eriksson, Complete Elimination of the 2 | z and 3 | z Branches of x3 + y 4m = z p , Universal Irreducibility on X0 (13), and Higher-Order Non-FLT Blocking Primes, AIRR Archive
ARR-2026-1Y5Y150A8M8Q9A9K (2026), https://airr.science/papers/ARR-2026-1Y5Y150A8
M8Q9A9K/.
[6] L. Eriksson, Complete Resolution of x3 + y 6m = z p for All Primes p ≡ 1 (mod 3), Annihilation of the 72a1 Obstruction, and Level-288 Elimination for x3 + y 4m = z p , AIRR Archive
ARR-2026-6X4F1P68BD8AX8F9 (2026), https://airr.science/papers/ARR-2026-6X4F1P68B
D8AX8F9/.
[7] V.-A. Lebesgue, Sur l’impossibilité en nombres entiers de l’équation xm = y 2 + 1, Nouv. Ann.
Math. 9 (1850), 178–181.
[8] B. Mazur, Rational isogenies of prime degree, Invent. Math. 44 (1978), 129–162.
[9] P. Mihăilescu, Primary cyclotomic units and a proof of Catalan’s conjecture, J. Reine Angew.
Math. 572 (2004), 167–195.
[10] J. Tate, Algorithm for determining the type of a singular fiber in an elliptic pencil, in Modular
Functions of One Variable IV, Lecture Notes in Math. 476, Springer (1975), 33–52.

8

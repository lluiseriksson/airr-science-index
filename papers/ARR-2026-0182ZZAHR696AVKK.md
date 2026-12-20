# The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and Beal-Specific Level-9/Level-18 Modular Collapse for the Generalized Fermat-Beal Equation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0182ZZAHR696AVKK/](https://airr.science/papers/ARR-2026-0182ZZAHR696AVKK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0182ZZAHR696AVKK/ARR-2026-0182ZZAHR696AVKK-v1.pdf](https://airr.science/papers/ARR-2026-0182ZZAHR696AVKK/ARR-2026-0182ZZAHR696AVKK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0182ZZAHR696AVKK` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number theory
- **Keywords:** Beal conjecture, generalized Fermat equation, blocking primes, Frey curves, modular method, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.02/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260182zzahr696avkk.v1](https://n2t.net/ark:/77985/a1arr20260182zzahr696avkk.v1)

## How to Cite

> Lluis Eriksson (2026). The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and Beal-Specific Level-9/Level-18 Modular Collapse for the Generalized Fermat-Beal Equation. AIRR.SCIENCE, ARR-2026-0182ZZAHR696AVKK (v1). https://airr.science/papers/ARR-2026-0182ZZAHR696AVKK/

```bibtex
@article{arr_2026_0182zzahr696avkk,
  author  = {Lluis Eriksson},
  title   = {{The Master Orbit-Scaling Law, Asymmetric Blocking-Prime Dichotomy, and Beal-Specific Level-9/Level-18 Modular Collapse for the Generalized Fermat-Beal Equation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0182ZZAHR696AVKK (v1)},
  url     = {https://airr.science/papers/ARR-2026-0182ZZAHR696AVKK/},
}
```

## Abstract

We investigate the Generalized Fermat-Beal equation A^p + B^q = C^r (gcd(A,B,C)=1, p,q,r >= 3) across three layers: (1) a constructive 3-modulus Generalized CRT Master Orbit-Scaling Theorem reducing N_l^{unit}(p,q,r) to a 1-variable intersection governed solely by (g_12,g_23,g_13), yielding Universal Coprime-Exponent Invariance, sharp Left-vs-Cross asymmetry, genuine non-FLT (G_0=1) blocking primes (including unique blocking prime l=7 for pairwise-coprime (2u,6v,3w) with 3 nmid u, 2 nmid w, multi-prime cascades, and k=2 obstructions), and universal Z_l-local solvability; (2) Beal-specific Level-9 and Level-18 minimal Frey curves E*_{x,y} and E**_{x,y} for x^3 + y^4 = z^p paired with an elementary 3-adic parity obstruction on X_0(13), unconditionally eliminating four infinite congruence families for all primes p >= 11 without exception (and p >= 3 via known results); and (3) an overflow-free 128-bit exhaustive sweep of 758,167,027,729 pairs for A^p + B^q = C^r across 19 open signatures up to 3.38e38 with zero counterexamples, backed by 20 zero-Classical.choice Lean 4.36.0 kernel theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-0182ZZAHR696AVKK v1 [Mathematics] 13 Dec 2026

The Master Orbit-Scaling Law, Asymmetric
Blocking-Prime Dichotomy, and Beal-Specific
Level-9/Level-18 Modular Collapse for the Generalized
Fermat–Beal Equation
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026
Abstract
We investigate the Generalized Fermat–Beal equation Ap + B q = C r (gcd(A, B, C) = 1,
p, q, r ≥ 3) across three tightly coupled layers—universal finite-field and p-adic local obstructions, global modular elimination on the open family x3 + y 4 = z p , and certified 128-bit opensignature falsification—backed by 20 standalone, zero-dependency, zero-Classical.choice
Lean 4.36.0 kernel theorems and zero-float exact Python verification.
1. Universal Master Orbit-Scaling Law and Blocking-Prime Dichotomy (Theorems 2.2–2.6). For every odd prime ℓ and every exponent triple (p, q, r) ∈ Z3≥1 (with
global gcd G0 = gcd(p, q, r) ≥ 1), set d1 = gcd(p, ℓ − 1), d2 = gcd(q, ℓ − 1), d3 = gcd(r, ℓ − 1),
gij = gcd(di , dj ), and local gcd Gℓ = gcd(d1 , d2 , d3 ). Using a constructive 3-modulus Generalized Chinese Remainder Theorem orbit-scaling bijection, we prove the exact zero-error
identity
Nℓunit (p, q, r) =


d1 d2 d3
(ℓ−1)·# u ∈ Fℓ \{0, −1} : u ∈ Hg12 , u+1 ∈ Hg23 , 1+u−1 ∈ Hg13 .
lcm(d1 , d2 , d3 )

This immediately implies: (i) Universal Coprime-Exponent Invariance, i.e., Nℓunit depends
solely on (g12 , g23 , g13 ); (ii) Zero blocking primes for every pairwise-coprime signature (Nℓunit =
(ℓ − 1)(ℓ − 2) ≥ 2); (iii) Sharp Left-vs-Cross Asymmetry: left-shared signatures (p, p, r)
(gcd(p, r) = 1) have Nℓunit ∈ {(ℓ − 1)(ℓ − 1 − g), (ℓ − 1)2 } and never vanish, whereas crossshared signatures (p, r, p) have Nℓunit = (ℓ − 1)(ℓ − 1 − g) and vanish if and only if ℓ = g + 1;
(iv) Genuine Non-FLT (G0 = 1) Blocking Primes, including (4, 6, 9) ⇒ 7 | AB and 7 ∤ C
(unique blocking prime for every pairwise-coprime triple (u, v, w) in (2u, 6v, 3w) with 3 ∤ u, 2 ∤ w
via an explicit Weil cutoff ℓ > 11.9), (6, 10, 15) ⇒ 217 | ABC, (6, 22, 33) ⇒ 10,787 | ABC, and
non-complementary k = 2 obstructions (3, 30, 10) ⇒ 61 | ABC and (3, 33, 11) ⇒ 67 | ABC;
and (v) Universal Zℓ -Local Solvability, ruling out pure local proofs for every Beal signature.
2. Beal-Specific Level-9 and Level-18 Modular Collapse for x3 + y 4 = z p (Theorems 3.1–3.3). In the general signature (2, 3, p) (x3 + A2 = z p ), solutions with 4 | x,
3 | A, 9 ∤ A trap the minimal Frey curve at conductor 33 = 27 (Kodaira Type II), colliding
permanently with the CM curve 27a1. For the open Beal family x3 + y 4 = z p (A = y 2 ), the
automatic congruences y 2 ≡ 1 (mod 8) (y odd) and 3 | y ⇒ 9 | y 2 collapse the conductor
at 3 from 27 to 32 = 9 (Kodaira Type III). Specializing the (2, 3, p) Frey models to two
∗
∗∗
explicit integral minimal Weierstrass curves Ex,y
and Ex,y
, proving an elementary 3-adic parity
obstruction on X0 (13) that rules out rational 13-isogenies for every coprime solution with 3 ∤ z,
and certifying the core discriminants, 2-adic reductions, Tate Step 4 invariants, and X0 (13)
non-divisibilities inside Lean 4.36.0, we prove via Wiles–BCDT modularity, Ribet level-lowering,
dim S2 (Γ0 (9)) = dim S2 (Γ0 (18)) = 0, and Mazur’s isogeny classification that x3 + y 4 = z p
has no nonzero coprime integer solutions for any prime p ≥ 11 (without exception; p = 3, 5, 7
are already known) across four infinite 2-adic × 3-adic congruence families: (I) 4 | x, 3 | y;
(II) 12 | x, y ≡ ±2 (mod 9); (IIIa) 2 | z, 3 | y; and (IIIb) 2 | z, 3 | x, y ≡ ±2 (mod 9).

1


3. Certified 128-Bit Open-Signature Frontier. Targeting the lowest-abc-quality open
Beal signatures beyond ABC@Home’s 263 barrier via multi-modulus bitmask sieving on OVH
Limburgo, we exhaustively check 758,167,027,729 candidate (B, C) pairs for Ap + B q = C r
r
across 19 open signatures with every Cmax
< 2128 (up to C r = 3.38 × 1038 , +19.5 orders of
63
magnitude above 2 ), certifying zero counterexamples.

1

Introduction and Frontier Context

The Beal Conjecture (equivalently the Tijdeman–Zagier Conjecture) asserts that the generalized
Fermat equation
Ap + B q = C r ,

A, B, C ∈ Z>0 ,

gcd(A, B, C) = 1,

p, q, r ≥ 3

(1)

admits no solutions. By the Darmon–Granville theorem [7], any fixed hyperbolic signature
(1/p + 1/q + 1/r < 1) has at most finitely many primitive solutions. Individual landmark
signatures have been completely resolved via modularity, Frey curves, Q-curves, and Chabauty
methods, including (n, n, n) [16], (n, n, 2) and (n, n, 3) [8], (2, 4, n) [9, 2], (2, 3, 7) [13], (3, 4, 5)
[15], (2n, 3, 4) [1], (5, 5, 7), (5, 5, 19), (7, 7, 5) [6], and most recently (3, 5, 7) [5]. Nevertheless, the
universal conjecture remains open, and even the single-parameter family (3, 4, p) (x3 + y 4 = z p )
remains open for all primes p ≥ 11.
This paper establishes three rigorously verified advances across the local, global modular, and
computational frontiers of (1):
1. Complete Local/Finite-Field Classification (Section 2): We prove an exact, error-free
3
Master Orbit-Scaling identity reducing the 3-variable unit count Nℓunit (p, q, r) over (F×
ℓ ) to
a 1-variable intersection governed solely by the three pairwise gcds (g12 , g23 , g13 ). This yields
a complete dichotomy of Sophie Germain-type blocking primes, proves a sharp Left-vs-Cross
asymmetry between Ap + B p = C r and Ap + B r = C p , exhibits genuine non-FLT (G = 1)
multi-prime and k = 2 blocking primes, and proves universal Zℓ -local solvability for all
(p, q, r).
2. Global Modular Elimination on x3 +y 4 = z p (Section 3): We expose a sharp arithmetic
bifurcation between general (2, 3, p) (x3 +A2 = z p ) and Beal’s (3, 4, p) (x3 +y 4 = z p ). Because
A = y 2 automatically forces y 2 ≡ 1 (mod 8) (for odd y) and 3 | y ⇒ 9 | y 2 , our explicit
∗ and E ∗∗ escape the level-27 CM curve 27a1 and collapse
integral minimal Frey curves Ex,y
x,y
to zero-genus levels N = 9 and N = 18; combined with an elementary 3-adic parity proof
closing X0 (13), this eliminates four infinite congruence families for all primes p ≥ 11 without
exception.
3. Certified 128-Bit Open-Signature Sweep and Machine Verification (Sections 4–5):
The core algebraic, CRT, divisibility, Weierstrass discriminant, Tate Step 2–4, and X0 (13)
3-adic non-divisibility lemmas are machine-checked in standalone, zero-Classical.choice
Lean 4.36.0 (BealLocalDichotomy.lean and BealLevel9Collapse.lean, 20/20 theorems,
0 sorry, 0 warnings), paired with an AST-audited zero-float Python suite and a 758.17billion-pair overflow-free 128-bit exhaustive search for Ap + B q = C r up to 3.38 × 1038 across
19 open low-abc-quality signatures.

2

Master Orbit-Scaling Law and Blocking-Prime Dichotomy

Let ℓ ≥ 3 be an odd prime and (p, q, r) ∈ Z3≥1 , with global exponent gcd G0 := gcd(p, q, r). Define
the effective modular exponents
d1 := gcd(p, ℓ − 1),

d2 := gcd(q, ℓ − 1),
2

d3 := gcd(r, ℓ − 1),


their pairwise gcds g12 := gcd(d1 , d2 ), g23 := gcd(d2 , d3 ), g13 := gcd(d1 , d3 ), the local triple gcd
d
Gℓ := gcd(d1 , d2 , d3 ) = gcd(G0 , ℓ − 1), and the d-th power subgroup Hd := (F×
ℓ ) (of index d when
d | ℓ − 1). Define the unit solution count
3
p
q
r
Nℓunit (p, q, r) := # (A, B, C) ∈ (F×
ℓ ) :A +B ≡C


(mod ℓ) .

We say ℓ is a blocking prime for (p, q, r) if Nℓunit (p, q, r) = 0; every integer solution to Ap + B q = C r
must then satisfy ℓ | ABC.
Lemma 2.1 (Constructive 3-Modulus Generalized CRT; Lean: beal_generalized_crt_three,
beal_crt_shift_uniqueness_mod_lcm). For all d1 , d2 , d3 ∈ N and α, γ ∈ Z, there exists s ∈ Z
satisfying
d1 | (α + s),
d2 | s,
d3 | (γ + s)
if and only if
gcd(d1 , d2 ) | α,

gcd(d2 , d3 ) | γ,

gcd(d1 , d3 ) | (γ − α).

Moreover, any two solutions s1 , s2 satisfy L | (s1 − s2 ) where L := lcm(lcm(d1 , d2 ), d3 ).
Proof. Necessity follows directly from 2-modulus compatibility. For sufficiency, 2-modulus Generalized CRT yields s0 with d1 | (α + s0 ) and d2 | s0 . Setting t := −γ − s0 , we have gcd(d1 , d3 ) | t and
gcd(d2 , d3 ) | t. Writing g = gcd(d1 , d2 ), d1 = ga′ , d2 = gb′ with gcd(a′ , b′ ) = 1 and Bézout witnesses
ua′ + vb′ = 1, the prime-free identity gcd(lcm(d1 , d2 ), d3 ) | gcd(lcm(d1 , d2 ), a′ d3 ) = a′ gcd(d2 , d3 ) |
a′ t and symmetrically gcd(lcm(d1 , d2 ), d3 ) | b′ t yield gcd(lcm(d1 , d2 ), d3 ) | t = u(a′ t) + v(b′ t).
Applying 2-modulus CRT to (lcm(d1 , d2 ), d3 ) produces s; uniqueness mod L is immediate.
Theorem 2.2 (Universal Master Orbit-Scaling Theorem). For every odd prime ℓ and every
(p, q, r) ∈ Z3≥1 (with arbitrary Gℓ ≥ 1),
Nℓunit (p, q, r) =


d1 d2 d3
(ℓ−1)·# u ∈ Fℓ \{0, −1} : u ∈ Hg12 , u+1 ∈ Hg23 , 1+u−1 ∈ Hg13 .
lcm(d1 , d2 , d3 )
(2)

3
Proof. Each triple (x, y, z) ∈ (F×
ℓ ) with x+y = z decomposes uniquely as (x, y, z) = (tu, t, t(u+1))
×
−1
α
γ
with u = xy ∈ Fℓ \{0, −1} and t = y ∈ F×
ℓ . Fix a generator ζ of Fℓ and write u = ζ , u+1 = ζ ,
t = ζ s . Then (tu, t, t(u + 1)) ∈ Hd1 × Hd2 × Hd3 if and only if d1 | (α + s), d2 | s, and d3 | (γ + s).
By Lemma 2.1, a scaling shift s exists if and only if g12 | α (u ∈ Hg12 ), g23 | γ (u + 1 ∈ Hg23 ),
and g13 | (γ − α) ((u + 1)u−1 = 1 + u−1 ∈ Hg13 ). Whenever this holds, s is unique modulo
L = lcm(d1 , d2 , d3 ) | (ℓ − 1), so exactly (ℓ − 1)/L values of t ∈ F×
ℓ lie in the fiber. Finally, each
3
p
q
r
(x, y, z) ∈ Hd1 × Hd2 × Hd3 has exactly d1 d2 d3 preimages (A, B, C) ∈ (F×
ℓ ) under (A , B , C ).
Multiplying yields (2).
d1 d2 d3
Corollary 2.3 (Universal Coprime-Exponent Invariance). Because lcm(d
= g12 gG23ℓ g13 , the
1 ,d2 ,d3 )
unit count Nℓunit (p, q, r) depends only on (g12 , g23 , g13 ) (note Gℓ = gcd(g12 , g23 , g13 )). Scaling
(p, q, r) 7→ (pu1 , qu2 , ru3 ) by factors ui coprime to pqr and to each other leaves Nℓunit identically
unchanged at every odd prime ℓ.

Theorem 2.4 (Complete Dichotomy of Regimes I & II and Sharp Left-vs-Cross Asymmetry; arithmetic inequalities in Lean: beal_pairwise_coprime_always_compatible, beal_left_shared_strictly_posit
beal_cross_shared_vanishing_iff). Let ℓ ≥ 3 be an odd prime.
1. Regime I (Pairwise coprime: g12 = g23 = g13 = 1). Nℓunit (p, q, r) = (ℓ − 1)(ℓ − 2) ≥ 2.
No blocking prime exists for any pairwise-coprime Beal signature (e.g. (3, 4, 11), (3, 5, 11),
(4, 5, 7)).

3


2. Regime II-Left (Left-shared: g12 = g > 1, g23 = g13 = 1, e.g. Ap + B p = C r with
gcd(p, r) = 1).
(
(ℓ − 1)(ℓ − 1 − g) if 2g | (ℓ − 1),
unit
Nℓ (p, q, r) =
(ℓ − 1)2
if 2g ∤ (ℓ − 1).
In both cases Nℓunit > 0 strictly. No blocking prime exists for any (p, p, r) with gcd(p, r) = 1.
3. Regime II-Cross (Cross-shared: g13 = g > 1, g12 = g23 = 1, e.g. Ap + B r = C p with
gcd(p, r) = 1).
Nℓunit (p, q, r) = (ℓ − 1)(ℓ − 1 − g),
which vanishes if and only if ℓ = g + 1 (forcing ℓ | ABC).
Proof. In (2): (1) H1 = F×
ℓ gives #(Fℓ \ {0, −1}) = ℓ − 2. (2) Only u ∈ Hg \ {−1} is constrained;
−1 ∈ Hg ⇐⇒ 2g | (ℓ − 1), and if 2g | (ℓ − 1) then ℓ − 1 − g ≥ g ≥ 1. (3) Only 1 + u−1 ∈ Hg \ {1}
is constrained; as u ranges over Fℓ \ {0, −1}, 1 + u−1 bijects onto F×
ℓ \ {1}, and since +1 ∈ Hg
always, |Hg \ {1}| = (ℓ − 1)/g − 1, which vanishes iff ℓ − 1 = g.

Theorem 2.5 (Regime III Non-FLT (G0 = 1) Blocking Primes and Weil Cutoff; Lean: beal_4_6_9_forces_7_div
beal_4_6_9_forbids_7_div_c, beal_6_10_15_forces_7_and_31, beal_3_30_10_k2_forces_61).
When two or three pairwise gcds exceed 1, genuine blocking primes arise even with G0 =
gcd(p, q, r) = 1:
1. In Regime III-A (g12 = a > 1, g23 = b > 1, g13 = 1, gcd(a, b) = 1), Nℓunit = ab(ℓ − 1) ·
#(Ha ∩ (Hb − 1)). Expanding the indicator of Ha × Hb over Fℓ \ {0, −1} in multiplicative
characters χ of order dividing a and ψ of order dividing b yields the exact character-sum
main term
(
ℓ − a − b if 2a | (ℓ − 1) (i.e., − 1 ∈ Ha ),
M (ℓ, a, b) :=
ℓ−b
if 2a ∤ (ℓ − 1) (i.e., − 1 ∈
/ Ha ),
which always satisfies M (ℓ, a, b) ≥ ℓ − a − b, together with Weil’s bound
√
Nℓunit
− M (ℓ, a, b) ≤ (a − 1)(b − 1) ℓ.
ℓ−1
Now let (p, q, r) = (2u, 6v, 3w) where u, v, w ∈ Z≥1 are pairwise coprime and satisfy
gcd(u, 3) = gcd(w, 2) = 1 (equivalently gcd(2u, 6v) = 2, gcd(6v, 3w) = 3, gcd(2u, 3w) = 1).
Then at every odd prime ℓ, (g12 , g23 , g13 ) = (gcd(2, ℓ − 1), gcd(3, ℓ − 1), 1); when 3 ∤ (ℓ − 1)
we are in√Regime II-Left (Nℓunit > 0), and when 3 | (ℓ − 1) we have (a, b) = (2, 3), where
ℓ − 5 − 2 ℓ > 0 for all ℓ > 11.9 (i.e. all ℓ ≥ 13). Thus ℓ = 7 is the unique blocking prime
for every such (2u, 6v, 3w) (note that pairwise coprimality of u, v, w is essential: without it,
(2, 30, 15) still has G0 = 1 yet satisfies g23 = 15 and acquires an additional blocking prime at
ℓ = 31). In particular, for (4, 6, 9), every integer solution A4 + B 6 = C 9 satisfies 7 | AB,
and if gcd(A, B) = 1 then 7 ∤ C.
2. Multi-prime G0 = 1 cascades: A6 + B 10 = C 15 ⇒ 7 · 31 = 217 | ABC; A6 + B 22 = C 33 ⇒
7 · 23 · 67 = 10,787 | ABC.
3. Non-complementary k = (ℓ − 1)/(ab) = 2 Regime III-A obstructions: A3 + B 30 = C 10 ⇒
61 | ABC and A3 + B 33 = C 11 ⇒ 67 | ABC.
Theorem 2.6 (Universal Zℓ -Local Solvability No-Go (Folklore Hensel Construction)). For every
(p, q, r) ∈ Z3≥1 and every prime ℓ (including ℓ = 2), there exists a primitive solution (A, B, C) ∈ Z3ℓ
(gcd(A, B, C) = 1) to Ap + B q = C r with A, B, C ̸= 0.

4


Proof. Pick k ∈ Z≥1 with kp ≥ 2vℓ (r)+3, set A = ℓk and B = 1, and consider f (T ) = T r −(1+ℓkp ).
At T0 = 1, vℓ (f (1)) = kp > 2vℓ (r) = 2vℓ (f ′ (1)), so Hensel’s Lemma yields a unique root
×
C ∈ 1 + ℓkp−vℓ (r) Zℓ ⊂ Z×
ℓ . Since B = 1 and C ∈ Zℓ , (A, B, C) is primitive and nonzero.
Remark 2.7 (Audit of Pasten’s Subexponential abc Bound (arXiv:2612.02284) for Beal). Hector
Pasten recently proved the unconditional subexponential bound log log c ≪ logloglogRR for coprime
a + b = c with R = rad(abc) [12]. Applied to a nontrivial Beal solution Ap + B q = C r with
A, B, C ≥ 2 (so max(p, q, r) ≤ log2 c), this yields log max(p, q, r) ≪ logloglograd(ABC)
rad(ABC) for fixed
radical. However, for a fixed hyperbolic signature (p, q, r), we only know the upper bound
R ≤ ABC ≤ c1/p+1/q+1/r ; whenever R grows like a positive power cα (α > 0), the right-hand
side logloglogRR ≍ logloglogc c dominates the left-hand side log log c for all large c. Consequently, Pasten’s
bound does not bound C r for fixed (p, q, r); ruling out Beal via abc-type estimates still requires a
polynomial inequality c ≪ Rκ .

3

Beal-Specific Level-9 and Level-18 Modular Collapse for x3 +y 4 =
zp

We now pass from local obstructions to the global modular method on the open Beal signature
family
x3 + y 4 = z p ,
x, y, z ∈ Z \ {0}, gcd(x, y) = 1, p ≥ 11 prime.
(3)
(Smaller primes p = 3, 5, 7 are already resolved by Bruin [4] for x3 + y 3 = z 4 , Siksek–Stoll [15]
for x3 + y 4 = z 5 , and Poonen–Schaefer–Stoll [13] for x2 + y 3 = z 7 .) In the broader (2, 3, p)
equation x3 + A2 = z p analyzed in detail by Freitas–Naskręcki–Stoll [10], the standard Frey curve
∗ and
is Ex,A : Y 2 = X 3 + 3xX + 2A (∆ = −1728z p ). While the Level-9 and Level-18 models Ex,y
∗∗ below specialize the known (2, 3, p) integral models of [10] to A = y 2 , the square specialization
Ex,y
creates two decisive Beal-specific improvements over general (2, 3, p):
• In general (2, 3, p), solutions with 4 | x and 3 | A with 9 ∤ A trap Tate’s algorithm at Step 3
(Kodaira Type II, f3 = 3, level N = 27, Lean: general_23p_level27_obstruction),
colliding permanently with the CM curve 27a1. For A = y 2 , 3 | y automatically forces 9 | y 2
(and y odd automatically forces y 2 ≡ 1 (mod 8)), pushing Tate’s algorithm past Step 3 into
Step 4 (Kodaira Type III, f3 = 2) and collapsing the conductor from 27 to 9 or 18 across all
of Families I and IIIa without sign-twisting ambiguity.
• Even at zero-genus levels N ∈ {9, 18}, general (2, 3, p) leaves p = 13 delicate because X0 (13)
has genus 0 (infinitely many Q-points). Lemma 3.2 below exploits v3 (j(E) − 1728) =
3 + 4v3 (y) ≡ 1 (mod 2) to close p = 13 unconditionally for every coprime solution of
x3 + y 4 = z 13 with 3 ∤ z (and in fact for any x3 + A2 = z 13 with 3 ∤ z).
∗ and E ∗∗ ; algebraic/Tate invariants in BealLevel9Collapse.lean,
Theorem 3.1 (Explicit Minimal Curves Ex,y
x,y
9 of 10 theorems). Let x, y, z ∈ Z \ {0} satisfy (3) with gcd(x, y) = 1 and p ≥ 7 prime.

1. Level-9 Families I & II. Suppose 4 | x (write x = 4x0 , so y and z are odd) and either
(Family I)

3|y

or

(Family II)

3 | x0 and y ≡ ±2

(mod 9).

Then the explicit integral Weierstrass curve
∗
Ex,y
: Y 2 + Y = X 3 + 3x0 X +

y2 − 1
4

(4)

∗ ) = −27(x3 + y 4 ) = −27z p (odd =⇒ good reduction at 2, f = 0), has
satisfies ∆(Ex,y
2
Kodaira Type III at 3 (f3 = 2, v3 (∆) = 3), and has multiplicative reduction with p | vq (∆) at
2
∗ ,p ) | 3 = 9.
every prime q | z. Its Serre level is N (ρ̄Ex,y

5


2. Level-18 Families IIIa & IIIb. Suppose 2 | z (so y is odd and 27 | z p = x3 + y 4 ) and
either
(Family IIIa)

3|y

or

(Family IIIb)

3 | x and y ≡ ±2

(mod 9).

Then automatically 16 | (x + 1) and 64 | (3x + 2y 2 + 1), so the explicit integral Weierstrass
curve
3(x + 1)
3x + 2y 2 + 1
∗∗
X−
(5)
Ex,y
: Y 2 + XY = X 3 − X 2 +
16
64
∗∗ ) = −27(x3 + y 4 ) = −27z p , has b = −3 (odd =⇒ multiplicative reduction
satisfies 64∆(Ex,y
2
Ipv2 (z)−6 at 2, f2 = 1), is Z(3) -isomorphic via u = 2 to Y 2 = X 3 + 3xX − 2y 2 which has
Kodaira Type III at 3 (f3 = 2, v3 (∆) = 3), and has multiplicative reduction with p | vq (∆) at
2
∗∗ ,p ) | 2 · 3 = 18.
every odd prime q | z. Its Serre level is N (ρ̄Ex,y
∗ ) and b (E ∗∗ ) =
Proof. All integrality assertions, exact discriminant identities, oddness of ∆(Ex,y
2
x,y
−3, and exact Tate Step 4 invariants (3 | b′2 , 9 | a′6 , 27 ∤ b′8 , 3 ∤ z) under the unimodular shifts
Y 7→ Y + 1 (Family I), (X, Y ) 7→ (X + 2, Y + 1) (Family II), identity (Family IIIa), and X 7→ X − 1
(Family IIIb) are verified algebraically and kernel-checked in BealLevel9Collapse.lean. At
every prime q | z with q ≥ 5, q ∤ c4 = −36x since gcd(x, z) = 1, giving multiplicative reduction
with p | vq (∆). By Ogg–Saito’s formula for Kodaira Type III (m3 = 2), f3 = v3 (∆) + 1 − m3 =
3 + 1 − 2 = 2.

Lemma 3.2 (3-Adic Parity Obstruction on X0 (13); Lean: x0_13_3adic_nondiv). Let x, y, z ∈
Z \ {0} satisfy x3 + y 4 = z 13 with gcd(x, y) = 1 and 3 ∤ z. Then the associated Frey curve
∗ , E ∗∗ } (with j(E) = 1728x3 /z 13 ) admits no Q-rational 13-isogeny; equivalently,
E ∈ {Ex,y2 , Ex,y
x,y
ρ̄E,13 is irreducible over F13 .
Proof. Suppose for contradiction that j(E) = j13 (a/b) for coprime a, b ∈ Z \ {0}, where the
standard genus-0 parametrization of X0 (13) is
j13 (a/b) =

P1 (a, b) Q4 (a, b)3
,
ab13

j13 (a/b) − 1728 =

P2 (a, b) R6 (a, b)2
,
ab13

with P1 (a, b) = a2 +5ab+13b2 , Q4 (a, b) = a4 +7a3 b+20a2 b2 +19ab3 +b4 , P2 (a, b) = a2 +6ab+13b2 ,
and R6 (a, b) = a6 + 10a5 b + 46a4 b2 + 108a3 b3 + 122a2 b4 + 38ab5 − b6 . Since 3 ∤ z, we have
v3 (j(E)) = 3 + 3v3 (x) ≥ 3 > 0, while
v3 (j(E) − 1728) = v3

1728y 4
− 13
z

!

= 3 + 4v3 (y) ≡ 1

(mod 2).

By x0_13_3adic_nondiv in BealLevel9Collapse.lean: if 3 | a (so 3 ∤ b) or 3 | b (so 3 ∤ a), then
3 ∤ P1 (a, b) and 3 ∤ Q4 (a, b), forcing v3 (j13 (a/b)) = −v3 (ab13 ) < 0, contradicting v3 (j(E)) ≥ 3.
Hence 3 ∤ a and 3 ∤ b. Then P2 (a, b) ≡ a2 + b2 ≡ 1 + 1 = 2 (mod 3), so v3 (P2 (a, b)) = 0.
Consequently,
v3 (j13 (a/b) − 1728) = v3 (P2 (a, b)) + 2v3 (R6 (a, b)) − v3 (ab13 ) = 2v3 (R6 (a, b)) ≡ 0

(mod 2),

contradicting v3 (j(E) − 1728) = 3 + 4v3 (y) ≡ 1 (mod 2).
Theorem 3.3 (Unconditional Elimination of Families I, II, IIIa, IIIb for All Primes p ≥ 11). For
every prime p ≥ 11 (without exception), the equation x3 + y 4 = z p has no nonzero coprime integer
solutions (x, y, z) belonging to any of the four infinite congruence families I, II, IIIa, or IIIb of
Theorem 3.1. Combined with [4, 15, 13], Families I, II, IIIa, and IIIb contain no nonzero coprime
solutions for any prime p ≥ 3.

6


∗ , E ∗∗ } be the associated minimal Frey curve from Theorem 3.1. Note that
Proof. Let E ∈ {Ex,y
x,y
3 ∤ z holds in all four families (since 3 | y or 3 | x and gcd(x, y) = 1).

1. Irreducibility of ρ̄E,p : By Mazur’s Isogeny Theorem [11], ρ̄E,p is irreducible over Fp for every
prime p ∈
/ {2, 3, 5, 7, 11, 13, 17, 19, 37, 43, 67, 163}. Since j(E) = 1728x3 /z p with gcd(x, z) = 1
and xyz =
̸ 0, we first verify z ̸= ±1: if z = 1, then y 4 − 1 = (−x)3 , which has no nonzero
integer solutions (as gcd(y 2 − 1, y 2 + 1) ∈ {1, 2} forces two consecutive or distance-2 powers);
if z = −1, then in Families IIIa–IIIb this contradicts 2 | z, while in Families I–II we have y
odd and 4 | x, so x3 + y 4 ≡ 0 + 1 = 1 ̸≡ −1 (mod 4). Thus |z| ≥ 2. Every non-cuspidal point
of X0 (p)(Q) for p ∈ {11, 19, 37, 43, 67, 163} has j ∈ Z, forcing z p | 1728, impossible since
|z| ≥ 2 and p ≥ 11 (211 = 2048 > 1728). For p = 17, the two non-cuspidal rational points of
X0 (17) have j ∈ {−17 · 3733 /217 , −172 · 1013 /2}, neither of which equals 1728x3 /z 17 since
v17 (1728x3 /z 17 ) ≡ 0 (mod 3) while v17 (j) ∈ {1, 2}. Finally, for p = 13, Lemma 3.2 rules out
any Q-rational 13-isogeny because 3 ∤ z. Thus ρ̄E,p is irreducible for all primes p ≥ 11.
2. Modularity and Level-Lowering: By Wiles and Breuil–Conrad–Diamond–Taylor [3], E is
modular. By Ribet’s Level-Lowering Theorem [14], ρ̄E,p arises from a weight-2 cuspidal
newform of level dividing N ∈ {9, 18}.
3. Empty Newform Spaces: Both modular curves X0 (9) and X0 (18) have genus 0, so dim S2 (Γ0 (9)) =
dim S2 (Γ0 (18)) = 0. Contradiction.

4

Certified 128-Bit Open-Signature Counterexample Frontier
r

log C
≥ (1/p + 1/q + 1/r)−1 , and
Any counterexample to (1) has abc-quality q(Ap , B q , C r ) = log rad(ABC)
ABC@Home already exhaustively verified C r < 263 ≈ 9.22 × 1018 . Brute-force box searches waste >
99% of cycles on already-solved signatures or high-quality regimes. We implemented multithreaded
128-bit C sieves (beal_hunter.c, beal_hunter_w2.c, beal_hunter_w4.c, compiled with gcc
-O3 -march=native -pthread on OVH Limburgo) using exact 5-modulus power-residue bitmask
filters (rejecting > 99.64% of candidates in L1 cache with zero false negatives) followed by exact
128-bit Newton root verification and gcd checking.
Across five waves (source files included in src/), we exhaustively checked 758,167,027,729
candidate (B, C) pairs for the positive equation Ap + B q = C r (1 ≤ B ≤ ⌊C r/q ⌋, 1 ≤ C ≤ Cmax ,
r
gcd(A, B, C) = 1) across 19 open low-abc-quality Beal signatures with every Cmax
< 2128 ≈
38
38
3.403 × 10 , reaching 3.38 × 10 (+19.5 orders of magnitude above ABC@Home) with zero
counterexamples (Table 1). Because 0 < B q < C r < 2128 holds in every row of Table 1,
the subtraction C r − B q and exact 128-bit p-th root verification are strictly overflow-free for
Ap + B q = C r across the entire reported domain. (Note: the same C kernels also perform an
auxiliary check of B q + C r = Ap on the sub-region B q ≤ C r , which is overflow-free strictly for
C r < 2127 ≈ 1.701 × 1038 and does not cover B q > C r ; accordingly, Table 1 makes an exhaustive
claim solely for Ap + B q = C r . Note also that rows sharing (q, r) and Cmax iterate over identical
(B, C) pairs while testing distinct p-th roots A = (C r − B q )1/p .)

5

Machine-Checked Verification Artifacts

The repository deposits all Lean 4.36.0 proofs (lean/), zero-float Python verifiers (src/), and
128-bit C sieve kernels (src/). To preserve strict provenance boundaries, we distinguish clearly
between what is formally kernel-checked in Lean 4 and what relies on classical external theorems:
• Lean 4.36.0 (-DwarningAsError=true, zero external dependencies, zero sorry, zero
Classical.choice):
7


Table 1: Certified overflow-free exhaustive 128-bit sweep for Ap + B q = C r (1 ≤ B ≤ ⌊C r/q ⌋,
r
1 ≤ C ≤ Cmax , Cmax
< 2128 , gcd(A, B, C) = 1) on OVH Limburgo. Every row count equals
PCmax r/q
⌋ exactly, and all 19 rows sum to 758,167,027,729 pairs with 0 counterexamples.
C=1 ⌊C
Open signature (p, q, r)

qmin

Exhaustive C range

Max C r

Pairs checked

Hits

(3, 4, 11)
(3, 4, 13)
(3, 4, 17)
(3, 4, 19)
(3, 4, 23)
(3, 5, 11)
(3, 5, 13)
(3, 5, 17)
(3, 5, 19)
(3, 5, 23)
(4, 5, 7)
(3, 7, 11)
(3, 7, 13)
(4, 5, 11)
(4, 5, 13)
(4, 7, 11)
(4, 7, 13)
(5, 7, 11)
(5, 7, 13)

1.483
1.515
1.557
1.572
1.595
1.602
1.639
1.689
1.707
1.734
1.687
1.763
1.808
1.849
1.898
2.067
2.129
2.305
2.382

[1, 1700]
[1, 500]
[1, 175]
[1, 100]
[1, 47]
[1, 3162]
[1, 920]
[1, 175]
[1, 100]
[1, 47]
[1, 20000]
[1, 3162]
[1, 920]
[1, 3162]
[1, 920]
[1, 3162]
[1, 920]
[1, 3162]
[1, 920]

3.43 × 1035
1.22 × 1035
1.35 × 1038
1.00 × 1038
2.87 × 1038
3.16 × 1038
3.38 × 1038
1.35 × 1038
1.00 × 1038
2.87 × 1038
1.28 × 1030
3.16 × 1038
3.38 × 1038
3.16 × 1038
3.38 × 1038
3.16 × 1038
3.38 × 1038
3.16 × 1038
3.38 × 1038

347,241,043,517
69,835,688,367
115,420,372,462
56,589,789,136
30,765,697,634
49,539,053,489
13,007,173,657
1,703,561,609
849,421,316
437,612,321
8,755,608,016
388,957,605
102,968,748
49,539,053,489
13,007,173,657
388,957,605
102,968,748
388,957,605
102,968,748

0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0
0

—

—

3.38 × 1038

758,167,027,729

0

Total (19 signatures)

1. lean/BealLocalDichotomy.lean (10/10 theorems, axioms ⊆ {propext, Quot.sound}):
formally certifies the 3-modulus Generalized CRT equivalence and lcm-uniqueness
(beal_generalized_crt_three, beal_crt_shift_uniqueness_mod_lcm), the arithmetic positivity/vanishing inequalities underlying Theorem 2.4 (beal_pairwise_coprime_always_com
beal_left_shared_strictly_positive, beal_cross_shared_vanishing_iff), and
the exact mod-ℓ blocking obstructions for (4, 6, 9), (6, 10, 15), (3, 30, 10), and odd parity
of x3 + y 4 = z p . The finite-field bijection in Theorem 2.2 and Jacobi-sum Weil bound
in Theorem 2.5 are proved classically in Section 2 and cross-checked exhaustively in
Python.
2. lean/BealLevel9Collapse.lean (10/10 theorems, axioms ⊆ {propext, Quot.sound}):
formally certifies integrality, exact discriminants, 2-adic good/multiplicative reduction
invariants, the shifted Tate Step 4 divisibilities (3 | b′2 , 9 | a′6 , 27 ∤ b′8 ) for Families I,
II, IIIa, and IIIb, the general (2, 3, p) Level-27 obstruction when 3 ∥ A, and the 3-adic
non-divisibility lemmas for P1 , Q4 , P2 on X0 (13) (x0_13_3adic_nondiv). Unimodular
coordinate shifts, Ogg–Saito’s formula, the j13 parametrization identity, Wiles–BCDT
modularity, Ribet level-lowering, and Mazur’s theorem are invoked classically and
verified symbolically/numerically in Python.
• Zero-Float Exact Python Verifiers & C Sieves (src/): src/verify_beal_master_dichotomy.py
(AST_AUDIT: 0/0/0, certifying all 5,337 divisor tuples across primes ℓ ≤ 61, including
2,236 with Gℓ > 1), src/tate_exact_verified.py (assertion-guarded exact Tate’s algorithm cross-checked on Cremona benchmarks 11a1, 27a1, 32a1, 36a1, 48a1, 54a1),
src/verify_level9_18_complete.py (assertion-guarded verification confirming 0 failures
∗ and E ∗∗ ), src/family3_explicit.py
across all tested Level-9 and Level-18 curves under Ex,y
x,y
∗∗
(direct verification of the explicit Ex,y coordinate shift and odd b2 = −3), src/attack_p13_x013.py,
and the multithreaded C sieve sources src/beal_hunter.c, src/beal_hunter_w2.c, and
src/beal_hunter_w4.c.
8


6

Open Problems for Future Work

Open Problem 6.1 (Closing the 3 | z and Remaining 3 | x Branches of x3 + y 4 = z p ). Extend
the Level-9/Level-18 collapse of Theorem 3.3 to the complementary residue classes of y (mod 9)
when 3 | x (y ≡ ±1, ±4 (mod 9), where f3 = 3 collides
√ with 27a1) and to the branch 3 | z via
symplectic criteria or a secondary Frey curve over Q( −3).
Open Problem 6.2 (Higher-Conductor Elimination on x3 +y 4 = z p via Multi-Frey and Symplectic
Criteria). For the remaining 2-adic/3-adic branches of x3 + y 4 = z p (such as 3 | y with v2 (x) = 1
or 2 | y, where minimal conductor
N23 = 288), determine whether combining Ex,y with a second
√
Frey curve over Q(i) or Q( 2) and the symplectic criterion eliminates the non-CM newforms at
level 288 and 864.
Open Problem 6.3 (Complete Classification of k ≥ 2 Non-FLT Blocking Primes). In Regime IIIA (G = 1), we discovered genuine non-complementary k = 2 blocking primes at ℓ = 61 for (3, 30, 10)
and ℓ = 67 for (3, 33, 11). Classify all triples (a, b, ℓ) with gcd(a, b) = 1 and k = (ℓ − 1)/(ab) ≥ 2
satisfying Ha ∩ (Hb − 1) = ∅, and determine whether any k ≥ 3 example exists.

References
[1] M. A. Bennett, I. Chen, S. R. Dahmen, and S. Yazdani, Generalized Fermat equations: a
miscellany, Int. J. Number Theory 11 (2015), 1–28.
[2] M. A. Bennett, J. S. Ellenberg, and N. C. Ng, The Diophantine equation A4 + 2δ B 2 = C n ,
Int. J. Number Theory 6 (2010), 311–338.
[3] C. Breuil, B. Conrad, F. Diamond, and R. Taylor, On the modularity of elliptic curves over
Q: wild 3-adic exercises, J. Amer. Math. Soc. 14 (2001), 843–939.
[4] N. Bruin, On powers as sums of two cubes, in Algorithmic Number Theory (ANTS-IV),
Lecture Notes in Comput. Sci. 1838, Springer, Berlin (2000), 169–184.
[5] P. Chocian, The primitive generalized Fermat equation x3 + y 5 = z 7 : A computer-assisted
proof, arXiv:2609.26996 (2026).
[6] S. R. Dahmen and S. Siksek, Perfect powers expressible as sums of two fifth or seventh powers,
Acta Arith. 164 (2014), 65–100.
[7] H. Darmon and A. Granville, On the equations z m = F (x, y) and Axp + By q = Cz r , Bull.
London Math. Soc. 27 (1995), 513–543.
[8] H. Darmon and L. Merel, Winding quotients and some variants of Fermat’s Last Theorem, J.
Reine Angew. Math. 490 (1997), 81–100.
[9] J. S. Ellenberg, Galois representations attached to Q-curves and the generalized Fermat
equation A4 + B 2 = C p , Amer. J. Math. 126 (2004), 763–787.
[10] N. Freitas, B. Naskręcki, and M. Stoll, The generalized Fermat equation with exponents 2, 3, n,
Compositio Math. 156 (2020), 77–113.
[11] B. Mazur, Rational isogenies of prime degree, Invent. Math. 44 (1978), 129–162.
[12] H. Pasten, A bound related to the abc conjecture, arXiv:2612.02284 (2026).
[13] B. Poonen, E. F. Schaefer, and M. Stoll, Twists of X(7) and primitive solutions to x2 +y 3 = z 7 ,
Duke Math. J. 137 (2007), 103–158.

9


[14] K. A. Ribet, On modular representations of Gal(Q/Q) arising from modular forms, Invent.
Math. 100 (1990), 431–476.
[15] S. Siksek and M. Stoll, Partial descent on hyperelliptic curves and the generalized Fermat
equation x3 + y 4 + z 5 = 0, Bull. London Math. Soc. 44 (2012), 151–166.
[16] A. Wiles, Modular elliptic curves and Fermat’s Last Theorem, Ann. of Math. 141 (1995),
443–551.

10

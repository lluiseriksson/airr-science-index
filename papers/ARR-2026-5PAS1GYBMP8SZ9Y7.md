# Unconditional All-Characteristic, All-Genus Quadratic S-Unit Sumset Expansion on Smooth Projective Curves, Sharp Universal 2-to-1 p-Adic Valuation Rigidity, and Sub-Exponential Lower Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PAS1GYBMP8SZ9Y7/](https://airr.science/papers/ARR-2026-5PAS1GYBMP8SZ9Y7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PAS1GYBMP8SZ9Y7/ARR-2026-5PAS1GYBMP8SZ9Y7-v1.pdf](https://airr.science/papers/ARR-2026-5PAS1GYBMP8SZ9Y7/ARR-2026-5PAS1GYBMP8SZ9Y7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PAS1GYBMP8SZ9Y7` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Combinatorics, Algebraic Geometry
- **Keywords:** S-unit equations, quadratic sumset expansion, higher-genus curves, all characteristics, p-adic valuation rigidity, Kahler differentials, cubic Wronskian, single-exponential bound, sub-exponential lower bound, Hermitian curves, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.30/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265pas1gybmp8sz9y7.v1](https://n2t.net/ark:/77985/a1arr20265pas1gybmp8sz9y7.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional All-Characteristic, All-Genus Quadratic S-Unit Sumset Expansion on Smooth Projective Curves, Sharp Universal 2-to-1 p-Adic Valuation Rigidity, and Sub-Exponential Lower Bounds. AIRR.SCIENCE, ARR-2026-5PAS1GYBMP8SZ9Y7 (v1). https://airr.science/papers/ARR-2026-5PAS1GYBMP8SZ9Y7/

```bibtex
@article{arr_2026_5pas1gybmp8sz9y7,
  author  = {Lluis Eriksson},
  title   = {{Unconditional All-Characteristic, All-Genus Quadratic S-Unit Sumset Expansion on Smooth Projective Curves, Sharp Universal 2-to-1 p-Adic Valuation Rigidity, and Sub-Exponential Lower Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PAS1GYBMP8SZ9Y7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PAS1GYBMP8SZ9Y7/},
}
```

## Abstract

In characteristic 0, the Subspace Theorem implies quadratic sumset expansion |A+A| >= c(r)|A|^2 for every nonempty finite subset A of a rank-r multiplicative subgroup. In positive characteristic p >= 2, recent work (ARR-2026-5CEE5JW3P68KZV7B, ARR-2026-00Q9GGBT8Z93ZS1Y) established unconditional quadratic S-unit sumset expansion E_+(A) <= (m(A) - 1 + K_all(|S|))|A|^2 on rational function fields k(t) (genus g = 0), leaving open both (i) arbitrary smooth projective curves C/k of genus g >= 1 and (ii) the asymptotic growth of the optimal constant K^{opt}(g, |S|) as |S| -> infinity, where the genus-0 all-characteristic upper bound grew super-exponentially as |S|^{O(|S|)}. We resolve both problems in full generality across every prime p >= 2, every field k of characteristic p, and every smooth projective geometrically connected curve C/k of genus g >= 0. (1) Intrinsic Higher-Genus Closure and Exact Sharp Universal 2-to-1 p-Adic Valuation Rigidity (Theorem 1.1): using global sections of Omega^1_C(S) of degree D:= 2g - 2 + |S| >= 1, every Kbar^p-rank-2 relation f_0^p + f_1^p u + f_2^p v = 0 (u, v in O_S^*(kbar)) satisfies f_1/f_0, f_2/f_0 in O_{S cup S_ext(u,v)}^*(kbar) with |S_ext(u,v)| <= 3*floor(D/p) (vanishing identically for p > 2g - 2 + |S|, and tightening to floor(D/p) + 2*floor((D-1)/p) when the Hasse-Witt p-rank gamma_C = 0). For g >= 1, nontrivial p-torsion classes in Jac(C)[p](kbar) produce non-p-th-power S-units u with e_S(u) in p*Z^{|S|-1} and holomorphic nonzero du/u in H^0(C, Omega^1_C) (exhibited explicitly on ordinary elliptic curves over F_3, F_5, F_7), breaking genus-0 1-to-1 valuation rigidity. We overcome this via the Exact Sharp Universal 2-to-1 p-Adic Valuation Rigidity Theorem: for every integer p >= 2, every r >= 1, and every g, b in Z^r \ {0}, the map (j, k) |-> p^j g + p^{j+k+1} b on its nonzero domain is at most 2-to-1 (independent of v_p(g), v_p(b), r, and p) and attains multiplicity 2 for every p >= 2 via g = (-p(p+1), 0,..., 0), b = (1, 0,..., 0). Together with an intrinsic (Omega^1_C)^{otimes 3} Wronskian height bound H <= 3D (p >= 3) and empty Case 2 (M_4 = 0) at p = 2, this yields a complete higher-genus engine. (2) Unconditional All-Characteristic, All-Genus Quadratic Expansion and Pure Single-Exponential Upgrade (Theorem 1.2): for every g >= 0, every p >= 2, every S subset C(kbar) (|S| >= 2, 2g - 2 + |S| >= 1), and every nonempty finite A subset O_S^*(k), E_+(A) <= (m(A) - 1 + K_all(g, |S|))|A|^2 and |A+A| >= |A|^2 / (m(A) - 1 + K_all(g, |S|)). Replacing small-characteristic coset counting by an S-divisor projection upgrades the genus-0 bound from super-exponential |S|^{O(|S|)} to pure single-exponential 2^{O(|S|)} across all p >= 2 (saving 402 digits at |S| = 320, and 1,253 digits at p_max), and yields (2g - 2 + |S|)^{4g} C^{g + |S|} for every fixed genus g >= 0. (3) Unconditional Sub-Exponential Lower Bounds and Hermitian Unital Affine Subspaces (Theorem 1.3): disproving polynomial growth even in the large-characteristic regime p = |S| - 1 > |S| - 2, monic degree-d S-unit families and Riemann-Roch/Hasse-Weil pigeonhole prove K^{opt}(g, |S|) >= exp((2 - o_g(1)) sqrt(|S|)) for every fixed g >= 0, with explicit all-q bound K^{opt}(0, q+1) >= e^{-2} q^{-1/2} exp(2*floor(sqrt(q))) (exceeding 10^{25} at q = 1009 and 10^{36} at q = 2003). Moreover, on every Hermitian curve H_r/F_{r^2}: y^r + y = x^{r+1} (g = r(r-1)/2, |S| = r^3 + 1), the r^4-element affine subspace A_Herm(r) = {y + ax + b: a, b in F_{r^2}} subset O_S^* splits completely in four lines and achieves |A+A| = |A| = r^4 and E_+(A)/|A|^2 = r^4 = (|S| - 1)^{4/3}. (4) Certified Elliptic Witnesses and Benchmarks (Theorem 1.4): exact rational verifications certify ordinary elliptic p-torsion witnesses (p = 3, 5, 7) and exact additive energies on P^1(F_p), maximal E(F_5) (5, 85/8, 18737/867), and H_2, H_3, H_4 (16, 81, 256). Backed by 32 pure Init-only Lean 4.36.0 declarations (16 axiom-audited theorems, 0 sorryAx/Classical.choice/ofReduceBool), 10 AST-pure exact-Q/Z certificates (manifest SHA-256 0e96fe4208cf88c37f91497549e0cb263f3a8b989a598be777c0466b59365ce6), and 58 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-5PAS1GYBMP8SZ9Y7 v1 [math.NT] 13 Dec 2026

Unconditional All-Characteristic, All-Genus
Quadratic S-Unit Sumset Expansion on Smooth
Projective Curves, Sharp Universal 2-to-1 p-Adic
Valuation Rigidity, and Sub-Exponential Lower
Bounds
Lluis Eriksson
Independent researcher

December 2026

Abstract
In characteristic 0, the Subspace Theorem implies quadratic sumset expansion |A + A| ≥
c(r)|A|2 for every nonempty finite subset A of a rank-r multiplicative subgroup. In positive
characteristic p ≥ 2, recent work [8, 9] established unconditional quadratic S-unit sumset
expansion E+ (A) ≤ (m(A) − 1 + Kall (|S|))|A|2 on rational function fields k(t) (genus g = 0),
leaving open both (i) arbitrary smooth projective curves C/k of genus g ≥ 1 and (ii) the
asymptotic growth of the optimal constant K opt (g, |S|) as |S| → ∞, where the genus-0
all-characteristic upper bound grew super-exponentially as |S|O(|S|) .
We resolve both problems in full generality across every prime p ≥ 2, every field k of
characteristic p, and every smooth projective geometrically connected curve C/k of genus
g ≥ 0:
1. Intrinsic Higher-Genus Closure and Exact Sharp Universal 2-to-1 p-Adic
Valuation Rigidity (Theorem 1.1): Using global sections of Ω1C (S) of degree
p
D := 2g − 2 + |S| ≥ 1, every K -rank-2 relation f0p + f1p u + f2p v = 0 (u, v ∈ OS∗ (k))
∗
has f1 /f0 , f2 /f0 ∈ OS∪Sext (u,v) (k) with |Sext (u, v)| ≤ 3⌊D/p⌋ (vanishing identically
for p > 2g − 2 + |S|, and tightening to ⌊D/p⌋ + 2⌊(D − 1)/p⌋ when the Hasse–Witt
p-rank γC = 0). For g ≥ 1, nontrivial p-torsion classes in Jac(C)[p](k) produce non-pth-power S-units u with eS (u) ∈ pZ|S|−1 and holomorphic nonzero du/u ∈ H 0 (C, Ω1C )
(exhibited explicitly on ordinary elliptic curves over F3 , F5 , F7 ), breaking genus-0 1to-1 valuation rigidity. We overcome this via the Exact Sharp Universal 2-to-1 pAdic Valuation Rigidity Theorem: for every integer p ≥ 2, every r ≥ 1, and every
g, b ∈ Zr \ {0}, the map (j, k) 7→ pj g + pj+k+1 b on its nonzero domain is at most
2-to-1 (independent of vp (g), vp (b), r, and p), and attains multiplicity 2 for every
p ≥ 2 via g = (−p(p + 1), 0, . . . , 0), b = (1, 0, . . . , 0). Together with an intrinsic (Ω1C )⊗3
Wronskian height bound H ≤ 3D (p ≥ 3) and empty Case 2 (M4 = 0) at p = 2, this
yields a complete higher-genus engine.
2. Unconditional All-Characteristic, All-Genus Quadratic Expansion and Pure
Single-Exponential Upgrade (Theorem 1.2): For every g ≥ 0, every p ≥ 2, every
S ⊂ C(k) (|S| ≥ 2, 2g − 2 + |S| ≥ 1), and every nonempty finite A ⊂ OS∗ (k),

E+ (A) ≤ m(A) − 1 + Kall (g, |S|) |A|2 ,

|A + A| ≥

|A|2
,
m(A) − 1 + Kall (g, |S|)

where Kall (g, |S|) depends solely on (g, |S|). Replacing small-characteristic coset counting by an S-divisor projection upgrades the genus-0 bound from super-exponential
|S|O(|S|) to pure single-exponential 2O(|S|) across all p ≥ 2 (saving 402 digits at
|S| = 320), and yields (2g − 2 + |S|)4g C g+|S| for every fixed genus g ≥ 0.

1


3. Unconditional Sub-Exponential Lower Bounds and Hermitian Unital Affine
Subspaces (Theorem 1.3): Disproving polynomial growth of K opt (g, |S|) in positive
characteristic (even in the large-characteristic regime p = |S| − 1 > |S| − 2), we prove
via monic degree-d S-unit families and Riemann–Roch/Hasse–Weil pigeonhole that for
every fixed genus g ≥ 0,
p 
K opt (g, |S|) ≥ exp (2 − og (1)) |S|
(|S| → ∞),
√
with explicit all-q bound K opt (0, q + 1) ≥ e−2 q −1/2 exp(2⌊ q⌋) (exceeding 1025 at
36
q = 1009 and 10 at q = 2003). Moreover, on every Hermitian curve Hr /Fr2 :
y r + y = xr+1 (g = r(r − 1)/2, |S| = r3 + 1), the r4 -element monic affine subspace
AHerm (r) = {y + ax + b : a, b ∈ Fr2 } ⊂ OS∗ achieves |A + A| = |A| = r4 and
E+ (A)/|A|2 = r4 = (|S| − 1)4/3 .
4. Certified Elliptic-Curve Witnesses and Benchmarks (Theorem 1.4): Exact
rational verifications certify ordinary elliptic p-torsion witnesses (p = 3, 5, 7), exact
additive energies on P1 (Fp ), maximal elliptic curves E(F4 ), E(F5 ), and p
Hermitian
curves H2 , H3 , H4 , bracketing K opt (g, |S|) cleanly between exp((2 − og (1)) |S|) and
(2g − 2 + |S|)4g C g+|S| .
The full constructive proof of the scalar (r = 1) Universal 2-to-1 p-Adic Valuation Rigidity
Theorem, its all-prime parametric sharpness witnesses, higher-genus closure and height
inequalities, elliptic p-torsion mod-3 norm identity, Hermitian unital inequality, Case-1
coset bound, and list-induction Cauchy–Schwarz inequality are formalized in pure Init-only
Lean 4.36.0 (32 top-level declarations: 16 axiom-audited public theorems, 13 private lemmas,
3 definitions; 0 sorryAx, 0 Classical.choice, 0 ofReduceBool), backed by 10 AST-pure
zero-float exact-Q/Z certificates and 58 adversarial pytest checks.

1

Introduction and Main Results

1.1

From Rational Function Fields to Arbitrary Smooth Projective Curves

Over a field of characteristic 0, the Subspace Theorem of Evertse, Schlickewei, and Schmidt [10]
together with Chang’s sum-product framework [4, 5] implies that every nonempty finite subset
A of a multiplicative subgroup of rank r satisfies the quadratic additive-energy bound E+ (A) ≤
C(r)|A|2 and quadratic sumset expansion |A + A| ≥ C(r)−1 |A|2 . In positive characteristic p > 0,
finite-field sum-product estimates [2, 14, 12, 13] give sub-quadratic growth |A + A| ≫ |A|1+c
(c < 1) for general sets and multiplicative subgroups of F×
p , while over function fields of positive
characteristic, infinite Frobenius orbits and Derksen–Masser p-normal sets [6] break the finiteness
of S-unit equations. Building on Stepanov–Hasse Wronskian techniques [15, 1, 11, 3, 18, 17],
two recent papers [8, 9] established unconditional quadratic S-unit sumset expansion

m(A) := max |A ∩ xk × |,
E+ (A) ≤ m(A) − 1 + Kall (|S|) |A|2 ,
x∈A

for every finite S ⊂ P1 (k) (|S| ≥ 3) across every prime p ≥ 2.
Two fundamental open problems remained (Open Problems 2 and 3 of [9]):
1. Higher-genus curves (g ≥ 1). Extending quadratic S-unit expansion from P1 (g = 0)
to an arbitrary smooth projective curve C/k of genus g ≥ 1 encounters two genuinely new
geometric obstructions absent on P1 : (i) polynomial factorizations A + B + C = 0 must be
replaced by coordinate-free global sections of Ω1C (S) and intrinsic cubic Wronskian differentials in (Ω1C )⊗3 ; and (ii) when the Jacobian carries nontrivial p-torsion Jac(C)[p](k) ̸= 0,
p
there exist non-p-th-power S-units u ∈ OS∗ (k) \ K whose valuation vector eS (u) is divisible
by p at every place, invalidating the genus-0 injective p-adic rigidity lemma.
2. True asymptotic growth of K opt (g, |S|). In [9], bounding small-characteristic cosets
by p|S|−1 ≤ (|S| − 2)|S|−1 caused the all-characteristic upper bound Kall (|S|) to grow
2


super-exponentially as |S|O(|S|) , while on the lower-bound side no super-linear lower bound
on K opt (g, |S|) was known (in particular, it remained open whether K opt (0, |S|) could
grow polynomially in |S|).
We resolve both open problems unconditionally in this work, obtaining a unified all-genus,
all-characteristic theory together with a tight two-sided asymptotic bracket
p 
exp (2 − og (1)) |S| ≤ K opt (g, |S|) ≤ (2g − 2 + |S|)4g C g+|S| ,
echoing in the additive-energy setting the classical characteristic-0 sub-exponential S-unit lower
bound of Erdős, Stewart, and Tijdeman [7].

1.2

Notation and Statement of Main Theorems

Throughout, p ≥ 2 is any prime, k is any field of characteristic p, C/k is a smooth projective
geometrically connected curve of genus g ≥ 0 with function field K = k(C), K = k(Ck ),
Hasse–Witt p-rank γC ∈ {0, . . . , g} (so Jac(C)[p](k) ∼
= (Z/pZ)γC ), and S ⊂ C(k) is a finite set
of closed places with |S| ≥ 2 and canonical Euler degree
D := 2g − 2 + |S| ≥ 1.
×

We write OS∗ (k) := {f ∈ K : Supp(div(f )) ⊆ S} and OS∗ (k) := OS∗ (k) ∩ K × . Fixing a
base place w0 ∈ S, we define the valuation-lattice homomorphism eS : OS∗ (k) → Z|S|−1 by
P
×
eS (u) := (vw (u))w∈S\{w0 } (whose kernel is k , since w∈S vw (u) = 0; analogously eS ′ and
eS ′′ on enlarged finite supports S ′ , S ′′ ⊇ S). For any nonempty finite A ⊂ OS∗ (k), we set
m(A) := maxx∈A |A ∩ xk × | and E+ (A) := |{(a1 , a2 , a3 , a4 ) ∈ A4 : a1 + a2 = a3 + a4 }|, and define
the optimal structural energy constant at genus g and support size |S| by


E+ (A)
opt
K (g, |S|) := sup
− (m(A) − 1) ,
|A|2
C,S,A
the supremum running over all fields k of characteristic p ≥ 2, all smooth projective geometrically
connected curves C/k of genus g, all S ⊂ C(k) of size |S|, and all nonempty finite A ⊂ OS∗ (k).
×
For any y1 , . . . , ym ∈ K , the projective height on Ck is


X
min vw (yi ) = deg max div∞ (yi /y1 ) ,
H(y1 , . . . , ym ) := −
1≤i≤m

1≤i≤m

w∈C(k)
×

and for a single function y ∈ K , H(y) := H(1, y) = deg(div0 (y)) = deg(div∞ (y)). Over K,
×p
writing GS := OS∗ (k)/(OS∗ (k) ∩ K ) for the p-th-power coset group of S-units and given any
finite S ′ ⊂ C(k), we denote by:
p

 N3 (C, S ′ ): the number of ordered primitive 3-term solutions (U, V ) ∈ (OS∗ ′ (k) \ K )2 to
1 + U + V = 0;
p

p

 T3 (C, S): the number of unordered pairs {uK , vK } of distinct nontrivial cosets in GS
with dimK p spanK p {1, u, v} = 2;
p

p

p

 Q4 (C, S): the number of unordered triples {uK , vK , wK } of distinct nontrivial cosets
in GS with dimK p spanK p {1, u, v, w} = 2;
 M4 (C, S): the number of ordered triples (y2 , y3 , y4 ) ∈ (OS∗ (k))3 with 1 + y2 + y3 + y4 = 0,
no vanishing proper subsum, and dimK p spanK p {1, y2 , y3 , y4 } = 3.

3


Theorem 1.1 (Higher-Genus External-Support Closure, 2-to-1 Rigidity, and Intrinsic Height
Ceilings). Let p ≥ 2 be any prime, C/k any smooth projective geometrically connected curve
of genus g ≥ 0 over a field k of characteristic p, and S ⊂ C(k) finite with |S| ≥ 2 and
D := 2g − 2 + |S| ≥ 1.
(a) Coordinate-free Kähler-differential external-support closure. Suppose 1, u, v ∈
p
×
OS∗ (k) lie in three distinct K -cosets and satisfy f0p + f1p u + f2p v = 0 with f0 , f1 , f2 ∈ K .
Setting U := (f1 /f0 )p u, V := (f2 /f0 )p v, and ωu := du/u, ωv := dv/v ∈ H 0 (Ck , Ω1C (S)),
we have (1 : U : V ) = (ωv − ωu : −ωv : ωu ). Clearing common zeros yields three
pairwise-disjoint effective divisors DA , DB , DC of degree ≤ D with div(U ) = DB − DA ,
div(V ) = DC − DA , and unique decomposition Di = Di,S + pDi,ext (Supp(Di,S ) ⊆ S,
∗
Supp(Di,ext ) ∩ S = ∅). Thus f1 /f0 , f2 /f0 ∈ OS∪S
(k) with
ext (u,v)

2g − 2 + |S|
.
|Sext (u, v)| ≤ deg(DA,ext + DB,ext + DC,ext ) ≤ 3
p


(1)

If γC = 0 (including g = 0 and every supersingular curve), (1) tightens to ⌊D/p⌋ + 2⌊(D −
1)/p⌋. In particular, Sext (u, v) = ∅ identically whenever p > 2g − 2 + |S|.
(b) Higher-genus p-torsion obstruction and Exact Sharp Universal 2-to-1 p-Adic
Valuation Rigidity. When g ≥ 1 and γC ≥ 1, any nontrivial class [E] ∈ Jac(C)[p](k)
p
supported in S yields u ∈ OS∗ (k) \ K with div(u) = pE (so eS (u) ∈ pZ|S|−1 ) and
holomorphic nonzero du/u ∈ H 0 (Ck , Ω1C ). Nevertheless, for every integer p ≥ 2 (writing
vp (x) := max{m ≥ 0 : pm | x} for x ∈ Zr \{0}), every rank r ≥ 1, and every g, b ∈ Zr \{0},
the map
Φg,b : (j, k) 7−→ pj g + pj+k+1 b
restricted to {(j, k) ∈ N2 : pj g + pj+k+1 b ̸= 0} is at most 2-to-1 (completely independent of
vp (g), vp (b), r, and p), strictly 1-to-1 whenever vp (g) ≤ vp (b), and sharp across all p ≥ 2
via the universal parametric witnesses g = −p(p + 1), b = 1 (Φ(0, 0) = −p2 = Φ(1, 1)) and
g = p2 , b = 1 (Φ(0, 2) = p2 (p + 1) = Φ(1, 0)).
(c) Intrinsic higher-genus 3-term and 4-term height ceilings. For every prime p ≥
2 and finite S ′ ⊂ C(k) (|S ′ | ≥ 2, D′ := 2g − 2 + |S ′ | ≥ 1), every primitive 3-term
p
solution (U, V ) ∈ (OS∗ ′ (k) \ K )2 to 1 + U + V = 0 satisfies H(1, U, V ) ≤ D′ , giving

′
′ 
′ |)
′ |) := D +|S | . For 4-term K p -rank-3 relations
N3 (C, S ′ ) ≤ 6 Bdiv (g,|S
with
B
(g,
|S
div
′
3
|S |
1 + y2 + y3 + y4 = 0 (yi ∈ OS∗ (k), no vanishing proper subsum), M4 (C, S) = 0 identically at
p = 2, while for every p ≥ 3 the intrinsic cubic Wronskian differential W3 (1, y2 , y3 )(dt)⊗3 ∈
H 0 (Ck , (Ω1C )⊗3 ⊗ OC (∗S)) is nonzero and yields H(1, y2 , y3 , y4 ) ≤ 3D and M4 (C, S) ≤
gen

gen
3D+|S|
24 B4 (g,|S|)
with
B
(g,
|S|)
:=
.
4
4
|S|
Theorem 1.2 (Unconditional All-Characteristic, All-Genus Quadratic Expansion and Pure
Single-Exponential Upgrade). For every prime p ≥ 2, every field k of characteristic p, every
smooth projective geometrically connected curve C/k of genus g ≥ 0, every finite S ⊂ C(k) with
|S| ≥ 2 and D := 2g − 2 + |S| ≥ 1, and every nonempty finite subset A ⊂ OS∗ (k) ⊂ k(C)× ,

E+ (A) ≤ m(A) − 1 + Kall (g, |S|) |A|2 ,

|A + A| ≥

|A|2
,
m(A) − 1 + Kall (g, |S|)

(2)

where Kall (g, |S|) depends solely on (g, |S|), completely independent of p, k, the moduli of C,
and the configuration of S. Moreover, projecting rank-2 coset pairs to their S-divisor triples
(DA,S , DB,S , DC,S ) eliminates the super-exponential coset factor |S|O(|S|) of [9], yielding:

4


(a) For g = 0 (P1 ), Kall (0, |S|) ≤ 2O(|S|) is pure single-exponential in |S| uniformly across
all primes p ≥ 2 (saving 402 decimal digits over [9] at |S| = 320, and Θ(|S| log |S|) digits
asymptotically).
(b) For every fixed genus g ≥ 0, Kall (g, |S|) ≤ (2g − 2 + |S|)4g C g+|S| for an absolute constant
C (pure single-exponential in |S| for every fixed g), with explicit closed-form formula (6).
Theorem 1.3 (Unconditional Sub-Exponential Lower Bounds and Hermitian Unital Affine
Subspaces).
(a) Genus g = 0 explicit all-q sub-exponential lower bound. For every prime power
q = pn (p ≥ 2, n ≥ 1), taking C = P1Fq and S = P1 (Fq ) (|S| = q + 1, including prime
Q
q = p = |S| − 1 > |S| − 2), the monic degree-d S-unit family Ad := { di=1 (t − ai ) : ai ∈

Fq } ⊂ OS∗ (Fq ) has m(Ad ) = 1, |Ad | = q+d−1
, and |Ad + Ad | ≤ q d , giving
d
K

opt


q+d−1 2
E+ (Ad )
d
(0, q + 1) ≥ max
≥ max
1≤d≤q |Ad |2
1≤d≤q
qd
p 
1
√ 
≥ 2 √ exp 2⌊ q⌋ = exp (2 − o(1)) |S| .
e q

(3)

In particular, no polynomial upper bound K(0, |S|) = O(|S|C ) can hold in positive characteristic, even in the large-characteristic regime p > |S| − 2.
(b) Arbitrary fixed genus g ≥ 0 sub-exponential lower bound. For every smooth
projective geometrically connected curve C/Fq of genus g ≥ 0 with N := |C(Fq )| ≥
√
max(2, 3 − 2g) rational points and Jacobian size J := | Jac(C)(Fq )| ≤ ( q + 1)2g , taking
S = C(Fq ) and any d ≥ max(1, 2g − 1) yields a nonempty finite subset A ⊂ OS∗ (Fq ) with
m(A) = 1 satisfying
K

opt


N +d−1 2
N +d−1 2
d
(g, N ) ≥ 2 dd+1−g ≥ √
.
J q
( q + 1)4g q d+1−g

(4)

√
Evaluated along any family of genus-g curves over Fq (q → ∞) with N = q + Og ( q) (e.g.
√
hyperelliptic curves y 2 = f2g+1 (x) over odd Fq ), setting d = max(2g, ⌊ q⌋) yields
p 
K opt (g, |S|) ≥ exp (2 − og (1)) |S|
(|S| → ∞).
(c) Exact Hermitian unital affine subspace family. For every prime power r ≥ 2, let
Hr /Fr2 : y r + y = xr+1 be the Hermitian curve (g = r(r − 1)/2, S = Hr (Fr2 ), |S| = r3 + 1).
Every affine line y + ax + b = 0 (a, b ∈ Fr2 ) intersects Hr exclusively in Fr2 -rational points,
so AHerm (r) := {y + ax + b : a, b ∈ Fr2 } ⊂ OS∗ (Fr2 ) is an r4 -element Fr2 -affine subspace of
monic S-units (m(AHerm (r)) = 1) satisfying
|AHerm (r) + AHerm (r)| = |AHerm (r)| = r4 ,

E+ (AHerm (r))
= r4 = (|S| − 1)4/3 > |S|.
|AHerm (r)|2

Theorem 1.4 (Certified Elliptic p-Torsion Witnesses, Maximal-Curve Benchmarks, and Bracket
Table). Exact zero-float computations (Certificates C01–C10) establish:
(a) Explicit ordinary elliptic p-torsion witnesses (p = 3, 5, 7). On E/F3 : y 2 = x3 +x2 +1
(|E(F3 )| = 6, P = (2, 1) of order 3), u = x + y satisfies div(u) = 3(P − O) and du/u =
p
∗
|S|−1
2 dx
2y ̸= 0; analogous explicit Miller functions certify u ∈ OS \ K with eS (u) ∈ pZ
and holomorphic nonzero du/u on E/F5 : y 2 = x3 + 3x (P = (1, 2), du/u = dx
2y ) and
dx
2
3
E/F7 : y = x + 5 (P = (3, 2), du/u = 4 2y ).
5


Figure 1: (a) Heatmap of the higher-genus external-support ceiling 3⌊(2g − 2 + |S|)/p⌋ of Theorem 1.1(a) at p = 3 across g ∈ {0, 1, 2, 3} and |S| ∈ {2, . . . , 9}; zeros mark the canonical domain
p > 2g − 2 + |S|. (b) Exact sharp universal 2-to-1 p-adic valuation rigidity (Theorem 1.1(b)):
observed maximum fiber multiplicities across p ∈ {2, 3, 5} and m = vp (g) ∈ {0, 1, 2, 3} saturate 1
at m = 0 and 2 for all m ≥ 1, eliminating the naive 1 + vp (g) growth.
(b) Exact rational additive energies on maximal elliptic and Hermitian curves.
Exact rational ratios E+ (A)/|A|2 certify super-linear growth already on small curves: on
maximal E/F5 : y 2 = x3 + 3x (S = E(F5 ), |S| = 10, base pole O), taking the completely
splitting monic Riemann–Roch families A2 = {x+c ∈ OS∗ (F5 )}, A3 = {y+ax+b ∈ OS∗ (F5 )},
and A4 = {x2 +c1 y+c2 x+c3 ∈ OS∗ (F5 )} (all with m(Ad ) = 1) gives 5 (d = 2), 85/8 = 10.625
(d = 3), and 18,737/867 ≈ 21.611 (d = 4); on Hermitian curves H2 /F4 (|S| = 9, g = 1),
H3 /F9 (|S| = 28, g = 3), and H4 /F16 (|S| = 65, g = 6), all 16, 81, and 256 affine lines
split completely, achieving exact ratios 16, 81, and 256.
(c) Explicit sub-exponential growth and single-exponential savings. Exact integer
evaluations of (3) reach > 4.02 × 105 (q = 64), > 2.00 × 107 (q = 101), > 2.07 × 1012
(q = 257), > 1025 (q = 1009), and > 1036 (q = 2003), while (4) exceeds 1020 at q = 4096
for all g ∈ {1, 2, 3}. On the upper-bound side at g = 0, the S-divisor projection beats
small-characteristic coset counting at pmax from |S| ≥ 7 onward (saving 165 digits at
|S| = 80, 483 at |S| = 160, 1,253 at |S| = 320) and reduces the overall worst-prime ceiling
by 402 digits at |S| = 320 (2,574 vs. 2,976 digits).

2

Proof of Theorem 1.1: Higher-Genus Closure, Sharp 2-to-1
Rigidity, and Intrinsic Heights

Proof of Theorem 1.1. Part (a): Coordinate-free Kähler-differential external-support closure.
Work over K = k(Ck ) and consider the intrinsic Kähler derivation d : K → Ω1K/k , whose kernel
p

on a smooth curve over an algebraically closed field k is K (see e.g. [16, Chapter 4]). For any
w ∈ C(k) and local uniformizer tw , any h ∈ OS∗ (k) has vw (h) = 0 for w ∈
/ S (so dh/h is regular
at w) and dh/h = vw (h) dtw /tw + (regular) for w ∈ S (at most a simple pole at w). Hence
ωu := du/u and ωv := dv/v are global sections in H 0 (Ck , Ω1C (S)).
p
p
Since 1, u, v lie in three distinct K -cosets, none of u, v, v/u lies in K , so ωu ̸= 0, ωv ̸= 0, and
ωv − ωu = d(v/u)/(v/u) ̸= 0. Applying d to 1 + U + V = 0 (where U = (f1 /f0 )p u, V = (f2 /f0 )p v,
and d((f1 /f0 )p ) = d((f2 /f0 )p ) = 0) gives U ωu + V ωv = 0, hence U/V = −ωv /ωu , and combining

6


with 1 + U + V = 0 yields the coordinate-free projective identity
U =−

ωv
,
ωv − ωu

V =

ωu
,
ωv − ωu

(1 : U : V ) = (ωv − ωu : −ωv : ωu ).

(5)

Define the three effective divisors E1 := div(ωv −ωu )+S, E2 := div(ωv )+S, and E3 := div(ωu )+S,
each of degree deg(Ω1C (S)) = 2g − 2 + |S| = D. Let E0 := min(E1 , E2 , E3 ) ≥ 0 be their pointwise
minimum, and set
DA := E1 − E0 ,

DB := E2 − E0 ,

DC := E3 − E0 .

Each Di is effective of degree D − deg E0 ≤ D, and div(U ) = DB − DA , div(V ) = DC − DA .
Crucially, DA , DB , DC are pairwise disjoint: if a place w ∈ C(k) lay in the support of two
of them (say DB and DC ), then vw (E2 ) > vw (E0 ) and vw (E3 ) > vw (E0 ), whence vw (ωv −
ωu ) ≥ min(vw (ωv ), vw (ωu )) > vw (E0 ) − vw (S), forcing vw (E1 ) > vw (E0 ) and contradicting
E0 = min(E1 , E2 , E3 ) (and identically for the other two pairs).
Now let w ∈ C(k) \ S. Because u, v ∈ OS∗ (k) have vw (u) = vw (v) = 0, we have vw (U ) =
p·vw (f1 /f0 ) ∈ pZ and vw (V ) = p·vw (f2 /f0 ) ∈ pZ. Since at most one of vw (DA ), vw (DB ), vw (DC )
is strictly positive, each positive multiplicity at w equals ±vw (U ) or ±vw (V ) and is therefore divisible by p. Thus Di = Di,S + pDi,ext with Supp(Di,S ) ⊆ S, Supp(Di,ext ) ∩ S =
∗
∅, and f1 /f0 , f2 /f0 ∈ OS∪S
(k) where Sext (u, v) := Supp(DA,ext + DB,ext + DC,ext ).
ext (u,v)
Since p deg Di,ext ≤ deg Di ≤ D for each i ∈ {A, B, C}, summing yields (1) (formalized in
Lean 4.36.0 as higher genus ext support bound and higher genus ext support zero above
threshold).
×
Finally, if γC = 0 (i.e. Jac(C)[p](k) = 0), then any function h ∈ K with div(h) = pE
×
×p
has [E] ∈ Jac(C)[p](k) = 0, so E = div(h0 ) is principal and h ∈ k hp0 = K . Thus at
least two of DA,S , DB,S , DC,S have degree ≥ 1 (otherwise one of U, V, U/V would have divisor
p
in p Div(C) and hence lie in K , contradicting distinctness of the cosets 1, u, v). Hence at
least two indices satisfy p deg Di,ext + 1 ≤ D, yielding ⌊D/p⌋ + 2⌊(D − 1)/p⌋ (Lean 4.36.0
higher genus prank0 tight bound).
Part (b): p-torsion obstruction and Exact Sharp Universal 2-to-1 p-Adic Valuation Rigidity. If
[E] ∈ Jac(C)[p](k) \ {0} with Supp(E) ⊆ S, then pE = div(u) is principal for some u ∈ OS∗ (k);
p
since E is not principal, u ∈
/ K , yet vw (u) ∈ pZ at every place w ∈ C(k), so eS (u) ∈ pZ|S|−1
and the simple-pole term vw (u) dtw /tw vanishes in characteristic p at every w ∈ S, making du/u
a nonzero holomorphic differential in H 0 (Ck , Ω1C ).
We now prove the Exact Sharp Universal 2-to-1 p-Adic Valuation Rigidity Theorem (its scalar
r = 1 case is formalized constructively in HigherGenusSUnitExpansion.lean as universal
padic rigidity two to one, and the vector proof below handles arbitrary rank r ≥ 1). Let
p ≥ 2 be any integer and g, b ∈ Zr \ {0}. Write g = pm g0 and b = pℓ b0 with m, ℓ ≥ 0 maximal
so that g0 , b0 ∈ Zr \ pZr . Notice that in every coordinate (and for the vector as a whole), the
valuation comparison between pj g = pj+m g0 and pj+k+1 b = pj+k+1+ℓ b0 partitions N × N into
three disjoint regimes depending only on k:
 Regime A (m < k + 1 + ℓ): Set a := k + 1 + ℓ − m ≥ 1. Then Φ(j, k) = pj+m (g0 + pa b0 ).
Since g0 ∈
/ pZr and p | pa b0 , we have g0 + pa b0 ∈
/ pZr . Thus any two Regime-A pairs
(j1 , k1 ), (j2 , k2 ) with the same image v must have identical p-adic valuation j1 + m = j2 + m
(fixing j1 = j2 ) and identical p-free part g0 + pa1 b0 = g0 + pa2 b0 , forcing pa1 = pa2 (since
b0 ̸= 0) and hence k1 = k2 (Lean rigidity caseA unique). So Regime A contains at
most 1 preimage of v.
 Regime B (k +1+ℓ < m): Set d := m−(k +1+ℓ) ≥ 1. Then Φ(j, k) = pj+k+1+ℓ (b0 +pd g0 )
with b0 + pd g0 ∈
/ pZr . Thus any two Regime-B pairs with the same image v have identical
j1 + k1 + 1 + ℓ = j2 + k2 + 1 + ℓ and b0 + pd1 g0 = b0 + pd2 g0 , forcing d1 = d2 (since g0 ̸= 0),

7


hence k1 = k2 and j1 = j2 (Lean rigidity caseB unique). So Regime B contains at most
1 preimage of v.
 Regime C (k +1+ℓ = m): Here k = m−ℓ−1 is uniquely fixed, and Φ(j, k) = pj+m (g0 +b0 ).
Since v ̸= 0, g0 + b0 ̸= 0, so pj1 +m = pj2 +m forces j1 = j2 (Lean rigidity caseC unique).
So Regime C contains at most 1 preimage of v.

Notice immediately that if m ≤ ℓ, Regimes B and C are empty (k + 1 + ℓ ≥ 1 + ℓ > m), so Φg,b
is strictly 1-to-1.
Now suppose for contradiction that three distinct pairs (jA , kA ), (jB , kB ), (jC , kC ) map to
the same v ̸= 0. By the uniqueness above, one pair must lie in each of Regimes A, B, and C.
Equating Regimes A and B yields jA + m = jB + kB + 1 + ℓ and
u := g0 + pa b0 = b0 + pd g0

(a ≥ 1, d ≥ 1, u ∈
/ pZr ).

Rearranging gives (pd − 1)g0 = (pa − 1)b0 . Because pa − 1 ≥ 1 and pd − 1 ≥ 1, every nonzero
coordinate i of g0 (which exists since g0 ̸= 0) satisfies b0,i ̸= 0 and has the exact same sign as
g0,i . Next, equating Regimes A and C gives pjA +m u = pjC +m (g0 + b0 ). Since u ∈
/ pZr , we must
have jC + m ≤ jA + m; setting t := (jA + m) − (jC + m) ≥ 0 gives g0 + b0 = pt u. On coordinate
i, because g0,i and b0,i have the same nonzero sign and pa ≥ 2, pt ≥ 1, we obtain
|g0,i + b0,i | = |g0,i | + |b0,i | < |g0,i | + pa |b0,i | = |ui | ≤ pt |ui | = |g0,i + b0,i |,
a strict contradiction (Lean rigidity no three cases). Thus every nonzero v has at most 2
preimages. Finally, for every p ≥ 2, g = −p(p + 1), b = 1 gives Φ(0, 0) = −p(p + 1) + p = −p2 =
p(−p(p + 1)) + p3 = Φ(1, 1) ̸= 0 (Lean rigidity sharpness m1 all p), and g = p2 , b = 1 gives
Φ(0, 2) = p2 + p3 = Φ(1, 0) (Lean rigidity sharpness m2 all p), establishing exact sharpness
across all p ≥ 2.
Part (c): Intrinsic higher-genus 3-term and 4-term height ceilings. For any primitive 1+U +V = 0
p
p
with U, V ∈ OS∗ ′ (k) \ K , note U/V ∈
/ K (otherwise U = cp V gives 1 + (c + 1)p V = 0, forcing
p
c ̸= −1 since 1 ̸= 0 and hence V = −(c + 1)−p ∈ K ). Applying (5) over S ′ yields pairwisedisjoint effective divisors DA , DB , DC of degree ≤ D′ = 2g − 2 + |S ′ | supported entirely in S ′
(since U, V ∈ OS∗ ′ (k)), so H(1, U, V ) = deg DA ≤ D′ . Each effective S ′ -divisor of degree ≤ D′
corresponds to a tuple of |S ′ | nonnegative integers summing to ≤ D′ , of which there are exactly
′ +|S ′ |
Bdiv (g, |S ′ |) := D |S
. Fixing the unordered triple {DA , DB , DC } (whose three divisors are
′|
×

pairwise distinct since they are pairwise disjoint and U, V, U/V ∈
/ k ) fixes (U, V ) up to 6
× 2
permutations and scalars (cU , cV ) ∈ (k ) , and the scalar pair in 1 + cU U0 + cV V0 = 0 is unique
′ |)
×
(subtracting two solutions eliminates 1 and forces U0 /V0 ∈ k ). Hence N3 (C, S ′ ) ≤ 6 Bdiv (g,|S
.
3
p
For 4-term K -rank-3 relations 1 + y2 + y3 + y4 = 0 (yi ∈ OS∗ (k), no vanishing proper
2
subsum): if p = 2, the Frobenius morphism on any smooth curve has degree [K : K ] = 2,
2
so no 3-dimensional K -subspace exists and M4 (C, S) = 0 identically. If p ≥ 3, choose any
p
separating variable t ∈ K \ K and let ′ denote d/dt. Set W3 (1, y2 , y3 ) := y2′ y3′′ − y2′′ y3′ . If
p
p
W3 (1, y2 , y3 ) = 0, then since y2 ∈
/ K (y2′ ̸= 0), (y3′ /y2′ )′ = 0 =⇒ y3′ = cy2′ (c ∈ K )
p
p
=⇒ (y3 − cy2 )′ = 0 =⇒ y3 − cy2 ∈ K , contradicting K -independence of {1, y2 , y3 }. Under
any change of local parameter t = ϕ(z), dyi /dz = yi′ ϕ′ and d2 yi /dz 2 = yi′′ (ϕ′ )2 + yi′ ϕ′′ , so the ϕ′′
terms cancel identically in the 2 × 2 determinant, proving that

ΩW := W3 (1, y2 , y3 ) (dt)⊗3 ∈ H 0 Ck , (Ω1C )⊗3 ⊗ OC (∗S) \ {0}
is an intrinsic nonzero global meromorphic cubic differential of total divisor degree 3(2g − 2) =
6g − 6. Using 1 + y2 + y3 + y4 = 0, the 3 × 3 Wronskian determinant W3 (ya , yb , yc ) :=
det(dm yℓ /dtm )0≤m≤2 on any three elements of {y1 := 1, y2 , y3 , y4 } equals ±W3 (1, y2 , y3 ) (since
8


y1 = 1 has vanishing first and second derivatives). At every w ∈
/ S, each yi is regular so vw (ΩW ) ≥
min := min
0. At every w ∈ S, choosing an index rw ∈ {1, 2, 3, 4} attaining vw
1≤a≤4 vw (ya ) and
expanding the 3 × 3 determinant W3 on the remaining three functions in a local uniformizer tw
(where vw (dm ya /dtm
w ) ≥ vw (ya ) − m for m ∈ {0, 1, 2}) gives
vw (ΩW ) ≥

X

vw (ya ) − (0 + 1 + 2) =

4
X

min
vw (ya ) − vw
− 3.

a=1

a̸=rw

P
Summing over all w ∈ C(k) and using w∈S vw (ya ) = 0 (principal divisors have degree 0) yields
X
X

min
6g − 6 =
vw (ΩW ) ≥
−vw
− 3 = H(1, y2 , y3 , y4 ) − 3|S|,
w∈C(k)

w∈S

and hence H(1, y2 , y3 , y4 ) ≤ 6g − 6 + 3|S| = 3(2g − 2 + |S|) =
higher genus
P 3D (Lean
min
wronskian height bound). Clearing the pole divisor Emin := − w∈S vw [w] produces four
pairwise-distinct effective S-divisors Da := div(ya ) + Emin of degree ≤ 3D (with unique scalar
gen

p
.
triple (c2 , c3 , c4 ) by K -independence of {y2 , y3 , y4 }), giving M4 (C, S) ≤ 24 B4 (g,|S|)
4

3

Proof of Theorem 1.2: All-Genus Quadratic Expansion and
Pure Single-Exponential Upgrade

Proof of Theorem 1.2. Base-change K = k(C) ,→ K = k(Ck ) preserves m(A) (since C/k is
geometrically connected, k is algebraically closed in K), E+ (A), |A|, and |A + A|. For every
additive quadruple (a1 , a2 , a3 , a4 ) ∈ A4 with a1 + a2 = a3 + a4 , set x2 = a2 /a1 , x3 = −a3 /a1 ,
x4 = −a4 /a1 , so 1 + x2 + x3 + x4 = 0.
Cases 0, 1, and 2. Degenerate quadruples with a vanishing proper subsum contribute
×
≤ 3|A|2 (Case 0). All-constant
≤ (m(A) − 1)|A|2 by the exact
P ratios x22, x3 , x4 ∈ k contribute
scalar-coset energy bound
mi (mi − 1) ≤ (m(A) − 1)|A|2 (Lean coset case1 energy bound).
T
pn
For all remaining quadruples, since n≥0 K
= k on any smooth curve, factor out the
j

unique maximal Frobenius power pj (j ≥ 0) so xi = yip with 1 + y2 + y3 + y4 = 0 and
r := dimK p spanK p {1, y2 , y3 , y4 } ∈ {2, 3}. Case 2 (r = 3) contributes at most M4 (C, S)|A|2 (0
gen
 2
p
at p = 2, and ≤ 24 B4 (g,|S|)
|A| for p ≥ 3 by Theorem 1.1(c); since r = 3, y2 ∈
/ K and hence
4
×

y2 ∈
/ k , so eS (y2 ) ̸= 0 and eS (a2 /a1 ) = pj eS (y2 ) fixes j uniquely from (a1 , a2 )).
Case 3 (r = 2) on Arbitrary Genus g ≥ 0. Write Scl (g, |S|, p) := |S| + 6⌊D/p⌋ (tightening
to |S| + 2(⌊D/p⌋ + 2⌊(D − 1)/p⌋) when γC = 0). As in [9], {1, y2 , y3 , y4 } occupies d ∈ {3, 4}
p
distinct K -cosets.
 Subcase 3a (d = 4, four distinct cosets): Fix one of the ≤ 6 Q4 (C, S) ordered coset
quadruples (1, u2 , u3 , u4 ) and write yi = gip ui (gi ∈ OS∗ (k)). Applying Theorem 1.1(a)
to {1, u2 , u3 } and {1, u2 , u4 } produces fixed α2 , α3 , β2 , β4 ∈ OS∗ ′′ (k) satisfying 1 + α2p u2 +
α3p u3 = 0 and 1 + β2p u2 + β4p u4 = 0, where S ′′ := S ∪ Sext (u2 , u3 ) ∪ Sext (u2 , u4 ) has
|S ′′ | ≤ Scl (g, |S|, p) and β2 ̸= α2 . Taking unique p-th roots gives 1 + w1 + w2 = 0 with
w1 := −g3 /α3 , w2 := −g4 /β4 ∈ OS∗ ′′ (k) and g2 = −w1 α2 − w2 β2 .
×

– Constant branch (w1 = c ∈ k \ {−1}): Set U2 := α2p u2 and V2 := β2p u2 , both of
height ≤ D by Theorem 1.1(a). Since (β2 /α2 )p = V2 /U2 , we have p · H(β2 /α2 ) =
H(V2 /U2 ) ≤ H(V2 ) + H(U2 ) ≤ 2D. Now g2 (c)/α2 = (1 + c)(β2 /α2 ) − c has the exact
same pole divisor as β2 /α2 , so H(g2 (c)/α2 ) = H(β2 /α2 ), whence

H(y2 ) = H (g2 (c)/α2 )p U2 ≤ p · H(β2 /α2 ) + H(U2 ) ≤ 2D + D = 3D
9


×

(Lean subcase3a const branch height bound). Because y2 ∈ OS∗ (k) \ k is nonconstant, its valuation vector eS (y2 ) ̸= 0 has every nonzero entry bounded in magnitude by H(y2 ) ≤ 3D, forcing 0 ≤ vp (eS (y2 )) ≤ ⌊logp (3D)⌋ ≤ ⌊log2 (3D)⌋. From
eS (a2 /a1 ) = pj eS (y2 ), fixing (a1 , a2 ) ∈ A2 restricts j to at most Lconst (g, |S|) :=
1 + ⌊log2 (3D)⌋ values (reducing to 1 when γC = 0 since eS (u2 ) ∈
/ pZ|S|−1 ). Each j
j
1/p
1/p
uniquely recovers y2 = (a2 /a1 )
, hence g2 (c) = (y2 /u2 ) , hence c, fixing (a3 , a4 ).
Contribution: ≤ 6 Q4 (C, S) · Lconst (g, |S|) |A|2 .
×

k

k

– Non-constant branch (w1 ∈
/ k ): Write (w1 , w2 ) = (W1p , W2p ) with 1 + W1 + W2 = 0
p
primitive in OS∗ ′′ (k) \ K (≤ N3 (C, S ′′ ) choices by Theorem 1.1(c)). Setting U3 :=
p

α3p u3 ∈ OS∗ ′′ (k) \ K , we have y3 = −W1p
′′
p
K ), so on the valuation lattice Z|S |−1 ,

k+1

U3 ∈
/k

×

p

k+1

(since U3 ∈
/ K while W1p

∈

eS ′′ (−a3 /a1 ) = pj eS ′′ (U3 ) + pj+k+1 eS ′′ (W1 ) ̸= 0.
By the Exact Sharp Universal 2-to-1 p-Adic Valuation Rigidity Theorem (Theorem 1.1(b)), fixing (a1 , a3 ) ∈ A2 leaves at most 2 pairs (j, k) (and at most 1 when
γC = 0), each fixing (a2 , a4 ). Contribution: ≤ 6 Q4 (C, S) · 2 N3 (C, S ′′ ) |A|2 .
 Subcase
3b (d = 3, one colliding coset pair): Choosing which unordered pair collides

4
( 2 = 6 choices), dividing by a canonical element a′1 of the colliding pair, and assigning
p
p
an unordered T3 -pair {u3 K , u4 K } to the two non-colliding slots (a′3 , a′4 ) (2 orderings)
yields ≤ 12 T3 (C, S) canonical configurations 1 + g2p + g3p u3 + g4p u4 = 0 and α3 , α4 ∈ OS∗ ′ (k)
with |S ′ | ≤ Scl (g, |S|, p) and 1 + g2 + (−g3 /α3 ) = 0. In the constant branch (g2 = c ∈
×
k \ {−1}), y3 = (1 + c)p U3 with U3 := α3p u3 fixed, so eS ′ (±a′3 /a′1 ) = pj eS ′ (U3 ) uniquely
determines j from (a′1 , a′3 ), fixing c and (a′2 , a′4 ) (≤ 12 T3 (C, S)|A|2 ). In the non-constant
′
branch, Theorem 1.1(b) on Z|S |−1 yields at most 2 pairs (j, k) per (a′1 , a′3 ), contributing
≤ 12 T3 (C, S) · 2 N3 (C, S ′ ) |A|2 .

The S-Divisor Projection Bound
and Pure Single-Exponential Growth. To bound

T3 (C,S)
T3 (C, S) and Q4 (C, S) ≤
uniformly in p:
2
 If p > D = 2g − 2 + |S|, then Theorem 1.1(a) gives Sext = ∅, so every rank-2 coset pair
p
p
p
{uK , vK } produces a primitive solution (U, V ) ∈ (OS∗ (k) \ K )2 to 1 + U + V = 0

p
p
p
p
with uK = U K , vK = V K . Hence T3 (C, S) ≤ 21 N3 (C, S) ≤ 3 Bdiv (g,|S|)
, completely
3
independent of p.
×p

 If 2 ≤ p ≤ D, note first that OS∗ (k)∩K = (OS∗ (k))p (since p div(h) = div(u) supported in
×
×
S forces Supp(div(h)) ⊆ S) and k = (k )p , so GS ∼
= ΛS /pΛS , where ΛS := div(OS∗ (k)) ≤
0
|S|−1
∼
DivS (C) = Z
is free abelian of rank ≤ |S| − 1; hence |GS | ≤ p|S|−1 for every genus
p
p
g ≥ 0. Next, send each rank-2 coset pair {uK , vK } to its unordered S-divisor triple
{DA,S , DB,S , DC,S } of effective S-divisors of degree ≤ D from Theorem 1.1(a). Because
div(U ) ≡ DB,S − DA,S and div(V ) ≡ DC,S − DA,S modulo p Div(C), the ordered triple
(DA,S , DB,S , DC,S ) fixes the divisor classes (div(u), div(v)) mod p DivS (C) uniquely. Two
×p
S-units with the same divisor mod p DivS (C) differ modulo K by an element of the finite
×p
(p)
(p)
p-torsion kernel ΓS /(OS∗ (k) ∩ K ) ,→ Jac(C)[p](k), where ΓS := {u ∈ OS∗ (k) : div(u) ∈
p DivS (C)}, of cardinality at most pγC ≤ pg ≤ Dg . Therefore, counting unordered triples
with repetition (and at most 3 ways to pick DA,S ),
 |S|−1


!
p
−
1
B
(g,
|S|)
+
2
div
T3 (C, S) ≤ T3proj (g, |S|, p) := min
, 3 p2g
,
2
3

where at g = 0 (γC = 0), fixing one place of S at ∞ lets us project onto the Sfin -restrictions
(DA,S |Sfin , DB,S |Sfin , DC,S |Sfin ) (monic Sfin -polynomials of degree ≤ D = s − 1, s := |S| − 1,
10


counted by B3 (s) = 2s−1
, and analogously B4 (s) = 4s−3
for degree ≤ 3s − 3), since
s
s
deg(div(U )) = deg(div(V )) = 0 uniquely fixes v∞ (U ), v∞ (V ) mod p from the Sfin -parts;
pairwise coprimality and at least two nonconstant Sfin -parts preclude equality, tightening


|S|−1
to T3proj (0, |S|, p) = min p 2 −1 , 3 B3 (|S|−1)
.
3
Combining all cases yields the explicit closed-form ceiling
h

cl
Kall (g, |S|) :=
max
3 + M4≤ (g, |S|, p) + 6 Qproj
4 (g, |S|, p) Lconst + 2N3
+
p prime, p≤D or p=D
i
+ 12 T3proj (g, |S|, p) 1 + 2N3cl ,

(6)


where p = D+ denotes the p-independent regime p > D (with Scl = |S|, T3proj = 3 Bdiv (g,|S|)
,
3
proj
T3proj 
|S|−1
2g
and Q4 =
, omitting the small-characteristic p
− 1 caps and p factors), while
2
proj 


|S|−1
cl )
for 2 ≤ p ≤ D we set Qproj
:= min( p 3 −1 , T32 ); in all regimes N3cl := 6 Bdiv (g,S
, and
4
3
≤
B4gen (g,|S|)
M4 = 0 if p = 2 else 24
. Since Scl (g, |S|, p) ≤ |S| + 3D = 6g − 6 + 4|S| is linear in
4
′
2g−2+2S
′
g + |S| and Bdiv (g, S ) ≤ 2
, every factor in (6) is pure single-exponential in g + |S| up to
proj 
proj
4g
4g
the factor p ≤ D from Q4 ≤ T32
(which equals 1 at g = 0). Finally, Cauchy–Schwarz
(Lean cauchy schwarz list bound) yields |A + A| ≥ |A|2 /(m(A) − 1 + Kall (g, |S|)).

4

Proof of Theorem 1.3: Sub-Exponential Lower Bounds and
Hermitian Unital Subspaces

Proof of Theorem 1.3. Part (a): Genus g = 0 explicit all-q lower bound. Let q = pn be any
prime power, C = P1Fq , and S = P1 (Fq ) = Fq ∪ {∞} (|S| = q + 1). For any integer 1 ≤ d ≤ q,
let Ad ⊂ Fq [t] ∩ OS∗ (Fq ) be the set of all monic polynomials of degree d splitting completely
over Fq . Every element of Ad is monic, so no two elements are F×
-multiples, giving m(Ad ) = 1,
 q
q+d−1
and counting multisets of d roots in Fq yields |Ad | =
. Because every f ∈ Ad has the
d
form td + cd−1 td−1 + · · · + c0 with c0 , . . . , cd−1 ∈ Fq , every sum f + g ∈ Ad + Ad has the form
2td + bd−1 td−1 + · · · + b0 (bi ∈ Fq , with 2td = 0 if p = 2), so |Ad + Ad | ≤ q d . By Cauchy–Schwarz
(E+ (Ad ) ≥ |Ad |4 /|Ad + Ad |),
E+ (Ad )
|Ad |2
K opt (0, q + 1) ≥
≥
≥
|Ad |2
|Ad + Ad |

q+d−1 2
d
.
qd


To obtain the explicit all-q closed
form without appealing to Stirling’s asymptotic expansion,
1 Qd−1
note first that q+d−1
=
(q
+ j) ≥ q d /d!. Next, because ln x is concave on [1, ∞), the
j=0
d
d!
R k+1
trapezoidal rule on each interval [k, k + 1] gives 12 (ln k + ln(k + 1)) ≤ k ln x dx, and summing
for k = 1, . . . , d − 1 gives
1
ln(d!) − ln d ≤
2

 d
d
ln x dx = d ln d − d + 1 =⇒ d! ≤ e d
.
e
1
√

Z d

√
Setting d := ⌊ q⌋ ≥ 1 (so d2 ≤ q) gives
q+d−1 2
qd
qd
1  q d 2d
1
√ 
d
≥
≥
=
e
≥
exp
2⌊
q⌋ ,
√
(d!)2
e2 d d2
e2 q
qd
e2 d(d/e)2d


p
√
establishing (3) for every prime power q ≥ 2. Since ⌊ q⌋ ≥ |S| − 1 − 1, taking q = p → ∞
p
through primes shows that K opt (0, |S|) ≥ exp((2 − o(1)) |S|) even inside the large-characteristic
regime p = |S| − 1 > |S| − 2.
11


Part (b): Arbitrary fixed genus g ≥ 0 via Riemann–Roch and Hasse–Weil pigeonhole. Let C/Fq
be a smooth projective geometrically connected curve of genus g ≥ 0 with N = |C(Fq )| ≥ 1
rational points and S = C(Fq ). By Weil’s Riemann Hypothesis for curves, J := | Jac(C)(Fq )| =

√
| Picd (C)(Fq )| ≤ ( q + 1)2g . For any integer d ≥ max(1, 2g − 1), there are exactly N +d−1
≥1
d
effective Fq -rational divisors of degree d supported in S. By the pigeonhole principle over the J

linear-equivalence classes of Picd (C)(Fq ), some class contains M ≥ N +d−1
/J distinct effective
d
divisors D1 , . . . , DM supported in S. Fix E0 := D1 (supported in S). For each 1 ≤ i ≤ M , since
Di ∼ E0 , choose one nonzero function fi ∈ H 0 (C, OC (E0 )) with div(fi ) = Di − E0 , and set
A := {f1 , . . . , fM }. Then:
1. Each fi lies in OS∗ (Fq ) because Supp(Di − E0 ) ⊆ S;
2. Because D1 , . . . , DM are pairwise distinct, no two fi , fj have the same divisor, so no two
are F×
q -multiples, forcing m(A) = 1 automatically;
3. Since deg E0 = d ≥ 2g − 1, Riemann–Roch gives dimFq H 0 (C, OC (E0 )) = d + 1 − g, whence
A + A ⊆ H 0 (C, OC (E0 )) satisfies |A + A| ≤ q d+1−g .
Cauchy–Schwarz gives (4). For any fixed g ≥ 0 and any smooth hyperelliptic curve C/Fq : y 2 =
√
√
f2g+1 (x) (q odd, f2g+1 separable), Hasse–Weil gives |N − (q + 1)| ≤ 2g q, so N = q + Og ( q).
√
2 d
√
Taking d := max(2g, ⌊ q⌋) yields N +d−1
/q ≥ (N/q)2d q d /(d!)2 = (1 + Og (q −1/2 ))2 q exp((2 −
d
√
√
√
o(1)) q) = exp((2 − og (1)) q) while the polynomial factor ( q + 1)4g q 1−g = q O(g) is absorbed
√
into the og (1) exponent, proving K opt (g, N ) ≥ exp((2 − og (1)) N ). Moreover, since enlarging S
∗
by adjoining |S|−N extra places in C(Fq ) preserves A ⊂ OC(F
⊆ OS∗ and m(A) = 1, K opt (g, |S|)
q)
√
is monotone non-decreasing in |S|; choosing the largest odd prime q with q + 1 + 2g q ≤ |S| (so
p
q = |S| − o(|S|) by the Prime Number Theorem) yields K opt (g, |S|) ≥ exp((2 − og (1)) |S|) for
all sufficiently large integers |S| → ∞ (and identically at g = 0 via the largest prime q ≤ |S| − 1).
Part (c): Exact Hermitian unital affine subspace family. Let r ≥ 2 be any prime power and
Hr /Fr2 : y r + y = xr+1 (smooth projective of genus g = r(r − 1)/2 with S = Hr (Fr2 ) of
cardinality r3 + 1: for each x ∈ Fr2 , xr+1 ∈ Fr , and the trace map y 7→ y r + y from Fr2 onto Fr
is r-to-1, giving r2 · r = r3 affine points plus the unique point at infinity O). For any a, b ∈ Fr2 ,
the rational function fa,b := y + ax + b ∈ H 0 (Hr , O((r + 1)O)) has a pole of order r + 1 at O.
Its affine zeros satisfy y = −ax − b, hence y r + y = (−1)r (ar xr + br ) − (ax + b) = xr+1 ; since
(−1)r = −1 in odd characteristic and −1 = 1 in characteristic 2, this gives the unified equation
Pa,b (x) := xr+1 + ar xr + ax + (br + b) = 0.
We prove directly in four lines that Pa,b (x) splits completely over Fr2 for every (a, b) ∈ F2r2 . Let
x ∈ Fr be any root of Pa,b (x) = 0. Since (xr + a)(x + ar ) = xr+1 + ar xr + ax + ar+1 , we may
rewrite Pa,b (x) = 0 as
(x + ar )r+1 = (xr + a)(x + ar ) = ar+1 − (br + b) =: c ∈ Fr .
2

2

(Indeed, (ar+1 )r = ar +r = a1+r and (br + b)r = br + br = b + br , so c ∈ Fr .) If c = 0, then
(x + ar )r+1 = 0 has the unique root x = −ar ∈ Fr2 with multiplicity r + 1. If c ∈ F×
r , then
2 −1
r−1
r−1
r
r+1
r
r+1
r−1
c
= 1, so every root u := x + a of u
= c satisfies u
= (u )
=c
= 1, hence
r ∈ F
u ∈ F×
and
therefore
x
=
u
−
a
with
r
+
1
distinct
roots.
Thus
every
f
2
a,b has all
r
r2
∗
zeros in Hr (Fr2 ), so AHerm (r) = {y + ax + b : a, b ∈ Fr2 } ⊂ OS (Fr2 ). Because y, x, 1 are Fr2 linearly independent and the y-coefficient is fixed at 1, m(AHerm (r)) = 1, |AHerm (r)| = r4 , and
AHerm (r) is an Fr2 -affine subspace of H 0 (Hr , O((r + 1)O)), yielding |AHerm (r) + AHerm (r)| = r4
(noting 2y = 0 if p = 2) and E+ (AHerm (r))/|AHerm (r)|2 = r4 = (|S| − 1)4/3 > |S| (Lean
hermitian unital exceeds S).

12


√
Figure 2: (a) Certified sub-exponential lower bounds log10 K opt (g, |S|) vs. q for g = 0 (exact
P1 (Fq ), Certificate C04) and g ∈ {1, 2, 3} (Riemann–Roch + Hasse–Weil, Certificate C08),
√
tracking the universal asymptotic slope ln210 q. (b) Exact super-linear rational energy ratios
E+ (A)/|A|2 (m(A) = 1) on Hermitian unital subspaces AHerm (r) (r = 2, 3, 4, Certificate C07),
maximal E(F5 ) (d = 4, Certificate C06), and P1 (F5 ) (d = 3, Certificate C05) vs. linear |S|.

5

Proof of Theorem 1.4: Certified Elliptic Witnesses, Benchmarks, and Asymptotic Bracket

Proof of Theorem 1.4. Part (a): Explicit ordinary elliptic p-torsion witnesses (p = 3, 5, 7).
On E/F3 : y 2 = x3 + x2 + 1 (|E(F3 )| = 6), the point P = (2, 1) has exact order 3, and
u = x + y ∈ F3 (E)× satisfies
(x + y)(x − y) = x2 − y 2 = −(x3 + 1) = −(x − 2)3

in F3 [E]

(formalized over Z mod 3 as Lean f3 elliptic ptorsion exact mod3), so div(u) = 3(P − O)
has all valuations divisible by 3. Differentiating along E (2y dy = (3x2 + 2x) dx = 2x dx =⇒
dy = (x/y) dx) yields
du
1 + x/y
x+y
dx
dx
=
dx =
dx =
=2
∈ H 0 (E, Ω1E ) \ {0},
u
x+y
y(x + y)
y
2y
3

confirming directly that u ∈
/ K despite eS (u) ∈ 3Z|S|−1 . Certificate C02 computes the exact
2
3
Miller functions u with div(u) = p(P − O) and verifies 2y(u′ /u) = c ∈ F×
p on E/F5 : y = x + 3x
2
2
3
(P = (1, 2), u = (4x + 4x + 4) + (x + 3)y, c = 1) and E/F7 : y = x + 5 (P = (3, 2),
u = (3x3 + x2 + 5x + 6) + (x2 + x + 6)y, c = 4).
Parts (b)–(c): Exact rational benchmarks and two-sided asymptotic bracket. Certificates C04–
C09 carry out all exact integer and rational computations without floating-point arithmetic.
Table 1 compiles the exact rational additive energies on P1 (Fp ), maximal elliptic curves E(F4 )
and E(F5 ), and Hermitian curves H2 , H3 , H4 ; Table 2 records the exact sub-exponential lower
bounds up to q = 2003 and the exact digit savings of our pure single-exponential S-divisor
projection over [9] up to |S| = 320, illustrated in Figure 3.

6

Formal Verification and Reproducibility

Every algebraic and computational component of Theorems 1.1–1.4 is backed by three orthogonal
verification artifacts archived alongside the manuscript:
13


Table 1: Exact rational additive energies E+ (A)/|A|2 (all monic, m(A) = 1) on P1 (Fp ), maximal
elliptic curves E(F4 ), E(F5 ), and Hermitian curves Hr /Fr2 (Certificates C05–C07).
Curve C/Fq

g

|S|

Family / d

|A|

|A + A|

Exact E+ (A)/|A|2

Decimal

P1 /F2
P1 /F3
P1 /F5
E/F5 : y 2 = x3 + 3x
E/F5 : y 2 = x3 + 3x
E/F5 : y 2 = x3 + 3x
H2 /F4 : y 2 + y = x3
H3 /F9 : y 3 + y = x4
H4 /F16 : y 4 + y = x5

0
0
0
1
1
1
1
3
6

3
4
6
10
10
10
9
28
65

A4 (d = 4)
A3 (d = 3)
A3 (d = 3)
A2 (d = 2)
A3 (d = 3)
A4 (d = 4)
AHerm (2)
AHerm (3)
AHerm (4)

5
10
35
5
16
51
16
81
256

11
25
125
5
25
125
16
81
256

13/5
221/50
393/35
5
85/8
18,737/867
16
81
256

2.600
4.420
11.229
5.000
10.625
21.611
16.000
81.000
256.000

2 d
Table 2: Left: exact sub-exponential lower bounds maxd q+d−1
/q at g = 0 (Certificate C04).
d


Right: tightened genus-0 polynomial-coordinate specialization (B3 (s) = 2s−1
, B4 (s) = 4s−3
,
s
s
Lconst = 1, rigidity 1, worst over p ∈ {2, pmax }) comparing the single-exponential S-divisor
projection against the prior super-exponential |S|O(|S|) ceiling [9] (Certificate C09).
q (|S|)

d∗

⌊LB⌋

⌊log10 ⌋

|S|

pmax

Prior [9] dig.

New dig. (saved)

16 (17)
64 (65)
101 (102)
257 (258)
1009 (1010)
2003 (2004)

4
8
11
17
32
45

229
402,135
20,073,698
2.07×1012
26 dig.
37 dig.

2
5
7
12
25
36

20
40
80
160
260
320

17
37
73
157
257
317

138 (pmax : 112)
300 (pmax : 261)
625 (pmax : 591)
1,341 (pmax : 1,341)
2,346 (pmax : 2,346)
2,976 (pmax : 2,976)

138 (pmax : 103, −9)
300 (pmax : 210, −51)
625 (pmax : 426, −165)
1,274 (−67; pmax : −483)
2,087 (−259; pmax : −947)
2,574 (−402; pmax : −1,253)

1. Zero-float exact-Q/Z certificate suite (verify cycle10 exact.py): Ten deterministic
JSON certificates (C01–C10, Table 3) audited via Python’s ast module to contain zero float
literals and zero ast.Div nodes (ast pure = True), anchored by the manifest SHA-256
digest
0e96fe4208cf88c37f91497549e0cb263f3a8b989a598be777c0466b59365ce6.

2. Init-only Lean 4.36.0 formalization (HigherGenusSUnitExpansion.lean): 32 toplevel declarations (16 public #print axioms-audited theorems, 13 private lemmas, and 3 list
definitions), compiled with lean -DwarningAsError=true with zero external imports, zero
sorryAx, zero Classical.choice, and zero ofReduceBool. It formalizes in full constructive detail the scalar (r = 1) Exact Sharp Universal 2-to-1 p-Adic Valuation Rigidity Theorem (universal padic rigidity two to one, together with rigidity caseA unique,
rigidity caseB unique, rigidity caseC unique, and rigidity no three cases), both
universal all-prime parametric sharpness witnesses, the terminal higher-genus closure,
canonical threshold, p-rank-0, Wronskian, and Subcase-3a arithmetic inequalities, the F3
elliptic p-torsion norm identity, the Hermitian unital inequality r4 > r3 + 1, the Case-1
scalar-coset energy bound, and the constructive list-induction Cauchy–Schwarz inequality
(cauchy schwarz list bound). The arbitrary-rank r ≥ 1 vector extension and ambient
algebraic-geometry steps (Kähler differentials, Riemann–Roch, Hasse–Weil) are proved in
full in Sections 2–4.
3. Adversarial pytest suite (test cycle10 adversarial.py): Independently verifies all
10 certificate SHA-256 digests, AST purity, Lean axiom hygiene, the F3 mod-3 elliptic
identity grid, all 13 parametric 2-to-1 rigidity primes, sub-exponential lower-bound digit
counts, maximal elliptic curve energies, Hermitian unital line splittings (r = 2, 3, 4), and
single-exponential crossovers (58 passing tests).

14


Figure 3: (a) Comparison at g = 0 across all primes p ≥ 2 (tightened polynomial-coordinate
specialization of Table 2, Certificate C09) of the prior super-exponential |S|O(|S|) ceiling [9]
against the new pure single-exponential S-divisor projection ceiling of Theorem 1.2(a), saving
402 digits at |S| = 320. (b) Two-sided log-log asymptotic
bracket on K opt (0, |S|) comparing the
p
exact sub-exponential lower bound exp((2 − o(1)) |S|) against schematic upper digit-growth
envelopes (O(|S|) vs. O(|S| log |S|)).
Table 3: Cryptographic certificate ledger (C01–C10, ast pure = True, 0 float literals, 0 ast.Div
nodes).
Cert

Scope Certified

SHA-256 Prefix

C01
C02
C03
C04
C05
C06
C07
C08
C09
C10

Higher-genus closure bounds across g = 0..3, p = 2..11, |S| = 2..10
Ordinary elliptic p-torsion S-unit witnesses (p = 3, 5, 7) with holomorphic du/u
Exact sharp 2-to-1 p-adic rigidity audit (p = 2, 3, 5) & 13 parametric primes
Exact rational sub-exponential lower bounds at g = 0 (q = 2..2003)
Exact rational energies E+ (Ad )/|Ad |2 vs. CS lower bounds on P1 (Fp )
Exact energies on maximal elliptic curves E(F5 ) (N = 10) & E(F4 ) (N = 9)
Hermitian unital subspaces AHerm (r) (r = 2, 3, 4: 16, 81, 256 lines)
Higher-genus Riemann–Roch + Hasse–Weil sub-exponential bounds (g = 1..3)
Single-exponential S-divisor projection vs. [9] (|S| = 3..320) & g = 1, 2
AST zero-float and zero-ast.Div purity self-audit

ed26b3f9038e7db4
9ca71b72187d935a
270e7156c7bae638
07130f00239d5d67
46cc691a183c3242
015b11bf03c90f46
4c080696dd469e6f
98ff21be28d57d45
795e3411044874a0
fa6591eb346a852c

7

Open Problems
1. Closing the sub-exponential vs. single-exponential asymptotic
p gap. Theorem 1.2
and Theorem 1.3 establish the two-sided bracket exp((2 − og (1)) |S|) ≤ K opt (g, |S|) ≤
(2g −2+|S|)4g C g+|S| . Determine the true exponent α ∈ [1/2, 1] such that log K opt (0, |S|) =
|S|α+o(1) , and decide whether K opt (0, |S|) grows strictly sub-exponentially or singleexponentially in |S|.
2. Sharpness of the higher-genus canonical boundary p = 2g − 2 + |S| for logarithmic
differentials. At g = 0, the family (tp − t) + (t − α) = (t − α1/p )p proves p > |S| − 2
is sharp for Sext = ∅. For g ≥ 1, determine for every prime p ≥ 3 whether Cartierfixed logarithmic differentials du/u ∈ H 0 (C, Ω1C (S)) admit p-fold external zeros right at
p = 2g − 2 + |S|, or whether the Cartier operator imposes a strictly sharper threshold on
elliptic and higher-genus curves.
p
3. Characteristic-0 sub-exponential lower bounds. Our exp((2 − og (1)) |S|) lower
bound exploits finite coefficient spaces Fdq over finite fields. Over Q(t) or C(t), can
p
finite monic S-unit sets achieve E+ (A)/|A|2 ≫ |S|1+δ (or exp(c |S|/ log |S|) matching
15


opt
Erdős–Stewart–Tijdeman [7]), or is Kchar
0 (0, |S|) polynomial in |S|?

References
[1] E. Bombieri, Counting points on curves over finite fields (d’après S. A. Stepanov), Séminaire
Bourbaki, Vol. 1972/73, Exp. No. 430, Lecture Notes in Math. 383, Springer, 1974, pp.
234–241.
[2] J. Bourgain, N. Katz, and T. Tao, A sum-product estimate in finite fields, and applications,
Geom. Funct. Anal. 14 (2004), 27–57.
[3] W. D. Brownawell and D. W. Masser, Vanishing sums in function fields, Math. Proc.
Cambridge Philos. Soc. 100 (1986), 427–434.
[4] M.-C. Chang, Factorization in generalized arithmetic progressions and applications to the
Erdős–Szemerédi sum-product problems, Geom. Funct. Anal. 13 (2003), 720–736.
[5] M.-C. Chang, Sum and product of different sets, Contrib. Discrete Math. 1 (2006), 47–56.
[6] H. Derksen and D. Masser, Linear equations over multiplicative groups, recurrences, and
mixing I, Proc. Lond. Math. Soc. (3) 104 (2012), 1045–1083.
[7] P. Erdős, C. L. Stewart, and R. Tijdeman, Some Diophantine equations with many solutions,
Compositio Math. 66 (1988), 37–56.
[8] L. Eriksson, Unconditional all-|S| positive-characteristic quadratic S-unit sumset expansion
with p-independent constants, sharp p > |S| − 2 threshold, and exact |S| = 3, 4, 5 planarity
laws, AIRR.SCIENCE record ARR-2026-5CEE5JW3P68KZV7B (2026).
[9] L. Eriksson, Unconditional all-characteristic positive-characteristic quadratic S-unit sumset
expansion via logarithmic-derivative external-support closure and exact characteristic-2
supersingular bifurcation, AIRR.SCIENCE record ARR-2026-00Q9GGBT8Z93ZS1Y (2026).
[10] J.-H. Evertse, H. P. Schlickewei, and W. M. Schmidt, Linear equations in variables which
lie in a multiplicative group, Ann. of Math. (2) 155 (2002), 807–836.
[11] R. C. Mason, Diophantine Equations over Function Fields, London Math. Soc. Lecture
Note Ser. 96, Cambridge Univ. Press, 1984.
[12] O. Roche-Newton, M. Rudnev, and I. D. Shkredov, New sum-product type estimates over
finite fields, Adv. Math. 293 (2016), 589–605.
[13] M. Rudnev, On the number of incidences between points and planes in three dimensions,
Combinatorica 38 (2018), 219–254.
[14] I. D. Shkredov, Some new inequalities in additive combinatorics, Mosc. J. Comb. Number
Theory 3 (2013), 425–475.
[15] S. A. Stepanov, The number of points of a hyperelliptic curve over a finite prime field, Izv.
Akad. Nauk SSSR Ser. Mat. 33 (1969), 1171–1181.
[16] H. Stichtenoth, Algebraic Function Fields and Codes, 2nd ed., Grad. Texts in Math. 254,
Springer, 2009.
[17] J. F. Voloch, The equation ax + by = 1 in characteristic p, J. Number Theory 73 (1998),
195–200.
[18] U. Zannier, Some remarks on the S-unit equation in function fields, Acta Arith. 64 (1993),
87–98.
16

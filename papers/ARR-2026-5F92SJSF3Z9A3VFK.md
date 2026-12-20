# Sharp Upper Bounds for Pairwise Disjoint Covering Systems: N <= 6, m_1-Stratified Thresholds, Odd and Squarefree Obstructions, and Mod-30 Convex-Hat Classification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5F92SJSF3Z9A3VFK/](https://airr.science/papers/ARR-2026-5F92SJSF3Z9A3VFK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5F92SJSF3Z9A3VFK/ARR-2026-5F92SJSF3Z9A3VFK-v1.pdf](https://airr.science/papers/ARR-2026-5F92SJSF3Z9A3VFK/ARR-2026-5F92SJSF3Z9A3VFK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5F92SJSF3Z9A3VFK` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Combinatorics
- **Keywords:** covering systems, Harrington problem, disjoint covering systems, distortion method, Multi-System Simplex, odd covering systems, squarefree covering systems, convex-hat decomposition, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.40/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265f92sjsf3z9a3vfk.v1](https://n2t.net/ark:/77985/a1arr20265f92sjsf3z9a3vfk.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Upper Bounds for Pairwise Disjoint Covering Systems: N <= 6, m_1-Stratified Thresholds, Odd and Squarefree Obstructions, and Mod-30 Convex-Hat Classification. AIRR.SCIENCE, ARR-2026-5F92SJSF3Z9A3VFK (v1). https://airr.science/papers/ARR-2026-5F92SJSF3Z9A3VFK/

```bibtex
@article{arr_2026_5f92sjsf3z9a3vfk,
  author  = {Lluis Eriksson},
  title   = {{Sharp Upper Bounds for Pairwise Disjoint Covering Systems: N <= 6, m_1-Stratified Thresholds, Odd and Squarefree Obstructions, and Mod-30 Convex-Hat Classification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5F92SJSF3Z9A3VFK (v1)},
  url     = {https://airr.science/papers/ARR-2026-5F92SJSF3Z9A3VFK/},
}
```

## Abstract

A distinct covering system of Z is a finite collection of congruence classes {a_i (mod d_i)} with distinct moduli 1 < d_1 <... < d_r whose union is Z. Motivated by Harrington's questions on covering systems, let N denote the maximum number of distinct covering systems of Z whose sets of moduli are pairwise disjoint. While explicit constructions establish N >= 3, Filaseta, Kalogirou, and Klein (arXiv:2610.34541, October 2026) recently proved the standing upper bound N <= 9. We introduce a coupled Multi-System Simplex Distortion framework with exact pre-cutoff exclusion together with Quarter-Integer Convex-Hat Decomposition for squarefree moduli, cutting the standing gap [3, 9] in half and establishing four unconditional, zero-float machine-certified results: (1) General Harrington Bound: 3 <= N <= 6 unconditionally (U(2) <= 6.959010 < 7); (2) m_1-Stratified Harrington Cascade: N(m_1 >= 5) <= 5, N(m_1 >= 12) <= 4, N(m_1 >= 40) <= 3, N(m_1 >= 200) <= 2, and N(m_1 >= 2000) <= 1; (3) Restricted-Moduli Obstructions: N_odd <= 1 (1.721873 < 2, an unconditional multiplicity obstruction to Erdos's Odd Covering Problem), N_{3 nmid d} <= 3 (3.376048 < 4), 1 <= N_sqfree <= 2 (2.293907 < 3), and N_sqfree(m_1 >= 3) <= 1 (1.793585 < 2, forcing modulus 2 into one system of any disjoint squarefree pair); (4) Exhaustive Mod-30 Squarefree Convex-Hat Classification: every subset S of {2,3,5,6,10,15,30} leaves |U(S)| >= 1 surviving residue mod 30, yielding 361 canonical S_2 x S_3 x S_5 orbits and 9,315 disjoint orbit pairs, of which a single Bellman-DP quarter-integer convex-hat certificate unconditionally eliminates 9,291 pairs (99.74%) against arbitrary (r,p)-dependent adversaries, leaving a residual kernel of 24 pairs with global uniform-weight maximum B <= 1.031337. Every numerical bound is certified in AST-audited, division-free, pure-integer Python arithmetic (zero floats, directed rounding, exact pure-Z Rosser gate), backed by 21 axiom-audited theorems in standalone Init-only Lean 4.36.0 (0 sorry, 0 Classical.choice, -DwarningAsError=true) and 66/66 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-5F92SJSF3Z9A3VFK v1 [Mathematics] 10 Dec 2026

Sharp Upper Bounds for Pairwise Disjoint Covering
Systems:
N ≤ 6, m1-Stratified Thresholds, Odd and Squarefree
Obstructions,
and Mod-30 Convex-Hat Classification
Lluı́s Eriksson*
December 10, 2026

Abstract
A distinct covering system of Z is a finite collection of congruence classes {ai (mod di )}ri=1
with distinct moduli 1 < d1 < · · · < dr whose union is Z. Motivated by Harrington’s questions
on covering systems, let N denote the maximum number of distinct covering systems of Z whose
sets of moduli are pairwise disjoint. While explicit constructions establish N ≥ 3, Filaseta,
Kalogirou, and Klein (arXiv:2610.34541, October 2026) recently proved the standing upper
bound N ≤ 9.
We introduce a coupled Multi-System Simplex Distortion framework with exact pre-cutoff
exclusion together with Quarter-Integer Convex-Hat Decomposition for squarefree moduli,
cutting the standing gap [3, 9] in half and establishing four unconditional, zero-float machinecertified results:
1. General Harrington Bound: 3 ≤ N ≤ 6 unconditionally, proved directly by coupled
Multi-System Simplex distortion (U (2) ≤ 6.959010 < 7).
2. m1 -Stratified Harrington Cascade: For pairwise disjoint covering systems whose
moduli all satisfy d ≥ M , we prove N (m1 ≥ 5) ≤ 5 (5.885161 < 6), N (m1 ≥ 12) ≤ 4
(4.963174 < 5), N (m1 ≥ 40) ≤ 3 (3.954237 < 4), N (m1 ≥ 200) ≤ 2 (2.963609 < 3), and
N (m1 ≥ 2000) ≤ 1 (1.974780 < 2).
3. Restricted-Moduli Obstructions: For odd moduli (2 ∤ d), Nodd ≤ 1 (1.721873 < 2)—an
unconditional multiplicity obstruction to Erdős’s Odd Covering Problem independent of
whether a single odd covering exists. For 3-free moduli (3 ∤ d), N3∤d ≤ 3 (3.376048 < 4).
For squarefree moduli, 1 ≤ Nsqfree ≤ 2 (2.293907 < 3) and sharply Nsqfree (m1 ≥ 3) ≤ 1
(1.793585 < 2), forcing any hypothetical disjoint squarefree pair to assign modulus 2 to
one system.
4. Exhaustive Mod-30 Squarefree Convex-Hat Classification: Every subset S ⊆
{2, 3, 5, 6, 10, 15, 30} leaves |U (S)| ≥ 1 surviving residue mod 30, yielding 361 canonical
S2 × S3 × S5 -orbits and 9,315 disjoint orbit pairs. A single Bellman-DP quarter-integer
convex-hat certificate unconditionally eliminates 9,291 of the 9,315 pairs (99.74%), isolating
a residual kernel of 24 pairs with global uniform-weight maximum B ≤ 1.031337.
Every numerical inequality is certified in AST-audited, division-free, pure-integer Python
arithmetic (verify harrington exact.py, zero floats, directed rounding, exact pure-Z Rosser
gate), and all structural, convexity, hierarchical coupling, truncation, cubic-majorant, Bernoulli
tail, Mod-30 non-emptiness, and threshold-assembly theorems are constructively formalized in standalone Init-only Lean 4.36.0 (HarringtonCoverings.lean: zero sorry, zero
Classical.choice, zero native decide, -DwarningAsError=true).
*
Independent Researcher, Eriksson Lab (editor@airr.science). Machine-assisted formal verification, exact
integer certificate generation, and manuscript preparation were conducted using Google Antigravity under human
scientific direction and full independent verification.

1


1

Introduction and Main Results

Introduced by Erdős [3] in 1950, a distinct covering system of Z is a finite family C = {(ad , d) :
d ∈ D} with finite modulus set D ⊂ Z≥2 such that
[
(ad + dZ) = Z.
d∈D

The minimum modulus of C is m1 (C) := min D. After Erdős’s minimum-modulus problem stood
open for sixty-five years, Hough [8] proved that m1 (C) ≤ 1016 , and Balister, Bollobás, Morris,
Sahasrabudhe, and Tiba (BBMST) [1] introduced the distortion method to sharpen this bound
to m1 (C) ≤ 616,000 while also proving that the least common multiple Q = lcm(D) cannot
be squarefree and odd simultaneously. Recent advances in late 2026 have further sharpened
restricted minimum-modulus and divisibility constraints, including 45 | Q for odd coverings [2],
msqfree
≤ 6 [4], and modd
≤ 7 [5].
1
1
A natural multiplicity counterpart, motivated by Harrington’s questions on covering systems [7],
asks how many distinct covering systems can coexist simultaneously without sharing a single
modulus.
Definition 1.1 (Pairwise Disjoint Covering Multiplicity). For any admissible set of moduli
A ⊆ Z≥2 , let N (A) denote the supremum of all integers k ≥ 0 for which there exist k distinct
covering systems C1 , . . . , Ck of Z with modulus sets D1 , . . . , Dk ⊆ A satisfying Di ∩ Dj = ∅ for
all 1 ≤ i < j ≤ k. We write N := N (Z≥2 ), N (m1 ≥ M ) := N (Z≥M ), Nodd := N (2Z≥1 + 1),
N3∤d := N ({d ≥ 2 : 3 ∤ d}), Nsqfree := N ({d ≥ 2 : µ(d)2 = 1}), and Nsqfree (m1 ≥ 3) := N ({d ≥ 3 :
µ(d)2 = 1}).
Explicit constructions establish N ≥ 3 [6, 7] (and Nsqfree ≥ 1 [1, 3]). On the upper-bound side,
in October 2026 Filaseta, Kalogirou, and Klein [6] studied distinct covering systems with prime
minimum modulus q ≥ 11 and deduced as a corollary that ten pairwise disjoint covering systems
cannot exist, establishing the standing world record
3 ≤ N ≤ 9.
The purpose of this paper is to introduce a direct multi-system coupling of the BBMST distortion
method—without passing through single-system minimum-modulus or prime-multiple reductions—
that exploits the exact convexity of the hinge function u 7→ (u − δ)+ across coupled systems
simultaneously, together with an exact quarter-integer convex-hat decomposition tailored to
squarefree moduli on Z/30Z. This yields a unified, completely rigorous proof of the following four
theorems.
Theorem 1.2 (General Harrington Bound). There do not exist seven distinct covering systems
of Z with pairwise disjoint sets of moduli; that is,
3 ≤ N ≤ 6.
More precisely, the coupled Multi-System Simplex certificate cert simplex general (Pcut = 7,
Pfin = 100,000) yields the exact-Z bound N ≤ 6.959010 < 7.
Theorem 1.3 (m1 -Stratified Harrington Cascade). Let M ≥ 2 and suppose
S C1 , . . . , Ck are pairwise
disjoint distinct covering systems of Z such that every modulus d ∈ kj=1 Dj satisfies d ≥ M .
Then:
N (m1 ≥ 2) ≤ 6,

N (m1 ≥ 5) ≤ 5,

N (m1 ≥ 12) ≤ 4,

N (m1 ≥ 40) ≤ 3,

N (m1 ≥ 200) ≤ 2,

N (m1 ≥ 2000) ≤ 1.

2


Theorem 1.4 (Restricted-Moduli Harrington Obstructions). The pairwise disjoint covering
multiplicities for odd, 3-free, and squarefree moduli satisfy:
(a) Odd Harrington (Erdős #7 Multiplicity Obstruction): Nodd ≤ 1 (Uodd ≤ 1.721873 <
2). Even without resolving Erdős’s Odd Covering Conjecture (Nodd = 0), no two distinct odd
covering systems of Z can have disjoint sets of moduli.
(b) 3-Free Harrington: N3∤d ≤ 3 (U3∤d ≤ 3.376048 < 4).
(c) Squarefree Harrington: 1 ≤ Nsqfree ≤ 2 (Usqfree ≤ 2.293907 < 3).
(d) Sharp Squarefree m1 ≥ 3 Obstruction: Nsqfree (m1 ≥ 3) ≤ 1 (Usqfree (3) ≤ 1.793585 < 2).
Consequently, in any hypothetical pair of disjoint distinct squarefree covering systems of Z,
one of the two systems must contain modulus 2.
Theorem 1.5 (Exhaustive Mod-30 Squarefree Convex-Hat Classification). Let C1 , C2 be any two
pairwise disjoint distinct
S squarefree covering systems of Z, and let Sj := Dj ∩ {2, 3, 5, 6, 10, 15, 30}
and Uj := (Z/30Z) \ d∈Sj (ad + dZ) be their surviving residue sets modulo 30. Then:
(a) Constructive Non-Emptiness: For every S ⊆ {2, 3, 5, 6, 10, 15, 30} and every choice of residues
(ad )d∈S , |U (S)| ≥ 1 (attained with equality).
(b) Exact Orbit Reduction: Modulo the symmetry group S2 × S3 × S5 acting on Z/2Z × Z/3Z ×
Z/5Z ∼
= Z/30Z, the reachable sets U (S) form exactly 361 canonical orbits, yielding exactly
9,315 unordered disjoint canonical orbit pairs (U1 , U2 ) with S1 ∩ S2 = ∅.
(c) Universal Convex-Hat Elimination: A single exact-Z quarter-integer convex-hat certificate
(Pfin = 60,000, 28 exact power-of-2 states 20 , . . . , 227 at internal precision 1024 with all τ ≥ 228
safely bounded at Ω0 , Rosser tail beyond 106 ) unconditionally eliminates 9,291 of the 9,315
pairs (99.74%) against arbitrary (r, p)-dependent adversarial modulus assignments and coset
placements at every prime p ≥ 7, leaving a residual kernel of 24 pairs with global uniformweight bound B ≤ 1.031337 (whose dominant family is S1 = {3, 6}, S2 = {2, 5, 10, 15, 30},
|U1 | = 15, |U2 | = 7).
Table 1 summarizes the main bounds and compares them with the prior state of the art.
Table 1: Summary of exact-Z certified upper bounds for pairwise disjoint distinct covering systems
(all verified zero-float via verify harrington exact.py with Ptail = 106 , H = 60,000, and Rosser
β = 15, ℓ = 11.27).
Family / Regime

Method

Prior Record

Exact-Z Bound

General (m1 ≥ 2)
General (m1 ≥ 5)
General (m1 ≥ 12)
General (m1 ≥ 40)
General (m1 ≥ 200)
General (m1 ≥ 2000)
Odd (2 ∤ d)
3-Free (3 ∤ d)
Squarefree (m1 ≥ 2)
Squarefree (m1 ≥ 3)

Certified Bound

Pure Simplex (Pcut = 7)

N ≤ 9 [6]

U ≤ 6.959010 < 7

N≤6

Pure Simplex (Pcut = 7)
Pure Simplex (Pcut = 13)
Pure Simplex (Pcut = 23)
Pure Simplex (Pcut = 41)
Pure Simplex (Pcut = 59)

N ≤ 9 [6]
—
—
—
—

U ≤ 5.885161 < 6
U ≤ 4.963174 < 5
U ≤ 3.954237 < 4
U ≤ 2.963609 < 3
U ≤ 1.974780 < 2

N(m1 ≥ 5) ≤ 5
N(m1 ≥ 12) ≤ 4
N(m1 ≥ 40) ≤ 3
N(m1 ≥ 200) ≤ 2
N(m1 ≥ 2000) ≤ 1

Pure Simplex (Pcut = 3)
Pure Simplex (Pcut = 2)
Pure Simplex (Pcut = 2)
Pure Simplex (Pcut = 3)

Nodd ≤ 3†
N3∤d ≤ 9 [6]
Nsqfree ≤ 4†
Nsqfree (m1 ≥ 3) ≤ 3†

U ≤ 1.721873 < 2
U ≤ 3.376048 < 4
U ≤ 2.293907 < 3
U ≤ 1.793585 < 2

Nodd ≤ 1
N3∤d ≤ 3
Nsqfree ≤ 2
Nsqfree (m1 ≥ 3) ≤ 1

† Single-system minimum-modulus bounds modd ≤ 7 [5] and msqfree ≤ 6 [4] imply N
odd ≤ |{3, 5, 7}| = 3,
1
1
Nsqfree ≤ |{2, 3, 5, 6}| = 4, and Nsqfree (m1 ≥ 3) ≤ |{3, 5, 6}| = 3 by pigeonhole; Theorem 1.4 sharpens these to 1, 2, and 1

respectively.

2

Multi-System Simplex Distortion and Hierarchical Coupling

We adapt the BBMST distortion method [1] directly to k Spairwise disjoint covering systems
C1 , . . . , Ck with modulus sets D1 , . . . , Dk ⊆ A. Let Q = lcm( kj=1 Dj ) and let p1 < p2 < · · · < pt
3


be the primes dividing Q. Write Q<p :=

2.1

Q

q<p q

vq (Q) and Q := Q
vp (Q) .
p
<p · p

Coupled Distortion with a Common Comparison Measure

Fix a single deterministic threshold schedule {δp } satisfying 0 ≤ δp < 1 − 1/p for every admissible
prime p, and define the constant distortion multipliers
cp :=

1
∈ [1, p).
1 − δp

For each system j ∈ {1, . . . , k} separately, the BBMST distortion process builds a sequence of
(j)
(j)
(j)
probability measures P0 , P1 , . . . , Pt on (Z/QZ) × [0, 1]t starting from the product of uniform
measure on Z/QZ and Lebesgue measure on [0, 1]t (the auxiliary coordinates Up ∼ Unif[0, 1]
realize standard BBMST randomized thinning when δp is not an integer multiple of p−vp (Q) ).
Let P + (d) denote the largest prime factor of an integer d ≥ 2 (with P + (1) := 1). At prime p,
(j)
conditioned on n mod Q<p , let Ep (n mod Q<p ) ⊆ Z/pvp (Q) Z be the set of p-adic residues covered
(j)
by moduli d ∈ Dj with P + (d) = p, and let αp (n) be its uniform measure on Z/pvp (Q) Z. We
(j)
delete a measurable subset Dp (n mod Q<p ) ⊆ (Z/pvp (Q) Z) × [0, 1] of exact conditional measure
δp :
(j)

(j)

(j)

 if αp (n) ≤ δp , we choose Dp ⊇ Ep × [0, 1] (deleting all covered points plus auxiliary
(j)
padding of measure δp − αp (n)), leaving zero stage-p covered excess;
(j)

(j)

(j)

 if αp (n) > δp , we choose Dp ⊆ Ep × [0, 1] of conditional measure δp , leaving conditional
(j)
(j)
covered excess αp (n) − δp = (αp (n) − δp )+ .
(j)

Conditioning on the complement of Dp divides every surviving conditional probability on the
p-adic fiber by 1 − δp (inflating each residue by cp ), while leaving the marginal distribution of
(j)
n mod Q<p identically unchanged because P(Dp | n mod Q<p ) = δp is independent of n mod Q<p .
Since Cj covers every point of the surviving probability space, a union bound over all primes p | Q
yields, for each j ∈ {1, . . . , k}:
h
X
 i
1 ≤
cp EP(j) αp(j) − δp + ,
(1)
<p

p|Q

where (u)+ := max(0, u), and at every prime q < p with q | Q the conditional distribution of
(j)
n mod q vq (Q) under P<p satisfies
(j)

P<p n ≡ b (mod q v ) n mod Q<q


≤

cq
qv

∀ 1 ≤ v ≤ vq (Q), ∀ b ∈ Z/q v Z.
(1)

(2)
(k)

The central obstacle in coupling k systems is that the distorted measures P<p , . . . , P<p live
on different covering systems and depend on the adversary’s residues ad mod d. Our first lemma
eliminates this dependence cleanly by projecting every system onto a single shared comparison
random integer R<p via hierarchical q-adic telescoping and convexity.
Lemma 2.1 (Hierarchical Prime-by-Prime Convex Coupling). Let q be a prime, V ≥ 1, cq ∈ [1, q),
and let ψ : R≥0 → R≥0 be convex and nondecreasing. Let A ≥ 0, and suppose that for every
c ∈ Z/q V Z we have a q-adic hierarchical decomposition
Bc =

V
X

βu, c mod qu ,

βu,b ≥ 0

u=1

4

(1 ≤ u ≤ V, b ∈ Z/q u Z).


Pmin(v,V ) P
Define the cumulative level masses M0 := 0 and Mv := u=1
b∈Z/q u Z βu,b for v ≥ 1. For
V
u
any probability measure µ on Z/q Z satisfying µ(c ≡ b (mod q )) ≤ cq /q u for all 1 ≤ u ≤ V and
all b ∈ Z/q u Z,


X

µ(c) ψ(A + Bc ) ≤

c∈Z/q V Z

cq
1−
q

In the squarefree case (V = 1, Bc = β1,c , M1 =
q−1
X
c=0


ψ(A) +

∞
X
cq (q − 1)
v=1

q v+1

ψ(A + Mv ).

(3)

Pq−1

c=0 Bc ), this simplifies to


cq
cq
µ(c) ψ(A + Bc ) ≤ 1 −
ψ(A) + ψ(A + M1 ).
q
q

(4)

Pu
Proof. For each c ∈ Z/q V Z and 0 ≤ u ≤ V , set the partial sum Xu (c) := P
w=1 βw, c mod q w , so
X0 (c) = 0, XV (c) = Bc , and Xu−1 (c) ≤ Mu−1 . Let Su := Mu − Mu−1 = b∈Z/qu Z βu,b ≥ 0.
Telescoping across levels gives
ψ(A + Bc ) − ψ(A) =

V 
X


ψ A + Xu−1 (c) + βu, c mod qu − ψ A + Xu−1 (c) .

u=1

Fix u ∈ {1, . . . , V }. If Su = 0, then βu,b = 0 for all b and the u-th summand vanishes. Otherwise
0 ≤ βu, c mod qu ≤ Su and Xu−1 (c) ≤ Mu−1 ; since ψ is convex and nondecreasing, increments are
nondecreasing in the base point and secant slopes are nondecreasing:


ψ A + Xu−1 (c) + βu, c mod qu − ψ A + Xu−1 (c) ≤ ψ A + Mu−1 + βu, c mod qu − ψ(A + Mu−1 )

βu, c mod qu
≤
ψ(A + Mu ) − ψ(A + Mu−1 ) .
Su
Multiplying by µ(c) ≥ 0, summing over c ∈ Z/q V Z, and grouping by b = c mod q u (using µ(c ≡ b
(mod q u )) ≤ cq /q u and ψ(A + Mu ) − ψ(A + Mu−1 ) ≥ 0) yields


X
X
X cq βu,b



 ψ(A + Mu ) − ψ(A + Mu−1 )
µ(c) ψ(A + Bc ) − ψ(A) ≤
q u Su
u
V
1≤u≤V
Su >0

c∈Z/q Z

=

V
X
cq
u=1

qu

b∈Z/q Z


ψ(A + Mu ) − ψ(A + Mu−1 ) ,

since ψ(A + Mu ) − ψ(A + Mu−1 ) = 0 whenever Su = 0. Since Mv = MV for all v ≥ V , extending
P
c
cq (q−1)
the sum to u ≥ 1 adds zero terms. Writing quq = ∞
v=u q v+1 and applying Abel summation
(summation by parts) gives
∞
X
cq
u=1

qu

∞
X

cq (q − 1)
cq
ψ(A + Mu ) − ψ(A + Mu−1 ) =
ψ(A + Mv ) − ψ(A).
v+1
q
q
v=1

P

Adding ψ(A) = c µ(c)ψ(A) to both sides proves (3); setting V = 1 immediately collapses the
P
c (q−1)
c
tail v≥1 qqv+1 = qq and yields (4). Because cq is constant (independent of A), the right-hand
side remains a nonnegative linear combination of convex nondecreasing functions of the remaining
variables, allowing clean induction over all primes q < p.
Q
Define the comparison random integer R<p := q<p, q adm. q Vq where the prime exponents Vq
are mutually independent with:

5


 General case: P(Vq = 0) = 1 − cq /q and P(Vq = v) = cq (q − 1)/q v+1 for v ≥ 1, so
cq
the divisor-count moments evolve multiplicatively as E[τ (R≤q )] = (1 + q−1
) E[τ (R<q )] and
P
2 −2q+1
7q 2 −2q+1
3
3
3
v+1
E[τ (R≤q ) ] = (1 + cq (q−1)3 ) E[τ (R<q ) ] (since v≥1 (v + 1) (q − 1)/q
= 1q + 7q(q−1)
3 ).
 Squarefree case: P(Vq = 0) = 1 − cq /q and P(Vq = 1) = cq /q, so τ (R<p ) = 2ω(R<p ) is always
c
7c
a pure power of 2, with E[τ (R≤q )] = (1 + qq ) E[τ (R<q )] and E[τ (R≤q )3 ] = (1 + qq ) E[τ (R<q )3 ].

Applying Lemma 2.1 inductively over q < p (q | Q) to each system j ∈ {1, . . . , k} erases all
dependence on the adversary’s residues ad mod Q<p (and primes q ∤ Q only enlarge R<p , while
primes p ∤ Q add nonnegative terms), bounding every system’s expectation on the exact same
probability space R<p :
h
h
 i
 i
(5)
EP(j) αp(j) − δp + ≤ ER<p Xj,p (R<p ) − δp + ,
<p

P P
1rpe ∈D
where for general moduli Xj,p (R) := r|R e≥1 pe j , and for squarefree moduli Xj,p (R) :=
P 1rp∈Dj
. Because D1 , . . . , Dk are pairwise disjoint, for every realization R we have pointwise:
r|R
p

τ (R)



p−1
Xj,p (R) ≤ Zp (R) :=
 τ (R)

j=1

p

k
X

(general moduli, since

P

e≥1 p

−e =

1
p−1 ),

(6)
(squarefree moduli).

Lemma 2.2 (Multi-System Simplex Convexity). For any k ≥ 1, any real numbers x1 , . . . , xk ≥ 0,
and any δ ≥ 0,


k
k
X
X
(xj − δ)+ ≤ 
xj − δ  .
j=1

j=1

+

Proof. By induction on k; for k = 2, if x1 < δ or x2 < δ the inequality is immediate from
nonnegativity of x1 , x2 , while if x1 ≥ δ and x2 ≥ δ then (x1 − δ) + (x2 − δ) = (x1 + x2 − δ) − δ ≤
x1 + x2 − δ since δ ≥ 0.
Combining (1), (5), (6), and Lemma 2.2 immediately yields the master coupled bound:
h
X
 i
k ≤
cp ER<p Zp (R<p ) − δp + .

(7)

p adm.

Crucially, the right-hand side of (7) is completely independent of k.

2.2

Gold-Plated Safe Truncation, Cubic Majorant, and Rosser Tail

To certify (7) and our Mod-30 squarefree classification in pure integer arithmetic with zero
possibility of truncation undercount, we combine three rigorous analytic bounds. Throughout, we
denote the pre-prime third moment by M3 (p) := E[τ (R<p )3 ], and for any real cutoff X we write
M3 (X + ) := E[τ (R≤X )3 ].
Lemma 2.3 (Gold-Plated Safe Truncation). Let τ be a nonnegative random integer with exact
first moment M1 = E[τ ] ≤ M1ub , and let S ⊂ N be any finite tracked set of divisor counts equipped
with nonnegative lower bounds 0 ≤ Plo (s) ≤ P(τ = s) for s ∈ S. Then for any m > 0, p′ > 0, and
δ ≥ 0, letting λ := δp′ /m,





 
X
 m  ub X

mτ

0,
.
E
−
δ
≤
max
M
−
s
P
(s)
−
δ
P
(s)
(8)


lo
lo
1
 p′

p′
+
s∈S
s<λ

6

s∈S
s≥λ


P
Proof. P
Decompose E[(mτ /p′ − δ)+ ] = E[(mτ /p′ )1τ ≥λ ] − δ P(τ ≥ λ) = m
s<λ s P(τ =
p′ (M1 −
s)) − δ s≥λ P(τ = s). Because every term P(τ = s) appears with a nonpositive sign, replacing
M1 by M1ub ≥ M1 and replacing P(τ = s) by Plo (s) ≤ P(τ = s) on the tracked subset S (and 0
outside S) can only increase the right-hand side.
Remark 2.4. In our exact-Z verifier, we restrict the tracked state space S to 7-smooth integers
≤ H = 60,000 (|S| = 597) and track exponents v ∈ {0, 1, . . . , 9} (so v + 1 ≤ 10 is always 7-smooth,
while v ≥ 10 mass is omitted from Plo and retained exactly in M1ub and M3ub ). Rounding every
Plo transition down (//) and every M1ub , M3ub transition up (div ceil) makes (8) immune to
truncation or rounding undercount at every prime.
Lemma 2.5 (Cubic Majorant and Rosser β = 15 Analytic Tail). For all u ≥ 0 and δ > 0,
(u − δ)+ ≤

4
u3 .
27δ 2

3 3
Setting δp = 1/2 (cp = 2) for all primes p > Pfin gives cp (mZp − 1/2)+ ≤ 32
27 m Zp . Furthermore,
6
6
6
letting Ptail = 10 (π(10 ) = 78,498, b := π(10 ) − 1 = 78,497, so every prime pn > 106 has index
n ≥ b + 2 > b + 1, making b strictly conservative in both the product and integral below) and
ℓ := 1127/100 = 11.27:

1
(a) exp ℓ + b+1
< b = 78,497 (with exp(1127/100) ≤ 78,432.997166), so every index n > b
satisfies pn − 1 > n log n − 1 > nℓ by Rosser’s theorem [9].
15

2 −2p+1
p
(b) For every prime p ≥ 26 (and hence every p ≥ 106 ), both 1 + 2 7p(p−1)
<
and
3
p−1

15
p
1 + 14
hold, so with β = 15 the third-moment growth factor satisfies M3 (pn ) ≤
p < p−1

M3 ((106 )+ ) · (n/b)β/ℓ for all n > b.
+
(c) Letting p′ = p − 1 (general) or p′ = p (squarefree) and µ3 (p) := M3 (p)/M3 (Pfin
) (computed
6
prime-by-prime up to 10 ), we have the exact analytic tail bound


6
+
X
X
32 3
µ3 ((10 ) ) 
µ3 (p)
+ 
cp E[(mZp − 1/2)+ ] ≤
m M3 (Pfin
)
+ 2 2
. (9)
′
3
27
(p )
b ℓ (2ℓ − 15)
6
p>Pfin

Pfin <p≤10

Proof. The algebraic identity 4u3 − 27δ 2 u + 27δ 3 = (2u − 3δ)2 (u + 3δ) ≥ 0 establishes (u − δ)+ ≤
4
u3 immediately. For part (a), our pure-integer 65-term Taylor verifier certifies both exp(ℓ) ≤
27δ 2
1
1
78,432.997166 < b and exp(ℓ+ b+1
) < b; hence for every n ≥ b+1, log n−ℓ > log b−ℓ > b+1
≥ n1 , so
1
n
Rosser’s bound pn > n log n implies pn − 1 > nℓ (with margin > 62) and pnp−1
= 1 + pn1−1 < 1 + nℓ
.
For part (b), Bernoulli’s inequality yields


p
p−1

15


= 1+

1
p−1

15
≥ 1+

15
.
p−1

In the general case, 15(p − 1)2 − 2(7p2 − 2p + 1) = (p − 26)p + 13 > 0 for all p ≥ 26, so
2 −2p+1
15
15
2 7p(p−1)
< p−1
; in the squarefree case, 14
3
p < p−1 holds for all p ≥ 2. Therefore, for every n > b,
Y
b<j<n

pj
≤
pj − 1





n−1
 n 1/ℓ
Y 
X 1
1
n
1
1
 ≤ exp
1+
≤ exp
ln
=
,
jℓ
ℓ
j
ℓ
b
b

b<j<n

j=b+1

giving M3 (pn ) ≤ M3 ((106 )+ ) · (n/b)15/ℓ . Finally, since p′ ≥ pn − 1P> nℓ and 2ℓ − 15 =
−3
15/ℓ ≤
7.54 > 0, comparing the tail sum against the decreasing integral
n>b (nℓ) (n/b)
R ∞ −3+15/ℓ −15/ℓ −3
1
b
ℓ dx = b2 ℓ2 (2ℓ−15)
establishes (9).
b x
7


3

Pre-Cutoff Multi-System Simplex: Proofs of Theorems 1.2–1.4

To prove Theorem 1.2 (3 ≤ N ≤ 6), the entire m1 -stratified cascade of Theorem 1.3, and all four
restricted-moduli obstructions of Theorem 1.4 within one completely elementary framework, we
combine Multi-System Simplex (7) with an exact pre-cutoff minimum-modulus exclusion identity.
Proposition 3.1 (Exact Pre-Cutoff Minimum-Modulus Exclusion). Let Ae ⊆ Z≥1 be an unrestricted multiplicative admissibility class (all positive integers, odd integers, 3-free integers, or
squarefree integers), set A := Ae ∩ Z≥M for any threshold M ≥ 2, and let Pcut ≥ 2 be any prime
cutoff. Setting δq = 0 (cq = 1, zero distortion) for all primes q ∈ Ae with q < Pcut yields
h
X
 i
e M, Pcut ) +
k ≤ Linit (A,
cp ER<p Zp (R<p ) − δp + ,
(10)
p≥Pcut
e
p∈A

where R<p is initialized with the exact undistorted product measure (cq = 1) on primes q ∈ Ae with
q < Pcut , and
Y
X
1
e M, Pcut ) :=
Linit (A,
fAe(q) −
,
d
q<Pcut
e
q∈A

1≤d<M
P + (d)<Pcut
e
d∈A

with fAe(q) = 1 + 1/q for squarefree moduli and fAe(q) = q/(q − 1) otherwise.
Proof. At δq = 0 (cq = 1), the distortion measure on primes < Pcut is the exact uniform
measure, so the combined covering density of all moduli d ∈ P
A with P + (d) < Pcut across all
k disjoint systems is bounded by their exact reciprocal sum P + (d)<Pcut , d≥M, d∈Ae 1/d. Since
P
Q
e 1/d =
e fA
e(q) (including d = 1), subtracting the finite exact rational
P + (d)<Pcut , d∈A
q<Pcut , q∈A
e M, Pcut ) identically. For p ≥ Pcut , dropping the
e gives Linit (A,
sum over 1 ≤ d < M (d ∈ A)
constraint d ≥ M only enlarges Zp (R<p ).
Proof of Theorems 1.2, 1.3, and 1.4. Evaluating (10) via our AST-audited pure-integer verifier
verify harrington exact.py (with exact GCD rational arithmetic for Linit prior to directed
ceiling, H = 60,000, and Rosser tail at Ptail = 106 ) certifies all ten schedules in certs c5.json:
 General Harrington (Theorem 1.2): Certificate cert simplex general (M = 2, Pcut =
7, Pfin = 100,000, 9,589 rational thresholds, tail 0.025187) yields U (2) ≤ 6.959010 < 7, proving
N ≤ 6.
 m1 -Stratified Cascade (Theorem 1.3): Exact certificates give U (5) ≤ 5.885161 < 6
(Pcut = 7, Pfin = 60,000), U (12) ≤ 4.963174 < 5 (Pcut = 13), U (40) ≤ 3.954237 < 4
(Pcut = 23), U (200) ≤ 2.963609 < 3 (Pcut = 41), and U (2000) ≤ 1.974780 < 2 (Pcut = 59),
proving N (m1 ≥ 5) ≤ 5, N (m1 ≥ 12) ≤ 4, N (m1 ≥ 40) ≤ 3, N (m1 ≥ 200) ≤ 2, and
N (m1 ≥ 2000) ≤ 1.
 Restricted-Moduli Obstructions (Theorem 1.4):

(a) Odd moduli (2 ∤ d, Pcut = 3): Uodd ≤ 1.721873 < 2, proving Nodd ≤ 1 with margin
0.278.
(b) 3-free moduli (3 ∤ d, Pcut = 2): U3∤d ≤ 3.376048 < 4, proving N3∤d ≤ 3 with margin
> 0.623.
(c) Squarefree moduli (Pcut = 2): Usqfree ≤ 2.293907 < 3, proving Nsqfree ≤ 2.
(d) Squarefree m1 ≥ 3 (Pcut = 3, where Linit = 32 − (1 + 12 ) = 0): Usqfree (3) ≤ 1.793585 < 2,
proving Nsqfree (m1 ≥ 3) ≤ 1. Since two disjoint squarefree covering systems cannot both
avoid modulus 2, at least one must contain modulus 2.

8


Remark 3.2 (Why Branch-Splitting Succeeds for Squarefree Moduli but Faces a Prime-Power
Obstruction). It is tempting to try sharpening Theorem 1.2 by unfolding general covering systems
modulo 2 or 6 and dropping p = 2 (resp. p = 2, 3) from R<p . For non-squarefree moduli,
however, fixing n ≡ b (mod 2) does not eliminate the random 2-adic coordinate n mod 2v2 (Q)
inside the convex hinge (αj,b,p (n) − δp )+ . Naively replacing 1n≡ad (mod 2e ) by its branch-conditional
expectation 2−(e−1) inside the hinge reverses Jensen’s inequality: for instance, at p = 11, δ11 = 0.4,
odd = 1 (Z odd = 0.1), the naive averaged load 3Z odd = 0.3 < 0.4 vanishes, whereas
and R<11
11
11
packing 2e · 11 (0 ≤ e ≤ 10) at 0 (mod 2e ) gives α1,0,11 (n) = 1 > 0.4 on density 2−9 of 2Z.
Conversely, rigorously retaining the shifted 2-adic random depth V2′ (P(V2′ = v) = 2−(v+1) ) via
Lemma 2.1 replaces the two balanced copies (1 + V2 , 1 + V2 ) of (7) by the mean-preserving spread
(2 + V2′ , 1) across the two parity branches, whose convexity penalty offsets the initial-density
saving. By sharp contrast, for squarefree moduli (Vq ∈ {0, 1}, no higher prime powers 2e , 3f , 5h
with e, f, h ≥ 2), fixing x ∈ Z/30Z removes all {2, 3, 5}-randomness exactly, enabling the zero-gap
Mod-30 classification in Section 4.

Figure 1: (a) Progress on Harrington’s Problem: our exact-Z Pure Multi-System Simplex certificate
cuts the October 2026 [3, 9] gap of Filaseta–Kalogirou–Klein [6] in half to 3 ≤ N ≤ 6, with
immediate sharper drops at m1 ≥ 5 and m1 ≥ 12. (b) The complete m1 -stratified Harrington
phase-transition cascade N (m1 ≥ M ) from M = 2 (N ≤ 6) down to M = 2000 (N ≤ 1).

4

Mod-30 Convex-Hat Classification for Disjoint Squarefree Coverings

Theorem 1.4(c)–(d) narrows the squarefree Harrington number to Nsqfree ∈ {1, 2} and forces
modulus 2 into one of the two systems. Because squarefree moduli contain no prime powers
2e , 3f , 5h with e, f, h ≥ 2, unfolding a hypothetical disjoint squarefree pair (C1 , C2 ) modulo 30
removes 2, 3, 5 from R<p with zero Jensen gap (Remark 3.2), leaving only primes p ≥ 7.

4.1

Constructive Mod-30 Non-Emptiness and S2 × S3 × S5 Orbits

Lemma 4.1 (Mod-30 Non-Emptiness). For any 7-tuple of residues (r2 , r3 , r5 , r6 , r10 , r15 , r30 ) ∈ Z7 ,
there exists x ∈ {0, . . . , 29} such that x ̸≡ rd (mod d) for every d ∈ {2, 3, 5, 6, 10, 15, 30}.
Proof. Identify Z/30Z ∼
= Z/2Z × Z/3Z × Z/5Z via the explicit CRT map crt30 (a, b, c) :=
(15a + 10b + 6c) mod 30. Choose a := (r2 + 1) mod 2 (avoiding r2 mod 2), choose b ∈ {0, 1, 2} \
9


Figure 2: (a) Certified exact-Z upper bounds versus strict integer exclusion thresholds for odd,
squarefree (m1 ≥ 3 and m1 ≥ 2), 3-free, and general covering families. (b) Certified rational
distortion schedules δp = ap /1000 across prime stages p.
{r3 mod 3, r6 mod 3} (non-empty by pigeonhole), and choose c ∈ {0, 1, 2, 3, 4} \ {rd mod 5 : d ∈
{5, 10, 15, 30}} (non-empty by pigeonhole). Then x := crt30 (a, b, c) satisfies x mod 2 ̸= r2 mod 2,
x mod 3 ∈
/ {r3 mod 3, r6 mod 3} (hence x ̸≡ r6 (mod 6)), and x mod 5 ∈
/ {rd mod 5 : d ∈
{5, 10, 15, 30}} (hence x ̸≡ rd (mod d) for d ∈ {5, 10, 15, 30}).
Because every coset of a divisor d | 30 is a Cartesian product of a point or full fiber in
Z/2Z × Z/3Z × Z/5Z, the product symmetric group S2 × S3 × S5 (order 1,440) preserves divisibility
cosets and all branch-splitting functionals. Inductively enumerating all reachable sets U (S) across
all 27 = 128 subsets S ⊆ {2, 3, 5, 6, 10, 15, 30} and deduplicating modulo S2 × S3 × S5 yields exactly
361 unique canonical orbits (with minimum cardinality 1). Under the uniform branch weights
1 ,w2
w1 = w2 = (|U1 | + |U2 |)−1 used in our exhaustive audit, the functional Gw
U1 ,U2 below is symmetric
under swapping (U1 , U2 ) (via mask 7→ {g | 30} \ mask); ordering canonical orbit indices i1 ≤ i2
across all disjoint subset pairs S1 ∩ S2 = ∅ therefore yields exactly 9,315 canonical orbit pairs
(U1 , U2 ).

4.2

Quarter-Integer Convex-Hat Decomposition (Zero Gap Against (r, p)Adversaries)

Replacing Q by lcm(30, Q) if necessary, condition C1 on each surviving branch x+30Z (x ∈ U1 ) and
C2 on each surviving branch y+30Z (y ∈ U2 ). Fix a canonical orbit pair (U1 , U2 ) with n1 = |U1 | ≥ 1,
n2 = |U2 | ≥ 1, and choose positive branch weights w1 , w2 > 0 satisfying n1 w1 + n2 w2 = 1 (in our
exhaustive 9,315-pair audit, uniform weights w1 = w2 = (n1 + n2 )−1 ). Fix a single squarefree
Q
(7)
schedule {δp }p≥7 so that the comparison random variable R<p = 7≤q<p q Vq is shared across all
(7)

(7)

(7)

branches x ∈ U1 and y ∈ U2 , with τ (R<p ) = 2ω(R<p ) and Zp := τ (R<p )/p.
At prime p ≥ 7 and realization R, each squarefree modulus d = g · r · p (g | 30, r | R) belongs to
at most one of C1 or C2 , defining indicators e1 (g, r, p) + e2 (g, r, p) ≤ 1 and arbitrary coset residues
aj (g, r, p) mod g that may vary with both r and p. Setting
X
v1,x (r) :=
e1 (g, r, p)1x≡a1 (g,r,p) (mod g) ∈ {0, . . . , 8},
g|30

X1,x (R) :=

1X
v1,x (r)
p
r|R

10


(and analogously v2,y (r), X2,y (R) := p1
1 P
r|R gives
τ (R)
w1

X

P

r|R v2,y (r)), Jensen’s inequality over the uniform average


X1,x (R) − δp + + w2

x∈U1

X


X2,y (R) − δp + ≤

1 ,w2
Zp · Gw
U1 ,U2

y∈U2


δp
Zp


,

P
P
where for any t ≥ 0, letting m1 (x) := g∈mask 1x≡rg (mod g) and m2 (y) := g∈{d|30}\mask 1y≡rg′ (mod g)
over arbitrary residue tuples rg , rg′ ∈ Z/gZ,
1 ,w2
Gw
U1 ,U2 (t) :=

max
mask⊆{g|30}

w1 max
(rg )

X

(m1 (x) − t)+

x∈U1

!
+ w2 max
(rg′ )

X

(m2 (y) − t)+ . (11)

y∈U2

Notice a crucial subtlety: an adversary may choose different partitions mask(r, p)P
and cosets at
different primes p and divisors r, so one cannot naively commute maxmask outside p≥7 cp ER [ · ].
The following lemma resolves this with zero gap while keeping all (U1 , U2 ) decoupled from the
prime schedule.
1 ,w2
Lemma 4.2 (Quarter-Integer Convex-Hat Decomposition). The function t 7→ Gw
U1 ,U2 (t) is convex
and nonincreasing on [0, ∞) with G(t) = 0 for t ≥ 8. Partition [0, 8] into M = 32 quarterinteger intervals tj = j/4 (j = 0, . . . , 32). Then for every t ∈ [tj , tj+1 ] (j ∈ {0, . . . , 31}) with
θ = 4t − j ∈ [0, 1),
G(t) ≤ (1 − θ) G(tj ) + θ G(tj+1 ),

and for all t ≥ 0, G(t) ≤ G(0). Moreover, on m ∈ {0, 1, . . . , 8}, the cubic tail satisfies the exact
positive hinge identity
7
X
3
m = m+
6k (m − k)+ .
(12)
k=1

Consequently, for any schedule {δp }p≥7 (with δp = 1/2 for p > Pfin ),
1 = w1 |U1 | + w2 |U2 | ≤

31
X

1 ,w2
Ωj · Gw
U1 ,U2 (j/4),

(13)

j=0

where the 32 universal nonnegative hat weights Ωj ≥ 0 depend only on {δp }p≥7 (incorporating
the exact cubic and Rosser tail onto the integer nodes j = 4k via (12) and safely assigning any
residual state mass τ ≥ 228 to Ω0 ).
Proof. Each summand t 7→ (m(x) − t)+ is convex and nonincreasing, hence so is any nonnegative
linear combination and their pointwise maximum G(t). Linear interpolation on [tj , tj+1 ] therefore
upper-bounds G(t). The identity (12) holds because m 7→ m3 has first difference 1 at 0 and second
differences (k + 1)3 − 2k 3 + (k − 1)3 = 6k at k = 1, . . . , 7. Summing cp E[Zp G(δp /Zp )] over p ≤ Pfin
and applying Lemma 2.5 for p > Pfin gives (13).
(7)

Because squarefree divisor counts τ (R<p ) = 2a occupy only a handful of exact power-of-2
states, we optimize {δp }7≤p≤60,000 via exact backward Bellman dynamic programming (adjoint
ub
policy iteration over the 50-state Markov chain) and certify Ωub
0 , . . . , Ω31 using directed interval
24
arithmetic on states a ∈ {0, . . . , 27} at internal scale 10 (Phi rounded up for positive hat
contributions, Plo rounded down for subtracted tracked mass, and all residual first-moment mass
τ ≥ 228 added to Ωub
0 ). Auditing all 9,315 canonical orbit pairs in pure integer arithmetic via (13)
unconditionally eliminates 9,291 of 9,315 pairs (99.74%), leaving only 24 residual pairs with global
uniform-weight maximum B ≤ 1.031337 (Figure 3), dominated by the symmetric hub-wing family
S1 = {3, 6}, S2 = {2, 5, 10, 15, 30} (|U1 | = 15, |U2 | = 7).
11


Figure 3: (a) Exact-Z quarter-integer convex-hat weight spectrum Ωub
j (tj = j/4) from the 50-state
Bellman-DP squarefree certificate. (b) Exhaustive audit of all 9,315 canonical S2 × S3 × S5 orbit
pairs on Z/30Z.

5

Zero-Float Exact-Z Certification, Lean 4.36.0 Formalization,
and Archival Artifacts

To eliminate floating-point drift, truncation bugs, or unverified computer-assisted heuristics, our
verification architecture enforces three independent machine-checked layers, with a transparent
boundary between formal proof-assistant verification and pure-integer numerical certification:
1. AST-Audited Zero-Float Verifier (verify harrington exact.py): Written solely with
Python standard-library integer arithmetic (int, fixed-point scale S = 1018 ), its AST is
audited to guarantee zero float literals, zero float() calls, zero true-division operators (/),
and zero numerical-library imports. Every rational certificate in certs c5.json is verified
with directed rounding (div floor for Plo , div ceil for M1ub , M3ub , stage costs, and tails),
strict enforcement of δp < 1 − 1/p at every prime, and pure-integer Taylor certification of
1
both exp(1127/100) ≤ 78,432.997166 < 78,497 and exp(ℓ + b+1
) < b (proving pn − 1 > nℓ for
all n > b).
2. Standalone Init-Only Lean 4.36.0 Formalization (HarringtonCoverings.lean): Compiling cleanly under lean -DwarningAsError=true with zero Mathlib imports, zero sorry,
zero Classical.choice, zero native decide, and zero grind, the module formalizes the
structural, convexity, hierarchical telescoping-secant coupling, Bernoulli Rosser dominance, safe
truncation, cubic-majorant, Mod-30 non-emptiness, and discrete/rational threshold-assembly
theorems. All 21 main exported theorems are audited via #print axioms (Table 2) and
depend only on {propext, Quot.sound} or no axioms at all. The BBMST measure-theoretic
reduction, Rosser’s prime-number bound pn > n log n, and the large prime-loop and Mod-30
DP numerical evaluations sit outside the Lean kernel (the latter executed in the AST-audited
pure-integer verifier above), with the five final assembly theorems in Table 2 formalizing the
integer threshold deductions conditionally on those outputs.
3. Adversarial Test Suite (test harrington c5.py): 66 automated tests verify AST hygiene,
Lean compilation and axiom cleanliness, directed-rounding identities, randomized fuzzing
of all convexity, hierarchical telescoping, and cubic-majorant inequalities, explicit covering
witnesses, the Mod-2 prime-power Jensen obstruction counterexample (Remark 3.2), monotone
cascade ordering, and deliberate rejection of illegal schedules (δp ≥ 1 − 1/p) and malformed
certificates.

12


Data and Code Availability. All companion artifacts—the manuscript source (paper.tex),
formalization (HarringtonCoverings.lean), zero-float verifier (verify harrington exact.py), rational certificates (certs c5.json), verification report (exact verification report.json), test
suite (test harrington c5.py), certificate generator (gen certs c5.cpp), and figure script
(gen figures c5.py)—are permanently archived alongside this manuscript in AIRR.SCIENCE record
ARR-2026-5F92SJSF3Z9A3VFK (https://airr.science/papers/ARR-2026-5F92SJSF3Z9A3VFK/)
under CC-BY-4.0 (manuscript) and MIT (code) licenses, enabling full offline reproduction in
under two minutes with standard Python 3 and Lean 4.36.0. Cryptographic SHA-256 digests of
the three core verification artifacts are:
 certs c5.json: 826ac7662ad6b15f00128b4611ee69b6b5be414ca555622c7db4db172042d5c6
 verify harrington exact.py: 0465710764273dc9fcc1bf09eff47f9f3ee45244b23b7bba8e7011edc0584b19
 HarringtonCoverings.lean: c0d8cbe9f727e12a1e5238f412baa1bdd5aac0f46e83be579ce7e5dacd4c61ca

Table 2: Audited theorems in standalone Init-only Lean 4.36.0 (HarringtonCoverings.lean;
zero sorry, zero Classical.choice, compiled warning-free).
Theorem Name

Mathematical Content

Axioms

posPart list sum le
multi system simplex master
hinge secant le
bbmst prime coupling step
hinge increment mono
telescoping convex secant step
bernoulli rosser beta15 dom
posPart stack le
safe hinge truncation ub
cubic majorant exact
cubic hinge decomp le8
rosser beta15 general 1e6
rosser beta15 sqfree 1e6
mod30 all7 nonempty
convex hat interp exact
z30 distinct differ prime
theorem 1 harrington le 6 simplex
theorem 2 stratified cascade
theorem 3 restricted obstructions
theorem 4 sqfree pair requires mod2
theorem 4 mod30 orbit eliminated

Arbitrary-k Multi-System
P Simplex Convexity
Disjointness coupling (Xj − d)+ ≤ (Z − d)+
Secant monotonicity of convex hinges
Exact BBMST prime-by-prime convex coupling
Base-point monotonicity of convex hinge increments
Hierarchical q-adic telescoping + secant step
Universal 2(7p2 − 2p + 1) < 15(p − 1)2 for all p ≥ 26
Convexity stacking inequality (A − d)+ + (B + ∆ − d)+
Gold-Plated Safe Truncation upper bound
Cubic majorant 27d2 (u − d)+ ≤ 4u3
P
Exact identity m3 = m + 7k=1 6k(m − k)+
Kernel-checked general Rosser β = 15 at p = 106
Kernel-checked squarefree Rosser β = 15 at p = 106
Constructive |U (S)| ≥ 1 for all 810,000 tuples
Quarter-integer convex-hat interpolation
At most one high-multiplicity point mod 30
General Harrington N ≤ 6 simplex assembly
Stratified cascade N (m1 ≥ 5..2000) ≤ 5..1
Odd (≤ 1), 3-free (≤ 3), Sqfree (≤ 2, ≤ 1)
Mandatory modulus-2 allocation
Mod-30 orbit-pair elimination criterion

propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
none
none
propext
propext, Quot.sound
none
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
none
propext, Quot.sound

6

Open Problems

Our results sharply focus the remaining frontier of Harrington’s disjoint covering problem onto
three concrete targets:
Open Problem 6.1 (Narrowing 3 ≤ N ≤ 6). Can a coupled multi-system backward contraction
operator or non-uniform prime-power conditioning lower the general bound N ≤ 6 to N ≤ 5, or
do four pairwise disjoint distinct covering systems of Z exist?
Open Problem 6.2 (Exact Resolution of Nsqfree = 1). Our Mod-30 Convex-Hat Classification
rules out 99.74% of all disjoint squarefree orbit pairs, leaving only a tiny kernel of 24 pairs with
uniform-weight bound B ≤ 1.031337 dominated by S1 = {3, 6}, S2 = {2, 5, 10, 15, 30}. Does a
Mod-210 unfolding or certified non-uniform vertex-weight optimization on this residual kernel
eliminate the remaining pairs and prove Nsqfree = 1 unconditionally?
Open Problem 6.3 (Sharpness of m1 -Stratified Thresholds). Determine the exact transition
points Mr := min{M ≥ 2 : N (m1 ≥ M ) ≤ r} for r = 1, 2, 3, 4, 5. Theorem 1.3 proves M5 ≤ 5,
M4 ≤ 12, M3 ≤ 40, M2 ≤ 200, and M1 ≤ 2000.
13


References
[1] P. Balister, B. Bollobás, R. Morris, J. Sahasrabudhe, and M. Tiba, On the Erdős covering
problem: the density of the uncovered set, Inventiones Mathematicae 228 (2022), 377–414.
[2] Y. Ding, H. Liu, L. Luo, and Z. Yang, A note on the odd covering problem of Erdős, preprint,
2026.
[3] P. Erdős, On integers of the form 2k + p and some related problems, Summa Brasil. Math. 2
(1950), 113–123.
[4] L. Eriksson, Sharp minimum-modulus bounds for squarefree covering systems (msqfree
≤ 6),
1
AIRR.SCIENCE record ARR-2026-3RK6RQCG499QKSCF, 2026.
[5] L. Eriksson, Exact-Z minimum-modulus obstructions for odd covering systems (modd
≤ 7),
1
AIRR.SCIENCE record ARR-2026-10G9T07DNK8VT94F, 2026.
[6] M. Filaseta, M. Kalogirou, and M. Klein, Results for distinct covering systems with a prime
minimum modulus q ≥ 11, arXiv:2610.34541, October 2026.
[7] J. Harrington, Disjoint covering systems, problem posed on the maximum number of pairwise
disjoint distinct covering systems of Z (see [6] for history and recent progress).
[8] B. Hough, Solution of the minimum modulus problem for covering systems, Annals of Mathematics 181 (2015), 361–382.
[9] J. B. Rosser and L. Schoenfeld, Approximate formulas for some functions of prime numbers,
Illinois J. Math. 6 (1962), 64–94.

14

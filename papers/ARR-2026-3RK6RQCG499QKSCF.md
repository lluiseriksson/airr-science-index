# Sharp Structural Obstructions for Distinct Squarefree Covering Systems: Self-Contained Directional-Convexity Certification, Forced Primorial 43#, Unmerged 2^r-Subset Elimination, and Exact 22/40-Orbit Exclusion for m_1 = 7

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3RK6RQCG499QKSCF/](https://airr.science/papers/ARR-2026-3RK6RQCG499QKSCF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3RK6RQCG499QKSCF/ARR-2026-3RK6RQCG499QKSCF-v2.pdf](https://airr.science/papers/ARR-2026-3RK6RQCG499QKSCF/ARR-2026-3RK6RQCG499QKSCF-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3RK6RQCG499QKSCF` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Combinatorics
- **Keywords:** covering systems, squarefree moduli, minimum modulus problem, distortion method, directional convexity, primorial divisibility, subset-elimination operators, product symmetric group, zero-float verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.24/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263rk6rqcg499qkscf.v2](https://n2t.net/ark:/77985/a1arr20263rk6rqcg499qkscf.v2)

## How to Cite

> Lluis Eriksson (2026). Sharp Structural Obstructions for Distinct Squarefree Covering Systems: Self-Contained Directional-Convexity Certification, Forced Primorial 43#, Unmerged 2^r-Subset Elimination, and Exact 22/40-Orbit Exclusion for m_1 = 7. AIRR.SCIENCE, ARR-2026-3RK6RQCG499QKSCF (v2). https://airr.science/papers/ARR-2026-3RK6RQCG499QKSCF/

```bibtex
@article{arr_2026_3rk6rqcg499qkscf,
  author  = {Lluis Eriksson},
  title   = {{Sharp Structural Obstructions for Distinct Squarefree Covering Systems: Self-Contained Directional-Convexity Certification, Forced Primorial 43#, Unmerged 2^r-Subset Elimination, and Exact 22/40-Orbit Exclusion for m_1 = 7}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3RK6RQCG499QKSCF (v2)},
  url     = {https://airr.science/papers/ARR-2026-3RK6RQCG499QKSCF/},
}
```

## Abstract

We establish four unconditional, self-contained, zero-float machine-certified structural theorems for distinct squarefree covering systems of Z, together with a formal erratum and methodological correction of Version 1 of this record. Crucially, our proofs do not import unrefereed analytic comparison lemmas: we prove from first principles a multivariate increasing directional-convexity (i-dcx) closure theorem for the adaptive squarefree distortion operator T_p, a forward-difference scalar envelope and exact bitmask small-prime reduction, and an unmerged 2^r-subset coordinate-elimination operator E_{2^r}^pi on arbitrary non-uniform sub-probability measures with non-aligned residues. (1) Self-contained exact-Z certification at scale 10^18 (with exact Rosser tail beyond 10^6) excludes m_1^sqfree >= 10 (F_2^+(0) = 0.975307 < 1), proving m_1^sqfree <= 7 unconditionally, and certifies the sharp prime-free cascade for q in {2, 3, 5, 7, 11}. (2) Any hypothetical covering with m_1 = 7 satisfies forced primorial divisibility 43# = 13,082,761,331,670,030 | lcm(D) (sharp threshold: q=43 yields 0.995633 < 1 vs q=47 at 1.003791 > 1), forces 10 in D (0.994334 < 1), and excludes 31/36 omitted pairs in {11, 14, 15, 21, 22, 30, 33, 35, 42}, forming two complete 7-cliques {11,14,15,21,30,35,42} and {14,15,21,22,30,35,42}. (3) An explicit 4-point uniform support W_4 in Z/2Z x Z/3Z x Z/5Z with a 1D i-dcx function and explicit divisor residues refutes v1's 5-scalar merged recurrence (3.7588 < 3.9090 < 4.0592 with F_13^+), formally retracting v1's uncertified global m_1^sqfree <= 6 claim; we replace it with the sound, coordinatewise monotone unmerged operator E_{2^r}^pi and collision-immune Stage-1 m_max = 10 safe domination (c_0 = 9/10, c_1 = 1/m_disj). (4) Extending invariance to S_2 x S_3 x S_5 x S_7 x S_11 collapses all 308,700 core-5 assignments to 40 canonical orbits; a 176 KB exact-Z unmerged certificate (383 leaves, worst 0.999971 < 1) eliminates 22/40 orbits (39,060 tuples), proving three unconditional residue-exclusion laws, while an exact-Z witness on Orbit 39 (0.990512 < 1) demonstrates feasibility in principle on the hardest orbit and characterizes the ~10^9-leaf barrier on the remaining 18 orbits. Thirty-four lemmas are formalized in Init-only Lean 4.36.0 (0 sorry, 0 Classical.choice, warning-free), and both AST-audited zero-float verifiers pass 70/70 adversarial tests.

## Full Text

Sharp Structural Obstructions for Distinct Squarefree
Covering Systems:
Self-Contained Directional-Convexity Certification,
Forced Primorial 43#,
Unmerged 2r -Subset Elimination, and Exact 22/40-Orbit
Exclusion for m1 = 7
Lluís Eriksson
Eriksson Research Laboratory (editor@airr.science)
Record: ARR-2026-3RK6RQCG499QKSCF v2 · Policy: AIRR-FOUNDER-1.0
AI-Assisted Formalization Disclosure: Google Antigravity & Lean 4.36.0

December 10, 2026

Abstract
We establish four unconditional, self-contained, zero-float machine-certified structural
theorems for distinct squarefree covering systems of Z, together with a formal erratum and
methodological correction of Version 1 of this record. Crucially, our proofs do not import any
unrefereed analytic comparison lemmas: we prove from first principles a multivariate increasing
directional-convexity ( i-dcx) closure theorem for the adaptive squarefree distortion operator Tp ,
an exact bitmask backward reduction over small primes, and an unmerged 2r -subset coordinateelimination operator E2πr on arbitrary non-uniform sub-probability measures with non-aligned
residues. Our four main results are:
1. Self-Contained Unconditional msqfree
≤ 7 and Sharp Prime-Free Cascade (Theorem 1.1):
1
Zero-float upward-rounded integer evaluation at scale 1018 with an exact Rosser tail beyond
106 excludes msqfree
≥ 10 (F2+ (0) = 0.975307 < 1), proving msqfree
≤ 7 unconditionally, and
1
1
certifies the sharp prime-free cascade for every q ∈ {2, 3, 5, 7, 11} (in particular, 6 | lcm(D)
for every distinct squarefree covering, 30 | lcm(D) if m1 ≥ 3, 210 | lcm(D) if m1 ≥ 5, and
2310 | lcm(D) if m1 ≥ 6).
2. Forced Primorial 43# | lcm(D) and Two Complete 7-Cliques of Forced Moduli for m1 = 7
(Theorem 1.2): Every hypothetical distinct squarefree covering with m1 = 7 must satisfy
43# = 13,082,761,331,670,030 | lcm(D) (sharp threshold: omitting 43 yields 0.995633 < 1,
whereas omitting 47 yields 1.003791 > 1), must contain 10 ∈ D (0.994334 < 1), and excludes
31/36 omitted pairs among {11, 14, 15, 21, 22, 30, 33, 35, 42}—forming two complete 7-cliques
{11, 14, 15, 21, 30, 35, 42} and {14, 15, 21, 22, 30, 35, 42}, so at least 6 of each 7-clique must
belong to D.
3. Multi-Axis Merging Obstruction and Constructive Unmerged E2πr Theory (Theorem 1.3):
We exhibit an explicit 4-point uniform support W4 ⊂ Z/2Z × Z/3Z × Z/5Z with an explicit
1D i-dcx function and explicit divisor residues refuting the 5-scalar merged coordinate+
elimination recurrence of Version 1 (3.7588 < 3.9090 < 4.0592 with F13
), thereby retracting
Version 1’s uncertified global msqfree
≤
6
claim.
We
replace
the
merged
recurrence with
1
the sound unmerged 2r -subset P
operator E2πr , prove its exact coordinatewise monotonicity
E2πr (ν ′ ; F ) − E2πr (ν; F ) ≥ F (0) (ν ′ − ν), and prove universal Stage-1 mmax = 10 safe
domination (c0 = 9/10, c1 = 1/mdisj ), which remains sound even under arbitrary mod-11
collisions a11d ≡ a11 (mod 11).
4. 5-Prime Product-Symmetric 40-Orbit Collapse and Exact Unmerged Elimination of 22/40
Orbits (Theorem 1.4): Extending coordinate-bijection invariance to S2 × S3 × S5 × S7 × S11

1


collapses all 308,700 core-5 assignments of {7, 10, 14, 15, 21} to 40 canonical orbits. A
safe
compact 176 KB exact-Z unmerged E32
certificate (383 leaves, maximum depth 7, worst leaf
0.999971 < 1) eliminates 22/40 orbits (39,060/308,700 tuples), proving three unconditional
residue-exclusion laws for m1 = 7. An additional exact-Z witness on Orbit 39 (0.990512 < 1)
safe
proves that E32
can close even the hardest adversarial orbit in principle, while characterizing
9
the ∼ 10 -leaf branching barrier on the remaining 18 open orbits.
Thirty-four discrete, algebraic, symmetry, merging-obstruction, and monotonicity lemmas are
formalized in standalone Init-only Lean 4.36.0 (0 sorry, 0 Classical.choice, warning-free),
and both exact-Z verifiers pass strict AST audits (0 floats, 0 true divisions) and a 70-test
adversarial pytest suite.

MSC 2020: Primary 11B25; Secondary 11A07, 60C05, 68V20.
Keywords: Covering systems, squarefree moduli, minimum modulus problem, distortion method,
directional convexity, primorial divisibility, subset-elimination operators, Lean 4 formal verification.

1

Introduction, Erratum for Version 1, and Main Results

A covering system of Z is a finite collection of congruence classes
A = {ad + dZ : d ∈ D},

[

(ad + dZ) = Z,

d∈D

where D is a finite set of integers greater than 1; it is distinct if the moduli d ∈ D are pairwise
distinct, and squarefree if no prime square p2 divides any d ∈ D. Let m1 = min D denote its
minimum modulus.
Erdős [5] asked in 1950 whether distinct covering systems exist with arbitrarily large minimum
modulus m1 . Hough [6] resolved this negatively with m1 ≤ 1016 via the distortion method and
the Lovász local lemma, and Balister, Bollobás, Morris, Sahasrabudhe, and Tiba [2] refined the
distortion method to obtain m1 ≤ 616,000 while also proving that no distinct odd squarefree
covering system exists [1]. For distinct squarefree covering systems (allowing even moduli),
Cummings, Filaseta, and Trifonov [3] established msqfree
≤ 118. In November 2026, Ding, Li, Liu,
1
and Yin [4] (arXiv:2611.15110) proposed a directional-convexity joint comparison within the
distortion method, reporting m1 < 14,000 in general and msqfree
≤ 7 for squarefree moduli, and
1
remarked (Remark 1.4) that tracking small-prime intersections might reach msqfree
≤ 6.
1
Erratum
and
Revision
Note
(v1
→
v2). Version 1 of this record
(ARR-2026-3RK6RQCG499QKSCF v1) claimed an unconditional proof of msqfree
≤ 6 by com1
+
bining an exact backward directional-convexity tail vector F13
with a 5-scalar recursive
coordinate-elimination operator on Z/2310Z (v1, Proposition 4.1, equation (10)). Independent
blind audit subsequently revealed two soundness flaws in the finite-torus bridge of Version 1:
(a) Multi-axis subset merging: When eliminating r ≥ 3 prime axes with arbitrary non-aligned
residues, merging distinct coordinate subsets of equal cardinality (such as {2} and {3}) into
a single scalar array Tt undercounts the worst-case sum whenever those subsets attain their
maxima at disjoint coordinates along the remaining axis. Section 4 (Theorem 1.3(a)) constructs
an explicit 4-point uniform support W4 ⊂ Z/2Z × Z/3Z × Z/5Z with an explicit 1D i-dcx
function and explicit divisor residues where the Version 1 merged recurrence falls strictly below
+
the true covering expectation (3.7588 < 3.9090 with F13
).
(b) Mod-11 collision handling: Distinctness of moduli does not preclude a11d ≡ a11 (mod 11) for
d | 210 (d > 1), in which case the modulus 11d deletes no additional residue in {1, . . . , 10}
e
(mod 11) and the surviving fiber cardinality m(x)
can reach mmax (x) = 10 even on fibers
where x ≡ a11d (mod d).

2


Accordingly, Version 2 formally retracts the uncertified unconditional global claim msqfree
≤
1
6 from Version 1, proves the exact merging obstruction, replaces the finite-torus bridge with
the provably sound unmerged 2r -subset elimination operator E2πr equipped with universal Stage-1
mmax = 10 safe domination (c0 = 9/10, c1 = 1/mdisj ), and establishes four fully unconditional,
self-contained, machine-certified theorems that strictly sharpen the structural landscape of distinct
squarefree covering systems and narrow the msqfree
= 7 frontier.
1
Every directional-convexity, supermodular alignment, backward closure, bitmask reduction,
and unmerged 2r -subset domination theorem used below is proved from scratch in Sections 2 and 4.
The sole external analytic result invoked is Rosser’s classical prime lower bound pk > k ln k [7].
Theorem 1.1 (Self-Contained msqfree
≤ 7 and Sharp Prime-Free Cascade). Let A = {ad + dZ :
1
d ∈ D} be any distinct squarefree covering system of Z with minimum modulus m1 = min D.
(a) (Unconditional msqfree
≤ 7.) No distinct squarefree covering system has m1 ≥ 10: exact
1
zero-float upward-rounded integer evaluation of the backward i-dcx operator at scale 1018
(Ndist = 35,000, Smax = 60, exact Rosser tail beyond 106 ) certifies
975,307,434,694,596,347
≈ 0.9753074347 < 1.
1018

F2+ (0) =

Since 8 = 23 and 9 = 32 are not squarefree, every distinct squarefree covering system satisfies
m1 ≤ 7.
(b) (Sharp Prime-Free Cascade.) Let q ∈ {2, 3, 5, 7, 11} and suppose q ∤ lcm(D) (a q-free distinct
squarefree covering). Exact zero-float bitmask backward certification at scale 1018 from the
+
certified p ≥ 13 tail vector F13
proves:
+
• 2-free (m1 ≥ 2): Froot
(0) = 473,363,930,635,538,046/1018 ≈ 0.473364 < 1 =⇒ 2 |
lcm(D) always (reproving [1] self-containedly);
+
• 3-free (m1 ≥ 2): Froot
(0) = 892,472,714,817,438,207/1018 ≈ 0.892473 < 1 =⇒ 6 |
lcm(D) always;
+
(0) = 849,008,792,440,741,453/1018 ≈ 0.849009 < 1 =⇒ m1 = 2
• 5-free (m1 ≥ 3): Froot
forced (m1 ≥ 3 =⇒ 30 | lcm(D));
+
(0) = 837,373,915,600,535,034/1018 ≈ 0.837374 < 1 =⇒ m1 ≤ 3
• 7-free (m1 ≥ 5): Froot
forced (m1 ≥ 5 =⇒ 210 | lcm(D));
+
(0) = 873,615,468,859,009,094/1018 ≈ 0.873615 < 1 =⇒ m1 ≤ 5
• 11-free (m1 ≥ 6): Froot
forced (m1 ≥ 6 =⇒ 2310 | lcm(D)).

Theorem 1.2 (Forced Primorial 43# | lcm(D) and Forced-Moduli 7-Cliques for m1 = 7). Suppose
A = {ad + dZ : d ∈ D} is a distinct squarefree covering system of Z with minimum modulus m1 = 7.
Then:
(a) (Forced Primorial Divisibility.) Every prime q ≤ 43 divides lcm(D); equivalently,
43# =

Y

q = 13,082,761,331,670,030

lcm(D).

q≤43

Specifically, q ∈ {2, 3, 5, 7, 11} are forced by Theorem 1.1(b), and for every prime q ∈
{13, 17, 19, 23, 29, 31, 37, 41, 43}, omitting q yields an exact-Z certified upper bound F2+ (0) < 1
(culminating at 0.995633 < 1 for q = 43, while the next prime q = 47 yields 1.003791 > 1).
(b) (Forced Second Modulus 10 ∈ D and Two Complete 7-Cliques.) Omitting modulus 10 certifies
18 ≈ 0.994334 < 1, forcing 7, 10 ∈ D. Furthermore,
F2+ (0) = 994,334,143,041,123,397/10
9
among the 2 = 36 unordered pairs in
M9 = {11, 14, 15, 21, 22, 30, 33, 35, 42},
3


exactly 31 pairs {d1 , d2 } cannot both be omitted (F2+ (0) < 1 for each; the only 5 non-excluded
pairs are {11, 22}, {11, 33}, {22, 33}, {33, 35}, {33, 42}). In particular, the exclusion graph
contains two complete 7-cliques
K1 = {11, 14, 15, 21, 30, 35, 42},

K2 = {14, 15, 21, 22, 30, 35, 42},

forcing |D ∩ K1 | ≥ 6 and |D ∩ K2 | ≥ 6 simultaneously (so at most one modulus from each
7-clique can be omitted).
Theorem 1.3 (Multi-Axis Merging Obstruction and Sound Unmerged 2r -Subset Elimination). Let
F : {0, . . . , r} → R≥0 be any strictly increasing, 2s -convex sequence (F (0) < F (1) < · · · < F (r))
and let Φ be a continuous i-dcx function satisfying Φ(2s 1) ≤ F (s).
(a) (Explicit 3-Axis Counterexample to Merged Elimination.) On the 4-point uniform support
W4 = {(0, 0, 0), (0, 1, 0), (0, 0, 1), (1, 0, 1)} ⊂ Z/2Z × Z/3Z × Z/5Z with the 1D i-dcx function
ϕPL linearly interpolating (2s , F (s)) and the explicit non-aligned residues
a2 = 0,

a3 = 0,

a5 = 0,

the divisor counts u(x) =
inequality
(2,3,5)

Bv1

a6 = (0, 0),

a10 = (0, 0),

a15 = (0, 1),

a30 = (0, 0, 1),

d|30 1{x≡ad (mod d)} are (6, 4, 6, 3), giving the strict three-way

P

(W4 ) = F (3) + 2F (2) + F (1)
< F (3) + 52 F (2) + 12 F (1) =

(2,3,5)

ϕPL (u(x)) < F (3) + 3F (2) = E8

X

(W4 ),

x∈W4

refuting Version 1’s merged recurrence by gap 12 (F (2) − F (1)) > 0 (numerically −0.150156
+
under F13
).
(b) (Soundness of Unmerged E2πr .) Tracking all 2r coordinate subsets S ⊆ {1, . . . , r} separately
via the unmerged elimination operator E2πr (ν; F ) (Definition 4.1) unconditionally dominates
P Q
x∈ Z/qj Z ν(x) Φ(u(x)) for every nonnegative measure ν, every axis order π ∈ Sr , and
every (possibly non-aligned) residue assignment of D>Q .
(c) (Exact Coordinatewise Monotonicity and L0 -Absorption.) Whenever 0 ≤ ν ≤ ν ′ pointwise
Q
on rj=1 Z/qj Z and F is nondecreasing,
E2πr (ν ′ ; F ) − E2πr (ν; F ) ≥ F (0)

X

ν ′ (x) − ν(x) .


x

In particular, for any probability measure w with absorbed covering loss L0 = w(Ω \ U0 ) and
e = w · 1U0 , L0 + E2πr (w;
e F ) ≤ E2πr (w; F ) + (1 − F (0))L0 .
restricted sub-probability w
(d) (Universal Stage-1 mmax = 10 Safe Domination.) Eliminating the 11-axis first on Z/2310Z
e
with normalized a11 ≡ 0 (mod 11) and lifted fiber weight w(x, f ) = W (x)/m(x)
(1 ≤
e
mdisj (x) ≤ m(x)
≤ 10) satisfies the collision-immune Stage-1 bounds
(1)

µ∅ (x) =

e
m(x)
−1
9
W (x),
W (x) ≤
e
m(x)
10

(1)

µ{11} (x) =

1
1
W (x),
W (x) ≤
e
m(x)
mdisj (x)

safe (W, m
defining the safe 25 -subset operator E32
disj , π) computable with zero rounding error at
common denominator lcm(1, . . . , 10) · DW · DF = 2520 · 1016 .

Theorem 1.4 (5-Prime Product-Symmetric Collapse, Exact 22/40-Orbit Exclusion, and Orbit 39
Feasibility Witness). Let A be a distinct squarefree covering system with m1 = 7 and core-5 modulus
set C5 = {7, 10, 14, 15, 21} (noting 7, 10 ∈ D by Theorem 1.2(b); by missing-modulus monotonicity
we assume without loss of generality that C5 ∪ {11} ∪ {11d : d | 210, d > 1} ⊆ D).
4


∼ Z/2310Z ×
(a) (5-Prime Invariance and 40-Orbit Collapse.) Squarefree congruences on Z/QZ =
Z/(Q/2310)Z are invariant under the full product symmetric group S2 × S3 × S5 × S7 × S11
(order 2! 3! 5! 7! 11! = 289,700,167,680,000). Fixing a11 ≡ 0 (mod 11) via S11 and acting by
S2 × S3 × S5 × S7 collapses all 308,700 residue assignments of C5 exhaustively to 40 canonical
orbits.
(b) (Exact Unmerged Elimination of 22/40 Canonical Orbits.) A compact 176 KB zero-float exactZ certificate (cert_22_orbits_unmerged.json.gz, 383 leaves, maximum depth 7) certifies
safe + (1 − F + (0))Lcap < 1 on every leaf of 22 of the 40 canonical orbits (representing
E32
13
0
39,060/308,700 core-5 residue assignments), with global maximum
(22)
Bmax
=

25,199,263,143,980,651,056
≈ 0.9999707597 < 1.
25,200,000,000,000,000,000

Equivalently, every distinct squarefree covering system with m1 = 7 containing C5 obeys three
unconditional residue-exclusion laws:
(i) (Triple mod-7 non-collapse): ¬ a7 ≡ a14 ≡ a21 (mod 7) (8/8 orbits closed at Depth 1,
40 leaves);
(ii) (Mod-5/mod-7 coupling): a15 ≡ a10 (mod 5) =⇒ a7 , a14 , a21 (mod 7) are pairwise
distinct (16/16 orbits closed);
(iii) (Mod-7/mod-3/mod-5 alignment exclusion): a14 ≡ a7 (mod 7) =⇒ a15 ̸≡ a10
(mod 5) ∧ a21 ̸≡ a15 (mod 3) ∧ a21 ̸≡ a7 (mod 7) (14/16 orbits with a14 ≡ a7
(mod 7) closed).


(c) (Orbit 39 Adversarial Feasibility Witness.) On the hardest canonical orbit (Orbit 39,
(1, 1, 1, 1, 2), where all coordinates of C5 are pairwise distinct), fixing the 15 multiples
{11d : d | 210, d > 1} together with {30, 35, 42} yields an explicit exact-Z weight vector
W39 certifying
wit
B39
=

24,960,904,780,633,202,164
≈ 0.9905120945 < 1
25,200,000,000,000,000,000

safe is strong enough in principle to breach 1 even on the
(exact margin 0.0094879055). Thus E32
hardest orbit, while eliminating the remaining 18 open orbits exhaustively faces a ∼ 109 -leaf
combinatorial branching barrier.

2

Self-Contained Directional-Convexity Closure and Bitmask
Backward Certification

Let A = {ad + dZ : d ∈ D} be a finite distinct squarefree covering system of Z with minimum
modulus m1 = min D. Let Pforb be a (possibly empty) set of forbidden primes not dividing lcm(D),
and let O be a (possibly empty) set of omitted squarefree moduli (O ∩ D = ∅). Enlarging the
Q
squarefree modulus product Q by unused primes outside Pforb if necessary, write Q = N
j=1 pj with
Qk
6
p1 < p2 < · · · < pN containing all primes up to 10 outside Pforb , and set Qk := j=1 pj (Q0 := 1).
WLOG Enlargement (Missing-Modulus Monotonicity). Adding a congruence class
S
ad + dZ to A can only enlarge
d∈D (ad + dZ) (formalized with zero axioms as
missing_modulus_monotonicity in Lean 4.36.0). Consequently, to prove that no distinct squarefree covering exists under constraints (m1 , Pforb , O), we may assume without loss of generality that
D contains every squarefree divisor d | Q with d ≥ m1 and d ∈
/ O (putting arbitrary residues on
the added moduli). Partition D by largest prime factor:
Dk := {d ∈ D : d | Qk , pk | d}
and set D>k :=

j=k+1 Dj .

SN

5

(1 ≤ k ≤ N ),


2.1

Adaptive Squarefree Distortion Process

Fix a deterministic rational threshold schedule {δpk }N
k=1 with δpk ∈ [0, 1 − 1/pk ], and define
cpk :=

1
∈ [1, pk ],
1 − δpk

θpk := 1 − δpk =

1
.
cpk

Starting from any base stage k0 ∈ {0, . . . , N − 1} and any fixed residue x0 ∈ Z/Qk0 Z, we construct
the adaptive BBMST probability measure [2] on (Z/(Q/Qk0 )Z) × [0, 1]N −k0 sequentially over
k = k0 + 1, . . . , N :
• Conditioned on y ∈ Z/Qk−1 Z (y ≡ x0 (mod Qk0 )), let Ek (y) ⊆ Z/pk Z be the set of residues
modulo pk covered by Dk on fiber y, with uniform density αk (y) := |Ek (y)|/pk ∈ [0, 1]. By the
union bound and distinctness of moduli,
αk (y) ≤

1
Uk (y),
pk

Uk (y) :=

X

1{y≡adp

k

(mod d)} .

(1)

d|Qk−1
dpk ∈Dk

• Using the independent auxiliary coordinate Uaux,k ∼ Unif[0, 1], delete a measurable subset
Dk (y) ⊆ Ek (y) × [0, 1] of exact conditional measure min(αk (y), δpk ), and let µk (· | y) denote
the marginal on Z/pk Z of the conditional uniform × Lebesgue measure on the complement of
Dk (y).
Setting γk (y) := min 1−α1k (y) , cpk ∈ [1, cpk ] (with 1−α1k (y) := +∞ if αk (y) = 1), the surviving fiber
measure µk (· | y) satisfies


X

µk (r | y) = 1,

γk (y)
pk

0 ≤ µk (r | y) ≤

r∈Z/pk Z

∀ r ∈ Z/pk Z,

(2)

and the conditional probability of being covered at stage k inside the surviving fiber is cpk (αk (y) −
δpk )+ . Letting Lk (y) denote the conditional probability that a random point on fiber y ∈ Z/Qk−1 Z
S
is covered by D≥k = N
j=k Dj , the union bound yields
Lk (y) ≤ cpk αk (y) − δpk + +


X

µk (r | y) Lk+1 (y, r),

LN +1 ≡ 0,

(3)

r∈Z/pk Z

where (y, r) ∈ Z/Qk Z is the CRT lift of y mod Qk−1 and r mod pk . If A covers Z, then Lk (y) = 1
for every y ∈ Z/Qk−1 Z not already covered by D<k .

2.2

Increasing Directional Convexity and Arbitrary-Measure Alignment

Definition 2.1 (Increasing Directionally Convex Functions (i-dcx)). A function Φ : Rm
≥0 → R≥0 is
increasing directionally convex (i-dcx) if:
(i) Φ is coordinatewise nondecreasing: x ≤ y implies Φ(x) ≤ Φ(y); and
(ii) for all x ∈ Rm
≥0 , all indices i, j ∈ {1, . . . , m} (including i = j), and all h1 , h2 ≥ 0,
Φ(x + h1 ei + h2 ej ) + Φ(x) ≥ Φ(x + h1 ei ) + Φ(x + h2 ej ).

(4)

Lemma 2.2 (Superadditive Increments and Arbitrary-Measure Alignment). Let Φ : Rm
≥0 → R≥0
be i-dcx and let A ∈ Rm
.
≥0
(i) (Superadditivity of increments.) For any u, v ∈ Rm
≥0 ,
Φ(A + u) − Φ(A) + Φ(A + v) − Φ(A) ≤ Φ(A + u + v) − Φ(A).


6


(ii) (Arbitrary-measure alignment.) Let Ω be any nonempty finite set, let w : Ω → R≥0 be any
nonnegative weight function (not necessarily normalized or uniform), and let {v(r)}r∈Ω ⊂ Rm
≥0
P
have vector sum M := r∈Ω v(r). Then

X

w(r) Φ A + v(r)


≤ 

r∈Ω


∗ 

w(r) − max
w(r ) Φ(A) +
∗

X

r ∈Ω

r∈Ω


∗


max
w(r ) Φ(A + M). (5)
∗
r ∈Ω

m
Proof. For (i), write u = m
i=1 ui ei and v =
j=1 vj ej (ui , vj ≥ 0), and set u<i :=
r<i ur er ,
P
v<j := s<j vs es . Applying (4) to each pair (i, j) and telescoping first over j = 1, . . . , m and
P
then over i = 1, . . . , m yields (i). For (ii), induction on (i) over Ω ̸= ∅ gives r∈Ω (Φ(A + v(r)) −
Φ(A)) ≤ Φ(A + M) − Φ(A) (superadditive_increment_sum in Lean 4.36.0). Since dr := Φ(A +
P
P
v(r)) − Φ(A) ≥ 0 and wmax := maxr∗ ∈Ω w(r∗ ) ≥ 0, we obtain r∈Ω w(r) dr ≤ wmax r∈Ω dr ≤
P
wmax (Φ(A + M) − Φ(A)) (supermodular_weighted_alignment). Adding Φ(A) r∈Ω w(r) to
both sides gives (5).

P

2.3

P

P

Multivariate i-dcx Closure and Exact Bitmask Reduction

Theorem 2.3 (Multivariate i-dcx Closure of the Adaptive Two-Branch Step). Let p ≥ 2 be prime,
1
∈ [1, p], θp = 1 − δp = 1/cp , and for u0 ≥ 0 set α(u0 ) := min(u0 /p, 1)
δp ∈ [0, 1 − 1/p], cp = 1−δ
p

1
and γ(u0 ) := min 1−α(u0 ) , cp ∈ [1, cp ]. Let Φ : Rm
≥0 → R≥0 be continuous and i-dcx, set
e : R≥0 × Rm × Rm → R≥0 by
∆(A, M) := Φ(A+M)−Φ(A)
≥ 0, and define Φ
≥0
≥0
p
e 0 , A, M) := Φ(A) + cp u0 /p − δp + cp ∆(A, M) − cp − γ(u0 ) min ∆(A, M), θp
Φ(u
+


(6)

γ(u0 )
γ(u0 ) 
Φ(A) +
Φ(A + M),
p
p
o


cp
cp 
cp u0 /p − δp + − cp − γ(u0 ) θp + 1 −
Φ(A) + Φ(A + M) . (7)
p
p

n


= max cp u0 /p − δp + + 1 −


e 0 , A, M) pointwise; and (ii) Φ
e is continuous
Then: (i) cp (u0 /p−δp )+ +Φ(A)+γ(u0 )∆(A, M) ≤ Φ(u
1+2m
and i-dcx on R≥0 .

Proof. Since cp − γ(u0 ) ≥ 0, −(cp − γ(u0 )) min(∆, θp ) = max −(cp − γ(u0 ))∆, −(cp − γ(u0 ))θp
proves (6) = (7) (two_branch_psi_p_eq_max in Lean 4.36.0) and (i) directly from the first branch.
Note that cp − γ(u0 ) = 0 for u0 ≥ pδp , so the branch-switching surface is ∆(A, M) = θp ,
independent of u0 . Checking nonnegativity and coordinatewise monotonicity of every right-hand
partial derivative verifies (ii):


c

min(∆,θ )

p
e =
(a) ∂u+0 Φ
on [0, pδp ) and pp on [pδp , ∞); as u0 ↑ pδp , the left expression approaches
p(1−u0 /p)2

c2p
c2p θp
cp
p min(∆, θp ) ≤ p = p , and ∆(A, M) is coordinatewise nondecreasing in (A, M) by i-dcx

of Φ.

γ(u0 )+(cp −γ(u0 ))1{∆≥θ }

+ e
p
(b) ∂M
Φ=
∂j+ Φ(A + M) ≥ 0, a product of two nonnegative coordinatewise
p
j
nondecreasing functions of (u0 , A, M).
γ(u0 )+(cp −γ(u0 ))1{∆≥θ }

+ e
p
(c) ∂A
Φ = ∂i+ Φ(A)+
∂i+ Φ(A+M)−∂i+ Φ(A) , which equals (1− γp )∂i+ Φ(A)+
p
i
cp
cp +
γ +
+
p ∂i Φ(A + M) on {∆ < θp } and (1 − p )∂i Φ(A) + p ∂i Φ(A + M) on {∆ ≥ θp } (both non-


negative and nondecreasing since 1 − cp /p ≥ 0), and jumps upward by
∂i+ Φ(A)) ≥ 0 across ∆ = θp .

cp −γ
+
p (∂i Φ(A + M) −

Integrating the monotone right-hand partial derivatives along each coordinate proves (4) for every
pair of coordinates.

7


Corollary 2.4 (Backward i-dcx Envelope and Exact Bitmask Small-Prime Reduction). For every
N −k+1 − 1)
k
k ∈ {k0 + 1, . . . , N }, there exists a continuous i-dcx function Φk : Rm
≥0 → R≥0 (mk = 2
(k)

(k)

and an explicit tuple u(k) (y) = (u1 (y), . . . , umk (y)) of divisor-indicator sums on Z/Qk−1 Z,
(k)

uj (y) =

X

(k)

ϵj,d 1{y≡a(k)
j,d

d|Qk−1

(mod d)}

,

(k)

ϵj,d ∈ {0, 1},

(k)

aj,d ∈ Z/dZ,

(8)

such that:
(i) (Pointwise dominance.) For every y ∈ Z/Qk−1 Z, Lk (y) ≤ Φk (u(k) (y)).
(ii) (Forward-difference scalar envelope via Tp .) Define the scalar backward operator
(Tp (F ; znum ))(s)

using (7) with zs = znum (s)/p, γ(znum (s)) = min (1 − min(zs , 1))−1 , cp (so γ = κs =
(1 − zs )−1 for zs < δp and γ = cp for zs ≥ δp ), and FpN +1 (s) := 0, Fpk := Tpk (Fpk+1 ; znum,pk ).
Choose znum,pj (s) ∈ {0, 2s − 1, 2s } by setting: znum,pj (s) = 2s for all pj ≥ 11 (and for pj = 7
under m1 = 7); znum,pj (s) = 2s − 1 for pj ∈ {5, 7} under m1 ≥ 10 and for pj = 5 under
m1 = 7; and znum,pj (s) = 0 for pj ∈ {2, 3} under m1 ≥ 7. Define the forward-difference
k
e(k) (s) ∈ Rm
upper envelope z
≥0 recursively by
e(N ) (s) := znum,pN (s) ,
z


e(k) (s) := znum,pk (s), z
e(k+1) (s), z
e(k+1) (s + 1) − z
e(k+1) (s)
z


(k < N ).

k
e(k) (s) ∈ Rm
e(k) (s) ≤ Fpk (s) for every k and every integer s ≥ 0. Moreover:
Then z
≥0 and Φk z


e(1) (0) coordinatewise, hence any covering satisfies
• at k = 1 (Q0 = 1, s = 0), u(1) (0) ≤ z
e(1) (0)) ≤ Fp1 (0); and
1 ≤ L1 (0) ≤ Φ1 (u(1) (0)) ≤ Φ1 (z
e(k0 +1) (s) =
• whenever pk0 +1 ≥ 13, znum,pj (s) = 2s for all j > k0 , so ∆t (2s ) = 2s gives z
s
s
2 1mk0 +1 and Φk0 +1 (2 1mk0 +1 ) ≤ F13 (s).

(iii) (Exact bitmask reduction over small primes with forbidden moduli O.) Let Psmall =
(q1 , . . . , qr ) ⊆ {2, 3, 5, 7, 11} (r ≤ 5) be the active primes ≤ 11 outside Pforb . Initialize
(r+1)
+
Fmask (S) := F13
(|S|) for every subset mask S ⊆ {1, . . . , r}, and for i = r, r − 1, . . . , 1 and
every S ⊆ {1, . . . , i − 1} define the exact active-divisor count
n

znum,qi (S) := # d0 |

Y

o

qj : qi d0 ≥ m1 and qi d0 ∈
/O ,

j∈S
(i)

and update Fmask (S) by applying the two-branch max-form (7) at prime qi with arguments
(i+1)
(i+1)
(znum,qi (S), Fmask (S), Fmask (S ∪ {i})). Then any distinct squarefree covering system respect(1)
ing (m1 , Pforb , O) satisfies 1 ≤ Fmask (∅).
Proof. At k = N , LN +1 ≡ 0, so (1) and (3) give LN (y) ≤ cpN (UN (y)/pN − δpN )+ =: ΦN (UN (y)).
(k+1)
For k + 1 → k, split each uj
(y, r) = Aj (y) + Bj (y, r) according to pk ∤ d versus pk | d, so
P
Mj (y) := r∈Z/pk Z Bj (y, r) again has the form (8). Applying Lemma 2.2(ii) on Ω = Z/pk Z with
w(r) = µk (r | y) (using (2)) and Theorem 2.3(i)–(ii) yields (i) with u(k) (y) = (Uk (y), A(y), M(y)).
e(k) (s) is an iterated forward difference ∆t znum,pj (s) (j ≥ k,
For (ii), every coordinate of z
t = |S| ∈ {0, . . . , j − k} counting M-branches taken between stages k and j, where (∆f )(s) :=
f (s + 1) − f (s)). Direct evaluation gives: ∆t (2s ) = 2s ≥ 0 for all t ≥ 0; ∆0 (2s − 1) = 2s − 1 ≥ 0
k
e(k) (s) ∈ Rm
and ∆t (2s − 1) = 2s ≥ 0 for all t ≥ 1; and ∆t (0) = 0 for all t ≥ 0. Hence z
≥0 for all
(k+1)
(k+1)
(k+1)
e
e
e
k, s. In the inductive step k + 1 → k, A = z
(s) and M = z
(s + 1) − z
(s) satisfy
(k+1)
e
A+M = z
(s + 1) identically; because every coefficient multiplying Φk+1 (A) or Φk+1 (A + M)
e(k) (s)) ≤ Fpk (s). At k = 1, Q0 = 1, each coordinate of
in (7) is nonnegative, induction yields Φk (z
u(1) (0) is indexed by a prime pj and the subset S ⊆ {1, . . . , j − 1} of M-steps taken before stage j,
and equals 1{pj Q pℓ ∈Dj } ∈ {0, 1}. Comparing against ∆|S| znum,pj (0):
ℓ∈S

8


• if znum,pj (s) = 2s , then ∆|S| (2s )|s=0 = 1 ≥ 1{·} for all S;
/ Dj , matching ∆0 (2s − 1)|s=0 = 0, while for every
• if znum,pj (s) = 2s − 1, then pj < m1 so pj ∈
|S|
s
|S| ≥ 1, ∆ (2 − 1)|s=0 = 1 ≥ 1{·} ;
• if znum,pj (s) = 0, then pj ∈ {2, 3} and m1 ≥ 7, so every divisor pj
from Dj , matching ∆|S| (0)|s=0 = 0.

ℓ∈S pℓ ≤ 6 < m1 is absent

Q

e(1) (0) coordinatewise, and coordinatewise monotonicity of Φ1 proves 1 ≤ L1 (0) ≤
Thus u(1) (0) ≤ z
e(1) (0)) ≤ Fp1 (0).
Φ1 (u(1) (0)) ≤ Φ1 (z
For (iii), for each stage i ∈ {1, . . . , r + 1} and subset S ⊆ {1, . . . , i − 1}, define the subseti
b(i) (S) ∈ Rm
indexed constant envelope z
≥0 recursively backward from stage r + 1 (pr+1 = 13):
(r+1)

+
b(r+1) (S) := 2|S| 1mr+1 (so Φr+1 (z
b(r+1) (S)) ≤ F13
at i = r + 1, set z
(|S|) = Fmask (S) by (ii));
(i)
(i+1)
(i+1)
(i+1)
b
b
b
b (S) := znum,qi (S), z
for i ≤ r, set z
(S), z
(S ∪ {i}) − z
(S) . Because znum,qj (S)
is setwise supermodular in S (specifically, the discrete difference over any nonempty subset
Q
Q
T ⊆ {1, . . . , j − 1} \ S equals #{d0 | ℓ∈S∪T qℓ : ℓ∈T qℓ | d0 , qj d0 ≥ m1 , qj d0 ∈
/ O} ≥
(i)
(i)
(i)
b (S) is nonnegative, Φi (z
b (S)) ≤ Fmask (S) inductively by (7) with
0), every coordinate of z
b(i+1) (S ∪ {i}), and at i = 1, S = ∅ every coordinate of u(1) (0) (for arbitrary nonA+M = z
b(1) (∅), yielding
aligned residues!) is bounded by the corresponding indicator coordinate of z
(1)
b(1) (∅)) ≤ Fmask (∅).
1 ≤ L1 (0) ≤ Φ1 (u(1) (0)) ≤ Φ1 (z

2.4

Nonnegative-Coefficient Max-Form, Explicit ceilDiv Denominators, and
Rosser Tail

Theorem 2.5 (Directed-Rounding Soundness of Tp ). Let p ≥ 2 be prime, let δp = dn /dd ∈ Q
d
satisfy 0 ≤ dn < dd and p dn ≤ (p − 1) dd (so cp = ddd−d
≤ p), and fix scale D ∈ Z>0 with scaled
n
integers Fint (s) ≥ D · F (s). For any integer znum ≥ 0 with zs = znum /p:
c

c

• If znum dd ≥ p dn (Case A), (Tp F )(s) = cp (zs − δp ) + (1 − pp )F (s) + pp F (s + 1) is upper-bounded
at scale D by a single upward integer ceiling division over the explicit common denominator
BA = p(dd − dn ) > 0:


ceilDiv D(znum dd − pdn ) + p(dd − dn ) − dd Fint (s)


+ dd Fint (s + 1), p(dd − dn ) .
• If znum dd < p dn (Cases B and C), then p − znum > 1 and (Tp F )(s) = max (1 − κps )F (s) +
cp
cp
κs
p F (s+1), (1− p )F (s)+ p F (s+1)−(cp −κs )θp is upper-bounded at scale D by the maximum
of two upward ceiling divisions over explicit positive integer denominators BB = p(p − znum )
n
and BC = p(dd − dn ) (with the subtracted constant (cp − κs )θp = 1 − ddd−d
· p−zpnum rounded
d
downward via floor division).


Every coefficient multiplying Fint (s) or Fint (s + 1) is nonnegative; hence Tp is monotone and
exact upward-rounded integer evaluation via ceilDiv(A, B) := (A + B − 1) div B is sound across
arbitrarily many stages (backwardStepInt_mono in Lean 4.36.0).
Proof. Immediate from (7): p(dd − dn ) − dd = dd (p − 1) − pdn ≥ 0 by hypothesis, and p − znum > 1
implies p(p − znum ) − p = p(p − znum − 1) ≥ 0. Clearing denominators in each branch places all
terms over BA , BB , or BC , and le_ceilDiv_mul guarantees A/B ≤ ceilDiv(A, B).
Exact Cubic Majorant and Analytic Rosser Tail. For primes beyond the explicit backward
window (p > pNdist , where δp = 1/2, cp = 2), the stage loss satisfies the sharp cubic majorant
3
3
2
3
2(u − 1/2)+ ≤ 32
27 u for all u ≥ 0, proved by clearing denominators: 32a − 54ab + 27b =
2
6
(4a − 3b) (2a + 3b) ≥ 0 (cubic_majorant_exact in Lean 4.36.0). Over primes up to M = π(10 ) =
9


78,498 (pM = 999,983), verify_backward_exact.py tracks multr3 (i) = multr3 (i − 1)(1 + 14/pi )
P 32
36
3
and Ctail =
27 multr3 (i − 1)/pi at integer scale 10 . For k ≥ M + 1, Rosser’s theorem [7]
gives pk > k ln k. Using a degree-80 integer Taylor polynomial at scale 1030 with exact geometric
remainder, the verifier certifies exp(1127/100) < 78,498 = M , hence pk > ℓk (ℓ = 1127/100) for
Q
14/ℓ ,
all k ≥ M . Since α := 14/ℓ > 1, Bernoulli’s inequality yields k−1
j=M +1 (1 + 14/pj ) ≤ (k/M )
bounding the infinite tail beyond 106 above by
32
1
1
multr3 (M ) 2 2
+ 3 3 .
27
ℓ M (2ℓ − 14) ℓ M


Table overflow beyond Smax = 60 is bounded inductively via exact upward-rounded majorants
(Alin , Bcub ) satisfying F (Smax + 1) ≤ Alin 2Smax +1 + Bcub 8Smax +1 at every stage.

3

Proof of Theorems 1.1 and 1.2: Prime-Free Cascade, Forced
Primorial 43#, and Forced-Moduli 7-Cliques

Running the AST-audited zero-float verifier verify_backward_exact.py (0 floats, 0 /, 0
math/numpy/scipy) produces the cryptographically bound certificate cert_backward_exact.json
(content sha256: 818eddba...; file sha256: a8333844...), proving Theorems 1.1 and 1.2 in
full:
1. Theorem 1.1(a) (msqfree
≤ 7): Using rational schedule deltas_m10.json (Ndist = 35,000,
1
18
Smax = 60, scale 10 ), Corollary 2.4(ii) and Theorem 2.5 certify
F2+ (0) =

975,307,434,694,596,347
≈ 0.975307 < 1.
1018

Because neither 8 nor 9 is squarefree (sqfree_min_modulus_le_7 in Lean 4.36.0), every distinct
squarefree covering satisfies m1 ≤ 7.
+
: Using optimized rational schedule deltas_f13_v2.json
2. Certified p ≥ 13 Tail Vector F13
(Ndist = 78,493, all primes 13 ≤ p ≤ 999,983, Kcustom = 2,000, Smax = 60), exact upwardrounded backward evaluation certifies at scale 1018 and rounds upward to scale DF = 109 :
+
F13
(0..5) =

1
862,992, 18,330,619, 318,642,217,
109

3,103,228,615, 13,878,554,814, 48,345,126,128 , (9)

+
+
+
+
strictly increasing and strictly 2s -convex (2(F13
(s + 1) − F13
(s)) ≤ F13
(s + 2) − F13
(s + 1)
verified directly in integer arithmetic for s = 0, 1, 2, 3).

3. Theorem 1.1(b) (Sharp Prime-Free Cascade): Applying Corollary 2.4(iii) with O = ∅ and
Psmall = {2, 3, 5, 7, 11} \ {q} yields all five bounds strictly below 1 in Table 1. Notice that for
7-free coverings, m1 ≥ 5 is impossible, and since 4 is not squarefree (sqfree_7free_le_3 in
Lean 4.36.0), m1 ≤ 3 is forced.
4. Theorem 1.2(a) (Forced Primorial 43# | lcm(D)): Under m1 = 7, primes q ∈ {2, 3, 5, 7, 11} are
already forced by Theorem 1.1(b). For each q ∈ {13, 17, 19, 23, 29, 31, 37, 41}, omitting q from
deltas_m7_v2.json (Ndist = 78,498 minus q), and for q = 43 using the dedicated schedule
deltas_skip43_v2.json (Ndist = 78,497), certifies F2+ (0) < 1 (Table 1 and Figure 1(a)). The
threshold is sharp: omitting q = 47 yields 1.003791 > 1.
5. Theorem 1.2(b) (Forced 10 ∈ D and Two Complete 7-Cliques): Applying Corollary 2.4(iii)
4
on Psmall = (2, 3, 5, 7, 11) with m1 = 7 and O = {10} (rational thresholds (0, 0, 15 , 27 , 11
))
(1)

certifies Fmask (∅) = 994,334,143,041,123,397/1018 ≈ 0.994334 < 1, proving 10 ∈ D. Testing
each of the 36 pairs O = {d1 , d2 } ⊂ M9 = {11, 14, 15, 21, 22, 30, 33, 35, 42} over (δ5 , δ7 , δ11 ) ∈
10


+
Table 1: Exact zero-float integer upper bounds Froot
(0) at scale 1018 for Theorems 1.1(b) and 1.2(a)
(cert_backward_exact.json, sha256: 818eddba...). Every omitted prime q ≤ 43 yields
+
Froot
(0) < 1.
+
Hypothesis (q ∤ lcm(D)) Exact Froot
(0) Consequence

Skip q (m1 = 7)

Exact F2+ (0) Status

2-free (m1 ≥ 2)
3-free (m1 ≥ 2)
5-free (m1 ≥ 3)
7-free (m1 ≥ 5)
11-free (m1 ≥ 6)

0.4733639306
0.8924727148
0.8490087924
0.8373739156
0.8736154689

2 | lcm(D)
6 | lcm(D)
m1 = 2
m1 ≤ 3
m1 ≤ 5

q = 13
q = 17
q = 19
q = 23
q = 29

0.7664814245
0.8406073756
0.8656338543
0.9168736053
0.9535870616

Forced
Forced
Forced
Forced
Forced

m1 ≥ 10 (Thm. 1.1(a))
Omit 10 (m1 = 7)
Omit {14, 15} (m1 = 7)
Omit {30, 33} (m1 = 7)

0.9753074347
0.9943341430
0.9540554889
0.9996164510

m1 ≤ 7
7, 10 ∈ D
max edge
tightest edge

q = 31
q = 37
q = 41
q = 43

0.9621540292
0.9815292106
0.9954030386
0.9956328108

Forced
Forced
Forced
Forced (43#)

+
Figure 1: (a) Exact-Z backward bounds Froot
(0) for Theorem 1.1(b) (blue) and Theorem 1.2(a)
(green), showing the sharp forced-primorial threshold at q = 43 (0.9956 < 1) versus q = 47
(1.0038 > 1). (b) Complete 9×9 pairwise exclusion matrix on M9 = {11, 14, 15, 21, 22, 30, 33, 35, 42}:
31/36 pairs are certified strictly below 1, forming two complete 7-cliques.

3 4
{0, 15 } × { 71 , 27 } × { 11
, 11 } certifies 31/36 pairs strictly below 1 (strongest: {14, 15} at 0.954055;
tightest: {30, 33} at 999,616,451,029,582,240/1018 ≈ 0.999616 < 1), leaving only 5 nonexcluded pairs {11, 22}, {11, 33}, {22, 33}, {33, 35}, {33, 42} (Figure 1(b)). Because every pair
inside K1 = {11, 14, 15, 21, 30, 35, 42} and every pair inside K2 = {14, 15, 21, 22, 30, 35, 42} is
excluded, at most one modulus in K1 and at most one modulus in K2 can be omitted from D.

4

Multi-Axis Merging Obstruction and Unmerged 2r -Subset Elimination

6
To bridge Corollary 2.4 at k0 = 5 (Q5 = 2310, where Φ6 : Rm
≥0 → R≥0 is continuous, i-dcx,
+
e on
and satisfies Φ6 (2s 1m6 ) ≤ F13
(s)) with an arbitrary non-uniform sub-probability measure w
Z/2310Z and arbitrary non-aligned residues of D>11 , we first prove why scalar subset merging fails
for r ≥ 3 axes and then establish the exact unmerged replacement.

11


4.1

Explicit 4-Point Counterexample Refuting Version 1’s Merged Recurrence

Version 1 defined a (r + 1)-scalar tail recursion along an axis y ∈ Z/dZ:
T0out (p) =

X

T0in (p, y),


in
Ttout (p) = max
Tt−1
(p, y ∗ ) +
∗
y

y

X

Ttin (p, y)


(1 ≤ t ≤ r + 1), (10)

y̸=y ∗
(r)

claiming that x ν(x)Φ(u(x)) ≤ t (F (t) − F (t − 1))Tt (ν) holds for every axis order π. The flaw
occurs at Stage 3 (and beyond): after eliminating two axes (say 2 and 3), there are two distinct size-1
subset branches µ{2} (x5 ) and µ{3} (x5 ) multiplying different i-dcx functions Φ{2} (u{2} (x5 )) and
Φ{3} (u{3} (x5 )). Summing them into a single scalar T1 − T2 = µ{2} + µ{3} replaces maxx5 µ{2} (x5 ) +
maxx5 µ{3} (x5 ) by maxx5 (µ{2} (x5 ) + µ{3} (x5 )), which strictly undercounts whenever µ{2} and µ{3}
peak at disjoint coordinates x5 .
P

P

Proof of Theorem 1.3(a). Take the 4-point uniform weight W4 = {(0, 0, 0), (0, 1, 0), (0, 0, 1), (1, 0, 1)}
in Z/2Z × Z/3Z × Z/5Z (w(x) = 1 on W4 , 0 elsewhere; divide by 4 for a probability measure).
Applying (10) in axis order (2, 3, 5):
• Eliminate axis 2: Nonzero entries on Z/3Z × Z/5Z are T (1) (0, 0) = (1, 1), T (1) (1, 0) = (1, 1),
and T (1) (0, 1) = (2, 1).
• Eliminate axis 3: Nonzero entries on Z/5Z are T (2) (0) = (2, 2, 1) and T (2) (1) = (2, 2, 1) (notice
that at x5 = 0, the unmerged size-1 weight sits on subset {2}, whereas at x5 = 1, it sits on
subset {3}).
• Eliminate axis 5: T (3) = (4, 4, 3, 1), giving Version 1’s merged bound
(2,3,5)

(W4 ) = 4F (0)+4(F (1)−F (0))+3(F (2)−F (1))+1(F (3)−F (2)) = F (3)+2F (2)+F (1).

Bv1

Now let ϕPL : R≥0 → R≥0 be the piecewise-linear function defined by ϕPL (u) = F (0) (constant,
slope 0) on [0, 1], linearly interpolating the knots (2s , F (s)) on [2s , 2s+1 ] for s = 0, . . . , r − 1, and
extending linearly with slope (F (r) − F (r − 1))/2r−1 on [2r , ∞). Because F is strictly increasing
(0)
(1)
(r−1)
and 2s -convex, the successive slopes 0 < F (1)−F
are nonnegative
≤ F (2)−F
≤ · · · ≤ F (r)−F
1
2
2r−1
and nondecreasing; hence ϕPL is continuous, nondecreasing, and convex (i.e., 1D i-dcx) for every
strictly increasing 2s -convex sequence F , and satisfies ϕPL (2s ) = F (s). For the explicit non-aligned
residues a2 = 0, a3 = 0, a5 = 0, a6 = (0, 0), a10 = (0, 0), a15 = (0, 1), a30 = (0, 0, 1), direct
P
evaluation of u(x) = d|30 1{x≡ad (mod d)} yields:
u(0, 0, 0) = |{1, 2, 3, 5, 6, 10}| = 6,

u(0, 1, 0) = |{1, 2, 5, 10}| = 4,

u(0, 0, 1) = |{1, 2, 3, 6, 15, 30}| = 6,

u(1, 0, 1) = |{1, 3, 15}| = 3.

Since ϕPL (6) = 21 (F (3) + F (2)), ϕPL (4) = F (2), and ϕPL (3) = 12 (F (2) + F (1)),
1
5
(2,3,5)
ϕPL (u(x)) = F (3) + F (2) + F (1) > F (3) + 2F (2) + F (1) = Bv1 (W4 )
2
2
x∈W
X

4

+
whenever F (1) < F (2) (formalized as merging_obstruction_3axis in Lean 4.36.0; with F13
from (9): 3.758844 < 3.908999 < 4.059155, Figure 2(a)). Meanwhile, keeping µ{2} (0) = 1 and
(2,3,5)

µ{3} (1) = 1 unmerged yields E8

4.2

(W4 ) = F (3) + 3F (2) >

x∈W4 ϕPL (u(x)).

P

The Unmerged 2r -Subset Elimination Operator E2πr and Monotonicity

Definition 4.1 (Unmerged 2r -Subset Elimination Operator E2πr ). Let Ω = rj=1 Z/qj Z, fix an
elimination order π = (q (1) , . . . , q (r) ), and let ν : Ω → R≥0 be any nonnegative weight array.
(0)
Set µ∅ (x) := ν(x) on Ω. For k = 1, . . . , r (eliminating axis q (k) , reducing remaining product
Q

12


(k−1)

Q(k−1) = rj=k q (j) to Q(k) = rj=k+1 q (j) ), split every subset array µS
into two nonnegative child arrays indexed by S and S ∪ {k}:
Q

Q

(k)

µS∪{k} (p) :=

max

(k−1)

y∈Z/q (k) Z

µS

(k)

(p, y),

µS (p) :=

X

(k−1)

µS

(S ⊆ {1, . . . , k − 1})
(k)

(p, y) − µS∪{k} (p).

(11)

y∈Z/q (k) Z
(r)

After r steps (Q(r) = 1), each of the 2r subsets S ⊆ {1, . . . , r} yields a nonnegative scalar µS ≥ 0.
For any sequence F : {0, . . . , r} → R≥0 , define
E2πr (ν; F ) :=

(r)

µS (ν) F (|S|).

X

(12)

S⊆{1,...,r}

Proof of Theorem 1.3(b) and (c). For (b), induct on k = 0, . . . , r maintaining the invariant
X

ν(x) Φ(u(x)) ≤

x∈Ω

X

(k)

(k)

µS (p) ΦS

X

(k)

uS (p) ,


p∈Z/Q(k) Z S⊆{1,...,k}

(k)

where ΦS (v1 , . . . , v2|S| ) := Φ(v1 + · · · + v2|S| ) is continuous and i-dcx, and every coordinate of
(k)
uS (p) is a divisor-indicator sum (8) over d | Q(k) . At step k, for each fixed S ⊆ {1, . . . , k − 1},
P
(k−1)
split uS
(p, y) = AS (p) + BS (p, y) by q (k) ∤ d versus q (k) | d and set MS (p) := y BS (p, y).
Applying Lemma 2.2(ii) independently to each S (never merging distinct subsets!) yields
X

(k−1)

µS

(k−1)

(p, y) ΦS

(k)

(k)

(k)

(k)

(AS + BS (y)) ≤ µS (p) ΦS (AS ) + µS∪{k} (p) ΦS∪{k} (AS , MS ).

y∈Z/q (k) Z
(r)

(r)

(r)

At k = r, Q(r) = 1, so every coordinate of uS is at most 1 and ΦS (uS ) ≤ Φ(2|S| 1) ≤ F (|S|),
P
proving x ν(x)Φ(u(x)) ≤ E2πr (ν; F ).
For (c), we first prove that both branches of (11) are individually pointwise nondecreasing in w:
if w ≤ w′ on Z/dZ, then clearly maxy w(y) ≤ maxy w′ (y) (unmerged_splitMax_mono), and letting
y ∗ attain maxy w′ (y) (exists_maxFinAux),
X
y

w′ (y) − max w′ (y) =
y

X

w′ (y) ≥

y̸=y ∗

X

w(y) =

X

y̸=y ∗

w(y) − w(y ∗ ) ≥

y

X

w(y) − max w(y)
y

y

(unmerged_splitRest_mono in Lean 4.36.0!). Now observe that E2πr (ν; F ) is computed by starting
from r nested applications of the 1-axis step ν 7→ (µrest , µmax ) and taking the linear combination
P
P
(r)
with weights F (|S|). Because S⊆{1,...,r} µS (ν) = x ν(x) identically,
E2πr (ν ′ ; F ) − E2πr (ν; F ) − F (0)

(ν ′ (x) − ν(x)) =

X

X

x

S̸=∅

(r)

(r)

F (|S|) − F (0) µS (ν ′ ) − µS (ν) ≥ 0,


(r)

since F (|S|) ≥ F (0) and every single scalar µS (ν) is a composition of the two monotone operators
(r)
(r)
splitRest and splitMax (hence µS (ν ′ ) ≥ µS (ν) for every S ⊆ {1, . . . , r}; the 1-axis core identity
e ≤ w = ν′
is formalized in Lean 4.36.0 as unmerged_step_lower_bound). Applying this to ν = w
P
π
π
e = L0 yields L0 + E2r (w;
e F ) ≤ E2r (w; F ) + (1 − F (0))L0 .
with (w − w)

4.3

safe
Universal Stage-1 mmax = 10 Safe Domination and E32

+
Now specialize to Ω = Z/2310Z = Z/210Z × Z/11Z (r = 5) with F = F13
. By missing-modulus
monotonicity (Section 2), we assume without loss of generality that 11 ∈ D and 11d ∈ D for
every d | 210 (d > 1), and fix a11 ≡ 0 (mod 11) via the S11 factor of Theorem 1.4(a). Let
210 ⊆ {d | 210 : d ≥ 7} and C
Dcore
11 ⊆ {d | 210 : d > 1} be the branched core moduli at a node, with
210 and R . For each x ∈ Z/210Z, let m(x)
e
unbranched complements Drem
be the exact number
11
of residues f ∈ {1, . . . , 10} (mod 11) uncovered by {11d : d ∈ C11 }. Because each modulus 11d

13


(d ∈ C11 ) removes at most one residue in {1, . . . , 10} when x ≡ a11d (mod d)—and removes zero
residues in {1, . . . , 10} if a mod-11 collision a11d ≡ a11 (mod 11) occurs!—we have the universal
two-sided bound
mdisj (x) := 10 −

X

1{x≡a11d

(mod d)}

e
≤ m(x)
≤ 10.

d∈C11

Given any probability measure W ∈ ∆(Ucore ) on Z/210Z whose support satisfies mdisj (x) ≥ 1 for
every x ∈ supp(W ) (enforced explicitly at every certified leaf by verify_tree_exact.py; note that
e
e
if mdisj (x) ≤ 0 then setting W (x) = 0 is valid even if m(x)
= 0), lift W to w(x, f ) := W (x)/m(x)
e
on the m(x)
≥ 1 surviving residues f ∈ {1, . . . , 10} above each x ∈ supp(W ) (and 0 elsewhere).
Proof of Theorem 1.3(d). Eliminating the 11-axis first (q (1) = 11) in Definition 4.1 yields, for every
x ∈ Z/210Z,
W (x)
W (x)
≤
,
e
m(x)
mdisj (x)
f ∈Z/11Z
e
W (x)
m(x)
−1
9
(1)
W (x),
µ∅ (x) = W (x) −
=
W (x) ≤
e
e
10
m(x)
m(x)
(1)

µ{11} (x) = max w(x, f ) =

e
e
e
because 1
≤
mdisj (x)
≤
m(x)
≤
10 implies 10(m(x)
− 1)
≤
9m(x)
safe
(stage1_mmax10_safe_domination in Lean 4.36.0).
Define E32 (W, mdisj , π) by feeding
the two dominating arrays
(1)

b∅ (x) :=
µ

9
W (x),
10

(1)

b{11} (x) :=
µ

1
mdisj (x)

W (x)

into the remaining four unmerged elimination steps over {2, 3, 5, 7} in order π ∈ S4 :
(1)

(1)

+
+
safe
π
π
b∅ ; F13
b{11} ; F13
E32
(W, mdisj , π) := E16
µ
(0..4) + E16
µ
(1..5) .


(13)

π is a composition of the two monotone operators splitRest and splitMax
Because every step of E16
(11,π)
+
+
safe (W, m
and F13 is nonnegative, E32
(w; F13
). Combining with Theorem 1.3(b)–(c)
disj , π) ≥ E32
and the exact L0 -absorption cap

L0 ≤ Lcap
0 (W, mdisj ) :=

X

max

r mod d
210

d∈Drem

X
x≡r

(mod d)

W (x) +

X
d∈R11

max

r mod d

W (x)
,
m
(x)
disj
(mod d)

X
x≡r

any distinct squarefree covering matching the node’s core residues must satisfy
+
safe
1 ≤ B safe (W, mdisj , π) := E32
(W, mdisj , π) + 1 − F13
(0) Lcap
0 (W, mdisj ).


(14)
(15)

Finally, for integer Wint ∈ Z210
Wint = DW = 107 , scaling by 2520 = lcm(1, . . . , 10)
≥0 with
9
(lcm10_dvd in Lean 4.36.0) turns BOTH Stage-1 factors into exact integers— 10
· 2520 = 2268
2520
and mdisj (x) ∈ Z>0 ! Thus the entire numerator of (15) at common denominator 2520 · DW · DF =
25,200,000,000,000,000,000 is computed with zero divisions and zero rounding error.
P

Figure 2(b) displays an independent empirical soundness audit across 150 random nonaligned Z/2310Z coverings with deliberate mod-11 collisions a11d ≡ a11 (mod 11) (part of
test_adversarial_c3.py): 0/150 violations occur.

14


Figure 2: (a) Exact 3-axis merging refutation on W4 ⊂ Z/2Z × Z/3Z × Z/5Z evaluated with
+
F13
: Version 1’s merged bound (3.7588) falls strictly below the explicit 1D i-dcx witness (3.9090,
(2,3,5)
violation −0.1502), whereas the unmerged operator E8
(4.0592) strictly dominates both. (b)
safe across 150 random non-aligned Z/2310Z coverings including
Adversarial soundness audit of E32
deliberate a11d ≡ a11 (mod 11) collisions (0/150 violations).

5

Proof of Theorem 1.4: 5-Prime Symmetry, 22/40-Orbit Exclusion, and the 18-Orbit Frontier

5.1

S2 × S3 × S5 × S7 × S11 Invariance and 40-Orbit Collapse

Decompose Z/QZ ∼
= (Z/2Z × Z/3Z × Z/5Z × Z/7Z × Z/11Z) × Z/(Q/2310)Z by the Chinese
Remainder Theorem. Because every squarefree divisor m | Q factors as m = d · m′ with d =
Q
gcd(m, 2310) = q∈Qd q (Qd ⊆ {2, 3, 5, 7, 11}) and gcd(m′ , 2310) = 1, a congruence n ≡ am
(mod m) depends solely on coordinate equality nq = am,q for q ∈ Qd and y ≡ am (mod m′ ), and
never on ordering or arithmetic differences on Z/qZ. Consequently, for any tuple of set bijections
(σ2 , σ3 , σ5 , σ7 , σ11 ) ∈ S2 × S3 × S5 × S7 × S11 , the product bijection
Σg (x2 , x3 , x5 , x7 , x11 , y) = σ2 (x2 ), σ3 (x3 ), σ5 (x5 ), σ7 (x7 ), σ11 (x11 ), y


maps every squarefree congruence class of modulus m | Q (including every modulus 11dp with p ≥
13) to a congruence class of the exact same modulus m (product_perm5_preserves_congruence
in Lean 4.36.0).
Acting by σ11 ∈ S11 sets a11 ≡ 0 (mod 11) while fixing all coordinates in Z/210Z. Acting
independently by (σ2 , σ3 , σ5 , σ7 ) ∈ S2 × S3 × S5 × S7 maps every residue tuple (a7 , a10 , a14 , a15 , a21 )
of C5 = {7, 10, 14, 15, 21} to a unique canonical representative satisfying
a7,7 = 0,

a10,2 = 0,

a14,2 ∈ {0, 1},

a10,5 = 0,

a21,3 ∈ {0, 1},

a15,3 = 0,

a15,5 ∈ {0, 1},

and (a14,7 , a21,7 ) ∈ {(0, 0), (0, 1), (1, 0), (1, 1), (1, 2)}—exactly 2 × 2 × 2 × 5 = 40 canonical orbits
(core5_canonical_exhaustiveness in Lean 4.36.0, also cross-checked over all 308,700 tuples
in verify_tree_exact.py). Moreover, at any deeper node where {0, . . . , uq − 1} ⊆ Z/qZ have
already been named by ancestor moduli (uq < q), a single stabilizer transposition maps any new
coordinate aq into {0, . . . , uq } (stabilizer_sym_choices), restricting branching to min(q, uq + 1)
canonical choices.

5.2

Exact Unmerged Certificate for 22/40 Orbits and Three Residue Laws

We construct a compact adaptive branching tree over the first seven levels of C11 :
15


Table 2: Exact summary of the 22 closed canonical orbits (383 leaves, 39,060 tuples) and the 18
open frontier orbits in cert_22_orbits_unmerged.json.gz (raw sha256: eea882d4...).
Orbit Family (a14,2 , a21,3 , a15,5 , a14,7 , a21,7 )

Orbits Tuples

Max Depth / Leaves

Exact Worst B safe

C1 : (∗, ∗, ∗, 0, 0) (triple mod-7 collapse)
C2 \ C1 , Depth 1: (∗, ∗, 0, 0/1, 1/0)
C2 \ C1 , Depths 2–7: Orbits 3, 13, 23, 33
C3 \ (C1 ∪ C2 ): Orbits 6, 26

8
8
4
2

6,300
15,120
7,560
10,080

Lvl 1 / 40
Lvl 1 / 40
Lvl 7 / 193
Lvl 6 / 110

0.990141 < 1
0.998974 < 1
0.999971 < 1
0.999510 < 1

safe
Total Closed by Unmerged E32

22

39,060

Lvl 7 / 383

0.999971 < 1

Open tight pair: Orbits 16, 36 (a14,7 = 0, a21,3 = a15,5 = 1)
Open remaining frontier (incl. Orbits 19, 39)

2
16

20,160 Open (Lvl 11: 1.000072)
249,480
Open (Lvl 1)

Orbit 39 Adversarial Witness (C11 = all 15, +30, 35, 42)

1 leaf

—

Full branch witness

Lvl 1

Lvl 2

Lvl 3

Lvl 4

Lvl 5

Lvl 6

Lvl 7

22, 33

+55

+66

+77

+110

+154

+165
210 P

1.04455 (Lvl 1)
1.12070 (Lvl 1)
0.990512 < 1

At each node, we search for an integer weight vector Wint ∈ Z≥0 ( Wint = 107 , supported
on Ucore ) and an axis permutation π ∈ S4 minimizing the exact unmerged bound (15). The
resulting compressed certificate cert_22_orbits_unmerged.json.gz (176 KB, raw JSON sha256:
eea882d4..., gzip sha256: 59285358...) closes exactly 22 of the 40 canonical orbits in only
383 leaves:
Lvl 1 : 85,

Lvl 2 : 30,

Lvl 3 : 107,

Lvl 4 : 62,

Lvl 5 : 43,

Lvl 6 : 20,

Lvl 7 : 36,

(22)

with global maximum Bmax = 25,199,263,143,980,651,056/25,200,000,000,000,000,000 ≈ 0.999971 <
1 (attained on Orbit 23). Table 2 and Figure 3 summarize all 22 closed orbits. Remarkably, the 22
closed orbits coincide identically (symmetric difference ∅) with the union of the three algebraic
residue-exclusion laws in Theorem 1.4(b)(i)–(iii), covering exactly 39,060/308,700 core-5 residue
assignments:
• C1 (a14,7 = a21,7 = 0, 8 orbits: 0, 5, 10, 15, 20, 25, 30, 35): all 8 close at Depth 1 in 40 leaves
(0.9531–0.9901).
• C2 (a15,5 = 0 and (a14,7 , a21,7 ) ̸= (1, 2), 16 orbits): all 16 close at Depths 1–7 (273 leaves, worst
0.999971).
• C3 (a14,7 = 0 and (a15,5 = 0 ∨ a21,3 = 0 ∨ a21,7 = 0), 14 orbits): adds Orbits 6 and 26 (55 leaves
each, Depth 6, worst 0.999510) to C1 ∪ C2 .

5.3

Orbit 39 Feasibility Witness and Characterization of the 18-Orbit Barrier

safe itself suffers an analytic floor > 1 on the remaining 18 open
A natural question is whether E32
orbits (just as Z/210Z LPs stall at 1.0304). Theorem 1.4(c) settles this negatively: on the single
hardest canonical orbit (Orbit 39, (1, 1, 1, 1, 2), whose Depth-1 bound is 1.11047), fixing all 15
210 = {70, 105, 210} and
multiples {11d : d | 210, d > 1} together with 30, 35, 42 (leaving only Drem
R11 = ∅) produces an explicit exact-Z weight vector W39 (110 nonzero integer weights summing to
107 ) certified by verify_tree_exact.py at
wit
B39
=

24,960,904,780,633,202,164
≈ 0.9905120945 < 1.
25,200,000,000,000,000,000

Hence the obstruction to closing the remaining 18 orbits is combinatorial rather than analytic:
whereas the 22 closed orbits terminate within 7 levels (383 leaves), Orbits 16 and 36 still reach
1.000072 at Level 11, and closing Orbit 39 exhaustively by unmerged branching over 15 multiples
of 11 plus {30, 35, 42} requires an estimated ∼ 109 leaves under single-leaf optimization. We also
systematically tested and ruled out four alternative analytic shortcuts for closing the 18 open
orbits without deep branching:
16


safe status across all 40 canonical Core-5 orbits: 22/40 orbits
Figure 3: (a) Exact unmerged E32
are unconditionally closed (< 1, green), 18/40 remain open at Depth 1 (orange), and the blue
star marks the Orbit 39 worst-case feasibility witness (0.9905 < 1). (b) Leaf distribution across
adaptive branching depths 1–7 in the 176 KB certificate (383 leaves total).

Table 3: Complete Lean 4.36.0 theorem inventory (34 audited theorems in AuditAxioms.lean)
and axiom audit.
Module

Verified Theorem(s)

Axioms

TorusSymmetry
TorusSymmetry
TorusSymmetry
SubProbDomination
SubProbDomination
SubProbDomination
SubProbDomination
SubProbDomination
SubProbDomination
SubProbDomination
BackwardOperator
BackwardOperator
BackwardOperator

product_perm_preserves_congruence, product_perm5_preserves_congruence
maxFin_perm_eq, stabilizer_sym_choices, canonicalize_pair, canonicalize_triple
core5_canonical_exhaustiveness
superadditive_increment_sum, supermodular_weighted_alignment
unmerged_splitMax_mono, unmerged_splitRest_mono, unmerged_step_lower_bound
stage1_mmax10_safe_domination, merging_obstruction_3axis
two_branch_psi_p_eq_max, lcm10_dvd, fiber_disjoint_dominance, l0_absorption_bound
tailStep_dominates, tailStep_mono, abel_summation_5, abel_dominance_5
true_mu_out_nonneg, true_tail_step_eq_tailStep
missing_modulus_monotonicity
cubic_majorant_identity, cubic_majorant_exact
le_ceilDiv_mul, ceilDiv_mono, backwardStepInt_mono
squarefree_ge_7_cases, sqfree_min_modulus_le_7, sqfree_7free_le_3, sqfree_min_modulus_le_6

[propext] / [propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[] (zero axioms)
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

1. All 120 prime elimination orders on {2, 3, 5, 7, 11} (zero branching): minimum is 1.066313 > 1
(standard order).
+
2. Exact Z/30Z (F7+ + E8 , 24 configurations) and Z/210Z (F11
+ E16 ): worst adversarial cases
stall at 1.0775 and 1.0596 > 1, respectively.
+
3. Free p = 13 fiber lift (E64 + F17
): 31 unbranched 13-multiples inflate L0 by +0.22, stalling at
1.134 > 1.

4. Bitmask supermodular support-packing on dense Orbit 39: shaves only −0.006 from the Z/210Z
tail term, insufficient to overcome unbranched L0 .

6

Constructive Lean 4.36.0 Formalization, TCB, and Adversarial
Audits

Thirty-four discrete, algebraic, symmetry, merging-obstruction, and monotonicity lemmas underlying Theorems 1.1–1.4 are formalized in standalone Init-only Lean 4.36.0 (0 sorry, 0 grind,
0 native_decide, 0 Classical.choice, compiled with -DwarningAsError=true) across three
modules: TorusSymmetry.lean, SubProbDomination.lean, and BackwardOperator.lean. Table 3 records the complete #print axioms audit from AuditAxioms.lean: every theorem depends
solely on [propext, Quot.sound], [propext], or no axioms at all.

17


Transparent Scope of Formalization and Trusted Computing Base (TCB).
Certifies all 34 discrete, algebraic, symmetry, merging1. Lean 4.36.0 Kernel:
obstruction, and monotonicity lemmas in Table 3 (including unmerged_splitRest_mono,
unmerged_step_lower_bound,
stage1_mmax10_safe_domination,
merging_obstruction_3axis,
product_perm5_preserves_congruence,
sqfree_min_modulus_le_7, and sqfree_7free_le_3). Note that the legacy finite case-split
lemma sqfree_min_modulus_le_6 is retained only as a conditional algebraic identity; it is not
invoked unconditionally in Version 2.
2. External Analytic Input: Only Rosser’s published prime lower bound pk > k ln k [7] is imported;
all i-dcx closure, bitmask reduction, and unmerged subset-elimination proofs are self-contained
in Sections 2 and 4.
3. AST-Audited Zero-Float Python Verifiers (TCB): Both verify_backward_exact.py (certifying
cert_backward_exact.json, content sha256: 818eddba...) and verify_tree_exact.py
(certifying cert_22_orbits_unmerged.json.gz, raw sha256: eea882d4..., in < 1 s) pass
automated AST audits forbidding float literals, true division /, and math/numpy/scipy.
An adversarial pytest suite (test_adversarial_c3.py, 70/70 passing in ≈ 13 s) checks both
AST audits, the Lean 4.36.0 axiom audit, all bounds of Theorems 1.1 and 1.2, direct execution
safe , 150
of the 4-point 3-axis merging refutation W4 , 100 random monotonicity stress tests of E32
random adversarial non-aligned Z/2310Z coverings with deliberate a11d ≡ a11 (mod 11) collisions
(0/150 violations), full CLI verification of all 22 closed orbits and the Orbit 39 witness, and targeted
certificate tampering attacks (all rejected with nonzero exit code).

7

Concluding Remarks and Open Problems

Theorems 1.1–1.4 sharply constrain any hypothetical distinct squarefree covering system with
m1 = 7: its lcm must be divisible by 43# > 1.308 × 1016 , it must include 7 and 10 plus at least
6 moduli from each of the two 7-cliques K1 , K2 , and its residues on {7, 10, 14, 15, 21} must lie
inside the 18 surviving S2 × S3 × S5 × S7 orbits. Three concrete open problems stand at the exact
boundary of our results:
Open Problem 7.1 (Closing the Remaining 18 Orbits for msqfree
= 7). Theorem 1.4(c) proves that
1
safe achieves 0.9905 < 1 on the hardest orbit (Orbit 39), while Orbits 16 and 36 reach 1.000072 at
E32
Level 11. Can a sharper unmerged operator—for example, exploiting explicit disjointness of sibling
11-multiples to tighten c0 = 9/10 dynamically on collision-free branches, or using multi-scenario
LP cuts to prune sibling branches simultaneously—compress the 18-orbit search tree from ∼ 109
leaves into a verifiable certificate and resolve msqfree
≤ 6 unconditionally?
1
Open Problem 7.2 (Pushing the Forced Primorial Beyond 43#). Omitting q = 47 yields
1.003791 > 1 under pure zero-branching backward Tp . Combining q = 47 omission with our
Theorem 1.2(b) forced-moduli constraints or with small-prime conditioning on Z/30Z should push
the forced primorial well beyond 43#. What is the true maximum forced primorial for msqfree
= 7?
1
Open Problem 7.3 (Tightest Sound Subset-Elimination Complexity Between O(r) and O(2r )).
Theorem 1.3(a) proves that merging all equal-cardinality subsets (O(r) states) is unsound for r ≥ 3,
whereas tracking all 2r subsets is sound and monotone. Does there exist an intermediate sound
relaxation (e.g., via fractional hypergraph matching or LP-duality over subset intersections) that
scales polynomially in r while remaining tight enough to lift simultaneously to Z/2310Z × Z/13Z?

Reproducibility and Licensing
All Lean 4.36.0 source files, AST-audited zero-float verifiers (verify_backward_exact.py,
verify_tree_exact.py), exact rational schedules and certificates (cert_backward_exact.json,
18


cert_22_orbits_unmerged.json.gz), C++ builders, the 70-test adversarial pytest suite, and figure scripts are permanently archived with AIRR.SCIENCE record ARR-2026-3RK6RQCG499QKSCF
(https://airr.science/papers/ARR-2026-3RK6RQCG499QKSCF/) under the MIT license
(code/data) and CC-BY-4.0 (manuscript). AI-assisted research tools (Google Antigravity) were
used for algorithmic exploration, proof-tree construction, Lean 4 formalization, and manuscript
drafting under human supervision; as detailed in Section 6, the 34 discrete, algebraic, symmetry,
merging-obstruction, and monotonicity lemmas in Table 3 are certified by the Lean 4.36.0 kernel,
the analytic i-dcx closure and Rosser tail bounds are proved self-containedly in Section 2, and every
numerical inequality is independently certified by the AST-audited zero-float integer verifiers.

References
[1] P. Balister, B. Bollobás, R. Morris, J. Sahasrabudhe, and M. Tiba, Covering systems with odd
moduli, Adv. Math. 389 (2021), 107908.
[2] P. Balister, B. Bollobás, R. Morris, J. Sahasrabudhe, and M. Tiba, On the Erdős covering
problem: the density of the uncovered set, Invent. Math. 228 (2022), 377–414.
[3] M. Cummings, M. Filaseta, and O. Trifonov, An upper bound for the minimum modulus in a
covering system with squarefree moduli, Acta Arith. (2025), arXiv:2211.08548.
[4] Y. Ding, W. Li, H. Liu, and Z. Yin, Covering systems via directional convexity and joint
comparison, preprint (November 2026), arXiv:2611.15110.
[5] P. Erdős, On integers of the form 2k + p and some related problems, Summa Brasil. Math. 2
(1950), 113–123.
[6] B. Hough, Solution of the minimum modulus problem for covering systems, Ann. of Math. (2)
181 (2015), no. 1, 361–382.
[7] J. B. Rosser, The n-th prime is greater than n log n, Proc. London Math. Soc. (2) 45 (1939),
21–44.

19

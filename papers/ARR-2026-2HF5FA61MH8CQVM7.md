# Optimal Parabolic-Baseline Geometry, Certified Primal-Dual Linear-Programming Certificates, and Complete Formal Verification for Erdos Problem #170

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2HF5FA61MH8CQVM7/](https://airr.science/papers/ARR-2026-2HF5FA61MH8CQVM7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2HF5FA61MH8CQVM7/ARR-2026-2HF5FA61MH8CQVM7-v2.pdf](https://airr.science/papers/ARR-2026-2HF5FA61MH8CQVM7/ARR-2026-2HF5FA61MH8CQVM7-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2HF5FA61MH8CQVM7` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Erdos Problem 170, sparse rulers, restricted difference bases, additive combinatorics, hyperplane cover, linear programming certificate, Lean 4, Mathlib
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262hf5fa61mh8cqvm7.v2](https://n2t.net/ark:/77985/a1arr20262hf5fa61mh8cqvm7.v2)

## How to Cite

> Lluis Eriksson (2026). Optimal Parabolic-Baseline Geometry, Certified Primal-Dual Linear-Programming Certificates, and Complete Formal Verification for Erdos Problem #170. AIRR.SCIENCE, ARR-2026-2HF5FA61MH8CQVM7 (v2). https://airr.science/papers/ARR-2026-2HF5FA61MH8CQVM7/

```bibtex
@article{arr_2026_2hf5fa61mh8cqvm7,
  author  = {Lluis Eriksson},
  title   = {{Optimal Parabolic-Baseline Geometry, Certified Primal-Dual Linear-Programming Certificates, and Complete Formal Verification for Erdos Problem #170}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2HF5FA61MH8CQVM7 (v2)},
  url     = {https://airr.science/papers/ARR-2026-2HF5FA61MH8CQVM7/},
}
```

## Abstract

Upgrades ARR-2026-2HF5FA61MH8CQVM7 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/SparseRulers170.lean, 56/56 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_erdos170_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-2HF5FA61MH8CQVM7 v2 · arr:version:97013435-d83d-4961-a47a-1d46e32063d8

Optimal Parabolic-Baseline Geometry, Certified
Primal–Dual Linear-Programming Certificates, and
Complete Formal Verification for Erdős Problem #170
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

09 December 2026

Abstract
A complete restricted sparse ruler (or restricted difference basis) of span N ∈ N is a
subset A ⊆ {0, 1, . . . , N } such that every integer d ∈ {1, . . . , N } admits a representation
d = x − y with x, y ∈ A.
√ Let F (N ) denote the minimum cardinality of such a set and
let c := limN →∞ F (N )/ N (whose existence was proved by Erdős and Gál in 1948; determining c is Erdős Problem #170). For sixty-three years Wichmann’s explicit block
construction (c2 ≤ 3, 1963) stood as the best upper bound until an anonymous preprint
(ARR-2026-0M01J8552W9GAR5R, November 2026) broke the c2 = 3 barrier via a four-stage
architecture combining a lifted Erdős–Turán parabolic baseline, linear-programming partner
weights, finite-field simultaneous hyperplane covers, and Ruzsa–Erdős–Gál carry-free coordinate
folding, proving 125|A|2 ≤ 374N (374/125 = 2.992) at aspect ratio (R, a) = (3, 1) and bin
resolution M = 4 without releasing Lean 4 source code.
In Version 2 of this record we give a completely self-contained mathematical exposition and dual machine-checked verification of our parabolic-baseline optimization along
the exact even-parity coverage threshold R − 2a = 1, locating the optimal aspect ratio
(R, a) = (7/2, 5/4) and establishing four certified results: (1) an explicit M = 120 (420bin, 840-constraint) exact integer primal LP certificate (tabulated in full in Appendix A)
yielding 25|A|2 ≤ 73N (73/25 = 2.920) and the rigorously proved parametric asymptotic
bound c2 ≤ 3269916340681/1120000000000 = 2.919568161322 . . . ; (2) a newly solved and
fully certified M = 240 (840-bin, 1,680-constraint) exact integer primal LP certificate yielding 5000|A|2 ≤ 14591N (14591/5000 = 2.9182) and the exact asymptotic bound c2 ≤
2941539682537369/1008000000000000 = 2.918194129501 . . . , exhibiting the same universal zerosupport gap [5/4, 233/120) across both discretizations; (3) exact integer LP weak-duality certificates at both M = 120 (c2LP (120) ≥ 46694797634023/15997216121104 = 2.918932724327 . . . ,
duality gap ≤ 6.36 × 10−4 ) and M = 240 (c2LP (240) ≥ 81675122930041/27989808927472 =
2.918030742606 · · · > 1459/500 = 2.918, duality gap ≤ 1.64 × 10−4 ), together with a divisor
subdivision monotonicity lemma proving rigorously that no partner distribution at resolution
M = 240 or any divisor M | 240 on (7/2, 5/4) can achieve c2 ≤ 1459/500 = 2.918 (and
explaining the O(1/M ) plateau near 2.91731); and (4) complete self-contained proofs of all
four stages—including a corrected disjoint-additive Proposition 2.2 with sharpened overlap
bound ≤ 6, Galois-field simultaneous hyperplane covers, Ruzsa’s cyclic difference basis with
(2h + 2)-step carry-free folding, Erdős–Gál patching with explicit N > L, and a general parametric ε → 0+ asymptotic limit theorem. All M = 120 and M = 240 primal/dual certificates,
the abstract weak-duality theorem, and core structural identities are formally verified in a
bundled standalone zero-import Lean 4.36.0 file (lean/SparseRulers170.lean, 56 audited
theorems, 0 sorry, 0 warnings, 0 native_decide) paired with an AST-audited zero-float
Python suite (AST=(0,0,0), 6/6 pytest), complementing the public 9-module Lean 4.31.0 +
Mathlib repository (v1.0.0) that originally formalized 25|A|2 ≤ 73N .

1


1

Introduction, Historical Context, and Main Results

Definition 1.1 (Complete Restricted Sparse Ruler). For N ∈ N, a finite set A ⊆ {0, 1, . . . , N }
is a complete restricted sparse ruler (or restricted difference basis) of span N if for every integer
d ∈ {1, . . . , N } there exist x, y ∈ A such that y + d = x. Define
F (N ) := min |A| : A ⊆ {0, 1, . . . , N } is a complete restricted sparse ruler ,
F (N )
c := lim √ .
N →∞
N


Existence of the limit c was established by Erdős and Gál [6] (see also Rédei–Rényi [10] and
Bloom’s problem registry [5]); determining its exact value—equivalently c2 = limN →∞ F (N )2 /N —
is Erdős Problem #170. Classical lower bounds due to Rédei–Rényi [10] and Leech [9] give
c2 ≥ 2.434 . . . (with an existential ε > 0 improvement for the unrestricted problem by Bernshteyn
and Tait [4]). On the upper-bound side, Wichmann’s explicit block construction [11] stood at
c2 ≤ 3 for sixty-three years (see also Golay [8]).
November–December 2026 Developments and Calibrated Priority. On 29 November 2026, an anonymous preprint deposited on AIRR.SCIENCE [2] broke Wichmann’s c2 = 3
barrier via a four-stage probabilistic-algebraic construction: (i) a lifted Erdős–Turán parabolic
baseline with LP-weighted partner distribution, (ii) finite-space probabilistic sampling producing
(q + 1)-matchings of witnesses, (iii) a finite-field simultaneous hyperplane cover over F2h
q separating
baseline and partner marks by parity, and (iv) iterated Ruzsa carry-free cyclic coordinate folding
followed by Erdős–Gál exceptional-band patching. Fixing the aspect ratio (R, a) = (3, 1) and
resolution M = 4 (12 bins), [2] proved 125|A|2 ≤ 374N (374/125 = 2.992, asymptotic 2.991322 . . . )
without releasing public Lean 4 source code.
In Version 1 of the present record (30 November 2026), we identified the exact even-parity
baseline coverage boundary R − 2a = 1, optimized the geometry to (R, a) = (7/2, 5/4), constructed
an M = 120 (420-bin) exact integer LP certificate proving 25|A|2 ≤ 73N (73/25 = 2.920, increasing
the margin below 3 tenfold), and released the first public, independently compilable MIT-licensed
Lean 4 + Mathlib formalization (https://github.com/lluiseriksson/erdos-170-sparserulers, tag v1.0.0). For full scholarly accuracy as of December 2026, we note that our parabolicbaseline bound is not the sharpest known upper bound on Erdős Problem #170: a subsequent
same-day preprint [1] built directly on our (7/2, 5/4) parabolic geometry and formalization to
refine the weight certificate to 500|A|2 ≤ 1459N (2.918), while an entirely different continuous
autocorrelation reduction [7] lowered the formally verified bound to 16|A|2 ≤ 39N (2.4375),
followed by a general continuous variational transfer theorem [3]. The purpose of Version 2 of the
present paper is to provide the definitive, completely self-contained mathematical monograph and
dual machine-checked verification of the parabolic-baseline + LP + hyperplane-cover method on
R − 2a = 1, resolving every expository, certificate-completeness, and asymptotic-closure gap of
Version 1 while establishing exact integer LP weak-duality barriers at both M = 120 and M = 240
that rigorously explain the c2 ≈ 2.9173 structural plateau of the single-parabola architecture.
Theorem 1.2 (Certified Primal–Dual Parabolic-Baseline Bounds at M = 120 and M = 240). Let
(R, a) = (7/2, 5/4) lie on the sharp parabolic-baseline locus R − 2a = 1.
(i) Concrete finite-tolerance sparse rulers (M = 120 and M = 240): For every cutoff
L ∈ N, there exist integers N1 , N2 > L and complete restricted sparse rulers A1 ⊆ {0, . . . , N1 }
and A2 ⊆ {0, . . . , N2 } such that
25 |A1 |2 ≤ 73 N1

 73

25


= 2.920 ,

5000 |A2 |2 ≤ 14591 N2

 14591

5000


= 2.9182 .

(ii) Exact parametric asymptotic upper bounds: Letting the sampling, folding, and patching
tolerances tend to 0+ (Theorem 5.1), the certified M = 120 (420-bin) and M = 240 (840-bin)
2


Method / Reference
Wichmann (1963) [11]
Anonymous (Nov 2026) [2]
This work (M = 120 primal)
This work (M = 120 dual LB)
This work (M = 240 primal)
This work (M = 240 dual LB)
Parabolic M = 480 / M → ∞ (num.)
Anonymous (Nov 2026) [1]
Eriksson (Nov 2026) [7]
Transfer series (Dec 2026) [3]

Geometry (R, a), M

Exact / Asymptotic c2

Concrete Bound

Verification

Explicit blocks
Parabolic (3, 1), 4
Parabolic (7/2, 5/4), 120
Parabolic (7/2, 5/4), 120
Parabolic (7/2, 5/4), 240
Parabolic (7/2, 5/4), 240
Parabolic (7/2, 5/4)

3.000000 . . .
2.991322 . . .
2.919568 . . .
≥ 2.918933 . . .
2.918194 . . .
≥ 2.918031 . . .
2.917738 → 2.91731

—
374/125 = 2.992
73/25 = 2.920
LP lower barrier
14591/5000 = 2.9182
Strictly > 2.918
Numerical ref.

Analytic
Private Lean
Lean 4 + Q-Py
Lean 4 + Q-Py
Lean 4 + Q-Py
Lean 4 + Q-Py
HiGHS LP

Parabolic (7/2, 5/4)
Cont. autocorrelation
Variational measure

< 2.918
< 2.4375
Exact transfer

1459/500 = 2.918
39/16 = 2.4375
Effective series

Lean 4 (ext.)
Lean 4 (ext.)
Analytic

Table 1: Calibrated historical and 2026 progression of upper bounds (and certified parabolic-LP
lower barriers) for Erdős Problem #170. Lower bound: Leech (1956) [9], c2 ≥ 2.434 . . . .
Stage 1 (Sec. 2)
Parabolic Baseline
B on R − 2a =
1 at (7/2, 5/4)
+ Primal–Dual LP
(M = 120, 240)

Stage 2 (Sec. 3)
Finite-Sum Sampling
Ω = (Fin k → Fin T )
(q + 1)-matchings,
δ ≤ 10−20

Stage 3 (Sec. 4.1)
Hyperplane Cover
over F2h
q via Fq r
G = Z/pZ×Z/2Z×F2h
q

Stage 4 (Sec. 4.2–3)
2h + 2 Ruzsa Foldings
+ Erdős–Gál Patching
⇒ A ⊆ {0, . . . , N },
N > L

Figure 1: Four-stage probabilistic-algebraic construction pipeline (originating in [2], optimized
and certified with exact primal–dual LP certificates in this work).
integer LP certificates yield the exact rational asymptotic bounds
c2 ≤
c2 ≤

3269916340681
54248732
=
= 2.919568161322 . . .
2
7 · 1200000
1120000000000

1084719262
2941539682537369
=
= 2.918194129501 . . .
2
7 · 24000000
1008000000000000

(M = 120),
(M = 240).

(iii) Exact integer LP weak-duality barriers: For every nonnegative partner weight vector (c0 , w0 , . . . , wNbins −1 ) feasible for the (R, a) = (7/2, 5/4) parabolic-baseline LP (10), the
resulting squared asymptotic constant satisfies
c2LP (120) ≥

46694797634023
= 2.918932724327 . . .
15997216121104

(gap ≤ 6.36 × 10−4 ),

81675122930041
1459
= 2.918030742606 . . . >
= 2.918
(gap ≤ 1.64 × 10−4 ).
27989808927472
500
In particular, by divisor subdivision monotonicity (Lemma 2.4), no feasible partner
distribution at resolution M = 240—nor at any divisor M | 240 (including M ∈
{4, 8, 12, 16, 20, 24, 30, 40, 48, 60, 80, 120, 240})—on (7/2, 5/4) can achieve c2 ≤ 1459/500 =
2.918.
c2LP (240) ≥

2

Optimal Parabolic Geometry on R − 2a = 1, Primal LP Certificates, and Weak-Duality Barriers

Notation. Throughout, for any positive integer n, we write [n] := {0, 1, . . . , n − 1}. Elements
of [n] × Z/pZ are written as pairs x = (x.1, x.2) with height projection x.1 ∈ [n] and modular
residue projection x.2 ∈ Z/pZ.
Fix an integer bin resolution M ≥ 4 divisible by 4, and set
7
Nbins := M,
2

5
iA := M,
4

R :=
3

Nbins
7
= ,
M
2

a :=

iA
5
= ,
M
4


so that the exact algebraic threshold
Nbins = 2 iA + M

R − 2a = 1

⇐⇒

(1)

holds identically. Fix an integer scaling factor scale ≥ 1 (specifically (M, Nbins , iA , scale) =
(120, 420, 150, 10,000) or (240, 840, 300, 100,000)). Given primes q ≥ 3 and p ≥ 3, define
p
s := 1 +
,
M · scale


m := scale · s,

n := Nbins m,

ℓ := q 2 .

(2)

Immediately from the floor inequality we have
p ≤ M m ≤ p + M · scale,

(3)

so m = p/M + O(1) as p → ∞, and n = R(M m) = 72 p + O(1).
Define the baseline mark set B ⊆ [n] × Z/pZ as the union of the complete zero-height fiber
and a lifted Erdős–Turán parabolic arc:
B := {0} × Z/pZ ∪ (j, j 2 mod p) : iA m ≤ j < n .


(4)

Its cardinality obeys

9
M m.
(5)
4
Call a target D = (d, α) ∈ [n] × Z/pZ interior if d + ℓ ≤ n and p ∤ d, and denote the set of all
interior targets by

Dint := (d, α) ∈ [n] × Z/pZ : d + ℓ ≤ n and p ∤ d .
|B| ≤ p + (Nbins − iA ) m = p +

Notice that p ∤ d automatically implies d ≥ 1.
Proposition 2.1 (Complete Even-Parity Baseline Coverage on R − 2a = 1). For every odd prime
p ≥ 3 and every interior target D = (d, α) ∈ Dint , there exist distinct baseline marks b1 , b2 ∈ B
such that b2 .1 + d = b1 .1 and b1 .2 − b2 .2 = α in Z/pZ.
Proof. Since D ∈ Dint , we have p ∤ d and d < d + ℓ ≤ n; in particular d ≥ 1, so b2 .1 + d = b1 .1
guarantees b1 =
̸ b2 . Case 1: d ≥ iA m. Choose b1 := (d, d2 mod p) ∈ B and b2 := (0, (d2 −
α) mod p) ∈ B. Then b2 .1 + d = d = b1 .1 and b1 .2 − b2 .2 = α.
Case 2: 1 ≤ d < iA m. Since p is an odd prime and p ∤ d, the element 2d is invertible in Z/pZ.
Let j0 := (α − d2 )(2d)−1 ∈ Z/pZ, and let j ∈ [iA m, iA m + p) be the unique integer satisfying
j ≡ j0 (mod p). By (1) and (3),
j + d < (iA m + p) + iA m ≤ (2 iA + M ) m = Nbins m = n.
Hence both b2 := (j, j 2 mod p) and b1 := (j + d, (j + d)2 mod p) lie in B, with b2 .1 + d = b1 .1 and
b1 .2 − b2 .2 = (j + d)2 − j 2 = 2jd + d2 ≡ α (mod p).
To cover odd-parity targets via partner marks, assign each height j ∈ [n] an integer ticket
multiplicity
tj := ℓ w⌊j/m⌋ + (M c0 ) m 1j<ℓ ,
(6)
where c0 ∈ N and w = (w0 , . . . , wNbins −1 ) ∈ NNbins are nonnegative integer LP weights. Set
ktot := M c0 +

Nbins
X−1

wj ,

wmax :=

j=0

max

0≤j<Nbins

wj ,

Rmax := wmax ℓ + (M c0 ) m.

(7)

Whenever ℓ ≤ n, grouping the heights [n] into Nbins bins of size m and summing over all p modular
residues yields the exact total ticket count
T :=

X
y∈[n]×Z/pZ


ty.1 = p ℓm

Nbins
X−1
u=0

4


wu + (M c0 ) m ℓ = ktot m p ℓ,

(8)


and every position y ∈ [n] × Z/pZ has ty.1 ≤ Rmax .
For each shift offset e ∈ {0, 1} and bin index i ∈ [Nbins ], define the discrete LP shift sum and
constraint functional
S(e, i) :=

Nbins
X−1

wj 1iA ≤j+i+e<Nbins + 1iA +i+e≤j<Nbins ,

(9)


j=0

LHS(e, i) := M wi + c0 1iA ≤i<Nbins + S(e, i).

(10)


Notice that with prefix sums Pr :=
operations:

j=0 wj (0 ≤ r ≤ Nbins ), the sum (9) evaluates in O(1)

Pr−1

S(e, i) = PNbins −(i+e) − Pmin(Nbins −(i+e), max(0, iA −(i+e))) + PNbins − Pmin(Nbins , iA +i+e) .


(11)

For any target D = (d, α) ∈ [n] × Z/pZ, let E(D) ⊆ [n] × Z/pZ be the set of eligible
partner positions y admitting a baseline mark b ∈ B with (y.1 + d = b.1 and b.2 − y.2 = α) or
P
(b.1 + d = y.1 and y.2 − b.2 = α), and let HD := y∈E(D) ty.1 be its total ticket mass.
Proposition 2.2 (Disjoint-Additive LP Witness Reduction with Sharpened Overlap Bound). Let
(c0 , w) be any nonnegative integer LP vector on (R, a) = (7/2, 5/4) satisfying
Λmin :=

min

e∈{0,1}, 0≤i<Nbins

LHS(e, i) ≥ M · scale.

Then for every prime p ≥ 10 · M · scale (so that n = 72 M m < 4p), every q ≥ 1 with ℓ = q 2 ≤ n,
and every interior target D = (d, α) ∈ Dint ,
M (HD + 6 Rmax ) ≥ Λmin p ℓ.

(12)

Proof. Write d = im + rd with i = ⌊d/m⌋ ∈ [Nbins ] and rd = d mod m ∈ [m]. Consider the
following three subsets of E(D):
E0 (d) := {d} × Z/pZ,
Eup (d, α) :=


j, (j + d)2 − α mod p : j ∈ Jup (d) ,

Jup (d) := {j ∈ [n] : iA m ≤ j + d < n},

Edn (d, α) :=


j, (j − d) + α mod p : j ∈ Jdn (d) ,

Jdn (d) := {j ∈ [n] : iA m + d ≤ j}.


2


We verify containment in E(D): (a) Every y = (d, z) ∈ E0 (d) is witnessed by b = (0, z − α) ∈
{0} × Z/pZ ⊆ B since b.1 + d = y.1 and y.2 − b.2 = α. (b) Every y = (j, (j + d)2 − α) ∈ Eup (d, α)
is witnessed by the parabola mark b = (j + d, (j + d)2 ) ∈ B since y.1 + d = b.1 and b.2 − y.2 = α;
note that y itself need not lie on the parabola, so its residue y.2 is uniquely prescribed by j and
α. (c) Every y = (j, (j − d)2 + α) ∈ Edn (d, α) is witnessed by b = (j − d, (j − d)2 ) ∈ B since
b.1 + d = y.1 and y.2 − b.2 = α.
Step 1 (Pairwise intersections ≤ 6). Because E0 (d) is strictly the height-d fiber alone, while
Eup (d, α) and Edn (d, α) each contain at most one element at any given height j, we have
|E0 (d) ∩ Eup (d, α)| ≤ 1,

|E0 (d) ∩ Edn (d, α)| ≤ 1.

If y = (j, z) ∈ Eup (d, α) ∩ Edn (d, α), then (j + d)2 − α ≡ (j − d)2 + α (mod p), which simplifies
to 4dj ≡ 2α (mod p). Since p ≥ 5 is prime and p ∤ d, we have p ∤ 4d, so j mod p is uniquely
determined. Because M m ≤ p + M · scale and p ≥ 10 M · scale, we have
n=

7
7
77
7
M m ≤ p + M · scale ≤
p < 4p,
2
2
2
20

so at most ⌈n/p⌉ ≤ 4 integers j ∈ [n] fall into any residue class mod p (verified universally
in Lean as prop4_overlap_bound_4_general). Thus |Eup (d, α) ∩ Edn (d, α)| ≤ 4. Since
E0 ∪ Eup ∪ Edn ⊆ E(D) and ty.1 ≤ Rmax for every y, inclusion–exclusion gives
X
y∈E0

ty.1 +

X
y∈Eup

ty.1 +

X

ty.1 ≤ HD + |E0 ∩Eup |+|E0 ∩Edn |+|Eup ∩Edn | Rmax ≤ HD +6 Rmax .


y∈Edn

(13)
5


Step 2 (Disjoint additive accounting of the low-height spike on Eup ). For E0 (d), dropping
P
the nonnegative spike term in (6) yields y∈E0 (d) ty.1 = p td ≥ p ℓ wi . For Eup (d, α), the map
j 7→ (j, (j + d)2 − α) is injective on Jup (d), so the two additive terms of tj = ℓw⌊j/m⌋ + (M c0 )m1j<ℓ
separate with zero double-counting:
ty.1 = ℓ

X
y∈Eup

w⌊j/m⌋ + (M c0 ) m · Jup (d) ∩ [0, ℓ) .

X
j∈Jup (d)

Whenever i ≥ iA , we have d ≥ im ≥ iA m, and since D ∈ Dint obeys d + ℓ ≤ n, every j ∈ [0, ℓ)
satisfies iA m ≤ j + d < n, i.e., [0, ℓ) ⊆ Jup (d) and |Jup (d) ∩ [0, ℓ)| = ℓ. Therefore
(M c0 ) m ℓ 1iA ≤i<Nbins ≤ (M c0 ) m · Jup (d) ∩ [0, ℓ) .
For Edn (d, α), dropping the spike term gives y∈Edn ty.1 ≥ ℓ j∈Jdn (d) w⌊j/m⌋ .
Step 3 (Exact bin-shift convex combination). Write each height j ∈ [n] uniquely as j = um + t
with u ∈ [Nbins ] and t ∈ [m], so w⌊j/m⌋ = wu . For Jup (d), write j + d = (u + i)m + (t + rd ):
P

P

• If 0 ≤ t < m − rd (there are m − rd such t), then 0 ≤ t + rd < m, so iA m ≤ j + d < Nbins m
holds if and only if iA ≤ u + i < Nbins .
• If m − rd ≤ t < m (there are rd such t), then j + d = (u + i + 1)m + (t + rd − m) with
0 ≤ t + rd − m < m, so iA m ≤ j + d < Nbins m holds if and only if iA ≤ u + i + 1 < Nbins .
Similarly, for Jdn (d), the condition iA m + d ≤ j ⇐⇒ (iA + i)m + rd ≤ um + t holds:
• for rd ≤ t < m (m − rd values) if and only if iA + i ≤ u < Nbins ;
• for 0 ≤ t < rd (rd values) if and only if iA + i + 1 ≤ u < Nbins .
Both families thus share the exact same convex weights (m − rd ) and rd , yielding the exact identity
w⌊j/m⌋ +

X
j∈Jup (d)

X

w⌊j/m⌋ = (m − rd ) S(0, i) + rd S(1, i).

(14)

j∈Jdn (d)

Combining Steps 1–3 with m Λmin ≤ (m − rd ) LHS(0, i) + rd LHS(1, i) = mM (wi + c0 1iA ≤i<Nbins ) +
(m − rd )S(0, i) + rd S(1, i) and p ≤ M m, we obtain
m (Λmin p ℓ) ≤ mM wi p ℓ + mM c0 1iA ≤i<Nbins p ℓ + (m − rd )S(0, i) + rd S(1, i) p ℓ


≤ M m p ℓ wi + (M c0 ) m ℓ 1iA ≤i<Nbins + ℓ (m − rd )S(0, i) + rd S(1, i)


≤ M m (HD + 6 Rmax ).
Canceling the positive factor m yields (12).

2.1

Exact Integer LP Weak-Duality Theorem and Primal–Dual Certificates

To certify not only upper bounds but also rigorous lower bounds on what any partner weight
distribution (c0 , w) ≥ 0 can achieve at discretization M , consider nonnegative integer dual
multipliers y0 , y1 ∈ NNbins corresponding to constraints e = 0 and e = 1 of (10). Define the
transpose columns
(A⊤ y)0 := M

Nbins
X−1

(y0,i + y1,i ),

i=iA
⊤

(A y)1+j := M (y0,j + y1,j ) +

X Nbins
X−1
e∈{0,1}

ye,i 1iA ≤j+i+e<Nbins + 1iA +i+e≤j<Nbins


i=0

for 0 ≤ j < Nbins . Just as (11) evaluates primal rows in O(1) via weight prefix sums, the
P
dual columns (A⊤ y)1+j evaluate in O(1) via dual prefix sums Ye (r) := r−1
i=0 ye,i , because iA ≤
j + i + e < Nbins and iA + i + e ≤ j define contiguous intervals in i.
6


Theorem 2.3 (Exact Integer LP Weak Duality). Suppose y0 , y1 ∈ NNbins and Qdual ∈ N>0 satisfy
P bins −1
(A⊤ y)0 ≤ M Qdual and (A⊤ y)1+j ≤ Qdual for all 0 ≤ j < Nbins . Let Σy := N
(y0,i + y1,i ).
i=0
Then for every nonnegative integer primal solution (c0 , w) satisfying LHS(e, i) ≥ M · scale for all
e ∈ {0, 1} and i ∈ [Nbins ],


Σy · (M · scale) ≤ Qdual · M c0 +

Nbins
X−1


(15)

wj ,

j=0

and consequently the squared asymptotic constant associated with (c0 , w) obeys
c2LP (M )

≥

1 + (R − a) + Σy /Qdual
2R

2

=

(13 Qdual + 4 Σy )2
.
112 Q2dual

(16)

Proof. By exact finite double-sum interchange (mechanized over N in SparseRulers170.abstra
ct_lp_weak_duality),
(M · scale) Σy ≤

Nbins
X−1

y0,i LHS(0, i) + y1,i LHS(1, i)


i=0

= c0 (A⊤ y)0 +

Nbins
X−1


wj (A⊤ y)1+j ≤ Qdual M c0 +

j=0

Nbins
X−1


wj .

j=0

Dividing by Qdual M ·scale gives ktot /(M ·scale) ≥ Σy /Qdual , and substituting R = 7/2, R−a = 9/4
into (1 + R − a + ktot /(M · scale))2 /(2R) yields (16).
Lemma 2.4 (Divisor Subdivision Monotonicity). Suppose 4 | M1 and M2 = rM1 for an integer
r ≥ 1 on (R, a) = (7/2, 5/4) (so N2 = rN1 and iA,2 = riA,1 ). Then c2LP (M2 ) ≤ c2LP (M1 ).
Proof. Given any nonnegative feasible resolution-M1 solution (c0 , w(1) ) with scaling scale, define a
(2)
(1)
resolution-M2 vector with the same (c0 , scale) by repeating each bin weight r times: wru+s := wu
P
(2)
(1)
(1)
1 −1
(u ∈ [N1 ], s ∈ [r]). Then ktot = rM1 c0 + r N
u=0 wu = rktot , leaving ktot /(M · scale) unchanged.
For any e ∈ {0, 1} and fine bin i2 = ri + t (i ∈ [N1 ], t ∈ [r]), put θ := t + e ∈ {0, . . . , r}.
Exactly as in Step 3 of Proposition 2.2 (with m 7→ r and rd 7→ θ), grouping j2 = ru + s yields
S2 (e, ri + t) = (r − θ)S1 (0, i) + θS1 (1, i), while riA,1 ≤ ri + t < rN1 ⇐⇒ iA,1 ≤ i < N1
(2)
(1)
gives M2 (wri+t + c0 1iA,2 ≤ri+t<N2 ) = rM1 (wi + c0 1iA,1 ≤i<N1 ). Hence LHS2 (e, ri + t) = (r −
θ)LHS1 (0, i) + θ LHS1 (1, i) ≥ rM1 scale = M2 scale.
Solving the primal and dual LPs at (R, a) = (7/2, 5/4) for both M = 120 and M = 240
and rounding to exact integers produces the four certified objects summarized in Table 2 and
visualized in Figure 2. Strikingly, both resolutions exhibit the exact same normalized zero-support
gap [5/4, 233/120) = [1.25, 1.9416 . . . ) (83 consecutive zero bins j ∈ [150, 232] at M = 120 and
166 consecutive zero bins j ∈ [300, 465] at M = 240), reflecting that near the parabola onset
a = 5/4 the zero-fiber and upward-shift terms already saturate (10). Furthermore, Table 2
and Figure 2(b) confirm linear O(1/M ) convergence of the LP optimum toward a continuous
single-parabola plateau c2LP (∞) ≈ 2.917313, and combining our exact M = 240 dual lower bound
2.91803074 · · · > 1459/500 = 2.918 with Lemma 2.4 proves Theorem 1.2(iii).

3

Pure Finite-Sum Probabilistic Sampling (Parametric Version)

Let (M, Nbins , iA , scale, c0 , w, Λmin ) be any certified LP tuple on (R, a) = (7/2, 5/4) with strict
surplus
Λmin − M · scale
κ :=
>0
M · scale
7


M = 120 (420 bins)

M = 240 (840 bins)

(420, 150, 10,000)
5,451 / 870,753
1,524,873
4,552
j ∈ [150, 232] (83 bins)
1,200,296 at (1, 403)
1,200,000 (840 ineqs.)
3269916340681
= 2.919568161322 . . .
1120000000000
(999,913, 1,270,125) (421 cols.)
46694797634023
= 2.918932724327 . . .
15997216121104
6.354 × 10−4 (0.022%)
25|A|2 ≤ 73N (2.920)

(840, 300, 100,000)
54,412 / 17,413,046
30,471,926
45,589
j ∈ [300, 465] (166 bins)
24,000,240 at (1, 839)
24,000,000 (1,680 ineqs.)
2941539682537369
= 2.918194129501 . . .
1008000000000000
(999,818, 1,269,306) (841 cols.)
81675122930041
= 2.918030742606 . . .
27989808927472
1.634 × 10−4 (0.0056%)
5000|A|2 ≤ 14591N (2.9182)

Certified Quantity
Grid parameters (Nbins , iA , scale)P
Primal spike c0 and weight
Psum wj
Total mass ktot = M c0 +
wj
Maximum weight wmax
Exact contiguous zero-support gap
mine,i LHS(e, i) (attained at (e, i))
Target M · scale (constraints checked)
Exact primal asymptotic c2
Dual (Qdual , Σy ) (columns checked)
Exact dual LP lower bound c2LP (M ) ≥
Certified primal–dual gap
Concrete fixed-margin sparse ruler bound

Table 2: Complete primal and dual integer LP certificate metrics for M = 120 and M = 240 on
(R, a) = (7/2, 5/4), verified in both standalone Lean 4.36.0 and zero-float Python.

(a) Certified LP Partner Weight Profiles (M = 120 vs. M = 240)

(b) Geometric Valley on R − 2a = 1 & O(1/M) Scaling

Exact zero-support gap [5/4, 1.9417)
M = 120 (420 bins, c0/scale = 0.5451)
M = 240 (840 bins, c0/scale = 0.54412)

2.9325

0.3
Parabola onset a = 5/4

0.2
0.1

2.922

2.9275

2.920

2.9250

O(1/M) → 2.91731

2.918

2.918

2.9225

0.000 0.005 0.010 0.015 0.020 0.025

M

1/

2.9200

w≡0
0.0

2.9300
cLP2

0.4

M = 60 LP opt along R − 2a = 1
Optimal (R, a) = (7/2, 5/4)
M = 120 certified (2.919568)
M = 240 certified (2.918194)

2.9350

Squared constant c2

Normalized LP density w⌊Mx⌋/scale

0.5

2.9175
0.0

0.5

1.0

1.5

2.0

2.5

3.0

Normalized height x = j/(Mm) ∈ [0, R] with R = 7/2

3.5

3.0

3.2

3.4

3.6

3.8

4.0

4.2

Aspect ratio R along baseline threshold R − 2a = 1

Figure 2: (a) Certified optimal LP partner weight densities wj /scale for M = 120 and M = 240
on [0, 7/2], showing the universal exact zero-support gap [5/4, 233/120). (b) Convex geometric
valley along the even-parity baseline threshold R − 2a = 1 (M = 60 sweep) minimized at
(R, a) = (7/2, 5/4), with inset showing linear O(1/M ) Richardson convergence to c2LP (∞) ≈ 2.91731
and the 2.918 threshold strictly below the certified M = 240 dual lower bound.
(for M = 120, κ = 296/1200000 > 2.46 × 10−4 ; for M = 240, κ = 240/24000000 = 10−5 ). Set
k := ktot s q and consider the finite uniform sample space Ω := (Fin k → Fin T ) of cardinality
T k , equipped with a ticket-to-position map posOf : Fin T → [n] × Z/pZ whose fiber over every
position y ∈ [n] × Z/pZ has exact cardinality ty.1 (constructed by indexing the disjoint union
F
y [ty.1 ], whose size is T = ktot mpℓ). Then
k
ktot s q
q
=
=
.
T
ktot (scale · s) p ℓ
scale · p ℓ

(17)

Proposition 3.1 (Parametric Deterministic Good Sample via Pure Finite-Sum Concentration).
Let (M, Nbins , iA , scale, c0 , w, Λmin ) have strict surplus κ > 0, set κ0 := min(κ, 1) ∈ (0, 1] and
CR := c0 + 2, and let δ ∈ (0, 1) be arbitrary. Choose primes q, p satisfying
2  36
12CR 
q ≥ max 3,
+
,
δ κ20 κ0 scale
n

s

12CR o
,
κ scale

2(q 2 + 4) o
p ≥ max 10 M · scale, wmax q , c0 M · scale,
.
δ
n

2

8

(18)


Then there exists a deterministic draw ω ∈ Ω such that the set Dgood ⊆ Dint of interior targets
D whose sampled positions {posOf(ωt ) : t ∈ Fin k} witness strictly more than q distinct baseline
marks b ∈ B obeys
([n] × Z/pZ) \ Dgood ≤ δ n p.
(19)
In particular, for δ = 10−20 the concrete prime thresholds q ≥ 1040 and p ≥ 1040 q 2 suffice for both
M = 120 and M = 240.
Proof. Since p ≥ wmax q 2 and p ≥ c0 M · scale, we have Rmax = wmax q 2 + c0 (M m) ≤ p + c0 (p + M ·
scale) ≤ (c0 + 2)p = CR p. For each interior target D ∈ Dint , let A(D) := {u ∈ Fin T : posOf(u) ∈
E(D)}, so |A(D)| = HD . By selecting one witnessing baseline mark b(y) ∈ B for each y ∈ E(D),
we obtain a disjoint partition
A(D) =

Ab (D),

G

Ab (D) := {u ∈ A(D) : b(posOf(u)) = b}.

(20)

b∈B

For fixed b ∈ B, at most two positions y = b ± D can witness b, so |Ab (D)| ≤ 2Rmax ≤ 2CR p.
By Proposition 2.2 and (17), the expected number of ticket hits µD := k|A(D)|/T satisfies
µD =

Λ
 

q HD
q
6CR 
κ
min
q,
≥
p ℓ − 6 CR p = 1 + κ −
q
≥
1
+
scale · p ℓ
scale · p ℓ M
scale · q 2
2

since q 2 ≥ 12CR /(κ scale) follows from (18). For ω ∈ Ω, define Z(ω) := t∈Fin k 1ωt ∈A(D) ,
P
P
Zb (ω) := t∈Fin k 1ωt ∈Ab (D) , and the ordered pair-collision count C(ω) := b∈B Zb (ω)(Zb (ω) −
1). By the elementary integer inequality r ≤ 1r≥1 + r(r − 1) for all r ∈ N (verified as
prop5_collision_indicator_ineq), summing over b ∈ B gives
P

#Bhit (D, ω) := {b ∈ B : Zb (ω) ≥ 1} ≥ Z(ω) − C(ω).
Set ξ := κ60 µD . Since µD ≥ (1 + κ/2)q ≥ (1 + κ0 /2)q and 1 + κ0 /2 ≤ 3/2, we have
µD − q ≥


1−


κ0 /2
κ0
1
µD =
µD ≥
µD = 2ξ.
1 + κ0 /2
1 + κ0 /2
3

Hence whenever #Bhit (D, ω) ≤ q, the bound Z(ω) − C(ω) ≤ q forces (µD − Z(ω)) + C(ω) ≥
µD − q ≥ 2ξ, so we cannot simultaneously have |Z(ω) − µD | < ξ and C(ω) < ξ. Therefore,
pointwise on Ω,
(Z(ω) − µD )2 C(ω)
1#Bhit (D,ω)≤q ≤
+
.
ξ2
ξ
We average over Ω = (Fin k → Fin T ) purely via finite sums (avoiding measure theory).
P
P
Setting pA := |A(D)|/T and g(u) := 1u∈A(D) − pA , we have u∈Fin T g(u) = 0 and u g(u)2 =
P
|A(D)|(1 − pA ) ≤ |A(D)|. Expanding (Z(ω) − µD )2 = t1 ,t2 g(ωt1 )g(ωt2 ) kills all off-diagonal
terms t1 ̸= t2 and leaves
1 X
k X
2
(Z(ω)
−
µ
)
=
g(u)2 ≤ µD .
D
T k ω∈Ω
T u∈Fin T
Similarly, writing Zb (ω)(Zb (ω) − 1) =
exact identity

t1 ̸=t2 1ωt1 ∈Ab (D) 1ωt2 ∈Ab (D) and summing over Ω gives the

P

 |A (D)| 2

X
1 X
k|Ab (D)|  X k|Ab (D)|
2CR
b
C(ω)
=
k(k
−
1)
≤
µD ,
≤
max
k
b∈B
T ω∈Ω
T
T
T
scale · q
b∈B
b∈B
q
2CR
because k|AbT(D)| ≤ scale·pq
2 (2CR p) = scale·q and
b∈B |Ab (D)| = |A(D)|. Therefore, using µD ≥
(1 + κ0 /2)q > q, the failure fraction for each D ∈ Dint is at most

P

µD
2CR µD
36
12CR
1  36
12CR  δ
+
= 2
+
≤
+
≤ .
2
2
ξ
scale · q ξ
κ0 scale · q
q κ0 κ0 scale
2
κ0 µD
9


Summing over all D ∈ Dint and applying finite pigeonhole averaging over Ω selects a deterministic
ω ∈ Ω failing on at most (δ/2)|Dint | ≤ (δ/2)np interior targets. Finally, every non-interior target
(d, α) ∈
/ Dint either satisfies d > n − ℓ (ℓ heights) or p | d (at most ⌈n/p⌉ ≤ 4 heights), so
([n] × Z/pZ) \ Dint ≤ (ℓ + 4)p = (q 2 + 4)p ≤

δ 2 δ
p ≤ np
2
2

by (18) and p ≤ n. Adding the two bounds yields (19). For the concrete choice δ = 10−20
with q ≥ 1040 and p ≥ 1040 q 2 : at M = 120 (κ = κ0 > 2.46 × 10−4 , CR = 5453, scale = 104 ),
the q-threshold in (18) is < 1.2 × 1029 ≪ 1040 , and at M = 240 (κ = κ0 = 10−5 , CR = 54414,
scale = 105 ), it is < 7.3 × 1031 ≪ 1040 .

4

Self-Contained Proofs of Hyperplane Labeling, Ruzsa CarryFree Folding, and Erdős–Gál Patching

The four-stage hyperplane-cover, carry-free folding, and exceptional-band patching architecture
is due to Anonymous [2]. To make this manuscript completely self-contained, we state every
hypothesis explicitly and give complete, rigorous proofs of all three backend theorems.

4.1

Finite-Field Simultaneous Hyperplane Cover

Proposition 4.1 (Simultaneous Hyperplane Cover over F2h
q ). Let q be a prime, let B, Y, D be
finite sets with D ̸= ∅, and for each d ∈ D let Md ⊆ B × Y be a subset of cardinality |Md | = q + 1
such that:
(a) each Md is a matching: (b, y), (b′ , y) ∈ Md =⇒ b = b′ and (b, y), (b, y ′ ) ∈ Md =⇒ y = y ′ ;
(b) the matchings are pairwise edge-disjoint: p ∈ Md ∩ Md′ =⇒ d = d′ .
Then there exist an integer h ≥ 1, a 2h-dimensional Fq -vector space V , and subspaces Pb ≤ V
(dimFq Pb = h for b ∈ B) and Ry ≤ V (dimFq Ry = h − 1 for y ∈ Y ) such that
Pb + Pb′ = V

(b ̸= b′ ),

[

(Pb + Ry ) = V

(∀d ∈ D).

(21)

(b,y)∈Md

Proof. Set F := Fq and choose an extension degree r := max(2, |B| + q + 3), so that the finite
field E := Fqr satisfies |E| = q r > r ≥ |B| + q + 2. Since r ≥ 2, choose θ ∈ E \ F and define q + 1
pairs ℓ(o) ∈ E × E indexed by o ∈ {∞} ∪ F :
ℓ(∞) := (1, 0),

ℓ(s) := (θ + s, 1)

(s ∈ F ).

Because θ ∈
/ F , the first coordinate w(o) := ℓ(o)1 is nonzero for every o, and the q + 1 slopes
µ(o) := ℓ(o)2 /ℓ(o)1 ∈ E are pairwise distinct (µ(∞) = 0 ̸= (θ + s)−1 , and (θ + s1 )−1 =
(θ + s2 )−1 =⇒ s1 = s2 ). Reserve one slope λres ∈ E \ {µ(o)}. Since |E| − (q + 2) > |B|, for each
∼
d ∈ D choose a bijection ed : Md −
→ {∞} ∪ F and an injective slope map λd : B → E \ {λres }
satisfying λd (b) = µ(ed (b, y)) for every (b, y) ∈ Md (mapping unmatched b’s injectively into
E \ ({λres } ∪ {µ(o)})).
Define the finite-dimensional F -vector spaces U := E × E B , X := U D , W := X × X, and
let V := W ∗ = HomF (W, F ) be the dual space. Then h := dimF X = |D|(|B| + 1)r ≥ 1 and
dimF V = dimF W = 2h.
For each b ∈ B, let Db ≤ W be the h-dimensional graph subspace
Db :=


x, (λd (b) xd )d∈D : x ∈ X ,


where scalar multiplication by λd (b) ∈ E acts componentwise on xd = (u∗ , (ui )i∈B ) ∈ U . If b =
̸ b′ ,
′
then λd (b) ̸= λd (b ) for all d ∈ D, forcing Db ∩ Db′ = {0}.
For each y ∈ Y and d ∈ D, define an F -linear operator Ty,d : U → U and a nonzero vector
vy,d ∈ U as follows:
10


• If there is a (necessarily unique) b ∈ B with (b, y) ∈ Md , let (w, z) := ℓ(ed (b, y)) (so w =
̸ 0
and λd (b)w = z), choose an F -linear functional fy,d : E → F with fy,d (w) = 1, set vy,d :=
(0, w eb ) ∈ U (supported at coordinate b), and define Ty,d (u∗ , (ui )i∈B ) := (ũ∗ , (ũi )i∈B ) by
(

ũ∗ := λd (b) u∗ +

X

(ui − u∗ ),

ũi := λd (i) ui +

i∈B

u∗ − fy,d (u∗ ) w
(λd (b) − λd (i)) u∗

if i = b,
if i ̸= b.

• If y is unmatched in Md , set Ty,d (u) := λres u and vy,d := (1, 0) ∈ U .
Because D ̸= ∅ and vy,d ̸= 0, the map (x, c) 7→ x, (Ty,d (xd ) + c vy,d )d∈D from X × F into W is
injective; let Dy′ ≤ W be its (h + 1)-dimensional image.
Key intersection claim: For every d ∈ D and (b, y) ∈ Md with (w, z) = ℓ(ed (b, y)), we claim


Db ∩ Dy′ ⊆ F · cd (w, z),

(22)

where cd (w, z) ∈ W has block-d entry ((w, (w)i∈B ), (z, (z)i∈B )) and 0 in all blocks d′ ̸= d. Indeed,
let (x, ζ) ∈ Db ∩ Dy′ , so Ty,d′ (xd′ ) + c vy,d′ = λd′ (b) xd′ for all d′ ∈ D and some c ∈ F . At block
d′ = d, write xd = (u∗ , (ui )):
1. Coordinate i = b gives λd (b)ub + u∗ − fy,d (u∗ )w + cw = λd (b)ub , i.e., u∗ − fy,d (u∗ )w + cw = 0.
Applying fy,d (using fy,d (w) = 1) forces c = 0, and hence u∗ = αw where α := fy,d (u∗ ) ∈ F .
2. Each coordinate i ̸= b gives λd (i)ui +(λd (b)−λd (i))u∗ = λd (b)ui , hence (λd (b)−λd (i))(u∗ −ui ) =
0; by injectivity of λd , ui = u∗ = αw.
3. The central coordinate gives λd (b)u∗ + i∈B (ui − u∗ ) = λd (b)u∗ , which collapses (since ui = u∗
for i ̸= b) to ub − u∗ = 0, so ub = u∗ = αw.
P

At every block d′ ̸= d, we already have c = 0:
• If y is unmatched in Md′ , then λres xd′ = λd′ (b)xd′ , so λres ̸= λd′ (b) forces xd′ = 0.
• If (b′ , y) ∈ Md′ , then b′ ̸= b by edge-disjointness (b). Writing xd′ = (u′∗ , (u′i )), coordinate i = b
gives (λd′ (b′ ) − λd′ (b))u′∗ = 0 =⇒ u′∗ = 0; each i =
̸ b then gives (λd′ (i) − λd′ (b))u′i = 0 =⇒
′
′
ui = 0; finally the central coordinate gives ub = 0, so xd′ = 0.
Since λd (b)(αw) = αz, we obtain (x, ζ) = α · cd (w, z), proving (22).
Now define the annihilators Pb := Db⊥ ≤ V (dimF Pb = 2h − h = h) and Ry := (Dy′ )⊥ ≤ V
(dimF Ry = 2h − (h + 1) = h − 1). For b ̸= b′ , Pb + Pb′ = (Db ∩ Db′ )⊥ = {0}⊥ = V . Finally,
fix d ∈ D and any linear functionalϕ ∈ V = W ∗ . Consider the F -linear map Ψ : F 2 → F
given by Ψ(u, v) := ϕ cd (u + θv, v) . Because dimF (F 2 ) = 2 > 1 = dimF (F ), there exists
(u, v) ∈ ker Ψ \ {(0, 0)}. If v = 0, then u ̸= 0 and cd (u, 0) = u · cd (ℓ(∞)), so ϕ(cd (ℓ(∞))) = 0. If
v ̸= 0, set s := uv −1 ∈ F ; then cd (u + θv, v) = v · cd (ℓ(s)), so ϕ(cd (ℓ(s))) = 0. In either case
there is o ∈ {∞} ∪ F with ϕ(cd (ℓ(o))) = 0. Putting (b, y) := e−1
d (o) ∈ Md , by (22) ϕ vanishes on
′
′
⊥
Db ∩ Dy , hence ϕ ∈ (Db ∩ Dy ) = Pb + Ry .
Corollary 4.2 (Application to Labeled Group G = Z/pZ × Z/2Z × F2h
q ). From the deterministic
draw ω ∈ Ω of Proposition 3.1, set Y := Fin k and D := Dgood (nonempty whenever δ < 1/2).
For each D0 ∈ Dgood , there are strictly more than q distinct baseline marks b ∈ B with Zb (ω) ≥ 1;
pick q + 1 such marks b and for each pick one ticket index t ∈ Fin k with ωt ∈ Ab (D0 ), forming
MD0 ⊆ B × Fin k. Then every MD0 is a matching of size q + 1 (injectivity in t holds directly
because the sets Ab (D0 ) in (20) are pairwise disjoint!), and the matchings {MD0 } are pairwise edgedisjoint because (b, t) determines both b and y = posOf(ωt ), which uniquely recover D0 = ±(b − y)
∼ F2h (h ≥ 1) and subspaces Pb , Rt . Setting
since D0 .1 ≥ 1. Applying Proposition 4.1 yields V =
q
G := Z/pZ × Z/2Z × F2h
(with
modular
projection
g
∈
Z/pZ for g = (gp , g2 , gV ) ∈ G) and
p
q
S0 := (b.1, (b.2, 0, v)) : b ∈ B, v ∈ Pb


∪ (posOf(ωt ).1, (posOf(ωt ).2, 1, v)) : t ∈ Fin k, v ∈ Rt ⊆ [n] × G,


11


every (d, g) ∈ [n] × G with (d, gp ) ∈ Dgood is measured by S0 − S0 (even g2 = 0 via Proposition 2.1
S
and Pb1 + Pb2 = V ; odd g2 = 1 via (b,t)∈M(d,g ) (Pb + Rt ) = V ). The exceptional set E0 := {(d, g) :
p

(d, gp ) ∈
/ Dgood } has fraction |E0 |/(n|G|) ≤ δ, and since |Pb | = q h , |Rt | = q h−1 , k = ktot sq, and
|G| = 2pq 2h , the normalized cardinality satisfies
|S0 |
|B| q h + k q h−1
p + (Nbins − iA )m + ktot s
√
√
.
σ0 := p
≤
≤
2np q h
2Nbins m p
n |G|

4.2

(23)

Ruzsa Carry-Synchronized Basis and Iterated (2h + 2)-Step Cyclic Folding

We say a labeled set S ⊆ [n] × G measures (d, g) ∈ [n] × G if there exist x, y ∈ S with y.1 + d = x.1
and x.2 − y.2 = g.
Lemma 4.3 (Carry-Synchronized Cyclic Difference Basis). For every η > 0 and every threshold
√
V0 ∈ N, there exist an integer period v > V0 , a subset P ⊆ [v] with |P | ≤ (1 + η) v, a good residue
set Good ⊆ [v] with v − |Good| ≤ ηv, and a carry map c : [v] × {0, 1} → {0, 1} such that:
(i) for every r ∈ [v] and e ∈ {0, 1}, there exist u1 , u2 ∈ P with u1 − u2 = r + e − v · c(r, e) in Z;
(ii) for every r ∈ Good, c(r, 0) = c(r, 1).
Proof. We construct (v, P, Good, c) in four elementary steps.
Step 1 (Ruzsa cyclic basis on Z/(u(u − 1))Z). For any odd prime u ≥ 3, gcd(u − 1, u) = 1, so
∼
the Chinese Remainder Theorem gives a ring isomorphism φ : Z/(u(u−1))Z −
→ Z/(u−1)Z×Z/uZ.
Let g be a primitive root modulo u (order u − 1). Set Smain√:= {φ−1 (i mod (u − 1), g i mod u) :
0 ≤ i < u − 1}. For any modulus h ≥ 1, putting sh := ⌊ h⌋ + 1 gives the 2sh -element axis
basis {qsh : 0 ≤ q < sh } ∪ {−r : 0 ≤ r < sh } covering all of Z/hZ. Adjoining axis bases
along Z/(u − 1)Z × {0} and {0} × Z/uZ yields a subset SRuzsa ⊆ [b] (b := u(u − 1)) of size
√
|SRuzsa | ≤ u + 4(⌊ u⌋ + 1) covering every residue z = φ−1 (a, t) ∈ Z/bZ: the axes cover a = 0 or
t = 0, and if a ̸= 0 and t ̸= 0 then g a ̸≡ 1 (mod u), so choosing j ∈ [u − 1] with g j ≡ t(g a − 1)−1
(mod u) and i := (j + a) mod (u − 1) gives (i, g i ) − (j, g j ) = (a, t).
Step 2 (Three-translation averaging). Suppose b ≥ 24, and set k0 := ⌊b/4⌋ ≥ 6. For t ∈ {0, 1, 2},
define the cyclic translate Tt := {(x + tk0 ) mod b : x ∈ SRuzsa }. Whenever r < k0 and (x − y) ≡ r
(mod b), if the shifted basepoint y ′ := (y + tk0 ) mod b satisfies y ′ < b − k0 , then y ′ + r < b and
hence x′ − y ′ = r in Z with no wraparound. Crucially, for any fixed y ∈ [b], at most one of the
three shifts t ∈ {0, 1, 2} can land (y + tk0 ) mod b in the top strip [b − k0 , b) (adding k0 or 2k0
wraps [b − k0 , b) strictly into [0, 2k0 ) ⊆ [0, b − k0 ) since 3k0 ≤ b). Thus for every r ∈ [k0 − 1],
picking witnesses (x0 , y0 ) for r and (x1 , y1 ) for r + 1, at most one t is bad for y0 and at most one t
is bad for y1 , leaving at least one t ∈ {0, 1, 2} for which both r and r + 1 are wrap-free differences
in Tt − Tt . By averaging over the three shifts, some T := Tt (|T | = |SRuzsa |) admits a subset
G ⊆ [k0 − 1] of size |G| ≥ (k0 − 1)/3 ≥ b/24 such that every r ∈ G has both r, r + 1 ∈ (T − T ) ∩ Z.
Step 3 (Single-digit carry transition). For any digit d ∈ [b] and incoming carry e ∈ {0, 1}: if
d ∈ G, pick u1 , u2 ∈ T with u1 −u2 = d+e in Z, giving outgoing carry step(d, e) := 0 independently
of e. If d ∈
/ G: when d + e = b, take u1 = u2 ∈ T so u1 − u2 = 0 = d + e − b · 1 (step(d, e) := 1);
when d + e < b, pick u1 , u2 ∈ T with (u1 − u2 ) ≡ d + e (mod b), so in Z either u1 − u2 = d + e
(step(d, e) := 0) or u1 − u2 = d + e − b (step(d, e) := 1).
Step 4 (Base-b word amplification). Choose an integer word length a ≥ 1 such that (23/24)a ≤ η,
and choose δ1 > 0 with (1 + δ1 )a ≤ 1 + η (e.g., δ1 := min(1, η)/(2a) via Bernoulli’s
√ inequality).
2
Now select a prime u ≥ max(100, V0 + 2, ⌈(10/δ1 ) ⌉ + 4), so b = u(u − 1) > V0 , b ≥ u − 1, and
√
√
|T |
u+4 u+4
4 u+5
10
√ ≤
=1+
≤ 1 + √ ≤ 1 + δ1 .
u−1
u−1
u
b
a−1
Set v := ba > V0 and P :=
xk bk : x0 , . . . , xa−1 ∈ T ⊆ [v]. Then |P | ≤ |T |a ≤
k=0P
√
k
(1 + δ1 )a ba/2 ≤ (1 + η) v. For any r = a−1
k=0 dk b ∈ [v] and e ∈ {0, 1}, propagating carries c0 := e,

P

12


ck+1 := step(dk , ck ) and setting c(r, e) := ca yields words x, y ∈ T a whose base-b evaluations
telescope (verified in Lean as prop6_word_carry_telescoping) to
a−1
X

k

xk b −

k=0

a−1
X
k=0

yk b =
k

a−1
X

(dk + ck − b ck+1 ) bk = r + e − v · c(r, e).

k=0

Finally, let Good := {r ∈ [v] : ∃k < a, dk ∈ G}. If dk ∈ G, then ck+1 = step(dk , ck ) = 0
regardless of ck , so the remaining carries ck+1 , . . . , ca are identical for e = 0 and e = 1, giving
c(r, 0) = c(r, 1). The complement [v] \ Good consists of words with every digit in [b] \ G, so
v − |Good| = (b − |G|)a ≤ (23/24)a ba ≤ ηv.
Proposition 4.4 (Single-Step and Iterated (2h + 2)-Step Cyclic Coordinate Folding).
(i) Single cyclic coordinate folding: Let G′ be a finite abelian group, let n ≥ 2 and hcyc ≥ 2,
and let S, Eold ⊆ [n] × (G′ × Z/hcyc Z) be such that S measures every (d, (g, s)) ∈
/ Eold . For
every η > 0, there exist n′ ≥ 2n and S ′ , Enew ⊆ [n′ ] × G′ such that S ′ measures every
(d′ , g) ∈
/ Enew ,
p

|S ′ |
|S|
q
≤
(1
+
η)
,
n′ |G′ |
n|G′ |hcyc

|Enew |
1
|Eold |
+η+ .
≤
′
′
′
n |G |
n|G |hcyc
n

(24)

(ii) Iterated (2h + 2)-step folding: Applying (i) sequentially to all 2h + 2 cyclic factors of
G = Z/pZ × Z/2Z × F2h
q —first the 2h copies of Z/qZ (producing spans n0 = n ≤ n1 with
2h
n1 ≥ 2 n0 ), then Z/2Z (span n2 ≥ 2n1 ), then Z/pZ (span n3 ≥ 2n2 )—with uniform per-step
tolerance η > 0 produces an unlabeled integer set S ′ ⊆ [n3 ] and exceptional set E ′ ⊆ [n3 ]
covering every d ∈ [n3 ] \ E ′ with n3 ≥ 22h+2 n0 and
|S ′ |
√ ≤ (1 + η)2h+2 σ0 ,
n3

|E ′ |
2 − 2−1−2h
2
≤ δ + (2h + 2)η +
< δ + (2h + 2)η + . (25)
n3
n0
n0

Proof. For (i), apply Lemma 4.3 with tolerance η and V0 = 0 to obtain (v, P, Good, c) with v ≥ 1.
Set n′ := nvhcyc ≥ 2n and define the lifted set
S ′ :=


hcyc (vi + u) + tval , g : (i, (g, t)) ∈ S, u ∈ P ⊆ [n′ ] × G′ ,


√
where tval ∈ [hcyc ] is the canonical
lift of t ∈ Z/hcyc Z. Immediately |S ′ | ≤ |S| · |P | ≤ (1 + η) v |S|,
q
p
√
and dividing by n′ |G′ | = v n|G′ |hcyc gives the first inequality in (24).
To verify coverage, write any target (d′ , g) ∈ [n′ ] × G′ uniquely as d′ = hcyc (vj + r) + snat with
j ∈ [n], r ∈ [v], and snat ∈ [hcyc ]. Define Enew := E1 ∪ E2 ∪ E3 , where:
• E1 := {(d′ , g) : j = n − 1} (the terminal band, |E1 | = vhcyc |G′ |);
• E2 := {(d′ , g) : r ∈
/ Good} (|E2 | = n(v − |Good|)hcyc |G′ | ≤ η n′ |G′ |);
• E3 := {(d′ , g) : j < n − 1, r ∈ Good, (j + c(r, 0), (g, snat mod hcyc )) ∈ Eold } (injecting into
Good × Eold via (d′ , g) 7→ (r, (j + c(r, 0), (g, snat mod hcyc ))), so |E3 | ≤ v|Eold |).
Dividing |E1 | + |E2 | + |E3 | by n′ |G′ | = nvhcyc |G′ | immediately yields the second inequality in (24).
Now suppose (d′ , g) ∈
/ Enew . Then j < n − 1, r ∈ Good, and setting cr := c(r, 0) ∈ {0, 1} we have
dold := j + cr < n and (dold , (g, snat mod hcyc )) ∈
/ Eold . Hence S contains marks (i1 , (g1 , t1 )) and
(i2 , (g2 , t2 )) with i1 − i2 = j + cr , g1 − g2 = g, and t1 − t2 = snat mod hcyc . In Z, the canonical lifts
satisfy (t1 )val −(t2 )val = snat −hcyc eb for the borrow bit eb := 1(t1 )val <(t2 )val ∈ {0, 1}. By Lemma 4.3,
since r ∈ Good implies c(r, eb ) = c(r, 0) = cr , there exist u1 , u2 ∈ P with u1 − u2 = r + eb − vcr .
Then the lifted marks in S ′ satisfy (verified in Lean as prop6_ruzsa_folding_diff_identity)
hcyc (vi1 + u1 ) + (t1 )val − hcyc (vi2 + u2 ) + (t2 )val


= hcyc v(j + cr ) + (r + eb − vcr ) + (snat − hcyc eb ) = d′ ,


13


and g1 − g2 = g, proving (i).
For (ii), let n0 = n, n(1) , . . . , n(2h+2) = n3 denote the spans after each of the 2h + 2 cyclic
foldings (with n(2h) = n1 , n(2h+1) = n2 , n(2h+2) = n3 ). Since each step at least doubles the span,
n(j) ≥ 2j n0 for 0 ≤ j ≤ 2h + 2. Multiplying (1 + η) across 2h + 2 steps gives (1 + η)2h+2 σ0 ,
and summing the per-step 1/n(j) span errors over j = 0, 1, . . . , 2h + 1 yields (verified in Lean as
prop6_geometric_span_error_2h_plus_2)
2h+1
X

X
1 2h+1
1
2
2 − 2−1−2h
−j
≤
<
.
2
=
(j)
n0 j=0
n0
n0
n
j=0

4.3

Erdős–Gál Exceptional-Band Patching with Explicit N > L

Proposition 4.5 (Erdős–Gál Exceptional-Band Patching). Let n′ ≥ 2, let S ′ , E ′ ⊆ [n′ ] be such
that every d ∈ [n′ ] \ E ′ is represented in S ′ − S ′ , and let L ∈ N and γ > 0 be arbitrary. Then there
exist an integer N > L (with N + 1 ≥ n′ ) and a complete restricted sparse ruler A ⊆ {0, 1, . . . , N }
such that
s
′
|A|
|S |
|E ′ |
1
√
≤ (1 + γ) √ + 6 2 ′ + ′ .
(26)
′
n
n
N +1
n
Proof. Apply Lemma 4.3 with tolerance γ and lower threshold V0 := max(n′ , L) to obtain a period
√
v > max(n′ , L), a set P ⊆ [v] with |P | ≤ (1 + γ) v, and a carry map c such that every r ∈ [v]
has u1 , u2 ∈ P with u1 − u2 = r − v c(r, 0). Set
N := n′ v − 1,

A0 := {vx + u : x ∈ S ′ , u ∈ P } ⊆ {0, . . . , N }.

Because n′ ≥ 2 and v > L, we immediately have N + 1 = n′ v ≥ 2v > L + 1, so N > L holds
explicitly for every L ∈ N (and N + 1 ≥ n′ ). Define the set of bad bands
B := {t ∈ [n′ ] : t = n′ − 1 or t ∈ E ′ or t + 1 ∈ E ′ },
J := |B|.
√
Clearly 1 ≤ J ≤ min(n′ , 2|E ′ | + 1). Set s0 := ⌊ Jv⌋ + 1; since J ≤ n′ < v, we have J ≤ s0 ≤ v
and Jv < s20 . Define a single common left block and spaced right endpoints for each bad band:
Block := [s0 ],

Endpoints := min N, tv + (j + 1)s0 − 1 : t ∈ B, 0 ≤ j ≤ ⌊v/s0 ⌋ ,


and set A := A0 ∪ Block ∪ Endpoints ⊆ {0, . . . , N }.
Completeness: Let 1 ≤ d ≤ N and write d = tv + r with t ∈ [n′ ] and r ∈ [v].
• If t ∈ B, let j := ⌊r/s0 ⌋ ≤ ⌊v/s0 ⌋ and e := min(N, tv + (j + 1)s0 − 1) ∈ Endpoints ⊆ A.
Then d ≤ e (since d ≤ N and r < (j + 1)s0 ) and e − d ≤ (j + 1)s0 − 1 − r ≤ s0 − 1, so
e − d ∈ Block ⊆ A and d = e − (e − d) ∈ A − A.
• If t ∈
/ B, then t < n′ − 1, t ∈
/ E ′ , and t + 1 ∈
/ E ′ . Choose u1 , u2 ∈ P with u1 − u2 = r − v c(r, 0),
and set treq := t + c(r, 0) ∈ {t, t + 1} ⊆ [n′ ] \ E ′ . Pick x1 , x2 ∈ S ′ with x1 − x2 = treq . Then
(vx1 + u1 ) − (vx2 + u2 ) = v(t + c(r, 0)) + (r − vc(r, 0)) = d, so d ∈ A0 − A0 ⊆ A − A.
Cardinality: Because J⌊v/s0 ⌋s0 ≤ Jv < s20 , we have J⌊v/s0 ⌋ < s0 , and since J ≤ s0 ,
q
√
|Block| + |Endpoints| ≤ s0 + J(⌊v/s0 ⌋ + 1) ≤ s0 + s0 + s0 = 3s0 ≤ 6 Jv ≤ 6 (2|E ′ | + 1)v,

√
√
√
using
s
=
⌊
Jv⌋
+
1
≤
2
Jv
Jv ≥ 1). Dividing |A| ≤ |S ′ ||P | + 3s0 ≤ (1 + γ)|S ′ | v +
0
√ (as
√
p
√
6 (2|E ′ | + 1)v by N + 1 = n′ v yields (26).

14


5

Parametric Asymptotic Limit Theorem and Concrete FiniteTolerance Closures

We now assemble Sections 2–4 into a general parametric theorem that rigorously proves both
the exact rational asymptotic limits (Theorem 1.2(ii)) and the concrete fixed-margin inequalities
25|A|2 ≤ 73N and 5000|A|2 ≤ 14591N (Theorem 1.2(i)).
Theorem 5.1 (General Parametric Asymptotic Limit Theorem). Given an integer LP certificate
(M, Nbins , iA , scale, c0 , w, Λmin ) on (R, a) = (7/2, 5/4) satisfying Λmin > M · scale, define
σLP :=

M · scale + (Nbins − iA ) · scale + ktot
√
,
2Nbins M · scale

2
c2LP := σLP
=

M · scale + (Nbins − iA ) · scale + ktot
2Nbins M · scale2

2

.

Then for every ε > 0 and every L ∈ N, there exist N > L and a complete restricted sparse ruler
A ⊆ {0, . . . , N } satisfying |A|2 /N ≤ c2LP + ε. Consequently,
F (N )2
≤ c2LP .
N →∞
N

c2 = lim

Proof. Fix arbitrary ε > 0 and L ∈ N. Choose τ ∈ (0, 1) small enough that (σLP + τ )2 · (1 + τ ) ≤
c2LP + ε. We select tolerances (δ, γ, p, q, η) sequentially:
√
1. Choose δ ∈ (0, 1/4) and γ ∈ (0, 1) such that 6 6δ ≤ τ /4 and γ(σLP + τ /2) ≤ τ /4.
2. Choose primes q, p satisfying (18) and additionally
p√
≥ max 4/δ, 2/τ, 4M · scale (σLP + 1)/τ .

τ
Since M m ≤ p + M · scale ≤ 1 + 4(σLP
using
1 + x ≤ 1 + x (x ≥ 0) and substituting
p,
+1)
p ≤ M m and s = m/scale into (23) gives


M m + (Nbins − iA )m + (ktot /scale)m
√
σ0 ≤
= σLP
2Nbins m p

s

s

Mm
τ
τ
≤ σLP 1 +
< σLP + .
p
4(σLP + 1)
4

Moreover n0 = Nbins m ≥ p ≥ 4/δ, so 2/n0 ≤ δ/2, and σ0 < σLP + 1.
3. Proposition 3.1 and Corollary 4.2 produce (S0 , E0 ) on [n0 ] × G with dimension parameter

τ
δ
h ≥ 1 (which depends on q, p, ω, not on η!). Now set η := min 2(2h+2)
, 8(2h+2)(σ
. By
LP +1)
m
Bernoulli’s inequality (1 + x) ≤ 1 + 2mx for 2mx ≤ 1 (verified as prop6_bernoulli_nat),
(1 + η)2h+2 ≤ 1 + 2(2h + 2)η, so Proposition 4.4(ii) produces (S ′ , E ′ ) on [n3 ] (n3 ≥ n0 ≥ 4/δ)
with
|S ′ |
τ
τ
|E ′ |
δ δ
≤ δ + + = 2δ.
√ ≤ σ0 + ≤ σLP + ,
n3
4
2
n3
2 2
4. Applying Proposition 4.5 with cutoff L and tolerance γ yields N > L (with N = n3 v − 1 ≥
2/τ − 1 > 1/τ , so (N + 1)/N < 1 + τ ) and a complete restricted sparse ruler A ⊆ {0, . . . , N }
with
s


√
|A|
τ
1
τ
τ
√
≤ (1 + γ) σLP +
+ 6 4δ +
≤ σLP + + + 6 6δ ≤ σLP + τ.
2
n3
2 4
N +1

Squaring gives |A|2 /N ≤ (σLP + τ )2 · NN+1 ≤ (σLP + τ )2 (1 + τ ) ≤ c2LP + ε. Since L and ε > 0 were
arbitrary, limN →∞ F (N )2 /N ≤ c2LP .

15


Concrete Finite-Tolerance Instantiations (Proof of Theorem 1.2(i)). For both M = 120
and M = 240, fix δ = 10−20 , q ≥ 1040 , p ≥ 1040 q 2 (so n0 ≥ p ≥ 10120 and n3 ≥ 1030 ),
20
2h+2 ≤ 1 + 2 · 10−20 and δ ′ = |E ′ |/n ≤ 10−18 , hence
and
3
q η = 1/(10 (2h + 10)) (so (1 + η)
−9
6 2δ ′ + n−1
3 ≤ 12 · 10 ):

2
• At M = 120: Since c2LP (120) = 3269916340681/1120000000000 ≈ 2.91956816
√ < 1.70875 =
−6
2.9198265625, we get σ0 ≤ 1.70875, σ3 ≤ 1.70876, and with γ = 10 , |A|/ N + 1 ≤ 1.70877.
Because 25 · 1.708772 = 72.9973728225 ≤ 73 − 10−3 and N ≥ 1029 , 25|A|2 ≤ 73N (verified in
Lean as m120_fixed_margin_73_25).

• At M = 240: Since c2LP (240) = 2941539682537369/1008000000000000 ≈ 2.9181941295 <
1.70827252√= 2.9181949343, we get σ0 ≤ 1.7082725, σ3 ≤ 1.7082726, and with γ =
10−7 , |A|/ N + 1 ≤ (1 + 10−7 ) · 1.7082726 + 12 · 10−9 < 1.7082735. Because 5000 ·
1.70827352 = 14590.99175401125 and N ≥ 1029 , 5000|A|2 ≤ 14591N (verified in Lean as
m240_fixed_margin_14591_5000).

6

Formal Verification Architecture, Trust Boundary, and Attribution

Version 2 ships a self-contained dual verification stack inside the archival bundle, alongside the
public Lean 4 + Mathlib repository released with Version 1:
(1) Bundled Standalone Zero-Import Lean 4.36.0 Formalization (l e a n / S p a r s
e R u l e r s 1 7 0 . l e a n): 1,052 lines, zero external imports, compiles directly via
lean -DwarningAsError=true with exit code 0, 0 sorry, 0 admit, 0 native_decide
(0Lean.ofReduceBool), and 0 warnings. Verbatim #print axioms output for all 56 audited
theorems is recorded in data/lean_axioms_audit.txt: 11 theorems depend on zero axioms,
34 theorems depend only on [propext, Quot.sound] (zero Classical.choice, including
abstract_lp_weak_duality, prop3_baseline_coverage_threshold, prop4_convex_com
bination_closure, prop5_collision_indicator_ineq, prop6_geometric_span_error_2
h_plus_2, prop6_word_carry_telescoping, prop6_ruzsa_folding_diff_identity, and
prop6_bernoulli_nat), and 11 theorems use the three standard Lean axioms [propext,
Classical.choice, Quot.sound] (emitted by omega on linear inequalities and negated
conjunctions, including prop4_overlap_bound_4_general). Using radix-2 binary tries and
O(1) prefix sums proven equivalent to the full finite sums, the Lean kernel verifies all 840
primal + 421 dual inequalities for M = 120 and all 1,680 primal + 841 dual inequalities for
M = 240 without native_decide.
(2) Bundled Zero-Float Exact-Z/Q Python Suite (src/verify_erdos170_exact.py, test
s/test_erdos170_exact.py): Pure Python standard library (int and fractions.Fraction
only), self-audited via Python’s ast module with AST_AUDIT = (0, 0, 0) (zero float literals,
zero float() calls, zero / operators), cross-checking every primal and dual constraint by both
O(1) prefix sums and O(N 2 ) direct summation, plus adversarial forgery tests (6/6 passing
under pytest -v -W error, deterministic JSON report in data/verification_report.j
son, SHA-256 f6666c56...87e58859).
(3) Companion End-to-End Lean 4.31.0 + Mathlib Repository (v1.0.0): The public
MIT-licensed repository https://github.com/lluiseriksson/erdos-170-sparse-rulers
(9 modules, CI run #46303601254, 0 sorry, 0 native_decide, standard axioms [propext,
Classical.choice, Quot.sound] only) mechanizes the full end-to-end Mathlib proof of
SparseRulers.restricted_rulers_73_25 including GaloisField linear algebra (Hyperpla
neCover.lean), Ruzsa’s cyclic basis (CarryFolding.lean), coordinate folding and patching
(Patching.lean), and Real.sqrt gluing (Main.lean).

16


Remark 6.1 (Lean-vs-Prose Trust Boundary and Kernel WHNF Note). We draw a crisp boundary
between the two Lean artifacts: the bundled zero-import lean/SparseRulers170.lean mechanizes
all M = 120 and M = 240 primal/dual LP certificates, the abstract weak-duality theorem, the strict
c2LP (240) > 2.918 barrier, and the discrete algebraic and combinatorial cores of Propositions 2.1–4.5
and Theorem 5.1; the Galois-field linear algebra of Proposition 4.1, finite-sum concentration of
Proposition 3.1, and real-square-root gluing (Real.sqrt) of 25|A|2 ≤ 73N are proved completely
in prose in Sections 3–5 and formally verified end-to-end in the companion Lean 4.31.0 + Mathlib
repository (v1.0.0), while the M = 240 concrete gluing (5000|A|2 ≤ 14591N ) and general
ε → 0+ limit (Theorem 5.1) combine the Lean-verified LP certificates and algebraic closures with
the self-contained prose proofs of Sections 3–5. On the engineering side, during the Lean 4.31
Mathlib formalization, defining s(p) := ⌊p/(M · scale)⌋ + 1 caused Nat.add (which recurses on
its second argument) to reduce to Nat.succ in WHNF, triggering unary expansion of n(p) =
4,200,000 s(p); rewriting it as 1+p/(M*scale) kept Nat.add blocked on p and reduced compilation
of ParabolaSampling.lean from a 45-minute timeout to 8.3 s.
Attribution, Scope, and AI Disclosure. The four-stage hyperplane-cover + parabolicbaseline + carry-free folding architecture is due to Anonymous [2]. Our contributions are
optimizing the geometry along R − 2a = 1 to (R, a) = (7/2, 5/4), constructing and formally
certifying both M = 120 and M = 240 exact integer primal–dual LP certificates and weak-duality
barriers, supplying complete self-contained proofs of all four stages and the parametric asymptotic
limit, and releasing both the bundled standalone zero-import Lean 4.36.0 + zero-float Python
stack and the companion public Lean 4 + Mathlib repository. Subsequent sharper bounds on
Erdős Problem #170 are cited in Table 1. This manuscript and its verification artifacts were
developed by Lluis Eriksson with assistance from Google Antigravity for LP search, Lean 4 proof
engineering, and verification automation. The manuscript is released under CC-BY-4.0, metadata
under CC0-1.0, and bundled code/data under the MIT License.

References
[1] Anonymous. A lean-checked squared upper bound of 2.918 for erdős problem 170.
AIRR.SCIENCE ARR-2026-0V3HJAAMJS8J5AQW, November 2026.
[2] Anonymous. A strict upper bound for restricted sparse rulers. AIRR.SCIENCE ARR-20260M01J8552W9GAR5R, November 2026.
[3] Anonymous. A transfer theorem and an effective series for the restricted sparse-ruler constant.
AIRR.SCIENCE ARR-2026-3Y19VD63TP8SHBP5, December 2026.
[4] A. Bernshteyn and M. Tait. Improved lower bound for difference bases. J. Number Theory,
205:50–58, 2019.
[5] T. F. Bloom. Erdős problem #170 (the sparse ruler problem). https://www.erdosproblem
s.com/170, 2026. Accessed December 2026.
[6] P. Erdős and I. S. Gál. On the representation of 1, 2, . . . , n by differences. Indag. Math.,
10:379–382, 1948.
[7] L. Eriksson. Continuous autocorrelation reduction for erdős problem #170: Formally verified sparse rulers with 16|a|2 ≤ 39n. AIRR.SCIENCE ARR-2026-10K61V251K9NX9NG,
November 2026.
[8] M. J. E. Golay. Notes on the representation of 1, 2, . . . , n by differences. J. London Math.
Soc. (2), 4:729–734, 1972.

17


[9] J. Leech. On the representation of 1, 2, . . . , n by differences. J. London Math. Soc., 31:160–169,
1956.
[10] L. Rédei and A. Rényi. On the representation of the numbers 1, 2, . . . , n by means of
differences. Mat. Sb. (N.S.), 24(66):385–389, 1949.
[11] B. Wichmann. A note on restricted difference bases. J. London Math. Soc., 38:465–466, 1963.

18


A

Complete Self-Contained M = 120 (420-Bin) Integer LP Weight
Table

Table 3 prints all 420 integer weights w0 , . . . , w419 of the M = 120 primal LP certificate (Nbins =
P
420, iA = 150, scale = 10,000, c0 = 5,451, 419
j=0 wj = 870,753, ktot = 1,524,873, wmax =
w419 = 4,552, mine,i LHS(e, i) = 1,200,296 at (1, 403)). Every entry is mirrored verbatim in
data/lp_weights_m120.json (SHA-256 45f63c3b...5fa7d006, which also stores all 840 dual
multipliers y0 , y1 ) and in lean/SparseRulers170.lean.
j0

+0

+1

+2

+3

+4

+5

+6

+7

+8

+9

+10

+11

+12

+13

+14

+15

+16

+17

+18

+19

0
20
40
60
80
100
120
140
160
180
200
220
240
260
280
300
320
340
360
380
400

1997
2216
2406
2554
2644
2724
2870
3071
0
0
0
0
265
969
1591
2083
2546
2992
3425
3837
4220

2008
2226
2415
2560
2647
2729
2879
3082
0
0
0
0
299
1006
1617
2107
2569
3014
3446
3857
4238

2020
2236
2423
2565
2649
2735
2889
3093
0
0
0
0
332
1043
1642
2131
2592
3036
3467
3876
4256

2031
2247
2432
2571
2652
2741
2898
3104
0
0
0
0
367
1080
1667
2154
2614
3058
3488
3896
4274

2042
2257
2440
2577
2655
2747
2907
3116
0
0
0
0
401
1117
1692
2178
2637
3080
3509
3916
4293

2054
2267
2448
2582
2658
2753
2917
3127
0
0
0
0
435
1155
1717
2201
2659
3101
3530
3935
4310

2065
2277
2456
2587
2662
2760
2927
3138
0
0
0
0
470
1192
1742
2225
2681
3123
3551
3955
4328

2076
2287
2464
2592
2665
2767
2936
3150
0
0
0
0
504
1230
1767
2248
2704
3145
3572
3974
4346

2087
2296
2471
2597
2669
2773
2946
3161
0
0
0
0
539
1268
1792
2271
2726
3167
3592
3994
4364

2098
2306
2479
2602
2673
2780
2956
3173
0
0
0
0
574
1306
1817
2295
2748
3188
3613
4013
4381

2109
2316
2486
2606
2676
2788
2966
0
0
0
0
0
609
1332
1841
2318
2771
3210
3634
4032
4399

2120
2325
2494
2611
2680
2795
2976
0
0
0
0
0
645
1358
1866
2341
2793
3232
3654
4051
4416

2131
2335
2501
2615
2685
2803
2986
0
0
0
0
0
680
1385
1890
2364
2815
3253
3675
4070
4433

2142
2344
2508
2619
2689
2810
2997
0
0
0
0
33
716
1411
1915
2387
2837
3275
3695
4089
4451

2153
2353
2515
2623
2693
2818
3007
0
0
0
0
66
752
1437
1939
2410
2859
3296
3716
4108
4468

2163
2362
2522
2627
2698
2827
3017
0
0
0
0
98
787
1463
1963
2433
2882
3318
3736
4127
4485

2174
2371
2528
2630
2703
2835
3028
0
0
0
0
131
824
1489
1987
2456
2904
3339
3756
4146
4502

2185
2380
2535
2634
2708
2843
3039
0
0
0
0
164
860
1514
2011
2478
2926
3361
3777
4164
4519

2195
2389
2541
2637
2713
2852
3049
0
0
0
0
198
896
1540
2035
2501
2948
3382
3797
4183
4535

2206
2398
2548
2641
2718
2861
3060
0
0
0
0
231
933
1566
2059
2524
2970
3403
3817
4202
4552

Table 3: All 420 exact integer primal LP weights wj0 +r for M = 120 (scale = 10,000, c0 = 5,451,
P
wj = 870,753). Notice the contiguous 83-bin zero-support gap w150 = · · · = w232 = 0.

B

Certified M = 240 (840-Bin) Primal–Dual Certificate Summary
(240)

(240)

The complete 840-bin primal weight vector w0 , . . . , w839 and 1,680-entry dual multi(240) (240)
plier vector (y0 , y1 ) are embedded in full in data/lp_weights_m240.json (SHA-256
ea1570e7...b48a8c27) and compiled directly inside lean/SparseRulers170.lean (SHA-256
c4312f5e...6e374a9c). Key structural checkpoints of w(240) (scale = 100,000, c0 = 54,412,
P
wj = 17,413,046, ktot = 30,471,926, wmax = w839 = 45,589, min LHS = 24,000,240 at (1, 839)):
• Lower band (0 ≤ j ≤ 299): strictly increasing from w0 = 20,019 through w100 = 24,946,
w200 = 27,262, to w299 = 31,684.
• Exact zero-support gap (300 ≤ j ≤ 465): wj = 0 identically across all 166 bins (x ∈
[5/4, 233/120)), verified in Lean as m240_zero_gap.
• Upper band (466 ≤ j ≤ 839): strictly increasing from w466 = 163 through w500 = 5,914,
w600 = 20,703, w700 = 32,006, to w839 = 45,589.
(240)

(240)

(240)

• Dual certificate: Qdual = 999,818, Σy
= 1,269,306, (A⊤ y)0 = 239,954,160 ≤ 240 Qdual ,
⊤
and max0≤j<840 (A y)1+j = 999,818, proving c2LP (240) ≥ 81675122930041/27989808927472 =
2.918030742606 · · · > 1459/500 = 2.918.

19

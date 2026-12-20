# Breaking the 81/224 Barrier in Levine's Two-Player Hat Game via Level-1 Fourier-Hadamard Duality and Algebraic Sum-of-Squares Certification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-14RVC7FTJB8R1BVT/](https://airr.science/papers/ARR-2026-14RVC7FTJB8R1BVT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-14RVC7FTJB8R1BVT/ARR-2026-14RVC7FTJB8R1BVT-v2.pdf](https://airr.science/papers/ARR-2026-14RVC7FTJB8R1BVT/ARR-2026-14RVC7FTJB8R1BVT-v2.pdf)
- **AIRR Identifier:** `ARR-2026-14RVC7FTJB8R1BVT` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Discrete Analysis, Optimization
- **Keywords:** Levine hat game, Constant C99, Fourier analysis on the Boolean cube, level-1 Fourier weight, sum-of-squares certification, semidefinite programming duality, Hadamard matrices, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202614rvc7ftjb8r1bvt.v2](https://n2t.net/ark:/77985/a1arr202614rvc7ftjb8r1bvt.v2)

## How to Cite

> Lluis Eriksson (2026). Breaking the 81/224 Barrier in Levine's Two-Player Hat Game via Level-1 Fourier-Hadamard Duality and Algebraic Sum-of-Squares Certification. AIRR.SCIENCE, ARR-2026-14RVC7FTJB8R1BVT (v2). https://airr.science/papers/ARR-2026-14RVC7FTJB8R1BVT/

```bibtex
@article{arr_2026_14rvc7ftjb8r1bvt,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 81/224 Barrier in Levine's Two-Player Hat Game via Level-1 Fourier-Hadamard Duality and Algebraic Sum-of-Squares Certification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-14RVC7FTJB8R1BVT (v2)},
  url     = {https://airr.science/papers/ARR-2026-14RVC7FTJB8R1BVT/},
}
```

## Abstract

In Levine's two-player hat game, two non-communicating players each observe the other's stack of independent fair black/white hats and name a position in their own stack, winning if both named hats are black. We unconditionally break the 9-year world record C_99 <= 81/224 = 0.36160714... (Buhler et al., 2021) without finite-matrix partition enumeration, establishing C_99 <= 18,079/50,000 = 0.361580 < 81/224 (an unconditional improvement of > 2.714e-5). Our proof combines: (1) exact minimax level-1 Fourier-Hadamard duality in the m -> infinity limit; (2) an infinite-to-finite tail-collapse Gram SDP on a compact 7D ordered simplex via exact conditional second-moment identities on balanced sign vectors (m >= 56) and the explicit Diaconis-Freedman bound TV <= 2s/m; (3) a 100% pure-algebraic level-1 Fourier bound W_1(f) <= W_PL(p) (668 exact rational degree-8/12 SOS stop-loss polynomials over the 11-monomial Rademacher moment polytope and its 4D Hankel-Markov ratio chain, paired with an all-positive degree-16 identity for W_1(f) <= (16/3) p^(3/2)); and (4) an AST-audited zero-float exact-Q verification over 13,860 splits / 13,861 certified leaves (2.6 min on 1 core), with both full certificates embedded directly in src/certificates/, a closed-form S_6-symmetric proof at unif(6) (1,385,063/3,840,000 < 81/224) in Appendix A, and 23/23 Lean 4.36.0 theorems (Init-only, 0 sorry, 0 Classical.choice).

## Full Text

AIRR.SCIENCE · ARR-2026-14RVC7FTJB8R1BVT v2 [Mathematics] 10 Dec 2026

Breaking the 81/224 Barrier in Levine’s Two-Player
Hat Game via Level-1 Fourier–Hadamard Duality and
Algebraic Sum-of-Squares Certification
Lluı́s Eriksson
December 2026

Abstract
In Levine’s two-player hat game, two non-communicating players each observe the other’s
stack of independent fair black/white hats and name a position in their own stack, winning
if both named hats are black. The optimal success probability C99 = V2 is conjectured
to equal 7/20 = 0.35. For nearly a decade, the best unconditional upper bound has been
C99 ≤ 81/224 ≈ 0.36160714 (Buhler–Freiling–Graham–Kariv–Roche–Tiefenbruck–Van Alten–
Yeroshkin, 2021), obtained by exhaustively enumerating all B14 = 190,899,322 set partitions
of the 8 × 14 normalized Hadamard matrix H8 , while the sharpest purely analytic bound
stood at C99 ≤ 0.37193 (Heilman–Tamuz, 2025).
We break the 81/224 barrier unconditionally without finite-matrix partition enumeration,
establishing
C99 ≤

18,079
81
= 0.361580 <
= 0.361607142857 . . .
50,000
224

(an unconditional reduction of > 2.71 × 10−5 below 81/224). Our proof combines four
self-contained ingredients:
1. Exact Minimax Fourier–Hadamard Duality: Applying the Matrix Hint Theorem to
the Sm -symmetric matrix Mm of all balanced weight-m/2 binary columns (m → ∞) yields
a dimension-free level-1 Fourier functional L(f1 , . . . , fm ) whose finite-cube numerical
maxima over {±1}k (k = 3, 4, 5, 6) approach 7/20 strictly from below (1433/4096 =
0.349854 at k = 6). For motivation, heuristic local optimization of Φ(Hm , P ) on concrete
Hadamard matrices H12 , . . . , H32 yields local maxima (lower bounds on Φ∗ (Hm )) down
to 261/736 ≈ 0.354620 (H24 ), 17/48 ≈ 0.354167 (H28 ), and 0.353075 (H32 ).
2. Infinite-to-Finite Tail-Collapse Gram SDP: Grouping all parts beyond the top s = 7
probabilities into a single tail variance budget collapses ∆∞ onto a compact 7-dimensional
ordered simplex via exact conditional second-moment identities on balanced sign vectors
Σm (showing off-diagonal tail covariances are nonpositive for every m ≥ s2 + s = 56,
paired with the explicit Diaconis–Freedman total-variation bound dTV ≤ 2s/m).
3. 100% Pure-Algebraic Level-1 Fourier Bound: Without Gaussian smoothing,
Berry–Esseen/Lindeberg estimates, or external inequalities, we prove a continuous
piecewise-linear rational upper bound W1 (f ) ≤ WPL (p) for all k ≥ 0 and all f : {±1}k →
{0, 1}, combining an all-positive degree-16 polynomial identity for the universal tail law
3/2
W1 (f ) ≤ 16
with 668 exact rational degree-8/12 sum-of-squares stop-loss polynomials
3 p
over the exact 11-monomial Rademacher moment polytope and its 4D Hankel–Markov
Cauchy–Schwarz ratio chain.
√
4. Zero-Float Exact-Q Certification and Lean 4.36.0 Formalization: Using a 2free AM–GM rescaling, exact integer-basis LDL⊤ PSD verification, exact knot-checked
linear secants, and exact LP weak duality over an explicit rational binary split tree
covering ∆∞ , the entire numerical proof is verified by an AST-audited zero-float Python
checker (with all certificates archived both in the publication deposit and the public MIT
repository, and a closed-form S6 -symmetric proof at unif(6) included in Appendix A).

1


All 23 structural theorems are formally verified in Lean 4.36.0 (Init-only, 0 sorry, 0
Classical.choice, -DwarningAsError=true).

1

Introduction and Main Results

In Levine’s two-player hat game [7, 3], two players each wear a stack of h hats, independently
black (1) or white (0) with probability 1/2. Each player observes the other’s stack, cannot
see their own, and without communication names a position in their own stack. Writing
X, Z ∈ {0, 1}h for the two stacks and f, g : {0, 1}h → {1, . . . , h} for the strategies, the optimal
winning probability (cataloged as Constant C99 in teorth/optimizationproblems and denoted
V2 in [3]) is

C99 := sup max P Xf (Z) = 1 and Zg(X) = 1 .
h≥1

f,g

Explicit block-of-three strategies achieve 7/20 = 0.35 [6, 3], and it is conjectured that C99 =
7/20 [3, Conjecture 2]. Proving sharp upper bounds on C99 has resisted both combinatorial and
analytic attacks:
 Finite Matrix Hint Enumeration: Buhler, Freiling, Graham, Kariv, Roche, Tiefenbruck,
Van Alten, and Yeroshkin [3] introduced the Matrix Hint Theorem: for any m × n binary
matrix M with balanced columns, C99 ≤ Φ∗ (M ) := maxP Φ(M, P ) over all column partitions
P of M . Evaluating the 8 × 14 normalized Hadamard matrix H8 required exhaustively
enumerating all B14 = 190,899,322 partitions, establishing the standing 9-year world record
C99 ≤ 81/224 = 0.36160714 . . .. Direct enumeration of the next Hadamard size H12 (12 × 22)
faces B22 ≈ 4.51 × 1015 partitions; moreover, since fixing the all-ones column reduces
the automorphism group of normalized H12 to M11 × Z2 of order 15,840 (rather than
|M12 × Z2 | = 190,080), full symmetry reduction still leaves ≈ 8.5 × 1010 orbits.
 Analytic Bounds: Heilman and Tamuz [5] gave the first computer-free analytic bound
below 3/8 = 0.375, proving C99 ≤ 0.37193 via Chang’s lemma and Fourier analysis on the
cube. Recent preprints [2, 8] constructed new strategies of value 7/20 and improved the
three-player value V3 from 89/256 to 27/80, leaving C99 = V2 ≤ 81/224 untouched.

In this paper, we bypass finite-matrix partition enumeration entirely by passing to the
m → ∞ limit of complete balanced complementary matrices Mm , extracting an exact level-1
Fourier minimax functional, collapsing the infinite simplex onto a 7-dimensional concave Gram
spectrahedron, and certifying the resulting global upper bound in 100% exact rational arithmetic.
Theorem 1.1 (Main Unconditional World Record). The optimal winning probability C99 = V2
in Levine’s two-player hat game satisfies
C99 ≤

18,079
81
= 0.361580 <
= 0.361607142857 . . .
50,000
224

(Specifically, our global rational binary split tree certifies an exact rational upper bound U ∗ ≈
0.3615799977 < 18,079/50,000 < 81/224—recorded verbatim in EXACT_ Q_ COMPLETE. json and
formally compared against 18,079/50,000 and 81/224 in Lean 4.36.0—reducing the upper bound
by > 2.714×10−5 below 81/224; pointwise, the worst-case profile under WPL achieves ≈ 0.361536,
a margin of 7.1 × 10−5 below 81/224.)
Theorem 1.2 (Exact Minimax
Level-1 Fourier–Hadamard Duality).
Let m ≥ 2 be even and

Pm
m
m
let Σm = {σ ∈ {±1} : r=1 σr = 0}. Let Mm be the m × m/2 binary matrix whose columns
are all balanced vectors 1+σ
2 for σ ∈ Σm . Then for every column partition P = (B1 , . . . , Bk )

2


ofPMm , there exists a partition of the Boolean cube into indicators f1 , . . . , fm : {±1}k → {0, 1}
b
( m
r=1 fr ≡ 1) with level-1 Fourier matrix αt,r := fr ({t}) such that


1 1
Φ(Mm , P ) ≤ + Eσ∼Unif(Σm ) max ⟨σ, αt ⟩ − min ⟨σ, αt ⟩ =: Lm (f1 , . . . , fm ).
(1)
1≤t≤k
1≤t≤k
4 8
Consequently, C99 ≤ lim inf m→∞ supk≥1 supPm
Lm (f1 , . . . , fm ).
r=1 fr ≡1
Numerical optimization of L∞ (f1 , . . . , fm ) over Boolean partitions on {±1}k for k = 3, 4, 5, 6
achieves 11/32 = 0.343750, 89/256 = 0.347656, 179/512 = 0.349609, and 1433/4096 = 0.349854,
providing finite-cube evidence motivating Open Problem 7.1 that Theorem 1.2 preserves exact
sharpness (sup L∞ = 7/20 = 0.35). For additional motivation, heuristic local optimization of
Φ(Hm , P ) on concrete Hadamard matrices H12 , . . . , H32 via Lemma 2.1 produces local maxima
(lower bounds on Φ∗ (Hm ), rather than certified upper bounds on C99 ) listed in Table 1.
Table 1: Left: heuristic local maxima of Φ(Hm , P ) for concrete Hadamard designs (lower bounds
on Φ∗ (Hm ), not certified upper bounds on C99 , except for the exhaustive H8 benchmark of [3]).
Right: numerical maxima of L∞ on {±1}k (k = 3, . . . , 6) motivating Open Problem 7.1.
Design Hm
H8 (Exact [3])
Paley H12
Paley H20
Affine H16
Paley H24
Paley-II H28
Affine H32

Columns n

Heuristic opt.

Decimal

Cube k

14
22
38
30
46
54
62

81/224
127/352
219/608
57/160
261/736
17/48
0.353075

0.361607
0.360795
0.360197
0.356250
0.354620
0.354167
0.353075

k=3
k=4
k=5
k=6

max L∞

Decimal

11/32
0.343750
89/256
0.347656
179/512
0.349609
1433/4096 0.349854
↓
Conj.
7/20
0.350000
(Finite-k evidence)

To make our proof 100% self-contained and free of external transcendental or Gaussian
estimates (such as Chang’sP
lemma or [9]), we prove a completely algebraic bound on the level-1
Fourier weight W1 (f ) := kt=1 fb({t})2 of any Boolean function f : {±1}k → {0, 1} of mean
p = E[f ].
Theorem 1.3 (Pure-Algebraic Level-1 Fourier Weight Theorem). For every k ≥ 0 and every
Boolean function f : {±1}k → {0, 1} with mean p = E[f ] ∈ [0, 1]:
3/2 (and by symmetry f 7→ 1 − f , W (f ) ≤
1. Universal 3/2-Power Law: W1 (f ) ≤ 16
1
3 p
16
16 √
3/2
(1
−
p)
).
In
particular,
W
(f
)/p
≤
p
≤
1/24
for
all
p
∈
(0,
1/16384].
1
3
3

2. Certified Pure-SOS Piecewise-Linear Envelope: There is an explicit symmetric
6
6
rational table (Wi )512
i=0 (W512−i = Wi , W0 = 0, W1 = 82/10 , W2 = 160/10 , W256 = 1/4),
certified by 668 rational degree-8 and degree-12 sum-of-squares stop-loss polynomials, whose
continuous piecewise-linear interpolation WPL : [0, 1] → [0, 1/4] satisfies
W1 (f ) ≤ WPL (p)

∀ k ≥ 0, ∀ f : {±1}k → {0, 1},

with WPL (1/3) = 0.168624 < 19 log2 3, WPL (1/4) = 0.125303, WPL (1/5) = 0.091661,
WPL (1/6) = 107,063/1,500,000 ≈ 0.071375, WPL (1/8) = 0.048748, and
WPL (q)
415,488
31,125,241
≤
<
≈ 0.398403.
q
1,046,875
78,125,000
0<q≤67/512
sup

3


2

Exact Minimax Fourier–Hadamard Duality (Link 1)

Let M ∈ {0, 1}m×n be a binary matrix whose columns come in complementary pairs: for every
column j there is a partner column j̄ with Mr,j̄ = 1 − Mr,j for all r ∈ [m], and every column
has weight m/2 (m even). Given a column partition P = (B1 , . . . , Bk ) of [n] into k nonempty
blocks, let U ⊆ [n] be the random subset obtained by including each block Bt independently
with probability 1/2. Following [3, Section 3.1], define the Matrix Hint value
Φ(M, P ) :=

1
EU max |{j ∈ U : Mr,j = 1}|;
1≤r≤m
n

∗
the Matrix Hint Theorem [3, Theorem 3.1] guarantees
Pn that C99 ≤ Φ (M ) := maxP Φ(M, P ).
Write vr,j = 2Mr,j − 1 ∈ {±1}, so vr,j̄ = −vr,j and j=1 vr,j = 0 for every row r.

Lemma 2.1 (Complement Cancellation and Master Formula). For any complementary balanced
matrix M P
∈ {0, 1}m×n and any column partition P = (B1 , . . . , Bk ) of [n] into k nonempty blocks,
let zt,r := j∈Bt vr,j . Then the Matrix Hint value Φ(M, P ) of [3, Section 3.1] satisfies
k

X
1
1
Φ(M, P ) = +
Eϵ∼Unif({±1}k ) max
ϵt zt,r .
1≤r≤m
4 4n
t=1

Proof. In the Matrix Hint Theorem [3], each block Bt is independently included in the random
t
subset U ⊆ [n] with probability 1/2: writing 1j∈U = 1+ϵ
2 for j ∈ Bt with i.i.d. ϵt ∈ {±1}, the
count of 1-entries in row r restricted to U is
k
X
1 + ϵt X 1 + vr,j
t=1

2

j∈Bt

2

=

n

k

k

j=1

t=1

t=1

1X
1X
1X
ϵt |Bt | +
ϵt zt,r .
(1 + vr,j ) +
4
4
4

P
Because M is complementary, nj=1 vr,j = 0, so the first term equals n/4. Moreover, the second
P
term 14 kt=1 ϵt |Bt | is independent of the row index r and has mean zero over ϵ ∼ Unif({±1}k );
pulling it outside max1≤r≤m and taking expectations cancels it identically, leaving
k

Φ(M, P ) =

X
1
1
1
Eϵ max |{j ∈ U : Mr,j = 1}| = +
Eϵ max
ϵt zt,r .
n 1≤r≤m
4 4n 1≤r≤m
t=1


m
Proof of Theorem 1.2. Fix a partition P = (B1 , . . . , Bk ) of the n = m/2
columns of Mm ,
∗
k
indexed by σ ∈ Σm . Let r : {±1} → [m] be an optimal row selector achieving
Pm the maximum
in Lemma 2.1, and define the disjoint Boolean indicators fr (ϵ) := 1r∗ (ϵ)=r ( r=1 fr ≡ 1) with
level-1 Fourier coefficients αt,r := fbr ({t}) = Eϵ [ϵt fr (ϵ)]. Expanding the expectation in Lemma 2.1
yields
m

k

r=1

t=1

k

m

X
X X
1
1XXX
Eϵ
fr (ϵ)
ϵt
σr =
σr αt,r = Eσ∼Unif(Σm ) ⟨σ, αt(σ) ⟩,
n
n
σ∈Bt

t=1 σ∈Bt r=1

where t(σ) ∈ [k] is the unique block containing σ. Maximizing over the assignment σ 7→ t(σ) ∈ [k]
pointwise gives ⟨σ, αt(σ) ⟩ ≤ max1≤t≤k ⟨σ, αt ⟩. Finally, since Σm is symmetric under σ 7→ −σ,
h
i
h
i
h
i
1
1
EΣm max⟨σ, αt ⟩ = EΣm max⟨σ, αt ⟩ + max⟨−σ, αt ⟩ = EΣm max⟨σ, αt ⟩ − min⟨σ, αt ⟩ ,
t
t
t
t
t
2
2
which substitutes directly into Lemma 2.1 to establish (1).

4


3

Subset-Constrained Gram SDP and Infinite-Tail Collapse
(Link 2)

Fix m even
and any partition (f1 , . . . , fm ) of {±1}k with means pr = E[fr ] sorted p1 ≥ p2 ≥ · · · ≥
Pm
pm ≥ 0 ( r=1 pr = 1). Define the level-1 Fourier gradient vectors ur := (fbr ({1}),
. . . , fbr ({k})) ∈
P
Rk and
the m × m positive semidefinite Gram matrix Grs := ⟨ur , us ⟩. Since m
r=1 fr ≡ 1, we
Pm
have r=1 ur = 0, hence G1 = 0.
Pm
m
b
For any sign
P vector σ ∈ {±1} , set ct (σ)
P:= ⟨σ, αt ⟩ = r=1 σr fr ({t}) and define the Boolean
union Fσ := r:σr =+1 fr of mean q(σ) := r:σr =+1 pr .
Lemma 3.1 (Subset Gram Identities and Per-Sign Range Cap). For every σ ∈ {±1}m :
Pm
Pk
⊤
2
1.
r=1 σr ur = 2∇1 Fσ , and consequently σ Gσ =
t=1 ct (σ) = 4W1 (Fσ ) ≤ 4WPL (q(σ)).


√
P
⊤ Gσ .
2. maxt ct (σ) − mint ct (σ) ≤ min 1, 2 − 2 m
σ
p
,
2
σ
r=1 r r
Pm
Pm
P
Pm
Proof. Since
r=1 ur = 0, we have
r=1 σr ur = 2
σr =+1 ur −
r=1 ur = 2∇1 Fσ , giving
⊤
2
σ Gσ = ∥2∇1 Fσ ∥2 = 4W1 (Fσ ). For (2), let a = maxt ct (σ) and b = mint ct (σ).
√ Since
Pk
2
2
2
2
2
2
2
⊤
(a − b) = 2(a + b ) − (a + b) ≤ 2(a + b ) ≤ 2 t=1 ct (σ) = 2 σ Gσ, we have a − b ≤ 2 σ ⊤ Gσ.
cσ ({t}) = Eϵ [ϵt (2Fσ (ϵ) − 1)]:
For the linear caps, write ct (σ) = 2F
 For any two coordinates t, t′ , ct (σ) − ct′ (σ) = E[(ϵt − ϵt′ )(2Fσ − 1)] ≤ E[|ϵt − ϵt′ |] = 1.
cσ ({t})| ≤ 2 min(q(σ), 1 − q(σ)) = 1 − |2q(σ) − 1| = 1 − | P σr pr |, so
 Also |ct (σ)| = 2|F
r
P
ct (σ) − ct′ (σ) ≤ 2 − 2| r σr pr |.

To eliminate the dimension
into a single
P m → ∞, fix s = 7 and group
P the tail partse r > s(s+1)×(s+1)
∈ R
aggregate indicator ftail := r>s fr of mass ptail := 1 − sr=1 pr . Let G
be
e
e
the compressed Gram matrix of (u1 , . . . , us , utail ) (so G ⪰ 0, G1 = 0, and every sign vector
e = 4W1 (Fσ̃ ) ≤ 4WPL (q(σ̃))).
σ̃ ∈ {±1}s+1 satisfies σ̃ ⊤ Gσ̃
Lemma 3.2 (Exact Conditional Tail Collapse and m → ∞ Limit). Fix s ≥ 2 and let m ≥ s2 + s
be even.PConditioning σ ∼ Unif(Σm ) on its first s coordinates σ≤s = (σ1 , . . . , σs ) with sum
Sbig := sr=1 σr :
S

big
, and every distinct pair r ̸= r′ > s
1. Every tail coordinate r > s satisfies E[σr | σ≤s ] = − m−s
satisfies
2 − (m − s)
Sbig
E[σr σr′ | σ≤s ] =
≤ 0.
(m − s)(m − s − 1)
P
P
2. Writing Zbig = sr=1 σr ur and Ztail = r>s σr ur ,

X


⊤ e
Gσ̂≤s +
W1 (fr ) +
EΣm ∥Zbig + Ztail ∥22 σ≤s ≤ σ̂≤s
r>s

2s + 1
,
m−s−1


2s
where σ̂≤s = (σ≤s , 0) ∈ Rs+1 . Moreover, EΣm 2 − 2|σ · p| | σ≤s ≤ 2 − 2|σ≤s · p≤s | + m−s
.


3. By the Diaconis–Freedman sampling-without-replacement inequality [4, Theorem 4],
dTV Law(σ≤s ), Unif({±1}s )


≤

2s
m

for every even m ≥ √
2s; letting m → ∞ and applying Jensen’s inequality to the concave
function x 7→ min(c, 2x) yields
lim sup P sup
m→∞

m
r=1 fr ≡1
p1 ≥···≥pm

Lm (f1 , . . . , fm ) ≤ sup ΦSDP (p),
p∈∆↓∞

5

(2)


where, setting Vtail (p) := Rmax (min(ps , ptail )) ptail with Rmax (x) := sup0<q≤x WPL (q)/q,
ΦSDP (p) :=

1 1
+
4 8

max

Eσ∼Unif({±1}s )

e
e
G⪰0,
G1=0
e
σ̃ ⊤ Gσ̃≤4W
PL (q(σ̃))


q
⊤
e
min 1, 2 − 2|σ · p≤s |, 2(σ̂ Gσ̂ + Vtail (p)) .
P
P
Proof. Since m
r=1 σr = 0, we have Stail :=
r>s σr = −Sbig identically. Conditioned on σ≤s ,
Sm−s -exchangeability of the tail coordinates yields E[σr | σ≤s ] = −Sbig /(m − s) for every r > s,
and
X
2
2
σr σr′ = Stail
− (m − s) = Sbig
− (m − s) ≤ s2 − (m − s) ≤ 0
r̸=r′ >s

whenever m ≥ s2 + s, proving (1). Expanding
∥Zbig + Ztail ∥22 = ∥Zbig ∥22 + 2⟨Zbig , Ztail ⟩ +

X

∥ur ∥22 +

r>s

X

σr σr′ ⟨ur , ur′ ⟩,

r̸=r′ >s

the off-diagonal expectation equals
!

2 − (m − s)
Sbig

∥utail ∥22 −

(m − s)(m − s − 1)
using

P

X

∥ur ∥22

2
m − s − Sbig

≤

(m − s)(m − s − 1) r>s

r>s

r>s W1 (fr ) ≤

X

W1 (fr ) ≤

1
,
m−s−1

P

r>s pr (1 − pr ) ≤ 1. Likewise,

2Sbig
⟨Zbig , utail ⟩,
m−s
2|Sbig |
2s
E[2⟨Zbig , Ztail ⟩ | σ≤s ] =
⟨Zbig , utail ⟩ ≤
,
m−s
m−s
P
P
since writing F+ := r≤s, σr =+1 fr and F− := r≤s, σr =−1 fr gives Zbig = ∇1 F+ −∇1 F− , whence
p
p
p
∥Zbig ∥2 ≤ W1 (F+ ) + W1 (F− ) ≤ 12 + 12 = 1, and ∥utail ∥2 = W1 (ftail ) ≤ 12 . For the linear
cap, by the triangle inequality and Jensen,


s
Sbig
EΣm |σ≤s · p≤s + σ>s · p>s | σ≤s ≥ σ≤s · p≤s − m−s
ptail ≥ |σ≤s · p≤s | −
.
m−s
P
Because every tail piece satisfies pr ≤ min(ps , ptail ), we have r>s W1 (fr ) ≤ Vtail (p). Passing to
m → ∞ eliminates all O(s/m) error terms (including the Diaconis–Freedman bound dTV ≤ 2s/m)
uniformly across all k ≥ 1 and p ∈ ∆↓m .
E[2⟨Zbig , Ztail ⟩ | σ≤s ] = −

Corollary 3.3 (1-Line Cauchy–Schwarz Tail Kill). If p ∈ ∆↓∞ satisfies p1 ≤ 67/512 ≈ 0.130859,
then
∞
X
WPL (q)
415,488
31,125,241
W1 (fr ) ≤
sup
≤
<
,
q
1,046,875
78,125,000
0<q≤67/512
r=1

and therefore by rational AM–GM with ãCS = 5579/6250,
!
∞
18,079
1 1 ãCS
1 X
81
+
W1 (fr ) <
= 0.361580 <
.
ΦSDP (p) ≤ +
4 8
2
ãCS
50,000
224
r=1

4

Pure-Algebraic Level-1 Fourier Weight Bound (Link 3)

We now prove Theorem 1.3 with zero Gaussian analysis, zero Lindeberg smoothing, and zero
transcendental functions.
6


4.1

p3/2
Universal Small-p Law: W1 (f ) ≤ 16
3

3/2 .
Proof of Theorem 1.3(1). We induct on the dimension k ≥ 0. For k = 0, W1 (f ) = 0 ≤ 16
3 p
For k ≥ 1, split f along coordinate xk ∈ {±1} into (k − 1)-variable functions f0 , f1 with
means a = E[f0 ], b = E[f1 ] ∈ [0, 1] and p = (a + b)/2. Since fb({k}) = (a − b)/2 and fb({t}) =
(fb0 ({t}) + fb1 ({t}))/2 for t < k, Minkowski’s inequality and the induction hypothesis give
!2


a−b 2
f0 + f1
a − b 2 16 a3/4 + b3/4
W1 (f ) =
+ W1
≤
+
.
2
2
2
3
2

Set u = a1/4 ≥ 0 and v = b1/4 ≥ 0, so a = u4 , b = v 4 , and p = (u4 + v 4 )/2 ≤ 1.
By the exact all-positive degree-16 polynomial identity (formally verified in Lean 4.36.0 as
C99.level1 three halves poly identity):

2
2 16(u4 + v 4 )2 − 3(v 4 − u4 )2 − 256(u3 + v 3 )4 (u4 + v 4 )
= 2(v − u)4 41u12 + 164u11 v + 410u10 v 2 + 308u9 v 3 + 247u8 v 4 + 616u7 v 5
+ 1036u6 v 6 + 616u5 v 7 + 247u4 v 8 + 308u3 v 9 + 410u2 v 10 + 164uv 11 + 41v 12


≥ 0.

4
4 2
4
4 2
4
4 2
Since
p 16(u + v ) − 3(v − u ) ≥ 13(u + v ) ≥ 0, taking square roots and dividing by
16 2(u4 + v 4 ) yields (when p > 0)

2
 4
2


16 3/2
1
u − v4
16 3/2
a−b 2
16 u3 + v 3
≤
p −√
≤
p −
,
3
2
3
p
2
3
2
√
using p ≤ 1 =⇒ 1/ p ≥ 1. Adding ((a − b)/2)2 completes the induction. For p ∈ (0, 1/16384],
√
1
1
W1 (f )/p ≤ 16
p ≤ 16
3
3 · 128 = 24 .

4.2

Pure-SOS Stop-Loss Certification over Exact Rademacher Moments

p
For any f : {±1}k → {0, 1} with W1 (f ) > 0, set ct := fb({t})/ W1 (f ) (∥c∥2 = 1) and L :=
Pk
t=1 ct ϵt . For every threshold u ∈ R, the pointwise Neyman–Pearson inequality f (ϵ)L(ϵ) ≤
f (ϵ)u + (L(ϵ) − u)+ gives
p
W1 (f ) = E[f L] ≤ pu + E[(L − u)+ ].
(3)
Pk
2r
Let s2r :=
t=1 ct (s2 = 1). By induction on k (formally verified for arbitrary k in
C99/Level1Algebra.lean), the even moments m2d := E[L2d ] for d = 1, . . . , 6 are exact integer polynomials in (s4 , s6 , s8 , s10 , s12 ):
m4 = 3 − 2s4 ,

m6 = 15 − 30s4 + 16s6 ,

m8 = 105 − 420s4 + 140s24 + 448s6 − 272s8 ,
m10 = 945 − 6300s4 + 6300s24 + 10080s6 − 6720s4 s6 − 12240s8 + 7936s10 ,
m12 = 10395 − 103950s4 + 207900s24 − 46200s34 + 221760s6 − 443520s4 s6 + 118272s26
− 403920s8 + 269280s4 s8 + 523776s10 − 353792s12 .
P
√
Moreover, the nonnegative weights wt = c2t ( wt = 1) satisfy 0 ≤ wt ≤ M := s4 , the Cauchy–
Schwarz ratio chain s4 ≤ r1 ≤ r2 ≤ r3 ≤ r4 ≤ M (where rk := s2k+2 /s2k ), the ℓp -monotonicity
bounds r23 ≤ s4 r1 and r34 ≤ s4 r1 r2 , and the exact Hankel–Markov moment chain (formally
verified in Lean 4.36.0 as C99.hankel_markov_moment_nonneg):
k
X

wtj−1 (M − wt )(wt − rj−1 )2 ≥ 0

t=1

=⇒ rj rj+1 ≤ (M + 2rj−1 )rj − (M + rj−1 )rj−1
7

(j = 1, 2; r0 := s4 ).


Partition [0, 1] into 19 rational s4 -subintervals Ij = [aj , bj ] (refining [0.24, 0.52] to width
0.04). For each interval Ij and rational threshold u ∈ {0, 1/20, . . . , 3}, we construct an explicit
polynomial Qj,u ∈ Q[x] of degree d ∈ {8, 12} certified globally on R by two exact rational
sum-of-squares identities:
2

2

Qj,u (x) = A1 (x) + B1 (x) +

d/2
X

d/2−1

δ1,r x

r=0

2r

+

X

w1,r (xr + β1,r xr+1 )2 ≥ 0,

r=0

and analogously Qj,u (x) − (x − u) = SOS2 (x) ≥ 0, proving Qj,u (x) ≥ (x − u)+ for all x ∈ R.
Since odd moments of L vanish by symmetry, E[(L − u)+ ] ≤ E[Qj,u (L)] = Fj,u (s4 , . . . , s12 )
is upper-bounded uniformly over the entire continuous interval s4 ∈ [aj , bj ] in exact rational
arithmetic:
 For degree-8 certificates (a8 > 0), substituting s8 ≥ s26 /s4 eliminates s8 directly and reduces
8 2
sups6 (B6 s6 − 272a
s4 s6 ) to exact completing-the-square maximization of a 1D concave quadratic.
 For degree-12 certificates (a12 > 0), we use either centered Taylor interval arithmetic on (s4 , s6 )
with coupled s12 ≥ s210 /s8 concave quadratic maximization, or—on the transition regime
s4 ∈ [0.24, 0.60]—the exact 4D Hankel–Markov ratio-simplex parameterization (s4 , r1 , r2 , r3 )
(setting r4 = r3 since the s12 coefficient −353792 a12 is negative), which eliminates all
fractional powers and tightens WPL (0.18555) from 0.083615 to 0.082281.

On each grid cell [i/512, (i + 1)/512] (i = 2, . . . , 254), fixing one witness ui,j per s4 -interval
exact )2 convex, hence bounded above on the entire continuous cell by
makes p 7→ (pui,j + Sj,u
i,j
the linear interpolation of its endpoint values Wi , Wi+1 . On cell 0 ([0, 1/512]), the algebraic
1
law gives W1 (f ) ≤ 24
p on [0, 1/16384] while certified convex SOS witnesses stay below the
linear ramp (0, 0) → (1/512, W1 ) with W1 = 82/106 at both p = 1/16384 and p = 1/512; on
cell 1 ([1/512, 2/512]), certified SOS witnesses give W2 = 160/106 ; and cell 255 uses Parseval
W1 (f ) ≤ 1/4. In total, verify_W_zero_float.py verifies all 668 SOS polynomials and all 256
continuous cells in pure Fraction arithmetic with zero floats (Table 2).
Table 2: Exact-Q certified pure-SOS bound WPL (p) vs. p2 log2 (1/p) (zero Gaussian/Lindeberg
analysis, zero discretization gap).
Density p

1/2

1/3

1/4

1/5

1/6

1/7

1/8

1/16

1/256

WPL (p)
0.250000 0.168624 0.125303 0.091661 0.071375 0.058428 0.048748 0.017306 0.000160
p2 log2 (1/p) 0.250000 0.176107 0.125000 0.092877 0.071804 0.057293 0.046875 0.015625 0.000122

5

√
Zero- 2 First-Order Linear Envelope Dual and Global ExactQ Certification (Link 4)

By Corollary 3.3, it remains to certify ΦSDP (p) < 18,079/50,000 = 0.361580 over the compact
7-dimensional ordered simplex box
)

 


 (
7
X
67
1
1
Broot :=
, 1 × 0,
× · · · × 0,
∩ p1 ≥ · · · ≥ p7 ≥ 0,
pr ≤ 1 .
512
2
7
r=1

5.1

√
Zero- 2 Exact Rational Dual Certificate on a Box

Qseff
Fix a rational sub-box B = P
r=1 [ℓr , ur ] (dropping trailing zero coordinates with ur = 0, and
dropping the tail coordinate
if
ℓr = 1). Let mdim = seff + 1tail and nobj = 2seff −1 . To eliminate
√
every occurrence of 2 from the verifier, for every objective sign σi ∈ {±1}seff we select:
8


 a convex blend λi ∈ [0, 1] ∩ Q,
 an AM–GM scale ãi ∈ Q>0 applying the exact rational inequality
√
squared difference is (ãi − 2y)2 ≥ 0),

√

2y ≤ ã2i + ãyi (whose

 a globally valid affine cap branch bi ∈ {0, +1, −1} corresponding to 1, 2 − 2σi · p, or 2 + 2σi · p
(all three upper-bound min(1, 2 − 2|σi · p|) identically for every p).
e k ≤ 4WPL (qk (p)) and
Given rational constraint multipliers µk ∈ Q>0 on subset constraints σ̃ ⊤ Gσ̃
k

optional trace slack δ ∈ Q≥0 , form the exact rational symmetric matrix
nobj −1

M := δI +

X

µk σ̃k σ̃k⊤ −

k

X

λi

i=0

nobj ãi

σ̂i σ̂i⊤ ∈ Qmdim ×mdim .

Using the exact integer basis QZ ∈ Zmdim ×(mdim −1) with columns er − emdim spanning 1⊥ , if
⊤
S := Q⊤
Z M QZ admits an exact rational LDL factorization with Dr ≥ 0 (and zero column
e ≥ 0 for every G
e ⪰ 0 with G1
e = 0. The diagonal slack
whenever Dr = 0), then
G)

PTr(M
seff
e
contributes δ Tr(G) = δ
r=1 W1 (fr ) + 1tail W1 (ftail ) ≤ δEtr , where Etr sums the exact interval
maxima of WPL on each coordinate. Note also that whenever seff < 7 (i.e., u7 = 0), ordering
forces pr = 0 for all r ≥ 7, so Vtail (p) = 0 identically.
Replacing each WPL (qk (p)) over qk (p) ∈ [qlo,k , qhi,k ] by an exact knot-verified linear upper
secant Ak + Bk qk (p) ≥ WPL (q) (reducing interval wrapping error from O(w) to O(w2 )) produces
an exact rational affine bound Ctot + Gtot · p valid for every p ∈ B ∩ Pord . Finally, exact rational
seff yield by weak duality an
LP dual multipliers ν ≥ 0 satisfying A⊤
box ν = Gtot identically in Q
unconditional rational upper bound

1 1
18,079
81
sup ΦSDP (p) ≤ + Ctot + bbox · ν <
<
.
4 8
50,000
224
p∈B∩Pord

5.2

Critical-Point Tightness and Global Binary Split Tree

At the tightest symmetry points of ∆∞ , our exact-Q dual matches the exact primal Gram SDP
to 2.27 × 10−5 (Table 3), demonstrating that our zero-float certificate leaves virtually no duality
gap.
Table 3: Zero-float exact-Q dual certification on critical probability profiles (WPL from Theorem 1.3; target 81/224 = 0.36160714). The tightest global peak occurs along the five-heavy-parts
ridge (0.1875 , 0.0152 , tail 0.035).
Profile p

Exact-Q Dual UB (WPL )

Margin below 81/224

0.3606935
0.360170
0.361274
0.361470
0.361531
0.361536

+0.000914
+0.001437
+0.000333
+0.000137
+0.000076
+0.000071

unif(6) = (1/6, . . . , 1/6) (App. A)
unif(7) = (1/7, . . . , 1/7)
(0.1855 , 0.005, 0.005, tail 0.065)
(0.1905 , 0.010, 0.005, tail 0.035)
(0.1855 , 0.015, 0.015, tail 0.045)
(0.1875 , 0.015, 0.015, tail 0.035)

Global Tree Certification Summary. Starting from Broot , exact rational domain propagation (tighten box Q) and exact midpoint binary splits partition all of Broot ∩ Pord into
13,860 internal splits and 13,861 certified leaves (11 Level-0 Cauchy–Schwarz leaves, 7 Level-1
water-fill leaves, 13,843 Level-2 exact-Q Gram-SDP dual leaves, and 0 empty leaves; compressed
certificate size 7.5 MB). Every leaf is independently verified in 2.6 minutes on a single CPU
core by verify_global_c99_zero_float.py with zero floating-point operations (which also
re-verifies the root Cauchy–Schwarz kill for p1 ≤ 67/512), certifying C99 ≤ 18,079/50,000 =
0.361580 < 81/224 and proving Theorem 1.1.
9


6

Formal Verification in Lean 4.36.0 and Zero-Float Audit

To guarantee absolute mathematical soundness, our proof artifacts undergo two independent
machine-checked audits:
1. Lean 4.36.0 Formalization (Init-only, -DwarningAsError=true): Four standalone
modules (PolyNorm.lean, ExactRat.lean, Level1Algebra.lean, and GramSDP.lean) formalize 23 core theorems, including a constructive zero-axiom multivariate integer polynomial
3/2 , all six arbitrary-dimension
normalizer, the all-positive degree-16 identity for W1 (f ) ≤ 16
3 p
Rademacher even-moment identities through the 11-monomial m12 , Cauchy–Schwarz, ℓp
power-sum, and Hankel–Markov ratio-chain inequalities, Neyman–Pearson stop-loss duality,
concave-quadratic maximization, exact LDL⊤ Gram-trace PSD soundness, exact Σm tailcollapse nonpositivity for m ≥ s2 + s, LP weak duality, piecewise-linear secant monotonicity,
and the exact rational bounds for both the global v2 certificate and the closed-form unif(6)
proof. Running AuditAxioms.lean confirms zero sorryAx, zero Classical.choice, and
zero Lean.ofReduceBool across all 23 theorems.
2. AST-Audited Zero-Float Python Verifiers: The standalone checkers verify_W_zero_
float.py and verify_global_c99_zero_float.py pass automated AST inspection via
audit_zero_float_ast.py, verifying 0 floating-point literals, 0 calls to float(), and 0
imports of math, numpy, scipy, or any numerical library.
Reproducibility and Public Artifacts. All proof scripts, exact-Q certificates, AST-audited
verifiers, and Lean 4.36.0 sources are archived both directly inside this publication’s sovereign
airr.science deposit (src/certificates/) and publicly under the MIT license at https:
//github.com/lluiseriksson/levine-hat-c99-fourier-sdp. Independent end-to-end verification requires only Python 3 (standard library) and Lean 4.36.0:
 python audit zero float ast.py verify W zero float.py
verify global c99 zero float.py

 python verify global c99 zero float.py
W pure sos exact Q cert.json c99 global exact Q tree.json.gz

 cd lean && lake build && lake env lean AuditAxioms.lean

SHA-256 digests of the archived exact-Q certificates:
 W_pure_sos_exact_Q_cert.json:
f63a9b3b75807c1623c30feb2876bbabe540c6643dca347e34ab6c83b8ca2521

 c99_global_exact_Q_tree.json.gz:
92f502503ee9783ee518eacc1751c60fbe37528907d04be80e18c61ae0d974cd

7

Open Problems Toward C99 = 7/20

Open Problem 7.1 (Direct Induction on the Level-1 Functional L∞ ). Our numerical optimization of L∞ (f1 , . . . , fm ) over {±1}k (k = 3, . . . , 6) approaches 7/20 = 0.35 from below
(1433/4096 = 0.349854), suggesting that the Gram relaxation (Link 2) may account for virtually
the entire remaining gap 0.3615 − 0.3500. Can L∞ (f1 , . . . , fm ) ≤ 7/20 be proved directly by
1-bit Boolean cube induction on (f1 , . . . , fm ) without passing through the Gram matrix?
Open Problem 7.2 (Exact Level-1 Fourier Weight at Non-Dyadic Densities). Tightening WPL (p)
at p ∈ {1/3, 1/5, 1/6, 1/7} via sharper Rademacher stop-loss or Boolean-cube inequalities would
immediately lower our certified Gram SDP bound below 9/25 = 0.3600 (our closed-form unif(6)
bound is already 1,385,063/3,840,000 ≈ 0.3606935, Appendix A). What is the exact supremum
W1∗ (p) for p = 1/3 and p = 1/6?
10


Open Problem 7.3 (Three-Player Fourier–Hadamard Minimax Duality for V3 ). Can the
balanced-column minimax duality of Theorem 1.2 be extended to three-player Levine hat games
to improve upon the 2026 bound V3 ≤ 27/80 of [8]?

A

Self-Contained Hand-Checkable Certificates

To make our dual architecture immediately verifiable by hand without loading the full binary
split tree, we record (i) a closed-form S6 -symmetric exact-Q dual certificate at unif(6), and (ii)
exact rational landmark knots of the certified pure-SOS envelope WPL (p).

A.1

Closed-Form S6 -Symmetric Dual Proof at unif(6)

Proposition A.1 (Hand-Checkable unif(6) Certificate). At p = unif(6) = (1/6, . . . , 1/6, 0, . . . ) ∈
∆↓∞ , the certified value WPL (1/6) = 107,063/1,500,000 ≈ 0.0713753 yields
ΦSDP (unif(6)) ≤

1,385,063
81
≈ 0.3606935 <
.
3,840,000
224

e ∈ R6×6 satisfies G
e ⪰ 0 and G1
e = 0. Choose the
Proof. Here seff = 6, ptail = 0, nobj = 32, and G
S6 -invariant dual parameters:
25
 µj = 192
on each of the 6 singleton constraints s(j) = 2ej − 1 (each with q(s(j) ) = 1/6 and
(j)
⊤
(j)
e
(s ) Gs
≤ 4WPL (1/6)), and δ = 0;

 among the 32 objective sign vectors σ ∈ {±1}6 /{±1}: set λσ = 1 with ãσ = 24
25 on all 15
weight-(2, 4) vectors, and λσ = 0 on the remaining 17 vectors (specifically, 1 weight-(0, 6)
vector capped at 2 − 2|σ · p| = 0, 6 weight-(1, 5) vectors capped at 2 − 2 · 23 = 23 , and 10
weight-(3, 3) vectors capped at 1).

Because S6 acts irreducibly on 1⊥ ⊂ R6 (dim 1⊥ = 5), any S6 -invariant symmetric matrix
restricted to 1⊥ is a scalar multiple of I5 . Taking traces on 1⊥ :


6
6
X
X
16
= 20 =⇒
s(j) (s(j) )⊤ 1⊥ = 4I5 ,
∥P1⊥ s(j) ∥22 = 6 · 6 −
6
j=1
j=1


X
X
4
∥P1⊥ σ∥22 = 15 · 6 −
= 80 =⇒
σσ ⊤ 1⊥ = 16I5 .
6
wt(σ)=(2,4)

wt(σ)=(2,4)

Hence the dual matrix M on 1⊥ is identically zero:


25
16
25 25
M 1⊥ = 4 ·
−
I5 =
−
I5 = 05×5 ⪰ 0.
192 32 · (24/25)
48 48
e = 0, and substituting into the exact rational AM–GM dual bound gives
Therefore Tr(M G)


25
107,063
1 1 6 · (2/3) + 10 · 1 + 15 · (12/25)
ΦSDP (unif(6)) ≤ +
+6·4·
·
4 8
32
192 1,500,000


1 1 212 107,063
1,385,063
81
= +
+
=
≈ 0.3606935 <
.
4 8 320 480,000
3,840,000
224

A.2

Certified Pure-SOS Landmark Knots WPL (i/512)

Table 4 lists exact rational knot values from W_pure_sos_exact_Q_cert.json (W512−i = Wi ),
illustrating both the p1 ≤ 67/512 Cauchy–Schwarz kill (where max1≤i≤67 Wi /(i/512) equals
415,488/1,046,875, strictly below 31,125,241/78,125,000) and the tight values near the critical
densities p ∈ {1/6, 0.1855, 1/5, 1/4, 1/3}.
11


Table 4: Selected exact rational knots of WPL (i/512) certified by verify_W_zero_float.py.
i

p = i/512

Exact WPL (p)

Decimal

WPL /p

i

p = i/512

Exact WPL (p)

Decimal

WPL /p

0
1
2
4
8
16
32
48

0
1/512
1/256
1/128
1/64
1/32
1/16
3/32

0
41/500,000
1/6,250
539/106
219/125,000
2,799/500,000
8,653/500,000
32,663/106

0.000000
0.000082
0.000160
0.000539
0.001752
0.005598
0.017306
0.032663

—
0.04198
0.04096
0.06899
0.11213
0.17914
0.27690
0.34841

64
67
85
95
102
128
171
256

1/8
67/512
85/512
95/512
51/256
1/4
171/512
1/2

12,187/250,000
1,623/31,250
71,043/106
82,281/106
22,791/250,000
125,303/106
33,789/200,000
1/4

0.048748
0.051936
0.071043
0.082281
0.091164
0.125303
0.168945
0.250000

0.38998
0.39688
0.42793
0.44345
0.45761
0.50121
0.50585
0.50000

References
[1] N. Alon, E. Friedgut, G. Kalai, and G. Kindler, The success probability in Levine’s hat
problem, and independent sets in graphs, SIAM J. Discrete Math. 37 (2023), no. 4, 2717–2729,
arXiv:2208.06858.
[2] C. Bouquet, S. Chikhi, T. Charles, Y. Zhou, and E. Wang, An analytical framework for
the Levine hats problem: new strategies, bounds and generalizations, preprint (2025, revised
2026), arXiv:2508.01737.
[3] J. Buhler, C. Freiling, R. Graham, J. Kariv, J. R. Roche, M. Tiefenbruck, C. Van Alten,
and D. Yeroshkin, On Levine’s notorious hat puzzle, Integers 21A (2021), Paper A8, 52 pp.,
arXiv:1407.4711.
[4] P. Diaconis and D. Freedman, Finite exchangeable sequences, Ann. Probab. 8 (1980), no. 4,
745–764.
[5] S. Heilman and O. Tamuz, A Fourier approach to Levine’s hat puzzle, preprint (2025),
arXiv:2503.09042.
[6] J. Kariv and D. Yeroshkin, On a certain cooperative hat game, preprint (2014),
arXiv:1407.4711v1.
[7] T. Khovanova, How many hats can fit on your head?, blog post (8 April 2011).
[8] F. Ruget, New bounds in Levine’s hat game, and a substitution theorem, preprint (28 November 2026), hal-05886729.
[9] L. Yu, On average distance, level-1 Fourier weight, and Chang’s lemma, preprint (2025,
updated 2026), arXiv:2504.02593.

12

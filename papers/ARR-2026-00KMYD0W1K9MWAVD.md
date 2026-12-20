# The Sharp Boolean-Harmonic Threshold n >= csc^2(pi/(2m)), Chebyshev Measure Rigidity, and Neumann-Laplacian Poincare Bounds for the Noncommutative AM--GM Inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-00KMYD0W1K9MWAVD/](https://airr.science/papers/ARR-2026-00KMYD0W1K9MWAVD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-00KMYD0W1K9MWAVD/ARR-2026-00KMYD0W1K9MWAVD-v1.pdf](https://airr.science/papers/ARR-2026-00KMYD0W1K9MWAVD/ARR-2026-00KMYD0W1K9MWAVD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-00KMYD0W1K9MWAVD` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Probability
- **Keywords:** noncommutative AM-GM inequality, Recht-Re conjecture, Boolean harmonic decomposition, Chebyshev quadrature rigidity, Neumann path-graph Laplacian, Dirichlet kernel, Newton-Maclaurin inequality, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.45/10 (4★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202600kmyd0w1k9mwavd.v1](https://n2t.net/ark:/77985/a1arr202600kmyd0w1k9mwavd.v1)

## How to Cite

> Lluis Eriksson (2026). The Sharp Boolean-Harmonic Threshold n >= csc^2(pi/(2m)), Chebyshev Measure Rigidity, and Neumann-Laplacian Poincare Bounds for the Noncommutative AM--GM Inequality. AIRR.SCIENCE, ARR-2026-00KMYD0W1K9MWAVD (v1). https://airr.science/papers/ARR-2026-00KMYD0W1K9MWAVD/

```bibtex
@article{arr_2026_00kmyd0w1k9mwavd,
  author  = {Lluis Eriksson},
  title   = {{The Sharp Boolean-Harmonic Threshold n >= csc^2(pi/(2m)), Chebyshev Measure Rigidity, and Neumann-Laplacian Poincare Bounds for the Noncommutative AM--GM Inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-00KMYD0W1K9MWAVD (v1)},
  url     = {https://airr.science/papers/ARR-2026-00KMYD0W1K9MWAVD/},
}
```

## Abstract

Given n positive semidefinite Hermitian matrices A_1,...,A_n with sum A_i <= nI, let W_{m,n} be the m-factor without-replacement average conjectured by Recht and Re (2012) to satisfy -I <= W_{m,n} <= I. Although disproved starting at (5,5) by Lai-Lim and De Sa (2020), Zhong (arXiv:2610.04874v2, 2026) proved via Chebyshev vertex measures and Boolean harmonic decomposition that -I <= W_{m,n} <= I holds for n >= 2 ceil(m/2)^2 ~ m^2/2, leaving the optimal constant C_* in [2/pi^2, 1/2] open and conjecturing C_* = 4/pi^2. We prove four completely self-contained structural theorems: (1) for every m >= 2 and every n >= csc^2(pi/(2m)) = 2/(1 - cos(pi/m)) = (4/pi^2)m^2 + 1/3 + O(m^-2), -I <= W_{m,n} <= I holds unconditionally on both sides, cutting Zhong's threshold by 18.94% asymptotically and settling new small-degree cases (4,7), (5,11), (6,15), (7,21), and (8,27); (2) every TV-1 signed measure on [0,n] extracting W_{m,n} via any degree-m polynomial F with ||F||_{[0,1]} <= 1 is uniquely forced to be the Chebyshev-extrema measure, on which an explicit degree-(ceil(m/2)-2) Lagrange annihilator makes the k=2 Boolean-harmonic quadrature form strictly negative for every m >= 4 and n < csc^2(pi/(2m)), proving exact unimprovability within the level-wise Boolean-harmonic quadrature framework; (3) identifying the interior shifted coefficient norm ||(u-1)phi||_{coeff,1}^2 with the Neumann path-graph Laplacian energy on polynomial-orthogonal subspaces yields exact Poincare constants mu_1(L) = 4 sin^2(pi/(2L)), mu_2(L) = 4 sin^2(pi/L) (L >= 3), and exact Dirichlet-kernel projection identities p_1(L) > 96/pi^4, p_2(L) > 90/pi^4, and q_3(L) >= 1/2, improving the D(L-D) bound by up to 1.86x; and (4) retaining S_2 H_{k-2} via Cauchy-Schwarz log-convexity alongside Newton-Maclaurin ratio compression and the exact polynomial identity 1080(B_1^2 P_2 - B_2 P_1^2) = k^3(k-1)^3(k-2)(k+1)(15n-14k+7) >= 0 closes all k >= 3 completely analytically, backed by 27 standalone Init-only Lean 4.36.0 theorems (0 sorryAx, 0 ofReduceBool) and an AST-audited zero-float exact-Q verifier (6/6 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-00KMYD0W1K9MWAVD v1 [Mathematics] 13 Dec 2026

The Sharp Boolean-Harmonic Threshold
n ≥ csc2(π/(2m)), Chebyshev Measure Rigidity, and
Neumann-Laplacian Poincaré Bounds for the
Noncommutative AM–GM Inequality
Lluı́s Eriksson
Eriksson Lab, Sovereign Research Infrastructure
airr.science

December 8, 2026
Abstract
Given n positive semidefinite (PSD) Hermitian matrices A1 , . . . , An ⪰ 0 normalized by
Pn
(n−m)! P
i=1 Ai ⪯ nI, let Wm,n :=
j1 ,...,jm distinct Aj1 · · · Ajm denote the m-factor withoutn!
replacement matrix average conjectured by Recht and Ré (2012) to satisfy −I ⪯ Wm,n ⪯ I.
Although disproved for general (m, n) starting at (5, 5) by Lai–Lim (2020) and De Sa (2020),
Zhong (arXiv:2610.04874v2, 2026) recently proved via Chebyshev vertex measures and Boolean
harmonic decomposition that −I ⪯ Wm,n ⪯ I holds whenever n ≥ 2⌈m/2⌉2 ∼ 12 m2 , leaving
the optimal constant C∗ ∈ [ π22 , 12 ] open and conjecturing C∗ = π42 .
We resolve the exact threshold of the Boolean-harmonic framework and prove four completely
self-contained structural theorems:
1. Sharp Threshold (Theorem 1.1): For every integer m ≥ 2 and every integer
 π 
4
1
2
= 2 m2 + + O(m−2 ),
=
n ≥ csc2
2m
1 − cos(π/m)
π
3
the noncommutative AM–GM inequality −I ⪯ Wm,n ⪯ I holds unconditionally on
both sides. This cuts Zhong’s bound by 18.94% asymptotically and establishes new
small-degree cases including (m, n) = (4, 7), (5, 11), (6, 15), and (8, 27) (vs. 8, 18, 18, 32).
2. Chebyshev Rigidity and Exact k = 2 Barrier (Theorem 1.2): Every totalvariation-1 signed measure µ = µ+ − µ− on [0, n] extracting Wm,n through any degree-m
polynomial F with ∥F ∥[0,1] ≤ 1 is uniquely forced to be the Chebyshev-extrema measure.
π
Moreover, for every m ≥ 4 and every n < csc2 ( 2m
), an explicit degree-(⌈m/2⌉ − 2)
Lagrange annihilator makes the k = 2 Boolean-harmonic quadrature form strictly
π
negative. Hence csc2 ( 2m
) is exact and unimprovable within the level-wise Booleanharmonic parity-quadrature sufficient condition with TV-1 measures.
3. Discrete Neumann Path-Laplacian Poincaré Hierarchy (Theorem 1.3): Identifying the interior shifted coefficient norm ∥(u − 1)φ∥2coeff,1 with the Neumann path-graph
Laplacian energy ⟨a, LNeu (L)a⟩ on a ⊥ Pj−1 yields exact sharp constants µ1 (L) =
π
π
4 sin2 ( 2L
), µ2 (L) = 4 sin2 ( L
) (L ≥ 3), and exact Dirichlet-kernel projection identities
2

2

(π/(2L))
90 cos (π/L)
90
p1 (L) = L2 (L62cos
> π964 and p2 (L) = (L2 −1)(L
2 −4) sin4 (π/L) > π 4 , beating the
−1) sin4 (π/(2L))
quadratic operator D(L − D) by up to 1.86× asymptotically.
4. Cauchy–Schwarz Log-Convexity, Newton–Maclaurin Compression, and Exact Certificates (Section 5 & Theorem 6.1): Retaining S2 Hk−2 via Hk−2 ≥
2
Hk−1
/Hk alongside the Newton–Maclaurin ratio bound and the exact polynomial identity 1080(B12 P2 − B2 P12 ) = k 3 (k − 1)3 (k − 2)(k + 1)(15n − 14k + 7) ≥ 0 closes all
k ≥ 3 unconditionally. All 27 core algebraic, Chebyshev SOS, Neumann-Laplacian, and
asymptotic-certificate theorems are formally verified in standalone Init-only Lean 4.36.0
(zero sorry, zero native decide) alongside an AST-audited zero-float exact-Q Python
suite.

1


1

Introduction and Main Results

In 2012, Recht and Ré [1] formulated a noncommutative arithmetic–geometric mean (AM–GM)
conjecture motivated by the empirical superiority of without-replacement sampling (random
reshuffling) over with-replacement sampling in stochastic gradient
P descent. Given n positive
semidefinite (PSD) Hermitian matrices A1 , . . . , An ∈ CD×D with ni=1 Ai ⪯ nI and an integer
1 ≤ m ≤ n, define the without-replacement average
Wm,n :=

(n − m)!
n!

X

Aj1 Aj2 · · · Ajm .

(1)

1≤j1 ,...,jm ≤n
j1 ,...,jm distinct

Because reversing the index tuple (j1 , . . . , jm ) 7→ (jm , . . . , j1 ) maps Aj1 · · · Ajm to its Hermitian
adjoint, Wm,n is always Hermitian. Recht and Ré conjectured that −I ⪯ Wm,n ⪯ I holds for all
1 ≤ m ≤ n.
The conjecture holds unconditionally for m ∈ {1, 2, 3} and all n ≥ m [1, 2, 3, 4], while the
sharp two-factor lower bound W2,n ⪰ − 41 I was recently classified with complete equality rigidity
by Zhao [9]. However, for general (m, n) the conjecture was refuted in 2020 by Lai and Lim [4] (via
the noncommutative Positivstellensatz at (m, n) = (5, 5)) and by De Sa [5] (via explicit symmetric
PSD counterexamples violating both bounds).
A striking quantitative threshold question then emerges: for fixed product length m, how
large must the pool size n be before the without-replacement
average Wm,n is unconditionally
P
bounded by ∥Wm,n ∥op ≤ 1 for all PSD tuples satisfying ni=1 Ai ⪯ nI? Modifying De Sa’s family,
Zhong [8] observed that counterexamples to the lower bound −I ⪯ Wm,n persist up to
n<

1
2
= 2 (m − 1)2 + O(1),
1 − cos(π/(m − 1))
π

and to the upper bound Wm,n ⪯ I up to 2π1 2 (m − 1)2 + O(1). On the positive side, Zhong [8]
(with Theorem 1.2 developed via parity Chebyshev quadrature and a quadratic coefficient-norm
operator) proved that −I ⪯ Wm,n ⪯ I holds on both sides whenever n ≥ 2⌈m/2⌉2 ∼ 21 m2 . Thus
the optimal asymptotic threshold constant
nopt (m)
m2
m→∞

C∗ := lim sup

satisfies π22 ≤ C∗ ≤ 12 , and Zhong [8] noted that the optimal constant remains unknown, remarking
that it is “likely 4/π 2 .”

1.1

Main Theorems

Our first main theorem settles the optimal threshold of the Boolean-harmonic Chebyshev framework
π
exactly, improving 2⌈m/2⌉2 ∼ 12 m2 down to csc2 ( 2m
) ∼ π42 m2 for every single m ≥ 2.
Theorem 1.1 (Sharp Boolean-Harmonic Threshold for Noncommutative AM–GM). Let m ≥ 2
and n be integers satisfying
 π 
2
4
1
=
= 2 m2 + + O(m−2 ).
(2)
n ≥ csc2
2m
1 − cos(π/m)
π
3
Then for every dimension P
D ≥ 1 and every collection of positive semidefinite Hermitian matrices
A1 , . . . , An ∈ CD×D with ni=1 Ai ⪯ nI, the without-replacement average (1) satisfies
−I ⪯ Wm,n ⪯ I.
In particular, C∗ ≤ π42 ≈ 0.405285, reducing the sufficient pool size by 1 − π82 ≈ 18.94% asymptotically and settling new small-degree cases (4, 7), (5, 11), (6, 15), (7, 21), and (8, 27).
2


π
By Niven’s theorem, cos(π/m) ∈ Q for m ≥ 2 if and only if m ∈ {2, 3}; consequently csc2 ( 2m
)
2
2
equals an exact integer solely at m = 2 (csc (π/4) = 2) and m = 3 (csc (π/6) = 4), and is strictly
irrational for all m ≥ 4.
π
Our second theorem explains precisely why csc2 ( 2m
) ∼ π42 m2 arises and proves that it is an
exact, impassable wall for the entire Boolean-harmonic quadrature paradigm.

Theorem 1.2 (Chebyshev Measure Rigidity and Exact k = 2 Impossibility Barrier). Let m ≥ 2,
d = ⌈m/2⌉, and n ≥ 2d.
(a) Uniqueness of the Chebyshev-extrema measure. Let F ∈ Pm (R) satisfy
R n ∥F ∥[0,1] ≤ 1,
and let µ = µ+ − µ− be a signed Borel measure on [0, n] with µ± ≥ 0, 0 d(µ+ + µ− ) =
1,
R such that the associated Boolean-cube linear functional extracts Wm,n identically via
F (B(z)) dµ(s) = Wm,n . Then necessarily F (t) = ±Tm (1 − 2t) and µ is uniquely supported
jπ
on the Chebyshev extrema sj = n sin2 ( 2m
) (0 ≤ j ≤ m) with weights aj = (−1)j εj , where
1
1
ε0 = εm = 2m and εj = m for 1 ≤ j ≤ m − 1.
π
(b) Exact k = 2 failure below csc2 ( 2m
). On this unique Chebyshev-extrema measure, let
P
jπ
Q−1 (f ) := 2 j odd εj f (cos m ) and Φ2 (t) := (1 − t2 )(1 − t2 − 4(n−1)
). For every m ≥ 4 and
n2
π
2
every integer n with 2d ≤ n < csc ( 2m ), the explicit degree-(d − 2) Lagrange polynomial
(


Y
{1, m − 1} if m is even,
jπ
∗
,
Em :=
(3)
p (t) :=
t − cos
m
{1,
m}
if
m
is
odd,
1≤j≤m, j odd
j ∈E
/ m

satisfies Q−1 (Φ2 |p∗ |2 ) < 0.
The barrier in Theorem 1.2 is strikingly sharp: numerical spectral evaluation across m ≤ 40
(illustrated in Figure 1) indicates that k = 2 is the sole harmonic level requiring n ∼ π42 m2 , whereas
higher harmonic levels k ≥ 3 empirically stabilize at n ≲ π22 m2 . Yet proving Qη (Φk |p|2 ) ≥ 0 for
π
all k ≥ 3 at n ≥ csc2 ( 2m
) encounters a genuine analytic obstruction: as shown in Figure 2(b), the
one-term truncation Hk − S1 Hk−1 used in [8] actually turns negative near k = d at n ≈ π42 m2
2
(since S1 Hd−1 /Hd → π8 ≈ 1.2337 > 1), whereas the full quadratic form remains strictly positive
2
(numerically near e−π /8 ≈ 0.2912).
Overcoming both this one-term failure and the small-k (k ∈ {3, 4, 5, 6}) gap requires two
new ingredients: (i) retaining the second symmetric term S2 Hk−2 through Cauchy–Schwarz
2 /H ) combined with Newton–Maclaurin tail compression, and (ii) our
log-convexity (Hk−2 ≥ Hk−1
k
third main theorem, which replaces the quadratic differential operator D(L − D) of [8] by the
exact discrete Neumann path-graph Laplacian.
Theorem 1.3 (Discrete Neumann Path-Laplacian Poincaré Hierarchy).
Let L ≥ 2 and let
PL−1
j
L−1
Vj := span{(u − 1) , . . . , (u − 1)
} for 1 ≤ j ≤ L − 1. For any φ(u) = r=0 ar ur ∈ C[u], let
P
P
L−1
r
∥(u − 1)φ∥2coeff,1 := r=1 |cr |2 where (u − 1)φ(u) = L
r=0 cr u . Then:
P
2
(a) Exact Laplacian identification: ∥(u − 1)φ∥2coeff,1 = L−1
r=1 |ar − ar−1 | = ⟨a, LNeu (L)a⟩,
and φ ∈ Vj if and only if a ⊥ Pj−1 := span{1, r, . . . , rj−1 } in CL .
∥(u−1)φ∥2

coeff,1
(b) Exact first two Poincaré constants: Setting µj (L) := minφ∈Vj \{0}
, we
∥φ∥2coeff
have
π 
π
µ1 (L) = 4 sin2
(L ≥ 2),
µ2 (L) = 4 sin2
(L ≥ 3).
2L
L

(c) Dirichlet-kernel projection identities and j = 3, 4 bounds: Writing xr := r − L−1
2
q
sπ(r+1/2)
2
and vs (r) := L cos(
) (1 ≤ s ≤ L − 1) for the orthonormal eigenvectors of LNeu (L)
L
3


(a) Exact Threshold Hierarchy n * (m)/m2
Normalized pool size n/m2

0.7
0.6
0.5
0.4
0.3
0.2
5

10

15

20

25

Product degree m

30

35

(b) Neumann Path-Laplacian Spectral Gain (L = 30)

8.0

Normalized Poincaré constant cj(L)

Zhong (2026): 2⌈m/2⌉2/m2 → 1/2
This work (Thm 1 & 2): ⌈csc2 (π/2m)⌉/m2 → 4/π2
Exact k ≥ 3 harmonic threshold → 2/π2
De Sa / Zhong counterexample barrier → 2/π2
Newly certified regime

2

7.0
6.5
6.0
5.5
5.0
4.5
4.0
3.5

40

30
Exact Neumann Poincaré cj(30) = μjj(30)
(j + 1)
Quadratic operator D(L − D) bound (c = 4)
π 2/2 ≈ 4.935 (4/π 2 reference)
Dirichlet-kernel bounds at j = 3, 4

7.5

0

5

10

15

20

Orthogonality order j (a ⟂ j 1)

25

30

−

Figure 1: (a) Normalized threshold n∗ (m)/m2 comparing Zhong’s 2⌈m/2⌉2 (→ 1/2), our exact
π
sharp Boolean-harmonic threshold ⌈csc2 ( 2m
)⌉ (→ 4/π 2 ), the exact k ≥ 3 harmonic ceiling
2
(→ 2/π ), and De Sa/Zhong’s counterexample barrier (→ 2/π 2 ). (b) Normalized discrete Neumann
path-Laplacian Poincaré constant cj (L) = µj (L)L2 /(j(j + 1)) at L = 30 compared against the
D(L − D) bound c = 4.
sπ
with eigenvalues λs = 4 sin2 ( 2L
), the squared projections onto v1 and v2 satisfy the exact
closed forms

p1 (L) :=
p2 (L) :=

π
)
6 cos2 ( 2L
96
|⟨v1 , x⟩|2
> 4
=
π
2
π
∥x∥2
)
L2 (L2 − 1) sin4 ( 2L

|⟨v2 , x2 − x2 ⟩|2
∥x2 − x2 ∥22

=

(L ≥ 2),

90 cos2 ( Lπ )
90
4 π > π4
2
2
(L − 1)(L − 4) sin ( L )
3

(4)
(L ≥ 3).

(5)

,v1 ⟩
3L +1
Furthermore, with w := x3 − c(L)x where c(L) := ⟨x
− 2 sin23( π ) , we have w ⊥ v1
4
⟨x,v1 ⟩ =
2

2L

2

3 ,w⟩|
and q3 (L) := |⟨v∥w∥
≥ 12 for all L ≥ 5 (limiting to 0.817039 . . . ). Consequently, for every
2
2
L ≥ 5,

µ3 (L) ≥ min (1 − p∗1 )λ1 + p∗1 λ3 , (1 − p∗2 )λ2 + p∗2 λ4 ,
(6)

∗
∗
∗
∗
µ5 (L) ≥ µ4 (L) ≥ min (1 − p1 )λ1 + 12 p1 (λ3 + λ5 ), (1 − p2 )λ2 + p2 λ4 ,
(7)

where p∗1 := π964 and p∗2 := π904 (with λ5 := 4 when L = 5). Asymptotically µ3 (L)L2 /12 ≥ 7.30
and µ4 (L)L2 /20 ≥ 7.44, versus the quadratic-operator bound 4.00.
Table 1 displays the concrete threshold reductions for m = 2, . . . , 16, all certified in zero-float
exact rational arithmetic. To make this paper completely self-contained, Section 2 presents full
proofs of the Chebyshev extraction, matrix SOS factorizations, Boolean harmonic decomposition,
and parity quadrature reduction without deferring any core lemma to unrefereed preprints.
Sections 3, 4, and 5 prove Theorems 1.2, 1.3, and 1.1, respectively. Section 6 establishes Theorem 6.1
(exact rational certificates for (4, 6), (4, 7), and (5, 5)) and summarizes our Lean 4.36.0 and zero-float
formal verification artifacts.

2

Self-Contained Boolean-Cube and Harmonic Reduction

Set Ei := n1 Ai ⪰ 0 for 1 ≤ i ≤ n, so that M :=
define the matrix-valued linear polynomial
B(z) :=

n
X

Pn

i=1 Ei ⪯ I. On the Boolean hypercube {0, 1}

0 ⪯ B(z) ⪯ M ⪯ I,

zi Ei ,

i=1

4

n,


Table 1: Exact Boolean-harmonic threshold comparison between Zhong [8] (2⌈m/2⌉2 ), our sharp
π
threshold ⌈csc2 ( 2m
)⌉ (Theorems 1.1–1.2), and De Sa/Zhong’s counterexample lower barrier
π
−1
⌊(1−cos m−1 ) ⌋ (m ≥ 5). Note that for m ≤ 3, the AM–GM inequality is already unconditionally
known for all n ≥ m [1, 2, 3]; the table compares the Boolean-harmonic framework thresholds.
m

2 3 4

5

6

7

8

9

10

11

12

13

14

15

16

Zhong 2⌈m/2⌉2

2 8 8 18 18 32 32 50 50 72 72 98 98 128 128
π
Sharp ⌈csc2 ( 2m
)⌉
2 4 7 11 15 21 27 34 41 50 59 69 80 92 105
Pool reduction
0 4 1
7
3 11
5 16
9 22 13 29 18 36
23
Counterexample barrier – – –
3
5
7 10 13 16 20 24 29 34 40
46

and set X(z) := I − 2B(z), so
1}n . For every subset S ⊆
Q −I ⪯ X(z) ⪯2 I for all z ∈ {0,
[n] := {1, . . . , n}, write zS := i∈S zi . Since zi = zi on {0, 1}n , every polynomial on {0, 1}n
reducesQuniquely to multilinear (square-free) form. Denote falling factorials by (a)0 := 1 and
(a)r := r−1
i=0 (a − i) for a ∈ R, r ∈ N.
Definition 2.1 (Analytic Vertex Functional νs ). For every real number s ∈ R, define the linear
functional νs on multilinear polynomials over {0, 1}n by
Z
(s)|S|
zS dνs (z) :=
(S ⊆ [n]).
(8)
(n)|S|
{0,1}n
When s ∈ {0, 1,
P. . . , n} is an integer, νs is the uniform probability measure on the Hamming slice
{z ∈ {0, 1}n : ni=1 zi = s}.
Let Tm (x) denote the degree-m Chebyshev polynomial of the first kind (Tm (cos θ) = cos(mθ)),
whose leading coefficient is 2m−1 for m ≥ 1. Hence Tm (1 − 2t) has leading coefficient (−1)m 22m−1 .
n
Lemma 2.2 (Chebyshev-Extrema Extraction Identity). Let m ≥ 1, tj := cos( jπ
m ), sj := 2 (1−tj ) =
jπ
1
1
n sin2 ( 2m ), and aj := (−1)j εj (0 ≤ j ≤ m), where ε0 = εm = 2m
and εj = m
for 1 ≤ j ≤ m − 1.
Then

m
0
0 ≤ r < m,
X
(sj )r
m nm (n − m)!
=
aj
(9)
(−1)

(n)r
r = m,
j=0
2m−1
2
n!
R
P
Pm
P
and hence Wm,n = j=0 aj {0,1}n Tm (X(z)) dνsj (z). Since j even εj = j odd εj = 12 ,
Z
X
X Z


I ∓ Wm,n =
εj
I ∓ Tm (X(z)) dνsj +
εj
I ± Tm (X(z)) dνsj . (10)
j even

{0,1}n

j odd

{0,1}n

jπ
Proof. For any p ∈ Pm (R), Lagrange interpolation at the m + 1 distinct extrema
Qmtj = cos( m )
of Tm (t) gives the leading coefficient via the divided difference: with ω(t) := j=0 (t − tj ) =
′
21−m (t2 −1)Um−1 (t), one computes ω ′ (tj ) = 21−m (t2j −1)Um−1
(tj ) = 21−m m(−1)j for 1 ≤ j ≤ m−1
2
′
(using (t − 1)Um−1 (t) = mTm (t) − tUm−1 (t) and Um−1 (tj ) = 0) and ω ′ (t0 ) = 21−m · 2m, ω ′ (tm ) =
Pm
P
p(tj )
m−1
j
21−m · 2m(−1)m . Hence the coefficient of tm in p(t) is m
j=0 ω ′ (tj ) = 2
j=0 (−1) εj p(tj ).
r
Applying this to the degree-r polynomial pr (t) := (n(1−t)/2)
, whose leading coefficient is 0 for
(n)r
m

r < m and (−n/2)
for r = m, immediately yields (9).
(n)m
P
P
Expanding Tm (I − 2B(z)) = m
r=0
|S|=r zS CS into multilinear form, for |S| = m the sole
m
2m−1
contribution comes from (−1) 2
B(z)m , so
X
C{i1 ,...,im } = (−1)m 22m−1
Eiσ(1) · · · Eiσ(m) .
σ∈Sym(m)
m nm (n−m)!
P
Integrating against j aj νsj annihilates all r < m and multiplies
the P
r = m sum by (−1)
,
n!
P
P22m−1
yielding Wm,n . Finally, evaluating (9) at r = 0 gives j even εj = j odd εj , while m
ε
=
1
j=0 j
gives both equal to 12 , which directly yields (10).

5


Lemma 2.3 (Chebyshev Matrix Sum-of-Squares Factorizations). Let d = ⌈m/2⌉. For z ∈ {0, 1}n
and X = I − 2B(z), there exist matrix-valued multilinear polynomials Fm,+ (z) and Fm,− (z) of
degree at most d in z such that
I + Tm (X) = Fm,+ (z) Fm,+ (z)∗ ,

I − Tm (X) = Fm,− (z) Fm,− (z)∗ .

Proof. Let Ur , Vr , Wr denote the Chebyshev polynomials of the second, third, and fourth kinds
sin((r+1/2)θ)
(Ur (cos θ) = sin((r+1)θ)
, Vr (cos θ) = cos((r+1/2)θ)
sin θ
cos(θ/2) , Wr (cos θ) =
sin(θ/2) ). By the universal
polynomial identities (verified in Lean 4.36.0 in cheb even plus sos, cheb even minus sos,
cheb odd plus sos, and cheb odd minus sos):
1 + T2r (x) = 2 Tr (x)2 ,

1 + T2r+1 (x) = (1 + x) Vr (x)2 ,

1 − T2r (x) = 2(1 − x2 ) Ur−1 (x)2 ,

1 − T2r+1 (x) = (1 − x) Wr (x)2 ,

√

1−x 2
where 2(1 − x2 ) = 8 1−x
2 Tr (X) has degree r = d. For
2 − ( 2 ) . For m = 2r, F2r,+ (z) =
1/2

1/2

I − T2r (X) = 8Ur−1 (X)(B − B 2 )Ur−1 (X), set R := (E1 , . . . , En ) ∈ CD×nD and Z(z) :=
diag(z1 ID , . . . , zn ID ). Since RR∗ = M ⪯ ID , we have R∗ R ⪯ InD , so Q := (InD − R∗ R)1/2 is well
n
∗
2
∗
∗
defined. Using Z 2 = Z on {0, 1}
√ , we have B = RZR and B − B = RZ(InD − R R)ZR =
∗
(RZQ)(RZQ) , so F2r,− (z) = 2 2 U
(X)RZ(z)Q has degree ≤ (r − P
1) + 1 = r = d.
Pr−1
n
2
For m = 2r+1, 1−X = 2B = 2 i=1 zi Ei and 1+X = 2(I −B) = 2 ni=1 (1−zi )2 Ei +2(I −M )
(using zi2 = zi and (1 − zi )2 = 1 − zi ). Setting H := (I − M )1/2 , the block rows
F2r+1,− (z) :=
F2r+1,+ (z) :=

√
√


1/2
2 Wr (X)z1 E1 , . . . , Wr (X)zn En1/2 ,
1/2

2 Vr (X)(1 − z1 )E1 , . . . , Vr (X)(1 − zn )En1/2 , Vr (X)H


have degree at most r + 1 = d and satisfy I ± T2r+1 (X) = F2r+1,± (z)F2r+1,± (z)∗ .
Next, we give a complete, self-contained proof of the Boolean harmonic decomposition
on
Pn
n
{0, 1} (cf. Grigoriev [6] and Filmus
[7]). Define the Hamming-weight function Z(z) :=P i=1 zi and
P
the Boolean Laplacian ∆ := ni=1 ∂zi acting P
on multilinear polynomials (i.e. ∆zS = i∈S zS\{i} ).
A homogeneous multilinear polynomial h = |S|=k cS zS is harmonic if ∆h = 0.
Lemma 2.4 (Self-Contained Boolean Harmonic Decomposition). Let 2d ≤ n and s ∈ R. For
every complex multilinear
polynomial f (z) of
degree at most d on {0, 1}n , there exists a harmonic
P
P
surrogate f˜(z) = dk=0 hk (z) with hk (z) = |S|=k cS (s)zS , ∆hk = 0, and each cS (s) a polynomial
in s of degree at most d − |S|, such that
Z

2

Z

|f (z)| dνs (z) =
{0,1}n

|f˜(z)|2 dνs (z) =

{0,1}n

d
X
(s)k (n − s)k X
k=0

(n)2k

|cS (s)|2 .

(11)

|S|=k

Proof. We establish three elementary claims.
R
Claim 1 (Annihilation of (Z − s)). For every multilinear polynomial g on {0, 1}n , (Z −
s)g(z) dνs = P
0. By linearity it suffices to check g = zS with |S| = r: since zi2 = zi , we have
ZzS = rzS + i∈S
/ zS∪{i} , so
Z
(Z − s)zS dνs = (r − s)


(s)r
(s)r+1
(s)r
+ (n − r)
=
(r − s) + (s − r) = 0.
(n)r
(n)r+1
(n)r

Claim 2 (Commutator and harmonic decomposition). On {0, 1}n , for any |S| = j we have
XX
∆(ZzS ) = j ∆zS + (n − j)zS +
z(S\{r})∪{i} ,
i∈S
/ r∈S

6


P
P
while Z(∆zS ) = (j − 1)∆zS + jzS + r∈S i∈S
/ z(S\{r})∪{i} . Subtracting yields the exact commutator
∆(ZzS ) − (Z + 1)∆zS = (n − 2j)zS .
Let Mj be the space of homogeneous multilinear polynomials of degree
j and Hj := ker(∆|Mj ).
P
For 2j ≤ n, let U : Mj−1 → Mj be the raising operator U (zT ) := i∈T
z
T ∪{i} = (Z − (j − 1))zT .
/
The commutator gives ∆U (g) = (n − 2j + 2)g + U ∆(g) on Mj−1 . By induction on j ≤ n/2, ∆U
is positive definite on Mj−1 (its eigenvalues on U r Hj−1−r are (r + 1)(n − 2j + 2 + r) > 0 since
n ≥ 2j), so Mj = Hj ⊕ U (Mj−1 ). Since U (g) = (Z − s)g + (s − j + 1)g, iterating downward
P
from degree d writes any f of degree ≤ d uniquely as f (z) = dk=0 hk (z) + (Z − s)q(z), where
P
hk ∈ Hk has coefficients
cS (s) polynomial
in s of degree ≤ d − k. Setting f˜ := dk=0 hk , Claim 1
R
R
immediately yields |f |2 dνs = |f˜|2 dνs (as |f |2 − |f˜|2 is a multiple of Z P
− s).
Claim
|S|=k cS zS ∈ Hk and
P 3 (Harmonic orthogonality and norm formula). Let hk =
hl = |T |=l dT zT ∈ Hl with k ≤ l ≤ d. For any fixed S with |S| = k and any subset A ⊆ S, the
P
harmonicity ∆hl = 0 implies T ⊇A,|T |=l dT = 0 whenever |A| < l (since ∆l−|A| hl = 0 forces the
sum of dT over all T ⊇ A to vanish). Expanding by inclusion–exclusion over R = S ∩ T gives
Z
X X
X
X
X
(s)k+l−|S∩T |
cS dT
hk hl dνs =
cS
αk,l (|A|)
dT ,
=
(n)k+l−|S∩T |
|S|=k |T |=l

where αk,l (a) :=

|S|=k


a−r a (s)k+l−r .
r=0 (−1)
r (n)k+l−r

Pa

A⊆S

|T |=l
T ⊇A

If k < l, then |A| ≤ k < l for every A ⊆ S, so every

R

inner sum vanishes and hk hl dνs = 0. If k = l, only A = S (with |A| = k) survives, yielding
R
P
(s)
(s)k (s−k)k−r
· (n−k)k−r and substituting j = k − r, the
|hk |2 dνs = αk,k (k) |S|=k |cS |2 . Writing (n)2k−r
= (n)
2k−r
k
Chu–Vandermonde identity gives
 
k
(s)k (n − s)k
(s)k (n − s)k
(s)k X
j k (s − k)j
=
·
=
.
αk,k (k) =
(−1)
(n)k
(n)k (n − k)k
(n)2k
j (n − k)j
j=0

Lemma 2.5 (Parity Quadrature and Laurent Reduction). For m ≥ 2, d = ⌈m/2⌉, n ≥ 2d, and
η ∈ {+1, −1}, define the parity quadrature rules
Q+1 (f ) := 2

m
X

εj f (tj ),

Q−1 (f ) := 2

j=0, j even

m
X

εj f (tj ),

j=0, j odd

and set βl := 4l(n−l)
(0 ≤ l ≤ d − 1) and Φk (t) :=
n2

Qk−1

2
l=0 (1 − t − βl ). Then:

(a) If Qη (Φk |p|2 ) ≥ 0 for every 0 ≤ k ≤ d, every η ∈ {+1, −1}, and every p ∈ Pd−k (C), then
−I ⪯ Wm,n ⪯ I.
2

−1

2

−1

(b) Writing t = ω+ω
, u(ω) := 1 − t2 = − (ω4ω−1)
, and G(ω) := f ( ω+ω
)=
2
2
2
1 P
any f ∈ P2d , we have Qη (f ) = m ωm =η G(ω) = g0 + η(gm + g−m ).

P2d

j=−2d gj ω

j for

−1

(c) For any p ∈ Pd−k , set Y (ω) := p( ω+ω
), Pj (ω) := (ω 2 − 1)j ω d−k Y (ω), and rj := Pj mod
2
m
(ω − η) (of degree ≤ m − 1). Then Hj (Y ) := Qη (uj Y Y ♯ ) = 4−j ∥rj ∥2coeff , with rj = Pj for
Pdeg(q)−τ
all 1 ≤ j ≤ k − 1 and 4−k ∥Pk ∥2coeff,2 ≤ Hk (Y ), where ∥q∥2coeff,τ := l=τ
|cl |2 omits the
τ lowest and τ highest terms.
Proof. For (a), substitute Lemma 2.3 into (10) for any vector v ∈ CD , apply Lemma 2.4 to each
scalar coordinate of Fm,± (z)∗ v, and use the elementary algebraic factorization

k−1
( n2 (1 − t))k ( n2 (1 + t))k
(n2 /4)k Y
4l(n − l)
(n2 /4)k
2
=
1−t −
=
Φk (t),
(n)2k
(n)2k
n2
(n)2k
l=0

7


2

k

where (n(n)/4)
> 0 for n ≥ 2d. Since cS (s) has degree ≤ d−k in s = n2 (1−t), each p(t) := cS ( n2 (1−t))
2k
lies in Pd−k , giving ⟨v, (I ∓ Wm,n )v⟩ ≥ 0.
For (b), the roots of ω m = η are ω = e±ijπ/m with j even (η = +1) or j odd (η = −1);
1
boundary nodes j ∈ {0, m} occur P
once (weight m
= 2εj ) and interior nodes occur as conjugate
2
1
j
pairs (weight m = 2εj ). Since m ωm =η ω equals 1 if j = 0, η if j = ±m, and 0 for all other
|j| < 2m (note 2d ≤ m + 1 < 2m for m ≥ 2), Qη (f ) = g0 + η(gm + g−m ).
P
For (c), uj Y Y ♯ = 4−j Pj Pj♯ on |ω| = 1 (where P ♯ (ω) := l cl ω −l ). On {ω m = η}, Pj = rj
with deg(rj ) ≤ m − 1, so rj rj♯ has exponents strictly inside [−(m − 1), m − 1] and part (b) gives
Hj (Y ) = 4−j [ω 0 ](rj rj♯ ) = 4−j ∥rj ∥2coeff . For j ≤ k − 1, deg(Pj ) ≤ 2(d − k + j) ≤ 2d − 2 < m,
so rj = Pj . For j = k, deg(Pk ) ≤ 2d ∈ {m, m + 1}, so reducing modulo ω m − η modifies only
the coefficients of ω 0 , ω 1 (folded from ω 2d−1 , ω 2d ), leaving all interior coefficients c2 , . . . , c2d−2
untouched; hence ∥Pk ∥2coeff,2 ≤ ∥rk ∥2coeff .

3

Chebyshev Measure Rigidity and Exact k = 2 Barrier

π
We now prove Theorem 1.2, showing that csc2 ( 2m
) is the exact, unimprovable threshold of the
Boolean-harmonic framework.

Proof of Theorem 1.2. (a) Measure rigidity. Suppose F ∈ PmR(R) satisfies ∥F ∥[0,1] ≤ 1 and
n
µ
R = µ+ − µ− is a signed Borel measure on [0, n] with µ± ≥ 0, 0 d(µ+ + µ− ) = 1, such that
F (B(z)) dµ(s) = Wm,n for all PSD tuples. Let C =
̸ 0 be the leading coefficient of F (t). Matching
the coefficient of every multilinear monomial zS (0 ≤ |S| ≤ m) forces
Z n
Z n
(s)r
(s)m
nm (n − m)!
dµ(s) = 0 (0 ≤ r < m),
C
dµ(s) =
.
n!
0 (n)r
0 (n)m
Under the affine change of variable t = 1 − 2s/n ∈ [−1, 1], define the pushforward measures µ̃± on
−m C and which
[−1, 1] and F̃ (t) := F ( 1−t
2 ) ∈RPm ([−1, 1]), whose leading coefficient is C̃ = (−2)
1 r
satisfies ∥F̃ ∥[−1,1] ≤ 1. Since −1 t d(µ̃+ − µ̃− )(t) = 0 for 0 ≤ r < m, we have
Z 1

Z 1
F̃ (t) d(µ̃+ − µ̃− )(t) ≤

1 =
−1

Z 1
|F̃ (t)| d(µ̃+ + µ̃− )(t) ≤

−1

d(µ̃+ + µ̃− )(t) = 1.

(12)

−1

Furthermore, among all degree-m polynomials bounded by 1 on [−1, 1], Chebyshev’s equioscillation
theorem asserts that |C̃| ≤ 2m−1 , with equality if and only if F̃ (t) = ±Tm (t). Conversely, since
R1
R
2m−1 1
2m−1
(t)
d(µ̃
−
µ̃
)
=
and |Tm (t)| ≤ 1 on [−1, 1], the TV-1
T
m
+
−
−1 F̃ (t) d(µ̃+ − µ̃− ) = C̃
−1
C̃
m−1

condition forces 2 |C̃| ≤ 1, i.e. |C̃| ≥ 2m−1 . Combining the two bounds yields |C̃| = 2m−1 and
F̃ = ±Tm . Equality in (12) then forces µ̃+ to be supported solely on {t ∈ [−1, 1] : F̃ (t) = +1} and
µ̃− solely on {t ∈ [−1, 1] : F̃ (t) = −1}, which together constitute the
P m + 1r distinct Chebyshev
1−m (0 ≤
extrema {t0 , . . . , tm }. Because the Vandermonde moment system m
j=0 aj tj = δr,m · 2
r ≤ m) is nonsingular, the weights aj = (−1)j εj are uniquely determined.
π
2
π
(b) Exact k = 2 failure. Let m ≥ 4 and 2d ≤ n < csc2 ( 2m
) = 1−cos(π/m)
. Set c := cos( m
)>
0. The algebraic factorization (formally verified in Lean 4.36.0 in k2 threshold factorization)


n2 (1 − c2 ) − 4(n − 1) = n(1 − c) − 2 n(1 + c) − 2
(13)
π
shows that since n(1 − c) < 2 and n(1 + c) ≥ 4(1 + c) > 2, we have n2 sin2 ( m
) < 4(n − 1), i.e.

4(n−1)
2 π
2 π
2 π
β1 = n2 > sin ( m ). Consequently, Φ2 (t1 ) = sin ( m ) sin ( m ) − β1 < 0.
Now count the odd indices Jodd := {1 ≤ j ≤ m : j odd}: there are exactly d = ⌈m/2⌉ of
them, and the excluded set Em in (3) satisfies Em ⊆ Jodd and |Em | = 2 (as m ≥ 4). Hence
deg(p∗ ) = |Jodd \ Em | = d − 2, so p∗ ∈ Pd−2 , and p∗ (tj ) = 0 for every j ∈ Jodd \ Em .

8


 If m is even, Em = {1, m − 1}, where tm−1 = −t1 , Φ2 (tm−1 ) = Φ2 (t1 ) < 0, and |p∗ (tm−1 )| =
|p∗ (t1 )| > 0 (since the zeros of p∗ are distinct from ±t1 ). Thus

Q−1 (Φ2 |p∗ |2 ) =

4
Φ2 (t1 ) |p∗ (t1 )|2 < 0.
m

 If m is odd, Em = {1, m}, where tm = −1 has 1 − t2m = 0, so Φ2 (tm ) = 0, while p∗ (t1 ) ̸= 0.
Thus
2
Q−1 (Φ2 |p∗ |2 ) =
Φ2 (t1 ) |p∗ (t1 )|2 < 0.
m

In both parities Q−1 (Φ2 |p∗ |2 ) < 0, proving Theorem 1.2.

4

Discrete Neumann Path-Laplacian Poincaré Hierarchy

We now prove Theorem 1.3. All spectral bounds follow from elementary finite-dimensional linear
algebra and derivatives of the Dirichlet kernel.
P
r
Proof of Theorem 1.3. (a) Neumann path-Laplacian identification. Write φ(u) = L−1
r=0 ar u .
PL−1
Multiplying by (u − 1) gives (u − 1)φ(u) = −a0 + r=1 (ar−1 − ar )ur + aL−1 uL . Dropping the
endpoints r = 0 and r = L yields
∥(u − 1)φ∥2coeff,1

=

L−1
X

|ar − ar−1 |2 = ⟨a, LNeu (L)a⟩,

r=1

where LNeu (L) is the L×L tridiagonal Neumann path-graph Laplacian (verified for arbitrary lists in
Lean 4.36.0 in neumann laplacian identity). Moreover, φ ∈ Vj = span{(u−1)j , . . . , (u−1)L−1 }
P
if and only if (u − 1)j | φ(u), i.e. φ(p) (1) = 0 for 0 ≤ p ≤ j − 1. Since φ(p) (1) = L−1
r=0 (r)p ar and
j−1
{(r)p }p=0 spans Pj−1 , we have φ ∈ Vj ⇐⇒ a ⊥ Pj−1 .
(b) Exact µ1 (L) and µq
2 (L). The orthonormal DCT-II eigenvectors of LNeu (L) are v0 (r) =
L−1/2 (λ0 = 0) and vs (r) =

sπ(r+1/2)
sπ
2
) with eigenvalues λs = 4 sin2 ( 2L
) (1 ≤ s ≤ L − 1).
L cos(
L

π
 For j = 1, a ⊥ P0 = span{v0 }, so Courant–Fischer gives µ1 (L) = λ1 = 4 sin2 ( 2L
) exactly.

 For j = 2 (L ≥ 3), LNeu (L) commutes with the reflection r 7→ L − 1 − r, decomposing CL
into even modes (s even) and odd modes (s odd). Write a = aeven + aodd ; since xr = r − L−1
2
is odd and 1 is even, a ⊥ {1, x} ⇐⇒ aeven ⊥ 1 and aodd ⊥ x. On the even subspace,
v2 ⊥ {1, x} attains λ2 = 4 sin2 ( Lπ ), so µ2 (L) ≤ λ2 and ⟨aeven , LNeu aeven ⟩ ≥ λ2 ∥aeven ∥22 . On
2
the odd subspace, using (4) proved below, any unit aodd
P ⊥ x satisfies |⟨aodd , v1 ⟩| ≤ 1 − p1 (L)
(by Cauchy–Schwarz on 0 = ⟨aodd , x⟩ = α1 ⟨v1 , x⟩ + s≥3 odd αs ⟨vs , x⟩), so

⟨aodd , LNeu aodd ⟩ ≥ (1 − p∗1 )λ1 + p∗1 λ3 .
At L = 3, the only odd mode is v1 (parallel to x), so aodd = 0 and µ2 (3) = λ2 = 3. For L√≥ 4,
2
p∗1 = π964 > 0.985, and λλ32 = sinsin(3π/(2L))
> 1.7 (for L = 4, sin2 (3π/8)/ sin2 (π/4) = 1 + 22 >
2 (π/L)
1.7, increasing toward 94 ), whence p∗1 λ3 > 1.67λ2 > λ2 . Therefore µ2 (L) = λ2 = 4 sin2 ( Lπ ) for
every L ≥ 3.
(c) Dirichlet-kernel identities and j = 3, 4 bounds. Define the Dirichlet kernel
f (θ) :=

L−1
X
r=0

cos(xr θ) =

sin(Lθ/2)
,
sin(θ/2)

9

xr = r −

L−1
.
2


sπ(r+1/2)
sπ
Because sπ(r+1/2)
= sπ
) = −(−1)(s−1)/2 sin(xr sπ
L
2 + xr L , we have cos(
L
L ) for odd s, and
sπ
s/2
(−1) cos(xr L ) for even s. Differentiating f (θ) once, twice, and three times gives

f ′ (θ) = −

L−1
X

f ′′ (θ) = −

xr sin(xr θ),

r=0

L−1
X

f ′′′ (θ) =

x2r cos(xr θ),

r=0

L−1
X

x3r sin(xr θ).

r=0

sπ
Evaluating derivatives of sin(Lθ/2)
sin(θ/2) at θ = 2u where Lu = 2 yields:
π
, sin(Lu1 ) = 1, cos(Lu1 ) = 0):
 At s = 1 (u1 = 2L

cos u1
,
2 sin2 u1
(3L2 sin2 u1 + sin2 u1 − 6) cos u1
⟨x3 , cos1 ⟩ = −f ′′′ (2u1 ) = −
.
8 sin4 u1
⟨x, cos1 ⟩ = f ′ (2u1 ) = −

π
 At s = 2 (u2 = L
, sin(Lu2 ) = 0, cos(Lu2 ) = −1):

⟨x2 , cos2 ⟩ = f ′′ (2u2 ) =

L cos u2
.
2 sin2 u2

3π
, sin(Lu3 ) = −1, cos(Lu3 ) = 0):
 At s = 3 (u3 = 2L

cos u3
,
2 sin2 u3
(3L2 sin2 u3 + sin2 u3 − 6) cos u3
⟨x3 , cos3 ⟩ = f ′′′ (2u3 ) = −
.
8 sin4 u3
⟨x, cos3 ⟩ = −f ′ (2u3 ) = −

2

2

2

−4)
Combining these with the exact discrete power sums ∥x∥22 = L(L12−1) and ∥x2 −x2 ∥22 = L(L −1)(L
180
establishes the equalities in (4) and (5). To prove the strict lower bounds in (4)–(5), we claim
that for every u ∈ (0, π3 ],


u2 u4
cos2 u
1
−
.
(14)
> 4 1−
u
3
9
sin4 u

Indeed, multiplying through by u4 sin4 u and substituting t := sinu u , inequality (14) is equivalent
4
2
2
to g(t2 ) < 0, where g(y) := (1 − u3 − u9 )y 2 + u2 y − 1. For u ∈ (0, π3 ], u2 ≤ π9 < 1.10, so
2
4
1 − u3 − u9 > 0.49 > 0 and g is strictly increasing on [0, 1]. By the alternating Taylor series
2
4
sin2 u
= 1−cos(2u)
≤ 1 − u3 + 2u
45 =: y0 , direct polynomial expansion gives
u2
2u2


u2 7u4 16u6
4u8
1
g(y0 ) = u − +
−
+
−
.
45 45 675 6075 18225
4

4

6

4

1
16u
47u
2
If 0 < u2 ≤ 1, then − 45
(1 − u2 ) ≤ 0 and − 7u
675 + 6075 ≤ − 6075 < 0, so g(y0 ) < 0. If 1 < u ≤
2
2
2
π
1
u
4 63−16u < − 45.4 < −0.0074, so again g(y ) < 0.
0
9 < 1.10, then − 45 + 45 < 0.0023, whereas −u
6075
6075
π
Hence g(t2 ) ≤ g(y0 ) < 0, proving (14). Applying (14) at u1 = 2L
≤ π4 (L ≥ 2) yields
2

4

π
π
L2 1 − 12L
p1 (L)
2 − 144L4
>
96/π 4
L2 − 1


> 1

since

π2
π4
+
< 0.8225 + 0.1692 = 0.9917 < 1.
12 576

Applying (14) at u2 = Lπ ≤ π3 (L ≥ 3) yields

π2
π4
L4 1 − 3L
p2 (L)
2 − 9L4
>
> 1
90/π 4
(L2 − 1)(L2 − 4)


π2
π4
since 9 5 −
> 15.39 > 14.83 > 4 + .
3
9
10


This proves (4) and (5) for all L.
For j = 3, any unit vector a ⊥ {1, x, x2 } splits as aeven ⊥ {1, x2 − x2 } and aodd ⊥ x, giving
|α1 |2 ≤ (1 − p1 (L))∥aodd ∥22 and |α2 |2 ≤ (1 − p2 (L))∥aeven ∥22 by Cauchy–Schwarz, which yields (6).
For j = 4 (L ≥ 5), aeven ⊥ {1, x2 − x2 } already satisfies the same even bound. On the odd
3 ,v ⟩
2
3
1
subspace, aodd ⊥ {x, x3 }, so aodd ⊥ w := x3 − c(L)x with c(L) = ⟨x
= 3L 4+1 − 2 sin2 (π/(2L))
.
⟨x,v
1⟩
P
Since ⟨w, v1 ⟩ = 0, expanding 0 = ⟨aodd , w⟩ = α3 ⟨v3 , w⟩ + s≥5 odd αs ⟨vs , w⟩ and applying Cauchy–
Schwarz yields
X
1 − q3 (L)
|α3 |2 ≤
S5 ,
S5 :=
|αs |2 .
q3 (L)
s≥5 odd

Hence S5 ≥ q3 (L)(|α3 |2 + S5 ) = q3 (L)(∥aodd ∥22 − |α1 |2 ). Because λ1 < λ3 < λ5 and |α1 |2 ≤
(1 − p∗1 )∥aodd ∥22 , minimizing λ1 |α1 |2 + λ3 |α3 |2 + λ5 S5 yields
⟨aodd , LNeu aodd ⟩ ≥


(1 − p∗1 )λ1 + (1 − q3 (L))p∗1 λ3 + q3 (L)p∗1 λ5 ∥aodd ∥22 .

It remains to verify q3 (L) ≥ 12 for all L ≥ 5. For L = 5, C5 has only two odd modes (v1 , v3 ), so
w ⊥ v1 implies w ∥ v3 and q3 (5) = 1. For 6 ≤ L ≤ 9, exact rational brackets give q3 (L) ≥ 0.88 > 21 .
π
3π
π
≤ 20
and u3 = 2L
≤ 3π
For L ≥ 10, we use u1 = 2L
20 :
u2

1. From u21 (1 − 31 ) ≤ sin2 u1 ≤ u21 , we obtain c(L)
∈ [0.139, 0.143] (around 34 − π62 ≈ 0.14207).
L2
P 2 L(L2 −1) P 4 L(L2 −1)(3L2 −7)
P 6 L(L2 −1)(3L4 −18L2 +31)
2. Using
xr =
,
xr =
, and
xr =
, for L ≥ 10
12
240
1344
4 −18L2 +31
7
3L2 −7
3
3
we have 1 − L12 ≥ 0.99, 3L 1344L
,
and
(1
−
).
Hence
for γ :=
<
≥
4
1344
240
300
240L2
2
c(L)/L ∈ [0.139, 0.143], the convex quadratic


3
3γ
7
γ2
∥w∥22
≤
−
(0.99)
1
−
+
< 0.000483
L7
1344 120
300
12
(attaining its maximum on [0.139, 0.143] at γ = 0.139).
3. Meanwhile,
|⟨w, cos3 ⟩|
cos u3
=
(3 − 4γ)L2 sin2 u3 + sin2 u3 − 6 .
4
L
8L4 sin4 u3
u2

cos u3
1
2
2
2
3
For L ≥ 10, u3 ≤ 3π
20 < 0.4713, so sin u3 ≥ u3 (1 − 3 ) > 0.925 u3 and sin4 u > u4
3

2

2

4

3

u 4
(since cos u > 1 − u2 > (1 − u6 + 120
) ≥ ( sinu u )4 on (0, 0.5]). With γ ≤ 0.143, (3 −
2
43.8
3 ⟩|
4γ)L2 sin2 u3 − 6 ≥ (2.428)(0.925)( 9π4 ) − 6 > 43.8, giving |⟨w,cos
> 8(3π/2)
4 > 0.01110,
L4
2

1
3⟩
hence 2⟨w,cos
> 0.000246 and q3 (L) > 0.000246
0.000483 > 0.509 > 2 .
L7

Substituting q3 (L) ≥ 12 yields (7), and µ5 (L) ≥ µ4 (L) follows immediately from V5 ⊂ V4 .

5

Proof of Theorem 1.1

π
By Lemma 2.5(a), it suffices to prove Qη (Φk |p|2 ) ≥ 0 for all m ≥ 2, n ≥ csc2 ( 2m
), 0 ≤ k ≤ d =
⌈m/2⌉, η ∈ {±1}, and p ∈ Pd−k .

5.1

Pointwise Positivity for k ∈ {0, 1, 2}

For k = 0, Φ0 ≡ 1 ≥ 0. For k = 1, Φ1 (t) = 1 − t2 = sin2 θ ≥ 0. For k = 2, Φ2 (tj ) =
2 jπ
2 jπ
sin2 ( jπ
m )(sin ( m ) − β1 ) vanishes at j ∈ {0, m}, while for every 1 ≤ j ≤ m − 1 we have sin ( m ) ≥
π
2
sin2 ( m
). By (13) (verified in Lean 4.36.0 in k2 threshold sufficient), n ≥ 1−cos(π/m)
implies
π
π
π
n(1 − cos m
) ≥ 2 and n(1 + cos m
) ≥ 2, hence β1 = 4(n−1)
≤ sin2 ( m
). Thus Φ2 (tj ) ≥ 0 pointwise
n2
2
at every quadrature node, so Qη (Φ2 |p| ) ≥ 0 unconditionally.

11


5.2

Three Structural Lemmas for k ≥ 3

P
l
k−l , where S := e (β , . . . , β
For 3 ≤ k ≤ d, expand Φk (ω) = uk + k−1
l
l 1
k−1 ) is the l-th
l=1 (−1) Sl u
4j(n−j)
elementary symmetric polynomial in βj = n2 (1 ≤ j ≤ k − 1). Then
Qη (Φk Y Y ♯ ) = Hk − S1 Hk−1 + S2 Hk−2 − S3 Hk−3
⌊(k−2)/2⌋

+

X


S2r Hk−2r − S2r+1 Hk−2r−1 + R, (15)

r=2

where Hj := Hj (Y ) = Qη (uj Y Y ♯ ) ≥ 0, the sum over r is empty when k ≤ 5, and the remainder
R equals Sk−1 H1 ≥ 0 if k ≥ 5 is odd and R = 0 if k = 3 or k is even (when k = 3, S3 = 0 and the
final term is already S2 H1 ).
Lemma 5.1 (Iterative Coefficient-Norm and Neumann-Laplacian Bounds). For every 1 ≤ j ≤ k−1,
every p ∈ Pd−k , and any lower bound µlb
k−j (L) ≤ µk−j (L) that is nonincreasing in L,
!
(d − j + 1)2
4
Hk−j+1 .
(16)
Hk−j ≤ min
,
(k − j)(k − j + 1) µlb
k−j (d − j + 1)
Proof. Decompose Ps (ω) = As (ω 2 ) + ωBs (ω 2 ) (s := k − j), so deg(As ) ≤ d − j, deg(Bs ) ≤ d − j − 1,
As+1 (u) = (u−1)As (u), Bs+1 (u) = (u−1)Bs (u), and ∥Ps ∥2coeff = ∥As ∥2coeff +∥Bs ∥2coeff . Set L := d−
π
j + 1, so As ∈ Vs (L) and Bs ∈ Vs (L − 1). Note that µ1 (L) = 4 sin2 ( 2L
), µ2 (L) = 4 sin2 ( Lπ ), and the
rπ
explicit lower bounds (6)–(7) are strictly decreasing in L since every λr (L) = 4 sin2 ( 2L
) decreases
1
1
2
2
2
in L. By Theorem 1.3(a), ∥As ∥coeff ≤ µlb (L) ∥As+1 ∥coeff,1 and ∥Bs ∥coeff ≤ µlb (L−1) ∥Bs+1 ∥2coeff,1 ≤
1
µlb
s (L)

∥Bs+1 ∥2coeff,1 .

s

s

d
For the first entry in (16), let D := u du
on Hcoeff (self-adjoint with Dur = rur ) and define
♯
Hop φ := (u − 1) D(L − D)(u − 1)φ, where (u − 1)♯ = u−1 − 1 = −u−1 (u − 1). Since D(u − 1)l+1 =
(l + 1)u(u − 1)l and D2 (u − 1)l+1 = (l + 1)u(u − 1)l + (l + 1)lu2 (u − 1)l−1 , writing u = 1 + (u − 1)
gives


D(L − D)(u − 1)l+1 = (l + 1)u(u − 1)l−1 (L − 1)(u − 1) − l(1 + (u − 1))


= (l + 1)u(u − 1)l−1 (L − l − 1)(u − 1) − l .

Multiplying by (u − 1)♯ = −u−1 (u − 1) cancels u identically and produces
Hop (u − 1)l = l(l + 1)(u − 1)l − (l + 1)(L − l − 1)(u − 1)l+1

(s ≤ l ≤ L − 1),

with the (l + 1)-st term vanishing at l = L − 1. Thus Hop is self-adjoint, preserves Vs (L), and is
L−1
triangular in the basis {(u − 1)l }l=s
with eigenvalues {l(l + 1)}L−1
l=s . Therefore
s(s + 1)∥φ∥2coeff ≤ ⟨φ, Hop φ⟩coeff = ⟨(u − 1)φ, D(L − D)(u − 1)φ⟩coeff ≤

L2
∥(u − 1)φ∥2coeff,1 ,
4
2

because the eigenvalues r(L − r) of D(L − D) vanish at r ∈ {0, L} and satisfy r(L − r) ≤ L4 for
1 ≤ r ≤ L − 1. Combining the even and odd parts gives


L2
4
−s
2
4 ∥Ps ∥coeff ≤ min
,
4−(s+1) ∥Ps+1 ∥2coeff,2 .
s(s + 1) µlb
s (L)
Applying Lemma 2.5(c) (4−k ∥Pk ∥2coeff,2 ≤ Hk for j = 1; 4−(s+1) ∥Ps+1 ∥2coeff,2 ≤ Hs+1 for j ≥ 2)
yields (16).
Lemma 5.2 (Newton–Maclaurin Tail Compression and Exact S2 /S12 Identity). Let 3 ≤ k ≤ d
π
and n ≥ csc2 ( 2m
). Then:
12


(a) Exact S1 : S1 = 2k(k−1)
1 − 2k−1
n
3n .
(b) Exact S2 /S12 lower bound:

S2
(k − 2)(3k − 1)
>
.
2
6k(k − 1)
S1

(17)

(c) Newton–Maclaurin ratio compression: for every 1 ≤ l ≤ k − 2,
S1 (d − l)2
2k
(d − l)2
Sl+1 Hk−l−1
≤ ρl :=
≤
·
.
Sl Hk−l
(l + 1)(k − 1)(k − l)
(l + 1)(k − l)
n

(18)

In particular, for every even l ≥ 4 with l ≤ k − 2, we have ρl < 0.75 < 1, so every tail pair
S2r Hk−2r − S2r+1 Hk−2r−1 (r ≥ 2) in (15) is nonnegative.
P
Pk−1 2 (k−1)k(2k−1)
k(k−1)
j =
Proof. Part (a) follows immediately from k−1
and j=1
.
j=1 j =
2
6
Pk−1
Pk−1
4
2
2
2
2
For (b), write βj = n2 (nj − j ), B1 := j=1 (nj − j ), B2 := j=1 (nj − j ) , and Pr :=
Pk−1 r
P 2
2(2k−1)
P2
B2
1
2
βj ), inequality (17) is equivalent to B
2 < P 2 = 3k(k−1) , i.e.
j=1 j . Since S2 = 2 (S1 −
1

1

B12 P2 − B2 P12 > 0. Expanding via the standard closed forms for P1 , P2 , P3 , P4 produces the exact
polynomial identity (formally verified in Lean 4.36.0 in exact S2 lower bound identity and
exact S2 lower bound nonneg):

1080 B12 P2 − B2 P12 = k 3 (k − 1)3 (k − 2)(k + 1)(15n − 14k + 7) > 0
(∀ k ≥ 3, n ≥ k). (19)
For (c), Newton–Maclaurin’s inequality for the M := k − 1 positive numbers β1 , . . . , βM states
M
Sl+1 /(l+1
)
that
≤ SM1 , whence
M
Sl /( l )
Sl+1
M −l
k−1−l
≤
S1 =
S1 .
Sl
(l + 1)M
(l + 1)(k − 1)
2

(d−l)
Multiplying by Lemma 5.1 at index j = l + 1 (Hk−l−1 /Hk−l ≤ (k−l−1)(k−l)
), the factor (k − 1 − l)
cancels (k − l − 1) identically, yielding (18)! Notice this cuts the tail bound of [8] in half.
m
For any even l ≥ 4 and k ≥ l + 2 ≥ 6 (hence m ≥ 11), we have d − l ≤ m+1
2 − 4 < 2 , so

2
2
(d−l)2
2(l+2)
π
2k
6
< m4 sin2 ( 2m
) < π16 , while (l+1)(k−l)
= l+2
≤ 2(l+1)
n
l+1 ≤ 5 (maximized at k = l + 2 and l = 4).
2
2
Thus ρl < 56 · π16 = 3π
40 < 0.741 < 1.

Lemma 5.3 (Cauchy–Schwarz Log-Convexity Quadratic Reduction). For every 3 ≤ k ≤ d and
2
every p ∈ Pd−k with Hk > 0, we have Hk−1
≤ Hk Hk−2 . Consequently, setting x := S1 Hk−1 /Hk ≥
0, α := 1 − ρ2 (with ρ2 := 0 if k = 3), and ceff := αS2 /S12 , if α ≥ 0 then

Qη (Φk Y Y ♯ ) ≥ Hk 1 − x + ceff x2 .
(20)
Proof. Since Qη is a nonnegative weighted sum over the quadrature nodes and uj = sin2 θj ≥ 0,
Cauchy–Schwarz gives
2
2
Hk−1
= Qη (uk/2 |p| · u(k−2)/2 |p|) ≤ Qη (uk |p|2 ) Qη (uk−2 |p|2 ) = Hk Hk−2 .
Applying Lemma 5.2(c) to drop all tail pairs r ≥ 2 and to bound S3 Hk−3 ≤ ρ2 S2 Hk−2 in (15), then
2 /H (verified in Lean 4.36.0 in cauchy schwarz log convexity quad),
substituting Hk−2 ≥ Hk−1
k
gives (20).

13


5.3

Closing All Cases 3 ≤ k ≤ d and All m ≥ 2

We now verify 1 − x + ceff x2 > 0 on [0, xmax ] for every 3 ≤ k ≤ d and every m ≥ 5 (for
m ≤ 4, d ≤ 2, so k ≤ 2 already covers all levels!). First, observe that for every m ≥ 4 we have
2
π
n ≥ csc2 ( 2m
, and for every m ≥ 3 we have d − 2 ≤ m
) > 4m
2 , whence
π2
ρ2 ≤

(d − 2)2
k
π2
k
412
2k
·
<
·
<
·
3(k − 2)
n
k − 2 24
k − 2 1000

(∀ k ≥ 4, m ≥ 7).

(21)

Case 1: k = 3 (m ≥ 5, d ≥ 3). Here S3 = 0, so α = 1. By Theorem 1.3(b) and Lemma 5.1,
H2 /H3 ≤ µ24(d) = csc2 ( πd ). We verify every m ≥ 5 completely analytically:
2880
4
2 π
 Small cases m ∈ {5, 6, 7, 9}: At m = 5 (d = 3, n = 11), S1 = 112
121 , S2 = 14641 , csc ( 3 ) = 3 , so
448
2880
45
2
xmax = 363 < 1.235 and ceff = 12544 = 196 > 0.229, giving 1 − xmax + ceff xmax > +0.115 > 0.
640
At m = 6 (d = 3, n = 15), S1 = 160
225 and xmax = 675 < 0.949 < 1. At m = 7 (d = 4, n = 21),
232
π
464
2
S1 = 441 , csc ( 4 ) = 2, xmax = 441 < 1.053, and ceff > 92 by (17), giving 1 − xmax + 29 x2max >
388
+0.19 > 0. At m = 9 (d = 5, n = 34), S1 = 1156
and csc2 ( π5 ) = 5−8√5 < 2.90, giving
xmax < 0.974 < 1.
sin(π/d)
sin(2θ)
π
 All even m = 2d ≥ 8: Setting θ := m
= sin(θ/2)
= 4 cos(θ/2) cos θ ≥
≤ π8 , sin(π/(2m))
π
12
2 π
4 cos( 16
) cos( π8 ) > 3.62. Since S1 < 12
n ≤ 12 sin ( 2m ), we obtain xmax < (3.62)2 < 0.92 < 1.
2

2π
π
π
 All odd m = 2d − 1 ≥ 11: Using sin x ≥ x(1 − x6 ) at x = πd = m+1
≤ π6 and sin( 2m
) < 2m
,


√
sin(π/d)
4m
2π 2
44
2π 2
>
1−
≥
1
−
>
3.499
>
12,
sin(π/(2m))
m+1
3(m + 1)2
12
432
12
whence xmax < (3.499)
2 < 0.981 < 1.

In every subcase 1 − x + ceff x2 > 0 on [0, xmax ].
Case 2: k ∈ {4, 5, 6} (m ≥ 7, d ≥ 4). We split into three explicit regimes:
2

2

1 2
 Regime m ≥ 29 (d ≥ 15): Here dn < π16 (1 + 29
) < 0.6602. Since 4d2 sin2 ( sπ
2d ) is increasing in

2
µlb
µlb (d)d2
3 (d)d
≥ 7.07, c4 := 4 20 ≥ 7.02,
12
2
µlb (d)d2
4
and c5 := 4 30 ≥ 4.68. Hence at k = 4, xmax ≤ 2dn · 7.07
< 0.748 < 1 (α > 0.176); at
2
2
4
4
2d
k = 5, xmax ≤ n · 7.02 < 0.753 < 1 (α > 0.313); and at k = 6, xmax ≤ 2dn · 4.68
< 1.129, α >
3
17
2
2
1 − 2 (0.412) = 0.382, S2 /S1 > 45 , giving ceff > 0.144 and 1 − xmax + ceff xmax > +0.054 > 0.

d ≥ 15 for s ≤ 5, evaluating (6)–(7) at d = 15 gives c3 :=

2

2

2
 Regime 19 ≤ m ≤ 28 (10 ≤ d ≤ 14): Here dn < π16 ( 20
19 ) < 0.6835, and evaluating (6)–
(7) at d = 10 yields c3 ≥ 6.78, c4 ≥ 6.53, and c5 ≥ 4.353. Thus xmax < 0.807 < 1 at
k = 4 and xmax < 0.838 < 1 at k = 5. At k = 6, xmax < 1.257, while d − 2 ≤ m−3
gives
2
2
(d−2)2
3 2
17
2
≤ π16 ( 25
n
28 ) < 0.4918, so ρ2 ≤ 2 · 3 (0.4918) = 0.4918, α > 0.508, ceff > 0.508· 45 > 0.191,
and 1 − xmax + ceff x2max > +0.044 > 0.
2

S1 (d−2)
 Finite range 7 ≤ m ≤ 18 (4 ≤ d ≤ 9, 30 pairs total): Using exact S1 , S2 , ρ2 = 3(k−1)(k−2)
,
2

2

d
d
and rmax = min( k(k−1)
, µlb 4 (d) ) (with rmax = k(k−1)
at d = 4), every one of the 30 pairs
k−1

satisfies Qmin ≥ +0.0862 > 0, as listed explicitly in Table 2 and independently verified in
exact rational arithmetic.
2

d
Case 3: k ≥ 7 (m ≥ 13, d ≥ 7). Using solely the quadratic-operator bound Hk−1 /Hk ≤ k(k−1)
from Lemma 5.1, we prove Q(x) > 0 purely analytically for all m ≥ 13 and all 7 ≤ k ≤ d with
zero finite lookup:

14


Table 2: Explicit verification of all 30 pairs (m, k) for 7 ≤ m ≤ 18 and k ∈ {4, 5, 6} at n =
π
⌈csc2 ( 2m
)⌉, reporting (xmax , Qmin ) from Lemma 5.3 (all Qmin ≥ +0.0862 > 0).
m

d

n

xmax (k=4)

Qmin (k=4)

xmax (k=5)

Qmin (k=5)

xmax (k=6)

Qmin (k=6)

7
8
9
10
11
12
13
14
15
16
17
18

4
4
5
5
6
6
7
7
8
8
9
9

21
27
34
41
50
59
69
80
92
105
118
132

1.354
1.083
1.017
0.854
0.927
0.791
0.876
0.759
0.834
0.733
0.808
0.724

+0.0862
+0.2143
+0.1971
+0.3086
+0.2299
+0.3342
+0.2499
+0.3464
+0.2706
+0.3578
+0.2837
+0.3588

–
–
1.313
1.107
1.063
0.910
0.958
0.831
0.889
0.782
0.846
0.758

–
–
+0.1323
+0.2273
+0.2016
+0.2980
+0.2406
+0.3305
+0.2718
+0.3531
+0.2924
+0.3622

–
–
–
–
1.334
1.144
1.345
1.169
1.324
1.166
1.261
1.131

–
–
–
–
+0.1415
+0.2263
+0.1059
+0.1947
+0.0909
+0.1787
+0.0988
+0.1784

2

2

63
2
 All even m ≥ 14 and all m ≥ 100: Here xmax ≤ 2dn ≤ π8 ( 101
100 ) < 1.2585 < 50 (for even m,
2
2
2d
π
2
n < 8 < 1.234), and by (17) and (21), (k − 2) cancels identically in ceff = αS2 /S1 :


(k − 2)(3k − 1)
(588k − 2000)(3k − 1)
412k
·
=
.
ceff > 1 −
1000(k − 2)
6k(k − 1)
6000 k(k − 1)

Evaluating Q(x) at x = 63
50 < 2 and clearing the positive denominator 15,000,000 k(k − 1)
yields the exact integer polynomial (verified in Lean 4.36.0 in k ge 7 universal quad positivity):
15,000,000 k(k − 1) − 18,900,000 k(k − 1) + 3969(588k − 2000)(3k − 1)
= 3,101,316(k − 7)2 + 21,170,652(k − 7) + 4,168,080,
which is strictly positive for every k ≥ 7.
2

π m+1 2
and d − 2 = m−3
 All odd m ∈ [13, 99]: Here d = m+1
2
2 , so xmax ≤ 8 ( m ) and ρ2 ≤
k
π 2 m−3 2
k−2 · 24 ( m ) .

Since ceff (k) =

2
(1−fρ π24 )k−2

6k(k−1)

(3k − 1) is strictly increasing in k ≥ 7, its

k
7
minimum over all k ≥ 7 is attained at k = 7 (where s2 = 25
63 and k−2 = 5 ). Splitting [13, 99]
into three elementary intervals verifies Q(xub ) > 0 at k = 7 (and hence for all k ≥ 7):
2

18 2
36
2
1. m ∈ [13, 21]: xub ≤ π8 ( 14
13 ) < 1.4309, fρ ≤ ( 21 ) = 49 , ρ2 ≤ 0.423, ceff (7) > 0.228, and
Q(1.4309) > +0.037 > 0.
2

42 2
196
2
2. m ∈ [23, 45]: xub ≤ π8 ( 24
23 ) < 1.3434, fρ ≤ ( 45 ) = 225 , ρ2 ≤ 0.502, ceff (7) > 0.197,
and Q(1.3434) > +0.013 > 0.
2

96 2
1024
2
3. m ∈ [47, 99]: xub ≤ π8 ( 48
47 ) < 1.2868, fρ ≤ ( 99 ) = 1089 , ρ2 ≤ 0.542, ceff (7) > 0.181,
and Q(1.2868) > +0.014 > 0.

Finally, for any quadratic Q(t) = 1 − t + ct2 with c ≥ 0, xmax < 2, and Q(xmax ) > 0, either
2cxmax ≤ 1 (so Q is decreasing on [0, xmax ] and Q(t) ≥ Q(xmax ) > 0), or 2cxmax > 1 (which with
1
xmax < 2 forces 4c > 1, so Q(t) ≥ 1 − 4c
> 0 on all of R; formally verified in Lean 4.36.0 in
quadratic min on interval pos). This establishes Qη (Φk Y Y ♯ ) > 0 for all k ≥ 7 and m ≥ 13,
completing the proof of Theorem 1.1.

6

Exact Rational Certificates, Counterexamples, and Formal
Verification

Theorem 6.1 (Exact Small-Degree Certificates and Counterexample Witness).

15


4/π2 ≈ 0.4053 (k = 2 barrier)
2/π2 ≈ 0.2026 (k = 3 ceiling)
Odd nodes η = −1
Even nodes η = +1

0.35
0.30
0.25
0.20
0.15
0.10
0.05
0.00

2

3

4

5

6

7

8

(b) Why 1-Term Truncation Fails & S2Hk − 2 Saves It

0.5

Normalized Rayleigh ratio

Exact Gram threshold n * (30, k, η)/302

(a) Exact Harmonic-Level Thresholds (k = 2 Dominance)
0.40

9 10 11 12 13 14 15

0.4
0.3
0.2
0.1
0.0

1-term truncation min(1 − S1Hk − 1/Hk) (fails at k ≥ 13)
Exact minQη(Φk|p|2)/Hk ( ≥ 0.295 ≈ e−π2/8)
e−π2/8 ≈ 0.2912

−0.1
3

Harmonic level k (m = 30, d = 15)

4

5

6

7

8

9

10 11 12 13 14 15

Harmonic level k (m = 30, n = 366)

Figure 2: (a) Exact harmonic-level thresholds n∗ (30, k, η)/302 for m = 30, confirming that k = 2
(η = −1) alone sits at 4/π 2 while all k ≥ 3 lie below 2/π 2 . (b) At m = 30, n = 366, the
one-term truncation min(1 − S1 Hk−1 /Hk ) becomes negative for k ≥ 13, whereas the full form
2
min Qη (Φk |p|2 )/Hk remains strictly above 0.295 ≈ e−π /8 .
(a) Exact (m = 4) threshold transition: At m = 4 (d = 2), the quadrature nodes satisfy
1
1
1
sin2 ( jπ
4 ) ∈ {0, 2 , 1}. At n = 6, Q−1 (Φ2 ) = − 36 < 0; at n = 7, Q−1 (Φ2 ) = + 196 > 0 and
Q+1 (Φ2 ) = + 25
98 > 0. Thus Theorem 1.1 settles (m, n) = (4, 7) unconditionally (improving
Zhong’s n ≥ 8).
(b) Exact rational (5, 5) counterexample: In the symmetric 5 q
× 5 PSD family Ai = αI +
(1 − α)uu⊤ + β(uzi⊤ + zi u⊤ ) + (β 2 − α)zi zi⊤ with u = √15 1, zi = 54 (ei − √15 u), α = 19
20 , and
P5
23
2
β = 4 − 3α = 20 , we have Ai ⪰ 0, i=1 Ai = 5I, and the exact eigenvalue of W5,5 on u
satisfies the recurrence c0 = c1 = 1, cr+2 = 2αcr+1 − 54 αcr , giving
 
19
3,855,480
96,387
λu (W5,5 ) = c5
= −
= −
= −1.2048375 < −1.
20
3,200,000
80,000

5
24
1 1
1
5
Proof. Part (a) is immediate from β1 (6) = 20
36 = 9 and β1 (7) = 49 , giving
2 ( 2 − 9 ) = − 36 ,
P
1 1
24
25
1
⊤
= 1 , and 12 (1− 24
̸ j) and 5i=1 zi zi⊤ = 54 (I −uu⊤ ),
2 ( 2 − 49 )
49 ) = 98 . For (b), since zi zj = − 4 (i =
P5 196
we have i=1 Ai = 5I and each Ai = α(I −uu⊤ −zi zi⊤ )+(u+βzi )(u+βzi )⊤ ⪰ 0 (as α > 0, β 2 > 0).
P
P
By induction on r, Ajr · · · Aj1 u = cr u + rs=1 gs,r zjs with γr := s gs,r satisfying cr+1 = cr − β4 γr ,
2
γr+1 = βcr + (α − β 4−α )γr ; eliminating γr yields cr+2 = 2αcr+1 − 54 αcr . Scaling by 20r gives
the integer recurrence C0 = 1, C1 = 20, Cr+2 = 38Cr+1 − 475Cr , whence C2 = 285, C3 = 1330,
C4 = −84835, C5 = −3855480, verified in Lean 4.36.0 (zhong counterexample m5 n5 exact).

6.1

Formal Verification Stack

All algebraic identities, Chebyshev SOS factorizations, Neumann path-Laplacian identities,
symmetric-sum inequalities, finite-regime exact-Q certifications (4 ≤ m ≤ 100), and asymptotic certificates (m ≥ 101, k ≥ 7) are machine-checked by two independent artifacts in our
companion MIT repository:
1. Standalone Init-only Lean 4.36.0 library (lean/RechtReSharpThreshold.lean):
27/27
theorems
compile
under
-DwarningAsError=true
with
zero
sorryAx
and
zero
Lean.ofReduceBool
(SHA-256
a6352bd14a304798),
covering
k2 threshold factorization,
k2 threshold sufficient,
k2 threshold failure,
all
four
universal
Chebyshev
SOS
factorizations,
exact S1 identity, exact S2 lower bound identity, neumann laplacian identity,
16


cauchy schwarz log convexity quad, k ge 7 universal quad positivity (xmax = 63
50 ),
quadratic min on interval pos, and the exact (4, 6), (4, 7), and (5, 5) certificates.
2. AST-audited zero-float exact-Q verifier (scripts/verify zero float.py and tests/
test verification.py): Self-audits its AST (0 float literals, 0 float() calls, 0 ast.Div
nodes), computes certified Machin-series π and alternating-Taylor sin / cos rational brackets,
verifies 288 exact S2 polynomial identities, certifies p1 (L) > π964 and p2 (L) > π904 for 5 ≤ L ≤
104, and independently cross-checks every pair (m, k) with 4 ≤ m ≤ 100 and 3 ≤ k ≤ ⌈m/2⌉
(2,352 pairs) by evaluating exact rational S1 , S2 , tail ratios ρl ≤ 1 (l ≥ 4 even), α = 1−ρ2 > 0,
d2
d2
rmax = min( k(k−1)
, µlb 4 (d) ) (using (6)–(7) for k ∈ {4, 5, 6}, d ≥ 5, and k(k−1)
otherwise),
k−1

and certifying min[0,S1 rmax ] (1 − x + α(S2 /S12 )x2 ) > 0 (master sha256:
6/6 pytest passing).

7

8bd7ff2550a456cf;

Open Problems

Our results sharply isolate three concrete open problems:
1. Breaking the π42 Boolean-harmonic barrier: Theorem 1.2 proves that C∗ ≤ π42 is
unimprovable via level-by-level Boolean harmonic quadrature, whereas De Sa/Zhong’s counterexamples only reach π22 m2 . Does the true threshold C∗ equal π22 , π42 , or an intermediate
constant? Any upper-bound improvement below π42 must exploit cross-level coupling between
Fm,+ and Fm,− or move beyond the Boolean-cube representation.
2. Closing degree m = 4 for n ∈ {4, 5, 6}: Theorem 1.1 settles m = 4 for all n ≥ 7. Extensive
full-rank real and complex numerical search at (4, 4) attains λmin (W4,4 ) ≈ −0.936443 > −1
(matching the symmetric family [8] at α ≈ 0.889). Does −I ⪯ W4,n ⪯ I hold for all n ≥ 4?
3. Asymmetric upper-vs.-lower thresholds: Counterexamples to the upper bound Wm,n ⪯
I currently reach only 2π1 2 m2 (four times smaller than the lower-bound counterexamples
at π22 m2 ), whereas the upper bound has sharp equality at Ai = I. Determining whether
C∗+ < C∗− remains completely open.

References
[1] B. Recht and C. Ré, Toward a noncommutative arithmetic-geometric mean inequality: conjectures, case-studies, and consequences, COLT 2012, JMLR W&CP 23 (2012), 11.1–11.24.
[2] T. Zhang, A note on the noncommutative arithmetic-geometric mean inequality,
arXiv:1402.2752 (2014).
[3] A. Israel, F. Krahmer, and R. Ward, An arithmetic-geometric mean inequality for products of
three matrices, Linear Algebra Appl. 488 (2016), 1–12.
[4] Z. Lai and L.-H. Lim, Recht–Ré noncommutative arithmetic-geometric mean conjecture is false,
ICML 2020, PMLR 119 (2020), 5608–5617.
[5] C. De Sa, Random reshuffling is not always better, NeurIPS 2020, 33 (2020), 5957–5967.
[6] D. Grigoriev, Complexity of Positivstellensatz proofs for the knapsack, Comput. Complexity
10 (2001), 139–154.
[7] Y. Filmus, Orthogonal basis for functions over a slice of the Boolean hypercube, Electron. J.
Combin. 23(1) (2016), #P1.23.

17


[8] Y. Zhong, When the noncommutative AM–GM inequality holds, arXiv:2610.04874v2 (Nov.
2026).
[9] J. Zhao, Sharpness and rigidity of the two-factor Recht–Ré lower bound, arXiv:2610.00155
(Oct. 2026).

18

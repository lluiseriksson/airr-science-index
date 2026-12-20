# Certified 2^d-Granular Parseval Extensions Below 0.49 d^2, Broken-Symmetry Bias Relaxation, Period-4 Asymptotics, and Exact Per-Level (14, 5) Slice Pruning

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-71ER3EDMGM85YA7R/](https://airr.science/papers/ARR-2026-71ER3EDMGM85YA7R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-71ER3EDMGM85YA7R/ARR-2026-71ER3EDMGM85YA7R-v1.pdf](https://airr.science/papers/ARR-2026-71ER3EDMGM85YA7R/ARR-2026-71ER3EDMGM85YA7R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-71ER3EDMGM85YA7R` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Theoretical Computer Science, Formal Verification
- **Keywords:** Boolean analysis, block sensitivity, Granular Parseval, Lagrange-Farkas duality, broken-symmetry bias, slice pruning, Lean 4 formal verification, zero-float exact arithmetic
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202671er3edmgm85ya7r.v1](https://n2t.net/ark:/77985/a1arr202671er3edmgm85ya7r.v1)

## How to Cite

> Lluis Eriksson (2026). Certified 2^d-Granular Parseval Extensions Below 0.49 d^2, Broken-Symmetry Bias Relaxation, Period-4 Asymptotics, and Exact Per-Level (14, 5) Slice Pruning. AIRR.SCIENCE, ARR-2026-71ER3EDMGM85YA7R (v1). https://airr.science/papers/ARR-2026-71ER3EDMGM85YA7R/

```bibtex
@article{arr_2026_71er3edmgm85ya7r,
  author  = {Lluis Eriksson},
  title   = {{Certified 2^d-Granular Parseval Extensions Below 0.49 d^2, Broken-Symmetry Bias Relaxation, Period-4 Asymptotics, and Exact Per-Level (14, 5) Slice Pruning}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-71ER3EDMGM85YA7R (v1)},
  url     = {https://airr.science/papers/ARR-2026-71ER3EDMGM85YA7R/},
}
```

## Abstract

We advance Open Problems 8.1 and 8.2 of the 2^d-Granular Parseval framework (ARR-2026-783NR17VBE9XSVWM) together with discrete Parseval integration from ARR-2026-29QE0DRE749P89CT. First, we construct 16 new exact-Q (d+1)-node Lagrange-Farkas certificates covering all consecutive degrees d in {25,...,40}, proving that the unconditional 2^d-Granular Parseval block-sensitivity bound B_d^GP breaks strictly below 0.49 d^2 starting at d = 33 (B_33^GP <= 533 ~ 0.48944 d^2) and reaches B_40^GP <= 777 ~ 0.48562 d^2. Second, we prove a quadratic broken-symmetry bias convexity law (2 t_0^* - 1) t_0 + (t_0 - t_0^2) <= (t_0^*)^2: while fixing t_0^* = 1/2 fails to certify n = 442 at d = 30 and n = 778 at d = 40, shifted rational anchors t_0^* = 13/25 and t_0^* = 51/100 yield strictly positive exact margins. Third, via Chebyshev-basis cutting-plane linear programs stabilized at 200-digit decimal precision, we extend numerical threshold probes up to d = 90 (B_90^GP <= 3916 ~ 0.48346 d^2) and observe that beyond j = 1...7 boundary levels, the dual multipliers predominantly follow Period-4 alternation (+1, +1, -1, -1) on intermediate and upper bands (j = 9...20 at d = 36; j = 17...22, 33...40 at d = 40, with isolated slips), probing z = +-i in the Bernstein generating function G(1 - 2 zeta) = B_n[p](zeta). Finally, we prove a per-level Fourier energy and parity-coupled slice theorem (E_j == T_j mod 2) and produce pure integer Farkas infeasibility vectors that eliminate 5 of the 29 surviving (14, 5) integer Newton profiles (#3, #4, #10, #12, #27), narrowing the open (14, 5) frontier from 29 to 24 candidates. In Init-only Lean 4.36.0 (-DwarningAsError=true, zero sorryAx, zero ofReduceBool), we formalize the integer algebraic identities, finite-list matrix-transpose Farkas soundness (checkFarkasInt_sound), and kernel by decide checks for all 16 rational certificates (d = 25-40) and all five (14, 5) Farkas matrices, while an AST-pure zero-float Python suite independently reconstructs all slice-type matrices from first principles.

## Full Text

AIRR.SCIENCE · ARR-2026-71ER3EDMGM85YA7R v1 [Combinatorics] 13 Dec 2026

Certified 2d-Granular Parseval Extensions Below
0.49 d2,
Broken-Symmetry Bias Relaxation, Period-4
Asymptotics,
and Exact Per-Level (14, 5) Slice Pruning
Lluı́s Eriksson
December 10, 2026
Abstract
We advance Open Problems 8.1 and 8.2 of the 2d -Granular Parseval framework (ARR-2026783NR17VBE9XSVWM) together with discrete Parseval integration from ARR-2026-29QE0D
RE749P89CT. First, we construct 16 new exact-Q (d + 1)-node Lagrange–Farkas certificates
covering all consecutive degrees d ∈ {25, . . . , 40}, proving that the unconditional 2d -Granular
GP
Parseval block-sensitivity bound BdGP breaks strictly below 0.49 d2 starting at d = 33 (B33
≤
2
GP
2
533 ≈ 0.48944 d ) and reaches B40 ≤ 777 ≈ 0.48562 d . Second, we prove a quadratic brokensymmetry bias convexity law (2t∗0 − 1)t0 + (t0 − t20 ) ≤ (t∗0 )2 : while fixing t∗0 = 1/2 fails to
certify n = 442 at d = 30 and n = 778 at d = 40, shifted rational anchors t∗0 = 13/25 and
t∗0 = 51/100 yield strictly positive exact margins. Third, via Chebyshev-basis cutting-plane
linear programs stabilized at 200-digit decimal precision, we extend numerical threshold
GP
probes up to d = 90 (B90
≤ 3916 ≈ 0.48346 d2 ) and observe that beyond j = 1 . . . 7 boundary
levels, the dual multipliers predominantly follow Period-4 alternation (+1, +1, −1, −1) on
intermediate and upper bands (j = 9 . . . 20 at d = 36; j = 17 . . . 22, 33 . . . 40 at d = 40, with
isolated slips), probing z = ±i in the Bernstein generating function G(1 − 2ζ) = Bn [p](ζ).
Finally, we prove a per-level Fourier energy and parity-coupled slice theorem (Ej ≡ Tj
(mod 2)) and produce pure integer Farkas infeasibility vectors that eliminate 5 of the 29
surviving (14, 5) integer Newton profiles (#3, #4, #10, #12, #27), narrowing the open (14, 5)
frontier from 29 to 24 candidates. In Init-only Lean 4.36.0 (-DwarningAsError=true,
zero sorryAx, zero ofReduceBool), we formalize the integer algebraic identities, finite-list
matrix-transpose Farkas soundness (checkFarkasInt sound), and kernel by decide checks
for all 16 rational certificates (d = 25–40) and all five (14, 5) Farkas matrices, while an
AST-pure zero-float Python suite independently reconstructs all slice-type matrices from
first principles.

1

Introduction

Bounding the block sensitivity bs(f ) of a Boolean function f : {0, 1}N → {0, 1} of real multilinear
polynomial degree d = deg(f ) is a central problem in Boolean analysis [3, 4]. By shifting a
maximally sensitive input to 0n and restricting to one representative coordinate per sensitive block,
any counterexample to bs(f ) ≤ n−1 produces an n-variable Boolean function g : {0, 1}n → {0, 1}
with deg(g) ≤ d, g(0n ) = 0, and g(ei ) = 1 for all i ∈ [n] [1]. Let BdGP denote the tightest
upper bound provable via 2d -Granular Parseval symmetrization, so that every degree-d Boolean
function satisfies bs(f ) ≤ BdGP .
Prior exact-Q work [1] established (d + 1)-node Lagrange–Farkas certificates for d = 4, . . . , 24,
GP ≤ 283 (0.49132 d2 ) with all certificates pinned to the symmetric bias t∗ = 1/2,
reaching B24
0
while leaving open:
1


1. Extending exact-Q certification to d ≥ 25 and determining whether BdGP /d2 drops below
0.49 and stabilizes strictly below 1/2 at large d (Open Problem 8.1 of [1] and Open
Problem B of [2]);
2. Closing or tightening the 29 surviving integer Newton profiles at (n, d) = (14, 5) left
unrefuted by single-profile 25 -Granular Parseval (Open Problem 8.2 of [1]).
In this work we advance both fronts with completely reproducible artifacts and explicitly
demarcated formal verification boundaries (Section 5).

2

Broken-Symmetry Bias Relaxation and Sparse Duality

Let p(k) = E|x|=k [g(x)] ∈ [0, 1] denote the uniform Hamming-weight average of a candidate
counterexample
g : {0, 1}n → {0, 1}
≤ d), so p(0) = 0 and p(1) = 1, and let tj =
P
P (deg(g)
2
|S|=j ĝ(S) so that t0 = E[g] =
S ĝ(S) by Parseval. Because every degree-d Boolean
d
d
function
satisfies 2 ĝ(S) ∈ Z, (2 ĝ(S))2 ≥ |2d ĝ(S)|, yielding the 2d -Granular Parseval bound
Pd
d
2
j=1 |tj | ≤ 2 (t0 − t0 ) [1].
Theorem 2.1 (Broken-Symmetry Quadratic Bias Envelope). For every rational t0 ∈ Q and
every rational anchor t∗0 ∈ Q,
(2t∗0 − 1) t0 + (t0 − t20 ) = (t∗0 )2 − (t0 − t∗0 )2 ≤ (t∗0 )2 .

(1)

In Lean 4.36.0 (GranularParseval48.bias convex envelope), clearing positive denominators
b, d > 0 for t0 = a/b and t∗0 = c/d establishes (1) identically over Z.
Proof. Expanding (t∗0 − t0 )2 ≥ 0 directly cancels the quadratic terms: (t∗0 )2 − (t∗0 − t0 )2 =
2t∗0 t0 − t20 = (2t∗0 − 1)t0 + (t0 − t20 ).
Proposition 2.2 (Sparse (d + 1)-Node Lagrange–Farkas Criterion). Fix 1 ≤ d ≤ n, t∗0 ∈ Q, and
σ ∈ (Q ∩ [−1, 1])d . Define the exact binomial moments


   
min(d,r)
X
r  n −r
µn,d (t∗0 , σ; r) := (2t∗0 − 1) + 2−d
(−1)j σj
2 ,
r = 0, . . . , d.
(2)
j
r
j=1

If
{wk }k∈S ⊂ Q satisfy
 S ⊆ {0,∗. . . , n} with |S| = d + 1, {0, 1} ⊆ S, and weights
Pa support
P
k
∗ 2
k∈S wk r = µn,d (t0 , σ; r) for all 0 ≤ r ≤ d together with w1 +
k∈S,k≥2 min(wk , 0) > (t0 ) ,
n
n
then no degree-d Boolean function g : {0, 1} → {0, 1} satisfies g(0 ) = 0 and g(ei ) = 1 for all
i ∈ [n]; hence bs(f ) ≤ n − 1 for every degree-d Boolean function f .

Pd
r p(0)) k . EvaluProof. Since deg(p)
≤
d,
Newton
forward
interpolation
yields
p(k)
=
(∆
r=0
r

P
ating tj = 2−n nk=0 nk p(k)Kj (k; n) via Krawtchouk orthogonality
 
 
n   
X
n k
j n
n−r r
Kj (k; n) = (−1)
2
(j ≤ r, zero otherwise)
k
r
r
j
k=0

yields
X
k∈S

wk p(k) =

d
X

(∆ p(0))µn,d (t∗0 , σ; r) = (2t∗0 − 1)t0 + 2−d
r

r=0

d
X

σj t j .

j=1

Since |σj | ≤ 1, Theorem 2.1 and 2d -Granular Parseval upper-bound the right-hand side by
∗
2 ≤ (t∗ )2 . Conversely, p(0) = 0, p(1) = 1, and 0 ≤ p(k) ≤ 1 imply
(2t
0
P 0 − 1)t0 + (t0 − t0 ) P
k∈S wk p(k) ≥ w1 +
k∈S,k≥2 min(wk , 0) (formally checked for general scaled integer lists
by lagrange farkas sum lower and lagrange farkas contradiction), contradicting strict
Farkas positivity > (t∗0 )2 .
2


Table 1: All 16 newly certified exact-Q 2d -Granular Parseval upper bounds on BdGP (d = 25–40),
with dyadic quantization 2−K , rational anchor t∗0 , scaled common-denominator bit-length, exact
margin, and Lean 4.36.0 kernel theorem name.
d

nref

Upper bound

Ratio/d2

t∗0

K

⌈log2 Dcom ⌉

25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40

308
333
359
386
414
442
473
504
534
566
598
632
667
703
740
778

307
332
358
385
413
441
472
503
533
565
597
631
666
702
739
777

0.49120
0.49112
0.49108
0.49107
0.49108
0.49000
0.49116
0.49121
0.48944
0.48875
0.48735
0.48688
0.48649
0.48615
0.48586
0.48562

1/2
51/100
1/2
49/100
1/2
13/25
1/2
49/100
1/2
1/2
1/2
1/2
1/2
1/2
1/2
51/100

16
16
16
16
12
16
16
16
24
24
16
24
16
24
16
24

424
465
487
526
518
589
635
689
684
699
829
894
881
956
889
1034

Margin (×10−3 ) / Lean Thm.
+5.776 (cert d25 ok)
+13.849 (cert d26 ok)
+11.263 (cert d27 ok)
+18.042 (cert d28 ok)
+9.002 (cert d29 ok)
+0.480 (cert d30 ok)
+7.316 (cert d31 ok)
+3.051 (cert d32 ok)
+1.559 (cert d33 ok)
+5.881 (cert d34 ok)
+2.526 (cert d35 ok)
+4.822 (cert d36 ok)
+2.381 (cert d37 ok)
+5.952 (cert d38 ok)
+2.530 (cert d39 ok)
+0.193 (cert d40 ok)

Crucially, Theorem 2.1 frees t∗0 from 1/2. As archived in data/t0 comparison.json (generated by scripts/solve mpmath lp.py), at (d, n) = (30, 442) and (d, n) = (40, 778) fixing
t∗0 = 1/2 yields negative dual LP margins (−7.852 × 10−3 and −1.690 × 10−3 ), whereas shifting
to t∗0 = 13/25 and t∗0 = 51/100 recovers strictly positive exact margins (+4.795 × 10−4 and
+1.933 × 10−4 ). Even where t∗0 = 1/2 suffices (d = 26, 28, 32), shifting t∗0 boosts the LP margin
by 57.7% (d = 26), 42.7% (d = 28), and 50.3% (d = 32).

3

Certified Extensions d = 25 . . . 40 and Period-4 Asymptotics

Naive
float64 linear programming in the binomial basis fails numerically for d ≥ 18 because

n
spans
> 1025 . Evaluating the Chebyshev-to-Krawtchouk moment map at 200-digit decimal
r
precision (mpmath), solving the stabilized dual LP over {0, . . . , n}, extracting the (d + 1)-node
support S, refining σ via an exact inverse basis matrix BS−1 , and quantizing to dyadic rationals
σj ∈ 2−K Z ∩ [−1, 1] yields compact exact rational certificates for all 16 degrees d = 25, . . . , 40.
Theorem 3.1 (Certified Bounds for d = 25, . . . , 40). For every d ∈ {25, . . . , 40}, the exact-Q
certificate in Table 1 satisfies all (d + 1) moment identities (2) and strict Farkas positivity,
proving bs(f ) ≤ BdGP unconditionally via Proposition 2.2. Starting at d = 33, BdGP < 0.49 d2 for
all certified d ∈ {33, . . . , 40}.
To probe the large-d asymptotics, observe that after boundary transitions at j = 1, . . . , 7,
the optimal dual multipliers σj predominantly enter Period-4 alternation (+1, +1, −1, −1, . . . )
on intermediate and upper bands—for instance cleanly across j = 9, . . . , 20 at d = 36, and across
j = 17, . . . , 22 and j = 33, . . . , 40 at d = 40, interrupted by isolated mid-band phase slips such
as σ16 = −1 at d = 40 (Figure 2(b)). By the Bernstein Generating-Function identity,
G(z) :=

d
X
j=0


 


n  
X
1−z
n
1 − z k 1 + z n−k
= Bn [p]
tj z =
p(k)
,
k
2
2
2
j

(3)

k=0

P
a Period-4 linear functional j Re(α ij ) tj = Re(α G(i)) probes complex quadrant nodes z =
±i (ζ = (1 ∓ i)/2), coupling [0, 1]-interval positivity of Bn [p] with unit-disk Fourier bounds.
Extending our Chebyshev cutting-plane LP with 200-digit moments beyond d = 40 gives upper
3


Figure 1: Normalized 2d -Granular Parseval bounds BdGP /d2 for d = 4–90, showing prior exact-Q
bounds (d = 4–24), our certified exact-Q extension (d = 25–40) breaking 0.49 d2 at d = 33, and
stabilized Chebyshev-LP thresholds reaching 0.48346 d2 at d = 90.
GP ≤ 857 (0.48583 d2 ), B GP ≤ 1213 (0.48520 d2 ), B GP ≤ 1412 (0.48422 d2 ), B GP ≤
bounds B42
50
54
70
GP ≤ 3916 (0.48346 d2 ), showing persistent sub-0.485 d2 stabilization
2369 (0.48347 d2 ), and B90
(Figure 1). As noted earlier, d = 25 . . . 40 carry exact-Q Lean kernel checks, whereas d = 42 . . . 90
are numerical LP thresholds.

4

Exact Per-Level Coordinate-Slice Pruning at (n, d) = (14, 5)

For an integer T ∈ Z and bin count M ∈ Z>0 with |T | = qM + r (0 ≤ r < M ), let
ψ(T, M ) := (M − r) q 2 + r (q + 1)2
(4)
P
PM
2
be the minimum sum of squares M
ℓ=1 aℓ over integers aℓ ∈ Z satisfying
ℓ=1 aℓ = T . Prior
exhaustive Newton-profile enumeration [1] left 29 candidate integer Newton profiles (indexed
0-based #0 . . . #28 in data/profile 14 5 farkas.json) with weight counts A = (A0 , . . . , A14 )
satisfying 25 -Granular Parseval at (n, d) = (14, 5). For any coordinate i ∈ [14], restrict g to
(i)
(i)
(i) (i)
xi = 0 and xi = 1 via g(x) = g0 (x−i )(1 − xi ) + g1 (x−i )xi (g0 , g1 : {0, 1}13 → {0, 1}),
(i)
(i)
and let Di := g1 − g0 : {0, 1}13 → {−1, 0, 1}. Define the 25 -scaled Fourier sums Tj (g) :=
P
P
(i)
(i)
4
25 |S|=j ĝ(S) and Tj (gb ) := 25 |S|=j,i∈S
/ ĝb (S) (b ∈ {0, 1}, j = 0 . . . 5), and the 2 -scaled
P
derivative sum Tr (Di ) := 24 |S|=r,i∈S
/ D̂i (S) (r = 0 . . . 4), together with exact level energies
P
5
2
Ej := |S|=j (2 ĝ(S)) ∈ Z≥0 (E0 = T02 ).
Theorem 4.1 (Per-Level Derivative & Parallelogram Slice Coupling). For any (14, 5) degree-5
Boolean function g with exact level energies E1 , . . . , E5 , the following hold:

P5
1. Ej ≡ Tj (g) (mod 2), Ej ≥ ψ(Tj (g), 14
j=1 Ej = 32 T0 (g) −
j ) for j = 1, . . . , 5, and
2
T0 (g) ;

P14
13
2.
i=1 ψ(Tr (Di ), r ) ≤ (r + 1)Er+1 for each r ∈ {0, . . . , 4};
4


Figure 2: (a) Exact rational Lagrange–Farkas margins for d = 25–40, highlighting shifted
t∗0 ̸= 1/2 anchors at d ∈ {26, 28, 30, 32, 40}. (b) Period-4 phase alternation of dual multipliers σj
on intermediate and high levels at d = 36 (n = 632) and d = 40 (n = 778).
3.


(i)
(i)
13
)+ψ(T
(g
),
ψ(Tj (g0 ), 13
j
1
j
j ) ≤ 2(14−j)Ej +2(j+1)Ej+1 for all j ∈ {0, . . . , 5}
(with E6 := 0).
P14

i=1

Proof. Write aS := 25 ĝ(S) ∈ Z. (1) Since a2S ≡ aS (mod 2) for every aS ∈ Z,
 summing over
|S| = j yields Ej ≡ Tj (g) (mod 2), while convexity gives Ej ≥ ψ(Tj (g), 14
j ). By Parseval,
P
P5
2
−5
10
gives j=0 Ej = 32 T0 (g). (2) On S ⊆
|S|≤5 ĝ(S) = E[g] = 2 T0 (g), so multiplying by 2
(i)

[14]\{i}, the multilinear split g(x) = g0 (x−i )+xi Di (x−i ) yields
4 and Fourier identity

P deg(Di ) ≤
13
2
D̂i (S) = −2ĝ(S ∪ {i}), hence 24 D̂i (S) = −aS∪{i} ∈ Z. Thus |S|=r,i∈S
a
/
S∪{i} ≥ ψ(Tr (Di ), r ).
Summing over i = 1, . . . , 14 counts every (r + 1)-set S ′ = S ∪ {i} exactly r + 1 times, giving
(i)
(r + 1)Er+1 . (3) For b ∈ {0, 1}, 25 ĝb (S) = aS + (−1)b aS∪{i} . Applying the parallelogram
identity (a + b)2 + (a − b)2 = 2a2 + 2b2 (verified in Lean as parallelogram identity) at each
|S| = j, i ∈
/ S and bounding each slice sum below by ψ yields
X
X


(i)
(i)
13
ψ(Tj (g0 ), 13
a2S + 2
a2S∪{i} .
j ) + ψ(Tj (g1 ), j ) ≤ 2
|S|=j,i∈S
/

|S|=j,i∈S
/

Summing over i = 1, . . . , 14 counts every j-set 14 − j times (i ∈
/ S) and every (j + 1)-set j + 1
′
times (i ∈ S ), yielding 2(14 − j)Ej + 2(j + 1)Ej+1 .
For each of the 29 profiles, our zero-float verifier enumerates all m valid 13-variable slice
(i) (i)
types t ∈ [m] satisfying 25 -GP on (g0 , g1 ) and 24 -GP parity bounds on Di . Letting xt ∈ Z≥0
count how many of the 14 coordinates
have slice type t and introducing parity-reduced half
14
slacks zj = (Ej − ψ(Tj , j ))/2 ≥ 0 (via Ej = 2yj + (|TjP
| mod 2), lbj = ⌊ψ(Tj , 14
j )/2⌋,
and zj = yj − lbj ), Theorem 4.1 produces 16 equality rows ( t xt = 14, 14 weight identities

P
P5
P5
(1)
14
2
j=1 ψ(Tj , j )) and 11 inequality rows
t xt at [k] = (k +1)Ak+1 , and
j=1 2zj = 32T0 −T0 −
(5 from Theorem 4.1(2) and 6 from Theorem 4.1(3)), written Aeq v = bshift,eq , Aub v ≤ bshift,ub in
v = (x1 , . . . , xm , z1 , . . . , z5 ) ≥ 0. Exhibiting integer vectors ueq ∈ Z16 (unrestricted in sign) and
⊤
⊤
⊤
⊤
uub ∈ Z11
≥0 with ueq Aeq + uub Aub ≥ 0 componentwise and ueq bshift,eq + uub bshift,ub < 0 yields pure
integer Farkas refutations eliminating 5 profiles (#3, #4, #10, #12, #27; Figure 3), reducing the
(14, 5) candidate frontier from 29 to 24.

5


Figure 3: (a) Distribution of all 29 surviving (14, 5) Newton profiles showing the 5 Farkas-refuted
profiles (#3, #4, #10, #12, #27). (b) Exact integer Farkas gap log10 (−u · bshift ) (u · bshift < 0)
and minimum dual column entries across the 5 eliminated profiles (m denotes valid 1-slice types).

5

Formal Verification and Audit Scope

We clearly delineate the verified boundary between formalized kernel checks, independent
zero-float Python reconstruction, and cited literature:
 Lean 4.36.0 (Init-only, zero Mathlib, -DwarningAsError=true): Formally proves the
integer algebraic primitives (bias convex envelope, parallelogram identity, energy
parity mod2), generic finite-list lower-bound and matrix-transpose Farkas infeasibility soundness theorems (lagrange farkas sum lower, lagrange farkas contradiction,
dotInt matMulVec, checkFarkasInt sound), and kernel by decide proofs verifying every rational moment/margin check in checkCertFromParams for C01–C16 (d = 25–40)
and every column/RHS inequality in checkFarkasInt for #3, #4, #10, #12, #27. Thus,
combining checkFarkasInt sound with farkas p3 ok–farkas p27 ok machine-checks infeasibility of the five shifted slice systems over Z≥0 . AuditAxioms.lean confirms zero
sorryAx and zero Lean.ofReduceBool across all constants, using only standard axioms
(propext, Classical.choice, Quot.sound), with the algebraic identities and five Farkas
checks needing no Classical.choice.
 Paper & Literature Boundary: The Boolean-function symmetrization reduction in [1],
the polynomial-moment bridge inside checkCertFromParams, Theorem 4.1, and numerical
cutting-plane thresholds for d = 42–90 rest on the proofs in Sections 2–4 and [1] rather
than deep-embedded Lean formalization of Boolean multilinear polynomials.
 Zero-Float Exact Python (scripts/verify granular parseval.py, 62 tests in
pytest): AST-audited for 0 float literals, 0 float() calls, and 0 ‘/‘ (ast.Div) operators.
Independently verifies SHA-256 digests and exact rational identities for all 16 certificates
C01–C16, independently re-enumerates all 29 (14, 5) profiles, and independently reconstructs all m-column slice matrices (Aeq , bshift,eq , Aub , bshift,ub ) for #3, #4, #10, #12, #27
bit-for-bit against data/profile 14 5 farkas.json.

References
[1] Lluı́s Eriksson. The 2d -granular parseval theorem, sparse (d + 1)-node lagrange–farkas duality,
and block-sensitivity bounds below (1/2)d2 for degree-d boolean functions, 2026. AIRR
6


Record ARR-2026-783NR17VBE9XSVWM.
[2] Lluı́s Eriksson. Improved all-degree block-sensitivity, sensitivity, and approximate-degree
bounds via double shifted-chebyshev zero-counting, 2026. AIRR Record ARR-202629QE0DRE749P89CT.
[3] Noam Nisan and Mario Szegedy. On the degree of boolean functions as real polynomials.
Computational Complexity, 4(4):301–313, 1994.
[4] Michel Talagrand. How much are increasing sets positively correlated? Combinatorica,
16(2):243–258, 1996.

7

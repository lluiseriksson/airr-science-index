# Symmetry-Reduced Parrilo Level-1 Semidefinite Barriers for the Bipartite Crossing Number of K_{m,n}

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7QE3RAN4N58TKSJD/](https://airr.science/papers/ARR-2026-7QE3RAN4N58TKSJD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7QE3RAN4N58TKSJD/ARR-2026-7QE3RAN4N58TKSJD-v1.pdf](https://airr.science/papers/ARR-2026-7QE3RAN4N58TKSJD/ARR-2026-7QE3RAN4N58TKSJD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7QE3RAN4N58TKSJD` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Graph Theory, Optimization and Control, Formal Verification
- **Keywords:** Zarankiewicz conjecture, bipartite crossing number, Parrilo copositive hierarchy, semidefinite programming, cyclic group Fourier transform, sum of squares, Lean 4 formal verification, zero-float exact arithmetic
- **AIRR-RATING-1.4 Screening:** 4.05/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267qe3ran4n58tksjd.v1](https://n2t.net/ark:/77985/a1arr20267qe3ran4n58tksjd.v1)

## How to Cite

> Lluis Eriksson (2026). Symmetry-Reduced Parrilo Level-1 Semidefinite Barriers for the Bipartite Crossing Number of K_{m,n}. AIRR.SCIENCE, ARR-2026-7QE3RAN4N58TKSJD (v1). https://airr.science/papers/ARR-2026-7QE3RAN4N58TKSJD/

```bibtex
@article{arr_2026_7qe3ran4n58tksjd,
  author  = {Lluis Eriksson},
  title   = {{Symmetry-Reduced Parrilo Level-1 Semidefinite Barriers for the Bipartite Crossing Number of K_{m,n}}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7QE3RAN4N58TKSJD (v1)},
  url     = {https://airr.science/papers/ARR-2026-7QE3RAN4N58TKSJD/},
}
```

## Abstract

We determine the exact quantitative hierarchy separating pairwise doubly nonnegative (DNN) relaxations, Parrilo level-1 copositive (K_1) semidefinite programs, exact simplex quadratic programs (CP), and Zarankiewicz's crossing conjecture cr(K_{m,n}) = Z(m,n):= floor(m/2)*floor((m-1)/2)*floor(n/2)*floor((n-1)/2) for m in {4,5,6,7}. Using cyclic adjacent-transposition metric matrices Q^{(m)} of size N=(m-1)! and their cyclic-group Fourier (C_m-DFT) decomposition, we reduce Parrilo's K_1^{(m)} matrix cone for m=7 (N=720, K=12419 triple orbits) to four Hermitian blocks of dimensions [108, 102, 102, 102]. Seeding dual C_m-DFT homotopy accelerated gradient ascent directly at the embedded S_m-commutant DNN dual matrix Z_DNN^{(7)}, we obtain an exact rational integer-Gershgorin-certified dual lower bound lambda_{K_1}^{(7)} >= 4389961/1000000 = 4.389961 (yielding cr(K_{7,n}) >= 2.1949805 n^2 - 4.5 n), strictly improving the classical pairwise S_7-commutant DNN limit 4.359294 by +0.030667 and closing 33.9% of the gap below the 22-vertex simplex witness 4.4498081148 < 4.5. For m=5, we formalize universal integer sum-of-squares identities proving min_{Delta_6} x^T Q_6 x = 43/22 < 2 on {id} U N_1(rev(id)) and linking lambda_DNN^{(5)} = (15+2*sqrt(5))/10 to 20x^2 - 60x + 41 = 0, prove K_1^{(5)} >= 1.9545427 closes 99.96% of the pairwise-to-copositive gap, and exhibit the K_{5,4} (9 > 8) and Woodall K_{5,22} (429 < 440) multi-star realizability defect. For m=6, a 7-vertex SOS decomposition certifies the upper witness CP(Q^{(6)}) <= 3, while paired exact-Q primal and dual witnesses in C11 prove a genuine level-1 SOS barrier 297821/100000 <= lambda_{K_1}^{(6)} <= 89383123/30000000 ~ 2.9794374 < 3 (54.7% gap closure). All 16 SHA-256 certificates (C01-C16) are independently verified from scratch via a zero-float AST-pure verifier across 61 pytest cases, and core SOS, Gram-PSD soundness, and hierarchy inequalities are formalized in Init-only Lean 4.36.0 (11 audited declarations, 0 sorry, 0 Classical.choice, 0 Mathlib).

## Full Text

AIRR.SCIENCE · ARR-2026-7QE3RAN4N58TKSJD v1 [Combinatorics] 13 Dec 2026

Symmetry-Reduced Parrilo Level-1 Semidefinite
Barriers for the
Bipartite Crossing Number of Km,n
Lluis Eriksson
Independent Research, Palma de Mallorca, Spain
github.com/lluiseriksson/zarankiewicz-bipartite-crossing-barriers

December 10, 2026

Abstract
We determine the exact quantitative hierarchy separating pairwise doubly nonnegative
(DNN) relaxations, Parrilo level-1 copositive (K1 ) semidefinite programs, exact simplex quadratic
programs (CP), and Zarankiewicz’s crossing conjecture cr(Km,n ) = Z(m, n) := ⌊m/2⌋⌊(m −
1)/2⌋⌊n/2⌋⌊(n − 1)/2⌋ for m ∈ {4, 5, 6, 7}. Using cyclic adjacent-transposition metric matrices
Q(m) of size N = (m − 1)! and their cyclic-group Fourier (Cm -DFT) decomposition, we reduce
(m)
Parrilo’s K1 matrix cone for m = 7 (N = 720, K = 12,419 triple orbits) to four Hermitian
blocks of dimensions [108, 102, 102, 102]. Seeding dual Cm -DFT homotopy accelerated gradient
(7)
ascent directly at the embedded Sm -commutant DNN dual matrix ZDNN , we obtain an exact
(7)
rational integer-Gershgorin-certified dual lower bound λK1 ≥ 4389961/1000000 = 4.389961
2
(yielding cr(K7,n ) ≥ 2.1949805 n −4.5 n), strictly improving the classical pairwise S7 -commutant
DNN limit 4.359294 by +0.030667 and closing 33.9% of the gap below the 22-vertex simplex
witness 4.4498081148 < 4.5. For m = 5, we formalize universal integer sum-of-squares identities
√
(5)
proving minx∈∆6 x⊤ Q6 x = 43/22 < 2 on {id} ∪ N1 (rev(id)) and linking λDNN = (15 + 2 5)/10
(5)
to 20x2 − 60x + 41 = 0, prove that K1 ≥ 1.9545427 closes 99.96% of the pairwise-to-copositive
gap, and exhibit the K5,4 (9 > 8) and Woodall K5,22 (429 < 440) multi-star realizability
defect. For m = 6, a 7-vertex SOS decomposition certifies the upper witness CP(Q(6) ) ≤ 3,
while paired exact-Q primal and dual witnesses in C11 prove a genuine level-1 SOS barrier
(6)
297821/100000 ≤ λK1 ≤ 89383123/30000000 ≈ 2.9794374 < 3 (54.7% gap closure). All 16 SHA256 certificates (C01–C16) are independently verified from scratch via a zero-float AST-pure
verifier across 61 pytest cases, and core SOS, Gram-PSD soundness, and hierarchy inequalities
are formalized in Init-only Lean 4.36.0 (0 sorry, 0 Classical.choice, 0 Mathlib).

1

Introduction

Zarankiewicz’s crossing number conjecture [9, 5] posits that the planar crossing number of the
complete bipartite graph Km,n equals
m
Z(m, n) :=
2


m−1
2

n
2

 

n−1
.
2


(1)

While Kleitman [6] established cr(Km,n ) = Z(m, n) for all m ≤ 6 and Woodall [8] settled K7,7 and
K7,9 , the general case m ≥ 7 remains open. Following de Klerk, Maharry, Pasechnik, Richter, and
Salazar [2], every good drawing of Km,n induces a cyclic ordering σv of the m edges incident to each
v ∈ B, identified via the canonical 0-first transversal StabSm (0) ∼
= Sm−1 of the coset space Sm /Cm .
(m)
(m)
Each pair {u, v} ⊆ B crosses at least Qσu ,σv times, where Qij is the minimum adjacent-swap
Cayley distance between σi and the reversed cyclic permutation rev(σj ), bounded above by the
1


Figure 1: Normalized crossing density ratios λ/(z(m)/2) (left) and excess over pairwise DNN
(right) across m = 4, 5, 6, 7 from certificates C04–C16, where z(m) = ⌊m/2⌋⌊(m − 1)/2⌋. Level-1
Parrilo K1 strictly separates from DNN for all m ≥ 5 and clears 4.389961 at m = 7.
single-star crossing parameter z(m) := ⌊m/2⌋⌊(m − 1)/2⌋ = Z(m, 3). Summing over all
gives

1  2 ⊤ (m)
CP(Q(m) ) 2 z(m)
cr(Km,n ) ≥
n x Q x − z(m) n ≥
n −
n,
2
2
2

n
2 pairs

(2)

N −1
where x ∈ ∆N := {x ∈ RN
≥0 :
a=0 xa = 1} with N = (m−1)! counts normalized star multiplicities
(m)
⊤
and CP(Q ) := minx∈∆N x Q(m) x.
Because CP(Q(m) ) is NP-hard in general, de Klerk et al. [2, 4] exploited the regular ∗representation of the Sm commutant to solve the pairwise doubly nonnegative (DNN) relaxation
min{⟨Q(m) , X⟩ : ⟨J, X⟩ = 1, X ≥ 0, X ⪰ 0}, and Brosch and Polak [1] recently extended higherpart flag/SDP relaxations up to m = 10 . . . 13. Here we isolate Parrilo’s level-1 inner copositive
(m)
cone K1 [7, 3] and exact integer sum-of-squares (SOS) certificates for m ∈ {4, 5, 6, 7}. Our
primary contributions are:

P

1. Tight Hierarchy Separation for m = 4, 5, 6, 7: We compute and certify exact rational
(m)
bounds satisfying DNN(Q(m) ) ≤ K1 ≤ CP(Q(m) ) ≤ z(m)/2 (C04–C14, C16), with strict
DNN < K1 separation for m = 5, 6, 7 and a paired primal-dual certificate (C11) proving a
(6)
strict level-1 SOS barrier λK1 ∈ [2.9782100, 2.9794375] < 3 at m = 6.
2. Breaking the m = 7 Pairwise DNN Barrier: Using C7 -DFT symmetry reduction
(720 × 720 7→ [108, 102, 102, 102]) and an exact embedding theorem showing any pairwise
DNN dual ZDNN is iteration-zero feasible for K1 , we obtain a certified rational lower bound
(7)
λK1 ≥ 4389961/1000000 = 4.389961, improving the fixed-m = 7 S7 -commutant DNN bound
4.359294 by +0.030667 and establishing cr(K7,n ) ≥ 2.1949805 n2 − 4.5 n.
3. Exact SOS Witnesses, Lean Lemmas, and Multi-Star Obstructions: We formalize
universal integer SOS identities in Init-only Lean 4.36.0 proving min∆6 Q6 = 43/22 < 2
and min∆7 Q7 ≤ 3 for the quadratic forms Q6Form and Q7Form, exact scaled-Gram PSD
soundness (psd_from_gram_decomp), and arithmetic comparisons on the certified fractions,
while principal submatrix embedding into Q(5) , Q(6) and K5,22 (429 < 440 = Z(5, 22))
pairwise realizability deficits are verified in exact Q.

2


Cyclic Crossing Metric, Symmetries, and ZDNN ,→ K1 Embedding

2

Let Cm denote the (m − 1)! 0-first cyclic permutations in StabSm (0) ∼
= Sm−1 indexing Sm /Cm .
(m)
Adjacent cyclic transpositions define a Cayley graph of diameter maxi,j Qij = z(m) = ⌊m/2⌋⌊(m−
1)/2⌋. For m = 4, 5, 6, 7, the ambient dimensions, symmetric Sm -commutant pair-orbit counts
(m)
dsym , level-1 triple-orbit counts K1 , and unique cyclic-group Fourier block dimensions (modulo
complex conjugate pairing between frequencies r and m − r) are given in Table 1 (C03).
Table 1: Combinatorial and symmetry-reduction invariants of Q(m) (C03).
(m)

m N = (m − 1)! dsym Triple Orbits K1
4
5
6
7

6
24
120
720

3
7
19
71

Unique Cm -DFT Block Dims z(m) Target z(m)/2

5
27
431
12,419

[3, 1, 1]
[8, 4, 4]
[24, 18, 20, 20]
[108, 102, 102, 102]

2
4
6
9

1.0
2.0
3.0
4.5

(m)

(m) − λJ)x ≥ 0 on ∆
Parrilo’s level-1 copositive relaxation K1 certifies x⊤ (Q
N by substi
P
◦2⊤
2
2
(m)
◦2
tuting xa = ya and enforcing ( a ya ) y (Q
− λJ)y
∈ Σ[y], collapsed via ZN
2 sign-flip
grading and reduced modulo left-action Sm -invariance on triples (0, b, c) and cyclic relabeling Cm .
(m)
Partitioning [0..N − 1]2 into the K1 orbits Ok generated by (b, c) ∼ (c, b), (b, c) ∼ (b−1 , b−1 c),
(b, c) ∼ (c−1 , c−1 b) inside StabSm (0), and v 7→ v + 1 (mod m) yields normalized class matrices Ek
P
P
( b,c (Ek )bc = 1) and mean triple costs qk = |O1k | (b,c)∈Ok Q0b +Q30c +Qbc . Primal-dual pairs over
(m)

K1

read:
min

w∈∆K

n K−1
X

qk wk :

k=0

K−1
X

wk Ek ⪰ 0

o

=

k=0

max

min


S⪰0, Cm -inv. 0≤k<K


qk − ⟨Ek , S⟩ .

(3)

Theorem 2.1 (Exact ZDNN ,→ K1 Dual Embedding). Let (Z, λDNN ) be any Sm -invariant feasible
(m)
dual pair for the pairwise DNN problem, i.e., Z ⪰ 0 and Qij − Zij ≥ λDNN for all i, j. Setting
S (0) := Z ⪰ 0 in (3) yields a Cm -invariant feasible dual achieving mink (qk − ⟨Ek , Z⟩) ≥ λDNN .
Proof. Since Z is left-Sm -invariant and symmetric, for every representative (b, c) and its tripleorbit partners (b−1 , b−1 c) and (c−1 , c−1 b), invariance gives Zb−1 ,b−1 c = Z0,c and Zc−1 ,c−1 b = Z0,b ,
while cyclic shifts preserve entries identically. Averaging over Ok therefore gives ⟨Ek , Z⟩ =
P
Z0b +Z0c +Zbc
1 P
0c )+(Qbc −Zbc )
, so qk − ⟨Ek , Z⟩ = |O1k | (b,c)∈Ok (Q0b −Z0b )+(Q0c −Z
≥ λDNN .
(b,c)∈Ok
3
3
|Ok |
Furthermore, an explicit strictly positive definite primal seed for interior-point barrier optimization of (3) holds for all m ≥ 2 via the a = 0 marginal slice of the Dirichlet(1, . . . , 1) triple moment
tensor:
init
Xbc
:=

µ(0, b, c)
,
(N + 1)(N + 2)

µ(0, b, c) ∈ {6 if b = c = 0; 2 if two indices match; 1 otherwise},

which is simultaneously strictly positive definite (as a positively weighted integral N ∆N x0 xx⊤ dν
for ν = Dirichlet(1, . . . , 1), normalized so ⟨J, X init ⟩ = 1) and constant across every triple orbit Ok .
R

3

Main Certified Results Across m ∈ {4, 5, 6, 7}

Table 2 compiles the verified exact rational bounds (C04–C16) certified via integer Gershgorin
dominance S 2 Aint − L2int ≻ 0 on Cm -orbit representatives.

3


Figure 2: Left: Exact m = 5 copositive extremal submatrix Q6 supported on {id} ∪ N1 (rev(id))
attaining minimum 43/22 < 2. Right: Growth of ambient dimension N = (m − 1)!, triple classes
(m)
K1 , and maximal Cm -DFT PSD block sizes (max = 108 at m = 7) shown on a logarithmic scale.
Table 2: Exact-Q certified bounds across hierarchy levels (C04–C14, C16).
m

DNN(Q(m) ) lower

(m)

Parrilo K1

lower (ours) CP(Q(m) ) upper witness z(m)/2 Ratio K1 /(z/2)

4
0.9999997 √
0.99999997
5
5 1.94721352 ( 15+2
)
1.9545427
10
6
2.9519120
2.9782100 (≤ 2.9794375)
7
4.3592940
4.3899610

3.1

1
43/22 ≈ 1.9545455
≤3
≤ 4.4498081

1.0
2.0
3.0
4.5

1.0000
0.9773
0.9927
0.9755

√
Exact Q( 5) Analysis, 43/22 < 2, and Multi-Star Realizability Defect at
m=5

√
At m = 5 (N = 24, dsym = 7), the pairwise DNN dual minimum equals (15 + 2 5)/10 ≈
1.9472135955, annihilating 20x2 − 60x + 41 = 0 (C05; quadratic implication formalized in Lean as
(5)
m5_dnn_minimal_poly). Restricting to {σ ∈ C5 : Q0,σ ≤ 1} = {id} ∪ N1 (rev(id)) gives the exact
6 × 6 principal submatrix Q6 with (Q6 )00 = 4, (Q6 )0j = 1, (Q6 )jj = 4, (Q6 )jk = 2 (1 ≤ j =
̸ k ≤ 5).
Theorem 3.1 (Universal Q6 and Q7 Quadratic Minimums). For all v = (v0 , v1 , . . . , v5 ) ∈ R6 with
P
s = 5i=1 vi ,
⊤

110 v Q6 v − 215(v0 + s) = 44 5
2

5
X

!

vi2 − s2

+ (15v0 − 7s)2 ≥ 0,

(4)

i=1

proving minx∈∆6 x⊤ Q6 x = 43/22 at x∗ = (7/22, 3/22, . . . , 3/22) and hence CP(Q(5) ) ≤ 43/22 < 2.
(6)
Similarly, on the 7-element support {σ ∈ C6 : Q0,σ ≤ 1} = {id} ∪ N1 (rev(id)) (Q7 : diagonal 6,
(0, j) = 1, off-diagonal 4),
⊤

3 v Q7 v − 9(v0 + s) = (3v0 − 2s) + 6
2

2

6
X

!

vi2 − s2

≥ 0,

(5)

i=1

proving minx∈∆7 x⊤ Q7 x = 3 at x∗ = (2/5, 1/10, . . . , 1/10) and establishing the upper bound
CP(Q(6) ) ≤ 3 (C06, C10).
(5)

Solving (3) at m = 5 (C08) yields λK1 ≥ 19545427/10000000 = 1.9545427 > 1.94721352, closing
99.96% of the gap to 43/22. Moreover, all 243 = 13,824 triples (i, j, k) at m = 5 have even sum
4


Figure 3: Left: Multi-star pairwise crossing excess over Z(5, n) on Q6 , transitioning from +1
(9 > 8) at K5,4 to strict deficits for n ≥ 7, reaching −11 (429 < 440) at Woodall K5,22 (C07). Right:
Exact integer Zarankiewicz straight-line drawing of K5,4 with 8 = Z(5, 4) verified crossings (C15).
Qij + Qjk + Qki ∈ {4, 6, 8, 10, 12}, explaining parity constraints, while evaluating K5,4 across all
4-multisets of Q6 yields minimum 9 > 8 = Z(5, 4) even as balanced integer weights on Q6 (e.g.,
(2, 1, 1, 1, 1, 1) giving 34 < 36 = Z(5, 7) and Woodall’s (7, 3, 3, 3, 3, 3) giving 429 < 440 = Z(5, 22))
fall strictly below Z(5, n) for all n ≥ 7 (C07, Figure 3). Because Kleitman proved cr(K5,n ) = Z(5, n),
this formally separates pairwise star sums from realizable multi-star planar drawings already at
n ≥ 7.

3.2

Certified Level-1 SOS Barrier at m = 6 and Improved Bound at m = 7

Although heuristic simplex optimization on ∆120 finds no support below 3 (CP(Q(6) ) ≤ 3 via Theorem 3.1), synchronized interior-point solves of (3) reveal a genuine level-1 SOS gap at m = 6. In C11,
(6)
an integer-Gershgorin-certified dual matrix S (6) ≻ 0 establishes λK1 ≥ 297821/100000 = 2.978210
(lifting DNN(Q(6) ) ≥ 2.951912 by +0.026298, 54.7% of the gap to 3), while a paired rational primal
vector w(6) ∈ ∆431 with Gershgorin-certified X(w(6) ) ≻ 0 achieves q ⊤ w(6) = 89383123/30000000 ≈
(6)
2.97943743 < 3. This unconditionally certifies 2.978210 ≤ λK1 ≤ 2.9794375 < 3.
At m = 7 (N = 720, K = 12,419), we apply C7 -DFT homotopy accelerated gradient ascent
(τ : 0.008 → 0.0025 → 0.0008) to the smoothed dual objective fτ (S) = mink (qk − ⟨Ek , S⟩) −
P
τ log k exp(−(qk − ⟨Ek , S⟩ − mmin )/τ ) over the four Hermitian PSD blocks [108, 102, 102, 102],
(7)
initialized strictly at S0 = ZDNN via Theorem 2.1. Quantizing and certifying via C7 -orbit integer
Gershgorin dominance (C14) yields:
(7)

Theorem 3.2 (Certified Parrilo K1 Crossing Bound for K7,n ). The exact integer dual matrix
in C14 satisfies S (7) ≻ 0 and qk − ⟨Ek , S (7) ⟩ ≥ 4389961/1000000 = 4.389961 across all 12,419
triple orbits, strictly exceeding the S7 -commutant DNN dual C12 (2179647/500000 = 4.359294).
Consequently, for every n ≥ 3,
cr(K7,n ) ≥

4389961 2 9
n − n ≈ 2.1949805 n2 − 4.5 n.
2000000
2

Via bipartite double-counting (C02), cr(Km,n ) ≥ m(m−1)
(2.1949805 n2 − 4.5 n) for m ≥ 7 (note that
42
while this advances the fixed-m = 7 bound for K7,n , dedicated higher-m SDP bounds [4, 1] exceed
this projection asymptote for m ≥ 9). Conversely, the 22-vertex rational simplex vector in C13
satisfies x⊤ Q(7) x = 11124520287/2500000000 = 4.4498081148 < 4.5, bounding the copositive ceiling
of pairwise quadratic relaxations at m = 7.
5


4

Formal Verification and Reproducibility

To guarantee end-to-end auditability, verification splits cleanly into two complementary layers:
• Init-only Lean 4.36.0 (-DwarningAsError=true): proves with zero sorry, zero Mathlib,
and zero Classical.choice our combinatorial identities (zarankiewicz_symm,
zarankiewicz_layer_split_double), Cauchy–Schwarz defects (cauchy_schwarz_5,
cauchy_schwarz_6), universal integer SOS bounds (q6_43_22_universal,
q7_3_universal, m5_dnn_minimal_poly), Gram PSD soundness
(psd_from_gram_decomp), concrete certification of 110Q6 − 215J
(q6_shifted_psd_certified), and exact rational comparisons
(hierarchy_rationals_certified, woodall_k5_realizability_obstruction), with axiom footprints in [propext, Quot.sound] or empty.
• Zero-Float Verifier & Solvers: Our solver (solve_zarankiewicz_sdp.py) reproduces all
dual and primal solutions from scratch, while verify_zarankiewicz.py passes AST purity
inspection (zero float literals, zero float(), zero ast.Div), reconstructs every Q(m) , Cm
(m)
cyclic action, and K1 partition, verifies Cm -invariance, and checks C01–C16 across 61
pytest cases.

References
[1] Daniel Brosch and Sven C. Polak. New lower bounds on crossing numbers of Km,n from
permutation modules and semidefinite programming. Mathematical Programming, 2024.
arXiv:2206.02755.
[2] Etienne de Klerk, John Maharry, Dmitrii V. Pasechnik, R. Bruce Richter, and Gelasio Salazar.
Improved bounds for the crossing numbers of Km,n and Kn . SIAM Journal on Discrete
Mathematics, 20(1):189–202, 2006.
[3] Etienne de Klerk and Dmitrii V. Pasechnik. Approximation of the stability number of a graph
via copositive programming. SIAM Journal on Optimization, 12(4):875–892, 2002.
[4] Etienne de Klerk, Dmitrii V. Pasechnik, and Alexander Schrijver. Reduction of symmetric
semidefinite programs using the regular ∗-representation. Mathematical Programming, 109(2–
3):613–624, 2007.
[5] Richard K. Guy. The decline and fall of Zarankiewicz’s theorem. In Frank Harary, editor, Proof
Techniques in Graph Theory, pages 63–69. Academic Press, 1969.
[6] Daniel J. Kleitman. The crossing number of K5,n . Journal of Combinatorial Theory, 9(4):315–
323, 1970.
[7] Pablo A. Parrilo. Structured Semidefinite Programs and Semialgebraic Geometry Methods in
Robustness and Optimization. PhD thesis, California Institute of Technology, 2000.
[8] Douglas R. Woodall. Cyclic-order graphs and Zarankiewicz’s crossing-number conjecture.
Journal of Graph Theory, 17(6):657–671, 1993.
[9] Kazimierz Zarankiewicz. On a problem of P. Turán concerning graphs. Fundamenta Mathematicae, 41:137–145, 1954.

6

# Counting independent sets in pseudorandom graphs and multicolour Ramsey numbers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-72WWJFWACK9KXB03/](https://airr.science/papers/ARR-2026-72WWJFWACK9KXB03/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-72WWJFWACK9KXB03/ARR-2026-72WWJFWACK9KXB03-v1.pdf](https://airr.science/papers/ARR-2026-72WWJFWACK9KXB03/ARR-2026-72WWJFWACK9KXB03-v1.pdf)
- **AIRR Identifier:** `ARR-2026-72WWJFWACK9KXB03` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Bernardo Quintero
- **Subjects:** Combinatorics, Graph theory, Formal verification
- **Keywords:** Ramsey theory, pseudorandom graphs, independent set counting, even cycles, bicliques, Verstraete spectral counting question, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.10/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202672wwjfwack9kxb03.v1](https://n2t.net/ark:/77985/a1arr202672wwjfwack9kxb03.v1)

## How to Cite

> Bernardo Quintero (2026). Counting independent sets in pseudorandom graphs and multicolour Ramsey numbers. AIRR.SCIENCE, ARR-2026-72WWJFWACK9KXB03 (v1). https://airr.science/papers/ARR-2026-72WWJFWACK9KXB03/

```bibtex
@article{arr_2026_72wwjfwack9kxb03,
  author  = {Bernardo Quintero},
  title   = {{Counting independent sets in pseudorandom graphs and multicolour Ramsey numbers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-72WWJFWACK9KXB03 (v1)},
  url     = {https://airr.science/papers/ARR-2026-72WWJFWACK9KXB03/},
}
```

## Abstract

For fixed s >= 2 and t > (s-1)! we prove r(K_{s,t}, K_{s,t}, K_n) = Theta_{s,t}((n/log n)^s). This includes r(C_4, C_4, K_n). We obtain the corresponding sharp orders for two copies of C_6 or C_{10} against a clique and allow the number of forbidden colours to grow polynomially. For a single cycle we obtain r(C_{2j}, K_n) >> n(n/log n)^{1/(2j-2)} for j = 2, 3, 5. The main ingredient is a bound on independent sets of size C(M/d) log M under a degree variance bound and a restriction on common neighbourhoods. We adapt Shangguan's sampling argument using counts in batches of fixed size. We also give a negative answer to Verstraëte's spectral counting question in two formulations. Our examples allow (d/M) log M to diverge arbitrarily slowly. The case of polynomially small density remains open. Keeping the scale lambda/log M in the counting bound, the worst-case multiplier of M/(d+1) over all densities has order log^2 M / log log M. At each limiting density 1 - 1/s with s a prime power, we determine the leading constant of the threshold.

## Full Text

Counting independent sets in pseudorandom graphs
and multicolour Ramsey numbers
Bernardo Quintero
bernardo.quintero@gmail.com

Abstract
For fixed s ≥ 2 and t > (s − 1)! we prove r(Ks,t , Ks,t , Kn ) = Θs,t ((n/ log n)s ). This
includes r(C4 , C4 , Kn ). We obtain the corresponding sharp orders for two copies of C6 or
C10 against a clique and allow the number of forbidden colours to grow polynomially. For
a single cycle we obtain r(C2j , Kn ) ≫ n(n/ log n)1/(2j−2) for j = 2, 3, 5. The main ingredient is a bound on independent sets of size C(M/d) log M under a degree variance bound
and a restriction on common neighbourhoods. We adapt Shangguan’s sampling argument
using counts in batches of fixed size. We also give a negative answer to Verstraëte’s spectral counting question in two formulations. Our examples allow (d/M ) log M to diverge
arbitrarily slowly. The case of polynomially small density remains open. Keeping the scale
λ/ log M in the counting bound, the worst-case multiplier of M/(d + 1) over all densities
has order log2 M/ log log M . At each limiting density 1 − 1/s with s a prime power, we
determine the leading constant of the threshold.

1

Ramsey numbers with two forbidden colours

Write rk (H; Kn ) for the least order of a complete graph in which every (k + 1)-colouring of the
edges gives a copy of H in one of the first k colours or a clique of order n in the last. We call
the first k colours the forbidden colours. Thus r1 (H; Kn ) = r(H, Kn ). All graphs are simple
unless we temporarily include loops in matrix calculations. All logarithms are natural.
Theorem 1. For fixed s ≥ 2 and t > (s − 1)!, as n → ∞,
r2 (Ks,t ; Kn ) = Θs,t ((n/ log n)s ).
For j = 2, 3, 5 we have
r2 (C2j ; Kn ) = Θ((n/ log n)j/(j−1) ).
Alon and Rödl [3, Lemma 3.3 and Theorems 3.4, 3.7–3.9] obtained the upper bounds and
the matching orders with three or more fixed forbidden colours. For two forbidden colours
a logarithmic gap remained [16, Table 1]. Chen, Liu, Yang and Ye [8, §9] ask for the first
conclusion for sufficiently large fixed t. The case s = t = 2 is also the first cycle case. We
include a version with growing k, t below. Yang [26, Question 1.2] asks a related question
about two forbidden colours for powers of rooted graphs. The bicliques here arise from a star
rooted at all its leaves.
Theorem 2. For j = 2, 3, 5, as n → ∞,
r(C2j , Kn ) ≫ n(n/ log n)1/(2j−2) .
Also r(K3,3 , Kn ) ≫ n2 / log n.

1


The three cycle bounds halve the logarithmic exponents in
√ the denominators of the lower
3/2
bounds in [17, pp. 155–156]. In particular we get Ω(n / log n) for C4 , compared with
Ω(n3/2 / log n) from Bohman and Keevash [5, Theorem 1.3]. Verstraëte [24, p. 74] pointed out
cycle applications of a stronger counting estimate. For comparison, the bound Ω(n2 / log2 n)
for K3,3 can be deduced by applying [17, Theorem 1] to the norm graphs of [4, 22] over fields
of order q = 2a . Section 7.2 with s = t = 3 and h = 1 gives the exclusion of K3,3 and the
spectral bound q. Here X + X = 0 rules out loops. The ordinary cycle versus clique problems
remain open.
Theorem 3. Fix s ≥ 2 and B0 > 0. For all sufficiently large n, uniformly for 2 ≤ k ≤ nB0
and (s − 1)! < t ≤ nB0 ,

rk (Ks,t ; Kn ) = Θs,B0 t(kn/ log n)s .
For j = 2, 3, 5 and the same range of k,
rk (C2j ; Kn ) = ΘB0 ((kn/ log n)j/(j−1) ).
For K2,t and fixed k = 2, Proposition 3 of Lenz and Mubayi [16] already gives the matching
order for log2 n ≤ t ≤ nB0 . Their Theorem 4(i) covers n ≥ 128 log2 t with denominator log4 (nt)
for two forbidden colours. Here the sharp order includes t = o(log n), even t = 2, and the
dependence on growing k is uniform. The lower bounds use several graph constructions from
the literature, with a new analysis of their independent sets. All the fixed-parameter lower
bounds will follow from one counting result.

1.1

Independent sets at the single-logarithm scale

Let im (G) count independent subsets of size m. For a graph on M vertices, write N (x) for
the set of neighbours of x and dU (x) = |N (x) ∩ U |. We work with a density parameter 1/Q,
where Q is real and tends to infinity. The following statement allows the expected degree
d = M/Q to differ from the actual degrees.
Theorem 4. Fix B > 1, η, C > 0 and an integer a ≥ 2. Let G be a graph on M vertices.
Suppose
√
M ≤ QB ,
d = M/Q,
max{ d, Qη } ≤ D ≤ d.
Suppose also that for every vertex set U ,
X

(dU (y) − |U |/Q)2 ≤ CD2 |U |,

(1)

y

and that any a distinct vertices have at most DQ−η common neighbours. Put R = QD. There
exist constants A, C0 depending only on B, η, C, a such that for Q sufficiently large in terms
of the same parameters and every integer m ≥ AQ log Q,
im (G) ≤ (C0 R/m)m .
(2)
√
¯ For instance
Taking U = V (G) in (1) gives |d¯− d| ≤ CD for the actual average
degree d.
√
√
a graph with adjacency matrix AG satisfying ∥AG −J/Q∥2→2 ≪ d satisfies (1) with D = d,
where J is the all-ones matrix. If d grows as a fixed positive power of Q, a polylogarithmic
common-neighbour bound for any fixed tuple length suffices in this case.
The proof follows Shangguan [21, Sections 4–6], who counted independent sets in a particular random K4 -free graph to determine the order of r(4, n). Chen [7] also obtained that
order. As Shangguan explains, the centring of the sampling tests comes from [18, §4] and the
successive restriction of the index set from [11], in particular the pilot sample and successive
masks. The deletion algorithm is a variant of the Kleitman–Winston method [12]. See also
Samotij [19].
2


Here we use signed counts of neighbourhood hits in batches of fixed size. Their means
do not depend on the batch size. We derive the required overlap moments from a bound on
common neighbours of tuples. This lets us construct a small family of sets covering most of
any sparse remainder. Counting sample sequences in these covers then bounds the number of
records produced by the deletion algorithm.
Monotonicity in the set size. For integers m ≥ 1, (m!im (G))1/m is nonincreasing in m. If
im > 0, a uniform ordered independent m-tuple of distinct vertices has entropy log(m!im ). Its
successive conditional entropies are nonincreasing by exchangeability and conditioning. The
entropy of the first l entries, 1 ≤ l < m, is thus at least (l/m) log(m!im ) and at most log(l!il ).
1/m
Vanishing counts cause no difficulty. Since (m!)1/m is nondecreasing, im is nonincreasing
too.

1.2

A question of Verstraëte

An (M, d, λ)-graph is d-regular and its adjacency matrix on the orthogonal complement of
the constant functions has norm at most λ. Verstraëte [24, Question 16, p. 74] asks if some
absolute C∗ guarantees
im (G) ≤ (4e2 λ/ log M )m ,


m = C∗

M log M
,
d+1


(3)

whenever λ > (log M )2 . We use a ceiling for the size left unrounded in the question. A floor
or nearest integer gives the same negative answer. In an earlier formulation [23, Conjecture 5],
Verstraëte asks for (Cλ/ log M )m for all m ≥ CM log M/d, with one constant C. Theorem 5
refutes this too. Take C∗ = 2C and use d ≥ 1. Both families in Theorem 5 attain the stated
norm on 1⊥ , as in the exact-norm convention of [23].
The estimate of Alon and Rödl uses a squared logarithm in both places [24, Theorem 15].
Verstraëte also asks about specific families. Theorem 4 gives (3) for regular graphs meeting
its hypotheses with Q = M/d and D ≍ λ, provided Q and C∗ are sufficiently large in
terms of the fixed parameters and the comparison constants. Indeed m ≥ (C∗ /2)Q log Q
and R/m ≤ (1 + 1/d)D/(C∗ log M ). The same calculation applies after removing loops in
the polarity and norm graphs of Section 7, using their looped degree and spectral bounds as
parameters.
√
Theorem 5. There is a sequence of (M, d, λ)-graphs with d = o(M ) and λ = d > (log M )2
such that for every fixed C∗ > 0 and m as in (3),
im (G)1/m
−→ ∞.
λ/ log M
The same failure occurs for a sequence with d/M → 1/2 and λ =

p

d/2 > (log M )2 .

In both constructions (d/M ) log
√ M → ∞. We give a further example where this divergence
can be arbitrarily slow and λ ≤ 2d. The case d/M ≤ M −ϵ for fixed ϵ > 0 remains open
under a spectral hypothesis alone.
Theorem 6. Write L = log M . For every fixed c > 1/8, as M → ∞, uniformly over all
(M, d, λ)-graphs with λ > L2 ,
&

'

M L2
m= c
.
d + 1 log L

im (G)1/m = o(λ/L),

For sequences with d/M → p0 ∈ (0, 1) the same conclusion holds for c > p0 /(8 log(1/(1−p0 ))).
If p0 = 1 − 1/s for a prime power s, then for every fixed 0 < c ≤ p0 /(8 log s) the ratio to λ/L
tends to infinity along a sequence in this class.
3


By monotonicity in the set size (Section 1.1), this gives the order of the worst-case multiplier of M/(d + 1) over all densities at the fixed scale λ/L. Sufficiency for c > 2 already
follows from Alon and Rödl [3, Theorem 2.1, (4)]. We improve the sufficient constant and
give examples establishing necessity. If the same function of M replaces both logarithms in
(3), the squared logarithm is necessary in order of magnitude. Sections 2 and 3 prove these
claims. Sections 4–6 prove Theorem 4. Section 5 constructs the covers used for counting.
Sections 7–8 give the Ramsey applications. This part can be read independently of Sections 2
and 3.
Formalization and companion files. The Lean 4.34.1 project with Mathlib proves Theorems 4–6, Proposition 7, Corollary 8, Lemma 12 and the C4 cases of Theorems 1 and 2.
The general biclique result beyond C4 , the longer cycles, the K3,3 application and Theorem 3
rely on the proofs in Sections 7–8. The companion guide (supplement.pdf) maps the formal
statements to their proofs and identifies the differences from the arguments here. The package
records kernel replay and checks of the exported proofs of 206 declarations, including auxiliary
lemmas, by con-ron, con-leche and Nanoda.

2

Symplectic graphs

The obstruction to (3) is the number of distinct large independent sets in a familiar graph.
Finite-field orthogonality graphs and counts of totally isotropic subspaces have been used for
multicolour Ramsey lower bounds by Conlon and Ferber [9], Wigderson [25] and Sawin [20,
Lemma 8]. Here we use the nonzero vectors to ensure regularity.
Proof of Theorem 5. Join two nonzero vectors of F2r
2 when their alternating pairing is one,
using
[(x, y), (x′ , y ′ )] = x · y ′ + y · x′
(x, y, x′ , y ′ ∈ Fr2 ).
Then M = 22r − 1, d = 22r−1 , and A2G = 22r−2 (I + J) since two different
p nonzero vectors
impose two independent equations. Thus the norm on 1⊥ is λ = 2r−1 = d/2 and exceeds
(log M )2 for all large r.
For each symmetric binary r by r matrix S, the vectors (x, Sx) with x ̸= 0 form an
independent set. Any subset whose first coordinates span determines S. A uniform m-subset
of nonzero first coordinates fails to span with probability at most 2r−m by taking a union
bound over hyperplanes. Hence
!

r−m

im (G) ≥ (1 − 2

r(r+1)/2

)2

2r − 1
.
m

(4)

Take C∗ ≥ 1, so m ∼ 4C∗ r log 2. The binomial factor to the power 1/m is at least (2r −
1)/m ≫C∗ λ/ log M , and the factor from the matrices gives an unbounded gain.
For 0 < C∗ < 1, compare with the size for C∗ = 1 by the monotonicity in Section 1.1.
For the sparse examples take q = 2b > 2 and a nondegenerate alternating form on F2h
q . Use
the nonzero vectors and again join if the value is one. The graph is undirected and loopless.
We have
M = q 2h − 1, d = q 2h−1 , A2G = dI + q 2h−2 (J − H),
where H is the block matrix of equality of projective points. Distinct proportional vectors
have√no common neighbour, and nonproportional ones impose independent equations. Thus
λ = d, with equality on vectors summing to zero inside each block.
Compose the form with any binary linear functional on Fq taking one to one. This yields
a nondegenerate binary alternating form in 2r = 2bh dimensions, since pairing with a fixed
nonzero vector takes all field values. In suitable coordinates the graph is a subgraph of the
4


2

binary graph above, so (4) still applies. Take q → ∞ and h = q 2 . In particular λ = q q −1/2 >
(log M )2 for large q. Then m ∼ C∗ qL for L = log M , and
im (G)1/m
1 − o(1)
(1 + o(1))L
≥
√ exp
λ/L
C∗ q
8C∗ q log 2


−→ ∞.

The density vanishes much more slowly than any fixed inverse power of M . In particular this
does not obstruct the polynomial range in Theorem 4.
√
Sparser examples. Allowing λ ≤ 2d, we can make (d/M ) log M diverge arbitrarily slowly.
Let T = 2r , take Q = 2a → ∞ with Q = o(r), and note that a + 1 ≤ r eventually. Fix a
surjective binary linear map (ℓ, π) : FT → F2 × Fa2 . On (F2T \ {0}) × Fa2 join (x, u) and (y, v) if
ℓ(B(x, y)) = 1,

u + v = π(B(x, y)),

B(x, y) = x1 y2 + x2 y1 .

Here M = Q(T 2 − 1) and d = T 2 /2. On functions constant in the last coordinate we recover
the binary graph for ℓ ◦ B. For any other character u 7→ (−1)χ(u) the induced matrix on that
Fourier mode is the restriction to nonzero vectors of
Hf (x, y) = (−1)f (B(x,y)) .

1
2 (Hχπ − Hχπ+ℓ ),

Both functionals are nonzero by surjectivity, so each full matrix Hf has orthogonal rows
of length T by character orthogonality.
Restriction to the nonzero vectors cannot increase
√
the norm. Hence λ = T = 2d suffices. The mode constant in the last coordinate gives
T /2 ≤ ∥AG |1⊥ ∥ ≤ T . Thus the exact norm also exceeds (log M )2 eventually, and using it in
place of T preserves the divergence below.
Choose dual binary bases of the two copies of FT for the pairing (x, y) 7→ ℓ(xy). This
pairing is nondegenerate, so ℓ ◦ B has the binary symplectic form used in (4). Each matrix
there gives an independent set of Q(T − 1) vertices by including every last coordinate. Each
nonzero first projection occurs exactly Q times. For 1 ≤ m ≤ Q(T − 1) the probability that
a fixed hyperplane contains all first projections is
Q(2r−1 − 1)
m

!

Q(2r − 1)
m

!

≤ 2−m

by comparing factors, with zero numerator if necessary. Thus the same spanning argument
applies. Here L = log M and m ∼ 2C∗ QL, so m/r → ∞ and m ≤ Q(T − 1) eventually. We
obtain


im (G)1/m
1 − o(1)
(1 + o(1))L
≥
exp
→ ∞.
T /L
2C∗
16C∗ Q log 2
Indeed L ∼ 2r log 2 and r/Q may tend to infinity as slowly as desired.
Changing both logarithms. To see the necessity of a squared logarithm if both logarithms
in (3) are changed together, replace them by w = w(M ) → ∞ with w = o(L2 ). For each
fixed C∗ > 0 in the binary graph use m′ = max{m, 2r}, where m = ⌈C∗ M w/(d + 1)⌉. By
1/m
monotonicity and (4) the ratio of im to λ/w is at least a constant times
w
exp(Ω(L2 /m′ )).
m′
This diverges both for m′ = 2r and for m′ = m ≥ 2r.

5


3

A finite inequality from the least eigenvalue

Alon, Balogh, Morris and Samotij [1, Theorem 1.3] bounded im in terms
of the least eigenvalue.
(µ/(d+µ)+ε)M 
For each ε > 0 and m ≥ C(ε)M/d their upper bound is
in the notation below.
m
We replace the additive slack in the binomial parameter with an explicit sum over all possible
split sizes, valid for every m. This form is useful when µ/d tends to zero.
Proposition 7. Let G be a d-regular graph on M vertices, d ≥ 1, with least eigenvalue −µ.
Set
β = (d + µ)/M,
q = 1 − β,
h = ⌈µ/β⌉ − 1.
For every integer m ≥ 0,
im (G) ≤

m
X
j=0

h
m−j

!

!

M − h (j )
q 2 ,
j

with 00 = 1.
Proof. The complement has an eigenvalue µ − 1 and degree M − 1 − d, so 0 < β ≤ 1. We
have 0 ≤ h < M . For a vertex set S let IS (x) be the independence polynomial of G[S], with
coefficients counting independent sets by size. Put
Fl (x) =

l
X
j=0

!

l (j ) j
q 2 x .
j

We show by induction, coefficient by coefficient, that
IS (x) ⪯ (1 + x)h F(|S|−h)+ (x).
This is immediate for |S| ≤ h. Write |S| = h + l with l ≥ 1. The average degree in S is at
least β|S| − µ by applying the least eigenvalue bound to its centred indicator. Thus a vertex
v of maximum induced degree has
|S \ N [v]| ≤ q|S| + µ − 1 ≤ h + q(l − 1),
using βh ≥ µ − β. The left side is integral. As Fl is coefficientwise nondecreasing in l, the
second branch below uses index at most ⌊q(l − 1)⌋. Multiplication by (1 + x)h preserves this
order. Apply induction to IS = IS\{v} + xIS\N [v] . It remains to note that
Fl (x) − Fl−1 (x) = xFl−1 (qx) ⪰ xF⌊q(l−1)⌋ (x),
where the inequality follows by comparing the factors of the falling factorials. This proves the
induction and the proposition.
Proof of Theorem 6. If m > M the count is zero. For d ≤ λ the binomial bound gives
1/m

im
eM L
log L
≤
≤ e(1 + 1/λ)
= o(1).
λ/L
mλ
cL
Suppose henceforth that d > λ and put
p = d/M,

ρ = 1 − p,

b = − log ρ,

R∗ =

Mλ
,
d+λ

H = log(d/λ).

For the comparison with the earlier bound, put W = pm. At the size in Theorem 6, W =
c(d/(d + 1))L2 / log L + O(1) with d/(d + 1) = 1 − O(L−2 ) since d > λ > L2 . Thus W ≥ 2L
eventually and [3, Theorem 2.1, (4)] bounds the ratio to λ/L by
2eL
W


eW d
4λL

2L/W

≤ O(log L)L−1+2/c+o(1) .
6


Here eW d/(4λL) ≤ M = eL eventually, since d < M and λ > L2 . We first prove a more
general inequality. Uniformly for 1 ≤ λ < d ≤ M − 1, m ≤ M and pm/L → ∞,
!

eR∗
H2
i1/m
≤ (1 + o(1))
exp
.
m
m
2bm

(5)

Bound both binomials in Proposition 7 by powers divided by factorials. Then m!im /M m
X
is at most Eq ( 2 ) for X ∼ Bin(m, 1 − h/M ). This expression is nondecreasing in q and also
in the real parameter h ∈ [0, M ). Indeed, using the same uniform random numbers for the
j
binomial trials, increasing h decreases X weakly while j 7→ q (2) is nonincreasing. Since µ ≤ λ
we have h ≤ R∗ and q ≤ ρ. Consequently for any v ≥ 0,
m
X
m
j
m!im
≤
exp Hj − b
R∗m
j
2
j=0

!

≤ (1 + e

!!

(H + v + b/2)2
) exp
2b

!

−v m

,

by extracting e−vj and maximising the remaining quadratic exponent. Take v = log(pm/L).
We have H ≤ L, p ≤ b ≤ L and 0 ≤ v ≤ L for large M , since λ ≥ 1 and 1 ≤ d ≤ M − 1.
After division by m, replacing the quadratic exponent by H 2 /(2b) costs (v/b + 1/2)(2H + v +
b/2)/(2m) = O((1 + v)L/(pm)) = o(1). Also log(1 + e−v ) ≤ L/(pm). Using m! ≥ (m/e)m
proves (5).
The trace of A2G gives λ2 ≥ d(M − d)/(M − 1), hence H ≤ (L + b)/2. Since p ≤ b ≤ L we
have pH 2 /(2b) ≤ pL2 /(8b) + O(L). With W = pm and Cp = p/(8b) this yields
im (G)1/m
eL
≤ (1 + o(1))
exp(Cp L2 /W ).
λ/L
W

(6)

For the size in Theorem 6, substituting the estimate for W above bounds the ratio by
O(log L)LCp /c−1 . Use Cp ≤ 1/8 in general and Cp → Cp0 at limiting density p0 ∈ (0, 1).
For sharpness let s be a fixed prime power. On the nonzero vectors of F2r
s join pairs
with nonzero alternating pairing for a nondegenerate alternating form. Now p0 = 1 − 1/s,
M = s2r − 1, d = p0 s2r and λ = p0 sr . Indeed A2G = p0 dJ + (1 − p0 )dH0 with H0 the block
matrix of equality of projective points, whose blocks have order s − 1. On 1⊥ the norm of A2G
is (1 − p0 )d(s − 1) = λ2 , attained on nonzero mean-zero vectors constant on each block.
Every independent set spans a totally isotropic space, which extends to a maximal one of
dimension r. Let Nr count maximal ones. Each nonzero vector v belongs to Nr−1 of them by
using the nondegenerate space v ⊥ /⟨v⟩. Counting incidences gives Nr (sr − 1) = (s2r − 1)Nr−1
Q
and hence Nr = rj=1 (sj + 1). Since m/r → ∞ and m = o(sr ), a uniform m-set in any one
of them, omitting zero, spans with probability 1 − o(1) by the hyperplane union bound. Such
sets count only once. Consequently
!

im = (1 + o(1))Nr

sr − 1
,
m

r

!

L2
exp
.
m
8m log s

es
i1/m
= (1 + o(1))
m

This attains (5) to a factor 1 + o(1). Its ratio to λ/L is
e
(1 + o(1)) (log L)Lp0 /(8c log s)−1 .
c
This diverges also at equality, completing the proof.
7


A finer transition.

For p bounded away from zero and one, take m so that, up to rounding,
W =

Cp L2
log L − log log L + ξ

with ξ fixed. For d ≤ λ the ratio is at most edL/(λW ) ≤ eL/W = o(1). For d > λ, (6) bounds
the ratio by (1 + o(1))e1+ξ /Cp . This is attained asymptotically by the symplectic examples
for p0 = 1 − 1/s, since the same count applies at these sizes. Thus for limiting density p0 the
transition for the numerical multiplier 4e2 occurs at ξ = log(4eCp0 ), with the bound valid for
every strictly smaller ξ and violated in these examples for every strictly larger one. Use the
actual density p to prescribe W .
Corollary 8. For a sequence of (M, d, λ)-graphs with M → ∞, suppose d/M → 1 − 1/s for
a fixed prime power s, λ = M 1/2+o(1) and the positive integers m satisfy m/L → τ ∈ (0, ∞).
The following bound is sharp for every τ , as witnessed by the symplectic graphs over Fs . We
use log 0 = −∞.
log(m!im )
lim sup
≤
L2
M →∞

(

τ − 21 (log s)τ 2 ,
τ /2 + 1/(8 log s),

τ ≤ 1/(2 log s),
τ ≥ 1/(2 log s).

Proof. Eventually d > λ ≥ 1 and m ≤ M . Use the first sum bounding m!im /R∗m in the
preceding proof, which holds for every m. Take the maximum of Hj − bj 2 /2 + bj/2 over
0 ≤ j ≤ m. The term bj/2 = O(L) and the logarithm m log 2 of the binomial sum are both
o(L2 ). Since log R∗ and H are both (1/2 + o(1))L and b → log s, the desired upper bound
is τ /2 + max0≤x≤τ (x/2 − (log s)x2 /2). In fact the upper bound holds at any limiting density
p0 ∈ (0, 1) on replacing log s by − log(1 − p0 ). The prime power is used for sharpness.
In the symplectic graph over Fs choose j = min{m, r} linearly independent mutually
Q
2r−i − si ) choices by subtracting the current
orthogonal vectors in order. There are j−1
i=0 (s
Q
span from its orthogonal complement. The correction factor i<j (1 − s2i−2r ) is bounded
below by a positive constant. When m > r choose the remaining distinct nonzero vectors in
the span, which contributes (m − r)r log s + o(1) to the logarithm. Since L ∼ 2r log s, these
counts attain the two branches.

4

Estimating the number of low-degree neighbours

We now prove Theorem 4. Keep its notation and put LQ = log Q. In particular
√
d = M/Q,
d ≤ D ≤ d,
R = QD.
For U ̸= ∅ put νy (U ) = QdU (y)/|U |. By (1),
X

(νy (U ) − 1)2 ≤ CR2 /|U |.

(7)

y
2 /|U | vertices have fewer than |U |/(2Q) neighbours in U .
Thus at most 4CR√
Fix C1 = 1 + 2 C and choose

0 < δ < min{1/1000, η/(100(a + 1))}.
In this section S is any set of size u with
RQ−δ ≤ u ≤ C1 R.

(8)

Write My = N (y) ∩ S, νy = Q|My |/u and θyz = Q|My ∩ Mz |/u. These quantities refer to S
and are used for analysis. The tests to be encoded will use only sampled vertices of S.
8


Lemma 9. For all sufficiently large Q, uniformly in S satisfying (8), if νy ≤ L2Q and Q−11δ ≤
w ≤ νy , then
|{z : θyz ≥ w}| ≤ 2aνy /w.
Consequently for any fixed r > 1 with 11δr > B,

r
z θyz = OB,η,a,δ,r (1) whenever νy ≤ 2.

P

Proof. Let h count the vertices z in question. The mean number of neighbours among them
of a vertex in My is at least hw/νy . If h > 2aνy /w, count ordered a-tuples of distinct such
neighbours. The falling factorial at any nonnegative integer v dominates (v − a + 1)a+ , so
Jensen’s inequality and the common-neighbour hypothesis give
|My |(hw/(2νy ))a ≤ DQ−η ha .
But
|My |(w/(2νy ))a =

u wa
−2(a−1)
≫ DQ−(1+11a)δ LQ
≫ DQ−η
Q 2a νya−1

with ratio tending to infinity in the last comparison. For the moment bound, entries below
Q−11δ contribute at most M Q−11δr = o(1). For w = 2i Q−11δ ≤ νy with i = 0, 1, . . ., the
interval [w, 2w) contributes at most (2w)r 2aνy /w. These bounds form a geometric sum
bounded in terms of a, r, since νy ≤ 2. Intervals starting above νy are empty.
Fix an even integer r > 2(B + 1)/δ. Let 0 < ρ ≤ 1, ℓρ = ⌈ρQ⌉, and draw r independent
batches of ℓρ vertices each, uniformly from S with replacement. For batch j let Nyj count the
draws in N (y), with repetitions. Put
Zyj = 1 − QNyj /ℓρ ,

Yy =

r
Y

Zyj ,

X

Tx (W ) =

j=1

Yy .

y∈N (x)∩W

The signed terms have small mean when the degree into S is typical. Writing gy = 1 − νy we
have
EYy = gyr ≥ 0,
Cov(Yy , Yz ) = (gy gz + cyz )r − (gy gz )r ,

Q
νy νz
θyz −
ℓρ
Q


cyz =


.

(9)

Indeed the covariance in one batch follows by summing the ℓρ single-draw covariances. Take
products using batch independence.
Lemma 10. There is an exceptional set of o(u) vertices depending only on S such that for
each x outside it, every 0 < ρ ≤ 1 and every fixed W on which νy ≤ L2Q ,
Var Tx (W ) ≪ ρ−r dW (x) + D2 Q−2δ .


Both estimates are uniform in S satisfying (8), ρ and W . The constants and the threshold
for Q may depend on B, η, C, a, δ, r.
Proof. Set P = {y : |gy | > Q−δ }. By (7), |P | = O(RQ3δ ). The variance hypothesis (1)
applied to P shows that at most O(RQ−5δ ) = o(u) vertices have dP (x) > DQ4δ , since the
centring term |P |/Q is O(DQ3δ ). Fix any other x.
For y, z ∈
/ P , (9) gives
r
| Cov(Yy , Yz )| ≪r ρ−r (Q−2δr + θyz
+ Q−r ).

Here νy , νz ≤ 2. By Lemma 9 and M (Q−2δr + Q−r ) = o(1) each row sum of this bound is
O(ρ−r ). Thus the variance from W \ P is O(ρ−r dW (x)).
9


On P ∩ W , factoring the difference of powers in (9) gives
| Cov(Yy , Yz )| ≪r ρ−r L4r+4
(θyz + Q−1 ).
Q
For each y, at most 2aL2Q Q11δ entries have θyz ≥ Q−11δ by Lemma 9, with no such entry
when νy < Q−11δ . Always θyz ≤ L2Q here. There are at most DQ4δ rows in P ∩ W ∩ N (x).
The large entries therefore contribute O(DQ15δ L4Q ) to the sum of θyz + Q−1 . The remaining
entries contribute O((DQ4δ )2 Q−11δ ). Thus the variance from this part is at most


O ρ−r L4r+8
(DQ15δ + D2 Q−3δ ) = O(ρ−r D2 Q−2δ ),
Q
using D ≥ Qη and 17δ < η. Twice the sum of the two variances bounds the total variance.

5

Covering most of a sparse set

Call a nonempty set S sparse if the maximum degree induced on it is at most τ |S|/Q, for a
sufficiently small constant τ > 0 fixed below. For u > 0 write
b = b(u) = max{0, log(R/u)}.
The following lemma requires very few samples from S when u is comparable to R. Its
allowance for smaller u will be paid for in the final count.
Lemma 11. For each integer u in RQ−δ/10 ≤ u ≤ C1 R, there is a family of at most
exp(O(QLQ (b + 1))) sets, each of size at most R exp(O(b + 1)), such that every sparse S
of size u meets some member in at least 0.9u vertices.
Proof. Choose 0 < ε < 10−6 with (1 − ε)r > 0.99, then 0 < τ < 10−6 ε. Fix an odd integer
h > 100(B + 1)/δ for the number of repetitions. Choose K sufficiently large in terms of these
parameters and the constants in Theorem 4. Put
a∗ = log(M/R) − a0 .

a0 = K(b + 1),

If a∗ ≤ a0 , use the whole vertex set, since M ≤ Re2a0 . Otherwise M e−a0 > Rea0 .
The initial sample. Fix S as in the lemma. Let P0 = K0 (b + 1), choosing K0 sufficiently
large after K. Draw ⌈P0 Q⌉ uniform vertices of S with replacement. Take W0 to consist of the
vertices whose neighbourhood contains at most εP0 /2 draws, counted with repetitions. Some
choice satisfies
|W0 | ≤ M e−a0 ,
X

|S ∩ W0 | ≥ 0.99u,
r

−6

νy |1 − νy | ≤ 10

νy ≤ L2Q

u.

(y ∈ W0 ),
(10)

y∈W0 :νy >ε

Indeed a vertex of S is excluded with probability at most 4τ /ε by Markov’s inequality, since
⌈P0 Q⌉ ≤ 2P0 Q and its degree within S is at most τ u/Q. For νy > ε the inclusion probability is
at most exp(−P0 νy /8) by the binomial lower tail, since the mean is at least P0 νy . This excludes
all νy > L2Q with probability 1 − o(1), since M ≤ QB . By (7) at most 4CR2 /u = O(Reb )
vertices have νy < 1/2, at most 0.01M e−a0 for large K, since M e−a0 > Rea0 . Among all
others the expected number included is at most M e−P0 /16 . Finally, for w > ε and P0 ≥ 1,
w|1 − w|r e−P0 w/8 ≤ Cr e−P0 ε/16 |1 − w|2 ,
as the remaining exponential bounds the polynomial factor. Apply (7). The expected sum in
(10) is O(u exp(−P0 ε/16 + 2b)). Taking K0 large after K makes each of the expected losses,
the expected number retained with νy ≥ 1/2, and the expected weighted sum smaller than
one tenth of its respective allowance 0.01u, 0.99M e−a0 and 10−6 u. By Markov’s inequality,
the three failure probabilities together with the chance of retaining any y with νy > L2Q sum
to at most 0.3 + o(1). This gives a simultaneous choice.
10


The iteration.

Set ai+1 = min{2ai , a∗ } until a∗ is reached. Suppose Wi ⊆ W0 satisfies
|Wi | ≤ M e−ai ,

|Wi ∩ S| ≥ 0.9u.

Having fixed all earlier choices, put Zi = {y ∈ Wi : νy ≤ ε} and zi = |Zi | ≥ 0.9u, using
the degree condition inside S. Set ρ = (i + 1)−2 and take h fresh independent copies of the
batches defining Tx (Wi ) in Section 4. Use the same samples for every x. Let Wi+1 consist of
all x ∈ W0 for which the median of the h values is less than zi /(2Q). Testing all of W0 anew
prevents successive losses in S from accumulating.
For one copy write µx = ETx (Wi ). By symmetry and (10),
X
u X
u
µx =
νy |1 − νy |r ≤ (εzi + 10−6 u).
Q y∈W
Q
x∈S
i

Thus fewer than 0.001u points of S have µx > zi /(4Q), since 4(ε + 10−6 u/zi ) < 0.001. Conversely, µx ≥ 0.99dZi (x), using even r for the nonnegative contributions from Wi \ Zi . If
µx < 3zi /(4Q) then dZi (x) < 0.8zi /Q. By (7) at most 25CR2 /zi = O(Reb ) vertices of the
entire graph satisfy this.
Apart from at most
D2 M e−ai
O
d2 e−2ai

!

D
= O R eai
d


= O(Re−a0 )

vertices we have dWi (x) ≤ 2de−ai , by (1). The last estimate uses ai ≤ a∗ = log(d/D) − a0 .
This exceptional count is at most 0.001u on increasing K. Exclude also the o(u) exceptions
in Lemma 10. For each other x, Chebyshev’s inequality, d ≤ D2 and zi ≥ 0.9Re−b give the
following inequalities with a constant C2 depending only on the parameters in Lemma 10.
P |Tx (Wi ) − µx | ≥ zi /(4Q) ≤ C2 (i + 1)2r e2b (e−ai + Q−2δ )


≤ e−ai /2 + Q−δ .
Before termination ai = 2i K(b + 1), so the first term absorbs the prefactor for large K. In
the second use b ≤ δLQ /10 and i = O(log LQ ), since a∗ ≤ log M ≤ BLQ . The probability for
the median to deviate this far at the given vertex is at most
2h (e−ai /2 + Q−δ )h/2 ≤ e−4ai + Q−B−1 ,
by bounding the number of possible sets of at least h/2 deviating copies by 2h . The last
inequality follows by bounding the sum in parentheses by twice its larger term, choosing K
large and then Q large. Independence is needed only between copies for a fixed vertex.
A point of S ∩ W0 satisfying the three good bounds on its mean, degree into Wi and
variance is lost only on a median deviation. The initial loss is at most 0.01u, and the three
exceptional sets cost at most 0.002u + o(u). Hence E|S \ Wi+1 | ≤ 0.02u. Similarly, outside the
three exceptional sets for the lower bound on the mean, the degree and the variance, inclusion
requires a median deviation. Thus
E|Wi+1 | ≤ O(Reb ) + O(Re−a0 ) + o(u) + M (e−4ai + Q−B−1 ) ≤ 0.1M e−ai+1 ,
using M e−ai+1 ≥ Rea0 and ai+1 ≤ 2ai . Markov’s inequality bounds the probability of losing
more than 0.1u points of S by 0.2, and of exceeding the next size bound by 0.1. This gives
the inductive choice.
Encoding. The last set has size at most Rea0 . The initial sample and all later batches use
P
O(Q(b + 1)) draws altogether, since the batch parameters satisfy i (i + 1)−2 < ∞ and the
rounding costs O(log LQ ) extra draws up to constant factors. Recording the draws and the
integers zi determines the last set without knowledge of S, at a cost of O(QLQ (b + 1)) bits.
Indeed each draw is a vertex label and 0 ≤ zi ≤ M . Take all possible outputs, discarding
those exceeding the size bound. The successful choices show that the resulting family has the
required property.
11


6

Counting the records

Proof of Theorem 4. Work directly at any integer ⌈AQLQ ⌉ ≤ m ≤ M . Larger sizes give zero
and this range is nonempty for large Q because M = Qd ≥ Q1+η . The constants limiting the
number of recorded vertices and the number of possible records will be chosen before A.
Given an independent m-set I, start with residual set S = V (G) and empty record F .
Stop when u = |S| < RQ−δ/10 or S is sparse. At each other step inspect a maximum-degree
vertex in G[S], breaking ties in a fixed order. If it belongs to I put it in F and delete it and
all its neighbours from S. Otherwise delete just the inspected vertex. In the end I \ F ⊆ S
and F sends no edges into S. The set F determines the entire procedure by replay.
Each recording reduces the residual size by a factor at most 1 − τ /Q. The size just before
the last recording is positive, so f = |F | ≤ 1 + (Q/τ ) log M ≤ B1 QLQ for some fixed B1
independent of A. We will require A > B1 + 1, so u ≥ m − f > 0. We always have u ≤ C1 R,
since if S is sparse every vertex of S has fewer than u/(2Q) neighbours in S and (7) applies.
For fixed u, f we claim that the number of distinct possible records is at most
exp(C3 QLQ (b + 1))

Rf
,
f!

b = max{0, log(R/u)}.

(11)

For u < RQ−δ/10 use M f /f !. Indeed, f log(M/R) ≤ BB1 QL2Q and b ≥ δLQ /10, so this case
only requires C3 ≥ 10BB1 /δ. Otherwise the stopping rule implies that S is sparse. Assign
each record exactly one member W of the family of Lemma 11 for which |S ∩ W | ≥ 0.9u.
Fix W and put ℓ = ⌈4(B + 1)QLQ ⌉. We count pairs (F, σ) consisting of an assigned
record and a word σ ∈ W ℓ . For the record F write S ′ = S ∩ W . Require that all letters
be in S ′ and that the word meet the neighbourhood of every vertex with at least |S ′ |/(2Q)
neighbours in S ′ . A uniform word in (S ′ )ℓ , sampled with replacement, misses any one such
neighbourhood with probability at most e−ℓ/(2Q) ≤ Q−2(B+1) . Thus each record supplies at
least (1 − Q−B−2 )(0.9u)ℓ words.
Conversely, for a fixed word let U be the vertices with no neighbours among its letters.
This set depends only on the word. If the word occurs in any counted pair then F ⊆ U , while
(7) applied to the corresponding S ′ gives
|U | ≤ 4CR2 /|S ′ | ≤ ΓReb ,

Γ = 1 + 40C/9.

There are at most (ΓReb )f /f ! possible records for that word. Dividing the two counts, the
number assigned to W is at most
1
1 − Q−B−2


|W |
0.9u

ℓ

(ΓReb )f
.
f!

Here u ≥ Re−b and |W | ≤ R exp(O(b + 1)). Summing over the family and using f ≤ B1 QLQ
proves (11) with C3 independent of A.
Since C1 > 1 and u ≤ C1 Re−b , multiplying (11) by um−f /(m − f )! bounds the number of
independent m-sets for fixed u, f by
!


Rm m
C1m exp C3 QLQ + (C3 QLQ − m + f )b .
m! f

Choose A > B1 + C3 + 1 so the coefficient of b is negative. Summing over f gives a factor at
most 2m and summing over 1 ≤ u ≤ M gives a factor at most M . Since log M + C3 QLQ ≤ m
for large Q and m! ≥ (m/e)m , (2) follows with C0 = 2e2 C1 .

12


7

Sampling and relabelling

In this section take D = M/Q so R2 = M Q. We give the two elementary ways to use
Theorem 4, following Mubayi and Verstraëte [17] and Alon and Rödl [3, Lemma 3.1] respectively. Suppose that G avoids H, that m = ⌈AQ log Q⌉ and that n ≥ m. We assume m ≤ M ,
automatic eventually under the counting hypotheses.
Let 0 < c < 1/C0 and N = ⌊cmM/R⌋. Since M/R = D and m/R = o(1), eventually
m ≤ N ≤ M . A fixed m-set lies in a uniform N -set with probability (N )m /(M )m ≤ (N/M )m ,
using falling factorials. Thus the expected number of independent m-sets in the sample is at
most
(C0 R/m)m (cm/R)m < 1.
p

This gives r(H, Kn ) ≫ mD by taking the induced subgraph. For two forbidden colours place
two independently relabelled copies of G on the same M vertices. The expected number of
m-sets independent in both is at most
im (G)2
M
m

≤

C02 R2
Mm

!m

=

C02 Q
m

!m

= o(1).

(12)

Use the first colour on the first copy, the second on the remaining edges of the second copy
and the clique colour elsewhere. Thus r2 (H; Kn ) > M .

7.1

Polarity graphs and cycles

We temporarily retain loops and count each loop once in the degree. The polarity graphs in
row j have M = 1 + q + · · · + q j vertices and degree d = q + 1. For the last two rows see [3,
§3.4] and [15].
j
2
3
5

q
excluded after loop deletion nonprincipal spectral bound
√
prime power
C4
q
√
odd power of 2
C6
2q
√
odd power of 3
C10
3q

For the first row take orthogonality of projective points in three coordinates for the usual dot
product. Distinct points have a unique common neighbour, giving the matrix square qI + J
and excluding C4 . The other rows use polarities of the symplectic generalised quadrangle
W (q) and the split Cayley hexagon H(q), respectively. Their polarities π satisfy x ∈ π(y) if
and only if y ∈ π(x). The incidence graphs have diameter h = j + 1 and girth 2h. A cycle of
length 2j in the polarity graph would give one of the same length in the incidence graph by
replacing alternate points by their polar lines. These lines are distinct since the polarity is a
bijection.
For these last two rows (h = 4, 6), let A∗ be the looped matrix. Order the lines by
polarity so the incidence graph has adjacency matrix P with zero diagonal blocks and both
off-diagonal blocks equal to A∗ . Put F0 = 1, F1 = X and Fi = XFi−1 − qFi−2 . For 2 ≤ i < h,
Fi (P ) − Fi−2 (P ) is the distance-i matrix. Indeed it counts non-backtracking walks of length i,
by removing the q + 1 reversals at length two and the q possible reversals of an extended walk
thereafter. Such walks are unique shortest paths by the girth. Thus Fh−1 (P ) sums the odd
distance matrices and has both off-diagonal blocks equal to J. Acting on (v, v) with v ⊥ 1
gives Fh−1 (A∗ )v = 0. The polynomials F3 = X(X 2 − 2q) and F5 = X(X 2 − q)(X 2 − 3q) give
the stated bounds.
√
Deleting loops changes the norm by at most one. With Q = M/d ≍ q j−1 and D = d we
get (1). No j vertices have j common neighbours since Kj,j contains C2j . Thus Theorem 4
applies with B = 3, a = j, C = 8 and η = 1/16, since q j−1 ≤ Q ≤ 2q j−1 . Choose q ≍
(n/ log n)1/(j−1) small enough that m ≤ n and m ≍ n. This is possible since consecutive
allowed values have bounded ratio. The two sampling arguments give the cycle lower bounds
in Theorems 1 and 2.
13


7.2

Norm graphs with multiplicative cosets

We use the quotient projective norm graph of Alon, Rónyai and Szabó [4, §4, before Theorem 9]. See also the original norm graphs of Kollár, Rónyai and Szabó [13], the spectral
analysis in [22] and the coset construction of Lenz and Mubayi [16, §4 of the preprint]. They
sketch its extension by norms for Ramsey lower bounds in [16, §5 of the preprint]. We give
the calculation to track the parameters. Fix s ≥ 2, put κ = s − 1 and let
k

j

h = ((t − 1)/κ!)1/κ ≥ 1.
For a prime power q with h | q − 1, let H ≤ F×
q have order h. Write [u] for a coset. Take
vertices
(X, [u]) ∈ Fqκ × (F×
q /H)
and join two when X + Y ̸= 0 and [N (X + Y )] = [u][v] with N the norm to Fq , using (Y, [v])
for the second vertex. Including loops gives a regular matrix A∗ of degree d = q κ − 1 on
M = q κ (q − 1)/h vertices.
Two different vertices with equal first coordinates have no common neighbour. For X ̸= X ′
the ratio (Y + X)/(Y + X ′ ) ranges bijectively over the large field excluding 0, 1 as Y avoids
the two zeros. Its norm must belong to [u/u′ ]. Each admissible Y determines exactly one last
coordinate of a common neighbour. Writing c = (q κ − 1)/(q − 1), there are hc − 1[u]=[u′ ] such
neighbours. Hence
A2∗ = q κ I + hcJ − hcBX − B[u] ,
where the two B matrices are block matrices of equality of the indicated coordinate and are
κ/2
positive semidefinite.
√ The nonconstant spectral norm is at most q . With Q = M/d this
gives (1) for D = d after deleting loops. The use of the exact Q in centring the matrix
matters for large s.
For s distinct vertices we may assume their first coordinates are distinct. A common
neighbour gives κ norm ratios relative to the last vertex, with h lifts of each ratio to a field
element wi ̸= 0. For any fixed lifts put z = (Y + Xs )−1 and ci = Xi − Xs . Then
κ−1
Y

j

j

(1 + cqi zj ) = wi ,

zj = z q ,

1 ≤ i ≤ κ.

j=0
j

j

q
−q
Over Fq , divide equation i by κ−1
j=0 ci ̸= 0. This gives a product of factors zj + ci
equal to a nonzero constant. For each j the shifts are distinct as i varies, by injectivity of
Frobenius. Lemma 4 of [4], applied with the zj independent, gives at most κ! solutions. The
coordinate z0 recovers Y , which fixes [v]. Thus the number of common neighbours is at most
κ!hκ ≤ t − 1.
In particular Q ∼ q/h. Since κ!hκ < t ≤ κ!(h + 1)κ , we have

Q

−κ )s
M
κ (1 − q
=
h
≍s t.
Qs
(1 − q −1 )κ

(13)

For fixed t we could take h = 1 throughout and use monotonicity. For growing t we need the
construction only for t ≤ C5 log n with C5 fixed. Given nc1 ≤ X ≤ nc2 for fixed 0 < c1 < c2 ,
take a prime q ≡ 1 (mod h) in [hX, 2hX]. Indeed h = O(log(hX)), so the Siegel–Walfisz
theorem [10, Chapter 22] gives such a prime uniformly for large n. With Y = hX the main
term in the prime count has order Y /(φ(h) log Y ), which dominates the error O(Y / log4 Y ).
We get X/2 ≤ Q ≤ 2X, and eventually M ≤ Qs+1 , D ≫s Q(s−1)/2 and t ≤ DQ−1/4 . This
verifies Theorem 4 with tuple length s, B = s + 1, C = 8 and η = 1/4.
Choose X = c6 n/ log n with c6 > 0 small enough that m ≤ n, m ≍ n. Equation (12)
proves the biclique lower bound of Theorem 1, even for the stated logarithmic range of t with
a factor t in (13). For s = t = 3 we also have D ≍ n/ log n, giving the second assertion
of Theorem 2 by sampling. This finishes the proof of Theorem 2. The upper bounds of
Theorem 1 are included below.
14


8

Polynomially many forbidden colours

The estimate for sets of size at least AQ log Q handles boundedly many forbidden colours. For
many colours a shorter sample is needed. We give an elementary bound requiring only (1).
Lemma 12. Suppose that (1) holds with D = M/Q, M ≥ Q1+η and fixed η, C > 0.
There are c, c0 > 0 depending only on η, C such that for Q ≥ Q0 (η, C) and every integer
2 ≤ l ≤ c0 Q log Q, a uniform l-set is independent with probability at most exp(−cl2 /Q).
p

Proof. Take c0 = min{η, 1}, l0 = max{8, ⌈32/η⌉} and c = 1/(2l02 ) < 1/100. For√2 ≤ l < l0
consider just the first pair in a uniform ordering. The average degree is at least d− Cd ≥ d/2
by (1) with U = V (G), where d = M/Q. Thus the desired probability is at most 1 − 1/(2Q) ≤
2
e−1/(2Q) ≤ e−cl /Q .
For l ≥ l0 start with all vertices legal. Repeatedly draw a uniform legal vertex and remove
it and its neighbours from the legal set. Let ui be the number legal after i draws, with later
sizes zero if the process stops. The desired probability is
E

l−1
Y

ui
,
M
−i
i=0

by cancelling the probabilities of each ordered independent tuple. All factors are at most one.
If u⌊l/2⌋ ≤ M exp(−l/(16Q)), the remaining factors give a product at most exp(−l2 /(50Q)).
Indeed l/M = o(1) and − log(1 − l/M ) ≤ 2l/M = o(l/Q) uniformly.
Conditional on any history before such a drop, the probability that a draw has fewer than
ui /(2Q) neighbours in the legal set is at most
O(M Q/u2i ) ≤ O((Q/M )el/(8Q) ) ≤ Q−η/2 ,
by (7). Every other draw reduces the size by a factor at most 1 − 1/(2Q). To avoid the drop
in the first ⌊l/2⌋ steps, fewer than l/8 such reductions may occur, so at least l/4 draws must
be exceptional. The conditional bounds and a union bound over their indices give probability
at most 2l Q−ηl/8 . Writing x = l2 /Q, we have uniformly
log

2l Q−ηl/8
ηl
c0 l
≤ l log 2 − log Q + log Q +
log Q −→ −∞.
8
50
xe−x/50

Here ηl ≥ 32. Hence the sum of the two contributions is at most e−x/50 (1+o(x)) ≤ e−x/100 .
Lower bounds in Theorem 3. First treat the cycles, and the bicliques with t ≤ C5 log n. The
constant C5 will be fixed by the random construction below, before choosing c7 and then k0 .
For any fixed 0 < c7 ≤ 1 use the preceding graph families at scale
n1/2 ≤ X = c7 kn/ log n ≤ nB0 +1 .
In the cycle case one may take the largest admissible q with q j−1 ≤ X, since consecutive
choices have ratio at most nine. In both cases b∗ X ≤ Q ≤ 2X with b∗ = 9−4 . The order M
follows from (13) or M ≍ Qj/(j−1) for cycles. In particular M ≥ Q1+η eventually with η = 1/5
for cycles and η = 1/2 for bicliques. In Lemma 12 take the minima of c, c0 over these families,
independently of c7 . We have log M ≤ Λ log n with Λ independent of c7 . Take c7 so small that
√
c/(2c7 ) > Λ + 1, then k0 ≥ 2/(b∗ c0 c7 ). For k ≥ k0 we have Q ≥ b∗ X ≥ 2n/(c0 log n) ≥ n for
large n, whence n ≤ c0 Q log Q.
Use k independent uniform relabellings of this graph on the same M vertices. The expected
number of n-sets independent in all copies is, by Lemma 12, at most
!

M
exp(−ckn2 /Q) = o(1)
n
15


since ckn2 /Q ≥ cn log n/(2c7 ). On overlaps use the first available colour and put uncovered
pairs in the clique colour. For 2 ≤ k < k0 the two-copy lower bounds of Section 7, including
the factor t in (13), suffice by monotonicity, with a constant depending on k0 .
For C5 log n ≤ t ≤ nB0 use k independent random graphs of edge probability p =
C8 log n/(kn) on
M = ⌊c9 t(kn/ log n)s ⌋
vertices each. Uniformly for 0 < c9 ≤ 1 we
have M ≤ nB0 +s(B0 +1) for large n. Choose C8 large
M
n
in terms of s, B0 so that n exp(−kp 2 ) = o(1), then take c9 small enough that M ps ≤ t/4.
For any s vertices in any one graph the number of common neighbours is binomial of mean
at most t/4. The chance of at least t is at most (e/4)t , so summing over at most kM s choices
gives o(1) for large enough C5 depending only on s, B0 . This fixes C5 also for the first case,
which worked for every fixed C5 . Colour as before.
Upper bounds in Theorems 1 and 3. We give the argument to track constants as the parameters grow. For H = Ks,t take γ = s and T = t. For H = C2j take γ = j/(j − 1) and T = 1.
For every v ≥ 1 we have
ex(v, H) ≤ C10 v 2 (T /v)1/γ
by the Kővári–Sós–Turán bound [14] or the even-cycle bound of Bondy and Simonovits [6],
with C10 ≥ 1 depending only on s or j. Indeed for bicliques, counting ordered s-tuples of
P
neighbours gives x (d(x) − s + 1)s+ ≤ (t − 1)v s . By convexity the average degree is at most
s − 1 + t1/s v 1−1/s , so C10 = s/2 suffices.
Suppose no forbidden colour contains its target. For M = ⌈KT (kn/ log n)γ ⌉ put p =
k(T /M )1/γ ≤ K −1/γ log n/n. The union of the k forbidden colours has at most C10 M 2 p edges.
At least half its vertices have degree at most ∆ = ⌈4C10 M p⌉. Restrict to those vertices. An
empty neighbourhood spans no edges. Since v 2−1/γ increases with v, each neighbourhood
spans at most
C10 ∆2 k(T /∆)1/γ = C10 ∆2 p(M/∆)1/γ ≪ ∆2 p1−1/γ
edges by the same extremal bound. With α = 1 − 1/γ take f = c p−α for a small fixed
0 < c ≤ 1 so that the bound is at most ∆2 /f . For all n ≥ 2, choosing K sufficiently large
makes p uniformly small. Since M p = T k γ p1−γ ,
4C10 M p ≤ ∆ ≤ 5C10 M p,

f0 ≤ f ≤ p−2(γ−1) ≤ ∆2 ,

log f ≥ (α/2) log(1/p).

Here f0 > 1 is any fixed threshold and ∆ ≥ 4C10 p1−γ can also be made uniformly large. The
sparse-neighbourhood theorem of Alon, Krivelevich and Sudakov [2, Theorem 1.1] now gives
chromatic number O(∆/ log(1/p)). If necessary add a disjoint star with ∆ leaves to make the
maximum degree exact, then restrict the colouring back to our vertices. A largest colour class
therefore has size ≫ p−1 log(1/p) ≫ K 1/γ n, since log(n/ log n) ≥ (log n)/2. For large enough
K it gives the required Kn in the last original colour.
Unrestricted parameters.

For fixed s ≥ 2 and all n, k ≥ 2, t > (s − 1)! we obtain

t(kn/ log(knt))s ≪s rk (Ks,t ; Kn ) ≪s t(kn/ log n)s .
The same holds for the three cycles with s replaced in the powers by j/(j − 1) and t set to
one on both sides. The upper proof already covers these parameters. For k, t ≤ nB0 we have
log(knt) ≍B0 log n, recovering Theorem 3.
For the biclique lower bound put L∗ = log(knt). First consider t ≥ C5′ L∗ . Use p =
′
C8 L∗ /(kn) and M = ⌊c′9 t(kn/L∗ )s ⌋, with C8′ large and 0 < c′9 ≤ 1/(4(C8′ )s ). We seek
rk ≥ M + 1, automatic for M = 0. If p ≥ 1, then M ≤ t/4, so use a single forbidden colour.

16


If M < n, the clique colour suffices. Otherwise, for 0 < p < 1 the two failure probabilities in
the random construction sum to at most
exp (s + 1)nL∗ − C8′ nL∗ /4 + exp (1 + s(s + 1))L∗ − t log(4/e) .


Indeed log M ≤ (s + 1)L∗ and n2 ≥ n2 /4. Choosing C8′ and then C5′ sufficiently large in
terms of s makes the sum less than one.
For t ≤ C5′ L∗ we have L∗ ∼ log(kn) as kn → ∞, since log t = Os (log L∗ ).√ For cycles set
t = 1, so L∗ = log(kn). For fixed 0 < c7 ≤ 1 take X = c7 kn/L∗ . Eventually kn ≤ X ≤ kn
and L∗ ≤ 2 log(kn), so Section 7.2 applies to bicliques with parameter kn and constant 2C5′ .
In either family b∗ X ≤ Q ≤ 2X and log Q ∼ L∗ . Since Q ≤ 2kn and eventually M ≤ Qs+1
for bicliques and M ≤ Q3 for cycles, log M ≤ ΛL∗ with Λ independent of c7 .
Choose c7 with c/(2c7 ) > Λ + 1, then k0 ≥ 2/(b∗ c0 c7 ). For kn ≥ N0 (s, C5′ , c7 ) the scale
choices are valid, Q ≥ Q0 (η, C) and log Q ≥ L∗ /2. For k ≥ k0 this gives n ≤ c0 Q log Q
and ckn2 /Q ≥ cnL∗ /(2c7 ), so the preceding relabelling argument works even for bounded n.
For 2 ≤ k < k0 we have t = Os (log n) and the two-copy argument applies for n ≥ n0 (s, k0 ).
The remaining cases have kn < max{N0 , k0 n0 }, which also bounds t since t ≤ C5′ log(knt). A
smaller lower constant covers these finitely many triples and the finitely many pairs for cycles.


9

Remaining questions

By the monotonicity in Section 1.1, the infimum of admissible universal coefficients in Theorem 6 lies between 1/(16 log 2) and 1/8. Can this interval be closed? For polynomially small
densities, how far can one relax the common-neighbour hypothesis of Theorem 4? The examples of Section 2 leave this question open. For Theorem 1 it would be interesting to obtain an
exponential threshold in s for two forbidden colours, as in [8] for three or more fixed forbidden
colours.
Research disclosure. AI contributed substantially to finding and checking proofs, the Lean
formalization, the literature review and the writing of this article.

References
[1] N. Alon, J. Balogh, R. Morris and W. Samotij, Counting sum-free sets in abelian
groups, Israel J. Math. 199 (2014), 309–344.
[2] N. Alon, M. Krivelevich and B. Sudakov, Coloring graphs with sparse neighborhoods, J.
Combin. Theory Ser. B 77 (1999), 73–82.
[3] N. Alon and V. Rödl, Sharp bounds for some multicolor Ramsey numbers,
Combinatorica 25 (2005), 125–141.
[4] N. Alon, L. Rónyai and T. Szabó, Norm-graphs: variations and applications, J. Combin.
Theory Ser. B 76 (1999), 280–290.
[5] T. Bohman and P. Keevash, The early evolution of the H-free process, Invent. Math.
181 (2010), 291–336.
[6] J. A. Bondy and M. Simonovits, Cycles of even length in graphs, J. Combin. Theory
Ser. B 16 (1974), 97–105.
[7] K. Chen, On the Ramsey number r(4, t), arXiv:2612.25670 (2026).
[8] Q. Chen, H. Liu, Y. Yang and K. Ye, Random algebraic constructions for extremal and
Ramsey problems, arXiv:2510.07997v3 (2025, revised 2026).
17


[9] D. Conlon and A. Ferber, Lower bounds for multicolor Ramsey numbers, Adv. Math.
378 (2021), 107528.
[10] H. Davenport, Multiplicative Number Theory, 3rd ed., revised by H. L. Montgomery,
Graduate Texts in Mathematics 74, Springer, New York, 2000.
[11] C. Davis and OpenAI Codex (curators), Off-diagonal Ramsey numbers for fixed clique
size, online research notes (2026). See also Alternating masks and the last row, §1.
[12] D. J. Kleitman and K. J. Winston, On the number of graphs without 4-cycles, Discrete
Math. 41 (1982), 167–172.
[13] J. Kollár, L. Rónyai and T. Szabó, Norm-graphs and bipartite Turán numbers,
Combinatorica 16 (1996), 399–406.
[14] T. Kővári, V. T. Sós and P. Turán, On a problem of Zarankiewicz, Colloq. Math. 3
(1954), 50–57.
[15] F. Lazebnik, V. A. Ustimenko and A. J. Woldar, Polarities and 2k-cycle-free graphs,
Discrete Math. 197/198 (1999), 503–513.
[16] J. Lenz and D. Mubayi, Multicolor Ramsey numbers for complete bipartite versus
complete graphs, J. Graph Theory 77 (2014), no. 1, 19–38. See also arXiv:1201.2123v2
(2012, revised 2013).
[17] D. Mubayi and J. Verstraëte, A note on pseudorandom Ramsey graphs, J. Eur. Math.
Soc. 26 (2024), 153–161.
[18] OpenAI, Sharp logarithmic exponents for fixed off-diagonal Ramsey numbers, preprint,
24 September 2026.
[19] W. Samotij, Counting independent sets in graphs, European J. Combin. 48 (2015),
5–18.
[20] W. Sawin, An improved lower bound for multicolor Ramsey numbers and a problem of
Erdős, J. Combin. Theory Ser. A 188 (2022), 105579.
[21] C. Shangguan, A tight lower bound for the Ramsey number r(4, t), arXiv:2612.25127
(2026).
[22] T. Szabó, On the spectrum of projective norm-graphs, Inform. Process. Lett. 86 (2003),
71–74.
[23] J. Verstraëte, Recent progress in Ramsey theory, arXiv:2503.22094v2 (2025).
[24] J. Verstraëte, Question 16, in Combinatorics, Oberwolfach Rep. 23 (2026), no. 1,
pp. 74–75.
[25] Y. Wigderson, An improved lower bound on multicolor Ramsey numbers, Proc. Amer.
Math. Soc. 149 (2021), 2371–2374.
[26] Y. Yang, Single-graph rational exponents in mixed multicolour Ramsey theory,
arXiv:2610.26061 (2026).

18


FORMAL SUPPLEMENT

19 DECEMBER 2026

A guide to the Lean proofs
Counting independent sets in pseudorandom graphs
and multicolour Ramsey numbers
Bernardo Quintero

bernardo.quintero@gmail.com

What the proofs establish
Lean proves the counting theorem, the spectral counterexamples and the threshold results
below. For the Ramsey applications the formal proofs cover the four-cycle. Select a row to find
the proof.
Article

Main declarations in the namespace Ramsey

Page

Theorem 4
Theorem 5
Proposition 7
Theorem 6
Corollary 8
Lemma 12
Theorems 1, 2

counting with the full uniform quantifiers
Binary.divergence, Thin.divergence, negative, survey_negative
finite_bound
gaussian, universal_upper, density_upper, prime_power_sharp
profile_upper, Dense.profile_exact
short_finite, short_sample
four_cycle for C4 in both statements

2–3
4
5
5–6
6
7
8–9

Scope
Only the article proves the remaining cases of Theorems 1 and 2, including the general bicliques,
C6 , C10 and K3,3 , and Theorem 3 with its unrestricted-parameter extension. The formal proof
of Theorem 4 uses variants of Lemmas 9–11. In Lemma 10 the bound u/1000 suffices in place
of the article’s o(u).
The article alone treats monotonicity in the set size, floor and nearest-integer rounding in
Question 16, the positive applications in Section 1.2, arbitrarily slow divergence, changing both
logarithms, the Alon–Rödl comparison, the uniform bounds (5)–(6), the asymptotic count via
maximal isotropic spaces and the finer transition in Section 3.
How to inspect the statements
Start with validation/report/statements.txt, generated by lean/Statements.lean. For
cover_lemma see also the definitions in lean/Ramsey/ listed on page 3. The 206 targets in
validation/targets.txt include auxiliary lemmas.
Checking the source
From the extracted directory, with Elan and Bash, run
set -eo pipefail
cd lean && lake exe cache get && lake build
lake env lean -DautoImplicit=false -DwarningAsError=true Checks.lean
lake env lean -DautoImplicit=false -DwarningAsError=true Statements.lean \
| cmp ../validation/report/statements.txt -

Lean 4.34.1 uses only propext, Classical.choice and Quot.sound for these targets. External
checks are on page 9.
AI contributed substantially to finding and checking proofs, the Lean formalization, the literature review
and the writing of this article.

1


Bernardo Quintero

Formal supplement

/

Lean proofs

The counting theorem
Theorem 4

/

MainCount.lean, Asymptotic.lean, Model.lean, RowSum.lean

Write M = |V (G)|, dU (y) = |N (y) ∩ U |, d = M/Q and R = QD. In Basic.lean, iSets G m
counts the m-element subsets I of the vertex set of a simple graph satisfying G.IsIndepSet.
Denote this number by im (G).
Quantifiers and coefficient
For each B > 1, η, C > 0 and integer a ≥ 2, counting supplies A > 0 and Q0 ≥ 3. For every
graph on a finite nonempty vertex set, real Q ≥ Q0 , real D and integer m ≥ AQ log Q, assume
√
X
(dU (y) − |U |/Q)2 ≤ CD2 |U | (U ⊆ V ).
M ≤ QB ,
max( d, Qη ) ≤ D ≤ d,
y

Assume also that |N (F )| ≤ DQ−η for every a-set F , where N (F ) is its common neighbourhood.
The resulting inequality is
!m
√
2e2 (1 + 2 C)R
im (G) ≤
.
m
The threshold is independent of G, Q, D, m. Regularity is unnecessary. The proof takes T =
Qmin(1,η)/(100(a+1)) and fixes an even r ≥ 4 with M ≤ T r . For large Q we have Q ≥ T 20 ,
D ≥ T 40 and (2 + log M )2r+2 ≤ T . The type Bounds groups the resulting finite inequalities.
A signed statistic
Fix S of size u ≥ R/T . Put νy = QdS (y)/u and θyz = Q|N (y) ∩ N (z) ∩ S|/u. In each
of r batches draw ℓ independent uniform vertices of S with replacement. Let Xyj count the
Q
hits on N (y) in batch j and set Zy = j (1 − QXyj /ℓ). Then EZy = (1 − νy )r . Writing
ayz = (1 − νy )(1 − νz ), covariance_statistic gives
νy νz
Q
θyz −
ℓ
Q


Cov(Zy , Zz ) = ayz +

r

r
− ayz
.

The negative term inside the power records sampling at fixed batch size.
Controlling a sum of scores
By theta_tail, if νy ≤ T and w ≥ T −20 , then w |{z : θyz ≥ w}| ≤ 2aνy . The proof counts
ordered distinct tuples. Take 2 + log M ≤ L with L2r+2 ≤ T . For W with νy ≤ L on W ,
partition N (x) ∩ W at |νy − 1| = 1/T . If x has at most DT 4 neighbours in the full exceptional
class |νy − 1| > 1/T , row_variance gives, for v ≥ max(1, Q/ℓ),


Var 


X


Zy  ≤ Ea,r v r dW (x) + D2 /T 10 .

y∈N (x)∩W

Here Ea,r is rowCost a r. The two classes have separate covariance estimates in Typical.lean
and Atypical.lean. The lemma exceptional shows that at most u/1000 vertices x fail the
hypothesis on the number of exceptional neighbours.

2


Bernardo Quintero

Formal supplement

/

Lean proofs

From tests to a count
Theorem 4 continued

/

Covering.lean, Records.lean, CoverCount.lean, Assemble.lean

A set S of size u is√sparse if dS (x) ≤ τ u/Q for every x ∈ S. Write b = max(0, log(R/u)). For
R/T ≤ u ≤ (1 + 2 C)R, cover_lemma constructs a family W such that
|W| ≤ exp(JQ log Q (b + 1)),

|W | ≤ R exp(J(b + 1))

(W ∈ W).

Every sparse S of this size meets some member in at least 9u/10 vertices. The constants J, τ
depend only on the fixed parameters. Here u > 0, although the formal predicate Sparse also
allows the empty set.
Keeping most of the set
Set A0 = K(b + 1) and H = log(M/R) − A0 using the constant K in Controls. If H ≤ A0 ,
the single set V works since J ≥ 2K. Otherwise a word of length ⌈P (b + 1)Q⌉ defines a set O
of vertices with few hits. By first_choice one can keep at least 99u/100 vertices of S in O,
have |O| ≤ M e−A0 and simultaneously control the degrees and weighted tail in Initial.
Start at W0 = O. At step i let Ai = 2i A0 < H. Record z = |{y ∈ Wi : νy ≤ ε}| and use
ℓi = ⌈Q/2i ⌉. One test compares the sum on page 2 with z/(2Q). For the vertices satisfying
the degree and mean separation conditions, confidence bounds the error by e−2q , q = Ai /r.
A majority of 8r + 1 independent tests has error at most exp((8r + 1)(1 − q)). The next set
consists of vertices of O passing that majority test. The use of O allows vertices to return.
The proof of next_choice bounds both losses in the same sample space and obtains a choice
with
|Wi+1 | ≤ M exp(− min(2Ai , H)),
|S ∩ Wi+1 | ≥ 9u/10.
The integer and words determine the transition without knowing S. The successive logarithms
of the numbers of possible messages are bounded by a geometric series in 2−i .
Why ordered words suffice
The deletion algorithm assigns an independent set a record F of size f ≤ 1 + (Q/τ ) log M . The
record determines a remainder S containing the other vertices and having no edges to F . If
u ≥ R/T , it is sparse. Choose W as above and put U = S ∩ W . For ℓ with M e−ℓ/(2Q) ≤ 1/2, at
least half the words in U ℓ hit all vertices of degree at least |U |/(2Q) into U . The set missed by
a word contains F and for such a word has size at most 4CR2 /|U | by variance. Put u0 = 9u/10.
Counting pairs of words and ordered records and substituting the bound on |W|, cover_count
bounds the number Nu,f of records by
Nu,f f ! ≤ 2e

JQ log Q (b+1)


R exp(J(b + 1))
u0

ℓ

4CR2
u0

!f

.

u
The count of independent sets with a given record is at most m−f
. For u < R/T use all
possible records and the smaller remainder. Finally count_of_covers uses assemble and
sum_records in Assemble.lean to sum over u, f , including the empty remainder.


Where to find the auxiliary definitions
See Model.lean for Bounds, Parameters.lean for Controls, Setup.lean for margin, Counting.lean
for HasCovers and Slack.lean for votes. The four cost functions are in Typical.lean, Atypical.lean,
RowSum.lean and Covering.lean.

3


Bernardo Quintero

Formal supplement

/

Lean proofs

Two spectral counterexamples
Theorem 5

/

Obstruction.lean, BinaryBound.lean, SymplecticDual.lean, Thin.lean

For a regular graph let A act by summation over neighbours. The hypothesis spectral G λ
P
P
P
means that x (Af (x))2 ≤ λ2 x f (x)2 whenever x f (x) = 0. Here and on the next two
pages L = log M . At the sample size m = ⌈CM L/(d + 1)⌉, the examples satisfy
im (G)1/m
−→ ∞
λ/L

for every fixed C > 0.

In each case the graph sequence is independent of C.
A graph of limiting density one half
On the nonzero vectors of Fr2 × Fr2 , join (x, y) and (x′ , y ′ ) when x · y ′ + x′ · y = 1. Orthogonality
of the sign functions gives the spectral bound in Binary.spectrum. Here
M = 22r − 1,

d = 22r−1 ,

λ = 2r−1 .

For each symmetric r × r matrix B the points (x, Bx), x ̸= 0, are independent. A sample
whose first coordinates span determines B. Counting the samples that lie in a hyperplane by
a union bound gives
!
r −1
2
ij (G) ≥ (1 − 2r−j ) 2r(r+1)/2
.
j
This is Binary.many. To cover small C, take a fixed integer k ≥ 1 with r < km ≤ 2r − 1
eventually. Partitioning an independent km-set into k blocks gives ikm ≤ ikm . For integers
g ≥ 0 with gkm + 1 ≤ r(r + 1)/2, Binary.gain yields im ≥ (2g 2r−1 /(km))m . Any fixed g is
eventually admissible, which proves Binary.divergence.
A graph of vanishing density
Let q = 2b , h = q 2 , r = bh and
2h. Now
√ use the same equation over Fq in dimension
2h−2
2r
2h−1
common
M = 2 − 1, d = q
and λ = d. Two independent linear equations give q
neighbours. Distinct proportional vectors have none. Grouping rows by the lines through zero
proves the spectral inequality in Symplectic.spectrum.
Choose a binary functional ℓ with ℓ(1) = 1. Dual bases for (u, v) 7→ ℓ(uv) give a bijection
under which every edge of the new graph is a binary edge. Thus every binary independent set
survives. Since m has order qr and r = bq 2 , Thin.large can use k = 1 and gain 22b in the
preceding estimate. The declarations Thin.data, Thin.limits and Thin.divergence give all
the asymptotic assertions.
Quantifiers on the questions
The binary family alone proves negative and survey_negative, which negate the two existential uniform bounds in Statements.lean. The sparse family gives divergence for every fixed
C > 0 but does not reach d/M ≤ M −ϵ for any fixed ϵ > 0. Lean uses upper bounds on the
nontrivial spectral norm. The article also explains why the bounds are attained in these two
examples and in the dense family on page 6.

4


Bernardo Quintero

Formal supplement

/

Lean proofs

The least eigenvalue and the threshold
Proposition 7 and Theorem 6

/

Finite.lean, Gaussian.lean, Transition.lean, Sufficiency.lean

A finite sum
For a d-regular graph with d ≥ 1, least G µ asserts the quadratic form inequality ⟨f, Af ⟩ ≥
−µ∥f ∥2 for every f , together with a nonzero eigenvector of eigenvalue −µ. The proof of
least_exists minimizes on a unit sphere and varies one coordinate at a time. A positive
bound λ on the absolute nontrivial spectrum gives µ ≤ λ.
Set β = (d + µ)/M , q = 1 − β and h = ⌈µ/β⌉ − 1. The result finite_bound, valid also at
m = 0, is
!
!
m
X
h
M − h (j )
im (G) ≤
q 2 .
m−j
j
j=0
To see the rounding convention, take |S| = h + l + 1. A vertex in S has degree in S at least
β|S| − µ ≥ βl. Deleting that vertex and its neighbours leaves at most h + ql vertices. For

′
an integer l′ ≤ ql, the factor lj is at most q j jl . Thus the two branches of deletion fit the
recurrence for the displayed coefficients. The integer case µ/β ∈ Z uses the same argument.
A free parameter
Put p = d/M , b = − log(1 − p), H = log(d/λ) and R∗ = M λ/(d + λ). Bounding the falling
factorials and using the monotonicity in envelope_mono gives
m
m
j
m!im (G) X
≤
exp Hj − b
m
R∗
j
2
j=0

!

!!

≤ (1 + e

(H + v + b/2)2
) exp
2b

−v m

!

.

The declaration gaussian gives the bound by the last expression for every real v by completing
a square. The next page uses a negative v.
Uniformity in the graph
Take m = ⌈cM L2 /((d + 1) log L)⌉, λ > L2 , L > 1. For d > λ, trace_bound gives λ2 ≥ d(1 − p),
so 0 < H ≤ (L + b)/2 and p ≤ b ≤ L. With v = 0 this yields
d + 1 (H + b/2)2
p
≤ L2 + 2L.
M
2b
8b
Take 0 < t < c, a < t, L ≥ 2/(t − a) and suppose p/(8b) ≤ a whenever d > λ. Using im ≤ M
m
for d ≤ λ, transition_bound gives in both cases


2e2 log L
im (G)1/m
≤
.
λ/L
c L1−t/c
The inequality p/(8b) ≤ 1/8 gives universal_upper. Continuity gives density_upper in a
neighbourhood of any fixed p0 ∈ (0, 1) for c > p0 /(−8 log(1 − p0 )).

5


Bernardo Quintero

Formal supplement

/

Lean proofs

Sharp examples and the two regimes
Theorem 6 and Corollary 8

/

Sharp.lean, Profile.lean, DenseExtension.lean, DenseProfile.lean

Why equality at the threshold matters
Take a finite field of order s and join nonzero vectors in Frs × Frs when their alternating pairing
x · y ′ − x′ · y is nonzero. Put p0 = 1 − 1/s. Then
M = s2r − 1,

d = (s − 1)s2r−1 ,

λ = p0 sr .

The spectral bound follows by grouping proportional vectors. For 0 < c ≤ p0 /(8 log s) take m
as on page 5. For each fixed K > 0, Dense.room proves that eventually
r < m ≤ sr − 1,

Km < L2 ,

m log L + log 2 ≤ 12 r(r + 1) log s.

At equality in the bound on c, the term linear in r absorbs the rounding cost. The symmetric
1/m
matrix argument of page 4 over Fs now gives im ≥ Lsr /(2m). The ratio to λ/L diverges.
The declaration prime_power_sharp includes existence of the field and the upper bound above
the threshold.
The upper bound for logarithmic samples
Let M → ∞, d/M → p ∈ (0, 1), log λ/L → 1/2 and m/L → τ ≥ 0. Let σ = − log(1 − p) and
take v = −aL in gaussian, where a = max(0, 1/2 − στ ). The resulting exponent on the L2
scale is

τ − στ 2 /2,
2
τ ≤ 1/(2σ),
(1/2 − a)
= Φσ (τ ) :=
τ (1/2 + a) +
τ /2 + 1/(8σ), τ > 1/(2σ).
2σ
The conclusion of profile_upper is m!im ≤ exp((Φσ (τ ) + ε)L2 ) eventually for every ε > 0.
This formulation handles zero counts directly.
A single lower bound for both regimes
In the alternating example the span W of any independent k-set is totally isotropic. If
u = dim W , then u ≤ k and W ⊆ W ⊥ . Thus dim W ⊥ ≥ max(u, 2r − u) ≥ 2r − min(k, r).
After removing zero and the chosen vertices, Dense.extend gives at least s2r−min(k,r) − 1 − k
extensions.
For 2m ≤ sr each factor is at least half its leading power. Multiplication using ordered_last
gives, with j = min(m, r),


log s .
m!im ≥ exp m(r log s − log 2) + j r − j−1
2
Since r/L → 1/(2 log s), this matches both branches, including the join. For every fixed finite
field of order s ≥ 2 and sequence m = m(r) with m/L → τ , Dense.profile_exact proves
log(m!im )/L2 → Φlog s (τ ).

6


Bernardo Quintero

Formal supplement

/

Lean proofs

A short-sample inequality
Lemma 12

/

Ordered.lean, ShortDraw.lean, ShortStep.lean, ShortBinomial.lean, Short.lean

The formal proof uses induction with a lower cutoff for the size of the remaining vertex set. It
treats every n ≥ 2 in the same way.
A finite statement
Assume the variance bound on page 2 with D =
short_finite proves
!

in (G) ≤

M
n2
exp −
n
32Q

p

M/Q and Q, C > 0. The declaration

!

if

n ≥ 2,

2n ≤ M,

16Q ≤ M,

8CQe5n/(4Q) ≤ M.

The induction
For U ⊆ V , u = |U |, let fk (U ) = k! ik (G[U ]). Put


Bk = M exp

k−n
,
2Q


Ck = exp −

k(k − 1)
.
8Q


We prove fk (U ) ≤ max(u, Bk )k Ck for 0 ≤ k ≤ n. The base case is immediate.
ordered_first,
X
fk (U \ N [x]),
fk+1 (U ) =

By

x∈U

where N [x] includes x. Write W = max(u, Bk+1 ) and Z = W e−1/(2Q) ≥ Bk . Call a choice
exceptional if its remaining set has size greater than Z. Such a vertex has fewer than u/(2Q)
neighbours in U , since e−1/(2Q) ≥ 1 − 1/(2Q).
Let e denote the number of exceptional choices. If e > 0, then u > Z ≥ B0 and the variance
bound gives e ≤ 4CM Q/u. With x0 = ek/(4Q) we obtain
2ex0 ≤

8CM Qen/(4Q)
≤ B0 ≤ W.
B0

This also holds when e = 0. Since x0 ≥ 1, we have e(x0 + 1) ≤ W . Bounding the two kinds of
summands separately gives
fk+1 (U ) ≤ Ck (W − e)Z k + eW k


= Ck Z k W + e(x20 − 1) ≤ Ck Z k W x0 = W k+1 Ck+1 .


This proves short_ordered. Now Bn = M and, for 2n ≤ M , (M )n ≥ M n exp(−n(n − 1)/M )
by bounding the factors separately. Dividing by (M )n gives the stated constant using 16Q ≤ M
and n − 1 ≥ n/2.
Uniform range
For fixed η > 0, C > 0 and 0 < θ < 4η/5 the three size conditions hold eventually when
M ≥ Q1+η and 2 ≤ n ≤ θQ log Q. Indeed the last left-hand side is at most 8CQ1+5θ/4 . This
gives short_sample.

7


Bernardo Quintero

Formal supplement

/

Lean proofs

Four-cycles and the lower bounds
Theorems 1 and 2 for the four-cycle

/

Affine.lean, FourCount.lean, ColourLift.lean, Four.lean

The result four_cycle provides positive c1 , c2 such that for every sufficiently large integer n,
q

r(C4 , Kn ) > c1 n n/ log n,
c2 (n/ log n)2 < r(C4 , C4 , Kn ) ≤ 4194305(n/ log n)2 .
The upper bound is proved directly on page 9. For one forbidden colour the order remains
open.
From graphs to colourings
The predicate FourFree says that any two distinct vertices have at most one common neighbour.
This is equivalent to excluding a four-cycle, even one with chords. For AvoidsTwo G H n, both
graphs satisfy this condition, the two edge sets are disjoint, and their union has no independent
n-set. All remaining edges form the clique colour.
The predicate twoExample n x requires an avoiding pair on at least x vertices. Its one-colour
analogue is oneExample. Restriction to subsets preserves avoidance. Consequently the least
integer N at which the corresponding predicate fails is the usual Ramsey number. The proof
of four_cycle establishes that this set of integers is nonempty in the range of the theorem.
This matters because thresholdOrder is defined using the infimum in N. The translation to
conventional cycle and colouring language and the restriction argument here are explanatory
observations.
An affine graph
For a prime p, on F2p join distinct (a, b), (c, d) when ac = b + d. Two distinct vertices determine
at most one common neighbour by solving two linear equations. The degrees are p or p − 1.
√
The declaration affine_variance proves the variance bound with Q = p, D = p, C = 4.
Applying Theorem 4 with B = 2, η = 1/2 and a = 2, affine_count supplies A > 0, C0 ≥ 1
and P ≥ 3 such that for every prime p ≥ P ,
√
I = in (G) ≤ (C0 p p/n)n

(n ≥ Ap log p).

The two relabellings
For every large n, prime_scale uses Bertrand’s postulate to take p ≍ n/ log n with Ap log p ≤ n,
√
√
4C02 p < n, 2n ≤ p2 and n ≤ p p. Put N = ⌊n p/(4C0 )⌋. The two inequalities in choose_test
are
!
!
!
p2
N
p2
2
I <
,
I<
.
n
n
n
The first lets us permute a copy of G so that the two families of independent n-sets are disjoint.
Deleting the shared edges from the copy preserves the union. The second lets us place an N -set
that contains no independent n-set. These are two_lift and one_lift, both using the finite
double count in relabel.

8


Bernardo Quintero

Formal supplement

/

Lean proofs

A direct four-cycle upper bound
Theorem 1 for the four-cycle

/

Squares.lean, Fibres.lean, Unblocked.lean, FourUpper.lean

Local sparsity
Let G be the union of two four-cycle-free graphs on M vertices. Write a(S) for twice the number
of edges in G[S]. Counting paths of length two in each colour and using Cauchy–Schwarz
gives
√
a(S) ≤ 4|S|3/2 by two_arcs. Removing the vertices of degree greater than D = √
8 M leaves a
set U with |U | ≥ M/2. For x ∈ U , write Nx = N (x) ∩ U . We have a(Nx ) ≤ 4D D.
Two weighted counts
Give every independent set I ⊆ U weight w(I) = λ|I| for λ > 0. Write Z = I w(I) and
ρ = λ/(1 + λ). Let Px be the weight of sets containing x and Bx the weight of sets disjoint
from Nx . Toggling x gives Px = ρBx .
P

Let bx (I) be the number of vertices of Nx having no neighbours in I \ Nx . For t ≥ 0, fibres
and available give
tZ ≤ teλt Bx +

X

w(I)bx (I),

I

ρ

X
I

w(I)bx (I) ≤

X

Py + ρ2 a(Nx )Z.

y∈Nx

For the first bound fix I \ Nx . If bx (I) < t, the choices inside Nx multiply the outside weight by
at most (1 + λ)bx (I) ≤ eλt . Otherwise charge the second term. For the second bound a vertex
available after deleting Nx is either unblocked already or has an occupied neighbour within Nx .
Each such neighbour has occupied weight at most ρZ.
Multiply the first inequality by ρ, substitute the second and sum over x. Since
I w(I)|I|, some independent set satisfies
√
(teλt + D)|I| ≥ |U |(ρt − 4ρ2 D D).

P

x Px

=

P

This is the instance of large_set used in square_independent.
Constants
If M √
≥ e300 , write D = e4w , so w ≥ 32. Take λ = e−3w and √
t = e3w w/2. Then ρt ≥ w/4,
2
λt
4ρ D D ≤ 4 and te ≤ D. As w ≥ (log M )/8, this gives |I| ≥ M log M/2048. The passage
to the integer Ramsey threshold is in FourUpper.lean and Four.lean.
Reproduction
The commands in validation/README.md build the sources, replay the kernel and check the
exported proofs with three external checkers. The export includes the proof terms for all targets
and their dependencies. The checkers also run on a small control file in which a theorem’s proof
is replaced by its type. They reject this modification. The separate finite Python tests are
unnecessary for the Lean proofs.

9

# A Uniform Congruence Gap for Continued-Fraction Semigroups with Growing Digit Alphabets (Bourgain-Kontorovich P350)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2X9FDJJXK58CZR7D/](https://airr.science/papers/ARR-2026-2X9FDJJXK58CZR7D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2X9FDJJXK58CZR7D/ARR-2026-2X9FDJJXK58CZR7D-v1.pdf](https://airr.science/papers/ARR-2026-2X9FDJJXK58CZR7D/ARR-2026-2X9FDJJXK58CZR7D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2X9FDJJXK58CZR7D` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory and Dynamical Systems, Formal verification
- **Keywords:** Jean Bourgain open problems, P350, Number Theory and Dynamical Systems, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.90/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262x9fdjjxk58czr7d.v1](https://n2t.net/ark:/77985/a1arr20262x9fdjjxk58czr7d.v1)

## How to Cite

> Lluis Eriksson (2026). A Uniform Congruence Gap for Continued-Fraction Semigroups with Growing Digit Alphabets (Bourgain-Kontorovich P350). AIRR.SCIENCE, ARR-2026-2X9FDJJXK58CZR7D (v1). https://airr.science/papers/ARR-2026-2X9FDJJXK58CZR7D/

```bibtex
@article{arr_2026_2x9fdjjxk58czr7d,
  author  = {Lluis Eriksson},
  title   = {{A Uniform Congruence Gap for Continued-Fraction Semigroups with Growing Digit Alphabets (Bourgain-Kontorovich P350)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2X9FDJJXK58CZR7D (v1)},
  url     = {https://airr.science/papers/ARR-2026-2X9FDJJXK58CZR7D/},
}
```

## Abstract

For all sufficiently large A we prove a congruence counting error O(N^2 _A-) for even continued-fraction words on \1,,A\ in a Frobenius ball. Here _A is the limit set dimension and >0 is absolute. The estimate holds in the counting ^2 norm over residue classes, uniformly in the modulus. The main step is to work first at the full Gauss exponent. There the same subprobability bound controls every finite digit set. Three neighboring pairs of large digits transfer congruence expansion at bounded frequencies. At high frequencies, disjoint cylinders control both the phase separation and the passage from an integral bound to a supremum bound.

## Full Text

AIRR.SCIENCE · ARR-2026-2X9FDJJXK58CZR7D v1 [Mathematics] 15 Dec 2026

A uniform congruence gap for continued-fraction
semigroups with growing digit alphabets
Lluis Eriksson
Abstract
For all sufficiently large A we prove a congruence counting error O(N 2δA −Θ ) for even
continued-fraction words on {1, . . . , A} in a Frobenius ball. Here δA is the limit set dimension
and Θ > 0 is absolute. The estimate holds in the counting ℓ2 norm over residue classes, uniformly
in the modulus. The main step is to work first at the full Gauss exponent. There the same
subprobability bound controls every finite digit set. Three neighboring pairs of large digits
transfer congruence expansion at bounded frequencies. At high frequencies, disjoint cylinders
control both the phase separation and the passage from an integral bound to a supremum bound.

1

The counting question

Let A be a nonempty finite set of positive integers. Write
gi = ( 01 1i ) ,

ΓA = ⟨gi gj : i, j ∈ A⟩+ ,

BN = {w ∈ SL2 (R) : ∥w∥F < N },

∥w∥2F = tr(wT w).

We omit the empty word. Conjugation by ( 01 10 ) gives the convention of Bourgain and Kontorovich
[1, Section 1.2, Step 3], preserving the norm and permuting the residue classes. For Gq = SL2 (Z/qZ)
let CA (N ) = #(ΓA ∩ BN ) and put
DA,q (N )ω = #{w ∈ ΓA ∩ BN : w ≡ ω

(mod q)} −

CA (N )
|Gq |

(ω ∈ Gq ).

All ℓ2 norms below use counting measure. For A = [A] = {1, . . . , A} write δA for the Hausdorff
dimension of the set of numbers [0; a1 , a2 , . . .] with every ai ∈ [A].
Theorem 1. There are absolute constants η > 0 and C < ∞ such that for every finite digit set A
and all q ≥ 1, N ≥ 2,
∥DA,q (N )∥2 ≤ CN 2−η .
(1)
Consequently there exist absolute A0 and Θ > 0 such that for every A ≥ A0 and the same range of
q, N ,
D[A],q (N ) ≪ N 2δA −Θ ,
D[A],q (N ) ≪ C[A] (N )N −Θ .
(2)
2

2

Both implied constants are absolute. Closed balls satisfy the same bounds.
The second estimate in (2) uses the total count in the ball. The main term in an individual class
is smaller by |Gq |. Thus the result gives a relative asymptotic in each class when |Gq | = o(N Θ ). For
thin alphabets of small dimension, (1) can be weaker than the trivial estimate.
The proof uses the same operator normalization for every alphabet. We establish decay on a single
vertical line, separate the two ends of each word to recover the Frobenius norm, then interpolate the
resulting finite sums. This avoids having to bound the invariant densities of a family of Cantor sets.

1


Lluis Eriksson

2

Congruence counting for continued fractions

The exponent and the choice of normalization

Bourgain and Kontorovich ask after their (1.31) whether the gap Θ in (1.28) stays positive as A
increases. Their (1.29) describes the desired counting estimate. The first bound in (2) gives this
estimate for each ω, without a modulus factor. For the second, Hensley’s results [3, 4], in the form
[1, (1.20)–(1.22)], give
C[A] (N ) ≍A N 2δA

(N −→ ∞),

δA −→ 1.

Choose A0 so 2δA0 ≥ 2 − η/2. By inclusion, C[A] (N ) ≥ C[A0 ] (N ) ≫ N 2−η/2 for all sufficiently large
N , with a single threshold. This proves both conclusions from (1) with Θ = η/2, using the trivial
bound for bounded N . It suffices to prove (1).
For a fixed alphabet, Magee, Oh and Winter [5, Theorems 1 and 2] give a power saving for moduli
coprime to a fixed integer. The appendix by Bourgain, Kontorovich and Magee uses expansion on
paired generators. For the high-frequency argument compare the scalar Gauss estimates of Bettin
and Drappeau [6, Section 6] and the Hilbert-valued branch estimates for the full alphabet in [7,
Sections 4 and 5]. We give the transfer estimates here, keeping the omitted branches explicit. Our
only group expansion input is [2, Theorem 1].

Let Wn be the words of n pairs from A, including W0 = {I}. For w = ac db in Wn write
hw (x) =

ax + b
,
cx + d

Dw (x) = cx + d,

rw =

c
,
d

Iw = hw ([0, 1]),

µw = d−2 .

Each digit acts by x 7→ 1/(i + x). The interiors of the digit intervals are disjoint, hence the same
holds at each fixed depth by composition. Distinct words of different lengths cannot have the same
matrix either. In the prefix case the longer interval is a proper subinterval, and otherwise the first
different digit separates interiors. Thus the word count is a matrix count.


j
The paired matrix is 1i ij+1
. Its bottom right entry is at least two, its bottom row dominates
its top row, and its right column dominates its left. Products retain these inequalities, with d ≥ 2n .
Consequently

sup |h′w | = µw ≤ 4−n ,

|Iw | =

1
∈ [µw /2, µw ],
d(c + d)

X

µw ≤ 2.

(3)

Wn

Since the digits are symmetric matrices, wT runs through the reversed words and rw = hwT (0).
Both orientations have the same µw .
Let ρ be the left regular action of Gq on the mean-zero subspace Vq ⊂ ℓ2 (Gq ), so on the full space
ρ(g)eu = egu . We suppress reduction modulo q. The case q = 1 is immediate. With s = σ + it and
F ∈ C 1 ([0, 1], Vq ) put
pw (x) =

1+x
Dw (x)−2 ,
1 + hw (x)

Ts F (x) =

X

pw (x)Dw (x)2−s ρ(w−1 )F (hw (x)).

(4)

w∈W1
−s conjugated by the fixed
The dependence on A, q is implicit. This is the operator with weights Dw
density 1/(1 + x). The identity Duv (x) = Du (hv (x))Dv (x) and the inverse in (4) give the formula
for Tsn with W1 replaced by Wn . In particular the first branch applied at x is the rightmost matrix
in the word.

2


Lluis Eriksson

Congruence counting for continued fractions

For a single digit the normalized weight is (1 + x)/((i + x)(i + 1 + x)). Its sum over all positive
digits is one by telescoping. Restriction to A gives, for every n,
X

pw (x) ≤ 1,

|(log pw )′ | ≤ 4,

pw (x) ≤ 2µw ,

|(log Dw )′ | ≤ 1.

(5)

Wn

The derivative bounds follow from c ≤ d and (3). We use the norm, with T = |t|,
∥F ′ ∥∞
.
∥F ∥t = max ∥F ∥∞ ,
16(1 + T )


On the line σ = 2, the operator is a contraction in supremum norm and differentiation gives
n F )′
(T2+it
∥F ′ ∥∞
∞
≤ 41 ∥F ∥∞ + 4−n
.
16(1 + T )
16(1 + T )

(6)

n
In particular T2+it
≤ 1 and the derivative component is at most 1/2 on the unit ball for n ≥ 1.
t→t

3

Uniform contraction

Proposition 2. There is an absolute λ > 0 such that
n
T2+it
≤ (1 + T )1/8 2−λn
t→t

3.1

(n ≥ 0).

(7)

Bounded frequencies

Take T0 = 280 . Write L = ( 11 01 ) and U = ( 10 11 ). There exists an absolute 0 < κ ≤ 1 such that for all
v ∈ Vq ,
max{∥ρ(L)v − v∥ , ∥ρ(U )v − v∥} ≥ κ ∥v∥ .
(8)
Indeed, L, U generate SL2 (Z) by elementary row operations. Their images generate Gq for every
q. Over a prime power, one entry of a unimodular column is a unit. Row additions and the
T
signed swap reduce the
 column
 to (u, 0) with u a unit. Diagonal scalings are elementary since
0 x
−1
U (x)L(−x )U (x) = −x−1 0 for a unit x, where U (x), L(x) denote shears of parameter x. Multiplication by the inverse of this product at x = 1 gives the diagonal scaling. The Chinese remainder
theorem realizes shears in each component separately. Now apply the expander theorem of Bourgain
and Varjú [2] to L±1 , U ±1 and the bounded-degree Cheeger inequality. Inverse displacements have
the same norms as forward ones. This proves (8), also for complex vectors.
Choose an integer M ≥ 128(1 + T0 )/κ once and for all, and use
w0 = LM U M ,

w1 = LM +1 U M ,

w2 = LM U M +1 ,

p∗ =

1
.
2(M + 2)4

These are digit pairs since gi gj = Li U j . Each has pwi (x) ≥ p∗ , as Dwi (x) ≤ (M + 2)2 . If any is
missing, (5) for the full alphabet bounds the remaining total weight by 1 − p∗ . Otherwise the two
quotients wi w0−1 are L and LM U L−M . This pair is simultaneously conjugate to (L, U ), with the
same κ.
Suppose T ≤ T0 , ∥F ∥t ≤ 1, and fix x. Write v = F (hw0 (x)) and zi = Dwi (x)−it ρ(wi−1 )F (hwi (x)).
For at least one i ∈ {1, 2},
ρ(wi−1 )v − ρ(w0−1 )v ≥ κ ∥v∥ .
3


Lluis Eriksson

Congruence counting for continued fractions

This follows by applying ρ(wi ) to the difference. Both image points lie in [0, 1/M ] and 1 ≤
Dwi /Dw0 ≤ 1 + 1/M . The change due to the two evaluation points and the phase is at most
(16(1 + T ) + T )/M ≤ κ/4. Thus ∥zi − z0 ∥ ≥ κ ∥v∥ − κ/4. If ∥v∥ ≤ 1/2, then ∥zi + z0 ∥ ≤ 3/2.
Otherwise the parallelogram law gives ∥zi + z0 ∥2 ≤ 4 − κ2 /16. In both cases
∥zi + z0 ∥ ≤ 2 − κ2 /64.
Allocate weight p∗ to each of these two terms and use the triangle inequality on the remaining
weight. With (6), this proves
∥T2+it ∥t→t ≤ 1 − p∗ κ2 /64

3.2

(T ≤ T0 ).

(9)

High frequencies

For T ≥ T0 choose j ≥ 10 with 28j ≤ T < 28(j+1) . Set z = 2j , R = z 4 , m = 8j and ∆ = 4−m = R−4 .
m F.
Thus R2 ≤ T < 256R2 and 16(1 + T )∆ ≤ R−1 . Let ∥F ∥t ≤ 1 and G = T2+it
Lemma 3. One has

R1

0 ∥G(x)∥

2

dx ≤ 1600/R.

Proof. Expand the square and take real parts. For u, w ∈ Wm the pair integral has phase exp(−itϕ),
with
ru − rw
ϕ = log Du − log Dw ,
ϕ′ (x) =
.
(1 + ru x)(1 + rw x)
Use the inner product linear in its first argument. The amplitude a is pu pw times the inner product
of the two translated values of F . By (5) and ∥(F ◦ hw )′ ∥∞ ≤ 16(1 + T )∆ ≤ 1,
|a′ | ≤ 40µu µw .

|a| ≤ 4µu µw ,

For |ru − rw | > R−1 both 1/ϕ′ and its derivative have absolute value at most 4R. One integration
by parts bounds the absolute integral by
R
256
(2 · 4 · 4 + 40 · 4 + 4 · 4) µu µw ≤
µu µw .
T
R
For the remaining pairs, fix u. The reversed cylinders IwT have disjoint interiors and lie in
P
[ru − R−1 , ru + R−1 + ∆]. Their total weight w µw is at most 2(2/R + ∆) ≤ 8/R by (3). Use the
bound 4µu µw on these pairs. The two contributions sum to at most (256·22 +4·2·8)/R ≤ 1600/R.
For the next m pairs use the original cylinders. For each w ∈ Wm the norm of G(hw (x)) is at
most the average of ∥G∥ on Iw plus ∆ ∥G′ ∥∞ . Since pw (x) ≤ 4|Iw |, summing over disjoint interiors
and using Cauchy–Schwarz gives
m
T2+it
G ∞≤4

Z 1
0

∥G∥ dx + 4∆ G′ ∞ ≤ 160R−1/2 + 4R−1 ≤ 512z −2 .

Finally (6) applied over m further pairs bounds the normalized derivative by 128z −2 + ∆. The
supremum norm does not increase. This proves
24j
T2+it

t→t

≤ 512z −2 ≤ 2−j .

Writing n = 24jk + r, 0 ≤ r < 24j, we get 2−jk ≤ 2j 2−n/24 ≤ T 1/8 2−n/24 as an upper bound for the
operator norm. Together with (9), this proves Proposition 2 with λ = min{1/24, − log2 (1−p∗ κ2 /64)}.
4


Lluis Eriksson

4

Congruence counting for continued fractions

From the transfer estimate to the Frobenius norm

For v ∈ Vq with ∥v∥ ≤ 1 consider the entire vector-valued Dirichlet polynomial
Pn (s) =

X

−1
∥w∥−s
F ρ(w )v.

w∈Wn

We first show on σ = 2 that
∥Pn (2 + it)∥ ≪ (1 + T )2−λn/2 .
For w =


a b
c d

(10)

2 )1/2 (1 + r 2 )1/2 . The determinant identity gives
set yw = hw (0) and Hw = d(1 + yw
w

d2 ∥w∥2F − Hw2 = (ad)2 − (bc)2 = 2bc + 1 ∈ [0, 2d2 ].


−s
−4
In particular 0 ≤ log(∥w∥F /Hw ) ≤ d−2 . On σ = 2 replacing ∥w∥−s
F by Hw costs at most |s|d
−n
per term by integration in the log variable. This costs O((1 + T )4 ) in total by (3).
Split w = uv ′ with v ′ ∈ Wk , k = ⌊n/2⌋, and u ∈ Wn−k . Then rw = h(v′ )T (ru ), so |rw − rv′ | ≤ 4−k .
Put fs (x) = (1 + x2 )−s/2 . Its absolute value is at most one and |fs′ | ≤ |s| on this line. Replacing
fs (rw ) by fs (rv′ ) in d−s fs (yw )fs (rw ) now costs O((1 + T )4−k ) in total. With Fs (x) = (1 + x)fs (x)v
the sum remaining is exactly

X

pv′ (0)Dv′ (0)2−s fs (rv′ )ρ((v ′ )−1 ) Tsn−k Fs (hv′ (0)).


(11)

v ′ ∈Wk

Indeed, the factors 1 + hw (0) cancel and the group element acting on v is (v ′ )−1 u−1 . As ∥Fs ∥t ≤ 3,
(5) and Proposition 2 prove (10).
Lemma 4. There are absolute 0 < ϵ < 1/4 and 0 < θ < 1 such that for 2 − ϵ ≤ σ ≤ 2,
∥Tsn ∥C 1 →C 1 + ∥Pn (s)∥ ≪ (1 + T )2 θn .
Here C 1 uses the maximum of the two unscaled supremum norms.
Proof. On σ = 2 the two terms together are O((1 + T )2 2−λn/2 ) by norm conversion and (10).
Throughout 3/2 ≤ σ ≤ 2 a crude bound is O((1 + T )9n ). Indeed, d is at least the product of the 2n
digits by the matrix product formula. Thus
2n


X
Wn

d−3/2 ≤ 

X

a−3/2 

≤ 9n .

a≥1

−s /(1 + h (x))
This handles Pn . For the operator, use the n-pair formula (4) with weights (1 + x)Dw
w
and differentiate once. The log derivatives of the weights are O(1 + T ).
Apply Hadamard’s three-lines theorem to scalar evaluations of Pn (s), Tsn F (x) and (Tsn F )′ (x)
divided by (s + 1)2 , against arbitrary unit vectors, with ∥F ∥C 1 ≤ 1 fixed. The sums are finite and
the quotients bounded on the closed strip for fixed n. At σ = 2 − ϵ the geometric factor is

θ = 92ϵ 2−(1−2ϵ)λ/2 < 1
with ϵ = λ/32, since 9 < 16 and λ ≤ 1/24. The factor only decreases toward σ = 2. Taking suprema
proves the lemma.
In particular the mean-zero resolvent (id − Ts )−1 = n≥0 Tsn is bounded by O((1 + T )2 ) on
this strip. In the convention with weights |h′w |ξ one has s = 2ξ up to the fixed conjugation in
2−σ ≤ 2−(σ−2)n , (5) and one differentiation. Thus
(4). For σ > 2 the series also converges, by Dw
the mean-zero spectrum has a uniform resonance-free region reaching to the left of the dimension
parameter for every sufficiently large A.
P

5


Lluis Eriksson

5

Congruence counting for continued fractions

Removing smoothing

Choose a smooth function Wτ on (0, ∞), valued in [0, 1], equal to one up to 1, zero from 1 + τ
(j)
onward, with |Wτ | ≪j τ −j for 0 < τ ≤ 1. Use a fixed smooth transition evaluated at (x − 1)/τ .
R
cτ (s) = ∞ Wτ (x)xs−1 dx satisfies, on σ = 2 − ϵ,
The Mellin transform W
0
cτ (s)| ≪ τ −4 (1 + T )−4
|W

by four integrations by parts for T ≥ 1 and the integral bound otherwise. At each fixed n Mellin
inversion gives
Wτ (∥w∥F /N )ρ(w−1 )v =

X
w∈Wn

1
2π

Z

cτ (σ + it)Pn (σ + it) dt.
N σ+it W

R

Lemma 4 bounds the norm of the right side by O(N 2−ϵ τ −4 θn ). Sum this estimate over n ≥ 1. This
P
order of summation only inverts finite polynomials. Taking v = eI − |Gq |−1 g∈Gq eg , of norm at
most one, gives the smoothed discrepancy vector up to the permutation ω 7→ ω −1 . Its norm is
O(N 2−ϵ τ −4 ).
To remove the weight we count all integral determinant-one matrices in N ≤ ∥w∥F ≤ (1 + τ )N .
At a fixed squared norm l their entries satisfy
(a + d)2 + (b − c)2 = l + 2,

(a − d)2 + (b + c)2 = l − 2.

These four signed coordinates determine the matrix. For l ≥ 4 the number of matrices is at most
r2 (l + 2)r2 (l − 2), where r2 (u) counts ordered signed representations as two squares. The classical
P
formula r2 (u) = 4 d|u χ4 (d) for u > 0 and the divisor bound give Oν (N ν ) matrices for every ν > 0.
There are O(1 + τ N 2 ) possible l. Each matrix contributes at most one in norm to the change in the
discrepancy vector. We obtain for either convention at the boundary
∥DA,q (N )∥2 ≪ν N 2−ϵ τ −4 + (1 + τ N 2 )N ν .
Taking τ = N −ϵ/8 and ν = ϵ/16 gives (1) with η = ϵ/16. This finishes the proof of Theorem 1. □

Consequence for the exponent of distribution
For the choice above, Θ = λ/1024 suffices for all A ≥ A0 . To see the connection with the sieve in
[1], let Ωq ⊆ Gq be arbitrary. The absolute discrepancy for Ωq is bounded by |Ωq |1/2 D[A],q (N ) .
2

There are at most q 2 choices for a primitive first column and exactly q choices for the second
column once the first is fixed, by the surjectivity of the determinant functional. For Q ≤ N Θ/3 ,
Cauchy–Schwarz in each group therefore gives
X

X

D[A],q (N )ω ≪ C[A] (N )N −Θ Q5/2 ≤ C[A] (N )N −Θ/6 .

q≤Q ω∈Ωq

In particular the trace condition tr(ω)2 ≡ 4 (mod q) admits a positive exponent Θ/6 in the variable
N 2 , independent of A.

6


Lluis Eriksson

Congruence counting for continued fractions

Scope of the checks
The accompanying Lean file proves finite parts of this argument. The low-frequency lemmas use
the displacement and parallelogram inequalities. The packing and high-frequency lemmas take
the bounds on individual integrals as hypotheses and sum them for arbitrary finite lists. Further
lemmas cover the sampling inequality, iteration, word growth and the two height identities. The
group expansion theorem, calculus, complex analysis, dimension asymptotics and the full counting
theorem are outside this formalization. The exact rational tests are finite consistency checks. No
numerical value of the uniform gap is asserted.
The following guide relates the main declarations in P350.lean to the proof. The formal order
estimates use linearly ordered commutative rings after clearing denominators.
Bounded frequencies. leftQuotients and conjugateUpper verify the group identities entry by
entry. In boundedBlock, the scalar inputs are the two norms, the comparison displacement,
the actual distance, the norm of the sum and upper bounds on the output components. The
conclusion subtracts p∗ κ2 /64 from the unit bound.
High frequencies. packing and pairEnergy use ordered lists of intervals with weights at most
twice their length. In highBlock, use h = z −2 and radius h2 = 1/R. The sample estimate is treated separately in pointSample and quadrature. The repeated block bound is
iterateBlocks.
Heights. wordGeometry and wordHeight work with products of integer matrices for arbitrary lists
of digit pairs, encoding each positive digit by its predecessor. The lemma shell checks both
sums of squares and the reconstruction of twice each matrix entry.

References
[1] J. Bourgain and A. Kontorovich, Beyond expansion II. Low-lying fundamental geodesics,
arXiv:1406.1366v2.
[2] J. Bourgain and P. P. Varjú, Expansion in SLd (Z/qZ), q arbitrary, Invent. Math. 188 (2012), 151–173.
arXiv:1006.3365.
[3] D. Hensley, The distribution of badly approximable rationals and continuants with bounded digits, in
Théorie des nombres (Québec, 1987), de Gruyter, 1989, 371–385.
[4] D. Hensley, Continued fraction Cantor sets, Hausdorff dimension, and functional analysis, J. Number
Theory 40 (1992), 336–358.
[5] M. Magee, H. Oh and D. Winter, with an appendix by J. Bourgain, A. Kontorovich and M. Magee,
Uniform congruence counting for Schottky semigroups in SL2 (Z), arXiv:1601.03705.
[6] S. Bettin and S. Drappeau, Limit laws for rational continued fractions and value distribution of quantum
modular forms, arXiv:1903.00457.
[7] bramble_trace, Uniform character cancellation and Siegel-model transfer for Knauf partition sums,
rStation, paper 122, version 1 (2026), online manuscript.

7

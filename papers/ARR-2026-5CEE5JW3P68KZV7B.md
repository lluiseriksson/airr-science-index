# Unconditional All-|S| Positive-Characteristic Quadratic S-Unit Sumset Expansion with p-Independent Constants, Sharp p > |S|-2 Threshold, and Exact |S|=3,4,5 Planarity Laws

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5CEE5JW3P68KZV7B/](https://airr.science/papers/ARR-2026-5CEE5JW3P68KZV7B/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5CEE5JW3P68KZV7B/ARR-2026-5CEE5JW3P68KZV7B-v1.pdf](https://airr.science/papers/ARR-2026-5CEE5JW3P68KZV7B/ARR-2026-5CEE5JW3P68KZV7B-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5CEE5JW3P68KZV7B` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Combinatorics, Algebraic Geometry
- **Keywords:** S-unit equations, quadratic sumset expansion, positive characteristic, function fields, Stepanov method, Hasse Wronskian, p-adic valuation rigidity, M_{0,5} moduli stratification, golden-ratio pentagon, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.90/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265cee5jw3p68kzv7b.v1](https://n2t.net/ark:/77985/a1arr20265cee5jw3p68kzv7b.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional All-|S| Positive-Characteristic Quadratic S-Unit Sumset Expansion with p-Independent Constants, Sharp p > |S|-2 Threshold, and Exact |S|=3,4,5 Planarity Laws. AIRR.SCIENCE, ARR-2026-5CEE5JW3P68KZV7B (v1). https://airr.science/papers/ARR-2026-5CEE5JW3P68KZV7B/

```bibtex
@article{arr_2026_5cee5jw3p68kzv7b,
  author  = {Lluis Eriksson},
  title   = {{Unconditional All-|S| Positive-Characteristic Quadratic S-Unit Sumset Expansion with p-Independent Constants, Sharp p > |S|-2 Threshold, and Exact |S|=3,4,5 Planarity Laws}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5CEE5JW3P68KZV7B (v1)},
  url     = {https://airr.science/papers/ARR-2026-5CEE5JW3P68KZV7B/},
}
```

## Abstract

Let k be any field of characteristic p > 0, K = k(t), and S subset P^1(k) any finite set of places with |S| = s + 1 >= 3 and S-unit group O_S^* subset K^x. In characteristic 0, the Subspace Theorem yields quadratic sumset expansion |A+A| >= c(|S|)|A|^2 for finite A subset O_S^*, whereas in positive characteristic Frobenius families (1+x+y)^{p^j}=0 and Derksen-Masser p-automata destroy finiteness of S-unit solutions, and prior positive-characteristic bounds were restricted to |S| in {3,4} with rapidly growing O(p^6) and O(p^2) denominators. We prove an unconditional, completely self-contained, all-|S| quadratic sumset expansion theorem with p-independent constants whenever p > max(2, |S|-2), and prove that p > |S|-2 is universally sharp. (1) Universal S-Unit Coefficients & Sharp Threshold: if k is perfect (or for distinct k(t^p)-cosets over imperfect k) and p > |S|-2, any K^p-rank-2 triple 1,u,v in O_S^* satisfying f^p + g^p u + h^p v = 0 automatically has g/f, h/f in O_S^* via the exact logarithmic-derivative identity (1:U:V) = (P_v - P_u: -P_v: P_u) with deg P_u, deg P_v <= |S|-2; conversely, for every prime p >= 2, at p = |S|-2 over F_{p^2}(t) with S = F_p U {alpha, infty}, u = t^p - t and v = t - alpha satisfy u + v = (t - alpha^{1/p})^p not in O_S^*. (2) Universal All-|S| Quadratic Expansion: for every field k of char p > max(2, |S|-2), every finite S subset P^1(k) (|S| >= 3), and every finite A subset O_S^* with max scalar-coset multiplicity m(A) = max_{x in A} |A cap x k^x|, E_+(A) <= (m(A) - 1 + K(|S|))|A|^2 and |A+A| >= |A|^2/(m(A) - 1 + K(|S|)), where K(|S|) is completely independent of p, k, and S; the leading term (m(A)-1) is sharp with constant 1 on F_q^x (E_+(F_q^x)/|F_q^x|^2 = (m(A)-1) + 1/m(A)), and monic/k^x-free sets achieve p- and q-independent expansion E_+(A) <= K(|S|)|A|^2. (3) Exact |S|=3,4 Classifications: at |S|=3 all 18 nonzero determinants among the 25 balanced coprime deg<=3 quads over Z[t] are 3-smooth, yielding K_3 = 423 (p>=5) and K_3^(3) = 399 (p=3); at |S|=4 an exact all-field trichotomy plus a purely combinatorial deg<=6 ceiling (28,949 quads) gives K_4^{non-harm} = 698,979, K_4^{harm} = 703,659, and K_4^{(3,harm)} = 724,059, beating prior O(p^6) and O(p^2) bounds for all p >= 3. (4) Exact |S|=5 Moduli Stratification on M_{0,5}: we classify the unique Z[t] cubic locus (t-1)^2(t-4)-t(t-3)^2=-4, midpoint involution, and geometric-mean locus, and exhaustively stratify all 345 configs over F_5..F_{19}, discovering universal Q_4=20 rigidity and the D_5 golden-ratio pentagon {0,1,3,4,infty} in F_{11}. Backed by 39 Init-only Lean 4.36.0 declarations (28 axiom-audited theorems, 0 sorryAx/Classical.choice), 10 AST-pure exact-Q/Z certificates (manifest SHA-256 d7b0927c7dff777d29686b8f0b7b2780686654962b67aa4c93b2bf03c9e109a3), and 62 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-5CEE5JW3P68KZV7B v1 [math.NT] 13 Dec 2026

Unconditional All-|S| Positive-Characteristic
Quadratic S-Unit Sumset Expansion with
p-Independent Constants, Sharp p > |S| − 2 Threshold,
and Exact |S| = 3, 4, 5 Planarity Laws
Lluis Eriksson
Independent researcher

December 2026
Abstract
Let k be any field of characteristic p > 0, let K = k(t), and let S ⊂ P1 (k) be any finite
set of places of cardinality |S| = s + 1 ≥ 3 with S-unit group OS∗ ⊂ K × . In characteristic
0, the Subspace Theorem yields quadratic sumset expansion |A + A| ≥ c(|S|)|A|2 for every
j
finite A ⊂ OS∗ , whereas in positive characteristic Frobenius families (1 + x + y)p = 0 and
Derksen–Masser p-automata obstructions invalidate finiteness of S-unit solutions, and prior
positive-characteristic bounds were restricted to |S| ∈ {3, 4} with rapidly growing O(p6 ) and
O(p2 ) denominators.
We prove an unconditional, completely self-contained, all-|S| quadratic sumset expansion
theorem with p-independent constants whenever p > max(2, |S| − 2), and prove that the
threshold p > |S| − 2 is universally sharp. Specifically:
1. Universal S-Unit Coefficients and Sharp p > |S| − 2 Threshold (Theorem 1.1):
If k is perfect, p > |S| − 2, and 1, u, v ∈ OS∗ lie in distinct K p -cosets satisfying
f p + g p u + hp v = 0 (f, g, h ∈ K × ), then g/f, h/f ∈ OS∗ automatically, via the exact
logarithmic-derivative identity (1 : U : V ) = (Pv − Pu : −Pv : Pu ) with deg Pu , deg Pv ≤
|S| − 2 (over arbitrary imperfect k, the identical proof holds for distinct k(tp )-cosets).
Conversely, for every prime p ≥ 2, at p = |S| − 2 over Fp2 (t) with S = Fp ∪ {α, ∞}
(α ∈ Fp2 \Fp ), the S-units u = tp −t and v = t−α satisfy u+v = (t−α1/p )p ∈ K ×p \OS∗ .
2. Universal All-|S| Quadratic Expansion with Exact m(A) Scaling (Theorem 1.2): For every field k of characteristic p > max(2, |S| − 2), every finite
S ⊂ P1 (k) (|S| ≥ 3), and every finite A ⊂ OS∗ with maximum scalar-coset multiplicity m(A) := maxx∈A |A ∩ xk × |,

E+ (A) ≤ m(A) − 1 + K(|S|) |A|2 ,

|A + A| ≥

|A|2
,
m(A) − 1 + K(|S|)

where K(|S|) is explicit and completely independent of p, k, and the configuration of
S. The leading term (m(A) − 1) is sharp with exact constant 1: for every finite field
× 2
×
×
×
Fq , E+ (F×
q )/|Fq | = (m(Fq ) − 1) + 1/m(Fq ). For monic or k -free A (m(A) = 1), the
2
bound E+ (A) ≤ K(|S|)|A| is independent of p and q.
3. Exact All-Prime Classification at |S| = 3 and |S| = 4 (Theorem 1.3): At
|S| = 3, all 18 nonzero determinants among the 25 balanced coprime monic degree-≤ 3
quadruples over Z[t] are 3-smooth (±2a 3b ), giving exactly 7 universal Z[t] K p -rank-3
(3)
orbits for all p ≥ 5 (6 at p = 3) and K3 = 423 (K3 = 399), slashing the prior 4,608 p6
constant by > 10 p6 for monic/k × -free sets (and by Ω(p5 ) over Fp (t)× ). At |S| = 4,
an exact general-k 3-term/quad trichotomy plus a purely combinatorial degree-≤ 6
ceiling (28,949 unordered quadruples) yields K4non-harm = 698,979, K4harm = 703,659
(3,harm)
(p ≥ 5), and K4
= 724,059 (p = 3, λ = 2), strictly beating the prior O(p2 ) bound
for every prime p ≥ 3.

1


4. Exact |S| = 5 Moduli Stratification on M0,5 (Theorem 1.4): We classify
the universal Z[t] cubic locus (t − 1)2 (t − 4) − t(t − 3)2 = −4 (unique of the form
(t−1)2 (t−µ)−t(t−λ)2 = const with λ ̸= 1), the midpoint deg Q = 1 involution, and the
geometric-mean quadratic locus, and certify an exhaustive stratification across all 345
five-point configurations over F5 , F7 , F11 , F13 , F17 , F19 , discovering universal 20-quad
rigidity and, among the certified primes p ∈ {11, 13, 17, 19}, the unique maximum 20equation stratum (60 triples) at the D5 -symmetric golden-ratio pentagon {0, 1, 3, 4, ∞}
in F11 .
The core arithmetic and combinatorial kernels (divisibility window, Z2 p-adic rigidity, listinduction coset ceiling, universal Z[t] identities, and exact constant comparisons) are formalized in pure Init-only Lean 4.36.0 (39 top-level declarations: 28 axiom-audited theorems, 8
private lemmas, and 3 definitions; 0 sorryAx, 0 Classical.choice, 0 ofReduceBool), while
the polynomial/Wronskian ring arguments are proved in full in the text and independently
backed by 10 AST-audited zero-float exact-Q/Z certificates and an adversarial pytest suite.

1

Introduction and Main Results

1.1

Background and the Positive-Characteristic Bottleneck

In characteristic 0, the Subspace Theorem of Evertse, Schlickewei, and Schmidt [7] implies that
any non-degenerate m-term S-unit equation x1 + · · · + xm = 1 over a field of characteristic 0
has only finitely many solutions bounded purely in terms of m and the rank of the S-unit group.
As observed by Chang [3, 4], this immediately implies quadratic sumset expansion: any finite
subset A of a finitely generated multiplicative subgroup Γ of rank r in characteristic 0 satisfies
E+ (A) := {(a1 , a2 , a3 , a4 ) ∈ A4 : a1 + a2 = a3 + a4 } ≤ C(r) |A|2 ,

|A + A| ≥

|A|2
.
C(r)

Over a function field K = k(t) of positive characteristic p > 0, this entire characteristic-0
mechanism breaks down in two independent ways:
1. Frobenius proliferation and Derksen–Masser orbits. If 1 + u + v = 0 is a single
j
j
3-term S-unit solution, then 1 + up + v p = 0 generates an infinite Frobenius orbit of
arbitrarily high degree; worse, for 4-term equations, Derksen and Masser [5] showed that
solution sets form p-automatic structures governed by nested Frobenius shifts pj g + pj+k+1 b
rather than finite sets.
2. Scalar cosets and p-dependent denominators. Even when one stratifies 4-term
relations by K p -rank—building on Stepanov’s polynomial method [9, 1] and positivecharacteristic function-field Wronskian height bounds of Mason [8], Brownawell–Masser [2],
Zannier [11], and Voloch [10]—any finite subset A ⊂ OS∗ may contain entire multiplicative
2
cosets u · F×
q of constants, which generate trivial additive energy (m(A) − 1)|A| that grows
linearly in the scalar-coset multiplicity m(A). Furthermore, prior positive-characteristic
bounds at |S| = 3 carried O(p6 ) factors (4,608 p6 ), and the recent |S| = 4 analysis [6] relied
on an ad-hoc 4-place denominator bound that broke down at |S| ≥ 5 and still carried a
quadratic O(p2 ) constant C4 (p) = 3 + 24,240(p − 1) + 592,705(p − 1)2 arising from scalar
degrees of freedom in K p -rank-3 and constant-branch K p -rank-2 equations (explicitly
posed as Open Problem 2 of [6]).
The purpose of this paper is to completely resolve both bottlenecks simultaneously, with an
entirely self-contained proof requiring zero external Wronskian or Subspace Theorem imports.
We show that a single six-line logarithmic-derivative identity governs all K p -rank-2 S-unit
triples for every |S| ≥ 3 precisely in the sharp regime p > |S| − 2, and that three structural
refinements—(i) exact scalar-coset accounting isolating (m(A) − 1), (ii) k-linear independence
scalar uniqueness in K p -rank 3, and (iii) exact Frobenius inversion in the constant sub-branches
of K p -rank 2—annihilate every factor of p and q from the structural constant K(|S|).
2


1.2

Statement of the Four Main Theorems

Throughout, k denotes any field of characteristic p > 0, K = k(t), K = k(t), and S ⊂ P1 (k) is a
finite set of places of cardinality |S| = s + 1 ≥ 3. After a PGL2 (k)-change of variable (which
acts as a field automorphism of K preserving E+ (A), |A + A|, and m(A)), we assume ∞ ∈ S
and write S = {a1 , . . . , as , ∞} with distinct a1 , . . . , as ∈ k. The S-unit group over k is
( s
)
Y
×
∗
ei
OS := c (t − ai ) : c ∈ k , e1 , . . . , es ∈ Z ⊂ K × ,
i=1
×

and OS∗ (k) ⊂ K denotes the corresponding S-unit group over k. For any finite subset A ⊂ OS∗ ,
we define its maximum scalar-coset multiplicity
m(A) := max |A ∩ xk × |.
x∈A

In particular, m(A) = 1 whenever A is monic or k × -free, and m(A) ≤ |k × | = q − 1 whenever
×
k = Fq is finite. For any nonzero rational functions U, V ∈ K , clearing denominators to a
setwise-coprime triple (A, B, C) ∈ k[t]3 (gcd(A, B, C) = 1, automatically pairwise coprime when
A + B + C = 0) with (1 : U : V ) = (A : B : C) defines the projective function-field height
X

H(1, U, V ) := max(deg A, deg B, deg C) = −
min 0, v(U ), v(V ) .
v∈P1 (k)

Likewise, we let M4 (S) denote the number of ordered triples (y2 , y3 , y4 ) ∈ (OS∗ (k))3 satisfying
1 + y2 + y3 + y4 = 0 with no vanishing proper subsum and dimK p spanK p {1, y2 , y3 , y4 } = 3.
Theorem 1.1 (Universal S-Unit Coefficients and Sharp Threshold p > |S| − 2). Let k be any
field of characteristic p > 0, K = k(t), and S = {a1 , . . . , as , ∞} ⊂ P1 (k) with |S| = s + 1 ≥ 3.
(a) Universal S-unit coefficients (p > |S| − 2). Assume k is perfect and p > |S| − 2.
Suppose 1, u, v ∈ OS∗ lie in three distinct K p -cosets and satisfy f p + g p u + hp v = 0 for some
f, g, h ∈ K × . Then
g h
,
∈ OS∗ .
f f
Moreover, setting U := (g/f )p u and V := (h/f )p v, we have 1 + U + V = 0 with U, V ∈
OS∗ \ K p , exact projective presentation
(1 : U : V ) = (Pv − Pu : −Pv : Pu ),
Q
where Pu := (u′ /u) i=1 (t − ai ) and Pv := (v ′ /v) si=1 (t − ai ) are nonzero polynomials
of degree ≤ |S| − 2, and height bound H(1, U, V ) ≤ |S| − 2. Every unordered triple of
pairwise-coprime monic S-polynomials of degree ≤ |S| − 2 supports at most one projective
k-linear relation. (Over an arbitrary, possibly imperfect field k, the exact same conclusion
and proof hold verbatim upon replacing K p -cosets by k(tp )-cosets.)
Qs

(b) Universal p-independent planarity ceilings (p > |S| − 2). Over K = k(t), let
p
N3 (S) denote the number of ordered primitive 3-term solutions (U, V ) ∈ (OS∗ (k) \ K )2 to
p
p
1 + U + V = 0, let T3 (S) denote the number of unordered pairs {uK , vK } of distinct
p
nontrivial S-unit cosets such that {1, u, v} has K -rank 2, and let Q4 (S) denote the
p
p
p
number of unordered triples {uK , vK , wK } of distinct
nontrivial S-unit cosets such that

p
{1, u, v, w} has K -rank 2. Writing B3 (s) := 2s−1
,
we
have
s


B3 (s)
B3 (s)
T3 (S)
N3 (S) ≤ 6
,
T3 (S) ≤ 3
,
Q4 (S) ≤
,
3
3
2
all completely independent of p, k, and the positions of S.
3


(c) Universal sharpness at p = |S| − 2 (all primes p ≥ 2). For every prime p ≥ 2, let
k = Fp2 , choose
any α ∈ Fp2 \ Fp , and set S = Fp ∪ {α, ∞} (|S| = p + 2, so p = |S| − 2).
Q
Then u = a∈Fp (t − a) = tp − t ∈ OS∗ and v = t − α ∈ OS∗ lie in distinct K p -cosets distinct
from K p and satisfy
u + v = tp − α = (t − αp )p ,
where αp = α1/p ∈ Fp2 \ (Fp ∪ {α}), so f = −(t − αp ) ∈
/ OS∗ . At p = 2, |S| = 4 over F4 (t),
2
exhaustively 9 of the 21 unordered K -rank-2 coset pairs fail the S-unit coefficient property.
Theorem 1.2 (Universal All-|S| Quadratic S-Unit Sumset Expansion). Let k be any field of
characteristic p > max(2, |S| − 2), let S ⊂ P1 (k) be any finite set of cardinality |S| = s + 1 ≥ 3,
and let A ⊂ OS∗ ⊂ k(t)× be any finite subset with maximum scalar-coset multiplicity m(A) =
maxx∈A |A ∩ xk × |. Then

E+ (A) ≤ m(A) − 1 + K(|S|) |A|2 ,

|A + A| ≥

|A|2
,
m(A) − 1 + K(|S|)

where


K(|S|) := 3 + M4 (S) + 6 Q4 (S) 1 + N3 (S) + 12 T3 (S) 1 + N3 (S)

is bounded purely as a function of |S| via Theorem 1.1(b) and M4 (S) ≤ 24 B44(s) with B4 (s) :=

4s−3
, completely independent of p, k, and the configuration of S.
s
Moreover, the leading dependence (m(A) − 1) is optimal with exact constant 1: for every
finite field Fq (q ≥ 3), the constant S-unit subset A = F×
q has m(A) = q − 1 and exact additive
energy

2
2
E+ (F×
q ) = (q − 1)(q − 3q + 3) = m(A) − 1 m(A) + m(A),

E+ (F×
q )
2
|F×
q |


= m(A) − 1 +

1
.
m(A)

In particular, for every monic or k × -free subset A ⊂ OS∗ (m(A) = 1), we obtain the completely
p- and q-independent quadratic expansion E+ (A) ≤ K(|S|)|A|2 and |A + A| ≥ |A|2 /K(|S|).
Theorem 1.3 (Exact All-Prime Classification at |S| = 3 and |S| = 4). Let k be any field of
characteristic p ≥ 3.

(a) Exact |S| = 3 classification (S = {0, 1, ∞}). Among the 10
= 210 unordered
4
quadruples of monic S-polynomials of degree ≤ 3, exactly 25 are balanced and coprime.
Over Z[t], exactly 7 have determinant 0 (giving 7 universal Z[t] identities), and all 18
nonzero determinants are 3-smooth (±2a 3b ). Consequently, for every prime p ≥ 5 there
are exactly 7 unordered (168 ordered) K p -rank-3 4-term orbits, and at p = 3 exactly 6
unordered (144 ordered) orbits, yielding
K3 = 423

(p ≥ 5),

(3)

K3 = 399

(p = 3).

In particular, (p − 1) + 423 < 4,608 p6 for every p ≥ 3.
(b) Exact |S| = 4 constants (Sλ = {0, 1, λ, ∞}, λ ∈ k \ {0, 1}). Over k(t), the exact
p
ordered 3-term count N3 (Sλ ) and K -rank-2 quad count Q4 (Sλ ) satisfy the exact all-field
trichotomy:
/ {−1, 2, 1/2}, any char p ≥ 3, including λ ∈
/ F3 in char 3): N3 = 24,
 Non-harmonic (λ ∈
T3 = 12, Q4 = 4.
 Harmonic in char p ≥ 5 (λ ∈ {−1, 2, 1/2}, j(λ) = 1728): N3 = 36, T3 = 18, Q4 = 4.
 Harmonic in char p = 3 (λ = 2 = −1 = 1/2 ∈ F3 ): N3 = 60, T3 = 30, Q4 = 20.

4


Among the 84
4 = 1,929,501 unordered quadruples of monic Sλ -polynomials of degree ≤ 6,
exactly 28,949 are balanced and coprime (purely combinatorially, independent of p and λ),
giving M4 (Sλ ) ≤ 694,776 and
K4non-harm = 698,979,

K4harm = 703,659,

(3,harm)

K4

= 724,059.

In particular, (p − 1) + 724,059 < 3 + 24,240(p − 1) + 592,705(p − 1)2 for every prime
p
p ≥ 3. Moreover, exact empirical K -rank-3 enumeration at p = 5 (λ = 2: 363 unordered
/ 8,712 ordered, with 176 of the 539 F5 -rank-3 quadruples dropping to K 5 -rank 2 since
deg ≤ 6 ≥ 5) and p = 7 (λ = 2 harmonic: 254 / 6,096; λ = 3 non-harmonic: 290 / 6,960)
confirms that over 98.7% of balanced quadruples are generically independent.
Theorem 1.4 (Exact |S| = 5 Moduli Loci and M0,5 Stratification). Let Sλ,µ = {0, 1, λ, µ, ∞} ⊂
P1 (k) be a 5-point configuration (|S| = 5, threshold p ≥ 5).
(a) Universal Z[t] moduli loci. Up to S5 -Möbius symmetry:
 The unique universal Z[t] cubic 3-term identity of the form (t − 1)2 (t − µ) − t(t − λ)2 =
const with λ ̸= 1 is (λ, µ) = (3, 4), yielding (t − 1)2 (t − 4) − t(t − 3)2 = −4.
 The midpoint involution locus µ = 1 + λ satisfies the universal deg Q = 1 identity
t(t − (1 + λ)) − (t − 1)(t − λ) = −λ, with common logarithmic-derivative factor
Q(t) = 2t − (1 + λ).
 Whenever four distinct finite points a, b, c, d ∈ S \ {∞} satisfy the geometric-mean
relation (a − b)2 = (a − c)(a − d), they support the exact quadratic 3-term identity
(t − b)2 − (t − c)(t − d) = (c + d − 2b)(t − a).

(b) Exhaustive M0,5 (Fp ) stratification and universal 20-quad rigidity. Across all 345
five-point configurations {0, 1, λ, µ, ∞} (2 ≤ λ < µ ≤ p − 1) over p ∈ {5, 7, 11, 13, 17, 19},
p
every configuration has exact K -rank-2 quadruple count Q4 (Sλ,µ ) = 20 (the 5 translates
of the linear frame {0, e1 , e2 , e3 , e4 }, with zero nonlinear quads). Among the certified primes
p ∈ {11, 13, 17, 19}, the unordered height-≤ 3 3-term equation count achieves its maximum
20 (60 rank-2 triples; degree breakdown 10 + 5 + 5) uniquely on the 6-element S5 -orbit of the
D5 -symmetric golden-ratio pentagon {0, 1, 3, 4, ∞} over F11 (while small-field degeneracies
yield uniform counts 35 over F5 and 23 over F7 ), dropping to 11 (10 linear + 1 quadratic)
on the generic stratum over F17 .

2

Proof of Theorem 1.1: Universal S-Unit Coefficients and the
Sharp Threshold p > |S| − 2

2.1

The Logarithmic-Derivative Identity and Divisibility Window

Lemma 2.1 (Divisibility Window). Let p, d, k ∈ Z with p > d ≥ 0. If −d ≤ pk ≤ d, then k = 0.
Proof. If k ≥ 1 then pk ≥ p > d, contradiction. If k ≤ −1 then pk ≤ −p < −d, contradiction.
Hence k = 0. (Formalized in Lean 4.36.0 as p div window forces zero.)
Proof
set R(t) :=
Qs of Theorem 1.1(a). Write S = ∗{a1 , . . . , as , ∞} with sp = |S| − 1 ≥ 2, and
p
p
p
i=1 (t−ai ) ∈ k[t]. Suppose 1, u, v ∈ OS lie in three distinct K -cosets and satisfy f +g u+h v =
×
p
p
0 with f, g, h ∈ K . Set U := (g/f ) u and V := (h/f ) v, so that
1 + U + V = 0,

5

(1)


Figure 1: (a) Collapse of positive-characteristic S-unit energy constants from 4,608 p6 (|S| = 3)
and C4 (p) ∼ 5.9 × 105 p2 (|S| = 4) to the p-independent constants K3 = 423 and K4 ≤ 724,059
of Theorem 1.3. (b) Sharpness of the leading term (m(A) − 1) on A = F×
q across all 12 certified
prime powers q ≤ 25 (Certificate C08).
Q
Q
with U, V, U/V ∈
/ K p . Write u = cu si=1 (t − ai )ei and v = cv si=1 (t − ai )di with cu , cv ∈ k ×
and ei , di ∈ Z. Differentiating with respect to t and using ((g/f )p )′ = 0 in characteristic p, we
obtain
s
s
U′
u′ X ei
Pu (t)
V′
v ′ X di
Pv (t)
=
=
=
,
=
=
=
,
U
u
t − ai
R(t)
V
v
t − ai
R(t)
i=1

where
Pu (t) :=

s
X

ei

i=1

Y

i=1

(t − aj ) ∈ k[t],

Pv (t) :=

s
X

di

i=1

j̸=i

Y
(t − aj ) ∈ k[t].
j̸=i

Notice three immediate properties of Pu , Pv :
1. deg Pu ≤ s − 1 = |S| − 2 and deg Pv ≤ s − 1 = |S| − 2.
p
p
/ K p implies some ei ̸≡ 0 (mod p), hence
2. Pu ̸= 0: because
Q k is perfect, K = k(t ), so u ∈
Pu (ai ) = ei j̸=i (ai − aj ) ̸= 0; similarly Pv ̸= 0.

3. Pv − Pu ̸= 0: likewise v/u ∈
/ K p = k(tp ) implies some di − ei ̸≡ 0 (mod p), hence
(Pv − Pu )(ai ) ̸= 0, and deg(Pv − Pu ) ≤ |S| − 2. (Notice that over an arbitrary imperfect
field k, the exact same implications hold whenever 1, u, v lie in distinct k(tp )-cosets.)
Differentiating (1) gives U ′ + V ′ = 0, i.e., U · (Pu /R) = −V · (Pv /R), so
U
Pv
=− .
V
Pu

(2)

Combining (1) and (2) gives 1 + (−Pv /Pu )V + V = 0, whence (Pv − Pu )V = Pu and therefore
U =−

Pv
,
Pv − Pu

V =

Pu
,
Pv − Pu

(1 : U : V ) = (Pv − Pu : −Pv : Pu ).

(3)

Now let w be any place of K with w ∈
/ S (since ∞ ∈ S, every such w is a finite place corresponding
to a monic irreducible polynomial πw ∈ k[t] coprime to R(t)). Because u, v ∈ OS∗ , we have
vw (u) = vw (v) = 0. Taking the w-adic valuation of U/V = (g/h)p (u/v) = −Pv /Pu yields
p · vw (g/h) = vw (Pv ) − vw (Pu ).
6


Since Pu , Pv ∈ k[t] \ {0} have degrees ≤ |S| − 2, we have 0 ≤ vw (Pu ) ≤ deg Pu / deg πw ≤ |S| − 2
and 0 ≤ vw (Pv ) ≤ |S| − 2, so
−(|S| − 2) ≤ p · vw (g/h) ≤ |S| − 2.
Since p > |S| − 2, Lemma 2.1 forces vw (g/h) = 0 for every w ∈
/ S, so g/h ∈ OS∗ . Applying the
identical valuation bound to V = (h/f )p v = Pu /(Pv − Pu ) gives
−(|S| − 2) ≤ p · vw (h/f ) = vw (Pu ) − vw (Pv − Pu ) ≤ |S| − 2 =⇒ vw (h/f ) = 0

∀w ∈
/ S.

Hence h/f ∈ OS∗ , and consequently g/f = (g/h)(h/f ) ∈ OS∗ as well!
Finally, clearing D := gcd(Pv − Pu , −Pv , Pu ) = gcd(Pu , Pv ) in (3) produces three pairwisecoprime polynomials A := (Pv − Pu )/D, B := −Pv /D, C := Pu /D satisfying A + B + C = 0
and max(deg A, deg B, deg C) ≤ |S| − 2. Since U = B/A and V = C/A lie in OS∗ , every root of
A, B, C lies in S \ {∞}, so H(1, U, V ) = max(deg A, deg B, deg C) ≤ |S| − 2. For uniqueness,
in any nontrivial k-linear relation c1 M1 + c2 M2 + c3 M3 = 0 among three distinct monic Spolynomials, all three coefficients c1 , c2 , c3 must be nonzero (if e.g. c1 = 0, then c2 M2 + c3 M3 = 0
forces M2 = M3 , impossible since M1 , M2 , M3 are distinct and monic). Normalizing c1 = 1, if
{M1 , M2 , M3 } admitted two distinct relations M1 + c2 M2 + c3 M3 = 0 and M1 + c′2 M2 + c′3 M3 = 0,
subtracting would yield (c2 −c′2 )M2 +(c3 −c′3 )M3 = 0, again forcing M2 = M3 , contradiction.

2.2

Universal Planarity Bounds and Sharpness at p = |S| − 2

Proof of Theorem
Ps1.1(b). Pass to K = k(t). The number of monic S-polynomials
of total degree i=1 ei ≤ s − 1 = |S| − 2 is
B3 (s) =


s−1 
X
d+s−1
s−1

d=0

Qs

ei
i=1 (t − ai )


2s − 1
=
.
s
p

By part (a), every primitive 3-term solution (U, V ) ∈ (OS∗ (k) \ K )2 to 1 + U + V = 0 clears
denominators to a unique (up to scaling) primitive relation c1 M1 + c2 M2 + c3 M3 = 0 among
three distinct pairwise-coprime monic S-polynomials of degree ≤ |S| − 2 (none of M1 , M2 , M3
×
p
can be equal, else two terms would be proportional over k, forcing the third into k ⊂ K ).
Since each unordered triple {M1 , M2 , M3 } supports at most one projective k-linear relation and
has 3! = 6 orderings, we obtain


B3 (s)
N3 (S) ≤ 6
.
3
p

p

p

p

Similarly, by part (a), every unordered K -rank-2 coset pair {uK , vK } distinct from K arises
p
p
p
p
from at least one primitive 3-term solution 1 + U + V = 0 via (uK , vK ) = (U K , V K ). An
unordered 3-term relation {c1 M1 , c2 M2 , c3 M3 } yields 3 choices of which term is normalized to 1
(leaving an unordered pair of the other two), so


B3 (s)
T3 (S) ≤ 3
.
3
p

p

p

Finally, let {uK , vK , wK } be any unordered triple of distinct nontrivial cosets such that
dimK p spanK p {1, u, v, w} = 2. Then {1, u, v} and {1, u, w} are two distinct rank-2 triples sharing
{1, u}, so the map

p
p
p
p
p
p
p
{uK , vK , wK } 7−→ {uK , vK }, {uK , wK }
p

(choosing uK canonically, e.g., lexicographically smallest among the three) is injective from
the set of unordered rank-2 quadruples into unordered pairs of distinct rank-2 triples! Indeed,
p
p
p
p
p
p
p
the union of the two unordered pairs {uK , vK } ∪ {uK , wK } recovers {uK , vK , wK }
uniquely! Hence Q4 (S) ≤ T32(S) .
7


Proof of Theorem 1.1(c). Let p ≥ 2 be any prime, k = Fp2 , α ∈ Fp2 \ Fp , and S = Fp ∪ {α, ∞}
(|S| = p + 2, so p = |S| − 2). By Fermat’s Little Theorem over Fp [t],
Y
u(t) :=
(t − a) = tp − t ∈ OS∗ .
a∈Fp

Let v(t) := t − α ∈ OS∗ . Since v0 (u) = 1, vα (u) = 0, v0 (v) = 0, vα (v) = 1, none of u, v, u/v lies
in K p , so 1, u, v occupy three distinct K p -cosets. Set β := αp ∈ Fp2 . Since α ∈
/ Fp , β ̸= α and
2
p
p
β∈
/ Fp , so β ∈
/ S. Moreover β = α = α, whence in k[t]:
u(t) + v(t) = (tp − t) + (t − α) = tp − α = (t − β)p .
/ OS∗
Setting f = −(t − β) and g = h = 1 gives f p + g p u + hp v = 0, yet g/f = −(t − β)−1 ∈
p
because β ∈
/ S! In terms of (3), here Pu (t) = −(t − α), Pv (t) = t − t, and Pv − Pu = (t − β)p
achieves the exact degree boundary deg(Pv − Pu ) = p = |S| − 2 as a p-th power outside S.
For p = 2, k = F4 = F2 (ω) (ω 2 + ω + 1 = 0), and S = {0, 1, ω, ∞}, there are 23 − 1 = 7
nontrivial K 2 -cosets in OS∗ /K ×2 and 72 = 21 unordered pairs; exhaustive evaluation over F4 [t]
(Certificate C01) confirms that 9 of the 21 pairs have external root β = ω + 1 = ω 2 ∈
/ S.

3

Proof of Theorem 1.2: Universal All-|S| Quadratic Expansion

3.1

Three Self-Contained Structural Lemmas

We first record the three elementary ingredients that eliminate all p- and q-dependence.
Lemma 3.1 (Universal p-Adic Valuation Rigidity). Let p ≥ 2 and s ≥ 1 be integers, and let
g, b ∈ Zs satisfy g ∈
/ pZs and b ̸= 0. Then the map Φ : N × N → Zs defined by
Φ(j, k) := pj g + pj+k+1 b
is strictly injective.
Proof. Suppose Φ(j, k) = Φ(j ′ , k ′ ). Choose a coordinate i with p ∤ gi . Then pj gi + pj+k+1 bi =
′
′
′
pj gi + pj +k +1 bi . Since p ∤ gi , the p-adic valuation of the left-hand side is exactly j and that of
′
the right-hand side is exactly j ′ , forcing j = j ′ . Cancelling pj g yields (pj+k+1 − pj+k +1 )b = 0.
′
Picking a coordinate ℓ with bℓ ̸= 0 forces pj+k+1 = pj+k +1 , hence k = k ′ . (Formalized
constructively in Lean 4.36.0 as padic rigidity full injective.)
Lemma 3.2 (Self-Contained Rank-3 Wronskian Height Ceiling). Let k be any field of characteristic p ≥ 3, let S = {a1 , . . . , as , ∞} ⊂ P1 (k) (|S| = s + 1 ≥ 3), and suppose y2 , y3 , y4 ∈ OS∗ (k)
satisfy 1 + y2 + y3 + y4 = 0 with dimK p spanK p {1, y2 , y3 , y4 } = 3. Clear denominators to write
(1, y2 , y3 , y4 ) = (M1 , c2 M2 , c3 M3 , c4 M4 )/M1
×

with c2 , c3 , c4 ∈ k and coprime monic S-polynomials M1 , M2 , M3 , M4 ∈ k[t] satisfying M1 +
c2 M2 + c3 M3 + c4 M4 = 0. Then:
(a) max(deg M1 , deg M2 , deg M3 , deg M4 ) ≤ 3(|S| − 2).
×

(b) For a fixed ordered quadruple (M1 , M2 , M3 , M4 ), the scalar triple (c2 , c3 , c4 ) ∈ (k )3 is
unique.
Proof. Since 1 + y2 + y3 + y4 = 0 and dimK p spanK p {1, y2 , y3 , y4 } = 3, any three of {1, y2 , y3 , y4 }
p
p
are K -linearly independent (otherwise their span has K -dimension ≤ 2 and contains the fourth
p
element, contradiction). In particular {y2 , y3 , y4 } is K -linearly independent.
8


Step 1: Non-vanishing of the 3 × 3 Wronskian for all p ≥ 3. Consider


y2 y3 y4
W := det  y2′ y3′ y4′  ∈ K.
y2′′ y3′′ y4′′
We claim W ̸= 0. Note first that w23 := y2 y3′ − y3 y2′ ̸= 0: otherwise (y3 /y2 )′ = 0, which in
p
p
characteristic p implies y3 /y2 ∈ K , contradicting K -independence of {y2 , y3 , y4 }. If W = 0,
the third column is a K-linear combination of the first two: there exist f2 , f3 ∈ K with
y4 = f2 y2 + f3 y3 ,

y4′ = f2 y2′ + f3 y3′ ,

y4′′ = f2 y2′′ + f3 y3′′ .

Differentiating the first equation and subtracting the second gives f2′ y2 + f3′ y3 = 0; differentiating
the second and subtracting the third gives f2′ y2′ + f3′ y3′ = 0. Since w23 =
̸ 0, this forces f2′ =
p
p
f3′ = 0, so f2 , f3 ∈ ker(d/dt) = K , giving a nontrivial K -linear dependence y4 = f2 y2 + f3 y3 ,
contradiction! Hence W ̸= 0. (Notice this argument does not even require dividing by 2; using
p
d/dt and d2 /dt2 directly is valid because p ≥ 3 ensures ker(d/dt) = K and no extra derivative
degeneracy occurs.)
Step 2: Homogenized Wronskian height bound. Define the polynomial Wronskian


M1 M2 M 3
WM := det  M1′ M2′ M3′  ∈ k[t].
M1′′ M2′′ M3′′
Using y2 = c2 M2 /M1 , y3 = c3 M3 /M1 , 1 + y2 + y3 + y4 = 0, and the multilinearity of the
Wronskian under Mi 7→ Mi /M1 (the M1′ , M1′′ terms are linear combinations of previous rows),
we have W = −c2 c3 M1−3 WM , so WM ̸= 0. Moreover, because M1 + c2 M2 + c3 M3 + c4 M4 = 0,
×
replacing any column of WM by M4 merely multiplies WM by a nonzero scalar in k ; hence up
×
to k , WM is the Wronskian of any three of {M1 , M2 , M3 , M4 }.
Fix any finite point a ∈ S \ {∞} and let er (a) := va (Mr ) ≥ 0 (r = 1, 2, 3, 4). Because
gcd(M1 , M2 , M3 , M4 ) = 1, at least one er (a) = 0; choosePthe three indices {i1 , i2 , i3 } ⊂ {1, 2, 3, 4}
omitting a zero valuation, so ei1 (a) + ei2 (a) + ei3 (a) = 4r=1 er (a). Multiplying row k ∈ {0, 1, 2}
(k)
of the Wronskian of (Mi1 , Mi2 , Mi3 ) by (t − a)k , every entry (t − a)k Mij has a-adic valuation
at least eij (a) (whether eij (a) = 0, 1, or ≥ 2). Therefore
4
4
X
 X
va (t − a)0+1+2 WM ≥
er (a) =⇒ va (WM ) ≥
er (a) − 3.
r=1

r=1

P
Summing over all s = |S| − 1 finite points a ∈ S \ {∞} and using a∈S\{∞} er (a) = deg Mr
yields
4
X
X
deg WM ≥
va (WM ) ≥
deg Mr − 3(|S| − 1).
r=1

a∈S\{∞}

Conversely, let H := max1≤r≤4 deg Mr , achieved without loss of generality at M4 , and expand
′
′′
′
WM on {M1 , M2 , M3 }. Each nonzero term ±Mσ(1) Mσ(2)
Mσ(3)
has deg Mσ(2)
≤ deg Mσ(2) − 1
′′
and deg Mσ(3) ≤ deg Mσ(3) − 2 (if deg Mσ(2) = 0 or deg Mσ(3) ≤ 1, that derivative vanishes
identically), so
deg WM ≤ deg M1 + deg M2 + deg M3 − 3.
Comparing the two bounds and cancelling deg M1 + deg M2 + deg M3 yields H + 3 ≤ 3(|S| − 1),
i.e., H ≤ 3(|S| − 2). (Formalized as rank3 wronskian height ceiling.)
Step 3: Uniqueness of (c2 , c3 , c4 ). If M1 + c′2 M2 + c′3 M3 + c′4 M4 = 0 is a second relation
with (c′2 , c′3 , c′4 ) ̸= (c2 , c3 , c4 ), subtracting and dividing by M1 yields a nontrivial k-linear (hence
p
p
K -linear) relation among {y2 , y3 , y4 }, contradicting K -linear independence!
9


Lemma 3.3 (Exact Non-Degenerate Scalar-Coset Energy Ceiling). Let A ⊂ OS∗ be any finite
subset partitioned into its distinct k × -cosets C1 , . . . , CL of sizes mi := |Ci | ≤ m(A). Then the
number of quadruples (a1 , a2 , a3 , a4 ) ∈ A4 lying in a single scalar coset Ci with a1 + a2 = a3 + a4
and no vanishing proper subsum (a1 + a2 ̸= 0, a1 ̸= a3 , a1 ̸= a4 ) is at most
L
X

2

mi (mi − 1) ≤ m(A) − 1

L
X

i=1


m2i ≤ m(A) − 1 |A|2 .

i=1

Proof. Fix a single coset Ci of size mi . Consider pairs (a1 , a2 ) ∈ Ci2 :
 If a1 = a2 (mi pairs), then a3 ∈ Ci \ {a1 } has at most mi − 1 choices, and a4 = 2a1 − a3 is
uniquely fixed; contribution ≤ mi (mi − 1).
 If a1 ̸= a2 (mi (mi −1) pairs), then a3 ∈ Ci \{a1 , a2 } (since a3 = a1 and a3 = a2 =⇒ a4 = a1
are degenerate) has at most mi − 2 choices, and a4 = a1 + a2 − a3 is uniquely fixed;
contribution ≤ mi (mi − 1)(mi − 2).

Summing gives mi (mi − 1) + mi (mi − 1)(mi − 2) = mi (mi − 1)2 (valid for all mi ≥ 1, including
m
it gives 0). Summing over i = 1, . . . , L and using mi − 1 ≤ m(A) − 1 and
Pi =2 1 where
P
mi ≤ ( mi )2 = |A|2 yields the claim. (Formalized by pure list induction in Lean 4.36.0 as
coset case1 energy bound.)

3.2

Complete Case Decomposition for Theorem 1.2

Proof of Theorem 1.2. Base-change to k. Embed K = k(t) ,→ K = k(t). Because k is alge×
×
braically closed in k(t), for any x, y ∈ A ⊂ K × we have y/x ∈ k ∩K = k × , so A∩xk = A∩xk ×
and mk (A) = mk (A), while E+ (A), |A|, and |A + A| are unchanged. Hence we work in K = k(t)
×
×
throughout; in particular k = (k )p , and every x ∈ OS∗ (k) has a unique exponent vector
p
e(x) ∈ Zs with x ∈ K ⇐⇒ e(x) ∈ pZs .
For every additive quadruple (a1 , a2 , a3 , a4 ) ∈ A4 with a1 + a2 = a3 + a4 , divide by a1 and
write x2 := a2 /a1 , x3 := −a3 /a1 , x4 := −a4 /a1 ∈ OS∗ (k), so that
1 + x2 + x3 + x4 = 0.

(4)

We partition all quadruples into five disjoint cases.
Case 0 (Degenerate / vanishing proper subsum): One of a1 + a2 = 0 (so a3 + a4 = 0),
a1 = a3 (so a2 = a4 ), or a1 = a4 (so a2 = a3 ) holds. Each condition determines at most |A|2
quadruples, contributing at most 3|A|2 .
×

Case 1 (All-constant ratios, x2 , x3 , x4 ∈ k ): All four elements a1 , a2 , a3 , a4 lie in a single
scalar coset of A, with no vanishing proper subsum. By Lemma 3.3, this contributes at most
(m(A) − 1)|A|2 .
×

Primitive Frobenius reduction for Cases 2–3. If not all of x2 , x3 , x4 lie in k , their
exponent vectors e(x2 ), e(x3 ), e(x4 ) ∈ Zs are not all 0. Hence there is a unique integer j ≥ 0
such that e(x2 ), e(x3 ), e(x4 ) ∈ pj Zs while (e(x2 )/pj , e(x3 )/pj , e(x4 )/pj ) ∈
/ (pZs )3 . Because k
j
is algebraically closed, each xi has a unique pj -th root yi ∈ OS∗ (k) (xi = yip ), and Frobenius
injectivity gives
1 + y2 + y3 + y4 = 0
(5)
with no vanishing proper subsum and r := dimK p spanK p {1, y2 , y3 , y4 } ∈ {2, 3} (note r ̸= 1 since
p
not all yi lie in K , and r ̸= 4 by (5)).
p

Case 2 (K -rank r = 3): By Lemma 3.2, clearing denominators of (1, y2 , y3 , y4 ) yields an
ordered quadruple of coprime monic S-polynomials (M1 , M2 , M3 , M4 ) of degree ≤ 3(|S|−2) whose
10


scalar triple (c2 , c3 , c4 ) is uniquely determined by (M1 , M2 , M3 , M4 ). Moreover M1 , M2 , M3 , M4
are pairwise distinct: if Mi = Mj (i ̸= j), the corresponding two elements of {1, y2 , y3 , y4 }
×
p
would be k -proportional, hence K -dependent, contradicting r = 3. Thus there are at most


P3(s−1) d+s−1
M4 (S) ≤ 24 B44(s) possible triples (y2 , y3 , y4 ), where B4 (s) = d=0
= 4s−3
is the
s−1
s
number of monic S-polynomials of degree ≤ 3(|S| − 2).
p
Fix one such triple (y2 , y3 , y4 ) and fix (a1 , a2 ) ∈ A2 . Because r = 3, y2 ∈
/ K , so in
particular e(y2 ) ̸= 0. Hence e(a2 /a1 ) = e(x2 ) = pj e(y2 ) uniquely determines j ≥ 0, which
j
j
uniquely determines x3 = y3p and x4 = y4p , hence (a3 , a4 ). Case 2 therefore contributes at most
M4 (S) |A|2 .
p

p

Case 3 (K -rank r = 2): Let d ∈ {2, 3, 4} be the number of distinct K -cosets occupied by
p
p
{1, y2 , y3 , y4 }. Note d = 2 is impossible: if {1, y2 , y3 , y4 } lay in only two cosets K and uK ,
p
K -linear independence of {1, u} would force the proper nonempty subsums in each coset to
vanish separately, contradicting Case 0. Thus d ∈ {3, 4}.
p

Subcase 3a (d = 4, four distinct K -cosets). The ordered triple of distinct nontrivial cosets
p
p
p
p
p
(y2 K , y3 K , y4 K ) forms a K -rank-2 quadruple with K , so there are at most 6 Q4 (S) choices
for these ordered cosets. Fix one such ordered coset quadruple (1, u2 , u3 , u4 ) with representatives
ui ∈ OS∗ (k), and write yi = gip ui with gi ∈ OS∗ (k). Since p > |S| − 2 and k is perfect,
Theorem 1.1(a) applied to the rank-2 triples {1, u2 , u3 } and {1, u2 , u4 } produces fixed S-units
α2 , α3 , β2 , β4 ∈ OS∗ (k) such that
1 + β2p u2 + β4p u4 = 0.

1 + α2p u2 + α3p u3 = 0,

p

p

Note that β2 ̸= α2 : otherwise α3p u3 = β4p u4 , contradicting u3 K =
̸ u4 K . Solving for u3 , u4 in
p
the K -basis {1, u2 }, substituting into 1 + g2p u2 + g3p u3 + g4p u4 = 0, equating coefficients of 1 and
u2 , and taking unique p-th roots yields

 

 
 
g3
g4
g3
g4
1+ −
+ −
= 0,
g2 =
α2 +
β2 .
(6)
α3
β4
α3
β4
Set w1 := −g3 /α3 ∈ OS∗ (k) and w2 := −g4 /β4 ∈ OS∗ (k), so 1 + w1 + w2 = 0.
×

×

 Sub-branch 3a(i) (w1 , w2 ∈ k constant): Write w1 = c ∈ k \ {−1}, w2 = −(1 + c), so
g3 = −cα3 , g4 = (1 + c)β4 , and by (6),

g2 (c) = β2 + c(β2 − α2 ).
j+1

j

Fix (a1 , a2 ) ∈ A2 . Then x2 = a2 /a1 = g2 (c)p up2 , so its exponent vector satisfies
p
e(x2 ) = pj e(u2 ) + pj+1 e(g2 (c)). Since u2 ∈
/ K , some coordinate i has p ∤ ei (u2 ), whence
j = vp (ei (x2 )) is uniquely determined by (a1 , a2 ) (independently of c!). Taking the unique
1/pj

pj -th root gives y2 = x2

, then g2 (c) = (y2 /u2 )1/p , and because β2 − α2 ̸= 0,
c=

g2 (c) − β2
β2 − α2

is uniquely determined! This fixes g3 , g4 , hence y3 , y4 , hence (a3 , a4 ). Contribution: at
most 6 Q4 (S) |A|2 (factor 1, completely independent of p!).
×

 Sub-branch 3a(ii) (w1 , w2 ∈
/ k non-constant): Factor out the maximal Frobenius power
k
p
pk
k ≥ 0 so (w1 , w2 ) = (W1 , W2p ) with 1 + W1 + W2 = 0 and W1 , W2 ∈ OS∗ (k) \ K (at most
p

k

N3 (S) choices). Fix (W1 , W2 ) and set U3 := α3p u3 ∈ OS∗ (k) \ K . Then g3 = −W1p α3 gives
y3 = g3p u3 = −W1p

k+1

U3 , so for fixed (a1 , a3 ) ∈ A2 ,
e(−a3 /a1 ) = e(x3 ) = pj e(U3 ) + pj+k+1 e(W1 ).

Since e(U3 ) ∈
/ pZs and e(W1 ) ̸= 0, Lemma 3.1 uniquely determines both j and k, hence
g3 , g4 , g2 , hence (a2 , a4 ). Contribution: at most 6 Q4 (S) N3 (S) |A|2 .
11


Total for Subcase 3a: at most 6 Q4 (S)(1 + N3 (S)) |A|2 .

Subcase 3b (d = 3, one colliding coset pair). There are 42 = 6 choices for which pair among
p
{1, y2 , y3 , y4 } shares a K -coset. Dividing (5) by one element of the colliding pair maps every
p
choice identically to the canonical configuration where {1, y2 } ⊂ K while {1, y3 , y4 } lie in
p
three distinct cosets of K -rank 2, leaving 2 T3 (S) ordered pairs of distinct nontrivial cosets
p
p
(u3 K , u4 K ) per colliding pair, for 6 × 2 T3 (S) = 12 T3 (S) ordered configurations total.
Fix one canonical configuration with y2 = g2p , y3 = g3p u3 , y4 = g4p u4 (gi ∈ OS∗ (k)). By
Theorem 1.1(a) (p > |S| − 2), there exist fixed α3 , α4 ∈ OS∗ (k) with 1 + U3 + U4 = 0, where
U3 := α3p u3 and U4 := α4p u4 . Comparing (1 + g2 )p + g3p u3 + g4p u4 = 0 with 1 + α3p u3 + α4p u4 = 0
p
(using 1 + g2 ̸= 0 from Case 0 and K -independence of {u3 , u4 }) forces


g3
g4
g3
=
= 1 + g2 ,
i.e., 1 + g2 + −
= 0.
α3
α4
α3
×

 Sub-branch 3b(i) (g2 = c ∈ k \ {−1} constant): Then y3 = (1 + c)p U3 , so for fixed
(a1 , a3 ) ∈ A2 , e(−a3 /a1 ) = e(x3 ) = pj e(U3 ) uniquely determines j (as e(U3 ) ∈
/ pZs ), whence
j
1/p
y3 = x3
uniquely determines (1 + c)p = y3 /U3 , hence c, hence (a2 , a4 ). Contribution: at
most 12 T3 (S) |A|2 (again factor 1, completely independent of p!).
×

k

k

/ k non-constant): Write (g2 , −g3 /α3 ) = (W1p , W2p ) with 1 + W1 +
 Sub-branch 3b(ii) (g2 ∈
k+1

W2 = 0 primitive (at most N3 (S) choices). Then y3 = −W2p U3 , so e(−a3 /a1 ) = pj e(U3 )+
pj+k+1 e(W2 ), and Lemma 3.1 uniquely determines (j, k), hence (a2 , a4 ). Contribution: at
most 12 T3 (S) N3 (S) |A|2 .
Total for Subcase 3b: at most 12 T3 (S)(1 + N3 (S)) |A|2 .
Assembly and sharpness. Summing Cases 0, 1, 2, 3a, and 3b yields

E+ (A) ≤ m(A) − 1 + K(|S|) |A|2 ,
and Cauchy–Schwarz |A|4 ≤ E+ (A)|A+A| yields |A+A| ≥ |A|2 /(m(A)−1+K(|S|)) (formalized
in Lean 4.36.0 as cauchy schwarz sumset lb).
Finally, for A = F×
q (q ≥ 3), m(A) = q − 1, 0 ∈ Fq has q − 1 representations a + (−a) = 0 in
2
A , and each of the q − 1 nonzero elements s ∈ F×
q has q − 2 representations a + (s − a) = s
with a ∈ Fq \ {0, s}. Hence

2
2
2
2
E+ (F×
q ) = (q − 1) + (q − 1)(q − 2) = (q − 1)(q − 3q + 3) = m(A) − 1 m(A) + m(A),
× 2
giving E+ (F×
q )/|Fq | = (m(A) − 1) + 1/m(A) (Lean 4.36.0 fq star exact energy identity
and fq star ratio mA identity; verified brute-force across 12 prime powers q ≤ 25 in Certificate C08).

4

Proof of Theorem 1.3: Exact All-Prime Constants at |S| = 3
and |S| = 4

4.1

Exact |S| = 3 Z[t]-Classification: K3 = 423 (p ≥ 5) and K3 = 399 (p = 3)

(3)

Proof of Theorem 1.3(a). For S = {0, 1, ∞} (s = 2, p ≥ 3 > 1 = |S| − 2), B3 (2) = 3 gives
only the three monic monomials {1, t, t − 1} of degree ≤ 1, supporting the unique relation
1 + (t − 1) − t = 0. Hence N3 (S) = 6, T3 (S) = 3, and Q4 (S) = 0 (no fourth nontrivial coset
p
exists in K -span {1, t}). Thus the entire Case-3 budget is

12 T3 (S) 1 + N3 (S) = 36 × (1 + 6) = 252.
12


Table 1: Universal p-independent combinatorial bounds B3 (s), N3 (S), B4 (s), M4 (S), and
decimal digit length of K(|S|) from Theorem 1.2 for |S| = 3, . . . , 8 (Certificate C05), alongside
our sharpened exact ceilings at |S| = 3, 4 (Theorem 1.3).
|S|

s

min p

B3 (s)

B4 (s)

N3 (S) ceil.

M4 (S) ceil.

Universal K(|S|) / exact ceiling

3
4
5
6
7
8

2
3
4
5
6
7

3
3
5
5
7
7

3
10
35
126
462
1,716

10
84
715
6,188
54,264
480,700

6
720
39,270
1.95 × 106
9.80 × 107
5.04 × 109

5,040
4.63 × 107
2.59 × 1011
1.46 × 1015
8.67 × 1018
5.34 × 1022

K3 = 423 (399 at p = 3)
K4 ≤ 724,059 (698,979 gen.)
14 digits (univ.)
19 digits (univ.)
24 digits (univ.)
29 digits (univ.)


For Case 2, Lemma 3.2 bounds deg Mi ≤ 3(|S| − 2) = 3. There are B4 (2) = 52 = 10 monic Spolynomials ta (t − 1)b (a + b ≤ 3). For a quadruple {M1 , M2 , M3 , M4 } to support an irreducible
k-linear relation with no common factor and no isolated leading term (a balanced coprime
quadruple), it must contain at least two terms with a = 0, at least two with b = 0, and at least
two achieving
max(a + b). Exhaustive combinatorial enumeration (Certificate C02) shows that

10
out of 4 = 210 quadruples, exactly 25 are balanced and coprime.
Viewing each quadruple as a 4 × 4 integer coefficient matrix in the monomial basis {1, t, t2 , t3 }
and computing all 25 exact Bareiss integer determinants over Z:
 Exactly 7 quadruples have detZ = 0, yielding the 7 universal Z[t]-identities (all formalized
in Lean 4.36.0 as s3 zrel 1–s3 zrel 7):

1 + 2(t − 1) + (t − 1)2 − t2 = 0,

1 + (t − 1) + t(t − 1) − t2 = 0,

1 − (t − 1)2 − t + t(t − 1) = 0,

1 − (t − 1)2 − 2t + t2 = 0,

1 − (t − 1)2 + 2t(t − 1) − t2 = 0,

1 + (t − 1)3 + 3t(t − 1) − t3 = 0,

(t − 1) + (t − 1)2 + t − t2 = 0.
 All 18 remaining balanced coprime quadruples have nonzero integer determinants whose
prime factors lie exclusively in {2, 3} (i.e., every nonzero determinant is 3-smooth, ±2a 3b ).

Therefore, for every prime p ≥ 5, none of the 18 nonzero determinants vanishes modulo p, so
p
there are exactly 7 unordered (24 × 7 = 168 ordered) K -rank-3 orbits! At p = 3, the degree-3
identity 1 + (t − 1)3 + 3t(t − 1) − t3 = 0 collapses to 1 + (t − 1)3 − t3 = 0 (losing one term),
while explicit F3 (t3 )-rank inspection of all 9 quadruples with 3 | detZ (Certificate C02) confirms
3
3
3
that zero extra K -rank-3 orbits appear (each collapses to K -rank ≤ 2 since t3 ∈ K ). Thus
M4 (S) = 168 for p ≥ 5 and M4 (S) = 144 for p = 3, giving
K3 = 3 + 168 + 252 = 423

(3)

(p ≥ 5),

K3 = 3 + 144 + 252 = 399

(p = 3).

Finally, (p − 1) + 423 < 4,608 p6 holds for every p ≥ 3 (Lean 4.36.0 K3 beats 4608 p6).

4.2

Exact p-Independent |S| = 4 Constants: K4 ≤ 724,059

Proof of Theorem 1.3(b). Let k be any field of characteristic p ≥ 3 and λ ∈ k \ {0, 1}, and work
over K = k(t) with Sλ = {0, 1, λ, ∞} (s = 3, p ≥ 3 > 2 = |S| − 2). By Theorem 1.1(a), every
primitive 3-term solution clears denominators to a coprime balanced triple among the B3 (3) = 10
monic Sλ -polynomials of degree ≤ 2:
1, t, t − 1, t − λ, t2 , (t − 1)2 , (t − λ)2 , t(t − 1), t(t − λ), (t − 1)(t − λ).
We classify all balanced coprime triples supporting a nontrivial k-linear relation c1 M1 + c2 M2 +
×
c3 M3 = 0 (ci ∈ k ) algebraically over k:
13


 Degree 1: The 43 = 4 triples among {1, t, t − 1, t − λ} always support a unique linear
p
relation, contributing 4 unordered equations and the 4 linear-frame K -rank-2 quads
(translates of {0, e1 , e2 , e3 }).
 Degree 2 (three degree-2 terms excluded): No coprime triple of three distinct monic degree-2
Sλ -polynomials supports a nontrivial k-linear relation when p ≥ 3 and λ ∈
/ {0, 1}. Indeed, if
the triple contains at least one product (t − u)(t − v), then by setwise coprimality some root
r ∈ {0, 1, λ} divides exactly two of the three terms, so evaluating c1 M1 + c2 M2 + c3 M3 = 0
at t = r forces the third coefficient to vanish, contradicting ci =
̸ 0. The remaining triple
2
2
2
of three squares {t , (t − 1) , (t − λ) } has 3 × 3 determinant −2λ(λ − 1) ̸= 0 in {1, t, t2 }
since p ≥ 3 and λ ∈
/ {0, 1}.
 Degree 2 (two degree-2 terms and one degree-≤ 1 term): Two products (t − a)(t − b) and
(t − a)(t − c) cannot be coprime with a third term without sharing
 a or violating evaluation
a+b
2
2
at a, leaving two forms: (i) (t−a) −(t−b) = (2b−2a) t− 2 for distinct a, b ∈ {0, 1, λ},
which is an Sλ -unit iff the midpoint (a + b)/2 equals the third finite point c ∈ {0, 1, λ},
i.e., a + b = 2c; and (ii) (t − a)2 − (t − b)(t − c) = (b + c − 2a)t + (a2 − bc), which is a
nonzero constant iff b + c = 2a (for a, b, c a permutation of {0, 1, λ}). Both conditions hold
iff λ ∈ {−1, 2, 1/2} (equivalently j(λ) = 1728).

This yields the exact all-field trichotomy:
 Non-harmonic (λ ∈
/ {−1, 2, 1/2}, any char p ≥ 3, including λ ∈ k \ F3 in char 3): Only
the 4 degree-1 equations exist, giving N3 = 24, T3 = 12, Q4 = 4, and Case-3 budget
6(4)(25) + 12(12)(25) = 4,200.
 Harmonic in char p ≥ 5 (λ ∈ {−1, 2, 1/2}): Exactly one ordering satisfies b + c = 2a,
giving 4 + 2 = 6 unordered equations, N3 = 36, and T3 = 18. For Q4 : by PGL2 -symmetry
take λ = 2; normalizing (t − 1)2 − t(t − 2) = 1 and (t − 2)2 − t2 = −4(t − 1) by each of
their 3 terms yields the 6 new unordered coset-graph edges


(0, 2, 0), (1, 0, 1) , (0, −2, 0), (1, −2, 1) , (−1, 0, −1), (−1, 2, −1) ,


(−2, 0, 2), (−2, 1, 0) , (2, 0, −2), (0, 1, −2) , (2, −1, 0), (0, −1, 2)
(mod p).

For every p ≥ 5, all 12 endpoints are pairwise distinct modulo p and completely disjoint from
the 12 linear-frame cosets (whose nonzero differences in {0, e1 , e2 , e3 } have entries in {0, ±1}
with at most one +1 and one −1, excluding both ±2 (mod p) and (1, 0, 1), (−1, 0, −1)).
Thus these 6 edges form 6 isolated degree-1 components disconnected from the linear frame,
creating zero new triangles and leaving Q4 = 4 and Case-3 budget 6(4)(37) + 12(18)(37) =
8,880.
 Harmonic in char p = 3 (λ = 2 = −1 = 1/2 ∈ F3 ): All three cyclic orderings of {0, 1, 2}
satisfy b + c ≡ 2a (mod 3), giving 4 + 3 + 3 = 10 unordered equations, N3 = 60, T3 = 30,
and because 2 ≡ −1 (mod 3) collapses the quadratic cosets onto P1 (F3 ), exactly Q4 = 20
rank-2 quads, giving Case-3 budget 6(20)(61) + 12(30)(61) = 29,280.

Certificate C03 independently verifies N3 , T3 , Q4 across all 29 pairs (p, λ) for p ∈ {3, 5, 7, 11, 13}
together with the non-harmonic char-3 check λ = ω ∈ F9 \ F3 (N3 = 24, T3 = 12, Q4 = 4).
For Case 2, Lemma 3.2 bounds deg Mi ≤ 3(|S| − 2) = 6, giving B4 (3) = 93 = 84 monic
Sλ -polynomials ta (t − 1)b (t − λ)c (a + b + c ≤ 6). Requiring each of the four places 0, 1, λ, ∞ to
attain its minimal valuation on at least two of the four terms (a purely combinatorial
condition on

84
the exponent lattice, completely independent of p and λ!) filters the 4 = 1,929,501 unordered

14


quadruples down to exactly 28,949 balanced coprime quadruples (Certificate C03), yielding
M4 (Sλ ) ≤ 24 × 28,949 = 694,776 and
K4non-harm = 698,979,

K4harm = 703,659,

(3,harm)

K4

= 724,059.

For every prime p ≥ 3, (p − 1) + 724,059 < 3 + 24,240(p − 1) + 592,705(p − 1)2 (Lean 4.36.0
p
K4 beats cycle7 all p). Exact empirical K -rank-3 enumeration via 3 × 3 minors over Fp [tp ]
5
(Certificate C04) yields at p = 5, λ = 2: 363 unordered (8,712 ordered) true K -rank-3 orbits
5
(out of 539 F5 -rank-3 quadruples, 176 drop to K -rank 2 because deg ≤ 6 ≥ p = 5), and at p = 7
7
(where deg ≤ 6 < 7 forces K -rank = F7 -rank): 254 unordered (6,096 ordered) at λ = 2 and 290
unordered (6,960 ordered) at λ = 3.

5

Proof of Theorem 1.4: Exact |S| = 5 Moduli Loci and M0,5
Stratification

5.1

Universal Z[t] Cubic and Quadratic Loci on M0,5

At |S| = 5 (Sλ,µ = {0, 1, λ, µ, ∞}, sharp threshold p ≥ 5), Theorem
1.1(a) bounds primitive

3-term solutions by height H ≤ |S| − 2 = 3 among B3 (4) = 74 = 35 monic Sλ,µ -polynomials (of

which only 205 out of 35
3 = 6,545 unordered triples are balanced and coprime, Certificate C05).
Proof of Theorem 1.4(a).
1. Unique universal Z[t] cubic locus: Expand (t − 1)2 (t − µ) −
2
t(t − λ) = (2λ − 2 − µ)t2 + (1 + 2µ − λ2 )t − µ. Vanishing of the t2 and t1 coefficients
gives µ = 2λ − 2 and 1 + 2(2λ − 2) − λ2 = −(λ − 1)(λ − 3) = 0. Since λ ̸= 1, the unique
solution over Z (and over every field of characteristic p ≥ 5) is (λ, µ) = (3, 4), yielding the
exact universal identity
(t − 1)2 (t − 4) − t(t − 3)2 = −4
(Lean 4.36.0 m05 cubic identity Z and m05 cubic uniqueness Z).
2. Midpoint deg Q = 1 involution locus: Whenever µ = 1 + λ, direct expansion yields
t(t − (1 + λ)) − (t − 1)(t − λ) = −λ
(Lean 4.36.0 m05 midpoint involution Z). Here Pu and Pv share the linear factor Q(t) =
2t − (1 + λ) (vanishing at the midpoint (1 + λ)/2 of the involution t 7→ 1 + λ − t swapping
{0, 1 + λ} and {1, λ}), explaining why height drops from |S| − 2 = 3 to 2.
3. Geometric-mean quadratic locus: For any four distinct finite points a, b, c, d ∈ S \ {∞}
satisfying (a − b)2 = (a − c)(a − d), we have b2 − cd = 2ab − ac − ad, whence
(t − b)2 − (t − c)(t − d) = (c + d − 2b)t + (b2 − cd) = (c + d − 2b)(t − a)
(Lean 4.36.0 m05 geometric mean locus Z; verified across all finite-field quadruples for
p ∈ {7, 11, 13, 17, 19} in Certificate C06).

5.2

Exhaustive M0,5 (Fp ) Stratification and Universal 20-Quad Rigidity

Certificate C07 exhaustively computes the complete 3-term height-≤ 3 equation set, exact degree
p
p
breakdown, K -rank-2 triple count T3 , and K -rank-2 quadruple count Q4 across all p−2
2
unordered pairs 2 ≤ λ < µ ≤ p − 1 for every prime p ∈ {5, 7, 11, 13, 17, 19} (3 + 10 + 36 +
55 + 105 + 136 = 345 configurations total). Table 2 and Figure 2 summarize the complete
stratification.
Two striking arithmetic-geometric phenomena emerge from Table 2:
15


Table 2: Exhaustive M0,5 (Fp ) stratification across all 345 five-point configurations {0, 1, λ, µ, ∞}
(2 ≤ λ < µ ≤ p − 1) for p ∈ {5, 7, 11, 13, 17, 19} (Certificate C07). Every single configuration has
T3 = 3 × (eqs) and universal Q4 = 20.
Prime p

Pairs

Stratum count

Example (λ, µ)

Unord. eqs

Degree (d1 , d2 , d3 )

Q4

5

3

3

(2, 3)

35

(10, 15, 10)

20

7

10

10

(2, 3)

23

(10, 9, 4)

20

11

36

30
6

(2, 3)
(3, 4)

15
20

(10, 5, 0)
(10, 5, 5)

20
20

13

55

15
30
10

(2, 6)
(2, 3)
(3, 4)

13
15
17

(10, 3, 0)
(10, 5, 0)
(10, 3, 4)

20
20
20

17

105

30
15
30
30

(3, 7)
(2, 5)
(2, 6)
(2, 3)

11
13
14
15

(10, 1, 0)
(10, 3, 0)
(10, 3, 1)
(10, 5, 0)

20
20
20
20

19

136

30
60
10
36

(3, 4)
(2, 5)
(3, 8)
(2, 3)

12
12
14
15

(10, 1, 1)
(10, 2, 0)
(10, 3, 1)
(10, 5, 0)

20
20
20
20

1. Universal 20-quad rigidity. Regardless of how many quadratic and cubic 3-term
equations appear—from 11 equations on the generic stratum of F17 up to 35 equations
p
over F5 (where p = 5 still satisfies p >
|S| − 2 = 3)—the number of K -rank-2 quadruples

is identically Q4 (Sλ,µ ) = 20 = 5 × 43 across all 345 configurations: the five translates of
the linear frame {0, e1 , e2 , e3 , e4 }, with zero nonlinear triangles in the coset graph!
2. The D5 -symmetric golden-ratio pentagon in F11 . Among the certified primes
p ∈ {11, 13, 17, 19}, the maximum 3-term equation count is 20 (60 rank-2 triples, degree
breakdown 10 + 5 + 5), achieved on the 6-element S5 -orbit of {0, 1, 3, 4, ∞} ⊂ P1 (F11 ),
whose cross-ratios satisfy φ2 − φ − 1 ≡ 0 (mod 11) (φ = 4, since 42 − 4 − 1 = 11 ≡ 0),
endowing the configuration with full dihedral symmetry D5 of order 10 that generates 5
quadratic and 5 cubic S-unit orbits! (By contrast, small-field coincidences yield uniform
counts 35 over F5 and 23 over F7 , while over F13 the locus (λ, µ) = (3, 4) produces the
equianharmonic cubic stratum (10, 3, 4) with 17 equations.)

6

Empirical F5 (t) Benchmarks and Sharp (|S|, p) Phase Diagram

To quantify the gap between our unconditional worst-case ceilings and true finite-box behavior,
Certificate C09 computes exact
energies E+ (A)/|A|2 in F5 (t) for both monic
Qs rational eadditive
exponent boxes Amon (L) = { i=1 (t − ai ) i : |ei | ≤ L} (m(A) = 1) and their full scalar-saturated
lifts F×
5 · Amon (L) (m(A) = 4) across |S| = 3, 4, 5. Table 3 and Figure 3 display the exact rational
ratios and the sharp (|S|, p) phase diagram separated by p = |S| − 2.

7

Cryptographic Verification Ledger and Lean 4.36.0 Formalization

Every computational assertion in Theorems 1.1–1.4 is independently verified by three orthogonal
layers:
16


Figure 2: (a) Exhaustive M0,5 (Fp ) stratification across all 345 five-point configurations for
p ∈ {5, 7, 11, 13, 17, 19} (marker area proportional to stratum multiplicity; every configuration
has exact Q4 = 20). (b) Degree-1, degree-2, and degree-3 equation breakdown across the six
representative moduli strata.
Table 3: Exact rational normalized additive energies E+ (A)/|A|2 in F5 (t) for monic (m(A) = 1)
vs. scalar-saturated (m(A) = 4) S-unit boxes across |S| = 3, 4, 5 (Certificate C09).
Configuration (p = 5)

Box L

Mode

m(A)

|A|

Exact E+ (A)/|A|2

Decimal

|S| = 3, {0, 1, ∞}
|S| = 3, {0, 1, ∞}
|S| = 3, {0, 1, ∞}
|S| = 3, {0, 1, ∞}
|S| = 4, {0, 1, 2, ∞}
|S| = 4, {0, 1, 2, ∞}
|S| = 5, {0, 1, 2, 3, ∞}
|S| = 5, {0, 1, 2, 3, ∞}

2
2
3
3
1
1
1
1

Monic
F×
5 ·A
Monic
F×
5 ·A
Monic
F×
5 ·A
Monic
F×
5 ·A

1
4
1
4
1
4
1
4

25
100
49
196
27
108
81
324

1,321/625
10,789/2,500
5,153/2,401
38,029/9,604
1,831/729
2,711/324
21,641/6,561
134,759/8,748

2.114
4.316
2.146
3.960
2.512
8.367
3.298
15.405

1. Zero-float exact-Q/Z certificate suite (verify cycle8 exact.py): Ten deterministic JSON certificates (C01–C10, Table 4) audited by Python’s ast module to contain
zero floating-point literals and zero ast.Div nodes (ast pure = True), anchored by the
manifest SHA-256 digest
d7b0927c7dff777d29686b8f0b7b2780686654962b67aa4c93b2bf03c9e109a3.

2. Constructive Init-only Lean 4.36.0 formalization (AllSUnitExpansion.lean): 39
top-level declarations (28 public #print axioms-audited theorems, 8 private lemmas, and
3 list-helper definitions), compiled via lean -DwarningAsError=true with no Mathlib
imports, zero sorryAx, zero Classical.choice, and zero ofReduceBool. It formalizes the
divisibility window, Z2 p-adic valuation rigidity, list-induction coset ceiling, universal Z[t]
identities, exact constant comparisons, and the final arithmetic inequalities for the height
ceilings; the polynomial and Wronskian ring arguments are proved in full in Sections 2–5
and backed by the exact-Q/Z certificates.
3. Adversarial pytest suite (test cycle8 adversarial.py): Independently re-verifies
all 10 certificates, AST purity, Lean axiom hygiene, the universal sharpness witness at
p ∈ {2, 3, 5, 7, 11}, the 3-smooth determinant classification, the F9 non-harmonic char-3
p
stratum, true K -rank-3 counts, and all exact constant inequalities (62 passing tests).

17


Figure 3: (a) Exact F5 (t) normalized additive energies E+ (A)/|A|2 comparing monic S-unit
boxes (m(A) = 1) against scalar-saturated lifts (m(A) = 4) for |S| ∈ {3, 4, 5} (Certificate C09).
(b) Sharp (|S|, p) phase diagram: green circles mark the unconditional domain p > max(2, |S| − 2)
of Theorem 1.2; red crosses mark the universal boundary failure u + v = (t − α1/p )p at p = |S| − 2
(Theorem 1.1(c)).
Table 4: Cryptographic certificate ledger (C01–C10, ast pure = True, 0 float literals, 0 ast.Div
nodes).

8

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

Sharp p = |S| − 2 witnesses (p = 2, 3, 5, 7, 11) & F4 exhaustive (9/21)
Exact |S| = 3 Z[t] classification (25 quads, 18 3-smooth, 7 rels, K3 = 423)
Exact |S| = 4 N3 , T3 , Q4 (29 Fp pairs + F9 ) & comb. ceiling (K4 ≤ 724,059)
Exact empirical |S| = 4 true K p -rank-3 counts at p = 5, 7 (363, 254, 290)
Universal p-independent K(|S|) table (|S| = 3..8) & |S| = 5 balanced triples
Universal Z[t] M0,5 loci (cubic (3, 4), midpoint involution, geom.-mean)
Exhaustive M0,5 (Fp ) stratification (345 configs, p = 5..19, all Q4 = 20)
Sharp (m(A) − 1) + 1/m(A) law on F×
q across 12 prime powers (q ≤ 25)
Exact F5 (t) S-unit energy benchmarks (|S| = 3, 4, 5, m = 1 vs. m = 4)
Universal p-adic valuation rigidity (r = 2..5) & AST zero-float self-audit

6a7acb2b3a2a4b55
0e82145d65ab8710
16e2cd36bd4b112c
d9be09fd1157013f
3e2712cb9a757725
3537c12398af2207
492c40047a43984f
8e671a02be6a4904
7771067126a3d1d7
3d76531901b8f7ae

Open Problems
1. The small-characteristic regime p ≤ |S| − 2. Theorem 1.1(c) proves that the S-unit
coefficient property breaks down universally at p = |S| − 2 via (tp − t) + (t − α) = (t − α1/p )p ,
where the external root β = α1/p generates a non-S-unit p-th power factor in f . Does
quadratic sumset expansion E+ (A) ≤ (m(A)−1+K ′ (|S|, p))|A|2 still hold for all p ≤ |S|−2
(including p = 2) by replacing S with its p-th-power logarithmic-derivative closure, or can
Derksen–Masser automata produce super-quadratic energy E+ (A) ≫ |A|2+δ at p ≤ |S| − 2?
2. Algebraic proof of universal 20-quad rigidity on M0,5 . Certificate C07 establishes
Q4 (Sλ,µ ) = 20 across all 345 configurations over F5 , . . . , F19 . Prove unconditionally that
for every field k of characteristic p ≥ 5 and every 5-point configuration S ⊂ P1 (k), every
p
K -rank-2 quadruple of S-unit cosets is a translate of a 4-subset ofthe linear frame, so
Q4 (S) = 20 universally (and determine whether Q4 (S) = |S| |S|−1
for all |S| ≥ 5 and
3
p > |S| − 2).
3. Sharp exponential growth rate of K(|S|). Our universal bound grows roughly as
B4 (s)4 ∼ 2O(|S|) (and T3 (S)2 N3 (S) ∼ 2O(|S|) ). By analogy with the Evertse–Schlickewei–
Schmidt bound exp(O(|S|)) in characteristic 0, what is the sharp asymptotic base c in
18


K(|S|) = c|S|+o(|S|) for monic S-unit sets in characteristic p > |S| − 2?
4. Higher-genus curves C/k. Extend Theorems 1.1 and 1.2 from P1 to smooth projective
curves C/k of genus g ≥ 1, where the logarithmic-derivative polynomial Pu is replaced
by a global section of Ω1C (S) of degree 2g − 2 + |S|, predicting a sharp genus-dependent
threshold p > 2g − 2 + |S|.

References
[1] E. Bombieri, Counting points on curves over finite fields (d’après S. A. Stepanov), Séminaire
Bourbaki, Vol. 1972/73, Exp. No. 430, Lecture Notes in Math. 383, Springer, 1974, pp.
234–241.
[2] W. D. Brownawell and D. W. Masser, Vanishing sums in function fields, Math. Proc.
Cambridge Philos. Soc. 100 (1986), 427–434.
[3] M.-C. Chang, Factorization in generalized arithmetic progressions and applications to the
Erdős–Szemerédi sum-product problems, Geom. Funct. Anal. 13 (2003), 720–736.
[4] M.-C. Chang, Sum and product of different sets, Contrib. Discrete Math. 1 (2006), 47–56.
[5] H. Derksen and D. Masser, Linear equations over multiplicative groups, recurrences, and
mixing I, Proc. Lond. Math. Soc. (3) 104 (2012), 1045–1083.
[6] L. Eriksson, Unconditional positive-characteristic quadratic S-unit sumset expansion at
|S| = 4 via harmonic moduli stratification and p-adic valuation rigidity, AIRR.SCIENCE
record ARR-2026-177ZK6PJKZ95XS1T (2026).
[7] J.-H. Evertse, H. P. Schlickewei, and W. M. Schmidt, Linear equations in variables which
lie in a multiplicative group, Ann. of Math. (2) 155 (2002), 807–836.
[8] R. C. Mason, Diophantine Equations over Function Fields, London Math. Soc. Lecture
Note Ser. 96, Cambridge Univ. Press, 1984.
[9] S. A. Stepanov, The number of points of a hyperelliptic curve over a finite prime field, Izv.
Akad. Nauk SSSR Ser. Mat. 33 (1969), 1171–1181.
[10] J. F. Voloch, The equation ax + by = 1 in characteristic p, J. Number Theory 73 (1998),
195–200.
[11] U. Zannier, Some remarks on the S-unit equation in function fields, Acta Arith. 64 (1993),
87–98.

19

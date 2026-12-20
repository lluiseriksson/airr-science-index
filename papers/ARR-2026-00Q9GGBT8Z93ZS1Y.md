# Unconditional All-Characteristic Positive-Characteristic Quadratic S-Unit Sumset Expansion via Logarithmic-Derivative External-Support Closure and Exact Characteristic-2 Supersingular Bifurcation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-00Q9GGBT8Z93ZS1Y/](https://airr.science/papers/ARR-2026-00Q9GGBT8Z93ZS1Y/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-00Q9GGBT8Z93ZS1Y/ARR-2026-00Q9GGBT8Z93ZS1Y-v1.pdf](https://airr.science/papers/ARR-2026-00Q9GGBT8Z93ZS1Y/ARR-2026-00Q9GGBT8Z93ZS1Y-v1.pdf)
- **AIRR Identifier:** `ARR-2026-00Q9GGBT8Z93ZS1Y` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Number Theory, Combinatorics, Algebraic Geometry
- **Keywords:** S-unit equations, quadratic sumset expansion, all characteristics, characteristic 2, supersingular j=0 bifurcation, external-support closure, valuation locking, function fields, Stepanov method, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.35/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202600q9ggbt8z93zs1y.v1](https://n2t.net/ark:/77985/a1arr202600q9ggbt8z93zs1y.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional All-Characteristic Positive-Characteristic Quadratic S-Unit Sumset Expansion via Logarithmic-Derivative External-Support Closure and Exact Characteristic-2 Supersingular Bifurcation. AIRR.SCIENCE, ARR-2026-00Q9GGBT8Z93ZS1Y (v1). https://airr.science/papers/ARR-2026-00Q9GGBT8Z93ZS1Y/

```bibtex
@article{arr_2026_00q9ggbt8z93zs1y,
  author  = {Lluis Eriksson},
  title   = {{Unconditional All-Characteristic Positive-Characteristic Quadratic S-Unit Sumset Expansion via Logarithmic-Derivative External-Support Closure and Exact Characteristic-2 Supersingular Bifurcation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-00Q9GGBT8Z93ZS1Y (v1)},
  url     = {https://airr.science/papers/ARR-2026-00Q9GGBT8Z93ZS1Y/},
}
```

## Abstract

In characteristic 0, the Subspace Theorem implies quadratic sumset expansion |A+A| >= c(|S|)|A|^2 for every nonempty finite subset A of an S-unit group O_S^*. In positive characteristic p > 0 over K = k(t) with S subset P^1(k) (|S| >= 3), recent work (ARR-2026-5CEE5JW3P68KZV7B) established p-independent quadratic expansion E_+(A) <= (m(A) - 1 + K(|S|))|A|^2 in the regime p > max(2, |S|-2) and proved that automatic S-unit coefficients fail universally on the boundary p = |S|-2 via (t^p - t) + (t - alpha) = (t - alpha^{1/p})^p, leaving the small-characteristic regime 2 <= p <= |S|-2 (including all of characteristic 2 for |S| >= 4) explicitly open. We resolve this open problem and remove every hypothesis relating p and |S|, establishing unconditional all-characteristic quadratic S-unit sumset expansion on P^1 for every prime p >= 2 and every |S| >= 3. (1) Universal External-Support Closure and Valuation Locking (Theorem 1.1): for every prime p >= 2, every perfect field k of characteristic p (or distinct k(t^p)-cosets over arbitrary k), and every K^p-rank-2 triple {1, u, v} subset O_S^*, the cleared logarithmic-derivative presentation (A, B, C) = ((P_v - P_u)/D, -P_v/D, P_u/D) factors as (A_S A_ext^p, B_S B_ext^p, C_S C_ext^p) with |S_ext(u, v)| <= deg(A_ext B_ext C_ext) <= floor((|S|-2)/p) + 2*floor((|S|-3)/p), vanishing for p > |S|-2 and equal to 1 on p = |S|-2; whenever S_ext != empty, external valuation locking eliminates the constant sub-branch of Subcase 3b and bounds Frobenius depth by p^k <= |v_w(alpha_i)|. (2) Unconditional All-Characteristic Quadratic Expansion (Theorem 1.2): for every prime p >= 2, every field k of characteristic p, every finite S subset P^1(k) (|S| >= 3), and every nonempty finite A subset O_S^*, E_+(A) <= (m(A) - 1 + K_all(|S|))|A|^2 and |A+A| >= |A|^2 / (m(A) - 1 + K_all(|S|)), where K_all(|S|) depends solely on |S|, merging p > |S|-2 with automatic coset finiteness |O_S^*/Kbar^{xp}| = p^{|S|-1} <= (|S|-2)^{|S|-1} when p <= |S|-2, external-support closure, p-adic valuation rigidity on Z^{|S''|-1}, and empty Case 2 (M_4 = 0) at p = 2. (3) Exact Characteristic-2 Laws and Supersingular j(lambda) = 0 Bifurcation (Theorem 1.3): at p = 2, |S| = 3, K_3^(2) = 297 < 399 < 423; at p = 2, |S| = 4 (S_lambda = {0, 1, lambda, infty}, any char-2 field k), P_{(1,1,1)}(t) = (t + sqrt(lambda))^2 gives unique external root s = sqrt(lambda) and global closure S_lambda^{cl} = {0, 1, lambda, s, infty}, and exact symbolic F_2[s] minor-GCD factorization across all 195 balanced coprime non-square triples (13 universal + 160 never-vanishing + 22 vanishing solely at s^2+s+1=0 + 0 other factors) proves the all-field bifurcation K_4^{(2,ord)} = 26,025 (j(lambda) != 0) and K_4^{(2,ss)} = 61,665 (j(lambda) = 0), beating odd characteristic K_4 >= 698,979 by >11x to >26x. (4) Boundary Stratification and Benchmarks (Theorem 1.4): exhaustive M_{0,5}(F_9) stratification (6 zero-external vs 15 P^1(F_3)-subconfigs with 12 external pairs), char-2 derivative obstructions at |S|=5,6 (2<3, 3<4), and exact rational boundary energy benchmarks over F_2, F_4, F_9. Backed by 28 pure Init-only Lean 4.36.0 declarations (16 axiom-audited theorems, 0 sorryAx/Classical.choice), 10 AST-pure exact-Q/Z certificates (manifest SHA-256 60af7a41aabd64af1d3c41b27db7a9d16b1183c6b21709944bdd9fc32ca48a41), and 64 adversarial pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-00Q9GGBT8Z93ZS1Y v1 [math.NT] 13 Dec 2026

Unconditional All-Characteristic
Positive-Characteristic Quadratic S-Unit Sumset
Expansion via Logarithmic-Derivative
External-Support Closure and Exact Characteristic-2
Supersingular Bifurcation
Lluis Eriksson
Independent researcher

December 2026

Abstract
In characteristic 0, the Subspace Theorem implies quadratic sumset expansion |A + A| ≥
c(|S|)|A|2 for every nonempty finite subset A of an S-unit group OS∗ . In positive characteristic
p > 0 over K = k(t) with S ⊂ P1 (k) (|S| ≥ 3), recent work [8] established p-independent
quadratic expansion E+ (A) ≤ (m(A) − 1 + K(|S|))|A|2 in the regime p > max(2, |S| − 2)
and proved that automatic S-unit coefficients fail universally on the boundary p = |S| − 2
via (tp − t) + (t − α) = (t − α1/p )p , leaving the small-characteristic regime 2 ≤ p ≤ |S| − 2
(including all of characteristic 2 for |S| ≥ 4) explicitly open.
We resolve this open problem and remove every hypothesis relating p and |S|, establishing
unconditional all-characteristic quadratic S-unit sumset expansion on P1 for every prime
p ≥ 2 and every |S| ≥ 3:
1. Universal External-Support Closure and Valuation Locking (Theorem 1.1):
For every prime p ≥ 2, every perfect field k of characteristic p (or distinct k(tp )cosets over arbitrary k), and every K p -rank-2 triple {1, u, v} ⊂ OS∗ , the cleared
logarithmic-derivative presentation (A, B, C) = ((Pv − Pu )/D, −Pv /D, Pu /D) factors
p
p
as (AS Apext , BS Bext
, CS Cext
) with external support Sext (u, v) := Supp(Aext Bext Cext ) ⊂
1
P (k) \ S bounded unconditionally by


|S| − 2
|S| − 3
|Sext (u, v)| ≤ deg Aext + deg Bext + deg Cext ≤
+2
.
p
p
This vanishes for p > |S| − 2 and equals 1 on the boundary p = |S| − 2. Moreover,
whenever Sext (u3 , u4 ) ̸= ∅, external valuation locking kills the constant sub-branch of
Subcase 3b and bounds Frobenius depth by k ≤ vp (|vw (αi )|).
2. Unconditional All-Characteristic Quadratic Expansion (Theorem 1.2): For
every prime p ≥ 2, every field k of characteristic p, every finite S ⊂ P1 (k) (|S| ≥ 3),
and every nonempty finite A ⊂ OS∗ with m(A) := maxx∈A |A ∩ xk × |,

E+ (A) ≤ m(A) − 1 + Kall (|S|) |A|2 ,

|A + A| ≥

|A|2
,
m(A) − 1 + Kall (|S|)

where Kall (|S|) depends only on |S|, merging p > |S| − 2 with automatic coset finiteness
×p
|OS∗ /K | = p|S|−1 ≤ (|S| − 2)|S|−1 when p ≤ |S| − 2, external-support closure
′′
|S ′′ | ≤ |S| + 2(⌊(|S| − 2)/p⌋ + 2⌊(|S| − 3)/p⌋), p-adic valuation rigidity on Z|S |−1 , and
empty Case 2 (M4 = 0) at p = 2.
3. Exact Characteristic-2 Laws and Supersingular j(λ) = 0 Bifurcation (Theorem 1.3): At p = 2, |S| = 3, Case 2 vanishes (M4 = 0, Q4 = 1, T3 = 3, N3 = 6),

1


(2)

giving K3 = 297 < 399 < 423, the sharpest constant across all characteristics. At√p =
2, |S| = 4 (Sλ = {0, 1, λ, ∞}, any char-2 field k and λ ∈ k\{0, 1}), P(1,1,1) (t) = (t+ λ)2
√
√
produces a unique universal external root λ and global closure Sλcl = {0, 1, λ, λ, ∞}.
Exact symbolic F2 [s] minor-GCD factorization across all 195 balanced coprime nonsquare triples (13 universal, 160 never-vanishing, 22 vanishing solely at s2 + s + 1 = 0,
0 other factors) proves the all-field supersingular bifurcation
(2,ord)

K4

= 26,025

(j(λ) ̸= 0),

(2,ss)

K4

= 61,665

(j(λ) = 0),

beating odd-characteristic K4 ≥ 698,979 by > 11× to 26×.
4. Boundary Stratification and Benchmarks (Theorem 1.4): Exhaustive stratification of all 21 configurations in M0,5 (F9 ) at p = 3 = |S| − 2 reveals a sharp dichotomy (6
zero-external configurations with T3 = 45, Q4 = 20 vs. 15 P1 (F3 )-subconfigurations with
12 external pairs, T3 = 63, Q4 = 60). Over F8 , char-2 derivative obstructions strictly
tighten |Sext | (2 < 3 at |S| = 5; 3 < 4 at |S| = 6), and exact rational benchmarks over
F2 (t), F4 (t), F9 (t) confirm quadratic energy directly on the boundary.
The core arithmetic, valuation, divisibility, coset-bound, and mod-2 polynomial-identity
kernels are formalized in pure Init-only Lean 4.36.0 (28 top-level declarations: 16 axiomaudited theorems, 9 private lemmas, 3 definitions; 0 sorryAx, 0 Classical.choice, 0
ofReduceBool), backed by 10 AST-pure zero-float exact-Q/Z certificates and 64 adversarial
pytest checks.

1

Introduction and Main Results

1.1

Closing the Positive-Characteristic Gap

By the Subspace Theorem of Evertse, Schlickewei, and Schmidt [9] and the sum-product framework of Chang [4, 5], every nonempty finite subset A of a rank-r multiplicative subgroup in characteristic 0 satisfies the quadratic additive-energy bound E+ (A) ≤ C(r)|A|2 and quadratic sumset
expansion |A + A| ≥ C(r)−1 |A|2 . In positive characteristic p > 0, sum-product and additiveenergy estimates over finite fields Fp —from Bourgain–Katz–Tao [2] through Shkredov [13],
Roche-Newton–Rudnev–Shkredov [11], and Rudnev’s point-plane incidence theorem [12]—yield
sub-quadratic growth |A + A| ≫ |A|1+c (c < 1) for general sets and multiplicative subgroups of
F×
p , whereas over a rational function field K = k(t) infinite Frobenius orbits and Derksen–Masser
p-normal sets (nested Frobenius translates of finite-dimensional Fp -subspaces) [6] break the
characteristic-0 finiteness of S-unit equations. Building on Stepanov–Hasse Wronskian techniques [14, 1, 10, 3, 16, 15], two recent works [7, 8] proved unconditional positive-characteristic
quadratic S-unit sumset expansion with p-independent constants K(|S|) and sharp scalar-coset
scaling (m(A) − 1) across all |S| ≥ 3 whenever
p > max(2, |S| − 2).
However, [8, Theorem 1.1(c)] also proved that the key S-unit coefficient property (f p +g p u+hp v =
0 =⇒ g/f, h/f ∈ OS∗ ) breaks down universally at p = |S| − 2 for every prime p ≥ 2 via
(tp − t) + (t − α) = (t − α1/p )p


S = Fp ∪ {α, ∞} ⊂ P1 (Fp2 ) ,

where the external root α1/p ∈
/ S forces f ∈
/ OS∗ . Open Problem 1 of [8] asked whether quadratic
sumset expansion survives at and below p ≤ |S| − 2 (including characteristic 2 for all |S| ≥ 4), or
whether external roots and Derksen–Masser p-normal sets can generate super-quadratic energy
E+ (A) ≫ |A|2+δ .
In this paper we resolve Open Problem 1 in the affirmative, with an entirely self-contained
proof. Two structural observations unlock the entire small-characteristic regime 2 ≤ p ≤ |S| − 2:

2


1. Bounded external-support closure. The logarithmic-derivative presentation (1 :
U : V ) = (Pv − Pu : −Pv : Pu ) requires no assumption on p versus |S|. Even when
p ≤ |S| − 2, every external root w ∈
/ S of the cleared coprime triple (A, B, C) must have
multiplicity divisible by p, while at least two of A, B, C carry positive S-degree, forcing
|Sext (u, v)| ≤ ⌊(|S| − 2)/p⌋ + 2⌊(|S| − 3)/p⌋.
2. Automatic coset finiteness and empty Case 2 at p = 2. Whenever p ≤ |S| − 2, the
×p
characteristic p itself is bounded by |S|−2, so the entire coset group OS∗ /K ∼
= (Z/pZ)|S|−1
has cardinality at most (|S| − 2)|S|−1 , bounding T3 (S) and Q4 (S) purely in terms of |S|.
Meanwhile, at p = 2, although ordinary 3 × 3 Wronskians vanish identically (since f ′′ ≡ 0
2
p
in characteristic 2), the degree bound [K : K ] = 2 renders Case 2 (K -rank 3) completely
empty (M4 = 0), causing our characteristic-2 upper-bound constants to undercut oddcharacteristic constants by more than an order of magnitude.

1.2

Notation and Statement of Main Theorems

Throughout, p ≥ 2 is any prime, k is any field of characteristic p, K = k(t), K = k(t), and
S ⊂ P1 (k) is a finite set of places of cardinality |S| = s+1 ≥ 3. After a PGL2 (k)-automorphism of
K (which preserves E+ (A), |A+A|, and m(A)), we assume ∞ ∈ S and
Qwrite S = {a1 , . . . , as , ∞}
with distinct a1 , . . . , as ∈ k. We denote the S-unit group by OS∗ = {c si=1 (t − ai )ei : c ∈ k × , ei ∈
×
Z} ⊂ K × and its algebraic-closure lift by OS∗ (k) ⊂ K .
For any nonempty finite subset A ⊂ OS∗ , set m(A) := maxx∈A |A ∩ xk × | and E+ (A) :=
×
|{(a1 , a2 , a3 , a4 ) ∈ A4 : a1 + a2 = a3 + a4 }|. For U, V ∈ K , clearing denominators to a
setwise-coprime triple (A, B, C) ∈ k[t]3 (gcd(A, B, C) = 1, automatically pairwise coprime when
A + B + C = 0) with (1 : U : V ) = (A : B : C) defines the projective height H(1, U, V ) :=
max(deg A, deg B, deg C). Over K, for any finite S ′ ⊂ P1 (k) with ∞ ∈ S ′ , we write:
p

 N3 (S ′ ): number of ordered primitive 3-term solutions (U, V ) ∈ (OS∗ ′ (k)\K )2 to 1+U +V =
0;
p

p

 T3 (S): number of unordered pairs {uK , vK } of distinct nontrivial cosets in OS∗ (k)/K
such that dimK p spanK p {1, u, v} = 2;
p

p

×p

p

 Q4 (S): number of unordered triples {uK , vK , wK } of distinct nontrivial cosets in
×p
OS∗ (k)/K such that dimK p spanK p {1, u, v, w} = 2;
 M4 (S): number of ordered triples (y2 , y3 , y4 ) ∈ (OS∗ (k))3 satisfying 1 + y2 + y3 + y4 = 0
with no vanishing proper subsum and dimK p spanK p {1, y2 , y3 , y4 } = 3.

Theorem 1.1 (Universal External-Support Closure and Valuation Locking). Let p ≥ 2 be
any prime, let k be any perfect field of characteristic p, and let S = {a1 , . . . , as , ∞} ⊂ P1 (k)
(|S| = s+1 ≥ 3). Suppose 1, u, v ∈ OS∗ lie in three distinct K p -cosets and satisfy f p +g p u+hp v = 0
with f, g, h ∈ K × . (Over an arbitrary imperfect field k,Q
the same holds for three distinct
k(tp )Qs
s
p
p
′
′
cosets.) Set U := (g/f ) u, V := (h/f ) v, Pu := (u /u) i=1 (t − ai ), Pv := (v /v) i=1 (t − ai ),
and D := gcd(Pu , Pv ).
(a) External-support factorization and degree ceiling. The pairwise-coprime triple
(A, B, C) := ((Pv −Pu )/D, −Pv /D, Pu /D) satisfies A+B+C = 0, (1 : U : V ) = (A : B : C),
max(deg A, deg B, deg C) ≤ |S| − 2, and factors uniquely over k[t] as
A = AS Apext ,

p
B = BS Bext
,

p
C = CS Cext
,

where AS , BS , CS have all roots in S \ {∞} and Aext , Bext , Cext are pairwise-coprime monic
polynomials with all roots outside S. Writing Sext (u, v) := Supp(Aext Bext Cext ) ⊂ P1 (k) \ S,
3


∗
we have g/f, h/f ∈ OS∪S
(k) and the unconditional ceiling (sharp across the entire
ext (u,v)
regime p ≥ |S| − 2)


|S| − 2
|S| − 3
|Sext (u, v)| ≤ deg Aext + deg Bext + deg Cext ≤
+2
.
(1)
p
p

In particular, Sext (u, v) = ∅ whenever p > |S| − 2, and |Sext (u, v)| ≤ 1 on the entire
boundary p = |S| − 2.
(b) Unconditional Subcase-3b external valuation locking. Suppose 1 + α3p u3 + α4p u4 = 0
is the normalized relation of a rank-2 triple {1, u3 , u4 } with Sext (u3 , u4 ) ̸= ∅, and g2 , g3 , g4 ∈
×
̸ 0. Then g2 ∈
/ k (the constant branch
OS∗ (k) satisfy 1 + g2 = g3 /α3 = g4 /α4 with 1 + g2 =
k

k

p

is impossible), and writing (g2 , −g3 /α3 ) = (W1p , W2p ) with W1 , W2 ∈
/ K , the Frobenius
depth k ≥ 0 is bounded by pk ≤ |vw (αi )| at every w ∈ Sext (u3 , u4 ) where vw (αi ) ̸= 0.
(c) Unconditional all-characteristic 3-term height bound. For every prime p ≥ 2 and
p
every finite S ′ ⊂ P1 (k) (|S ′ | = s′ + 1 ≥ 3), every primitive solution (U, V ) ∈ (OS∗ ′ (k) \ K )2
′ 
to 1 + U + V = 0 satisfies H(1, U, V ) ≤ |S ′ | − 2, whence N3 (S ′ ) ≤ 6 B33(s ) with B3 (s′ ) :=

2s′ −1
holds with zero restriction on p versus |S ′ |.
s′
Theorem 1.2 (Unconditional All-Characteristic, All-|S| Quadratic Expansion). For every prime
p ≥ 2, every field k of characteristic p, every finite set S ⊂ P1 (k) with |S| = s + 1 ≥ 3, and
every nonempty finite subset A ⊂ OS∗ ⊂ k(t)× ,

E+ (A) ≤ m(A) − 1 + Kall (|S|) |A|2 ,
where Kall (|S|) := max K> (|S|), max

|A|2
,
m(A) − 1 + Kall (|S|)

K≤ (|S|, p) depends solely on |S| (ex-

|A + A| ≥

p prime
2≤p≤max(2,|S|−2)

plicitly given in (4) below), completely independent of p, k, and the configuration of S, with
zero restriction relating p and |S|. In particular, for every monic or k × -free subset A ⊂ OS∗
(m(A) = 1), E+ (A) ≤ Kall (|S|)|A|2 and |A + A| ≥ |A|2 /Kall (|S|) hold uniformly across all
characteristics p ≥ 2.
Theorem 1.3 (Exact Characteristic-2 Laws and Supersingular j(λ) = 0 Bifurcation). Let k be
any field of characteristic p = 2.
(a) Exact |S| = 3 law (S = {0, 1, ∞}). Over K = k(t), Case 2 is empty (M4 = 0), N3 = 6,
T3 = 3, and Q4 = 1, yielding
(2)

(3)

(≥5)

K3 = 297 < K3 = 399 < K3

= 423,

the sharpest known positive-characteristic constant across all primes p ≥ 2.
(b) Exact |S| = 4 all-field supersingular bifurcation (Sλ = {0, 1, λ, ∞}, λ ∈ k \ {0, 1}).
Over K, we have M4 = 0, N3 (Sλ ) = 24, T3 (Sλ ) = 21 (12 Sλ -unit pairs and 9 external-root
pairs),
external-involving quads). Writing
√ and Q4 (Sλ ) = 35 (8 purely-Sλ -unit quads and 27
2
s := λ ∈ k \ {0, 1, λ}, the polynomial P(1,1,1) (t) = t + λ = (t + s)2 supplies the unique
external root s across all 9 external pairs, giving global closure Sλcl = {0, 1, λ, s, ∞} of size
5.
Symbolic F2 [s] minor-GCD factorization across all 195 balanced coprime non-square triples
of degree ≤ 3 on Sλcl yields exactly 13 identically zero triples (10 linear + 3 universal
quadratic identities), 160 triples whose minor GCD is sa (s + 1)b (never vanishing for
s ̸= 0, 1), 22 triples whose minor GCD is sa (s + 1)b (s2 + s + 1)c (c ≥ 1), and zero
4


Figure 1: (a) Heatmap of the universal external-support bound |Sext (u, v)| ≤ ⌊(|S| − 2)/p⌋ +
2⌊(|S| − 3)/p⌋ of Theorem 1.1(a) across all p ∈ {2, 3, 5, 7, 11} and |S| ∈ {3, . . . , 10}; zeros mark
the large-characteristic domain p > |S| − 2. (b) Exact p-independent constants at |S| = 3 and
(2)
|S| = 4 across characteristics: because Case 2 is empty (M4 = 0) at p = 2, K3 = 297 and
(2)
K4 ∈ {26,025, 61,665} strictly dominate all odd characteristics.
other irreducible factors. Consequently, for every field k of characteristic 2 and every
λ ∈ k \ {0, 1}:
(
78
if j(λ) ̸= 0 (λ ∈
/ F4 ),
N3 (Sλcl ) =
2
210 if j(λ) = 0 (λ + λ + 1 = 0),
yielding, via Subcase-3b external valuation locking, the explicit all-field upper-bound constants
(2,ord)
(2,ss)
K4
= 26,025 (j(λ) ̸= 0),
K4
= 61,665 (j(λ) = 0),
both strictly smaller than odd-characteristic K4non-harm = 698,979 by factors > 26× and
> 11×.
Theorem 1.4 (Boundary Stratification and Benchmarks).
(a) M0,5 (F9 ) boundary dichotomy (p = 3 = |S| − 2). Across the 21 configurations
S = {0, 1, λ, µ, ∞} ⊂ P1 (F9 ) ({λ, µ} ⊂ F9 \ {0, 1}), there are two strata:
 Stratum I (6 configurations, containing no PGL2 (F9 )-copy of P1 (F3 )): 15 unordered
3-term equations (10 linear + 5 quadratic), T3 = 45, Q4 = 20, and zero external-root
pairs (Sext = ∅).
 Stratum II (15 configurations, containing a PGL2 (F9 )-copy of P1 (F3 ) plus α ∈ F9 \F3 ):
17 unordered 3-term equations (10 linear + 7 quadratic), T3 = 63, Q4 = 60, and
exactly 12 external-root pairs sharing the unique Galois-conjugate external root α3 ∈
/ S.

(b) Characteristic-2 derivative obstruction at |S| = 5, 6 and boundary energy benchmarks. Over F8 at p = 2, the external-root pair counts are 66/105 (Q4 = 455) at
|S| = 5 and 324/465 (Q4 = 4,495) at |S| = 6, while the achieved total external degree
deg(Aext Bext Cext ) reaches only 2 < 3 (|S| = 5) and 3 < 4 (|S| = 6), strictly below (1)
2 + C ′ C 2 = 0. Exact
due to the characteristic-2 derivative obstruction A′S A2ext + BS′ Bext
S ext
rational benchmarks over F2 (t) (|S| = 3), F4 (t) (|S| = 4, p = |S| − 2), and F9 (t) (|S| = 5,
p = |S| − 2) directly exhibit bounded quadratic ratios E+ (A)/|A|2 ∈ [2.61, 9.40] (Table 2).

5


2

Proof of Theorem 1.1: External-Support Closure and Valuation Locking

Q
Proof of Theorem 1.1.
and
degree ceiling. Set R(t) := si=1 (t−ai ) ∈ k[t],
Qs Part (a): eFactorization
Q
and write u = cu i=1 (t − ai ) i and v = cv si=1 (t − ai )di (cu , cv ∈ k × ). Differentiating
1 + U + V = 0 (where U = (g/f )p u, V = (h/f )p v) and using ((g/f )p )′ = ((h/f )p )′ = 0 gives
U ′ /U = u′ /u = Pu /R and V ′ /V = v ′ /v = Pv /R, where
Pu (t) =

s
X
i=1

ei

Y

(t − aj ),

Pv (t) =

s
X
i=1

j̸=i

di

Y
(t − aj ),
j̸=i

both of degree ≤ s − 1 = |S| − 2. Because k is perfect (so K p = k(tp )), u, v, v/u ∈
/ K p ensures
Pu ̸= 0, Pv ̸= 0, and Pv − Pu ̸= 0 (over imperfect k, the exact same holds when 1, u, v lie in
distinct k(tp )-cosets since ker(d/dt) = k(tp )). From U ′ + V ′ = 0 we get U/V = −Pv /Pu , and
combining with 1 + U + V = 0 gives
U =−

Pv
,
Pv − Pu

V =

Pu
,
Pv − Pu

(1 : U : V ) = (Pv − Pu : −Pv : Pu ).

(2)

Notice that (2) uses zero assumption on p versus |S|. Dividing by D := gcd(Pu , Pv ) yields
pairwise-coprime polynomials (A, B, C) := ((Pv − Pu )/D, −Pv /D, Pu /D) with A + B + C = 0
and max(deg A, deg B, deg C) ≤ |S| − 2.
Now pass to k[t] and let w ∈ k \ {a1 , . . . , as } be any finite place outside S. Because A, B, C
are pairwise coprime, at most one of vw (A), vw (B), vw (C) is nonzero. Since u, v ∈ OS∗ have
vw (u) = vw (v) = 0:
 If vw (B) > 0, then vw (A) = vw (C) = 0, so vw (B) = vw (B/A) = vw (U ) = p · vw (g/f ) ∈
pZ>0 .
 If vw (C) > 0, then vw (A) = vw (B) = 0, so vw (C) = vw (C/A) = vw (V ) = p · vw (h/f ) ∈
pZ>0 .
 If vw (A) > 0, then vw (B) = vw (C) = 0, so −vw (A) = vw (B/A) = p · vw (g/f ), hence
vw (A) ∈ pZ>0 .

Consequently every root outside S of A, B, or C has multiplicity divisible by p, giving the unique
p
p
factorization A = AS Apext , B = BS Bext
, C = CS Cext
with Aext , Bext , Cext pairwise coprime
∗
outside S and g/f, h/f ∈ OS∪Sext (u,v) (k).
To establish (1), write dA := deg Aext , dB := deg Bext , dC := deg Cext . Since deg AS + p dA =
deg A ≤ |S| − 2 (and similarly for B, C), observe that at least two of deg AS , deg BS , deg CS must
×
p
be ≥ 1: indeed, if two were 0 (say AS , BS ∈ k ), then U = B/A = (BS /AS )(Bext /Aext )p ∈ K ,
p
contradicting u ∈
/ K (and similarly for V and U/V ). Thus at least two of dA , dB , dC satisfy
p di + 1 ≤ |S| − 2, i.e., di ≤ ⌊(|S| − 3)/p⌋, while the third satisfies dj ≤ ⌊(|S| − 2)/p⌋. Summing
gives (1). (Formalized constructively in Lean 4.36.0 as external support deg sum bound,
external support zero above threshold, and external support one at boundary.)
Part (b): Unconditional Subcase-3b external valuation locking. Suppose 1 + α3p u3 + α4p u4 = 0
with Sext (u3 , u4 ) ̸= ∅, and g2 , g3 , g4 ∈ OS∗ (k) satisfy 1 + g2 = g3 /α3 = g4 /α4 ̸= 0. Choose
any w ∈ Sext (u3 , u4 ). By part (a), w is a root of exactly one of Aext , Bext , Cext , so at least
one of vw (α3 ) = vw (Bext /Aext ) or vw (α4 ) = vw (Cext /Aext ) is a nonzero integer m ̸= 0 (say
vw (αi ) = m ̸= 0). Since gi ∈ OS∗ (k) has vw (gi ) = 0, we obtain
vw (1 + g2 ) = vw (gi ) − vw (αi ) = −m ̸= 0.

6


×

×

If g2 ∈ k , then 1 + g2 ∈ k would have vw (1 + g2 ) = 0, contradiction (Lean 4.36.0
k
k
external valuation kills constant). Furthermore, if (g2 , −g3 /α3 ) = (W1p , W2p ), then
k

vw (1 + g2 ) = vw (W2p ) = pk vw (W2 ) = −m, so pk | |m| and hence pk ≤ |m| (Lean 4.36.0
external valuation depth bound).
Part (c): Unconditional all-characteristic 3-term height ceiling. Let p ≥ 2 be any prime,
p
S ′ ⊂ P1 (k) finite (|S ′ | = s′ + 1 ≥ 3, ∞ ∈ S ′ ), and (U, V ) ∈ (OS∗ ′ (k) \ K )2 with 1 + U + V = 0.
p
×
p
Note U/V ∈
/ K : otherwise U = cp V (c ∈ K ) gives 1 + (c + 1)p V = 0 =⇒ V ∈ K ,
contradiction. Applying (2) over S ′ gives coprime (A, B, C) with (1 : U : V ) = (A : B : C)
and max(deg A, deg B, deg C) ≤ |S ′ | − 2. Because U, V are already S ′ -units, all roots of A, B, C
already lie in S ′ \ {∞}, so H(1, U, V ) ≤ |S ′ | − 2. Since each unordered triple of distinct monic
S ′ -polynomials of degree ≤ s′ − 1 supports at most one projective k-linear relation (if two existed,
subtracting eliminates one term and forces the remaining two distinct monic polynomials equal),
′ 
N3 (S ′ ) ≤ 6 B33(s ) .

3

Proof of Theorem 1.2: All-Characteristic Quadratic Expansion

3.1

Self-Contained Ingredients Across All Characteristics p ≥ 2

We recall three self-contained lemmas (all valid for every p ≥ 2 where stated; Lemmas 3.1 and 3.2
are formalized in AllCharSUnitExpansion.lean):
Lemma 3.1 (All-Characteristic p-Adic Valuation Rigidity). For every integer p ≥ 2, every
r ≥ 1, and any g, b ∈ Zr with g ∈
/ pZr and b ̸= 0, the map (j, k) 7→ pj g + pj+k+1 b is strictly
injective on N × N.
′

′

Proof. Pick i with p ∤ gi . Equating the i-th coordinates pj (gi + pk+1 bi ) = pj (gi + pk +1 bi ) forces
j = j ′ (since p ∤ gi fixes the exact power of p dividing both sides). Cancelling pj g and picking ℓ
′
with bℓ =
̸ 0 forces pj+k+1 = pj+k +1 , hence k = k ′ . (Lean 4.36.0 padic rigidity all char.)
Lemma 3.2 (Exact Scalar-Coset Energy Bound). For any nonempty finite A ⊂ OS∗ partitioned
into k × -cosets C1 , . . . , CL of sizes mi ≤ m(A), the number of quadruples (a1 , a2 , a3 , a4 ) ∈ A4
in
2 = a3 + a4 and no vanishing proper subsum is at most
PLa single scalar2 coset with a1 + a
2
i=1 mi (mi − 1) ≤ (m(A) − 1)|A| .
Proof. In each coset Ci , mi diagonal pairs (a1 = a2 ) allow ≤ mi − 1 choices for a3 ̸= a1 , and
mi (mi − 1) off-diagonal pairs (a1 ̸= a2 ) allow ≤ mi − 2 choices for a3 ∈
/ {a1 , a2 } (uniquely
2 . Summing and using
fixing
a
),
totalling
m
(m
−
1)
+
m
(m
−
1)(m
−
2)
=
m
(m
−
1)
4
i
i
i
i
i
i
i
P 2
P
mi ≤ ( mi )2 = |A|2 yields the bound. (Lean 4.36.0 coset case1 energy bound.)
Lemma 3.3 (Rank-3 Wronskian Ceiling (p ≥ 3) and Empty Case 2 (p = 2)). Let p ≥ 2 be any
prime and S ⊂ P1 (k) finite (|S| = s + 1 ≥ 3).
(a) If p = 2, then M4 (S) = 0 identically (Case 2 is empty).
(b) If p ≥ 3, then every (y2 , y3 , y4 ) counted by M4 (S) clears denominators to four pairwisedistinct coprime monic S-polynomials (M1 , M2 , M3 , M4 ) of degree ≤ 3(|S| − 2)
 with unique
scalar triple (c2 , c3 , c4 ), yielding M4 (S) ≤ 24 B44(s) with B4 (s) := 4s−3
(completely
s
independent of p and S, with no requirement p > |S| − 2).
2

2

Proof. For (a), [K : K ] = 2, so no subset of K can span a 3-dimensional K -subspace. For
p
(b), any three of {1, y2 , y3 , y4 } are K -independent; in particular w23 := y2 y3′ − y3 y2′ ̸= 0, and
(m)
if W := det(yℓ )0≤m≤2,ℓ∈{2,3,4} = 0, writing y4 = f2 y2 + f3 y3 on the first two rows and
p
differentiating twice yields f2′ = f3′ = 0 =⇒ f2 , f3 ∈ K , contradiction. Thus W =
̸ 0, so the
7


×

(m)

−1
3
polynomial Wronskian WM = det(Mℓ )ℓ∈{1,2,3} = −c−1
2 c3 M1 W ̸= 0 is symmetric up to k in
{M1 , M2 , M3 , M4 }. MultiplyingProw k by (t − a)k at each
Pa4 ∈ S \ {∞} (omitting a column with
4
vP
(M
)
=
0)
gives
v
(W
)
≥
v
(M
)
−
3,
hence
a
r
a
r
M
r=1 a
r=1 deg Mr − 3(|S| − 1) ≤ deg WM ≤
r̸=rmax deg Mr − 3, cancelling to maxr deg Mr ≤ 3(|S| − 2). Distinctness and scalar uniqueness
p
follow immediately from K -independence of {y2 , y3 , y4 }.

3.2

Complete All-Characteristic Proof of Theorem 1.2

Proof of Theorem 1.2. Base-change K = k(t) ,→ K = k(t) preserves m(A) (since k is algebraically closed in k(t)), E+ (A), |A|, and |A + A|. For every additive quadruple (a1 , a2 , a3 , a4 ) ∈
A4 with a1 + a2 = a3 + a4 , set x2 = a2 /a1 , x3 = −a3 /a1 , x4 = −a4 /a1 , so 1 + x2 + x3 + x4 = 0.
Cases 0, 1, and 2. Degenerate quadruples with a vanishing proper subsum contribute ≤ 3|A|2
×
(Case 0). All-constant ratios x2 , x3 , x4 ∈ k contribute ≤ (m(A) − 1)|A|2 by Lemma 3.2 (Case 1).
For all remaining quadruples, factor out the unique maximal Frobenius power pj (j ≥ 0) so
j
xi = yip with 1 + y2 + y3 + y4 = 0 and r := dimK p spanK p {1, y2 , y3 , y4 } ∈ {2, 3}. Case 2 (r = 3)

contributes at most M4 (S)|A|2 (where M4 (S) = 0 at p = 2, and M4 (S) ≤ 24 B44(s) for all p ≥ 3
by Lemma 3.3; fixing (a1 , a2 ) and (y2 , y3 , y4 ) uniquely fixes j via e(a2 /a1 ) = pj e(y2 ) ̸= 0).
Case 3 (r = 2) via External-Support Closure. As in [8], {1, y2 , y3 , y4 } cannot occupy only
p
2 K -cosets (else proper subsums vanish), leaving d ∈ {3, 4} distinct cosets.
 Subcase 3a (d = 4, four distinct cosets): Fix one of the ≤ 6 Q4 (S) ordered coset quadruples
(1, u2 , u3 , u4 ) and write yi = gip ui (gi ∈ OS∗ (k)). Applying Theorem 1.1(a) to the two
rank-2 triples {1, u2 , u3 } and {1, u2 , u4 } produces fixed α2 , α3 , β2 , β4 ∈ OS∗ ′′ (k) satisfying
1 + α2p u2 + α3p u3 = 0 and 1 + β2p u2 + β4p u4 = 0, where S ′′ := S ∪ Sext (u2 , u3 ) ∪ Sext (u2 , u4 )
satisfies


|S| − 2
|S| − 3
′′
|S | ≤ Scl (|S|, p) := |S| + 2
+2
.
(3)
p
p
p

p

Note β2 ̸= α2 (else u3 K = u4 K ). Substituting into 1 + g2p u2 + g3p u3 + g4p u4 = 0 and taking
unique p-th roots gives 1 + w1 + w2 = 0 and g2 = −w1 α2 − w2 β2 , where w1 := −g3 /α3 and
w2 := −g4 /β4 lie in OS∗ ′′ (k).
×

– Constant branch (w1 = c ∈ k \ {−1}): Then g2 (c) = β2 + c(β2 − α2 ). For fixed
p
(a1 , a2 ) ∈ A2 , since u2 ∈
/ K , some S-coordinate i has p ∤ ei (u2 ), so ei (a2 /a1 ) =
j
pj ei (u2 ) + pj+1 ei (g2 (c)) uniquely recovers j, hence y2 = (a2 /a1 )1/p , hence g2 (c) =
(y2 /u2 )1/p , hence c = (g2 (c) − β2 )/(β2 − α2 ), fixing (a3 , a4 ). Contribution: ≤
6 Q4 (S)|A|2 .
×

k

k

– Non-constant branch (w1 ∈
/ k ): Write (w1 , w2 ) = (W1p , W2p ) with 1 + W1 + W2 = 0
p
primitive in OS∗ ′′ (k) \ K . By Theorem 1.1(c) (valid for all p ≥ 2), there are at most

p
N3 (S ′′ ) ≤ 6 B3 (S3cl −1) choices for (W1 , W2 ). Setting U3 := α3p u3 ∈ OS∗ ′′ (k) \ K , we
k+1

have y3 = −W1p

′′

U3 , so on the extended valuation lattice Z|S |−1 ,
eS ′′ (−a3 /a1 ) = pj eS ′′ (U3 ) + pj+k+1 eS ′′ (W1 ).
′′

Since eS ′′ (U3 ) ∈
/ pZ|S |−1 (already in the S-coordinates) and eS ′′ (W1 ) ̸= 0, Lemma 3.1
(valid for all p ≥ 2) uniquelydetermines (j, k) from (a1 , a3 ), fixing (a2 , a4 ). Contribution: ≤ 6 Q4 (S) · 6 B3 (S3cl −1) |A|2 .
 Subcase 3b (d = 3, one colliding coset pair):
 Choose which unordered pair among the 4′
4
terms of a1 + a2 − a3 − a4 = 0 collides ( 2 = 6 choices) and pick a canonical element a1
of that colliding pair, relabelling the remaining elements as a′2 (its colliding partner) and

8


Table 1: Universal all-characteristic ceilings K> (|S|) (p > max(2, |S| −2)) vs. small-characteristic
closure regimes 2 ≤ p ≤ max(2, |S|−2) and combined Kall (|S|) for |S| = 3, . . . , 7 (Certificate C06).
|S|

K> (|S|) dig.

Small p

Max |Scl |

K≤ dig.

Kall dig.

Sharpened exact bound

3
4
5
6
7

4 (5,421)
9
14
19
24

2
2
2, 3
2, 3
2, 3, 5

3
6
11, 7
14, 12
19, 13, 9

3 (297)
9
19, 14
25, 24
35, 27, 25

4 (5,421)
9
19
25
35

297 (p=2), 423 (p≥5)
26,025–61,665 (p=2), ≤ 724,059
all p ≥ 2 unconditional
all p ≥ 2 unconditional
all p ≥ 2 unconditional

(a′3 , a′4 ) (the two non-colliding terms, in 2 orders); dividing by a′1 gives a canonical relation
1+g2p +g3p u3 +g4p u4 = 0 with 6×2 T3 (S) = 12 T3 (S) configurations. Applying Theorem 1.1(a)
to {1, u3 , u4 } produces α3 , α4 ∈ OS∗ ′ (k) with |S ′ | ≤ |S| + ⌊(|S| − 2)/p⌋ + 2⌊(|S| − 3)/p⌋ ≤
×
Scl (|S|, p) and 1 + g2 + (−g3 /α3 ) = 0. In the constant branch (g2 = c ∈ k \ {−1}, which is
empty whenever Sext (u3 , u4 ) ̸= ∅ by Theorem 1.1(b)), we have y3 = (1 + c)p U3 with U3 :=
p
α3p u3 ∈
/ K ; fixing the pair (a′1 , a′3 ) ∈ A2 recovers j uniquely from eS (±a′3 /a′1 ) = pj eS (U3 ),
whence (1 + c)p = y3 /U3 uniquely fixes c and thus (a′2 , a′4 ), contributing ≤ 12 T3 (S)|A|2 .
In the non-constant branch, fixing (a′1 , a′3 ) ∈ A2 uniquely determines (j, k) via Lemma 3.1

′
on Z|S |−1 , contributing ≤ 12 T3 (S) · 6 B3 (S3cl −1) |A|2 .
Merging Large and Small Characteristics into Kall (|S|).


 If p > max(2, |S| − 2), then Scl (|S|, p) = |S|, N3 (S) ≤ 6 B33(s) , T3 (S) ≤ 3 B33(s) , Q4 (S) ≤


T3
B4 (s)
, giving the p-independent ceiling K> (|S|) of [8].
2 , and M4 (S) ≤ 24
4
 If 2 ≤ p ≤ max(2, |S|−2), there are only finitely many primes p (bounded by max(2, |S|−2)),
×p
and for each such prime p the nontrivial coset group OS∗ (k)/K \ {1} has exact finite
cardinality
|S|−1
c(s, p) := ps − 1 ≤ max(2, |S| − 2)
−1

(formalized in Lean 4.36.0 as small char coset finiteness), giving T3 (S) ≤ c(s,p)
,
2


≤
c(s,p)
B4 (s)
Q4 (S) ≤ 3 , M4 (s, p) := 0 if p = 2 else 24 4 , and


 c(s, p)
c(s, p) 
B3 (Scl (|S|, p) − 1) 
≤
K≤ (|S|, p) := 3+M4 (s, p)+ 6
+12
1+6
. (4)
3
2
3


Taking Kall (|S|) := max K> (|S|), max2≤p≤max(2,|S|−2) K≤ (|S|, p) eliminates all dependence on
p, k, and S across every prime p ≥ 2. Cauchy–Schwarz (Lean 4.36.0 cauchy schwarz sumset lb)
yields |A + A| ≥ |A|2 /(m(A) − 1 + Kall (|S|)).

4

Proof of Theorem 1.3: Exact Characteristic-2 Laws and Supersingular Bifurcation

4.1

Exact |S| = 3, p = 2 Constant: K3 = 297

(2)

Proof of Theorem 1.3(a). For S = {0, 1, ∞} (s = 2) in characteristic p = 2 > 1 = |S| − 2,
Theorem 1.1(a) gives Sext = ∅ identically, and Lemma 3.3(a) gives M4 (S) = 0. The B3 (2) = 3
monic S-polynomials {1, t, t + 1} of degree ≤ 1 support the unique relation 1 + t + (t + 1) = 0,
×2
giving N3 (S) = 6. The nontrivial coset group OS∗ (k)/K \ {1} ∼
= F22 \ {0} has exactly 3 elements;

9


2

2

because [K : K ] = 2, every pair and triple of distinct nontrivial cosets has K -rank 2, giving
T3 (S) = 32 = 3 and Q4 (S) = 33 = 1 (Certificate C01, C04). Hence
(2)

K3 = 3 + 0 + 6(1)(1 + 6) + 12(3)(1 + 6) = 3 + 42 + 252 = 297,
(3)

(≥5)

strictly sharper than K3 = 399 and K3

4.2

= 423 (Lean 4.36.0 K3 char2 exact and sharpest).

Exact |S| = 4, p = 2 All-Field Supersingular Bifurcation

√
Proof of Theorem 1.3(b). Let k be any field of characteristic 2, λ ∈ k \ {0, 1}, and s := λ ∈ k
(so s2 = λ and s ∈
/ {0, 1, λ} since λ2 ̸= λ). Work
√ over K = k(t) with Sλ = {0, 1, λ, ∞}.
Step 1: Universal unique external root s = λ. The 3 basis logarithmic-derivative polynomials
are P0 (t) = (t+1)(t+λ) = t2 +(λ+1)t+λ, P1 (t) = t(t+λ) = t2 +λt, and Pλ (t) = t(t+1) = t2 +t.
For every nonzero e = (e0 , e1 , eλ ) ∈ F32 \ {0}:
 Weight-1 vectors yield P0 , P1 , Pλ (all roots in Sλ ).
 Weight-2 vectors yield P(1,1,0) = t + λ, P(1,0,1) = λ(t + 1), and P(0,1,1) = (λ + 1)t (all
degree 1, all roots in Sλ ).
 Weight-3 vector e = (1, 1, 1) yields

P(1,1,1) (t) = P0 + P1 + Pλ = 3t2 + 2(λ + 1)t + λ = t2 + λ = (t + s)2
(formalized over Z mod 2 as Lean 4.36.0 char2 S4 P111 square mod2).


2
Since [K : K ] = 2, all T3 (Sλ ) = 72 = 21 pairs and all Q4 (Sλ ) = 73 = 35 triples of nontrivial
2

cosets in F32 \ {0} have K -rank 2. A pair {e1 , e2 } produces an external root iff (1, 1, 1) ∈
{e1 , e2 , e1 + e2 }, which occurs for exactly 6 pairs containing (1, 1, 1) plus 3 complementary pairs
summing to (1, 1, 1), i.e., 9 external-root
pair has the
√ pairs and 12 Sλ -unit pairs. Every external
cl
exact same unique external root s = λ, so the global external closure is Sλ = {0, 1, λ, s, ∞} of
size 5. Likewise, among all 35 quads {e1 , e2 , e3 }, exactly 23 = 8 avoid (1, 1, 1) both as a member
and as a pairwise sum (picking one element from each of the 3 complementary pairs), leaving 27
external-involving quads.
Step 2: Exact N3 (Sλ ) = 24 for every char-2 field k and every λ ∈ k \ {0, 1}. Among the
B3 (3) = 10 monic Sλ -polynomials of degree ≤ 2, the 43 = 4 degree-1 triples give 4 primitive
equations (N3 = 24). No primitive degree-2 relation exists in char 2: three degree-2 terms
fail because either a root r ∈ {0, 1, λ} divides two of them (forcing the third coefficient to
vanish), or they are the three squares {t2 , (t + 1)2 , (t + λ)2 }, which are pure Frobenius squares
(non-primitive); two squares plus a linear term fail since (t + a)2 + (t + b)2 = (a + b)2 is a
non-primitive constant square; and (t + a)2 + (t + b)(t + c) = (b + c)t + (a2 + bc) has nonzero
t-coefficient b + c ̸= 0 (as b ̸= c) and vanishes at neither a, b, nor c.
Step 3: Exact symbolic F2 [s] minor-GCD classification of Sλcl = {0, 1, s2 , s, ∞}. By Theorem 1.1(c), every primitive 3-term solution on Sλcl has height ≤ 5 − 2 = 3 among the B3 (4) = 35
monic Sλcl -polynomials ta (t + 1)b (t + s2 )c (t + s)d (a + b + c + d ≤ 3). Filtering for balance at all 5
places, coprimality, and non-squareness leaves exactly 195 unordered candidate triples. For any
pairwise-coprime triple of distinct monic polynomials, a nontrivial k-linear relation automatically
spans a 1-dimensional kernel (two independent relations would eliminate one term and force the
remaining two distinct monic polynomials to be proportional), so the 4 × 3 coefficient matrix has
a nontrivial kernel if and only if all four of its 3 × 3 minors vanish, i.e., if and only if their GCD
g(s) ∈ F2 [s] vanishes at s. Computing g(s) symbolically over F2 [s] (Certificate C02, Figure 2(a))
partitions all 195 triples exhaustively:
10


Figure 2: (a) Exact symbolic F2 [s] minor-GCD partition of all 195 balanced coprime nonsquare triples on Sλcl = {0, 1, s2 , s, ∞} (13 universal, 22 supersingular s2 + s + 1 = 0, 160
never-vanishing, 0 other factors; Certificate C02). (b) Exact external-root vs. S-unit rank-2 pair
split on the boundary p = |S| − 2 (M0,5 (F9 ), p = 3) and strictly below (p = 2, |S| = 5, 6 over
F8 ; Certificates C05, C09).
 Exactly 13 triples have g(s) = 0 identically over F2 [s]: the 10 universal degree-1 triples plus
the 3 universal degree-2 identities (all formalized in Lean 4.36.0 as char2 S4 closure id1–
char2 S4 closure id3):

(t + s)2 + t(t + 1) + (t + s2 ) = 0,
(t + s)2 + (t + 1)(t + s2 ) + (s2 + 1)t = 0,
(t + s)2 + t(t + s2 ) + s2 (t + 1) = 0.
 Exactly 160 triples have g(s) = sa (s + 1)b , which never vanishes for any s ∈ F2 \ {0, 1}.
 Exactly 22 triples have g(s) = sa (s + 1)b (s2 + s + 1)c (c ≥ 1), vanishing if and only if
s2 + s + 1 = 0 ⇐⇒ λ2 + λ + 1 = 0 ⇐⇒ j(λ) = (λ2 + λ + 1)3 /(λ2 (λ + 1)2 ) = 0.
 Zero triples have any other irreducible factor in F2 [s].

Hence N3 (Sλcl ) = 6 × 13 = 78 for every ordinary λ ∈
/ F4 , and N3 (Sλcl ) = 6 × (13 + 22) = 210 for
supersingular λ ∈ F4 \ F2 (also independently verified across all 2 + 6 + 14 = 22 elements of
F4 , F8 , F16 \ F2 in Certificate C03).
Step 4: Explicit upper-bound constants via Subcase-3b external valuation locking. Since
M4 = 0, splitting the 8 purely-Sλ -unit quads (48 ordered, N3 = 24), 27 external quads (162
ordered, N3 (Sλcl )), 12 Sλ -unit triples (144 ordered, N3 = 24), and 9 external triples (108 ordered,
where Theorem 1.1(b) kills the constant branch +1, leaving ≤ N3 (Sλcl )) yields
(2,ord)

= 3 + 48(25) + 162(79) + 144(25) + 108(78) = 26,025,

(2,ss)

= 3 + 48(25) + 162(211) + 144(25) + 108(210) = 61,665

K4

K4

(Lean 4.36.0 K4 char2 exact budgets and dominance; Certificate C07 further verifies directly
over F4 that only 48 of the 210 ordered solutions in Sλcl even attain the locked valuation
vω2 = +1).

11


5

Proof of Theorem 1.4: Small-Characteristic Boundary Stratification and Benchmarks

Proof of Theorem 1.4. Part (a): M0,5 (F9 ) dichotomy (p = 3 = |S| − 2). Exhaustive analysis
of all 72 = 21 five-point configurations {0, 1, λ, µ, ∞} ⊂ P1 (F9 ) (Certificate C05) partitions
M0,5 (F9 ) into exactly two PGL2 (F9 )-strata:
 Stratum I (6 configurations, e.g. (λ, µ) = (ω, 1 − ω) where ω 2 + 1 = 0): No 4-subset is
PGL2 (F9 )-equivalent to P1 (F3 ). Every pair among the T3 = 45 rank-2 triples (15 unordered
3-term equations: 10 linear + 5 quadratic; Q4 = 20) has Sext = ∅. (By contrast, (ω, −ω)
lies in Stratum II because t 7→ t/ω maps {0, ω, −ω, ∞} onto P1 (F3 ).)
 Stratum II (15 configurations, e.g. {0, 1, 2, ω, ∞}): Contains a unique PGL2 (F9 )-copy of
P1 (F3 ) plus one external point α ∈ F9 \ F3 , yielding 17 unordered 3-term equations (10
linear + 7 quadratic), T3 = 63, Q4 = 60, and exactly 12 external-root pairs all sharing the
unique Galois-conjugate external root α3 ∈
/ S from (t3 − t) + (t − α) = (t − α3 )3 .

Part (b): Characteristic-2 derivative obstruction and empirical benchmarks. At p = 2,
2 + C C 2 = 0 yields A′ A2 + B ′ B 2 + C ′ C 2 = 0.
differentiating AS A2ext + BS Bext
S ext
S ext
S ext
S ext
 At |S| = 5 (|S| − 2 = 3), attaining the ceiling 3 of (1) requires (dA , dB , dC ) = (1, 1, 1), so
at least two of AS , BS , CS have degree 1 and the third has degree ≤ 1. When deg AS =
deg BS = 1 and deg CS = 0 (say AS = cA (t + rA ), BS = cB (t + rB ), CS = cC ), comparing
2 =
t3 coefficients gives cA = cB =
̸ 0, and differentiating in char 2 gives cA A2ext + cB Bext
0 =⇒ Aext = Bext , contradicting coprimality. When deg AS = deg BS = deg CS = 1 (say
AS = cA (t + rA ), BS = cB (t + rB ), CS = cC (t + rC ) with pairwise-distinct rA , rB , rC ∈ S,
and Aext = t + x, Bext = t + y, Cext = t + z), equating the (t3 , t2 ) and (t1 , t0 ) coefficients
of A + B + C = 0 yields

(cA : cB : cC ) = (cA x2 : cB y 2 : cC z 2 ) = (rB + rC : rA + rC : rA + rB ),
forcing x2 = y 2 = z 2 =⇒ x = y = z, again contradicting coprimality.
 At |S| = 6 (|S| − 2 = 4), attaining the ceiling 4 of (1) requires (dA , dB , dC ) = (2, 1, 1) up
to permutation, so deg AS = 0 (A = cA A2ext =⇒ A′ = 0) and deg BS , deg CS ∈ {1, 2}. In
characteristic 2, the derivative of every polynomial of degree ≤ 2 is a constant (BS′ , CS′ ∈ k).
2 + C′ C2
′
′
Differentiating A + B + C = 0 yields BS′ Bext
S ext = 0: if BS = CS = 0, then
2
2
BS , CS ∈ k[t2 ], making all three of A, B, C squares in K and contradicting U, V ∈
/K ;
2 = C′ C2 =
otherwise BS′ Bext
S ext ̸ 0, forcing Bext = Cext (since both are monic), contradicting
coprimality.

Certificate C09 confirms over F8 that max(dA + dB + dC ) = 2 < 3 (66/105 external pairs,
Q4 = 455) at |S| = 5 and 3 < 4 (324/465 external pairs, Q4 = 4,495) at |S| = 6.
Finally, Certificate C08 computes exact rational normalized additive energies E+ (A)/|A|2
across eight finite S-unit boxes in F2 (t) (|S| = 3), F4 (t) (|S| = 4, right on p = |S| − 2 = 2), and
F9 (t) (|S| = 5, right on p = |S| − 2 = 3), displayed in Table 2 and Figure 3. Notably, both F2 (t)
(L = 3 → 4: 6.28 → 6.04) and scalar-saturated F4 (t) (L = 1 → 2: 9.40 → 8.89) strictly decrease
as |A| grows, directly confirming clean quadratic expansion right on the small-characteristic
boundary.

12


Table 2: Exact rational normalized additive energies E+ (A)/|A|2 in characteristic 2 (F2 , F4 ) and
characteristic 3 (F9 ) on the small-characteristic boundary p ≤ |S| − 2 (Certificate C08).
Field & Place Set

p

Box L

Mode

m(A)

|A|

Exact E+ (A)/|A|2

Decimal

F2 , |S| = 3 {0, 1, ∞}
F2 , |S| = 3 {0, 1, ∞}
F2 , |S| = 3 {0, 1, ∞}
F4 , |S| = 4 {0, 1, ω, ∞}
F4 , |S| = 4 {0, 1, ω, ∞}
F4 , |S| = 4 {0, 1, ω, ∞}
F4 , |S| = 4 {0, 1, ω, ∞}
F9 , |S| = 5 {0, 1, 2, ω, ∞}

2
2
2
2
2
2
2
3

2
3
4
1
1
2
2
1

Monic
Monic
Monic
Monic
F×
4 ·A
Monic
F×
4 ·A
Monic

1
1
1
1
3
1
3
1

25
49
81
27
81
125
375
81

3,769/625
15,073/2,401
13,219/2,187
895/243
761/81
65,201/15,625
416,831/46,875
5,707/2,187

6.030
6.278
6.044
3.683
9.395
4.173
8.892
2.610

Figure 3: (a) Exact normalized additive energies E+ (A)/|A|2 across F2 (t) (|S| = 3), F4 (t)
(|S| = 4, p = |S| − 2), and F9 (t) (|S| = 5, p = |S| − 2; Certificate C08). (b) Decimal digit scale of
the universal all-characteristic ceiling Kall (|S|) vs. the large-characteristic ceiling K> (|S|) across
|S| = 3, . . . , 7 (Certificate C06).

6

Cryptographic Verification Ledger and Lean 4.36.0 Formalization

Every computational assertion in Theorems 1.1–1.4 is independently verified by three orthogonal
layers:
1. Zero-float exact-Q/Z certificate suite (verify cycle9 exact.py): Ten deterministic JSON certificates (C01–C10, Table 3) audited by Python’s ast module to contain
zero floating-point literals and zero ast.Div nodes (ast pure = True), anchored by the
manifest SHA-256 digest
60af7a41aabd64af1d3c41b27db7a9d16b1183c6b21709944bdd9fc32ca48a41.

2. Constructive Init-only Lean 4.36.0 formalization (AllCharSUnitExpansion.lean):
28 top-level declarations (16 public #print axioms-audited theorems, 9 private lemmas,
and 3 list-helper definitions), compiled via lean -DwarningAsError=true with no Mathlib
imports, zero sorryAx, zero Classical.choice, and zero ofReduceBool. It formalizes the
external-support degree ceiling, threshold vanishing, boundary ceiling 1, external-valuation
locking, all-characteristic (p ≥ 2) Z2 p-adic valuation rigidity, small-characteristic coset
finiteness p|S|−1 ≤ (|S| − 2)|S|−1 , list-induction Case-1 coset bound, all four universal
(2)
(2)
mod-2 polynomial identities on Sλcl , and exact constant comparisons (K3 = 297, K4 ∈
13


Table 3: Cryptographic certificate ledger (C01–C10, ast pure = True, 0 float literals, 0 ast.Div
nodes).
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

Universal external-support bound across F4 , F8 , F9 (|S| = 3..5, p = 2, 3)
Symbolic F2 [s] minor-GCD classification (195 = 13 + 160 + 22 + 0 on Sλcl )
(2)
Char-2 |S| = 4 exhaustive (F4 , F8 , F16 ) & K4 ∈ {26,025, 61,665}
(2)
Exact char-2 |S| = 3 (K3 = 297) & 224 F16 universal deg-2 checks
Exhaustive M0,5 (F9 ) char-3 boundary dichotomy (6 zero-ext vs. 15 ext)
Universal all-characteristic Kall (|S|) closed-form table (|S| = 3..7)
Subcase-3b external valuation locking over F4 (k = 0, 48/210 locked sols)
Exact boundary energy benchmarks (F2 |S| = 3, F4 |S| = 4, F9 |S| = 5)
Char-2 |S| = 5, 6 external spectra over F8 & derivative obstruction (2 < 3, 3 < 4)
Extended S ′′ p-adic rigidity (p = 2, 3, 5, r = 2..6) & AST zero-float audit

cfc1af96a6bfc58f
328763076b3dd92a
1903bf79f50dc5d6
1431d91c5d1817d1
13ecc974539b0a2f
da77ad41b958ddb1
f2b80b07972731bc
031e9925d4b66b9d
26a28886fcf1424e
0485e02f9ba73216

{26,025, 61,665}); the ambient polynomial/Wronskian ring steps are proved in full in
Sections 2–5 and backed by the exact-Q/Z certificates.
3. Adversarial pytest suite (test cycle9 adversarial.py): Independently verifies all 10
certificate digests, AST purity, Lean axiom hygiene, independent integer mod-2 identity
evaluations across 42 (s, t) pairs, exact F2 [s] bifurcation counts, M0,5 (F9 ) dichotomy, and
empirical boundary benchmarks (64 passing tests).

7

Open Problems
1. Exact all-field characteristic-2 classification at |S| = 5 and sharp derivativeobstruction bound. Theorem 1.4(b) shows that the characteristic-2 derivative obstruction
2 + C ′ C 2 = 0 strictly improves (1) at |S| = 5 (2 < 3) and |S| = 6 (3 < 4).
A′S A2ext + BS′ Bext
S ext
Determine the exact sharp maximum of deg(Aext Bext Cext ) at p = 2 for general |S| ≥ 5
(conjecturally |S| − 3 rather than ⌊(|S| − 2)/2⌋ + 2⌊(|S| − 3)/2⌋ ≈ 32 |S|).
2. Higher-genus curves C/k across all characteristics p ≥ 2. Combine our externalsupport closure method with global sections of Ω1C (S) of degree 2g − 2 + |S| on smooth
projective curves C/k of genus g ≥ 1 to prove unconditional all-characteristic quadratic
S-unit sumset expansion on arbitrary curves with sharp boundary p = 2g − 2 + |S|.
3. Sharp single-exponential asymptotics of Kall (|S|). In our universal bound (4), the
small-characteristic coset factor c(s, p)3 ≤ (|S| − 2)3s causes Kall (|S|) to grow superexponentially as |S|O(|S|) for |S| ≥ 5 (reaching 35 digits by |S| = 7 versus 24 digits for
K> (|S|), Table 1), yet at |S| = 3, 4 characteristic 2 actually achieves smaller constants
opt
than odd characteristic because M4 = 0. Does the true sharp constant Kall
(|S|) satisfy
opt
single-exponential growth Kall
(|S|) = c|S|+o(|S|) uniformly across all primes p ≥ 2?

References
[1] E. Bombieri, Counting points on curves over finite fields (d’après S. A. Stepanov), Séminaire
Bourbaki, Vol. 1972/73, Exp. No. 430, Lecture Notes in Math. 383, Springer, 1974, pp.
234–241.
[2] J. Bourgain, N. Katz, and T. Tao, A sum-product estimate in finite fields, and applications,
Geom. Funct. Anal. 14 (2004), 27–57.

14


[3] W. D. Brownawell and D. W. Masser, Vanishing sums in function fields, Math. Proc.
Cambridge Philos. Soc. 100 (1986), 427–434.
[4] M.-C. Chang, Factorization in generalized arithmetic progressions and applications to the
Erdős–Szemerédi sum-product problems, Geom. Funct. Anal. 13 (2003), 720–736.
[5] M.-C. Chang, Sum and product of different sets, Contrib. Discrete Math. 1 (2006), 47–56.
[6] H. Derksen and D. Masser, Linear equations over multiplicative groups, recurrences, and
mixing I, Proc. Lond. Math. Soc. (3) 104 (2012), 1045–1083.
[7] L. Eriksson, All-n packed symbolic powers of An−1 , harmonic cross-ratio planarity
and unconditional |S| = 4 quadratic S-unit sumset expansion, and a three-tier Tateunit rigidity hierarchy for generalized Fermat–Beal Frey curves, AIRR.SCIENCE record
ARR-2026-177ZK6PJKZ95XS1T (2026).
[8] L. Eriksson, Unconditional all-|S| positive-characteristic quadratic S-unit sumset expansion
with p-independent constants, sharp p > |S| − 2 threshold, and exact |S| = 3, 4, 5 planarity
laws, AIRR.SCIENCE record ARR-2026-5CEE5JW3P68KZV7B (2026).
[9] J.-H. Evertse, H. P. Schlickewei, and W. M. Schmidt, Linear equations in variables which
lie in a multiplicative group, Ann. of Math. (2) 155 (2002), 807–836.
[10] R. C. Mason, Diophantine Equations over Function Fields, London Math. Soc. Lecture
Note Ser. 96, Cambridge Univ. Press, 1984.
[11] O. Roche-Newton, M. Rudnev, and I. D. Shkredov, New sum-product type estimates over
finite fields, Adv. Math. 293 (2016), 589–605.
[12] M. Rudnev, On the number of incidences between points and planes in three dimensions,
Combinatorica 38 (2018), 219–254.
[13] I. D. Shkredov, Some new inequalities in additive combinatorics, Mosc. J. Comb. Number
Theory 3 (2013), 425–475.
[14] S. A. Stepanov, The number of points of a hyperelliptic curve over a finite prime field, Izv.
Akad. Nauk SSSR Ser. Mat. 33 (1969), 1171–1181.
[15] J. F. Voloch, The equation ax + by = 1 in characteristic p, J. Number Theory 73 (1998),
195–200.
[16] U. Zannier, Some remarks on the S-unit equation in function fields, Acta Arith. 64 (1993),
87–98.

15

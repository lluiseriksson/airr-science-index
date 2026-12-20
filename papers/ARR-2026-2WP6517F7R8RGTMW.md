# Sharp complementation thresholds in L¹

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2WP6517F7R8RGTMW/](https://airr.science/papers/ARR-2026-2WP6517F7R8RGTMW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2WP6517F7R8RGTMW/ARR-2026-2WP6517F7R8RGTMW-v1.pdf](https://airr.science/papers/ARR-2026-2WP6517F7R8RGTMW/ARR-2026-2WP6517F7R8RGTMW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2WP6517F7R8RGTMW` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Functional Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P008, Functional Analysis, Lean 4, exact rational verification
- **AIRR-RATING-1.4 Screening:** 7.80/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262wp6517f7r8rgtmw.v1](https://n2t.net/ark:/77985/a1arr20262wp6517f7r8rgtmw.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp complementation thresholds in L¹. AIRR.SCIENCE, ARR-2026-2WP6517F7R8RGTMW (v1). https://airr.science/papers/ARR-2026-2WP6517F7R8RGTMW/

```bibtex
@article{arr_2026_2wp6517f7r8rgtmw,
  author  = {Lluis Eriksson},
  title   = {{Sharp complementation thresholds in L¹}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2WP6517F7R8RGTMW (v1)},
  url     = {https://airr.science/papers/ARR-2026-2WP6517F7R8RGTMW/},
}
```

## Abstract

An isomorphic embedding between real L¹ spaces has complemented range if its distortion is less than 2. The corresponding complex threshold is /2. In both cases equality allows an uncomplemented copy of ₁ in ₁. We also determine the optimal uniform projection bound below the threshold. A comparison for two random phases controls a trace functional. For sharpness we use differences on finite abelian groups with a phase attached to each generator.

## Full Text

AIRR.SCIENCE · ARR-2026-2WP6517F7R8RGTMW v1 [Mathematics] 14 Dec 2026

Sharp complementation thresholds in L1
Lluis Eriksson
Abstract
An isomorphic embedding between real L1 spaces has complemented range if its distortion
is less than 2. The corresponding complex threshold is π/2. In both cases equality allows an
uncomplemented copy of ℓ1 in ℓ1 . We also determine the optimal uniform projection bound
below the threshold. A comparison for two random phases controls a trace functional. For
sharpness we use differences on finite abelian groups with a phase attached to each generator.

1

The question and the constants

For a nonzero isomorphic embedding T write D(T ) = ∥T ∥∥T −1 ∥, where the inverse acts on the
range. Write p(T ) for the infimum of the norms of bounded linear projections onto that range,
with value +∞ if there is none. Bourgain asks for the supremum of the numbers λ for which
D(T ) ≤ λ guarantees complementation for embeddings between L1 spaces [2, XXVII.6, Remark
3, question 1]. We use this formulation. The journal version [3, p. 141, Problem 3] prints the
opposite inequality D(T ) > λ. Taken literally this has no finite threshold. Adjoining one scalar
summand with arbitrarily large multiplier to an uncomplemented example increases distortion
without restoring complementation. Dor’s theorem [4] and the
√ discussion preceding Theorem II.3 of
[5] give the background, including the sufficient constants 2 and, for real scalars, 1.6.
Theorem 1. Fix the scalar field and set
(

c = cK =

1/2
2/π

K = R,
K = C.

For c < a ≤ 1, every embedding T of one L1 space into another with D(T ) ≤ 1/a admits a projection
of norm at most
1−c
K(a) =
.
a−c
In fact supD(T )≤1/a p(T ) = K(a) even if both spaces are finite dimensional with counting measure.
There is an embedding ℓ1 → ℓ1 with D(T ) = 1/c and uncomplemented range.
Thus the supremum in Bourgain’s question is 1/c, and it is not attained for the non-strict
condition. The upper bound for distortion at most D < 1/c reads D/(2 − D) over R and (π −
2)D/(π − 2D) over C. All finite ℓ1 norms below are sums. Expectations denote probability averages.

2

The projection estimate

Let ϵi be independent uniform signs in the real case and independent uniform points of the unit
circle in the complex case. For unit scalars u, v and distinct indices i, j,
E|ϵi u + ϵj v| = 2c.
1

(1)


For signs the two possible lengths are 0, 2, equally likely. For the circle the mean is that of 2|sin(t/2)|
over 0 ≤ t ≤ 2π.
Lemma 2. Let wi ≥ 0, W =
|ui | = 1,

i wi , and d ≥ 0 satisfy 2wi ≤ W + d for all i in a finite family. For

P

E

X

wi ϵi ui ≤ cW + (1 − c)d.

i

P

P

Proof. Put Z = i wi ϵi ui . Take η = Z/|Z| off Z = 0 and 0 otherwise. Then E|Z| = i wi bi ,
where bi = E Re(ηϵi ui ) ≤ 1. By (1), bi + bj ≤ 2c for i =
̸ j. If all bi ≤ c, we are done. Otherwise
P
some bi = c + t with 0 < t ≤ 1 − c, and every other coefficient is at most c − t. Hence j wj bj ≤
cW + t(2wi − W ) ≤ cW + (1 − c)d.
Proposition 3. Suppose T : ℓn1 → L1 (ν) satisfies a∥x∥1 ≤ ∥T x∥1 ≤ ∥x∥1 , with c < a ≤ 1. Then T
has a left inverse of norm at most K(a).
Proof. Write fi = T ei . For any scalar matrix A let Ai denote row i, ri = ∥Ai ∥∞ , and
YA (s) =

X

d(s) = ∥YA (s)∥∞ .

fi (s)Ai ,

i

At each point take wi = ri |fi (s)|. The reverse triangle inequality for the sup norm gives 2wi ≤
P
j wj +d(s) for every i. Lemma 2 with ui the phase of fi (s), arbitrary at zero, gives after integration
a

X

ri ≤ E∥T ((ri ϵi )i )∥1 ≤ c

i

X

ri ∥fi ∥1 + (1 − c)

Z

d dν.

i

The integrands have the integrable majorant i ri |fi | and are supported up to null sets on a σ-finite
set. Since ∥fi ∥1 ≤ 1,
X
|tr A| ≤
ri ≤ K(a)∥YA ∥L1 (ν;ℓn∞ ) .
(2)
P

i

Extend YA 7→ tr A by Hahn–Banach to a functional F on this Bochner space of norm at most
K(a). Set (Sg)j = F (gej ). Testing individual matrix entries gives (Sfi )j = 1i=j . Also ∥Sg∥1 =
sup∥z∥∞ ≤1 |F (gz)| ≤ K(a)∥g∥1 , as required.
Arbitrary domain measures. Normalize ∥T ∥ = 1 and put X = L1 (µ). Direct the finite
dimensional spans V of disjoint normalized indicators of sets of positive finite measure by inclusion.
Common refinement makes this a directed family and its union is dense in X. Proposition 3 gives
operators SV : L1 (ν) → V of norm at most K(a) with SV T |V = IV . Regard them as maps into
X ∗∗ . By weak-star compactness of the balls of radius K(a)∥g∥1 for each g and compactness of their
product, a subnet converges pointwise weak-star to a linear map S of norm at most K(a). Then
ST is the canonical embedding on the union of the V , hence on X.
There is a contractive retraction J : X ∗∗ → X by the Yosida–Hewitt decomposition [6, 1]. To see
that finite measures suffice here, take a maximal family of pairwise essentially disjoint finite positive
measure sets Eα . Any finite measure set meets only countably many in positive measure, and these
intersections exhaust it modulo null sets by maximality. Thus X is the ℓ1 -sum of Xα = L1 (Eα ).
P
For u ∈ X ∗∗ the bidual coordinate restrictions uα satisfy α ∥uα ∥ ≤ ∥u∥, by testing finitely many
almost norming functionals in X ∗ with phases adjusted. Applying the finite-measure retractions
coordinatewise gives J. Consequently T JS is the required projection.

2


3

A finite group with two properties

For real scalars let q = 2, ζ = −1. For complex scalars take an integer q ≥ 2 and ζ = exp(2πi/q).
Define
1
π
cq = cot .
q
2q
For q = 2 this equals 1/2, and cq → 2/π from below as q → ∞.
Lemma 4. For any scalars u, v,
q−1

1X
|u − ζ t v| ≥ cq (|u| + |v|).
q t=0
Proof. The real case follows from (|u − v| + |u + v|)/2 = max(|u|, |v|). For complex unit scalars the
P
mean is (2/q) q−1
j=0 |sin(s + jπ/q)| for some s. The sum is periodic in s with period h = π/q. For
0 ≤ s < h all sines are nonnegative and telescoping gives
q−1
X

sin(s + jh) =

j=0

cos(s − h/2)
∈ [cot(h/2), csc(h/2)].
sin(h/2)

For unit x, y and radii r, s ≥ 0, |rx − sy| = |sx − ry| by squaring. Adding the two vectors gives
(r + s)|x − y| ≤ 2|rx − sy|. Apply this term by term.
Fix an integer R ≥ 2 and 0 < ε < 1. We use the groups
G = (Z/qZ)n ,

H = G × Z/qZ,

N = |G|,

d = n2 .

A list hl = (sl , tl ) ∈ H, 1 ≤ l ≤ d, defines a word distance on H using steps ±hl .
Lemma 5. For all sufficiently large n one can choose the list so that
1. every nontrivial character χ of H satisfies Re d−1

l χ(hl ) ≤ ε,

P

2. no word of length at most 2R represents a nonzero element of {0} × Z/qZ.
Moreover ρ = (2d + 1)R /N can be made arbitrarily small.
Proof. Choose the hl independently and uniformly. Each nontrivial character has real part of
2
mean zero in [−1, 1]. For a variable Y with these properties, convexity gives EetY ≤ cosh t ≤ et /2 .
Markov’s inequality at t = ε and a union bound give failure probability at most q n+1 exp(−dε2 /2)
for the first condition. In particular that condition forces generation, since a proper subgroup has a
nontrivial annihilating character.
There are at most (2d + 1)2R words after padding with zero steps. For each fixed word collect the
integer coefficients of the generators modulo q. If they all vanish the word is zero in H. Otherwise
condition on all generators except one with nonzero coefficient m. Each coordinate of msl is uniform
on a subgroup of size q/ gcd(m, q) ≥ 2, independently. The probability of zero G-component is at
most 2−n . Thus the second failure probability is at most (2d + 1)2R 2−n . Both bounds and ρ tend
to zero.
Lemma 6. Write b = 1 − ε. For F : H → K the first condition of Lemma 5 implies
Eh,l |F (h) − F (h + hl )| ≥ b Eh,k |F (h) − F (k)|,
where h, k are independent uniform elements of H, and l is an independent uniform index.
3


Proof. For squared distances, Fourier expansion in the orthonormal character basis with probability
measure gives on the left
!
X
1X
2
b
2
|F (χ)| 1 − Re
χ(hl ) .
d l
χ̸=1
The independent mean square is 2 χ̸=1 |Fb (χ)|2 . This gives the assertion for indicators since their
distances equal their squared distances. Real distances are integrals of the indicator distances for
upper level sets. Complex distances are π/2 times the mean real distance after projection onto a
uniform direction, by Eθ |cos θ| = 2/π.
P

4

The blocks and their projection constants

Use a list from Lemma 5. On ℓ1 (G) define
(U v)x,l =

vx − ζ tl vx+sl
,
2d

M (v) =

1 X
E
|vx − ζ t vy |.
2N x,y∈G t∈Z/qZ

Translation invariance gives ∥U ∥ ≤ 1. Apply Lemma 6 to F (x, t) = ζ t vx . The left side is 2∥U v∥1 /N ,
and the independent mean on the right before multiplication by b is 2M (v)/N . Thus Lemma 4 gives
∥U v∥1 ≥ bM (v) ≥ bcq ∥v∥1 .

(3)

We will also need a bound with a constant close to one on small sets of coordinates. For a scalar
row w satisfying ∥w∥∞ ≤ 1 and ∥w∥1 ≤ ρN ,
M (v) ≥

X

wx vx − ρ∥v∥1 .

(4)

x

Indeed, for mx = |wx |, each integrand defining M (v) dominates (mx − my )(|vx | − |vy |) by the reverse
P
P
triangle inequality. Summing and dividing by 2N yields x mx |vx | − N −1 ( x mx )∥v∥1 , as desired.
Lemma 7. There is a matrix B indexed by G × G with diagonal 1, entries of modulus at most 1,
and at most ρN nonzero entries per row, for which
1
.
2dR
Proof. For each y ∈ G use the word distance in H and set
|(U B)(x,l),y | ≤

dist((x, t), (y, 0))
Fy (x, t) = 1 −
R


,
+

Bxy =

X

ζ −t Fy (x, t).

t∈Z/qZ

Two different points of a fiber over x have distance greater than 2R, by the second condition
of Lemma 5. Hence each sum has at most one nonzero term and Byy = 1. For fixed x, every
contributing y − x is the projection onto G of a word of length at most R. There are at most
(2d + 1)R such words.
Changing variables in the second sum gives
Bxy − ζ tl Bx+sl ,y =

X

ζ −t Fy (x, t) − Fy (x + sl , t + tl ) .


t

Whenever either term in a parenthesis is nonzero, (x, t) is within distance R of (y, 0), since the
distance is integral. Thus the entire right side involves at most one such t. The difference of the
two values on that edge has modulus at most 1/R. Dividing by 2d proves the claim.
4


Prescribing the lower norm. Fix c ≤ a ≤ 1, including the critical value. Put
δ=

a − bcq
,
1 − bcq

T v = (δv, (1 − δ)U v) ∈ ℓ1 (G) ⊕1 ℓ1 (G × {1, . . . , d}).

Here 0 < δ ≤ 1, and (3) gives a∥v∥1 ≤ ∥T v∥1 ≤ ∥v∥1 . Since M (v) ≤ ∥v∥1 , the estimate
∥T v∥1 ≥ bM (v) also holds.
Proposition 8. Every projection onto the range of this block has norm K satisfying
1 ρ
1≤K δ
+
b a
 


1−δ
+
.
2Ra


(5)

Proof. Given a projection P , write S = T −1 P . For each target coordinate e let v e be column e of
S. Then ∥T v e ∥1 ≤ K and ∥v e ∥1 ≤ K/a. Using ST = I and Lemma 7, we have
N = tr B = tr(ST B) =

XX
e

(T B)ey vye .

y

This pairing is bilinear over either field. For a coordinate x in the first summand, row x of T B is
δBx,· . By (4), its pairing with v x has modulus at most δ(K/b + ρK/a). There are N such terms.
For each of the N d remaining coordinates, the modulus is at most (1 − δ)K/(2dRa), by Lemma 7.
The triangle inequality followed by division by N gives (5).
Conclusion of Theorem 1. Take R → ∞, ε = 1/R, and use q = 2 in the real case and q = R
in the complex case. For each R choose n large enough for Lemma 5 and ρ ≤ 1/R. Then b → 1,
cq → c and δ → (a − c)/(1 − c). If a > c, the reciprocal of the bracket in (5) tends to K(a). The
upper bound from Section 2 proves the exact supremum.
At a = c the bracket tends to zero. The countable ℓ1 -sum of the blocks is an embedding of ℓ1
into ℓ1 with distortion at most 1/c. A bounded projection onto its range would give projections of
uniformly bounded norm on every block, by inclusion of the corresponding target summand followed
by the projection and coordinate restriction. This contradicts (5). Its distortion must therefore
equal 1/c by the upper bound.
□

References
[1] U. Bader, T. Gelander and N. Monod, A fixed point theorem for L1 spaces, Invent. Math. 189
(2012), 143–148.
[2] J. Bourgain, Complémentation de sous-espaces L1 dans les espaces L1 , Séminaire d’analyse
fonctionnelle, École Polytechnique (1979–1980), exposé 27, 1–7.
[3] J. Bourgain, A counterexample to a complementation problem, Compositio Math. 43 (1981),
133–144.
[4] L. E. Dor, On projections in L1 , Ann. of Math. 102 (1975), 463–474.
[5] G. Godefroy, N. J. Kalton and D. Li, Operators between subspaces and quotients of L1 , Indiana
Univ. Math. J. 49 (2000), 245–286.
[6] K. Yosida and E. Hewitt, Finitely additive measures, Trans. Amer. Math. Soc. 72 (1952), 46–66.

5

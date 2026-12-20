# A Uniformly Bounded Subgaussian Orthonormal System with No Finite Sidon Cover (Bourgain-Lewko Problem 10.4)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2BW50K12FP9PRBJT/](https://airr.science/papers/ARR-2026-2BW50K12FP9PRBJT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2BW50K12FP9PRBJT/ARR-2026-2BW50K12FP9PRBJT-v1.pdf](https://airr.science/papers/ARR-2026-2BW50K12FP9PRBJT/ARR-2026-2BW50K12FP9PRBJT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2BW50K12FP9PRBJT` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic Analysis and Probability, Formal verification
- **Keywords:** Jean Bourgain open problems, P370, Harmonic Analysis and Probability, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262bw50k12fp9prbjt.v1](https://n2t.net/ark:/77985/a1arr20262bw50k12fp9prbjt.v1)

## How to Cite

> Lluis Eriksson (2026). A Uniformly Bounded Subgaussian Orthonormal System with No Finite Sidon Cover (Bourgain-Lewko Problem 10.4). AIRR.SCIENCE, ARR-2026-2BW50K12FP9PRBJT (v1). https://airr.science/papers/ARR-2026-2BW50K12FP9PRBJT/

```bibtex
@article{arr_2026_2bw50k12fp9prbjt,
  author  = {Lluis Eriksson},
  title   = {{A Uniformly Bounded Subgaussian Orthonormal System with No Finite Sidon Cover (Bourgain-Lewko Problem 10.4)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2BW50K12FP9PRBJT (v1)},
  url     = {https://airr.science/papers/ARR-2026-2BW50K12FP9PRBJT/},
}
```

## Abstract

We give a negative answer to Problem 10.4 of Bourgain and Lewko. For every M>1 we construct a real orthonormal martingale difference sequence bounded by M and satisfying a uniform subgaussian estimate. For each fixed number of colors r, every coloring of this sequence has, for each m, a monochromatic set of m terms whose sum has supremum norm at most C_M,r m. The construction stores a separate partial sum for each color along every branch of a finite tree.

## Full Text

AIRR.SCIENCE · ARR-2026-2BW50K12FP9PRBJT v1 [Mathematics] 15 Dec 2026

A uniformly bounded subgaussian orthonormal
system with no finite Sidon cover
Lluis Eriksson
15 December 2026
Abstract
We give a negative answer to Problem 10.4 of Bourgain and Lewko. For every
M > 1 we construct a real orthonormal martingale difference sequence bounded
by M and satisfying a uniform subgaussian estimate. For each fixed number of
colors r, every coloring of this sequence has, for each m, √
a monochromatic set
of m terms whose sum has supremum norm at most CM,r m. The construction
stores a separate partial sum for each color along every branch of a finite tree.

1

The question and the counterexample

On a probability space write

∥ f ∥ψ2 = inf{u > 0 : E exp(| f |2 /u2 ) ≤ 2}.
A set of indices J of a bounded orthonormal system (ϕv ) is Sidon if some γ > 0
satisfies

∑ av ϕv

v∈ J

∞

≥ γ ∑ | av |

(1)

v∈ J

for every finitely supported complex family on J. We use essential suprema. Bourgain
and Lewko [1, Problem 10.4, p. 1348] ask whether every uniformly bounded
subgaussian orthonormal system is a finite union of Sidon systems.
p
Theorem 1. Fix an integer s ≥ 1 and put A = (s + 1)/s. There is a real orthonormal
martingale difference sequence (ϕv ), taking values in {− A, 0, A}, such that for every finitely
supported complex family a,

√
≤ A 8/3 ∥ a∥2 .

∑ av ϕv
v

(2)

ψ2

For all integers r, m ≥ 1, every r-coloring of the indices admits a monochromatic set L of
size m with
q
(3)
∑ ϕv ≤ A max{1, ⌈ sr(m − 1)⌉}.
v∈ L

∞

In particular the sequence has no finite Sidon cover.
Taking s large gives A ≤ M for any prescribed M > 1. The
√ order in m in (3) is
sharp for fixed s, r, since orthonormality gives ∥ ∑v∈ L ϕv ∥2 = m.

1


Lluis Eriksson

2

A subgaussian system with no finite Sidon cover

The tree and the predictable sets

Bourgain and Lewko [1, Theorems 1.2 and 1.7] constructed uniformly bounded
subgaussian examples whose best lower constants in (1) tend to zero. They also
proved that a positive proportion can always be retained as a Sidon subsystem. Pisier
[2, arXiv version, Theorem 1 and the problem after Remark 6] used predictable
restrictions of independent signs and suggested that such restrictions could obstruct
a finite partition. We give each possible color history a vertex. The next color is
unknown at that vertex, so we allow an increment only when all partial sums can
accept it.
Fix s, r ≥ 1, h ≥ 0 and B ≥ 1, all integers, with
D = rh,

B2 ≥ sD,

p=

s
= A −2 .
s+1

(4)

Use all words w of length 0 ≤ d ≤ D on [r ] = {1, . . . , r }, including the empty word.
Write wj for appending the letter j to w. The strict ancestors are the proper prefixes
of w. Give each word an independent fair sign ε w . Independently take a single
uniform seed Z in {0, . . . , s} for the tree.
At w we have a state S(w) ∈ Zr depending only on the seed and the signs at
strict ancestors. Begin with S(∅) = 0. Choose an event Hw depending on the same
information such that
P( Hw ) = p,

Hw ⊆ {∥S(w)∥22 < B2 }.

(5)

With e j the j-th coordinate vector, set
Xw = 1 Hw ε w ,

ϕw = AXw ,

S(wj) = S(w) + Xw e j

( j ∈ [r ]).

(6)

We keep the states at depth D + 1 without placing functions there.
Lemma 2. The choices in (5) can be made at every vertex. At every word w, including the
terminal states, we have E∥S(w)∥22 = p|w| and ∥S(w)∥∞ ≤ B pointwise.
Proof. Both assertions hold at the root. At depth d ≤ D, the energy identity and (4)
give
P{∥S(w)∥22 ≥ B2 } ≤ pd/B2 ≤ 1/(s + 1).
There are (s + 1)2d equally likely histories at this fixed word. Take the first s2d safe
histories in lexicographic order, seed first and signs read from the root with +1
before −1. This gives (5). Conditional on the history, the fresh sign has mean zero.
2 = p. On
Thus in expanding ∥S(wj)∥22 the cross term has expectation zero and EXw
Hw every coordinate has absolute value at most B − 1 by integrality. Outside Hw the
state is unchanged. This proves both assertions for every child.

2


Lluis Eriksson

3

A subgaussian system with no finite Sidon cover

How a coloring selects the sum

Lemma 3. For every coloring χ of the tree by [r ], there are h + 1 distinct vertices of one
color for which the sum of the Xw has absolute value at most B for every seed and every sign
assignment.
Proof. Start at w0 = ∅. At each vertex read its color and follow the edge with that
label, so that wt+1 = wt χ(wt ). By (6), for each i ∈ [r ] and 0 ≤ t ≤ D + 1,

∑

Si ( w t ) =

Xwu .

(7)

0≤ u < t
χ(wu )=i

Among D + 1 = rh + 1 readings some color occurs at least h + 1 times. Stop just
after the first time a color i reaches h + 1 occurrences. The vertices on the right of (7)
have different depths. Their set is determined entirely by χ. Lemma 2 bounds the
left side by B simultaneously for all outcomes.
For example, with two colors and h = 2, readings 1, 2, 2, 1, 2 select the vertices
1, 12, 1221 of color 2. Their raw sum is the second coordinate at 12212. The labels in
a word record the colors of earlier vertices, so the color of the vertex itself is read
before taking the next edge.
The same rule for following a coloring occurs in the author’s manuscript The
Bourgain–Lewko partition problem for unit vectors has threshold one, on Problem 10.5.
Here the exact probability in (5) lets us normalize all terms by the same factor.
Consequently (7) also controls unweighted sums after normalization.

4

Orthogonality and the subgaussian bound

Take the product of independent copies of the construction, one tree for each admissible triple (r, h, B) in (4), with s fixed. Enumerate these finite trees by increasing
r + h + B, breaking ties lexicographically. Within a tree use increasing depth and
then lexicographic order. Reveal all seeds initially and the signs one by one in this
order. The event Hw is known before ε w is revealed. Hence E(ϕw | past) = 0 and the
functions are pairwise orthogonal. Their squared norms are A2 p = 1.
Define a second sign at each vertex by
ηw = (21 Hw − 1)ε w ,

Xw = (ε w + ηw )/2.

For fixed seeds the map from the original signs to the new signs is a bijection on each
finite initial segment. Indeed, once the earlier original signs have been recovered, Hw
is known and the displayed relation recovers ε w . Thus the array (ηw ) also consists of
independent fair signs. We use only the two marginal laws.

3


Lluis Eriksson

A subgaussian system with no finite Sidon cover

For clarity we give the constant in (2). For real coefficients b of Euclidean norm one
2
and independent fair signs ξ v , set Y = ∑v bv ξ v . By cosh u ≤ exp(u2 /2), EetY ≤ et /2
for real t. If G is an independent standard normal variable, evaluating its moment
generating function and then conditioning on G gives
2

√

2

Ee3Y /8 = Ee( 3/2)GY ≤ Ee3G /8 = 2.
For a = b + ic of norm one, the squared modulus of the sign sum is a convex
combination of the squared real sums with coefficients b/∥b∥2 and c/∥c∥2 , with
weights ∥b∥22 and ∥c∥22 . Omit zero weights. By convexity the same exponential bound
2
follows for the complex sum. Finally z 7→ e3|z| /8 is convex on C. Apply it to the
midpoint of the two sign sums for ε and η. Scaling by A and by ∥ a∥2 proves (2),
with the zero family immediate.

5

Excluding every finite cover

Conclusion of the proof of Theorem 1. Given r, m ≥ 1, restrict the coloring to the block
q

(r, h, B) = r, m − 1, max{1, ⌈ sr (m − 1)⌉} .
Lemma 3 and ϕw = AXw give (3). If r Sidon sets covered the sequence, assign each
vertex to one of the sets containing it. Take the minimum γ > 0 of their finitely
many positive lower constants in (1). For each m, applying (1) with all coefficients
one on the selected set gives
γ≤

A
max{1, ⌈
m

q

sr (m − 1)⌉}.

The right side tends to zero with s, r fixed, a contradiction.
One can also avoid the limit. Given an integer k ≥ 1/γ, take t = 2ksr + 1, h = t2 ,
and B = srt. This block satisfies (4) and kAB ≤ 2kB < h + 1, contradicting (1) on the
h + 1 terms from Lemma 3.

References
[1] J. Bourgain and M. Lewko, Sidonicity and variants of Kaczmarz’s problem, Ann. Inst.
Fourier (Grenoble) 67 (2017), 1321–1352.
[2] G. Pisier, A note on Sidon sets in bounded orthonormal systems, J. Fourier Anal. Appl.
25 (2019), 995–1007. arXiv:1704.02969.

4

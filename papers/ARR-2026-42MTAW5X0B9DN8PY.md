# Power Savings for Consecutive Modular Roots of Factored Order and Sharp Mean Discrepancy over Generators

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-42MTAW5X0B9DN8PY/](https://airr.science/papers/ARR-2026-42MTAW5X0B9DN8PY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-42MTAW5X0B9DN8PY/ARR-2026-42MTAW5X0B9DN8PY-v1.pdf](https://airr.science/papers/ARR-2026-42MTAW5X0B9DN8PY/ARR-2026-42MTAW5X0B9DN8PY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-42MTAW5X0B9DN8PY` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Formal verification
- **Keywords:** Jean Bourgain open problems, P215, Number Theory, Lean 4, exact rational verification
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202642mtaw5x0b9dn8py.v1](https://n2t.net/ark:/77985/a1arr202642mtaw5x0b9dn8py.v1)

## How to Cite

> Lluis Eriksson (2026). Power Savings for Consecutive Modular Roots of Factored Order and Sharp Mean Discrepancy over Generators. AIRR.SCIENCE, ARR-2026-42MTAW5X0B9DN8PY (v1). https://airr.science/papers/ARR-2026-42MTAW5X0B9DN8PY/

```bibtex
@article{arr_2026_42mtaw5x0b9dn8py,
  author  = {Lluis Eriksson},
  title   = {{Power Savings for Consecutive Modular Roots of Factored Order and Sharp Mean Discrepancy over Generators}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-42MTAW5X0B9DN8PY (v1)},
  url     = {https://airr.science/papers/ARR-2026-42MTAW5X0B9DN8PY/},
}
```

## Abstract

Let have order t modulo a prime p. For s 2 consecutive roots ^1/(n+j), we obtain a power saving for every nonzero frequency and every base if t has a large square divisor or splits into 2s-1 large factors. The factors need not be coprime. A diagonal expansion argument treats squarefree orders. For every t p^, including prime t, we prove that the mean normalized star discrepancy over bases of exact order t has order L^-1/2 for short windows with L admissible starts. We also obtain a complex Gaussian limit for short sums. The uniform bound for an arbitrary prescribed base of large prime order remains open.

## Full Text

AIRR.SCIENCE · ARR-2026-42MTAW5X0B9DN8PY v1 [Mathematics] 14 Dec 2026

Number theory

/

Research note

/

P215

Power savings for consecutive modular roots
of factored order and sharp mean discrepancy
over generators
Lluis Eriksson
Abstract
Let θ have order t modulo a prime p. For s ≥ 2 consecutive roots θ1/(n+j) , we obtain a power
saving for every nonzero frequency and every base if t has a large square divisor or splits into
2s − 1 large factors. The factors need not be coprime. A diagonal expansion argument treats
squarefree orders. For every t ≥ pε , including prime t, we prove that the mean normalized star
discrepancy over bases of exact order t has order L−1/2 for short windows with L admissible
starts. We also obtain a complex Gaussian limit for short sums. The uniform bound for an
arbitrary prescribed base of large prime order remains open.

1

The question and the bounds

Write em (z) = exp(2πiz/m). Fix s ≥ 2 and let t | p − 1. For an interval I of at most t consecutive
integers put
At (I) = {n ∈ I : gcd(n + j, t) = 1 (1 ≤ j ≤ s)},
L = |At (I)|.
For ordp (θ) = t and n ∈ At (I) put
−1 mod t

Xθ (n) = (θ(n+j)

)sj=1 ∈ Fsp ,

Sθ (a, I) =

X

ep (a · Xθ (n)).

n∈At (I)

Bourgain and Shparlinski [2, Section 5, p. 90] ask for bounds on these sums. We read the shift
in their displayed exponent as j, in accordance with the consecutive terms specified in their text.
Theorem 4 and Corollary 5 there treat one denominator.
Theorem 1 (Uniform estimate for factored orders). Fix η > 0. Suppose either
1. d2 | t for some d ≥ pη , or
2. t = d1 · · · d2s−1 with every di ≥ pη .
There exists δ = δ(s, η) > 0 such that, uniformly for every θ of exact order t, 0 ̸= a ∈ Fsp , b ∈ Z
and I,
et (bn)ep (a · Xθ (n)) ≪s,η tp−δ .

X
n∈At (I)

For n ∈ At (I) let Yn = Xθ (n)/p ∈ [0, 1)s , using least nonnegative representatives. For any
ordered list J of admissible starts define its unnormalized star discrepancy by
D(J) = sup

X

u∈[0,1]s n∈J

1[0,u) (Yn ) − |J|

s
Y
j=1

1

uj ,

[0, u) =

s
Y

[0, uj ).

j=1


Lluis Eriksson

Consecutive modular roots

Let Dmax (J) be the maximum of D over all prefixes, including J. Dependence on θ is understood.
Write Eθ for the uniform mean over the φ(t) generators of the subgroup of order t.
Theorem 2 (Sharp discrepancy in short windows). For fixed 0 < ε < 1 there is c = c(s, ε) > 0
such that whenever t ≥ pε , |I| ≤ pc and J is any fixed list of H ≥ 1 distinct elements of At (I), one
has, for all sufficiently large p,
√
√
H ≪s,ε Eθ D(J) ≤ ∥Dmax (J)∥L4 (θ) ≪s,ε H.
In particular the mean, root mean square and fourth mean of D(At (I))/L are all comparable to
L−1/2 when L > 0.
Theorem 3 (Short sums over generators). Fix 0 < ε < 1. Suppose t ≥ pε and a ̸= 0. For
fixed nonnegative integers u, v with u + v > 0 and |I| ≤ pε/4 , write S = Sθ (a, I). There is
κ = κ(s, ε, u + v) > 0 such that
v

Eθ S u S = Du,v (L) + Os,ε,u+v Lu+v p−κ ,


where Du,v counts pairs of ordered tuples of lengths u, v from an L-element set having identical
2
−κ
multisets. In particular
If |I| = po(1)
√ Eθ |S| = L+O(L(L−1)p ) for the second-moment exponent.
2
−1
−|z|
and L → ∞, then S/ L converges in law to the complex Gaussian of density π e
, even for
a = a(p) ̸= 0.
The constants in all three theorems are uniform in the position of I. The list and frequencies in
the averaged theorems are fixed before sampling θ. We claim no optimality for 2s − 1 or for the
power-saving exponents.
Admissibility. If a prime q ≤ s divides t, there are no admissible starts. Otherwise, writing
N = |I| and ω(t) for the number of distinct prime factors, inclusion and exclusion give
L=N

Y

(1 − s/q) + O (s + 1)ω(t) ,


(1)

q|t

where q runs over primes. Indeed each prime excludes s distinct classes, and each intersection for
a chosen set of primes costs at most one in the interval count per choice of classes. The product is
≥ (s + 1)−ω(t) . We use the elementary bounds C ω(t) , τ (t) ≤ po(1) for fixed C ≥ 1 and t ≤ p. For
example, for each ρ > 0, both C and e + 1 are at most q ρe for e ≥ 1 and all sufficiently large q.
The finitely many smaller primes cost a constant depending on ρ, C.

2

Fourier input and sampling generators

We use Bourgain’s sparse polynomial estimate [1] in the form of [2, Lemma 1]. For fixed r and
α > 0, if g1 , . . . , gr ∈ F∗p and all gi and gi /gj for i ̸= j have order at least pα , then
Ek mod p−1 ep

r
X

!

ci gik

≪r,α p−γ(r,α) ,

ci ∈ F∗p ,

(2)

i=1

with γ(r, α) > 0. The average may equally be taken over any common period dividing p − 1. We
always delete zero coefficients first.
2


Lluis Eriksson

Consecutive modular roots

Lemma 4. Suppose t ≥ pε , and x1 , . . . , xr are distinct integers coprime to t in a range of diameter
at most 2pε/4 . For every nonzero c ∈ Frp ,
Eθ ep

r
X

!

ci θ

1/xi

≪r,ε p−κ

i=1

for some κ > 0. The probability that the r normalized values belong to any given product of
′
intervals differs from its volume by Or,ε (p−κ ) for some κ′ > 0.
Proof. Fix g of order t and put gi = g 1/xi . The order of gi /gj equals t/ gcd(t, xi − xj ) since
P
multiplication by xi xj is invertible modulo t. Write θ = g k and insert 1(k,t)=1 = d|(k,t) µ(d). For
d | t with d ≤ pε/4 , the bases gid and their pairwise ratios have order at least pε/2 /2. Apply (2)
with α = ε/3 to k = dℓ over ℓ mod t/d. The other divisors contribute at most tτ (t)p−ε/4 before
normalization. Since t/φ(t) ≤ 2ω(t) , division by φ(t) proves the first assertion.
For an interval in [0, 1) the indicator on the p-grid has normalized Fourier coefficients bounded by
1 at zero and by 1/(2|h|) for 0 < |h| ≤ p/2, by a geometric sum. Their absolute sum is O(log(2p)).
Multiply the r expansions. The zero term differs from volume by Or (1/p), and the first assertion
bounds the other terms with a loss of Or (logr (2p)). Decrease the exponent.
Proof of Theorem 3. Expand the moment. For a pair of tuples let dn be the multiplicity in the
P
first minus that in the second. The coefficient of the root with denominator x is n+j=x dn aj in Fp .
If some dn =
̸ 0, let n0 be the first such index and let j0 be the first nonzero coefficient index. At
x = n0 + j0 the coefficient is exactly dn0 aj0 =
̸ 0 for p > u + v. This argument includes overlapping
windows. All surviving denominators are units and their diameter is at most |I|+s ≤ 2pε/4 . Lemma
4 with at most s(u + v) terms gives the desired bound for each of the Lu+v − Du,v off-diagonal pairs.
Every diagonal pair contributes one. Finally Du,v = 0 for u ̸= v and Du,u = u!Lu + Ou (Lu−1 ) for
u ≥ 1, by separating tuples with repeated entries. After normalization the mixed moments tend
to the stated Gaussian moments. They determine the law since the two real coordinates have an
everywhere finite moment generating function. The method of moments gives the conclusion.

3

A maximal discrepancy estimate without a logarithmic loss

Proof of Theorem 2. For a fixed list J, begin with the discrepancy of the entire list. Split it
into at most s sublists according to the starting index modulo s. Within a sublist the sets of s
denominators for different starts are disjoint. Let B be any box of volume w, let m be a sublist
length, and put Zn = 1B (Yn ) − w.
For a product of four Zn , its expectation differs by O(p−β ) from that for independent uniform
points by Lemma 4, with β > 0 depending only on s, ε. Indeed, expand the product, remove
repeated indicators by idempotence, and use at most 4s distinct denominators. In the independent
model a singleton index forces expectation zero. Four equal indices contribute at most w since
|Zn | ≤ 1 and EZn2 = w(1 − w). Two pairs contribute at most w2 . The three pairings thus give
4

Eθ

X

Zn

≤ mw + 3m2 w2 + O(m4 p−β ).

(3)

n in sublist

Take m ≥ 1, h = ⌈log2 (2m)⌉, and for each k ∈ {0,P. . . , h}s consider all dyadic cells of side
lengths 2−kj . There are 1/w such cells, where w = 2− kj . Choose c > 0 smaller than ε/4 and
3


Lluis Eriksson

Consecutive modular roots

β/(s + 4). Then m4 p−β /w ≪s 1 since 2h ≤ 4m. Bounding the fourth power of the maximum by
the sum of fourth powers, (3) gives
max

B at k

X

≪s,ε m1/4 +

Zn

√

m 2−

P

kj /4

.

L4 (θ)

Each anchored box on the mesh 2−h is a disjoint union of at most one cell per multi-index k, by
the binary expansions of its endpoints (including the whole interval at level zero). Bracketing any
other box by rounding every endpoint down and up costs at most sm2−h in the discrepancy, by
monotonicity of the counts. Minkowski’s inequality and the geometric series now give the bound
√
√ 
Os,ε 1 + m1/4 (h + 1)s + m = Os,ε ( m).
Summing over the residue classes proves ∥D(J)∥4 ≪s,ε

√

H by Cauchy–Schwarz.

For the prefix maximum, pad the list to a power of two P < 2H with empty slots. At depth l
the 2l dyadic sublists each have at most
P 2−l entries. The fourth norm of their largest discrepancy
√
is at most O((2l (P 2−l )2 )1/4 ) = O( P 2−l/4 ). A prefix uses at most one such block per depth, so
summation proves the maximal bound.
For the lower bound apply the second-moment proof to the first coordinate on J. That proof
used only the diameter of the window and the number of selected starts. Decreasing c below half its
P
saving exponent yields Eθ | n∈J ep (Xθ (n)1 )|2 ≥ H/2. Integration by parts in the first coordinate
bounds the modulus by 2πD(J), since the uniform integral is zero and the distribution function
√
1/3
2/3
error is bounded by D(J). Hence ∥D(J)∥2 ≫ H. The inequality ∥D∥2 ≤ ∥D∥1 ∥D∥4 finishes
the proof.
Corollary 5 (Typical generators for unrestricted large orders). Fix 0 < ε < 1, λ > 0, t ≥ pε and
suppose every prime divisor of t exceeds s. Fix a starting point M . Outside a proportion O(p−ρ )
of the generators, simultaneously for pλ ≤ N ≤ t, the normalized discrepancy on At ((M, M + N ])
is O(p−ρ ) for some ρ > 0 depending only on s, ε, λ. Moreover there is ρ′ > 0 such that outside a
′
′
proportion O(p−ρ ) the same conclusion with ρ′ holds for all starting points and tp−ρ ≤ N ≤ t.
Proof. Choose 0 < α < min(c, λ, ε)/2 and R = ⌊pα ⌋. Partition a raw interval of length U ≥ R
into consecutive blocks of length at most R. By Theorem 2 and the triangle
√ inequality the fourth
norm of the maximal unnormalized discrepancy of its prefixes is O(U/ R), also allowing empty
blocks. Apply Markov’s inequality at U R−1/4 for dyadic U up to t (including t). The exceptional
proportion is O(R−1 log(2t)). For N ≥ pλ , take N ≤ U ≤ 2N and use (1). For the second assertion
use only U = t and one fixed period. Every cyclic interval is a union of at most two differences of
prefixes. Thus its discrepancy is O(tR−1/4 ) on the same good event for that period. Equation (1)
gives both assertions, for example with ρ = ρ′ = α/16.

4

Diagonal expansion over a prime field

For vectors in Fkp , multiplication and inversion are coordinatewise, with 0−1 = 0 just in this vector
calculus. Write πi for the ith projection and zA = {za : a ∈ A}. Bold 0, 1 denote the constant
vectors.

4


Lluis Eriksson

Consecutive modular roots

Lemma 6 (Finite diagonal obstruction). Let A ⊂ Fkp be nonempty and T ⊂ Fkp contain 0, 1.
Suppose
|A − zA| ≤ K|A|

(z ∈ T ),

m

|πi T |2 ≥ p,

zi ̸= zj for some z ∈ T.

Here K ≥ 1 and m ≥ 0 is an integer. Define K0 = K, Kl+1 = (3Kl )3 . Then
min |πa A|2 ≤ K6m+2 |A|.
a

Proof. Let T0 = T . At each step retain previous elements and adjoin sums, differences, products
and inverses of elements at the preceding step. For B = πi Tl , consider R = {(a − b)/(c − d) :
a, b, c, d ∈ B, c ̸= d}. Then R ⊂ πi Tl+3 . If R =
̸ Fp , it contains an r with r + 1 ∈
/ R, since 0 ∈ R
and 1 generates the additive group. The map (x, y) 7→ x + (r + 1)y is injective on B 2 since a
collision with distinct second entries gives r + 1 ∈ R. Its image lies in πi Tl+6 . Thus πi Tl+6 is full
or has at least |B|2 elements. Iteration gives πi T6m = Fp .
There must be a vector z ∈ T6m+2 with zi = 0 and zj =
̸ 0. Otherwise equal ith entries at level
6m + 1 force equal jth entries by subtraction. Representatives at level 6m then assign to each
u ∈ Fp a well-defined value f (u) in coordinate j. We have f (0) = 0 and f (u + 1) = f (u) + 1 by
adding 1. So f (u) = u throughout the prime field, contrary to the separation in T .
Call a vector mixed if it has both a zero and a nonzero entry. Whenever za = 0, zb ̸= 0, one has
|A − zA| ≥ |πa A| |πb A|.

(4)

Indeed, fix one representative x ∈ A per ath entry. For this x the differences x − zy have that
same ath entry and at least |πb A| distinct bth entries.
It remains to propagate |A − zA| ≤ Kl |A| through the first level containing a mixed vector.
Before that level every vector is zero or invertible. For invertible x the inverse bound is immediate
by scaling. For products use Ruzsa’s triangle inequality
|A − xyA| |xA| ≤ |A − xA| |xyA − xA| ≤ Kl2 |A|2 .
A zero left factor gives the old zero vector. For sums and differences set B = A ∪ xA ∪ yA. Then
|A − B| ≤ 3Kl |A|, since 1 is available. The Plünnecke–Ruzsa inequality [4] gives |rB − qB| ≤
(3Kl )r+q |A| for nonnegative integers r, q (here multiples denote iterated sumsets). Use (r, q) = (1, 2)
for A − (x + y)A and (2, 1) for A − (x − y)A. This proves propagation. Apply (4) at the first mixed
level.

5

A product estimate for independent vectors

We give the combinatorial details since the dependence between coordinates in a single vector is
essential. Throughout this section p → ∞. An upper bound pa+o(1) permits a factor at most pξ
for each fixed ξ > 0 eventually. A lower bound pa−o(1) has the corresponding meaning. All such
estimates below are uniform over the choices retained at the step in question.
Lemma 7 (Dense graph of differences). In an abelian group let U, V have sizes at most p1+o(1) .
Suppose at least p2−o(1) pairs in U × V have difference in a set D of size at most p1+o(1) . There
are U ′ ⊂ U, V ′ ⊂ V of sizes at least p1−o(1) with |U ′ − V ′ | ≤ p1+o(1) .

5


Lluis Eriksson

Consecutive modular roots

Proof. Put N = max(|U |, |V |), pad both sides to N by isolated vertices, and draw an edge for
each such pair. The density σ is at least p−o(1) . Remove the edges at left vertices of degree below
σN/2. Call an ordered pair on the left bad if it has fewer than τ N common neighbors, where
τ = σ 5 /4096.
The neighborhood of a random right vertex has expected size at least σN/2, and the expected
number of bad pairs in it is at most τ N 2 . The probability of size at least σN/4 is at least σ/4.
Thus some such neighborhood contains at most 4τ N 2 /σ bad pairs. Discard its vertices with more
than σ 2 N/64 bad partners in it. At most σ 2 N/16 vertices are lost. The remaining set U ′ has
size at least σN/8 and sends at least σ 2 N 2 /16 edges. Take V ′ to be those with at least σ 2 N/32
neighbors in U ′ . Its size is at least σ 2 N/32.
For each x ∈ U ′ , y ∈ V ′ there are at least σ 2 τ N 2 /64 walks x, y1 , x1 , y along edges. For these
fixed endpoints, the triples (x − y1 , x1 − y1 , x1 − y) ∈ D3 determine the walk. Their alternating sum
determines x − y. Choosing one pair of endpoints per difference proves |U ′ − V ′ | ≤ 64|D|3 /(σ 2 τ N 2 ),
as required.
bW (ξ) = Eep (ξ · W ). Fix an integer r ≥ 1, β > 0 and
For a random vector W in Fkp write µ
o(1)
Dp ≥ 1 with Dp = p . Assume each random vector W used as a single factor takes values in
(F∗p )k and satisfies

max P(Wi = x) ≤ p−β ,

X

x

|Eep (uWi )|2r ≤ Dp ,

(5)

(i ̸= j).

(6)

u∈Fp

max P(Wi /Wj = x) ≤ p−β
x

Any product of independent such vectors retains these bounds by conditioning on all but one
factor, using Jensen’s inequality for the Fourier moment and the fact that nonzero scalings permute
frequencies.
Proposition 8 (Product estimate). Let W1 , . . . , Wh be independent factors as above and |wl (Wl )| ≤
1. For every a ∈ (F∗p )k ,
h
Y

E


wl (Wl ) ep a · (W1 · · · Wh )


≪ p−δ

l=1

for some δ > 0 if k = 1, h ≥ 2 or k ≥ 2, h ≥ 2k − 1. The bound is uniform for fixed k, r, β, (Dp ).
Proof. Condition away surplus factors, absorbing them into a. Let X = W1 . Write X ∗ for the sum
of r independent copies of X minus r further independent copies, with law ν. Fourier inversion
and (5) yield
sup P(Xi∗ = v) ≤ Dp /p for each i.
(7)
v

Denote the absolute value in the proposition by M . For k = 1 write Z = W2 . By Jensen in Z,
then expansion of the 2rth power and the triangle inequality on the X copies,
1/2



Dp X
bZ (ax)| ≤ 
bZ (ξ)|2 
M 2r ≤ Ex←ν |µ
|µ
p ξ
The last step is Parseval and the point mass bound.
6

≤ (Dp p−β )1/2 .


Lluis Eriksson

Consecutive modular roots

Suppose now that k ≥ 2, and use induction on dimension. Write Y = W2 and Z = W3 · · · W2k−1 ,
with 2k − 3 factors. There is a fixed integer R ≥ r for which
X

bZ (ξ)|2R ,
f (ξ) = |µ

f (ξ) ≤ p1+o(1) .

(8)

ξ∈Fkp

Indeed, restrict frequencies first to the first k − 1 coordinates. The origin contributes one, and
frequencies supported on a single coordinate cost at most (k − 1)Dp by (5), even when Z is just one
factor. For support size l ≥ 2 there are at least 2l − 1 factors, so the induction hypothesis on those
coordinates gives a power saving. Taking R large bounds the sum on this hyperplane by po(1) . For
the full sum, orthogonality gives pk times the probability that the signed sum of 2R independent
copies of Z is zero. It is at most pk times the probability that its first k − 1 coordinates vanish,
proving (8).
Assume the conclusion fails. Along a sequence of primes we may take M ≥ p−o(1) , by choosing
successive exponents tending to zero. As in the scalar case, take the 2rth power by Jensen in all
factors other than X. Their weights disappear. Expanding, taking absolute values after averaging
over those other factors, and using Jensen again, we get
bZ (aY x)|,
M 2r ≤ Ex←ν |EY µ

Ex←ν,Y f (aY x) ≥ M 4rR .

(9)

In particular the weights on the X copies can be discarded because their absolute values are at
most one. Absorb a into Y , which preserves the hypotheses.
Finding a common small set. Let b = Ex←ν,Y f (Y x) ≥ p−o(1) and put D0 = {ξ : f (ξ) ≥ b/2}.
Then |D0 | ≤ p1+o(1) and P(Y x ∈ D0 ) ≥ b/2. By Cauchy–Schwarz in x, two independent multipliers
both hit D0 with probability at least b2 /4. Fix one multiplier y∗ so that B = y∗−1 D0 satisfies
|B| ≤ p1+o(1) ,

Ex←ν,Y 1B (x)f (Y x) ≥ b3 /8.

Before conditioning, discard from B all atoms of original mass below b3 /(16|D0 |). This costs at most
b3 /16 in the last lower bound. Continue to write B for the reduced set. Thus ν(B) ≥ p−o(1) , and
every subset of B of size p1−o(1) has original mass at least p−o(1) . Let x now have the conditional
law on B. Each atom and every marginal atom has mass at most p−1+o(1) by (7).
From a large Fourier average to differences. The function f is the characteristic function
of the signed sum of 2R copies of Z. Thus, using independent copies Y ′ , x′ and Cauchy–Schwarz
in that signed sum,
Ef (Y x − Y ′ x′ ) ≥ |Ef (Y x)|2 ≥ p−o(1) .
More explicitly, the left side is the average, over the signed sum z, of |EY,x ep (z · Y x)|2 . Thresholding
at half this lower bound gives a set D of size ≤ p1+o(1) by (8), with P(Y x − Y ′ x′ ∈ D) ≥ p−o(1) . Fix
Y ′ = y0 by averaging. A set of y of probability at least p−o(1) satisfies Px,x′ (yx − y0 x′ ∈ D) ≥ p−o(1) ,
by another half-mean threshold. Since individual pairs have mass at most p−2+o(1) , Lemma 7
applied to yB, y0 B gives Uy , Vy ⊂ B of sizes ≥ p1−o(1) with
|yUy − y0 Vy | ≤ p1+o(1) .

7

(10)


Lluis Eriksson

Consecutive modular roots

Aligning the sets. Condition Y on the retained multipliers and fix one pair Uy , Vy for each.
Apply Cauchy–Schwarz to the expected indicator of Uy × Vy on B 2 . The expected intersection size
for two independent choices is at least (E|Uy × Vy |)2 /|B|2 ≥ p2−o(1) . Fix one choice y1 by averaging,
and retain a set Y of original probability ≥ p−o(1) on which both |Uy ∩ Uy1 |, |Vy ∩ Vy1 | ≥ p1−o(1) .
This follows by thresholding at half the mean and using the upper bound |B| for each intersection.
Put A = Uy1 . In the chain below, every adjacent difference has size at most p1+o(1) .
yA,

y(Uy ∩ A),

y0 (Vy ∩ Vy1 ),

y1 A.

For the first pair use |A − A| ≤ p1+o(1) , by Ruzsa’s triangle inequality through y0 Vy1 in (10) at y1
and scaling by y1−1 . The other two pairs follow from (10). Each intermediate set has size ≥ p1−o(1) .
Two applications of the triangle inequality and scaling by y1−1 give |A − zA| ≤ p1+o(1) for
T = {y/y1 : y ∈ Y} ∪ {0, 1},

z ∈ T.

The earlier removal of light atoms gives ν(A) ≥ p−o(1) . By (7) all projections of A have size
≥ p1−o(1) .
Finally |π1 T | ≥ pβ−o(1) by (5), and some z ∈ T has z1 ̸= z2 by (6). Lemma 6 applies with fixed
m such that 2m β > 1 and K = po(1) . It gives p2−o(1) ≤ p1+o(1) , a contradiction.

6

The uniform estimate

Proof of Theorem 1. We may assume all prime divisors of t exceed s. It suffices to bound complete
sums with the twist et (bn), since the finite Fourier expansion of the indicator of an interval modulo
t costs O(log(2t)) in absolute coefficient sum, as in Lemma 4. Such losses will be absorbed by
decreasing the saving exponent.
η
Pairwise coprime factors. Suppose first t = 2s−1
l=1 dl with pairwise coprime dl ≥ p . Let El
be the Chinese remainder idempotent equal to one modulo dl and zero modulo the other factors.
Put gl = θEl of order dl . On a uniform admissible residue n mod t the reductions ul = n mod dl
are independent uniform admissible residues. Reducing inverses gives

Q

Xθ (n) =

Y

Wl (ul ),

1/(u+j)

Wl (u)j = gl

,

et (bn) =

l

Y

et (bEl ul ).

l

Each vector determines u from just one coordinate, so these twists are permitted weights even
after projecting to the active coordinates of a.
Fix one factor d = dl . Its number of admissible residues is exactly d q|d (1 − s/q) ≥ d(s + 1)−ω(d) .
Each marginal is therefore dominated by (s + 1)ω(d) times the uniform law on the subgroup of
order d. For this uniform law the nonconstant Fourier coefficients are O(p−γ ) by (2) with one term.
Choose r so that 2rγ > 1. The sum of the 2rth powers of their moduli, including the constant
coefficient, is then O(1). For the actual law the same sum is at most O((s + 1)2rω(d) ) = po(1)
because orthogonality identifies it with p times the collision probability of two independent r-fold
sums, and domination applies to each of the 2r samples. This proves (5) for sufficiently small fixed
β with a uniform Dp .
Q

For i ̸= j, equality of the ratios at two residues u, v requires
(u + i)−1 − (u + j)−1 = (v + i)−1 − (v + j)−1
8

(mod d).


Lluis Eriksson

Consecutive modular roots

Since j − i is a unit, this is equivalent to d | (v − u)(v + u + i + j). For fixed u set e = gcd(d,
v − u).
√
Then v ≡ u (mod e) and v ≡ −u − i − j (mod d/e), allowing at most gcd(e, d/e) ≤ d residues
modulo d for each e | d. Thus a ratio atom has mass at most d−1/2 τ (d)(s + 1)ω(d) . One may
use β = η/3 for large p. Proposition 8 on the nonempty support of a proves cancellation for the
normalized complete sum. There are at most t admissible residues, which gives the required bound.
A large square divisor. Suppose d2 | t, d ≥ pη , and put h = t/d. Write n = u + hk, 0 ≤ u < h,
0 ≤ k < d. Since d | h, all primes of t divide h and admissibility depends only on u. Set
vj = (u + j)−1 mod t at admissible u. Since h2 = 0 (mod t),
(u + j + hk)−1 = vj − hkvj2

(mod t).

2

With g = θh , gj = g −vj and cj = aj θvj , the inner average, apart from a unit scalar, is


X
Fu = Ek mod d ed (bk)ep  cj g k  .
j

j

Each gj has order d, and
ordp (gi /gj ) = d/ gcd(d, (j − i)(2u + i + j)).
√
This follows by clearing the unit denominators in vi2 − vj2 . If the ratio has order below d, some
√
e | d greater than d divides (j − i)(2u + i + j). This linear congruence has at most 2|j − i|
solutions modulo e. Since e | h, at most Os (hτ (d)d−1/2 ) values of u are exceptional over all pairs.
For the other u, differencing removes the twist. More precisely,


X
|Fu |2 ≤ El mod d Ek mod d ep  cj (g l − 1)g k  .
j

j

j

For l ̸= 0 mod d every active coefficient remains nonzero. Apply (2) with α = η/2. The remaining
shift costs 1/d. This gives a power saving, also after allowing the exceptional u and summing the
h progressions.
Removing coprimality. For a factorization as in the second hypothesis let D = qe ∥t q ⌊e/2⌋ .
If D ≥ pη/6 the square argument applies with this smaller exponent. Otherwise the product of
all prime powers q e ∥ t with e ≥ 2 is at most D3 < pη/2 . Stripping these primes from the given
factors leaves pairwise coprime factors each at least pη/2 . Assign all the stripped powers to the
first factor. Apply the coprime argument with η/2.
Q

Corollary 9 (Joint distribution for every generator). Under the hypotheses of Theorem 1, with no
prime divisor of t at most s, there is σ = σ(s, η) > 0 such that for every θ of order t and every I
with tp−σ ≤ |I| ≤ t one has D(At (I))/L ≪s,η p−σ .
Proof. Expand the box indicator on the p-grid as in Lemma 4. Theorem 1 bounds the normalized
error by Os (p−1 + tp−δ logs (2p)/L). Use (1) and take 0 < σ < min(η, δ, 1)/4.

9


Lluis Eriksson

Consecutive modular roots

7

How often the factorization applies

For a prime p let ts (p) be the largest divisor of p − 1 with all prime factors greater than s. This is
the largest order permitting a full window of s consecutive invertible denominators.
Corollary 10. For every ζ > 0 there is η > 0 such that, for all sufficiently large X, at least a
proportion 1 − ζ of primes p ∈ [X, 2X] have the following property. Every t | ts (p) with t ≥ ts (p)p−η
satisfies the second hypothesis of Theorem 1 with parameter η.
Proof. For a uniformly chosen prime p ∈ [X, 2X], let Z count the primes q ∈ [X 2η , X 1/6 ] dividing
P
p − 1, with 0 < 2η < 1/6. Write M = q 1/(q − 1) over this range. The Bombieri–Vinogradov
theorem [3] gives
EZ = M + o(1),

E[Z(Z − 1)] =

1
+ o(1).
(q − 1)(r − 1)
q̸=r
X

Indeed, use the class 1 for moduli q, qr ≤ X 1/3 at the two endpoints, with multiplicity at most two
per modulus, and divide by the number of primes in the interval. The total error before division is
O(X/(log X)3 ), and the prime number theorem handles the main factor. By Mertens’ theorem
M = log(1/(12η)) + o(1), so Var Z ≤ M + o(1). Take η small enough that Chebyshev’s inequality
gives P(Z < 2s − 1) < ζ for large X. Each counted prime exceeds both s and pη , so it must divide
every t in the statement since the missing quotient is at most pη . Assign a different such prime to
each of the 2s − 1 factors, and distribute the remainder.
Scope. The exponent in this last application depends on the allowed exceptional proportion.
Theorem 1 gives no estimate for a prescribed generator of large prime order. Theorems 2 and 3
apply to that order after averaging over generators. They do not rule out an exceptional generator.
This is a partial answer to the question of [2].

References
[1] J. Bourgain, Mordell’s exponential sum estimate revisited, J. Amer. Math. Soc. 18 (2005),
477–499. Journal link.
[2] J. Bourgain and I. E. Shparlinski, Distribution of consecutive modular roots of an integer, Acta
Arith. 134 (2008), 83–91. Full text.
[3] E. Bombieri, On the large sieve, Mathematika 12 (1965), 201–225. See also the prime-counting
formulation of the Bombieri–Vinogradov theorem.
[4] G. Petridis, New proofs of Plünnecke-type estimates for product sets in groups, Combinatorica
32 (2012), 721–733. Preprint.

10

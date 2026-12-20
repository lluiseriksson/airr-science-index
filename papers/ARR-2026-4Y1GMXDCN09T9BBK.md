# The block threshold for packing layered permutations

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4Y1GMXDCN09T9BBK/](https://airr.science/papers/ARR-2026-4Y1GMXDCN09T9BBK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4Y1GMXDCN09T9BBK/ARR-2026-4Y1GMXDCN09T9BBK-v1.pdf](https://airr.science/papers/ARR-2026-4Y1GMXDCN09T9BBK/ARR-2026-4Y1GMXDCN09T9BBK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4Y1GMXDCN09T9BBK` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave21
- **AIRR-RATING-1.4 Screening:** 7.60/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264y1gmxdcn09t9bbk.v1](https://n2t.net/ark:/77985/a1arr20264y1gmxdcn09t9bbk.v1)

## How to Cite

> Lluis Eriksson (2026). The block threshold for packing layered permutations. AIRR.SCIENCE, ARR-2026-4Y1GMXDCN09T9BBK (v1). https://airr.science/papers/ARR-2026-4Y1GMXDCN09T9BBK/

```bibtex
@article{arr_2026_4y1gmxdcn09t9bbk,
  author  = {Lluis Eriksson},
  title   = {{The block threshold for packing layered permutations}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4Y1GMXDCN09T9BBK (v1)},
  url     = {https://airr.science/papers/ARR-2026-4Y1GMXDCN09T9BBK/},
}
```

## Abstract

A layered permutation is an increasing sequence of decreasing layers. Group each run of singleton layers into one increasing block. We prove the block conjecture of Bastos and Coregliano. If the shortest block has length and there are fewer than 2^ layers, expanding the blocks in their original proportions gives the packing density. We classify the finite maximizers for all sufficiently large orders and determine the order of the loss at the next distinct count. The universal threshold for the density formula is asymptotic to ^. When the layer count is asymptotic to c ^, the largest ratio to the formula tends to _j 0 c^j/j!. The proof bounds a symmetric polynomial for each increasing block and then randomly selects candidate layers. All the upper bounds apply to induced copies in arbitrary posets.

## Full Text

AIRR.SCIENCE · ARR-2026-4Y1GMXDCN09T9BBK v1 [Mathematics] 20 Dec 2026

The block threshold for packing
layered permutations
Lluis Eriksson
Abstract
A layered permutation is an increasing sequence of decreasing layers. Group each run
of singleton layers into one increasing block. We prove the block conjecture of Bastos and
Coregliano. If the shortest block has length ℓ and there are fewer than 2ℓ layers, expanding
the blocks in their original proportions gives the packing density. We classify the finite
maximizers for all sufficiently large orders and determine the order of the loss at the next
distinct count. The universal threshold for the density formula is asymptotic to eℓ . When the
layer count is asymptotic to ceℓ , the largest ratio to the formula tends to maxj≥0 cj /j!. The
proof bounds a symmetric polynomial for each increasing block and then randomly selects
candidate layers. All the upper bounds apply to induced copies in arbitrary posets.

1

A conjecture about blocks

The packing density p(σ) of a permutation of length m is the limit, as n tends to infinity, of the
largest fraction of m element subsets of positions in a permutation of length n that induce σ.
Deleting a random position shows that the maxima decrease weakly. In a layered permutation
every entry of an earlier layer is smaller than every entry of a later one. The layers are decreasing
and their positive lengths specify the permutation. A block is a layer of length at least two or a
b for the latter, of length a.
maximal run of singleton layers. Write a
Let k count layers and b count blocks. Write ti for the length of block i, retaining the type
separately. A template replaces each block by a block of the same type with a new length ni ≥ ti .
Set
b
ttii
m! Y
B(σ) = m
.
(1)
m i=1 ti !
Bastos and Coregliano [2, Conjecture 4.3] ask whether k + 1 ≤ 2ℓ and ti ≥ ℓ for an integer ℓ ≥ 1
suffice for a sequence of layered hosts with just b blocks to attain the limiting optimum.
Theorem 1. Under these hypotheses p(σ) = B(σ). Templates with ni = qti , for positive integers
q tending to infinity, attain the limit. The result also holds for the induced density of the
corresponding order in all finite posets.
For a permutation, order its points by strict increase in both coordinates. The order of a
layered pattern is an ordinal sum of antichains, with one antichain per layer. Its induced copies
recover exactly the desired subsets in a permutation since successive antichains must increase
in both coordinates.
A hat thus denotes a chain in an ordinal sum. In any template there are

Q
precisely i ntii copies. Each nonsingleton layer needs its own host antichain, in order, and this
fixes every intervening chain. This proves the claimed lower bound.

For example b
3, 3, b
3 has seven layers. Doubling each block gives the right hand diagram. The
limiting density is 1680/39 . The difficulty is that another host may supply the middle layer in
many ways. A layer passed over can still contribute one point to an increasing block.
1


Theorem 2. Under the hypotheses of Theorem 1, fix σ with m ≥ 2. For all sufficiently large n,
the maximum count in permutations and in posets is
Mn = P max

b
Y

ni =n, ni ≥ti i=1

!

ni
.
ti

(2)

All maximizers are precisely the maximizing templates, up to isomorphism for orders. Start with
ni = ti and repeatedly increase an index maximizing (ni + 1)/(ni + 1 − ti ). All ties are allowed.
The gap from Mn to the next distinct count in either class is Θσ (nm−2 ), except for 1243 and its
reverse complement 2134, where the gap is Θ(n).
n−2
For m = 1 all hosts maximize. If b = 1 and m ≥ 2, a single defective pair costs at least m−2
copies, attained by changing just one adjacent pair in the monotone host. Henceforth we may
omit these simple cases.


Theorem 3. For ℓ ≥ 2 let Rℓ (k) be the supremum of p(σ)/B(σ) over layered patterns with k
layers and every block of length at least ℓ. Let Kℓ be the largest integer through which all these
ratios are one. As ℓ → ∞,
Kℓ ∼ eℓ ,

cj
j≥0 j!

Rℓ (k) −→ max

if ke−ℓ → c ∈ [0, ∞).

Here the term for j = 0 is one. If ke−ℓ → ∞, then log Rℓ (k) ∼ ke−ℓ .
Context. Price [4] introduced the polynomial optimization for layered patterns. The host
reduction is due to Stromquist, see [1, Theorem 2.2]. For patterns without singleton layers Hästö
[3, Theorem 1.2] proved the binary threshold. His Lemma 3.5 and the discussion on page 9
identify the possible improvement suggested by equal layers. We give an exact comparison in this
case in Section 5. Albert et al. [1, Proposition 2.4] determined the optimal form for 1243. Warren
2, d. Bastos and Coregliano [2, Theorem 1.4 and Corollary
[5] treated two blocks, including b
2.11] proved the formula with one increasing block of minimum block length, allowing it in any
position by rearrangement and reversal. The conjecture permits several such blocks and arbitrary
relative lengths. Rearrangement alone can pool different increasing blocks and change (1). We
keep the gaps separate. Conjecture 4.6 of [2] is outside our scope.

2

A normalized count

Here is a version of the symmetrization that will also control the second largest count. Two points
of a poset are twins if they have the same strict predecessors and successors. For incomparable
u, v, replacing v by a twin of u preserves every copy containing both as a set of labels. Indeed
the two points are twins inside such a copy. Let Lu , Lv count copies containing just the indicated
one of the pair. Clone the point with larger L, gaining at least |Lu − Lv |, plus every new copy
containing both. If tied, clone from the larger twin class. Only apply this rule to incomparable
points that are not twins. At unchanged count the sum of squares of class sizes increases. One
point moves from a class to a weakly larger class, and none of the remaining classes splits. The
process terminates, and then the classes form a linear order of antichains. Consequently a layered
optimum exists, also for the unrestricted poset problem. This proof will let us work backwards
through the final change of a nearly optimal order.
Write the pattern as decreasing layers d1 , . . . , dr ≥ 2 separated and flanked by r + 1 gaps
P
of lengths a0 , . . . , ar . Each positive gap is an increasing block. Thus k = r + ai and
P
P
m = di + ai . We take r ≥ 1. Give the layers of a finite host masses xi ≥ 0 summing to one,
and put yi = mxi . For d > 0 and integers a ≥ 0 define


fd (y) = ed−y (y/d)d ,



X
a!
Ga (Y ) =
exp −
y  ea (Y ),
a
(a/e)
y∈Y

2


where ea is the elementary symmetric polynomial in the list, e0 = 1 and 00 = 1. For a choice I
of r ordered indices i1 < · · · < ir let Yj list all unchosen yi in gap j. Then
r
r
XY
Y
p(σ)
= sup
Gaj (Yj ).
fdh (yih )
B(σ)
x
j=0
I h=1

(3)

Indeed, for host sizes Ni replace each factor Ndi by Nid /d! and multiply the count by m!/nm .
A singleton uses one point from one distinct layer, giving exactly ea in each gap. Division by
(1) gives the right side
at xi = Ni /n, since the exponential factors cancel. This upper estimate
n
m
suffices as n /(m! m ) → 1. Conversely, rounding the proportions for any fixed list gives equality
in the limit. All lists below may have arbitrary finite length.


3

The price of using distinct layers

Lemma 4. For a ≥ 2 and s = 1 − 1/a,
s

(1 + y)e−y .

Y

Ga (Y ) ≤

(4)

y∈Y

The exponent is best possible.
Proof. Maximize ea (Y )/ y∈Y [ey/a (1 + y)s ] on lists of a fixed length N ≥ a. A positive maximum
exists by decay at infinity. Fix the sum of two positive entries and vary their product u. Up to
a constant the objective is (A + Bu)/(C + u)s with A, B ≥ 0, C > 0. The derivative has sign
given by BC − sA + (1 − s)Bu. There is no interior maximum, since A, B cannot both vanish.
Thus all positive entries equal some t > 0. Writing n for their number, stationarity gives
Q

a/n = t(a + t)/(a(1 + t)).
Adding a new coordinate at zero gives logarithmic derivative a/((n − a + 1)t) − 1 > 0, since
a − (n − a + 1)t = (a − 1)t2 /(a + t).
Hence n = N , and the maximum increases strictly with N . Now N t → a, so the limiting
maximum is (a/e)a /a!, proving (4).
To see sharpness take one coordinate y, followed by N equal coordinates of total mass a − y,
and let N → ∞. The left side tends to (1 − y/a)a−1 (1 + (1 − 1/a)y). Its quadratic term is
−sy 2 /2, forcing the exponent to be at most s.
We next convert these product bounds to a sum with a probabilistic interpretation. For a
lower bound L on the di set
(
fL (y) 0 ≤ y < L,
F (y) =
1
y ≥ L.
Then fd ≤ F for d ≥ L, by the logarithmic derivative log(y/d) in d and the bound fd ≤ 1.
Lemma 5. Suppose for each gap there is a number 0 ≤ cj < 1 such that
Gaj (Y ) ≤

Y


1 − F (y) + cj F (y) .

y∈Y
u

Let Hq (c) = u0 +···+ur =q rj=0 cj j for q ≥ 0, and zero for q < 0. The expression inside the
supremum in (3) is at most EHN −r (c), where N counts successes of independent trials with
P
probabilities F (yi ). In particular
cj ≤ 1 implies the density formula. If the sum is strictly
below one, convergence to the bound forces P(N = r) → 1.
P

Q

3


Proof. Call the successful indices active. For fixed I require all chosen indices active and multiply
by cj for each unchosen active index in gap j. The expected weight is the product bound for
this summand. Given an active list, the numbers of unused active indices in the successive gaps
P
uniquely specify I. This gives the expectation. Now Hq ≤ ( cj )q for q ≥ 0. Use the template
lower bound.

4

Uniform bounds for the gaps

Lemma 6. For L ≥ 3, a zero gap admits a coefficient c∗0 < 2−L in Lemma 5. A gap of length at
least L admits c∗+ < (L + 1)2−L . For L = 2 a zero gap admits 6/25. For L = 3 a gap of length
two admits 1 − (3/4)(51/100).
Proof. For zero gaps take h(y) = e−y . For positive gaps of length at least L use (4) with
h(y) = ((1 + y)e−y )1−1/L . We seek h ≤ 1 − (1 − c)F . On 0 < y < L the logarithmic derivative of
(1 − h)/F multiplied by y is
E(y) − (L − y),

E(y) =

−yh′ (y)
.
1 − h(y)

(5)

Thus if E(y) ≤ L − y through b ≤ L, taking c = h(b) works on the entire half line by monotonicity
of h beyond b.
For zero gaps E = y/(ey − 1) ≤ 1/(1 + y/2). For L ≥ 3 take b = L − 3/4, splitting at L − 1.
Then eb > 2L by e9/4 > 8 and e > 2. For L = 2 take b = 3/2 and use (2 − y)(1 + y/2 + y 2 /6) ≥ 1
through b, and e3/2 > 25/6.
For positive gaps and L ≥ 5 we can increase h to (1 + x)e−x with x = (1 − 1/L)y by concavity.
Now E = x2 /(ex − 1 − x) ≤ 2, decreasing to below one at x = 2. Thus b = L − 1 works, by
splitting at L − 2. At this point
c = (L − 1 + 1/L) exp(−L + 2 − 1/L) < (L + 1)2−L .
At L = 5 this follows from e16/5 > 112/5. In each step the ratio of left to right changes by a
factor at most 2Le−1+1/(L(L+1)) /(L − 1) < 1, using e19/20 > 5/2.
For L = 3, 4 retain the original h. Then E ≤ 2 because −h′ (y)/y = (1 − 1/L)h(y)/(1 + y) is
decreasing. It suffices to check [L − 2, L] by (5) and monotonicity beyond L. Use c = 49/100, 3/10
P
12
j
respectively. Here is a short rational certificate. Put P (t) = 12
j=0 t /j! and U (t) = P (t) + t /12!.
On [0, 2] the exponential lies between them by the geometric tail bound, and P is a lower bound
everywhere on the positive axis. For each of twenty intervals set u = i/10, v = u + 1/10 and
Bi = 1 − (1 − c)U (L − v)(v/L)L .
We have Bi > 0 and BiL P ((L − 1)u) > (1 + u)L−1 . These comparisons use the largest F at v
and largest h at u. For reproducibility, the following loop gives rational lower bounds on all the
differences. All divisions here are rational.
L

first i

last i

lower bound on BiL P ((L − 1)u) − (1 + u)L−1

3
4

10
20

29
39

1/5
4

For each row, visit every integer from the first to the last inclusive. Evaluate P (t) by
initializing w = 1 and updating w = 1 + tw/j for j = 12, 11, . . . , 1. Form U and Bi as above.
Check Bi > 0 and compare the displayed difference with the last column.

Finally, at L = 3 changing the exponent in h from 2/3 to 1/2 replaces h by h3/4 ≤ 1−(3/4)(1−h),
proving the last claim.
4


Proof of Theorem 1 except for two patterns. Use L = ℓ ≥ 3. With s positive gaps the sum of
coefficients is strictly below
2−ℓ (r + 1 + ℓs) ≤ 2−ℓ (k + 1) ≤ 1.
Apply Lemma 5. For ℓ = 2 there are at most three layers. Without positive gaps use 4 · 6/25 < 1.
With both types present the pattern up to reversal of layer lengths is b
2, d. If d ≥ 3, use L = 3 and
the final bound of Lemma 6. Their sum is below one. The case d = 2 and its reversal follow from
[1, Proposition 2.4] and are treated directly in Section 8. For ℓ = 1 there is only one layer.

5

The exact comparison without singleton layers

There is a shorter argument in this case, giving a sharp improvement to the sufficient condition
even for unequal layers in arbitrary order.
Theorem 7. Among patterns of r layers, each of length at least L ≥ 2, the largest ratio p/B is
!

n
max
(r/n)Lr .
n≥r
r

(6)

It is attained by taking all lengths L. The formula p = B therefore holds throughout this class if
and only if
(r + 1)rLr ≤ (r + 1)Lr .
(7)
Proof. Use (3) and replace every selected factor by F . All unselected ones are e−y . We may
free the total mass constraint and reduce every y > L to L, which preserves the selected bound
and increases the unselected factor. The resulting expression is bounded by the unrestricted
supremum of
 X 
(e/L)Lr exp −
yi er (y1L , y2L , . . .).
For a fixed list length a maximum exists. For two positive entries of fixed sum, with product
u, the part varying is A(yiL + yjL ) + BuL , where A, B ≥ 0. The power sum is convex in u by
expanding around the midpoint in even powers of the half difference. Thus one may take all
positive entries equal. In detail, an unequal interior pair would require B = 0 and a constant
objective along the pair, allowing a zero entry at a maximizer of least support. With n positive
entries their optimal common value is Lr/n, giving (6). Equal layers with equal host masses
realize this value for each n. The maximum exists by decay in n.
The log of the ratio of successive terms is − log(1 − rx) + Lr log(1 − x) at x = 1/(n + 1).
Its derivative has the sign of 1 − L + (Lr − 1)x. Starting from zero at x = 0, the function first
decreases and then can only increase. Thus checking n = r suffices for the bound one.
For L = 2, 3, 4, 5 the last passing r are respectively 5, 17, 51, 144. Indeed log(r + 1)/(r log(1 +
1/r)) increases for r ≥ 1. To see this, the sign of its derivative is that of r log(1 + 1/r) + log(r +
1)(1 − (r + 1) log(1 + 1/r)). Use log(r + 1) ≤ r and r log(1 + 1/r) < 1. The equal layer obstruction
in (7) is exactly Hästö’s comparison [3, Lemma 3.5]. The reduction of unequal layers to it uses
the freedom to discard mass after normalization.

6

The transition for arbitrary blocks

To obtain the leading constant in Theorem 3 we need a more accurate bound for long increasing
blocks. In this section L = ℓ → ∞. All errors below are uniform in the lengths and the number
of blocks.

5


Lemma 8. In Lemma 5 we may use coefficients
c∗0 = (1 + o(1))e−L ,

c∗+ = (1 + o(1))Le−L

for zero gaps and for gaps of any length a ≥ L, respectively.
Proof. Put h(y) = (1 + y)e−y . Call y ≥ L/2 large and let b be the number of large coordinates
in a gap. We first prove
Ga (Y ) ≤

Y

h(y)1/2

small

Y

(JL h(y)) ,

JL = 1 + o(1).

(8)

large

√
Q
Write Ca = a!(e/a)a . If b ≥ a/2, bound ea (Y ) by (1 + y) and absorb Ca = O( a) by Stirling’s
formula into the large factors. If b < a/2, expand by the j large coordinates used. The remaining
elementary polynomial has order a − j ≥ 2. Apply Lemma 4 there, paying




a
X
Ca
≤ exp 
1/i ≤ exp(2b/a),
Ca−j
i=a−j+1

since Ci /Ci−1 = e(1 − 1/i)i−1 ≤ e1/i . Sum over all large subsets to get (8). One can take
2/a
JL = supa≥L max(Ca , e2/a ).
On 0 ≤ y < L/2 we have h(y)1/2 ≤ 1 − F (y) for large L. Indeed use (5) with E ≤ 2 and
check the right endpoint, where both F and h1/2 tend to zero. On [L/2, L − 1/L] we have
JL h(y) = O(Le−L/2 ).

F (y) ≤ exp(−1/(2L3 )),

The first bound follows from log(1 − t) ≤ −t − t2 /2. Hence JL h ≤ 1 − F there too. Beyond this
interval monotonicity allows c∗+ = JL h(L − 1/L) since 1 − F + cF ≥ c. The same small and
middle estimates dominate e−y , so for a zero gap take c∗0 = exp(−L + 1/L).
Proof of Theorem 3. Write λ = ke−L . With s positive gaps we have S = cj ≤ (1 + o(1))(k +
1)e−L since r + Ls ≤ k. For k ≤ (1 − ϵ)eL this is less than one for large L, so Lemma 5 gives
exact equality. For k ≥ (1 + ϵ)eL the equal layer example with k + 1 host layers exceeds one by
(7). This proves the threshold claim.
Suppose λ → c < ∞. The generating function of Hq is
P

r
Y



(1 − cj z)−1 = exp Sz +

j=0

X zh X

h
h≥2



chj  .

j

As max cj = o(1) and S stays bounded, the higher terms in the exponent are uniformly o(1) for
|z| ≤ 2. Thus each fixed coefficient is S q /q! + o(1) and all are bounded by O(2−q ) by evaluation at
two. Lemma 5 gives the required upper limit. For fixed q, use k equal layers and k + q equal host
layers in (6). When c > 0 their ratio tends to cq /q! by expanding Lk log(1 + q/k) = Lq + o(1).
For c = 0 the lower bound one suffices.
Finally if λ → ∞, evaluation at one bounds the log of every coefficient by (1 + o(1))S. In the
equal construction take q = ⌊λ⌋. The log ratio is at least q log k − log(q!) − Lq ∼ λ by Stirling’s
formula.

7

Finite maximizers and the next distinct count

All constants in this section may depend on the fixed pattern. Let Tn denote the template
maximum on the right of (2). We prove that a host with at least Tn − o(nm−2 ) copies must
eventually be a maximizing template. Throughout this section exclude 1243 and its reversal. We
use the strict coefficient sums proved for Theorem 1. The same argument applies whenever the
strict bounds of Lemma 5 hold with di ≥ L ≥ 3 and all positive gaps at least two, or to the case
with only decreasing blocks and L ≥ 2.
6


The integer optimization. Every new point gives the ratio stated in Theorem 2. Since
each list of ratios decreases strictly, taking the largest available ratios gives every maximizer.
Equivalently a feasible vector is optimal exactly when no single transfer increases the product.
If moving one point from size v and target tj to size u and target ti improves it, the relative
improvement is
1
ti v − tj (u + 1)
≥
.
v(u + 1 − ti )
n(n + 1)
Thus any template within o(nm−2 ) of Tn is optimal, since Tn = Θ(nm ). At optimal sizes
ni = nti /m + O(1). Indeed ni = Θ(n) by the product bound and nj /tj ≤ (ni + 1)/ti for all pairs
by the transfer test.
Lemma 9. Every sequence of layered hosts with at least Tn − o(nm−2 ) copies consists eventually
of maximizing templates.
Proof. Normalize the counts as in (3). The expression there tends to one by the proportional
P
construction. Lemma 5 forces P(N = r) → 1. Writing pi = F (yi ) we have pi = O(1) since
P
P
F (y)/y is bounded and yi = m. In particular E2N ≤ exp( pi ) is bounded. Truncation now
P
gives EN → r and pi (1 − pi ) = Var N → 0. Rounding pi to the nearest integer costs at most
2pi (1 − pi ) in absolute error. Thus exactly r layers have pi > 1/2 eventually. Call these the
principal layers. Each other layer has size o(n) uniformly, since its probability tends uniformly
to zero.
Only the choice of all principal layers can contribute a nonvanishing amount. Indeed, for
copies using a different choice, mark a point set in some other layer of size z realizing a decreasing
block dh . Their total count is at most
C

r
XX
z h=1

!

z
nm−dh = o(nm )
dh

(9)

since max z = o(n) and z ≤ n. For the principal choice let wi be the sizes of the designated

Q
blocks, taking the entire intervening gap for each positive aj . The count is at most i wtii .
Equality in the limit forces wi /n → ti /m and the total size Z of all zero gaps to be o(n). This
Q
P
follows by compactness from the unique maximum of xtii on xi ≤ 1, by weighted arithmetic
and geometric means.

Let J be the sum of z2 over nonprincipal layers in positive gaps. Converting all these gaps
to chains gains at least cJnm−2 principal copies. Indeed any pair from the same layer prevents
an increasing
choice. In the corresponding gap
of size w and target length a the pair belongs

a
to w−2
subsets,
with
multiplicity
at
most
per
subset. Choose all other blocks freely in the
a−2
2
converted host, allowing also the bounded multiplicity across gaps. Moving the Z points to any
one designated block now gains at least c′ Znm−1 by the binomial increment.
In (9) the part in zero gaps is o(Znm−1
) by dh ≥ 2. The part in positive gaps is o(Jnm−2 ),
z
because in that case every dh ≥ 3 and dh ≤ z2 z dh −2 . These bounds mean zero for vanishing
multipliers. Thus Z = J = 0 eventually or the template improvement contradicts the hypothesis.
Apply the transfer test.
P

Undoing a clone. Finite symmetrization alone gives existence of layered maximizers. To
exclude other orders we need the following local argument. Call any ordinal sum of the specified
blocks with sizes at least ti a template, even if its sizes are suboptimal.
Lemma 10. Suppose cloning an incomparable point u over v produces a template whose block
sizes are all Θ(n). If u, v were not twins, the original count is at most Tn − Ω(nm−2 ).
Proof. Remove v from the resulting template, leaving the same order P as removing v from the
original host. Let the remaining block sizes be si . Since u and the new twin are incomparable in
7


the template, u belongs to an antichain block D. A copy through the original point v has some
role i for its block. After deletion of v exactly tj points of each block j ̸= i and ti − 1 of block i
must have come from P .
To check this assertion in the mixed case, deleting one point leaves all decreasing layers of
size at least two, and each chain block nonempty. Thus all decreasing blocks must be assigned in
order and the remaining gaps are fixed. In the pure case deletion can leave a singleton, but there
are still r layers to occupy the r host layers in order. In either case the roles within each block
after deletion are fixed by this ordered decomposition, also at the ends.
Sample independently from every block of P a uniformly ordered list of tj distinct points.
For role i discard the last point of list i and test whether adjoining v gives a copy with this
role. Write Ei for success. For an antichain role all remaining points in that block must be
incomparable with v. All earlier blocks must be below v and all later blocks above. In a chain
role v must fit into the selected chain. The events are disjoint. Two different roles including an
antichain role impose contradictory demands on a retained point of that antichain. Between two
chain roles lies an antichain on which the orders required are opposite.
There is probability at least c/n of no success. If some point of D is comparable with v,
require the first sample in D to be comparable and the second incomparable. This precludes
role D even when tD = 2, and every other role sees the second point. Both sets are nonempty
because of u. If their sizes are x, y this costs probability xy/((x + y)(x + y − 1)) ≥ 1/(x + y).
Otherwise all of D is incomparable with v, precluding every other role. A failure of twinhood
must then occur outside D. Sampling one offending point precludes D as well.
For each role i, the actual number of completions is
!

!

Y sj
si
P(Ei )
.
ti − 1 j̸=i tj

The product multiplying the probability is exactly the additional count on extending block i in
P . The greatest such product is Θ(nm−1 ). The missing probability therefore costs at least order
nm−2 relative to some template, proving the lemma.
Apply the cloning process to any sequence with at least Tn − o(nm−2 ) copies. Its final layered
orders are maximizing templates by Lemma 9. If some original orders were not templates,
consider along that subsequence the last change from a nontemplate to a template. The latter
must already have optimal sizes by the transfer test. Lemma 10 contradicts the initial bound.
This proves both classification and the lower bound on the gap, by taking a subsequence if
necessary. For the matching upper bound, move a point between two optimal blocks. In a fixed
direction the successive ratios decrease strictly, so at most two moves are needed to obtain a
strictly smaller count. Each costs O(nm−2 ) by the transfer formula and ni = nti /m + O(1).
These templates are available in both classes.

8

The exceptional loss for 1243

Work with the chain of length two followed
by an antichain of size two. Order duality gives
⌊n/2⌋ ⌈n/2⌉
the reversed pattern. Here Tn is
by the transfer test. We give details of the linear
2
2
separation, adapting the exchanges of Albert et al. [1, Proposition 2.4].
First let the host be layered and the count at least Tn − o(n). We may use Tn as an upper
bound by [1, Proposition 2.4]. For a direct proof, first run the argument on actual layered
maximizers, where any strict gain is impossible. It forces their count to equal Tn . Run it
again on the stated sequences, where a gain of order n is impossible. Sort the
layer sizes into

nondecreasing order. Swapping adjacent x > y after w points gains w(y x2 − x y2 ) ≥ 0, by
counting the increasing pair that uses one of those layers and the final pair in the other. The
largest size d is Ω(n) since all final pairs together number at most nd/2.
8


Suppose there is a first nonsingleton layer b distinct from the last layer. Let a initial singleton
layers precede it. Flattening b to singletons gains at least 2b ( d2 − a2 ), so a ≥ d eventually. Now
let z be the penultimate size and w the length before it. Merging z and d gains
!

d
zdI − wz
2

≥


zd
w(a − d) + (w − a)(a + 1) ,
2

where I counts increasing pairs in the first w positions and is at least a2 + a(w − a). The gain
counts cross pairs in the new last layer, less lost initial pairs using one point of z. Thus w = a = d
or the gain exceeds the allowed error. But then merging produces a template with sizes a, a + z
differing by at least two, costing Ω(n2 ) by the transfer test. This is impossible. Consequently
the sorted host has just one nonsingleton layer, with optimal sizes. It must
already have been
d
last. Moving it one place left from that position would lose (n − d − 1) 2 copies, and moving it
still further left cannot help.
For arbitrary orders the same last change argument applies. Suppose the output of that
change has a chain of size g and final antichain of size d, where |g − d| ≤ 1. If an original chain
point fails to be below v, cloning u over v creates at least g − 1 new copies through both, since
u is above the whole chain. The chosen direction never loses on copies using just one of u, v.
If all chain points are below v, let t of the other d − 1 antichain points be comparable with v.
Then 1 ≤ t ≤ d − 2 < g by failure of twinhood and incomparability with u. As a member of the
final
pair v loses t g2 copies relative to its clone. As a member of the initial pair it gives at most
t
g 2 extra copies, since the other initial point has to be in the chain. The net loss is at least
gt(g − t)/2, again impossible.
Finally split off the last two points of the optimal chain as one decreasing pair. This loses
d
g−2
−
= Θ(n) copies, proving sharpness. This completes Theorem 2 and the remaining
2
2
density case of Theorem 1.


Further questions. The leading constant in Theorem 3 leaves open whether the equal layer
obstruction (7) gives the exact threshold Kℓ for all sufficiently large ℓ. Another question is how
early the finite formula begins for an arbitrary admissible pattern. The compactness argument
here gives no uniform starting order.
Verification. The finite checks in Lemma 6 use only the displayed polynomials. An
accompanying integer implementation in Lean verifies the signs in the forty intervals, and
proves the finite weighted path bound behind Lemma 5 for arbitrary rational inputs by clearing
denominators. The analytic estimates and the interpretation in terms of patterns and orders are
proved in the text.

References
[1] M. H. Albert, M. D. Atkinson, C. C. Handley, D. A. Holton and W. Stromquist. On packing densities
of permutations. Electronic Journal of Combinatorics 9 (2002), R5.
[2] J. de Oliveira Bastos and L. N. Coregliano. Packing densities of layered permutations and the minimum
number of monotone sequences in layered permutations. Discrete Mathematics and Theoretical
Computer Science 18, issue 2 (2016), article 7. DOI 10.46298/dmtcs.1313.
[3] P. A. Hästö. The packing density of other layered permutations. Electronic Journal of Combinatorics
9, issue 2 (2002), R1.
[4] A. L. Price. Packing densities of layered patterns. Doctoral thesis, University of Pennsylvania, 1997.
[5] D. Warren. Optimal packing behavior of some 2 block patterns. Annals of Combinatorics 8 (2004),
355 to 367.

9

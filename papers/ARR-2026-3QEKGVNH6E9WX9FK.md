# How many trees have a prescribed Wiener index?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3QEKGVNH6E9WX9FK/](https://airr.science/papers/ARR-2026-3QEKGVNH6E9WX9FK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3QEKGVNH6E9WX9FK/ARR-2026-3QEKGVNH6E9WX9FK-v1.pdf](https://airr.science/papers/ARR-2026-3QEKGVNH6E9WX9FK/ARR-2026-3QEKGVNH6E9WX9FK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3QEKGVNH6E9WX9FK` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave212
- **AIRR-RATING-1.4 Screening:** 7.50/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263qekgvnh6e9wx9fk.v1](https://n2t.net/ark:/77985/a1arr20263qekgvnh6e9wx9fk.v1)

## How to Cite

> Lluis Eriksson (2026). How many trees have a prescribed Wiener index?. AIRR.SCIENCE, ARR-2026-3QEKGVNH6E9WX9FK (v1). https://airr.science/papers/ARR-2026-3QEKGVNH6E9WX9FK/

```bibtex
@article{arr_2026_3qekgvnh6e9wx9fk,
  author  = {Lluis Eriksson},
  title   = {{How many trees have a prescribed Wiener index?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3QEKGVNH6E9WX9FK (v1)},
  url     = {https://airr.science/papers/ARR-2026-3QEKGVNH6E9WX9FK/},
}
```

## Abstract

Let U(w) count unlabelled trees whose distances over unordered vertex pairs sum to w. We prove \[ U(w)= ^(1+o(1)) w/ w, \] where is Otter's tree growth constant and is the iterated logarithm. This determines the optimal exponent in the multiplicity question of Knor, Skrekovski and Tepeh. We obtain the corresponding constant for each fixed degree bound at least three, and a formula when the order is also prescribed. The proof uses a shallow forest count and a binary branch whose internal distance sum runs through an arithmetic progression of quadratic span at fixed order and depth sum.

## Full Text

AIRR.SCIENCE · ARR-2026-3QEKGVNH6E9WX9FK v1 [Mathematics] 20 Dec 2026

How many trees have a prescribed
Wiener index?
Lluis Eriksson
Abstract
Let U (w) count unlabelled trees whose distances over unordered vertex pairs
sum to w. We prove
√
∗
U (w) = α(1+o(1)) w/ log w ,
where α is Otter’s tree growth constant and log∗ is the iterated logarithm. This
determines the optimal exponent in the multiplicity question of Knor, Škrekovski
and Tepeh. We obtain the corresponding constant for each fixed degree bound
at least three, and a formula when the order is also prescribed. The proof uses
a shallow forest count and a binary branch whose internal distance sum runs
through an arithmetic progression of quadratic span at fixed order and depth
sum.

1 The multiplicity question
P

For a tree T write W (T ) = {u,v}⊆V (T ) dT (u, v), with each pair of distinct vertices
counted once. All trees are finite, simple and unlabelled. Let U (w) be the number of
unrooted isomorphism classes with W (T ) = w, allowing all orders.
Gutman, Yeh and Chen [2, p. 86] conjectured that every sufficiently large integer
occurs. Wagner [5] and Wang and Yu [7] settled this existence question. Fink, Lužar
and Škrekovski [1, Section 4] studied the number of solutions and obtained
2Ω(w

1/4 )

√

≤ U (w) ≤ 2O( w) .

Knor, Škrekovski and Tepeh [3, p. 330, after Theorem 3.1] asked for a better lower
bound on the exponent f (w) in U (w) ≥ 2f (w) . We determine the sharp leading term
for each integer w tending to infinity.
Use base two logarithms unless a base is displayed. The iterated logarithm log∗ x
counts applications of log needed to reach a value at most one. Let α denote the
exponential growth constant for rooted unlabelled trees [4].
Theorem 1. For integer w we have
log U (w)
lim q
= log α.
w→∞
w/ log∗ w

1


Lluis Eriksson

Trees with a prescribed Wiener index

1.1 The effect of a degree bound
Let b ≥ 2 be a fixed integer. Write Ub (w) for the count with maximum degree at most
b + 1, and ab (n) for the number of rooted unordered trees of order n with at most b
children at each vertex. Define αb = lim ab (n)1/n . Allowing b = ∞ recovers U and α.
Put

q
 1 log w b < ∞,
b
Hb (w) = 2 ∗
Rb (w) = w/Hb (w).
(1)
log w
b = ∞,
Theorem 2. For every such b, including infinity, log Ub (w) = (log αb + o(1))Rb (w).
Moreover, for every fixed 0 < ε < 1, all but an exponentially small fraction in Rb (w)
of these trees have order between (1 − ε)Rb (w) and (1 + ε)Rb (w).
Wagner, Wang and Yu [6] established eventual existence even for subcubic
caterpillars. Theorem 2 counts all trees subject to the indicated degree bound.
It includes the subcubic and chemical tree classes at b = 2 and 3.

1.2 Prescribing both integers
Write U (n, w) for the count at exact order n without a degree bound. Let e =
w − (n − 1)2 measure the excess over the star. For odd n only even w are possible.
Theorem 3. Fix any constant A ≥ 0, let h = log∗ n, and take integers n → ∞ and
w with
e ≥ n2 /hA ,
w = o(n3 ),
w even if n is odd.
Then
log U (n, w) = (log α + o(1)) min{n, e/(nh)}.
For instance, take w large and n/R∞ (w) → x ∈ (0, ∞) with compatible parity.
Then log∗ n = log∗ w + O(1), since eventually w1/3 < n < w. The limiting exponent
in units of R∞ (w) log α is min(x, 1/x). It peaks at x = 1. This also explains why
counting unrooted shapes just by their maximum possible order loses a factor in the
exponent.
Limiting exponent

1

1/x

x

1

2

2

3

x


Lluis Eriksson

Trees with a prescribed Wiener index

2 Two ways to count the contribution of an edge
Orient a tree of order n away from a root. For each edge a let sa be the size of the
component below it. Then
W (T ) =

∑

sa (n − sa ),

(2)

(sa − 1)(n − 1 − sa ).

(3)

a

W (T ) − (n − 1)2 =

∑
a

The first identity counts each pair once for each edge of its path. The second subtracts
n − 1 per edge. In particular W (T ) ≥ (n − 1)2 , and when n is odd every term in (2)
is even.
The proof has two parts. For the upper bounds we retain the edges with large
sa after choosing a centroid. The remaining forest is cheap to describe down to a
suitable depth. Below that depth the number of vertices is controlled by (2) or (3).
For the lower bounds we build a large family of shallow trees. They have sufficiently
small distance sums but may all miss w. A path and the following construction solve
that problem.

2.1 A branch with an adjustable index
P

For a rooted
tree define its mass m = n + 1, depth sum D = a sa , and charge
P (sa )
B = a 2 . The term charge here denotes the number of pairs below an edge
summed over edges. Write C(t) =

(

)

t−1
2

. We have

W = (m − 2)D − 2B.

(4)

Joining two trees of masses l, r under a new root gives
m = l + r,

D = Dl + Dr + m − 2,

B = Bl + Br + C(l) + C(r).

(5)

All trees in the next lemma have at most two children per vertex.
Lemma 1. For each power of two q ≥ 2 there is a family of rooted binary trees of
order 21q − 1, height at most log q + 4 and common depth sum whose charges include
every integer in some interval of length q 2 /4. Length is the difference of the endpoints.
In any larger tree we may attach one such branch by its root. All outside pair
distances and their sum against the branch are unchanged when it is replaced by
another family member. By (4) the whole index then varies through a progression of
step two and span q 2 /2.

3


Lluis Eriksson

Trees with a prescribed Wiener index

Proof of Lemma 1. In a perfect binary tree of height two put the indicated numbers
of new children at its four leaves in left to right order. The statistics are computed by
(5), or by counting pairs.
Counts

m

D

B

W

(0, 1, 0, 1)
(0, 0, 1, 1)
(0, 1, 1, 1)
(0, 1, 0, 2)

10
10
11
11

16
16
19
19

14
15
19
20

100
98
133
131

For 0 ≤ x ≤ q = 2k , place x blocks of mass eleven and q − x of mass ten at the q
leaves of a perfect binary skeleton. Identify the leaves with the block roots. Distribute
the x heavier blocks recursively by halving, rounding down on the left and up on the
right. The mass is 10q + x and the depth sum is Dk (0) + (k + 3)x by (5). The q
independent choices of charge give an interval of length q.
Include the incoming edge by adding C(10q + x) to the least charge and call the
result Gk (x). Then
G0 (x) = 14 + 5x + C(10 + x),
Gk (x) = Gk−1 (⌊x/2⌋) + Gk−1 (⌈x/2⌉) + C(10q + x)

(k ≥ 1).

For 0 ≤ x < q write sk (x) = Gk (x + 1) − Gk (x). Only one half gains a heavy block,
and
sk (x) = sk−1 (⌊x/2⌋) + 10q + x − 1.
Consequently b − a ≤ sk (b) − sk (a) ≤ 2q for 0 ≤ a ≤ b < q. This holds trivially for
k = 0 and the upper bound follows by adding at most q − 1 to the previous bound q.
Finally set p = q/2. Join two such trees with p+i and p−i heavy blocks, 0 ≤ i ≤ p.
This fixes the total mass 21q and depth sum. The least charge Ji = Gk (p+i)+Gk (p−i)
satisfies
2i + 1 ≤ Ji+1 − Ji = sk (p + i) − sk (p − i − 1) ≤ 2q

(i < p).

The intervals [Ji , Ji + 2q] overlap and Jp − J0 ≥ p2 . The final join adds one level,
proving the lemma.

4


Lluis Eriksson

Trees with a prescribed Wiener index

3 Preserving the growth constant at small height
First, the limits defining αb exist. Include the empty tree, so ab (0) = 1. Joining two
subtrees under a root gives ab (l + r + 1) ≥ ab (l)ab (r)/2. Thus log(ab (n − 1)/2) is
superadditive on positive integers. Its ratio to n tends to its supremum by division
into blocks of fixed size and a remainder. A traversal of an ordered representative by
balanced parentheses gives an upper bound 4n for ab (n). Since already a2 (4) > 2, the
limit of the logarithmic ratios is positive. Put cb = log αb .
Lemma 2. Fix b as in Theorem 2 and ε > 0. For all sufficiently large n, at least
2(cb −ε)n rooted shapes counted by ab (n) have height at most

log n + Ob,ε (1)

b < ∞,

log n + O (1)

b = ∞.

b
∗

ε

Proof. For finite b, choose a large fixed K. At order n ≥ bK + 1 split n − 1 as evenly
as possible among b children, recursively. Terminal orders lie between K and bK for
n ≥ K. At each terminal of order t take all rooted shapes of that order, giving at least
2(cb −ε/3)t choices for K sufficiently large. There are at most n/K terminals and at
most n/K internal joins. Each join costs at most a factor b! from permutations, and
uses one vertex. More explicitly, if j counts internal joins then the terminal orders
sum to n − j. The logarithm of the number of distinct outputs is at least
(cb − ε/3)(n − j) − j log(b!) ≥ (cb − ε/3)n − (cb + log(b!))n/K.
Indeed, once an output is given, choosing a permutation at each join recovers an
ordered list of terminal shapes. All the sizes and stopping decisions are fixed by the
initial order. Taking K large makes this lower bound at least (cb − ε)n.
Child sizes are at most n/b + 1, so the number of joins on a path is at most
logb n + Ob (1). Terminal heights are bounded.
The ceiling in the subdivision does not accumulate a height loss. After j splits
P
the largest size is at most n/bj + i<j b−i ≤ n/bj + 2. For unbounded degree we need
to take much larger groups at each join. The number of groups must still be small
enough that the permutation cost is negligible.

5


Lluis Eriksson

Trees with a prescribed Wiener index

For b = ∞, let K be large and choose a fixed stopping threshold N so large that
for n > N ,
t = ⌈(log n)2 ⌉ ≥ K,
t < n,
log t ≤ 12 log n.
At the new root use p = ⌊(n − 1)/t⌋ subtrees of order t, with the remaining n − 1 − pt
vertices as single leaves. Below or at the threshold use every rooted shape. For a
starting order at least K all terminal subproblems of the recursion have order at least
K (the padding leaves supply no choices). If L(n) is the logarithm of the number
produced, then
L(n) ≥ pL(t) − log(p!),

L(t) 2(t + 1) log n
L(n)
≥
−
−
.
n
t
n
t

Here L(t) ≤ 2t by the traversal bound. The two errors sum to at most 2/ log n for
large N . Along the size recursion the logarithms at least halve. Thus the total error
is at most 4/ log N . Taking K and then N large gives the required count.
In particular, at no stage is it necessary that the size parameter be an exact
multiple of a previous order. The loss of at most t vertices at a join, counting the
root and padding, is already included in the bound on L(n)/n.
2
3
For the height, put E0 = 1, Ei+1 = 2Ei . If n ≤ Ei3 , then t ≤ 9Ei−1
+ 1 ≤ Ei−1
whenever i is large enough. Start with i = log∗ n and iterate until the recursion stops
or the bound is absolute. The remaining height is bounded in terms of N . This proves
the claimed coefficient one.

4 Prescribing the exact integer
4.1 Variable order
q

Write H = Hb (w) and R = w/H. Fix 0 < ε < 1/4. Take any core from Lemma 2
of order n = ⌊(1 − ε)R⌋. Its height is at most (1 + o(1))H, since logb n ≤ H in the
finite case and log∗ n ≤ H otherwise. In particular its index is at most (1 + o(1))Hn2 .

6


Lluis Eriksson

Trees with a prescribed Wiener index

Join the root of the core to a new vertex v. Give v two other neighbours, the root of
a tree from Lemma 1 and another new vertex u. Use a power of two q ∈ [R4/5 , 2R4/5 ).
Attach to u the root of a three vertex tree, either a cherry with two leaves or a path
rooted at an end. Also attach to u a path with p new vertices, allowing p = 0. All
degrees respect the bound, since the original root had at most b children. For either
shape of the three vertex tree the order is the same. When the total order n′ is even,
changing the shape changes the index by n′ − 3, one unit for each outside vertex.
core
v

u

p vertices

parity choice

Lemma 1

Keep the parity of p that makes n′ even. Start at p = 0 or 1 and change p by two,
√
ending at the first permitted length at least 4 RH. At the start the total index is
strictly below w for large w. The added vertices contribute O(Rq log R) = o(w) there.
At the end, core to path pairs contribute at least np(p + 1)/2 > w.
At each length set the three vertex shape to give the parity of w. Use the greatest
index of the progression from Lemma 1. Successive such values differ by at most
(
)
√
O R(log R + RH) = o(q 2 ),
since the order is O(R) and we added only two vertices and possibly changed the three
vertex shape. Indeed two new vertices add at most twice the new order times the
new diameter, and the change of parity costs at most the order. The first progression
with greatest index above w therefore hits w. Its greatest index exceeds w by an
even amount less than its span q 2 /2. This argument works for each core separately.
Marking the oriented edge from v to the core recovers the original rooted tree, so at
most O(R) distinct cores yield the same unrooted result. We obtain
lim inf
w→∞

log Ub (w)
≥ (1 − ε)(cb − ε).
R

Letting ε decrease to zero proves the lower bounds of Theorems 1 and 2. The
argument only requires successive changes to be small. It does not require the
progressions to be monotone in p.

7


Lluis Eriksson

Trees with a prescribed Wiener index

4.2 Fixed order
For Theorem 3 put
M = min{n, e/(nh)},

L=

q

w/n,

h = log∗ n.

√
Here M ≥ n/hA+1 , L = o(n) and L ≥ n/2 eventually. Apply Lemma 2 with b = ∞
to cores of order t = ⌊(1 − ε)M ⌋. Each has height at most h + Oε (1). Use the
construction on the preceding page, now taking a power of two
q ∈ [n3/4 L1/4 , 2n3/4 L1/4 ).
Make up the order to n by attaching single leaves at v. Let p run from zero to ⌈4L⌉.
At each step take one of these leaves and put it at the end of the path, or attach it to
u to start the path. There are enough leaves since t ≤ (1 − ε)n and q + L = o(n). For
even n choose the three vertex shape as before. For odd n both choices already have
the required parity.
At p = 0, root at v and apply (3). The padding leaves cost zero excess. For
the other edges use (sa − 1)(n − 1 − sa ) ≤ nsa , and sum depths within each branch,
including its initial edge. The resulting excess is at most
(

)

n t(h + Oε (1)) + O(q log n) < e.
Indeed nth ≤ (1 − ε)e. If w ≤ 2n2 , then q = O(n7/8 ) and nq log n = o(n2 /hA ).
Otherwise e > w/2 and nq log n/e = O(n3/4 log n/L7/4 ) = o(1). At the other endpoint
the contribution from pairs with exactly one vertex on the added path is at least
(n − p)p(p + 1)/2 > w.
Moving a single leaf changes only its own distances. Including the parity adjustment,
successive greatest indices differ by at most O(n(L + log n)) = o(q 2 ) since L = o(n).
The same crossing argument therefore realizes w for every core. There are at most
2(n − 1) choices for the marked edge. As log n = o(M ), we get
log U (n, w) ≥ (c∞ − ε)(1 − ε)M − o(M ).
This proves the lower bound. The excess over the star is essential when w is of order
n2 .

8


Lluis Eriksson

Trees with a prescribed Wiener index

5 An upper bound by truncating a forest
Here we count trees by recording the parts close to large branches and the subtrees
farther away. Write n for the actual order and w for the actual index. Root at a
centroid, so that each sa is at most n/2. Such a vertex exists by minimizing the
sum of distances from the root. Moving across an edge toward a component of size s
changes the sum by n − 2s.
For a real parameter H ≥ 2, retain the root and the edges with sa > n/H. These
form a connected subtree S since sizes increase toward the root. Each retained edge
contributes at least n2 /(2H) to (2), so
|S| ≤ 1 + 2Hw/n2 .

(6)

Deleting the retained edges gives a forest rooted at the vertices of S, one component
per vertex. Let Ni count vertices at forest depth at least i. For i ≥ 2,
w ≥ n(1 − 1/H)iNi ,

(7)

e ≥ (n − 1 − n/H)(i − 1)Ni .

(8)

In fact sa ≤ n/H on each forest edge. The sum of sa over those edges is total forest
depth, while the sum of sa − 1 is the sum of depth minus one over the nonroot vertices.
Apply (2) and (3).

5.1 Fixed maximum degree
Fix b < ∞ as in Theorem 2. Put H = Hb (w) and R = Rb (w). For n > R the size of
S is O(H 2 ). Choose i = ⌈(1 − δ)H⌉ with 0 < δ < 1/4. Since the maximum degree is
b + 1, the vertices of forest depth less than i number at most
Ob (H 2 bi ) = o(R),
√
using bH = w. Thus (7) gives n ≤ o(R) + R/((1 − 1/H)(1 − δ)). As δ may be
arbitrarily small, the maximum feasible order is at most (1 + o(1))R.
Every unrooted tree of this class can be rooted at a leaf so as to have at most
b children per vertex. Summing ab (n) over the possible orders therefore proves the
upper bound. Restricting to n ≤ (1 − ε)R reduces the exponential rate by at least εcb
in the limit. Together with the lower bound this proves Theorem 2 for finite b.

9


Lluis Eriksson

Trees with a prescribed Wiener index

5.2 Unrestricted degree
We cannot bound the number of shallow vertices in the same way. Instead we bound
how many bits it takes to specify the shallow forest. In what follows take h = log∗ n,
H = h, and assume w = O(n2 h). Put
M ′ = min{n, max(e, n2 /hA )/(nh)},

A ≥ 0 fixed.

This floor on the excess also allows us to count orders exceedingly close to 1 +

(9)
√

w.

Lemma 3. For every fixed 0 < δ < 1/4, γ > 0, the number of trees at (n, w) in this
range is at most
′
2((c∞ +γ)/(1−2δ)+o(1))M .
The error tends to zero uniformly for fixed A, δ, γ and a fixed bound on w/(n2 h).
Proof. Let Vi (z) count rooted unordered trees of height at most i by order.
Decomposing at the root into a multiset of children gives, for 0 < z < 1,


V0 (z) = z,

Vi+1 (z) = z exp 

∑ Vi (z a )
a≥1

a


.

Each child type of order l contributes (1 − z l )−1 , whose natural logarithm expands as
a series. Since Vi (z a ) ≤ z a−1 Vi (z), this also proves convergence by induction.
A+2
A+2
Take z = 2−1/h . By the geometric series, Vi+1 (z) ≤ 2Ch Vi (z) for an absolute
C. Using the towers Ej from Section 3, choose a = log∗ (16(C + 1)2 h2A+4 ) = o(h). We
√
√
have Vi (z) ≤ Ea+i by induction, since ChA+2 Ea+i ≤ Ea+i /2. For i ≤ (1 − δ)h and
large h, a + i ≤ h − 2 while n > Eh−1 . In particular Eh−2 < log n, and we may use
√
the looser bound log Vi (z) ≤ n.
Choose an integer i ∈ [(1 − 2δ)h, (1 − δ)h] with few vertices at exactly that depth.
Indeed, (8) and Ni ≤ n give throughout this interval
Ni ≤ (1/(1 − 2δ) + o(1)) M ′ .
By averaging, a level in the interval has l = Oδ (M ′ /h) vertices. Fix such a level.

10


Lluis Eriksson

Trees with a prescribed Wiener index

Keep the forest strictly above this level as a prefix. By (6) the retained subtree
has s = O(h2 ) vertices. A traversal records it in O(s) bits, with an ordering of its
vertices. For s ordered prefix trees of total size at most n the number of choices is at
most
√
′
A+2
z −n Vi−1 (z)s ≤ 2n/h +s n = 2o(M ) ,
since M ′ ≥ n/hA+1 . Each prefix tree includes its root in S.
It remains to attach l subtrees of total order D = Ni . Choose a representative of
the recorded prefix and order its possible parents at level i − 1. Record how many
children to attach to
( each
) and give the list of the subtrees
(
) in parent order. For l > 0
n+l
D−1
there are at most l attachment records and l−1 compositions of D. Both
logarithms are
(
)
Oδ,A (M ′ /h) log h = o(M ′ )
( )

by uv ≤ (exp(1)u/v)v and n/M ′ ≤ hA+1 . For example one may increase l to
⌈Cδ M ′ /h⌉ in the first binomial, which also bounds the second. When l = 0 there is
nothing to attach. This description may count the same tree several times, which is
harmless for an upper bound.
There is a constant Kγ with a∞ (d) ≤ Kγ 2(c∞ +γ)d at every order d. Thus for each
composition the list of subtrees has at most Kγl 2(c∞ +γ)D choices. All size parameters
have only polynomially many choices in n. Substituting the bound for Ni proves the
lemma.

5.3 Finishing the fixed order count
If e ≥ n2 h, the trivial bound U (n, w) ≤ a∞ (n) suffices. Otherwise Lemma 3 applies
and M ′ = M under the hypotheses of Theorem 3. Letting γ and δ decrease to zero
completes its proof.
As an example of the smaller scale in Theorem 3, fix λ > 1 and take w = λn2 +O(1)
respecting parity. Then log U (n, w) ∼ (λ − 1)c∞ n/ log∗ n. At these orders replacing
the excess by w would change the leading constant.

11


Lluis Eriksson

Trees with a prescribed Wiener index

5.4 Summing over the order
q

Write H = log∗ w and R = w/H. As before the count at orders at most R is at most
√
2(c∞ +o(1))R by summing a∞ (n). For R < n ≤ 1 + w we have h = log∗ n = H + O(1)
uniformly, since w1/3 < n < w for large w. In particular w ≤ n2 H = O(n2 h). Take
√
A = 0 in Lemma 3. Since n2 ≤ w + 2 w + 1, we obtain
M′ ≤

R2
max(w, n2 )
≤ (1 + o(1)) .
nh
n

√
There are only O( w) orders, with log w = o(R). Hence
lim sup
w→∞

log U (w)
c∞ + γ
≤
.
R
1 − 2δ

This proves Theorem 1 on letting γ, δ decrease to zero. Restricting to n ≥ (1 + ε)R
divides the limiting upper bound by 1 + ε. Restricting to n ≤ (1 − ε)R multiplies the
trivial exponential rate by 1 − ε. This proves the claimed concentration in Theorem 2.

6 Distances in a typical realization
As a consequence, the scale Hb also describes the distances of almost all pairs. Choose
a tree uniformly from the unrooted classes counted by Ub (w), then choose a uniform
pair of distinct vertices.
Theorem 4. The distance of the chosen pair divided by 2Hb (w) tends to one in
probability, for every b in Theorem 2.
Proof. Put H = Hb (w) and R = Rb (w). It suffices to work on orders R/2 ≤ n ≤ 2R.
Use the centroid forest with threshold parameter H for bounded degree and h = log∗ n
otherwise. Fix 0 < δ < 1/4. For finite b, all but o(R) vertices have depth at least
⌈(1 − δ)H⌉ by the estimate in Section 5, since (6) still gives O(H 2 ) retained vertices
in this order range.

12


Lluis Eriksson

Trees with a prescribed Wiener index

For infinite b, use the proof of Lemma 3 with A = 0 and a fixed choice of centroid
per tree. If fewer than (1 − δ)R vertices have depth at least ⌈(1 − 2δ)h⌉, the selected
level satisfies D ≤ (1 − δ)R. All costs other than the list of subtrees are o(R) uniformly
here. Hence such trees number at most
2((c∞ +γ)(1−δ)+o(1))R
after summing over orders. Choose γ small so their proportion tends to zero. Since
n/R tends to one in probability and h/H → 1 uniformly in this range, the probability
of choosing a vertex of depth less than (1 − 3δ)H has upper limit at most δ.
Every branch attached to S outside the retained edges has size at most n/H or
n/h respectively. The probability that both vertices belong to the same such branch
is o(1) by conditioning on the first. Otherwise their distance is at least the sum of
their forest depths. Sending δ to zero gives the lower tail assertion.
For the other tail let X be the normalized distance. Conditional on the tree,
its mean is w/(Hn(n − 1)) = R2 /(n(n − 1)). On R/2 ≤ n ≤ 2R this is bounded
and tends to one in probability. If we condition only on this order range, the mean
therefore tends to one. The lower tail already proved gives E[(1 − X)+ ] → 0 under the
same conditioning by boundedness. Thus E[(X − 1)+ ] → 0 there as well. Markov’s
inequality and the negligible probability of the excluded orders finish the proof.

7 Exact checks and formal scope
The asymptotic arguments use no enumerated initial cases. The auxiliary exact
calculations take two approaches to the index. For children of sizes ni , depth sums Di
and indices wi , partitioning paths at the root gives
W =

∑(

)

wi + (n − ni )(Di + ni ) .

i

We check this against (2) on explicit trees, and against all pair distances at small
orders. An independent enumeration of rooted multisets, identifying unrooted shapes
by minimizing a parenthesis encoding over roots, gives 2288 unrooted classes through
order 13. For each we also test (6), (7) and (8) for integer parameters 2 through 6.
In the formal development, excess_identity, heavy_bound, light_bound and
light_excess prove the corresponding arithmetic on a list of component sizes with
1 ≤ sa ≤ n/2, using integer division for n/H. Relating a light edge sum to forest
depths is a separate combinatorial step proved in Section 5.

13


Lluis Eriksson

Trees with a prescribed Wiener index

7.1 Examples of the adjustment
Use the perfect binary tree of order 65535 for the core and q = 8192. The branch of
Lemma 1 then has 172031 vertices. Choose the three vertex path rooted at its centre
for z = 0, or at an end for z = 1. In the table j is the amount added to J0 in the
proof of the lemma. This decreases the full index by 2j relative to the choice J0 . The
first two examples have maximum degree three. The others have leaves added at v to
reach the indicated orders.
w

n

p

z

j

839240000000
839240000001
939430000000
939430000001
939430000000

237586
237586
262144
262144
262145

15
15
15
15
14

0
1
0
1
0

450813
569604
836132
967202
922335

In Lean, Branches.exact_edge_interval proves the binary branch construction
at every scale, including the block witnesses, the discrete slopes, overlap and the
conversion to an edge sum. For each h ≥ 0 the parameter is q = 2h+1 . The formal
mass is order plus one, and formal height counts vertices on a longest root path.
The theorem supplies a common depth sum and a common w0 with realizations of
w0 − 2i for all 0 ≤ i ≤ 22h . The theorem prescribe combines this construction with
the crossing argument for an ambient tree given the size, parity, endpoint and jump
conditions. The graph interpretation, those conditions and the asymptotic counts are
proved on paper.

References
[1] J. Fink, B. Lužar and R. Škrekovski. Some remarks on inverse Wiener index problem.
Discrete Applied Mathematics 160 (2012), 1851 to 1858.
[2] I. Gutman, Y. N. Yeh and J. C. Chen. On the sum of all distances in graphs. Tamkang
Journal of Mathematics 25 (1994), 83 to 86.
[3] M. Knor, R. Škrekovski and A. Tepeh. Mathematical aspects of Wiener index. Ars
Mathematica Contemporanea 11 (2016), 327 to 352.
[4] R. Otter. The number of trees. Annals of Mathematics 49 (1948), 583 to 599.
[5] S. Wagner. A class of trees and its Wiener index. Acta Applicandae Mathematicae 91
(2006), 119 to 132.
[6] S. G. Wagner, H. Wang and G. Yu. Molecular graphs and the inverse Wiener index
problem. Discrete Applied Mathematics 157 (2009), 1544 to 1554.
[7] H. Wang and G. Yu. All but 49 numbers are Wiener indices of trees. Acta Applicandae
Mathematicae 92 (2006), 15 to 20.

14

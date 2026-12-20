# Projective sampling of sparse random graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-18C4NR7SSK8EFRXF/](https://airr.science/papers/ARR-2026-18C4NR7SSK8EFRXF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-18C4NR7SSK8EFRXF/ARR-2026-18C4NR7SSK8EFRXF-v1.pdf](https://airr.science/papers/ARR-2026-18C4NR7SSK8EFRXF/ARR-2026-18C4NR7SSK8EFRXF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-18C4NR7SSK8EFRXF` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave115v2
- **AIRR-RATING-1.4 Screening:** 6.87/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202618c4nr7ssk8efrxf.v1](https://n2t.net/ark:/77985/a1arr202618c4nr7ssk8efrxf.v1)

## How to Cite

> Lluis Eriksson (2026). Projective sampling of sparse random graphs. AIRR.SCIENCE, ARR-2026-18C4NR7SSK8EFRXF (v1). https://airr.science/papers/ARR-2026-18C4NR7SSK8EFRXF/

```bibtex
@article{arr_2026_18c4nr7ssk8efrxf,
  author  = {Lluis Eriksson},
  title   = {{Projective sampling of sparse random graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-18C4NR7SSK8EFRXF (v1)},
  url     = {https://airr.science/papers/ARR-2026-18C4NR7SSK8EFRXF/},
}
```

## Abstract

0.8pt. At a 2017 AIM workshop Victor Veitch asked for interesting examples of projective sampling schemes for sparse graphs. We study one fixed size reformulation of that request, chosen by us. A family of laws on graphs with n vertices is given together with deletion rules, allowed to inspect the whole graph, which map the law of order n+1 exactly to the law of order n. We ask how close such a family can be to the independent edge model G(n,c/n). We prove that the total variation distance can tend to zero precisely when 0<c<1. In that range the optimal distance equals, up to every algebraic order in n, the probability b_n that some component has more edges than vertices. This probability has the classical expansion b_n=c^5(6 c)/(24(1 c)^3n)+O(n^ 2). The same deletion rules, applied to the independent edge model itself, are optimal for inducing every smaller order up to every algebraic order. The projective family is defined by a limit of kernels obtained from finite linear programs. It is not explicit, it is not a projective model of graphex type, and no efficient sampler is claimed. Exact rational computations with complete flow and cut data, and a Lean 4 file that covers only the finite algebraic steps, accompany the paper. Their scope is stated precisely in Sections~ finite and~ formal.

## Full Text

AIRR.SCIENCE · ARR-2026-18C4NR7SSK8EFRXF v1 [Mathematics] 19 Dec 2026

PROBABILITY

/

RANDOM GRAPHS

Projective sampling of sparse
random graphs
Lluis Eriksson
Abstract. At a 2017 AIM workshop Victor Veitch asked for interesting examples of
projective sampling schemes for sparse graphs. We study one fixed size reformulation of
that request, chosen by us. A family of laws on graphs with n vertices is given together
with deletion rules, allowed to inspect the whole graph, which map the law of order n + 1
exactly to the law of order n. We ask how close such a family can be to the independent
edge model G(n, c/n). We prove that the total variation distance can tend to zero precisely
when 0 < c < 1. In that range the optimal distance equals, up to every algebraic order in
n, the probability bn that some component has more edges than vertices. This probability
has the classical expansion bn = c5 (6 − c)/(24(1 − c)3 n) + O(n−2 ). The same deletion rules,
applied to the independent edge model itself, are optimal for inducing every smaller order
up to every algebraic order. The projective family is defined by a limit of kernels obtained
from finite linear programs. It is not explicit, it is not a projective model of graphex type,
and no efficient sampler is claimed. Exact rational computations with complete flow and
cut data, and a Lean 4 file that covers only the finite algebraic steps, accompany the paper.
Their scope is stated precisely in Sections 14 and 15.

1 The question, the reformulation and the results
The source. The problem list of the AIM workshop Connecting communities via the
block model contains the following entry, Problem 1.5 in the section New models and
algorithms, attributed to Victor Veitch [1]. We reproduce it in full, up to hyphenation.
For each n, let Dn be a distribution over graphs of n vertices. A projective sampling
scheme is as follows. For any k < n we have a procedure to, given a sample from
Dn , choose k vertices so that the induced subgraph is distributed according to Dk .
We would like interesting examples of such sampling schemes for sparse graphs.
More generally, we may not require the parameter n to be the number of vertices.
One example is taking a sub box for random geometric graphs. Graphons use the
sampling scheme of selecting k vertices uniformly at random.

The entry is a request for examples. It contains no conjecture and no quantitative
statement.
The reformulation studied here. We take the first formulation, with n the number of
vertices, and we add a quantitative target that is ours and not Veitch’s: the family should
approximate a prescribed sparse law, the independent edge model with fixed expected
degree parameter. Graphs are finite, simple and undirected. We work with isomorphism


Lluis Eriksson

Projective sampling of sparse random graphs

classes, or equivalently with uniformly relabelled graphs. A deletion kernel of order n is a
Markov kernel Kn from classes of order n + 1 to classes of order n such that every class
charged by Kn (G, ·) is obtained from G by deleting one vertex. The kernel may depend
on the whole graph G and may use randomness. It is implemented on a labelled graph by
choosing the class and then a vertex whose deletion gives that class, uniformly among such
vertices. A family (Dn )n≥1 of laws on classes is projective if there are deletion kernels with
Dn+1 Kn = Dn for every n ≥ 1. Composition Kn,k = Kn−1 · · · Kk , applied in decreasing
order of size, then gives consistent samples of every smaller order k.
Fix c > 0. For integers n > c write Pn for the law of G(n, c/n). Call a component
complex if it has more edges than vertices, and call a graph without complex components
a pseudoforest. Put
bn = Pn (some component is complex),

Qn = Pn ( · | pseudoforest).

All statements about Pn , Qn and bn are made for n > c only. When 0 < c < 1 this is every
n ≥ 1. Kernels are needed only in that range. Write dTV for total variation distance, the
supremum of differences of probabilities of events.
Theorem 1. Let c > 0.
1. If a projective family satisfies dTV (Dn , Pn ) → 0, then every Dn is supported on
pseudoforests, so dTV (Dn , Pn ) ≥ bn for every n > c. If c ≥ 1 then lim inf n bn > 0
and there is no such family.
2. If 0 < c < 1 there is a projective family such that for every α > 0 there is a constant
Cc,α with
dTV (Dn , Qn ) ≤ Cc,α n−α
for all n ≥ 1.
Consequently |dTV (Dn , Pn ) − bn | ≤ Cc,α n−α , so the lower bound of the first part is
attained up to every algebraic order. Its kernels delete only an isolated vertex, a leaf,
or a vertex of degree two lying on a cycle.
The size of the obstruction bn is classical in substance. We state it separately, with
credit, because the constant is what the title result is sharp against.
Proposition 1 (classical; Bagaev, Wright, Janson, Knuth, Łuczak and Pittel). For
0 < c < 1,
γ(c)
bn =
+ Oc (n−2 ),
n

γ(c)
bn − bn+1 = 2 + Oc (n−3 ),
n

c5 (6 − c)
γ(c) =
.
24(1 − c)3

In particular there is k0 (c) such that bn is strictly decreasing for n ≥ k0 (c).
The constant is c times the generating function of connected bicyclic graphs, found by
Bagaev and by Wright [13] and recorded as equation (3.6) of [7], evaluated at the tree
function value c. For the model with a fixed number m of edges the corresponding order
n2 /(n − 2m)3 of the probability of positive excess below the critical point appears in
[7, Sections 13 and 21]. We claim no novelty for Proposition 1. A short derivation for
G(n, c/n) is included in Section 5 because the proof of Theorem 1 needs the same expansion
with the cyclic part held fixed.
2


Lluis Eriksson

Projective sampling of sparse random graphs

Theorem 2. Let 0 < c < 1. There is one sequence of deletion kernels (Kn )n≥1 such that
for every α > 0 there is a constant Cc,α with
bk − bn ≤ inf dTV (Pn S, Pk ) ≤ dTV (Pn Kn,k , Pk ) ≤ bk − bn + Cc,α k −α
S

for all n > k ≥ 1. Here S ranges over all kernels that output an induced subgraph of order
k. For k ≥ k0 (c) the outer quantity bk − bn is positive. In particular the optimal error for
deletion from order k + 1 to order k is γ(c)k −2 + Oc (k −3 ).
For k < k0 (c) the difference bk − bn can be negative, as Section 14 shows numerically, and
the lower bound is then vacuous. The upper bound remains true because the finitely many
small k are absorbed into the constant. On pseudoforests the kernels of Theorem 2 are
those of Theorem 1.
Theorem 3. Let 0 < c < 1 and d = 1 − c. In the family of Theorem 1 constructed below,
the probability that the deleted vertex has degree two, from order n + 1 to order n, is
c3 (2 − 3c + 4c2 − c3 )
η(c) =
.
4(1 − c)3

η(c)
+ Oc (n−3 ),
2
n

For fixed j ≥ 3 the probability of breaking a cycle of length j is ηj n−2 + Oc,j (n−3 ) with
cj
ηj =
2

(

c3
j−1
+ 2 −c .
2d
2d
)

Moreover η(c) is a lower bound for the limit inferior of n2 times the probability of deleting
a vertex of degree at least two, for every projective family with dTV (Dn , Qn ) = O(n−4 ),
without any restriction on the allowed deletions.
What is and is not claimed. The following points delimit the contribution.
• The reformulation is ours. Veitch asked for interesting examples, with the further
option that the index need not be the vertex count. We answer a specific
approximation question at fixed vertex counts. Whether the resulting family is
an interesting example in the sense of the entry is for the reader to judge.
• The family Dn of Theorem 1 is not explicit. It is the limit Dk = limn Qn Kn,k , where
each Kn is a minimizer of a finite linear program. For rational c every kernel is
rational and computable in finite time, but the limit is not given in closed form and
we know no efficient algorithm for the kernels.
• This is not a projective sparse model in the sense of the graphex literature. There
is no latent structure and no exchangeability beyond relabelling. The deletion rule
inspects the entire graph, whereas the sampling schemes of [12, 2] select vertices
independently of the graph.
• Growing a graph by vertex births and deleting in reverse order of birth already gives
exactly projective sparse families, so mere existence of sparse examples is not the
point. The content is the sharp approximation of the independent edge law, with
the phase boundary at c = 1.
3


Lluis Eriksson

Projective sampling of sparse random graphs

• The expansion of bn is classical, as stated above. The new content is the transport
between adjacent orders in Sections 8 to 11.
• All estimates keep c fixed. Nothing is claimed uniformly as c → 1, and nothing is
claimed about exact projectivity of the conditioned laws Qn themselves.

2 Prior work
Projectivity under sampling. Shalizi and Rinaldo [10] study when the laws of a
model at different sizes are consistent under restriction to a subset of vertices, which they
call projectibility, and show that for exponential random graph models this holds only
when the sufficient statistics have separable increments. Their sampling is by a fixed
subset, independent of the graph. Sparse models with edge probability depending on
n, such as G(n, c/n), are not projective in that sense, which is the starting point of the
present question. Veitch and Roy [12] introduce the sampling scheme natural for graphex
processes: vertices are retained independently and isolated vertices are discarded, so the
sample size is random. Borgs, Chayes, Cohn and Veitch [2] explain the graphex framework
through this scheme and show that the associated invariance characterizes it. Orbanz [9]
studies the relation between subsampling algorithms and invariance. Crane and Dempsey
[3, 4] separate a network model into a data generating process and a sampling mechanism,
and develop edge exchangeable models, for which the natural sampling unit is the edge.
Spencer and Shalizi [11] construct projective sparse latent position models, in which the
index is a spatial region. In the dense case the uniform choice of k vertices is consistent
for graphon models, as the problem statement recalls.
The present paper differs from all of these in the kind of sampling allowed. The number
of vertices is prescribed at both ends, isolated vertices are kept, and the selection may
depend on the graph. This is the first formulation in the problem entry. Uniform selection
of k vertices from Pn gives edge probability c/n at order k, which is the wrong model, so
dependence on the graph is unavoidable for the target considered here.
Enumeration and tree growth. We use the classical enumeration of sparse components:
the tree function, the unicyclic series, and the bicyclic series of Bagaev and Wright [13], in
the form given by Janson, Knuth, Łuczak and Pittel [7]. The critical obstruction uses [7,
Theorem 4]. The one probabilistic input beyond this is the theorem of Fleurat [5] that
conditioned Bienaymé Galton Watson trees with log concave offspring law can be grown
one leaf at a time, which extends the construction of Luczak and Winkler [8] for subtrees
of regular trees. Janson [6] shows that such growth fails for general offspring laws, so the
Poisson structure is used in an essential way. Section 7 quotes the statement and derives
the variants we need.
What is new. The new results are the equivalence in Theorem 1, the all orders agreement
of the projective family with Qn , the simultaneous optimality in Theorem 2, and the cycle
breaking rate in Theorem 3. Their proof rests on a flow between the laws of adjacent orders
whose defect is smaller than every power of 1/n. We searched for prior proofs of these
statements and found none. This is a statement about our search and not a guarantee.

4


Lluis Eriksson

Projective sampling of sparse random graphs

3 Notation
Each letter below has one meaning throughout. Constants C, C ′ , . . . and exponents of
logarithms may change from line to line, and depend only on c, on the order J of the
expansion and on the exponent h of the logarithmic windows, unless stated otherwise.
c, d = 1 − c, ρ = ce−c , B = n − c
α
ai , A(z), D = z d/dz
a(H), πi (H) = a(H)/ai
SB , ZB,m , FB,m
βs , X
U, V , u = |U |, νj , λj , L
µ, pn
Rn (u), gs (u)
m = n − u, M = m + 1
x = (xi )i≥2 , s(x), N (x), ι
ϵ ∈ {0, 1}, l, χ
Φs , Γs , Γ, δ
Wi (x), Πi (x), Ω(x)
Ψ, Ψs , Θ
ϕ(U, V ), t = |V | − |U |
O∞ (n), L

parameter, its complement, tree weight base, Poisson
scale
exponent of an algebraic error bound
tree weights, their series, Euler derivative
weight and law of an unrooted tree shape of size i
Poisson forest size, its coefficient, conditioned forest
law
law of the size of a Poisson Galton Watson tree, a
variable with this law
cyclic collections, size, cycle counts, their means,
number of cycle sites
Poisson law of the cyclic part, its law under Qn
density factor and its expansion coefficients
forest sizes at the two orders
tree counts, their total size, their number, isolate count
shift of B, shift of size, ratio of normalizations
transfer functions, their sum, radius step
path weight, reference weight, row functional
polynomial of the cyclic difference, its parts, tail sums
weight and size increment of a cyclic move
smaller than every power, bounded by a power of
1 + log n

Precisely, O∞ (n) denotes a quantity bounded in absolute value by Cα n−α for every α > 0,
and L denotes a factor bounded by C(1 + log n)C . All measures are on countable sets and
∥ · ∥1 is the sum of absolute masses, so dTV = 21 ∥ · ∥1 for differences of probability laws.

4 Obstructions
Persistence. Let H be a fixed graph with v vertices and e > v edges. The probability
that a graph with law Pn contains an induced copy of H is at most nv (c/n)e → 0. Under
a projective family this probability is nondecreasing in n, because the sample of order n is
an induced subgraph of the sample of order n + 1. If dTV (Dn , Pn ) → 0, then for each fixed
k
(

)

Dk (contains H) ≤ lim Dn (contains H) ≤ lim Pn (contains H) + dTV (Dn , Pn ) = 0.
n→∞

n→∞

A graph of order k that is not a pseudoforest contains a complex component, which is an
induced subgraph on at most k vertices with more edges than vertices. There are finitely
many such H. Hence Dk is supported on pseudoforests and dTV (Dk , Pk ) ≥ bk . The same
argument gives the lower bound in Theorem 2: an induced subgraph of a pseudoforest is a
pseudoforest, so Pn S gives mass at most bn to graphs with a complex component, while
Pk gives mass bk .
5


Lluis Eriksson

Projective sampling of sparse random graphs

The boundary. Let c = 1. By [7, Theorem 4, case r = 0], a uniformly random graph
with n vertices and m = ⌊n/2⌋ edges has no bicyclic componentqand no component of
higher cyclic order, that is, it is a pseudoforest, with probability 2/3 + O(n−1/3 ). The
theorem is stated there for m = n/2 + O(n1/3 ) edges, for graphs and for multigraphs,
and its proof notes that the case r = 0, m = n/2 goes back to earlier work. The number
of edges of G(n, 1/n) is binomial with mean (n − 1)/2 and variance of order n, so it is
at least ⌊n/2⌋ with probability tending to 1/2. Given the number of edges the graph is
uniform, and the probability of a complex component is nondecreasing
in the number of
q
edges by the standard coupling. Therefore lim inf bn ≥ (1 − 2/3)/2 > 0 at c = 1, and
also for c > 1 by monotone coupling in the edge probability. With the previous paragraph
this proves the first part of Theorem 1.
The diamond, a complete graph on four vertices with one edge removed, has positive
probability under every Pn with n ≥ 4. So the same persistence argument shows that (Pn )
itself is not projective, even on a tail of orders, for any c > 0.

5 Component laws and the local expansion
Henceforth 0 < c < 1. Put d = 1 − c, ρ = ce−c , B = n − c and
ai =

ii−2 ρi
,
c i!

A(z) =

X

ai z i ,

D=z

i≥1

d
.
dz

Let T (ξ) = i≥1 ii−1 ξ i /i! be the rooted tree series, so that T = ξeT and T (ρ) = c on the
branch at zero. By Cayley’s formula,
P

(

)

A(z) = T (ρz) − T (ρz)2 /2 /c,

DA(z) = T (ρz)/c.

At z = 1 we have A = 1 − c/2, DA = 1, D2 A = 1/d, D3 A = 1/d3 , D4 A = (1 + 2c)/d5 .
The radius of convergence of A is z∗ = ec−1 /c > 1. Since ai+1 /ai = ρ(1 + 1/i)i−2 ,
ai+1 ≤ ϑai

(i ≥ 1),

ϑ = ce1−c < 1.

(1)

Forests. For B > 0 let xi , i ≥ 1, be independent Poisson variables with means Bai , to
P
be thought of as numbers of trees of size i, and let SB = i ixi . Write
ZB,m = [z m ]eBA(z) = eBA(1) P(SB = m).
For an unrooted tree shape H put a(H) = ρ|H| /(c aut H), where aut is the order of the
automorphism group. A shape of size i has i!/ aut H labellings, so by Cayley’s formula
these weights sum to ai over shapes of size i, and πi (H) = a(H)/ai is the law of the shape
of a uniform labelled tree. The forest law FB,m is the law of the collection of trees of size
at least two obtained as follows: condition (xi ) on SB = m and give each tree of size i an
independent shape with law πi . Equivalently, shapes H occur with independent Poisson
multiplicities of means Ba(H), conditioned on total size m. The isolates are not recorded.
P
Their number is ι = m − s(x), where s(x) = i≥2 ixi . On count vectors x = (xi )i≥2 ,
FB,m (x) =

1

(Ba1 )ι Y (Bai )xi
,
ZB,m ι! i≥2 xi !

ι = m − s(x) ≥ 0.

(2)
6


Lluis Eriksson

Projective sampling of sparse random graphs

The cyclic part. Let µ be the law of a collection U of connected unicyclic graphs C with
independent Poisson multiplicities of means ρ|C| / aut C. Equivalently, take independent
Poisson numbers νj of cycles of each length j ≥ 3 with means λj = cj /(2j), and attach to
every cycle site an independent Poisson Galton Watson tree with offspring mean c, rooted
at the site. Indeed a rooted tree shape τ has probability ρ|τ | /(c aut τ ) under the Galton
Watson law, with automorphisms fixing the root, and the 2j symmetries of a cycle account
for the factor 1/(2j). The size of such a tree has the Borel law
e−cs (cs)s−1
,
βs =
s!

βs+1
1
ρ≤
=ρ 1+
βs
s
(

s ≥ 1,

)s−1

≤ ϑ,

with mean 1/d and second moment 1/d3 . Let
L=

X

jνj ,

u = |U |,

Λ=

j≥3

X

(

)

λj = 12 − log d − c − c2 /2 .

j≥3

Thus L is the number of cycle sites and u the total number of vertices of U . For 1 < z < z∗ ,
T (ρz)j − cj
Eµ z = exp
2j
j≥3
(X

u

)

(3)

< ∞,

since T (ρz) < 1 inside the radius. Hence u and L ≤ u have exponential tails, and
µ(u > (log n)2 ) = O∞ (n).
Exact factorization. The Pn mass of the class of a pseudoforest with cyclic part U and
tree part of counts x and given shapes equals µ(U )Rn (u) times the FB,n−u mass of the
tree part, where
n
Rn (u) = n! (1 − c/n)( 2 ) (c/B)n ρ−n eBA(1)+Λ P(SB = n − u),

(4)

and Rn (u) = 0 for u > n. To check this, a class G of order n with e edges has mass
n
n!(1 − c/n)( 2 ) (c/B)e / aut G. A pseudoforest with τ tree components has e = n − τ , so each
tree contributes a factor B/c beyond the common factor (c/B)n . The group aut G factors
into the automorphism groups of the components and the factorials of the multiplicities
of repeated components. These factorials are the Poisson factorials, the tree factors are
Ba(H)ρ−|H| , the unicyclic factors are ρ|C| ρ−|C| / aut C, and summing the tree part over all
forests of size n − u gives ZB,n−u . Consequently, under Qn the cyclic part has law
pn (U ) = µ(U )

Rn (u)
,
Eµ Rn (u)

Eµ Rn (u) = 1 − bn ,

and given U the tree part has law FB,n−u .
Lemma 1.

1. There is C with P(SB = t) ≤ CB −1/2 for all B ≥ 1 and all integers t.

2. Fix h and J. For B ′ ∈ [B, B + 1] and integers t = B ′ + y with |y| ≤ (log n)h ,
s

P(SB ′ = t) =

(
)
d
−1
2
1
+
O
n
(1
+
|y|)
.
2πB ′
(

)

7


Lluis Eriksson

Projective sampling of sparse random graphs

3. Fix h and J. For 0 ≤ u ≤ (log n)h ,
Rn (u) = 1 +

J
X

(

)

n−s gs (u) + O n−J−1 (1 + u)CJ ,

s=1

where the gs are polynomials whose coefficients depend only on c. Moreover Rn (u) ≤
C for all n and u. The first coefficient is
1
d
cd +
u − u2 ,
2d
2
2
3
3c
c
c 3c − 1 dc2
c
1
∗
+
− + +
− .
g0 =
−
3
12
4
6
2
12d
2
2d

g1 (u) = g0∗ +

(

)

(5)

Proof. The characteristic function of SB has modulus exp(B i ai (cos it − 1)) ≤
exp(Ba1 (cos t − 1)) on [−π, π]. Integrating this bound in the Fourier inversion formula
gives the first part. For the other parts write t = B + x in P(SB = B + x). Outside
|θ| ≤ B −1/2 log B the Fourier
√ integral is ismaller than every inverse power by the same
bound. Inside, set θ = y/ B and κi = D A(1). The exponent is
P

√
X κi (iy)i
.
−κ2 y /2 − ixy/ B +
(i−2)/2
i≥3 i! B
2

Truncate after i = 2J + 3. The omitted exponent is bounded by CB −J−1 |y|2J+4 by
analyticity of A at one. Expand the exponential of the terms other than the Gaussian
through degree 2J + 1 in B −1/2 . These terms are uniformly o(1) on the interval for
polylogarithmic x, so the discarded part is bounded by B −J−1 times a polynomial in
1 + |x| + |y| times the
q Gaussian. Odd orders integrate to zero. Gaussian moments give the
factor multiplying d/(2πB) as a polynomial in 1/B with polynomial coefficients in x,
beginning
(
)
(
)
1
dx2
x
1 + 2c
5
−2
C
1+
−
−
+
−
+
O
B
(1
+
|x|)
.
B
2
2d
8d3
24d3
This is the second part, also with B ′ in place of B. For the third part take
q x = c − u.
By Stirling’s expansion the factor in (4) before the probability, divided by 2πn/d, has
an expansion in powers of 1/n beginning
1 + (1/12 + 3c2 /4 − c3 /6)/n. Here the power
( )
2
of 1 − c/n after extracting (c/n)n is n2 − n, the exponential factors combine to ec/2+c /4 ,
and eΛ = d−1/2 e−c/2−c /4 . Multiplying the two expansions and expanding 1/B in powers
of 1/n proves the expansion and (5). The bound Rn ≤ C follows from the first part.
2

Proof of Proposition 1. Since an attached tree has mean size 1/d and variance c/d3 , and
u is a sum of L independent sizes, (5) gives
Eµ (g1 (u) | L) = g0∗ + cL −

L(L − 1)
.
2d

(6)

The Poisson counts give EL = c3 /(2d) and EL(L−1) = (EL)2 +c3 (2−c)/(2d2 ). Substitution
yields −Eµ g1 (u) = c5 (6 − c)/(24d3 ) = γ(c). The expansion of Lemma 1 can be integrated
against µ: the remainder has polynomial growth, Rn is bounded, and by (3) the part
u > (log n)2 is O∞ (n). Hence 1 − bn = Eµ Rn (u) = 1 − γ(c)/n + O(n−2 ), and one more
order gives bn − bn+1 = γ(c)n−2 + O(n−3 ), since the coefficient of n−2 in bn is a constant.
The last assertion follows.
8


Lluis Eriksson

Projective sampling of sparse random graphs

c = T 4 (6 − T )/(24(1 − T )3 ) the bicyclic series [7, (3.6)] is
c (ρ) with W
The identity γ(c) = c W
the expected one, since to first order a complex component is a single bicyclic component.
The exact rational identity between (6) and γ is checked by machine in two independent
ways, see Sections 14 and 15.

6 Flows, couplings and deletion kernels
States. A state is a pseudoforest without isolated vertices, up to isomorphism. It fits
at order n if it has at most n vertices, and it is then identified with the class of order n
obtained by padding with isolates. Thus the laws Qn and Qn+1 both live on the countable
set of states. An ordered pair of distinct states (σ, σ ′ ) is a legal arc for the orders n and
n + 1 if σ fits at n, σ ′ fits at n + 1, and the padded σ ′ is obtained from the padded σ by
adding one vertex which is joined either to exactly one existing vertex, or to two vertices of
one tree component. In the first case the existing vertex may be an isolate of the padding,
so that a tree of size two is created. In the second case a cycle is closed and the new vertex
has degree two on it. Reversing a legal arc deletes a leaf, or a vertex of degree two on a
cycle. The loop at σ adds an isolated vertex and its reverse deletes one.
A flow is a function W on legal arcs with |W | < ∞. Its divergence is ∂W (σ) =
P
P
P
′
′
′
σ ′ W (σ, σ ), inflow less outflow. Its absolute outflow at σ is
σ ′ W (σ , σ) −
σ ′ |W (σ, σ )|.
A path of weight w is a flow equal to w on consecutive arcs σ0 → σ1 → · · · → σr and zero
elsewhere. Its divergence is w at σr and −w at σ0 . Every arc of a path is interpreted
between the same two orders. So all of σ0 , . . . , σr−1 must fit at order n, and σr at order
n + 1. All flows below are given as sums of paths. For such a flow, the phrase absolute
outflow at a state always refers to the sum of the absolute weights of the path arcs leaving
the state, which bounds the absolute outflow of the summed flow.
P

Lemma 2. Let p and q be probability laws on states fitting at orders n and n + 1. Let
W ≥ 0 be a flow whose outflow at every state σ is at most p(σ). Then there is a deletion
kernel K, deleting only isolates, leaves and vertices of degree two on cycles, with
dTV (qK, p) ≤ 12 ∥q − p − ∂W ∥1 .
Deleting from a flow arcs of total absolute weight ε changes its divergence by at most 2ε in
norm.
Proof. Put ϖ(σ, σ ′ ) = W (σ, σ ′ ) for σ =
̸ σ ′ and ϖ(σ, σ) = p(σ) − σ′ W (σ, σ ′ ) ≥ 0. This
is a coupling with first marginal p and second marginal q̃ = p + ∂W , which is therefore
a probability law on states fitting at order n + 1. Define K(σ ′ , σ) = ϖ(σ, σ ′ )/q̃(σ ′ )
when q̃(σ ′ ) > 0. On the remaining classes of order n + 1 let K perform any deletion
of the three types. One exists: a nonempty pseudoforest without isolates and leaves is
a union of cycles. Then q̃K = p and, by contraction of total variation under a kernel,
dTV (qK, p) = dTV (qK, q̃K) ≤ dTV (q, q̃). The last sentence is clear since an arc of weight
w contributes |w| to the divergence at each end.
P

The main estimate. Theorems 1 and 2 will be deduced in Section 12 from the following
statement, in which the minimum is over deletion kernels of the three types:
min dTV (Qn+1 K, Qn ) ≤ Cc,α n−α
K

for every α > 0 and all n ≥ 1.

(7)
9


Lluis Eriksson

Projective sampling of sparse random graphs

By Lemma 2 it suffices to construct, for each fixed integer J and all n ≥ n0 (c, J), a
nonnegative flow W with outflow at most Qn and ∥Qn+1 − Qn − ∂W ∥1 = O(n−J L). Small
n are absorbed in the constant since dTV ≤ 1.
The plan is as follows. Section 8 transports the tree part for a fixed cyclic part. This
uses an order one fraction c/2 of each typical row. Section 9 transports the law of the cyclic
part by moves that grow an attached tree or create a decorated cycle. Section 10 realizes
each such move by legal arcs. Section 11 combines the pieces and checks nonnegativity of
the total.

7 Growing trees one leaf at a time
The input. Fleurat [5, Theorem 1] proves the following. We quote the statement of
version 3, up to hyphenation.
Let µ be a probability measure on Z+ with 0 < µ(0) < 1. If the sequence (µ(k))k≥0
is log concave, the distributions (BGWµn )n≥1 can be coupled as a Markov process
(Tn )n≥1 such that T1 ⊂ T2 ⊂ T3 ⊂ · · · .

In [5] a plane tree is a finite nonempty subset of the Ulam Harris tree of finite words of
positive integers which is closed under taking parents and under taking siblings to the left.
The root is the empty word, ku (T ) is the number of children of u in T , the measure BGWµ
Q
gives a plane tree T the weight u∈T µ(ku (T )), and BGWµn is this measure conditioned
on T having n vertices. Log concavity there means µ(k)2 ≥ µ(k − 1)µ(k + 1) for k ≥ 1
together with the absence of internal zeros. We use the letter µ in this quotation only.
Elsewhere µ is the cyclic law.
Lemma 3. Let ϖs denote the law of the rooted unordered shape of a Poisson Galton
Watson tree of offspring mean c conditioned to have s vertices, and πs the law of the shape
of a uniform labelled tree on s vertices.
1. There is a Markov chain (τs )s≥1 of rooted shapes such that τs has law ϖs and τs+1 is
obtained from τs by attaching one new leaf, the root being unchanged.
2. There is a Markov chain (Hs )s≥1 of unrooted shapes such that Hs has law πs and
Hs+1 is obtained from Hs by attaching one new leaf.
3. Let s ≥ 1, let ζ be a finite measure on shapes of size s with ζ ≤ Cϖs , and consider
the measure on sequences (τ1 , . . . , τs ) which gives τs the measure ζ and, given τs ,
gives the earlier shapes the conditional law under the chain of the first part. Then
consecutive shapes differ by one leaf, and for each g ≤ s the marginal at size g is at
most Cϖg . The same holds for the chain of the second part with π in place of ϖ.
Proof. The Poisson law µ(k) = e−c ck /k! has 0 < µ(0) < 1, no zeros, and µ(k)2 /(µ(k −
1)µ(k + 1)) = (k + 1)/k ≥ 1. So the quoted theorem applies and gives plane trees
T1 ⊂ T2 ⊂ · · · with Ts of law BGWµs . The set Ts+1 has exactly one vertex v not in Ts . If
v had a child in Ts+1 , the child would belong to Ts , and then so would v, because Ts is
closed under taking parents. Hence v is a leaf of Ts+1 , and as a graph Ts+1 is Ts with one
pendant vertex attached. The root belongs to every Ts .
10


Lluis Eriksson

Projective sampling of sparse random graphs

Let τs be the rooted unordered shape of Ts . A rooted shape τ with outdegrees ku is the
Q
Q
shape of exactly u ku !/ aut τ plane trees, each of weight e−cs cs−1 / u ku !. Thus τs has
law proportional to 1/ aut τ , which is ϖs , in agreement with the weights ρ|τ | /(c aut τ ) of
Section 5. The pair (τs , τs+1 ) is a coupling of ϖs and ϖs+1 supported on leaf attachments.
The image of a Markov chain need not be Markov, so we define the chain of the first part
afresh: start from the one vertex shape and use the conditional law of τs+1 given τs from
this coupling as the transition at step s. By induction its marginals are ϖs .
For the second part forget the root. A rooted shape τ of size s has s!/ aut τ labellings,
so ϖs (τ ) = s!/(ss−1 aut τ ) and the rooted shape is that of a uniformly random rooted
labelled tree. Each labelled tree has s rootings. So the unrooted shape H has probability
s · (s!/ aut H)/ss−1 = πs (H). Leaf attachment is preserved, and the chain is defined from
the consecutive couplings as before.
For the third part, the marginal at size g of the described measure is
P
τs = τ ) ≤ C τ ϖs (τ )P(τg = · | τs = τ ) = Cϖg .

τ ζ(τ )P(τg = · |

P

We call the chains of Lemma 3 the rooted and the unrooted growth chain. Only the
existence of some coupling with these marginals is used, never its explicit form.

8 Transport for the forest
Throughout this section h ≥ 1 and J ≥ 1 are fixed integers, 0 ≤ u ≤ (log n)h , m = n − u,
M = m + 1 and F = FB,m . The parameters ϵ ∈ {0, 1} and 0 ≤ l ≤ (log n)h index a family
of target laws FB+ϵ,M −l . The main case is (ϵ, l) = (1, 0), the forest law at order n + 1
for the same cyclic part. The other cases will correct for changes of the cyclic part. All
constants are uniform in u, l and ϵ.
A forest path (x, i), for a count vector x and a size i ≥ 2 with s(x) + i ≤ M , is the
sequence of count vectors
x → x + e2 → x − e2 + e3 → · · · → x + ei ,
in which one marked tree grows through the sizes 2, . . . , i while the other trees stay fixed.
The first arc joins a new vertex to an isolate. The arc creating size g has source row x if
g = 2 and x + eg−1 if g ≥ 3. All rows before the last have total size at most m − 1, so the
isolate needed by the first arc exists and all intermediate states fit at order n.
Define the reference weight of the path and the row functional by
ai (Ba1 )ι Y (Bag )xg
Πi (x) =
,
ZB,m ι! g≥2 xg !

ι = M − i − s(x),

ai +

i≥2

Call a path (x, i) typical if i ≤ (log n) and, with N (x) =
2

|ι − Ba1 | ≤ n2/3 ,

Ω(x) =

X

g≥2 xg ,

X xg
g≥2 B

P

i>g ai

ag

.

(8)

P

|N (x) − B(A(1) − a1 )| ≤ n2/3 .

(9)

Call a row x′ exceptional if Ω(x′ ) > c/2 + n−1/4 . The set T = T (n, u) of retained paths
consists of the typical paths none of whose source rows is exceptional. It depends on n
and u only, not on (ϵ, l).

11


Lluis Eriksson

Projective sampling of sparse random graphs

Lemma 4. There are n0 and C, depending only on c, h, J, such that for n ≥ n0 and all
u, l, ϵ as above there are real weights Wiϵ,l (x), (x, i) ∈ T , with the following properties.
Let W ϵ,l be the flow on forest states which puts weight Wiϵ,l (x) on the path (x, i), lifted to
shapes as in Lemma 7.
1. FB+ϵ,M −l − F − ∂W ϵ,l

1

≤ Cn−J (log n)C .

2. For every (x, i) ∈ T , with χ = ZB+ϵ,M −l /ZB,m ,
(
)
Wiϵ,l (x)
− χ−1 ϵeϵA(1) − i d (l + ϵ)eϵA(1) − χ
Πi (x)
(

)

≤ Cn−1/3 (log n)C ,

and |χ − eϵA(1) | ≤ Cn−1 (log n)C . In particular |Wiϵ,l (x)| ≤ C(log n)C Πi (x), and in
the main case Wi1,0 (x) = Πi (x)(1 + θ) with |θ| ≤ Cn−1/3 (log n)C .
3. For every forest state σ, the sum of the reference weights of the arcs of retained paths
with source σ is at most (c/2 + Cn−1/4 )F (σ).
Consequently every W ϵ,l has absolute outflow at most C(log n)C F at every state, and the
main flow W 1,0 is nonnegative with outflow at most (c/2 + Cn−1/4 )F at every state.
The proof occupies the rest of this section. Steps 1 to 3 are exact identities for count
vectors. Steps 4 to 7 are estimates. Step 8 passes from counts to shapes.
Step 1. A generating identity. Mark the numbers xi of trees of each size i ≥ 2 by
variables yi and put
Ay = a1 z +

X

ai z i y i ,

Ey = eBAy ,

Z ′ = ZB+ϵ,M −l ,

χ = Z ′ /ZB,m .

i≥2

By (2), FB,m (x) = [z m y x ]Ey /ZB,m = [z M y x ] χzEy /Z ′ , and FB+ϵ,M −l (x)
[z M y x ] z l eϵAy Ey /Z ′ . So the difference of the two laws has generating polynomial
(

)

(Z ′ )−1 [z M ] Ey z l eϵAy − χz .

=
(10)

Since eϵAy − eϵA = 0ϵ (Ay − A) exp{θAy + (ϵ − θ)A} dθ, the bracket equals
R

Φ0 +

(yi − 1) ai z i z l

X
i≥2

Z ϵ
0

exp{θAy + (ϵ − θ)A} dθ,

Φ0 (z) = z l eϵA(z) − χz.

(11)

′

A factor yi − 1 in front of a series Υ in z and y means a transfer: [y x ](yi − 1)Υ =
′
′
[y x −ei ]Υ − [y x ]Υ, which is the divergence at x′ of the weights [y x ]Υ placed on the moves
x → x + ei . The scalar function Φ0 contains no marks. The next step converts it into
transfers as well, up to a negligible remainder.
Step 2. Transfer functions. For s = 0, . . . , J set
Γs =

Φs − Φs (1)
,
DA − 1

Φs+1 = (M/B − 1)Γs − B −1 DΓs ,

Γ=

J
X

Γs .

(12)

s=0

The function DA − 1 = T (ρz)/c − 1 has a simple zero at z = 1, because D2 A(1) = 1/d,
and no other zero in |z| < z∗ , because T (ρz) = c forces ρz = ce−c . So every Γs is analytic
12


Lluis Eriksson

Projective sampling of sparse random graphs

in |z| < z∗ . Since DEy = B(DAy )Ey and DAy = DA +
[z M ]D(Ey Γs ) = M [z M ]Ey Γs gives
B[z M ]Ey (DA)Γs = M [z M ]Ey Γs − [z M ]Ey DΓs − B

i
i≥2 (yi − 1)iai z , the identity

P

[z M ]Ey (yi − 1)iai z i Γs .

X
i≥2

Dividing by B and subtracting [z M ]Ey Γs , we may therefore replace Φs = Φs (1)+(DA−1)Γs ,
under the coefficient extraction [z M ]Ey (·), by
Φs (1) + Φs+1 −

(yi − 1) iai z i Γs .

(13)

X
i≥2

Iterating from s = 0 to s = J and using (11), the polynomial (10) equals exactly
( Z ϵ
)
J
X
X
1 M
l
θAy +(ϵ−θ)A
i
z
e
dθ
−
i
Γ
.
[z
]E
Φ
(1)
+
Φ
+
(y
−
1)a
z
y
s
J+1
i
i
Z′
0
s=0
i≥2
)

(

(14)

Lemma 5. Put δ = (1 + log n)−h−2 and r1 = 1 + (J + 3)δ. For n ≥ n0 and 0 ≤ s ≤ J + 1,
(

)

sup |Φs (z)| + |Γs (z)| ≤ Cn−s (log n)C ,

|z|≤r1

where ΓJ+1 is not needed and is read as zero. Consequently the coefficients γv of Γ and φv
P
P
of ΦJ+1 satisfy v (1 + v)2 |γv | ≤ C(log n)C and v |φv | ≤ Cn−J−1 (log n)C . Moreover
(

)

Γ0 (1) = d (l + ϵ)eϵA(1) − χ ,

|χ − eϵA(1) | ≤ Cn−1 (log n)C .

Proof. Let Rj = 1 + (3J + 10 − j)δ for 0 ≤ j ≤ 2J + 7, so R2J+7 = r1 , and all
these radii are below a fixed z1 < z∗ for n ≥ n0 . By the second part of Lemma 1,
χ = eϵA(1) P(SB+ϵ = M − l)/P(SB = m) satisfies the stated bound, since m − B = c − u
and M − l − B − ϵ = c − u + 1 − l − ϵ are polylogarithmic. On |z| ≤ R0 we have
h
|z|l ≤ (1 + (3J + 10)δ)(log n) ≤ C, hence |Φ0 | ≤ C.
There are δ0 > 0 and C with |DA(z) − 1| ≥ |z − 1|/(2d) for |z − 1| ≤ δ0 and
|DA(z) − 1| ≥ 1/C on the compact set {|z| ≤ z1 , |z − 1| ≥ δ0 }. On a circle |z| = Rj we
have |z − 1| ≥ Rj − 1 ≥ δ. Thus |DA − 1| ≥ δ/C on each of these circles. Since Γs is
analytic, the maximum principle gives
sup |Γs | = sup |Γs | ≤

|z|≤Rj

|z|=Rj

2C
sup |Φs |.
δ |z|≤Rj

By Cauchy’s estimate sup|z|≤Rj+1 |DΓs | ≤ (Rj /δ) sup|z|≤Rj |Γs |. Since M/B − 1 = (c + 1 −
u)/B = O(n−1 L), the definition (12) gives sup|z|≤Rj+1 |Φs+1 | ≤ Cn−1 (log n)C sup|z|≤Rj |Φs |.
Induction on s, using the radii Rs , proves the first bound on |z| ≤ RJ+1 and a fortiori on
|z| ≤ r1 . The coefficient bounds follow from Cauchy’s estimate |γv | ≤ sup|z|=r1 |Γ| r1−v and
P
2 −v
−3
2
ϵA(1)
−χ.
v (1+v) r1 ≤ Cδ . Finally Γ0 (1) = DΦ0 (1)/D A(1) and DΦ0 (1) = (l+ϵ)e
Step 3. Path weights before truncation. For every count vector x and i ≥ 2 with
s(x) + i ≤ M define
Z ϵ
ai M −i x
l
Wi (x) = ′ [z
y ] Ey z
eθAy +(ϵ−θ)A dθ − i Γ ,
Z
0
(

)

(15)
13


Lluis Eriksson

Projective sampling of sparse random graphs

and Wi (x) = 0 if s(x) + i > M , which is consistent since then the coefficient vanishes.
By the transfer rule of Step 1, the part of (14) carrying the factors yi − 1 has coefficient
P
′
′
x′
i≥2 (Wi (x − ei ) − Wi (x )) at y . Putting weight Wi (x) on every arc of the forest path
(x, i) produces exactly this divergence at the level of counts, because the path telescopes:
i
X

y x (yg − yg−1 ) = y x (yi − 1)

(y1 = 1).

g=2

The remaining part of (14) is negligible. First, by Lemma 1 there is C with
sup ZB,t /Z ′ ≤ C,
t

sup ZB+θ,t /Z ′ ≤ C
t

(0 ≤ θ ≤ 1),

(16)

because every P(SB+θ = t) is O(n−1/2 ) while P(SB+ϵ = M − l) ≥ n−1/2 /C.
Hence the measure with generating polynomial (Z ′ )−1 [z M ]Ey ΦJ+1 has norm at most
P
P
′
−J−1
(log n)C . Second, the scalar κ = s≤J Φs (1) multiplies the
v |φv |ZB,M −v /Z ≤ Cn
positive measure (Z ′ )−1 [z M ]Ey of total mass ZB,M /Z ′ . Setting all marks equal to one
in (14) annihilates the transfer terms and the left side (10), which is a difference of two
probability laws. Therefore |κ|ZB,M /Z ′ equals the absolute value of the total mass of the
ΦJ+1 term and obeys the same bound. In summary, as measures on count vectors,
FB+ϵ,M −l − FB,m − ∂W full
1

≤ Cn−J−1 (log n)C ,

(17)

where W full carries weight Wi (x) on every arc of every forest path (x, i).
Step 4. Truncation of long and atypical paths. We bound the total absolute
P
arc weight (i − 1)|Wi (x)| over the paths that are not typical. Expand (15) using the
coefficients γv of Γ and the nonnegative coefficients ψθ,v of z l e(ϵ−θ)A(z) :
ai Z ϵ X
iai X
Wi (x) = ′
ψθ,v [z M −i−v y x ]e(B+θ)Ay dθ − ′
γv [z M −i−v y x ]eBAy .
Z 0 v
Z v
Summing absolute values over all x sets the marks to one. With (16),
Lemma 5,
(
)
X
|Wi (x)| ≤ Cai 1 + i(log n)C .

(18)

v ψθ,v ≤ C and

P

x

By (1) the paths with i > (log n)2 have total absolute arc weight at most
P
C(log n)C i>(log n)2 i2 ai = O∞ (n).
Now let 2 ≤ i ≤ (log n)2 and consider the x for which (9) fails. Let V0 = ⌈(log n)h+5 ⌉. In
P
(18) the terms with v > V0 contribute in total at most Cai i v>V0 (|γv | + supθ ψθ,v ), which
is O∞ (n) by Cauchy’s estimate on the circle of radius r1 , as r1−V0 ≤ exp(−(log n)3 /C). For
v ≤ V0 note that [z t y x ]e(B+θ)Ay equals e(B+θ)A(1) times the probability, under independent
Poisson counts of means (B + θ)ag , of the event that the counts of sizes at least two are
x and the number of isolates is t − s(x). With t = M − i − v this number of isolates is
ι − v. If (9) fails and v ≤ V0 , then either the Poisson number of isolates deviates from
its mean by more than n2/3 /2, or the Poisson number N of other trees does. Both means
are of order n, so by the Chernoff bound for Poisson variables this has probability at
most exp(−n1/3 /C). No lower bound on P(S = t) is needed here: the constraint on the
√
total size is simply dropped, and the normalization costs the factor e(B+θ)A(1) /Z ′ ≤ C n.
14


Lluis Eriksson

Projective sampling of sparse random graphs

Summing over v ≤ V0 and i ≤ (log n)2 we find that the atypical paths have total absolute
arc weight O∞ (n).
Step 5. A shift lemma. The next lemma is the place where a coefficient of eBa1 z is
compared with its neighbours. It allows the ratio of consecutive coefficients to exceed one.
Lemma 6. Let 0 < δ1 ≤ 1 and let Υ(z) = v υv z v be analytic in a neighbourhood of
|z| ≤ 1 + δ1 , with |Υ| ≤ S on |z| = 1 + δ1 . Let b > 0, let ι ≥ V0 ≥ 1 be integers, and put
ω = (|ι − b| + V0 )/b. If 4ω ≤ δ1 and V0 ω ≤ 1/2, then, with (ι)v = ι(ι − 1) · · · (ι − v + 1),
P

ι
X

(ι)v
4ω
4
δ1
1+
− Υ(1) ≤ S 2 +
v
b
δ1
δ1
2
(

υv

v=0

(

)−V0 )

.

Proof. By Cauchy’s estimate |υv | ≤ S(1 + δ1 )−v . For v ≤ V0 every factor (ι − q)/b with
0 ≤ q < v lies in [1 − ω, 1 + ω], so |(ι)v /bv − 1| ≤ (1 + ω)v − 1 ≤ vωevω ≤ 2vω. Summing,
P
P
−v
≤ 4ωS/δ12 . For V0 < v ≤ ι we use only the upper
v≤V0 |υv | 2vω ≤ 2ωS
v v(1 + δ1 )
v
v
v
bound (ι)v /b ≤ (ι/b) ≤ (1 + ω) , and (1 + ω)(1 + δ1 /2) ≤ 1 + δ1 because 4ω ≤ δ1 ≤ 1.
Hence
(
)
)
(
)
X
X (
(ι)v
δ1 −v 4S
δ1 −V0
|υv | v + 1 ≤ 2S
≤
.
1+
1+
b
2
δ1
2
v>V0
v>V0
The terms of Υ(1) with v > ι are included in this tail, since ι ≥ V0 .
Step 6. The ratio on a typical path. Let (x, i) be typical, with ι = M − i − s(x)
and N = N (x). Extracting y x and then the power of z,
[z M −i y x ] Ey Γ =

Y (Bag )xg
g≥2

xg !

[z ι ] eBa1 z Γ(z) =

ι
Y (Bag )xg (Ba1 )ι X
g≥2

xg !

ι!

v=0

γv

(ι)v
.
(Ba1 )v

Apply Lemma 6 with Υ = Γ, b = Ba1 , δ1 = δ, S = C(log n)C from Lemma 5 and
V0 = ⌈(log n)h+5 ⌉. Then ω ≤ Cn−1/3 , the hypotheses hold for n ≥ n0 , and (1 + δ/2)−V0 ≤
exp(−(log n)3 /C). So the last sum equals Γ(1) + O(n−1/3 L) = Γ0 (1) + O(n−1/3 L).
Similarly, extracting y x from Ey eθAy = e(B+θ)Ay produces the factor (1 + θ/B)N :
[z

y ] Ey z e

M −i x

l θAy +(ϵ−θ)A

θ
= 1+
B
(

(Bag )xg ι Ba1 z
[z ] e
Υθ (z),
xg !
g≥2

)N Y

where Υθ (z) = z l eθa1 z+(ϵ−θ)A(z) . The function Υθ is bounded by C on |z| = 1 + δ,
uniformly in θ and l. Lemma 6 gives [z ι ]eBa1 z Υθ = ((Ba1 )ι /ι!)(Υθ (1) + O(n−1/3 L)). By
(9), (1+θ/B)N = exp(θ(A(1)−a1 ))(1+O(n−1/3 )). Since Υθ (1) = eθa1 +(ϵ−θ)A(1) , the product
is eϵA(1) (1 + O(n−1/3 L)) uniformly in θ, and the integral over [0, ϵ] is ϵeϵA(1) (1 + O(n−1/3 L)).
Comparing with (8) and recalling i ≤ (log n)2 ,
(
)
Wi (x)
= χ−1 ϵeϵA(1) − i Γ0 (1) + O(n−1/3 L).
Πi (x)

(19)

With Lemma 5 this is the second assertion of Lemma 4. In the main case Γ0 (1) =
d(eA(1) − χ) = O(n−1 L), so (19) is 1 + O(n−1/3 L). In general |Γ0 (1)| ≤ C(1 + l) and (19)
is O(L).
15


Lluis Eriksson

Projective sampling of sparse random graphs

Step 7. Rows. Let x′ be a row with ι′ = m − s(x′ ) isolates. By (2) and (8), the reference
weight of the path (x, i) divided by F (x′ ), for the arc creating size g, is
ai (ι′ )i−1 /(Ba1 )i−1 ,
g = 2, x′ = x, ι′ = ι + i − 1,
ai x′g−1 ′
(ι )i−g /(Ba1 )i−g , 3 ≤ g ≤ i, x′ = x + eg−1 , ι′ = ι + i − g.
Bag−1

(20)

On a typical path every such isolate ratio is (1 + O(n−1/3 ))i = 1 + O(n−1/3 L). Summing
(20) over the arcs of typical paths with source x′ , namely over all i ≥ 2 when g = 2, and
over g − 1 = g ′ ≥ 2 and i > g ′ otherwise, gives at most (1 + O(n−1/3 L)) Ω(x′ ). By (1) the
P
P
ratios i>g ai /ag are at most ϑ/(1 − ϑ), so Ω ≤ C on every row, because g x′g ≤ m. If x′
is not exceptional, the sum is at most c/2 + Cn−1/4 . Paths through exceptional rows are
not retained. This is the third assertion of Lemma 4 for counts.
It remains to bound the cost of removing the typical paths that pass through an
exceptional row. Under independent Poisson counts xg of means Bag ,
EΩ =

X
i≥2

ai +

XX

ai =

g≥2 i>g

c
(i − 1)ai = DA(1) − A(1) = ,
2
i≥2

X

and, with tg = i>g ai /ag ≤ C, log E exp{τ B(Ω − EΩ)} = g Bag (eτ tg − 1 − τ tg ) ≤ CBτ 2
for |τ | ≤ 1. The choice τ = n−1/4 /(2C) in Chernoff’s bound gives P(Ω > c/2 + n−1/4 ) ≤
√
√
exp(− n/C), and conditioning on SB = m costs a factor O( n) by Lemma 1. So the
exceptional rows have F mass O∞ (n). Every typical path through an exceptional row
contributes its absolute weight to the absolute outflow of that row, which by (19) and (20)
is at most C(log n)C Ω F ≤ C(log n)C F . A path has fewer than (log n)2 arcs. Therefore
the removed paths have total absolute arc weight O∞ (n).
P

P

Let Wiϵ,l (x) = Wi (x) for (x, i) ∈ T . By Steps 4 and 7 and the last sentence of Lemma 2,
the divergence of the retained flow differs from ∂W full by O∞ (n) in norm. With (17) this
proves the first assertion of Lemma 4 for counts.
Step 8. From counts to shapes.
Lemma 7. Let w(x, i) be real weights on forest paths with (i − 1)|w(x, i)| < ∞. Lift
the path (x, i) to shapes as follows. Give the background trees counted by x independent
shapes, of law πg for a tree of size g, and call the resulting collection Y . Let the marked
tree follow the unrooted growth chain H2 , . . . , Hi of Lemma 3, independently. Put weight
w(x, i)P(Y )P(Hg−1 , Hg ) on the arc from Y + Hg−1 to Y + Hg , where Y + H1 is read as
Y . Let Px′ (σ) denote the probability that independent shapes for the counts x′ form the
collection σ. Then
P

1. every lifted arc is a legal arc adding a leaf, or an edge at an isolate when g = 2;
2. the divergence of the lifted flow at a state σ with counts x′ equals Px′ (σ) times the
divergence of the count flow at x′ ;
3. the sum of |w| over the lifted arcs of all paths with source σ equals Px′ (σ) times the
sum of |w| over the count arcs of all paths with source x′ , and the same holds with
|w| replaced by any other weights attached to the paths.
16


Lluis Eriksson

Projective sampling of sparse random graphs

In particular, if two laws on forest states have the same conditional law Px′ of shapes given
counts, the ∥ · ∥1 distance between their difference and the divergence of the lifted flow
equals the corresponding distance for counts.
Proof. The first item holds because Hg is Hg−1 with a leaf attached. For the others fix a
path (x, i), a size 2 ≤ g ≤ i, and a state σ with counts x + eg . Drawing the shapes for the
counts x + eg one at a time, with the extra tree of size g drawn last, shows
X

Px (σ − H) πg (H) = Px+eg (σ),

(21)

H

where the sum is over the distinct shapes H of size g present in σ and σ − H removes one
copy. Since Hg has law πg under the chain, the lifted inflow into σ along the arc creating
P
size g is w(x, i) H Px (σ − H)πg (H) = w(x, i)Px+eg (σ). For g < i the lifted outflow from
σ along the next arc is given by the same expression, because the source of that arc is
Y + Hg with Hg again of law πg . For the first arc the outflow from a state σ with counts x
is w(x, i)Px (σ). Thus at every state the lifted inflow and outflow of each arc of each path
are Px′ (σ) times those of the count path, with the same sign. Summation over paths gives
the second and third items. The final remark follows by summing Px′ (σ) over σ.
Both FB+ϵ,M −l and F have conditional shape law Px′ given the counts. Hence Lemma 7
transfers the three assertions of Lemma 4 from counts to shapes without loss, including
the signs, since a lifted arc has the sign of its path weight. This completes the proof of
Lemma 4.
□

9 Transport for the cyclic part
The polynomial of the difference. Recall pn = µ · Rn (u)/Eµ Rn (u).
Lemma 8. Fix J ≥ 1. There are polynomials Ψ0 , . . . , ΨJ in u, with coefficients depending
only on c and with Eµ Ψs (u) = 0, such that
Ψ0 = Eµ g1 − g1 ,

Ψ=

J
X
s=0

n−s Ψs ,

pn+1 − pn − n−2 µΨ

1

≤ Cn−J−3 .

Proof. Divide the expansion of Lemma 1, taken to order J + 3, by its µ average, as formal
power series in 1/n. This gives polynomials g̃s of mean zero, with g̃1 = g1 − Eµ g1 , such
P
that Rn (u)/Eµ Rn (u) = 1 + s≤J+3 n−s g̃s (u) + O(n−J−4 (1 + u)C ) for u ≤ (log n)2 . Subtract
this from the same expression at n + 1 and expand (n + 1)−s − n−s in powers of 1/n.
P
The result is n−2 times −g̃1 + s≥1 n−s Ψs , where each Ψs is a fixed linear combination
of g̃1 , . . . , g̃s+1 , up to O(n−J−3 (1 + u)C ). Integrating against µ over u ≤ (log n)2 gives
the bound. The part u > (log n)2 has mass O∞ (n) under pn , pn+1 and µ|Ψ|, because the
densities are bounded and by (3).
A growth move replaces a cyclic collection U by a collection V obtained by attaching
one leaf to a vertex of U . A creation move of length j is given by U and a sequence
(τ1 , . . . , τj ) of rooted tree shapes. It replaces U by V = U + C, where C is the unicyclic
component formed by a cycle of length j whose consecutive sites carry τ1 , . . . , τj . Write
PGW (τ ) = ρ|τ | /(c aut τ ).
17


Lluis Eriksson

Projective sampling of sparse random graphs

Lemma 9. Fix J ≥ 1 and put Tn = (log n)2 . There are n0 , C and q, depending only on c
and J, such that for n ≥ n0 there is a nonnegative weight ϕ on growth moves and creation
moves between collections of size at most Tn with the following properties.
1. ∥µΨ − ∂ϕ∥1 ≤ C exp(−Tn /C).
2. For every U , the total weight of the moves out of U and into U is at most C(1 +
u)q µ(U ).
3. A creation move of length j out of U with trees (τ1 , . . . , τj ) has weight at most
C(1 + u + j) µ(U ) λj
q

j
Y

PGW (τi ).

i=1

The proof occupies this section. It gives explicit lower bounds for the leading weights,
namely (24) and (27), and explicit polynomial bounds for everything else.
An ordered representation. Let µ̂ be the law of ω = ((νj )j≥3 ; τ1 , . . . , τL ), where the νj
P
are independent Poisson with means λj , L = j jνj , and the τi are independent with law
PGW . The sites 1, . . . , L are assigned to cycles in a fixed way: cycles are listed by increasing
length, cycles of equal length in order, and each cycle receives a block of consecutive sites
in cyclic order. Let U (ω) be the resulting collection. By Section 5 the image of µ̂ is µ.
The function Ψ(u(ω)) depends on ω only through the counts νj and the sizes si = |τi |.
Reveal the coordinates in the order ν3 , ν4 , . . . and then s1 , . . . , sL . Since EΨ = 0, the
function Ψ is the sum of the increments of its conditional expectations,
Ψ=

X

∆j +

L
X

∆′i ,

(22)

i=1

j≥3

where ∆j = E(Ψ | ν3 , . . . , νj ) − E(Ψ | ν3 , . . . , νj−1 ) and ∆′i = E(Ψ | ν, s1 , . . . , si ) − E(Ψ |
ν, s1 , . . . , si−1 ). The second sum is finite given the counts. The first converges in L1 (µ̂),
absolutely by the bound (25) below. The shapes given the sizes carry no increment.
Lemma 10. Let (ps )s≥s0 be a probability law on the integers s ≥ s0 and let f satisfy
P
¯ Ps ps f (s) and
s ps (1 + s)|f (s)| < ∞. Put f =
Θs =

X

pt f (t) − f¯ ,
(

)

s ≥ s0 − 1.

(23)

t>s

P
Then Θs0 −1 = 0, Θs−1 − Θs = ps (f (s) − f¯), and s |Θs | < ∞. If f (s) ≤ f¯ for s ≤ s1 and
f (s) ≥ f¯ for s > s1 , then Θs ≥ 0 for all s.

Proof. The first two claims are immediate and s |Θs | ≤ t pt |f (t) − f¯|(t − s0 ). For the
P
last, if s ≥ s1 all terms of Θs are nonnegative, and if s < s1 then Θs = − t≤s pt (f (t)− f¯) ≥
0.
P

P

Thus placing weight Θs on the step s → s+1 of a single coordinate produces the divergence
ps (f (s) − f¯). We apply this to each coordinate, conditionally on the past, and keep the
other coordinates fixed or sampled from their conditional law.
Count coordinates. Fix j ≥ 3 and a past (ν3 , . . . , νj−1 ) with l = i<j iνi . Let
f (k) = E(Ψ | past, νj = k), which depends on the past only through l, and let Θk be given
P
by (23) for the Poisson law poλj (k) = e−λj λkj /k!. Write L>j = i>j iνi .
P

18


Lluis Eriksson

Projective sampling of sparse random graphs

Lemma 11. There are C1 and q1 , depending only on c and J, such that for all n ≥ 1,
j ≥ 3, l ≥ 0 and k ≥ 0,
j2
Θk
= λj
(k+λj )+ζj,l +ϑj,l (k) ,
poλj (k)
2d
(

)

2l + 2EL>j + j − 1
ζj,l = j
−c ≥ 3d, (24)
2d
(

)

with |ϑj,l (k)| ≤ C1 n−1 (1 + l + j + k)q1 . Consequently
Θk ≥ 0 whenever C1 (1+l+j+k)q1 ≤ 3dn,

|Θk | ≤ C1 λj (1+l+j+k)q1 poλj (k) always.
(25)

Proof. Falling factorials. For r ≥ 0 and f (k) = (k)r we have f¯ = λr and
Θk = poλ (k) λ

r−1
X

(k)b λr−1−b .

(26)

b=0

Indeed, call the right side Θ̃k and its sum Sr (k). Since λ poλ (k − 1) = k poλ (k) and
k(k − 1)b = (k)b+1 , the difference Θ̃k−1 − Θ̃k equals poλ (k)(kSr (k − 1) − λSr (k)), and
the bracket telescopes to (k)r − λr . Both Θk and Θ̃k tend to zero and have the same
differences, so they agree.
The leading term. Given L, the size u is a sum of L independent Borel variables,
so by (6), E(Ψ0 | L) = L(L − 1)/(2d) − cL up to an additive constant. Substituting
L = l + jk + L>j and averaging over the independent variable L>j gives, up to a constant
in k,
j2
k(k − 1) + ζj,l k.
E(Ψ0 | past, νj = k) =
2d
j2
By (26) with r = 2 and r = 1 its tail ratio is λj ( 2d
(k + λj ) + ζj,l ). Also ζj,l ≥ j((j −
1)/(2d) − c) ≥ 3(1/d − c) ≥ 3d, because j ≥ 3 and 1/d ≥ 1 > c.
Higher terms. Let q0 be the largest degree of Ψ0 , . . . , ΨJ . For 1 ≤ s ≤ J the function
Gs (L) = E(Ψs (u) | L) is a polynomial in L of degree at most q0 , since moments of a
sum of L independent copies of a variable with all moments are polynomials in L, and
|Gs (L)| ≤ C(1 + L)q0 by Minkowski’s inequality. The moments of L>j are bounded by
those of L, uniformly in j. Hence fs (k) = EGs (l + jk + L>j ) is a polynomial in k of degree
P
at most q0 with |fs (k)| ≤ C(1 + l + jk)q0 . Write fs (k) = r≤q0 φr (k)r . Newton’s formula
P
φr = b≤r (−1)r−b fs (b)/(b!(r − b)!) gives |φr | ≤ C(1 + l + j)q0 . By (26) and λj ≤ 1, the tail
P
ratio of fs is at most λj r |φr | r(1 + k)r−1 ≤ Cλj (1 + l + j)q0 (1 + k)q0 in absolute value.
Summing over 1 ≤ s ≤ J with the factors n−s proves the bound on ϑ with q1 = 2q0 . The
second bound in (25) includes the leading term, which is at most Cλj (1 + l + j + k)3 .
Tree coordinates. Fix counts with L ≥ 3 sites, a site i, and revealed sizes s1 , . . . , si−1
with sum R. Let f (s) = E(Ψ | ν, s1 , . . . , si−1 , si = s) and let Θs be given by (23) for the
Borel law β.
Lemma 12. There are C2 and q2 , depending only on c and J, such that for all n ≥ 1, all
such pasts and all s ≥ 1,
Θs
≥ κ0 − C2 n−1 (1 + R + L + s)q2 ,
βs

κ0 =

ρd
c(1 − c)e−c
=
,
2
2

(27)

and |Θs | ≤ C2 (1 + R + L + s)q2 βs .
19


Lluis Eriksson

Projective sampling of sparse random graphs

Proof. The leading term. By (5), Ψ0 (u) = 12 Ξ(u) up to a constant, where Ξ(u) =
du2 − (1/d + 2cd)u. The sizes at the sites after i are independent Borel variables with sum
S ′ of mean (L − i)/d. So EΞ(R + s + S ′ ) = Ξ(s + r) + d Var S ′ with
r = R + (L − i)/d ≥ 2.
The inequality holds because there are L − 1 ≥ 2 other sites, each contributing at least one
to r, as a revealed size or as a mean 1/d ≥ 1. Put g(t) = Ξ(t + r) − EΞ(X + r), where X
has law β, so that the leading part of f (t) − f¯ is 12 g(t). Using EX = 1/d and EX 2 = 1/d3 ,
(

)

g(1) = −c 1/d + 1 − 2c + 2r ≤ −4c < 0.

(28)

The function g is a quadratic polynomial with leading coefficient d > 0, hence convex, and
P
Eg(X) = 0. Let Θ0s = t>s βt g(t). We claim Θ0s ≥ ρd βs for every s ≥ 1.
Suppose first g(s) < 0. By convexity and g(1) < 0, g(t) < 0 for 1 ≤ t ≤ s. Since the
P
total is zero, Θ0s = − t≤s βt g(t) ≥ −β1 g(1) ≥ 4ce−c = 4ρ ≥ ρd βs .
Suppose now g(s) ≥ 0, so s ≥ 2. Writing g(t) = dt2 + bt + e, we have 0 < g(s) − g(1) =
(s − 1)(d(s + 1) + b), hence d(s + 1) + b > 0 and
g(s + 1) − g(s) = d(2s + 1) + b > ds ≥ d.
By convexity g(t) ≥ g(s+1) > d for all t > s. Therefore Θ0s ≥ βs+1 g(s+1) ≥ dβs+1 ≥ ρd βs ,
by the lower ratio bound for the Borel law. This proves the claim, and the leading part of
Θs /βs is at least ρd/2.
Higher terms and upper bounds. For 0 ≤ s′ ≤ J, fs′ (t) = EΨs′ (R + t + S ′ ) satisfies
|fs′ (t)| ≤ C(1 + R + L + t)q0 by Minkowski’s inequality. The upper ratio bound βt+1 ≤ ϑβt
gives
X βt (
t>s βs

fs′ (t) − f¯s′

)

≤

X

ϑv |fs′ (s + v)| + |f¯s′ | ≤ C(1 + R + L + s)q0 .
)

(

v≥1
′

Summing over 1 ≤ s′ ≤ J with the factors n−s gives the error term in (27), and including
s′ = 0 gives the upper bound, with q2 = q0 .
The flow in the ordered representation. For a count coordinate j put weight
P(past) Θk P(νi , i > j)

Y
old sites

PGW (τ )

j
Y

PGW (τi′ )

i=1

on the arc from ω, with νj = k, to the configuration ω ′ obtained by appending a new cycle
of length j with trees τ1′ , . . . , τj′ after the existing cycles of that length. All other counts
and trees are unchanged. Given the counts up to j, the remaining coordinates of ω and of
ω ′ have exactly their conditional laws. By Lemma 10 the divergence of these arcs at ω ′ is
µ̂(ω ′ )∆j (ω ′ ).
For a tree coordinate i put weight
P(ν)

Y

PGW (τi′ ) Θs P(τs = τ, τs+1 = τ ′ )

i′ ̸=i

20


Lluis Eriksson

Projective sampling of sparse random graphs

on the arc that replaces the tree τ of size s at site i by τ ′ , where (τs ) is the rooted growth
chain of Lemma 3. Since τs has law ϖs and PGW (τ ) = βs ϖs (τ ), Lemma 10 shows that the
divergence at ω ′ is µ̂(ω ′ )∆′i (ω ′ ).
Polynomial bounds and the accounting of discarded mass. Let ω have size u. Its
absolute outflow along count arcs is, by (25),
µ̂(ω)

X
|Θνj |
λj (1 + j)q1 ≤ C(1 + u)q1 µ̂(ω),
≤ C1 µ̂(ω)(1 + 2u)q1
po
(ν
)
λj j
j≥3
j≥3
X

since l + jνj ≤ L ≤ u and j λj j q1 < ∞. Along tree arcs it is at most µ̂(ω) i≤L C2 (1 +
2u + si )q2 ≤ C(1 + u)q2 +1 µ̂(ω). The absolute inflow at ω ′ along the count arc of coordinate
j, which exists when νj (ω ′ ) = k + 1 ≥ 1, is
P

µ̂(ω ′ )

P

|Θk |
k + 1 |Θk |
= µ̂(ω ′ )
≤ C1 (k + 1)(1 + 2u)q1 µ̂(ω ′ ),
poλj (k + 1)
λj poλj (k)

and there are at most u such coordinates. The absolute inflow along the tree arc at a site
of size s + 1 ≥ 2 is µ̂(ω ′ )|Θs |/βs+1 ≤ ρ−1 C2 (1 + 3u)q2 µ̂(ω ′ ), and there are at most u sites.
Altogether, with q = max(q1 , q2 ) + 2,
absolute inflow and outflow at ω ≤ C(1 + u)q µ̂(ω).

(29)

In particular the arcs are absolutely summable, and by (22) the divergence of the whole
signed flow is µ̂Ψ.
Now discard every arc whose target has size larger than Tn . Sources are smaller than
targets, so the retained arcs have both ends of size at most Tn . The discarded arcs have
total absolute weight at most the absolute inflow into configurations of size above Tn ,
which by (29) and (3) is at most
C

X

(1 + t)q µ(u = t) ≤ C ′ exp(−Tn /C ′ ).

(30)

t>Tn

On a retained count arc l + j(k + 1) ≤ Tn , and on a retained tree arc R + L + s ≤ 2Tn . So
by (25) and (27) every retained arc has nonnegative weight as soon as
C1 (1 + 2Tn )q1 ≤ 3dn

and

C2 (1 + 2Tn )q2 ≤ κ0 n,

which holds for n ≥ n0 (c, J).
Aggregation over representations. Map each retained arc ω → ω ′ to the move
U (ω) → U (ω ′ ). A count arc becomes a creation move and a tree arc a growth move.
Let ϕ be the image weight. The image of a nonnegative flow is nonnegative. Divergence
commutes with taking images, and the image of µ̂Ψ is µΨ, so the first assertion of Lemma 9
follows from (30) and Lemma 2. The bounds (29) depend on ω only through u, so summing
them over the fibre of U gives the second assertion. For the third, the count arc out of
Q
ω with new trees (τi′ ) has weight µ̂(ω)(Θk / poλj (k)) i PGW (τi′ ), which by (25) is at most
Q
C1 (1 + 2u + j)q1 µ̂(ω)λj i PGW (τi′ ), and we sum over the fibre. This proves Lemma 9. □

21


Lluis Eriksson

Projective sampling of sparse random graphs

10 Realizing a cyclic move by legal arcs
Fix J and n ≥ n0 , and let ϕ be the weight of Lemma 9. Let U → V be a move,
u = |U | ≤ Tn , t = |V | − u ≤ Tn and m = n − u. The move receives mass n−2 ϕ and is
carried out with the same background forest at both ends, sampled from
F U,V = FB,m+1−t .

(31)

Growth moves. Here t = 1. For a forest state y put weight n−2 ϕ(U, V )FB,m (y) on the
arc (U, y) → (V, y). It adds a leaf and is legal.
Creation moves. Let the move have length j and trees (τ1 , . . . , τj ). Put s = |τ1 | + · · · +
|τj−1 | ≥ 2 and b = |τj | ≥ 1, so t = s + b. Joining the roots of τ1 , . . . , τj−1 along a path
gives a tree H of size s with two ordered marked vertices, the roots of τ1 and τj−1 , at
distance j − 2. For a background y with law (31) the move is realized by the following
path of t − 1 arcs.
1. Keep U fixed and grow a tree through sizes 2, . . . , s along the unrooted growth chain
conditioned on its terminal shape being that of H, as in the third part of Lemma 3.
The first arc joins a new vertex to an isolate. The states are (U, y + Hg ) for 2 ≤ g ≤ s,
with Hs = H.
2. Add a vertex adjacent to the two marks of H. This closes a cycle of length j whose
last site carries a single vertex. The state is (U + C1 , y).
3. Grow the tree at the last site from size one to size b along the rooted growth chain
conditioned on its terminal shape τj . The states are (U + Cg , y) for 1 ≤ g ≤ b, where
Cg has last decoration of size g, and U + Cb = V .

−→

Marked tree

−→

Cycle closure

Final decoration

In this example j = 4, s = 4, b = 2 and t = 6. The rings identify the two marks.

Every arc is legal. Under (31) the background has at most m + 1 − t vertices. So the last
state has at most n + 1 vertices, every earlier state has at most n, and at order n the first
source has at least t − 1 ≥ 2 isolates. The path has divergence n−2 ϕ F U,V (y) at (V, y) and
the opposite at (U, y).
Why a long cycle is not expensive. The tuples (τ1 , . . . , τj−1 ) of total size s correspond
bijectively to isomorphism classes of trees of size s with an ordered pair of marks at distance
j − 2. An automorphism fixing both marks fixes the path between them pointwise, so the
Q
stabilizer of the marks has order i<j aut τi . For an unrooted shape H of size s, the orbit
formula gives
1
#{ordered pairs at distance j − 2 in H}
s2
=
≤
,
aut H
aut H
marks on H i<j aut τi
X

Y

22


Lluis Eriksson

Projective sampling of sparse random graphs

where the sum is over classes of marked trees with underlying shape H. Multiplying by
λj ρs /cj−1 ,
X
Y
c2 s 2
a(H).
(32)
λj
PGW (τi ) ≤
2j
marks on H i<j
Thus the tree that must be grown before the cycle closes is, up to the factor c2 s2 /(2j),
no more costly than a tree of the forest law. Requiring a bare path of length j instead
would lose a factor exponential in j. The labelled form of this count, that the number
of labelled trees on s vertices with an ordered pair at distance j − 2 is s! [z s ]T (z)j−1 =
(j − 1) ss−j s!/(s − j + 1)!, is confirmed by enumeration for s ≤ 7 in Section 14.
Lemma 13. Discard the lifted paths whose background has an isolate count ι = m + 1 −
t − s(y) with |ι − Ba1 | > n2/3 . Their total absolute arc weight is n−2 O∞ (n). After this, the
total weight of the lifted arcs leaving any state (U ′ , x) is at most Cn−2 (log n)C Qn (U ′ , x).
Proof. A path has fewer than Tn arcs and the moves have total weight at most C(log n)C
√
by Lemma 9. As in Step 4 of Section 8, FB,m′ (|ι − Ba1 | > n2/3 ) ≤ C n exp(−n1/3 /C) for
m′ = m + 1 − t. This gives the first claim. For retained backgrounds and 0 ≤ v ≤ Tn , by
(2) and Lemma 1,
FB,m′ (y)
ZB,m′ +v (ι + v)!
=
·
= 1 + O(n−1/3 L).
FB,m′ +v (y)
ZB,m′ ι! (Ba1 )v

(33)

Also pn (U ) ≥ µ(U )/C for u ≤ 2Tn , since Rn (u) = 1 + O(n−1 L). We check the three kinds
of source rows.
Initial rows.

The arcs leaving (U, y) at the start of a path have total weight

P
n−2 V ϕ(U, V )FB,m+1−t (y). By (33) with v = t − 1 and the second part of Lemma 9, this
is at most Cn−2 (log n)C µ(U )FB,m (y).

Before closure. Fix j, s, b and a size 2 ≤ g ≤ s. By the third part of Lemma 9 and
(32), summing over the marks and over τj of size b, the terminal shape H of the marked
tree has measure at most C(log n)C µ(U )a(H) = C(log n)C µ(U )as πs (H). By the third
part of Lemma 3 the shape at size g has measure at most C(log n)C µ(U )as πg (Hg ) ≤
C(log n)C µ(U )a(Hg ), because as ≤ ag by (1). Hence the arcs leaving a row (U, x) in which
a tree of shape Hg is the marked tree have weight at most
Cn−2 (log n)C µ(U ) a(Hg ) FB,m+1−t (x − Hg ).
On the other hand, by the Poisson form of the forest law for shapes, with xHg the
multiplicity of Hg in x,
FB,m (x) = FB,m−g (x − Hg )

ZB,m−g Ba(Hg )
.
ZB,m
xH g

By (33) with m′ = m + 1 − t and v = t − 1 − g ≥ 0, the weight is at most
Cn−2 (log n)C µ(U )FB,m (x) xHg /B. Summing over the distinct shapes in x that may play
P
the role of the marked tree gives a factor H xH /B ≤ n/B ≤ C, and there are at most
Tn4 choices of (j, s, b, g).

23


Lluis Eriksson

Projective sampling of sparse random graphs

After closure. Consider a row (U ′ , y) with U ′ = U + Cg and 1 ≤ g < b. By the third
parts of Lemmas 9 and 3, and since βb ≤ βg , the paths through this row with given b have
measure at most
Cn−2 (log n)C µ(U ) λj

Y

PGW (τi ) PGW (τ (g) ) FB,m+1−t (y),

i<j

where τ (g) is the current last decoration. Summing λj PGW over the sequences that
represent a given unicyclic component C gives its Poisson rate ρ|C| / aut C, and µ(U ′ −
C)ρ|C| / aut C = µ(U ′ ) times the multiplicity of C in U ′ . So the sum over all (U, Cg )
with U + Cg = U ′ is at most u′ µ(U ′ ). The forest law of Qn at U ′ is FB,m−s−g , and (33)
applies with m′ = m + 1 − t and v = b − g − 1 ≥ 0. Summing over b ≤ Tn gives at most
Cn−2 (log n)C µ(U ′ )FB,n−u′ (y).
Q

11 Combining the two transports
Proposition 2. Fix J ≥ 1. There are n0 and C such that for n ≥ n0 there is a nonnegative
flow W on states with outflow at most (c/2 + Cn−1/4 ) Qn at every state and
∥Qn+1 − Qn − ∂W ∥1 ≤ Cn−J (log n)C .
Since c/2 < 1/2, Lemma 2 applies and gives (7): the minimizing kernel does at least as
well as the kernel built from W for every J, so one choice of kernels serves all precisions.
Proof. Construction. Call U retained if u ≤ Tn = (log n)2 . For a retained U let e range
over the moves of Lemma 9 incident to U , with mass ve = n−2 ϕ(e), sign σe = 1 for moves
into U and σe = −1 for moves out of U , and size increment te . Apply Lemma 4 with
h = 2, m = n − u and the given J, and put, on the states (U, ·),
W U = pn+1 (U ) W 1,0 −

X

σe ve W 0,le ,

e∋U

{
{0,

e into U,
le = {
te , e out of U.

(34)

Let W lift be the lifted flow of Section 10 after the discard of Lemma 13, and W =
P
W lift + U W U over retained U .
The target. With F = FB,n−u and F + = FB+1,n+1−u , the difference of the two laws on
the states (U, ·) is
pn+1 (U )F + − pn (U )F = pn+1 (U )(F + − F ) + (pn+1 (U ) − pn (U ))F.

(35)

States with u > Tn carry no flow and have total mass O∞ (n) at both orders.
Divergence. By Section 10, before the discard the lifted flow has divergence e∋U σe ve F e
on (U, ·), where F e is the background law (31) of e. For a move into U from a collection
of size u − te this law is FB,n+1−u = FB,M . For a move out of U it is FB,M −te . These are
exactly the laws FB+ϵ,M −l with (ϵ, l) = (0, le ). By the first part of Lemma 4,
P

∂W U = pn+1 (U )(F + − F ) −

X

σe ve (F e − F ) + EU ,

e∋U

24


Lluis Eriksson

Projective sampling of sparse random graphs

with ∥EU ∥1 ≤ (pn+1 (U ) + e∋U ve ) Cn−J (log n)C . Adding the lifted divergence, the terms
F e cancel and there remains
P

pn+1 (U )(F + − F ) +

(X

)

σe ve F + EU .

e∋U

Now

e∋U σe ve = n

P

X

−2

∂ϕ(U ), and by Lemmas 8 and 9

n−2 ∂ϕ(U ) − (pn+1 (U ) − pn (U )) ≤ Cn−J−3 + Cn−2 exp(−Tn /C).

U

Comparing with (35) and summing over U , using U pn+1 (U ) ≤ 1 and U e∋U ve ≤
Cn−2 (log n)C from the second part of Lemma 9, proves the norm bound. The discard of
Lemma 13 costs n−2 O∞ (n).
P

P P

Sign. This is the point where an absolute bound on the corrections would not suffice:
erasing their negative arcs would leave an error of polynomial size only. Instead, all the
flows in (34) are sums over the same set T (n, u) of retained paths, with the same B, m
and J, the same typicality tests (9), the same cutoff of sizes, the same exceptional rows
and the same lifting to shapes. Therefore W U gives the path (x, i) ∈ T (n, u) the single
weight
X
pn+1 (U ) Wi1,0 (x) −
σe ve Wi0,le (x).
e∋U

By the second part of Lemma 4, Wi1,0 (x) ≥ 43 Πi (x) and |Wi0,le (x)| ≤ C(log n)C Πi (x) with
P
the same positive reference weight Πi (x). By Lemma 9, e∋U ve ≤ Cn−2 (log n)C µ(U ), while
pn+1 (U ) ≥ µ(U )/2. So the weight is at least Πi (x)µ(U )(3/8−Cn−2 (log n)C ) > 0 for n ≥ n0 .
It is also at most (1 + Cn−1/3 (log n)C ) pn (U ) Πi (x), because pn+1 (U )/pn (U ) = 1 + O(n−2 L)
by Lemma 1. The lifted flow is nonnegative by construction.

Outflow. By the upper bound just proved and the third part of Lemma 4, the outflow
of W U at (U, σ) is at most (1 + Cn−1/3 (log n)C )(c/2 + Cn−1/4 ) pn (U )F (σ). By Lemma 13
the outflow of W lift is at most Cn−2 (log n)C Qn .
Ledger of discarded mass. Every truncation in the construction is listed here with its
cost in ∥ · ∥1 , relative to a unit of transported mass where applicable.
What is discarded

Where

Cost

remainder ΦJ+1 and the scalars Φs (1)
forest paths with i > (log n)2
forest paths violating (9)
forest paths through exceptional rows
terms of pn+1 − pn beyond order J
cyclic arcs with target larger than (log n)2
lifted paths with atypical background
cyclic states larger than (log n)2

Step 3, (17)
Step 4
Step 4
Step 7
Lemma 8
(30)
Lemma 13
Proposition 2

Cn−J−1 (log n)C
O∞ (n)
√
C n exp(−n1/3 /C)
√
√
C(log n)C n exp(− n/C)
Cn−J−3
Cn−2 exp(−(log n)2 /C)
n−2 O∞ (n)
O∞ (n)

12 Complex inputs and proof of the theorems
Mass of a complex collection. For a graph that is not a pseudoforest, let W be the
collection of all its components containing a cycle, unicyclic or complex, let w = |W| and
25


Lluis Eriksson

Projective sampling of sparse random graphs

let ex(W) ≥ 1 be the number of its edges less the number of its vertices. The computation
leading to (4) gives, for the Pn mass of the event that the cyclic and complex components
form W,
( )ex(W)
c
ρw
Rn (w),
mn (W) = e−Λ
aut W B
and the remaining forest has law FB,n−w . If w ≤ (log n)4 , then by Lemma 1
)
mn+1 (W)
B (
≤
1 + O(n−2 L) < 1
mn (W)
B+1

(n ≥ n1 ).

(36)

Large collections are negligible. We claim Pn (w > (log n)4 ) = O∞ (n). The
exploration of the component of a vertex is dominated by a branching process with
offspring law Bin(n, c/n). If the component has at least s vertices, the sum of the
first s offspring numbers less one each is nonnegative. Its moment generating function at
t = − log c > 0 is at most exp(s(c(et − 1) − t)) = exp(−s(c − 1 − log c)) and c − 1 − log c > 0.
A union bound over the vertices shows that all components have at most (log n)2 vertices
outside an event of probability O∞ (n). The expected number of sets of k pairwise vertex
disjoint cycles is at most Λk /k!, by counting ordered vertex lists. With k = ⌊(log n)2 ⌋ this
is O∞ (n), and the number of components containing a cycle is at most the largest such k.
The kernels on complex graphs. Let G have order n + 1 and a complex component,
with collection W. If its forest part is empty, Kn deletes an arbitrary vertex. Otherwise Kn
leaves W untouched and deletes an isolate or a leaf of the forest part according to a kernel,
depending on w only, that minimizes dTV (FB+1,n+1−w K, FB,n−w ) over such deletions. Ties
are broken lexicographically. On pseudoforests Kn is a minimizer in (7). All these are
finite linear programs. For rational c their data are rational.
By the main case of Lemma 4 with h = 4 and the proof of Lemma 2, restricted to forest
states, the minimum is O∞ (n) uniformly for w ≤ (log n)4 .
Proof of Theorem 2. Write Pn+1 as (1 − bn+1 )Qn+1 plus the sum over W of mn+1 (W)
times the law FB+1,n+1−w of the forest part. Apply Kn . By (7) the first part becomes
(1 − bn+1 )Qn up to O∞ (n) in norm, and
(1 − bn+1 )Qn ≤ (1 − bn )Qn + (bn − bn+1 )+ Qn .
For w ≤ (log n)4 the part with collection W becomes mn+1 (W)FB,n−w up to
mn+1 (W)O∞ (n), and this is at most mn (W)FB,n−w by (36), which is the corresponding
part of Pn . The parts with w > (log n)4 have total mass O∞ (n). Hence the positive part
of Pn+1 Kn − Pn has mass at most (bn − bn+1 )+ + O∞ (n), that is,
dTV (Pn+1 Kn , Pn ) ≤ (bn − bn+1 )+ + Cα n−α−1

(n ≥ 1),

after enlarging the constant to cover n < n1 . By contraction and the triangle inequality,
dTV (Pn Kn,k , Pk ) ≤

n−1
X
i=k

dTV (Pi+1 Ki , Pi ) ≤ bk − bn +

X
i≥k

(bi+1 − bi )+ + Cα

X

i−α−1 .

i≥k

The middle sum vanishes for k ≥ k0 (c) by Proposition 1, and for k < k0 (c) it is at most
k0 (c) ≤ k0 (c)1+α k −α . The lower bound was proved in Section 4. The last sentence of the
theorem follows from Proposition 1.
26


Lluis Eriksson

Projective sampling of sparse random graphs

Proof of Theorem 1, second part. Let εn = dTV (Qn+1 Kn , Qn ) ≤ Cα n−α−1 by (7). For
fixed k the laws Qn Kn,k , n > k, live on the finite set of classes of order k, and by
contraction
(

)

dTV (Qn+1 Kn+1,k , Qn Kn,k ) = dTV (Qn+1 Kn )Kn,k , Qn Kn,k ≤ εn .
These are summable, so Dk = limn Qn Kn,k exists and dTV (Dk , Qk ) ≤ n≥k εn ≤ Cα k −α .
Since Kk−1 is a kernel between finite sets, Dk Kk−1 = limn Qn Kn,k Kk−1 = Dk−1 . So the
family is projective. Finally dTV (Pk , Qk ) = bk , which gives the second inequality of the
theorem. The kernels on pseudoforests use only the three types of deletion.
P

13 How often must sampling break a cycle?
An isolate or leaf deletion preserves every cycle. On a pseudoforest, deleting a vertex of
degree two on a cycle destroys exactly that cycle, and no deletion destroys more than one
cycle or creates one. Thus the frequency of cycle breaking is determined by the marginals.
Proof of Theorem 3. Let (Dn ) be projective with dTV (Dn , Qn ) = O(n−4 ). By the
persistence argument of Section 4, applied with Qn in place of Pn , it is supported on
pseudoforests. Let Y be the number of cycles of length j, or the total number of cycles.
Then 0 ≤ Y ≤ n, so EDn Y = EQn Y +O(n−3 ). By Lemma 8 with J = 1 and the exponential
tails (3),
EQn+1 Y − EQn Y = −n−2 Covµ (Y, g1 (u)) + O(n−3 ).
For Y = νj condition on all cycle counts. Equation (6) holds given the counts, because
the conditional law of the sizes depends only on L. By the Poisson identity E νj f (ν) =
λj Ef (ν + ej ), multiplying by νj amounts to adding j to L and multiplying by λj . With
L̄ = Eµ L = c3 /(2d),
(L + j)(L + j − 1) − L(L − 1)
− Covµ (νj , g1 (u)) = λj E
− cj = ηj ,
2d
(

)

since the expectation equals j((j − 1 + 2L̄)/(2d) − c) and λj j = cj /2. Summation over j
P
is justified by exponential moments and gives, with j λj j(j − 1) = c3 (2 − c)/(2d2 ),
X
j≥3

ηj =

c3 (2 − c) L̄2
+
− cL̄ = η(c).
4d3
d

Under any coupling of Dn+1 and Dn by a deletion, the number of cycles decreases by at
most one, and only if the deleted vertex has degree at least two. So the probability of
deleting such a vertex is at least EDn+1 Y − EDn Y = η(c)n−2 + O(n−3 ) for the total count.
Our kernels delete a vertex of degree two only on a cycle, so for them the probability
equals this difference, and for cycles of length j it equals the difference for Y = νj .
For instance c = 1/2 gives η = 11/32, six times γ(1/2) = 11/192.

27


Lluis Eriksson

Projective sampling of sparse random graphs

14 Exact finite computations
All computations in this section use integers and exact rationals. They are independent
checks of formulas and of small cases. They are not part of the proofs of the asymptotic
statements, and nothing about general n is inferred from them. Every number quoted
here is regenerated by the supplementary programs described in Appendix B.
The obstruction at finite order. Fix c = c1 /c2 in lowest terms and an order n, and
put q = c2 n − c1 . For k ≤ n let fk be the sum of ce1 q k−e over labelled pseudoforests on k
vertices with e edges. With Yi the number of connected labelled unicyclic graphs on i
vertices, removing the component of vertex one gives
f0 = 1,

fk =

k
X
i=1

)
k − 1 i−1 ( i−2
c1 q i + c1 Yi fk−i ,
i−1

(

)

q ( 2 )−n fn
1 − bn =
n .
(c n)( 2 )
n

2

()

A cycle of length j contributes ji (j − 1)! j ii−j−1 /2 to Yi by the rooted forest formula,
with the last two factors read as one when i = j. The table gives the integer parts of
109 n bn , labelled mass, and of 109 n(n + 1)(bn − bn+1 ), labelled change. Both quantities
tend to γ(c).
n = 16

n = 64

n = 256

c

mass

change

mass

change

mass

change

109 γ(c)

1/4
1/2
3/4

270503
13395163
137589461

88295
−647056
−59858350

460677
34897455
638431376

377838
20701119
98077748

529095
49521934
1588293769

504423
42833886
823623716

554590
57291666
3322265625

The last column is the integer part of 109 γ(c) for γ = 23/41472, 11/192 and 1701/512.
Two cautions follow from the table. First, the difference bn − bn+1 is negative at small
orders, so the threshold k0 (c) in Proposition 1 and Theorem 2 is genuinely needed. An
exact scan of all n ≤ 96 finds that the last order with bn ≤ bn+1 is n = 10 for c = 1/4,
n = 17 for c = 1/2 and n = 40 for c = 3/4. Beyond the scanned range monotonicity is
guaranteed only asymptotically, and we have not made k0 (c) explicit. Second, convergence
is slow near c = 1. At c = 3/4 and n = 256 the value n bn ≈ 1.59 is less than half of
γ = 3.32, and at n = 1024 it is 2.545340808 to nine places. The coefficient γ(c) is of order
d−3 . The scaling of the critical window in [7] suggests that the expansion is effectively in
powers of 1/(nd3 ), which equals 1/4 at c = 3/4, n = 256. We state this as a heuristic for
reading the table and do not prove it. The theorems are for fixed c.
Finite transports with full data. For c ∈ {1/4, 1/2, 9/10} and 2 ≤ n ≤ 6 the
programs solve exactly the transport problem behind (7): maximize the mass moved from
Qn+1 to Qn along pairs of classes related by one of the three allowed deletions. The classes
of pseudoforests of orders 2 to 7 number 2, 4, 9, 19, 46, 108. At n = 6 there are 108 source
classes, 46 target classes and 283 allowed pairs. In all fifteen cases the maximal flow moves
all the mass, that is, the minimum in (7) is exactly zero for these orders. The enumeration
behind this involves 33867 labelled graphs through order six for the edge histograms.
The smallest case can be checked by hand. For n = 2 and c = 1/2 the classes of
order three are the empty graph, one edge, the path and the triangle, with Q3 masses
28


Lluis Eriksson

Projective sampling of sparse random graphs

125, 75, 15, 1 over 216. The classes of order two are the empty graph and the edge, with
Q2 masses 162, 54 over 216. The flow sends 125 from empty to empty, 37 from one edge
to empty by deleting a leaf, 38 from one edge to the edge by deleting the isolate, 15 from
the path to the edge by deleting a leaf, and 1 from the triangle to the edge by deleting a
cycle vertex.
As a control, forbid cycle breaking by requiring the multiset of sizes of the components
containing cycles to be unchanged. Then only 119 pairs remain at n = 6 and the defect is
positive in all fifteen cases. At n = 6, c = 1/2 it equals
549843555203
.
323650817239536
Each of the thirty instances is certified by an integer flow together with a set of source
classes whose mass exceeds the mass of its neighbourhood by exactly the unmatched
amount. By weak duality the flow is then maximal. For the displayed defect the set
consists of 65 of the 108 source classes.
The file flows.json contains, for every instance, the class representatives as adjacency
bit masks with their numbers of labellings, the integer marginals, the list of allowed pairs,
the flow and the cut. The program check_flows.py audits this file without using the code
that produced it. It recomputes isomorphism by brute force over all permutations, the
pseudoforest property, completeness of the class lists by counting labelled pseudoforests,
the class masses, the allowed pairs, feasibility of each flow and equality of the primal and
dual values.
The transfer identity.
The replacement (13) is an algebraic identity between
polynomials in the marks, valid for an arbitrary polynomial in place of Γs . The
program expands both sides over forest partitions, with rational B = m − 1/2, with
c = 1/2, with the rescaled weights ii−2 ci−1 /i!, and with test coefficients 1, −3, 5, −2, for
M = 2, . . . , 14, and follows every arc of every forest path. The numbers of path arcs
are 1, 4, 11, 25, 50, 92, 160, 266, 427, 666, 1014, 1512, 2215, in total 6443. A second run with
other parameters is part of the tests.
Further exact checks. The identity −Eµ g1 = γ(c) and the formula for η(c) are verified
at many rational values of c. The difference equation behind (26) is verified for orders up
to six. The count of marked trees stated after (32) is verified by enumerating all labelled
trees with at most seven vertices through their Prüfer codes.
A demonstrator. The file sampler.py implements the kernels of the fifteen zero defect
cases for a supplied pseudoforest on at most seven vertices, by completing the stored flow
to a kernel as in Lemma 2. For example the triangle receives deletion probabilities 1/3 at
each vertex. The tests confirm that at c = 1/2 the kernel maps Qn+1 exactly to Qn for
n ≤ 6. This is an illustration of small cases. It implements neither the limit in Theorem 1
nor the rule on complex graphs.

15 Scope of the formal verification
The supplementary file Sampling.lean is checked with Lean 4, version 4.36.0. It imports
only the core library Init. It does not use Mathlib. It contains 43 theorems, all in
29


Lluis Eriksson

Projective sampling of sparse random graphs

the namespace Sampling, listed with their mathematical content in Appendix A. The
build treats warnings as errors. The file contains no sorry, no added axioms and no
native_decide. The command that prints axioms reports that 38 theorems depend
on propext, Classical.choice and Quot.sound, that four depend on propext and
Quot.sound only, and that one depends on no axioms. These are the three standard
axioms of Lean. The dependence on choice comes from the rational arithmetic automation.
What the formal file covers. It covers finite and algebraic steps only, in four groups.
• Contraction and summation. For laws modelled as functionals on rational valued tests,
a Markov kernel does not increase the distance, distances add along a composition
of kernels, and the one step costs bi − bi+1 + ri telescope. These are the last steps of
the proofs of Theorems 1 and 2.
• Persistence. Induced embeddings compose, a deletion cannot create an induced copy
of a pattern, and the resulting lower bound on the distance. This is the finite core of
Section 4.
• Rational identities. The identity −Eµ g1 = γ(c) in cleared and in rational form,
equation (6), equation (28), the formula for η(c), the values 11/192 and 11/32, the
algebra of (13), and the difference equation behind (26) for every order.
• Elementary inequalities. These are the inequalities that the earlier sections use to fix
signs: ζj,l > 0 in (24); negativity of (28); the convexity step g(s+1) > d in the proof of
Lemma 12; nonnegativity of the upper tails of a centered sequence that is nonpositive
on an initial block, as in Lemma 10; the inequality (1 + ω)(1 + δ1 /2) ≤ 1 + δ1 in
Lemma 6; the bound c/2 < 1/2; and the positivity of a main term against bounded
corrections used in Proposition 2.
What it does not cover. The file does not define graphs with probability measures,
generating functions, Poisson or Borel laws, or any limit. None of Lemmas 1 to 13,
Proposition 1, Proposition 2 or Theorems 1 to 3 is formalized. In particular the asymptotic
estimates, the coupling of Lemma 3, the flow constructions and the uniformity of the
positivity statements in j, l, k, r and n are proved only on paper, in Sections 8 to 12. The
formal statements about inequalities are statements about rational numbers satisfying
explicit hypotheses. That those hypotheses hold for the quantities of the paper is again a
paper argument. No claim of a machine checked proof of the theorems is made.
Availability. The Lean source, the programs, the certificate files and the build scripts
form a supplementary archive submitted with this manuscript. It is not hosted in a public
repository at the time of writing. Appendix B lists the files with their SHA 256 digests
and the commands that reproduce every computational statement.

16 Consequences and limits
Simultaneous sampling. A single deletion history from Pn provides samples at every
smaller order, each with the error of Theorem 2. If k/n → τ with 0 < τ < 1 this error is
asymptotic to γ(c)(1 − τ )/k. More generally, since bi − bi+1 = γ(c)/(i(i + 1)) + O(i−3 ),
30


Lluis Eriksson

Projective sampling of sparse random graphs

the leading expression γ(c)(1/k − 1/n) has relative error O(1/k) uniformly in n > k. The
statement concerns the marginals. It imposes no independence between the samples.
What the family preserves. The family is sparse in expectation: a pseudoforest of
√
order n has at most n edges, and dTV (Dn , Pn ) → 0 with the bound EPn [e 1complex ] = O( n)
from Cauchy Schwarz gives EDn e/n → c/2. Every bounded graph statistic has the same
limiting law as under Pn when that limit exists. In particular the numbers of short cycles
are asymptotically independent Poisson variables, and all sampled isolates are retained.
Limits of the result. The deletion rule is a finite optimization, and the family is
specified by a limit. We do not know a closed form for Dn , nor whether the minimum in
(7) is exactly zero for all n, as it is in the fifteen computed cases. An exact zero would
make (Qn ) itself projective and is left open. The estimates keep c fixed. The critical
window would require bounds uniform as c → 1. The broader formulation in the problem
entry, where the index need not be the number of vertices, is not addressed.

A The formal statements
Each item gives the Lean name and the statement in ordinary notation. The Lean source
is authoritative. All variables are rational numbers unless said otherwise, and d, w stand
for 1 − c and 1/(1 − c) only where the hypotheses d = 1 − c, dw = 1 are listed.
Kernels and persistence. A test is a rational function on a type, a law is a functional
on tests, a unit test takes values in [0, 1], a kernel maps tests to tests and is Markov if it
preserves unit tests, and p, q are e near if |p(f ) − q(f )| ≤ e on unit tests.
• persists: an induced copy of P in H and an induced embedding of H in G give an
induced copy of P in G.
• contracts: if p, q are e near and K is Markov then pK, qK are e near.
• triangle: e near and e′ near imply e + e′ near.
• downMarkov: a composition of Markov kernels is Markov.
• cumulative: if pi+1 Ki and pi are ei near for all i, then pa+k Ka+k−1 · · · Ka and pa are
(ea + · · · + ea+k−1 ) near.
• costDifference:

Pa+k−1
i=a

(bi − bi+1 + ri ) = ba − ba+k +

Pa+k−1
i=a

ri .

• sharpLower: if p, q are e near, f is a unit test and p(f ) ≤ b, then q(f ) − b ≤ e.
• noWitnessMass: if a ≤ bn for all n and bn falls below every positive rational, then a ≤ 0.
• integralBound: a weighted finite sum of values f ≤ t with nonnegative weights is at most
t times the total weight.
• deletionBound: for a finitely supported law on induced subgraphs of G and the indicator
f of containing P , the mean of f is at most f (G).
• inputObstruction: the previous item combined with sharpLower.

31


Lluis Eriksson

Projective sampling of sparse random graphs

• mandatoryLoss: if before − after ≤ event pointwise then the same holds for weighted finite
sums with nonnegative weights.

Finite flows. Arcs are triples of natural numbers, source, target and weight.
• legalCapacity: if the outflow at i is at most p and p + in = q + out, then with a loop of
weight p − out the row sum is p and the column sum is q.
• excessAfterClip: the same with an error ε in the balance gives column sum at most
q + ε.
• pathBalance: a path of constant weight has inflow equal to outflow at every interior
vertex, and the weight as net flow at its two ends.
• legalStepSizes: if t = s + b, s ≥ 2, b ≥ 1 and k + t ≤ m + 1, then all states of the path
of Section 10 before the last have size at most m, the last at most m + 1, and the path has
t − 1 arcs.

Rational identities.
• sharpCoefficient: for integers with d = 1−c, the numerator of Eµ g1 over the denominator
24d3 equals −c5 (6 − c).
• fullCorrection: the same identity in rational form, g0∗ + c EL − EL(L − 1)/(2d) =
−c5 (6 − c)w3 /24.
• halfConstant, halfPrice: γ(1/2) = 11/192 and η(1/2) = 11/32.
• averageScore: d(l2 w2 + lcw3 ) − (w + 2cd)lw = l(l − 1)w − 2cl, which is (6).
• branchGap: d(w3 + 2rw + r2 ) − (w + 2cd)(w + r) − Ξ(1 + r) = c(w + 1 − 2c + 2r), which is
(28).
• coreDifference: (l + j)(l + j − 1)w − 2c(l + j) − (l(l − 1)w − 2cl) = j((2l + j − 1)w − 2c).
• poissonStep, poissFlux: the difference equation of (26) for the quadratic ak(k − 1) + mk,
in two forms.
• poissonTail: for every natural number r, kSr (k − 1) − λSr (k) = (k)r − λr , where S0 = 0
and Sr+1 (k) = λr + kSr (k − 1). This is the difference equation of (26) in general.
• coefficientTransfer: if bu + kv = mv then b(u − s − v) = (m − k − b)v − bs, the scalar
algebra of (13).
• cyclePrice: c3 (2 − c)w3 /4 + (c3 w/2)2 w − c(c3 w/2) = c3 (2 − 3c + 4c2 − c3 )w3 /4.

Inequalities.
• branchPositive: if 0 < c < 1, w ≥ 1, r ≥ 1 then c(w + 1 − 2c + 2r) > 0.
• corePositive: if c < 1, w ≥ 1, l ≥ 0, j ≥ 3 then j((2l + j − 1)w − 2c) > 0.
• quadraticGrowth: if d > 0, x ≥ 1, dx2 + ax + b ≥ 0 and d + a + b < 0, then dy 2 + ay + b > 0
for y > x.

32


Lluis Eriksson

Projective sampling of sparse random graphs

• convexStep: if d > 0, s ≥ 2, d+b+e < 0 and ds2 +bs+e ≥ 0, then d(s+1)2 +b(s+1)+e > d.
• uniformBranchIncrement: if d > 0, 1 ≤ x < t and 2dx + a ≥ 0, then dt2 + at > dx2 + ax.
• forestSlack, outflowRoom: for 0 < c < 1, 2(1 − c/2) > 1 and 0 < c/2 < 1/2.
• shiftRoom: if 0 ≤ e, h ≤ 1 and 4e ≤ h then (1 + e)(1 + h/2) ≤ 1 + h.
• commonPathSign: if main ≥ base/2, corr ≥ −base/2 and weight ≥ 0 then weight(main +
corr) ≥ 0.
• combinedSign: if p > 0, v ≥ 0, main ≥ 3/4, corr ≥ −bound and 2v bound ≤ p, then
p main + v corr > 0.

Tail sums of finite lists.
• totalAppend, totalNonneg, totalNonpos: the sum of a concatenation, and the sign of a
sum of terms of one sign.
• tailAfterNegatives: if a list with sum zero begins with a block of nonpositive terms,
the sum of the rest is nonnegative.
• tailStrict: if moreover the first term is negative, the sum of the rest is positive.

B Supplementary files and reproduction
The archive contains the following files. The digests are SHA 256.
File

Digest

Sampling.lean
Audit.lean
lakefile.toml
exact.py
check_flows.py
verify.py
sampler.py
test_exact.py
certificate.json
flows.json

bf755c1f7bb39fd75a74bd5d85954d349197feee7aa935d5e9e2b65fb1000039
6a05a5b37fe824aab79bfb8eb4f9db02f68ff1a2dcdc6da445a5e8c2c7cf10c6
52c8c5e059817d0a53a943f5c670cce2ee98b31cae3cf25d4ffa553aa9b6670b
ac49b7b495c2eaea48ef8265d268be3c364cdb996fca0e7b65a70026f7167e47
39620e2c69d12bd2a508407c5d23730cb02968d855bf72620afac807aaef0ca2
9a1fff018ad30ba752f0fced63ad5c015a260440640b59b88f94011557c9fae7
3cd4bdca451073d11fcad3d94a95a3a8df672d4bd77ba9d4cc41c716531d134c
30f337f708f2ac940c7de0530760b6070a3569c39723a757a0ecb6d02a1d6e85
a29a4a9c105a10f1f4034d2c20fdcdec56baa082e5eb9fd38716230bb3a93096
944853c85cbad011d9f0a504ee52e0327ac7f64809ddd8a07b55c23c214acc4b

Running the script check.sh in the archive performs all of the following and stops at the
first failure.
• verify.py parses every Python source and reports the number of floating or complex
literals, true divisions and power operators, which must all be zero. It then regenerates
certificate.json and flows.json from scratch and compares them byte for byte
with the stored files. The certificate holds the table of Section 14, the sign scan, the
path arc counts, the edge histograms, the marked tree counts and a digest of every
flow and cut.
• The test suite runs with warnings as errors. It includes the independent audit
by check_flows.py and mutation tests in which a corrupted flow, cut, pair list,
marginal, class list or defect must be rejected.
33


Lluis Eriksson

Projective sampling of sparse random graphs

• Lean builds Sampling.lean with warnings as errors, prints the axioms of all 43
theorems through Audit.lean, and replays the compiled file in the kernel checker.
• The paper is rebuilt and compared with the stored file, and its text is checked against
the certificate.
The recorded environment is Python 3.12 with pytest, Lean 4.36.0 with Lake, and pdfLaTeX.
No network access is needed.

References
[1] V. Veitch. Projective sampling scheme for sparse graphs. Problem 1.5 in: AIM
Problem Lists, Connecting communities via the block model, section New models and
algorithms. aimpl.org/blockmodel/1, workshop of May 2017.
[2] C. Borgs, J. T. Chayes, H. Cohn and V. Veitch. Sampling perspectives on sparse
exchangeable graphs. Annals of Probability 47 (2019), no. 5, 2754 to 2800. arXiv
1708.03237.
[3] H. Crane and W. Dempsey. A framework for statistical network modeling. arXiv
1509.08185.
[4] H. Crane and W. Dempsey. Edge exchangeable models for network data. arXiv
1603.04571.
[5] W. Fleurat. Growing conditioned BGW trees with log concave offspring distributions.
arXiv 2411.03065, version 3, October 2025. Theorem 1.
[6] S. Janson. Conditioned Galton Watson trees do not grow. arXiv math/0604141, 2006.
[7] S. Janson, D. E. Knuth, T. Łuczak and B. Pittel. The birth of the giant component.
Random Structures and Algorithms 4 (1993), no. 3, 231 to 358, as recorded with
the author version arXiv math/9310236. Equation (3.6), Theorem 4 in Section 11,
Sections 13 and 21.
[8] M. Luczak and P. Winkler. Building uniformly random subtrees. Random Structures
and Algorithms 24 (2004), 420 to 443.
[9] P. Orbanz. Subsampling large graphs and invariance in networks. arXiv 1710.04217,
2017.
[10] C. R. Shalizi and A. Rinaldo. Consistency under sampling of exponential random
graph models. Annals of Statistics 41 (2013), no. 2, 508 to 535. arXiv 1111.3054.
[11] N. A. Spencer and C. R. Shalizi. Projective, sparse, and learnable latent position
network models. Annals of Statistics 51 (2023), 2506 to 2525. arXiv 1709.09702.
[12] V. Veitch and D. M. Roy. Sampling and estimation for (sparse) exchangeable graphs.
arXiv 1611.00843, 2016.
[13] E. M. Wright. The number of connected sparsely edged graphs. Journal of Graph
Theory 1 (1977), 317 to 330.
34

# Long Jordan blocks for nonbacktracking walks on expanders

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3TJ1RQKNTR8H28FQ/](https://airr.science/papers/ARR-2026-3TJ1RQKNTR8H28FQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3TJ1RQKNTR8H28FQ/ARR-2026-3TJ1RQKNTR8H28FQ-v1.pdf](https://airr.science/papers/ARR-2026-3TJ1RQKNTR8H28FQ/ARR-2026-3TJ1RQKNTR8H28FQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3TJ1RQKNTR8H28FQ` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave137
- **AIRR-RATING-1.4 Screening:** 7.59/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263tj1rqkntr8h28fq.v1](https://n2t.net/ark:/77985/a1arr20263tj1rqkntr8h28fq.v1)

## How to Cite

> Lluis Eriksson (2026). Long Jordan blocks for nonbacktracking walks on expanders. AIRR.SCIENCE, ARR-2026-3TJ1RQKNTR8H28FQ (v1). https://airr.science/papers/ARR-2026-3TJ1RQKNTR8H28FQ/

```bibtex
@article{arr_2026_3tj1rqkntr8h28fq,
  author  = {Lluis Eriksson},
  title   = {{Long Jordan blocks for nonbacktracking walks on expanders}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3TJ1RQKNTR8H28FQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-3TJ1RQKNTR8H28FQ/},
}
```

## Abstract

1pt Abstract. For every sufficiently large n we construct a simple graph on n vertices with degrees between two and 37 whose nonbacktracking matrix has a Jordan block of size at least 18n/55 4. The graphs can be expanders. Two distinct degrees suffice for linear growth, even with degree ratio arbitrarily close to one. The proof uses a layer of three vertices with two different prescribed degrees. Appending a layer multiplies a determinant by (z^2+18)^2 while leaving a cofactor nonzero at its roots. A converse for identical layers with complete links forces each degree in the layer to be one more than a square. Within this model 37 is the sharp maximum degree threshold. The question. For a finite simple undirected graph G, index B by oriented edges and put \[ (Bf)_uv= _w v,\ w u f_vw. \] Write j(G) for the largest complex Jordan block size of B. Problem 1.3(1) from the 2021 workshop of the American Institute of Mathematics asks for bounds on the maximum of j(G) over graphs of order n without leaves aim. In a regular graph j(G) 2 lp. How far from regularity must one go for blocks of linear size? Theorem 1. For all sufficiently large n there are connected graphs G_n as above with \[ 2 (G_n) (G_n) 37, j(G_n) 1855n 4. \] The bound holds at each of 3 2\,. The family may be chosen with edge expansion bounded below by a positive constant. Theorem 2. For every integer a 1, write s=2a+1. There are expanders of unbounded order n with exactly the two degrees \[ 1+s^2a^2, 1+s^2(a+1)^2 \] and blocks of size _a(n) at both s a(a+1). Thus two degree values are optimal in number. The expansion and growth constants may depend on a. A finite example. A graph on 129 vertices with 1778 edges already gives a block of size at least 41. Section 9 describes a certificate that uses each oriented edge of this graph.

## Full Text

AIRR.SCIENCE · ARR-2026-3TJ1RQKNTR8H28FQ v1 [Mathematics] 18 Dec 2026

SPECTRAL GRAPH THEORY

/

EXTREMAL PROBLEMS

Long Jordan blocks for
nonbacktracking walks on expanders
Lluis Eriksson

Abstract. For every sufficiently large n we construct a simple graph on n vertices with degrees
between two and 37 whose nonbacktracking matrix has a Jordan block of size at least 18n/55 − 4.
The graphs can be expanders. Two distinct degrees suffice for linear growth, even with degree
ratio arbitrarily close to one. The proof uses a layer of three vertices with two different prescribed
degrees. Appending a layer multiplies a determinant by (z 2 + 18)2 while leaving a cofactor
nonzero at its roots. A converse for identical layers with complete links forces each degree in
the layer to be one more than a square. Within this model 37 is the sharp maximum degree
threshold.
The question. For a finite simple undirected graph G, index B by oriented edges and put
(Bf )uv =

∑

fvw .

w∼v, w̸=u

Write j(G) for the largest complex Jordan block size of B. Problem 1.3(1) from the 2021
workshop of the American Institute of Mathematics asks for bounds on the maximum of j(G)
over graphs of order n without leaves [1]. In a regular graph j(G) ≤ 2 [2]. How far from
regularity must one go for blocks of linear size?
Theorem 1. For all sufficiently large n there are connected graphs Gn as above with
2 ≤ δ(Gn ) ≤ ∆(Gn ) ≤ 37,

j(Gn ) ≥

18
n − 4.
55

√
The bound holds at each of ±3 2 i. The family may be chosen with edge expansion bounded
below by a positive constant.
Theorem 2. For every integer a ≥ 1, write s = 2a + 1. There are expanders of unbounded
order n with exactly the two degrees
1 + s 2 a2 ,

1 + s2 (a + 1)2

p

and blocks of size Ωa (n) at both ±is a(a + 1). Thus two degree values are optimal in number.
The expansion and growth constants may depend on a.
A finite example. A graph on 129 vertices with 1778 edges already gives a block of size at
least 41. Section 9 describes a certificate that uses each oriented edge of this graph.


Lluis Eriksson

Jordan blocks for nonbacktracking walks

1 What the construction changes
Heysse, Lorenzen and Reinhart [3] constructed defective examples and methods to preserve
chains. A subsequent unrefereed manuscript [4] gives a linear bound for the AIM problem,
including a construction of bounded maximum degree. The associated release asks for better
constants and the smallest degree bound allowing linear growth. We address that quantitative
question. The estimate below compares guaranteed block sizes. The entries in the first two
rows are reported in [4], Theorems T1 and T2.
Construction

Maximum degree bound

Coefficient of n

Evidence Press, T1
Evidence Press, T2
Theorem 1

unrestricted
393217
37

1/131072
1/12714016
18/55

Additive constants are suppressed. We make no priority claim for the linear order itself. Our
lower bound uses direct elimination of layers. It also gives an inverse problem with a sharp
answer.
Theorem 3. Consider the reduced pencil of Section 2 with a fixed end and repeated layers
linked by all possible edges. Suppose a layer has s vertices with assigned degrees qi + 1, each
at least 2s, with repetitions allowed. If the reduced determinants that are not identically zero
have nonzero roots of unbounded multiplicity as the number of layers grows, every distinct qi
is a square. The largest assigned degree is at least 37. At equality the multiset of degrees is
exactly {10, 37, 37}.
Here the reduction retains one coordinate per distinct degree in each layer. Multiplicity in
discarded coordinates is irrelevant. The converse allows any fixed polynomial end matrix with
nonzero determinant polynomial and a fixed coupling vector. For an end invertible at zero we
also characterize exactly when unbounded multiplicities occur, in Section 8. The unrestricted
degree threshold lies between 3 and 37. The lower bound follows because a graph of degrees
zero and two has only cycles and isolated vertices.
From a pencil to a chain. Let A, D denote adjacency and the degree diagonal, and set
Q(z) = z 2 I − zA + D − I,

(E(z)y)uv = zyv − yu .

Direct summation gives ((zI − B)E(z)y)uv = (Q(z)y)v . This is the usual reduction for
nonbacktracking spectra [5, 3]. If Q(z)y(z) is analytic and y has a pole of order k at λ ̸= ±1,
then E(z)y(z) has the same order. Indeed E(λ) is injective by considering both orientations
of each edge when there are no isolated vertices. Equating the k singular Laurent coefficients
gives a Jordan chain of length k, starting with a nonzero vector. In particular any inverse entry
with such a pole on a common invariant subspace of A, D suffices.

2


Lluis Eriksson

Jordan blocks for nonbacktracking walks

2 The determinant of a chain of layers
Set x = z 2 . A layer has wi vertices of type i, with distinct positive integers q1 < · · · < qd and
∑
s = i wi . Its internal adjacency is zero. On normalized indicators of the types put
H = diag(x + qi ),

ui =

√

wi ,

P =

∏

(x + qi ),

i

N=

∑
i

wi

∏

(x + qj ).

j̸=i

Thus uT H −1 u = N/P and gcd(P, N ) = 1. Complete links between consecutive layers contribute
blocks −zuuT in both directions. The end matrix C(z) connects to the first layer by −zeuT
and its transpose, with fixed column e. All other off diagonal blocks vanish. Inverses are taken
over rational functions when defined. For example, two groups of sizes wi , wj contribute the
√
sum of wi wj entries equal to one, divided by wi wj .
q=9
q = 36
end

layer 1

layer 2

layer 3

Figure 1. The first example before degree completion. Each dark vertex has q = 18.

Let Dm denote the determinant with m layers, D0 = det C, and let Km be the determinant
times the quadratic form of the inverse on the final vector u, or on e when m = 0. Eliminating
the preceding chain gives H − x(Km /Dm )uuT . The determinant lemma and the inverse formula
for a rank one update give
Dm+1 = P Dm − xN Km ,

Km+1 = N Dm .

(1)

These are polynomial identities, valid for singular intermediate matrices too. Indeed use Km
defined by the adjugate, perturb the preceding matrix by a scalar times the identity, and
read the coefficient of an added tuuT in the new last block to obtain Km+1 . Specialize the
perturbation to zero. In particular
Dm+2 = P Dm+1 − xN 2 Dm .

(2)

Write Jm for the open chain determinant with no end. Then J0 = 1, J1 = P , with the same
recurrence. For an input e on the end and zero elsewhere, the end part of the solution is
D0 Jm −1
C e.
Dm

(3)

Indeed eliminating the open chain subtracts a scalar multiple of eeT from C. Its determinant
ratio is exactly the reciprocal of the scalar by which this update multiplies C −1 e.

3


Lluis Eriksson

Jordan blocks for nonbacktracking walks

3 How to add two to the pole order
Take b = a + 1, s = a + b and let a layer have a vertices of type l and b of type h. Set
l = s2 a2 ,

h = s2 b2 ,

L = s2 ab,

R = x + L.

The sizes a, b differ by one. This choice makes the zero of the weighted sum N agree with the
point where P − s2 x has a double zero. Explicitly,
N = a(x + h) + b(x + l) = sR,
P = (x + l)(x + h) = R2 + s2 x.

(4)

The second uses lh = L2 and l + h − 2L = s2 . An end satisfying eT C −1 e = s/R now gives, by
(1),
Dm = D0 R2m ,
Km /Dm = s/R.
(5)
At x = −L the second term on the right of (2) vanishes, whence
Jm (−L) = (−Ls2 )m ̸= 0.

(6)

Equation (3) is therefore Jm C −1 e/R2m . The factor R has a simple zero at each of the two
indicated values of z.
A scalar end. Use s independent vertices of assigned degree L + 1, all linked to the whole first
√
layer. On their normalized indicator C = R and e = s. Equations (3) to (6) give a pole of
order 2m + 1. Since the determinant on this subspace has exactly this order, no higher pole
occurs there. For a = 1 the assigned degrees are 19 at the end and 10, 37, 37 in each layer. This
is the pencil of Figure 1.
An end using only the two layer degrees.
their first coordinates active,
!

C=

In normalized coordinates use two blocks with

!

x + l −sz
x + h −sz
⊕
,
−sz x + h
−sz x + l

√
√
e = ( a, 0, b, 0)T .

Each block has determinant R2 . Thus D0 = R4 and eT C −1 e = N/R2 = s/R. The first
√
coordinate of C −1 e is a(x + h)/R2 and h > L. The resulting pole has order 2m + 2. Using
the cofactor here matters. The order 2m + 4 of the full determinant alone would overstate what
this computation proves.
Why the assigned degrees are possible. We next realize the pencils inside ordinary graphs.
The extra edges used to attain the assigned degrees act by zero on the displayed coordinates.
They will also ensure expansion.

4


Lluis Eriksson

Jordan blocks for nonbacktracking walks

4 Realizing the two degree values
We use two elementary devices throughout. A family of bounded maximum degree has uniform
edge expansion if |∂S| ≥ c min(|S|, |V \ S|) for a common c > 0, where ∂S consists of edges
crossing the cut.
Paired vertices. Replace each prescribed vertex v by v + , v − carrying opposite values. Each
prescribed edge becomes two edges joining like signs. New vertices carry zero. We may join
such a vertex to both members of any pair. We may also insert all four edges between two
previously unlinked pairs. Both operations preserve the adjacency action on the paired vectors,
by cancellation. Give the members of each pair the same prescribed degree. The full degree
diagonal then preserves this subspace as well.
Expansion. Suppose every vertex is within fixed distance r of a subgraph with uniform
expansion. Partition by nearest subgraph vertex, breaking ties along a forest rooted on that
subgraph. The parts are connected and have size bounded by a constant M by the degree
bound. A cut with b crossing edges splits at most b parts. It also cuts at most b subgraph edges,
so at most b/c roots lie on the smaller side of the induced cut on roots. The corresponding side
of the full cut has size at most M (b + b/c). This proves expansion. We use the existence of
simple regular expanders of each fixed even degree at least four on every sufficiently large order,
by Friedman’s theorem [6].
Proof of Theorem 2. Before pairing, take s copies of the chain of m layers. Each copy gets
a row of s active vertices as its end, linked completely to its first layer. Give positions 1 to a
type l and the remaining positions type h. For each position introduce s passive vertices of the
opposite type, joining them to all s active vertices at that position across copies. These are
disjoint copies of Ks,s .
On vectors constant across copies and within types, each active group sees s times its passive
value and conversely. In normalized indicators both groups have equal size. The link to the
√
first layer has entries wi wj between types i, j, since each vertex there sees wj neighbors of the
other type group j. This gives exactly the second end of Section 3.
Each vertex so far has at most 2s neighbors and l + 1 > 2s. After pairing, for every unit of
deficit at a pair make one new zero vertex adjacent to both members. Among all zero vertices
insert a regular expander of degree d0 − 2, where d0 is the even one of l + 1, h + 1. This degree
is at least eight. Every other vertex is adjacent to this expander. There are s2 (m + 2) pairs and
at most h + 1 new vertices per pair. Equations (3) to (6) and Section 1 prove the assertion. □
The linear scale and the regular case. For completeness, write (U x)uv = xu , (V x)uv = xv .
The span of these images has dimension at most 2n and is invariant since BU x = V (D − I)x
and BV x = V Ax − U x. On its orthogonal complement the outgoing and incoming sums vanish,
so B acts by negative edge reversal there. This gives the general 2n bound and a bound of n
at each nonreal eigenvalue by conjugation. In the regular case an orthonormal eigenbasis of A
splits the span into mutually orthogonal invariant spaces of dimension at most two, one per
basis vector, since U T V = A and U T U = V T V = D.

5


Lluis Eriksson

Jordan blocks for nonbacktracking walks

5 How to fit the chain into a prescribed order
For Theorem 1 we use the scalar end with a = 1. After pairing there are 3m + 3 pairs. We
economize on extra vertices by sharing them and inserting whole copies of K2,2 .
Step 1. Reserve expansion. Call the first type l and the last two positions type h in each
layer. Select the first h pair in each even numbered layer. There are ⌊m/2⌋ selected pairs, with
no links between them. Choose a simple regular expander of degree four on this set and insert
all four edges for each expander edge. This costs eight degrees at each selected vertex. The
positive members contain an expander. Their negative partners are within distance two, and
every original pair is within bounded distance of a selected pair by the complete links.
Step 2. Correct parity. Give one zero neighbor to each h pair in layers 1 through m − 1, one
to the l pair of the last layer, and two to one fixed end pair. Each neighbor joins both members.
Distribute these 2m + 1 requests cyclically among
Z = ⌈(2m + 1)/18⌉
new vertices, putting the repeated pair last in the list. For large m these two requests go to
distinct vertices and each zero vertex has degree between two and 36.
Step 3. Complete the degrees. On the set of pairs let the demand be half the remaining
deficit at one member. Each unit will be supplied by a complete link between pairs. Before
subtracting four units for each selected pair in Step 1, the accounting is
Position
End
Ordinary l
Ordinary h
Last l
Last h

Initial degree

Target

Demand after Step 2 alone

3
6
6
3
3

19
10
37
10
37

7, 8, 8
2
15
3
17

Here ordinary includes the first layer. For example an ordinary h member starts at six and
gains one neighbor in Step 2. Its remaining thirty neighbors come from fifteen complete links,
four of which have already been supplied if the pair was selected. The total after both steps is
23 + 32(m − 1) + 37 − 4⌊m/2⌋ = 32m + 28 − 4⌊m/2⌋.
This is even and grows without bound. Adjacent pairs and pairs linked in Step 1 are forbidden,
with at most ten forbidden partners per pair.

6


Lluis Eriksson

Jordan blocks for nonbacktracking walks

6 Completion and the converse recurrence
A degree completion lemma. For a list of demands bounded by b and forbidden graph of
maximum degree f , any sufficiently large even demand sum in terms of b, f is realizable by a
simple graph avoiding the forbidden edges. To see this, pair unused units greedily when allowed.
If stuck, all remaining units are supported on at most 1 + f + b vertices by considering a single
unfinished vertex. Pick any two remaining units at i, j, possibly with i = j. Avoid these vertices,
their forbidden partners and their current neighbors. At most 2(1 + f + b) vertices are excluded.
There are already more than 2b(1 + f + b) edges for sufficiently large initial sum. Some edge uv
avoids all excluded vertices. Replace it by iu, jv. Both new edges are allowed and distinct, and
the number of unpaired units decreases by two. This proves the lemma.
Apply the lemma with b = 17, f = 10 and insert the corresponding complete links. All paired
degrees are correct. Every new vertex is next to an original pair, so the expansion argument
applies. The resulting order is
nm = 6m + 6 + ⌈(2m + 1)/18⌉.
For nm ≤ n < nm+1 add, if needed, a path with n − nm new internal vertices between two
distinct zero vertices. They remain of degree at most 37. All path values are zero, and the path
adds at most six vertices. Thus expansion persists. In particular n < nm+1 ≤ (55/9)(m + 1) + 8.
The chain has length 2m + 1, and 18n ≤ 55(2m + 5). This proves Theorem 1.
□
A rigidity lemma for (2). We now turn to Theorem 3. Put W = xN 2 and ∆ = P 2 − 4W ,
√
viewed as polynomials in z. The characteristic roots µ± = (P ± ∆)/2 are distinct as functions
since deg W < 2 deg P . Also P and W have no common zero. We claim that if the nonzero
polynomials Dm have roots of unbounded multiplicity away from zero, then one characteristic
term vanishes identically. In particular ∆ is a square.
√
Indeed in the field obtained by adjoining ∆ to C(z) write
m
D m = A+ µ m
+ + A− µ − ,

A± =

D1 − µ∓ D0
.
µ ± − µ∓

Suppose both coefficients are nonzero functions. At a zero of W one root is a unit, the other
vanishes, and both are locally analytic since ∆ ̸= 0. For large m the order equals the fixed
order of the coefficient of the unit. This treats a finite set.

7


Lluis Eriksson

Jordan blocks for nonbacktracking walks

7 Why high multiplicity forces squares
Away from W = 0 both roots are units. At any finite z0 in this region take z = z0 + t2 so that
a square root of ∆ exists as a power series in t, including at its zeros. Put U = A+ /A− and
V = µ+ /µ− . With primes denoting differentiation in z, consider
Hm =

V′
U′
+m .
U
V

The orders of the fixed nonzero algebraic functions A± in t are bounded uniformly in z0 and the
√
branch. Indeed each has the form p + q ∆ with rational p, q. For a nonsquare ∆ its product
with its conjugate is a nonzero rational function, and both factors have bounded pole orders.
For a square the functions are rational.
2 is rational. In the
If ∆ is nonsquare, conjugation inverts U, V and negates Hm . Thus Hm
split case this is also true. These squares have bounded numerator and denominator degrees
independently of m, since their three coefficients in m are fixed rational functions. The function
V is nonconstant since V + 2 + 1/V = P 2 /W is nonconstant. Consequently at most one m
gives Hm = 0 identically.

For all other m, if 1 + U V m vanishes to positive order k in t, its logarithmic comparison gives
d
(U V m ) = 2tHm U V m .
dt
The left side has order k − 1 and U V m is a unit. The order of Hm is bounded above by the
m
degree bound on its square. Hence k is bounded. Factoring Dm = A− µm
− (1 + U V ) now bounds
the multiplicity everywhere, proving the claim. An exceptional fixed nonzero polynomial causes
no problem.
From a square discriminant to a square list. With one term absent the surviving root is
D1 /D0 , rational in z, so ∆ is a polynomial square. The factors
P (z 2 ) ± 2zN (z 2 )
are monic and coprime. Therefore P (z 2 ) − 2zN (z 2 ) = f (z)2 for a monic polynomial f with
rational coefficients, by successively comparing coefficients from the top. Write f (z) = F (x) −
zG(x). Comparing even and odd parts gives
P = F 2 + xG2 ,

N = F G.

(7)

If d = 1, the square condition gives q1 = w12 . The two characteristic roots are x, q1 . Neither can
give unbounded multiplicity away from zero in a single term D0 µm . Hence d ≥ 2.

8


Lluis Eriksson

Jordan blocks for nonbacktracking walks

8 The sharp threshold for complete links
Define g(y) = F (−y 2 ) − yG(−y 2 ). Equation (7) gives
g(y)g(−y) =

∏

(qi − y 2 ).

i

√
Since the roots of the product are simple, exactly one of ± qi occurs in g. Rationality rules
out nonsquare qi , since both conjugates would then have to occur. Write ri for the selected
∏
root, in order of increasing absolute value. Thus g(y) = ϵ i (ri − y) with ϵ2 = 1.
At y = ri we have F (−ri2 ) = ri G(−ri2 ) = g(−ri )/2. Substituting into N = F G and using the
definition of N yields
∏ rj + ri
wi = ri
.
(8)
r − ri
j̸=i j
Each index j < i contributes a negative sign and each j > i a positive one. Therefore the signs
must alternate, starting positive. Also
s=

∑

ri .

i

Indeed g(−y)2 − g(y)2 = 4yN (−y 2 ) and comparison at degree 2d − 1 gives the assertion.
The small possibilities. Suppose all |ri | ≤ 6. Since 2s ≤ r12 + 1 and s ≥ d ≥ 2, we have
r1 ≥ 2. For d ≥ 3 we have r1 ≥ 3, so there are at most four roots. Four requires (3, −4, 5, −6),
whose sum has magnitude only two. For three roots let p = r1 , q = |r2 |, r = r3 . Then
3 ≤ p < q < r ≤ 6 gives
2 2
q−p r−q
≤5· ·
< 1.
w2 = q
q+p r+q
8 10
This contradicts integrality and positivity.
For two roots p, −q with p < q the width is s = q − p and w1 = ps/(2p + s). Width at most
two gives w1 < 1. Width at least three forces p ≤ 3, and p = 2 violates 2s ≤ p2 + 1. Thus only
(3, −6) survives. Formula (8) gives weights 1, 2. This proves necessity in Theorem 3. The scalar
end in Section 3 realizes equality.
□
Exact end condition. For D0 (0) ̸= 0 and d ≥ 2 the criterion is (7) for polynomials F, G
together with eT C −1 e = G/F . Indeed the characteristic roots are then F 2 , xG2 . Necessity of
(7) was proved above, and the sole surviving root must be F 2 since D1 (0) = P (0)D0 (0) ̸= 0.
Setting D1 = F 2 D0 in (1) gives the stated response. Conversely it gives Dm = D0 F 2m . The
polynomial F has degree ⌊d/2⌋ by (7), since the two degrees in P have opposite parity and
deg N = d − 1. Its zeros are nonzero and are zeros of N , so Jm = P m =
̸ 0 at them by (2). Thus
−1
even the response (3) has poles of growing order there, as C e is fixed and nonzero.

9


Lluis Eriksson

Jordan blocks for nonbacktracking walks

9 Exact certificates and scope
A direct check on oriented edges avoids numerical Jordan forms. Here are the polynomials used
in the accompanying verifier. Give the end a source equal to one at each active vertex, with all
scalar end vertices counted as active. Let tj be the sum of the values in layer j in one copy,
with t0 the sum on its active vertices. Put tm+1 = 0. Then
m
s ∑
sz
R i=j R

(

tj =

)2i−j

,

0 ≤ j ≤ m.

(9)

Indeed Rt0 = s(1 + zt1 ) and P tj = zN (tj−1 + tj+1 ) for j ≥ 1, by summing the geometric series
and using (4). A body vertex of type q has value z(tj−1 + tj+1 )/(x + q). A scalar end vertex
has value t0 /s. For an active vertex of type q the value is (x + l + h − q)t0 /(sR), and for its
passive group the value is zt0 /R.
Multiply all values by P Rk for k = 2m + 1 in the scalar case and k = 2m + 2 otherwise. This
gives an integer polynomial vector Y . With the paired signs applied, write b for the source
on the full graph. At R = 0 the term i = m in R2m+1 t0 gives s(sz)2m , with every earlier
term vanishing. This also explains the extra factor of R needed in the second case. The check
computes f = E(z)Y and verifies in Z[z] that
((zI − B)f )uv = P Rk bv ,

f ̸≡ 0

(mod R).

The second condition suffices at both conjugate roots by irreducibility. The finite examples
use regular circulants in place of the expanders. This tests the identities independently of the
expansion argument.
End and parameter
Scalar, a = 1
Scalar, a = 1, extra path
Scalar, a = 1
Two degrees, a = 1
Two degrees, a = 1
Two degrees, a = 2

Layers

Vertices

Oriented edges

k

20
23
64
1
5
1

129
153
398
621
1485
12225

3556
4086
11124
7020
16956
2754100

41
47
129
4
12
4

The tests also evaluate independent integer determinants at enough points for interpolation.
Reversing one pair of links while preserving degrees, or altering one polynomial, causes the
directed edge test to fail.

10


Lluis Eriksson

Jordan blocks for nonbacktracking walks

10 Formal results and remaining questions
Formal scope. The Lean 4.36.0 file Layers.lean uses only Init. It encodes coefficients at the
translated variable X = x + L as functions on the natural numbers. The shift is multiplication
by X. The statements are universal in the indicated parameters. They do not require a bound
on the number of layers.
Lean result

Mathematical content

species_sum, split

Local arithmetic behind (4) and multiplication by P =
X 2 + s2 x.

cap_exact, cap_order

The recurrence with initial determinant X k+1 and
matched first step gives X k+1+2m . Here k = 0, 3 for the
two ends.

open_zero, open_order,
active_order

Nonvanishing in (6) and after multiplication by the
active numerator factor x + h.

jet_index, density,
degree_filter

Iteration given the chain equations, the integer size
bound and the finite signed list calculation after
alternation.

The graph realizations, expansion, determinant reduction, Laurent expansion and analytic
rigidity argument are proved in the text. The formal calculation starts from the scalar recurrence.
The finite list calculation supplies a second check of Section 8.
Open questions. Can maximum degree three support linear growth? Can another construction
exceed the coefficient 18/55? Theorem 3 suggests changing the links between consecutive layers.
A distinct question is whether one can take the two degrees in Theorem 2 consecutive.

References
[1] American Institute of Mathematics. Spectral graph and hypergraph theory, Problem 1.3, part 1.
Workshop of December 2021.
[2] E. Lubetzky and Y. Peres. Cutoff on all Ramanujan graphs. Geometric and Functional Analysis 26
(2016).
[3] K. Heysse, K. Lorenzen and C. Reinhart. Defective eigenvalues of the nonbacktracking matrix.
Electronic Journal of Linear Algebra 41 (2025), 511 to 528.
[4] Anonymous. Linear Jordan block growth in nonbacktracking graphs. Evidence Press, unrefereed
manuscript, version 0.1.0, 5 September 2026.
[5] C. Glover and M. Kempton. Some spectral properties of the nonbacktracking matrix of a graph.
Linear Algebra and its Applications 618 (2021), 37 to 57.
[6] J. Friedman. A proof of Alon’s second eigenvalue conjecture and related problems. Memoirs of the
American Mathematical Society 195 (2008), no. 910.

11

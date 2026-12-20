# Exact Volume of the Polar Dual of the Symmetric Birkhoff Polytope via Type-B_b Signed Pseudoforests and Lagrange Inversion

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3F3FKQXEN49H79MG/](https://airr.science/papers/ARR-2026-3F3FKQXEN49H79MG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3F3FKQXEN49H79MG/ARR-2026-3F3FKQXEN49H79MG-v1.pdf](https://airr.science/papers/ARR-2026-3F3FKQXEN49H79MG/ARR-2026-3F3FKQXEN49H79MG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3F3FKQXEN49H79MG` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c48v2
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263f3fkqxen49h79mg.v1](https://n2t.net/ark:/77985/a1arr20263f3fkqxen49h79mg.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Volume of the Polar Dual of the Symmetric Birkhoff Polytope via Type-B_b Signed Pseudoforests and Lagrange Inversion. AIRR.SCIENCE, ARR-2026-3F3FKQXEN49H79MG (v1). https://airr.science/papers/ARR-2026-3F3FKQXEN49H79MG/

```bibtex
@article{arr_2026_3f3fkqxen49h79mg,
  author  = {Lluis Eriksson},
  title   = {{Exact Volume of the Polar Dual of the Symmetric Birkhoff Polytope via Type-B_b Signed Pseudoforests and Lagrange Inversion}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3F3FKQXEN49H79MG (v1)},
  url     = {https://airr.science/papers/ARR-2026-3F3FKQXEN49H79MG/},
}
```

## Abstract

Let = \M (n): M_ij 0,\; M 1 = 1\ be the symmetric Birkhoff polytope of n n symmetric doubly stochastic matrices, of dimension D = n2 inside the Frobenius-orthonormal subspace V_n = \W (n): W 1 = 0\, and let ()^ V_n be its polar dual centered at the barycenter J_n/n. We prove an exact, unconditional closed-form formula for the Euclidean volume of ()^ for every integer n 2: \[ _eucl\! (()^) = n^ n22^ 12 n-12\, n2! cases (n-1)!! & if n is even,\\ (n-2)!!\, n & if n is odd, cases \] equivalently _eucl(()^) = n^ n2-n/22^ 12 n-12 n2!\, n!\,[y^n]\! ((1+y)e^ny^2/2). The proof is elementary and self-contained in four steps: (1)~an exact Gram determinant calculation yielding (W_off^sym) = n^ n2-n/2/2^ 12 n-12; (2)~Gale duality against the incidence matrix A_1 of K_n^loop under a generic row-sum perturbation g = 1+; (3)~a block upper-triangular vertex reduction expressing the facet-cone weight of every vertex of (having a fixed points, b transpositions, and c unoriented odd cycles of length 3) as 2^c w(b; n-2b+1), where w(b;t) is a chamber-independent Type-B_b(t) antipodal-pair basis sum; and (4)~exact exponential-generating-function enumeration via Cayley's formula and Lagrange inversion, giving w(b;t) = b!\,[u^b](e^(2b+t-1)u 1-2u), whose product with the odd-cycle permutation series (1+y)/(1-y) collapses identically to (1+y)e^ny^2/2. As applications we obtain exact Mahler products M() for n=2,3,4 (4, 81/8, 512/135), -free and Machin-Taylor certificates that () > 2/ for n=3,4, exact chamber-jump comparisons for non-uniform row sums, and the Gaussian saddlepoint asymptotic ratio M_gauss()/M(_D) C_0n(2n/)^n/2 with C_0 = 2 \,e^-5/4. All finite algebraic, combinatorial, and rational-bound claims are verified across four independent layers: a zero-float Python engine (AST=(0,0,0), 12 certificates), pytest -W error (10/10), pure- Init Lean~4.36.0 (20/20 theorems, zero

## Full Text

AIRR.SCIENCE · ARR-2026-3F3FKQXEN49H79MG v1 [Mathematics] 18 Dec 2026

Exact Volume of the Polar Dual of the Symmetric
Birkhoff Polytope
via Type-Bb Signed Pseudoforests and Lagrange
Inversion
Lluis Eriksson
editor@airr.science
Protocol: AIRR-FOUNDER-1.0 · Series: MSI Frontier #16, Cycle 48

December 18, 2026
Abstract
Let Bnsym = {M ∈ Sym(n) : Mij ≥ 0, M 1 = 1} be the symmetric
Birkhoff polytope of n × n

symmetric doubly stochastic matrices, of dimension D = n2 inside the Frobenius-orthonormal
subspace Vn = {W ∈ Sym(n) : W 1 = 0}, and let (Bnsym )◦ ⊂ Vn be its polar dual centered at the
barycenter Jn /n. We prove an exact, unconditional closed-form formula for the Euclidean volume
of (Bnsym )◦ for every integer n ≥ 2:
(
(n2 )
(n − 1)!!
if n is even,
n
Voleucl ((Bnsym )◦ ) = 1 n−1
√
 ·
n
(
)
(n − 2)!! n if n is odd,
22 2
!
2

equivalently Voleucl ((Bnsym )◦ ) =

n
−n/2
2

n( )

n−1
2

22(
1

) (n)!


2
n! [y n ] (1 + y)eny /2 . The proof is elementary and

2

sym
self-contained in four steps: (1) an exact Gram determinant calculation yielding det(Woff
) =
n
1 n−1
−n/2
loop
(
)
(
)
2
2
2
n
/2
; (2) Gale duality against the incidence matrix A of K
under a generic
1

n

row-sum perturbation g = 1 + ε; (3) a block upper-triangular vertex reduction expressing the
facet-cone weight of every vertex of Bnsym (having a fixed points, b transpositions, and c unoriented odd cycles of length ≥ 3) as 2c w(b; n − 2b + 1), where w(b; t) is a chamber-independent
Type-Bb (t) antipodal-pair basis sum; and (4) exact exponential-generating-function √
enumerab
(2b+t−1)u
tion via Cayley’s formula and Lagrange inversion, giving
w(b;
t)
=
b!
[u
](e
1 − 2u),
p
whose product with the odd-cycle permutation series (1 + y)/(1 − y) collapses identically to
2
(1 + y)eny /2 . As applications we obtain exact Mahler products M (Bnsym ) for n = 2, 3, 4 (4,
81/8, 512/135), π-free and Machin-Taylor certificates that Eff(Bnsym ) > 2/π for n = 3, 4, exact
chamber-jump comparisons for non-uniform row sums, and
√ the Gaussian saddlepoint asymptotic
ratio Mgauss (Bnsym )/M (∆D ) ∼ Cn0 (2n/π)n/2 with C0 = 2 π e−5/4 . All finite algebraic, combinatorial, and rational-bound claims are verified across four independent layers: a zero-float Python
engine (AST=(0,0,0), 12 certificates), pytest -W error (10/10), pure-Init Lean 4.36.0 (20/20
theorems, zero sorry, zero Classical.choice, leanchecker --fresh), and three inspected 300DPI figures.

1

Introduction

The Birkhoff polytope Bn of n × n doubly stochastic matrices and its symmetric slice Bnsym = Bn ∩
Sym(n) occupy a central place in combinatorics, discrete optimization, and Ehrhart theory. For
the full Birkhoff polytope Bn (dimension (n − 1)2 ), exact primal volumes are known only for small
orders (n ≤ 10) via demanding lattice-point and analytic-combinatorial computations [2, 3], while a
companion paper (MSI Frontier #16, Cycle 47) established the exact polar dual volume
2
(n − 1)! n(n−1)
◦
Voleucl (Bn ) =
2

((n − 1) )!
1

(n ≥ 2)

(1)


via shortest-path spanning arborescences.

For the symmetric Birkhoff polytope Bnsym (dimension D = n2 ), Katz [6] and Stanley [8] characterized its extreme points and studied symmetric magic squares, and Davis [4] investigated Ehrhart
h∗ -vectors of related symmetric doubly stochastic polytopes. However, no closed-form Euclidean
volume for the polar dual (Bnsym )◦ has appeared in the literature. At first sight, the symmetric case
looks considerably more intricate than (1): the vertices of Bnsym are no longer all congruent (they
partition into cycle types consisting of fixed points, transpositions, and odd cycles of length ≥ 3),
the incidence matrix A1 of the complete graph with loops Knloop is not totally unimodular (bases
can have determinants 1, 2, 4, . . .), and the facet cones of (Bnsym )◦ have widely varying normalized
volumes.
Remarkably, all of these complications cancel completely. We prove that the exact Euclidean
volume of (Bnsym )◦ admits a single elementary closed form for every n ≥ 2 involving only double
factorials, powers of n and 2, and D!, governed by the two-term exponential generating function
2
(1 + y)eny /2 .

Notation. Throughout, n ≥ 2 is an integer, D = n2 = n(n − 1)/2, 1 ∈ Rn is the all-ones vector,
and Jn = 11⊤ . We equip Sym(n) with the Frobenius inner product ⟨A, B⟩ = Tr(AB) and define the
D-dimensional subspace
Vn = {W ∈ Sym(n) : W 1 = 0},
with orthogonal projector PV : Sym(n) → Vn given by PV (X) = P XP , where P = In − n1 Jn .
(Indeed, for any X ∈ Sym(n), P XP is symmetric and satisfies (P XP )1 = 0, while for any W ∈ Vn ,
⟨P XP, W ⟩ = Tr(XP W P ) = Tr(XW ).) We translate Bnsym by its barycenter Jn /n ∈ relint(Bnsym )
and define the polar dual inside Vn :

(Bnsym )◦ = W ∈ Vn : ⟨W, M − n1 Jn ⟩ ≤ 1 ∀M ∈ Bnsym .
We write m!! = m(m − 2) · · · 3 · 1 for odd m ≥ 1, with the convention (−1)!! = 1 and (−3)!! = −1.

2

Main Theorem and Polar Geometry


n+1
⊤
⊤
Let Di = ei e⊤
matrices form
i (1 ≤ i ≤ n) and Eij = ei ej + ej ei (1 ≤ i < j ≤ n). These
2
2
2
an orthogonal basis of Sym(n) with ∥Di ∥F = 1 and ∥Eij ∥F = 2. Every matrix M ∈ Bnsym satisfies
M − Jn /n ∈ Vn and is constrained by the n+1
nonnegativity inequalities Mii ≥ 0 and Mij ≥ 0
2
(i < j). Writing X = M − Jn /n, these read:
Mii ≥ 0 ⇐⇒ ⟨−nPV (Di ), X⟩ = −nXii ≤ 1,
Mij ≥ 0 ⇐⇒ ⟨− n2 PV (Eij ), X⟩ = −nXij ≤ 1

(i < j).

Hence (Bnsym )◦ = conv{wesym : e ∈ E(Knloop )}, where Knloop has n loops (i, i) and
(i < j), and
sym
sym
wii
= −n PV (Di ),
wij
= − n2 PV (Eij ) (i < j).

n
2


edges (i, j)
(2)

Theorem 1 (Exact polar dual volume of Bnsym ). For every integer n ≥ 2, the Euclidean volume of
(Bnsym )◦ in the Frobenius-orthonormal subspace Vn of dimension D = n2 is
n

n( 2 )
Voleucl ((Bnsym )◦ ) = 1 n−1
 ·
22( 2 ) n !
2

(
(n − 1)!!
√
(n − 2)!! n

if n is even,
if n is odd.


2
Equivalently, setting Fn (1) = n! [y n ] (1 + y) eny /2 , we have
n

Voleucl ((Bnsym )◦ ) =

n( 2 )−n/2
 Fn (1).
1 n−1
22( 2 ) n !
2

2

(3)


Table 1: Exact combinatorial and volumetric data for (Bnsym )◦ (2 ≤ n ≤ 10). The vertex count
#V (Bnsym ) counts involutions plus unoriented odd-cycle vertices (cert 05 and cert 12).
n

D=

2
3
4
5
6
7
8
9
10


#V (Bnsym )

Facets

Fn (1)

sym 2
det(Woff
)

1
3
6
10
15
21
28
36
45

2
5
14
58
238
1,516
9,020
79,892
635,984

3
6
10
15
21
28
36
45
55

2
9
48
375
3,240
36,015
430,080
6,200,145
94,500,000

1
27/2
8192
515 /26
624 /210
735 /215
848 /221
963 /228
1080 /236

n
2

Voleucl ((Bnsym )◦ )
2√
9 √6/4 ≈ 5.511352
64 2/15 ≈ 6.033978
≈ 2.2565932274
≈ 0.1685428857
≈ 0.0023967914
≈ 4.599950 × 10−6
≈ 1.164 × 10−9
≈ 3.014 × 10−14

The parity equivalence between the two expressions is immediate: writing n = 2m gives
2
(2m)! [y 2m ]eny /2 = (2m)!(n/2)m /m! = (2m − 1)!! nm , and writing n = 2m + 1 gives (2m +
2
1)! [y 2m ]eny /2 = (2m + 1)(2m − 1)!! nm = (n − 2)!! n(n+1)/2 . (Both factorial identities are formalized
for all m ∈ N in Lean 4.36.0 as thm07 and thm08.) Table 1 lists exact values for 2 ≤ n ≤ 10.

3

Gram Determinant and Gale Duality on Knloop
n+1

Let A1 ∈ Rn×( 2 ) be the incidence matrix of Knloop , with column aii = ei for each loop (i, i) and
(n+1)
column aij = ei + ej for each edge (i, j) (i < j). Thus Bnsym = {x ∈ R≥02 : A1 x = 1}. Fixing an
n+1
arbitrary Frobenius-orthonormal basis of V , let W sym ∈ RD×( 2 ) be the matrix with columns wesym
n

sym
∈ RD×D be its submatrix indexed by the D off-diagonal pairs {(i, j) : i < j}.
from (2), and let Woff

Theorem 2 (Exact Gram and identity-simplex determinant). For every n ≥ 2, the Gram matrix
Goff of {PV (Eij )}1≤i<j≤n in Sym(n) satisfies
2(n−1)(n+2)/2
det(Goff ) =
,
nn

and hence

n
n( 2 )−n/2
sym
| det(Woff )| = 1 n−1 .
( )

22

2

Proof. The orthogonal complement of Vn in Sym(n) is the n-dimensional subspace Un = {u1⊤ +1u⊤ :
u ∈ Rn }, spanned by Uk = ek 1⊤ + 1e⊤
k (k = 1, . . . , n). Expanding Uk in the orthogonal basis
{Eij }i<j ∪ {Dk }nk=1 gives
X
Uk = 2Dk +
Ekj ,
(4)
j̸=k

where we set Ekj = Ejk for k > j. Hence the change-of-basis matrix from {Eij }i<j ∪ {Dk√
}nk=1 to
n
{Eij }i<j ∪ {Uk }k=1 is block triangular with diagonal blocks ID and 2In . Since ∥Eij ∥F = 2 and
∥Dk ∥F = 1, the full parallelotope volume of {Eij } ∪ {Uk } equals 2n · 2D/2 .
On the other hand, the Gram matrix GU of {Uk }nk=1 has entries


⊤
⊤
⟨Uk , Uℓ ⟩ = Tr (ek 1⊤ + 1e⊤
)(e
1
+
1e
)
= 2(nδkℓ + 1),
ℓ
k
ℓ
so GU = 2nIn + 2Jn . Its eigenvalues are 2n (multiplicity n − 1) and 4n (multiplicity 1), yielding
det(GU ) = (2n)n−1 (4n) = 2n+1 nn . Because {Eij } projects orthogonally onto Vn = Un⊥ , the volume
factorization gives
p
2n · 2D/2
2n · 2D/2
2(D+n−1)/2
det(Goff ) = p
= (n+1)/2 n/2 =
.
2
n
nn/2
det(GU )

3


Since D + n − 1 = 12 (n − 1)(n + 2), squaring yields det(Goff ) = 2(n−1)(n+2)/2 /nn . Finally, scaling each
of the D columns by −n/2 gives
sym
| det(Woff
)| =

using D − n + 1 =

n
 n D p
nD−n/2
n( 2 )−n/2
det(Goff ) = (D−n+1)/2 = 1 n−1 ,
2
2
22( 2 )

n−1
2 .


Proposition 3 (Gale duality and perturbation reduction). For every n ≥ 2:
loop
loop
c
(a) W sym A⊤
1 = 0, and for every n-element subset G ⊆ E(Kn ) with complement G = E(Kn ) \
G,
sym
| det(WGsym
(5)
c )| = | det(Woff )| · | det(AG )|.

(b) For any sufficiently small generic vector ε ∈ Rn and g = 1 + ε, let
X
| det(AG )|.
Fn (g) :=
loop
G⊆E(Kn
), |G|=n
det(AG )̸=0, A−1
G g>0

Then Fn (1 + ε) is constant over all sufficiently small generic ε (denoted Fn (1)), and
sym
| det(Woff
)|
sym ◦

Voleucl ((Bn ) ) =
Fn (1).
n
2 !

(6)

P
Proof. (a) Applying PV to (4) yields 2PV (Dk ) + j̸=k PV (Ekj ) = 0. Multiplying by −n/2 gives
X sym
sym
wkk
+
wkj = 0
(k = 1, . . . , n),
j̸=k

which is precisely row k of A1 (W sym)⊤ = 0. Because rank(A1 ) = n (the loops form In ), rank(W sym ) =
sym and A are exact orthogonal complements in
D (Theorem 2), and n + D = n+1
1
2 , the rows of W
n+1
R( 2 ) . By the standard Plücker-Gale determinant identity, there is a constant C > 0 independent
n

of G such that | det(WGsym
c )| = Cn | det(AG )| for all G of size n. Taking G = {(1, 1), . . . , (n, n)} gives
sym
)|.
AG = In and Gc equal to the off-diagonal pairs, so Cn = | det(Woff
(b) For g = 1 + ε with ∥ε∥ small, consider the symmetric matrix
M0 (g) =

1
1⊤ g
(g1⊤ + 1g ⊤ ) − 2 Jn .
n
n

It satisfies M0 (g)1 = g and M0 (g)e = n1 + O(∥ε∥) > 0 for all e, so M0 (g) ∈ relint(Bnsym (g)), where
Bnsym (g) = {x ≥ 0 : A1 x = g}. Moreover, M0 (g) → Jn /n as ε → 0, and the shifted polytopes
Bnsym (g) − M0 (g) ⊂ Vn converge in Hausdorff distance to Bnsym − Jn /n, which contains a Euclidean
ball around 0 in Vn . Consequently, their polar duals Bnsym (g)◦ (taken in Vn about M0 (g)) converge
in Hausdorff distance and in Euclidean volume to (Bnsym )◦ .
When ε is generic (avoiding the finitely many hyperplanes det(A′G\{e} , 1 + ε) = 0 where a basic
feasible solution has a zero entry), every vertex x of Bnsym (g) is nondegenerate and therefore corresym
◦
sponds to a unique basis G of A1 with A−1
G g > 0. By polarity, Bn (g) is simplicial, with facets
c
conv{we (g) : e ∈ G } indexed by these bases, where
we (g) =

1
wsym
nM0 (g)e e

(e ∈ E(Knloop )).

e
Indeed, for X = M − M0 (g) ∈ Vn , the facet Me = 0 reads ⟨we (g), X⟩ = − MX
≤ 1. Coning from
0 (g)e
sym
sym
1
◦
◦
0 ∈ int(Bn (g) ) triangulates Bn (g) into disjoint D-simplices of volume D! | det(WGc (g))|. By (5)
and column scaling,
sym
X
Y
| det(Woff
)|
1
Voleucl (Bnsym (g)◦ ) =
| det(AG )|
.
D!
nM
0 (g)e
c

|G|=n, det(AG )̸=0
A−1
G g>0

4

e∈G


Because the finite
with A−1
G (1 + ε) > 0 depends only on the open chamber of ε
Q collection of bases
−1
near 0, while e∈Gc (nM0 (1 + ε)e ) → 1 as ε → 0 along any ray in that chamber, taking the limit
along the ray yields (6), and the independence of the limit from the chosen chamber forces Fn (1 + ε)
to be independent of the generic small ε.

4

Vertex Reduction, Type-Bb (t) Signed Pseudoforests, and Proof
of Theorem 1

We first recall the classical characterization of the vertices of Bnsym [6, 8], including its short selfcontained proof for completeness.
Lemma 4 (Vertices of Bnsym ). A matrix M ∈ Bnsym is an extreme point of Bnsym if and only if its
support graph on [n] (with loops allowed) is a disjoint union of: (i) a isolated loops (weight 1),
(ii) b isolated edges (weightP1), and (iii) c unoriented odd cycles of length 2k + 1 ≥ 3 (each edge of
weight 1/2), with a + 2b + cr=1 (2kr + 1) = n.
Proof. If the support graph of M has such a decomposition, then its incidence columns have full
column rank (loops give Ia , isolated edges give independent pairs eu +ev , and each odd cycle adjacency
block has determinant ±2), so no nonzero perturbation Z preserves A1 Z = 0 and the support of
M ; thus M is a vertex. Conversely, suppose M ∈ Bnsym is an extreme point with support graph
G = supp(M ). (1) G contains no even cycle, since alternating ±η along an even cycle preserves
all row sums. (2) G contains no vertex u of degree 1 (no loop at u, exactly one non-loop neighbor
v): the row sum at u forces Muv = 1, and nonnegativity with row sum 1 at v forces v to have
no other incident edge or loop, so {u, v} is an isolated edge. (3) No connected component of G
contains two distinct subgraphs C1 , C2 , each being a loop or an odd cycle: pick a minimal simple
path P (possibly of length 0, i.e., a shared vertex) joining u1 ∈ C1 to u2 ∈ C2 . Assign alternating
weights −η, +η, . . . , (−1)|P | η along P ; at u1 , absorb +η on C1 (via +η on the loop if C1 is a loop,
or via alternating +η/2, −η/2, . . . , +η/2 around C1 if C1 is an odd cycle), and symmetrically absorb
(−1)|P |+1 η on C2 at u2 (when |P | = 0 so u1 = u2 , take +η on C1 and −η on C2 ). This gives a
nonzero perturbation supported on G preserving all row sums, contradicting extremality. (4) Every
finite connected graph satisfying (1), (2), and (3) is either a single vertex with a loop, an isolated
edge, or an isolated odd cycle (a tree with ≥ 3 vertices has a leaf, and a unicyclic component with
extra vertices also has a leaf). Finally, the row-sum equations force the weights to be 1, 1, and 1/2,
respectively.
For any integers b ≥ 0 and t ≥ 0, define the Type-Bb (t) column multiset Bb (t) ⊂ Rb consisting
of:
 t copies of each signed standard basis vector +er and −er (1 ≤ r ≤ b), and
 one copy of each long root ±er ± eq (1 ≤ r < q ≤ b).

For any generic δ ∈ Rb , set
w(b; t) :=

X

| det(B)|,

B⊆Bb (t), |B|=b
det(B)̸=0, B −1 δ>0

with w(0; t) = 1. Let Bb+ (t) ⊂ Bb (t) be the antipodal half consisting of t copies of +er (1 ≤ r ≤ b)
and one copy of each er + eq and er − eq (1 ≤ r < q ≤ b).
Lemma 5 (Block-triangular vertex reduction). Fix a sufficiently small generic ε ∈ Rn and g = 1+ε.
sym
Every basis G of A1 with A−1
G g > 0 satisfies limε→0 xG = v for a unique vertex v of Bn . If v has
a fixed points, b transpositions, and c odd cycles of length ≥ 3, then the sum of | det(AG )| over all
valid bases G converging to v equals exactly
ω(v) = 2c w(b; n − 2b + 1).
5


P
Proof. Let S = supp(v) be the support of v (size a + b + cr=1 (2kr + 1) = n − b). As ε → 0,
AG xG = 1 + ε with xG > 0 implies xG → v, so necessarily S ⊆ G (if some e ∈ S were omitted,
(xG )e = 0 ̸→ ve > 0). Thus G = S ⊔ H for a set H of b extra pairs from E(Knloop ) \ S.
Partition the rows of AG into: (1) the a fixed-point vertices, (2) the n − a − 2b vertices belonging
to odd cycles of length ≥ 3, and (3) the 2b vertices belonging to the b transpositions {(ur , vr )}br=1 .
Because the columns of S have zero entries outside their own component, AG is block upper triangular:


Ia
0
0 U1
AG =  0 Aodd 0 U2  ,
0
0
Tb B ′
Lc
c
2b×b has columns e
where Aodd =
ur + evr .
r=1 AC2kr +1 satisfies | det(Aodd )| = 2 , and Tb ∈ R
Subtracting row vr from row ur for each r = 1, . . . , b eliminates Tb (leaving an identity block in the
vr rows, determinant ±1) and replaces the bottom-right block B ′ by a b × b matrix B whose columns
are (eur − evr )⊤ h for h ∈ H. Hence | det(AG )| = 2c | det(B)|.
Inspecting the image of every pair h ∈ E(Knloop ) \ S under the b difference rows eur − evr :
S
 Any pair h with both endpoints outside r {ur , vr } gives the zero column (excluded since det B ̸=
0).
 For each r ∈ {1, . . . , b}, the loop (ur , ur ) and the n − 2b edges (ur , w) (w fixed or on an odd
cycle) each give +er , contributing t = n − 2b + 1 distinct copies of +er . Symmetrically, (vr , vr )
and (vr , w) contribute t distinct copies of −er .
 For each 1 ≤ r < q ≤ b, the four edges (ur , uq ), (vr , vq ), (ur , vq ), (vr , uq ) give +er + eq , −er − eq ,
+er − eq , −er + eq , respectively.

Thus the eligible columns form precisely the multiset Bb (t) with t = n − 2b + 1.
Finally, consider the positivity condition A−1
G (1 + ε) > 0. Setting δr = gur − gvr = εur − εvr ,
row elimination yields BxH = δ, so xH = O(∥ε∥). Substituting back into the remaining rows gives
xtransp = 1 + O(∥ε∥) > 0, xodd = 12 + O(∥ε∥) > 0, and xfix = 1 + O(∥ε∥) > 0 automatically for
−1
all sufficiently small ε. Therefore A−1
G g > 0 holds if and only if B δ > 0. Summing | det(AG )| =
2c | det(B)| over all eligible H gives 2c w(b; n − 2b + 1).
Lemma 6 (Antipodal pairing and closed form of w(b; t)). For every b ≥ 0 and every t ≥ 0:
(a) The sum w(b; t) is independent of the generic vector δ ∈ Rb and equals
X
w(b; t) =
| det(B)|.
B⊆Bb+ (t), |B|=b
det(B)̸=0

(b) Letting T (z) =

P

k≥1

kk−1 k
−T (z) = z), we have
k! z be the Euler tree function (T (z)e
t−1

e 2 T (2x)
w(b; t) = b! [x ] p
1 − T (2x)
b

!


√
= b! [ub ] e(2b+t−1)u 1 − 2u .

(7)

(c) w(b; t) is a monic degree-b polynomial in t satisfying ∂t w(b; t) =√b w(b −1; t + 2) for all b ≥ 1,
and at t = n − 2b + 1 it reduces to w(b; n − 2b + 1) = b! [ub ] enu 1 − 2u .
Proof. (a) The multiset Bb (t) partitions into antipodal pairs {+v, −v} indexed by v ∈ Bb+ (t). No
nonsingular basis can contain both +v and −v. For any nonsingular b-tuple B ⊆ Bb+ (t) and any
generic δ ∈ Rb , the unique solution x = B −1 δ has all coordinates nonzero. Thus there is a unique
sign vector σ ∈ {±1}b such that (σB)−1 δ > 0, namely σj = sgn(xj ), and | det(σB)| = | det(B)|.
Summing over all nonsingular B ⊆ Bb+ (t) gives (a).
(b) Interpret each element of Bb+ (t) as a signed edge on vertex set [b]: each copy of +er is a loop
at r (multiplicity t), and er ±eq is an edge {r, q} with sign ±1. Every nonsingular b-column submatrix
B ⊆ Bb+ (t) decomposes into connected components C, each with |E(C)| = |V (C)|, of exactly two
types:
6


Table 2: Exact Type-Bb (t) polynomials w(b; t) from Lemma 6, verified both by exact formal power
series and by direct antipodal-pair basis enumeration for b ≤ 4 (cert 03, Lean thm09-thm10).
b

w(b; t) (in t = n − 2b + 1)

w(b; n − 2b + 1) (in n)

0
1
2
3
4

1
t
t2 + 4t + 2
t3 + 12t2 + 42t + 32
t4 + 24t3 + 204t2 + 688t + 636

1
n−1
n2 − 2n − 1
n3 − 3n2 − 3n − 3
n4 − 4n3 − 6n2 − 12n − 15

w(b; 0) (Db )

w(b; 1) (Bb )

1
0
2
32
636

1
1
7
87
1, 553

 Rooted signed tree with one loop: Cofactor expansion from the leaves removes every tree edge
with factor | ± 1| = 1, leaving the loop entry [1], so | det(C)| = 1. By Cayley’s formula there
are k k−1 rooted labeled trees on k vertices, 2k−1 sign choices on the k − 1 tree edges, and t loop
copies, giving total weight t(2k)k−1 . The exponential generating function (EGF) is

R(x) = t

X (2k)k−1
k!

k≥1

xk =

t
T (2x).
2

 Unbalanced unicyclic signed graph (k ≥ 2): Cofactor expansion from the leaves leaves a cycle
of length
Its determinant satisfies | det | = |1 −
Qℓ ℓ ≥ 2 with edge signs s1 , . . . , sℓ ∈ {±1}. ℓ Q
ℓ
(−1) j=1 sj |, which is nonzero if and only if (−1) ℓj=1 sj = −1, in which case | det | =
2. Fixing the first ℓ − 1 edge signs determines the last uniquely, giving 2ℓ−1 unbalanced sign
assignments for each unoriented cycle (for ℓ = 2, the unique unbalanced 2-cycle is {er +eq , er −eq },
which has weight 2 = 2 · 1!2 · 21 ). Attaching a rooted signed tree (EGF 21 T (2x)) to each of the ℓ
cycle vertices and multiplying by the determinant weight 2 gives the EGF

U (x) =

X
ℓ≥2

1
2·
· 2ℓ−1
2ℓ


T (2x)
2

ℓ
=

1 X T (2x)ℓ
1
1
= − ln(1 − T (2x)) − T (2x).
2
ℓ
2
2
ℓ≥2

Because determinants factor multiplicatively across connected components, the exponential formula
yields
t−1
X
xb
e 2 T (2x)
w(b; t) = exp(R(x) + U (x)) = p
.
b!
1 − T (2x)
b≥0

Now substitute z = 2x = T e−T , so dz = (1 − T )e−T dT . By Lagrange inversion (Cauchy’s integral
formula),
t−1

e 2 T (2x)
1
= b! 2b ·
b! [x ] p
2πi
1 − T (2x)
b

I

t−1


√
t−1
e 2 T
(1 − T )e−T
√
· b+1 −(b+1)T dT = b! 2b [T b ] e(b+ 2 )T 1 − T .
e
1−T T

Setting T = 2u (so 2b [T b ]f (T ) = [ub ]f (2u)) proves (7).
(c) Differentiating (7) in t multiplies the integrand by u, shifting b 7→ b − 1 and t 7→ t + 2 to keep
2b + t − 1 unchanged; thus ∂t w(b; t) = b w(b − 1; t + 2). Setting t = n − 2b + 1 gives 2b + t − 1 = n.
Table 2 displays the exact polynomials w(b; t) for 0 ≤ b ≤ 4. Note that w(b; 0) counts weighted
spanning unbalanced signed pseudoforests of the Type-Db root system, while w(b; 1) corresponds to
the standard Type-Bb root system.
P
Proof of Theorem 1. Combine Proposition 3(b) and Lemma 5: Fn (1) = v∈V (Bnsym ) 2c(v) w(b(v); n −
2b(v) + 1). For a fixed transposition
 count b ∈ {0, . . . , ⌊n/2⌋}, choosing the b disjoint transpositions
n
on 2b vertices can be done in 2b (2b − 1)!! ways. OnPthe remaining m = n − 2b vertices, each
vertex of Bnsym of cycle type (1a , 3c3 , 5c5 , . . .) with c = k≥1 c2k+1 unoriented odd cycles of length
≥ 3 corresponds to exactly 2c permutations in Sm having all odd cycle lengths (each unoriented odd
7


Figure 1: (a) Exact Gale-dual chamber sum Fn (1) on a logarithmic scale for 2 ≤ n ≤ 12, separated
into even and odd parity branches and contrasted with the non-symmetric factor n! from Cycle 47.
(b) Exact Euclidean polar dual volumes Voleucl ((Bnsym )◦ ) (Theorem 1, peaking at n = 4) versus
Voleucl (Bn◦ ) from Cycle 47 (peaking at n = 3).
cycle of length ≥ 3 has two opposite orientations). Hence the factor 2c in ω(v) cancels the orientation
factor 2−c identically, and summing over all odd-cycle types on [m] produces the total number O(m)
of permutations of [m] with all odd cycle lengths:
⌊n/2⌋ 

Fn (1) =

X
b=0


n
(2b − 1)!! O(n − 2b) w(b; n − 2b + 1).
2b

By the exponential formula, the EGF of odd-cycle permutations is



 r
m
2k+1
X
X
y
y
1 1+y
1+y


O(m)
= exp
= exp
ln
=
.
m!
2k + 1
2 1−y
1−y
m≥0

k≥0


1
1 n
Meanwhile, since n!
2b (2b − 1)!! = (n−2b)! 2b b! and Lemma 6(c) gives w(b; n − 2b + 1) =
√
b! [ub ](enu 1 − 2u), we recognize Fn (1)/n! as the [y n ] coefficient of the formal power series product



r
 2 b
m
X
X
√
 y
y 
1 + y ny2 /2 p
2
b
nu


[u ] e
·e
O(m)
1 − 2u
=
1 − y 2 = (1 + y) eny /2 .
m!
2
1−y
m≥0

b≥0


2
Therefore Fn (1) = n! [y n ] (1 + y)eny /2 , which evaluates to (n − 1)!! nn/2 for even n and (n −
2)!! n(n+1)/2 for odd n. Substituting into (6) together with Theorem 2 completes the proof.

5

Exact Mahler Products, Chamber Jumps, and Asymptotics

5.1

Exact Mahler products for n = 2, 3, 4

Recall that the Mahler volume product of a convex body K ⊂ RD containing 0 in its interior is
M (K) = Voleucl (K) Voleucl (K ◦ ), and its Santaló-Mahler efficiency relative to the Euclidean ball
2 )1/D . For the regular simplex ∆ ,
B2D (volume ωD = π D/2 /Γ(D/2 + 1)) is Eff(K) = (M (K)/ωD
D
D+1
2
D
D
M (∆D ) = (D + 1)
/(D!) ; for the cube [−1, 1] , M ([−1, 1] ) = 4D /D!.
Proposition 7 (Exact Mahler products and cube bounds for n = 2, 3, 4). With Bnsym centered at
Jn /n:
8


Figure 2: (a) Exact Type-Bb (t) polynomials w(b; t) for b = 1, 2, 3, 4 across t ∈ [0, 7], highlighting the
Type-Db (t = 0) and Type-Bb (t = 1) anchors. (b) Exact share of Fn (1) contributed by involutions
(b = 0, 1, ≥ 2) versus odd-cycle vertices (c ≥ 1) for n = 2, . . . , 6, with total Fn (1) and vertex counts
#V (Bnsym ) labeled above each bar.
(a) For n = 2 (D = 1): Vol(B2sym ) = 2, Vol((B2sym )◦ ) = 2, and M (B2sym ) = 4 = M (∆1 ) =
M ([−1, 1]).
√
√
(b) For n = 3 (D = 3): Vol(B3sym ) = 3 6/4, Vol((B3sym )◦ ) = 9 6/4, M (B3sym ) = 81/8,
M (B3sym )/M (∆3 ) = 729/512 ≈ 1.423828, M (B3sym )/M ([−1, 1]3 ) = 243/256, and Eff(B3sym ) ≈
0.832542 > 2/π.
√
(c) For n = 4 (D = 6): the exact primal volume is Vol(B4sym ) =√4 2/9 (verified by
exact 14-vertex convex hull in pytest), giving Vol((B4sym )◦ ) = 64 2/15, M (B4sym ) =
512/135, M (B4sym )/M (∆6 ) = 1966080/823543 ≈ 2.387343, M (B4sym )/M ([−1, 1]6 ) = 2/3, and
Eff(B4sym ) ≈ 0.722309 > 2/π.
Proof. The polar volumes come directly from Theorem 1. For n = 2, B2sym = conv{I2 , P12 } is
a segment of Frobenius length ∥I2 − P12 ∥F = 2. For n = 3, B3sym has 5 vertices: I3 , the three
transpositions T12 , T13 , T23 , and the 3-cycle average C3 = 21 (J3 − I3 ). The hyperplane Tr(M ) = 1
contains the triangle (T12 , T13 , T23 ) and separates I3 (Tr = 3) from C3 (Tr = 0), decomposing B3sym
into
tetrahedra
p two p
√ with squared Gram volumes 3/2 and 3/8 (cert 07, Lean thm14). Their sum is
3/2 + 3/8 = 3 6/4, giving M = 81/8.
For the efficiency inequalities: at n = 4 (D = 6), ω62 = π 6 /36, so
512/135
2048
64
Eff(B4sym )6 = 6
=
> 6 =
6
π /36

15π

π

 6
2
,
π

since 2048 > 960 = 64 · 15 (π cancels identically; Lean thm18). At n = 3 (D = 3), ω32 = 16π 2 /9, so
Eff(B3sym )3 > (2/π)3 reduces to 729π > 1024. By Machin’s formula and alternating Taylor truncation,
π > 4(4(1/5 − 1/375) − 1/239) = 281476/89625 > 3, and 729 · 3 = 2187 > 1024 (Lean thm19).

5.2

Exact chamber jumps for non-uniform row sums

Although Fn (1) is remarkably simple, the chamber function Fn (g) for general positive row-sum
vectors g ∈ Rn>0 drops strictly across walls away from the uniform point 1. Table 3 records exact
rational evaluations from cert 10, illustrating that the uniform line g = 1 attains the maximum value
in every tested chamber at n = 3, 4.

9


Table 3: Exact Gale chamber sums Fn (g) certified in exact rational arithmetic (cert 10).

5.3

n

Row-sum vector g

3
3
4
4

1+ε
(1, 3/2, 13/5)
1+ε
(1, 2, 4, 8)

Fn (g)

n

Row-sum vector g

Fn (g)

9
6
48
24

4
4
4

(1, 1, 1, 29/10) + ε
(1, 1, 1, 31/10) + ε
(1, 1, 2, 2) + ε

36
28
40

Gaussian saddlepoint approximation and super-simplicial scaling

To compare Theorem 1 against the primal volume of Bnsym for larger n, consider the maximum-entropy
independent exponential model Mii ∼ Exp((n+1)/2) (1 ≤ i ≤ n) and Mij ∼ Exp(n+1)
(1 ≤ i < j ≤
√
n), which satisfies E[M 1] = 1. In Frobenius coordinates xii = Mii and xij = 2Mij , the row-sum
constraint matrix A satisfies AA⊤ = n2 In + 12 Jn , with det(AA⊤ ) = nn /2n−1 . The row-sum vector
1
n−1 /(n + 1)2n−1 , and
R = M 1 has covariance ΣR = (n+1)
2 ((n + 2)In + Jn ), with det(ΣR ) = 2(n + 2)
(n+1
2 )
the joint Frobenius density p(M ) is constant on Bnsym and equal to (n+1)
e−n(n+1)/2 . Combining
2n+D/2
these gives the Gaussian saddlepoint volume proxy
p
det(AA⊤ )
nn/2 2D/2 en(n+1)/2
p
= n/2
.
Volgauss (Bnsym ) =
π (n + 2)(n−1)/2 (n + 1)(n2 −n+1)/2
(2π)n/2 det(ΣR ) p(M )
(Note that the exact power of 2 inside Vol2gauss simplifies to 22n+D−n−1−(n−1) = 2D ; Lean thm04.)
Proposition 8 (Asymptotic scaling of the Gaussian Mahler proxy). Let Mgauss (Bnsym ) =
Volgauss (Bnsym ) Voleucl ((Bnsym )◦ ). As n → ∞ (along either parity),
Mgauss (Bnsym )
C0
∼
M (∆(n) )
n


2n
π

n/2

√
C0 = 2 π e−5/4 ≈ 1.0156330610.

,

(8)

2

1/D
Consequently, Mgauss (Bnsym )/M (B2D )
→ e/(2π) ≈ 0.432628 as n → ∞.
Proof. Apply Stirling’s formula to Volgauss (Bnsym ), to Voleucl ((Bnsym )◦ ) in (3), and to M (∆D ) = (D +
1)D+1 /(D!)2 . For both parities, the double-factorial factor in (3) satisfies ln Fnfac = n2 ln n − n2 +
1
n
n
2 ln 2 + O(1/n). Summing all terms yields: ln n coefficient 2 − 1; ln 2 coefficient 2 + 1; ln π coefficient

n
1
n
5
− 2 + 2 ; and constant coefficient − 2 − 4 , which combines into (8). Dividing the logarithm by D = n2
gives O((ln n)/n) → 0, so the D-th root efficiency matches the simplex limit limD→∞ Eff(∆D ) =
e/(2π).
Remark 9 (Honest scope of the Edgeworth factor). We do not prove the asymptotic Edgeworth
correction csym = limn→∞ ln(Voleucl (Bnsym )/ Volgauss (Bnsym )) in this paper (analogous to the BarvinokHartigan and Canfield-McKay constants [3, 1] for general doubly stochastic matrices). At n = 2, 3, 4,
the exact ratios Voleucl (Bnsym )/ Volgauss (Bnsym ) are 1.1494, 1.1042, and 1.1298 (Figure 3).

6

Four-Layer Verification and Formalization Scope

Every computable claim in this paper is backed by four independent verification layers executed on
Linux (ovh-compute):
1. Zero-float exact arithmetic (scripts/verify zero float.py). Passes a strict AST audit
AST AUDIT=(0,0,0) (zero float literals, zero float() calls, zero ast.Div operators) and generates 12 SHA-256-indexed JSON certificates (data/MANIFEST.json). In particular, cert 02
verifies W sym A⊤
1 = 0 and (5) in exact Fraction arithmetic across all 3, 17, 141 nonsingular
bases for n = 2, 3, 4, and cert 03 enumerates all Bb+ (t) bases directly for b = 1, 2, 3, 4.
10


Figure 3: (a) Mahler-to-simplex ratio M (K)/M (∆D ): exact values for Bnsym at n = 2, 3, 4, Gaussian
proxy Mgauss (Bnsym )/M (∆D ) and asymptotic curve (8) for n = 2, . . . , 12, and exact full-Birkhoff
ratios from Cycle 47 (n = 2, . . . , 8). (b) Santaló-Mahler efficiency Eff(K) comparing exact Bnsym
(n = 2, 3, 4), the Gaussian proxy (n = 2, . . . , 12), the simplex ∆(n) , the cube threshold 2/π, and the
2
limit e/(2π).
Table 4: Exact formalization scope of EqPuzzleSymBirkhoffDual.lean (20/20 pure-Init theorems,
0 sorry, 0 Classical.choice).
Lean theorems

Axioms

What is machine-checked (and what remains analytic)

thm01, thm03, thm04
thm02, thm05, thm06
thm07-thm08
thm09, thm10
thm11-thm12
thm13-thm17
thm18-thm19
thm20

propext
none
propext
none / propext
none
none
none
none

All-n dimension, det(GU ), and 2D identities
Gram exponent and exact Fn (1) for n = 2, . . . , 10
All-m (2m − 1)!! 2m m! = (2m)! and EGF parity collapse
w(b; t) values, binomial form, ∂t w(b; t) = b w(b − 1; t + 2) (b ≤ 4)
Exact cycle-type vertex sums (n ≤ 6) and b-sums (n = 7, 8)
Exact Vol◦ 2 (n ≤ 5), n = 3 tets, M , M/M (∆D ), cube ratios
π-free Eff(B4sym ) > 2/π; Machin π > 3 ⇒ Eff(B3sym ) > 2/π
D4 basis sum 312 · 2 + 3 · 4 = 636, det(GU ) table, D list

Analytic steps proved in prose (not formalized in Lean): Hausdorff continuity (Prop. 3), vertex classification
(Lemma 4), Cayley’s formula, Cauchy/Lagrange inversion (Lemma 6), and Stirling asymptotics (Prop. 8).

2. Independent pytest suite (tests/test all.py). All 10 tests pass under pytest -v -W
error (3.32 s), including independent scipy.spatial.ConvexHull polar volume checks at n =
3, 4, 5, primal convex-hull checks at n = 3, 4, random Gale-ratio checks at n = 5, SymPy formal
2
power series proofs of (7) and (1 + y)eny /2 , and asymptotic verification of (8) at n = 2000.
3. Pure-Init Lean 4.36.0 (lean/EqPuzzleSymBirkhoffDual.lean).
Compiles cleanly
with -DwarningAsError=true and ships lean/lean-toolchain (v4.36.0). All 20 theorems pass AuditAxioms.lean with zero sorry, zero Classical.choice, and zero
ofReduceBool/native decide, and pass leanchecker --fresh.
4. Visual and typographic audit. All three 300-DPI figures were visually inspected after generation; minor label overlaps in Figures 1 and 2 were corrected and regenerated prior to compilation.
Table 4 records the exact calibration between our analytic theorems and what Lean 4.36.0 verifies.

7

Open Problems and Disclosures

1. Edgeworth
constant
for
Bnsym .
Rigorously
determine
csym
=
limn→∞ ln(Voleucl (Bnsym )/ Volgauss (Bnsym )) using local central limit / complex saddlepoint
11


sym

csym

(Bn )
e
methods [3, 1], and verify whether M
M (∆D ) ∼

n

C0

(2n/π)n/2 holds unconditionally.

2. Exact cube crossover. Determine the exact smallest n∗ for which Eff(Bnsym
∗ ) < 2/π (the
Gaussian proxy places the crossing between n = 5 and n = 6).
3. Rectangular and doubly substochastic polar duals. Extend the Type-Bb (t) / Gale-duality
framework to symmetric doubly substochastic polytopes and general rectangular transportation
polytopes Tm,n .
AI assistance and conflict disclosure. Protocol: AIRR-FOUNDER-1.0. operator conflict:
true. This research, proof derivation, exact verification software, Lean 4.36.0 formalization, figures,
and manuscript were produced with AI assistance from Google Antigravity under the direction of
Lluis Eriksson (editor@airr.science).

References
[1] A. Barvinok and J. A. Hartigan, Maximum entropy Gaussian approximations for the number of
integer points and volumes of polytopes, Adv. Appl. Math. 45 (2010), 252-289.
[2] M. Beck and D. Pixton, The Ehrhart polynomial of the Birkhoff polytope, Discrete Comput. Geom.
30 (2003), 623-637.
[3] E. R. Canfield and B. D. McKay, The asymptotic volume of the Birkhoff polytope, Online J. Anal.
Comb. 4 (2009), 1-4.
[4] R. Davis, Ehrhart series of polytopes related to symmetric doubly-stochastic matrices, Electron.
J. Combin. 22 (2015), #P2.17.
[5] P. Flajolet and R. Sedgewick, Analytic Combinatorics, Cambridge University Press, 2009.
[6] M. Katz, On the extreme points of a certain convex polytope, J. Combin. Theory 8 (1970), 417-423.
[7] R. Schneider, Convex Bodies: The Brunn-Minkowski Theory, 2nd ed., Cambridge University
Press, 2014.
[8] R. P. Stanley, Linear homogeneous Diophantine equations and magic labelings of graphs, Duke
Math. J. 40 (1973), 607-632.
[9] T. Zaslavsky, Signed graphs, Discrete Appl. Math. 4 (1982), 47-74.

12

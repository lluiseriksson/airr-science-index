# Exact Character Diagonalization, All-Temperature Uniqueness, and Path Independence for Finite-Group Quantum Double Vertex Models on Regular Trees

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2ZGR5XK4K283QAD1/](https://airr.science/papers/ARR-2026-2ZGR5XK4K283QAD1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2ZGR5XK4K283QAD1/ARR-2026-2ZGR5XK4K283QAD1-v1.pdf](https://airr.science/papers/ARR-2026-2ZGR5XK4K283QAD1/ARR-2026-2ZGR5XK4K283QAD1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2ZGR5XK4K283QAD1` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, ymgenioc78
- **AIRR-RATING-1.4 Screening:** 5.30/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262zgr5xk4k283qad1.v1](https://n2t.net/ark:/77985/a1arr20262zgr5xk4k283qad1.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Character Diagonalization, All-Temperature Uniqueness, and Path Independence for Finite-Group Quantum Double Vertex Models on Regular Trees. AIRR.SCIENCE, ARR-2026-2ZGR5XK4K283QAD1 (v1). https://airr.science/papers/ARR-2026-2ZGR5XK4K283QAD1/

```bibtex
@article{arr_2026_2zgr5xk4k283qad1,
  author  = {Lluis Eriksson},
  title   = {{Exact Character Diagonalization, All-Temperature Uniqueness, and Path Independence for Finite-Group Quantum Double Vertex Models on Regular Trees}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2ZGR5XK4K283QAD1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2ZGR5XK4K283QAD1/},
}
```

## Abstract

Hayakawa, Southwell, Leditto, Chen, and Hsieh (arXiv:2609.39802, 2026) analyzed the classical irrep-label Gibbs measure _lab associated with Kitaev's finite-group quantum double vertex Hamiltonian H_ = -J _v V() A_v, proving volume-uniform spectral gaps on cubic graphs of girth at least six up to t = e^ J - 1 < 2/3 (general finite groups) and t 2 (S_3, computer-assisted). We solve the cavity equations of this model exactly for every nontrivial finite group of order q = | | 2 (Abelian or non-Abelian), every finite inverse temperature [0,) (t = e^ J - 1 [0,),:= tq+t [0, 1)), and every regular tree (2). In the normalized class-function Fourier coordinates X_m(g):= 1H_m(1) _a m(a) _a(g), the exact cavity recursion at any vertex with k 1 incoming child edges of orientations _1,, _k \+1, -1\ diagonalizes completely: \[ X_new(g) = tq + t _j=1^k X_j(g^- _0 _j) \, g \1\. \] Consequently, on every finite rooted tree with arbitrary boundary conditions (free, vertex-terminated, or pinned), |X_v(g)| ^n_v holds sharply, where n_v is the number of internal vertices in the subtree rooted at v. On (2), this yields a unique infinite-volume Gibbs measure _ for every finite t [0,) (with zero Jacobian at the Plancherel fixed point X^*(g) = _g, 1, i.e.\ m^*(a) d_a, for 3), exact temperature-independent Plancherel edge marginals _ (_e = a) = d_a^2/q, exact mutual independence on every finite edge set whose spanning subtree has no internal vertex of degree without an external edge (in particular, for 3, all distinct pairs of edges and all paths), and explicit all-boundary total-variation decay (_e_0^, _e_0^ ') \2, 4 E_L + 2 E_L^2\ with E_L:= (q-1) ^N_L on complete -regular balls of height L (double-exponential in L for 3 at each fixed finite t). For = S_3 on every finite simple graph with () 3, we also prove the exact 2D-irrep edge projection marginal (S) and exact Z_2 conditio

## Full Text

AIRR.SCIENCE · ARR-2026-2ZGR5XK4K283QAD1 v1 [Mathematics] 19 Dec 2026

Exact Character Diagonalization, All-Temperature
Uniqueness, and Path Independence for Finite-Group
Quantum Double Vertex Models on Regular Trees
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
Abstract
Hayakawa, Southwell, Leditto, Chen, and Hsieh (arXiv:2609.39802, 2026) analyzed the
classical irrep-label Gibbs measure
P µlab associated with Kitaev’s finite-group quantum double
vertex Hamiltonian HG = −J v∈V (G) Av , proving volume-uniform spectral gaps on cubic
graphs of girth at least six up to t = eβJ −1 < 2/3 (general finite groups) and t ≤ 2 (S3 , computerassisted). We solve the cavity equations of this model exactly for every nontrivial finite group
Γ of order q = |Γ| ≥ 2 (Abelian or non-Abelian), every finite inverse temperature β ∈ [0, ∞)
t
(t = eβJ − 1 ∈ [0, ∞), θ := q+t
∈ [0, 1)), and every regular tree T∆ (∆ ≥ 2). In the normalized
P
class-function Fourier coordinates Xm (g) := Hm1(1) a∈b
m(a)χa (g), the exact cavity recursion
Γ
at any vertex with k ≥ 1 incoming child edges of orientations ε1 , . . . , εk ∈ {+1, −1} diagonalizes
completely:
k
t Y
Xj (g −ε0 εj )
∀ g ∈ Γ \ {1}.
Xnew (g) =
q + t j=1
Consequently, on every finite rooted tree with arbitrary boundary conditions (free, vertexterminated, or pinned), |Xv (g)| ≤ θnv holds sharply, where nv is the number of internal
vertices in the subtree rooted at v. On T∆ (∆ ≥ 2), this yields a unique infinite-volume
Gibbs measure µ∞ for every finite t ∈ [0, ∞) (with zero Jacobian at the Plancherel fixed point
X ∗ (g) = δg,1 , i.e. m∗ (a) ∝ da , for ∆ ≥ 3), exact temperature-independent Plancherel edge
marginals µ∞ (λe = a) = d2a /q, exact mutual independence on every finite edge set whose
spanning subtree has no internal vertex of degree ∆ without an external edge (in particular,
for ∆ ≥ 3, all distinct pairs of edges and all paths), and explicit all-boundary total-variation
′
decay TV(µηe0 , µηe0 ) ≤ min{2, 4EL + 2EL2 } with EL := (q − 1)θNL on complete ∆-regular balls
of height L (double-exponential in L for ∆ ≥ 3 at each fixed finite t). For Γ = S3 on every
finite simple graph with ∆(G) ≤ 3, we also prove the exact 2D-irrep edge projection marginal
π(S) and exact Z2 conditional fiber decomposition, connecting our character coordinates to
explicit Möbius coordinates on T3 .

1

Introduction and Main Results

Let Γ be any nontrivial finite group of order q = |Γ| ≥ 2 (Abelian or non-Abelian), with identity
b write χa : Γ → C for its character and
b For each a ∈ Γ,
1 and irreducible representations Γ.
P
2
da := χa (1) ≥ 1 for its dimension, so a∈bΓ da = q. Let G = (V, E) be a finite simple oriented
graph. For any vertex v ∈ V (G) with incident edges δ(v) and incidence signs ε(v, e) ∈ {+1, −1}
N
ε(v,e)
(+1 if e enters v, −1 if e leaves v), the multiplicity of the trivial representation in e∈δ(v) Vλe
(with Va+1 = Va and Va−1 = Va∗ ) is
Nv (λδ(v) ) =


1X Y
χλe g ε(v,e)
q g∈Γ e∈δ(v)

1


(with the convention Nv (∅) = 1 for an isolated vertex). For Kitaev’s finite-group quantum
P
double vertex Hamiltonian HG = −J v∈V (G) Av (J > 0) at finite inverse temperature β ∈ [0, ∞)
(t := eβJ − 1 ∈ [0, ∞), R := 1 + t = eβJ ), Peter–Weyl decomposition of the edge spaces
L
C[Γ] ∼
= a∈bΓ Va ⊗ Va∗ shows [1] that the exact classical irrep-label Gibbs measure µlab (λ) =
b E is
Z −1 TrHλ (e−βHG ) on Γ
µlab (λ) =

1 Y
Wv (λδ(v) ),
Z v∈V (G)

Wv (λδ(v) ) :=

 Y


dλe + t Nv (λδ(v) ).

(1)

e∈δ(v)

b E for every finite
Because v∈V e∈δ(v) dλe = e∈E d2λe , the measure (1) is strictly positive on Γ
t ∈ [0, ∞). Note that t = 0 corresponds to infinite physical temperature (β = 0), where (1) is the
Q

Q

Q

d2

product Plancherel measure e∈E λq e .
In [1], Hayakawa, Southwell, Leditto, Chen, and Hsieh proved volume-uniform full-GNS spectral
gaps for the Davies quantum Gibbs sampler of HG on cubic graphs of girth at least six up to
t < 2/3 for general finite groups and up to t ≤ 2 for S3 (using a computer-assisted certificate). Our
first main theorem solves the tree cavity recursion exactly for every finite group Γ, every degree
∆ ≥ 2, and every finite t ∈ [0, ∞).
Q

Theorem 1.1 (Exact character diagonalization and uniqueness for all finite groups). Let Γ be
t
any nontrivial finite group of order q = |Γ| ≥ 2, let t ∈ [0, ∞), and set θ := q+t
∈ [0, 1). For any
b → R≥0 , define its character transform and normalized
nonzero nonnegative cavity message m : Γ
character coordinates by

Hm (g) :=

X

m(a) χa (g),

Xm (g) :=

a∈b
Γ

Then Hm (1) =

P
a∈b
Γ

Hm (g)
Hm (1)

(g ∈ Γ).

(2)

m(a)da > 0, Xm (1) = 1, and |Xm (g)| ≤ 1 for all g ∈ Γ.

(i) Exact Diagonalization: Let v be a vertex of a rooted oriented tree with parent edge e0
(ε(v, e0 ) = ε0 ∈ {+1, −1}) and k ≥ 1 child edges e1 , . . . , ek (ε(v, ej ) = εj ∈ {+1, −1})
carrying nonzero nonnegative messages m1 , . . . , mk . Then the upward message mnew (a) :=
P
Q
Wv (a, b1 , . . . , bk ) kj=1 mj (bj ) satisfies
b ,...,b ∈b
Γ
1

k

Hmnew (1) = (q + t)

k
Y

Hmj (1),

Xmnew (g) = θ

j=1

k
Y

Xmj g −ε0 εj


∀ g ∈ Γ \ {1}.

(3)

j=1

(ii) Sharp Contraction on Arbitrary Rooted Trees: On any finite rooted oriented tree T
whose leaves carry arbitrary nonzero nonnegative boundary messages (free, vertex-terminated,
b let nv denote the number of internal (non-leaf) vertices in the
or pinned to any irrep in Γ),
subtree rooted at v. Then every cavity message satisfies
|Xv (g)| ≤ θ

nv

q nv
≤ exp −
q+t


∀ g ∈ Γ \ {1},

(4)

with exact equality |Xv (g)| = θnv whenever every leaf is pinned to the trivial representation.
In particular, for a complete (∆ − 1)-ary branch of height L ≥ 0 (∆ ≥ 2), one has NL =
PL−1
(∆−1)L −1
j
for ∆ ≥ 3 and NL = L for ∆ = 2).
j=0 (∆ − 1) (so NL =
∆−2
(iii) Infinite-Tree Uniqueness, Exact Marginals, and All-Boundary TV Decay: For
every ∆ ≥ 2 and every finite t ∈ [0, ∞), the model (1) on the infinite ∆-regular tree T∆
(with any orientation) admits a unique infinite-volume Gibbs measure µ∞ , corresponding to
the Plancherel fixed point X ∗ (g) = δg,1 (equivalently m∗ (a) ∝ da ), whose Jacobian vanishes
identically for every ∆ ≥ 3. Under µ∞ :
2


2

(a) Every edge has the temperature-independent Plancherel marginal µ∞ (λe = a) = dqa .
(b) For every finite edge subset A ⊂ E(T∆ ) such that every vertex of the minimal subtree
T (A) spanning A has at least one incident edge in E(T∆ ) \ E(T (A)), the labels (λe )e∈A
d2

are mutually independent: µ∞ (λA = aA ) = e∈A aqe . In particular, for ∆ ≥ 3, every
pair of distinct edges and every finite path is mutually independent (whereas the ∆-star of
all ∆ edges at a single vertex is non-product for every t > 0).
Q

(c) For any edge e0 ∈ E(T∆ ) joining two complete (∆ − 1)-ary subtrees of height L ≥ 0 (each
containing NL internal vertices), set EL := (q − 1)θNL . For any two arbitrary boundary
specifications η, η ′ on the leaves at distance L from the endpoints of e0 (assumed mutually
compatible on the two sides when L = 0, which holds automatically for all L ≥ 1),
TV µe0 (· | η), µe0 (· | η ′ ) ≤ min 2, 4EL + 2EL2


(5)

(in fact ≤ min{1, 4EL +2EL2 }). Note that (5) establishes weak spatial mixing (all-boundaryto-root decay), double-exponential in L for ∆ ≥ 3 and exponential for ∆ = 2, uniformly
over all orientations and uniformly over t on every compact interval [0, t∗ ] ⊂ [0, ∞).
Our second main theorem records the exact finite-graph projection and Z2 fiber decomposition
for Γ = S3 (q = 6) on all finite simple graphs of maximum degree at most three (with no girth or
cubicity assumption), together with the explicit degree law on T3 and the exact dictionary linking
the S3 Möbius coordinates to (2).
Theorem 1.2 (Exact S3 projection, Z2 fiber, and T3 degree law). Let Γ = S3 , with irreps
c3 = {0, 1, 2} of dimensions (1, 1, 2) (all self-dual), t ∈ [0, ∞), R := 1 + t, and θ2 := t .
S
2+t
(i) Exact 2D-Edge Projection and Z2 Fiber: On any finite simple graph G = (V, E) with
∆(G) ≤ 3, write S(λ) := {e ∈ E : λe = 2}, dS (v) := |δ(v) ∩ S|, V0 (S) := {v ∈ V : dS (v) = 0},
and let Cclosed (S) be the set of connected components of G containing no edge of S (including
isolated vertices). Then for every S ⊆ E,
π(S) := µlab (S(λ) = S) =


Y
Y
1 
|V (K)| 
1 + θ2
2−|S|
αdS (v) ,
Zπ K∈C
(S)
v∈V (G)

(6)

closed

where α := 1+R
2 , 2, 3 + R, 7 + R (indexed by dS (v) ∈ {0, 1, 2, 3}). Conditioned on S, writing
τe := 1λe =1 ∈ F2 for e ∈ E \ S, the conditional measure is the exact Z2 Abelian vertex model


µlab (τ | S) ∝

Y

1 + t 1P

v∈V0 (S)

τ ≡0
e∈δ(v) e


(mod 2) ,

(7)

under which every binary edge whose both endpoints satisfy dS ≥ 1 is an independent fair
bit (whereas binary edges with exactly one endpoint in V0 (S) remain coupled to the parity
constraint at that endpoint).
(ii) Exact T3 Vertex Degree Law and Möbius Dictionary: Under the unique Gibbs measure
µ∞ of S3 on T3 , the distribution of the number k = |{e ∈ δ(v) : λe ̸= 2}| ∈ {0, 1, 2, 3} of
incident 1D-irrep edges at any vertex is
µ∞ (k) =

 t→∞  2 2
2
1
8 + t, 12 + 3t, 6, 1 + t/2 k −−−→
, , 0,
.
9(6 + t)
9 3
9 k

(8)

e =
Moreover, writing any nonzero
nonnegative S3 message in homogeneous Möbius form m

(1+d)(1+e) (1−d)(1+e)
2
,
, 1 − e for (e, d) ∈ [−1, 1] , the two nonidentity character coordinates of
2
2
d(1+e)
2e
(2) are exactly Xm
e (transposition) = 3−e and Xm
e (3-cycle) = 3−e .

3


2

Proof of Theorem 1.1

Recall the two standard orthogonality relations for characters of a finite group Γ of order q = |Γ|:
1X
χa (g) χb (g) = δa,b
q g∈Γ
X

b
(a, b ∈ Γ),

χa (g) χa (h) = |CΓ (g)| 1h∼g

(9)

(g, h ∈ Γ),

(10)

a∈b
Γ

where h ∼ g denotes conjugacy in Γ, CΓ (g) is the centralizer of g, and |[g]| · |CΓ (g)| = q for the
P
conjugacy class [g]. In particular, setting h = 1 in (10) gives a∈bΓ da χa (g) = q δg,1 . Note also
b → R≥0 , we have Hm (1) =
that for any nonzero nonnegative message m : Γ

m(a)da > 0,
a∈b
Γ
b
and since |χa (g)| ≤ da for every a ∈ Γ and g ∈ Γ (as χa (g) is a sum of da roots of unity),
P
P

|Hm (g)| ≤ a m(a)|χa (g)| ≤ Hm (1), so |Xm (g)| ≤ 1. Moreover, Hm is a class function with
Hm (g −1 ) = Hm (g), and (9) recovers m uniquely by Fourier inversion:

X
Hm (1) 
1X
da +
Xm (g) χa (g) .
Hm (g) χa (g) =
q g∈Γ
q
g∈Γ\{1}

m(a) =

(11)

Proof of Theorem 1.1. Part (i). Expanding
Wv (a, b1 , . . . , bk ) = da

k
Y

dbj +

j=1

multiplying by

k
Y
t X
χbj (hεj ),
χa (hε0 )
q h∈Γ
j=1

j=1 mj (bj ), and summing over b1 , . . . , bk ∈ Γ yields

Qk

b

mnew (a) = da

k
Y

Hmj (1) +

j=1

k
Y
t X
χa (hε0 )
Hmj (hεj ).
q h∈Γ
j=1

b For the first term,
Now multiply by χa (g) and sum over a ∈ Γ.
term, using χa (hε0 ) = χa (h−ε0 ) and (10),
X

a da χa (g) = q δg,1 . For the second

P

χa (g) χa (hε0 ) = |CΓ (g)| 1h−ε0 ∼g = |CΓ (g)| 1h∼g−ε0 .

a∈b
Γ

Because every Hmj is a class function, for every h conjugate to g −ε0 we have Hmj (hεj ) =
Hmj (g −ε0 εj ). Since the conjugacy class [g −ε0 ] has cardinality q/|CΓ (g −ε0 )| = q/|CΓ (g)|, summing
over h cancels q −1 |CΓ (g)| identically and gives
Hmnew (g) = q δg,1

k
Y

Hmj (1) + t

j=1

At g = 1, 1−ε0 εj = 1, so Hmnew (1) = (q + t)
yields (3).

k
Y

Hmj g −ε0 εj .


j=1
j=1 Hmj (1) > 0.

Qk

For g ̸= 1, dividing by Hmnew (1)

Part (ii). We induct on nv . At a leaf (nv = 0), |Xv (g)| ≤ 1 = θ0 holds for every nonzero
nonnegative leaf message. At an internal vertex v with children u1 , . . . , uk (k ≥ 1), we have
P
nv = 1 + kj=1 nuj , and (3) gives
|Xv (g)| = θ

k
Y

|Xuj (g −ε0 εj )| ≤ θ

j=1

k
Y
nuj

θ

= θnv

j=1

q
for every g ∈ Γ \ {1} (since g −ε0 εj ̸= 1). Using θ = 1 − q+t
≤ e−q/(q+t) proves (4). If every leaf is
pinned to the trivial representation (mleaf (a) = δa,0 ), then Hleaf (g) ≡ 1, hence Xleaf (g) ≡ 1 and

4


equality |Xv (g)| = θnv holds at every vertex by the same induction. For a complete (∆ − 1)-ary
branch of height L, the internal vertices are precisely those at distances 0, 1, . . . , L − 1 from the
PL−1
root of the branch, totaling NL = j=0
(∆ − 1)j .
Part (iii). Let Λ ⊂ T∆ be any finite connected subtree, and let ∂Λ := {e ∈ E(T∆ ) \ E(Λ) :
e is incident to V (Λ)} denote its exterior cut edges. The finite-volume Gibbs specification µΛ (· | η)
on E(Λ) is completely determined by the vertex weights inside Λ and the incoming cavity messages
mu along each cut edge u ∈ ∂Λ. Embed Λ inside a larger finite subtree BL (Λ) ⊂ T∆ such that
every cut edge u ∈ ∂Λ is separated from the exterior boundary of BL (Λ) by a complete (∆ − 1)-ary
branch of height L. By part (ii), every incoming message mu (u ∈ ∂Λ) satisfies |Xmu (g)| ≤ θNL
for all g ̸= 1, regardless of the boundary condition outside BL (Λ). By Fourier inversion (11), the
qmu (a)
b u (a) := H
normalized message m
satisfies
m (1)
u

b u (a) − da =
m

X

Xmu (g) χa (g) ≤ da (q − 1)θNL = da EL

b
∀ a ∈ Γ.

(12)

g̸=1

b u (a) → da uniformly over all boundary
Since θ ∈ [0, 1) and NL → ∞ as L → ∞, we have m
conditions (for each fixed finite t, and uniformly on any compact interval [0, t∗ ]). In particular, for
b u (a) ≥ (1 − EL )da > 0 pointwise, so the normalized
all L large enough that EL < 1, we have m
finite-volume partition sum is bounded below by (1 − EL )|∂Λ| ZΛ∗ > 0, where ZΛ∗ is the partition
sum at the Plancherel boundary message m∗ (a) = da . Hence µΛ (· | η) is a continuous rational
function converging uniformly over all boundary conditions to the unique consistent family µ∞ |Λ
obtained by placing m∗ (a) = da on ∂Λ. (Here m∗ is a fixed point of the normalized message
update, and Xm∗ (g) = δg,1 is an exact fixed point of (3); for ∆ ≥ 3 we have k = ∆ − 1 ≥ 2, so
Q
every first partial derivative of θ kj=1 Xj vanishes identically at X ∗ = 0.) Thus µ∞ is the unique
infinite-volume Gibbs measure on T∆ for every finite t ∈ [0, ∞).
Subpart (a). Along any edge e ∈ E(T∆ ) under µ∞ , the two opposing incoming cavity messages
2
P
are both m∗ (a) = da , so µ∞ (λe = a) ∝ m∗ (a)2 = d2a , which normalizes to dqa since a d2a = q.
Subpart (b). Let A ⊂ E(T∆ ) be any finite edge set such that every vertex v ∈ V (T (A)) of
the minimal spanning subtree T (A) has rv := |δ(v) \ E(T (A))| ≥ 1 external edges in T∆ \ T (A).
Summing out all external subtrees at v places the fixed-point message m∗ (c) = dc on each
P
external edge. Letting Bv := δ(v) ∩ E(T (A)) and using c∈bΓ dc χc (g) = q δg,1 , we obtain at every
v ∈ V (T (A)):
X
c

Wv (λBv , c)

rv
Y
j=1

dcj =

Y


dλe q rv +

e∈Bv

 X
rv
t X Y
dc χc (g)
χλe (g ε(v,e) )
q g∈Γ e∈B
v

c∈b
Γ

|

= (q + t)q rv −1

Y

{z

= q rv δg,1

}

(13)

dλe .

e∈Bv

Multiplying (13) over all v ∈ V (T (A)) shows that the joint law of λE(T (A)) under µ∞ is proportional
d2

to e∈E(T (A)) d2λe , i.e. the exact product measure e∈E(T (A)) λq e . Marginalizing to A ⊆ E(T (A))
proves mutual independence of (λe )e∈A . For ∆ ≥ 3, every pair of distinct edges and every
finite path spans a path T (A) whose vertices all have degree at most 2 < ∆, so every vertex
has at least one external edge. On the other hand, for the ∆-star A = δ(v) at a single vertex,
Q
µ∞ (λδ(v) ) ∝ Wv (λδ(v) ) e∈δ(v) dλe , which depends nontrivially on Nv for every t > 0 (e.g. for any
b Nv (a, 0, . . . , 0) = 0 < 1 = Nv (0, . . . , 0)), hence is non-product.
non-trivial a ∈ Γ,
Subpart (c). Consider an edge e0 joining two complete (∆ − 1)-ary subtrees of height L with
arbitrary boundary conditions η (mutually compatible when L = 0; automatic for all L ≥ 1 because
2
b L (a)m
b R (a) and p∗ (a) := dqa . By (12), we can
Wv > 0 pointwise). Let p(a) := µe0 (λe0 = a | η) ∝ m
2 (since (1 ± E )2 = 1 ± 2E + E 2 and
b L (a)m
b R (a) = d2a (1 + ρa ) with |ρa | ≤ γL := 2EL + EL
write m
L
L
L
Q

Q

5


1 − 2EL − EL2 ≤ (1 − EL )2 ). We claim that TV(p, p∗ ) ≤ δ whenever p(a) ∝ p∗ (a)(1 + ρa ) with
b : p(a) ≥ p∗ (a)} and s := p∗ (U ) ∈ [0, 1]. Then
|ρa | ≤ δ ∈ [0, 1). Indeed, let U := {a ∈ Γ
TV(p, p∗ ) = p(U ) − s ≤

(1 + δ)s
2δs(1 − s)
−s=
≤ δ,
(1 + δ)s + (1 − δ)(1 − s)
1 + δ(2s − 1)

because 1 + δ(2s − 1) − 2s(1 − s) = (1 − s)2 + s2 + δ(2s − 1) ≥ |2s − 1| − δ|2s − 1| = (1 − δ)|2s − 1| ≥ 0
(using (1−s)2 +s2 −(1−2s) = 2s2 ≥ 0 and (1−s)2 +s2 −(2s−1) = 2(1−s)2 ≥ 0). Since TV(p, p∗ ) ≤ 1
always, we obtain TV(p, p∗ ) ≤ min{1, γL } for all EL ≥ 0 (if γL ≥ 1, the bound 1 is trivial). By
the triangle inequality, TV(µe0 (· | η), µe0 (· | η ′ )) ≤ 2 min{1, γL } = min{2, 4EL + 2EL2 }.

3

Proof of Theorem 1.2

c3 = {0, 1, 2} of dimensions (1, 1, 2) (all self-dual), with character values
For Γ = S3 , the irreps are S
(1, 1, 1), (1, −1, 1), (2, 0, −1) on the three conjugacy classes of sizes (1, 3, 2). Thus the invariant
multiplicities N (a1 , . . . , ak ) for k ≤ 3 are: N (∅) = 1; N (a) = δa,0 ; N (a, b) = δa,b ; and for k = 3,
N (a, b, c) = 1 on the multisets {(0, 0, 0), (0, 1, 1), (0, 2, 2), (1, 2, 2), (2, 2, 2)} and 0 otherwise.

Proof of Theorem 1.2. Part (i). Fix S ⊆ E and write τe := 1λe =1 ∈ F2 for e ∈ E \ S. For each
vertex v ∈ V (G) of degree k = |δ(v)| ∈ {0, 1, 2, 3} and dS (v) = j ∈ {0, . . . , k}:
• If j = 3 (k = 3): Wv (2, 2, 2) = 8 + t = 7 + R = α3 .
• If j = 2 (k ∈ {2, 3}): Wv (2, 2) = Wv (a, 2, 2) = 4 + t = 3 + R = α2 for both a ∈ {0, 1}.
• If j = 1 (k ∈ {1, 2, 3}): N = 0 whenever exactly one incident label is 2, so Wv = 2 · 1k−1 =
2 = α1 .
• If j = 0 (k ∈ {0, 1, 2, 3}): Wv = 1 + t 1σv (τ )=0 , where σv (τ ) := e∈δ(v) τe mod 2.
Since no vertex with dS (v) ≥ 1 depends on τ , (7) follows immediately. In particular, every binary
edge whose both endpoints satisfy dS ≥ 1 enters no factor of (7) and is an independent fair bit.
(Edges with exactly one endpoint in V0 (S) remain coupled to that endpoint’s parity constraint; for
R
example, on the path v0 − e1 − v1 − e2 − v2 with S = {e1 }, one has P(τe2 = 0 | S) = R+1
̸= 12 for
t > 0.)
To compute π(S), set V0′ (S) := {v ∈ V0 (S) : |δ(v)| ≥ 1} and notice that every isolated vertex v
t
satisfies Wv = 1 + t = R = 2+t
2 1 + 2+t = α0 (1 + θ2 ), matching its contribution to Cclosed (S) in
(6). Decompose the subgraph (V0′ (S), E0 (S)) (edges with both endpoints in V0′ (S)) into connected
components K1 , . . . , Kr , and let ∂Ki ⊆ E \ S be the edges with one endpoint in Ki and one
endpoint in V \ V0′ (S). Together with the f free binary edges having both endpoints outside V0′ (S),
P
these sets partition E \ S, so i (|E0 (Ki )| + |∂Ki |) + f = |E \ S|.
(a) If |∂Ki | ≥ 1, pick one boundary edge e∗ ∈ ∂Ki and a spanning tree Ti of Ki rooted at
the Ki -endpoint of e∗ . Fixing all edges in (E0 (Ki ) ∪ ∂Ki ) \ (E(Ti ) ∪ {e∗ }) arbitrarily and
eliminating leaves of Ti (then solving the root equation via e∗ ) uniquely realizes any prescribed
V (K )
σ Ki ∈ F2 i . Hence every σ Ki has fiber size 2|E0 (Ki )|+|∂Ki |−|V (Ki )| , giving component sum
|V (K )|
2|E0 (Ki )|+|∂Ki |−|V (Ki )| (2 + t)|V (Ki )| = 2|E0 (Ki )|+|∂Ki | α0 i . (This includes the singleton case
|V (Ki )| = 1, |E0 (Ki )| = 0, |∂Ki | ≥ 1.)
P

(b) If |∂Ki | = 0, then Ki ∈ Cclosed (S). Leaf elimination on a spanning tree of Ki shows that every
V (K )
even-weight vector σ Ki ∈ F2 i has fiber size 2|E0 (Ki )|−|V (Ki )|+1 . Using
X
V (Ki )

P σ∈F2
σv ≡0

Y

1 + t 1σv =0 =


v∈V (Ki )

(2 + t)|V (Ki )| + t|V (Ki )|
,
2

(mod 2)
|V (Ki )|

the factor of 2 cancels and yields 2|E0 (Ki )| α0

6

|V (Ki )|

(1 + θ2

).


Multiplying across all components Ki , isolated vertices, the f free edges (factor 2f ), and all vertices
Q
|V (K)|  Q
outside V0 (S) gives total unnormalized weight 2|E\S| K∈Cclosed (S) (1 + θ2
) v∈V αdS (v) . Since
|E\S|
|E|
−|S|
|E|
2
=2 2
, absorbing 2 into Zπ yields (6).
Part (ii). By Theorem 1.1(iii), the fixed-point message of S3 on T3 is m∗ = ( 12 , 12 , 1). Summing
W3 (a, b, c) m∗ (a)m∗ (b)m∗ (c) by the number k = 1a̸=2 + 1b̸=2 + 1c̸=2 ∈ {0, 1, 2, 3} of 1D labels gives:
k = 0: 8 + t; k = 1: 3 · 2 · 12 (4 + t) = 12 + 3t; k = 2: 3 · 4 · 2 · 14 = 6; k = 3: (4(1 + t) + 4) · 18 = 1 + 2t .
Their sum is 29 (6 + t), proving (8).

e = (1+d)(1+e)
For any homogeneous Möbius message m
, (1−d)(1+e)
, 1 − e with (e, d) ∈ [−1, 1]2 ,
2
2
e
e
e
e
e
direct evaluation gives Hm
+ m(1)
+ 2m(2)
= 3 − e > 0, Hm
− m(1)
=
e (1) = m(0)
e (trans.) = m(0)
e
e
e
d(1 + e), and Hm
(3-cyc.)
=
+
−
m(2)
=
2e.
Dividing
by
3
−
e
gives
the
exact
dictionary;
m(0)
m(1)
e
in particular, Theorem 1.1(i) recovers the decoupled S3 contraction on T3 immediately.

Table 1: Exact integer-certified minimum complete-tree height Lmin (and internal vertex count
L −1
NL = (∆−1)
) on T∆ such that the all-boundary-to-root total-variation bound (5) satisfies
∆−2
2
4EL + 2EL ≤ 10−6 (EL = (q − 1)θNL ), computed strictly in Q across six finite groups (including
non-Abelian S3 , D4 , A4 , S4 , A5 ).
Γ

q

∆

t = 10

t = 100

t = 1,000

Z2
Z2
S3
S3
D4
D4
A4
A4
S4
S4
A5
A5

2
2
6
6
8
8
12
12
24
24
60
60

3
4
3
4
3
4
3
4
3
4
3
4

L = 7 (127)
L = 5 (121)
L = 6 (63)
L = 4 (40)
L = 5 (31)
L = 4 (40)
L = 5 (31)
L = 4 (40)
L = 4 (15)
L = 4 (40)
L = 4 (15)
L = 3 (13)

L = 10 (1,023)
L = 7 (1,093)
L = 9 (511)
L = 6 (364)
L = 8 (255)
L = 6 (364)
L = 8 (255)
L = 6 (364)
L = 7 (127)
L = 5 (121)
L = 6 (63)
L = 5 (121)

L = 13 (8,191)
L = 9 (9,841)
L = 12 (4,095)
L = 8 (3,280)
L = 12 (4,095)
L = 8 (3,280)
L = 11 (2,047)
L = 8 (3,280)
L = 10 (1,023)
L = 7 (1,093)
L = 9 (511)
L = 6 (364)

Remark 3.1 (Auxiliary internal consistency checks). Every proof step above is self-contained
(citing [1] for the quantum double vertex label model (1) and its high-temperature gap thresholds)
and does not rely on computation. As internal consistency checks, the accompanying repository
provides: (1) a zero-float exact-Q script (AST=(0,0,0)) confirming character orthogonality, exact
diagonalization (3), the factorization (13) for Z2 , S3 , D4 , Q8 , S4 , the S3 Möbius dictionary and
isolated-vertex identity, the TV lemma inequality, and all 36 entries of Table 1; (2) a pytest -W
error suite testing complex non-self-dual irreps (Z3 , A4 ) with mixed edge orientations, unequaldepth sharpness of (4), exact path/pair independence (and non-independence of K1,3 and the
H-graph), and the explicit S3 boundary-edge correlations on P3 and P5 ; and (3) a pure-Init
Lean 4.36.0 file checking the TV perturbation inequality, isolated-vertex identity, Möbius character
dictionary, complete-tree internal vertex count, S3 and D4 /Q8 pairwise factorizations, S3 degree
sum, and denominator excess positivity (verified with leanchecker –fresh).

4

Open Problems

Theorem 1.1 settles the tree cavity theory and infinite-tree Gibbs uniqueness of the finite-group
quantum double vertex label model at all finite temperatures t ∈ [0, ∞) for every finite group Γ
and every degree ∆ ≥ 2. Note that uniqueness and weak spatial mixing on T∆ alone do not imply
a volume-uniform spectral gap on finite graphs (nor do they address the zero-temperature limit
t = ∞ or the full model with plaquette operators Bp ). Three open directions remain: (1) proving
a volume-uniform polynomial-in-R−1 spectral gap for non-Abelian finite groups Γ on large-girth
7


(3)

regular graphs (or on G≥6 ), leveraging the exact diagonalization (3) and the S3 projection (6); (2)
turning the product recursion (3) into explicit fixed-t strong spatial mixing bounds on T∆ with
t
arbitrary common interior pins (uniform-in-t mixing is ruled out since θ = q+t
→ 1 as t → ∞);
and (3) determining whether analogous character-transform diagonalizations exist for the full 2D
quantum double model including plaquette operators Av + Bp .

References
[1] R. Hayakawa, A. Southwell, C. M. G. Leditto, K.-C. Chen, and M.-H. Hsieh, Double Localization
for Quantum Gibbs Sampler Gaps: From an Abstract Framework to Finite-Group Models,
arXiv:2609.39802 (2026).

8

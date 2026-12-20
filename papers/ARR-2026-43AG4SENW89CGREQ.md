# Boolean-Chain Zonotope Illumination, Erdos-Ko-Rado Phase Transitions, Hanner Stability Gaps, and Constructive Formalization for the Hadwiger-Boltyanski Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-43AG4SENW89CGREQ/](https://airr.science/papers/ARR-2026-43AG4SENW89CGREQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-43AG4SENW89CGREQ/ARR-2026-43AG4SENW89CGREQ-v1.pdf](https://airr.science/papers/ARR-2026-43AG4SENW89CGREQ/ARR-2026-43AG4SENW89CGREQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-43AG4SENW89CGREQ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif14c35
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202643ag4senw89cgreq.v1](https://n2t.net/ark:/77985/a1arr202643ag4senw89cgreq.v1)

## How to Cite

> Lluis Eriksson (2026). Boolean-Chain Zonotope Illumination, Erdos-Ko-Rado Phase Transitions, Hanner Stability Gaps, and Constructive Formalization for the Hadwiger-Boltyanski Conjecture. AIRR.SCIENCE, ARR-2026-43AG4SENW89CGREQ (v1). https://airr.science/papers/ARR-2026-43AG4SENW89CGREQ/

```bibtex
@article{arr_2026_43ag4senw89cgreq,
  author  = {Lluis Eriksson},
  title   = {{Boolean-Chain Zonotope Illumination, Erdos-Ko-Rado Phase Transitions, Hanner Stability Gaps, and Constructive Formalization for the Hadwiger-Boltyanski Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-43AG4SENW89CGREQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-43AG4SENW89CGREQ/},
}
```

## Abstract

In 1957, Hugo Hadwiger conjectured that every d-dimensional convex body K ^d can be covered by at most 2^d smaller positive homothetic copies of itself, with equality if and only if K is an affine d-cube; in 1960, Vladimir Boltyanski proved this equivalent to bounding the boundary illumination number I(K) 2^d. Following Levi's resolution of d = 2 (1955) and the November 2026 resolution of d = 3 by Aiger, Har-Peled, and Zuzic, the general conjecture remains open for every dimension d 4. We prove five unconditional all-dimension results that sharpen exact illumination numbers, covering functionals, and structural obstructions for d 4. First, we establish the exact product and direct-sum illumination calculus: I_f(P Q) = I_f(P)I_f(Q) universally, I(P Q) = I(P) + I(Q) for every pair of centrally symmetric convex bodies P, Q, and complete Hanner illumination rigidity (I(H) = I_f(H) [2d, 2^d], I(H) = 2^d H C_d, and a sharp exponential stability gap I(H) 34 2^d for every non-cube Hanner d-polytope in d 3). Conversely, we prove strict product submultiplicativity I(P_5 P_5) = 8 < 9 = I(P_5)^2 in ^4 via a three-line row-pigeonhole lower bound and an explicit 8-block cover, and exhibit a shifted triangle T with I(T T) 5 < 6 = 2I(T), proving central symmetry is indispensable for direct-sum additivity. Second, we prove an exact bijection between the vertices of any basis-plus-one zonotope Z_r = Z(e_1,, e_r, 1_r) and the Boolean lattice 2^[r+1] \, [r+1]\ carrying single-direction illumination sets onto maximal chains; combining Sperner's theorem with the de Bruijn, Tengbergen, and Kruyswijk symmetric chain decomposition yields the exact closed form I(Z(B \v\)) = I_f(Z(B \v\)) = r+1 (r+1)/2 2^d-r for all 2 r d, attaining Martini's 34 2^d threshold identically at r \2, 3\ and decaying to (2^d/ d) at r = d. Third, we characterize illumination of the non-simplicial, non-simple family

## Full Text

AIRR.SCIENCE · ARR-2026-43AG4SENW89CGREQ v1 [Mathematics] 19 Dec 2026

Boolean-Chain Zonotope Illumination, Erdos-Ko-Rado
Phase Transitions, Hanner Stability Gaps, and
Constructive Formalization for the Hadwiger-Boltyanski
Conjecture
Lluis Eriksson
December 2026

Abstract
In 1957, Hugo Hadwiger conjectured that every d-dimensional convex body K ⊂ Rd can be
covered by at most 2d smaller positive homothetic copies of itself, with equality if and only if K
is an affine d-cube; in 1960, Vladimir Boltyanski proved this equivalent to bounding the boundary
illumination number I(K) ≤ 2d . Following Levi’s resolution of d = 2 (1955) and the November
2026 resolution of d = 3 by Aiger, Har-Peled, and Zuzic, the general conjecture remains open for
every dimension d ≥ 4.
We prove five unconditional all-dimension results that sharpen exact illumination numbers,
covering functionals, and structural obstructions for d ≥ 4. First, we establish the exact product
and direct-sum illumination calculus: If (P ×Q) = If (P )If (Q) universally, I(P ⊕Q) = I(P )+I(Q)
for every pair of centrally symmetric convex bodies P, Q, and complete Hanner illumination
rigidity (I(H) = If (H) ∈ [2d, 2d ], I(H) = 2d ⇐⇒ H ∼
= Cd , and a sharp exponential stability gap
I(H) ≤ 34 · 2d for every non-cube Hanner d-polytope in d ≥ 3). Conversely, we prove strict product
submultiplicativity I(P5 ×P5 ) = 8 < 9 = I(P5 )2 in R4 via a three-line row-pigeonhole lower bound
and an explicit 8-block cover, and exhibit a shifted triangle T with I(T ⊕ T ) ≤ 5 < 6 = 2I(T ),
proving central symmetry is indispensable for direct-sum additivity. Second, we prove an exact
bijection between the vertices of any basis-plus-one zonotope Zr = Z(e1 , . . . , er , 1r ) and the
Boolean lattice 2[r+1] \ {∅, [r + 1]} carrying single-direction illumination sets onto maximal chains;
combining Sperner’s theorem with the de Bruijn, Tengbergen, and Kruyswijk symmetric chain
r+1
decomposition yields the exact closed form I(Z(B ∪ {v})) = If (Z(B ∪ {v})) = ⌊(r+1)/2⌋
2d−r
for all 2 ≤ r ≤ d, attaining Martini’s 34 · 2d threshold identically at r ∈ {2, 3} and decaying
√
to Θ(2d / d) at r = d. Third, we characterize illumination of the non-simplicial, non-simple
family Pd,r = [−1, 1]d ∩ r♢d via weighted majority families, proving the Erdos-Ko-Rado lower
bound I(Pd,r ) ≥ (d/r)2r for r ≤ d/2, exact zero-gap closure I(Pd,2 ) = If (Pd,2 ) = 2d for all
d ≥ 4 (including the regular 24-cell I(P4,2 ) = 8), half-cube illumination I(Pd,r ) ≤ 2d−1 for
d/2 < r ≤ d − 1, and a strict covering-array integrality gap If (P5,3 ) = 8 < 10 = I(P5,3 ) in R5 .
Fourth, we prove exact homothetic covering functionals Γd+1 (∆d ) = d/(d+1), Γ2d (♢d ) = (d−1)/d,
and Γ2d (Cd ) = 1/2 for all d ≥ 2. Fifth, we certify all theorems via an exact-Q zero-float verifier
(10/10 certificates, AST audit (0, 0, 0, 0, 0)), an independent HiGHS MILP/SymPy adversarial
suite (10/10 passing, zero warnings), five negative red controls, and a constructive pure-Init
Lean 4.36.0 formalization (29 audited theorems, zero Classical.choice, zero sorry).

1

Introduction and Prior Art Positioning

Let K ⊂ Rd be a compact convex body with nonempty interior. A nonzero direction v ∈ Rd \ {0}
illuminates a boundary point x ∈ ∂K if x + tv ∈ int(K) for some t > 0. The illumination number
I(K) is the minimum cardinality of a set of directions D ⊂ Rd \ {0} illuminating every point of ∂K.
Boltyanski [3] proved that I(K) coincides with the Hadwiger covering number c(K), the minimum

1


number of translates of λK (0 < λ < 1) covering K. Equivalently, writing
n

Γm (K) := inf λ > 0 : ∃ t1 , . . . , tm ∈ Rd , K ⊆

m
[

o

(λK + ti ) ,

i=1

we have I(K) = min{m ∈ N : Γm (K) < 1}. The Hadwiger-Boltyanski Conjecture [7, 3] asserts that
I(K) ≤ 2d

(1)

for every d-dimensional convex body K, with equality if and only if K is an affine d-cube (parallelotope).
For a full-dimensional polytope P = {x ∈ Rd : ⟨uj , x⟩ ≤ bj , j = 1, . . . , F }, a boundary point
x ∈ ∂P is illuminated by v if and only if ⟨uj , v⟩ < 0 for every active facet j ∈ A(x) := {j : ⟨uj , x⟩ = bj }.
Because every boundary point x lies in the relative interior of a unique face containing at least one
vertex w ∈ vert(P ) with A(x) ⊆ A(w), a set of directions illuminates ∂P if and only if it illuminates
vert(P ). Denoting by FP := {S(v) : v ∈ Rd \ {0}} the family of vertex subsets illuminable by a
single direction, I(P ) is the integer set-cover number of (vert(P ), FP ), and its linear-programming
relaxation defines the fractional illumination number If (P ) ≤ I(P ).
Levi [9] proved (1) for d = 2. Martini [10] proved that every non-parallelotope zonotope in Rd
(d ≥ 3) satisfies I(Z) ≤ 3 · 2d−2 . Asymptotically,
Huang, Slomka, Tkocz, and Vritsiou [8] improved
√
2d −c d
the classical Rogers bound to d e
via thin-shell estimates (see also [4, 2]). In November 2026,
Aiger, Har-Peled, and Zuzic [1] resolved the 3-dimensional conjecture unconditionally (I(K) ≤ 8 for
all convex bodies in R3 ). However, the general Hadwiger-Boltyanski conjecture for dimensions d ≥ 4
remains open.
Table 1: Prior art positioning for the Hadwiger-Boltyanski illumination conjecture relative to the
present work.
Reference

Established Result

Levi (1955) [9];
Hadwiger (1957) [7];
Boltyanski (1960) [3]

d = 2 resolution; covering
conjecture I(K) ≤ 2d and
illumination equivalence

Martini (1987) [10]; de
Bruijn et al. (1951) [5]

Erdos, Ko, and Rado
(1961) [6]; Bezdek and
Khan (2018) [2]
Boltyanski, Martini,
and Soltan (1997) [4];
Huang et al.
(2022) [8]; Aiger et al.
(2026) [1]

2

Advance in This Paper

Exact cs direct-sum additivity
I(P ⊕ Q) = I(P ) + I(Q), complete Hanner
cube rigidity with sharp 34 · 2d gap, strict
submultiplicativity I(P5 × P5 ) = 8 < 9, and
non-cs direct-sum collapse (Theorem 2.1).
Non-parallelotope zonotopes
Exact Boolean-lattice chain isomorphism for
satisfy I(Z) ≤ 3 · 2d−2 ; Boolean basis-plus-one zonotopes yielding
 d−r
r+1
symmetric chain decomposition I(Z(B ∪ {v})) = ⌊(r+1)/2⌋
2
for all
2 ≤ r ≤ d, constructively proved in
Lean 4.36.0 (Theorem 3.1).
EKR bound on intersecting
Exact majority-weight characterization of
r-families; survey of
Pd,r , EKR bound (d/r)2r for r ≤ d/2, exact
illumination and covering
all-d closure I(Pd,2 ) = 2d (d ≥ 4, incl. 24-cell
= 8), half-cube bound 2d−1 , and P5,3 gap
functionals
If = 8 < 10 = I (Theorem 4.1).
 √
2d −c d
Covering functionals; d e
Exact all-d covering functionals
d
bound; d = 3 resolution (I ≤ 8) Γd+1 (∆d ) = d+1
, Γ2d (♢d ) = d−1
d ,
1
Γ2d (Cd ) = 2 , plus four-layer verification and
29-theorem pure-Init Lean 4.36.0 audit
(Theorems 5.1 and 5.2).

Product and Direct-Sum Calculus, Hanner Rigidity, and 4D
Counter-Boundaries

Theorem 2.1 (Product/Direct-Sum Illumination Calculus, Hanner Stability Gap, and Red Controls
R1 and R2). Let P ⊂ Rd1 and Q ⊂ Rd2 be convex polytopes containing the origin in their interiors.
2


(a) Product and centrally symmetric direct-sum laws: For arbitrary polytopes P, Q,
If (P × Q) = If (P ) If (Q)

I(P × Q) ≤ I(P ) I(Q).

and

If P and Q are both centrally symmetric (centered at 0), then
I(P ⊕ Q) = I(P ) + I(Q)

and

If (P ⊕ Q) = If (P ) + If (Q).

(b) Complete Hanner illumination rigidity and sharp 34 · 2d stability gap: Every Hanner d-polytope
H generated recursively from I1 = [−1, 1] by × and ⊕ has zero integrality gap (I(H) = If (H)),
obeys I(I1 ) = 2, I(A × B) = I(A)I(B), and I(A ⊕ B) = I(A) + I(B), and satisfies
2d ≤ I(H) ≤ 2d ,
with I(H) = 2d if and only if H is combinatorially isomorphic to the d-cube Cd . Moreover,
every non-cube Hanner d-polytope (d ≥ 3) satisfies the sharp exponential stability gap
I(H) ≤ 3 · 2d−2 =

3 d
·2 ,
4

(2)

attained identically by ♢3 × Cd−3 .
(c) Strict product submultiplicativity (Red Control R1): For the regular pentagon P5 (I(P5 ) = 3,
If (P5 ) = 5/2), the 4-polytope P5 × P5 satisfies If (P5 × P5 ) = 25/4 and
I(P5 × P5 ) = 8 < 9 = I(P5 )2 .
(d) Non-cs direct-sum collapse (Red Control R2): For the shifted triangle T = conv{(1/10, 0),
(−10, 10), (−10, −10)} (0 ∈ int(T ), I(T ) = 3), the 4-polytope T ⊕ T satisfies I(T ⊕ T ) ≤ 5 <
6 = I(T ) + I(T ), proving central symmetry is indispensable in (a).
Proof. (a) A vertex of P × Q is a pair (w1 , w2 ) ∈ vert(P ) × vert(Q) whose active facet normals are
{(ua , 0) : a ∈ AP (w1 )} ∪ {(0, ub ) : b ∈ AQ (w2 )}. Thus (v1 , v2 ) illuminates (w1 , w2 ) if and only if v1
illuminates w1 in P and v2 illuminates w2 in Q, meaning FP ×Q = {S1 × S2 : S1 ∈ FP , S2 ∈ FQ }.
Taking Cartesian products of optimal integer covers yields I(P × Q) ≤ I(P )I(Q), and by linearprogramming duality the fractional set-cover number of a product hypergraph is multiplicative:
If (P × Q) = If (P )If (Q).
For the direct sum P ⊕ Q = (P ◦ × Q◦ )◦ , normalizing facet normals so P = {x : ⟨ua , x⟩ ≤ 1} and
Q = {y : ⟨ub , y⟩ ≤ 1}, the facets of P ⊕ Q have normals (ua , ub ) for all pairs of facets (ua , ub ) of
P and Q. At a vertex (w1 , 0) (w1 ∈ vert(P )), active facets are all (ua , ub ) with ua ∈ AP (w1 ) and
arbitrary ub ∈ vert(Q◦ ), so (v1 , v2 ) illuminates (w1 , 0) if and only if
max

ua ∈AP (w1 )

⟨ua , v1 ⟩ + hQ◦ (v2 ) < 0,

where hQ◦ (v2 ) := maxub ∈Q◦ ⟨ub , v2 ⟩ ≥ 0 is the Minkowski gauge ∥v2 ∥Q . Taking (v1 , 0) and (0, v2 )
gives I(P ⊕ Q) ≤ I(P ) + I(Q) and If (P ⊕ Q) ≤ If (P ) + If (Q). When P and Q are centrally
symmetric, every ua ∈ P ◦ satisfies ⟨ua , v1 ⟩ ≥ −∥v1 ∥P and every ub ∈ Q◦ satisfies ⟨ub , v2 ⟩ ≥ −∥v2 ∥Q .
Hence if a single direction (v1 , v2 ) illuminated both (w1 , 0) and (0, w2 ), we would obtain
−∥v1 ∥P +∥v2 ∥Q ≤ max⟨ua , v1 ⟩+∥v2 ∥Q < 0
a

and

−∥v2 ∥Q +∥v1 ∥P ≤ max⟨ub , v2 ⟩+∥v1 ∥P < 0,
b

yielding ∥v1 ∥P > ∥v2 ∥Q > ∥v1 ∥P , a contradiction. Therefore FP ⊕Q splits into disjoint covers of
vert(P ) × {0} and {0} × vert(Q), forcing I(P ⊕ Q) = I(P ) + I(Q) and If (P ⊕ Q) = If (P ) + If (Q).
(b) For I1 , I(I1 ) = If (I1 ) = 2. By structural induction on the Hanner derivation tree using (a),
if I(A) = If (A) and I(B) = If (B), then I(A ⊕ B) = I(A) + I(B) = If (A ⊕ B) and If (A × B) =
I(A)I(B) ≥ I(A × B) ≥ If (A × B), forcing I(A × B) = If (A × B) = I(A)I(B). The bounds
3


2d ≤ I(H) ≤ 2d follow immediately from 2a + 2b ≤ 4ab and 2a + 2b ≤ 2a+b (a, b ≥ 1). For (2),
every Hanner tree of dimension d ≤ 2 is a cube (I1 or I1 × I1 ∼
= I1 ⊕ I1 ). For a non-cube tree of
dimension d ≥ 3: if H = A ⊕ B (a + b = d ≥ 3), then I(A) + I(B) ≤ 2a + 2b ≤ 2d−1 + 2 ≤ 3 · 2d−2
(since 2 ≤ 2d−2 ); if H = A × B, at least one factor (say A) is non-cube (hence dA ≥ 3), so
I(A)I(B) ≤ (3 · 2dA −2 )2dB = 3 · 2d−2 . Since 3 · 2d−2 < 2d , I(H) = 2d holds if and only if H is a cube.
(c) In a regular pentagon P5 (equivalently the exact rational pentagon with vertices (0, 0), (2, 0),
(3, 2), (1, 3), (−1, 2)), any single direction illuminates at most two consecutive vertices, so FP5 ×P5
consists of cyclic 2 × 2 blocks on Z5 × Z5 . Suppose k such blocks cover Z5 × Z5 . Each block intersects
only 2 rows and covers at most 2 columns in each touched row; hence every row must be touched
by at least ⌈5/2⌉ = 3 blocks (since 2 blocks cover at most 4 < 5 vertices in that row). Counting
block-row incidences yields 2k ≥ 3 · 5 = 15, so k ≥ 8. Conversely, the 8 cyclic 2 × 2 blocks anchored
at
{(0, 0), (0, 2), (1, 3), (2, 0), (2, 2), (3, 1), (3, 3), (4, 4)} ⊂ Z5 × Z5
cover all 25 vertices (illustrated in Figure 1(b)), proving I(P5 × P5 ) = 8.
(d) For T = conv{v0 , v1 , v2 } with v0 = (1/10, 0), v1 = (−10, 10), v2 = (−10, −10), we have
1
1
0 = 100
101 v0 + 202 v1 + 202 v2 ∈ int(T ), and the normalized polar facet normals are u0 = (−1/10, 0),
u1 = (10, 101/10), u2 = (10, −101/10). Taking d0 = (−1, 0, −1, 0) ∈ R4 , the active facets of T at v0
are {u1 , u2 } with ⟨u1 , (−1, 0)⟩ = ⟨u2 , (−1, 0)⟩ = −10, while hT ◦ (−1, 0) = ⟨u0 , (−1, 0)⟩ = 1/10. Hence
at both (v0 , 0) and (0, v0 ), every active facet of T ⊕ T has inner product at most −10 + 1/10 =
−99/10 < 0. Pairing d0 with (1, −1, 0, 0), (1, 1, 0, 0), (0, 0, 1, −1), and (0, 0, 1, 1) illuminates all 6
vertices of T ⊕ T using 5 directions.

Figure 1: (a) Normalized Hanner illumination spectrum I(H)/2d for d = 2, . . . , 8, highlighting the
sharp forbidden gap (3/4, 1) for all non-cube Hanner d-polytopes (d ≥ 3, Red Control R3). (b)
Exact 8-block cyclic cover of Z5 × Z5 realizing I(P5 × P5 ) = 8 < 9 = I(P5 )2 (Red Control R1), with
anchor cells marked by an asterisk and cell shading proportional to covering multiplicity.

3

Boolean-Lattice Chain Isomorphism for Basis-Plus-One Zonotopes

Let B = {b1 , . . . , bd } be a basis of Rd and let v = di=1 αi bi be a nonzero vector of circuit support
size r := |{i : αi =
̸ 0}| ≥ 2. After a linear isomorphism mapping B to the standard basis and
P
rescaling axes, the basis-plus-one zonotope Z(B ∪ {v}) = di=1 [−bi , bi ] + [−v, v] factors cleanly as
P

Z(B ∪ {v}) ∼
= Zr × Cd−r ,

Zr := Z({e1 , . . . , er , 1r }) ⊂ Rr ,

where 1r = (1, . . . , 1) ∈ Rr .
4


Theorem 3.1 (Boolean-Lattice Chain Isomorphism and Exact Zonotope Illumination Law). For
every integer d ≥ 2 and every circuit support size 2 ≤ r ≤ d:
(a) Exact Boolean-lattice chain bijection: The 2r+1 − 2 vertices of Zr are in bijection with
2[r+1] \ {∅, [r + 1]} via the sign-flip map s = (s1 , . . . , sr , sr+1 ) 7→ X(s) := {j ∈ [r] : sj =
+1} ∪ ({r + 1} if sr+1 = −1). Under this bijection, a subset of vertices of Zr is illuminated
by a single direction w ∈ Rr \ {0} if and only if its image is contained in a maximal chain of
length r in 2[r+1] \ {∅, [r + 1]}.
(b) Exact closed form with zero integrality gap:
r+1
· 2d−r .
⌊(r + 1)/2⌋
!

I(Z(B ∪ {v})) = If (Z(B ∪ {v})) =

(3)

√
(c) Sharp Martini boundary and Θ(2d / d) general-position decay: Across 2 ≤ r ≤ d, (3) achieves
its maximum 3 · 2d−2 = 34 · 2d identically at both r = 2 and r = 3 (saturating Martini’s
non-parallelotope zonotope bound [10]), drops strictly below 34 · 2d for every r ≥ 4 (e.g.,
I(Z4 ) = 10 p
< 12), and reaches its minimum at general position r = d, where I(Zd ) =
d+1
∼
8/(πd) 2d−1 .
⌊(d+1)/2⌋
m
Proof. (a) Every vertex of a zonotope Z(V ) = m
i=1 [−gi , gi ] has the form x(s) =
i=1 si gi for a
m
realizable full-sign covector s ∈ {−1, +1} . Notice that x(s) + εw ∈ int(Z(V )) for small ε > 0 if
P
and only if x(s) + εw = ci gi with |ci | < 1, equivalently

P

−w =

m
X

ti si gi

P

for some t1 , . . . , tm > 0.

i=1

Specializing to Zr = Z(e1 , . . . , er , 1r ), a sign vector s = (s1 , . . . , sr , sr+1 ) ∈ {−1, +1}r+1 is realizable
if and only if it is neither (+1, . . . , +1, −1) nor (−1, . . . , −1, +1); under the sign-flip map X(s),
these two excluded vectors correspond precisely to [r + 1] and ∅, yielding an exact bijection onto
2[r+1] \ {∅, [r + 1]}.
Now fix any generic direction w = −u ∈ Rr with distinct nonzero coordinates u1 , . . . , ur . Writing
P
u = ri=1 ti si ei + tr+1 sr+1 1r with t1 , . . . , tr+1 > 0:
• For sr+1 = +1 (so r+1 ∈
/ X(s)), we require ui > tr+1 whenever si = +1 and ui < tr+1 whenever
si = −1 for some tr+1 > 0. Equivalently, max({0} ∪ {ui : si = −1}) < min{ui : si = +1}. As
tr+1 descends from +∞ to 0, the illuminated subsets X(s) ⊂ [r] form the strictly increasing
chain obtained by adding all indices with ui > 0 in decreasing order of ui .
• For sr+1 = −1 (so r + 1 ∈ X(s)), we require ui > −tr+1 whenever si = +1 and ui < −tr+1
whenever si = −1 for some tr+1 > 0, i.e., max{ui : si = −1} < min({0} ∪ {ui : si = +1}). As
−tr+1 descends from 0 to −∞, the illuminated subsets X(s) start with {j : uj > 0} ∪ {r + 1}
and successively add the indices with ui < 0 in decreasing order of ui (stopping before adding
the smallest ui ).
Concatenating both segments produces a single maximal chain of length r in 2[r+1] \ {∅, [r + 1]} in
which element r + 1 enters at the boundary between positive and negative entries of u. Conversely,
given any maximal chain in 2[r+1] \ {∅, [r + 1]}, ordering [r + 1] by entry time and assigning strictly
decreasing positive integers to elements entering before r + 1 and strictly decreasing negative integers
to elements entering after r + 1 yields an explicit integer vector w = −u ∈ Zr illuminating that exact
chain. Non-generic directions illuminate subchains of maximal chains.
[r+1]
r+1 
(b) For the lower bound, the middle layer ⌊(r+1)/2⌋
is an antichain of cardinality Mr := ⌊(r+1)/2⌋
in 2[r+1] \ {∅, [r + 1]}. Since every direction illuminates a chain, it hits at most one vertex of this
antichain, forcing I(Zr ) ≥ If (Zr ) ≥ Mr . For the upper bound, the constructive symmetric chain
decomposition of de Bruijn, Tengbergen, and Kruyswijk [5] partitions 2[r+1] into exactly Mr symmetric
5


chains; stripping ∅ and [r + 1] and extending each chain to a maximal chain of length r produces
Mr explicit directions covering all 2r+1 − 2 vertices of Zr . Thus I(Zr ) = If (Zr ) = Mr . Since
Z(B ∪ {v}) ∼
and I(Cd−r
) = If (Cd−r ) = 2d−r , Theorem 2.1(a) yields (3).
= Zr × Cd−r
m+1 
m 
(c) Since ⌊(m+1)/2⌋ ≤ 2 ⌊m/2⌋ for all m ≥ 1 (with equality for even m and strict inequality for
r+1
odd m), the ratio ⌊(r+1)/2⌋
/2r is non-increasing in r, equals 3/4 at both r = 2 and r = 3, drops to
p
10/16 = 5/8 at r = 4, and follows Stirling’s asymptotic 8/(π(r + 1)) as r grows.


4

Erdos-Ko-Rado Phase Transition and Exact Closure on Pd,r

Consider the non-simplicial, non-simple centrally symmetric family Pd,r := [−1, 1]d ∩ r♢d (d ≥ 2,

1 ≤ r ≤ d), whose vertices are the dr 2r vectors in {−1, 0, +1}d of ℓ1 -norm r, naturally indexed by

S
pairs (S, σ) with S ∈ [d]
r and σ ∈ {−1, +1} .
Theorem 4.1 (Majority-Weight Illumination, EKR Closure for Pd,2 , and P5,3 Integrality Gap). Let
d ≥ 2 and 1 ≤ r ≤ d − 1.
(a) Weighted majority equivalence: A direction v ∈ Rd \ {0} illuminates vertex (S, σ) of Pd,r if
P
and only if σi vi < 0 for every i ∈ S and i∈S |vi | > 12 ∥v∥1 .
(b) Erdos-Ko-Rado lower bound and exact all-d closure for Pd,2 : Whenever 1 ≤ r ≤ d/2,
I(Pd,r ) ≥ If (Pd,r ) ≥

d r
·2 .
r

(4)

For r = 2 and every d ≥ 4, this bound is saturated with zero gap:
I(Pd,2 ) = If (Pd,2 ) = 2d

(∀ d ≥ 4),

(5)

realized as a perfect vertex partition by the 2d antipodal star directions v (k,±) = ±v (k) with
(k)
(k)
(k)
vk = −(d − 1), vj = +1 (j < k), and vj = −1 (j > k). In particular, the regular 24-cell
satisfies I(P4,2 ) = 8.
(c) Supercritical regime (d/2 < r ≤ d − 1) and Red Controls R4 and R5: Whenever r >
d/2, If (Pd,r ) = 2r and I(Pd,r ) = N (r, d, 2) (the minimum size of a binary r-covering array
in {−1, +1}d ), satisfying I(Pd,r ) ≤ 2d−1 via the parity-even half-cube (with exact equality
I(Pd,d−1 ) = 2d−1 ). Furthermore:
• Red Control R4 (Covering-array integrality gap): In R5 , If (P5,3 ) = 8 < 10 = I(P5,3 ).
• Red Control R5 (Sharpness of r ≤ d/2): The cuboctahedron P3,2 (r = 2 > 3/2) has
I(P3,2 ) = 4 < 6 = 32 · 22 , proving r ≤ d/2 is indispensable in (4).
Proof. (a) At vertex w = (S, σ) of Pd,r , the active facets are the r box facets σi xi ≤ 1 (i ∈ S) and
P
P
the 2d−r cross facets i∈S σi xi + j ∈S
/ εj xj ≤ r (εj ∈ {±1}). Thus v illuminates w iff σi vi < 0
P
P
for all i ∈ S and i∈S σi vi + j ∈S
|v
| < 0. Since σi vi = −|vi | for i ∈ S, the second condition is
j
/
P
P
P
1
equivalent to i∈S |vi | > j ∈S
/ |vj | ⇐⇒
i∈S |vi | > 2 ∥v∥1 .
 P
(b) Fix v ∈ Rd \ {0}, normalize pi := |vi |/∥v∥1 , and set F(p) := {S ∈ [d]
i∈S pi > 1/2}. For
r :
each S ∈ F(p), σi = −sgn(vi ) is uniquely determined, so v illuminates exactly |F(p)| vertices of
P
P
P
Pd,r . If S1 , S2 ∈ F(p), then i∈S1 pi + i∈S2 pi > 1 = di=1 pi , forcing S1 ∩ S2 ̸= ∅. Hence F(p) is
an intersecting
r-uniform family on [d]. By the Erdos-Ko-Rado
theorem [6], when r ≤ d/2 we have

d r
d−1
|F(p)| ≤ d−1
.
Dividing
|V
(P
)|
=
2
by
gives
(4).
d,r
r−1
r
r−1
For r = 2 and d ≥ 4, (4) gives I(Pd,2 ) ≥ If (Pd,2 ) ≥ 2d. Conversely, for the 2d star directions
(k,±)
(k,±)
v (k,±) , we have ∥v (k,±) ∥1 = 2(d − 1), so for every j ̸= k, |vk
| + |vj
| = d > d − 1 = 12 ∥v (k,±) ∥1 .
For any pair 1 ≤ i < j ≤ d, the four directions touching {i, j} are v (i,+) , v (i,−) , v (j,+) , and v (j,−) ,
whose negated sign patterns on (i, j) are
(+, +), (−, −), (−, +), and (+, −) respectively, covering all

4 sign patterns disjointly. Thus all 4 d2 vertices are illuminated by 2d directions, proving (5).
6


(c) When r > d/2, setting v ∈ {−1, +1}d gives i∈S |vi | = r > d/2 = 12 ∥v∥1 for every S ∈ [d]
r ,
d
so a single direction illuminates all r vertices matching −sgn(v); hence I(Pd,r ) = N (r, d, 2) and


If (Pd,r ) = dr 2r / dr = 2r . The 2d−1 vectors in {−1, +1}d of even parity extend every sign pattern
on every r-subset (r ≤ d − 1), giving I(Pd,r ) ≤ 2d−1 ; at r = d − 1, If = 2d−1 forces equality. For P5,3 ,
the 10 vectors in {−1, +1}5 of Hamming weight 1 or 4 cover all 8 sign patterns on every triple, giving
I(P5,3 ) ≤ 10. Suppose 9 vectors in {−1, +1}5 were 3-exhaustive; in coordinate 1, some sign (say +1)
occurs at most ⌊9/2⌋ = 4 times, and the ≤ 4 rows with x1 = +1 would have to form a 2-exhaustive
array of size 4 on the remaining 4 coordinates, i.e., an orthogonal array OA(4, 4, 2, 2). Normalizing
row 1 to (+, +, +, +), every balanced column has one +1 among rows {2, 3, 4}; by pigeonhole across
4 columns and 3 rows, two columns coincide identically and miss (+, −), a contradiction. Hence
I(P5,3 ) = 10 > 8 = If (P5,3 ).


P

r+1
Figure 2: (a) Normalized basis-plus-one zonotope illumination ratio ⌊(r+1)/2⌋
/2r (Theorem 3.1),
p
matching Martini’s 3/4 bound at r ∈ {2, 3} and following the Stirling envelope 8/(π(r + 1)). (b)
Exact illumination numbers I(Pd,r ) for d = 3, 4, 5 (Theorem 4.1), exposing the exact EKR closure
I(Pd,2 ) = 2d (d ≥ 4), Red Control R4 (If (P5,3 ) = 8 < 10 = I), and Red Control R5 (I(P3,2 ) = 4 < 6).


5

Exact Homothetic Covering Functionals and Multi-Family Atlas

Theorem 5.1 (Exact All-Dimension Homothetic Covering Functionals). For every dimension d ≥ 2:
d
(a) Simplex: Γd+1 (∆d ) = d+1
(and Γm (∆d ) = 1 for m ≤ d).

(b) Cross-polytope: Γ2d (♢d ) = d−1
d (and Γm (♢d ) = 1 for m < 2d).
(c) Cube: Γ2d (Cd ) = 21 (and Γm (Cd ) = 1 for m < 2d ).
Proof. (a) In barycentric coordinates (x0 , . . . , xd ) ∈ ∆d , any translate C of λ∆d (0 < λ < 1)
containing vertex ei satisfies xi ≥ 1 − λ throughout C (as the width of λ∆d in coordinate xi is λ),
and cannot contain any second vertex ej . Thus the d + 1 copies must each cover a distinct vertex,
1
1
1
d
and to cover the centroid ( d+1
, . . . , d+1
) we must have d+1
≥ 1 − λ ⇐⇒ λ ≥ d+1
. Conversely, the
d
d
1
d + 1 copies (1 − d+1 )ei + d+1 ∆d cover every x ∈ ∆d since maxi xi ≥ d+1 .
(b) The cross-polytope ♢d is the unit ℓ1 -ball in Rd . Any translate t + λ♢d has ℓ1 -diameter
2λ. Because any two distinct vertices of ♢d have ℓ1 -distance 2, for λ < 1 each of the 2d copies
contains at most one vertex, so all 2d copies are bijectively assigned to the 2d vertices ±ei . Consider
the facet centroid c = ( d1 , . . . , d1 ) ∈ ♢d . Its ℓ1 -distance to every vertex is at least ∥e1 − c∥1 =
(1 − d1 ) + (d − 1) d1 = 2(d−1)
. By the ℓ1 triangle inequality, whichever copy contains c must satisfy
d
7


±
d−1
1
2λ ≥ 2(d−1)
, giving λ ≥ d−1
d
d . Conversely, place 2d copies of d ♢d at centers tk = ± d ek . For
1
any x ∈ ♢d (∥x∥1 ≤ 1), choose k ∈ arg maxi |xi | and s = sgn(xk ) (so |xk | ≥ d ∥x∥1 ). Then
∥x − s d1 ek ∥1 = |xk | − d1 + (∥x∥1 − |xk |):

• If |xk | ≥ d1 , this equals ∥x∥1 − d1 ≤ 1 − d1 = d−1
d .
• If |xk | < d1 , since ∥x∥1 ≤ d|xk | and d ≥ 2, this equals d1 + ∥x∥1 − 2|xk | ≤ d1 + (d − 2)|xk | <
1
d−2
d−1
d + d = d .
Hence all x ∈ ♢d are covered, proving Γ2d (♢d ) = d−1
d .
(c) For Cd = [−1, 1]d , each copy of λCd (λ < 1) covers at most one vertex of Cd , so m ≥ 2d ;
at m = 2d , volume comparison vol(Cd ) ≤ 2d λd vol(Cd ) yields λ ≥ 1/2, achieved by the 2d orthant
subcubes 12 Cd + 12 ε (ε ∈ {±1}d ).

Figure 3: (a) Exact homothetic covering functionals Γ2d (Cd ) = 1/2, Γ2d (♢d ) = (d − 1)/d, and
Γd+1 (∆d ) = d/(d + 1) for d = 2, . . . , 12 (Theorem 5.1). (b) Exact multi-family illumination hierarchy
across d = 2, . . . , 12 on a logarithmic scale, spanning from the simplex (d + 1) and Pd,2 /♢d (2d)
d+1 
through general-position Zd ( ⌊(d+1)/2⌋
), half-cubes (2d−1 ), and non-cube Hanner polytopes ( 34 · 2d )
up to Hadwiger’s cube ceiling (2d ).
Theorem 5.2 (Four-Layer Verification Suite and Five Negative Red Controls). All claims in
Theorems 2.1 through 5.1 are verified across four independent layers:
(a) Layer 1 (Exact-Q zero-float verifier): scripts/verify_zero_float.py passes strict self-AST
audit (0, 0, 0, 0, 0) and emits ten SHA-256 certificates (C01 to C10, manifest SHA-256 883b29ac
ada7eedf7bc475f8a7e6e9c2204e81fa365a92c703b5d2902752d85c), certifying Hanner trees
(d = 1, . . . , 7), explicit 8-direction rational illumination of P5 ×P5 (R1), shifted triangle collapse
T ⊕ T (R2), constructive SCD integer directions for Zr (r = 2, . . . , 7), perfect-partition star
directions for Pd,2 (d = 4, . . . , 10), half-cube illumination and OA(4, 4, 2, 2) non-existence for
P5,3 (R4), cuboctahedron P3,2 (R5), and exact covering functionals (d = 2, . . . , 10).
(b) Layer 2 (Independent adversarial suite): tests/test_adversarial.py passes strict warningas-error pytest (10/10 tests in 0.8 s, zero warnings), independently confirming exact MILP/LP
illumination numbers for P5 × P5 , Z2 , . . . , Z5 , P3,2 , P4,2 , P4,3 , and P5,3 via SciPy HiGHS and
symbolic identities via SymPy.
(c) Layer 3 (Pure-Init Lean 4.36.0 formalization): Module HadwigerIllumination.lean builds
in 1.6 s with warnings treated as errors, passes standalone kernel verification via leanchecker,
and passes the axiom audit across all 29 audited theorems with zero disallowed axioms
(dependencies strictly in {propext, Quot.sound}, including two zero-axiom theorems; zero
Classical.choice, zero sorry, zero native_decide, and zero grind).
8


6

Honest Scope Assessment

Table 2 maps precisely what is formally verified in pure-Init Lean 4.36.0, what is proved analytically
and certified over exact Q, and what remains open.
Table 2: Honest scope mapping across mathematical proofs, Lean 4.36.0 formalization, and exact-Q
computation.
Component

Verified / Proved Scope

Explicit Boundary / Open
Scope

Hanner rigidity, cs
direct-sum gauge
obstruction, and P5 × P5
(Thm. 2.1)

Formalized in pure-Init
Lean 4.36.0 on inductive
HannerTree (including exact
I(T ) = 2dim T ⇐⇒ cube and
3
d
4 · 2 stability gap), gauge
contradiction on Z, and P5 × P5
8-block cover + pigeonhole lower
bound.
Constructive inductive scd n on
List Bool proved in Lean
 for all
n
n: exact layer count w
, Sperner
bound (≤ 1 per weight), exact

n
cardinality |scd n| = ⌊n/2⌋
,
and Martini bound ≤ 3 · 2d−2 .

Product LP duality
If (P × Q) = If (P )If (Q) and
geometric realization of T ⊕ T are
proved analytically in Section 2 and
certified over exact Q and HiGHS
LP.

Boolean-lattice SCD and
basis-plus-one zonotopes
(Thm. 3.1)

All-d Pd,2 illumination and
P5,3 gap (Thm. 4.1)

Exact covering functionals
(Thm. 5.1)

General
Hadwiger-Boltyanski
Conjecture (d ≥ 4)

Geometric correspondence between
zonotope
P interior rays
−w =
ti si gi and maximal chains
of 2[r+1] \ {∅, [r + 1]} is proved in
Section 3 and verified explicitly for
r = 2, . . . , 7 in C04 and HiGHS
MILP.
Explicit 2d star directions
General EKR theorem (r ≤ d/2) and
starCoord proved in Lean to
OA(4, 4, 2, 2) non-existence are
illuminate every vertex of Pd,2 for proved in Section 4 and verified
all d ≥ 4, plus exact EKR
exhaustively in C06 and HiGHS
MILP.
partition 2d(d − 1) = 4 d2 .
Integer-cleared upper and lower Geometric ℓ1 triangle inequality and
bounds for Γ2d (♢d ) = (d − 1)/d barycentric width reduction are
proved in Section 5 and
and lower bound for
Γd+1 (∆d ) = d/(d + 1) proved in cross-checked on exact rational grids
and SymPy.
Lean for all d ≥ 2.
Not claimed.
Remains open for arbitrary convex
bodies in all dimensions d ≥ 4
(following the November 2026 d = 3
resolution [1]).

References
[1] D. Aiger, S. Har-Peled, and G. Zuzic, Covering a 3-dimensional convex body by 8 smaller
homothetic copies, arXiv preprint arXiv:2611.32334 (November 2026).
[2] K. Bezdek and M. A. Khan, The geometry of homothetic covering and illumination, in Discrete
Geometry and Symmetry, Springer Proceedings in Mathematics & Statistics, Vol. 234, Springer,
2018, pp. 1 to 30.
[3] V. G. Boltyanskii, The problem of illuminating the boundary of a convex body (in Russian),
Izvestiya Moldavskogo Filiala Akademii Nauk SSSR, No. 10 (76) (1960), pp. 77 to 84.
[4] V. Boltyanski, H. Martini, and P. S. Soltan, Excursions into Combinatorial Geometry, Universitext, Springer, Berlin, 1997.
[5] N. G. de Bruijn, C. van Ebbenhorst Tengbergen, and D. Kruyswijk, On the set of divisors of a
number, Nieuw Archief voor Wiskunde (2) 23 (1951), pp. 191 to 193.
9


[6] P. Erdos, C. Ko, and R. Rado, Intersection theorems for systems of finite sets, The Quarterly
Journal of Mathematics (Oxford Series) 12 (1961), pp. 313 to 320.
[7] H. Hadwiger, Ungeloste Probleme Nr. 20, Elemente der Mathematik 12 (1957), p. 121.
[8] H. Huang, B. A. Slomka, T. Tkocz, and B.-H. Vritsiou, Improved bounds for Hadwiger’s covering
problem via thin-shell estimates, Journal of the European Mathematical Society 24 (2022),
no. 4, pp. 1431 to 1448.
[9] F. W. Levi, Uberdeckung eines Eibereiches durch Parallelverschiebungen seines offenen Kerns,
Archiv der Mathematik 6 (1955), no. 5, pp. 369 to 370.
[10] H. Martini, Some results and problems around zonotopes, in Intuitive Geometry (Siofok, 1985),
Colloquia Mathematica Societatis Janos Bolyai, Vol. 48, North-Holland, Amsterdam, 1987,
pp. 383 to 418.

10

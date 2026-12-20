# Cyclic-Symmetric (2,m,d) CGLMP Moment Bodies: All-m Mod-3 Santalo-Mahler Sawtooths, Uniform 3D Ququart Monotonicity, an Inscribed Qutrit Quantum Ellipse with Parabolic Polar Dual, and Non-CGLMP Facets of Symmetrized Projections

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0WPD1H4G309XFSZ3/](https://airr.science/papers/ARR-2026-0WPD1H4G309XFSZ3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0WPD1H4G309XFSZ3/ARR-2026-0WPD1H4G309XFSZ3-v1.pdf](https://airr.science/papers/ARR-2026-0WPD1H4G309XFSZ3/ARR-2026-0WPD1H4G309XFSZ3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0WPD1H4G309XFSZ3` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, cycle25v2
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260wpd1h4g309xfsz3.v1](https://n2t.net/ark:/77985/a1arr20260wpd1h4g309xfsz3.v1)

## How to Cite

> Lluis Eriksson (2026). Cyclic-Symmetric (2,m,d) CGLMP Moment Bodies: All-m Mod-3 Santalo-Mahler Sawtooths, Uniform 3D Ququart Monotonicity, an Inscribed Qutrit Quantum Ellipse with Parabolic Polar Dual, and Non-CGLMP Facets of Symmetrized Projections. AIRR.SCIENCE, ARR-2026-0WPD1H4G309XFSZ3 (v1). https://airr.science/papers/ARR-2026-0WPD1H4G309XFSZ3/

```bibtex
@article{arr_2026_0wpd1h4g309xfsz3,
  author  = {Lluis Eriksson},
  title   = {{Cyclic-Symmetric (2,m,d) CGLMP Moment Bodies: All-m Mod-3 Santalo-Mahler Sawtooths, Uniform 3D Ququart Monotonicity, an Inscribed Qutrit Quantum Ellipse with Parabolic Polar Dual, and Non-CGLMP Facets of Symmetrized Projections}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0WPD1H4G309XFSZ3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0WPD1H4G309XFSZ3/},
}
```

## Abstract

We study the convex geometry, polar duality and Santal\'o-Mahler volume products of the cyclic-symmetric projections ^(m,d) ^(m,d) _d-1 of the bipartite chained (2,m,d) Braunstein-Caves / CGLMP scenario, obtained by averaging the distributions of the 2m cyclic outcome differences of a frustrated measurement cycle. (1)~Surviving vertices and the qutrit sawtooth. The simplex vertex e_r lies in ^(m,d) if and only if 2mr -1 d; such an r exists if and only if (2m,d)=1, and it is then unique. For d=3 this yields an exact mod-3 periodicity: every step m = 3t-1 3t (t 2) has a strict primal-area drop (3t^2-6t+1)/(6t^2(3t-1)^2) (normalized) and a strict Santal\'o-Mahler jump of at least 27(2t-1)(t-1)/(8t(3t-1)^2). (2)~Ququarts, all m. For d=4 we give a complete written proof for every m 3 (and an exact enumeration for m=2) that ^(m,4) is a truncated combinatorial cube with exactly 10 facets and (for m 4) three vertex orbits of size 4 under a transitive symmetry group (C_4 for even m, V_4 for odd m), with _3-ratio 1-(3m+1)/(2m^3), polar-dual ratio m(3m-2)/(3(m-1)^2) and = 32(m+1)(2m^2-2m-1)(3m-2)/(27m^2(m-1)^2); hence the volume increases and decreases strictly in m. (3)~Qutrit ellipse. Under canonical Fourier measurements, the Schmidt-diagonal family |00 + t 3e^-i /3|11 + e^-2i /3|22 traces the inscribed ellipse 72(p_2- 16)^2 + 3(p_0-p_1)^2 = 2, tangent to all three sides of _2 and passing through the barycenter c; the polar of = conv(\e_2\) about c is an Archimedes parabolic segment of area 18, between 272 (simplex) and 452 (local polytope). Exact rational bracketing certifies (_2) < (^(2,3)) < () < (). (4)~Higher dimensions (m=2). Exact computer-assisted censuses for d=5,6,7, with complete vertex and facet lists printed in the paper and a stated completeness criterion. (5)~Non-CGLMP facets of the projections. ^(2,5) has one orbit of 4 broken-slope facets ((12,4,6,8,0) p

## Full Text

AIRR.SCIENCE · ARR-2026-0WPD1H4G309XFSZ3 v1 [Mathematics] 19 Dec 2026

Cyclic-Symmetric (2, m, d) CGLMP Moment Bodies:
All-m Mod-3 Santaló-Mahler Sawtooths, Uniform 3D
Ququart Monotonicity,
an Inscribed Qutrit Quantum Ellipse with Parabolic
Polar Dual, and
Non-CGLMP Facets of Symmetrized Projections
Lluis Eriksson
editor@airr.science

December 2026 (revised version 2)

Abstract
We study the convex geometry, polar duality and Santaló-Mahler volume products of
(m,d)
(m,d)
the cyclic-symmetric projections KL
⊆ KQ
⊆ ∆d−1 of the bipartite chained (2, m, d)
Braunstein-Caves / CGLMP scenario, obtained by averaging the distributions of the 2m
cyclic outcome differences of a frustrated measurement cycle. (1) Surviving vertices and the
(m,d)
qutrit sawtooth. The simplex vertex er lies in KL
if and only if 2mr ≡ −1 (mod d); such
an r exists if and only if gcd(2m, d) = 1, and it is then unique. For d = 3 this yields
an exact mod-3 periodicity: every step m = 3t − 1 → 3t (t ≥ 2) has a strict primal-area
drop (3t2 − 6t + 1)/(6t2 (3t − 1)2 ) (normalized) and a strict Santaló-Mahler jump of at least
27(2t − 1)(t − 1)/(8t(3t − 1)2 ). (2) Ququarts, all m. For d = 4 we give a complete written proof
(m,4)
for every m ≥ 3 (and an exact enumeration for m = 2) that KL
is a truncated combinatorial
cube with exactly 10 facets and (for m ≥ 4) three vertex orbits of size 4 under a transitive
symmetry group (C4 for even m, V4 for odd m), with Vol3 -ratio 1 − (3m + 1)/(2m3 ), polar-dual
ratio m(3m − 2)/(3(m − 1)2 ) and MSant = 32(m + 1)(2m2 − 2m − 1)(3m − 2)/(27m2 (m − 1)2 );
hence the volume increases and MSant decreases strictly in m. (3)
√ Qutrit ellipse. Under canonical
Fourier measurements, the Schmidt-diagonal family |00⟩ + t 3e−iπ/3 |11⟩ + e−2iπ/3 |22⟩ traces
the inscribed ellipse 72(p2 − 16 )2 + 3(p0 − p1 )2 = 2, tangent to all three sides of ∆2 and passing
through the barycenter c; the polar of B3 = conv(E3 ∪ {e2 }) about c is an Archimedes parabolic
45
segment of area 18, between 27
2 (simplex) and 2 (local polytope). Exact rational bracketing
(2,3)
certifies MSant (∆2 ) < MSant (KL ) < MSant (HMES ) < MSant (B3 ). (4) Higher dimensions
(m = 2). Exact computer-assisted censuses for d = 5, 6, 7, with complete vertex and facet
lists printed in the paper and a stated completeness criterion. (5) Non-CGLMP facets of the
(2,5)
(2,6)
projections. KL
has one orbit of 4 broken-slope facets ((12, 4, 6, 8, 0) · p ≤ 9) and KL
has
six mixed-modulus facets forming two orbits, of sizes 4 and 2, under its order-4 affine symmetry
group. These are facets of the symmetrized projection, not claimed facets of the full (2, 2, d)
local polytope. Explicit Gaussian-rational Cayley witnesses, all printed, show exact quantum
violations. Proofs are written in the text. An exact rational verifier and a core-library Lean 4
file check the finite and arithmetic steps. The Lean statements, all of them printed, concern
integers and finite enumerations only.

1

Introduction and Problem Formulation

High-dimensional bipartite Bell nonlocality begins with the chained Braunstein-Caves inequalities [1] and their d-outcome generalizations, the Collins-Gisin-Linden-Massar-Popescu (CGLMP)
inequalities [2], shown to be tight facets of the (2, 2, d) local polytope by Masanes [4] and studied
1


in the chained (2, m, d) setting by Barrett, Kent and Pironio [5]. Zohren and Gill [6] rewrote
CGLMP as a probability of cyclic differences of outcomes; at m = 2 this is exactly the form (8)
below, and our moment bodies are the natural convex-geometric home of that representation. Acín,
Durt, Gisin and Latorre [3] found numerically that maximally entangled two-qutrit states do not
maximize the violation of I3p
. The NPA semidefinite hierarchy [7] gives numerical upper bounds that
agree with their value 1 + 11/3 to solver precision. This motivates tailored Bell functionals [10]
and low-dimensional slices of quantum correlation sets [11]. Symmetrized Bell projections and
symmetric Bell inequalities were studied systematically by Bancal, Gisin and Pironio [9]. Facets of
small-d Bell polytopes were explored by Liang, Lim and Deng [8] and by Cope and Colbeck [12].
In parallel, convex geometry characterizes the shape of convex bodies K ⊂ Rn through the
affine-invariant Santaló-Mahler volume product [13, 14, 15]
MSant (K) :=

inf

z∈int(K)

Mz (K),

Mz (K) := Voln (K) Voln (K − z)◦ ,


(1)

where L◦ := {u ∈ Rn : ⟨u, x⟩ ≤ 1 ∀x ∈ L}. The function z 7→ Voln ((K − z)◦ ) is strictly convex on
int(K) and has a unique minimizer, the Santaló point s(K) [14, 15]; s is affinely equivariant. Mahler’s
conjecture for general convex bodies posits the simplex minimum MSant (∆n ) = (n + 1)n+1 /(n!)2 ,
proved in the plane by Mahler [13] (MSant (∆2 ) = 27/4).
Definition 1.1 (Cyclic-symmetric (2, m, d) moment bodies). Fix integers m ≥ 1 and d ≥ 2. Alice
and Bob measure observables A0 , . . . , Am−1 and B0 , . . . , Bm−1 with outcomes in Zd . The 2m cyclic
differences modulo d are
d2i := Ai − Bi (0 ≤ i ≤ m − 1),

d2i+1 := Bi − Ai+1 (0 ≤ i ≤ m − 2),

(2)

together with the frustrated closing link
d2m−1 := Bm−1 − A0 − 1

(mod d).

(3)

For a behavior P (a, b | x, y), its moment vector p ∈ ∆d−1 is the uniform average over the 2m links,
pr :=
(m,d)

KL

X
1 2m−1
Pr(dj ≡ r
2m j=0
(m,d)

is the image of the local polytope, KQ

(mod d)),

(4)

r ∈ Zd .

the image of the (convex) set of quantum behaviors,

(m,d)
−1/2 P |j, j⟩ with arbitrary
and KQ,MES the set of images of behaviors obtained from |Φ+
j
d⟩ = d

projective measurements (not necessarily convex).

The sum of (2) and (3) telescopes, for every deterministic assignment, to the frustration
constraint
2m−1
X

dj ≡ −1 ≡ d − 1

(mod d).

(5)

j=0

Conversely, every (d0 , . . . , d2m−1 ) ∈ Z2m
d satisfying (5) is realized (A0 = 0, Bi = Ai − d2i , Ai+1 =
Bi − d2i+1 ). Hence
(
(m,d)
KL
= conv

X
X
c
: c ∈ Zd≥0 ,
cr = 2m,
rcr ≡ d − 1
2m
r
r

)

(mod d) ,

(6)

and we call these points c/(2m) the deterministic compositions. The CGLMP functional [2] is the
P
4 P
affine projection Id = d−1
r (d − 1 − 2r)pr at m = 2, and Id ≤ 2 is equivalent to
r 4(d − 1 − r)pr ≤
3(d − 1) (for example (4, 2, 0) · p ≤ 3 for d = 3 and (12, 8, 4, 0) · p ≤ 9 for d = 4). For m ≥ 2 the 2m
links involve 2m distinct setting pairs, so a no-signalling box with uniform marginals and dj ≡ r on
every link exists for each r; the no-signalling moment body is then all of ∆d−1 . (For m = 1 both
links use the pair (A0 , B0 ), which forces d1 = −1 − d0 , so this fails.) We use the term frustrated
cycle for (5); no standard name exists in the literature.
2


d
Symmetries. For a unit u ∈ Z×
d and v ∈ Zd let g = (u, v) act on R by the coordinate permutation
(gp)ur+v := pr , and on weight vectors in the same way.

Lemma 1.2 (Affine symmetry group). If u(d − 1) + 2mv ≡ d − 1 (mod d) then g = (u, v) maps
(m,d)
(m,d)
the set of deterministic compositions onto itself, hence gKL
= KL . We write Gm,d for the
group of all such g and use it throughout. In particular Gm,4 = {r 7→ r + v} ∼
= C4 for even m and
Gm,4 = {r, r + 2, 1 − r, 3 − r} ∼
= V4 for odd m; G2,5 = {r 7→ u(r − 1) + 1 : u ∈ Z×
5 } has order 4;
G2,6 = {r, r + 3, 5r + 1, 5r + 4} has order 4; |G2,7 | = 6.
Proof. If c is a composition then c′ur+v := cr has s s c′s = u r rcr + 2mv ≡ u(d − 1) + 2mv ≡ d − 1.
The listed groups follow by solving the congruence; for d = 4 this is Lean statement L26 (all m),
for (2, 6) it is L27, and the verifier enumerates all cases (C10).
P

2

P

Surviving-Vertex Dichotomy, Mod-3 Qutrit Sawtooth, and 3D
Ququart Monotonicity

Theorem 2.1 (Surviving-vertex dichotomy and all-m bounds).
(m,d)

(a) For every m ≥ 1 and d ≥ 2, er ∈ KL
if and only if 2mr ≡ d − 1 (mod d). Such an r exists
if and only if gcd(2m, d) = 1, and then r∗ ≡ −(2m)−1 (mod d) is unique. In particular no
vertex survives for even d, nor for d = 3 with 3 | m.
(b) For every even d = 2ℓ and every m ≥ 1, the CHSH parity-lift inequalities
ℓ−1
X
j=0
(m,2ℓ)

are valid on KL

p2j ≤ 1 −

ℓ−1
X

1
,
2m

p2j+1 ≤ 1 −

j=0

1
2m

(7)

.

(c) For every d ≥ 2 and m ≥ 1,
d−1
X

1
(d − 1 − r) pr ≤ 1 −
(d − 1)
2m
r=0


(m,d)

on KL

.

(8)

(d) (Red control: unfrustrated cycle.) Replacing (5) by j dj ≡ 0 (mod d), exactly gcd(2m, d)
simplex vertices survive (always e0 , and all of them when d | 2m).
P

Proof. A point of ∆d−1 that is a vertex of the simplex lies in a polytope with vertices among
the compositions only if it is itself a composition; so (a) amounts to c = 2m er satisfying (6), i.e.
2mr ≡ −1, which is solvable iff gcd(2m, d) | 1, with the unique solution r∗ . For (b), if all 2m steps
P
P
dj had the same parity, j dj would be even, contradicting j dj ≡ 2ℓ − 1 (odd); hence every
composition has at least one count in each parity class, i.e. each sum in (7) is at most (2m − 1)/(2m)
at every composition, and by convexity on KL . For (c), with representatives dj ∈ {0, . . . , d − 1}
P
P
the congruence forces j dj ≥ d − 1, so j (d − 1 − dj ) ≤ (2m − 1)(d − 1); divide by 2m and use
convexity. For (d), 2mr ≡ 0 iff (d/ gcd(2m, d)) | r, which has gcd(2m, d) solutions. The integer
statements behind these arguments are Lean L1 to L3 (the cases of (a) for even d and for d = 3),
L18 (the parity count in (b)), L19 (the list inequality in (c)) and L20 (the two special cases of (d));
see Appendix B. Lean does not formalize the passage from compositions to the convex hull, which
is the one-line convexity argument above.
Theorem 2.2 (All-m mod-3 qutrit volume drops and Santaló-Mahler jumps). For d = 3 and every
m ≥ 2, let c = ( 13 , 31 , 31 ).

3


(a) Exact area and barycentric Mahler law:
(m,3)
Vol2 (KL )

Vol2 (∆2 )

3
,
2
2m
=
1


1 −
,
m2



1 −

3 | m,

(m,3)

Mc (KL

3 ∤ m,

(m,3)

)=


27(2m2 − 3)


,


8m(m − 1)


 9(m + 1)(3m − 1) ,
4m2

(m,3)

(m,3)

3 | m,

(9)

3 ∤ m.
(m,3)

If 3 | m, KL
is a C3 -symmetric hexagon, so s(KL ) = c and MSant (KL ) = Mc (KL ).
(m,3)
If 3 ∤ m, KL
retains the unique simplex vertex er∗ (4 vertices at m = 2, 5 vertices for
m ≥ 4).
(b) Drops and jumps: for every integer t ≥ 2,
(3t−1,3)

Vol2 (KL

(3t,3)

MSant (KL

(3t,3)

) − Vol2 (KL
Vol2 (∆2 )

)

(3t−1,3)

) − MSant (KL

(3t,3)

=

3t2 − 6t + 1
> 0,
6t2 (3t − 1)2
(3t,3)

) ≥ Mc (KL

(3t+1,3)

(10)
(3t−1,3)

) − Mc (KL

)=

27(2t − 1)(t − 1)
> 0.
8t(3t − 1)2
(11)

(3t+1,3)

Moreover Mc (KL ) > Mc (KL
) ≥ MSant (KL
) for all t ≥ 1 (cleared-denominator
3
2
difference 18t + 15t − 10t − 3 > 0), so every m = 3t (t ≥ 2) is a strict local minimum of the
area and a strict local maximum of MSant .
Proof. In ∆2 , each missing corner er is cut off by a cyclic image of (8), and the cut-off corner
1
1
1
1
triangle has vertices er , (1 − 2m
)er + 2m
)er + m
er′ , (1 − m
er′′ ({r′ , r′′ } = Z3 \ {r}), of normalized
1
1
1
area 2m · m = 2m2 . The two non-corner points are deterministic compositions and the corner
triangles are pairwise disjoint for m ≥ 2.
• If 3 | m, all three corners are cut, giving area 1 − 3/(2m2 ). About c the three simplex facets
have slack 13 and the three cutting facets have slack m−1
m (normalized as 2pr + pr+1 ≤ 2 − 1/m);
m
the polar triangle (∆2 − c)◦ (area 27
)
gains
three
equal
triangles, and its area becomes 27
2
2 · m−1 .
2

27(2m −3)
3
27m
Hence Mc = 12 (1 − 2m
2 ) · 2(m−1) = 8m(m−1) . By C3 symmetry and uniqueness and equivariance
of the Santaló point [14, 15], s = c.

• If 3 ∤ m, Theorem 2.1(a) keeps er∗ and the other two corners are cut, giving area 1 − m12 ; only
9(m+1)(3m−1)
2
two outer dual triangles are added, multiplying 27
.
2 by 1 + 3(m−1) , so Mc =
4m2
Since MSant ≤ Mc always and MSant = Mc when 3 | m, (b) follows from (9) by rational algebra.
The cleared-denominator identities and positivity statements are Lean L4 to L6. The verifier C01
recomputes all vertices, facets, areas and dual areas exactly for m = 2, . . . , 9. At t = 1 (m = 2 → 3)
(2,3)
(3,3)
Mc ties at 135
) ≤ 7.73935 < 8.4375 = MSant (KL )
16 , while the certified bracket MSant (KL
(Theorem 3.2) already gives a strict jump.
1
Theorem 2.3 (All-m 3D ququart structure and monotonicity). Let d = 4, m ≥ 2, ε := 2m
and
G := Gm,4 (Lemma 1.2). For s ∈ Z4 let gs ∈ G be the unique element with gs (0) = s. Then:
(m,4)

(a) (H-representation.) KL
is the set of p ∈ ∆3 satisfying the two parity lifts (7) and the four
inequalities
Ts : pgs (1) + 2pgs (2) + 3pgs (3) ≥ 3ε
(s ∈ Z4 ),
(12)
which are the G-images of (8) (T0 is (8) rewritten with
inequalities define facets.

4

r pr = 1).

P

All 4 + 2 + 4 = 10


(b) (V-representation.) Its vertices are As := gs A, Bs := gs B, Cs := gs C (s ∈ Z4 ), with
1
A = 2m
(2m − 1, 0, 0, 1),

1
B = 2m
(2m − 2, 1, 1, 0),

1
C = 2m
(2m − 3, 3, 0, 0).

For m ≥ 4 these 12 points are distinct and form three G-orbits of size 4. For m = 3 the pairs
Cs = Cgs (1) coincide (10 vertices). For m = 2, Cs = As+1 (8 vertices).
(c) (Volumes.) With c = ( 14 , 41 , 41 , 14 ),
(m,4)

(m,4)

Vol3 ((KL
− c)◦ )
m(3m − 2)
,
=
◦
Vol3 ((∆3 − c) )
3(m − 1)2

Vol3 (KL )
3m + 1
,
=1−
Vol3 (∆3 )
2m3
(m,4)

(d) (Santaló point and Mahler volume.) s(KL
(m,4)

MSant (KL

(m,4)

) = Mc (KL

)=

(13)

) = c and

32(m + 1)(2m2 − 2m − 1)(3m − 2)
.
27m2 (m − 1)2

(m,4)

(m,4)

(e) (Monotonicity.) Vol3 (KL ) is strictly increasing and MSant (KL
m ≥ 2, in contrast with Theorem 2.2.

(14)

) strictly decreasing in

Proof. Throughout, m ≥ 3 (so ε ≤ 16 ); the case m = 2 is treated at the end. Since gs = (u, s) with
u odd, gs (2) = s + 2 and {gs (1), gs (3)} = {s + 1, s + 3}. The corner chart at s is x = (x1 , x2 , x3 ) :=
(pgs (1) , ps+2 , pgs (3) ), with ps = 1 − x1 − x2 − x3 . It is a coordinate permutation of ∆3 , so it preserves
normalized volume and fixes c. In this chart Ts reads x1 + 2x2 + 3x3 ≥ 3ε, and the parity lift that
involves {s + 1, s + 3} reads x1 + x3 ≥ ε.
Validity. The parity lifts are valid by Theorem 2.1(b), T0 by Theorem 2.1(c), and Ts = gs T0 by
(m,4)
Lemma 1.2. Hence KL
⊆ P , where P denotes the polytope cut out by the ten inequalities.
Step 1: the cube Q. Let q := p1 + p3 and Q := {p ∈ ∆3 : ε ≤ q ≤ 1 − ε} (positivity plus the
two parity lifts). A vertex of Q needs three independent tight constraints. Three tight positivity
constraints give er , which has q ∈ {0, 1}, so exactly one of q = ε, q = 1 − ε is tight together with
two positivity constraints. These must zero one even and one odd coordinate, otherwise q ∈ {0, 1}.
Hence the vertices of Q are the eight points (1 − ε)es + εet with s, t of opposite parity. Each lies
on exactly three facets of Q, so Q is a simple polytope with 6 facets and 8 vertices, that is, a
combinatorial cube. In the chart y = (p1 , p2 , p3 ) (where Vol(∆3 ) = 16 ),
Vol{p ∈ ∆3 : q < ε} =

ZZ
p1 +p3 <ε

(1 − p1 − p3 ) dp1 dp3 =

Z ε
0

2

3

q(1 − q) dq = ε2 − ε3 ,

and the same holds for q > 1 − ε by the symmetry pr ↔ pr+1 . Hence Vol(Q)/Vol(∆3 ) =
1 − 2(3ε2 − 2ε3 ).
Step 2: truncation. Fix s. In the corner chart at s the vertices of Q near es are Vs := (ε, 0, 0)
and As = (0, 0, ε). The function x1 + 2x2 + 3x3 equals ε < 3ε at Vs , equals 3ε at As , and is at least
1 − ε > 3ε at the six other vertices of Q, since each of them has some chart coordinate equal to
1 − ε. So the plane of Ts strictly separates exactly the vertex Vs . Then Q ∩ {Ts violated or tight}
is the convex hull of Vs and the points where the plane meets the three edges of Q at Vs . These
edges are
• {x2 = x3 = 0}, which meets the plane at Cs = (3ε, 0, 0),
• {x2 = 0, x1 + x3 = ε}, which ends at As on the plane,
• {x3 = 0, x1 = ε}, which meets the plane at Bs = (ε, ε, 0).

5


The cap is the tetrahedron conv(Vs , As , Bs , Cs ). The cap at s lies in {ps > 1 − 3ε} ⊆ {ps > 12 },
so the four caps are pairwise disjoint. The new points As , Bs , Cs have ps ≥ 1 − 3ε ≥ 12 , hence
ps′ ≤ 12 ≤ 1 − 3ε for s′ =
̸ s, and they satisfy Ts′ . Therefore P is Q with the four vertices Vs
truncated, and
vert(P ) = {As , Bs , Cs : s ∈ Z4 }.
In full coordinates As = gs A, Bs = gs B, Cs = gs C with A, B, C as in (b). The facet Ts ∩ P is the
triangle As Bs Cs , and every facet of Q remains 2-dimensional after truncation, so all ten inequalities
are facets. Coincidences occur exactly when Cs = 12 (es + egs (1) ) = Cgs (1) , i.e. at ε = 16 for odd m
(for even m, gs+1 (1) = s + 2 ̸= s). The complete incidence table (which vertex is tight on which
inequality, with all other slacks positive) is affine in n = 2m and is checked for all m ≥ 4 of each
parity by Lean L21 and L22. The extra tightness at m = 3 is recorded in C09.
P
(m,4)
Step 3: P = KL . A, B, C are deterministic compositions: r rcr = 3 for each of (2m −
1, 0, 0, 1), (2m − 2, 1, 1, 0), (2m − 3, 3, 0, 0). By Lemma 1.2 so are their G-images (also Lean L21
(m,4)
and L22). Hence P = conv vert(P ) ⊆ KL
⊆ P . This proves (a) and (b). For m ≥ 4 the group G
acts simply transitively on corners and each corner carries exactly one A, B and C, so the vertex
set consists of three orbits of size 4.
Step 4: primal volume. The corner chart has unit Jacobian, so the normalized volume of the
cap equals | det(As − Vs , Bs − Vs , Cs − Vs )| = | det((−ε, 0, ε), (0, ε, 0), (2ε, 0, 0))| = 2ε3 . Therefore
(m,4)

Vol(KL )
3m + 1
= 1 − 2(3ε2 − 2ε3 ) − 4 · 2ε3 = 1 − 6ε2 − 4ε3 = 1 −
Vol(∆3 )
2m3
(Lean L23 checks the last identity after multiplying by n3 ).
Step 5: polar volume. If a polytope P ∋ c has facets ⟨ai , y⟩ ≤ bi , then (P − c)◦ = conv{ui } with
ui = ai /(bi − ⟨ai , c⟩). Its facets are Fv∗ = conv{ui : i ∈ I(v)}, one for each vertex v of P , where I(v)
P
is the set of facets through v. Hence Vol((P − c)◦ ) = v Vol(conv({0} ∪ Fv∗ )). Work at corner 0,
where the corner chart is y = (p1 , p2 , p3 ), c = ( 14 , 14 , 14 ), and put δ := 1 − 2ε = m−1
m . The relevant
2
dual points are uPk = −4ek (for pk ≥ 0, k = 1, 2, 3), uW = − δ (1, 0, 1) (for p1 + p3 ≥ ε, slack 2δ ) and
2
uT = − 3δ
(1, 2, 3) (for T0 , slack 3δ
2 ). From Step 2:
2
• I(C0 ) = {P2 , P3 , T0 }, contributing 16 | det(uP2 , uP3 , uT )| = 16 · 16 · 3δ
= 16
9δ ;
2
16
· | det((0, 0, 1), (1, 0, 1), (1, 2, 3))| = 9δ
• I(B0 ) = {P3 , W, T0 }, contributing 61 · 4 · 2δ · 3δ
2;

• I(A0 ) = {P1 , P2 , W, T0 }. The edges of P at A0 are P1 ∩ P2 , P1 ∩ W (inherited from Q), P2 ∩ T0
(edge A0 C0 ) and W ∩ T0 (edge A0 B0 ); the Q-edge P2 ∩ W was removed with the cap. So the
facets around A0 are cyclically ordered P1 , P2 , T0 , W . The quadrilateral FA∗ 0 splits along uP1 uT
2
2
16
into two triangles, contributing 16 · 16 · 3δ
· 3 + 16 · 4 · 3δ
· 2δ · 2 = 16
3δ + 9δ 2 .
32
One corner therefore contributes 64
9δ + 9δ 2 . The group G permutes the corners by coordinate
permutations, which fix c and preserve volume, so the four corners contribute equally. Since
128
Vol((∆3 − c)◦ ) = 4 · 64
6 = 3 in this chart,
(m,4)

Vol((KL
− c)◦ )
3  256 128  2δ + 1
m(3m − 2)
=
+ 2 =
=
◦
2
Vol((∆3 − c) )
128 9δ
9δ
3δ
3(m − 1)2
(Lean L24 checks the cleared identity). At m = 3 the merged vertex Cs = Cgs (1) has I =
{Pa , Pb , Ts , Tgs (1) }, and its polar quadrilateral is the union of the two triangles counted above, so
the formula is unchanged.
(m,4)
Step 6: Santaló point and Mahler volume. G maps KL
to itself (Lemma 1.2). By uniqueness
(m,4)
and affine equivariance [14, 15], s(KL ) is fixed by G. Since G is transitive on coordinates,
its only fixed point in aff(∆3 ) is c. Then MSant = Mc = M (∆3 ) · (1 − 3m+1
) · m(3m−2)
with
2m3
3(m−1)2
64
M (∆3 ) = 16 · 128
3 = 9 , which is (14) (Lean L25).

6


Table 1: Exact all-m comparison between the 2D qutrit mod-3 sawtooth (d = 3, Theorem 2.2) and
the 3D ququart monotone family (d = 4, Theorem 2.3). For d = 3, boldface marks the simultaneous
area drops and Santaló-Mahler jumps at m = 6 and m = 9.
(m,3)

(m,4)

)
Qutrit 2D KL
⊂ ∆2 (M (∆2 ) = 27
Ququart 3D KL
4
m |V | |F |
Vol/Vol(∆2 )
Mc
Sym. |V | |F |
Vol/Vol(∆3 )
2
3
4
5
6
7
8
9

4
6
5
5
6
5
5
6

4
6
5
5
6
5
5
6

3/4 = 0.7500
135/16 = 8.438
5/6 ≈ 0.8333
135/16 = 8.438
15/16 = 0.9375
495/64 ≈ 7.734
24/25 = 0.9600
189/25 = 7.560
23/24 ≈ 0.9583 621/80 = 7.763
48/49 ≈ 0.9796
360/49 ≈ 7.347
63/64 ≈ 0.9844 1863/256 ≈ 7.277
53/54 ≈ 0.9815 477/64 = 7.453

Z2
C3
Z2
Z2
C3
Z2
Z2
C3

8
10
12
12
12
12
12
12

)
⊂ ∆3 (M (∆3 ) = 64
9
MSant = Mc

10
9/16 = 0.5625
32/3 ≈ 10.667
10
22/27 ≈ 0.8148
2464/243 ≈ 10.140
10 115/128 ≈ 0.8984
2300/243 ≈ 9.465
10 117/125 = 0.9360
676/75 ≈ 9.013
10 413/432 ≈ 0.9560 52864/6075 ≈ 8.702
10 332/343 ≈ 0.9679 100928/11907 ≈ 8.476
10 999/1024 ≈ 0.9756
407/49 ≈ 8.306
10 715/729 ≈ 0.9808 17875/2187 ≈ 8.173

Sym.
C4
V4
C4
V4
C4
V4
C4
V4

Note: all d = 4 entries follow from Theorem 2.3 (proved for all m). They were also recomputed by exact vertex
enumeration and triangulation for m = 2, . . . , 16 (C09).

Case m = 2 and cross-checks. For m = 2 (ε = 14 ) the caps touch, and we verify (a) to (d) directly.
The verifier (C02, C09) enumerates all deterministic compositions,
checks the ten inequalities on
10
them, enumerates the vertices of the H-polytope exactly (all 3 triples) and compares them with
the closed-form vertices. It also recomputes both volumes by exact facet triangulation, for every
m = 2, . . . , 16; all agree with (13).
(e). The cleared-denominator differences are (3m + 1)(m + 1)3 − (3m + 4)m3 = 6m3 + 12m2 +
6m + 1 > 0 and, with u = m − 2 ≥ 0, 8u4 + 58u3 + 136u2 + 110u + 16 > 0 (Lean L7, L8).

3

Inscribed 2D Qutrit Quantum Ellipse, Parabolic Polar Dual,
and Santaló-Mahler Ladder

We now analyze the 2D quantum geometry of (m, d) = (2, 3) inside ∆2 . Equip Alice and Bob with
the canonical discrete Fourier projective bases of [2] at phase offsets (α0 , α1 , β0 , β1 ) = (0, − 12 , 14 , − 14 ):
2πi j(a + αx )
1
(UAx )j,a = √ exp
,
3
3


1
2πi j(b + βy )
(UBy )j,b = √ exp −
,
3
3


(15)

for
1, 2}. Every exponent is an integer multiple of π/6, so all four matrices scaled by
√ j, a, b ∈ {0, √
2 3 lie in Z[i, 3] with U † U = 12I3 (Lean L9).
Theorem 3.1 (Inscribed qutrit ellipse E3 and Archimedes parabolic dual).
(a) Born-rule parametrization: For every t ∈ R ∪ {∞}, the Schmidt-diagonal state
|ψ(t)⟩ = √


√
1
|00⟩ + t 3 e−iπ/3 |11⟩ + e−2iπ/3 |22⟩
2 + 3t2

(16)

measured in the bases (15) produces
p(t) =

(t + 1)2 (t − 1)2
t2
,
,
2 + 3t2 2 + 3t2 2 + 3t2

!
(2,3)

∈ KQ

,

(17)

which traces the boundary of the ellipse
(

E3 :=

1
p ∈ ∆2 : 72 p2 −
6


2

5
1
with support function hE3 (x, y, 0) = 12
(x + y) + 12

7

)

+ 3(p0 − p1 ) ≤ 2 ,
2

(x + y)2 + 24(x − y)2 .

p

(18)


(b) Tangencies and special points: E3 is tangent to the three sides of ∆2 at p(0) = ( 12 , 12 , 0),
p(1) = ( 45 , 0, 15 ) and p(−1) = (0, 45 , 15 ); the last two beat the local edge limit p0 ≤ 34 at
1 2
p1 = 0. It passes through p(∞) = c, attains p( 23 ) = ( 56 , 30
, 15 ), and contains the maximally
√
√
√
√
5+ 11/3
entangled point p∗MES = p(1/ 3) = ( 4+29 3 , 4−29 3 , 19 ). Along (4, 2, 0) it attains
at
2
√

t∗ = −3+6 33 , which corresponds to I3 = 1 + 11/3, the value found by [3] and matched
numerically by the NPA bound [7]. Along w = (4, 3, 0), the MES-augmented hexagon HMES :=
√
(2,3)
conv(KL ∪{p∗MES , p̄∗MES }) (p̄ swaps p0 , p1 ) attains only the local value 72 (since (28+2 3)/9 <
p

7
2

√

35+ 73
7
. We do not claim
⇐⇒ 48 < 49), whereas |ψ( 13 )⟩ attains 76
21 > 2 and E3 attains
12
(2,3)

(2,3)

HMES = KQ,MES ; HMES is simply the convex body generated by KL

and these two MES

(2,3)
points, and HMES ⊆ KQ .
(2,3)

(c) Area and parabolic polar dual: B3 := conv(E3 ∪ {e2 }) ⊆ KQ
√


1
6
1
Vol2 (B3 ) = +
≈ 0.45391316
arccos −
3
36
5

(2,3)

contains KL

and HMES , and

90.7826% of Vol2 (∆2 ) ,


(19)

(B3 − c)◦ = (u0 , u1 ) ∈ R2 : u0 + u1 ≥ −3, (u0 − u1 )2 + (u0 + u1 ) ≤ 6 ,


Vol2 (B3 − c)◦ = 18.

(20)


Hence the barycentric polar areas form the arithmetic progression
Vol2 (∆2 − c)◦ =


45
27
(2,3)
< Vol2 (B3 − c)◦ = 18 < Vol2 (KL − c)◦ = .
2
2

(21)

Proof outline (details in Appendix A). In span{|j, j⟩}2j=0 the Bell operator for w under (15) is
conjugated by diag(1, e−iπ/3
, e−2iπ/3 ) to the real symmetric Toeplitz matrix T (w) with Tjj =
√
w0 +w1 +w2
, T01 = T12 = 63 (w0 − w1 ), T02 = 16 (w0 + w1 − 2w2 ). Evaluating ⟨ψ(t)|T (er )|ψ(t)⟩
3
√
gives (17). The underlying 36-term Born sums over Z[i, 3] are Lean L10 for all integers p, q
with t = p/q. L11 checks that the curve satisfies (18), and L12 checks the special rational points.
For (c), E3 is tangent to p1 = 0 at ( 45 , 0, 15 ) and to p0 = 0 at (0, 45 , 15 ), so B3 is the triangle
conv{e2 , ( 45 , 0, 51 ), (0, 45 , 51 )} plus an elliptical cap, which integrates to (19). Because c ∈ ∂E3 , the
√
polar condition hE3 −c (u) ≤ 1 becomes σ 2 + 24τ 2 ≤ 12 − σ (σ = u0 + u1 , τ = u0 − u1 ). Squaring,
the σ 2 terms cancel and leave σ ≤ 6 − τ 2 ; Lean L13 checks only this
polynomial cancellation.
R3
(9 − τ 2 ) dτ = 18.
Capping with σ ≥ −3 from e2 gives the parabolic segment of area 12 −3
Theorem 3.2 (Zero-float certified Santaló-Mahler ladder and fixed-barycenter reversal). The four
nested 2D qutrit bodies satisfy
MSant (∆2 ) =

27
(2,3)
= 6.75 < MSant (KL ) < MSant (HMES ) < MSant (B3 ),
4

(22)

with the disjoint rational brackets
(2,3)

MSant (KL

) ∈ [7.739108, 7.739347],

MSant (HMES ) ∈ [7.854039, 7.854546],

MSant (B3 ) ∈ [7.952845, 7.970877]
(analytic value of the last one ≈ 7.965030). Evaluating at the fixed barycenter c instead reverses the
quantum-versus-local order:
(2,3)

Mc (KL

135
= 8.4375 > 8.17314
16
√


6
1
≥ Mc (B3 ) = 6 +
arccos −
≈ 8.170437.
2
5

)=

8

(23)


p1

(m,3)

Mc (KL

)
m = 3 (C3 )

∆2
8.25

m = 6 jump
, 1)
(1
2 2

7.75
m = 9 jump

MSant (2)
7.25

c

B3

M (∆2 ) = 27
4

(5
, 1 )
6 30

(2,3)

KL

6.75

m
p0

e2

2

3

4

5

6

7

8

9

(4
, 0)
5

(a) 2D Simplex ∆2 & Ellipse E3

(b) Mod-3 Sawtooth (Mc blue, MSant orange)
(2,3)

Figure 1: (a) Nested 2D qutrit moment bodies inside ∆2 : classical polytope KL
(blue), MESaugmented hexagon HMES (dashed orange), and canonical Fourier-Schmidt quantum body B3 =
conv(E3 ∪ {e2 }) (teal) bounded by the inscribed rational ellipse E3 tangent to all three simplex
(m,3)
sides and passing through the barycenter c = ( 13 , 13 , 13 ). (b) Mod-3 sawtooth of Mc (KL ) and
(m,3)

MSant (KL ) across m = 2, . . . , 9, showing strict local maxima at every C3 -symmetric multiple
m = 3t (t ≥ 2).
Table 2: Exact 2D qutrit geometry in ∆2 (Theorems 3.1 and 3.2, certificates C03, C04, C08). Note
45
the exact arithmetic progression 27
2 , 18, 2 of barycenter-polar dual areas and the reversal between
Mc and MSant .
Body K ⊂ ∆2
∆2 (NS)
(2,3)
KL
HMES (hexagon)
B3 = conv(E3 , e2 )

Primal Area Vol2 (K) Dual Area Vol2 ((K − c)◦ ) Fixed-c Mc (K) Certified MSant (K) (Q)
1
= 0.500000
2
3
= 0.375000
8

27
= 13.500000
2
45
= 22.500000
2

27
= 6.750000
4
135
= 8.437500
16

≈ 0.429558

≈ 18.879057
18 (exact integer)

≈ 8.109657
≈ 8.170437

√
1
+ 366 arccos(− 15 )
3

27/4 = 6.750000
[7.739108, 7.739347]
[7.854039, 7.854546]
[7.952845, 7.970877]

Proof. Each body is symmetric under p0 ↔ p1 , so its Santaló point lies on z(s) = (s, s, 1 − 2s). For
a rational polygon P , f (s) := Vol2 ((P − z(s))◦ ) is a sum of terms ci /(ui (s)ui+1 (s)) with ci > 0
and affine ui > 0, each convex by the identity 2a2 + 2ab + 2b2 = (a + b)2 + a2 + b2 (Appendix A.3;
the identity is Lean L14). For convex f and rational s1 < s2 with f ′ (s1 ) < 0 < f ′ (s2 ), the
value of the two tangent lines at their intersection point is an exact lower bound for min f . If
Pin ⊆ K ⊆ Pout are p0 ↔ p1 symmetric rational polygons, then Vol(Pin ) mins Vol((Pout − z(s))◦ ) ≤
MSant (K) ≤ Vol(Pout )Vol((Pin − z(s0 ))◦ ) for any rational s0 . We use the 34-vertex inner polygon
{p(k/16)}16
k=−16 ∪ {e2 },√its 33-vertex outer tangent polygon, and inner and outer hexagons for HMES
built from 989/571 < 3 < 1351/780. All arithmetic is exact over Q (C04, C08).

4

Higher-Dimensional Polar Duals (d = 5, 6, 7) and Non-CGLMP
Facets of the Projections

For m = 2 (four cycle links) and d ≥ 5 we do not have closed-form proofs. The results of this
section are exact, computer-assisted statements. All input data are printed in Appendix A.5 (vertex
lists and facet lists, grouped into symmetry orbits) and Appendix A.6 (quantum witnesses), and
every claim can be rechecked with exact rational arithmetic from the printed data alone. Facet-list
completeness rests on the following criterion.
9


Lemma 4.1 (Completeness criterion). Let K ⊂ Rn be a full-dimensional polytope, c ∈ int(K),
and L a finite list of valid inequalities for K. Let Σ be a finite set of ordered (n − 1)-simplices
with vertices in vert(K), each contained in the tight set of some member of L, such that: (i)
det(v1 − c, . . . , vn − c) > 0 for every σ = (v1 , . . . , vn ) ∈ Σ; (ii) every (n − 2)-face (ridge) of
a simplex of Σ lies in exactly two simplices of Σ, whose opposite vertices lie on opposite sides
of the hyperplane spanned by c and the ridge; (iii) the barycenter of each simplex of Σ lies in
S
no other simplex of Σ. Then Σ = ∂K, every facet of K is defined by a member of L, and
P
Voln (K) = σ∈Σ det(v1 − c, . . . , vn − c)/n!.
Proof. Let N (y), for a direction y ∈ S n−1 not in the radial image of any ridge, be the number of
simplices of Σ whose cone from c contains y. By (i) every such cone is nondegenerate. N is locally
constant on the complement of the (finitely many) ridge images. By (ii), at a generic point of a
ridge image exactly one cone is left and exactly one other is entered, so N does not change across
a ridge image. Since the union of the pairwise intersections of ridge images and of the images
of lower-dimensional faces has codimension at least 2 in S n−1 , any two generic directions can be
joined by a path that crosses ridge images only at such generic points; N is therefore constant. By
S
S
(iii), N = 1. Hence every ray from c meets Σ ⊆ ∂K, and it meets ∂K only once, so Σ = ∂K
and the cones conv({c} ∪ σ) tile K, which gives the volume formula. Every facet of K is covered
by finitely many simplices, each lying in a hyperplane of L, so some hyperplane of L contains a
relatively open subset of the facet and therefore equals its supporting hyperplane.
(2,d)

The verifier checks (i) to (iii) for the stored triangulations of KL
(d = 5, 6, 7) and of the
polar bodies (d = 5, 6). As an independent second check for d = 5, 6 it enumerates the vertices of
|F | 
the printed H-representation by solving all d−1
linear systems exactly; the result is exactly the
printed vertex list, both for the primal and for the polar body (C05, C10). Each printed facet is also
checked directly: valid on every deterministic composition, and tight on d − 1 affinely independent
printed vertices.
Proposition 4.2 (Exact census and polar duals for m = 2; computer-assisted). With c = ( d1 , . . . , d1 )
and normalized volumes Vol/Vol(∆d−1 ):
5
• d = 3: |V | = 4, |F | = 4, 34 , Mc = 135
16 = 4 M (∆2 ) (Theorem 2.2).
9
3
• d = 4: |V | = 8, |F | = 10, 16
, Mc = 32
3 = 2 M (∆3 ) (Theorem 2.3).
25
484375
155
• d = 5: |V | = 11, |F | = 13, 32
, polar ratio 31
15 , Mc = 55296 = 96 M (∆4 ).
21
72149
72149
• d = 6: |V | = 18, |F | = 20, 32
, polar ratio 20614
6075 , Mc = 10000 = 32400 M (∆5 ).
217
• d = 7: |V | = 22, |F | = 31, 256
(primal only).

Here M (∆n ) = (n + 1)n+1 /(n!)2 , and the polar ratio is Vol((KL − c)◦ )/Vol((∆d−1 − c)◦ ). The
vertex and facet lists are those of Appendix A.5. Together with d = 2 ( 12 ) the normalized volumes
alternate:
1
3
9
25
21
217
<
>
<
>
<
.
(24)
2
4
16
32
32
256
Remark 4.3 (On the oscillation). Equation (24) is an observation on six values, not a theorem about
all d. For even d the parity lifts (7) cut ∆d−1 along all edges joining vertices of equal parity, and
no simplex vertex survives (Theorem 2.1(a)). This is consistent with the smaller even-d volumes,
but we do not claim it explains the pattern.
(2,5)

(2,6)

Theorem 4.4 (Non-CGLMP facets of the symmetrized projections KL and KL ). All statements
(2,d)
concern facets of the cyclic-symmetric projection KL ⊂ ∆d−1 . Each such facet is a valid Bell
inequality for the full (2, 2, d) scenario (by composing with the averaging map (4)). We make no
claim that it is a facet of the full (2, 2, d) local polytope. Orbits are taken under the group G2,d of
Lemma 1.2.
10


(2,5)

(a) d = 5, |G2,5 | = 4. The 13 facets of KL
are the 5 positivity facets (orbits of sizes 4 + 1), one
orbit of 4 CGLMP-I5 facets (containing (4, 3, 2, 1, 0) · p ≤ 3), and one orbit of 4 broken-slope
facets (sorted weights (0, 4, 6, 8, 12), step profile (4, 2, 2, 4)), containing
(5)

FBS :

12p0 + 4p1 + 6p2 + 8p3 ≤ 9.

(25)
(2,6)

are 6 positivity
(b) d = 6, G2,6 = {r, r + 3, 5r + 1, 5r + 4} of order 4. The 20 facets of KL
facets (orbits 4 + 2), 2 parity lifts (7), 2 lifts of the qutrit inequality through r 7→ r mod 3, 4
CGLMP-I6 facets (one orbit, containing (20, 16, 12, 8, 4, 0) · p ≤ 15), and six mixed-modulus
facets. The latter form two orbits: the orbit O1 of
(6)

|O1 | = 4,

(26)

(6)

|O2 | = 2,

(27)

FMM1 : 8p0 + 4p1 + 12p2 + 8p3 + 4p4 ≤ 9,
and the orbit O2 of
FMM2 : 4p0 + 8p1 + 12p2 + 8p3 + 4p4 ≤ 9,
(6)

since FMM2 is fixed by r 7→ 4 − r (stabilizer of order 2). A six-element orbit is impossible
because |G2,6 | = 4.
(c) Local bounds. Exhaustive enumeration of all 54 = 625 (resp. 64 = 1296) deterministic
(5)
(6)
(6)
strategies gives the tight local bound 9 for FBS , FMM1 and FMM2 (Lean L15 to L17).
(d) Exact quantum violations. With the explicit Gaussian-rational Cayley unitaries and Schmidtdiagonal states of Appendix A.6, the exact rational values (all digits printed there) satisfy
(5)

FBS ≥ 10.245311 (maximally entangled state),
(6)

FMM1 ≥ 9.747415 (maximally entangled state),

(5)

FBS ≥ 10.256482 (general state),
(6)

FMM1 ≥ 9.767967 (general state),

(6)

FMM2 ≥ 9.567143 (general state).
(6)

For FMM2 the printed maximally entangled witness gives only 8.960416 < 9. Hence every listed
non-CGLMP facet of the projection is violated by quantum mechanics with two-qudit states
and projective measurements.
Proof. (a) and (b): the facet lists are those of Appendix A.5, complete by Lemma 4.1. The orbit
decomposition is a finite computation with the group of Lemma 1.2. For (2, 6) the group is Lean
(6)
(6)
L27, and the images of FMM1 and FMM2 under its four elements are Lean L28: four distinct images
for MM1, two for MM2, and the two sets are disjoint. (c) is Lean L15 to L17. (d): for each witness
the verifier rebuilds U = (I + iH)(I − iH)−1 over Q(i), checks U † U = I, evaluates the Born rule
P
(2,d)
exactly, checks r pr = 1, and compares w · p with 9 (C06, C07, C10). Since KL
is the image of
(2,d)
the local polytope, any p ∈
/ KL
comes from a nonlocal behavior.

5

Scope Boundary and Verification Ledger

Table 4 lists, for each result, where it is proved, which exact computations check it, and what the
Lean statements (printed verbatim in Appendix B) do and do not cover.
(i) Lean. The Lean 4.36.0 file uses only the core library (no Mathlib).
√ It contains 28 main
statements, L1 to L28, about Z, N, finite types and the ring Z[i, 3]. They check integer
identities and inequalities, finite enumerations, modular arithmetic, the cyclotomic Born sums
and the all-m incidence table of Theorem 2.3. They do not formalize convex hulls, membership
in KL , volumes, polar bodies, Santaló points or quantum sets; those steps are proved in the
text. lake build runs with warnings as errors. There is no sorry and no native_decide.
#print axioms reports only propext, Quot.sound and, for L21 to L26, Classical.choice.
11


Table 3: Census (m = 2, Proposition 4.2) and quantum values of the CGLMP and non-CGLMP
facets. “Exact witness” values are floors (6 decimals) of exact rationals printed in Appendix A.6.
The last column reports floating-point optimization over Fourier-type measurements and is not
certified.
Dim |V | |F | Vol/Vol(∆)

Setting / Facet
d = 3, (4, 2, 0) · p ≤ 3
d = 4, (12, 8, 4, 0) · p ≤ 9
(5)
d = 5, FBS ≤ 9
(6)
d = 6, FMM1 ≤ 9
(6)
d = 6, FMM2 ≤ 9
d = 7 (primal only)
†

2
3
4
5
5
6

4
8
11
18
18
22

4
10
13
20
20
31

3/4
9/16
25/32
21/32
21/32
217/256

Exact Mc

Exact witness (MES / general) Numerical (MES / general)

135/16
3.436467† / 38/11 ≈ 3.454545
32/3
10.269628 / 10.371343
484375/55296
10.245311 / 10.256482
72149/10000
9.747415 / 9.767967
72149/10000
8.960416 / 9.567143
n/a
n/a

3.436467 / 3.457427‡
10.344365 / 10.459047
10.291779 / 10.314485
9.809872 / 9.850957
9.382681 / 9.609103
n/a

√
√
√
The d = 3 MES value is (24 + 4 3)/9, an element of Q( 3), attained at p∗MES with the Z[i, 3] Fourier bases. The
exact rational general-state witness is t = 12 in (16): (4, 2, 0) · p( 12 ) = 38
> 3 (Lean L10). ‡ The optimum
11
√
√
√
5+ 11/3
= 15+6 33 ≈ 3.457427 along E3 is irrational: it needs 33 and is attained at the irrational t∗ of
2
√
Theorem 3.1(b). It is an analytic value, not an exact Q(i, 3) witness.

(ii) Exact verifier. scripts/verify_zero_float.py and scripts/v2_structures.py use only
the Python standard library with fractions. An AST audit reports (0, 0, 0) float literals,
forbidden imports and float calls. They produce ten SHA-256-sealed certificates C01 to C10,
and tests/test_suite.py runs under pytest -W error.
(2,3)

(iii) Open. Whether KQ

= B3 in all directions (numerical U (3) and dloc = 4 searches agree with
(2,3)
−6
B3 to 10 in 12 tested directions), whether KQ,MES is related to HMES , the maximal quantum
(5)
(6)
(6)
values of FBS , FMM1 and FMM2 , the d = 7 polar body, closed forms for d ≥ 5, and whether
the projection facets of Theorem 4.4 are facets of the full local polytope.

A

Technical Proofs and Data

A.1

Fourier Toeplitz reduction and the ellipse E3

For d = 3 and the bases (15) with (α0 , α1 , β0 , β1 ) = (0, − 12 , 14 , − 14 ), consider the Schmidt-diagonal
basis |j, j⟩. For each link, summing over a, b ∈ Z3 with fixed difference r gives
⟨j, j|

X

1
2πi(j − j ′ )(r + αx − βy )
exp
.
3
3


PAx ,a ⊗ PBy ,b |j ′ , j ′ ⟩ =

a−b≡r


Averaging the four links d0 = A0 − B0 , d1 = B0 − A1 , d2 = A1 − B1 , d3 = B1 − A0 − 1 produces
α0 − β0 = α1 − β1 = − 14 and α1 − β0 = α0 − β1 − 1 = − 34 . Write ℓ := j − j ′ . Factoring e−iπℓ/3 out

of e2πiℓ(r−1/4)/3 + e2πiℓ(−r−3/4)/3 = 2e−iπℓ/3 cos 2πℓ(r+1/4)
conjugates the Bell operator B(w) by
3
−iπ/3
−2iπ/3
D = diag(1, e
,e
) to




a b c


T (w) =  b a b  ,
c b a

w0 + w1 + w2
a=
,
3

√
b=

3
(w0 − w1 ),
6

c=

w0 + w1 − 2w2
.
6
√

2

2

Its symmetric sector span{ √12 (1, 0, 1), (0, 1, 0)} has largest eigenvalue λ+ (w) = a + c+ c2 +8b .
5
1
Setting w = (x, y, 0) gives hE3 (x, y, 0) = 12
(x + y) + 12
(x + y)2 + 24(x − y)2 , the support function
of the ellipse 36(s − 56 )2 + 32 (p0 − p1 )2 ≤ 1 with s = p0 + p1 = 1 − p2 , i.e. (18). Evaluating
√
√
⟨ψ(t)|B(er )|ψ(t)⟩ on D(1, t 3, 1)⊤ / 2 + 3t2 gives (17).

p

12


Table 4: Scope ledger. “Text” means a complete written proof in this paper; Lean statement
numbers refer to Appendix B.
Result

Proof

Exact verifier

Lean statements and their role

Thm. 2.1 (vertices, parity
lift, CGLMP bound)

Text, all m, d

C01, C08

Thm. 2.2 (d = 3
sawtooth)

Text, all m

C01 (m ≤ 9)

Thm. 2.3 (d = 4, all m)

Text, all m ≥ 3;
m = 2 by exact
computation

C02, C09 (m ≤ 16)

Thm. 3.1 (ellipse,
parabola)

Text

C03

Thm. 3.2 (Santaló ladder)

Text + exact
bracketing
Computerassisted, data
printed
Computerassisted, data
printed

C04, C08

L1 to L3: 2mr ̸≡ d − 1 cases; L18: parity
count on step lists; L19: CGLMP list
inequality; L20: two cases of (d).
Convex-hull step in text only.
L4 to L6: cleared-denominator identities
and positivity of the drop and jump
polynomials.
L21, L22: membership and full incidence
table for all m ≥ 4 (each parity); L23 to
L25: volume and Mahler bookkeeping
identities; L26: the group Gm,4 ; L7, L8:
monotonicity polynomials.
√
L9: Fourier unitarity in Z[i, 3]; L10:
Born sums for all t ∈ Q; L11: ellipse
equation of the curve; L12: special points;
L13: the polynomial cancellation in the
polar computation (the polar body and
the area are in text).
L14: the sum-of-squares identity only.

C05, C10

none.

C06, C07, C10

L15 to L17: exhaustive local bounds; L27:
G2,6 ; L28: the 4 + 2 orbit split.

Prop. 4.2 (d = 5, 6, 7)

Thm. 4.4 (projection
facets, orbits, witnesses)

A.2

Archimedes parabolic polar dual

√
1
1
Translating E3 by c subtracts 13 (u0 + u1 ) from hE3 (u0 , u1 , 0), so hE3 −c (u) = 12
σ 2 + 24τ 2 with
σ + 12
2
2
σ = u0 + u1 , τ = u0 − u1 . For σ ≤ 12 the condition hE3 −c ≤ 1 squares to σ + 24τ ≤ 144 − 24σ + σ 2 ,
i.e. σ ≤ 6 − τ 2 . Intersecting with σ ≥ −3 (from e2 − c = (− 13 , − 13 )) gives the parabolic segment
R3
with chord endpoints τ = ±3. With | det ∂(u0 , u1 )/∂(σ, τ )| = 12 , its area is 12 −3
(9 − τ 2 ) dτ = 18.

A.3

Sum-of-squares convexity of 2D polar areas

Let P ⊂ R2 be a convex polygon with edges ⟨ni , x⟩ ≤ ri in counterclockwise order. Along a line
z(s) the slack of edge i is ui (s) = ri − µi s > 0. By the shoelace formula on the polar vertices
P
ni /ui (s), Vol2 ((P − z(s))◦ ) = 12 i ui (s)ucii+1 (s) with ci = det(ni , ni+1 ) > 0, and
d2
ds2

A.4


1
uv


=

2(µ1 v)2 + 2(µ1 v)(µ2 u) + 2(µ2 u)2
(µ1 v + µ2 u)2 + (µ1 v)2 + (µ2 u)2
=
≥ 0.
u3 v 3
u3 v 3

Cayley construction

Given H ∈ Hermd (Q(i)), the matrix I − iH is invertible (the eigenvalues of H are real), and
U := (I + iH)(I − iH)−1 satisfies U † U = I exactly over Q(i). The matrices H of Appendix A.6
were obtained by rounding the Cayley preimage of numerically optimized unitaries; the rounding is
irrelevant for correctness, since only the printed exact data are used.

A.5

Vertex and facet lists for Proposition 4.2 and Theorem 4.4

Vertices are listed as integer count vectors c with p = c/4 (so r cr = 4 and r rcr ≡ d − 1
(mod d)). Facets are written in the canonical form w · p ≤ b on ∆d−1 with w ∈ Zd≥0 , minr wr = 0
P

13

P


and gcd(w, b) = 1; positivity facets pr ≥ 0 appear as s̸=r ps ≤ 1. Facets are grouped into orbits
of the affine symmetry group G2,d of Lemma 1.2. Every listed facet is valid on all deterministic
compositions and tight on d − 1 affinely independent listed vertices; completeness of each list is
established by Lemma 4.1.
P

d = 5, |G2,5 | = 4. Vertices (11): (0, 0, 0, 2, 2), (0, 0, 1, 0, 3), (0, 0, 3, 1, 0), (0, 1, 1, 2, 0), (0, 1, 2, 0, 1),
(0, 4, 0, 0, 0), (1, 0, 0, 3, 0), (1, 1, 0, 0, 2), (2, 0, 2, 0, 0), (2, 1, 0, 1, 0), (3, 0, 0, 0, 1).
Size

Type

Members w · p ≤ b

4

positivity

4

CGLMP-I5

4

non-CGLMP

1

positivity

(0, 1, 1, 1, 1) · p ≤ 1; (1, 1, 0, 1, 1) · p ≤ 1; (1, 1, 1, 0, 1) · p ≤ 1;
(1, 1, 1, 1, 0) · p ≤ 1
(0, 3, 1, 4, 2) · p ≤ 3; (1, 3, 0, 2, 4) · p ≤ 3; (2, 3, 4, 0, 1) · p ≤ 3;
(4, 3, 2, 1, 0) · p ≤ 3
(0, 4, 8, 12, 6) · p ≤ 9; (6, 4, 12, 0, 8) · p ≤ 9; (8, 4, 0, 6, 12) · p ≤ 9;
(12, 4, 6, 8, 0) · p ≤ 9
(1, 0, 1, 1, 1) · p ≤ 1

d = 6, |G2,6 | = 4. Vertices (18): (0, 0, 0, 0, 3, 1), (0, 0, 0, 1, 1, 2), (0, 0, 1, 0, 0, 3), (0, 0, 1, 3, 0, 0),
(0, 0, 2, 1, 1, 0), (0, 0, 3, 0, 0, 1), (0, 1, 0, 2, 1, 0), (0, 1, 1, 0, 2, 0), (0, 2, 0, 0, 1, 1), (0, 3, 1, 0, 0, 0),
(1, 0, 0, 1, 2, 0), (1, 0, 0, 2, 0, 1), (1, 1, 0, 0, 0, 2), (1, 1, 2, 0, 0, 0), (1, 2, 0, 1, 0, 0), (2, 0, 1, 1, 0, 0),
(2, 1, 0, 0, 1, 0), (3, 0, 0, 0, 0, 1).
Size

Type

Members w · p ≤ b

4

positivity

2
2
2
4

lift from Z2 (CHSH)
positivity
lift from Z3 (I3 )
non-CGLMP

2
4

non-CGLMP
CGLMP-I6

(0, 1, 1, 1, 1, 1) · p ≤ 1; (1, 0, 1, 1, 1, 1) · p ≤ 1; (1, 1, 1, 0, 1, 1) · p ≤ 1;
(1, 1, 1, 1, 0, 1) · p ≤ 1
(0, 4, 0, 4, 0, 4) · p ≤ 3; (4, 0, 4, 0, 4, 0) · p ≤ 3
(1, 1, 0, 1, 1, 1) · p ≤ 1; (1, 1, 1, 1, 1, 0) · p ≤ 1
(2, 4, 0, 2, 4, 0) · p ≤ 3; (4, 2, 0, 4, 2, 0) · p ≤ 3
(4, 8, 0, 4, 8, 12) · p ≤ 9; (4, 8, 12, 4, 8, 0) · p ≤ 9; (8, 4, 0, 8, 4, 12) · p ≤ 9;
(8, 4, 12, 8, 4, 0) · p ≤ 9
(4, 8, 12, 8, 4, 0) · p ≤ 9; (8, 4, 0, 4, 8, 12) · p ≤ 9
(4, 8, 12, 16, 20, 0) · p ≤ 15; (8, 4, 0, 20, 16, 12) · p ≤ 15;
(16, 20, 0, 4, 8, 12) · p ≤ 15; (20, 16, 12, 8, 4, 0) · p ≤ 15

d = 7, |G2,7 | = 6. Vertices (22): (0, 0, 0, 0, 0, 4, 0), (0, 0, 0, 0, 2, 0, 2), (0, 0, 0, 1, 0, 1, 2),
(0, 0, 0, 3, 1, 0, 0), (0, 0, 1, 0, 0, 0, 3), (0, 0, 1, 1, 2, 0, 0), (0, 0, 1, 2, 0, 1, 0), (0, 0, 2, 0, 1, 1, 0),
(0, 0, 2, 1, 0, 0, 1), (0, 1, 0, 0, 3, 0, 0), (0, 1, 0, 2, 0, 0, 1), (0, 2, 0, 0, 0, 1, 1), (0, 2, 2, 0, 0, 0, 0),
(0, 3, 0, 1, 0, 0, 0), (1, 0, 0, 0, 2, 1, 0), (1, 0, 3, 0, 0, 0, 0), (1, 1, 0, 0, 0, 0, 2), (1, 2, 0, 0, 1, 0, 0),
(2, 0, 0, 2, 0, 0, 0), (2, 0, 1, 0, 1, 0, 0), (2, 1, 0, 0, 0, 1, 0), (3, 0, 0, 0, 0, 0, 1).
Size

Type

Members w · p ≤ b

6

positivity

6

non-CGLMP

6

non-CGLMP

6

CGLMP-I7

6

non-CGLMP

1

positivity

(0, 1, 1, 1, 1, 1, 1) · p ≤ 1; (1, 0, 1, 1, 1, 1, 1) · p ≤ 1; (1, 1, 0, 1, 1, 1, 1) · p ≤ 1;
(1, 1, 1, 0, 1, 1, 1) · p ≤ 1; (1, 1, 1, 1, 0, 1, 1) · p ≤ 1; (1, 1, 1, 1, 1, 1, 0) · p ≤ 1
(0, 4, 8, 5, 2, 6, 3) · p ≤ 6; (2, 0, 5, 3, 8, 6, 4) · p ≤ 6; (3, 5, 0, 2, 4, 6, 8) · p ≤ 6;
(4, 3, 2, 8, 0, 6, 5) · p ≤ 6; (5, 8, 4, 0, 3, 6, 2) · p ≤ 6; (8, 2, 3, 4, 5, 6, 0) · p ≤ 6
(0, 6, 12, 4, 3, 9, 8) · p ≤ 9; (3, 0, 4, 8, 12, 9, 6) · p ≤ 9; (4, 12, 6, 0, 8, 9, 3) · p ≤ 9;
(6, 8, 3, 12, 0, 9, 4) · p ≤ 9; (8, 4, 0, 3, 6, 9, 12) · p ≤ 9; (12, 3, 8, 6, 4, 9, 0) · p ≤ 9
(0, 6, 12, 4, 10, 2, 8) · p ≤ 9; (4, 12, 6, 0, 8, 2, 10) · p ≤ 9;
(6, 8, 10, 12, 0, 2, 4) · p ≤ 9; (8, 4, 0, 10, 6, 2, 12) · p ≤ 9;
(10, 0, 4, 8, 12, 2, 6) · p ≤ 9; (12, 10, 8, 6, 4, 2, 0) · p ≤ 9
(0, 10, 20, 16, 12, 8, 4) · p ≤ 15; (4, 16, 0, 12, 10, 8, 20) · p ≤ 15;
(10, 4, 12, 20, 0, 8, 16) · p ≤ 15; (12, 0, 16, 4, 20, 8, 10) · p ≤ 15;
(16, 20, 10, 0, 4, 8, 12) · p ≤ 15; (20, 12, 4, 10, 16, 8, 0) · p ≤ 15
(1, 1, 1, 1, 1, 0, 1) · p ≤ 1

14


A.6

Exact Cayley witnesses

Each witness consists of four Hermitian matrices HA0 , HA1 , HB0 , HB1 ∈ Hermd (Q(i)), the unitaries
P
UX = (I + iHX )(I − iHX )−1 , and a Schmidt-diagonal state |ψ⟩ ∝ j ψj |j, j⟩ with ψj ∈ Q(i).
Outcome a of Ax is the projector onto column a of UAx (similarly for Bob), so
Pr(a, b | x, y) =

j (UAx )ja (UBy )jb ψj
P
2
j |ψj |

P

2

,

pr =

1 X
Pr(dj ≡ r),
4 links

with the four links d0 = A0 − B0 , d1 = B0 − A1 , d2 = A1 − B1 , d3 = B1 − A0 − 1. All quantities
P
†
lie in Q; the verifier recomputes UX
UX = I, r pr = 1 and the values below exactly. For the
maximally entangled witnesses every |ψj | = 1.
d = 4, CGLMP-I4 : (12, 8, 4, 0) · p ≤ 9.




−1/2 −1/2 −1/2 −1/2
−1/2 0
1/2
0 

HA0 = 
−1/2 1/2 −1/2 1/2 
−1/2
0
1/2
0













1/5
−2/5 − 1/5 i −3/10 − 3/10 i −1/5 − 2/5 i
 −2/5 + 1/5 i
2/5
3/5 + 3/10 i 1/10 + 1/10 i

HA1 = 
−3/10 + 3/10 i 3/5 − 3/10 i
−1/2
7/10 + 3/10 i
−1/5 + 2/5 i 1/10 − 1/10 i 7/10 − 3/10 i
−2/5
7/10
3/5 + 1/10 i
3/5 + 1/5 i
1/2 + 2/5 i
3/5 − 1/10 i

1/10
−2/5
−
1/10
i
0

H B0 = 
 3/5 − 1/5 i −2/5 + 1/10 i
3/10
−2/5 − 1/10 i
1/2 − 2/5 i
0
−2/5 + 1/10 i
−3/10
1/10
2/5 − 1/10 i
2/5 − 1/5 i
2/5 − 3/10 i
2/5 + 1/10 i

−1/5
−3/5
+
1/10
i
−1/10

H B1 = 
 2/5 + 1/5 i −3/5 − 1/10 i
1/2
−3/5 + 1/10 i
2/5 + 3/10 i
−1/10
−3/5 − 1/10 i
1/5
33
544
207
224
465
+ 368
ψ MES = (−1, − 593
593 i, − 545 + 545 i, 305 + 305 i). Moment vector (truncated to 6 decimals)
p = (0.812733, 0.047175, 0.034855, 0.105235); exact value w · p = N/D with > 9 (violation),
⌊106 w · p⌋ = 10269628:

N = 463 92076 54482 27458 42475 16745 88947
D = 45 17405 72643 64439 72497 61392 55173
9
5
7
7
ψ gen = (− 16
, − 16
+ 14 i, 16
i, 38 + 16
i). Moment vector (truncated to 6 decimals) p = (0.773153,
0.107688, 0.057998, 0.061159); exact value w · p = N/D with > 9 (violation),
⌊106 w · p⌋ = 10371343:

N = 380 24459 98380 46723 34571 86717
D = 36 66300 43255 35064 32516 41248
(5)

d = 5, FBS : (12, 4, 6, 8, 0) · p ≤ 9.




5/3
2/3
2/3
2/3
2/3
2/3 −1/3 −11/12 −1/6

7/4



H A0 = 
2/3
−11/12
5/6
7/12
−1/6


2/3 −1/6
7/12
5/6
−11/12
2/3
7/4
−1/6 −11/12 −1/3





1/12
7/6 + 1/3 i 7/12 + 5/12 i 1/4 + 5/12 i 1/12 + 1/4 i
 7/6 − 1/3 i
1/3
−1/3 − 1/12 i −2/3 − 1/2 i −1/2 − 3/4 i



HA1 = 7/12 − 5/12 i −1/3 + 1/12 i
−1/2
1/12
−1/3 − 1/4 i

 1/4 − 5/12 i −2/3 + 1/2 i
1/12
−7/12
1/6 + 1/12 i 
1/12 − 1/4 i −1/2 + 3/4 i −1/3 + 1/4 i 1/6 − 1/12 i
1/4

15










0
7/12 + 1/12 i 7/12 + 1/6 i 7/12 + 1/4 i 7/12 + 5/12 i

7/12 − 1/12 i
0
−3/4 − 1/12 i
0
−1/12



H B0 = 
7/12
−
1/6
i
−3/4
+
1/12
i
1
−5/4
−
1/6
i
−1/12


 7/12 − 1/4 i
0
−5/4 + 1/6 i
3/4
−3/4 − 1/12 i
7/12 − 5/12 i
−1/12
−1/12
−3/4 + 1/12 i
−2/3
1/6
−11/12 + 1/6 i −2/3 + 1/4 i −1/2 + 1/4 i −1/3 + 1/4 i
−11/12 − 1/6 i
−1/2
1/3 − 1/12 i 5/6 − 1/4 i
1 − 1/2 i 


H B1 = 
−2/3
−
1/4
i
1/3
+
1/12
i
1/2
1/12
7/12
− 1/6 i 


 −1/2 − 1/4 i
5/6 + 1/4 i
1/12
5/12
−1/12 
−1/3 − 1/4 i
1 + 1/2 i
7/12 + 1/6 i
−1/12
−7/12
2769
273
736
7
24
231
160
ψ MES = (−1, − 3281
+ 1760
3281 i, − 785 + 785 i, 25 + 25 i, 281 + 281 i). Moment vector (truncated to 6
decimals) p = (0.811276, 0.041830, 0.021646, 0.026598, 0.098647); exact value w · p = N/D with
> 9 (violation), ⌊106 w · p⌋ = 10245311:

N = 77498 39970 98394 19686 33002 19183 75305 89317 91307 32183 99681
D = 7564 27946 03681 76881 74407 15037 41735 08318 77410 06822 03125
7
7
5
ψ gen = (− 16
, − 83 + 14 i, − 18 + 38 i, 18 + 16
i, 38 + 16
i). Moment vector (truncated to 6 decimals)
p = (0.801401, 0.058330, 0.017394, 0.037746, 0.085126); exact value w · p = N/D with > 9
(violation), ⌊106 w · p⌋ = 10256482:

N = 1 45788 31127 56676 85337 43295 98068 16145 12472 82164
D = 14214 26038 06212 93062 79488 60971 39455 40373 67025
(6)

d = 6, FMM1 : (8, 4, 12, 8, 4, 0) · p ≤ 9.




5/3 7/12 7/12 7/12 7/12 7/12
7/12 −1/6 −3/4 −7/12 1/6 7/4 


7/12 −3/4 1/4 7/12 1/4 1/6 
HA0 = 

7/12 −7/12 7/12 5/12 7/12 −7/12
7/12 1/6 1/4 7/12 1/4 −3/4 
7/12 7/4
1/6 −7/12 −3/4 −1/6











−1/4 + 1/6 i 1/6 − 5/6 i −1/4 − 7/12 i −1/3 − 1/6 i
1/12
5/12
−1/6 + 1/6 i −1/6 + 1/2 i
1/4 + 7/12 i
1/2 + 1/4 i 

−1/6 − 1/6 i
−3/4
1/12
1/6 − 3/4 i
−1/3 − 3/4 i 

−1/6 − 1/2 i
1/12
1/2
1/12 − 1/12 i
1/6 − 7/12 i 
1/4 − 7/12 i 1/6 + 3/4 i 1/12 + 1/12 i
1/2
−1/12 + 1/12 i
1/2 − 1/4 i −1/3 + 3/4 i 1/6 + 7/12 i −1/12 − 1/12 i
−1/2

−2/3
−5/12 + 1/3 i
0
−5/12 − 1/2 i −4/3 − 1/12 i 1/12 − 1/12 i
−5/12 − 1/3 i

3/4
5/12 − 1/3 i
1/4 i
5/12 + 1/2 i
−5/12


0
5/12 + 1/3 i
1/12
0
i
−1/3 − 5/12 i

H A1 = 

−1/4 i
0
−5/12
−5/12 + 5/12 i
−1/2 i
−5/12 + 1/2 i

−4/3 + 1/12 i 5/12 − 1/2 i
−i
−5/12 − 5/12 i
5/12
1/3 − 1/4 i 
1/12 + 1/12 i
−5/12
−1/3 + 5/12 i
1/2 i
1/3 + 1/4 i
1/6
1/2
1/4 + 1/6 i
−1/12 − 1/4 i 1/4 − 2/3 i
5/6 − 7/12 i
−1/4
 1/4 − 1/6 i
−11/12
−1/4 − 1/6 i
1/6 + 1/2 i −1/3 + 11/12 i 1/2 − 1/3 i 


1/6
1/6 + 1/6 i
1/3 + 11/12 i
1/6 − 7/12 i 
−1/12 + 1/4 i −1/4 + 1/6 i
HB0 = 

1/6 − 1/2 i
1/6 − 1/6 i
5/12
1/4 + 1/6 i
−1/6 − 5/12 i
 1/4 + 2/3 i
 5/6 + 7/12 i −1/3 − 11/12 i 1/3 − 11/12 i 1/4 − 1/6 i
−3/4
−1/6 − 1/12 i
−1/4
1/2 + 1/3 i
1/6 + 7/12 i −1/6 + 5/12 i −1/6 + 1/12 i
1/6
0
 −1/4 − 1/6 i

 1/6 + 5/6 i
H B1 = 
−1/4 + 7/12 i
 −1/3 + 1/6 i
1/12



121545
11168
31
480
255
32
33
544
33
− 544
ψ MES = (1, − 545
545 i, − 122057 + 122057 i, 481 + 481 i, 257 + 257 i, − 545 − 545 i). Moment vector
(truncated to 6 decimals) p = (0.204572, 0.075550, 0.615777, 0.040427, 0.023970, 0.039701); exact
value w · p = N/D with > 9 (violation), ⌊106 w · p⌋ = 9747415:

N = 45 70018 42177 61427 67098 40651 42895 79364 44348 02143 12891 28088 37947 01921 22678
D = 4 68844 13535 25660 50963 16470 26685 05494 74576 50340 53232 77716 78477 52346 40625

16


7
7
1
7
1
7
ψ gen = ( 16
, − 16
i, − 83 + 16
i, 38 i, 16
+ 16
i, − 16
i). Moment vector (truncated to 6 decimals)
p = (0.213148, 0.068211, 0.604153, 0.054742, 0.025538, 0.034205); exact value w · p = N/D with
> 9 (violation), ⌊106 w · p⌋ = 9767967:

N = 27846 15934 03906 40197 58808 27259 34801 55234 47663 71325 55297 54038
D = 2850 76290 43566 14339 46552 92751 81578 06671 49261 07480 78855 78125
(6)

d = 6, FMM2 : (4, 8, 12, 8, 4, 0) · p ≤ 9.




5/3 7/12 7/12 7/12 7/12 7/12
7/12 −1/6 −3/4 −7/12 1/6 7/4 


7/12 −3/4 1/4 7/12 1/4 1/6 
HA0 = 

7/12 −7/12 7/12 5/12 7/12 −7/12
7/12 1/6 1/4 7/12 1/4 −3/4 
7/12 7/4
1/6 −7/12 −3/4 −1/6



−1/6
−1/3 − 1/12 i −1/4 − 1/6 i
−1/3 + 1/12 i
−1/6
5/12 + 1/12 i

7/12
 −1/4 + 1/6 i 5/12 − 1/12 i
HA1 = 
 −1/6 + 1/6 i 7/12 − 1/3 i −5/6 + 1/4 i
 −1/6 + 1/3 i 1/3 − 1/3 i −3/4 + 5/12 i
−1/12 + 1/2 i −1/4 + 1/2 i
1−i



−1/6 − 1/6 i −1/6 − 1/3 i −1/12 − 1/2 i
7/12 + 1/3 i
1/3 + 1/3 i
−1/4 − 1/2 i 

−5/6 − 1/4 i −3/4 − 5/12 i
1+i


1/12
1/6 + 1/12 i
1/3 + 1/6 i 
1/6 − 1/12 i
1
−3/4 − 1/6 i 
1/3 − 1/6 i −3/4 + 1/6 i
−2/3





−1/12
1/2 + 1/12 i
1/2 + 1/6 i
1/2 + 1/4 i
1/2 + 1/4 i
1/2 + 5/12 i
1/2 − 1/12 i
1/6
−7/12 − 1/12 i −7/12 − 1/6 i
5/12 + 1/6 i
−1/12 − 1/12 i


1/12
1 + 1/6 i
−19/12 − 5/12 i 1/6 + 1/12 i 
 1/2 − 1/6 i −7/12 + 1/12 i
HB0 = 

1 − 1/6 i
−3/2
5/12 + 1/12 i −5/12 − 1/12 i
 1/2 − 1/4 i −7/12 + 1/6 i
 1/2 − 1/4 i 5/12 − 1/6 i −19/12 + 5/12 i 5/12 − 1/12 i
1/3
−3/4 − 1/12 i 
1/2 − 5/12 i −1/12 + 1/12 i
1/6 − 1/12 i
−5/12 + 1/12 i −3/4 + 1/12 i
−1/2





2/3
1/3 − 1/12 i
1/3 − 1/12 i
1/3 − 1/6 i
1/3 − 1/6 i
1/3 − 1/4 i
1/3 + 1/12 i
1/2
−1/12
−2/3 + 1/6 i −7/12 + 1/4 i
7/12 − 1/3 i 


−1/12
−3/4
3/4 − 1/12 i
1 − 1/4 i
−13/12 + 5/12 i
1/3 + 1/12 i
HB1 = 

3/4 + 1/12 i
1/4
1/6
−1/2 + 1/6 i 
 1/3 + 1/6 i −2/3 − 1/6 i
 1/3 + 1/6 i −7/12 − 1/4 i
1 + 1/4 i
1/6
−1
1/2 − 1/12 i 
1/3 + 1/4 i 7/12 + 1/3 i −13/12 − 5/12 i −1/2 − 1/6 i 1/2 + 1/12 i
3/4
15
8
864
31
480
705
992
15
8
ψ MES = (−1, 17
− 17
i, − 473
985 + 985 i, 481 + 481 i, − 1217 − 1217 i, 17 + 17 i). Moment vector
(truncated to 6 decimals) p = (0.083609, 0.005473, 0.549479, 0.139853, 0.217402, 0.004181); exact
value w · p = N/D with < 9 (no violation), ⌊106 w · p⌋ = 8960416:

N = 14 12937 57846 29163 61527 19288 63771 37173 39315 19322 24714 84489 85185 78181
D = 1 57686 59545 89763 68416 97335 85420 86143 68510 07597 19165 85915 60543 88125
3
3
3
7
ψ gen = (− 12 , 83 − 16
i, − 18 + 16
i, 16
i, − 14 − 38 i, 16
+ 41 i). Moment vector (truncated to 6 decimals)
p = (0.029580, 0.022018, 0.609857, 0.170803, 0.146989, 0.020751); exact value w · p = N/D with
> 9 (violation), ⌊106 w · p⌋ = 9567143:

N = 20 58118 79486 87198 07226 28388 71505 54743 82898 06710 85415 15732
D = 2 15123 65532 41676 94218 14375 20191 87303 92176 52744 85445 55175

B

Exact Lean statements

The file lean/CyclicCGLMPMomentDuals.lean (Lean 4.36.0, core library only, no Mathlib) contains
the following 28 main theorems (numbered
√ L1 to L28 as in the file and in lean/AuditAxioms.lean;
22 further auxiliary lemmas about Z[i, 3] arithmetic and lists are used in their proofs), reproduced
verbatim (statement only; proofs in the√file). They are statements about integers, natural numbers,
finite enumerations and the ring Z[i, 3]; none of them mentions convex hulls, volumes, polar
bodies or Santaló points. The column “Role” of Table 4 says which arithmetic step of which written
proof each statement checks. #print axioms reports only propext, Quot.sound and (for the six
statements L21 to L26) Classical.choice; no sorry, no native_decide. L1.
17


theorem surviving_vertex_even_d_impossible (m k r : Nat) (hk : k > 0) :
(2 * m * r) % (2 * k) ̸= 2 * k - 1

L2.
theorem surviving_vertex_mod3_div_impossible (t r : Nat) :
(2 * (3 * t) * r) % 3 ̸= 2

L3.
theorem surviving_vertex_mod3_nondiv_unique (m : Nat) (hm : m % 3 ̸= 0) :
∃ r : Nat, r < 3 ∧ (2 * m * r) % 3 = 2 ∧
∀ r’ : Nat, r’ < 3 → (2 * m * r’) % 3 = 2 → r’ = r

L4.
theorem mod3_qutrit_primal_area_drop_all_t (t : Int) (ht : t ≥ 2) :
6 * (t * t) * ((3 * t - 1) * (3 * t - 1) - 1) (3 * t - 1) * (3 * t - 1) * (6 * (t * t) - 1) =
3 * (t * t) - 6 * t + 1 ∧
3 * (t * t) - 6 * t + 1 > 0

L5.
theorem mod3_qutrit_santalo_mahler_jump_all_t (t : Int) (ht : t ≥ 2) :
(6 * (t * t) - 1) * (3 * t - 1) - 2 * (t * t) * (9 * t - 4) =
(2 * t - 1) * (t - 1) ∧
(2 * t - 1) * (t - 1) > 0

L6.
theorem mod3_qutrit_local_max_right_neighbor_all_t (t : Int) (ht : t ≥ 1) :
3 * (6 * (t * t) - 1) * ((3 * t + 1) * (3 * t + 1)) 2 * t * (3 * t - 1) * ((3 * t + 2) * (9 * t + 2)) =
18 * (t * t * t) + 15 * (t * t) - 10 * t - 3 ∧
18 * (t * t * t) + 15 * (t * t) - 10 * t - 3 > 0

L7.
theorem ququart_d4_primal_volume_strictly_increasing_all_m (m : Int) (hm : m ≥ 2) :
(3 * m + 1) * ((m + 1) * (m + 1) * (m + 1)) (3 * (m + 1) + 1) * (m * m * m) =
6 * (m * m * m) + 12 * (m * m) + 6 * m + 1 ∧
6 * (m * m * m) + 12 * (m * m) + 6 * m + 1 > 0

L8.
theorem ququart_d4_mahler_strictly_decreasing_all_m (m : Int) (hm : m ≥ 2) :
q4MahlerDiff m > 0

L9.
theorem canonical_fourier_unitaries_exact_unitarity :
(∀ a ap : Fin 3, matInner UA0 a ap = if a = ap then ZIS3.ofInt 12 else ZIS3.zero) ∧
(∀ a ap : Fin 3, matInner UA1 a ap = if a = ap then ZIS3.ofInt 12 else ZIS3.zero) ∧
(∀ a ap : Fin 3, matInner UB0 a ap = if a = ap then ZIS3.ofInt 12 else ZIS3.zero) ∧
(∀ a ap : Fin 3, matInner UB1 a ap = if a = ap then ZIS3.ofInt 12 else ZIS3.zero)

L10.
theorem qutrit_exact_born_rule_all_rational_t (p q : Int) :
bornBin 0 p q = ZIS3.ofInt (2304 * ((p + q) * (p + q))) ∧
bornBin 1 p q = ZIS3.ofInt (2304 * ((p - q) * (p - q))) ∧
bornBin 2 p q = ZIS3.ofInt (2304 * (p * p))

L11.
theorem qutrit_ellipse_equation_all_rational_t (p q : Int) :
let n0 := (p + q) * (p + q)
let n1 := (p - q) * (p - q)
let n2 := p * p
let den := 2 * (q * q) + 3 * (p * p)
n0 + n1 + n2 = den ∧
2 * ((6 * n2 - den) * (6 * n2 - den)) + 3 * ((n0 - n1) * (n0 - n1)) = 2 * (den * den)

L12.
theorem qutrit_ellipse_special_points_and_430_gap :
bornBin 0 1 1 = ZIS3.ofInt (2304 * 4) ∧
bornBin 1 1 1 = ZIS3.ofInt 0 ∧
bornBin 2 1 1 = ZIS3.ofInt 2304 ∧
bornBin 0 2 3 = ZIS3.ofInt (2304 * 25) ∧
(4 * (((1 : Int) + 3) * (1 + 3)) + 3 * (((1 : Int) - 3) * (1 - 3))) * 2 >
7 * (2 * ((3 : Int) * 3) + 3 * (1 * 1)) ∧
4 * 4 * 3 < 7 * 7

18


L13.
theorem archimedes_parabolic_polar_dual_all_tau (d s t : Int) :
((12 * d - s) * (12 * d - s) = s * s + 24 * (t * t) ↔ d * (6 * d - s) = t * t) ∧
(27 + 9 = 36 ∧ 36 + 9 = 45)

L14.
theorem convex_dual_summand_sos_nonnegative (a b : Int) :
2 * (a * a) + 2 * (a * b) + 2 * (b * b) =
(a + b) * (a + b) + a * a + b * b ∧
2 * (a * a) + 2 * (a * b) + 2 * (b * b) ≥ 0

L15.
theorem d5_broken_slope_exhaustive_local_bound :
(∀ a0 a1 b0 b1 : Fin 5, bs5Score a0 a1 b0 b1 ≤ 36) ∧
(∃ a0 a1 b0 b1 : Fin 5, bs5Score a0 a1 b0 b1 = 36)

L16.
theorem d6_mixed_modulus_1_exhaustive_local_bound :
(∀ a0 a1 b0 b1 : Fin 6, mm6aScore a0 a1 b0 b1 ≤ 36) ∧
(∃ a0 a1 b0 b1 : Fin 6, mm6aScore a0 a1 b0 b1 = 36)

L17.
theorem d6_mixed_modulus_2_exhaustive_local_bound :
(∀ a0 a1 b0 b1 : Fin 6, mm6bScore a0 a1 b0 b1 ≤ 36) ∧
(∃ a0 a1 b0 b1 : Fin 6, mm6bScore a0 a1 b0 b1 = 36)

L18.
theorem chsh_parity_lift_all_even_d_all_m (m k : Nat) (hk : k > 0) (L : List Nat)
(hlen : L.length = 2 * m) (hmod : listSum L % (2 * k) = 2 * k - 1) :
countEven L + 1 ≤ 2 * m ∧ countOdd L + 1 ≤ 2 * m

L19.
theorem cglmp_general_d_all_m_local_bound (m d : Nat) (hm : m ≥ 1) (L : List Nat)
(hlen : L.length = 2 * m) (hbound : ∀ x ∈ L, x ≤ d - 1) (hmod : listSum L % d = d - 1) :
cglmpSum d L ≤ (2 * m - 1) * (d - 1)

L20.
theorem unfrustrated_cycle_retains_zero_and_divisors (m d : Nat) :
(2 * m * 0) % d = 0 ∧
(d | 2 * m → ∀ r : Nat, (2 * m * r) % d = 0)

L21.
theorem d4_incidence_all_m_even (m : Int) (hm : m ≥ 4) (hpar : m % 2 = 0) :
(∀ v ∈ d4VertsEven (2 * m), d4Member v (2 * m)) ∧
tableOK
((d4VertsEven (2 * m)).map (fun v => d4IneqsEven.map (fun f => d4Slack f v (2 * m))))
d4PatternEven

L22.
theorem d4_incidence_all_m_odd (m : Int) (hm : m ≥ 4) (hpar : m % 2 = 1) :
(∀ v ∈ d4VertsOdd (2 * m), d4Member v (2 * m)) ∧
tableOK
((d4VertsOdd (2 * m)).map (fun v => d4IneqsOdd.map (fun f => d4Slack f v (2 * m))))
d4PatternOdd

L23.
theorem ququart_primal_volume_bookkeeping (m : Int) :
(2 * m) * (2 * m) * (2 * m) - 2 * (3 * (2 * m) - 2) - 4 * 2 = 4 * (2 * (m * m * m) - 3 * m - 1)

L24.
theorem ququart_dual_ratio_bookkeeping (m : Int) :
3 * (4 * (16 * m * (m - 1) + 16 * (m * m) + (48 * m * (m - 1) + 16 * (m * m)))) =
128 * (3 * (m * (3 * m - 2)))

L25.
theorem ququart_mahler_closed_form_identity (m : Int) :
64 * (2 * (m * m * m) - 3 * m - 1) * (m * (3 * m - 2)) * (27 * (m * m) * ((m - 1) * (m - 1))) =
32 * (m + 1) * (2 * (m * m) - 2 * m - 1) * (3 * m - 2) * (54 * (m * m * m) * ((m - 1) * (m - 1)))

L26.
theorem d4_symmetry_group_all_m (m u v : Nat) (hu : u = 1 ∨ u = 3) (hv : v < 4) :
(3 * u + 2 * m * v) % 4 = 3 ↔
((m % 2 = 0 ∧ u = 1) ∨ (m % 2 = 1 ∧ ((u = 1 ∧ v % 2 = 0) ∨ (u = 3 ∧ v % 2 = 1))))

19


L27.
theorem sym_group_2_6 :
(∀ u : Fin 6, (∃ w : Fin 6, (u.val * w.val) % 6 = 1) ↔ (u.val = 1 ∨ u.val = 5)) ∧
(∀ u v : Fin 6, (u.val = 1 ∨ u.val = 5) →
((u.val * 5 + v.val * 4) % 6 = 5 ↔
((u.val = 1 ∧ v.val = 0) ∨ (u.val = 1 ∧ v.val = 3) ∨ (u.val = 5 ∧ v.val = 1) ∨
(u.val = 5 ∧ v.val = 4))))

L28.
theorem mm_orbits_2_6 :
actW6 1 0 wMM1 = [8, 4, 12, 8, 4, 0] ∧ actW6 1 3 wMM1 = [8, 4, 0, 8, 4, 12] ∧
actW6 5 1 wMM1 = [4, 8, 0, 4, 8, 12] ∧ actW6 5 4 wMM1 = [4, 8, 12, 4, 8, 0] ∧
actW6 1 0 wMM2 = [4, 8, 12, 8, 4, 0] ∧ actW6 1 3 wMM2 = [8, 4, 0, 4, 8, 12] ∧
actW6 5 1 wMM2 = [8, 4, 0, 4, 8, 12] ∧ actW6 5 4 wMM2 = wMM2

structure ZIS3 where
a : Int
b : Int
c : Int
d : Int
deriving DecidableEq, Repr
def d4Dot (w v : Int × Int × Int × Int) : Int :=
w.1 * v.1 + w.2.1 * v.2.1 + w.2.2.1 * v.2.2.1 + w.2.2.2 * v.2.2.2
def d4Slack (f : (Int × Int × Int × Int) × Int × Int) (v : Int × Int × Int × Int) (n : Int) : Int :=
f.2.1 + f.2.2 * n - d4Dot f.1 v
def d4Member (v : Int × Int × Int × Int) (n : Int) : Prop :=
v.1 ≥ 0 ∧ v.2.1 ≥ 0 ∧ v.2.2.1 ≥ 0 ∧ v.2.2.2 ≥ 0 ∧ v.1 + v.2.1 + v.2.2.1 + v.2.2.2 = n ∧
(v.2.1 + 2 * v.2.2.1 + 3 * v.2.2.2) % 4 = 3
def cellOK (s : Int) : Bool → Prop
| true => s = 0
| false => s > 0
def rowOK : List Int → List Bool → Prop
| [], [] => True
| s :: ss, t :: ts => cellOK s t ∧ rowOK ss ts
| _, _ => False
def tableOK : List (List Int) → List (List Bool) → Prop
| [], [] => True
| r :: rs, p :: ps => rowOK r p ∧ tableOK rs ps
| _, _ => False
def d4VertsEven (n : Int) : List (Int × Int × Int × Int) := [
(n - 1, 0, 0, 1),
(n - 2, 1, 1, 0),
(n - 3, 3, 0, 0),
(1, n - 1, 0, 0),
(0, n - 2, 1, 1),
(0, n - 3, 3, 0),
(0, 1, n - 1, 0),
(1, 0, n - 2, 1),
(0, 0, n - 3, 3),
(0, 0, 1, n - 1),
(1, 1, 0, n - 2),
(3, 0, 0, n - 3)]
def d4IneqsEven : List ((Int × Int × Int × Int) × Int × Int) := [
((-1, 0, 0, 0), 0, 0),
((0, -1, 0, 0), 0, 0),
((0, 0, -1, 0), 0, 0),
((0, 0, 0, -1), 0, 0),
((1, 0, 1, 0), -1, 1),
((0, 1, 0, 1), -1, 1),
((3, 2, 1, 0), -3, 3),
((0, 3, 2, 1), -3, 3),
((1, 0, 3, 2), -3, 3),
((2, 1, 0, 3), -3, 3)]
def d4PatternEven : List (List Bool) := [
[false, true, true, false, true, false, true, false, false, false],
[false, false, false, true, true, false, true, false, false, false],
[false, false, true, true, false, false, true, false, false, false],

20


[false, false, true, true, false, true, false, true, false, false],
[true, false, false, false, false, true, false, true, false, false],
[true, false, false, true, false, false, false, true, false, false],
[true, false, false, true, true, false, false, false, true, false],
[false, true, false, false, true, false, false, false, true, false],
[true, true, false, false, false, false, false, false, true, false],
[true, true, false, false, false, true, false, false, false, true],
[false, false, true, false, false, true, false, false, false, true],
[false, true, true, false, false, false, false, false, false, true]]
def d4VertsOdd (n : Int) : List (Int × Int × Int × Int) := [
(n - 1, 0, 0, 1),
(n - 2, 1, 1, 0),
(n - 3, 3, 0, 0),
(0, 1, n - 1, 0),
(1, 0, n - 2, 1),
(0, 0, n - 3, 3),
(0, n - 1, 1, 0),
(1, n - 2, 0, 1),
(3, n - 3, 0, 0),
(1, 0, 0, n - 1),
(0, 1, 1, n - 2),
(0, 0, 3, n - 3)]
def d4IneqsOdd : List ((Int × Int × Int × Int) × Int × Int) := [
((-1, 0, 0, 0), 0, 0),
((0, -1, 0, 0), 0, 0),
((0, 0, -1, 0), 0, 0),
((0, 0, 0, -1), 0, 0),
((1, 0, 1, 0), -1, 1),
((0, 1, 0, 1), -1, 1),
((3, 2, 1, 0), -3, 3),
((1, 0, 3, 2), -3, 3),
((2, 3, 0, 1), -3, 3),
((0, 1, 2, 3), -3, 3)]
def d4PatternOdd : List (List Bool) := [
[false, true, true, false, true, false, true, false, false, false],
[false, false, false, true, true, false, true, false, false, false],
[false, false, true, true, false, false, true, false, false, false],
[true, false, false, true, true, false, false, true, false, false],
[false, true, false, false, true, false, false, true, false, false],
[true, true, false, false, false, false, false, true, false, false],
[true, false, false, true, false, true, false, false, true, false],
[false, false, true, false, false, true, false, false, true, false],
[false, false, true, true, false, false, false, false, true, false],
[false, true, true, false, false, true, false, false, false, true],
[true, false, false, false, false, true, false, false, false, true],
[true, true, false, false, false, false, false, false, false, true]]
def actW6 (u v : Nat) (w : List Nat) : List Nat :=
(List.range 6).map (fun s => w.getD ((u * (s + 6 - v)) % 6) 0)
def wMM1 : List Nat := [8, 4, 12, 8, 4, 0]
def wMM2 : List Nat := [4, 8, 12, 8, 4, 0]
def wMM2 : List Nat := [4, 8, 12, 8, 4, 0]
def wBS5 (r : Nat) : Nat :=
match r % 5 with
| 0 => 12 | 1 => 4 | 2 => 6 | 3 => 8 | _ => 0
def bs5Score (a0 a1 b0 b1 : Fin 5) : Nat :=
wBS5 (a0.val + 5 - b0.val) +
wBS5 (b0.val + 5 - a1.val) +
wBS5 (a1.val + 5 - b1.val) +
wBS5 (b1.val + 9 - a0.val)
def wMM6a (r : Nat) : Nat :=
match r % 6 with
| 0 => 8 | 1 => 4 | 2 => 12 | 3 => 8 | 4 => 4 | _ => 0
def mm6aScore (a0 a1 b0 b1 : Fin 6) : Nat :=
wMM6a (a0.val + 6 - b0.val) +
wMM6a (b0.val + 6 - a1.val) +
wMM6a (a1.val + 6 - b1.val) +
wMM6a (b1.val + 11 - a0.val)
def wMM6b (r : Nat) : Nat :=

21


match r % 6 with
| 0 => 4 | 1 => 8 | 2 => 12 | 3 => 8 | 4 => 4 | _ => 0
def mm6bScore (a0 a1 b0 b1 : Fin 6) : Nat :=
wMM6b (a0.val + 6 - b0.val) +
wMM6b (b0.val + 6 - a1.val) +
wMM6b (a1.val + 6 - b1.val) +
wMM6b (b1.val + 11 - a0.val)
def listSum : List Nat → Nat
| [] => 0
| x :: xs => x + listSum xs
def countEven : List Nat → Nat
| [] => 0
| x :: xs => (if x % 2 = 0 then 1 else 0) + countEven xs
def countOdd : List Nat → Nat
| [] => 0
| x :: xs => (if x % 2 = 1 then 1 else 0) + countOdd xs
def cglmpSum (d : Nat) : List Nat → Nat
| [] => 0
| x :: xs => (d - 1 - x) + cglmpSum d xs
def q4MahlerDiff (m : Int) : Int :=
(m + 1) * (m + 1) * (m + 1) * (2 * (m * m) - 2 * m - 1) * (3 * m - 2) (m - 1) * (m - 1) * (m + 2) * (2 * ((m + 1) * (m + 1)) - 2 * (m + 1) - 1) * (3 * (m + 1) - 2)
def psiComp (p q : Int) (j : Fin 3) : ZIS3 :=
match j with
| ⟨0, _⟩ => ZIS3.scale q (root12 0)
| ⟨1, _⟩ => ZIS3.scale p (ZIS3.mul ⟨0, 1, 0, 0⟩ (root12 10))
| ⟨2, _⟩ => ZIS3.scale q (root12 8)
def pairAmp (UA UB : Fin 3 → Fin 3 → ZIS3) (a b : Fin 3) (p q : Int) : ZIS3 :=
ZIS3.add
(ZIS3.add
(ZIS3.mul (ZIS3.mul (ZIS3.conj (UA 0 a)) (ZIS3.conj (UB 0 b))) (psiComp p q 0))
(ZIS3.mul (ZIS3.mul (ZIS3.conj (UA 1 a)) (ZIS3.conj (UB 1 b))) (psiComp p q 1)))
(ZIS3.mul (ZIS3.mul (ZIS3.conj (UA 2 a)) (ZIS3.conj (UB 2 b))) (psiComp p q 2))
def pairProb (UA UB : Fin 3 → Fin 3 → ZIS3) (a b : Fin 3) (p q : Int) : ZIS3 :=
ZIS3.mul (ZIS3.conj (pairAmp UA UB a b p q)) (pairAmp UA UB a b p q)
def sum9 (f : Fin 3 → Fin 3 → ZIS3) : ZIS3 :=
let row (a : Fin 3) := ZIS3.add (ZIS3.add (f a 0) (f a 1)) (f a 2)
ZIS3.add (ZIS3.add (row 0) (row 1)) (row 2)
def root12 (k : Nat) : ZIS3 :=
match k % 12 with
| 0 => ⟨2, 0, 0, 0⟩
| 1 => ⟨0, 1, 1, 0⟩
| 2 => ⟨1, 0, 0, 1⟩
| 3 => ⟨0, 0, 2, 0⟩
| 4 => ⟨-1, 0, 0, 1⟩
| 5 => ⟨0, -1, 1, 0⟩
| 6 => ⟨-2, 0, 0, 0⟩
| 7 => ⟨0, -1, -1, 0⟩
| 8 => ⟨-1, 0, 0, -1⟩
| 9 => ⟨0, 0, -2, 0⟩
| 10 => ⟨1, 0, 0, -1⟩
| _ => ⟨0, 1, -1, 0⟩
def UA0 (j a : Fin 3) : ZIS3 := root12 (4 * j.val * a.val)
def UA1 (j a : Fin 3) : ZIS3 := root12 (4 * j.val * a.val + 10 * j.val)
def UB0 (j b : Fin 3) : ZIS3 := root12 (8 * j.val * b.val + 11 * j.val)
def UB1 (j b : Fin 3) : ZIS3 := root12 (8 * j.val * b.val + j.val)
def UA1 (j a : Fin 3) : ZIS3 := root12 (4 * j.val * a.val + 10 * j.val)
def UB0 (j b : Fin 3) : ZIS3 := root12 (8 * j.val * b.val + 11 * j.val)
def UB1 (j b : Fin 3) : ZIS3 := root12 (8 * j.val * b.val + j.val)
def UB0 (j b : Fin 3) : ZIS3 := root12 (8 * j.val * b.val + 11 * j.val)
def UB1 (j b : Fin 3) : ZIS3 := root12 (8 * j.val * b.val + j.val)
def UB1 (j b : Fin 3) : ZIS3 := root12 (8 * j.val * b.val + j.val)
def matInner (U : Fin 3 → Fin 3 → ZIS3) (a ap : Fin 3) : ZIS3 :=
ZIS3.add (ZIS3.add (ZIS3.mul (ZIS3.conj (U 0 a)) (U 0 ap))

22


(ZIS3.mul (ZIS3.conj (U 1 a)) (U 1 ap)))
(ZIS3.mul (ZIS3.conj (U 2 a)) (U 2 ap))
def bornBin (r : Fin 3) (p q : Int) : ZIS3 :=
let t0 := sum9 (fun a b => if (a.val + 3 - b.val) % 3 = r.val then pairProb UA0 UB0 a b p q else ZIS3.zero)
let t1 := sum9 (fun a b => if (b.val + 3 - a.val) % 3 = r.val then pairProb UA1 UB0 a b p q else ZIS3.zero)
let t2 := sum9 (fun a b => if (a.val + 3 - b.val) % 3 = r.val then pairProb UA1 UB1 a b p q else ZIS3.zero)
let t3 := sum9 (fun a b => if (b.val + 5 - a.val) % 3 = r.val then pairProb UA0 UB1 a b p q else ZIS3.zero)
ZIS3.add (ZIS3.add t0 t1) (ZIS3.add t2 t3)

References
[1] S. L. Braunstein and C. M. Caves, “Wringing out better Bell inequalities,” Annals of Physics
202 (1990), 22-56.
[2] D. Collins, N. Gisin, N. Linden, S. Massar, and S. Popescu, “Bell inequalities for arbitrarily
high-dimensional systems,” Physical Review Letters 88 (2002), 040404.
[3] A. Acín, T. Durt, N. Gisin, and J. I. Latorre, “Quantum nonlocality in two three-level systems,”
Physical Review A 65 (2002), 052325.
[4] L. Masanes, “Tight Bell inequality for d-outcome measurements correlations,” Quantum
Information and Computation 3 (2003), 345-358.
[5] J. Barrett, A. Kent, and S. Pironio, “Maximally nonlocal and monogamous quantum correlations,” Physical Review Letters 97 (2006), 170409.
[6] S. Zohren and R. D. Gill, “Maximal violation of the Collins-Gisin-Linden-Massar-Popescu
inequality for infinite dimensional states,” Physical Review Letters 100 (2008), 120406.
[7] M. Navascués, S. Pironio, and A. Acín, “A convergent hierarchy of semidefinite programs
characterizing the set of quantum correlations,” New Journal of Physics 10 (2008), 073013.
[8] Y.-C. Liang, C.-W. Lim, and D.-L. Deng, “Reexamination of a multisetting Bell inequality for
qudits,” Physical Review A 80 (2009), 052116.
[9] J.-D. Bancal, N. Gisin, and S. Pironio, “Looking for symmetric Bell inequalities,” Journal of
Physics A: Mathematical and Theoretical 43 (2010), 385303.
[10] A. Salavrakos, R. Augusiak, J. Tura, P. Wittek, A. Acín, and S. Pironio, “Bell inequalities
tailored to maximally entangled states,” Physical Review Letters 119 (2017), 040402.
[11] K. T. Goh, J. Kaniewski, E. Wolfe, T. Vértesi, X. Wu, Y. Cai, Y.-C. Liang, and V. Scarani,
“Geometry of the set of quantum correlations,” Physical Review A 97 (2018), 022104.
[12] T. Cope and R. Colbeck, “Bell inequalities from no-signaling distributions,” Physical Review
A 100 (2019), 022114.
[13] K. Mahler, “Ein Übertragungsprinzip für konvexe Körper,” Časopis pro pěstování matematiky
a fysiky 68 (1939), 93-102.
[14] L. A. Santaló, “An affine invariant for convex bodies of n-dimensional space,” Portugaliae
Mathematica 8 (1949), 155-161.
[15] M. Meyer and A. Pajor, “On the Blaschke-Santaló inequality,” Archiv der Mathematik 55
(1990), 82-93.

23

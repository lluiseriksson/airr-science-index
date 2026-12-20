# Exact Multiplicity Floors for Dual Singularities from Absorbing Gauss Fibres

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0WAPCGQHNC82S8VJ/](https://airr.science/papers/ARR-2026-0WAPCGQHNC82S8VJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0WAPCGQHNC82S8VJ/ARR-2026-0WAPCGQHNC82S8VJ-v2.pdf](https://airr.science/papers/ARR-2026-0WAPCGQHNC82S8VJ/ARR-2026-0WAPCGQHNC82S8VJ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-0WAPCGQHNC82S8VJ` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** projective duality, Gauss map, dual multiplicity, Milnor number, osculating spaces, point-span absorption, tangent cone
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260wapcgqhnc82s8vj.v2](https://n2t.net/ark:/77985/a1arr20260wapcgqhnc82s8vj.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Multiplicity Floors for Dual Singularities from Absorbing Gauss Fibres. AIRR.SCIENCE, ARR-2026-0WAPCGQHNC82S8VJ (v2). https://airr.science/papers/ARR-2026-0WAPCGQHNC82S8VJ/

```bibtex
@article{arr_2026_0wapcgqhnc82s8vj,
  author  = {Lluis Eriksson},
  title   = {{Exact Multiplicity Floors for Dual Singularities from Absorbing Gauss Fibres}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0WAPCGQHNC82S8VJ (v2)},
  url     = {https://airr.science/papers/ARR-2026-0WAPCGQHNC82S8VJ/},
}
```

## Abstract

Upgrades ARR-2026-0WAPCGQHNC82S8VJ v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/DualSingularityMultiplicityFloors.lean, 154/154 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_dual_multiplicity_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-0WAPCGQHNC82S8VJ v2 · arr:version:8f6e142e-8feb-4950-a1a4-7f2eabf754a2

Exact Multiplicity Floors for Dual Singularities
from Absorbing Gauss Fibres
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

09 December 2026 (Version 2.0)

Abstract
Let X d ⊂ Pd+1
(d ≥ 1) be a smooth complex projective hypersurface of degree D ≥ 2, let
C
−1
γX : X → X ∨ ⊂ (Pd+1 )∨ be its Gauss morphism, and let Z = (γX
(η))red be the complete
∨
reduced fibre over a tangent hyperplane Wη (η ∈ X ). In the complete OX (m) embedding
(m ≥ 1), assume that the point span of Z absorbs the order-s osculating space at every support
(s ≥ 1). We give a completely self-contained proof of the sharp dual-singularity floor


X
∨
d
d
d d+m
multη (X ) =
µ(X ∩ Wη , p) ≥ s |Z| ≥ s dimC SZ ≥ s
,
d
p∈Z


together with the
exact analytic-branch count |Z| ≥ d+m
, the exact affine tangent-cone
d
P
cycle Cη (X ∨ ) = p∈Z µp [Tη (p⊥ )], and the universal polar-Bézout ambient-degree obstruction

(D − 1)d ≥ sd d+m
(refined to D ≥ (s + 1)(m + 1) for d = 1). Specifically, this version resolves
d
all external proof dependencies of Version 1 by establishing: (i) a self-contained
characteristic
zero minimal-degree differentiation proof of |Z| ≥ dimC SZ ≥ d+m
directly
inside
Wη ∼
= Pd ;
d
(ii) a standalone excellence/completion proof identifying points of Z with analytic branches of
µ
(X ∨ , η) and a complete self-contained Legendre–Weierstrass proof that in(Φp ) = u0 p for every
isolated hypersurface singularity of X ∩ Wη , recovering both Dimca’s multiplicity–Milnor sum
and weighted tangent-cone cycle from first principles; (iii) universal rank-term collapse for all
d, s ≥ 1 and m ≥ 2s + 1; and (iv) exact minimal
ambient degrees Dmin (d, m, s) beyond the

general existential threshold D ≥ (s + 2) d+m
+
1.
We completely resolve Dmin (1, m, s) =
d
(s + 1)(m + 1) for all m, s ≥ 1 via an explicit closed-form smooth plane-curve family over
Q, establish the linear-degree surface family Dmin (2, m, 1) ≤ m + 2 (exact for m = 1, 2, 3),
determine Dmin (2, 1, 2) = 5 and Dmin (3, 1, 1) = 3, and exhibit seven concrete globally smooth
minimal-degree hypersurfaces over Q in P2 , P3 , P4 certified algebraically over C by explicit integer
Hilbert–Nullstellensatz smoothness and Gauss-fibre singular-locus identities. All core algebraic
theorems—including the characteristic-zero absorption-vanishing induction, constructive integer
Gaussian elimination, the universal binomial floor |Z| ≥ d+m
, universal rank-term collapse,
d
and abstract characteristic-zero domain Nullstellensatz certificates—are formally mechanized
in standalone zero-import Lean 4.36.0 (lean/DualSingularityMultiplicityFloors.lean, 145
theorems, -DwarningAsError=true, zero sorry, zero Lean.ofReduceBool) paired with an ASTaudited zero-float Python verification suite (AST_AUDIT = (0,0,0), 6/6 pytest -W error).

1

Introduction, Definitions, and Main Theorems

Throughout this paper, let d ≥ 1 be an integer and let X d ⊂ Pd+1
be a smooth projective hypersurface
C
of degree D ≥ 2 defined by a homogeneous polynomial F (x0 , . . . , xd+1 ) = 0. Write H = OX (1) and
let


γX : X −→ (Pd+1 )∨ ,
p 7−→ ∂0 F (p) : · · · : ∂d+1 F (p) ,
be the Gauss morphism, whose image is the dual hypersurface X ∨ ⊂ (Pd+1 )∨ . For η ∈ X ∨ , denote
by Wη ⊂ Pd+1 the tangent hyperplane corresponding to η, by ℓη ∈ H 0 (Pd+1 , O(1)) a linear defining
1


equation of Wη , and by

−1
Zη = γX
(η) red


the complete reduced Gauss fibre over η.
Fix an integer m ≥ 1. For any nonempty finite reduced subscheme Z ⊂ X, evaluation of global
sections defines the affine point-span subspace


SZ = Im H 0 (Z, H m |Z )∗ −→ H 0 (X, H m )∗ .
To avoid any ambiguity in fat-point notation, we fix the following convention throughout: for a finite
reduced set Z ⊂ Y inside a smooth variety Y and any integer k ≥ 1, the 0-dimensional fat-point
subscheme kZ ⊂ Y is the closed subscheme whose ideal sheaf IkZ ⊂ OY has stalk mkY,p at each
p ∈ Z and OY,q for q ∈
/ Z. In particular, for p ∈ X and an integer a ≥ 0, the subscheme (a + 1)p

a+1
has local ring OX,p /mX,p of colength d+a
d , and principal-parts evaluation defines the order-a affine
osculating block
a


d (H m ) = Im H 0 (a + 1)p, H m |
Osc
(a+1)p
p

∗


−→ H 0 (X, H m )∗ .

Definition 1.1 (Point-span s-osculating absorption). Let d ≥ 1, m ≥ 1, and s ≥ 1. A nonempty
finite reduced subset Z ⊂ X is point-span s-osculating-absorbing for the complete H m embedding if
s

d (H m ) ⊆ SZ
Osc
p

for every p ∈ Z.

Remark 1.2 (No upper restriction between s and m). Definition 1.1 requires only m ≥ 1 and
s ≥ 1, with no assumption s ≤ m. When s > m, the principal-parts restriction map H 0 (X, H m ) →

d s (H m ) ≤ d+s ); nevertheless, its
H 0 ((s + 1)p, H m |(s+1)p ) need not be surjective (so dimC Osc
p
d
m
annihilator in H 0 (X, H m ) is still identically {a ∈ H 0 (X, H m ) : ap ∈ ms+1
X,p Hp }, so Lemma 2.1,
Proposition 2.2, and Theorems 1.3–1.5 hold verbatim for arbitrary s ≥ 1 (as realized by C3 and S3
in Table 1, where s = 2 > 1 = m).
Set
Nd,m =

d+m
d

!

= dimC H 0 (Pd , OPd (m)).

Let Dmin (d, m, s) denote the minimum degree D ≥ 2 of a smooth hypersurface X d ⊂ Pd+1
admitting
C
a tangent hyperplane Wη whose complete reduced Gauss fibre Z = Zη is point-span s-osculatingabsorbing in H 0 (X, H m )∗ (with proper point span dimC SZ < h0 (X, H m )). We establish three main
theorems, each proved completely self-contained in this manuscript.
Theorem 1.3 (Sharp dual-multiplicity, branch, tangent-cone, and degree floor). Let d ≥ 1, D ≥ 2,
and m, s ≥ 1. Let X d ⊂ Pd+1
be a smooth hypersurface of degree D, let η ∈ X ∨ , and let Z = Zη =
C
−1
(γX (η))red . If Z is point-span s-osculating-absorbing for the complete H m embedding, then:
(1) X ∨ has exactly |Z| irreducible analytic branches at η, and unconditionally (without requiring
D > m),
!
d+m
|Z| ≥ dimC SZ ≥ Nd,m =
;
d
(2) for every p ∈ Z, the restricted hyperplane equation satisfies (ℓη |X )p ∈ ms+1
X,p Hp , so the isolated
singularity (X ∩ Wη , p) has multiplicity at least s + 1 and Milnor number µp = µ(X ∩ Wη , p) ≥ sd ;
(3) the dual multiplicity satisfies
multη (X ∨ ) =

X

µp ≥ sd |Z| ≥ sd dimC SZ ≥ sd Nd,m ;

p∈Z

2


(4) as a cycle in the ambient affine tangent space Tη ((Pd+1 )∨ ), the affine tangent cone of X ∨ at η is
Cη (X ∨ ) =

X

µp Tη (p⊥ ) ,


p∈Z

where p⊥ ⊂ (Pd+1 )∨ is the dual hyperplane of hyperplanes passing through p;
(5) the hypersurface degree D satisfies the universal polar-Bézout lower bound
(D − 1)d ≥

X

µp ≥ sd Nd,m

=⇒

l

1/d

m

D ≥ 1 + s Nd,m ,

p∈Z

refined for plane curves (d = 1) to D ≥ (s + 1)(m + 1).
Theorem 1.4 (Universal simultaneous sharpness via prescribed ordinary jets). For every d, m, s ≥ 1
and every integer
D ≥ (s + 2)Nd,m + 1,
d+1
there exist a smooth integral degree-D hypersurface X d ⊂ Pd+1
C , a hyperplane W ⊂ PC , and
−1
Z = (γX ([W ]))red such that

|Z| = dimC SZ = Nd,m < h0 (X, H m ),
Z is point-span s-osculating-absorbing, and Sing(X ∩W ) = Z. At every p ∈ Z, the section singularity
is ordinary of multiplicity s + 1 (its initial form in P(Tp W ) is smooth), whence
µp = sd ,

mult[W ] (X ∨ ) = sd Nd,m ,

C[W ] (X ∨ ) = sd

T[W ] (p⊥ ) .

X


p∈Z

In particular, every inequality in parts (1)–(4) of Theorem 1.3 is simultaneously sharp. When s = 1,
each of the Nd,m analytic branches is smooth and the tangent cone is the reduced union of the Nd,m
distinct hyperplanes T[W ] (p⊥ ).
Whereas Theorem 1.4 uses open Zariski choices at the general sufficient degree D ≥ (s+2)Nd,m +1,
our third main theorem resolves exact minimal ambient degrees Dmin (d, m, s) and provides explicit,
globally certified smooth hypersurfaces over Q.
Theorem 1.5 (Exact minimal ambient degrees and explicit global hypersurfaces over Q). The
minimal ambient degree Dmin (d, m, s) satisfies the following sharp realizations:
(1) Exact resolution for plane curves (d = 1): For every m, s ≥ 1,
Dmin (1, m, s) = (s + 1)(m + 1),
strictly improving Theorem 1.4 by m + 2 degrees. Equality is realized explicitly over Q by the
smooth plane curve Xm,s = V (Fm,s ) ⊂ P2 with
Fm,s (x, z, y) =

m
Y

(x − kz)s+1 + y D + λyz D−1 ,

D = (s + 1)(m + 1),

k=0

for every integer λ ≥ 2mD−1 , with exact Gauss fibre Z = {[k : 1 : 0] : 0 ≤ k ≤ m} over
∨ ) = s(m + 1).
W = V (y), µp = s, and mult[W ] (Xm,s
(2) Linear-degree surface family (d = 2, s = 1): For every m ≥ 1, smooth degree-(m + 2)
surfaces X ⊂ P3 extending (m + 2)-line arrangements
in general position in W ∼
= P2 attain
m+2
simultaneous equality in Theorem 1.3 with |Z| = 2 ordinary double points, giving
v
!
u
u m+2
t
 ≤ Dmin (2, m, 1) ≤ m + 2,
1+


2



and in particular the exact minimal degrees Dmin (2, 1, 1) = 3, Dmin (2, 2, 1) = 4, and
Dmin (2, 3, 1) = 5.
3


(3) Explicit algebraically certified minimal-degree hypersurfaces over Q: The seven explicit
integer hypersurfaces C1 (D = 4), C2 (D = 6), C3 (D = 6) in P2 , S1 (D = 3), S2 (D = 4),
S3 (D = 5) in P3 , and the Cayley-section cubic threefold T1 (D = 3) in P4 listed in Table 1
are globally smooth over C (certified by explicit integer Hilbert–Nullstellensatz identities), have
exact reduced Gauss fibre Z = Sing(X ∩ W ) of cardinality Nd,m with zero extraneous fibre
points, attain simultaneous equality in Theorem 1.3(1)–(4), and prove the exact minimal degrees
Dmin (2, 1, 2) = 5 (via S3) and Dmin (3, 1, 1) = 3 (via T1).
Sec. 2: Char-0
Differentiation
Tp X = Tp Wη kills ∂i P |Z 
=⇒ |Z| ≥ dim SZ ≥ d+m
d
(Lean 4 mechanized)

Hypothesis
Smooth X d ⊂ Pd+1
C
(d ≥ 1, D ≥ 2)
s-absorbing Gauss
−1
fibre Z = (γX
(η))red

Sharp Floor &
Minimal Degrees 
multη (X ∨ ) ≥ sd d+m
d
P
µ [T (p⊥ )]
Cη (X ∨ ) =
Z p η 
(D − 1)d ≥ sd d+m
d
Attained by C1–C3, S1–S3, T1

Sec. 2–3: Contact & Legendre
(ℓη |X )p ∈
ms+1
=⇒ µp ≥ sd
X,p
µ
Weierstrass: in(Φp ) P
= u0 p
∨
=⇒ multη (X ) = Z µp

Figure 1: Self-contained proof architecture of Version 2: characteristic-zero differentiation inside Wη
(mechanized in Lean 4) couples with order-(s + 1) contact, excellence/completion normalization, and
the Legendre–Weierstrass tangent-cone proof to yield Theorem 1.3 and the polar-Bézout minimaldegree bounds realized explicitly in Theorem 1.5.

Table 1: Seven explicit minimal-degree globally smooth hypersurfaces over Q attaining simultaneous
equality in Theorem 1.3(1)–(4), contrasted with Theorem 1.4’s general sufficient degree Dgen =
(s+2)Nd,m +1. All seven are globally certified smooth over C by exact integer Hilbert–Nullstellensatz
identities (Sections 5–6).
ID (d, m, s) Nd,m µp mult[W ] (X ∨ ) D = Dmin Dgen ∆D deg(X ∨ )
C1
C2
C3
S1
S2
S3
T1

(1, 1, 1)
(1, 2, 1)
(1, 1, 2)
(2, 1, 1)
(2, 2, 1)
(2, 1, 2)
(3, 1, 1)

2
3
2
3
6
3
4

1
1
2
1
1
4
1

2
3
4
3
6
12
4

4
6
6
3
4
5
3

7
10
9
10
19
13
13

−3
−4
−3
−7
−15
−8
−10

12
30
30
12
36
80
24

Section sing. type

Lean 4 cert.

2 × A1 (bitangent)
Smooth (all 3)
3 × A1 (tritangent)
Smooth (all 3)
2 × A2 (bi-inflect.)
Smooth (all 3)
3 × A1 (triangle)
Smooth (all 4)
6 × A1 (4 lines)
Sing. excl. + Py
3 × D4 (triple pts)
Sing. excl. + Py
4 × A1 (Cayley 3-fold) Smooth + Sing.

Relation to Version 1 and classical literature. The multiplicity–Milnor identity multη (X ∨ ) =
P
p∈Z µp and its tangent-cone refinement are classical results of Dimca [1, 2] and Parusiński [12],
recently applied by Dimca–Ilardi [3] to nodal hyperplane sections; the point-span tangent floor
in arbitrary characteristic appears in the author’s predecessor [5], and the F = f + yG extension
architecture adapts [4, 7]. Version 1 imported both |Z| ≥ Nd,m from [5] and the tangent-cone formula
from [2, Prop. 11.24] without self-contained proofs, omitted the d ≥ 1 quantifier in Section 1, gave
only existential constructions at D ≥ (s + 2)Nd,m + 1, and had no formal verification. Version 2
eliminates every external proof dependency, resolves Dmin explicitly for curves and low-degree
4


surfaces/threefolds, adds seven algebraically certified global hypersurfaces over Q, and accompanies
the proofs with standalone zero-import Lean 4.36.0 and AST-audited exact Python verification.

2

Self-Contained Binomial Floor, High Contact, and Rank Collapse

−1
Throughout this section, let d ≥ 1, D ≥ 2, m, s ≥ 1, and let Z = Zη = (γX
(η))red be the complete
d+1
d
reduced Gauss fibre of a smooth hypersurface X ⊂ PC over a tangent hyperplane Wη (η ∈ X ∨ ).
Note that Z is nonempty (since η ∈ X ∨ = γX (X)) and finite (established independently in Lemma 3.1
below, whose proof uses only smoothness of X and D ≥ 2).

Lemma 2.1 (Annihilator reversal). If Z is point-span s-osculating-absorbing for H m and a ∈
H 0 (X, IZ ⊗ H m ), then
m
ap ∈ ms+1
for every p ∈ Z.
X,p Hp
m
Conversely, if every section a ∈ H 0 (X, IZ ⊗ H m ) satisfies ap ∈ ms+1
X,p Hp for all p ∈ Z, then Z is
m
point-span s-osculating-absorbing for H .

Proof. Inside V = H 0 (X, H m ), the annihilator of SZ ⊂ V ∗ is precisely SZ⊥ = H 0 (X, IZ ⊗ H m ), while
d s (H m ) ⊂ V ∗ is Osc
d s (H m )⊥ = {a ∈ V : ap ∈ ms+1 H m }. For finite-dimensional
the annihilator of Osc
p
p
X,p p
s

s

d (H m )⊥ , which is the
d (H m ) ⊆ SZ holds if and only if S ⊥ ⊆ Osc
vector spaces, the inclusion Osc
p
p
Z
stated equivalence.

Proposition 2.2 (Order-(s + 1) contact along an absorbing Gauss fibre). Under the hypotheses of
Theorem 1.3, let ℓη ∈ H 0 (Pd+1 , O(1)) define Wη . Then
(ℓη |X )p ∈ ms+1
X,p Hp

for every p ∈ Z.

Proof. Every p ∈ Z lies on Wη because Wη = Tp X contains p. Fix p ∈ Z and choose a section
gp ∈ H 0 (X, H m−1 ) nonvanishing at p (taking gp = 1 ∈ H 0 (X, OX ) when m = 1, and restricting
a linear form not vanishing at p to the (m − 1)-th power when m ≥ 2). The product a =
(ℓη |X )gp ∈ H 0 (X, H m ) vanishes at every point of Z, so a ∈ H 0 (X, IZ ⊗ H m ). Lemma 2.1 yields
m−1 is a local generator (unit in a local trivialization), dividing by g
m
ap ∈ ms+1
p
X,p Hp . Since (gp )p ∈ Hp
gives (ℓη |X )p ∈ ms+1
H
.
p
X,p
We now prove the binomial cardinality and span-rank floor completely self-contained, eliminating
the external dependency on [5, Theorem 1.1] (which treats arbitrary characteristic on general
varieties) by exploiting the common tangent hyperplane Tp X = Tp Wη in characteristic zero.
Theorem 2.3 (Self-contained binomial floor in characteristic zero). Let d ≥ 1, D ≥ 2, and m, s ≥ 1.
−1
Assume Z = (γX
(η))red is point-span s-osculating-absorbing for the complete H m embedding. Then
the restriction map
evW,m : H 0 (Wη , OWη (m)) −→ H 0 (Z, OZ (m))
is injective. Consequently, without assuming D > m,
d+m
d

!

|Z| ≥ dimC SZ ≥ dimC H (Wη , OWη (m)) =
0

= Nd,m .

Proof. Since Z is finite and C is infinite, choose a hyperplane H∞ ⊂ Wη ∼
= Pd disjoint from Z,
0
defined by a linear form ℓ∞ ∈ H (Wη , OWη (1)). Dehomogenization with respect to ℓ∞ identifies
Wη \ H∞ ∼
= AdC with affine coordinates (u1 , . . . , ud ) and identifies H 0 (Wη , OWη (m)) with the space
C[u1 , . . . , ud ]≤m of polynomials of total degree at most m.
Suppose for contradiction that evW,m is not injective. Then the kernel contains a nonzero
polynomial P ∈ C[u1 , . . . , ud ]≤m vanishing at every p ∈ Z. Choose such a nonzero P of minimal
total degree k = deg(P ) ≤ m. Because Z is nonempty, P cannot be a nonzero constant, so k ≥ 1.
5


Form the degree-m homogenization Phom = ℓm−k
· homk (P ) ∈ H 0 (Wη , OWη (m)), whose affine
∞
dehomogenization on Wη \ H∞ is P (u1 , . . . , ud ). Because Wη ⊂ Pd+1 is a hyperplane, the restriction map H 0 (Pd+1 , O(m)) → H 0 (Wη , OWη (m)) is surjective; lift Phom to an ambient form
Pe ∈ H 0 (Pd+1 , O(m)) and restrict to X, setting a = Pe |X ∈ H 0 (X, H m ). Since Z ⊂ X ∩ Wη and P
vanishes on Z, we have a ∈ H 0 (X, IZ ⊗ H m ).
m
2
m
By Lemma 2.1 and s ≥ 1, ap ∈ ms+1
X,p Hp ⊆ mX,p Hp for every p ∈ Z. Lift ℓ∞ to a linear form
ℓe∞ on Pd+1 nonvanishing at every p ∈ Z. On the open neighborhood {ℓe∞ ̸= 0}, the regular function
fPe = Pe /ℓem
∞ has vanishing differential along Tp X at every p ∈ Z:
d(fPe)p Tp X = d(a/ℓem
∞ )p = 0

(p ∈ Z).

−1
Because p ∈ Z = (γX
(η))red , Wη is the embedded tangent hyperplane to X at p, so Tp X = Tp Wη
d+1
inside Tp P . Hence

dPp = d(fPe)p Tp Wη = d(fPe)p Tp X = 0

(p ∈ Z).

∂P
Therefore every first partial derivative ∂u
∈ C[u1 , . . . , ud ]≤k−1 (1 ≤ i ≤ d) vanishes at every point
i
p ∈ Z. Since deg(P ) = k ≥ 1, P contains a monomial cuα1 1 · · · uαd d with c ̸= 0 and αi ≥ 1 for some i.
∂P
Because char(C) = 0, the coefficient cαi is nonzero, so Q = ∂u
is a nonzero polynomial of degree
i
deg(Q) ≤ k − 1 < k ≤ m vanishing on Z, contradicting the minimality of k. Thus evW,m is injective.
Finally, because Z ⊂ X ∩ Wη , the ambient restriction H 0 (Pd+1 , O(m)) → H 0 (Z, OZ (m)) factors
both through the surjection H 0 (Pd+1 , O(m)) ↠ H 0 (Wη , OWη (m)) followed by evW,m , and through
H 0 (Pd+1 , O(m)) → H 0 (X, H m ) → H 0 (Z, H m |Z ). Hence

Im H 0 (X, H m ) → H 0 (Z, H m |Z ) ⊇ Im(evW,m ),


and taking dimensions yields |Z| = dimC H 0 (Z, H m |Z ) ≥ dimC SZ ≥ dimC H 0 (Wη , OWη (m)) =
Nd,m .
Remark 2.4 (Mechanized algebraic counterpart). Thecore algebraic deduction of Theorem 2.3—
the stars-and-bars dimension |basisPolys(d, m)| = d+m
d , the characteristic-zero partial-derivative
degree drop, strong induction on total degree (absorption_forces_zero), constructive integer
Gaussian elimination (exists_nonzero_kernel), and the resulting cardinality floor |Z| ≥ d+m
d
(absorbing_gauss_fibre_cardinality_floor)—is formally mechanized for all d, m ≥ 0 in Part III
of lean/DualSingularityMultiplicityFloors.lean.
Proposition 2.5 (Universal rank-term collapse on Gauss fibres). Let d ≥ 1, s ≥ 1, and m ≥ 2s + 1.
For any Gauss fibre Z ⊂ X ∩ Wη , the linear evaluation rank r1 (Z) := rk(H 0 (X, H) → H 0 (Z, H|Z ))
satisfies r1 (Z) ≤ d + 1, and
d+s
r1 (Z)
d

!

d+s
≤ (d + 1)
d

!

d+m
.
d
!

≤

Consequently, the rank-sensitive maximum in [4, Theorem 1.3] specializes identically to Nd,m on
every Gauss fibre.
Proof. Since d ≥ 1 and D ≥ 2, the hypersurface sequence 0 → OPd+1 (1 − D) → OPd+1 (1) → H → 0
∼
with H 1 (Pd+1 , O(1−D)) = 0 gives H 0 (Pd+1 , O(1)) −
→ H 0 (X, H) of dimension d+2. Because Z ⊂ Wη ,
the nonzero section ℓη |X lies in the kernel of H 0 (X, H) → H 0 (Z, H|Z ), so r1 (Z) ≤ (d + 2) − 1 = d + 1.


For the binomial inequality, it suffices to prove (d + 1) d+s
≤ d+2s+1
for all d, s ≥ 1, as d+m
d
d
d
is nondecreasing in m. At s = 1,
d+3
6
d

!

d+1
= (d + 3)(d + 2)(d + 1) ≥ 6(d + 1) = 6(d + 1)
d
2

6

!


since (d + 3)(d
+ 2) − 6(d + 1) =d(d − 1) ≥ 0 for all d ≥ 1. For the induction step s → s + 1, using

(n + 1) d+n+1
=
(d + n + 1) d+n
d
d , we multiply the desired inequality by (s + 1)(2s + 2)(2s + 3) > 0:
d+s+1
(s + 1)(2s + 2)(2s + 3)(d + 1)
d

!

d+s
= (2s + 2)(2s + 3)(d + s + 1) · (d + 1)
d

!

d + 2s + 1
≤ (2s + 2)(2s + 3)(d + s + 1)
,
d
!

while the right-hand side equals (s + 1)(d + 2s + 2)(d + 2s + 3) d+2s+1
. Comparing scalar factors
d
after dividing by s + 1 yields


(d + 2s + 2)(d + 2s + 3) − 2(2s + 3)(d + s + 1) = d(d − 1) ≥ 0

(d ≥ 1),

completing the induction. (This exact proof is formally verified for all d, s ≥ 1, m ≥ 2s + 1 as
rank_term_collapse_universal in Lean 4.)

3

Normalization Branches and Legendre–Weierstrass Multiplicity
and Tangent-Cone Proof

We now give a complete, self-contained proof of parts (1)–(5) of Theorem 1.3, establishing both the
analytic-branch correspondence via excellence and completion and the full Legendre–Weierstrass
proof of the multiplicity–Milnor and tangent-cone cycle identities for arbitrary isolated singularities
of X ∩ Wη .
Lemma 3.1 (Finite birational Gauss normalization and analytic branches). Let d ≥ 1 and D ≥ 2,
and let X d ⊂ Pd+1
be a smooth hypersurface of degree D. Then:
C
(1) X is integral, X ∨ = γX (X) ⊂ (Pd+1 )∨ is an irreducible hypersurface, and γX : X → X ∨ is
finite and birational, hence the normalization of X ∨ .
−1
(2) For every η ∈ X ∨ , the reduced fibre Zη = (γX
(η))red is finite and equals Sing(X ∩ Wη )
set-theoretically; in particular, every singularity of X ∩ Wη is isolated.

(3) The points p ∈ Zη are in canonical bijection with the irreducible analytic germs (branches)
Γp = (X ∨ , η)p of (X ∨ , η), and each restricted analytic germ γp : (X, p) → Γp is finite and
bimeromorphic (the analytic normalization of Γp ).
Proof. (1) From 0 → OPd+1 (−D) → OPd+1 → OX → 0 and H 1 (Pd+1 , O(−D)) = 0 (as d + 1 ≥ 2), we
have H 0 (X, OX ) = C, so the smooth scheme X is connected and therefore integral and normal. Since
X is smooth, the partial derivatives ∂0 F, . . . , ∂d+1 F have no common zero on X, so γX is a morphism
∗ O
∼
with γX
(Pd+1 )∨ (1) = OX (D − 1). Because D ≥ 2, OX (D − 1) is ample; a positive-dimensional fibre
−1
C ⊂ γX
(η) would force OX (D − 1)|C ∼
= OC , impossible on a positive-dimensional projective variety.
Hence γX is quasi-finite and projective, therefore finite. In particular dim X ∨ = dim X = d, so X ∨ is
an irreducible hypersurface. By characteristic-zero projective biduality [10, 8], over a general smooth
∨ the dual tangent hyperplane T X ∨ = p⊥ determines the unique contact point p ∈ X,
point η ∈ Xsm
η
so γX has generic degree 1 and is birational. Being finite, birational, and having normal source X,
γX : X → X ∨ is the normalization of X ∨ .
(2) A point p ∈ X ∩ Wη is singular in X ∩ Wη if and only if Tp X ⊆ Wη , i.e., Tp X = Wη , which is
precisely p ∈ Zη . Finiteness of γX implies Zη is finite, so every singularity of X ∩ Wη is isolated.
(3) Let A = OX ∨ ,η be the algebraic local ring and Ae = (γX∗ OX )η its integral closure in
Frac(A) = K(X). The maximal ideals of the semi-local ring Ae correspond bijectively to the points
p ∈ Zη , with localizations Aemp ∼
= OX,p . Since A is a localization of a finitely generated C-algebra,
A is excellent [11, Theorem 32.2] (see also [13, Ch. VIII]). Completion at mη commutes with finite
modules and normalization for excellent rings, yielding an injective finite normalization map
Ab ,→ Ae ⊗A Ab ∼
=

Y
p∈Zη

7

bX,p .
O


Q
bX,p ∼
bX,p
Each factor O
= C[[z1 , . . . , zd ]] is a regular local domain (hence integrally closed), so p∈Zη O
b Therefore the minimal primes qp of A
b correspond
is the normalization of the reduced ring A.
an
an
bijectively to p ∈ Zη . Because the convergent local ring A = OX ∨ ,η is also excellent with the
same completion Ab and faithful flat map Aan ,→ Ab [9, Ch. I], the minimal primes of Aan —that is,
the irreducible analytic branches Γp = (X ∨ , η)p —are in canonical bijection with p ∈ Zη , with finite
analytic normalization γp : (X, p) → Γp . Because γX is an isomorphism over a dense Zariski-open
∨ and Γ ̸⊂ X ∨ \ U ∨ (as dim Γ = d > dim(X ∨ \ U ∨ )), each γ is generically 1-to-1,
subset U ∨ ⊂ Xsm
p
p
p
hence bimeromorphic.

Lemma 3.2 (Local Milnor floor from vanishing order). Let d ≥ 1, let R = C{z1 , . . . , zd } with
maximal ideal m, and let h ∈ ms+1 (s ≥ 1) have an isolated critical point at the origin. Then
µ(h) = dimC R/


∂h
∂h
,...,
∂z1
∂zd


≥ sd .

Equality holds if the degree-(s + 1) initial homogeneous form hs+1 defines a smooth hypersurface in
Pd−1 (with the empty-locus convention when d = 1, i.e., hs+1 = cz1s+1 with c ̸= 0).
Proof. Let J = (h1 , . . . , hd ) ⊂ R be the Jacobian ideal (hi = ∂h/∂zi ). Isolatedness makes J mprimary. Because R is a d-dimensional regular local ring, the d generators of J form a system of
parameters and hence a regular sequence, so µ(h) = lengthR (R/J) = e(J, R) equals the Hilbert–
Samuel multiplicity of J. Since h ∈ ms+1 , we have J ⊆ ms , and monotonicity of Hilbert–Samuel
multiplicity gives
µ(h) = e(J, R) ≥ e(ms , R) = sd .
If V (hs+1 ) ⊂ Pd−1 is smooth (or d = 1 and hs+1 ̸= 0), then the d degree-s homogeneous forms
∂1 hs+1 , . . . , ∂d hs+1 have no common nontrivial zero in Cd , so they form a homogeneous regular
sequence in grm (R) = C[z1 , . . . , zd ] with dimC C[z1 , . . . , zd ]/(∂1 hs+1 , . . . , ∂d hs+1 ) = sd . By flatness
of the degeneration to the initial ideal (or equivalently in(J) = (∂1 hs+1 , . . . , ∂d hs+1 )), µ(h) = sd .
We now prove Dimca’s multiplicity–Milnor formula and weighted tangent-cone cycle formula
completely self-contained via the Legendre transform and Weierstrass preparation, valid for every
isolated singularity (ordinary or non-ordinary).
Theorem 3.3 (Self-contained Legendre–Weierstrass multiplicity and tangent-cone cycle). Let d ≥ 1,
D ≥ 2, and η ∈ X ∨ . For each point p ∈ Zη = Sing(X ∩ Wη ) with corresponding analytic branch
Γp = (X ∨ , η)p and Milnor number µp = µ(X ∩ Wη , p):
(1) In dual projective affine linear coordinates (u0 , u1 , . . . , ud ) centered at η = 0 such that p⊥ =
{u0 = 0}, the irreducible analytic germ Γp is defined by a monic Weierstrass polynomial of
degree exactly µp in u0 ,
µ

Φp (u0 , u1 , . . . , ud ) = u0 p +

µp
X

µ −k

ak (u1 , . . . , ud ) u0 p

,

k=1

whose coefficients satisfy ak (u′ ) ∈ (u1 , . . . , ud )k+1 for every 1 ≤ k ≤ µp .
µ

(2) Consequently, the initial homogeneous form of Φp at η = 0 is identically in(Φp ) = u0 p , so
Cη (Γp ) = µp Tη (p⊥ ) .

multη (Γp ) = µp ,


X

µp Tη (p⊥ ) .

(3) Summing over all p ∈ Zη gives
multη (X ∨ ) =

X

Cη (X ∨ ) =

µp ,

p∈Zη

p∈Zη

8


Proof. Fix p ∈ Zη . Choose projective homogeneous coordinates [x0 : x1 : · · · : xd : xd+1 ] on Pd+1
so that p = [1 : 0 : · · · : 0] and Wη = {xd+1 = 0}. On the projective affine chart x0 = 1, write
(z1 , . . . , zd , y) = (x1 /x0 , . . . , xd /x0 , xd+1 /x0 ) for the affine linear coordinates centered at p = 0, so
Wη = {y = 0}. On the dual affine chart centered at η = [0 : · · · : 0 : 1], a hyperplane near Wη has
equation
y + u1 z1 + · · · + ud zd + u0 = 0,
with dual affine linear coordinates (u0 , u′ ) = (u0 , u1 , . . . , ud ) ∈ Cd+1 centered at η = 0. In these dual
coordinates, a hyperplane passes through p = (0, . . . , 0) if and only if u0 = 0, so p⊥ = {u0 = 0} and
Tη (p⊥ ) = {u0 = 0}.
Because X is smooth at p with Tp X = Wη = {y = 0}, the holomorphic implicit function theorem
expresses the analytic germ (X, p) in these affine linear coordinates as a graph
y = h(z1 , . . . , zd ),

h ∈ m2 ⊂ R = C{z1 , . . . , zd },

where (X ∩ Wη , p) = {h(z) = 0} has an isolated singularity at 0 of Milnor number µp =
dimC R/(h1 , . . . , hd ) (hi = ∂h/∂zi ). The embedded tangent hyperplane to X at (z, h(z)) is
P
Y − h(z) − di=1 hi (z)(Zi − zi ) = 0. Therefore, the analytic Gauss normalization γp : (Cd , 0) → Γp ⊂
(Cd+1 , 0) is given exactly by the Legendre transform
ui = −hi (z)

(1 ≤ i ≤ d),

u0 =

d
X

zi hi (z) − h(z).

(1)

i=1

Let π : (Cd+1 , 0) → (Cd , 0) be the projection (u0 , u′ ) 7→ u′ . The composite π ◦ γp : (Cd , 0) →
d
(C , 0) is z 7→ (−h1 (z), . . . , −hd (z)). Because V (h1 , . . . , hd ) = {0} near 0, the Analytic Weierstrass

Finiteness Theorem [9, Ch. I, §1.8] makes R = C{z1 , . . . , zd } a finite module over S = C{u1 , . . . , ud }
via ui 7→ −hi (z). Since S is regular of dimension d and R is regular (hence Cohen–Macaulay) of
dimension d, the Auslander–Buchsbaum formula gives pdS (R) = d − depthS (R) = 0, so R is a free
S-module of rank
rkS (R) = dimC R/(u1 , . . . , ud )R = dimC R/(h1 , . . . , hd ) = µp .

Thus π ◦ γp is a finite holomorphic branched cover of degree µp . By Lemma 3.1(3), γp : (Cd , 0) → Γp
is finite and bimeromorphic (generic degree 1), and π −1 (0) ∩ Γp = {0} (as h1 (z) = · · · = hd (z) = 0
near 0 forces z = 0, hence u0 = 0). Therefore π|Γp : Γp → (Cd , 0) is a finite branched cover of degree
µp /1 = µp , and the Weierstrass Preparation Theorem gives a unique irreducible monic Weierstrass
polynomial defining Γp :
µ

Φp (u0 , u′ ) = u0 p +

µp
X

µ −k

ak (u′ ) u0 p

∈ S[u0 ],

ak (0) = 0.

k=1

Let ∆ ⊂ (Cd , 0) be the union of the branch locus of π ◦ γp and the discriminant locus of
the irreducible Weierstrass polynomial Φp (equivalently, uniting the branch locus of π ◦ γp with
the π-image of the non-isomorphism locus of γp ); since Φp is irreducible over S, ∆ is a proper
analytic subset (dim ∆ ≤ d − 1, with ∆ = {0} when d = 1). Its tangent cone C0 (∆) ⊂ Cd is a
proper algebraic subset, so Udir = Cd \ C0 (∆) is Zariski-open and dense in Cd . Fix any direction
v = (v1 , . . . , vd ) ∈ Udir and consider the punctured line u′ (t) = tv (0 < |t| < ε), which avoids
∆. Over this punctured disc, the µp preimages of tv under π ◦ γp lift to µp convergent Puiseux
curves z (α) (t) ∈ C{t1/r }d (1 ≤ α ≤ µp ) with z (α) (0) = 0 (as (π ◦ γp )−1 (0) = {0}). Setting t = τ r
yields genuine holomorphic germs z̃(τ ) = z (α) (τ r ) ∈ C{τ }d with z̃(0) = 0 and −hi (z̃(τ )) = τ r vi .
P
Differentiating ũ0 (τ ) = di=1 z̃i (τ )hi (z̃(τ )) − h(z̃(τ )) with respect to τ produces the exact Legendre
cancellation identity:
d
d
d
d
X
X
 X
dũ0 X
d
=
z̃i′ hi (z̃) +
hi (z̃(τ )) −
hi (z̃)z̃i′ = −
z̃i
z̃i (τ ) · rτ r−1 vi .
dτ
dτ
i=1
i=1
i=1
i=1

9

(2)


Because z̃(0) = 0, every component satisfies ordτ (z̃i ) ≥ 1, so ordτ (dũ0 /dτ ) ≥ 1 + (r − 1) = r. Since
ũ0 (0) = 0 and char(C) = 0, term-by-term integration gives ordτ (ũ0 ) ≥ r + 1, whence
(α)

ordt u0 (t) ≥ 1 +


1
>1
r

(1 ≤ α ≤ µp ).

Because γp is bimeromorphic and tv ∈
/ ∆ avoids the discriminant locus of Φp , the µp distinct preimages
(µ )
(1)
(1)
(µ
)
z (t), . . . , z p (t) map via u0 to the µp distinct roots u0 (t), . . . , u0 p (t) of Φp (u0 , tv) = 0. Vieta’s
(µ )
(1)
formula therefore expresses ak (tv) = (−1)k ek (u0 (t), . . . , u0 p (t)) for 1 ≤ k ≤ µp . Every monomial
of degree k in the roots has t-order strictly greater than k; since ak (tv) ∈ C{t} has integer order in t,
we obtain

ordt ak (tv) ≥ k + 1
for every v ∈ Udir .
′
Writing ak (u′ ) = ∞
j=0 ak,j (u ) into homogeneous components of degree j, the polynomial ak,j (v)
vanishes on the dense Zariski-open set Udir for all 0 ≤ j ≤ k, hence ak,j ≡ 0 for all 0 ≤ j ≤ k.
Therefore ak (u′ ) ∈ (u1 , . . . , ud )k+1 for every 1 ≤ k ≤ µp , proving (1).
µ −k
For (2), each non-leading term ak (u′ )u0 p (1 ≤ k ≤ µp ) has total order in (u0 , u1 , . . . , ud ) at least
(k + 1) + (µp − k) = µp + 1 > µp (verified in Lean 4 as legendre_weierstrass_order_dominance).
µ
Hence in(Φp ) = u0 p , which directly gives multη (Γp ) = µp and Cη (Γp ) = µp [{u0 = 0}] = µp [Tη (p⊥ )].
an
∼
For (3), the analytic local ring O(P
d+1 )∨ ,η = C{w1 , . . . , wd+1 } is a unique factorization domain.
By Lemma 3.1(3), the reduced hypersurface germ (X ∨ , η) is the union of the distinct irreducible
Q
e p.
analytic branches Γp (p ∈ Zη ), so its local defining equation factors up to a unit as Φ = p∈Zη Φ
an
d+1
∨
Taking the initial form in the coordinate-invariant graded ring grmη O(Pd+1 )∨ ,η ∼
= C[Tη ((P ) )] (an

P

e p differs from Φp by a linear change of coordinates fixing η that sends
integral domain), each factor Φ
⊥
e p ) = cp ℓµp (cp ̸= 0). Multiplying gives
Tη (p ) to {u0 = 0}, so in(Φ
p⊥

in(Φ) =

Y

e p) =
in(Φ

p∈Zη

yielding multη (X ∨ ) = deg in(Φ) =

Y
p∈Zη

p∈Zη µp and Cη (X

P

cp

 Y

µ

ℓp⊥p ,

p∈Zη

∨) = P
⊥
p∈Zη µp [Tη (p )].

Remark 3.4 (Sharp s-contact order and concrete Legendre–Weierstrass models). When h ∈ ms+1
has projectively smooth initial form hs+1 , ui = −hi (z) has homogeneous order s, so along generic
rays u′ = tv we have ordt (zi ) = 1/s, ordt (u0 ) = 1 + 1/s, and hence ak (u′ ) ∈ (u′ )⌈k(s+1)/s⌉ ⊆ (u′ )k+1
(verified as ordinary_legendre_sharp_order in Lean 4). Three concrete exact models verified over
Z in our Python suite illustrate Theorem 3.3 for both ordinary and non-ordinary singularities:
• 1D order-(s + 1) contact: h(z) = z s+1 (µ = s) gives (s + 1)s+1 us0 − (−1)s+1 ss us+1
= 0, with
1
s+1
s
s+1
in(Φ) = (s + 1) u0 and as ∈ (u1 ) .
• 2D A1 node: h(z1 , z2 ) = z12 + z22 (µ = 1) gives 4u0 − (u21 + u22 ) = 0, smooth branch with
in(Φ) = 4u0 .
• 2D non-ordinary A2 cusp: h(z1 , z2 ) = z12 + z23 (µ = 2) gives 432u20 − 216u21 u0 + (27u41 + 64u32 ) = 0,
1 4
4 3
where a1 = − 21 u21 ∈ (u′ )2 and a2 = 16
u1 + 27
u2 ∈ (u′ )3 , confirming in(Φ) = 432u20 even when h
is not ordinary!
Proposition 3.5 (Universal polar-Bézout and curve-Bézout minimal-degree obstructions). Let
d ≥ 1, D ≥ 2, and let X d ⊂ Pd+1
be a smooth degree-D hypersurface with tangent hyperplane Wη
C
and Zη = Sing(X ∩ Wη ). Then
X

µ(X ∩ Wη , p) ≤ (D − 1)d .

p∈Zη

If d = 1 and Zη is point-span s-osculating-absorbing for H m , then furthermore D ≥ (s + 1)|Zη | ≥
(s + 1)(m + 1).
10


Proof. Let f ∈ H 0 (Wη , OWη (D)) define X ∩ Wη ⊂ Wη ∼
= Pd . Since Zη = Sing(V (f )) is finite
(Lemma 3.1(2)), Bertini’s theorem supplies a hyperplane H∞ ⊂ Wη disjoint from Zη such that
V (f ) ∩ H∞ is smooth (when d = 1, H∞ is simply a point outside V (f )). Choose homogeneous
coordinates [w0 : w1 : · · · : wd ] on Wη with H∞ = {w0 = 0}. Consider the d polar hypersurfaces
Pi = {∂f /∂wi = 0} ⊂ Pd (1 ≤ i ≤ d), each of degree D − 1. On H∞ = {w0 = 0}, Euler’s identity
Pd
i=1 wi ∂i f |w0 =0 = Df |w0 =0 shows that any common zero of P1 , . . . , Pd on H∞ would be a singular
point of V (f ) ∩ H∞ , impossible. Thus P1 ∩ · · · ∩ Pd is contained in the affine chart {w0 = 1} ∼
= Ad ,
where its local intersection multiplicity at each p ∈ Zη is dimC OAd ,p /(∂1 f, . . . , ∂d f ) = µ(X ∩ Wη , p)
(because the projective closed subset P1 ∩ · · · ∩ Pd ⊂ Pd is disjoint from the hyperplane H∞ , it is
both affine and projective, hence 0-dimensional and finite). By Bézout’s theorem in Pd ,
X
p∈Zη

µ(X ∩ Wη , p) ≤

length OPd ,q /(∂1 f, . . . , ∂d f ) = (D − 1)d .

X


q∈P1 ∩···∩Pd

For d = 1, X is an irreducible plane curve of degree D ≥ 2, so Wη ̸⊂ X; Proposition 2.2 gives
intersection multiplicity Ip (X, Wη ) ≥ s + 1 at each p ∈ Zη , whence Bézout’s theorem yields
P
D = q∈X∩Wη Iq (X, Wη ) ≥ (s + 1)|Zη | ≥ (s + 1)(m + 1).
Proof of Theorem 1.3. Lemma 3.1(3) and Theorem 2.3 give part (1). Proposition 2.2 and Lemma 3.2
give part (2). Theorem 3.3(3) combined with (1) and (2) gives parts (3) and (4). Proposition 3.5
combined with (3) gives part (5).

4

Universal Simultaneous Sharpness via Prescribed Ordinary Jets

We now prove Theorem 1.4 for all d, m, s ≥ 1 and D ≥ (s + 2)Nd,m + 1. As acknowledged in Section 1,
the separator-interpolation and F = f + yG smooth-extension architecture adapts [4, 7]; we include
the full self-contained proof with explicit local trivialization hygiene and fat-point notation.
Fix a hyperplane W ∼
= Pd and choose N = Nd,m distinct points Z ⊂ W that are unisolvent for
OW (m), i.e.,
∼
H 0 (W, OW (m)) −−→ H 0 (Z, OZ (m)).
(3)
Such sets exist because the evaluation functionals of all points of W span H 0 (W, OW (m))∗ (extract
a basis; very ampleness of OW (m) separates distinct points).
Lemma 4.1 (Simultaneous jet surjectivity from linear separators). Let p1 , . . . , pt ∈ Pd be distinct
P
points and let a1 , . . . , at ≥ 0 be integers. For every integer k ≥ ti=1 (ai + 1) − 1, restriction to the
disjoint fat points (ai + 1)pi is surjective:
H 0 (Pd , OPd (k)) −→

t
M

H 0 (ai + 1)pi , O(k)|(ai +1)pi .


i=1

̸ j, pick a linear form ℓij ∈ H 0 (Pd , O(1)) vanishing at pj and nonzero at pi .
Proof. For each pair i =
Q
a +1
a +1
The product Pi = j̸=i ℓijj vanishes in mpjj for all j ̸= i and is a unit at pi . Multiplying Pi by
P
arbitrary degree-ai forms realizes all order-ai jets at pi in common degree k0 = tj=1 (aj + 1) − 1
while vanishing on (aj + 1)pj for j =
̸ i. Summing over i yields surjectivity in degree k0 ; multiplying
by a form of degree k − k0 nonvanishing at all pi yields surjectivity for all k ≥ k0 .
Fix local trivializations of OW (D) at each p ∈ Z, and for every p ∈ Z choose a homogeneous form
qp ∈ Syms+1 (mW,p /m2W,p ) whose projective zero locus in P(Tp W ) is smooth (projective smoothness
of V (qp ) is invariant under nonzero scalar rescaling, hence independent of the trivialization). Put
E = (s + 2)N and fix D ≥ E + 1. Lemma 4.1 (with ai = s + 1, t = N , k0 = E − 1 < D) yields a
section f0 ∈ H 0 (W, OW (D)) whose image in OW,p /ms+2
W,p (under the chosen trivialization) vanishes
s+1
modulo mW,p and has initial class qp . Set
V = H 0 W, I(s+2)Z (D) ,


A = f0 + V ⊂ H 0 (W, OW (D)).
11


Proposition 4.2 (Hyperplane section with exact prescribed singularities). There exists f ∈ A such
that V (f ) ⊂ W is smooth away from Z, while at every p ∈ Z it has an ordinary isolated singularity
of multiplicity s + 1 and Milnor number µp = sd .
Proof. Fix any q ∈ W \ Z. For each p ∈ Z, choose a linear form ℓp,q on W vanishing at p and
Q
0
nonzero at q, and put Aq = p∈Z ℓs+2
p,q . Then deg(Aq ) = E, Aq ∈ H (W, I(s+2)Z (E)), and Aq is a
unit on the first neighborhood 2q. Since D − E ≥ 1, multiplication by Aq maps H 0 (W, OW (D − E))
into V and surjects onto H 0 (2q, O2q (D)), which has dimension d + 1. Thus the affine subspace
{f ∈ A : jq1 (f ) = 0} has codimension d+1 in A. The incidence locus {(q, f ) ∈ (W \Z)×A : jq1 (f ) = 0}
therefore has dimension at most d + (dim A − d − 1) = dim A − 1. Its projection onto A is not dense;
choosing f ∈ A outside the closure of its image gives Sing(V (f )) = Z. Every f ∈ A has the same
(s + 1)-jet as f0 at each p ∈ Z, so Lemma 3.2 gives µp = sd .
Now embed W = V (y) ⊂ Pd+1 and lift f independently of y to H 0 (Pd+1 , O(D)). Set U =

H 0 (Pd+1 , O(D − 1)) and FG = f + yG for G ∈ U .

Proposition 4.3 (Smooth extension with exact Gauss fibre). Let d ≥ 1, D ≥ 2, and let f ∈
H 0 (W, OW (D)) satisfy Sing(V (f )) = Z (finite). Then there exists G ∈ U with G(p) ̸= 0 for all
p ∈ Z such that X = V (FG ) ⊂ Pd+1 is a smooth integral hypersurface with Sing(X ∩ W ) = Z and
−1
(γX
([W ]))red = Z.
Proof. On the (d + 1)-dimensional open affine set {y ̸= 0} ⊂ Pd+1 , multiplication by y is invertible
on first neighborhoods and O(D − 1) (D − 1 ≥ 1) surjects onto H 0 (2q, O2q (D − 1)) of dimension
d + 2. Thus for each q ∈ {y ̸= 0}, the affine condition jq1 (f + yG) = 0 has codimension d + 2 in U , so
the incidence over {y =
̸ 0} has dimension at most (d + 1) + (dim U − d − 2) = dim U − 1. Choosing
G ∈ U outside the closure of its projection and outside the finitely many hyperplanes {G(p) = 0}
(p ∈ Z) makes X = V (FG ) smooth on {y ̸= 0}.
On X ∩ W = V (f ) ⊂ W , at any q ∈ (X ∩ W ) \ Z the tangential first jet of f is nonzero
because q ∈
/ Sing(V (f )); at any p ∈ Z, the normal derivative ∂y FG (p) = G(p) ̸= 0. Hence
X is smooth everywhere, and integral by Lemma 3.1(1). Because X ∩ W = V (f ) has singular
locus exactly Z and no point outside W can have W as tangent hyperplane, Lemma 3.1(2) yields
−1
(γX
([W ]))red = Sing(X ∩ W ) = Z.
Proof of Theorem 1.4. Apply Propositions 4.2 and 4.3. Because D ≥ (s + 2)Nd,m + 1 > m (verified in Lean 4 as sufficient_degree_gt_m), the hypersurface sequence yields an isomorphism
∼
H 0 (Pd+1 , O(m)) −
→ H 0 (X, H m ). Let a ∈ H 0 (X, IZ ⊗ H m ) and let Q ∈ H 0 (Pd+1 , O(m)) be its
unique ambient lift. Because Q|Z = 0, unisolvence (3) forces Q|W = 0, so Q = yR for some
R ∈ H 0 (Pd+1 , O(m − 1)). At every p ∈ Z, the equation f + yG = 0 on X with G(p) ̸= 0 gives
s+1 m
y = −f /G ∈ ms+1
X,p with initial form −qp /G(p). Thus ap = (yR)|X,p ∈ mX,p Hp for all p ∈ Z, so
Lemma 2.1 proves point-span s-osculating absorption. Unisolvence gives |Z| = dimC SZ = Nd,m <
d+m+1
= h0 (X, H m ) (proper point span).
d+1
P
Theorem 3.3 with µp = sd yields mult[W ] (X ∨ ) = sd Nd,m and C[W ] (X ∨ ) = sd p∈Z [T[W ] (p⊥ )].
When s = 1, every µp = 1, so Theorem 3.3(1)–(2) implies that each branch Φp has multiplicity 1
(smooth) with distinct tangent hyperplanes T[W ] (p⊥ ) because the supports p ∈ Z are distinct.

5

Exact Minimal Ambient Degrees and Explicit Global Hypersurfaces Over Q

We now prove Theorem 1.5, closing the minimal-degree gap for plane curves in complete generality,
establishing a linear-degree surface family in P3 , and certifying seven concrete global hypersurfaces
over Q in P2 , P3 , P4 .

12


5.1

Exact resolution for plane curves: Dmin (1, m, s) = (s + 1)(m + 1)

Proof of Theorem 1.5(1). By Theorem 1.3(5), any smooth plane curve X 1 ⊂ P2 with an s-osculatingabsorbing Gauss fibre for H m satisfies D ≥ (s + 1)(m + 1). To realize equality explicitly over Q, let
D = (s + 1)(m + 1) ≥ 4 (as m, s ≥ 1) and define
f (x, z) =

m
Y

(x − kz)s+1 ,

Fm,s (x, z, y) = f (x, z) + y D + λyz D−1 ∈ Z[x, z, y],

k=0

with any integer λ ≥ 2mD−1 . We prove Xm,s = V (Fm,s ) ⊂ P2C is globally smooth:
• Case y = 0: ∂y Fm,s = λz D−1 = 0 forces z = 0 (since λ ̸= 0). Then ∂x Fm,s (x, 0, 0) = DxD−1 = 0
forces x = 0, impossible in P2 .
• Case y ̸= 0, z = 0: ∂x Fm,s (x, 0, y) = DxD−1 = 0 =⇒ x = 0, and then ∂y Fm,s (0, 0, y) =
Dy D−1 = 0 =⇒ y = 0, contradiction.
s+1 . A singular point
• Case y =
̸ 0, z ̸= 0: Set z = 1 and write f (x) = f (x, 1) = m
k=0 (x − k)
′
D−1
satisfies f (x) = 0, Dy
+ λ = 0, and (by Euler’s identity xFx + zFz + yFy = DF )

Q

0 = Fm,s (x, 1, y) = f (x) + y(y D−1 + λ) = f (x) +

D−1
λy.
D

D
f (x), and substituting into
If f (x) = 0, then y = 0, contradiction. Otherwise y = − (D−1)λ
D−1
Dy
+ λ = 0 yields
DD
λD = (−1)D
f (x)D−1 .
(4)
(D − 1)D−1

Now count all roots of f ′ (x) = 0 (degree D − 1 = s(m + 1) + m): each k ∈ {0, . . . , m} is a root
of multiplicity s (accounting for s(m + 1) roots), and by Rolle’s theorem there is at least one real
root strictly inside each open interval (k, k + 1) (0 ≤ k ≤ m − 1), accounting for all remaining m
roots. Hence every root r of f ′ (x) = 0 with f (r) ̸= 0 is real and lies in (0, m), so |r − k| < m for
every k ∈ {0, . . . , m}, whence |f (r)| < mD . Moreover, for all D ≥ 4,
DD
1
=D 1+
D−1
(D − 1)
D−1


D−1

< eD < 3D ≤ 2D

(with 3D ≤ 2D verified in Lean 4 as three_mul_le_two_pow). Hence for every λ ≥ 2mD−1 ,
λD ≥ 2D mD(D−1) >

DD
|f (r)|D−1 ,
(D − 1)D−1

making (4) impossible! Thus Xm,s is globally smooth in P2C .
s+1 ) has singular locus exactly Z =
Over W = V (y), the section Xm,s ∩ W = V ( m
k=0 (x − kz)
{[k : 1 : 0] : 0 ≤ k ≤ m} of size m + 1 = N1,m . Since D = (s + 1)(m + 1) ≥ 2(m + 1) > m,
∼
H 0 (P2 , O(m)) −
→ H 0 (Xm,s , H m ); Vandermonde unisolvence of m + 1 distinct points on P1 plus
y = −f /(y D−1 + λ) ∈ ms+1
X,pk (as λ ̸= 0) certifies point-span s-osculating absorption with proper point
m+2
∨ ) = s(m+1). Finally, (s+2)N
span m+1 < 2 , µpk = s, and mult[W ] (Xm,s
1,m +1−(s+1)(m+1) =
m + 2.

Q

5.2

Linear-degree surface family in P3 : Dmin (2, m, 1) ≤ m + 2

Proof of Theorem 1.5(2). Fix m ≥ 1 and choose m + 2 lines L0 , L1 , . . . , Lm+1 ⊂ W ∼
= P2 in general
Qm+1
position (no three concurrent). Let f = i=0 Li∈ H 0 (W, OW (m + 2)) have degree D = m + 2.
Its singular locus is precisely the set Z of m+2
= N2,m pairwise intersection points Li ∩ Lj
2
(0 ≤ i < j ≤ m + 1), each an ordinary double point (A1 node, µp = 1).
13


We verify unisolvence (3) of Z for H 0 (W, OW (m)) by induction on m ≥ 1. For m = 1, Z consists
of the three non-collinear vertices of a triangle,
unisolvent for linear forms. For m ≥ 2, suppose
m+2
0
Q ∈ H (W, OW (m)) vanishes on all 2 nodes. The line Lm+1 contains m + 1 points of Z (its
intersections with L0 , . . . , Lm ). Because deg Q = m < m + 1, Bézout’s theorem forces Lm+1 | Q, so
Q = Lm+1 Q′ with Q′ ∈ H 0 (W, OW (m − 1)). Since no three lines are concurrent, Lm+1 avoids all
m+1
pairwise intersections of L0 , . . . , Lm , so Q′ vanishes on all of them; by induction Q′ = 0, hence
2
Q = 0.
Now apply Proposition 4.3 with D = m + 2 > m to obtain a smooth degree-(m + 2) surface X = V (f + yG) ⊂ P3 with G(p) ̸= 0 for all p ∈ Z, exact Gauss fibre Z, order-2 contact

y = −f /G ∈ m2X,p , point-span 1-osculating absorption with proper span m+2
< m+3
2
3 , and
q

mult[W ] (X ∨ ) = m+2
1 + ⌈ m+2
2 . Combining this with Theorem 1.3(5) yields
2 ⌉ ≤ Dmin (2,√m, 1) ≤
√
m + 2. Evaluating the lower
√ bound gives Dmin (2, 1, 1) ≥ 1 + ⌈ 3⌉ = 3, Dmin (2, 2, 1) ≥ 1 + ⌈ 6⌉ = 4,
and Dmin (2, 3, 1) ≥ 1 + ⌈ 10⌉ = 5, matching m + 2 with exact equality for m = 1, 2, 3 (verified in
Lean 4 as polar_obstruction_S1, polar_obstruction_S2, polar_obstruction_S2_m3).


5.3


Seven explicitly certified minimal-degree hypersurfaces over Q

To provide concrete global equations requiring zero existential open choices, we exhibit and algebraically certify seven minimal-degree smooth hypersurfaces over Q, spanning d ∈ {1, 2, 3},
m ∈ {1, 2}, and s ∈ {1, 2}:
FC1 (x, z, y) = (x2 − z 2 )2 + y 4 + yz 3 ,

(d, m, s, D) = (1, 1, 1, 4),

FC2 (x, z, y) = x (x − z ) + y + yz ,

(d, m, s, D) = (1, 2, 1, 6),

FC3 (x, z, y) = (x − z ) + y + yz ,

(d, m, s, D) = (1, 1, 2, 6),

2

2

2

2 2

2 3

6

6

5

5

FS1 (x0 , x1 , x2 , y) = x0 x1 x2 + y(x20 + x21 + x22 + y 2 ),
FS2 (x0 , x1 , x2 , y) = x0 x1 x2 (x0 + x1 + x2 ) + y(x30 + 2x31 + 4x32 + y 3 ),
FS3 (x0 , x1 , x2 , y) = x0 x1 x2 (x0 x1 + x1 x2 + x2 x0 ) + y(x40 + x41 + x42 + y 4 ),
FT1 (x0 , x1 , x2 , x3 , y) = e3 (x0 , x1 , x2 , x3 ) + y(x20 + x21 + x22 + x23 + y 2 ),

(d, m, s, D) = (2, 1, 1, 3),
(d, m, s, D) = (2, 2, 1, 4),
(d, m, s, D) = (2, 1, 2, 5),
(d, m, s, D) = (3, 1, 1, 3),

where e3 (x0 , x1 , x2 , x3 ) = x0 x1 x2 + x0 x1 x3 + x0 x2 x3 + x1 x2 x3 is the Cayley 4-nodal cubic surface
in W = V (y) ∼
= P3 .
Algebraic certification of global smoothness over C. A homogeneous polynomial F ∈
Z[x0 , . . . , xd+1 ] defines a globally smooth hypersurface in Pd+1
if and only if the Jacobian ideal
C
(∂0 F, . . . , ∂d+1 F ) contains a power of every coordinate variable (Hilbert’s Nullstellensatz). For each
of the seven hypersurfaces and every coordinate xi , we construct explicit homogeneous integer
cofactors Aij ∈ Z[x0 , . . . , xd+1 ] and a positive integer ci > 0 satisfying the exact polynomial ring
identity
d+1
X
∂F
i
Aij
= ci xN
in Z[x0 , . . . , xd+1 ].
i
∂x
j
j=0
i
Any common zero of ∇F in Cd+2 must therefore satisfy ci xN
i = 0, hence xi = 0 for all i. For
instance, for the smooth cubic surface S1 (D = 3, N = 5, S3 -symmetric in (x0 , x1 , x2 )), just nine
nonzero terms certify both x50 and y 5 :

30x50 = (−45x20 y + 22x0 x1 x2 − 44x21 y) ∂0 FS1 + (−30x20 x2 + 77x0 x1 y) ∂1 FS1
+ (−8x20 x1 + 22x31 ) ∂2 FS1 + (30x30 − 22x0 x21 ) ∂y FS1 ,
30y 5 = (x30 − 2x0 y 2 ) ∂0 FS1 + (x20 x1 + 6x0 x2 y − 5x1 y 2 ) ∂1 FS1
+ (−2x20 x2 − 5x2 y 2 ) ∂2 FS1 + (−2x20 y + 10y 3 ) ∂y FS1 ,
and permuting (x0 , x1 , x2 ) gives 30x51 , 30x52 ∈ (∇FS1 ). Similarly, for the bitangent quartic C1,
12x7 = (3x4 +3x2 z 2 −16z 2 y 2 −12zy 3 )∂x FC1 −16xzy 2 ∂z FC1 +12x3 z∂y FC1 , alongside explicit identities
14


for 687z 7 and 2748y 7 . All seven hypersurfaces’ complete Nullstellensatz certificates (exponents
N = 7, 13, 13, 5, 9, 13, 6) are archived in data/nullstellensatz_certificates.json, verified over
Z in src/verify_dual_multiplicity_exact.py, and checked in Lean 4 for C1, C2, C3, S1, T1.
Algebraic certification of exact Gauss fibres and minimal degrees. For every instance we
certify that Sing(X ∩ W ) = Z with zero extraneous points in W (C):
• C1, C2, C3 (d = 1): The univariate sections (x−z)2 (x+z)2 , x2 (x−z)2 (x+z)2 , and (x−z)3 (x+z)3
are explicitly factored into pairwise distinct linear forms, so Sing(V (f )) = Z is immediate
(|Z| = 2, 3, 2), G(p) = 1 ̸= 0, and D = (s + 1)(m + 1) = Dmin .
• S1 (d = 2, m = 1, s = 1, D = 3): ∇(x0 x1 x2 ) = (x1 x2 , x0 x2 , x0 x1 ) directly defines
the three

coordinate vertices Z = {e0 , e1 , e2 }, with G(p) = 1, local quadric Hessian det 01 10 = −1 ̸= 0
(µp = 1), and simple normal-crossing triple point of X ∨ (deg X ∨ = 12).
• S2 (d = 2, m = 2, s = 1, D = 4, smooth quartic K3 surface): fS2 = x0 x1 x2 (x0 + x1 + x2 )
has Z = {e0 , e1 , e2 , [1 : −1 : 0], [1 : 0 : −1], [0 : 1 : −1]} (|Z| = 6). The exact 5-term and 7-term
ideal identities
4x20 x21 x22 = (3x30 + 8x20 x1 )∂0 fS2 − (9x20 x1 + 4x0 x21 )∂1 fS2 + 3x20 x2 ∂2 fS2
and 4(xi xj (x0 + x1 + x2 ))2 ∈ (∇fS2 ) (0 ≤ i < j ≤ 2) prove algebraically that at every singular
point of V (fS2 ) in P2 (C), at least two of the four linear forms {x0 , x1 , x2 , x0 + x1 + x2 } vanish,
so Sing(V (fS2 )) = Z. Moreover GS2 (Z) = {1, 2, 4, −1, −3, −2} (all nonzero), and the 6 × 6 conic
evaluation matrix has full rank 6 over Q (det ̸= 0).
• S3 (d = 2, m = 1, s = 2, D = 5, proving Dmin (2, 1, 2) = 5): fS3 = x0 x1 x2 (x0 x1 + x1 x2 + x2 x0 )
has the exact 6-term identity
5x30 x31 = (−13x20 − 10x0 x1 )∂0 fS3 + (2x0 x1 + 5x21 )∂1 fS3 + (5x0 x1 + 12x0 x2 )∂2 fS3 ,
and by S3 -symmetry 5(xi xj )3 ∈ (∇fS3 ) for all i < j, proving Sing(V (fS3 )) = {e0 , e1 , e2 } = Z
in P2 (C). At e0 (x0 = 1), fS3 (1, x1 , x2 ) = x1 x2 (x1 + x2 ) + x21 x22 has initial binary cubic
q(u, v) = u2 v + uv 2 of discriminant ∆(q) = 1 ̸= 0 (three distinct lines: an ordinary D4
triple point with µp = 22 = 4). Together with GS3 (Z) = {1, 1, 1} and the polar obstruction
(4 − 1)2 = 9 < 12 = 22 32 (polar_obstruction_S3), this proves Dmin (2, 1, 2) = 5 with
mult[W ] (X ∨ ) = 12.
• T1 (d = 3, m = 1, s = 1, D = 3, Cayley-section cubic threefold proving Dmin (3, 1, 1) = 3):
fT1 = e3 (x0 , x1 , x2 , x3 ) satisfies the exact 8-term identity
3x20 x21 = (−x20 − x0 x1 )∂0 fT1 + (−x0 x1 − x21 )∂1 fT1 + (2x0 x1 + x0 x2 + x1 x2 )∂2 fT1 + x0 x1 ∂3 fT1 ,
and by S4 -symmetry 3(xi xj )2 ∈ (∇fT1 ) for all six pairs 0 ≤ i < j ≤ 3, proving Sing(V (fT1 )) =
{e0 , e1 , e2 , e3 } = Z in P3 (C). At e0 (x0 = 1), the initial quadric x1 x2 + x1 x3 + x2 x3 has Hessian
0 1 1
determinant det 1 0 1 = 2 ̸= 0 (A1 node, µp = 1). Combined with GT1 (Z) = {1, 1, 1, 1}
110

and (2 − 1)3 = 1 < 4 = 13 43 (polar_obstruction_T1), this proves Dmin (3, 1, 1) = 3 with
mult[W ] (X ∨ ) = 4.


6

Formal Verification in Lean 4.36.0 and Exact Z/Q Certification

To ensure machine-checked auditability of every algebraic, combinatorial, and certificate-level claim,
this release ships two complementary verification suites whose exact scope is summarized in Table 2.

15


Standalone zero-import Lean 4.36.0 formalization. The file lean/DualSingularity
MultiplicityFloors.lean (2,258 lines, zero imports, compiled with lean -DwarningAsError=
true) contains 145 formally verified theorems with zero sorry, zero Lean.ofReduceBool, and
zero custom axioms: 45 theorems depend on no axioms at all (including all 18 polynomial
Nullstellensatz and singular-locus certificate theorems cert_*, all 5 polar-Bézout obstructions,
and all 3 local Hessian/discriminant invariants), 30 depend only on [propext] (including
monomEval_single_coord_zero, monomEval_pair_zero, spEval_spMulTerm, linComb_append,
dot_append, and findNonZeroIdx_some), 67 depend only on [propext, Quot.sound] (including rank_term_collapse_universal, absorption_forces_zero, basisPolys_length, dual_
multiplicity_floor, nullstellensatz_monom_vanishes, and all 8 global_smooth_* and exact_
sing_locus_* theorems over arbitrary CharZeroDomain), and 3 depend on the standard core
axioms [propext, Classical.choice, Quot.sound] (basisPolys_linIndep, exists_nonzero_
kernel, and absorbing_gauss_fibre_cardinality_floor), with verbatim #print axioms output
archived in data/lean_axioms_audit.txt. Rather than checking arithmetic instances, the file
constructs a recursive multivariate polynomial ring MPoly d over Z, formal partial
derivatives deriv,
d+m
a constructive monomial basis basisPolys d m of proved cardinality d , constructive integer
Gaussian elimination
(exists_nonzero_kernel), and proves the full universal cardinality floor

|Z| ≥ d+m
(absorbing_gauss_fibre_cardinality_floor),
the universal rank-collapse inequality
d
for all d, s ≥ 1 and m ≥ 2s + 1, and an abstract characteristic-zero integral domain interpreter
(CharZeroDomain) certifying global smoothness of C1, C2, C3, S1, T1 (x0 , y) and singular-locus
exclusion for T1, S3, S2 over every characteristic-zero domain (including C).
AST-audited zero-float Python verifier. The script src/verify_dual_multiplicity_
exact.py and its side-effect-free test suite tests/test_dual_multiplicity_exact.py pass a
built-in AST audit with AST_AUDIT = (0, 0, 0) (zero float literals, zero float() calls, zero
imports of math/numpy/scipy/random) and 6/6 passing pytest -v -W error checks. It independently verifies all 26 coordinate Nullstellensatz smoothness identities across all seven hypersurfaces
(C1–C3, S1–S3, T1), all 13 singular-locus exclusion identities, all unisolvent rational ranks and
determinants, symbolic dehomogenization and direct local initial-form, Hessian-determinant, and
cubic-discriminant extraction from F at every p ∈ Z, all 7 Legendre–Weierstrass dual-branch models,
4 simplex unisolvence matrices, 5 Fermat Jacobian quotients, 105 multiplicity-floor grid cases (plus
explicit s > m assertions for (1, 1, 2) and (2, 1, 2) in pytest), and 100 rank-collapse cases, writing
deterministic JSON to data/verification_report.json.
Transparent formalization boundary. Complex analytic and scheme-theoretic arguments—
specifically, excellence/completion of OX ∨ ,η (Lemma 3.1), Auslander–Buchsbaum freeness and
Weierstrass/Puiseux parametrization over C (Theorem 3.3), Bertini’s theorem (Proposition 3.5),
and Zariski incidence dimension counts (Propositions 4.2–4.3)—are proved in full rigor in prose in
Sections 2–5, not mechanized in Mathlib. Full-coordinate Nullstellensatz smoothness certificates
for S2 and S3 (which have 111–249 sparse terms with 69–128-bit integer coefficients) are verified in
exact Z arithmetic by Python (their singular-locus exclusion certificates are also verified in Lean 4).

7

Context, Limitations, and Open Problems

The dual-multiplicity identity multη (X ∨ ) = p∈Zη µp and its tangent-cone refinement belong
to the classical projective-duality framework of Dimca [1, 2], Parusiński [12], Kleiman [10], and
Gelfand–Kapranov–Zelevinsky [8], with recent nodal applications by Dimca–Ilardi [3]. The author’s
predecessor preprints [5, 4] and proof notes [6, 7] are direct authorial antecedents rather than
independent external validation; Version 2 makes the present manuscript fully self-contained over
C while adding exact minimal-degree theory, explicit global hypersurfaces over Q, and formal
verification.
Several natural limitations and open directions remain:
P

16


Table 2: Exact 1:1 map between paper results and machine-checked Lean 4.36.0 / exact-Z/Q Python
artifacts.
Manuscript claim

Lean 4.36.0 theorem

Exact Python / Scope

Stars-and-bars

dim H 0 (Pd , O(m)) = d+m
d
Char-0 absorption-vanishing
induction (Thm. 2.3)
Universal binomial
floor

|Z| ≥ d+m
(Thm.
1.3(1))
d
Universal rank-term collapse
(Prop. 2.5)
Multiplicity floor &
fat-point colength
(Thm. 1.3(3))
Legendre–Weierstrass order
dominance (Thm. 3.3)
Fermat Jacobian quotient
µ = sd (Lem. 3.2)
Plane-curve
Dmin = (s + 1)(m + 1)
(Thm. 1.5(1))
Surface linear-degree &
polar obstructions
(Thm. 1.5(2)–(3))
Global smoothness over C
(Sec. 5.3)
Exact Gauss-fibre exclusion
& local invariants (Sec. 5.3)

basisPolys_length, sumChooseColumn_eq

comb_exact, monomials_le

exists_deriv_ne_zero_of_pos_deg,
absorption_forces_zero
exists_nonzero_kernel, basisPolys_linIndep,
absorbing_gauss_fibre_cardinality_floor
rank_term_collapse_universal (all
d, s ≥ 1, m ≥ 2s + 1)
dual_multiplicity_floor, fat_point_
colength_sum

Prose over C; Lean over Z
Full-rank checks for all 7
examples
100 grid checks in verify_
*.py
105 grid cases

legendre_weierstrass_order_dominance,
ordinary_legendre_sharp_order
fermatStandardMonoms_length

7 exact dual models
(A1 , A2 , As )
5 Fermat fixtures

curve_minimal_degree_lower_bound, curve_
minimal_degree_gap, three_mul_le_two_pow

C1, C2, C3 certified

surface_linear_degree_beats_general, polar_
obstruction_{S1,S2,S2_m3,S3,T1}

All 7 minimal obstructions

global_smooth_{C1,C2,C3,S1}, global_smooth_
T1_x0_y (over every CharZeroDomain)
exact_sing_locus_{T1_pair,S3_pair,S2_
triple}, local_hessian_det_*, local_cubic_
disc_S3_nonzero

All 7 (C1–C3, S1–S3, T1)
All 13 exclusion identities +
Hessians

(i) Positive characteristic: Theorem 1.3 works over C (characteristic zero). In positive characteristic
p > 0, both the minimal-degree derivative drop in Theorem 2.3 and reflexivity/biduality of the
Gauss map can fail via inseparable morphisms and wild ramification; characterizing modular
analogues remains open.
(ii) Scheme-theoretic Gauss fibres: Zη denotes the complete reduced Gauss fibre. The scheme−1
theoretic fibre γX
(η) is nonreduced whenever any µp ≥ 2 (having local length µp along each
branch); classifying its full scheme structure under osculating absorption is open.
(iii) Exact minimal degrees for general
(d, m, s): Theorem 1.5 determines Dmin (1, m, s) = (s + 1)(m +
q
1) completely, bounds 1 + ⌈ m+2
2 ⌉ ≤ Dmin (2, m, 1) ≤ m + 2 (exact for m = 1, 2, 3), and proves
Dmin (2, 1, 2) = 5 and Dmin (3, 1, 1) = 3. Closing the asymptotic gap between the polar-Bézout
lower bound Ω(s m) and Dmin (d, m, s) for general d ≥ 2 (in particular determining whether
Dmin (2, 4, 1) is 5 or 6) remains open.


(iv) Tangent-cone normal crossings and equality classification: For s = 1, the tangent cone is a
reduced arrangement of Nd,m distinct hyperplanes; it is a simple normal-crossing divisor only
when Nd,m ≤ d + 1 and the points of Z are linearly independent (as in C1, S1, T1). Classifying
all configurations achieving equality in Theorem 1.3 remains open.

References
[1] Alexandru Dimca. Milnor numbers and multiplicities of dual varieties. Revue Roumaine de
Mathématiques Pures et Appliquées, 31(6):535–538, 1986.
[2] Alexandru Dimca. Topics on Real and Complex Singularities. Advanced Lectures in Mathematics.
Friedr. Vieweg & Sohn, Braunschweig, 1987.
17


[3] Alexandru Dimca and Giovanna Ilardi. On the duals of smooth projective complex hypersurfaces.
Publicacions Matemàtiques, 68:431–438, 2024.
[4] Lluis Eriksson. Exact floors and proper-span extremizers for higher osculating absorption.
AIRR.SCIENCE record ARR-2026-66Q8M61AA196T8BC, version 2, 2026.
[5] Lluis Eriksson. The exact rank floor for point-span tangent absorption in arbitrary characteristic.
AIRR.SCIENCE record ARR-2026-2MHNZRRJP49Y9SWP, version 3, 2026.
[6] Lluis Eriksson. The ordinary gauss map is finite birational, 2026. Proof note B218.
[7] Lluis Eriksson. Special gauss fibers can be arbitrarily large, 2026. Proof note B219.
[8] I. M. Gelfand, M. M. Kapranov, and A. V. Zelevinsky. Discriminants, Resultants, and
Multidimensional Determinants. Birkhäuser, Boston, 1994.
[9] Gert-Martin Greuel, Christoph Lossen, and Eugenii Shustin. Introduction to Singularities and
Deformations. Springer Monographs in Mathematics. Springer, Berlin, 2007.
[10] Steven L. Kleiman. Tangency and duality. In Proceedings of the 1984 Vancouver Conference
in Algebraic Geometry, volume 6 of CMS Conference Proceedings, pages 163–225. American
Mathematical Society, 1986.
[11] Hideyuki Matsumura. Commutative Ring Theory, volume 8 of Cambridge Studies in Advanced
Mathematics. Cambridge University Press, Cambridge, 1986.
[12] Adam Parusiński. Multiplicity of the dual variety. Bulletin of the London Mathematical Society,
23(5):429–436, 1991.
[13] Oscar Zariski and Pierre Samuel. Commutative Algebra, Volume II, volume 29 of Graduate
Texts in Mathematics. Springer, 1975.

18

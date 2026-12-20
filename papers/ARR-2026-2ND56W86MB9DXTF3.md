# Resolution of the Gioan, Sol, and Subsol Conjectures on Simplex Orientations from Coordinate Orderings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2ND56W86MB9DXTF3/](https://airr.science/papers/ARR-2026-2ND56W86MB9DXTF3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2ND56W86MB9DXTF3/ARR-2026-2ND56W86MB9DXTF3-v1.pdf](https://airr.science/papers/ARR-2026-2ND56W86MB9DXTF3/ARR-2026-2ND56W86MB9DXTF3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2ND56W86MB9DXTF3` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem170
- **AIRR-RATING-1.4 Screening:** 7.70/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262nd56w86mb9dxtf3.v1](https://n2t.net/ark:/77985/a1arr20262nd56w86mb9dxtf3.v1)

## How to Cite

> Lluis Eriksson (2026). Resolution of the Gioan, Sol, and Subsol Conjectures on Simplex Orientations from Coordinate Orderings. AIRR.SCIENCE, ARR-2026-2ND56W86MB9DXTF3 (v1). https://airr.science/papers/ARR-2026-2ND56W86MB9DXTF3/

```bibtex
@article{arr_2026_2nd56w86mb9dxtf3,
  author  = {Lluis Eriksson},
  title   = {{Resolution of the Gioan, Sol, and Subsol Conjectures on Simplex Orientations from Coordinate Orderings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2ND56W86MB9DXTF3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2ND56W86MB9DXTF3/},
}
```

## Abstract

Given n = d + 1 points in ^d together with a linear ordering of the points along each of the d coordinate axes, Gioan, Sol, and Subsol (2016, arXiv:1602.01641; preliminary conference version CCCG 2011) asked when these coordinate orderings alone determine affine independence and the orientation of the resulting simplex, that is, the strict sign of the associated (d+1) (d+1) affine determinant (M_,). After solving dimensions d \2,3\, they formulated two general conjectures for arbitrary linear ordering configurations in all dimensions d 1: Conjecture~1 asserts that is fixed if and only if is formally fixed (admitting a constant-sign multivariate polynomial expression in the pairwise coordinate differences x_e,b-x_f,b), and Conjecture~2 asserts that is fixed if and only if is formally fixed by inductive cofactor expansion. We resolve both conjectures unconditionally in every dimension d 1. First (Theorem~ thm:conj1), we prove Conjecture~1 in all dimensions d 1 (n = d+1 2) via an exact adjacent-gap multilinear expansion of (M_,) whose coefficients are the (0,1) cut-matrix determinants c_ (t) (t \1,,d\^d): a linear ordering configuration is fixed if and only if all nonzero c_ (t) share a common strict sign, which directly yields a constant-sign unit-coefficient formal expression in adjacent differences. Second (Theorem~ thm:conj2), we disprove Conjecture~2 in every dimension d 4 (n 5), establishing the sharp dimension threshold d 3 (true, by Gioan, Sol, and Subsol) versus d 4 (false). Our explicit infinite family (d = m + 4 4) reduces every cut determinant via a unimodular cycle-edge change of basis and a directed-forest Schur complement to a 3 3 determinant whose rows lie in explicit nonnegative integer cones with all 9 basis cross products in \0,1\^3, proving c_ (t) \0,1,2,3\ with explicit unit witness +1; hence is fixed for every d 4. Third (Theorem~ thm:proj-spec

## Full Text

AIRR.SCIENCE · ARR-2026-2ND56W86MB9DXTF3 v1 [Mathematics] 20 Dec 2026

RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES ON
SIMPLEX ORIENTATIONS FROM COORDINATE ORDERINGS
LLUIS ERIKSSON
Abstract. Given n = d + 1 points in Rd together with a linear ordering of the points along each
of the d coordinate axes, Gioan, Sol, and Subsol (2016, arXiv:1602.01641; preliminary conference
version CCCG 2011) asked when these coordinate orderings alone determine affine independence
and the orientation of the resulting simplex, that is, the strict sign of the associated (d + 1) × (d + 1)
affine determinant det(ME,B ). After solving dimensions d ∈ {2, 3}, they formulated two general
conjectures for arbitrary linear ordering configurations C in all dimensions d ≥ 1: Conjecture 1
asserts that C is fixed if and only if C is formally fixed (admitting a constant-sign multivariate
polynomial expression in the pairwise coordinate differences xe,b − xf,b ), and Conjecture 2 asserts
that C is fixed if and only if C is formally fixed by inductive cofactor expansion.
We resolve both conjectures unconditionally in every dimension d ≥ 1. First (Theorem 2.1),
we prove Conjecture 1 in all dimensions d ≥ 1 (n = d + 1 ≥ 2) via an exact adjacent-gap multilinear expansion of det(ME,B ) whose coefficients are the (0, 1) cut-matrix determinants cC (t) ∈ Z
(t ∈ {1, . . . , d}d ): a linear ordering configuration C is fixed if and only if all nonzero cC (t) share
a common strict sign, which directly yields a constant-sign unit-coefficient formal expression in
adjacent differences. Second (Theorem 3.3), we disprove Conjecture 2 in every dimension d ≥ 4
(n ≥ 5), establishing the sharp dimension threshold d ≤ 3 (true, by Gioan, Sol, and Subsol) versus
d ≥ 4 (false). Our explicit infinite family Cd (d = m + 4 ≥ 4) reduces every cut determinant via a
unimodular cycle-edge change of basis and a directed-forest Schur complement to a 3 × 3 determinant whose rows lie in explicit nonnegative integer cones with all 9 basis cross products in {0, 1}3 ,
proving cCd (t) ∈ {0, 1, 2, 3} with explicit unit witness +1; hence Cd is fixed for every d ≥ 4. Third
(Theorem 4.1), we determine the exact projection spectrum of Cd for every d ≥ 4: out of the d(d+1)
induced (d − 1)-dimensional projections, exactly 2d + 2 are fixed (the 2d extreme pairs plus two
non-extreme pairs) and all remaining d2 − d − 2 are non-fixed, leaving at most 3 fixed projections
per vertex and refuting both Conjecture 2 and the higher-dimensional all-projections-fixed necessity
criterion. Fourth (Theorem 5.1), an exact-integer exhaustive classification of all 5,097 equivalence
classes in dimension d = 4 (matching OEIS A201973) shows that exactly 36 classes are fixed (19
formally fixed by expansion and 17 counterexamples to Conjecture 2), identifies C4 as the unique
fixed class attaining the minimum count of 10 fixed projections, and exhibits exactly 5 non-fixed
classes whose 8 extreme projections are all fixed, showing that the higher-dimensional analogue of
the extreme-vertex non-fixity characterization also fails at d = 4. All finite 3 × 3 and 2 × 2 cyclecontraction determinant bounds (over the indexed cut-and-root case lists), the C4 and N4 witness
certificates, and the general dominance inequality of Theorem 2.1(c) are additionally formalized in
pure-Init Lean 4.36.0 alongside zero-float Python and 50-digit mpmath verification scripts.

1. Introduction
Let E = {e1 , . . . , en } be a finite set of n = d + 1 ≥ 2 point labels and let B = {b1 , . . . , bd } be
an ordered set of d ≥ 1 coordinate axes. A linear ordering configuration C = (<b1 , . . . , <bd ) on
(E, B) specifies a strict linear ordering <bk on E for each coordinate bk ∈ B. A real point realization
X = (xe,b )e∈E, b∈B ∈ Rn×d satisfies C if xe,bk < xf,bk whenever e <bk f ; we denote by R(C) ⊂ Rn×d
the nonempty open convex cone of all realizations satisfying C.
Consider the generic (d + 1) × (d + 1) affine orientation matrix
1

1

xe1 ,b1

.
 ..

xe2 ,b1
..
.

xe1 ,bd

xe2 ,bd



(1)

ME,B (X) = 

···
1
· · · xen ,b1 

.
.. 
..
.
. 
· · · xen ,bd


Following Gioan, Sol, and Subsol [3, 6], a linear ordering configuration C is called fixed if
det(ME,B (X)) has the same strict sign (> 0 everywhere, or < 0 everywhere) for all X ∈ R(C);
Date: December 19, 2026.
1


2

LLUIS ERIKSSON

otherwise C is non-fixed. By Lemma 1 of [6], C is non-fixed if and only if there exist X + , X − ∈ R(C)
with det(ME,B (X + )) > 0 and det(ME,B (X − )) < 0, equivalently if and only if there exists X 0 ∈ R(C)
with det(ME,B (X 0 )) = 0. Two linear ordering configurations on (E, B) are equivalent if they coincide up to a permutation of E (relabeling points), a permutation of B (reordering coordinates),
and reversing any subset of the coordinate orderings <bk (reflecting coordinate axes).
Motivated by oriented matroid encodings of three-dimensional anatomical landmark configurations [1, 5, 7], and contrasting this setting with classical sign-nonsingular (SNS) matrices [2], Gioan,
Sol, and Subsol [6] introduced two symbolic notions of fixity for a linear ordering configuration C:
• Formal fixity. Each pairwise coordinate difference xe,b − xf,b (e ̸= f , b ∈ B) carries a formal
sign σC (xe,b − xf,b ) ∈ {+, −} (+ if f <b e, − if e <b f ). A formal expression of the polynomial
det(ME,B ) as a sum (or difference) of unit-coefficient multivariate monomials in the symbols
xe,b − xf,b is evaluated under the sign arithmetic + · + = − · − = +, + · − = − · + = −,
+ + + = + − (−) = +, − + (−) = − − (+) = −, and + + (−) = ?, with any operation involving
? yielding ?. The configuration C is formally fixed if det(ME,B ) admits such a formal expression
whose formal sign belongs to {+, −}.
• Formal fixity by expansion. For any distinct ei , ej ∈ E, subtracting column ej from column ei
and expanding along column ei gives
(2)

det(ME,B ) =

d
X

(−1)i+k+1 (xei ,bk − xej ,bk ) det ME\{ei }, B\{bk } .


k=1

Let Ci,k denote the (d − 1)-dimensional configuration induced by C on (E \ {ei }, B \ {bk }) by
restricting each remaining ordering to E\{ei }. The configuration C is formally fixed by expansion
if there exists a pair (ei , ej ) (ei ̸= ej ) such that every induced configuration Ci,k (1 ≤ k ≤ d) is
fixed with sign σCi,k ∈ {+, −} and all d products (−1)i+k+1 σC (xei ,bk − xej ,bk ) σCi,k (1 ≤ k ≤ d)
have the same sign.
Observations 1 and 2 of [6] note the immediate implications
formally fixed by expansion =⇒ fixed,

formally fixed =⇒ fixed.

In dimensions d = 2 (n = 3) and d = 3 (n = 4), Gioan, Sol, and Subsol proved that all three
notions coincide (Theorems 2 and 3 of [6]), and further proved for d = 3 that C is non-fixed
if and only if some e ∈ E is extreme (minimal or maximal) in some <b with non-fixed induced
projection (E \ {e}, B \ {b}) (Theorem 4 of [6], converse to the all-dimension Lemma 3 of [6]), and
that every fixed configuration in d = 3 has at least one vertex whose induced projections are all
fixed (Proposition 4 of [6]). They posed the following two general conjectures for arbitrary linear
ordering configurations C on (E, B):
Conjecture 1 ([6, Section 3, Conjecture 1]). Let C be a linear ordering configuration
on (E, B). Then C is fixed if and only if C is formally fixed.
Conjecture 2 ([6, Section 3, Conjecture 2]). Let C be a linear ordering configuration on (E, B). Then C is fixed if and only if C is formally fixed by expansion.
1.1. Main results. This paper completely resolves Conjectures 1 and 2 of Gioan, Sol, and Subsol [6] across all dimensions d ≥ 1 (n = d + 1 ≥ 2), together with the higher-dimensional behaviour
of their projection criteria and the exhaustive dimension-4 classification:
(1) Proof of Conjecture 1 in all dimensions d ≥ 1 (Theorem 2.1). For every integer
d ≥ 1 (n = d + 1 ≥ 2) and every linear ordering configuration C on (E, B), expressing each
coordinate in terms of its d adjacent differences dk,s = xeπ (s+1) ,bk − xeπ (s) ,bk > 0 yields the
k
k
exact multilinear polynomial identity
det(ME,B ) =

X
t∈{1,...,d}d

cC (t)

d
Y

dk,tk ,

k=1

where cC (t) ∈ Z is the determinant of the (0, 1) cut matrix MC (t). At least one cC (t) is nonzero,
and C is fixed if and only if all nonzero cC (t) (t ∈ {1, . . . , d}d ) share a common strict sign, which
is equivalent to C being formally fixed (representing each nonzero cC (t) as |cC (t)| unit-coefficient


RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES

3

copies of ± dk=1 dk,tk ). Combined with Proposition 1 of [6], this also characterizes fixity for
partial ordering configurations in every dimension d ≥ 1 (Corollary 2.2).
(2) Disproof of Conjecture 2 in all dimensions d ≥ 4 (Theorem 3.3). For every dimension
d = m + 4 ≥ 4 (m ≥ 0, n = d + 1 = m + 5), we construct an explicit linear ordering
configuration Cd on Ed = {a0 , a1 , a2 , w0 , w1 , . . . , wm+1 } and Bd = {b1 , b2 , b3 , g1 , . . . , gm+1 }. Via
an explicit unimodular column transformation (det Q = (−1)m+1 ) and a Schur complement
over the functional digraph of the rows g1 , . . . , gm+1 , every cut determinant cCd (t) equals either
0 or the 3 × 3 determinant of a triple of contracted rows lying in nonnegative integer cones
NG1 , NG2 , NG3 whose basis cross products all lie in {0, 1}3 . Hence cCd (t) ∈ {0, 1, 2, 3} for every
t ∈ {1, . . . , d}d with explicit witness +1, so Cd is fixed with positive orientation for every d ≥ 4.
Yet every vertex of Cd admits a non-fixed induced (d − 1)-dimensional projection, so Cd is not
formally fixed by expansion for any d ≥ 4. Combined with Theorems 2 and 3 of [6] (and trivial
d = 1), Conjecture 2 holds if and only if d ∈ {1, 2, 3}.
(3) Exact projection spectrum of Cd for all d ≥ 4 (Theorem 4.1). For every d ≥ 4, among
all d(d + 1) induced (d − 1)-dimensional projections (Ed \ {v}, Bd \ {c}) of Cd , exactly 2d + 2 are
fixed (the 2d extreme pairs together with the two non-extreme pairs (a1 , b1 ) and (a2 , b3 )) and
all remaining d2 − d − 2 are non-fixed, each proved non-fixed by an explicit extreme-peeling
sequence of length at most m + 1 reaching two identical or reversed linear orderings. Per
vertex, the number of fixed projections is 3 for a0 , 1 for w0 , and 2 for every other vertex, so the
2d+2
fraction of fixed projections decays as d(d+1)
= O(1/d) and the higher-dimensional analogue of
Proposition 4 of [6] fails in every dimension d ≥ 4.
(4) Exact dimension-4 classification and failure of the extreme-vertex non-fixity criterion (Theorem 5.1). An exact-integer exhaustive enumeration of all 5,097 equivalence classes
of linear ordering configurations in dimension d = 4 (n = 5, matching OEIS A201973 [4]) establishes that exactly 36 classes are fixed and 5,061 are non-fixed. Among the 36 fixed classes,
exactly 19 are formally fixed by expansion (coinciding identically with the 19 fixed classes
having a vertex with all 4 projections fixed) and 17 fail both formal fixity by expansion and
the all-projections-fixed condition (every vertex having at most 3 fixed projections). Our base
configuration C4 is the unique fixed class in dimension 4 achieving the minimum count of 10
fixed projections out of 20 among all 36 fixed classes. Furthermore, among the 5,061 non-fixed
classes in dimension 4, exactly 5 have all 8 extreme projections fixed (one of which is explicitly
witnessed by N4 , attaining det = +2128 and det = −322 on explicit integer realizations),
showing that the higher-dimensional analogue of Theorem 4 of [6] also fails at d = 4.
Q

2. Adjacent-Gap Multilinear Expansion and Proof of Conjecture 1
Let d ≥ 1 and n = d + 1, with E = {e1 , . . . , en } and B = {b1 , . . . , bd }. For each coordinate bk ∈ B,
write the linear ordering <bk of C as
eπk (1) <bk eπk (2) <bk · · · <bk eπk (n) ,
where πk is a bijection from {1, . . . , n} to {1, . . . , n}. Define the d2 adjacent coordinate differences
(3)

dk,s := xeπ (s+1) ,bk − xeπ (s) ,bk
k

k

(1 ≤ k ≤ d, 1 ≤ s ≤ d).

For each k ∈ {1, . . . , d} and s ∈ {1, . . . , d}, define the upper cut Sk,s := {eπk (s+1) , . . . , eπk (n) } ⊂ E
and its row indicator vector 1Sk,s ∈ {0, 1}n , whose j-th entry is 1 if ej ∈ Sk,s and 0 otherwise. For
any cut tuple t = (t1 , . . . , td ) ∈ {1, . . . , d}d , define the (d + 1) × (d + 1) cut matrix and its integer
cut determinant by


(4)

1E



1

 S1,t1 
. 
,
 .. 

MC (t) := 



cC (t) := det MC (t) ∈ Z,

1Sd,td

where 1E = (1, 1, . . . , 1) ∈ Zn .
Theorem 2.1 (Adjacent-Gap Multilinear Expansion and Proof of Conjecture 1). Let d ≥ 1 (n =
d + 1 ≥ 2) and let C be any linear ordering configuration on (E, B).


4

LLUIS ERIKSSON

(a) As an identity in the polynomial ring Z[xe,b : e ∈ E, b ∈ B],
det ME,B


X

=

cC (t)

t∈{1,...,d}d

(5)

X

=

d
Y

dk,tk

k=1

cC (t)

t∈{1,...,d}d

d
Y


xeπ (t +1) ,bk − xeπ (t ) ,bk .
k

k

k

k

k=1

(b) At least one cut determinant cC (t) (t ∈ {1, . . . , d}d ) is nonzero.
(c) The following three conditions are equivalent:
(i) C is fixed;
(ii) all nonzero cut determinants cC (t) (t ∈ {1, . . . , d}d ) have the same strict sign (all positive,
or all negative);
(iii) C is formally fixed.
In particular, Conjecture 1 of Gioan, Sol, and Subsol [6] holds in every dimension d ≥ 1.
Proof. (a) For each k ∈ {1, . . . , d} and every r ∈ {1, . . . , n}, telescoping adjacent differences along
<bk yields
r−1
X

xeπ (r) ,bk − xeπ (1) ,bk =
k

k

dk,s =

s=1

d
X


dk,s 1Sk,s eπk (r) .

s=1

Equivalently, subtracting xeπ (1) ,bk times the top all-ones row 1E from row k of ME,B leaves
k

det(ME,B ) unchanged and replaces row k by the linear combination ds=1 dk,s 1Sk,s . Expanding
det(ME,B ) by multilinearity across rows 1, . . . , d immediately produces (5).
(b) Observe that the d2 variables dk,s (1 ≤ k, s ≤ d) are algebraically independent over R: for
P
n×d realizing
any prescribed array (dk,s ) ∈ Rd×d , setting xeπ (r) ,bk := r−1
s=1 dk,s gives a point X ∈ R
k
those exact differences, and X ∈ R(C) if and only if dk,s > 0 for all k, s. Moreover, the polynomial
det(ME,B (X)) is not identically zero on Rn×d (for instance, choosing e1 , . . . , en to be the standard
simplex vertices 0, u1 , . . . , ud ∈ Rd gives det = ±1). Since R(C) is a nonempty open subset of Rn×d ,
det(ME,B ) cannot vanish identically on R(C), so by (5) at least one coefficient cC (t) is nonzero.
(c) We prove (ii) ⇒ (iii) ⇒ (i) ⇒ (ii).
(ii) ⇒ (iii). Suppose all nonzero cC (t) have strict sign ε ∈ {+, −}. By (b), the set T̸=0 := {t ∈
{1, . . . , d}d : cC (t) ̸= 0} is nonempty. In (5), omit all terms with cC (t) = 0, and write each nonzero
Q
Q
term cC (t) dk=1 dk,tk as the sum of |cC (t)| identical unit-coefficient copies of ε dk=1 (xeπ (t +1) ,bk −
k k
xeπ (t ) ,bk ). Since eπk (tk ) <bk eπk (tk +1) , every factor xeπ (t +1) ,bk − xeπ (t ) ,bk has formal sign +.
k k
k k
k k
Consequently every monomial in this expanded expression has formal sign ε, and because +++ = +
and − + (−) = − with at least one term present, the entire formal expression evaluates to ε ̸= ?.
Thus C is formally fixed.
(iii) ⇒ (i). This is Observation 1 of [6]: any realization X ∈ R(C) gives each difference xe,b − xf,b
the exact real sign matching its formal sign, so a formal expression evaluating to ε ∈ {+, −}
evaluates to a strictly positive (if ε = +) or strictly negative (if ε = −) real number for every
X ∈ R(C).
(i) ⇒ (ii). We prove the contrapositive. Suppose (ii) fails; by (b), there exist t+ , t− ∈ {1, . . . , d}d
with cC (t+ ) ≥ 1 and cC (t− ) ≤ −1. For any cut tuple t∗ ∈ {1, . . . , d}d with c0 := |cC (t∗ )| ≥ 1, set
P

R :=

X

|cC (t)| ≥ 0,

M := R + 2 ≥ 2,

t∈{1,...,d}d \{t∗ }
(t∗ )

(t∗ )

and define the positive gap array dk,s := M if s = t∗k and dk,s := 1 otherwise. Let X(t∗ ) ∈ R(C)
be the corresponding integer realization xeπ (r) ,bk :=
k

Pr−1 (t∗ )

s=1 dk,s .

For every t ̸= t∗ , at most d − 1


RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES

coordinates satisfy tk = t∗k , so

5

(t∗ )
d−1 . Hence by (5),
k=1 dk,tk ≤ M

Qd

det ME,B (X(t∗ )) − cC (t∗ ) M d =


X
t̸=t∗

d
Y
(t∗ )

cC (t)

dk,tk

k=1

≤ R M d−1 < (R + 2) M d−1 = M d ≤ c0 M d ,
because M = R + 2 > R and M d−1 ≥ 1 (this strict inequality R(R + 2)d−1 < c0 (R + 2)d for all
d ≥ 1, c0 ≥ 1, R ≥ 0 is also formally checked in Lean as multilinear_dominance_pos). Therefore
sgn(det(ME,B (X(t∗ )))) = sgn(cC (t∗ )). Applying this construction to t+ and t− produces integer
realizations X(t+ ), X(t− ) ∈ R(C) with det(ME,B (X(t+ ))) > 0 and det(ME,B (X(t− ))) < 0, so C is
non-fixed.
□
Corollary 2.2 (Partial ordering configurations). Let d ≥ 1 (n = d + 1 ≥ 2) and let Cpart = (≺b1
, . . . , ≺bd ) be a partial ordering configuration on (E, B), meaning each ≺bk is a strict partial order
on E and R(Cpart ) ⊂ Rn×d is the open convex cone of realizations satisfying xe,bk < xf,bk whenever
e ≺bk f . A linear extension of Cpart is a linear ordering configuration C = (<b1 , . . . , <bd ) refining
each ≺bk . By Proposition 1 of [6] and Theorem 2.1, Cpart is fixed if and only if all nonzero cut
determinants cC (t) across all linear extensions C of Cpart and all t ∈ {1, . . . , d}d share a common
strict sign.
Remark 2.3. Although Theorem 2.1(a) expresses det(ME,B ) with integer coefficients cC (t), in dimension d ≥ 4 a fixed configuration need not have cC (t) ∈ {−1, 0, 1}. As shown in Theorem 5.1(c),
22 of the 36 fixed equivalence classes in d = 4 satisfy maxt |cC (t)| = 3, and our family Cd attains
cCd (t∗∗ ) = 3 for every d = m + 4 ≥ 4 via
t∗∗ = (2, 2, 3; 3, 4, . . . , m + 3) (where every gr

 the cut tuple
crosses e3 and Lemma 3.2(b) gives det

−1 1 −1
0 −1 0
−1 0 2

= 3). Writing cC (t) · mt as |cC (t)| unit-coefficient

copies of ±mt strictly satisfies the formal-fixity grammar of [6, Section 3].
3. Cycle-Contraction Family Cd and Disproof of Conjecture 2 for All d ≥ 4
We now construct an explicit infinite family of linear ordering configurations Cd for every dimension d ≥ 4 that are fixed yet fail Conjecture 2 (and fail even the weaker all-projections-fixed
condition).
Definition 3.1 (The cycle-contraction family Cd ). Let d = m+4 ≥ 4 (m ≥ 0) and n = d+1 = m+5.
Set
Ed := {a0 , a1 , a2 , w0 , w1 , . . . , wm , wm+1 },
Bd := {b1 , b2 , b3 , g1 , g2 , . . . , gm+1 },
with the standard empty-range convention when m = 0 (so that w1 , . . . , wm is empty, E4 =
{a0 , a1 , a2 , w0 , w1 }, and B4 = {b1 , b2 , b3 , g1 }), ordered in the matrix MEd ,Bd with column order
a0 , a1 , a2 , w0 , w1 , . . . , wm+1 and row order 0, b1 , b2 , b3 , g1 , . . . , gm+1 . Define the linear ordering configuration Cd on (Ed , Bd ) by:
b1 : a0 < a1 < a2 < w0 < w1 < · · · < wm < wm+1 ,
b2 : a2 < a1 < wm+1 < wm < · · · < w1 < w0 < a0 ,
b3 : a0 < a2 < wm+1 < wm < · · · < w1 < w0 < a1 ,
gr : wr−1 < · · · < w0 < a0 < a2 < a1 < wm+1 < · · · < wr

(1 ≤ r ≤ m + 1).

For m = 0 (d = 4, n = 5), identifying (a0 , a1 , a2 , w0 , w1 ) = (0, 1, 2, 3, 4), the four linear orderings
of C4 are simply
b1 : 0 < 1 < 2 < 3 < 4,
b3 : 0 < 2 < 4 < 3 < 1,

b2 : 2 < 1 < 4 < 3 < 0,
g1 : 3 < 0 < 2 < 1 < 4.

Observe the key combinatorial geometry of Cd : consider the directed (m + 5)-cycle
(6)

e

e

e

e

fm+1

fm

f2

f1

1
2
3
4
w0 −→
a0 −→
a2 −→
a1 −→
wm+1 −−−→ wm −−→ · · · −→ w1 −→ w0

illustrated in Figure 1(a). Each linear ordering gr (1 ≤ r ≤ m + 1) is obtained from Cm+5 by
deleting the single directed edge fr : wr → wr−1 , starting at wr−1 and following Cm+5 forward to
wr .


6

LLUIS ERIKSSON

(a) Directed cycle Cm + 5 of d (d = 6, m = 2)
w0

f1

e1

w1

a0

f2

e2

w2

a2

f3

e3

w3

a1

e4

4 terminal edges (e1, e2, e3, e4)
(m + 1) contracted edges (f1, … , fm + 1)

(b) Induced projections of 6: 14/42 fixed (max 3/6 per vertex)
a0

F

F

F

±

±

±

a1

F*

±

F

±

±

±

a2

±

F

F*

±

±

±

w0

±

±

±

F

±

±

w1

±

±

±

F

F

±

w2

±

±

±

±

F

F

w3

F

±

±

±

±

F

b1

b2

b3

g1

g2

F: extreme fixed (2d)

F*: non-extreme fixed (2)

g3
±: non-fixed (d 2 − d − 2)

Figure 1. (a) Directed cycle Cm+5 underlying Cd (shown for d = 6, m = 2),
partitioning its edges into 4 terminal edges e1 , e2 , e3 , e4 and m + 1 contracted edges
f1 , . . . , fm+1 . (b) Exact induced-projection sign structure of C6 : out of 42 induced
5-dimensional projections, exactly 2d + 2 = 14 are fixed (12 extreme pairs marked
F and 2 non-extreme pairs (a1 , b1 ), (a2 , b3 ) marked F*), while the remaining 28 are
non-fixed (±). Every vertex has at most 3 fixed projections.
Lemma 3.2 (Cycle-edge Schur-complement reduction). Let d = m + 4 ≥ 4 (m ≥ 0) and let
t = (t1 , t2 , t3 ; s1 , . . . , sm+1 ) ∈ {1, . . . , d}d be any cut tuple of Cd . For each r ∈ {1, . . . , m + 1}, let
hr ∈ {e1 , e2 , e3 , e4 , f1 , . . . , fm+1 } \ {fr } be the unique directed edge of Cm+5 crossed by cut sr in gr .
Form the directed functional graph Γ(s) on vertex set {1, . . . , m + 1} with a directed edge r → j
whenever hr = fj (and no outgoing edge from r when hr ∈ {e1 , e2 , e3 , e4 }).
(a) If Γ(s) contains a directed cycle, then cCd (t) = 0.
(b) If Γ(s) is acyclic, then every r ∈ {1, . . . , m+1} has a unique terminal root ρ(r) ∈ {e1 , e2 , e3 , e4 }
reached by following directed edges in Γ(s), and




u1
cCd (t) = detu2  ,
u3

(7)

where u1 ∈ R1 , u2 ∈ R2 , and u3 ∈ R3 are the first three coordinates of the contracted sum-zero
4-vectors, belonging to the finite sets R1 , R2 , R3 ⊂ Z3 (of cardinalities |R1 | = 6, |R2 | = 4,
|R3 | = 5, giving |R1 × R2 × R3 | = 120 distinct triples):
R1 =


(−1, 1, 0), (−1, 1, −1), (−1, 0, 0), (0, −1, 0), (0, 0, −1), (0, 0, 0) ,

R2 =


(0, −1, 1), (0, −1, 0), (1, −1, 0), (0, 0, 0) ,

R3 =


(−1, 1, 0), (−1, 0, 1), (0, 0, 1), (−1, 1, 1), (−1, 0, 2) .

Equivalently, indexing the 3 non-f cut types followed by the 4 terminal-root contractions ρ(j) ∈
{e1 , e2 , e3 , e4 } gives the 7-entry indexed lists (with repetitions)


e 1 = (−1, 1, 0), (−1, 1, −1), (−1, 0, 0), (−1, 0, 0), (0, −1, 0), (0, 0, −1), (0, 0, 0) ,
R


e 2 = (0, −1, 1), (0, −1, 0), (1, −1, 0), (1, −1, 0), (0, 0, 0), (0, −1, 1), (0, −1, 0) ,
R


e 3 = (−1, 1, 0), (−1, 0, 1), (0, 0, 1), (0, 0, 1), (−1, 1, 1), (−1, 0, 2), (−1, 0, 1) ,
R

whose underlying sets of distinct entries are precisely R1 , R2 , R3 and whose 73 = 343 indexed
triples cover all 120 distinct triples in R1 × R2 × R3 .
Proof. Let M = MCd (t) be the (m+5)×(m+5) cut matrix with columns a0 , a1 , a2 , w0 , w1 , . . . , wm+1
and rows 0, b1 , b2 , b3 , g1 , . . . , gm+1 . Define the (m + 5) × (m + 5) column-change matrix Q mapping


RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES

7

the standard columns to the basis


w0 ; e1 , e2 , e3 ; f1 , f2 , . . . , fm+1 ,
where each directed edge α = (u → v) of Cm+5 represents the column difference col(v) − col(u),
namely:
e 1 = a 0 − w0 ,

e2 = a2 − a0 ,

e3 = a1 − a2 ,

fj = wj−1 − wj (1 ≤ j ≤ m + 1).

Notice that the remaining cycle edge e4 = wm+1 − a1 satisfies e1 + e2 + e3 + e4 + m+1
j=1 fj = 0,
P
so every row vector 1S satisfies α∈Cm+5 1S (α) = 0. To compute det(Q), permute the rows of Q
from (a0 , a1 , a2 , w0 , w1 , . . . , wm+1 ) to (w0 , a0 , a1 , a2 , w1 , . . . , wm+1 ) (three adjacent transpositions,
sign (−1)3 = −1). In this row ordering Q is block upper-triangular with three diagonal blocks:
• the 1 × 1 block (1)
0 ; w0 ), of determinant +1;
 on (w
P

• the 3 × 3 block

1 −1 0
0 0 1
0 1 −1

on (a0 , a1 , a2 ; e1 , e2 , e3 ), of determinant −1;

• the (m + 1) × (m + 1) upper-triangular block on (w1 , . . . , wm+1 ; f1 , . . . , fm+1 ) whose diagonal
entries are all −1, of determinant (−1)m+1 .
Hence
det(Q) = (−1)3 · 1 · (−1) · (−1)m+1 = (−1)m+1 .

(8)

In the transformed matrix M Q, row 0 is (1, 0, . . . , 0), so det(M Q) = det(D) where D is the
(m + 4) × (m + 4) submatrix obtained by deleting row 0 and column w0 , partitioned as


D =


A B
,
C L

with rows (b1 , b2 , b3 ) on top, rows (g1 , . . . , gm+1 ) on bottom, columns (e1 , e2 , e3 ) on the left, and
columns (f1 , . . . , fm+1 ) on the right.
Now inspect each bottom row gr (1 ≤ r ≤ m + 1). Because gr traverses Cm+5 forward from
wr−1 to wr , the cut sr crosses the directed edge hr ̸= fr , assigning 0 to the initial arc from wr−1 to
the tail of hr and 1 to the complementary arc from the head of hr to wr . Consequently, for every
directed edge α ∈ Cm+5 ,



+1 if α = hr ,
1Sgr ,sr (α) = −1 if α = fr ,


0
otherwise.
Restricting to the basis columns (e1 , e2 , e3 ; f1 , . . . , fm+1 ) (dropping e4 ) gives:
L = −(Im+1 − P ),

Cr,ℓ = 1[hr = eℓ ]

(1 ≤ ℓ ≤ 3),

where P ∈ {0, 1}(m+1)×(m+1) is the adjacency matrix of the functional digraph Γ(s) (Pr,j = 1 iff
hr = fj ).
(a) If Γ(s) has a directed cycle r1 → r2 → · · · → rq → r1 , then hri = fri+1 (indices mod q), so
every row gri has 0 in columns e1 , e2 , e3 and +1 at fri+1 , −1 at fri . Summing these q rows of D
yields the zero row, whence det(D) = 0 and cCd (t) = det(D)/ det(Q) = 0.
(b) If Γ(s) is acyclic, then each vertex r has out-degree ≤ 1 and no directed cycles, so P is
strictly upper-triangular after topological relabeling; hence P m+1 = 0, det(Im+1 − P ) = +1, and
therefore
det(L) = (−1)m+1 det(Im+1 − P ) = (−1)m+1 = det(Q).
P
q
Moreover, (−L)−1 = (Im+1 − P )−1 = m
q=0 P has (r, j)-entry equal to 1 if j lies on the unique
directed path from r to its terminal sink in Γ(s), and 0 otherwise. Thus the (r, ℓ)-entry of (Im+1 −
P )−1 C is 1[ρ(r) = eℓ ] (1 ≤ ℓ ≤ 3). By the Schur complement identity and (8), the two factors
(−1)m+1 cancel identically:
(9)

cCd (t) =


det(D)
det(L) det(A − BL−1 C)
=
= det A + B(Im+1 − P )−1 C .
det(Q)
det(Q)

The 3 × 3 matrix A + B(Im+1 − P )−1 C is obtained from the top block (A | B) simply by adding
each column fj to the column ρ(j) if ρ(j) ∈ {e1 , e2 , e3 } (and discarding column fj if ρ(j) = e4 ).


8

LLUIS ERIKSSON

Finally, we list the exact edge-difference vectors of all possible cuts of b1 , b2 , b3 on the edge set
{e1 , e2 , e3 , e4 , f1 , . . . , fm+1 } and apply this contraction rule:
• Row b1 (a0 < a1 < a2 < w0 < · · · < wm+1 ): the three cuts after a0 , a1 , a2 vanish on all fj and
give (−1, 1, 0, 0), (−1, 1, −1, 1), (−1, 0, 0, 1) on (e1 , e2 , e3 , e4 ), whose first three coordinates are
(−1, 1, 0), (−1, 1, −1), (−1, 0, 0). A cut after wj−1 (1 ≤ j ≤ m + 1) has +1 at e4 , −1 at fj , and
0 elsewhere; contracting fj 7→ ρ(j) ∈ {e1 , e2 , e3 , e4 } gives the first three coordinates (−1, 0, 0),
(0, −1, 0), (0, 0, −1), or (0, 0, 0). Thus u1 ∈ R1 .
• Row b2 (a2 < a1 < wm+1 < · · · < w0 < a0 ): the cuts after a2 , a1 , w0 vanish on all fj and give
first three coordinates (0, −1, 1), (0, −1, 0), (1, −1, 0). A cut after wj (1 ≤ j ≤ m + 1) has −1
at e2 , +1 at fj , and 0 elsewhere; contracting fj 7→ ρ(j) gives (1, −1, 0), (0, 0, 0), (0, −1, 1), or
(0, −1, 0). Thus u2 ∈ R2 .
• Row b3 (a0 < a2 < wm+1 < · · · < w0 < a1 ): the cuts after a0 , a2 , w0 vanish on all fj and
give first three coordinates (−1, 1, 0), (−1, 0, 1), (0, 0, 1). A cut after wj (1 ≤ j ≤ m + 1) has
(−1, 0, 1, −1) on (e1 , e2 , e3 , e4 ) and +1 at fj ; contracting fj 7→ ρ(j) gives (0, 0, 1), (−1, 1, 1),
(−1, 0, 2), or (−1, 0, 1). Thus u3 ∈ R3 .
This establishes (7).
□
Theorem 3.3 (Disproof of Conjecture 2 in all dimensions d ≥ 4). For every integer d = m + 4 ≥ 4
(m ≥ 0, n = d + 1 ≥ 5):
(a) Every cut determinant cCd (t) (t ∈ {1, . . . , d}d ) satisfies cCd (t) ∈ {0, 1, 2, 3}, and the explicit
cut tuple t∗ = (1, 2, d; 4, 5, . . . , m + 4) satisfies cCd (t∗ ) = 1. Hence Cd is fixed with positive
orientation σCd (det MEd ,Bd ) = +.
(b) For every vertex v ∈ Ed , there exists a coordinate c ∈ Bd such that the induced (d − 1)dimensional configuration (Ed \{v}, Bd \{c}) is non-fixed. Consequently, Cd is not formally fixed
by expansion, and the higher-dimensional analogue of Proposition 4 of [6] fails in dimension
d.
(c) Combining (a), (b), and Theorems 2 and 3 of [6] (together with trivial d = 1), Conjecture 2 of
Gioan, Sol, and Subsol [6] holds in dimension d if and only if d ∈ {1, 2, 3}.
Proof. (a) Consider the three 3-element generator sets in Z3 :


G1 = (−1, 1, 0), (0, −1, 0), (0, 0, −1) ,


G2 = (0, −1, 0), (0, −1, 1), (1, −1, 0) ,


G3 = (−1, 0, 1), (−1, 1, 0), (0, 0, 1) .
Every vector in R1 , R2 , R3 from Lemma 3.2 is a nonnegative integer combination of G1 , G2 , G3
respectively:
R1 ⊂ NG1 :

(−1, 1, −1) = (−1, 1, 0) + (0, 0, −1),

R2 ⊂ NG2 :

R2 = G2 ∪ {(0, 0, 0)};

R3 ⊂ NG3 :

(−1, 1, 1) = (−1, 1, 0) + (0, 0, 1),

(−1, 0, 0) = (−1, 1, 0) + (0, −1, 0);

(−1, 0, 2) = (−1, 0, 1) + (0, 0, 1).

Let U ∈
be the matrix whose rows are the three vectors of G1 . Then det(U ) = −1 and
 GL3 (Z) 

U −1 =

−1 −1 0
0 −1 0
0 0 −1

. Transforming G1 , G2 , G3 into coordinates vU := v U −1 gives


G1,U = (1, 0, 0), (0, 1, 0), (0, 0, 1) ,


G2,U = (0, 1, 0), (0, 1, −1), (−1, 0, 0) ,


G3,U = (1, 1, −1), (1, 0, 0), (0, 0, −1) .
Since det(u, v, w) = det(U ) det(uU , vU , wU ) = −⟨uU , vU × wU ⟩ = ⟨uU , wU × vU ⟩, we compute all 9
cross products wU × vU for (wU , vU ) ∈ G3,U × G2,U directly by hand:
wU \vU

(0, 1, 0) (0, 1, −1) (−1, 0, 0)

(1, 1, −1) (1, 0, 1)
(1, 0, 0)
(0, 0, 1)
(0, 0, −1) (1, 0, 0)

(0, 1, 1)
(0, 1, 1)
(1, 0, 0)

(0, 1, 1)
(0, 0, 0)
(0, 1, 0)


RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES

9

Every entry of all 9 cross products lies in {0, 1}. Since G1,U is the standard basis of Z3 , every triple
(u, v, w) ∈ G1 × G2 × G3 satisfies det(u, v, w) ∈ {0, 1}. By multilinearity of the determinant and the
nonnegative decompositions above, every triple (u1 , u2 , u3 ) ∈ R1 ×R2 ×R3 satisfies det(u1 , u2 , u3 ) ≥
0. Moreover, for any u1 ∈ R1 (at most 2 standard basis vectors in U -coordinates), u2 ∈ R2 (at
most 1 generator in G2 ), and u3 ∈ R3 (sum of at most 2 generators in G3 , namely either a
single generator or (1, 1, −1) + (0, 0, −1) or (1, 0, 0) + (0, 0, −1) in U -coordinates), the table shows
that ⟨u1,U , u3,U × u2,U ⟩ ≤ 3 in all cases (for (0, 1, 0) ∈ G2,U , u3,U × vU ≤ (2, 0, 1) paired with
u1,U ∈ {(1, 0, 1), (1, 1, 0)} gives at most 3; for (0, 1, −1), u3,U × vU ≤ (1, 1, 1) paired with weight-2
u1,U gives at most 2; for (−1, 0, 0), u3,U × vU ≤ (0, 2, 1) paired with u1,U ∈ {(1, 0, 1), (1, 1, 0)}
e1 × R
e2 × R
e 3 in Lean theorem
gives at most 2; also checked over all 73 = 343 indexed triples of R
all_343_contracted_dets_in_0123). Thus cCd (t) ∈ {0, 1, 2, 3} for every t ∈ {1, . . . , d}d .
For the explicit cut tuple t∗ = (1, 2, d; 4, 5, . . . , m + 4): cut 1 of b1 is after a0 (u1 = (−1, 1, 0)),
cut 2 of b2 is after a1 (u2 = (0, −1, 0)), cut d = m + 4 of b3 is after w0 (u3 = (0, 0, 1)), and for
each r ∈ {1, . . . , m + 1}, cut r + 3 of gr is immediately after a1 , crossing the terminal edge hr = e4 .
Thus Γ(s∗ ) has no edges (P = 0) and Lemma 3.2(b) yields
−1 1 0
cCd (t∗ ) = det 0 −1 0 = +1.
0
0 1




By Theorem 2.1(c), Cd is fixed with positive orientation.
(b) This follows immediately from Theorem 4.1 below, which proves that every vertex v ∈ Ed
has at least d − 3 ≥ 1 non-fixed induced (d − 1)-dimensional projections. In particular, no vertex
v ∈ Ed has all d of its induced projections fixed, so Cd cannot be formally fixed by expansion (2).
(c) For d = 1 (n = 2), there is a single equivalence class (the two labeled configurations e1 <b1 e2
and e2 <b1 e1 ), each of which is fixed and formally fixed by expansion (the surviving 1 × 1 affine
minor is (1), of determinant 1). For d = 2 and d = 3, equivalence of fixity and formal fixity by
expansion is proved in Theorems 2 and 3 of [6]. Parts (a) and (b) refute Conjecture 2 for every
d ≥ 4.
□
4. Exact Projection Spectrum of Cd for All d ≥ 4
We now prove the exact classification of all d(d + 1) induced (d − 1)-dimensional projections of
Cd . Recall two elementary non-fixity facts from [6]:
(1) Duplicate or reversed rows. If a linear ordering configuration C ′ on (E ′ , B ′ ) contains two distinct
coordinates c, c′ ∈ B ′ whose linear orderings on E ′ are identical or exact reversals of each other,
then C ′ is non-fixed (setting xe,c′ = xe,c or xe,c′ = −xe,c gives a valid realization with linearly
dependent rows, hence det = 0).
(2) Extreme-vertex peeling ([6, Lemma 3]). If e ∈ E ′ is minimal or maximal in <c (c ∈ B ′ )
′
and the induced configuration Ce,c
on (E ′ \ {e}, B ′ \ {c}) is non-fixed, then C ′ is non-fixed.
′ ) with
For completeness, we recall the four-line proof: take realizations X + , X − ∈ R(Ce,c
+
−
′
det(ME ′ \{e}, B′ \{c} (X )) > 0 and det(ME ′ \{e}, B′ \{c} (X )) < 0, extend both to E by choosing
arbitrary values xe,c′ (c′ ∈ B ′ \ {c}) obeying <c′ , and let xe,c = ±T (−T if e = min(<c ), +T
if e = max(<c )) with T > 0 sufficiently large; cofactor expansion along the (c, e) entry shows
that ±T det(ME ′ \{e}, B′ \{c} ) dominates all remaining terms, giving opposite-sign realizations of
C ′ . Contrapositively, if C ′ is fixed, then every extreme pair (e, c) has a fixed induced projection.
Theorem 4.1 (Exact projection spectrum of Cd ). Let d = m + 4 ≥ 4 (m ≥ 0, n = d + 1). Among
(v,c)
the d(d + 1) induced (d − 1)-dimensional projections Cd
:= (Ed \ {v}, Bd \ {c}) (v ∈ Ed , c ∈ Bd )
of Cd :
(a) Exactly 2d+2 projections are fixed: the 2d extreme pairs (v, c) (where v is minimal or maximal
in <c ) together with the two non-extreme pairs (a1 , b1 ) and (a2 , b3 ).
(b) All remaining d2 − d − 2 projections are non-fixed.
(c) The number of fixed projections per vertex is 3 for a0 , 1 for w0 , and 2 for every remaining
vertex v ∈ {a1 , a2 , w1 , . . . , wm+1 }. In particular, every vertex has at least d − 3 ≥ 1 non-fixed
2d+2
.
projections, and the fraction of fixed projections is d(d+1)


10

LLUIS ERIKSSON

Proof. First list the 2d extreme pairs of Cd directly from Definition 3.1:
• b1 : min = a0 , max = wm+1 ; b2 : min = a2 , max = a0 ; b3 : min = a0 , max = a1 ;
• gr (1 ≤ r ≤ m + 1): min = wr−1 , max = wr .
All 2d extreme pairs are distinct (since b1 , b2 , b3 , g1 , . . . , gm+1 are distinct rows) and disjoint from
{(a1 , b1 ), (a2 , b3 )} (as a1 is second in b1 and a2 is second in b3 ). Because Cd is fixed by Theorem 3.3(a), Lemma 3 of [6] implies immediately that all 2d extreme projections are fixed.
Proof that (a1 , b1 ) and (a2 , b3 ) are fixed. We apply the exact same cycle-contraction Schur
complement as Lemma 3.2, now with 3 terminal edges instead of 4.
(a ,b )

• Projection Cd 1 1 . Deleting a1 and b1 leaves vertices (a0 , a2 , w0 , . . . , wm+1 ) and coordinates
(b2 , b3 , g1 , . . . , gm+1 ). Along the reduced directed (m + 4)-cycle
e′

e′

e′

fm+1

fm

f1

1
2
3
w0 −−→
a0 −−→
a2 −−→
wm+1 −−−−→ wm −−→ · · · −−→ w0 ,

each row gr (1 ≤ r ≤ m + 1) is still the path obtained by deleting fr . Changing columns
from (a0 , a2 , w0 , w1 , . . . , wm+1 ) to (w0 ; e′1 , e′2 ; f1 , . . . , fm+1 ) (dropping e′3 ) has matrix Q′ ofdeterminant (−1)2 · 1 · 1 · (−1)m+1 = (−1)m+1 (the 2 × 2 block on (a0 , a2 ; e′1 , e′2 ) is 10 −1
of
1
determinant +1). Every acyclic functional digraph Γ(s) contracts each fj to a root ρ′ (j) ∈
{e′1 , e′2 , e′3 }, reducing the cut determinant (with (−1)m+1 canceling identically) to det(v2 , v3 )
where v2 ∈ B2′ := {(0, −1), (1, −1), (0, 0)} (from b2 : a2 < wm+1 < · · · < w0 < a0 ) and
v3 ∈ B3′ := {(−1, 1), (−1, 0), (0, 0)} (from b3 : a0 < a2 < wm+1 < · · · < w0 ), whose 2 non-f cuts
and 3 root contractions form the 5-entry indexed lists
e ′ = [(0, −1), (1, −1), (1, −1), (0, 0), (0, −1)],
B
2

e ′ = [(−1, 1), (−1, 0), (0, 0), (−1, 1), (−1, 0)].
B
3

e′ × B
e′
Direct inspection of all |B2′ × B3′ | = 9 distinct pairs (and all 52 = 25 indexed pairs of B
2
3
in Lean theorem a1b1_2x2_dets_in_neg1_0) shows det(v2 , v3 ) ∈ {−1, 0} for all pairs, with
(a ,b )
det((0, −1), (−1, 0)) = −1. By Theorem 2.1(c), Cd 1 1 is fixed (with sign −).
(a ,b )
• Projection Cd 2 3 . Deleting a2 and b3 leaves vertices (a0 , a1 , w0 , . . . , wm+1 ) and coordinates
(b1 , b2 , g1 , . . . , gm+1 ) along the reduced directed (m + 4)-cycle
e′′

e′′

e′′

fm+1

fm

f1

1
2
3
w0 −−→
a0 −−→
a1 −−→
wm+1 −−−−→ wm −−→ · · · −−→ w0 .

By the identical Schur complement (again det Q′′ = (−1)m+1 canceling det L), every cut
determinant reduces to 0 or det(v1 , v2 ) where v1 ∈ B1′′ := {(−1, 1), (−1, 0), (0, −1), (0, 0)}
(from b1 : a0 < a1 < w0 < · · · < wm+1 ) and v2 ∈ B2′′ := {(0, −1), (1, −1), (0, 0)} (from b2 :
a1 < wm+1 < · · · < w0 < a0 ), giving the 5-entry indexed lists
e ′′ = [(−1, 1), (−1, 0), (−1, 0), (0, −1), (0, 0)],
B
1

e ′′ = [(0, −1), (1, −1), (1, −1), (0, 0), (0, −1)].
B
2

e ′′ × B
e ′′ in Lean theorem
All |B1′′ × B2′′ | = 12 distinct pairs (and all 52 = 25 indexed pairs of B
1
2
a2b3_2x2_dets_in_0_1) give det(v1 , v2 ) ∈ {0, 1}, with det((−1, 1), (0, −1)) = +1. Hence
(a ,b )
Cd 2 3 is fixed (with sign +).
Proof that all remaining d2 − d − 2 projections are non-fixed. Let (v, c) be any pair not
among the 2d extreme pairs and not equal to (a1 , b1 ) or (a2 , b3 ). We partition all such pairs into
four exhaustive cases and exhibit an explicit extreme-vertex peeling sequence (applying Lemma 3
of [6] inductively) that terminates at a configuration with two identical or exact-reversal rows:
Case 1. v = wr with 1 ≤ r ≤ m and c ∈
/ {gr , gr+1 }. In Cd , wr is maximal in gr and minimal in
gr+1 , while both gr and gr+1 share the exact same cyclic order on Ed \ {wr }. Hence in
(w ,c)
Cd r (which retains both gr and gr+1 ), the orderings <gr and <gr+1 are identical, so
(w ,c)
Cd r is non-fixed (0 peeling steps).
(w ,g )
Case 2. v = w0 and c = gr with 2 ≤ r ≤ m + 1. Note that b1 , b2 , b3 , g1 remain present in Cd 0 r .
Peel (wm+1 , b1 ) (wm+1 is maximal in b1 ) and then (a0 , b3 ) (a0 is minimal in b3 ). On the
remaining vertex set {a1 , a2 , w1 , . . . , wm }, both b2 and g1 restrict to a2 < a1 < wm <
· · · < w1 : two identical rows (2 peeling steps).
Case 3. v = wm+1 and c = gr with 1 ≤ r ≤ m. Here b1 , b2 , b3 , gm+1 remain present. Peel (a2 , b2 )
(a2 is minimal in b2 ) and then (a1 , b3 ) (a1 is maximal in b3 ). On the remaining vertex set


RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES

11

{a0 , w0 , w1 , . . . , wm }, b1 restricts to a0 < w0 < w1 < · · · < wm whereas gm+1 restricts to
wm < · · · < w1 < w0 < a0 : two exact reversals (2 peeling steps).
Case 4. The remaining pairs with v ∈ {a0 , a1 , a2 , w0 , wm+1 }.
• Subcase 4a: v ∈ {a0 , a1 , a2 } and c = gr (1 ≤ r ≤ m + 1). Peel the r − 1 maximal extreme pairs (w1 , g1 ), . . . , (wr−1 , gr−1 ) and the m − r + 1 minimal extreme pairs
(wm , gm+1 ), . . . , (wr , gr+1 ) (a total of m steps), reducing to ({a0 , a1 , a2 , w0 , wm+1 } \
{v}, {b1 , b2 , b3 }). One final extreme step produces identical or reversed rows:
– v = a0 : peel (a2 , b2 ) (min) =⇒ b1 = (a1 , w0 , wm+1 ) and b3 = (wm+1 , w0 , a1 )
(reversals);
– v = a1 : peel (a0 , b1 ) (min) =⇒ b2 = b3 = (a2 , wm+1 , w0 ) (identical);
– v = a2 : peel (a1 , b3 ) (max) =⇒ b1 = (a0 , w0 , wm+1 ) and b2 = (wm+1 , w0 , a0 )
(reversals).
• Subcase 4b: (v, c) is one of the 7 pairs (a1 , b2 ), (a2 , b1 ), (w0 , b1 ), (w0 , b2 ), (w0 , b3 ),
(wm+1 , b2 ), or (wm+1 , b3 ). First peel the m maximal extreme pairs (wm , gm ),
(v,c)
(wm−1 , gm−1 ), . . . , (w1 , g1 ), reducing to the 3-dimensional projection C4
on
{a0 , a1 , a2 , w0 , wm+1 } \ {v} with coordinate set {b1 , b2 , b3 , gm+1 } \ {c}. One final
extreme step reaches identical or reversed rows in every one of the 7 cases:
– (a1 , b2 ): peel (wm+1 , gm+1 ) (max) =⇒ b1 = b3 = (a0 , a2 , w0 ) (identical);
– (a2 , b1 ): peel (w0 , gm+1 ) (min) =⇒ b2 = (a1 , wm+1 , a0 ) and b3 = (a0 , wm+1 , a1 )
(reversals);
– (w0 , b1 ): peel (a0 , b3 ) (min) =⇒ b2 = gm+1 = (a2 , a1 , wm+1 ) (identical);
– (w0 , b2 ): peel (wm+1 , b1 ) (max) =⇒ b3 = gm+1 = (a0 , a2 , a1 ) (identical);
– (w0 , b3 ): peel (a0 , b1 ) (min) =⇒ b2 = gm+1 = (a2 , a1 , wm+1 ) (identical);
– (wm+1 , b2 ): peel (a0 , b3 ) (min) =⇒ b1 = (a1 , a2 , w0 ) and gm+1 = (w0 , a2 , a1 )
(reversals);
– (wm+1 , b3 ): peel (a0 , b2 ) (max) =⇒ b1 = (a1 , a2 , w0 ) and gm+1 = (w0 , a2 , a1 )
(reversals).
Every pair outside the 2d + 2 fixed projections is covered by Cases 1 to 4, proving (a) and (b).
Tallying the 2d + 2 fixed pairs by vertex yields 3 for a0 (b1 , b2 , b3 ), 2 for a1 (b1 , b3 ), 2 for a2 (b2 , b3 ),
1 for w0 (g1 ), 2 for each wr (1 ≤ r ≤ m; gr , gr+1 ), and 2 for wm+1 (b1 , gm+1 ), which sums to
3 + 2 + 2 + 1 + 2m + 2 = 2m + 10 = 2d + 2 and proves (c).
□
5. Exhaustive Classification in Dimension 4 and Extreme-Vertex Criterion Failure
Gioan, Sol, and Subsol [6, Section 4] determined the exact number of equivalence classes of
linear ordering configurations for n ∈ {2, 3, 4, 5, 6} as 1, 2, 21, 5097, 71965235 (OEIS A201973 [4]),
and classified all fixed classes for n = 3 (1 of 2) and n = 4 (4 of 21). Using Theorem 2.1(c)
and exact integer determinant evaluation (via verify/verify_zero_float.py, zero floating-point
arithmetic), we complete the exhaustive classification of all 5,097 equivalence classes in dimension
d = 4 (n = 5).
Theorem 5.1 (Exhaustive dimension-4 classification and extreme-criterion failure). Across all
5,097 equivalence classes of linear ordering configurations in dimension d = 4 (n = 5):
(a) Exactly 36 equivalence classes are fixed and 5,061 are non-fixed.
(b) Among the 36 fixed equivalence classes, exactly 19 are formally fixed by expansion (which
coincide identically with the 19 fixed classes having at least one vertex whose 4 induced 3dimensional projections are all fixed), while the remaining 17 are fixed yet fail both formal
fixity by expansion and the all-projections-fixed condition (every vertex having at most 3 fixed
projections).
(c) Across the 36 fixed classes, the total number of fixed 3-dimensional projections (out of 20)
takes values 10, 11, 12, 13, 14 with respective class counts 1, 15, 16, 3, 1. In particular, C4 of
Definition 3.1 is the unique fixed equivalence class in dimension 4 attaining the minimum
count of 10 fixed projections. The maximum absolute cut determinant maxt |cC (t)| across the
36 fixed classes takes values 1, 2, 3 on 2, 12, 22 classes respectively.
(d) Among the 5,061 non-fixed equivalence classes in dimension 4, exactly 5 have all 8 extreme
induced projections fixed. In particular, the higher-dimensional analogue of Theorem 4 of [6]


12

LLUIS ERIKSSON

Table 1. Exact exhaustive classification of linear ordering configurations in dimensions d = 1, 2, 3, 4 (n = d + 1), reproducing OEIS A201973 [4] and showing the sharp
Conjecture 2 threshold at d = 4.
d n Equiv. classes Fixed Non-fixed Expansion-fixed Conj. 2 counterex.
1
2
3
4

2
3
4
5

1
2
21
5097

1
1
4
36

0
1
17
5061

1
1
4
19

0
0
0
17

(the extreme-vertex non-fixity characterization) fails in dimension d = 4, as witnessed explicitly
by the configuration N4 on {0, 1, 2, 3, 4} defined by
(10) N4 :

0 < 1 < 2 < 3 < 4,

0 < 2 < 4 < 3 < 1,

2 < 0 < 1 < 4 < 3,

3 < 2 < 0 < 1 < 4.

Proof. Parts (a), (b), and (c) are established by exhaustive exact-integer enumeration of all equivalence classes for d ∈ {1, 2, 3, 4} in verify/verify_zero_float.py (summarized in Tables 1 and 2
and Figure 2): every equivalence class in dimension d = 4 is canonically represented by fixing the
first ordering to (0, 1, 2, 3, 4) and taking the lexicographically minimal triple of undirected remaining orderings
across the 8 choices of pivot row and reversal, generating all 5,097 orbits from the
60+2
= 37,820 unordered triples of undirected permutations of {0, 1, 2, 3, 4}. For each class, fixity
3
is decided via Theorem 2.1(c) by exact integer evaluation of 4 × 4 shifted determinants over the
44 = 256 cut tuples, and formal fixity by expansion is decided by exact evaluation of all 20 induced
3-dimensional projections (27 cuts each) and all 20 ordered pairs (ei , ej ).
For part (d), the 5 non-fixed classes with all 8 extreme projections fixed are identified by the same
exhaustive pass, and the failure of the extreme-vertex criterion for N4 is completely self-contained:
• Non-fixity of N4 : Consider the two explicit integer point matrices
1 1 1 1 1
0
1 2 12 13


0
13
1 12 2 
X+ = 

,
 1 11 0 13 12
11 12 1 0 13




1
0

X− = 
0
1
3


1
2
5
2
4

1
3
1
0
2

1
4
4
5
0

1
5

3
.
4
5


Direct inspection confirms that each row k ∈ {1, 2, 3, 4} of both X + and X − strictly satisfies the k-th linear ordering of (10), while exact integer determinant evaluation yields
det(X + ) = +2128 > 0 and det(X − ) = −322 < 0 (also kernel-checked in Lean theorem
N4_opposite_sign_realizations). Hence N4 is non-fixed (across its 256 cuts, N4 has
cut-determinant counts −2 : 5, −1 : 131, 0 : 119, +1 : 1).
• All 8 extreme projections of N4 are fixed: Indexing the four coordinates of (10) as b1 , b2 , b3 , b4 ,
the 8 extreme pairs (e, bk ) (k ∈ {1, 2, 3, 4}) of N4 are (0, b1 ), (4, b1 ), (0, b2 ), (1, b2 ), (2, b3 ), (3, b3 ),
(3, b4 ), and (4, b4 ). For each of these 8 induced 3-dimensional configurations, all nonzero cut
determinants (among the 33 = 27 cuts) share a single strict sign (namely nonpositive with
minimum −2 for (0, b1 ) and (2, b3 ), nonpositive with minimum −1 for (3, b3 ), (3, b4 ), and
(4, b4 ), and nonnegative with maximum +1 for (4, b1 ), (0, b2 ), and (1, b2 )), as directly kernelchecked in Lean theorem N4_all_8_extreme_projections_fixed (using 0-based coordinate
indices 0, 1, 2, 3 in Lean).
□
6. Conclusion
We have completely resolved both conjectures of Gioan, Sol, and Subsol [6] across all dimensions
d ≥ 1 (n = d + 1 ≥ 2). Conjecture 1 (equivalence of fixity and formal fixity for linear ordering
configurations) holds unconditionally in every dimension d ≥ 1 via the exact adjacent-gap multilinear expansion and cut-determinant characterization (Theorem 2.1 and Corollary 2.2). By contrast,
Conjecture 2 (equivalence of fixity and formal fixity by inductive cofactor expansion) exhibits a
sharp phase transition at dimension d = 4: it holds for d ∈ {1, 2, 3} and fails in every dimension


RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES

13

Table 2. Fine invariants across all 36 fixed equivalence classes in dimension d = 4
(n = 5) and direct cut-determinant distributions for C4 , C5 , and N4 .
Invariant (exact integer computation)

Distribution

Fixed d = 4 classes by total fixed projections (out of 20)
Fixed d = 4 classes by max fixed projections at a single vertex
Fixed d = 4 classes by maxt |cC (t)|
Non-fixed d = 4 classes with all 8 extreme projections fixed
Direct cut-determinant counts for C4 (256 cuts)
Direct cut-determinant counts for C5 (3125 cuts)
Direct cut-determinant counts for N4 (256 cuts)

16
15

15.0
12.5
10.0
7.5

Unique 4 (

10/20)

5.0
2.5
0.0

3
1

10

1

11

12

13

Number of fixed 3D projections (out of 20)

14

25
Number of fixed equivalence classes

Number of fixed equivalence classes

(a) Fixed-projection counts across all 36 fixed d = 4 classes
17.5

10 : 1, 11 : 15, 12 : 16, 13 : 3, 14 : 1
3 : 17, 4 : 19
1 : 2, 2 : 12, 3 : 22
5 (out of 5061)
0 : 105, 1 : 133, 2 : 17, 3 : 1
0 : 1433, 1 : 1454, 2 : 224, 3 : 14
−2 : 5, −1 : 131, 0 : 119, 1 : 1

(b) Conjecture 2 split (19 vs 17) and max|c(t)| (36 total)
22

20

19
17

15
12

10
5
2

0

Expansion Conj. 2
counterex.
fixed

max|c| = 1 max|c| = 2 max|c| = 3

Figure 2. Exhaustive dimension-4 (n = 5) census across all 5,097 equivalence
classes (36 fixed). (a) Distribution of fixed classes by total count of fixed 3dimensional projections (out of 20), highlighting C4 as the unique minimum at 10/20.
(b) Split of the 36 fixed classes into 19 expansion-fixed versus 17 Conjecture 2 counterexamples, alongside the distribution of maxt |cC (t)| ∈ {1, 2, 3}.
d ≥ 4, witnessed by the explicit cycle-contraction family Cd (Theorem 3.3) whose exact projection
spectrum consists of 2d + 2 fixed projections and d2 − d − 2 non-fixed projections with at most 3
fixed projections per vertex (Theorem 4.1). Finally, the exhaustive exact-integer classification of
all 5,097 equivalence classes in dimension d = 4 (Theorem 5.1) accounts for all 36 fixed classes (19
expansion-fixed and 17 non-expandable), establishes the uniqueness of C4 at the minimum projection count 10/20, and exhibits 5 non-fixed classes (one of which is represented by N4 ) refuting the
dimension-4 extension of the extreme-vertex non-fixity criterion.
Appendix A. Verification Architecture, Script Inventory, and Lean 4
Formalization
We distinguish explicitly among the three layers of justification in this paper:
(1) Self-contained analytical proofs in the body: Theorem 2.1, Lemma 3.2, Theorem 3.3(a,b), Theorem 4.1 (including the four-line proof of extreme-vertex peeling), and the individual counterexample verification of N4 in Theorem 5.1(d) are proved analytically in Sections 2 to 5.
(Theorem 3.3(c) combines our d ≥ 4 disproof with the cited d ∈ {2, 3} theorems of [6], and
Corollary 2.2 combines Theorem 2.1 with Proposition 1 of [6].)
(2) Primary computational proof of the exhaustive d ≤ 4 census: Theorem 5.1(a) to (c) and
the exact count of 5 exceptional non-fixed classes in Theorem 5.1(d) are established by the
exhaustive exact-integer enumeration in verify/verify_zero_float.py (zero floating-point
arithmetic).
(3) Finite computational checks and Lean 4.36.0 certificates: Finite checks through dimensions d =
10 or 12, 50-digit mpmath checks, adversarial unit tests, and the 16 Lean 4.36.0 theorems provide
auxiliary verification of finite algebraic cores, explicit d = 4 witnesses, and the dominance


14

LLUIS ERIKSSON

inequality of Theorem 2.1(c). They do not formalize the unrestricted infinite-dimension Schurcomplement proof, the general peeling induction, or the exhaustive 5,097-class census.
The companion MIT-licensed repository is publicly hosted at
https://github.com/lluiseriksson/gioan-sol-subsol-simplex-orientations
with all tracked source and verification files normalized to LF line endings via .gitattributes
and integrity-checked via sha256sum –check SHA256SUMS in continuous integration.
A.1. Computational verification scripts and exact coverage. Table 3 lists every verification
script, its exact invocation command, its verified functions, and the exact finite scope it checks.
Table 3. Complete inventory of computational and formal verification scripts and
their exact scope.
File

Command

Exact predicates and finite scope verified

verify/verify_zero_
float.py

pythonverify/verify_
zero_float.py

Zero-float Python stdlib only; self-audits AST count
(0, 0, 0) via check_ast_zero_float (counting float
literals, float() calls, and banned floating-point
imports). Runs verify_cone_and_contraction (U , 9
cross products, 27 generator dets, 343 indexed
e1 × R
e2 × R
e3 covering all 120
contracted 3 × 3 dets over R
distinct triples, and 2 × 2 dets over B2′ × B3′ and
B1′′ × B2′′ ); verify_Cd_family (exact exhaustive cut
dets for C4 [256] and C5 [3125], witness +1 for C4 to C12 ,
extreme-peeling certificates for all d2 − d − 2 non-fixed
projections for d = 4 to 10, exact-Q multilinear check on
C4 ); verify_low_dim_and_d4_census (primary
computational proof of Theorem 5.1(a) to (c) and count
5 in (d) across all 1, 2, 21, 5097 classes for d = 1, 2, 3, 4
via cut_sign_and_range and
is_formally_fixed_by_expansion, plus N4 realizations
det = +2128, −322). Writes verify/results.json.

verify/hp_check.py

pythonverify/hp_check.py

Independent 50-digit mpmath check: verifies (5) on C4 at
irrational gaps to relative error < 10−42 (achieved
4.55 × 10−51 ), verifies det(MCd ) > 0 at irrational and
extreme-gap realizations for d = 4 to 8, and brackets
the singular convex combination
λ∗ ≈ 0.121911476971 . . . between X + and X − for N4 to
50-digit working precision. Prints HP_ALL_PASS.

tests/test_
adversarial.py

pytest-v-Werrortests/

10 unit and adversarial negative-control tests: AST
(0, 0, 0) gate, Leibniz O(n!) cross-check of Bareiss and
fast determinants, d = 3 negative control (0
Conjecture 2 failures among 4 fixed classes), single-swap
perturbation breaking C4 fixity, duplicate/reversed row
non-fixity, exact C4 (10/20) and C5 (12/30) projection
counts, N4 extreme-projection check, exact-Q
multilinear checks, and results.json consistency.

scripts/make_
figures.py

pythonscripts/make_
figures.py

Generates figures/fig_cycle_contraction.pdf and
figures/fig_d4_census.pdf directly from
verify/results.json with exact data assertions.

scripts/check_tex_
parity.py

pythonscripts/check_tex_
parity.py

Parses real numeric cells of Tables 1 and 2 in
paper/main.tex and verifies exact match against
verify/results.json, plus checks zero banned dashes
and author spelling.

lean/

lake build –wfail &&
lake env lean
AuditAxioms.lean

Pure-Init Lean 4.36.0 kernel verification of 16 theorems
(Table 4) with warningAsError = true, zero sorry,
zero admit, zero native_decide, and independent
replay via lake env leanchecker –fresh
SimplexOrientations.


RESOLUTION OF THE GIOAN, SOL, AND SUBSOL CONJECTURES

15

A.2. Lean 4.36.0 theorem inventory and axiom summary. The Lean 4.36.0 package in
lean/SimplexOrientations/Basic.lean uses Lean’s Init library only (no Mathlib or external
dependencies) and formalizes the finite indexed-list algebraic bounds of Lemma 3.2 and Theorems 3.3 and 4.1, the explicit d = 4 certificates for C4 and N4 , and the general all-dimension
dominance inequality of Theorem 2.1(c). In particular, the Lean lists R1, R2, R3 of length 7
e1, R
e2, R
e 3 (and
(and B2_a1b1, B3_a1b1, B1_a2b3, B2_a2b3 of length 5) encode the indexed lists R
′
′
′′
′′
e
e
e
e
B2 , B3 , B1 , B2 ) with repetitions defined in Lemma 3.2 and Theorem 4.1, whose distinct entry sets
are R1 , R2 , R3 (|R1 | = 6, |R2 | = 4, |R3 | = 5) and B2′ , B3′ , B1′′ , B2′′ (3, 3, 4, 3). The Lean package
does not formalize the general symbolic Schur-complement proof, the general peeling induction
for d ≥ 5, or the exhaustive 5,097-class enumeration. Table 4 summarizes all 16 Lean theorem names, their exact formalized scope, and their dependency sets reported by #print axioms
in lean/AuditAxioms.lean; every theorem depends on at most {propext, Quot.sound} (zero
Classical.choice, zero Lean.ofReduceBool, zero sorry).
Table 4. Summary inventory of all 16 theorems in SimplexOrientations.Basic
and their summarized #print axioms dependency sets in Lean 4.36.0.
Theorem name (SimplexOrientations.*)

Formalized scope

Axiom summary

basis_U_det
basis_U_inv_left

det(U ) = −1 for basis matrix U of G1
∀v ∈ Z3 , (vU −1 )U = v

basis_U_inv_right

∀c ∈ Z3 , (cU )U −1 = c

cross_products_in_zero_one
all_27_generator_dets_in_zero_one

All 9 cross products wU × vU ∈ {0, 1}3
All 27 determinants
det(G1 × G2 × G3 ) ⊆ {0, 1}
e1 (6 distinct in
All 7 indexed entries of R
R1 ) lie in NG1
e3 (5 distinct in
All 7 indexed entries of R
R3 ) lie in NG3
All 73 = 343 indexed dets over
e1 × R
e2 × R
e3 (120 distinct) lie in
R
{0, 1, 2, 3}
e2′ × B
e3′ (9
All 25 indexed dets over B
distinct) lie in {−1, 0}
e1′′ × B
e2′′ (12
All 25 indexed dets over B
distinct) lie in {0, 1}
All 44 = 256 cut determinants of C4 lie in
{0, 1, 2, 3}
Explicit cut tuple of C4 attains det = +1
Every v ∈ Fin 5 of C4 has a coordinate
with +/− induced 4 × 4 cut dets
X + , X − strictly satisfy N4 with
det = +2128, −322
All 8 extreme 3-dimensional projections
of N4 are fixed
∀d ≥ 1, c0 ≥ 1, R ≥ 0, R(R + 2)d−1 <
c0 (R + 2)d

[propext]
[propext,
Quot.sound]
[propext,
Quot.sound]
[propext]
[propext]

cone_decomp_R1
cone_decomp_R3
all_343_contracted_dets_in_0123

a1b1_2x2_dets_in_neg1_0
a2b3_2x2_dets_in_0_1
C4_all_256_cuts_in_0123
C4_witness_cut_one
C4_every_vertex_has_nonfixed_projection
N4_opposite_sign_realizations
N4_all_8_extreme_projections_fixed
multilinear_dominance_pos

[propext]
[propext]
[propext]

[propext]
[propext]
[propext]
[propext]
[propext,
Quot.sound]
[propext]
[propext,
Quot.sound]
[propext,
Quot.sound]

References
[1] A. Björner, M. Las Vergnas, B. Sturmfels, N. White, and G. M. Ziegler, Oriented Matroids, 2nd ed., Encyclopedia
of Mathematics and its Applications, vol. 46, Cambridge University Press, Cambridge, 1999.
[2] R. A. Brualdi and B. L. Shader, Matrices of Sign-Solvable Linear Systems, Cambridge Tracts in Mathematics,
vol. 116, Cambridge University Press, Cambridge, 1995.
[3] E. Gioan, K. Sol, and G. Subsol, Orientations of simplices determined by orderings on the coordinates of their
vertices, in Proceedings of the 23rd Canadian Conference on Computational Geometry (CCCG 2011), Toronto,
2011, 6 pp.
[4] E. Gioan, K. Sol, and G. Subsol, Sequence A201973, The On-Line Encyclopedia of Integer Sequences, 2011,
https://oeis.org/A201973.


16

LLUIS ERIKSSON

[5] E. Gioan, K. Sol, and G. Subsol, A combinatorial method for 3D landmark-based morphometry: application to the
study of coronal craniosynostosis, in Medical Image Computing and Computer-Assisted Intervention (MICCAI
2012), Lecture Notes in Computer Science, vol. 7512, Springer, 2012, pp. 533 to 541.
[6] E. Gioan, K. Sol, and G. Subsol, Orientations of simplices determined by orderings on the coordinates of their
vertices, arXiv:1602.01641 [cs.DM], February 2016.
[7] K. Sol, Une approche combinatoire novatrice fondée sur les matroïdes orientés pour la caractérisation de la morphologie 3D des structures anatomiques, Ph.D. Dissertation, Université Montpellier 2, France, 2013.

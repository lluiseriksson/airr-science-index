# Volume Products of Root-Lattice Voronoi Cells, Gosset Polytopes and Demicubes: Exact Values Derived from Classical Data

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2C1VEAAQFT93GVRJ/](https://airr.science/papers/ARR-2026-2C1VEAAQFT93GVRJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2C1VEAAQFT93GVRJ/ARR-2026-2C1VEAAQFT93GVRJ-v1.pdf](https://airr.science/papers/ARR-2026-2C1VEAAQFT93GVRJ/ARR-2026-2C1VEAAQFT93GVRJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2C1VEAAQFT93GVRJ` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16eqpuzzlecycle18v2
- **AIRR-RATING-1.4 Screening:** 5.10/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262c1veaaqft93gvrj.v1](https://n2t.net/ark:/77985/a1arr20262c1veaaqft93gvrj.v1)

## How to Cite

> Lluis Eriksson (2026). Volume Products of Root-Lattice Voronoi Cells, Gosset Polytopes and Demicubes: Exact Values Derived from Classical Data. AIRR.SCIENCE, ARR-2026-2C1VEAAQFT93GVRJ (v1). https://airr.science/papers/ARR-2026-2C1VEAAQFT93GVRJ/

```bibtex
@article{arr_2026_2c1veaaqft93gvrj,
  author  = {Lluis Eriksson},
  title   = {{Volume Products of Root-Lattice Voronoi Cells, Gosset Polytopes and Demicubes: Exact Values Derived from Classical Data}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2C1VEAAQFT93GVRJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-2C1VEAAQFT93GVRJ/},
}
```

## Abstract

The Voronoi cell V() of a simply-laced root lattice \A_n, D_n, E_6, E_7, E_8\ is the polar of its root polytope P(), and its volume is. Both facts are classical, and so are the volumes of the root polytopes (Rogers and Shephard for A_n; Bacher, de la Harpe and Venkov for all types). Multiplying them gives the volume product (Mahler volume) (V()) = (P()), which, as far as we could find, has not been tabulated. This note records the resulting values, (V(A_n)) = (n+1) 2nn/n!, (V(D_n)) = 2^n+1(2^n-n)/n!, (V(E_6)) = 117/10, (V(E_7)) = 296/35, (V(E_8)) = 57/7, and three elementary consequences: the two classical families agree at n = 3, V(D_n) has the larger product for 4 n 10 and V(A_n) for all n 11; the Blaschke-Santal\'o efficiency of V(E_7) lies slightly below that of V(E_6); and V(E_d) has the largest volume product among the polytopes considered in dimensions 6, 7, 8. We also treat two families that are not root polytopes. For the demicube h _n (the convex hull of the even vertices of [-1,1]^n) we compute the gauge of the polar body and obtain (h _n^) = 2^n(n-1)/((n-2)\,n!), so that (h _n)/ (Q_n) = n-1n-2(1-2^n-1/n!), with maximum 43/36 at n = 6. For the Gosset polytopes 2_21 and 3_21 a facet-polarity lemma along the vertex-figure chain h _5, 2_21, 3_21, 4_21 gives (2_21) = 729/80 and (3_21) = 4352/525, and reproduces (V(E_8)) = 1 as a consistency check. The arguments for A_n, D_n and the demicubes are elementary and complete on paper. Those for the Gosset polytopes and for E_6, E_7, E_8 are computer-assisted: they rest on finite facts about explicit point sets (including the complete list of facets of 2_21, 3_21, 4_21, P(E_6) and P(E_7)) that are established by an exact rational computation. A small Lean 4 file certifies the final integer arithmetic only; it does not formalise any geometry.

## Full Text

AIRR.SCIENCE · ARR-2026-2C1VEAAQFT93GVRJ v1 [Mathematics] 18 Dec 2026

Volume Products of Root-Lattice Voronoi Cells, Gosset
Polytopes and Demicubes: Exact Values Derived from
Classical Data
Lluis Eriksson
editor@airr.science

December 18, 2026 (version 2)

Abstract
The Voronoi cell V (Λ) of a simply-laced root
√ lattice Λ ∈ {An , Dn , E6 , E7 , E8 } is the polar
of its root polytope P (Λ), and its volume is det Λ. Both facts are classical, and so are the
volumes of the root polytopes (Rogers and Shephard for An ; Bacher, de la Harpe and Venkov
for all types).
Multiplying them gives the volume product (Mahler volume) MS (V (Λ)) =
√
Vol(P (Λ)) det Λ, which, as far as we could
This note records the
 find, has not been tabulated.
n+1 n
resulting values, MS (V (An )) = (n + 1) 2n
(2 − n)/n!, MS (V (E6 )) =
n /n!, MS (V (Dn )) = 2
117/10, MS (V (E7 )) = 296/35, MS (V (E8 )) = 57/7, and three elementary consequences: the two
classical families agree at n = 3, V (Dn ) has the larger product for 4 ≤ n ≤ 10 and V (An ) for all
n ≥ 11; the Blaschke-Santaló efficiency of V (E7 ) lies slightly below that of V (E6 ); and V (Ed ) has
the largest volume product among the polytopes considered in dimensions 6, 7, 8. We also treat two
families that are not root polytopes. For the demicube hγn (the convex hull of the even vertices
of [−1, 1]n ) we compute the gauge of the polar body and obtain Vol(hγn◦ ) = 2n (n − 1)/((n − 2) n!),
n−1
so that MS (hγn )/MS (Qn ) = n−1
/n!), with maximum 43/36 at n = 6. For the Gosset
n−2 (1 − 2
polytopes 221 and 321 a facet-polarity lemma along the vertex-figure chain hγ5 , 221 , 321 , 421 gives
MS (221 ) = 729/80 and MS (321 ) = 4352/525, and reproduces Vol(V (E8 )) = 1 as a consistency
check. The arguments for An , Dn and the demicubes are elementary and complete on paper.
Those for the Gosset polytopes and for E6 , E7 , E8 are computer-assisted: they rest on finite
facts about explicit point sets (including the complete list of facets of 221 , 321 , 421 , P (E6 ) and
P (E7 )) that are established by an exact rational computation. A small Lean 4 file certifies the
final integer arithmetic only; it does not formalise any geometry.

1

Introduction

1.1

Setting

For a convex body K ⊂ Rd (compact, convex, nonempty interior) and c ∈ int K let (K − c)◦ = {y :
⟨y, x − c⟩ ≤ 1 ∀x ∈ K}. The volume product, or Mahler volume, of K is
MS (K) := min Vold (K) Vold ((K − c)◦ ).
c∈int K

The minimum is attained at a unique point s(K), the Santaló point [19, 15, 10]. The Blaschke-Santaló
inequality states MS (K) ≤ ωd2 with ωd = π d/2 /Γ(d/2 + 1) the volume of the unit ball B2d , and we
write Eff d (K) := (MS (K)/ωd2 )1/d ∈ (0, 1]. Mahler’s conjecture [14] concerns the opposite direction:
MS (K) ≥ MS (Qd ) = 4d /d! for centrally symmetric K and MS (K) ≥ MS (∆d ) = (d + 1)d+1 /(d!)2
in general; see [12, 10]. Here Qd = [−1, 1]d , B1d is the cross-polytope and ∆d a simplex.
Exact values of MS are known for few families. The purpose of this note is to record exact
values for a family of highly symmetric polytopes for which all necessary ingredients are classical:
Voronoi cells of the root lattices An , Dn , E6 , E7 , E8 , the Gosset polytopes 221 and 321 , and the
demicubes. We use the normalisation in which roots have squared norm 2.
1


1.2

Two standard lemmas

Lemma 1.1 (Santaló point of a vertex-transitive polytope). Let K ⊂ Rd be a convex body and G
a group of orthogonal maps with gK = K for all g ∈ G. Then g s(K) = s(K) for all g ∈ G. In
particular, if K is a d-polytope whose vertices have centroid 0 and G acts transitively on the vertices,
then s(K) = 0 and MS (K) = Vold (K) Vold (K ◦ ).
Proof. For orthogonal g with gK = K we have K − gc = g(K − c) and (gL)◦ = gL◦ , so c 7→
Vol((K − c)◦ ) is G-invariant on int K. Its minimiser is unique, hence fixed by G. Now let x be
fixed by a vertex-transitive G. Then ⟨x, gv⟩ = ⟨gx, gv⟩ = ⟨x, v⟩, so ⟨x, v⟩ takes one value κ on all
P
N vertices. Summing over the vertices gives N κ = ⟨x, v⟩ = 0, so x is orthogonal to every vertex.
The vertices of a d-polytope span Rd , hence x = 0.
The lemma applies to every body in this note: ∆n (symmetric group), hγn with n ≥ 3 (permutations and even sign changes), 221 and 321 (reflection groups, verified in Section 3), and all centrally
symmetric bodies (G = {±1} already forces s(K) = 0). This settles the choice c = 0 for the bodies
that are not centrally symmetric (∆n , hγn with n odd, 221 ).
Lemma 1.2 (Voronoi cell of a root lattice; classical). Let Λ ⊂ Rd be a lattice of rank d with
integer inner products that is generated by its set Φ of vectors of squared norm 2 (the roots), and let
P (Λ) := conv Φ. Then the Voronoi cell of the origin is
V (Λ) = {x : ⟨x, v⟩ ≤ 12 ∥v∥2 ∀v ∈ Λ} = {x : ⟨x, r⟩ ≤ 1 ∀r ∈ Φ} = P (Λ)◦ ,
√
Vold (V (Λ)) = det Λ, and
√
MS (V (Λ)) = MS (P (Λ)) = Vold (P (Λ)) det Λ.

(1)

(2)

Proof. This is in Conway and Sloane [4], [6, Ch. 21]; we include the short argument. Only the
inclusion of the middle set in the first needs proof. Let 0 ̸= v ∈ Λ and write v = r1 + · · · + rk
with ri ∈ Φ and k minimal. Inner products of roots lie in {0, ±1, ±2}. If ⟨ri , rj ⟩ = −2 for some
i ̸= j then ri + rj = 0, and if ⟨ri , rj ⟩ = −1 then ri + rj ∈ Φ; in both cases k could be reduced.
Hence ⟨ri , rj ⟩ ≥ 0 for i ̸= j and ∥v∥2 ≥ 2k. If ⟨x, r⟩ ≤ 1 for all roots, then ⟨x, v⟩ ≤ k ≤ 12 ∥v∥2 . The
volume statement holds because V (Λ) is a fundamental domain. Finally −Φ = Φ, so both bodies
are centrally symmetric, and P ◦◦ = P gives (2).
The determinants are det An = n + 1, det Dn = 4, det E6 = 3, det E7 = 2, det E8 = 1 [6]. In
Section 3 we realise E7 and E6 as the lattices generated by the roots of E8 orthogonal to e1 − e2 ,
respectively to e1 − e2 and e2 − e3 . For these concrete root sets Certificate C04 exhibits simple roots,
checks that they generate all roots, and computes their Gram determinants 2 and 3 (and 1 for E8 ).
Lemma 1.2 applies to them: a vector of squared norm 2 in such a lattice is a root of E8 lying in the
same subspace, hence one of the given roots.

1.3

What is known and what is added

We want to be explicit that almost every ingredient below is in the literature.
• Voronoi cells of root lattices. Their description as polars of root polytopes, their vertices, and
their volumes are due to Conway and Sloane [4], [6, Ch. 21]; further information on the face
structure of the Voronoi and Delaunay cells of root lattices is in [5, 16].
• Volumes of root polytopes. Vol(P (An )) = 2n
n Vol(∆n ) is the equality case of the Rogers-Shephard
difference body inequality [18]. Bacher, de la Harpe and Venkov [2] give the volumes of conv Φ for
the classical types (their Proposition 4, including 2n (2n − n)/n! for Dn ) and the Ehrhart series for
E6 , E7 , E8 (their Théorème 4), from which we read off (as the sums of the numerator
coefficients)
√
√
the normalised volumes
2808,
21312
and
328320,
that
is,
Vol(P
(E
))
=
2808
3/6!
=
39 3/10,
6
√
√
Vol(P (E7 )) = 21312 2/7! = 148 2/35 and Vol(P (E8 )) = 328320/8! = 57/7. Ardila, Beck,
Hoşten, Pfeifle and Seashore [1] construct unimodular triangulations of the boundaries of P (An ),
P (Cn ), P (Dn ) whose h-vectors imply the same volumes for the classical types; see also [3].
2


Table 1: Sources of the ingredients and what is done in this note.
Object

Classical input (source)

V (Λ), Λ a root lattice
P (An ), P (Dn )

V (Λ) = P (Λ)◦ , Vol V (Λ) =
[4, 6, 5, 16]
Volumes [18, 2, 1]

Done here
√

det Λ

P (E6 ), P (E7 ), P (E8 )

Volumes via Ehrhart series [2]; facet
data [7, 8, 9, 5]

221 , 321

Vertex figures, facet counts [11, 8, 9];
volumes tabulated in [17]

hγn

Combinatorics [8]; inequality
description (parity polytope) [13]

Short proof (Lemma 1.2); product
with Vol P (Λ).
An quoted; elementary rederivation
for Dn ; comparison of MS (V (An ))
and MS (V (Dn )).
Independent derivation with
exhaustive exact facet enumeration;
efficiency comparison.
Derivation of volumes; polar volumes
and MS (to our knowledge not
recorded).
Gauge and volume of the polar; MS
(to our knowledge not recorded).

• Gosset polytopes. The polytopes 221 , 321 , 421 , 122 , 231 , their vertex figures and their facet counts
go back to Gosset and Coxeter [11, 7, 8, 9]. The volumes of 221 and 321 are listed, without
derivation, in online polytope tables [17]; we know of no published derivation, but we do not
claim these volumes as new.
• Demicubes. The demicube is the parity polytope; its description by the inequalities of
Lemma 2.1(ii) is due to Jeroslow [13]. Lemma 2.1 rederives it on the way to the polar volume.
• Vertex figures and polarity. That the facet of P ◦ dual to a vertex v of P is, up to a projective map,
the polar of the vertex figure of P at v is standard [20, Sec. 2.3], [8]. Lemma 3.1 is the metric
form of this fact that we need (an explicit homothety under an equal-inner-product hypothesis);
we do not regard it as new.
Consequently the values MS (V (Λ)) in Theorems 1.3 and 1.6 are one-line consequences of [4, 18, 2]
via (2). What this note adds is modest:
(i) the tabulation of these volume products and their comparison (crossover of An and Dn at n = 11,
the efficiency ordering of E6 , E7 , E8 , the orderings in dimensions 6, 7, 8);
(ii) the polar volume of the demicube for all n (Theorem 1.4), obtained from an explicit gauge;
(iii) the polar volumes of 221 and 321 (Theorem 1.5), obtained from a facet-polarity lemma along the
vertex-figure chain;
(iv) independent derivations of the volumes of P (Dn ), P (E6 ), P (E7 ), P (E8 ), 221 and 321 , the
exceptional ones by an exact computational enumeration of the facets that does not rely on the
tabulated facet data. (The volume of P (An ), the determinants of the lattices and MS (∆d ) are
quoted from the literature.)
A keyword search of the arXiv and the web in December 2026 (“volume product” or “Mahler volume”
together with “root polytope”, “Voronoi cell”, “root lattice”, “Gosset”, “demihypercube”, “E8 ”)
found no earlier computation of items (i) to (iii). A search of this kind cannot establish priority,
and given how elementary the results are we would not be surprised if some of them were known to
specialists. Table 1 summarises the position.

1.4

Statements

Theorem 1.3 (An and Dn ).
√
√

(a) For n ≥ 2: Voln (P (An )) = n + 1 2n
n + 1, and
n /n!, Voln (V (An )) =
(n + 1) 2n
(n + 1) 2n
n
n
MS (V (An )) =
=
MS (Qn ) ∼
n!
4n


r

n
MS (Qn ).
π

(3)

(b) For n ≥ 3: P (Dn ) = Qn ∩ 2B1n , Voln (P (Dn )) = 2n (2n − n)/n!, Voln (V (Dn )) = 2, and
MS (V (Dn )) =

2n+1 (2n − n)
n
= 2 1 − n MS (Qn ).
n!
2


3


(4)


(c) MS (V (A3 )) = MS (V (D3 )) = 40/3 (the lattices A3 and D3 are isometric); MS (V (Dn )) >
MS (V (An )) for 4 ≤ n ≤ 10; and MS (V (An )) > MS (V (Dn )) for all n ≥ 11.
The volumes in (a) and (b) are classical (Section 1.3).
Theorem 1.4 (Demicubes). For n ≥ 3 let hγn := conv{x ∈ {±1}n : i xi = +1} be the demicube
(also called half-cube or demihypercube). Then Voln (hγn ) = 2n (1 − 2n−1 /n!),
Q

2
Voln (hγn◦ ) =

n (n − 1)

(n − 2) n!

MS (hγn )
n−1
2n−1
= ρ(n) :=
1−
MS (Qn )
n−2
n!

,

!

(5)

.

We have ρ(3) = 2/3 (here hγ3 = ∆3 ), ρ(4) = 1 (here hγ4 is a cross-polytope), ρ(n) > 1 for all n ≥ 5,
and ρ attains its maximum 43/36 ≈ 1.1944 only at n = 6; moreover ρ(n) = 1 + n1 + O(n−2 ).
Theorem 1.5 (Gosset polytopes 221 , 321
√, 421 ). Let 421 = P (E8 ), let 321 be its vertex figure, 221 the
vertex figure of 321 , all with edge length 2 and centred at 0 (explicit coordinates in Section 3). The
vertex figure of 221 is congruent to 12 hγ5 .
√
√
(a) 221 (dimension 6, 27 vertices, 72+27 = 99 facets): Vol6 (221 ) = 3/2, Vol6 ((221 )◦ ) = 243 3/40,
MS (221 ) = 729/80, Eff 6 ≈ 0.8359.
√
(b) 321√(dimension 7, 56 vertices, 576 + 126 = 702 facets): Vol7 (321 ) = 34 2/35, Vol7 ((321 )◦ ) =
64 2/15, MS (321 ) = 4352/525, Eff 7 ≈ 0.8680.
(c) 421 (dimension 8, 240 vertices, 17280 + 2160 = 19440 facets): Vol8 (421 ) = 57/7 (in agreement
with [2]), and the same recursion gives Vol8 ((421 )◦ ) = 1, in agreement with det E8 = 1. Hence
MS (V (E8 )) = MS (P (E8 )) =

57
2565
=
MS (Q8 ),
7
512

Eff 8 (V (E8 )) ≈ 0.915693.

(6)

√
Theorem
1.6 (Exceptional root lattices). With Vol6 (P (E6 )) = 39 3/10 and Vol7 (P (E7 )) =
√
148 2/35 (in agreement with [2]),
MS (V (E6 )) =

117
,
10

MS (V (E7 )) =

296
,
35

MS (V (E8 )) =

57
.
7

(7)

The efficiencies are not monotone in the rank:
Eff 7 (V (E7 )) ≈ 0.870523 < Eff 6 (V (E6 )) ≈ 0.871495 < Eff 8 (V (E8 )) ≈ 0.915693.

(8)

The inequality Eff 6 (V (E6 )) < Eff 8 (V (E8 )) is equivalent to the integer inequality 21064 ·73 < 328323 ·54 .
Proposition 1.7 (Orderings in dimensions 6, 7, 8).
d=6:

MS (∆6 ) < MS (Q6 ) < MS (hγ6 ) < MS (V (A6 )) < MS (221 )
< MS (V (D6 )) < MS (V (E6 )) < MS (B26 ),

d=7:

MS (∆7 ) < MS (Q7 ) < MS (hγ7 ) < MS (V (A7 )) < MS (V (D7 ))
< MS (321 ) < MS (V (E7 )) < MS (B27 ),

d=8:

MS (∆8 ) < MS (Q8 ) < MS (hγ8 ) < MS (V (A8 )) < MS (V (D8 ))
< MS (V (E8 )) < MS (B28 ).

The last inequality in each line is an instance of the Blaschke-Santaló inequality; the others are
comparisons of explicit rational numbers.

2

Classical families and demicubes

Proof of Theorem 1.3. (a) The roots of An are ei −√
ej (0 ≤ i =
̸ j ≤ n) in the hyperplane xi = 0
of Rn+1 . With ∆n = conv{e0 , . . . , en }, of n-volume n + 1/n!, the difference body ∆n − ∆n is the
convex hull of the differences of vertices, so P (An ) = ∆n − ∆n and Voln (P (An )) = 2n
n Voln (∆n )
 n
−1/2 .
by [18]. Lemma 1.2 gives the rest, and 2n
/4
∼
(πn)
n
P

4


xi ≤ 2}. At a vertex of T
(b) The roots are ±ei ± ej (i < j). Put T := {x ∈ [0, 1]n :
P
xi ≤ 2 are active, so at least n − 1 coordinates
at least n of the constraints xi ≥ 0, xi ≤ 1,
lie in {0, 1}, and then the last one is an integer as well. Thus the vertices of T are 0, ei and
ei + ej . Since ei = 12 (ei + ej ) + 12 (ei − ej ) and 0 lie in P (Dn ), we get T ⊂ P (Dn ), and by sign
P
symmetry Qn ∩ 2B1n ⊂ P (Dn ); the reverse inclusion is clear. Next, T is the simplex {x ≥ 0, xi ≤
2} (volume 2n /n!) minus the n corners {xi > 1}, which are pairwise disjoint (two coordinates
P
exceeding 1 contradict xi ≤ 2) and are translates of the unit
√ corner simplex (volume 1/n!). Hence
n
n
Voln (P (Dn )) = 2 (2 − n)/n!. The value Voln (V (Dn )) = det Dn = 2 can also be seen directly:
V (Dn ) = {u : |ui | + |uj | ≤ 1 ∀i < j} meets the positive orthant in [0, 12 ]n together with n disjoint
pieces on which one coordinate uk = t ∈ ( 12 , 1] and all others are at most 1 − t, of total volume
R1
2−n + n 1/2
(1 − t)n−1 dt = 2 · 2−n .
 n
n
(c) Let an := (n + 1) 2n
n /4 and bn := 2(1 − n/2 ) be the two ratios to MS (Qn ). The
cases 3 ≤ n ≤ 11 are checked by direct evaluation (Certificate C02; the cases n = 3, 4, 10, 11
n
are also Lean item L3). For n ≥ 11 we have an+1 /an = (n+2)(2n+1)
= 1 + 2(n+1)
2 > 1, so
2(n+1)2
an ≥ a11 = 8465184/4194304 > 2 > bn .
P

For orientation: bn /an is largest at n = 6, where it is approximately 1.1478, and a11 /b11 ≈ 1.0146.
We turn to the demicube. Let En ⊂ {±1}n be the set of sign vectors with an even number of
minus signs and On its complement; we call a sign vector even or odd accordingly.
Lemma 2.1 (Polar of the demicube). Let n ≥ 3 and h(u) := maxw∈En ⟨w, u⟩, so that hγn◦ = {u :
h(u) ≤ 1}. Then
∥u∥1 − 2 mini |ui |
∥u∥1

(

h(u) =

if all ui ̸= 0 and the sign vector of u is odd,
otherwise.

Consequently:

1
ε : ε ∈ On } ;
(i) hγn◦ = conv {±ei }i≤n ∪ { n−2
(ii) hγn = {x ∈ [−1, 1]n : ⟨ε, x⟩ ≤ n − 2 ∀ε ∈ On };
(iii) in the closed orthant of an even sign vector, hγn◦ coincides with B1n ; in the closed orthant of an
odd sign vector ε it is the union of conv(0, Fε ), where Fε = conv{εi ei } is the facet of B1n , and
1
the simplex Πε = conv(Fε ∪ { n−2
ε}).
Proof. For w ∈ {±1}n let D be the set of indices with ui ̸= 0 and wi =
̸ sign(ui ); then ⟨w, u⟩ =
P
∥u∥1 − 2 i∈D |ui |. If some ui = 0, or if the sign vector of u is even, there is w ∈ En with D = ∅ (a
coordinate with ui = 0 can be used to adjust the parity), so h(u) = ∥u∥1 . Otherwise every w ∈ En
has D ̸= ∅, so ⟨w, u⟩ ≤ ∥u∥1 − 2 mini |ui |, and equality holds for the even vector obtained from the
sign vector of u by flipping one coordinate of minimal modulus.
Fix an odd ε and use the coordinates ti = εi ui ≥ 0 on its closed orthant. By the formula, hγn◦ is
P
there the set {t ≥ 0 : ti − 2 mini ti ≤ 1} (on the boundary of the orthant mini ti = 0, so both cases
P
of the formula agree). It is the union over k of the sets Tk = {t ≥ 0 : tk = mini ti , i ti − 2tk ≤ 1}.
Substituting m = tk and si = ti − tk (i ̸= k), a linear map of determinant ±1, turns Tk into the
P
simplex {s ≥ 0, m ≥ 0, i̸=k si + (n − 2)m ≤ 1}, whose vertices correspond to t = 0, t = ei (i ̸= k)
1
1
and t = n−2
(1, . . . , 1), and whose volume is (n−2)
n! . The Tk overlap only in sets of measure zero. So
Voln hγn◦ ∩ orthant of ε =


n
(n − 2) n!

(ε odd),

=

1
n!

(ε even),

(9)

the even case because there hγn◦ is {t ≥ 0, ti ≤ 1}.
(i) Each listed point p has h(p) = 1: for ±ei this is the second case of the formula, and
1
n
2
h( n−2
ε) = n−2
− n−2
= 1 (equivalently: an even and an odd sign vector at Hamming distance k ≥ 1
have inner product n − 2k ≤ n − 2; this integer inequality is Lean item L5). Since hγn◦ is convex, it
contains the hull. Conversely, by the above every point of hγn◦ lies in a simplex whose vertices are 0,
1
some ±ei , and possibly one n−2
ε, and 0 = 21 e1 + 12 (−e1 ).
P

5


Figure 1: Ratios MS (K)/MS (Qn ). (a) V (An ), V (Dn ) and the demicube hγn for 3 ≤ n ≤ 18; the
first two cross between n = 10 and n = 11, and the demicube ratio peaks at n = 6. (b) The same
ratios in dimensions 6, 7, 8 together with V (Ed ).
(ii) By the bipolar theorem hγn = (hγn◦ )◦ , and by (i) this is the set of x with ⟨x, p⟩ ≤ 1 for the
listed points p.
P
P
(iii) The simplex Πε has the n + 1 facet inequalities ti ≥ 1 and ti − 2tk ≤ 1 (k = 1, . . . , n),
P
P
as one checks on its vertices. Hence Πε = { ti ≥ 1,
ti − 2 min ti ≤ 1}, which is the part of the
P
P
set above with ti ≥ 1; the part with ti ≤ 1 is conv(0, Fε ).
Part (iii) is the picture of hγn◦ as the cross-polytope with a pyramid erected on every second facet.
Convexity of this union and the disjointness of its pieces need no separate argument here, because
the union has been identified with the sublevel set of the support function h orthant by orthant.
Proof of Theorem 1.4. Summing (9) over the 2n−1 odd and 2n−1 even orthants,
Voln (hγn◦ ) = 2n−1

(n − 2) + n
2n (n − 1)
=
(n − 2) n!
(n − 2) n!

(the integer identity 2n (n − 2) + 2n−1 · 2 = 2n (n − 1) is Lean item L4). For the volume of hγn
use Lemma 2.1(ii): hγn is Qn minus the corners Cε = {x ∈ Qn : ⟨ε, x⟩ > n − 2}, ε ∈ On . With
P
yi = 1 −εi xi ∈ [0, 2] the corner becomes {y ≥ 0, yi < 2}, of volume 2n /n!. Two distinct odd vectors
P
ε, ε′ differ in a set S of at least two coordinates, so ⟨ε, x⟩ + ⟨ε′ , x⟩ = 2 i∈S
/ εi xi ≤ 2(n − 2) on Qn , and
the corners are disjoint. Hence Voln (hγn ) = 2n − 2n−1 · 2n /n!. Permutations and even sign changes
act transitively on En , whose centroid is 0, so Lemma 1.1 gives MS (hγn ) = Vol(hγn ) Vol(hγn◦ );
dividing by 4n /n! gives (5).
Sign of ρ(n) − 1. We have ρ(n) > 1 if and only if (n − 1)2n−1 < n!. This holds for n = 5
(64 < 120), with equality at n = 4, and if it holds for n ≥ 3 then (n + 1)! > (n + 1)(n − 1)2n−1 ≥ n2n ,
because (n + 1)(n − 1) ≥ 2n for n ≥ 3.
43 622 157
Maximum. Direct evaluation gives ρ(3), . . . , ρ(8) = 23 , 1, 52
45 , 36 , 525 , 135 , approximately 0.667,
1, 1.1556, 1.1944, 1.1848, 1.1630, so ρ(6) is the largest of these (Certificate C03, Lean item L6).
8
43
n−1
1
−2
For n ≥ 9, ρ(n) < n−1
n−2 ≤ 7 < 36 . The expansion follows from n−2 = 1 + n + O(n ) and the
superexponential decay of 2n−1 /n!.

6


3

Facet polarity, the Gosset chain and the exceptional lattices

3.1

The facet-polarity lemma

For a d-polytope P with 0 ∈ int P and a vertex v0 , the set Fv0 := {x ∈ P ◦ : ⟨v0 , x⟩ = 1} is a facet of
P ◦ , and every vertex of P ◦ lies on Fv for some vertex v of P [20, Sec. 2.3]. For a polytope W in a
linear subspace H with 0 in its relative interior we write W ⋆ := {y ∈ H : ⟨y, w⟩ ≤ 1 ∀w ∈ W } for its
polar inside H.
Lemma 3.1 (Facet polarity). Let P ⊂ Rd be a d-polytope with 0 ∈ int P , let v0 be a vertex,
R := ∥v0 ∥, and let N be a set of vertices of P not containing v0 such that
(H1) every vertex joined to v0 by an edge of P belongs to N (edge-neighbour hypothesis);
(H2) ⟨u, v0 ⟩ = α for all u ∈ N , with a constant α < R2 .
Let π(u) := u − Rα2 v0 ∈ v0⊥ and W := conv π(N ) ⊂ v0⊥ . Then, with λ := 1 − α/R2 ,
Fv0 =

1
v0 + λ W ⋆ .
R2

(10)

Here W ⋆ denotes the set {y ∈ v0⊥ : ⟨y, w⟩ ≤ 1 ∀w ∈ W }; it is bounded because Fv0 is, so W is
(d − 1)-dimensional with 0 in its relative interior. In particular Vold−1 (Fv0 ) = λd−1 Vold−1 (W ⋆ ), the
vertices of P ◦ on Fv0 are the points R12 v0 + λy with y a vertex of W ⋆ , and the cone conv(0, Fv0 )
1 d−1
has volume dR
λ
Vold−1 (W ⋆ ). If moreover a group G of orthogonal maps preserves P and acts
transitively on its Nv vertices, then
Vold (P ◦ ) =

Nv d−1
λ
Vold−1 (W ⋆ ),
dR

(11)

and the vertex set of P ◦ is the G-orbit of the vertices on Fv0 .
Proof. Tangent cone. The cone of P at a vertex is spanned by the edges at that vertex: P ⊂
v0 + cone{u − v0 : u an edge-neighbour of v0 } [20, Sec. 3.2]. (Indeed, cut P by a hyperplane
separating v0 from the other vertices; the vertices of the section lie on the edges at v0 , and every
ray from v0 through a point of P meets the section.) By (H1) every vertex v of P can therefore be
P
written as v = v0 + u∈N µu (u − v0 ) with µu ≥ 0.
Reduction to N . Let x satisfy ⟨v0 , x⟩ = 1 and ⟨u, x⟩ ≤ 1 for all u ∈ N . Then for every vertex v,
P
⟨v, x⟩ − 1 = ⟨v − v0 , x⟩ = u µu (⟨u, x⟩ − 1) ≤ 0. Hence Fv0 = {x : ⟨v0 , x⟩ = 1, ⟨u, x⟩ ≤ 1 ∀u ∈ N }.
Polarity. Write x = R12 v0 + y with y ⊥ v0 . For u ∈ N , by (H2), ⟨u, x⟩ = Rα2 + ⟨π(u), y⟩, so
⟨u, x⟩ ≤ 1 if and only if ⟨π(u), y⟩ ≤ λ. Since λ > 0, this says y ∈ λW ⋆ , which is (10). The facet
lies in the hyperplane at distance 1/R from 0, which gives the cone volume. Under the transitivity
hypothesis the facets Fgv0 = gFv0 are congruent, and P ◦ is the union of the Nv cones over them,
with disjoint interiors.
The polytope W is the vertex figure of P at v0 , translated to v0⊥ . To verify (H1) we use the
following criterion.
Lemma 3.2 (Excluding edges). Let P be a polytope with 0 ∈ int P and let v0 =
̸ v be vertices. If
′
′
v0 + v = 0, or v0 + v is a vertex of P , or v0 + v = u + u for vertices u, u with u ∈
/ {v0 , v}, then
[v0 , v] is not an edge of P .
Proof. In the first two cases the midpoint of [v0 , v] is 0 or 12 (0 + s) with s ∈ P , an interior point of
P . In the third case the midpoint equals 12 (u + u′ ); a face of P containing it contains u, and the
only vertices of P on an edge are its endpoints.

3.2

The chain and its hypotheses

Let Φ(E8 ) ⊂ R8 be the 240 roots: the 112 vectors with two entries ±1 and six zeros, and the 128
vectors (± 12 )8 with an even number of minus signs. Fix r0 = (1, 1, 06 ) and define successively (the
7


vertices v0 , w0 are arbitrary elements of the respective sets)
P421 := Φ(E8 ),

240 points, R2 = 2;

P321 := {r − 12 r0 : r ∈ Φ(E8 ), ⟨r, r0 ⟩ = 1} ⊂ r0⊥ ,

56 points, R2 = 23 ;

P221 := {w − 13 v0 : w ∈ P321 , ⟨w, v0 ⟩ = 21 } ⊂ {r0 , v0 }⊥ ,

27 points, R2 = 34 ;

P5 := {z − 14 w0 : z ∈ P221 , ⟨z, w0 ⟩ = 31 } ⊂ {r0 , v0 , w0 }⊥ ,

16 points, R2 = 45 .

We write 421 , 321 , 221 for the convex hulls of the first three sets; this agrees with Coxeter’s polytopes
of the same names [8, 9], but nothing below depends on that identification. All coordinates are
rational. Points of constant norm are in convex position, so each set is the vertex set of its convex
hull. The following facts are finite statements about these explicit point sets and are verified in
exact rational arithmetic (Certificates C07 and C13):
(F1) Each set has the stated cardinality and constant norm, has centroid 0, and spans a space of
the stated dimension (8, 7, 6, 5).
(F2) For P ∈ {421 , 321 , 221 } with base vertex v0 = r0 , v0 , w0 respectively, the largest inner product
α of v0 with another vertex is 1, 21 , 13 , attained on the set N of 56, 27, 16 vertices used to define
the next polytope, and every vertex outside N ∪ {v0 } satisfies one of the three conditions of
Lemma 3.2. Hence (H1) and (H2) hold, with λ = 1 − α/R2 = 12 , 23 , 34 , and W is the next set
in the chain. (This is verified for the one base vertex named; by (F3) every other vertex is
equivalent to it.)
(F3) For each of P421 , P321 , P221 there are reflections in roots of E8 orthogonal to the base vertices
chosen before (the computation selects 9, 8 and 6 of them respectively) which map the set to
itself and generate a group acting transitively on it (orbit computation). By Lemma 1.1 the
Santaló point of each of the three polytopes is 0.
(F4) There is a bijection from P5 to { 12 w : w ∈ E5 } preserving all inner products (found by exact
search). Hence conv P5 is congruent to 12 hγ5 , and by Lemma 2.1(i) its polar has the 26 vertices
±2ei and 23 ε (ε ∈ O5 ) and volume 25 · 16
45 .
Proof of Theorem 1.5, polar volumes. Apply (11) three times, using (cW )⋆ = c−1 W ⋆ :
√  
√
3 3 5 5 16
27
243 3
◦
Vol6 ((221 ) ) =
·
·
·2 ·
=
,
6 r2
4
45
40
√
√
2  2 6 243 3
64 2
56
·
·
·
=
,
Vol7 ((321 )◦ ) =
7
3 3
40√
15
240 1  1 7 64 2
Vol8 ((421 )◦ ) =
·√ ·
·
= 1.
8
15
2 2
(The
√ integer arithmetic of these three lines is Lean item L9.) The last value agrees with Vol(V (E8 )) =
det E8 = 1 from Lemma 1.2; this is a check of the chain, not a new result.

3.3

Exhaustive facet enumeration and primal volumes

Lemma 3.1 also yields all vertices of P ◦ , that is, all facets of P , recursively: the vertices of P ◦ on
Fv0 are the images of the vertices of W ⋆ , and the remaining ones are obtained by the group action.
Certificate C13 runs this recursion in exact arithmetic. At the bottom of each recursion the vertices
of W ⋆ for a set of at most 20 points in dimension 5 are found by exhaustive search over all 5-subsets
(solving for the hyperplane through the subset and testing it against all points). For P5 this search
returns 26 vertices; the same search applied to the reference set { 12 w : w ∈ E5 } returns exactly
the 26 points named in (F4). At each level the hypotheses (F1) to (F3) are re-verified. For every
facet normal u found, the vertices with ⟨u, v⟩ = 1 are listed and the facet is identified exactly: as a
regular simplex (all mutual inner products equal), as a regular cross-polytope (antipodal pairs with
common midpoint and mutually orthogonal axes), or by an inner-product-preserving bijection onto
a reference polytope. The result is the following.
8


Proposition 3.3 (Facets; Certificate C13). The facets of the following polytopes (edge length
are exactly:
polytope

d

vertices

facets (number, type)

distance2 from 0

221

6

27

321

7

56

421 = P (E8 )

8

240

P (E7 )

7

126

P (E6 )

6

72

72 regular 5-simplices
27 regular 5-cross-polytopes
576 regular 6-simplices
126 regular 6-cross-polytopes
17280 regular 7-simplices
2160 regular 7-cross-polytopes
576 regular 6-simplices
56 copies of 221
54 copies of 12 hγ5

1/2
1/3
9/14
1/2
9/8
1
8/7
2/3
3/4

√

2)

total cone volume
√
√3/10
2√3/5
6 √
2/35
28 2/35
9/7
48/7
√
8√2/35
4 √
2
39 3/10

Here “total cone volume” is the sum, over all facets of the given type, of the volumes of the cones
from 0 over them. For P (E7 ) (roots of E8 orthogonal to e1 − e2 ) and P (E6 ) (roots orthogonal to
e1 − e2 and e2 − e3 ) the recursion starts from the root polytope itself, with R2 = 2, α = 1, λ = 12 and
vertex figures with 32 and 20 vertices.
The facet counts agree with the classical counts for the Gosset polytopes 221 , 321 , 421 , 231 = P (E7 )
and 122 = P (E6 ); see [7, 8, 9]. The point of the proposition is that the list is derived, and shown to
be complete, without using those tables. For 421 the 19440 facet normals produced by the recursion
coincide, as a set, with the explicit list of Certificates C05 and C06 (16 + 1120 + 1024 normals of
norm 1 and 1024 + 8960 + 7168 + 128 normals of squared norm 8/9). Lean item L7 records these
two sums and the factorisations 696729600 = 2160 · 322560 = 17280 · 40320, which are consistent
with the orbit sizes of the Weyl group of E8 (of order 696729600) on the two kinds of facets; they
are not used in the proof.
√
A
regular
k-simplex
of
edge
2 has
Proof of √
Theorem 1.5, primal volumes, and of Theorem 1.6.
√
volume k + 1/k!, a regular k-cross-polytope of edge 2 has volume 2k /k!, and Vol5 ( 12 hγ5 ) =
13
2−5 · 416
15 = 15 by Theorem 1.4. The volume of a polytope containing 0 in its interior is the sum over
its facets G of d1 dist(0, G) Vold−1 (G). With Proposition 3.3:
√

√

√

2 3
6
3
27 √1
4
√1
Vol6 (221 ) = 72
6 · 2 · 120 + 6 · 3 · 15 = 10 + 5 =

√

3
2 ,
√
√
√
√3 · 7 + 126 · √1 · 4 = 6 2 + 28 2 = 34 2 ,
Vol7 (321 ) = 576
·
7
7
35
35
35
14 720
2 45
√
8
17280
3
2160
128
9
48
57
Vol8 (421 ) = 8 · 2√2 · 5040 + 8 · 1 · 5040 = 7 + 7 = 7 ,
q
√
√
√
√
√
√
2√ 2
8 2
7
3
148 2
56
2
·
·
+
·
·
=
+
4
,
Vol7 (P (E7 )) = 576
2
=
7
720
7
3
2
35
35
7
√
√
3 13
39 3
Vol6 (P (E6 )) = 54
6 · 2 · 15 = 10 .
√

√
√
√ √
Multiplying by the polar volumes 24340 3 , 6415 2 , 1, 2, 3 (the last three from Lemma 1.2) and
4352
using (F3) and central symmetry for the Santaló points gives MS (221 ) = 729
80 , MS (321 ) = 525 ,
57
296
117
MS (V (E8 )) = 7 , MS (V (E7 )) = 35 , MS (V (E6 )) = 10 . The three root-polytope volumes agree
with the normalised volumes 328320, 21312, 2808 read off from [2]. The integer arithmetic of the
five displayed lines and of the products is Lean items L8, L10, L11, L12.
11655
Efficiencies. We have ω62 = π 6 /36, ω72 = 256π 6 /11025, ω82 = π 8 /576. With r6 = 2106
5 , r7 = 32 ,
32832
6
6
7
6
8
8
r8 = 7 this gives Eff 6 (V (E6 )) = r6 /π , Eff 7 (V (E7 )) = r7 /π , Eff 8 (V (E8 )) = r8 /π . Then
Eff 7 < Eff 6 is equivalent to r76 π 6 < r67 , and Eff 6 < Eff 8 to r64 < r83 , in which π has cancelled. The
first inequality is verified in exact rational arithmetic using 3.14159265 < π < 3.14159266, and so
are the decimal values: each of the three numbers in (8) lies within 5 · 10−7 of the stated six-decimal
value, and Eff 6 (221 ), Eff 7 (321 ) lie within 5 · 10−5 of 0.8359 and 0.8680 (Certificate C11; these steps
are Python only and take the bracket for π as input). The second is an integer inequality (Lean
item L13).

9


Figure 2: (a) Efficiency Eff d . The families V (Ad ), V (Dd ), hγd and Qd are plotted for 3 ≤ d ≤ 10;
the exceptional cells V (E6 ), V (E7 ), V (E8 ) (stars) and the Gosset polytopes 221 , 321 (diamonds)
exist only in dimensions 6, 7, 8 and 6, 7 respectively and are plotted there; at d = 7 the markers
◦
for 321 (0.8680) and V (E7 ) (0.8705)
√ nearly coincide. (b) Polar volumes Vol(K ) of hγ5 (vertices in
5
{±1} ) and of 221 , 321 , 421 (edge 2). The arrows carry the number of facets of the next polar body
and the ratio of one such facet to the previous polar body, as in the proof of Theorem 1.5; in the
first step 32 = 34 · 2 includes the rescaling of hγ5 by 21 .
Remark 3.4 (A second check on E7 ). The vertex figure of P (E7 ) is congruent to 12 hγ6 (exact search
for an inner-product-preserving bijection,
√ Certificate C13). Lemma
√ 3.1 and Theorem 1.4 then give
√1 · ( 1 )6 · 26 · 1 =
Vol7 (P (E7 )◦ ) = 126
2,
in
agreement
with
det E7 .
·
7
2
9
2
Proof of Proposition 1.7. All quantities except MS (B2d ) = ωd2 are explicit rationals given by Theorems 1.3 to 1.6 and by MS (∆d ) = (d + 1)d+1 /(d!)2 , MS (Qd ) = 4d /d!; the comparisons are
Certificate C12 and Lean items L14 to L16. The comparison with the ball uses the lower bound
π > 3.14159265 (Certificate C12, Python only) and is in any case the Blaschke-Santaló inequality.

4

Verification layers and their scope

The mathematical content of this note is the set of proofs in Sections 2 and 3. Three computational
layers accompany them. Their roles are different, and we state precisely what each one does and
does not establish.
1. Layer 1: exact rational certificates (part of the proofs). The script scripts/verify_
zero_float.py uses only the Python standard library with integer and Fraction arithmetic; a
syntax-tree self-audit reports zero float literals, zero calls to floating or transcendental functions
and zero uses of the division operator. It writes 13 certificates C01 to C13. The finite facts
(F1) to (F4), Proposition 3.3, the finite tables in Theorems 1.3(c) and 1.4, and the π-bracket
inequalities rest on this layer. It is a computation, not a formal proof; its correctness rests on
the short source code. The inequalities involving π assume 3.14159265 < π < 3.14159266.
2. Layer 2: floating-point cross-checks (corroboration only). The test suite tests/test_
all.py (11 tests) recomputes volumes with Qhull via SciPy in dimensions up to 7, estimates
Vol(V (E8 )) and Vol(P (E8 )) by Monte Carlo integration (agreement to about 1%), runs a NelderMead search for the Santaló point of 221 , and evaluates the efficiencies with mpmath. These are
numerical experiments. They are consistent with the stated values but prove nothing, and no
statement in this note depends on them.
10


Figure 3: The volume products of Proposition 1.7 in dimensions 6, 7 and 8 (logarithmic scale).
Table 2: Scope of each layer. “Proof” is the mathematical argument. Layer 1 entries marked ∗ are
used in the proof; all Layer 2 entries are corroboration only; Layer 3 entries certify integer arithmetic
only (Appendix A).
Result

Proof

Layer 1 (exact
Q)

Layer 2
(numerical)

Layer 3
(Lean,
arithmetic)

Thm. 1.3 (An , Dn )

Sec. 2; volumes classical
[18, 2]
Lemma 2.1, Sec. 2

C01, C02∗
(3 ≤ n ≤ 11)
C03∗ (ρ(3..8));
gauge on a grid
C07∗ , C13∗ ; C05,
C06, C08, C09
C04, C10, C13∗ ;
C11∗ (π bracket)
C12∗

tests 2, 9

L1, L2, L3

tests 3, 9

L4, L5, L6

tests 5, 6, 7,
11
tests 4, 8, 9,
11
test 10

L7 to L11

Thm. 1.4
(demicube)
Thm. 1.5 (Gosset
chain)
Thm. 1.6 (E6 , E7 ,
E8 )
Prop. 1.7
(orderings)

Lemmas 3.1, 3.2; Prop. 3.3
Lemma 1.2, Prop. 3.3;
volumes also in [2]
rational comparisons

L12, L13
L14, L15, L16

3. Layer 3: Lean 4 (integer arithmetic only). The file lean/EqPuzzleLieVoronoi/Basic.lean
(Lean 4.36.0, core library only, no Mathlib) contains exactly 16 theorems, listed in full in
Appendix A. Each is a statement about natural numbers
a cleared-denominator form
√ or integers:
√
of one arithmetic step of the paper, with the factors 2 and 3 removed by hand. The Lean file
does not define or reason about polytopes, polarity, convexity, Voronoi cells, volumes or π. It
certifies that the integer arithmetic at the end of each computation is correct, and nothing more;
the link between each integer identity and the geometric statement it comes from is made only
in the text of this paper. Four theorems (L1, L2, L4, L5) are statements for all n; the others are
closed numerical statements proved by evaluation. The axioms used are at most propext and
Quot.sound.
Table 2 lists, for each result, where the proof is and which checks accompany it. The repository
accompanying this note contains the directories scripts, tests, certificates, lean and paper;
the commands to rerun every layer are in its README.md.
A question. The Leech lattice Λ24 has no roots, so Lemma 1.2 does not apply, and the polar of
its Voronoi cell is the convex hull of the suitably scaled relevant vectors [6]. We do not know the
volume product of V (Λ24 ), nor whether its efficiency exceeds that of V (E8 ).

11


A

The sixteen Lean statements

All statements are in the namespace EqPuzzleLieVoronoi; all names begin with arith_. Statements
L3 and L6 to L16 are conjunctions of closed numerical facts proved by decide. Variables range over
the natural numbers, with truncated subtraction, except in L5. The third column reproduces each
statement completely, up to trivial normalisation (factors 1 omitted, a · a written a2 , two equalities
with the same left side written as a chain).

L1
L2
L3
L4
L5
L6

Name

Statement

arith_dn_ratio_identity
arith_dn_ratio_gt_one
arith_an_dn_comparison_n3_
n4_n10_n11
arith_demicube_polar_volume_
identity
arith_sign_vector_dot_bound
arith_demicube_ratio_table_
n3_to_n8

∀n: 2n+1 (2n − n) 2n = 2(2n − n) 4n .
∀n ≥ 3: 2n+1 (2n − n) > 4n .
4 · 20 = 24 (23 − 3); 5 · 70 < 25 (24 − 4);
11 · 184756 < 211 (210 − 10); 12 · 705432 > 212 (211 − 11).
∀n ≥ 3: (n − 2) + 1 = n − 1 and
2n (n − 2) + 2n−1 · 2 = 2n (n − 1).
∀n, k with k ≥ 1: n − 2k ≤ n − 2 in Z.
2(6 − 4)3 = 2 · 6; 3(24 − 8) = 48;
4(120 − 16)45 = 52 · 3 · 120; 5(720 − 32)36 = 43 · 4 · 720;
52 · 36 < 43 · 45; 6(5040 − 64)36 < 43 · 5 · 5040;
7(40320 − 128)36 < 43 · 6 · 40320.
16 + 1120 + 1024 = 2160;
1024 + 8960 + 7168 + 128 = 17280; 2160 + 17280 = 19440;
696729600 = 2160 · 322560 = 17280 · 40320.
2160 · 128 · 7 = 48 · 40320; 17280 · 3 · 7 = 9 · 40320;
48 + 9 = 57; 57 · 40320 · 512 = 2565 · 7 · 48 ; 2565 > 5 · 512.
32 · 4 · 45 = 16 · 3 · 120; 27 · 35 · 16 · 40 = 243 · 6 · 2 · 25 · 45;
56 · 26 · 243 · 15 = 64 · 7 · 36 · 40; 240 · 64 = 8 · 27 · 15.
72 · 10 = 6 · 120; 27 · 4 · 5 = 2 · 6 · 15 · 3; 1 + 4 = 5;
243 · 3 · 80 = 729 · 2 · 40.
576 · 3 · 35 = 6 · 7 · 720 · 2; 126 · 4 · 35 = 28 · 7 · 45 · 2;
6 + 28 = 34; 34 · 64 · 2 = 4352; 35 · 15 = 525;
gcd(4352, 525) = 1.
416 · 15 = 13 · 15 · 32; 54 · 13 · 10 = 39 · 6 · 2 · 15; 39 · 3 = 117;
576 · 2 · 35 = 8 · 7 · 720; 56 = 4 · 7 · 2; 8 + 4 · 35 = 148;
148 · 2 = 296; gcd(296, 35) = 1.
117 · 36 · 5 = 2106 · 10; 57 · 576 = 32832;
21064 · 73 < 328323 · 54 .
77 · 45 < 256 · 7202 ; 256 · 36 < 43 · 256;
43 · 256 · 60 < 539 · 36 · 45; 539 · 80 < 729 · 60;
729 · 45 < 464 · 80; 464 · 10 < 117 · 45.
88 · 315 < 1024 · 50402 ; 5 · 5040 < 6(5040 − 64);
6(5040 − 64)47 < 5 · 8 · 3432 · 5040; 8 · 3432 < 256 · 121;
256 · 121 · 525 < 4352 · 5040; 4352 · 35 < 296 · 525.
99 · 315 < 512 · 403202 ; 6 · 40320 < 7(40320 − 128);
7(40320 − 128)48 < 6 · 9 · 12870 · 40320;
9 · 12870 < 512 · 248; 512 · 248 · 7 < 57 · 40320.

L7

arith_e8_facet_normal_counts

L8

arith_e8_volume_sum

L9

arith_gosset_polar_recursion

L10

arith_gosset_221_volume

L11

arith_gosset_321_volume

L12

arith_e6_e7_volume

L13
L14

arith_eff_e6_lt_e8_integer_
form
arith_ordering_dim6

L15

arith_ordering_dim7

L16

arith_ordering_dim8

References
[1] F. Ardila, M. Beck, S. Hoşten, J. Pfeifle and K. Seashore, Root polytopes and growth series of
root lattices, SIAM Journal on Discrete Mathematics 25 (2011), 360-378.
[2] R. Bacher, P. de la Harpe and B. Venkov, Séries de croissance et polynômes d’Ehrhart associés
aux réseaux de racines, Annales de l’Institut Fourier 49 (1999), 727-762.
[3] P. Cellini and M. Marietti, Root polytopes and Abelian ideals, Journal of Algebraic Combinatorics
39 (2014), 607-645.
12


[4] J. H. Conway and N. J. A. Sloane, Voronoi regions of lattices, second moments of polytopes,
and quantization, IEEE Transactions on Information Theory 28 (1982), 211-226.
[5] J. H. Conway and N. J. A. Sloane, The cell structures of certain lattices, in: P. Hilton,
F. Hirzebruch and R. Remmert (eds.), Miscellanea Mathematica, Springer, Berlin, 1991, pp. 71107.
[6] J. H. Conway and N. J. A. Sloane, Sphere Packings, Lattices and Groups, 3rd ed., Grundlehren
der mathematischen Wissenschaften 290, Springer, New York, 1999.
[7] H. S. M. Coxeter, The polytopes with regular-prismatic vertex figures, Philosophical Transactions
of the Royal Society of London, Series A 229 (1930), 329-425.
[8] H. S. M. Coxeter, Regular Polytopes, 3rd ed., Dover, New York, 1973.
[9] H. S. M. Coxeter, Regular and semi-regular polytopes. III, Mathematische Zeitschrift 200 (1988),
3-45.
[10] M. Fradelizi, M. Meyer and A. Zvavitch, Volume product, in: A. Koldobsky and A. Volberg
(eds.), Harmonic Analysis and Convexity, Advances in Analysis and Geometry 9, De Gruyter,
Berlin, 2023; arXiv:2301.06131.
[11] T. Gosset, On the regular and semi-regular figures in space of n dimensions, Messenger of
Mathematics 29 (1900), 43-48.
[12] H. Iriyeh and M. Shibata, Symmetric Mahler’s conjecture for the volume product in the 3dimensional case, Duke Mathematical Journal 169 (2020), 1077-1134.
[13] R. G. Jeroslow, On defining sets of vertices of the hypercube by linear inequalities, Discrete
Mathematics 11 (1975), 119-124.
[14] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis pro pěstování matematiky a
fysiky 68 (1939), 93-102.
[15] M. Meyer and A. Pajor, On the Blaschke-Santaló inequality, Archiv der Mathematik 55 (1990),
82-93.
[16] R. V. Moody and J. Patera, Voronoi and Delaunay cells of root lattices: classification of their
faces and facets by Coxeter-Dynkin diagrams, Journal of Physics A: Mathematical and General
25 (1992), 5089-5134.
[17] Polytope Wiki, entries for the polytopes 221 , 321 and 421 , https://polytope.miraheze.org,
consulted December 2026 (unrefereed, no derivations given).
[18] C. A. Rogers and G. C. Shephard, The difference body of a convex body, Archiv der Mathematik
8 (1957), 220-233.
[19] L. A. Santaló, An affine invariant for convex bodies of n-dimensional space, Portugaliae
Mathematica 8 (1949), 155-161.
[20] G. M. Ziegler, Lectures on Polytopes, Graduate Texts in Mathematics 152, Springer, New York,
1995.

13

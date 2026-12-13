# A New Upper Bound and First Complete Lean 4 Formalization for the K_7 Ramsey Multiplicity Constant c_7 via a Unified (W, F, beta_{K_3}) Boundary Refinement of VO^-(10,2)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7GJ0VS11DY8C7RZZ/](https://airr.science/papers/ARR-2026-7GJ0VS11DY8C7RZZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7GJ0VS11DY8C7RZZ/ARR-2026-7GJ0VS11DY8C7RZZ-v1.pdf](https://airr.science/papers/ARR-2026-7GJ0VS11DY8C7RZZ/ARR-2026-7GJ0VS11DY8C7RZZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7GJ0VS11DY8C7RZZ` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Mathematics
- **Keywords:** Ramsey multiplicity, monochromatic K_7, elliptic orthogonal graphon, VO^-(10,2), bilinear boundary refinement, orbit-stabilizer reduction, Kronecker packing, Lean 4, Mathlib
- **AIRR-RATING-1.4 Screening:** 3.33/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24748327](https://doi.org/10.5281/zenodo.24748327) · **ARK:** [ark:/77985/a1arr20267gj0vs11dy8c7rzz.v1](https://n2t.net/ark:/77985/a1arr20267gj0vs11dy8c7rzz.v1)

## How to Cite

> Lluis Eriksson (2026). A New Upper Bound and First Complete Lean 4 Formalization for the K_7 Ramsey Multiplicity Constant c_7 via a Unified (W, F, beta_{K_3}) Boundary Refinement of VO^-(10,2). AIRR.SCIENCE, ARR-2026-7GJ0VS11DY8C7RZZ (v1). https://airr.science/papers/ARR-2026-7GJ0VS11DY8C7RZZ/ https://doi.org/10.5281/zenodo.24748327

```bibtex
@article{arr_2026_7gj0vs11dy8c7rzz,
  author  = {Lluis Eriksson},
  title   = {{A New Upper Bound and First Complete Lean 4 Formalization for the K_7 Ramsey Multiplicity Constant c_7 via a Unified (W, F, beta_{K_3}) Boundary Refinement of VO^-(10,2)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7GJ0VS11DY8C7RZZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-7GJ0VS11DY8C7RZZ/},
  doi     = {10.5281/zenodo.24748327},
}
```

## Abstract

The Ramsey multiplicity constant of the complete graph K_t is c_t:= lim_{N->infty} min_{|V(G)|=N} (k_t(G) + k_t(G^c)) / C(N, t), where k_t(G) counts t-cliques in a simple graph G. For t = 7, Erdos's random baseline is 2^{1 - C(7,2)} = 2^{-20}, and successive upper bounds were obtained by Jagger-Stovicek-Thomason (0.835 * 2^{-20}, 1996), the referee of Franek (0.715527013006... * 2^{-20}, 2002), Deza-Franek-Liu (0.686897717202... * 2^{-20}, 2012), and Demirbas (0.686659739973... * 2^{-20} via Z_3 x Z_2^{10}, and 0.682544652839519... * 2^{-20} via a 1024-block step graphon on VO^-(10,2)+F+W, November 29, 2026, without a machine-checked formal proof). We improve the all-time upper bound on c_7 (Problem C89d) and provide the first end-to-end Lean 4 formalization of any nontrivial upper bound on c_7 by introducing a 2048-block unified boundary graphon W_{2048}^{bd}(q, r) on F_2 x F_2^{10} with edge weights in {0, q, r, 1}. On the 32-element bipartite support F subset Q_{10}^{-1}(1), an asymmetric rank-3 bilinear form beta_{K_3} selects one of the two layer parities to carry weight q while setting the other to 0; simultaneously, on the 7-element totally singular 3-space W subset Q_{10}^{-1}(0) \ {0} (satisfying F + W = F and W subseteq ker beta_{K_3}), cross-layer edges take weight r while same-layer edges remain weight 1. Using full vertex-transitivity, edge-orbit transitivity, 21-pair double-counting, and 64-to-1 layer projection onto VO^-(10,2), we determine the exact 62-term bivariate density polynomial (39 Red + 23 Blue terms) Phi_7(W_{2048}^{bd}(q, r)) for all (q, r) in [0, 1]^2. Evaluating at the compact rational pair (q, r) = (55/146, 377/436) yields c_7 <= 51905583129709409365632866412693292202731711833207129650509444029601 / 79742878139736161155235130840362206339188136082742403971846541325394509824 = 0.682530528186404... * 2^{-20} < 0.682530529 * 2^{-20}, strictly improving Demirbas's bound by +1.4124653 x 10^{-5} * 2^{-20} (with a dyadic certificate (193/512, 443/512) also giving c_7 <= 0.682530557 * 2^{-20}). The entire theorem—including the measure-free finite product-Bernoulli first-moment extraction, all 2048-vertex automorphisms, and all 63 pure-kernel Level-4 orbit-reduced rfl certificate modules—is formally verified in Lean 4 (v4.31.0) + Mathlib with zero sorry, zero admit, zero native_decide, zero warnings, and only [propext, Classical.choice, Quot.sound] at https://github.com/lluiseriksson/ramsey-multiplicity-k7 (tag v1.0.0).

## Full Text

--- Page 1 ---
A New Upper Bound and First Complete Lean 4
Formalization for theK 7 Ramsey Multiplicity
Constantc 7 via a Unified(W, F, βK3)Boundary
Refinement ofVO −(10,2)
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 1, 2026
Abstract
TheRamsey multiplicity constantof the complete graphK t is
ct := lim
N→∞
min
|V(G)|=N
kt(G) +k t(G)N
t
 ,
where kt(G) counts t-cliques in a simple graph G. For t = 7, Erd˝ os’s random baseline is
21−(
7
2) = 2−20, and successive upper bounds were obtained by Jagger– ˇSˇtov´ ıˇ cek–Thomason
(0.835 · 2−20, 1996), the referee of Franek (0 .715527013006 . . .·2−20, 2002), Deza–Franek–
Liu (0.686897717202 . . .·2−20, 2012), and Demirbas (0 .686659739973 . . .·2−20 via Z3 ×Z 10
2 ,
and 0 .682544652839519 . . .·2−20 via a 1024-block step graphon on VO−(10, 2) + F + W,
November 29, 2026, without a machine-checked formal proof).
We improve the all-time upper bound on c7 (Problem C89d) and provide thefirst end-to-
end Lean 4 formalizationof any nontrivial upper bound on c7 by introducing a 2048-block
unified boundary graphon Wbd
2048(q, r) on F2 ×F 10
2 with edge weights in {0, q, r,1}. On the
32-element bipartite support F⊂Q −1
10 (1), an asymmetric rank-3 bilinear form βK3 selects
one of the two layer parities to carry weight q while setting the other to 0; simultaneously,
on the 7-element totally singular 3-space W⊂Q −1
10 (0) \ {0} (satisfying F⊕W = F and
W⊆kerβ K3 ), cross-layer edges take weight r while same-layer edges remain weight 1. Using
full vertex-transitivity, edge-orbit transitivity, 21-pair double-counting, and 64-to-1 layer
projection onto VO−(10, 2), we determine the exact 62-term bivariate density polynomial
(39 Red + 23 Blue terms) Φ 7(Wbd
2048(q, r)) for all ( q, r) ∈ [0, 1]2. Evaluating at the compact
rational pair (q, r) = (55/146,377/436) yields
c7 ≤ 51905583129709409365632866412693292202731711833207129650509444029601
79742878139736161155235130840362206339188136082742403971846541325394509824
= 0.682530528186404. . .·2−20 <0.682530529·2 −20,
strictly improving Demirbas’s bound by +1 .4124653 × 10−5 · 2−20 (with a dyadic certificate
(193/512, 443/512) also giving c7 ≤ 0.682530557 · 2−20). The entire theorem—including the
measure-free finite product-Bernoulli first-moment extraction, all 2048-vertex automorphisms,
and all 63 pure-kernel Level-4 orbit-reduced rfl certificate modules—is formally verified
inLean 4 (v4.31.0) + Mathlibwith zero sorry, zero admit, zero native decide, zero
warnings, and only [propext, Classical.choice, Quot.sound] at https://github.com
/lluiseriksson/ramsey-multiplicity-k7(tagv1.0.0).
1 Introduction and Main Results
Goodman [10] established c3 = 1/4 = 2−2, and Erd˝ os [3] conjectured that uniformly random 2-edge-
colorings minimize the asymptotic monochromatic Kt-density for every t≥ 3, namely ct = 21−(t
2).
1
AIRR.SCIENCE  ·  ARR-2026-7GJ0VS11DY8C7RZZ v1  [Combinatorics]  1 Dec 2026

--- Page 2 ---
Table 1: Historical progression of upper bounds on the K7 Ramsey multiplicity constant c7
(ProblemC89dofteorth/optimizationproblems[14]).
Upper bound (×2 −20) Reference Construction / verification
1.000000000000 Erd˝ os (1962) [3] Uniform random 2-coloring
0.835 Jagger– ˇSˇtov´ ıˇ cek–Thomason (1996) [12] Generalt≥7 Cayley construction
0.715527013006. . .Referee of Franek (2002) [9]Z 10
2 Cayley graph (786730270789·2 −60)
0.686897717202. . .Deza–Franek–Liu (2012) [2]Z 11
2 Cayley graph (48336129738037·2 −66)
0.686659739973. . .Demirbas (2026) [1]Z 3 ×Z 10
2 Cayley graph (C/Python)
0.682544652839. . .Demirbas (29 Nov 2026) [1] 1024-block VO −(10,2) +F+W(C/Python)
0.682530556541. . .This work (dyadic)2048-blockW bd
2048(193/512,443/512)(Lean 4)
0.682530528186. . .This work (headline)2048-blockW bd
2048(55/146,377/436)(Lean 4)
Thomason [15, 16] disproved Erd˝ os’s conjecture for allt≥ 4, initiating a long line of algebraic and
computational upper bounds on c4, c5, c6, c7 and off-diagonal multiplicities [8, 12, 9, 2, 7, 13, 4, 5, 6].
For t = 7, the random benchmark is 2 1−(7
2) = 2−20 ≈ 9.53674 × 10−7, and upper bounds are
conventionally expressed as multiples of 2 −20.
Table 1 summarizes the progression of upper bounds on c7 tracked as Problem C89d in
Tao et al.’s Optimization Problems catalog [ 14]. On November 29, 2026, Demirbas [ 1] adapted
Jacob’s [11] K6 elliptic-orthogonal step graphon VO−(10, 2) +F by swapping colors, re-optimizing
the edge weight on the 32-element bipartite set F, and softening the 7-element totally singular
3-space W, achieving c7 ≤ 0.682544652839519 . . .·2−20 via two unformalized C/Python counters.
In our companion work on c6 [6], we showed that doubling VO−(10, 2) + F to 2048 blocks via
a rank-3 Jordan-block bilinear twist βK3 pushes the F-edges onto the boundary {0, q}and strictly
reduces monochromatic K6 density. Extending this idea to K7 while simultaneously handling the
7-element subspaceWraises two new structural requirements:
1. The bilinear twist βK3 must be compatible with W-cosets so that F-edges and W-edges do not
break the large automorphism group of the 2048-block graphon. Fortunately, W lies inside the
radical ker(A, B, C) ofβK3 and satisfiesF⊕W=F.
2. Rather than softening W uniformly across both layers as in the 1024-block graphon, keeping
same-layer W-edges at Red weight 1 and placing the fractional weight r∈ [0, 1] solely on
cross-layer W-edges (an anti-diagonal 2 × 2 block
1r
r1

) collapses the total number of
distinct (a, b)-monomials in Φ7 from 182 to just 62, preserves full vertex-transitivity and F-edge
transitivity, and strictly beats the uniform 1024-block optimum.
Our main result is stated below and formally verified end-to-end in Lean 4 + Mathlib.
Theorem 1(Unified 2048-Block Polynomial and World Record for c7).Let Wbd
2048(q, r)be
the symmetric2048-block step graphon defined in Section 2, and letΦ 7,2048(q, r) :=

Pred(q, r) +
Pblue(1−q, 1−r)

/20486 where Pred and Pblue are the exact39-term and23-term integer polynomials
listed in Table 2.
(i) For every(q, r)∈[0,1] 2,
c7 ≤Φ 7

Wbd
2048(q, r)

= Φ 7,2048(q, r).
(ii) At(q, r) = (55/146,377/436),
c7 ≤Φ 7,2048
 55
146, 377
436

= 51905583129709409365632866412693292202731711833207129650509444029601
79742878139736161155235130840362206339188136082742403971846541325394509824
= 0.682530528186404. . .·2−20 < 682530529
109 ·2 −20.
2

--- Page 3 ---
(iii) At the dyadic pair(q, r) = (193/512,443/512),
c7 ≤Φ 7,2048
193
512, 443
512

= 0.682530556541923. . .·2−20 < 682530557
109 ·2 −20.
At the numerical near-continuous optimum (q, r) = (1132/3005, 1393/1611), the polynomial
attains Φ7,2048(q, r) = 0.682530528181166 . . .·2−20. The compact rational pair (55 /146, 377/436)
lies within 5.24 × 10−12 · 2−20 of this numerical benchmark while beating Demirbas’s exact bound
by +1.4124653×10 −5 ·2 −20.
2 The Unified(W, F, β K3)Boundary Graphon
Identify F10
2 with {0, 1, . . . ,1023} via binary expansion z = P9
i=0 zi2i (zi ∈F 2). Define the elliptic
quadratic formQ 10 :F 10
2 →F 2 and its associated symplectic bilinear formB 10 by
Q10(z) :=z 0z1 ⊕z 2z3 ⊕z 4z5 ⊕z 6z7 ⊕(z 8 ∨z 9), B 10(x, y) :=Q10(x⊕y)⊕Q 10(x)⊕Q 10(y).
Explicitly, B10(x, y) = L4
i=0(x2iy2i+1 ⊕x 2i+1y2i) is nondegenerate, |Q−1
10 (0)| = 496 (including 0),
and |Q−1
10 (1)| = 528. For z∈F 10
2 , let n1(z) = |{i∈ {0, 1, 2, 3} : z2i ̸= z2i+1}| and n2(z) = |{i∈
{0, 1, 2, 3} : z2i = z2i+1 = 1}|. Following [11, 1], define the 32-element anisotropic subset F and
the 7-element totally singular 3-spaceW:
F:={z∈F 10
2 :z 8 = 1, n1(z) = 0, n2(z)≡0 (mod 2)} ∪ {z∈F 10
2 :z 8 = 0, z9 = 1, n1(z) = 4},
W:={z∈F 10
2 \ {0}:z8 =z 9 = 0, n1(z) = 0, n2(z)≡0 (mod 2)},
and W0 := W∪{0} = spanF2{15, 51, 195}. Let part10(z) := z0⊕z1⊕z8 be the bipartition functional,
and define three linear functionals and the rank-3 Jordan-block bilinear form βK3 : F10
2 ×F10
2 →F 2:
A(z) :=z 1 ⊕z 3 ⊕z 5 ⊕z 7, B(z) :=z 8, C(z) :=z 9,
βK3(x, y) :=A(x)A(y)⊕A(x)B(y)⊕B(x)B(y)⊕B(x)C(y)⊕C(x)C(y).
Crucially, F⊂Q −1
10 (1) ∩part −1
10 (1), W0 ⊂Q −1
10 (0) ∩part −1
10 (0), F⊕W 0 = F, and W0 ⊆ker (A) ∩
ker(B)∩ker(C), soβ K3(x⊕w 1, y⊕w2) =β K3(x, y) for allw1, w2 ∈W 0.
Definition 2.1(Unified 2048-Block Boundary Graphon Wbd
2048(q, r)).Index the 2048 equal-weight
blocks by u = (a, x) ∈F 2 ×F 10
2 (encoded as 1024 a + x∈ {0, . . . ,2047}). For x, y∈F 10
2 with
x⊕y∈F, define the symmetric oriented form
orientβ(x, y) :=
(
βK3(x, y) if part 10(x) = 0,
βK3(y, x) if part 10(x) = 1.
Because part10(z) = 1 for all z∈F , we have part10(x) ̸= part10(y) whenever x⊕y∈F , making
orientβ(x, y) = orientβ(y, x) symmetric on F-pairs. For parameters ( q, r) ∈ [0, 1]2, define the Red
edge typeT R(u, v)∈ {0,1,2,3}foru= (a, x) andv= (b, y) (withz=x⊕y) by
TR

(a, x),(b, y)

:=



2 ifz∈Fand (a⊕b) = orient β(x, y),
0 ifz∈Fand (a⊕b)̸= orient β(x, y),
3 ifz∈Wanda̸=b,
1 ifz∈Wanda=b,
1 ifz /∈F∪WandQ 10(z) = 0,
0 ifz /∈F∪WandQ 10(z) = 1.
The Red step graphon Wbd
2048(q, r) assigns weights 0, 1, q, rto types 0, 1, 2, 3 respectively; its Blue
complement 1 −W bd
2048(q, r) assigns weights 1, 0, 1 −q, 1 −r to TR = 0, 1, 2, 3 (equivalently weights
0,1,1−q,1−rto Blue typesT B ∈ {0,1,2,3}obtained by swapping 0↔1 inT R).
Every vertex u∈F 2 ×F 10
2 has exactly 985 = 2(496 − 7) + 7 edges of type 1 (including its
diagonal self-loop of weight 1), 32 edges of type 2 (weight q), and 7 edges of type 3 (weight r) in
Red.
3

--- Page 4 ---
3 Automorphism Group, Orbit-Stabilizer Reduction, and Exact
62-Term Polynomial
Let Aut(Wbd
2048) denote the group of bijections g : F2 ×F10
2 →F 2 ×F10
2 preserving TR(g(u), g(v)) =
TR(u, v) (and hence alsoTB).
Proposition 3.1(Vertex- and Edge-Orbit Transitivity).(a) Vertex-transitivity:The group
Aut(Wbd
2048)acts transitively on all2048blocks. Explicitly, it contains the global layer
flip flipBit(a, x) = ( a⊕ 1, x), the L-translations φt(a, x) = ( a⊕h t(x), x⊕t)for every
t∈part −1
10 (0)where ht(x) = βK3(x, t)if part10(x) = 0and βK3(t, x)⊕βK3(t, t)otherwise, and
the bipartition swap permLR(a, x) = (a⊕h LR(x), r853(x)⊕256), where rv(x) := x⊕B 10(x, v)v
is the orthogonal reflection along v = 853 ∈Q −1
10 (1)and hLR(x) := βK3(256, r853(x))if
part10(x) = 0andβ K3(r853(x),256)⊕β K3(256,256)otherwise.
(b) Point stabilizer Stab+(0):Lifting14linear generators of StabO−(10,2)(F, W)via explicit
W0-coset-invariant phase masks mH : F10
2 →F 2 (verified on64 ×4 = 256pairs of L-cosets and
F-cosets in F10
2 /W0 in Lean 4) produces14automorphisms in Aut(Wbd
2048)fixing0 = (0 , 0).
Together with permLR, perm−1
LR, and the W-edge inversions swapWw(a, x) = (a⊕ 1, x⊕w)
forw∈ {15,255}, these generate the full stabilizers needed forF-edges and Blue-Wedges.
(c)Edge-orbit decomposition from0:
 All32type-2( F) neighbors of0form asingleorbit under Stab+(0), represented by v = 256.
 Under Stab+(0), the7type-3( W) neighbors {1024 + w : w∈W} split intotwoorbits:
{1039,1075,1084,1219,1228,1264}of size6(representative1039) and{1279}of size1.
 In the F-dropped Red graphTnoF
R (where type-2edges are deleted), the2-reflection orthogonal
map L(x) = r7(r247(x))preserves Q10 and W and swaps15 ↔ 255; hence all7type-3
neighbors of0form asingleorbit under Aut(TnoF
R ), and furthermore independent coset
flipsflipCoset c on any unusedW 0-cosetc∈F 10
2 /W0 preserveT noF
R .
Let HR(a, b) and HB(a, b) denote the number of valid ordered 7-tuples f : {0, . . . ,6} →
{0, . . . ,2047} with f(0) = 0 having exactly a edges of type 2 and b edges of type 3 in TR and TB,
respectively. By vertex-transitivity,
Φ7

Wbd
2048(q, r)

= 1
20486
21X
a=0
21X
b=0

HR(a, b)qarb +H B(a, b) (1−q)a(1−r) b

.
For any fixed edge (0, v1), let ET (0, v1; a, b) count valid 7-tuples f with f(0) = 0, f(1) = v1, and
edge counts (a, b). Double-counting the 21 =
7
2

unordered pairs of indices in f and applying
Proposition 3.1(c) splits the entireK 7 enumeration into three exact, disjoint pieces:
1. Piece 1: Pure VO−(10, 2)base ( a = b = 0).In TnoF
R (all tuples with a = 0), validity
depends solely on Q10(x⊕y ) = 0, independent of the 6 layer bits of f(1), . . . , f(6). Likewise,
in TB with b = 0, validity (TB ∈ {1, 2}) holds iff Q10(x⊕y ) = 1, independent of the 6 layer
bits. Thus
21X
b=0
HR(0, b) = 64·S7(R0)/1024 = 64·349145399296,
21X
a=0
HB(a,0) = 64·S 7(B0)/1024 = 64·416922992640.
2. Piece 2: W-softened tuples (a = 0, b≥1).Let TnoF
R and TnoF
B denote the type matrices
obtained by setting only type-2 edges ( TR = 2 or TB = 2) to 0 while leaving all type-1 and
type-3 edges unchanged (in particular, TnoF
B retains Blue type-1 edges on F-pairs of Red
type 0). Because a = 0 tuples contain no type-2 edges, double-counting type-3 edges—applying
4

--- Page 5 ---
Table 2: Complete exact integer coefficients of Pred(q, r) = PHR(a, b)qarb (39 nonzero terms)
and Pblue(u, v) = PHB(a, b)uavb (23 nonzero terms, with u = 1 −q , v = 1 −r ) such that
Φ7(Wbd
2048(q, r)) = (Pred(q, r) +Pblue(1−q,1−r))/2048 6.
Red polynomialH R(a, b)(39terms) Blue polynomialH B(a, b)(23terms)
(a, b)H R(a, b) (a, b)H R(a, b) (a, b)H B(a, b)
(0,0) 20094619157551 (2,0) 3467449466880 (0,0) 13915599667200
(0,1) 1550274745782 (2,1) 368781557760 (0,1) 1534663065600
(0,2) 554545146120 (2,2) 60114862080 (0,2) 479040307200
(0,3) 106461008360 (2,3) 2697461760 (0,3) 34609397760
(0,4) 30752686650 (2,4) 1156055040 (1,0) 9239191879680
(0,5) 5630209074 (3,0) 536863703040 (1,1) 1685528248320
(0,6) 2327020633 (3,1) 35645030400 (1,2) 382365204480
(0,7) 433976340 (3,2) 2215772160 (1,3) 7586611200
(0,8) 186144630 (4,0) 182818406400 (2,0) 2857768058880
(0,9) 66390100 (4,1) 17003642880 (2,1) 1161835315200
(0,10) 4274319 (4,2) 1661829120 (2,2) 327597096960
(0,11) 2840040 (5,0) 16019619840 (2,3) 13439139840
(0,12) 1955345 (6,0) 19852951552 (3,0) 656639262720
(1,0) 10046613427200 (6,1) 1348730880 (3,1) 464734126080
(1,1) 792569057280 (7,0) 1651507200 (3,2) 171674173440
(1,2) 239881420800 (8,0) 825753600 (3,3) 17196318720
(1,3) 32113643520 (9,0) 550502400 (4,0) 13872660480
(1,4) 6995788800 (10,0) 22020096 (4,1) 105779036160
(1,5) 541900800 (12,0) 36700160 (4,2) 107513118720
(1,6) 552437760 (4,3) 5852528640
(5,2) 31791513600
(5,3) 10621255680
(6,3) 5310627840
Aut(TnoF
R ) strictly to Reda= 0 tuples and Stab +(0) to Bluea= 0 tuples—gives
b·H R(0, b) = 21·7·E TnoF
R
(0,1039; 0, b),
b·H B(0, b) = 21·

6·E TnoF
B
(0,1039; 0, b) +ETnoF
B
(0,1279; 0, b)

.
3.Piece 3:F-boundary tuples (a≥1, b≥0).Double-counting type-2 edges gives
a·H R(a, b) = 21·32·E TR(0,256;a, b), a·H B(a, b) = 21·32·E TB (0,256;a, b).
Evaluating all five edge-orbit families ( ERedW(0, 1039), EBlueW(0, 1039), EBlueW(0, 1279),
ERedF(0, 256), EBlueF(0, 256)) together with the two VO−(10, 2) clique sums S7(R0)/1024 and
S7(B0)/1024 produces the complete 62-term exact integer table in Table 2.
As an immediate sanity check, at the pure VO−(10, 2) corner (q, r) = (0, 1), P12
b=0 HR(0, b) =
64 · 349145399296 and P4
a=0 HB(a, 0) = 64 · 416922992640, reproducing Φ 7(VO−(10, 2)) =
(349145399296 + 416922992640)/10246 = 0.696735143. . .·2−20.
4 Pure-Kernel Lean 4 Formalization Architecture
Formalizing a 2048-block K7 step-graphon polynomial directly inside Lean 4’s trusted kernel—
without native decide, without external SAT/SMT oracles, and without trusting the byte-
code compiler—requires overcoming a severe computational bottleneck: even after 3-level orbit-
stabilizer reduction, the five edge-orbit families still contain 712 ,314 leaf-level neighborhood
vertices. We achieve full pure-kernel rfl verification through five algorithmic innovations in
RamseyK7/KernelCore.lean:
1. Zero-Mathlib kernel core:All 63 certificate modules import only RamseyK7.KernelCore
(zero Mathlib imports, ≈ 0.3 s import time), cleanly separating pure kernel reduction from the
5

--- Page 6 ---
Mathlib soundness proofs in BitMask1024, BitMask2048, VO10Geom2048, Aut2048, LeafEval,
Bridge, andMain.
2. Strict call-by-value kernel binders (bindNat):Lean 4’s kernel uses call-by-name reduction
for let-expressions; replacing let with pattern-matching bindNat prevents 16× redundant
re-evaluation inside 1024-bit SWAR popcount pop1024 and 5× re-evaluation inside adjacency
mask builders, yielding a 15.5×kernel speedup onpop2048.
3. Branchless packed-GMP tables and flattened raw- Nat words:Prepacking the 1024-bit
adjacency and phase tables into seven GMP integers (blueLoPacked, blueHiPacked, c5Packed,
w0Packed, fcPacked, pabcPacked, and orientBetaPacked) and flattening all Schreier stabi-
lizer generators into raw-Nat words (applyWordN) yields an 8× speedup on mask queries and a
180×speedup on group-action evaluations (≈0.055 ms per application).
4. 56-bit Kronecker shift packing:Because every edge-conditioned 5-tuple count satisfies
ET (0, v1; a, b) ≤ 20485 = 255 < 256, packing the 22 × 22 bivariate monomial table into one
GMP integer via monomNat(a, b) = 1 ≪ (56(22a + b)) replaces bignum multiplication with
O(1) shifts while guaranteeing overflow-free extraction vialane of sum 56 484.
5. Level-4orbit-tree reduction:For each 5-vertex leaf ( v0, v1, r1, r2, r3) with nontrivial stabi-
lizer, evalLeafL4Mode checks a certified Schreier spanning tree partitioning the 2048-bit leaf
neighborhood into Level-4 orbits and runs the fused SWAR bucket loop (evalLeafVertexMode)
once per representative. Across all five families, Level-4 reduction compresses 712 ,314 vertices
to 149,840 effective evaluations (4.75× speedup; 6.73× on RedW), split into 57 balanced chunks
plus 6 headers (11.5 MB total).
In RamseyK7/Defs.lean, the asymptotic upper-bound predicate IsRamseyMultUpperBound t
c is defined directly on finite simple graphs as ∀ε >0,∃N 0 ∈N,∀N≥N 0,∃Gon FinN, (kt(G)+
kt(Gc))/
N
t

≤c + ε (coupled with limit le of isRamseyMultUpperBound showing ct ≤c ). The
top-level Lean 4 theorems in RamseyK7/Main.lean (building cleanly with lake build RamseyK7
and audited byCheckAxioms.lean) have exact signatures:
theorem ramsey_k7_unified_poly (q r :R)
(hq0 : 0≤q) (hq1 : q≤1) (hr0 : 0≤r) (hr1 : r≤1) :
IsRamseyMultUpperBound 7 (Phi7_2048 q r)
theorem ramsey_k7_world_record_exact :
Phi7_2048 ((55 :R) / 146) ((377 :R) / 436) =
(51905583129709409365632866412693292202731711833207129650509444029601 :R) /
(79742878139736161155235130840362206339188136082742403971846541325394509824 :R)
theorem ramsey_k7_world_record :
IsRamseyMultUpperBound 7 ((682530529 :R) / 10 ^ 9 * (2 :R) ^ (-(20 :Z)))
theorem ramsey_k7_dyadic_record :
IsRamseyMultUpperBound 7 ((682530557 :R) / 10 ^ 9 * (2 :R) ^ (-(20 :Z)))
All four theorems depend strictly on the standard Lean 4 axioms [propext, Classical.choice,
Quot.sound] with zero sorry, zero admit, zero native decide, and zero warnings. An indepen-
dent zero-dependency exact-rational Python 3 verifier ( verify c7 record.py, runtime ≈ 19 s) is
also included in the repository.
Methodological Note and Acknowledgments
This research, including the discovery of the unified ( W, F, βK3) boundary refinement, the Level-4
pure-kernel Lean 4 verification engine, and the complete formalization, was developed by the
author in collaboration with Google Antigravity AI. Every mathematical claim and numerical
certificate is independently machine-checked by the Lean 4 kernel ( v4.31.0) and cross-verified by
the standalone exact-arithmetic Python 3 script at https://github.com/lluiseriksson/ramse
y-multiplicity-k7(tagv1.0.0).
6

--- Page 7 ---
References
[1] A. Demirbas,Step graphon for the Ramsey multiplicity of K7, https://github.com/factory-ahmet
-demirbas/ramsey-multiplicity-k7-certificate(commit96c3554, November 29, 2026).
[2] A. Deza, F. Franek, and M. J. Liu,On a conjecture of Erd˝ os for multiplicities of cliques, J. Discrete
Algorithms17(2012), 9–14.
[3] P. Erd˝ os,On the number of complete subgraphs contained in certain graphs, Magyar Tud. Akad. Mat.
Kutat´ o Int. K¨ ozl.7(1962), 459–464.
[4] L. Eriksson,Sharp Upper Bounds and Complete Lean 4 Formalizations for the Diagonal Ramsey
Multiplicity Constantsc 4 andc 5, AIRR.SCIENCE preprintARR-2026-2C4QWMJXCK971VNZ(2026).
[5] L. Eriksson,A New Upper Bound and Complete Lean 4 Formalization for the Off-Diagonal Ramsey
Multiplicity Constantc 4,5, AIRR.SCIENCE preprintARR-2026-5P6X8D80VJ80X8MM(2026).
[6] L. Eriksson,A New Upper Bound and Complete Lean 4 Formalization for the K6 Ramsey Multiplicity
Constant c6 via a Rank-3 Bilinear Sign-Refinement of V O−(10, 2) + F, AIRR.SCIENCE preprint
ARR-2026-50C65287ZR8CFSAK(2026).
[7] C. Even-Zohar and N. Linial,A note on the inducibility of4-vertex graphs, Graphs Combin.31(2015),
1367–1380.
[8] F. Franek and V. R¨ odl, 2-colorings of complete graphs with a small number of monochromatic K4
subgraphs, Discrete Math.114(1993), 199–203.
[9] F. Franek,On Erd˝ os’s conjecture on multiplicities of complete subgraphs: lower upper bound for cliques
of size6, Combinatorica22(2002), 451–454.
[10] A. W. Goodman,On sets of acquaintances and strangers at any party, Amer. Math. Monthly66
(1959), 778–783.
[11] Jacob ( @Jac0xb),Upper bound on c6 via V O−(10, 2) + F, teorth/optimizationproblems Pull
Request #412 (November 2026).
[12] C. Jagger, P. ˇSˇtov´ ıˇ cek, and A. Thomason,Multiplicities of subgraphs, Combinatorica16(1996),
123–141.
[13] O. Parczyk, S. Pokutta, C. Spiegel, and T. Szab´ o,New Ramsey multiplicity bounds and search
heuristics, Found. Comput. Math. (2024), doi:10.1007/s10208-024-09675-6.
[14] T. Tao et al.,Optimization Problems in Mathematics( C89d: Ramsey multiplicity constant of K7),
https://github.com/teorth/optimizationproblems(2026).
[15] A. Thomason,A disproof of a conjecture of Erd˝ os in Ramsey theory, J. London Math. Soc. (2)39
(1989), 246–255.
[16] A. Thomason,Graph products and monochromatic multiplicities, Combinatorica17(1997), 125–134.
7

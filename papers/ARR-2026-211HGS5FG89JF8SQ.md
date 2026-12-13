# Exact U(N) and QCD SU(3) Three-Cube Constants, a Universal 8/3 Ratio, and the High-Rank Breakdown of the SU(2) Embedding at SU(6), SU(19) and SU(43)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-211HGS5FG89JF8SQ/](https://airr.science/papers/ARR-2026-211HGS5FG89JF8SQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-211HGS5FG89JF8SQ/ARR-2026-211HGS5FG89JF8SQ-v1.pdf](https://airr.science/papers/ARR-2026-211HGS5FG89JF8SQ/ARR-2026-211HGS5FG89JF8SQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-211HGS5FG89JF8SQ` (`v1`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Differential geometry, Functional analysis
- **Keywords:** lattice Yang-Mills, QCD SU(3), U(N) and SU(N) three-cube constants, skew-hexagon holonomy, high-rank breakdown, 4D block decimation, Lean 4, zero-float verification
- **AIRR-RATING-1.4 Screening:** 8.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026211hgs5fg89jf8sq.v1](https://n2t.net/ark:/77985/a1arr2026211hgs5fg89jf8sq.v1)

## How to Cite

> Lluis Eriksson (2026). Exact U(N) and QCD SU(3) Three-Cube Constants, a Universal 8/3 Ratio, and the High-Rank Breakdown of the SU(2) Embedding at SU(6), SU(19) and SU(43). AIRR.SCIENCE, ARR-2026-211HGS5FG89JF8SQ (v1). https://airr.science/papers/ARR-2026-211HGS5FG89JF8SQ/

```bibtex
@article{arr_2026_211hgs5fg89jf8sq,
  author  = {Lluis Eriksson},
  title   = {{Exact U(N) and QCD SU(3) Three-Cube Constants, a Universal 8/3 Ratio, and the High-Rank Breakdown of the SU(2) Embedding at SU(6), SU(19) and SU(43)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-211HGS5FG89JF8SQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-211HGS5FG89JF8SQ/},
}
```

## Abstract

For a lattice gauge field on a single unit cube with links in U(N) or SU(N), let S_f be the normalized Wilson action of the six faces and S_h that of the four skew-hexagon equators. We study the sharp constants C and K in the product inequality R <= C N_0 N_1 N_2 and the cubic inequality S_h - 2 S_f <= K S_f^{3/2}, where N_i^2 are the actions of the three pairs of opposite faces and R is an explicit gauge-invariant defect with S_h - 2 S_f <= R/2. We prove five results: (1) max_{S_f > 0} S_h / S_f = 8/3 for every U(N) (N >= 1) and every SU(N) (N >= 2). (2) C(U(N)) = 4 sqrt(N), K(U(N)) = c_* sqrt(N) with c_* = 2/(3 sqrt(3)), and max(S_h - 2 S_f) = 2 for all N >= 1; for SU(N) (N >= 2), sqrt(N/2) <= K/c_* <= C/4 <= sqrt(N - 2 + 1/(N-1)) < sqrt(N), proving strictly smaller constants for SU(N) than U(N) at every rank N >= 2. (3) For the QCD color group SU(3), C(SU(3)) = 2 sqrt(6) and K(SU(3)) = sqrt(2)/3 exactly, resolving Conjecture 4.5 of the companion paper (ARR-2026-4A9TXTTCS18BWV2A) and showing that the embedded SU(2) family is extremal in SU(3). (4) Three natural extensions of the SU(2) embedding fail at higher rank: explicit special-unitary cubes violate the embedded product bound C = 4 sqrt(N/2) for every N >= 6 and the embedded cubic bound K = c_* sqrt(N/2) for every N >= 43, while central configurations violate the odd-rank gap ceiling 2 - 2/N for every odd N >= 19, where we prove 2 - 2/N <= max(S_h - 2 S_f) <= 1 + cos(pi/N). (5) For every SU(N_c) and every translation-invariant probability measure on a periodic 4D lattice, any number of steps of 2x2 block decimation does not increase the expected Wilson action (exact constant 1, not a contraction). Exact SU(N) constants for N >= 4 and odd-rank gap maxima (including SU(3)) remain open. All finite-rank theorems are formalized in Lean 4.36.0 with Mathlib (165/165 audited theorems, standard axioms only, zero sorry/admit/native_decide; plus 14/14 in BlockMapMonotonicity.lean) and independently checked by an AST=(0,0,0) zero-float verifier (257/257 PASS, 31/31 pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-211HGS5FG89JF8SQ v1 [Mathematical physics] 12 Dec 2026


                                                                                 Exact U(N ) and QCD SU(3) Three-Cube Constants, a Universal
                                                                                     8/3 Ratio, and the High-Rank Breakdown of the SU(2)
                                                                                             Embedding at SU(6), SU(19) and SU(43)

                                                                                                                              Lluis Eriksson
                                                                                                               Independent Researcher, Östersund, Sweden
                                                                                                                        editor@airr.science
                                                                                                                   Code & Lean 4 artifacts (MIT, v1.0.0):
                                                                                                https://github.com/lluiseriksson/sun-qcd-three-cube-constants-lean4

                                                                                                                             December 2026


                                                                                                                                 Abstract
                                                                                           For a lattice gauge field on a single unit cube with links in U(N ) or SU(N ), let Sf
                                                                                       be the normalised Wilson action of the six faces and Sh that of the four skew-hexagon
                                                                                       equators. We study the best constants C and K in the product inequality R ≤ C N0 N1 N2
                                                                                                                                    3/2
                                                                                       and the cubic inequality Sh − 2Sf ≤ K Sf , where Ni2 are the actions of the three pairs
                                                                                       of opposite faces and R is an explicit gauge-invariant defect with Sh − 2Sf ≤ R/2. We
                                                                                       prove: (1) max  √ Sf >0 Sh /Sf = 8/3 for
                                                                                                                            √ every U(N ), N ≥   √ 1, and every SU(N ), N ≥ 2. (2)
                                                                                       C(U(N )) = 4 N , K(U(N ))p= c∗ N with c∗ = 2/(3          p 3), and max(Sh − 2S√  f ) = 2 for all
                                                                                       N ≥ 1. For SU(N ), N ≥ 2, N/2 ≤ K/c∗ ≤ C/4 ≤ N − 2 + 1/(N − 1) < N , so U(N )
                                                                                       has strictly larger
                                                                                                       √ constants than SU(N √ ) in every rank N ≥ 2. (3) For the QCD colour group,
                                                                                       C(SU(3)) = 2 6 and K(SU(3)) = 2/3 exactly. The embedded SU(2) family is therefore
                                                                                       extremal in SU(3) for both constants. (4) Three natural extensions of the SU(2) embedding to
                                                                                       higher rank arep false. We give explicit special-unitary cubes violating the embedded  product
                                                                                       bound C = 4 N/2 for every N ≥ 6 and the embedded cubic bound K = c∗ N/2 for every
                                                                                                                                                                      p

                                                                                       N ≥ 43. Central configurations violate the candidate gap ceiling max(Sh − 2Sf ) = 2 − 2/N
                                                                                       for every odd N ≥ 19. We prove 2 − 2/N ≤ max(Sh − 2Sf ) ≤ 1 + cos(π/N ) for odd N . (5) A
                                                                                       companion statement on the block-decimation map of a formal Yang–Mills library: for every
                                                                                       SU(Nc ) and every translation-invariant probability measure on a periodic 4D lattice, one
                                                                                       step (and any number of steps) of 2 × 2 decimation does not increase the expected Wilson
                                                                                       action. This is an a-priori bound with constant exactly 1, not a contraction. The exact
                                                                                       SU(N ) constants for N ≥ 4 and the odd-rank gap maximum, including SU(3), remain open.
                                                                                       All finite-rank results are machine-checked in Lean 4.36.0 with Mathlib. The proofs use 165
                                                                                       named theorems, and every one depends only on the standard axioms. A zero-float verifier
                                                                                       with rational and interval arithmetic checks every identity, constant and counterexample
                                                                                       independently.


                                                                                 Contents
                                                                                 1 Introduction                                                                                           2

                                                                                 2 Setting                                                                                                4
                                                                                   2.1 Notation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         4
                                                                                   2.2 The cube and its six-path reduction . . . . . . . . . . . . . . . . . . . . . . . . .              4
                                                                                   2.3 The quantities . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         5

                                                                                 3 The basic identity and the linear bound                                                                5


                                                                                                                                      1


4 The key product estimate                                                                           6
  4.1 Flat chords . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      6
  4.2 Four identities . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      6
  4.3 The estimate . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       7

5 A sharp fourth-moment bound for special unitary chords                                             8

6 Witnesses: windings and the embedded SU(2) family                                                  8
  6.1 Rank-one winding in U(N) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         8
  6.2 The embedded SU(2) family . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .          9
  6.3 Stacking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     9
  6.4 Proofs of Theorems 1, 2 and 3 . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        9

7 The odd-rank gap                                                                                  10

8 Explicit failures of the embedded constants                                                       10
  8.1 The product bound fails from SU(6) on . . . . . . . . . . . . . . . . . . . . . . .           11
  8.2 The cubic bound fails from SU(43) on . . . . . . . . . . . . . . . . . . . . . . . .          11
  8.3 The odd gap ceiling fails from SU(19) on . . . . . . . . . . . . . . . . . . . . . . .        12
  8.4 Large-rank limits (paper proof) . . . . . . . . . . . . . . . . . . . . . . . . . . . .       12

9 Theorem 5: block decimation                                                                       13

10 Verification layers                                                                              13

11 Open problems                                                                                    14


1    Introduction
Wilson’s lattice action [1] is a sum of plaquette costs 1− N1 Re tr Up . Larger loops are controlled by
plaquettes only through inequalities, and such inequalities enter every small-field or admissibility
argument [2, 3, 4]. The smallest non-planar loops of the cubic lattice are the four skew hexagons
(“equators”) of a unit 3-cube. This paper determines exactly how their total action Sh is controlled
by the face action Sf , in every unitary group, and how far the answer for SU(2) extends to higher
rank.
                                                                                                  3/2
    A companion preprint [5] treats SU(2). There, the sharp inequality Sh ≤ 2Sf + c∗ Sf is
proved by a quaternion identity, and an equality family joins the vacuum to a configuration
with (Sf , Sh ) = (3, 8). Embedding that family block-diagonally in SU(N ) gives lower bounds in
every rank. The companion conjectured, from numerical evidence only, that this embedding is
extremal in SU(3). The present paper is self-contained. It reproves the SU(2) constants as a
special case and does not depend on the companion for any proof. It proves the SU(3) conjecture
and shows that the analogous statements fail in high rank.

Main results.      The objects are defined in Section 2. Write
                    2                  q                   q
               c∗ = √ ,         LN =       N/2,     BN =     N − 2 + N 1−1   (N ≥ 2).
                   3 3
                                                                 √
Note L2 = B2 = 1 and L3 = B3 =         3/2, while LN < BN <          N for N ≥ 4.
                                     p


Theorem 1 (Universal ratio). For every G = U(N ) with N ≥ 1 and every G = SU(N ) with
N ≥ 2,
                                             Sh (Q)  8
                                    max             = ,
                                 Q: Sf (Q)>0 Sf (Q)  3

                                                  2


the maximum being over all twelve-link G unit cubes, and it is attained.

Theorem 2 (Exact U(N ) constants and strict separation). For every N ≥ 1,
                           √                        √
              C(U(N )) = 4 N ,      K(U(N )) = c∗ N ,         MU(N ) = 2.

For every N ≥ 2,
                                                                            √
                    LN ≤ K(SU(N ))/c∗ ≤ C(SU(N ))/4 ≤ BN <                      N.                 (1)

In particular C(SU(N )) < C(U(N )) and K(SU(N )) < K(U(N )) for every N ≥ 2.
                                                               √                   √
Theorem 3 (Exact QCD SU(3) constants). C(SU(3)) = 2 6 and K(SU(3)) = 2/3. Also
C(SU(2)) = 4 and K(SU(2)) = c∗ . Both constants are attained by the block-embedded SU(2)
family of Section 6, so no three-colour configuration improves on the SU(2) embedding for either
constant.

Theorem 4 (High-rank breakdown of the SU(2) embedding).

 (a) For every N ≥ 6 some SU(N ) cube has R > 4LN N0 N1 N2 . Hence C(SU(N )) > 4LN . In
     rank 6 the squared ratio of R to the embedded prediction is 1.000126732265656 . . .
                                                                                           3/2
 (b) For every N ≥ 43 some SU(N ) cube with 0 < Sf < 6/N has Sh − 2Sf > c∗ LN Sf . Hence
     K(SU(N )) > c∗ LN . The squared ratio to the embedded prediction is 1.01025119935 . . .

 (c) For odd N ≥ 3, 2 − N2 ≤ MSU(N ) ≤ 1 + cos N π
                                                   . The lower inequality is strict for every
     odd N ≥ 19, so the stacked-SU(2) value 2 − 2/N is not the odd-rank maximum. For even
     N ≥ 2, MSU(N ) = 2.

Theorem 5 (Companion: block-decimation monotonicity). Let Nc ≥ 1, M ≥ 1, and let µ be
a probability measure on SU(Nc ) gauge fields on the periodic lattice (Z/2M )4 that is invariant
under all lattice translations. Let B be the 2 × 2 decimation map, which assigns to each coarse
link the ordered product ofR the two fine links along it, and let S be the Wilson action with plaquette
cost 1 − N1c Re tr. Then S(BU ) dµ(U ) ≤ S(U ) dµ(U ). The same holds for k iterated steps.
                                                R

In dimension d the factor is 16/2d .

    Table 1 summarises the constants.

     Group                    C                K          max Sh /Sf     MG = max(Sh − 2Sf )
                              √                √
     U(N ), N ≥ 1            4 N             c∗ N            8/3                     2
     SU(2)                    4                c∗            8/3                     2
                              √               √
     SU(3)                   2 6                2/3          8/3           [4/3, 3/2] (open)
                         √                   √ p
     SU(4)             [4 2, 4 7/3]      c∗ [ 2, 7/3]        8/3                     2
                               p

     SU(N ), N ≥ 5       4 [LN , BN ]     c∗ [LN , BN ]      8/3        even: 2; odd: Thm 4(c)

Table 1: Constants for unit cubes. Brackets are proved enclosures. For SU(N ) the lower endpoint
4LN of C is not attained for N ≥ 6, and c∗ LN is not attained by K for N ≥ 43 (Theorem 4).
The SU(4) endpoints are not known to be attained or exceeded.


                                                   3


What is not proved.

    • The exact values of C(SU(N )) and K(SU(N )) for N ≥ 4. For N = 4, 5 we know neither
      whether the lower endpoint is attained nor whether the gap to BN can be closed. Theorem 4
      shows only that the lower endpoint is strict for N ≥ 6 (product) and N ≥ 43 (cubic).
      These ranks are sufficient and are not claimed to be minimal.

    • The exact value of MSU(N ) for odd N , including SU(3), where we only have 4/3 ≤ MSU(3) ≤
      3/2.

    • Theorem 5 is a bound for any translation-invariant measure. Translation invariance of the
      Wilson–Gibbs measure is not formalised here. The bound is not a contraction and says
      nothing about an RG flow of couplings.

All statements concern a single unit cube or a finite periodic lattice. Nothing here bears directly
on a continuum limit or a mass gap.

Verification. Theorems 1–4 are proved in the Lean development Sun (Section 10), with the
exception of the asymptotic statement in Proposition 8.5, which is a paper proof. Theorem 5 is
proved in a separate Lean file built against an existing Yang–Mills library. A zero-float Python
verifier and a test suite check all identities and counterexamples with exact rational and certified
interval arithmetic.


2     Setting
2.1    Notation
Let G ⊆ U(N ) be U(N ) or SU(N ). For X, Y ∈ MN (C) write

[X, Y ] = Re tr(XY ∗ ),     ∥X∥2 = [X, X],        d(x, y) = N − [x, y] = 21 ∥x − y∥2 (x, y ∈ U(N )).

∥·∥ is the Frobenius norm and [·, ·] is a real inner product. It is invariant under left and right
multiplication by unitaries, and [X, Y ] = [X ∗ , Y ∗ ] = [Y, X]. The raw cost of U ∈ U(N ) is
d(U, I) = N − Re tr U ∈ [0, 2N ]. The normalised cost is d(U, I)/N = 1 − N1 Re tr U , which is the
plaquette cost of the Wilson action. Raw quantities are written in lower case, and normalised
quantities, always obtained by dividing by N , in upper case.

2.2    The cube and its six-path reduction
Label the vertices of {0, 1}3 by 4X + 2Y + Z, and let Uij ∈ G be the link from i to j in the
positive direction. A face or equator cost is the cost of its holonomy. This does not depend on
the base point or the orientation, and it is gauge invariant.
   Let (a, b, c, d, e, f ) be the holonomies of the six shortest paths from vertex 0 to vertex 7,

                               0137, 0237, 0267, 0467, 0457, 0157,

in this cyclic order. Consecutive paths differ by one face. The pair (a, b) differs by the face
X = 0 and (d, e) by the opposite face X = 1. Similarly (b, c), (e, f ) differ by the two Y -faces and
(c, d), (f, a) by the two Z-faces. Opposite paths (a, d), (b, e), (c, f ) bound three of the equators.
The fourth equator 1 3 2 6 4 5 avoids both poles. Its holonomy is conjugate to

                                          W = ab∗ cd∗ ef ∗ .


                                                  4


Lemma 2.1 (Cube reduction). For every twelve-link cube with links in G,

    f0 := N Sf =            d(yi , yi+1 ),    h0 := N Sh = d(a, d) + d(b, e) + d(c, f ) + N − Re tr W .
                   X                                                                                   

                   cyclic

Conversely every six-tuple in G6 arises from a cube with links in G. Put the identity on the six
links of the two stars at vertices 0 and 7, and the six given matrices on the remaining links. If
the six matrices lie in SU(N ), so do all twelve links.
Lean: Sun. Cube. faces , Sun. Cube. equators , Sun. Cube. hex_ realize , Sun. Cube. realize_ SU .

Proof. In the product of a path holonomy and an inverse path holonomy, common final links
cancel. Common initial links conjugate the remainder, which does not change the real trace.
Cyclicity and inversion preserve the real trace as well. This identifies each of the ten costs with a
face or an equator holonomy. The converse is a direct substitution.

    Hence every question below is a question about six-tuples h = (a, b, c, d, e, f ) ∈ G6 . Common
left or right multiplication of all six by unitaries changes none of the quantities below.

2.3      The quantities
Define

                       z = a − b + c − d + e − f,            r = 2 N − Re tr W − ∥z∥2 ,
                                                                                 

           q = ∥(a + d) − (b + e)∥2 + ∥(b + e) − (c + f )∥2 + ∥(c + f ) − (a + d)∥2 ≥ 0,
              n20 = d(a, b) + d(d, e),        n21 = d(b, c) + d(e, f ),   n22 = d(c, d) + d(f, a).

Then n20 , n21 , n22 are the raw actions of the three pairs of opposite faces, and n20 + n21 + n22 = f0 .
The normalised versions are
                      f0               h0          r           q           ni           n2
                                                                                            
              Sf =       ,      Sh =      ,   R=     ,   Q=      ,   Ni = √     so Ni2 = Ni .
                      N                N           N           N            N
All of these are gauge invariant. Under the residual gauge freedom y 7→ g0 yg7−1 , W is conjugated
and z is multiplied by unitaries on both sides.
Definition 2.2. For G ∈ {U(N ), SU(N )}, let C(G) and K(G) be the least constants ≥ 0 such
that every G cube satisfies
                                                                                 3/2
                                R ≤ C(G) N0 N1 N2 ,          Sh − 2Sf ≤ K(G) Sf        ,

and let MG = sup(Sh − 2Sf ) over all G cubes.
   The rotation σ(a, b, c, d, e, f ) = (c, d, e, f, a, b) preserves f0 , h0 , r, q and permutes n0 , n1 , n2
cyclically (Lean Sun.Hex.R_rot, Sun.Hex.product_rot).
Remark 2.3 (SU(1)). SU(1) is trivial, all actions vanish, and C = K = M = 0 under the
convention above. Theorem 1 is stated for N ≥ 2 in the special unitary case for this reason
(Lean Sun.trivial_SU).


3     The basic identity and the linear bound
Lemma 3.1. For every h ∈ U(N )6 ,

                     4f0 − 2h0 = q − r,            equivalently       4Sf − 2Sh = Q − R.

Moreover d(a, d) + d(b, e) + d(c, f ) = 2f0 − 21 (q + ∥z∥2 ).
Lean: Sun. Hex. p1 .


                                                         5


Proof. Expand ∥z∥2 and q using [x, x] = N . Each of ∥z∥2 and q is a combination of the fifteen
inner products [yi , yj ]. The six inner products of paths at cyclic distance two cancel in q + ∥z∥2 .
The six neighbouring ones appear with coefficient −4 and the three opposite ones with coefficient
+2. Thus

       q + ∥z∥2 = 18N + 2           [yi , yi+3 ] − 4         [yi , yi+1 ] = 4f0 − 2 d(a, d) + d(b, e) + d(c, f ) .
                              X                        X                                                         
                              opp                      cyc

Adding 2(N − Re tr W ) to 2 d(a, d) + d(b, e) + d(c, f ) gives 2h0 = 4f0 − q + r.
                                                                         


Proposition 3.2 (Linear bound). For every h ∈ U(N )6 , 3h0 ≤ 8f0 and h0 − 2f0 ≤ 2N .
Normalised, Sh ≤ 38 Sf and Sh − 2Sf ≤ 2.
Lean: Sun. Hex. linear , Sun. Hex. gap .

Proof. By Lemma 3.1, d(a, d) + d(b, e) + d(c, f ) ≤ 2f0 . Apply this to the re-poled tuple

                                   h′ = (c, ab∗ c, a, f, f e∗ d, d) ∈ U(N )6 .

Unitary invariance gives d(c, ab∗ c) = d(a, b), d(ab∗ c, a) = d(b, c), d(f, f e∗ d) = d(d, e) and
d(f e∗ d, d) = d(e, f ), so the six cyclic costs of h′ are those of h and f0 (h′ ) = f0 . Its opposite costs
are d(c, f ), d(ab∗ c, f e∗ d) = N − Re tr W and d(a, d). Do the same for σh and σ 2 h, which have the
same f0 and the same Re tr W . Together with the original inequality this gives four inequalities.
Each of the four equator costs occurs in exactly three of them, so summing gives 3h0 ≤ 8f0 .
Finally each equator cost is at most 2N , so h0 ≤ 8N and h0 − 2f0 ≤ h0 − 43 h0 ≤ 2N .


4      The key product estimate
4.1     Flat chords
Definition 4.1. A matrix X is k-flat if ∥XX ∗ ∥ ≤ k∥X∥2 .

   Every matrix is 1-flat, because ∥XX ∗ ∥ ≤ ∥X∥∥X ∗ ∥. The property is invariant under X 7→ X ∗
and under multiplication by unitaries, since ∥X ∗ X∥ = ∥XX ∗ ∥.

Lemma 4.2 (Two-chord product). If X, Y are k-flat then ∥XY ∥2 ≤ k 2 ∥X∥2 ∥Y ∥2 .
Lean: Sun. Flat. prod .

Proof. ∥XY ∥2 = Re tr(XY Y ∗ X ∗ ) = [X ∗ X, Y Y ∗ ] ≤ ∥X ∗ X∥ ∥Y Y ∗ ∥ ≤ k∥X∥2 · k∥Y ∥2 .

    The gain over an operator-norm estimate comes from using flatness of both factors.

4.2     Four identities
Put

             p = a − b,     t = c − b,      v = c − d,           l = e − d,      w = e − f,    m = a − f,
                        ∗      ∗                   ∗             ∗
              D = pb t − we l,            E = bp w + tl e,                   A = v + m,       B = v − m,
                 ∗            ∗
          S = cd e − e + ba f − b,             δ(h) = 21             2
                                                                ∥S∥ − ∥B∥ ,     2
                                                                                       J = δ(σh) + δ(σ 2 h).

Note D = ab∗ c − f e∗ d − z (Lean Sun.Hex.D_factor).

Lemma 4.3. For every h ∈ U(N )6 ,

      [D, A] = r + J,       [E, S] = −J,               ∥A∥2 + ∥B∥2 = 4n22 ,           [pb∗ t, we∗ l] = [bp∗ w, tl∗ e].

Lean: Sun. Hex. D_ dot , Sun. Hex. E_ dot , Sun. Hex. AB_ norm , Sun. cross .


                                                                6


Proof. The third identity is the parallelogram law with ∥v∥2 = 2d(c, d) and ∥m∥2 = 2d(a, f ).
The fourth follows from Re tr(XY ∗ ) = Re tr(Y ∗ X) and adjunction. In both pairings all factors
appear in the same cyclic word up to inversion. For the first two, expand δ using [x, x] = N and
unitary invariance:

                        δ(h) = Re tr W − [cd∗ e, b] − [ba∗ f, e] + [b, e] + [v, m].

Then [D, A] − r, −[E, S] and J all expand to

         2 Re tr W + [a, e] + [b, d] − 2[b, e] + [b, f ] + [c, e] − [ab∗ c, d + f ] − [f e∗ d, a + c].

This is a finite bookkeeping computation in the real trace pairing. It uses only cyclicity, adjoints
and y ∗ y = I, never commutation of unrelated factors. Lean checks it, and the verifier checks it
on exact samples.

4.3   The estimate
Theorem 6 (Key estimate). Let k ≥ 0 and suppose the six chords a − b, c − b, c − d, e − d,
e − f , a − f are k-flat. Then
                                   r ≤ 4k n0 n1 n2 .
Lean: Sun. Hex. key .

Proof. Step 1 (Lean Sun. composition , Sun. Hex. DE_ norm ). Expanding ∥D∥2 + ∥E∥2 , the
cross terms cancel by the fourth identity of Lemma 4.3. By Lemma 4.2 and unitary invariance,

                         ∥pb∗ t∥2 ≤ k 2 ∥p∥2 ∥t∥2 ,       ∥we∗ l∥2 ≤ k 2 ∥w∥2 ∥l∥2 ,
                         ∥bp∗ w∥2 ≤ k 2 ∥p∥2 ∥w∥2 ,         ∥tl∗ e∥2 ≤ k 2 ∥t∥2 ∥l∥2 .

Hence ∥D∥2 + ∥E∥2 ≤ k 2 (∥p∥2 + ∥l∥2 )(∥t∥2 + ∥w∥2 ) = 4k 2 n20 n21 .
    Step 2 (Lean Sun. Hex. pair_ bound ). For any T with ∥T ∥ ≤ ∥B∥, Cauchy–Schwarz on
the pair (D, E) against (A, T ) gives [D, A] + [E, T ] ≤ (∥D∥2 + ∥E∥2 )1/2 (∥A∥2 + ∥B∥2 )1/2 ≤
2kn0 n1 · 2n2 .
    Step 3 (Lean Sun. Hex. good_ delta , Sun. Hex. key ). If δ(h) ≤ 0, take T = S. Then
[D, A]+[E, S] = r and Step 2 gives the claim. If δ(σh) ≤ 0 or δ(σ 2 h) ≤ 0, apply this to the rotated
tuple. That tuple has the same r and the same product n0 n1 n2 , and its chords are among the
original six. Otherwise J > 0. Taking T = 0 then gives r = [D, A] − J < [D, A] ≤ 4kn0 n1 n2 .

   No division by a chord occurs, so degenerate tuples need no separate treatment.

Corollary 4.4. Under the hypothesis of Theorem 6,
                         √                                √     3/2
                   R ≤ 4 N k N0 N1 N2 ,      Sh − 2Sf ≤ c∗ N k Sf .

More generally, for every G, K(G) ≤ c∗ C(G)/4.
Lean: Sun. Hex. envelope , Sun. Hex. normalized .
                                                         √
Proof. Normalising gives R = r/N ≤ 4kn0 n1 n2 /N = 4k N N0 N1 N2 . By Lemma 3.1 and q ≥ 0,
Sh − 2Sf ≤ R/2. By AM–GM, N0 N1 N2 ≤ (Sf /3)3/2 (Lean Sun.Hex.product_amgm). Hence
                                  3/2
Sh − 2Sf ≤ C2 (Sf /3)3/2 = c∗ C4 Sf for any valid product constant C.


                                                      7


5     A sharp fourth-moment bound for special unitary chords
Lemma 5.1 (Centred polygons). Let n ≥ 2 and x1 , . . . , xn ∈ C with             xi = 0. Put di = |xi |2 .
                                                                             P

Then
                                 X 2                  n2 − 3n + 3
                                             βn =
                     X
                        d2i ≤ βn    di ,                            .
                      i           i
                                                          n(n − 1)

Lean: Sun. centered , Sun. polygon .

Proof. For n = 2, x2 = −x1 and both sides equal 2d21 . Let n > 2, s =            di , D4 =    d2i ,
                                                                                     P             P

c = s/(n − 1) and Xij = Re(xi x̄j ). Then Xii = di , Xij ≤ di dj and every row sum of X vanishes.
                                                      2

Consider                                                          2
                            Σ=          (n − 2)Xij + di + dj − c .
                                    X

                                       i,j

Keeping only the diagonal terms gives Σ ≥ i (ndi − c)2 = n2 D4 − 2ncs + nc2 . Expanding
                                                  P

instead, the cross terms Xij (di + dj − c) sum to zero by the row sums. Using Xij2 ≤ s2 ,
                                                                             P


                            Σ ≤ (n − 2)2 s2 + 2nD4 + 2s2 − 4ncs + n2 c2 .

Comparing the two bounds and substituting c = s/(n − 1) gives n(n − 2)D4 ≤ s2 (n − 2)(n2 −
3n + 3)/(n − 1), using n3 − 5n2 + 9n − 6 = (n − 2)(n2 − 3n + 3).
                                                                      √
Proposition
√             5.2. For N ≥ 2 and U, V ∈ SU(N ) the chord U − V is βN -flat. Moreover
  N βN = BN , β2 = β3 = 12 , and βN < 1 for N ≥ 2.
Lean: Sun. moments , Sun. chord_ moment , Sun. special_ flat .

Proof. X = U − V satisfies XV ∗ = Y − I with Y = U V ∗ ∈ SU(N ). Since Y is normal
with eigenvalues λ1 , . . . , λN (with multiplicity), ∥X∥2 =       di and ∥XX ∗ ∥2 =    di , where
                                                                P                     P 2

di = |λi − 1| . Lean derives both trace moments from the characteristic polynomials of Y and
             2

Y 2 . The partial products p0 = 1, pi = λ1 · · · λi form a closed polygon, because pN = det Y = 1.
Its edges xi = pi − pi−1 = pi−1 (λi − 1) have |xi |2 = di and sum 0. Lemma 5.1 applies. Finally
N βN = (N 2 − 3N + 3)/(N − 1) = N − 2 + 1/(N − 1).

Remark
√         5.3. In rank 3 the inequality says that the squared area of the triangle with side lengths
  di is non-negative. The constant βN is optimal for the flatness property itself. For the relative
matrix diag(ei(N −1)τ , e−iτ , . . . , e−iτ ), the ratio d2i /( di )2 tends to βN as τ → 0. This does not
                                                        P      P

by itself make the cube constants equal to 4BN , because all cube inequalities must be saturated
simultaneously.
                                                       √                              √    3/2
Corollary 5.4. For every U(N ) cube, R ≤ 4 √            N N0 N1 N2 and Sh − 2Sf ≤ c∗ N Sf . For every
SU(N ) cube with N ≥ 2, the same holds with N replaced by BN . For N ∈ {2, 3} this is LN .
Lean: Sun. Hex. unitary_ bounds , Sun. Hex. special_ bounds , Sun. Hex. low_ rank .
                                                                                       √
Proof. Combine Theorem 6 and Corollary 4.4 with k = 1 for U(N ) and k =                    βN for SU(N )
(Proposition 5.2).


6     Witnesses: windings and the embedded SU(2) family
6.1    Rank-one winding in U(N)
Proposition 6.1. Let ω = eiπ/3 . For yj = diag(ω j , 1, . . . , 1) ∈ U(N ), j = 0, . . . , 5, we have
f0 = 3, h0 = 8, q = 0, z = 0, r = 4 and n0 = n1 = n2 = 1. For yj = ω j IN we have f0 = 3N and
h0 = 8N .
Lean: Sun. rank_ one , Sun. unitary_ sharp , Sun. full_ winding .


                                                   8


Proof. Each cyclic cost is 1 − cos(π/3) = 12 , so f0 = 3 and n2i = 1. Opposite paths differ by
ω 3 = −1, so each straight cost is 2, and W = diag(ω −3 , 1, . . .) also has cost 2. Hence h0 = 8.
Also j (−ω)j = 0 gives z = 0, and yj + yj+3 = diag(0, 2, . . . , 2) is independent of j, so q = 0.
     P

Then r = 4 by Lemma 3.1. The scalar case multiplies every cost by N .
                                                                         √                  3/2
    For the rank-one√winding, R/(N0 N1 N2 ) = (4/N )/N −3/2 = 4 N , (Sh − 2Sf )/Sf              =
(2/N )/(3/N ) = c∗ N and Sh /Sf = 8/3. The scalar winding has Sh − 2Sf = 8 − 6 = 2.
             3/2


6.2   The embedded SU(2) family
                                                                                              !
                                                                  r + ib c + id
Identify SU(2) with the unit quaternions via ρ(r, b, c, d) =                     . This map is
                                                                 −c + id r − ib
multiplicative, ρ(q̄) = ρ(q)∗ , det ρ(q) = |q|2 and Re tr ρ(q) = 2 Re q (Lean Sun.rho_mul, Sun.
rho_star, Sun.rho_tr, Sun.liftQ_special). For 0 ≤ u ≤ 1 put
             q                            √                q                       √
      πu =       (1 − u)/12,   g = (2 + u) 3 πu ,     κ = u (2 + u)/12,      ℓ=        3 κ,       τ = uπu ,
         a = (g, 2κ, 0, τ ),   b = (g, κ, −ℓ, −τ ),   c = (g, −κ, −ℓ, τ ),   (d, e, f ) = (ā, b̄, c̄).

Proposition 6.2. These are unit quaternions. In SU(2) the six cyclic raw costs equal u2 and the
four equator raw costs equal u2 (3 + u). After padding by an identity block into SU(N ), N ≥ 2:
                                                                                √
           f0 = 6u2 , h0 = 12u2 + 4u3 , q = 0, r = 8u3 , n0 = n1 = n2 = 2 u.

For every s ∈ [0, 6/N ] there is an SU(N ) cube with Sf = s and Sh − 2Sf = c∗ LN s3/2 . At u = 1
the cube has Sh /Sf = 8/3 and R = 4LN N0 N1 N2 > 0.
Lean: ThreeCube. Family , Sun. lift_ actions , Sun. embedded , Sun. special_ lower .

Proof. The coordinate identities g 2 = 1−u2 (3+u)/4, 6κℓτ = gu3 /2, Re(ab̄c) = g and W = (ab̄c)2
give the costs. The quaternion cost is 1 − Re(pq̄), and its 2 × 2 lift doubles it. Identity padding
adds zero to every cost, to z and to q. Then r = 4f0 − 2h0 + q = 8u3 by Lemma 3.1.
                                       3/2
With u = N s/6,        (S     2S   )/S     = (4u3 /N )/(6u2 /N )3/2 = c   N/2 and R/(N0 N1 N2 ) =
             p                                                           p
                     √   h  −    f    f                                ∗
(8u3 /N ) · N 3/2 /(2 2u3 ) = 4 N/2.
                               p


6.3   Stacking
Proposition 6.3. Stacking ⌊N/2⌋ copies of the u = 1 block, padded by one identity row if N is
odd, gives an SU(N ) cube with Sh − 2Sf = 4⌊N/2⌋/N . This equals 2 for even N and 2 − 2/N
for odd N .
Lean: Sun. stacked , Sun. monopole , Sun. even_ sharp .

Proof. Block sums add raw costs (Lean Sun.Hex.actions_add). Each block contributes f0 = 6
and h0 = 16.

6.4   Proofs of Theorems 1, 2 and 3
Proof of Theorem 1. The upper bound Sh ≤ 83 Sf is Proposition 3.2, valid in U(N ) and hence in
SU(N ). It is attained in U(N ) by Proposition 6.1 and in SU(N ), N ≥ 2, by Proposition 6.2 at
u = 1.
                                                         √              √
Proof of Theorem 2. For U(N ), Corollary 5.4 gives C ≤ 4 N and K ≤ c∗ N , and the rank-one
winding attains both. Proposition 3.2 gives M ≤ 2, attained by the scalar winding. For SU(N ),
the lower bound K ≥ c∗ LN is Proposition 6.2, the middle inequality is Corollary 4.4, and
C ≤ 4BN is Corollary 5.4. Finally N − BN  2 = 2 − 1 > 0 for N ≥ 2.
                                                   N −1


                                                      9


Proof of Theorem 3. β3 = 12 gives B3 = 3/2 = L3 , so the chain (1) collapses: C(SU(3)) =
                                            p
            √                                √
4 3/2 = 2 6 and K(SU(3)) = c∗ 3/2 = 2/3. Both are attained by the family of Proposi-
 p                                  p

tion 6.2, and K is attained along the whole curve s ∈ [0, 2]. For SU(2), B2 = L2 = 1. Lean states
the two cases as Sun.Hex.low_rank (upper) and Sun.special_sharp (attainment with equality
in both inequalities).

Remark 6.4 (Relation to the companion). The companion preprint [5] conjectured, from a
floating-point search only, that the embedded family is extremal for the small-action cubic
constant of SU(3). Theorem 3 proves the stronger global statement, for both the product and
the cubic constants.


7     The odd-rank gap
Lemma 7.1. For odd N ≥ 3 and U ∈ SU(N ), − Re tr U ≤ N cos(π/N ).
Lean: Sun. cos_ budget , Sun. minus_ one_ budget , Sun. odd_ trace .

Proof. The eigenvalues zi of −U have modulus one and product (−1)N det U = −1. Their
arguments therefore sum to an odd multiple of π, and θi = | arg zi | ∈ [0, π] satisfy θi ≥ π. Scale
                                                                                     P

all θi down by a common factor so that the sum is exactly π. Since cos decreases on [0, π], this does
not decrease cos θi . If some angle exceeds π/2, replace it and any other angle by their mean.
              P

The pair sum is at most π, so cos x + cos y = 2 cos x+y    x−y           x+y
                                                     2 cos 2 ≤ 2 cos 2 . After the replacement
both angles are at most π/2. After finitely many such steps all angles lie in [0, π/2], where cos is
concave. Jensen then gives cos θi ≤ N cos(π/N ), and − Re tr U = Re zi = cos θi .
                            P                                           P            P


Proposition 7.2. For odd N ≥ 3, every SU(N ) cube has Sh − 2Sf ≤ 1 + cos(π/N ).
Lean: Sun. odd_ gap .

Proof. Every equator cost is N − Re tr of an element of SU(N ), hence at most N (1 + cos(π/N ))
by Lemma 7.1. By Proposition 3.2, h0 − 2f0 ≤ h0 /4 ≤ N (1 + cos(π/N )).

   For N = 3 this gives MSU(3) ≤ 32 . Together with Proposition 6.3, this gives 43 ≤ MSU(3) ≤ 32 .
A configuration with gap 4/3 is attained, and the exact value is open.


8     Explicit failures of the embedded constants
All examples use diagonal special-unitary matrices. For diagonal h the costs depend only on
phase differences, and identity padding preserves every raw quantity: f0 , h0 , r, q and ni (Lean
Sun.Hex.add_RP, Sun.Hex.rename_RP, Sun.pad). A strict inequality between raw quantities in
rank N∗ therefore persists in every rank N ≥ N∗ after normalisation, because both sides of the
embedded inequalities scale identically with N . Precisely:
                                        √
   • R > 4LN N0 N1 N2 is equivalent to 2 r > 4n0 n1 n2 =: P , i.e. to r > 0 and 2r2 > P 2 ;
                         3/2
    • Sh − 2Sf > c∗ LN Sf  is equivalent to g0 := h0 − 2f0 > 0 and 27g02 > 2f03 .
                                                   √                                  3/2
Indeed 4LN N0 N1 N2 = 4 N/2 n0 n1 n2 /N 3/2 = P/( 2N ), and c∗ LN (f0 /N )3/2 = 2/27 f0 /N .
                       p                                                          p

Neither condition depends on N .


                                                 10


8.1    The product bound fails from SU(6) on
Let
             q(ξ) = diag e5iξ , e−iξ I5 ∈ SU(6),            L(ξ) = 1 − cos 5ξ + 5(1 − cos ξ),
                                     

so that d(q(ξ), q(η)) = L(ξ − η). Take

             h = q(−t), I, q(t), q(u), q(u), q(u) ,            cos t = 10000000
                                                                       9999999
                                                                                    cos u = 21
                                                   
                                                                                ,           25 ,

with principal arccosines.
Proposition 8.1. For this h,

r = 2 2L(u) + L(2t) − 2L(t) − L(u + t) − L(u − t) > 0,                 P 2 = 16L(t)2 L(u + t) + L(u − t) ,
                                                                                                       


and 2r2 > P 2 . With v = cos t, w = cos u, b = T5 (v), a = T5 (w) and T5 (X) = 16X 5 − 20X 3 + 5X,
                                                               2
             2r2     (1 − b)(b − a) + 5(1 − v)(v − w)
               2
                 =                 2                  = 1.000126732265656 . . .
             P     1 − b + 5(1 − v) 1 − ab + 5(1 − vw)

This rational number exceeds 1. Consequently C(SU(N )) > 4LN for every N ≥ 6.
Lean: Sun. Six. formula , Sun. Six. counterexample , Sun. product_ failure .

Proof. The cyclic costs are L(t), L(t), L(u − t), 0, 0, L(u + t), which gives P 2 . The word is
W = q(−u), with cost L(u). The coefficients of z = q(−t) − I + q(t) − q(u) sum        to zero, so
∥z∥ = − j<k 2εj εk L(ξj − ξk ) = 2 2L(t) − L(2t) + L(u + t) + L(u − t) − L(u) . This gives
    2       P                                                                       

r. Cosine addition and cos 5ξ = T5 (cos ξ) turn L(u ± t), L(2t), L(t), L(u) into polynomials in
a, b, v, w:

                4 = (1 − b)(b − a) + 5(1 − v)(v − w),               L(t) = 1 − b + 5(1 − v),
                r

                           L(u + t) + L(u − t) = 2 1 − ab + 5(1 − vw) .
                                                                               


The displayed ratio is then an explicit rational number, and Lean compares it with 1 by exact
arithmetic. The last claim follows from the padding remark above.

8.2    The cubic bound fails from SU(43) on
Let
          q(ξ) = diag e42iξ , e−iξ I42 ∈ SU(43),            L(ξ) = 1 − cos 42ξ + 42(1 − cos ξ),
                                     

t = arccos(225999/226000), and

                             yj = q(kj t),     k = (0, 8, 16, 25, 33, 41).

Proposition 8.2. With Bj = L(jt),

               f0 = 4B8 + B9 + B41 < 100
                                     339
                                         ,         g0 = h0 − 2f0 = 4B25 − 2f0 > 17
                                                                                10 ,

so 27g02 > 2f03 . The squared ratio 27g02 /(2f03 ) equals 1.01025119935 . . . Also Sf = f0 /43 < 6/43.
Consequently K(SU(N )) > c∗ LN for every N ≥ 43.
Lean: Sun. FortyThree. actions , Sun. FortyThree. cert , Sun. FortyThree. failure .

Proof. The successive increments of k are 8, 8, 9, 8, 8 and −41, so the cyclic costs are B8 (four
times), B9 and B41 . Opposite indices differ by 25, and W = q(−25t), so all four equator costs
equal B25 . Let c0 = 1, c1 = 225999
                                 226000 and cj = 2c⌈j/2⌉ c⌊j/2⌋ − cj mod 2 . Cosine addition gives
cj = cos(jt), so every Bj is an explicit rational number. Lean evaluates the two comparisons by
kernel reduction and transfers them to the real actions. Then 2f03 < 2(3.39)3 < 77.92 < 78.03 =
27(1.7)2 < 27g02 .

                                                   11


Proposition 8.3 (A simpler family from rank 44). Let m ≥ 43, N = m + 1, τ = π/(3m),
and stack the scalar path of step π/3 in one dimension with m scalar paths of step −τ . With
F (x) = 5(1 − cos x) + 1 − cos 5x and H(x) = 4(1 − cos 3x), the raw actions are f0 = 3 + mF (τ )
and h0 = 8 + mH(τ ), and 27g02 > 2f03 .
Lean: Sun. high_ rank .

Proof. The determinant of each link is eij(π/3−mτ ) = 1. Since τ ≤ 1/40 and mτ 2 ≤ 0.02551,
F (τ ) ≤ 15τ 2 and H(τ ) = 8 sin2 (3τ /2) ≥ 17.99τ 2 . Hence f0 ≤ 3.38265 and g0 ≥ 1.6936, and
27g02 > 2f03 .

8.3   The odd gap ceiling fails from SU(19) on
For a scalar path yj = eijx IN the raw actions are f0 = N F (x) and h0 = N H(x) (Lean
Sun.path_actions). It lies in SU(N ) whenever eiN x = 1.

Proposition 8.4. Let x = 6π/19 = π/3 − t with t = π/57. The scalar path in SU(19) has

                     Sh − 2Sf = H(x) − 2F (x) ≥ 2 − 33t2 >         19 = 2 − 19 ,
                                                                   36       2


and numerically H(x) − 2F (x) = 1.9058977691 . . . Appending (N − 19)/2 copies of the u = 1
block of Proposition 6.2 gives, for every odd N ≥ 19, an SU(N ) cube with Sh − 2Sf > 2 − 2/N .
Lean: Sun. odd_ example , Sun. odd_ failure .

Proof. Using cos 3x = − cos 3t and cos 5x = cos(π/3 + 5t),
                                                                   √
              H(x) − 2F (x) = −8 + 4 cos 3t + 5 cos t + cos 5t +       3 (5 sin t − sin 5t).

The last term is non-negative, since | sin 5t| ≤ 5| sin t|. Then cos ξ ≥ 1 − ξ 2 /2 gives H −
2F ≥ 2 − 33t2 . With π < 3.15, 33t2 < 0.1008 < 2/19. For the extension, the raw gap is
19(H − 2F ) + 4 · N −19
                    2 , and it exceeds 2N − 2 if and only if H − 2F > 36/19, independently of
N.

Proof of Theorem 4. Parts (a) and (b) are Propositions 8.1 and 8.2. In (c), the lower bound is
Proposition 6.3, the upper bound is Proposition 7.2, strictness is Proposition 8.4, and the even
case is Propositions 6.3 and 3.2.

8.4   Large-rank limits (paper proof)
                                         C(SU(N ))           K(SU(N ))
Proposition 8.5 (Not formalised). lim         √      = lim       √     = 1. Thus the relative
                                      N →∞  4 N        N →∞    c∗ N
advantage of U(N ) over SU(N ) tends to zero.
                                           √
Proof. The upper bounds follow from BN / N → 1. For the cubic constant, Proposition 8.3
                    √              3/2
gives K(SU(N ))/(c∗ N ) ≥ g0 /(c∗ f0 ). Here mF (τ ), mH(τ ) = O(1/m), so f0 → 3 and g0 → 2,
and 2/(c∗ 33/2 ) = 1. For the product constant, take m = N − 1, q(ξ) = diag(eimξ , e−iξ Im )
and the SU(6) shape with u = π/m and t > 0. With L(ξ) = 1 − cos mξ + m(1 − cos ξ), the
formulas of Proposition 8.1 hold verbatim. As t → 0, L(t) ∼ m(m + 1)t2 /2, L(2t) ∼ 4L(t)
and L(u + t) + L(u − t) = 2L(u) + L′′ (u)t2 + O(t4 ), with L′′ (u) = −m2 + m cos(π/m) and
L(u) = 2 + mγ, where γ = 1 − cos(π/m). Hence

                               2r2       (2m + γ)2
                                   −→                   −−−−→ 2.
                               P2     (m + 1)2 (2 + mγ) m→∞
                                                                                       √
The
 √ constant C bounds the ratio for every t > 0, so C(SU(N )) ≥ 4LN ·                       2 (1 − o(1)) =
4 N (1 − o(1)).

                                                12


9     Theorem 5: block decimation
Theorem 5 concerns the lattice Λ2M = (Z/2M )d and the map B from fields on Λ2M to fields
on ΛM . For a coarse site y and direction i, B sets (BU )i (y) = Ui (2y) Ui (2y + ei ). For a shift
σ ∈ {0, 1}d , U 7→ U (· + σ) is a translation. The Wilson action is S(U ) = p 1 − N1c Re tr Up .
                                                                           P                   


Lemma 9.1. For unitary p1 , . . . , p4 , cost(p1 p2 p3 p4 ) ≤ 4       i cost(pi ), where cost(U ) = ∥U −
                                                                  P

I∥2 /(2Nc ).
Lean: YangMills. RG. BlockMono. cost_ mul4_ le , unitary_ 2x2_ plaquette_ bound .

Proof. ∥p1 p2 p3 p4 − I∥ ≤   i ∥pi − I∥ by telescoping and unitary invariance.        Then apply
                           P

(   i=1 αi )   ≤4   αi . (Lean derives it from exact Hilbert–Schmidt parallelogram identities.)
 P4      2       P 2


Proof of Theorem 5. The holonomy of a coarse plaquette of BU is a product of the four fine
plaquette holonomies it covers, three of them conjugated by explicit parallel transporters.
Conjugation invariance and Lemma 9.1 bound its cost by 4 times the sum of the four fine
costs. Sum over the 2d parity shifts σ. For a fixed offset δ ∈ {0, ei , ej , ei + ej }, the map
(σ, y) 7→ 2y + σ + δ is a bijection onto the fine sites, so every fine plaquette is counted four times.
Hence σ S(B(UR (· + σ))) ≤ 16 S(U ). IfR µ is translation invariant, all 2d terms have the same
         P

expectation, so S(BU ) dµ ≤ (16/2d ) S dµ. The factor is 1 at d = 4. The pushforward of
a translation-invariant measure under B is again translation invariant, which gives the k-step
tower.
Lean: in order, plaquetteHolonomy_blockMap, coarsePlaquetteCost_blockMap_le,
embed_add_sigVec_bijective, sum_shift_totalWilsonCost_blockMap_le_four,
integral_totalWilsonCost_blockMap_le_general, integral_totalWilsonCost_blockMap_le,
TranslationInvariant.effectiveMeasure, integral_totalWilsonCost_towerConfig_le,
integral_totalWilsonCost_towerMeasure_le.


Remark 9.2 (Scope of Theorem 5). The Lean file BlockMapMonotonicity.lean (namespace
YangMills.RG.BlockMono) is built against the types GaugeConfig, plaquetteHolonomy,
wilsonAction, blockMap, effectiveMeasure and towerMeasure of an existing Lean Yang–
Mills library, specifically the module YangMills.RG.ConcreteGaugeRGStep. It is not part of the
Sun development. The matrix lemmas hold on Matrix.unitaryGroup, the lattice lemmas hold
for any group with a conjugation-invariant cost obeying the four-fold bound, and the measure
statements are instantiated for SU(Nc ). Three limitations apply:

    1. The bound is not a contraction. The constant at d = 4 is exactly 1 and comes from the
       triangle inequality balanced against the 16-fold drop in plaquette count.

    2. Translation invariance is a hypothesis. The only measure proved to satisfy it in the file
       is the Dirac mass at the trivial field. Invariance of the product Haar or Wilson–Gibbs
       measure is a standard fact but is not formalised there.

    3. The theorem bounds expectations of the action. It is not an RG flow of the measure or of
       a coupling.


10      Verification layers
Lean, lean/m4-sun-3cube/. This is a verbatim copy of the development, with Lean 4.36.0 and
Mathlib v4.36.0. It contains 17 modules in Sun/ and the 5 quaternion modules in ThreeCube/ that
the embedded family needs. Matrices are indexed by an arbitrary finite type, and group elements
are unitary matrices, with det = 1 imposed separately for SU. A fresh lakebuild compiles all
23 library modules without warnings. The regenerated audit file prints the axioms of all 165


                                                  13


named theorems, and each depends exactly on propext, Classical.choice and Quot.sound.
There is no sorry, no custom axiom and no native_decide. The rank-43 certificate uses kernel
reduction on exact rationals. Note the two scales: Hex.Sf, Hex.Sh, Hex.R and Hex.Q are raw,
while Hex.faces, Hex.equators, Hex.defect and Hex.pairs are normalised.

Lean, lean/m4-blockmap-lean/. This is a verbatim copy of BlockMapMonotonicity.lean.
It compiles inside the library project on its toolchain, Lean v4.29.0-rc6, and all 14 printed axiom
lists are standard.

Zero-float verifier, src/verify_zero_float.py. An AST audit confirms that no float literal,
no float() call and no math, numpy, scipy or cmath import occurs. The verifier uses Python
fractions, exact Gaussian-rational unitary matrices, formal quadratic-extension arithmetic, and
mpmath.iv outward-rounded intervals at 55 digits for transcendental signs. It checks every
identity of Sections 3–5 exactly on sampled exact unitary and special-unitary tuples. It also
checks the windings and the embedded family exactly, and the SU(6) and SU(43) certificates
in exact rational arithmetic, both from the closed formulas and from the matrices themselves.
Finally it encloses the SU(19) gap and the bracket of Theorem 4(c) for odd N ≤ 201. Checks
on group samples are exact but sample based. They test the theorems and do not prove them.
The full run performs 257 checks, all passing, in under ten seconds. The checks are labelled, and
160 of them are sample based. The suite tests/test_zero_float.py has 31 tests, all passing
under pytest-Werror.

Theorem map.

     Statement        Lean (namespace Sun)                              Status
     Thm 1            Hex.linear, Cube.global, unitary_sharp,           Lean
                      special_lower
     Thm 2            Hex.unitary_bounds, Hex.special_bounds,           Lean (definition of least
                      Hex.normalized, unitary_sharp,                    constants: paper)
                      full_winding, Hex.gap, embedded
     Thm 3            Hex.low_rank, special_sharp                       Lean
     Thm 4(a)         Six.counterexample, product_failure               Lean
     Thm 4(b)         FortyThree.cert, FortyThree.failure,              Lean
                      high_rank
     Thm 4(c)         odd_gap, monopole, even_sharp, odd_example,       Lean
                      odd_failure
     Prop. 8.5        —                                                 paper proof
     Thm 5            YangMills.RG.BlockMono.* (separate file)          Lean, v4.29.0-rc6

Lean proves inequalities with explicit constants and explicit witnesses. The passage to “least
constants” in Definition 2.2 is the immediate step of combining a universal upper bound with an
attaining witness, or with a strict witness for the failures.


11     Open problems
                                                                           √
  1. Determine C(SU(N )) and K(SU(N )) for N ≥ 4. Is C(SU(4)) = 4 2? Floating-point
     searches that guided this work, and that are not part of the verification layers, found no
     SU(4) violation of the lower endpoints. This is weak evidence only.

  2. Find the least ranks in which the product and cubic lower bounds become strict. We only
     know ≤ 6 and ≤ 43.


                                                14


  3. Determine MSU(N ) for odd N , starting with SU(3), where 4/3 ≤ M ≤ 3/2.

  4. Formalise translation invariance of the Wilson–Gibbs measure in the library of Theorem 5.

Acknowledgements and tools. The Lean development, the computer searches that guided
the counterexamples, and the drafting of this text were carried out with AI assistance. The
author is responsible for the content. All claims rest on the Lean proofs and the exact verifier
described above.


References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.

[2] M. Lüscher, Topology of lattice gauge fields, Commun. Math. Phys. 85 (1982), 39–48.

[3] T. Bałaban, Propagators and renormalization transformations for lattice gauge theories. I,
    Commun. Math. Phys. 95 (1984), 17–40.

[4] T. Bałaban, Large field renormalization. I. The basic step of the R operation, Commun. Math.
    Phys. 122 (1989), 175–202.

[5] L. Eriksson, Sharp non-abelian SU(2) three-cube spectral-curvature inequality, abelian
    zero-monopole dichotomy, exact d-dimensional Yang–Mills equation-of-motion deficit, and
    critical 4D non-perturbative block-decimation monotonicity, AIRR preprint ARR-2026-
    4A9TXTTCS18BWV2A (2026).

[6] L. de Moura and S. Ullrich, The Lean 4 theorem prover and programming language, in:
    Automated Deduction – CADE 28, Lecture Notes in Comput. Sci. 12699, Springer (2021),
    625–635.

[7] The mathlib Community, The Lean mathematical library, in: Proc. 9th ACM SIGPLAN Int.
    Conf. on Certified Programs and Proofs (CPP 2020), 367–381.


                                              15

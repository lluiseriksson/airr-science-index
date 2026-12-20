# Aperiodic energy on reflection classes and dense supports

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4MRA5QJP1G88Z9NP/](https://airr.science/papers/ARR-2026-4MRA5QJP1G88Z9NP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4MRA5QJP1G88Z9NP/ARR-2026-4MRA5QJP1G88Z9NP-v1.pdf](https://airr.science/papers/ARR-2026-4MRA5QJP1G88Z9NP/ARR-2026-4MRA5QJP1G88Z9NP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4MRA5QJP1G88Z9NP` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Mathematical Analysis, Combinatorics, Mathematical analysis, Harmonic analysis, Mathematics
- **Keywords:** Littlewood polynomials, Newman polynomials, merit factor, aperiodic autocorrelation, skew-symmetric sequences, Barker sequences, L4 norm, fourth moment, reflection classes, flatness, exact certificates, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.64/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264mra5qjp1g88z9np.v1](https://n2t.net/ark:/77985/a1arr20264mra5qjp1g88z9np.v1)

## How to Cite

> Lluis Eriksson (2026). Aperiodic energy on reflection classes and dense supports. AIRR.SCIENCE, ARR-2026-4MRA5QJP1G88Z9NP (v1). https://airr.science/papers/ARR-2026-4MRA5QJP1G88Z9NP/

```bibtex
@article{arr_2026_4mra5qjp1g88z9np,
  author  = {Lluis Eriksson},
  title   = {{Aperiodic energy on reflection classes and dense supports}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4MRA5QJP1G88Z9NP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4MRA5QJP1G88Z9NP/},
}
```

## Abstract

Fix the products of coefficients at reflected positions of a sign polynomial. We give a formula counting its energy residues modulo 32. For skew words we relate the excess in a Fourier moment bound to a sum of nonnegative multiples of 32. At length 23 the optimal skew words first require more than the value at unity for equality in this bound. A second argument treats holes and sign changes in a full interval together. At each fixed number of defects the minimum fourth moment eventually equals a cubic on each parity class. We identify the exact onset by a finite minimization and give the values through seven defects. An explicit doubling and extension construction gives, at every length at least three, a sign word with normalized fourth moment strictly below 17/12, while every Newman support of weight at least two has normalized fourth moment at least 3/2. An integer inequality decides exactly when all words with a fixed number of minus signs attain their peak at unity. An exact integer and rational verifier with independent C++ search and recount (252 search rows, AST_AUDIT=(0,0,0)), 93/93 pytest -W error and a pure-Init Lean 4.36.0 layer (12 audited theorems, standard axioms only, zero sorry, zero native_decide, zero grind) check the certificates, identities and witness computations; Theorems 1, 3, 4 and 5 and the Fourier inversion half of Theorem 2 are proved in the manuscript.

## Full Text

AIRR.SCIENCE · ARR-2026-4MRA5QJP1G88Z9NP v1 [math.CO] 17 Dec 2026
                                                                    HARMONIC ANALYSIS                /    EXACT FINITE BOUNDS


                                                                    Aperiodic energy on reflection classes
                                                                    and dense supports
                                                                    Lluis Eriksson


                                                                    Abstract
                                                                    Fix the products of coefficients at reflected positions of a sign polynomial. We give a formula
                                                                    counting its energy residues modulo 32. For skew words we relate the excess in a Fourier moment
                                                                    bound to a sum of nonnegative multiples of 32. At length 23 the optimal skew words first require
                                                                    more than the value at unity for equality in this bound.
                                                                    A second argument treats holes and sign changes in a full interval together. At each fixed number
                                                                    of defects the minimum fourth moment eventually equals a cubic on each parity class. We identify
                                                                    the exact onset by a finite minimization and give the values through seven defects. Finally, an
                                                                    explicit doubling and extension construction separates the minimum normalized fourth moments
                                                                    of the two alphabets at every length and weight. An integer inequality decides exactly when all
                                                                    words with a fixed number of minus signs attain their peak at unity.

                                                                    Conventions
                                                                    Write P (z) = n−1       j
                                                                                  P
                                                                                    j=0 aj z with real coefficients. Length n counts positions. Littlewood words have
                                                                    aj ∈ {1, −1} and degree n − 1. Newman supports have aj ∈ {0, 1} and weight w ≥ 1 in a window
                                                                    of length n. We allow empty end positions. Translating a support preserves all norms.
                                                                    Throughout, the circle carries probability measure. Put
                                                                                             n−1−k
                                                                                              X                        n−1
                                                                                                                       X
                                                                                      ck =           aj aj+k ,    E=         c2k ,   Q = ∥P ∥44 = c20 + 2E.
                                                                                              j=0                      k=1

                                                                    The last equality follows by squaring the Fourier series of |P |2 and taking its constant term. We
                                                                    compare

                                                                                R = Q/c20 ,         H = ∥P ∥2∞ /c0 ,    F = n2 /(2E)       for signs with n > 1.

                                                                    Thus every positive lower bound L on E for signs gives F ≤ n2 /(2L) and R ≥ 1 + 2L/n2 . No
                                                                    limiting merit factor or general Barker classification is inferred here.


                                                                                                                        1


LLUIS ERIKSSON                                                                    APERIODIC ENERGY


01    CONTEXT

Which questions are finite?
History. Littlewood [1] asked how close sign polynomials could come to flatness. Newman and
Byrnes [2] studied their fourth norm. Golay introduced the skew restriction [3], developed search
sieves [4] and gave a statistical prediction for long sequences [5]. The figure near 12.32 is a
historical asymptotic prediction. The corresponding pointwise bound fails. Indeed the length 13
entry on page 14 gives 169/12.
Høholdt and Jensen [6] proved asymptotic merit factor 6 for suitable rotations of Legendre
sequences. Borwein, Choi and Jedwab [7] reported numerical evidence beyond this value. Jedwab,
Katz and Schmidt [8,9] proved asymptotic values above 6.342 using modified character sequences.
For example, their limiting R in [8] is the smallest root of 27x3 − 498x2 + 1164x − 722. The cubic
changes sign between 1 and 1 + 500/3171, which suffices for the stated comparison. Balister,
                                                                                           √
Bollobás, Morris, Sahasrabudhe and Tiba [10] proved uniform two-sided bounds of order n on
the circle.
Barker words. The Barker condition is |ck | ≤ 1 at every nonzero lag. The odd-length exclusion
above 13 goes back to Turyn and Storer [11]. See Schmidt and Willms [12] for a new proof and
discussion of the earlier argument. Leung and Schmidt [13] and Mossinghoff [14] give arithmetic
and computational restrictions relevant to even lengths. Two 2026 manuscripts [18,19] claim,
respectively, unbounded optimal merit factors and the full Barker classification via circulant
Hadamard matrices. We record those as preprint claims. No argument here uses them.
Attribution and scope. Jedwab [15] already lists the first lengths where skew words miss the
unrestricted optimum. Packebusch and Mertens [16] searched much farther than our replication,
through 66 unrestricted and 119 skew. Doubling is classical, including the fourth-moment analysis
of related recursions [17]. Parseval, integer balancing and the distinct-difference criterion below
are standard.
Our proposed contributions are the reflection residue enumerator, the exact folded moment test
and its finite transition data, the stabilization formula with a symmetry penalty, the uniform
finite comparison by extension of pairs, and the exact peak criterion. Sharpness will refer
explicitly to a residue distribution, a relaxation, an attained slice, a threshold or a specified finite
optimum. A literature search cannot certify priority. The final pages give witnesses and
verification boundaries so that these distinctions can be checked.
Scope Boundary Ledger. The finite optima on pages 14 and 15 and the first hits on page 16
rely on computation. The residue enumerator, interpolation, stabilization, extension and peak
arguments are mathematical proofs. The Lean kernel checks lag parity, the sign parity floor, skew
lag laws and (2), both periodic identities, the skew chord, Newman mass and chord, and the
words specified in the concordance. It does not certify the search, the circle integrals, or the
remaining general arguments.


Littlewood and Newman polynomials                                                                     2


LLUIS ERIKSSON                                                                      APERIODIC ENERGY


02    REFLECTION

Counting energy residues
Let m = ⌊n/2⌋, ī = n − 1 − i and [i] = min(i, ī). Prescribe ri = ai aī = rī with central product 1 if
applicable. Let b have left half and possible center positive and right entries ri . Put Ck = ck (b)
and ai = bi (−1)x[i] . In odd length fix the center positive and double the final counts.
Theorem 1. For each i < j with i + j < n − 1 and ri = rj , give the edge between [i] and [j]
weight 2 − Cj−i bi bj . Add parallel weights to obtain Auv . With ⊕ denoting exclusive or, one has
                                                            X
            ck (a) ≡ Ck    (mod 4),       E(a) ≡ E(b) + 8         Auv (xu ⊕ xv )   (mod 32).          (1)
                                                            u<v
          P
Let Lu = v̸=u Auv , reading weights symmetrically. In odd length the exact generating
polynomial for (E − E(b))/8 modulo 4 is 2 u<m (1 + z Lu ) in Z[z, z −1 ]/(z 4 − 1). In even length
                                               Q

take the product separately on the two classes ru = 1, −1, using an extra variable y in each factor
                                                    j
1 + yz Lu . Multiply the coefficient of y j by z −2(2) before setting y = 1 in each product, then
multiply the two results.

Proof
Reflection pairs the lag products at (i, j) and (j̄, ī). A fixed pair cannot change. A moving pair
cancels for unequal r. Otherwise a cut changes the correlation by −4bi bj . Write the change at lag
k as 4dk . After division by eight the change of its square is Ck dk + 2d2k . Since d2k ≡ dk modulo
two, each cut contributes its advertised weight modulo four.
Expanding xu ⊕ xv = xu + xv − 2xu xv leaves a quadratic term only for odd Auv . Two distinct
noncentral orbits of equal type give two lag distances v − u and n − 1 − u − v for u < v. The
parity of a weight at lag k is n − k modulo two. Hence the combined parity is even for odd n and
odd for even n. The center bit is fixed at zero. In even length the surviving pairs are precisely the
pairs within each type. Counting selected vertices gives the binomial correction and proves both
enumerators. Every bit assignment constructs a word, so the counts include no spurious residues.
□
Explicit skew counts. In the skew class defined on page 4, normalize the center positive. Let
f = ⌊m/2⌋ and let q count negatives at positive even distances from the center. Then
P (1) = 1 + 2f − 4q. By (2), relative to q = 0, the residue of E increases by 8(2 + s)(1 − 2f )q
                    2                            1+m−f  f
modulo 32, since q ≡ q (mod 2). There are 2             q words for this q including both central
signs. The coefficient after division by eight is odd. Thus exactly min(4, f + 1) residues occur.


Littlewood and Newman polynomials                                                                      3


LLUIS ERIKSSON                                                                   APERIODIC ENERGY


03    BARRIERS

From residues to energy floors
Write [x]q for the least nonnegative residue. For any sign word ck ≡ n − k (mod 2), so E ≥ m
and E ≡ m (mod 4). In a fixed reflection class put
                                         n−1
                                         X
                                    B=         min([Ck ]4 , [−Ck ]4 )2 .
                                         k=1

Then E ≥ B and E ≡ B (mod 8) by (1). Given any lower bound D and a residue e from (1), the
bound on that subclass is D + [e − D]32 . This rounding is exact for the integer constraint.
Skew words. For n = 2m + 1 impose am−j = (−1)j am+j . Odd lags cancel. At lag 2t the
middle product is (−1)t and the other m − t pairs contribute 2 each modulo four. Hence
c2t ≡ s = (−1)m (mod 4) and B = m. With U = (P (1)2 − n)/2, squaring s + 4u gives

                              E ≡ m + (4 + 2s)(U − ms)            (mod 32).                        (2)

Indeed u2 − u is even. This gives an explicit floor from one evaluation.
Reciprocal words. For palindromes ck ≡ n − k (mod 4) by pairing. Alternation aj 7→ (−1)j aj
bijects even palindromes with antipalindromes and preserves energy. Odd antipalindromes are
impossible. Here B = m + 4⌊(n + 1)/4⌋. For even n, Lu ≡ m − 1 modulo two, so modulo 16 there
is one residue if m is odd and two equally populated residues if m is even.
A stronger bound uses J = min(n − 1, 24) and D = B + TJ with T0 = 0. The table gives the
exact minimum excess for the last J lags considered as a free prefix, and a hexadecimal minimizer
(bit i marks −1).

                               J    TJ   word             J     TJ    word
                               1     0   0               13     40    784
                               2     0   0               14     40    ab0
                               3     0   4               15     40    6ab0
                               4     0   4               16     48    2ab0
                               5     0   14              17     56    edb8
                               6     0   14              18     56    edb8
                               7     8   54              19     72    5b6dc
                               8    16   28              20     72    e6650
                               9    16   48              21     80    e6650
                              10    16   ac              22     88    66650
                              11    16   6ac             23     96    a6650
                              12    24   2ac             24    120    34cca0

For j = 0, . . . , J − 1 the lag n − 1 − j equals ji=0 ai aj−i for a palindrome. Square and subtract
                                                  P

the cyclic list 1, 4, 1, 0 indexed by j starting at zero. Each increment is nonnegative. Fix the first
two available signs positive by sign and alternation, branch on both signs and discard sums above
120. The table supplies the matching upper bounds. Every free prefix extends for n ≥ 2J,
proving sharpness for the tail alone.


Littlewood and Newman polynomials                                                                   4


LLUIS ERIKSSON                                                                            APERIODIC ENERGY


04    FOURIER SLICES

An exact folded moment test
Put pk = ck + cn−k and qk = ck − cn−k for 1 ≤ k < n. These are the nonconstant coefficients after
reducing |P |2 modulo z n − 1 and z n + 1, respectively, using Laurent polynomials. Orthogonality
on the two grids gives
                  1 X                       X                      1 X                        X
           M+ =            |P (z)|4 = c20 +   p2k ,         M− =             |P (z)|4 = c20 +   qk2 .
                  n z n =1                                         n z n =−1

Thus Q = (M+ + M− )/2 and M+ − Q = 2
                                                    P
                                                        ck cn−k . For skew words the products vanish
termwise and both grids give Q.
Theorem 2. Take a skew word and write xt = c2t for 1 ≤ t ≤ m. For any integer d ≥ 1
partition the indices by r = min([t]d , [−t]d ). Let br be the size and ur the sum of the entries in
block r. These sums and the samples of |P |2 at z = exp(πij/d), 0 ≤ j < d, determine each other.
In each nonempty block put
                                      ur − br s
                                             
                     lr = s + 4                 ,   Dr = (2lr + 4)ur − br lr (lr + 4).
                                         4br

Then the following identity has nonnegative integer terms on the right, with vt = (xt − lr )/4 in
block r.                                                    !
                                     X            X X vt
                                 E−      Dr = 32             .                                 (3)
                                      r            r t∈r  2
The dual value is the exact minimum over the product lattice xt ∈ s + 4Z with the prescribed
sums. It is exact on the skew slice whenever a skew word has within-block ranges at most four.
Every other word on that slice costs at least 32 more than the dual value if any block has larger
range.

Proof
                          P
The samples equal n + 2 r ur cos(2πjr/d). Inversion follows by orthogonality of the distinct
pairs of characters {r, −r}, with singleton characters at zero and possibly d/2. Subtract the affine
line through the two adjacent lattice squares at lr , lr + 4. Its slack at x is (x − lr )(x − lr − 4),
giving (3). Assign lr + 4 to (ur − br lr )/4 places and lr to the others to attain the relaxed
minimum. This also proves the range test, including the case of constant blocks. □
For d = 1 the result reads E ≥ (2l + 4)U − ml(l + 4) with l = s + 4⌊(U − ms)/(4m)⌋ for m > 0.
This strengthens the residue floor when the sum forces several large sidelobes. For example for
skew words at n = 19, P (1)2 = 25 forces E ≥ 33, attained by 42174.


Littlewood and Newman polynomials                                                                       5


LLUIS ERIKSSON                                                                      APERIODIC ENERGY


05    CERTIFICATES

Gram matrices and the first losses
Continuous dual. In a block with vector x, size b and sum u, the constant multiplier 2u/b and
intercept −u2 /b give
                                                              1X
                          ∥x∥2 − u2 /b = xT (Ib − Jb /b)x =         (xi − xj )2 ,
                                                              b i<j

where Jb is all ones. The full Gram matrix is block diagonal. Here are two exact skew slices with
equality. All masks in the paper use bit zero for the constant coefficient. Blocks occur in
increasing r.
                       n d mask           b          u         2u/b       E
                       17 3 8b08       (2, 6)     (10, 6)     (10, 2)     56
                       19 5 6b9be (1, 4, 4) (7, −4, 12) (14, −2, 6) 89
Indeed the first even-lag vector is (1, 1, 5, 1, 1, 5, 1, 1) and the second is
(−1, 3, 3, −1, 7, −1, 3, 3, −1). Their Gram slacks vanish. The total intercepts are −56 and −89.
Discrete dual. For a rational SOS version of (3) let At consist of the integers congruent to s
modulo four in [−(n − 2t), n − 2t]. Use the indicator basis ej (X) = a∈At , a̸=j (X − a)/(j − a),
                                                                       Q

j ∈ At . For coordinate t in block r the diagonal Gram entry at j is (j − lr )(j − lr − 4), with all
off-diagonal entries zero. The resulting sum of weighted squares ej (X)2 is the slack on At by
evaluation. This is a finite-set certificate. The chord need not lie below the parabola between
lattice points. At n = 23, d = 2, mask 4a99fc has (b, u, l) = (5, 3, −1), (6, −10, −5). The two lines
give 2u + 15 and −6u − 30, hence 21 + 30 = 51. The single-block bound is only 19.
Finite transition. Among normalized skew energy optimizers the least d with equality in (3) is
1 through length 21. At 23 its multiset is 2, 2, 3, 3, 4, 4, 4, 4. For lengths 25, 27, 29 every optimizer
returns to 1. At 31 both require 2. At 33 and 35 the multisets are both 7, 7, 9, 9, and at 37 both
require 13. These are first hits as d increases, without any monotonicity assumption. The masks
and duals appear on page 16.
Enumeration. For signs fix the first entry positive. For G also fix the second positive when
present by alternation. Fill outside pairs inward, imposing reflection for S and K. At each lag
with known sum v and u unresolved products, the absolute value is at least max(|v| − u, [n − k]2 ).
For N use the current count as a lower bound and reject infeasible weights. Sum the squared
bounds and cut only above the incumbent. Full leaves update the value, count and least mask.
An independent loop enumerates every normalized mask by directly counting mismatches or
intersections of shifted bit sets.


Littlewood and Newman polynomials                                                                      6


LLUIS ERIKSSON                                                                            APERIODIC ENERGY


06    DENSE SUPPORTS

A common defect expansion
Take h ≥ 1 distinct positions, set their coefficients to 1 − t and leave the others at 1. Thus t = 1
makes holes and t = 2 makes minus signs. Use doubled coordinates x = 2j − n + 1. The defect set
X lies in one parity class e = [n − 1]2 of the integers. Define

                      A(X) = #{(x, y, z, u) ∈ X 4 : x + y = z + u},
                                 X               X
                      Vt (X) =         x2 − t           (2|x − y| + |x + y|) + t3 A(X),
                                 x∈X            x,y∈X

                     R∗ (X) = max(2 max X − min X, max X − 2 min X).

Minimize Vt over all h-sets in e + 2Z, obtaining v and a collection M of minimizers. Let
N = 1 + minX∈M R∗ (X).
Theorem 3. For n ≥ h of this parity the minimum fourth moment satisfies

                                 2n3 + n
                      Qmin ≥             − th(3n2 + 1) + 6t2 nh2 − 4t3 h3 + tv.                        (4)
                                    3
Equality holds exactly for n ≥ N . Its witnesses are precisely X ∈ M with R∗ (X) < n. Every set
in M lies in [−(8t + 1)h, (8t + 1)h]. For t = 2 and n ≥ N , every palindrome in this fixed-weight
problem exceeds (4) by at least 8h. The zero polynomial is allowed only for this unnormalized
calculation.

Proof of the expansion
In Q sum ai aj ak al over i + j = k + l. The full interval contributes
n2 + 2 k<n, k>0 (n − k)2 = (2n3 + n)/3. For one fixed entry j the number of completions is
        P
Pn−1                      2        2
   i=0 (n − |i − j|) = (3n + 1 − x )/4. There are four choices for that entry. For two fixed entries
there are four opposite-side choices with n − |x − y|/2 completions and two same-side choices with
n − |x + y|/2. For three fixed entries the fourth is forced and lies outside precisely if
|x + y − z| ≥ n after relabeling. Let Bn (X) count these ordered bad triples. Four fixed entries
contribute t4 A(X). Thus the exact excess over the right side of (4) is

                                       t(Vt (X) − v) + 4t3 Bn (X).                                     (5)

All terms are nonnegative and Bn (X) = 0 exactly when R∗ (X) < n. This also forces X into the
window, since R∗ (X) ≥ max |x|.


Littlewood and Newman polynomials                                                                       7


LLUIS ERIKSSON                                                                     APERIODIC ENERGY


07    STABILIZATION

Localizing every extremizer
Confinement. The positive quadratic term in Vt dominates the linear terms at infinity for fixed
h, so minimizers exist. Suppose a point has largest absolute coordinate R > (8t + 1)h. Replace it
by an unused point in the same parity class of absolute value at most h. There are at least h
choices before excluding the other h − 1 points. The quadratic saving is at least R2 − h2 . The loss
in the absolute-value sums is at most 6th(R + h) by the triangle inequality, counting both roles of
the point. In a new additive quadruple containing the changed point, specify one of four roles and
two further entries. This bounds the increase of A by 4h2 . The net saving is positive since

                           (R + h)(R − h − 6th) > 4t3 h2             (t = 1, 2).

This proves confinement, and (5) now proves the exact threshold, including its necessity. In
particular N ≤ 1 + 3(8t + 1)h.
Symmetry penalty. Translate X by 2 and by −2, averaging the two values of Vt . The square
term increases by 4h, differences and A are unchanged, and the mean absolute sum never
decreases by convexity. Each ordered pair x + y = 0 increases its absolute sum by four. Thus

                         Vt (X) − v ≥ 4t #{(x, y) ∈ X 2 : x + y = 0} − 4h.

For X = −X and t = 2 this gives 4h, and (5) gives 8h. For one centered minus sign in odd length
n ≥ 7 the excess is exactly eight, so the coefficient cannot be increased uniformly. □

Finite minimization without a large box search
Order the coordinates as σi ri , 0 ≤ i < h, with σi ∈ {1, −1} and 0 ≤ r0 ≤ · · · ≤ rh−1 . For i < j
the quantity 2|xi − xj | + |xi + xj | equals 3rj − σi σj ri . Set bi = t(3i + 1 − σi j>i σj ). Then
                                                                                    P

                                      X                   X
                               Vt =       (ri − bi )2 −       b2i + t3 A(X).                      (6)
                                      i                   i

Since A ≥ h2 + h(h − 1) by the zero and nonzero differences, one may prune as soon as the
assigned squares plus this lower bound times t3 minus b2i exceeds the incumbent. Try both
                                                           P

signs, fixing the last positive by reflection. At ties put negative first. The sign of zero may be
duplicated. Deduplicate after sorting and reflection. All smaller admissible radii are tested before
stopping on the increasing side of a square.


Littlewood and Newman polynomials                                                                     8


LLUIS ERIKSSON                                                                        APERIODIC ENERGY


08    EXACT THRESHOLDS

The first seven defect counts
Here e = 0 means odd length. The columns give the minimum potential, the first length attaining
(4), the number p of potential minimizers up to reflection, and a witness of least reach. The other
minimizers are on page 17. To recover a position use j = (x + n − 1)/2.

                       h   t   e      v     N     p   X
                       1   1   0       1     1    2   0
                       1   1   1       0     2    1   −1
                       1   2   0       4     3    1   −2
                       1   2   1       5     2    2   −1
                       2   1   0     -14    11    1   −4, 2
                       2   1   1     -12     8    4   −3, 1
                       2   2   0     -32    21    1   −8, 4
                       2   2   1     -30    18    4   −7, 3
                       3   1   0     -57    17    9   −6, −2, 4
                       3   1   1     -60    20    1   −7, 1, 5
                       3   2   0    -180    39    1   −14, 2, 10
                       3   2   1    -177    36   14   −13, −3, 9
                       4   1   0    -156    29    1   −10, −2, 4, 8
                       4   1   1    -152    26    8   −9, −3, 5, 7
                       4   2   0    -512    57    1   −20, −4, 8, 16
                       4   2   1    -508    54   16   −19, −5, 7, 15
                       5   1   0    -315    35    1   −12, −8, 2, 4, 10
                       5   1   1    -316    38    1   −13, −5, 1, 7, 11
                       5   2   0   -1096    71   11   −24, −14, 2, 10, 22
                       5   2   1   -1095    72   31   −25, −15, 1, 9, 21
                       6   1   0    -554    45    7   −16, −8, −4, 2, 10, 12
                       6   1   1    -556    48    3   −17, −9, −3, 1, 11, 13
                       6   2   0   -2012    93    1   −32, −16, −4, 10, 20, 28
                       6   2   1   -2010    90   12   −31, −21, −5, 9, 15, 27
                       7   1   0    -897    55    5   −18, −14, −8, 2, 4, 10, 18
                       7   1   1    -900    56    1   −19, −11, −5, −3, 7, 13, 17
                       7   2   0   -3324   115    1   −40, −26, −10, −4, 14, 22, 34
                       7   2   1   -3325   114    1   −39, −25, −9, −3, 15, 23, 35

Reading the threshold
With two holes and odd n, X = {−4, 2} has reach ten. At length nine the triple −4, −4, 2 leaves
the interval. From eleven onward this pattern and its reflection are the only minimizers. With
seven minus signs in odd length the corresponding threshold is 115. The data are obtained by (6)
starting at the value for {e, e + 2, . . . , e + 2h − 2} and retaining ties. Substitution in (5) rechecks
every pattern at its own first length.
For signs subtract n2 from (4) and halve to read off Emin after stabilization. For holes subtract
(n − h)2 instead. For h = 0 the interval formula on page 7 holds at every length.


Littlewood and Newman polynomials                                                                      9


LLUIS ERIKSSON                                                                       APERIODIC ENERGY


09    FLATNESS

Sharp comparisons of the alphabets
Let Ln be the least R over signs and Nn,w the least over weight w in a Newman window. For
n > 1 put M = w2 = (n − 1)q + r with 0 ≤ r < n − 1.
Theorem 4. For n ≥ 3 and 2 ≤ w ≤ n,

                        17  3   1    2((n − 1)q 2 + (2q + 1)r)
                 Ln <      < ≤2− ≤1+                           ≤ Nn,w .                           (7)
                        12  2   w               w2
In particular Nn,w − Ln > 7/12 − 1/w. For n = w = 2 both values are 3/2. Weight one gives 1
and beats every sign minimum for n > 1. At length one both are 1. Hence 3/2 is the sharp
uniform separating value for n ≥ w ≥ 2 including the tie. The auxiliary 17/12 is a sufficient
bound.
                                                                                        P
Newman proof. Each positive separation counts unordered support pairs, so ck = M .
Cauchy gives E ≥ M 2 /(n − 1), with slack i<j (ci − cj )2 /(n − 1) over positive lags. More sharply
                                         P


                                                   n−1
                                                   X
                    E − (n − 1)q 2 − (2q + 1)r =         (ck − q)(ck − q − 1) ≥ 0.
                                                   k=1

Equality requires and suffices that the counts differ by at most one. Also E ≥ M with equality
exactly for distinct positive differences. For every w this is attainable in a sufficiently long
window, for example at positions 2j − 1 for 0 ≤ j < w, by the power of two dividing each
difference. The integer bound need not be attained at a specified window size. The sign lower
bound on page 4 handles weight one. Pages 11 and 12 prove the strict upper bound on Ln .

A peak obstruction
For Newman words H = w by the triangle inequality at 1. For signs with n > 1, averaging |P |2
on z n−1 = a0 an−1 gives n + 2, hence H ≥ 1 + 2/n. This is attained at n = 2 and by (1, 1, −1) at
n = 3. Conversely, for a sign minimizer of R, Cauchy on the nonconstant Fourier terms gives
(H − 1)2 ≤ 2(n − 1)(Ln − 1). Thus this same word has smaller normalized peak than every
Newman support whenever 6(w − 1)2 ≥ 5(n − 1) and n ≥ 3. The comparisons concern minima or
specified witnesses. An arbitrary sign polynomial may have all coefficients positive.


Littlewood and Newman polynomials                                                                 10


LLUIS ERIKSSON                                                                     APERIODIC ENERGY


10    BINARY EXTENSION

Reaching every length
Proof of the sign bound in Theorem 4. For two sign polynomials A, B of length m use
normalized integrals and put
                Z
           S=       (|A|2 + |B|2 )2 ,   T = Q(A) + Q(B),     D = S − 4m2 ,      Z = 3T − 2S.

We have D = 2 k>0 (ck (A) + ck (B))2 . A doubling step replaces the pair by C = A + z m B and
                P

D′ = A − z m B, where D′ here denotes a polynomial. The transformed values of (S, T ) are
(4S, 4S − 2T ). Indeed z m BA has strictly positive frequencies, so its square has zero integral.
Adding the two fourth powers cancels the linear cross terms and adds 4 |A|2 |B|2 to 2S.
                                                                           R

If the next binary digit is one, append independent uniform signs to both outputs atRposition
p = 2m. In one squared modulus the added terms are 1 + ϵX, X = 2 Re(z p C), with X 2 = 2p,
and likewise for the other. The expected increments in S, T are 12p + 4, 8p + 2, respectively.
Therefore, for digit δ ∈ {0, 1} the expectations d = ED, z0 = EZ over all choices obey

                              (m, d, z0 ) 7−→ (2m + δ, 4d + 8mδ, −2z0 − 2δ).

Use the following bound on the expectations, with no absolute value taken inside the expectation.

                               W (m, d, z0 ) = 2d + max(|z0 | + 2, 8(m + 1)).

It grows by at most fourfold per step. In fact, writing K = max(|z0 | + 2, 8(m + 1)), the new
maximum is at most 2K and 16mδ ≤ 2K.
Repeatedly halve the target length, rounding down until it lies in [36, 71], for a target at least 36.
Start with the pair on page 12 and restore its discarded digits in reverse order. Then W < n2 /2
at length n, so
                                    ET     4 2d + z0      17
                                       2
                                         = +         2
                                                        < .
                                    2n     3      6n      12
Some realized component meets this strict bound. All averages are finite rational averages. For
3 ≤ n ≤ 25 use column G on page 14. For 26 ≤ n ≤ 35 use K at the least odd length at least n
and truncate on the right to n positions. Direct substitution gives 24E < 5n2 in each case. At
length two E = 1. □


Littlewood and Newman polynomials                                                                 11


LLUIS ERIKSSON                                                               APERIODIC ENERGY


11   PAIR CERTIFICATES

Seeds for the extension proof
The hexadecimal masks specify the two words, including high zero bits up to the displayed length.
Each row has 2W < m2 . The signs can be checked using just the positive lags and
Z = 6(m2 + E(A) + E(B)) − 2(D + 4m2 ).
                m                     A                     B     D     Z     W
               36            33f85852a             33e65b7d5    168      0    632
               37            c14acec13             7daf3ea26    176     30    656
               38           2f959fc59c            31696ec510    200    108    712
               39           1ebc8d92fd            2146229af8    216     -6    752
               40           43d66c5412            b799c35f02    224    -96    776
               41           9f96acc75f             c0df299ea    224    -42    784
               42           1a54773243            34fd9eab78    216   -348    782
               43          50f5dd00a64           224703cc696    264    226    880
               44          565b18d1a3f           2a3ff33d6e9    288     88    936
               45         1016ac1c4734           96f05126477    304     46    976
               46          bd8384c76dd          226055c20d69    280     92    936
               47         4ff7625c25e5          4349f751eece    344     -6   1072
               48         aa39dfe4fcd2          6cc2fdaf0c2b    376    328   1144
               49         33bf7f06f971          62ebb96da15a    384    214   1168
               50         90542dd318f8         3e02366d63a9a    360    292   1128
               51        4c7e8bfa60c52         750a135341864    424   -446   1296
               52        c1fac6292cddd         cc17c50429352    440    384   1304
               53       154a7b260b0cfc         b1d81a6a9c9ff    432    334   1296
               54       2a143c6f26fc82        2ff4b98da7cc55    488    428   1416
               55       603a89628dbdb9        6ff381e9d65eca    472    218   1392
               56       80cba319fa3ca5         1486dd22a62e1    536    -24   1528
               57      1c6ce92c0882b94       18c647efa15b257    512   -418   1488
               58      1abf0e9b7cc6f28        eb4a7ccdc08175    592    212   1656
               59      491b34947556a03       2de8c73c9e0d002    616   -502   1736
               60      30c9be370815909       18a91c16b0a26fa    616   -560   1794
               61     19ef9a6425aec5ea      1fd45778f834a4cc    656    318   1808
               62     17a2ca07afe96dcc       fb9864c7428a40b    688    476   1880
               63     281061ef02f1989b       663b5e0b5654492    696   -318   1904
               64     1828b19b54e25ed3      292232a1f82e7d10    744   -152   2008
               65     9c994adffa8e361e      879a41ba05447939    736    182   2000
               66     c20a651705eec5a9     3965f9674684777b0    784   -188   2104
               67    5d95ceab4e8e0b7be     4fd2bf25b0c63e440    840    130   2224
               68     ec45a8059758d434      e39114e0c8bfcda5    848     24   2248
               69    445ef48e1278a7d9c     777838ac128490bb2    752    494   2064
               70   38a2451e17bddcdc97    20927ae524650dc227    936    364   2440
               71   43f70fc2dafab99508    2f7eb612ee30d9a66e    888    106   2352

Reproducibility. These are existence witnesses. The search used to find them plays no role in
the implication. Recomputing both correlations in each pair verifies every entry, and the
extension proof then uses only the two possible digits. No assertion about optimality of these
individual pairs is needed.


Littlewood and Newman polynomials                                                             12


LLUIS ERIKSSON                                                                   APERIODIC ENERGY


12    MAXIMUM MODULUS

An exact threshold for a peak at unity
Theorem 5. Fix 1 ≤ h ≤ n/2 and put p = h(n − h). Every sign word with h minus signs has
∥P ∥∞ = n − 2h if and only if

                              ∆ = n2 (n2 − 1) − 4p(2n2 − p − 1) ≥ 0.                                (8)

The first such length is in (6h, 7h] and all subsequent lengths work. Here the normalized squared
peak of any weight w Newman support minus that of any such sign word equals w − (n − 2h)2 /n.
For w = n − h this is 3h − 4h2 /n. Global negation handles a majority of minus signs, and h = 0
is immediate.
Necessity. Let B have its first h signs negative. Then ck (B) = n − k − 2 min(k, h, n − k) by
counting pairs across the cut, and 12 k 2 ck (B) = ∆. Indeed the all-positive sum before
                                      P

multiplication by 12 is n2 (n2 − 1)/12. The p crossing pairs have mean squared separation
n2 /4 + (h2 + (n − h)2 − 2)/12 by the variances of the two uniform intervals. A negative sum
makes the second derivative of |B(eiθ )|2 positive at zero.
Writing u = p/n2 , condition (8) reads 1 − 8u + 4u2 ≥ (1 − 4u)/n2 . For n ≤ 6h, u ≥ 5/36 and the
left side is negative. At 7h it exceeds 1/49. Beyond 6h it increases while (n − 2h)2 /n4 decreases.
Sufficiency. Assume (8) and 0 < θ ≤ 2π/n. On this arc the largest modulus at the given angle
is attained by B. To see this, project onto the direction of a maximizing sum. One must negate
the h smallest projections of the consecutive points eijθ . A cosine sublevel set is a circular arc, so
ties can be resolved to choose consecutive indices in cyclic order. This replacement preserves the
maximal projection and hence maximal modulus.
For an ordinary block the full sum and the removed block, centered at their respective midpoints,
are nonnegative real Dirichlet sums. Their phase separation is at most (n − h)θ/2 ≤ π and is
largest at an end, maximizing the modulus after subtraction. For a split block with a negatives at
the left and b = h − a at the right, multiplication by |1 − eiθ | gives twice the modulus of

                              sin(nθ/2) − 2ei(a−b)θ/2 sin((n − h)θ/2).

Both sines are nonnegative. Again the largest absolute phase, at |a − b| = h, wins. This proves
the assertion about B.
Now ck (B) changes sign only from positive to negative as k increases. The weights
(1 − cos kθ)/k 2 decrease because sin x/x decreases on (0, π). Comparing with the weight at the
sign change gives ck (B)(1 − cos kθ) ≥ 0 by (8). On 2π/n ≤ θ ≤ π, the full sum has modulus at
                   P

most 1/ sin(π/n) ≤ n/3 by concavity on [0, π/6]. Adding 2h still gives less than n − 2h.
Conjugation finishes the proof. □


Littlewood and Newman polynomials                                                                   13


LLUIS ERIKSSON                                                                 APERIODIC ENERGY


13   FINITE OPTIMA

Signs and the two reflection laws
Each group lists Emin , the least normalized hexadecimal mask and the normalized count. G
allows all signs, S denotes palindromes, and K denotes skew words. Blanks are outside the search
or inapplicable. An even antipalindrome is obtained from S by toggling the odd indices.
                          G                        S                   K
               n   E     mask count       E        mask count   E      mask count
               1    0       0        1     0           0    1   0          0      1
               2    1       0        1     1           0    1
               3    1       4        1     5           0    2   1          4      2
               4    2       4        2     6           6    1
               5    2       8        1     6           4    2   2          2      2
               6    7       4        7     7          1e    1
               7    3      58        1    11          14    2   3         58      2
               8    8      58        4    20          42    2
               9   12      2c        6    28          28    2 12          1a      4
              10   13      2c       10    29          48    1
              11    5     5b8        1    41          d8    4   5        5b8      2
              12   10     530        4    42         168    2
              13    6     a60        1    50         6ac    2   6         ca      2
              14   19     14c       18    67         6d8    6
              15   15    5660        2    79         d58    2 15        5660      4
              16   24    4b88        8    80        23c4    2
              17   32    d67c       11    80        1ab0    2 32        7cd6      2
              18   25    168c        4    89        2cd0    2
              19   29   6cf50        2    85        edb8    2 33      42174       4
              20   26   5086c        2   102       59f9a    2
              21   26   d59fc        1   110      19530     2 26       7f356      2
              22   39   13538        6   111      17ccfa    1
              23   47 26a700         6   155      53650     4 51      4a99fc      8
              24   36  6d5f8c        2   132      a6650     2
              25   36 136a038        2   188     159350     2 52      71b6a       2
              26                         165     194a60     1
              27                         209   1bd75ec      2 37    5a44478       2
              28                         210    27af5e4     1
              29                         226   3dbbb78      2 62    31fd5b2       4
              30                         251    df5ebec     2
              31                         287 1da082dc       2 79 54e7a6c0         2
              32                         272 2e842174       1
              33                         296 26bc7ac8       2 88    1e4e5aa       4
              34                         305 1e513229e      1
              35                         277 130afa864      2 89 52a6ce7f0        4
              36                         310 6345fa2c6      1
              37                         366 13975d390      2 106 780332a96       2

K first beats S at length 3, degree 2. G first beats K at length 19, degree 18, with 29 < 33. The
latter transition was known [15]. K beats S at every odd length from 3 through 37. G beats K
again at 23 and 25 and ties at 21. These comparisons concern the displayed range only. To
restore raw counts multiply by two for S and K, and by four for G except at length one, where
the multiplier is two.


Littlewood and Newman polynomials                                                             14


LLUIS ERIKSSON                                                                            APERIODIC ENERGY


14    FINITE OPTIMA

Newman windows at each weight
A cell E/x reports minimum energy and one support mask in hexadecimal. Its weight is the
starting weight w0 plus the column offset. The rightmost possible bit is position n − 1. There are
171 problems here. Leading and trailing zero coefficients are allowed.
           n   w0          +0            +1            +2            +3            +4            +5
           1    1           0/1
           2    1           0/1          1/3
           3    1           0/1          1/3           5/7
           4    1           0/1          1/3           3/b         14/f
           5    1           0/1          1/3           3/b        10/17         30/1f
           6    1           0/1          1/3           3/b         8/27         22/37          55/3f
           7    1           0/1          1/3           3/b         6/53         18/6b          43/6f
           7    7         91/7f
           8    1           0/1         1/3            3/b          6/53        16/97         35/d7
           8    7         73/ef       140/ff
           9    1           0/1         1/3          3/b            6/53       14/127        31/167
           9    7        63/1af     116/1df       204/1ff
          10    1           0/1         1/3          3/b           6/53        12/247        27/32b
          10    7        55/32f     100/3af      172/3df         285/3ff
          11    1           0/1         1/3          3/b           6/53        12/247        25/51b
          11    7       49/657       88/6d7       150/76f       245/7bf       385/7ff
          12    1           0/1         1/3          3/b           6/53        10/985        23/947
          12    7       45/b27        80/caf     134/eb7        217/edf       335/fbf        506/fff
          13    1           0/1         1/3          3/b           6/53        10/985       21/1247
          13    7     41/1527       72/1a57     122/1b57       195/1d6f      299/1edf       446/1f7f
          13   13      650/1fff
          14    1           0/1          1/3          3/b          6/53        10/985       19/2447
          14    7     39/2517       66/3257      112/354f      177/3a6f      271/3b5f      402/3dbf
          14   13     578/3f7f       819/3fff
          15    1           0/1          1/3           3/b         6/53        10/985       19/2447
          15    7     35/5127       62/64a7      102/6b17      163/6caf      249/756f      366/7adf
          15   13    524/7dbf       735/7eff     1015/7fff
          16    1           0/1          1/3           3/b         6/53        10/985       19/2447
          16    7     33/a0b3       58/9a87        96/d317     151/d4cf      229/eb2f       336/f59f
          16   13     480/fadf      671/fb7f       917/feff     1240/ffff
          17    1           0/1          1/3           3/b         6/53        10/985      17/1088b
          17    7    31/12447      54/15247       90/1914f    141/1a62f     213/1d4cf     312/1d9af
          17   13   444/1eb3f     617/1f5bf     841/1fb7f     1128/1fdff     1496/1ffff
          18    1           0/1          1/3           3/b         6/53        10/985      15/21413
          18    7    29/25107      52/26507      84/32917     131/39257     199/3992f      290/3ccaf
          18   13   412/3d66f     573/3dd3f     779/3ed7f     1040/3f6ff    1368/3fdff     1785/3ffff

For example a four-point distinct-difference support first fits at length seven. The six required
positive differences force this length, and the points 0, 1, 4, 6 attain it. The integer lower bound on
page 10 equals ten for five points in length eleven, but the corresponding row shows a strict gap.
The mask convention includes translations in the count stored in the certificates.


Littlewood and Newman polynomials                                                                       15


LLUIS ERIKSSON                                                                      APERIODIC ENERGY


15   FOLDED DUALS

All optimal skew slices through 37
The upper table gives all normalized masks grouped by least successful period d and common
certificate. In the lower table each row gives the block sums u and the left endpoints l in
increasing r. The block sizes count 1 ≤ t ≤ (n − 1)/2 with min([t]d , [−t]d ) = r. The affine
multipliers are 2l + 4 and the intercepts are −bl(l + 4) coordinatewise by block. Use the diagonal
entries on page 6 for an SOS in the indicated basis.
                           id   n     d   masks
                           1     1    1   0
                           2     3    1   4 6
                           3     5    1   2 8
                           4     7    1   58 72
                           5     9    1   1a 32 98 b0
                           6    11    1   5b8 712
                           7    13    1   ca a60
                           8    15    1   5660 5bb8 7112 7cca
                           9    17    1   7cd6 d67c
                          10    19    1   42174 5aef8 68bde 70452
                          11    21    1   7f356 d59fc
                          12    23    2   4a99fc 603356
                          13    23    3   55b380 7f192a
                          14    23    4   5a4478 5b5038 70eed2 71fa92
                          15    25    1   71b6a adb1c0
                          16    27    1   5a44478 70eeed2
                          17    29    1   31fd5b2 4b7770e 9b57f18 e1ddda4
                          18    31    2   54e7a6c0 7e4d0c6a
                          19    33    7   603cd2a6 ca96780c
                          20    33    9   1e4e5aa ab4e4f00
                          21    35    7   52a6ce7f0 780c64d5a
                          22    35    9   56b39b3e0 7c193194a
                          23    37   13   780332a96 d2a99803c


                           id                        u                          l
                            1                         0                         0
                            2                       −1                       −1
                            3                         2                         1
                            4                       −3                       −1
                            5                         0                      −3
                            6                       −5                       −1
                            7                         6                         1
                            8                       −3                       −1
                            9                       −4                       −3
                           10                         3                      −1
                           11                         2                      −3
                           12                   3, −10                   −1, −5
                           13                    −7, 0                   −5, −1
                           14                2, −2, −7               −1, −1, −5
                           15                       −8                       −3
                           16                       −1                       −1
                           17                      −10                       −3
                           18                   1, −16                   −1, −5
                           19              6, −11, 1, 0           1, −3, −3, −3
                           20        −3, 7, −4, −8, 4          −3, 1, −3, −3, 1
                           21           6, −1, −9, −9             3, −1, −5, −5
                           22        −1, −8, 4, −8, 0       −1, −5, −1, −5, −1
                           23   −3, −1, 7, −1, −5, 3, 6   −3, −3, 1, −3, −3, 1, 1

At length one the empty block uses zeros by convention. For each mask, testing the ranges at
every smaller positive d verifies minimality. Completeness follows from distinct masks and counts
on page 14. Equality certifies the slice minimum independently of enumeration.


Littlewood and Newman polynomials                                                                16


LLUIS ERIKSSON                                                                  APERIODIC ENERGY


16    DEFECT CATALOGUE

Remaining minimizing configurations
These are all further representatives up to reflection from page 9. Each space separates sets. Split
each string into successive hexadecimal bytes and subtract 64 in decimal from each byte to
recover the increasing list of doubled coordinates. For example 3d43 gives (−3, 3). For a given
length retain sets with reach less than n to get the equality cases in (4), including the
representatives on page 9.
           h   t   e   additional sets
           1   1   0   3e
           1   2   1   3d
           2   1   1   3d43 3b41 3b43
           2   2   1   3945 3743 3745
           3   1   0   3a4044 3a4244 3a3e46 384044
           3   1   0   384244 383e46 384046 384246
           3   2   1   333f49 334149 334349 333d4b
           3   2   1   33414b 33434b 313f49 314149
           3   2   1   314349 313d4b 313f4b 31414b
           3   2   1   31434b
           4   1   1   373b4149 373b4349 373d4149 353b4347
           4   1   1   353d4147 353d4347 353f4547
           4   2   1   2d3d474f 2d3d494f 2d374351 2d374551
           4   2   1   2d394351 2d3b4751 2d3d4951 2b37454f
           4   2   1   2b39434f 2b39454f 2b3b474f 2b3b494f
           4   2   1   2b3b4751 2b3b4951 2b3d4951
           5   2   0   2632424a54 2630424a56 2632424856 26363c4e56
           5   2   0   2636404e56 2636425056 2636444e56 2638424e56
           5   2   0   2632424a58 2432424a56
           5   2   1   2733434b55 27353d4f55 27353f4f55 2737414d55
           5   2   1   2737414f55 2737434d55 2731414957 2731434957
           5   2   1   2731434b57 2733434957 27353d4d57 27373d4f57
           5   2   1   2737414f57 2533434955 2533434b55 25353f4d55
           5   2   1   2535414f55 2535434d55 2535434f55 25373f4f55
           5   2   1   2537414d55 2537414f55 2531414957 2531434957
           5   2   1   2533434b57 2535414f57 2535434f57 25373d4d57
           5   2   1   25373f4d57 2537414f57
           6   1   0   30343e46484e 30383c424c4e 30383e424c4e 30383e444a4e
           6   1   0   303840444a4e 303a3c424a4e
           6   1   1   2f393d454b4d 2f393b414b4f
           6   2   1   212f3743555b 21313d47555b 212b3b474f5d 212b3b49515d
           6   2   1   212d3d474f5d 212f3743535d 1f2b3b49515b 1f2f3b49535b
           6   2   1   1f313945555b 1f313b47555b 1f313b49555d
           7   1   0   2c323c3e484c50 2c323a3e484a52 2c36383e444e52 2c363840464e52

Tie handling. Threshold attainment does not mean that every minimizer of the potential
already fits. For instance, for a single hole in odd length, the centered defect has reach zero while
either nearest neighbor has reach two. Both types minimize the potential. The reach condition in
(5) determines exactly which types contribute at a particular length.


Littlewood and Newman polynomials                                                                 17


LLUIS ERIKSSON                                                                          APERIODIC ENERGY


17     SOURCES

References
                                             ±z m ,
                                                      P αm i m
                                                            z , z = eθi . J. London Math. Soc. 41 (1966), 367
                                         P
[1]   J. E. Littlewood. On polynomials                 e
      to 376.
[2]   D. J. Newman and J. S. Byrnes. The L4 norm of a polynomial with coefficients ±1. Amer. Math.
      Monthly 97 (1990), 42 to 45.
[3]   M. J. E. Golay. A class of finite binary sequences with alternate auto-correlation values equal to zero.
      IEEE Trans. Inform. Theory 18 (1972), 449 to 450.
[4]   M. J. E. Golay. Sieves for low autocorrelation binary sequences. IEEE Trans. Inform. Theory 23
      (1977), 43 to 51.
[5]   M. J. E. Golay. The merit factor of long low autocorrelation binary sequences. IEEE Trans. Inform.
      Theory 28 (1982), 543 to 549.
[6]   T. Høholdt and H. E. Jensen. Determination of the merit factor of Legendre sequences. IEEE Trans.
      Inform. Theory 34 (1988), 161 to 164.
[7]   P. Borwein, K. K. S. Choi and J. Jedwab. Binary sequences with merit factor greater than 6.34.
      IEEE Trans. Inform. Theory 50 (2004), 3234 to 3249.
[8]   J. Jedwab, D. J. Katz and K. U. Schmidt. Littlewood polynomials with small L4 norm. Adv. Math.
      241 (2013), 127 to 136.
[9]   J. Jedwab, D. J. Katz and K. U. Schmidt. Advances in the merit factor problem for binary sequences.
      J. Combin. Theory Ser. A 120 (2013), 882 to 906.
[10] P. Balister, B. Bollobás, R. Morris, J. Sahasrabudhe and M. Tiba. Flat Littlewood polynomials exist.
     Ann. of Math. 192 (2020), 977 to 1004. Preprint arXiv 1907.09464 (2019).
[11] R. Turyn and J. Storer. On binary sequences. Proc. Amer. Math. Soc. 12 (1961), 394 to 399.
[12] K. U. Schmidt and J. Willms. Barker sequences of odd length. Preprint arXiv 1501.06035 (2015).
[13] K. H. Leung and B. Schmidt. The field descent method. Des. Codes Cryptogr. 36 (2005), 171 to 188.
[14] M. J. Mossinghoff. Wieferich pairs and Barker sequences. Des. Codes Cryptogr. 53 (2009), 149 to
     163.
[15] J. Jedwab. A survey of the merit factor problem for binary sequences. Sequences and Their
     Applications, SETA 2004. Lecture Notes in Computer Science 3486 (2005), 30 to 55.
[16] T. Packebusch and S. Mertens. Low autocorrelation binary sequences. J. Phys. A 49 (2016), 165001.
[17] P. Borwein and M. J. Mossinghoff. Rudin-Shapiro-like polynomials in L4 . Math. Comp. 69 (2000),
     1157 to 1166.
[18] OpenAI. Asymptotically minimal maxima of real Littlewood polynomials. Manuscript, 23 September
     2026. OpenAI Math preprint archive.
[19] OpenAI. The circulant Hadamard conjecture. Manuscript, 23 September 2026. OpenAI Math
preprint archive.


Littlewood and Newman polynomials                                                                         18

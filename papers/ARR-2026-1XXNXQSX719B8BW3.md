# Unconditional All-n Resolution of the An-Tung-Zhang 'If' Direction, Universal Frozen-Background Pattern Inheritance, Arbitrary-k Shift Obstructions, and Refutation of Shah's Slides Open Problem

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/](https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-1XXNXQSX719B8BW3` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Postnikov-Stanley polynomials, Bruhat order, single-chain Newton polytope, pattern avoidance, Schubert polynomials, slides, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.71/10 (4★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261xxnxqsx719b8bw3.v1](https://n2t.net/ark:/77985/a1arr20261xxnxqsx719b8bw3.v1)

## How to Cite

> Lluis Eriksson (2026). Unconditional All-n Resolution of the An-Tung-Zhang 'If' Direction, Universal Frozen-Background Pattern Inheritance, Arbitrary-k Shift Obstructions, and Refutation of Shah's Slides Open Problem. AIRR.SCIENCE, ARR-2026-1XXNXQSX719B8BW3 (v1). https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/

```bibtex
@article{arr_2026_1xxnxqsx719b8bw3,
  author  = {Lluis Eriksson},
  title   = {{Unconditional All-n Resolution of the An-Tung-Zhang 'If' Direction, Universal Frozen-Background Pattern Inheritance, Arbitrary-k Shift Obstructions, and Refutation of Shah's Slides Open Problem}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1XXNXQSX719B8BW3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1XXNXQSX719B8BW3/},
}
```

## Abstract

A Postnikov-Stanley polynomial D_u^w(x_1,...,x_{n-1}) associated to a Bruhat interval [u, w] in S_n has the single-chain Newton polytope (SCNP) property if some single saturated Bruhat chain C in [u, w] achieves supp(m_C) = supp(D_u^w). In 'A counterexample to the conjecture on single-chain Newton polytopes of Postnikov-Stanley polynomials' (arXiv:2611.37903v1), Shah disproved the 'only if' direction of An, Tung, and Zhang's SCNP Conjecture (Algebr. Comb. 8(6), 2025) at n = 6 via 214365 <= 541632, while highlighting two open problems: even the 'if' direction (w contains 4231, or dually u contains 1324, implies badness) remained unproved beyond n <= 10 (Open Problem 1), and whether every bad pair admits competing chains differing by a slide moving the first step to the end (Open Problem 3). We establish four unconditional, machine-checked theorems resolving both problems and strengthening the structural theory of SCNP failure. First (Theorem 2.3), we prove unconditionally for every n >= 4 that every w in S_n containing 4231 admits an explicit u <= w with D_u^w non-SCNP (and dually for 1324 in u), via a Universal Cap Lemma (the longest transposition t_{1,r} occurs at most once in any saturated chain of S_r), an interior consecutive-value ascent lemma, and two explicit closed-form two-phase chains C_L, C_R of exact length 2r - 4. Second (Theorem 3.1), we prove a Universal Frozen-Background and Gap-Splitting Pattern Inheritance Theorem: for any bad pair (u_0, w_0) in S_r^2 and any bounding-box-closed embedding B = {k_1 <... < k_r} in w in S_n (including all boundary/exterior insertions), the frozen-background lift u <= w satisfies [u, w] ~= [u_0, w_0] and D_u^w(x) = D_{u_0}^{w_0}(y) under y_m = sum_{c=k_m}^{k_{m+1}-1} x_c, unconditionally preserving non-SCNP; moreover, minimal-box 4231-interiors are always 231/312-avoiding (layered). Third (Theorem 4.1), we refute Shah's Open Problem 3 completely across five progressively weaker slide/shift notions: already in S_5, 14 of 77 bad pairs have zero exact slides (A = 0), 8 have completely disjoint first and last competing value-swap sets (A = B = C = 0, starting at length 6: 21435 <= 45231), 24 have zero +/-1-shifts (E = 0, starting at length 4: 13254 <= 42351), and Shah's own counterexample 214365 <= 541632 satisfies A = B = D = 0. Fourth (Theorem 5.1), lifting 21435 <= 45231 yields an explicit infinite all-n >= 5 family of length-6 bad pairs with A = B = C = 0, while inserting k frozen exterior values between positions 3 and 4 of 1324 <= 4231 yields an explicit all-k >= 1 length-4 Boolean-cube family u^(k) <= w^(k) in S_{k+4} refuting +/-j-shifts for every 1 <= j <= k simultaneously. All core theorems are formalized in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 13 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

Unconditional All-n Resolution of the
An–Tung–Zhang ‘If’ Direction,
Universal Frozen-Background Pattern Inheritance,
Arbitrary-k
Shift Obstructions, and Refutation of Shah’s Slides
Open Problem
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
30 November 2026
AIRR: ARR-2026-1XXNXQSX719B8BW3 v1 [math.CO] 30 Nov 2026 airr.science
Abstract
A Postnikov–Stanley polynomial Dw u (x1, . . . , xn−1) associated to a Bruhat interval [u, w]
in Sn has the single-chain Newton polytope (SCNP) property if some single saturated Bruhat
chain C 2 [u, w] achieves supp(mC ) = supp(Dw u ). In A counterexample to the conjecture
on single-chain Newton polytopes of Postnikov–Stanley polynomials (arXiv:2611.37903v1),
Shah disproved the ‘only if’ direction of An, Tung, and Zhang’s SCNP Conjecture (Algebr.
Comb. 8(6), 2025) at n = 6 via 214365  541632, while highlighting two open problems:
even the ‘if’ direction (w contains 4231, or dually u contains 1324, implies badness) remained
unproved beyond n  10 (Open Problem 1), and whether every bad pair admits competing
chains differing by a slide moving the first step to the end (Open Problem 3). We establish
four unconditional, machine-checked theorems resolving both problems and strengthening the
structural theory of SCNP failure.
First (Theorem 2.3), we prove unconditionally for every n  4 that every w 2 Sn con-
taining 4231 admits an explicit u  w with Dw u non-SCNP (and dually for 1324 in u). The
elementary, zero-computer proof combines a Universal Cap Lemma (the longest transposition
t1,r occurs at most once in any saturated chain of Sr ), an interior consecutive-value ascent
lemma, and two explicit closed-form two-phase chains CL, CR of exact length 2r  4 forcing
any dominant chain to contain t1,r at least twice. Second (Theorem 3.1), we prove a Uni-
versal Frozen-Background and Gap-Splitting Pattern Inheritance Theorem: for any bad pair
(u0, w0) 2 S2 r and any bounding-box-closed embedding B = fk1 <    < kr g in w 2 Sn
(in particular, all boundary/exterior insertions), the frozen-background lift u  w satisfies
[u, w] = [u0, w0] and Dw u (x) = Dw0 u0 (y) under ym = Pkm+1 −1 c=km xc, unconditionally preserv- ing non-SCNP; moreover, minimal-box 4231-interiors are always 231/312-avoiding (layered).
Third (Theorem 4.1), we refute Shah’s Open Problem 3 completely across five progressively
weaker slide/shift notions: already in S5, 14 of 77 bad pairs have zero exact slides (A = 0),
8 have completely disjoint first and last competing value-swap sets (A = B = C = 0, start-
ing at length 6: 21435  45231), and Shah’s own counterexample 214365  541632 satisfies
A = B = D = 0. Fourth (Theorem 5.1), lifting 21435  45231 yields an explicit infinite all-
n  5 family of length-6 bad pairs with A = B = C = 0, while inserting k frozen exterior values
between positions 3 and 4 of 1324  4231 yields an explicit all-k  1 length-4 Boolean-cube
family u(k)  w(k) in Sk+4 refuting j-shifts for every 1  j  k simultaneously. All core the-
orems are formalized in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true,
13 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python
verifier.
1

Keywords: Postnikov–Stanley polynomials; Bruhat order; single-chain Newton polytope; pat-
tern avoidance; Schubert polynomials; slides; Lean 4 formalization.
1 Introduction
For a Bruhat interval [u, w] in the symmetric group Sn (with strong Bruhat order  and Coxeter
length ℓ(v) = inv(v), [2, 7]), each saturated Bruhat chain C = (u = v0 ⋖ v1 ⋖    ⋖ vℓ = w) with
cover steps vs−1 ⋖ vs = vs−1tis,js (1  is < js  n) defines the chain polynomial mC and the
Postnikov–Stanley (or dual Schubert) polynomial Dw u [5, 1]:
mC (x1, . . . , xn−1) :=
ℓY
s=1
js−1X
c=is
xc, Dw u (x1, . . . , xn−1) := X
C∈[u,w]
mC (x).
Motivated by the saturated Newton polytope (SNP) and M-convexity program in algebraic
combinatorics [4, 3], An, Tung, and Zhang [1] introduced the single-chain Newton polytope
(SCNP) property: Dw u has SCNP if there exists a single saturated chain C 2 [u, w] such that
supp(mC ) = supp(Dw u ) (equivalently, Newt(mC ) = Newt(Dw u )). Call a pair (u, w) (u  w) bad if
Dw u lacks SCNP, and call w bad (respectively u bad) if some u  w (respectively w  u) makes
(u, w) bad.
An, Tung, and Zhang [1, Conjecture 6.2] conjectured that w 2 Sn is bad iff w contains the
pattern 4231 (and dually u is bad iff u contains 1324). In [6], Shah established a window-vector
criterion for SCNP—defining for each window W = [a, b]  [1, n  1] and chain C the missing
count gC (W ) := jfs 2 [ℓ] : [is, js  1] 6 W gj, so that C is dominant iff gC (W )  gC′ (W ) for all
windows W and all chains C′ [6, Lemma 1.1(2)]—and disproved the ‘only if’ direction at n = 6
via 214365  541632 (541632 avoids 4231). However, Shah noted two central open problems
in [6]:
• Open Problem 1 (open:inherit): Prove pattern inheritance of badness; in particular,
even the ‘if’ direction of An–Tung–Zhang’s conjecture (w contains 4231 =) w bad) had
only been verified computationally for n  10.
• Open Problem 3 (open:slides): Are slides general—i.e., does every bad pair admit two
competing minimal-window-vector chains differing by moving the first cover step to the end
(as in 1324  4231, [6, Example 4.2, Lemma 4.2])?
We settle the ‘if’ direction unconditionally for all n  4 (Section 2), prove universal frozen-
background and gap-splitting pattern inheritance for all bounding-box-closed embeddings plus
minimal-box layeredness (Section 3), refute Open Problem 3 completely in S5 and on Shah’s
own counterexample (Section 4), and construct explicit infinite all-n  5 non-slide and all-k  1
arbitrary-shift-obstruction families (Section 5).
2 Unconditional All-n Resolution of the An–Tung–Zhang ‘If’ Di-
rection
We use 1-indexed positions f1, . . . , rg and values f1, . . . , rg in prose (the Lean 4 formalization
uses 0-indexed f0, . . . , r  1g).
Definition 2.1 (Boundary-Window Missing Counts). For a window W = [a, b]  [1, r  1] and
a saturated Bruhat chain C = f(is, js)gℓ s=1 in Sr, define the interior window count
gin C (W ) := 


fs 2 [ℓ] : [is, js  1]  W g 


 = 


fs 2 [ℓ] : a  is and js  b + 1g 


.
Since every cover step (is, js) with [is, js 1]  W contributes the linear factor Pjs−1 c=is xc supported
entirely on variables inside W , no such step can contribute to variables outside W . Specializing
2

to the two complementary boundary windows WR := [2, r  1] (steps not touching position 1)
and WL := [1, r  2] (steps not touching position r) yields the exact maximum degrees of x1 and
xr−1 in mC (x):
max
α∈supp(mC )
α1 =


fs 2 [ℓ] : is = 1g 


 = ℓ  gin C (WR),
max
α∈supp(mC )
αr−1 =


fs 2 [ℓ] : js = rg 


 = ℓ  gin C (WL),
where gin C (WR) = jfs : is  2gj and gin C (WL) = jfs : js  r  1gj match the Lean 4 quantities
gLeftMissing and gRightMissing, respectively.
Consequently, whenever an interval [˜u, ˜w] in Sr admits a chain CL with max α1 = r  1
(equivalently r  1 steps touching position 1) and a chain CR with max αr−1 = r  1 (equivalently
r  1 steps touching position r), any dominant chain C satisfying supp(mC ) = supp(D ˜w ˜u ) must
simultaneously contain at least r  1 steps touching position 1 and at least r  1 steps touching
position r. This yields a completely elementary, self-contained obstruction to SCNP directly from
the definition of mC .
Lemma 2.2 (Universal Cap Lemma and Inclusion–Exclusion Obstruction). Let r  4.
(a) Universal Cap (count_t0last_le_one): In any saturated Bruhat chain σ0 ⋖ σ1 ⋖    ⋖ σℓ
in Sr, the longest transposition t1,r occurs at most once.
(b) Inclusion–Exclusion Obstruction (no_dominant_chain_all_r): No saturated chain C
in Sr of length jCj = 2r  4 can simultaneously have at least r  1 steps touching position 1
and at least r  1 steps touching position r.
Proof. (a) At every upward Bruhat cover σ ⋖ σti,j (1  i < j  r), σ(i) < σ(j); hence σs(1) is
monotonically non-decreasing in s and σs(r) is monotonically non-increasing in s. If t1,r occurs
at step s, then σs(1) < σs(r), so σs+1(1) = σs(r) > σs(1) = σs+1(r). For all s′  s + 1,
σs′ (1)  σs+1(1) > σs+1(r)  σs′ (r), so t1,r can never be an upward cover again.
(b) Every step ti,j (1  i < j  r) satisfies 1i=1 + 1j=r  1i=1∧j=r  1. Summing over all
2r  4 steps of C gives
#fs : is = 1g + #fs : js = rg  jCj + #fs : (is, js) = (1, r)g  (2r  4) + 1 = 2r  3,
using (a). Hence max(#fis = 1g, #fjs = rg) and min(#fis = 1g, #fjs = rg) cannot both be
 r  1 (since (r  1) + (r  1) = 2r  2 > 2r  3).
Theorem 2.3 (Unconditional All-n Resolution of the An–Tung–Zhang ‘If’ Direction). For every
integer n  4:
(a) Every permutation w 2 Sn containing the pattern 4231 admits an explicit u  w in Sn such
that Dw u does not have SCNP.
(b) Dually, every permutation u 2 Sn containing the pattern 1324 admits an explicit w  u in
Sn such that Dw u does not have SCNP.
Proof. By value-reversal symmetry v 7! w0v (which reverses Bruhat intervals [u, w] = [w0w, w0u]
and preserves Dw u , [6, Lemma 2.1]), (b) follows immediately from (a). For (a), pick any occurrence
p1 < p2 < p3 < p4 of 4231 in w (so w(p4) < w(p2) < w(p3) < w(p1)), and let B := fk 2 [p1, p4] :
w(p4)  w(k)  w(p1)g be its bounding-box closure, of size r = jBj  4. Standardizing wjB
yields ˜w 2 Sr with ˜w(1) = r, ˜w(r) = 1, and an interior ascent 2  a < c  r  1 with ˜w(a) < ˜w(c).
By Theorem 3.1 (proved independently in Section 3), it suﬀices to construct ˜u  ˜w in Sr such
that D ˜w ˜u lacks SCNP.
3

Step 1: Consecutive-value ascent (exists_consecutive_ascent). If ˜w−1(t + 1) < ˜w−1(t)
held for all t 2 f2, . . . , r  2g, transitivity would give ˜w−1(y) < ˜w−1(x) for all 2  x < y  r  1,
contradicting a < c for x = ˜w(a) < ˜w(c) = y. Hence there exists b 2 f2, . . . , r  2g with
2  i2 := ˜w−1(b) < ˜w−1(b + 1) =: i3  r  1.
Step 2: Explicit lower permutation and exact length. Define ˜u := ˜w t1,r ti2,i3 , so ˜u(1) = 1,
˜u(r) = r, ˜u(i2) = b + 1, ˜u(i3) = b, and ˜u(j) = ˜w(j) elsewhere. Relative to the interior restriction
˜wj{2,...,r−1}, placing (r, 1) at (1, r) contributes (r  1) + (r  2) = 2r  3 inversions to ˜w versus 0 to
˜u, while swapping the consecutive values (b, b + 1) at i2 < i3 adds exactly +1 inversion to ˜u (every
y /2 fb, b + 1g preserves its relative order with both b and b + 1). Hence ℓ( ˜w)  ℓ(˜u) = 2r  4.
Step 3: Closed-form two-phase witness chains CL, CR (explicit_CL_CR_all_r).
• Left chain CL (r  1 steps touching 1, length 2r  4): Phase 1 (r  1 steps, all touching
position 1): For k = 2, 3, . . . , r in order, swap position 1 (currently holding k  1) with
˜u−1(k) (holding k). Every step swaps consecutive values (k  1, k), hence is a Bruhat cover;
because ˜u−1(2), . . . , ˜u−1(r) are distinct and 6= 1, the resulting permutation vL satisfies vL(1) =
r and vL(j) = ˜u(j)  1 for 2  j  r (so vL(i2) = b, vL(i3) = b  1, vL(r) = r  1).
Phase 2 (r  3 steps, all touching position r and avoiding 1): Walk position r downward
through (r  2, . . . , b + 1, b  1, . . . , 1) (skipping b, already at i2): first swap v−1 L (t) with
r for t = r  2, . . . , b + 1 (consecutive values (t, t + 1)), reaching vM with vM (r) = b + 1
and vM (i3) = b  1; next execute the single jump cover (i3, r) carrying (b  1, b + 1) (valid
because the sole intermediate value b sits at i2 < i3, outside (i3, r)); finally swap with r for
t = b  2, . . . , 1 (consecutive values), arriving identically at ˜w.
• Right chain CR (r  1 steps touching r, length 2r  4): Phase 1 (r  1 steps, all touching
position r): For k = r  1, r  2, . . . , 1 in order, swap ˜u−1(k) with position r (consecutive
values (k, k + 1)), reaching vR(r) = 1 and vR(j) = ˜u(j) + 1 for 1  j  r  1 (so vR(1) = 2,
vR(i2) = b + 2, vR(i3) = b + 1). Phase 2 (r  3 steps, all touching position 1 and avoiding r):
Walk position 1 upward through (3, . . . , b, b + 2, . . . , r) (skipping b + 1, already at i3): swap
consecutively for t = 3, . . . , b, execute the single jump cover (1, i2) carrying (b, b + 2) (valid
because b + 1 sits at i3 > i2, outside (1, i2)), and swap consecutively for t = b + 3, . . . , r,
arriving identically at ˜w.
Since CL attains max α1 = r  1 and CR attains max αr−1 = r  1, any chain C 2 [˜u, ˜w] covering
supp(D ˜w ˜u ) would need at least r 1 steps touching 1 and at least r 1 steps touching r, impossible
by Lemma 2.2(b) (atz_if_direction_all_r).
˜u = ˜w t1,r ti2 ,i3
vL
vL(1) = r
vR
vR(r) = 1
˜w ( ˜w(1) = r, ˜w(r) = 1)
r−1 steps
touching 1
r−3 steps
touching r
(jump (i3, r))
r−1 steps
touching r
r−3 steps
touching 1
(jump (1, i2))
Cap: #{t1,r } ≤ 1
(r−1) + (r−1) > 2r−3
Stretched Boolean cube u(k) ≤ w(k) in Sk+4
pos 1, 2, 3 k frozen values 5, . . . , k+4 pos k+4
t1,3 (span 2)
Competing step t2, k+4 (span k+2)
Upper endpoint jump = k+1 > k =⇒ zero ±j-shifts (∀ 1 ≤ j ≤ k)
Figure 1: Left: Closed-form two-phase witness chains CL, CR in [˜u, ˜w]  Sr of exact length 2r  4
proving Theorem 2.3 for all r  4. Right: Stretched length-4 Boolean-cube family u(k)  w(k)
in Sk+4 (Theorem 5.1(b)), where k frozen exterior values stretch t1,3 $ t2,4 into t1,3 $ t2,k+4,
refuting j-shifts for every 1  j  k simultaneously.
4

3 Universal Frozen-Background Pattern Inheritance and Minimal-
Box Layeredness
Theorem 3.1 (Universal Frozen-Background and Gap-Splitting Inheritance). Let w 2 Sn, and
let B = fk1 < k2 <    < krg  [n] be a bounding-box-closed subset for w: whenever k 2 [k1, kr]
and vmin  w(k)  vmax (where vmin := minj∈B w(j), vmax := maxj∈B w(j)), we have k 2 B. Let
w0 2 Sr be the standardization of (w(k1), . . . , w(kr)). For any u0  w0 in Sr, define u 2 Sn by
freezing u(j) := w(j) for j /2 B and permuting fw(k) : k 2 Bg according to u0. Then:
(a) u  w, and every π 2 [u, w] satisfies π(j) = w(j) for all j /2 B.
(b) Restriction to B is a poset isomorphism [u, w] ∼! [u0, w0] mapping each cover tka,kb to ta,b.
(c) Under the gap-splitting substitution ym := Pkm+1−1 c=km xc (1  m  r  1), every chain
C 2 [u, w] corresponding to C0 2 [u0, w0] satisfies mC (x1, . . . , xn−1) = mC0 (y1, . . . , yr−1)
and Dw u (x) = Dw0 u0 (y).
(d) Badness inheritance (gap_splitting_preserves_non_scnp): If (u0, w0) is bad, then
(u, w) is bad. In particular, for every bad permutation w0 2 Sm, inserting any exte-
rior/boundary element (p, v) (p 2 f1, m + 1g or v 2 f1, m + 1g) preserves badness un-
conditionally.
(e) Minimal-box layered interior: Choosing a 4231-occurrence in w that minimizes the
bounding-box size r = jBj forces the standardized interior π 2 Sr−2 (values f2, . . . , r  1g
at positions f2, . . . , r  1g) to avoid both 231 and 312, hence to be a layered permutation
π = δc1      δct (t  2).
Proof. (a) Any sequence of upward transpositions from u0 to w0 translates to upward transpo-
sitions on B from u to w, so u  w. For j < k1, u(1) = w(1), . . . , u(k1  1) = w(k1  1);
by induction on j = 1, . . . , k1  1, the prefix Bruhat tableau criterion (fu(1), . . . , u(j)gsort 
fπ(1), . . . , π(j)gsort  fw(1), . . . , w(j)gsort) forces π(j) = w(j) for all π 2 [u, w], and symmetri-
cally for all j > kr. For j 2 (k1, kr) n B, bounding-box closure forces w(j) < vmin or w(j) > vmax.
Applying the same prefix/suﬀix criterion to the inverse interval u−1  π−1  w−1 (which agrees
on all y < vmin and y > vmax) forces π−1(y) = w−1(y) for all such y, hence π(j) = w(j) for all
j /2 B.
(b)–(c) Because every j 2 (k1, kr) n B has w(j) /2 [vmin, vmax], it can never lie strictly between
two values in [vmin, vmax], hence never blocks a Bruhat cover between positions in B. Thus covers
in [u, w] biject with covers in [u0, w0], and each cover tka,kb carries factor Pkb−1 c=ka xc = Pb−1 m=a ym,
proving mC (x) = mC0 (y) and Dw u (x) = Dw0 u0 (y).
(d) Specializing xkm 7! zm (1  m  r  1) and xc 7! 0 for all c /2 fk1, . . . , kr−1g maps
ym 7! zm, projecting supp(mC )\fαc = 0 8c /2 fk1, . . . , kr−1gg bijectively onto supp(mC0 ). Hence
any chain C with supp(mC ) = supp(Dw u ) would yield supp(mC0 ) = supp(Dw0 u0 ), contradicting
badness of (u0, w0) (verified strictly zero-axiom in Lean 4: gap_splitting_preserves_non_
scnp). For any boundary insertion (p 2 f1, m + 1g or v 2 f1, m + 1g), the original m indices
form a bounding-box-closed subset B.
(e) If the standardized interior π 2 Sr−2 contained 231 (positions i < j < k with π(k) < π(i) <
π(j)), then positions (1, i, j, k) would form a 4231-occurrence inside [1, k] ⊊ [1, r] of strictly smaller
box size; symmetrically, a 312-occurrence at (i, j, k) yields a 4231-occurrence at (i, j, k, r) inside
[i, r] ⊊ [1, r]. Permutations avoiding f231, 312g are precisely layered permutations.
Remark 3.2 (Honest Scope Boundary for Interior Insertions). Theorem 3.1 settles pattern inher-
itance unconditionally for all bounding-box-closed embeddings (all exterior/boundary insertions)
of any bad pattern, while Theorem 2.3 settles all embeddings (interior and exterior) of 4231 and
1324. General interior insertions (2  p  m and 2  v  m) into the seven non-4231 minimal
5

bad patterns of [6, Table 2] remain open in full generality, though exhaustive computation con-
firms 25/25 lifts of (1324, 4231) in S5 and 49/49 lifts of Shah’s (214365, 541632) in S7 (32 with
∆ℓ = 0, 13 with ∆ℓ = 2, 4 with ∆ℓ = 4; zero failures, Check 3).
4 Complete Negative Resolution of Shah’s Open Problem 3
Shah’s Open Problem 3 (open:slides, [6]) asks whether every bad pair (u, w) admits two compet-
ing minimal-window-vector chains differing by a slide (moving the first cover step to the end, [6,
Lemma 4.2]). To rule out not only literal slides but also weaker reordered or value-swap variants,
we audit five progressively weaker metrics across all pairs (C1, C2) of competing chains belonging
to distinct minimal window vectors:
• A (exact slide): C1[2..ℓ] = C2[1..ℓ  1];
• B (reordered-tail boundary slide): C1[2..ℓ] and C2[1..ℓ  1] have identical step multisets and
the first value swap of C1 equals the last value swap of C2 (vs1(1) = vs2(ℓ));
• C (boundary value-swap match): vs1(1) = vs2(ℓ) (ignoring the remaining steps entirely);
• D (arbitrary-position value-swap slide): step multisets of C1, C2 differ in one element carrying
the same value swap;
• E (1-shift, [6, Lemma 4.1]): step multisets differ in one pair (a1, b1) $ (a2, b2) with
(a1, b1) = (a2  1, b2  1).
Theorem 4.1 (Complete Negative Resolution of Open Problem 3 in S5 and S6). Slides are not
general for non-SCNP Bruhat intervals:
(a) Exhaustive S5 census (77 bad pairs): Exactly 14 of the 77 bad pairs in S5 have zero
exact slides (A = 0), and 8 satisfy the far stronger obstruction A = B = C = 0 (starting at
length 6: 21435  45231, 14235  52431, 13425  53241, and 13254  53412, each having
648 saturated chains and 12 competing chains across 2 minimal window vectors, certified
in Lean 4 as cert_refute_open_problem_3_s5). Moreover, 24 of the 77 bad pairs in S5—
starting at the length-4 Boolean cube 13254  42351 (16 vertices, 24 chains, 4 competing
chains)—have E = 0 (cert_refute_pm1_shift_length4).
(b) Refutation on Shah’s own counterexample (214365  541632 in S6): The interval
[214365, 541632] has 80 elements, 260 covers, 2,688 saturated chains, 81 support monomials
(maximum single chain 73), 6 minimal window vectors, and 22 competing chains, with
A = B = D = 0: not even an arbitrary-position single-value-swap reinsertion connects two
competing chains of different minimal window vectors.
Proof. On 21435  45231, the 12 competing chains partition into 10 chains in the first minimal
window vector (first value swaps f(1, 4), (2, 3), (4, 5)g, last value swaps f(1, 2), (2, 5), (3, 4)g) and
2 chains in the second minimal window vector (first value swaps f(2, 3), (3, 5)g, last value swaps
f(1, 3), (3, 4)g). The first-swap set of each vector is disjoint from the last-swap set of the other,
proving A = B = C = 0 directly (kernel-verified by cert_refute_open_problem_3_s5). The
full S5 census and complete audit of 214365  541632 are verified deterministically in Check 4
and summarized in Table 1.
5 Infinite All-n Non-Slide and All-k Shift-Obstruction Families
Combining Theorem 3.1 with Theorem 4.1 upgrades the finite counterexamples into unconditional
infinite obstruction families across all ranks n  5 and all shift distances k  1.
6

Table 1: Audit of five slide/shift metrics across competing chain pairs of distinct minimal window
vectors (Theorems 4.1–5.1, Check 4 & Check 6).
Metric / Structure 1324  4231 (S4) 21435  45231 (S5) 13254  42351 (S5) 214365  541632 (S6) u(k)  w(k) (Sk+4)
Chains / # min. g-vec / # comp. 24 / 2 / 4 648 / 2 / 12 24 / 2 / 4 2,688 / 6 / 22 24 / 2 / 4
A (exact slide) 2 0 2 0 2
B (reordered-tail slide) 2 0 2 0 2
C (boundary value-swap) 4 0 4 16 4
D (any-pos val-swap slide) 4 20 4 0 4
Ej (j-shift, 1  j  k) 4 (j = 1) 40 (j = 1) 0 (j = 1) 154 (j = 1) 0 (8 1  j  k)
Theorem 5.1 (Infinite All-n  5 Non-Slide and All-k  1 Shift-Obstruction Families).
(a) Infinite all-n  5 non-slide family (A = B = C = 0): For every integer n  5, the
length-6 pair
un := (2, 1, 4, 3, 5, 6, . . . , n)  (4, 5, 2, 3, 1, 6, . . . , n) =: wn in Sn
is a bad pair with exact poset [un, wn] = [21435, 45231] (648 saturated chains, 2 minimal
window vectors, 12 competing chains) satisfying A = B = C = 0 (zero exact slides, zero
reordered-tail slides, and zero boundary value-swap matches).
(b) All-k  1 arbitrary-shift-obstruction family (Ej = 0 for every 1  j  k): For every
integer k  1, inserting k frozen exterior values 5, . . . , k + 4 between positions 3 and 4 of
1324  4231 produces the length-4 Boolean-cube bad pair
u(k) := (1, 3, 2, 5, . . . , k + 4, 4)  (4, 2, 3, 5, . . . , k + 4, 1) =: w(k) in Sk+4,
which has exact poset [u(k), w(k)] = [1324, 4231] (16 vertices, 32 covers, 24 chains, 2 minimal
window vectors, 4 competing chains) and zero competing j-shifts for every 1  j  k
simultaneously (Figure 1, right).
Proof. (a) The subset B = f1, 2, 3, 4, 5g  [n] is bounding-box-closed for wn with values f1, 2, 3, 4, 5g
and consecutive indices km = m (1  m  5). By Theorem 3.1(a)–(d), [un, wn] = [21435, 45231]
preserves every cover’s position pair (i, j) and value swap verbatim; since no cover touches
f6, . . . , ng, every window W  [1, n  1] restricts on [un, wn] to W \ [1, 4], so the minimal window
vectors and competing chains biject identically with [21435, 45231], preserving A = B = C = 0
for all n  5 (kernel-certified at n = 6 in cert_s6_exterior_lift_non_slide and verified for
n = 5..8 in Check 6).
(b) In w(k), the four indices B = f1, 2, 3, k+4g have values f1, 2, 3, 4g, whereas all intermediate
positions j 2 f4, . . . , k + 3g hold values w(k)(j) = j + 1 2 f5, . . . , k + 4g > 4 = vmax. Hence
B is bounding-box-closed with standardization (1324, 4231). By Theorem 3.1(a)–(d), (u(k), w(k))
is bad with [u(k), w(k)] = [1324, 4231], mapping covers ta,b on f1, 2, 3, 4g to tka,kb on f1, 2, 3, k +
4g. Under this bijection, the unique competing single-step multiset difference t1,3 $ t2,4 of
[1324, 4231] maps identically to t1,3 $ t2,k+4 (in 0-indexed notation (0, 2) $ (1, k + 3)). Because
b2  b1 = (k + 3)  2 = k + 1 > k while a2  a1 = 1, no j 2 f1, . . . , kg can satisfy (a2, b2) =
(a1  j, b1  j) (arbitrary_k_shift_obstruction_all_k; also certified end-to-end in Lean 4 for
k = 2, 3 via cert_k2_k3_stretched_cubes and in Python for k = 1..6).
6 Machine Verification in Lean 4.36.0 and Exact Pure-Z Python
All algebraic, poset, and combinatorial claims are verified independently by two deterministic
artifacts:
(1) Standalone zero-dependency Lean 4.36.0 (lean/ScnpPatternSlidesSharp.lean):
Compiles cleanly under lean -DwarningAsError=true with exit code 0, zero sorry, zero
7

Classical.choice, and zero custom axioms across all 13 exported theorems (Table 2), in-
cluding the all-r  4 formal proof atz_if_direction_all_r, the strictly zero-axiom gap_
splitting_preserves_non_scnp, the all-k  1 arbitrary_k_shift_obstruction_all_k,
and kernel-decided certificates for S4, S5, S6, S7.
(2) AST-audited zero-float Python verifier (src/verify_scnp_pattern_slides_
sharp.py): Pure Python standard library with automated AST audit confirming float_
consts = 0, float_calls = 0, and div_ops = 0. Running pytest tests/test_scnp_
pattern_slides_sharp.py passes 4/4 tests and seals all six verification suites into data/
scnp_pattern_slides_sharp_certs.json with canonical SHA-256 digest
4628621b02aa8c57ba05c414fe3066c16806c0f50a09c78656a63dc983e6c1b8.
Table 2: Summary of the 13 machine-checked theorems in lean/ScnpPatternSlidesSharp.lean
(lean -DwarningAsError=true, exit 0, zero sorry, zero Classical.choice).
Lean Theorem Identifier Mathematical Statement Certified Axioms Used
count_t0last_le_one Longest transposition t1,r occurs  1 time in any chain of Sr [propext, Quot.sound]
no_dominant_chain_all_r No length-(2r4) chain has  r1 steps touching both 1 and r [propext, Quot.sound]
exists_consecutive_ascent Interior ascent in (r, mid, 1) forces consecutive-value ascent (b, b+1) [propext, Quot.sound]
explicit_CL_CR_all_r Closed-form chains CL, CR in [˜u, ˜w] (8r  4) [propext, Quot.sound]
atz_if_direction_all_r Unconditional all-r  4 An–Tung–Zhang ‘if’ direction (4231) [propext, Quot.sound]
gap_splitting_preserves_non_scnp Gap-splitting specialization preserves non-SCNP unconditionally None (0 axioms)
cert_1324_4231_baseline Baseline [1324, 4231]: 24 chains, 4 comp., slides & 1-shifts [propext]
cert_refute_open_problem_3_s5 [21435, 45231]: 648 chains, 12 comp., A = B = C = 0 [propext]
cert_refute_pm1_shift_length4 [13254, 42351]: 24 chains, 4 comp., E = 0 [propext]
cert_shah_thm1_witnesses [214365, 541632] avoids 4231 + explicit competing chains X, Y [propext]
arbitrary_k_shift_obstruction_all_k All-k  1 span jump k and zero j-shifts (8 1  j  k) [propext, Quot.sound]
cert_k2_k3_stretched_cubes Kernel check of k = 2 (S6) and k = 3 (S7) stretched cubes [propext]
cert_s6_exterior_lift_non_slide Exterior lift [214356, 452316] in S6: 648 chains, A = B = C = 0 [propext]
7 Open Frontier
Two sharp open questions remain beyond Theorems 2.3–5.1:
(i) Interior pattern inheritance for non-4231 minimal bad patterns: Extending The-
orem 3.1 to arbitrary interior insertions into the seven non-4231 minimal patterns of [6,
Table 2] (e.g. 541632, where all 49/49 lifts into S7 are bad in Check 3).
(ii) Universal structural mechanism replacing slides: Since neither exact slides (A),
boundary value-swap matches (C), arbitrary-position value-swap slides (D), nor bounded
k-shifts (Ek) are general, identifying a canonical poset-theoretic certificate characterizing
all non-SCNP intervals [u, w] remains open.
References
[1] Serena An, Katherine Tung, and Yuchong Zhang. Newton polytopes of dual Schubert poly-
nomials. Algebraic Combinatorics, 8(6), 2025. arXiv:2411.16654.
[2] Anders Björner and Francesco Brenti. Combinatorics of Coxeter Groups, volume 231 of
Graduate Texts in Mathematics. Springer, New York, 2005.
[3] Alex Fink, Karola Mészáros, and Avery St. Dizier. Schubert polynomials as integer point
transforms of generalized permutahedra. Advances in Mathematics, 332:465–475, 2018.
[4] Cara Monical, Neriman Tokcan, and Alexander Yong. Newton polytopes in algebraic combi-
natorics. Selecta Mathematica, 25(5):Article 66, 2019.
8

[5] Alexander Postnikov. Permutohedra, associahedra, and beyond. International Mathematics
Research Notices, 2009(6):1026–1106, 2009.
[6] Kian C. Shah. A counterexample to the conjecture on single-chain Newton polytopes of
Postnikov–Stanley polynomials. arXiv:2611.37903v1 [math.CO], 2026.
[7] Richard P. Stanley. Enumerative Combinatorics, Volume 1. Cambridge University Press,
Cambridge, 2nd edition, 2012.
9

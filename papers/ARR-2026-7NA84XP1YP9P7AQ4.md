# Boundary Collision Laws, Unconditional All-k Cohen-Macaulay Stabilization, and Sharp 5-Element Diameter Thresholds for Sumset Gap-Mass Undershoot

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7NA84XP1YP9P7AQ4/](https://airr.science/papers/ARR-2026-7NA84XP1YP9P7AQ4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7NA84XP1YP9P7AQ4/ARR-2026-7NA84XP1YP9P7AQ4-v1.pdf](https://airr.science/papers/ARR-2026-7NA84XP1YP9P7AQ4/ARR-2026-7NA84XP1YP9P7AQ4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7NA84XP1YP9P7AQ4` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Combinatorics
- **Keywords:** sumsets, numerical semigroups, Cohen-Macaulay, gap-run weight, strict undershoot, boundary collision laws, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.55/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731841](https://doi.org/10.5281/zenodo.24731841) · **ARK:** [ark:/77985/a1arr20267na84xp1yp9p7aq4.v1](https://n2t.net/ark:/77985/a1arr20267na84xp1yp9p7aq4.v1)

## How to Cite

> Lluis Eriksson (2026). Boundary Collision Laws, Unconditional All-k Cohen-Macaulay Stabilization, and Sharp 5-Element Diameter Thresholds for Sumset Gap-Mass Undershoot. AIRR.SCIENCE, ARR-2026-7NA84XP1YP9P7AQ4 (v1). https://airr.science/papers/ARR-2026-7NA84XP1YP9P7AQ4/ https://doi.org/10.5281/zenodo.24731841

```bibtex
@article{arr_2026_7na84xp1yp9p7aq4,
  author  = {Lluis Eriksson},
  title   = {{Boundary Collision Laws, Unconditional All-k Cohen-Macaulay Stabilization, and Sharp 5-Element Diameter Thresholds for Sumset Gap-Mass Undershoot}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7NA84XP1YP9P7AQ4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7NA84XP1YP9P7AQ4/},
  doi     = {10.5281/zenodo.24731841},
}
```

## Abstract

We analyze sumset gap-mass overshoot and strict undershoot for non-Cohen-Macaulay finite subsets A_0 of N (Chaudhary and Khandelwal, arXiv:2611.33046v1, Open Problem 3). We establish exact boundary collision laws for Tot(I_h) - M at hd = c_1 + c_2 - 1, -2, and -3 (yielding a universal CM overshoot trigger witnessed by {0,2,5,6,9} and sharp bound (tau - 1)d <= c_1 + c_2 - 2), a zero-axiom Universal One-Hole Removal theorem (tau = 2), and a constructive coprime exchange-descent proof that B_k = 2{0, k, k+1, 2k+1} is Cohen-Macaulay for all k >= 1 and h >= 1, giving a fixed-size-8 family A_k^strict with sharp transition k = 3 -> 4, zero overshoot for all k >= 4 and h >= 1, and unbounded cubic strict deficit (k^3 - 6k^2 + 11k - 9)/3. We further embed Bermejo-Gimenez's {0,5,9,11,20} into an infinite 5-element non-CM family A_{2r+1} at the knife-edge boundary (r+1)d = c_1 + c_2 - 2 (with unique failing level and zero overshoot verified for r = 2..7), and exhaustively classify all coprime 5-element sets through d <= 28, establishing all three sharp minimum diameters d_min^{non-over}(5) = 20, d_min^{strict-some}(5) = 24, and d_min^{strict-all}(5) = 28. All 9 headline theorems are formalized in standalone zero-import, zero-Classical.choice Lean 4.36.0 (1103 lines, 3 zero-axiom theorems) alongside an AST-audited zero-float Python suite (4/4 pytest).

## Full Text

Boundary Collision Laws, Universal One-Hole
Removal (τ = 2), Unconditional All-k Cubic
Strict-Undershoot Families, an Infinite 5-Element
Non-CM Family, and Sharp Diameter Thresholds
(dmin = 20, 24, 28) for h-Fold Sumsets
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 1, 2026
Abstract
Chaudhary and Khandelwal (arXiv:2611.33046v1) studied the triangular gap-run weight
Tot(hA0) of h-fold sumsets relative to the asymptotic semigroup mass M = M(S1) + M(S2)
and posed Open Problem 3: which non-Cohen–Macaulay sets A0  N with jA0j  5
overshoot their mass? Addressing this problem structurally, we establish five exact theorems:
(1) Exact Boundary Collision Laws: for arbitrary A0 with conductors c1, c2 > 0 and
terminal gap-run lengths L1, L2  1, the ideal sumset Ih satisfies Tot(Ih)  M = L1L2  1 at
hd = c1 + c2  1 (sharpening Proposition 5.2 of [2] and yielding a universal Cohen–Macaulay
overshoot trigger when d j (c1 + c2  1), witnessed minimally by f0, 2, 5, 6, 9g with c1 = 4, c2 =
6, Tot = 7 > 6 = M), Tot(Ih)  M = (L1  1)(L2  1)  1 at hd = c1 + c2  2 (characterizing
exact non-overshoot by L1 = 1_L2 = 1 with a single isolated missing sum), and Tot(Ih)M =
(L′ 1 + 1)(L′ 2 + 1) + L′ 1 + L′ 2  1 at hd = c1 + c2  3 when L1 = L2 = 1; (2) Universal One-
Hole Removal (τ = 2): for arbitrary A  B  A [ fxg on N, x + B  2A forces hA = hB
for all h  2; (3) Unconditional All-k, All-h Fixed-Size-8 Cubic Strict-Undershoot
Family: for Astrict k = 2f0, k, k + 1, 2k + 1g n f2k + 1g (k  3), we prove unconditionally for all
k  1, h  1 that Bk = 2f0, k, k + 1, 2k + 1g is Cohen–Macaulay via a constructive coprime
exchange descent, yielding hAstrict k = Ih(Astrict k ) for all h  2, a sharp phase transition at
k = 3 (overshoot +1) vs. k  4 (zero overshoot across all h  1), and unbounded cubic strict
deficit M  Tot(Astrict k ) = (k3  6k2 + 11k  9)/3 ! 1; (4) Infinite 5-Element Non-CM
Family at the Knife-Edge Boundary: for Am = f0, m, 2m  1, 2m + 1, 4mg (generalizing
Bermejo–Gimenez’s f0, 5, 9, 11, 20g), odd m = 2r + 1  5 are non-CM for all r  2 with
exact isolated missing sum zr = 4r2 + 3r + 2 2 Ir+1 n (r + 1)A2r+1, boundary equation
(r + 1)(8r + 4) = c1(r) + c2(r)  2, isolated terminal gaps ci(r)  1 /2 Si, ci(r)  2 2 Si, and
cubic mass 3M(r) = r(8r2 + 30r + 19) (with unique failing level and zero overshoot verified
for r = 2 . . . 7); (5) Exact Exhaustive 5-Element Diameter Thresholds through d 
28: we establish all three sharp minimum diameters for non-overshooting non-CM 5-sets:
dnon-over min (5) = 20 (exact 4 sets), dstrict-some min (5) = 24 (f0, 6, 13, 14, 24g and reflection, deficit 5 at
h = 2), and dstrict-all min (5) = 28 (zero sets for d  27, and exact 4 sets at d = 28: f0, 2, 5, 9, 28g,
f0, 7, 15, 16, 28g, and reflections, strictly undershooting at every failing level). All 9 headline
theorems compile in standalone zero-Classical.choice Lean 4.36.0 (0 sorry, 0 warnings,
including 3 literally zero-axiom theorems) alongside an AST-audited zero-float Python verifier
(pytest 4/4).
Keywords: h-fold sumsets, numerical semigroups, Cohen–Macaulay property, sumset under-
shoot, boundary collisions, Bermejo–Gimenez sets, Lean 4 formalization.
MSC 2020: 11B13, 20M14, 13H10, 05A17, 68V15.
1
AIRR:ARR-2026-7NA84XP1YP9P7AQ4 v1 [math.NT] 01 Dec 2026

1 Introduction and Preliminaries
Let A0  N be a finite set with min A0 = 0, max A0 = d > 0, and gcd(A0) = 1, and let
hA0 = fa1 +    + ah : ai 2 A0g denote its h-fold sumset [4]. Associate to A0 its left and right
numerical semigroups S1 = hA0i and S2 = hd  A0i, with conductors c1, c2 2 N (the smallest
integers such that [ci, 1)  Si). Writing tri(n) := (n+1 2 ) = n(n + 1)/2, the total gap-run weight
Tot(X) of a finite subset X  [0, N ] containing 0 and N is the sum of tri(ℓ) over all maximal
contiguous runs of missing integers (length ℓ) in [0, N ] n X. Similarly, M(Si) := ∑ r tri(ℓr) sums
over all maximal gap runs of Si in [0, ci  1], and the asymptotic mass is M := M(S1) + M(S2).
At level h  1, the ideal sumset is Ih := fn 2 [0, hd] : n 2 S1 and hd  n 2 S2g  hA0, the
failing set is Fh := Ih n hA0, and the stabilization threshold is τ (A0) := maxfh  1 : Fh 6= ;g + 1
(with τ (A0) = 0 if Fh = ; for all h  1, which characterizes the arithmetic Cohen–Macaulay
property of the monomial curve K[ta : a 2 A0] [1]). By Nathanson’s structure theorem [4],
Tot(hA0) = M for all suﬀiciently large h. A set A0 overshoots its mass if Tot(hA0) > M for
some h  1.
Recently, Chaudhary and Khandelwal [2] analyzed the overshoot/undershoot behavior of
Tot(hA0) relative to M, proved (Proposition 5.2) that non-CM sets with large stabilization
thresholds tend to overshoot, and posed Open Problem 3 (§8 of [2]):
Which non-Cohen–Macaulay sets with five or more elements overshoot their mass?
We resolve this problem structurally across Sections 2–4: exact boundary collision laws explain
when non-overshoot is forced to fail or achieve tight equality (Theorem 2.1); One-Hole Removal
plus an unconditional all-k Cohen–Macaulay proof for Bk constructs fixed-size-8 non-CM sets
with zero overshoot and unbounded cubic strict deficit Θ(k3) ! 1 (Theorems 3.1 and 3.2);
an infinite 5-element non-CM family generalizes Bermejo–Gimenez’s f0, 5, 9, 11, 20g at the exact
boundary hd = c1 + c2  2 (Theorem 4.1); and an exhaustive classification through d  28 pins
down all three sharp 5-element minimum diameters dmin = 20, 24, 28 (Theorem 4.2).
2 Exact Boundary Collision Laws and Universal CM Overshoot
Trigger
When hd  c1 + c2, the left gap region [0, c1  1] and right gap region [hd  c2 + 1, hd] are disjoint
and separated by at least one element of Ih, so Tot(Ih) = M. As hd drops below c1 + c2, the
terminal gap runs of S1 (of length L1  1, ending at c1  1) and S2 (of length L2  1, ending at
c2  1) collide and merge.
Theorem 2.1 (Exact Boundary Collision Laws). Let A0  N have conductors c1, c2 > 0 with
terminal gap-run lengths L1, L2  1.
(i) Collision at hd = c1+c21: The two terminal gap runs touch directly without an intervening
element of Ih, merging into a single run of length L1 + L2:
Tot(Ih)  M = tri(L1 + L2)  tri(L1)  tri(L2) = L1L2  1. (1)
Consequences: (a) every set A0 (even Cohen–Macaulay) with c1, c2 > 0 and d j (c1 + c2  1)
strictly overshoots at h = (c1 + c2  1)/d by at least L1L2  1 (minimal CM trigger witness:
f0, 2, 5, 6, 9g with τ = 0, c1 = 4, c2 = 6, L1 = L2 = 1, 9 = c1 + c2  1, Tot(A0) =
7 = 6 + 1 > M; by contrast, the 4-element CM set f0, 2, 8, 11g has c1 = 10, c2 = 20 and
overshoots via a deeper collision Tot(A0) = 19 > 18 = M); (b) every non-CM set with
c1, c2 > 0 and (τ  1)d  c1 + c2  1 must overshoot (at h = τ  1 if (τ  1)d  c1 + c2,
where Tot(hA0)  Tot(Ih) + 1 = M + 1, or by (1) if (τ  1)d = c1 + c2  1), showing the
non-overshoot bound (τ  1)d  c1 + c2  2 is sharp.
2

(ii) Collision at hd = c1 + c2  2: The terminal gap runs overlap at one integer, forming a
merged run of length L1 + L2  1:
Tot(Ih)  M = tri(L1 + L2  1)  tri(L1)  tri(L2) = (L1  1)(L2  1)  1. (2)
Consequently, at a failing level h with hd = c1 + c2  2, Tot(hA0)  M holds if and only if
(L1 = 1 _ L2 = 1) and Fh = fzg is a single isolated missing sum (z  1, z + 1 2 hA0  Ih),
in which case Tot(hA0) = M with exact equality.
(iii) Collision at hd = c1 + c2  3 with L1 = L2 = 1: If the gap runs immediately preceding
c1  2 2 S1 and c2  2 2 S2 have lengths L′ 1, L′ 2  0, then c1  2 collides with the terminal
gap of S2 and c2  2 with the terminal gap of S1, merging both preceding runs with the two
overlaps into a single run of length L′ 1 + L′ 2 + 2:
Tot(Ih)M = tri(L′ 1 +L′ 2 +2)tri(L′ 1)tri(L′ 2)2 = (L′ 1 +1)(L′ 2 +1)+L′ 1 +L′ 2  1. (3)
All three triangular merge identities (plus the isolated-missing-sum increment ∆ Tot = 1) are for-
malized in SumsetUndershootNonCMSharp.lean (boundary_collision_minus_one_and_two).
Proof. Each identity follows immediately from tri(a + b)  tri(a)  tri(b) = ab. At hd = c1 + c2  1,
c1  1 is followed immediately by c1 = hd  (c2  1) /2 Ih, so the gap runs [c1  L1, c1  1] and
[c1, c1 + L2  1] concatenate to length L1 + L2. At hd = c1 + c2  2, c1  1 = hd  (c2  1)
is shared by both terminal runs, giving length L1 + L2  1; removing any nonempty failing set
Fh  Ih increases Tot by at least jFhj  1, with +1 attained if and only if Fh = fzg is a single
isolated point (a non-isolated gap of length ℓ  1 grows by tri(ℓ + 1)  tri(ℓ) = ℓ + 1  2). At
hd = c1 + c2  3 with L1 = L2 = 1, c1  2 = hd  (c2  1) /2 Ih and c1  1 = hd  (c2  2) /2 Ih,
merging the left preceding run (L′ 1), fc1  2, c1  1g, and the right preceding run (L′ 2) into a run
of length L′ 1 + L′ 2 + 2.
3 Universal One-Hole Removal (τ = 2) and Unconditional All-k
Cubic Strict-Undershoot Family
To construct non-CM sets with unbounded strict undershoot and zero overshoot across all h  1,
we first establish a general zero-axiom stabilization mechanism.
Theorem 3.1 (Universal One-Hole Removal Theorem, τ = 2). Let A, B : N ! Prop and x 2 N
satisfy A  B  A [ fxg and x + B  2A. Then hA = hB for every integer h  2 (one_hole_
removal_stabilizes_at_two in Lean 4, zero axioms). In particular, if B is Cohen–Macaulay
with x 2 B n f0, dg satisfying x 2 hAi, d  x 2 hd  Ai, and x + B  2A, then A = B n fxg is
non-CM with τ (A) = 2, F1(A) = fxg, and hA = hB = Ih(A) for all h  2.
Proof. Since A  B, hA  hB for all h. For hB  hA (h  2): at h = 2, any b1 + b2 2 2B
either has b1, b2 2 A (so b1 + b2 2 2A) or at least one equals x, in which case x + B  2A applies
directly. Inductively, for h + 1  3, write n = u + b with u 2 hB = hA and b 2 B: if b 2 A then
n 2 (h + 1)A; if b = x, write u = u′ + a with u′ 2 (h  1)A and a 2 A  B, so x + a 2 2A and
n = u′ + (x + a) 2 (h + 1)A.
Applying Theorem 3.1 to the symmetric 9-element set Bk := 2f0, k, k + 1, 2k + 1g = fak +
b(k + 1) : 0  a, b  2g and puncturing its midpoint x = 2k + 1 yields a fixed-size-8 family whose
Cohen–Macaulay stabilization we prove unconditionally for all k and all h:
Theorem 3.2 (Unconditional All-k, All-h Fixed-Size-8 Cubic Strict-Undershoot Family). For
every integer k  3, define the symmetric 8-element set
Astrict k := Bk n f2k + 1g = f0, k, k + 1, 2k, 2k + 2, 3k + 1, 3k + 2, 4k + 2g.
3

(i) Unconditional All-k, All-h Cohen–Macaulay Theorem for Bk: For every k  1 and
every h  1, hBk = fak + b(k + 1) : 0  a, b  2hg = Ih(Bk) with S1 = S2 = hk, k + 1i; hence
Bk is unconditionally Cohen–Macaulay (b_k_cohen_macaulay_all_k_all_h in Lean 4).
(ii) Exact τ = 2 Stabilization: For every k  3, 2k + 1 /2 Astrict k and (2k + 1) + Bk  2Astrict k
hold identically via 9 explicit sums; hence F1(Astrict k ) = f2k +1g, τ (Astrict k ) = 2, and hAstrict k =
hBk = Ih(Astrict k ) for all h  2 (strict_family_nine_sum_inclusion_all_k).
(iii) Sharp Phase Transition & Unbounded Cubic Deficit: For every k  3, c1 = c2 =
k(k  1), M = 2
(k+1
3
)
= (k  1)k(k + 1)/3, and Tot(hAstrict k ) = Tot(hBk) = 2 (k+1 3 ) 
2
(max(0,k+1−2h)
3
)
 M for all h  2. At h = 1:
Tot(Astrict k ) = 2k2  4k + 3,
M  Tot(Astrict k ) = k3  6k2 + 11k  9 3 = (k  4)3 + 6(k  4)2 + 11(k  4) + 3 3 . (4)
Thus k = 3 overshoots by +1 (Tot = 9 > 8 = M), whereas for every k  4, Astrict k never
overshoots at any level h  1 and strictly undershoots at its unique failing level by Θ(k3) ! 1
(strict_family_exact_tot_and_cubic_deficit_all_k).
Proof. We give the constructive proof of (i), which closes the formalization gap for all k, h. First,
Bk = fak + b(k + 1) : 0  a, b  2g, and induction on h (splitting a = min(a, 2h) + (a  min(a, 2h))
and similarly for b) yields hBk = fak + b(k + 1) : 0  a, b  2hg. The inclusion hBk  Ih(Bk) is
immediate via a′ = 2ha, b′ = 2hb. Conversely, suppose n = ak +b(k +1) and 2h(2k +1)n =
a′k + b′(k + 1) with a, b, a′, b′  0, so (a + a′)k + (b + b′)(k + 1) = mk + m(k + 1) where m := 2h.
We induct on D = ja + a′  mj:
• If a + a′ = m, then b + b′ = m, so a  m and b  m, proving n 2 hBk.
• If a+a′ > m, then b+b′ < m and (a+a′ m)k = (mbb′)(k +1). Writing p = a+a′ m  1
and q = mbb′  1, we have (pq)k = q, so pq  1, whence q  k and p = q+(pq)  k+1.
Thus m  q  k and a + a′ = m + p  2k + 1, forcing either a  k + 1 or a′  k + 1. Shifting
(a, b) 7! (a  (k + 1), b + k) (or symmetrically for (a′, b′)) preserves both sums and decreases
D by k + 1.
• If a+a′ < m, symmetrically p = maa′  k +1 and q = b+b′ m  k, giving b+b′  2k +1,
so either b  k or b′  k, and shifting (a, b) 7! (a + k + 1, b  k) (or on (a′, b′)) decreases D by
k + 1.
For (ii), the 9 absorption sums (2k + 1) + b 2 2Astrict k are k + (k + 1), (k + 1) + 2k, k + (2k +
2), k + (3k + 1), 2k + (2k + 2), (k + 1) + (3k + 2), 2k + (3k + 2), (2k + 2) + (3k + 1), and
(2k + 1) + (4k + 2) = (3k + 1) + (3k + 2). For (iii), the gaps of S = hk, k + 1i consist of runs
of lengths k  1, k  2, . . . , 1 inside the k  1 blocks [jk, (j + 1)k  1] (0  j  k  2), giving
M = 2 ∑k−1 r=1 tri(r) = 2 (k+1 3 ) . Since hBk = fak + b(k + 1) : 0  a, b  2hg covers [jk, j(k + 1)] for
0  j  2h and symmetrically on the right, its gap runs have lengths k1, k2, . . . , max(1, k2h)
on each side (meeting without merging in the middle since 2h(2k + 1)  (2h)k + (2h)(k + 1)),
yielding Tot(hBk) = 2
(k+1
3
)
2
(max(0,k+1−2h)
3
)
 M for every h  1. At h = 1, the 7 gaps of Astrict k
have lengths k1, 0, k2, 1, k2, 0, k1, summing to 2 tri(k1)+2 tri(k2)+tri(1) = 2k2 4k+3,
giving (4).
4 Infinite 5-Element Non-CM Family A2r+1 and Sharp Exhaustive
Thresholds (d  28)
Bermejo and Gimenez [1] introduced f0, 5, 9, 11, 20g as a canonical non-CM 5-element set. We
embed it as the r = 2 member of an infinite one-parameter family realizing the exact knife-edge
boundary hd = c1 + c2  2 of Theorem 2.1(ii):
4

(a) Exact Boundary Collision Laws for Ih (Thm. 2.1)
hd = c1 + c2 − 1
Tot(Ih) − M = L1L2 ≥ 1
Forced overshoot
CM trigger:
{0, 2, 5, 6, 9} (7 > 6)
hd = c1 + c2 − 2 (Knife-Edge)
Tot(Ih) − M = (L1−1)(L2−1) − 1
Non-overshoot ⇐⇒
(L1=1 ∨ L2=1)
& isolated Fh = {z} (Tot = M)
hd = c1 + c2 − 3 (L1=L2=1)
Tot(Ih) − M = (L′ 1+1)(L′ 2+1)
+ L′ 1 + L′ 2 ≥ 1
Again forces overshoot
(b) Sharp 5-Element Minimum Diameters (d = 20, 24, 28; Thm. 4.2) & Size-8 Cubic Family (Thm. 3.2)
dnon-over min (5) = 20
d ≤ 19: 0 sets; d = 20: 4 sets
{0, 5, 9, 11, 20} (r = 2 in A2r+1)
& {0, 3, 9, 11, 20} (Tot = M)
dstrict-some min = 24, dstrict-all min = 28
d = 24: {0, 6, 13, 14, 24}
(114 < 119)
d ≤ 27: 0 strict-every-level
d = 28: {0, 2, 5, 9, 28},
{0, 7, 15, 16, 28}
Size-8 Family Astrict k (k ≥ 4)
Bk CM ∀k, h (Lean 4 Thm. 8)
τ = 2, zero overshoot ∀h ≥ 1
Deficit k3 −6k2 +11k−9 3 → ∞
Figure 1: (a) Exact boundary collision laws governing Tot(Ih)  M as hd crosses c1 + c2 
1, 2, 3. (b) Complete progression from the sharp 5-element minimum diameters (d = 20
boundary equality, d = 24 first strict-some, d = 28 first strict-every-level) to the unconditional
all-k size-8 cubic strict-undershoot family Astrict k .
Theorem 4.1 (Infinite 5-Element Non-CM Family Am = f0, m, 2m  1, 2m + 1, 4mg). For every
integer r  2, let m = 2r + 1 and A2r+1 := f0, 2r + 1, 4r + 1, 4r + 3, 8r + 4g (d = 8r + 4). Then:
(i) Exact Missing Sum and Isolated Neighbors: Setting zr := 4r2 + 3r + 2, we have
zr 2 Ir+1 n (r + 1)A2r+1 while zr  1, zr + 1 2 (r + 1)A2r+1 (five_element_family_missing_
sum_all_r in Lean 4). Hence A2r+1 is non-CM for every r  2.
(ii) Exact Boundary Equation, Terminal Gap Non-Membership, and Cubic Mass
Identity: Defining c1(r) := 4r2 + r and c2(r) := 4r2 + 11r + 6, for every r  2 we prove
unconditionally in Lean 4 (five_element_family_boundary_and_mass_all_r) that
(r + 1)(8r + 4) = c1(r) + c2(r)  2,
c1(r)  1 /2 S1, c1(r)  2 2 S1, c2(r)  1 /2 S2, c2(r)  2 2 S2,
and 3 ∑2r j=0 tri(j)+(4r3 +24r2 +17r) = r(8r2 +30r +19). Direct exact semigroup computation
for r = 2 . . . 7 confirms that c1(r), c2(r) are the exact conductors (with L1 = L2 = 1) and
3M(r) = r(8r2 + 30r + 19).
(iii) Parity Contrast and Verified Zero-Overshoot Range: At m = 3 (f0, 3, 5, 7, 12g),
A3 is non-CM (τ = 4) and overshoots; for even m 2 f4, 6, 8, 10, 12, 14g, Am is Cohen–
Macaulay (τ = 0); and for odd m 2 f5, 7, 9, 11, 13, 15g (r = 2 . . . 7), exact computation
confirms Fr+1 = fzrg is the unique failing level, Tot((r + 1)A2r+1) = M(r), and A2r+1 never
overshoots at any level h  1.
Proof. For (i), recall S1 = h2r + 1, 4r + 1, 4r + 3, 8r + 4i and S2 = h4r + 1, 4r + 3, 6r + 3, 8r + 4i.
Direct algebraic identities verify
zr = 3(2r + 1) + (r  1)(4r + 1) 2 S1,
(r + 1)(8r + 4)  zr = (r + 2)(4r + 1) 2 S2,
zr  1 = r(4r + 1) + (2r + 1) 2 (r + 1)A2r+1,
zr + 1 = (8r + 4) + (r  2)(4r + 1) + (2r + 1) + 0 2 (r + 1)A2r+1,
so zr 2 Ir+1 and zr  1 2 (r + 1)A2r+1. Non-membership zr /2 (r + 1)A2r+1 follows by el-
ementary residue and linear-bound analysis on (a0, a1, a2, a3, a4) with ∑ ai = r + 1 (formal-
ized unconditionally for all r  2 in five_element_family_missing_sum_all_r). For (ii),
5

(r + 1)(8r + 4) + 2 = 8r2 + 12r + 6 = c1(r) + c2(r), c1(r)  2 = (2r + 1) + (r  1)(4r + 3) 2 S1,
and c2(r)  2 = (r + 1)(4r + 3) + (4r + 1) 2 S2, while c1(r)  1 /2 S1, c2(r)  1 /2 S2, and the exact
cubic mass identity 3M(r) = 3 ∑2r j=0 tri(j) + (4r3 + 24r2 + 17r) = r(8r2 + 30r + 19) are proved
unconditionally in five_element_family_boundary_and_mass_all_r. Part (iii) is certified by
the exact-integer verifier in Section 5.
Finally, an exhaustive exact-integer classification of all coprime 5-element sets through d  28
(fixing a boundary-endpoint omission in earlier searches and resolving the existence of strictly
undershooting non-overshooting non-CM 5-sets) establishes all three sharp minimum diameters:
Theorem 4.2 (Sharp Exhaustive 5-Element Diameter Thresholds (d  28) and 6-Element Strict
Undershoot). Among all coprime finite subsets A0  N with min A0 = 0 and max A0 = d:
(i) Minimum Non-Overshooting Non-CM 5-Set Diameter dnon-over min (5) = 20: Zero non-
overshooting non-CM 5-sets exist for d  19. At d = 20, there are exactly 4 such sets (2
reflection orbits): f0, 5, 9, 11, 20g (r = 2 in Theorem 4.1, M = 74), f0, 3, 9, 11, 20g (M =
76), and their reflections f0, 9, 11, 15, 20g and f0, 9, 11, 17, 20g, all achieving exact boundary
equality Tot(3A) = M with F3 = f24g. Across d  24, there are exactly 12 ordered non-
overshooting non-CM 5-sets (6 orbits), and zero at d 2 f25, 26, 27g.
(ii) Minimum Strict-at-Some-Level Diameter dstrict-some min (5) = 24: Zero non-overshooting
non-CM 5-sets strictly undershoot at any failing level for d  23. At d = 24, the unique
reflection pair f0, 6, 13, 14, 24g and f0, 10, 11, 18, 24g (M = 119) fails at h = 2 (Tot(2A) =
114 < 119, strict deficit 5, F2 = f18g) and h = 3 (Tot(3A) = 119 = M, F3 = f31g) with
zero overshoot.
(iii) Minimum Strict-at-Every-Level Diameter dstrict-all min (5) = 28: Zero non-overshooting
non-CM 5-sets satisfy Tot(hA0) < M at every failing level for d  27. At the sharp threshold
d = 28, there are 14 ordered non-overshooting non-CM 5-sets (7 orbits, Table 1), including
exact 4 sets (2 orbits) strictly undershooting at every failing level:
• f0, 2, 5, 9, 28g (and reflection f0, 19, 23, 26, 28g): c1 = 4, c2 = 87, M = 253, unique failing
level h = 3 (F3 = f8g), Tot(3A) = 252 < 253 (strict deficit 1, τ = 4);
• f0, 7, 15, 16, 28g (and reflection f0, 12, 13, 21, 28g): c1 = 42, c2 = 45, M = 180, unique
failing level h = 3 (F3 = f36g), Tot(3A) = 178 < 180 (strict deficit 2, τ = 4);
together with 4 further sets strictly undershooting at h = 3 and hitting equality at h = 4
(f0, 2, 9, 10, 28g with deficit 4 at h = 3, f0, 6, 11, 18, 28g with deficit 3 at h = 3, and reflections).
All four canonical d = 28 strict witnesses are kernel-certified in Lean 4 with zero axioms
(minimal_strict_5elem_d28_certs).
(iv) 6-Element Strict Undershoot at d = 16: At jA0j = 6 and d = 16, four sets—f0, 4, 5, 9, 12, 16g
and f0, 4, 7, 11, 12, 16g (deficit 3) together with f0, 3, 4, 7, 12, 16g and f0, 4, 9, 12, 13, 16g (deficit 2)—
satisfy τ = 2, F1 = f8g, and zero overshoot.
5 Lean 4.36.0 Formalization and Exact Verification Audit
The standalone zero-import Lean 4.36.0 [3] file SumsetUndershootNonCMSharp.lean (1103 lines)
formalizes all 9 headline theorems and compiles cleanly with lean -DwarningAsError=true
(EXIT 0, 0 sorry, 0 warnings, 0 custom axioms). The verbatim compiler output of #print
axioms is bundled in data/lean_axioms_audit.txt and summarized in Table 2: zero theorems
depend on Classical.choice or Lean.ofReduceBool, and three theorems report literally zero
axioms. Note honestly that while Theorems 2.1–3.2 and Theorem 4.1(i)–(ii) are universally quan-
tified over all parameters in Lean 4, the uniqueness of Fr+1 = fzrg across all h  1 for A2r+1
(Theorem 4.1(iii)) is verified computationally for r = 2 . . . 7 (even m = 4 . . . 14 CM), and the
exhaustive d  28 census is verified by the companion exact-integer Python suite.
6

Table 1: Complete canonical classification of all 13 reflection orbits (26 ordered sets) of non-
overshooting non-CM 5-element sets with d  28 (zero sets exist for d  19 and d 2 f25, 26, 27g).
d Canonical 5-Element Set A0 M Failing Levels (h, Tot(hA0)) Strict Type Structural Note
20 f0, 3, 9, 11, 20g 76 (3, 76) Boundary eq. Minimal dnon-over min (5) = 20
20 f0, 5, 9, 11, 20g 74 (3, 74) Boundary eq. Bermejo–Gimenez (r = 2 in A2r+1)
22 f0, 6, 9, 13, 22g 88 (3, 88) Boundary eq. Unique orbit at d = 22
24 f0, 1, 5, 7, 24g 201 (3, 201) Boundary eq. c1 = 0 (reflection has a3 = 23)
24 f0, 5, 7, 11, 24g 125 (3, 125) Boundary eq. Boundary equality
24 f0, 6, 13, 14, 24g 119 (2, 114), (3, 119) Strict-some Sharp dstrict-some min (5) = 24 (deficit 5)
28 f0, 1, 5, 8, 28g 289 (3, 289) Boundary eq. c1 = 0
28 f0, 2, 5, 9, 28g 253 (3, 252) Strict-all Sharp dstrict-all min (5) = 28 (deficit 1)
28 f0, 2, 9, 10, 28g 255 (3, 251), (4, 255) Strict-some Deficit 4 at h = 3, eq. at h = 4
28 f0, 6, 11, 18, 28g 146 (3, 143), (4, 146) Strict-some Deficit 3 at h = 3, eq. at h = 4
28 f0, 7, 13, 15, 28g 181 (4, 181) Boundary eq. r = 3 member of A2r+1 (Thm. 4.1)
28 f0, 7, 15, 16, 28g 180 (3, 178) Strict-all Sharp dstrict-all min (5) = 28 (deficit 2)
28 f0, 9, 16, 17, 28g 179 (3, 179) Boundary eq. Boundary equality
Table 2: Complete 9-theorem Lean 4.36.0 axiom audit (verbatim from bun-
dled data/lean_axioms_audit.txt; -DwarningAsError=true, EXIT 0, 0 sorry, 0
Classical.choice, 0 Lean.ofReduceBool).
Lean 4 Theorem (SumsetUndershootNonCM.*) Result certified Exact #print axioms output
boundary_collision_minus_one_and_two Thm. 2.1 all 3 collision laws & isolated +1 [propext, Quot.sound]
one_hole_removal_stabilizes_at_two Thm. 3.1 universal τ = 2 One-Hole Removal no axioms
strict_family_nine_sum_inclusion_all_k Thm. 3.2(ii) 9-sum absorption & hAk = hBk (8k  3) [propext, Quot.sound]
strict_family_exact_tot_and_cubic_deficit_all_k Thm. 3.2(iii) k = 3 ! 4 transition & Θ(k3) deficit [propext, Quot.sound]
b_k_cohen_macaulay_all_k_all_h Thm. 3.2(i) Bk CM (8k  1, h) & hAk = Ih (8h  2) [propext, Quot.sound]
five_element_family_missing_sum_all_r Thm. 4.1(i) zr 2 Ir+1 n (r+1)A2r+1, zr  1 2 (r+1)A2r+1 [propext, Quot.sound]
five_element_family_boundary_and_mass_all_r Thm. 4.1(ii) (r+1)d = c1+c22, L1 = L2 = 1, 3M(r) [propext, Quot.sound]
minimal_witnesses_decidable_certs Minimal CM (d = 11), 5-set (d = 20), 6-set (d = 16) certs no axioms
minimal_strict_5elem_d28_certs Thm. 4.2(iii) all 4 canonical d = 28 strict 5-sets (rfl) no axioms
Exact-Z Python verification. The companion pure-stdlib Python verifier verify_sumset_
undershoot_noncm_sharp.py (python -W error, pytest 4/4 passing, AST-audited with 0 float
literals, 0 float() calls, and 0 ast.Div operators) verifies the boundary collision formulas across
all coprime 4-sets with d  22 (14 cases at c1 + c2  1, 428 at c1 + c2  2, 10 isolated at c1 + c2  3),
Astrict k for k = 3 . . . 14, Am for m = 3 . . . 15, the 6-element d = 16 witnesses, and the complete
exhaustive 5-element census for d  28, producing the deterministic certificate hash
SHA256 = 10b2f142e2ec3a79df54cfafea9d47c722281220d80f01c7a6275d394a2495bd.
Open problems. Two natural questions remain open: (1) prove unconditionally for all r  2
that A2r+1 has Fh = ; for all h 6= r +1 and never overshoots (and that A2r is Cohen–Macaulay for
all r  2); and (2) determine whether there exists an infinite family of 5-element non-overshooting
non-CM sets with unbounded strict undershoot deficit M  Tot(hA0) ! 1 (beyond the d = 28
strict witnesses discovered in Theorem 4.2(iii)).
References
[1] Isabel Bermejo and Philippe Gimenez. Saturation and Castelnuovo–Mumford regularity. Jour-
nal of Algebra, 303(2):592–617, 2006.
[2] P. Chaudhary and K. Khandelwal. Undershoot of h-fold sumsets: Apéry spectra, similar
ordering and the three-distance theorem. arXiv:2611.33046v1, 2026.
[3] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
7

[4] Melvyn B. Nathanson. Additive Number Theory: Inverse Problems and the Geometry of
Sumsets, volume 165 of Graduate Texts in Mathematics. Springer, 1996.
8

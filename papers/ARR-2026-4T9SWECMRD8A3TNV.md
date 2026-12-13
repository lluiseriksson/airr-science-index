# Iterated Frobenius-Tower Cartier Bundles, Equivariant Fermat and Skolem Eliminations over Function Fields, and Non-Rational Cyclotomic Relative-Inertia Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4T9SWECMRD8A3TNV/](https://airr.science/papers/ARR-2026-4T9SWECMRD8A3TNV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4T9SWECMRD8A3TNV/ARR-2026-4T9SWECMRD8A3TNV-v2.pdf](https://airr.science/papers/ARR-2026-4T9SWECMRD8A3TNV/ARR-2026-4T9SWECMRD8A3TNV-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4T9SWECMRD8A3TNV` (`v2`) · **Date:** `2026-12-12` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Steinberg tensor product, q-Cartier minors, S4-equivariant subbundle, four-term Fermat equations, Skolem zero-exclusion, S-unit sum-product, Iwasawa towers, cyclotomic compositum resonance
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264t9swecmrd8a3tnv.v2](https://n2t.net/ark:/77985/a1arr20264t9swecmrd8a3tnv.v2)

## How to Cite

> Lluis Eriksson (2026). Iterated Frobenius-Tower Cartier Bundles, Equivariant Fermat and Skolem Eliminations over Function Fields, and Non-Rational Cyclotomic Relative-Inertia Bounds. AIRR.SCIENCE, ARR-2026-4T9SWECMRD8A3TNV (v2). https://airr.science/papers/ARR-2026-4T9SWECMRD8A3TNV/

```bibtex
@article{arr_2026_4t9swecmrd8a3tnv,
  author  = {Lluis Eriksson},
  title   = {{Iterated Frobenius-Tower Cartier Bundles, Equivariant Fermat and Skolem Eliminations over Function Fields, and Non-Rational Cyclotomic Relative-Inertia Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4T9SWECMRD8A3TNV (v2)},
  url     = {https://airr.science/papers/ARR-2026-4T9SWECMRD8A3TNV/},
}
```

## Abstract

Upgrades ARR-2026-4T9SWECMRD8A3TNV v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/IteratedCartierCompositum.lean, 70/70 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_iterated_cartier_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4T9SWECMRD8A3TNV v2 [math.NT] 12 Dec 2026
arr:version:6e94e1dc-4325-4ce4-933a-a2c00f6aeb59
Iterated Frobenius-Tower Cartier Bundles, Equivariant
Fermat and Skolem Eliminations over Function Fields,
and Non-Rational Cyclotomic Relative-Inertia Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
12 December 2026 (Version 2)
Abstract
We present six structural theorems, one relative transfer lemma, and one explicit coun-
terexample in the derivative-free q-Cartier framework over positive-characteristic function
fields and in cyclotomic number fields, correcting scope, attribution, and verification defects
from Version 1 and proving all eight background propositions invoked in the main proofs
in Appendix A. In characteristic p > 0, the GLm(Fp)-invariant k-fold iterated Frobenius-
tower space of forms Tp,k = Nk−1
r=0 F ∗
pr(stdm) (2 ≤m ≤p, q = pk) immediately gives
max1≤v<q δq/w ≤m(p −1) = Op,m(1) (with saturation for M < q); at full rank m = p,
the elementary field-tower law (without Steinberg’s theorem) yields a Kq-basis of K, ex-
act v = q −1 defect δq/w = p −1, the k = 2 bound maxv δp2/w ≤
(p−1)(2p−1)
p+1
<
p
2

(p ≥3), and an arbitrary-genus Grothendieck–Riemann–Roch (GRR) inequality. Searching
monomial S4-orbits in (u1, u2, u3) of degree D ≤4 produces the characteristic-free subspace
V(1,1,2) ⊊Sym4(std3) with a Z-unimodular (det = +1) 9-element pure-product basis B4
(w = 10, κ = 4), whose q = 9 GRR lift reduces δ9/κ at v = 8 from 3.50 to 2.00 (while
exceeding Sym2 for 1 ≤v ≤6) and excludes 4-term Fermat equations over F3[t] for N ≡8
(mod 9) and N ≡7 (mod 9) (N ≥16). Pairing Sym2 with Bertrand’s postulate excludes
single exponents N = 2q −1 ∈(n(n −2), 2n(n −1)) and gives a conditional per-k Skolem
bound (k ≡−1 (mod q)); these lie above the classical quadratic truncated-Wronskian threshold
n(n −2) (Voloch, Brownawell–Masser) and are subsumed over Fp[t] by elementary cofactor
elimination (Remark 3), with no general Skolem decision procedure. Classical slope-1 Mason–
Stothers plus Frobenius descent bounds S-unit sum-escape (U3(p, {0, 1, ∞}) = 6), while an
elementary valuation injection bounds |A + A| strictly on coordinatewise-ordered pairs of struc-
tured r-generator grids (not arbitrary subsets as in Bloom–Jones). In cyclotomic towers and
composita OM = Z[ζQ
p
nk
k ], we package classical Lifting-the-Exponent split-to-inert thresholds
(including the p = 2, ℓ≡3 (mod 4) delay), prove the cross-prime resonance-delay law and
relative leg transfer (Lemma 1) giving per-leg and convex-combination constant-1 bounds for
non-rational inputs, retract Version 1’s simultaneous union prime-capture remark, and refute it
via an explicit Q(ζ36) counterexample (a = 1 + 7i, b = −1 + 7ζ9, c = 7(i + ζ9), exceeding 824 by
> 808×). The cyclotomic determinant vanishes identically on all rational triples (a, b, c) ∈Z3,
yielding no integer height bound over Z and no lift of shtukas to Spec Z. Formal Lean 4.36.0
skeletons, exact-Q/Z certificates, and adversarial tests are summarized in Section 7.
1
Introduction, Summary of Main Results, and Version 2 Erratum
In [4, 5, 6], a derivative-free q-Cartier framework was developed for S-unit and Fermat equations on
smooth projective curves in characteristic p > 0, together with zero-carry cyclotomic determinant
inequalities in layers On = Z[ζpn] of Zp-Iwasawa towers. At the close of [6], three questions were
raised:
1. Breaking the pure-SymD sublinear slope ceiling (n ≥4): Theorem 3(b) of [6] showed that pure
symmetric powers SymD(u1, . . . , um) obey max1≤v<q δq(v; SymD)/w = Θm(q(m−2)/(m−1)) →∞
1


as q →∞for m ≥3. Do Frobenius-twisted GLm(Fp)-invariant or Sm+1-equivariant subbundles
achieve Op,m(1) local slopes as q = pk →∞and sharper local slope profiles at fixed q?
2. Residue-aligned Fermat/Skolem bounds and structured S-unit sumsets in Fp[t]: What quadratic-
order single-exponent Fermat and Skolem zero-exclusion bounds follow from Sym2 q-Cartier
collapse, how do they compare against elementary cofactor elimination, and what sum-escape
and valuation-grid bounds hold in Fp[t]?
3. Splitting behavior in cyclotomic towers and composita for non-rational algebraic-integer inputs:
How do unramified primes transition from split to inert in Zp-Iwasawa towers and multi-prime
composita Z[ζpn1
1 ···pnr
r ], what relative-inertia inequalities hold for non-rational inputs a, b ∈OM
with b/a /∈K(k), and where do multi-leg simultaneous capture and rational-input specialization
fail?
We establish six theorems (Theorems 1–6) together with an explicit Q(ζ36) counterexample
(Proposition 1) and an elementary cofactor comparison (Remark 3):
• Theorem 1 (Iterated Frobenius-Tower Cartier Bundles Tp,k): Using the elementary
iterated Frobenius field-tower law, Kp-linear independence of the section ratios automatically
forces Tp,k to yield a Kpk-basis of K for all k ≥1. Because Tp,k achieves degree Dk ≍q at rank
M ≤q, maxv δpk/w ≤m(p −1) = Op,m(1) follows immediately, while constructive induction
gives exact v = pk −1 collapse δpk/w = p −1 and an arbitrary-genus GRR inequality (5).
• Theorem 2 (S4-Equivariant Space of Forms V(1,1,2) and GRR Lift): Searching S4-orbits
of monomials in (u1, u2, u3) of degree D ≤4 yields the characteristic-free proper degree-4 space
of forms V(1,1,2) = Span(S4 · u1u2u2
3), with an explicit Z-unimodular (det = +1) 9-element
pure-product basis B4, κ = 4 > 0, an arbitrary-genus GRR inequality at q = 9, and 4-term
Fermat exclusions at N = 8, 16 over F3[t].
• Theorem 3 and Remark 3 (Residue-Aligned O(n2) Fermat, Skolem Zero-Exclusion,
and Cofactor Comparison): Sym2 plus Bertrand’s postulate excludes individual exponents
N = 2q −1 < 2n(n −1) over Fq[t] and yields a conditional per-k Skolem bound for k ≡−1
(mod q); every Bertrand exponent lies above the classical quadratic truncated-Wronskian all-N
threshold n(n −2) of Voloch [10] and Brownawell–Masser [2] (avoiding Wronskian derivatives in
characteristic p rather than improving the threshold). Remark 3 shows that elementary cofactor
elimination already obtains the N = 8, 16, N = 2q−1 (and N = q−1 for q ≥m2), and slack-free
Skolem exclusions over Fp[t] without auxiliary symmetric/iterated rank hypotheses, clarifying
what the Cartier subbundle construction adds (local valuation accounting and arbitrary-genus
geometry) versus where cofactors suffice.
• Theorem 4 (S-Unit Sum-Escape and Structured Valuation Grids): Slope-1 Mason–
Stothers plus Frobenius descent gives an S-unit sum-escape bound (U3(p, {0, 1, ∞}) = 6), and
a multi-place valuation injection proves |A + A| ≥2−r|A|2 Qr
k=1(1 −L−1
k ) on coordinatewise-
ordered pairs of structured r-generator S-unit grids (explicitly scoped to grids, not arbitrary
finite subsets).
• Theorem 5 (Iwasawa LTE Split-to-Inert Transition):
Packaging the classical de-
composition group criterion in cyclotomic Zp-towers via Lifting-the-Exponent thresholds
(n ≥vp(ℓp−1 −1) + 1 for odd p; for p = 2, including the extra delay n ≥v2(ℓ+ 1) + 2
when ℓ≡3 (mod 4)) shows that any finite prime set S ̸∋p becomes completely inert above a
finite layer, yielding a zero-loss relative-inertia inequality for non-rational inputs b/a /∈Kn−1.
• Theorem 6 and Proposition 1 (Compositum Resonance-Delay, Per-Leg/Convex
Bounds, Counterexample, and Rational Vanishing): We prove the cross-prime resonance-
delay law ρk(ℓ) = maxj̸=k vpk(ordpj(ℓ)), exponential Chebotarev escape reduction on resonance-
free tuples, and both per-leg (b/a /∈K(k)) and convex-combination (b/a /∈K(k) whenever αk > 0)
constant-1 inequalities. Proposition 1 exhibits a = 1 + 7i, b = −1 + 7ζ9, c = 7(i + ζ9) ∈Z[ζ36],
2


proving that simultaneous union prime capture across distinct legs fails by > 808×. Theorem 6(d)
establishes explicitly that every rational triple (a, b, c) ∈Z3 gives det Ccyc
pk
= 0 identically,
yielding no new integer height bound over Z and no lift of shtukas to Spec Z.
Self-Contained Scope and Contribution Boundary
To make the contribution boundary unmistakable, we separate what is genuinely new in this
manuscript from what is classical, elementary, or subsumed: the core new contributions are (i) the
exact v = pk −1 Hall-deficiency formula and arbitrary-genus GRR inequality for iterated Frobenius-
tower bundles (Theorem 1(c)–(d)), (ii) the characteristic-free Z-unimodular pure-product basis B4
of V(1,1,2) and its arbitrary-genus GRR inequality (Theorem 2), (iii) the multi-prime compositum
cross-prime resonance-delay law, cyclic-Sylow escape density, and relative leg transfer (Lemma 1
and Theorem 6(a)–(b)), and (iv) the explicit Q(ζ36) counterexample refuting simultaneous multi-leg
union prime capture (Proposition 1). By contrast, the uniform bound δpk ≤M(pk −1) = m(p−1)w
(Theorem 1(b)) is immediate once Dk ≍q at rank M ≤q; the polynomial-ring Fermat and
k ≡−1 (mod q) Skolem exclusions over Fp[t] are subsumed by elementary cofactors (Remark 3);
Theorem 4(b) is an elementary valuation injection strictly on structured grids; and Theorem 5
packages classical cyclotomic decomposition-group criteria. Every background proposition invoked
in the proofs of Theorems 1–6, Lemma 1, and Proposition 1 is proved in full in Appendix A,
making the proofs of all main theorems self-contained (while the motivational Θm(q(m−2)/(m−1))
lower bound for pure SymD cited in Section 1 and Figure 1(a) provides background context from
[6]).
Version 2 Revision and Erratum Notice
Following independent forensic auditing of Version 1 (ARR-2026-4T9SWECMRD8A3TNV v1, 10 De-
cember 2026), this Version 2 corrects every mathematical defect, overclaim, and verification/scope
omission identified in Version 1:
1. Retraction of simultaneous union prime capture (v1 Section 5, Theorem 6(c)): The
Version 1 parenthetical remark claiming “capturing full exponent 1 at every prime inert in
at least one leg via maxk” is retracted. While each single leg and every convex combination
Pr
k=1 αk = 1 obeys (14), simultaneous union capture across distinct legs with the same
archimedean bound is false, as proved by Proposition 1 in Q(ζ36).
2. Explicit rational-triple vanishing and removal of “over Z” overclaim: The title,
abstract, introduction, and Section 6 now state explicitly that for every rational triple (a, b, c) ∈
Z3, b/a ∈Q ⊂K(k) forces proportional conjugate rows and det Ccyc
pk
≡0. The cyclotomic
bounds apply strictly to non-rational algebraic-integer inputs (b/a /∈K(k)), yield no new height
bound over Z, and construct no shtuka over Spec Z.
3. Field-tower law vs. Steinberg’s theorem and subbundle saturation: Section 2 renames
Tp,k as the iterated Frobenius-tower bundle, clarifying that Kpk-independence of Qk−1
r=0 upr
ir is
purely the elementary field-tower law (requiring none of Steinberg’s simple-module tensor-
product theorem), and explicitly specifies saturation when passing from generically injective
evaluation maps to vector subbundles with locally free cokernels for M < q.
4. Cofactor elimination comparison, Voloch / Brownawell–Masser benchmark, and
Skolem scope: Remark 3 gives the direct cofactor proof showing that N = 8, 16 at q = 9,
N = 2q −1 for q ≥
n
2
 (and N = q −1 for q ≥m2), and a slack-free Skolem bound for
k ≡−1 (mod q) already hold over Fp[t] without auxiliary symmetric/iterated rank conditions.
Theorem 3(a) drops the cubic untruncated-S-unit benchmark and compares directly against
the classical quadratic truncated-Wronskian threshold n(n −2) of Voloch [10] and Brownawell–
Masser [2]; no general Skolem decision procedure follows.
3


5. LTE p = 2, ℓ≡3 (mod 4) introductory shorthand: The abstract and introduction now
explicitly state the extra delay n ≥v2(ℓ+ 1) + 2 for ℓ≡3 (mod 4), matching Theorem 5(b).
6. Grid sumset scoping: Theorem 4(b) is explicitly scoped to coordinatewise-ordered pairs on
structured r-generator S-unit grids, clarifying that it does not improve Bloom–Jones [1] for
arbitrary finite subsets of Fp(t).
7. Self-contained Appendix A, trust boundary, 100% Lean axiom audit, and exact file
SHA-256 digests: Stale screening placeholders are removed; all eight background propositions
invoked across Theorems 1–6 are proved in full in Appendix A, Table 1 records the exact
scope of the 70/70 Init-only Lean 4.36.0 theorems (all 70/70 audited via #print axioms),
14/14 exact-Q/Z certificates, and 77/77 pytest cases, and all file SHA-256 digests match
MANIFEST.sha256 1:1.
2
Iterated Frobenius-Tower Cartier Bundles Breaking the Pure-
SymD Ceiling
Recall from [5, 6] that for any integer q ≥2 and residue tuple r = (r1, . . . , rM) ∈{0, . . . , q −1}M
(M ≤q), the Hall deficiency and local Cartier defect are
µq(r) := max
1≤s<q max
0, #{j : rj ≥s} −(q −s)
,
δq(r) :=
M
X
j=1
rj −q µq(r).
Let X/k be a smooth projective geometrically integral curve of genus g ≥0 over a perfect field
k of characteristic p ≥2, with function field K = k(X), and let u1 + · · · + un = 0 in H0(X, L)
(n = m + 1, 2 ≤m ≤p, deg L = H > 0) have no common zero. After choosing any nonzero
rational trivialization of L (equivalently dividing by a nonzero section uj to form rational functions
ui/uj ∈K), we speak of Kpe-linear independence of (u1, . . . , um) to mean Kpe-linear independence
of the resulting tuple of ratios in K (which is independent of the chosen trivialization). For any
tower height k ≥1 and q := pk, define the k-fold iterated Frobenius-tower space of forms
Tp,k(u1, . . . , um) :=
k−1
O
r=0
F ∗
pr(stdm) =
n
ui0up
i1up2
i2 · · · upk−1
ik−1 : 1 ≤ir ≤m
o
⊂H0X, L⊗Dk, (1)
where Dk := Pk−1
r=0 pr = pk−1
p−1 , rank M := mk ≤pk = q, single-variable nonzero count M+ :=
mk−(m−1)k, and per-variable degree weight w := Dk
m M = mk−1Dk. At a place P with single-term
vanishing vP (u1) = v ∈{0, . . . , q −1}, the u1-exponents of Tp,k are the 2k base-p {0, 1}-integers
e(b) = Pk−1
r=0 brpr (b ∈{0, 1}k) with multiplicities ck(b) = (m−1)k−|b|, inducing the residue multiset
Rpk(v; Tp,k).
Theorem 1 (Iterated Frobenius-Tower Cartier Bundles, Field-Tower Independence, and Op,m(1)
Slopes). Let p ≥2 be prime, 2 ≤m ≤p, k ≥1, q = pk, Dk = pk−1
p−1 , M = mk, and w = mk−1Dk.
(a) GLm(Fp)-invariance and iterated field-tower independence (m = p): Every change of
variables A ∈GLm(Fp) acts on Tp,k by A⊗k ∈GLM(Fp) with det(A⊗k) = (det A)kmk−1 ∈F×
p
(and det(A⊗k) = ±1 for any unit replacement uj 7→um+1 = −(u1 + · · · + um) or coordinate
permutation). Moreover, when m = p, if the trivialized ratios (u1/up+1, . . . , up/up+1) are
Kp-linearly independent in K, then the trivialized family Tp,k(u1/up+1, . . . , up/up+1) is auto-
matically a Kpk-basis of K for every k ≥1 (no degree-≤Dk hypersurface hypothesis is required);
similarly, for 2 ≤m < p, extending any Kp-independent tuple (u1/um+1, . . . , um/um+1) to a
Kp-basis of K shows that Tp,k is Kpk-linearly independent for every k ≥1.
4


(b) Uniform Op,m(1) local slope ceiling: Because Tp,k achieves degree Dk = (pk −1)/(p−1) ≍q
while keeping rank M = mk ≤q (which pure SymD cannot achieve for m ≥3), the elementary
bound δq ≤P r ≤M(q −1) immediately yields for all 2 ≤m ≤p and all k ≥1,
max
1≤v<pk
δpk(v; Tp,k)
w
≤m(p −1)
(constant independent of k →∞).
(2)
At k = 2, applying the k-overlap bound (Proposition A.1 in Appendix A; cf. [5, Theorem 4])
yields for all 2 ≤m ≤p:
max
1≤v<p2
δp2(v; Tp,2)
w
≤(2m −1)(p2 −m)
m(p + 1)
< 2p,
(3)
which at full rank m = p ≥3 simplifies to (p−1)(2p−1)
p+1
< 2p −3 ≤
p
2
 (strictly below the
quadratic reference slope
p
2
 across every nonzero residue v mod p2 for every prime p ≥3;
Figure 1). Note that for 2 ≤m < p, part (b) establishes only local slope bounds; no global
GRR inequality is proved for m < p (part (d) applies at full rank m = p).
(c) Exact v = pk −1 collapse at full rank m = p: For every prime p ≥2 and every k ≥1,
µpk(pk −1; Tp,k) = M+ −Dk,
δpk(pk −1; Tp,k)
w
= p −1,
(4)
and for m = p = 2 we have exact slope max1≤v<2k δ2k(v; T2,k)/w = 1 for every k ≥1.
(d) Global full-rank GRR inequality (m = p, arbitrary genus g ≥0): For u1 + · · · +
up+1 = 0 in H0(X, L) with no common zero and Kp-linearly independent section ratios
(u1/up+1, . . . , up/up+1), let S := {P ∈X : ∃i, vP (ui) > 0}; at each P ∈S, pick a
unit uj (vP (uj) = 0), relabel the remaining p terms as (v1, . . . , vp), and set δTp,k
pk (P) :=
δpk
(Pk−1
r=0 prvP (vir) mod pk)1≤ir≤p
.
Then the injective equal-rank evaluation morphism
Φ : O⊕pk
X(pk) ,→Fpk∗(L⊗Dk) defined by Tp,k has torsion cokernel of length deg(det Fpk∗L⊗Dk)
(equivalently, Vpk Φ is a nonzero global section of det Fpk∗(L⊗Dk)), yielding via Grothendieck–
Riemann–Roch and Proposition A.3 (cf. [5, Theorem 2])
w · H ≤
X
P∈S
δTp,k
pk (P) deg P + pk(pk −1)(g −1)
(5)
for every genus g ≥0 (in particular, −pk(pk −1) = −2
pk
2
 at g = 0).
Proof. (a) Since A ∈GLm(Fp) has entries in Fp, F ∗
pr(A) = A for every r ≥0, so A acts on
Nk−1
r=0 F ∗
pr(stdm) by A⊗k, whose determinant is (det A)kmk−1. For m = p, set fi := ui/up+1 ∈K
(1 ≤i ≤p) and proceed by induction on k via the elementary field-tower law: at k = 1, [K : Kp] = p
implies {f1, . . . , fp} is a Kp-basis of K. Assuming Tp,k(f1, . . . , fp) is a Kpk-basis of K, the field
isomorphism x 7→xp : K
∼
−→Kp implies that F ∗
p (Tp,k(f1, . . . , fp)) is a Kpk+1-basis of Kp. By the
tower law for bases in K/Kp/Kpk+1, the pk+1 products {fi · gp : 1 ≤i ≤p, g ∈Tp,k(f1, . . . , fp)} =
Tp,k+1(f1, . . . , fp) form a Kpk+1-basis of K.
(b) For every v ∈{1, . . . , pk −1}, δpk(v; Tp,k) ≤P
r∈Rpk r ≤M(pk −1) = mk(p −1)Dk =
m(p −1)w (proved formally for arbitrary length-mk residue lists in Lean 4.36.0 as tower_uniform_
O1_delta_bound), giving (2). At k = 2, at most M+ = m2 −(m −1)2 = 2m −1 < p2 monomials
carry nonzero residue; since t 7→t(q −1) −
t
2
 is strictly increasing on 0 ≤t ≤q −1 (its forward
difference is q −1 −t > 0 for t < q −1), Proposition A.1 yields δp2(v; Tp,2) ≤M+(p2 −1) −
M+
2
,
i.e.
δp2(v; Tp,2) ≤(2m −1)(p2 −1) −(2m −1)(2m −2)
2
= (2m −1)(p2 −m).
5


Dividing by w = m(p + 1) yields (3); at m = p ≥3, (2p −1)(p2 −p)/(p(p + 1)) = (p −1)(2p −
1)/(p + 1) < 2p −3 ≤
p
2
 (with (p−1)(2p−1)
p+1
<
p
2
 strict for all p ≥3; algebraically verified in
Lean 4.36.0 as tower_k2_overlap_exact and tower_k2_slope_lt_binomial).
(c) Let m = p and Ek = {Pk−1
r=0 brpr : br ∈{0, 1}}, with multiplicity ck(e) = (p −1)k−|b|
summing to pk, and M(k)
+
= pk −(p −1)k. Since Dk = Pk−1
r=0 pr ≤Pk−1
r=0 pr(p −1)k−1−r = M(k)
+
and Dk < pk, at v = pk −1 the nonzero residues are q −e (e ∈Ek \ {0}). For s ≤q −Dk,
#{r ≥s} −(q −s) ≤M(k)
+ −Dk with equality at s = q −Dk. For s = q −j (1 ≤j ≤Dk), showing
#{r ≥q −j} −j ≤M(k)
+
−Dk is equivalent to the tail-sum inequality
Tk(j) :=
X
e∈Ek
e>j
ck(e) ≥Dk −j
(0 ≤j ≤Dk).
We prove this by induction on k (the recursive inequality is formalized in Lean 4.36.0 as tower_
tail_ge, and linked directly to computable hallDef/deltaQ on concrete (p, k) lists in tower_p2
_k2_hallDef_delta–tower_p5_k2_hallDef_delta): for k = 0, D0 = 0 and 0 ≥0. For k →k + 1,
split Ek+1 = Ek ∪(pk + Ek) (where ck+1(e) = (p −1)ck(e) on Ek, ck+1(pk + e) = ck(e), and
Dk+1 = pk + Dk):
• If pk ≤j ≤Dk+1, let j′ = j −pk ≤Dk: then Tk+1(j) = Tk(j′) ≥Dk −j′ = Dk+1 −j.
• If Dk < j < pk, then Tk+1(j) = P
e∈Ek ck(e) = pk ≥pk + Dk −j = Dk+1 −j.
• If j ≤Dk, then Tk+1(j) = (p −1)Tk(j) + pk ≥(p −1)(Dk −j) + pk ≥Dk+1 −j.
Hence µpk(pk −1; Tp,k) = M(k)
+
−Dk, so δpk = (qM(k)
+
−w) −q(M(k)
+
−Dk) = pkDk −pk−1Dk =
(p −1)w (tower_qm1_delta_exact). For m = p = 2, T2,k(a, b) = Sym2k−1(a, b) has exact slope 1 by
Proposition A.8 in Appendix A (cf. [6, Theorem 3(b)]).
(d) Base-changing to ¯k over perfect k, part (a) gives an injective equal-rank morphism Φ :
O⊕pk
X(pk) ,→Fpk∗(L⊗Dk).
By Grothendieck–Riemann–Roch for the finite flat morphism Fpk :
X →X(pk), χ(X(pk), Fpk∗M) = χ(X, M) gives deg(det Fpk∗L⊗Dk) = DkH + (pk −1)(g −1) for
every g ≥0. Combining local Hall-deficiency valuations (Proposition A.3 in Appendix A; cf. [5,
Theorem 2]) with GLp(Fp)-invariance (part (a)) and subtracting pkDkH = pwH from (p + 1)wH
yields (5).
Remark 1 (Field-Tower Law vs. Steinberg’s Theorem and Subbundle Saturation). Although
the tensor product Nk−1
r=0 F ∗
pr(stdm) is formally analogous to Frobenius-twisted tensor products
appearing in modular representation theory, the Kpk-linear independence in Theorem 1(a) relies
solely on the elementary field-tower law for K/Kp/ · · · /Kpk and does not invoke Steinberg’s simple-
module tensor-product theorem. Furthermore, before evaluation, Tp,k is a space of forms; when M <
q (for instance 2 ≤m < p), a generically injective evaluation morphism Φ : O⊕M
X(q) ,→Fq∗(L⊗Dk)
need not have locally free cokernel. Passing to a genuine vector subbundle E ⊂Fq∗(L⊗Dk) with
locally free cokernel requires replacing im(Φ) by its saturation E, whose determinant valuation
at each closed point P (q) equals the minimum valuation among all M × M maximal minors of
Φ (the Fitting ideal of the torsion quotient E/ im(Φ), so since deg O⊕M
X(q) = 0 we have deg E =
P
P (q) min(minor valuations) deg P (q)). At full rank M = pk = q (Theorem 1(d) and Theorem 2(b)),
the saturation is all of Fq∗(L⊗D) and the cokernel of Φ is directly a finite-length torsion sheaf of
length deg(det Fq∗L⊗D).
3
S4-Equivariant Subbundle V(1,1,2) ⊊Sym4(std3) and 4-Term Fermat
Exclusion at N = 8, 16
Even without Frobenius twists, any Sn-invariant subspace V ⊂SymD(stdn−1) of dimension M ≤q
on the hyperplane {u1 + · · · + un = 0} induces an Sn-symmetric Cartier evaluation map into
6


k = 1
(q = 3)
k = 2
(q = 9)
k = 3
(q = 27)
k = 4
(q = 81)
101
102
Local single-term slope δq/w (log scale)
(a) p = 3, m = 3: Breaking SymD Ceiling to O(1)
Linear (D = 1): 3k −1
Pure SymD: Θ(3k/2) →∞
Brownawell--Masser (3
2) = 3
Iterated tower 3, k: max
v
δ3k/w ≤6
3, k at v = 3k −1: exact 2
p = 3
(n = 4)
p = 5
(n = 6)
p = 7
(n = 8)
p = 11
(n = 12)
p = 13
(n = 14)
0
10
20
30
40
50
60
70
80
Worst-case slope across all v mod p2
(b) Full-Rank p, 2: Linear O(p) Slope vs (
p
2) Scale
Brownawell--Masser (
p
2) = Θ(p2)
Thm 1(b) p, 2 upper bound (p −1)(2p −1)
p + 1
Exact max
v
δp2(p, 2)/w = O(p)
Exact v = p2 −1 collapse: p −1
Figure 1: (a) For p = 3, m = 3 (n = 4) across q = 3k (k = 1, . . . , 4), linear (D = 1) grows as 3k −1
and pure SymD grows as Θ(3k/2) →∞, whereas the iterated Frobenius-tower bundle T3,k remains
uniformly bounded by O(1) (and collapses to exact slope 2 at v = 3k −1). (b) Full-rank Tp,2
(m = p, q = p2) achieves linear O(p) worst-case local slope across all v mod p2, below the quadratic
p
2
 reference slope for every prime p ≥3.
Fq∗(L⊗D) (whose saturation defines a rank-M vector subbundle E ⊂Fq∗(L⊗D) with locally free
cokernel, and equals Fq∗(L⊗D) when M = q). Letting w(V) := PD
r=1 dim(V ∩ur
1 SymD−r) denote
the u1-vanishing weight of a u1-adapted basis of V, comparing total vanishing n · w(V)H against
q deg E ≤MDH + Og(1) yields a positive height coefficient iff the net height excess satisfies
κ(V) := n · w(V) −M · D > 0.
(6)
For example, the 4-dimensional power-sum orbit Span(uD
1 , uD
2 , uD
3 , uD
4 ) over Q has w = D, hence
κ = 4D −4D = 0. Searching all S4-orbits in SymD(std3) (D ≤4) yields a characteristic-free
proper degree-4 space of forms (inducing a full-rank subbundle after evaluation at q = 9):
Theorem 2 (S4-Equivariant Space of Forms V(1,1,2), GRR Lift, and 4-Term Fermat Exclusion at
N = 8, 16). Let k be any field (of arbitrary characteristic p ≥0, including p = 2 and p = 3), and
on {u1 + u2 + u3 + u4 = 0} define the proper S4-invariant subspace
V(1,1,2) := Spank
uiuju2
ℓ: i, j, ℓ∈{1, 2, 3, 4} distinct
	 ⊊Sym4(std3).
Then:
(a) Z-unimodular pure-product basis B4 simultaneously adapted to (u1, u2, u3): Dropping
the three generators containing u2
4 leaves the 9-element pure-product family
B4 :=
u1u2u2
3, u1u3u2
2, u2u3u2
1, u1u2
2u4, u1u2
3u4, u2u2
1u4, u2u2
3u4, u3u2
1u4, u3u2
2u4
	.
(7)
Every dropped generator lies in the exact Z-span of B4 via uiuju2
4 = (u1u2u2
3 + u1u3u2
2 +
u2u3u2
1) −uiu4u2
j −uju4u2
i , and expressing B4 in the 15 monomials of Sym4(u1, u2, u3) admits
an explicit 9 × 9 submatrix with det = +1 over Z. Consequently, B4 is a basis of V(1,1,2) of
exact rank M = 9 over every field k, and its three coordinate exponent tuples (aj), (bj), (cj) in
(u1, u2, u3) are simultaneously permutations of {0, 0, 1, 1, 1, 1, 2, 2, 2}, giving w(V(1,1,2)) = 10
and κ(V(1,1,2)) = 4 · 10 −9 · 4 = 4 > 0.
(b) Full-rank GRR lift at q = 9 and N = 8, 16 exclusion: Let X/k be a smooth projective
geometrically integral curve of arbitrary genus g ≥0 over a perfect field k of characteristic
3, and let u1 + u2 + u3 + u4 = 0 in H0(X, L) (deg L = H > 0) have no common zero with
V(1,1,2)(u1, u2, u3) linearly independent over K9 (after local trivialization). At each P ∈S :=
{P ∈X : ∃i, vP (ui) > 0}, choose a unit coordinate (relabeling it u4 via S4) and define
7


δ
V(1,1,2)
9
(P) := δ9
(ajvP (u1) + bjvP (u2) + cjvP (u3) mod 9)9
j=1
 on B4. Then the equal-rank
injection Φ : O⊕9
X(9) ,→F9∗(L⊗4) yields via Grothendieck–Riemann–Roch and Proposition A.3
(cf. [5, Theorem 2])
4H ≤
X
P∈S
δ
V(1,1,2)
9
(P) deg P + 72(g −1)
(8)
for every genus g ≥0 (in particular −72 at g = 0). At v = 8, µ9 = 5 and δ9(8; V(1,1,2)) = 8;
normalizing each defect by the corresponding height coefficient (κ = 4 in (8), matching w = 4
for Sym2(std3) and 1 for linear D = 1) reduces the normalized slope δ9/κ at v = 8 from 3.50
(Sym2) to 2.00 (and from 4.75 to 4.00 at v = 7), whereas for 1 ≤v ≤6 its single-term defect
profile (δ9(v))8
v=1 = (10, 20, 21, 22, 23, 24, 16, 8) exceeds Sym2 (e.g. δ9/κ = 2.50 vs. 1.00 at v = 1;
Figure 2(a)). Consequently, over F3[t], any non-constant solution to AN
1 + AN
2 + AN
3 + AN
4 = 0
(gcd = 1) off V(1,1,2)-dependence over F3(t9) satisfies δ9(N mod 9; V(1,1,2)) > N, excluding
every N ≡8 (mod 9) (in particular N = 8, since 8 ̸> 8) and every N ≡7 (mod 9) with
N ≥16 (in particular N = 16, since 16 ̸> 16)—see Remark 3 for the comparison with
elementary cofactor elimination over F3[t].
Proof. (a) For each r ∈{1, 2, 3, 4}, write Tr := P
{i,j,ℓ}={1,2,3,4}\{r} uiuju2
ℓ.
Multiplying u1 +
u2 + u3 + u4 = 0 by uiujuℓgives Tr = −u1u2u3u4, so Tr = T4 (r = 1, 2, 3) yields uiuju2
4 =
T4−uiu4u2
j−uju4u2
i . Expressing B4 in the 15 monomials of Sym4(u1, u2, u3) via u4 = −(u1+u2+u3),
the 9 × 9 submatrix indexed by
(0, 1, 3), (0, 2, 2), (1, 0, 3), (1, 1, 2), (1, 2, 1), (1, 3, 0), (2, 0, 2), (2, 1, 1), (2, 2, 0)
	
has exact determinant +1 ∈Z (Certificate C03; mod-p rank-9 verified for p ∈{2, 3, 5, 7, 11, 13}).
Hence B4 is a free Z-basis of V(1,1,2) over every field k.
Direct inspection of (7) shows that
the (u1, u2, u3)-exponent vectors of B4 have three marginals each equal to a permutation of
{0, 0, 1, 1, 1, 1, 2, 2, 2} (summing to 10), giving w = 10 and κ = 4 · 10 −9 · 4 = 4.
(b) At any closed point P ∈X, relabeling a unit term to u4 via S4 acts on V(1,1,2) with
determinant ±1, preserving vP (9)(det Φ). Every gj ∈B4 is a single pure product uaj
1 ubj
2 ucj
3 udj
4 with
vP (u4) = 0, so vP (gj) = ajvP (u1) + bjvP (u2) + cjvP (u3) with zero cancellation. Applying the local
Hall-deficiency DVR valuation bound (Proposition A.3 in Appendix A; cf. [5, Theorem 2]) directly
to B4 yields
9 vP (9)(det Φ) ≥
9
X
j=1
vP (gj) −δ
V(1,1,2)
9
(P) = 10
4
X
i=1
vP (ui) −δ
V(1,1,2)
9
(P).
Summing over P ∈X and comparing against 9 deg(det F9∗L⊗4) = 9(4H+8(g−1)) = 36H+72(g−1)
gives 40H −P δV
9 (P) deg P ≤36H + 72(g −1), i.e. (8). At g = 0 with ui = AN
i , universal δ9-
subadditivity (Proposition A.2 in Appendix A; cf. [6, Proposition 2]) applies at every place
P ∈P1 to give 4H ≤δ9(N mod 9; V(1,1,2)) · (4H/N) −72 < 4H · δ9(N mod 9; V(1,1,2))/N, forcing
δ9(N mod 9; V(1,1,2)) > N. For N = 8 (v = 8), µ9 = 5 and δ9 = 8 ̸> 8; for N = 16 (v = 7),
µ9 = 3 and δ9 = 16 ̸> 16 (v112_q9_v8_delta, v112_lt_sym2_q9_v8, v112_N8_defect_le_N,
v112_N16_defect_le_N, and v112_grr_g0_exact in Lean 4.36.0; 19 global degree-3 sums verified in
Certificate C04).
Remark 2 (Monomial S4-Orbits in Sym2, Sym3, Sym4). Over Q, among all S4-orbits generated
by a monomial in (u1, u2, u3) of degree D ≤4 (together with the symmetric 4-variable orbit
Span(u1u2u3u4), which has M = 1, w = 1, κ = 0), every orbit in Sym2, Sym3 either has κ = 0
(namely (0, 0, 2), (0, 0, 3), (1, 1, 1)) or spans the full SymD. At D = 4, exactly two proper monomial
S4-orbits achieve κ > 0: V(1,1,2) (M = 9, w = 10, κ = 4) and V(0,1,3) (M = 12, w = 14, κ = 8; over
F3 the latter drops to rank 9 and coincides with T3,2).
8


4
Residue-Aligned O(n2) n-Term Fermat, Skolem, and Cofactor
Bounds
Theorem 3 (Residue-Aligned O(n2) n-Term Fermat Exclusions and Derivative-Free Skolem
Zero-Exclusion). Let n ≥4 and m = n −1.
(a) Single-exponent O(n2) n-term Fermat exclusions via Sym2: Take D = 2, so M2 =
n
2

and w2 =
2
n−1M2 = n. For any prime power q = pe ≥M2, the residue-aligned exponent
N := 2q −1 ≡−1 (mod q) excludes non-constant solutions to AN
1 + · · · + AN
n = 0 (gcd = 1,
Ai ∈Fp[t]) off degree-≤2 Fp(tq)-hypersurfaces. In particular:
• Matched characteristic p = q (or p = 2, q = 2e): Choosing a prime q ∈[M2, 2M2) (by
Bertrand’s postulate) over Fq[t]—or q = 2e ∈[M2, 2M2) over F2[t]—excludes the single
exponent N = 2q−1 in the quadratic window n(n−2) < N < 2n(n−1) = O(n2) (Figure 2(b);
Certificate C05).
• Fixed arbitrary prime characteristic p ≥2: Choosing the smallest p-power q = pe ∈
[M2, pM2) excludes N = 2pe −1 < pn(n −1) = Op(n2) over Fp[t].
Comparison with Voloch / Brownawell–Masser: The classical truncated-Wronskian Fermat
theorem of Voloch [10, Theorem 1 and Corollary] (in characteristic p > 0, requiring linear
independence over Kp and nonvanishing of the classical Wronskian) and Brownawell–Masser
[2, Theorem A and Corollary 1] (in characteristic 0, under no vanishing proper subsum)
already excludes every N > n(n −2) simultaneously; the cubic value 1
2n(n −1)(n −2) is
only the naive untruncated S-unit bound.
Every Bertrand exponent in part (a) satisfies
N = 2q −1 ≥n(n −1) −1 > n(n −2) (sy m2_b er tr an d_ gt _v ol oc h_ qu ad in Lean 4.36.0),
so part (a) does not beat the classical quadratic threshold n(n −2) where Wronskians do not
vanish—its trade-off is working derivative-free in arbitrary characteristic p ≥2 at individual
residue-aligned exponents (and Remark 3 shows that over Fp[t], elementary cofactors already
reach N = q −1 ≥(n −1)2 −1 = n(n −2) under linear rank m alone).
(b) Derivative-free Skolem zero-exclusion in Fp[t]: Let uk = Pn
i=1 ciαk
i (k ∈Z≥1) be
an n-term exponential polynomial with ci, αi ∈Fp[t] \ {0}, Hα := maxi deg αi > 0, and
gcdi(ciαk
i ) = 1. For any prime power q = pe and D ≥1 with M =
D+m−1
m−1
 ≤q and
w = D
mM, if SymD(c1αk
1, . . . , cn−1αk
n−1) is linearly independent over Fp(tq) (a k-dependent
non-degeneracy hypothesis), then uk = 0 forces
w · kHα ≤δq(k mod q; SymD)
n
X
i=1
deg αi + w
n
X
i=1
deg ci + M(q −M).
(9)
Consequently, for each k ≡−1 (mod q) satisfying the k-dependent Sym2-independence and
gcd = 1 hypotheses at D = 2 (M2 =
n
2
 ≤q = pe, w2 = n), we have uk ̸= 0 whenever
k > 2q −n +
1
Hα
P deg ci + M2(q−M2)
nHα
.
Proof. (a) By Proposition A.6 in Appendix A (cf. [6, Theorem 3(a)]), δq(q −1; Sym2) = 2q −w2 =
2q −n. Since w2 = n, the genus-0 n-term Fermat inequality (Proposition A.7 in Appendix A; cf. [6,
Theorem 4]) forces nN < n δq(N mod q; Sym2), excluding N = 2q −1 whenever n(2q −n) ≤n(2q −
1), which holds for all n ≥1. Since M2 ≤q < 2M2 = n(n−1), we have n(n−2) < 2q−1 < 2n(n−1)
(sym2_interval_N_bound, sym2_bertrand_gt_voloch_quad, and cofactor_m2_eq_voloch_plus_one in
Lean 4.36.0; Certificate C05).
(b) Suppose uk = 0 and set H := maxi(deg ci + k deg αi) ≥kHα. Applying Proposition A.7 in
Appendix A (cf. [6, Theorem 4]; Birkhoff–Grothendieck permits the tighter constant −2
M
2
 ≤−
M
2
,
so −
M
2
 is strictly conservative) to Pn
i=1 ciαk
i = 0 gives wH ≤P
P∈P1 δSymD
q
(P) deg P −
M
2
. At
every finite place P, vP (ciαk
i ) = vP (ci)+kvP (αi), and δq(1; SymD) ≤P
j ej = w (in fact = w, since
M ≤q implies #{j : ej ≥s} ≤M −s ≤q −s, hence µq(1; SymD) = 0). Universal δq-subadditivity
9


(Proposition A.2) therefore gives δSymD
q
(P) ≤δq(k mod q; SymD) Pn
i=1 vP (αi) + w Pn
i=1 vP (ci). At
P = ∞, the k-overlap bound (Proposition A.1, together with monotonicity of t 7→t(q −1) −
t
2

on 0 ≤t ≤M ≤q) gives δSymD
q
(∞) ≤M(q −1) −
M
2
; summing over P ∈P1 and using
M(q −1) −2
M
2
 = M(q −M) (skolem_inf_slack_identity) yields (9). For D = 2 (M2 =
n
2
 ≤q,
w2 = n) and k ≡−1 (mod q), substituting δq(q −1; Sym2) = 2q −n (Proposition A.6) and
Pn
i=1 deg αi ≤nHα into (9) and dividing by nHα gives the stated threshold.
Remark 3 (Comparison with Elementary Cofactor Elimination and Scope of Skolem Exclusions).
Over the polynomial ring k[t] (K = k(t) over a perfect field k of characteristic p), the headline
Fermat and Skolem exclusions of Theorems 2 and 3 admit a strictly simpler elementary cofactor
proof requiring no auxiliary symmetric or iterated rank condition and no pairwise coprimality:
Let f1, . . . , fn ∈k[t] \ {0} satisfy gcd(f1, . . . , fn) = 1, h := maxi deg fi > 0, and Pn
i=1 cifN
i
= 0
with nonzero ci ∈k[t], assuming only that the n terms have linear rank m = n −1 over Kq. Write
N = Lq ± r (L, r > 0) and define
gi := cifr
i
(+),
gi := ci
Y
j̸=i
fr
j
(−).
In either case Pn
i=1 fLq
i gi = 0 with rank still m over Kq. Expanding each gi in the basis 1, t, . . . , tq−1
over k[tq] and selecting m independent coordinate rows yields an m × n matrix over k[tq] whose
signed m × m cofactor vector spans the 1-dimensional kernel and, since gcd(fLq
1 , . . . , fLq
n ) = 1 in
k[tq], equals a polynomial multiple of (fLq
i )n
i=1. Its maximum t-degree is therefore at least Lqh,
while taking m distinct digit rows loses at least 0 + 1 + · · · + (m −1) =
m
2
 in t-degree, giving
immediately
Lqh +
 
m
2
!
≤
n
X
i=1
deg ci +
(
mrh
(+),
m2rh
(−).
(10)
For constant coefficients (deg ci = 0), (10) excludes Lq ≥mr (+) and Lq ≥m2r (−) immediately
(arithmetic exclusions proved in Lean 4.36.0 as cofactor_plus_excludes and cofactor_minus_exc
ludes, and concrete polynomial divisibility verified in Certificate C14):
• Setting m = 3, q = 9 with minus sign (L, r) = (1, 1) and (2, 2) immediately excludes N = 8 and
N = 16 (cofactor_eliminates_N8_q9, cofactor_eliminates_N16_q9) under linear rank 3 alone
(weaker than V(1,1,2)-independence).
• Setting L = 2, r = 1 with q ≥
n
2
 gives 2q ≥n(n −1) > (n −1)2 = m2, immediately excluding
N = 2q −1 (cofactor_eliminates_2qm1_sym2) under linear rank m alone; taking q ≥m2 even
excludes N = q −1 (Figure 2(b)).
• For Skolem specialization k ≡−1 (mod q) (k = Lq−1, r = 1, minus sign) under the linear-rank-
m-over-Kq hypothesis together with gcd(α1, . . . , αn) = 1, (10) yields (k + 1 −m2)Hα +
m
2
 ≤
Pn
i=1 deg ci, removing both the Sym2-rank test and the extra M(q −M) slack term of (9). Note
that gcd(α1, . . . , αn) = 1 is incomparable to Theorem 3(b)’s gcdi(ciαk
i ) = 1 when deg ci > 0, so
the two Skolem hypotheses are distinct rather than nested.
Thus, for pure polynomial-ring Fermat and k ≡−1 (mod q) Skolem exclusions over Fp[t], ordinary
cofactors already suffice. What Theorems 1 and 2 contribute beyond (10) is place-by-place local Hall-
deficiency valuation accounting across all residues v mod q (not only N = Lq ± r), explicit Op,m(1)
worst-case local slopes on iterated towers, and arbitrary-genus GRR vector-bundle inequalities (5)
and (8) on curves of genus g ≥0. Finally, we emphasize that neither (9) nor (10) yields a general
Skolem decision procedure in Fp[t]: both apply only to restricted congruence classes modulo q
under non-degeneracy hypotheses.
10


1
2
3
4
5
6
7
8
Residue v mod 9 (characteristic p = 3, q = 9)
0
1
2
3
4
5
6
7
8
Normalized slope δ9/κ
v = 8: slope 3.50 →2.00
Eliminates N = 8 ( = n(n −2))
(a) Local Slope Profile of (1, 1, 2) ⊊Sym4
Linear (D = 1): v
Full Sym2 (M = 6 < 9)
Proper S4-subbundle (1, 1, 2) (M = 9 = q)
Brownawell--Masser (3
2) = 3
4
5
6
7
8
9
10
Number of Fermat terms n in AN
1 + … + AN
n = 0
0
20
40
60
80
100
Excluded Fermat exponent N
(b) Single-Exponent O(n2) Bounds vs.\ Classical n(n −2)
Thm 3(a) Sym2 Bertrand (N = 2q −1, single exp.)
Elementary cofactor (q ≥m2, N = q −1, Rem. 3)
Classical truncated-Wronskian n(n −2) (all N)
Figure 2: (a) Normalized local slope δ9/κ at q = 9 (char k = 3): proper S4-subbundle V(1,1,2) ⊊
Sym4 (M = 9 = q) reduces v = 8 from 3.50 (Sym2) to 2.00. (b) Single-exponent O(n2) Fermat
exclusions for n = 4, . . . , 10 (Sym2 Bertrand N = 2q −1 and elementary cofactor N = q −1 for
q ≥m2, Remark 3) compared directly against the classical quadratic truncated-Wronskian all-N
threshold n(n −2) of Voloch [10] and Brownawell–Masser [2].
5
S-Unit Sum-Escape and Coordinatewise-Ordered Valuation
Grids in Fp[t]
Theorem 4 (S-Unit Sum-Escape and Coordinatewise-Ordered Multi-Place Valuation Grids). Let
p ≥2 be prime.
(a) S-unit sum-escape bound via Mason–Stothers and Frobenius descent: Let S be a
finite set of closed places of P1
Fp containing ∞with deg S = R ≥3 and rank r = |S| −1, and
let A ⊂O∗
S ∩Fp[t] be any finite set of S-unit polynomials of maximum degree DA ≥1. Let
U3(p, S) := #{(u : v : w) ∈P2(O∗
S) : u + v = w, v/u /∈Fp(t)p} denote the number of primitive
3-term S-unit solutions. Then every primitive solution obeys H(u : v : w) ≤R −2 (giving
U3(p, S) ≤(p −1)(R −1)2r upon normalizing u monic, and exact U3(p, {0, 1, ∞}) = 6 for
every prime p ≥2), and
#
(a, b) ∈A × A : a + b ∈O∗
S ∩Fp[t]
	 ≤

U3(p, S)
⌊logp DA⌋+ 1
 + p −1

|A|,
(11)
with p −1 replaced by 1 when A consists of monic polynomials (and by 0 for non-proportional
pairs b/a /∈F×
p ).
(b) Coordinatewise-ordered valuation injection on structured r-generator S-unit grids:
Let π1, . . . , πr ∈Fp[t] (r ≥2) be pairwise coprime non-constant polynomials, let E1, . . . , Er ⊂
Z≥0 be finite exponent sets of sizes Lk = |Ek| ≥2, and form the structured r-generator S-unit
grid A := {Qr
k=1 πek
k : ek ∈Ek} (|A| = Qr
k=1 Lk). Restricting to coordinatewise-ordered pairs
(e, e′) ∈(Q Ek)2 with ek < e′
k for every 1 ≤k ≤r yields, unconditionally in every characteristic
p ≥2,
|A + A| ≥
r
Y
k=1
 
Lk
2
!
= 2−r|A|2
r
Y
k=1

1 −L−1
k

.
(12)
In particular, when each Ek = {0, 1, . . . , L−1} is an arithmetic progression, |A·A| = (2L−1)r <
2r|A| while |A + A| ≥2−r|A|2(1 −|A|−1/r)r = Ωr(|A|2) (Figure 3).
Proof. (a) Let (a, b) ∈A×A satisfy a+b = c ∈O∗
S. If b/a ∈F×
p , there are at most p−1 choices of b
per a (at most 1 if A is monic). Otherwise, dividing by g = gcd(a, b) ∈O∗
S gives a coprime relation
u + v = w in O∗
S with v/u /∈F×
p . Extracting the maximal pk-th root (0 ≤k ≤⌊logp DA⌋) yields a
primitive S-unit triple (u0, v0, w0) with v0/u0 /∈Fp(t)p. By the classical slope-1 Mason–Stothers
11


101
102
Structured grid size |AL| = L2 (log scale)
101
102
103
Sumset cardinality |AL + AL| (log scale)
(a) Structured S-Unit Grids (Coordinatewise Pairs)
Upper ceiling (
|A| + 1
2
) ∼1
2|A|2
Exact |AL + AL| on grid AL ⊂3[t]
Thm 4(b) ordered-pair grid bound 1
4|A|2(1 −|A|−1/2)2
General-set benchmark |A|6/5 (Bloom--Jones)
10
20
30
40
50
60
70
80
Grid size |AL| = L2
0
20
40
60
80
100
Pairs (a, b) ∈A2
L  with a + b ∈*
S  (%)
(b) S-Unit Sum-Escape Decay (S = {0, 1, ∞})
Thm 4(a) bound 6(⌊log3 DA⌋+ 1) + 1
|A|
Realized S-unit retention in 3[t] (U3 = 6)
Figure 3: (a) Exact sumset cardinality |AL + AL| on structured 2-generator S-unit grids AL =
{ti(t −1)j : 0 ≤i, j < L} ⊂F3[t] (|AL · AL| < 4|AL|) vs. the Theorem 4(b) coordinatewise-ordered
lower bound (with the general-set Bloom–Jones 6/5 curve plotted for reference). (b) Realized
S-unit retention fraction #{(a, b) : a + b ∈O∗
S}/|AL|2 under the Theorem 4(a) U3 = 6 bound.
theorem (Proposition A.4 in Appendix A; [9, 8]), H(u0 : v0 : w0) ≤R −2. Normalizing u0 to be
monic fixes the projective scaling; each of the r finite places of S has valuation in {0, . . . , R −2}
for u0 and for v0, leaving at most (R −1)r choices for u0 and (p −1)(R −1)r choices for v0 (with
w0 = u0 + v0 forced), hence U3(p, S) ≤(p −1)(R −1)2r. At S = {0, 1, ∞}, R = 3 forces H ≤1, so
monic u0 ∈{1, t, t −1}; direct case-by-case inspection over Fp (p ≥2) yields exactly 6 coprime
non-constant solutions (u0, v0, w0): (1, −t, 1 −t), (1, t −1, t), (t, −1, t −1), (t, 1 −t, 1), (t −1, 1, t),
and (t −1, −t, −1) (verified for p ∈{2, 3, 5, 7, 11} in Certificate C07). For fixed a ∈A, choosing
(u0 : v0 : w0) and k uniquely fixes g = a/upk
0
and b = gvpk
0 , proving (11).
(b) Let P := {(e, e′) ∈(Q Ek)2 : ek < e′
k for all 1 ≤k ≤r}, so |P| = Qr
k=1
Lk
2
, and define
Ψ : P →A + A by Ψ(e, e′) := Q πek
k + Q π
e′
k
k . For each 1 ≤k ≤r, pick an irreducible factor qk | πk
(mk := vqk(πk) ≥1). Pairwise coprimality gives vqk(Q πej
j ) = mkek < mke′
k = vqk(Q π
e′
j
j ), so by
the strict ultrametric inequality (ultrametric_strict_min_left), vqk(Ψ(e, e′)) = mkek, recovering
e = (e1, . . . , er) uniquely and hence e′ uniquely from Ψ(e, e′) −Q πek
k . Thus Ψ is injective, proving
(12) (grid_r_sumset_lb_identity, grid_r_product_linear).
Remark 4 (Scope of Theorem 4(b)). Theorem 4(b) is an elementary valuation-recovery argument
strictly scoped to coordinatewise-ordered pairs on structured product grids A = Qr
k=1{πek
k : ek ∈
Ek}. It illustrates that structured S-unit grids exhibit near-maximal sumset expansion alongside
linear product-set doubling, but it treats only such structured grids and does not improve the
general Bloom–Jones 6/5 sum-product theorem [1] for arbitrary finite subsets of Fp(t).
6
Iwasawa Split-to-Inert Transition, Non-Rational Cyclotomic
Relative-Inertia Bounds, and the Q(ζ36) Counterexample
We now study the splitting and relative-inertia behavior of primes in cyclotomic towers On = Z[ζpn]
(which form a Zp-tower above Q(ζp) for odd p, and above Q(i) for p = 2) and multi-prime
cyclotomic composita OM = Z[ζM] for non-rational algebraic-integer inputs. We emphasize at the
outset that the cyclotomic Cartier–Vandermonde determinant vanishes identically whenever b/a
lies in the lower cyclotomic subfield—in particular for every rational integer triple (a, b, c) ∈Z3
(Theorem 6(d))—so none of the results below yields a height bound over Z or a lift of shtukas to
Spec Z.
Theorem 5 (Exact LTE Split-to-Inert Phase Transition for Non-Rational Inputs in Cyclotomic
Towers). Let p ≥2 be prime, On = Z[ζpn] (n ≥1), Kn = Q(ζpn), and ℓ̸= p a rational prime.
12


(a) Odd primes p ≥3: Set mp(ℓ) := vp(ℓp−1 −1) ≥1. Then every prime ideal q | ℓof On−1
splits completely in On/On−1 for 2 ≤n ≤mp(ℓ), and is completely inert in On/On−1 for
every n ≥mp(ℓ) + 1.
(b) Prime p = 2 (with exact ℓ≡3 (mod 4) extra delay): If ℓ≡1 (mod 4) with m2(ℓ) :=
v2(ℓ−1) ≥2, then q | ℓsplits for 2 ≤n ≤m2(ℓ) and is completely inert for every n ≥
m2(ℓ) + 1. If ℓ≡3 (mod 4) with m2(ℓ) := v2(ℓ+ 1) ≥2, then ℓis inert at n = 2, splits for
3 ≤n ≤m2(ℓ) + 1, and is completely inert for every n ≥m2(ℓ) + 2.
(c) Finite-layer inertness on any finite prime set S ̸∋p (non-rational inputs): For
every finite set of rational primes S ̸∋p, choosing n ≥1 + maxℓ∈S mp(ℓ) (for p ≥3) or
n ≥2 + maxℓ∈S m2(ℓ) (for p = 2) renders every prime ℓ∈S completely inert in On/On−1.
Consequently, by Lemma 1 (at r = 1) and Proposition A.5 in Appendix A (cf. [6, Theorem 5]),
every non-rational algebraic-integer triple a + b = c in On with a ̸= 0, (a, b) = On, and
b/a /∈Kn−1 obeys the constant-1 inequality
Y
ℓ∈S
NKn/Q
Iℓ(abc)
 · NKn/Q
Padj
p (abc)
 ≤
Y
σ:Kn,→C
max(|σ(a)|, |σ(b)|)2,
capturing the full S-content ideal IS(abc).
Proof. Since ℓ̸= p is unramified in Kn, q | ℓis inert in On/On−1 iff ordpn(ℓ) = p ordpn−1(ℓ). For
odd p, let f1 = ordp(ℓ) | (p−1); since gcd(p, (p−1)/f1) = 1, vp(ℓf1 −1) = vp(ℓp−1 −1) = mp(ℓ) ≥1.
Lifting the Exponent gives vp(ℓf1pt −1) = mp(ℓ) + t for all t ≥0, so ordpn(ℓ) = f1 for 1 ≤n ≤
mp(ℓ) and f1pn−mp(ℓ) for n ≥mp(ℓ), proving (a). For p = 2: when ℓ≡1 (mod 4), LTE gives
v2(ℓ2t −1) = v2(ℓ−1) + t, proving the first case. When ℓ≡3 (mod 4), ℓ2 ≡1 (mod 8) with
v2(ℓ2 −1) = v2(ℓ−1) + v2(ℓ+ 1) = 1 + m2(ℓ), so ord4(ℓ) = 2 = ord8(ℓ) (inert at n = 2, splitting
at n = 3 because (Z/8Z)× ∼= C2 × C2) and LTE on ℓ2 gives ord2n(ℓ) = 2 for 2 ≤n ≤m2(ℓ) + 1
and 2n−m2(ℓ) for n ≥m2(ℓ) + 1, so inertia resumes at n ≥m2(ℓ) + 2, proving (b). Part (c)
follows immediately (concrete modular transitions for ℓ∈{3, 5, 7, 19} verified in Lean 4.36.0 as
ell19_Z3_transition–ell7_Z2_extra_delay; 1,402 LTE checks including 235 checks of the ℓ≡3
(mod 4) extra delay in Certificate C09; Figure 4(a)).
Now consider a multi-prime cyclotomic compositum M = Qr
k=1 pnk
k
(p1 < · · · < pr distinct
primes, nk ≥2), K = Q(ζM), OK = Z[ζM], and the r maximal pk-subfields K(k) = Q(ζM/pk) with
[K : K(k)] = pk. Cross-prime Galois inertia resonance occurs whenever pk | (pj −1) for some j ̸= k:
a prime ℓthat was inert in Q(ζp
nk
k )/Q(ζp
nk−1
k
) can split in K/K(k) (e.g., ℓ= 11 is inert in Z[i]/Z
yet splits in Z[ζ36]/Z[ζ18] since ord18(11) = 6 = ord36(11)).
Before stating Theorem 6, we verify explicitly the relative integral power basis, Galois transition
matrix, and local archimedean Hadamard normalization on each relative leg OK/OK(k) of a
multi-prime compositum (used in Proposition A.5 to establish the single-leg constant-1 inequality):
Lemma 1 (Relative Cyclotomic Leg Transfer to Pure Towers and Compositum Extensions). Let
M = Qr
k=1 pnk
k
(r ≥1, nk ≥2), K = Q(ζM), K(k) = Q(ζM/pk), and M′
k := M/pnk
k
(with M′
1 = 1
and Z[ζ1] = Z in the pure-tower case r = 1). Then for every k ∈{1, . . . , r}:
(i) Zero-carry relative integral power basis: Since gcd(pnk
k , M′
k) = 1, OK = Z[ζp
nk
k ] ⊗Z Z[ζM′
k] is
a free OK(k)-module of rank pk with power basis {1, ζp
nk
k , . . . , ζpk−1
p
nk
k
} (using ζpk
p
nk
k
= ζp
nk−1
k
∈
OK(k)).
(ii) Cyclic Galois action and ramification at pk: Gal(K/K(k)) = ⟨σk⟩∼= Z/pkZ fixes OK(k) and
sends σk(ζp
nk
k ) = ζpkζp
nk
k , so the transition matrix mapping power-basis coordinates (cr)pk−1
r=0
to
Galois conjugates (σj
k(α))pk−1
j=0
is Tk := (ζjr
pk)0≤j,r<pk · diag(1, ζp
nk
k , . . . , ζpk−1
p
nk
k
), of determinant
modulus ppk/2
k
at every complex embedding of K(k). Because pk ∤M′
k, Q(ζM′
k)/Q is unramified
at pk, so every prime P | pk of OK satisfies e(P/P ∩OK(k)) = pk, f = 1, and uniformizer
πk = 1 −ζp
nk
k .
13


(iii) Archimedean Hadamard bound: For any a, b ∈OK, let Ccyc
pk
∈Mpk(OK(k)) be the matrix
of OK(k)-coordinates of (apk−1, apk−2b, . . . , bpk−1) in the power basis of (i). At each of the
[K(k) : Q] = φ(M)/pk complex embeddings τ : K(k) ,→C, choose a fixed extension ˜τ : K ,→
C of τ; then the pk extensions of τ to K are σj := ˜τ ◦σj
k (0 ≤j < pk), and the j-th
row of ˜τ(TkCcyc
pk ) = ˜τ(Tk) τ(Ccyc
pk ) is (σj(apk−1−rbr))pk−1
r=0 , whose Euclidean norm is at most
√pk max(|σj(a)|, |σj(b)|)pk−1. Hence Hadamard’s inequality yields
ppk/2
k
|τ(det Ccyc
pk )| ≤
pk−1
Y
j=0
√pk max(|σj(a)|, |σj(b)|)pk−1
,
so ppk/2
k
cancels at every τ, and multiplying over all τ : K(k) ,→C gives
|NK(k)/Q(det Ccyc
pk )| ≤
Y
σ:K,→C
max(|σ(a)|, |σ(b)|)pk−1.
Proof. Since gcd(pnk
k , M′
k) = 1, the rings of integers of Q(ζp
nk
k ) and Q(ζM′
k) have coprime discrimi-
nants, yielding OK = Z[ζp
nk
k ] ⊗Z Z[ζM′
k] and OK(k) = Z[ζp
nk−1
k
] ⊗Z Z[ζM′
k]. Tensoring the rank-pk
power basis {1, ζp
nk
k , . . . , ζpk−1
p
nk
k
} of Z[ζp
nk
k ]/Z[ζp
nk−1
k
] with Z[ζM′
k] gives (i). Both the σk-action
(noting the DFT matrix satisfies ˜τ(Tk)˜τ(Tk)∗= pkIpk at every complex embedding ˜τ : K ,→C,
hence | det ˜τ(Tk)| = ppk/2
k
) and the unramifiedness of pk in Q(ζM′
k)/Q follow from gcd(pk, M′
k) = 1,
giving (ii). Part (iii) is then immediate from Hadamard’s determinant inequality applied row-by-row
to ˜τ(TkCcyc
pk ) at each τ : K(k) ,→C.
Theorem 6 (Compositum Resonance-Delay Law, Per-Leg and Convex-Combination Bounds, and
Rational-Triple Vanishing). Let M = Qr
k=1 pnk
k
(r ≥2, p1 < · · · < pr distinct primes, nk ≥2),
K = Q(ζM), K(k) = Q(ζM/pk), and for any prime ℓ∤M define the cross-prime resonance delay
ρk(ℓ) := max
j̸=k vpk
 ordpj(ℓ)
 ≤δk := max
j̸=k vpk(pj −1).
(a) Exact resonance-delay criterion: A prime ideal q | ℓof OK(k) is inert in OK/OK(k) iff:
• nk ≥mpk(ℓ) + ρk(ℓ) + 1 (when pk ≥3, or pk = 2 with ℓ≡1 (mod 4));
• nk = 2 with ρk(ℓ) = 0, or nk ≥m2(ℓ)+max(1, ρk(ℓ))+1 (when pk = 2 with ℓ≡3 (mod 4)).
(b) Resonance-free prime tuples and exponential escape collapse: Whenever δk = 0 for
all 1 ≤k ≤r (i.e., pk ∤(pj −1) for all k ̸= j, e.g. {3, 5}, {3, 5, 17}, {3, 5, 17, 23}), ρk(ℓ) = 0
identically for all ℓ∤M, the r legs are independent, and the Chebotarev density of rational
primes escaping all r legs is Qr
k=1 p−(nk−1)
k
(for {32, 52, 172, 232}, density 1/5865 ≈0.017%
with 0/299 primes ℓ≤2000 escaping; Figure 4(b)).
(c) Per-leg and convex-combination relative-inertia inequality (non-rational inputs):
Let a, b, c ∈OK satisfy a ̸= 0, a + b = c, and (a, b) = OK. For any leg k ∈{1, . . . , r} such that
b/a /∈K(k), Lemma 1 and Proposition A.5 (cf. [6, Theorem 5]) yield
LHSk(a, b, c) :=
Y
ℓ∤M
ℓinertk
NK/Q
Iℓ(abc)
 · NK/Q
Padj
pk (abc)
 ≤
Y
σ:K,→C
max(|σ(a)|, |σ(b)|)2, (13)
where Iℓ(abc) is the ℓ-part of (abc)OK and Padj
pk (abc) = Q
P|pk PvP(abc)−1pk∤vP(abc). Consequently,
for any real convex weights α1, . . . , αr ≥0 with Pr
k=1 αk = 1 such that b/a /∈K(k) for every k
with αk > 0,
r
Y
k=1
LHSk(a, b, c)αk =
Y
ℓ∤M
NK/Q
Iℓ(abc)
P
k: ℓinertk αk ·
r
Y
k=1
NK/Q
Padj
pk (abc)
αk
≤
Y
σ:K,→C
max(|σ(a)|, |σ(b)|)2,
(14)
14


attained trivially on the unit triple 1+(−ζ36) = 1−ζ36 in Z[ζ36] (since 36 is not a prime power,
1 −ζ36 is a unit in Z[ζ36]; Certificate C11 additionally checks 8 non-unit algebraic-integer pairs
across both legs). One may optimize α for any single prime ℓ(or any single leg k), never
simultaneously replacing the convex exponents by the indicator 1∃k: ℓinertk of the full union
across distinct legs (Proposition 1).
(d) Exact Galois-descent barrier and identical vanishing on rational triples: Conversely,
if b/a ∈K(k), then the conjugate rows are proportional and det Ccyc
pk (Sympk−1(a, b)) = 0
identically. In particular, for every rational triple (a, b, c) ∈Z3, b/a ∈Q ⊂K(k) for every
k, so det Ccyc
pk
= 0 identically on all legs. Hence (13)–(14) apply strictly to non-rational
algebraic-integer inputs and yield no new integer height bound over Z and no lift of shtukas to
Spec Z.
Proof. (a) By CRT, ordM(ℓ) = lcm1≤j≤r ordp
nj
j (ℓ), whereas
ordM/pk(ℓ) = lcm

ordp
nk−1
k
(ℓ), lcmj̸=k ordp
nj
j (ℓ)

.
Thus pk ordM/pk(ℓ) = ordM(ℓ) holds if and only if
vpk
 ordp
nk
k (ℓ)
 > max

vpk
 ordp
nk−1
k
(ℓ)
, max
j̸=k vpk
 ordp
nj
j (ℓ)

.
Since ordp
nj
j (ℓ)/ ordpj(ℓ) is a power of pj coprime to pk for j ̸= k, the inner maximum equals
ρk(ℓ) ≤δk. Combining with Theorem 5 proves (a) (5,708 leg checks in Certificate C10).
(b) Because r ≥2 and δk = 0 requires pk ∤(pj −1) for all j ̸= k, every prime pk in a resonance-
free tuple is necessarily odd (since 2 | (pj −1) for every odd prime pj). For any odd prime pk, the
pk-Sylow subgroup of (Z/pnk
k Z)× is cyclic of order pnk−1
k
and therefore contains a unique subgroup
of order pk, namely ker((Z/pnk
k Z)× ↠(Z/pnk−1
k
Z)×). Hence an element ℓ∈(Z/pnk
k Z)× fails to
satisfy ordp
nk
k (ℓ) = pk ordp
nk−1
k
(ℓ) if and only if its pk-Sylow component is trivial—equivalently
ℓpk−1 ≡1 (mod pnk
k )—cutting out a subgroup of exact index pnk−1
k
(for example, at pk = 3, nk = 3,
only ℓ≡±1 (mod 27), 2 of 18 units, escape layer n = 3; escape_count_mod27_exact). Since
ρk(ℓ) = 0 identically, CRT and Chebotarev’s theorem imply that escaping all r legs cuts out a
subgroup of (Z/MZ)× of exact index Qr
k=1 pnk−1
k
, giving the stated density.
(c) Applying Lemma 1 and Proposition A.5 to leg k separately yields (13). Whenever b/a /∈K(k)
for every k with αk > 0 (in particular, for all convex weights when b/a /∈Sr
k=1 K(k)), raising (13)
to αk ≥0 by monotonicity of x 7→xαk and multiplying over k = 1, . . . , r with Pr
k=1 αk = 1 directly
yields (14) (integer-exponent version formalized in Lean 4.36.0 as compositum_integer_weight_r_
legs). Sharpness 1 = 1 on both legs of Z[ζ36] and exact zero-float Gram–Hadamard inequalities on
8 non-rational pairs are verified in Certificate C11.
(d) If b/a ∈K(k), then σk(b/a) = b/a, so σi
k(a)σj
k(b) −σj
k(a)σi
k(b) = 0 for all 0 ≤i < j < pk,
forcing det Ccyc
pk (Sympk−1(a, b)) = 0 identically by the Vandermonde factorization in Proposition A.5
(proportional-column 2 × 2 and 3 × 3 integer determinant vanishing verified in Lean 4.36.0 as
det2Int_proportional_cols_zero, det3Int_proportional_cols_zero; 25 coprime rational pairs
verified in Certificate C14).
Proposition 1 (Explicit Counterexample in Q(ζ36) to Simultaneous Multi-Leg Union Prime
Capture). In the degree-12 cyclotomic compositum K = Q(ζ36) (M = 22 · 32, with p1 = 2, p2 = 3;
throughout this proposition we index legs by their prime p ∈{2, 3}, writing K2 := Q(ζ18) = K(1),
K3 := Q(ζ12) = K(2), i = ζ9
36, and ζ9 = ζ4
36), let
a := 1 + 7i,
b := −1 + 7ζ9,
c := a + b = 7(i + ζ9) ∈Z[ζ36].
(15)
Then:
15


(i) a, b, c satisfy all hypotheses of Theorem 6(c): NK/Q(a) = 26·512, NK/Q(b) = 32·372·10632, and
NK/Q(c) = 712, so gcd(NK/Q(a), NK/Q(b)) = 1 and (a, b) = OK; both non-descent conditions
b/a /∈K2 and b/a /∈K3 hold, with exact nonzero leg determinant norms |NK2/Q(det Ccyc
2
)| =
13,881,758,457 and |NK3/Q(det Ccyc
3
)| = 216,270,112,515,625,000,000.
(ii) Among the unramified primes dividing NK/Q(abc) (ℓ∈{5, 7, 37, 1063}), ℓ= 5 is inert only in leg
3 (ord36,18,12(5) = (6, 6, 2)), ℓ= 1063 is inert only in leg 2 (ord36,18,12(1063) = (2, 1, 2)), ℓ= 7
is inert in both legs (ord36,18,12(7) = (6, 3, 2)), and ℓ= 37 splits in both legs (ord36,18,12(37) =
(1, 1, 1)).
(iii) Every embedding σ : K ,→C satisfies |σ(a)|2 = 50 and |σ(b)| ≤8, so the exact archimedean
right-hand side R(a, b) := Q
σ:K,→C max(|σ(a)|, |σ(b)|)2 satisfies the pure-integer two-sided
bound
B−:= 5012 = 244,140,625,000,000,000,000 ≤R(a, b)
≤4,722,366,482,869,645,213,696 = 824 =: B+.
Both ramified adjustment factors are trivial: in Q(ζ36), (2) = P2
2 with f(P2/2) = ord9(2) =
6 (NK/Q(P2) = 26) and (3) = P6
3 with f(P3/3) = ord4(3) = 2 (NK/Q(P3) = 32), so
NK/Q(a) = 26 · 512 gives vP2(a) = 1 and NK/Q(b) = 32 · 372 · 10632 gives vP3(b) = 1. Hence
vP(abc) −1p∤vP(abc) = 0 at both ramified primes and NK/Q(Padj
p (abc)) = 1 for p ∈{2, 3}, so
the exact full left-hand sides LHSp=2(a, b, c) = X2 and LHSp=3(a, b, c) = X3 of (13) both lie
strictly below B−≤R(a, b):
X2 := 712 · 10632 = 15,640,225,457,226,769 < B−≤R(a, b),
X3 := 512 · 712 = 3,379,220,508,056,640,625 < B−≤R(a, b),
yet the simultaneous union of unramified inert primes across both legs violates B+ ≥R(a, b)
by more than a factor of 808:
lcm(X2, X3) = 512 · 712 · 10632 = 3,818,414,418,268,254,150,390,625
> 4,722,366,482,869,645,213,696 = 824 ≥R(a, b).
(16)
Proof. (i) Since [K : Q(i)] = 6 and NQ(i)/Q(1+7i) = 1+49 = 50 = 2·52, we have NK/Q(a) = 506 =
26 · 512. Since [K : Q(ζ9)] = 2 and Φ9(x) = x6 + x3 + 1, we have NQ(ζ9)/Q(−1 + 7ζ9) = 76Φ9(1/7) =
1+73+76 = 117,993 = 3·37·1063, so NK/Q(b) = 32·372·10632. Finally, i+ζ9 = ζ4
36(1+ζ5
36) is a unit
in Z[ζ36] (since ζ5
36 is a primitive 36th root of unity and Φ36(−1) = 1), so NK/Q(c) = 712. Hence
gcd(NK/Q(a), NK/Q(b)) = 1, implying (a, b) = OK. Because σ2 ∈Gal(K/K2) fixes ζ9 and maps
i 7→−i, while σ3 ∈Gal(K/K3) fixes i and maps ζ9 7→ζ3ζ9, neither fixes b/a, so b/a /∈K2 ∪K3.
The exact leg determinant norms and zero-float Gram–Hadamard checks are verified directly via
Bareiss integer determinants in Certificate C13.
(ii) Direct modular arithmetic gives ord36(5) = 6 = ord18(5) vs. ord12(5) = 2 (inert only in
leg 3); ord36(1063) = 2 = ord12(1063) vs. ord18(1063) = 1 (inert only in leg 2); ord36(7) = 6,
ord18(7) = 3, ord12(7) = 2 (inert in both); and 37 ≡1 (mod 36) (splits in both).
(iii) At every embedding σ : K ,→C, |σ(a)|2 = |1 ± 7i|2 = 50 and |σ(b)| ≤1 + 7 = 8,
yielding the exact two-sided bound 5012 ≤R(a, b) ≤824.
Direct integer comparison gives
X2 < X3 < 5012 ≤R(a, b) ≤824 < lcm(X2, X3) = 512 ·712 ·10632, proving (16) (formally proved in
Lean 4.36.0 as counterexample_Z36_leg2_within_bound, counterexample_Z36_leg3_within_bound,
counterexample_Z36_union_exceeds_archimedean, counterexample_Z36_union_ratio_gt_808, and
counterexample_lcm_exceeds_bound; illustrated in Figure 5).
16


n = 2
n = 3
n = 4
n = 5
Iwasawa tower height n (n = ℤ[ζpn])
20
30
40
50
60
70
80
90
100
Primes ℓ≤2000 inert at layer n (%)
p = 2, ℓ≡3 (mod 4):
splits n = 3 (C2 × C2)
(a) Iwasawa LTE Split-to-Inert Transition
ℤ2-tower n/n −1
ℤ3-tower n/n −1
ℤ5-tower n/n −1
22 ⋅32
(res.)
32 ⋅72
(res.)
32 ⋅52
(free)
33 ⋅72
(shift)
32 ⋅52
⋅172 (free)
32 ⋅52
⋅172 ⋅232
0
5
10
15
20
25
Primes escaping all legs (%)
23.9%
16.7%
10.0%
4.8%
6.0% 6.7%
3.3%
1.6%
0.7% 0.4%
0.0% 0.0%
(b) Compositum Resonance Penalty vs Free Collapse
Realized escape rate (ℓ≤2000)
Independent product ∏p−(nk −1)
k
Figure 4: (a) Exact Iwasawa split-to-inert phase transition for primes ℓ≤2000 across layers
n = 2, . . . , 5 in Z2-, Z3-, and Z5-towers (highlighting the p = 2, ℓ≡3 (mod 4) non-cyclic dip
at n = 3). (b) Realized escape rate across resonant vs. resonance-free multi-prime composita:
resonance inflates 22 · 32 and 32 · 72, while resonance-free tuples collapse to 0.0% (0/299 primes
ℓ≤2000) at 32 · 52 · 172 · 232.
0
5
10
15
20
25
30
log10 (value) for a = 1 + 7i, b = −1 + 7ζ9, c = 7(i + ζ9) ∈ℤ[ζ36]
Leg p1 = 2 (K/K(2)): 712 ⋅10632
Convex α = (1
2, 1
2): √LHS2 LHS3
Leg p2 = 3 (K/K(3)): 512 ⋅712
Archimedean bound: 824
Simultaneous union (INVALID): 512 ⋅712 ⋅10632
1.56 × 1016 (valid)
2.30 × 1017 (valid)
3.38 × 1018 (valid)
4.72 × 1021 (ceiling)
3.82 × 1024 ( > 808 × 824!)
Counterexample in ℚ(ζ36): Per-Leg \& Convex Bounds Hold, Simultaneous Union Fails ( > 808 × )
Figure 5: Visualizing Proposition 1 for a = 1 + 7i, b = −1 + 7ζ9, c = 7(i + ζ9) ∈Z[ζ36]:
both individual per-leg unramified products and every convex combination lie strictly below the
archimedean ceiling 824, whereas the simultaneous union 512 · 712 · 10632 exceeds 824 by > 808×.
7
Formal Verification, Exact Certification, and Trust Boundary
The computational and combinatorial components of this manuscript are verified across three
layers on Linux ovh-compute (Lean 4.36.0 and Python 3.12.3), while every background proposition
invoked in the main proofs is proved in full in Appendix A and cataloged in Table 1:
1. Pure Init-only Lean 4.36.0 (lean/IteratedCartierCompositum.lean): 70/70 constructive
theorems compile with -DwarningAsError=true, 0 errors, 0 warnings, 0 sorry, 0 Classical.
choice, and 0 native_decide. Every single theorem (70/70) is audited via #print axioms
(logged in data/lean_axioms_audit.txt; dependencies are at most propext and Quot.sound).
The 70 declarations consist of 36 substantive inductive, defect, cofactor, determinant, and
counterexample proofs—including general deltaQ upper bounds (tower_uniform_O1_delta_b
ound), the inductive tail-sum recurrence tower_tail_ge, concrete hallDef/deltaQ values on
computable towerExps lists for (p, k) ∈{(2, 2), (2, 3), (3, 2), (3, 3), (5, 2)}, V(1,1,2) exact defects
and −72 GRR cancellation, Bertrand/cofactor arithmetic inequalities, structured grid binomial
identities, concrete modular LTE/resonance/mod-27 escape witnesses, integer-exponent r-leg
product bounds, 2 × 2 and 3 × 3 proportional-column integer determinant vanishing, and the
integer/modular verification of Proposition 1—together with 34 elementary arithmetic, order,
or decide/rfl helper lemmas (e.g. ultrametric_strict_min_left, compositum_max_leg_le). It
does not formalize schemes, Grothendieck–Riemann–Roch, general LTE, Chebotarev density,
or the full analytic/algebraic proofs in Appendix A.
17


2. Exact-Q/Z verifier (src/verify_iterated_cartier_exact.py): 14/14 certificates (C01–C14)
pass under Python 3.12.3 (fixed RNG seed 20261210 for the sampled counts in C02 and
C04), machine-enforced by the AST guard AST_AUDIT=(0,0,0) (verifying 0 float literals, 0
float()/non-integer-math/negative-exponent calls, and 0 / or /= true-division nodes). In C13,
leg determinants are computed in the relative integral power bases {1, ζ36} and {1, ζ36, ζ2
36},
which differ from {1, i} and {1, ζ9, ζ2
9} by units in OK(k) and hence preserve |NK(k)/Q(det Ccyc
pk )|
identically. The script writes data/certificates/MANIFEST.json (indexing the exact SHA-256
of each C01.json–C14.json) and data/verification_report.json. The exact file SHA-256
digests (matching MANIFEST.sha256 1:1) are:
• data/verification_report.json:
214bc5cb5e6ab470a0bba8d2252f90626c705736cdcae38977e51b7ad4f4e47b
• data/certificates/MANIFEST.json:
7872461b0d5ad38255b10bd11f30be2a9e8a13c49d4243872fadf178a2f18e12
• lean/IteratedCartierCompositum.lean:
728c638a4e81b7affddeb492dd60401c43f2c9e70dbd13907121d8053d8b3929
• data/lean_axioms_audit.txt:
ae3f3c3c17438a7c6fe1dd24112449dc273bc8753c20e984d2285839af940dd3
3. Adversarial pytest suite (tests/test_iterated_cartier_adversarial.py): 77/77 tests pass,
covering all six theorems, cofactor bounds, LTE p = 2, ℓ≡3 (mod 4) extra delay across 6
primes, rational-triple zero-determinant vanishing, the Q(ζ36) counterexample (Proposition 1),
and AST float-injection rejection.
8
Scope Boundaries and Open Questions
The results and counterexample above delineate three clean open problems strictly within positive-
characteristic function fields and non-rational algebraic number fields:
1. Hybrid Frobenius-Twisted Bundles for m > p: When m > p (e.g., n = 5, m = 4 in
characteristic p = 3), Tp,k exceeds rank pk. Do hybrid GLm(Fp)-invariant bundles Symd0(stdm)⊗
F ∗
pe(Symd1(stdm)) (after saturation when M < q) achieve Op,m(1) worst-case local slopes
uniformly for m > p?
2. General Rank-r S-Unit Additive Energy in Fp[t]: Theorem 4(b) establishes quadratic
sumset size only on coordinatewise-ordered pairs of structured r-generator S-unit grids. Ex-
tending Derksen–Masser [3] and Koymans–Pagano [7], what sharp additive-energy bounds hold
for arbitrary finite subsets A ⊂O∗
S?
3. Sharp Multi-Leg Tradeoffs for Non-Rational Algebraic Integers in Cyclotomic
Composita: Proposition 1 proves that simultaneous union capture across distinct legs of
a compositum fails in general, whereas Theorem 6(c) guarantees every convex combination
P αk = 1. For non-rational algebraic-integer triples in OM with b/a /∈S
k K(k), what is the
largest exponent θ(M) ≤1 (beyond the convex bound) achievable on the union of inert primes
across r legs?
A
Self-Contained Proofs of Background Propositions
To make the proofs of all main theorems self-contained without depending on unrefereed working
papers, we record concise, complete proofs of all eight background propositions invoked across
Theorems 1–6 (with prior attribution to [9, 8, 5, 6]).
Proposition A.1 (k-Overlap Defect Bound; cf. [5]). Let q ≥2 and r = (r1, . . . , rM) ∈{0, . . . , q −
1}M (M ≤q) have exactly k := M+ ≤q nonzero entries. Then δq(r) ≤k(q −1) −
k
2
.
18


Result
Proved in Init-only
Lean 4.36.0 (70/70 audited)
Proved in text & certified
in exact-Q/Z (C01–C14)
Background
propositions (proved
in Appendix A)
Thm 1 & Rem. 1
(Iterated Tp,k)
tower_uniform_O1_delta
_bound on deltaQ, inductive
recurrence tower_tail_ge,
algebraic cancellation, 5 concrete
hallDef/deltaQ checks,
k = 2 algebra
Field-tower basis, saturation
(Rem. 1), GRR degree, link of
Tk(j) to µpk; C01: 16 + 16
regimes; C02: 34 Tower-Law
⇐⇒+ 27 F3[t] sums
Prop. A.1 (k-overlap),
Prop. A.3 (DVR bound),
Prop. A.8 (m = p = 2
exact slope 1)
Thm 2 & Rem. 2
(V(1,1,2))
Rank 9, weight 10, κ = 4, exact
hallDef/deltaQ at
q = 9, v = 7, 8, computed Sym2
comparison, N = 8, 16 defect
inequalities, −72 GRR
cancellation
Z-unimodular B4 (det = +1),
GRR in text; C03: 9 Q-orbits
(exact 2 proper κ > 0 at
D = 4), det = +1, 6 primes
mod-p; C04: 19 F3[t] sums
Prop. A.3 (DVR bound),
Prop. A.2
(δq-subadditivity)
Thm 3 & Rem. 3
(Fermat, Skolem,
Cofactors)
Sym2 size,
sym2_interval_N_bound,
sym2_bertrand_gt_voloc
h_quad, cofactor_m2_eq_v
oloch_plus_one, Skolem
slack, cofactor (+)/(−)
arithmetic contradictions
Bertrand’s postulate,
polynomial cofactor degree
proof (Rem. 3); C05: n = 4..10
vs. n(n −2); C06: 5 symbolic +
4 above-threshold F7 (Sym2
rank 6); C14: 10 cofactor +
F3[t] divisibility
Prop. A.1 (k-overlap at
∞), Prop. A.2
(δq-subadditivity),
Prop. A.6
(δq(q −1; Sym2) = 2q −n),
Prop. A.7 (g = 0 SymD
bound via
Birkhoff–Grothendieck)
Thm 4 & Rem. 4
(S-unit grids)
Ultrametric strict min, exact
2rL
2
r = (L(L −1))r, linear
|A · A| < 2r|A|
Frobenius descent, U3 = 6
enumeration, valuation
injection on grids; C07: U3 = 6
(5 primes) + 4 grids; C08: 7
structured grids
Prop. A.4 (classical
Wronskian
Mason–Stothers
H ≤R −2; [9, 8])
Thm 5
(Cyclotomic LTE)
Concrete modular transitions for
ℓ∈{3, 5, 7, 19} (incl. p = 2, ℓ≡3
(mod 4) delay)
Full LTE proof in text
(classical decomposition
groups); C09: 1,402 LTE
checks (235 for p = 2, ℓ≡3
(mod 4))
Prop. A.5 (single-leg
constant-1 cyclotomic
bound)
Lem. 1, Thm 6 &
Prop. 1
(Compositum &
Q(ζ36) CE)
Resonance witnesses (ℓ= 11, 7),
tuple {3, 5, 17, 23}, mod-27
escape count, integer-exponent
r-leg bound, 2 × 2/3 × 3
proportional det= 0, Q(ζ36) CE
arithmetic
Relative leg-transfer (Lem. 1),
CRT/cyclic-Sylow proof,
Prop. 1; C10: 5,708 checks; C11:
8 Z[ζ36] pairs; C13: full Q(ζ36)
CE; C14: 25 rational det= 0
Prop. A.5 (single-leg
DFT–Hadamard bound
via Lem. 1)
Table 1: Trust boundary separating constructive Init-only Lean 4.36.0 proofs (70/70 theorems,
all 70/70 axiom-audited, 0 sorry, 0 Classical.choice), proofs and exact-Q/Z certificates in this
bundle (14/14, syntactic guard AST_AUDIT = (0, 0, 0)), and all eight background propositions
proved in full in Appendix A.
Proof. Let µ := µq(r) and as := #{j : rj ≥s} for 1 ≤s < q.
By definition of µ, as ≤
min(k, q −s + µ), and since as ≤k we have µ ≤k −1 (for k = 0 the bound is 0 ≤0). Splitting
the sum PM
j=1 rj = Pq−1
s=1 as at s0 := q −k + µ gives
q−1
X
s=1
as ≤k(q −k + µ) +
k−1
X
t=µ+1
t = k(q −k) + kµ +
 
k
2
!
−
 
µ + 1
2
!
.
Subtracting qµ yields δq(r) ≤k(q −1) −
k
2
 −µ(q −k) −
µ+1
2
 ≤k(q −1) −
k
2
.
Proposition A.2 (Universal δq-Subadditivity; cf. [6]). For any q ≥2 and residue tuples r, r′ ∈
{0, . . . , q −1}M (M ≤q), let r′′ = ((rj + r′
j) mod q)M
j=1. Then δq(r′′) ≤δq(r) + δq(r′).
Proof. Let c := #{j : rj + r′
j ≥q} be the carry count, so P r′′
j = P rj + P r′
j −qc. It suffices
to prove µq(r) + µq(r′) ≤µq(r′′) + c. If either µq(r) = 0 or µq(r′) = 0, say µq(r′) = 0 and
µq(r) = #{rj ≥s1} −(q −s1) > 0: every j with rj ≥s1 either wraps (rj + r′
j ≥q) or has
r′′
j = rj + r′
j ≥s1, so #{rj ≥s1} ≤c + #{r′′
j ≥s1}, giving µq(r) ≤c + µq(r′′). Now assume
µq(r) = #{rj ≥s1}−(q −s1) > 0 and µq(r′) = #{r′
j ≥s2}−(q −s2) > 0. Case 1 (s1 +s2 ≤q): If
s1 + s2 < q, set s := s1 + s2 ∈{2, . . . , q −1}; every j with both rj ≥s1 and r′
j ≥s2 either wraps or
has r′′
j ≥s. Since #{rj ≥s1} + #{r′
j ≥s2} ≤M + #{rj ≥s1 and r′
j ≥s2} ≤q + c + #{r′′
j ≥s},
19


subtracting (q−s1)+(q−s2) = 2q−s gives µq(r)+µq(r′) ≤c+#{r′′
j ≥s}−(q−s) ≤c+µq(r′′). If
s1+s2 = q, every j with both rj ≥s1 and r′
j ≥s2 wraps, so #{rj ≥s1}+#{r′
j ≥s2} ≤M+c ≤q+c,
and subtracting (q −s1) + (q −s2) = q gives µq(r) + µq(r′) ≤c. Case 2 (s1 + s2 > q): Set s :=
s1 +s2 −q ∈{1, . . . , q −2}. For each index j, compare f(j) := 1rj≥s1 +1r′
j≥s2 −1r′′
j ≥s −1rj+r′
j≥q: if
rj +r′
j < q, at most one of rj ≥s1, r′
j ≥s2 holds, and when one holds r′′
j = rj +r′
j ≥min(s1, s2) > s,
so f(j) ≤0; if rj + r′
j ≥q, then both holding forces r′′
j = rj + r′
j −q ≥s, so again f(j) ≤0.
Summing over j = 1, . . . , M gives #{rj ≥s1} + #{r′
j ≥s2} ≤#{r′′
j ≥s} + c; subtracting
(q −s1) + (q −s2) = q −s yields µq(r) + µq(r′) ≤µq(r′′) + c.
Proposition A.3 (Local Hall-Deficiency DVR Valuation Bound; cf. [5]). Let R ⊂S be a totally
ramified extension of DVRs of degree q ≥2 with uniformizers πR of R and π of S (vS(πR) = q)
such that S is a free R-module with basis {1, π, . . . , πq−1} (for example, R = Oq
X,P ⊂S = OX,P
for a smooth curve X/k over a perfect field k of characteristic p > 0 with q = pe, or R = OK′,p ⊂
S = OK,P in Lemma 1 with q = pk and π = 1 −ζp
nk
k ). Let g1, . . . , gM ∈S (M ≤q) have
vS(gj) = qaj + rj (0 ≤rj < q), and write gj = Pq−1
i=0 ci,jπi with ci,j ∈R. Then every M × M
minor ∆of the q × M matrix (ci,j)0≤i<q, 1≤j≤M obeys q vR(∆) ≥PM
j=1 vS(gj) −δq(r).
Proof. Factoring πaj
R from column j replaces gj by ˜gj := π−aj
R
gj of S-valuation rj and shifts
vR(∆) by PM
j=1 aj. Because the q terms ci,jπi have distinct S-valuations q vR(ci,j) + i modulo q,
vS(˜gj) = rj forces q vR(˜ci,j)+i ≥rj for all i, hence πR | ˜ci,j whenever i < rj. Thus any column with
rj ≥s has at most q −s rows i ∈{s, . . . , q −1} where ˜ci,j can be a unit in R. In any permutation
term of any M ×M minor of (˜ci,j), at most q −s of the #{j : rj ≥s} columns with rj ≥s can pick
unit entries, forcing at least max(0, #{j : rj ≥s} −(q −s)) entries divisible by πR. Maximizing
over 1 ≤s < q gives vR( ˜∆) ≥µq(r), hence q vR(∆) ≥PM
j=1 qaj +qµq(r) = PM
j=1 vS(gj)−δq(r).
Proposition A.4 (Classical Slope-1 Mason–Stothers Bound; [9, 8]). Let X/k be a smooth projective
curve of genus g over a perfect field k of characteristic p > 0, and let u, v, w ∈H0(X, L) (deg L =
H > 0) satisfy u + v = w with no common zero and v/u /∈k(X)p. Writing S := {P ∈X :
vP (uvw) > 0}, we have H ≤deg S + 2g −2 (in particular H ≤R −2 when X = P1).
Proof. Since v/u /∈k(X)p, d(v/u) ̸= 0, so the Wronskian differential ω := u dv −v du ∈
H0(X, L⊗2 ⊗Ω1
X) is nonzero (equivalently ω = u dw −w du = w dv −v dw). At every closed point
P ∈X, omitting a unit coordinate shows vP (ω) ≥vP (u) + vP (v) + vP (w) −1P∈S. Summing over
P ∈X yields 3H −deg S ≤deg(L⊗2 ⊗Ω1
X) = 2H + 2g −2, i.e. H ≤deg S + 2g −2.
Proposition A.5 (Single-Leg Cyclotomic Cartier–Vandermonde Inequality; cf. [6]). In the setting
of Lemma 1 (and likewise for a pure cyclotomic step On/On−1), let p := pk, K′ := K(k), σ := σk,
and let a, b, c ∈OK satisfy a ̸= 0, a + b = c, (a, b) = OK, and b/a /∈K′. Let Ccyc
p
∈Mp(OK′)
be the matrix of OK′-coordinates of (ap−1, ap−2b, . . . , bp−1) in the power basis {1, ζpnk, . . . , ζp−1
pnk }.
Then det Ccyc
p
̸= 0 and (13) holds.
Proof. By Lemma 1(ii), left-multiplying Ccyc
p
by the transition matrix
T := (ζjr
p )0≤j,r<p · diag(1, ζpnk, . . . , ζp−1
pnk )
produces the conjugate matrix (σj(ap−1−rbr))0≤j,r<p, whose determinant is the homogeneous
Vandermonde product Q
0≤i<j<p(σi(a)σj(b) −σj(a)σi(b)). Since b/a /∈K′ and [K : K′] = p is
prime, σi(b/a) ̸= σj(b/a) for 0 ≤i < j < p, so det Ccyc
p
̸= 0. For any prime q ∤M of OK′
inert in OK/OK′ (so Q := qOK is prime with NK/Q(Q) = NK′/Q(q)p), since (a, b) = OK at
most one of a, b, c is divisible by Q; using the unimodular substitution c = a + b in Symp−1 if
Q | c, we may assume Q | b with vQ(b) = vQ(abc) =: v. Then qrv divides column r of Ccyc
p
(0 ≤r < p), so q(p
2)v | det Ccyc
p
, contributing NK′/Q(q)(p
2)v = NK/Q(Q)
p−1
2 v to |NK′/Q(det Ccyc
p
)|.
For any prime P | p of OK lying over p := P ∩OK′, Lemma 1(ii) gives e(P/p) = p, f(P/p) = 1
(so NK/Q(P) = NK′/Q(p)), and uniformizer πk = 1 −ζpnk; since ζpnk = 1 −πk, the change from
20


{1, ζpnk, . . . , ζp−1
pnk } to {1, πk, . . . , πp−1
k
} is unimodular over OK′ and preserves | det Ccyc
p
|. Because
the terms cj,rπj
k (0 ≤j < p, cj,r ∈OK′) have distinct P-valuations modulo p, the Hall-deficiency
DVR argument of Proposition A.3 applied to column valuations (rv)p−1
r=0 (where v := vP(abc))
yields
p vp(det Ccyc
p
) ≥
 
p
2
!
v −δp((rv mod p)p−1
r=0) =
 
p
2
!
(v −1p∤v),
since for p ∤v the residues permute {0, . . . , p −1} with µp = 0 and δp =
p
2
; thus vp(det Ccyc
p
) ≥
p−1
2 (v−1p∤v). Taking |NK′/Q(det Ccyc
p
)| and combining with the archimedean bound of Lemma 1(iii)
(where pp/2 = | det T| cancels √pp at every embedding τ : K′ ,→C) gives
Y
ℓ∤M
ℓinertk
NK/Q(Iℓ(abc))
p−1
2
· NK/Q(Padj
p (abc))
p−1
2
≤|NK′/Q(det Ccyc
p
)|
≤
Y
σ:K,→C
max(|σ(a)|, |σ(b)|)p−1.
Raising both sides to the power 2/(p −1) gives (13).
Proposition A.6 (Maximal-Residue Defect for Sym2; cf. [6]). Let n ≥3, m := n −1 ≥2, and
q ≥M2 :=
n
2
. Then δq(q −1; Sym2(stdm)) = 2q −n.
Proof. In Sym2(u1, . . . , um), the single-variable u1-exponent takes value 2 once (u2
1), value 1
exactly m −1 times (u1ui, 2 ≤i ≤m), and value 0 on the remaining
m
2
 monomials.
At
v = q −1, the nonzero residues are q −2 (once) and q −1 (m −1 times). Therefore #{j : rj ≥
q −1} −(q −(q −1)) = (m −1) −1 = m −2, #{j : rj ≥q −2} −2 = m −2, and for 1 ≤s ≤q −3
we have #{j : rj ≥s} −(q −s) = m −(q −s) ≤m −3. Hence µq(q −1; Sym2) = m −2 and
δq(q −1; Sym2) =
(m −1)(q −1) + (q −2)
 −q(m −2) = 2q −(m + 1) = 2q −n.
Proposition A.7 (Global Genus-0 SymD Inequality via Birkhoff–Grothendieck; cf. [6]). Let k be a
perfect field of characteristic p > 0, q = pe, n ≥3, m = n −1, and D ≥1 with M :=
D+m−1
m−1
 ≤q
and w := D
mM. Let u1 + · · · + un = 0 in H0(P1
k, OP1(H)) (H > 0) have no common zero, and
suppose SymD(u1, . . . , um) is linearly independent over Kq. Then
wH ≤
X
P∈P1
δSymD
q
(P) deg P −2
 
M
2
!
≤
X
P∈P1
δSymD
q
(P) deg P −
 
M
2
!
.
In particular, if ui = AN
i
(Ai ∈k[t], gcd(A1, . . . , An) = 1, h := maxi deg Ai > 0, H = Nh) and
M ≥2, then wN < n δq(N mod q; SymD).
Proof. Write d := DH = aq + r (0 ≤r < q). Expanding H0(P1, OP1(d)) in {ti(tq)ℓ: 0 ≤i <
q, i + qℓ≤d} shows ⌊(d −i)/q⌋= a for 0 ≤i ≤r and a −1 for r < i < q, giving the splitting
Fq∗OP1(d) ∼= OP1(a)⊕(r+1) ⊕OP1(a −1)⊕(q−1−r).
Let E := sat(im Φ) ⊂Fq∗OP1(d) be the saturation of the evaluation map Φ : O⊕M
P1
,→Fq∗OP1(d)
(Remark 1), and write E ∼=
LM
j=1 OP1(dj) by Birkhoff–Grothendieck. Since Hom(O(b), O(c)) = 0
for b > c, every dj ≤a, and the summands with dj = a inject into OP1(a)⊕(r+1), so #{j :
dj = a} ≤r + 1 and deg E ≤Ma −max(0, M −r −1).
Multiplying by q and subtracting
Md = M(aq + r) gives: for r ≥M −1, q deg E −Md ≤−Mr ≤−M(M −1); for 0 ≤r ≤M −1,
q deg E −Md ≤−q(M −1) + (q −M)r ≤−M(M −1) (as q ≥M). Thus q deg E ≤MDH −2
M
2
.
At each closed point P ∈P1, relabeling a unit coordinate to un induces a unimodular
GLM(Z)-automorphism of SymD(stdm), and Proposition A.3 applied to the minimal M × M
21


minor valuation (which equals lengthP (q)(E/ im Φ) by Remark 1) gives q lengthP (q)(E/ im Φ) ≥
w Pn
i=1 vP (ui) −δSymD
q
(P).
Summing over P ∈P1 (using deg P (q) = deg P over perfect k,
P
P lengthP (q)(E/ im Φ) deg P = deg E, and wn −MD = wn −(n −1)w = w) yields
wnH −
X
P∈P1
δSymD
q
(P) deg P ≤q deg E ≤MDH −2
 
M
2
!
,
i.e. wH ≤P
P∈P1 δSymD
q
(P) deg P −2
M
2
 ≤P
P∈P1 δSymD
q
(P) deg P −
M
2
. For ui = AN
i , every
valuation vP (ui) (including v∞(ui) = N(h−deg Ai) at P = ∞) is a multiple of N, so Proposition A.2
gives δSymD
q
(P) ≤δq(N mod q; SymD) Pn
i=1 vP (ui)/N; summing over P ∈P1 yields wNh ≤
nh δq(N mod q; SymD) −2
M
2
 < nh δq(N mod q; SymD), hence wN < n δq(N mod q; SymD).
Proposition A.8 (Exact Slope-1 Bound for m = p = 2; cf. [6]). For p = m = 2 and q = 2k
(k ≥1), T2,k(u1, u2) = Symq−1(u1, u2) satisfies δq(v; T2,k) = q(q −gcd(v, q))/2 for all 1 ≤v < q,
hence max1≤v<q δq(v; T2,k)/w = 1 (attained whenever v is odd).
Proof. Here M = q, the u1-exponents are {0, 1, . . . , q −1}, and w =
q
2
 = q(q −1)/2.
Let
g := gcd(v, q) = 2a (0 ≤a < k). As e runs over {0, . . . , q −1}, the residues re = (ev mod q) take
each multiple tg (0 ≤t < q/g) exactly g times, so Pq−1
e=0 re = g · g
q/g
2
 = q(q −g)/2. For any
1 ≤s < q, write s = tg + c with 0 ≤t < q/g and 1 ≤c ≤g; the multiples of g that are ≥s are
(t + 1)g, . . . , (q/g −1)g, so #{e : re ≥s} = q −(t + 1)g ≤q −tg −c = q −s. Hence µq(r) = 0,
giving δq(v; T2,k) = q(q −g)/2 ≤q(q −1)/2 = w with equality iff g = 1.
References
[1] Thomas F. Bloom and Timothy G. F. Jones. A sum-product theorem in function fields. Int.
Math. Res. Not. IMRN, 2014(19):5249–5263, 2014.
[2] W. Dale Brownawell and David W. Masser. Vanishing sums in function fields. Math. Proc.
Cambridge Philos. Soc., 100:427–434, 1986.
[3] Harm Derksen and David Masser. Linear equations over multiplicative groups, recurrences,
and mixing I. Proc. Lond. Math. Soc. (3), 104:1045–1083, 2012.
[4] Lluis Eriksson. Derivative-free q-cartier–stepanov s-unit inequalities in positive characteristic,
the universal Buium–Witt polynomial slope barrier over Z, and the Arakelov–covolume
architecture. AIRR.SCIENCE ARR-2026-20TZ2EK14H86HSXX, 2026.
[5] Lluis Eriksson. Hall-deficiency valuations of q-cartier minors, derivative-free s-unit inequalities
on curves of arbitrary genus via frobenius pushforward stability, base-p congruence obstruc-
tions for n-term Fermat–Beal equations, and the multi-prime rational Buium–Witt barrier.
AIRR.SCIENCE ARR-2026-4EZ7XJY0MP967V26, 2026.
[6] Lluis Eriksson. Unipotent cartier–wronskian duality, symmetric-power q-cartier collapse for
multi-term s-unit and fermat equations, derivative-free slope-1 Mason–Stothers on arbitrary-
genus curves, and constant-1 cyclotomic cartier–vandermonde inequalities in Zp-Iwasawa
towers. AIRR.SCIENCE ARR-2026-6VS5RF8ZP08NG9VS, 2026.
[7] Peter Koymans and Carlo Pagano. Unit equations and Fermat surfaces in positive characteristic.
Acta Arith., 193:133–156, 2020.
[8] Richard C. Mason.
Diophantine Equations over Function Fields, volume 96 of London
Mathematical Society Lecture Note Series. Cambridge University Press, 1984.
[9] W. Wilson Stothers. Polynomial identities and Hauptmoduln. Quart. J. Math. Oxford Ser.
(2), 32(3):349–370, 1981.
22


[10] José Felipe Voloch. Diagonal equations over function fields. Bol. Soc. Brasil. Mat., 16(2):29–39,
1985.
23

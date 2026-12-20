# Sharp Spanning Multiplicity with Projective-Hyperplane Tightness, Full Automorphism Rigidity and Exact i-Irreducibility Threshold for Polynomial Multiplication, and Unbounded Non-Crossing Subadditivity Gaps in the Asymptotic Spectrum of Tensors

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2W2SW9PSE996XVPC/](https://airr.science/papers/ARR-2026-2W2SW9PSE996XVPC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2W2SW9PSE996XVPC/ARR-2026-2W2SW9PSE996XVPC-v2.pdf](https://airr.science/papers/ARR-2026-2W2SW9PSE996XVPC/ARR-2026-2W2SW9PSE996XVPC-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2W2SW9PSE996XVPC` (`v2`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematics, Computer and information sciences
- **AIRR-RATING-1.4 Screening:** 5.72/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262w2sw9pse996xvpc.v2](https://n2t.net/ark:/77985/a1arr20262w2sw9pse996xvpc.v2)

## How to Cite

> Lluis Eriksson (2026). Sharp Spanning Multiplicity with Projective-Hyperplane Tightness, Full Automorphism Rigidity and Exact i-Irreducibility Threshold for Polynomial Multiplication, and Unbounded Non-Crossing Subadditivity Gaps in the Asymptotic Spectrum of Tensors. AIRR.SCIENCE, ARR-2026-2W2SW9PSE996XVPC (v2). https://airr.science/papers/ARR-2026-2W2SW9PSE996XVPC/

```bibtex
@article{arr_2026_2w2sw9pse996xvpc,
  author  = {Lluis Eriksson},
  title   = {{Sharp Spanning Multiplicity with Projective-Hyperplane Tightness, Full Automorphism Rigidity and Exact i-Irreducibility Threshold for Polynomial Multiplication, and Unbounded Non-Crossing Subadditivity Gaps in the Asymptotic Spectrum of Tensors}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2W2SW9PSE996XVPC (v2)},
  url     = {https://airr.science/papers/ARR-2026-2W2SW9PSE996XVPC/},
}
```

## Abstract

Upgrades ARR-2026-2W2SW9PSE996XVPC v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/AsymptoticSpectrumSharpV2.lean, 64/64 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_tensor_spectrum_v2.py, pytest -W error).

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-2W2SW9PSE996XVPC v2 · arr:version:446c6614-6d9e-492f-baa6-ed33fac7bd8e
Sharp Spanning Multiplicity with Projective-Hyperplane
Tightness, Full Automorphism Rigidity and Exact
i-Irreducibility Threshold for Polynomial Multiplication,
and Unbounded Non-Crossing Subadditivity Gaps in
the Asymptotic Spectrum of Tensors
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
16 December 2026
Abstract
Vrana and Zuiddam [5] proved that the asymptotic spectrum ∆C of complex k-tensors is path-
connected and contractible, established log-star-convexity for permuted polynomial multiplication
tensors πPm,n over C via compact SU(2) Haar averaging, extended log-star-convexity to arbitrary
fields via finite spanning groups, and exhibited a single 5-tensor counterexample on C2 showing
that geometric averages of non-crossing bipartition flattening ranks need not be B-good. We
establish three quantitative and structural strengthenings of their framework, supported by 64
publicly audited pure Init-only Lean 4.36.0 lemmas covering the finite algebraic, inductive,
projective-combinatorial, prime-divisibility, matrix-unit, and convex difference-quotient cores
(zero sorryAx, zero Classical.choice, zero ofReduceBool; full scope delineated in the Trust
Boundary, Table 3), 18 AST-audited zero-float exact-Z/Q SHA-256 certificates (AST_AUDIT =
(0, 0, 0)), and 125 adversarial pytest checks.
First (Theorem 2.1), we replace the real-valued subspace-intersection bound qVZ(d, w) =
d
d−w(1 + ln d) [5, Lemma 3.7] with the exact integer-floor greedy recurrence uj+1 = ⌊(w/d)uj⌋,
proving qexact(d, w) ≤min0≤t≤d(t + ⌊d(w/d)t⌋) ≤d strictly beats qVZ(d, w) for every d ≥2 and
1 ≤w ≤d −1, eliminates the Θ(ln d) blowup at codimension r = 1 (where qexact(d, d −1) = d
is unconditionally optimal by codimension submodularity, saving 7.93× at d = 1024), and
tightens finite-copy reverse monotonicity [5, Lemmas 3.8 and 4.3] whenever d ≥2 and 1 ≤r < d.
Crucially, we prove exact projective-hyperplane tightness across all prime-power densities: for
every prime power q ≥2, every integer m ≥2, and every field F with char(F) ̸= 2, the finite
group Gq,m = {±1}d ⋊PGLm(Fq) acts absolutely irreducibly on Fd (d = |PG(m −1, Fq)| =
(qm −1)/(q −1)) and its projective-hyperplane coordinate subspace WH (w = (qm−1 −1)/(q −1))
satisfies τ(Gq,m, Fd, WH) = m = qexact(d, w) identically, showing that the logarithmic greedy-floor
multiplicity Θ(logq d) is attained verbatim by an absolutely irreducible finite group.
Second (Theorem 2.2), we extend polynomial-multiplication log-star-convexity [5, Theo-
rem 3.12] to every field F of positive characteristic p > maxj(mj + nj −2) via finite SL2(Fp)
Vandermonde matrix-unit extraction Bk−i
1
(AkBk)Ak−j
1
= k!
i! (k −j)! Ei,j paired with [5, Corol-
lary 4.7].
Conversely, via a self-contained UFD rigidity proof valid over every field F, we
classify the full tensor automorphism group AutF(Pm,n) ≤GLm(F) × GLn(F) × GLm+n−1(F)
for all m, n ≥2 as exclusively scalar multiples of the standard GL2(F)-substitution action on
F[x, y]m−1 × F[x, y]n−1 →F[x, y]m+n−2. Combined with Lucas’s theorem and a 3-leg base-p
digit obstruction, this proves that Pm,n (m, n ≥2) is i-irreducible on all three legs—under any
symmetry group whatsoever, finite or infinite—if and only if p > m + n −2 (leaving open whether
log-star-convexity holds via non-symmetry methods for p ≤m + n −2). Furthermore, removing
the redundant cardinality hypothesis of v1 and replacing the field-extension step for arbitrary-
cardinality characteristic-0 fields by a finitely generated subfield embedding K ,→C paired with
Strassen’s Extension Theorem [3, Proposition 3.3], we obtain ∆F(Pm,n) = [min(m, n), m + n −1]
for every field F with char(F) /∈{2, . . . , m + n −2}.
1


--- Page 2 ---
Third (Theorem 2.3), we generalize [5, Example 6.2] to an explicit Sd+1-invariant 5-tensor
family a(d) = a(d)
1
+ a(d)
2
∈B on the zero-sum hyperplane Vd ⊂Fd+1 for every d ≥2 and
every field F with char(F) ∤(d + 1), with exact bipartition flattening ranks (1, d), (d, 1), and
(d + 1, d + 1) (and sharp rank collapse d + 1 →d via P
j Mj = u whenever p | (d + 1)).
For every strictly interior weight t ∈(0, 1), the non-crossing B-goodness violation ratio equals
(d + 1)/(dt + d1−t) = Θ(dmin(t,1−t)) →∞(specializing to ∼1
2
√
d at t = 1/2, exceeding 50× at
d = 104). Finally, proving convexity of gs(t) = log Ft(s) on [0, 1] directly from [5, Definition 2.3
and Theorem 2.10(v)], we derive explicit convex-envelope directional Lipschitz bounds on [δ, 1−δ],
illustrated by the exact W-state spectral log-gap 5
3 ln 2 −ln 3 (33 = 27 < 32 = 25).
Contents
1
Introduction and Version 2 Revision Notice
2
2
Framework Interface and Main Theorems
3
2.1
Framework Interface with Vrana and Zuiddam [5] . . . . . . . . . . . . . . . . . . . .
3
2.2
Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
5
3
Proof of Theorem 2.1: Exact Greedy-Floor Spanning and Projective Tightness
7
4
Proof of Theorem 2.2:
SL2(Fp) Spanning, Full Automorphism Rigidity, and
Spectrum
9
5
Proof of Theorem 2.3: Non-Crossing Gaps and Convex Lipschitz Paths
12
6
Formal Verification, Lean 4.36.0 Trust Boundary, and SHA-256 Certificate Ledger 14
7
Conclusion and Open Problems
15
1
Introduction and Version 2 Revision Notice
Strassen’s theory of asymptotic spectra [3, 4] characterizes asymptotic tensor restriction via compact
Hausdorff spaces ∆F of monotone semiring homomorphisms. Recently, Vrana and Zuiddam [5]
resolved Strassen’s longstanding connectivity problem over C by proving that ∆C is contractible
(hence path-connected) to every one-leg flattening rank Ri, introduced a general A-decomposability
and A-cover interpolation engine, proved log-star-convexity of polynomial multiplication tensors
πPm,n over C via compact SU(2) Haar averaging, extended log-star-convexity of matrix multiplication
and graph tensors to arbitrary fields via finite spanning groups, and exhibited a single 5-tensor
counterexample on C2 showing that weighted geometric averages of non-crossing bipartition flattening
ranks need not be B-good.
Three natural structural and quantitative questions arise directly from [5]:
1. Exact spanning multiplicity and sharpness of the logarithmic regime: Lemma 3.7 of [5] proves
via averaging that an irreducible G-module V of dimension d and proper subspace W ⊊V of
dimension w admit q ≤qVZ(d, w) :=
d
d−w(1+ln d) translates with Tq
j=1 gjW = 0. At codimension
r = d −w = 1, this incurs an artificial Θ(ln d) blowup over d. How sharply does the integer-floor
greedy recurrence uj+1 = ⌊(w/d)uj⌋tighten this bound, and conversely, are there irreducible
finite groups whose exact minimum translate count τ(G, V, W) actually achieves the logarithmic
greedy-floor multiplicity Θ(log d) rather than constant O(1)?
2. Positive-characteristic polynomial multiplication and full symmetry classification: Theorem 3.12
of [5] proves log-star-convexity for πPm,n only over C via compact SU(2). Over which positive-
characteristic fields F does πPm,n admit finite-group absolute i-irreducibility, does the full
automorphism group AutF(Pm,n) admit any non-GL2 symmetries that could bypass the mod-
ular threshold, and what is the exact single-tensor spectrum ∆F(Pm,n) across both positive
characteristic and arbitrary-cardinality characteristic-0 fields?
2


--- Page 3 ---
3. Unbounded non-crossing B-goodness gaps and quantitative path regularity: Example 6.2 of [5]
gives a single d = 2 S3-invariant 5-tensor at t = 1/2 with violation ratio 3/(2
√
2) ≈1.0607. Can
this violation grow arbitrarily large across all dimensions d ≥2, every interior weight t ∈(0, 1),
and positive-characteristic fields, and what quantitative interior Lipschitz regularity follows from
the convexity of t 7→log Ft(s)?
Remark 1.1 (Version 2 Revision and Erratum Notice). This Version 2 scientific upgrade
of ARR-2026-2W2SW9PSE996XVPC (parent v1: arr:version:64b25ed4-4e62-4511-9bd8-910b594206c8;
present v2: arr:version:446c6614-6d9e-492f-baa6-ed33fac7bd8e) incorporates two new structural
theorems and resolves every mathematical, scoping, and presentation issue identified in independent
post-v1 reviews:
(i) New Theorem 2.1(c) (Projective-Hyperplane Tightness): Clarifies that qexact(2m, 2m−1) = m+1
in Theorem 2.1(b) is the exact greedy recurrence value (not a universal group lower bound),
and establishes a new exact realization theorem proving τ({±1}d ⋊PGLm(Fq), Fd, WH) =
m = qexact(qm−1
q−1 , qm−1−1
q−1
) for every prime power q ≥2, every m ≥2, and every field F of
char(F) ̸= 2.
(ii) Reframing of Theorem 2.2 + New Full Automorphism Rigidity: Reframes the characteristic
threshold p > m + n −2 honestly as the exact threshold for simultaneous 3-leg i-irreducibility
(leaving non-symmetry log-star-convexity for p ≤m+n−2 explicitly open as Open Problem 7.1),
explicitly defines ρk and its contragredient dual ρ∗
k on legs 1–2, proves the k = 3, p = 2 SL2(F4)
Steinberg example directly inline, and adds a self-contained UFD proof classifying the entire
automorphism group AutF(Pm,n) over every field F (m, n ≥2).
(iii) Repaired Proof of Theorem 2.2(c) (Arbitrary-Cardinality Char-0 Fields): Removes the redun-
dant |F| ≥m + n −2 hypothesis, handles m = n = 1 explicitly, and replaces v1’s misattributed
“Strassen field-extension invariance” citation with a self-contained finitely generated subfield
embedding K ,→C combined with Strassen’s Extension Theorem [3, Proposition 3.3] ([5,
Proposition 2.15]).
(iv) Repaired Proof of Theorem 2.3 & Abstract Precision: Fixes the Abstract growth rate for general
t ∈(0, 1) from ∼1
2
√
d to Θ(dmin(t,1−t)) (specializing to ∼1
2
√
d at t = 1/2); defines Vd cleanly
as the zero-sum hyperplane {x ∈Fd+1 : P
i xi = 0}; verifies Vrana–Zuiddam’s exact definition
of joint irreducibility B; adds the sharp modular rank-collapse witness at p | (d + 1); proves
convexity of t 7→log Ft(s) on [0, 1] rigorously from [5, Definition 2.3 and Theorem 2.10(v)]
(handling zero terms on (0, 1) and continuous extension to [0, 1]); replaces undefined r(a) with
Rb(a(d)) = d + 1; renames “W-state strict Jensen defect” to “W-state spectral log-gap”; and
avoids claiming tensor-path saturation of the convex Lipschitz envelope.
(v) Honest Verification Scope & Full Embedded SHA-256 Ledger: Expands the standalone pure
Init-only Lean 4.36.0 formalization to 64 publicly audited theorems (including the full
inductive link greedySteps_split and unconditional greedy_two_phase_bound, resolving
v1’s hypothesis gap), adds an explicit Trust Boundary (Table 3), cites every Lean theorem
and all 18 certificates in the text, prints all 18 full 64-character SHA-256 digests verbatim
in Table 4, and bundles all Lean, Python, certificate, and pytest artifacts directly in the
canonical v2 deposit.
2
Framework Interface and Main Theorems
2.1
Framework Interface with Vrana and Zuiddam [5]
To make every theorem dependency completely transparent and self-contained, we record the exact
definitions and statements from Strassen [3] and Vrana–Zuiddam [5] used in our proofs:
• Tensor semiring and asymptotic spectrum: For a fixed order k ≥2 and field F, SF is the
Strassen semiring of equivalence classes of k-tensors over F under restriction ≤, direct sum ⊕, and
Kronecker product ⊗, with unit tensors ⟨m⟩= Pm
j=1 e⊗k
j . Its asymptotic spectrum ∆F = ∆(SF)
consists of all ≤-monotone semiring homomorphisms f : SF →R≥0 with f(⟨m⟩) = m. For s ∈SF,
3


--- Page 4 ---
Table 1:
Summary of quantitative and structural sharpenings over Vrana and Zuiddam [5]
(arXiv:2611.34664v1) and delineation of formal verification coverage (full Trust Boundary in Table 3).
Result / Property
Vrana–Zuiddam [5]
Present Work (v2)
Subspace translate
count q(d, w)
d
d−w(1 + ln d) (Lem. 3.7)
qexact(d, w) ≤mint(t + ⌊d(w/d)t⌋) ≤d
(Thm. 2.1(a)–(b))
Codimension-1
(r = 1)
d(1 + ln d) (Θ(ln d) excess)
Optimal qexact(d, d −1) = d (7.93× fewer at d = 1024;
C01–C02)
Logarithmic
sharpness
Not analyzed
Exact tightness τ(Gq,m, Fd, WH) = m = qexact(d, w)
on PG(m −1, Fq) (Thm. 2.1(c); C03)
Pm,n
log-star-convexity
F = C via SU(2)
(Thm. 3.12)
Every F of char p > maxj(mj + nj −2) via finite
SL2(Fp) (Thm. 2.2(a); C05–C06)
Symmetry / i-irred.
threshold
Not analyzed
Full AutF(Pm,n) rigidity =⇒all 3 legs i-irred. iff
p > m + n −2 (m, n ≥2) (Thm. 2.2(b); C07–C11)
Single-tensor
spectrum ∆F(Pm,n)
Connected over C
Exact [min(m, n), m + n −1] whenever
char(F) /∈{2, . . . , m + n −2} (Thm. 2.2(c); C12–C13)
Non-crossing
B-goodness gap
Single d = 2 ex.,
3
2
√
2
(Ex. 6.2)
Sd+1 family ∀d ≥2, char(F) ∤(d + 1), ∀t ∈(0, 1):
d+1
dt+d1−t = Θ(dmin(t,1−t)) →∞(Thm. 2.3(a); C14–C16)
Interpolation
regularity
Qualitative continuity
(Thm. 2.10(v))
Convex-envelope directional Lipschitz on [δ, 1 −δ] +
W-state spectral log-gap (Thm. 2.3(b); C17)
Ri(s) denotes the i-th one-leg flattening rank, Rb(s) the flattening rank across a bipartition b =
{S, [k] \ S}, eRF(s) = limn→∞RF(s⊗n)1/n the asymptotic rank, and eQF(s) = limn→∞QF(s⊗n)1/n
the asymptotic subrank. By Strassen duality [3, Theorem 3.8], for every gapped tensor s (i.e.,
⟨1⟩≤s), minf∈∆F f(s) = eQF(s) and maxf∈∆F f(s) = eRF(s).
• Extension of spectral points [3, Proposition 3.3] ([5, Proposition 2.15]): For any
subsemiring T ⊆SF carrying the induced preorder, every spectral point h ∈∆(T ) extends to a
spectral point f ∈∆(SF) with f|T = h.
• Irreducibility classes Ai, Ac
i, B [5, Sections 3.1, 3.7, 4.1, 4.6]: A k-tensor in SF is
i-irreducible (in Ai) if it has a concise representative a ∈V1 ⊗· · · ⊗Vk fixed by the simultaneous
action (ρ1(g) ⊗· · · ⊗ρk(g))a = a of a finite group G with ρi : G →GL(Vi) irreducible; absolutely
i-irreducible if spanFρi(G) = EndF(Vi); compactly i-irreducible (in Ac
i over C) if G is replaced by
a compact group K acting continuously; and jointly irreducible (in B) if a single finite group G
fixes a concise representative a with ρi irreducible for every i ∈[k].
• A-goodness and spectral interpolation [5, Definitions 2.2–2.3, Theorem 2.10]: For a
multiplicative subset A ⊆S containing N, a map w : A →R≥0 is A-good if it is multiplicative,
normalized (w(⟨m⟩) = m), and subadditive on restrictions (a ≤a1 ⊕· · · ⊕aq in A implies
w(a) ≤Pq
j=1 w(aj)). Given w : A →R≥0, Definition 2.3 sets
Fw(s) := sup
 w(a)1/n : n ≥1, a ∈A, a ≤s⊗n 	 ∈[0, ∞].
(1)
In Theorem 2.10 of [5], when S is A-decomposable and f0, f1 ∈∆have the A-cover property,
wt(a) := f0(a)1−tf1(a)t (t ∈[0, 1], with w0 = f0 and w1 = f1) is A-good, Ft := Fwt ∈∆satisfies
F0 = f0, F1 = f1, Ft(a) = f0(a)1−tf1(a)t for a ∈A, and by Theorem 2.10(v) the path
[0, 1] →∆, t 7→Ft, is continuous in the product topology on ∆.
• Averaging and log-star-convexity lemmas [5, Lemmas 3.6, 3.13, 4.6, Corollary 4.7]:
Lemma 3.6 (for finite G over any F) and Lemma 3.13 (for compact K over C) guarantee
that for any irreducible module V (dim V = d) and subspaces U, W ⊆V , there exists g with
dim(U ∩gW) ≤dim W
d
dim U. Corollary 4.7 states that if nonzero b1, . . . , br ∈SF are all absolutely
i-irreducible for every i ∈I ⊆[k], then log ∆F(b1, . . . , br) is star-convex with respect to every
point of conv{(log Ri(bj))j∈[r] : i ∈I}.
For a group G acting on a finite-dimensional F-vector space V and a proper subspace W ⊊V ,
we denote the exact minimum translate count achieving trivial intersection by
τ(G, V, W) := min
 q ≥1 : ∃g1, . . . , gq ∈G with g1W ∩· · · ∩gqW = 0
	.
(2)
4


--- Page 5 ---
For m, n ≥1, the polynomial multiplication tensor Pm,n ∈Fm ⊗Fn ⊗Fm+n−1 is Pm,n =
Pm
u=1
Pn
v=1 eu ⊗ev ⊗eu+v−1, representing multiplication F[x, y]m−1 × F[x, y]n−1 →F[x, y]m+n−2.
2.2
Main Theorems
Theorem 2.1 (Exact Greedy-Floor Spanning Multiplicity, Projective-Hyperplane Tightness, and
Reverse Monotonicity). Let F be any field, let a finite group G (or a compact group K acting
continuously over C) act irreducibly on a d-dimensional F-vector space V (d ≥1), and let W ⊊V be
a proper subspace of dimension w = dim W < d and codimension r = d −w ≥1. Define the exact
integer-floor greedy sequence u0 := d, uj+1 := ⌊w
d uj⌋, and hitting time qexact(d, w) := min{j ≥0 :
uj = 0}. Then:
(a) (Existence and universal bound). τ(G, V, W) ≤qexact(d, w) ≤d (with qexact(d, 0) = 1), and
uj+1 ≤uj −1 whenever uj ≥1. Moreover, qexact(d, w) < qVZ(d, w) :=
d
d−w(1 + ln d) strictly for
every d ≥2 and every 1 ≤w ≤d −1 (C01–C02).
(b) (Unconditional two-phase bound, codimension-1 optimality, and half-dimension recurrence).
For every 0 ≤t ≤d, ut ≤⌊d(w/d)t⌋and qexact(d, w) ≤t + qexact(ut), giving
qexact(d, w) ≤q2ph(d, w) := min
0≤t≤d

t +
j
d
w
d
tk
≤min

d,
j
ln d
ln(d/w)
k
+ 1

(3)
(for 1 ≤w ≤d −1). At codimension r = 1 (w = d −1), qexact(d, d −1) = d identically, which
equals the unconditional codimension-submodularity lower bound τ(G, V, W) ≥⌈d/r⌉= d for
every hyperplane W ⊊V and eliminates the Θ(ln d) excess of [5, Lemma 3.7] (7.93× fewer
translates at d = 1024; C02). At half-dimension w = d/2 (d = 2m, m ≥1), the greedy recurrence
reduces to uj+1 = ⌊uj/2⌋and evaluates identically to qexact(2m, 2m−1) = m + 1 (improving qVZ
by 2 ln 2 ≈1.386×; note that this is the greedy recurrence value, whereas specific groups can
achieve smaller τ(G, V, W) down to ⌈d/r⌉= 2).
(c) (Exact Projective-Hyperplane Tightness across all prime-power densities). For every prime
power q ≥2, every integer m ≥2, and every field F with char(F) ̸= 2, let d := |PG(m−1, Fq)| =
(qm−1)/(q−1), w := |PG(m−2, Fq)| = (qm−1−1)/(q−1), let Gq,m := {±1}d⋊PGLm(Fq) act on
V = Fd by signed coordinate permutations of PG(m −1, Fq), and let WH := spanF{ex : x ∈H}
for a projective hyperplane H ⊂PG(m −1, Fq). Then Gq,m acts absolutely irreducibly on V ,
and
τ
Gq,m, Fd, WH
 = m = qexact
 
qm −1
q −1 , qm−1 −1
q −1
!
(4)
(C03). Thus the logarithmic greedy-floor multiplicity Θ(logq d) is attained with exact equality by
an absolutely irreducible finite group at every prime-power density w/d ≈1/q.
(d) (Sharper finite-copy reverse monotonicity). Let a ∈Ai over any field F (or a ∈Ac
i over C), let
π : Vi →W ′ be linear, and let b := π(i)(a) := (Id ⊗· · · ⊗π ⊗· · · ⊗Id)a be the leg-i restriction
with d = Ri(a) and r = Ri(b) ≥1. Then a ≤⟨qexact(d, d −r)⟩⊗b. Furthermore, for every n ≥1
such that a⊗n is i-irreducible—automatic over C [5, Lemma 3.8] and over arbitrary F whenever
a is absolutely i-irreducible [5, Lemma 4.6(iii)] or assumed directly [5, Lemma 4.3]—we have
a⊗n ≤⟨qexact(dn, dn −rn)⟩⊗b⊗n (C04), strictly tightening the finite-copy prefactors of [5,
Lemmas 3.8 and 4.3] whenever d ≥2 and 1 ≤r < d.
Theorem 2.2 (Positive-Characteristic SL2(Fp) Log-Star-Convexity, Full Automorphism Rigidity,
and Exact i-Irreducibility Threshold for Pm,n). Let F be any field. For k ≥0, let ρk : GL2(F) →
GL(F[x, y]k) be the standard polynomial-substitution representation (ρk(g)h)(x, y) := h(g−1(x, y)T ),
with contragredient dual ρ∗
k(g) := ρk(g−1)T acting on (F[x, y]k)∗. In the tensor realization Pm,n ∈
(F[x, y]m−1)∗⊗(F[x, y]n−1)∗⊗F[x, y]m+n−2, GL2(F) acts by ρ∗
m−1(g) ⊗ρ∗
n−1(g) ⊗ρm+n−2(g) and
fixes Pm,n. Then:
(a) (Constructive SL2(Fp) spanning and positive-characteristic log-star-convexity). If char(F) =
p > 0, then for every 0 ≤k ≤p −1 the finite subgroup SL2(Fp) ≤GL2(F) (of order p(p2 −1))
satisfies spanF ρk(SL2(Fp)) = EndF(F[x, y]k), proved constructively by Vandermonde extraction
5


--- Page 6 ---
of A1, Ak = Ek,0 and B1, Bk = E0,k from the upper and lower unipotent subgroups of SL2(Fp)
and the matrix-unit identity
Bk−i
1
(AkBk)Ak−j
1
= k!
i! (k −j)! Ei,j
(0 ≤i, j ≤k),
(5)
whose scalar lies in F×
p (C05). Consequently, whenever p > m + n −2, every πPm,n (π ∈S3)
is absolutely i-irreducible for all i ∈[3] (C06). By [5, Corollary 4.7], for any b1, . . . , br of the
form πjPmj,nj over any field F of characteristic p > maxj(mj + nj −2), log ∆F(b1, . . . , br) is
star-convex with respect to every point of Γr := conv{(log Ri(bj))j∈[r] : i ∈[3]}.
(b) (Full Automorphism Rigidity and exact i-irreducibility threshold). Over every field F (arbitrary
characteristic) and for every m, n ≥2, the full tensor automorphism group AutF(Pm,n) :=
{(A′, B′, C) ∈GLm(F)×GLn(F)×GLm+n−1(F) : (A′⊗B′⊗C)Pm,n = Pm,n} consists exclusively
of the scalar-twisted GL2(F)-substitution triples
AutF(Pm,n) =
n c−1ρ∗
m−1(g), (c′)−1ρ∗
n−1(g), cc′ ρm+n−2(g)
 : g ∈GL2(F), c, c′ ∈F× o
(6)
(C11). Consequently, in positive characteristic p > 0 with m, n ≥2, Pm,n is i-irreducible on all
three legs i ∈{1, 2, 3}—under any symmetry group whatsoever (finite, compact, or algebraic,
over F or F)—if and only if p > m+n−2 (C07–C09). In particular, for p ≤m+n−2 at least one
leg admits a proper nonzero AutF(Pm,n)-invariant subspace (at k = p, Wp = spanF{xp, yp} is
2-dimensional; C08), even though an isolated leg such as k = 3, p = 2 can be SL2(F4)-irreducible
(proved inline below; C10). This establishes p > m + n −2 as the exact characteristic threshold
of the symmetry/i-irreducibility method for Pm,n, while leaving open whether log ∆F(Pm,n) could
remain star-convex for p ≤m + n −2 by non-symmetry methods.
(c) (Exact single-tensor spectrum and ADE contrast over C). For all m, n ≥1 and every field F (of
arbitrary cardinality) with char(F) /∈{2, . . . , m + n −2}—covering every characteristic-0 field,
every field of characteristic p > m + n −2, and every field whatsoever when m = n = 1—the
single-tensor asymptotic spectrum is the exact closed interval
∆F(Pm,n) =
min(m, n), m + n −1

(7)
(C12). In sharp contrast to characteristic p > 0, the ADE classification of finite subgroups of
SL2(C) bounds every finite-subgroup irreducible dimension by 6 (binary icosahedral 2I, order
120; C13), explaining why [5] required compact SU(2) over C for m + n −2 ≥6 whereas finite
SL2(Fp) reaches arbitrarily high degree k = p −1 in characteristic p.
Theorem 2.3 (Unbounded Non-Crossing B-Goodness Violations and Convex-Envelope Interior
Lipschitz Bounds). The following negative and positive quantitative bounds hold for non-crossing
geometric averages and Vrana–Zuiddam interpolation paths:
(a) (Unbounded Sd+1-invariant 5-tensor violation across all interior weights and fields, with sharp
modular collapse). For every integer d ≥2 and every field F with char(F) ∤(d + 1), let
Vd :=
n
(x1, . . . , xd+1) ∈Fd+1 :
d+1
X
i=1
xi = 0
o
carry the standard d-dimensional irreducible permutation representation of Sd+1, and define
fi := ei −
1
d+1
Pd+1
j=1 ej ∈Vd (1 ≤i ≤d + 1, so Pd+1
i=1 fi = 0 and σ · fi = fσ(i)).
Set
u := Pd+1
i=1 f⊗2
i
∈V ⊗2
d
, v := Pd+1
i=1 f⊗3
i
∈V ⊗3
d
, and on k = 5 legs define
a(d)
1
:= u12 ⊗v345,
a(d)
2
:= v125 ⊗u34,
a(d) := a(d)
1
+ a(d)
2 .
Then a(d)
1 , a(d)
2 , a(d) are concise in V ⊗5
d
and fixed by the single finite group Sd+1 acting irreducibly
on all five legs—hence a(d)
1 , a(d)
2 , a(d) ∈B with a(d) ≤a(d)
1 ⊕a(d)
2 . For the non-crossing bipartitions
B = {b1, b2} with b1 = {1, 2}|{3, 4, 5} and b2 = {3, 4}|{1, 2, 5}, their exact flattening-rank pairs
6


--- Page 7 ---
(Rb1, Rb2) are (1, d), (d, 1), and (d + 1, d + 1) (C14). Moreover, the condition char(F) ∤(d + 1)
is sharp: whenever p | (d + 1), the slice identity Pd
j=1 Mj = u holds in Fp, collapsing Rb1(a(d))
from d + 1 to d while Vd becomes reducible (C15). For every strictly interior weight θ = (t, 1 −t)
(t ∈(0, 1)) and every d ≥2 (char(F) ∤(d + 1)),
wθ
a(d) = d + 1 > dt + d1−t = wθ
a(d)
1
 + wθ
a(d)
2
,
(8)
with unbounded violation ratio
wθ(a(d))
wθ(a(d)
1 ) + wθ(a(d)
2 )
=
d + 1
dt + d1−t ≥
d + 1
2 dmax(t,1−t) = Θ
dmin(t,1−t) −→∞
(d →∞)
(C16). In particular, at t = 1/2 this grows as ∼1
2
√
d (recovering [5, Example 6.2] with 3/(2
√
2)
at d = 2 and exceeding 50× at d = 104), whereas for general t ∈(0, 1) the growth exponent
is min(t, 1 −t) > 0. Thus no non-degenerate geometric average w(t,1−t) (t ∈(0, 1)) on B is
B-good.
(b) (Convex-envelope directional Lipschitz regularity of interpolation paths). In the setting of [5,
Theorem 2.10], let s ∈S have eQ(s) > 0 and set gs(t) := log Ft(s) for t ∈[0, 1]. Then gs is
continuous and convex on [0, 1] with log eQ(s) ≤gs(t) ≤(1 −t) log f0(s) + t log f1(s), and on
every interior subinterval [δ, 1 −δ] (0 < δ < 1
2), every pair δ ≤t1 < t2 ≤1 −δ satisfies the
base-invariant convex-envelope directional Lipschitz bounds
−log
f0(s)/ eQ(s)

δ
≤log Ft2(s) −log Ft1(s)
t2 −t1
≤log
f1(s)/ eQ(s)

δ
,
(9)
with endpoint derivative ordering ∂+gs(0) ≤log(f1(s)/f0(s)) ≤∂−gs(1). The bound (9) is sharp
among general convex functions on [0, 1] bounded below by log eQ(s) (attained by piecewise-linear
envelopes), though whether individual tensor paths saturate (9) remains open. On the W-state
W = e1 ⊗e1 ⊗e2 + e1 ⊗e2 ⊗e1 + e2 ⊗e1 ⊗e1 ∈(C2)⊗3, where eR(W) = Ri(W) = 2 and
eQ(W) = 2h(1/3) = 3 · 2−2/3 < 2 (33 = 27 < 32 = 25), the natural-logarithm symmetric Lipschitz
constant on [δ, 1 −δ] is uniformly bounded by the exact W-state spectral log-gap divided by δ:
LW (δ) ≤
5
3 ln 2 −ln 3
δ
=
1
3 ln(32/27)
δ
≈0.056633012265
δ
(C17).
Table 2: Selected exact zero-float numerical checkpoints from certificates C01–C17. All flattening
ranks use the bipartition notation Rb(a(d)) = d + 1.
Benchmark / Construction
Vrana–Zuiddam [5]
Present Work (v2)
Cert.
Spanning (d = 64, r = 1)
qVZ ≈330.17
qexact = 64 (5.16× fewer)
C01
Spanning (d = 1024, r = 1)
qVZ ≈8121.83
qexact = 1024 (7.93× fewer)
C02
PG(3, F2) tightness (d = 15, w = 7)
qVZ ≈6.95
τ(G2,4, F15, WH) = qexact = 4
C03
PG(2, F3) tightness (d = 13, w = 4)
qVZ ≈5.15
τ(G3,3, F13, WH) = qexact = 3
C03
SL2(F5) span on F5[x, y]4 vs. F5[x, y]5
SU(2) over C only
dim = 25/25 (k = 4) vs. 26/36 (k = 5)
C07
AutF2(P2,3) exhaustive order
Not classified
|AutF2(P2,3)| = 6 = 12 · |PGL2(F2)|
C11
AutF3(P2,3) exhaustive order
Not classified
|AutF3(P2,3)| = 96 = 22 · |PGL2(F3)|
C11
a(2) (d = 2, t = 1/2)
Rb = 3, ratio 3/(2
√
2)
Rb(a(2)) = 3, exact match (det T2 = 3)
C14
a(6) (d = 6, t = 1/2)
Not constructed
Rb(a(6)) = 7, ratio 7/(2
√
6) ≈1.429
C14, C16
a(104) (d = 104, t = 1/2)
Not constructed
Rb(a(104)) = 10001, ratio > 50.005×
C16
W-state spectral log-gap (δ = 0.1)
Qualitative continuity
LW (0.1) ≤0.566331 (gap ≈0.056633)
C17
3
Proof of Theorem 2.1: Exact Greedy-Floor Spanning and Pro-
jective Tightness
Proof of Theorem 2.1. Part (a). Set U0 := V , so dim U0 = d = u0. Inductively, given Uj with
dim Uj ≤uj, applying [5, Lemma 3.6] (for finite G over any F) or [5, Lemma 3.13] (for compact
7


--- Page 8 ---
101
102
103
Ambient leg dimension d
101
102
103
104
Translate count q
7.93 ×  fewer at d = 1024
(a) Exact greedy-floor vs.\ Vrana--Zuiddam bound
qVZ(d, d −1) = d(1 + ln d)
qexact(d, d −1) = d (optimal)
qVZ(d, d/2) = 2(1 + ln d)
qexact(d, d/2) = log2 d + 1
101
102
103
Dimension d = |PG(m −1, q)| = (qm −1)/(q −1)
2
3
4
5
6
7
8
Exact translate count τ(Gq, m, d, WH)
(b) Exact projective-hyperplane tightness (Thm.\ 1(c))
PG(m −1, 2): τ = qexact = m
PG(m −1, 3): τ = qexact = m
PG(m −1, 4): τ = qexact = m
PG(m −1, 5): τ = qexact = m
qVZ on PG(m −1, 2)
Submodularity floor ⌈d/(d −w)⌉= 2
Figure 1: Exact greedy-floor spanning multiplicity and projective-hyperplane tightness
(Theorem 2.1). (a) Exact greedy-floor translate count qexact(d, w) vs. Vrana–Zuiddam’s bound
qVZ(d, w) [5, Lemma 3.7] at codimension r = 1 and half-dimension w = d/2 (C01–C02), eliminating
the Θ(ln d) blowup at r = 1 (7.93× fewer translates at d = 1024). (b) Exact projective-hyperplane
tightness (Theorem 2.1(c), C03): τ({±1}d ⋊PGLm(Fq), Fd, WH) = m = qexact((qm −1)/(q −
1), (qm−1 −1)/(q −1)) across q ∈{2, 3, 4, 5} and m ∈{2, 3, 4, 5}.
K over C) yields gj+1 such that dim(Uj ∩gj+1W) ≤w
d dim Uj ≤w
d uj. Because dim(Uj ∩gj+1W)
is an integer, setting Uj+1 := Uj ∩gj+1W gives dim Uj+1 ≤⌊w
d uj⌋= uj+1.
For any uj ≥1,
w < d implies wuj < duj and hence uj+1 = ⌊wuj/d⌋≤uj −1 (Lean greedyStep_lt).
By
strong induction on u0 = d, uj hits 0 in qexact(d, w) ≤d steps (Lean greedySteps_le_d), giving
τ(G, V, W) ≤qexact(d, w) ≤d (and when w = 0, U1 = g1W = 0, so qexact(d, 0) = 1).
To prove qexact(d, w) < qVZ(d, w) strictly for every d ≥2 and 1 ≤w ≤d −1, set c := w/d ∈(0, 1).
By Part (b) below, qexact(d, w) ≤⌊ln d/ ln(1/c)⌋+ 1. Using the strict inequality ln(1/c) > 1 −c for
0 < c < 1 (since ec−1 > c for c ̸= 1), we obtain
qexact(d, w) ≤
ln d
ln(1/c) + 1 <
ln d
1 −c + 1 < 1 + ln d
1 −c
= qVZ(d, w),
where the second strict inequality uses
1
1−c > 1 (since c > 0). Exhaustive rational verification for
all 2016 pairs 2 ≤d ≤64, 1 ≤w ≤d −1 is recorded in C01 (and the rationalized codimension-1
inequality 2qexact(d, d −1) < 3d in Lean codim1_beats_vz_rational).
Part (b).
By induction on t ≥0, utdt ≤dwt (Lean greedyIter_mul_pow_le), so ut ≤
⌊d(w/d)t⌋(Lean greedyIter_le_div_pow). Moreover, by induction on t, the remaining hitting
time from ut satisfies qexact(d, w) ≤t + qexact(d, w; ut) ≤t + ut (formalized unconditionally in Lean
greedySteps_split, greedySteps_le_self, and greedy_two_phase_bound).
Minimizing over
0 ≤t ≤d yields the first inequality of (3); setting t = 0 gives d, and setting t = ⌊ln d/ ln(d/w)⌋+ 1
gives d(w/d)t < 1, hence ⌊d(w/d)t⌋= 0 and the second inequality of (3).
At codimension r = 1 (w = d−1), for every 1 ≤u ≤d we have (u−1)d = ud−d ≤ud−u = (d−
1)u < ud, so ⌊(d−1)u/d⌋= u−1 (Lean greedyStep_codim1), hence uj = d−j and qexact(d, d−1) = d
(Lean greedySteps_codim1_exact). Conversely, for any subspace W of codimension r, codimension
submodularity codim(X ∩Y ) ≤codim(X) + codim(Y ) gives dim(g1W ∩· · · ∩gqW) ≥d −qr,
forcing τ(G, V, W) ≥⌈d/r⌉(Lean codim_submodularity_lower_bound); at r = 1 this forces
τ(G, V, W) ≥d = qexact(d, d −1) unconditionally (Lean codim1_unconditional_optimality). At
d = 2m and w = 2m−1, ⌊(2m−1u)/2m⌋= ⌊u/2⌋(Lean greedyStep_half_dim), so uj = 2m−j for
0 ≤j ≤m and um+1 = 0, yielding qexact(2m, 2m−1) = m + 1 (Lean greedySteps_pow2_half, C02).
Part (c). Fix a prime power q ≥2, an integer m ≥2, and a field F with char(F) ̸= 2. Let
X := PG(m−1, Fq) be the set of 1-dimensional subspaces of Fm
q , of cardinality d = (qm−1)/(q−1) =
8


--- Page 9 ---
1 + q + · · · + qm−1, and let {ex : x ∈X} be the standard basis of V = Fd. The finite group
Gq,m = {±1}d ⋊PGLm(Fq) acts on V by (ϵ, A) · ex = ϵAx eAx.
Step 1 (Absolute irreducibility). Let A := spanF ρ(Gq,m) ⊆EndF(V ). For each x ∈X, let
Dx ∈{±1}d ≤Gq,m negate ex and fix ey (y ̸= x). Since char(F) ̸= 2, the coordinate projection
Ex,x =
1
2(I −Dx) lies in A.
Because GLm(Fq) acts transitively on Fm
q \ {0}, PGLm(Fq) acts
transitively on X: for every x, y ∈X there exists Ay,x ∈PGLm(Fq) with Ay,x(x) = y, and then
Ey,x = Ey,yρ(Ay,x)Ex,x ∈A. Hence A = EndF(V ), proving that Gq,m acts absolutely irreducibly on
V .
Step 2 (Exact translate count τ(Gq,m, Fd, WH) = m). Fix a projective hyperplane H ⊂X (the
projectivization of a (m −1)-dimensional subspace eH ⊂Fm
q ), so |H| = (qm−1 −1)/(q −1) = w and
WH = spanF{ex : x ∈H} has dimension w. For any g = (ϵ, A) ∈Gq,m, diagonal signs preserve
coordinate spans, so gWH = spanF{ex : x ∈A(H)}. Therefore, for any g1, . . . , gt ∈Gq,m with
gj = (ϵj, Aj),
g1WH ∩· · · ∩gtWH = spanF
n
ex : x ∈
t\
j=1
Aj(H)
o
.
Each Aj( eH) is a hyperplane (codimension 1) in Fm
q , so dimFq(Tt
j=1 Aj( eH)) ≥m −t. Whenever t ≤
m−1, this dimension is at least 1 (Lean proj_hyperplane_intersection_dim_lb), so Tt
j=1 Aj(H) ̸=
∅and Tt
j=1 gjWH ̸= 0. Thus τ(Gq,m, Fd, WH) ≥m. Conversely, choosing A1, . . . , Am ∈PGLm(Fq)
mapping H to the m coordinate hyperplanes {zj = 0} ⊂PG(m−1, Fq) gives Tm
j=1 Aj(H) = ∅, hence
τ(Gq,m, Fd, WH) = m.
Step 3 (Exact greedy-floor value qexact(d, w) = m). Define sk := (qk −1)/(q −1) (0 ≤k ≤m), so
d = sm and w = sm−1. We claim ⌊(sm−1sk+1)/sm⌋= sk for every 0 ≤k ≤m −1. Setting A := qm−1
and B := qk (so 1 ≤B ≤A), multiplying by (q −1)2 > 0 gives
(A −1)(qB −1) −(B −1)(qA −1) = (q −1)(A −B) ≥0,
(B + q −2)(qA −1) −(A −1)(qB −1) = (q −2)qA + A + (q −1)B −(q −1) ≥A > 0
(using q ≥2 and B ≥1). Dividing by (q −1)2sm gives sk ≤sm−1sk+1/sm < sk + 1, proving
⌊sm−1sk+1/sm⌋= sk (Lean proj_hyperplane_step_exact). By induction on k, the greedy tra-
jectory is uj = sm−j (0 ≤j ≤m), hitting um = s0 = 0 in exact time qexact(d, w) = m (Lean
proj_hyperplane_greedySteps_exact, C03).
Part (d). Replacing [5, Lemma 3.7] by Part (a) verbatim in the proof of [5, Lemmas 3.8
and 4.3] (applied to the i-th leg of a, of dimension d and restriction kernel dimension d −r) yields
a ≤⟨qexact(d, d −r)⟩⊗b. Whenever a⊗n is i-irreducible, applying the same bound to the i-th leg of
a⊗n (dimension dn, kernel dimension dn −rn) yields a⊗n ≤⟨qexact(dn, dn −rn)⟩⊗b⊗n. When d ≥2
and 1 ≤r < d, we have 1 ≤dn −rn ≤dn −1 (Lean reverse_mono_strict_regime), so Part (a)
gives strict improvement over [5, Lemmas 3.8 and 4.3] for every n ≥1 (C04); at the degenerate
boundary r = d (w = 0) and d ∈{1, 2}, both qexact(d, 0) = 1 and ⌊1 + ln d⌋= 1 coincide.
4
Proof of Theorem 2.2: SL2(Fp) Spanning, Full Automorphism
Rigidity, and Spectrum
Proof of Theorem 2.2. Part (a). Fix a prime p and 0 ≤k ≤p −1. Because char(F) = p, its
prime subfield is Fp, and the finite group SL2(Fp) ≤GL2(F) has order p(p2 −1) ≥6 (Lean
sl2_order_ge_six). In the monomial basis ej := xk−jyj (0 ≤j ≤k) of Fp[x, y]k, let Ut :=
 1 −t
0 1
 ∈
SL2(Fp) (t ∈Fp), whose inverse U−1
t
=
 1 t
0 1
 induces the substitution x 7→x + ty, y 7→y, and let
Lt :=
 1 0
−t 1
 ∈SL2(Fp), inducing x 7→x, y 7→y + tx. By the binomial theorem,
ρk(Ut)ej = (x + ty)k−jyj =
k−j
X
r=0
 
k −j
r
!
trej+r =
k
X
r=0
trArej,
9


--- Page 10 ---
where (Ar)j+r,j =
k−j
r
 for 0 ≤j ≤k −r and 0 otherwise.
Because k ≤p −1, the k + 1
elements t = 0, 1, . . . , k ∈Fp are pairwise distinct (Lean vandermonde_nodes_distinct), so the
(k + 1) × (k + 1) Vandermonde matrix (tr)0≤t,r≤k is invertible over Fp. Hence every Ar (0 ≤r ≤k)
lies in the Fp-algebra A := spanFp ρk(SL2(Fp)); in particular A1 (with A1ej = (k −j)ej+1) and
Ak = Ek,0 lie in A. Symmetrically, Vandermonde inversion on ρk(Lt) places B1 (with B1ej = jej−1)
and Bk = E0,k in A.
Since A is closed under matrix multiplication, Ek,k = AkBk ∈A. For any 0 ≤i, j ≤k, Ak−j
1
sends ej to (k −j)! ek and maps every er (r ̸= j) into span{es : s ̸= k}, while Bk−i
1
sends ek to k!
i! ei.
Therefore
Bk−i
1
(AkBk)Ak−j
1
= k!
i! (k −j)! Ei,j ∈A.
Because 0 ≤i, j ≤k < p, neither k!/i! nor (k −j)! is divisible by p (Lean matrix_unit_
scalar_coprime, sl2_matrix_unit_identity_p5_k3–p7_k6, C05), so their product lies in F×
p and
Ei,j ∈A for all i, j. Extending scalars from Fp to F gives spanF ρk(SL2(Fp)) = EndF(F[x, y]k), so ρk
is absolutely irreducible. By [5, Lemma 4.6(ii)], the contragredient dual ρ∗
k(g) = ρk(g−1)T is also abso-
lutely irreducible. Since polynomial substitution is a ring homomorphism, ρm−1(g)(f) · ρn−1(g)(h) =
ρm+n−2(g)(f·h), which dualizes to (ρ∗
m−1(g)⊗ρ∗
n−1(g)⊗ρm+n−2(g))Pm,n = Pm,n for every g ∈SL2(Fp)
(C06). Whenever p > m + n −2, all three leg degrees satisfy m −1, n −1, m + n −2 ≤p −1,
so every πPm,n is absolutely i-irreducible for all i ∈[3], and [5, Corollary 4.7] yields the claimed
log-star-convexity over F.
0
1
2
3
4
5
6
7
8
9
Homogeneous polynomial degree k
0.2
0.4
0.6
0.8
1.0
dimp span ρk(SL2(p))/(k + 1)2
(a) Exact SL2(p) spanning phase transition (C07)
p = 2 (drop at k = 2)
p = 3 (drop at k = 3)
p = 5 (drop at k = 5)
p = 7 (drop at k = 7)
2
4
6
8
10
12
Output leg degree k3 = m + n −2 (m, n ≥2)
2
3
5
7
11
13
Field characteristic p
P2, 3, p = 2: leg 3 (k = 3) SL2(4)-irred.,
but leg 2 (k = 2) obstructed (C10)
(b) Exact 3-leg i-irreducibility threshold (Thm.\ 2)
p > m + n −2: all 3 legs SL2(p)-abs.\ irred.
p ≤m + n −2: obstructed in full Aut(Pm, n)
Exact boundary p = m + n −2
Figure 2: Exact SL2(Fp) spanning phase transition and 3-leg i-irreducibility threshold
(Theorem 2.2). (a) Normalized Fp-span dimension dimFp span ρk(SL2(Fp))/(k + 1)2 across p ∈
{2, 3, 5, 7} (C07), showing full End for 0 ≤k ≤p −1 and strict drop at k = p. (b) Complete 3-leg
i-irreducibility phase diagram in the (m + n −2, p) plane (m, n ≥2): above p = m + n −2, all
three legs are SL2(Fp)-absolutely irreducible; on or below, Full Automorphism Rigidity (6) plus
Lucas’s theorem unconditionally obstruct simultaneous 3-leg irreducibility (highlighting the isolated
single-leg Steinberg point k = 3, p = 2 over F4 vs. the reducible leg k = 2 of P2,3, C10).
Part (b). Step 1 (Full Automorphism Rigidity (6) over every field F). Let F be any field and
m, n ≥2. Write Vk := F[x, y]k. As recorded above, a triple (A′, B′, C) ∈GL(V ∗
m−1) × GL(V ∗
n−1) ×
GL(Vm+n−2) fixes Pm,n if and only if A := ((A′)T )−1 ∈GL(Vm−1), B := ((B′)T )−1 ∈GL(Vn−1), and
C ∈GL(Vm+n−2) satisfy
C(f · h) = A(f) · B(h)
∀f ∈Vm−1, h ∈Vn−1.
(10)
Set hj := xm−1−jyj ∈Vm−1 (0 ≤j ≤m −1) and ki := xn−1−iyi ∈Vn−1 (0 ≤i ≤n −1). Because
n ≥2 and B is invertible, B(k0), B(k1) ∈Vn−1 are nonzero and non-proportional homogeneous
polynomials of degree n−1 in the UFD F[x, y]. Every divisor of a homogeneous polynomial in F[x, y]
10


--- Page 11 ---
is homogeneous; let D := gcd(B(k0), B(k1)) be homogeneous and write B(k0) = Dp0, B(k1) = Dp1
with gcd(p0, p1) = 1 and deg p0 = deg p1 = r ≥1 (since B(k0), B(k1) are non-proportional).
For every 0 ≤j ≤m −2, the identity hjk1 = hj+1k0 and (10) yield A(hj)B(k1) = A(hj+1)B(k0);
cancelling D ̸= 0 in the integral domain F[x, y] gives
A(hj) · p1 = A(hj+1) · p0
(0 ≤j ≤m −2).
By induction on s ∈{0, . . . , m −1}, we have A(h0)ps
1 = A(hs)ps
0. At s = m −1, pm−1
0
| A(h0)pm−1
1
;
since gcd(p0, p1) = 1, gcd(pm−1
0
, pm−1
1
) = 1 and hence pm−1
0
| A(h0). Writing A(h0) = Q · pm−1
0
and
comparing degrees yields
m −1 = deg A(h0) = deg Q + (m −1)r.
Since m ≥2 and r ≥1, this forces r = 1 and deg Q = 0 (Lean aut_rigidity_degree_forcing), so
Q = c ∈F× and p0, p1 ∈F[x, y]1 are linearly independent linear forms! Substituting A(h0) = c pm−1
0
into A(h0)ps
1 = A(hs)ps
0 and cancelling ps
0 ̸= 0 gives A(xm−1−sys) = c pm−1−s
0
ps
1 for all 0 ≤s ≤m−1.
Since p0, p1 form a basis of F[x, y]1, there is a unique g ∈GL2(F) with ρ1(g)(x) = p0 and ρ1(g)(y) = p1,
so A = c ρm−1(g).
Next, for every 0 ≤i ≤n−2, the identity h0ki+1 = h1ki gives cpm−1
0
B(ki+1) = cpm−2
0
p1B(ki), so
p0B(ki+1) = p1B(ki). By the identical induction, pn−1
0
| B(k0) with deg B(k0) = n −1, so B(k0) =
c′pn−1
0
(c′ ∈F×) and B(xn−1−iyi) = c′ pn−1−i
0
pi
1, i.e., B = c′ ρn−1(g) with the same g ∈GL2(F).
Finally, for all f ∈Vm−1 and h ∈Vn−1, C(f · h) = cc′ ρm−1(g)(f)ρn−1(g)(h) = cc′ ρm+n−2(g)(f · h);
since the monomial products hjki span Vm+n−2, we conclude C = cc′ ρm+n−2(g). Converting back
via A′ = (A−1)T = c−1ρ∗
m−1(g) and B′ = (B−1)T = (c′)−1ρ∗
n−1(g) proves (6) (C11).
Step 2 (Unconditional 3-leg i-irreducibility threshold). Suppose char(F) = p > 0 and m, n ≥2.
Any concise representative equivalent to Pm,n is related by invertible leg maps, so any symmetry
group acting on it transports faithfully to a subgroup of AutF(Pm,n). By (6), every element of
AutF(Pm,n) acts on leg 3 as a nonzero scalar multiple of ρm+n−2(g) and on legs 1 and 2 as nonzero
scalar multiples of ρ∗
m−1(g) and ρ∗
n−1(g). Since scalar multiples preserve every subspace, a subspace
of Vk is invariant under all of GL2(F) if and only if it is invariant under the leg action of all of
AutF(Pm,n) (and its annihilator in V ∗
k is invariant under ρ∗
k and all scalars).
For any k ≥0, define Sk := spanF{(αx + βy)k : α, β ∈F} ⊆Vk. Then Sk ̸= 0 (as xk ∈Sk) and
Sk is GL2(F)-invariant. By the binomial expansion (αx + βy)k = Pk
r=0
k
r
αk−rβrxk−ryr, we have
Sk ⊆spanF{xk−ryr : p ∤
k
r
}. Thus if Vk (or V ∗
k ) is irreducible under any subgroup of AutF(Pm,n),
we must have p ∤
k
r
 for every 0 ≤r ≤k. By Lucas’s theorem, this holds if and only if every base-p
digit of k below its leading digit equals p −1, i.e., k + 1 = cpe for some e ≥0 and 1 ≤c ≤p −1.
Now suppose all three leg degrees k1 = m −1, k2 = n −1, k3 = m + n −2 satisfy kℓ+ 1 = cℓpeℓ
with 1 ≤cℓ≤p −1. Then c1pe1 = m ≥2, c2pe2 = n ≥2, and c1pe1 + c2pe2 = c3pe3 + 1. If
e3 = 0, then m + n −1 = c3 < p, so m + n −2 < p. If e3 ≥1, then p | (m + n −1) (Lean
base_p_lucas_divisibility):
• e1 ≥1 and e2 ≥1 gives p | m, p | n, hence p | (m + n) −(m + n −1) = 1, impossible;
• e1 = 0 and e2 ≥1 gives p | (m −1), contradicting 1 ≤m −1 = c1 −1 < p (and symmetrically for
e1 ≥1, e2 = 0);
• e1 = e2 = 0 gives m + n −1 = c1 + c2 −1 ≤2p −3 < 2p, so p | (m + n −1) forces m + n −1 ≤p,
i.e., m + n −2 < p.
This base-p digit impossibility is formalized in Lean three_leg_diophantine_threshold (and
verified exhaustively in C09). At k = p, p |
p
r
 for all 0 < r < p (Lean binom_div_prime_at_p), so
Wp = spanF{xp, yp} is explicitly 2-dimensional and GL2(F)-invariant inside the (p + 1)-dimensional
space Vp (Lean frobenius_subspace_proper, C08). Combining with Part (a), all three legs of Pm,n
(m, n ≥2) are i-irreducible if and only if p > m + n −2.
Inline proof of the k = 3, p = 2 SL2(F4) contrast. Over F4 = F2[ω] (ω2 + ω + 1 = 0; Lean
f4_steinberg_k3_eigenvalues), let W ⊆F4[x, y]3 be a nonzero SL2(F4)-invariant subspace. The
diagonal element Dω = diag(ω, ω2) ∈SL2(F4) acts on (x3, x2y, xy2, y3) with eigenvalues (1, ω2, ω, 1),
so W splits into Dω-eigenspaces: W = (W ∩span{x3, y3}) ⊕(W ∩F4x2y) ⊕(W ∩F4xy2). Under
11


--- Page 12 ---
U1 : x 7→x + y, y 7→y and L1 : x 7→x, y 7→y + x, if x2y ∈W then U1(x2y) −x2y = y3 ∈W,
L1(x2y) −x2y = x3 ∈W, and U1(x3) −x3 −x2y −y3 = xy2 ∈W, forcing W = F4[x, y]3 (and
symmetrically if xy2 ∈W). Otherwise W ⊆span{x3, y3}, so take a nonzero αx3 + βy3 ∈W: if
α ̸= 0, then U1(αx3 + βy3) −(αx3 + βy3) = α(x2y + xy2 + y3) ∈W, whose ω2-eigenspace projection
is αx2y ̸= 0, a contradiction (and if α = 0, β ̸= 0, apply L1). Thus F4[x, y]3 is SL2(F4)-irreducible
(indeed dimF4 span ρ3(SL2(F4)) = 16, C10), illustrating Steinberg’s tensor product theorem [2] on a
single leg even though leg 2 (k = 2) of P2,3 remains obstructed in characteristic 2.
Part (c). Let m, n ≥1 and char(F) /∈{2, . . . , m+n−2}. If m = n = 1, then P1,1 = ⟨1⟩and every
f ∈∆F satisfies f(⟨1⟩) = 1, so ∆F(P1,1) = {1} = [min(1, 1), 1+1−1] unconditionally over every field
F (Lean poly_mult_m1_n1_trivial, C12). Assume henceforth m+n−2 ≥1, and set s := min(m, n)
and R := m + n −1. Notice that char(F) /∈{2, . . . , m + n −2} automatically guarantees |F| ≥R
(either char(F) = 0 with |F| = ∞, or char(F) = p > m + n −2 with |F| ≥p ≥m + n −1 = R; Lean
char_not_in_bad_range_iff, char_threshold_implies_field_size), so no separate cardinality
hypothesis is needed.
Endpoint inclusion ∆F(Pm,n) ⊆[s, R]. Choose R−1 = m+n−2 ≥1 distinct points α1, . . . , αR−1
in the prime subfield of F (note s ≤R −1 by Lean poly_mult_min_le_eval_points). Evaluating
f ∈F[x]<m and g ∈F[x]<n at α1, . . . , αR−1 together with the leading-coefficient product fm−1gn−1
(evaluation at ∞) determines fg ∈F[x]<R via an invertible R × R generalized Vandermonde matrix,
giving RF(Pm,n) ≤R (C12). Since R3(Pm,n) = R, we have eRF(Pm,n) = R. Conversely, restricting
to the s Lagrange basis polynomials on α1, . . . , αs diagonalizes Pm,n onto ⟨s⟩, so ⟨s⟩≤F Pm,n and
s ≤eQF(Pm,n) ≤min(R1, R2) = s. Thus ∆F(Pm,n) ⊆[s, R] with both endpoints attained.
Full interval connectivity.
• Case 1 (char(F) = p > m+n−2): By Part (a), log ∆F(Pm,n) ⊂R is star-convex, hence connected.
Since ∆F is compact and evaluation f 7→f(Pm,n) is continuous with f(Pm,n) ≥s ≥1, ∆F(Pm,n)
is a compact connected subset of R>0, hence a closed interval whose endpoints are eQF(Pm,n) = s
and eRF(Pm,n) = R by Strassen duality [3, Theorem 3.8].
• Case 2 (char(F) = 0, arbitrary cardinality): Let TF := N[Pm,n]F ⊆SF and TC := N[Pm,n]C ⊆SC
be the subsemirings generated by Pm,n with their induced preorders. Every A, B ∈N[Pm,n]
has 0/1 entries in Q. We claim A ≤F B
=⇒
A ≤C B: indeed, if A = (L1 ⊗L2 ⊗L3)B
for matrices L1, L2, L3 over F, then the finite set S ⊂F of all entries of L1, L2, L3 generates a
subfield K := Q(S) ⊆F of finite transcendence degree over Q. Since C is algebraically closed of
characteristic 0 and transcendence degree 2ℵ0 over Q, there exists a field embedding ι : K ,→C
fixing Q pointwise. Applying ι entrywise to (L1, L2, L3) gives (ι(L1) ⊗ι(L2) ⊗ι(L3))B = A over
C, proving A ≤C B. Consequently, for every spectral point g ∈∆(SC), the restriction h := g|TC
is monotone for ≤F and thus defines a spectral point h ∈∆(TF). By Strassen’s Extension
Theorem [3, Proposition 3.3] ([5, Proposition 2.15]), h extends to a spectral point f ∈∆(SF) with
f(Pm,n) = g(Pm,n). Therefore ∆C(Pm,n) ⊆∆F(Pm,n). Over C, [5, Theorem 3.12] and Strassen
duality give ∆C(Pm,n) = [s, R], so [s, R] = ∆C(Pm,n) ⊆∆F(Pm,n) ⊆[s, R], proving (7) for every
characteristic-0 field F of arbitrary cardinality!
Finally, over C, the ADE classification lists all finite subgroups of SL2(C) as cyclic, binary dihedral,
2T (order 24, max irrep dim 3), 2O (order 48, max dim 4), and 2I (order 120, max dim 6; Lean
ade_binary_icosahedral_irrep_sum, C13), capping finite-subgroup irreducibility of C[x, y]k at
k ≤5.
5
Proof of Theorem 2.3: Non-Crossing Gaps and Convex Lipschitz
Paths
Proof of Theorem 2.3. Part (a).
Fix d ≥2 and a field F with char(F) ∤(d + 1).
Let Vd =
{(x1, . . . , xd+1) ∈Fd+1 : Pd+1
i=1 xi = 0} with the coordinate-permutation action of Sd+1.
Step 1 (Irreducibility of Vd and exact B-membership). Let U ⊆Vd be a nonzero Sd+1-invariant
subspace and choose 0 ̸= x = (x1, . . . , xd+1) ∈U. If x1 = · · · = xd+1 = c, then (d+1)c = Pd+1
i=1 xi = 0,
forcing c = 0 since char(F) ∤(d + 1), a contradiction. Hence x has two distinct coordinates xr ̸= xs
12


--- Page 13 ---
(1 ≤r < s ≤d+1). Applying the transposition (r s) ∈Sd+1 yields x−(r s)·x = (xr−xs)(er−es) ∈U,
so er −es ∈U. By 2-transitivity of Sd+1 on [d + 1], ei −ej ∈U for all i ̸= j, which span Vd; thus
U = Vd and Vd is irreducible over F.
Because char(F) ∤(d+1), the vectors fi = ei−
1
d+1
Pd+1
j=1 ej ∈Vd (1 ≤i ≤d+1) satisfy Pd+1
i=1 fi = 0
and σ · fi = fσ(i) for every σ ∈Sd+1, with {f1, . . . , fd} a basis of Vd and fd+1 = −Pd
j=1 fj. Hence
u = Pd+1
i=1 f⊗2
i
and v = Pd+1
i=1 f⊗3
i
are Sd+1-invariant, so a(d)
1 , a(d)
2 , a(d) ∈V ⊗5
d
are all fixed by the
single finite group G = Sd+1 acting via the same irreducible representation ρVd on all five legs. For any
Sd+1-invariant T ∈V ⊗5
d
, each 1-leg flattening image is an Sd+1-invariant subspace of the irreducible
module Vd; hence T is concise in V ⊗5
d
as soon as T ̸= 0. Step 2 shows Rb1(a(d)
1 ) = 1, Rb1(a(d)
2 ) = d,
Rb1(a(d)) = d + 1, so all three tensors are nonzero, concise, and lie in B per Vrana–Zuiddam’s exact
definition (Section 2.1), with a(d) ≤a(d)
1
⊕a(d)
2 .
Step 2 (Exact bipartition flattening ranks and modular collapse). In the basis {f1, . . . , fd} of Vd, set
Dj := fj ⊗fj (1 ≤j ≤d) and Dd+1 := fd+1 ⊗fd+1 = Pd
r,s=1 fr ⊗fs. Then u = Pd
j=1 Dj +Dd+1, and
substituting fd+1 = −Pd
j=1 fj in the third leg of v yields v = Pd
j=1 Mj ⊗fj, where Mj := Dj −Dd+1
(1 ≤j ≤d). Because d ≥2, Dd+1 has coefficient 1 on f1 ⊗f2 while D1, . . . , Dd are purely diagonal,
so {D1, . . . , Dd, Dd+1} are linearly independent in V ⊗2
d
. In this basis, the (d+ 1)× (d+ 1) coordinate
matrix of (M1, . . . , Md, u) is
Td =
 
Id
1d
−1T
d
1
!
,
det(Td) = 1 −(−1T
d )Id1d = d + 1 ̸= 0 in F
(Lean schur_complement_det_exact, C14). Therefore {M1, . . . , Md, u} are linearly independent in
V ⊗2
d
(in particular u ̸= 0 and v ̸= 0). Across b1 = {1, 2}|{3, 4, 5}:
• a(d)
1
= u12 ⊗v345 has Rb1(a(d)
1 ) = 1;
• a(d)
2
= Pd
j=1(Mj)12 ⊗(u34 ⊗(fj)5) has Rb1(a(d)
2 ) = d since {Mj}d
j=1 and {u34 ⊗fj}d
j=1 are both
linearly independent;
• a(d) = u12 ⊗v345 + Pd
j=1(Mj)12 ⊗(u34 ⊗(fj)5) has Rb1(a(d)) = d + 1 because {M1, . . . , Md, u}
are linearly independent and {u ⊗f1, . . . , u ⊗fd, v} are linearly independent in V ⊗3
d
(indeed,
Pd
j=1 cj(u ⊗fj) + c0v = 0 implies cju + c0Mj = 0 on leg-5 coefficient fj for all j, forcing
c0 = c1 = · · · = cd = 0).
By leg symmetry {1, 2} ↔{3, 4}, the b2-flattening ranks of a(d)
1 , a(d)
2 , a(d) are d, 1, d + 1. Conversely,
if char(F) = p | (d + 1), then det(Td) = d + 1 ≡0 (mod p) (Lean collapse_sum_Mj_eq_u_mod_p),
and explicitly Pd
j=1 Mj = Pd
j=1 Dj −dDd+1 = Pd
j=1 Dj + Dd+1 = u in Fp, collapsing Rb1(a(d)) to d
while F · (1, . . . , 1) ⊂Vd becomes a 1-dimensional Sd+1-invariant line (C15).
Step 3 (Strict violation and unboundedness across all t ∈(0, 1)). For any t ∈(0, 1) and d ≥2,
dt > 1 and d1−t > 1, so
(d + 1) −(dt + d1−t) = (dt −1)(d1−t −1) > 0,
proving (8) (Lean strict_violation_rational_factorization, strict_violation_power_gap).
Moreover, dt + d1−t ≤2dmax(t,1−t) gives
d + 1
dt + d1−t ≥
d + 1
2 dmax(t,1−t) > 1
2dmin(t,1−t) −→∞
(formalized
over
all
rational
weights
t
=
a/b
∈
(0, 1)
in
Lean
violation_unbounded_general_rational_weight,
and
at
t
=
1/2
in
violation_equal_weight_identity,
violation_unbounded_half_weight,
and
bipartition_noncrossing_d2_checkpoint; C16).
Part (b). Let s ∈S have eQ(s) > 0. Because Ft ∈∆for every t ∈[0, 1] [5, Theorem 2.10(i)],
Strassen duality gives Ft(s) ≥eQ(s) > 0 for every t ∈[0, 1]. For every strictly interior t ∈(0, 1), in
Definition (1) (Ft(s) = sup{wt(a)1/n : n ≥1, a ∈A, a ≤s⊗n}), any pair (n, a) with f0(a) = 0 or
f1(a) = 0 contributes wt(a)1/n = 0 < eQ(s) ≤Ft(s) and therefore does not affect the supremum.
13


--- Page 14 ---
20
40
60
80
100
Representation dimension d (char()̸ ∣d + 1)
1
2
3
4
5
Violation ratio 
d + 1
dt + d1 −t
VZ Ex.\ 6.2 (d = 2, t = 1/2): 
3
2√2 ≈1.061
(a) Unbounded non-crossing violation Θ(dmin(t, 1 −t))
t = 1/2: ∼1
2d1/2
t = 1/3: ∼d1/3
t = 1/4: ∼d1/4
-goodness threshold ( = 1)
0.1
0.2
0.3
0.4
0.5
Interior margin δ on [δ, 1 −δ]
10−1
100
101
Certified Lipschitz envelope Ls(δ) (nat.\ log)
δ = 0.1: LW ≤0.5663
(b) Convex-envelope Lipschitz bound & W-state log-gap
Generic ln 2 spectral gap: (ln 2)/δ
W-state spectral log-gap: (5
3ln 2 −ln 3)/δ
Figure 3: Unbounded non-crossing B-goodness violation and convex-envelope Lipschitz
regularity (Theorem 2.3). (a) Exact violation ratio (d + 1)/(dt + d1−t) = Θ(dmin(t,1−t)) for a(d)
across d ∈[2, 100] and t ∈{1/2, 1/3, 1/4}, recovering [5, Example 6.2] at d = 2, t = 1/2 (C14, C16).
(b) Certified convex-envelope interior Lipschitz constant Ls(δ) on [δ, 1 −δ], comparing a generic ln 2
spectral gap against the exact W-state spectral log-gap (5
3 ln 2 −ln 3)/δ ≈0.056633/δ (C17).
Restricting to the nonempty set of pairs with f0(a) > 0 and f1(a) > 0, taking logarithms yields for
all t ∈(0, 1):
gs(t) = log Ft(s) = sup
n 1 −t
n
log f0(a) + t
n log f1(a)


 n ≥1, a ∈A, a ≤s⊗n, f0(a), f1(a) > 0
o
.
As a pointwise supremum of affine functions of t (finite everywhere since Ft(s) ≤eR(s) < ∞),
gs is convex on (0, 1).
By [5, Theorem 2.10(v)], t 7→Ft ∈∆is continuous on [0, 1], hence
t 7→Ft(s) ≥eQ(s) > 0 is continuous on [0, 1], so gs(t) = log Ft(s) is continuous on [0, 1] and
convex on (0, 1), therefore convex on all of [0, 1] with gs(0) = log f0(s), gs(1) = log f1(s), and
gs(t) ≥log eQ(s) =: m everywhere!
By monotonicity of difference quotients of a convex function on [0, 1], for every δ ≤t1 < t2 ≤1−δ
(0 < δ < 1/2),
m −gs(0)
δ
≤gs(t1) −gs(0)
t1
≤gs(t2) −gs(t1)
t2 −t1
≤gs(1) −gs(t2)
1 −t2
≤gs(1) −m
δ
,
yielding (9) (Lean convex_directional_lipschitz_cleared; note the first inequality holds because
m −gs(0) ≤0 and t1 ≥δ, and the last because gs(1) −m ≥0 and 1 −t2 ≥δ). Taking t1 ↓0
and t2 ↑1 in gs(t1)−gs(0)
t1
≤gs(1) −gs(0) ≤gs(1)−gs(t2)
1−t2
gives ∂+gs(0) ≤log(f1(s)/f0(s)) ≤∂−gs(1)
(Lean convex_endpoint_slope_ordering). Among arbitrary convex functions on [0, 1] bounded
below by m, the piecewise-linear envelope h(t) = max(g0 −g0−m
δ
t, m, g1 −g1−m
δ
(1 −t)) saturates
the boundary slopes (Lean piecewise_linear_envelope_saturation).
For the W-state, border rank 2 implies
eR(W) = Ri(W) = 2 (so f0(W), f1(W) ≤2
for every f0, f1
∈∆C), while
eQ(W) = 2h(1/3)
= 3 · 2−2/3 [4, 1].
Since 33
= 27 <
32 = 25 (Lean w_state_spectral_log_gap_pos), evaluating (9) in natural logarithms yields
the W-state spectral log-gap ln(2/ eQ(W)) =
5
3 ln 2 −ln 3 =
1
3 ln(32/27) ∈( 10
177,
567
10000) (Lean
w_state_gap_rational_enclosure, C17).
6
Formal Verification, Lean 4.36.0 Trust Boundary, and SHA-256
Certificate Ledger
All formal proofs, exact-Z/Q verifiers, certificates, tests, and figure generators are bundled directly
inside the canonical v2 deposit:
14


--- Page 15 ---
1. Standalone
pure
Init-only
Lean
4.36.0
formalization
(lean/AsymptoticSpectrumSharpV2.lean):
zero
external
imports,
compiled
under
lean
-DwarningAsError=true (exit 0, 0 warnings), with 64 publicly audited theorems whose #print
axioms audit (data/lean_axioms_audit.txt) confirms 0 sorryAx, 0 Classical.choice, and
0 Lean.ofReduceBool (zero native_decide).
2. AST-audited zero-float exact-Z/Q verifier (src/verify_tensor_spectrum_v2.py): Pure
Python stdlib (int, fractions.Fraction) enforcing AST_AUDIT = (0, 0, 0) (zero float lit-
erals, zero float/complex/Decimal calls, zero float-module imports), emitting 18 canon-
ical SHA-256 certificates (data/certificates/C01.json–C18.json), MANIFEST.json, and
data/verification_report.json.
3. Adversarial test suite (tests/test_tensor_spectrum_v2.py): 125 passing tests under
pytest -W error, independently checking AST compliance, Lean axiom cleanliness, SHA-256
manifest integrity, projective hyperplane intersections, SL2(Fp) homomorphisms, AutFp(Pm,n)
rigidity, modular collapse, and rational log enclosures.
7
Conclusion and Open Problems
We have established three sharp structural and quantitative strengthenings of the Vrana–Zuiddam
asymptotic-spectrum framework [5]: (1) an exact integer-floor greedy spanning multiplicity eliminat-
ing the Θ(ln d) blowup at codimension 1 and shown to be attained verbatim across all prime-power
densities by the absolutely irreducible projective-hyperplane groups {±1}d ⋊PGLm(Fq); (2) con-
structive finite-group SL2(Fp) log-star-convexity for polynomial multiplication in characteristic
p > maxj(mj + nj −2), a full UFD classification of AutF(Pm,n) over every field proving that
p > m + n −2 is the unconditional 3-leg i-irreducibility threshold for m, n ≥2, and the exact
single-tensor spectrum ∆F(Pm,n) = [min(m, n), m + n −1] whenever char(F) /∈{2, . . . , m + n −2}
(covering arbitrary-cardinality characteristic-0 fields via finitely generated subfield embeddings and
Strassen extension); and (3) an Sd+1-invariant 5-tensor family in B exhibiting unbounded non-
crossing B-goodness violation Θ(dmin(t,1−t)) →∞for every t ∈(0, 1) and char(F) ∤(d + 1) (with
sharp collapse at p | (d + 1)), paired with convex-envelope directional Lipschitz bounds on log Ft(s).
Two concrete open problems remain directly framed by our results:
Open Problem 7.1 (Positive-characteristic log-star-convexity below the i-irreducibility barrier).
For m, n ≥2 and a prime p ≤m + n −2 (the smallest case being P2,2 over F2 or F2), Theorem 2.2(b)
proves that no symmetry group can make all three legs of Pm,n irreducible. Does log ∆F(Pm,n)
nevertheless remain star-convex (or even connected as a closed interval) via non-symmetry methods,
or does ∆Fp(Pm,n) exhibit genuine disconnection below p = m + n −1?
Open Problem 7.2 (Saturation of convex-envelope interior Lipschitz slopes on tensor paths). For
complex 3-tensors s ∈SC with eQ(s) < eR(s), can Vrana–Zuiddam interpolation paths t 7→log Ft(s)
approach the convex-envelope slope ceiling (9) on [δ, 1 −δ] as δ ↓0, or do tensor interpolation paths
satisfy a strictly tighter modulus of continuity near the endpoints t ∈{0, 1}?
References
[1] Matthias Christandl, Péter Vrana, and Jeroen Zuiddam. Universal points in the asymptotic
spectrum of tensors. Journal of the American Mathematical Society, 36(1):31–79, 2023.
[2] Robert Steinberg. Representations of algebraic groups. Nagoya Mathematical Journal, 22:33–56,
1963.
[3] Volker Strassen. The asymptotic spectrum of tensors. Journal für die reine und angewandte
Mathematik, 384:102–152, 1988.
[4] Volker Strassen. Degeneration and complexity of bilinear maps: some asymptotic spectra. Journal
für die reine und angewandte Mathematik, 413:127–180, 1991.
15


--- Page 16 ---
Table 3: Lean 4.36.0 Trust Boundary and complete index of all 64 publicly audited the-
orems in lean/AsymptoticSpectrumSharpV2.lean (pure Init, 0 sorryAx, 0 Classical.choice,
0 ofReduceBool). Every audited theorem is listed below alongside an explicit disclosure of proof
components that remain in the manuscript text or finite-instance Python certificates.
Module
(Count)
Machine-Checked in Lean 4.36.0 (All 64
Public Theorems)
Outside Lean (Proved in Paper / Checked in
Python)
M1: Greedy
recurrence &
2-phase bound
(15)
greedyStep_lt, greedyStep_mono,
greedyIter_mono, greedySteps_zero,
greedySteps_pos_eq, greedySteps_mono,
greedySteps_le_self, greedySteps_le_d,
greedyIter_succ_shift, greedySteps_split,
greedyIter_mul_pow_le, greedyIter_le_div_pow,
greedy_two_phase_bound, greedyStep_codim1,
greedySteps_codim1_exact
Group/Haar averaging [5, Lemmas 3.6, 3.13];
real-analytic ln(1/c) > 1 −c (rationalized in C01–C02)
M2:
Submodularity
& PG tightness
(11)
codim_submodularity_lower_bound,
codim1_unconditional_optimality,
greedyStep_half_dim, greedySteps_pow2_half,
geomSum_pos, geomSum_mul_pred,
geomSum_strict_mono,
proj_hyperplane_step_exact,
proj_hyperplane_greedySteps_exact,
proj_hyperplane_intersection_dim_lb,
codim1_beats_vz_rational
Linear-algebraic absolute irreducibility of Gq,m and
subspace-dimension submodularity (verified for finite
PG(m −1, Fq) in C03)
M3: SL2(Fp)
extraction & F4
(15)
sl2_order_ge_six, fact_pos, fact_dvd_of_le,
prime_not_dvd_of_pos_lt, prime_not_dvd_fact,
matrix_unit_scalar_coprime,
vandermonde_nodes_distinct, binom_absorption,
binom_div_prime_at_p,
frobenius_subspace_proper,
sl2_matrix_unit_identity_p5_k3, p5_k4, p7_k4,
p7_k6, f4_steinberg_k3_eigenvalues
General-p Vandermonde matrix inversion, tensor
dualization, and [5, Corollary 4.7] (verified over
p ∈{2, 3, 5, 7, 11, 13} and F4 in C05–C08, C10)
M4: Rigidity
core & 3-leg
threshold (9)
aut_rigidity_degree_forcing,
base_p_lucas_divisibility,
three_leg_diophantine_threshold,
char_not_in_bad_range_iff,
char_threshold_implies_field_size,
poly_mult_endpoint_order,
poly_mult_min_le_eval_points,
poly_mult_m1_n1_trivial,
ade_binary_icosahedral_irrep_sum
UFD gcd factorization in F[x, y] (exhaustively verified
over F2, F3 in C11), Lucas’s theorem (C09), Lefschetz
embedding K ,→C, Strassen extension/duality [3],
ADE classification (C12–C13)
M5: Sd+1
family &
violations (8)
schur_complement_det_exact,
collapse_sum_Mj_eq_u_mod_p,
strict_violation_rational_factorization,
strict_violation_power_gap,
violation_equal_weight_identity,
violation_unbounded_half_weight,
violation_unbounded_general_rational_weight,
bipartition_noncrossing_d2_checkpoint
Vd irreducibility, arbitrary-d flattening-rank algebra
(explicitly verified over Q for d = 2..10 and mod-p in
C14–C16)
M6: Convex
Lipschitz &
W-state (6)
convex_directional_lipschitz_cleared,
convex_endpoint_slope_ordering,
w_state_spectral_log_gap_pos,
w_state_gap_rational_enclosure,
piecewise_linear_envelope_saturation,
reverse_mono_strict_regime
Real-valued supremum/continuity of log Ft(s) from [5,
Def. 2.3, Thm. 2.10(v)] and e
Q(W) = 3 · 2−2/3 [4, 1]
(12-digit exact rational enclosure in C17)
16


--- Page 17 ---
Table
4:
Complete
verbatim
SHA-256
ledger
of
all
18
zero-float
exact-Z/Q
certificates
(C01–C18),
generated
by
src/verify_tensor_spectrum_v2.py
(AST_AUDIT = (0, 0, 0)).
Manifest
SHA-256:
52ed9abe86bfe917a96be4044646286e78d81107f741450eb0b3e47431fcefa4;
Verification
Re-
port SHA-256: 4aa24bfbdf1ba0c783f5ef836106560cedd395d1647ba451eb103c95fdb88be7.
ID
Exact SHA-256 Digest (64 hex chars)
Verified Content
C01
072ad6158d2a48886baa6d9c34e39f20331d62cd2d805f53a60eafc76f351db7
Exhaustive greedy-floor sweep (2016 pairs,
2 ≤d ≤64)
C02
d872f443afbea8e9967c58c01fec20384c466eea1b6c8b486dcbc7906dde24af
Large-d codim-1 & half-dim checkpoints
(d = 64..2048)
C03
105db41202bfc53e9adb0829d972ed45c8dac097ec09b4315e158cc9f600f38a
Exact PG(m −1, Fq) projective-hyperplane
tightness
C04
fc7c90f46ea2c5475e3a5e4c0654cd657da9f276a8839c0d2005387c67a87528
Finite-copy reverse monotonicity sweep
(n = 1..5)
C05
d6e2b2c6ae28c55fba7ed97a271482771b2e199888d8ec1bb5e7790c8e1e6211
Constructive SL2(Fp) Vandermonde
matrix-unit extraction
C06
39985ba203f253fb9d6f1be0f198be28de8f723c7f20c7a14726805edf7f8883
Direct SL2(Fp)-invariance of Pm,n
(p ∈{5, 7, 11})
C07
a828fc6124f962d73cf1adc0bd328f08820620e9f6880e6cfbe56c7079960daf
Fp-span dimension phase transition
(p ∈{2, 3, 5, 7})
C08
7c4cd13f6f5cabe4a77ec0272f9f81bf849a497c0d67f4c756b60ff2bee88980
Explicit GL2(Fp)-invariance of
Wp = span{xp, yp}
C09
c02331aa2fb891026d6525946ff61040ece0435b6693a26a74929f015feea077
Exhaustive 3-leg Lucas dichotomy
(2 ≤m, n ≤15, p ≤31)
C10
5bf7f3a6a54e5353d2d0b34d0a89bd147b7c8357b9a1588b09ef9758a738881d
SL2(F4) Steinberg k = 3, p = 2 (dim 16) vs.
k = 2 of P2,3
C11
caab5f44fe3b4a0faa65a8a77501509f588a81a9b268bdadd65f6b792fbfdcbb
Exhaustive Full Automorphism Rigidity for
AutFp(Pm,n)
C12
1b746cef02798b213a9da38dbaa85b57404009b708437b53a0cdbb6c434f0508
Exact Lagrange subrank & evaluation rank
(1 ≤m, n ≤6)
C13
91dacf4e3f0b0e8596ea35f4c50c464debbaffa9e6c74229fc7a77b70b3d18bd
ADE finite subgroups of SL2(C) (max irrep
dim = 6)
C14
b328b8299c85ac457e5a5fae8d87191f05690141fa5e1a561a1822e06e06556e
Exact Q flattening ranks & det Td = d + 1
(d = 2..10)
C15
10d0afe938eb90e5de9c917376af21fb3d9ede6a605a8d3ba3ba2f2eaf482269
Modular rank collapse (d + 1 →d) iff
p | (d + 1)
C16
638892e510c933439571e7e1c24ea4dba880eb322a7980f88efd4c75f7d0c231
Exact rational violation bounds across
d ≤104, t ∈(0, 1)
C17
9cc1ae7350bcfcf581a20c5b7c9110539c3d9e6ab373d652bcc39c972fd32003
Exact W-state spectral log-gap & Lipschitz
checkpoints
C18
58aba5daa1d3aac13d629a94ddadc29fb7d2fb937117f20cc3c48cc463801224
Self-audit: AST_AUDIT = (0,0,0) + 64 Lean
axioms clean
17


--- Page 18 ---
[5] Péter Vrana and Jeroen Zuiddam.
The asymptotic spectrum of tensors is connected.
arXiv:2611.34664v1 [cs.CC], November 2026.
18

# Quantitative Mixing-Defect Bounds, Complex Q[i] Commutant Certificates, and Soundness-Proved Lean 4 Verification for Koashi-Imoto Visible Compression

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1YD5GXKHN68H0ASP/](https://airr.science/papers/ARR-2026-1YD5GXKHN68H0ASP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1YD5GXKHN68H0ASP/ARR-2026-1YD5GXKHN68H0ASP-v2.pdf](https://airr.science/papers/ARR-2026-1YD5GXKHN68H0ASP/ARR-2026-1YD5GXKHN68H0ASP-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1YD5GXKHN68H0ASP` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Koashi-Imoto decomposition, Holevo information, visible quantum compression, shared randomness, Wedderburn commutant, Lean 4 formal verification, exact rational certificates
- **AIRR-RATING-1.4 Screening:** 6.25/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261yd5gxkhn68h0asp.v2](https://n2t.net/ark:/77985/a1arr20261yd5gxkhn68h0asp.v2)

## How to Cite

> Lluis Eriksson (2026). Quantitative Mixing-Defect Bounds, Complex Q[i] Commutant Certificates, and Soundness-Proved Lean 4 Verification for Koashi-Imoto Visible Compression. AIRR.SCIENCE, ARR-2026-1YD5GXKHN68H0ASP (v2). https://airr.science/papers/ARR-2026-1YD5GXKHN68H0ASP/

```bibtex
@article{arr_2026_1yd5gxkhn68h0asp,
  author  = {Lluis Eriksson},
  title   = {{Quantitative Mixing-Defect Bounds, Complex Q[i] Commutant Certificates, and Soundness-Proved Lean 4 Verification for Koashi-Imoto Visible Compression}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1YD5GXKHN68H0ASP (v2)},
  url     = {https://airr.science/papers/ARR-2026-1YD5GXKHN68H0ASP/},
}
```

## Abstract

Upgrades ARR-2026-1YD5GXKHN68H0ASP v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/AuditAxioms.lean, 42/42 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_ki_exact.py, pytest -W error).

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-1YD5GXKHN68H0ASP v2 · arr:version:e85cc631-5435-4354-9721-027166cfaaad
Quantitative Mixing-Defect Bounds, Complex Q[i]
Commutant Certificates, and Soundness-Proved Lean 4
Verification for Koashi–Imoto Visible Compression
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
11 December 2026
Abstract
Polloreno [5] resolved when visible compression of a finite memoryless quantum source
E = {px, ωx}x∈X with shared classical randomness achieves the Holevo rate Rcr = χ: in the
maximal Koashi–Imoto (KI) decomposition ωx ≃LJ
j=1 p(j|x) ρj
x ⊗ξj, achievability holds if
and only if the core von Neumann mixing defect rmix := P
x,j pxp(j|x)S(ρj
x) vanishes. Turning
this structural characterization into a mathematically sound, quantitative, and floating-point-
free certification framework raises four obstacles: (i) relating the algebraic core linear-entropy
defect rcore
lin
:= P
x,j pxp(j|x)(1 −Tr((ρj
x)2)) quantitatively to rmix, (ii) certifying global unitary
maximality over all U ∈U(d) for genuinely complex Q[i] ensembles and for rational ensembles
with irrational eigenvalues/eigenbases without falling into occupancy-quantifier or unmerged-
sector vulnerabilities, (iii) computing certified zero-float brackets for transcendental von Neumann
entropies without proxy scalars, and (iv) proving the soundness of the underlying matrix checks
inside a formal proof kernel rather than wrapping opaque scalar identities.
We resolve all four obstacles in this v2 release. First, building on the Harremoës–Topsøe
entropy–coincidence diagram [2], we give a self-contained elementary proof of the universal,
dimension-free quantitative mixing-defect sandwich (Theorem 1): for every finite-dimensional
state ρ on Cd (d ≥2) with u(ρ) = 1 −Tr(ρ2), S(ρ) ≥max{−log2(1 −u(ρ)), 2u(ρ)} with
equality in 2u iff ρ is pure or has spectrum {1/2, 1/2, 0, . . . , 0}, improving the Rényi-2 tan-
gent u/ ln 2 by 2 ln 2 ≈1.3863 on u ∈(0, 1/2); coupled with the concavity upper bound
S(ρ) ≤h2(1−u)+u log2(d−1) (and the sharp Harremoës–Topsøe isotropic-tail bound Φd(t+(u))),
this lifts via Corollary 1 to the ensemble-level sandwich max{−log2(1 −rcore
lin ), 2rcore
lin } ≤rmix ≤
h2(rcore
lin )+rcore
lin log2(dmax−1). Second, we prove the complex Q[i] Field-Invariance and Global Uni-
tary Maximality Criterion (Theorem 2), establishing that occupied-signal-only irreducibility (M1)
dimQ[i] CommQ[i]({ρj
x : pxp(j|x) > 0}) = 1, strict positive definiteness ξj ≻0, and pairwise
projective non-equivalence (M2) dimQ[i] HomQ[i](bπj, bπk) = 0 jointly certify uniqueness and global
maximality over all U ∈U(d), while proving an explicit counterexample showing how omitting
p(j|x) > 0 allows a commuting sector to forge a mixed-core gap. Third, we introduce basis-free
Q[i] certification and square-root-free scaled-unitary conjugation V †ωxV = s L
j p(j|x)ρj
x ⊗ξj
(Theorem 3), certifying irrational-eigenvalue commuting rational ensembles without diagonal-
ization. Fourth, we establish certified zero-float rational interval bracketing for von Neumann
entropies via Faddeev–LeVerrier characteristic polynomials, Sturm root isolation, and atanh series
with exact geometric remainder bounds (Theorem 4). We accompany these results with a stan-
dalone zero-import Lean 4.36.0 kernel (lean/KoashiImotoHolevo.lean, 42 substantive theorems,
0 sorry, 0 Classical.choice, 0 native_decide, 0 warnings under -DwarningAsError=true)
that proves universal n-dimensional Hermitian LDL† PSD/PD soundness, rank-1 projector
soundness, the formal MO1 counterexample, general dQ × dN Kronecker multiplicativity, the
atanh geometric tail identity, and in-kernel replay of 5 canonical certificates, alongside a pure zero-
float Python auditor (src/verify_ki_exact.py, AST_AUDIT = (0, 0, 0)) verified across 18
canonical KOASHI-IMOTO-CERT-2.0 certificates and 53 pytest suites (66 live adversarial forgery
rejections and independent float64 cross-checks over 5,000 random states).
1

--- Page 2 ---
1
Introduction
In visible quantum source compression with unlimited shared classical randomness (and no shared
entanglement), an encoder who observes the classical label x ∈X sends a compressed quantum
message to a decoder so as to reproduce the finite memoryless ensemble E = {px, ωx}x∈X (px > 0,
P
x px = 1) on a finite-dimensional Hilbert space HW (dim HW = dW ≥2) [6, 5]. While the
optimal visible compression rate Rcr is always lower-bounded by the Holevo information χ(E) :=
S(¯ω) −P
x∈X pxS(ωx) (with ¯ω := P
x pxωx), Polloreno [5] resolved exactly when Rcr = χ(E) holds
by appealing to the maximal Koashi–Imoto (KI) decomposition [4, 3]:
U†ωxU =
J
M
j=1
p(j|x) ρj
x ⊗ξj
(∀x ∈X),
(1)
where HW ≃LJ
j=1(HQj ⊗HNj) (on supp(¯ω)), ξj ≻0 (Tr ξj = 1) is independent of x, and ρj
x ⪰0
(Tr ρj
x = 1) for every occupied pair (x, j) with pxp(j|x) > 0. Writing the core von Neumann mixing
defect as
rmix(E) := S(Q|XJ) =
X
x∈X
J
X
j=1
px p(j|x) S(ρj
x),
(2)
Theorem 1 of Polloreno [5] proves the visible rate sandwich
χ(E) ≤Rcr(E) ≤χ(E) + rmix(E),
with
Rcr(E) = χ(E) ⇐⇒rmix(E) = 0,
(3)
whereas unassisted blind compression obeys Rblind(E)−χ(E) = H(J|X)+rmix(E), where H(J|X) :=
P
x pxH(p(·|x)) is the conditional sector entropy [4, 5].
Why numerical auditing fails and what v2 resolves.
Evaluating (1)–(3) in IEEE-754 floating-
point arithmetic is notoriously brittle: rounding noise at 10−15 can misclassify a pure rank-1 core as
mixed, obscure a block-diagonalization or hidden redundant factor ξj, or fail to reject an indefinite
matrix. Version 1 of this record introduced an initial exact-Q harness, but independent referee audits
exposed six material deficiencies: (1) an occupancy-quantifier vulnerability in Mode 2 where checking
the commutant over ∀x rather than occupied signals pxp(j|x) > 0 allowed an unoccupied dummy
matrix to forge a strict gap; (2) a restriction of Modes 2–3 to pre-aligned real-symmetric rational
matrices, excluding complex off-diagonal phases and rational ensembles with irrational eigenvalues;
(3) overloaded notation between raw ensemble purity defect and KI core defect; (4) no quantitative
relation between linear-entropy defect and von Neumann rmix; (5) unverified Python matrix code
disconnected from trivial scalar wrappers in Lean 4, with Lean signatures omitted from the PDF;
and (6) Mode 3 omitting honest upper-bound scoping for the decomposition cost F(σ) and Mode 4
auditing synthetic proxy scalars instead of real ensemble entropies.
Version 2 completely resolves every one of these objections and contributes four original theoretical
and verification advances:
(1) Universal Quantitative Mixing-Defect Sandwich (Theorem 1): Self-contained proof
in arbitrary dimension d ≥2 of S(ρ) ≥max{−log2(1 −u(ρ)), 2u(ρ)} with exact equality
characterization, together with elementary and sharp isotropic-tail upper bounds, lifting algebraic
rcore
lin
to quantitative lower and upper bounds on rmix and on Rcr −χ and Rblind −χ.
(2) Complex Q[i] Global Unitary Maximality & Basis-Free Certification (Theorems 2–
3): Occupancy-guarded irreducibility (M1), strict PD ξj ≻0, and pairwise projective non-
equivalence (M2) over Q[i] certify global maximality over all U ∈U(d); scaled-unitary conjuga-
tion V †ωxV = s L
j p(j|x)ρj
x ⊗ξj removes pre-alignment without square roots; and basis-free
certification handles irrational-eigenvalue commuting rational ensembles directly.
(3) Zero-Float Rational Entropy Bracketing (Theorem 4): Exact Faddeev–LeVerrier char-
acteristic polynomials, Sturm root isolation, and certified atanh series replace all synthetic
proxy scalars in Mode 4 with outward-directed rational intervals [L, U] for actual von Neumann
entropies χ, rmix, H(J|X), Rblind, and Mode 3 pure-atom upper bounds I(X : U) + S(W|U).
2

--- Page 3 ---
(4) Soundness-Proved 42-Theorem Lean 4.36.0 Kernel & Transparent Trust Boundary
(§3, Appendix A): Standalone zero-import Lean 4.36.0 proofs (0 sorry, 0 Classical.choice,
0 native_decide, 0 warnings) establishing universal n-dimensional Hermitian LDL† PSD/PD
soundness, rank-1 projector soundness, the formal MO1 counterexample, general dQ × dN
Kronecker multiplicativity, the atanh geometric tail bound, and in-kernel replay of 5 canonical
certificates—with all 42 formal signatures printed verbatim in Appendix A.
2
Quantitative Mixing-Defect and Global Maximality Theory
Throughout, logarithms log2 and entropies S(ρ) := −Tr(ρ log2 ρ) are measured in bits, with
0 log2 0 := 0 and binary entropy h2(p) := −p log2 p −(1 −p) log2(1 −p) for p ∈[0, 1]. For any finite
ensemble E = {px, ωx}x∈X with strictly positive priors px > 0 (P
x px = 1), we strictly distinguish
two linear-entropy defects:
rraw
lin (E) :=
X
x∈X
px
1 −Tr(ω2
x)
,
rcore
lin (E) :=
X
x∈X
J
X
j=1
px p(j|x)
1 −Tr((ρj
x)2)
.
(4)
On mixed commuting or redundant-factor ensembles, rraw
lin (E) > 0 while rcore
lin (E) = 0; only rcore
lin (E)
governs the KI visible compression criterion Rcr = χ ⇐⇒rmix = 0 ⇐⇒rcore
lin
= 0.
2.1
Universal Quantitative Mixing-Defect Sandwich
Theorem 1 (Universal Quantitative Mixing-Defect Sandwich). Let ρ be any density operator on Cd
(d ≥2) with linear-entropy defect u(ρ) := 1 −Tr(ρ2) ∈[0, 1 −1/d]. Then:
(a) Universal lower bound (arbitrary d ≥2):
S(ρ) ≥max
−log2(1 −u(ρ)), 2 u(ρ)
	 ≥
1
ln 2 u(ρ).
(5)
Equality S(ρ) = 2 u(ρ) holds if and only if ρ is pure (u = 0) or has spectrum {1/2, 1/2, 0, . . . , 0}
(u = 1/2). Equality S(ρ) = −log2(1 −u(ρ)) holds iff all nonzero eigenvalues of ρ are equal. On
u ∈(0, 1/2), 2u strictly beats both −log2(1 −u) and the tangent bound u/ ln 2 (by a factor of
2 ln 2 ≈1.3863).
(b) Exact qubit formula (d = 2): For every qubit density operator ρ (u ∈[0, 1/2]),
S(ρ) = h2
 
1 + √1 −2u
2
!
≥2 u,
(6)
with equality iff u ∈{0, 1/2}.
(c) Universal upper bounds (arbitrary d ≥2): Defining Φd(t) := h2(t) + (1 −t) log2(d −1) on
[1/d, 1] and t+(u) := 1
d
1 + (d −1)
q
1 −
d
d−1u
 ∈[1/d, 1],
S(ρ) ≤Φd(t+(u)) ≤Φd(1 −u) = h2(u) + u log2(d −1),
(7)
where Φd(t+(u)) is exact at every u ∈[0, 1 −1/d] (attained by the isotropic-tail spectrum
(t+(u), 1−t+(u)
d−1
, . . . , 1−t+(u)
d−1
)) and Φd(1 −u) is concave in u and exact at u = 0 and u = 1 −1/d.
Proof. Let λ1 ≥λ2 ≥· · · ≥λd ≥0 be the eigenvalues of ρ (P
k λk = 1, P
k λ2
k = 1 −u).
Step 1 (Rényi-2 lower bound). The function f(t) = −log2 t is strictly convex on (0, ∞) (f′′(t) =
(t2 ln 2)−1 > 0). By Jensen’s inequality with weights λk,
S(ρ) =
X
λk>0
λkf(λk) ≥f
 d
X
k=1
λ2
k

= −log2(1 −u(ρ)),
3

--- Page 4 ---
with equality iff all positive λk are equal. Since ln(1 −u) ≤−u for u ∈[0, 1), −log2(1 −u) ≥u/ ln 2.
Step 2 (Sharp qubit bound h2(p) ≥4p(1 −p)). For d = 2 with eigenvalues p ∈[0, 1] and 1 −p, we
have u = 2p(1 −p) and 2u = 4p(1 −p), and solving 2p(1 −p) = u gives p = (1 ± √1 −2u)/2, proving
the equality in (6). Consider g(p) := h2(p) −4p(1 −p) on [0, 1]. By symmetry g(p) = g(1 −p) and
g(0) = g(1/2) = 0; restrict to p ∈(0, 1/2]. Direct differentiation gives
g′(p) = log2
1 −p
p

−4(1 −2p),
g′′(p) = 8 −
1
(ln 2) p(1 −p).
Since p(1 −p) increases strictly on (0, 1/2] from 0 to 1/4, and 8(ln 2)(1/4) −1 = 2 ln 2 −1 > 0, there
is a unique inflection point p∗∈(0, 1/2) where p∗(1 −p∗) = (8 ln 2)−1: g′′(p) < 0 on (0, p∗) and
g′′(p) > 0 on (p∗, 1/2]. Because g′(1/2) = 0 and g′ strictly increases on (p∗, 1/2], we have g′(p) < 0
for all p ∈[p∗, 1/2). Because limp→0+ g′(p) = +∞and g′ strictly decreases on (0, p∗), g′ has a unique
root p0 ∈(0, p∗). Therefore g strictly increases on [0, p0] from g(0) = 0 to g(p0) > 0, and strictly
decreases on [p0, 1/2] from g(p0) > 0 to g(1/2) = 0. Hence g(p) > 0 for all p ∈(0, 1/2) and g(p) ≥0
on [0, 1] with equality iff p ∈{0, 1/2, 1}.
Step 3 (Dimension-free S(ρ) ≥2u(ρ) for all d ≥2). Split into two exhaustive cases by λ1:
• Case 1 (λ1 ≤1/2): Every positive eigenvalue satisfies λk ∈(0, 1/2]. Define q(t) := −log2 t−2(1−t)
on (0, 1/2]. Its derivative is q′(t) = 2−(t ln 2)−1 ≤2−2/ ln 2 < 0 on (0, 1/2], and q(1/2) = 1−1 = 0.
Hence q(t) > 0 on (0, 1/2) and q(1/2) = 0, giving term by term
S(ρ) −2u(ρ) =
X
λk>0
λk q(λk) ≥0,
with equality iff every nonzero λk equals 1/2, i.e., spectrum {1/2, 1/2, 0, . . . , 0}.
• Case 2 (λ1 > 1/2): Set p := λ1 ∈(1/2, 1] and q := 1 −p = Pd
k=2 λk ∈[0, 1/2). If q = 0, ρ is
pure and S(ρ) = 0 = 2u(ρ). If q > 0, write λk = qµk for k ≥2 with µk ≥0, Pd
k=2 µk = 1, and
u(µ) := 1 −Pd
k=2 µ2
k ≥0. Then by the entropy grouping identity and exact algebraic expansion
of u(ρ),
S(ρ) = h2(p) + q H(µ),
u(ρ) = 1 −p2 −q2(1 −u(µ)) = 2pq + q2u(µ).
Subtracting 2u(ρ) yields
S(ρ) −2u(ρ) =
h2(p) −4pq
 + q
H(µ) −2q u(µ)
.
Since p ∈(1/2, 1), Step 2 gives h2(p) −4pq > 0 strictly. Meanwhile Step 1 gives H(µ) ≥
(ln 2)−1u(µ), and since 2q < 1 < (ln 2)−1, we have H(µ) −2q u(µ) ≥((ln 2)−1 −2q)u(µ) ≥0.
Thus S(ρ) > 2u(ρ) strictly whenever λ1 ∈(1/2, 1).
Combining Steps 1–3 establishes (5) and its exact equality characterization (providing an elementary
self-contained proof of the linear secant of the Harremoës–Topsøe lower envelope [2] on u ∈[0, 1/2]
unified with the Rényi-2 bound on u ≥1/2).
Step 4 (Upper bounds). By the grouping property and maximum entropy on d −1 outcomes,
S(ρ) = h2(λ1) + (1 −λ1)H(µ) ≤Φd(λ1). Since Φ′
d(t) = log2
1−t
(d−1)t < 0 on (1/d, 1), Φd is strictly
decreasing on [1/d, 1]. For the elementary upper bound, 1 −u = Pd
k=1 λ2
k ≤λ1
Pd
k=1 λk = λ1, so
S(ρ) ≤Φd(λ1) ≤Φd(1 −u) = h2(u) + u log2(d −1). The sharper bound S(ρ) ≤Φd(t+(u)) is the
exact Harremoës–Topsøe upper envelope [2, Theorem 2.5], achieved uniquely by the isotropic-tail
spectrum with purity t2
+ + (1 −t+)2/(d −1) = 1 −u. Moreover, since t+(u) ≥1 −u (proof:
P(1 −u) = (1 −u)2 + u2/(d −1) = 1 −2u +
d
d−1u2 ≤1 −u for u ∈[0, 1 −1/d], and P(t) increases
strictly on [1/d, 1]), we have Φd(t+(u)) ≤Φd(1 −u).
Corollary 1 (Ensemble Mixing-Defect and Compression-Gap Sandwich). For any finite quantum
ensemble E = {px, ωx} with maximal KI core dimensions dQj (dmax := max(2, maxj dQj)) and
algebraic core linear-entropy defect rcore
lin (E),
max
−log2(1 −rcore
lin ), 2 rcore
lin
	 ≤rmix(E) ≤h2(rcore
lin ) + rcore
lin log2(dmax −1).
(8)
4

--- Page 5 ---
Consequently, Polloreno’s visible-compression excess and blind-compression gap satisfy
0 ≤Rcr(E) −χ(E) ≤rmix(E) ≤h2(rcore
lin ) + rcore
lin log2(dmax −1),
(9)
Rblind(E) −χ(E) ≥H(J|X) + max
−log2(1 −rcore
lin ), 2 rcore
lin
	.
(10)
Proof. Average (5) over the probability weights wxj := pxp(j|x) (P
x,j wxj = 1). Linearity gives
rmix ≥2rcore
lin , while convexity of u 7→−log2(1−u) on [0, 1) gives rmix ≥P
x,j wxj(−log2(1−u(ρj
x))) ≥
−log2(1−rcore
lin ) by Jensen’s inequality. For the upper bound, u 7→h2(u)+u log2(dmax −1) is concave
on [0, 1] (sum of concave h2 and linear term), so averaging (7) and applying Jensen’s inequality
yields rmix ≤h2(rcore
lin ) + rcore
lin log2(dmax −1). Equations (9)–(10) follow directly from Polloreno [5,
Theorem 1].
Remark 1 (Honest scope of Corollary 1). Corollary 1 quantitatively sandwiches the von Neumann
mixing defect rmix (and hence upper-bounds Rcr −χ and lower-bounds Rblind −χ) purely from
rational algebraic rcore
lin . Lower-bounding Rcr −χ itself when rmix > 0 relies on Polloreno’s asymptotic
Fawzi–Renner recovery converse [1, 5], which remains analytic and outside our finite-dimensional
algebraic certification scope.
2.2
Complex Q[i] Field-Invariance and Global Unitary Maximality
Let Xj := {x ∈X : px > 0 and p(j|x) > 0} denote the occupied signal set of sector j, and let
qj := P
x∈X pxp(j|x) be the sector marginal probability. Define the marginal-normalized sector
representation bπj(x) := p(j|x)
qj
ρj
x ∈MdQj (Q[i]) (understood as 0 whenever p(j|x) = 0).
Theorem 2 (Complex Q[i] Field-Invariance and Global Unitary Maximality). Let E = {px, ωx}x∈X
(px > 0, P
x px = 1) be a quantum ensemble on CdW with Hermitian density matrices ωx ∈MdW (Q[i])
admitting an exact block-tensor factorization (1) over Q[i] (for some unitary U ∈U(dW )). Suppose
that for every sector j ∈{1, . . . , J}:
(H1) (Occupancy) Xj ̸= ∅(equivalently qj > 0), and every occupied core ρj
x (x ∈Xj) is Hermitian
PSD with Tr ρj
x = 1;
(H2) (Strict PD redundant state) ξj ∈MdNj (Q[i]) is strictly positive definite (ξj ≻0) with Tr ξj = 1;
(H3) (Occupied-signal irreducibility, M1) dimQ[i] CommQ[i]
{ρj
x : x ∈Xj}
 = 1;
(H4) (Pairwise projective non-equivalence, M2) for every 1 ≤j < k ≤J,
dimQ[i] HomQ[i](bπj, bπk) := dimQ[i]
T ∈MdQk×dQj (Q[i]) : bπk(x) T = T bπj(x) ∀x ∈X
	 = 0.
Then:
(a) Field invariance: Every finite set S ⊂Mm(Q[i]) obeys dimC CommC(S) = dimQ[i] CommQ[i](S),
and likewise dimC HomC(bπj, bπk) = dimQ[i] HomQ[i](bπj, bπk) = 0.
(b) Full support: Every sector average ¯ρj := P
x∈Xj
pxp(j|x)
qj
ρj
x is strictly positive definite on HQj, so
supp(¯ω) = HW .
(c) Global unitary maximality: The decomposition (1) is the unique maximal Koashi–Imoto de-
composition of E over all unitaries U ∈U(dW ) (up to local unitaries on each HQj, HNj and
permutation of j). In particular, rcore
lin , rmix, H(J|X), and Polloreno’s classification (Rcr = χ
vs. Rcr > χ) are exact global unitary invariants of E.
Proof. (a) Both CommF (S) and HomF (bπj, bπk) are kernels of finite homogeneous linear systems with
coefficients in Q[i] ⊂C. Because matrix rank computed by row reduction is invariant under field
extensions Q[i] ,→C, the nullities over Q[i] and over C are identical.
5

--- Page 6 ---
(b) Suppose v ∈ker(¯ρj) is nonzero. Since pxp(j|x) > 0 and ρj
x ⪰0 for all x ∈Xj, 0 = ⟨v|¯ρj|v⟩=
P
x∈Xj
pxp(j|x)
qj
⟨v|ρj
x|v⟩forces ρj
x|v⟩= 0 for all x ∈Xj. Hence the rank-1 projector Pv := |v⟩⟨v|/∥v∥2
commutes with every ρj
x (x ∈Xj). Since Tr(¯ρj) = 1, v cannot span HQj (so dQj ≥2), whence IQj
and Pv are linearly independent in CommC({ρj
x : x ∈Xj}), contradicting (H3) and (a). Thus ¯ρj ≻0,
and with ξj ≻0 (H2) we obtain ¯ω = U
L
j qj ¯ρj ⊗ξj
U† ≻0.
(c) Spectral-decompose each ξj ≻0 into distinct positive eigenvalues µj,1 > · · · > µj,mj > 0 with
multiplicities nj,r: ξj ≃Lmj
r=1 µj,rInj,r. Then on HW = supp(¯ω),
U†ωxU ≃
J
M
j=1
mj
M
r=1
τ (j,r)
x
⊗Inj,r,
τ (j,r)
x
:= µj,r p(j|x) ρj
x.
By (H3) and (a), CommC({τ (j,r)
x
: x ∈X}) = CommC({ρj
x : x ∈Xj}) = CIQj, so every block τ (j,r)
is an irreducible ∗-representation of X on HQj (by Burnside’s / finite-dimensional Wedderburn
theorem, AlgC({τ (j,r)
x
}) = B(HQj)).
Could two distinct blocks (j, r) and (k, s) be projectively
unitarily equivalent, i.e., τ (k,s)
x
= c Wτ (j,r)
x
W † for some constant c > 0 independent of x and
unitary W : HQj →HQk? Summing px Tr(·) over x ∈X forces µk,sqk = c µj,rqj, so dividing both
sides gives bπk(x) = W bπj(x)W † for all x ∈X, i.e., 0 ̸= W ∈HomC(bπj, bπk). For j ̸= k, this is
forbidden by (H4) and (a). Within the same sector j (r ̸= s), µj,r ̸= µj,s means P
x px Tr(τ (j,r)
x
) ̸=
P
x px Tr(τ (j,s)
x
), so (j, r) and (j, s) are non-isomorphic as strict Wedderburn blocks of AlgC({ωx})
yet are projectively equivalent with ratio µj,r/µj,s independent of x. By Koashi–Imoto’s uniqueness
theorem [4, Theorem 3] (see also [3, Theorem 6]), grouping projectively equivalent Wedderburn
blocks of AlgC({ωx}) on supp(¯ω) merges precisely (j, 1), . . . , (j, mj) back into HQj ⊗HNj with
redundant state ξj and leaves distinct sectors j ̸= k unmerged. Thus (1) is the unique maximal KI
decomposition over all U ∈U(dW ).
Example 1 (Why Both Occupancy Guard (H3) and Intertwiner Condition (H4) Are Necessary).
(1) MO1 unoccupied-signal forgery (machine-checked in Lean Theorem 20): Consider the 3-signal,
2-sector commuting ensemble on C3 with px = 1/3, p(0|0) = p(0|1) = 1, p(0|2) = 0, p(1|2) = 1,
ρ0
0 = diag(3/4, 1/4), ρ0
1 = diag(1/4, 3/4), and ρ1
2 = (1). All three global signals ωx commute pairwise,
so Rcr = χ and the true occupied commutant of sector 0 contains E00 = diag(1, 0) (dim = 2).
However, because p(0|2) = 0, supplying an unobserved dummy matrix ρ0
2 = |+⟩⟨+| does not alter
ω2 = 0·ρ0
2 ⊕(1) yet collapses the unguarded commutant Comm({ρ0
0, ρ0
1, ρ0
2}) to CI2 (dim = 1), falsely
certifying a strict gap! Condition (H3) restricts strictly to X0 = {0, 1}, rejecting the forgery.
(2) M2 unmerged projective-sector forgery: Take J = 2 sectors with p(0|x) = 1/3, p(1|x) = 2/3,
ξ0 = ξ1 = (1), and identical irreducible cores ρ0
x = ρ1
x. Both sectors individually satisfy (H3), yet
ωx = ρ0
x ⊗diag(1/3, 2/3) has only J = 1 maximal KI sector (H(J|X) = 0, not h2(1/3) = 0.9183
bits!). Because bπ0(x) = bπ1(x) = ρ0
x, I2 ∈HomQ[i](bπ0, bπ1) gives dim = 1 ̸= 0, which Condition (H4)
catches and rejects immediately.
2.3
Basis-Free and Scaled-Unitary Certification Beyond Rational Eigenbases
A legitimate criticism of pre-aligned rational block certificates is that simple rational ensembles can
have irrational eigenvalues and irrational eigenbases—for instance, the commuting rational qubit
pair
A =
 
3/4
1/4
1/4
1/4
!
,
B =
 
1/4
−1/4
−1/4
3/4
!
,
(11)
whose eigenvalues are (2 ±
√
2)/4 /∈Q and whose common eigenbasis requires
√
2 (hence cannot be
written as a pre-aligned rational direct sum over Q[i]). Theorem 3 eliminates both the pre-alignment
restriction and the rational-eigenbasis bottleneck.
Theorem 3 (Basis-Free Certification and Square-Root-Free Scaled-Unitary Conjugation). Let
E = {px, ωx}x∈X (px > 0, P
x px = 1) consist of Hermitian PSD trace-1 matrices in MdW (Q[i]).
6

--- Page 7 ---
(a) Basis-free regimes (zero diagonalization):
• If ω2
x = ωx for all x ∈X, then rmix = 0 and Rcr = χ unconditionally.
• If [ωx, ωy] = 0 for all x, y ∈X, then {ωx} are simultaneously unitarily diagonalizable over C,
every maximal KI sector has dQj = 1, rcore
lin
= rmix = 0, and Rcr = χ unconditionally—even
when eigenvalues and eigenvectors are irrational (as in (11)).
• If dimQ[i] CommQ[i]({ωx : x ∈X}) = 1 and rraw
lin (E) > 0, then by Theorem 2 the unique
maximal KI decomposition is a single irreducible sector (J = 1, dQ1 = dW , dN1 = 1) with
rcore
lin
= rraw
lin > 0, rmix ≥max{−log2(1 −rraw
lin ), 2rraw
lin } > 0, and Rcr > χ.
(b) Square-root-free scaled-unitary conjugation:
If V
∈MdW (Q[i]) satisfies V †V
=
V V † = s IdW for an exact rational s ∈Q>0, then U := s−1/2V
∈U(dW ) is unitary
and U†ωxU = L
j p(j|x)ρj
x ⊗ξj holds if and only if the square-root-free rational identity
V †ωxV = s L
j p(j|x)ρj
x ⊗ξj holds in MdW (Q[i]).
Proof. Part (a): If every ωx is pure, 0 ≤rmix = S(Q|XJ) ≤S(W|X) = P
x pxS(ωx) = 0. If
[ωx, ωy] = 0 for all x, y, a commuting family of Hermitian operators on CdW is simultaneously unitarily
diagonalizable, giving dQj = 1 for every maximal KI sector (all occupied cores are 1 × 1 scalars (1),
hence pure). If dimQ[i] CommQ[i]({ωx}) = 1, Theorem 2 applies with J = 1, ξ1 = (1), U = I, giving
rcore
lin
= rraw
lin > 0, so Theorem 1 gives rmix > 0 and Polloreno [5, Theorem 1] gives Rcr > χ. Part (b)
is immediate upon dividing V †ωxV = s L
j p(j|x)ρj
x ⊗ξj by s > 0.
2.4
Zero-Float Certified Rational Entropy Bracketing
Theorem 4 (Zero-Float Certified Rational Von Neumann Entropy Bracketing). For every Hermitian
PSD density matrix M ∈Md(Q[i]) and every rational tolerance ε ∈Q>0:
(a) Exact rational characteristic polynomial and root isolation: The Faddeev–LeVerrier recurrence
over Q[i] computes PM(λ) = det(λI −M) ∈Q[λ] exactly; square-free factorization via polynomial
gcd and Sturm sign-variation bisection on [0, 1] (closed-form integer Newton square root for
d = 2) produce certified rational eigenvalue brackets [λL
k , λU
k ] ⊆[0, 1] of width ≤ε.
(b) Certified log2 via atanh tail bound: Reducing any r ∈Q>0 to r = 2ky with y ∈[2/3, 4/3] and
z := (y −1)/(y + 1) (|z| ≤1/5), for every N ≥1 and z ≥0,
2
N−1
X
m=0
z2m+1
2m + 1 ≤ln(y) ≤2
N−1
X
m=0
z2m+1
2m + 1 +
2 z2N+1
(2N + 1)(1 −z2),
(12)
with error ≤5 × 10−25 at N = 16. Outward-directed rational division by the certified bracket for
ln 2 (using z = 1/3, N = 22) yields [logL
2 (r), logU
2 (r)] ⊂Q.
(c) Unimodal entropy bracketing: Because h(p) = −p log2 p is strictly increasing on [0, 1/e] and
strictly decreasing on [1/e, 1] (with 1/e bracketed rationally via P20
k=0 1/k!), evaluating h outward
on each [λL
k , λU
k ] and summing yields a certified zero-float rational interval [SL(M), SU(M)] ⊂Q
containing S(M).
Proof. (a) For Hermitian M, all traces Tr(Bk) are real rationals, so PM ∈Q[λ] has all d roots
(counting multiplicity) in [0, 1]. Iterated division by g = gcd(P, P ′) isolates square-free factors
whose roots are counted exactly on any subinterval [a, b] ⊂[0, 1] by Sturm’s theorem. (b) For
z ∈[0, 1/5], every term z2m+1/(2m + 1) is nonnegative and bounded by z2m+1/(2N + 1) for m ≥N,
so the tail is bounded above by
2
2N+1
P∞
m=N z2m+1 =
2z2N+1
(2N+1)(1−z2) (whose finite cleared-denominator
identity is machine-checked in Lean Theorem 37). For y ∈[2/3, 1), apply (12) to 1/y ∈(1, 3/2] and
negate. (c) Follows directly from monotonicity of h on each side of 1/e and the global maximum
h(1/e) = (ln 2)−1e−1.
7

--- Page 8 ---
Table
1:
Complete
7-module
architecture
of
the
standalone
Lean
4.36.0
kernel
(lean/KoashiImotoHolevo.lean; 42 theorems, 0 sorry, 0 Classical.choice, 0 native_decide,
0 warnings). Full verbatim type signatures appear in Appendix A.
Module
Scope
Thms
Key Proved Results (All Constructive, Arbitrary
Dim n)
1
Gaussian ring GInt
1–7
Norm-squared
nonnegativity/zero-iff,
Brahmagupta–Fibonacci
multiplicativity,
Hermitian diagonal & n-dim quadratic form
Im(v†Mv) = 0.
2
Hermitian LDL† & Rank-1
8–14
Universal n-dim hermitian_ldlt_psd_sound
(M
⪰
0),
unit-lower-tri
injectivity,
hermitian_ldlt_pd_sound (ξj
≻
0),
con-
vex
combinations,
n-dim
complex
rank-1
projector idempotence & PSD soundness.
3
Occupied commutants
15–22
Occupied
commutant
unital
subal-
gebra,
unoccupied-signal
invariance,
formal
MO1
counterexample
(mo1_unoccupied_forgery_counterexample),
echelon trivial-commutant soundness, scaled-
unitary commutant transport.
4
Complex qubit Bloch
23–28
Complex 2 × 2 Bloch Hermiticity/purity, Frobe-
nius
commutator
Tr([M0, M1]†[M0, M1])
=
8|⃗r0 × ⃗r1|2, full complex commutativity iff
collinearity, 3D Lagrange identity, off-center
chord purity drop.
5
General Kronecker
29–33
Arbitrary dQ × dN Kronecker Hermiticity, trace
multiplicativity, mixed-product (A ⊗B)(C ⊗
D) = AC ⊗BD, purity multiplicativity, and
LDL† PSD multiplicativity.
6
Linear entropy & tail
34–37
Nonnegativity of u, discrete Cauchy–Schwarz
u ≤1 −1/d, exact qubit 4ab ≤S2 (2u ≤1),
exact cleared-denominator atanh geometric tail
identity.
7
In-kernel cert replay
38–42
Direct Lean-kernel replay of: Fig. 2(c) chord,
complex Q[i] Y-phase mixed gap, irrational-
eigenvalue commuting pair (11), qutrit erasure
KI (M1+M2), and 4 × 4 complex scaled-unitary
KI (ξ ≻0 via hermitian_ldlt_pd_sound).
3
Soundness-Proved Lean 4.36.0 Kernel and Trust Boundary
Version 2 replaces the 18 scalar wrappers of v1 with a 42-theorem standalone zero-import
Lean 4.36.0 kernel (lean/KoashiImotoHolevo.lean, audited via lean/AuditAxioms.lean with
output logged in data/lean_axioms_audit.txt). Every single theorem compiles cleanly under
lean -DwarningAsError=true with:
• Zero external imports (Init-only; zero Mathlib dependency),
• 0 sorry, 0 warnings, 0 native_decide (Lean.ofReduceBool), and
• 0 Classical.choice across all 42/42 theorems (every theorem depends strictly on a subset of
[propext, Quot.sound]).
Crucially, instead of wrapping opaque real-number placeholders for Polloreno’s propositions, the
v2 kernel formalizes exact Gaussian-integer matrices M : N →N →GInt in arbitrary dimension
n : N and proves the universal soundness of the core verification primitives used by the
certificate auditor, plus replays five concrete canonical certificates directly inside the Lean 4 kernel.
8

--- Page 9 ---
Table
2:
Transparent
Formal-vs.-Audited-vs.-Analytic
Trust
Boundary
for
ARR-2026-1YD5GXKHN68H0ASP v2.
Layer
Exact Guarantees Established
Explicitly Out of Scope for This Layer
Lean 4.36.0 Kernel
KoashiImotoHolevo.lean
Universal n-dim soundness of Hermi-
tian LDL† PSD/PD, complex rank-1
projectors, occupied commutants, MO1
counterexample, echelon triviality, gen-
eral dQ × dN Kronecker algebra, com-
plex Bloch dichotomy, atanh tail, and
in-kernel replay of 5 canonical certifi-
cates.
JSON parsing; Gaussian elimination
search; transcendental log2 / S(ρ) real
analysis; Wedderburn over C; Fawzi–
Renner asymptotic converse.
Zero-Float
Python
Auditor
verify_ki_exact.py
AST_AUDIT=(0,0,0)
Strict canonical JSON AST parsing;
exact Q[i] Hermitian LDL† with bit-
exact PMP † = LDL† replay; exact
Q[i] RREF for (M1) and (M2); Faddeev–
LeVerrier + Sturm + atanh rational en-
tropy brackets across all 18 certificates;
66 adversarial forgery rejections.
Not
mechanically
extracted
from
Lean 4; relies on Python CPython
runtime
and
fractions.Fraction
arbitrary-precision integer arithmetic.
Prose
Analytic
Proofs (§2) & Litera-
ture [4, 2, 5]
Self-contained calculus proofs of The-
orem 1 and Corollary 1;
Wedder-
burn/Schur completeness over C (Theo-
rem 2); basis-free diagonalization (The-
orem 3); Sturm/atanh soundness (The-
orem 4).
Asymptotic
decoupling
converse
rmix > 0
=⇒
Rcr > χ [1, 5];
general global optimality of F(σ) on
mixed-core ensembles.
4
Exact Q[i] Certificate Architecture (KOASHI-IMOTO-CERT-2.0)
The pure-stdlib verifier src/verify_ki_exact.py achieves AST_AUDIT = (0, 0, 0) (verified both
internally and via pytest): zero floating-point literals, zero float()/complex() calls, and zero
imports of math, cmath, numpy, scipy, decimal, mpmath, or sympy. Strict JSON AST validation
rejects floating-point tokens, NaN/Infinity, duplicate keys, unreduced fractions, denominator-1
strings, and "-0". Gaussian rationals in Q[i] are encoded either as a canonical real string "p/q" or
a canonical pair ["re", "im"]. Every mode enforces strictly positive priors px > 0 (P
x px = 1).
Definition 1 (Five KOASHI-IMOTO-CERT-2.0 Verification Modes).
1. Mode 1 (qubit_bloch_dichotomy_exact): Audits px > 0, rational Bloch vectors ∥⃗rx∥2
2 ≤1,
exact LDL† PSD on the corresponding complex Q[i] density matrices, disambiguated rraw
lin and
rcore
lin , maxx,y ∥⃗rx × ⃗ry∥2
2, exact dichotomy, and zero-float brackets for χ, rmix, and Theorem 1.
2. Mode 2 (ki_complex_block_tensor_exact): Audits full complex Q[i] KI decompositions
(dW ∈[2, 8]) with optional square-root-free scaled-unitary conjugation V †V = V V † = sI
(s ∈Q>0); verifies Hermitian LDL† PSD on ωx and occupied ρj
x, strict PD (ξj ≻0) on
every redundant factor, bit-exact reconstruction V †ωxV = s L
j p(j|x)ρj
x ⊗ξj, occupied-signal-
only (M1) dimQ[i] CommQ[i]({ρj
x : x ∈Xj}) = 1, pairwise projective non-equivalence (M2)
dimQ[i] HomQ[i](bπj, bπk) = 0, and certified zero-float intervals for χ, rmix, H(J|X), Rblind, and
Theorem 1.
3. Mode 2-BF (ki_basis_free_exact): Audits raw complex Q[i] ensembles with zero diagonal-
ization via Theorem 3(a), certifying all_pure_basis_free, commuting_basis_free (handling
irrational eigenvalues such as (11)), or irreducible_mixed_basis_free, together with zero-float
entropy intervals.
4. Mode 3 (pure_atom_upper_bound_exact): Audits complex Q[i] square-root-free pure-atom
decompositions ωx = P
u p(u|x)|ψxu⟩⟨ψxu|/∥ψxu∥2, exact idempotence ϕ2
xu = ϕxu, Carathéodory
cardinality 1 ≤|U| ≤|X|d2
W + 1 (Polloreno [5, Lemma 3]), and computes the certified zero-
float decomposition-cost upper bound F(σ) ≤I(X : U) + S(W|U).
It strictly separates
9

--- Page 10 ---
0.0
0.1
0.2
0.3
0.4
0.5
Linear-entropy defect u(ρ) = 1 −Tr(ρ2)
0.0
0.2
0.4
0.6
0.8
1.0
Von Neumann entropy S(ρ) [bits]
Fig. 2(c) chord
(u = 1/10)
Complex ℚ[i] Y-phase
(u = 8/25)
(a) Exact Qubit (d = 2) Bridge & Certified Points
Exact qubit S(ρ) = h2(1 + √1 −2u
2
)
Sharp linear lower bound 2u (Thm. 1)
Rényi-2 lower bound −log2 (1 −u)
Tangent bound u/ln 2
0.0
0.1
0.2
0.3
0.4
0.5
0.6
Linear-entropy defect u(ρ) = 1 −Tr(ρ2)
0.0
0.2
0.4
0.6
0.8
1.0
1.2
1.4
1.6
Von Neumann entropy S(ρ) [bits]
(b) Universal Qutrit (d = 3) Mixing-Defect Sandwich
1,500 random qutrit states (d = 3)
Universal lower max {−log2 (1 −u), 2u}
Sharp isotropic-tail upper Φ3(t + (u))
Elementary upper h2(u) + ulog2 2
Cert. #10 (u = 1/2, isotropic tail)
Figure 1: Empirical and certified validation of Theorem 1. (a) Exact qubit curve S(ρ) = h2((1 +
√1 −2u)/2) vs. the sharp linear bound 2u, the Rényi-2 bound −log2(1 −u), and the tangent bound
u/ ln 2, highlighting certified benchmarks #03 (u = 1/10) and #07 (u = 8/25). (b) Universal qutrit
(d = 3) sandwich across 1,500 random Dirichlet spectra together with the certified 3D irreducible
complex qutrit #10 (u = 1/2, isotropic tail attaining Φ3(2/3) = 1.25162917 bits).
exact_holevo_attained from certified_upper_bound: certifying exact_holevo_attained
(F(σ) = χ(σ)) requires the exact algebraic sufficient condition (zero interval ambiguity) that
(i) p(u|x) = p(u) identically for all x, u (forcing I(X : U) = 0) and (ii) the conditional averages
ρu = P
x p(x|u)ϕxu satisfy ρuρv = 0 bit-exactly in MdW (Q[i]) for all u ̸= v with p(u), p(v) > 0
(forcing S(¯ω) = H(U) + S(W|U) and S(ωx) = H(U), hence χ(σ) = S(W|U) = I(X : U) +
S(W|U) = F(σ)), in addition to interval agreement. General mixed-core decompositions are
labeled certified_upper_bound, making no unproved claim of global infimum optimality.
5. Mode 4 (ensemble_entropy_rates_exact):
Eliminates all synthetic proxy scalars.
Ev-
ery Mode 4 certificate embeds concrete complex Q[i] ensemble certificates, verifying either
(i) blind_vs_visible_and_splitting (exact sector-splitting identity rmix(E) = P
j qjrmix(Ej),
Theorem 1, and certified strict blind-vs.-visible separation RL
blind > χU in Polloreno [5, Eq. (12)
and Proposition 10]), or (ii) product_partial_additivity (explicit Kronecker product E1 ⊗E2
with verified pure-core factor rcore
lin (E1) = 0, exact Kronecker purity multiplicativity, and certified
Holevo additivity χ(E1 ⊗E2) = χ(E1) + χ(E2) verified directly on the product ensemble for
d1d2 ≤6, supporting Polloreno [5, Proposition 9]).
5
Empirical Verification, Certified Atlas, and Red-Team Audit
All 18 canonical certificates are deterministically generated by scripts/build_canonical_
certificates.py, audited with zero floating-point arithmetic by src/verify_ki_exact.py (emit-
ting data/verification_report.json), and independently cross-checked by tests/test_ki_
exact.py (53/53 pytest items passing in 2.09 s on OVH Limburgo).
Independent float64 cross-checks and 66-attack red-team suite.
Strictly separated inside
tests/test_ki_exact.py (never imported by src/), independent NumPy eigvalsh computations
confirm that every zero-float rational entropy bracket in Table 3 encloses the true float64 entropy
to < 10−8, and validate Theorem 1 across 5,000 random Dirichlet density spectra in dimensions
d ∈{2, 3, 4, 5, 6} with zero violations.
On the adversarial side, 66 distinct live forgeries raise
KoashiImotoCertificateError, including: the MO1 unoccupied-signal dummy non-commuting
attack (Example 1(1)); both equal-weight and unequal-weight (1/3, 2/3) M2 unmerged projective-
sector attacks (Example 1(2)); rank-deficient redundant factors ξj; zero priors px = 0 across all modes;
10

--- Page 11 ---
0.0
0.1
0.2
0.3
0.4
0.5
Chord mixing parameter t0 ∈[0, 1/2]
0.0
0.1
0.2
0.3
0.4
0.5
Rate / Defect [bits]
Cert. #03 (t0 = 1/6)
(a) Off-Center Qubit Chord Rates & Defect Bridge
Holevo rate χ(t0)
Core mixing defect rmix(t0)
Algebraic lower bound 2 rcore
lin (t0)
Trivial cap S( ̄ω) = h2(9/10)
0.0
0.2
0.4
0.6
0.8
1.0
Erasure probability e ∈[0, 1]
0.0
0.2
0.4
0.6
0.8
1.0
1.2
1.4
1.6
Compression Rate [bits]
Certs. #05, #14, #16
(e = 1/2, gap = 1.0 bit)
(b) Qutrit Erasure Separation (Rcr = χ < Rblind)
Visible Rcr(e) = χ(e) = (1 −e)h2(4/5)
Blind Rblind(e) = χ(e) + h2(e)
Sector penalty H(J|X) = h2(e)
Figure 2: Canonical visible/blind compression benchmarks certified with zero floating-point arith-
metic. (a) Off-center qubit chord sweep t0 ∈[0, 1/2] between |ψ±⟩= (3, ±1)⊤/
√
10: at t0 = 1/6
(Certs. #03, #13), χ ∈[0.17087808, 0.17087809], rmix ∈[0.29811751, 0.29811752] ≥2rcore
lin
= 0.2, and
Mode 3 certifies F(σ) ≤0.34997758 < S(¯ω) = 0.46899560. (b) Qutrit erasure source with |⟨ψ0|ψ1⟩| =
3/5 (|ψ0,1⟩= (2, ±1)⊤/
√
5): at e = 1/2 (Certs. #05, #14, #16), Rcr = χ ∈[0.36096404, 0.36096405]
while Rblind ∈[1.36096404, 1.36096405], certifying an exact 1.0-bit separation.
8 real/complex Hermitian LDL† attacks (including indefinite zero-diagonal σx, σy and non-Hermitian
complex matrices); reducible 3 × 3 direct sums and hidden 4 × 4 redundant factors; invalid scaled
unitaries V ; false exact_holevo_attained claims on mixed cores; v1-style proxy-scalar Mode 4
inputs; and 21 strict JSON/canonical-fraction syntax forgeries.
6
Summary of v1-to-v2 Revisions and Conclusion
Relative to v1, this v2 release resolves all six unresolved material objections and upgrades the
manuscript into a quantitative, complex-field, soundness-proved framework: (1) Mode 2 enforces
strict occupancy x ∈Xj in (M1), adds pairwise projective non-equivalence (M2) and strict PD ξj ≻0
to prove global unitary maximality over all U ∈U(d) (Theorem 2), extends Modes 2–3 to full complex
Q[i] with scaled-unitary conjugation and basis-free irrational-eigenvalue support (Theorem 3), and
explicitly disambiguates rraw
lin vs. rcore
lin ; (2) Theorem 1 establishes the first self-contained quantitative
mixing-defect sandwich bridging rcore
lin
and rmix in arbitrary dimension d ≥2; (3) Mode 3 honestly
distinguishes exact Holevo attainment from certified upper bounds F(σ) ≤I(X : U) + S(W|U),
while Mode 4 eliminates all synthetic proxy scalars via Theorem 4; and (4) the standalone zero-
import Lean 4.36.0 kernel grows from 18 scalar wrappers to 42 substantive, zero-Classical.choice
soundness and in-kernel replay theorems whose complete formal signatures appear verbatim in
Appendix A.
References
[1] Omar Fawzi and Renato Renner. Quantum conditional mutual information and approximate
Markov chains. Communications in Mathematical Physics, 340(2):575–611, 2015.
[2] Peter Harremoës and Flemming Topsøe. Inequalities between entropy and index of coincidence
derived from information diagrams. IEEE Transactions on Information Theory, 47(7):2944–2960,
2001.
11

--- Page 12 ---
#01
#02
#03
#04
#05
#06
#07
#08
#09
#10
#11
#12
#13
#14
#15
#16
#17
#18
0.0
0.2
0.4
0.6
0.8
1.0
1.2
1.4
Certified Entropy / Defect [bits]
(a) Zero-Float Certified Rates Across All 18 Certificates
Certified χ (zero-float bracket)
Certified rmix (or M3 excess Fub −χ)
0
1
2
3
4
5
6
7
Number of Canonical Certificates (Total = 18)
Mode 4
(Zero-Proxy Rates)
Mode 3
(Pure-Atom UB)
Mode 2-BF
(Basis-Free)
Mode 2
(Complex ℚ[i] KI)
Mode 1
(Qubit Bloch)
3
3
2
6
4
(b) KOASHI-IMOTO-CERT-2.0 Mode Coverage
Figure 3: (a) Zero-float certified Holevo rate χ and mixing defect rmix (or Mode 3 excess F ub −χ)
across all 18 canonical KOASHI-IMOTO-CERT-2.0 certificates. (b) Balanced coverage across all five
verification modes (Modes 1, 2, 2-BF, 3, and 4).
Table 3: Complete 18-certificate KOASHI-IMOTO-CERT-2.0 atlas (AST_AUDIT = (0, 0, 0)). Ev-
ery rational value, zero-float decimal bracket (width ≤10−8), and SHA-256 prefix matches
data/verification_report.json bit-exactly.
#
Certificate Stem
Mode
rraw
lin
rcore
lin
Certified χ [bits]
Certified rmix / F ub
SHA-256 (8)
01 m1_qubit_fig2a_mixed_commuting
M1
1/4
0
[0.39731260, .61]
rmix = 0
53538622
02 m1_qubit_fig2b_pure_nonorthogonal
M1
0
0
[0.46899559, .60]
rmix = 0
ccba5e30
03 m1_qubit_fig2c_mixed_noncommuting
M1
1/10
1/10
[0.17087808, .09]
[0.29811751, .52]
f5bedec1
04 m1_qubit_3signal_complex_y_gap
M1
8/25
8/25
[0.18969009, .10]
[0.72192809, .10]
c757debe
05 m2_ki_qutrit_erasure_pure_cores
M2
1/2
0
[0.36096404, .05]
rmix = 0; Rbl = 1.360964
3c05a95f
06 m2_ki_4d_complex_scaled_unitary
M2
1/4
0
[0.46899559, .60]
rmix = 0 (V †V = 2I4)
ed258b27
07 m2_ki_2d_complex_qi_mixed_gap
M2
8/25
8/25
[0.14402311, .12]
[0.72192809, .10]
1e7ed617
08 m2_ki_3d_sparse_occupancy_mixed
M2
44/135
2/45
[0.45482465, .66]
[0.13249667, .68]
b1b3cc3a
09 m2_ki_6d_twosector_complex_mixed
M2
169/320 4/25
[0.43139377, .78]
[0.36096404, .05]
5c47ca6b
10 m2_ki_3d_irreducible_complex_qutrit
M2
1/2
1/2
[0.24837083, .84]
[1.25162916, .17]
7e1a40de
11 m2bf_irrational_eigenvalue_commuting M2-BF 1/4
0
[0.39912396, .97]
rmix = 0 (dim Comm = 2) 0b4d7c63
12 m2bf_3d_irreducible_complex_mixed
M2-BF 1/2
1/2
[0.24837083, .84]
[1.25162916, .17]
232b54d4
13 m3_pure_atom_chord_upper_bound
M3
—
—
[0.17087808, .09]
F ub ∈[0.34997757, .58]
7354656c
14 m3_pure_atom_qutrit_exact_holevo
M3
—
—
[0.36096404, .05]
F = χ attained (|U| = 2)
50c18b92
15 m3_pure_atom_4d_complex_exact_holevo M3
—
—
[0.46899559, .60]
F = χ attained (|U| = 2)
d546003f
16 m4_rates_qutrit_erasure_blind_sep
M4
—
0
[0.36096404, .05]
Rblind −χ = 1.000000
fa346dd9
17 m4_rates_6d_complex_sector_splitting M4
—
4/25
[0.43139377, .78]
P
qjrmix,j = 0.360964
1c63c430
18 m4_rates_prop9_pure_core_product
M4
—
0,
8
25
χ12 ∈[0.61301870, .71] χ1 + χ2 exact match
c5bcea49
[3] Patrick Hayden, Richard Jozsa, Dénes Petz, and Andreas Winter. Structure of states which
satisfy strong subadditivity of quantum entropy with equality. Communications in Mathematical
Physics, 246(2):359–374, 2004.
[4] Masato Koashi and Nobuyuki Imoto. Operations that do not disturb partially known quantum
states. Physical Review A, 66(2):022318, 2002.
[5] Anthony M. Polloreno. A Koashi–Imoto criterion for Holevo-rate visible compression. arXiv
preprint arXiv:2611.33129, November 2026.
[6] Benjamin Schumacher. Quantum coding. Physical Review A, 51(4):2738–2747, 1995.
12

--- Page 13 ---
A
Verbatim Lean 4.36.0 Signatures (KoashiImotoHolevo.lean)
For direct referee inspection without leaving the manuscript PDF, we reproduce below the exact type
signatures of all 42 machine-checked theorems in lean/KoashiImotoHolevo.lean (Lean 4.36.0, Init-
only, 0 sorry, 0 Classical.choice, 0 native_decide, 0 warnings under -DwarningAsError=true;
full axiom audit in data/lean_axioms_audit.txt).
-- Module 1: Exact Gaussian Integer Ring GInt & Hermitian Quadratic Forms (1-7)
1.
theorem gint_normSq_nonneg (z : GInt) : 0 <= z.normSq
2.
theorem gint_normSq_eq_zero_iff (z : GInt) : z.normSq = 0 <-> z = 0
3.
theorem gint_normSq_mul (z w : GInt) : (z * w).normSq = z.normSq * w.normSq
4.
theorem gint_mul_conj_self (z : GInt) : z * z.conj = <z.normSq, 0>
5.
theorem gint_conj_mul (z w : GInt) : (z * w).conj = z.conj * w.conj
6.
theorem gint_hermitian_diag_im_zero (n : Nat) (M : Mat) (hH : IsHermitian n M)
(i : Nat) (hi : i < n) : (M i i).im = 0
7.
theorem gint_hermitian_quad_im_zero (n : Nat) (M : Mat) (hH : IsHermitian n M)
(v : Nat -> GInt) : (quadForm n M v).im = 0
-- Module 2: Universal n-Dimensional Hermitian LDL^H PSD/PD & Rank-1 Soundness (8-14)
8.
theorem hermitian_ldlt_quad_identity (n : Nat) (scale : Int) (M L : Mat)
(D : Nat -> Int) (hF : IsHermitianLDLT n scale M L D) (v : Nat -> GInt) :
scale * (quadForm n M v).re =
finSumI n (fun k => D k * (finSumG n (fun i => (v i).conj * L i k)).normSq)
9.
theorem hermitian_ldlt_psd_sound (n : Nat) (scale : Int) (M L : Mat)
(D : Nat -> Int) (hH : IsHermitian n M) (hF : IsHermitianLDLT n scale M L D)
(hD : forall k, k < n -> 0 <= D k) : IsPSD n M
10. theorem unit_lower_tri_adj_inj (n : Nat) (L : Mat) (hL : IsUnitLowerTri n L)
(v : Nat -> GInt)
(hzero : forall k, k < n -> finSumG n (fun i => (v i).conj * L i k) = 0) :
forall i, i < n -> v i = 0
11. theorem hermitian_ldlt_pd_sound (n : Nat) (scale : Int) (M L : Mat)
(D : Nat -> Int) (hH : IsHermitian n M) (hF : IsHermitianLDLT n scale M L D)
(hL : IsUnitLowerTri n L) (hD : forall k, k < n -> 0 < D k) : IsPD n M
12. theorem hermitian_psd_nonneg_comb (n : Nat) (a b : Int) (A B : Mat)
(ha : 0 <= a) (hb : 0 <= b) (hA : IsPSD n A) (hB : IsPSD n B) :
IsPSD n (matAdd (matISmul a A) (matISmul b B))
13. theorem rank1_projector_hermitian_idempotent (n : Nat) (psi : Nat -> GInt) :
IsHermitian n (rank1Proj psi) /\
matTrace n (rank1Proj psi) = <finSumI n (fun i => (psi i).normSq), 0> /\
matEq n n (matMul n (rank1Proj psi) (rank1Proj psi))
(matISmul (finSumI n (fun i => (psi i).normSq)) (rank1Proj psi))
14. theorem rank1_projector_psd_sound (n : Nat) (psi : Nat -> GInt) :
IsPSD n (rank1Proj psi)
-- Module 3: Occupancy-Guarded Commutant Algebra, MO1 Counterexample & Scaled Unitaries (15-22)
15. theorem occupied_commutant_contains_scalar (n numX : Nat) (occWeight : Nat -> Int)
(rho : Nat -> Mat) (c : GInt) :
InOccupiedCommutant n numX occWeight rho (matSmul c matId)
16. theorem occupied_commutant_add (n numX : Nat) (occWeight : Nat -> Int)
(rho : Nat -> Mat) (X Y : Mat)
(hX : InOccupiedCommutant n numX occWeight rho X)
(hY : InOccupiedCommutant n numX occWeight rho Y) :
InOccupiedCommutant n numX occWeight rho (matAdd X Y)
17. theorem occupied_commutant_mul (n numX : Nat) (occWeight : Nat -> Int)
(rho : Nat -> Mat) (X Y : Mat)
(hX : InOccupiedCommutant n numX occWeight rho X)
(hY : InOccupiedCommutant n numX occWeight rho Y) :
InOccupiedCommutant n numX occWeight rho (matMul n X Y)
18. theorem unoccupied_signal_commutant_invariant (n numX : Nat) (occWeight : Nat -> Int)
(rho rho’ : Nat -> Mat)
(hagree : forall x, x < numX -> 0 < occWeight x -> rho x = rho’ x) (X : Mat) :
InOccupiedCommutant n numX occWeight rho X <->
InOccupiedCommutant n numX occWeight rho’ X
19. theorem unoccupied_signal_reconstruction_invariant (numX : Nat) (occWeight : Nat -> Int)
(rho rho’ : Nat -> Mat)
(hagree : forall x, x < numX -> occWeight x != 0 -> rho x = rho’ x) (i j : Nat) :
finSumG numX (fun x => GInt.smul (occWeight x) (rho x i j)) =
finSumG numX (fun x => GInt.smul (occWeight x) (rho’ x i j))
20. theorem mo1_unoccupied_forgery_counterexample :
(InOccupiedCommutant 2 3 mo1Weight mo1Rho mo1DiagProj /\
~ IsScalar 2 mo1DiagProj) /\
(forall X : Mat, (forall x, x < 3 -> Commutes 2 X (mo1Rho x)) -> IsScalar 2 X)
21. theorem trivial_commutant_echelon_sound (n : Nat) (X : Mat)
13

--- Page 14 ---
(pOff pDiag : Nat -> Nat -> Int)
(hOffPiv : forall i j, i < n -> j < n -> i != j -> pOff i j != 0)
(hOffEq
: forall i j, i < n -> j < n -> i != j -> GInt.smul (pOff i j) (X i j) = 0)
(hDiagPiv : forall i, i < n -> pDiag i 0 != 0)
(hDiagEq
: forall i, i < n -> GInt.smul (pDiag i 0) (X i i - X 0 0) = 0) :
IsScalar n X
22. theorem scaled_unitary_commutant_transport (n : Nat) (s : Int) (V X A : Mat)
(hV : IsScaledUnitary n s V) (hC : Commutes n X A) :
Commutes n (matMul n (matAdj V) (matMul n X V))
(matMul n (matAdj V) (matMul n A V))
-- Module 4: Exact Complex Q[i] Qubit Bloch Geometry & Lagrange Dichotomy (23-28)
23. theorem bloch_matrix_hermitian_and_trace (S rx ry rz : Int) :
IsHermitian 2 (blochMat S rx ry rz) /\
matTrace 2 (blochMat S rx ry rz) = <2 * S, 0>
24. theorem bloch_purity_pure_iff_unit_norm (S rx ry rz : Int) :
matTrace 2 (matMul 2 (blochMat S rx ry rz) (blochMat S rx ry rz)) =
<2 * (S * S + vecNormSq rx ry rz), 0> /\
((matTrace 2 (matMul 2 (blochMat S rx ry rz) (blochMat S rx ry rz))).re = 4 * S * S
<-> vecNormSq rx ry rz = S * S)
25. theorem bloch_frobenius_commutator_identity (S0 x0 y0 z0 S1 x1 y1 z1 : Int) :
let C := matComm 2 (blochMat S0 x0 y0 z0) (blochMat S1 x1 y1 z1)
matTrace 2 (matMul 2 (matAdj C) C) =
<8 * vecNormSq (vecCrossX y0 z0 y1 z1) (vecCrossY x0 z0 x1 z1)
(vecCrossZ x0 y0 x1 y1), 0>
26. theorem qubit_complex_commute_iff_collinear (S0 x0 y0 z0 S1 x1 y1 z1 : Int) :
Commutes 2 (blochMat S0 x0 y0 z0) (blochMat S1 x1 y1 z1) <->
(vecCrossX y0 z0 y1 z1 = 0 /\ vecCrossY x0 z0 x1 z1 = 0 /\ vecCrossZ x0 y0 x1 y1 = 0)
27. theorem lagrange_cross_dot_identity (ax ay az bx by_ bz : Int) :
vecNormSq (vecCrossX ay az by_ bz) (vecCrossY ax az bx bz) (vecCrossZ ax ay bx by_) +
(vecDot ax ay az bx by_ bz) * (vecDot ax ay az bx by_ bz) =
vecNormSq ax ay az * vecNormSq bx by_ bz
28. theorem bloch_chord_convex_purity_drop (p q S ux uy uz vx vy vz : Int)
(hp : 0 < p) (hq : 0 < q)
(hu : vecNormSq ux uy uz <= S * S) (hv : vecNormSq vx vy vz <= S * S)
(hne : ux != vx \/ uy != vy \/ uz != vz) :
vecNormSq (p * ux + q * vx) (p * uy + q * vy) (p * uz + q * vz) <
(p + q) * (p + q) * (S * S)
-- Module 5: General dQ x dN Kronecker Product Algebra (29-33)
29. theorem kronecker_hermitian (dQ dN : Nat) (hdN : 0 < dN) (A B : Mat)
(hA : IsHermitian dQ A) (hB : IsHermitian dN B) :
IsHermitian (dQ * dN) (matKron dN A B)
30. theorem kronecker_trace_multiplicative (dQ dN : Nat) (A B : Mat) :
matTrace (dQ * dN) (matKron dN A B) = matTrace dQ A * matTrace dN B
31. theorem kronecker_mul_mixed (dQ dN : Nat) (A B C D : Mat) :
matEq (dQ * dN) (dQ * dN)
(matMul (dQ * dN) (matKron dN A B) (matKron dN C D))
(matKron dN (matMul dQ A C) (matMul dN B D))
32. theorem kronecker_purity_multiplicative (dQ dN : Nat) (A B : Mat) :
matTrace (dQ * dN) (matMul (dQ * dN) (matKron dN A B) (matKron dN A B)) =
matTrace dQ (matMul dQ A A) * matTrace dN (matMul dN B B)
33. theorem kronecker_ldlt_psd_sound (dQ dN : Nat) (hdN : 0 < dN) (sA sB : Int)
(A LA B LB : Mat) (DA DB : Nat -> Int)
(hHA : IsHermitian dQ A) (hHB : IsHermitian dN B)
(hFA : IsHermitianLDLT dQ sA A LA DA) (hFB : IsHermitianLDLT dN sB B LB DB)
(hDA : forall k, k < dQ -> 0 <= DA k) (hDB : forall k, k < dN -> 0 <= DB k) :
IsPSD (dQ * dN) (matKron dN A B)
-- Module 6: Quantitative Linear-Entropy & Rational-Logarithm Tail Bounds (34-37)
34. theorem linear_entropy_nonneg_from_weights (n : Nat) (w : Nat -> Int)
(hw : forall k, k < n -> 0 <= w k) :
finSumI n (fun k => w k * w k) <= (finSumI n w) * (finSumI n w)
35. theorem linear_entropy_cauchy_schwarz_upper (n : Nat) (w : Nat -> Int) :
(finSumI n w) * (finSumI n w) <= (n : Int) * finSumI n (fun k => w k * w k)
36. theorem qubit_linear_entropy_half_bound (a b S : Int) (hsum : a + b = S) :
S * S - (a * a + b * b) = 2 * a * b /\ 4 * a * b <= S * S /\
(4 * a * b = S * S <-> a = b)
37. theorem atanh_tail_geometric_bound (p q : Int) (hp : 0 <= p) (hq : p < q) (K : Nat) :
0 < q * q - p * p /\
(q * q - p * p) * finSumI K (fun m => intPow (p * p) m * intPow (q * q) (K - 1 - m))
= intPow (q * q) K - intPow (p * p) K /\
(q * q - p * p) * finSumI K (fun m => intPow (p * p) m * intPow (q * q) (K - 1 - m))
<= intPow (q * q) K
14

--- Page 15 ---
-- Module 7: In-Kernel Lean 4 Replay of 5 Canonical Certificates (38-42)
38. theorem cert_replay_fig2c_offcenter_chord :
let M0 := blochMat 5 2 0 4; let M1 := blochMat 5 (-2) 0 4
IsPSD 2 M0 /\ IsPSD 2 M1 /\ (matTrace 2 (matMul 2 M0 M0)).re = 90 /\
(matTrace 2 (matMul 2 M1 M1)).re = 90 /\
vecNormSq (vecCrossX 0 4 0 4) (vecCrossY 2 4 (-2) 4) (vecCrossZ 2 0 (-2) 0) = 256
39. theorem cert_replay_complex_qi_mixed_noncomm :
let M0 := blochMat 5 0 0 3; let M1 := blochMat 5 0 3 0
IsPSD 2 M0 /\ IsPSD 2 M1 /\ (matTrace 2 (matMul 2 M0 M0)).re = 68 /\
(matTrace 2 (matMul 2 M1 M1)).re = 68 /\
(forall X : Mat, Commutes 2 X M0 -> Commutes 2 X M1 -> IsScalar 2 X)
40. theorem cert_replay_helium_irrational_commuting :
let A := blochMat 2 1 0 1; let B := blochMat 2 (-1) 0 (-1)
IsPSD 2 A /\ IsPSD 2 B /\ Commutes 2 A B
41. theorem cert_replay_qutrit_erasure_ki :
let P0 := rank1Proj qutritPsi0; let P1 := rank1Proj qutritPsi1
IsPSD 2 P0 /\ IsPSD 2 P1 /\ matEq 2 2 (matMul 2 P0 P0) (matISmul 5 P0) /\
matEq 2 2 (matMul 2 P1 P1) (matISmul 5 P1) /\
(forall X : Mat, Commutes 2 X P0 -> Commutes 2 X P1 -> IsScalar 2 X) /\
(forall T : Nat -> GInt,
(forall j, j < 2 -> finSumG 2 (fun r => T r * P0 r j) = GInt.smul 5 (T j)) ->
(forall j, j < 2 -> finSumG 2 (fun r => T r * P1 r j) = GInt.smul 5 (T j)) ->
T 0 = 0 /\ T 1 = 0)
42. theorem cert_replay_4d_complex_scaled_unitary :
IsScaledUnitary 4 2 complexScaledU4 /\ IsPD 2 xiRedundant4D /\
matTrace 4 (matMul 4 (matKron 2 (rank1Proj chordPsi0) xiRedundant4D)
(matKron 2 (rank1Proj chordPsi0) xiRedundant4D)) = <1200, 0>
15

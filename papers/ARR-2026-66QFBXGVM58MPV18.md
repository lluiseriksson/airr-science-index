# Universal Degree-2 Commutator-Closure Criterion for Complete Bakry-Emery Finiteness, Exact All-(N, lambda) su(N) Cartan-Berger Curvature, so(N) Three-Level Spectrum with D_4 Triality, and Constructive Milnor Saturation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-66QFBXGVM58MPV18/](https://airr.science/papers/ARR-2026-66QFBXGVM58MPV18/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-66QFBXGVM58MPV18/ARR-2026-66QFBXGVM58MPV18-v1.pdf](https://airr.science/papers/ARR-2026-66QFBXGVM58MPV18/ARR-2026-66QFBXGVM58MPV18-v1.pdf)
- **AIRR Identifier:** `ARR-2026-66QFBXGVM58MPV18` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, quantum Markov semigroups, commutator closure, Pauli-word Lindbladians, compact Lie groups, Cartan-Berger metric, D_4 triality, Milnor Ricci curvature, Bochner-Levi-Civita saturation, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.64/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202666qfbxgvm58mpv18.v1](https://n2t.net/ark:/77985/a1arr202666qfbxgvm58mpv18.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Degree-2 Commutator-Closure Criterion for Complete Bakry-Emery Finiteness, Exact All-(N, lambda) su(N) Cartan-Berger Curvature, so(N) Three-Level Spectrum with D_4 Triality, and Constructive Milnor Saturation. AIRR.SCIENCE, ARR-2026-66QFBXGVM58MPV18 (v1). https://airr.science/papers/ARR-2026-66QFBXGVM58MPV18/

```bibtex
@article{arr_2026_66qfbxgvm58mpv18,
  author  = {Lluis Eriksson},
  title   = {{Universal Degree-2 Commutator-Closure Criterion for Complete Bakry-Emery Finiteness, Exact All-(N, lambda) su(N) Cartan-Berger Curvature, so(N) Three-Level Spectrum with D_4 Triality, and Constructive Milnor Saturation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-66QFBXGVM58MPV18 (v1)},
  url     = {https://airr.science/papers/ARR-2026-66QFBXGVM58MPV18/},
}
```

## Abstract

We establish four exact structural theorems for the complete Bakry-Emery Ricci curvature kappa_BE^cb(L) of finite-dimensional self-adjoint double-commutator Lindbladians L_{H,w}(X) = -sum_{a=1}^m w_a [H_a, [H_a, X]] (H_a = H_a^* in M_d(C), w_a > 0), resolving both the general finiteness obstruction beyond Lie algebras and the exact higher-rank curvature laws left open in ARR-2026-7E41QKWH3P83BB30. First (Theorem 3.1), without any Lie-algebra or linear-independence hypothesis, we prove the exact algebraic equivalence kappa_BE^cb(L_{H,w}) > -infty iff [C_{H,w}, H_a] in S_2(H) for all a = 1,...,m, where C_{H,w} = sum_a w_a H_a^2 and S_2(H) = span_C{I_d, H_a, H_a H_b}. Immediate consequences include unconditional finiteness for all Pauli-word and involution Lindbladians (H_a^2 = I_d), generic collapse to -infty for two-jump systems in d >= 3, and a complete Cartan-free classification across classical and exceptional Lie irreps--including survival on so(N) vector representations for all N >= 4, su(4) Lambda^2(C^4), and the exceptional g_2 fundamental 7, alongside collapse on su(2) spin j >= 1, Sym^2(C^3), and the su(2) and su(3) adjoint representations. Second (Theorem 4.1), we determine kappa_BE^cb(L_{su(N),lambda}^fund) for all N >= 2 and all Cartan weights lambda >= 0 as the exact smaller root of an explicit universal quadratic P_{N,lambda}(kappa) = 0, strictly enclosed in (N/2 - 1 + 2/N, (N+2)/2) and strictly increasing in lambda, specializing at (N=4, lambda=2) to (33 - 3 sqrt(17))/8. Third (Theorem 5.1), via the complete O(N)-isotypic decomposition of M_N(C) tensor C^N, we derive the exact all-N three-level spectrum of L_{so(N)}^vec (Lambda^3, Hook V_{(2,1)}, and Vector V_1), proving a sharp double phase crossing at N=3 (1/4), N=4 (3/2), and N >= 5 ((N^2 - 2N + 16)/(4N), exceeding bi-invariant Milnor curvature (N-2)/4 by 4/N), together with exact D_4 = so(8) triality 8_v = 8_s = 8_c (kappa_iso = 2, kappa_subR = 3/2 certified on full 512x512 Q(i) matrices). Fourth (Theorems 6.1-6.2), we derive the exact Milnor Ricci spectrum of the flag fibration T^{N-1} -> SU(N) -> SU(N)/T^{N-1} and prove a constructive Bochner-Levi-Civita saturation theorem: whenever {I_d, H_a, (1/2){H_a, H_b}} has the quadratic Casimir as its sole linear relation and ker(H_k) != {0}, kappa_BE^cb(L_{pi,w}) = lambda_min(Ric_g) for every diagonal metric w > 0--certified over Q(i) on ad(su(2)) and ad(su(3))--whereas even zero-triality Sym^3(C^3) = 10 exhibits strict quantum excess (kappa_iso = 9/10 > 3/4, exact nullvector). All core algebraic identities, rank-1 PSD squares, universal brackets, and strict monotonicity are machine-checked in standalone zero-Mathlib Lean 4.36.0 (13 theorems, -DwarningAsError=true, zero sorry) and paired with a zero-float rational Q(i) verification suite.

## Full Text

=== PAGE 1 ===
Universal Degree-2 Commutator-Closure Criterion for
Complete Bakry–Émery Finiteness, Exact All-(N, λ)
su(N) Cartan–Berger Curvature, so(N) Three-Level
Spectrum with D4 Triality, and Constructive Milnor
Saturation
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 6, 2026
Abstract
We establish four exact structural theorems for the complete Bakry–Émery Ricci curva-
ture κcb
BE(L) of finite-dimensional self-adjoint double-commutator Lindbladians LH,w(X) =
−Pm
a=1 wa[Ha, [Ha, X]] (Ha = H∗
a ∈Md(C), wa > 0), resolving both the general finiteness
obstruction beyond Lie algebras and the exact higher-rank curvature laws left open in [10]. First
(Theorem 3.1), without any Lie-algebra or linear-independence hypothesis, we prove the exact
algebraic equivalence
κcb
BE(LH,w) > −∞⇐⇒

CH,w, Ha

∈S2(H)
∀a = 1, . . . , m,
where CH,w := Pm
a=1 waH2
a and S2(H) := spanC{Id, Ha, HaHb}. Immediate consequences
include unconditional finiteness for all Pauli-word and involution Lindbladians (H2
a = Id),
generic collapse to −∞for two-jump systems in d ≥3, and a complete Cartan-free classification
across classical and exceptional Lie irreps—including survival on so(N) vector representations
for all N ≥4, su(4) Λ2(C4), and the exceptional g2 fundamental 7, alongside collapse on su(2)
spin j ≥1, Sym2(C3), and the su(2) and su(3) adjoint representations. Second (Theorem 4.1),
we determine κcb
BE(Lfund
su(N),λ) for all N ≥2 and all Cartan weights λ ≥0 as the exact smaller root
of an explicit universal quadratic PN,λ(κ) = 0, strictly enclosed in ( N
2 −1+ 2
N , N+2
2 ), specializing
at (N = 4, λ = 2) to 33−3
√
17
8
(solving Open Problem 3 of [10]). Third (Theorem 5.1), via the
complete O(N)-isotypic decomposition of MN(C) ⊗CN, we derive the exact all-N three-level
spectrum of Lvec
so(N) (Λ3, Hook V(2,1), and Vector V1), proving a sharp double phase crossing
at N = 3 ( 1
4), N = 4 ( 3
2), and N ≥5 ( N2−2N+16
4N
, exceeding bi-invariant Milnor curvature
N−2
4
by
4
N ), together with exact D4 = so(8) triality 8v ∼= 8s ∼= 8c (κiso = 2, κsubR = 3
2).
Fourth (Theorems 6.1–6.2), we derive the exact Milnor Ricci spectrum of the flag fibration
T N−1 ,→SU(N) →SU(N)/T N−1 and prove a constructive Bochner–Levi-Civita saturation
theorem: whenever {Id, Ha, 1
2{Ha, Hb}} has the quadratic Casimir as its sole linear relation
and ker(Hk)̸ = {0}, κcb
BE(Lπ,w) = λmin(Ricg) for every diagonal metric w > 0—certified over
Q(i) on ad(su(2)) and ad(su(3))—whereas even zero-triality Sym3(C3) = 10 exhibits strict
quantum excess (κiso =
9
10 > 3
4). All core algebraic identities, rank-1 PSD squares, universal
brackets, and strict monotonicity are machine-checked in standalone zero-Mathlib Lean 4.36.0
(13 theorems, -DwarningAsError=true, zero sorry) and paired with a zero-float rational Q(i)
verification suite.
1
Introduction and Summary of Main Results
The Bakry–Émery Γ2-calculus [1] characterizes Ricci curvature lower bounds on Riemannian
manifolds and Markov semigroups via the second-order carré du champ inequality Γ2(f, f) ≥
1
AIRR.SCIENCE  ·  ARR-2026-66QFBXGVM58MPV18 v1  [math.OA]  6 Dec 2026


=== PAGE 2 ===
κ Γ(f, f). On compact Lie groups equipped with left-invariant Riemannian metrics, Milnor’s
classical formula [2] computes the Ricci tensor directly from the structure constants; conversely,
in sub-Riemannian (bracket-generating, non-elliptic) regimes such as the Heisenberg group and
degenerate Berger spheres, Juillet [3] and Baudoin–Garofalo [4] showed that classical Bakry–Émery
curvature collapses to −∞.
In noncommutative probability and open quantum systems, Carlen–Maas [5], Gao–Junge–
LaRacuente [6], Wirth–Zhang [7, 9], and Brannan–Gao–Junge [8] developed the completely bounded
(complete) Bakry–Émery curvature κcb
BE(L) for quantum Markov semigroups (QMS), whose positivity
implies tensor-stable modified logarithmic Sobolev inequalities (CMLSI) and Wasserstein contraction.
In our companion work [10], we established the Quantum Milnor Law κcb
BE(Lπ,g) ≥λmin(Ricg) for
compact Lie-algebra Lindbladians, discovered exact spin-parity dichotomies on su(2) Berger spheres
(with finite sub-Riemannian curvature κ = 1 on spin j = 1
2 versus collapse to −∞for all j ≥1),
and proved isotropic and Cartan-free fundamental su(N) laws while leaving open:
1. What exact algebraic criterion separates finite complete Bakry–Émery curvature from collapse
to −∞for arbitrary double-commutator Lindbladians (beyond Lie algebras and across arbitrary
representations)?
2. What is the exact closed-form curvature curve κcb
BE(Lfund
su(N),λ) for all N ≥2 and all Cartan
weights λ ≥0 (Open Problem 3 of [10], spotlighting (N = 4, λ = 2))?
3. What are the exact all-N laws for orthogonal Lie algebras so(N) (including D4 = so(8)
triality) and higher-rank flag fibrations T N−1 ,→SU(N) →SU(N)/T N−1, and which structural
invariant determines when an irrep saturates Milnor’s classical curvature versus exhibiting
strict quantum excess?
This paper resolves all three questions with four exact structural theorems, backed by dual
machine verification in Lean 4.36.0 and pure rational Q(i) arithmetic:
• Theorem 3.1 (Universal Degree-2 Commutator-Closure Criterion). For any finite
collection H = {Ha}m
a=1 of Hermitian d × d matrices with arbitrary positive weights wa > 0
(no Lie-algebra closure and no linear-independence assumption), κcb
BE(LH,w) > −∞if and
only if [CH,w, Ha] ∈S2(H) for all a = 1, . . . , m, where CH,w = P
a waH2
a and S2(H) =
spanC{Id, Ha, HaHb}. This single 10-line theorem subsumes all known Lie and non-Lie finite-
ness/collapse phenomena, guarantees unconditional finiteness for all Pauli-word Lindbladians,
explains generic 2-jump collapse in d ≥3, and classifies Cartan-free Lie irreps including so(N)
vector (N ≥4), su(4) Λ2(C4), and exceptional g2 fundamental 7.
• Theorem 4.1 (All-(N, λ) Fundamental su(N) Cartan–Berger Law). For every N ≥2 and
λ ≥0, κcb
BE(Lfund
su(N),λ) is the exact smaller root of the explicit universal quadratic PN,λ(κ) = 0,
strictly bracketed by N
2 −1 + 2
N < κ−(N, λ) < N+2
2
for all λ > 0, recovering λ = 0, λ = 1, the
Berger qubit N = 2, the exact root 33−3
√
17
8
at (N = 4, λ = 2), and limλ→∞κ−(N, λ) = N+2
2 .
• Theorem 5.1 (All-N so(N) Vector Three-Level Spectrum & D4 Triality). Under O(N),
MN(C) ⊗CN decomposes orthogonally into CI ⊗V1, Sym3
0 (pure ker Q1 with Q2 > 0), and
exactly three finite generalized eigenvalue levels: Λ3 (5N−14
4
), Hook V(2,1) (5N2−12N−8
4(N−2)
), and
Vector V1 (N2−2N+16
4N
). Their minimum exhibits a sharp double phase crossing (N = 3 7→1
4,
N = 4 7→3
2, N ≥5 7→N2−2N+16
4N
, strictly exceeding bi-invariant Milnor N−2
4
by
4
N ), and D4
triality locks 8v ∼= 8s ∼= 8c at κiso = 2 and κsubR = 3
2.
• Theorems 6.1–6.2 (Torus–Berger Flag-Fibration Milnor Law, Constructive Adjoint
Saturation, and Non-Adjoint Excess).
For T N−1 ,→SU(N) →SU(N)/T N−1, exact
Milnor Ricci eigenvalues are RicCartan(λ) =
N
4λ and Ricroot(λ) =
N+2
4
−
1
2λ.
We prove a
constructive Bochner–Levi-Civita saturation theorem: whenever {I, Ha, 1
2{Ha, Hb}} has the
quadratic Casimir as its unique linear relation and ker(Hk)̸ = {0}, an explicit tensor Z(k) realizes
2


=== PAGE 3 ===
Table 1: Verification boundary between analytical proofs in this paper (including Appendix A),
Layer-1 Lean 4.36.0 formalization (Init-only, 13 theorems, -DwarningAsError=true), and Layer-2
zero-float Q(i) verification.
Result
Analytical Proof (Paper)
Lean 4.36.0 (Layer 1)
Zero-Float
Q(i)
(Layer 2)
Thm. 3.1 (Commuta-
tor closure)
Complete
iff
proof
(all
d, m, w) + Corollaries 3.2–
3.4
Thms.
1–2
(cross-
leak
<
0;
odd
so(N)
[E44, A04]
=
−{A02, A24})
Suite 1: 10 exact cases
+ full 642 so(4) Cartan-
free κ = 1
Thm.
4.1
(su(N)
Cartan–Berger)
Full U(1)N × SN derivation
(App. A) + monotonicity
Thms. 3–7, 13 (all-(N, λ)
det, bracket, specs, dom-
inance, asymp., mono.)
Suite 2: full N 3 × N 3
(N = 2, 3) + entry-by-
entry Sector (d) N =
2..6
Thm. 5.1 (so(N) 3-
level & D4)
Full O(N) 5-block derivation
(App. A) + D4 triality
Thms. 8–10, 12 (all-N
V1/Hook rank-1 PSD,
crossings, 4/N excess)
Suite 3: full 272 (N =
3)
+
entry-by-entry
N = 3..6 + full 5122
D4 κsubR = 3
2
Thms. 6.1–6.2 (Milnor
& saturation)
All-N Milnor flag formula
+ complete Bochner–Levi-
Civita cancellation
Thm. 11 (all-(N, λ) Mil-
nor regime split)
Suites
4–5:
Milnor
N
=
2..4,
exact
ad(su(2, 3)) sat., exact
nullvector 6, 10 =
9
10
Q2(Z(k))/Q1(Z(k)) = Ricg(ek) for every diagonal metric w > 0, proving κcb
BE(Lad,w) = λmin(Ricg)
for every diagonal metric w > 0 on ad(su(2)) and ad(su(3)) (certified over Q(i)). By contrast,
extra quadratic relations in S2(π) obstruct the Bochner witness and produce strict quantum
excess even on zero-triality Sym3(C3) = 10 (κiso = 9
10 > 3
4).
2
Preliminaries: Matrix Forms (Q1, Q2) of Complete Bakry–Émery
Curvature
Let d ≥2, let H = {Ha}m
a=1 ⊂Md(C) be a finite family of Hermitian matrices (Ha = H∗
a), and
let w = (w1, . . . , wm) ∈(0, ∞)m. The associated self-adjoint double-commutator Lindbladian on
Md(C) is
LH,w(X) := −
m
X
a=1
wa
Ha, [Ha, X]
,
(1)
which generates a unital, tracial, self-adjoint quantum Markov semigroup Pt = etLH,w on (Md(C), τ).
Its first and second carré du champ sesquilinear forms are
Γ(X, Y ) := 1
2

L(X∗Y ) −L(X)∗Y −X∗L(Y )

=
m
X
a=1
wa[Ha, X]∗[Ha, Y ],
(2)
Γ2(X, Y ) := 1
2

L
Γ(X, Y )
 −Γ
L(X), Y
 −Γ
X, L(Y )

.
(3)
Following [6, 7, 8, 10], LH,w satisfies the complete Bakry–Émery gradient estimate BEcb(κ)
if for every ancilla dimension n ≥1 and every X = (Xij) ∈Mn(Md(C)), the block matrix
[Γ2(Xij, Xkl)] ≥κ[Γ(Xij, Xkl)] in Mn(Md(C))+. The optimal curvature is κcb
BE(LH,w) := sup{κ ∈
R : BEcb(κ) holds} ∈[−∞, ∞).
By Choi positivity and standard vectorization (see [7, 10]), BEcb(κ) holds if and only if Q2 ≥κQ1
as Hermitian forms on the finite-dimensional Hilbert space Vd := Md(C) ⊗Cd (dimension d3).
Identifying any z = P
j Xj ⊗vj ∈Md(C) ⊗Cd with its associated linear map Φz : Md(C) →Cd,
Φz(A) :=
X
j
XjAvj ∈Cd
(A ∈Md(C)),
(4)
3


=== PAGE 4 ===
every linear map Φ : Md(C) →Cd arises uniquely as Φ = Φz for z ∈Vd (explicitly, z =
P
r,c,s Zr,c,sEr,c ⊗es yields (Φz(A))r = P
c,s Zr,c,sAc,s). Defining the first-order difference, second-
order Hessian, and commutator-curvature vectors in Cd by
Da(z) := HaΦz(I) −Φz(Ha),
(5)
Hab(z) := Φz(HbHa) −HbΦz(Ha) −HaΦz(Hb) + HaHbΦz(I),
(6)
eCa(z) :=
m
X
b=1
wb

{Hb, [Hb, Ha]}Φz(I) −Φz
{Hb, [Hb, Ha]}

−2[Hb, Ha]Db(z) −2Hb
[Hb, Ha]Φz(I) −Φz([Hb, Ha])

,
(7)
a direct expansion of ⟨z, Q1z⟩= P
j,l⟨vj, Γ(Xj, Xl)vl⟩and ⟨z, Q2z⟩= P
j,l⟨vj, Γ2(Xj, Xl)vl⟩yields
the fundamental Bochner-type identity (see [7, 10]):
⟨z, Q1z⟩=
m
X
a=1
wa∥Da(z)∥2,
(8)
⟨z, Q2z⟩=
m
X
a,b=1
wawb∥Hab(z)∥2 + Re
m
X
a=1
wa⟨Da(z), eCa(z)⟩.
(9)
Recall that for any pair of Hermitian matrices (Q1, Q2) with Q1 ≥0, there exists κ > −∞with
Q2 ≥κQ1 if and only if:
(i) Q2|ker(Q1) ≥0, and
(ii) ker(Q1) ∩ker
Q2|ker(Q1)
 ⊆ker(Q2) (zero cross-block leakage from the joint nullspace).
3
Universal Degree-2 Commutator-Closure Criterion
Let H = {Ha}m
a=1 ⊂Md(C) be any finite collection of Hermitian matrices and wa > 0. Define the
weighted Casimir-like operator and the degree-2 operator span:
CH,w :=
m
X
a=1
waH2
a,
S2(H) := spanC
Id, Ha, HaHb : 1 ≤a, b ≤m
	 ⊆Md(C).
(10)
Theorem 3.1 (Universal Degree-2 Commutator-Closure Criterion). For any Hermitian matrices
H1, . . . , Hm ∈Md(C) and positive weights w1, . . . , wm > 0 (without assuming that H spans a Lie
algebra or is linearly independent),
κcb
BE
LH,w
 > −∞⇐⇒
CH,w, Ha
 ∈S2(H)
for all a = 1, . . . , m.
(11)
Proof. Set Ma := Pm
b=1 wb{Hb, i[Hb, Ha]}. Observe the elementary algebraic identity
Ma = i
m
X
b=1
wb
H2
b Ha −HaH2
b
 = i
CH,w, Ha
.
(12)
We first evaluate LH,w and Γ2 on z ∈ker(Q1). By (8), z ∈ker(Q1) if and only if Da(z) = 0 for all
a, i.e. Φz(Ha) = Hau where u := Φz(I) ∈Cd. For any z ∈ker(Q1), the second sum in (9) vanishes
identically, leaving
⟨z, Q2z⟩=
m
X
a,b=1
wawb
Φz(HbHa) −HbHau
2 ≥0.
Thus condition (i) (Q2|ker(Q1) ≥0) holds unconditionally for every double-commutator Lindbladian.
Moreover, z ∈N := ker(Q1) ∩ker(Q2|ker(Q1)) if and only if
Φz(A) = Au
for all A ∈S2(H),
u = Φz(I).
(13)
4


=== PAGE 5 ===
Now let z = P
j Xj ⊗vj ∈N and let W = P
k Yk ⊗wk ∈Vd be arbitrary. Because Da(z) =
P
j[Ha, Xj]vj = 0 for all a = 1, . . . , m, we have P
j Γ(Y, Xj)vj = P
a,j wa[Ha, Y ]∗[Ha, Xj]vj = 0
for every Y ∈Md(C), and therefore P
j,k⟨wk, Γ(L(Yk), Xj)vj⟩= 0 identically. Expanding the two
remaining terms of 2⟨W, Q2z⟩= P
j,k⟨wk, L(Γ(Yk, Xj))vj⟩−P
j,k⟨wk, Γ(Yk, L(Xj))vj⟩:
1. For P
j[Ha, L(Xj)]vj: expanding L(X) = −P
b wb(H2
b X −2HbXHb + XH2
b ) yields
[Ha, L(X)] = −
m
X
b=1
wb
HaH2
b X −2HaHbXHb + HaXH2
b −H2
b XHa + 2HbXHbHa −XH2
b Ha
.
Evaluating on Xjvj and summing over j (so that P
j AXjBvj = AΦz(B)), equation (13) on
I, Ha, Hb, H2
b , HbHa ∈S2(H) collapses the first five terms to H2
b Hau, leaving
X
j
Ha, L(Xj)
vj =
m
X
b=1
wb
Φz(H2
b Ha) −H2
b Hau
 = Φz(CH,wHa) −CH,wHau.
2. For P
j,k⟨wk, L(Γ(Yk, Xj))vj⟩: writing L(Γ) = −P
b wb(H2
b Γ−2HbΓHb+ΓH2
b ), we already have
P
j Γ(Yk, Xj)vj = 0, and for every a, b, P
j[Ha, Xj]Hbvj = HaΦz(Hb) −Φz(HaHb) = HaHbu −
HaHbu = 0 (since Hb, HaHb ∈S2(H)), while P
j[Ha, Xj]H2
b vj = HaΦz(H2
b ) −Φz(HaH2
b ) =
HaH2
b u −Φz(HaH2
b ).
Combining both contributions gives the exact cross-block pairing identity for every z ∈N and
every W ∈Vd:
2⟨W, Q2z⟩=
m
X
a=1
wa
D
Da(W), −
m
X
b=1
wb
HaH2
b u −Φz(HaH2
b )
 −
m
X
b=1
wb
Φz(H2
b Ha) −H2
b Hau
E
=
m
X
a=1
wa
D
Da(W),
CH,w, Ha
u −Φz
[CH,w, Ha]
E
= i
m
X
a=1
wa
D
Da(W), Φz(Ma) −Mau
E
.
(14)
Sufficiency (⇐). If [CH,w, Ha] ∈S2(H) for all a = 1, . . . , m, then (13) implies Φz([CH,w, Ha]) =
[CH,w, Ha]u for every z ∈N and every a. By (14), ⟨W, Q2z⟩= 0 for all W ∈Vd, so N ⊆ker(Q2).
Since conditions (i) and (ii) hold in finite dimension d3, κcb
BE(LH,w) > −∞.
Necessity (⇒). Suppose there exists a0 ∈{1, . . . , m} with Ma0 = i[CH,w, Ha0] /∈S2(H). Choose
a linear functional ℓ: Md(C) →C such that ℓ|S2(H) = 0 and ℓ(Ma0) = 1, and pick any unit vector
e ∈Cd. Define z ∈Vd uniquely by Φz(A) := ℓ(A) e. Then u = Φz(I) = 0 and Φz(A) = 0 = Au
for all A ∈S2(H), so z ∈N. Next, we claim there exists W ∈Vd satisfying ΦW (I) = 0 and
ΦW (Ha) = i ℓ(Ma) e for all a = 1, . . . , m, even if {Id, H1, . . . , Hm} is linearly dependent. Indeed, if
αId + Pm
a=1 caHa = 0 for scalars α, ca ∈C, taking the commutator with CH,w gives
m
X
a=1
caMa = i
h
CH,w,
m
X
a=1
caHa
i
= i
CH,w, −αId
 = 0,
and hence Pm
a=1 ca iℓ(Ma) e = 0. Therefore the linear map Id 7→0, Ha 7→iℓ(Ma)e is well-defined
on span{Id, H1, . . . , Hm} and extends to ΦW : Md(C) →Cd.
For this pair (z, W), we have
Da(W) = −ΦW (Ha) = −iℓ(Ma)e and Φz(Ma) −Mau = ℓ(Ma)e, so (14) yields
⟨W, Q2z⟩= i
2
m
X
a=1
wa

−iℓ(Ma)e, ℓ(Ma)e
 = −1
2
m
X
a=1
wa|ℓ(Ma)|2 ≤−1
2wa0 < 0.
(15)
Thus Q2z̸ = 0 while z ∈N (Lean 4 Theorem 1). For any κ ∈R, evaluating Q2 −κQ1 on W + tz
as t →+∞yields ⟨W, (Q2 −κQ1)W⟩+ 2t Re⟨W, Q2z⟩→−∞, proving κcb
BE(LH,w) = −∞.
5


=== PAGE 6 ===
Corollary 3.2 (Unconditional Finiteness of Pauli-Word and Involution Lindbladians). If H2
a = caId
for every a = 1, . . . , m (in particular, for any multi-qubit Pauli-word Lindbladian with arbitrary
positive weights wa > 0), then CH,w = (P
a waca)Id, so [CH,w, Ha] = 0 ∈S2(H) and κcb
BE(LH,w) >
−∞unconditionally.
Corollary 3.3 (Generic Two-Jump Collapse in d ≥3). For m = 2, dimC S2({H1, H2}) ≤7
(spanned by Id, H1, H2, H2
1, H2
2, H1H2, H2H1). Consequently, whenever d ≥3 (d2 ≥9 > 7), S2(H)
is a proper subspace of Md(C) of codimension at least d2 −7 ≥2, and for generic Hermitian pairs
(H1, H2) one has [w1H2
1 + w2H2
2, H1] = w2[H2
2, H1] /∈S2(H), forcing κcb
BE = −∞.
Corollary 3.4 (Cartan-Free Lie Representation Classification). Let π : g →Md(C) be an irreducible
representation of a compact semisimple Lie algebra g = h ⊕m whose isotropic quadratic Casimir
Ciso = Croot + CCartan = cπId is scalar (automatic whenever g is simple, as well as for the vector
representation of so(4) ∼= su(2) ⊕su(2)), where {Ti}r
i=1 is an orthonormal Hermitian basis of the
Cartan subalgebra h and {Hα}α∈Φ denotes an orthonormal Hermitian basis of the root subspace m
(two Hermitian generators per positive root). Then the Cartan-free (sub-Riemannian) Lindbladian
Lπ,root satisfies
κcb
BE(Lπ,root) > −∞⇐⇒
CCartan, Hα
 ∈S2({Hβ}β∈Φ)
∀α ∈Φ.
(16)
In particular:
(a) All so(N) vector representations (N ≥4) survive: writing Aab = Eab −Eba and Hab =
i
√
2Aab
(Tr(H2
ab) = 1) with standard Cartan pairs (0, 1), (2, 3), . . . , (2r −2, 2r −1) (r = ⌊N/2⌋), one
has H2
2p,2p+1 = 1
2(E2p,2p + E2p+1,2p+1). For even N = 2r ≥4, CCartan = 1
2IN is scalar, so
[CCartan, Hab] = 0 ∈Sroot
2
immediately. For odd N = 2r +1 ≥5, CCartan = 1
2(IN −EN−1,N−1),
so [CCartan, Aab] = 0 whenever a, b < N −1, whereas for any root (a, N −1) with Cartan
partner a′, choosing any index c /∈{a, a′, N −1} (which exists if and only if N ≥5) yields
CCartan, Aa,N−1
 = −1
2
EN−1,N−1, Aa,N−1
 = 1
2
Aa,c, Ac,N−1
	 ∈Sroot
2
,
since neither (a, c) nor (c, N −1) is a Cartan pair (verified entrywise on all 25 entries of M5
in Lean 4 Theorem 2: [E44, A04] = −{A02, A24}).
(b) Certified surviving irreps (Table 2): su(N) fundamental (N ≥2, Theorem 4.1), su(4) Λ2(C4),
so(N) vector (N ≥4), so(8) triality 8v, 8s, 8c, and exceptional g2 fundamental 7 (dim Sroot
2
=
42 < 49, yet [Croot, Hα] ∈Sroot
2
).
(c) Certified collapsing irreps: su(2) spin j = 1 (and all j ≥1 by [10]), su(3) Sym2(C3) = 6, and
su(3) adjoint 8 all violate [CCartan, Hα] ∈Sroot
2
and collapse to −∞.
4
Exact All-(N, λ) Fundamental su(N) Cartan–Berger Curvature
Law
Consider the fundamental representation of su(N) (N ≥2) on CN with orthonormal basis {Ta}
satisfying Tr(TaTb) = 1
2δab, where the N(N −1) off-diagonal root generators carry weight 1 and
the N −1 diagonal Cartan generators carry weight λ ≥0:
Lfund
su(N),λ(X) := −
X
α∈Φ
Tα, [Tα, X]
 −λ
N−1
X
k=1
T Cartan
k
, [T Cartan
k
, X]
.
(17)
Note that PN−1
k=1 (T Cartan
k
⊗T Cartan
k
) = 1
2
PN
a=1 Eaa ⊗Eaa −1
2N IN ⊗IN, so Lfund
su(N),λ is invariant under
the maximal torus U(1)N and the Weyl group SN acting by coordinate permutations.
6


=== PAGE 7 ===
Table 2: Exact degree-2 commutator-closure classification (Theorem 3.1) certified over Q(i) in
Suite 1 (and Suite 3c for so(8)) of verify_zero_float.py. Note that dim S2(H) < d2 does not
preclude finiteness.
System / Irrep (H, w)
d
dim S2/d2
[CH,w, Ha] ∈S2?
κcb
BE
2-qubit Pauli (X⊗I, Z⊗X, Y ⊗Z; w = (1, 2, 3))
4
7/16
Yes (C = 6I4)
Finite (cert.)
su(3) fundamental (6 roots, Cartan-free)
3
9/9
Yes
7/6 (exact)
su(3) CP2 horizontal (4 roots)
3
9/9
Yes
Finite (cert.)
su(4) Λ2(C4) (12 roots, Cartan-free)
6
36/36
Yes
Finite (cert.)
so(4) vector (4 roots, Cartan-free)
4
11/16
Yes
1 (full 642 cert.)
so(5) vector (8 roots, Cartan-free)
5
25/25
Yes
Finite (cert.)
so(8) triality 8v, 8s, 8c (24 roots, Cartan-free)
8
64/64
Yes
3/2 (full 5122 cert.)
Exceptional g2 fund. 7 (12 roots, over Q)
7
42/49
Yes
Finite (cert.)
2-jump non-Lie (diag(1, 0, −1), tridiagonal H2)
3
7/9
No
−∞
3-jump linearly dep. (H3 = H1 + 2H2, w = (1, 2, 3))
3
7/9
No
−∞
su(3) broken 2-root ({E01 + E10, E12 + E21})
3
7/9
No
−∞
su(2) spin-1 ({Jx, Jy}, Cartan-free)
3
7/9
No
−∞
su(3) Sym2(C3) = 6 (6 roots, Cartan-free)
6
30/36
No
−∞
su(3) adjoint 8 (6 roots, Cartan-free)
8
30/64
No
−∞
Theorem 4.1 (Exact All-(N, λ) Fundamental su(N) Cartan–Berger Law). For every N ≥2 and
every λ ≥0, the complete Bakry–Émery curvature κcb
BE(Lfund
su(N),λ) equals the exact real root κ−(N, λ)
of the universal polynomial
PN,λ(κ) := 4Nλ κ2 −
2(N + 2)λ2 + 6N2λ + 2N(N −1)
κ
+
(N + 2)2λ2 + 2N(N −1)(N + 2)λ + (N −1)(N2 −2N + 4)
 = 0,
(18)
namely the unique root κ−(N, 0) = N2−2N+4
2N
when λ = 0 (where PN,0 degenerates to degree 1) and
the smaller of the two real roots when λ > 0. Moreover, for every N ≥2 and λ > 0:
(a) Universal strict enclosure: N
2 −1 + 2
N < κ−(N, λ) < N+2
2 , strictly increasing from κ−(N, 0) =
N2−2N+4
2N
to limλ→∞κ−(N, λ) = N+2
2 .
(b) Exact specializations:
• λ = 0 (Cartan-free): κ−(N, 0) = N2−2N+4
2N
;
• λ = 1 (isotropic): PN,1(κ) = (2κ −3N)(2Nκ −(N2 + 2)), giving κ−(N, 1) = N2+2
2N ;
• N = 2 (Berger qubit): P2,λ(κ) = 4
2λκ2 −(2λ2 + 6λ + 1)κ + (2λ + 1)2 (recovering [10]);
• N = 4, λ = 2 (resolving Open Problem 3 of [10]): P4,2(κ) = 4(8κ2 −66κ + 117), yielding
κ−(4, 2) = 33−3
√
17
8
≈2.5788354;
• N = 3, λ = 2: P3,2(κ) = 2(2κ −9)(6κ −13), yielding the rational root κ−(3, 2) = 13
6 .
Proof. Under U(1)N, the N3 basis vectors Eab ⊗ec ∈MN(C) ⊗CN carry weights ea −eb + ec,
partitioning the space into four orthogonal weight-orbit types under SN (exact block diagonalization
of both Q1 and Q2):
(a) Triple-distinct weights ea −eb + ec (a, b, c distinct, N ≥3): Each of the
N
2
(N −2) distinct
weights spans a 2-dimensional weight space span{Eab ⊗ec, Ecb ⊗ea} (total dimension N(N −
1)(N −2)). Direct expansion gives Γ(Eab, Ecb) = 0 identically as a matrix for distinct a, b, c
(and since −L(Exy) = (N −1 + λ)Exy, also Γ(L(Eab), Ecb) = Γ(Eab, L(Ecb)) = 0), so both Q1
and Q2 are diagonal on this 2-dimensional space with identical eigenvalue κ(a) = 2λ + 3N−4
2
(total dimension check: N(N −1)(N −2) + N(N −1) + N(2N −1) = N3).
(b) Doubled weights 2ea −eb (a̸ = b): 1-dimensional sector with exact eigenvalue κ(b) = 2λ + 3N−4
2
.
7


=== PAGE 8 ===
(c) Fundamental-weight SN−1-nontrivial subspace at weight ea: For fixed a, the 2N −1 basis
vectors {Eaa ⊗ea} ∪{Eaj ⊗ej, Ejj ⊗ea}j̸=a decompose under SN−1 (permuting j̸ = a) into
(N −2) isomorphic 2-dimensional standard-representation blocks plus a 3-dimensional SN−1-
invariant block. Each 2-dimensional standard block has exact generalized eigenvalues 3N
2
and 3λ2+2(N−1)λ+(N−1)
2λ
for λ > 0; as λ →0+ the second eigenvalue diverges to +∞(the
corresponding eigenvector enters ker Q1 with strictly positive Q2), leaving 3N
2 as the unique
finite eigenvalue at λ = 0 (see Appendix A).
(d) Fundamental-weight SN−1-invariant subspace at weight ea: Inside the 3-dimensional SN−1-
invariant span, IN⊗ea = Eaa⊗ea+P
j̸=a Ejj⊗ea lies in ker(Q1)∩ker(Q2). In the complementary
2-dimensional basis b1 := (N −1)Eaa ⊗ea −P
j̸=a Ejj ⊗ea and b2 := P
j̸=a Eaj ⊗ej, direct
evaluation (derived explicitly for all N ≥2 in Appendix A and verified entry-by-entry for
N = 2, . . . , 6 in Suite 2b) gives 4(Q(d)
2
−κQ(d)
1 ) = (N −1)( m11 m12
m12 m22 ), where
m11 = N2(N + 2) −2κN2,
m12 = N2(N −1) −2κN(N −1),
m22 = (N −1)(N2 −2N + 2) + 2N(N −1)λ + (N + 2)λ2 −2κ
(N −1)2 + Nλ
.
Expanding m11m22−m2
12 gives identically N2PN,λ(κ) (machine-checked for all N, λ, κ in Lean 4
Theorem 3). At λ = 0, z0 = (N −1)b1 −Nb2 ∈ker(Q(d)
1 ) satisfies Q(d)
2 (z0) > 0, so the unique
finite generalized eigenvalue is the linear root κ−(N, 0) = N2−2N+4
2N
.
Evaluating the homogeneous polynomial q2PN,λ(p/q) at the two endpoints yields two remarkable
all-parameter factorizations (Lean 4 Theorem 4):
4 PN,λ
N + 2
2

= −16(N −1)2 < 0,
(19)
4N2 PN,λ
 
N2 −2N + 4
2N
!
= 16N(N −1)(N + 2)λ(λ + N −2) > 0
(∀N ≥2, λ > 0).
(20)
Because the leading coefficient 4Nλ > 0, (19)–(20) prove strict positivity of the discriminant and
strict enclosure N
2 −1 + 2
N < κ−(N, λ) < N+2
2
< κ+(N, λ) for all N ≥2, λ > 0, while m11(κ) =
N2(N + 2 −2κ) > 0 at κ = κ−(N, λ) certifies positive semidefiniteness of Q(d)
2
−κ−(N, λ)Q(d)
1 .
Finally, for all N ≥3 and λ > 0, the upper bound N+2
2
lies strictly below every other sector
eigenvalue (Lean 4 Theorem 6):
•
N+2
2
< 2λ + 3N−4
2
⇐⇒4λ + 2N −6 > 0,
•
N+2
2
< 3N
2
⇐⇒N > 1,
•
N+2
2
< 3λ2+2(N−1)λ+(N−1)
2λ
⇐⇒12
3λ2+(N−4)λ+(N−1)
 = (6λ−1)2+23+12(N−3)(λ+1) >
0.
For N = 2, Sectors (a) and (c) are absent while Sector (b) gives κ(b) = 2λ + 1. When λ ≥1,
κ−(2, λ) < 2 < 2λ + 1 by (19); when 0 < λ < 1, direct substitution gives P2,λ(2λ + 1) =
8λ(2λ + 1)(λ −1) < 0, which together with P2,λ(1) > 0 implies κ−(2, λ) < 2λ + 1 < κ+(2, λ) (with
equality κ−(2, 0) = 1 = 2 · 0 + 1 at λ = 0). Thus Sector (d) is globally minimizing for all N ≥2
and λ ≥0. For strict monotonicity in λ > 0, eliminating the 4Nλκ2 term between λ ∂λPN,λ(κ) and
PN,λ(κ) yields the exact identity (Lean 4 Theorem 13)
λ ∂λPN,λ(κ) −PN,λ(κ) = (N + 2)λ2N + 2 −2κ
 + (N −1)
2Nκ −(N2 −2N + 4)
.
At κ = κ−(N, λ), we have PN,λ(κ−) = 0 and N2−2N+4
2N
< κ−<
N+2
2 , so both terms on the
right are strictly positive and hence ∂λPN,λ(κ−) > 0. Since ∂κPN,λ(κ−) = 4Nλ(κ−−κ+) < 0,
implicit differentiation gives ∂λκ−(N, λ) = −∂λPN,λ(κ−)/∂κPN,λ(κ−) > 0. Finally, decomposing
PN,λ(κ) in powers of λ yields the λ2-coefficient (N + 2)(N + 2 −2κ) (Lean 4 Theorem 7), proving
limλ→∞κ−(N, λ) = N+2
2 .
8


=== PAGE 9 ===
0
1
2
3
4
5
6
Cartan weight ¸ ¸ 0 (roots weight 1)
0.0
0.5
1.0
1.5
2.0
2.5
3.0
3.5
4.0
Complete Bakry–Émery curvature ∙cb
BE
(N = 4; ¸ = 2)
33 ¡ 3
p
17
8
¼ 2:579
isotropic ¸ = 1
(a) Exact All-(N; ¸) 𝔰𝔲(N) Fundamental Cartan–Berger Law
𝔰𝔲(2) fund.
𝔰𝔲(3) fund.
𝔰𝔲(4) fund.
𝔰𝔲(5) fund.
𝔰𝔲(6) fund.
SU(4) Milnor ¸min (Ricg)
0.0
0.2
0.4
0.6
0.8
1.0
1.2
Degree-2 operator span ratio dim S2(H)=d 2
𝔰𝔲(3) fund (6r)
𝔰𝔲(4) ¤2 (12r)
𝔤2 fund 7 (12r)
𝔰𝔬(4) vec (4r)
2-qubit Pauli (3j)
𝔰𝔲(3) Sym2 (6r)
𝔰𝔲(2) j = 1 (2r)
2-jump non-Lie (d = 3)
𝔰𝔲(3) adj 8 (6r)
9/9 (FINITE)
36/36 (FINITE)
42/49 (FINITE)
11/16 (FINITE)
7/16 (FINITE)
30/36 (¡1)
7/9 (¡1)
7/9 (¡1)
30/64 (¡1)
(b) Degree-2 Closure Criterion: [CH; w; Ha] 2 S2(H)
Figure 1: (a) Exact all-(N, λ) fundamental su(N) Cartan–Berger complete Bakry–Émery curvature
κ−(N, λ) (Theorem 4.1) for N = 2, . . . , 6, highlighting (N = 4, λ = 2) 7→33−3
√
17
8
(Cycle 14 Open
Problem 3) and the large quantum excess above SU(4) classical Milnor curvature. (b) Universal
degree-2 commutator-closure landscape (Theorem 3.1): finite curvature (green) versus −∞collapse
(red) plotted against dim S2(H)/d2.
5
Exact All-N O(N)-Equivariant so(N) Vector Three-Level Spec-
trum and D4 Triality
For N ≥3, let {Hab}1≤a<b≤N be the standard orthonormal Hermitian basis of the vector rep-
resentation of so(N) on CN, Hab =
i
√
2(Eab −Eba), normalized by Tr(H2
ab) = 1 (equivalently
H′
ab = i(Eab −Eba) with weights wab = 1
2). With this normalization, the bi-invariant Casimir on
CN is P
a<b H2
ab = N−1
2 IN, the bi-invariant Milnor Ricci curvature of SO(N) is Ricbi-inv = N−2
4 ,
and the isotropic Lindbladian acts on MN(C) by the remarkably simple closed formula
−Lvec
so(N)(X) = (N −1)X −(Tr X)IN + XT ,
(21)
with eigenvalues 0 on CIN, N on Sym2
0(CN), and N −2 on Λ2(CN).
Theorem 5.1 (Exact All-N so(N) Vector Three-Level Law). For every N ≥3, under the diagonal
action of O(N) on MN(C) ⊗CN ∼= (CIN ⊕Sym2
0(CN) ⊕Λ2(CN)) ⊗V1, the complete Bakry–Émery
forms (Q1, Q2) block-diagonalize orthogonally into five isotypic components:
(i) CIN ⊗V1 ⊆ker(Q1) ∩ker(Q2) (trivial nullspace);
(ii) Sym3
0(CN) ⊆ker(Q1) with Q2|Sym3
0 = N−2
4 I > 0 (explicitly, on the unnormalized representative
ZSym3
0 = P
π∈S3 Eπ(0),π(1) ⊗eπ(2) of squared norm 6, Q1 = 0 and Q2 = 3(N−2)
2
> 0, yielding no
finite eigenvalue);
(iii) Λ3(CN) (1-dimensional multiplicity; on ZΛ3 = P
π∈S3 sgn(π)Eπ(0),π(1) ⊗eπ(2) of squared norm
6): Q1 = 6, Q2 = 15N−42
2
, yielding the exact level
κΛ3(N) = 5N −14
4
;
(iv) Hook V(2,1) (2×2 multiplicity block in the explicit basis ZhS = (E01+E10)⊗e2−(E02+E20)⊗e1
and ZhA = (E01 −E10) ⊗e2 −(E02 −E20) ⊗e1 −2(E12 −E21) ⊗e0):
Q(H)
1
=
 
3
3
3
3
!
,
Q(H)
2
=
 
4N + 1
3(N −1)
3(N −1)
6N −15
!
,
9


=== PAGE 10 ===
yielding the unique finite generalized eigenvalue
κHook(N) = 5N2 −12N −8
4(N −2)
;
(v) Vector V1 (2 × 2 multiplicity block in the explicit basis ZvS = PN−1
j=0 (E0j + Ej0) ⊗ej and
ZvA = PN−1
j=0 (E0j −Ej0) ⊗ej, modulo CIN ⊗e0):
Q(V1)
1
= N −1
2
 
(N + 2)2
(N + 2)(N −2)
(N + 2)(N −2)
(N −2)2
!
,
Q(V1)
2
= N −1
4
 
(N + 2)(N2 + 3N + 6)
(N −2)(N −1)(N + 2)
(N −2)(N −1)(N + 2)
(N −2)(N2 −5N + 10)
!
,
yielding the unique finite generalized eigenvalue
κV1(N) = N2 −2N + 16
4N
.
Consequently, κcb
BE(Lvec
so(N)) = min
κΛ3(N), κHook(N), κV1(N)
	 exhibits a sharp double phase cross-
ing:
κcb
BE(Lvec
so(N)) =















1
4,
N = 3
(κΛ3 = κHook = 1
4 < 19
12 = κV1),
3
2,
N = 4
(κV1 = κΛ3 = 3
2 < 3 = κHook),
N2 −2N + 16
4N
,
N ≥5
(κV1 < κΛ3 < κHook),
(22)
strictly exceeding the bi-invariant Milnor curvature N−2
4
by the exact quantum excess
4
N for all
N ≥4.
Proof. By classical invariant theory of O(N) (N ≥3), Sym2
0(CN) ⊗V1 ∼= Sym3
0 ⊕V(2,1) ⊕V1 and
Λ2(CN) ⊗V1 ∼= Λ3 ⊕V(2,1) ⊕V1 (where at N = 3, Λ3(C3) ∼= det is the 1-dimensional alternating
pseudotensor sector, satisfying the same formula 5·3−14
4
= 1
4). Since Lvec
so(N) commutes with the
O(N) action, (Q1, Q2) decomposes orthogonally into the five stated blocks. Computing Q1, Q2
on the explicit coordinate representatives above yields the stated all-N Gram matrices (derived
analytically for all N ≥3 in Appendix A and verified entry-by-entry over Q for N = 3, . . . , 6
in Suite 3b of verify_zero_float.py). Remarkably, both 2 × 2 blocks collapse to exact rank-1
positive-semidefinite squares for all N ≥3 (machine-checked in Lean 4 Theorems 8 and 9):
4(N −2)
Q(H)
2
−κHook(N)Q(H)
1
 =
 
N + 4
−3(N −4)
! 
N + 4
−3(N −4)

⪰0,
(23)
4N · 4
Q(V1)
2
−κV1(N)Q(V1)
1
 = 2(N −1)(N −2)(N + 2)
 
N + 4
N −4
! 
N + 4
N −4

⪰0,
(24)
attained by z(H)
∗
= 3(N −4)ZhS + (N + 4)ZhA (exact Q1-norm 48(N −2)2 > 0) and z(V1)
∗
=
−(N −4)ZvS + (N + 4)ZvA (exact Q1-norm 8(N −1)N2 > 0). Comparing the three rational levels
gives
NκΛ3(N) −NκV1(N) = (N −4)(N + 1),
4(N −2)
κHook(N) −κΛ3(N)
 = 12(N −3),
proving the exact double crossing (22) (Lean 4 Theorem 10) and the exact Milnor excess N2−2N+16
4N
−
N−2
4
= 4
N for all N ≥4 (Lean 4 Theorem 12).
10


=== PAGE 11 ===
3
4
5
6
7
8
9
10
11
12
Dimension N of 𝔰𝔬(N) vector representation
0
1
2
3
4
5
6
Generalized eigenvalue / curvature
N = 3: 1
4
(¤3 = Hook)
N = 4 crossing: 3
2
(V1 = ¤3 < 3)
D4 triality (N = 8)
8v ≅8s ≅8c : ∙= 2
(a) Exact All-N 𝔰𝔬(N) 3-Level Spectrum & Phase Crossing
Vector V1: N 2 ¡ 2N + 16
4N
¤3: 5N ¡ 14
4
Hook V(2; 1): 5N 2 ¡ 12N ¡ 8
4(N ¡ 2)
Bi-inv. Milnor: N ¡ 2
4
Exact ∙cb
BE(𝔰𝔬(N) vec)
0
1
2
3
4
5
Cartan weight ¸ on T 2 ↪SU(3) ! SU(3)=T 2
−0.5
0.0
0.5
1.0
1.5
2.0
2.5
Complete curvature ∙cb
BE / Milnor Ricg
Bi-inv. cusp (¸ = 1;
3
4)
Zero-triality 10 = (3; 0)
still exceeds Milnor ( 9
10 > 3
4)
8 ! ¡ 1 at ¸ = 0
(b) SU(3) Flag Fibration: Adjoint Saturation vs Quantum Excess
Ricg < 0 (¸ < 2=5)
8 = (1; 1) adj. = Milnor min(5
4 ¡ 1
2¸; 3
4¸)
3 = (1; 0) fund. (Theorem 4.1)
6 = Sym2 & 10 = Sym3 (¸ = 1: 9
10 > 3
4)
6 certified LB (¸ = 2: ¸ 1
2 > 3
8)
Figure 2: (a) Exact all-N O(N)-equivariant three-level spectrum of Lvec
so(N) (Theorem 5.1), showing
the double phase crossing at N = 3 (1
4) and N = 4 (3
2), asymptotic Milnor excess
4
N , and D4
triality at N = 8 (κ = 2). (b) SU(3) Torus–Berger flag fibration T 2 ,→SU(3) →SU(3)/T 2: exact
Milnor saturation by the adjoint 8 = (1, 1) across all λ > 0 (Theorem 6.2) versus strict quantum
excess for 3, 6, and zero-triality 10 = Sym3(C3) ( 9
10 > 3
4).
Corollary 5.2 (D4 = so(8) Triality Invariance). The outer automorphism group Out(Spin(8)) ∼= S3
permutes 8v, 8s, and 8c while preserving the Killing form and the Cartan subalgebra. Consequently,
all three 8-dimensional irreps of D4 = so(8) share the identical exact complete Bakry–Émery
curvatures
κcb
BE
L8v,iso
 = κcb
BE
L8s,iso
 = κcb
BE
L8c,iso
 = 2,
κcb
BE
L8v,subR
 = κcb
BE
L8s,subR
 = κcb
BE
L8c,subR
 = 3
2,
with exact bi-invariant Milnor excess 2 −3
2 = 1
2. Here κiso = 2 follows from Theorem 5.1 at N = 8,
while κsubR = 3
2 is certified on the full 512-dimensional space V8 over Q(i) in Suite 3c via exact
U(1)4 weight-sector PSD verification across all 96 sectors (maximum block dimension 21) together
with an exact attaining nullvector, and the Q(i) Lie-algebra isomorphism across 8v, 8s, 8c is verified
via octonionic Spin(8) Clifford matrices.
6
Torus–Berger Flag-Fibration Milnor Law, Constructive Adjoint
Saturation, and Non-Adjoint Quantum Excess
We now turn to the canonical higher-rank generalization of the Berger sphere S1 ,→SU(2) →CP1:
the torus flag fibration T N−1 ,→SU(N) →SU(N)/T N−1, equipped with the left-invariant metric
gλ whose orthonormal frame is eα = Tα (for the N(N −1) roots) and ek =
√
λ T Cartan
k
(for the
N −1 Cartan directions, λ > 0), normalized by Trfund(TaTb) = 1
2δab.
Theorem 6.1 (Exact All-N Torus–Berger Flag-Fibration Milnor Curvature). For every N ≥2
and λ > 0, the Ricci tensor of (SU(N), gλ) is diagonal in the orthonormal basis {eα, ek} with exact
eigenvalues
Ricgλ(eCartan
k
) = N
4λ
(mult. N −1),
Ricgλ(eroot
α
) = N + 2
4
−1
2λ
(mult. N(N −1)).
(25)
In particular, Ricgλ > 0 if and only if λ >
2
N+2; the two branches cross uniquely at the bi-invariant
metric λ = 1 (Ric = N
4 ); and λmin(Ricgλ) = Ricroot(λ) for 0 < λ ≤1 versus RicCartan(λ) for λ ≥1
(Lean 4 Theorem 11).
11


=== PAGE 12 ===
Proof. For a compact unimodular Lie group with structure constants [ei, ej] = P
l αijlel in an
orthonormal basis {ei} where αijl =
q
wiwj/wl fijl and fijl is totally antisymmetric, Milnor’s
formula [2, Cor. 1.2] reads
Ricg(ek) = 1
4
X
i,j
α2
ijk −1
2
X
i,j
α2
kij −1
2
X
i,j
αkijαkji.
(26)
In su(N) with Trfund(TaTb) =
1
2δab, the bi-invariant Casimir of the adjoint representation is
P
i,j f2
ijk = N for every k.
• Cartan direction k (wk = λ): Since [h, h] = 0, every nonzero fijk has both i, j roots (wi = wj = 1).
Thus α2
ijk = λ−1f2
ijk, α2
kij = λf2
kij, and αkijαkji = −λf2
kij.
Substituting into (26) yields
Ricgλ(ek) = 1
4
N
λ −1
2Nλ + 1
2Nλ = N
4λ.
• Root direction k = α (wα = 1): For a fixed root α = ep−eq, the pairs (i, j) with fαij̸ = 0 partition
into: (i) Cartan–root pairs (contributing P
i∈h,j∈Φ f2
αij = 1, and symmetrically P
i∈Φ,j∈h f2
αij = 1,
total weight 2 in P
i,j f2
αij = N), and (ii) pure root–root pairs (total weight N −2). For root–root
pairs all weights equal 1, contributing 1
4(N −2). For Cartan–root pairs, α2
ijα sums to 2λ, α2
αij
sums to λ + λ−1, and ααijααji sums to −2, contributing 1
4(2λ) −1
2(λ + λ−1) −1
2(−2) = 1 −1
2λ.
Adding the two contributions gives Ricgλ(eα) = N−2
4
+ 1 −1
2λ = N+2
4
−1
2λ.
A central question raised by [10] is which representations saturate the Quantum Milnor Law
κcb
BE(Lπ,w) ≥λmin(Ricg) versus exhibiting strict quantum excess. We resolve this constructively
with a general algebraic saturation theorem valid for arbitrary diagonal metrics w1, . . . , wm > 0:
Theorem 6.2 (Constructive Bochner–Levi-Civita Milnor Saturation). Let G be a compact semisim-
ple Lie group of dimension m = dim g with a Killing-orthonormal basis {Ta}m
a=1 ([Ta, Tb] =
i Pm
c=1 fabcTc, fabc real totally antisymmetric), let w = (w1, . . . , wm) ∈(0, ∞)m be any diagonal
metric weights defining the left-invariant metric g with orthonormal frame ea := √wa Ta, and
let (π, Cd) be a d-dimensional unitary irreducible representation with Ha := π(Ta) and quadratic
Casimir Pm
a=1 H2
a = CπId. Suppose that:
(i) the set {Id, Ha, 1
2{Ha, Hb} : 1 ≤a ≤b ≤m} has Pm
a=1 H2
a −CπId = 0 as its unique linear
relation (i.e. dim span{Id, Ha, 1
2{Ha, Hb}} = m +
m+1
2
), and
(ii) for a direction k ∈{1, . . . , m} minimizing Ricg(ek), there exists a unit vector u ∈ker(Hk) ⊂Cd.
Then there exists Z(k) ∈Md(C) ⊗Cd whose linear map ΦZ(k) : Md(C) →Cd satisfies
ΦZ(k)(Id) = 0,
ΦZ(k)(Ha) = δa,k u,
(27)
ΦZ(k)
1
2{Ha, Hb}

=
δb,kHa + δa,kHb
u + i
2
wk(wb −wa)
wawb
fabk u
(1 ≤a ≤b ≤m),
(28)
and this witness attains Q1(Z(k)) = wk > 0 and Q2(Z(k)) = wk Ricg(ek). Combined with the
Quantum Milnor Law [10], this proves exact saturation for every diagonal metric w ∈(0, ∞)m:
κcb
BE
Lπ,w
 = λmin
Ricg
.
(29)
Proof. By assumption (i), a linear map ΦZ(k) : Md(C) →Cd satisfying (27)–(28) exists if and only
if the prescribed right-hand sides vanish on the single linear relation Pm
a=1 H2
a −CπId = 0. Setting
a = b in (28), the antisymmetric term faak vanishes identically, leaving
m
X
a=1
ΦZ(k)(H2
a) −CπΦZ(k)(Id) = 2Hku −0 = 0
precisely because u ∈ker(Hk). Thus Z(k) exists. Now evaluate Q1 and Q2 on Z(k) explicitly via
(5)–(9):
12


=== PAGE 13 ===
1. First-order form: Da(Z(k)) = HaΦ(I) −Φ(Ha) = −δa,ku, so ⟨Z(k), Q1Z(k)⟩= wk∥u∥2 = wk.
2. Hessian sum: Writing HbHa = 1
2{Ha, Hb} −i
2
P
c fabcHc in (6) and substituting (27)–(28), the
matrix terms (δbkHa + δakHb)u cancel identically, leaving the pure scalar multiple of u:
Hab(Z(k)) = i
2
wk(wb −wa)
wawb
−1

fabk u.
Summing wawb∥Hab(Z(k))∥2 over all a, b ∈{1, . . . , m} (using fabk = −fbak and total antisym-
metry) yields
m
X
a,b=1
wawb∥Hab(Z(k))∥2 = 1
4
X
a,b
 
wawb + w2
k(wb −wa)2
wawb
−2wk(wb −wa)
!
f2
abk
= 1
4
X
a,b
wawbf2
abk + w2
k
2
X
a,b
wb
wa
f2
abk −w2
k
2
X
a,b
f2
abk,
(30)
where the third term in the first line vanishes by (a ↔b) antisymmetry of (wb −wa)f2
abk.
3. Commutator-curvature term: Since Da(Z(k)) = −δa,ku, only a = k enters Re P
a wa⟨Da, eCa⟩.
Evaluating (7) at a = k:
• [Hb, Hk]Φ(I) = 0 and Φ([Hb, Hk]) = i P
c fbkcΦ(Hc) = ifbkku = 0;
• −2[Hb, Hk]Db(Z(k)) = 2δbk[Hk, Hk]u = 0;
• {Hb, [Hb, Hk]} = i P
c fbkc{Hb, Hc}, so applying (28) (with fbkc = −fbck and fbck · δck = 0,
fbck · δbk = 0) annihilates all matrix terms (δckHb + δbkHc)u and gives
eCk(Z(k)) = −
m
X
b=1
wbΦZ(k)
{Hb, [Hb, Hk]}

=
m
X
b,c=1
wbfbkc
wk(wc −wb)
wbwc
fbck u = wk
m
X
b,c=1
wb
wc
−1

f2
bck u.
Therefore,
Re wk⟨Dk(Z(k)), eCk(Z(k))⟩= −w2
k
m
X
a,b=1
wb
wa
f2
abk + w2
k
m
X
a,b=1
f2
abk.
(31)
4. Exact Milnor cancellation: Adding (30) and (31) yields
⟨Z(k), Q2Z(k)⟩= 1
4
X
a,b
wawbf2
abk −w2
k
2
X
a,b
wb
wa
f2
abk + w2
k
2
X
a,b
f2
abk = wk Ricg(ek),
matching Milnor’s formula (26) identically (since α2
abk = wawb
wk f2
abk, α2
kab = wkwa
wb f2
abk, and
αkabαkba = −wkf2
abk).
Hence κcb
BE(Lπ,w) ≤Q2(Z(k))/Q1(Z(k)) = Ricg(ek) = λmin(Ricg), which together with the universal
lower bound κcb
BE(Lπ,w) ≥λmin(Ricg) of [10] establishes (29).
Corollary 6.3 (Adjoint Saturation vs. Non-Adjoint Excess on SU(3)).
(a) Adjoint saturation: In ad(su(N)), every Hk = ad(Tk) automatically satisfies Hkek = 0 (since
[Tk, Tk] = 0). Exact Q(i) rank and witness checks in Suite 4b certify condition (i) and (29) on
ad(su(2)) (rank 9/10) and ad(su(3)) (rank 44/45) for Torus–Berger and asymmetric diagonal
weights (e.g. wa = 1 + a/5, matching 2021119
1108800 and 1241
1400 identically). In particular, on SU(3) we
obtain κcb
BE(L8,λ) = min(5
4 −1
2λ, 3
4λ) for all λ > 0, collapsing to −∞at λ = 0 by Theorem 3.1.
13


=== PAGE 14 ===
(b) Non-adjoint excess and refutation of the naive center/triality hypothesis: On SU(3), every
fundamental 3 = (1, 0) has strict excess κ−(3, λ) > 7
6 > 3
4 ≥λmin(Ricgλ) for all λ > 0 (all-N
Lean 4 Theorem 12: 2(N2 −2N + 4) −N2 = (N −2)2 + 4 ≥4). Moreover, Suite 5 of
verify_zero_float.py certifies over Q(i) (with full U(1)2-sector PSD and explicit exact
attaining nullvectors v ∈ker(M2 −9
10M1) satisfying v†M1v > 0) that both Sym2(C3) = 6
(κiso =
9
10 >
3
4; κλ=2 ≥
1
2 >
3
8; κλ=10 ≥
1
10 >
3
40) and the zero-triality representation
Sym3(C3) = 10 (trivial on Z(SU(3)) ∼= Z3, just like 8) satisfy the exact equality κiso(10) =
9
10 > 3
4. Thus quantum excess over Milnor curvature is governed by extra quadratic relations
in S2(π) obstructing (27)–(28), rather than merely by nontrivial central character / triality.
7
Dual Machine Verification and Open Problems
Every algebraic identity and finite-dimensional certificate in this paper is backed by two indepen-
dent verification layers in the companion MIT repository (https://github.com/lluiseriksson/
universal-commutator-closure-ricci):
1. Layer 1 (Lean 4.36.0, Init-only): lean/UniversalCommutatorClosureRicci.lean com-
piles cleanly under lean -DwarningAsError=true with zero Mathlib imports, zero sorry, zero
native_decide, and zero custom axioms, proving 13 all-parameter theorems covering Theo-
rem 3.1 (cross-leak negativity and odd-so(N) commutator closure [E44, A04] = −{A02, A24}),
Theorem 4.1 (Sector (d) determinant, universal bracket, 4 specializations, global dominance,
large-λ expansion, and strict monotonicity), Theorem 5.1 (all-N V1 and Hook rank-1 PSD
squares, double phase crossing, Milnor excess 4/N), and Theorem 6.1 (Milnor regime split and
all-N fundamental excess).
2. Layer 2 (Zero-float Q(i) verification): The script verify/verify_zero_float.py (audited
ZERO_FLOAT_AST_CLEAN, standard library only) executes 5 exact rational suites over Q(i) using
exact Sylvester LDL† PSD certification, exact RREF attaining nullvectors, and exact linear
solvers, producing the deterministic certificate verify/c15_exact_certificate.json with
master digest
master_sha256:
25516ba68bfa3f1a095692edaf226fa8ea2e983eff43ca0248af751991b60e1d
Open Problems.
1. Non-Hermitian / detailed-balance generalization of Theorem 3.1: Extend the universal degree-2
commutator-closure criterion to general GKSL Lindbladians L(X) = i[H, X] + P
a(L∗
aXLa −
1
2{L∗
aLa, X}) with non-Hermitian jump operators La̸ = L∗
a and coherent Hamiltonian drift H.
2. All-rank adjoint S2 injectivity: Determine whether µ : Sym2(ad(g)) →Symdim g(R) has kernel
{0} (unique Casimir relation in S2, triggering Theorem 6.2) for all su(N) (N ≥4) and all
compact simple Lie algebras g, or whether higher-rank symmetric-square syzygies can ever
obstruct exact Milnor saturation on ad(g).
3. Kubo–Ando entropic lifting GEcb
Λ : Determine whether the universal Cartan–Berger law (The-
orem 4.1) and exact 4/N excess on so(N) (Theorem 5.1) persist for the operator-monotone
gradient estimates GEcb
Λ of Carlen–Maas and Wirth–Zhang, directly tightening non-Abelian
CMLSI constants.
A
Explicit All-N Sector Derivations for Theorems 4.1 and 5.1
For complete analytical self-containment across all dimensions N, we record the closed index-
contraction evaluations of the (Q1, Q2) matrix blocks in Theorems 4.1 and 5.1.
14


=== PAGE 15 ===
A.1
All-(N, λ) Fundamental su(N) Weight Sectors (Theorem 4.1)
Using P
α∈Φ Tα⊗Tα = 1
2
P
p̸=q Epq⊗Eqp and PN−1
k=1 T Cartan
k
⊗T Cartan
k
= 1
2
P
p Epp⊗Epp−1
2N IN ⊗IN,
the Lindbladian acts on matrix units Epq by
−Lfund
su(N),λ(Epq) =
(
(N −1 + λ) Epq,
p̸ = q,
N Epp −IN,
p = q.
Likewise, the first carré du champ on single matrix units satisfies, for p̸ = q,
Γ(Epq, Epq) = 1
2IN +
N −2
2
+ λ

Eqq,
and for diagonal projectors Epp, Γ(Epp, Epp) = 1
2(IN −Epp) + N−1
2 Epp (independent of λ since
diagonal matrices commute with all Cartans), while Γ(Epp, Eqq) = −1
2(Epp + Eqq) for p̸ = q.
Evaluating Q1(Z) = P
s1,s2 Γ(Xs1, Xs2)s1s2 and 2Q2(Z) = P
s1,s2(L(Γ(Xs1, Xs2))−Γ(L(Xs1), Xs2)−
Γ(Xs1, L(Xs2)))s1s2 on each orthogonal U(1)N × SN weight orbit yields:
(a) Sector (a) (2D weight space span{Eab ⊗ec, Ecb ⊗ea}, a, b, c distinct) and Sector (b) (Eab ⊗ea,
a̸ = b): In Sector (a), direct expansion shows Γ(Eab, Ecb) = 0 identically as a matrix whenever
a, b, c are distinct (Cartan terms vanish via EbaEcb = 0, and every root term vanishes via
δac = δab = δbc = 0); since −L(Exy) = (N −1+λ)Exy for x̸ = y, both Q1 and Q2 vanish off the
diagonal on span{Eab ⊗ec, Ecb ⊗ea}, splitting it orthogonally into two identical 1-dimensional
eigenspaces. On each basis vector (s ∈{c, a}, s̸ = b), Q1 = Γ(Eab, Eab)ss = 1
2, and since
L(Ebb)ss = +1 (s̸ = b), we obtain
2Q2 =
N −2
2
+ λ

(+1) + 2(N −1 + λ) · 1
2 = 3N −4
2
+ 2λ,
giving κ(a) = κ(b) = Q2/Q1 = 2λ + 3N−4
2
.
(b) Sector (c) (SN−1-standard subspace at weight e0, N ≥3): In the basis c1 = (E11 −E22) ⊗e0
and c2 = E01 ⊗e1 −E02 ⊗e2, the cross-terms vanish identically (Q1(c1, c2) = Q2(c1, c2) = 0
because Γ(E11 −E22, E01) = Γ(E11 −E22, E02) = 0 identically as matrices and both E11 −E22
and E0j are eigenmatrices of L):
• For c1: −L(E11 −E22) = N(E11 −E22), and combining Γ(Epp, Epp) = 1
2IN + N−2
2 Epp with
Γ(E11, E22) = −1
2(E11 + E22) yields Γ(E11 −E22, E11 −E22) = IN + N
2 (E11 + E22). Its
(0, 0)-entry is Q1(c1) = 1, while L(Γ)00 = N
2 (1 + 1) = N, giving 2Q2(c1) = N + 2N · 1 = 3N,
hence κ(c1) = 3N
2 .
• For c2: on E01 ⊗e1 −E02 ⊗e2, the root contributions to Dα(c2) cancel identically on e0
(T01e1 −T02e2 pairs cancel against Φc2(T01), Φc2(T02)), leaving purely the Cartan action
Q1(c2) = λ, while Q2(c2) = 1
2(3λ2 + 2(N −1)λ + (N −1)). Thus κ(c2) = 3λ2+2(N−1)λ+(N−1)
2λ
for λ > 0, and at λ = 0 one has c2 ∈ker(Q1) with Q2(c2) = N−1
2
> 0.
(c) Sector (d) (SN−1-invariant subspace at weight e0): In the basis b1 = (N −1)E00 ⊗e0 −
PN−1
j=1 Ejj ⊗e0 = (NE00 −IN) ⊗e0 and b2 = PN−1
j=1 E0j ⊗ej:
• b1 is diagonal, so Cartans vanish on b1, −L(b1) = Nb1, Γ(b1, b1) = N2
2 (IN + (N −2)E00),
hence Q1(b1, b1) =
N2(N−1)
2
and 2Q2(b1, b1) =
N2
2 (N −2)(1 −N) + 2N · N2(N−1)
2
=
N2(N−1)(N+2)
2
, giving 4Q(d)
1
11 = 2N2(N −1) and 4Q(d)
2
11 = N2(N −1)(N + 2).
• For the cross-term (b1, b2): Cartans vanish on b1, while the root contraction over j ∈
{1, . . . , N −1} yields Q1(b1, b2) = N(N−1)2
2
and Q2(b1, b2) = N2(N−1)2
4
, giving 4Q(d)
1
12 =
2N(N −1)2 and 4Q(d)
2
12 = N2(N −1)2 (verified entry-by-entry in Suite 2b for N = 2, . . . , 6;
since Q(d)
1 , Q(d)
2
are polynomial in N of degree at most 4 vanishing at N = 1, four distinct
N-values uniquely determine every entry for all N ≥2).
15


=== PAGE 16 ===
• For (b2, b2): summing Γ(E0j, E0l)jl over j, l ∈{1, . . . , N −1} yields Q1(b2, b2) = N−1
2 ((N −
1)2 + Nλ) and 4Q(d)
2
22 = (N −1)
(N −1)(N2 −2N + 2) + 2N(N −1)λ + (N + 2)λ2.
A.2
All-N O(N)-Isotypic Contractions for so(N) Vector Representation (Theo-
rem 5.1)
With Hab =
i
√
2(Eab −Eba) (1 ≤a < b ≤N), the quadratic tensor identity P
a<b(Hab)ij(Hab)kl =
1
2(δilδjk −δikδjl) gives −Lvec
so(N)(X) = (N −1)X −(Tr X)IN + XT together with Γ(X, Y ) =
P
a<b[Hab, X]∗[Hab, Y ]. Because every matrix entry of Hab is purely imaginary and every repre-
sentative Z ∈{ZSym3
0, ZΛ3, ZhS, ZhA, ZvS, ZvA} is real with support in at most 3 coordinate indices
(except the O(N −1)-symmetric sums ZvS, ZvA over j = 0, . . . , N −1), all index sums depend
purely polynomially on N of degree at most 1 (for fixed-support tensors Sym3
0, Λ3, V(2,1)) or degree
at most 4 (for V1):
• Sym3
0 (ZSym3
0 = P
π∈S3 Eπ(0),π(1) ⊗eπ(2)): Every Hab is antisymmetric while ZSym3
0 is totally
symmetric, so Dab(ZSym3
0) = 0 identically (Q1 = 0), while Hab,cd(ZSym3
0) receives nonzero
contributions from each of the (N −2) indices outside {0, 1, 2} (linear in N −2), yielding
Q2(ZSym3
0) = 3(N−2)
2
(ratio N−2
4
per unit squared norm).
• Λ3 (ZΛ3 = P
π∈S3 sgn(π)Eπ(0),π(1) ⊗eπ(2)): Each of the 3 pairs in {0, 1, 2} contributes 2 to Q1
(total Q1 = 6, independent of N), while −L(Eab−Eba) = (N −2)(Eab−Eba) yields Q2 = 15N−42
2
,
hence κΛ3 = 5N−14
4
.
• Hook V(2,1) ((ZhS, ZhA)): Both representatives are supported solely on {0, 1, 2}, so Q(H)
1
is
N-independent and Q(H)
2
is affine in N (uniquely determined by its exact values at N = 3, 4
certified in Suite 3b), giving Q(H)
1
= ( 3 3
3 3 ) and Q(H)
2
=
 4N+1 3(N−1)
3(N−1) 6N−15

for all N ≥3.
• Vector V1 ((ZvS, ZvA)): Since ZvS = PN−1
j=0 (E0j + Ej0) ⊗ej and ZvA = PN−1
j=0 (E0j −Ej0) ⊗ej
sum over j ∈{1, . . . , N −1} with identical O(N −1)-symmetric summands, Q(V1)
1
is a polynomial
of degree 3 in N vanishing at N = 1 and Q(V1)
2
is a polynomial of degree 4 in N vanishing
at N = 1; their exact coefficients are uniquely pinned down for all N ≥3 by the polynomial
degree bound together with the exact Q-certifications at N = 3, 4, 5, 6 in Suite 3b (four distinct
N-values uniquely determine every cubic factor in Q(V1)
2
/(N −1)!).
References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer (1985), 177–206.
[2] J. Milnor, Curvatures of left invariant metrics on Lie groups, Adv. Math. 21 (1976), 293–329.
[3] N. Juillet, Geometric inequalities and generalized Ricci bounds in the Heisenberg group, Int.
Math. Res. Not. IMRN 2009 (2009), 2347–2373.
[4] F. Baudoin and N. Garofalo, Curvature-dimension inequalities and Ricci lower bounds for
sub-Riemannian manifolds with transverse symmetries, J. Eur. Math. Soc. (JEMS) 19 (2017),
151–219.
[5] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[6] L. Gao, M. Junge, and N. LaRacuente, Fisher information and logarithmic Sobolev inequality
for matrix-valued functions, Ann. Henri Poincaré 21 (2020), 3409–3478.
16


=== PAGE 17 ===
[7] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups, Commun.
Math. Phys. 387 (2021), 761–791.
[8] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci
curvature bounded below, Adv. Math. 394 (2022), 108129.
[9] M. Wirth and H. Zhang, Curvature-dimension conditions for symmetric quantum Markov
semigroups, Ann. Henri Poincaré 24 (2023), 717–747.
[10] L. Eriksson, Exact Complete Bakry–Émery Curvature of Compact Lie-Algebra Lindbladi-
ans: The Quantum Milnor Law, Spin-Parity Dichotomies, and Closed-Form su(N) Spec-
tra, AIRR Record ARR-2026-7E41QKWH3P83BB30 v1 (2026), https://airr.science/papers/
ARR-2026-7E41QKWH3P83BB30/.
17

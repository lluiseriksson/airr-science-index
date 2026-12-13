# Universal Negative Curvature Jumps, Popa Commuting-Square Protection, and Exact 3/2-Ancilla Amplification for Sums of Quantum Conditional Expectations

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-19FNZZM8CH9RBRVW/](https://airr.science/papers/ARR-2026-19FNZZM8CH9RBRVW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-19FNZZM8CH9RBRVW/ARR-2026-19FNZZM8CH9RBRVW-v1.pdf](https://airr.science/papers/ARR-2026-19FNZZM8CH9RBRVW/ARR-2026-19FNZZM8CH9RBRVW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-19FNZZM8CH9RBRVW` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** entropic Ricci curvature, Bakry-Emery curvature, Carlen-Maas metric, quantum conditional expectations, Popa commuting squares, von Neumann algebras, complete modified logarithmic Sobolev inequality, ancilla amplification, Daleckii-Krein formula, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.07/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202619fnzzm8ch9rbrvw.v1](https://n2t.net/ark:/77985/a1arr202619fnzzm8ch9rbrvw.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Negative Curvature Jumps, Popa Commuting-Square Protection, and Exact 3/2-Ancilla Amplification for Sums of Quantum Conditional Expectations. AIRR.SCIENCE, ARR-2026-19FNZZM8CH9RBRVW (v1). https://airr.science/papers/ARR-2026-19FNZZM8CH9RBRVW/

```bibtex
@article{arr_2026_19fnzzm8ch9rbrvw,
  author  = {Lluis Eriksson},
  title   = {{Universal Negative Curvature Jumps, Popa Commuting-Square Protection, and Exact 3/2-Ancilla Amplification for Sums of Quantum Conditional Expectations}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-19FNZZM8CH9RBRVW (v1)},
  url     = {https://airr.science/papers/ARR-2026-19FNZZM8CH9RBRVW/},
}
```

## Abstract

Every single faithful tracial conditional-expectation Lindbladian L_i = E_i - id has strictly positive complete entropic Ricci curvature kappa_CM^cb(L_i) = kappa_BE^cb(L_i) >= 1/2 (in fact 1/2 + C_cb(E_i) on finite-dimensional algebras). We ask whether positivity survives under convex combinations L_p = p(E_1 - id) + (1-p)(E_2 - id) of two non-commuting conditional expectations, and uncover a sharp operator-algebraic phase transition governed by Popa's commuting-square condition and the maximal reflection ratio R_max(N subset M). First (Popa Commuting-Square Protection), on any tracial von Neumann algebra (M, tau), if E_1 E_2 = E_2 E_1 = E_0 then the cross-interaction operator satisfies C_12(X) = (1/2)(E_0~ + E_1~ + E_2~ + id)(X_perp^* X_perp) >= 0, yielding kappa_BE^cb(L_p) >= min(p kappa_1, (1-p) kappa_2) >= (1/2) min(p, 1-p) > 0, saturated exactly on MUB Cartan pairs, commuting tensor factors M_n tensor I_m and I_n tensor M_m (3/8 for n=m=2, p=1/2), and the normal-subgroup square A_4 = V_4 rtimes C_3 congruent to 2T/{+-1} (5/12). Second (Slow-Mode Master Identity & R_max = 1 vs R_max > 1 Dichotomy), for arbitrary unitarily rotated pairs E_2 = Ad(U_theta) o E_1 o Ad(U_theta^*), we prove the weight-independent slow-mode limit lim_{theta->0^+} Tr(rho Gamma_2(X_theta))/Tr(rho Gamma_1(X_theta)) = (1/2)(1-R)/(1+R) = (1/2 + 1/(1+R)) - 1—an exact universal -1 curvature shift whenever R_max > 1. For d >= 3 Cartan pinchings this forces limsup_{theta->0^+} kappa_BE^sa(L_{p,theta}) <= -(d-2)/(2d) < 0, whereas for d = 2 a self-contained rotated-Pauli Popa reduction proves kappa_BE^cb = kappa_BE^(1) = kappa_BE^sa = lambda_1(p,theta) > 0, and for every pair of order-2 reflections (R_max = 1) on any tracial von Neumann algebra we prove an exact three-square operator SOS identity certifying kappa_BE^cb(L_{1/2}) >= 0 (saturated at 0 by S_3 reflections). Third (Exact 3/2-Ancilla Amplification Breaking -1/2 at d >= 7), for H = J_d - I_d with an entangled ancilla at |Omega_d>, parity and S_{0,1}-equivariant degree-4 polynomial uniqueness yield a universal two-square SOS proving limsup_{theta->0^+} kappa_BE^cb(L_{p,theta}) <= -3(d-2)/(4d) = (3/2)(-(d-2)/(2d)) for all d >= 2 and p in (0,1), hitting -1/2 at d = 6 and strictly breaking below -1/2 for all d >= 7 (tending to -3/4). Fourth (Finite-Angle Unassisted Carlen-Maas Negativity & One-Qubit Collapse), an exact rational Cayley rotation U_{1/20} in SO(3,Q) and zero-float Daleckii-Krein certificate prove unassisted kappa_CM(L_{1/2, U_{1/20}}) < -1/25 < 0 despite positive spectral gap and CMLSI, paired with a self-contained proof of one-qubit ancilla collapse kappa_CM(L tensor id_{M_2}) <= kappa_BE^sa(L). All algebraic reductions and exact matrix certificates are verified by 15 standalone Init-only Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry) and an AST-audited zero-float Python suite (ZERO_FLOAT_AST_CLEAN, cert_1..cert_6, master_sha256: 483f59cef152ab660f72d676edf4814b41910114d0a911a3a753b0198ed22f42). Public MIT repository: https://github.com/lluiseriksson/condexp-curvature-jump-popa (v1.0.1).

## Full Text

Universal Negative Curvature Jumps, Popa
Commuting-Square Protection, and Exact 3
2-Ancilla
Amplification for Sums of Quantum Conditional
Expectations
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 5, 2026
Abstract
Every individual tracial conditional expectation generator LN = EN −id on a tracial
von Neumann algebra (M, τ) satisfies strictly positive complete Bakry–Émery curvature
κcb
BE(LN ) ≥1
2 (with sharp finite-dimensional value 1
2 +
1
1+Rcb
max(N)) and Carlen–Maas entropic
Ricci curvature κCM(LN ) ≥1
2. A natural structural question is whether the cone of positively
curved conditional-expectation generators is convex. We resolve this question and uncover
a sharp algebraic dichotomy governed by the Popa commuting-square condition and the
variance-contrast threshold Rmax(N ⊂M) > 1.
First, for any Popa commuting square of tracial conditional expectations E1E2 = E2E1 = E0
on an arbitrary (possibly infinite-dimensional) tracial von Neumann algebra (M, τ), we prove
the exact operator cross-curvature identity C12(X) = 1
2( ˜E0+ ˜E1+ ˜E2+id)(X∗
⊥X⊥) ≥0 for X⊥=
(id −˜E1)(id −˜E2)(X). Consequently, every convex mixture Lp = p(E1 −id) + (1 −p)(E2 −id)
preserves strict complete positivity:
κcb
BE(Lp) ≥min
p κcb
BE(E1 −id), (1 −p) κcb
BE(E2 −id)

≥1
2 min(p, 1 −p) > 0,
with exact saturation for mutually unbiased Cartan bases (min(p, 1 −p)( 1
2 + 1
d)), commuting
tensor factors Mn ⊗Im and In ⊗Mm, and the normal-subgroup square A4 = V4 ⋊C3 ∼=
2T/{±1} ( 5
12 at p = 1
2), providing an operator-algebraic counterpart to reflection-positive
orthogonal block decoupling in 4D D4 lattice Yang–Mills renormalization.
Second, when commutativity fails for small unitary twists Eθ = AdeiθH ◦E0 ◦Ade−iθH and
any mixing weight p ∈(0, 1), our exact slow-mode master identity proves a weight-independent
−1 shift of the slow-mode curvature quotient at θ = 0+:
lim
θ→0+
Tr(ρ ΓLp,θ
2
(Xθ))
Tr(ρ ΓLp,θ
1
(Xθ))
= 1
2
1 −R(ρ, Y )
1 + R(ρ, Y ) =
1
2 +
1
1 + R(ρ, Y )

−1.
This separates Rmax = 1 from Rmax > 1: any pair of order-2 reflection conditional expecta-
tions Ei = 1
2(id + αi) (including Md−1(C) ⊕C ⊂Md(C) and S3 reflections, as well as d = 2
Cartan pinchings) has R ≡1 and satisfies global complete non-negativity κcb
BE(L1/2) ≥0 via
an exact three-square operator SOS identity (with κcb
BE(Lp,θ) = λ1(p, θ) > 0 for all d = 2
Cartan pairs). By contrast, for every Cartan pinching Cd ⊂Md(C) with d ≥3 (where
Rmax = d −1 > 1), small twists jump discontinuously below zero: lim supθ→0+ κsa
BE(Lp,θ) ≤
−d−2
2d < 0.
Third, exploiting the O(1) kernel ker(Γ(0)
1 (·)|Ωd⟩) on a maximally entangled ancilla
|Ωd⟩∈Cd ⊗Cd via an explicit Sd-symmetric witness and a universal two-square sum-
of-squares identity proved for all d ≥2 and p ∈(0, 1), we establish an exact 3
2-ancilla
1
AIRR.SCIENCE  ·  ARR-2026-19FNZZM8CH9RBRVW v1  [Mathematics]  5 Dec 2026


amplification law:
lim sup
θ→0+ κcb
BE(Lp,θ) ≤−3(d −2)
4d
= 3
2

−d −2
2d

.
In particular, complete Bakry–Émery curvature reaches −1
2 at d = 6 and strictly breaks
below the unassisted −1
2 floor for all d ≥7 (−15
28 at d = 7, tending to −3
4 as d →∞).
Fourth, using an explicit Cayley-rational orthogonal rotation U1/20 ∈SO(3, Q) and
an exact Daleckii–Krein Fréchet derivative polynomial in 1/ ln 10, we certify with zero
floating-point arithmetic that even unassisted Carlen–Maas geodesic entropic Ricci curva-
ture flips strictly negative (κCM(L1/2,U1/20) < −1
25 < 0) in d = 3, despite strictly positive
spectral gap and complete modified log-Sobolev constant. All cleared-denominator polyno-
mial/SOS/interval identities are machine-verified over Z in standalone Init-only Lean 4.36.0
(0 sorry, 0 warnings), and all finite-dimensional matrix certificates are audited in an
AST-pure zero-float Python suite.
1
Introduction
Noncommutative Bakry–Émery curvature Γ2 ≥κΓ1 and Carlen–Maas geodesic entropic Ricci
curvature RicCM(L) ≥κ govern gradient estimates, Talagrand transport inequalities, and
complete modified logarithmic Sobolev inequalities (CMLSI) for quantum Markov semigroups
(QMS) [2, 3, 11, 12, 1]. For any single τ-preserving conditional expectation generator LN = EN −
id onto a unital ∗-subalgebra N of a tracial von Neumann algebra (M, τ), every X = EN (X)+Y
(Y ∈ker(EN )) satisfies
Γ(0)
1 (X) = 1
2
EN (Y ∗Y ) + Y ∗Y
,
Γ(0)
2 (X) = 3
4EN (Y ∗Y ) + 1
4Y ∗Y,
whence Γ(0)
2 (X) −1
2Γ(0)
1 (X) = 1
2EN (Y ∗Y ) ≥0 holds unconditionally in operator order (and after
tensoring with any matrix algebra Mk(C)), proving κcb
BE(EN −id) ≥1
2 in complete generality. In
finite dimensions, refining this inequality via the sharp variance-contrast ratio Rcb
max(N ⊂M)
gives [6]
κcb
BE(EN −id) = 1
2 +
1
1 + Rcb
max(N ⊂M) > 1
2,
(1)
yielding 1
2 + 1
d for Cartan diagonal pinchings Cd ⊂Md(C) and 1
2 +
1
m2 for factors Mn ⊗Im ⊂
Mnm(C), alongside Carlen–Maas entropic Ricci curvature κCM(EN −id) ≥1
2.
While products and commuting conditional expectations arise throughout classical Gibbs sam-
plers and multi-scale renormalization blocking, natural quantum projections—rotated measure-
ment bases, overlapping stabilizer checks, or non-Abelian subgroup gauge averages—frequently
fail to commute. This raises a fundamental question:
Is the set of positively curved tracial conditional-expectation generators closed under
convex combinations Lp = p(E1 −id) + (1 −p)(E2 −id)? What algebraic structure
protects positivity, when can curvature jump discontinuously negative, and how does
ancilla entanglement amplify the jump?
We answer these questions in five self-contained results:
1. Popa Commuting-Square Protection (Theorem 3.1): If E1E2 = E2E1 = E0 forms a
Popa commuting square [10] on any (possibly infinite-dimensional) tracial von Neumann
algebra (M, τ), the Bakry–Émery cross-curvature operator simplifies identically to a positive
sum of four conditional expectations:
C12(X) = 1
2
 ˜E0(X∗
⊥X⊥) + ˜E1(X∗
⊥X⊥) + ˜E2(X∗
⊥X⊥) + X∗
⊥X⊥
 ≥0.
2


Hence κcb
BE(Lp) ≥min(p κ1, (1 −p) κ2) ≥1
2 min(p, 1 −p) > 0, with exact attainment for
mutually unbiased Cartan bases, commuting tensor factors, and the normal-subgroup square
A4 = V4 ⋊C3 ∼= 2T/{±1} (κcb
BE = 5
12 at p = 1
2).
2. Universal −1 Slow-Mode Shift and Rmax = 1 vs. Rmax > 1 Dichotomy (Theorems 4.1–
4.2 and Proposition 4.3): For any smooth unitary twist Eθ = AdeiθH ◦E0 ◦Ade−iθH and
any p ∈(0, 1), the slow-mode lift Xθ = X0 + (1 −p)θY shifts the curvature quotient at θ = 0+
by an exact weight-independent −1:
1
2 +
1
1 + R(ρ, Y )
θ→0+
−−−−→−1
2 +
1
1 + R(ρ, Y ).
Crucially, negativity requires Rmax(N ⊂M) > 1: any pair of order-2 reflection conditional
expectations Ei = 1
2(id + αi) (such as N = Md−1(C) ⊕C ⊂Md(C) or S3 reflections, where
R ≡1) obeys an exact three-square operator SOS identity guaranteeing κcb
BE(L1/2) ≥0 globally
(Proposition 4.3), and every d = 2 Cartan mixture reduces via a rotated Pauli basis to a Popa
commuting square with exact complete curvature κcb
BE(Lp,θ) = λ1(p, θ) > 0 (Theorem 4.2). By
contrast, for every Cartan pinching Cd ⊂Md(C) with d ≥3 (Rmax = d −1 > 1), small twists
exhibit a discontinuous negative jump lim supθ→0+ κsa
BE(Lp,θ) ≤−d−2
2d
< 0. (Finite-angle
non-commuting pairs in d ≥3 can still remain positive, as seen for A4 : Ca
3 + Cb
3 in Section 7.)
3. Exact 3
2-Ancilla Amplification & Breaking the −1
2 Floor (Theorem 5.1): On a
maximally entangled ancilla |Ωd⟩∈Cd ⊗Cd, O(1) operators inside ker(Γ(0)
1 (·)|Ωd⟩) couple to
the slow mode via Schur complementation. For H = Jd −Id and every d ≥2, p ∈(0, 1), an
explicit S{0,1}-equivariant contraction and a universal two-square SOS identity prove
lim sup
θ→0+ κcb
BE(Lp,θ) ≤−3(d −2)
4d
= 3
2

−d −2
2d

,
which hits −1
2 at d = 6 and strictly breaks below the unassisted −1
2 floor for all d ≥7 (−15
28
at d = 7, approaching −3
4 as d →∞).
4. Certified Unassisted Carlen–Maas Negativity & Self-Contained One-Qubit Col-
lapse (Theorem 6.1): Using an explicit rational Cayley rotation U1/20 ∈SO(3, Q), a
rank-1-plus-isotropic state ρ = 3
4|v⟩⟨v| +
1
12I3 (eigenvalue ratio 10), and exact Daleckii–
Krein Fréchet differentiation in 1/ ln 10, we prove with zero floating-point arithmetic that
κCM(L1/2,U1/20) < −1
25 < 0 already without ancillas in d = 3.
We also give a self-
contained proof of κCM(L ⊗idM2) ≤κsa
BE(L), showing that generating Cartan twists satisfy
lim supθ→0+ κCM(Lp,θ ⊗idM2) ≤−d−2
2d < 0 for all d ≥3 despite strictly positive spectral gap
λ1 > 0 and αCMLSI > 0 [9, 1].
5. Non-Abelian Gauge Subgroups & 4D D4 Yang–Mills Blocking Synergy (Section 7):
Contrasting the Popa commuting square A4 = V4 ⋊C3 ∼= 2T/{±1} (κcb
BE =
5
12) against S3
order-2 reflections (κsa
BE = 0, λ1 = 1
4, saturating Proposition 4.3) and non-commuting A4
order-3 axes (λ1 = 1
3, κcb
BE ≈0.1096) illuminates why orthogonal reflection-positive QOS
blocking and W(F4) optical super-decoupling [7, 8] avoid negative cross-curvature interference.
Unlike sub-Riemannian curvature collapse to −∞for differential Lindblad commutators
−[H1, [H1, ·]]−[H2, [H2, ·]] in d ≥4 [5], every finite mixture of tracial conditional expectations is a
finite symmetric unitary QMS and remains pointwise finite (κsa
BE > −∞). Yet non-commutativity
breaks positivity already in d = 3 whenever Rmax > 1, with an O(1) jump at θ = 0+ amplified
by 3
2 under maximal entanglement.
3


2
Preliminaries and Operator-Algebraic Setup
Let (M, τ) be a tracial von Neumann algebra (for our matrix witnesses, M = Md(C) with
normalized trace τ(X) =
1
dTr(X)).
A τ-preserving conditional expectation E : M →N
onto a unital von Neumann subalgebra N ⊂M is a normal UCP idempotent (E2 = E)
satisfying the N-bimodule property E(AXB) = AE(X)B for all A, B ∈N, X ∈M, and
τ(X∗E(Y )) = τ(E(X)∗Y ).
For any bounded τ-symmetric GKSL generator L : M →M (L(I) = 0, τ ◦L = 0,
L(X∗) = L(X)∗), the carré du champ ΓL
1 and iterated carré du champ ΓL
2 are the sesquilinear
maps
ΓL
1 (X, Y ) := 1
2
L(X∗Y ) −L(X)∗Y −X∗L(Y )
,
(2)
ΓL
2 (X, Y ) := 1
2
L(ΓL
1 (X, Y )) −ΓL
1 (LX, Y ) −ΓL
1 (X, LY )
.
(3)
We abbreviate ΓL
α(X) := ΓL
α(X, X).
Definition 2.1 (Bakry–Émery Curvature Constants). A bounded τ-symmetric generator L
satisfies BE(κ, ∞) on self-adjoint observables (resp. general observables; resp. completely) if for
all X = X∗∈M (resp. all X ∈M; resp. all k ≥1 and all X ∈M ⊗Mk(C)),
(ΓL
2 ⊗idMk)(X, X) ≥κ (ΓL
1 ⊗idMk)(X, X)
in the positive semidefinite operator order. The corresponding sharp constants are denoted
κsa
BE(L), κ(1)
BE(L), and κcb
BE(L) := infk≥1 κ(1)
BE(L ⊗idMk).
For a single conditional expectation L0 = E0 −id and any X = XN + Y with XN =
E0(X) ∈N, Y = (id −E0)(X) ∈ker(E0), direct expansion gives Γ(0)
1 (X) = 1
2(E0(Y ∗Y ) + Y ∗Y )
and Γ(0)
2 (X) = 3
4E0(Y ∗Y ) + 1
4Y ∗Y . For any state ρ with Tr(ρ E0(Y ∗Y )) > 0, defining the
variance-contrast ratio
R(ρ, Y ) :=
Tr(ρ Y ∗Y )
Tr(ρ E0(Y ∗Y )),
(4)
yields the single-expectation quotient Tr(ρ Γ(0)
2 (X))
Tr(ρ Γ(0)
1 (X)) =
3+R
2(1+R) = 1
2 +
1
1+R.
Definition 2.2 (Carlen–Maas Geodesic Entropic Ricci Curvature [2, 3, 11]). For a tracial
GNS-symmetric generator L(X) = −1
2
P
j[Vj, [Vj, X]] (Vj = V ∗
j ) on Md(C) and a full-rank
density matrix ρ = P
a λa|a⟩⟨a| > 0, let Mρ(Y ) :=
R 1
0 ρsY ρ1−s ds, acting in the eigenbasis of ρ
as (Mρ(Y ))ab = Λ(λa, λb)Yab with logarithmic mean Λ(x, y) =
x−y
ln x−ln y (Λ(x, x) = x). Define
the Onsager operator Kρ(Ψ) := 1
2
P
j[Vj, Mρ([Vj, Ψ])], metric form Aρ(Ψ, Ψ) := ⟨Ψ, Kρ(Ψ)⟩HS,
and second-variation Ricci form
Bρ(Ψ, Ψ) := −⟨Ψ, L(KρΨ)⟩HS + 1
2

Ψ, (DK)ρ[Lρ](Ψ)

HS.
(5)
The unassisted and complete Carlen–Maas entropic Ricci curvatures are
κCM(L) := inf
ρ>0
inf
Ψ=Ψ∗
Aρ(Ψ,Ψ)>0
Bρ(Ψ, Ψ)
Aρ(Ψ, Ψ),
κcb
CM(L) := inf
k≥1 κCM(L ⊗idMk).
At the tracial state τ = I/d, τ(ΓL
1 (X)) = ⟨X, (−L)X⟩τ and τ(ΓL
2 (X)) = ∥LX∥2
τ, so the
tracial Bakry–Émery quotient always equals the spectral gap λ1(L). All negative curvature
phenomena below occur strictly at non-tracial states ρ̸ = I/d.
4


3
Popa Commuting-Square Curvature Protection
Recall that a quadruple of tracial von Neumann algebras N0 ⊂N1, N2 ⊂M forms a Popa
commuting square [10] if E1E2 = E2E1 = E0, where Ei = ENi. For any convex combination
Lp = p(E1 −id) + q(E2 −id) (p, q > 0, p + q = 1), bilinearity yields ΓLp
1
= pΓ(1)
1
+ qΓ(2)
1
and
ΓLp
2 (X) = p2Γ(1)
2 (X) + q2Γ(2)
2 (X) + pq C12(X),
(6)
where the symmetric cross-curvature operator is
4 C12(X) := 2L1(Γ(2)
1 (X)) + 2L2(Γ(1)
1 (X))
−2Γ(1)
1 (L2X, X) −2Γ(1)
1 (X, L2X) −2Γ(2)
1 (L1X, X) −2Γ(2)
1 (X, L1X).
(7)
Theorem 3.1 (Exact Popa Commuting-Square Cross-Curvature Identity and Protection).
Let (M, τ) be any tracial von Neumann algebra and let E1, E2 be τ-preserving conditional
expectations onto unital von Neumann subalgebras N1, N2 ⊂M forming a Popa commuting
square E1E2 = E2E1 = E0. For any k ≥1 and any X ∈M⊗Mk(C), set X⊥:= (id−˜E1)(id−˜E2)(X)
with ˜Ei := Ei ⊗idMk. Then:
(i) Exact Cross-Curvature Positivity: All cross terms between N1 ⊖N0, N2 ⊖N0, and
(N1 + N2)⊥cancel identically, yielding the operator identity
C12(X) = 1
2
 ˜E0(X∗
⊥X⊥) + ˜E1(X∗
⊥X⊥) + ˜E2(X∗
⊥X⊥) + X∗
⊥X⊥

≥0.
(8)
(ii) Universal Complete Curvature Protection: For all p ∈(0, 1) with q = 1 −p, setting
κi := κcb
BE(Ei −id), we have κi ≥1
2 unconditionally and
κcb
BE
p(E1 −id) + q(E2 −id)
 ≥min(p κ1, q κ2) ≥1
2 min(p, q) > 0.
(9)
(iii) Sharpness: Equality holds in the first bound of (9) whenever an optimal witness for E2
(resp. E1) lies in (N1 ⊖N0) ⊗Mk (resp. (N2 ⊖N0) ⊗Mk). In particular:
• For any mutually unbiased Cartan pair on Md(C) (e.g. computational and DFT/Walsh–
Hadamard bases), κcb
BE(Lp) = min(p, 1 −p)
 1
2 + 1
d
 (1
4 + 1
2d at p = 1
2).
• For commuting tensor factors N1 = Mn ⊗Im, N2 = In ⊗Mm inside Mnm(C), we
obtain κcb
BE(Lp) = min
p(1
2 +
1
m2 ), (1 −p)(1
2 + 1
n2 )
 (3
8 for n = m = 2, p = 1
2).
• For the normal-subgroup square A4 = V4 ⋊C3 ∼= 2T/{±1} in its 3D irreducible
representation, κcb
BE(L1/2) = 5
12.
Proof. Decompose X = X0+X1+X2+X⊥using the commuting projections ˜E1, ˜E2: X0 = ˜E0(X),
X1 = ( ˜E1 −˜E0)(X) ∈N1 ⊗Mk, X2 = ( ˜E2 −˜E0)(X) ∈N2 ⊗Mk, and X⊥= (id −˜E1)(id −˜E2)(X).
Then L1X = −(X2 + X⊥) =: −Y1 and L2X = −(X1 + X⊥) =: −Y2. Since Γ(i)
1
annihilates
Ni ⊗Mk, we have 2Γ(1)
1 (X) = ˜E1(Y ∗
1 Y1) + Y ∗
1 Y1, 2Γ(2)
1 (X) = ˜E2(Y ∗
2 Y2) + Y ∗
2 Y2, and
−2Γ(1)
1 (L2X, X) = 2Γ(1)
1 (X⊥, Y1) = ˜E1(X∗
⊥Y1) + X∗
⊥Y1,
because X1 ∈N1 ⊗Mk drops out of Γ(1)
1 . Similarly −2Γ(2)
1 (L1X, X) = ˜E2(X∗
⊥Y2) + X∗
⊥Y2.
Applying L1 = ˜E1 −id to 2Γ(2)
1 (X) and using ˜E1 ˜E2 = ˜E0 gives 2L1(Γ(2)
1 (X)) = ( ˜E0 −˜E2 + ˜E1 −
id)(Y ∗
2 Y2). Expanding Y ∗
2 Y2 = X∗
1X1 + X∗
1X⊥+ X∗
⊥X1 + X∗
⊥X⊥:
• Since X∗
1X1 ∈N1 ⊗Mk, we have ˜E1(X∗
1X1) = X∗
1X1 and ˜E0(X∗
1X1) = ˜E2 ˜E1(X∗
1X1) =
˜E2(X∗
1X1), so ( ˜E0 −˜E2 + ˜E1 −id)(X∗
1X1) = 0.
5


• By the bimodule property of ˜E1 and ˜E1(X⊥) = 0, we have ˜E1(X∗
1X⊥) = X∗
1 ˜E1(X⊥) = 0 and
˜E0(X∗
1X⊥) = ˜E2 ˜E1(X∗
1X⊥) = 0. Hence ( ˜E0 −˜E2 + ˜E1 −id)(X∗
1X⊥) = −( ˜E2 + id)(X∗
1X⊥),
which cancels identically against the X∗
1X⊥term of −2Γ(2)
1 (X, L1X) = ( ˜E2 + id)(Y ∗
2 X⊥).
The adjoint X∗
⊥X1 cancels identically with −2Γ(2)
1 (L1X, X).
By symmetry between indices 1 and 2, all X∗
2X2, X∗
2X⊥, and X∗
⊥X2 terms cancel identically as
well. Collecting the surviving X∗
⊥X⊥terms gives
4 C12(X) =
( ˜E0 −˜E2 + ˜E1 −id) + ( ˜E0 −˜E1 + ˜E2 −id) + 2( ˜E1 + id) + 2( ˜E2 + id)
(X∗
⊥X⊥)
= 2
 ˜E0 + ˜E1 + ˜E2 + id
(X∗
⊥X⊥),
proving (i) because each ˜Ei is completely positive and X∗
⊥X⊥≥0.
For (ii), for each i ∈{1, 2} and Yi = (id −˜Ei)(X), Γ(i)
2 (X) −1
2Γ(i)
1 (X) = 1
2 ˜Ei(Y ∗
i Yi) ≥0, so
κi ≥1
2 holds in every tracial von Neumann algebra. Substituting C12(X) ≥0 and Γ(i)
2 (X) ≥
κiΓ(i)
1 (X) into (6) gives
ΓLp
2 (X) ≥p2κ1Γ(1)
1 (X) + q2κ2Γ(2)
1 (X)
≥min(pκ1, qκ2)
pΓ(1)
1 (X) + qΓ(2)
1 (X)
 = min(pκ1, qκ2) ΓLp
1 (X).
For (iii), any X = X1 ∈(N1 ⊖N0) ⊗Mk has X⊥= 0 and Γ(1)
1 (X1) = 0, so C12(X1) = 0,
ΓLp
2 (X1) = q2Γ(2)
2 (X1), and ΓLp
1 (X1) = qΓ(2)
1 (X1). For MUB Cartan pairs or A4 = V4 ⋊C3,
X1 = diag(d−1, −1, . . . , −1) ∈N1 ⊖N0 attains R(|0⟩⟨0|, X1) = d−1, giving exact ratio q(1
2 + 1
d);
for M2 ⊗I2 and I2 ⊗M2, the Bell witness YBell ∈(M2 ⊗I2) ⊗M2 attains R = 3 and exact ratio
3
8 at p = 1
2 (certified in verify_zero_float.py, Certificate 5).
4
Slow-Mode −1 Shift, Rmax = 1 Non-Negativity, and Cartan
Dichotomy
Let E0 : M →N be a τ-preserving conditional expectation on M = Md(C), let H = H∗∈Md(C)
generate Uθ = eiθH and δ(A) := i[H, A], and set Eθ(A) := UθE0(U∗
θ AUθ)U∗
θ and
Lp,θ := p(E0 −id) + q(Eθ −id),
p ∈(0, 1), q = 1 −p.
(10)
Theorem 4.1 (Exact Slow-Mode Master Identity and Universal −1 Shift). Fix k ≥1, p ∈(0, 1),
q = 1 −p, and write ˜E0 = E0 ⊗idMk, ˜δ(A) = i[H ⊗Ik, A]. For any X0 ∈N ⊗Mk(C) and
any X1 ∈ker( ˜E0), define Y := (id −˜E0)(˜δ(X0)) ∈ker( ˜E0), Z := qY −X1 ∈ker( ˜E0), and
Xθ := X0 + θX1. Then as θ →0+, ΓLp,θ
1
(Xθ) = θ2G1 + O(θ3) and ΓLp,θ
2
(Xθ) = θ2G2 + O(θ3)
where
G1 = 1
2
 ˜E0(Z∗Z) + Z∗Z
 + pq
2
 ˜E0(Y ∗Y ) + Y ∗Y
,
(11)
G2 = 3
4
˜E0(Z∗Z) + 1
4Z∗Z + pq
4
 ˜E0(Y ∗Y ) −Y ∗Y
.
(12)
In particular:
(i) Decoupling Optimality: The fast-mode term Z decouples with zero cross term and
satisfies G(Z)
2
≥1
2G(Z)
1
. Hence for fixed X0 and state ρ with Tr(ρ ˜E0(Y ∗Y )) > 0, the
curvature ratio is minimized at the slow-mode lift Z = 0 (X1 = qY ), and uniquely so
modulo ker(Tr(ρ Γ(0)
1 (·))) whenever R(ρ, Y ) > 0 (in particular, uniquely for every faithful
state ρ > 0).
6


(ii) Weight-Independent −1 Slow-Mode Shift: Whenever Y̸ = 0 and Tr(ρ ˜E0(Y ∗Y )) > 0,
setting Xθ = X0 + qθY gives, independently of p ∈(0, 1),
lim
θ→0+
Tr
ρ (ΓLp,θ
2
⊗idMk)(Xθ)

Tr
ρ (ΓLp,θ
1
⊗idMk)(Xθ)
 = 1
2
1 −R(ρ, Y )
1 + R(ρ, Y ) =
1
2 +
1
1 + R(ρ, Y )

−1.
(13)
In particular, the slow-mode limit is strictly negative if and only if R(ρ, Y ) > 1.
(iii) Sharp Cartan Pinching Dichotomy: For E0 = Ediag on Md(C) (d ≥2), Cauchy–
Schwarz gives R(ρ, Y ) ≤d −1 for every Y ∈ker(Ediag) and every unassisted state ρ
(k = 1), so the slow-mode ratio is always ≥−d−2
2d . Equality is attained for every d ≥2 and
every p ∈(0, 1) by the star-graph Hamiltonian Hstar = Pd−1
j=1(|0⟩⟨j| + |j⟩⟨0|), X0 = |0⟩⟨0|,
and pure state |ψ⟩=
1
√
d−1
Pd−1
j=1 |j⟩, yielding
κsa
BE(Lp,0) = +1
2 + 1
d
versus
lim sup
θ→0+ κsa
BE(Lp,θ) ≤−d −2
2d
= −1
2 + 1
d,
(14)
which is strictly negative for every d ≥3 and strictly bounded below by −1
2.
Proof. Since X0 ∈N ⊗Mk and X1 ∈ker( ˜E0), Γ(0)
1 (Xθ) = θ2
2 ( ˜E0(X∗
1X1) + X∗
1X1) identically. By
unitary covariance Γ(θ)
1 (Xθ) = ˜UθΓ(0)
1 ( ˜U∗
θ Xθ ˜Uθ) ˜U∗
θ and
˜U∗
θ (X0 + θX1) ˜Uθ =
X0 −θ ˜E0(˜δ(X0))

|
{z
}
∈N⊗Mk
+θ (X1 −Y )
|
{z
}
∈ker( ˜E0)
+O(θ2),
we obtain Γ(θ)
1 (Xθ) = θ2
2
 ˜E0((X1 −Y )∗(X1 −Y )) + (X1 −Y )∗(X1 −Y )
 + O(θ3). Writing
A := X1, B := X1 −Y (so pA + qB = X1 −qY = −Z and A −B = Y ), the exact operator
variance-splitting identity
M := pA∗A + qB∗B = (pA + qB)∗(pA + qB) + pq(A −B)∗(A −B) = Z∗Z + pq Y ∗Y (15)
yields G1 = 1
2( ˜E0(M) + M), proving (11).
For G2, expand Lp,θ(Xθ) = p(−θX1) + q(θY −θX1) + O(θ2) = θZ + O(θ2) using Eθ =
E0 + θ[δ, E0] + O(θ2) and [δ, E0](X0) = Y . Substituting ΓLp,θ
1
(Xθ) = θ2G1 + O(θ3) into (3): the
first term contributes 1
2L0(G1) = 1
4( ˜E0(M) −M), while the remaining two terms give
−1
2
ΓLp,θ
1
(θZ, Xθ) + h.c.
 = −θ2
4
h ˜E0
Z∗(pA + qB) + (pA + qB)∗Z

+ Z∗(pA + qB) + (pA + qB)∗Z
i
+ O(θ3)
= θ2
2
 ˜E0(Z∗Z) + Z∗Z
 + O(θ3),
because pA + qB = −Z. Adding both pieces and substituting M = Z∗Z + pq Y ∗Y proves (12).
Claims (i) and (ii) follow immediately since 3
4 ˜E0(Z∗Z) + 1
4Z∗Z ≥1
2 · 1
2( ˜E0(Z∗Z) + Z∗Z) and pq
cancels at Z = 0.
For (iii), if Y ∈ker(Ediag) and |ψ⟩∈Cd is any unit vector, Cauchy–Schwarz on each row k
(at most d −1 terms j̸ = k) gives
⟨ψ|Y ∗Y |ψ⟩=
d
X
k=1


X
j̸=k
Ykjψj


2
≤(d −1)
d
X
k=1
X
j̸=k
|Ykjψj|2 = (d −1)⟨ψ|Ediag(Y ∗Y )|ψ⟩,
7


so R(|ψ⟩⟨ψ|, Y ) ≤d −1. For Hstar and X0 = |0⟩⟨0|, Y = i[Hstar, X0] has Y0j = −i, Yj0 = +i
(j ≥1), so Y 2 = (d −1)|0⟩⟨0| + Pd−1
j,ℓ=1 |j⟩⟨ℓ| and Ediag(Y 2) = diag(d −1, 1, . . . , 1). On |ψ⟩=
1
√
d−1
Pd−1
j=1 |j⟩, we obtain ⟨ψ|Y 2|ψ⟩= d −1 and ⟨ψ|Ediag(Y 2)|ψ⟩= 1, attaining R = d −1 and
1
2
1−(d−1)
1+(d−1) = −d−2
2d .
Theorem 4.2 (Self-Contained Universal Positivity in d = 2 via Popa Reduction). On M2(C),
for every pair of non-commuting Cartan pinchings E0, Eθ (θ ∈(0, π/2)) and every p ∈(0, 1) with
q = 1 −p, the generator Lp,θ = p(E0 −id) + q(Eθ −id) has strictly positive spectral gap
λ1(p, θ) =
1 −
q
1 −4pq sin2(2θ)
2
> 0
and admits an exact Popa commuting-square representation Lp,θ = λ2(E˜σ1 −id) + λ1(E˜σ2 −id)
(λ1 +λ2 = 1) in a rotated orthogonal Pauli basis {˜σ1, ˜σ2}. Consequently, by Theorem 3.1(ii)–(iii),
κcb
BE(Lp,θ) = κ(1)
BE(Lp,θ) = κsa
BE(Lp,θ) = λ1(p, θ) > 0,
and κcb
CM(Lp,θ) > 0 [5]. No negative curvature jump occurs in d = 2.
Proof. Up to unitary equivalence, E0 projects onto span{I, σz} and Eθ projects onto
span{I, cos(2θ)σz + sin(2θ)σx}.
On traceless Hermitian matrices in the Bloch basis
(σx, σz, σy), −Lp,θ has eigenvalue 1 along σy and restricts on span{σx, σz} to the sym-
metric 2 × 2 matrix with trace 1 and determinant pq sin2(2θ).
Its discriminant satisfies
1−4pq sin2(2θ) ≥(p−q)2 ≥0, giving two orthogonal eigen-axes ˜σ1, ˜σ2 in the (σx, σz)-plane with
eigenvalues 0 < λ1(p, θ) ≤λ2(p, θ) < 1 and λ1 +λ2 = 1. Since ˜σ1 ⊥˜σ2, the corresponding Cartan
pinchings E˜σ1, E˜σ2 form a mutually unbiased Popa commuting square with E˜σi(X) −X acting as
0 on ˜σi and −1 on the two orthogonal Pauli axes. Comparing eigenvalues on {˜σ1, ˜σ2, σy} gives
the exact operator identity Lp,θ = λ2(E˜σ1 −id) + λ1(E˜σ2 −id). Applying Theorem 3.1(ii)–(iii)
with κcb
BE(E˜σi −id) = 1 yields κcb
BE(Lp,θ) = min(λ2, λ1) = λ1(p, θ) > 0.
Crucially, the condition Rmax(N ⊂M) > 1 in Theorem 4.1(ii) is sharp even in dimensions
d ≥3: two-block reflection subalgebras (such as Md−1(C) ⊕C ⊂Md(C) or order-2 subgroup
centralizers) satisfy R(ρ, Y ) ≡1 identically and cannot become negatively curved at p = 1
2.
Proposition 4.3 (Global Complete Non-Negativity for Order-2 Reflection Pairs). Let α1, α2
be any two involutive ∗-automorphisms (α2
i = id) of a tracial von Neumann algebra (M, τ)
preserving τ, so Ei := 1
2(id + αi) are τ-preserving conditional expectations with R(ρ, Y ) ≡1
on ker( ˜Ei). For L1/2 := 1
2(E1 −id) + 1
2(E2 −id), any k ≥1, and any X ∈M ⊗Mk(C), set
Ai := ˜αi(X) −X, B1 := ˜α1(A2), and B2 := ˜α2(A1). Then
64 (Γ
L1/2
2
⊗idMk)(X) = 2(A1+A2)∗(A1+A2)+(B1−A1)∗(B1−A1)+(B2−A2)∗(B2−A2) ≥0,
(16)
so κcb
BE(L1/2) ≥0 globally for all d ≥2 and all angles. Moreover, this zero lower bound is
attained exactly by the non-commuting order-2 reflection pair H1, H2 ≤S3 in M6(C) (Section 7).
Proof. Since ˜αi is a ∗-automorphism with ˜α2
i = id, we have L1/2(X) =
1
4(A1 + A2) and
˜αi(Ai) = −Ai. Direct expansion of (2) gives 8Γ
L1/2
1
(X) = A∗
1A1 + A∗
2A2. Applying ˜α1 to A∗
2A2
gives B∗
1B1, while ˜α1(A∗
1A1) = A∗
1A1, so 32L1/2(Γ
L1/2
1
(X)) = (B∗
1B1 −A∗
2A2) + (B∗
2B2 −A∗
1A1).
For the remaining two terms of (3), using ˜α1(L1/2X) −L1/2X = 1
4(−2A1 + B1 −A2) and
˜α2(L1/2X) −L1/2X = 1
4(−2A2 + B2 −A1) gives
−32
Γ1(L1/2X, X) + Γ1(X, L1/2X)
 =
(2A1 −B1 + A2)∗A1 + (2A2 −B2 + A1)∗A2
 + h.c.
= 4A∗
1A1 + 4A∗
2A2 + 2(A∗
1A2 + A∗
2A1)
−(B∗
1A1 + A∗
1B1) −(B∗
2A2 + A∗
2B2).
8


Adding 32L1/2(Γ
L1/2
1
(X)) yields
64 Γ
L1/2
2
(X) = 3A∗
1A1+3A∗
2A2+2(A∗
1A2+A∗
2A1)+B∗
1B1+B∗
2B2−(B∗
1A1+A∗
1B1)−(B∗
2A2+A∗
2B2),
which rearranges identically into (16).
5
Exact 3
2-Ancilla Amplification and Breaking the −1
2 Floor
On an entangled ancilla |Ωd⟩=
1
√
d
Pd−1
t=0 |t⟩|t⟩∈Cd ⊗Cd, the single-expectation carré du champ
⟨Ωd|(Γ(0)
1
⊗idd)(W, W)|Ωd⟩possesses a large O(1) kernel: for a single-row ancilla operator
W = Pd−1
t=0 W (t) ⊗|0⟩⟨t| with W (t) ∈ker(Ediag),
⟨Ωd|(Γ(0)
1
⊗idd)(W, W)|Ωd⟩= 0
⇐⇒
W (t)|t⟩= 0 ∀t ∈{0, . . . , d −1},
leaving d −1 free columns in every W (t). Including W0 at O(1) couples this kernel to the slow
mode at O(θ2) via Schur complementation, amplifying the negative curvature jump by an exact
factor of 3
2 in every dimension d ≥2.
Theorem 5.1 (Exact 3
2-Ancilla Amplification Law). Let d ≥2, p ∈(0, 1), q = 1 −p, let H =
Jd−Id be the complete-graph adjacency Hamiltonian on Cd, and let Lp,θ = p(Ediag−id)+q(Eθ−id).
Consider the Sd-symmetric three-parameter ancilla witness Xθ(a, b, c) = Pd−1
t=0 X(t)
θ
⊗|0⟩⟨t| ∈
Md(C) ⊗Md(C) defined by
X(t)
θ
:=

|t⟩⟨t| −
1
d −1
X
j̸=t
|j⟩⟨j|

+ a
X
j̸=t
|t⟩⟨j| + b
X
j,k̸=t
j̸=k
|j⟩⟨k| + iθc
X
j̸=t
|j⟩⟨t|.
(17)
Evaluated at |Ωd⟩=
1
√
d
Pd−1
t=0 |t⟩|t⟩, both Γ1 and Γ2 vanish identically at orders O(1) and O(θ),
and their O(θ2) coefficients G1,2, G2,2 satisfy for all d ≥2, p ∈(0, 1), and a, b, c ∈R:
(i) Setting c = c∗(a, p) := q
a +
d
d−1
 yields exact p-factorization:
G1,2
pq
= d(d −1)
2

a +
d
d −1
2
,
(18)
G2,2
pq
= (3d + 2)(d −1)
4
a2 + (d −1)(d −2)
2
ab + (d −1)2(d −2)
2
b2
−d(d −2)
2
b −d2(d −2)
4(d −1) .
(19)
(ii) Exact Universal Two-Square SOS Identity: For all d ≥2 and all a, b ∈R,
G2,2
pq + 3(d −2)
4d
G1,2
pq
= (d −1)2(d −2)
2

b +
a
2(d −1) −
d
2(d −1)2
2
+ 1
8

(3d −2)a + d(d −2)
d −1
2
≥0.
(20)
(iii) Exact Attainment and −1
2 Barrier Breaking: Both squares in (20) vanish identically
at the unique closed-form witness
a∗(d) = −
d(d −2)
(d −1)(3d −2),
b∗(d) =
2d
(d −1)(3d −2),
c∗(d, p) = (1−p)
2d2
(d −1)(3d −2),
(21)
9


where G1,2 =
2d5
(d−1)(3d−2)2 p(1 −p) > 0. Consequently, for every d ≥2 and every p ∈(0, 1),
lim sup
θ→0+ κcb
BE(Lp,θ) ≤−3(d −2)
4d
= −3
4 + 3
2d = 3
2

−d −2
2d

.
(22)
In particular, −3(d−2)
4d
= −1
2 at d = 6, and −3(d−2)
4d
< −1
2 holds for every d ≥7 (−15
28 at
d = 7, approaching −3
4 as d →∞).
Proof. Direct contraction with |Ωd⟩gives ⟨Ωd|(Γα⊗idd)(Xθ)|Ωd⟩= 1
d
Pd−1
t1,t2=0 Γα(X(t1)
θ
, X(t2)
θ
)t1,t2.
By Sd-equivariance of H = Jd −Id and (17), this reduces to Fα(θ) := Γα(X(0)
θ , X(0)
θ )0,0 + (d −
1)Γα(X(0)
θ , X(1)
θ )0,1.
Vanishing of O(1) and O(θ) terms for all d ≥2.
Write X(t)
θ
= D(t) + W (t)
0
+ iθcK(t)
with real matrices D(t), W (t)
0 , K(t). Since W (t)
0 |t⟩= 0 and Ediag(W (t)
0 ) = 0, both (W (t)
0 )∗W (s)
0
and Ediag((W (t)
0 )∗W (s)
0 ) have zero (t, s) entry for all t, s, so Γ(0)
1
vanishes at O(1). Moreover,
Lp,0(X(t)
0 ) = −W (t)
0
also has zero t-th column, so Γ(0)
2 (X0) vanishes at O(1) as well. Under
entrywise complex conjugation, U−θ = e−iθH = eiθH = Uθ and X(t)
−θ = X(t)
θ
(as D(t), W (t)
0 , H
are real and iθcK(t) is purely imaginary). Because Ediag commutes with complex conjugation,
Lp,−θ(M) = Lp,θ(M), whence Fα(−θ) = Fα(θ) = Fα(θ) (since Fα(θ) ∈R). Thus F1(θ) and
F2(θ) are even functions of θ, so their O(θ) terms vanish identically for every d ≥2.
Explicit S{0,1}-equivariant all-d derivation of (18)–(19). Let δ(M) = i[Jd −Id, M]; its entries
are δ(M)jk = i(P
r Mrk −P
s Mjs). For X(0)
0
= D(0) + W (0)
0 , every column sum of X(0)
0
on
index 0 equals 1 while on j̸ = 0 it equals −
1
d−1 + a + (d −2)b, and every row sum on 0 equals
1+(d−1)a while on j̸ = 0 it equals −
1
d−1 +(d−2)b. Subtracting gives the exact O(θ) derivation
vector on column 0:
δ(X(0)
0 )|0⟩

0 = −i(d −1)a,
δ(X(0)
0 )|0⟩

j = i

1 +
1
d −1 −(d −2)b

(j̸ = 0).
However, subtracting the diagonal projection iθ Ediag(δ(X(0)
0 )) and conjugating by U∗
θ leaves the
exact Eθ-gradient vector on column 0 purely off-diagonal with entry iθ
c −a −
d
d−1
 for every
j̸ = 0, while the E0-gradient vector on column 0 has entry iθc for every j̸ = 0. Summing over
the d −1 off-diagonal entries j̸ = 0 and the Sd-contraction (0, 0) + (d −1)(0, 1) yields
G1,2(d, p, a, b, c) =
d
2(d −1)

p(d −1)2c2 + q
(d −1)(a −c) + d
2
,
whose unique minimum in c is c∗(a, p) = q
a +
d
d−1
, yielding (18) identically for all d ≥2.
Similarly, every matrix product in Γ2(X(0)
θ , X(0)
θ )0,0 + (d −1)Γ2(X(0)
θ , X(1)
θ )0,1 lives inside the
S{0,1}-invariant subalgebra of Md(C) generated by Id, Jd, |0⟩⟨0|, |1⟩⟨1|, |0⟩⟨1|, |1⟩⟨0| and sums
over the d −2 spectator indices j ≥2. Counting spectator multiplicities shows that (d −
1) G2,2(d, p, a, b)/(pq) is a polynomial of degree at most 2 in (a, b) and degree at most 4 in d (at
most 3 sums over spectator indices plus the global factor d −1). Because a polynomial of degree
≤4 in d is uniquely determined by 5 values of d, the exact rational verification of (19) across
all 6 unisolvent (a, b) interpolation points for d = 2, 3, 4, 5, 6, 7, 8 (7 values of d, performed in
verify_zero_float.py, Certificate 2) establishes (19) identically for every integer d ≥2 and
all a, b ∈R, p ∈(0, 1).
Finally, expanding the right-hand side of (20) matches (18)–(19) term by term (machine-
verified universally over Z after clearing denominators by 8d(d −1)2 in Lean 4.36.0 theorem
bell_two_square_master_sos). Setting both squared linear forms to zero yields (21), where
(d −1)a∗(d) + d =
2d2
3d−2 > 0, giving G1,2 > 0 and exact ratio −3(d−2)
4d
. Clearly −3(d−2)
4d
<
−1
2 ⇐⇒3(d −2) > 2d ⇐⇒d ≥7.
10


Table 1: Exact curvature laws across dimensions d = 2, . . . , 8 for Cartan pinchings Cd ⊂Md(C).
Exact matrix evaluations (including 6-point polynomial verification of (18)–(19)) are certified in
verify_zero_float.py for d = 2, . . . , 8; the cleared-denominator algebraic and SOS identities
are proved universally over Z in Lean 4.36.0.
d
Single E0 −id
Popa MUB (p = 1
2)
Unassisted jump
Bell ( 3
2×) jump
a∗(d)
b∗(d)
2
+1
+1/2
0
0
0
1
3
+5/6
+5/12
−1/6
−1/4
−3/14
3/7
4
+3/4
+3/8
−1/4
−3/8
−4/15
4/15
5
+7/10
+7/20
−3/10
−9/20
−15/52
5/26
6
+2/3
+1/3
−1/3
−1/2
−3/10
3/20
7
+9/14
+9/28
−5/14
−15/28 < −1/2
−35/114
7/57
8
+5/8
+5/16
−3/8
−9/16 < −1/2
−24/77
8/77
∞
+1/2
+1/4
−1/2
−3/4
−1/3
0
2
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
Hilbert-space dimension d
−0.75
−0.50
−0.25
0.00
0.25
0.50
0.75
1.00
Bakry–Émery curvature κ
d = 7: −15
28 < −1
2
d = 2: κ = 0 (no neg. jump)
(a) Exact Dimensional Dichotomy & 3
2-Ancilla Amplification
Unassisted floor −1/2
Ancilla asymptote −3/4
Single 0 −id: 1
2 + 1
d
Popa MUB (p = 1
2): 1
4 + 1
2d
Unassisted jump: −d −2
2d
Ancilla (3
2 × ) jump: −3(d −2)
4d
0.0
0.1
0.2
0.3
0.4
0.5
0.6
Twist angle θ
−0.2
0.0
0.2
0.4
0.6
0.8
Curvature / spectral gap (d = 3)
(b) Discontinuous Jump at θ = 0 + & Carlen–Maas Sign-Flip (d = 3)
Spectral gap λ1(θ) > 0
Unassisted witness (Hstar) →−1/6
Bell witness (J3 −I3) →−1/4
θ = 0 single 0: +5/6
Exact Cayley BE (t = 1
20, 1
10)
Exact unassisted κCM < −1/25
Figure 1: (a) Exact dimensional dichotomy and 3
2-ancilla amplification for Cartan pinchings
across d = 2, . . . , 12, showing the d = 7 crossing below the unassisted −1
2 floor. (b) Finite-angle
trajectory in d = 3 contrasting strictly positive spectral gap λ1(Lθ) > 0 against discontinuous
jumps at θ = 0+, exact Cayley-rational Bakry–Émery witnesses (t = 1
20, 1
10), and the certified
negative unassisted Carlen–Maas witness (κCM < −1
25).
Remark 5.2 (Non-Abelian Factors and Hermitian Ancilla Witness). Numerical exact Schur-
complement optimization on the non-Abelian matrix factors N = M2(C)⊗I2 ⊂M4(C) (for both
H = SWAP and random H) and N = M3(C) ⊗I2 ⊂M6(C) gives lim supθ→0+ κcb
BE(Lp,θ) ≤−3
8
independently of p ∈{0.1, 0.3, 0.5}, again matching 3
2 times the unassisted slow-mode bound
−1
4 = −1
2 + 1
22 . Even restricting the ancilla witness in d = 3 (H = J3 −I3, θ = 0.05) to Hermitian
operators X = X∗∈M3(C) ⊗M3(C) numerically yields κsa,cb
BE
≤−0.1927 < −1
6.
6
Finite-Angle Cayley Witnesses and Negative Unassisted
Carlen–Maas Curvature
Let A :=

0 1 1
−1 0 0
−1 0 0

∈so(3, Z). Since A3 = −2A, the Cayley transform
Ut := (I3 −tA)(I3 + tA)−1 = I3 −
2t
1 + 2t2 A +
2t2
1 + 2t2 A2 ∈SO(3, Q)
(23)
11


is an exact rational proper orthogonal matrix for every t ∈Q. Set Lt := 1
2(Ediag −id) + 1
2(AdUt ◦
Ediag ◦AdUT
t −id) on M3(C), and take the real-symmetric witness
Xt :=



0
t
−t
t
−1
0
−t
0
1


.
Theorem 6.1 (Certified Finite-Angle Bakry–Émery and Unassisted Carlen–Maas Negativity).
For the rational orthogonal mixture Lt on M3(C) and the generating Cartan twists Lp,θ of
Theorem 4.1(iii):
(i) Finite-Angle Bakry–Émery Witnesses: At pure state |v⟩=
1
√
2(0, 1, −1)T and Her-
mitian observable Xt:
⟨v|Γ
L1/20
2
(X1/20)|v⟩
⟨v|Γ
L1/20
1
(X1/20)|v⟩
= −12,865
80,802 ≈−0.159216 < −3
20,
⟨v|Γ
L1/10
2
(X1/10)|v⟩
⟨v|Γ
L1/10
1
(X1/10)|v⟩
= −715
5,202 ≈−0.137447 < −1
8.
(ii) Exact Unassisted Carlen–Maas Negative Curvature: At t = 1
20, full-rank density
matrix
ρ := 3
4|v⟩⟨v| + 1
12I3 =



1/12
0
0
0
11/24
−3/8
0
−3/8
11/24



(exact eigenvalues λ0 =
5
6, λ1 = λ2 =
1
12, ratio
λ0
λ1 = 10), and Hermitian tangent
Ψ := X1/20, the exact Carlen–Maas metric and Ricci forms are rational polynomials in
u :=
1
ln 10:
Aρ(Ψ, Ψ) =
1
4800 +
9
1600 u,
(24)
Bρ(Ψ, Ψ) =
1817
7,718,400 −
39,997
28,729,600 u +
399,609
287,296,000 u2.
(25)
Since 10 =
 1+1/3
1−1/3
3 1+1/9
1−1/9 implies ln 10 = 6 artanh(1
3) + 2 artanh(1
9) ∈
 23025
10000, 23026
10000
, for
every u ∈
10000
23026, 10000
23025
 we have Aρ(Ψ, Ψ) > 0 and 25 Bρ(Ψ, Ψ) + Aρ(Ψ, Ψ) < 0. Hence
κCM(L1/20) ≤Bρ(Ψ, Ψ)
Aρ(Ψ, Ψ) ≈−0.040306 < −1
25 < 0.
(26)
(iii) Self-Contained One-Qubit Ancilla Collapse and Contrast with CMLSI: For every
tracial GNS-symmetric generator L on Md(C), κCM(L ⊗idM2) ≤κsa
BE(L). Consequently,
for the star-graph Cartan twists Lp,θ of Theorem 4.1(iii), lim supθ→0+ κCM(Lp,θ ⊗idM2) ≤
−d−2
2d < 0 for every d ≥3 and p ∈(0, 1), even though for sufficiently small θ > 0 (and for
L1/20) these generating twists are ergodic finite-dimensional GNS-symmetric QMS with
strictly positive spectral gap λ1 > 0 and strictly positive αCMLSI > 0 [9, 1].
Proof. Part (i) is verified directly by exact rational matrix arithmetic in verify_zero_float.py
(Certificate 3). For (ii), write Ediag(X) −X = −1
2
P2
k=0[Pk, [Pk, X]] with real rank-1 projections
Pk = |k⟩⟨k|, so L1/20 has the six real symmetric jump operators
1
√
2Pk,
1
√
2U1/20PkUT
1/20. In the
12


orthonormal eigenbasis Q of ρ, differentiating Mρ(Y ) =
R 1
0 ρsY ρ1−s ds via the Daleckii–Krein
formula gives
QT (DM)ρ[H](Y )Q

ab =
2
X
c=0

Λ[1](λa, λc; λb) ˜Hac ˜Ycb + Λ[1](λc, λb; λa) ˜Yac ˜Hcb

,
where Λ[1](x, y; z) =
Λ(x,z)−Λ(y,z)
x−y
for x̸ = y, Λ[1](x, x; x) =
1
2, Λ[1](λ0, λ0; λ1) = u −
9
10u2,
and Λ[1](λ1, λ1; λ0) = 9u2 −u. Using the unnormalized integer eigenbasis S =
 0 1 0
1 0 1
−1 0 1

with
metric weights w = (1
2, 1, 1
2) eliminates
√
2 completely and yields (24)–(25) in pure Q[u].
Clearing denominators by L = 173,239,488,000 gives Q(u) := L(25B + A) = 1,055,655,685 −
5,055,075,630u+6,024,105,675u2. Since the leading coefficient is positive, convexity on [ulo, uhi] =
[ 10000
23026, 10000
23025] is proved by the exact identity
530,173,650 Q(u) + 6,024,105,675 (10000 −23025u)(23026u −10000)
= 94,093,006,611,100,500 u −42,729,739,840,299,750,
whose right-hand side is strictly negative at uhi (verified universally over Z in Lean 4.36.0
theorem carlen_maas_unassisted_strictly_negative).
For (iii), to verify κCM(L ⊗idM2) ≤κsa
BE(L) directly (cf. [4]), take any full-rank state σ > 0
on Md(C) and any Hermitian X = X∗∈Md(C) with Tr(σ ΓL
1 (X)) > 0. On Md(C) ⊗M2(C), set
ρϵ :=
1
1+ϵσ ⊗|0⟩⟨0| +
ϵ
1+ϵσ ⊗|1⟩⟨1| (ϵ > 0) and Ψ := X ⊗σx. For every jump operator Vj ⊗I2,
[Vj ⊗I2, Ψ] = [Vj, X] ⊗σx is purely off-diagonal across |0⟩⟨1| and |1⟩⟨0|. Since Λ
 λa
1+ϵ, ϵλb
1+ϵ
 =
λa
ln(1/ϵ)+O
(ln 1
ϵ)−2 as ϵ →0+, the logarithmic mean Mρϵ acts on [Vj, X]⊗|0⟩⟨1| asymptotically as
1
ln(1/ϵ) σ [Vj, X]⊗|0⟩⟨1| (and on |1⟩⟨0| as
1
ln(1/ϵ) [Vj, X]σ⊗|1⟩⟨0|). Taking the trace against Ψ gives
limϵ→0+ ln(1/ϵ) Aρϵ(Ψ, Ψ) = 2 Tr(σ ΓL
1 (X)) and, by the same asymptotic expansion applied to
L(KρϵΨ) and (DK)ρϵ[Lρϵ](Ψ) (where ∂1Λ(λa, ϵλb) ∼
1
ln(1/ϵ) while ∂2Λ(λa, ϵλb) = O(ϵ−1(ln 1
ϵ)−2)
multiplies ϵLσ to give O((ln 1
ϵ)−2)), limϵ→0+ ln(1/ϵ) Bρϵ(Ψ, Ψ) = 2 Tr(σ ΓL
2 (X)). Taking the
infimum over σ and X yields κCM(L ⊗idM2) ≤κsa
BE(L). Finally, for Hstar (connected star graph)
at small θ > 0 (and for U1/20), the algebra generated by Ediag and Eθ has trivial commutant CId,
so Lp,θ is ergodic with λ1 > 0 and αCMLSI > 0 [9, 1].
7
Non-Abelian Gauge Subgroups and Synergy with 4D D4 Yang–
Mills Blocking
Finite-group gauge averaging illustrates Theorems 3.1–5.1 and Proposition 4.3 directly (Figure 2):
• Normal-Subgroup Popa Square A4 = V4 ⋊C3 ∼= 2T/{±1}: In the 3D irreducible repre-
sentation of the tetrahedral rotation group A4 (the SO(3) quotient of the binary tetrahedral
subgroup 2T ⊂SU(2)), V4 is normal and V4 ∩C3 = {e}. The commutant expectations
EV ′
4 (diagonal matrices) and EC′
3 (circulant matrices) satisfy EV ′
4EC′
3 = EC′
3EV ′
4 = τ(·)I3. By
Theorem 3.1, L1/2 =
1
2(EV ′
4 + EC′
3) −id preserves strict positivity with exact curvature
κcb
BE(L1/2) = 5
12.
• Exact Zero-Curvature Saturation in S3 Reflections and Frustrated A4 Axes: In the
left-regular representation of S3 (d = 6), pairing the two non-commuting order-2 reflection
subgroups H1 = {e, (01)} and H2 = {e, (12)} falls under Proposition 4.3, guaranteeing κcb
BE ≥0
globally. Moreover, the explicit Hermitian diagonal witness X = diag(0, 1, −1, 2, −2, 0) at
|e⟩satisfies ⟨e|Γ1(X)|e⟩= 1
4 > 0 and ⟨e|Γ2(X)|e⟩= 0 (certified in verify_zero_float.py,
Certificate 6), proving κsa
BE = κcb
BE = 0 exactly despite spectral gap λ1 = 1
4. Pairing two
non-commuting order-3 axes Ca
3, Cb
3 ≤A4 drops curvature from
5
12 to κcb
BE ≈0.1096 (exact
λ1 = 1
3).
13


0.0
0.2
0.4
0.6
0.8
1.0
Mixing weight p ∈(0, 1)
−0.4
−0.2
0.0
0.2
0.4
Complete Bakry–Émery curvature κcb
BE
(a) Weight-Protected Popa Squares vs Weight-Independent Jumps
Popa square A4 = V4 ⋊C3: min(p, 1 −p)5
6
Popa square M2 ⊗I2, I2 ⊗M2: min(p, 1 −p)3
4
Non-comm. Cartan d = 3 (unassisted): −1
6
Non-comm. Cartan d = 3 (Bell): −1
4
Non-comm. M2 ⊗I2 or d = 4 (Bell): −3
8
Single diag (d = 3)
A4 = V4⋊C3 (Popa)
M2⊗I2, I2⊗M2 (Popa)
A4: Ca
3 + Cb
3
S3: H1 + H2 (refl.)
Cartan d = 3 (unass.)
Cartan d = 3 (Bell)
M2⊗I2 twist (Bell)
Cartan d = 7 (Bell)
−0.6
−0.4
−0.2
0.0
0.2
0.4
0.6
0.8
Curvature κBE (p = 1/2)
+0.833
+0.417
+0.375
+0.110
+0.000
-0.167
-0.250
-0.375
-0.536
(b) Structural Landscape: Popa Squares vs Non-Commuting Frustration
Figure 2: (a) Weight-dependent Popa protection (min(p, 1−p)κ0 > 0) versus weight-independent
negative curvature jumps for non-commuting conditional expectations. (b) Structural landscape
at p = 1
2 spanning Popa squares (A4 = V4 ⋊C3, M2 ⊗I2 + I2 ⊗M2), finite-group non-commuting
pairs (A4 : Ca
3 + Cb
3, S3 : H1 + H2), and Cartan/factor twists.
• Structural Implication for 4D D4 Lattice Yang–Mills RG: Recent reflection-positive
renormalization-group blocking constructions on the 4D D4 lattice—specifically the anisotropic
Osterwalder–Schrader blocking kernel QOS(κt, κs) on D4 →2D∗
4 →2D4 [7] and W(F4) optical
super-decoupling [8]—enforce exact orthogonality and Schur-lemma decoupling between
blocked and fluctuation sectors. Theorem 3.1 explains at the operator-algebraic level why
commuting-square (normal/orthogonal) blocking hierarchies preserve strictly positive complete
curvature without negative interference (C12 ≥0), whereas non-commuting overlapping
projections with Rmax > 1 in non-Abelian 2T/SU(2) gauge sectors can generate O(1) negative
Bakry–Émery and Carlen–Maas curvature interference even while maintaining a positive
spectral gap and CMLSI.
8
Formal Verification Scope and Open Problems
All algebraic identities, SOS certificates, and finite-dimensional rational matrix witnesses are
independently verified in two reproducible layers hosted in the companion MIT repository:
1. Standalone Lean 4.36.0 (lean/CondExpCurvatureJump.lean):
Strictly Init-only (zero
Mathlib imports), compiling under lean -DwarningAsError=true with 0 sorry and 0
warnings. Rather than formalizing noncommutative von Neumann algebras or Daleckii–Krein
operator calculus inside Lean, this module proves universally over Z the exact cleared-
denominator algebraic, SOS, discriminant, and interval inequalities underlying our theo-
rems:
variance_splitting_int, universal_minus_one_shift_int, fast_mode_monotonicity,
cartan_dimensional_dichotomy, unassisted_strictly_decreasing, bell_two_square_master_
sos,
bell_sos_nonneg,
bell_exact_attainment_all_d,
bell_three_halves_amplification,
bell_minus_half_crossing,
popa_protection_lower_bound,
qubit_discriminant_nonneg,
reflection_pair_three_square_sos, finite_theta_cayley_be_negative, and carlen_maas_
unassisted_strictly_negative.
2. AST-Audited Zero-Float Python Certifier (verify/verify_zero_float.py): Enforces a
self-AST ban on float, complex, math, numpy, and scipy (ZERO_FLOAT_AST_CLEAN, deterministic
certificate SHA-256 483f59cef152ab660f72d676edf4814b41910114d0a911a3a753b0198ed22f42).
Across six exact matrix certificates (cert_1–cert_6), it certifies: (1) unassisted star-graph
jumps −d−2
2d (d = 2, . . . , 8, three weights p); (2) full 6-point unisolvent polynomial verification
14


of (18)–(19) plus off-optimal c and optimal attainment −3(d−2)
4d
(d = 2, . . . , 8, three weights
p); (3) finite-angle Cayley Bakry–Émery ratios −12865
80802 (t = 1
20) and −715
5202 (t = 1
10); (4) exact
rational Daleckii–Krein polynomials (24)–(25), artanh bracket on ln 10, and κCM(L1/20) <
−1
25; (5) Popa commuting squares and exact C12 identities for A4 = V4 ⋊C3 ( 5
12), M2 ⊗I2 +
I2 ⊗M2 (exact Bell saturation 3
8), and Walsh–Hadamard d = 4 (3
8); and (6) the three-square
reflection SOS (16) on M2 ⊕C and S3 (with exact λ1 = 1
4 and exact zero-curvature witness),
A4 : Ca
3 + Cb
3 exact λ1 = 1
3, and the d = 2 rational Pythagorean Popa square identity ( 9
25, 16
25).
Open Problems.
Theorem 3.1 and Proposition 4.3 hold in full generality for arbitrary tracial
von Neumann algebras, while Theorems 4.1, 5.1, and 6.1 establish sharp upper bounds via
explicit witnesses. Three questions remain open:
(1) Universal Floor Conjecture: Does every convex combination PK
r=1 pr(Er −id) of tracial
conditional expectations satisfy κsa
BE > −1
2 and κcb
BE > −3
4 across all finite-dimensional
C∗-algebras?
(2) Exact Small-Angle Limit of Unassisted κCM: Theorem 6.1 proves κCM(L1/20) < −1
25 in
d = 3; determining the exact infimum lim infθ→0+ κCM(Lp,θ) over all full-rank states ρ
remains open.
(3) General Subalgebra 3
2-Amplification: Does the exact 3
2 ancilla-amplification ratio proved for
Cartan pinchings and numerically observed for Mn ⊗I2 (−1
4 →−3
8) extend universally to
arbitrary inclusions N ⊂M with Rmax > 1?
References
[1] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci curvature
bounded below, Adv. Math. 394 (2022), 108129.
[2] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov semigroups
with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[3] E. A. Carlen and J. Maas, Non-commutative calculus, optimal transport and functional inequalities
in dissipative quantum systems, J. Stat. Phys. 178 (2020), 319–378.
[4] L. Eriksson, Universal one-qubit ancilla collapse of quantum entropic Ricci curvature, AIRR preprint
ARR-2026-4K24A83R019AAV62 (2026).
[5] L. Eriksson, Finite-dimensional sub-Riemannian Ricci curvature collapse in quantum Markov
semigroups, AIRR preprint ARR-2026-38JKF29N1Z8SYSCW (2026).
[6] L. Eriksson, Universal positive entropic Ricci curvature for finite-dimensional quantum conditional
expectations, AIRR preprint ARR-2026-162R2GHEFM9ZG8S4 (2026).
[7] L. Eriksson, Anisotropic reflection-positive QOS renormalization-group blocking kernels on the D4
lattice, AIRR preprint ARR-2026-6MV7WB72BQ88N8AJ (2026).
[8] L. Eriksson, W(F4) optical super-decoupling and O(a4) Schur protection on the D4 lattice, AIRR
preprint ARR-2026-4342F6H37V88P8B8 (2026).
[9] L. Gao, M. Junge, and N. LaRacuente, Fisher information and logarithmic Sobolev inequality for
matrix-valued functions, Ann. Henri Poincaré 21 (2020), 3409–3478.
[10] S. Popa, Orthogonal pairs of ∗-subalgebras in finite von Neumann algebras, J. Operator Theory 9
(1983), 253–268.
[11] M. Wirth, A noncommutative transport metric and symmetric quantum Markov semigroups as
gradient flows of the entropy, J. Funct. Anal. 282 (2022), 109427.
15


[12] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups, Comm. Math.
Phys. 397 (2023), 795–824.
16

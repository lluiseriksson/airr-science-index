# Irreducibly Coherent Positive Hamiltonian Healing, Exact Dimensional Phase Transitions of Davies Path/Cycle/Star Curvature, and the KMS Entropic-Bakry-Emery Thermal Sign-Chasm

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6MT5W3ZHWR807SHW/](https://airr.science/papers/ARR-2026-6MT5W3ZHWR807SHW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6MT5W3ZHWR807SHW/ARR-2026-6MT5W3ZHWR807SHW-v1.pdf](https://airr.science/papers/ARR-2026-6MT5W3ZHWR807SHW/ARR-2026-6MT5W3ZHWR807SHW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6MT5W3ZHWR807SHW` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, GKSL gauge classification, irreducibly coherent Hamiltonian healing, quantum Markov semigroups, Davies generators, dimensional phase transition, star trees, Carlen-Maas entropic curvature, KMS logarithmic gradient estimate, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.70/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266mt5w3zhwr807shw.v1](https://n2t.net/ark:/77985/a1arr20266mt5w3zhwr807shw.v1)

## How to Cite

> Lluis Eriksson (2026). Irreducibly Coherent Positive Hamiltonian Healing, Exact Dimensional Phase Transitions of Davies Path/Cycle/Star Curvature, and the KMS Entropic-Bakry-Emery Thermal Sign-Chasm. AIRR.SCIENCE, ARR-2026-6MT5W3ZHWR807SHW (v1). https://airr.science/papers/ARR-2026-6MT5W3ZHWR807SHW/

```bibtex
@article{arr_2026_6mt5w3zhwr807shw,
  author  = {Lluis Eriksson},
  title   = {{Irreducibly Coherent Positive Hamiltonian Healing, Exact Dimensional Phase Transitions of Davies Path/Cycle/Star Curvature, and the KMS Entropic-Bakry-Emery Thermal Sign-Chasm}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6MT5W3ZHWR807SHW (v1)},
  url     = {https://airr.science/papers/ARR-2026-6MT5W3ZHWR807SHW/},
}
```

## Abstract

We resolve all three open problems posed in ARR-2026-6SB2173Z9888AVC0 concerning the complete Bakry-Emery Ricci curvature kappa_BE^cb(L) of finite-dimensional Gorini-Kossakowski-Sudarshan-Lindblad (GKSL) quantum Markov semigroups and its relationship to KMS-entropic curvature. First (Theorems 2.1-3.1), we establish an exact if-and-only-if characterization of GKSL gauge reducibility: a traceless-jump representation ({L_a}_{a=1}^m, H_can) admits a purely dissipative equivalent representation (H' = 0) under gauge shifts L'_a = sum_b U_{ab} L_b + c_a I if and only if H_can in H_gauge(L):= span_R{i(z L_a^* - zbar L_a)}. We then construct an explicit 4-dimensional, 4-jump family whose coherent Hamiltonian H_heal = eps (I_2 otimes sigma_y) is strictly Hilbert-Schmidt orthogonal to H_gauge(L) (hence irreducibly coherent), yet heals kappa_BE^cb(L_0) = kappa_BE^cb(L_{-H_heal}) = -infty to arbitrarily large strictly positive complete curvature kappa_BE^cb(L_{+H_heal}) > M > 0 via chiral annihilation sigma_x + i sigma_y = 2 E_{01} inside an upper-triangular Toeplitz subalgebra, resolving Open Problem 1. Second (Theorem 4.1), resolving Open Problem 2 in the negative, we show that nearest-neighbor thermal Glauber chains P_d (w_{i,i+1} = b >= a = w_{i+1,i} > 0) do not remain positively curved for all d >= 3; instead, they exhibit an exact dimensional phase transition governed by the universal boundary Schur law kappa^(0)(P_d; a, b) = ((6 - d)/(2(d + 2))) b for every d >= 3, the exact quadratic law kappa_BE^cb(P_4; a, b) = (4a + b - sqrt(4a^2 + 8ab + b^2))/12 > 0, an interior affine nullvector forcing kappa_BE^cb(P_d) <= 0 for all d >= 5 (with exact kappa_BE^cb(P_5) = kappa_BE^cb(P_6) = 0), and strict negativity kappa_BE^cb(P_d; a, b) <= ((6 - d)/(2(d + 2))) b < 0 for all d >= 7 -- even at infinite temperature (a = b = 1/2), yielding an extreme quantum-classical separation against classical CD(0, infty) and Erbar-Maas curvature kappa_EM(P_d) >= 0. Third (Theorem 5.1), we classify symmetric cycles C_d (7/12 at d=3, 1/4 at d=4, <= 0 for all d >= 5) and prove by exact S_{d-1}/S_{d-2} fixed-size reduction the global all-d formula for symmetric star trees S_d: kappa_BE^cb(L_{S_d}) = -d(d^2 - 4d + 2)/(4(d^2 - 2d + 2)) = (4-d)/4 - (d-2)^2/(2(d^2-2d+2)) ~ -d/4 -> -infty for every d >= 3. Fourth (Theorem 6.1), establishing the KMS sign-chasm of Open Problem 3 on all diagonal states, we prove via pure concavity of the logarithmic mean theta(u, v) that the Carlen-Maas / Wirth-Zhang KMS-logarithmic coherent gradient estimate kappa_{GE_log}^coh for the Heat-Bath Davies generator L_HB(p) on K_d satisfies kappa_{GE_log}^{(a,b)}(r) >= (1 - p_a - p_b)/2 + lambda_{ab} theta(p_a, p_b)/(2 E_{ab}(r)) > 0 for all d >= 2 and all p, r in Delta_{d-1}^circ. In K_3^HB, inf_r kappa_{GE_log}^coh(r) approaches +1/2 along every fixed linear ray p_1/p_2 = r > 0 (opening a ray sign-chasm >= 3/5 against kappa_BE^cb <= -1/10) and approaches 1/(2k) along every power-law Gibbs curve p ~ (1, x, x^k) (k > 1; +1/4 at equispaced levels k = 2, opening a 3/4 sign-chasm against kappa_BE^cb -> -1/2, while k = 1 recovers the r = 1 ray chasm 3/5). All core algebraic identities, all-d Schur reductions, and positivity bounds are machine-checked in standalone zero-Mathlib Lean 4.36.0 (18 theorems, -DwarningAsError=true, zero sorry) and paired with an AST-audited zero-float Q(i) verification suite (5 suites, full 64^2 and 27^2 Sylvester LDL^dagger certificates).

## Full Text

[PAGE 1]
Irreducibly Coherent Positive Hamiltonian Healing,
Exact Dimensional Phase Transitions of Davies
Path/Cycle/Star Curvature, and the KMS
Entropic–Bakry–Émery Thermal Sign-Chasm
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 7, 2026
Abstract
We resolve all three open problems posed in ARR-2026-6SB2173Z9888AVC0 concerning
the complete Bakry–Émery Ricci curvature κcb
BE(L) of finite-dimensional Gorini–Kossakowski–
Sudarshan–Lindblad (GKSL) quantum Markov semigroups and its relationship to KMS-entropic
curvature. First (Theorems 2.1–3.1), we establish an exact if-and-only-if characterization of
GKSL gauge reducibility: a traceless-jump representation ({La}m
a=1, Hcan) admits a purely
dissipative equivalent representation (H′ = 0) under gauge shifts L′
a = P
b UabLb + caI if and
only if Hcan ∈Hgauge(L) := spanR{i(zL∗
a−¯zLa)}. We then construct an explicit 4-dimensional,
4-jump family whose coherent Hamiltonian Hheal = ε(I2 ⊗σy) is strictly Hilbert–Schmidt
orthogonal to Hgauge(L) (hence irreducibly coherent), yet heals κcb
BE(L0) = κcb
BE(L−Hheal) = −∞
to arbitrarily large strictly positive complete curvature κcb
BE(L+Hheal) > M > 0 via chiral
annihilation σx + iσy = 2E01 inside an upper-triangular Toeplitz subalgebra, resolving Open
Problem 1. Second (Theorem 4.1), resolving Open Problem 2 in the negative, we show that
nearest-neighbor thermal Glauber chains Pd (wi,i+1 = b ≥a = wi+1,i > 0) do not remain
positively curved for all d ≥3; instead, they exhibit an exact dimensional phase transition
governed by the universal boundary Schur law κ(0)(Pd; a, b) =
6−d
2(d+2) b for every d ≥3, the
exact quadratic law κcb
BE(P4; a, b) = 4a+b−
√
4a2+8ab+b2
12
> 0, an interior affine nullvector forcing
κcb
BE(Pd) ≤0 for all d ≥5 (with exact κcb
BE(P5) = κcb
BE(P6) = 0), and strict negativity
κcb
BE(Pd; a, b) ≤
6−d
2(d+2)b < 0 for all d ≥7—even at infinite temperature (a = b = 1
2), yielding an
extreme quantum–classical separation against classical CD(0, ∞) and Erbar–Maas curvature
κEM(Pd) ≥0. Third (Theorem 5.1), we classify symmetric cycles Cd ( 7
12 at d = 3, 1
4 at d = 4,
≤0 for all d ≥5) and prove by exact Sd−1/Sd−2 fixed-size reduction the global all-d formula
for symmetric star trees Sd: κcb
BE(LSd) = −d(d2−4d+2)
4(d2−2d+2) = 4−d
4
−
(d−2)2
2(d2−2d+2) ∼−d
4 →−∞for
every d ≥3. Fourth (Theorem 6.1), establishing the KMS sign-chasm of Open Problem 3
on all diagonal states, we prove via pure concavity of the logarithmic mean θ(u, v) that the
Carlen–Maas / Wirth–Zhang KMS-logarithmic coherent gradient estimate κcoh
GElog for the Heat-
Bath Davies generator LHB(p) on Kd satisfies κ(a,b)
GElog(r) ≥1−pa−pb
2
+ λabθ(pa,pb)
2Eab(r)
> 0 for all
d ≥2 and all p, r ∈∆◦
d−1. In KHB
3
, infr κcoh
GElog(r) approaches + 1
2 along every fixed linear ray
p1/p2 = r > 0 (opening a ray sign-chasm ≥3
5 against κcb
BE ≤−1
10) and approaches
1
2k along
every power-law Gibbs curve p ∝(1, x, xk) (k > 1; + 1
4 at equispaced levels k = 2, opening a 3
4
sign-chasm against κcb
BE →−1
2, while k = 1 recovers the r = 1 ray chasm 3
5). All core algebraic
identities, all-d Schur reductions, and positivity bounds are machine-checked in standalone
zero-Mathlib Lean 4.36.0 (18 theorems, -DwarningAsError=true, zero sorry) and paired with
an AST-audited zero-float Q(i) verification suite (5 suites, full 642 and 272 Sylvester LDL†
certificates).
1
AIRR.SCIENCE  ·  ARR-2026-6MT5W3ZHWR807SHW v1  [math.OA]  7 Dec 2026


--- PAGE BREAK ---

[PAGE 2]
1
Introduction
The complete Bakry–Émery curvature κcb
BE(L) of a finite-dimensional quantum Markov semigroup
(QMS) Pt = etL on Md(C)—defined via complete positivity of the second carré du champ
Γ2 ≥κΓ—is a primary algebraic route to dimension-free complete modified logarithmic Sobolev
inequalities (CMLSI), rapid thermalization, and quantum transport bounds [1, 3, 7, 9, 2]. In [6]
(ARR-2026-6SB2173Z9888AVC0), extending the self-adjoint double-commutator closure criterion of
[5] (ARR-2026-66QFBXGVM58MPV18) to general non-Hermitian GKSL generators L(X) = i[H, X] +
Pm
a=1(L∗
aXLa −1
2{L∗
aLa, X}), the universal commutator-closure criterion was proved:
κcb
BE(L) > −∞⇐⇒[K, La] ∈S2(L) := spanC{Id, Lb, LbLc}
(∀a = 1, . . . , m),
(1)
where K := 1
2
Pm
a=1 L∗
aLa + iH is the non-Hermitian effective Hamiltonian. That work left three
sharp structural questions open:
(OP1) Strictly positive coherent Hamiltonian healing: Can a dissipator with κcb
BE(L0) = −∞be
healed by a coherent Hamiltonian H = H∗not merely to finite negative curvature (as in
[6, Corollary 3.4]), but to strictly positive complete curvature κcb
BE(LH) > 0—and can this
occur irreducibly, without H being absorbable into a GKSL gauge shift La 7→La + caI?
(OP2) All-d Connectivity Paradox for nearest-neighbor chains Pd: Given that κcb
BE(LGl
P3(β)) =
3
10
e−β
1+e−β > 0 for all β ≥0 and κcb
BE(LGl
P4) > 0 at e−β = 1
10 (while adding the shortcut edge
to form K3 triggers negative collapse to −1
2), does κcb
BE(LGl
Pd(β)) > 0 persist for every d ≥3
and every β ∈[0, ∞)?
(OP3) KMS-entropic regularization of thermal negative curvature: Does the Carlen–Maas / Wirth–
Zhang KMS-logarithmic entropic Ricci curvature κGElog share the low-temperature negative
collapse and T = 0 essential singularity of κcb
BE(LHB(p)) on Kd, or does logarithmic transport
open a strict sign-chasm between the two notions?
In this paper we resolve (OP1) and (OP2) completely and establish the KMS sign-chasm of
(OP3) on all diagonal states (with full non-diagonal states formulated in Section 7), revealing
unexpected geometric phenomena in each direction:
• Resolution of (OP1) — Irreducibly coherent arbitrarily large positive healing
(Section 3): We prove an exact iff gauge-classification theorem (Theorem 2.1) distinguishing
gauge-absorbable Hamiltonians H ∈Hgauge(L) from irreducibly coherent ones (H /∈Hgauge(L)).
We then construct an explicit 4-dimensional, 4-jump family (L1 = σx ⊗(I2 + εE01), L2 =
σz ⊗(I2 + εE01), L3 = √g(σy ⊗E01), L4 =
√
h(σy ⊗I2), Hheal = ε(I2 ⊗σy)) satisfying
Hheal ⊥Hgauge(L) identically, κcb
BE(L0) = κcb
BE(L−Hheal) = −∞for all ε̸ = 0, and smooth
rank-preserving convergence κcb
BE(L+Hheal(ε)) →+g
2 as ε →0+ for all g ∈(0, 4] and h > 0
(Theorem 3.1). By homogeneous rescaling, arbitrarily large strictly positive complete curvature
κcb
BE > M can be created from −∞by an irreducibly coherent Hamiltonian.
• Resolution of (OP2) — Exact dimensional phase transition of Pd, cycles Cd, and
stars Sd (Sections 4–5): Contrary to the naive all-d positivity expectation, nearest-neighbor
Glauber chains Pd (wi,i+1 = b ≥a = wi+1,i > 0) undergo a sharp dimensional phase
transition (Theorem 4.1): strictly positive for d = 3, 4 (with exact closed form κcb
BE(P4; a, b) =
4a+b−
√
4a2+8ab+b2
12
), identically zero at d = 5, 6 via a universal interior affine nullvector f =
(2, 1, 0, −1, −2), and strictly negative for every d ≥7 via the exact all-d boundary Schur law
κ(0)(Pd; a, b) =
6−d
2(d+2) b < 0. Even at infinite temperature (a = b = 1
2), this produces an extreme
quantum–classical separation: the classical symmetric random walk on Pd satisfies CD(0, ∞)
and Erbar–Maas curvature κEM(Pd) ≥0 for every d [4], yet its quantum Davies lifting violates
BEcb(0) for every d ≥7. Completing the graph-family atlas (Theorem 5.1), symmetric cycles
satisfy κcb
BE(C3) = 7
12, κcb
BE(C4) = 1
4, and κcb
BE(Cd) ≤0 (= 0 certified d = 5..8) for d ≥5, while
2


--- PAGE BREAK ---

[PAGE 3]
Table 1: Verification boundary between analytical proofs in this paper (including Appendix A),
Layer-1 Lean 4.36.0 formalization (Init-only, 18 theorems, -DwarningAsError=true), and Layer-
2 zero-float Q(i) verification.
Result
Analytical Proof (Paper)
Lean 4.36.0 (Layer 1)
Zero-Float Q(i) (Layer
2)
Thms. 2.1–3.1 (Gauge
iff & irreducible posi-
tive healing d = 4)
Complete iff gauge theorem + 4-
line Toeplitz proof + 8-dim per-
sistent kernel & exact ε = 0 U(1)
spectrum
Thms. 1–4, 18 (GKSL shift
inv., σx ± iσy, H ⊥Hgauge,
closure, ε = 0 qh(2) > 0)
Suite 1:
full 642
Q(i)
PSD brackets (> 0), −∞
certs,
rank(Q1)
=
16,
rank(Q2|ker Q1) = 12
Thm. 4.1 (Pd dimen-
sional phase transition
& P4 law)
All-d boundary Schur
6−d
2(d+2)b, ex-
act 6×6 P4 Schur, all-d ≥5 affine
nullvec
Thms. 5–9, 17 (all-d Schur,
sign trichotomy,
P4
4 × 4
minors/Schur/enclosure, affine
Γ2 = 0)
Suite 2: full 642 P4 brack-
ets; global U(1)d exact
P5, P6 = 0 and P7, P8 < 0
Thm. 5.1 (Cycles Cd &
all-d Stars Sd)
Exact C3, C4, all-d ≥5 Cd ≤
0; complete global all-d Sd via
Sd−1/Sd−2
Thms. 10–13 (all-d Sd center,
4×4 leaf det, strict dominance,
C4 Z2 4 × 4 & 2 × 2 dets)
Suites 3–4: full 272, 642
(C3, C4, S3, S4) + global
U(1)d (C5..8, S5..8)
Thm. 6.1 (KMS GElog
vs. BEcb sign-chasm)
All-d Dirichlet identity + 3-line
θ-concavity proof + K3 exact ray
(+ 1
2 ) & Gibbs (+ 1
2k ) limits
Thms. 14–16 (algebraic eq.
sum, concavity positivity step
given ˙E + E ≥Eeq, ray ≥3
5
& Gibbs k+1
2k
gaps)
Suite 5:
full 272 KHB
3
κcb
BE < 0 + exact ratio-
nal ln-bound GElog > 0
on test states
symmetric star trees Sd obey the exact global all-d law κcb
BE(Sd) = −d(d2−4d+2)
4(d2−2d+2) ∼−d
4 →−∞,
proving unbounded negative complete curvature on triangle-free trees at infinite temperature.
• Resolution of (OP3) on diagonal states — The KMS Entropic–Bakry–Émery
Thermal Sign-Chasm (Section 6): For the d-level Heat-Bath Davies generator LHB(p)
(p ∈∆◦
d−1), we derive the exact coherent Carlen–Maas Dirichlet functional Eab(r) on diagonal
states ρ = diag(r) and prove in three lines from pure concavity of the logarithmic mean θ(u, v)
that d
dtEab(r) ≥Eab(p) −Eab(r), yielding κ(a,b)
GElog(r) ≥1−pa−pb
2
+ λabθ(pa,pb)
2Eab(r)
> 0 unconditionally
for all d ≥2 and all p, r ∈∆◦
d−1 (Theorem 6.1). In KHB
3
, infr κcoh
GElog(r) approaches +1
2 along
every fixed linear ray p1/p2 = r > 0 (ray sign-chasm ≥3
5) and
1
2k along every power-law Gibbs
trajectory p ∝(1, x, xk) (k > 1; +1
4 and sign-chasm 3
4 at k = 2, while k = 1 recovers the r = 1
ray).
Table 1 documents the exact boundary between analytical proofs, Layer-1 standalone Lean 4.36.0
formalization (18 theorems), and Layer-2 zero-float Q(i) verification (5 exact suites).
2
Preliminaries and GKSL Gauge Classification
Let L : Md(C) →Md(C) be a Heisenberg-picture GKSL generator
L(X) = i[H, X] +
m
X
a=1

L∗
aXLa −1
2{L∗
aLa, X}

,
(2)
with jump operators L1, . . . , Lm ∈Md(C), Hermitian Hamiltonian H = H∗∈Md(C), and
effective Hamiltonian K =
1
2
Pm
a=1 L∗
aLa + iH.
Its first and second carré du champ forms
are Γ(X, Y ) =
1
2(L(X∗Y ) −L(X)∗Y −X∗L(Y )) =
1
2
Pm
a=1[La, X]∗[La, Y ] and Γ2(X, Y ) =
1
2(L(Γ(X, Y )) −Γ(L(X), Y ) −Γ(X, L(Y ))).
Following [7, 9, 2, 6], L satisfies the complete
Bakry–Émery gradient estimate BEcb(κ) if for every n ≥1 and X1, . . . , Xn ∈Md(C), the
block matrix [Γ2(Xi, Xj)]n
i,j=1 ≥κ[Γ(Xi, Xj)]n
i,j=1 holds in Mn(Md(C))+, with optimal curvature
κcb
BE(L) := sup{κ ∈R : BEcb(κ) holds} ∈[−∞, ∞]. By Choi positivity, BEcb(κ) is equivalent to
Q2 ≥κQ1 on Vd := Md(C) ⊗Cd, where ⟨Y ⊗w, Qk(X ⊗v)⟩= ⟨w, Γk(Y, X)v⟩(k = 1, 2, Γ1 := Γ).
Before asking whether a coherent Hamiltonian can create strictly positive complete curvature
from −∞, one must rule out gauge artifacts: a scalar shift La 7→La + caId leaves L unchanged if
and only if H is shifted compensatorily. We formalize this exact boundary.
3


--- PAGE BREAK ---

[PAGE 4]
Theorem 2.1 (Exact GKSL Gauge-Reducibility Classification). Let L be given by (2) in its
canonical traceless representation (Tr(La) = 0 for all a = 1, . . . , m, Tr(Hcan) = 0). Define the real
gauge Hamiltonian subspace
Hgauge(L) := spanR
 i(zL∗
a−¯zLa) : z ∈C, 1 ≤a ≤m
	 ⊂{A ∈Md(C) : A = A∗, Tr(A) = 0}.
(3)
Then:
(a) Under any GKSL gauge transformation (U, c) ∈U(m)×Cm mapping L′
a = Pm
b=1 UabLb +caId,
the generator L is preserved identically if and only if H transforms as
H′ = H + ∆H(U, c),
∆H(U, c) := i
2
m
X
b=1
dbL∗
b −¯dbLb
,
db :=
m
X
a=1
caUab,
(4)
up to an irrelevant real multiple of Id.
(b) L admits a purely dissipative representation (H′ = 0) under (U, c) ∈U(m) × Cm if and only
if Hcan ∈Hgauge(L).
(c) In particular, if Tr(HcanLa) = Tr(HcanL∗
a) = 0 for all a = 1, . . . , m (i.e., Hcan ⊥HS Hgauge(L))
and Hcan̸ = 0, then L is irreducibly coherent: no GKSL gauge transformation can eliminate
Hcan.
Proof. For (a), writing ˜La := P
b UabLb, unitarity of U preserves P
a ˜L∗
aX ˜La −1
2{˜L∗
a ˜La, X} =
P
b L∗
bXLb −1
2{L∗
bLb, X}. Expanding L′
a = ˜La + caId yields
(L′
a)∗XL′
a −1
2{(L′
a)∗L′
a, X} = ˜L∗
aX ˜La −1
2{˜L∗
a ˜La, X} + 1
2
ca ˜L∗
a −¯ca ˜La, X

= D˜La(X) −i
 i
2(ca ˜L∗
a −¯ca ˜La), X

(verified symbolically in Lean 4 Theorem 1). Summing over a and substituting P
a ca ˜L∗
a = P
b dbL∗
b
with db = P
a caUab shows that i[H′, X] + P
a DL′a(X) = i[H, X] + P
b DLb(X) for all X ∈Md(C)
iff H′ −H −∆H(U, c) ∈RId. Since Tr(Lb) = 0, Tr(∆H(U, c)) = 0 automatically.
For (b), as (U, c) ranges over U(m)×Cm, the vector d = U∗c ranges over all of Cm, so ∆H(U, c)
sweeps out exactly Hgauge(L). Note that the same invariance holds for variable-length isometric
GKSL gauge changes L′
a = Pm
b=1 VabLb + caId (V : Cm →Cm′, V ∗V = Im, m′ ≥m), because the
traceless Kraus span spanC{Lb} is uniquely determined by L and d = V ∗c still ranges over Cm.
Thus H′ = 0 (modulo RId) is achievable iff −Hcan ∈Hgauge(L) ⇐⇒Hcan ∈Hgauge(L). Part (c)
follows immediately since ⟨Hcan, i(zL∗
a −¯zLa)⟩HS = i(z Tr(HcanL∗
a) −¯z Tr(HcanLa)) = 0 implies
Hcan ⊥HS Hgauge(L), whence Hcan̸ = 0 =⇒Hcan /∈Hgauge(L).
Remark 2.2 (Why Gauge Orthogonality Matters). If one uses L1 = σx ⊗(I2 + εE01), L2 =
σz ⊗(I2 + εE01), L3 = √g(I2 ⊗E01), and Hheal = ε(I2 ⊗σy), then L+Hheal does attain κ > 0
from κ(L0) = −∞; however, since i(L∗
3 −L3) = +√g(I2 ⊗σy), one has Hheal ∈Hgauge(L), so
by (4) L+Hheal can be rewritten as a purely dissipative (H′ = 0) generator with shifted jump
L′
3 = √g(I2 ⊗E01) −2ε
√gI4. The construction in Section 3 completely avoids this gauge loophole.
3
Irreducibly Coherent Arbitrarily Large Positive Hamiltonian
Healing
We now resolve Open Problem 1 of [6] in the strongest possible form: creating arbitrarily
large strictly positive complete curvature from −∞using an irreducibly coherent Hamiltonian
Hheal ⊥HS Hgauge(L).
4


--- PAGE BREAK ---

[PAGE 5]
Theorem 3.1 (Irreducibly Coherent Chiral Positive Hamiltonian Healing in d = 4). For parameters
g, h > 0 and ε ∈R, consider the 4-dimensional, 4-jump GKSL family on C2 ⊗C2 with traceless
jumps and coherent Hamiltonian
L1 = σx ⊗(I2 + εE01),
L2 = σz ⊗(I2 + εE01),
L3 = √g (σy ⊗E01),
L4 =
√
h (σy ⊗I2),
Hheal = ε (I2 ⊗σy),
(5)
where E01 = |0⟩⟨1| and σx, σy, σz are the Pauli matrices. Denote Lη(ε) the generator with jumps
{L1, L2, L3, L4} and Hamiltonian ηHheal (η ∈{0, +1, −1}). Then:
(a) Strict gauge orthogonality (irreducible coherence): For every ε̸ = 0 and every a ∈{1, 2, 3, 4},
Tr(HhealLa) = Tr(HhealL∗
a) = 0, so Hheal ⊥HS Hgauge(L) and L±1(ε) admits no purely
dissipative gauge representation (Lean 4 Theorem 3).
(b) Chiral −∞obstruction vs. exact commutator closure: For every ε̸ = 0 and g, h > 0,
κcb
BE
L0(ε)
 = −∞,
κcb
BE
L−1(ε)
 = −∞,
κcb
BE
L+1(ε)
 > −∞.
(c) Smooth ε →0+ limit and strictly positive healing: For every g ∈(0, 4] and every h > 0,
the unperturbed generator L+1(0) has exact curvature κcb
BE(L+1(0)) =
g
2 > 0, and both
rank(Q1(ε)) = 16 and rank(Q2|ker Q1(ε)) = 12 are constant on a neighborhood of ε = 0,
yielding limε→0+ κcb
BE(L+1(ε)) = g
2 > 0. In particular, for explicit rational points certified on
full 64 × 64 Q(i) matrices (Suite 1):
(g, h, ε) = (1, 4, 1
10) =⇒κcb
BE(L+1) ∈( 41
100, 42
100),
(g, h, ε) = (4, 4, 1
10) =⇒κcb
BE(L+1) ∈(9
5, 183
100),
(g, h, ε) = (4, 4, 1
4) =⇒κcb
BE(L+1) ∈(113
100, 114
100),
while κcb
BE(L0) = κcb
BE(L−1) = −∞in every case.
(d) Arbitrarily large positive curvature from −∞: Scaling (La, Hheal) 7→(√αLa, αHheal) (α > 0)
shows that for every M > 0 there exists a 4-dimensional dissipator with κcb
BE(L0) = −∞and
an irreducibly coherent Hamiltonian Hheal ⊥HS Hgauge(L) such that κcb
BE(L+Hheal) > M and
κcb
BE(L−Hheal) = −∞.
Proof. For (a), every La has the tensor form Pa ⊗Ma with Pa ∈{σx, σy, σz} traceless, whereas
Hheal = ε(I2 ⊗σy). Hence Tr(HhealLa) = ε Tr(Pa) Tr(σyMa) = 0 and Tr(HhealL∗
a) = 0 identically;
irreducible coherence follows from Theorem 2.1(c).
For (b), observe the 4-line algebraic mechanism (formalized over all integer parameters in
Lean 4 Theorems 2 and 4). Every jump operator La lies in the upper-triangular Toeplitz tensor
subalgebra
T
:= M2(C) ⊗spanC{I2, E01}.
Because spanC{I2, E01} is closed under matrix multiplication (E2
01 = 0), T is an associative subalge-
bra containing I4, so the entire ordered degree-2 jump span satisfies S2(L) = spanC{I4, La, LaLb} ⊂
T . Since L∗
1L1 = L∗
2L2 = I2 ⊗(I2 + εσx + ε2E11), L∗
3L3 = g(I2 ⊗E11), and L∗
4L4 = hI4, dividing
P4
a=1 L∗
aLa by 2 yields the exact effective Hamiltonian
Kη =

1 + h
2

I4 + ε I2 ⊗(σx + iησy) +

ε2 + g
2

(I2 ⊗E11).
(6)
Now evaluate the three signs η ∈{0, −1, +1} using σx + iσy = 2E01 and σx −iσy = 2E10 (Lean 4
Theorem 2):
• For η = 0 (resp. η = −1), the coefficient of I2 ⊗E10 in Kη is α = ε (resp. α = 2ε, doubling the
obstruction). Since [E10, E01] = −σz and [E11, E01] = −E01, the commutator [Kη, L3] contains
−α√g (σy ⊗σz), which has nonzero diagonal difference on the second qubit and therefore lies
outside T ⊃S2(L). By (1) [6, Theorem 3.1], κcb
BE(L0) = κcb
BE(L−1) = −∞.
5


--- PAGE BREAK ---

[PAGE 6]
• For η = +1, σx + iσy = 2E01 annihilates E10 identically, leaving K+1 = (1 + h
2)I4 + 2ε(I2 ⊗
E01) + (ε2 + g
2)(I2 ⊗E11). Since [E01, I2] = [E01, E01] = [E11, I2] = 0 and [E11, E01] = −E01,
we obtain
[K+1, L1] = −ε

ε2 + g
2

(σx ⊗E01) = −iε
√g

ε2 + g
2

L2L3 ∈S2(L),
[K+1, L2] = −ε

ε2 + g
2

(σz ⊗E01) = + iε
√g

ε2 + g
2

L1L3 ∈S2(L),
[K+1, L3] = −

ε2 + g
2

L3 ∈S2(L),
[K+1, L4] = 0 ∈S2(L),
where L2L3 = −i√g(σx ⊗E01) and L1L3 = +i√g(σz ⊗E01). Thus [K+1, La] ∈S2(L) for all
a = 1..4, so κcb
BE(L+1(ε)) > −∞by (1).
For (c), first observe the universal rank upper bound rank(Q1(ε)) ≤4d = 16: since Q1(ε) =
1
2
P4
a=1 Da(ε)∗Da(ε) with Da(ε) : V4 →C4, its rank cannot exceed m · d = 16. Under the Pauli
Z2 ×Z2 symmetry of the first qubit, grouping (P, r) ∈{I2, σx, σy, σz}×{0, 1} by the σz-eigenvalue
of P|r⟩splits V4 into two isomorphic 32-dimensional sectors, each containing 10 trivial 1 × 1 zero
basis vectors and one 22-dimensional active block (so rank(Q1(ε)) ≤8 per active block). Moreover,
defining the commutator-action map Φz(M) := P
i[M, Ai]|vi⟩for z = P
i Ai ⊗|vi⟩∈V4, inside
each 22-dimensional block the 8-dimensional subspace N1 spanned by I4 ⊗|0, 1⟩together with the
7 vectors
(Q ⊗Ep0) ⊗|rQ, 0⟩−(Q ⊗Ep1) ⊗|rQ, 1⟩
(Q, p) ∈({σx, σy, σz} × {0, 1}) ∪{(I2, 1)}

(where rQ = 0 for Q ∈{I2, σz} and rQ = 1 for Q ∈{σx, σy}) satisfies both P
i MAi|vi⟩=
P
i AiM|vi⟩= 0 and hence Φz(M) = 0 identically for every M ∈T = M2(C) ⊗spanC{I2, E01} ⊃
S2(L)∪{I4} (since Ep0|0⟩−Ep1|1⟩= 0, Ep0E01|0⟩= Ep1E01|1⟩= 0, and E01(Ep0|0⟩−Ep1|1⟩) = 0,
while [M, I4] = 0). Hence N1 ⊂ker Q1(ε) ∩ker Q2(ε) for all (ε, g, h), capping the active quotient
dimension of each 22-dimensional block at 22 −8 = 14.
At ε = 0, U(1) symmetry on the second qubit (w(Eab ⊗|es⟩) = a−b+s ∈{0, 1, 2}) decomposes
the 14-dimensional active quotient of each block into three explicit sectors:
• Weight w = 0 (active dim 3, rank Q1 = 3): det(B2 −κB1) = 32(4h + 2 −κ) qh(κ), where
qh(κ) := hκ2 −(2h2 + 6h + 1)κ + 8h2 + 8h + 2.
• Weight w = 1 (active dim 7, rank Q1 = 4, rank(Q2|ker Q1) = 3): det(B2 −κB1) = 256g4h(g −
2κ)(4h + 2 −κ) qh(κ).
• Weight w = 2 (active dim 4, rank Q1 = 1, rank(Q2|ker Q1) = 3): det(B2 −κB1) = 8g4h(g −2κ).
Summing across weights gives rank(Q1(0)) = 3 + 4 + 1 = 8 and rank(Q2|ker Q1(0)) = 0 + 3 + 3 = 6
per block (totals 16 and 12), saturating both upper bounds (8 and 14 −8 = 6). Since Q1(ε) and
Q2(ε) are analytic Hermitian matrices in ε, lower semicontinuity of rank locks rank(Q1(ε)) = 16
and rank(Q2|ker Q1(ε)) = 12 constantly on a neighborhood of ε = 0 (also verified directly at
every rational point in Suite 1); combined with finiteness from part (b) (ruling out cross-leakage
from ker Q1 ∩ker Q2), this guarantees continuity of the Schur-complement minimum eigenvalue
κcb
BE(L+1(ε)) at ε = 0. Finally, Lean 4 Theorem 18 verifies that for every h > 0, qh(2) = 4h2 > 0,
axis of symmetry (2h2 + 6h + 1)/(2h) > 2, and 4h + 2 > 2, so every non-g
2 eigenvalue strictly
exceeds 2. Thus κcb
BE(L+1(0)) = g
2 for all g ∈(0, 4] and all h > 0 (Figure 1(a); Suite 1). Part (d)
follows immediately by homogeneous scaling (La, Hheal) 7→(√αLa, αHheal), which multiplies κcb
BE
by α > 0 while preserving gauge orthogonality and κ(L0) = κ(L−1) = −∞.
6


--- PAGE BREAK ---

[PAGE 7]
0.0
0.1
0.2
0.3
0.4
Irreducible perturbation amplitude ε
−0.5
0.0
0.5
1.0
1.5
2.0
Complete curvature κcb
BE(+Hheal)
∀ε ≠0 : Hheal ⟂gauge,
κ(0) = κ(−Hheal) = −∞
(a) Irreducibly Coherent Positive Healing (d = 4)
g = 4, h = 4 (κ(0 + ) = 2)
g = 2, h = 4 (κ(0 + ) = 1)
g = 1, h = 4 (κ(0 + ) = 1
2)
Exact 642 ℚ(i) certs.
3
4
5
6
7
8
9
10
Graph size d (symmetric rates a = b = 1
2)
−1.5
−1.0
−0.5
0.0
0.5
Exact complete curvature κcb
BE
Quantum–classical break
(CD(0, ∞) ≥0 but κcb
BE(Pd) < 0)
(b) Dimensional Phase Transitions: Pd, Cd, and Sd
Cycle Cd: 7
12, 1
4, 0 (d ≥5)
Path Pd: > 0 (3, 4), 0 (5, 6),
6 −d
4(d + 2) < 0 (d ≥7)
Star Sd center: 4 −d
4
Star Sd global (leaf): −d(d2 −4d + 2)
4(d2 −2d + 2)
Figure 1: (a) Irreducibly coherent positive Hamiltonian healing in d = 4 (Theorem 3.1): for every
ε̸ = 0, Hheal ⊥HS Hgauge(L) and κ(L0) = κ(L−Hheal) = −∞, while κ(L+Hheal(ε)) stays strictly
positive across a wide interval and converges smoothly to +g
2 as ε →0+ (dots: exact full-642 Q(i)
certificates). (b) Exact dimensional phase transitions at symmetric rates a = b = 1
2 for cycles Cd,
paths Pd (breaking BEcb(0) at d ≥7 despite classical CD(0, ∞) ≥0), and star trees Sd (diverging
linearly as −d
4); global equalities are proved for all d ≥3 on Sd and certified over Q through d = 8
on Pd, Cd (with rigorous upper bounds plotted at d = 9, 10).
4
Dimensional Phase Transition of Nearest-Neighbor Chains Pd
We now turn to diagonal-basis Davies generators on a graph G = ({0, . . . , d−1}, E) with transition
rates wij ≥0 (i̸ = j), jump operators Lij = √wijEij (Eij = |i⟩⟨j|), and Heisenberg generator
LW (X) =
X
i̸=j
wij

EjiXEij −1
2{Ejj, X}

.
(7)
As established in [6, Section 6], U(1)d symmetry decomposes Vd = Md(C) ⊗Cd orthogonally into:
• d(d −1)2 one-dimensional off-diagonal sectors Eab ⊗ec (a̸ = b, c̸ = b), where for wbc > 0 the
exact eigenvalue is κ(a,b,c) = 2Ra+Rb−Rc
2
+
1
2wbc
P
k/∈{b,c} wkcwbk (Rv := P
i̸=v wiv), while for
wbc = 0 one has Q1 = 0 and Q2 = 1
4
P
k/∈{b,c} wkcwbk ≥0; and
• d weight-ek blocks of dimension 2d −1 (k = 0, . . . , d −1), spanned by {Ekk ⊗ek} ∪{Ekj ⊗
ej, Ejj ⊗ek}j̸=k.
For the nearest-neighbor path Pd (d ≥3) with downward rate wi,i+1 = b > 0 and upward rate
wi+1,i = a > 0 (0 ≤i ≤d −2; thermal Glauber corresponds to b =
1
1+e−β ≥a =
e−β
1+e−β > 0), we
resolve Open Problem 2 of [6] completely—showing that positivity breaks down sharply at d = 5
and turns strictly negative at d = 7.
Theorem 4.1 (Exact Dimensional Phase Transition of Nearest-Neighbor Path Chains Pd). Let
LPd(a, b) be the nearest-neighbor Davies generator on Pd (d ≥3) with wi,i+1 = b and wi+1,i = a
(0 < a ≤b).
(a) Exact all-d boundary Schur law (weight e0 and ed−1): For every integer d ≥3 and every
a, b > 0, the exact generalized minimum eigenvalues of the two boundary weight blocks are
independent of the opposite rate and equal to
κ(0)(Pd; a, b) =
6 −d
2(d + 2) b,
κ(d−1)(Pd; a, b) =
6 −d
2(d + 2) a.
(8)
7


--- PAGE BREAK ---

[PAGE 8]
(b) Exact closed-form law for P4: For every 0 < a ≤b,
κcb
BE
LP4(a, b)
 = κ(2)(P4; a, b) = 4a + b −
√
4a2 + 8ab + b2
12
> 0,
(9)
obeying the universal all-(a, b) rational enclosure
a2
2(b+4a) < κcb
BE(LP4(a, b)) < a2
2b (Lean 4
Theorems 7–8), specializing at infinite temperature (a = b = 1
2) to 5−
√
13
24
∈( 581
10000,
582
10000) and
scaling as 1
2e−βa as β →∞.
(c) Universal interior affine nullvector for d ≥5: Whenever d ≥5 and 2 ≤k ≤d−3, the diagonal
observable f = Pk+2
j=k−2(k −j)Ejj paired with ek satisfies ⟨f ⊗ek, Q1(f ⊗ek)⟩= a+b
2
> 0 and
⟨f ⊗ek, Q2(f ⊗ek)⟩= 0 identically (Lean 4 Theorem 9), forcing κcb
BE(LPd(a, b)) ≤0 for all
d ≥5 and all a, b > 0.
(d) Dimensional sign trichotomy and quantum–classical separation: For every 0 < a ≤b,
• d = 3, 4: κcb
BE(LPd(a, b)) > 0 ( 3
10a for P3 [6], and (9) for P4);
• d = 5, 6: κcb
BE(LPd(a, b)) ≤0, with exact global equality κcb
BE = 0 certified over Q at both
a = b = 1
2 and (a, b) = (1
3, 2
3) (Suite 2);
• d ≥7: κcb
BE(LPd(a, b)) ≤
6−d
2(d+2) b < 0 strictly for all d ≥7 and all a, b > 0 (Lean 4
Theorem 6; global equality κcb
BE =
6−d
2(d+2)b certified over Q for d = 7, 8 in Suite 2).
In particular, at infinite temperature (a = b = 1
2), κcb
BE(LPd) ≤−
d−6
4(d+2) < 0 for all d ≥7,
whereas the classical symmetric chain on Pd satisfies CD(0, ∞) and κEM(Pd) ≥0 for every
d ≥2.
Proof. For (a), consider the (2d −1)-dimensional weight-e0 block. Eliminating Id ⊗e0 ∈ker(Q1) ∩
ker(Q2) leaves the (2d−2)-dimensional quotient basis uj := E0j⊗ej−E00⊗e0 (j = 1, . . . , d−1) and
vj := Ejj ⊗e0 (j = 1, . . . , d −1). Direct evaluation of (4B(0)
1 , 4B(0)
2 ) on (u1, . . . , ud−1; v1, . . . , vd−1)
(detailed explicitly in Appendix A) reveals two remarkable simplifications:
1. Vertex 0 has sole neighbor 1 with incoming rate w10 = a, so 4B(0)
1
= 2a Ev1,v1 has rank 1.
2. Every vj with j ≥3 lies at graph distance ≥3 from 0 and therefore belongs to ker(Q1)∩ker(Q2)
(zero row and column in 4B(0)
2 ).
On the active (d + 1)-dimensional subspace (u1, . . . , ud−1; v1, v2), the symmetric matrix 4B(0)
2
has
exact block form
4B(0)
2
=



ab (Jd−1 + Dd−1)
2ab 1d−1
0
2ab 1T
d−1
a(4a + 3b)
−2a2
0
−2a2
a2


,
Dd−1 := diag(2, . . . , 2, 1),
(10)
where Jd−1 = 1d−11T
d−1 is the (d−1)×(d−1) all-ones matrix (entry 3ab on the first d−2 diagonals
because j ∈{1, . . . , d −2} has both outgoing links a, b, versus 2ab at the endpoint j = d −1
which lacks an upward link). Now take the Schur complement onto the 1-dimensional Q1-positive
direction v1 in two elementary steps (Lean 4 Theorem 5):
1. Eliminating v2 cancels 4a2 identically: a(4a + 3b) −(−2a2)2
a2
= 3ab.
2. Eliminating u1, . . . , ud−1 requires solving (Jd−1 + Dd−1)x = 1d−1. Setting S := Pd−1
j=1 xj gives
S + 2xj = 1 (1 ≤j ≤d −2) and S + xd−1 = 1, hence xj = 1−S
2
(j ≤d −2) and xd−1 = 1 −S.
Summing yields S = ( d−2
2
+ 1)(1 −S) = d
2(1 −S), so S =
d
d+2, xj =
1
d+2 (j ≤d −2), and
xd−1 =
2
d+2.
8


--- PAGE BREAK ---

[PAGE 9]
Hence (2ab 1d−1)T [ab(Jd−1 +Dd−1)]−1(2ab 1d−1) = 4ab·
d
d+2, leaving the exact 1×1 Schur residual
4S(0) = 3ab −
4d
d + 2 ab = 6 −d
d + 2 ab.
Dividing by 4B(0)
1,v1v1 = 2a yields κ(0)(Pd; a, b) =
6−d
2(d+2) b for every d ≥3 and every a, b > 0. By
path reversal j 7→d −1 −j (which swaps a ↔b), κ(d−1)(Pd; a, b) =
6−d
2(d+2) a.
For (b), on the triangle-free path P4 the vertex exit rates are R0 = a, R1 = R2 = a + b, and
R3 = b. For the active edge w01 = b (R0 −R1 = −b), every valid aidx̸ = 0 has Raidx ≥b, giving
κ(aidx,0,1) ≥b
2 ≥a
2; for w32 = a (R3 −R2 = −a), every aidx̸ = 3 has Raidx ≥a, giving κ(aidx,3,2) ≥a
2;
and every remaining active edge satisfies Rbidx −Rcidx ≥0, so all active 1 × 1 off-diagonal blocks
satisfy κ ≥a
2 > a
6. In the 7-dimensional weight-e2 block, eliminating I4 ⊗e2 in the shifted quotient
basis (u0, u1, u3, v0; v1, v3) (Appendix A) diagonalizes 4B1q = diag(0, 0, 0, 0, 2b, 2a) with strictly
positive 4×4 ker(B1q) subblock (leading principal minors 3ab, 8a2b2, 12a3b3, 12a3b5 > 0) and exact
6 × 6 determinant (Lean 4 Theorem 17)
det
4B2q −4κB1q
 = 4a4b612κ2 −(8a + 2b)κ + a2.
Its smaller root is κ(2)(P4; a, b) = 4a+b−
√
4a2+8ab+b2
12
> 0. Evaluating P4(κ) := 12κ2−(8a+2b)κ+a2
at κ = a
6 gives P4(a
6) = −ab
3 < 0, proving κ(2)(P4; a, b) < a
6 = κ(3)(P4) ≤b
6 = κ(0)(P4) < a
2. For
0 < a < b, setting D1 := 4a2 + 8ab + b2 and D2 := 4b2 + 8ab + a2, Lean 4 Theorem 7 certifies
D2 −D1 = 3(b −a)(a + b) and D1, D2 > (a + b)2, whence √D2 −√D1 = 3(b−a)(a+b)
√D2+√D1 < 3
2(b −a) <
3(b −a), which rearranges directly to κ(2)(a, b) < κ(2)(b, a) = κ(1)(a, b). Evaluating P4(κ) at
a2
2(b+4a) and a2
2b gives +
3a4
(b+4a)2 > 0 and a3(3a−4b)
b2
< 0 (Lean 4 Theorem 8), proving the universal
enclosure
a2
2(b+4a) < κcb
BE(P4; a, b) < a2
2b.
For (c), let 2 ≤k ≤d −3 and f = Pk+2
j=k−2(k −j)Ejj. At each vertex i ∈{k −1, k, k + 1}, both
incident path edges lie inside {k −2, . . . , k + 2}, so (LPdf)(i) = b(fi−1 −fi) + a(fi+1 −fi) = b −a
is constant on {k −1, k, k + 1}, and 2Γ(f, f)(i) = b(fi−1 −fi)2 + a(fi+1 −fi)2 = a + b is likewise
constant on {k −1, k, k + 1}. Consequently Γ(LPdf, f)(k) = 0 and (LPdΓ(f, f))(k) = 0, giving
Γ2(f, f)(k) = 0 while Γ(f, f)(k) = a+b
2
> 0 (Lean 4 Theorem 9). Part (d) combines (a)–(c) with
the exact Q global certificates of Suite 2 (Figure 1(b) and Figure 2(a)).
5
Exact Classification of Symmetric Cycles Cd and All-d Star
Trees Sd
The same U(1)d decomposition yields a complete atlas for the two other canonical sparse graph
families at symmetric rates a = b = 1
2: cycles Cd (no boundary vertices) and star trees Sd (one
hub vertex 0 of degree d −1 connected to d −1 leaves 1, . . . , d −1). Remarkably, permutation
symmetry Sd−1 (resp. Sd−2) collapses the star weight blocks to fixed-size 2 × 2 and 4 × 4 matrices
for all d ≥3, giving a completely closed global all-d formula.
Theorem 5.1 (Exact Curvature of Symmetric Cycles Cd and All-d Global Star Law Sd). Consider
the symmetric Davies generator (7) with unit-normalized edge weights wij = 1
2 on each undirected
edge {i, j}.
(a) Symmetric cycles Cd (d ≥3):
κcb
BE(LC3) = 7
12,
κcb
BE(LC4) = 1
4,
κcb
BE(LCd) ≤0
(∀d ≥5),
with exact global equality κcb
BE(LCd) = 0 certified over Q for d = 5, 6, 7, 8 (Suite 3).
9


--- PAGE BREAK ---

[PAGE 10]
(b) All-d global exact law for symmetric star trees Sd (d ≥3): For every integer d ≥3, the center
block (weight e0) and leaf blocks (weight ej, j ≥1) have exact curvatures
κcenter(Sd) = 4 −d
4
,
κleaf(Sd) = −d(d2 −4d + 2)
4(d2 −2d + 2) ,
(11)
satisfying the strict all-d dominance identity
κleaf(Sd) −κcenter(Sd) = −
(d −2)2
2(d2 −2d + 2) < 0
(∀d ≥3).
(12)
Every active 1×1 off-diagonal block satisfies κ(a,b,c) ≥4−d
4 , so globally across all d3 dimensions,
κcb
BE(LSd) = −d(d2 −4d + 2)
4(d2 −2d + 2)
= −d
4 + 1
2 + O(d−1) −→−∞
(∀d ≥3).
(13)
In particular, κcb
BE(LS3) =
3
20 > 0, while κcb
BE(LSd) < 0 for every d ≥4 (specifically
−1
5, −35
68, −21
26, −161
148, −34
25 for d = 4, . . . , 8).
Proof. For (a), C3 = K3 at wij = 1
2 is 3
2 times the uniform Heat-Bath qutrit (wij = 1
3, curvature
7
18 by [6, Theorem 7.1]), giving 3
2 · 7
18 =
7
12. On Cd (d ≥4), Rv = 1 for every vertex and Cd is
triangle-free, so every active 1 × 1 block has κ(a,b,c) = 2Ra+Rb−Rc
2
= 1. On C4, under the reflection
1 ↔3 of the weight-e0 quotient basis (u1, u2, u3; v1, v2, v3), the 6 × 6 block splits orthogonally
into a Z2-even 4 × 4 block (8B1,ev = diag(0, 0, 4, 0), upper-left ker B1 minor 8 > 0, determinant
8(1−4κ)) and a Z2-odd 2×2 block (4B1,od = diag(0, 2), 4B2,od = diag(1, 2), determinant 2(1−κ)),
machine-checked directly in Lean 4 Theorem 13 (Appendix A), yielding exact eigenvalues 1
4 and 1,
hence κcb
BE(LC4) = 1
4. For d ≥5, the cyclic 5-vertex segment {k −2, k −1, k, k + 1, k + 2} (mod d)
consists of 5 distinct vertices; even in C5 where the boundary vertices k −2 and k + 2 are adjacent,
Γ2(f, f)(k) depends solely on (Lf)(i) and Γ(f, f)(i) at i ∈{k −1, k, k + 1}, whose incident edges
remain strictly inside {k −2, . . . , k + 2}, so the affine observable f = P2
δ=−2(−δ)Ek+δ,k+δ from
Theorem 4.1(c) embeds verbatim in Cd and forces κcb
BE(LCd) ≤0.
For (b), let m := d −1 ≥2 and r := d −2 ≥1. On Sd, R0 = m
2 and Rj = 1
2 (j ≥1), and Sd
is triangle-free. Thus for any active edge (b, c): if b = 0, c = j then κ(a,0,j) = Ra + m−1
4
> 0; if
b = j, c = 0 then κ(a,j,0) = Ra −m−1
4
≥1
2 −d−2
4
= 4−d
4
(attained when a̸ = 0). Hence all 1 × 1
blocks satisfy κ ≥4−d
4 .
In the weight-e0 (center) quotient basis {uj, vj}m
j=1, the leaf permutation group Sm splits the
2m-dimensional space orthogonally into one 2-dimensional trivial sector (P
j uj, P
j vj) and m −1
isomorphic 2-dimensional standard sectors (u1 −u2, v1 −v2):
• Standard center sector (2 × 2, divided by 2): 4B1,std = diag(0, 1) and 4B2,std = diag(1
4, 4−d
4 ),
giving exact eigenvalue 4−d
4 .
• Symmetric center sector (2 × 2, divided by m): 4B1,sym = diag(0, 1) and
4B2,sym =
 
(m2 + 1)/4
m/2
m/2
(m + 3)/4
!
,
whose Schur complement equals
m3 −m2 + m + 3
4(m2 + 1)
= 3 −m
4
+ m(m −1)2
2(m2 + 1)
> 4 −d
4
(∀m ≥2, Lean 4 Theorem 10).
Thus κcenter(Sd) = 4−d
4
for every d ≥3.
In the weight-e1 (leaf) quotient basis {u0, u2, . . . , ud−1; v0, v2, . . . , vd−1}, permutation symmetry
Sr of the remaining r = d −2 leaves decomposes the space orthogonally into (r −1) copies of a
10


--- PAGE BREAK ---

[PAGE 11]
2 × 2 standard sector (when d ≥4) with 4B1,std = 0 and 4B2,std = 1
4I2 > 0 (pure ker Q1 with
Q2 > 0, trivially satisfying Q2 ≥κQ1 for all κ ∈R), plus one 4-dimensional Sr-invariant sector
spanned by (u0, P
j≥2 uj, v0, P
j≥2 vj) on which 16B1,leaf = diag(0, 0, 4, 0) and
16B2,leaf =





r + 2
r
2
0
r
r(r + 1)
2r
0
2
2r
3r + 4
−2r
0
0
−2r
r




.
(14)
Its upper-left ker(Q1) minor is r(r2 + 2r + 2) = r(d2 −2d + 2) > 0, and the full 4 × 4 determinant
(machine-checked symbolically for all (r, κ) in Lean 4 Theorem 11) factors exactly as
det
16B2,leaf −16κB1,leaf
 = r2
−d(d2 −4d + 2) −4κ(d2 −2d + 2)

,
yielding the unique finite generalized eigenvalue κleaf(Sd) = −d(d2−4d+2)
4(d2−2d+2) . Finally, Lean 4 Theo-
rem 12 verifies (12), showing κleaf(Sd) < 4−d
4
strictly for all d ≥3 and therefore establishing the
global equality (13).
6
The KMS Entropic–Bakry–Émery Thermal Sign-Chasm
Theorem 7.1 of [6] proved that the qutrit Heat-Bath Davies generator LHB(p) (wij = pi for i̸ = j,
p = (p0, p1, p2) ∈∆◦
2) undergoes a thermal sign change at βHB
c
≈1.3364 and collapses as T →0
to a directional essential singularity spanning (−1
2, −1
10], followed by a discontinuous +1 jump
to +1
2 at p = (1, 0, 0). We now resolve Open Problem 3 on all diagonal states by showing that
the KMS-logarithmic entropic gradient estimate GElog of Carlen–Maas and Wirth–Zhang [3, 9]
regularizes this singularity and stays strictly positive at every temperature.
Recall the symmetric representation of LHB(p) on Md(C) (p ∈∆◦
d−1, σ = diag(p)): pairing
Eij and Eji (i < j) with coupling √pipj and Bohr weight eωij/2 =
q
pi/pj, the Schrödinger dual
L∗
HB(ρ) evolves any diagonal density matrix ρ = diag(r) (r ∈∆◦
d−1) linearly as
˙rk =
X
j̸=k
(pkrj −pjrk) = pk −rk
=⇒
r(t) = e−tr + (1 −e−t)p,
(15)
while on every off-diagonal matrix unit Eab (a̸ = b), LHB(Eab) = −λabEab with exact decay rate
λab := 1−pa+pb
2
> 0. By Carlen–Maas [3, Theorem 2.9] and Wirth–Zhang [9], the KMS-logarithmic
gradient energy of A = Eab at ρ = diag(r) is given by weighting each noncommutative commutator
[Eij, Eab] = δjaEib −δibEaj with the tilted logarithmic mean θ(u, v) :=
u−v
ln(u/v) (θ(u, u) := u):
Eab(r) := ∥∇Eab∥2
diag(r),log = 1
2

X
i̸=a
θ(pari, pirb) +
X
j̸=b
θ(pjra, pbrj)

.
(16)
Since Pt(Eab) = e−λabtEab, differentiating the coherent KMS-logarithmic gradient inequality
e−2λabtEab(r(0)) ≤e−2κtEab(r(t)) at t = 0 shows that it holds infinitesimally at ρ = diag(r) if and
only if κ ≤λab +
˙Eab(r)
2Eab(r).
Theorem 6.1 (Unconditional Positivity of KMS Coherent GElog and the Thermal Sign-Chasm).
Let LHB(p) be the d-level Heat-Bath Davies generator (d ≥2, p ∈∆◦
d−1) with coherent logarithmic
energy Eab(r) from (16), coherent GElog local curvature
κ(a,b)
GElog(r) := λab + 1
2
˙Eab(r)
Eab(r)
(a̸ = b, r ∈∆◦
d−1),
and worst-mode coherent curvature κcoh
GElog(r) := mina̸=b κ(a,b)
GElog(r), where ˙Eab(r) :=
d
dt


t=0 Eab(r(t))
under (15). Then:
11


--- PAGE BREAK ---

[PAGE 12]
(a) Exact equilibrium Dirichlet identity: At ρ = σ = diag(p),
Eab(p) = λab θ(pa, pb) =

1 −pa + pb
2

θ(pa, pb)
(∀d ≥2, ∀a̸ = b).
(17)
(b) Unconditional strict positivity via concavity of θ: For every d ≥2, every p ∈∆◦
d−1, every
pair a̸ = b, and every diagonal state r ∈∆◦
d−1,
˙Eab(r) ≥Eab(p)−Eab(r),
and hence
κ(a,b)
GElog(r) ≥1 −pa −pb
2
+ λab θ(pa, pb)
2Eab(r)
> 0.
(18)
(c) Exact zero-temperature limits on linear rays and power-law Gibbs curves in KHB
3
:
• Along any fixed linear ray p(ε) = (1 −(r + 1)ε, rε, ε) (r > 0 fixed, ε →0+), we have
infu∈∆◦
2 κcoh
GElog(u) →+1
2, whereas κcb
BE(LHB(p(ε))) →−
r2−r+1
2(r2+3r+1) ≤−1
10, opening a
linear-ray sign-chasm of width
1
2 −
 
−
r2 −r + 1
2(r2 + 3r + 1)
!
=
r2 + r + 1
r2 + 3r + 1 ≥3
5
(∀r > 0, equality iff r = 1).
• Along any power-law Gibbs curve p(β) ∝(1, x, xk) (k > 1 fixed, x = e−β →0+, non-
degenerate excited levels), infu∈∆◦
2 κcoh
GElog(u) →+ 1
2k, whereas κcb
BE(LHB(p(β))) →−1
2,
opening a thermal sign-chasm of width k+1
2k > 1
2 (at k = 1, p ∝(1, x, x) reduces to the
r = 1 ray above, with κcb
BE →−1
10 and chasm 3
5). In particular, for equispaced energy
levels (k = 2), infu∈∆◦
2 κcoh
GElog(u) →+1
4 and the sign-chasm width approaches 3
4 (Lean 4
Theorem 16; Suite 5).
Proof. For (a), by 1-homogeneity of θ(u, v), at r = p we have θ(papi, pipb) = piθ(pa, pb) and
θ(pjpa, pbpj) = pjθ(pa, pb). Summing over i̸ = a and j̸ = b gives Eab(p) = 1
2[(1 −pa) + (1 −
pb)]θ(pa, pb) = (1 −pa+pb
2
)θ(pa, pb) = λabθ(pa, pb) (algebraic sum checked in Lean 4 Theorem 14).
For (b), recall that the logarithmic mean θ(u, v) =
R 1
0 usv1−s ds is jointly concave on (0, ∞)2 (as
a positive superposition of the jointly concave geometric-power means (u, v) 7→usv1−s, s ∈[0, 1]).
Hence for any (u, v), (ueq, veq) ∈(0, ∞)2, the first-order concavity inequality reads
(ueq −u) ∂1θ(u, v) + (veq −v) ∂2θ(u, v) ≥θ(ueq, veq) −θ(u, v).
Now apply this to each summand of (16) under (15): for (u, v) = (pari, pirb), we have ( ˙u, ˙v) =
(pa(pi −ri), pi(pb −rb)) = (ueq −u, veq −v) with (ueq, veq) = (papi, pipb); identically for (pjra, pbrj)
with (ueq, veq) = (pjpa, pbpj). Summing over all i̸ = a and j̸ = b immediately gives ˙Eab(r) ≥
Eab(p) −Eab(r). Substituting into κ(a,b)
GElog(r) = λab +
˙Eab(r)
2Eab(r) and using λab −1
2 = 1−pa−pb
2
≥0
(since pa + pb ≤P
k pk = 1) yields (18), which is strictly positive because λabθ(pa, pb) > 0 and
Eab(r) > 0 (positivity step checked in Lean 4 Theorem 15).
For (c), consider first any power-law Gibbs family p(β) = (1, x, xk)/(1 + x + xk) (k ≥1 fixed,
x = e−β →0+), where θ(p0, p1) = 1
β(1 + o(1)) and θ(p0, p2) =
1
kβ(1 + o(1)). We prove matching
asymptotic lower and upper bounds:
• Uniform lower bound over all pairs (a, b) and all u ∈∆◦
2: By (18) and monotonicity of θ(s, t)
in both arguments:
1. For (1, 2), κ(1,2)
GElog(u) > 1−p1−p2
2
= p0
2 = 1
2 −O(x).
2. For (0, 1), using uj ≤1 in E01(u) =
1
2[θ(p0u1, p1u1) + θ(p0u2, p2u1) + θ(p0u0, p1u0) +
θ(p2u0, p1u2)], we have θ(p0u1, p1u1) = u1θ(p0, p1), θ(p0u0, p1u0) = u0θ(p0, p1), θ(p0u2, p2u1) ≤
θ(p0u2, p2) ≤u2
kβ(1 + o(1)) ≤u2
β (1 + o(1)), and θ(p2u0, p1u2) = O(x). Hence E01(u) ≤
u0+u1+u2
2β
(1 + o(1)) =
1
2β(1 + o(1)), and (18) yields κ(0,1)
GElog(u) ≥1
2 −o(1).
12


--- PAGE BREAK ---

[PAGE 13]
0
1
2
3
4
5
Inverse temperature β (a =
e−β
1 + e−β, b =
1
1 + e−β)
−0.15
−0.10
−0.05
0.00
0.05
0.10
0.15
Complete curvature κcb
BE(Gl
Pd(β))
(a) Thermal Path Pd Glauber Curvature (d = 3, … , 10)
P3: 3
10a > 0
P4: 4a + b −√4a2 + 8ab + b2
12
> 0
P5, P6: κcb
BE ≡0
P7: −1
18b →−1
18
P8: −1
10b →−1
10
P10: −1
6b →−1
6
0
1
2
3
4
5
6
7
8
Inverse temperature β (Gibbs p ∝(1, e−β, e−2β))
−0.4
−0.2
0.0
0.2
0.4
0.6
Curvature lower bound
βHB
c
≈1.336
Gap →3
4
(b) KMS Entropic vs. Bakry–Émery Sign-Chasm (K3 HB)
Thermal sign-chasm (κcb
BE < 0 < κGElog)
Carlen–Maas infr κcoh
GElog →+ 1
4
Complete κcb
BE(HB) →−1
2
Figure 2: (a) Thermal Glauber curvature κcb
BE(LGl
Pd(β)) across d = 3, . . . , 10 (Theorem 4.1): strict
positivity for d = 3, 4, identical vanishing for d = 5, 6, and boundary collapse −
d−6
2(d+2)b →−
d−6
2(d+2)
for d ≥7 (global equality certified for d = 7, 8 at β = 0, ln 2, dots; rigorous upper bound for d ≥9).
(b) The KMS Entropic–Bakry–Émery Thermal Sign-Chasm on KHB
3
(Theorem 6.1): while κcb
BE
crosses zero at βHB
c
≈1.336 and collapses to −1
2, Carlen–Maas infr κcoh
GElog remains strictly positive
and approaches +1
4, opening an asymptotic sign-chasm of width 3
4.
3. For (0, 2), in E02(u) =
1
2[θ(p0u1, p1u2) + θ(p0u2, p2u2) + θ(p0u0, p2u0) + θ(p1u0, p2u1)],
monotonicity gives θ(p0u1, p1u2) ≤θ(p0u1, p1) ≤u1
β (1 + o(1)) + O(β−2) (splitting at u1 ≤
β−2 vs. u1 > β−2), while the second and third terms equal u2+u0
kβ
(1+o(1)) ≤u2+u0
β
(1+o(1))
and the fourth is O(x). Hence E02(u) ≤
1
2β(u1 + u0+u2
k
+ o(1)) ≤
1
2β(1 + o(1)) uniformly
over u ∈∆◦
2, so (18) yields κ(0,2)
GElog(u) ≥λ02θ(p0,p2)
2E02(u)
≥
1
2 · 1
kβ
2· 1
2β (1 −o(1)) =
1
2k −o(1).
• Matching upper bound on (0, 2): Choose the test state u0(β) = x, u2(β) = β−1, and u1(β) =
1 −u0 −u2 = 1 −O(β−1). Then E02(u) = 1
2θ(p0u1, p1u2) + O(β−2) =
1
2β(1 + o(1)). Evaluating
˙E02(u) + E02(u) = P 1
2(ueq∂1θ + veq∂2θ) term-by-term: Term 1 (p0u1 ≫p1u2) contributes
O(β−2); Term 2 (u2 = β−1) contributes O(xk); Term 3 (u0 = x) contributes 1
2p0θ(p0, p2) =
1
2kβ(1 + o(1)); and Term 4 (p1u0 = x2, p2u1 ∼xk) contributes O(x) for k ≥2 (where
p1u0 ≥p2u1 and ∂1θ ≤1, avoiding any u0 ≪xk boundary blow-up) and O(β−2) = o(β−1) at
k = 1. Hence κ(0,2)
GElog(u) = p1
2 + 1/(2kβ)+o(β−1)
2·1/(2β)
=
1
2k +o(1) (corroborated at k = 2 in Figure 2(b):
+0.491, +0.346, +0.312, +0.290, +0.275 at β = 2, 5, 10, 20, 40).
Along any fixed linear ray p(ε) = (1 −(r + 1)ε, rε, ε) (r > 0 fixed, ε →0+), both θ(p0, p1) and
θ(p0, p2) scale identically as
1
| ln ε|(1 + o(1)), corresponding to k = 1 above and therefore yielding
infu∈∆◦
2 κcoh
GElog(u) →+1
2. Combining these exact limits with [6, Theorem 7.1(c)] yields both
sign-chasm identities (Lean 4 Theorem 16).
Remark 6.2 (Full-Observable Diagonal-State GElog and Classical Erbar–Maas Regularization). At
any diagonal state ρ = diag(r), the Carlen–Maas gradient inner product decomposes orthogonally
between diagonal observables fdiag and off-diagonal coherences Eab (a̸ = b), because [Eij, fdiag] is
strictly off-diagonal whereas [Eba, Eab] is diagonal (and distinct coherences carry distinct U(1)d
weights). On the classical diagonal sector of KHB
3
, Erbar–Maas curvature satisfies κEM(KHB
3
, p) ≥1
2
across all temperatures [4, 8], and on KGl
3
vs. P Gl
3
it preserves graph monotonicity κEM(KGl
3 ) >
κEM(P Gl
3 ) > 0 (β ∈[0, 5]). Combined with Theorem 6.1, this establishes strict positivity of GElog
for all observables A ∈Md(C) at every diagonal state ρ = diag(r), showing that both the T = 0
13


--- PAGE BREAK ---

[PAGE 14]
essential singularity and the P3 vs. K3 Connectivity Paradox of [6] are structural artifacts of the
un-weighted Bakry–Émery Hilbert–Schmidt metric rather than failures of KMS entropic Ricci
curvature.
7
Dual Machine Verification and Open Problems
All algebraic identities, all-d Schur reductions, and exact finite-dimensional certificates in this
paper are backed by two independent verification layers in the companion MIT repository (https:
//github.com/lluiseriksson/irreducible-healing-davies-phase-ricci):
1. Layer 1 (Lean 4.36.0, Init-only): lean/IrreducibleHealingDaviesPhaseRicci.lean
compiles cleanly under lean -DwarningAsError=true with zero Mathlib imports, zero sorry,
zero native_decide, and zero custom axioms, proving 18 substantive all-parameter theorems
spanning Sections 2–6 and Appendix A (Table 1).
2. Layer 2 (Zero-float Q(i) verification): verify/verify_zero_float.py (audited ZERO_
FLOAT_AST_CLEAN, pure standard library) executes 5 exact suites over Q(i) (full 642 Q(i)
Sylvester LDL† certificates including rank(Q1) = 16 and rank(Q2|ker Q1) = 12 for irreducible
positive healing, plus P4, C4, S4; full 272 certificates for C3, S3, KHB
3
; global U(1)d exact
certifications for P5..8, C5..8, S5..8; and exact rational ln-series concavity bounds on test states for
the KMS sign-chasm), producing verify/c17_exact_certificate.json with deterministic
digest
master_sha256:
fe3553060548e319e6d3faf38c631d0ceba23c9acd4daa9b77b0058968231659
Open Problems.
1. Global equality on Pd for all d ≥5: Theorem 4.1 proves κcb
BE(Pd; a, b) ≤0 for d = 5, 6 and
κcb
BE(Pd; a, b) ≤
6−d
2(d+2)b < 0 for all d ≥7 (with global equality certified over Q at d = 5, 6, 7, 8
in Suite 2). Can the interior weight-ek blocks (1 ≤k ≤d −2) be bounded below uniformly
by 0 (for d = 5, 6) and by
6−d
2(d+2)b (for d ≥7) for all 0 < a ≤b, upgrading Theorem 4.1(d) to
global all-d equality?
2. Minimal dimension for irreducibly coherent positive healing: Theorem 3.1 constructs irreducibly
coherent positive healing in d = 4 with 4 jumps. Does there exist a qutrit (d = 3) dissipator
with κcb
BE(L0) = −∞and an irreducibly coherent Hamiltonian H ⊥HS Hgauge(L) achieving
κcb
BE(LH) > 0, and is d = 2 obstructed?
3. Full non-diagonal GElog lower bound on fixed-energy Gibbs families in KHB
d
: Taking k →∞
in Theorem 6.1(c) shows infp∈∆◦
2 κcoh
GElog(LHB(p)) = 0 over the unrestricted simplex. For a fixed
non-degenerate energy spectrum E = (E0, . . . , Ed−1) (such as E = (0, 1, 2) in KHB
3
), does the
full Carlen–Maas curvature over all non-commuting density matrices ρ ∈D+(Md(C)) satisfy
a temperature-uniform lower bound infβ≥0 κCM(LHB(p(β))) ≥c(E) > 0 (e.g., c(0, 1, 2) = 1
4)?
A
Explicit Quotient Matrices for Pd, P4, C4, and Sd
Weight-e0 block of Pd(a, b) (Theorem 4.1(a)).
In the quotient basis uj = E0j ⊗ej −E00 ⊗e0
(1 ≤j ≤d −1) and vj = Ejj ⊗e0 (1 ≤j ≤d −1) (eliminating Id ⊗e0 ∈ker Q1 ∩ker Q2),
direct evaluation of Γ and Γ2 from (7) yields 4B(0)
1
= 2a Ev1,v1 and, for 4B(0)
2 , zero rows/columns
on v3, . . . , vd−1 together with the (d + 1) × (d + 1) active block (10). Its exact nullvector for
4(B(0)
2
−κ(0)B(0)
1 ) is given explicitly (up to v3, . . . , vd−1) by
u1 = · · · = ud−2 = −
2
d + 2,
ud−1 = −
4
d + 2,
v1 = 1,
v2 = 2,
independently of (a, b), which directly verifies (4B(0)
2
−4κ(0)B(0)
1 )w = 0 for every d ≥3.
14


--- PAGE BREAK ---

[PAGE 15]
Weight-e2 block of P4(a, b) (Theorem 4.1(b)).
In the shifted quotient basis (u0, u1, u3, v0, v1, v3)
with uj := E2j ⊗ej −E22 ⊗e2 and vj := Ejj ⊗e2 (j ∈{0, 1, 3}), direct evaluation yields diagonal
4B1q = diag(0, 0, 0, 0, 2b, 2a) and the exact symmetric 6 × 6 matrix
4B2q =








3ab 2ab 2ab
0
2ab
2ab
2ab 4ab 2ab
0
2ab
2ab
2ab 2ab 3ab
0
2ab
2ab
0
0
0
b2
−2b2
0
2ab 2ab 2ab −2b2
2b(a + 2b)
2ab
2ab 2ab 2ab
0
2ab
a(a + 2b)








.
Its upper-left 4 × 4 ker(B1q) subblock has leading principal minors 3ab, 8a2b2, 12a3b3, 12a3b5 > 0
for all a, b > 0 (Sylvester positive definite). Eliminating v0 subtracts 4b2 from (v1, v1), while
eliminating (u0, u1, u3) solves Muux = 2ab 13 =⇒x = (1
3, 1
6, 1
3)T (sum 5
6, subtracting 5
3ab from
each entry of the lower-right 2 × 2 block), giving the scaled Schur complement 3(4S −4κB1,pp) =
 ab−6bκ
ab
ab
3a2+ab−6aκ
 of exact determinant 3ab(12κ2 −(8a + 2b)κ + a2) (machine-checked for all
(a, b, κ) in Lean 4 Theorem 17). Multiplying by det(4B2,kk)/9 = 4
3a3b5 gives det(4B2q −4κB1q) =
4a4b6(12κ2 −(8a + 2b)κ + a2), corroborated on full 64 × 64 Q matrices in Suite 2.
Weight-e0 Z2-reduced blocks of C4 (Theorem 5.1(a)).
Under the reflection 1 ↔3 of
(u1, u2, u3; v1, v2, v3), the Z2-even basis (u1 + u3, u2, v1 + v3, v2) yields 8B1,ev = diag(0, 0, 4, 0) and
8B2,ev =





6
2
4
0
2
2
2
0
4
2
8
−2
0
0
−2
1




,
det
8B2,ev −8κB1,ev
 = 8(1 −4κ),
while the Z2-odd basis (u1 −u3, v1 −v3) yields 4B1,od = diag(0, 2) and 4B2,od = diag(1, 2) (Lean 4
Theorem 13).
Fixed-size Sd−1/Sd−2 reductions of Sd (Theorem 5.1(b)).
In the star center block (weight
e0, m = d −1 leaves), the Sm-invariant pair (U, V ) = (Pm
j=1 uj, Pm
j=1 vj) has norm factor m and
yields 4B1,sym = m diag(0, 1), 4B2,sym = m
 (m2+1)/4
m/2
m/2
(m+3)/4
, while each orthogonal difference
(uj −uk, vj −vk) yields 4B1,std = 2 diag(0, 1), 4B2,std = 2 diag(1
4, 3−m
4 ). In the leaf block (weight
e1, r = d −2 sibling leaves), the Sr-invariant 4-tuple (u0, P
j≥2 uj, v0, P
j≥2 vj) yields (14), while
each orthogonal sibling difference (uj −uk, vj −vk) (2 ≤j < k ≤d −1) yields 4B1,std = 0 and
4B2,std = 1
2I2 > 0. Every entry is corroborated directly across d = 3, . . . , 8 in Suite 4.
References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123, Springer (1985), 177–206.
[2] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci
curvature bounded below, Adv. Math. 394 (2022), 108129.
[3] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[4] M. Erbar and J. Maas, Ricci curvature of finite Markov chains via convexity of the entropy,
Arch. Ration. Mech. Anal. 206 (2012), 997–1038.
[5] L. Eriksson, Universal Degree-2 Commutator-Closure Criterion for Complete Bakry–Émery
Finiteness, Exact All-(N, λ) su(N) Cartan–Berger Curvature, so(N) Three-Level Spectrum
with D4 Triality, and Constructive Milnor Saturation, AIRR ARR-2026-66QFBXGVM58MPV18
v1 (2026).
15


--- PAGE BREAK ---

[PAGE 16]
[6] L. Eriksson, Universal Non-Hermitian GKSL Commutator-Closure Criterion, Coherent Hamil-
tonian Healing, Exact Bohr–RWA Invariance, Thermal Spin-j Curvature, and the Davies
Thermal Sign-Change & Connectivity Paradox, AIRR ARR-2026-6SB2173Z9888AVC0 v1 (2026).
[7] L. Gao, M. Junge, and N. LaRacuente, Fisher information and logarithmic Sobolev inequality
for matrix-valued functions, Ann. Henri Poincaré 21 (2020), 3409–3478.
[8] A. Mielke, Geodesic convexity of the relative entropy in reversible Markov chains, Calc. Var.
Partial Differential Equations 48 (2013), 1–31.
[9] M. Wirth and H. Zhang, Complete gradient estimates of quantum Markov semigroups, Comm.
Math. Phys. 387 (2021), 761–791.
16

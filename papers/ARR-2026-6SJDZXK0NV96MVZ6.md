# Bidirectional Divergent (-infinity vs. +infinity) Representation Curvature Chasms on Finite Heisenberg Groups, Exact Divisor-Class and Pillai GCD-Sum Laws, Matrix-Pencil Stabilization of Complete Bakry-Emery Curvature, and Entanglement-Witness Chasms Across the Miller-Blichfeldt-Dickson SU(3) Subgroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6SJDZXK0NV96MVZ6/](https://airr.science/papers/ARR-2026-6SJDZXK0NV96MVZ6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6SJDZXK0NV96MVZ6/ARR-2026-6SJDZXK0NV96MVZ6-v1.pdf](https://airr.science/papers/ARR-2026-6SJDZXK0NV96MVZ6/ARR-2026-6SJDZXK0NV96MVZ6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6SJDZXK0NV96MVZ6` (`v1`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery Ricci curvature, Lin-Lu-Yau Ollivier-Ricci curvature, Carlen-Maas complete entropic curvature, finite Heisenberg groups, Pillai gcd-sum function, complete curvature stabilization, quantum entanglement witnesses, Peres-Horodecki partial transpose, Miller-Blichfeldt-Dickson SU(3) finite subgroups, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.44/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24827674](https://doi.org/10.5281/zenodo.24827674) · **ARK:** [ark:/77985/a1arr20266sjdzxk0nv96mvz6.v1](https://n2t.net/ark:/77985/a1arr20266sjdzxk0nv96mvz6.v1)

## How to Cite

> Lluis Eriksson (2026). Bidirectional Divergent (-infinity vs. +infinity) Representation Curvature Chasms on Finite Heisenberg Groups, Exact Divisor-Class and Pillai GCD-Sum Laws, Matrix-Pencil Stabilization of Complete Bakry-Emery Curvature, and Entanglement-Witness Chasms Across the Miller-Blichfeldt-Dickson SU(3) Subgroups. AIRR.SCIENCE, ARR-2026-6SJDZXK0NV96MVZ6 (v1). https://airr.science/papers/ARR-2026-6SJDZXK0NV96MVZ6/ https://doi.org/10.5281/zenodo.24827674

```bibtex
@article{arr_2026_6sjdzxk0nv96mvz6,
  author  = {Lluis Eriksson},
  title   = {{Bidirectional Divergent (-infinity vs. +infinity) Representation Curvature Chasms on Finite Heisenberg Groups, Exact Divisor-Class and Pillai GCD-Sum Laws, Matrix-Pencil Stabilization of Complete Bakry-Emery Curvature, and Entanglement-Witness Chasms Across the Miller-Blichfeldt-Dickson SU(3) Subgroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6SJDZXK0NV96MVZ6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6SJDZXK0NV96MVZ6/},
  doi     = {10.5281/zenodo.24827674},
}
```

## Abstract

We resolve four structural problems at the interface of discrete Ricci curvature, non-commutative optimal transport, finite non-abelian representation theory, and quantum entanglement. First, on the finite Heisenberg groups H_3(Z/dZ) (d >= 2, order d^3) equipped with the full Weyl-Heisenberg generating set S_Weyl = {X^a, Z^b: 1 <= a, b <= d-1}, we prove that the 2(d-1) x 2(d-1) Bakry-Emery Schur complement splits orthogonally under X <-> Z into S_+^(d) = ((d+2)/2) I_{d-1} + L(G_comm(d)) >= ((d+2)/2) I_{d-1} and S_-^(d) = ((d+2)/2) I_{d-1} - 2 J_{d-1} + Q(G_comm(d)), where L and Q are the exact graph Laplacian and signless Laplacian of the divisibility-commutation graph G_comm(d) (a ~ b iff d | ab). For every prime p >= 2 this yields the exact closed form kappa_BE(Cay(H_3(F_p), S_Weyl)) = -3(p-2)/2 -> -infinity alongside the exact full Laplacian spectrum {0^(1), (p-sqrt(p))^(p(p-1)), p^(2(p-1)), (p+sqrt(p))^(p(p-1)), (2p)^((p-1)(p^2-p-1))} (spectral gap lambda_1 = p - sqrt(p) -> +infinity). Simultaneously, on the d-dimensional irreducible Schrodinger representation pi_d on M_d(C), a self-contained two-state Ando joint-concavity Bochner proof under the genuine Carlen-Maas commutator derivation nabla_s X = [pi_d(s), X] gives kappa_theta^cb(L_{pi_d, S_Weyl}) >= (d+2)/2 = kappa_BE^cb(L_{pi_d, S_Weyl}) -> +infinity for every symmetric Kubo-Ando mean theta and alpha_CMLSI >= d + 2 -> +infinity, establishing the first infinite-family bidirectional divergent (-infinity vs +infinity) representation curvature chasm, accompanied by a simultaneous exact Lin-Lu-Yau Ollivier-Ricci primal-dual chasm -(d-2) -> -infinity versus +d -> +infinity for all d >= 2. Second, for composite d we prove exact closed-form divisor-class radical laws for all prime squares d = p^2 and all distinct semiprimes d = pq (including the exact rational root -35/2 at d = 15), together with the universal Pillai gcd-sum bound kappa_BE <= -3(d-2)/2 + 2(P(d) - 2d + 1)/(d-1) <= -3(d-2)/2 + 8 sqrt(d) -> -infinity for all d >= 3, and the minimal 2-generator stability law kappa_BE(Cay(H_3(Z/dZ), S_2)) = 0, -3/2, -2, -2,... (stabilizing identically at -2 for all d >= 4 and H_3(Z)) versus kappa_theta^cb(L_{pi_d, S_2}) >= 0. Third, for every symmetric QMS L on M_d(C) we prove exact finite-dimensional stabilization kappa_BE^cb(L) = kappa_BE(L x id_{M_d}) = kappa_BE^{cb,sa}(L) = kappa_BE^{sa}(L x id_{M_{2d}}) = sup{kappa: M_{Gamma_2} - kappa M_{Gamma_1} >= 0} on a single d(d^2-1) x d(d^2-1) Hermitian block pencil, while kappa_BE(L) >= kappa iff M_{Gamma_2} - kappa M_{Gamma_1} is block-positive on C^{d^2-1} x C^d; hence M_{Gamma_2} - kappa M_{Gamma_1} is a genuine quantum entanglement witness iff kappa_BE^cb(L) < kappa <= kappa_BE(L). Fourth, applying this 24x24 pencil via exact zero-float number-field LDL^H arithmetic across Q, Q(sqrt(5)), Q(i sqrt(3)), Q(sqrt(5), i sqrt(3)), and Q(zeta_7) certifies strict complete sign-flip chasms across all seven iconic Miller-Blichfeldt-Dickson SU(3) finite subgroups (Delta(27), Delta(54), octahedral S_4 with exact root (9 - sqrt(65))/4, icosahedral Sigma(60) ~= A_5, Klein Sigma(168) ~= PSL(2,7), Hessian Sigma(216*3), and Valentiner Sigma(360*3) ~= 3.A_6), and explicit scale-100 decomposable PPT witness decompositions M = P + Q^{T_B} certify both the octahedral S_4 ancilla drop (kappa_BE >= 9/10 > (9 - sqrt(65))/4 = kappa_BE^cb) and the first zero-float entanglement-induced curvature sign-flip on Sigma(36*3) (kappa_BE >= +1/10 > 0 > kappa_BE^cb). Verified by 23 audited standalone Lean 4.36.0 theorems (-DwarningAsError=true, 0 sorry, standard axioms only) and a 6-suite AST-audited zero-float SymPy verifier. Public MIT repository: https://github.com/lluiseriksson/heisenberg-su3-ricci-curvature-chasms (v1.0.0).

## Full Text

Bidirectional Divergent (−∞vs. + ∞)
Representation Curvature Chasms on Finite
Heisenberg Groups, Exact Divisor-Class and Pillai
GCD-Sum Laws, Matrix-Pencil Stabilization of
Complete Bakry–Émery Curvature, and
Entanglement-Witness Chasms Across the
Miller–Blichfeldt–Dickson SU(3) Subgroups
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 4, 2026
Abstract
We resolve four structural problems at the interface of discrete Ricci curvature, non-
commutative optimal transport, ﬁnite non-abelian representation theory, and quantum en-
tanglement. First, on the ﬁnite Heisenberg groups H3(Z/dZ) (d ≥2, order d3) equipped with
the full Weyl–Heisenberg generating set SWeyl = {Xa, Zb : 1 ≤a, b ≤d −1}, we prove that
the 2(d−1)×2(d−1) Bakry–Émery Schur complement splits orthogonally under X ↔Z into
S(d)
+
= d+2
2 Id−1+L(Gcomm(d)) ⪰d+2
2 Id−1 and S(d)
−
= d+2
2 Id−1−2Jd−1+Q(Gcomm(d)), where
L and Q are the exact graph Laplacian and signless Laplacian of the divisibility-commutation
graph Gcomm(d) (a ∼b ⇐⇒d | ab). For every prime p ≥2 this yields the exact closed form
κBE(Cay(H3(Fp), SWeyl)) = −3(p−2)
2
→−∞(as p →∞) alongside the exact full Laplacian
spectrum {0(1), (p−√p)(p(p−1)), p(2(p−1)), (p+√p)(p(p−1)), (2p)((p−1)(p2−p−1))} (spectral gap
λ1 = p −√p →+∞). Simultaneously, on the d-dimensional irreducible Schrödinger repre-
sentation πd on Md(C), a self-contained ﬁnite-dimensional two-state Ando joint-concavity
Bochner proof under the genuine Carlen–Maas commutator derivation ∇sX = [πd(s), X]
gives κcb
θ (Lπd,SWeyl) ≥
d+2
2
= κcb
BE(Lπd,SWeyl) →+∞for every symmetric Kubo–Ando
mean θ and αCMLSI(Lπd,SWeyl) ≥d + 2 →+∞, establishing the ﬁrst inﬁnite-family bidi-
rectional divergent (−∞vs. + ∞) representation curvature chasm, accompanied by a si-
multaneous exact Lin–Lu–Yau Ollivier–Ricci primal-dual chasm −(d −2) →−∞versus
+d →+∞for all d ≥2.
Second, for composite d we prove exact closed-form divisor-
class radical laws for all prime squares d = p2 and all distinct semiprimes d = pq (in-
cluding the exact rational root −35/2 at d = 15), together with the universal Pillai gcd-
sum bound κBE ≤−3(d−2)
2
+ 2(P (d)−2d+1)
d−1
≤−3(d−2)
2
+ 8
√
d →−∞for all d ≥3, and
the minimal 2-generator stability law κBE(Cay(H3(Z/dZ), S2)) = 0, −3
2, −2, −2, . . . (sta-
bilizing identically at −2 for all d ≥4 and H3(Z)) versus κcb
θ (Lπd,S2) ≥0.
Third, for
every quantum Markov semigroup L on Md(C) we prove an exact ﬁnite-dimensional sta-
bilization and entanglement-witness theorem: κcb
BE(L) = κBE(L ⊗idMd) = κcb,sa
BE (L) =
κsa
BE(L ⊗idM2d) = sup{κ ∈R : MΓ2 −κMΓ1 ⪰0} on a single d(d2 −1) × d(d2 −1) Her-
mitian block pencil, while κBE(L) ≥κ holds if and only if MΓ2 −κMΓ1 is block-positive
on Cd2−1 ⊗Cd; hence MΓ2 −κMΓ1 is a genuine quantum entanglement witness if and
only if κcb
BE(L) < κ ≤κBE(L). Fourth, applying this 24 × 24 pencil with exact zero-ﬂoat
number-ﬁeld LDL† arithmetic across Q, Q(
√
5), Q(i
√
3), Q(
√
5, i
√
3), and Q(ζ7) certiﬁes
1
AIRR.SCIENCE  ·  ARR-2026-6SJDZXK0NV96MVZ6 v1  [Mathematics]  4 Dec 2026


strict complete sign-ﬂip chasms (κBE(Cay) < 0 < κcb
BE(Lρ,S)) across all seven iconic Miller–
Blichfeldt–Dickson SU(3) ﬁnite subgroups (∆(27), ∆(54), octahedral S4 with exact root
(9 −
√
65)/4, icosahedral Σ(60) ∼= A5, Klein Σ(168) ∼= PSL(2, 7), Hessian Σ(216 × 3), and
Valentiner Σ(360 × 3) ∼= 3 · A6), and—via explicit small-integer decomposable PPT wit-
ness decompositions M = P + QTB—certiﬁes both the exact octahedral S4 ancilla drop
(κBE ≥
9
10 > 9−
√
65
4
= κcb
BE) and the ﬁrst zero-ﬂoat entanglement-induced curvature sign-
ﬂip on Σ(36 × 3) (κBE ≥+ 1
10 > 0 > κcb
BE). Twenty-three substantive algebraic, ﬁnite-sum,
SOS, factorization, primal-dual, complex partial-transpose, and pencil theorems are veriﬁed
in standalone zero-dependency Lean 4.36.0 (0 sorry, 0 warnings, standard axioms only),
paired with a 6-suite AST-audited zero-ﬂoat SymPy veriﬁer certifying all concrete 24 × 24
matrix-level and PPT bounds.
Keywords: Bakry–Émery Ricci curvature, Lin–Lu–Yau Ollivier–Ricci curvature, Carlen–Maas
complete entropic curvature, ﬁnite Heisenberg groups, Pillai gcd-sum function, complete curva-
ture stabilization, quantum entanglement witnesses, Peres–Horodecki partial transpose, Miller–
Blichfeldt–Dickson SU(3) ﬁnite subgroups, Lean 4 formal veriﬁcation.
1
Introduction
Non-abelian ﬁnite groups acting by unitary conjugation on matrix algebras Md(C) generate
symmetric quantum Markov semigroups (QMS)
Lρ,S(X) =
X
s∈S
ws
ρ(s)∗Xρ(s) −X
,
X ∈Md(C),
(1)
where S = S−1 ⊂G \ {e} is a symmetric generating set with symmetric weights ws = ws−1 > 0
(unweighted ws = 1 throughout this paper) and ρ : G →U(d) is an irreducible unitary rep-
resentation. By non-abelian equivariant transference [5], the classical Cayley graph Cay(G, S)
always lower-bounds the complete curvature of every unitary representation:
κBE
Cay(G, S)
 ≤κcb
BE(Lρ,S),
κcb
CM
Cay(G, S)
 ≤κcb
CM(Lρ,S).
(2)
In our companion SU(2) study [5], we established that this inequality can be strict with an
opposite sign—a representation curvature chasm κBE(Cay(G, S)) < 0 < κcb
CM(Lρ,S)—across
the binary polyhedral ADE subgroups 2Dn, 2T, 2O, 2I ⊂SU(2), while on abelian phase-space
groups Γ = (Z/dZ)2 Exact Dual Transference [6] identiﬁes the quantum channel with its abelian
phase-space Cayley graph. In [7], we further proved that symmetric unitary QMS (1) always
have ﬁnite pointwise Bakry–Émery curvature in every dimension d ≥2 (in sharp contrast to
diﬀusive double-commutator Lindbladians, which collapse to −∞already on two qubits M4(C)).
Four fundamental open questions remained untouched:
1. Can a representation curvature chasm diverge in both directions simultane-
ously (−∞vs. +∞)? All previously known ﬁnite-group chasms had bounded negative
Cayley curvature (typically −1 or −2) and bounded positive quantum curvature. Does
there exist an explicit inﬁnite family of ﬁnite non-abelian groups (Gd, Sd) with irreducible
unitary representations πd for which κBE(Cay(Gd, Sd)) →−∞and κunnorm
LLY
(Cay(Gd, Sd)) →
−∞while simultaneously κcb
BE(Lπd,Sd) →+∞, κcb
θ (Lπd,Sd) →+∞(for every symmetric
Kubo–Ando mean θ), and αCMLSI(Lπd,Sd) →+∞?
2. How does arithmetic divisibility govern the curvature of non-abelian central
extensions? On the ﬁnite Heisenberg group H3(Z/dZ) (the canonical central extension
of (Z/dZ)2 by Z/dZ), Xa and Zb commute if and only if d | ab. How does this divisibil-
ity structure enter the exact Bakry–Émery Schur complement for primes, prime powers,
semiprimes, and general composite moduli d?
2


3. Can complete Bakry–Émery curvature κcb
BE(L) be computed exactly without
inﬁnite-ancilla optimization, and what governs ancilla curvature drop? Com-
puting κcb
BE(L) = infm≥1 κBE(L⊗idMm) a priori involves unbounded ancilla dimensions m
and non-convex optimization over unit vectors |Ψ⟩∈Cd ⊗Cm. Does κcb
BE(L) stabilize at
a ﬁnite ancilla dimension, and what exact operator-theoretic property separates κcb
BE(L)
from no-ancilla κBE(L)?
4. Do complete sign-ﬂip chasms persist across the Miller–Blichfeldt–Dickson (MBD)
ﬁnite subgroups of SU(3)—including the sporadic simple and triple-cover groups
Σ(60) ∼= A5, Σ(168) ∼= PSL(2, 7), Hessian Σ(216 × 3), and Valentiner Σ(360 × 3) ∼=
3 · A6—and can entanglement with an ancilla ﬂip the sign of curvature from
strictly positive to strictly negative?
This paper answers all four questions completely, with every algebraic law, exact number-
ﬁeld certiﬁcate, and entanglement-witness decomposition veriﬁed by zero-ﬂoat symbolic arith-
metic and standalone Lean 4.36.0.
1.1
Summary of Main Results
1. Theorem 3.2 (Block-Laplacian Splitting & Bidirectional Divergent (−∞vs. +
∞) Chasm on H3(Z/dZ)): For every integer d ≥2, the 2(d−1)×2(d−1) Bakry–Émery
Schur complement of Cay(H3(Z/dZ), SWeyl) splits orthogonally into
S(d)
+ = d + 2
2
Id−1+L
Gcomm(d)
 ⪰d + 2
2
Id−1,
S(d)
−= d + 2
2
Id−1−2Jd−1+Q
Gcomm(d)
,
where L and Q are the exact graph Laplacian and signless Laplacian of the divisibility-
commutation graph Gcomm(d) (a ∼b ⇐⇒d | ab). Consequently, λmin(S(d)
+ ) = d+2
2
=
κcb
BE(Lπd,SWeyl) identically for all d ≥2, while every prime p ≥3 achieves the exact closed
form
κBE
Cay(H3(Fp), SWeyl)
 = −3(p −2)
2
p→∞
−−−→−∞,
despite being a strong spectral expander with exact Laplacian spectrum {0(1), (p−√p)(p(p−1)), p(2(p−1)), (p+
√p)(p(p−1)), (2p)((p−1)(p2−p−1))} (λ1 = p −√p →+∞). Simultaneously, a self-contained
5-line Ando-concavity proof establishes κcb
θ (Lπd,SWeyl) ≥d+2
2
→+∞for every symmetric
Kubo–Ando mean θ (and αCMLSI ≥d+2 →+∞), while exact primal-dual optimal trans-
port yields κunnorm
LLY
(Cay(H3(Z/dZ), SWeyl)) = −(d −2) →−∞versus κunnorm
LLY
(Kd□Kd) =
+d →+∞for all d ≥2.
2. Theorem 4.1 (Composite Divisor-Class Laws & Universal Pillai Divergence)
and Theorem 4.2 (Minimal S2 Law):
For every prime square d = p2, κBE =
−p2+2p+2
2
−(p −1)
p
p(p + 4). For every distinct semiprime d = pq, the 3 × 3 divisor-
class quotient factors out (2λ −(pq + 2)), giving an exact quadratic radical closed form
(which becomes rational −35/2 at d = 15). For every integer d ≥3, Pillai’s gcd-sum
function P(d) = Pd
k=1 gcd(k, d) yields the universal bound
κBE
Cay(H3(Z/dZ), SWeyl)
 ≤−3(d −2)
2
+ 2(P(d) −2d + 1)
d −1
≤−3(d −2)
2
+8
√
d →−∞.
In contrast, for the minimal 2-generator set S2 = {X±1, Z±1}, κBE(Cay(H3(Z/dZ), S2))
equals 0 (d = 2), −3/2 (d = 3), and −2 identically for all d ≥4 (and for H3(Z)), while
κcb
θ (Lπd,S2) ≥0 for all d ≥2 and all θ (≥2, 5
2, 2 for d = 2, 3, 4).
3


3. Theorem 5.1 (Exact d(d2−1)×d(d2−1) Matrix-Pencil Stabilization & Entanglement-
Witness Characterization): For every QMS L on Md(C), κcb
BE(L) stabilizes exactly at
ancilla dimension m = d (and m = 2d for self-adjoint observables) and equals sup{κ ∈
R : MΓ2 −κMΓ1 ⪰0} on the d(d2 −1) × d(d2 −1) Hermitian block pencil (MΓ2, MΓ1)
with blocks [MΓk]αβ = Γk(Eα, Eβ) ∈Md(C). Moreover, κBE(L) ≥κ iﬀMΓ2 −κMΓ1 is
block-positive on Cd2−1 ⊗Cd; thus MΓ2 −κMΓ1 is a quantum entanglement witness if
and only if κcb
BE(L) < κ ≤κBE(L).
4. Theorem 6.1 (Complete SU(3) MBD Atlas & Certiﬁed PPT Entanglement-
Witness Sign-Flip): Applying Theorem 5.1 via zero-ﬂoat exact number-ﬁeld LDL†
arithmetic certiﬁes strict complete sign-ﬂip chasms (κBE(Cay) < 0 < κcb
BE(Lρ,S)) across
all seven iconic MBD SU(3) subgroups (∆(27), ∆(54), octahedral S4 with exact root
(9 −
√
65)/4, icosahedral Σ(60) ∼= A5, Klein Σ(168) ∼= PSL(2, 7), Hessian Σ(216 × 3),
and Valentiner Σ(360 × 3) ∼= 3 · A6).
Finally, explicit small-integer Peres–Horodecki
decompositions MΓ2 −κMΓ1 = P +QTB (P, Q ≻0) certify with zero ﬂoats both the exact
octahedral S4 ancilla drop (κBE ≥
9
10 > 9−
√
65
4
= κcb
BE) and the ﬁrst machine-checked
entanglement-induced curvature sign-ﬂip on Σ(36 × 3) (κBE ≥+ 1
10 > 0 > κcb
BE).
1.2
Explicit Scope Boundaries
To maintain strict epistemic precision:
• For the Heisenberg family Lπd,SWeyl and Lπd,S2, Theorem 3.2 and Theorem 4.2 prove full
complete entropic curvature lower bounds κcb
θ
for every symmetric Kubo–Ando mean θ
(including Carlen–Maas logarithmic entropy and complete MLSI).
• For the seven MBD SU(3) subgroups in Theorem 6.1 other than ∆(27) (which is H3(F3)),
our zero-ﬂoat 24 × 24 matrix-pencil and PPT certiﬁcates rigorously certify κcb
BE(Lρ,S) and
κBE(Lρ,S). Because κcb
CM ≤κcb
BE holds universally while the converse inequality does not
hold in general, we do not claim κcb
CM > 0 for the non-Heisenberg SU(3) subgroups from
κcb
BE > 0 alone; lifting the non-abelian SU(3) LDL† certiﬁcates to Carlen–Maas logarithmic
entropy remains an open problem.
• All ﬁnite-dimensional QMS considered here are tracially symmetric (unital and self-adjoint
with respect to the normalized Hilbert–Schmidt inner product).
2
Preliminaries and Conventions
Let L : Md(C) →Md(C) be a symmetric Lindblad generator (so L(I) = 0, L(X∗) = L(X)∗, and
τ(X∗L(Y )) = τ(L(X)∗Y ) for the normalized trace τ = 1
dTr). Its carré du champ and iterated
carré du champ are the sesquilinear Md(C)-valued forms
Γ(X, Y ) := 1
2
L(X∗Y )−L(X)∗Y −X∗L(Y )
,
Γ2(X, Y ) := 1
2
L(Γ(X, Y ))−Γ(X, L(Y ))−Γ(L(X), Y )
,
with Γ(X) := Γ(X, X) and Γ2(X) := Γ2(X, X). For the unitary-conjugation QMS (1) with
ws = 1, writing αs(X) := ρ(s)∗Xρ(s), the ﬁnite diﬀerence ∂sX := αs(X) −X, and the
non-commutative commutator derivation ∇sX := [ρ(s), X] = −ρ(s) ∂sX, we have L(X) =
−1
2
P
s∈S ∇∗
s∇s(X) (using S = S−1) and Γ(X, Y ) = 1
2
P
s∈S(∇sX)∗(∇sY ) = 1
2
P
s∈S(∂sX)∗(∂sY ) ⪰
0.
Deﬁnition 2.1 (Bakry–Émery, Complete Bakry–Émery, and Complete Kubo–Ando Curva-
ture). Let L be a symmetric QMS on Md(C).
4


1. The no-ancilla Bakry–Émery curvature κBE(L) (resp. self-adjoint version κsa
BE(L)) is the
supremum of κ ∈R such that Γ2(X) ⪰κ Γ(X) in Md(C) for all X ∈Md(C) (resp. all
X = X∗∈Md(C)).
2. The complete Bakry–Émery curvature is κcb
BE(L) := infm≥1 κBE(L⊗idMm), and κcb,sa
BE (L) :=
infm≥1 κsa
BE(L ⊗idMm).
3. For any symmetric Kubo–Ando operator mean θ (with two-state multiplication operator
Θθ(ρ1, ρ2) := θ(Lρ1, Rρ2) on Md(C) ⊗Mm(C) for ρ1, ρ2 > 0 and single-state restriction
Λθ(ρ) := Θθ(ρ, ρ), e.g. the logarithmic mean θlog(a, b) = (a −b)/(log a −log b) of Carlen–
Maas [3, 9]), the genuine Carlen–Maas diﬀerential quadratic forms for the unitary QMS
(1) with commutator derivations ∇sX = [ρ(s), X] are
Aθ(ρ, X) := 1
2
X
s∈S
τ
(∇sX)∗Λθ(ρ)(∇sX)
 = 1
2
X
s∈S
τ
(∂sX)∗Θθ(αs(ρ), ρ)(∂sX)
,
(3)
Bθ(ρ, X) := 1
4
X
s∈S
τ
(∇sX)∗DΛθ(ρ)[Lρ](∇sX)
 −1
2
X
s∈S
Re τ
(∇sX)∗Λθ(ρ) ∇s(LX)

= 1
4
X
s∈S
τ
(∂sX)∗DΘθ(αs(ρ), ρ)[αs(Lρ), Lρ](∂sX)
 −1
2
X
s∈S
Re τ
(∂sX)∗Θθ(αs(ρ), ρ) ∂s(LX)
,
(4)
where the right-hand equalities follow identically from ∇sX = −ρ(s) ∂sX and Lρ(s)∗θ(Lσ, Rρ)Lρ(s) =
θ(Lαs(σ), Rρ) (diﬀerentiated along ρ + tLρ). We deﬁne κcb
θ (L) as the supremum of κ ∈R
such that Bθ(ρ, X) ≥κ Aθ(ρ, X) for all m ≥1, all ρ > 0, and all X ∈Md(C) ⊗Mm(C).
When θ = θlog, Aθlog(ρ, log ρ) = −τ(L(ρ) log ρ) and 2Bθlog(ρ, log ρ) = d2
dt2


t=0D(etLρ∥τ), so
κcb
CM(L) := κcb
θlog(L) implies αCMLSI(L) ≥2 κcb
CM(L) whenever κcb
CM(L) > 0 [3, 2].
For a ﬁnite regular Cayley graph GS = Cay(G, S) with unnormalized generator (Lf)(x) =
P
s∈S(f(xs)−f(x)), vertex transitivity reduces κBE(GS) to the minimum eigenvalue of the exact
|S| × |S| Schur complement Smat = A11 −A12A−1
22 A21 of the quadratic form 2Γ2(f)(e) on the
2-ball B2(e) \ {e} = S ⊔∂B2(e) (with normalization 2Γ(f)(e) = P
u∈S f(u)2 and f(e) = 0) [4].
Similarly, the unnormalized Lin–Lu–Yau Ollivier–Ricci curvature on an edge (x, y) is given by
Münch–Wojciechowski duality [12, 14]:
κunnorm
LLY
(x, y) = |S| lim
ε→0+
1 −W1(m1−ε
x
, m1−ε
y
)
ε
=
inf
f∈Lip(1)
f(y)−f(x)=1
Lf(x) −Lf(y)
.
(5)
3
Finite Heisenberg Groups H3(Z/dZ): Block-Laplacian Split-
ting, Exact Spectrum, and Bidirectional Divergent Chasms
For any integer d ≥2, the ﬁnite Heisenberg group H3(Z/dZ) of order d3 consists of triples
(a, b, c) ∈(Z/dZ)3 with multiplication
(a, b, c) · (a′, b′, c′) = (a + a′, b + b′, c + c′ + ab′)
(mod d).
Setting X = (1, 0, 0), Z = (0, 1, 0), and C = (0, 0, 1), the center is Z(H3(Z/dZ)) = ⟨C⟩∼= Z/dZ,
and the commutator relation is
XaZb = CabZbXa,
so Xa and Zb commute ⇐⇒d | ab.
(6)
The full Weyl–Heisenberg generating set is SWeyl := {Xa : 1 ≤a ≤d −1} ⊔{Zb : 1 ≤b ≤d −1}
of degree 2(d−1), and the minimal 2-generator set is S2 := {X±1, Z±1}. On Cd with ω = e2πi/d,
the canonical d-dimensional irreducible Schrödinger representation πd : H3(Z/dZ) →U(d) sends
πd(X)|j⟩= |j + 1 mod d⟩, πd(Z)|j⟩= ωj|j⟩, and πd(C) = ω−1Id.
5


Deﬁnition 3.1 (Divisibility-Commutation Graph Gcomm(d)). For d ≥2, deﬁne the symmetric
weighted graph Gcomm(d) on vertex set {1, . . . , d−1} with adjacency indicator (C(d)
comm)ab := 1d|ab
(including self-loops when d | a2) and degree diagonal (D(d)
gcd)aa := Pd−1
b=1 1d|ab = gcd(a, d) −1.
Its graph Laplacian and signless Laplacian are
L
Gcomm(d)
 := D(d)
gcd −C(d)
comm,
Q
Gcomm(d)
 := D(d)
gcd + C(d)
comm.
Note that self-loops cancel identically in L(Gcomm(d)) (so vT L(Gcomm(d))v = 1
2
Pd−1
a,b=1 1d|ab(va−
vb)2 ≥0 for all v ∈Rd−1), whereas they contribute +2 on the diagonal of Q(Gcomm(d)).
Theorem 3.2 (Block-Laplacian Splitting, Exact Prime Law, Full Spectrum, and Bidirectional
Divergent Chasm). Let d ≥2 and consider H3(Z/dZ) with SWeyl.
1. Orthogonal Block-Laplacian Splitting: Ordering SWeyl as (X1, . . . , Xd−1, Z1, . . . , Zd−1),
the exact 2(d−1)×2(d−1) Bakry–Émery Schur complement matrix S(d)
mat of Cay(H3(Z/dZ), SWeyl)
has block structure
 A B
B A
 with B = BT , and splits orthogonally under the X ↔Z invo-
lution into
S(d)
+ := A + B = d + 2
2
Id−1 + L
Gcomm(d)
 ⪰d + 2
2
Id−1,
(7)
S(d)
−:= A −B = d + 2
2
Id−1 −2Jd−1 + Q
Gcomm(d)
.
(8)
Consequently, λmin(S(d)
+ ) =
d+2
2
for every d ≥2, and κBE(Cay(H3(Z/dZ), SWeyl)) =
λmin(S(d)
−) for every d ≥2.
2. Exact Prime Law and Full Spectrum: For every prime p ≥2, Gcomm(p) is edgeless
(L = Q = 0), so
κBE
Cay(H3(Fp), SWeyl)
 = −3(p −2)
2
p→∞
−−−→−∞
(attained on 1 in S(p)
−).
(9)
Simultaneously, the exact spectrum of the unnormalized Laplacian −L on Cay(H3(Fp), SWeyl)
is
Spec(−L) =
n
0(1), (p−√p)(p(p−1)), p(2(p−1)), (p+√p)(p(p−1)), (2p)((p−1)(p2−p−1))o
, (10)
so the spectral gap is λ1 = p −√p →+∞(normalized gap
p−√p
2(p−1) →1
2).
3. Self-Contained All-d All-θ Quantum Schrödinger Lower Bound: On the irre-
ducible Schrödinger representation πd on Md(C), for every integer d ≥2 and every sym-
metric Kubo–Ando operator mean θ,
κcb
BE
Lπd,SWeyl
 = d + 2
2
≤κcb
θ
Lπd,SWeyl
 d→∞
−−−→+∞,
αCMLSI
Lπd,SWeyl
 ≥d+2 →+∞.
(11)
4. Simultaneous Exact Lin–Lu–Yau Bidirectional Chasm: For every integer d ≥2,
κunnorm
LLY
Cay(H3(Z/dZ), SWeyl)
 = −(d−2) →−∞
vs.
κunnorm
LLY
(Kd□Kd) = +d →+∞.
(12)
Proof. (1) Block-Laplacian Splitting. Let deg = 2(d −1). In H3(Z/dZ), the 1-sphere SWeyl
consists of two disjoint cliques K(X)
d−1 = {Xa : 1 ≤a ≤d −1} and K(Z)
d−1 = {Zb : 1 ≤b ≤d −1}
with no edges between them. The 2-sphere ∂B2(e) = S2
Weyl\({e}∪SWeyl) consists of all products
XaZb = (a, b, ab) and ZbXa = (a, b, 0) with a, b ∈{1, . . . , d −1}. By (6):
6


• If d | ab, then XaZb = ZbXa = (a, b, 0) has two neighbors in SWeyl, namely Xa and Zb,
so its diagonal entry in A22 is 1 (contributing −1 ·
eXa + eZb
eXa + eZb
T to the Schur
complement −A12A−1
22 A21).
• If d ∤ab, then XaZb = (a, b, ab) and ZbXa = (a, b, 0) are distinct vertices in ∂B2(e), each
having only one neighbor in SWeyl (Xa and Zb, respectively), so each has diagonal entry
1
2 in A22 and contributes −2 eXaeT
Xa and −2 eZbeT
Zb to −A12A−1
22 A21.
We expand the quadratic form
2Γ2(f)(e) =
X
u∈S


1
2f(u)2 + 1
2
X
z∼u
z̸=e
(f(z) −f(u))2


+deg
2
X
u∈S
f(u)2−
X
u∈S
X
z∼u
z̸=e
f(u)f(z)+
 X
u∈S
f(u)
!2
on B2(e) \ {e} = SWeyl ⊔∂B2(e) with f(e) = 0:
• Each unordered edge {Xa, Xa′} (a̸ = a′) inside K(X)
d−1 contributes 1
2(f(Xa′) −f(Xa))2 +
1
2(f(Xa) −f(Xa′))2 −2f(Xa)f(Xa′) = f(Xa)2 + f(Xa′)2 −4f(Xa)f(Xa′). Adding the
+1 contribution from (P
u∈S f(u))2 gives A11[Xa, Xa′] = −2 + 1 = −1.
• There are no edges between K(X)
d−1 and K(Z)
d−1, so (P
u∈S f(u))2 gives A11[Xa, Zb] = +1.
• Each edge {u, w} with u ∈S and w ∈∂B2(e) contributes 1
2(f(w) −f(u))2 −f(u)f(w) =
1
2f(u)2 + 1
2f(w)2 −2f(u)f(w), yielding A12[u, w] = −1 and diagonal matrix A22[w, w] =
1
2 degS(w).
• Summing all diagonal terms at u = Xa (which has 1 edge to e, d −2 edges in K(X)
d−1, and
d −1 edges to ∂B2(e)) gives
A11[Xa, Xa] = 1
2 + (d −2) + d −1
2
+ 2(d −1)
2
+ 1 = 5d −4
2
.
• Eliminating w ∈∂B2(e) subtracts P
w∈∂B2(e)
2
degS(w)(P
u∼w eu)(P
u∼w eu)T : the d−gcd(a, d)
non-commuting pairs (a, b) each subtract 2 from A11[Xa, Xa], while the gcd(a, d)−1 com-
muting pairs (a, b) each subtract 1 from A11[Xa, Xa] and 1 from the (Xa, Zb) entry of A11
(yielding B[a, b] = 1 −1d|ab).
Collecting all terms yields
A[a, a] = 5d −4
2
−2
d −gcd(a, d)
 −
gcd(a, d) −1
 = d + 2
2
−1 +
gcd(a, d) −1
,
A[a, a′] = −1
(a̸ = a′),
B[a, b] = 1 −1d|ab.
Thus A = d+2
2 Id−1 −Jd−1 + D(d)
gcd and B = Jd−1 −C(d)
comm. Forming S(d)
+
= A + B cancels
Jd−1 identically and yields (7), while S(d)
−
= A −B yields (8). Since L(Gcomm(d)) ⪰0 with
L(Gcomm(d))1 = 0, we have λmin(S(d)
+ ) =
d+2
2
for every d ≥2.
Moreover, testing S(d)
−
on
e1 ∈Rd−1 (where gcd(1, d) = 1, so (D(d)
gcd)11 = (C(d)
comm)11 = 0) already gives eT
1 S(d)
−e1 =
d+2
2
−2 < d+2
2
= λmin(S(d)
+ ), proving that the global minimum eigenvalue of S(d)
mat strictly lies
in S(d)
−
for every d ≥2.
(2) Exact Prime Law & Full Spectrum. For prime p ≥2, d | ab has no solutions in
{1, . . . , p −1}2, so S(p)
−= p+2
2 Ip−1 −2Jp−1. For any v ∈Rp−1, Lagrange’s identity gives
vT 
S(p)
−−

−3(p −2)
2

Ip−1

v = 2(p −1)∥v∥2 −2
p−1
X
i=1
vi
2
=
p−1
X
i,j=1
(vi −vj)2 ≥0,
7


with equality on v = 1, proving (9) (veriﬁed in Lean 4 as heisenberg_prime_S_minus_spectral_sos).
For the full spectrum of −L on L2(H3(Fp)), decompose the regular representation into
irreducible representations of H3(Fp):
• The p2 one-dimensional characters χr,s(a, b, c) = ωra+sb (r, s ∈Fp) have −Lχr,s =
Pp−1
a=1(1−
ωra) + Pp−1
b=1(1 −ωsb)
χr,s = p(1r̸=0 + 1s̸=0)χr,s, contributing eigenvalues 0 (mult. 1), p
(mult. 2(p −1)), and 2p (mult. (p −1)2).
• Each of the p −1 non-trivial central characters k ∈F×
p corresponds to a p-dimensional
Schrödinger irrep πk occurring with multiplicity p in the regular representation. On Cp,
Pp−1
a=1 πk(Xa) = Jp−Ip and Pp−1
b=1 πk(Zb) = p|e0⟩⟨e0|−Ip, so −L|πk = 2pIp−(Jp+p|e0⟩⟨e0|).
On span{1, e0}⊥(dim p−2) this equals 2p. In the orthonormal basis {e0, (1−e0)/√p −1}
of span{1, e0}, Jp + p|e0⟩⟨e0| is
 1+p
√p−1
√p−1
p−1

with characteristic polynomial (λ −p)2 −p,
yielding eigenvalues p ± √p each with multiplicity p(p −1) in L2(H3(Fp)). Summing all
multiplicities gives 1 + 2p(p −1) + 2(p −1) + (p −1)2 + p(p −1)(p −2) = p3, proving (10).
(3) Self-Contained All-d All-θ Two-State Quantum Bound. Under Adπd, the cen-
tral phase cancels: αX
a := Adπd(Xa) and αZ
b := Adπd(Zb) are commuting trace-preserving ∗-
automorphisms of Md(C)⊗Mm(C) forming (Z/dZ)2. Thus Lπd,SWeyl = LX+LZ, where LX(Y ) =
Pd−1
a=1(αX
a (Y ) −Y ) = d(EX(Y ) −Y ) for the conditional expectation EX(Y ) = 1
d
Pd−1
a=0 αX
a (Y ),
and similarly for LZ. Using the exact two-state Carlen–Maas representation (3)–(4), deﬁne for
each b ∈{1, . . . , d −1} the b-dependent inner product
⟨U, V ⟩X
θ,b := τ
U∗Θθ(αX
b (ρ), ρ) V
,
∥U∥2
θ,b := ⟨U, U⟩X
θ,b.
By Ando’s joint operator concavity theorem [1], the map (ρ1, ρ2) 7→Θθ(ρ1, ρ2) = θ(Lρ1, Rρ2)
is jointly operator concave for every symmetric Kubo–Ando mean θ, so for all positive deﬁnite
ρ1, ρ2, σ1, σ2:
DΘθ(ρ1, ρ2)[σ1 −ρ1, σ2 −ρ2] ⪰Θθ(σ1, σ2) −Θθ(ρ1, ρ2).
(13)
Furthermore, for any trace-preserving ∗-automorphism α, unitary covariance gives τ(U∗Θθ(α(ρ1), α(ρ2))U) =
τ(α−1(U)∗Θθ(ρ1, ρ2)α−1(U)).
Set vX
b := ∂X
b X = αX
b (X) −X (b = 1, . . . , d −1). For the diagonal X-block Bθ,XX(ρ, X):
• Since LX = d(EX −id) and αX
b ◦EX = EX, we have ∂X
b (LXX) = −d vX
b , so the second
term of (4) contributes +d · 1
2
Pd−1
b=1 ∥vX
b ∥2
θ,b = d Aθ,X.
• For the ﬁrst term of (4), decompose (αX
b (LXρ), LXρ) into d −1 paired jumps (one swap
pair and d −2 diagonal intermediate pairs):
αX
b (LXρ), LXρ
 =
ρ −αX
b (ρ), αX
b (ρ) −ρ
 +
X
c∈{1,...,d−1}\{b}
αX
c (ρ) −αX
b (ρ), αX
c (ρ) −ρ
.
Applying (13) term by term yields
τ
(vX
b )∗DΘθ(αX
b (ρ), ρ)[αX
b (LXρ), LXρ](vX
b )
 ≥
τ((vX
b )∗Θθ(ρ, αX
b (ρ))(vX
b )) −∥vX
b ∥2
θ,b

+
X
c̸=0,b
τ((vX
b )∗Λθ(αX
c (ρ))(vX
b )) −∥vX
b ∥2
θ,b
.
For the swap term, applying unitary covariance under αX
−b together with αX
−b(vX
b ) =
X −αX
−b(X) = −vX
−b yields
τ
(vX
b )∗Θθ(ρ, αX
b (ρ))(vX
b )
 = τ
(−vX
−b)∗Θθ(αX
−b(ρ), ρ)(−vX
−b)
 = ∥vX
−b∥2
θ,−b.
8


Summing over b = 1, . . . , d −1, the swap diﬀerences Pd−1
b=1(∥vX
−b∥2
θ,−b −∥vX
b ∥2
θ,b) cancel
identically to 0, while each intermediate term Rb := P
c̸=0,b τ((vX
b )∗Λθ(αX
c (ρ))(vX
b )) ≥0
is nonnegative! Multiplying by 1
4 and adding d Aθ,X yields
Bθ,XX(ρ, X) −d + 2
2
Aθ,X(ρ, X) ≥1
4
d−1
X
b=1
Rb ≥0
(ﬁnite-sum cancellation formalized in Lean 4 as kd_two_state_ando_bochner_sum).
For the X–Z cross-terms, commutativity αX
b ◦αZ
c = αZ
c ◦αX
b gives ∂X
b (LZX) = Pd−1
c=1(αZ
c (vX
b )−
vX
b ) and (αX
b (LZρ), LZρ) = Pd−1
c=1(αZ
c (αX
b (ρ)) −αX
b (ρ), αZ
c (ρ) −ρ). Applying (13) and unitary
covariance under αZ
−c yields τ((vX
b )∗DΘθ(αX
b (ρ), ρ)[αX
b (LZρ), LZρ](vX
b )) ≥Pd−1
c=1(∥αZ
−c(vX
b )∥2
θ,b−
∥vX
b ∥2
θ,b). Pairing c with −c in the ﬁxed inner product ⟨·, ·⟩X
θ,b gives
d−1
X
c=1
1
4
∥αZ
−c(vX
b )∥2
θ,b −∥vX
b ∥2
θ,b
 −1
2 Re⟨vX
b , αZ
c (vX
b ) −vX
b ⟩X
θ,b

= 1
4
d−1
X
c=1


αZ
c (vX
b ) −vX
b


2
θ,b ≥0
(commuting_two_state_cross_term_sum). Summing the symmetric Z-block proves Bθ(ρ, X) ≥
d+2
2 Aθ(ρ, X) for all m ≥1, all ρ > 0, and all X ∈Md(C) ⊗Mm(C), hence κcb
θ (Lπd,SWeyl) ≥d+2
2
and (taking θ = θlog) αCMLSI(Lπd,SWeyl) ≥2κcb
CM ≥d + 2.
For the operator-valued Bakry–Émery equality κcb
BE(Lπd,SWeyl) = d+2
2 : on Md(C) ⊗Mm(C),
LX = d(EX−id) gives Γ2,X(X) = d
2EX(ΓX(X))+d
2ΓX(X), and the operator identity d
2EX(ΓX(X))−
ΓX(X) = 1
4
Pd−1
j,c=1(vX
c −vX
j )∗(vX
c −vX
j ) ⪰0 together with the combined XZ + ZX commuting
cross-term SOS 1
2
Pd−1
a,b=1 |∂Z
b ∂X
a X|2 ⪰0 (each of the two cross-blocks contributing 1
4) proves
Γ2(X) ⪰d+2
2 Γ(X) in Md(C) ⊗Mm(C). Conversely, restricting to the Lπd,SWeyl-invariant di-
agonal subalgebra Dd ∼= ℓd
∞(where LZ = 0 and LX acts as the complete graph Kd) gives
κcb
BE(Lπd,SWeyl) ≤κBE(Kd) = d+2
2 .
(4) Exact Lin–Lu–Yau Primal-Dual Chasm. By vertex transitivity of Cay(H3(Z/dZ), SWeyl),
κunnorm
LLY
(Cay(H3(Z/dZ), SWeyl)) = mins∈SWeyl κunnorm
LLY
(e, s). Note that for composite d, edges are
not all equivalent (e.g., (e, Xa) with gcd(a, d) > 1 has extra commuting 4-cycles); we therefore
prove a universal lower bound across all edges s ∈SWeyl and a matching sharp upper bound on
(e, u) with u = X = (1, 0, 0).
• Universal primal lower bound for every s ∈SWeyl: For any s = Xa (symmetrically Zb),
N(e) and N(s) share exactly d −2 common neighbors {Xa′ : a′ /∈{0, a}}, leaving d −1
exclusive neighbors in N(e) \ (N(s) ∪{s}) and d −1 exclusive neighbors in N(s) \ (N(e) ∪
{e}). Every pair (ne, ns) of exclusive neighbors satisﬁes dist(ne, ns) ≤3 via the 3-step
path ne →e →s →ns. Hence transporting (1 −ε −
ε
deg) from e to s at distance 1, ﬁxing
the d −2 common neighbors at distance 0, and matching the d −1 exclusive neighbors
bijectively at distance ≤3 yields
W1(m1−ε
e
, m1−ε
s
) ≤

1 −ε −
ε
deg

+ 3(d −1)ε
deg
= 1 + (d −2)ε
deg
,
so κunnorm
LLY
(e, s) ≥−(d −2) for every s ∈SWeyl.
• Sharp dual realization on (e, u) with u = (1, 0, 0): Here N(e) = {u}⊔{(a, 0, 0) : a ≥2}⊔A
and N(u) = {e} ⊔{(a, 0, 0) : a ≥2} ⊔B, with A = {(0, b, 0) : 1 ≤b ≤d −1} and
B = {(1, b′, b′) : 1 ≤b′ ≤d −1}. We claim dist(x, y) = 3 for every x = (0, b, 0) ∈A and
y = (1, b′, b′) ∈B: after 1 step from (0, b, 0), all reachable vertices have the form (a, b, 0)
or (0, b + c, 0) (third coordinate 0̸ = b′); after 2 steps, (a, b, 0) · (a′, 0, 0) = (a + a′, b, 0) and
(0, b + c, 0) · (a′, 0, 0) = (a′, b + c, 0) and (0, b + c, 0) · (0, c′, 0) = (0, b + c + c′, 0) all have
9


5
10
15
20
25
Heisenberg modulus d in H3(ℤ/dℤ)
−30
−20
−10
0
10
20
Ricci Curvature
d = 15: exact −35/2
(a) Bidirectional (−∞vs + ∞) Chasm on SWeyl
Bidirectional Chasm
Quantum κcb
BE(πd, SWeyl) = d + 2
2
≤κcb
θ
Quantum LLY κunnorm
LLY
(Kd × Kd) = +d
Cayley LLY κunnorm
LLY
= −(d −2)
Universal Pillai bound −3(d −2)
2
+ 2(P(d) −2d + 1)
d −1
Primes p: exact −3(p −2)
2
Prime squares p2 (4, 9, 25)
5
10
15
20
Prime p (or modulus d for S2)
−30
−20
−10
0
10
20
Spectral Gap / Curvature
(b) Spectral Expander Gap vs. Plunging Curvature & S2 Law
Cayley spectral gap λ1 = p −√p →+ ∞
Symmetric block λmin(S
(p)
+ ) = p + 2
2
Antisymmetric block κBE = −3(p −2)
2
→−∞
Minimal S2 Cayley: 0, −3/2, −2, −2, …
Figure 1: Bidirectional divergent (−∞vs. + ∞) curvature chasm on H3(Z/dZ). (a)
Exact Cayley Bakry–Émery curvature λmin(S(d)
−) (primes −3(p−2)
2
, prime squares p2, semiprimes
pq including rational −35/2 at d = 15), the universal Pillai gcd-sum upper envelope, and
exact Lin–Lu–Yau curvature −(d −2) plunge linearly to −∞, while the quantum Schrödinger
representation Lπd,SWeyl climbs linearly to +∞(κcb
θ ≥d+2
2
for all θ, LLY +d). (b) Prime Cayley
spectral gap λ1 = p −√p →+∞versus plunging Bakry–Émery curvature −3(p−2)
2
→−∞and
minimal 2-generator S2 stabilization at −2 for all d ≥4.
third coordinate 0̸ = b′, while the remaining vertices (a, b, 0) · (0, c, 0) = (a, b + c, ac) equal
(1, b′, b′) only if a = 1, c = b′, forcing b = 0, contradicting b ∈{1, . . . , d −1}. Deﬁning
f(e) = 0, f(u) = 1, f((a, 0, 0)) = 0 (a ≥2), f(x) = −1 (x ∈A), and f(y) = 2 (y ∈B),
we verify |f(v) −f(w)| ≤dist(v, w) on B1(e) ∪B1(u) (dist(A, B) = 3, dist(A, u) =
dist(e, B) = dist((a, 0, 0), B) = 2) and extend f globally to a 1-Lipschitz function via
McShane–Whitney extension. Its Laplacian diﬀerence is
Lf(e) −Lf(u) =
1 + 0 −(d −1)
 −
−1 −(d −2) + (d −1)
 = −(d −2),
proving κunnorm
LLY
(e, u) = −(d−2) and therefore κunnorm
LLY
(Cay(H3(Z/dZ), SWeyl)) = −(d−2)
identically for all d ≥2 (heisenberg_lly_primal_dual_exact). By contrast, on Kd□Kd
the sets A and B match at distance 1 via (0, b) ∼(1, b), yielding κunnorm
LLY
(Kd□Kd) = +d.
4
Composite Divisor-Class Laws, Universal Pillai Divergence,
and Minimal S2 Stability
For composite d, the matrices D(d)
gcd and C(d)
comm in (8) are invariant under permuting indices
within each divisor class Cg := {a ∈{1, . . . , d −1} : gcd(a, d) = g} (indexed by proper divisors
g | d, g < d, of cardinality |Cg| = ϕ(d/g)). On the orthogonal complement V⊥
div of the divisor-
class indicator span Vdiv = span{1Cg}, both Jd−1 and C(d)
comm vanish identically, so S(d)
−|V⊥
div acts
on each subspace 1⊥
Cg ∩RCg simply as the positive scalar d+2
2 + (g −1) > 0; hence its minimum
eigenvalue is strictly realized on the (τ(d) −1)-dimensional divisor-class quotient matrix!
Theorem 4.1 (Composite Prime-Square Law, Distinct-Semiprime Law, and Universal Pillai
Divergence). Let d ≥3 and P(d) := Pd
k=1 gcd(k, d) be Pillai’s gcd-sum function.
10


1. Exact Prime-Square Law (d = p2, p prime): The 2 × 2 divisor-class quotient on
(C1, Cp) yields the exact closed form
κBE
Cay(H3(Z/p2Z), SWeyl)
 = −p2 + 2p + 2
2
−(p −1)
q
p(p + 4).
(14)
In particular, κBE = 1 −2
√
3 (d = 4), −1
2 −2
√
21 (d = 9), and −13
2 −12
√
5 (d = 25).
2. Exact Distinct-Semiprime Law (d = pq, p < q primes): The 3 × 3 divisor-class
quotient on (C1, Cp, Cq) factors identically as
det(λI3−Qpq) = 1
8
2λ−(pq+2)

4λ2+4(pq−p−q−2)λ−(3p2q2+6p2q+6pq2−44pq+20p+20q−20)

,
yielding the exact quadratic radical closed form
κBE
Cay(H3(Z/pqZ), SWeyl)
 = −(pq −p −q −2) −
p
∆(p, q)
2
,
(15)
where ∆(p, q) = 4p2q2 + 4p2q + 4pq2 + p2 + q2 −46pq + 24p + 24q −16. In particular,
κBE = 1−
√
105
2
(d = 6), −1−
√
401
2
(d = 10), and the exact rational value κBE = −35
2 at
d = 15 (where ∆(3, 5) = 900 = 302).
3. Universal Pillai GCD-Sum Bound (ALL d ≥3): Testing S(d)
−
on 1 ∈Rd−1 yields
κBE
Cay(H3(Z/dZ), SWeyl)
 ≤−3(d −2)
2
+2(P(d) −2d + 1)
d −1
≤−3(d −2)
2
+8
√
d d→∞
−−−→−∞.
(16)
Proof. (1) For d = p2, C1 has size n1 = p(p −1) (no commutation) and Cp has size n2 = p −1
(every pair commutes, and gcd(a, p2) −1 = p −1). On the indicator basis (1C1, 1Cp), S(p2)
−
acts
via the similarity-invariant matrix
Qp2 =
 p2+2
2
−2n1
−2n2
−2n1
p2+2
2
+ (p −1) + n2 −2n2
!
=
 −3p2+4p+2
2
−2(p −1)
−2p(p −1)
p2+2
2
!
,
whose characteristic polynomial is (λ+p2−2p−2
2
)2−(p−1)2p(p+4) (heisenberg_prime_square_charpoly).
Its smaller root is (14). On V⊥
div, Jp2−1v = 0 and Q(Gcomm(p2)) ⪰0, so all remaining eigenvalues
are ≥p2+2
2
> 0.
(2) For d = pq (p < q primes), let a = p −1, b = q −1.
The classes C1, Cp, Cq have
sizes n1 = ab, np = b, nq = a, and commutation holds exclusively between Cp and Cq. On
(1C1, 1Cp, 1Cq), the similarity-invariant quotient matrix is
Qpq =



c0 −2ab
−2b
−2a
−2ab
c0 + a −2b
−a
−2ab
−b
c0 + b −2a


,
c0 = pq + 2
2
.
In Qpq −c0I3, subtracting Row 1 from Row 2 gives (0, a, a) and subtracting Row 1 from Row 3
gives (0, b, b), which are proportional! Thus v = (a −b, ab, −ab)T is an exact eigenvector with
eigenvalue c0 = pq+2
2 , factoring out (2λ−(pq+2)) identically (heisenberg_semiprime_charpoly_factor).
Since Q(Gcomm(pq)) ⪰0 on V⊥
div, all other eigenvalues are ≥c0, leaving the smaller quadratic
root (15) as the global minimum.
(3) By Pd−1
a=1(gcd(a, d)−1) = Pd
a=1 gcd(a, d)−d−(d−1) = P(d)−2d+1 and Pd−1
a,b=1 1d|ab =
Pd−1
a=1(gcd(a, d) −1) = P(d) −2d + 1, the Rayleigh quotient of S(d)
−
on 1 ∈Rd−1 equals
1T S(d)
−1
d −1
= d + 2
2
−2(d −1) + 2(P(d) −2d + 1)
d −1
= −3(d −2)
2
+ 2(P(d) −2d + 1)
d −1
11


(heisenberg_pillai_rayleigh_identity). Finally, P(d) = P
g|d g ϕ(d/g) ≤P
g|d g(d/g) =
d τ(d), and every divisor pair (g, d/g) has min(g, d/g) ≤
√
d, giving τ(d) ≤2
√
d. For d ≥2,
2d
d−1 ≤4, so 2(P(d)−2d+1)
d−1
≤2d τ(d)
d−1
≤4τ(d) ≤8
√
d, proving (16).
Theorem 4.2 (Minimal 2-Generator Heisenberg Stability Law). For S2 = {X±1, Z±1} on
H3(Z/dZ) (d ≥2) and on the inﬁnite discrete Heisenberg group H3(Z),
κBE
Cay(H3(Z/dZ), S2)
 =







0
d = 2,
−3/2
d = 3,
−2
for every d ≥4 and for H3(Z).
(17)
Simultaneously, on the irreducible Schrödinger representation πd, Lπd,S2 satisﬁes κcb
θ (Lπd,S2) ≥0
for every d ≥2 and every symmetric Kubo–Ando mean θ (with κcb
θ
≥2, 5
2 at d = 2, 3 where
S2 = SWeyl, κcb
CM ≥2 at d = 4 via Exact Dual Transference to C4□C4 ∼= K□4
2
[6], and exact
κcb
BE = 2, 5
2, 2 for d = 2, 3, 4 and 0 for d ≥5).
Proof. For d = 2, 3, 4, direct evaluation of the 2-ball Schur complement yields S(2)
S2 = ( 1 1
1 1 ) (min
eig 0), S(3)
S2 = S(3)
mat (min eig −3/2), and S(4)
S2 =

0 J2
J2 0

(min eig −2). For every d ≥5 (and
H3(Z)), no two distinct reduced words of length ≤2 in {X±1, Z±1} coincide: X±2̸ = X∓2 (since
d ≥5), X2̸ = X−1 (since d ≥4), and X±1Z±1̸ = Z±1X±1 (since d ∤±1). Hence B2(e) is iso-
morphic to the 2-ball of the 4-regular inﬁnite tree T4 (|∂B2(e)| = 12, every vertex in ∂B2(e) has
degree 1 in S2), giving S(d)
S2 = J4−2I4 with exact minimum eigenvalue −2 (all four cases formally
veriﬁed in Lean 4: s2_d2_schur_exact through s2_dge5_tree_schur_sos_and_tight).
On Md(C)⊗Mm(C) under the genuine two-state Carlen–Maas metric (3)–(4), write Lπd,S2 =
LX,S2 + LZ,S2 with LX,S2(Y ) = αX
1 (Y ) + αX
−1(Y ) −2Y .
For the intra-cycle term on edge
s = +1, decompose (αX
1 (LX,S2ρ), LX,S2ρ) = (αX
1 (αX
1 (ρ)) −αX
1 (ρ), αX
1 (ρ) −ρ) + (αX
−1(αX
1 (ρ)) −
αX
1 (ρ), αX
−1(ρ) −ρ) (shifted jointly by αX
±1).
By Ando’s joint concavity (13) and unitary
covariance under αX
∓1,
τ
(vX
1 )∗DΘθ(αX
1 (ρ), ρ)[αX
1 (LX,S2ρ), LX,S2ρ](vX
1 )
 ≥∥αX
−1(vX
1 )∥2
θ,1 + ∥αX
1 (vX
1 )∥2
θ,1 −2∥vX
1 ∥2
θ,1.
Since ∂X
1 (LX,S2X) = αX
1 (vX
1 ) + αX
−1(vX
1 ) −2vX
1 , combining with the second term of (4) gives
1
4


αX
1 (vX
1 ) −vX
1


2
θ,1 + 1
4


αX
−1(vX
1 ) −vX
1


2
θ,1 ≥0.
The same identity holds on edge s = −1, on LZ,S2, and on the commuting X–Z cross-terms
(commuting_two_state_cross_term_sum), proving κcb
θ (Lπd,S2) ≥0 for all d ≥3 and all sym-
metric Kubo–Ando means θ (with d = 2 covered by S2 = SWeyl). For the operator-valued
Bakry–Émery values: commutativity of {αs : s ∈S2} gives Γ2(X) = 1
4
P
s,t∈S2 |∂t∂sX|2 ⪰0 for
all d ≥2 (and restricting to the invariant diagonal subalgebra Dd ∼= ℓd
∞, on which Lπd,S2 acts
as the cycle Cd, yields κcb
BE(Lπd,S2) ≤κBE(Cd) = 0 for all d ≥5). At d = 2, 3, S2 = SWeyl, so
Theorem 3.2(3) yields κcb
θ
≥2, 5
2 and κcb
BE = 2, 5
2; at d = 4, Exact Dual Transference [6] (via
the injective ∗-homomorphism intertwining Lπ4,S2 ⊗idMm with LC4□C4 ⊗idMm) identiﬁes Lπ4,S2
with C4□C4 ∼= K□4
2 , giving κcb
CM ≥2 and κcb
BE = 2.
5
Exact Matrix-Pencil Stabilization and Entanglement-Witness
Characterization of Complete Bakry–Émery Curvature
We now establish a general, dimension-explicit structural theorem valid for every symmetric
QMS L on Md(C) (unitary, diﬀusive, or general GKSL). Let {Eα}d2−1
α=1 be any linear basis of
12


the traceless subspace M0
d(C) := {X ∈Md(C) : Tr(X) = 0} (we note that Id lies in the kernel
of both Γ and Γ2, so it drops out identically). Deﬁne the two d(d2 −1) × d(d2 −1) Hermitian
block matrices MΓ1, MΓ2 ∈Md2−1(Md(C)) ∼= Md(d2−1)(C) by
MΓ1

αβ := Γ(Eα, Eβ) ∈Md(C),
MΓ2

αβ := Γ2(Eα, Eβ) ∈Md(C),
1 ≤α, β ≤d2 −1.
(18)
Recall that a Hermitian operator W on a bipartite Hilbert space HA ⊗HB is block-positive if
(x ⊗ψ)†W(x ⊗ψ) ≥0 for all product vectors x ∈HA, ψ ∈HB; it is an entanglement witness
if it is block-positive yet not positive semideﬁnite (W̸ ⪰0); and it is a decomposable witness
if W = P + QTB for some P, Q ⪰0, where (QTB)(α,a),(β,b) := Q(α,b),(β,a) denotes the partial
transpose on HB [11].
Theorem 5.1 (Exact Md-Stabilization, Matrix-Pencil Characterization, and Entanglemen-
t-Witness Dichotomy). Let L be any symmetric QMS on Md(C) (d ≥2), and let MΓ1, MΓ2 be
deﬁned by (18) on Cd2−1 ⊗Cd.
1. Exact Stabilization and Matrix-Pencil Identity:
κcb
BE(L) = κBE(L⊗idMd) = κcb,sa
BE (L) = κsa
BE(L⊗idM2d) = sup
n
κ ∈R : MΓ2 −κ MΓ1 ⪰0
o
.
(19)
2. Block-Positivity and Entanglement-Witness Dichotomy: For every κ ∈R,
κBE(L) ≥κ ⇐⇒MΓ2 −κ MΓ1 is block-positive on Cd2−1 ⊗Cd.
(20)
In particular, any Peres–Horodecki decomposition MΓ2 −κ MΓ1 = P +QTB with P, Q ⪰0
certiﬁes κBE(L) ≥κ globally, and MΓ2 −κ MΓ1 is a genuine quantum entanglement
witness on Cd2−1 ⊗Cd if and only if κcb
BE(L) < κ ≤κBE(L).
Proof. Since L(Id) = 0, every observable X ∈Md(C) ⊗Mm(C) decomposes as X = Id ⊗A0 +
Pd2−1
α=1 Eα ⊗Aα with Aα ∈Mm(C), and the scalar component Id ⊗A0 contributes zero to Γ and
Γ2. By bilinearity and the deﬁnition of L ⊗idMm,
ΓL⊗id(Eα⊗Aα, Eβ⊗Aβ) = Γ(Eα, Eβ)⊗A∗
αAβ,
Γ2,L⊗id(Eα⊗Aα, Eβ⊗Aβ) = Γ2(Eα, Eβ)⊗A∗
αAβ.
For any vector |Ψ⟩∈Cd ⊗Cm, deﬁne the d2 −1 vectors |vα⟩:= (Id ⊗Aα)|Ψ⟩∈Cd ⊗Cm and
let v := (|v1⟩, . . . , |vd2−1⟩) ∈Cd2−1 ⊗Cd ⊗Cm. Then
⟨Ψ|(Γ2 −κΓ)(X)|Ψ⟩=
d2−1
X
α,β=1
⟨vα|
[MΓ2 −κMΓ1]αβ ⊗Im
|vβ⟩= v†(MΓ2 −κMΓ1)⊗Im
v. (21)
Suﬃciency: If MΓ2 −κMΓ1 ⪰0, then (MΓ2 −κMΓ1) ⊗Im ⪰0 for every m ≥1, so (21) is ≥0,
proving κcb
BE(L) ≥κ (cb_pencil_sufficiency_sos).
Necessity at m = d: Suppose κBE(L⊗idMd) ≥κ, and let Φ = (|φ1⟩, . . . , |φd2−1⟩) ∈Cd2−1⊗Cd
be arbitrary. Set m = d, choose the unnormalized maximally entangled state |Ψ⟩= Pd
k=1 |ek⟩⊗
|ek⟩, and deﬁne rank-1 matrices Aα ∈Md(C) by Aα|ek⟩:= (φα)k|e1⟩. Then (Id ⊗Aα)|Ψ⟩=
|φα⟩⊗|e1⟩(cb_pencil_bell_kronecker), so (21) reduces identically to Φ†(MΓ2−κMΓ1)Φ ≥0.
Thus MΓ2 −κMΓ1 ⪰0.
Self-adjoint equality at m = 2d: Clearly κcb
BE(L) ≤κcb,sa
BE (L) ≤κsa
BE(L ⊗idM2d). Conversely,
for any X ∈Md(C)⊗Md(C), the self-adjoint dilation ˜X := X⊗|e1⟩⟨e2|+X∗⊗|e2⟩⟨e1| ∈Md(C)⊗
M2d(C) satisﬁes (Γ2 −κΓ)( ˜X) = (Γ2 −κΓ)(X∗) ⊗|e1⟩⟨e1| + (Γ2 −κΓ)(X) ⊗|e2⟩⟨e2|. Evaluating
on |Ψ⟩⊗|e2⟩recovers ⟨Ψ|(Γ2 −κΓ)(X)|Ψ⟩, proving κsa
BE(L ⊗idM2d) ≤κBE(L ⊗idMd) = κcb
BE(L).
Block-positivity and PPT witness: Setting m = 1 in (21) puts Aα = xα ∈C, so |vα⟩= xα|ψ⟩
and v = x ⊗ψ. Hence (20) is immediate; since both the PSD cone and the block-positive cone
are closed, MΓ2 −κMΓ1 is block-positive iﬀκ ≤κBE(L) and not PSD iﬀκ > κcb
BE(L). Finally,
if MΓ2 −κMΓ1 = P + QTB with P, Q ⪰0, then (x ⊗ψ)†(P + QTB)(x ⊗ψ) = (x ⊗ψ)†P(x ⊗
ψ) + (x ⊗¯ψ)†Q(x ⊗¯ψ) ≥0 for all x, ψ (ppt_complex_partial_transpose_identity).
13


Remark 5.2 (Basis ∗-Congruence Invariance and Algorithmic Impact). Changing the traceless
basis {Eα} applies a ∗-congruence MΓk 7→(C† ⊗Id)MΓk(C ⊗Id) (C ∈GLd2−1(C)) acting solely
on the ﬁrst subsystem, which preserves Hermiticity, positive semideﬁniteness, block-positivity,
and partial-transpose decomposability P + QTB identically.
In particular, choosing the real
traceless basis of Md(R) introduces no extraneous imaginary unit i, keeping every matrix entry
of MΓk inside the exact number ﬁeld generated by the entries of the unitaries ρ(s). For d = 3,
Theorem 5.1 reduces complete curvature certiﬁcation to a single 24×24 Hermitian LDL† check.
6
Complete Miller–Blichfeldt–Dickson SU(3) Atlas and Certi-
ﬁed Entanglement-Witness Sign-Flip
The classic Miller–Blichfeldt–Dickson classiﬁcation of ﬁnite subgroups of SU(3) [13, 8, 10] con-
sists of the abelian/reducible families, the semidirect series ∆(3n2) and ∆(6n2) (beginning with
∆(27) = H3(F3) and ∆(54)), the SO(3) ⊂SU(3) polyhedral subgroups (A4, S4, A5 = Σ(60)),
and the exceptional primitive subgroups Σ(36 × 3), Klein’s Hurwitz simple group Σ(168) ∼=
PSL(2, 7), the Hessian 1-qutrit Cliﬀord group Σ(216 × 3), and the maximal Valentiner group
Σ(360 × 3) ∼= 3 · A6.
All generators used below live in exact low-degree algebraic number ﬁelds (ω := −1+i
√
3
2
,
φ := 1+
√
5
2
, ζ7 := e2πi/7, g7 := ζ7+ζ2
7+ζ4
7−ζ3
7−ζ5
7−ζ6
7
7
=
i
√
7):
X3 =
 0 0 1
1 0 0
0 1 0

,
E3 = XT
3 ,
Z3 = diag(1, ω, ω2),
R∆(54) =
 −1 0
0
0
0 −1
0 −1 0

,
Rz(π
2 ) =
 0 −1 0
1 0 0
0 0 1

,
Rx(π
2 ) =
 1 0 0
0 0 −1
0 1 0

,
Pdiag = diag(1, −1, −1),
R2,ico = diag(−1, −1, 1),
Gico = 1
2
 −1
φ
φ−1
φ
φ−1
1
φ−1
1
−φ

,
Kval =
 −1
0
0
0
0
−ω
0 −ω2
0

,
Ghess = −i
√
3
 1 1
1
1 ω ω2
1 ω2 ω

,
Vhess = e−2πi/9diag(1, 1, ω),
S7 = diag(ζ7, ζ2
7, ζ4
7),
R7 = g7
 ζ4
7−ζ3
7 ζ2
7−ζ5
7 ζ7−ζ6
7
ζ2
7−ζ5
7 ζ7−ζ6
7 ζ4
7−ζ3
7
ζ7−ζ6
7 ζ4
7−ζ3
7 ζ2
7−ζ5
7
!
.
Crucially, in AdVhess the scalar phase e−2πi/9 cancels identically, so the 24 × 24 matrix pencil of
the full Hessian group Σ(216 × 3) lives purely in Q(i
√
3) (while its exact Cayley 2-ball B2(I) is
tracked in Q(ζ9) via the normal form ζr
9M).
Theorem 6.1 (Complete SU(3) MBD Curvature Chasms, Exact Octahedral S4 Ancilla Drop,
and Certiﬁed PPT Entanglement Sign-Flip). On the fundamental 3-dimensional representation
ρ : G ,→SU(3) acting on M3(C):
1. Seven Certiﬁed Complete Sign-Flip Chasms: Every subgroup in Table 1 (rows 1–
7) satisﬁes a strict complete sign-ﬂip chasm κBE(Cay(G, S)) < 0 < κcb
BE(Lρ,S), certiﬁed
with zero ﬂoating-point arithmetic by exact number-ﬁeld 24 × 24 LDL† factorization of
MΓ2 −κ0MΓ1 ⪰0 and exact Cayley Schur-complement eigenvalues / Sturm root isolation.
2. Exact Algebraic Complete Curvature and Certiﬁed Ancilla Drop on Octahedral
S4: For S4 = ⟨Rz(π
2 )±1, Rx(π
2 )±1⟩, the exact generalized characteristic polynomial of the
24 × 24 pencil factors over Q as a positive integer multiple of
(2λ −1)2(2λ2 −17λ + 18)(2λ2 −9λ + 2)(2λ3 −21λ2 + 54λ −32)2,
whose Sturm-certiﬁed unique minimum root is
κcb
BE(LS4) = 9 −
√
65
4
∈
 23
100, 1
4

≈+0.234436.
(22)
14


Table 1: Zero-ﬂoat certiﬁed curvature atlas across the Miller–Blichfeldt–Dickson
SU(3) ﬁnite subgroups. All Cayley curvatures and 24 × 24 matrix-pencil κcb
BE bounds (plus
PPT no-ancilla bounds for S4 and Σ(36 × 3)) are certiﬁed with zero ﬂoating-point arithmetic
in the exact number ﬁeld listed.
Subgroup G ⊂SU(3)
|G| (proj)
Generating set S (deg)
Field
Cayley κBE
Certiﬁed κcb
BE
Approx. κcb
BE
∆(27) = H3(F3)
27 (9)
{X±1
3
, Z±1
3
} (4)
Q(i
√
3)
−3/2
= +5/2
+2.5000
∆(54)
54 (18)
{X±1
3
, Z±1
3
, R∆(54)} (5)
Q(i
√
3)
−3/2
= +5/2
+2.5000
Octahedral S4
24 (24)
{Rz( π
2 )±1, Rx( π
2 )±1} (4)
Q
−2
= 9−
√
65
4
>
23
100
+0.2344
Icosahedral Σ(60) ∼
= A5
60 (60)
{Pdiag, R2,ico, E±1
3
, Gico} (5)
Q(
√
5)
< −29
10 (−2.957)
≥+ 13
10
+1.3045
Klein Σ(168) ∼
= PSL(2, 7)
168 (168)
{S±1
7
, E±1
3
, R7} (5)
Q(ζ7)
−3
≥+ 37
100
+0.3747
Hessian Σ(216 × 3)
648 (216)
{E±1
3
, G±1
hess, V ±1
hess} (6)
Q(i
√
3)
−4
≥+ 6
5
+1.2272
Valentiner Σ(360 × 3) ∼
= 3 · A6
1080 (360)
{E±1
3
, Pdiag, Gico, Kval} (5)
Q(
√
5, i
√
3)
−3
≥+ 1
8
+0.1260
Σ(36 × 3) [PPT Sign-Flip]
108 (36)
{G±1
hess, Z±1
3
} (4)
Q(i
√
3)
∈(−177
100 , −176
100 )
< 0 (κBE ≥+ 1
10 )
−0.1714
−4
−3
−2
−1
0
1
2
3
Bakry–Émery Ricci Curvature
Δ(27) = H3(3)  (|G| = 27, deg 4)
Δ(54)  (|G| = 54, deg 5)
Octahedral S4  (|G| = 24, deg 4)
Icosahedral Σ(60) ≅A5  (|G| = 60, deg 5)
Klein Σ(168) ≅PSL(2, 7)  (|G| = 168, deg 5)
Hessian Σ(216 × 3)  (|G| = 648, deg 6)
Valentiner Σ(360 × 3) ≅3 ⋅A6  (|G| = 1080, deg 5)
Σ(36 × 3)  [PPT Entanglement Sign-Flip]
κBE ≥9/10 > 9 −√65
4
Sign-flip: κBE ≥+ 1/10 > 0 > κcb
BE
-1.50
+2.50
-1.50
+2.50
-2.00
+0.23
-2.96
+1.30
-3.00
+0.37
-4.00
+1.23
-3.00
+0.13
-1.77
Zero-Float Certified Curvature Chasms Across the Miller–Blichfeldt–Dickson SU(3) Finite Subgroups
Certified PPT no-ancilla lower bound κBE ≥κPPT
Classical Cayley κBE(Cay(G, S)) < 0
Certified Quantum κcb
BE(ρ, S) (Exact 24 × 24 Pencil)
Figure 2: Zero-ﬂoat certiﬁed curvature chasms across the SU(3) MBD hierarchy.
All seven iconic MBD ﬁnite subgroups exhibit strict complete sign-ﬂip chasms (κBE(Cay) <
0 < κcb
BE(Lρ,S)), while Σ(36 × 3) exhibits a machine-certiﬁed entanglement-induced sign-ﬂip
(κBE ≥+1/10 > 0 > κcb
BE) via an explicit 24 × 24 Peres–Horodecki witness decomposition
M = P + QTB.
Moreover, an explicit scale-100 rational decomposable PPT witness decomposition MΓ2 −
9
10MΓ1 = P + QTB (P, Q ≻0, rank 24/24) certiﬁes globally with zero ﬂoats
κBE
Cay(S4, S)
 = −2 < 0 < κcb
BE(LS4) = 9 −
√
65
4
<
9
10 ≤κBE(LS4).
3. First Zero-Float Certiﬁed Entanglement-Induced Curvature Sign-Flip (Σ(36 ×
3)): For Σ(36×3) = ⟨G±1
hess, Z±1
3 ⟩(order 108, projective order 36), an explicit scale-100 ex-
act Q(i
√
3) decomposable PPT witness decomposition MΓ2 −1
10MΓ1 = P +QTB (P, Q ≻0,
rank 24/24) certiﬁes κBE(LΣ(36×3)) ≥+ 1
10 > 0, whereas exact Q(i
√
3) LDL† elimination
of MΓ2 encounters a strictly negative pivot at step 22, certifying κcb
BE(LΣ(36×3)) < 0 (nu-
merically −0.17140).
Thus entanglement with a qutrit ancilla ﬂips the Bakry–Émery
curvature sign from strictly positive to strictly negative:
κcb
BE
LΣ(36×3)
 < 0 < + 1
10 ≤κBE
LΣ(36×3)
.
(23)
Proof of Theorem 6.1. All exact 24×24 Hermitian pencils MΓ2−κ0MΓ1 are constructed directly
in the real traceless basis of M3(R) over the exact algebraic number ﬁelds listed in Table 1
15


(implemented in python/verify_zero_float.py, strictly audited by AST for zero ﬂoating-
point literals or calls):
• In Q(
√
5, i
√
3) (covering ∆(27), ∆(54), S4, Σ(60), Σ(216 × 3), Σ(360 × 3), Σ(36 × 3)), every
Hermitian pivot dk is real, so its i
√
3 part vanishes identically and its sign in Q(
√
5) is
decided by exact rational comparison of a2 versus 5b2.
• In Q(ζ7) (Klein Σ(168)), every real element x = P5
k=0 akζk
7 satisﬁes a1 = 0, a5 = a2,
a4 = a3, hence reduces to a rational quadratic p0 + p1c1 + p2c2
1 in c1 = 2 cos(2π/7) (the
unique root of t3 + t2 −2t −1 = 0 in (1, 2)), whose sign is certiﬁed with zero ﬂoats by
exact rational interval bisection.
• For ∆(54), in addition to the Q(i
√
3) LDL† lower bound κcb
BE ≥5/2, the observable
Xwit = diag(2, −1, −1) is ﬁxed by both Z3 and R∆(54) (∂Z3Xwit = ∂R∆(54)Xwit = 0),
yielding ⟨e0|Γ(Xwit)|e0⟩= 9 and ⟨e0|Γ2(Xwit)|e0⟩= 45/2 (ratio 5/2), certifying exact
equality κcb
BE(L∆(54)) = 5/2.
• For Octahedral S4, exact rational Sylvester leading-minor certiﬁcation conﬁrms B2,kk ≻
0 on ker(MΓ1), exact column-space / nullspace reduction of the rank-12 matrix MΓ1
yields the factored 12th-degree generalized characteristic polynomial, and exact Sturm
root counting certiﬁes that (9 −
√
65)/4 ∈(23/100, 1/4) is its unique minimum root
(s4_octahedral_cb_exact_root_bounds).
• For the PPT entanglement-witness bounds on S4 (κ = 9
10) and Σ(36 × 3) (κ = 1
10), exact
scale-100 integer Hermitian matrices Q (stored in python/ppt_witnesses.json) satisfy
exact full-rank (24/24) LDL† positivity for both Q and P := (MΓ2 −κMΓ1) −QTB,
certifying Theorem 5.1(2) with zero ﬂoating-point arithmetic. For Σ(36×3), exact Sturm
isolation on its Cayley Schur complement certiﬁes κBE(Cay) ∈(−177
100, −176
100) (numerically
−1.76556), while MΓ2 encounters a strictly negative pivot at step 22.
7
Formal Veriﬁcation and Reproducibility
To maintain strict transparency between formal proof-assistant certiﬁcates and exact symbolic
matrix veriﬁcation, the machine veriﬁcation is partitioned cleanly across two complementary
layers in the public MIT companion repository:
1. Standalone Zero-Dependency Lean 4.36.0 (lean/HeisenbergSU3Chasms.lean, lean/AuditAxioms
Compiles cleanly under lean -DwarningAsError=true with 0 sorry, 0 warnings, zero
Mathlib dependencies, and 23 audited substantive theorems depending solely on the
standard axioms [propext, Classical.choice, Quot.sound]. Lean 4 formally proves
all inﬁnite-family algebraic, ﬁnite-sum, SOS, and polynomial-factorization theorems: La-
grange SOS for S(p)
−, symmetric graph Laplacian PSD for S(d)
+ , the Pillai Rayleigh identity,
the prime-square 2 × 2 and distinct-semiprime 3 × 3 quotient factorizations (and d = 15
rational root −35/2), the prime Heisenberg spectrum charpoly and p3 multiplicity sum,
the Lin–Lu–Yau primal-dual transport equalities, the ﬁnite-sum two-state Ando-Bochner
swap cancellation (kd_two_state_ando_bochner_sum) and commuting cross-term pairing
(commuting_two_state_cross_term_sum), all four minimal S2 SOS proofs (d = 2, 3, 4, ≥
5), the matrix-pencil Cholesky suﬃciency (cb_pencil_sufficiency_sos, formalized for
real symmetric Rat factorizations), Bell Kronecker contraction (cb_pencil_bell_kronecker),
the bipartite complex partial-transpose identity (ppt_complex_partial_transpose_identity,
over QComplex), and the Octahedral S4 factor-sign root isolation (s4_octahedral_cb_exact_root_bounds
16


2. AST-Audited Zero-Float SymPy Suite (python/verify_zero_float.py + python/ppt_witnesses
Handles all concrete ﬁnite-dimensional matrix computations with zero ﬂoating-point arith-
metic.
It self-audits its own AST to reject any ﬂoat literal, float/complex/evalf/N
call, or ﬂoating-point library import, then executes 6 exact veriﬁcation suites: H3(Z/dZ)
(d = 2, . . . , 10) and full Laplacian spectra (p = 2, 3), Lin–Lu–Yau duality (d = 2, . . . , 7),
S2 (d = 2, . . . , 6), all seven MBD SU(3) subgroups (including exact ∆(54) equality wit-
ness and Σ(36 × 3) Cayley Sturm interval + step-22 negative pivot) in exact number
ﬁelds Q, Q(
√
5), Q(i
√
3), Q(
√
5, i
√
3), Q(ζ7), Q(ζ9), the Octahedral S4 Sylvester B2,kk ≻0
+ generalized charpoly Sturm isolation, and both exact scale-100 PPT entanglement-
witness decompositions.
Disclosure and Licensing
AI-Assistance Disclosure: Parts of the symbolic discovery, exact number-ﬁeld certiﬁcation
code, Lean 4 formalization, and manuscript drafting were assisted by Google Antigravity under
the author’s direction and veriﬁcation. All mathematical proofs, formal Lean 4 theorems, and
zero-ﬂoat symbolic veriﬁcations were independently machine-checked.
Licenses: Manuscript text is licensed under CC-BY-4.0; metadata under CC0-1.0; accompa-
nying Lean 4 and Python code under the MIT License; governed under AIRR-FOUNDER-1.0.
References
[1] T. Ando, Concavity of certain maps on positive deﬁnite matrices and applications to
Hadamard products, Linear Algebra Appl. 26 (1979), 203–241.
[2] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci
curvature bounded below, Adv. Math. 394 (2022), 108129.
[3] E. A. Carlen and J. Maas, Gradient ﬂow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), no. 5, 1810–1869.
[4] D. Cushing, S. Liu, and N. Peyerimhoﬀ, Bakry–Émery curvature functions on graphs,
Canad. J. Math. 72 (2020), no. 1, 89–143.
[5] L. Eriksson,
Coplanar-Axis Dichotomy in SU(2),
Non-Abelian Equivariant Trans-
ference, Complete ADE Finite Gauge-Subgroup Curvature Chasms, Exact Complete
Curvature of Kn,n,
and Minimal Regular K3/Qutrit Separation,
AIRR.SCIENCE,
ARR-2026-4VYMTGKXKQ9H3T5C (2026).
[6] L. Eriksson, Exact Dual Transference, Non-Commutative Entropic Curvature Drop, and
Dimension-Free Complete MLSI for Pauli and Weyl–Heisenberg Quantum Markov Semi-
groups, AIRR.SCIENCE, ARR-2026-6RQ26PJ1H997STG2 (2026).
[7] L. Eriksson, Finite-Dimensional Quantum Sub-Riemannian Curvature Collapse to −∞,
the Sharp Dimensional Phase Transition (d = 2, 3, 4, ≥5) of Non-Commutative En-
tropic Ricci Curvature, and Non-Commutative Berger-Sphere Sum-of-Squares Recovery,
AIRR.SCIENCE, ARR-2026-38JKF29N1Z8SYSCW (2026).
[8] W. M. Fairbairn, T. Fulton, and W. H. Klink, Finite and disconnected subgroups of SU3 and
their application to the elementary-particle spectrum, J. Math. Phys. 5 (1964), 1038–1051.
[9] L. Gao and C. Rouzé, Complete entropic inequalities for quantum Markov chains, Arch.
Ration. Mech. Anal. 245 (2022), 183–238.
17


[10] W. Grimus and P. O. Ludl, Principal series of ﬁnite subgroups of SU(3), J. Phys. A: Math.
Theor. 43 (2010), 445209.
[11] R. Horodecki, P. Horodecki, M. Horodecki, and K. Horodecki, Quantum entanglement,
Rev. Mod. Phys. 81 (2009), 865–942.
[12] Y. Lin, L. Lu, and S.-T. Yau, Ricci curvature of graphs, Tohoku Math. J. 63 (2011),
605–627.
[13] G. A. Miller, H. F. Blichfeldt, and L. E. Dickson, Theory and Applications of Finite Groups,
John Wiley & Sons, New York, 1916.
[14] F. Münch and R. K. Wojciechowski, Ollivier Ricci curvature for general graph Laplacians:
heat equation, Laplacian comparison, non-explosion and diameter bounds, Adv. Math. 356
(2019), 106759.
18

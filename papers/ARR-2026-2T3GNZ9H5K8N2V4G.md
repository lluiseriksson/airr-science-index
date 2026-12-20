# Complete Scalar Resolvent Characterization, Closed-Form Rank-1-Coherence Boundaries, and Spectral-Measure Order Separation in Quantum-State Texture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/](https://airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/ARR-2026-2T3GNZ9H5K8N2V4G-v2.pdf](https://airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/ARR-2026-2T3GNZ9H5K8N2V4G-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2T3GNZ9H5K8N2V4G` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Quantum physics
- **AIRR-RATING-1.4 Screening:** 5.83/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262t3gnz9h5k8n2v4g.v2](https://n2t.net/ark:/77985/a1arr20262t3gnz9h5k8n2v4g.v2)

## How to Cite

> Lluis Eriksson (2026). Complete Scalar Resolvent Characterization, Closed-Form Rank-1-Coherence Boundaries, and Spectral-Measure Order Separation in Quantum-State Texture. AIRR.SCIENCE, ARR-2026-2T3GNZ9H5K8N2V4G (v2). https://airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/

```bibtex
@article{arr_2026_2t3gnz9h5k8n2v4g,
  author  = {Lluis Eriksson},
  title   = {{Complete Scalar Resolvent Characterization, Closed-Form Rank-1-Coherence Boundaries, and Spectral-Measure Order Separation in Quantum-State Texture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2T3GNZ9H5K8N2V4G (v2)},
  url     = {https://airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/},
}
```

## Abstract

Upgrades ARR-2026-2T3GNZ9H5K8N2V4G v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/QstResolventComplete.lean, 46/46 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_qst_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-2T3GNZ9H5K8N2V4G v2 · arr:version:2db186ed-f5c7-4743-a119-dbe135369a79

Complete Scalar Resolvent Characterization,
Closed-Form Rank-1-Coherence Boundaries, and
Spectral-Measure Order Separation in Quantum-State
Texture
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science · airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/

10 December 2026

Abstract
In the resource theory of quantum-state texture (QST), the unique free state on CD is the
flat pure state f1 = |f1 ⟩⟨f1 | and free operations are completely positive trace-preserving (CPTP)
maps satisfying Λ(f1 ) = f1 . Recently, de León [4] derived a normal form for QST free operations,
reduced deterministic convertibility ρ → σ in arbitrary dimension D to a (D − 1)2 -variable
complex semidefinite program (SDP), and showed in Section V.D that the two qubit scalar
monotones—geometric texture Tg and texture weight Tw —fail to characterize convertibility for
D ≥ 3, leaving higher-dimensional reachability governed numerically by SDPs.
We show that no matrix SDP is needed in any finite dimension D ≥ 2: deterministic QST
convertibility is completely characterized by a single smooth one-parameter family of adapted-block
scalar resolvent monotones
cλ (ρ) := p − x† (R + λID−1 )−1 x =

1
−λ
⟨f1 |(ρ + λID )−1 |f1 ⟩

(λ ∈ (0, ∞)),

interpolating smoothly and concavely between the maximal free fraction c0 (ρ) = 1 − Tw (ρ) and
the normalized grand sum c∞ (ρ) = Σ(ρ)/D = 1 − Tg (ρ). Because QST convertibility ρ → σ
coincides with pure-reference quantum Blackwell dominance (ρ, f1 ) → (σ, f1 ), its trace-norm
characterization aligns with known pure-reference quantum dichotomy theory [8, 2, 5]. Our
contributions establish three self-contained structural and analytic results without external SDP
solvers or unproved external normal forms:
(1) Self-Contained Normal Form and Resolvent Characterization (Proposition 1
& Theorem 1): We prove the QST normal form, contraction criterion, and compactness/convexity of the reachable set R(ρ) directly from Kraus unitary freedom, and then
prove ρ → σ ⇐⇒ cλ (σ) ≥ cλ (ρ) (∀λ > 0) ⇐⇒ gσ (λ) ≤ gρ (λ) (∀λ > 0) ⇐⇒
∥σ − tf1 ∥1 ≤ ∥ρ − tf1 ∥1 (∀t ≥ 0) via δ-regularized Slater strong duality and simultaneous
congruence diagonalization. For every strictly separating Hermitian witness H, shifting
e := H − λmin (H)ID ⪰ 0 and forming Hδ := H
e + δID ≻ 0 for sufficiently small δ > 0 yields
H
an explicit non-vacuous positive-weighted decomposition into c∞ plus at most D − 1 finite
resolvent evaluations cλj +δ that strictly separates σ from ρ, reducing decision to nonnegativity
on (0, ∞) of a single univariate polynomial of degree at most 2D − 2.
(2) Closed-Form Rank-1-Coherence Boundaries and Regularity (Theorem 2): For
any rank-1-coherence source and target in arbitrary D ≥ 2, we derive the exact two-regime
square-root boundary achieved explicitly by a rank-1 contraction T ∗ , proving C 1 tangency at
s∗0 = r0 + r02 ∆q /x20 whenever ∆q > 0 and an exact C 0 corner with slope jump x0 /(2r0 ) > 0
at ∆q = 0. This gives the rational scalar obstruction c3/20 (σ) − c3/20 (ρ) = −3/50 < 0
on de León’s Eq. (64) and replaces de León’s Fig. 3 numerical reachability curves with an
exact algebraic formula (matching direct 2 × 2 contraction optimization across 15 points to
< 1.2 × 10−9 ) with physical transition domain ε ∈ [0, 27/40] (strictly resolvent-interior for
ε ∈ (27/40, 1)).

1


Table 1: Comparison between de León [4] and the exact analytic framework established in this work.
Aspect / Problem

de León [4]

This Work (v2, Exact Analytic)

Normal form & convex- Theorem 1–2 of [4]
ity
Arbitrary-D decision
(D − 1)2 -var. complex SDP
Dual witness structure

General matrix certificate

Counterexample
Eq. (64)
Fig. 3 σε (q, r)

Matrix-entry proof (t11 = 2)

Measure order gap

Not analyzed

Kraus-rank hierarchy

1 + D(D − 1) (Cor. 3)

Self-contained proof via Kraus unitary freedom
(Prop. 1)
Scalar cλ (σ) ≥ cλ (ρ) (λ > 0); deg ≤ 2D −2 polynomial
(Thm. 1)
Shifted Hδ ≻ 0 ⇒ c∞ + ≤ (D − 1) finite cλj +δ separating sum (Thm. 1)
Single rational scalar: c3/20 (σ) − c3/20 (ρ) = −3/50 < 0
(Thm. 2(b))
Closed-form two-regime curve, ε ∈ [0, 27/40] domain,
< 1.2 × 10−9 (Thm. 2(c))
Stieltjes vs. convex-decreasing gap in D = 2 (+1/25)
& D = 3 (+21/1250); eigenbasis Lorenz dominance
holds (Thm. 3(a))
M&P: 1 + rT max(1, r∆ ) (≤ D on r∆ ≤ 1, saves (D −
1)2 ); general CP beats M&P for r∆ ≥ 2 (2 < 5, 3 < 7)
(Thm. 3(b))

Pointwise numerical SDP

(3) Spectral-Measure Order Separation, Kraus-Rank Hierarchy, and Dilution (Theorem 3): We clarify precisely what the spectral-measure convex-decreasing test Bσ (t) ≤ Bρ (t)
separates from QST convertibility: Stieltjes-kernel dominance gσ ≤ gρ is strictly weaker than
convex-decreasing dominance Bσ ≤ Bρ already in D = 2 qubits (proved by the purely rational
2-Kraus pair ρ2 = I2 /2 → σ2 with violation +1/25 at t = 1/2), as well as in strictly interior
full-rank D = 3 qutrits (explicit 4-Kraus channel with violation +21/1250 at t = 7/25),
while classical eigenbasis dichotomy Blackwell dominance (w, µ) → (v, ν) holds on both pairs
(certified by explicit rational column-stochastic matrices). We further establish the exact
two-part Kraus-rank hierarchy separating the measure-and-prepare ansatz (1 + rT max(1, r∆ ),
sharp ceiling ≤ D saving (D − 1)2 on r∆ ≤ 1, unconditionally optimal when r∆ = 1 and
R ≻ 0) from general normal-form CP completions (r∆ ≥ 2 counterexamples achieving ranks
2 < 5 and 3 < 7 in D = 3, saturating 1 + max(1,
⌈r∆ / rank(R)⌉)), together with the exact
√
free-state dilution scaling law (αmin = (8 − 46)/18 on Eq. (64)).
All 40 cleared-denominator algebraic, witness, and matrix-identity cores are formally verified
in standalone zero-import Lean 4.36.0 (0 sorry, 0 Classical.choice, 0 native_decide, 0
warnings), backed by 12 AST-audited zero-float SHA-256 certificates (AST_AUDIT = (0, 0, 0))
and 22 pytest tests bundled directly in this AIRR record.

1

Introduction and Setting

In the resource theory of quantum-state texture (QST) [9, 7, 3, 4], the sole free state on a Ddimensional Hilbert space CD (D ≥ 2) is the pure uniform superposition f1 = |f1 ⟩⟨f1 |, where
P
|f1 ⟩ = D−1/2 D−1
k=0 |k⟩, and the free operations FQST are all completely positive trace-preserving
(CPTP) maps Λ : MD (C) → MD (C) fixing the free state: Λ(f1 ) = f1 . Writing any density operator
ρ ∈ D(CD ) in an adapted orthonormal basis {|f1 ⟩, |e1 ⟩, . . . , |eD−1 ⟩} decomposes ρ into its free-state
P
population p = ⟨f1 |ρ|f1 ⟩ = Σ(ρ)/D ∈ [0, 1] (where Σ(ρ) = j,k ρjk is the computational-basis grand
sum), its coherence vector x ∈ CD−1 , and its maximally textured block R ∈ MD−1 (C) (R ⪰ 0,
Tr R = 1 − p):
!
!
p x†
q y†
ρ=
,
σ=
.
(1)
x R
y S
We write ρ → σ whenever there exists Λ ∈ FQST such that Λ(ρ) = σ, and denote the reachable set
from ρ by R(ρ) := {Λ(ρ) : Λ ∈ FQST }.
For single qubits (D = 2), two scalar monotones—geometric texture Tg (ρ) = 1 − p and texture
weight Tw (ρ) = 1 − c0 (ρ), where c0 (ρ) := p − x† R+ x is the maximal free-state fraction (R+
denoting the Moore–Penrose pseudoinverse)—are both necessary and sufficient for deterministic
2


convertibility [7, 3]. In higher dimensions (D ≥ 3), de León [4] derived a normal form for QST free
operations, reduced ρ → σ to a (D − 1)2 -variable complex contraction SDP, exhibited an explicit
qutrit pair (Eq. (64) of [4]) satisfying both Tg (σ) < Tg (ρ) and Tw (σ) = Tw (ρ) yet failing convertibility,
and traced the reachability boundary of the two-parameter qutrit family σε (q, r) (Fig. 3 of [4])
numerically via pointwise SDPs.
Relation to pure-reference quantum dichotomies. Structurally, a QST free conversion ρ → σ
is precisely the quantum statistical comparison (dichotomy) problem (ρ, f1 ) → (σ, f1 ) with a pure
reference state f1 . By the theory of quantum Blackwell dominance and pure-reference dichotomies
developed by Matsumoto [8], Buscemi and Gour [2], and Gour, Jennings, Buscemi, Duan, and
Marvian [5], the existence of a CPTP map carrying (ρ, f1 ) to (σ, f1 ) is characterized by the trace-norm
testing-region family ∥σ − tf1 ∥1 ≤ ∥ρ − tf1 ∥1 for all t ≥ 0 (equivalently, quantum relative Lorenz
curve dominance).
Building transparently on this connection, the present work resolves the higher-dimensional
scalar-monotone, boundary-geometry, measure-order, and Kraus-rank structure of QST completely
and self-containedly (Table 1):
• In Section 2, Proposition 1 gives an elementary, self-contained proof of the QST normal form,
contraction criterion, and compactness/convexity of R(ρ) directly from Kraus unitary freedom
(removing dependence on unrefereed external proofs), and Theorem 1 introduces the smooth
adapted-block scalar resolvent family cλ (ρ), proves its completeness via δ-regularized Slater
duality and simultaneous congruence diagonalization, establishes a non-vacuous ≤ D − 1 finiteresolvent separating-witness decomposition, and reduces convertibility to a single univariate
polynomial of degree ≤ 2D − 2.
• In Section 3, Theorem 2 solves arbitrary-dimension rank-1-coherence reachability in closed form,
proving C 1 tangency for ∆q > 0, an exact C 0 corner slope jump x0 /(2r0 ) at ∆q = 0, the
rational obstruction c3/20 (σ) − c3/20 (ρ) = −3/50 on Eq. (64), and the exact algebraic formula
and ε ∈ [0, 27/40] domain for de León’s Fig. 3 family.
• In Section 4, Theorem 3 proves (a) that Stieltjes-kernel dominance gσ ≤ gρ is strictly weaker
than convex-decreasing spectral-measure dominance Bσ ≤ Bρ already in D = 2 qubits as well
as in strictly interior full-rank D = 3 qutrits while classical eigenbasis dichotomy Blackwell
dominance (w, µ) → (v, ν) holds on both, (b) the exact two-part Kraus-rank hierarchy separating
the measure-and-prepare ansatz from general normal-form CP completions, and (c) the exact
free-state dilution scaling law.
• In Section 5, we document our three-tier verification architecture: 40 standalone zero-import
Lean 4.36.0 theorems, 12 AST-audited zero-float exact-Q SHA-256 certificates printed in full
(Table 2), 22 pytest checks including Tier-B float64 cross-validations, and an explicit Lean-vs.prose trust boundary (Table 3).

2

Self-Contained Normal Form and Complete Scalar Resolvent
Characterization

We first prove the QST normal form, contraction criterion, and topological properties of R(ρ) from
first principles, making the entire paper self-contained (while crediting de León [4] for introducing
this normal form in QST).
Proposition 1 (Self-Contained QST Normal Form, Contraction Criterion, and Compactness). Let
D ≥ 2 and let f1⊥ := ID − f1 denote the orthogonal projection onto span{|e1 ⟩, . . . , |eD−1 ⟩} ∼
= CD−1 .
(a) Normal form: A CPTP map Λ : MD (C) → MD (C) satisfies Λ(f1 ) = f1 if and only if there exist a
contraction T ∈ MD−1 (C) (T † T ⪯ ID−1 ) and a completely positive map Φ : MD−1 (C) → MD (C)
satisfying Φ† (ID ) = ID−1 − T † T such that
Λ(X) = (1 ⊕ T )X(1 ⊕ T )† + Φ(f1⊥ Xf1⊥ )
3

(∀X ∈ MD (C)).

(2)


(b) Contraction criterion: For ρ, σ ∈ D(CD ) with block forms (1), ρ → σ holds if and only if there
exists a contraction T ∈ MD−1 (C) (∥T ∥∞ ≤ 1, equivalently T † T ⪯ ID−1 or T T † ⪯ ID−1 ) such
that the remainder matrix satisfies
†

∆T := σ − (1 ⊕ T )ρ(1 ⊕ T ) =

q − p (y − T x)†
y − T x S − T RT †

!

⪰ 0.

(3)

(c) Convexity and compactness: Both FQST and R(ρ) = {Λ(ρ) : Λ ∈ FQST } are compact convex
sets.
Proof. (a) If Λ has the form (2), each summand is completely positive, Tr Λ(X) = Tr[(1 ⊕ T † T )X] +
Tr[(ID−1 − T † T )f1⊥ Xf1⊥ ] = Tr(X), and Λ(f1 ) = (1 ⊕ T )f1 (1 ⊕ T )† + Φ(0) = f1 . Conversely, let
P
Pm
Pm
†
†
†
Λ(X) = m
j=1 Kj XKj be any Kraus representation with
j=1 Kj Kj = ID and
j=1 Kj |f1 ⟩⟨f1 |Kj =
|f1 ⟩⟨f1 |. Because f1 is rank-1 and each term Kj f1 Kj† ⪰ 0 has trace ≤ 1, every vector Kj |f1 ⟩ must be
P
2
⊤
m
collinear with |f1 ⟩: Kj |f1 ⟩ = αj |f1 ⟩ with m
j=1 |αj | = 1. Let u = (α1 , . . . , αm ) ∈ C (∥u∥2 = 1)
and choose a unitary U ∈ U (m) whose first row is u† . The unitarily equivalent Kraus operators
fi := Pm Uij Kj realize the same map Λ and satisfy K
f1 |f1 ⟩ = |f1 ⟩ and K
fi |f1 ⟩ = 0 for all i ≥ 2. In
K
j=1
the adapted block basis,
!

f1 =
K

1 z†
,
0 T

0 b†i
0 Bi

fi =
K

!

(i = 2, . . . , m).

f† f
Computing m
i=1 Ki Ki = ID , every term with i ≥ 2 has zero first row and zero first column, so
P
†
f† f
f
the (0, 1) block of m
i=1 Ki Ki is simply z = 0. Hence K1 = 1 ⊕ T , and the (1, 1) block gives
P
P
†
†
m
f
f†
T † T + i=2 (bi bi + Bi Bi ) = ID−1 . Thus T † T ⪯ ID−1 , and setting Φ(Z) := m
i=2 Ki (0 ⊕ Z)Ki yields
a CP map with Φ† (ID ) = ID−1 − T † T satisfying (2).
(b) Necessity is immediate from (2), since ∆T = Φ(R) ⪰ 0. For sufficiency, suppose T † T ⪯ ID−1
and ∆T ⪰ 0. Taking traces gives Tr(∆T ) = 1−p−Tr(T † T R) = Tr[(ID−1 −T † T )R] ≥ 0. If Tr(∆T ) > 0,
define ω := ∆T / Tr(∆T ) ∈ D(CD ); if Tr(∆T ) = 0, then ∆T = 0 and Tr[(ID−1 − T † T )R] = 0, so
choose any density state ω ∈ D(CD ) (e.g., pure ω = |χ⟩⟨χ|). In either case, the measure-and-prepare
CP completion


ΦM&P (Z) := Tr (ID−1 − T † T )Z ω
(4)
P

satisfies Φ†M&P (ID ) = ID−1 − T † T and ΦM&P (R) = ∆T , so (2) realizes Λ(ρ) = σ.
(c) Under the Choi–Jamiołkowski isomorphism, the set of CPTP maps corresponds to the compact
convex set {J ∈ MD2 (C) : J ⪰ 0, TrB J = ID }. Imposing the closed linear constraint Λ(f1 ) = f1
cuts out a compact convex subset FQST . Because Λ 7→ Λ(ρ) is continuous and linear, R(ρ) is compact
and convex.
Definition 1 (QST Resolvent Monotones). For any state ρ ∈ D(CD ) with adapted block form (1)
and any λ ∈ (0, ∞), define the resolvent monotone
cλ (ρ) := p − x† (R + λID−1 )−1 x.

(5)

Because R ⪰ 0 and λ > 0, R + λID−1 ≻ 0 is always invertible even when R is singular.
PD−1 |⟨vj |x⟩|2
P
Diagonalizing R = D−1
j=1 rj |vj ⟩⟨vj | gives cλ (ρ) = p −
j=1
rj +λ , which is smooth, nondecreasing
(strictly increasing whenever x ̸= 0), and concave on (0, ∞), with boundary limits
lim cλ (ρ) = p − x† R+ x = 1 − Tw (ρ) =: c0 (ρ),

lim cλ (ρ) = p =

λ→0+

λ→∞

Σ(ρ)
= 1 − Tg (ρ) =: c∞ (ρ).
D

Applying the Schur-complement block inverse formula [6] to the (0, 0) entry of (ρ + λID )−1 yields
the exact spectral (Stieltjes-transform) identity
gρ (λ) := ⟨f1 |(ρ + λID )−1 |f1 ⟩ =
where ρ =

PD

D
X

wk
1
=
,
µ +λ
λ + cλ (ρ)
k=1 k

(6)

2 PD
k=1 µk |ψk ⟩⟨ψk | is a spectral decomposition of ρ and wk := |⟨ψk |f1 ⟩| ( k=1 wk = 1).

4


Theorem 1 (Complete Resolvent Characterization of Deterministic QST Convertibility). Let D ≥ 2
and let ρ, σ ∈ D(CD ) have adapted block forms (1). The following four conditions are equivalent:
(i) ρ → σ under QST free operations;
(ii) cλ (σ) ≥ cλ (ρ) for all λ ∈ (0, ∞);
(iii) gσ (λ) ≤ gρ (λ) for all λ ∈ (0, ∞);
(iv) ∥σ − tf1 ∥1 ≤ ∥ρ − tf1 ∥1 for all t ≥ 0.
Moreover:
/ R(ρ) and H ∈ MD (C) is any strictly
• Finite-resolvent witness decomposition: Whenever σ ∈
separating Hermitian witness (εH := minτ ∈R(ρ) Tr(Hτ ) − Tr(Hσ) > 0), applying the eigenvalue
e := H − λmin (H)ID ⪰ 0 and setting Hδ := H
e + δID ≻ 0 for any δ > 0 satisfying
shift H
2
e
δ(Tr H + 1) + Dδ < εH yields an explicit positive-definite witness Hδ and nonnegative dual
ej |2 ≥ 0) such that
parameters λ1 , . . . , λD−1 ≥ 0 (with weights ∆0,δ > 0, |w


∆0,δ c∞ (σ) − c∞ (ρ) +

D−1
X

ej |2 cλj +δ (σ) − cλj +δ (ρ) ≤ Tr Hδ (σ + δID ) − vδ < 0;
|w


(7)

j=1

hence at least one of c∞ or the at most D − 1 finite evaluations {cλj +δ }D−1
j=1 strictly separates σ
from ρ.
• Univariate polynomial reduction: Deciding ρ → σ reduces to testing nonnegativity on (0, ∞) of a
single univariate real polynomial Pρ,σ (λ) of degree at most 2D − 2.
Proof. (ii) ⇔ (iii). Immediate from (6), since λ + cλ (ρ) = 1/gρ (λ) > 0 for all λ > 0.
(ii) ⇔ (iv). Since f1 = |f1 ⟩⟨f1 | has rank 1 and ρ ⪰ 0, Cauchy’s eigenvalue interlacing theorem [6]
implies that for every t ≥ 0 the Hermitian matrix ρ − tf1 has at most one negative eigenvalue
−λρ (t) ≤ 0. Thus ∥ρ − tf1 ∥1 = Tr(ρ − tf1 ) + 2λρ (t) = 1 − t + 2λρ (t). For t ≤ c0 (ρ), ρ − tf1 ⪰ 0 and
λρ (t) = 0; for t > c0 (ρ), λ = λρ (t) > 0 is the unique positive root of
det(ρ + λID − tf1 ) = 0 ⇐⇒ 1 − t⟨f1 |(ρ + λID )−1 |f1 ⟩ = 0 ⇐⇒ λ + cλ (ρ) = t.
Because λ 7→ λ + cλ (ρ) is strictly increasing on (0, ∞) (derivative ≥ 1) with limit c0 (ρ) as λ → 0+
and ∞ as λ → ∞, we have λσ (t) ≤ λρ (t) for all t ≥ 0 if and only if cλ (σ) ≥ cλ (ρ) for all λ > 0.
(i) ⇒ (ii) (Necessity). By Proposition 1(b), there exists T ∈ MD−1 (C) with T T † ⪯ ID−1 and
σ ⪰ (1 ⊕ T )ρ(1 ⊕ T )† . Adding λ(0 ⊕ ID−1 ) ⪰ λ(0 ⊕ T T † ) for any λ > 0 gives
q
y†
y S + λID−1

!

⪰

1 0
0 T

!

p
x†
x R + λID−1

!

!

1 0
.
0 T†

Contracting on the left with v † = 1, −y † (S + λID−1 )−1 and on the right with v, the left-hand side
equals cλ (σ) while the right-hand side equals


1

z†


p
x†
x R + λID−1

!

1
z

!

≥

min

u∈CD−1

h

i

p + 2 Re(u† x) + u† (R + λID−1 )u = cλ (ρ),

where z := −T † (S + λID−1 )−1 y. Hence cλ (σ) ≥ cλ (ρ) for all λ > 0.
(ii) ⇒ (i) (Self-contained Sufficiency via Simultaneous Congruence Diagonalization). By Proposition 1(c), R(ρ) is a compact convex subset of D(CD ). By the hyperplane separation theorem,
σ ∈ R(ρ) iff Tr(Hσ) ≥ minτ ∈R(ρ) Tr(Hτ ) for every Hermitian H ∈ MD (C).
Fix any Hermitian H ∈ MD (C) and apply the trace-preserving eigenvalue shift
e := H − λmin (H)ID =
H

5

e0 w
e†
h
e1
e H
w

!

⪰ 0,


e = 0 with a unit nullvector |v0 ⟩ (H|v
e 0 ⟩ = 0). For every contraction T ∈ B1 := {T ∈
so that λmin (H)

†
MD−1 (C) : T T ⪯ ID−1 }, setting τ = (1 ⊕ T )ρ(1 ⊕ T )† + 1 − Tr[(1 ⊕ T )ρ(1 ⊕ T )† ] |v0 ⟩⟨v0 | ∈ R(ρ)
e ) = Tr[(1 ⊕ T † )H(1
e ⊕ T )ρ]; conversely, every τ ∈ R(ρ) has ∆T ⪰ 0 and Tr(H∆
e T ) ≥ 0,
attains Tr(Hτ
so

v0 :=

e 0 p + 2 Re(w
e 1 T R).
e † T x) + Tr(T † H
f0 (T ) := h

e ) = min f0 (T ),
min Tr(Hτ
T ∈B1

τ ∈R(ρ)

(8)

e + δID ≻ 0 (with lower-right block H1,δ :=
Now fix any perturbation δ > 0 and set Hδ := H
e 1 + δID−1 ≻ 0), Rδ := R + δID−1 ≻ 0, and ρδ := ρ + δID ≻ 0. Consider the strictly convex primal
H
problem

vδ := min fδ (T ),
T ∈B1

e 0 + δ)(p + δ) + 2 Re(w
e † T x) + Tr(T † H1,δ T Rδ ).
fδ (T ) := (h

e 1 ⪰ 0,
Uniform continuity of vδ → v0 : For every T ∈ B1 , using 0 ⪯ T T † ⪯ ID−1 , 0 ⪯ T † T ⪯ ID−1 , H
†
†
†
†
e
e
e
and R ⪰ 0, we have Tr(T H1 T ) = Tr(H1 T T ) ≤ Tr(H1 ), Tr(T T R) ≤ Tr(R), and Tr(T T ) ≤ D − 1.
Expanding fδ (T ) − f0 (T ) yields the T -independent uniform bound
e 0 + p + δ) + δ Tr(T † H
e 1 T ) + δ Tr(T † T R) + δ 2 Tr(T † T )
0 ≤ fδ (T ) − f0 (T ) = δ(h
e + 1 + Dδ 2
≤ δ Tr(H)


(∀T ∈ B1 ),

(9)

e 0 + Tr(H
e 1 ) = Tr(H)
e and p + Tr(R) = Tr(ρ) = 1. Taking minima over the compact ball B1
where h
e + 1) + Dδ 2 → 0 as δ → 0+ .
immediately yields 0 ≤ vδ − v0 ≤ δ(Tr H
Slater duality and simultaneous congruence diagonalization: Forming the Lagrangian of vδ with
Hermitian dual multiplier M ⪰ 0 for the constraint T T † ⪯ ID−1 ,
e 0 + δ)(p + δ) + 2 Re(w
e † T x) + Tr(T † H1,δ T Rδ ) + Tr M (T T † − ID−1 ) ,
Lδ (T, M ) = (h


the point T = 0 satisfies ID−1 − T T † = ID−1 ≻ 0 (strict Slater feasibility), so strong duality holds:
vδ = maxM ⪰0 minT Lδ (T, M ). Fix an optimal M ⪰ 0. Since H1,δ ≻ 0 and M ⪰ 0, simultaneous
congruence diagonalization [6] yields an invertible matrix P ∈ GLD−1 (C) such that
P † H1,δ P = ID−1 ,

P † M P = Λ := diag(λ1 , . . . , λD−1 )

(λj ≥ 0).

†
†
†
D−1
†
Set Q := P −1 with rows q1† , . . . , qD−1
(so H1,δ = Q† Q = D−1
j=1 qj qj and M = Q ΛQ =
j=1 λj qj qj ),
P
b := P † w
e (so w
e = Q† w
b = D−1
bj qj ; to keep notation light we write w
ej := w
bj below), and Te := QT
w
j=1 w

P

P

with rows te†j . Substituting into Lδ (T, M ) decouples the matrix optimization into D − 1 independent
unconstrained vector quadratics:
e 0 + δ)(p + δ) −
L (T, M ) = (h
δ

D−1
X

λj ∥qj ∥22 +

j=1

D−1
X


ej∗ te†j x) .
te†j (Rδ + λj ID−1 )tej + 2 Re(w

j=1

ej∗ (Rδ + λj ID−1 )−1 x
Since Rδ + λj ID−1 = R + (λj + δ)ID−1 ≻ 0, the unique minimizer is tej = −w
†
e ), yielding the exact dual value
(solving the rank-1-RHS Sylvester equation H1,δ T Rδ + M T = −wx

vδ = ∆0,δ (p + δ) +

D−1
X


ej |2 cλj +δ (ρ) + δ − λj ∥qj ∥22 ,
|w


j=1
−1
2
e 0 + δ) − w
e 0 + δ) − D−1 |w
e † H1,δ
e = (h
where ∆0,δ := (h
w
j=1 ej | > 0 because Hδ ≻ 0.
Meanwhile, Hδ decomposes identically into f1 plus D − 1 rank-1 terms:

P

D−1

!

Hδ = ∆0,δ

X
1 0
+
0 0
j=1

6

!

ej∗ 
w
ej
w
qj


qj† .

(10)


For any state σ ∈ D(CD ) and every j ∈ {1, . . . , D − 1}, by the Schur-complement definition of
cλj +δ (σ) we have
!
q + δ − (cλj +δ (σ) + δ)
y†
⪰ 0.
y
S + (λj + δ)ID−1
ej∗ , qj )⊤ gives
Contracting with (w


ej
w

qj†


ej∗
w
(σ + δID )
qj

!
ej |2 cλj +δ (σ) + δ − λj ∥qj ∥22 .
≥ |w


Summing ∆0,δ (q + δ) and these D − 1 inequalities and subtracting (10) cancels every −λj ∥qj ∥22 and
+δ offset identically, yielding for every σ ∈ D(CD ) and δ > 0:


Tr Hδ (σ + δID ) − vδ ≥ ∆0,δ c∞ (σ) − c∞ (ρ) +

D−1
X

ej |2 cλj +δ (σ) − cλj +δ (ρ) .
|w


(11)

j=1

Under hypothesis (ii), every term on the right-hand side of (11) is nonnegative (noting c∞ =
e
limλ→∞ cλ ), so Tr(Hδ (σ + δID )) ≥ vδ for all δ > 0. Letting δ → 0+ using (9) yields Tr(Hσ)
≥ v0 ,
hence Tr(Hσ) ≥ minτ ∈R(ρ) Tr(Hτ ) for every Hermitian H. Therefore σ ∈ R(ρ).
Proof of the “Moreover” clauses. First, suppose σ ∈
/ R(ρ) and H strictly separates σ from R(ρ)
e
e + δ(Tr H
e + 1) + Dδ 2 and vδ ≥ v0
with gap εH := v0 − Tr(Hσ)
> 0. Since Tr(Hδ (σ + δID )) = Tr(Hσ)
2
e + 1) + Dδ < εH ensures Tr(Hδ (σ + δID )) < v0 ≤ vδ , so (11)
by (9), any δ > 0 satisfying δ(Tr H
P
PD−1
directly yields (7). Second, writing R = D−1
i=1 ri |vi ⟩⟨vi | and S =
j=1 sj |uj ⟩⟨uj |, multiplying
QD−1
Q
cλ (σ) − cλ (ρ) by the strictly positive common denominator i=1 (ri + λ) D−1
j=1 (sj + λ) produces a
univariate real polynomial Pρ,σ (λ) of degree at most 2(D − 1) = 2D − 2 whose nonnegativity on
(0, ∞) is equivalent to ρ → σ.
Remark 1 (Scope relative to pure-reference quantum dichotomies). As noted in Section 1, the
equivalence (i) ⇔ (iv) specializes pure-reference quantum dichotomy / Blackwell dominance results [8,
2, 5] to the pair (ρ, f1 ) → (σ, f1 ). The new contributions of Theorem 1 are the explicit adaptedblock resolvent form cλ (ρ), the elementary linear-algebraic proof directly from Proposition 1 via
simultaneous congruence diagonalization, the explicit ≤ D − 1 separating-witness inequality (7), and
the degree-≤ 2D − 2 univariate polynomial reduction.

3

Closed-Form Rank-1-Coherence Boundaries and Regularity

Definition 2 (Rank-1-Coherence State). A density operator ρ ∈ D(CD ) with block form (1) has
rank-1 coherence with parameters (p, x0 , r0 ) if x ∈ ker(R − r0 ID−1 ) for an eigenvalue r0 > 0 of R,
with x0 := ∥x∥2 ≥ 0.
x2

0
When ρ has rank-1 coherence, cλ (ρ) = p − r0 +λ
. This class covers every non-free qubit state
ρ ̸= f1 (since f1 has p = 1, R = 0, x = 0, whereas every ρ ̸= f1 in D = 2 has r0 = 1 − p > 0), de
León’s Section V.D counterexample [4], and de León’s entire two-parameter qutrit family σε (q, r) for
all (q, ε) ̸= (1, 0).

Theorem 2 (Closed-Form Two-Regime Boundary, C 1 -vs.-C 0 Regularity, and Analytic Solution of
Fig. 3). Let D ≥ 2, and suppose ρ ∈ D(CD ) has rank-1 coherence (p, x0 , r0 ) with x0 > 0, r0 > 0
(unit direction |x̂⟩ := x/x0 ), while σ ∈ D(CD ) has rank-1 coherence (q, y0 , s0 ) with y0 ≥ 0, s0 > 0
(choosing any unit eigenvector |ŷ⟩ ∈ ker(S − s0 ID−1 ) parallel to y if y0 > 0).
r2 ∆

(a) Exact two-regime boundary and C 1 -vs.-C 0 regularity: Setting ∆q := q − p and s∗0 := r0 + 0x2 q ,
0
deterministic conversion ρ → σ holds if and only if ∆q ≥ 0 and

y0 ≤ ymax (q, s0 ) :=

v
!
u
2


u
ts0 ∆q + x0 ,


0 < s0 ≤ s∗0


q


x + ∆ (s − r ),
0
q 0
0

s0 > s∗0

r0

7

(texture-weight),

(resolvent-interior).

(12)


• When ∆q > 0, the two branches meet with C 1 tangency at s∗0 > r0 : both values equal
ymax (q, s∗0 ) = x0 +r0 ∆q /x0 and both one-sided derivatives ∂ymax /∂s0 at s∗0 equal x0 /(2r0 ) > 0.
• When ∆q = 0, s∗0 = r0 and the boundary is continuous (ymax (p, r0 ) = x0 ) with a nondifferentiable C 0 corner: the left derivative is x0 /(2r0 ) > 0 whereas the right derivative is 0
(exact slope jump x0 /(2r0 )).
∗
Moreover, the boundary y0 = yq
max (q, s0 ) is attained by the explicit rank-1 contraction T =
0 ymax
t∗ |ŷ⟩⟨x̂| with t∗ = rx∆
s0 /s∗0 ≤ 1 (strictly < 1 for s0 < s∗0 ) in the texture-weight
2 =
0 q +x0
regime,
and norm-saturating t∗ = 1 (∥T ∗ ∥∞ = 1, with unique finite resolvent contact λ∗ =
q
x0 (s0 − r0 )/∆q − r0 > 0 when ∆q > 0, and asymptotic contact λ → ∞ when ∆q = 0) in the
resolvent-interior regime.
3
1
, x20 = 50
,
(b) Instant rational scalar obstruction on de León’s Eq. (64): For the qutrit pair ρ (p = 10
1
1 3
4
9
r0 = 10
, R = diag( 10
, 5 )) and σ (q = 10
, y02 = 50
, s0 = 35 , S = diag( 35 , 0)) of Eq. (64) in [4],

cλ (σ) − cλ (ρ) =

λ(10λ − 9)
< 0
(10λ + 1)(10λ + 6)


∀λ ∈ (0, 9/10) ,

yielding the single rational witness
c3/20 (ρ) =

11
,
50

c3/20 (σ) =

4
,
25

c3/20 (σ) − c3/20 (ρ) = −
√

and exact maximum reachable coherence ymax =

3
< 0,
50

√
√
2+ 5
3 2
≈
0.365028
<
10
10 ≈ 0.424264 = y0 .

(c) Exact analytic formula and physical transition domain for de León’s Fig. 3 family: Fix the
3 1 1
source qutrit state ρ of part (b) with (p, x20 , r0 ) = ( 10
, 50 , 10 ), and consider the target family




q
r
0

 ε
σε (q, r) = (1 − ε) r 1 − q 0 + I3
3
0
0
0

ε ∈ [0, 1), q ∈ [0, 1], |r| ≤

q


q(1 − q) ,

3
with qε := (1 − ε)q + 3ε and sε := (1 − ε)(1 − q) + 3ε . For every (q, ε) with qε ≥ 10
(and extending
continuously to rmax (0, 1) = 0 at the degenerate endpoint (q, ε) = (1, 0) where sε = 0 and
σ0 (1, 0) = f1 ), the exact reachability boundary is

rmax (ε, q) = min

q

ymax (qε , sε )
q(1 − q),
,
1−ε


r 

1


 sε qε − 10 ,
ymax (qε , sε ) = q
r




 1 +
qε − 3 sε − 1 ,
50

10

10

(13)
1
sε ≤ 10
+ qε −3/10
,
2
1
sε > 10
+ qε −3/10
.
2

1
63−50ε
The regime boundary sε = 10
+ qε −3/10
occurs at q ∗ (ε) = 90(1−ε)
. This transition lies in the
2
∗
physical domain q ∈ [0, 1] if and only if ε ∈ [0, 27/40] (with q (0) = 7/10, q ∗ (27/40) = 1,
and ∆q (q ∗ (ε)) = 36−20ε
≥ 41 > 0, so every physical transition is strictly C 1 -tangent); for
90
all ε ∈ (27/40, 1), q ∗ (ε) > 1 and every physical target with qε ≥ 3/10 lies strictly in the
resolvent-interior regime.
y2

x2

0
0
Proof. Part (a). By Theorem 1, ρ → σ iff ∆q = q − p ≥ 0 and q − s0 +λ
≥ p − r0 +λ
for all λ > 0,
equivalently
!
2
x
0
y02 ≤ inf φ(λ),
φ(λ) := (s0 + λ) ∆q +
.
λ≥0
r0 + λ

8


Set u := r0 + λ ≥ r0 and ∆s := s0 − r0 , so φ(λ) = (u + ∆s )(∆q + x20 /u). For any contraction T
when ∆q > 0, define the (D − 1) × (D − 1) Schur complement of the remainder ∆T (3) relative to
its positive (0, 0) entry ∆q :
QT := (S − T RT † ) −

1
(y − T x)(y − T x)† ,
∆q

(14)

so that ∆T ⪰ 0 ⇐⇒ QT ⪰ 0.
Case 1 (0 < s0 ≤ s∗0 , i.e., ∆q r02 ≥ x20 ∆s ). For every λ ≥ 0,
λ ∆q r0 (r0 + λ) − x20 ∆s
φ(λ) − φ(0) =
r0 (r0 + λ)


≥ 0,

0 ymax
so the infimum is φ(0) = s0 (∆q + x20 /r0 ). Taking T ∗ = t∗ |ŷ⟩⟨x̂| with t∗ = rx∆
=
+x2
0

q

q

0

s0 /s∗0 ≤ 1,

direct algebra gives t∗ x0 ymax = s0 x20 /r0 and (t∗ )2 (r0 ∆q + x20 ) = s0 x20 /r0 , hence ∆q (s0 − (t∗ )2 r0 ) −
(ymax − t∗ x0 )2 = 0. When ∆q > 0, QT ∗ restricts to S|ŷ⊥ ⪰ 0 on ŷ ⊥ and satisfies ⟨ŷ|QT ∗ |ŷ⟩ = 0; when
p
∆q = 0, t∗ = s0 /r0 ≤ 1 gives ymax − t∗ x0 = 0 and S − (t∗ )2 r0 |ŷ⟩⟨ŷ| = S|ŷ⊥ ⪰ 0. Thus ∆T ∗ ⪰ 0 in
both subcases. (In D = 2, r0 = 1 − p and s0 = 1 − q, so ∆q ≥ 0 =⇒ ∆s = −∆q ≤ 0, which is why
Case 1 always governs qubits.)
Case 2 (s0 > s∗0 , so ∆s > r02 ∆q /x20 ≥ 0). If ∆q = 0, then φ(λ) = (u+∆s )x20 /u = x20 (1+∆s /u) has
infimum x20 as u → ∞, attained at y0 = x0 by Tp∗ = |ŷ⟩⟨x̂| (giving √
y − T ∗ x = 0 and S − T ∗ R(T ∗ )† =
∆s |ŷ⟩⟨ŷ| + S|ŷ⊥ ⪰ 0). If ∆q > 0, writing a = ∆q > 0 and b = ∆s > 0 yields the exact square
identity
(u + b2 )(a2 u + x20 ) − u(x0 + ab)2 = (au − x0 b)2 ≥ 0,
q

with unique minimum at u∗ = x0 b/a = x0 ∆s /∆q > r0 (so λ∗ = u∗ − r0 > 0) and value
(x0 + ab)2 . With T ∗ = |ŷ⟩⟨x̂| (∥T ∗ ∥∞ = 1), the Schur complement
(14) equals S|ŷ⊥ ⪰ 0 on p
ŷ ⊥ and
p
2
⟨ŷ|QT ∗ |ŷ⟩ = ∆s − (y0 − x0 ) /∆q ≥ 0 ⇐⇒ |y0 − x0 | ≤ ∆q ∆s , attaining ymax = x0 + ∆q ∆s
identically.
0
Explicit proof of C 1 tangency (∆
q q > 0) and C slope jump (∆q =q0). Denote the left and
right branches in (12) by yL (s0 ) = s0 (∆q + x20 /r0 ) and yR (s0 ) = x0 +
substituting s∗0 = r0 (x20 + r0 ∆q )/x20 gives
s

yL (s∗0 ) =

r0 (x20 + r0 ∆q ) r0 ∆q + x20
r0 ∆q
= x0 +
= x0 +
·
2
r0
x0
x0

∆q (s0 − r0 ). For ∆q > 0,

s

∆q ·

r02 ∆q
= yR (s∗0 ).
x20

Differentiating with respect to s0 on each side and evaluating at s∗0 gives
x0
∆q + x20 /r0
(r0 ∆q + x20 )/r0
=
=
,
2yL (s∗0 )
2r0
2(r0 ∆q + x20 )/x0
∆q
x0
∆q
′
=
yR
(s∗0 ) = q
=
,
2(r0 ∆q /x0 )
2r0
2 ∆q (s∗ − r0 )
yL′ (s∗0 ) =

0

confirming exact C 1 tangency. Conversely, when ∆q = 0, s∗0 = r0 , yL (s0 ) = x0 s0 /r0 , and
x0
′ (r + ) = 0, giving an exact C 0
yR (s0 ) ≡ x0 , so yL (r0 ) = yR (r0 ) = x0 , while yL′ (r0− ) = 2r
> 0 and yR
0
0
corner of slope jump x0 /(2r0 ).
3 1 1
Parts (b) and (c). Substituting (p, x20 , r0 ) = ( 10
, 50 , 10 ) (so r02 /x20 = 1/2) into (12) immediately
1
63−50ε
∗
yields part (b) and (13). Solving sε = 10
+ qε −3/10
yields 32 (1 − ε)q = 63−50ε
2
60 , hence q (ε) = 90(1−ε) .
Now q ∗ (ε) ≤ 1 ⇐⇒ 63 − 50ε ≤ 90 − 90ε ⇐⇒ 40ε ≤ 27 ⇐⇒ ε ≤ 27/40. For every ε ∈ [0, 27/40],
36−20ε
∗
qε (q ∗ (ε)) = 63−20ε
≥ 36−27/2
= 14 > 0, guaranteeing C 1 tangency at every
90 , so ∆q (q (ε)) =
90
90
1
physical transition. For ε ∈ (27/40, 1), q ∗ (ε) > 1, so sε > 10
+ qε −3/10
for all q ∈ [0, 1]. Finally, at
2
(q, ε) = (1, 0), s0 = 0, r = 0, and σ0 (1, 0) = f1 ∈ R(ρ), matching the continuous limit rmax (0, 1) = 0
of (13).
p

9


(b) Exact Fig. 3 boundaries & domain ε ≤ 27/40 (Theorem 2(c))
Maximal reachable coherence rmax (ε, q)

(a) Scalar obstruction on Eq. (64) (Theorem 2(b))

Resolvent monotone cλ

0.35

0.30

0.25

9
Crossing λ = 10

0.20
3
Rational witness λ = 20
:
3
c3/20(σ) − c3/20(ρ) = − 50
1/50
3
cλ(ρ) = 10
− 1/10
+λ

0.15

4 − 9/50
cλ(σ) = 10
3/5 + λ

0.10
0.00

Obstruction interval λ ∈ (0, 9/10)

0.25

0.50

0.75

1.00

1.25

1.50

1.75

State boundary √ q(1 − q)

0.5

ε = 0 (q * = 7/10)
ε = 0.03 (q * ≈ 0.705)
ε = 0.15 (q * ≈ 0.725)

0.4

ε = 0.70 > 27/40 (interior only)

0.3

0.2
7
C 1 tangency q * (0) = 10

(Resolvent-interior ↔ Texture-weight)

0.1

0.0
0.0

2.00

0.2

Resolvent parameter λ

0.4

0.6

0.8

1.0

Population parameter q

Figure 1: Scalar resolvent obstruction and closed-form rank-1-coherence boundaries
(Theorem 2). (a) Resolvent curves cλ (ρ) vs. cλ (σ) on de León’s Eq. (64), exposing the obstruction
interval λ ∈ (0, 9/10) and rational witness c3/20 (σ) − c3/20 (ρ) = −3/50. (b) Exact closed-form
two-regime boundaries rmax (ε, q) from (13) (matching direct 2 × 2 contraction optimization across
15 points to < 1.2 × 10−9 ), illustrating the C 1 -tangent transition q ∗ (ε) for ε ≤ 27/40 and pure
resolvent-interior behavior for ε = 0.70 > 27/40.

4

Spectral-Measure Order Separation, Kraus-Rank Hierarchy, and
Dilution

By (6), gρ (λ) = 01 (x + λ)−1 dνρ (x) depends solely on the one-dimensional spectral probability
P
2
measure νρ := D
k=1 wk δµk on [0, 1] (wk = |⟨ψk |f1 ⟩| ). Consider the classical convex-decreasing
stochastic dominance (second-order stochastic dominance) order on νρ , νσ , defined by
R

Z 1

Bσ (t) :=

(t − x)+ dνσ (x) =

0

D
X

vk (t − νk )+ ≤

D
X

wj (t − µj )+ =: Bρ (t)

(∀t ≥ 0). (15)

j=1

k=1

Integrating by parts twice on [0, 1] gives the exact representation
gσ (λ) − gρ (λ) =

1 B (t) − B (t)
Bσ (1) − Bρ (1)
σ
ρ
+2
dt
2
3
(1 + λ)
(t
+
λ)
0

Z

(∀λ > 0),

(16)

which immediately proves that convex-decreasing dominance (15) is sufficient for Stieltjes-kernel
dominance gσ ≤ gρ (hence ρ → σ by Theorem 1).
Does the converse hold, and how does this compare to classical Blackwell dichotomy majorization [1]? Crucially, QST convertibility ρ → σ is quantum Blackwell dominance of the pure-reference
dichotomy (ρ, f1 ) → (σ, f1 ) (Theorem 1(iv)). What fails to be necessary is the naive 1D spectralmeasure convex-decreasing test (15), because the Stieltjes cone generated by {x 7→ (x + λ)−1 : λ > 0}
is strictly smaller than the full convex-decreasing cone generated by {x 7→ (t − x)+ : t ≥ 0}. Theorem 3(a) proves that this measure-order separation occurs already in D = 2 qubits (even starting
from the incoherent maximally mixed state ρ2 = I2 /2) as well as in strictly interior full-rank D = 3
qutrits, while classical eigenbasis dichotomy Blackwell dominance (w, µ) → (v, ν) holds on both
pairs.
Theorem 3 (Spectral-Measure Order Separation, Exact Kraus-Rank Hierarchy, and Free-State
Dilution).
(a) Stieltjes-kernel vs. convex-decreasing order separation in D = 2 and D = 3 (with classical
eigenbasis dichotomy dominance holding):
10


(1) Qubit (D = 2) rational 2-Kraus separation: For the full-rank rational qubit states
1
2

ρ2 =

0

0
1
2

!

,

41
50
6
25

σ2 =

6
25
9
50

!

,

(17)

1 9
1 9
with (µ(2) , w(2) ) = ( 12 , 21 ), ( 12 , 21 ) and (ν (2) , v (2) ) = ( 10
, 10 ), ( 10
, 10 ) , the purely rational

0 4/5
2-Kraus QST channel K0 = diag(1, 0), K1 = 0 3/5 realizes ρ2 → σ2 (with gρ2 (λ) − gσ2 (λ) =


8λ
25(λ+1/2)(λ+1/10)(λ+9/10) > 0 for all λ > 0), classical eigenbasis dichotomy dominance
(w(2) , µ(2) ) → (v (2) , ν (2) ) holds trivially (since w(2) = µ(2) and v (2) = ν (2) ), yet convex-

decreasing dominance (15) fails at t = 1/2:
Bσ2 (1/2) =

1
= 0.0400 > 0 = Bρ2 (1/2)
25


violation +

1
.
25

(2) Strictly interior qutrit (D = 3) rational 4-Kraus separation: For the full-rank rational qutrit
states (in the adapted basis {|f1 ⟩, |e1 ⟩, |e2 ⟩})


29
 125
12
ρ =  125

12
125
11
125

0

0





397
 1250
σ =  102
625

0

0 ,

17
25

0

102
625
139
625

0



0

0 ,

(18)

23
50

1 11 23
9 16
1 7 17
, 25 , 25 ), w = ( 15 , 45 , 0) and ν = ( 10
, 25 , 50 ), v = ( 25
, 25 , 0):
with µ = ( 25
2

66875λ +7150λ+1079
• gρ (λ) − gσ (λ) = 5(10λ+1)(25λ+1)(25λ+7)(25λ+11)
> 0 strictly on all of [0, ∞) (including
λ = 0), and T = diag(1, 0) yields a strictly positive-definite remainder ∆T ≻ 0 (det2×2 =
546
78125 > 0) and an explicit 4-Kraus QST channel realizing ρ → σ;
• classical eigenbasis dichotomy Blackwell dominance (w, µ) → (v, ν) holds, certified explicitly by the rational column-stochastic matrix



1 15

M = 0 45
0 0



1
170
27 
85 
23
34

(M w = v, M µ = ν);

(19)

• yet naive convex-decreasing dominance (15) fails strictly at t = 7/25:
Bσ (7/25) =

81
6
= 0.0648 >
= 0.0480 = Bρ (7/25)
1250
125


violation +

21 
.
1250

(b) Exact two-part Kraus-rank hierarchy: Let ρ → σ in dimension D ≥ 2, and fix any feasible
contraction T ∈ MD−1 (C) satisfying T † T ⪯ ID−1 and ∆T = σ − (1 ⊕ T )ρ(1 ⊕ T )† ⪰ 0, with
rT := rank(ID−1 − T † T ) ≤ D − 1 and r∆ := rank(∆T ) ≤ D.
(i) Normal-form identity and measure-and-prepare ansatz: For any normal-form channel (2)
with contraction T and CP remainder Φ, its exact minimal Kraus rank is KrausRank(Λ) =
1 + rank(J(Φ)). Within the measure-and-prepare completion ansatz (4), the minimal Kraus
rank realizing (T, ∆T ) is 1 when rT = 0, and
kM&P (T, ∆T ) = 1 + rT max(1, r∆ )

(rT ≥ 1).

On every boundary conversion with r∆ ≤ 1 (including all pure-target conversions and the
ε = 0 boundary of Theorem 2(c)), this achieves the unconditional ceiling KrausRank(Λ) ≤
1 + rT ≤ D, saving (D − 1)2 Kraus operators over de León’s Corollary 3 bound 1 + D(D − 1)
(and attaining rank 2 whenever rT = 1, r∆ ≤ 1). Moreover, when r∆ = 1 and R ≻ 0 on
CD−1 , every normal-form CP completion Φ with contraction T requires Kraus rank at least
1 + rT , so the measure-and-prepare rank 1 + rT is unconditionally minimal.

11


(ii) Strict separation for general normal-form CP completions (rT ≥ 2, r∆ ≥ 2): For general
CP completions Φ satisfying Φ† (ID ) = ID−1 − T † T and Φ(R) = ∆T , when rT ≥ 1 and
rank(R) ≥ 1, every realizing channel obeys KrausRank(Λ) ≥ 1 + max(1, ⌈r∆ / rank(R)⌉),
and the minimal realizing Kraus rank over all normal-form CP completions Φ obeys the
sandwich


1 + max 1,

r∆
rank(R)


≤

min
Λ realizing (T,∆T )

KrausRank(Λ) ≤ 1 + rT max(1, r∆ ).

(20)

The upper bound 1 + rT r∆ is strictly non-minimal for general Φ when rT , r∆ ≥ 2: in
D = 3 with T = 0 (rT = 2), both ρ = σ = 12 f1 ⊕ 14 I2 (r∆ = 2, 1 + rT r∆ = 5) and
ρ = I3 /3 → σ = diag( 12 , 41 , 41 ) (r∆ = 3, 1 + rT r∆ = 7) admit explicit general normal-form
channels saturating the lower bound in (20) with Kraus ranks 2 < 5 and 3 < 7, respectively.
(c) Exact free-state mixing scaling: Mixing any target σ with the free state f1 via σα := (1−α)σ +αf1
(α ∈ [0, 1)) obeys the exact resolvent scaling law
cλ (σα ) = α + (1 − α) cλ/(1−α) (σ)

(∀λ > 0).

(21)

Consequently, the minimal free-state dilution threshold αmin (ρ → σ) := inf{α ∈ [0, 1] : ρ → σα } is
characterized by α+(1−α)cλ/(1−α) (σ) ≥ cλ (ρ) for all λ > 0. On de León’s Eq. (64), Theorem 2(a)
√

yields the exact algebraic root αmin = 8−18 46 ≈ 0.0676483 (from 18α2 − 16α + 1 = 0).
Proof. Part (a). For (16), apply Taylor’s theorem
with integral remainder at x = 1 to h(x) = (x+λ)−1 :
R
1
(x + λ)R−1 = (1 + λ)−1 + (1 + λ)−2 (1 − x) + 2 0 (t + λ)−3 (t − x)+ dt, and integrate against d(νσ − νρ )
using d(νσ − νρ ) = 0 and Bρ (1) = 1 − p.
9
Subpart (a)(1) (D = 2): For (17), Tr σ2 = 1, det σ2 = 41·9−144
= 100
, so σ2 has eigenvalues
2500
1
9
1 9
1 9
1
9
41
(2)
(2)
ν = ( 10 , 10 ) and weights v = ( 10 , 10 ) (since 10 · 10 + 10 · 10 = 50 ). Direct multiplication verifies
4/5
K0† K0 + K1† K1 = I2 , K0 f1 K0† + K1 f1 K1† = f1 , and K0 ρ2 K0† + K1 ρ2 K1† = 12 f1 + 12 3/5
(4/5, 3/5) = σ2 .
8λ
Partial fractions give gρ2 (λ) − gσ2 (λ) = 25(λ+1/2)(λ+1/10)(λ+9/10)
> 0 for all λ > 0, while Bρ2 (1/2) = 0
1 1
1
1
and Bσ2 (1/2) = 10
( 2 − 10
) = 25
. The classical stochastic matrix M2 =

1/10 1/10 
satisfies
9/10 9/10

M2 w(2) = v (2) and M2 µ(2) = ν (2) .
Subpart (a)(2) (D = 3): Direct trace and determinant checks on (18) verify ρ, σ ≻ 0, Tr ρ =
1
7
1
11
Tr σ = 1, characteristic polynomials (µ − 25
)(µ − 25
) and (ν − 10
)(ν − 25
) on the top-left 2 × 2
1 4
9 16
blocks, and weights w = ( 5 , 5 , 0) and v = ( 25 , 25 , 0). Partial fractions give gρ (λ) − gσ (λ) =
66875λ2 +7150λ+1079
5(10λ+1)(25λ+1)(25λ+7)(25λ+11) > 0 on [0, ∞). With T = diag(1, 0),


∆T = σ − (1 ⊕ T )ρ(1 ⊕ T )† =

107
 1250
42
 625

0

42
625
84
625

0



0

0  ≻ 0,

23
50

107 84
42 2
546
†
since 1250
· 625 −( 625
) = 78125
> 0 and Tr(∆T ) = 17
Writing ω = ∆T / Tr(∆T ) =
25 = Tr[(I2 −T T )R].
P3
√
ωa |χa ⟩⟨χa |, the 4 Kraus operators K0 = diag(1, 1, 0) and Ka = ωa |χa ⟩⟨e2 | (a = 1, 2, 3) satisfy
Pa=1
†
3
i=0 Ki Ki = I3 , Λ(f1 ) = f1 , and Λ(ρ) = σ. For (19), every entry is nonnegative, column sums
4 16
1
7
1
28
27 23 ⊤
1 11 23 ⊤
equal 1, M w = ( 15 + 25
, 25 , 0)⊤ = v, and M µ = ( 25
+ 125
+ 250
, 125
+ 125
, 50 ) = ( 10
, 25 , 50 ) = ν
23
17
(equivalently, the upper relative Lorenz curves obey L(v,ν) (0) = 50 < 25 = L(w,µ) (0) and L(v,ν) ( 16
25 ) =
9
113
16
9 7
1
81
10 < 125 = L(w,µ) ( 25 )). Yet at t = 7/25, Bσ (7/25) = 25 ( 25 − 10 ) = 1250 while Bρ (7/25) =
1 7
1
60
5 ( 25 − 25 ) = 1250 .
Part (b). (i) Let K0 := 1 ⊕ T and let {L1 , . . . , Ls } (s = rank(J(Φ))) be a minimal Kraus
representation of Φ extended by zero on |f1 ⟩ (so Li |f1 ⟩ = 0 for all i). Because K0 |f1 ⟩ = |f1 ⟩ ̸= 0
while Li |f1 ⟩ = 0, K0 ∈
/ span{L1 , . . . , Ls }, hence KrausRank(Λ) = 1 + rank(J(Φ)). For the measureand-prepare ansatz (4), its Choi matrix is J(ΦM&P ) = (ID−1 − T † T )⊤ ⊗ ω, whose rank is rT · rank(ω).
When rT = 0, Φ = 0 and the Kraus rank is 1. When rT ≥ 1 and ∆T ̸= 0, ω = ∆T / Tr(∆T ) has

12


rank(ω) = r∆ ; when ∆T = 0, rank(ω) is minimized at 1 via any pure state ω = |χ⟩⟨χ|, yielding
1 + rT max(1, r∆ ). For r∆ ≤ 1, 1 + rT ≤ D, saving (1 + D(D − 1)) − D = (D − 1)2 .
Now suppose r∆ = 1 (∆T = c|χ⟩⟨χ|, c > 0) and R ≻ 0 on CD−1 . For any CP completion
P
P
Φ(Z) = si=1 Li ZL†i with Φ(R) = c|χ⟩⟨χ| and si=1 L†i Li = ID−1 − T † T , positivity of Li RL†i implies
im(Li RL†i ) ⊆ C|χ⟩, and since R ≻ 0, im(Li ) = im(Li RL†i ) ⊆ C|χ⟩, so rank(Li ) ≤ 1 for every i.
P
P
Therefore rT = rank( si=1 L†i Li ) ≤ si=1 rank(L†i Li ) ≤ s, giving KrausRank(Λ) = 1 + s ≥ 1 + rT .
Ps
†
(ii) For any general CP completion Φ(Z) =
i=1 Li ZLi with rT ≥ 1 and rank(R) ≥ 1,
Ps
P
trace preservation i=1 L†i Li = ID−1 − T † T =
̸ 0 forces s ≥ 1, and ∆T = si=1 Li RL†i forces
P
r∆ ≤ si=1 rank(Li RL†i ) ≤ s · rank(R), proving the lower bound in (20); the upper bound is achieved
by (4). For the two D = 3 counterexamples with T = 0 (K0 = |f1 ⟩⟨f1 |, rT = 2):
• On ρ = σ = 12 f1 ⊕ 14 I2 (r∆ = 2, 1 + rT r∆ = 5), Φ(Z) = 0 ⊕ Z uses the single Kraus operator
L1 = 0 ⊕ I2 , satisfying K0† K0 + L†1 L1 = I3 , Λ(f1 ) = f1 , Λ(ρ) = σ, and Kraus rank 2 =
1 + max(1, ⌈2/2⌉) < 5.
• On ρ = I3 /3 → σ = diag( 12 , 41 , 41 ) (r∆ = 3, 1 + rT r∆ = 7), the 3-Kraus normal-form channel
K0 = |f1 ⟩⟨f1 |,

√
1
3
K1 = |f1 ⟩⟨e1 | +
|e2 ⟩⟨e2 |,
2
2

√
1
3
K2 = |f1 ⟩⟨e2 | +
|e1 ⟩⟨e1 |
2
2

satisfies 2i=0 Ki† Ki = I3 , Λ(f1 ) = f1 , and Λ(I3 /3) = 13 (1 + 14 + 14 )f1 + 14 |e1 ⟩⟨e1 | + 14 |e2 ⟩⟨e2 | = σ,
attaining Kraus rank 3 = 1 + max(1, ⌈3/2⌉) < 7.
P


Part (c). The block form of σα is (1 − α)q + α, (1 − α)y, (1 − α)S , whence
cλ (σα ) = α + (1 − α)q − (1 − α)2 y † (1 − α)S + λID−1

−1

y = α + (1 − α) cλ/(1−α) (σ).

√

3 2
3
1
On Eq. (64), qα = 2+3α
For α ∈ [0, 1/2), sα > 10
+ qα −3/10
=
5 , yα = (1 − α) 10 , and sα = (1 − α) 5 . √
2
p
3+6α
(strictly
resolvent-interior),
so
Theorem
2(a)
gives
(2−3α)
2
≤
(1
+
6α)(5
−
6α),
equivalently
20
√

18α2 − 16α + 1 ≤ 0, with minimal root αmin = 8−18 46 ∈ (0, 1/2).

5

Formal Verification in Lean 4.36.0, Zero-Float Certificates, and
Trust Boundary

All computational artifacts for this v2 release are bundled directly inside the AIRR record
(https://airr.science/papers/ARR-2026-2T3GNZ9H5K8N2V4G/; v1 companion repository at
https://github.com/lluiseriksson/qst-resolvent-monotones-complete-convertibility)
and verified across three strictly separated tiers:
Tier A: Exact-Z/Q Zero-Float Verifier (src/verify_qst_exact.py): Audited by Python’s
ast module with AST_AUDIT = (0, 0, 0) (zero float/complex literals, zero float() or
complex() calls, and zero floating-point
√ or scientific imports), using exclusively exact int,
fractions.Fraction, and exact Q( 3) field arithmetic (for Counterexample 2 in Theorem 3(b)). Running python on src/verify_qst_exact.py emits 12/12 passing certificates
to data/verification_report.json with overall digest
report_sha256 = 0e3acfe23b7b6d0b506b5e6c2d3c354f817e5220536d144df1ffa7f6cb9cc1a6

and individual SHA-256 certificate digests printed verbatim in Table 2.
Tier B: Float64 NumPy/SciPy Cross-Validation (tests/test_qst_exact.py): Strictly separated from Tier A, the 22-test pytest suite cross-checks: (1) all 12 Tier-A exact certificates
and the Lean axiom audit; (2) 75/75 (100%) agreement between the scalar resolvent test
13


(a) Stieltjes vs. convex-decreasing order (Theorem 3(a))

(b) Kraus-rank hierarchy & general-CP separation (Theorem 3(b))

1 = 0.0400
+ 25

21 = 0.0168
+ 1250

de León Cor. 3 bound 1 + D(D − 1)

(D = 2, t = 12 )

7 )
(D = 3, t = 25

Boundary ceiling D (rΔ ≤ 1; saves (D − 1)2)

0.00

M&P ansatz on D = 3 (rΔ = 2, 3: ranks 5, 7)

80

General CP completions (D = 3: ranks 2, 3)

−0.05

Kraus rank

Convex-decreasing test gap Bσ(t) − Bρ(t)

0.05

−0.10
−0.15

Saving (D − 1)2 = 81
at D = 10

60

40

−0.20
−0.25
−0.30

0.0

D = 3 general CP beats M&P:
rank 2 < 5 & rank 3 < 7

20
1 at t = 1
D = 2 qubit pair (2-Kraus): peak + 25
2
21 at t = 7
D = 3 Eq. (18) pair (4-Kraus): peak + 1250
25

0.2

0.4

0.6

0.8

0

1.0

Threshold t ∈ [0, 1]

2

3

4

5

6

7

8

9

10

Hilbert-space dimension D

Figure 2: Spectral-measure order separation and Kraus-rank hierarchy (Theorem 3).
(a) Convex-decreasing test gap Bσ (t) − Bρ (t) for both the D = 2 rational 2-Kraus pair (17) (peak
+1/25 at t = 1/2) and the strictly interior D = 3 4-Kraus pair (18) (peak +21/1250 at t = 7/25),
showing that Stieltjes-kernel dominance separates from convex-decreasing dominance already in
D = 2 while classical eigenbasis dichotomy dominance holds on both. (b) Kraus-rank hierarchy
across D = 2, . . . , 10: de León’s Corollary 3 bound 1 + D(D − 1), the r∆ ≤ 1 boundary ceiling
D (saving (D − 1)2 ), and the two D = 3 general-CP counterexamples (2 < 5 and 3 < 7) refuting
minimality of 1 + rT r∆ when r∆ ≥ 2.
cλ (σ) ≥ cλ (ρ) and the trace-norm dichotomy test ∥σ − tf1 ∥1 ≤ ∥ρ − tf1 ∥1 across random
mixed-state pairs in D = 3, 4, 5; (3) the non-commuting D = 4 Sylvester simultaneouscongruence identity and non-vacuous dual witness inequality (11) to < 10−10 ; (4) all
15 Fig. 3 boundary points (ε ∈ {0, 0.03, 0.15, 0.70}) against direct 2 × 2 contraction optimization with measured maximum discrepancy 1.18 × 10−9 < 1.2 × 10−9 (logged in
data/numerical_benchmarks_summary.json); (5) explicit CPTP verification of the 4Kraus (18) channel and 3-Kraus Counterexample 2; and (6) finite-difference verification of
the C 0 slope jump x0 /(2r0 ) at ∆q = 0 vs. C 1 tangency at ∆q > 0.
Tier C: Standalone Zero-Import Lean 4.36.0 Formalization (lean/QstResolventComplete.
lean): Contains 40 non-trivial public theorems compiling cleanly under lean with flag
-DwarningAsError=true (0 errors, 0 warnings, Init prelude only). Auditing #print
axioms across all 40 theorems (logged verbatim in data/lean_axioms_audit.txt) confirms
0 sorry, 0 Classical.choice, 0 native_decide, and 0 custom axioms (every theorem
depends at most on [propext, Quot.sound]). Table 3 states the exact formal-vs.-analytic
trust boundary transparently.

6

Conclusion

We have established a completely self-contained, SDP-free characterization of deterministic convertibility in finite-dimensional quantum-state texture. Starting from a first-principles proof of the QST
normal form and contraction criterion (Proposition 1), Theorem 1 proves that the one-parameter
adapted-block scalar resolvent family cλ (ρ) = p − x† (R + λID−1 )−1 x completely decides ρ → σ in
every finite dimension D ≥ 2, with an explicit ≤ D − 1 finite-resolvent separating-witness inequality (7) and univariate degree-≤ 2D − 2 polynomial reduction. Theorem 2 solves arbitrary-dimension
rank-1-coherence reachability in closed form, resolving both the C 1 -tangency (∆q > 0) vs. C 0 -corner
(∆q = 0) geometry and the exact ε ∈ [0, 27/40] transition domain of de León’s Fig. 3 family. Finally,
Theorem 3 clarifies the exact measure-order separation between Stieltjes-kernel and convex-decreasing
dominance already in D = 2 qubits as well as strictly interior D = 3 qutrits (while verifying that
14


Table 2: All 12 AST-audited zero-float exact-Z/Q certificates emitted by src/verify_qst_exact.py
(data/verification_report.json; AST_AUDIT = (0, 0, 0); legacy identifier suffix eq9 denotes
the D = 3 pair (18)).
Certificate ID (verbatim in JSON)

Verified Content

Canonical SHA-256 Digest

Sherman–Morrison, con- 704f10dca28f4d23373d48d4dfc490613163d724557907d4188ab5af0be23e75
cavity
cert_02_theorem1_normal_form_and_dual_identity
D
=
3 CPTP & 7001d1aa87c01b4d8f0bdc2b406005c7e3534b677a9435c8e7f7a56ecabab6a8
bound (11)
1
cert_03_theorem2_c1_tangency_vs_c0_corner
C match & C 0 jump
cf09aecfc3d766dc8f657cbe8c6491f5f6af1e455a3589602af09f6b3b41f2af
cert_04_theorem2_texture_weight_contraction
r0 ̸= x0 strict t∗ < 1
bca5f6e8480cb40e6a7b379e2b47760ca67fc9905770a9d5c8b32cff45f27cc4
cert_05_theorem2_deleon_eq64_obstruction
Eq. (64) −3/50, 40 < 121 9d98474a089b9312ac71722386207de1223f634f948b7a4ab753aaf0a4a81eed
27
cert_06_theorem2_deleon_fig3_critical_domain
q ∗ (ε) ≤ 1 ⇐⇒ ε ≤ 40
8da12a974c6222d6e258e72fe0892472a033fa0321cfdf9ae291b95a8c83421b
1
cert_07_theorem3a_d2_qubit_2kraus_separation
D = 2 (17), 2-Kraus, + 25
85e1062fdd2ba0be330d57f7b36798131877af70a6f141c37b682e6a2399ddb2
cert_08_theorem3a_d3_eq9_separation_and_4kraus
D = 3 (18), 4-Kraus, 6bae706b91b071555cbb3e46a985d15701667321ab697e26167866a59c00db45
21
+ 1250
cert_09_theorem3a_d3_eq9_classical_dichotomy_dominance Stochastic M (19) & a027e94f6937d4a2f5e2a21dae0eee8daae7f3e7850da7b446e1f3fb4d947eb2
Lorenz
√
cert_10_theorem3b_kraus_mp_and_general_counterexamples (D − 1)2 & Q( 3) (2 < e9ab2484d14872e79c315553025573366999692d9cda43b5ebd289417d5723b9
5, 3 < 7)
cert_11_theorem3c_dilution_scaling_and_eq64_root
Scaling (21) & αmin db8a6e974a854dc4ea106721c9ce4f0955546b6a69fae8f2fefa234359c8751a
bracket
AST (0,0,0) + Lean 40 d961b87bb30e8ffa5294a689ace61696117c1223fa80c9e82fbac28ca4e993bf
cert_12_ast_and_lean_integrity
thms
cert_01_resolvent_monotone_properties

Table 3: Transparent Lean 4.36.0 vs. prose-analytic trust boundary.
Result / Component

Machine-Checked in Lean 4.36.0 (40
Thms) + Exact-Q

Proved in Prose (Sections 2–4)

Prop. 1 & Thm. 1

Monotonicity,
concavity,
sandwiching,
Sherman–Morrison, rank-1 contraction necessity, 2-mode Sylvester decoupling, witness
subtraction (11), uniform bound (9), degree
2D − 2, Stieltjes IBP core (Thms 1–12)
Texture-weight lower bound & t∗ attainment,
AM-GM square identity, Schur attainment,
C 1 value/slope match (∆q > 0), C 0 slope
jump (∆q = 0), qubit Case 1, Eq. (64)
−3/50 & rmax gap, Fig. 3 ε ≤ 27/40 domain (Thms 13–24)
D = 2 pair (17) 2-Kraus CPTP & +1/25 gap;
D = 3 pair (18) spectra, strict numerator
> 0, ∆T ≻ 0, +21/1250 gap; 3 × 3 stochastic
M & Lorenz vertices (Thms 25–34)
M&P ceiling D & (D − 1)2 saving, CE1
(2 < 5) & CE2 (3 < 7), general lower-bound
arithmetic, dilution scaling (21), Eq. (64)
quadratic & bracket (Thms 35–40)

Kraus unitary freedom, Choi compactness/convexity, hyperplane separation,
Slater strong duality, simultaneous congruence existence, δ → 0+ limit, Cauchy
interlacing
Minimization over λ ≥ 0 in continuous R, continuity at degenerate endpoint
(q, ε) = (1, 0)

Thm. 2 (Boundaries)

Thm. 3(a) (Orders)

Thm. 3(b)–(c)

Continuous integration-by-parts identity (16) on [0, 1]

General rank identity KrausRank(Λ) =
1 + rank(J(Φ)), unconditional optimality
on r∆ = 1, R ≻ 0, general rank subadditivity

classical eigenbasis dichotomy Blackwell dominance holds on both), establishes the exact two-part
Kraus-rank hierarchy separating the measure-and-prepare ansatz from general normal-form CP
completions, and provides the exact free-state dilution scaling law. Extending this resolvent-duality
framework to approximate conversion errors and catalytic multi-copy QST transformations remains
an attractive direction for future work.

References
[1] D. Blackwell. Equivalent comparisons of experiments. Annals of Mathematical Statistics,
24(2):265–272, 1953.
[2] F. Buscemi and G. Gour. Quantum relative Lorenz curves. Physical Review A, 95:012110, 2017.
[3] J. A. de León. Reachability and monotones in single-qubit quantum-state texture. arXiv preprint,
2026.

15


[4] J. A. de León. State convertibility in quantum-state texture from a general form of free operations,
2026.
[5] G. Gour, D. Jennings, F. Buscemi, R. Duan, and I. Marvian. Quantum majorization and a
complete set of entropic conditions for quantum thermodynamics. Nature Communications,
9:5352, 2018.
[6] R. A. Horn and C. R. Johnson. Matrix Analysis. Cambridge University Press, Cambridge, 2nd
edition, 2013.
[7] Z. Lin et al. Quantum-state texture of single-qubit states. Physical Review A, 2026. Single-qubit
QST convertibility characterization.
[8] K. Matsumoto. Reverse test and characterization of quantum relative entropy, 2010.
[9] F. Parisio. Quantum-state texture. Physical Review A, 109:022437, 2024.

16

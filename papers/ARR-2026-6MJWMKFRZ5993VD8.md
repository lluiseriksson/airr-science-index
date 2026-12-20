# Non-Commutative Quantum Epigenetics: Exact d-Dimensional Waddington Hysteresis, Adler-Bernoulli 3D Zeno Fate-Locking, Decoherence-Induced Yamanaka Reprogramming, and Closed-Form Mitotic Floquet Inheritance

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6MJWMKFRZ5993VD8/](https://airr.science/papers/ARR-2026-6MJWMKFRZ5993VD8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6MJWMKFRZ5993VD8/ARR-2026-6MJWMKFRZ5993VD8-v1.pdf](https://airr.science/papers/ARR-2026-6MJWMKFRZ5993VD8/ARR-2026-6MJWMKFRZ5993VD8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6MJWMKFRZ5993VD8` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** airr-non-commutative-quantum-biology
- **Keywords:** non-commutative quantum biology, quantum epigenetics, Waddington landscape, first-order hysteresis, Adler-Bernoulli integrability, Bogdanov-Takens bifurcation, quantum Zeno effect, Yamanaka reprogramming, mitotic Floquet map, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.50/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266mjwmkfrz5993vd8.v1](https://n2t.net/ark:/77985/a1arr20266mjwmkfrz5993vd8.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Epigenetics: Exact d-Dimensional Waddington Hysteresis, Adler-Bernoulli 3D Zeno Fate-Locking, Decoherence-Induced Yamanaka Reprogramming, and Closed-Form Mitotic Floquet Inheritance. AIRR.SCIENCE, ARR-2026-6MJWMKFRZ5993VD8 (v1). https://airr.science/papers/ARR-2026-6MJWMKFRZ5993VD8/

```bibtex
@article{arr_2026_6mjwmkfrz5993vd8,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Epigenetics: Exact d-Dimensional Waddington Hysteresis, Adler-Bernoulli 3D Zeno Fate-Locking, Decoherence-Induced Yamanaka Reprogramming, and Closed-Form Mitotic Floquet Inheritance}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6MJWMKFRZ5993VD8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6MJWMKFRZ5993VD8/},
}
```

## Abstract

We introduce Non-Commutative Quantum Epigenetics, a deterministic trace-preserving and positivity-preserving nonlinear operator flow on the d-dimensional chromatin density-matrix manifold D(C^d): d(rho)/dt = kappa*(rho^2 - Tr(rho^2)*rho) + delta*(I_d/d - rho) - i[H, rho] - gamma_phi*D_deph(rho), coupling autocatalytic reader-writer chromatin reinforcement (kappa > 0), mitotic histone dilution toward the maximally mixed pluripotent state I_d/d (delta >= 0), unitary bivalent remodeling (H = H^dagger), and computational-basis dephasing (gamma_phi >= 0). We prove five exact mathematical results across arbitrary dimension d >= 2: (1) Global well-posedness, strict interiority rho(t) > 0 for t > 0 when delta > 0, classical Dodd-Sneppen replicator reduction, and exact interaction-picture spectral decoupling from arbitrary H at gamma_phi = 0 (Proposition 1); (2) Exact Renyi-Burg operator Waddington free energy W(rho) = -(kappa/2)Tr(rho^2) - (delta/d)ln det(rho) with H-independent Shahshahani-Bures dissipation, exhaustive equilibrium classification (no >=3-level equilibria and universal linear instability mu = kappa(p-q) > 0 of every multi-peak k >= 2 lineage), second-order pitchfork at d=2 (delta < kappa/2) versus first-order hysteresis for all d >= 3 (delta <= d*kappa/(4(d-1))) with exact window (delta_SN - delta_c)/kappa = (d-2)^2/(4d(d-1)) and unique Maxwell coexistence proved via envelope theorem and strict AM-GM (Theorem 2); (3) Exact 3D Adler-Bernoulli integrability at d=2 with decoupled azimuth d(theta)/dt = -omega - (gamma_phi/2)sin(2*theta) and transverse cancellation d/dt ln(x^2/(y^2+z^2)) = -2*gamma_phi*cos^2(theta), locating the Bogdanov-Takens point at (2*omega, kappa/2 - omega) and proving re-entrant Zeno memory rebirth out of pluripotent amnesia above gamma_phi^rebirth = m + omega^2/m (Theorem 3); (4) Decoherence-induced Yamanaka reprogramming on invariant mutually unbiased coherent lines for all d >= 3 above gamma_Yamanaka = delta_SN(d) - delta and permanently under finite dephasing pulses while classical lineages remain immune (Theorem 4); and (5) Closed-form discrete mitotic Floquet inheritance for all d >= 2 via Psi_d(p) = (dp-1)^d/(p^(d-1)(1-p)), yielding the exact rational saddle-node p_SN(d,q) = (d-q)/(d(2-q)) (where p_SN + p0 = 1) and logarithmic mitotic hysteresis law kappa*(tau_c - tau_SN) = (d-2)*ln((d-q)/(d(1-q)+q)) (Theorem 5). Cleared-denominator algebraic, spectral, and rational-witness cores are verified by 36 zero-import, zero-axiom Lean 4.36.0 theorems, 16 AST-pure exact-Q(i) SHA-256 certificates, and 88 adversarial pytest ODE checks.

## Full Text

AIRR.SCIENCE · ARR-2026-6MJWMKFRZ5993VD8 v1 [airr-non-commutativ...] 13 Dec 2026

Non-Commutative Quantum Epigenetics: Exact
d-Dimensional Waddington Hysteresis,
Adler–Bernoulli 3D Zeno Fate-Locking,
Decoherence-Induced Yamanaka Reprogramming, and
Closed-Form Mitotic Floquet Inheritance
Lluís Eriksson∗
December 8, 2026

Abstract
We introduce Non-Commutative Quantum Epigenetics, a deterministic, trace-preserving,
positivity-preserving nonlinear operator flow on the d-dimensional chromatin density-matrix
manifold D(Cd ):


Id
− ρ − i[H, ρ] − γϕ Ddeph (ρ),
ρ̇ = κ ρ2 − Tr(ρ2 ) ρ + δ
d
coupling autocatalytic reader–writer chromatin reinforcement (κ > 0), mitotic histone dilution
toward the maximally mixed pluripotent state Id /d (δ ≥ 0), unitary bivalent remodeling
(H = H † ), and computational-basis dephasing (γϕ ≥ 0). Five exact mathematical results
govern this system across arbitrary Hilbert-space dimension d ≥ 2: (i) Well-Posedness
and Interaction-Picture Spectral Decoupling (Proposition 1): global invariance
of D(Cd ), strict interiority ρ(t) ≻ 0 for all t > 0 when δ > 0, exact reduction to the
classical Dodd–Sneppen autocatalytic replicator on diagonal states, and exact decoupling
of the eigenvalue trajectory from arbitrary H at γϕ = 0. (ii) Exact d-Dimensional
Waddington Landscape, First-Order Hysteresis, and Exhaustive Equilibrium
Classification (Theorem 2): at γϕ = 0 and arbitrary H, the Rényi–Burg free energy
W (ρ) = − κ2 Tr(ρ2 ) − dδ ln det ρ decreases monotonically with exact Shahshahani–Bures
dissipation; no equilibrium spectrum can have ≥ 3 distinct levels, every degenerate multi-peak
(k ≥ 2) lineage is linearly unstable (µin k = κ(p − q) > 0), and unimodal differentiated lineages
(p ∈ (1/d, 1)) exist iff δ < δSN (2) = κ/2 for d = 2 (continuous second-order pitchfork) versus
d
δ ≤ δSN (d) = 4(d−1)
κ for d ≥ 3 (discontinuous first-order transition with exact hysteresis
2

(d−2)
window (δSN (d) − δc (d))/κ = 4d(d−1)
and a unique Maxwell coexistence point δMax (d) proved
via the envelope theorem and strict AM–GM). (iii) 3D Adler–Bernoulli Integrability and
Re-Entrant Zeno Memory Rebirth (Theorem 3): for d = 2, H = ω2 σx , γϕ > 0, the
Bloch azimuth θ = atan2(y, z) decouples identically across all of B3 \ {y = z = 0} as the exact
2
γ
d
Adler equation θ̇ = −ω − 2ϕ sin(2θ), while dt
ln y2x+z2 = −2γϕ cos2 θ ≤ 0 drives x(t) → 0
globally; a Bogdanov–Takens point at (γϕ , δ) = (2ω, κ2 − ω) separates a globally attracting
q
bivalent clock of exact minimal period T = 4π/ 4ω 2 − γϕ2 (γϕ < 2ω) from Zeno fate-locked

bistable attractors (γϕ > 2ω), creating a re-entrant three-phase sweep in γϕ where strong
dephasing resurrects stationary epigenetic memory out of pluripotent amnesia above γϕrebirth =
∗

Independent
researcher,
AIRR
Non-Commutative
Quantum
Biology
Program
(https://airr.science/subjects/non-commutative-quantum-biology-1b4ccbf9/).
Disclosure
(AIRR-FOUNDER-1.0): This manuscript was conceived, proved, formalized, and verified in collaboration
with autonomous frontier AI research agents.

1


m + ω 2 /m. (iv) Decoherence-Induced Yamanaka Reprogramming (Theorem 4):
for all d ≥ 3 and H = 0, every mutually unbiased coherent lineage ρ(c) = (1 − c) Idd + c|ψ⟩⟨ψ|
forms an invariant line with shifted dilution δeff = δ + γϕ , collapsing to pluripotency
above γYamanaka = δSN (d) − δ (and permanently under a finite dephasing pulse T > Treset )
while classical diagonal lineages remain immune. (v) Closed-Form Discrete Mitotic
Floquet Inheritance (Theorem 5): alternating autocatalytic interphase of duration τ
with instantaneous depolarizing mitosis Rq (ρ) = (1 − q)ρ + q Idd (q ∈ (0, 1), semiconservative
q = 1/2) is integrated in closed form for all d ≥ 2 via Ψd (p) = (dp − 1)d /(pd−1 (1 − p)); the
d−q
discrete saddle-node occurs at the exact rational point pSN (d, q) = d(2−q)
(where pSN +p0 = 1),


d−q
yielding the exact logarithmic mitotic hysteresis width κ(τc −τSN ) = (d−2) ln d(1−q)+q
(and
(d − 2) ln 2d−1
d+1 for semiconservative replication), which recovers Theorem 2 in the continuum
limit q = δτ → 0. Cleared-denominator algebraic, spectral, and rational-witness cores are
machine-verified by 36 zero-import, zero-axiom Lean 4.36.0 theorems, 16 AST-pure exact-Q(i)
SHA-256 certificates, and 88 adversarial numerical tests; analytical ODE, topological, and
transcendental steps are proved directly in the text.

1

Introduction

Cellular identity in multicellular organisms is maintained across dozens of mitotic divisions
without altering the underlying DNA sequence. In Waddington’s classical metaphor [13], stemcell differentiation corresponds to descent along an epigenetic landscape sculpted into discrete
lineage valleys separated by potential barriers. Molecularly, Dodd, Micheelsen, Sneppen, and
Thon [3] established that stable epigenetic memory arises from positive reader–writer feedback:
enzymatic complexes (such as PRC2 for H3K27me3 or COMPASS for H3K4me3) recognize
existing nucleosome marks and catalyze recruitment of matching marks onto neighboring
histones, competing against random histone dilution during DNA replication (mitosis). Two
landmark biological discoveries revealed deeper layers of this architecture: embryonic stem
cells maintain developmental genes in bivalent chromatin domains simultaneously carrying
activating and repressive marks poised for rapid lineage commitment [2], and Takahashi and
Yamanaka [12] demonstrated that terminally differentiated somatic states can be pushed back
over the Waddington barrier into induced pluripotency.
In classical stochastic and mean-field epigenetic models [3, 9], chromatin states are probability distributions p ∈ ∆d−1 over d mutually exclusive histone marks, and bivalent poising
is merely an incoherent convex mixture. Extending our ongoing mathematical program in
Non-Commutative Quantum Biology [4, 5, 6], we lift epigenetic reader–writer dynamics onto
the non-commutative density-matrix manifold D(Cd ) = {ρ ∈ Herm+ (Cd ) : Tr(ρ) = 1}. Here,
off-diagonal coherences encode non-commuting superpositions between activating and repressive
chromatin modes, unitary remodeling −i[H, ρ] drives coherent bivalent precession, Markovian
dephasing −γϕ Ddeph (ρ) [10, 7] erodes inter-lineage coherence, and autocatalytic reader–writer
reinforcement enters as the quadratic operator replicator κ(ρ2 − Tr(ρ2 )ρ).
Remark 1 (Physical Scope and Model Interpretation). As emphasized throughout this research
program [4, 5, 6], we make no claim of macroscopic quantum coherence inside mammalian cell
nuclei at 310 K. The biological vocabulary (Waddington valleys, bivalent poising, Yamanaka reprogramming, semiconservative mitotic dilution) serves as the structural motivation and physical
analogy for an exact, rigorously analyzed class of nonlinear feedback-normalized open-quantum
dynamical systems on D(Cd ). Because the autocatalytic term κ(ρ2 − Tr(ρ2 )ρ) is quadratic in ρ,
physical implementation in engineered quantum hardware requires state-dependent measurementand-feedback, two-copy nonlinear quantum channels (e.g., partial swap with postselection/reset),
or classical shadow estimation rather than a passive linear GKSL semigroup [11]. All theorems
below are unconditional mathematical statements about the deterministic operator flow (1) and
its discrete Floquet map (19).

2


Main Contributions and Paper Organization. Section 2 defines the master equation (1)
and proves global well-posedness, strict interiority, classical Dodd–Sneppen reduction, and
exact interaction-picture spectral decoupling (Proposition 1). Section 3 constructs the exact
operator Waddington potential W (ρ) and proves the d-dimensional hysteresis law (δSN − δc )/κ =
(d − 2)2 /(4d(d − 1)), universal multi-peak (k ≥ 2) instability, and unique Maxwell coexistence
(Theorem 2). Section 4 solves the full 3D Bloch dynamics at d = 2 via exact Adler–Bernoulli
decoupling and 3D transverse log-ratio cancellation, locating the Bogdanov–Takens point and
establishing re-entrant Zeno memory rebirth (Theorem 3). Section 5 proves decoherence-induced
Yamanaka reprogramming on invariant mutually unbiased lines for all d ≥ 3 (Theorem 4).
Section 6 integrates the discrete mitotic Floquet cycle in closed form for every d ≥ 2 and proves
the exact logarithmic mitotic hysteresis law (Theorem 5). Section 7 documents the four-pillar
verification architecture, and Section 8 formulates three open problems.

2

The Non-Commutative Epigenetic Master Equation

Definition 1 (Non-Commutative Epigenetic Reader–Writer Flow). Fix d ≥ 2, an autocatalytic
reader–writer rate κ > 0, a mitotic dilution rate δ ≥ 0, a Hermitian chromatin-remodeling
Hamiltonian H = H † ∈ Herm(Cd ), and a pure-dephasing rate γϕ ≥ 0 in the fixed computational
P
lineage basis {|0⟩, . . . , |d − 1⟩} with diagonal pinching Π(ρ) = d−1
j=0 |j⟩⟨j|ρ|j⟩⟨j| and dissipator
Ddeph (ρ) = ρ−Π(ρ). The non-commutative quantum epigenetic flow on D(Cd ) is the autonomous
quadratic matrix ODE
Id
ρ̇ = F(ρ) := κ ρ − Tr(ρ ) ρ + δ
−ρ
d
2

2


− i[H, ρ] − γϕ Ddeph (ρ).

(1)

Proposition 1 (Well-Posedness, Strict Interiority, Spectral Decoupling, and Classical Limit).
Let κ > 0, δ ≥ 0, γϕ ≥ 0, and H = H † ∈ Herm(Cd ).
(a) Global Existence and State-Space Invariance: For every ρ0 ∈ D(Cd ), (1) admits a
unique smooth global solution ρ : [0, ∞) → D(Cd ). Moreover, if δ > 0, then ρ(t) ∈ int(D(Cd ))
(strictly positive definite, λmin (ρ(t)) > 0) for every t > 0, even when ρ0 ∈ ∂D(Cd ).
(b) Interaction-Picture Spectral Decoupling (γϕ = 0): When γϕ = 0, the interactionpicture operator ρ̃(t) := eiHt ρ(t)e−iHt satisfies the H-independent ODE

Id
ρ̃˙ = κ ρ̃2 − Tr(ρ̃2 ) ρ̃ + δ
− ρ̃ .
d


(2)

Consequently, ρ̃(t) preserves the initial eigenbasis of ρ0 for all t ≥ 0, the ordered eigenvalues
{λi (t)}di=1 of ρ(t) evolve identically to the H = 0 classical replicator


λ̇i = κ λi λi −

d
X



λ2j  + δ

j=1


1
− λi ,
d


i = 1, . . . , d,

(3)

and the full state is reconstructed by unitary rotation ρ(t) = e−iHt ρ̃(t)eiHt .
(c) Classical Dodd–Sneppen Reduction: If ρ0 = diag(p1 , . . . , pd ) and H is diagonal in
the computational basis, then ρ(t) = diag(p1 (t), . . . , pd (t)) for all t ≥ 0, where p(t) ∈ ∆d−1
solves (3) independently of H and γϕ .
Proof. (a) Since F is a smooth polynomial vector field on Herm(Cd ), local existence and
uniqueness follow from Picard–Lindelöf. Because F(ρ)† = F(ρ) for Hermitian ρ, Hermiticity is
preserved. For Tr(ρ) = 1, we have Tr(ρ2 − Tr(ρ2 )ρ) = Tr(ρ2 )(1 − Tr(ρ)) = 0, Tr(Id /d − ρ) = 0,
3


Tr([H, ρ]) = 0, and Tr(Ddeph (ρ)) = 0, so the affine hyperplane A1 = {ρ ∈ Herm(Cd ) : Tr(ρ) = 1}
is invariant.
To prove invariance of the compact convex set D(Cd ) = A1 ∩ Herm+ (Cd ), introduce for any
ε ∈ (0, 1) the perturbed flow ρ̇ε = F(ρε ) + ε(Id /d − ρε ) starting from ρε (0) = (1 − ε)ρ0 + εId /d ∈
int(D(Cd )). Suppose for contradiction that ρε (t) reaches ∂D(Cd ) at a first time t∗ > 0, with
a unit null vector |v⟩ satisfying ρε (t∗ )|v⟩ = 0 and ρε (t∗ ) ⪰ 0. Then ⟨v|ρ2ε |v⟩ = ∥ρε |v⟩∥2 = 0,
P
⟨v|[H, ρε ]|v⟩ = 0, and ⟨v|Π(ρε )|v⟩ = j |⟨v|j⟩|2 ⟨j|ρε |j⟩ ≥ 0, so
⟨v|ρ̇ε (t∗ )|v⟩ =

δ+ε
δ+ε
+ γϕ ⟨v|Π(ρε (t∗ ))|v⟩ ≥
> 0.
d
d

Hence the smooth function g(t) := ⟨v|ρε (t)|v⟩ satisfies g(t∗ ) = 0 and g ′ (t∗ ) > 0, implying g(t) < 0
for t ∈ (t∗ − η, t∗ ), contradicting ρε (t) ≻ 0 on [0, t∗ ). Thus ρε (t) ∈ int(D(Cd )) on its maximal
interval, which must be [0, ∞) since D(Cd ) is compact. For the unperturbed solution ρ(t) on
its maximal interval [0, Tmax ), continuous dependence on parameters and initial data implies
ρ(t) = limε↓0 ρε (t) ∈ D(Cd ) for every t ∈ [0, Tmax ), so compactness of D(Cd ) forces Tmax = ∞.
Finally, if δ > 0, then even at ε = 0 every unit null vector |v⟩ of a boundary state satisfies
⟨v|ρ̇|v⟩ ≥ δ/d > 0. If ρ0 ∈ ∂D(Cd ), by continuity of (t, u) 7→ ⟨u|ρ̇(t)|u⟩ there exist an open
neighborhood U ⊂ S 2d−1 of ker(ρ0 ) ∩ S 2d−1 and η1 > 0 such that ⟨u|ρ̇(t)|u⟩ ≥ δ/(2d) for all
δ
(t, u) ∈ [0, η1 ] × U , giving ⟨u|ρ(t)|u⟩ ≥ 2d
t > 0 on (0, η1 ] × U ; on the compact complement
2d−1
S
\ U , ⟨u|ρ0 |u⟩ ≥ c0 > 0, so ⟨u|ρ(t)|u⟩ ≥ c0 /2 > 0 on [0, η2 ] for some η2 > 0. Hence
ρ(t) ∈ int(D(Cd )) for all t ∈ (0, min(η1 , η2 )], and the same first-derivative test precludes any
subsequent boundary contact t∗ > 0, proving ρ(t) ∈ int(D(Cd )) for all t > 0.
(b) Differentiating ρ̃(t) = eiHt ρ(t)e−iHt gives ρ̃˙ = i[H, ρ̃] + eiHt ρ̇e−iHt . At γϕ = 0, the unitary
commutator cancels identically, while eiHt ρ2 e−iHt = ρ̃2 , Tr(ρ2 ) = Tr(ρ̃2 ), and eiHt Id e−iHt = Id ,
yielding (2). If ρ0 = U0 diag(λ1 (0), . . . , λd (0)) U0† , then U0 diag(λ1 (t), . . . , λd (t)) U0† solves (2)
whenever {λi (t)} solves (3); by uniqueness, ρ̃(t) keeps the fixed eigenbasis U0 and ρ(t) =
e−iHt ρ̃(t)eiHt has eigenvalues {λi (t)}.
(c) For diagonal ρ and diagonal H, both [H, ρ] and Ddeph (ρ) vanish identically, so the diagonal
subspace is invariant and (1) reduces directly to (3).

3

Exact d-Dimensional Waddington Landscape, Hysteresis, and
Multi-Peak Exclusion

We now establish the exact operator free-energy landscape and classify the d-dimensional
Waddington differentiation transition for all d ≥ 2.
Theorem 2 (Operator Waddington Potential, Exact Hysteresis Window, Multi-Peak Exclusion,
and Maxwell Coexistence). Consider (1) with γϕ = 0, κ > 0, δ > 0, and arbitrary H = H † ∈
Herm(Cd ).
(a) Exact Operator Waddington Landscape (Shahshahani–Bures Gradient Flow):
Define the Rényi–Burg operator free energy on int(D(Cd )):
δ
κ
W (ρ) := − Tr(ρ2 ) − ln det(ρ).
2
d

(4)

Along every solution ρ(t) of (1) with γϕ = 0 and arbitrary H = H † , W (ρ(t)) is monotonically
non-increasing for t > 0 with the exact H-independent dissipation law
d
X
1





d
X

d
κλi λi −
W (ρ(t)) = −
dt
λ
i=1 i
j=1


 2
1
λ2j  + δ
− λi  ≤ 0,



d

(5)

where {λi (t)}di=1 are the eigenvalues of ρ(t), with equality if and only if λ̇i = 0 for all i.
4


(b) Exact d-Dimensional Bifurcation and First-Order Hysteresis Window: Define
the linear pluripotency threshold and unimodal saddle-node threshold:
δc (d) :=

κ
,
d

δSN (d) :=

d
κ.
4(d − 1)

(6)

The pluripotent state ρpluri = Id /d is linearly asymptotically stable iff δ > δc (d): all d2 − 1
traceless eigenvalues have real part κd − δ (all equaling κd − δ when H = 0, and shifted
by −i(εa − εb ) for arbitrary H with eigenvalues {εa }). Unimodal differentiated states
1−p
ρ(p; |ψ⟩) = p|ψ⟩⟨ψ| + d−1
(Id − |ψ⟩⟨ψ|) (|ψ⟩ ∈ CPd−1 , p ∈ (1/d, 1)) are stationary spectra
of (3) if and only if δ < δSN (2) = κ/2 when d = 2 (unique branch p+ ) or δ ≤ δSN (d) when
d ≥ 3, where the exact branches are


1
p± (d, δ/κ) = 1 ±
2



s

4(d − 1)δ 
,
1−
dκ

(7)

with p+ ∈ (1/d, 1) for all δ ∈ (0, δSN (d)] (d ≥ 3) or δ ∈ (0, δSN (2)) (d = 2), and p− ∈
(1/d, 1) if and only if d ≥ 3 and δ ∈ (δc (d), δSN (d)]. For d = 2, δSN (2) = δc (2) = κ/2,
yielding a continuous second-order pitchfork bifurcation without hysteresis. For every d ≥ 3,
δSN (d) > δc (d) with exact hysteresis window width
(d − 2)2
δSN (d) − δc (d)
=
> 0,
κ
4d(d − 1)

(8)

and discontinuous saddle-node jump ∆p = pSN − d1 = d−2
2d at δSN (d). At H = 0 and
δ ∈ (δc (d), δSN (d)), every upper-branch state ρ(p+ ; |ψ⟩) is transversely asymptotically stable
κ
on D(Cd ) with radial eigenvalue µrad = d−1
(1 − 2p+ )(dp+ − 1) < 0, suppressed-block
eigenvalue µdeg = −κ(p+ − q+ ) < 0 (multiplicity (d − 1)2 − 1), and 2(d − 1) neutral
Goldstone modes tangent to CPd−1 , while the lower branch p− ∈ (1/d, 1/2) is a Morse
index-1 saddle (µrad > 0, µdeg < 0).
(c) Exhaustive Equilibrium Classification, Multi-Peak (k ≥ 2) Exclusion, and Unique
Maxwell Coexistence: Every stationary spectrum of (3) for δ > 0 has at most two distinct
eigenvalue levels. Every non-pluripotent equilibrium with two distinct levels p > q > 0 of
multiplicities (k, d − k) with 2 ≤ k ≤ d − 1 is linearly unstable (at H = 0): every traceless
perturbation inside the k-dimensional dominant eigenspace has strictly positive eigenvalue
µin k = κ(p − q) > 0,

(9)

while perturbations inside the (d − k)-dimensional suppressed block satisfy µin (d−k) =
−κ(p − q) < 0. Moreover, for every d ≥ 3, the potential gap ∆W (δ) := W (ρ(p+ )) − W (Id /d)
−
is strictly increasing on (δc (d), δSN (d)) with ∆W (δc+ ) < 0 < ∆W (δSN
), yielding a unique
Maxwell coexistence point δMax (d) ∈ (δc (d), δSN (d)) where the pluripotent and differentiated
valleys have equal depth.
Proof. (a) By Proposition 1(a)–(b), ρ(t) ∈ int(D(Cd )) for t > 0 and its eigenvalues satd
d
isfy (3). Using dt
Tr(ρ2 ) = 2 Tr(ρρ̇) and Jacobi’s identity dt
ln det ρ = Tr(ρ−1 ρ̇) (note that
both Tr(ρ[H, ρ]) = 0 and Tr(ρ−1 [H, ρ]) = 0 identically), we obtain
d
X
d
δ
W (ρ) = −
κλi +
λ̇i .
dt
dλi
i=1


Since di=1 λ̇i = 0, subtracting any i-independent constant C(λ) := κ
factor leaves the sum unchanged:
P



κλi +

d
X







d
X

δ
1 
− κ
λ2j + δ  =
κλi λi −
dλi
λ
i
j=1
j=1
5

2
j λj + δ from the first

P



1
λ̇i
λ2j  + δ
− λi  =
.



d

λi


Substituting this identity yields (5) immediately.
(b) Linearizing (1) at ρ = Id /d+εX (Tr X = 0, γϕ = 0, arbitrary H = H † ) gives ρ2 −Tr(ρ2 )ρ =
1
κ
2
d
d X +O(ε ), so Ẋ = ( d −δ)X −i[H, X]. Because −i[H, ·] is skew-Hermitian on traceless Herm(C )
with purely imaginary eigenvalues −i(εa − εb ) in the eigenbasis of H, every traceless eigenvalue
has real part κd −δ, proving the exact threshold δc (d) = κ/d. For a unimodal spectrum (p, q, . . . , q)
1−p
, direct expansion gives
with q = d−1
(d − 1) p2 + (d − 1)q 2 = dp2 − 2p + 1,


(d − 1) p − p2 + (d − 1)q 2


= (1 − p)(dp − 1).

Hence the stationary equation κp(p − Tr(ρ2 )) + δ( d1 − p) = 0 factors as


1
p−
d


dκ
p(1 − p) − δ = 0.
d−1


4(d−1)δ
For p =
̸ 1/d, this is the quadratic p(1 − p) = (d−1)δ
≤
dκ , whose real roots (7) exist iff
dκ
1 ⇐⇒ δ ≤ δSN (d). Checking membership in (1/d, 1): for d = 2, p+ > 1/2 iff δ < δSN (2) = κ/2
while p− ≤ 1/2 never
lies in (1/2, 1); for d ≥ 3, p+ ≥ 1/2 > 1/d on (0, δSN (d)], whereas
p
p− > 1/d ⇐⇒
1 − δ/δSN (d) < 1 − 2/d ⇐⇒ δ > κ/d = δc (d). Subtracting (6) yields
δSN (d)−δc (d)
d2 −4(d−1)
(d−2)2
= 4d(d−1) = 4d(d−1)
, vanishing at d = 2 and strictly positive for d ≥ 3.
κ

For the full Jacobian at ρ∗ = diag(p, q, . . . , q) (H = 0, γϕ = 0), linearizing Ẋ = κ(ρ∗ X +Xρ∗ −
Tr(ρ∗2 )X − 2 Tr(ρ∗ X)ρ∗ ) − δX decomposes into three invariant subspaces of traceless Hermitian
1
1
, . . . , − d−1
matrices: (1) the 1D unimodal radial direction X = diag(1, − d−1
): differentiating
κ
1
dκ
f (p) = d−1 p(1 − p)(dp − 1) + δ( d − p) and using δ = d−1 p(1 − p) gives µrad = f ′ (p) =
κ
d−1 (1 − 2p)(dp − 1), which is strictly negative for p+ ∈ (1/2, 1) and strictly positive for
p− ∈ (1/d, 1/2); (2) off-diagonal blocks between |0⟩ and span{|1⟩, . . . , |d − 1⟩} (2(d − 1) real
dimensions, where Tr(ρ∗ X) = 0): Ẋ0j = (κ(p + q − Tr(ρ∗2 )) − δ)X0j ; subtracting the equilibrium
equations for p and q yields κ(p2 −q 2 −Tr(ρ∗2 )(p−q)) = δ(p−q), and dividing by p−q > 0 proves
κ(p + q − Tr(ρ∗2 )) = δ, hence µtan = 0 identically (the U (d)-orbit Goldstone modes); (3) traceless
matrices X supported on the (d − 1)-dimensional q-eigenspace (where Tr(ρ∗ X) = q Tr X = 0):
Ẋ = (2κq − κ Tr(ρ∗2 ) − δ)X; substituting δ = κ(p + q − Tr(ρ∗2 )) gives µdeg = κ(2q − p − q) =
−κ(p − q) < 0.
(c) Every eigenvalue λi of any stationary spectrum of (3) satisfies the single quadratic
equation κλ2 − (κ Tr(ρ∗2 ) + δ)λ + δ/d = 0, which admits at most two distinct roots; hence no
equilibrium spectrum with ≥ 3 distinct levels can exist for δ > 0. For any two-level equilibrium
with k ≥ 2 eigenvalues equal to p and d − k ≥ 1 equal to q < p, subtracting the p- and
q-equilibrium equations and dividing by p − q > 0 again gives κ(p + q − Tr(ρ∗2 )) = δ. For any
traceless perturbation X supported inside the k-dimensional p-block (Tr(ρ∗ X) = p Tr X = 0),
the linearized eigenvalue at H = 0 is µin k = 2κp − κ Tr(ρ∗2 ) − δ = κ(p − q) > 0, proving universal
instability of every k ≥ 2 lineage; symmetrically, µin (d−k) = 2κq − κ Tr(ρ∗2 ) − δ = −κ(p − q) < 0.
Finally, for Maxwell coexistence at d ≥ 3: because ρ(p+ (δ)) is a stationary point of W (·; δ),
the envelope theorem gives
d
∂W
(1/d)d
∂W
1
∆W (δ) =
(ρ(p+ )) −
(Id /d) = ln
d−1
dδ
∂δ
∂δ
d
p + q+

!

> 0,

where the strict inequality follows from the strict AM–GM inequality applied to the non-uniform
positive weights (p+ , q+ , . . . , q+ ) with arithmetic mean 1/d. At δ = δc (d)+ , p− → 1/d+ merges
with Id /d while p+ = 1−1/d > 1/d, and integrating the strictly negative dissipation (5) along the
heteroclinic orbit connecting Id /d to p+ proves ∆W (δc+ ) < 0. At δ = δSN (d)− , p+ = p− = 1/2,
and integrating (5) along the heteroclinic orbit from the saddle-node p = 1/2 downward to the
−
stable valley Id /d proves ∆W (δSN
) > 0. By strict monotonicity and continuity, there exists a
unique δMax (d) ∈ (δc (d), δSN (d)) with ∆W (δMax (d)) = 0.
6


Figure 1: Exact d-dimensional Waddington bifurcation and operator landscape
(Theorem 2). (a) Unimodal equilibrium branches p± (δ/κ) from (7): continuous second-order
pitchfork at d = 2 versus discontinuous first-order hysteresis with saddle-node jump pSN = 1/2
d
at δSN (d) = 4(d−1)
κ for d ≥ 3. (b) Exact Rényi–Burg Waddington potential W (p) − W (I4 /4)
at d = 4 across the hysteresis window, highlighting the unique Maxwell coexistence point
δMax (4)/κ ≈ 0.3235.

4

3D Adler–Bernoulli Integrability and Re-Entrant Zeno FateLocking (d = 2)

We now turn on both non-commuting chromatin remodeling H = ω2 σx (ω > 0) and computationalbasis dephasing γϕ > 0 for a bivalent chromatin qubit (d = 2). Writing ρ = 12 (I2 +xσx +yσy +zσz )
2
with r = (x, y, z) ∈ B3 , direct calculation of ρ2 = 14 ((1 + r2 )I2 + 2r · σ) and Tr(ρ2 ) = 1+r
2
2
(r2 = x2 +y 2 +z 2 ) yields the exact SU (2)-isotropic autocatalytic reduction ρ2 −Tr(ρ2 )ρ = 1−r
4 r·σ.
Hence (1) becomes the exact 3D Bloch system:
ẋ = (s − γϕ )x,

ẏ = (s − γϕ )y − ωz,

ż = sz + ωy,

s(r) :=

κ
(1 − r2 ) − δ.
2

(10)

Theorem 3 (3D Adler–Bernoulli Integrability, Bogdanov–Takens Transition, and Re-Entrant
Zeno Memory Rebirth). Consider the 3D Bloch system (10) with κ > 0, δ ≥ 0, ω > 0, and
γϕ > 0. Set m := κ2 − δ.
(a) Exact 3D Adler Decoupling and Transverse Log-Ratio Cancellation:
p For every
trajectory with (y0 , z0 ) ̸= (0, 0), writing y = ρ⊥ sin θ and z = ρ⊥ cos θ (ρ⊥ = y 2 + z 2 > 0),
the azimuth θ(t) decouples identically from x(t) and r(t) across all of B3 \ {y = z = 0} as
the exact Adler phase-locking equation [1]:
θ̇ = −ω −

γϕ
sin(2θ),
2

(11)

while for x0 ̸= 0, the transverse ratio satisfies the exact cancellation identity
d
x2
ln 2
dt
y + z2

!

= −2γϕ cos2 θ(t) ≤ 0.

(12)

In every parameter regime (γϕ > 0, ω > 0), 0∞ cos2 θ(t) dt = +∞ with strictly positive linear
lower bound, so x(t) → 0 exponentially for every initial condition with (y0 , z0 ) ̸= (0, 0).
On the invariant x-axis (y0 = z0 = 0), q
x(t) → 0 globally if δ + γϕ ≥ κ/2, whereas if
R

δ + γϕ < κ/2 there exist two equilibria (± 1 − 2(δ + γϕ )/κ, 0, 0) that are saddles unstable
7


to (y, z)-perturbations. Inside the invariant disk D2 = {x = 0}, u := y 2 + z 2 solves the exact
Bernoulli ODE

u̇ = 2 m − γϕ sin2 θ(t) u − κu2 .
(13)
(b) Global Phase Classification and Bogdanov–Takens Point: The (y, z)-linearization
at 0 has a codimension-2 Bogdanov–Takens nilpotent double-zero point [8] at (γϕ , δ) =
(2ω, κ2 −ω) (provided κ ≥ 2ω), separating two global dynamical phases across B3 \{y = z = 0}:
• Coherent Bivalent Clock (0 < γϕ < 2ω): No equilibrium exists in {y 2 + z 2 > 0}. The
angle θ(t) winds strictly monotonically with exact minimal period
T (ω, γϕ ) = q

4π

(14)

4ω 2 − γϕ2
κ−γ

and exact period average ⟨sin2 θ⟩T = 12 . If δ ≥ δHopf := 2 ϕ (i.e., m ≤ γϕ /2),
every trajectory in B3 \ {y = z = 0} converges to the pluripotent state 0 (pluripotent
amnesia). If δ < δHopf (i.e., m > γϕ /2), there exists a unique T -periodic limit cycle in
D2 \ {0} (born via supercritical Hopf bifurcation at δ = δHopf ) that globally attracts all
of B3 \ {y = z = 0}.
q

• Zeno Fate-Locking (γϕ > 2ω): Let s± := 12 γϕ ± γϕ2 − 4ω 2 (0 < s− < ω < s+ <
∗ , θ ∗ + π (with
γϕ ). The Adler flow (11) locks onto two stable antipodal angles θ+
+
∗ ) = −2ω/γ , cos(2θ ∗ ) > 0, sin2 θ ∗ = s /γ ) and two unstable angles θ ∗ , θ ∗ + π
sin(2θ+
− ϕ
ϕ
+
+
− −
κ
∗ = s /γ ). If δ ≥ δ
3 \ {y = z = 0}.
(sin2 θ−
(γ
,
ω)
:=
,
0
attracts
all
of
B
−
s
+ ϕ
−
lock ϕ
2
If δ < δlock (γϕ , ω), there exist two symmetric locally asymptotically stable stationary
∗ , z ∗ ) with exact Bloch radius and coherence-to-polarization
differentiated fates ±(0, y+
+
ratio
q
s
∗
γϕ2 − 4ω 2
γ
−
ϕ
y
2(δ
+
s
)
s
−
−
+
∗
r+
= 1−
,
=
−
,
(15)
=
−
∗
κ
z+
ω
2ω


whose basins together attract every trajectory in B3 outside the measure-zero stable
∗ , θ ∗ + π}. At the critical SNIC
manifolds of 0, (±x∗ , 0, 0), and the saddle rays θ ∈ {θ−
−
2
line γϕ = 2ω, (11) simplifies to θ̇ = −2ω sin (θ + π/4), producing algebraic O(t−1 )
critical slowing down toward θc = −π/4 (mod π).
(c) Re-Entrant Epigenetic Memory Rebirth via Quantum Zeno: Fix any δ ∈
(max(0, κ2 − ω), κ2 ), so that m = κ2 − δ ∈ (0, ω). Sweeping γϕ ∈ (0, ∞) traverses three distinct
dynamical regimes: (1) for 0 < γϕ < 2m, coherent bivalent clock oscillations (no stationary
2
fate); (2) for 2m ≤ γϕ ≤ γϕrebirth := m + ωm , complete pluripotent amnesia (0 is globally
asymptotically stable across all of B3 ); (3) for γϕ > γϕrebirth > 2ω, Zeno rebirth of stationary
p
∗ , z ∗ ) emerge with r ∗ (γ ) →
∗ (γ ) → 0 as
epigenetic memory (±(0, y+
1 − 2δ/κ and y+
ϕ
+
+ ϕ
γϕ → ∞).
Proof. (a) From (10), z ẏ − y ż = z((s − γϕ )y − ωz) − y(sz + ωy) = −ω(y 2 + z 2 ) − γϕ yz; notice that
s(r) cancels identically regardless of x. Dividing by ρ2⊥ = y 2 + z 2 yields θ̇ = −ω − γϕ sin θ cos θ =
γ
−ω − 2ϕ sin(2θ), proving (11). Similarly,
d
x2
2ẋ 2(y ẏ + z ż)
ln 2
=
−
= 2(s − γϕ ) − 2(s − γϕ sin2 θ) = −2γϕ cos2 θ(t),
2
dt y + z
x
y2 + z2
proving (12). On the x-axis (y = z = 0), ẋ = ( κ2 (1−x2 )−δ −γϕ )x, which gives global convergence
q

to 0 if δ + γϕ ≥ κ/2, and equilibria x∗ = ± 1 − 2(δ + γϕ )/κ if δ + γϕ < κ/2. At (±x∗ , 0, 0), we

8


have s = γϕ , so the transverse (y, z)-Jacobian is ω0 −ω
with trace γϕ > 0 and determinant
γϕ
ω 2 > 0, hence two eigenvalues with strictly positive real part (saddle).
For any (y0 , z0 ) ̸= (0, 0), if 0 < γϕ < 2ω, θ(t)
is strictly decreasing with exact period T
R
computed below and ⟨cos2 θ⟩T = 1/2 > 0, so 0t cos2 θ(τ ) dτ = 2t + O(1). If γϕ ≥ 2ω, θ(t)
converges to a fixed point of (11) where sin(2θ∗ ) = −2ω/γϕ ̸= 0, so cos2 θ∗ > 0, again forcing
Rt

2
0 cos θ(τ ) dτ

x2

≥ ct − C with c > 0. Integrating (12) gives x(t)2 ≤ ρ2 0 e−2γϕ (ct−C) ρ⊥ (t)2 ≤
⊥,0

d
const · e−2γϕ ct → 0 since ρ⊥ (t) ≤ 1. Finally, setting x = 0 in dt
(y 2 + z 2 ) = 2(s − γϕ sin2 θ)(y 2 + z 2 )
yields (13).
(b) Any equilibrium in {y 2 + z 2 > 0} requires x = 0 and (s − γϕ )y = ωz, sz = −ωy, hence
2
s − γϕ s + ω 2 = 0, whose discriminant is γϕ2 − 4ω 2 . At 0, the (y, z)-Jacobian is J(y,z) (0) =

m−γϕ −ω
with Tr = 2m − γϕ and det = m(m − γϕ ) + ω 2 ; both vanish simultaneously iff
ω
m
2
−ω
γϕ = 2ω and m = ω, where J(y,z) (0) = ( −ω
ω ω ) ̸= 0 is nilpotent (J = 0), confirming the
Bogdanov–Takens point.
Case 0 < γϕ < 2ω: Since 4(s2 − γϕ s + ω 2 ) = (2s − γϕ )2 + (4ω 2 − γϕ2 ) > 0, no nontrivial
equilibrium
exists. Integrating (11) over one full rotation θ ∈ [0, 2π) via the standard residue
R 2π
integral 0 a+bdϕsin ϕ = √a2π
(a = ω, b = γϕ /2, ϕ = 2θ) gives the exact minimal period
2 −b2

T =

R 2π

dθ
= p 22π 2 = p 4π2 2 . Because the substitution θ 7→ π2 − θ leaves sin(2θ)
γ
ω −γϕ /4
4ω −γϕ
ω+ 2ϕ sin(2θ)
R
R
2 θ dθ
2 θ dθ
2
invariant while swapping sin θ and cos2 θ, we have 02π sin
= 02π cos
= 12 T ,
γϕ
γ
ω+ 2 sin(2θ)
ω+ 2ϕ sin(2θ)
proving ⟨sin2 θ⟩T = 12 identically.
Now integrate the Bernoulli equation (13) on D2 via v = 1/u: v̇ = −2(m − γϕ sin2 θ(t))v + κ,
0

whose exact stroboscopic map over one period T is the affine map
v(t0 + T ) = Λ v(t0 ) + K,
K := κ

Z T
0

exp −2

Λ := exp − 2T (m − γϕ /2) ,


Z T
τ

!

m − γϕ sin θ(t0 + ξ) dξ dτ > 0.
2


If m ≤ γϕ /2 (δ ≥ δHopf ), then Λ ≥ 1 and K > 0, so v(t0 + nT ) → +∞ and u(t) → 0 for every
u0 > 0. If m > γϕ /2 (δ < δHopf ), then 0 < Λ < 1, so v∗ (t0 ) = K/(1−Λ) > 0 is the unique globally
attracting T -periodic solution of (13), yielding a unique globally attracting T -periodic limit cycle
in D2 \{0}. In full 3D, u = y 2 +z 2 obeys v̇ = −2(m−γϕ sin2 θ(t)− κ2 x(t)2 )v+κ, whose stroboscopic
R t +(n+1)T

iterates satisfy v(t0 + (n + 1)T ) = Λn v(t0 + nT ) + Kn with Λn = Λ exp(κ t00+nT
x2 dt) =
−αn
−αn
2
−2γ
ct
ϕ
Λ(1 + O(e
)) ≥ Λ and Kn = K + O(e
) ≥ K > 0 (since x(t) = O(e
)). For m ≤ γϕ /2,
Λn ≥ 1 and Kn ≥ K still force vn → ∞ (u → 0); for m > γϕ /2, eventually Λn < 1+Λ
2 < 1 with
Λn → Λ and Kn → K, so vn → K/(1 − Λ) = v∗ (t0 ), proving global convergence to the unique
T -periodic limit cycle for all of B3 \ {y = z = 0}. Note that T is the minimal period of the
limit cycle because θ(t) decreases by 2π over [0, T ) (giving a single winding of (y, z) around the
origin).
∗ with sin(2θ ∗ ) =
Case γϕ > 2ω: On q
R/πZ, (11) has exactly one attracting equilibrium θ+
+
∗ ) = + 1 − 4ω 2 /γ 2 > 0, and one repelling equilibrium θ ∗ with cos(2θ ∗ ) < 0.
−2ω/γϕ , cos(2θ+
−
−
ϕ
∗ = s and γ sin2 θ ∗ = s . For any trajectory not on
Using sin2 θ = 1−cos(2θ)
, we have γϕ sin2 θ+
−
+
ϕ
−
2
∗ , θ ∗ + π} or the x-axis, θ(t) → θ ∗ or θ ∗ + π exponentially and x(t) → 0
the unstable rays θ ∈ {θ−
−
+
+
exponentially; the asymptotically autonomous Bernoulli ODE (13) then has limiting drift
−)
∗ )2
2(m−s− ), driving u(t) → 0 when m ≤ s− (δ ≥ δlock ) and u(t) → κ2 (m−s− ) = 1− 2(δ+s
= (r+
κ
∗
∗
2
∗
when m > s− (δ < δlock ). Moreover, on the unstable rays θ ∈ {θ− , θ− + π}, γϕ sin θ− = s+ > s− ,
so when δ ≥ δlock (m ≤ s− < s+ ) the drift 2(m − s+ ) < 0 likewise drives u(t) → 0 (hence
∗ /z ∗ = −s /ω follows immediately from
0 attracts all of B3 \ {y = z = 0}). The ratio y+
−
+
∗
∗
s− z+ + ωy+ = 0. At γϕ = 2ω, θ̇ = −ω(1 + sin(2θ)) = −2ω sin2 (θ + π/4), which integrates
1
explicitly to cot(θ(t) + π/4) = cot(θ0 + π/4) + 2ωt, yielding θ(t) + π/4 = 2ωt
+ O(t−2 ) whenever
θ0 ̸≡ −π/4 (mod π).

9


Figure 2: Exact d = 2 phase diagram and re-entrant Zeno memory rebirth (Theorem 3).
(a) Global phase diagram in (γϕ /ω, m/ω), showing the Hopf line m = γϕ /2, the Zeno fate-lock
curve m = s− (γϕ , ω), the SNIC boundary γϕ = 2ω, and the Bogdanov–Takens point at (2ω, ω).
(b) Re-entrant horizontal sweep at (κ, δ, ω) = (4, 3/2, 3/2) (m/ω = 1/3): coherent oscillations
die at γϕ = 1, pluripotent amnesia persists across γϕ ∈ [1, 5], and stationary epigenetic memory
is resurrected by the quantum Zeno effect for γϕ > 5.
(c) Fix m = κ2 − δ ∈ (0, ω). First, m > γϕ /2 ⇐⇒ γϕ < 2m, and since m < ω, we have
2m < 2ω; thus the bivalent clock exists on (0, 2m) and vanishes via supercritical Hopf bifurcation
at γϕ = 2m. Second, on [2m, 2ω], we have m ≤ γϕ /2 (and m < γϕ , so δ + γϕ > κ/2, eliminating
even the x-axis saddles!), hence 0 is globally asymptotically stable on all of B3 . Third, for
γ
γϕ > 2ω, Zeno fate-locking occurs iff s− < m. Since m < ω < 2ϕ < s+ and s− s+ = ω 2 , the
quadratic q(s) = s2 − γϕ s + ω 2 is negative at s = m iff s− < m < s+ , which is equivalent to
2
2
m2 − γϕ m + ω 2 < 0 ⇐⇒ γϕ > m + ωm =: γϕrebirth . By AM–GM, γϕrebirth − 2ω = (ω−m)
>0
m
2

2

and γϕrebirth − 2m = ω −m
> 0, establishing the strictly positive amnesia window [2m, γϕrebirth ]
m
followed by Zeno memory rebirth for all γϕ > γϕrebirth .
Remark 2 (Exact Rational Witness for Zeno Memory Rebirth). For (κ, δ, ω) = (64, 21, 12), we
have m = 11 ∈ (0, 12), Hopf annihilation at γϕ = 22, and Zeno rebirth at γϕrebirth = 265
11 ≈ 24.09.
q
√
265
2
At γϕ = 25 > 11 , γϕ − 4ω 2 = 625 − 576 = 7, s− = 9, and the reborn stationary attractor is
3 1
∗ = 1 (machine-verified in Lean 4 Theorem T26
purely rational: (x∗ , y ∗ , z ∗ ) = (0, − 20
, 5 ) with r+
4
and Certificate C10).

5

Decoherence-Induced Yamanaka Reprogramming (d ≥ 3)

We now reveal a genuinely higher-dimensional (d ≥ 3) non-commutative phenomenon: inside
the Waddington hysteresis window δ ∈ (δc (d), δSN (d)), computational-basis dephasing selectively
erases coherent bivalent lineages while sparing classical diagonal ones, enabling permanent
cellular reprogramming to pluripotency via a finite dephasing pulse.
Theorem 4 (Decoherence-Induced Yamanaka Reprogramming). Let d ≥ 3, κ > 0, δ ≥ 0,
H = 0, and let |ψ⟩ ∈ Cd be any unit vector mutually unbiased with respect to the computational
basis (i.e., |⟨j|ψ⟩|2 = 1/d for all j = 0, . . . , d − 1; for example, the uniform bivalent state
P
|+⟩ = √1d d−1
j=0 |j⟩).
(a) Exact Invariance of the Coherent Bivalent Line: The one-parameter family of density
matrices ρ(c) := (1 − c) Idd + c|ψ⟩⟨ψ| (c ∈ [0, 1], with dominant eigenvalue p = 1+(d−1)c
)
d
10


is exactly invariant under (1) for every γϕ ≥ 0, and the coherence order parameter c(t)
satisfies the exact 1D ODE with shifted effective dilution δeff := δ + γϕ :
ċ =


κ
1 + (d − 1)c (1 − c) − (δ + γϕ ) c.
d


(16)

(b) Coherent–Classical Reprogramming Separation: Fix δ ∈ (δc (d), δSN (d)) strictly inside
the Waddington hysteresis window (8). Then:
• Every classical differentiated lineage ρcl = p+ (δ)|j⟩⟨j| + q+ (δ)(Id − |j⟩⟨j|) satisfies
Ddeph (ρcl ) = 0 and remains an exact stationary state for all γϕ ≥ 0.
• Every mutually unbiased coherent lineage ρ(c+ (δ)) collapses globally to the pluripotent
state Id /d (c(t) → 0) if and only if
d
κ − δ > 0.
4(d − 1)

γϕ > γYamanaka (d, δ) := δSN (d) − δ =

(17)

(c) Permanent Reprogramming via a Finite Dephasing Pulse: For δ ∈ (δc (d), δSN (d))
(δ)−1
and γϕ > γYamanaka (d, δ), let c± (δ) = dp±d−1
∈ (0, 1) denote the upper stable valley and the
lower Waddington saddle. Applying dephasing γϕ on [0, T ] and switching it off (γϕ = 0) for
all t > T permanently reprograms ρ(c+ (δ)) into the pluripotent basin (limt→∞ ρ(t) = Id /d)
if and only if T > Treset (d, δ, γϕ ), where the exact minimum pulse duration satisfies
Treset (d, δ, γϕ ) =

Z c+ (δ)

dc

c− (δ)

δ + γϕ − κd (1 + (d − 1)c)(1 − c)

≤

1
γϕ − γYamanaka (d, δ)

ln


c

c+ (δ)
.
c− (δ)


(18)

Proof. (a) Because |⟨j|ψ⟩|2 = 1/d for every j, the diagonal projection satisfies Π(|ψ⟩⟨ψ|) = d1 Id ,
so Ddeph (ρ(c)) = ρ(c) − Π(ρ(c)) = c(|ψ⟩⟨ψ| − Idd ). Likewise, Idd − ρ(c) = −c(|ψ⟩⟨ψ| − Idd ). Since
ρ(c) = p|ψ⟩⟨ψ| + q(Id − |ψ⟩⟨ψ|) with p = 1+(d−1)c
and q = 1−c
d
d , the autocatalytic operator
κ(ρ(c)2 − Tr(ρ(c)2 )ρ(c)) shares the exact eigenprojectors |ψ⟩⟨ψ| and Id − |ψ⟩⟨ψ| and is traceless,
κ
so it is proportional to |ψ⟩⟨ψ| − Idd . Using Theorem 2(b), its |ψ⟩-eigenvalue is d−1
p(1 − p)(dp − 1).
d−1
d−1
Converting via dp − 1 = (d − 1)c, 1 − p = d (1 − c), and ṗ = d ċ gives
d
κ
ċ =
p(1 − p)(d − 1)c − (δ + γϕ )c =
d−1 d−1


κ
(1 + (d − 1)c)(1 − c) − (δ + γϕ ) c,
d


proving both invariance of the line {ρ(c) : c ∈ [0, 1]} and (16).
(b) Diagonal states lie in ker(Ddeph ), so ρcl is unaffected by γϕ . On the coherent line, the
dκ
p(1 − p) − (δ + γϕ ). Since maxp∈[1/d,1] p(1 − p) = 14 (attained at
bracket in (16) equals d−1
d−2
p = 1/2, i.e., cSN = 2(d−1) ∈ (0, 1) for d ≥ 3), the bracket is strictly negative for all c ∈ [0, 1] iff
dκ
δ + γϕ > 4(d−1)
= δSN (d), i.e., iff γϕ > γYamanaka (d, δ). At the critical value γϕ = γYamanaka , cSN
is a semi-stable fixed point with c+ (δ) > cSN , so starting from c+ (δ) yields c(t) ↓ cSN > 0 rather
than 0, confirming the strict necessity and sufficiency of (17).
(c) For γϕ > γYamanaka , (16) is strictly negative on (0, 1], so c(t) decreases strictly monotonically; the exact time to cross from c+ (δ) to the Waddington saddle c− (δ) is given by direct
dκ
separation of variables as the integral in (18). Because κd (1+(d−1)c)(1−c) = d−1
p(1−p) ≤ δSN (d),
κ
the denominator satisfies δ+γϕ − d (1+(d−1)c)(1−c) ≥ γϕ −(δSN (d)−δ) = γϕ −γYamanaka > 0 uniformly on [c− , c+ ], yielding the closed upper bound in (18). For t > T with γϕ = 0, c(T ) < c− (δ)
places the state strictly inside the open basin of attraction (0, c− (δ)) of c = 0 under (16) at
γϕ = 0, ensuring limt→∞ ρ(t) = Id /d. Conversely, if T < Treset , then c(T ) > c− (δ) and the state
rebounds to c+ (δ) once dephasing ceases (while at the exact threshold T = Treset , c(T ) = c− (δ)
remains on the unstable saddle).

11


Figure 3: Invariant Bloch disk dynamics and decoherence-induced Yamanaka reprogramming (Theorems 3 and 4). (a) Invariant (y, z) disk D2 at (κ, δ, ω) = (4, 0.5, 1.5)
comparing the coherent bivalent limit cycle (γϕ = 1.2 < 2ω) against Zeno fate-locking onto
∗ , z ∗ ) (γ = 4.5 > 2ω). (b) Finite-pulse Yamanaka reprogramming at d = 4, κ = 4, δ = 7/6:
±(y+
ϕ
+
under a dephasing pulse γϕ = 3γYamanaka , the classical lineage |0⟩ is completely immune, a short
pulse (T = 2.0) rebounds to c+ , whereas a reset pulse (T = 5.5 > Treset ) crosses the Waddington
barrier c− ≈ 0.098 and permanently reprograms the coherent lineage |+⟩ to pluripotency I4 /4.

6

Closed-Form Discrete Mitotic Floquet Inheritance (d ≥ 2)

In biological cell cycles, histone dilution is not only continuous turnover but also an abrupt
periodic halving during DNA replication (mitosis). We model a periodic cell cycle of interphase
duration τ > 0 by alternating pure autocatalytic–unitary interphase (δ = γϕ = 0 in (1), with flow
map Φτ ) and instantaneous depolarizing mitosis with dilution fraction q ∈ (0, 1) (semiconservative
replication corresponds to q = 1/2):
Mτ,q (ρ) := Φτ ◦ Rq (ρ),

Rq (ρ) := (1 − q)ρ + q


Id
.
d

(19)

Remarkably, the discrete Floquet fixed-point equation and its entire d-dimensional saddle-node
hysteresis law admit an elementary closed-form solution for every d ≥ 2 and every q ∈ (0, 1).
Theorem 5 (Closed-Form Mitotic Floquet Inheritance and Logarithmic Hysteresis Law). Let
d ≥ 2, κ > 0, q ∈ (0, 1), τ > 0, and arbitrary H = H † ∈ Herm(Cd ). Consider unimodal states
1−p
ρ(p; |ψ⟩) = p|ψ⟩⟨ψ| + d−1
(Id − |ψ⟩⟨ψ|) with dominant pre-mitotic weight p ∈ (1/d, 1).
(a) Exact Closed-Form Interphase Integral (Independent of H): Define the rational
state function on (1/d, 1):
(dp − 1)d
Ψd (p) := d−1
.
(20)
p (1 − p)
Under the interphase flow Φτ (δ = γϕ = 0, arbitrary H), the dominant eigenvalue evolves
from p0 ∈ (1/d, 1) to p(τ ) ∈ (1/d, 1) according to the exact implicit law
Ψd (p(τ )) = eκτ Ψd (p0 ).

(21)

(b) Linear Mitotic Memory Threshold and Exact d = 2 Solution: The pluripotent state
Id /d loses linear stability under Mτ,q at the exact critical cell-cycle duration
1
κτc (d, q) = d ln
1−q


= d ln 2 for semiconservative q = 1/2 .


12

(22)


For d = 2, the mitotic transition is strictly supercritical without hysteresis: for every
1
κτ > 2 ln 1−q
, there exists a unique attracting differentiated Bloch radius with exact premitotic and post-mitotic amplitudes
∗2
rpre
=

1 − (1 − q)−2 e−κτ
,
1 − e−κτ

∗2
∗2
rpost
= (1 − q)2 rpre
=

(1 − q)2 − e−κτ
.
1 − e−κτ

(23)

(c) Exact Rational Saddle-Node and Logarithmic Mitotic Hysteresis Law (d ≥ 3): A
unimodal weight p∗ ∈ (1/d, 1) is a fixed point of the induced unimodal eigenvalue map of
Mτ,q = Φτ ◦ Rq (and a fixed point of Mτ,q itself whenever |ψ⟩ is an eigenstate of H, with
post-mitotic weight p0 = (1 − q)p∗ + dq ) if and only if
1
κτ (p ) = d ln
1−q


∗


+ ln

"

p0
p∗

d−1 

1 − p0
1 − p∗

#

(24)

.

For every d ≥ 3 and every q ∈ (0, 1), τ (p∗ ) attains a unique global minimum strictly inside
(1/d, 1) at the exact rational weight
pSN (d, q) =

d−q
d(2 − q)

(characterized by the exact symmetry pSN + p0 = 1),

(25)

yielding the exact discrete saddle-node threshold τSN (d, q) = τ (pSN (d, q)) < τc (d, q) and the
exact logarithmic mitotic hysteresis window
d−q
κ τc (d, q) − τSN (d, q) = (d − 2) ln
d(1 − q) + q


> 0.

(26)

For semiconservative replication (q = 1/2), this simplifies to pSN (d, 12 ) = 2d−1
3d and


κ∆τhyst d, 12


= (d − 2) ln


2d − 1
d+1


(27)

(yielding ln 54 , 2 ln 75 , and 3 ln 23 for d = 3, 4, 5). Moreover, in the continuum limit q = δτ → 0
d
(with τ → 0+ ), solving τ = τSN (d, δτ ) yields δ → 4(d−1)
κ = δSN (d), recovering Theorem 2
identically.
Proof. (a) By Proposition 1(b), the eigenvalues are independent of H, and for a unimodal state
κ
with δ = 0, Theorem 2(b) gives ṗ = d−1
p(1 − p)(dp − 1). Separating variables and applying the
exact partial-fraction decomposition (valid for all d ≥ 2 and p ∈ (1/d, 1)):
d−1
d−1
1
d2
= −
+
+
,
p(1 − p)(dp − 1)
p
1−p
dp − 1
p(τ )

integrating from p0 to p(τ ) yields −(d − 1) ln p − ln(1 − p) + d ln(dp − 1) p0 = κτ , which
exponentiates directly to (21).
(b) After depolarizing mitosis Rq , the dominant weight becomes p0 = (1 − q)p∗ + dq , so
dp0 − 1 = (1 − q)(dp∗ − 1). Substituting this into Ψd (p∗ )/Ψd (p0 ) = eκτ cancels (dp∗ − 1)d
+
and yields (24) directly. Letting p∗ → d1 sends p0 /p∗ → 1 and (1 − p0 )/(1 − p∗ ) → 1, giving
1
κτc (d, q) = d ln 1−q
(matching the linearization ε̇ = κd ε =⇒ εn+1 = (1 − q)eκτ /d εn ). For
∗
1+rpost
∗
∗
with rpost
= (1 − q)rpre
transforms (24) into
2
2
∗2
1−(1−q)
r
pre
∗2 and r ∗2 as (23).
eκτ = (1−q)2 (1−r∗2 ) , which solves linearly for rpre
post
pre

d = 2, setting p∗ =

∗
1+rpre
2

and p0 =

(c) Differentiate (24) with respect to p ∈ (1/d, 1), using dp0 /dp = 1−q and p0 −(1−q)p = q/d:

dτ
1−q 1
κ
= (d − 1)
−
dp
p0
p


+


1
1−q
−
1 − p 1 − p0
13


q(d − 1)
1
1
=
−
.
d
(1 − p)(1 − p0 ) pp0


Figure 4: Closed-form discrete mitotic Floquet inheritance (Theorem 5). (a) Exact
fixed-point branches κτ (p∗ ) from (24) for semiconservative dilution (q = 1/2): continuous
supercritical onset at κτc = 2 ln 2 = ln 4 for d = 2 versus folded saddle-node hysteresis at
pSN = 2d−1
(circles)
for d = 3, 4, 5. (b) Exact logarithmic mitotic hysteresis width κ(τc − τSN ) =
3d


d−q
(d − 2) ln d(1−q)+q
across d = 2, . . . , 12 and dilution fractions q ∈ {0.3, 0.5, 0.7}, annotating the
exact semiconservative rational-log witnesses ln(5/4) (d = 3) and 3 ln(3/2) (d = 5).

Since q > 0 and d ≥ 3, the sign of dτ
dp equals the sign of pp0 − (1 − p)(1 − p0 ) = p + p0 −
1 = (2 − q)p + dq − 1. This is strictly linear and strictly increasing in p, vanishing uniquely
d−q
at p = pSN (d, q) = d(2−q)
. Note that pSN > d1 ⇐⇒ d − q > 2 − q ⇐⇒ d > 2, and
pSN < 1 ⇐⇒ d − q < 2d − dq ⇐⇒ (d − 1)q < d, both strictly satisfied for all d ≥ 3 and
q ∈ (0, 1). Thus τ (p∗ ) is strictly decreasing on (1/d, pSN ) and strictly increasing on (pSN , 1),
attaining its unique global minimum at pSN .
At p∗ = pSN , the symmetry p0 = 1 − pSN implies 1 − p0 = pSN , so the bracket in (24) collapses
to


1 − pSN d−1
pSN
1 − pSN d−2
d(1 − q) + q d−2
=
=
.
pSN
1 − pSN
pSN
d−q
Substituting this into (24) immediately yields (26) and (27). Finally, expanding (26) to first
2
order as q → 0 gives κτc = dq + O(q 2 ) and κ(τc − τSN ) = (d − 2) ln(1 + d−2
d q + O(q )) =

2
2
(d−2)2
q + O(q 2 ), whence κτSN (d, q) = d −(d−2)
q + O(q 2 ) = 4(d−1)
q + O(q 2 ). Setting q = δτ
d
d
d
d
and solving τ = τSN (d, δτ ) as τ → 0+ yields 1 = 4(d−1)
dκ δ + O(τ ), hence δ → 4(d−1) κ = δSN (d)

identically.

7

Formal Verification and Reproducibility Architecture

To provide rigorous computational assurance alongside the analytic proofs in Sections 2–6, all
cleared-denominator algebraic, spectral, equilibrium, and rational-witness cores of Proposition 1
and Theorems 2–5 are independently verified across four companion software pillars (analytical
ODE existence, logarithmic/trigonometric integrals, and global phase-portrait topology are
proved directly in the manuscript):
The full inventory of all 36 Lean 4.36.0 theorems (T01–T36) and all 16 exact-Q(i) SHA-256
certificate digests (C01–C16) is tabulated in Appendix A.

14


Pillar

Artifact File

Tool / Environment

Verified Outcome

1. Constructive
Formal Proofs

lean/QuantumEpigenetics.lean
lean/AuditAxioms.lean

Lean 4.36.0
(-DwarningAsError=true)

36/36 zero-import theorems;
BAD_AXIOMS=[] (0 sorry, 0
Classical.choice)

2. Exact-Q(i)
Certificates

src/verify_zero_float.py
data/C01..C16.json

Python stdlib Fraction +
AST self-audit

AST=[0,0,0,0,0]; 16/16 PASS;
Manifest 6a5f6a9ec1469b46...

3. Adversarial
ODE Suite

tests/test_adversarial.py

pytest + SciPy DOP853

88/88 passed (9.81 s); tests
d = 2..10, pulses, Floquet maps

4. Figures

src/generate_figures.py

Matplotlib 300 DPI

Figs. 1–4 visually audited

Table 1: Four-pillar computational and formal verification summary for Non-Commutative
Quantum Epigenetics.

8

Discussion and Open Problems

Non-Commutative Quantum Epigenetics demonstrates how lifting a classic biological memory
mechanism [3] onto D(Cd ) yields exact structural laws that are invisible in classical simplex
models: an H-invariant Rényi–Burg Waddington landscape with first-order hysteresis exclusively
for d ≥ 3, complete 3D Bloch integrability revealing re-entrant Zeno memory rebirth out
of pluripotent amnesia, selective decoherence-induced Yamanaka reprogramming of mutually
unbiased bivalent lineages, and a closed-form logarithmic mitotic hysteresis law governed by
the symmetry pSN + p0 = 1. We conclude with three concrete open problems for the broader
mathematical and quantum-biology community:
1. Higher-Dimensional Non-Commutative Zeno Fate-Locking (d ≥ 3): Theorem 3
solves the full interplay of H ̸= 0 and γϕ > 0 globally on B3 for d = 2 via Adler–Bernoulli
Pd−1
decoupling. For d ≥ 3 with a cyclic chromatin-remodeling Hamiltonian H = ω2 j=0
(|j⟩⟨j +
1| + h.c.) and computational-basis dephasing γϕ > 0, does there exist a closed-form critical
dephasing threshold γϕBT (d, ω) separating limit-cycle bivalent clocks from Zeno-locked
differentiated lineages, and does re-entrant Zeno memory rebirth coexist with the d ≥ 3
first-order Waddington hysteresis window?
2. Anisotropic Mitotic Dilution (σ0 ̸= Id /d) and Non-Commuting Reader–Writer
Couplings: Replacing δ(Id /d − ρ) by biased developmental morphogen signaling δ(σ0 −
ρ) with [σ0 , H] ̸= 0 breaks U (d)-invariance and eliminates the exact interaction-picture
decoupling of Proposition 1(b). Does a modified operator free energy Wσ0 (ρ) = − κ2 Tr(ρ2 ) +
δDUmegaki (σ0 ∥ρ) remain a strict Lyapunov function for all [ρ, σ0 ] ̸= 0 when H = 0, or can
non-commutativity between ρ and σ0 induce transient non-monotonicity?
3. Floquet–Zeno Resonance Under Periodic Mitosis with H =
̸ 0, γϕ > 0: In Theorem 5,
setting γϕ = 0 decoupled the interphase spectrum from H. When both H = ω2 σx and
γϕ > 0 act during interphase [0, τ ) prior to semiconservative mitosis R1/2 , can rational
resonances between the Adler clock period T (ω, γϕ ) and the cell-cycle duration τ create
Arnol’d tongues of phase-locked epigenetic inheritance or period-doubling cascades?

References
[1] R. Adler. A study of locking phenomena in oscillators. Proceedings of the IRE, 34(6):351–357,
1946.
[2] B. E. Bernstein, T. S. Mikkelsen, X. Xie, M. Kamal, D. J. Huebert, J. Cuff, B. Fry,
A. Meissner, M. Wernig, K. Plath, R. Jaenisch, A. Wagschal, R. Feil, S. L. Schreiber, and
E. S. Lander. A bivalent chromatin structure marks key developmental genes in embryonic
stem cells. Cell, 125(2):315–326, 2006.
15


[3] I. B. Dodd, M. A. Micheelsen, K. Sneppen, and G. Thon. Theoretical analysis of epigenetic
cell memory by nucleosome modification. Cell, 129(4):813–822, 2007.
[4] L. Eriksson. Non-commutative evolutionary dynamics: Exact quantum Price–Fisher uncertainty bounds, even–odd Catalan parity, and decoherence-induced speciation. AIRR
Preprint ARR-2026-31HZQD7CW79MQ8ES, 2026.
[5] L. Eriksson. Non-commutative quantum epidemiology: Exact determinantal final-size laws,
quantum Braess vaccination paradox, spectral water-filling herd immunity, and multi-wave
Rabi epidemics. AIRR Preprint ARR-2026-00J5KCDCPB8E9BAN, 2026.
[6] L. Eriksson. Non-commutative quantum synaptic plasticity: Subspace associative memory,
order-d exceptional point consolidation, hyperbolic Dulac global stability, and the Zeno
purification trichotomy. AIRR Preprint ARR-2026-221KGVJ1FP9Z9VC9, 2026.
[7] V. Gorini, A. Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical
semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825, 1976.
[8] J. Guckenheimer and P. Holmes. Nonlinear Oscillations, Dynamical Systems, and Bifurcations of Vector Fields. Springer-Verlag, New York, 1983.
[9] J. Hofbauer and K. Sigmund. Evolutionary Games and Population Dynamics. Cambridge
University Press, Cambridge, 1998.
[10] G. Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
[11] M. A. Nielsen and I. L. Chuang. Quantum Computation and Quantum Information.
Cambridge University Press, Cambridge, 10th anniversary edition, 2010.
[12] K. Takahashi and S. Yamanaka. Induction of pluripotent stem cells from mouse embryonic
and adult fibroblast cultures by defined factors. Cell, 126(4):663–676, 2006.
[13] C. H. Waddington. The Strategy of the Genes. George Allen & Unwin, London, 1957.

A

Formal Verification Inventories

16


ID

Lean 4.36.0 Theorem (QuantumEpigenetics.lean)

ID

Lean 4.36.0 Theorem (QuantumEpigenetics.lean)

T01
T02
T03
T04
T05
T06
T07
T08
T09
T10
T11
T12
T13
T14
T15
T16
T17
T18

T01_trace_preservation_d2
T02_trace_preservation_d3
T03_bloch_isotropic_autocatalysis
T04_bloch_purity_lower_bound
T05_inward_mitotic_drift_pos
T06_unimodal_purity_identity
T07_unimodal_autocatalytic_factorization
T08_waddington_hysteresis_window_identity
T09_waddington_hysteresis_dichotomy
T10_saddle_node_discontinuous_jump
T11_radial_eigenvalue_sign
T12_lower_branch_saddle_instability
T13_multipeak_exclusion_identity
T14_suppressed_block_stability
T15_waddington_dissipation_nonpos_d3
T16_waddington_window_d3_d4_d5
T17_maxwell_envelope_amgm_d3
T18_adler_angular_decoupling_3d

T19
T20
T21
T22
T23
T24
T25
T26
T27
T28
T29
T30
T31
T32
T33
T34
T35
T36

T19_transverse_3d_cancellation
T20_transverse_decay_nonpos
T21_no_equilibrium_oscillatory
T22_hopf_determinant_positive
T23_bogdanov_takens_double_zero
T24_snic_critical_factorization
T25_zeno_rebirth_gap_positive
T26_zeno_rebirth_exact_rational_witness
T27_zeno_angle_radius_consistency
T28_yamanaka_effective_dilution_shift
T29_yamanaka_threshold_positive
T30_yamanaka_collapse_witness_d3
T31_yamanaka_reset_speed_lower_bound
T32_interphase_partial_fractions
T33_mitotic_saddle_node_symmetry
T34_mitotic_saddle_node_product_identity
T35_mitotic_hysteresis_argument_strict
T36_semiconservative_mitotic_witnesses

Table 2:
Complete inventory of all 36 zero-import Lean 4.36.0 theorems compiled with -DwarningAsError=true and audited with BAD_AXIOMS=[] (zero sorry, zero
Classical.choice, zero Lean.ofReduceBool).

Cert

Verified Claim (src/verify_zero_float.py, AST=[0,0,0,0,0])

SHA-256 Prefix (16 hex)

C01
C02
C03
C04
C05
C06
C07
C08
C09
C10
C11
C12
C13
C14
C15
C16

Exact Hermiticity and trace preservation (d = 2, 3)
Exact SU (2)-isotropic Bloch ODE reduction (d = 2)
Exact Waddington hysteresis window (d = 2, . . . , 12)
Exact unimodal equilibria and full Jacobian spectrum (d = 3, 4, 5)
Universal exclusion of multi-peak (k ≥ 2) lineages (d = 3, . . . , 6)
Exact Waddington Shahshahani–Bures dissipation and H-invariance
Exact Maxwell envelope AM–GM strict monotonicity (d = 3, 4, 5)
Exact 3D Adler decoupling and transverse log-ratio cancellation
Exact Bogdanov–Takens nilpotent double-zero point
Exact rational witness for Zeno memory rebirth (0, −3/20, 1/5)
Exact Yamanaka coherent line invariance (d = 3, 4)
Exact Yamanaka coherent–classical threshold separation (d = 3, 4, 5)
Exact interphase partial-fraction identity (d = 2, . . . , 8)
Exact mitotic saddle-node symmetry pSN + p0 = 1 (d = 2, . . . , 8)
Exact d = 2 mitotic Floquet pre/post-mitotic fixed point
Exact continuum limit of discrete mitotic threshold to δSN (d)

cd4320efb4694bf3
a20d32b06eae3a6f
772199d2bfab1ee0
212bbf30b1b99bec
283a2f0d0f355f68
3500f238266c22c2
14c4f73a62e5ae7d
e32f0690d5af077b
f190ab7cde7c82b2
daa75829d202d25c
f96eb8b1fad07d9e
460165e2f0df16b5
e15e7f9949799694
38d26b2c05273bd7
c3a93e0d15c8e18c
87bbaac2997489ad

Manifest SHA-256 (data/MANIFEST.json):

6a5f6a9ec1469b46

Table 3: Complete inventory of all 16 AST-pure exact-Q(i) SHA-256 verification certificates.

17

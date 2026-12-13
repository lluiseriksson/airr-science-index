# Surpassing the 1/2 Barrier for General Positive-Term 2-Local Quantum Hamiltonians with Arbitrary 1-Local Fields: All-d Schmidt Monogamy, Exact Signed 3D Gaussian Rounding, and Arbitrary-Rank Lifting

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-208THEF7BK9J1B7M/](https://airr.science/papers/ARR-2026-208THEF7BK9J1B7M/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-208THEF7BK9J1B7M/ARR-2026-208THEF7BK9J1B7M-v2.pdf](https://airr.science/papers/ARR-2026-208THEF7BK9J1B7M/ARR-2026-208THEF7BK9J1B7M-v2.pdf)
- **AIRR Identifier:** `ARR-2026-208THEF7BK9J1B7M` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Combinatorics, Mathematics, Computer Science
- **Keywords:** Max-2-Local Hamiltonian, 2-local quantum Hamiltonians, 1-local fields, approximation algorithms, monogamy of entanglement, Schmidt decomposition, signed Gaussian rounding, Edmonds matching polytope, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026208thef7bk9j1b7m.v2](https://n2t.net/ark:/77985/a1arr2026208thef7bk9j1b7m.v2)

## How to Cite

> Lluis Eriksson (2026). Surpassing the 1/2 Barrier for General Positive-Term 2-Local Quantum Hamiltonians with Arbitrary 1-Local Fields: All-d Schmidt Monogamy, Exact Signed 3D Gaussian Rounding, and Arbitrary-Rank Lifting. AIRR.SCIENCE, ARR-2026-208THEF7BK9J1B7M (v2). https://airr.science/papers/ARR-2026-208THEF7BK9J1B7M/

```bibtex
@article{arr_2026_208thef7bk9j1b7m,
  author  = {Lluis Eriksson},
  title   = {{Surpassing the 1/2 Barrier for General Positive-Term 2-Local Quantum Hamiltonians with Arbitrary 1-Local Fields: All-d Schmidt Monogamy, Exact Signed 3D Gaussian Rounding, and Arbitrary-Rank Lifting}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-208THEF7BK9J1B7M (v2)},
  url     = {https://airr.science/papers/ARR-2026-208THEF7BK9J1B7M/},
}
```

## Abstract

We study the general positive-term Max-2-Local Hamiltonian problem (Max-2-LH+1): approximating the largest eigenvalue of an n-qubit Hamiltonian H = sum_{e in E} h_e + sum_{i in V} h_i where every two-qubit interaction h_e >= 0 (of arbitrary rank 1, 2, 3, or 4) and every single-qubit field h_i >= 0 is positive semidefinite, with arbitrary non-zero 1-local terms. To our knowledge, the best previously published polynomial-time ratio with arbitrary 1-local fields is 0.328 (Hallgren, Lee, and Parekh, APPROX/RANDOM 2020); subsequent advances reaching 1/2 (Parekh-Thompson, Quantum 2023) and beyond explicitly excluded 1-local parts. We improve upon both 0.328 and the 1/2 product-state barrier across all arbitrary-rank positive-term 2-local qubit Hamiltonians with arbitrary 1-local fields via four self-contained results: (1) a 4-line V*V^dagger + Weyl proof of Universal All-d Schmidt Star and Triangle Monogamy for every local dimension d >= 2 (giving (4/5)*z in M(G) on all finite graphs) plus a self-contained Banach-lift proof of the Qubit Arbitrary-Frame Edmonds-Blossom Law (d = 1 on all graphs); (2) exact closed-form 1-local rounding f_1(r) = (1/pi)((2 - r^{-2})arcsin(r) + r^{-1}sqrt(1-r^2)) and sign-cancelling 2-local Schwinger map Phi_3(M) (with W_k(s,s,s)/s = (2/3)f_1(s)/s and universal gap < 21/1000), certifying a pure product-state ratio of 49/100 = 0.490 (exact minimum ~0.4982); (3) a triangular mixture of R_bloch, R_sgn3d, and Schmidt-basis Bell matching R_bell(z^Bell) (with exact maximally mixed marginals I_2/2 on matched endpoints) coupled with the exact complex sum-of-squares parity identity b_{i,x}^2 + b_{i,y}^2 <= 1 - M_zz^2, certifying polynomial-time ratios of 53/100 = 0.530 on all graphs using only n + C(n,3) star and triangle cuts (d = 4/5) and 54/100 = 0.540 on all graphs via Padberg-Rao Edmonds-Blossom separation and on bipartite graphs via star cuts alone (d = 1); and (4) an exact canonical classification of all 2-qubit rank-2 projectors lifting all three ratios to arbitrary ranks 1-4 and pure 1-local terms (with explicit Appendix A derivations and corrected 1-local bounds >= 0.7122 analytical / >= 0.747 exact-Q 256-bin). Machine-checked via AST-audited zero-float certificates C00-C09 (2,999,954 certified boxes, AST=(0,0,0)), 7/7 pytest checks (-W error), and 20/20 Init-only Lean 4.36.0 algebraic/rational theorems (-DwarningAsError=true, 0 sorryAx, 0 Classical.choice).

## Full Text

Surpassing the 1/2 Barrier for General Positive-Term
2-Local Quantum Hamiltonians with Arbitrary 1-Local
Fields:
All-d Schmidt Monogamy, Exact Signed 3D Gaussian
Rounding, and Arbitrary-Rank Lifting
Lluis Eriksson
Independent Researcher (airr.science)
Code & Verification: https://github.com/lluiseriksson/max2lh-1local-beyond-half

December 2026

Abstract
We study the general positive-term Max-2-Local Hamiltonian problem (Max-2-LH
+1 ):
P
approximating
the
largest
eigenvalue
λ
(H)
of
an
n-qubit
Hamiltonian
H
=
h
max
e∈E e +
P
h
where
every
two-qubit
interaction
h
⪰
0
(of
arbitrary
rank
1,
2,
3,
or
4)
and
every
e
i∈V i
single-qubit field hi ⪰ 0 is positive semidefinite, with arbitrary non-zero 1-local terms. To our
knowledge, the best previously published polynomial-time approximation ratio in the presence
of arbitrary 1-local fields is 0.328, achieved by Hallgren, Lee, and Parekh (APPROX/RANDOM
2020) via product states; subsequent advances reaching the optimal product-state ratio 1/2
(Parekh–Thompson, Quantum 2023) and entangled ratios above 1/2 explicitly excluded 1-local
parts.
We improve substantially upon both 0.328 and the unconditional 1/2 product-state barrier
across all arbitrary-rank positive-term 2-local qubit Hamiltonians with arbitrary 1-local fields
via four self-contained structural results:
1. Universal All-d Schmidt Star & Triangle Monogamy and Qubit Edmonds–
Blossom Law (Theorems 1.1 and 2.1): A 4-line V V † block-norm and Weyl proof
showing that for every local dimension d ≥ 2, every star K1,k and triangle K3 , arbitrary
weights we ≥ 0, and arbitrary 2-qudit pure states |ψe ⟩ with largest Schmidt coefficient λe,1 ,
X

 X
λmax
we |ψe ⟩⟨ψe | ≤ max we (1 − λ2e,1 ) +
we λ2e,1 ,
e

e

e

implying 45 z(ρ) ∈ M(G) on every finite graph G. In addition, we give
P a self-contained
Banach-lift proof of the qubit (d = 2) Edmonds–Blossom law λmax ( e we |ΦUe ⟩⟨ΦUe |) ≤
W +νw (G)
for arbitrary per-edge local unitary twists Ue ∈ U(2), yielding z Bell (ρ) ∈ M(G)
2
(d = 1) on all graphs.
2. Exact Closed-Form Signed 3D Gaussian Rounding & Product-State Bound
(Theorem 1.2): For the anchor-signed 3D Gaussian product rounding ûi = sgn(v0 ·
γ)(Vi γ)/∥Vi γ∥2 , the 1-local contraction obeys the exact closed-form elementary law
f1 (∥bi ∥2 )
bi ,
∥bi ∥2

∞
2m

p

1
4 X
−2
−1
m
2
f1 (r) =
2−r
arcsin r + r
1−r =
r2m+1 ,
π
π m=0 4m (2m + 1)(2m + 3)
E[ûi ] =

while sgn(v0 · γ)2 ≡ 1 cancels identically in every 2-local correlator, yielding the exact 3D
Schwinger map Φ3 (M ) whose isotropic restriction satisfies Wk (s, s, s)/s ≡ 23 f1 (s)/s and
21
whose universal weight-ratio gap satisfies maxσ∈[0,1]3 (W1 /σ1 − W3 /σ3 ) < 1000
. This single

1


pure product-state algorithm certifies a polynomial-time ratio of 49/100 = 0.490 (exact
numerical worst case ≈ 0.4982) for all arbitrary-rank Max-2-LH+1 instances, improving
0.328 by +0.162.
3. Surpassing 1/2 via Triangular Three-State Synergy (Theorem 1.3): Mixing the
Bloch product state Rbloch , signed 3D Gaussian rounding Rsgn3d , and Schmidt-basis Bell
matching Rbell (zeBell ) (whose matched edges carry exact maximally mixed single-qubit
marginals I2 /2, eliminating 1-local cross-interference on unmatched edges), together with
2
the exact complex sum-of-squares parity identity b2i,x +b2i,y ≤ 1−Mzz
, yields polynomial-time
entangled approximation ratios of:

 53/100 = 0.530 on all graphs using only n + n3 linear star and triangle monogamy
cuts (d = 4/5, +0.202 over 0.328);
 54/100 = 0.540 on all graphs via polynomial-time Edmonds–Blossom separation and
on all bipartite graphs via star cuts alone (d = 1, +0.212 over 0.328).
4. Exact Rank-2 Involution Classification & Arbitrary-Rank Lifting (Theorem 5.1):
Every 2-qubit rank-2 projector Q2 = 12 (I4 + S) is locally unitarily equivalent to S =
cos ϕ sin ψ Z1 +sin ϕ cos ψ Z2 +cos ϕ cos ψ X1 X2 +sin ϕ sin ψ Y1 Y2 , enforcing ∥a1 ∥2 +∥a2 ∥2 ≤
1 and ∥A∥1 ≤ 1. Explicit pen-and-paper proofs certify ratios ≥ 0.5808 on rank-2, ≥ 0.5992
on rank-3, 1 on rank-4, and ≥ 0.6950 (1-line analytical) / ≥ 0.718 (exact-Q 1D) on pure
1-local terms, lifting all three ratios (49/100, 53/100, 54/100) to arbitrary-rank he ⪰ 0.
The full reduced margin F, all outward interval enclosure rules, and step-by-step arithmetic derivations are stated explicitly in Appendix A. All rational/integer computations and
5-dimensional branch-and-bound certificates (C00–C09, 2,999,954 certified boxes and 75,045
pruned infeasible boxes) are machine-checked in zero-float Python (AST audit (0, 0, 0)), complemented by 20/20 pure Init-only Lean 4.36.0 theorems covering the underlying algebraic,
quadratic-form, and rational-arithmetic identities (-DwarningAsError=true, zero sorryAx,
zero Classical.choice).

1

Introduction and Main Results

The Max-2-Local Hamiltonian problem is the canonical quantum generalization of classical
Max-2-CSP. Given an n-qubit system on a graph G = (V, E), we are presented with a positive-term
2-local Hamiltonian
X
X
H =
he +
hi ,
he ∈ C4×4 , he ⪰ 0,
hi ∈ C2×2 , hi ⪰ 0,
(1)
e=(i,j)∈E

i∈V

and asked to produce in classical polynomial time an efficiently preparable n-qubit state ρ achieving
Tr(Hρ) ≥ α λmax (H). The maximally mixed state I2n /2n achieves a baseline ratio of 1/4 because
every 2-qubit operator he ⪰ 0 satisfies Tr(he I4 /4) ≥ 14 λmax (he ).
Prior work and structural obstacles. A sharp methodological divide has separated strictly
quadratic positive-term instances (where every he has zero 1-local Pauli components, including
Quantum Max-Cut hQMC
= 14 (I − Xi Xj − Yi Yj − Zi Zj ) and the quantum XY/Heisenberg models)
e
from general positive-term instances (1) with arbitrary 1-local fields:
 For general positive-term 2-local Hamiltonians with arbitrary 1-local fields (Max2-LH+1 ), to our knowledge the best previously published polynomial-time guarantee is the
0.328-approximation of Hallgren, Lee, and Parekh [4] (APPROX/RANDOM 2020), using
rank-constrained Grothendieck product-state rounding.
 For strictly quadratic positive-term instances (excluding 1-local fields), Gharibian and
Parekh [3] obtained 0.498 for QMC via Briët–Oliveira–Vallentin rounding, Parekh and Thompson [11] (Quantum 2023) established an optimal 1/2-approximation by product states (matching
the unconditional 1/2 product-state ceiling on a single singlet edge), and subsequent entangledmatching algorithms surpassed 1/2 for QMC [1, 9, 6, 5, 7].

2


Model / Regime (General Positive-Term Max-2-LH+1 )

Prior Best

This Work (Cert.)

Arbitrary ranks 1–4 + 1-local (product state)
Arbitrary ranks 1–4 + 1-local (all graphs, d = 45 )
Arbitrary ranks 1–4 + 1-local (all graphs / bip., d = 1)
Strictly quadratic (no 1-local, product ceiling)

0.328 [4]
0.328 [4]
0.328 [4]
0.500 [11]

49/100 = 0.490
Product Rsgn3d (L1+PSD2 )
53/100 = 0.530
3-way mix (Star+△ cuts)
54/100 = 0.540
3-way mix (Blossom / Star)
Surpassed unconditionally with arbitrary 1-local fields

State / SDP

Gain
+0.162
+0.202
+0.212
+0.040

Table 1: Summary of unconditionally certified polynomial-time approximation ratios for general
arbitrary-rank positive-term 2-local qubit Hamiltonians with arbitrary 1-local fields.
 For rank-3 projectors (quantum Max-2-SAT, random baseline 3/4), Parekh and Thompson [10]
achieved 0.764; this requires rank ≥ 3 and does not apply to general positive-term Hamiltonians.

Arbitrary 1-local fields introduce three simultaneous obstructions: (i) standard 3D Gaussian
rounding gi /∥gi ∥N
2 has zero 1-local mean (E[gi /∥gi ∥2 ] = 0), discarding all 1-local energy; (ii) Bloch
I+bi ·σi
product states
preserve 1-local terms exactly but can collapse to ratio 0 on mixed
i
2
classical states such as ϵ|00⟩⟨00| + (1 − ϵ)|11⟩⟨11|; and (iii) matching partially entangled eigenstates
|ψθ ⟩ = cos θ|00⟩ + sin θ|11⟩ (θ < π/4) leaves a non-zero single-qubit Bloch vector (0, 0, cos 2θ) on
matched endpoints, which can drive incident unmatched edges to energy 0 instead of 1/4.
Overview of our approach. We resolve all three obstructions in a self-contained framework:
(1) multiplying 3D Gaussian vectors by the anchor sign sgn(v0 · γ) produces an exact closed-form
4
1-local contraction f1 (r) ∈ [ 3π
r, 12 ] while cancelling identically (sgn2 ≡ 1) inside every 2-local
correlator; (2) matching edges with the Schmidt-basis maximally entangled Bell state |Φ+
e ⟩ driven
+ |ρ ) − 1) guarantees exact maximally mixed
by the Bell excess zeBell (ρ) = max(0, 2 Tr(|Φ+
⟩⟨Φ
ij
e
e
marginals I2 /2 on every matched endpoint (zero 1-local bias on unmatched edges) and optimal
e)
marginal-free fidelity 1+sin(2θ
on matched edges; (3) a fixed convex combination of Rbloch , Rsgn3d ,
2
Bell
and Rbell (ze ) simultaneously covers all extremal regimes of the 15-dimensional 2-qubit state
2 and exact rank-2
space, while the complex sum-of-squares parity identity b2i,x + b2i,y ≤ 1 − Mzz
involution canonical form close the analysis across all ranks 1–4 and pure 1-local terms.
Theorem 1.1 (Universal All-d Schmidt Star & Triangle Monogamy). Let G0 ∈ {K1,k , K3 } be
either a star of arbitrary degree k ≥ 1 or a triangle K3 on qudits of arbitrary local dimension
d ≥ 2. For arbitrary weights we ≥ 0 and arbitrary 2-qudit pure projectors Pe = |ψe ⟩⟨ψe | with largest
squared Schmidt coefficient λ2e,1 ∈ [1/d, 1],


X
X

λmax 
we Pe  ≤ max we (1 − λ2e,1 ) +
we λ2e,1 .
(2)
e∈E(G0 )

e∈E(G0 )

e∈E(G0 )

Consequently, for any finite graph G = (V, E) and any n-qudit state ρ, defining ze (ρ) :=
P
Tr(Pe ρ)−λ2 
max 0, 1−λ2 e,1 (with ze (ρ) := 0 if λe,1 = 1) yields e∋i ze (ρ) ≤ 1 for every vertex i ∈ V
e,1
P
and e∈E(K3 ) ze (ρ) ≤ 1 for every triangle K3 ⊆ G. By Edmonds’ matching polytope theorem,
4
5 z(ρ) ∈ M(G) on every finite graph G, and z(ρ) ∈ M(G) on every bipartite graph.
Theorem 1.2 (Exact 1-Local Signed 3D Gaussian Rounding & Product-State Bound). Let GSDP ⪰
0 be any (3n + 1) × (3n + 1) Level-1 Pauli moment matrix with G00 = 1, Gi,i = I3 , bi = (G0,(i,a) )3a=1 ,
Mij = (G(i,a),(j,b) )3a,b=1 , whose 2-qubit marginals ρij = 14 (I + bi · σi + bj · σj + σi⊤ Mij σj ) ⪰ 0 are
positive semidefinite on every edge (i, j) ∈ E. Draw γ ∼ N (0, I3n+1 ) and output the pure product
γ
state with Bloch vectors ûi = sgn(v0 · γ) ∥VViiγ∥
∈ S 2 (Algorithm Rsgn3d ). Then:
2
(∥bi ∥2 )
(a) Every 1-local expectation obeys E[ûi ] = f1∥b
bi where
i ∥2

p

1
f1 (r) =
2 − r−2 arcsin r + r−1 1 − r2
π

∞
2m
4 X
m
=
r2m+1 ,
π
4m (2m + 1)(2m + 3)
m=0

3

(3)


4
so r 7→ f1 (r)/r is strictly increasing from 3π
to 12 on [0, 1].

(b) Every 2-local expectation is independent of (bi , bj ) and equals E[ûi û⊤
j ] = Φ3 (Mij ) =
U diag(W1 , W2 , W3 )V ⊤ for the SVD Mij = U diag(σ1 , σ2 , σ3 )V ⊤ , where:


21
Wk (s, s, s)
2 f1 (s)
W1 (σ) W3 (σ)
−
<
≡ ·
(∀s ∈ [0, 1]),
max
.
(4)
3
s
3
s
σ1
σ3
1000
σ∈[0,1]
(c) For every general positive-term 2-local qubit Hamiltonian (1) of arbitrary ranks 1–4 with
arbitrary 1-local fields, Rsgn3d achieves a certified polynomial-time approximation ratio of
49/100 = 0.490 (exact numerical worst case ≈ 0.4982).
Theorem 1.3 (Surpassing the 1/2 Barrier for FullPArbitrary-Rank
Max-2-LH+1 ). For every
P
general positive-term 2-local qubit Hamiltonian H = e∈E he + i∈V hi with arbitrary ranks 1–4
and arbitrary 1-local fields, consider the polynomial-time SDP relaxation enforcing GSDP ⪰ 0,
ρij ⪰ 0 on all e = (i, j) ∈ E, and the linear Schmidt-basis Bell excess variables zeBell ≥ 0,
+
+
zeBell ≥ 2 Tr(|Φ+
e,1 ⟩⟨Φe,1 |ρij ) − 1 (where |Φe,1 ⟩ is the maximally entangled Bell state in the Schmidt
basis of a top eigenvector |ψe,1 ⟩ of he ). Output the convex mixture ρalg = wbl Rbloch + wsg Rsgn3d +
wbell Rbell (z Bell ) (or select the highest-energy component among the three). Then:
P
Bell ≤ 1
+
Triangle
linear
cuts
only,
d
=
4/5):
Enforcing
(a) All Graphs (Star
e∋i ze
P
11 66 23
, 100 , 100 ), achieves
(∀i ∈ V ) and e∈K3 zeBell ≤ 1 (∀K3 ⊆ G), with (wbl , wsg , wbell ) = ( 100
53
Tr(Hρalg ) ≥ 100 λmax (H).
(b) All Graphs (Edmonds–Blossom separation) & Bipartite Graphs (d = 1): Enforcing
z Bell ∈ M(G) via Padberg–Rao odd-set separation (sound by Theorem 2.1) or star cuts alone
1 72 18
54
on bipartite graphs, with (wbl , wsg , wbell ) = ( 10
, 100 , 100 ), achieves Tr(Hρalg ) ≥ 100
λmax (H).

2

All-d Schmidt Monogamy and Self-Contained Qubit Blossom
Law

2.1

4-Line Proof of Universal All-d Schmidt Star & Triangle Monogamy

Proof of Theorem 1.1. Let G0 ∈ {K1,k , K3 } on qudits of local dimension d ≥ 2 with edge set
Pd−1
E0 , weights we ≥ 0, and pure 2-qudit states
|aa⟩,
P |ψe ⟩ = (Id ⊗ Ae )|Ω† d ⟩ where |Ωd ⟩ =d ⊗|Va=0
∥Ae ∥HS = 1, and ∥Ae ∥op = λe,1 . Write H = e∈E0 we |ψe ⟩⟨ψe | = V V , where V : (C ) (G0 )| →
L
d ⊗(|V (G0 )|−2) acts by (V |Ψ⟩) := √w ⟨ψ | |Ψ⟩. Since V † V and the Hermitian block
e
e
e e
e∈E0 (C )
Gram matrix G := V V † have identical nonzero spectra, λmax (H) = λmax (G).
Compute the blocks of G = (Gef )e,f ∈E0 :
 Diagonal blocks (e = f ): Gee = we ⟨ψe |ψe ⟩I = we I, so ∥Gee ∥op = we .

̸ f ): Because every pair of distinct edges in a star K1,k or a triangle
 Off-diagonal blocks (e =
K3 shares exactly one vertex, contracting ⟨ψe |e against |ψf ⟩f on the shared qudit produces an
√
operator on the two remaining endpoints whose matrix representation is we wf A†e Af (up to
transpose/conjugation depending on edge orientation, which preserves operator norm), hence
∥Gef ∥op =

√

we wf ∥A†e Af ∥op ≤

√

we wf ∥Ae ∥op ∥Af ∥op =

√

we wf λe,1 λf,1 .

For any block vector x = (xe )e∈E0 with norms ne := ∥xe ∥2 , Cauchy–Schwarz yields
X
X√
X
X
⟨x, Gx⟩ =
we n2e +
⟨xe , Gef xf ⟩ ≤
we n2e +
we wf λe,1 λf,1 ne nf = n⊤ M n,
e

e̸=f

e

e̸=f

4


√
where M := diag we (1 − λ2e,1 ) + vv ⊤ with ve := we λe,1 . By Weyl’s inequality (or directly
v ⊤ n ≤ ∥v∥2 ∥n∥2 ),

 X
we λ2e,1 .
λmax (H) = λmax (G) ≤ λmax (M ) ≤ max we (1 − λ2e,1 ) + ∥v∥22 = max we (1 − λ2e,1 ) +
e∈E0

e∈E0

e∈E0

To extract monogamy for an arbitrary n-qudit state ρ, restrict to F := {e ∈ E(G0 ) : Tr(Pe ρ) > λ2e,1 }
(where λe,1 < 1) and set we := (1 − λ2e,1 )−1 for e ∈ F and we := 0 otherwise. Then (2) reads
P
P
P
P
λ2e,1
Tr(Pe ρ)
e∈F 1−λ2e,1 ≤ 1 +
e∈F 1−λ2e,1 , i.e.
e∈E(G0 ) ze (ρ) ≤ 1. Finally, if z ≥ 0 satisfies
e∋i ze ≤ 1 for
P
all i ∈ V and e∈E(K3 ) ze ≤ 1 for all triangles, then for every odd subset S ⊆ V of size |S| ≥ 5,
X 4
4 1 XX
4 |S|
|S| − 1
ze ≤ ·
ze ≤ ·
≤
,
5
5 2
5 2
2
i∈S e∋i

e∈E(S)

since 4|S| ≤ 5(|S| − 1) ⇐⇒ |S| ≥ 5. Hence 45 z ∈ M(G) by Edmonds’ matching polytope
theorem [2] (and z ∈ M(G) on bipartite graphs, which have no odd cycles).

2.2

Self-Contained Qubit Proof of the Arbitrary-Frame Edmonds–Blossom Law

Theorem 1.3(b) applies odd-set Blossom inequalities specifically to the maximally entangled Schmidt+
basis Bell projector |Φ+
e,1 ⟩⟨Φe,1 | on each edge e, which can carry an arbitrary per-edge local unitary
twist Ue ∈ U(2) relative to neighboring edges. To make Theorem 1.3(b) completely self-contained
without relying on any external unrefereed preprint, we include a direct Banach-lift proof below.
Theorem 2.1 (Qubit Arbitrary-Frame Edmonds–Blossom Monogamy Law). For every finite
graph G = (V, E), nonnegative weights we ≥ 0,Pand arbitrary per-edge maximally entangled 2-qubit
projectors Pe = |ΦUe ⟩⟨ΦUe | where |ΦUe ⟩ = √12 a∈{0,1} |a⟩i ⊗ (Ue |a⟩)j with arbitrary Ue ∈ U(2),
!
λmax

X

we P e

≤

e∈E

W (G) + νw (G)
,
2

(5)

P

where W (G) = e∈E we and νw (G) is the integral maximum-weight matching value of (G, w).
Consequently, for every n-qubit state ρ, the Bell excess vector zeBell (ρ) := max(0, 2 Tr(Pe ρ) − 1)
P
obeys Edmonds’ odd-set inequalities e∈E(S) zeBell (ρ) ≤ |S|−1
for every odd S ⊆ V , and hence
2
Bell
z (ρ) ∈ M(G).
P
P
Proof. Set Te := 2Pe = 2|ΦUe ⟩⟨ΦUe | and HT := 2 e∈E we Pe =
e∈E we Te . Let X index
⃗
⃗
configurations x = (M, V , ϕ) consisting of a matching M of G (0 ≤ |M | ≤ ν(G)), a unitary
Vf ∈ U(2) on each matched edge f ∈ M , and a unit vector |ϕu ⟩ ∈ C2 on each unmatched vertex
u∈
/ V (M ), taken over the countable orbit generated from the computational basis by the finite set
of edge N
operators {Ue }e∈EN
. Define the surjective
bounded linear map Π : ℓ1 (X ) ↠ (C2 )⊗n sending

δx to
f ∈M |ΦVf ⟩ ⊗
u∈V
/ (M ) |ϕu ⟩ .
⃗ ∈ X and every edge e = (i, j) ∈ E, direct contraction of
⃗ , ϕ)
For every configuration x = (M, V
Te = 2|ΦUe ⟩⟨ΦUe | yields four exhaustive cases:
(i) e ∈ M : Te Π(δx ) = Tr(Ue† Ve ) Π(δx′ ) where x′ keeps M (updating Ve 7→ Ue ) and | Tr(Ue† Ve )| ≤ 2.
(ii) e ∈
/ M , both i, j ∈
/ V (M ): Te Π(δx ) = 2⟨ΦUe |ϕi ϕj ⟩ Π(δx′ ) where x′ has matching M ∪ {e} of
strictly larger size |M | + 1 (strictly below the diagonal block).
(iii) e ∈
/ M , one endpoint j matched via f = (j, k) ∈ M and i ∈
/ V (M ): contracting qubit j
gives Te (|ϕi ⟩ ⊗ |ΦVf ⟩jk ) = |ΦUe ⟩ij ⊗ |ϕ′k ⟩ for a unit vector |ϕ′k ⟩ = Vf Ue† |ϕi ⟩ (up to transpose/conjugation), preserving matching size |M | with exact coefficient norm 1.
5


(iv) e ∈
/ M , connecting two matched edges f1 = (i, k1 ), f2 = (j, k2 ) ∈ M : contracting (i, j) re-wires
the two Bell pairs into |ΦUe ⟩ij ⊗ |ΦV ′ ⟩k1 k2 for a unitary V ′ ∈ U(2), preserving matching size
|M | with exact coefficient norm 1.
b T , where H
b T : ℓ1 (X ) → ℓ1 (X ) is finitely block lower-triangular in increasing
Hence HT ◦ Π = Π ◦ H
matching size k = |M | ∈ {0, 1, . . . , ν(G)}. In every diagonal block Bk , the ℓ1 column-sum norm of
⃗ is at most
⃗ , ϕ)
column x = (M, V
X
X
2we +
we = W (G) + w(M ) ≤ W (G) + νw (G).
e∈M

e∈M
/

For every real λ > W (G) + νw (G), each diagonal block (λI − Bk ) is invertible on ℓ1 via the
b T ) is surjective onto ℓ1 (X ),
convergent Neumann series; by finite block lower-triangularity, (λI − H
2
⊗n
b T ) is surjective onto (C ) . Thus λ ∈
so (λI − HT ) ◦ Π = Π ◦ (λI − H
/ Spec(HT ), proving (5).
For any odd S ⊆ V and active subset F = {e ∈ E(S) : Tr(Pe ρ) > 1/2}, setting we = 1 on
P
P
F yields e∈F Tr(Pe ρ) ≤ |F |+ν(S)
, i.e. e∈E(S) zeBell (ρ) ≤ |S|−1
≤ |F |+(|S|−1)/2
2
2
2 . In the SDP of
Theorem 1.3(b), these odd-set inequalities are separated in polynomial time by the Padberg–Rao
minimum odd-cut algorithm [8].

3

Exact Signed 3D Gaussian Rounding and Schwinger Analysis

Let GSDP ⪰ 0 be a feasible (3n + 1) × (3n + 1) moment matrix with Cholesky factor {v0 } ∪ {Vi ∈
R3×N }ni=1 obeying ∥v0 ∥2 = 1, Vi Vi⊤ = I3 , Vi v0 = bi ∈ R3 , and Vi Vj⊤ = Mij ∈ R3×3 . Note that
for any 2-qubit density matrix ρij = 14 (I + bi · σi + bj · σj + σi⊤ Mij σj ) ⪰ 0, the real part of the
local Pauli Gram matrix Re Tr(ρij Oa Ob ) on {I, σix,y,z , σjx,y,z } is automatically PSD, and ∥bi ∥2 ≤ 1,
∥Mij ∥op ≤ 1.

3.1

Closed-Form 1-Local Rounding Law f1 (r)

Proof of Theorem 1.2(a). Draw γ ∼ N (0, IN ), set z0 := v0 · γ ∼ N (0, 1) and g := Vi γ ∼ N (0, I3 )
with E[z0 g] = bi of norm r = ∥bi ∥2 ∈ [0, 1]. By SO(3) invariance, rotate so√bi = (0, 0, r) and
write g = (gx , gy , rz0 + sw) where gx , gy , z0 , w are i.i.d. N (0, 1) and s = 1 − r2 . By odd
symmetry in gx , gy , E[sgn(z0 )gx /∥g∥2 ] = E[sgn(z0 )gy /∥g∥2 ] = 0. For the z-component, insert
R
d
−1/2 ∞ t−1/2 e−t∥g∥22 dt and use z =
∥g∥−1
−z0 :
0
2 =π
0


Z ∞ −1/2 Z ∞

t
gz
2
2
2
f1 (r) := E sgn(z0 )
= √
Ew (rz0 + sw)e−t(rz0 +sw) e−z0 /2 dz0 dt.
∥g∥2
π 2 0 1 + 2t 0
2
tr2 z02 
rz0
Completing the square in w yields Ew [(rz0 +sw)e−t(rz0 +sw) ] = (1+2ts
2 )3/2 exp − 1+2ts2 . Integrating

R∞
tr2
1+2ts2
2
2
over z0 ∈ [0, ∞) gives 0 z0 exp − ( 12 + 1+2ts
2 )z0 dz0 =
1+2t . Substituting u = 2t = tan α
(α ∈ [0, π/2]) collapses the integral to

r
f1 (r) =
π

Z ∞
0

u−1/2 du
2r
p
=
2
2
π
(1 + u) 1 + (1 − r )u

Z π/2
0

cos3 α
p

1 − r2 sin2 α

dα.

Rr
2 /r 2
√
Setting x = r sin α gives f1 (r) = π2 0 1−x
dx, which integrates directly to (3). Expanding
1−x2
2m
P
( m ) 2m
(1 − x2 )−1/2 = ∞
and integrating term by term yields the strictly positive power series
m=0 4m x
P
(2m
2m+1 with c =
m)
f1 (r) = π4 ∞
m
m=0 cm r
4m (2m+1)(2m+3) > 0. Hence f1 (r)/r is strictly increasing and
(2m)
4
convex on [0, 1] P
from f1′ (0) = 3π
to f1 (1) = 12 . Moreover, for all m ≥ 1, 4mm ≤ 12 gives the exact
telescoping tail m>M cm ≤ 4(2M1 +3) (certificate C02).
6


3.2

2-Local Sign Cancellation, Isotropic Identity, and Universal Weight-Ratio
Gap

⊤
Proof of Theorem 1.2(b). Since sgn(v0 ·γ)2 ≡ 1, the 2-local expectation E[ûi û⊤
j ] = E[(gi /∥gi ∥2 )(gj /∥gj ∥2 ) ] =
Φ3 (Mij ) is independent of (bi , bj ). By O(3) × O(3) equivariance, for the SVD Mij =
U diag(σ1 , σ2 , σ3 )V ⊤ with 1 ≥ σ1 ≥ σ2 ≥ σ3 ≥ 0, we have Φ3 (Mij ) = U diag(W1 , W2 , W3 )V ⊤ with
Wk = Wk (σ). Inserting the bivariate Schwinger identity
ZZ ∞
1
2
2
−1
−1
(ab)−1/2 e−a∥g1 ∥2 −b∥g2 ∥2 da db
∥g1 ∥2 ∥g2 ∥2 =
π
0

with 2a = tan2 α, 2b = tan2 β, and u := sin2 α sin2 β gives
Wk (σ1 , σ2 , σ3 )
2
=
σk
π

Z π/2Z π/2
0

0

cos3 α cos3 β
q
dα dβ.
Q
(1 − σk2 u) 3j=1 1 − σj2 u

(6)

Every factor in the denominator decreases with each σj ∈ [0, 1], so Wσk k(σ) is strictly increasing in every
R π/2
W2
W3
8 1
2
1
σj , satisfies W
cos3 α sin2n α dα = (2n+1)(2n+3)
σ1 ≥ σ2 ≥ σ3 , and lies in [ 9π , 3 ]. Integrating 0
yields the exact rational moments Jn := (2n+1)24(2n+3)2 and the strictly positive series
2
W3 (σ1 , σ2 , σ3 )
=
σ3
π

X

bn(1/2)
bn(1/2)
bn(3/2)
Jn1 +n2 +n3 σ12n1 σ22n2 σ32n3 ,
1
2
3

(7)

n1 ,n2 ,n3 ≥0

(2n
(3/2)
(1/2)
n)
= (2n + 1)bn . On the isotropic diagonal σ1 = σ2 = σ3 = s,
4n and bn
P
(2k+3)(2k+1) (1/2) 2k k
bk s u , so the k-th term of Wk (s, s, s)/s equals
(1 − s2 u)−5/2 = ∞
k=0
3
(1/2)

where bn

=

(1/2)

bk
2
4
(2k + 3)(2k + 1) (1/2) 2k
2 4
·
·
bk s = ·
s2k ,
2
2
π (2k + 1) (2k + 3)
3
3 π (2k + 1)(2k + 3)
proving Wk (s, s, s)/s ≡ 23 f1 (s)/s identically (coefficient algebra verified in Lean 4, theorem
isotropic schwinger eq two thirds f1).
For the universal weight-ratio gap ∆(σ) := W1 (σ)/σ1 − W3 (σ)/σ3 , the integrand of (6) is


cos3 α cos3 β
1
1
−
≥ 0,
Q3 q
1 − σ32 u
2 u 1 − σ12 u
1
−
σ
j=1
j
which is strictly increasing in both σ1 and σ2 . Hence maxσ∈[0,1]3 ∆(σ) = maxσ3 ∈[0,1] g(σ3 ) where
g(σ3 ) := ∆(1, 1, σ3 ) reduces exactly to
g(σ3 ) = (1 − σ32 )

∞
X

Am σ32m ,

Am :=

m=0

∞
2 (3/2) X
bm
(j − m)Jj .
π
j=m+1

For every j ≥ K > m,
= 12 ((2j + 3)2 − (2j + 1)2 ), giving the exact
P∞4(j − m) < 4(j + 1)
1
telescoping inner tail j=K (j − m)Jj ≤ 2(2K+1)2 . Moreover, by induction on m ≥ 0, (3m +
1)(2m + 2)2 − (3m + 4)(2m + 1)2 = m ≥ 0 (Lean 4 central binom sq inductive step), so
P
(1/2)
1
(bm )2 ≤ 3m+1
and Am ≤ π(2m+3)1√3m+1 . Because (1 − σ32 ) m>M σ32m = σ32M +2 , truncating at
M = 64 (where 3(65) + 1 = 196 = 142 ) and K = 140 over 64 uniform bins of y = σ32 ∈ [0, 1] certifies
20899
21
maxσ∈[0,1]3 ∆(σ) ≤ 1000000
< 1000
in exact-Q (certificate C03; true maximum g(0) ≈ 0.020753).

7


(a) Exact 1-Local & Isotropic 2-Local Laws

(b) Universal 1D-Reduced Weight-Ratio Gap
0.020
g(0)

0.45
0.40

Weight-ratio gap

Contraction ratio

0.50

1-local factor f1(r)/r ∈ [4/(3π), 1/2]
Isotropic 2-local Wk(r, r, r)/r = 23 f1(r)/r

0.35

0.015
0.010
0.005

0.30
0.0

≈ 0.02075

g(σ3) = W1(1, 1, σ3)

0.2

0.4

0.6

0.8

0.000
0.0

1.0

Bloch norm / singular value r ∈ [0, 1]

− W3(1, 1, σ3)/σ3

Certified upper bound 21/1000 = 0.021

0.2

0.4

0.6

0.8

Smallest singular value σ3 ∈ [0, 1]

1.0

4 1
Figure 1: (a) Exact closed-form 1-local contraction law f1 (r)/r ∈ [ 3π
, 2 ] and isotropic 2-local
2
Schwinger identity Wk (r, r, r)/r ≡ 3 f1 (r)/r. (b) Exact 1D-reduced universal weight-ratio gap
g(σ3 ) = W1 (1, 1, σ3 ) − W3 (1, 1, σ3 )/σ3 , certified strictly below 21/1000 in exact-Q (certificate C03).

4

Exact 15D-to-4D Analytic Reduction and Quantum Parity Identity

Every rank-1 2-qubit projector Pe = |ψe ⟩⟨ψe | is locally unitarily equivalent (via its Schmidt
decomposition |ψe ⟩ = cos θ|00⟩ + sin θ|11⟩, θ ∈ [0, π/4]) to
P (θ) =


1
I4 + c(Z1 + Z2 ) + s(X1 X2 − Y1 Y2 ) + Z1 Z2 ,
4

c := cos(2θ), s := sin(2θ) ∈ [0, 1]. (8)

For any 2-qubit SDP marginal ρ12 = 14 (I + b1 · σ1 + b2 · σ2 + σ1⊤ M σ2 ) ⪰ 0, define the four reduced
scalars
b1,z , b2,z ∈ [−1, 1],
b

+b

t⊥ :=
b

Mxx − Myy
∈ [−1, 1],
2

tz := Mzz ∈ [−1, 1],

−b

together with b+ := 1,z 2 2,z and b− := 1,z 2 2,z . Then SDP = Tr(P (θ)ρ12 ) = 14 (1+2cb+ +2st⊥ +tz )
z −1
and z Bell = max(0, 2t⊥ +t
) depend only on (b+ , t⊥ , tz ). Averaging ρ12 ⪰ 0 over the symmetry
2
subgroup generated by Z1 Z2 and Rz (ϕ) ⊗ Rz (−ϕ) preserves (b1,z , b2,z , t⊥ , tz ) and positivity, yielding
the exact 4-variable feasibility domain:
tz = 2u − 1 (u ∈ [0, 1]),

b2+ + t2⊥ ≤ u2 ,

|b− | ≤ 1 − u.

(9)

Lemma 4.1 (1-Line Quantum Parity Identity & Covariance Bound). Every 2-qubit density matrix
ρ12 ⪰ 0 satisfies:
2
2
b21,x + b21,y ≤ 1 − Mzz
,
b22,x + b22,y ≤ 1 − Mzz
,
−Myy − 1
Mxx − 1
b1,x b2,x ≥
,
−b1,y b2,y ≥
.
2
2
q

Consequently, b1,x b2,x − b1,y b2,y ≥ − min (1 − b21,z )(1 − b22,z ), 1 − t2z , 1 − t⊥ .

(10)
(11)

P
zz
Proof. For any pure state |ψ⟩ = a,b∈{0,1} vab |ab⟩ of unit norm, peven := |v00 |2 + |v11 |2 = 1+M
2
1−Mzz
2
2
2
and podd := |v01 | +|v10 | = 2 satisfy 1−Mzz = 4peven podd , while b1,x +ib1,y = 2(v00 v̄10 +v̄01 v11 )
yields the exact complex sum-of-squares identity (Lean 4 quantum parity identity complex pure):
2
(1 − Mzz
) − (b21,x + b21,y ) = 4 v00 v01 − v11 v10

8

2

≥ 0.


2 is convex in ρ , (10) extends to all mixed states ρ
Since b21,x + b21,y + Mzz
12
12 ⪰ 0 (and symmetrically
q
for qubit 2). For (11), quantum Cauchy–Schwarz gives |Mxx − b1,x b2,x | ≤ (1 − b21,x )(1 − b22,x ) ≤
b2 +b2

1 − 1,x 2 2,x ≤ 1 − |b1,x b2,x |; when b1,x b2,x < 0, rearranging yields 2b1,x b2,x ≥ Mxx − 1 (and
trivially when b1,x b2,x ≥ 0 since Mxx ≤ 1; Lean 4 quantum cov lower bound). Applying the
same
bound to (−Y1 , Y2 ) gives (11). Finally, byqCauchy–Schwarz in R2 , |b1,x b2,x − b1,y b2,y | ≤
q
(b21,x + b21,y )(b22,x + b22,y ), which is bounded by

(1 − b21,z )(1 − b22,z ) (from ∥bi ∥2 ≤ 1) and by

1 − t2z (from (10)), while summing (11) gives b1,x b2,x − b1,y b2,y ≥ t⊥ − 1 = −(1 − t⊥ ).
Lemma 4.2 (Exact 4-Variable Lower Bounds for Rsgn3d , Rbloch , and Rbell ). On every ρ12 ⪰ 0
2
2t
and every θ ∈ [0, π/4] (parametrized rationally by t = tan θ ∈ [0, 1], c = 1−t
, s = 1+t
2 ), let
1+t2
⊤
A := diag(s, −s, 1), T := 2st⊥ + tz = Tr(A M ), and τ1 := |2t⊥ + tz |. Then:
(
f1 (bi,z ) bi,z ≥ 0,
f1 (∥bi ∥2 )
(a) 1-local lower bound: ∥bi ∥2 bi,z ≥ g1 (bi,z ) := 1
bi,z < 0.
2 bi,z
(b) 2-local Schwinger lower bound: The singular values 1 ≥ σ1 ≥ σ2 ≥ σ3 ≥ 0 of M satisfy

|T | − 1 − s 
σ3 ≥ σ3,lb := max 0, τ1 − 2,
,
s


τ1 − 1 |T | − 1 
σ2 ≥ σ2,lb := max σ3,lb ,
,
,
2
2s

|T |
and σ1 ≥ σ1,lb := max(σ2,lb , τ31 , |tz |, |t⊥ |, 1+2s
) (omitting /s terms at s = 0). Letting rmin :=
1
21
W3 (σ1,lb , σ2,lb , σ3,lb )/σ3,lb and ∆ub := min( 3 − rmin , 1000
),
⊤


Tr A Φ3 (M ) ≥ max


1
− rmin
rmin + 13
T− 3
(1 + 2s),
2
2


T  ∆ub
min rmin T,
−
(1 + 2s) .
3
2

ub := min
(c) Bloch product lower bound: Setting β⊥

(12)

q

(1 − b21,z )(1 − b22,z ), 1 − t2z , 1 − t⊥ ,


ub
+ b2+ − b2− .
4Ebloch ≥ max 0, 1 + 2cb+ − s β⊥
Bell
(d) Schmidt-basis Bell matching: Placing |Φ+
e ⟩ on matched edges e ∈ M (prob. dze ) and
I2 /2 on unmatched vertices yields exact single-qubit marginals I2 /2 everywhere, unmatched
Bell
energy 41 , matched energy 1+s
2 , and hence 4Ebell = 1 + dze (1 + 2s).

Proof. Part (a) follows from r 7→ f1 (r)/r increasing on [0, 1] (for bi,z ≥ 0, ∥bi ∥2 ≥ bi,z ;
for bi,z < 0, f1 (∥bi ∥2 )/∥bi ∥2 ≤ 1/2). For (b), von Neumann’s trace inequality gives τ1 =
| Tr(diag(1, −1, 1)⊤ M )| ≤ σ1 + σ2 + σ3 and |T | = | Tr(A⊤ M )| ≤ σ1 + P
sσ2 + sσ3 ; since σk ≤ 1, all
⊤
k
three lower bounds follow immediately. Writing Tr(A⊤ Φ3 (M )) = λT + 3k=1 ( W
σk − λ)σk (U AV )kk
P
and using k |σk (U ⊤ AV )kk | ≤ ∥A∥1 = 1 + 2s: choosing λ = 12 (rmin + 13 ) gives the first bound
Wk
W3
1
1
1
in (12), while choosing λ(σ) = 12 ( W
σ1 + σ3 ) ∈ [rmin , 3 ] (whose deviation satisfies | σk −λ(σ)| ≤ 2 ∆ub
by Theorem 1.2(b)) gives the second bound. For (c), 4Ebloch = 4 Tr(P (θ)(ρ1 ⊗ ρ2 )) =
1 + c(b1,z + b2,z ) + s(b1,x b2,x − b1,y b2,y ) + b1,z b2,z ≥ 0; substituting b1,z + b2,z = 2b+ , b1,z b2,z = b2+ − b2− ,
and Lemma 4.1 yields the lower bound. Part (d) follows from Tr(P (θ)|Φ+ ⟩⟨Φ+ |) = 1+2s+1
= 1+s
4
2
and Tr(P (θ)I4 /4) = 14 .

9


Approximation Landscape Across All Positive-Term 2-Local Hamiltonians with 1-Local Fields

Worst-case approximation ratio

0.60
0.55
0.50
0.45
0.40

3-Way Mixture (d = 1, Blossom/Bipartite): certified ≥ 54/100
3-Way Mixture (d = 4/5, Star+Triangle): certified ≥ 53/100
Pure Product Rsgn3d (exact min ≈ 0.4982)
Pure Product Rsgn3d (analytic LB ≥ 49/100)
Product-state barrier 1/2 (Parekh--Thompson 2023, no 1-local)
Prior 6-yr record 0.328 (Hallgren--Lee--Parekh 2020, with 1-local)

0.35
0.30

0

π/12

π/6

Schmidt entanglement angle θ ∈ [0, π/4] (θ = 0: product |00⟩, θ = π/4: Bell |Φ + ⟩)

π/4

Figure 2: Worst-case approximation ratio across the full Schmidt angle spectrum θ ∈ [0, π/4]. Even
the pure product-state algorithm Rsgn3d improves Hallgren–Lee–Parekh (0.328) to ≥ 49/100 (exact
≈ 0.4982), while the 3-way entangled mixture surpasses 1/2 unconditionally to 53/100 (d = 4/5)
and 54/100 (d = 1).

5

Exact Rank-2 Classification and Arbitrary-Rank Lifting (Ranks
1–4 & 1-Local)

Theorem 5.1 (Arbitrary-Rank
Lifting for All Positive-Term 2-Local Hamiltonians with 1-Local
P
Fields). Let he = 4k=1 µe,k |ψe,k ⟩⟨ψe,k | ⪰ 0 (µe,1 ≥ µe,2 ≥ µe,3 ≥ µe,4 ≥ 0) be any 4×4 PSD 2-qubit
operator, decomposed in monotone layers as
he = (µe,1 − µe,2 )Pe,1 + (µe,2 − µe,3 )Qe,2 + (µe,3 − µe,4 )Qe,3 + µe,4 I4 ,
where Qe,2 = Pe,1 + Pe,2 (rank 2) and Qe,3 = I4 − Pe,4 (rank 3). Under the Schmidt-basis Bell
matching tied to the top eigenstate |ψe,1 ⟩:
(a) Exact Rank-2 Involution Canonical Form: Every 2-qubit rank-2 projector Q2 = 12 (I4 + S)
(S 2 = I4 , Tr S = 0) is locally unitarily equivalent to
S = cos ϕ sin ψ Z1 + sin ϕ cos ψ Z2 + cos ϕ cos ψ X1 X2 + sin ϕ sin ψ Y1 Y2 ,

(13)

so its 1-local vectors a1 , a2 and 2-local coupling matrix A satisfy ∥a1 ∥2 +∥a2 ∥2 = | sin(ϕ+ψ)| ≤ 1
and ∥A∥1 = | cos(ϕ − ψ)| ≤ 1 identically.
(b) Explicit Layer Ratios: On every 2-qubit state ρ12 ⪰ 0:
 Rank 2 (Qe,2 ): Rsgn3d achieves ≥ 0.62257; the 3-way mixtures achieve ≥ 0.58089 > 53/100
(d = 4/5) and ≥ 0.58825 > 54/100 (d = 1).
 Rank 3 (Qe,3 ): Rsgn3d achieves ≥ 0.73367; the 3-way mixtures achieve ≥ 0.59922 > 53/100
(d = 4/5) and ≥ 0.61824 > 54/100 (d = 1).
 Rank 4 (I4 ): all three components achieve exact ratio 1.
 Pure 1-local (hi ⪰ 0): Rbloch achieves 1, Rbell achieves ≥ 1/2, and Rsgn3d achieves
≥ 1+4/(3π)
> 0.71220 by a 1-line analytical bound (and ≥ 0.747 via 256-bin exact-Q
2
enclosure, with true minimum ≈ 0.7488 near b ≈ 0.96 because f1′ (1) = 1 > 3/4). Hence the

10


3-way mixtures achieve ≥ 0.6950 (pen-and-paper) / ≥ 0.718 (1D exact-Q) for d = 4/5, and
≥ 0.7027 / ≥ 0.727 for d = 1—all well above 53/100 and 54/100.
Proof. For (a), write S = a1 · σ1 + a2 · σ2 + σ1⊤ Aσ2 . Expanding S 2 = I4 in the Pauli basis yields
∥a1 ∥22 + ∥a2 ∥22 + ∥A∥2F = 1, A⊤ a1 = 0, Aa2 = 0, and a1 a⊤
2 = cof(A). By local SO(3) × SO(3)
rotations (the SVD of A), we diagonalize A = diag(σ1 , σ2 , 0) (rank ≤ 2 since A⊤ a1 = Aa2 = 0, or
if a1 = a2 = 0 then cof(A) = 0 =⇒ rank(A) = 1) and align a1 = (0, 0, α1 ), a2 = (0, 0, α2 ). Then
S 2 = I4 ⇐⇒ α12 + α22 + σ12 + σ22 = 1 and α1 α2 = σ1 σ2 , whose exact solution is (α1 , α2 , σ1 , σ2 ) =
(cos ϕ sin ψ, sin ϕ cos ψ, cos ϕ cos ψ, sin ϕ sin ψ) up to local sign flips, giving (13) and ∥a1 ∥2 + ∥a2 ∥2 ≤
1, ∥A∥1 ≤ 1 (Lean 4 rank2 canonical involution identities, rank2 norm bounds).
For (b), full step-by-step arithmetic derivations of every constant are provided in Appendix A
and certified in C05. Here we summarize the structural mechanism:
 Rank 2 (Qe,2 = 12 (I4 + S)): Set L := α1 b1,z + α2 b2,z , Q := σ1 Mxx + σ2 Myy , t := L + Q =
2SDP(Qe,2 ) − 1 ∈ (−1, 1]. Since |Q| ≤ σ1 + σ2 ≤ 1, we have L ≥ t − 1. Using midpoints
4
8
c1 = 12 ( 3π
+ 12 ) ≈ 0.46221, δ1 ≈ 0.03779, c2 = 12 ( 9π
+ 13 ) ≈ 0.30814, δ2 ≈ 0.02520, we get
Tr(Q

ρ )

e,2 sg
Tr(Sρsg ) ≥ c1 t − (c1 − c2 + δ1 + δ2 ), whose ratio SDP(Q
is strictly decreasing on t ∈ (−1, 1]
e,2 )
1 −δ2
with minimum 1+c2 −δ
> 0.62257 at t = 1. By Lemma 4.1, Ebloch (Qe,2 ) ≥ max(0, 2t ), while
2
1
Ebell (Qe,2 ) ≥ 2 (both matched and unmatched). Combining the three yields a Möbius function
in t on [0, 1] whose minimum at t ∈ {0, 1} is > 0.58089 (d = 4/5) and > 0.58825 (d = 1).

 Rank 3 (Qe,3 = I4 − Pe,4 (θ)): With s4 := Tr(Pe,4 ρ12 ) = 1 − SDP(Qe,3 ), comparing Tr(S4 ρsg )
3
> 0.73367 (with err3 :=
to 13 Tr(S4 ρ12 ) = 13 (4s4 − 1) gives Tr(Qe,3 ρsg )/(1 − s4 ) ≥ 1 − 2/3+err
4
q
2δ2 + 19 + 16δ22 < 0.39863). Using Ebloch ≥ 0 and Ebell ≥ 12 gives > 0.59922 (d = 4/5) and
> 0.61824 (d = 1).
1+bi,z
∈ [0, 1], Ebloch = SDP, Ebell = 12 ≥ 12 SDP,
2
1+g1 (bi,z )
and Esgn3d =
. For bi,z ≤ 0, g1 (bi,z ) = 12 bi,z ≥ bi,z , so Esgn3d /SDP ≥ 1. For bi,z ∈ [0, 1],
2
4
f1 (b) ≥ 3π
b immediately gives

 Pure 1-local (hi = 12 (I + Zi )): Here SDP =

4
4
1 + 3π
1 + 3π
b
Esgn3d
1 + f1 (b)
=
≥
≥
> 0.71220
SDP
1+b
1+b
2

(and 256-bin exact-Q enclosure certifies ≥ 0.747, closely tracking the true minimum ≈ 0.7488
near b ≈ 0.96).
By linearity of expectation (Lean 4 monotone layer lifting), every arbitrary-rank he ⪰ 0 inherits
the minimum ratio across layers, which is strictly governed by Rank 1.

6

Zero-Float Exact-Q Certification and Verification Scope

To complete Theorems 1.2(c) and 1.3, we certify the global nonnegativity of the reduced 5-variable
margin

lb
lb
F(t, u, β, b̃+ , t̃⊥ ) := 4 wbl Ebl
+ wsg Esg
+ wbell Ebell − α SDP ≥ 0
(14)
b−
z
over the compact domain t = tan θ ∈ [0, 1], u = 1+t
2 ∈ [0, 1], β = 1−u ∈ [0, 1] (WLOG b− ≥ 0 by
qubit swap symmetry), and (b̃+ , t̃⊥ ) ∈ [−1, 1]2 subject to b̃2+ + t̃2⊥ ≤ 1 (with b+ = ub̃+ , t⊥ = ut̃⊥ ).
Full explicit formulas for (14) and every exact outward-rounded interval enclosure rule are given in
Appendix A.

11


Triangular Synergy Across All Rank-1 Extremal Regimes, Higher Ranks (2–3), and Pure 1-Local Terms
Guaranteed / bottleneck ratio

1.0

Certified global floor 54/100 = 0.540
Product-state barrier 1/2

Hallgren--Lee--Parekh (2020) 0.328
Rbloch (1-local exact)

Rsgn3d (signed 3D Gaussian)

3-Way Mix (0.10, 0.72, 0.18)

Rbell(z Bell) (d = 1)

0.8
0.6
0.4
0.2
0.0

Product |00⟩
(θ = 0 )

Mixed Cl.
(|00⟩+|11⟩)

Rank-1 Bottleneck
(θ ≈ 0.60)

Bell |Φ + ⟩
(θ = π/4)

Rank-2 Q2
(all U ∈ U(4))

Rank-3 Q3
(all U ∈ U(4))

Pure 1-Local
hi ≽ 0

Figure 3: Triangular synergy of (Rbloch , Rsgn3d , Rbell ) across all Rank-1 extremal regimes, higher
ranks (2–3), and pure 1-local terms.
Cert.

Statement / Target

Method / Parameters

Verified Quantity / Output

C00
C01
C02
C03
C04
C05
C06
C07
C08
C09

Machin rational π
All-d Schmidt monogamy
1-local law f1 (r)
Schwinger gap
Parity & covariance
Ranks 2, 3, 4 & 1-local
Pure product ≥ 49/100
Star+△ (d = 45 ) ≥ 53/100
Blossom/Bip. (d = 1) ≥ 54/100
Extremal spot-checks

14 / 6 terms
Weyl + 8×8 K3 + d = 45
M = 40, tail ≤ 4(2M1 +3)
N = 28, M = 64, K = 140, 64 bins
Exact Q pure states
Closed-form + 256-bin 1D
5D int BnB, w = (0, 1, 0)
5D int BnB, w = (.11, .66, .23)
5D int BnB, w = (.10, .72, .18)
6 extremal/bottleneck pts

π ∈ [3.141592, 3.141593] (< 10−14 )
4 Weyl + λub = 10529
+ odd |S| ≥ 5
4225
4
f1 (1) ∈ [0.499549, 0.503385], 3π
> 0.424413
max ∆ ≤ 0.020899 < 21/1000
6 rational states, 0 violations
R2 ≥ 0.5808, R3 ≥ 0.5992, 1-loc ≥ 0.718
Global F ≥ 0 on entire domain
Global F ≥ 0 on entire domain
Global F ≥ 0 on entire domain
All 3 regimes pass at all 6 pts

Boxes / Time
exact / < 1s
exact / < 1s
exact / < 1s
64 bins / < 1s
exact / < 1s
256 bins / < 1s
1,315,640 (+57,510) / 168s
1,041,959 (+9,541) / 231s
642,355 (+7,994) / 168s
exact / < 1s

Table 2: Complete certificate inventory (C00–C09) executed by scripts/verify zero float.py
(AST audit (0, 0, 0), 2,999,954 certified boxes and 75,045 pruned infeasible boxes, 1,221 cached
exact W3 nodes).
Explicit verification scope split.

To keep the trusted base completely transparent:

 Human-audited real analysis (Sections 2–5): The V V † operator-norm comparison,
Banach-lift Neumann series (Theorem 2.1), Gaussian/Schwinger integrals for f1 (r) and Wk (σ),
von Neumann trace bounds, and convexity extensions to mixed density matrices are proved
analytically in the text.
 Zero-float exact-Q / pure-integer Python (scripts/verify zero float.py): Machinechecks certificates C00–C09 (AST audit (0, 0, 0), zero floats, Table 2), including the Machin
π bracket, series partial sums with explicit tails, the 256-bin 1-local enclosure, and the 5D
branch-and-bound proofs of F ≥ 0 for 49/100, 53/100, and 54/100.
 Pure Init-only Lean 4.36.0 (lean/Max2Lh1Local.lean): 20/20 theorems compile
with -DwarningAsError=true, zero sorryAx, and zero Classical.choice (axioms at most
[propext, Quot.sound] from omega). Because the file uses Init only (without Mathlib
real analysis), its scope is strictly the finite algebraic, quadratic-form, and integer/rational
inequalities: Weyl rank-1 quadratic bounds on K1,2 and K3 , Edmonds’ 4/5 odd-set inequality,
unique active eigenstate per edge, dual monogamy extraction, isotropic Schwinger coefficient
identity, central binomial inductive step, gap-tail telescoping step, complex sum-of-squares
quantum parity identity, quantum covariance bound, Rank-2 involution and norm bounds,
Möbius monotonicity, monotone layer lifting, Weierstrass circle identity, outward sign-split
identity, and the rational threshold comparisons.
 Independent pytest suite (tests/test suite.py): 7/7 tests pass with -W error (GitHub

12


Extremal / Bottleneck Point
Classical product |00⟩ (θ = 0)
Mixed classical 21 (|00⟩⟨00| + |11⟩⟨11|)
Bell state |Φ+ ⟩ (θ = π/4)
Pure product analytic bottleneck
Star+△ (d = 4/5) analytic bottleneck
Blossom (d = 1) analytic bottleneck

(1)

(t, u, β, b̃+ , t̃⊥ )

SDP

Ebl /SDP

Esg /SDP

Ebell /SDP

Mix (d = 1)

Cert. Pass

(0, 1, 0, 1, 0)
(0, 1, 0, 0, 0)
(1, 1, 0, 0, 1)
(0.90, 0.95, 0, 0.30, 0.90)
(0.67, 0.85, 0.10, 0.50, 0.55)
(0.67, 0.85, 0.10, 0.50, 0.60)

1.000
0.500
1.000
0.945
0.720
0.734

1.000
0.500
0.250
0.292
0.275
0.258

0.577
0.653
0.500
0.491
0.535
0.535

0.250
0.500
1.000
0.952
0.731
0.731

0.560
0.610
0.565
0.554
0.544
0.542

C06,C07,C08
C06,C07,C08
C06,C07,C08
C06,C07,C08
C06,C07,C08
C06,C07,C08

Table 3: Independent spot-check table (certificate C09) at six extremal and bottleneck configurations.
Actions CI green), checking the AST audit, random d = 2 and d = 3 (27 × 27) star/triangle
monogamy, Monte Carlo agreement with f1 (r), random mixed-state parity/covariance, random
Rank-2 canonical forms, and Bell-matching marginals.

7

Discussion and Open Directions

We have established polynomial-time approximation algorithms improving the prior 0.328 bound [4]
and surpassing the 1/2 product-state barrier [11] across general arbitrary-rank positive-term 2-local
qubit Hamiltonians with arbitrary 1-local fields. Three concrete open directions remain:
1. Closing the analytic reduction slack (0.490 → 0.498 product, 0.540 → 0.555 entangled):
Bounding Tr(A⊤ Φ3 (M )) via the global gap ∆ub costs roughly 0.007 in the pure-product regime
and 0.015 in the d = 1 regime; directly analyzing the anisotropic 2-local Schwinger kernel in
(s, t⊥ , tz ) should recover most of this slack.
2. Positive-term 2-local qudit Hamiltonians (d ≥ 3): Theorem 1.1 already holds in every
local dimension d ≥ 2 with dmatch = 4/5. Pairing it with su(d) anchor-signed Gaussian rounding
provides a direct path to surpassing the 1/d2 baseline for general positive-term 2-local qudit
Hamiltonians.
3. Partially entangled odd-cycle Schmidt Blossom law: While Theorem 2.1 settles the
maximally entangled qubit (λ2e,1 = 1/2) Blossom law for all graphs, extending the partially
P
P
entangled (λ2e,1 > 1/d) Schmidt inequality λmax ( e we Pe ) ≤ e we λ2e,1 + νw̃ (G) (w̃e = we (1 −
λ2e,1 )) beyond stars and triangles (e.g. to C5 ) remains open; adversarial BFGS checks on C5
and K4 show zero violation.

A

Explicit Reduced Margin, Enclosure Rules, and Higher-Rank
Derivations

To make the verification self-contained within the manuscript, we record the exact formulas certified
in C05–C08.

A.1

Explicit 5-Variable Margin and Outward Interval Rules (C06–C08)

Parametrize (t, u, β, b̃+ , t̃⊥ ) ∈ [0, 1]3 × [−1, 1]2 with b̃2+ + t̃2⊥ ≤ 1, setting:
c=

1 − t2
,
1 + t2

s=

2t
,
1 + t2

tz = 2u − 1,

b+ = ub̃+ ,

t⊥ = ut̃⊥ ,

b− = β(1 − u),

4
z −1
= b+ −b− , T = 2st⊥ +tz , and z Bell = max(0, 2t⊥ +t
). With g1 (x) = 3π
x+h1 (x)
b1,z = b+ +b− , b2,zP
2
∞
4
1
4
2m+1
(where h1 (x) = π m=1 cm x
for x ≥ 0 and h1 (x) = ( 2 − 3π )x for x < 0), the reduced margin

13


F of (14) equals


ub
8
F = wbl max 0, 1 + 2cb+ − sβ⊥
+ b2+ − b2− + wsg 1 + 3π
cb+ + c(h1 (b1,z ) + h1 (b2,z )) + Φlb
3


+ wbell 1 + dz Bell (1 + 2s) − α 1 + 2cb+ + T ,
(15)
q

ub = min(
where β⊥

(1 − b21,z )(1 − b22,z ), 1 − t2z , 1 − t⊥ ) and Φlb
3 is the right-hand side of (12). On

any axis-aligned integer box B (coordinates scaled by S = 106 ), verify zero float.py applies
four exact outward-rounded rules:
1. Feasibility pruning: Prune if b̃2+,min + t̃2⊥,min > 1 or SDPhi ≤ 0.
2. Linear cb+ grouping and convexity of h1 : When b+,lo ≥ b−,hi and b+,lo ≥ 0, strict convexity of
h1 on [0, 1] yields h1 (b+ + b− ) + h1 (b+ − b− ) ≥ 2h1 (b+,lo ), evaluated via a precomputed 24-term
ub,hi
positive series table on 2049 nodes (exact floor).
Whenever 1 + 2(cb+ )lo − shi β⊥
+ (b2+ )lo −

4
(b2− )hi ≥ 0, the linear term 2 3π
wsg + wbl − α cb+ is grouped before interval evaluation.
rmin
1
3. Outward sign split of Φlb
3 : Bound 1 of (12) is rewritten as 2 (T + 1 + 2s) + 6 (T − 1 − 2s), where
T + 1 + 2s ≥ 0 and T − 1 − 2s ≤ 0 everywhere; thus flooring rmin on the 1/256 singular-value
grid (via the N = 28 positive series (7) combined with 23 f1 (σ3 )/σ3 ) is unconditionally sound.
21
Bound 2 uses ∆ub = min( 13 − rmin , 1000
).
z −1
4. Affine-in-s Bell grouping: Whenever 2t⊥,lo + tz,lo ≥ 1, z Bell = 2t⊥ +t
is exact on B. Grouping
2
wbell d(1 + 2s)z Bell with (wsg γT − α)(2st⊥ + tz ) gives an expression affine in s, bounded below
on B by the minimum of its interval lower bounds at s = slo and s = shi .

A.2

Step-by-Step Arithmetic for Higher-Rank and 1-Local Bounds (C05)

Using π ∈ [3.141592653589, 3.141592653590] (certificate C00):
8
∈ [0.28294212, 0.28294213],
9π

4
∈ [0.42441318, 0.42441319],
3π

4
4
8
giving c1 = 12 ( 3π
+ 12 ) ≤ 0.46220660, δ1 = 12 ( 12 − 3π
) ≤ 0.03779341, c2 = 12 ( 9π
+ 13 ) ≥ 0.30813772,
8
and δ2 = 12 ( 13 − 9π
) ≤ 0.02519561.

 Rank 2 (Qe,2 , t = 2SDP − 1 ∈ (−1, 1]): Writing A0 := 1 − c1 + c2 − δ1 − δ2 ≥ 0.78294210, we
+c1 t
0 −c1
have Tr(Qe,2 ρsg )/SDP ≥ A01+t
= c1 + A1+t
. Since A0 − c1 ≥ 0.3207355 > 0, the minimum
A0 +c1
1 −δ2
on (−1, 1] occurs at t = 1: r2,sg := 2 = 1+c2 −δ
≥ 0.622574. For the 3-way mixture
2
(wbl , wsg , wbell ):
w (A +c t)+w

1
bell
is decreasing in t (since wsg A0 + wbell > wsg c1 ), attaining
– On t ∈ (−1, 0]: sg 0 1+t
its minimum at t = 0: v0 = wsg A0 + wbell (0.74674 for d = 4/5, 0.74371 for d = 1).

(w A +w

)+(w +w c )t

– On t ∈ [0, 1]: sg 0 bell1+t bl sg 1 is a Möbius function in t (Lean 4 rank2 mobius min on unit),
so its minimum on [0, 1] is min(v0 , v1 ) where v1 = w2bl + wsg r2,sg + wbell
Evaluat2 .
ing gives v1 ≥ 0.11(0.5) + 0.66(0.622574) + 0.23(0.5) = 0.580899 (d = 4/5) and
v1 ≥ 0.10(0.5) + 0.72(0.622574) + 0.18(0.5) = 0.588253 (d = 1).
 Rank 3 (Qe,3 = I4 − Pe,4 (θ), s4 = 1 − SDP ∈ [0, 1)): Here Pe,4 = 14 (I4 + S4 ) with S4 =
c(Z1 + Z2 ) + σ1⊤ Aσ2 , ∥A∥1 = 1 + 2s, and Tr(S4 ρ12 ) = 4s4 − 1. Comparing Tr(S4 ρsg ) with
f1
Wk
1
1
1
1
1
1
1
8
3 Tr(S4 ρ12 ) uses | r − 3 | ≤ 2 − 3 = 6 and | σk − 3 | ≤ 3 − 9π = 2δ2 , giving
r
4s4 − 1
1
1
1
Tr(S4 ρsg )−
≤ (2c)+2δ2 (1+2s) = 2δ2 + c+4δ2 s ≤ 2δ2 +
+ 16δ22 =: err3 ≤ 0.398624.
3
6
3
9
3
Hence Tr(Pe,4 ρsg ) ≤ 2/3+err
+ 13 s4 , so
4

Tr(Qe,3 ρsg )
1−s4

3 )/4−s4 /3
≥ 1−(2/3+err
. Since r3,sg := 1 −
1−s4

2/3+err3
≥ 0.733676 > 13 , the fraction is strictly increasing in s4 ∈ [0, 1), attaining its minimum
4

14


r3,sg ≥ 0.733676 at s4 = 0. With Ebloch ≥ 0 and Ebell ≥ 12 , the 3-way mixtures achieve
0.66(0.733676) + 0.23(0.5) = 0.599226 (d = 4/5) and 0.72(0.733676) + 0.18(0.5) = 0.618247
(d = 1).
4
b, r1,sg ≥ 1+4/(3π)
≥ 0.712206 (giving 0.11 +
 Pure 1-local (hi = 12 (I + Zi )): By f1 (b) ≥ 3π
2
0.66(0.712206) + 0.115 = 0.69505 for d = 4/5 and 0.10 + 0.72(0.712206) + 0.09 = 0.70278 for
d = 1); 256-bin exact-Q enclosure sharpens this to r1,sg ≥ 0.747, giving ≥ 0.718 (d = 4/5) and
≥ 0.727 (d = 1).

References
[1] A. Anshu, D. Gosset, and K. Morenz, Beyond product state approximations for a quantum
analogue of Max Cut, TQC 2020, LIPIcs 158, 7:1–7:15 (2020).
[2] J. Edmonds, Maximum matching and a polyhedron with 0, 1-vertices, J. Res. Natl. Bur. Stand.
69B, 125–130 (1965).
[3] S. Gharibian and O. Parekh, Almost optimal classical approximation algorithms for a quantum
generalization of Max-Cut, APPROX/RANDOM 2019, LIPIcs 145, 31:1–31:17 (2019).
[4] S. Hallgren, E. Lee, and O. Parekh, An approximation algorithm for the MAX-2-Local Hamiltonian problem, APPROX/RANDOM 2020, LIPIcs 176, 59:1–59:18 (2020), arXiv:2003.14394.
[5] R. King, An improved approximation algorithm for Quantum Max-Cut on triangle-free graphs,
Quantum 7, 1180 (2023).
[6] E. Lee, Optimizing quantum circuit parameters via SDP, SODA 2022, 3447–3466 (2022).
[7] E. Lee and O. Parekh, An improved Quantum Max Cut approximation via maximum matching,
ICALP 2024, LIPIcs 297, 105:1–105:19 (2024).
[8] M. W. Padberg and M. R. Rao, Odd minimum cut-sets and b-matchings, Math. Oper. Res.
7(1), 67–80 (1982).
[9] O. Parekh and K. Thompson, Application of the level-2 quantum Lasserre hierarchy in quantum
approximation algorithms, ICALP 2021, LIPIcs 198, 102:1–102:20 (2021), arXiv:2105.05698.
[10] O. Parekh and K. Thompson, Beating random assignment for approximating quantum 2-local
Hamiltonian problems, ESA 2021, LIPIcs 204, 74:1–74:18 (2021), arXiv:2012.12347.
[11] O. Parekh and K. Thompson, An optimal product-state approximation for 2-local quantum
Hamiltonians with positive terms, Quantum 7, 1152 (2023), arXiv:2206.08342.

15
